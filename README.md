# 筱锋のAI插件库

> 面向 AI 编码助手的开源插件库 —— 一份插件，多端可用。

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

本仓库收录为 AI 编码助手（Claude Code、Codex、Cursor 等）打造的 Skills 与 Plugins。
所有插件以 [Agent Skills](https://agentskills.io/specification) 规范编写，以 Claude marketplace 格式作为单一清单源，
因此可以被以下三条通道直接消费，无需任何转换：

| 客户端 / 工具                         | 安装命令                                           |
| ------------------------------------- | -------------------------------------------------- |
| Claude Code                           | `/plugin marketplace add xiaolfeng/ai-marketplace` |
| 任意支持 Agent Skills 的 agent（78+） | `npx skills add xiaolfeng/ai-marketplace`          |
| Claude Code / Cursor 插件安装器       | `npx plugins add xiaolfeng/ai-marketplace`         |

## ✨ 特性

- **一次编写，多端运行** — 技能层遵循开放的 SKILL.md 规范，Claude Code、Codex、Cursor、GitHub Copilot、Gemini CLI、Windsurf 等主流工具通用
- **单一事实源** — 仅维护一份 `.claude-plugin/marketplace.json`，Cursor 清单由脚本导出并随仓库分发
- **开放打包标准** — 插件结构与 [Agent Plugins 1.0](https://agent-plugins.org) 保持兼容
- **安全优先** — 插件不内嵌任何密钥；发布前经过 `claude plugin validate` 校验

## 📁 目录结构

```text
ai-marketplace/
├── AGENTS.md                    # 每次工作适用的简短入口
├── INITDEEP.md                  # 项目目录导航与按需阅读索引
├── .claude-plugin/
│   └── marketplace.json        # 市场清单（唯一手写的索引）
├── plugins/                    # 插件源码
│   └── <plugin-name>/
│       ├── .claude-plugin/
│       │   └── plugin.json     # 插件 manifest
│       └── skills/<skill>/SKILL.md
├── dist/cursor/                # 导出的 Cursor 市场清单（随仓库分发）
└── docs/                       # 项目文档
```

## 🧩 插件列表

| 插件                                                | 说明                                                                                                                                                                      | 版本  |
| --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----- |
| [git-manage](./plugins/git-manage/)                 | Git 工作流管理：分析 diff 生成规范化中文提交信息，scope 统一业务域词表                                                                                                    | 0.0.1 |
| [discovery](./plugins/discovery/)                   | 项目知识库与架构约束：`init-deep` 生成分层 `INITDEEP.md`，`init-arch` 编写架构文件，`AGENTS.md` 只做简短入口                                                              | 0.0.4 |
| [engineering-design](./plugins/engineering-design/) | 工程文档与实施计划管理：`docs/engineering/` 四模式 + 同级 `docs/plan/` 实施计划 + `docs-init` / `docs-adventure-init`（`reader` + `develop`）+ `docs-clean` + `docs-move` | 0.2.0 |
| [research](./plugins/research/)                     | 双模式调研工作流：常规收集对比 + 对抗性辩论终审产出三要素报告                                                                                                             | 0.0.2 |
| [charm](./plugins/charm/)                           | 魅力文学：书面文本去 AI 腔 + 对话语感活人化的双技能人文风格改造                                                                                                           | 0.0.1 |
| [html](./plugins/html/)                             | 系统架构拓扑、Excalidraw 手绘白板与受限 XSU 报告特刊（v2 淡雅主题、三主色切换、架构治理组件与 CustomHtml 增强）                                                           | 0.5.1 |
| [bug](./plugins/bug/)                               | 缺陷工作流：质量缺陷发现、授权范围内的安全审查、按根因落地最小修复                                                                                                        | 0.0.1 |
| [agent-studio](./plugins/agent-studio/)             | 个人全局 Agent 体系构建：分支问答、真实模型选择与用途记录，生成可独立使用的 Agent/Workflow                                                                                | 0.0.2 |
| [replay](./plugins/replay/)                         | 逆向复盘与因果走读：Self/Public 各有 Markdown 与 HTML；HTML 采用受限 XSU 固定渲染，默认离线，Markdown 保持直接写作入口                                                    | 0.3.0 |
| [github-workflow](./plugins/github-workflow/)       | GitHub PR 与 Issue 标准工作流：五类正交 PR（feature / fixbug / refactor / chore / docs）与五类 Issue（feature / plan / review / bug / question），内置五层状态隔离、跨仓防误连与工程门禁 | 0.1.0 |
| [design](./plugins/design/)                         | HTML 视觉与交互设计套件：高保真原型、1920×1080 幻灯片、时间轴动画（MP4/GIF/SFX/BGM）、信息图可视化与专家评审，内置三方向初稿硬门与 40 种原生风格库                         | 0.1.0 |

## ➕ 如何添加插件

1. 在 `plugins/` 下创建插件目录，遵循 [Agent Skills 规范](https://agentskills.io/specification) 编写 `SKILL.md`；
2. 在 `.claude-plugin/marketplace.json` 的 `plugins` 数组中登记条目（名称使用 kebab-case）；
3. 本地验证：

   ```bash
   claude plugin validate .
   npx skills add ./ --list     # 确认技能能被发现
   npm run build                # 同步导出 Cursor 清单
   ```

4. 提交 Pull Request。

### 约定

- 插件与技能命名统一使用 kebab-case；
- 每个 `SKILL.md` 必须包含 `name` 与 `description` 字段（`description` 决定模型的触发匹配，请描述清楚「做什么」与「何时用」）；
- 版本号随每次发布递增——Claude 侧以 version 变化作为更新信号。

## 🔒 安全

- 插件包含 Markdown 指令、声明式配置与可审查的脚本，不主动收集或上传使用数据；
- 若插件需要 API Token 等敏感信息，仅在 manifest 中声明变量名，值由使用者配置；
- 安装前建议审查技能与脚本内容；具体宿主支持、读写范围及运行依赖见各插件 README。

## 📄 License

本项目基于 [MIT License](./LICENSE) 开源。
