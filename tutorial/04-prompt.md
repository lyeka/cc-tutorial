# 第 4 章：Prompt 架构 —— 组装与缓存

当系统提示超过 200KB、工具集动态变化、用户配置各不相同时，Prompt 的组装和缓存就成了工程问题，而不仅仅是文本拼接。

---

## 4.1 三层上下文

一次完整的 LLM 调用包含三类信息，来源不同，更新频率不同：

| 层级 | 内容示例 | 来源 | 更新频率 |
|------|---------|------|---------|
| System Prompt | 模型行为指令、工具使用说明 | 代码定义 | 发版时更新 |
| User Context | CLAUDE.md 内容、用户记忆 | 用户文件系统 | 每个用户/项目不同 |
| System Context | git 状态、当前日期、工作目录 | 运行时收集 | 每次调用可能不同 |

这三层信息最终都会出现在 LLM 收到的消息里，但放在哪里——system prompt、messages 数组的第一条、还是每次的 user 消息——影响很大。

---

## 4.2 一个关键的放置决策

User Context（CLAUDE.md 内容）放在 `messages` 而不是 `system` 里：

```python
def build_api_request(user_message, tool_pool, user_context):
    return {
        # system: 对所有用户相同的内容
        "system": [
            {"type": "text", "text": build_system_prompt(tool_pool)},
        ],

        # messages: 用户特有的内容放这里
        "messages": [
            # User Context 注入为对话的第一条消息
            {
                "role": "user",
                "content": [
                    {"type": "text", "text": format_user_context(user_context)}
                ]
            },
            # 真正的用户消息
            {
                "role": "user",
                "content": user_message
            }
        ]
    }
```

这个 API 请求结构的核心设计：

1. **system 和 messages 严格分离**：system 只放所有用户共享的内容（工具说明、行为指令）；用户特有的内容放进 messages
2. **User Context 作为"假的"第一条 user 消息**：CLAUDE.md 内容以 `role: "user"` 注入到 messages 数组最前面。LLM 看到的第一条"用户消息"实际上是系统注入的上下文，不是用户真实输入——这是 cache 效率优先于消息语义纯净性的有意取舍
3. **Prompt Cache（提示词缓存）的前提是前缀稳定**：`system` 部分如果在所有用户的请求中保持不变，LLM API 可以复用之前对这部分内容的计算结果，节省大量处理费用

为什么不把 CLAUDE.md 内容放进 system prompt 方便些？

**原因是 Prompt Cache 的工作方式。**

LLM API 的 prompt cache 基于前缀匹配：如果本次请求的开头部分与之前某次请求完全一致，缓存命中，不需要重新处理这部分内容。

```
用户 A 的请求:  [system_prompt_200KB] [user_A_claudemd] [conversation...]
用户 B 的请求:  [system_prompt_200KB] [user_B_claudemd] [conversation...]

如果 system_prompt 相同:
    cache key: system_prompt_200KB
    用户 A 命中缓存 ✓
    用户 B 命中缓存 ✓  （只要 system_prompt 没变）
    节省：每次调用 200KB 的处理费用

如果把 user_claudemd 混入 system_prompt:
    用户 A 的 system: system_prompt_200KB + user_A_claudemd
    用户 B 的 system: system_prompt_200KB + user_B_claudemd
    → 两者不同，cache miss
    → 每次调用都要重新处理 200KB+
```

这是一个典型的**成本驱动设计**决策：把什么放在哪里，不是由"哪里更方便"决定，而是由"哪种方式的 token 成本更低"决定。

---

## 4.3 模块化组装

系统提示不是一个人维护的单一字符串，而是由多个组件贡献的拼装结果。

**工具自主贡献说明**

每个工具通过 `prompt()` 方法提供自己的使用说明：

```python
class BashTool:
    def prompt(self) -> str:
        return """
        ## bash 工具使用规范
        - 使用 timeout 参数防止命令卡住
        - 避免交互式命令（read, vim 等）
        - 长输出用 head/tail 截断
        """

class ReadTool:
    def prompt(self) -> str:
        return """
        ## read 工具使用规范
        - 对大文件指定 offset 和 limit
        - 优先用 grep 代替读取整个文件
        """
```

系统提示组装时遍历所有工具，收集各自的说明：

```python
def build_system_prompt(tool_pool):
    parts = [CORE_SYSTEM_INSTRUCTIONS]

    for tool in tool_pool.tools:
        if tool_prompt := tool.prompt():
            parts.append(tool_prompt)

    return "\n\n".join(parts)
```

这样每个工具对 LLM 的使用说明都由工具自己维护，不需要在一个中心文件里更新。新增工具时，系统提示自动包含它的说明。

**可缓存段与不可缓存段分离**

有些内容必须每次调用都包含（当前日期、git 状态），有些内容可以稳定缓存（工具说明）。代码中明确区分：

```python
class SystemPromptBuilder:
    def cacheable_sections(self):
        """这部分内容稳定，可以被 prompt cache 命中"""
        return [
            self.core_instructions(),
            self.tool_descriptions(),
            self.project_guidelines()
        ]

    def uncacheable_sections(self):
        """这部分每次调用都不同，不参与缓存
           命名中的 DANGEROUS_ 前缀是给开发者的警示：
           修改这里会破坏整个 system prompt 的缓存
        """
        return [
            f"当前日期: {get_current_date()}",
            f"工作目录: {get_cwd()}",
        ]
```

命名中的 `DANGEROUS_uncachedSystemPromptSection` 不是真的"危险"——它是一个提醒，告诉开发者：随意把内容放进这个段会破坏 cache 命中，要有意识地选择放在哪里。

> **实现备注**：`DANGEROUS_uncachedSystemPromptSection` 不只是命名约定，而是一个实际函数（见 `src/constants/systemPromptSections.ts` 第 32 行附近）。它要求调用者在第三个参数中填写理由字符串（`_reason: string`），形成代码审查级别的强制——在 PR 中使用这个函数，审查者会自然地关注你的理由是否充分。

**工具排序的稳定性**

```python
def assemble_tool_pool(builtin_tools, mcp_tools):
    # 内置工具在前，MCP 动态工具在后
    return builtin_tools + mcp_tools
```

为什么顺序重要？Cache key 基于前缀匹配。如果内置工具排在前面且固定不变，前缀就稳定，cache 更容易命中。MCP 工具是动态加载的，可能在不同调用之间变化，放在后面只影响后缀，不破坏前缀的稳定性。

---

## 4.4 CLAUDE.md 层级配置

类似 `.gitignore` 的层级覆盖，CLAUDE.md 在不同作用域生效：

```
~/.claude/CLAUDE.md          ← 全局：对所有项目生效
    ↓ 继承，可覆盖
{project}/.claude/CLAUDE.md  ← 项目级：对当前项目生效
    ↓ 继承，可覆盖
{project}/src/.claude.md     ← 目录级：只对当前目录生效
```

加载逻辑：

```python
def load_claude_md_hierarchy(cwd: str) -> str:
    configs = []

    # 从根到当前目录，收集所有 CLAUDE.md
    for directory in ancestors(cwd) + [cwd]:
        if claude_md := read_file(f"{directory}/.claude/CLAUDE.md"):
            configs.append(claude_md)

    # 也加载全局配置
    if global_config := read_file("~/.claude/CLAUDE.md"):
        configs.insert(0, global_config)

    return "\n\n---\n\n".join(configs)
```

这段加载逻辑的核心：

1. **从"外到里"收集**：全局配置 → 项目根 → 当前子目录，优先级从低到高，后加载的可覆盖先加载的
2. **用分隔符拼接**：所有 CLAUDE.md 内容用 `---` 分隔后合并，LLM 收到的是一段连续文本
3. **类比 `.gitignore` 继承**：子目录的规则可以覆盖父目录，全局规则作为默认值存在

这使得用户可以在全局配置通用偏好（代码风格、工具使用习惯），在项目配置里覆盖项目特有规则，在子目录里为特定模块添加专门说明。

---

## 4.5 记忆系统

持久化记忆存储在 `~/.claude/memory/` 目录，与 CLAUDE.md 分离：

| 类型 | 用途 | 示例 |
|------|------|------|
| `user` | 用户个人信息和偏好 | "用户是 Go 专家，第一次接触前端" |
| `feedback` | 用户的纠正和偏好 | "不要在每次回复结束时总结刚做了什么" |
| `project` | 项目背景和进行中的工作 | "正在进行的 auth 重构是合规驱动的" |
| `reference` | 外部系统的位置 | "pipeline bug 追踪在 Linear INGEST 项目" |

记忆文件格式：

```markdown
---
name: user_background
description: 用户技术背景，用于调整解释层次
type: user
---

用户是有 10 年经验的后端工程师，熟悉 Go 和 PostgreSQL，
对前端框架不熟悉。解释前端概念时可以类比后端概念。
```

入口文件 `MEMORY.md` 是索引，不包含实际内容，只有指向各记忆文件的链接。限制在 200 行 / 25KB，确保索引本身不超出合理大小。

**记忆的生命周期**：创建、更新、删除记忆文件都由 LLM 通过工具调用触发——不是自动的，也不是用户手动操作的。Agent 在对话过程中判断"这个信息值得记住"时，会主动调用写入工具把信息存入 `~/.claude/memory/` 下的 markdown 文件，并更新 MEMORY.md 索引。

> **实现备注**：`MAX_ENTRYPOINT_LINES = 200` 和 `MAX_ENTRYPOINT_BYTES = 25_000` 是代码中的硬性常量（见 `src/memdir/memdir.ts` 第 34-38 行附近），不只是文档约定。加载时如果 MEMORY.md 超出限制，内容会被截断并附加警告信息。

---

## 最佳实践与反模式

**最佳实践**:
- 把用户特有内容放在 messages 而非 system，保持 system 的稳定性
- 工具说明由工具自己维护（`prompt()` 方法），而非中心化字符串
- 明确区分可缓存和不可缓存的内容，用命名约定防止意外破坏

**反模式**:
- 把动态内容（当前时间、用户 ID）放进 system prompt（破坏所有缓存）
- system prompt 在不同用户之间有差异（跨用户缓存失效）
- 把工具的使用说明硬编码在一个中心文件里（工具更新时容易漏改）

---

## 源码导读

路径基于 [Claude Code 仓库](https://github.com/anthropics/claude-code) 根目录。行号为近似值，可能随版本变化。

| 概念 | 文件 | 关键位置 | 说明 |
|------|------|----------|------|
| 系统提示生成 | `src/constants/prompts.ts` | 全文 | 组装逻辑，含各工具 prompt() 收集 |
| DANGEROUS_ 函数 | `src/constants/systemPromptSections.ts` | 第 32 行附近 | 不可缓存段注册（含理由参数）|
| 运行时上下文 | `src/context.ts` | 全文 | git 状态、日期等运行时信息收集 |
| 记忆系统 | `src/memdir/memdir.ts` | 第 34-38 行 | 限制常量和截断逻辑 |
| CLAUDE.md 加载 | `src/utils/claudemd.ts` | 全文 | 层级配置合并 |
