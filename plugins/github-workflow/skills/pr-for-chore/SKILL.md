---
name: pr-for-chore
description: >
  创建工程维护、配置演进、依赖升级、CI 工作流或遗留清理 Pull Request（Chore PR）。
  针对 chore / ci / build / gitops 类非业务功能与非代码缺陷改动，核验依赖锁文件闭合、
  环境配置爆炸半径、清理零死链与发布边界，创建高质量 Chore PR。
  当用户说「创建 chore PR」「提维护 PR」「配置变更 PR」「清理遗留提 PR」「升级依赖提 PR」「CI PR」「GitOps PR」「pr-for-chore」时使用。
compatibility: 需要 GitHub CLI (gh) 与 git。
---

# pr-for-chore · 创建工程维护与配置 PR

面向日常工程维护、基础设施配置与治理演进创建 GitHub PR，覆盖遗留资产退役清理、依赖与工具链版本升级（如 Node / Go / Python SDK / Actions）、CI 工作流调整、GitOps 部署编排（Kustomize overlay / 探针 / 滚动策略）及构建脚本维护。

## 前置条件

- 本机 `gh` 已完成鉴权（`gh auth status`），且对目标仓库具备对应权限。
- 确认目标基准分支（默认 `main` / `master`，或堆叠清理链中的前置分支）。
- 创建 PR 前阅读共享基线与工程门禁：[`../_shared/github-pr-base.md`](../_shared/github-pr-base.md) 与 [`../_shared/engineering-gates.md`](../_shared/engineering-gates.md)。严禁提及内部私有看板及敏感编号。

## 工程维护四门禁

1. **工具链与依赖闭合**：核实依赖声明、版本文件（如 `.node-version`、`package.json`、`go.mod`）与冻结锁文件完全一致；确认基础设施编排工具职责清晰不越界。
2. **环境与配置爆炸半径**：若涉及 GitOps 模板、Kustomize base、Dockerfile 或环境变量，核验各环境 overlay 的最终渲染差异，遵循配置与开关分批生效原则，确认无关环境零意外变更。
3. **遗留清理零残留坏链**：若删除旧目录、旧脚本或废弃工作流，核实仓内文档、构建入口及已知关联处均无存活死链。
4. **凭据与工作区卫生**：严禁混入明文令牌、内部私有镜像/源残留地址或本地临时产物。

## 核心流程

1. **确认基线与变更集**：
   按 [`../_shared/github-pr-base.md`](../_shared/github-pr-base.md) 核验工作区干净度、分支基线与领先提交。
2. **已有 PR 判定**：
   运行 `gh pr view`。若已有 open PR，优先复用并更新正文，不重复创建。
3. **起草 Chore PR 正文**：
   PR 标题按具体子域采用 `chore(<模块>): ...`、`ci(<模块>): ...` 或 `build(<模块>): ...`，正文严禁包含任何 emoji：

```markdown
| 属性 | 说明 |
| ---- | ---- |
| 发布类型 | 工程维护 (chore) |
| 影响范围 | <涉及的配置目录、CI 工作流、依赖包或清理路径> |
| 兼容性 | <向后兼容 / 需配套镜像或上游版本先行说明> |
| 上线影响 | <纯仓内维护无运行时影响 / 配置合入后触发目标环境同步等> |
| 简要描述 | <一两句话概括本次维护、升级或配置调整的核心目的> |

## 为什么改

<说明触发本次维护/配置调整的上游决策（如 ADR / Issue）、版本治理要求或遗留包袱，以及调整后的收益与影响边界>

## 改动内容

- <按职责列出具体的依赖升级、配置派生、工作流调整或目录退役项>

## 验证与边界

- 校验与门禁证据：<本地 lint / 锁文件守门 / 模板渲染对比 / 死链扫描 / CI 通过证据>
- 生效与部署边界：<说明影响哪些环境、哪些环境保持零变化；代码或配置合入不等同于验收已完成>
- 请重点确认（可选）：<1–2 个配置命名、合入先后顺序或环境回退衔接点>

## 关联项

- 关联计划：part of #<Plan Issue 编号>（跨仓写 `owner/repo#编号`，如适用）
- 关联 PR / Issue：<配套服务 PR 或跟踪 Issue，跨仓写 `owner/repo#编号`>
- 治理依据：<相关 ADR / 规范文档 permalink 链接>
```

4. **执行创建与回读**：
   运行 `gh pr create --base '<base>' --title '<title>' --body '<body>'`，创建后通过 `gh pr view --json number,title,url,isDraft,state` 回读确认真实链接。

## 完成标准

- 成功创建或更新工程维护 PR，获取经 `gh pr view` 回读核实的真实 URL。
- 正文最头部带有规范的属性元数据表格，严禁包含任何 emoji。
- 清楚说明「为什么改」、配置/依赖爆炸半径与校验门禁证据。
- 无私有信息泄漏，跨仓引用符合 `owner/repo#number` 规范。
