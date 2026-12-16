# Agent Crop 提示词评测

> 2026-12-17 正式启动。

Agent Crop 通过 hook 把提示词注入给 AI——常驻协议、首轮候选、绑定提示、收尾提示、
提醒话术、情绪文案等等。这些注入会影响 AI 的行为。

**所以我们要评测 Agent Crop 中各项提示词，用评测保证注入的提示词的质量。**

## 为什么做

被评的是**我们自己写、并通过 hook 注入给 AI 的提示词**：它们会改变 AI 的行为，
就要像代码一样有质量门禁。不是评 AI，也不是评人。

原话（2026-12-17）：

> 我们现在正式开始了 agent crop 中各项提示词的评测。做这项工作的原因是当我们
> 通过 hook 把提示词注入给 AI 的时候，我们在影响 AI 的行为，因此我们需要通过
> 评测来保证我们注入的提示词的质量。

## 范围

Agent Crop 中各项提示词。现有清单见：

- [INJECTION-PROMPTS.md](INJECTION-PROMPTS.md)：各注入点、触发条件、期望 AI 做什么
- [TEMPLATES.md](TEMPLATES.md)：可被用户覆盖的注入模板（protocol / start-hint / binding-hint / end-hint / voice）

## 还没定

- 评测方法、指标、样本、基线——待定，定了补这里。
- 当前状态：正式启动，尚未定稿。
