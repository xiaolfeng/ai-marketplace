---
name: issue-for-feature
description: >
  创建用于功能需求提案、新特性诉求或能力增强的 GitHub Feature Issue。
  系统化梳理需求背景与痛点、使用场景、能力边界（含明确非目标）、兼容性考量与验收标准，创建高质量 Feature Request Issue。
  当用户说「创建特性 Issue」「提 feature issue」「功能需求」「Feature Request」「新功能提案」「issue-for-feature」时使用。
compatibility: 需要 GitHub CLI (gh) 与 git。
---

# issue-for-feature · 创建功能需求 Issue

面向新功能诉求、产品或开发者体验增强、API/CLI 能力扩展创建 GitHub Issue（Feature Request）。本技能专注于在 GitHub 端将「为什么需要这个功能、要解决什么场景、做到什么边界为止」收敛为可评审、可排期、可由后续 `pr-for-feature` 通过 `Closes #xxx` 闭环交付的结构化工单。

若需求已定案且需要拆分为跨多阶段、多 PR 协同推进的总台账，请改用 `issue-for-plan`；若尚处于纯技术分歧或未知边界探讨，请改用 `issue-for-question`。

## 前置条件

- 本机 `gh` 已完成鉴权（`gh auth status`），且对目标仓库具备对应权限。
- 创建 Issue 前先阅读共享基线与工程门禁：[`../_shared/github-pr-base.md`](../_shared/github-pr-base.md) 与 [`../_shared/engineering-gates.md`](../_shared/engineering-gates.md)。严禁提及内部私有看板、敏感工单号或凭据。
- 严禁包含任何 emoji 图标字符。

## Feature Issue 三大原则

1. **痛点与价值先于实现细节**：先交代现状缺口、受影响的用户或维护者场景及预期收益，不直接把未达成共识的内部实现细节当唯一前提。
2. **范围与非目标（Non-Goals）并列**：既写清「期望交付的能力」，也明确列出「本次故意不做的内容」，防止需求在评审与实现过程中无限蔓延。
3. **验收标准可检验**：给出明确的行为断言或输入输出契约，确保后续实现 PR（`pr-for-feature`）能够直接对齐并闭环关闭本 Issue。

## 核心流程

1. 核对目标仓库并查重：通过 `gh repo view --json nameWithOwner` 确认当前仓库，并用 `gh issue list --state all --search "<关键词>"` 确认不存在重复的特性工单。
2. 梳理需求要素：提炼核心痛点、典型使用场景、预期交互/接口形态、破坏性变更风险与替代做法。
3. 起草 Issue 正文：
   - 标题遵循规范：`feat(<模块>): <特性需求一句话描述>`。
   - 正文最头部强制附带元数据表格，严禁使用任何 emoji：

```markdown
| 属性 | 说明 |
| ---- | ---- |
| Issue 类型 | 功能需求 (feature) |
| 涉及模块 | <所属核心模块、命令、接口或组件> |
| 优先级 | <高 / 中 / 低> |
| 兼容性影响 | <纯增量向后兼容 / 可能涉及破坏性变更> |
| 简要描述 | <一两句话概括拟新增的核心能力与预期价值> |

## 需求背景与痛点

<说明当前缺少什么能力、现有变通做法存在哪些局限，以及补齐该能力后的核心收益>

## 预期能力与使用场景

- 场景 1：<典型输入、触发方式与期望行为输出>
- 场景 2：<边界情况或扩展能力诉求>

## 边界与非目标

- 纳入范围：<本次需求明确要覆盖的功能边界>
- 明确不做（Non-Goals）：<本次暂不涵盖的相关能力或后续单独演进项>

## 备选方案与兼容性考量（可选）

- 备选思路：<是否对比过已有配置/插件/外部方案，以及选择本方向的原因>
- 兼容与迁移：<是否新增配置项、环境变量或对外契约约束>

## 验收标准

- [ ] <验收项 1：核心能力按预期行为可用且边界清晰>
- [ ] <验收项 2：具备配套自动化测试验证正常路径与异常路径>
- [ ] <验收项 3：相关用户文档或配置说明同步补齐>

## 关联项

- 关联计划：part of #<Plan Issue 编号>（跨仓写 `owner/repo#编号`，如适用）
- 参考依据：<相关 Issue / PR / 设计文档 permalink，跨仓写 `owner/repo#编号`>
```

4. 执行创建与回读：

   ```bash
   gh issue create --title '<title>' --body '<body>'
   ```

   创建后通过 `gh issue view <number> --json number,title,url` 回读确认真实链接。

## 完成标准

- 成功创建特性需求 Issue，获取已回读确认的真实可访问 URL。
- 正文最头部带有规范的元数据表格，优先级与兼容性影响清晰。
- 明确列出使用场景、非目标边界与可检验的验收标准。
- 严禁包含任何 emoji 图标字符。
- 无私有信息、密钥或本机绝对路径泄漏，跨仓引用符合 `owner/repo#number` 规范。
- 向用户报告 Issue URL、标题与核心验收要点。
