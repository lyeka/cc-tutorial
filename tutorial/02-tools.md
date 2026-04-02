# 第 2 章：工具协议 —— 设计与执行

工具是 Agent 与外部世界交互的唯一方式。本章关注两个问题：工具如何定义（协议设计），以及工具如何执行（并发与管线）。

---

## 2.1 工具协议：30+ 字段的必要性

初次看到 30+ 字段的工具类型定义，第一反应可能是"过度设计"。但拆开来看，每个字段类别都解决一个具体问题：

```python
class Tool:
    # --------------------------------------------------
    # 输入定义：执行前验证参数合法性
    # --------------------------------------------------
    name: str
    description: Callable[[], str]    # 函数而非字符串，支持动态生成
    input_schema: ZodSchema           # 运行时校验（Zod：TypeScript 运行时类型校验库）

    # --------------------------------------------------
    # 安全属性：决定执行策略
    # --------------------------------------------------
    is_read_only: bool = False         # 是否只读（影响权限检查）
    is_concurrency_safe: bool = False  # 是否并发安全（影响执行策略）
    is_enabled: bool = True

    # --------------------------------------------------
    # 执行控制
    # --------------------------------------------------
    call: Callable[[Input], AsyncGenerator]   # 实际逻辑
    interrupt_behavior: InterruptBehavior     # 中断时如何处理（见下）

    # --------------------------------------------------
    # 展示（给用户看的）
    # --------------------------------------------------
    render_tool_use_message: Callable        # 美化展示工具调用
    render_tool_result_message: Callable     # 美化展示结果

    # --------------------------------------------------
    # 钩子（贡献到系统提示）
    # --------------------------------------------------
    prompt: Callable[[], str] = None  # 该工具的使用说明，注入系统提示
```

这个类型定义的核心设计：

1. **工具不只是函数**：工具需要向系统声明自己的安全属性（只读？并发安全？），系统才能自动决定如何执行它（串行/并行、需要权限检查）
2. **`description` 是函数而非字符串**：因为描述可能依赖运行时状态——例如 BashTool 的描述会根据当前操作系统和已授权的规则动态生成不同的提示内容
3. **`interrupt_behavior` 定义中断策略**：当用户在工具执行过程中提交新消息时，`'cancel'` 表示立即停止并丢弃当前工具结果，`'block'` 表示工具继续运行、新消息排队等待。默认值是 `'block'`
4. **`prompt()` 方法让工具自主贡献系统提示**：每个工具可以通过 `prompt()` 向系统提示注入自己的使用说明，而不是在某个中心文件里集中管理（第 4 章详述）

这些字段的分组方式揭示了工具协议的设计意图：工具不只是"一个函数"，它还需要告诉系统**如何安全地调用它**、**如何向用户展示它**、**如何让 LLM 更好地使用它**。

---

## 2.2 Fail-Closed 默认值

`buildTool` 工厂函数的安全属性默认值：

```python
def build_tool(spec):
    return Tool(
        # 安全相关属性默认为最保守的值
        is_read_only = spec.get("is_read_only", False),         # 默认有写操作
        is_concurrency_safe = spec.get("is_concurrency_safe", False),  # 默认不并发安全
        requires_permission = spec.get("requires_permission", True),   # 默认需要权限
        # ...
    )
```

含义：新工具如果忘记声明安全属性，系统将其视为"不安全、有写操作"——执行时串行、需要权限检查。

这是 **Fail Closed** 原则的直接体现。另一种设计是默认信任（新工具默认安全，需要主动声明危险性）。两种默认值带来不同的行为：

| 默认值 | 好处 | 风险 |
|--------|------|------|
| Fail Closed（默认不安全） | 忘记声明也不会产生安全漏洞 | 可能降低执行效率（不必要的串行化） |
| 默认信任（默认安全） | 开发者不需要记住声明安全属性 | 忘记声明危险属性会导致安全漏洞 |

在安全系统中，Fail Closed 几乎总是更好的选择——效率可以优化，但安全漏洞的代价通常更高。

---

## 2.3 工具执行管线

单个工具的执行不是直接调用 `tool.call(input)`，而是经过一个管线：

```python
async function execute_tool(tool, raw_input, context):
    # Step 1: 输入校验（失败则直接返回错误，不执行）
    validated_input = tool.input_schema.parse(raw_input)

    # Step 2: 权限检查
    permission = check_permission(tool, validated_input, context)
    if permission == "deny":
        return ToolResult.denied()
    if permission == "ask":
        approved = await prompt_user(tool, validated_input)
        if not approved:
            return ToolResult.denied()

    # Step 3: 前置钩子
    await run_pre_hooks(tool, validated_input)

    # Step 4: 执行
    result = await tool.call(validated_input)

    # Step 5: 后置钩子
    await run_post_hooks(tool, result)

    # Step 6: 结果格式化
    return format_result(tool, result)
```

这个管线的核心设计：

1. **输入校验在最前面**：参数格式错误立即返回友好错误信息，LLM 读到后可以修正参数重试。不是抛出异常——异常信息对 LLM 无意义
2. **权限检查有三种结果**：`allow`（自动放行）、`deny`（直接拒绝）、`ask`（暂停等用户决定）——第 6 章详述三态权限机制
3. **前置/后置钩子是扩展点**：
   - 前置钩子（**PreToolUse**）：在工具执行前运行，可用于日志记录、参数验证、或有条件地阻止执行
   - 后置钩子（**PostToolUse**）：在工具执行后运行，可检查结果、记录指标、或修改返回值
   - 用户在 `.claude/settings.json` 的 `hooks` 配置项中定义这些钩子脚本
4. **结果格式化让 LLM 能读懂**：不同工具的原始输出格式各异，格式化步骤将其转换为结构化的 `ToolResult`，LLM 才能准确理解工具执行结果

每个步骤都有失败路径。输入校验失败返回格式化的错误（而不是抛出异常——LLM 需要能读懂错误信息以便修正参数），权限被拒绝时有独立的结果类型（区分"执行失败"和"被拒绝"）。

---

## 2.4 流水线并行执行

这是本项目工具执行中最值得关注的设计：**不等模型输出完成就开始执行工具**。

**传统做法**:
```
[模型输出工具调用] → [等待输出完成] → [执行工具] → [追加结果]
总时间 = 模型输出时间 + 工具执行时间
```

**流水线做法**（`StreamingToolExecutor`）:
```
[模型开始输出] → [工具调用1到达] → [立即开始执行工具1]
                → [工具调用2到达] → [立即开始执行工具2]
[模型输出完成] → [等待还在执行的工具完成]
总时间 ≈ max(模型输出时间, 工具执行时间)
```

对于工具执行时间长于模型输出时间的场景（比如执行一个耗时的命令），这个优化可以显著减少总等待时间。

**但流水线带来了三个需要解决的问题：**

### 问题一：乱序完成

工具1先到达但执行慢，工具2后到达但执行快。工具2先完成。结果需要按原始顺序返回（LLM 的 tool_use_id 要对应）。

解法：每个工具调用维护状态，用有序缓冲区管理输出：

```python
class ToolState(Enum):
    QUEUED = "queued"           # 收到但未开始执行
    EXECUTING = "executing"     # 正在执行
    COMPLETED = "completed"     # 执行完成，等待按序输出
    YIELDED = "yielded"         # 已输出

# 只有当前序号的工具完成时才输出，其他的等待
function yield_in_order(tool_states):
    for tool in tool_states:
        if tool.status != COMPLETED:
            break    # 等待，不跳过
        yield tool.result
        tool.status = YIELDED
```

`yield_in_order` 的关键逻辑：

1. **按序扫描，遇到未完成就停**：如果工具1还在执行，即使工具2已完成，也不输出工具2的结果——保证 LLM 看到的结果顺序与工具调用顺序一致
2. **状态转换是单向的**：`QUEUED → EXECUTING → COMPLETED → YIELDED`，每个工具的状态只往前进，不回退
3. **与 AsyncGenerator 管线衔接**：`yield_in_order` 本身也是生成器，配合第 5 章的流式管线使用，工具结果按序"流出"给主循环

> **实现备注**：`StreamingToolExecutor` 中 `addTool()` 在流式接收到 `tool_use` 块时被调用（`src/query.ts` 第 842 行附近），而不是等模型输出全部完成。ToolStatus 状态机在 `src/services/tools/StreamingToolExecutor.ts` 第 40 行附近定义。

### 问题二：失败级联

工具1执行失败，应该取消同批次还在执行的工具2和工具3吗？

答案是取消同批次（sibling），不取消整个轮次。

```python
# 每批次共享一个 abort controller
batch_abort = AbortController()

for tool_call in batch:
    execute_async(
        tool_call,
        abort_signal=batch_abort.signal,
        on_error=lambda: batch_abort.abort()  # 一个失败，取消兄弟
    )
```

取消 sibling 而非全部，是因为不同批次的工具可能属于不同的逻辑任务，一个任务失败不必取消另一个任务正在执行的工具。

### 问题三：并发安全分区

不是所有工具都能并行。读操作通常安全，写操作可能冲突。

```python
function partition_tools(tool_calls):
    parallel_batch = []
    serial_queue = []

    for tc in tool_calls:
        tool = get_tool(tc.name)
        if tool.is_concurrency_safe:
            parallel_batch.append(tc)
        else:
            serial_queue.append(tc)

    # 并发安全的一批并行，其他的串行
    return parallel_batch, serial_queue
```

工具开发者通过声明 `is_concurrency_safe=True` 来加入并行池。如果忘记声明（默认 `False`），工具会走串行路径——Fail Closed 原则再次体现。

---

## 2.5 BashTool：安全设计案例

BashTool 目录下有 18 个文件，大部分与安全相关。这个规模暗示了一个事实：允许 Agent 执行任意 shell 命令，是整个系统中风险最集中的地方。

安全检查层级：

```
输入: shell 命令字符串
    │
    ├─ 词法层 (bashSecurity.ts)
    │   正则检测命令替换模式
    │   $(), ${}, <(), =() 等 8 种模式
    │   局限: 不理解嵌套结构，$( $(dangerous) ) 可能漏判
    │
    ├─ 语法层 (treeSitterAnalysis.ts)
    │   Tree-sitter 解析 AST
    │   理解命令的结构而非单纯字符串
    │   局限: 不覆盖所有 shell 方言（bash/zsh/sh 有差异）
    │
    ├─ 语义层 (zshSecurity.ts)
    │   Zsh 特有危险命令黑名单
    │   zmodload, ztcp, zsocket 等
    │   局限: 只覆盖已知危险命令，新版本可能有新命令
    │
    ├─ 路径层 (pathValidation.ts)
    │   可访问目录白名单
    │   防止访问系统目录
    │   局限: 符号链接可能绕过
    │
    ├─ 运行时层 (sandbox.ts)
    │   OS 级沙箱（macOS sandbox-exec / Linux seccomp）
    │   只读模式限制文件写入
    │   局限: 沙箱逃逸，容器内运行时效果有限
    │
    └─ AI 层 (yoloClassifier.ts)
        LLM 判断命令意图
        理解语义（"删除所有备份" vs "备份所有内容"）
        局限: 可能被精心构造的 prompt 误导
```

多层叠加的逻辑：不期望任何单层是完美的，而是让攻击者需要同时绕过所有层。每一层独立失效的概率是 p，六层同时失效的概率约是 p^6。

---

## 最佳实践与反模式

**最佳实践**:
- 工具声明安全属性（is_read_only, is_concurrency_safe）而非依赖调用者猜测
- 输入校验失败返回错误信息而非抛出异常（LLM 需要能读懂并修正）
- 工具通过 `prompt()` 方法自主贡献系统提示内容，而非在中心位置维护

**反模式**:
- 工具函数直接抛出异常（LLM 看到的是"工具执行失败"而不是"参数 X 的格式不对"）
- 并发执行所有工具（未考虑并发安全性）
- 在工具内部修改全局状态（破坏并发执行的可预测性）

---

## 源码导读

路径基于 [Claude Code 仓库](https://github.com/anthropics/claude-code) 根目录。行号为近似值，可能随版本变化。

| 概念 | 文件 | 关键位置 | 说明 |
|------|------|----------|------|
| 工具完整类型定义 | `src/Tool.ts` | 全文 | 30+ 字段，含 `interruptBehavior` |
| 工具注册入口 | `src/tools.ts` | 第 193 行 `getAllBaseTools()` | 所有内置工具的注册 |
| 流水线执行器 | `src/services/tools/StreamingToolExecutor.ts` | 第 40 行 | ToolStatus 状态机（4 种状态）|
| 并发分区 | `src/services/tools/toolOrchestration.ts` | 第 91 行 `partitionToolCalls` | 按 `isConcurrencySafe` 分组 |
| 工具执行管线 | `src/services/tools/toolExecution.ts` | 第 337 行 `runToolUse` | 校验→权限→钩子→执行→格式化 |
| 前后置钩子 | `src/services/tools/toolHooks.ts` | 全文 | PreToolUse / PostToolUse 执行 |
| 流水线注入点 | `src/query.ts` | 第 842 行附近 | `addTool()` 在流式接收时调用 |
| BashTool 安全 | `src/tools/BashTool/` | 整个目录（18 个文件）| 多层安全检查实现 |
