# Claude 权限体系简明说明

本文只说明 Claude 工具调用权限判断的主流程。

## 完整链路图

```text
加载 settings 权限规则
  |  permissions.allow / deny / ask
  v
组装工具列表 getTools()
  |
  v
filterToolsByDenyRules()
  |  根据整工具 deny 规则过滤工具
  |  例如 deny: ["Bash"] 会让模型看不到 Bash
  |  但 deny: ["Bash(rm -rf *)"] 不会过滤整个 Bash
  v
构建 system prompt / tools schema
  |
  v
模型看到可用工具
  |
  v
模型生成 tool_use
  |
  v
toolExecution.ts 找到工具并解析输入
  |
  v
inputSchema.parse()
  |  检查输入结构
  |-- 失败 -> InputValidationError，结束
  |
  v
tool.validateInput()
  |  工具源码里的业务校验
  |-- 失败 -> 工具错误，结束
  |
  v
runPreToolUseHooks()
  |  执行用户配置的 PreToolUse hooks
  |
  v
resolveHookPermissionDecision()
  |
  |-- hook 返回 deny
  |     |
  |     v
  |   deny，结束
  |
  |-- hook 返回 allow
  |     |
  |     v
  |   checkRuleBasedPermissions()
  |     |  复查 hook 不能绕过的硬规则
  |     |
  |     |-- 命中 deny / 工具 deny
  |     |     |
  |     |     v
  |     |   deny，结束
  |     |
  |     |-- 命中 ask / safety check
  |     |     |
  |     |     v
  |     |   canUseTool()
  |     |     |
  |     |     v
  |     |   ask 处理，通常弹窗
  |     |
  |     |-- 返回 null
  |           |
  |           v
  |         allow，继续执行工具
  |
  |-- hook 返回 ask
  |     |
  |     v
  |   canUseTool(forceDecision = hook ask)
  |
  |-- hook 没有返回权限决定
        |
        v
      canUseTool()
        |
        v
      hasPermissionsToUseTool()
        |
        v
      hasPermissionsToUseToolInner()
        |
        |-- 命中 permissions.deny
        |     -> deny
        |
        |-- 命中 permissions.ask
        |     -> ask
        |
        |-- tool.checkPermissions()
        |     |  工具自己的权限判断
        |     |  Bash 会使用 bashParser AST 分析命令语义
        |     |  safety check 是工具内部的敏感路径/高风险操作检查
        |     |-- 工具 deny -> deny
        |     |-- 内容级 ask rule -> ask
        |     |-- safety check -> ask
        |     |-- 工具 allow / passthrough -> 继续
        |
        |-- requiresUserInteraction 且当前是 ask
        |     -> ask
        |
        |-- bypassPermissions 模式
        |     -> allow
        |
        |-- 命中 permissions.allow
        |     -> allow
        |
        |-- 仍无明确结论
              -> ask
        |
        v
      回到 hasPermissionsToUseTool()
        |
        |-- inner 返回 allow
        |     -> allow
        |
        |-- inner 返回 deny
        |     -> deny
        |
        |-- inner 返回 ask
              |
              |-- dontAsk 模式
              |     -> deny
              |
              |-- auto 模式
              |     -> auto classifier
              |        |-- 安全 -> allow
              |        |-- 危险 -> recordDenial()
              |        |     |-- 未达阈值 -> deny
              |        |     |-- 达到阈值 -> fallback to prompt
              |        |                         headless 场景 -> abort
              |        |-- 不可用/超限 -> fallback 或 deny
              |
              |-- headless / 不能弹窗
              |     -> PermissionRequest hooks
              |        |-- hook allow / deny -> 对应结果
              |        |-- 没结果 -> deny
              |
              |-- 普通模式
                    -> ask
        |
        v
      回到 canUseTool()
        |
        |-- allow -> 执行 tool.call()
        |-- deny  -> 返回权限拒绝
        |-- ask   -> 弹窗询问用户
                    |-- 用户允许 -> 执行 tool.call()
                    |-- 用户拒绝 -> 返回权限拒绝
```

## hook 没有返回权限决定是什么意思

这里的“没有返回权限决定”不是“没有权限”。

它指的是 `PreToolUse hook` 没有明确返回 `allow`、`deny` 或 `ask`。

常见情况：

```text
1. 用户没有配置 PreToolUse hook
   -> 没有返回权限决定

2. 配置了 hook，但 hook 只是记录日志
   -> 没有返回权限决定

3. 配置了 hook，但 hook 只返回 additionalContext
   -> 没有返回权限决定

4. 配置了 hook，但 hook 只修改 updatedInput
   -> 没有返回权限决定，后面继续正常权限判断

5. 配置了 hook，但没有设置 permissionDecision
   -> 没有返回权限决定
```

只有 hook 明确返回权限决定，才会进入对应分支：

```text
permissionDecision = allow -> hook allow 分支
permissionDecision = deny  -> hook deny 分支
permissionDecision = ask   -> hook ask 分支
```

所以更准确的说法是：

```text
hook 没有返回权限决定 -> 继续走正常权限判断
```

## allow / deny / ask 是什么

权限判断结果主要有三种：

| 结果 | 含义 |
| --- | --- |
| `allow` | 允许执行工具 |
| `deny` | 拒绝执行工具 |
| `ask` | 需要问用户，通常进入权限弹窗 |

`ask` 不是拒绝，也不是允许，而是“系统不能自动决定，需要用户确认”。

## 链路函数说明

| 函数 / 步骤 | 做什么 | 判断依据 | 结果怎么走 |
| --- | --- | --- | --- |
| `inputSchema.parse()` | 检查工具输入格式 | 工具源码里定义的 schema | 失败就返回 `InputValidationError`；成功继续 |
| `tool.validateInput()` | 检查工具输入内容是否合法 | 工具源码里的业务校验逻辑 | 失败就返回工具错误；成功继续 |
| `runPreToolUseHooks()` | 执行用户配置的 `PreToolUse` hook | settings 里的 `hooks.PreToolUse` | 得到 hook 的 `allow / deny / ask / updatedInput` 等结果 |
| `resolveHookPermissionDecision()` | 根据 hook 结果分流 | `runPreToolUseHooks()` 的输出 | hook deny 直接拒绝；hook allow 走硬规则复查；hook ask 或无权限决定走 `canUseTool()` |
| `checkRuleBasedPermissions()` | 复查 hook allow 是否能生效 | `permissions.deny`、`permissions.ask`、`tool.checkPermissions()` | 有硬规则返回 `deny/ask`；没有硬规则返回 `null`，表示允许 hook allow 生效 |
| `canUseTool()` | 权限入口和 UI 接入口 | `hasPermissionsToUseTool()` 的结果，或 hook ask 的强制结果 | `allow` 放行；`deny` 拒绝；`ask` 弹窗或走异步确认 |
| `hasPermissionsToUseTool()` | 权限外层处理 | `hasPermissionsToUseToolInner()` 的结果 + 当前权限模式 | inner 返回 `ask` 时处理 `auto / dontAsk / headless` |
| `hasPermissionsToUseToolInner()` | 正常权限判断主体 | `permissions.deny/ask/allow`、`tool.checkPermissions()`、`bypassPermissions` | 返回 `allow / deny / ask` |
| `tool.checkPermissions()` | 工具自己的权限判断 | 工具源码 + 已加载的权限规则 | 工具按自身语义返回 `allow / deny / ask / passthrough`，也会在内部触发内容级 ask 或 safety check |
| `tool.call()` | 真正执行工具 | 已经通过权限判断的输入 | 执行工具并返回结果 |

## 判断依据从哪里来

| 判断依据 | 来源 | 用在哪 |
| --- | --- | --- |
| `permissions.allow` | settings 文件 | 允许匹配的工具调用 |
| `permissions.deny` | settings 文件 | 拒绝匹配的工具调用 |
| `permissions.ask` | settings 文件 | 要求匹配的工具调用必须询问用户 |
| `hooks.PreToolUse` | settings 文件 | 工具调用前执行用户 hook |
| `tool.validateInput()` | 工具源码 | 判断输入内容是否合法 |
| `tool.checkPermissions()` | 工具源码 + 权限规则 | 判断合法输入是否允许执行；内部会做内容级 ask 和 safety check |
| permission mode | settings / CLI / UI 状态 | 控制 `default`、`auto`、`dontAsk`、`bypassPermissions` 等模式行为 |
| auto classifier | `TRANSCRIPT_CLASSIFIER` 开启时的分类器 | `ask` 结果在 auto 模式下的二次判断 |

注意：

- `tool.validateInput()` 判断的是“输入是否合法”。
- `tool.checkPermissions()` 判断的是“这个合法输入是否允许执行”，内容级 ask 和 safety check 也主要在这里产生。
- `checkRuleBasedPermissions()` 只在 hook 返回 `allow` 后使用。
- `checkRuleBasedPermissions()` 返回 `null` 不是直接的权限结果，只表示“没有硬规则阻止 hook allow”，所以后续让 hook allow 生效。
- `hook ask` 不是直接弹窗，而是作为 `forceDecision` 传给 `canUseTool()`，再由 `canUseTool()` 接入 UI 或其他确认流程。
- `hasPermissionsToUseToolInner()` 是正常权限判断主体。
- `tool.call()` 才是真正执行工具；前面的函数都还在做校验、hook 或权限判断。

## 配置规则在哪里

用户能配置的权限规则主要在这些 settings 文件里：

```text
项目共享配置：
  <项目根目录>/.claude/settings.json

项目本地配置：
  <项目根目录>/.claude/settings.local.json

用户全局配置：
  Windows: %USERPROFILE%\.claude\settings.json
  macOS/Linux: ~/.claude/settings.json
  如果设置了 CLAUDE_CONFIG_DIR，则是：
    <CLAUDE_CONFIG_DIR>/settings.json

企业/托管配置：
  Windows: C:\Program Files\ClaudeCode\managed-settings.json
  macOS: /Library/Application Support/ClaudeCode/managed-settings.json
  Linux: /etc/claude-code/managed-settings.json

企业/托管 drop-in 配置：
  Windows: C:\Program Files\ClaudeCode\managed-settings.d\*.json
  macOS: /Library/Application Support/ClaudeCode/managed-settings.d/*.json
  Linux: /etc/claude-code/managed-settings.d/*.json
```

这些文件里的权限规则写在 `permissions` 字段下：

```json
{
  "permissions": {
    "allow": ["Bash(git status*)"],
    "deny": ["Bash(rm -rf *)"],
    "ask": ["Bash(npm publish *)"]
  }
}
```

这些配置会被加载成内部规则：

```text
permissions.allow -> alwaysAllowRules
permissions.deny  -> alwaysDenyRules
permissions.ask   -> alwaysAskRules
```

## 工具列表预过滤

在构建 system prompt 之前，Claude 会先根据整工具 deny 规则过滤工具列表。

相关函数：

```text
filterToolsByDenyRules()
```

位置：

```text
src/tools.ts
```

规则来源：

```text
settings 文件里的 permissions.deny
  |
  v
permissionsLoader.ts 读取配置
  |
  v
initializeToolPermissionContext() 加载到 toolPermissionContext
  |
  v
toolPermissionContext.alwaysDenyRules
  |
  v
filterToolsByDenyRules() 调 getDenyRuleForTool() 判断工具是否要过滤
```

也就是说，预过滤用的不是新的规则系统，而是同一套 `permissions.deny` 加载后的内部规则。

它只处理“整工具 deny”，例如：

```json
{
  "permissions": {
    "deny": ["Bash"]
  }
}
```

这种配置会让 Bash 工具从可用工具列表里被移除，模型在 system prompt 里看不到 Bash。

对于内容级 deny，例如：

```json
{
  "permissions": {
    "deny": ["Bash(rm -rf *)"]
  }
}
```

`filterToolsByDenyRules()` 不会在工具列表预过滤阶段移除 Bash。

原因是这条规则只禁止 Bash 的一部分输入，而不是禁止整个 Bash 工具。如果提前移除 Bash，下面这些本来可能允许的命令也会一起消失：

```text
Bash(git status)
Bash(ls)
Bash(pwd)
```

所以内容级 deny 不是不处理，而是留到运行时权限判断处理：

```text
模型仍然能看到 Bash 工具
  |
  v
模型实际调用 Bash(command)
  |
  v
权限系统检查具体 command 是否命中 Bash(rm -rf *)
```

## 权限模式和 safety check

除了 `allow / deny / ask` 规则，权限判断还会受当前 permission mode 和 safety check 影响。

`safety check` 是 Claude Code 源码里的内置安全检查，不是 settings 里的 `permissions.allow / deny / ask` 配置。它通常由工具自己的 `tool.checkPermissions()` 触发，用来保护敏感路径或高风险操作。

常见 permission mode：

| 模式 | 含义 |
| --- | --- |
| `default` | 默认模式，需要确认的操作会走 `ask` |
| `acceptEdits` | 对部分安全编辑操作更宽松 |
| `dontAsk` | 不能询问用户；最终需要 `ask` 的操作会变成 `deny` |
| `bypassPermissions` | 跳过普通权限提示，但不是无条件放行 |
| `auto` | 对最终为 `ask` 的操作使用 auto classifier 判断 |

几个关键点：

- `bypassPermissions` 不是无条件放行。
- `auto classifier` 只处理已经走到 `ask` 的操作。
- `dontAsk` 不是自动允许，而是需要问用户时直接拒绝。
- `acceptEdits` 主要影响编辑类操作，不代表所有工具都自动允许。
- safety check 可能优先于 allow 或 bypass。

safety check 通常用于保护敏感路径或高风险目标，例如：

```text
.git/
.claude/
shell 配置文件
受保护目录
敏感文件路径
```

如果命中 safety check，结果通常会保持 `ask`，要求用户确认，而不是被普通 allow 或 bypass 直接绕过。

## auto classifier 是什么

`auto classifier` 是 auto 模式下的自动风险判断器。

它只在下面条件都满足时出现：

```text
1. 当前权限模式是 auto
2. TRANSCRIPT_CLASSIFIER feature 开启
3. 正常权限判断结果是 ask
```

它不会处理所有工具调用。已经被 `permissions.deny` 拒绝、已经被 `permissions.allow` 允许、已经被 `bypassPermissions` 放行、或者工具自己直接 `deny/allow` 的调用，通常不会进入 auto classifier。

它的作用：

```text
原本需要问用户的 ask 操作
  |
  v
auto classifier 判断风险
  |
  |-- 判断安全 -> allow
  |-- 判断危险 -> deny
  |-- 不可用/超限 -> fallback 或 deny
```

一句话：

```text
auto classifier 只在 auto 模式下，接管原本需要问用户的 ask 操作，用模型判断自动放行还是拒绝。
```

## auto classifier 拒绝追踪与降级

auto mode 下，如果 classifier 连续拒绝，Claude 会记录拒绝次数，防止模型陷入“尝试 -> 被拒 -> 再尝试”的循环。

相关文件：

```text
src/utils/permissions/denialTracking.ts
src/utils/permissions/permissions.ts
```

阈值：

```text
连续拒绝 >= 3
或本会话总拒绝 >= 20
```

达到阈值后：

```text
交互模式：
  -> fallback to prompt，改为弹窗让用户手动决定

headless / 不能弹窗：
  -> abort
```

注意：这不是所有 `deny` 都会计数，主要是 auto classifier 拒绝后的防死循环机制。

## 四个关键函数

### `runPreToolUseHooks()`

作用：执行用户配置的 `PreToolUse` hook。

依据：

- settings 里的 `hooks.PreToolUse`
- hook 脚本的执行结果

它可能得到：

- `allow`
- `deny`
- `ask`
- 修改后的输入
- 停止执行

它本身不是正常权限判断主体，只是先让用户 hook 有机会拦截。

### `checkRuleBasedPermissions()`

作用：只在 hook 返回 `allow` 后执行，防止 hook 绕过硬规则。

进入条件：

```text
PreToolUse hook 返回 allow
```

判断依据：

- `permissions.deny`
- `permissions.ask`
- 工具自己的 `tool.checkPermissions()`
  - 内部可能返回工具 deny
  - 内部可能返回内容级 ask
  - 内部可能返回 safety check，例如敏感路径

判断步骤：

```text
1. 命中 permissions.deny -> deny
2. 命中 permissions.ask  -> ask
3. tool.checkPermissions() 返回 deny -> deny
4. tool.checkPermissions() 返回内容级 ask -> ask
5. tool.checkPermissions() 返回 safety check -> ask
6. 都没命中 -> null
```

这里的 `null` 表示没有硬规则阻止 hook allow。

一句话：

```text
hook 说允许后，它负责确认有没有规则仍然不准放行。
```

### `hasPermissionsToUseToolInner()`

作用：正常权限判断主体。

进入条件：

```text
没有 hook 权限结果
hook 返回 ask
没有配置 hook
```

判断依据：

- `permissions.deny`
- `permissions.ask`
- `permissions.allow`
- 当前权限模式里的 `bypassPermissions`
- 工具自己的 `tool.checkPermissions()`
  - 内部可能返回工具 deny
  - 内部可能返回内容级 ask
  - 内部可能返回 safety check

判断步骤：

```text
1. 命中 permissions.deny -> deny
2. 命中 permissions.ask  -> ask
3. 调 tool.checkPermissions()
4. tool.checkPermissions() 返回 deny -> deny
5. tool.checkPermissions() 返回内容级 ask -> ask
6. tool.checkPermissions() 返回 safety check -> ask
7. 工具必须用户交互 -> ask
8. 当前是 bypassPermissions -> allow
9. 命中 permissions.allow -> allow
10. 仍无结论 -> ask
```

一句话：

```text
它按 Claude 的正常权限规则判断这次工具调用是 allow、deny 还是 ask。
```

### `hasPermissionsToUseTool()`

作用：包在 `hasPermissionsToUseToolInner()` 外层，处理 `ask` 的后续命运。

判断依据：

- `hasPermissionsToUseToolInner()` 的返回结果
- 当前权限模式
- auto classifier 结果

处理逻辑：

```text
Inner 返回 allow -> allow
Inner 返回 deny  -> deny
Inner 返回 ask   -> 根据模式继续处理
```

`ask` 时：

```text
dontAsk 模式 -> deny
auto 模式    -> 调 auto classifier，得到 allow 或 deny
headless     -> 不能弹窗，通常 deny
普通模式     -> 保持 ask，交给 canUseTool() 弹窗
```

一句话：

```text
Inner 负责正常判断；它负责 ask 之后按模式处理。
```

## canUseTool() 是什么

`canUseTool()` 是权限系统接到 UI 的入口。

它调用 `hasPermissionsToUseTool()`，然后处理结果：

```text
hasPermissionsToUseTool() 返回 allow -> 直接放行
hasPermissionsToUseTool() 返回 deny  -> 直接拒绝
hasPermissionsToUseTool() 返回 ask   -> 弹窗问用户
```

所以：

- `hasPermissionsToUseTool()` 负责判断。
- `canUseTool()` 负责根据判断结果放行、拒绝或弹窗。

## hook 后的完整分流

### 1. hook 返回 deny

```text
runPreToolUseHooks()
  |
  |-- 返回 deny
      |
      v
resolveHookPermissionDecision()
  |
  v
直接拒绝
```

### 2. hook 返回 allow

```text
runPreToolUseHooks()
  |
  |-- 返回 allow
      |
      v
checkRuleBasedPermissions()
  |
  |-- 返回 deny -> 拒绝
  |-- 返回 ask  -> 问用户
  |-- 返回 null -> 允许 hook allow 生效
```

### 3. hook 返回 ask 或没有返回权限决定

```text
runPreToolUseHooks()
  |
  |-- 返回 ask，或没有返回权限决定
      |
      v
resolveHookPermissionDecision()
  |
  v
canUseTool()
  |
  v
hasPermissionsToUseTool()
  |
  v
hasPermissionsToUseToolInner()
  |
  |-- 返回 allow -> 允许
  |-- 返回 deny  -> 拒绝
  |-- 返回 ask   -> 回到 hasPermissionsToUseTool()
                    再处理 auto / dontAsk / headless
                    普通模式下交给 canUseTool() 弹窗
```

## 例子

配置：

```json
{
  "permissions": {
    "allow": ["Bash(git status*)"],
    "deny": ["Bash(rm -rf *)"],
    "ask": ["Bash(npm publish *)"]
  }
}
```

结果：

```text
Bash(git status)
  -> 命中 allow
  -> 允许

Bash(rm -rf /tmp/test)
  -> 命中 deny
  -> 拒绝

Bash(npm publish)
  -> 命中 ask
  -> 问用户
```

如果 hook 返回 `allow`，但命令是：

```text
Bash(rm -rf /tmp/test)
```

仍然会进入 `checkRuleBasedPermissions()`，命中 `permissions.deny`，最终拒绝。

这个例子说明：

```text
hook allow 不是最终 allow。
checkRuleBasedPermissions() 会复查 deny / ask / safety 这类硬规则。
只有它返回 null，hook allow 才能真正生效。
```

## 总结

最重要的区别：

| 函数 | 什么时候用 | 主要判断依据 |
| --- | --- | --- |
| `runPreToolUseHooks()` | 工具执行前 | `hooks.PreToolUse` |
| `checkRuleBasedPermissions()` | hook 返回 `allow` 后 | `permissions.deny`、`permissions.ask`、工具安全检查 |
| `hasPermissionsToUseToolInner()` | 正常权限判断 | `permissions.deny/ask/allow`、`tool.checkPermissions()`、权限模式 |
| `hasPermissionsToUseTool()` | Inner 返回后 | 当前权限模式、auto classifier |
| `canUseTool()` | 最外层权限入口 | 上面函数的结果，负责弹窗或返回 |
