# Claude Agent SDK 与 claude.exe 完整调用流程总结

## 一、背景说明

本文档记录的是 **Python SDK 与 `claude.exe`（Claude Code Runtime）之间的一次外层协议交互事件流**。

### 1.1 三层架构

```
用户 Python 程序 / SDK
        ↓
  claude.exe / Claude Code Runtime
        ↓
      大模型 API
```

| 层级 | 是否具备大模型推理能力 | 主要职责 |
|------|------------------------|----------|
| **SDK / Python 程序** | 否 | 发送消息、接收事件、保存 session_id、展示日志、对接上层应用 |
| **claude.exe / Claude Code Runtime** | 具备 Agent Runtime 能力 | 拼接上下文、管理 tools、管理 skills、处理权限、调用模型、执行工具 |
| **大模型 API** | 是 | 根据上下文进行推理，生成回答或工具调用决策 |

### 1.2 本文档的定位

- **不是**最终发给大模型 API 的完整请求体
- **不是** Claude Code 内部完整执行链路
- **展示的是** SDK 与 `claude.exe` 之间暴露出来的事件流
- 真正负责 Agent 运行、Prompt 拼接、工具管理、权限判断、Skill 加载、子 Agent 调度和模型 API 调用的是 `claude.exe`

---

## 二、整体流程概览

### 2.1 一次简单请求的完整外层事件流

```
1. SDK 发送 initialize 控制请求
        ↓
2. claude.exe 返回 control_response 能力清单
        ↓
3. SDK 发送用户消息
        ↓
4. claude.exe 返回 system init 会话运行环境
        ↓
5. claude.exe 内部调用模型，并返回 assistant 回复
        ↓
6. claude.exe 返回 result 最终执行结果
```

### 2.2 对应日志中的事件顺序

```
SDK -> claude.exe
  control_request initialize
        ↓
claude.exe -> SDK
  control_response success
        ↓
SDK -> claude.exe
  user message ("1+3=几？")
        ↓
claude.exe -> SDK
  system init
        ↓
claude.exe -> SDK
  assistant message ("1+3=4")
        ↓
SDK 本地打印
  [模型回复] 1+3=4
        ↓
claude.exe -> SDK
  result success
```

---

## 三、分步详解

### 步骤 1：SDK 发送 `control_request initialize`

```
SDK -> claude.exe
type = control_request
subtype = initialize
```

**作用**：控制协议握手 + 连接级能力发现（Capability Discovery）。

SDK 通过 `initialize` 向 `claude.exe` 完成控制协议握手。一方面接收当前实例支持的能力，另一方面也会把 SDK 侧配置传给 `claude.exe`，例如 hooks、agents、skills 过滤等。

返回能力通常包括：
- 有哪些 commands？
- 有哪些 agents？
- 有哪些 models？
- 当前账号/认证来源是什么？
- 当前 output style 是什么？

> ⚠️ 这一步**尚未开始用户对话**，通常也还没有进入具体 session 的模型处理阶段。

---

### 步骤 2：claude.exe 返回 `control_response`

```
claude.exe -> SDK
type = control_response
subtype = success
```

**作用**：返回当前实例级别的全局能力清单。

| 字段 | 含义 |
|------|------|
| `commands` | 当前可用的命令详情（name、description、argumentHint 等） |
| `agents` | 当前可用的 Agent 详情 |
| `models` | 当前可选模型列表 |
| `account` | 当前账号或 token 来源 |
| `output_style` | 当前输出风格 |
| `available_output_styles` | 可选输出风格 |
| `pid` | 当前 `claude.exe` 进程号 |

> 📌 这是**全局能力信息**，不是某一次会话的运行状态。
> 字段以当前 `claude.exe` 版本实际输出为准，不同版本可能增减。

---

### 步骤 3：SDK 发送用户消息

```
SDK -> claude.exe
type = user
content = "1+3=几？"
session_id = ""
```

**作用**：SDK 将用户输入发送给 `claude.exe`。

- `session_id` 为空字符串 → 表示没有指定已有会话
- `claude.exe` 会**创建一个新的 session** 来处理该消息

> 如果后续要继续同一个会话，不是简单把 `session_id` 塞回普通 user message 就完事。通常应使用 `ClaudeAgentOptions(resume=...)`、`continue_conversation=True`、`session_id=...`，或者使用 `ClaudeSDKClient` 的多轮会话接口。

---

### 步骤 4：claude.exe 返回 `system init`

```
claude.exe -> SDK
type = system
subtype = init
```

**作用**：会话级初始化事件，返回**本轮会话运行环境快照**。

| 字段 | 含义 |
|------|------|
| `session_id` | 当前会话 ID |
| `cwd` | 当前工作目录 |
| `tools` | 当前会话可用的工具列表 |
| `slash_commands` | 当前可用的 `/xxx` 命令名列表 |
| `skills` | 当前会话可用的 Skill 名称列表 |
| `agents` | 当前可用的 Agent 列表 |
| `model` | 本轮实际使用的模型 |
| `permissionMode` | 当前权限模式 |
| `mcp_servers` | 已接入的 MCP 服务 |
| `memory_paths` | 当前项目 memory 路径 |
| `claude_code_version` | Claude Code 版本号 |
| `output_style` | 当前输出风格 |
| `fast_mode_state` | Fast Mode 状态 |

> 字段以当前 `claude.exe` 版本和本次配置实际输出为准；不同版本、不同权限模式、不同 setting sources、不同 MCP/Skill 配置下可能增减。

#### 为什么 SDK 需要 `system init`？

SDK 本身不具备大模型能力，不会自己决定调用哪个工具。`system init` 的作用在于：

- 保存 `session_id`，方便后续继续会话
- 展示当前 `cwd`、`model`、`permissionMode`
- 了解当前可用 tools / skills / agents / slash_commands
- 调试 Skill、MCP、memory 是否加载成功
- 记录日志和运行状态
- 给上层 UI 或调试面板做能力展示

#### `system init` 中的 skills 含义

`system init.skills` 表示**当前会话实际暴露/加载到的可用 Skill 列表**，不代表本机所有 Skill，也不代表本次请求实际调用了这些 Skill。它会受到 SDK 配置、setting sources、CLI 版本、skills 过滤等因素影响。

例如：
```
skills = [
  "docx",
  "frontend-design",
  "meeting-summary",
  "update-config",
  "verify",
  ...
]
```

> ⚠️ 判断某个 Skill 是否真正被调用，要看后续事件流中是否出现 `assistant -> tool_use: Skill` 或具体的 Skill 工具调用事件。本次 `1+3=几？` 的请求没有触发任何 Skill。

---

### 步骤 5：claude.exe 返回 `assistant`

```
claude.exe -> SDK
type = assistant
content = "1+3=4"
```

**作用**：返回模型生成的实际回答。

在此之前，`claude.exe` 内部会完成 Agent Runtime 工作：
- 拼接 system prompt
- 组织 messages
- 注入工具说明
- 注入当前环境信息
- 处理权限配置（如配置了 SDK `can_use_tool` 回调，`claude.exe` 会通过 `control_request` 回问 Python SDK，由 Python 代码返回允许或拒绝）
- 处理 skills / agents / commands 信息
- 调用大模型 API

本次请求非常简单，模型没有调用工具，也没有启动子 Agent，直接返回文本回答。

---

### 步骤 6：claude.exe 返回 `result`

```
claude.exe -> SDK
type = result
subtype = success
```

**作用**：本轮请求的最终汇总事件。

| 字段 | 含义 |
|------|------|
| `subtype = success` | 本轮执行成功 |
| `result` | 最终文本结果 |
| `stop_reason = end_turn` | 模型正常结束本轮 |
| `num_turns = 1` | 只有一轮模型推理，无工具调用循环 |
| `usage` | token 使用情况 |
| `modelUsage` | 按模型统计的 token 和费用 |
| `permission_denials` | 权限拒绝记录 |
| `duration_ms` | 总耗时 |
| `total_cost_usd` | 本轮费用 |

示例数据：
```
result = "1+3=4"
stop_reason = "end_turn"
num_turns = 1
input_tokens = 8119
cache_read_input_tokens = 25522
output_tokens = 10
total_cost_usd = 0.053606
```

---

## 四、关键概念辨析

### 4.1 `control_response` vs `system init`

| 维度 | `control_response` | `system init` |
|------|-------------------|---------------|
| **层级** | 连接级 / 实例级 | 会话级 / session 级 |
| **问题** | 这个 `claude.exe` 实例整体支持什么？ | 这一次具体会话实际运行在什么环境下？ |
| **类比** | 全局能力说明书 | 本轮会话运行状态 |
| **典型字段** | commands, agents, models, account, pid | session_id, cwd, tools, skills, model |

### 4.2 commands、slash_commands、skills 的关系

#### commands
- 来源：`control_response.commands`
- 内容：命令详情清单（name、description、argumentHint、aliases）
- 用途：SDK / UI 做展示、补全和帮助说明

#### slash_commands
- 来源：`system init.slash_commands`
- 内容：当前 session 可用的 `/xxx` 命令名列表
- 用途：仅告知本轮会话有哪些 slash command 可用

#### skills
- 来源：`system init.skills`
- 内容：当前 session 实际暴露/加载到的 Skill 名称列表
- 特点：很多 Skill 会同时注册成 slash command，因此与 `commands/slash_commands` 有大量重叠，但**并非完全等价**

**包含关系示意：**

```
commands / slash_commands
├── Skill 派生出来的命令
├── 用户自定义 slash command
├── 项目 command
├── 内置 command
└── 插件 command

skills
└── 只列出被识别为 Skill 的那一部分
```

---

## 五、和 Python SDK 源码的对应关系

下面是这次外层事件流在 Python SDK 代码中的主要落点：

| 流程 | SDK 代码位置 | 说明 |
|------|--------------|------|
| 用户调用 `query(prompt=...)` | `src/claude_agent_sdk/query.py` | 公开入口，只负责创建内部 client 并转发消息流 |
| 准备一次请求 | `src/claude_agent_sdk/_internal/client.py` 的 `InternalClient.process_query()` | 校验 session store、处理 resume/continue 相关临时目录 |
| 创建 transport | `InternalClient._process_query_inner()` | 默认创建 `SubprocessCLITransport` |
| 查找 `claude.exe` | `SubprocessCLITransport._find_cli()` | 优先找 SDK 包内 `_bundled/claude.exe`，再找系统安装 |
| 拼 CLI 命令 | `SubprocessCLITransport._build_command()` | 把 `ClaudeAgentOptions` 转成 `--model`、`--allowedTools`、`--mcp-config` 等 CLI 参数 |
| 启动子进程 | `SubprocessCLITransport.connect()` | 启动 `claude.exe`，建立 stdin/stdout/stderr 管道 |
| 开始读 stdout | `Query.start()` | 后台启动 `_read_messages()`，持续读取 `claude.exe` 输出 |
| 发送 initialize | `Query.initialize()` | 发送 `control_request initialize`，并等待 `control_response` |
| 发送用户问题 | `SubprocessCLITransport.write()` | 把 user message JSON 写入 `claude.exe` 的 stdin |
| 接收事件 | `Query._read_messages()` | 区分 `control_response`、`control_request`、`assistant`、`result` 等事件 |
| 处理 CLI 回调 SDK | `Query._handle_control_request()` | 处理权限回调、hook callback、SDK MCP 工具调用 |
| 转成 Python 对象 | `parse_message()` | 把原始 JSON 转成 `AssistantMessage`、`ResultMessage` 等 SDK 类型 |

> `query()` 是一次性调用风格：一轮结束后会关闭 `Query` 和底层子进程。若要做持续多轮交互，更适合使用 `ClaudeSDKClient`。

---

## 六、请求与事件统计

### 6.1 SDK 明确发给 `claude.exe` 的请求（2 次）

这里的“2 次”只针对本次 `1+3=几？` 这种无工具、无 hook、无 SDK MCP 的简单请求。复杂场景下，`claude.exe` 可能会发 `control_request` 回 SDK，SDK 也会额外发 `control_response` 回去。

| 次序 | 请求 | 目的 |
|------|------|------|
| 1 | `control_request initialize` | 完成控制协议握手，传递 SDK 侧配置，并接收 `claude.exe` 能力清单 |
| 2 | `user message` | 发送用户输入，触发 session 创建和模型处理 |

### 6.2 若包含内部模型 API 请求（3 次）

| 次序 | 请求 | 说明 |
|------|------|------|
| 1 | SDK -> claude.exe | initialize：控制协议握手和能力发现 |
| 2 | SDK -> claude.exe | user message：发送用户问题 |
| 3 | claude.exe -> LLM API | 模型推理：生成 assistant 回复 |

> 第 3 次模型 API 请求的完整 request body 未在日志中展示，只能通过 `assistant` 和 `result` 推断其发生。

### 6.3 事件流统计

| 事件 | 是否是请求 | 作用 |
|------|-----------|------|
| `control_request initialize` | ✅ 是 | SDK 发起控制协议握手和能力发现 |
| `control_response` | ❌ 否 | claude.exe 返回实例级能力清单 |
| `user message` | ✅ 是 | SDK 发送用户输入 |
| `system init` | ❌ 否 | claude.exe 返回会话级运行环境 |
| `assistant` | ❌ 否 | 返回模型生成内容 |
| `result` | ❌ 否 | 返回最终状态、token、费用、耗时 |

---

## 七、本次请求未发生的事项

本次 `1+3=几？` 是一次最简单的**无工具调用请求**。

以下事项**均未发生**：

- ❌ 工具调用（Tool Use）
- ❌ Skill 实际加载与执行
- ❌ 子 Agent 调用
- ❌ MCP 调用
- ❌ Bash / Read / Write 执行
- ❌ 上下文压缩
- ❌ 权限拒绝

> 虽然 `system init` 返回了大量 tools、skills、agents 信息，但这些只是**当前会话的可用能力声明**，不代表实际使用了它们。

---

## 八、最终结论

### 8.1 流程概括

```
1. SDK 初始化连接，完成控制协议握手并获取 claude.exe 能力清单；
2. SDK 发送用户问题；
3. claude.exe 创建新 session；
4. claude.exe 返回 system init，声明本轮运行环境；
5. claude.exe 组织上下文并调用模型；
6. 模型直接回答 "1+3=4"；
7. claude.exe 返回 result，汇总本轮耗时、token、费用和结束原因。
```

