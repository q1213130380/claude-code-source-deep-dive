



一次模型请求中的上下文压缩，可以分成两种视角：

### 视角一：五层压缩机制

这是从“压缩手段”角度看的：

```
Snip
→ Microcompact
→ Context Collapse
→ Autocompact
→ Reactive Compact
```

含义分别是：

| 层级 | 名称             | 作用                                                       |
| ---- | ---------------- | ---------------------------------------------------------- |
| 1    | Snip             | 裁剪旧历史，只保留结构或边界信息                           |
| 2    | Microcompact     | 清理旧工具结果，尤其是 Read、Bash、Grep、WebFetch 等大输出 |
| 3    | Context Collapse | 把中间历史折叠成摘要，不直接改原始历史                     |
| 4    | Autocompact      | 请求前发现上下文超阈值，主动做全量摘要压缩                 |
| 5    | Reactive Compact | API 已经返回 413 / prompt too long 后，应急压缩并重试      |

![img](https://pic.code-nav.cn/post_picture/1601072287388278786/nW7mVgmgEvCL3jLV.jpg)







### 视角二：一次请求的完整上下文处理链路

如果你要讲“一次请求到底怎么走”，应该写成完整链路：

```
1. Compact Boundary Slice
→ 2. Tool Result Budget / Content Replacement
→ 3. Snip
→ 4. Microcompact
→ 5. Context Collapse
→ 6. Autocompact
→ 7. API Request
→ 8. Context Collapse Drain
→ 9. Reactive Compact
```

注意：这里是**九个上下文体积控制点**，但不代表“九层压缩”。

更准确的说法是：

> 五层是核心压缩机制；九项是一次请求过程中的完整上下文治理链路。

------

## 2. 一次请求的完整流程

### 第 1 步：Compact Boundary Slice

这一步不是压缩，而是**从最近一次 compact boundary 后继续读取历史**。

如果之前已经发生过 `/compact` 或自动 compact，系统不会再把压缩前的完整旧历史重新塞给模型，而是从最近的 compact boundary 开始切片。

```
完整历史：
[A, B, C, compact_boundary, D, E, F]

请求时实际读取：
[compact_boundary, D, E, F]
```

作用是避免“已经压缩过的旧历史又被重新带回上下文”。

所以它更像：

> 已压缩历史的恢复边界 / 请求前历史切片机制。

不建议把它算作五层压缩之一。

------

### 第 2 步：Tool Result Budget / Content Replacement

这一步也不是传统压缩，而是**工具结果预算治理**。

Claude Code 里最容易撑爆上下文的，往往不是普通聊天文本，而是工具结果，例如：

```
Read 大文件
Bash 超长日志
Grep 大量匹配结果
WebFetch 长网页
WebSearch 长结果
```

所以在正式进入 Snip 之前，系统会先检查一个 user message 里的 `tool_result` 总量。如果超过预算，就优先替换一些大的、fresh 的 tool result。

大致逻辑是：

```
检查 tool_result 总量
→ 超预算
→ 找最大的 fresh tool result
→ 替换成稳定的 replacement
→ 保证后续 resume / cache 仍能复现同样结果
```

它解决的是：

> 工具结果太大，先把局部大块内容替换掉，避免后面所有压缩机制都被迫提前触发。

------

## 3. 五层主压缩机制

### 第 3 步：Snip

Snip 是最轻的一层，主要是**裁剪旧历史**。

它不是生成摘要，而是把旧消息从本次请求视图里剪掉，通常会插入一个 boundary marker，表示这里发生过裁剪。

可以理解成：

```
原始消息：
[A, B, C, D, E, F, G]

Snip 后请求视图：
[snip_boundary, E, F, G]
```

它的特点：

- 轻量，几乎不需要额外模型调用。
- 优先处理旧历史。
- 只影响发给 API 的消息数组，不一定改变 REPL/UI 里的完整历史。
- 会计算 `snipTokensFreed`。
- `snipTokensFreed` 会传给 Autocompact，用于后续阈值判断。

这一点很关键：
 Autocompact 做 token 判断时，需要扣掉 Snip 已经节省的 token，否则会误判“上下文还很大”。

所以 Snip 在链路里的意义是：

> 先用最低成本剪掉旧内容，尽量延后真正的摘要压缩。

------

### 第 4 步：Microcompact

Microcompact 主要处理**旧工具结果**。

它和 Snip 的区别是：

| 机制         | 处理对象     | 方式                        |
| ------------ | ------------ | --------------------------- |
| Snip         | 旧消息整体   | 裁剪消息                    |
| Microcompact | 工具结果内容 | 清空或卸载 tool result 内容 |

比如原来是：

```
tool_result:
  这里有 5000 行 Bash 输出……
```

Microcompact 后可能变成：

```
tool_result:
  [Old tool result content cleared]
```

它通常有两条路径。

------

#### 4.1 Time-based Microcompact

如果距离上次 assistant message 已经超过一定时间，例如 60 分钟，说明服务端 prompt cache 大概率已经冷掉。

这时候继续保留旧工具结果没有太大意义，于是可以直接把旧 tool result 内容替换成占位符。

```
旧 tool result 内容
→ [Old tool result content cleared]
```

它会保留最近若干个 tool result，避免上下文完全丢失当前工作依据。

------

#### 4.2 Cached Microcompact

如果服务端缓存还有效，就不一定直接改本地消息，而是通过 cache editing 机制让服务端删除缓存里的旧工具结果。

区别是：

| 路径          | 是否修改本地 messages | 主要动作                                      |
| ------------- | --------------------- | --------------------------------------------- |
| Time-based MC | 修改                  | 本地替换为 cleared 占位                       |
| Cached MC     | 不修改                | 通过 cache_edits 删除服务端缓存中的旧工具结果 |

所以 Microcompact 的准确定位是：

> 它不是对话摘要，而是工具结果瘦身。

------

### 第 5 步：Context Collapse

Context Collapse 是比 Snip 和 Microcompact 更高级的一层。

它不是直接删除消息，也不是全量 compact，而是把中间一段历史折叠成摘要。

可以理解成 IDE 里的代码折叠：

```
原始历史：
[A, B, C, D, E, F, G, H]

折叠 A-D 后：
[S1 摘要, E, F, G, H]
```

但关键点是：

> 原始历史仍然存在，只是请求 API 时看到的是 collapsed view。

它更像一种 **read-time projection**：

```
REPL 原始消息数组：不变
Collapse commit log：记录哪些消息被折叠成什么摘要
API 请求视图：重放 commit log 后生成折叠视图
```

它和 Autocompact 的区别非常重要：

| 对比项         | Context Collapse     | Autocompact    |
| -------------- | -------------------- | -------------- |
| 压缩粒度       | 局部消息段           | 大范围旧历史   |
| 是否改原始消息 | 通常不改，是投影视图 | 会替换消息数组 |
| 是否可恢复     | 更强                 | 较弱           |
| 成本           | 中等                 | 较高           |
| 目的           | 延缓全量 compact     | 真正重写上下文 |

> Context Collapse 是“局部折叠”，Autocompact 是“全局摘要”。前者更像投影，后者更像重写。

------

### 第 6 步：Autocompact

Autocompact 是请求前的主动压缩。

当前面几层仍然不能把上下文控制在阈值以下时，系统会判断是否需要自动 compact。

典型逻辑是：

```
当前 token 数 > effectiveContextWindow - buffer
→ 触发 Autocompact
```

Autocompact 触发后通常会先尝试：

```
trySessionMemoryCompaction()
```

如果 Session Memory 可用，就优先用已有 session summary 生成 compact 结果。

如果失败，再走普通的：

```
compactConversation()
```

也就是启动一个 fork agent / compact agent，把旧对话总结成摘要，然后构造新的消息数组。

可以写成：

```
Autocompact
  ├─ 优先尝试 Session Memory Compaction
  │   └─ 成功：用已有 session summary 构造 compact 后上下文
  │
  └─ 失败后走 Full Compact
      └─ fork agent 生成摘要，替换旧历史
```

它的关键特点：

- 是请求前主动触发。
- 是全量摘要压缩。
- 成本比 Snip / Microcompact / Collapse 都高。
- 会改变后续上下文结构。
- 成功后通常会重新加载一些上下文附件，例如 CLAUDE.md、Plan、Skill、文件 attachment 等。

------

### 第 7 步：API Request

当前面几步处理完以后，系统才真正发送模型请求。

这一步不是压缩层，但它是主动压缩和被动恢复的分界线。

```
请求前：
Snip / Microcompact / Collapse / Autocompact

请求后：
如果成功 → 正常流式返回
如果失败 413 → 进入恢复链路
```

------

## 4. 请求失败后的恢复链路

### 第 8 步：Context Collapse Drain

如果 API 返回 413 / prompt too long，系统不会马上把错误暴露给用户，而是先尝试恢复。

如果 Context Collapse 之前已经有 staged collapse，也就是有一些“准备折叠但还没提交”的内容，那么此时会先 drain。

```
API 返回 413
→ 检查是否有 staged collapse
→ 有的话全部提交
→ 重新生成 collapsed view
→ 重试 API 请求
```

所以 Context Collapse Drain 不是独立压缩层，而是：

> Context Collapse 在 413 场景下的恢复路径。

它的位置在 Reactive Compact 之前。

------

### 第 9 步：Reactive Compact

如果 Context Collapse Drain 后仍然不够，或者没有可 drain 的内容，就进入 Reactive Compact。

Reactive Compact 是最后兜底。

它和 Autocompact 最大区别是：

| 对比项       | Autocompact  | Reactive Compact   |
| ------------ | ------------ | ------------------ |
| 触发时机     | API 请求前   | API 返回 413 后    |
| 触发方式     | 主动估算     | 被动恢复           |
| 目标         | 提前避免超限 | 请求失败后救回来   |
| 是否一定发生 | 不一定       | 只有请求失败才发生 |

流程可以写成：

```
API Request
  ├─ 成功
  │   └─ 正常继续
  │
  └─ 失败：413 / prompt too long
      ├─ 先 withheld error，不立刻暴露
      ├─ 尝试 Context Collapse Drain
      ├─ 仍失败则 tryReactiveCompact()
      ├─ compact 成功后 buildPostCompactMessages()
      └─ 重试 query loop
```

Reactive Compact 的价值是：

> 不提前牺牲上下文，先让模型尽可能看到完整历史；只有服务端明确说太长时，才进行应急全量压缩。

------

## 5. 最终整理版流程图

可以直接放到你的文档里：

```
一次 query 请求的上下文压缩链路

用户输入
  ↓
QueryEngine.submitMessage()
  ↓
queryLoop()
  ↓
构建本轮 messagesForQuery
  ↓
[1] Compact Boundary Slice
    - 从最近一次 compact boundary 后读取历史
    - 避免压缩前旧历史重新进入上下文
  ↓
[2] Tool Result Budget / Content Replacement
    - 检查单条 user message 内 tool_result 是否过大
    - 对超大 fresh tool result 做替换
  ↓
[3] Snip
    - 裁剪旧消息
    - 插入 snip boundary
    - 计算 snipTokensFreed
  ↓
[4] Microcompact
    - 清理旧工具结果
    - Time-based：本地替换为 cleared 占位
    - Cached：通过 cache_edits 删除服务端缓存内容
  ↓
[5] Context Collapse
    - 对中间历史做局部折叠摘要
    - 原始消息不一定被改写
    - API 看到的是 collapsed view
  ↓
[6] Autocompact
    - 请求前主动判断 token 是否超阈值
    - 优先尝试 Session Memory Compaction
    - 失败后走 Full Compact
  ↓
[7] API Request
    - 正常则流式返回
    - 如果 413 / prompt too long，则进入恢复链路
  ↓
[8] Context Collapse Drain
    - 提交 staged collapses
    - 重新生成 collapsed view
    - 重试请求
  ↓
[9] Reactive Compact
    - 最后兜底
    - 生成全量摘要
    - buildPostCompactMessages()
    - 重试 query loop
```

------

