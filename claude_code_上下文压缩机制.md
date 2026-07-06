# Claude Code 上下文压缩机制：四层压缩

# 0. 总览

Claude Code 的上下文压缩不是单一“摘要”动作，而是一套四层递进机制：

```text
用户消息
  ↓
第 1 层：微压缩 Microcompact
  ↓
第 2 层：自动压缩 Auto-Compact
                  ↓
      ┌──────────────────────────────┐
      ↓                              ↓
第 4 层：Session Memory 压缩       第 3 层：传统压缩 Full Compact
      ↓                              ↓
复用已有 Session Memory              Fork Agent 临时生成摘要
```

注意：

```text
层级编号：
第 3 层 = 传统压缩
第 4 层 = Session Memory 压缩

运行时优先级：
Auto-Compact 触发后，先尝试 Session Memory 压缩；
Session Memory 不可用或失败，再回退传统压缩。
```

一句话总结：

> **微压缩负责清理旧工具结果；自动压缩负责判断是否需要压缩；传统压缩负责用 Fork Agent 现场生成摘要；Session Memory 压缩负责复用后台已经维护好的记忆。**

---

# 第 1 层：微压缩 Microcompact

## 1.1 核心思想

微压缩是最轻量的一层。

它的特点是：

```text
不调用 LLM
不生成摘要
纯规则处理
主要清理旧的、大块的工具输出
每轮查询前都会尝试执行
```

它解决的是：

> 工具执行结果可能很大，如果一直完整携带，会大量浪费上下文 token。

---

## 1.2 可压缩工具白名单

典型可压缩工具包括：

```ts
const COMPACTABLE_TOOLS = new Set([
  'Read',
  'Bash',
  'Grep',
  'Glob',
  'WebSearch',
  'WebFetch',
  'Edit',
  'Write',
])
```

不在白名单中的工具，例如 Agent、Skill、MCP 等，一般不会被微压缩。

---

## 1.3 两条子路径

微压缩分成两条路径：

```text
Microcompact
  ├─ A. Time-based Microcompact
  └─ B. Cached Microcompact
```

---

## 1.4 A. Time-based Microcompact

触发条件：

```text
距离上次 assistant 消息超过配置阈值
≈ 服务端 prompt cache 大概率已经过期
```

执行逻辑：

```text
1. 收集所有可压缩工具的 tool_use ID
2. 保留最近 N 个工具结果
3. 将更早的 tool_result 内容替换为：
   [Old tool result content cleared]
4. 不修改 tool_use 块，保持 API 配对结构完整
```

特点：

```text
会修改本次发送给 API 的 messages 视图
不会生成摘要
不会删除 tool_use / tool_result 结构
只是清空旧 tool_result 的正文内容
```

可以理解为：

> 缓存已经冷了，继续重传旧工具结果成本太高，所以直接把旧结果正文清掉。

---

## 1.5 B. Cached Microcompact

Cached Microcompact 发生在 prompt cache 仍然有效时。

触发条件通常包括：

```text
1. CACHED_MICROCOMPACT 特性开关开启
2. 模型支持 cache edits API
3. 当前是主线程查询，不是 fork agent
```

执行逻辑：

```text
1. collectCompactableToolIds()
   收集可压缩 tool_use ID

2. registerToolResult()
   注册工具结果，按用户消息分组

3. registerToolMessage()
   记录工具消息组

4. getToolResultsToDelete()
   根据 count / keep 阈值决定哪些旧工具结果要删除

5. createCacheEditsBlock()
   生成 cache_edits API 块
```

关键区别：

```text
Time-based Microcompact：
直接改本地 messages 视图中的旧 tool_result.content

Cached Microcompact：
不改本地 messages 内容，而是通过 cache_edits 告诉服务端删除特定缓存引用
```

所以 Cached Microcompact 不是“把内容卸载到缓存”。

更准确地说是：

> **在 prompt cache 仍有效时，通过 cache_edits 删除服务端缓存中某些旧 tool_result 的缓存引用内容，同时尽量保住 prompt cache 命中率。**

---

## 1.6 第 1 层总结

```text
输入：完整 messages
处理：清理旧工具结果
输出：更轻的 messages / cache_edits
成本：极低
是否调用 LLM：否
是否生成摘要：否
```

一句话：

> **Microcompact 是工具结果级别的轻量清理，不是会话摘要。**

---

# 第 2 层：自动压缩 Auto-Compact

## 2.1 核心定位

Auto-Compact 不是具体摘要算法，而是压缩调度层。

它负责判断：

```text
当前上下文 token 是否接近模型窗口上限？
是否需要在本次模型请求前先压缩？
如果需要，走哪条压缩路径？
```

---

## 2.2 阈值计算

大致逻辑：

```text
有效上下文窗口 = 模型上下文窗口 - 摘要输出预留
自动压缩阈值 = 有效上下文窗口 - 13,000 token 缓冲
```

摘要输出最多预留约：

```text
20,000 tokens
```

例如 200K 上下文模型：

```text
模型窗口：200,000
摘要输出预留：20,000
有效上下文窗口：180,000
Auto-Compact 缓冲：13,000

自动压缩阈值：
180,000 - 13,000 = 167,000 tokens
```

也就是：

> 当上下文接近 167K tokens 时，Auto-Compact 可能会在下一次模型请求前触发。

---

## 2.3 shouldAutoCompact 决策条件

Auto-Compact 会先判断是否应该压缩。

常见跳过条件：

```text
1. 当前 querySource 是 session_memory 或 compact
   → 避免压缩流程内部再次触发压缩，造成递归或死锁

2. 当前 querySource 是 marble_origami / context collapse 相关流程
   → 避免干扰上下文折叠机制

3. 用户配置或环境变量关闭了 auto compact
   → 直接跳过

4. 响应式压缩模式开启
   → 交给 prompt-too-long 错误后的响应式处理

5. context collapse 模式开启
   → 交给上下文折叠机制处理

6. 当前 token 数未达到自动压缩阈值
   → 不压缩
```

核心判断：

```text
tokenCountWithEstimation(messages) - snipTokensFreed >= threshold
```

满足时才进入自动压缩执行流程。

---

## 2.4 autoCompactIfNeeded 执行流程

执行顺序：

```text
autoCompactIfNeeded()
  ↓
检查 DISABLE_COMPACT
  ↓
检查断路器 consecutiveFailures >= 3
  ↓
shouldAutoCompact()
  ↓
如果不需要压缩：直接返回
  ↓
如果需要压缩：
  ↓
优先尝试 Session Memory 压缩
  ↓
成功：返回压缩结果
  ↓
失败：回退传统 compactConversation
  ↓
传统压缩成功：重置失败次数
  ↓
传统压缩失败：失败次数 +1
```

重点：

```text
虽然文章层级编号里：
第 3 层 = 传统压缩
第 4 层 = Session Memory 压缩

但 Auto-Compact 的运行时优先级是：
先 Session Memory，后传统压缩。
```

---

## 2.5 断路器机制

为了避免自动压缩持续失败导致大量无效 API 调用，Auto-Compact 有断路器：

```text
MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES = 3
```

如果连续失败达到 3 次：

```text
本会话内不再重复尝试 Auto-Compact
```

---

## 2.6 第 2 层总结

```text
输入：当前 messages + model + querySource
处理：判断是否接近上下文上限
输出：不压缩 / Session Memory 压缩结果 / 传统压缩结果
成本：取决于后续分支
是否调用 LLM：Auto-Compact 自身不一定调用
是否生成摘要：Auto-Compact 自身不生成摘要
```

一句话：

> **Auto-Compact 是压缩入口和调度器，不是摘要生成器。**

---

# 第 3 层：传统压缩 Full / Traditional Compact

## 3.1 核心定位

传统压缩是文章定义中的第 3 层，也是 Auto-Compact 的兜底分支。

当 Auto-Compact 触发后，系统会优先尝试 Session Memory 压缩；如果 Session Memory 不可用、失败，或者压缩后仍然太大，就会回退到传统压缩：

```text
compactConversation(...)
```

传统压缩的核心思想是：

> **创建一个只负责总结的 Fork Agent，把当前会话整理成结构化工程摘要；再用“压缩边界 + 摘要 + 必要保留消息 + 重新注入附件”替换原来的长上下文。**

它不是简单删除历史，也不是普通聊天摘要，而是把长会话转换成一份可继续工作的工程交接上下文。

---

## 3.2 传统压缩的两种形式

传统压缩可以分成两类：

```text
1. 整体压缩 Full Compact
2. 局部压缩 Partial Compact
```

### 3.2.1 整体压缩 Full Compact

整体压缩会把当前大部分历史会话压成摘要，只保留必要的近期消息和附件。

适合场景：

```text
上下文整体接近模型窗口上限
需要把旧历史统一压缩成 Summary
```

### 3.2.2 局部压缩 Partial Compact

Partial Compact 不一定压缩整个会话，而是只压缩一部分。

它有两个方向：

```text
from 模式：
从某个节点开始，往后压缩。

up_to 模式：
压缩到某个节点为止，也就是往前压缩。
```

`up_to` 模式下：

```text
摘要会放在前面
后续未压缩的新消息继续跟在后面
```

并且摘要里会有一个特殊章节：

```text
Context for Continuing Work
```

它的作用是衔接后续未压缩消息，让模型知道后面的原始消息应该接着什么上下文继续理解。

---

## 3.3 简略流程图

```text
当前完整会话消息
  ↓
预处理消息
  ↓
创建 Fork Agent
  ↓
Fork Agent 生成压缩结果
  ↓
后处理摘要
  ↓
构造压缩后的消息序列
  ↓
替换主会话上下文
  ↓
后续模型请求使用新的短上下文继续执行
```

---

## 3.4 当前完整会话消息

传统压缩开始时，系统手里有一份当前会话的完整消息列表。

里面通常包括：

```text
user 消息
assistant 消息
tool_use 消息
tool_result 消息
图片、文档等附件消息
系统重新注入的上下文
技能发现结果
MCP / agent / hook 相关信息
```

所以压缩对象不是单纯的聊天文本，而是整个会话运行过程中累计下来的上下文。

传统压缩的目标不是把旧内容全部删除，而是：

```text
旧历史 → 结构化摘要
近期强相关消息 → 原样保留
必要附件 / hook / rules → 重新注入
```

---

## 3.5 预处理消息

在把会话交给 Fork Agent 之前，系统会先做预处理。

预处理的目的：

```text
减少压缩请求本身的 token 占用
去掉压缩后会重新注入的内容
保证消息格式符合 API 要求
```

主要包括三类操作。

---

### 3.5.1 图片、文档等大内容替换成占位符

图片、文档、长附件体积可能很大。

如果原样带入压缩请求，可能导致“压缩请求本身”也超过上下文限制。

所以系统会把它们替换成占位符：

```text
图片内容 → [image]
文档内容 → [document]
```

这样 Fork Agent 仍然知道这里出现过图片或文档，但不会被迫处理完整的大体积内容。

---

### 3.5.2 移除压缩后会重新注入的附件

有些内容不需要写进摘要，因为压缩完成后系统会重新注入。

例如：

```text
最近读取过的文件
技能发现结果
技能列表
MCP 指令增量
agent 列表增量
plan 文件
某些系统级附件
```

如果这些内容既写进 summary，又在压缩后重新注入，就会重复占用上下文。

所以预处理阶段会先把它们剥离出来，后面再由 Attachments 机制补回。

---

### 3.5.3 规范化消息格式

最后，系统会把消息整理成 API 可以接受的格式。

例如：

```text
统一 user / assistant / tool_result 结构
保证 tool_use / tool_result 配对关系合法
保证 Fork Agent 能正常接收上下文
```

整理后的消息才会被发送给 Fork Agent。

---

## 3.6 创建 Fork Agent

预处理完成后，系统会创建一个 Fork Agent。

Fork Agent 可以理解为：

```text
当前主会话的临时分支
```

它专门负责生成摘要，不负责继续执行用户任务。

特点：

```text
拿到预处理后的会话上下文
复用主会话已有的 prompt cache
只允许一轮回复
禁止调用任何工具
不会污染主会话
```

这里最关键的是“分支”。

Fork Agent 的生成过程不会直接写回主会话，只有最终整理好的 summary 结果才会被主会话采用。

---

## 3.7 Fork Agent 生成压缩结果

Fork Agent 收到上下文后，会被要求输出两个 XML 块：

```xml
<analysis>
中间分析草稿
</analysis>

<summary>
正式摘要
</summary>
```

---

### 3.7.1 `<analysis>`：临时草稿

`<analysis>` 是临时草稿区。

它的作用是让 Fork Agent 先把复杂会话梳理一遍。

通常会整理：

```text
用户最初要做什么
中途追加了哪些要求
看过哪些文件
改过哪些代码
遇到过哪些错误
哪些问题已经解决
哪些问题还没解决
当前正在讨论什么
下一步应该做什么
```

但是 `<analysis>` 不会进入最终上下文。

它只是为了帮助 Fork Agent 生成更高质量的 summary。

---

### 3.7.2 `<summary>`：正式摘要

`<summary>` 才是真正要保留的压缩结果。

它通常会按结构化章节整理，例如：

```text
1. Primary Request and Intent
   用户的主要请求和意图

2. Key Technical Concepts
   关键技术概念

3. Files and Code Sections
   涉及的重要文件、代码位置、代码片段

4. Errors and fixes
   出现过的错误和修复方式

5. Problem Solving
   已经完成的问题分析过程

6. All user messages
   用户消息列表

7. Pending Tasks
   尚未完成的任务

8. Current Work
   当前正在进行的工作

9. Optional Next Step
   建议下一步
```

所以传统压缩生成的不是普通聊天摘要，而是偏工程交接文档式的摘要。

它重点保留：

```text
用户目标
关键上下文
文件和代码位置
错误与修复
当前进度
待办事项
下一步动作
```

---

## 3.8 为什么禁止 Fork Agent 调用工具

Fork Agent 会被强制要求只输出文本，不能调用工具。

原因是传统压缩通常只给它一轮回复机会。

如果这一轮被工具调用占掉，就可能出现：

```text
Fork Agent 尝试调用工具
  ↓
工具调用被拒绝
  ↓
唯一回复轮次被浪费
  ↓
没有生成 summary
  ↓
压缩失败
```

所以系统会在 prompt 里放很强的限制：

```text
只能输出文本
不要调用 Read / Bash / Grep / Glob / Edit / Write 等工具
你已经拥有所需上下文
工具调用会被拒绝
调用工具会浪费唯一回合
```

这个设计是为了保证 Fork Agent 稳定产出摘要。

---

## 3.9 后处理摘要

Fork Agent 返回结果后，系统不会直接把完整 XML 放进上下文。

它会进行后处理：

```text
Fork Agent 原始输出
  ↓
删除 <analysis>...</analysis>
  ↓
提取 <summary>...</summary>
  ↓
格式化成 Summary 文本
  ↓
清理多余空行
```

最终留下的是类似：

```text
Summary:
1. Primary Request and Intent:
...
2. Key Technical Concepts:
...
```

而不是：

```xml
<analysis>...</analysis>
<summary>...</summary>
```

`<analysis>` 会在这个阶段被删除，因为它只是中间草稿，没有必要继续占用上下文。

---

## 3.10 构造压缩后的消息序列

摘要处理完后，系统会构造一组新的消息，用来替换旧的长上下文。

压缩后的消息序列通常是：

```text
CompactBoundaryMessage
SummaryUserMessage
messagesToKeep
Attachments
HookResults
```

---

### 3.10.1 CompactBoundaryMessage

`CompactBoundaryMessage` 用来标记这里发生过一次压缩。

它通常包含：

```text
压缩前 token 数
压缩后 token 数
触发方式：auto / manual
压缩时间
压缩类型
其他元信息
```

它的作用是告诉系统：

```text
这里之前的长历史已经被 compact 处理过。
```

---

### 3.10.2 SummaryUserMessage

`SummaryUserMessage` 用来放入格式化后的摘要。

它是压缩后最核心的内容。

旧的长历史大部分会被这段 Summary 替代。

---

### 3.10.3 messagesToKeep

`messagesToKeep` 是最近必须原样保留的对话。

原因是最近几轮对话往往和当前任务强相关，里面可能有很多细节不适合只靠摘要保存。

例如压缩前是：

```text
旧消息 A
旧消息 B
旧消息 C
最近消息 D
最近消息 E
```

压缩后可能变成：

```text
Summary: A / B / C 发生了什么

messagesToKeep:
最近消息 D
最近消息 E
```

所以传统压缩不是“只剩摘要”，而是：

```text
旧历史 → 摘要
最近消息 → 原样保留
```

---

### 3.10.4 Attachments

`Attachments` 是压缩后重新注入的必要附件。

它们不是普通聊天消息，但模型继续工作时需要知道。

常见包括：

```text
最近读过的文件
当前 plan 文件
当前是否处于 plan mode
已调用的 skill 内容
MCP 指令增量
可用 agent 列表增量
后台 agent 状态
延迟加载的工具信息
```

例如：

```text
Attachment:
type: compact_file_reference
file: src/services/compact/autoCompact.ts
content: 文件内容片段
```

作用是：

```text
压缩后模型仍然知道刚才读过哪些文件，
不用完全依赖 summary 回忆。
```

---

### 3.10.5 HookResults

`HookResults` 是压缩后重新执行 hook 得到的结果。

特别是 SessionStart hook，压缩后可能会以 `source: compact` 的方式重新执行一次。

它的作用是把项目规则、环境信息、团队约定重新注入上下文。

例如：

```text
HookResult:
SessionStart source=compact

项目规则：
- Java public method 必须有 Javadoc
- 不允许 full-file rewrite
- 修改前检查 AGENTS.md
```

这可以避免压缩后丢失系统级或项目级约束。

---

## 3.11 替换主会话上下文

当新的消息序列构造完成后，系统会用它替换原来的长历史。

也就是：

```text
原来的长上下文
  ↓
被替换成
  ↓
CompactBoundaryMessage
SummaryUserMessage
messagesToKeep
Attachments
HookResults
```

替换完成后，主会话就变短了。

后续模型请求不会再携带完整旧历史，而是基于新的短上下文继续执行。

---

## 3.12 压缩请求太长时的重试

如果传统压缩请求本身太长，会触发重试机制。

处理方式大致是：

```text
1. 按 API round 对消息分组
2. 优先删除最旧的消息组
3. 如果能解析 token 缺口，就按缺口精确删除
4. 如果不能解析，就删除约 20% 最旧组
5. 保证至少保留 1 组
6. 如果裁剪后第一条是 assistant，补一个 user marker
7. 最多重试 3 次
```

这一步解决的是：

```text
还没来得及压缩，压缩请求自己已经太大
```

---

## 3.13 完整流程最终版

```text
当前完整会话消息
  ↓
预处理消息
  - 图片、文档等大内容替换成占位符
  - 移除压缩后会重新注入的附件
  - 规范化消息格式
  ↓
创建 Fork Agent
  - Fork Agent 拿到预处理后的会话上下文
  - 复用主会话的 prompt cache
  - 只允许一轮回复
  - 禁止调用任何工具
  ↓
Fork Agent 生成压缩结果
  - 先输出 <analysis> 草稿
    用来梳理用户目标、文件、代码、错误、修复、当前进度和下一步
    但这部分最终会被删除
  - 再输出 <summary> 正式摘要
    用来保存后续继续工作真正需要的结构化上下文
  ↓
后处理摘要
  - 删除 <analysis>
  - 提取 <summary>
  - 格式化成 Summary 文本
  - 清理多余空行
  ↓
构造压缩后的消息序列
  - CompactBoundaryMessage：标记发生过压缩，并记录 token、触发方式等元信息
  - SummaryUserMessage：放入格式化后的摘要
  - messagesToKeep：保留最近必须原样保留的对话
  - Attachments：重新注入最近文件、plan、skill、MCP、agent 等必要附件
  - HookResults：加入压缩后重新执行 hook 得到的上下文
  ↓
替换主会话上下文
  - 原来的长历史被压缩结果替代
  - 后续模型请求使用新的短上下文继续执行
```

---

## 3.14 第 3 层总结

传统压缩可以理解为：

```text
输入：当前完整或部分 messages
处理：Fork Agent 现场生成结构化工程摘要
输出：CompactBoundary + Summary + messagesToKeep + Attachments + HookResults
成本：较高，通常需要一次 LLM 调用
是否调用 LLM：是
是否生成摘要：是
```

一句话总结：

> **传统压缩是“压缩时现场总结”的兜底方案：它通过 Fork Agent 把长会话变成结构化工程摘要，再把必要的近期消息、附件和 hook 结果重新拼回上下文。**

---


# 第 4 层：Session Memory 压缩

## 4.1 核心思想

Session Memory 压缩是文章定义中的第 4 层。

它的核心不是“compact 时临时重新总结”，而是一个两阶段机制：

```text
A 阶段：平时后台维护 summary.md
B 阶段：真正 compact 时复用 summary.md
```

也就是说：

```text
传统压缩：
compact 发生时，创建 Fork Agent 现场总结旧上下文。

Session Memory 压缩：
平时后台已经持续维护 summary.md；
compact 发生时，直接复用这份 summary.md 替代旧上下文。
```

一句话：

> **平时写 summary，压缩读 summary；旧历史靠 summary，最近消息留原文。**

更完整的 Session Memory 生命周期、流程图和函数细节，可以单独看：

```md
[Claude Code Session Memory 压缩完整链路图](./claude_session_memory_compaction_flow.md)
```

---

## 4.2 两阶段总览

Session Memory 机制可以分为两条主线：

```text
A. 平时后台维护 summary.md
B. 触发 compact 后复用 summary.md 做压缩
```

整体关系：

```text
Claude Code 启动
  ↓
注册 post-sampling hook
  ↓
用户正常对话
  ↓
主模型每轮回复完成后
  ↓
A 阶段：后台检查是否要更新 Session Memory
  ↓
如果满足条件
  ↓
后台子模型更新 session-memory/summary.md
  ↓
继续对话，上下文继续增长
  ↓
当 auto-compact 或 /compact 触发
  ↓
B 阶段：trySessionMemoryCompaction()
  ↓
复用 summary.md + 保留最近原始消息
  ↓
成功：返回 CompactionResult
失败：返回 null，回退传统 compact
```

重点：

```text
A 阶段负责“提前维护记忆”；
B 阶段负责“真正压缩上下文”。
```

---

## 4.3 A 阶段：后台如何维护 summary.md

A 阶段发生在平时对话过程中，不是 compact 当下。

触发点：

```text
主模型每轮回复完成后
  ↓
post-sampling hook 被调用
  ↓
检查是否需要提炼 Session Memory
```

大致判断条件：

```text
1. 当前回复是主聊天线程，不是 subagent / fork agent
2. Session Memory 功能开启
3. 当前完整上下文 token 达到初始化阈值，例如 10K
4. 距离上次提炼又新增了足够 token，例如 5K
5. 当前时机适合提炼：
   - 距离上次提炼后 tool_use 次数足够
   - 或最近一轮 assistant 没有 tool_use，说明自然停下
```

满足条件后：

```text
启动后台 session_memory 子模型
  ↓
读取或创建 session-memory/summary.md
  ↓
根据当前对话更新 summary.md
  ↓
记录 lastSummarizedMessageId
```

这里要注意：

```text
A 阶段只负责写 summary.md；
不会执行 trySessionMemoryCompaction()；
也不会替换当前主会话上下文。
```

它的作用是为未来 compact 做准备。

---

## 4.4 B 阶段：compact 时如何复用 summary.md

B 阶段只有在真正触发 compact 时才发生。

入口通常有两个：

```text
1. auto-compact
   上下文 token 达到自动压缩阈值

2. 普通 /compact
   用户手动触发 compact
```

进入 compact 后，会优先调用：

```text
trySessionMemoryCompaction()
```

它的职责是：

```text
判断这次能不能使用 Session Memory compact；
能用就组装 CompactionResult；
不能用就返回 null，回退传统 compact。
```

整体流程：

```text
compact 触发
  ↓
trySessionMemoryCompaction()
  ↓
检查开关、配置、summary.md 是否可用
  ↓
读取 lastSummarizedMessageId
  ↓
定位 lastSummarizedIndex
  ↓
calculateMessagesToKeepIndex()
  ↓
adjustIndexToPreserveAPIInvariants()
  ↓
messagesToKeep = messages.slice(startIndex)
  ↓
summary.md + messagesToKeep + hooks + plan + CompactBoundary
  ↓
CompactionResult
```

如果失败：

```text
返回 null
  ↓
回退传统 compact
```

---

## 4.5 trySessionMemoryCompaction 的主控职责

`trySessionMemoryCompaction()` 是 Session Memory compact 的总控入口。

它主要做这些事：

```text
1. 检查是否允许使用 Session Memory compact
   - 特性开关
   - 环境变量
   - 远程配置

2. 等待正在进行的 Session Memory 提炼完成
   - 避免读到半更新的 summary.md

3. 读取 session-memory/summary.md
   - 文件不存在则失败
   - 空模板则失败

4. 读取 lastSummarizedMessageId
   - 判断 summary.md 覆盖到哪条消息

5. 定位 lastSummarizedIndex
   - 在 messages[] 中找到对应消息位置

6. 计算 messagesToKeep
   - 保留最近原始消息

7. 组装 compact 结果
   - summary.md 包装成 summary message
   - 附加最近原始消息
   - 恢复 hooks / rules / plan
   - 创建新的 CompactBoundary

8. 如果是 auto-compact，还要检查压缩后 token 是否合格
   - 合格：返回 CompactionResult
   - 仍然太大：返回 null，回退传统 compact
```

---

## 4.6 calculateMessagesToKeepIndex：计算最近消息保留起点

`calculateMessagesToKeepIndex()` 解决的问题是：

> summary.md 已经覆盖了旧历史，但 compact 后还要保留一段最近原始消息。那么这段最近消息从哪里开始？

它计算的是：

```text
startIndex
```

最终得到：

```ts
messagesToKeep = messages.slice(startIndex)
```

基本逻辑：

```text
1. startIndex = lastSummarizedIndex + 1
   从 Session Memory 尚未覆盖的消息开始。

2. 统计 [startIndex, end] 范围内：
   - token 总量
   - 含文本消息数量

3. 如果已经超过 maxTokens，例如 40K
   - 不再往前扩展

4. 如果已经满足：
   - 至少 10K token
   - 至少 5 条文本消息
   - 也不再往前扩展

5. 如果不够
   - startIndex 继续往前移动
   - 多保留一些更早消息

6. 扩展停止条件：
   - 达到 40K token 上限
   - 满足 10K token + 5 条文本消息
   - 碰到旧 CompactBoundary，不跨旧压缩边界
```

所以它不是“随便保留最近几条”，而是按 token、文本消息数和 compact 边界共同决定。

---

## 4.7 adjustIndexToPreserveAPIInvariants：修正安全切点

`calculateMessagesToKeepIndex()` 算出来的是初步切点，但这个切点可能不安全。

例如：

```text
assistant: tool_use id=abc
user: tool_result id=abc
```

如果压缩时只保留了 `tool_result`，却把前面的 `tool_use` 放进 summary 里，就会出现 API 结构错误。

所以还需要：

```text
adjustIndexToPreserveAPIInvariants()
```

它主要修正两类问题：

```text
1. tool_use / tool_result 配对不能被切断
2. 同一个 assistant message.id 的流式片段不能被切断
```

修正逻辑：

```text
扫描保留范围内的 tool_result
  ↓
检查对应 tool_use 是否也在保留范围
  ↓
如果 tool_use 在 startIndex 前面
  ↓
把 startIndex 往前挪，纳入对应 tool_use

然后继续检查 assistant message.id
  ↓
如果保留范围中有某个 assistant id
  ↓
但前面还有同 id 的 assistant 片段
  ↓
继续把 startIndex 往前挪
```

它的作用不是决定“保留多少才够”，而是保证：

```text
保留下来的 messages 仍然满足 API 消息结构约束。
```

---

## 4.8 组装 CompactionResult

得到最终安全的 `startIndex` 后，会回到 `trySessionMemoryCompaction()` 主流程。

接下来：

```text
messagesToKeep = messages.slice(startIndex)
  ↓
过滤旧 CompactBoundary
  ↓
执行 SessionStart hooks
  ↓
恢复 CLAUDE.md / MEMORY.md / rules 等上下文
  ↓
处理 summary.md
  - 如果某些 section 太长，先截断
  - 包装成 compact summary message
  ↓
如果有 Plan 文件，作为 attachment 附加
  ↓
创建新的 CompactBoundary
  ↓
组装 CompactionResult
```

压缩结果大致由这些部分组成：

```text
CompactBoundary
summary.md 包装后的 summary message
messagesToKeep 最近原始消息
SessionStart hooks 恢复的规则上下文
Plan / attachments
```

如果是 auto-compact，还会继续检查：

```text
压缩后 token 是否仍超过阈值
```

结果：

```text
大小合格：
返回 CompactionResult，Session Memory compact 成功。

仍然太大：
返回 null，回退传统 compact。
```

---

## 4.9 和传统压缩的核心区别

| 对比点 | 传统压缩 | Session Memory 压缩 |
|---|---|---|
| 摘要来源 | compact 时 Fork Agent 现场生成 | 平时后台维护好的 summary.md |
| compact 当下是否需要 LLM 总结 | 需要 | 通常不需要 |
| 速度 | 慢一些 | 快很多 |
| 主要成本 | 当前压缩请求 | 平时后台增量维护 |
| 最近消息处理 | 保留必要近期消息 | 保留一段最近原始消息 |
| 失败处理 | 压缩失败或重试 | 返回 null，回退传统 compact |

---

## 4.10 第 4 层总结

Session Memory 压缩可以记成一条调用链：

```text
后台提炼 summary.md
  ↓
compact 触发
  ↓
trySessionMemoryCompaction()
  ↓
calculateMessagesToKeepIndex()
  ↓
adjustIndexToPreserveAPIInvariants()
  ↓
messagesToKeep
  ↓
summary.md + messagesToKeep
  ↓
CompactionResult
```

职责拆开看：

```text
trySessionMemoryCompaction
= 总控入口。
  判断能不能用 Session Memory compact；
  能用就组装结果；
  不能用就返回 null。

calculateMessagesToKeepIndex
= 算保留起点。
  决定 compact 后最近原始消息从哪里开始保留。

adjustIndexToPreserveAPIInvariants
= 修正切点。
  防止切断 tool_use / tool_result；
  防止切断同一个 assistant message.id 的流式片段。
```

最终口诀：

```text
平时写 summary，
压缩读 summary，
旧历史靠 summary，
最近消息留原文，
工具边界不能断，
失败回退传统 compact。
```

---


# 5. 四层关系最终版

## 5.1 按文章层级编号

```text
第 1 层：Microcompact
  - 规则清理旧工具结果

第 2 层：Auto-Compact
  - 阈值判断 + 调度 + 断路器

第 3 层：Traditional / Full Compact
  - Fork Agent 现场生成摘要

第 4 层：Session Memory Compact
  - 复用后台已有 Session Memory
```

---

## 5.2 按运行时执行顺序

```text
用户发起请求
  ↓
Microcompact
  ↓
Auto-Compact 判断是否接近上下文上限
  ↓
如果未达到阈值：
  直接继续 API 调用
  ↓
如果达到阈值：
  ↓
优先尝试 Session Memory Compact
  ↓
如果成功：
  使用 SM 压缩结果继续请求
  ↓
如果失败：
  回退 Traditional Compact
  ↓
如果传统压缩成功：
  使用传统压缩结果继续请求
  ↓
如果传统压缩失败：
  失败次数 +1，连续 3 次后触发断路器
```



---

# 6. 一句话最终结论

> **Claude Code 的压缩机制可以理解为：先用 Microcompact 做工具结果级轻量清理；再由 Auto-Compact 判断上下文是否接近上限；需要压缩时优先复用 Session Memory；如果不可用或失败，再用传统 Fork Agent 生成摘要兜底。按文章编号，传统压缩是第 3 层，Session Memory 是第 4 层；按运行时优先级，Session Memory 先于传统压缩。**

---

# 7.压缩时候的提示词

源文件：`services\compact\prompt.ts`  

```
Claude Code 的传统压缩并不是直接让模型“总结一下对话”，而是通过专门的压缩提示词模板，要求模型生成一份适合后续继续工作的结构化摘要。

源码中主要有三类压缩提示词：

| 模板 | 作用 | 含义 |
|---|---|---|
| `BASE_COMPACT_PROMPT` | 完整压缩 | 总结整个会话，用于上下文快满时把旧对话压缩成一份完整摘要 |
| `PARTIAL_COMPACT_PROMPT` | 部分压缩 from | 只总结最近新增的一段消息，前面的上下文仍然保留，不重复总结 |
| `PARTIAL_COMPACT_UP_TO_PROMPT` | 部分压缩 up_to | 总结较早的一段消息，并把摘要放在后续保留消息前面，作为继续工作的前导上下文 |

这三种模板的区别，本质上是压缩范围不同：

- 完整压缩：把整个对话变成一份摘要；
- from 部分压缩：只压缩最近新增内容；
- up_to 部分压缩：压缩旧内容，让后面的原始消息可以继续接上。

压缩提示词还会强制要求模型：

1. **不能调用工具**  
   压缩阶段只允许输出文本摘要，不能调用 Read、Bash、Grep、Write 等工具。因为压缩 Fork Agent 通常只允许一轮输出，如果这一轮被工具调用浪费掉，就可能没有摘要结果。

2. **先写 `<analysis>` 草稿，再写 `<summary>` 正式摘要**  
   `<analysis>` 用来让模型先按时间顺序梳理对话、用户意图、文件修改、错误修复和当前进度。  
   但这部分只是临时草稿，后续会被 `formatCompactSummary()` 删除，不会进入新的上下文。

3. **最终只保留 `<summary>` 部分**  
   `formatCompactSummary()` 会移除 `<analysis>`，只把 `<summary>` 中的正式摘要整理成 `Summary:` 文本，作为压缩后的上下文内容。

4. **摘要会被包装成一条新的上下文消息**  
   `getCompactUserSummaryMessage()` 会把摘要包装成类似“当前会话是从上一次上下文耗尽的对话继续而来”的提示，让模型基于摘要继续工作。

如果是自动压缩，还会额外要求模型：

> 不要重新问用户问题，不要寒暄，不要重新总结刚才发生了什么，而是像上下文没有中断一样，直接继续上一个任务。

所以这一层可以理解为：

```text
选择压缩模板
    ↓
禁止工具调用
    ↓
生成 analysis 草稿
    ↓
生成 summary 正式摘要
    ↓
删除 analysis
    ↓
把 summary 注入新上下文
    ↓
继续原任务
```



# 8. 延伸阅读

如果只想看四层压缩总览，看本文即可。

如果要展开某一层的内部细节，可以继续看：

 [claude_session_memory_compaction_flow.md](./claude_session_memory_compaction_flow.md)

这份 Session Memory 文档适合单独阅读，因为它重点展开：

```text
1. 平时如何后台维护 summary.md
2. compact 触发后如何调用 trySessionMemoryCompaction()
3. calculateMessagesToKeepIndex 如何计算最近消息保留起点
4. adjustIndexToPreserveAPIInvariants 如何修正 API 安全切点
5. 成功时如何组装 CompactionResult，失败时如何回退传统 compact
```
