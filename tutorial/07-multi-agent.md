# 第 7 章：多 Agent 协调

复杂任务可以受益于并行化：多个 Agent 同时工作，各自处理不同的子任务，最后汇总结果。本章分析子 Agent 的隔离机制和多 Agent 之间的协调方式。

---

## 7.1 Fork-and-Clone 模式

子 Agent 创建时克隆父 Agent 的上下文快照：

```python
def fork_agent(parent_agent: Agent, task: str) -> Agent:
    child = Agent(
        # 继承父 Agent 的知识
        system_prompt=parent_agent.system_prompt,
        tools=parent_agent.tools,
        model=parent_agent.model,
        project_context=parent_agent.project_context,

        # 独立的执行环境
        abort_controller=AbortController(),         # 独立取消信号
        file_state_cache=FileStateCache(),          # 独立文件读写追踪
        set_app_state=lambda _: None,               # 禁止写回父状态

        # 独立的任务
        initial_message=task
    )
    return child
```

`fork_agent` 的核心设计：

1. **继承父 Agent 的知识**：system_prompt、tools、model 保持一致，确保 prompt cache 命中（第 7.2 节详述原因）
2. **独立的执行环境**：每个子 Agent 有自己的 abort_controller，取消子 Agent 不影响父 Agent 或其他子 Agent
3. **禁止写回父状态**：`set_app_state` 替换为 no-op（空操作），而不是直接传入父 Agent 的写回函数——这是显式设计，而非遗漏
4. **独立的任务入口**：子 Agent 从一个新的 `initial_message`（具体子任务描述）开始，而不是继承父 Agent 的对话历史

关键约束：**子 Agent 不能修改父 Agent 的状态**。`set_app_state` 被替换为空操作（no-op）。

类比 Unix 的 `fork()`：子进程继承父进程的内存快照，但之后的修改互不影响。父进程不会因为子进程的操作而改变状态。

> **实现备注**：子 Agent 的错误不会自动终止父 Agent。如果子任务失败，错误信息作为工具结果返回给 coordinator——coordinator（父 Agent 中的 LLM）看到错误后自主决定是重试、换策略，还是向上报告。这是"错误以结果形式返回"原则（第 2 章）在多 Agent 层面的延伸。每个子 Agent 有独立的 `abort_controller`；父 Agent 可以通过 `TaskStopTool` 主动取消某个子 Agent，不会波及其他子 Agent。

---

## 7.2 CacheSafeParams：经济性考量

子 Agent 共享三个参数：

```python
@dataclass
class CacheSafeParams:
    """与父 Agent 保持一致，确保 prompt cache 命中"""
    system_prompt: str
    tools: List[Tool]
    model: str
```

为什么这三个参数需要保持一致？

LLM API 的 prompt cache 基于前缀匹配。每次 API 调用的开头（system prompt + tools 的描述文字）如果与之前的调用一致，就可以命中缓存，不需要重新处理这部分内容。

```
父 Agent 调用:
  system: "你是助手... [工具说明 200KB]"  ← 命中缓存
  messages: [父 Agent 的对话]

子 Agent 1 调用:
  system: "你是助手... [工具说明 200KB]"  ← 命中缓存（相同前缀）
  messages: [子任务1 的对话]

子 Agent 2 调用:
  system: "你是助手... [工具说明 200KB]"  ← 命中缓存（相同前缀）
  messages: [子任务2 的对话]
```

如果子 Agent 的 system prompt 各不相同（比如每个子 Agent 有定制化的指令），缓存就无法命中：

```
每个子 Agent 都需要重新处理 200KB 的 system prompt
成本: O(N) × 200KB token 处理费用

vs.

所有子 Agent 共享相同 system prompt
成本: O(1) × 200KB（只有第一次需要处理，之后命中缓存）
```

当协调模式产生 5-10 个工人 Agent 时，这个差距在成本和延迟上都很可观。

`CacheSafeParams` 的核心设计：

1. **类型级强制**：把需要共享的三个参数提取为独立的数据类，调用者在传参时必须明确选择传入 CacheSafeParams 还是自定义参数——防止无意中修改这些参数
2. **经济驱动架构**：共享 system_prompt 不是为了方便，而是因为不共享意味着每个子 Agent 调用都需要重新处理 200KB+ 的内容，成本从 O(1) 退化为 O(N)
3. **一致性保证**：所有子 Agent 用相同的 model，避免 coordinator 期望 Opus 的推理能力但某个子任务降级到了 Haiku

---

## 7.3 共享与隔离的精确边界

这是多 Agent 设计的核心难点。错误地划分边界会导致两种不同的问题：

| 错误放入"共享" | 后果 |
|----------------|------|
| `abort_controller` | 取消一个子 Agent 会取消所有子 Agent |
| `file_state_cache` | 子 Agent 的文件操作干扰彼此，也干扰父 Agent |
| `set_app_state` | 子 Agent 可以修改父 Agent 的状态，破坏隔离 |

| 错误放入"隔离" | 后果 |
|----------------|------|
| `system_prompt` | 每个子 Agent 的 system prompt 不同，cache 失效 |
| `tools` | 每个子 Agent 的工具描述不同，cache 失效 |
| `model` | 子 Agent 可能用不同模型，输出不可预期 |

**正确的边界**:

```python
# 必须共享（cache 命中）
SHARED = {
    "system_prompt",
    "tools",
    "model"
}

# 必须隔离（安全与独立性）
ISOLATED = {
    "abort_controller",   # 独立取消
    "file_state_cache",   # 独立读写追踪
    "set_app_state",      # 禁止写回（no-op）
    "conversation_history"  # 独立对话历史
}
```

划这条线需要同时理解两件事：LLM API 的缓存机制（决定什么必须共享），以及多进程安全的基本原则（决定什么必须隔离）。这是两个不同领域的知识，需要同时应用。

---

## 7.4 协调模式（Coordinator Mode）

Coordinator 模式下，主 Agent 只有三个工具，成为纯调度器：

```python
COORDINATOR_TOOLS = [
    AgentTool,       # 启动子 Agent 执行任务
    SendMessageTool, # 向正在运行的子 Agent 发送消息
    TaskStopTool     # 停止一个子 Agent
]
```

主 Agent 不执行具体工作，只负责分解任务、分配给工人 Agent、收集结果。

**四阶段工作流**:

```
Phase 1: Research（并行）
    ├─ Worker A: 分析现有代码结构
    ├─ Worker B: 查找相关测试文件
    └─ Worker C: 检查依赖关系
    ↓
Phase 2: Synthesis（单 Agent）
    └─ Coordinator: 汇总研究结果，制定实现方案
    ↓
Phase 3: Implementation（并行）
    ├─ Worker D: 实现核心逻辑
    ├─ Worker E: 更新测试
    └─ Worker F: 更新文档
    ↓
Phase 4: Verification（独立 Agent）
    └─ Worker G: 验证实现是否正确
         ↑ 注意：G 不是 D/E/F，避免自我验证
```

**验证者与实现者分开**的原因：自我验证有确认偏误（实现者倾向于认为自己的代码是对的），独立的验证者更容易发现问题。

**四阶段框架的灵活性**：这不是硬编码的状态机，而是 coordinator（LLM）自主决定是否需要所有阶段。对于简单任务，LLM 可能直接进入 Phase 3 跳过研究；对于需要高置信度的任务，它可能在 Phase 4 之后再循环一次。四个阶段是参考模式，不是强制流程。

---

## 7.5 通信方式与后端

Agent 之间通过文件系统的 mailbox 传递消息：

```
~/.claude/agent_mailbox/
    {agent_id}/
        inbox/
            msg_001.json   ← 收到的消息
        outbox/
            msg_001.json   ← 发送的消息
```

**为什么用文件而非内存 IPC（进程间通信）？**

文件天然持久：进程崩溃后消息不丢失。Agent 重启后可以继续处理 inbox 里的消息。也方便事后审计——整个 Agent 之间的通信历史可以在文件系统中查看。

代价是延迟高于内存 IPC（磁盘 I/O vs 内存操作）。对于 Agent 协调场景（任务粒度在秒到分钟级），这个延迟可以接受。

**三种执行后端**:

```python
class AgentBackend(Enum):
    TMUX_SPLIT  = "tmux_split"    # tmux 分割终端（可视化，但需要 tmux）
    TMUX_WINDOW = "tmux_window"   # tmux 独立窗口
    IN_PROCESS  = "in_process"    # 同进程内（AsyncLocalStorage 隔离）

def select_backend() -> AgentBackend:
    if is_tmux_available():
        return AgentBackend.TMUX_SPLIT  # 优先用 tmux，可视化
    return AgentBackend.IN_PROCESS       # 降级到同进程
```

`select_backend` 的核心设计：

1. **优先 tmux**：可视化是多 Agent 调试的刚需——在分割的终端窗口中可以同时看到多个子 Agent 的输出
2. **降级到同进程**：没有 tmux 时（如 CI 环境、远程 SSH），自动切换为 in-process 后端
3. **接口一致**：两种后端对上层 coordinator 来说是透明的——coordinator 通过相同的 `AgentTool`/`SendMessageTool` 接口操作，不关心底层用了哪种后端

`in_process` 后端通过 **`AsyncLocalStorage`**（Node.js 的异步上下文隔离 API——类似每个异步调用链有自己的"线程本地变量空间"）隔离不同 Agent 的状态，即使它们在同一个进程内运行。

> **实现备注**：文件 mailbox（`~/.claude/agent_mailbox/`）是 tmux 后端的通信方式；in-process 后端用进程内的消息队列通信，不写磁盘。mailbox 的持久化优势（进程崩溃后消息不丢失）只对 tmux 后端有意义。完整 swarm 子系统在 `src/utils/swarm/` 目录。

---

## 最佳实践与反模式

**最佳实践**:
- 明确区分共享参数（cache 相关）和隔离参数（安全相关），用类型系统强制
- 子 Agent 的 `set_app_state` 替换为 no-op，而不是不传（防止意外写回）
- 验证 Agent 与实现 Agent 分开，避免确认偏误

**反模式**:
- 为每个子 Agent 定制 system prompt（破坏 cache 命中，成本 O(N)）
- 让实现者自我验证（确认偏误，测试覆盖率虚高）
- 用内存全局变量在 Agent 间传递状态（绕过隔离机制，产生隐式耦合）

---

## 源码导读

路径基于 [Claude Code 仓库](https://github.com/anthropics/claude-code) 根目录。行号为近似值，可能随版本变化。

| 概念 | 文件 | 关键位置 | 说明 |
|------|------|----------|------|
| Agent 启动 | `src/tools/AgentTool/runAgent.ts` | 第 248 行附近 | `runAgent` 生成器，子 Agent 主循环 |
| Fork 子 Agent | `src/tools/AgentTool/forkSubagent.ts` | 全文 | fork-and-clone 实现 |
| 协调模式 | `src/coordinator/coordinatorMode.ts` | 全文 | coordinator 工具集 + 四阶段工作流 |
| CacheSafeParams | `src/utils/forkedAgent.ts` | 全文 | 共享参数定义 + 隔离参数创建 |
| 多后端生成 | `src/tools/shared/spawnMultiAgent.ts` | 全文 | tmux/in-process 后端选择 |
| Swarm 子系统 | `src/utils/swarm/` | 整个目录 | mailbox + 消息路由 + 后端通信 |
