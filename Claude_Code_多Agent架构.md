# Claude Code 多 Agent 架构

---

## 目录

1. [为什么需要 Multi-Agent](#一为什么需要-multi-agent)
2. [Claude Code 多 Agent 的整体架构](#二claude-code-多-agent-的整体架构)
3. [三类 Agent 协作形态](#三三类-agent-协作形态)
4. [Agent Tool：子 Agent 的统一入口](#四agent-tool子-agent-的统一入口)
5. [Agent 定义与加载机制](#五agent-定义与加载机制)
6. [Subagent 隔离机制](#六subagent-隔离机制)
7. [父子 Agent 通信机制](#七父子-agent-通信机制)
8. [异步 Agent 生命周期](#八异步-agent-生命周期)
9. [Fork Subagent：缓存友好的轻量分身](#九fork-subagent缓存友好的轻量分身)
10. [Coordinator Mode：自动化多 Worker 编排](#十coordinator-mode自动化多-worker-编排)
11. [Team Mode：持久化团队协作](#十一team-mode持久化团队协作)
12. [三大执行后端：InProcess / Tmux / iTerm2](#十二三大执行后端inprocess--tmux--iterm2)
13. [文件邮箱与 SendMessage 通信协议](#十三文件邮箱与-sendmessage-通信协议)
14. [权限委托系统](#十四权限委托系统)
15. [Worktree 隔离机制](#十五worktree-隔离机制)
16. [Worker 完整生命周期](#十六worker-完整生命周期)
17. [Claude Code 多 Agent 设计原则](#十七claude-code-多-agent-设计原则)

---

## 一、为什么需要 Multi-Agent

传统单 Agent 模型通常是：

```text
一个 LLM + 一组 Tools + 一个 Agentic Loop
```

用户提出任务后，Agent 自己决定调用什么工具、调用几轮、什么时候结束。这种模型在简单任务上足够，但在真实工程任务中会暴露三个核心问题。

### 1. 上下文膨胀

例如一个任务包含：

1. 调研项目认证模块；
2. 修改代码；
3. 执行测试；
4. 做代码评审；
5. 输出最终说明。

如果全部由一个 Agent 承担，它需要同时记住文档、代码、工具结果、测试日志、历史决策等内容。上下文会快速膨胀，导致 token 成本上升、信息噪声变多，甚至超过模型上下文窗口。

### 2. 职责混乱

单 Agent 同时扮演研究员、开发者、评审员、协调者，容易出现角色混淆：

- 调研还没完成就开始写代码；
- 写代码时又反复切回资料查询；
- 自己写的代码自己验证，容易产生确认偏差；
- 既要干活又要总结，主线容易跑偏。

### 3. 无法充分并发

单 Agent 一次只能顺序执行一个工具链路。面对多个独立模块的调研、多个测试维度的验证、多个候选方案的比较时，串行执行会明显拖慢响应速度。

### 4. Multi-Agent 的核心价值

Multi-Agent 的核心思想是：

```text
把一个复杂任务拆成多个职责清晰的子任务，交给多个上下文独立、工具受控、可并发执行的 Agent 完成，再由主 Agent 或 Coordinator 汇总结果。
```

类比人类团队：

- Leader / Coordinator：负责拆任务、派工、收结果、综合判断；
- Research Worker：负责查资料、读代码、找证据；
- Implementation Worker：负责按规格改代码；
- Verification Worker：负责测试、验证、挑错；
- Review Worker：负责从第三方视角做代码审查。

---

## 二、Claude Code 多 Agent 的整体架构

Claude Code 的多 Agent 不是简单的“主 Agent 调几个子 Agent”，而是围绕以下几个模块构建的一套工程化系统：

```text
用户请求 / CLI / REPL
        │
        ▼
Leader Agent / Main Agent
        │
        ├── Agent Tool：创建 Subagent / Worker
        ├── SendMessage Tool：Agent 间通信
        ├── TaskStop Tool：停止子任务
        ├── TeamCreate / TeamDelete：团队管理
        ├── SyntheticOutput：合成最终输出
        │
        ▼
Subagent / Worker
        │
        ├── 独立上下文
        ├── 受限工具集
        ├── 独立 Agentic Loop
        ├── 可同步 / 异步 / 后台执行
        ├── 可通过文件邮箱或内存队列通信
        └── 可通过 task-notification XML 回传结果
```

从工程模块上看，它大致包含：

| 层次 | 核心内容 | 作用 |
|---|---|---|
| 入口层 | `AgentTool` / `Task` | 统一创建子 Agent |
| 定义层 | Built-in / Custom / Plugin Agent | 描述 Agent 类型、工具、模型、权限 |
| 执行层 | `runAgent()` / `query()` | 子 Agent 复用主 Agent 的 Agentic Loop |
| 上下文层 | `createSubagentContext()` / `AsyncLocalStorage` | 隔离父子状态 |
| 通信层 | `SendMessage` / 文件邮箱 / 内存队列 | Agent 间消息传递 |
| 权限层 | Permission Sync / Leader Permission Bridge | Worker 权限请求交由 Leader 决策 |
| 编排层 | Team Mode / Coordinator Mode | 手动团队协作或自动多 Worker 编排 |
| 隔离层 | Worktree / Tmux / iTerm2 / InProcess | 进程、终端、Git 工作区隔离 |

---

## 三、三类 Agent 协作形态

Claude Code 里与 Multi-Agent 相关的机制可以分成三类。

### 1. 常规 Subagent：父子型

这是最常见的模式。

```text
Main Agent
   │
   ├── 调用 Agent Tool
   ▼
Subagent
   │
   ├── 独立执行任务
   └── 返回结果给 Main Agent
```

典型场景：

- 让 Explore Agent 调研某个模块；
- 让 Plan Agent 规划改造方案；
- 让 verification Agent 验证某个结果；
- 让自定义 Agent 执行某类固定任务。

特点：

- 主 Agent 仍然是主导者；
- 子 Agent 是临时帮手；
- 子 Agent 拿到独立上下文和定制工具；
- 适合单个明确子任务。

### 2. Fork Subagent：缓存友好的分身型

Fork Subagent 本质上还是父子型，但它的目标不是角色分工，而是复用父 Agent 的上下文和 Prompt Cache。

```text
Main Agent 当前上下文
        │
        ├── fork 一份字节级一致的上下文前缀
        ▼
Fork Subagent
        │
        └── 在不污染主循环的情况下执行旁路任务
```

典型场景：

- 基于当前完整上下文生成 PR 描述；
- 做 post-turn 总结；
- 在不影响主 Agent 的情况下尝试另一条推理路径；
- 需要完整继承父上下文，但不希望污染父上下文。

特点：

- system prompt、user context、system context、工具定义、消息前缀尽量与父 Agent 字节级一致；
- 目标是命中 Prompt Cache，降低成本和延迟；
- 不适合强角色分工场景。

### 3. Coordinator Mode：主从型 / 协调者-Worker 型

Coordinator Mode 是更接近真正 Multi-Agent 编排的模式。

```text
Coordinator Agent
   │
   ├── Worker A：调研 auth 模块
   ├── Worker B：调研 session 模块
   ├── Worker C：调研 token 模块
   │
   ├── Coordinator 综合结果
   │
   ├── Worker D：实现修改
   └── Worker E：独立验证
```

特点：

- 主 Agent 退化为纯 Coordinator；
- Coordinator 不直接干重活，而是派 Worker；
- Worker 默认异步执行；
- 强调并发；
- Coordinator 负责理解和合成，而不是简单转发。

---

## 四、Agent Tool：子 Agent 的统一入口

`AgentTool` 是 Claude Code 创建子 Agent 的统一入口，旧版本里也可能叫 `Task`。

### 1. 核心输入参数

| 参数 | 含义 |
|---|---|
| `prompt` | 给子 Agent 的任务描述 |
| `subagent_type` | 子 Agent 类型，例如 Explore、Plan、自定义 Agent |
| `model` | 模型选择，可继承父 Agent 或覆盖 |
| `run_in_background` | 是否后台异步执行 |
| `name` | 子 Agent 名称，用于 SendMessage 寻址 |
| `team_name` | 所属团队名称 |
| `mode` | 权限模式，如 plan、default、acceptEdits |
| `isolation` | 隔离方式，例如 worktree |

### 2. 路由决策逻辑

Agent Tool 接收到调用后，会根据参数进入不同执行路径：

```text
AgentTool.call()
  │
  ├── team_name + name
  │      └── spawnTeammate()：创建持久化团队成员
  │
  ├── isolation === remote
  │      └── 进入远程执行后端
  │
  ├── run_in_background === true
  │      └── runAsyncAgentLifecycle()：后台异步执行
  │
  └── 默认
         └── runAgent()：同步执行，父 Agent 等待结果
```

### 3. 关键点

Agent Tool 的价值不只是“调用一个函数”，而是统一封装了：

- Agent 类型选择；
- 工具过滤；
- 上下文隔离；
- 权限模式继承；
- 同步 / 异步生命周期；
- 后台任务注册；
- 结果通知；
- 团队协作路由。

---

## 五、Agent 定义与加载机制

Claude Code 的 Agent 不是硬编码死的，而是通过 AgentDefinition 描述。

### 1. AgentDefinition 核心结构

```typescript
type AgentDefinition = {
  agentType: string
  whenToUse: string
  tools: string[]
  disallowedTools: string[]
  model: string
  permissionMode: string
  maxTurns: number
  background: boolean
  isolation: 'worktree'
  getSystemPrompt: () => string
}
```

字段含义：

| 字段 | 作用 |
|---|---|
| `agentType` | Agent 唯一标识 |
| `whenToUse` | 什么时候应该使用该 Agent |
| `tools` | 允许使用的工具列表，`['*']` 表示全部 |
| `disallowedTools` | 显式禁用工具 |
| `model` | 模型选择 |
| `permissionMode` | 权限模式 |
| `maxTurns` | 最大循环轮数 |
| `background` | 是否默认后台执行 |
| `isolation` | 是否使用 worktree 等隔离 |
| `getSystemPrompt()` | 生成该 Agent 的系统提示词 |

### 2. Agent 来源

Claude Code 的 Agent 定义大致有三种来源：

| 来源 | 说明 |
|---|---|
| Built-in Agent | 内置 Agent，例如 Explore、Plan、verification |
| Custom Agent | 用户自定义 `.claude/agents/*.md` |
| Plugin Agent | 插件提供的 Agent |

### 3. 常见内置 Agent

| Agent | 典型工具 | 作用 |
|---|---|---|
| `general-purpose` | 全工具或大部分工具 | 通用任务处理 |
| `Explore` | 只读工具 | 代码探索、资料搜集 |
| `Plan` | 只读工具 | 架构规划、方案设计 |
| `verification` | 只读 / 测试相关工具 | 独立验证、对抗性检查 |
| `fork` | 继承父工具 | 缓存友好的父上下文分身 |
| `statusline-setup` | Read / Edit | 状态栏配置专用 |

### 4. 加载优先级

如果同名 Agent 来自多个来源，通常后加载的覆盖先加载的。可以理解为：

```text
built-in < plugin < user settings < project settings < flag settings < policy settings
```

这意味着项目级、用户级、策略级配置可以覆盖默认行为。

---

## 六、Subagent 隔离机制

多 Agent 系统最关键的不是“能不能创建多个 Agent”，而是“创建出来后是否会互相污染”。Claude Code 的隔离主要体现在两个维度：

1. 工具隔离；
2. 上下文隔离。

### 1. 工具隔离：给不同 Agent 发不同工具箱

主 Agent 通常拥有大量工具，例如读文件、写文件、执行命令、派子 Agent、问用户问题、停止任务等。但不能把这些工具原样给子 Agent。

原因包括：

- 如果子 Agent 也能继续派子 Agent，可能无限递归；
- 如果子 Agent 能直接问用户，会抢占主 Agent 的对话权；
- 如果子 Agent 能进入 / 退出计划模式，会污染主 Agent 的规划流程；
- 如果后台 Agent 拥有过多工具，安全边界会变模糊。

Claude Code 大致采用多层过滤：

| 过滤层 | 作用 |
|---|---|
| 全局黑名单 | 所有 Agent 都不能用某些高风险工具 |
| 自定义 Agent 黑名单 | 用户自定义 Agent 更严格，避免越权 |
| 异步 Agent 白名单 | 后台 Agent 只允许明确列出的工具 |
| Coordinator 工具限制 | Coordinator 只能用 Agent、TaskStop、SendMessage、SyntheticOutput 等协调工具 |

示意：

```typescript
function filterToolsForAgent({ tools, isBuiltIn, isAsync, permissionMode }) {
  return tools.filter(tool => {
    if (tool.name.startsWith('mcp__')) return true
    if (ALL_AGENT_DISALLOWED_TOOLS.has(tool.name)) return false
    if (!isBuiltIn && CUSTOM_AGENT_DISALLOWED_TOOLS.has(tool.name)) return false
    if (isAsync && !ASYNC_AGENT_ALLOWED_TOOLS.has(tool.name)) return false
    return true
  })
}
```

设计原则：

```text
不要假设所有 Agent 都应该拥有所有工具。工具权限必须按 Agent 类型、执行模式、任务风险分级控制。
```

### 2. 上下文隔离：不是全共享，也不是全新建

父 Agent 运行时有大量状态：

- 文件读取缓存；
- 工具调用状态；
- UI 状态；
- 中止信号；
- 权限状态；
- 后台任务表；
- 当前 Agent ID；
- query tracking 信息；
- 消息历史。

如果父子完全共享，会出现状态污染。例如子 Agent 读了某文件后，父 Agent 误以为自己也读过。

如果父子完全隔离，又会出现断联。例如用户中止任务时，子 Agent 收不到信号，后台进程没人回收。

Claude Code 的策略是：

```text
按字段语义做隔离决策。
```

典型决策：

| 状态 | 处理方式 | 原因 |
|---|---|---|
| 文件读取缓存 | 克隆一份 | 避免子 Agent 读文件污染父 Agent 视图 |
| 全局 UI 状态写入 | 屏蔽 / 空操作 | 避免多个 Agent 抢写 UI 状态 |
| 任务注册通路 | 保留 | 子 Agent 启动后台任务时仍需可追踪和回收 |
| Agent ID | 新建 | 保证每个 Agent 可唯一追踪 |
| query depth | 父级 +1 | 防止无限嵌套 |
| Abort / 中止控制 | 按场景继承或独立 | 兼顾整体中止和独立生命周期 |

示意：

```typescript
function createSubagentContext(parentContext, overrides) {
  return {
    readFileState: cloneFileStateCache(parentContext.readFileState),
    setAppState: () => {},
    setAppStateForTasks: parentContext.setAppStateForTasks ?? parentContext.setAppState,
    agentId: overrides?.agentId ?? createAgentId(),
    queryTracking: {
      chainId: randomUUID(),
      depth: (parentContext.queryTracking?.depth ?? -1) + 1,
    },
  }
}
```

核心思想：

```text
上下文隔离不是粗暴地全部复制或全部共享，而是每一类状态都要判断：子 Agent 需要吗？共享会污染吗？不共享会断联吗？
```

---

## 七、父子 Agent 通信机制

Claude Code 多 Agent 通信的核心不是同步函数调用，而是消息驱动。

### 1. 为什么不用普通函数调用

如果父 Agent 直接调用子 Agent 函数并等待返回，会有几个问题：

- 子 Agent 长时间执行时，父 Agent 被阻塞；
- 多个子 Agent 并发会变复杂；
- 子 Agent 完成后如何唤醒父 Agent 需要额外状态机；
- 后台任务与前台任务难以统一；
- 子 Agent 停止后再次接收消息很难处理。

Claude Code 的设计是：

```text
父子之间通过消息通信，而不是直接函数返回。
```

### 2. 父 → 子：SendMessage + pendingMessages

父 Agent 给子 Agent 发消息时，会通过 `SendMessage` 工具。

如果目标子 Agent 正在运行：

```text
SendMessage
  → 找到目标 Agent
  → 把消息追加到 pendingMessages
  → 子 Agent 下一轮 Agentic Loop 读取
  → 注入为新的 user message
```

如果目标子 Agent 已经停止：

```text
SendMessage
  → 检测到 Agent 已停止
  → 从 transcript 恢复历史上下文
  → 拼上新消息
  → resumeAgentBackground()
  → 重新唤醒 Agent
```

这意味着子 Agent 不是“一次性函数调用”，而是可以被再次唤醒的执行单元。

### 3. 子 → 父：task-notification XML

子 Agent 完成后，会把结果包装成类似下面的 XML：

```xml
<task-notification>
  <task-id>agent-a1b</task-id>
  <output-file>/tmp/xxx.txt</output-file>
  <status>completed</status>
  <summary>Agent completed the investigation</summary>
  <result>Found issue in src/auth/validate.ts...</result>
  <usage>
    <total_tokens>12345</total_tokens>
    <tool_uses>8</tool_uses>
    <duration_ms>34567</duration_ms>
  </usage>
</task-notification>
```

然后把它作为一条“用户消息”注入父 Agent 的对话流程。

这么做有几个好处：

- XML 对 LLM 友好，结构清晰；
- 纯文本可直接进入对话历史；
- 复用原有 Agentic Loop，不需要额外事件状态机；
- 父 Agent 像处理用户输入一样处理子 Agent 的完成通知。

### 4. Auto-background：同步任务自动转后台

常规 Subagent 可能先以前台同步方式运行。如果任务很快完成，父 Agent 直接拿结果继续。

但如果执行时间过长，Claude Code 可以自动将其转成后台任务：

```text
短任务：父 Agent 等待结果
长任务：超过阈值 → 转后台 → 父 Agent 继续工作 → 子 Agent 完成后发 task-notification
```

这是一种“同步调用自动降级为异步通知”的设计，能避免长任务卡死主 Agent。

---

## 八、异步 Agent 生命周期

异步 Agent 的生命周期大致如下：

```text
父 Agent 调用 AgentTool.call(run_in_background = true)
    │
    ▼
registerAsyncAgent()
    │
    ├── 1. 创建异步任务记录 task entry
    │
    ├── 2. 分配 taskId / agentName / sessionId
    │
    ├── 3. 注册 agentNameRegistry，用于 SendMessage 寻址
    │
    ├── 4. 初始化 ProgressTracker，追踪 token / 工具调用 / 最近活动
    │
    ├── 5. fire-and-forget 启动 runAgent()
    │
    │
    ▼
后台 Agent 独立运行
    │
    ├── 6. 迭代 Agent 消息流
    │
    ├── 7. 执行工具调用
    │
    ├── 8. 更新进度状态
    │
    ├── 9. 接收可能的 SendMessage 指令
    │
    │
    ▼
任务结束
    │
    ├── 10. finalizeAgentTool() 提取最终文本、token、工具统计等
    │
    ├── 11. completeAsyncAgent() 标记任务完成
    │
    └── 12. 发送 <task-notification> 给父 Agent
```

关键点：

- 异步 Agent 不阻塞父 Agent；
- 多个异步 Agent 可以真正并行；
- 每个异步 Agent 都有独立上下文、状态和进度追踪；
- 完成后通过消息通知父 Agent；
- 父 Agent 可通过 SendMessage 继续给它发指令。

---

## 九、Fork Subagent：缓存友好的轻量分身

Fork Subagent 是 Claude Code 中一个比较精巧的优化机制。

### 1. 问题：Subagent 的 Prompt 成本很高

Claude Code 的 system prompt 很长，可能包含：

- 工具说明；
- 行为规范；
- 项目上下文；
- 用户配置；
- 环境信息；
- MCP / Skill / Command 说明；
- 历史消息前缀。

如果每创建一个普通 Subagent 都重新生成一份不同的 prompt，LLM API 需要重新处理大量输入 token。

Prompt Cache 可以降低成本，但缓存命中条件通常非常严格：

```text
前缀必须字节级一致。
```

只要 system prompt、工具顺序、动态上下文、消息前缀有任何差异，都可能导致缓存 miss。

### 2. Fork 的思路

Fork Subagent 的目标是：

```text
创建一个继承父 Agent 上下文的分身，并尽量保证 API 请求前缀与父 Agent 字节级一致，从而复用 Prompt Cache。
```

需要保持一致的内容包括：

| 内容 | 为什么重要 |
|---|---|
| system prompt | 影响缓存前缀 |
| user context | 拼接到消息前，影响缓存 |
| system context | 环境信息，影响缓存 |
| 工具池定义和顺序 | tools schema 序列化后也影响缓存 |
| 父 Agent 消息前缀 | 决定从哪里分叉 |

示意类型：

```typescript
type CacheSafeParams = {
  systemPrompt: SystemPrompt
  userContext: Record<string, string>
  systemContext: Record<string, string>
  toolUseContext: ToolUseContext
  forkContextMessages: Message[]
}
```

### 3. 为什么 Fork Agent 的 getSystemPrompt 可以为空

Fork Subagent 的 system prompt 不应该重新生成，而应该直接复用父 Agent 已经渲染好的那份字节。

否则即使逻辑相同，只要某个动态字段、空格、工具顺序不同，就可能导致缓存失败。

所以 Fork 的关键不是“生成相同 prompt”，而是：

```text
复用父 Agent 已经生成好的 prompt 字节。
```

### 4. Fork 适用场景

适合：

- 需要完整父上下文；
- 不希望污染父主循环；
- 任务较轻；
- 可以从 Prompt Cache 受益；
- 不是强角色分工任务。

不适合：

- 需要专门系统提示词的专家型 Agent；
- 需要严格工具限制的探索 / 验证 Agent；
- Coordinator Mode 下的大规模 worker 编排。

---

## 十、Coordinator Mode：自动化多 Worker 编排

Coordinator Mode 是 Claude Code 多 Agent 中最接近“真正团队协作”的模式。

### 1. 激活条件

通常需要同时满足：

```typescript
feature('COORDINATOR_MODE')
&& process.env.CLAUDE_CODE_COORDINATOR_MODE === '1'
```

也就是说，它不是默认模式，而是受 feature gate 和环境变量控制。

### 2. Coordinator 的角色

Coordinator Mode 下，主 Agent 不再是“全能选手”，而是变成纯协调者。

它的职责是：

1. 理解用户目标；
2. 拆分任务；
3. 并行派出 Worker；
4. 读取 Worker 结果；
5. 综合分析；
6. 编写明确实现规格；
7. 再派 Worker 实现或验证；
8. 最终合成答案给用户。

它不应该：

- 自己大量读文件；
- 自己直接做所有实现；
- 简单把 Worker 结果转发给下一个 Worker；
- 让刚写代码的 Worker 自己验证自己。

### 3. Coordinator 可用工具

Coordinator 一般只保留协调类工具，例如：

| 工具 | 作用 |
|---|---|
| `Agent` | 派出 Worker |
| `SendMessage` | 给已有 Worker 发后续消息 |
| `TaskStop` | 停止跑偏或不需要的 Worker |
| `SyntheticOutput` | 合成最终输出 |

这种限制可以防止 Coordinator 变成“又协调又干活”的混合角色。

### 4. 典型流程

```text
Research Phase
  ├── Worker A：调研模块 A
  ├── Worker B：调研模块 B
  └── Worker C：调研模块 C

Synthesis Phase
  └── Coordinator 读取并理解所有调研结果，形成实现规格

Implementation Phase
  └── Worker D：按规格实现修改

Verification Phase
  ├── Worker E：独立验证测试
  └── Worker F：代码审查 / 回归检查

Final Answer
  └── Coordinator 综合输出
```

### 5. 并行是核心能力

Coordinator Mode 的核心不是“能派 Worker”，而是“能并行派 Worker”。

```text
错误方式：
派 Worker A → 等 A 完成 → 派 Worker B → 等 B 完成 → 派 Worker C

正确方式：
同一轮同时派 Worker A / B / C → 谁先完成先收谁的结果 → 统一合成
```

### 6. Spawn vs Continue 决策

Coordinator 需要判断：一个新任务应该继续交给老 Worker，还是新建 Worker。

| 场景 | 选择 |
|---|---|
| 新任务高度依赖某 Worker 刚读过的上下文 | Continue 老 Worker |
| 新任务与已有上下文无关 | Spawn 新 Worker |
| 之前 Worker 明显跑偏 | Spawn 新 Worker |
| 验证 / 审查任务 | Spawn 新 Worker，保持新鲜视角 |
| 同一模块的连续修改 | Continue 老 Worker |

### 7. Coordinator 与常规 Subagent 对比

| 维度 | 常规 Subagent | Coordinator Mode |
|---|---|---|
| 主 Agent 角色 | 全能选手，偶尔派帮手 | 纯协调者 |
| 子 Agent 执行方式 | 通常先同步，长任务转后台 | 默认异步 |
| 并发程度 | 有限并发 | 强调最大化并发 |
| 适合场景 | 单个子任务 | 大任务、多模块、多阶段 |
| 系统形态 | 父子树 | Coordinator + Worker 扁平层 |
| 风险控制 | 防止子 Agent 递归派生 | Worker 不具备协调工具 |

---

## 十一、Team Mode：持久化团队协作

Team Mode 是 Claude Code 多 Agent 系统中的一种**持久化协作模式**。它和普通临时 Subagent 最大的区别在于：Team Mode 不是简单地“临时创建一个子 Agent 执行一次任务”，而是会创建一个可长期存在、可被再次寻址、可保留会话和运行状态的团队成员。

普通 Subagent 更像一次性任务执行器：

```
主 Agent 派发任务
    ↓
Subagent 执行
    ↓
返回结果
    ↓
生命周期结束
```

而 Team Mode 更像一个长期存在的 Agent 团队：

```
创建 Team
    ↓
创建多个 Teammate
    ↓
给 Teammate 分配任务
    ↓
Teammate 独立工作
    ↓
完成后进入 idle
    ↓
Leader 后续可继续 SendMessage 派活
    ↓
必要时 shutdown
```

所以 Team Mode 的核心不是“并发执行一次任务”，而是：

```
把多个 Agent 组织成一个可持续协作的团队。
```

------

### 1 Team Mode 要解决什么问题？

在普通多 Agent 模式里，子 Agent 往往是临时的。它们适合处理一次性任务，例如：

```
分析权限模块
分析上下文模块
分析工具调用模块
```

任务完成后，子 Agent 返回结果，生命周期基本结束。

但在更复杂的工作流里，用户可能希望多个 Agent 像团队成员一样长期协作。例如：

```
frontend-agent 长期负责前端修改
backend-agent 长期负责后端逻辑
review-agent 长期负责代码审查
doc-agent 长期负责文档整理
```

这些 Agent 不应该每次都重新创建、重新分配身份、重新建立上下文，而应该具备稳定身份和持续会话。

Team Mode 解决的就是这个问题：

| 问题                    | Team Mode 的处理方式                       |
| ----------------------- | ------------------------------------------ |
| Agent 每次都是临时创建  | 通过 team config 持久化团队成员            |
| 无法稳定寻址某个 Agent  | 每个 teammate 有固定 name / agentId        |
| Agent 上下文无法延续    | 每个 teammate 有自己的 sessionId           |
| 多个 Agent 难以长期协作 | Team 记录成员、任务、路径、后端等信息      |
| Worker 完成后立即消失   | Teammate 完成后可以进入 idle，等待后续指令 |

一句话说：

```
普通 Subagent 是临时工；Team Mode 的 Teammate 是固定团队成员。
```

------

### 2 团队配置文件：TeamFile 保存什么？

Team Mode 会把团队信息持久化到本地配置文件中，路径通常类似：

```
~/.claude/teams/{team-name}/config.json
```

这个文件的作用是：**记录一个团队的整体状态，以及团队中每个成员的身份、会话、工作目录、运行后端和活跃状态。**

可以理解为 Team Mode 的“团队档案”。

结构示意：

```
type TeamFile = {
  name: string
  description: string
  createdAt: string

  leadAgentId: string
  leadSessionId: string

  hiddenPaneIds: string[]
  teamAllowedPaths: string[]

  members: Array<{
    agentId: string
    name: string
    agentType: string
    model: string
    color: string
    planModeRequired: boolean
    joinedAt: string

    tmuxPaneId?: string
    cwd: string
    worktreePath?: string
    sessionId: string

    subscriptions: string[]
    backendType: 'tmux' | 'iterm2' | 'in-process'
    isActive: boolean
    mode: string
  }>
}
```

这份配置可以分成两大块理解。

------

#### 1 团队级信息

```
name: string
description: string
createdAt: string
leadAgentId: string
leadSessionId: string
hiddenPaneIds: string[]
teamAllowedPaths: string[]
```

这些字段描述的是整个团队。

| 字段               | 含义                                             |
| ------------------ | ------------------------------------------------ |
| `name`             | 团队名称                                         |
| `description`      | 团队说明                                         |
| `createdAt`        | 团队创建时间                                     |
| `leadAgentId`      | Leader Agent 的唯一标识                          |
| `leadSessionId`    | Leader Agent 的会话标识                          |
| `hiddenPaneIds`    | 被隐藏的终端 pane，用于 UI/终端展示控制          |
| `teamAllowedPaths` | 团队允许访问的路径范围，用于权限和工作区边界控制 |

其中比较关键的是：

```
leadAgentId / leadSessionId
```

它们用于标识这个团队的主控 Agent。

也就是说，Team Mode 里不是所有 Agent 平级协作，而是仍然有一个 Leader 负责管理团队、分配任务和汇总结果。

------

#### 2 成员级信息

`members` 记录团队里的每个 Teammate。

```
members: Array<{
  agentId: string
  name: string
  agentType: string
  model: string
  color: string
  planModeRequired: boolean
  joinedAt: string
  tmuxPaneId?: string
  cwd: string
  worktreePath?: string
  sessionId: string
  subscriptions: string[]
  backendType: 'tmux' | 'iterm2' | 'in-process'
  isActive: boolean
  mode: string
}>
```

可以按功能分组理解。

1. 身份信息

| 字段        | 含义                                      |
| ----------- | ----------------------------------------- |
| `agentId`   | 成员唯一 ID，通常可由 name/team 组合形成  |
| `name`      | 成员名称，例如 `backend-reviewer`         |
| `agentType` | Agent 类型，例如内置 Agent 或自定义 Agent |
| `model`     | 该成员使用的模型                          |
| `color`     | 终端或 UI 展示颜色                        |
| `joinedAt`  | 加入团队时间                              |

这部分解决的是：

```
这个 teammate 是谁？
它在团队里叫什么？
它是什么类型的 Agent？
```

------

2. 会话和工作区信息

| 字段           | 含义                               |
| -------------- | ---------------------------------- |
| `cwd`          | 当前工作目录                       |
| `worktreePath` | Git worktree 隔离目录，可选        |
| `sessionId`    | 该成员自己的会话 ID                |
| `tmuxPaneId`   | 如果使用 tmux 后端，对应的 pane ID |

这部分很重要，因为 Team Mode 的 Teammate 不是单纯函数调用，而是可以保留自己的工作上下文。

尤其是：

```
sessionId = 这个 teammate 的独立对话/执行上下文
cwd = 它在哪个目录工作
worktreePath = 是否有独立 Git 工作区
```

如果有 worktree 隔离，就可以让不同 teammate 在不同分支或目录里并行改代码，降低互相覆盖的风险。

------

3. 后端和运行状态

| 字段               | 含义                                               |
| ------------------ | -------------------------------------------------- |
| `backendType`      | 当前成员使用的执行后端：tmux / iterm2 / in-process |
| `isActive`         | 当前成员是否活跃                                   |
| `mode`             | 当前成员模式，例如工作中、空闲、关闭等             |
| `planModeRequired` | 是否要求先进入计划模式                             |
| `subscriptions`    | 订阅的消息或事件类型                               |

这部分解决的是：

```
这个 teammate 现在怎么运行？
是否还活着？
是否可以继续接收任务？
```

------

### 3 Team Mode 的核心工作流

Team Mode 的流程可以拆成八步。

```
1. TeamCreate 创建团队
2. TaskCreate 创建团队任务
3. Agent Tool 使用 team_name + name 创建 teammate
4. TaskUpdate 将任务分配给指定 teammate
5. Teammate 独立执行任务
6. Teammate 完成后发送 idle notification
7. Leader 通过 SendMessage 继续派活
8. Leader 发送 shutdown_request 优雅关闭 teammate
```

### 4 Team Mode 和普通 Subagent 的区别

| 维度       | 普通 Subagent      | Team Mode Teammate                  |
| ---------- | ------------------ | ----------------------------------- |
| 生命周期   | 临时，一次任务为主 | 持久，可长期存在                    |
| 身份       | 通常不强调固定名称 | 有固定 name / agentId               |
| 会话       | 任务结束后通常结束 | 有独立 sessionId，可延续            |
| 任务管理   | 偏即时调用         | 可结合 TaskCreate / TaskUpdate 管理 |
| 通信方式   | 返回结果为主       | SendMessage 持续通信                |
| 完成后状态 | 通常结束           | 进入 idle，可继续派活               |
| 配置持久化 | 弱                 | 写入 team config                    |
| 适用场景   | 单次任务拆解       | 长期协作、多角色团队                |

------

### 5 Team Mode 和 Coordinator Mode 的区别

这块你原来的表格方向是对的，但可以写得更精准。

| 维度        | Team Mode                                  | Coordinator Mode                               |
| ----------- | ------------------------------------------ | ---------------------------------------------- |
| 核心目标    | 维护一个长期存在的 Agent 团队              | 自动拆解并调度一次复杂任务                     |
| Worker 身份 | 有稳定 teammate 身份，记录在 team config   | 更偏动态 Worker，围绕当前任务创建              |
| 生命周期    | 可跨多个任务持续存在，完成后可 idle        | 多数围绕任务生命周期运行                       |
| 管理方式    | Leader 手动创建成员、分配任务、持续派活    | Coordinator 自动创建 Agent、发送消息、停止任务 |
| 任务模型    | 更强调团队任务、owner、成员状态            | 更强调任务拆解、并发执行、结果回收             |
| 通信机制    | SendMessage、idle notification、文件邮箱等 | SendMessage、task-notification                 |
| 执行后端    | 常结合 tmux / iTerm2 做可视化团队协作      | 更关注调度逻辑，不一定强调可视化团队           |
| 适用场景    | 长期项目、多角色协作、持续修改代码         | 大任务自动拆解、并行分析、阶段性执行           |

最核心区别是：

```
Team Mode 关注“团队是否能长期存在”；
Coordinator Mode 关注“任务是否能自动拆解并发执行”。
```

## 十二、三大执行后端：InProcess / Tmux / iTerm2

Claude Code 的 Worker 不一定都在同一种环境里执行。它支持多种后端。

### 1. InProcess 后端

InProcess 是最轻量的执行方式：所有 Worker 都在同一个 Node.js 进程内运行。

```text
Leader Process
  ├── Worker A：AsyncLocalStorage Context A
  ├── Worker B：AsyncLocalStorage Context B
  └── Worker C：AsyncLocalStorage Context C
```

特点：

- 启动快；
- 无需额外终端；
- 通过 `AsyncLocalStorage` 做上下文隔离；
- 权限请求可以直接走 Leader 的权限弹窗队列；
- 适合非交互模式或轻量并发。

### 2. Tmux 后端

Tmux 后端中，每个 Worker 是独立 Claude CLI 进程，运行在 tmux pane 里。

特点：

- 进程隔离更强；
- 适合交互式终端团队协作；
- 可以分屏观察 Worker；
- 通过文件邮箱通信；
- 支持隐藏 / 显示 pane；
- 需要处理 pane 创建锁、shell 初始化延迟等工程细节。

### 3. iTerm2 后端

iTerm2 后端通过 iTerm2 自动化能力创建分屏 Worker。

特点：

- 适合 macOS + iTerm2 用户；
- 每个 Worker 独立 pane；
- 通过文件邮箱通信；
- 一些 tmux 特有能力可能不可用，例如 hide/show pane。

### 4. 后端选择逻辑

大致可以理解为：

```text
如果当前在 tmux 内 → 使用 Tmux
否则如果在 iTerm2 且可用 → 使用 iTerm2
否则如果系统有 tmux → 使用 Tmux
否则如果非交互模式 → 使用 InProcess
否则根据配置回退或报错
```

---

## 十三、文件邮箱与 SendMessage 通信协议

Claude Code 的 Agent 间通信并不是所有场景都走内存。对于独立进程 / pane Worker，需要跨进程通信，因此使用文件邮箱。

### 1. 文件邮箱结构

每个 Agent 有一个 JSON 文件邮箱：

```text
~/.claude/teams/{team_name}/inboxes/{agent_name}.json
```

消息结构示意：

```typescript
type TeammateMessage = {
  from: string
  text: string
  timestamp: string
  read: boolean
  color?: string
  summary?: string
}
```

### 2. 文件邮箱核心操作

| 操作 | 作用 |
|---|---|
| `writeToMailbox()` | 写入消息，通常需要文件锁避免并发写冲突 |
| `readMailbox()` | 读取全部消息 |
| `readUnreadMessages()` | 读取未读消息 |
| `markMessagesAsRead()` | 标记消息已读 |

### 3. 为什么需要文件锁

多个 Agent 可能同时给同一个 Worker 发消息，如果直接写 JSON 文件，可能出现：

- 写入覆盖；
- JSON 半截损坏；
- 消息顺序错乱；
- 已读状态丢失。

所以写邮箱需要原子写入和文件锁。

### 4. SendMessage 路由逻辑

`SendMessage` 根据目标地址选择不同通道：

```text
SendMessage(to)
  │
  ├── to = "bridge:<session-id>"
  │      └── 跨机器 / 远程控制通道
  │
  ├── to = "uds:<socket>"
  │      └── Unix Domain Socket 本地通信
  │
  ├── to = "*"
  │      └── 广播到所有团队成员邮箱
  │
  └── to = "<agent-name>"
         │
         ├── InProcess running：写内存 pendingMessages
         ├── InProcess stopped：resumeAgentBackground()
         └── Pane Worker：写文件邮箱
```

### 5. 关键原则

```text
Agent 的普通文本输出不会自动被其他 Agent 看到。Agent 间通信必须通过 SendMessage。
```

这点非常重要。否则多 Agent 会变成一堆 Agent 各说各话，缺少明确通信边界。

---

## 十四、权限委托系统

多 Agent 场景下，Worker 可能需要执行高风险工具，例如写文件、执行命令、访问网络等。Claude Code 的策略是：Worker 不直接向用户弹权限，而是把权限请求委托给 Leader。

### 1. 权限请求流程

```text
Worker 准备执行敏感工具
    │
    ├── 尝试自动分类 / 自动批准
    │
    ├── 不能自动批准
    │
    ├── 创建 PermissionRequest
    │
    ├── 注册回调，避免响应先到导致竞态
    │
    ├── 发送 permission_request 到 Leader
    │
    ├── Worker 显示 waiting for leader
    │
    ├── Leader UI 展示权限确认
    │
    ├── 用户批准 / 拒绝
    │
    ├── Leader 发送 permission_response
    │
    └── Worker 收到响应后继续或终止
```

### 2. InProcess 优化

如果 Worker 是 InProcess 模式，则不一定需要文件邮箱来传权限请求，可以直接通过 Leader Permission Bridge 把权限请求推到 Leader 的权限 UI 队列。

好处：

- 减少文件 I/O；
- 保持与主 Agent 工具权限确认一致的 UI；
- 权限对话可带 Worker 标识，用户知道是谁在请求权限。

### 3. 权限设计意义

这套机制解决了三个问题：

1. Worker 不能绕过用户授权；
2. 用户只需要在 Leader 侧做统一决策；
3. 多 Worker 并发请求权限时仍然可追踪、可归因。

---

## 十五、Worktree 隔离机制

当 Worker 需要修改代码时，只做上下文隔离还不够，因为多个 Worker 可能同时改同一份工作区。Claude Code 可以通过 Git worktree 给 Worker 创建独立代码工作区。

### 1. 创建流程

```text
Agent spawn 时 isolation = 'worktree'
  │
  ├── 生成 slug：agent-{agentId前缀}
  ├── 校验 slug，防止路径穿越
  ├── 创建路径：.claude/worktrees/<slug>
  ├── 创建分支：worktree-<slug>
  ├── git worktree add -B worktree-<slug>
  └── 执行 post setup：复制配置、hooks、符号链接等
```

### 2. 清理流程

```text
Agent 完成
  │
  ├── 检查 worktree 是否有改动
  │
  ├── 有改动：保留 worktree，并在 task-notification 中报告路径和分支
  │
  └── 无改动：自动 remove worktree
```

### 3. 价值

Worktree 隔离解决的是代码层面的并发冲突：

- 多个 Worker 可以同时尝试不同方案；
- 验证 Worker 可以在独立分支检查结果；
- 修改不会直接污染用户当前工作区；
- 有改动时保留现场，方便人工 review。

---

## 十六、Worker 完整生命周期

可以把 Worker 的生命周期分为五个阶段。

### 1. 创建阶段

```text
Leader 调用 Agent Tool
  │
  ├── 生成 agentId
  ├── 加载 AgentDefinition
  ├── 过滤工具
  ├── 创建隔离上下文
  ├── 注册任务状态
  ├── 注册通信地址
  └── 启动执行后端
```

### 2. 启动阶段

不同后端启动方式不同：

| 后端 | 启动方式 |
|---|---|
| InProcess | 在当前进程中启动 async runner |
| Tmux | 创建 tmux pane，发送 claude CLI 命令 |
| iTerm2 | 创建 iTerm2 split pane，启动 CLI |

### 3. 执行阶段

Worker 执行 `runAgent()`：

```text
runAgent()
  ├── 解析模型
  ├── 创建 subagent context
  ├── 初始化 Agent 专属 MCP server
  ├── 解析工具集
  ├── 构建系统提示词
  ├── 进入 query() agentic loop
  ├── 持续处理工具调用和消息
  └── 生成最终结果
```

### 4. 通信阶段

Worker 运行过程中可以：

- 读取文件邮箱；
- 处理 Leader 发送的新消息；
- 发送权限请求；
- 给其他 Worker 发 SendMessage；
- 完成后发送 idle notification 或 task-notification。

### 5. 终止阶段

终止方式包括：

| 方式 | 说明 |
|---|---|
| 正常完成 | 生成结果并发送 task-notification |
| 优雅关闭 | 收到 shutdown_request 后退出 |
| 强制终止 | Leader 调用 TaskStop 或 kill pane |
| 异常失败 | 标记 failed 并回传错误信息 |

---

## 十七、Claude Code 多 Agent 设计原则

### 原则 1：上下文隔离要按字段粒度设计

不要简单地全共享或全复制。每个状态都要判断：

- 子 Agent 是否需要？
- 共享是否会污染父 Agent？
- 不共享是否会导致断联？
- 是否需要只读、克隆、屏蔽、桥接？

### 原则 2：通信走消息，不走同步函数调用

消息驱动的好处：

- 支持异步；
- 支持并发；
- 支持后台任务；
- 支持任务恢复；
- 支持跨进程通信；
- 与 LLM 对话历史天然兼容。

### 原则 3：工具权限必须分级控制

不同 Agent 应该拥有不同工具集：

- Explore 只读；
- Plan 只规划；
- verification 独立验证；
- Worker 不应继续派 Worker；
- Coordinator 只保留协调工具；
- 自定义 Agent 更严格；
- 后台 Agent 走白名单。

### 原则 4：并行优先，但需要 Coordinator 合成

多 Agent 的价值主要来自并行，但并行不是把任务随便扔出去。Coordinator 必须：

- 明确拆分；
- 控制 Worker 边界；
- 收敛中间结果；
- 亲自理解和合成；
- 再给实现 Worker 明确规格。

### 原则 5：缓存友好也是架构能力

生产级 Agent 不只要“能跑”，还要考虑成本和延迟。

Fork Subagent 的启示是：

- prompt 前缀要稳定；
- 工具定义顺序要稳定；
- 动态上下文要可控；
- 能复用父上下文时尽量复用；
- 成本优化会反过来扩大 Agent 可用边界。

### 原则 6：扁平结构优于无限递归

Worker 不应该无限创建 Worker。否则会出现：

- token 爆炸；
- 状态难追踪；
- 权限链路混乱；
- 任务无法收敛。

更推荐：

```text
一个 Coordinator + 多个 Worker
```

而不是：

```text
Agent → Agent → Agent → Agent → ...
```

### 原则 7：权限、任务、通信都要可追踪

工业级多 Agent 不能只看结果，还要能回答：

- 谁创建了这个 Worker？
- 它用了哪些工具？
- 消耗了多少 token？
- 什么时候开始和结束？
- 谁批准了权限？
- 它修改了哪些文件？
- 它的 worktree 是否保留？
- 它为什么失败？

