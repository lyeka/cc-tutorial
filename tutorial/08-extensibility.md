# 第 8 章：可扩展性与前沿话题

前几章覆盖了一个生产级代码 Agent 的核心组件。本章分析扩展机制，并讨论本项目未覆盖但在其他类型 Agent 中重要的方向。

---

## 8.1 三层扩展机制

| 层级 | 机制 | 需要修改代码？ | 适用场景 |
|------|------|---------------|---------|
| MCP | 通过协议接入外部服务 | 否 | 接入数据库、第三方 API |
| Skills | Prompt + 工具组合包 | 否 | 定义可复用的工作流 |
| Plugins | 代码级钩子注册 | 是 | 修改 Agent 核心行为 |

### MCP（Model Context Protocol）

MCP 是一个协议，而非 SDK。外部服务实现这个协议后，Agent 可以通过标准接口调用它，不需要针对每个服务写适配代码。

```python
class MCPTool(Tool):
    """包装外部 MCP 工具"""

    async def call(self, input):
        # 通过 stdio/SSE/HTTP 与外部进程通信
        raw_result = await self.mcp_client.call_tool(
            server=self.server_name,
            tool=self.tool_name,
            arguments=input
        )

        # 包装权限检查（外部工具也需要检查）
        if not self.permission_check(raw_result):
            return ToolResult.denied()

        # 添加进度报告（外部工具可能耗时）
        yield ProgressEvent("MCP tool executing...")
        return format_mcp_result(raw_result)
```

`MCPTool` 的核心设计：

1. **包装成内置工具的形态**：对 `StreamingToolExecutor` 来说，MCP 工具和内置工具的接口完全相同——都返回 `ToolResult`，都经过权限检查。第 5 章提到的"MCP 返回结果被包装为相同 Message 格式"就是这里实现的
2. **权限检查不豁免**：外部工具同样需要经过 6.1 节的三态权限检查，不因为来自外部就跳过安全流程
3. **进度事件透传**：通过 `yield ProgressEvent` 把外部工具的执行状态传到 UI，避免用户看到"工具静默执行"

**协议而非 SDK 的价值**：Python、Go、Ruby 写的工具都可以接入，不限于 JavaScript/TypeScript 生态。协议是接口契约，语言无关。

**工具排序稳定性**：

```python
def assemble_tool_pool(builtin_tools, mcp_tools):
    # 内置工具在前（稳定），MCP 工具在后（动态）
    return builtin_tools + sorted(mcp_tools, key=lambda t: t.name)
```

内置工具固定不变，保证 LLM API 请求的前缀稳定，cache 命中率高。MCP 工具动态加载，放在后面只影响后缀，不破坏前缀缓存。

### Skills

Skills 是 Prompt 模板 + 预定义工具使用模式的组合，打包为可重用的工作流：

```yaml
# skill: code-review
name: code-review
description: 对代码变更进行系统性审查
prompt: |
  请对以下代码变更进行审查，重点关注：
  1. 安全漏洞（特别是注入攻击、权限绕过）
  2. 性能问题（N+1 查询、不必要的循环）
  3. 代码风格（与现有代码库的一致性）
  请先用 Read 工具理解上下文，再给出具体建议。
```

Skills 不需要修改代码，任何用户都可以定义并使用。它解决的问题是：有些任务的工作流是固定的，每次都要在 Prompt 里重复描述很麻烦——Skills 把这些可重用的描述打包起来。

**Skills 的运行时流程**：

1. **发现**：启动时扫描 `.claude/commands/` 目录（以及 `~/.claude/commands/` 全局目录），找到所有 `.md` 文件
2. **加载**：解析每个文件的 frontmatter（`name`, `description`）和 prompt 模板内容
3. **注册**：Skills 以斜杠命令（`/skill-name`）的形式出现在可用命令列表中
4. **调用**：用户触发后，模板内容注入到当前对话的 user message 中，LLM 按模板指令执行

> **实现备注**：Skills 加载逻辑见 `src/skills/loadSkillsDir.ts`；`{{SELECTION}}` 等模板变量在注入时被替换为实际内容（如编辑器中的选中文本）。

**Plugins** 是比 MCP 和 Skills 更底层的扩展方式——它是代码级钩子，可以替换权限检查函数、修改工具执行行为、注入自定义中间件。适合需要深度定制 Agent 核心行为的场景（如企业合规插件、审计日志系统）。代价是需要修改代码，且修改权限检查等核心路径有安全风险，是最强大也最需要谨慎使用的扩展方式。

---

## 8.2 状态管理

整个应用的状态管理基于一个约 35 行的 store 实现：

```python
def create_store(initial_state: T) -> Store[T]:
    state = initial_state
    listeners = []

    def get_state() -> T:
        return state

    def set_state(updater: Callable[[T], T]):
        nonlocal state
        new_state = updater(deepcopy(state))  # 不可变更新

        if state is not new_state:  # Object.is 检测
            state = new_state
            for listener in listeners:
                listener(state)

    def subscribe(listener: Callable[[T], None]) -> Callable:
        listeners.append(listener)
        return lambda: listeners.remove(listener)  # 返回 unsubscribe 函数

    return Store(get_state=get_state, set_state=set_state, subscribe=subscribe)
```

`create_store` 的核心设计：

1. **不可变更新**：`set_state` 通过 `deepcopy` 创建新状态对象，修改副本而不是原始状态——防止状态被意外原地修改
2. **引用比较而非深度比较**：`Object.is` 只检查引用是否变化，比深度遍历整个状态树快得多；代价是调用者必须返回新对象（不能 `state.field = value`），这由 `DeepImmutable<T>` 类型在编译时强制
3. **订阅者模式**：`subscribe` 返回一个 unsubscribe 函数，调用者能精确控制订阅的生命周期，不需要手动管理全局订阅列表

**不使用状态管理库的前提**：类型系统足够强——`DeepImmutable<T>` 在编译时阻止状态突变，不需要运行时的 immutability 检查库。编译器替代了 Immer 或 Immutable.js。

> **与多 Agent 的连接**：这个 store 被 CLI 的 UI 层使用。第 7 章中子 Agent 的 `set_app_state` 被替换为 no-op，就是断开与此 store 的写入连接——子 Agent 可以读状态（继承 `get_state`），但不能写状态（`set_app_state` 变成空函数），保证隔离。

---

## 8.3 可观测性

**双轨追踪**：

| 工具 | 用途 | 面向 |
|------|------|------|
| OpenTelemetry | 运营级监控（延迟、错误率、成本） | 运营团队 |
| Perfetto | 开发级性能分析（函数调用时间线） | 开发者 |

OpenTelemetry span 层级：

```
interaction
  └─ llm_request (duration, tokens_used, model)
       ├─ tool: bash (duration, exit_code)
       ├─ tool: read (duration, bytes_read)
       └─ hook: post_tool (duration)
```

Perfetto 输出 Chrome Trace Event 格式，可在 `ui.perfetto.dev` 直接查看时间线。

**一个有意思的细节——WeakRef 孤儿 span 清理**：

```python
class SpanTracker:
    # 用 WeakRef 追踪 span 对象
    # 如果 span 的创建者被垃圾回收，WeakRef 会返回 None
    active_spans: Dict[str, weakref.ref] = {}

    def cleanup_orphans(self):
        """定时运行，清理孤儿 span"""
        now = datetime.now()
        to_remove = []

        for span_id, ref in self.active_spans.items():
            if ref() is None:  # 创建者已被 GC
                to_remove.append(span_id)
            elif (now - self.created_at[span_id]).seconds > 1800:  # 超过 30 分钟
                to_remove.append(span_id)

        for span_id in to_remove:
            self.active_spans.pop(span_id)
```

如果使用强引用，长时间运行的 span 会阻止 GC，造成内存泄漏。WeakRef 允许 GC 正常回收，同时定时器兜底清理真正的孤儿（span 被创建但永远没有 finish 的情况）。

**隐私保护**：用户提示内容默认标记为 `<REDACTED>`，除非显式开启 telemetry 选项。这不只是合规要求，也是建立用户信任的基础。

---

## 8.4 本项目未覆盖的重要方向

以下能力在其他类型的 Agent 中很常见，但本项目（代码 Agent）没有实现或只有简单实现：

### RAG（检索增强生成）

本项目的"检索"是 grep 和文件读取，适合代码这种结构化、可直接索引的场景。

通用 Agent（知识助手、客服等）通常需要：

```
用户问题
    ↓
向量化（Embedding 模型）
    ↓
向量数据库检索（Top-K 相关文档）
    ↓
重排序（Reranker 模型，更精确的相关性打分）
    ↓
注入上下文
    ↓
LLM 回答
```

核心工程问题：chunk 策略（文档切分粒度）、混合检索（向量 + 关键词）、上下文窗口利用率。这是一个独立的工程领域，本教程不展开。入门方向：LlamaIndex 和 LangChain 都有完整的 RAG 教程，从向量数据库选型到 reranker 集成。

### 自主规划

本项目有 plan mode，但是用户触发的——"请帮我计划如何完成 X"，然后用户确认后执行。

自主规划是 Agent 自己：
1. 将高层目标分解为可执行步骤
2. 估计步骤之间的依赖关系
3. 执行，追踪进度，发现偏差时修正计划

常见模式：
- **Plan-and-Execute**: 先生成完整计划，再执行。计划可以跨步骤优化，但计划生成时信息不完整。
- **Tree of Thought**: 探索多条执行路径，选择最优的继续。适合有搜索空间的问题，但成本高。
- **ReAct**: 每步都重新推理（Reasoning + Acting）。适合信息不完整的场景，但步骤多时成本累积。

主要挑战：**计划僵化**——现实中信息比计划时更多，实际情况可能与假设不符，但 Agent 可能坚持执行原计划而不是适应变化。入门方向：Anthropic 的 "Building effective agents" 文章对这几种规划模式有精简对比。

### 反思与自我修正

本项目有一个 verification agent 用于代码验证（第 7 章），但没有泛化的反思机制。

Reflexion 模式：

```
执行任务
    ↓
评估结果（是否达到目标？）
    ↓
生成反思（哪里做错了？为什么？）
    ↓
更新执行策略
    ↓
重新执行
```

对于需要高准确率的任务（法律文件、医疗建议），反思可以显著提高质量。

权衡：反思本身消耗 token，可能比不反思多 2-3 倍的成本。如果任务的准确率要求不高，过度反思是浪费。需要根据任务类型决定是否以及反思几轮。入门方向：论文 "Reflexion: Language Agents with Verbal Reinforcement Learning"（Shinn et al., 2023）是这一模式的原始提案。

### Agent 评估

本项目没有正式的评估框架（测试用的是传统单元/集成测试）。

Agent 评估的难点：
- **非确定性**: 相同输入，不同运行可能产生不同输出（LLM 有温度参数）
- **多维度**: 任务完成率、工具使用效率、安全违规率、成本、速度
- **归因困难**: 多步骤链路中，哪一步导致了最终结果不好？

目前没有成熟的通用解决方案。常见做法是：固定一组基准任务（benchmark），记录完成率和成本的历史趋势，用人工审核处理边界情况。入门方向：Anthropic 的 evals 指南和 HELM（Stanford）提供了 Agent 评估的框架思路；BrainBench 和 SWE-bench 是代码 Agent 领域的常见基准测试集。

---

## 源码导读

路径基于 [Claude Code 仓库](https://github.com/anthropics/claude-code) 根目录。行号为近似值，可能随版本变化。

| 概念 | 文件 | 关键位置 | 说明 |
|------|------|----------|------|
| MCP 客户端 | `src/services/mcp/client.ts` | 全文 | 协议通信（stdio/SSE/HTTP） |
| Skills 加载 | `src/skills/loadSkillsDir.ts` | 全文 | 发现、解析 frontmatter、注册斜杠命令 |
| Plugins 入口 | `src/plugins/` | 整个目录 | 代码级钩子注册 |
| 状态 Store | `src/state/store.ts` | 全文（约 35 行）| 最小状态管理实现 |
| AppState 结构 | `src/state/AppState.tsx` | 全文 | 应用状态类型定义 |
| Telemetry 追踪 | `src/utils/telemetry/sessionTracing.ts` | 全文 | OpenTelemetry span 层级 |
