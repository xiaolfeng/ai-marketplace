---
name: pr-for-fixbug
description: >
  创建缺陷修复 Pull Request（Bugfix / Hotfix PR）。针对问题修复、异常收敛或线上紧急补丁，
  核验最小修复范围、缺陷复现与根因、自动化回归测试及关联 Issue，创建高质量 Bugfix PR。
  当用户说「创建 fixbug PR」「修 bug 提 PR」「打修复 PR」「提 hotfix」「pr-for-fixbug」时使用。
compatibility: 需要 GitHub CLI (gh) 与 git。
---

# pr-for-fixbug · 创建 Bug 修复 PR

面向缺陷修复（Bugfix / Hotfix）分支创建 GitHub PR。本技能严格遵循最小修复原则与证据闭环，重点梳理缺陷表现、复现条件、根本原因及回归验证手段。

## 前置条件

- 本机 `gh` 已完成鉴权（`gh auth status`），且对目标仓库具备对应权限。
- 确认修复分支基于正确的基线分支（如 `main` 或当前发布分支）。
- 创建 PR 前先阅读共享基线与工程门禁：[`../_shared/github-pr-base.md`](../_shared/github-pr-base.md) 与 [`../_shared/engineering-gates.md`](../_shared/engineering-gates.md)。严禁提及内部私有看板及敏感工单编号。

## 缺陷修复四大纪律

1. **最小修复原则**：改动范围严格限制在解决该 Bug 所需的代码内。禁止夹带无关的大规模重构、代码格式化或无关文件微调，保持 diff 干净可核查。
2. **严禁症状式打补丁**：必须明确指出根本原因（Root Cause），不通过表层兜底判空掩盖异常，而是从源头上收敛不变量边界。
3. **回归验证真实可靠**：必须具备复现手段或配套的自动化回归测试。禁止关闭态或过度 Mock 的测试冒充真实启用态验收，确保测试确实断言修复后的正确行为。
4. **事实与 Issue 关联**：尽可能关联对应的公开 Issue 编号或可复现说明；若存在跨仓关联，使用 `owner/repo#number` 格式，严禁泄露内部私有看板或未公开信息。

## 核心流程

1. **分支与 Diff 检查**：
   按 [`../_shared/github-pr-base.md`](../_shared/github-pr-base.md) 核实工作区与提交记录。
   运行 `git diff origin/<base>...HEAD` 逐文件审查改动，确认聚焦于缺陷本身。
2. **已有 PR 判定**：
   运行 `gh pr view`。若已有 open PR 则获取其 URL 并按需更新，不重复创建。
3. **起草 Bugfix PR 正文**：
   PR 标题遵循 `fix(<模块>): <缺陷修复简要描述>`，正文全中文（或对齐仓库语言）且严禁包含任何 emoji：

```markdown
| 属性 | 说明 |
| ---- | ---- |
| 发布类型 | 缺陷修复 (fixbug) |
| 影响范围 | <缺陷波及的模块、接口或业务场景> |
| 兼容性 | 向后兼容 |
| 上线影响 | <紧急补丁 (Hotfix) / 常规合入随版发布> |
| 简要描述 | <一两句话概括修复的核心问题与根因> |

## 缺陷与根因（为什么改）

- 错误表现：<故障现象、报错日志或异常状态触发条件>
- 根本原因：<深入代码链路说明发生缺陷的真实根因，拒绝表面症状补丁>

## 修复实现

- <说明最小修复改动点、为什么该修法安全收敛且未引入额外副作用>

## 验证与边界

- 复现与回归测试：<复现步骤、新增自动化回归单测命令与通过证据>
- 影响与部署边界：<对周边模块的影响评估；代码合入基线不等于线上已生效>

## 关联项

- 关联计划：part of #<Plan Issue 编号>（跨仓写 `owner/repo#编号`，如适用）
- 关联 Issue：Closes #<Issue 编号>（跨仓写 `owner/repo#编号`，如适用）
- 来源参考：<相关排查记录、报错来源或关联 commit permalink>
```

4. **执行创建与回读**：
   运行 `gh pr create --base '<base>' --title '<title>' --body '<body>'`。
   通过 `gh pr view --json number,title,url,isDraft,state` 回读确认创建结果。

## 完成标准

- 成功创建或确认 Bug 修复 PR，获取经 `gh pr view` 回读验证的真实 URL。
- 正文最头部带有规范的属性元数据表格，明确缺陷类型与上线影响。
- 严禁包含任何 emoji 图标字符。
- 具备清晰的缺陷根因、最小修复实现与自动化回归测试证据。
- 无私有信息泄漏，无无关改动夹带。
