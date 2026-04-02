# 第 5 章：流式架构与容错

Agent 需要实时输出——用户不想等完整响应。Agent 也需要在 API 故障时保持稳定，而不是默默重试或直接崩溃。本章分析流式处理和错误恢复的设计。

---

## 5.1 AsyncGenerator 作为统一原语

本项目从 API 调用到工具执行到重试逻辑，全部使用 AsyncGenerator（异步生成器）作为数据流的统一表达方式。

为什么是 AsyncGenerator，而不是 callback 或 EventEmitter？

**AsyncGenerator（异步生成器）** 是一种可以暂停 (yield) 和恢复的异步迭代模式——可以把它想象成一根水管：消费者不"开水龙头"（调用 `next()`），水就不流（生产者暂停产出）；多根管道可以嵌套连接（`yield*`）；上游管道故障时可以关阀门（调用 `return()`）。

**背压（Backpressure）**: 消费者不调用 `next()`，生产者就不会继续产生数据。这避免了"生产者太快，消费者处理不过来"的情况——在流式传输中，如果 UI 渲染比 API 吐数据慢，背压让 API 自然减速。

**透明组合**（`yield*`）: 一个 generator 可以直接委托给另一个，调用者不需要知道数据来自哪里：

```python
# 底层：API 调用生产流式数据
async def* call_api(messages):
    async for chunk in http_stream(endpoint, messages):
        yield StreamEvent(type="text_delta", content=chunk)

# 中层：重试包装器，透明地转发数据
async def* with_retry(fn):
    for attempt in range(max_retries):
        try:
            async for event in fn():    # yield* 等价
                yield event
            return  # 成功，停止
        except RetryableError:
            yield HeartbeatEvent("Retrying...")
            await backoff(attempt)

# 上层：调用者只需要 for-await-of，不知道底层是否在重试
async for event in with_retry(lambda: call_api(messages)):
    render(event)
```

这段代码演示了管道的三层嵌套：

1. **底层 `call_api`**：负责与 HTTP 流通信，把原始 chunk 转换为结构化的 `StreamEvent`
2. **中层 `with_retry`**：负责重试逻辑，对上层完全透明——上层不需要知道底层是否在重试，只是不断消费事件
3. **上层调用者**：只写一个 `for-await-of` 循环即可，所有的重试、心跳、错误处理都被封装在下层

**取消能力**（`return()`）: 调用生成器的 `return()` 方法可以取消正在进行的流，触发 `finally` 块清理资源。

关键约束：**整个链路都必须是 AsyncGenerator**。如果链路中有一个环节用了阻塞式 `await`，上游的流式输出就无法传递到下游。这不只是某个函数的实现选择，而是整个系统的约定——混用会破坏背压机制和透明组合。MCP 外部工具（通过 stdio/SSE 通信）的返回结果也被包装成与内置工具相同的 Message 格式，`StreamingToolExecutor` 不需要区分二者。

---

## 5.2 重试中的心跳输出

传统重试逻辑在等待期间是静止的：

```python
# 传统做法：阻塞等待
def call_with_retry(fn):
    for attempt in range(3):
        try:
            return fn()
        except Exception:
            time.sleep(2 ** attempt)  # 阻塞 1s, 2s, 4s...
    raise MaxRetriesExceeded()
```

问题：等待期间，调用者什么都收不到。UI 冻结，CI 环境可能超时终止进程。

本项目的 `withRetry` 是 AsyncGenerator，在等待间隙持续 yield 心跳：

```python
async def* with_retry(fn, max_retries=3):
    backoff_seconds = [1, 2, 4]

    for attempt in range(max_retries):
        try:
            async for event in fn():
                yield event
            return  # 成功

        except RetryableError as e:
            if attempt == max_retries - 1:
                raise  # 最后一次也失败，上报

            wait_time = backoff_seconds[attempt]
            elapsed = 0

            # 等待期间每秒发送一次心跳
            while elapsed < wait_time:
                yield SystemEvent(
                    type="heartbeat",
                    message=f"API 暂时不可用，{wait_time - elapsed}s 后重试（第 {attempt+1} 次）"
                )
                await sleep(1)
                elapsed += 1
```

`with_retry` 的核心设计：

1. **等待期间仍然 yield**：在 backoff 等待期间，每秒 yield 一个心跳事件，而不是阻塞沉默——调用者持续收到数据，不会误以为系统挂了
2. **指数退避**：等待时间 1s → 2s → 4s，避免在 API 过载时加剧拥堵
3. **最后一次失败才真正上报**：前 N-1 次失败静默重试，只有最后一次也失败了才抛出异常交给上层处理
4. **调用者无感知**：上层只看到一个连续的事件流，心跳消息用 `type` 字段区分，不影响正常的事件处理逻辑

**实际效果**:

- UI 可以显示"正在重试..."而不是冻结
- CI/CD（GitHub Actions, Jenkins 等）检测到进程仍在活动，不会因超时终止
- 调用者不需要知道底层是否在重试——它只是 for-await-of 一个流，心跳消息按类型过滤即可

---

## 5.3 区分请求优先级

API 过载时（HTTP 529），不是所有请求都值得重试。

```python
class RequestPriority(Enum):
    FOREGROUND = "foreground"   # 用户交互，主对话
    BACKGROUND = "background"   # 摘要生成、标题生成、记忆更新

async def* call_with_priority(fn, priority: RequestPriority):
    async def* attempt():
        try:
            async for event in fn():
                yield event
        except APIOverloadedError:
            if priority == RequestPriority.BACKGROUND:
                # 后台请求：立即放弃，不重试
                yield SystemEvent(type="skipped", reason="API overloaded")
                return
            raise  # 前台请求：继续向上传播，交给重试逻辑处理

    async for event in attempt():
        yield event
```

优先级分类的核心逻辑：

1. **FOREGROUND（前台）**：用户正在等待的主对话响应。用户能感知延迟，遇到过载时触发重试逻辑
2. **BACKGROUND（后台）**：对话摘要生成、标题推断、记忆文件更新等辅助任务。用户感知不到，即使失败或跳过也不影响当前对话流程
3. **后台请求立即放弃的原因**：API 过载时，如果所有客户端都同时重试，会形成"**雷群效应**"（thundering herd）——大量重试进一步加剧过载，形成正反馈循环。低优先级请求主动退让是协作式退避，为高优先级请求腾出容量
4. **这是系统级决策**：不只是单个请求的优化，而是让整个系统在过载时更快恢复

为什么后台请求要立即放弃？

过载时，所有客户端同时重试会加剧拥堵。低优先级请求主动退出，为高优先级请求（用户正在等待的主对话）释放 API 容量。这是一个系统级的流量控制决策，不是单个请求的优化。

---

## 5.4 Fallback 模型与消息清理

主模型不可用时切换到 fallback 模型：

```python
async def* call_with_fallback(messages, primary_model, fallback_model):
    partial_events = []

    try:
        async for event in call_api(messages, model=primary_model):
            partial_events.append(event)
            yield event

    except ModelUnavailableError:
        # 已经 yield 出去的 partial_events 需要处理
        # 标记为 tombstone，让上层从会话历史中移除
        yield TombstoneEvent(events_to_remove=partial_events)

        # 用 fallback 模型重新生成
        async for event in call_api(messages, model=fallback_model):
            yield event
```

切换 fallback 时，主模型可能已经产生了部分流式输出（用户看到了一半的回答）。这些不完整的消息如果留在会话历史里，会干扰后续对话（LLM 会看到一段无意义的截断回答）。

`call_with_fallback` 的核心设计：

1. **边 yield 边追踪**：主模型每产出一个事件，就追加进 `partial_events`，同时转发给消费者——流还没中断前，用户能看到实时输出
2. **Tombstone 通知消费者**：主模型失败时，yield 一个携带 `partial_events` 的 TombstoneEvent，告诉消费者"这些事件作废了"
3. **消费者侧的清理**：消费者收到 Tombstone 后，需要调用 `StreamingToolExecutor.discard()` 取消该批次的工具执行，并从会话历史中移除这些不完整的消息——否则 LLM 下一轮会看到截断的半截回答
4. **fallback 无感衔接**：Tombstone 处理完后，fallback 模型的输出继续作为正常事件 yield，消费者不需要知道发生了模型切换

> **实现备注**：`StreamingToolExecutor.discard()` 的入口在 `src/services/tools/StreamingToolExecutor.ts` 第 69 行附近，负责取消正在执行中的工具并清理状态。会话历史中的移除操作发生在 `src/query.ts` 的 Tombstone 消费逻辑里。

---

## 5.5 恢复路径的代码比例

第 1 章列出了 `queryLoop` 的 7 种 continue 路径。实际查看 `src/query.ts`，约 40% 的代码与错误恢复相关：

```
queryLoop 代码分布（近似）:
    正常流程（happy path）: ~60%
        - 工具执行
        - 消息追加
        - 终止检查
    错误恢复路径: ~40%
        - max_tokens 处理
        - prompt_too_long 处理
        - 钩子阻塞处理
        - 折叠重试
        - 预算继续
```

这个比例反映了生产环境的现实：正常流程往往只占代码的一部分，大量工作在于处理各种异常情况。这不是过度工程——而是在生产运行中逐步发现并修复的真实问题的积累。

---

## 思考练习

场景：你有一个执行时间很长的工具，比如运行完整测试套件需要 60 秒。

问题：如何在等待期间向用户传递进度？

提示：工具协议中有 `on_progress` 回调：

```python
async def* run_test_suite(input, on_progress=None):
    process = start_subprocess("pytest", args)

    async for line in read_stdout(process):
        if on_progress:
            on_progress(ProgressEvent(
                type="test_output",
                content=line,
                timestamp=now()
            ))

    result = await process.wait()
    yield ToolResult(exit_code=result.returncode, output=...)
```

**`on_progress` vs `yield` 的区别**：

- **`on_progress` 是过程中的即时通知**（"实时弹幕"）：每当 pytest 输出一行，立刻推送给 UI 显示，用户能看到"正在运行第 17/42 个测试"。这是工具执行期间的状态更新，不进入 LLM 的消息历史
- **`yield` 是工具的最终交付物**：工具完成后才产出 `ToolResult`，这个结果会作为 `tool_result` 消息追加到会话历史，LLM 在下一轮能看到测试结果摘要

两者的本质区别：`on_progress` 是给用户看的实时展示，`yield` 是给 LLM 看的结构化结果。

**如果工具不支持进度回调**：最简单的方式是定时发送心跳——类似 5.2 节的 `with_retry`，在等待期间每秒 yield 一个 `HeartbeatEvent`，让 UI 显示"工具仍在运行（已等待 Xs）"。

**测试中途 crash 的处理**：进程意外退出时，`read_stdout` 会收到 EOF，`process.wait()` 返回非零退出码。这时仍然 `yield ToolResult(exit_code=1, output="进程崩溃")`——工具把错误信息包装成结果而不是抛出异常，LLM 收到后可以分析原因并决定是否重试。这延续了第 2 章工具协议的设计原则：**错误以结果形式返回，不以异常形式抛出**。

---

## 源码导读

路径基于 [Claude Code 仓库](https://github.com/anthropics/claude-code) 根目录。行号为近似值，可能随版本变化。

| 概念 | 文件 | 关键位置 | 说明 |
|------|------|----------|------|
| SSE 流解析 | `src/services/api/claude.ts` | 第 1979 行附近 | `switch(part.type)` 分发各类 SSE 事件 |
| 重试与心跳 | `src/services/api/withRetry.ts` | 全文 | AsyncGenerator 重试，等待期间 yield 心跳 |
| Tombstone 清理 | `src/services/tools/StreamingToolExecutor.ts` | 第 69 行附近 | `discard()` 取消工具执行，清理部分输出 |
| SSE 传输层 | `src/cli/transports/SSETransport.ts` | 全文 | 将流式事件推送到客户端 |
| 恢复路径 | `src/query.ts` | 第 307 行 `while (true)` | 各类容错路径在主循环中的位置 |
