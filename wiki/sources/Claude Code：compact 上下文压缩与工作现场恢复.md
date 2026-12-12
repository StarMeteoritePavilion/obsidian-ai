---
title: Claude Code：/compact 上下文压缩与工作现场恢复
source: https://www.bilibili.com/video/BV1JWEg6GEuv
author: 张司机在路上
published: 2026-06-08
ingested: 2026-09-14
updated: 2026-12-12
tags:
  - AI
  - Claude Code
  - Anthropic
  - Compaction
  - 上下文压缩
  - Prompt Engineering
  - Context Engineering
  - 驾驭工程
  - 应用工程
  - 资料摘要
---

# Claude Code：/compact 上下文压缩与工作现场恢复

原始资料：[[raw/sources/应用工程/驾驭工程/compact之后Claude Code的上下文发生了什么变化？|/compact之后Claude Code的上下文发生了什么变化？]]

## 核心结论

Claude Code（`cc_version=2.1.140.4c8`）的 `/compact` 用结构化摘要替换早期历史，保留近期消息及其工具调用配对，再附加继续工作所需的文件、计划和 Skill。摘要负责缩减历史，原始消息和附件负责恢复容易丢失的细节。

## 总结请求

`whateat` Python CLI 任务累积了 87 条消息，接近十万 Token。第 63 轮请求在消息末尾追加以 `CRITICAL` 开头的 `user` 消息，把 `max_tokens` 从 64,000 调整为 20,000。[[raw/sources/应用工程/驾驭工程/compact之后Claude Code的上下文发生了什么变化？#从 87 条消息开始的压缩案例|请求规模]]

模板三次禁止工具调用，要求先输出 `<analysis>`、再输出 `<summary>`，客户端只把后者放回上下文。摘要依次记录请求意图、技术概念、文件代码、错误修复、问题解决、全部用户消息、待办、当前工作和下一步。[[raw/sources/应用工程/驾驭工程/compact之后Claude Code的上下文发生了什么变化？#九节交接模板|摘要结构]]

第六节列出所有非工具结果的用户消息，其中安全相关指令与约束要求逐字保留。若有下一步，第九节还需直接引用最近的相关用户请求。其余用户消息只要求列出，模板未要求全量逐字复制。[[raw/sources/应用工程/驾驭工程/compact之后Claude Code的上下文发生了什么变化？#原样保留关键用户表述|引用要求]]

## 工作现场恢复

第 64 轮请求沿用原有 System Prompt，`messages` 从 87 条缩减到 4 条，每条可含多个 Content Block。压缩后的历史少于一万 Token。项目 `CLAUDE.md`、MCP Server Instructions、SessionStart Hook 与最后一条用户消息等运行上下文仍然可用。[[raw/sources/应用工程/驾驭工程/compact之后Claude Code的上下文发生了什么变化？#压缩后的请求怎样重建上下文|请求重组]]

- **Summary** 概括较早历史。
- **MessagesToKeep** 保留近期消息，确保 `tool_use` 与 `tool_result` 成对出现。
- **Attachments** 通过 `fileAttachments`、`planAttachment` 和 `skillAttachment` 等路径恢复工作材料。该版本案例最多附加 5 个近期文件，每个最多 5,000 Token。[[raw/sources/应用工程/驾驭工程/compact之后Claude Code的上下文发生了什么变化？#近期消息与文件不是简单截取|工具配对与文件上限]]

附件可能与摘要重复，因而实际节省的 Token 取决于恢复材料的数量和长度。上述消息数与文件上限适用于该案例。

## 关联

- [[wiki/sources/Claude Code：ToolSearch 延迟加载与缓存保持]]
- [[wiki/sources/Claude Code：权限规则、Permission Mode 与本地放行]]
- [[wiki/sources/Claude Code：Skill 渐进式披露与第三方执行边界]]
- [[wiki/sources/上下文工程：第五期 上下文工程压缩]]
- [[wiki/sources/驾驭工程：Claude Code Agent Runtime 架构拆解]]
- [[wiki/syntheses/上下文工程：有限窗口中的信息治理]]
- [[wiki/syntheses/驾驭工程：模型之外的 Agent Harness]]
