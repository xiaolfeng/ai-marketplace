---
name: issue-for-question
description: >
  创建用于技术疑问、Open Question、方案分歧或边界澄清的 GitHub Issue。
  提炼存疑背景、核心分歧（方案 A vs B）与待拍板事项，创建高质量讨论 Issue。
  当用户说「创建疑问 Issue」「提 question issue」「技术讨论 issue」「提出疑问」「open question」「issue-for-question」时使用。
compatibility: 需要 GitHub CLI (gh) 与 git。
---

# issue-for-question · 创建技术疑问与讨论 Issue

面向技术方案分歧、未收敛的架构疑问、第三方行为不确定或跨模块边界澄清创建 GitHub Issue。本技能专注于在 GitHub 端将开放问题（Open Question）收敛为结构清晰、权衡明确的技术讨论工单，推进团队共识达成。

## 前置条件

- 本机 `gh` 已完成鉴权（`gh auth status`），且对目标仓库具备对应权限。
- 创建 Issue 前先阅读共享基线与工程门禁：[`../_shared/github-pr-base.md`](../_shared/github-pr-base.md) 与 [`../_shared/engineering-gates.md`](../_shared/engineering-gates.md)。严禁提及内部私有看板及敏感编号。
- 严禁包含任何 emoji 图标字符。

## 疑问与讨论三大原则

1. **问题聚焦**：点明具体存疑点或争议技术点，避免泛泛而谈的宽泛发问。
2. **方案并列呈现**：若已有候选思路，客观并列方案 A 与方案 B 的优缺点与代价，不预设结论。
3. **决策条件明确**：清晰写出需要哪些事实支撑或谁来拍板即可定稿。

## 核心流程

1. 核对目标仓库：通过 `gh repo view --json nameWithOwner` 确认当前仓库。
2. 梳理疑问与分歧：提炼发生背景、待澄清的核心问题及已知方案候选。
3. 起草 Issue 正文：
   - 标题格式推荐：`question(<模块>): 疑问或待讨论主题简述`。
   - 正文最头部强制附带元数据表格，严禁使用任何 emoji：

```markdown
| 属性 | 说明 |
| ---- | ---- |
| Issue 类型 | 技术疑问与讨论 (question) |
| 涉及模块 | <讨论涉及的架构模块、契约或组件> |
| 决策紧迫度 | <需即时拍板 (阻碍当前工作) / 阶段讨论 / 长期演进> |
| 简要描述 | <一句话点透存疑的核心分歧或开放问题> |

## 疑问背景

<说明是在哪个场景、PR 推进或方案设计中遇到该疑问，附代码位置或设计文档链接>

## 核心争点与方案候选

- 争点 1：<具体分歧或未知技术细节>
- 候选方案 A：<做法及利弊>
- 候选方案 B：<做法及利弊>

## 待明确事项

- [ ] <需要确认的契约边界或技术决策 1>
- [ ] <需要决定的责任归属或下一步行动 2>
```

4. 执行创建与回读：

   ```bash
   gh issue create --title '<title>' --body '<body>'
   ```

   创建后通过 `gh issue view <number> --json number,title,url` 回读确认真实链接。

## 完成标准

- 成功创建疑问/讨论 Issue，获取已回读确认的真实可访问 URL。
- 正文最头部带有规范的元数据表格，分歧点与决策紧迫度清晰。
- 严禁包含任何 emoji 图标字符。
- 无私有信息泄漏，无死链接，跨仓引用符合 `owner/repo#number` 规范。
- 向用户报告 Issue URL、标题与核心讨论点。
