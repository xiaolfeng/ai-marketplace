# GitHub PR 与 Issue 基础规范与操作指南

本参考定义 `github-workflow` 插件各技能共享的 GitHub 操作标准、权限边界与合规要求；通用交付边界见 [`./engineering-gates.md`](./engineering-gates.md)，文档类变更规范见 [`./doc-rules.md`](./doc-rules.md)。创建或更新远端 PR / Issue 属于写操作，必须基于用户明确指令或已授权的工作流触发。

## 权限与长期原则

- **只创建与读取，不擅自合并**：仅创建 open PR/Issue、读取状态、按需求更新描述；禁止 `git push --force`，禁止擅自 `gh pr merge`，禁止擅自 approve PR。
- **不代为提交本地变更**：若工作区存在未提交改动，提示用户先完成提交（可配合 `git-commit`）并推送远端，本插件不顺手 `commit` 或把无关脏文件打包进去。
- **不开空 PR**：当前分支必须相对目标基线（如 `origin/main`）存在至少一个领先提交。
- **已有 open PR 不重复开**：当前分支已存在 open PR 时，优先复用、核实并按需更新正文，不重复创建第二个 PR。
- **按真实变更性质五分流（不设伪类型 review）**：所有 PR 天然都要接受代码审查，不以流程阶段命名 PR 类型，统一按改动本质选择对应技能：
  - `pr-for-feature`（`feat`）：新功能、新接口或业务特性交付；
  - `pr-for-fixbug`（`fix`）：缺陷修复、异常收敛或线上 Hotfix；
  - `pr-for-refactor`（`refactor`）：不改变对外契约与业务语义的架构分层、模块解耦、生命周期收口或代码精简；
  - `pr-for-chore`（`chore` / `ci` / `build`）：依赖与锁文件升级、遗留目录清理、CI 工作流、部署配置编排与构建脚本维护；
  - `pr-for-docs`（`docs`）：RFC / ADR / Design 提案、规范修订、契约说明或仓库知识库同步。
- **Issue 按协作意图五分流**：
  - `issue-for-feature`（`feat`）：功能需求提案、新特性诉求、非目标边界与验收标准定义；
  - `issue-for-plan`（`plan`）：阶段性里程碑与多 PR 协同推进的总台账（供后续 PR 通过 `part of #N` 回链）；
  - `issue-for-review`（`refactor` / `chore`）：Code Review 或架构评审中收敛的遗留改进项与验收清单；
  - `issue-for-bug`（`fix` / `bug`）：缺陷报告、异常堆栈、复现步骤与根因初判；
  - `issue-for-question`（`question`）：技术疑问、Open Question、备选方案对比与待拍板事项。
- **标题与正文默认中文（遵循仓库既有约定）**：若目标仓库默认使用中文协作，标题沿用 Conventional Commits 风格（`feat(<模块>): ...` / `fix(<模块>): ...` / `refactor(<模块>): ...` / `chore(<模块>): ...` / `docs(<模块>): ...`）；若仓库历史明确全英文，按仓库既有风格对齐。
- **来源必须可证明**：正文中的每一个依据、设计来源或关联提交必须给出可验证链接（PR 链接、merge SHA 或 permalink），严禁推测或编造无来源结论。
- **严禁使用任何 emoji**：所有 PR / Issue 的标题与正文严禁包含任何 emoji 图标字符，保持工业级纯文本简洁规范。
- **正文最头部强制附带元数据表格**：任何新创建的 PR / Issue 正文第一屏必须是 Markdown 表格，清晰标注类型、影响范围、兼容性/优先级、上线影响/环境与简要描述，让阅读者一秒把握属性分类。
- **以「为什么改、现状问题、收益与代价」为主线**：拒绝只罗列改动文件流水账让评审者反推意图。正文首节必须讲透现状痛点或缺陷、受哪份设计/规范牵引、换来什么收益及承担什么过渡代价（Trade-off）；若有需要评审者重点把关的并发时序、兼容边界或合入顺序，浓缩为 1–3 个具体确认点。
- **跨仓库引用与 Autolink 防误连规范**：
  - **严禁使用裸 `#<number>` 引用跨仓对象**：在文本或链接文字中出现裸露的 `#<number>`（例如写成「设计文档 PR #169」或 `[docs-repo PR #169](...)` 这种 Markdown 链接写法）时，GitHub 的 Markdown 解析器会将其判定为**当前所属仓库**的 Issue/PR，并在当前仓库同号 Issue 时间线上生成误导性的 mention 通知（`mentioned this issue`），造成噪音污染。
  - **跨仓引用必须写为官方标准格式**：必须使用 `owner/repo#number` 格式（例如 `org/docs-repo#169`），或带该格式的完整 URL。GitHub 会自动渲染为带目标仓图标和状态的卡片标签，且不会触发本仓误关联。
- **关联 Plan Issue 规范**：若当前 PR 是某项任务计划（Plan Issue）的一部分，必须在 PR 正文的「关联项」中注明关联，格式为：本仓写作 `part of #<Plan Issue 编号>`，跨仓写作 `part of <owner/repo>#<编号>`。避免在阶段任务未全部完成前直接使用 `Closes #<Plan Issue>` 误关总计划。
- **不得引用版本库外文件**：不得引用 `.gitignore` 排除的产物或仅存在于本机的临时文件、绝对路径（如 `/Users/...`、`/home/...`）。
- **脱敏与隐私红线**：任何 PR / Issue 标题、正文与提交说明中，严禁出现内部私有看板名称、内部工单编号、明文令牌密钥、未公开内网域名或私人账号标识；一律转义为仓库内可公开访问的 permalink、Issue/PR 引用或客观业务描述。
- **避坑 GraphQL `projectCards`**：若 `gh pr edit` 报 GraphQL `projectCards` 字段废弃错误，改用 REST PATCH 接口更新：
  `gh api -X PATCH repos/<owner>/<repo>/pulls/<number> -f title=... -f body=...`。

## 标准执行流

### 1. 定位仓库与分支

```bash
gh repo view --json nameWithOwner,url,defaultBranchRef
git status -sb
git rev-parse --abbrev-ref HEAD
```

- 仓库名以 `gh repo view` 的 `nameWithOwner` 为准。
- 确认当前工作区干净，无未追踪或未说明的脏改动。

### 2. 检查基线与领先提交

```bash
base_branch="$(gh repo view --json defaultBranchRef -q .defaultBranchRef.name)"
git log --oneline "origin/${base_branch}..HEAD"
```

- 确认当前分支相对基线存在领先提交，且已推送到远端。
- 若尚未推送，须先经用户授权执行 `git push -u origin HEAD`，不得擅自推送。

### 3. 检查是否已有 open PR

```bash
gh pr view --json number,title,url,isDraft,state,headRefName,baseRefName
```

- 若已有 open PR：获取其 URL，根据当前意图更新正文或向用户汇报现状，不重复创建。
- 若无 PR：进入 PR 创建。

### 4. 创建 PR

```bash
gh pr create --base '<base>' --title '<title>' --body '<body>'
```

若用户明确要求 WIP / 草稿模式，增加 `--draft`。

### 5. 创建后回读验收

```bash
gh pr view --json number,title,url,isDraft,state,headRefName,baseRefName
```

必须以创建后 `gh pr view` 回读的真实 URL 与编号为准向用户汇报。
