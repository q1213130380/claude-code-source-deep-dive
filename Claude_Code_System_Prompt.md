# Claude Code System Prompt 

> 本文重点解释：Claude Code 一次请求中，`system`、`messages`、`tools` 分别放什么；System Prompt 为什么拆成静态段和动态段；哪些内容走 Prompt Cache；CLAUDE.md / MEMORY.md 到底注入在哪里。

---

## 1. 总体结构

Claude Code 发给 Claude API 的请求，不是只有用户输入，而是一个完整结构：

```json
{
  "model": "claude-sonnet-4-...",
  "system": [
    {
      "type": "text",
      "text": "静态 System Prompt",
      "cache_control": { "scope": "global" }
    },
    {
      "type": "text",
      "text": "动态 System Prompt",
      "cache_control": null
    }
  ],
  "messages": [
    {
      "role": "user",
      "content": "<system-reminder>CLAUDE.md / MEMORY.md / currentDate...</system-reminder>"
    },
    {
      "role": "user",
      "content": "帮我看看 auth 模块的 bug"
    }
  ],
  "tools": [
    {
      "name": "Read",
      "description": "Reads a file...",
      "input_schema": {}
    }
  ]
}
```

可以简化成：

```text
Claude API request
├── system
│   ├── attribution / CLI prefix
│   ├── 静态 System Prompt：Claude Code 公共规则，适合 Prompt Cache
│   ├── 动态 System Prompt：Memory 机制、环境信息、SkillTool 使用规则、MCP instructions 等
│   └── System Context：gitStatus、cacheBreaker 等
├── messages
│   ├── User Context：CLAUDE.md / MEMORY / currentDate
│   ├── Skills/Commands Context：skill_listing、skill_discovery、/skill 展开内容
│   ├── Attachments Context：文件、图片、MCP resource、@mention、deferred tools 等
│   ├── Runtime Meta Context：queued commands、hook feedback、team context、date change 等
│   ├── 用户真实输入
│   ├── 历史 user / assistant 对话
│   └── tool_use / tool_result 因果链
└── tools
    └── Read / Bash or PowerShell / Edit / Grep / Glob / SkillTool / MCP tools 等 schema
```

---

attribution / CLI prefix：

```
x-anthropic-billing-header: cc_version=1.2.3.abcdef12; cc_entrypoint=cli;

You are Claude Code, Anthropic's official CLI for Claude.
```

```
messages
├── User Context
│   CLAUDE.md / MEMORY / currentDate 等用户或项目级上下文。
│   通常以 <system-reminder> 的 user meta message 注入，让模型知道项目规则和日期。

├── Skills/Commands Context
│   skill_listing：告诉模型当前有哪些 skills 可用。
│   skill_discovery：根据当前任务推荐相关 skills。
│   /skill 展开内容：调用某个 skill 后，把该 skill 的完整说明塞进 messages。

├── Attachments Context
│   用户附带或系统解析出的上下文。
│   包括文件内容、图片、PDF、MCP resource、@mention 文件、deferred tools 列表等。

├── Runtime Meta Context
│   运行过程中系统临时塞给模型的提醒。
│   比如 queued commands、hook feedback、team context、date change、用户中断等。

├── 用户真实输入
│   用户真正输入的问题、指令、文本、图片等。
│   这是当前轮的主要任务来源。

├── 历史 user / assistant 对话
│   之前轮次的用户消息和 assistant 回复。
│   用来保持上下文连续性。

└── tool_use / tool_result 因果链
    assistant 请求调用工具时产生 tool_use。
    工具执行结果以 tool_result 回填到 user role message。
    Claude API 需要这条链保持完整。
```

```
tools
└── 工具 schema
    顶层 tools 字段，告诉模型“当前能调用哪些工具、每个工具怎么传参”。

    Read：读文件。
    Bash / PowerShell：执行 shell 命令。
    Edit：修改文件。
    Grep：搜索文件内容。
    Glob：按文件名/路径匹配文件。
    SkillTool：调用 skill，把对应 skill prompt 展开进 messages。
    MCP tools：外部 MCP server 提供的工具，比如 GitHub、Slack、数据库等。
```



## 2. system、messages、tools 的区别

### 2.1 system：真正的 System Prompt

`system` 字段告诉模型：

- 你是谁；
- 你应该遵守什么行为规则；
- 你应该如何使用工具；
- 你应该如何处理代码任务；
- 你应该保持什么输出风格；
- 当前环境有哪些系统级约束。

在 Claude Code 中，System Prompt 不是一个单独字符串，而是多个 block 拼接而成。不同 block 可以使用不同缓存策略。

---

### 2.2 messages：对话历史和 User Context

`messages` 包含：

- Claude Code 注入的 User Context；
- 用户真实输入；
- assistant 回复；
- tool_use；
- tool_result；
- 历史对话。

其中 `CLAUDE.md` / `MEMORY.md` 通常不是直接放进 `system`，而是包装成一条特殊 user message：

```xml
<system-reminder>
As you answer the user's questions, you can use the following context:

# claudeMd
...

# memory
...

# currentDate
...

IMPORTANT: this context may or may not be relevant to your tasks.
</system-reminder>
```

它虽然是 `role: user`，但不是真正的用户提问，而是 Claude Code 注入的元数据上下文。

---

### 2.3 tools：工具定义

`tools` 是 API 请求的顶层字段，不属于 `system`，也不属于 `messages`。

它告诉模型：

- 当前有哪些工具可以调用；
- 每个工具的用途是什么；
- 每个工具需要什么参数。

例如：

```json
{
  "name": "Read",
  "description": "Reads a file from the local filesystem...",
  "input_schema": {
    "type": "object",
    "properties": {
      "file_path": { "type": "string" },
      "offset": { "type": "number" },
      "limit": { "type": "number" }
    },
    "required": ["file_path"]
  }
}
```

可以这样记：

```text
system   = 规则和边界
messages = 对话历史和上下文
tools    = 可调用工具及参数 schema
```

---

## 3. System Prompt 的组成

Claude Code 的 System Prompt 可以拆成：

```text
System Prompt
├── 计费头 / attributionHeader
│   └── cacheScope: null
├── CLI 前缀 / cliPrefix
│   └── cacheScope: null
├── 静态 System Prompt
│   └── cacheScope: 'global'
├── 动态 System Prompt
│   └── cacheScope: null
└── System Context
    └── gitStatus 等运行态信息，通常追加在最后
```

---

## 4. 静态 System Prompt

静态 System Prompt 是 Claude Code 的公共基础规则，通常包括：

1. 身份介绍：你是 Claude Code；
2. 系统规则：输出内容、工具使用边界；
3. 任务处理规则：如何处理软件工程任务；
4. 行动谨慎原则：如何处理可逆/不可逆操作；
5. 工具使用偏好：例如优先 Read/Edit，而不是 Bash cat/sed；
6. 代码风格和安全注意事项；
7. 语气和输出风格；
8. 输出效率指南。

这些内容的特点是：

```text
对所有用户基本一样；
对所有项目基本一样；
对同一版本 Claude Code 基本稳定；
适合作为公共 prompt 前缀缓存。
```

所以它会被标记为：

```ts
cacheScope: 'global'
```

对应 API 请求里类似：

```json
{
  "type": "text",
  "text": "You are Claude Code...",
  "cache_control": { "scope": "global" }
}
```

---

## 5. 动态 System Prompt

动态 System Prompt 也是 `system` 字段的一部分，但它不走 API 的 global Prompt Cache。

它通常包括：

| 内容 | 说明 |
|---|---|
| Session 指引 | 当前会话可用能力、Agent 行为说明 |
| Memory 行为规则 | 告诉模型如何保存、访问、更新记忆 |
| 环境信息 | cwd、OS、shell、模型名等 |
| 语言偏好 | 用户当前语言偏好 |
| 输出样式配置 | 当前输出风格 |
| MCP 指令 | MCP server 相关说明 |
| Scratchpad 指令 | 暂存区相关规则 |
| Token 预算信息 | 上下文预算提示，依赖 feature 开关 |

注意：

```text
动态段的“不缓存”，指的是不进入 Anthropic API Prompt Cache；
不是说 Claude Code 本地每轮都重新计算。
```

很多动态 section 在 Claude Code 本地会通过 `memoize` 缓存，所以会话内可能只计算一次。

但因为它们发送给 API 时是：

```ts
cacheScope: null
```

所以通常仍然按普通 input token 处理。

---

## 6. System Context：追加在最后的运行态上下文

原始结构里还有一个容易忽略的部分：

```text
+ System Context（git status 等，追加在最后）
```

例如：

```text
# System Context
gitStatus: On branch main, 2 files changed
```

System Context 用来把当前运行态信息补充给模型，例如：

- 当前 git 分支；
- 当前工作区是否有修改；
- 当前仓库状态；
- 其他运行态上下文。

它虽然属于系统级上下文，但不是公共静态规则。

所以要注意：

```text
System Context 通常追加在 System Prompt 后面；
它和当前项目/当前时刻相关；
不应该进入 cacheScope: 'global' 的静态缓存段。
```

---

## 7. 为什么要拆静态段和动态段

拆分的核心目的不是语义分类，而是缓存优化。

更准确地说：

```text
静态段 = 适合跨用户、跨项目、跨会话复用的公共前缀
动态段 = 不适合放进 global Prompt Cache 的会话相关内容
```

如果把所有内容都混在一起：

```text
Claude Code 固定规则
+ 当前工作目录
+ 当前 git status
+ 当前 MCP 状态
+ 当前语言偏好
```

那么只要后面的动态信息变一点，整个前缀就可能无法稳定命中缓存。

所以 Claude Code 把它拆开：

```text
[公共固定规则] → cacheScope: 'global'
[会话/环境相关内容] → cacheScope: null
```

这样可以保证最稳定、最通用的那部分 prompt 更容易复用缓存。

---

## 8. Prompt Cache 和 memoize 的区别

这里有两个“缓存”，但不是一回事。

| 对比项 | Prompt Cache | memoize |
|---|---|---|
| 发生位置 | Anthropic API 服务端 | Claude Code 本地进程 |
| 缓存对象 | prompt 前缀 token | 函数返回值 / 字符串 |
| 是否影响 API 计费 | 影响 | 不直接影响 |
| 典型对象 | 静态 System Prompt | 动态 section 的拼接结果 |
| 关键词 | `cache_control` / `cacheScope` | `memoize` |

一句话：

```text
Prompt Cache 省的是 API 侧重复处理成本；
memoize 省的是 Claude Code 本地重复计算成本。
```

因此：

```text
动态段即使本地 memoize，也不代表 API 侧按缓存价计费；
只有带 cache_control / cacheScope: 'global' 的 block 才参与 API Prompt Cache。
```

---

## 9. Prompt Cache 的计费逻辑

计费不是由“静态/动态”这个名字决定，而是由 API 请求里的 `cache_control` 决定。

| 类型 | 含义 | 计费方式 |
|---|---|---|
| 普通 input tokens | 没有命中缓存的普通输入 | 按模型正常 input 价格 |
| cache write tokens | 第一次写入缓存 | 通常高于普通 input 价格 |
| cache read tokens | 后续命中缓存读取 | 通常低于普通 input 价格 |
| output tokens | 模型输出 | 按模型正常 output 价格 |

准确理解：

```text
cacheScope: 'global'
  如果服务端已有完全相同缓存 → cache read
  如果服务端没有命中缓存 → cache write

cacheScope: null
  不走 API Prompt Cache
  通常按普通 input token 处理
```

所以：

```text
静态段通常走 Prompt Cache；
动态段通常不走 Prompt Cache；
但真正决定因素是 cache_control / cacheScope。
```

---

## 10. splitSysPromptPrefix 的作用

源码里类似通过 `splitSysPromptPrefix()` 切分 System Prompt。

核心思路是：

```text
找到 SYSTEM_PROMPT_DYNAMIC_BOUNDARY
  ↓
边界之前 = 静态内容
边界之后 = 动态内容
  ↓
静态内容标记 cacheScope: 'global'
动态内容标记 cacheScope: null
```

简化后的返回结构：

```ts
return [
  { text: attributionHeader, cacheScope: null },
  { text: cliPrefix, cacheScope: null },
  { text: staticContent, cacheScope: 'global' },
  { text: dynamicContent, cacheScope: null },
]
```

这段逻辑的本质是：

```text
不是把 System Prompt 简单拼成一个字符串；
而是拆成多个带缓存策略的 block。
```

---

## 11. User Context 的注入方式

`CLAUDE.md` / `MEMORY.md` / `currentDate` 通常通过 User Context 注入。

流程可以简化成：

```text
getUserContext()
  ↓
读取 CLAUDE.md / MEMORY.md / currentDate
  ↓
拼成 contextText
  ↓
包装成 <system-reminder>...</system-reminder>
  ↓
作为 messages 第一条 user message 注入
```

所以：

```text
CLAUDE.md / MEMORY.md 会影响模型行为；
但它们不是严格意义上的 System Prompt；
因为它们不在 API 请求的 system 字段里。
```

---

## 12. 为什么 CLAUDE.md 不直接放进 System Prompt

主要原因：

1. `CLAUDE.md` 是项目级规则，不同项目不同；
2. 内容可能比较大；
3. 放进 System Prompt 会破坏静态段的 global cache；
4. 它更适合作为 User Context 注入；
5. 它不应该和 Claude Code 的公共身份规则混在一起。

更合理的分工是：

```text
System Prompt：
  Claude Code 的公共行为规则

User Context：
  当前项目的 CLAUDE.md / rules / MEMORY.md / currentDate

User Message：
  用户这一次真正要做什么
```

---

## 13. Memory 最容易混的点

Memory 相关内容分散在两个位置，但职责不同。

---

### 13.1 System Prompt 动态部分：Memory 行为规则

这里注入的是“怎么使用记忆”的规则，不是真实记忆数据。

例如：

```text
你有一个持久化 memory 目录；
如何保存 memory；
memory 分为 user / feedback / project / reference 四类；
什么时候应该保存；
什么时候不应该保存；
保存后要更新 MEMORY.md 索引；
访问 memory 前要验证是否过期。
```

它的特点：

```text
内容是规则模板；
不应该包含用户真实记忆；
属于 system 动态部分；
cacheScope: null；
可能本地 memoize。
```

---

### 13.2 User Context：MEMORY.md 真实内容

这里注入的才是真实记忆索引。

例如：

```text
# MEMORY.md
- [用户偏好用中文回答](user_language.md)
- [项目使用 Go + React monorepo](project_stack.md)
- [测试时不要 mock 数据库](feedback_testing.md)
```

它的特点：

```text
内容是真实用户/项目数据；
和 CLAUDE.md 一起作为 User Context 注入；
被包装在 <system-reminder> 中；
属于 messages，不属于 system。
```

---

### 13.3 两者对比

| 对比项 | Memory 行为规则 | MEMORY.md 真实内容 |
|---|---|---|
| 位置 | system 动态部分 | messages 第一条 User Context |
| 内容 | 固定规则模板 | 真实记忆索引 |
| 是否包含用户数据 | 不应该包含 | 包含 |
| 作用 | 告诉模型怎么用记忆 | 告诉模型记忆里有什么 |
| 是否严格属于 System Prompt | 是 | 否 |

一句话：

```text
规则告诉模型“怎么用记忆”；
数据告诉模型“记忆里有什么”。
```

---

## 14. 注意：完整示例里的 MEMORY.md 内容可能是简化展示

如果完整请求示例里出现了：

```text
## Current MEMORY.md contents:
- [用户是高级后端工程师](user_role.md)
- [不要mock数据库](feedback_testing.md)
```

但后文又说：

```text
MEMORY.md 的实际内容不在 System Prompt；
而是和 CLAUDE.md 一起作为第一条 User Message 注入。
```

这两个地方看起来会冲突。

更严谨的理解是：

```text
完整示例可能是为了展示模型最终能看到哪些信息，做了简化写法；
机制上应该以“Memory 行为规则在 System Prompt，MEMORY.md 真实内容在 User Context”为准。
```

所以不要把这两类内容混为一谈。

---

## 15. 端到端结构示例

当用户输入：

```text
帮我看看 auth 模块的 bug
```

请求结构可以理解成：

```text
请求
├── model
│   └── claude-sonnet-...
├── system
│   ├── 计费头：cacheScope null
│   ├── CLI 前缀：cacheScope null
│   ├── 静态 System Prompt：cacheScope global
│   ├── 动态 System Prompt：cacheScope null
│   └── System Context：gitStatus 等
├── messages
│   ├── Message 0：<system-reminder>CLAUDE.md / MEMORY.md / currentDate...</system-reminder>
│   └── Message 1：帮我看看 auth 模块的 bug
└── tools
    ├── Read
    ├── Bash
    ├── Edit
    ├── Grep
    ├── Glob
    └── ...
```

如果模型返回 `tool_use`，Claude Code 会执行工具，把 `tool_result` 追加到 `messages`，然后继续下一轮 API 请求。

---

## 16. 易混淆点总结

### 16.1 静态内容和动态内容都是 System Prompt 吗

是。

只要在 API 请求的 `system` 字段里，就属于严格意义上的 System Prompt。

区别是：

```text
静态 System Prompt：cacheScope: 'global'
动态 System Prompt：cacheScope: null
```

---

### 16.2 动态段为什么叫动态，明明很多内容会话内不变

因为“动态”不是指每轮都会变化，而是指：

```text
它不适合作为跨用户、跨项目复用的公共静态 prompt cache。
```

动态段里很多内容会被本地 memoize，但 API 侧不走 global Prompt Cache。

---

### 16.3 CLAUDE.md / MEMORY.md 是不是 System Prompt

严格来说不是。

它们通常通过 `<system-reminder>` 作为第一条 user message 注入，属于 User Context，不属于 API 请求的 `system` 字段。

---

### 16.4 tools 是不是 System Prompt

不是。

`tools` 是 API 请求的顶层字段。

它不是 System Prompt，但模型会看到工具名称、描述和参数 schema，并基于这些信息决定是否发起 `tool_use`。

---

## 17. 最终结论

```text
System Prompt 静态段：
  Claude Code 公共规则，cacheScope: global，可能走 Prompt Cache。

System Prompt 动态段：
  会话/环境相关规则，cacheScope: null，不走 API global cache，但本地可能 memoize。

System Context：
  gitStatus 等运行态上下文，追加在 System Prompt 后面，通常不进入静态缓存段。

User Context：
  CLAUDE.md / MEMORY.md / currentDate 等，通过 system-reminder 作为 user message 注入。

Tools：
  顶层工具定义，不是 System Prompt，但模型可以看到并调用。

Messages：
  用户输入、历史对话、工具调用和工具结果。
```

一句话总结：

```text
Claude Code 的请求拼接不是简单把所有内容塞进一个 System Prompt；
而是把公共规则、会话环境、项目上下文、记忆内容、工具定义分开放在不同字段里，
再通过 cacheScope 控制哪些内容可以走 Prompt Cache。
```
