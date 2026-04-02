# 第 3 章：上下文管理 —— 有限窗口下的策略

LLM 的上下文窗口是有硬限制的资源。Agent 的每次工具调用都会消耗这个资源。不加管理，任何长时间运行的 Agent 都会超限。本章分析如何在有限窗口内维持持久的对话。

---

## 3.1 问题的规模

一次典型的工具调用消耗多少 token？**Token** 是 LLM 处理文本的基本单位，约等于 4 个英文字符或 1-2 个中文字。

```
工具调用（LLM 输出）：
  tool_name: "bash"
  input: {"command": "find . -name '*.ts' | head -20"}
≈ 30 token

工具结果（追加到上下文）：
  output: "src/query.ts\nsrc/context.ts\n..."（20 个文件名）
≈ 100~300 token（取决于路径长度）
```

这是轻量的情况。如果工具输出是一个大文件的内容，或者一段代码的编译错误信息，可能轻松达到 2000~10000 token。

Claude 的上下文窗口是 200K token。20 轮对话中，如果每轮平均消耗 5000 token（3 次工具调用，每次结果 1000 token），就会超限。

> **实现备注**：代码中使用 `roughTokenCountEstimation()` 估算 token 数量，核心算法是 `Math.round(content.length / bytesPerToken)`，默认 `bytesPerToken = 4`。这是粗略估算，不是精确计数——精确计数需要调用 API，本身有延迟和成本。这就是为什么还需要 Reactive Compact 作为兜底（估算可能偏低，API 真正返回 413 时才触发紧急压缩）。见 `src/services/tokenEstimation.ts`。

---

## 3.2 五层压缩策略

本项目的上下文管理采用从轻到重的五层策略，类似操作系统的内存管理层级。

**五层策略的直觉**：可以类比手机存储空间管理：
- 照片先保存高清版到相册（L1：无损，只是移到磁盘）
- 删除不再需要的旧照片（L2：移除过期数据）
- 压缩照片质量（L3：有损但保留内容）
- 把旧照片归档为相册摘要（L4：折叠历史）
- 最终只保留相册目录（L5：完整摘要替换）

### L1：磁盘持久化（无信息损失）

工具结果超过大小阈值时，将完整结果写入磁盘，上下文中只保留摘要和文件路径：

```python
def store_tool_result(result: str, tool_use_id: str) -> str:
    if len(result) > LARGE_RESULT_THRESHOLD:
        path = write_to_disk(result, f"tool_result_{tool_use_id}.txt")
        return f"[结果已保存至 {path}，共 {len(result)} 字符]\n前 200 字符:\n{result[:200]}..."
    return result
```

这层策略的核心：

1. **信息不丢失**：只是从"热存储"（上下文）移到"冷存储"（磁盘），LLM 需要时可通过 Read 工具取回
2. **上下文中保留"摘要 + 路径"**：LLM 能知道结果存在、有多少内容、开头是什么，不需要重新生成
3. **对 LLM 透明**：LLM 看到的是一条说明，知道完整内容在哪里——这比悄悄删掉更安全

### L2：移除过期工具输出（低信息损失）

每轮检查工具结果，移除不再被引用的历史结果：

```python
def remove_stale_results(messages: List[Message]) -> List[Message]:
    # 找出还在被引用的 tool_use_id
    active_ids = find_referenced_tool_ids(messages)

    return [
        msg for msg in messages
        if not (msg.is_tool_result and msg.tool_use_id not in active_ids)
    ]
```

"过期"的判断标准：扫描后续的 assistant 消息，看是否有 content block 引用了对应的 `tool_use_id`。如果后续对话完全没有再引用某个工具结果（LLM 的推理和输出都没有用到它），则视为过期，可以移除。

### L3：选择性压缩单个工具输出（中等信息损失）

对体积大的工具结果进行摘要压缩，而不是移除：

```python
async def micro_compact_result(result: str, context: str) -> str:
    """使用 LLM 对单个工具结果生成摘要"""
    if len(result) < MICRO_COMPACT_THRESHOLD:
        return result

    summary = await llm.call(
        system="Summarize the following tool output, preserving key information.",
        messages=[{"role": "user", "content": f"Context: {context}\n\nOutput:\n{result}"}]
    )
    return f"[摘要] {summary}\n[原始结果已压缩]"
```

这层与 L2 的关键区别：L2 是直接移除，L3 是用 LLM 生成摘要后替换——保留了部分语义信息，但引入了额外的 LLM 调用（延迟 + 成本）。

### L4：分段对话折叠（高信息损失）

把对话的早期部分折叠成摘要：

```python
async def collapse_conversation(messages: List[Message], keep_recent: int = 10) -> List[Message]:
    """保留最近 N 条消息，折叠早期历史"""
    if len(messages) <= keep_recent:
        return messages

    old_messages = messages[:-keep_recent]
    recent_messages = messages[-keep_recent:]

    summary = await llm.call(
        system="Summarize this conversation history.",
        messages=old_messages
    )

    summary_message = Message(role="user", content=f"[对话历史摘要]\n{summary}")
    return [summary_message] + recent_messages
```

核心设计：保留最近 N 条消息（最新的上下文），把之前的历史压缩成一条摘要消息放在最前面。LLM 后续能看到历史的"概要"，但无法看到细节。

### L5：完整对话摘要（最高信息损失）

当 token 数超过阈值时，对整个对话历史调用 LLM 生成摘要，替换原始消息。

这是最激进的压缩，信息损失最大。项目中只在其他策略都无法将 token 降到可接受水平时才触发。

---

**五层策略的触发时机**：

- **L1** 在工具结果生成时立即应用（工具执行后立刻判断是否超阈值写磁盘）
- **L2-L3** 在自动压缩检查时触发（每次 API 调用前，检查当前 token 估算是否超过阈值）
- **L4-L5** 在 L2-L3 不足以降低 token 数时升级触发
- **Reactive Compact**（被动兜底）在 API 真正返回 413 时触发，对应第 1 章的 `reactive_compact_retry` 路径

见 `src/services/compact/autoCompact.ts`。

---

## 3.3 被动兜底：Reactive Compact

主动策略基于 token 估算来决定是否触发压缩。但 token 估算不是精确的——不同模型的 tokenizer 有差异，消息格式本身也占用 token。

所以还需要一层被动策略：

```python
async def call_with_reactive_compact(messages, deps):
    try:
        return await deps.llm_call(messages)
    except PromptTooLongError:
        # API 告诉我们真的超了，紧急压缩后重试
        compacted = await deps.compact(messages)
        return await deps.llm_call(compacted)  # 只重试一次
```

这对应第 1 章中的 `reactive_compact_retry` 路径。它的存在承认了一个现实：任何估算都可能有误差，系统需要有最后一道防线。

---

## 3.4 设计考量

### 电路断路器

L5 压缩需要调用 LLM 来生成摘要。如果此时 LLM 不可用（服务宕机、网络故障），压缩也会失败。失败的压缩被重试，重试也失败，形成循环。

项目设置了 3 次连续压缩失败后停止尝试（**断路器模式**，Circuit Breaker：连续失败 N 次后暂停重试，防止无限循环消耗资源），避免无限递归消耗资源：

```python
class CompactionCircuitBreaker:
    consecutive_failures: int = 0
    threshold: int = 3

    def record_failure(self):
        self.consecutive_failures += 1

    def is_open(self) -> bool:
        return self.consecutive_failures >= self.threshold
```

断路器的核心逻辑：

1. **记录失败次数**：每次压缩失败（LLM 调用失败、超时等）累加计数
2. **超阈值停止**：连续失败 3 次后，`is_open()` 返回 True，后续调用直接跳过压缩
3. **成功后重置**：压缩成功后，`consecutive_failures` 重置为 0，断路器关闭
4. **断路后的兜底**：断路器打开后，系统依赖 Reactive Compact（第 1 章的 `reactive_compact_retry` 路径）作为最后防线——真正 413 时再紧急压缩

### 子 Agent 的独立预算

子 Agent 克隆父 Agent 的上下文，但压缩状态（哪些内容已压缩、当前 token 估算）是独立的。子 Agent 的压缩不会影响父 Agent 的状态。

这在第 7 章多 Agent 部分会进一步讨论。

### 有损压缩的风险

L4 和 L5 会丢失信息。LLM 生成的摘要决定了什么被保留、什么被丢弃。

一般来说，LLM 倾向于保留"重要"信息（用户明确提到的需求、错误信息、关键文件路径），丢弃"噪音"（工具调用的详细步骤、中间状态的重复确认）。但这不是保证——关键信息被压缩掉后，Agent 的后续行为可能出错，且错误很难追溯到"压缩丢失了某个细节"。

这是一个无法完全避免的权衡：不压缩会超限失败，压缩会丢失信息。项目的选择是分层处理，尽量推迟有损操作，并在有损操作时让 LLM 自己决定什么重要。

---

## 源码导读

路径基于 [Claude Code 仓库](https://github.com/anthropics/claude-code) 根目录。行号为近似值，可能随版本变化。

| 概念 | 文件 | 关键位置 | 说明 |
|------|------|----------|------|
| 自动压缩调度 | `src/services/compact/autoCompact.ts` | 第 33 行附近 | 窗口计算与断路器状态管理 |
| 对话压缩实现 | `src/services/compact/compact.ts` | 全文 | L4/L5 折叠与摘要 |
| 微压缩 | `src/services/compact/microCompact.ts` | 全文 | L3 单工具结果压缩 |
| Token 估算 | `src/services/tokenEstimation.ts` | 全文 | `roughTokenCountEstimation` |
| 磁盘持久化 | `src/utils/toolResultStorage.ts` | 全文 | L1 大结果写磁盘 |
