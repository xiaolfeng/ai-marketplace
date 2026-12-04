# design

面向 AI 编码助手的 HTML 视觉与交互设计插件：把 HTML 作为视觉设计媒介，完成高保真交互原型、1920×1080 演示幻灯片、时间轴动效、信息图可视化与多维度设计评审。

| 技能     | 触发词示例                                                   | 说明                                                                 |
| -------- | ------------------------------------------------------------ | -------------------------------------------------------------------- |
| `design` | 「做原型」「PPT」「幻灯片」「动画」「设计风格」「评审」「UI mockup」「导出 MP4/GIF」 | 全流程 HTML 视觉设计技能：三方向视觉初稿先行、品牌核心资产协议、40 种原生风格库、多格式导出与专家评审 |

## 核心能力

- **三方向视觉硬门**：任何新视觉设计任务开工前均先并行产出 3 个差异化真实视觉初稿（秒数轮盘 / 现实参照 / 顶级设计师视角），用户选定后再进入深化执行；
- **事实验证与核心资产协议**：涉及具体产品或品牌时先核验最新事实，再采集真实 logo、产品图、UI 截图与色板并固化为 `brand-spec.md`，杜绝泛化 AI slop；
- **交互原型与设备框**：内置 iOS、Android、macOS、Browser、Design Canvas 与 Cursor 起手组件，支持多屏可交互 App 原型与实时 Tweaks 调参；
- **演示幻灯片与导出链**：默认多文件 1920×1080 独立页 + 自适应 3D 概览墙（`deck_index.html`），支持矢量 PDF 与可编辑 PPTX 导出；
- **时间轴动画与音画交付**：支持 HyperFrames / GSAP / Stage 动画管线，内置分镜语法、运镜规范、6 首场景配乐与 37 个预制 SFX 音效，可导出 60fps MP4 / GIF，并支持解说驱动长视频与可选云端能力（需 `--yes` 或 `DESIGN_CLOUD_OK=1` 显式确认，详见 [SECURITY.md](./skills/design/SECURITY.md)）；
- **专家评审**：支持 5 维度（哲学一致性 / 视觉层级 / 细节执行 / 功能性 / 创新性）量化打分与可执行改进清单。

## 安装

```bash
/plugin marketplace add xiaolfeng/ai-marketplace
/plugin install design@ai-marketplace

# 或安装单个技能
npx skills add xiaolfeng/ai-marketplace --skill design
```

## 可选外部工具依赖

核心 HTML 设计流程零额外依赖，浏览器直接打开即可预览。仅在触发以下导出或校验脚本时，需要对应本地工具或依赖：

- **截图验证 / PDF / PPTX / 视频录制**：Node 18+、`playwright`、`pdf-lib`、`pptxgenjs`、`sharp`、`ffmpeg` / `ffprobe`；
- **Wikimedia 公共领域取图 / 本地校验**：Python 3.10+；
- **可选云能力（TTS 配音 / AI 看片评审）**：需自行配置 `.env`（参考 [`.env.example`](./skills/design/.env.example)）并通过 `--yes` 或 `DESIGN_CLOUD_OK=1` 显式授权。
