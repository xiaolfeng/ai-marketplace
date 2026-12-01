---
name: pr-for-feature
description: >
  创建特性合并 Pull Request（PR）。针对新功能开发、新接口或业务特性分支合入主干（main/develop），
  系统化核查特性完整性、API/契约兼容性、依赖闭合与上线边界，以「为什么改、收益与代价」为主线创建高质量 Feature PR。
  当用户说「创建合并 PR」「特性 PR」「提 feature PR」「合并新功能」「pr-for-feature」时使用。
compatibility: 需要 GitHub CLI (gh) 与 git。
---

# pr-for-feature · 创建特性合并 PR

面向特性分支（Feature Branch）合入主干基座（`main` / `master` / `develop`）场景创建 GitHub 合并 PR。本技能专注于评估特性的完整性、兼容性影响及工程上线边界，生成结构化、无情绪噪音的特性合并说明。

## 前置条件

- 本机 `gh` 已完成鉴权（`gh auth status`），且对目标仓库具备对应权限。
- 确认目标基准分支（默认为仓库默认分支，如 `main` 或 `master`）。
- 创建 PR 前先阅读共享基线与工程门禁：[`../_shared/github-pr-base.md`](../_shared/github-pr-base.md) 与 [`../_shared/engineering-gates.md`](../_shared/engineering-gates.md)。严禁提及内部私有看板、工单编号或敏感凭据。

## 特性合并核查门禁

在创建特性合并 PR 前，按以下五项门禁核查特性分支：

1. **变更完整性**：特性代码是否齐全，是否包含配套的单元测试/集成测试；对应的新增文档或设计说明（RFC / Design / README）是否已同步。
2. **破坏性变更与契约兼容性**：是否改动了对外 API、数据库 Schema 或消息格式；是否存在旧版本不兼容。若有，必须在 PR 中明确标注 `BREAKING CHANGE` 及迁移方案。
3. **依赖与配置演进**：是否引入新依赖包、新增环境变量、修改容器配置或构建脚本；依赖声明与锁文件版本是否闭合。
4. **发布与基础设施边界**：对照 `engineering-gates.md`，若涉及容器编排、Terraform 或 GitOps 开关，严格区分「代码合入主干」与「运行环境已部署生效」。
5. **工作区与提交卫生**：工作区无未跟踪脏文件，无临时 mock 代码、测试密钥或本机绝对路径残留。

## 核心流程

1. **确认基线与分支**：
   按 [`../_shared/github-pr-base.md`](../_shared/github-pr-base.md) 读取当前分支与基座分支，运行 `git log --oneline "origin/<base>..HEAD"` 确认包含所有预期的特性提交。
2. **已有 PR 判定**：
   运行 `gh pr view`。若当前分支已存在 open PR，获取其 URL 并按需更新正文，不重复创建第二个 PR。
3. **编写特性合并 PR 正文**：
   PR 标题采用 `feat(<模块>): <特性一句话描述>`（遵循仓库既定语言与 Commit 规范）。
   PR 正文以「为什么改与收益代价」为主线编写，严禁包含任何 emoji：

```markdown
| 属性 | 说明 |
| ---- | ---- |
| 发布类型 | 特性发布 (feature) |
| 影响范围 | <涉及的核心模块、组件或服务接口> |
| 兼容性 | <向后兼容 / 破坏性变更 (BREAKING CHANGE 说明)> |
| 上线影响 | <纯代码合入 / 平滑发布 / 需停服更新与环境迁移> |
| 简要描述 | <一两句话概括交付的核心能力与业务价值> |

## 为什么改

<说明当前业务或架构缺口、设计依据，以及本特性交付带来的核心收益与设计权衡（Trade-off，如过渡实现或新增前置依赖）>

## 改动内容

- <按模块或职责归纳具体交付的功能、接口契约与关键实现边界，避免文件级流水账>

## 验证与边界

- 自动化与本地核验：<单测/集测命令及通过证据、本地启动或联调断言结果>
- 部署与依赖：<新增环境变量、依赖版本变化或迁移前置条件；代码合入基线不等于已部署>
- 请重点确认（可选）：<1–2 个需评审者把关的接口边界、状态迁移或合入顺序问题>

## 关联项

- 关联计划：part of #<Plan Issue 编号>（跨仓写 `owner/repo#编号`，如适用）
- 关联 Issue：<Closes #xxx 或 关联 owner/repo#xxx>
- 设计依据：<附可验证的 RFC / Design / ADR permalink 链接>
```

4. **执行创建与回读**：
   运行 `gh pr create --base '<base>' --title '<title>' --body '<body>'`（若要求草稿模式则附 `--draft`）。
   创建后通过 `gh pr view --json number,title,url,isDraft,state` 回读确认真实链接。

## 完成标准

- 成功创建或确认特性合并 PR，返回经 `gh pr view` 回读核实的真实 URL。
- 正文最头部带有规范的属性元数据表格，分类清晰明确。
- 严禁包含任何 emoji 图标字符。
- 正文结构精简有力，改动依据与验证边界事实确凿，跨仓引用符合 `owner/repo#number` 规范。
- 无私有信息、密钥或本机绝对路径泄漏。
