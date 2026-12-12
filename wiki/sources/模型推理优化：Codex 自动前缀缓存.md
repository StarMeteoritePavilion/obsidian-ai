---
title: 模型推理优化：Codex 自动前缀缓存
source: https://www.bilibili.com/video/BV17wN16MEUG
author: 张司机在路上
published: 2026-07-13
ingested: 2026-09-14
updated: 2026-12-12
tags:
  - AI
  - Codex
  - OpenAI
  - Prompt Caching
  - KV Cache
  - 推理优化
  - 模型工程
  - 资料摘要
---

# 模型推理优化：Codex 自动前缀缓存

来源　[[raw/sources/模型工程/推理与服务/揭秘Codex是如何帮你省token的|Codex 的前缀匹配与缓存计量]]

Codex 可以跨请求复用完全匹配的前缀。将新增对话放在稳定的规则和工具定义之后，有助于减少重复预填充。三轮短对话实验中，请求前部依次包含 `instructions`、`tools`、`input` 中的 `developer` 注入和 `user` 项目上下文，随后才是用户对话。权限配置、`AGENTS.md` 或 `environment_context` 越早变化，后续可复用的部分就越少。

## 命中计数与报告粒度

| 短对话 | 输入 Token | 缓存命中 | 未命中 |
| --- | ---: | ---: | ---: |
| 第一轮 | 22,852 | 4,480 | 18,372 |
| 第二轮 | 22,878 | 22,400 | 478 |
| 第三轮 | 22,901 | 22,400 | 501 |

长文本请求的 `cached_tokens` 依次为 22,400、22,912、23,424、23,936，连续三次增加 512。[[raw/sources/模型工程/推理与服务/揭秘Codex是如何帮你省token的#两组缓存命中实验|短对话与长文本的用量记录]]

截至 2026-09-14，OpenAI [Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching) 将缓存内容定义为 KV 张量。完整前缀包括 OpenAI 指令、开发者消息、工具定义和历史对话。GPT-5.5 及更早模型的 `cached_tokens` 向下取整到 128 的倍数。一次增加 512 与按 128 取整相容，两者都不足以推断物理缓存块的大小。

## 分块复用原理

vLLM 的 Automatic Prefix Caching 将提示词按固定大小分块，用上一块哈希和本块 Token 构成查找键，还可纳入适配器标识、多模态输入哈希等条件。从头依次命中的完整块可直接复用 KV Cache，首个不匹配块及后续块重新执行 Prefill。该机制可以解释整块命中的现象，现有公开信息不足以确定 OpenAI 服务端采用的具体数据结构。

## 相关主题

- [[wiki/sources/模型推理优化：KV Cache 与 Prompt Cache 的复用层级]]
- [[wiki/sources/模型推理优化：PagedAttention 分页、前缀共享与驱逐]]
- [[wiki/sources/Codex：请求结构、服务端通信与 Token 计量]]
- [[wiki/sources/大语言模型：Tokenizer、Token ID 与 BPE]]
- [[wiki/sources/模型推理优化：Token 成本、KV Cache 与缓存机制]]
- [[wiki/syntheses/模型推理：从 Token、Latent 到多模态交错思维]]
- [[wiki/syntheses/上下文工程：有限窗口中的信息治理]]
