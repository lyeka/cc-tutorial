# tutorial/
> L2 | 父级: /Users/mingheng.lu/study/claude-code/CLAUDE.md

AI Agent 开发教程，以 Claude Code CLI 源码（~1900 文件，512K+ 行）为蓝本，讲解生产级 Agent 的设计与实现。使用语言无关的伪代码，面向有 LLM API 基础的读者。

## 成员清单

README.md: 目录索引与五大设计原则（Fail Closed / 渐进降级 / 产出式等待 / 成本驱动设计 / 隔离与共享的平衡），各章节导航
00-prologue.md: 序章，50 行最简 Agent 伪代码，识别五类生产必然问题（截断/并发冲突/超限/Cache 浪费/安全缺失）
01-loop.md: 第 1 章 Agent 循环状态机，三阶段演进，7 种 continue 路径，transition.reason 字段，依赖注入
02-tools.md: 第 2 章 工具协议，30+ 字段设计，Fail-Closed 默认值，流水线并行执行，BashTool 安全层级
03-context.md: 第 3 章 上下文管理，五层压缩策略（磁盘持久化→过期移除→工具压缩→对话折叠→完整摘要），Reactive Compact 兜底
04-prompt.md: 第 4 章 Prompt 架构，三层上下文，User Context 放置决策（成本驱动），模块化组装，CLAUDE.md 层级，记忆系统
05-streaming.md: 第 5 章 流式架构与容错，AsyncGenerator 统一原语，心跳重试，请求优先级，Tombstone 消息清理
06-security.md: 第 6 章 安全架构，三态权限（allow/deny/ask），7 层规则合并，LLM 分类器 + 推测性执行，防御纵深，拒绝追踪
07-multi-agent.md: 第 7 章 多 Agent 协调，Fork-and-Clone，CacheSafeParams（共享/隔离边界），协调模式四阶段，mailbox 通信
08-extensibility.md: 第 8 章 可扩展性，三层扩展（MCP/Skills/Plugins），35 行状态管理，双轨可观测性，RAG/规划/反思/评估前沿方向
09-epilogue.md: 尾声，渐进增强路线图（阶段 0-7），五原则回顾（含类比），常见问题排查表

[PROTOCOL]: 变更时更新此头部，然后检查 CLAUDE.md
