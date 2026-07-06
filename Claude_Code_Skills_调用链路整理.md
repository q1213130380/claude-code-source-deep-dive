# Claude Code Skills 调用链路整理

> 本文用于说明 Claude Code 中 `skills` 的加载、注册、暴露、调用与执行流程。  
> 核心结论：**skill 不是直接暴露给模型的 API Tool，而是先被加载成 `Command`，再由统一的 `SkillTool` 按名称调用并展开到上下文中。**

---

## 1. 总体结论

Claude Code 的 skill 调用链路可以先按这条主线理解：

```text
1. 启动或刷新时扫描 SKILL.md
2. 每个 SKILL.md 被加载成 Command(type: "prompt")
3. 所有 skill Command 汇入 commands 列表
4. API tools schema 里只暴露一个 Skill 工具
5. 可用 skills 列表通过 messages / system-reminder 给模型看
6. 模型调用 Skill 工具，并传入 skill 名称
7. SkillTool 从 commands 列表里找到对应 Command
8. inline skill 展开成 newMessages，塞回当前对话上下文
9. fork skill 启动子 agent，并返回子 agent 执行结果
10. 模型继续按 skill 指令调用其他工具完成任务
```

如果压缩成一句话：

```text
SKILL.md 不是直接变成 API tool，而是先变成 Command；API 工具调用层使用的是 `Skill` 这个统一入口，业务 skill 名字通过 `input.skill` 传给 `SkillTool`。
```

更完整的技术链路是：

```text
SKILL.md
  ↓
Command(type: "prompt")
  ↓
commands 全局列表
  ↓
SkillTool
  ↓
展开成 newMessages
  ↓
进入后续对话上下文
  ↓
模型继续按 skill 指令执行任务
```

也就是说：

```text
skill 属于 Command 系统
SkillTool 属于 Tool 系统
SkillTool 负责按名字找到并启动具体 skill
```

后面各节都是在解释这条链路里的每一步。

---

## 2. Skill 的来源

启动或刷新时，Claude Code 会扫描多个来源中的 skill 文件。

常见来源包括：

```text
用户目录 skills
项目 .claude/skills
managed policy skills
--add-dir 指定目录
插件提供的 skills
bundled skills
```

一个 skill 通常对应一个目录和一个 `SKILL.md` 文件：

```text
.claude/skills/review-code/SKILL.md
```

更完整的 skill 目录通常可以长这样：

```text
your-skill-name/
├── SKILL.md
├── scripts/
│   └── extract.py
├── references/
│   └── REFERENCE.md
└── assets/
    └── template.md
```

其中只有 `SKILL.md` 是注册 skill 必需的入口文件。`scripts/`、`references/`、`assets/` 是可选资源目录，运行时不会被加载器自动全部读进 prompt。

它们的使用方式通常是：

```text
SKILL.md 里写明什么时候读取 references/ 下的文档
SKILL.md 里写明什么时候使用 assets/ 下的模板
SKILL.md 里通过 ${CLAUDE_SKILL_DIR} 引用 scripts/ 下的脚本
```

也就是说：

```text
注册阶段：只读 <skill-name>/SKILL.md
执行阶段：模型按 SKILL.md 指令，按需读取或执行同目录下的资源
```

代码里也体现了这一点：

```text
src/skills/loadSkillsDir.ts:431  固定查找 skillDirPath/SKILL.md
src/skills/loadSkillsDir.ts:435  只读取 SKILL.md 内容
src/skills/loadSkillsDir.ts:466  把 skillDirPath 保存成 baseDir
src/skills/loadSkillsDir.ts:346  注入 "Base directory for this skill: ..."
src/skills/loadSkillsDir.ts:356  替换 ${CLAUDE_SKILL_DIR}
```

核心加载入口：

```text
src/skills/loadSkillsDir.ts:638
```

---

## 3. SKILL.md 会先变成 Command

加载器不会把 `SKILL.md` 直接注册成模型可调用的 tool，而是会读取并解析它。

主要处理内容包括：

```text
frontmatter
正文 prompt
description
allowed-tools
model
context
其他运行配置
```

然后通过 `createSkillCommand()` 把它包装成统一的 `Command` 对象。

关键位置：

```text
src/skills/loadSkillsDir.ts:270
```

可以理解为：

```text
<skill-name>/SKILL.md
  ↓
解析 frontmatter + 正文
  ↓
createSkillCommand()
  ↓
Command(type: "prompt")
```

大致结构类似：

```ts
{
  type: "prompt",
  name: "review-code",
  description: "...",
  allowedTools: [...],
  model: "...",
  context: "inline" | "fork",
  getPromptForCommand(args, context) {
    // 返回展开后的 skill prompt
  }
}
```

---

## 4. 所有 Skill 汇入全局 Command 列表

Skill 不是一套独立系统，它最终会和普通命令、插件命令、workflow 等一起进入全局 `commands` 列表。

合并来源通常包括：

```text
内置命令
普通 slash commands
项目 / 用户 skills
插件 skills
workflow commands
bundled skills
MCP skills（来自 MCP commands 中的 prompt command）
```

汇总入口：

```text
src/commands.ts:353
```

核心理解：

```text
Skill 本质上是 Command[] 里的 PromptCommand
```

也就是说，系统后续查找 skill 时，本质是在 `commands` 里找对应名称的 `Command`。

补充一点：MCP skills 比较特殊。普通本地 / bundled / plugin skills 主要通过 `getCommands()` 汇总；`SkillTool` 实际调用时还会额外从 `AppState.mcp.commands` 合并 `loadedFrom === "mcp"` 的 prompt command。

---

## 5. 模型侧有两类信息：Skill 工具 + skills 列表消息

这里要区分两个概念：

```text
API tools schema
messages / system-reminder 文本
```

在 API `tools` schema 里，具体 skill 不会一个个注册成 tool。

不会是：

```text
Tool: review-code
Tool: commit
Tool: pdf
```

而是统一暴露一个工具：

```text
Tool: Skill
```

工具名常量：

```text
Skill
```

实现位置：

```text
src/tools/SkillTool/SkillTool.ts:331
```

模型要执行某个具体 skill 时，在 API 工具调用层会调用 `SkillTool`，并把 skill 名称作为 `input.skill` 传进去。

但这不代表模型完全看不到具体 skills。

具体 skills 名单会通过 messages 里的系统提醒 / meta message 暴露给模型，例如：

```text
The following skills are available for use with the Skill tool:

- review-code: ...
- commit: ...
```

也就是说：

```text
tools schema 只暴露 Skill 这个统一入口
messages 里会列出当前可用的具体 skills
```

---

## 6. 模型如何知道有哪些 Skill

因为具体 skill 不在 API tools 列表里，所以模型不是靠 tool schema 直接知道 `review-code`、`commit` 这些 skill 名称。

系统会通过 messages / system-reminder 告诉模型：

```text
当前有哪些可用 skills
如果需要使用 skill，请调用 Skill tool
```

因此，skills 的暴露方式更像是：

```text
messages 里列出可用 skill
API tools 只提供 SkillTool 这个统一入口
```

相关代码：

```text
src/utils/attachments.ts:2741
src/utils/messages.ts:3728
src/tools/SkillTool/prompt.ts:189
```

---

## 7. 渐进式披露是如何实现的

渐进式披露最好用一个完整目录来看。

假设有这个 skill：

```text
your-skill-name/
├── SKILL.md
├── scripts/
│   └── extract.py
├── references/
│   └── REFERENCE.md
└── assets/
    └── template.md
```

渐进式披露不是“一次把这个目录全部塞给模型”，而是按需要逐层展开。

### 第一层：先只告诉模型有这个 skill

启动或刷新时，加载器只认这个入口：

```text
your-skill-name/SKILL.md
```

它会读取 `SKILL.md`，解析 frontmatter 和正文，然后包装成 `Command(type: "prompt")`。

但在 skill 列表里，模型最开始看到的不是完整 `SKILL.md`，更不是整个目录，而是类似这样的摘要：

```text
The following skills are available for use with the Skill tool:

- your-skill-name: short description / when-to-use
```

这个摘要主要来自：

```text
Command.name
Command.description
Command.whenToUse
```

相关代码：

```text
src/skills/loadSkillsDir.ts:185
src/skills/loadSkillsDir.ts:270
src/utils/attachments.ts:2661
src/utils/attachments.ts:2675
src/utils/attachments.ts:2741
src/utils/messages.ts:3728
src/tools/SkillTool/prompt.ts:70
```

这一层的目的只是让模型知道“有这个 skill 可以用”。`scripts/`、`references/`、`assets/` 此时都不会被自动读进上下文。

同时，列表还有预算控制：

```text
skill listing 默认只占上下文窗口约 1%
每条 skill 描述最多保留 250 字符
超过预算时会截断描述
```

系统还会记录已经发过哪些 skill 摘要，避免每轮重复塞同一批列表：

```text
sentSkillNames
newSkills = allCommands.filter(cmd => !sent.has(cmd.name))
```

相关代码：

```text
src/utils/attachments.ts:2699
src/utils/attachments.ts:2717
```

### 第二层：调用 skill 后，才展开完整 SKILL.md

当模型调用：

```json
{
  "name": "Skill",
  "input": {
    "skill": "your-skill-name"
  }
}
```

`SkillTool` 才会从 commands 列表里找到 `your-skill-name` 这个 `Command`，然后执行：

```text
command.getPromptForCommand()
```

这一步才把完整 `SKILL.md` 正文展开成模型可见的 prompt。

完整展开时会做这些事：

```text
给 prompt 加上 Base directory for this skill
替换参数
替换 ${CLAUDE_SKILL_DIR}
替换 ${CLAUDE_SESSION_ID}
执行允许的 inline shell command（MCP skill 除外）
```

比如展开后的 prompt 前面会带上：

```text
Base directory for this skill: .../your-skill-name
```

这样模型知道这个 skill 的根目录在哪里。

相关代码：

```text
src/tools/SkillTool/SkillTool.ts:634
src/utils/processUserInput/processSlashCommand.tsx:869
src/skills/loadSkillsDir.ts:344
src/skills/loadSkillsDir.ts:349
src/skills/loadSkillsDir.ts:356
src/skills/loadSkillsDir.ts:365
src/skills/loadSkillsDir.ts:374
```

随后 `processPromptSlashCommand()` 会把展开结果包装成 meta message，并注册 hooks、记录 invoked skill：

```text
src/utils/processUserInput/processSlashCommand.tsx:875
src/utils/processUserInput/processSlashCommand.tsx:885
src/utils/processUserInput/processSlashCommand.tsx:902
```

最后 `SkillTool` 会过滤掉展示用的 command message，把真正要给模型看的内容放进 `newMessages`，注入后续上下文：

```text
src/tools/SkillTool/SkillTool.ts:735
src/tools/SkillTool/SkillTool.ts:766
```

到这里，模型才真正看到 `SKILL.md` 的完整说明。

### 第三层：按 SKILL.md 指令，再看 references / assets / scripts

`references/`、`assets/`、`scripts/` 不是加载器自动披露的内容。它们要靠 `SKILL.md` 里的指令来引导模型按需使用。

例如 `SKILL.md` 可以写：

```text
When you need detailed rules, read ${CLAUDE_SKILL_DIR}/references/REFERENCE.md.
When producing the final output, use ${CLAUDE_SKILL_DIR}/assets/template.md.
When extraction is needed, run python ${CLAUDE_SKILL_DIR}/scripts/extract.py.
```

那么实际阅读顺序就是：

```text
1. 模型先看到 skill_listing 摘要
2. 模型调用 Skill(name = "your-skill-name")
3. SkillTool 展开完整 SKILL.md
4. 模型读到 SKILL.md 里的指令
5. 如果指令要求，再去读取 references/REFERENCE.md
6. 如果指令要求，再去使用 assets/template.md
7. 如果指令要求，再去运行 scripts/extract.py
```

所以“渐进式披露”不是只分两层，而是可以理解成三层：

```text
第一层：skill 摘要列表
第二层：被调用 skill 的完整 SKILL.md
第三层：SKILL.md 指向的 references / assets / scripts
```

代码层面，第一层和第二层有明确实现；第三层不是专门的 skill loader 自动实现，而是通过 `Base directory for this skill` 和 `${CLAUDE_SKILL_DIR}` 让模型能按 `SKILL.md` 指令访问同目录资源。

---

## 8. 模型调用 SkillTool

当模型决定使用某个 skill，例如 `review-code`，它会发起类似下面的工具调用：

```json
{
  "name": "Skill",
  "input": {
    "skill": "review-code",
    "args": "optional args"
  }
}
```

这里要注意：

```text
API tool name: Skill
业务 skill name: review-code

也就是：
调用 SkillTool 这个工具入口
让它去执行 review-code 这个 skill
```

---

## 9. SkillTool.call() 查找对应 Command

`SkillTool.call()` 收到调用后，会根据传入的 skill 名称去全局 commands 列表里找到对应的 `Command`。

主要步骤：

```text
1. 读取 input.skill
2. 规范化名称，例如去掉开头的 /
3. 在 commands 列表里查找同名 Command
4. 判断该 skill 是 inline 还是 fork
5. 处理参数替换和上下文变量
6. 展开 skill 内容
7. 返回 newMessages
```

关键代码位置：

```text
src/tools/SkillTool/SkillTool.ts:580
```

从这里开始，执行会分成两条路径：

```text
context: fork  -> 交给子 agent 执行
默认 inline    -> 展开成当前对话里的 newMessages
```

---

## 10. Inline Skill 的执行方式

大多数 skill 属于 inline 模式。

inline 的意思是：

```text
不启动子 agent
直接把 SKILL.md 展开成当前对话里的新消息
让当前模型继续执行
```

也就是把 `SKILL.md` 的内容变成模型能看到的 prompt message。模型看到这条新消息后，会继续按照 skill 里的说明做事。

典型流程：

```text
SkillTool.call()
  ↓
processPromptSlashCommand()
  ↓
command.getPromptForCommand()
  ↓
展开 SKILL.md
  ↓
生成 newMessages
  ↓
newMessages 进入后续上下文
```

调用点：

```text
src/tools/SkillTool/SkillTool.ts:634
```

展开过程中会处理：

```text
参数替换
${CLAUDE_SKILL_DIR}
hooks 注册
invoked skill 记录
```

`contextModifier` 不是 `processPromptSlashCommand()` 内部完成的，而是 `SkillTool` 在拿到展开结果后，返回 tool result 时附带的上下文修改函数。

---

## 11. Fork Skill 的执行方式

如果 `SKILL.md` 的 frontmatter 中声明了类似配置：

```yaml
context: fork
```

那么这个 skill 会走 fork 执行路径。

fork 的意思是：

```text
启动隔离的子 agent 执行 skill
避免主会话上下文被大量中间过程污染
```

这条路径不会把完整 `SKILL.md` 作为 `newMessages` 注入当前主会话，而是把 skill 交给子 agent，让子 agent 独立执行，再把结果返回给主会话。

判断位置：

```text
src/tools/SkillTool/SkillTool.ts:621
```

典型流程：

```text
SkillTool.call()
  ↓
判断 context: fork
  ↓
executeForkedSkill()
  ↓
创建子 agent
  ↓
子 agent 按 skill prompt 执行
  ↓
把结果返回给主会话
```

适合场景：

```text
复杂分析任务
长流程任务
需要隔离上下文的任务
不希望污染主会话的任务
```

---

## 12. Inline 和 Fork 的返回结果不同

前面已经讲过，`SkillTool.call()` 找到 `Command` 后会分成两条路径：

```text
inline -> 把 skill prompt 注入当前对话
fork   -> 让子 agent 执行 skill，并把执行结果返回主会话
```

### Inline 返回：提示词注入

对 inline skill 来说，`SkillTool` 的 tool result 通常只显示类似内容：

```text
Launching skill: review-code
```

这句话只是告诉模型：

```text
skill 已经启动
```

这段字符串不是 skill 的完整指令。inline 的关键返回物是 `newMessages`：

```text
newMessages
```

`newMessages` 里包含展开后的 `SKILL.md` 内容，并会进入后续上下文。

```text
SkillTool 调用后
  ↓
把 SKILL.md 展开成模型可见的新消息
  ↓
当前模型继续按这些新消息里的指令做事
```

所以 inline skill 的返回更像是：

```text
返回一段提示词，让当前模型继续执行
```

### Fork 返回：执行结果

对 fork skill 来说，`SkillTool` 不会把完整 `SKILL.md` 作为 `newMessages` 注入当前主会话。

它会：

```text
启动子 agent
  ↓
把 skill prompt 交给子 agent
  ↓
子 agent 独立执行
  ↓
把子 agent 的结果返回给主会话
```

所以 fork skill 的返回更像是：

```text
返回子 agent 已经执行完的结果
```

两者区别可以概括为：

```text
inline: 返回提示词，当前模型继续执行
fork:   返回结果，子 agent 已经执行过
```

相关位置：

```text
src/tools/SkillTool/SkillTool.ts:775
src/tools/SkillTool/SkillTool.ts:843
```

---

## 13. Skill 还能修改后续执行上下文

Skill 不只是提示词。它还可以通过 frontmatter 影响后续执行环境。

例如：

```yaml
allowed-tools:
  - Read
  - Edit
model: opus
effort: high
context: inline
```

这些配置会通过 `contextModifier` 影响后续执行。

常见影响包括：

```text
allowed-tools  增加后续自动允许的工具规则
model          临时切换执行模型
effort         调整推理强度
context        决定 inline 或 fork 执行
```

所以 skill 的本质可以理解为：

```text
带有运行配置的提示词命令
```

---

## 14. 用户手动输入 /skill-name 的情况

用户也可以直接输入：

```text
/review-code optional args
```

这会走 slash command 处理链路。

但本质上仍然是：

```text
找到同一个 Command(type: "prompt")
展开对应 SKILL.md
把展开结果放入上下文
```

区别只是触发方式不同：

```text
模型主动调用 skill
  → 走 SkillTool

用户手动输入 /skill-name
  → 走 slash command

最终都指向同一个 Command 定义
```

---

## 15. 完整时序图

```text
启动 / 刷新
  ↓
扫描 skill 来源目录
  ↓
读取 <skill-name>/SKILL.md
  ↓
解析 frontmatter 和正文
  ↓
createSkillCommand()
  ↓
生成 Command(type: "prompt")
  ↓
汇入全局 commands 列表
  ↓
messages / system-reminder 告诉模型有哪些 skills
  ↓
API tools schema 只暴露一个 SkillTool
  ↓
模型调用 SkillTool(skill = "review-code")
  ↓
SkillTool 规范化 skill 名称
  ↓
从 commands 中找到 review-code 对应 Command
  ↓
判断 inline / fork
  ↓
inline: 展开成 newMessages
fork: 启动子 agent 执行
  ↓
inline: SkillTool 返回 Launching skill，newMessages 进入后续上下文
fork: SkillTool 返回子 agent 执行结果
  ↓
模型按 skill 指令继续调用其他工具完成任务
```

---

## 16. 核心源码位置速查

| 模块 | 作用 | 关键位置 |
|---|---|---|
| Skill 加载入口 | 扫描并加载 skill 目录 | `src/skills/loadSkillsDir.ts:638` |
| Skill 转 Command | 把 `SKILL.md` 包装成 `Command` | `src/skills/loadSkillsDir.ts:270` |
| Command 汇总 | 合并普通命令、插件、workflow、skills 等 | `src/commands.ts:353` |
| SkillTool 定义 | 在 API tools schema 中暴露统一的 `Skill` 工具 | `src/tools/SkillTool/SkillTool.ts:331` |
| Skill 列表消息 | 通过 meta message / system-reminder 告诉模型有哪些 skills | `src/utils/messages.ts:3728` |
| SkillTool 查找 Command | 根据 skill 名称找到对应 command | `src/tools/SkillTool/SkillTool.ts:580` |
| Fork 判断 | 判断是否走子 agent | `src/tools/SkillTool/SkillTool.ts:621` |
| Inline 展开 | 展开 skill prompt 并处理上下文 | `src/tools/SkillTool/SkillTool.ts:634` |
| 返回 newMessages | 把展开后的 skill 内容送回上下文 | `src/tools/SkillTool/SkillTool.ts:775` |

---

## 17. 一句话总结

Claude Code 的 `skills` 本质上不是一组独立 API tools，而是一组从 `SKILL.md` 加载出来的 `Command(type: "prompt")`。

模型侧在 API tools schema 中只看到一个统一的 `SkillTool`，但具体可用 skills 会通过 messages / system-reminder 文本列出来。当模型调用 `SkillTool` 并传入 skill 名称后，本地系统会从 `commands` 列表中找到对应 skill，展开其 `SKILL.md`，生成 `newMessages` 放回对话上下文。随后模型再按照这些新注入的指令继续调用其他工具完成任务。
