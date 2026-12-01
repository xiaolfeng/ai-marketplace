---
name: issue-for-plan
description: >
  创建用于任务规划、阶段里程碑或战线跟踪的 GitHub Plan Issue。
  梳理计划目标、子任务拆解与后续 PR 规划，供后续多个 PR 进行关联跟踪。
  当用户说「创建计划 Issue」「提 plan issue」「任务规划 issue」「立项跟踪」「阶段规划」「issue-for-plan」时使用。
compatibility: 需要 GitHub CLI (gh) 与 git。
---

# issue-for-plan · 创建任务计划 Issue

面向特性开发、重构战线、环境改造或阶段性攻坚任务创建总计划 GitHub Issue（Plan Issue）。本技能专注于在 GitHub 端将一块完整的工作进行目标对齐与步骤拆解，建立跟踪基准，供后续多个 PR（`feature` / `fixbug` / `refactor` / `chore` / `docs`）进行关联（如 `part of #xxx`）。

## 前置条件

- 本机 `gh` 已完成鉴权（`gh auth status`），且对目标仓库具备对应权限。
- 创建 Issue 前先阅读共享基线与工程门禁：[`../_shared/github-pr-base.md`](../_shared/github-pr-base.md) 与 [`../_shared/engineering-gates.md`](../_shared/engineering-gates.md)。严禁提及内部私有看板及敏感编号。
- 严禁包含任何 emoji 图标字符。

## Plan Issue 三大原则

1. **目标明确**：清楚交代本块计划要解决的核心问题、业务/技术预期收益与交付边界。
2. **拆解可落地**：将大任务拆分为有序的阶段或子任务列表，并预估对应的 PR 或分支节奏。
3. **长期跟踪中枢**：充当整块工作的进度总台账，后续 PR 必须在「关联项」中显式回链本 Plan Issue。

## 核心流程

1. 核对目标仓库：通过 `gh repo view --json nameWithOwner` 确认当前仓库。
2. 梳理计划目标与步骤：梳理交付目标、依赖关系与子任务清单。
3. 起草 Issue 正文：
   - 标题遵循规范：`plan(<模块>): 计划一句话目标描述`。
   - 正文最头部强制附带元数据表格，严禁使用任何 emoji：

```markdown
| 属性 | 说明 |
| ---- | ---- |
| Issue 类型 | 任务计划 (plan) |
| 关联模块 | <所属核心模块、服务或系统组件> |
| 目标周期 | <本周计划 / 迭代版本 / 近期里程碑> |
| 负责人 | <主导责任人 / 协同人员> |
| 简要描述 | <一两句话概括该计划的核心交付目标与解决的问题> |

## 计划目标与背景

<说明本块工作的业务/技术动因，当前存在的痛点，以及本计划完成后期望达成的状态>

## 任务拆解与 PR 规划

按执行顺序分解子任务，后续 PR 可直接回链本 Issue：

- [ ] 阶段 1：<子任务描述与改动范围>（预计关联 PR：待创建）
- [ ] 阶段 2：<子任务描述与改动范围>（预计关联 PR：待创建）
- [ ] 阶段 3：<子任务描述与改动范围>（预计关联 PR：待创建）

## 依赖项与外部协同

- 跨仓依赖：<是否依赖其他仓库的接口、SDK 或配置变更>
- 环境考量：<是否涉及测试/预发环境 (dev/staging) 部署或数据库迁移>

## 验收与交付标准

- [ ] <验收项 1：全部子任务 PR 合入并验证通过>
- [ ] <验收项 2：环境联调或端到端验证通过>
- [ ] <验收项 3：相关工程文档/契约同步更新>
```

4. 执行创建与回读：

   ```bash
   gh issue create --title '<title>' --body '<body>'
   ```

   创建后通过 `gh issue view <number> --json number,title,url` 回读确认真实链接。

## 后续 PR 关联规范

在本 Plan Issue 创建完成后，后续各执行分支提 PR 时：

- 五类 PR（`pr-for-feature`、`pr-for-fixbug`、`pr-for-refactor`、`pr-for-chore`、`pr-for-docs`）的「关联项」中，均需写明：
  `关联计划：part of #<本 Plan Issue 编号>`（本仓）或 `part of <owner/repo>#<编号>`（跨仓）；
- 所有子任务完成并验收合格后，方可关闭本 Plan Issue。

## 完成标准

- 成功创建 Plan Issue，获取已回读确认的真实可访问 URL。
- 正文最头部带有规范的元数据表格，子任务拆解与 PR 规划清单清晰。
- 严禁包含任何 emoji 图标字符。
- 无私有信息泄漏，无死链接，跨仓引用符合 `owner/repo#number` 规范。
- 向用户报告 Issue URL、标题与拆解清单。
