<!-- init-deep:synced@ae0bd77 -->

# github-workflow 知识库

## 概述

GitHub PR 与 Issue 标准工作流插件：按真实变更性质把远端协作拆分为五类正交 PR（`feature` / `fixbug` / `refactor` / `chore` / `docs`）与五类结构化 Issue（`feature` / `plan` / `review` / `bug` / `question`）。所有技能共用 `skills/_shared/` 下的三份标准契约，全程聚焦于 GitHub 协作生命周期，不替代本地提交/合并（由 `git-manage` 负责），也不绑定特定团队的聊天通知工具。

## 目录结构

```text
github-workflow/
├── .claude-plugin/plugin.json
├── README.md
└── skills/
    ├── _shared/                     # 共享标准契约（不被当作技能发现）
    │   ├── github-pr-base.md        #   权限边界、标准 gh 执行流、Autolink 防误连、GraphQL 避坑
    │   ├── engineering-gates.md     #   五层状态隔离、发布与配置爆炸半径、证据可证门禁
    │   └── doc-rules.md             #   文档状态诚实纪律、索引同步与脱敏底线
    ├── pr-for-feature/SKILL.md      # 特性合并 PR（feat）
    ├── pr-for-fixbug/SKILL.md       # 缺陷修复 PR（fix / hotfix）
    ├── pr-for-refactor/SKILL.md     # 架构与代码重构 PR（refactor，对外等价）
    ├── pr-for-chore/SKILL.md        # 工程维护、CI、依赖与配置 PR（chore / ci / build）
    ├── pr-for-docs/SKILL.md         # 工程文档与提案 PR（docs）
    ├── issue-for-feature/SKILL.md   # 功能需求与新特性提案 Issue（feature）
    ├── issue-for-plan/SKILL.md      # 阶段规划与 PR 追踪总台账 Issue（plan）
    ├── issue-for-review/SKILL.md    # 审查遗留项与重构跟进 Issue（review）
    ├── issue-for-bug/SKILL.md       # 缺陷复现与排查工单 Issue（bug）
    └── issue-for-question/SKILL.md  # 技术分歧与开放问题讨论 Issue（question）
```

## 导航指南

| 任务 | 位置 | 说明 |
| ---- | ---- | ---- |
| 改 PR 基础权限边界与 `gh` 执行流 | `skills/_shared/github-pr-base.md` | 五个 PR 技能共享的唯一基线 |
| 改五层状态、发布与证据门禁 | `skills/_shared/engineering-gates.md` | 通用工程交付边界与脱敏红线 |
| 改文档生命周期与链接校验规则 | `skills/_shared/doc-rules.md` | `pr-for-docs` 等文档核验依据 |
| 调整 PR / Issue 触发词或模板 | `skills/<skill>/SKILL.md` | `description` 须 <= 1024 字符 |

## 约定

- **单层技能目录与无脚本外链**：`skills/` 保持单层结构，共享参考置于 `skills/_shared/`，不依赖外部私有仓库脚本或环境变量，确保单个技能通过 `npx skills add --skill <name>` 安装时也能独立工作或按需查阅参考。
- **元数据首屏 + 零 emoji**：所有 PR / Issue 模板第一屏必须为 Markdown 元数据表格，标题与正文严禁使用 emoji。
- **以「为什么改与收益代价」为主线**：拒绝文件级改动流水账，首节阐明背景缺口、依据链接与 Trade-off。
- **跨仓防误连与隐私红线**：跨仓引用一律写 `owner/repo#number` 或完整 URL；严禁写入私有内部看板号、密钥或开发者本机绝对路径。

## 反模式

- 把「CI 通过」或「PR 已合入」改写成「环境已部署」或「验收已完成」；
- 在 PR/Issue 正文中代为执行 `git commit`、`git push --force`、`gh pr merge` 或擅自 approve；
- 跨仓引用裸写 `#123` 造成当前仓库 Issue 时间线误关联污染；
- 为同一分支重复创建第二个 open PR，或替尚无领先提交的分支创建空 PR。

## 调试路径

1. 技能未被客户端发现 → 核对 `skills/` 是否保持单层结构、`SKILL.md` 的 `name` 与目录名是否一致、`description` 是否 <= 1024 字符；
2. `gh pr edit` 报 GraphQL `projectCards` 错误 → 按 `skills/_shared/github-pr-base.md` 改用 `gh api -X PATCH repos/<owner>/<repo>/pulls/<number>`；
3. 跨仓链接触发当前仓库 mention 噪音 → 检查正文与链接文本是否漏写了 `owner/repo#number` 前缀。

## 引用

- [git-manage](../git-manage/INITDEEP.md) — 本地提交、分支合并与变基工作流插件
- [engineering-design](../engineering-design/INITDEEP.md) — 本地工程设计文档与实施计划写作插件
- [bug](../bug/INITDEEP.md) — 缺陷发现、安全审查与根因修复插件
- [research](../research/INITDEEP.md) — 常规调研与对抗性调研工作流插件
- [docs](../../docs/INITDEEP.md) — 本仓文档中心：四模式、计划看板与 Scope 词表
- [插件编写与上架规范](../../docs/engineering/spec/0001-plugin-guidelines.md) — 向本市场提交与维护插件的唯一标准（`adr`）
