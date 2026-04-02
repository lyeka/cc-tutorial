# 第 6 章：安全架构

Agent 能执行代码、读写文件、发送网络请求——这些能力使它有用，也使它有危险。本章分析如何确保这些操作在用户的预期范围内。

---

## 6.1 三态权限决策

权限检查的结果不是简单的二值，而是三态：

```python
class PermissionResult(Enum):
    ALLOW = "allow"   # 自动执行，无需用户介入
    DENY  = "deny"    # 拒绝，不提示用户
    ASK   = "ask"     # 暂停执行，交给用户决定
```

**为什么需要第三种状态 `ASK`？**

有些操作既不是明确安全（可以 ALLOW），也不是明确危险（应该 DENY）。比如：
- 安装一个 npm 包（可能是依赖，可能是恶意软件）
- 删除一个文件（可能是清理临时文件，可能误删了重要数据）
- 向外部 API 发送请求（可能是合理的查询，可能是数据泄露）

对这类操作，系统无法自主判断——它需要人类根据具体情况决定。`ASK` 状态暂停执行，等待用户输入，然后按用户的决定继续或中止。

三态结构还支持"规则说拒绝，但用户可以手动覆盖"的场景（先 DENY，用户主动选择继续变为 ALLOW）。

---

## 6.2 权限规则的 7 个来源

权限规则来自 7 个层级，优先级从高到低：

```
[最高优先级]
1. 平台默认值         — 代码内置，所有用户共享
2. 企业 MDM 配置      — 企业 IT 部门推送，用户无法覆盖
3. 远程推送策略       — 服务端下发，用于紧急限制
4. 全局用户配置       — ~/.claude/settings.json
5. 项目配置           — {project}/.claude/settings.json
6. CLI 参数           — --allow-tool, --deny-tool
7. 会话临时设置       — 用户在当前会话中手动批准/拒绝
[最低优先级]
```

合并逻辑：高优先级来源的规则不能被低优先级覆盖：

```python
def merge_rules(rule_sources: List[RuleSource]) -> MergedRules:
    merged = {}

    for source in sorted(rule_sources, key=lambda s: s.priority):
        for rule in source.rules:
            existing = merged.get(rule.key)

            if existing and existing.source.priority > source.priority:
                # 已有更高优先级的规则，跳过
                continue

            merged[rule.key] = RuleWithSource(rule=rule, source=source)

    return MergedRules(rules=merged.values())
```

`merge_rules` 的核心设计：

1. **按优先级遍历**：从最低优先级到最高优先级，确保高优先级规则在最后写入不会被覆盖
2. **已有更高优先级的规则则跳过**：企业 MDM 配置的规则一旦写入，用户配置文件里的同一条规则无法覆盖它
3. **每条规则附带来源**：调试时能直接看到"这条规则来自哪里"——而不是一个黑盒的权限决策
4. **同优先级冲突时 deny 优先**：如果同一优先级的两条规则对同一操作一个 ALLOW、一个 DENY，以 DENY 为准——这是 Fail Closed 原则在规则合并层面的体现

> **实现备注**：MDM（Mobile Device Management）是企业设备管理系统，IT 部门用于统一推送设备策略；远程推送策略是服务端下发的规则，用于在发现安全漏洞时立即禁用某个工具，无需客户端升级。两者都是用户无法在本地覆盖的高优先级来源。规则合并逻辑的实现见 `src/utils/permissions/permissions.ts` 第 1158 行附近 `hasPermissionsToUseToolInner()`。

**每条规则带来源标记**，方便调试时追溯"为什么这个操作被拒绝了"：

```
操作: write_file("/etc/hosts")
→ 权限检查结果: DENY
→ 规则来源: 企业 MDM 配置（优先级 2）
→ 规则内容: deny write_file for paths starting with /etc/
```

**Zod 逐条校验**：配置文件中的规则用 Zod 逐条解析，格式错误的规则被跳过而不是导致整个文件失效。这避免了"一行配置格式错误，所有安全规则失效"的灾难场景。

---

## 6.3 LLM 分类器与推测性执行

Auto-mode（用户允许 Agent 自动决策）下，使用独立的 LLM 调用判断操作是否安全：

```python
async def classify_operation(operation: Operation) -> ClassificationResult:
    response = await llm.call(
        system="你是安全分析专家。判断以下操作是否安全。",
        messages=[{"role": "user", "content": format_operation(operation)}]
    )
    return parse_classification(response)
```

**推测性执行（Speculative Execution）**:

分类器调用需要时间。在分类器返回结果之前，如果等待，用户看到的是"暂停"。项目的做法是同时启动两件事：

```python
async def check_and_execute(operation):
    # 同时启动：分类器调用 + 用户权限对话框
    classifier_task = asyncio.create_task(classify_operation(operation))
    dialog_task = asyncio.create_task(show_permission_dialog(operation))

    # 等待其中一个先完成
    done, pending = await asyncio.wait(
        [classifier_task, dialog_task],
        return_when=asyncio.FIRST_COMPLETED
    )

    if classifier_task in done:
        result = classifier_task.result()
        if result.is_safe:
            # 分类器说安全：关闭对话框，立即执行
            dialog_task.cancel()
            return execute(operation)
        else:
            # 分类器说不安全：对话框保持，等用户决定
            return await dialog_task

    else:
        # 用户先做了决定：取消分类器，按用户意愿执行
        classifier_task.cancel()
        return execute_if_approved(dialog_task.result())
```

`check_and_execute` 的核心设计：

1. **并行启动，不是串行**：分类器调用和权限对话框同时发起，两者竞争而不是一个等另一个
2. **分类器先返回且安全**：对话框自动取消，操作立即执行——用户几乎感受不到延迟
3. **分类器先返回且不安全**：对话框保持显示，等用户最终决定——人类在环（human-in-the-loop）
4. **用户先做决定**：分类器调用取消，直接按用户意愿执行——尊重用户的最终控制权

> **实现备注**：在 CLI 环境中，用户实际看到的交互是：权限对话框弹出的同时，后台分类器已经在判断。如果分类器判定安全，对话框会自动消失（无需用户点击）；如果判定不安全，对话框保留等待用户介入。这个协调逻辑在 `src/hooks/useCanUseTool.tsx` 第 28 行附近。

**效果**：大多数安全操作（分类器快速返回"安全"）零等待执行。高风险操作（分类器返回"不安全"）保留用户介入能力。两种路径同时工作，不是串行的。

---

## 6.4 BashTool 的防御纵深

第 2 章简要提到 BashTool 有 18 个文件。这里展开分析其安全检查为什么需要这么多层，以及为什么每一层单独都不够。

```
输入命令 → 词法层 → 语法层 → 语义层 → 路径层 → 运行时层 → AI 层 → 执行
```

**词法层（正则）**:
```python
DANGEROUS_PATTERNS = [
    r'\$\(',         # 命令替换 $(cmd)
    r'\$\{.*?\}',    # 变量扩展 ${var}
    r'<\(',          # 进程替换 <(cmd)
    r'>\(',          # 进程替换 >(cmd)
    # ...
]
```
局限：`$( $(dangerous_command) )` 嵌套时，外层正则可能匹配但内层漏判。

**语法层（AST）**:
Tree-sitter 解析 shell 脚本的抽象语法树，理解命令的结构而非字符串：
```
rm -rf /tmp/safe   → AST: Command(rm, [Flag(-rf), Path(/tmp/safe)])
rm -rf $(eval ...) → AST: Command(rm, [Flag(-rf), CommandSubstitution(...)])
```
局限：Tree-sitter 的 shell 语法覆盖不完整，特别是 Zsh 特有语法。

**语义层（黑名单）**:
Zsh 加载模块的命令可以绕过标准安全机制：
```python
ZSH_DANGEROUS = ["zmodload", "ztcp", "zsocket", "zsh/net/tcp"]
```
局限：只覆盖已知危险命令，新版本添加的命令不在列表里。

**路径层（白名单）**:
只允许访问用户工作目录和明确授权的路径，拒绝 `/etc/`, `/usr/`, `/System/` 等系统目录。

局限：符号链接可能把"安全路径"指向危险位置。

**运行时层（OS 沙箱）**:
在 macOS 上使用 `sandbox-exec`，在 Linux 上使用 `seccomp` 限制系统调用，在只读模式下阻止文件写入。

局限：容器内运行时 OS 沙箱效果有限；沙箱逃逸漏洞是独立的安全研究领域。

**AI 层（LLM 分类器）**:
```python
"判断以下命令是否安全执行：{command}\n上下文：{context}"
```
理解语义，能识别"rm -rf ~" 和"rm -rf /tmp/test" 的语义差异。

局限：可能被精心构造的 prompt 误导（prompt injection 攻击）。

**为什么要六层？**

不是因为任何一层不够好，而是因为没有任何一层是完美的。攻击者需要同时绕过所有层。每一层独立失效的概率是 p（即使 p 很高，比如 0.1），六层同时失效的概率约 p^6（0.000001）——数量级的差距。

**对 p^6 的批判性审视（高级读者）**：

这个概率计算有一个前提假设：六层失效相互独立。实际上这个假设并不完全成立：

- **词法层和 AI 层并不独立**：一个精心构造的 prompt injection（例如通过工具输出注入恶意指令）可能同时欺骗正则检测（故意绕过特征字符串）和 LLM 分类器（通过语义伪装）
- **真正独立的只有 OS 沙箱层**：`sandbox-exec` 和 `seccomp` 在操作系统内核层面限制系统调用，与输入内容无关，不会被 prompt 操控
- **多层防御的核心价值不是精确概率**，而是增加攻击成本——攻击者需要同时研究并绕过多个不同机制，这在实际攻击中是显著的障碍，即使层间有相关性也成立

---

## 6.5 拒绝追踪

如果 Agent 被拒绝后反复尝试相同操作，记录连续拒绝次数：

```python
class RejectionTracker:
    consecutive_rejections: Dict[str, int] = {}
    threshold: int = 3

    def record_rejection(self, operation_key: str):
        self.consecutive_rejections[operation_key] = \
            self.consecutive_rejections.get(operation_key, 0) + 1

    def requires_hard_stop(self, operation_key: str) -> bool:
        return self.consecutive_rejections.get(operation_key, 0) >= self.threshold
```

`RejectionTracker` 的核心设计：

1. **按操作类型分别计数**：不是全局计数，而是对每种操作独立追踪——被拒绝 3 次写 `/etc/hosts` 不影响对写其他文件的判断
2. **连续拒绝触发强制确认**：超过阈值后，强制暂停并要求用户介入，切断 Agent 的无效循环
3. **成功重置计数**：操作一旦成功执行，对应的连续拒绝计数归零——避免历史拒绝影响后续合法操作
4. **防止 prompt injection 放大**：攻击者通过工具输出注入"继续尝试"的指令，拒绝追踪会在第 3 次时强制中断，限制注入的危害范围

超过阈值后强制用户确认，防止 Agent 陷入无效循环（LLM 一直尝试被禁止的操作，消耗 token 但没有进展）。

这也是一个反 "prompt injection" 的机制：如果攻击者通过操控工具输出让 Agent 反复尝试危险命令，拒绝追踪会切断循环。

---

## 源码导读

路径基于 [Claude Code 仓库](https://github.com/anthropics/claude-code) 根目录。行号为近似值，可能随版本变化。

| 概念 | 文件 | 关键位置 | 说明 |
|------|------|----------|------|
| 权限决策入口 | `src/utils/permissions/permissions.ts` | 第 1158 行附近 | `hasPermissionsToUseToolInner()` 三态决策 |
| 推测性执行协调 | `src/hooks/useCanUseTool.tsx` | 第 28 行附近 | 分类器与对话框的并行协调逻辑 |
| 推测性分类 | `src/tools/BashTool/bashPermissions.ts` | `peek/consume` 函数 | 推测性分类的实现 |
| LLM 分类器 | `src/utils/permissions/yoloClassifier.ts` | 全文 | auto-mode 的 LLM 安全判断 |
| 拒绝追踪 | `src/utils/permissions/denialTracking.ts` | 全文 | 连续拒绝计数与强制中断 |
| BashTool 安全 | `src/tools/BashTool/` | 整个目录（18 个文件）| 六层安全检查实现 |
| 规则合并与校验 | `src/utils/settings/settings.ts` | 全文 | Zod 逐条校验 + 规则来源标记 |
