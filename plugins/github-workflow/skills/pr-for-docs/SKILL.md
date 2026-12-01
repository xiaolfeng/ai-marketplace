---
name: pr-for-docs
description: >
  创建工程设计文档、RFC/ADR/Design 提案、技术规范或知识库更新 Pull Request（Docs PR）。
  针对项目 docs/、ARCHITECTURE.md、AGENTS.md 或独立文档仓库变更，核验文档生命周期状态诚实性、
  编号索引同步、链接完整性与事实来源，创建高质量 Docs PR。
  当用户说「创建文档 PR」「提 docs PR」「设计提案提 PR」「RFC 提 PR」「ADR 提 PR」「更新文档提 PR」「pr-for-docs」时使用。
compatibility: 需要 GitHub CLI (gh) 与 git。
---

# pr-for-docs · 创建工程文档与提案 PR

面向架构提案与工程文档演进创建 GitHub PR，适用于独立文档仓或各代码仓库的 RFC、ADR、Design、实施计划（Plan）、排障手册（Runbook）及仓库知识库（`ARCHITECTURE.md` / `AGENTS.md` / `README.md`）新增与修订。

## 前置条件

- 本机 `gh` 已完成鉴权（`gh auth status`），且对目标仓库具备对应权限。
- 确认目标基准分支（默认 `main` / `master`）。
- 创建 PR 前阅读文档规范与共享基线：[`../_shared/doc-rules.md`](../_shared/doc-rules.md)、[`../_shared/github-pr-base.md`](../_shared/github-pr-base.md) 与 [`../_shared/engineering-gates.md`](../_shared/engineering-gates.md)。严禁提及内部私有看板及敏感编号。

## 文档 PR 四门禁

1. **生命周期状态诚实**：严格核对文档状态标记（如 `draft` / `rfc` / `proposed` / `adr` / `accepted` / `superseded`），区分「设计提案待审」「规范已接受」与「代码已实现 / 环境已部署」，严禁把尚未落地的提案写成现网既成事实。
2. **编号、索引与链接零死链**：核查文档编号无撞号（同时检查活动目录与归档目录）、目录索引（如 `docs/README.md`）已同步、仓内相对路径链接全部可达；跨仓引用一律使用 `owner/repo#number` 或完整 URL，严禁裸写 `#number`。
3. **事实依据可证**：文内引用的代码现状、基准实测数据或上游决策必须带真实 permalink 或实测前提说明，不外推未验证范围。
4. **脱敏合规**：严禁包含内部私有看板标识、内部密钥、未公开内网地址或开发者本机家目录绝对路径（如 `/Users/...`）。

## 核心流程

1. **确认基线与文档变更**：
   按 [`../_shared/github-pr-base.md`](../_shared/github-pr-base.md) 检查工作区、分支及相对目标基线的变更文档列表。
2. **已有 PR 判定**：
   运行 `gh pr view`。若已有 open PR，复用并按需更新正文，不重复创建。
3. **起草 Docs PR 正文**：
   PR 标题采用 `docs(<模块或领域>): <文档提案/修订一句话描述>`，正文严禁包含任何 emoji：

```markdown
| 属性 | 说明 |
| ---- | ---- |
| 发布类型 | 工程文档 (docs) |
| 影响范围 | <涉及的文档路径、规范编号（如 ADR/RFC/DESIGN）或受影响仓> |
| 兼容性 | <新增提案 / 修订既有规范（注明是否替代旧条款）> |
| 上线影响 | 纯文档变更，无直接运行时变更（下游实施另开代码 PR） |
| 简要描述 | <一两句话概括本篇文档界定的核心问题、决策结论或规范边界> |

## 为什么改

<说明当前缺少哪条权威边界、既有设计存在什么冲突或实施分歧，以及本次成文要锁定的核心结论与取舍理由>

## 改动内容

- <列出新增或修订的文档文件、状态标记（如 proposed / accepted）、核心决策条款与索引同步情况>

## 验证与边界

- 格式与链接核验：<markdownlint / prettier 格式检查、相对路径死链校验与文档结构门禁结果>
- 状态与落地边界：<明确当前处于提案评审还是规范定稿阶段，哪些下游实现尚未合入或未部署>
- 请重点确认（可选）：<1–2 个需评审人拍板的方案分歧、职责归属或状态演进条件>

## 关联项

- 关联计划：part of #<Plan Issue 编号>（跨仓写 `owner/repo#编号`，如适用）
- 关联 Issue / PR：<上游讨论 Issue 或下游配套实现 PR，跨仓写 `owner/repo#编号`>
- 参考依据：<关联的既有 ADR / RFC / 代码现状 permalink 链接>
```

4. **执行创建与回读**：
   运行 `gh pr create --base '<base>' --title '<title>' --body '<body>'`，创建后通过 `gh pr view --json number,title,url,isDraft,state` 回读确认真实链接。

## 完成标准

- 成功创建或更新文档 PR，获取经 `gh pr view` 回读核实的真实 URL。
- 正文最头部带有规范的属性元数据表格，严禁包含任何 emoji。
- 严格遵守状态诚实纪律，文档状态、核心取舍与待拍板点清晰明确，链接零死链。
- 无私有信息与本机绝对路径泄漏，跨仓引用符合 `owner/repo#number` 规范。
