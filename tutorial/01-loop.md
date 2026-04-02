# 第 1 章：Agent 循环 —— 状态机设计

序章的最简实现只有一种退出路径：`end_turn`。生产环境需要处理更多情况。本章分析 Agent 循环如何从简单的 while 循环演进为一个带状态的恢复机制。

---

## 1.1 三阶段演进

### 阶段一：最简循环

```python
while True:
    response = llm.call(messages)
    if response.stop_reason == "end_turn":
        break
    execute_tools(response.tool_calls)
```

这段代码的核心逻辑：

1. **退出条件唯一**：只有 `end_turn` 才退出，其他任何情况都默认继续
2. **没有错误分支**：`max_tokens`（截断）、服务端错误等情况都会走到 `execute_tools`，行为未定义

问题：只处理了正常终止。其他 stop_reason（`max_tokens`, `tool_use`, 服务端错误）都没有处理。

---

### 阶段二：加入终止条件

```python
while True:
    response = llm.call(messages)

    match response.stop_reason:
        case "end_turn":
            return response.text
        case "max_tokens":
            raise Error("output truncated")   # 还是不对
        case "tool_use":
            execute_tools(response.tool_calls)
        case _:
            raise Error("unknown stop reason")
```

这段代码的核心逻辑：

1. **按 stop_reason 分类处理**：比阶段一进步——不同的终止原因走不同的分支
2. **`max_tokens` 的处理是错的**：直接抛错意味着放弃了模型已经输出的部分内容，而不是尝试恢复
3. **依赖 stop_reason 驱动工具调用**：通过 `"tool_use"` 分支决定是否执行工具

> **实现备注**：你可能会问——既然 `stop_reason == "tool_use"` 说明要调用工具，为什么不直接用它作为信号？
>
> 因为 `stop_reason` 并不总是可靠的。`src/query.ts` 第 554 行的注释明确写道："stop_reason === 'tool_use' is unreliable -- it's not always set correctly."
>
> 真实代码检查的是 assistant 消息的 content 数组里是否存在 `type === "tool_use"` 的 block（`src/query.ts` 第 829-834 行）。有 tool_use block 就继续，没有就停止——依赖实际内容，而不是依赖元数据字段。这是防御性编程的体现：不信任间接推断出的状态，检查实际内容。

进步：明确处理了不同的 stop_reason。

问题：`max_tokens` 时直接抛错，等于放弃了这一轮的工作。实际上 LLM 可能已经完成了大部分输出，只是被截断了尾部——可以尝试让它继续。

---

### 阶段三：完整状态机（本项目的 queryLoop）

```python
function query_loop(initial_messages, deps):
    state = LoopState(messages=initial_messages)

    while True:
        response = deps.llm_call(state.messages)
        state.last_response = response

        # 决定下一步动作
        transition = decide_transition(state, response)

        match transition.action:
            case "next_turn":
                # 正常继续：执行工具，追加结果
                results = execute_tools(response.tool_calls)
                state.messages.extend(results)

            case "reactive_compact_retry":
                # 上下文超限：紧急压缩后重试同一轮
                state.messages = deps.compact(state.messages)
                continue

            case "max_output_recovery":
                # 输出截断（第一次）：追加继续指令
                state.messages.append(continuation_prompt())
                continue

            case "max_output_escalate":
                # 输出截断（多次）：升级处理
                state.messages = deps.handle_escalation(state.messages)
                continue

            case "stop_hook_blocking":
                # 钩子阻止停止：等待钩子处理完成
                await deps.wait_for_hook(state.hook_result)
                continue

            case "collapse_drain_retry":
                # 折叠压缩后重试
                state.messages = deps.collapse(state.messages)
                continue

            case "token_budget_continuation":
                # 预算充足，自动继续输出
                state.messages.append(budget_continuation_prompt())
                continue

            case "stop":
                return state.final_result()

        # 记录转换原因，便于调试
        state.last_transition = transition
```

这段伪代码的核心逻辑：

1. **状态机模型**：每次迭代不仅调用 LLM，还会根据响应的类型决定"转换路径"——是继续、恢复，还是停止
2. **`decide_transition()` 是决策核心**：根据当前状态和响应内容，返回一个带 `reason` 字段的转换动作。实际代码中没有这个独立函数——决策逻辑是 `while` 循环内的一系列 if-else 分支，每个分支构建新的 `state = { transition: { reason: '...' }, messages: [...] }` 然后 `continue`
3. **每种异常对应独立恢复路径**：遇到截断有截断的恢复方式，遇到上下文超限有上下文超限的恢复方式，不再统一抛错
4. **`transition.reason` 贯穿始终**：记录每次循环继续的原因，是调试的关键（详见 1.3 节）

关键变化：每种异常情况对应一个具体的恢复动作，而不是统一抛错。`transition.reason` 字段记录了为什么发生这次转换。

---

## 1.2 七种 continue 路径解析

这 7 种路径不是一开始设计好的，而是在生产运行中逐一发现并添加的。每种路径对应一类真实故障。

| 路径 | 触发条件 | 恢复动作 |
|------|----------|----------|
| `next_turn` | 正常工具调用完成 | 追加结果，继续 |
| `reactive_compact_retry` | API 返回 413 (prompt_too_long) | 紧急压缩消息历史，重试当前轮次 |
| `max_output_recovery` | `stop_reason=max_tokens`，escalate 后仍截断 | 追加"请继续"指令 |
| `max_output_escalate` | `stop_reason=max_tokens`，第一次 | 将输出上限从 8K 升级到 64K 重试 |
| `stop_hook_blocking` | 停止钩子返回"需要继续" | 等待钩子，不立即退出 |
| `collapse_drain_retry` | 主动上下文折叠完成 | 重试，消费折叠结果 |
| `token_budget_continuation` | 还有 token 预算且输出未完整 | 让模型继续输出 |

**三个需要额外解释的路径：**

**stop_hook_blocking**：停止钩子（Stop Hook）是用户在 `.claude/settings.json` 的 `hooks` 配置中定义的回调脚本，在 Agent 即将结束时运行（例如：检查代码是否通过测试、验证文件格式是否正确）。如果钩子脚本返回 `{ "decision": "block" }`，循环就不退出，Agent 需要继续处理钩子给出的反馈。

**max_output_escalate**：`max_tokens` 截断时，第一步不是追加"请继续"提示词，而是先尝试升级输出上限——将 `max_tokens` 从保守的默认值（如 8K）提升到 64K（`ESCALATED_MAX_TOKENS`），用更大的 token 空间重新请求同一轮。只有升级后仍然被截断，才走 `max_output_recovery`（追加继续指令）。这样避免了不必要的额外 LLM 调用。

**token_budget_continuation**：Token 预算（Token Budget）是本次 Agent 会话的最大输出 token 总量设定。当模型停止输出但预算还有剩余、且输出看起来未完成时，系统自动追加提示让模型继续，直到预算耗尽或任务完成。

难点不在于实现单个路径，而在于**穷举**——遗漏一种路径，就意味着对应的故障场景下 Agent 会异常退出，而且故障往往难以复现（需要特定的上下文长度、特定的 stop_reason 组合）。

---

## 1.3 `transition.reason`：一个被低估的字段

每次 continue 时记录原因看起来是小事，但它解决了一个实际问题。

调试 Agent 时，最常见的困惑是"为什么这一轮重试了？"——不看消息历史的话，从外部完全无法判断。如果有 `transition.reason` 字段，直接打印日志就能看到答案。

它还使测试更直接：

```python
# 不好：间接检查副作用
def test_max_tokens_recovery():
    agent = run_with_max_tokens_response()
    assert "请继续" in agent.last_message  # 脆弱，依赖消息内容

# 好：直接断言状态转换
def test_max_tokens_recovery():
    agent = run_with_max_tokens_response()
    assert agent.last_transition.reason == "max_output_recovery"
    assert agent.last_transition.action == "max_output_recovery"
```

---

## 1.4 依赖注入：让循环可测

`queryLoop` 的外部依赖通过 `deps` 对象注入：

```python
class LoopDeps:
    llm_call: Callable          # LLM API 调用
    compact: Callable           # 上下文压缩
    generate_id: Callable       # 消息 ID 生成
    get_timestamp: Callable     # 时间戳（可控）
    abort_signal: AbortSignal   # 取消信号
```

`LoopDeps` 的核心设计：

1. **声明外部依赖**：将所有"不属于循环逻辑本身"的操作集中声明——LLM 调用、压缩函数、ID 生成等
2. **使依赖可替换**：生产时注入真实实现，测试时注入 mock，循环内部代码不变
3. **`abort_signal` 是取消入口**：任何地方想中断 Agent 运行，发送信号到这里即可，循环会在下一次检查时退出

测试时替换为 mock：

```python
def test_compact_triggered_on_413():
    compact_called = []

    deps = LoopDeps(
        llm_call=lambda _: Response(error="prompt_too_long"),
        compact=lambda msgs: (compact_called.append(True), msgs[:10])[1],
        generate_id=lambda: "test-id",
        # ...
    )

    run_query_loop(messages=long_messages, deps=deps)
    assert len(compact_called) > 0
```

不用依赖注入也可以写测试，但需要 mock 全局函数，测试间互相干扰。更重要的是，依赖注入迫使你**明确声明循环的外部依赖是什么**——这本身就是有价值的设计约束。

---

## 1.5 设计权衡

这 7 种路径用控制流实现，还是用显式状态机库？

| 方案 | 优点 | 缺点 |
|------|------|------|
| 控制流（本项目：`continue` + `match`） | 简洁，利用语言原生语法，不需要额外依赖 | 路径多时，`match` 分支可读性下降 |
| 形式化状态机库（XState 等） | 状态转换可视化，能生成状态图 | 额外依赖，学习成本，可能过度抽象 |
| 异常驱动（try-catch） | 代码短，"异常即错误" | 不同类型的故障混在同一个 catch 里，难以细分处理 |

本项目选择控制流，理由是简洁且直接。状态机库适合状态非常多、转换关系复杂的场景，对于 7 种路径的循环来说引入成本大于收益。

---

## 思考练习

这 7 种路径覆盖了已知的故障场景。还有哪些情况可能需要 continue 而非终止？

几个方向：
- **网络临时断开后恢复**: LLM 调用超时后重试，与 `reactive_compact_retry` 类似但原因不同，是否需要独立路径？
- **用户中途修改了文件**: Agent 正在读一个文件，文件内容在工具调用间隙被用户修改，下一轮的上下文是否需要刷新？
- **工具执行超时**: 某个工具调用卡住了，超时后如何处理——重试？跳过？通知 LLM？

这些场景是否需要独立的恢复路径，取决于错误是否可恢复、恢复策略是否与已有路径冲突。没有通用答案，需要在实际运行中观察。

---

## 源码导读

路径基于 [Claude Code 仓库](https://github.com/anthropics/claude-code) 根目录。行号为近似值，可能随版本变化。

| 概念 | 文件 | 关键位置 | 说明 |
|------|------|----------|------|
| 主循环 | `src/query.ts` | 第 307 行 `while (true)` | 循环入口，所有 7 种路径都在这里 |
| stop_reason 不可靠 | `src/query.ts` | 第 554 行注释 | 为什么实际代码不依赖 stop_reason |
| tool_use 块检测 | `src/query.ts` | 第 829-834 行 | 真正决定循环是否继续的信号 |
| max_output 两级恢复 | `src/query.ts` | 第 1188-1252 行 | escalate 到 64K → recovery 追加继续 |
| stop_reason 提取 | `src/services/api/claude.ts` | 第 2242 行 | 从 SSE `message_delta` 事件提取 |
| 停止钩子 | `src/query/stopHooks.ts` | 第 65 行 | `handleStopHooks()` 生成器 |
| 停止钩子定义 | `src/utils/hooks.ts` | 第 3639 行 | `executeStopHooks()` 入口 |
| Token 预算 | `src/query/tokenBudget.ts` | 整个文件 | 预算管理逻辑 |
| 依赖注入类型 | `src/query/deps.ts` | 整个文件 | `LoopDeps` 等价类型定义 |
