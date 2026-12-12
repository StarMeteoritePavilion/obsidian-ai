---
title: 提示词工程：第六期 Anthropic 工程规范
source: https://www.bilibili.com/video/BV1ijTR6vENm
author: 晴天AI实战
published: 2026-07-06
ingested: 2026-07-15
updated: 2026-12-12
tags:
- AI
- 提示词工程
- 应用工程
- 资料摘要
---

# 提示词工程：第六期 Anthropic 工程规范

原始资料　[[raw/sources/应用工程/提示词工程/第六期：Anthropic 工程规范|第六期：Anthropic 工程规范]]

## 核心结论

生产提示要让模型分清稳定规则、当前输入、引用资料与输出要求。面对长文档，先定位与问题相关的原句，再依据证据回答，可以让读者检查结论来自哪里。

## 六项规范

1. **分隔内容。** 用 XML 标签标明指令、文档和示例的边界。
2. **复用规则。** 在 Claude Messages API 的 `system` 参数中设置角色、语气和全局约束。无状态调用仍需传入所需规则，缓存能否复用取决于前缀等条件。
3. **组织长文档。** 将长资料放在前面，把问题放在末尾。先提取相关引文，再依据引文生成答案。
4. **分配推理预算。** 在支持[[raw/sources/应用工程/提示词工程/第六期：Anthropic 工程规范#adaptive 思考|自适应思考]]的型号上，让模型按任务需要调整投入。
5. **先读后答。** 任务涉及文件或代码时，先读取对应内容。证据不足时明确指出缺失的信息。
6. **明确输出。** [[raw/sources/应用工程/提示词工程/第六期：Anthropic 工程规范#输出控制：正向指令优于负向禁止|直接描述期望行为]]，并补充必要禁令。需要固定格式时使用结构化输出，在目标任务上评估效果。

## Claude API 版本条件

按 [Anthropic 2026-07-01 迁移记录](https://github.com/anthropics/skills/blob/9d2f1ae187231d8199c64b5b762e1bdf2244733d/skills/claude-api/SKILL.md#L43)，Opus 4.6 与 Sonnet 4.6 仍接受已弃用的手动 `budget_tokens`，Opus 4.7 和 4.8 则返回 HTTP 400。

在 Opus 4.6 和 Sonnet 4.6 上，用末尾的 `assistant` 消息[预填回复开头](https://github.com/anthropics/skills/blob/9d2f1ae187231d8199c64b5b762e1bdf2244733d/skills/claude-api/shared/model-migration.md#L123-L129)也会返回 HTTP 400。这里的预填指指定回复的起始文字，推理服务中的 Prefill 则指处理输入序列的计算阶段。

## 相关主题

- [[wiki/sources/提示词工程：第五期 知识增强与工具调用]]
- [[wiki/syntheses/提示词工程：从单轮指令到生产规范]]
