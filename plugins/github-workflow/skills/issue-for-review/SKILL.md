---
name: issue-for-review
description: >
  创建用于审查遗留项、重构建议或架构合规跟进的 GitHub Issue。
  结合代码审查结论、跨仓契约或设计文档，梳理审查发现证据、待处理事项与验收标准，创建高质量审查跟踪 Issue。
  当用户说「创建审查 Issue」「提 review issue」「记录审查遗留项」「后续重构 issue」「issue-for-review」时使用。
compatibility: 需要 GitHub CLI (gh) 与 git。
---

# issue-for-review · 创建审查跟踪 Issue

面向代码审查（Code Review）、架构审查或方案评审中发现的遗留项、后续重构建议与合规跟踪创建 GitHub Issue。本技能专注于在 GitHub 端将审查建议收敛为具体、可闭环的工单任务。

## 前置条件

- 本机 `gh` 已完成鉴权（`gh auth status`），且对目标仓库具备对应权限。
- 创建 Issue 前先阅读共享基线与工程门禁：[`../_shared/github-pr-base.md`](../_shared/github-pr-base.md) 与 [`../_shared/engineering-gates.md`](../_shared/engineering-gates.md)。严禁提及内部私有看板及敏感编号。
- 严禁包含任何 emoji 图标字符。

## 审查 Issue 三大原则

1. **证据确凿**：指出具体代码位置、commit SHA、PR 编号或设计文档 permalink，不写凭空泛化的猜测。
2. **建议明确**：不仅指出不足，还要给出建议调整方向或重构思路。
3. **验收可闭环**：明确给出完成该 Issue 的验收标准，便于后续验证与关闭。

## 核心流程

1. 核对目标仓库：通过 `gh repo view --json nameWithOwner` 确认当前仓库。
2. 提炼审查遗留项：提炼背景来源、具体技术缺陷或重构点，以及建议的解决思路。
3. 起草 Issue 正文：
   - 标题遵循 Conventional Commits 风格（例如 `refactor(<模块>): 审查遗留项说明` 或 `chore(<模块>): 架构规范对齐`）。
   - 正文最头部强制附带元数据表格，严禁使用任何 emoji：

```markdown
| 属性 | 说明 |
| ---- | ---- |
| Issue 类型 | 审查跟踪 (review) |
| 涉及模块 | <涉及的核心模块、文件或服务> |
| 优先级 | <高 / 中 / 低> |
| 关联来源 | <关联的 PR 链接、commit SHA 或 Review permalink> |
| 简要描述 | <一两句话概括待跟进审查项的核心内容与目的> |

## 审查背景与来源

<说明本项审查意见是在哪个 PR、方案评审或重构过程中提出的，附带具体代码位置或讨论链接>

## 待处理事项与建议

1. <具体待改动点 1：技术要求与修改建议>
2. <具体待改动点 2：涉及的数据结构、接口或测试调整>

## 验收标准

- [ ] <验收项 1：完成代码调整并补充单测>
- [ ] <验收项 2：通过全仓 CI 与相关契约验证>
```

4. 执行创建与回读：

   ```bash
   gh issue create --title '<title>' --body '<body>'
   ```

   创建后通过 `gh issue view <number> --json number,title,url` 回读确认真实链接。

## 完成标准

- 成功创建审查 Issue，获取已回读确认的真实可访问 URL。
- 正文最头部带有规范的元数据表格，明确分类与来源。
- 严禁包含任何 emoji 图标字符。
- 无私有信息泄漏，无死链接，跨仓引用符合 `owner/repo#number` 规范。
- 向用户报告 Issue URL、标题与待办要点。
