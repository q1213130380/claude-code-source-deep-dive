# Claude Code 六层记忆机制整理版

Claude Code 的记忆机制可以按六层理解：

1. **指令记忆**：`CLAUDE.md` / `CLAUDE.local.md` / `.claude/rules/`，主要负责“应该怎么做”。
2. **短期记忆**：当前 session 的消息流和 transcript，主要负责“这轮对话发生了什么”。
3. **工作记忆**：Todo、Plan、工具调用结果、任务状态，主要负责“当前任务推进到哪一步”。
4. **长期记忆**：Auto Memory / `MEMORY.md` / topic memory files，主要负责“跨 session 复用的经验”。
5. **摘要记忆**：`/compact` summary / session memory summary，主要负责“长上下文压缩后的连续性”。
6. **休眠重塑**：后台或离线整理长期记忆，主要负责“清理、合并、更新、去重”。

一句话理解：

```text
指令记忆：告诉 Claude 要遵守什么规则
短期记忆：保存当前会话发生过什么
工作记忆：记录当前任务正在做什么
长期记忆：把跨会话有价值的信息沉淀下来
摘要记忆：上下文太长时，用摘要替代旧历史
休眠重塑：空闲时整理长期记忆，避免记忆腐烂
```

---

## 1. 指令记忆：CLAUDE.md / rules

### 1.1 定义

指令记忆是 Claude Code 启动或进入项目时加载的规则类上下文。

它不是“模型真的记住了”，而是把本地 Markdown 文件内容注入到当前上下文里，让模型在回答、改代码、调用工具时参考。

常见文件：

```text
CLAUDE.md
CLAUDE.local.md
.claude/rules/*.md
~/.claude/CLAUDE.md
~/.claude/rules/*.md
```

### 1.2 作用

主要存放：

- 项目架构说明
- 构建命令、测试命令
- 代码风格
- 提交规范
- 目录约定
- 个人偏好
- 团队规范
- 某类文件专属规则

例如：

```md
# Project Rules

- 后端使用 Spring Boot + MyBatis-Plus。
- 所有 public 方法需要写 Javadoc。
- 修改 SQL 时必须考虑 MySQL / Oracle 兼容性。
- 改动完成后需要说明 Changed / Next。
```

### 1.3 加载范围

可以粗略分为四类：

| 范围 | 常见位置 | 作用 |
|---|---|---|
| 组织级 | 系统级 ClaudeCode 目录 | 公司统一规则 |
| 用户级 | `~/.claude/CLAUDE.md` | 个人所有项目通用偏好 |
| 项目级 | `./CLAUDE.md` 或 `./.claude/CLAUDE.md` | 当前项目规则 |
| 本地私有 | `./CLAUDE.local.md` | 当前项目的个人私有规则 |

### 1.4 加载顺序

可以这样理解：

```text
更宽泛的规则先加载
更具体的规则后加载
后加载的项目规则更贴近当前上下文
```

例如：

```text
组织级规则
    ↓
用户级规则
    ↓
项目级 CLAUDE.md
    ↓
项目本地 CLAUDE.local.md
    ↓
路径相关 rules
```

注意：它们是上下文，不是强制配置。  
如果多个文件规则冲突，模型不一定稳定遵守其中某一个，所以规则最好短、具体、可验证。

### 1.5 拆分加载：@ import

你原文写的是：

```md
@include ./docs/backend-rules.md
@include ./docs/java-style.md
@include ./docs/sql-rules.md
```

它的意义是：

```text
CLAUDE.md 太长
    ↓
拆成多个主题文件
    ↓
启动时把被 @ 引用的文件一起展开进上下文
```

注意：拆分文件主要是为了组织结构清晰，不一定节省 token。  
如果这些 import 文件在启动时都会被展开，它们仍然会占上下文。

### 1.6 路径匹配规则：.claude/rules

```yaml
rules:
  - paths:
      - "src/main/java/**/*.java"
    include: "rules/java.md"
```



### 1.7 子目录 CLAUDE.md

Claude Code 还可能在读取子目录文件时加载该目录附近的 `CLAUDE.md`。

例如：

```text
project/
├── CLAUDE.md
├── backend/
│   └── CLAUDE.md
└── frontend/
    └── CLAUDE.md
```

当处理 `backend/` 下文件时，后端专属规则才更可能进入上下文。

理解为：

```text
根目录 CLAUDE.md：全局项目规则
backend/CLAUDE.md：后端局部规则
frontend/CLAUDE.md：前端局部规则
```

### 1.8 访问“API 加载 /aaa → /opt”

```text
用户请求：/aaa
        ↓
系统识别到 aaa 对应知识域
        ↓
去 /opt/aaa/ 下读取 md 文件
        ↓
把相关规则/知识注入当前上下文
```

## 2. 短期记忆：当前 session 消息流 + transcript

### 2.1 定义

短期记忆就是当前会话正在使用的上下文。

包括：

- 用户消息
- assistant 消息
- tool_use
- tool_result
- 当前上下文窗口里尚未被压缩掉的历史
- compact boundary
- compact summary
- 最近保留的消息

可以理解为：

```text
当前 LLM 请求真正能看到的上下文
+
本地 transcript 里保存的完整会话日志
```

### 2.2 transcript 是什么

Claude Code 会把 session 过程落盘成 transcript，通常可以理解为 `.jsonl` 日志。

里面会记录类似内容：

```jsonl
{"role":"user","content":"帮我改 A"}
{"role":"assistant","content":"我先看下文件"}
{"type":"tool_use","name":"Read","input":{"file_path":"A.java"}}
{"type":"tool_result","content":"A.java 的内容..."}
{"role":"assistant","content":"改好了"}
```

这份 transcript 的意义是：

```text
完整保存会话历史
方便恢复、审计、继续 session
但不代表每次都会完整塞回模型上下文
```

### 2.3 压缩前后的关系

短期记忆触发压缩后的形式：

```text
1 原始历史
2 原始历史
3 原始历史
4 原始历史
5 原始历史
6 原始历史
7 原始历史
8 compact_boundary
9 compact summary
10 保留消息
```

关键点是：

```text
但下次恢复会话时，程序看到 compact_boundary，就会说：
  1-7 不再作为完整上下文加载
  从 8/9 开始，用 summary 代表前面的历史
  再接上 10 之后的新消息
```

存储位置：

```text
存在/.claude/projects 里具体项目的.jsonl里
```

压缩后的jsonl文件

```text
  1 用户：帮我改 A
  2 助手：我看看
  3 tool_use：Read A
  4 tool_result：A 内容
  5 助手：改好了
  6 用户：再改 B
  7 助手：继续处理

  你执行 /compact 后，它不会把 1-7 删掉。它会在后面追加：

  8 system：compact_boundary（这里发生了压缩）
  9 user：compact summary（1-7 的摘要）
  10 ...可能追加少量需要保留的近期消息
```



## 3. 工作记忆：Todo / Plan / 工具结果 / 运行时状态

### 3.1 定义

工作记忆是当前任务执行过程中的临时状态。

它和短期记忆的区别是：

```text
短期记忆：对话历史是什么
工作记忆：当前任务推进到哪一步
```

### 3.2 包含内容

常见内容：

- Todo
- Plan
- 当前任务进度
- 工具调用结果
- 运行时 AppState
- 子任务状态
- 后台 task 状态
- local agent task / dream task 等任务状态

例如模型维护一个 todo：

```json
{
  "todos": [
    {
      "content": "检查源码",
      "status": "completed"
    },
    {
      "content": "解释记忆分层",
      "status": "in_progress"
    },
    {
      "content": "整理成 Markdown",
      "status": "pending"
    }
  ]
}
```

## 4. 长期记忆：Auto Memory / MEMORY.md / topic files

### 4.1 定义

长期记忆是跨 session 持久化的记忆。

它不是保存完整聊天记录，而是保存“未来还会有用”的知识。

典型内容：

- 用户偏好
- 项目约定
- 调试经验
- 构建命令
- 常见坑
- 架构决策
- 业务背景
- 外部系统指针

### 4.2 和 CLAUDE.md 的区别

| 对比项 | CLAUDE.md | Auto Memory |
|---|---|---|
| 谁写 | 用户/团队主动写 | Claude 自动或半自动写 |
| 内容 | 明确规则、指令、约定 | 从互动中总结出的经验 |
| 目的 | 指导模型行为 | 让模型跨 session 学习 |
| 形式 | Markdown 指令文件 | `MEMORY.md` + topic files |
| 加载 | 每次 session 加载 | 每次 session 加载索引，细节按需读取 |

可以这样理解：

```text
CLAUDE.md：你告诉 Claude 要怎么做
Auto Memory：Claude 从你的纠正中学到以后要怎么做
```

### 4.3 MEMORY.md 是索引，不是正文库

`MEMORY.md` 更像目录：

```md
- [用户偏好-简洁回复](feedback_concise.md) — 用户不喜欢每次结尾重复总结
- [项目-发布冻结](project_release_freeze.md) — 2026-03-05 起移动端发布冻结
- [参考-Grafana面板](reference_grafana_dashboard.md) — 线上性能排查常用面板入口
```

它的作用：

```text
让 Claude 快速知道有哪些记忆
需要细节时，再读取具体 topic file
```

不要把大量正文都塞进 `MEMORY.md`，否则会导致：

- token 占用过高
- 加载变慢
- 旧信息污染上下文
- 维护困难
- 单条错误记忆影响整份索引

### 4.4 MEMORY.md 限制

公开文档和社区源码分析都指向类似限制：

```text
MEMORY.md 启动时只加载前 200 行或前 25KB，以先到者为准
```

所以设计上：

```text
MEMORY.md：短索引
topic files：详细内容
```

### 4.5 topic memory file 结构

每条长期记忆可以写成一个独立 Markdown 文件，并带 frontmatter。

示例：

```md
---
name: 用户偏好-标准代码注释
description: 用户希望生成代码时写标准注释，并在输出中给出 Changed / Next 总结
type: feedback
---

用户希望生成代码时：

- public 方法写标准 Javadoc
- 复杂逻辑写必要注释
- 不使用 HTML 标签写 Javadoc
- 每次代码输出后给出 Changed / Next

**Why:** 用户经常用 AI 辅助开发，需要输出可以直接落地到项目中。

**How to apply:** 生成或修改代码时，优先最小 diff；公共方法补充标准 Javadoc；最后用 Changed / Next 简短说明改动和后续建议。
```

### 4.6 四种记忆类型

```ts
const MEMORY_TYPES = ['user', 'feedback', 'project', 'reference'] as const
```

整理如下：

| 类型 | 用途 | 保存时机 | 例子 |
|---|---|---|---|
| user | 用户背景、技能、长期目标 | 了解到稳定用户信息时 | 用户是后端转全栈工程师，偏好用后端类比理解前端 |
| feedback | 用户对协作方式的反馈 | 用户纠正模型做法时 | 不要全文件重写；回复要直接 |
| project | 项目进展、目标、约束 | 了解到项目长期事项时 | 某项目使用 Spring Boot + Vue 3 + DataEase 二开 |
| reference | 外部系统或资料指针 | 需要记住外部资源位置时 | Grafana 面板、Linear ticket、Slack channel |

**每种类型要求的结构：**

- feedback 和 project 类型必须包含 `**Why:**` 和 `**How to apply:**` 行
- 相对日期必须转换为绝对日期（如"周四"→"2026-03-05"）
- user 类型的示例："深度 Go 经验，React 新手——用后端类比解释前端概念"

**明确不保存内容：**

源码中硬编码了 6 类排除项（即使用户明确要求也不保存）：

1. 代码模式、架构、文件路径、项目结构——可从代码推导
2. Git 历史、最近变更——`git log`/`git blame` 是权威来源
3. 调试方案或修复步骤——修复在代码中，commit message 有上下文
4. CLAUDE.md 中已有的内容——不重复
5. 临时任务细节：进行中的工作、当前对话上下文
6. 如果用户要求保存 PR 列表或活动摘要，要追问"什么是令人意外的或不明显的？"——只保存那部分

### 4.7 保存流程

推荐理解为两步：

```text
第 1 步：写入具体 topic memory file
第 2 步：更新 MEMORY.md 索引
```

例如：

```text
memory/
├── MEMORY.md
├── feedback_code_comment_style.md
├── project_bi_platform_context.md
└── reference_grafana_panels.md
```

`MEMORY.md` 里只写：

```md
- [代码注释偏好](feedback_code_comment_style.md) — 生成代码时写标准 Javadoc，并输出 Changed / Next
```

具体内容放在：

```text
feedback_code_comment_style.md
```

### 4.8 自动记忆提取（extractMemories）

#### 触发时机：

当主模型完成本轮最终回复后，Stop Hooks 会检查是否需要执行长期记忆提取。。

```
用户输入 → 模型回复 → 工具调用 → 模型继续回复 → 最终回复完成
                                                ↓
                                         Stop Hooks 触发
                                                ↓
                                      自动记忆提取流程启动
```

extractMemories 真正执行，需要同时满足以下条件：

- 自动记忆提取功能在编译层开启：EXTRACT_MEMORIES
- 当前运行环境允许提取：非 bare/simple、非 remote mode
- 当前执行主体是主 agent，而不是子 agent
- GrowthBook 提取模式开关开启：tengu_passport_quail
- 非交互会话需要额外开关：tengu_slate_thimble
- 用户侧自动记忆功能开启
- 自上次提取以来存在新的可见对话内容
- 主 agent 没有在这段期间手动写入 auto-memory
- 当前轮次没有被节流策略拦截
- 如果已有提取任务在运行，则本次请求不会并发执行，而是作为 trailing extraction 等待前一次完成后补跑

**保存判断：**

extractMemories 采用“主代理优先，后台子代理兜底”的策略。

```
每轮对话结束时，系统会先检查主代理是否已经通过 Write 或 Edit 工具，将记忆内容写入 auto-memory 目录下的文件，例如：
~/.claude/projects/.../memory/user_preferences.md
或：
~/.claude/projects/.../memory/MEMORY.md
主代理是否主动写入 memory，并不是由 extractMemories 代码通过关键词触发的，而是由主代理在正常对话过程中，根据系统提示中的记忆规则自行判断。
当用户明确要求“记住”或“忘记”某件事，或者提供了未来仍然有用的信息，例如用户偏好、工作方式反馈、项目背景、外部资源位置等长期信息时，主代理可能会直接写入 memory。
如果主代理已经写入了 memory，后台的 extractMemories 就会认为“本轮记忆保存已经由主代理完成”，因此不会再启动子代理，只会将游标推进到当前最后一条消息，表示这段对话已经处理过，避免之后重复提取。
如果主代理没有写入 memory，后台的 extractMemories 才会启动子代理。这个子代理判断的重点不是“这句话里有没有出现某些关键词”，而是判断这段对话内容是否对未来理解用户、配合用户的工作方式、掌握项目背景，或定位外部资源具有长期帮助。
如果判断为有长期价值，子代理就会将相关信息保存到 memory；如果没有长期价值，则不会保存。
```

### 4.9 记忆召回（findRelevantMemories）

findRelevantMemories 负责在用户提问时，从已有 memory .md 文件里挑出最多 5 个最相关的记忆，注入给主模型使用；它只读不

写。

```
1. 触发场景
      - 用户发起新请求时，系统会尝试从 memory 目录里找和当前输入相关的记忆。
      - 调用点在 src/utils/attachments.ts。
      - 找到后，系统会把相关 memory 文件内容包装成 relevant_memories 类型的 attachment，加入本轮请求上下文，让主模型可以
        读取。
  2. 扫描 memory 文件
      - 它扫描指定 memory 目录下的 .md 文件。
      - 会排除 MEMORY.md，因为 MEMORY.md 是 memory 索引文件，通常已经通过系统提示加载。
      - 它不会一开始读取完整 memory 内容，只读取每个 memory 文件开头的 frontmatter 区域。
      - frontmatter 可以理解为 memory 文件头部的元信息，例如：
          - filename：文件名
          - filePath：文件绝对路径
          - mtimeMs：文件最后修改时间
          - description：这条 memory 的简短描述
          - type：memory 类型，比如 user、feedback、project、reference
  3. 让一个轻量模型挑相关记忆
      - 它不会全文搜索 memory 内容，也不是简单关键词匹配。
      - 它会把两部分信息发给一次独立的小请求：
          - 用户当前输入内容，也就是 query
          - memory 文件清单，也就是每个 memory 的文件名、类型、修改时间、描述
      - 这个独立请求叫 sideQuery，可以理解为“不打断主对话流程的辅助模型调用”。
      - sideQuery 使用默认 Sonnet 模型。这里的 Sonnet 指 Anthropic Claude 的 Sonnet 系列模型，不是主代理本身，而是一个专
        门用来做 memory 选择的小模型调用。
      - 它最多返回 5 个 memory 文件名。
      - 选择标准是：只有明确会帮助主模型处理当前请求的 memory 才选；不确定就不选。
  4. 过滤和返回
      - 模型返回的是文件名列表。
      - 代码会检查这些文件名是否真的存在于候选 memory 清单里。
      - 这样可以防止模型返回不存在的 memory 文件名。
      - findRelevantMemories 最终只返回：

        { path, mtimeMs }

      - 这里：
          - path 是被选中的 memory 文件绝对路径
          - mtimeMs 是该文件最后修改时间
      - 后续 attachments.ts 会根据这些路径读取 memory 文件内容，再注入到本轮上下文。

  5. 额外规则
      - 如果某个 memory 在前面的对话轮次中已经被注入过上下文，本轮会先把它排除，避免它再次占用最多 5 个召回名额。
      - 如果最近正在使用某些工具，选择器会尽量不选“这个工具怎么用”的说明类 memory，因为当前对话里已经有工具使用信息。
      - 但如果 memory 记录的是这个工具的风险、坑点、已知问题，仍然可以被选择，因为这些信息在实际使用工具时更有价值。
```



## 5. 摘要记忆：compact summary 

### 5.1 定义

Compact Summary 是上下文压缩后保留下来的会话记忆层。 当历史对话太长时，系统会把较早的消息压缩成一条结构化摘要，并把这条摘要作为后续对话的上下文继续注入模型。它不是原始聊天记录，而是对历史目标、关键决策、已读/已改文件、错误修正、当前进展和下一步的高密度重建，用来让模型在丢弃旧消息后仍能接着工作。

**与Session Memory关系**

Session Memory 是压缩前的滚动摘要材料，Compact Summary 是压缩后真正进入模型上下文的会话记忆。
会话进行中，系统会在后台把当前任务状态、用户目标、关键文件、错误修正、工作日志等信息增量写入本 session 的 session-memory/summary.md。当上下文接近上限触发自动压缩，或用户手动执行 /compact 时，系统会优先读取这份 Session Memory，把它包装成一条 Compact Summary 注入压缩后的上下文，并只保留最近一段未被摘要覆盖的消息。之后模型继续工作时，读到的就不是完整旧历史，而是这条 Compact Summary 加上最近消息。



## 6. 休眠重塑：Self-Healing / 离线整理

### 6.1 定义

休眠重塑，也就是代码里的 auto-dream，可以理解为后台记忆治理，主要是整理长期记忆。

它不是当前对话必须立即发生的动作，而是在满足条件后，fork 一个后台 agent，对项目的长期 auto-memory 做整理。

它主要做：

- 合并重复或相近的记忆
- 修正过期、冲突、错误的记忆内容
- 更新 `MEMORY.md` 索引
- 缩短过长、承载正文的索引项
- 修复不规范或不易检索的 memory 结构
- 必要时从历史 transcript / daily logs 中提取有价值信息
- 新增合适的 topic memory file
- 将新信息合并进已有 topic file，而不是制造重复文件

### 6.2 触发条件

```text
每轮对话结束后会检查，但只有满足条件才真正运行：

- auto-memory 开启
- auto-dream 开启
- 非 remote mode
- 非 Kairos mode
- 非 bare / SIMPLE 模式
- 不是子 agent
- 距离上次整理时间达到阈值，默认 24 小时
- 上次整理后至少有阈值数量的新历史 session，默认 5 个
- 当前 session 会被排除
- `.consolidate-lock` 没有被其他进程占用
```

### 6.3 为什么需要休眠重塑

长期记忆如果只追加不治理，会出现记忆腐烂：

```text
重复
冲突
过期
太长
不成体系
索引和正文不一致
```

所以需要类似数据库维护一样的过程：

```text
新增记忆
    ↓
积累一段时间
    ↓
后台审查
    ↓
合并 / 删除 / 更新 / 重写索引
    ↓
下次 session 使用更干净的记忆
```

### 6.4 休眠重塑改什么

主要改：

```text
MEMORY.md
topic memory files
```

不应该随意改：

```text
源代码
用户项目文件
Git 历史
业务数据
```

除非用户明确要求。

---

## 7. 六层记忆的关系图

```text
┌──────────────────────────────────────────────┐
│ 1. 指令记忆                                  │
│ CLAUDE.md / CLAUDE.local.md / rules           │
│ 作用：告诉模型规则、约束、风格、项目约定       │
└──────────────────────────────────────────────┘
                    ↓ 注入上下文

┌──────────────────────────────────────────────┐
│ 2. 短期记忆                                  │
│ 当前 messages / transcript / tool_use/result  │
│ 作用：保存当前 session 发生过什么             │
└──────────────────────────────────────────────┘
                    ↓ 当前任务中被不断引用

┌──────────────────────────────────────────────┐
│ 3. 工作记忆                                  │
│ Todo / Plan / AppState / task state           │
│ 作用：记录当前任务做到哪一步                  │
└──────────────────────────────────────────────┘
                    ↓ 上下文过长时压缩

┌──────────────────────────────────────────────┐
│ 5. 摘要记忆                                  │
│ compact summary / session memory              │
│ 作用：用摘要替代旧历史，让长会话继续           │
└──────────────────────────────────────────────┘
                    ↓ 有价值的信息沉淀

┌──────────────────────────────────────────────┐
│ 4. 长期记忆                                  │
│ Auto Memory / MEMORY.md / topic files         │
│ 作用：跨 session 保存稳定经验                  │
└──────────────────────────────────────────────┘
                    ↓ 后台治理

┌──────────────────────────────────────────────┐
│ 6. 休眠重塑                                  │
│ Self-Healing / memory maintenance             │
│ 作用：合并、去重、清理、更新长期记忆           │
└──────────────────────────────────────────────┘
```

注意：这里把摘要记忆放在第 5 层，是按你指定的六层命名；从运行流程看，它通常发生在短期记忆和长期记忆之间。

---

## 8. 按“加载时机”重新理解

| 层级 | 什么时候加载 | 是否持久化 | 是否每次都进上下文 |
|---|---|---|---|
| 指令记忆 | session 启动、读取相关目录文件时 | 是 | 大部分会进入上下文 |
| 短期记忆 | 当前会话进行中 | transcript 会落盘 | 只加载窗口内或压缩后的部分 |
| 工作记忆 | 当前任务执行时 | 部分可能落盘 | 当前任务相关时进入 |
| 长期记忆 | session 启动、需要 recall 时 | 是 | `MEMORY.md` 索引常进，topic 按需读 |
| 摘要记忆 | compact 后、恢复 session 时 | 是或半持久 | 通常会进入上下文 |
| 休眠重塑 | 后台/空闲/阈值触发 | 修改长期记忆文件 | 整理结果影响后续上下文 |



