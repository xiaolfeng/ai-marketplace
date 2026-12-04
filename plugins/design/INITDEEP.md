<!-- init-deep:synced@ae0bd77 -->

# design 知识库

## 概述

HTML 视觉与交互设计插件（单技能 `design`），覆盖交互原型、设计变体探索、1920×1080 演示幻灯片、时间轴动画（含 BGM/SFX 混音与 MP4/GIF 导出）、信息图可视化与 5 维度设计评审。不适用于生产级 Web App 或需要后端的动态系统。

## 目录结构

```text
design/
├── .claude-plugin/plugin.json
├── README.md
├── INITDEEP.md
└── skills/
    └── design/
        ├── SKILL.md                      # 主路由、核心原则、三方向硬门、工作流与 Gate 协议
        ├── SECURITY.md                   # 网络外发白名单、显式确认门与数据流声明
        ├── .env.example                  # 可选云端 TTS / AI 看片评审环境变量模板
        ├── references/                   # 32 篇按需加载专题手册（风格库、排印、PPT、动画、运镜、评审等）
        ├── scripts/                      # 截图校验、取图、PDF/PPTX 导出、录屏混音、Gate Hook 与可选云脚本（cloud/）
        └── assets/                       # 起手 JSX/HTML 组件、6 首 BGM、37 个 SFX 音效、截图画廊与导演稿样例
```

## 导航指南

| 任务 | 位置 | 说明 |
| --- | --- | --- |
| 入口路由与三方向硬门 | `skills/design/SKILL.md` | 包含任务路由表、核心原则 #0、Fallback 7 阶段流程与 Gate 文件协议 |
| 40 种 HTML 原生风格库 | `skills/design/references/design-styles.md` | 网页 20 种 + PPT 20 种，搭配 `assets/showcases/INDEX.md` |
| 品牌核心资产协议 | `skills/design/references/brand-asset-protocol.md` | 涉及具体品牌/产品时的 5 步硬流程与 `brand-spec.md` 模板 |
| App / iOS 原型守则 | `skills/design/references/app-prototype.md` | 设备框选型、真图诚实性测试与单文件可交互原型骨架 |
| 幻灯片架构与导出 | `skills/design/references/slide-decks.md` · `editable-pptx.md` | 默认多文件 + `assets/deck_index.html` 概览墙，配合 PDF/PPTX 导出脚本 |
| 动画分镜、运镜与音频 | `skills/design/references/storyboard-basics.md` · `camera-language.md` · `audio-design-rules.md` | 动画开工前必读，搭配 `hyperframes-backend.md`、`gsap-recipes.md` 与 `video-export.md` |
| 长解说视频管线 | `skills/design/references/voiceover-pipeline.md` | 解说驱动画面、TTS 实测时间轴与 `assets/narration_stage.jsx` |
| 安全边界与云端开关 | `skills/design/SECURITY.md` | 所有云脚本隔离在 `scripts/cloud/`，须 `--yes` 或 `DESIGN_CLOUD_OK=1` 放行 |

## 约定

- **三方向硬门优先**：任何产出新视觉设计的任务必须先给出 3 个差异化真实视觉初稿供用户选择，并将选择结果或豁免原话落盘到项目目录 `direction-approved.md`；
- **事实验证与真资产**：涉及具体产品或品牌时先联网查证再取官方 logo、产品图与 UI 截图，不以 CSS 剪影或通用色块冒充真实产品；
- **云能力显式隔离**：核心设计、渲染与导出链路 100% 本地执行；`scripts/cloud/` 下的脚本必须经 `--yes` 或 `DESIGN_CLOUD_OK=1` 显式确认，密钥只由使用者本地 `.env` 或环境变量提供；
- **零外部品牌残留**：技能名、标识、环境变量（`DESIGN_CLOUD_OK`）、脚本注释与参考手册统一使用 `design` 命名体系。

## 反模式

- 仅靠文字列表让用户在未见到真实视觉前盲选风格；
- 跳过 `direction-approved.md` 直接渲染长片动画；
- 把本地真实 `.env` 或个人隐私索引文件放入技能目录随仓库分发。

## 调试路径

1. 技能未被客户端发现 → 检查 `skills/design/SKILL.md` frontmatter 的 `name`（须为 `design`）与 `description` 长度（≤1024 字符）；
2. 云端脚本拒绝执行 → 核对是否传入 `--yes` 或设置 `DESIGN_CLOUD_OK=1`，以及对应 API Key 是否配置；
3. PDF/PPTX/录屏脚本缺依赖 → 按 `README.md` 提示在运行环境安装 `playwright`、`pdf-lib`、`pptxgenjs`、`sharp` 或 `ffmpeg`。

## 引用

- [html](../html/INITDEEP.md) — 专注技术架构拓扑图、Excalidraw 手绘白板与 XSU 报告特刊的 HTML 图表/报告套件
