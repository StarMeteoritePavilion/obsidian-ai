---
title: Codex：请求结构、服务端通信与 Token 计量
source: https://www.bilibili.com/video/BV1VJ7j6jE4L
author: 张司机在路上
published: 2026-06-26
ingested: 2026-09-13
updated: 2026-12-12
tags:
  - AI
  - Codex
  - OpenAI
  - Responses API
  - 上下文工程
  - 驾驭工程
  - 应用工程
  - 资料摘要
---

# Codex：请求结构、服务端通信与 Token 计量

原始资料：[[raw/sources/应用工程/驾驭工程/解密Codex命令行和OpenAI服务器后端如何通信|解密Codex命令行和OpenAI服务器后端如何通信]]

## 核心结论

一次只输入 `hello` 的 Codex 请求共消耗 14,708 Token。其中用户问题占 1 Token，系统规则、运行时注入、项目上下文和工具定义约占 14,693 Token，输出占 14 Token。Agent 成本必须以完整请求为单位，不能只计算用户输入。

## 请求与响应

请求主体由 `instructions`、`input` 和 `tools` 构成，按内容可分为四块。[[raw/sources/应用工程/驾驭工程/解密Codex命令行和OpenAI服务器后端如何通信#请求中的四块上下文|请求字段]]

| 字段或消息 | 内容 |
| --- | --- |
| `instructions` | 基础行为、任务推进和沟通规则 |
| `input` 中的 `developer` | 权限、协作模式、Skill 与插件清单 |
| `input` 中的 `user` | `AGENTS.md`、环境上下文、对话历史和当前问题 |
| `tools` | 模型可调用的工具与参数 Schema |

工具数随运行环境变化。此次请求汇总列出 16 个工具，结构示意列出 14 个定义。估算输入成本时以实际发送的 Schema 和 `usage` 为准。

GPT-5.5 请求使用 `reasoning.effort = "high"`、`store = false` 和 `prompt_cache_key`。提交 d1209bd 的 [Codex 请求构造代码](https://github.com/openai/codex/blob/d1209bddfce79e8f6cafd7f9212a2df6915aec5d/codex-rs/core/src/client.rs#L809-L825) 根据提供方是否为 Azure Responses 端点设置 `store`。[增量传输](https://github.com/openai/codex/blob/d1209bddfce79e8f6cafd7f9212a2df6915aec5d/codex-rs/core/src/client.rs#L1046-L1129) 另查上一响应 ID、请求参数及输入前缀。因此不能仅凭 `store` 判断传输方式。

## Token 用量与计费

`output` 可包含 `message`、`function_call` 等项。示例的 `usage` 中，`input_tokens = 14,694` 已包含 `cached_tokens = 2,432`，加上 14 个输出 Token 得到总量 14,708。该响应没有单列缓存写入。2026-11-03 的 [OpenAI Python SDK 类型](https://github.com/openai/openai-python/blob/5f717b537b7c230e2a38d0cebb0d5ccc8f97d00b/src/openai/types/responses/response_usage.py#L18-L30) 已定义 `cache_write_tokens`，字段是否实际返回、是否另行计费由服务版本和计费条款决定。[[raw/sources/应用工程/驾驭工程/解密Codex命令行和OpenAI服务器后端如何通信#响应的内容与 Token 用量|用量分项]]

以下为 2026 年 6 月案例的历史报价，单位为美元／百万 Token。Claude Code 支持显式设置缓存断点，Codex 示例由服务自动管理前缀缓存。[[raw/sources/应用工程/驾驭工程/解密Codex命令行和OpenAI服务器后端如何通信#两种缓存产品取向|价格和缓存方式]]

| 模型与上下文档位 | 输入 | 一小时缓存写入 | 缓存读取 | 输出 |
| --- | ---: | ---: | ---: | ---: |
| Claude Opus 4.8 | 5 | 10 | 0.5 | 25 |
| GPT-5.5 短上下文 | 5 | 未单列 | 0.5 | 30 |
| GPT-5.5 长上下文（>272K Token） | 10 | 未单列 | 1 | 45 |

## 关联

- [[wiki/sources/Claude Code：请求结构、SSE 与缓存 Token 计量]]
- [[wiki/sources/Codex：禁用 WebSocket 解决重复重连]]
- [[wiki/sources/大语言模型：Tokenizer、Token ID 与 BPE]]
- [[wiki/sources/模型推理优化：Codex 自动前缀缓存]]
- [[wiki/syntheses/上下文工程：有限窗口中的信息治理]]
- [[wiki/syntheses/驾驭工程：模型之外的 Agent Harness]]
