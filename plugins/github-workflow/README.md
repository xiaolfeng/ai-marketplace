# github-workflow

面向开源与团队协作的 GitHub Pull Request 与 Issue 标准工作流插件。按真实变更性质正交拆分 **5 类 PR** 与 **5 类 Issue**，拒绝「文件流水账」与状态混写，以「为什么改、现状痛点、收益与代价」为主线输出高可读性的协作文档。

本插件专注于 GitHub 远端协作对象（PR / Issue）的创建、核验与标准化表达，与仅操作本地分支和提交的 [git-manage](../git-manage/) 职责解耦。

## 包含技能

### PR 系列（按真实变更性质五分流）

不设「review PR」这类伪类型——所有 PR 天然都要接受评审，统一按改动本质路由：

| 技能 | 标题前缀 | 适用场景 | 核心门禁 |
| ---- | -------- | -------- | -------- |
| `pr-for-feature` | `feat(<模块>): ...` | 新功能、新接口或业务特性合入主干 | 变更完整性、破坏性契约检查、依赖闭合、上线边界 |
| `pr-for-fixbug` | `fix(<模块>): ...` | 缺陷修复、异常收敛或线上 Hotfix | 最小修复范围、根因定位、真实回归验证、禁止症状补丁 |
| `pr-for-refactor` | `refactor(<模块>): ...` | 对外行为等价的模块解耦、分层收口与精简 | 行为等价性、收益与过渡代价透明、分层守卫验证 |
| `pr-for-chore` | `chore` / `ci` / `build` | 依赖升级、CI 工作流、部署编排与遗留清理 | 锁文件闭合、环境配置爆炸半径、清理零死链 |
| `pr-for-docs` | `docs(<领域>): ...` | RFC / ADR / Design 提案、规范修订与知识库同步 | 文档生命周期状态诚实、编号索引同步、零死链 |

### Issue 系列（五类结构化跟踪工单）

| 技能 | 标题前缀 | 适用场景 | 核心交付物 |
| ---- | -------- | -------- | ---------- |
| `issue-for-feature` | `feat(<模块>): ...` | 功能需求提案、新特性诉求或能力增强 | 痛点价值、使用场景、非目标边界与可检验验收标准 |
| `issue-for-plan` | `plan(<模块>): ...` | 特性研发、重构战线或阶段里程碑总台账 | 目标对齐、子任务拆解与后续 PR `part of #N` 回链基准 |
| `issue-for-review` | `refactor` / `chore` | Code Review 或架构评审中收敛的遗留改进项 | 代码位置/permalink 证据、修改建议与可勾选验收标准 |
| `issue-for-bug` | `fix` / `bug` | 测试失败、缺陷排查或线上异常报告 | 异常堆栈、最小复现步骤、环境条件与根因初判 |
| `issue-for-question` | `question(<模块>): ...` | Open Question、技术方案分歧或边界澄清 | 问题聚焦、候选方案 A/B 对比与待拍板清单 |

## 核心设计原则

1. **只建与查，不擅自合入**：只创建 open PR/Issue、查询或更新正文；禁止 `--force` 推送、禁止擅自 `merge` 或 `approve`，也不代为提交未暂存的本地脏改动。
2. **正文头部元数据表格**：每张 PR 与 Issue 的第一屏均为 Markdown 元数据表格（类型、影响范围、兼容性/优先级、上线影响/环境与简要描述），让评审者一秒把握全局。
3. **纯文本无 emoji**：所有生成到 GitHub PR / Issue 的标题与正文严格禁用 emoji，保持工业级纯文本检索与阅读一致性。
4. **跨仓 Autolink 防误连**：引用跨仓 Issue/PR 严禁裸写 `#<number>`（否则 GitHub 会误连当前仓库同号工单并产生 mention 噪音），必须写成 `owner/repo#number` 或完整 URL。
5. **五层状态诚实隔离**：严禁把 `CI 绿`、`Review Approved`、`已合入主干`、`已部署生效` 与 `已验收完成` 混为一谈。

## 目录结构

```text
github-workflow/
├── .claude-plugin/plugin.json
├── README.md
├── INITDEEP.md
└── skills/
    ├── _shared/                     # 十技能共用标准（不被当作独立技能发现）
    │   ├── github-pr-base.md        #   GitHub PR/Issue 权限边界、通用流与 Autolink 规范
    │   ├── engineering-gates.md     #   五层状态隔离、发布边界与跨仓证据门禁
    │   └── doc-rules.md             #   文档生命周期纪律与状态诚实准则
    ├── pr-for-feature/SKILL.md
    ├── pr-for-fixbug/SKILL.md
    ├── pr-for-refactor/SKILL.md
    ├── pr-for-chore/SKILL.md
    ├── pr-for-docs/SKILL.md
    ├── issue-for-feature/SKILL.md
    ├── issue-for-plan/SKILL.md
    ├── issue-for-review/SKILL.md
    ├── issue-for-bug/SKILL.md
    └── issue-for-question/SKILL.md
```

## 前置依赖

本插件技能依赖本地已安装并完成鉴权的 GitHub CLI (`gh`) 与 `git`：

```bash
gh auth status
```

## 安装

```bash
# Claude Code（单行安装）
/plugin marketplace add xiaolfeng/ai-marketplace
/plugin install github-workflow --marketplace xiaolfeng/ai-marketplace

# 或任意支持 Agent Skills 的工具
npx skills add xiaolfeng/ai-marketplace --skill pr-for-feature
```

## 使用

在目标 Git 仓库中完成提交并推送分支后，直接用自然语言说明需求，或显式触发对应技能：

```bash
/github-workflow:pr-for-feature
/github-workflow:issue-for-plan
```

## 相关插件

- [`git-manage`](../git-manage/README.md)：本地 `git commit`、`merge` 与 `rebase` 工作流（不触碰远端）。
- [`engineering-design`](../engineering-design/README.md)：本地工程文档（`research` / `design` / `spec` / `runbook` / `plan`）起草与卫生巡检。
- [`bug`](../bug/README.md)：代码缺陷发现、安全审查与根因修复。
- [`research`](../research/README.md)：常规收集对比与对抗性调研。
