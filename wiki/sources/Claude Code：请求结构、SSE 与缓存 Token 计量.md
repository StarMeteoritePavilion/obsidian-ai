---
title: Claude Code：请求结构、SSE 与缓存 Token 计量
source: https://www.bilibili.com/video/BV1G2o5BqELx
author: 张司机在路上
published: 2026-04-24
ingested: 2026-09-14
updated: 2026-12-12
tags:
  - AI
  - Claude Code
  - Anthropic
  - SSE
  - Prompt Caching
  - 上下文工程
  - 驾驭工程
  - 应用工程
  - 资料摘要
---

# Claude Code：请求结构、SSE 与缓存 Token 计量

原始资料：[[raw/sources/应用工程/驾驭工程/解密Claude Code和Anthropic后端是如何通信|解密Claude Code和Anthropic后端是如何通信]]

## 核心结论

在一次仅输入 `hello` 的 Claude Code 请求中，三个输入计量项合计 30,986 Token，最终输出 15 Token。绝大部分输入来自 Hook、延迟工具清单、MCP 指南、Skill、`CLAUDE.md`、系统规则、环境信息和工具 Schema。评估 Coding Agent 的上下文和费用时，必须观察完整 API 请求。

## 请求结构

- `messages` 只有一条 `user` 消息，其中包含六个 Content Block。前五块是 `<system-reminder>` 注入，依次承载 SessionStart Hook 附加上下文、延迟工具清单、MCP 指南、Skill 列表和项目 `CLAUDE.md`。最后一块才是 `hello`。
- `hello` Block 标记 `cache_control.type: ephemeral` 和 `ttl: 1h`。这个断点覆盖到 `hello` 块末尾。三个计量字段仅说明普通输入、写入和读取的数量，无法据此把 6 个普通输入 Token 逐个对应到 `hello`。见 [[wiki/sources/Claude Code：cache_control 断点与 20 Block 前缀回溯#三层断点|断点的覆盖范围]]。
- `system` 由四个 Text Block 组成，分别承载计费头、Claude Code 身份、核心行为规则，以及输出、自动记忆和环境说明。
- `tools` 字段包含 10 个完整工具定义，直接占用请求上下文。延迟工具清单只列名称，模型需要时再通过 `ToolSearch` 获取定义。

## SSE 响应

响应通过 SSE 依次发送 `message_start`、`content_block_start`、`ping`、两个 `content_block_delta`、`content_block_stop`、`message_delta` 和 `message_stop`。文本由 Delta 逐块推送。`message_delta` 的 `stop_reason` 为 `end_turn`，表示模型主动结束回复。

## Token 计量

普通输入、缓存写入和缓存读取共同组成输入总量。

$$
6\ \text{input}+14{,}145\ \text{cache creation}+16{,}835\ \text{cache read}=30{,}986
$$

`message_start` 初始记录 4 个输出 Token，`message_delta` 最终更新为 15，输入与最终输出合计为 31,001 Token。按 2026 年 4 月案例费率，缓存读取单价为普通输入的十分之一。Token 总量与按不同单价计算的费用需要分开看。[[raw/sources/应用工程/驾驭工程/解密Claude Code和Anthropic后端是如何通信#一句 `hello` 的 Token 构成|输入与输出计量]]

## 模型与配置

该请求使用 `claude-opus-4-7`，包含 Superpowers Hook、Context7 MCP、Skill 和项目 `CLAUDE.md`。`thinking.type = "adaptive"`，`output_config.effort = "xhigh"`。另一组[[wiki/sources/Claude Code：Thinking 模式、Adaptive 与 Effort#运行时控制|TTL 调试案例]]同样使用 `adaptive`，但档位为 `high`。推理档位、注入内容和工具数量由各次请求决定。

`claude-trace` 和 `cchistory` 可以观察请求及其版本差异，服务端内部缓存实现无法从客户端字段直接推定。

## 关联

- [[wiki/sources/Claude Code：多轮对话的前缀缓存与 Token 成本]]
- [[wiki/sources/Claude Code：WebSearch 子 Agent、服务端搜索与攻击面隔离]]
- [[wiki/sources/Claude Code：ToolSearch 延迟加载与缓存保持]]
- [[wiki/sources/Codex：请求结构、服务端通信与 Token 计量]]
- [[wiki/sources/驾驭工程：Claude Code Agent Runtime 架构拆解]]
- [[wiki/syntheses/上下文工程：有限窗口中的信息治理]]
- [[wiki/syntheses/驾驭工程：模型之外的 Agent Harness]]
