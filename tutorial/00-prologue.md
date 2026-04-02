# 序章：一个最简 Agent 和它的局限

在开始分析复杂系统之前，先从最简单的实现出发。

---

## 最简 Agent：50 行伪代码

**什么是 Agent？** Agent 是一个能够自主执行多步任务的 AI 程序。与普通的"问一答一"的 LLM 调用不同，Agent 可以：调用工具（执行代码、读写文件、搜索信息），根据工具结果决定下一步，循环执行直到任务完成。

一个 Agent 的本质是一个循环：调用 LLM，执行工具，直到任务完成。

> **关于伪代码中的两个关键函数：**
> - `available_tools`：Agent 能使用的工具列表，在真实实现中不是静态列表，而是在启动时动态组装（内置工具 + 用户安装的 MCP 工具 + 功能开关控制的工具）
> - `execute_tool()`：执行单个工具调用。看起来简单，实际上是一个多步管线：输入校验 → 权限检查 → 前置钩子 → 执行 → 后置钩子 → 结果格式化。第 2 章详述

```python
# 最简 Agent 实现
function run_agent(user_message):
    messages = [{"role": "user", "content": user_message}]

    while True:
        # 1. 调用 LLM
        response = llm.call(
            system="You are a helpful assistant.",
            messages=messages,
            tools=available_tools
        )

        # 2. 追加响应到对话历史
        messages.append({"role": "assistant", "content": response.content})

        # 3. 检查是否完成
        if response.stop_reason == "end_turn":
            return response.text

        # 4. 执行工具调用
        tool_results = []
        for tool_call in response.tool_calls:
            result = execute_tool(tool_call.name, tool_call.input)
            tool_results.append({
                "tool_use_id": tool_call.id,
                "content": result
            })

        # 5. 把工具结果追加到对话
        messages.append({"role": "user", "content": tool_results})
        # 继续循环...
```

这段伪代码的核心逻辑：

1. **messages 是 LLM 的"记忆"**：每次调用都把完整的对话历史传给 LLM，LLM 才能理解上下文。每轮只增不减
2. **stop_reason 决定循环走向**：`stop_reason`（**停止原因**）是 LLM API 返回的字段，说明模型为何停止输出。`"end_turn"` 表示模型认为任务完成了；`"tool_use"` 表示模型想调用工具；`"max_tokens"` 表示输出被强制截断了
3. **工具结果以 user 消息回传**：工具执行结果以 `role: "user"` 的形式追加到 messages，下一轮 LLM 就能看到工具返回了什么
4. **唯一退出条件**：只有 `stop_reason == "end_turn"` 才退出循环——其他情况（包括工具调用）都继续

> **实现备注**：`stop_reason` 在流式 API 中通过 SSE 的 `message_delta` 事件传递，最终写入响应对象。见 `src/services/api/claude.ts` 第 2242 行附近。Token（令牌）是 LLM 处理文本的基本单位，约等于 4 个英文字符或 1-2 个中文字。

这段代码可以运行，处理简单任务没有问题。但在持续使用中，它会暴露几类真实问题。

---

## 五类必然出现的问题

### 问题 1：非正常终止无法恢复

**表现**: LLM 输出被截断（`stop_reason == "max_tokens"`），Agent 进入未定义状态。

当前实现只处理了 `end_turn`，对其他终止原因没有处理。`max_tokens` 意味着模型还没输出完就被强制停止——这时消息历史处于不一致状态（有半截的助手消息），直接 return 或 break 都不对。

**后续章节如何解决**: 第 1 章中，`queryLoop()` 为此专门设计了 `max_output_recovery` 和 `max_output_escalate` 两级恢复路径。

---

### 问题 2：并发工具调用冲突

**表现**: LLM 一次返回多个工具调用，两个写操作并行执行导致数据不一致。

现代 LLM 可以在一次响应中返回多个工具调用。上面的实现用 `for` 循环串行执行，效率低；如果改成并行执行，缺少并发安全检查，两个写操作可能互相覆盖。

**后续章节如何解决**: 第 2 章中，工具声明 `isConcurrencySafe` 属性，编排器据此自动分组，只有安全的工具才并行。

---

### 问题 3：长对话超出上下文限制

**表现**: 20 轮对话后 API 返回 413（prompt_too_long）。

每次工具调用都在 `messages` 数组里追加记录——工具输入、工具输出，少则几百 token，多则数千。消息数组只增不减，迟早会超过 LLM 的上下文窗口限制。

**后续章节如何解决**: 第 3 章中，五层压缩策略从无损到有损渐进处理；还有一层被动兜底：当 API 真的返回 413 时，触发紧急压缩后重试。

---

### 问题 4：Prompt Cache 利用率低

**表现**: 每次调用都重新处理完整 system prompt，产生不必要的 token 费用。

上面的实现每次都传递相同的 `system="You are a helpful assistant."`。在实际项目中，系统提示可能包含 200KB 的工具说明、项目规范等内容。LLM API 支持 prompt cache，但前提是缓存的内容保持稳定——把用户特有的内容（比如项目配置）混入 system prompt，会破坏跨用户的缓存复用。

**后续章节如何解决**: 第 4 章中，User Context 与 system prompt 分离放置，保持 system prompt 的稳定性以最大化 cache 命中率。

---

### 问题 5：缺少安全检查

**表现**: Agent 执行危险命令，或在未经用户授权的情况下修改重要文件。

上面的实现直接调用 `execute_tool()`，没有任何拦截。一旦 LLM 产生了危险的工具调用（无论是被误导还是推理错误），系统会无条件执行。

**后续章节如何解决**: 第 6 章中，权限系统在工具执行前插入三态决策（allow/deny/ask），多层规则覆盖不同来源的配置。

---

### 隐含的第 6 类问题：API 调用本身的失败

上面的实现假设 `llm.call()` 永远成功。真实网络环境中，还有：
- **网络超时**：请求发出去没有回应
- **速率限制**（HTTP 429/529）：调用太频繁，服务端拒绝
- **服务端错误**（HTTP 500/503）：API 服务临时不可用

不加处理的话，任意一种失败都会直接抛出异常、中断 Agent。第 5 章详述如何设计重试机制和故障恢复。

---

## 这些不是极端场景

容易误解的是，上面列出的问题听起来像是"边缘情况"——偶尔才会遇到。实际情况是：

- **非正常终止**: 只要任务足够复杂，LLM 输出被截断的概率就不低
- **并发冲突**: 一旦任务规模增大，LLM 会频繁产生批量工具调用
- **上下文超限**: 对于使用 Agent 完成长任务的用户，这几乎是必然遇到的
- **Cache 浪费**: 每天调用数百次时，未优化的 token 成本累计可观
- **安全风险**: 只要允许执行代码，就必须有安全边界

这不是关于如何把 50 行代码扩展到 5000 行的教程。它是关于**为什么**生产级 Agent 的每个组件都有其存在的理由。

后续章节将逐一解决这些问题，每章都会说明：问题的本质是什么，这个解法的权衡是什么，还可以怎么做。

---

## 下一步

**第 1 章**从 Agent 循环的状态机设计开始——这是解决问题 1（非正常终止）和建立整个 Agent 架构的基础。

---

## 源码导读

路径基于 [Claude Code 仓库](https://github.com/anthropics/claude-code) 根目录。行号为近似值，可能随版本变化。

| 概念 | 文件 | 关键位置 | 说明 |
|------|------|----------|------|
| 主循环入口 | `src/query.ts` | 第 307 行 `while (true)` | Agent 主循环的起点 |
| 工具注册 | `src/tools.ts` | 第 193 行 `getAllBaseTools()` | 所有内置工具的注册入口 |
| 工具执行管线 | `src/services/tools/toolExecution.ts` | 第 337 行 `runToolUse` | 单个工具的完整执行流程 |
| stop_reason 提取 | `src/services/api/claude.ts` | 第 2242 行附近 | 从 SSE 流的 `message_delta` 事件解析 |
