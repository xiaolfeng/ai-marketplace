<!-- init-deep:synced@ae0bd77 -->

# 筱锋のAI插件库 · 知识库

## 概述

「筱锋のAI插件库」——面向 AI 编码助手的开源 Skills 与 Plugins 市场。
面向人类读者的说明见 [README.md](./README.md)；插件编写规范见
[docs/engineering/spec/0001-plugin-guidelines.md](./docs/engineering/spec/0001-plugin-guidelines.md)。

### 架构原则

以 Claude marketplace 格式为**唯一手写的清单源**，其他平台的清单一律由脚本导出：
一份 `.claude-plugin/marketplace.json` 同时服务 Claude Code 原生市场、`npx skills add`、
`npx plugins add`、Codex（legacy 兼容读取）与 ZCode 五类消费方；Cursor 清单由
`npm run build` 从源清单生成到 `dist/cursor/`。

## 目录结构

```text
ai-marketplace/
├── .claude-plugin/marketplace.json   # 市场清单（单一事实源）
├── plugins/<plugin-name>/            # 插件源码（manifest 位于各自 .claude-plugin/plugin.json）
├── scripts/build-cursor-manifest.mjs # Cursor 清单导出器（--check 供 CI 校验）
├── scripts/xsu/                      # XSU 编译器、三个预设、独立分发构建与回归测试
├── dist/cursor/                      # Cursor 清单导出产物，随仓库分发（dist/ 其余内容不入库）
├── docs/                             # 工程研发文档（engineering/ 四模式 + MAINTENANCE.md）、实施计划（plan/）+ scope 词表
└── .github/workflows/validate.yml    # CI：三道门校验（validate / 发现检查 / 导出核对）
```

## 导航指南

| 任务                   | 位置                                        | 说明                                               |
| ---------------------- | ------------------------------------------- | -------------------------------------------------- |
| 新增或修改插件         | `plugins/<name>/` + `marketplace.json` 登记 | 缺一不可，版本号两处同步                           |
| 发布前校验             | 三连命令见「常用命令」                      | 本地全绿再提 PR                                    |
| 写工程文档与实施计划   | `docs/engineering/` 四模式 + `docs/plan/`   | 各模式独立四位编号，由 `MAINTENANCE.md` 与技能约束 |
| 查或登记 Scope         | `docs/scope-manage.md`                      | Git 提交与工程文档共用词表                         |
| 提交或协作远端 PR/Issue | `plugins/git-manage/` · `plugins/github-workflow/` | 本地提交/合并/变基与远端 PR/Issue 规范解耦协作     |
| 找某层的目录导航与约定 | 见「引用」段的各级 `INITDEEP.md`            | 按任务读取对应层索引；项目通用约束见根 `AGENTS.md` |

## 模块架构

| 子系统 | 位置                                                 | 职责                                 |
| ------ | ---------------------------------------------------- | ------------------------------------ |
| 清单源 | `.claude-plugin/marketplace.json`                    | 唯一手写的市场索引                   |
| 插件层 | `plugins/<name>/`                                    | 十一个独立插件，互不依赖代码         |
| 导出层 | `scripts/build-cursor-manifest.mjs` → `dist/cursor/` | 源清单字段透传为 Cursor 格式         |
| 渲染层 | `scripts/xsu/` → 三技能内 `scripts/xsu.mjs` | 受限 `.xsu` 编译、组件装配与受控分发 |
| 文档层 | `docs/`（`engineering/` + `plan/`）                  | scope 总账、工程四模式文档与实施计划 |

## 代码地图

| 符号               | 类型 | 位置                                | 作用                                      |
| ------------------ | ---- | ----------------------------------- | ----------------------------------------- |
| `toCursorManifest` | 函数 | `scripts/build-cursor-manifest.mjs` | Claude 条目按白名单字段透传为 Cursor 清单 |
| `compileFile` / `writeHtmlAtomic` | 函数 | `scripts/xsu/compiler.mjs` | 确定性装配、资源保护与原子输出；开发说明见 [`scripts/xsu/README.md`](./scripts/xsu/README.md) |

## 独特风格

- **分发兼容统一清单**：支持新安装平台时优先扩展导出脚本，不新增第二份手写清单；
  Agent Studio 的原生代理生成另有宿主适配契约，见插件目录。
- **受控生成物随分发入库**：让无 Node 环境的消费方也能读到最新清单，
  因此改动清单后必须重新构建并随同提交，否则仓库分发的就是过期数据。
- **XSU 技能内分发例外**：`scripts/xsu/` 是编译器开发源；三个 HTML 技能内的 `scripts/xsu.mjs` 和本地参考副本是构建生成的独立安装资源，随插件入库，禁止手改，由 `npm run build` / `npm run check` 检查漂移。

## 约定

1. 添加插件或更新版本号后，除同步 marketplace.json 条目（含 version）外，
   必须同步更新根 `README.md` 的插件列表（版本取值以 manifest 为准，缺一即门面
   数据脱钩），并运行：`claude plugin validate . && npx skills add . --list &&
npm run build`；
2. 插件命名 kebab-case；SKILL.md 的 `name` 与目录名一致，`description` 写清触发场景且 ≤1024 字符；
3. `skills/` 目录保持单层结构，不使用嵌套分组；
4. 不引入任何运行时依赖；构建脚本保持零依赖 Node（>=18）可执行；
5. 不要把密钥或敏感值写入任何清单文件；
6. 工程文档与实施计划按 `docs/engineering/MAINTENANCE.md` 规范管理：`docs/engineering/{research,design,spec,runbook}` 四模式 + `docs/plan/`（含 `archive/`），各模式独立四位编号（`design`/`spec` 内部走 `draft→rfc→adr` 原位演进），由 engineering-design 插件执行。

## 反模式

- 手工创建或编辑任何非 Claude 格式的平台清单——它们全是导出物；
- 在 `marketplace.json` 之外再维护一份插件索引——单一事实源会立刻失效；
- 把密钥或敏感值写进清单——清单会被全量分发到每个安装者手里。

## 常用命令

```bash
claude plugin validate .    # 门 1：manifest 校验
npx skills add . --list     # 门 2：跨工具技能发现确认
npm run build               # 门 3 准备：重新导出 Cursor 清单到 dist/cursor/
npm run check               # 门 3：CI 用 --check 核对导出物是否漂移
```

## 调试路径

1. CI 红 → 本地依次跑上面四条命令，定位卡在哪道门；
2. 技能未被某个工具识别 → 先查 `name` 与目录名一致性，再查 `skills/` 是否出现嵌套，
   最后查 `description` 是否超 1024 字符（超限会被 ZCode 整体丢弃）;
3. 版本更新后用户收不到 → 核对 plugin.json 与 marketplace.json 两处 version 是否同步递增，
   Claude 看 manifest 版本、ZCode 看市场条目版本；
4. Cursor 清单报漂移 → 说明只改了源清单没重导，跑 `npm run build` 后随代码一并提交。

## 引用

- [discovery](./plugins/discovery/INITDEEP.md) — 目录知识索引与架构约束插件（`init-deep` / `init-arch`）
- [engineering-design](./plugins/engineering-design/INITDEEP.md) — 工程设计文档写作插件
- [git-manage](./plugins/git-manage/INITDEEP.md) — Git 工作流插件
- [research](./plugins/research/INITDEEP.md) — 双模式调研插件：常规收集对比 + 对抗性辩论终审
- [charm](./plugins/charm/INITDEEP.md) — 魅力文学插件：书面去 AI 腔 + 对话口语感人味化
- [html](./plugins/html/INITDEEP.md) — HTML 视觉、图表与报告套件插件：系统架构全景拓扑图、Excalidraw 手绘白板图表与 `editorial-report` 报告特刊
- [bug](./plugins/bug/INITDEEP.md) — 缺陷工作流插件：质量缺陷发现、授权范围内的安全审查、按根因修复
- [agent-studio](./plugins/agent-studio/INITDEEP.md) — 个人全局 Agent/Workflow 构建、分支问答与模型用途记录
- [replay](./plugins/replay/INITDEEP.md) — 逆向复盘与因果走读插件：自己看的 `replay-md` / `replay-html` 与对外发布的 `replay-post-md` / `replay-post-html`
- [github-workflow](./plugins/github-workflow/INITDEEP.md) — GitHub PR 与 Issue 标准工作流插件：五类正交 PR（`feature` / `fixbug` / `refactor` / `chore` / `docs`）与五类 Issue（`feature` / `plan` / `review` / `bug` / `question`）
- [design](./plugins/design/INITDEEP.md) — HTML 视觉与交互设计插件：高保真原型、1920×1080 演示幻灯片、时间轴动画（含 BGM/SFX 与 MP4/GIF 导出）、信息图可视化与专家评审
- [docs](./docs/INITDEEP.md) — 文档中心：编号、Scope 词表与流转规则
