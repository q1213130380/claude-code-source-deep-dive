# Claude Code 源码解剖：上下文、记忆、工具与多 Agent 内核

这是一组围绕 Claude Code 内部机制的源码阅读笔记，重点梳理它如何组织 System Prompt、上下文、记忆、工具调用、权限、Skills、多 Agent 和 SDK 事件流。

> 说明：本文档为个人源码阅读、日志观察和机制推演整理，不是 Anthropic 官方文档。不同版本的 Claude Code 实现可能变化，请以实际源码和运行日志为准。

## 适合谁读

- 想理解 Claude Code 为什么能处理长任务、复杂工具调用和多 Agent 协作的人
- 正在研究 Agent Runtime、Tool Use、Context Management、Memory、Prompt Cache 的开发者
- 想从工程实现角度拆解 Claude Code 架构设计的人

## 阅读路线

建议按下面顺序阅读：

1. [Claude Code System Prompt](./Claude_Code_System_Prompt.md)
2. [Claude Code 上下文管理机制](./Claude%20Code%20上下文管理机制.md)
3. [Claude Code 上下文压缩机制：四层压缩](./claude_code_上下文压缩机制.md)
4. [Claude Code Session Memory 压缩完整链路图](./claude_session_memory_compaction_flow.md)
5. [Claude Code 广义上下文与记忆管理六层模型](./Claude_Code_广义上下文与记忆管理六层模型.md)
6. [工具调用设计概览](./工具调用.md)
7. [Claude 权限体系简明说明](./Claude%20权限体系.md)
8. [Claude Code Skills 调用链路整理](./Claude_Code_Skills_调用链路整理.md)
9. [Claude Code 多 Agent 架构](./Claude_Code_多Agent架构.md)
10. [Claude Agent SDK 与 claude.exe 的一次无工具调用会话事件流](./Claude%20Agent%20SDK%20与%20claude.exe%20的一次无工具调用会话事件流.md)

## 内容地图

| 文档 | 主题 |
| --- | --- |
| [Claude_Code_System_Prompt.md](./Claude_Code_System_Prompt.md) | system、messages、tools、User Context、Prompt Cache 的边界 |
| [Claude Code 上下文管理机制.md](./Claude%20Code%20上下文管理机制.md) | 一次请求中的上下文处理链路 |
| [claude_code_上下文压缩机制.md](./claude_code_上下文压缩机制.md) | Microcompact、Auto-Compact、Traditional Compact、Session Memory Compact |
| [claude_session_memory_compaction_flow.md](./claude_session_memory_compaction_flow.md) | Session Memory 从后台维护到 compact 复用的完整流程 |
| [Claude_Code_广义上下文与记忆管理六层模型.md](./Claude_Code_广义上下文与记忆管理六层模型.md) | 指令记忆、短期记忆、工作记忆、长期记忆、摘要记忆、离线整理 |
| [工具调用.md](./工具调用.md) | Tool 抽象、工具来源、执行编排、流式工具调用、权限前置 |
| [Claude 权限体系.md](./Claude%20权限体系.md) | hooks、allow/deny/ask、rule-based permission、auto classifier |
| [Claude_Code_Skills_调用链路整理.md](./Claude_Code_Skills_调用链路整理.md) | Skill 如何加载成 Command，并通过 SkillTool 渐进式披露 |
| [Claude_Code_多Agent架构.md](./Claude_Code_多Agent架构.md) | Subagent、Fork Agent、Coordinator Mode、Team Mode、通信与隔离 |
| [Claude Agent SDK 与 claude.exe 的一次无工具调用会话事件流.md](./Claude%20Agent%20SDK%20与%20claude.exe%20的一次无工具调用会话事件流.md) | SDK 到 claude.exe 的初始化、消息、system init、assistant、result 流程 |

## 关键词

Claude Code, Agent Runtime, Tool Use, Skills, Multi-Agent, Context Management, Memory, Prompt Cache, Auto-Compact, Session Memory
