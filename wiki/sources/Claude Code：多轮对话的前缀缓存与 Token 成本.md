---
title: Claude Code：多轮对话的前缀缓存与 Token 成本
source: https://www.bilibili.com/video/BV1KGoyBGEjN
author: 张司机在路上
published: 2026-04-27
ingested: 2026-09-14
updated: 2026-12-12
tags:
  - AI
  - Claude Code
  - Anthropic
  - Prompt Caching
  - Token
  - 上下文工程
  - 驾驭工程
  - 应用工程
  - 资料摘要
---

# Claude Code：多轮对话的前缀缓存与 Token 成本

原始资料：[[raw/sources/应用工程/驾驭工程/解密多轮对话Claude Code如何计算token消耗|解密多轮对话Claude Code如何计算token消耗]]

## 核心结论

Claude Code 每轮仍发送工具定义、系统提示词、项目上下文和完整对话历史，但 Anthropic Prompt Caching 会复用保持不变的前缀。三轮对话示例中，缓存读取量从 0 增至 48,654、48,678 Token，后两轮只新增写入 24、29 Token。因此，多轮成本不能用首轮冷启动成本直接乘以轮数。

## 三轮输入计量

`claude-tap --tap-live` 记录了三个连续请求的 `usage`。

| 请求 | `input_tokens` | `cache_creation_input_tokens` | `cache_read_input_tokens` |
| --- | ---: | ---: | ---: |
| `hello` | 6 | 48,654 | 0 |
| `fine` | 6 | 24 | 48,654 |
| `thank you` | 6 | 29 | 48,678 |

第三轮缓存读取满足 $48{,}678=48{,}654+24$。稳定前缀沿对话历史滚动增长，后续请求只需为新增的 Assistant 回复与用户消息计算并写入缓存。三轮消息数量从一条增至五条，两轮新增缓存合计 53 Token。每轮另计 6 个普通输入 Token，汇总用量无法还原这些 Token 的具体文本。

## 前缀结构与计费

示例请求把 31 个工具定义、三段 System Prompt、Hook、MCP 指南、Skill 列表、`CLAUDE.md` 和对话历史按固定顺序放在用户当前输入之前。缓存按前缀匹配，前部内容和顺序稳定时可以复用，变化位置之后需要重新计算。

2026 年 4 月案例采用的费率为普通输入 `1×`、5 分钟缓存写入 `1.25×`、1 小时缓存写入 `2×`、缓存读取 `0.1×`。按 1 小时写入计算，三轮折算成本为 97,314、约 4,919、约 4,932 个普通输入 Token 价格单位。计算式为普通输入量加两倍写入量，再加读取量的十分之一。命中缓存减少的是重复计算和输入费用，完整历史仍随请求传输。[[raw/sources/应用工程/驾驭工程/解密多轮对话Claude Code如何计算token消耗#缓存读写的价格差异|缓存费率与三轮算例]]

## 配置与计量范围

另一组[[wiki/sources/Claude Code：请求结构、SSE 与缓存 Token 计量|单次 `hello` 请求]]包含 10 个完整工具定义、4 个系统文本块，输入共 30,986 Token。三轮案例包含 31 个工具定义和 3 段系统提示词，首轮缓存写入就有 48,654 Token。模型、项目、工具和计数方式都会影响启动成本。

`claude-tap` 可以记录请求和服务端返回的用量，无法直接观测服务端的存储结构。作者使用的 `claude-trace` 在 Claude Code 2.1.112 上可运行，在 2.1.119 上失效。这一差异只反映追踪工具的兼容性。[Claude Code 安装说明](https://code.claude.com/docs/en/setup#install-with-npm)仍提供安装本机二进制程序的 npm 路径。[[raw/sources/应用工程/驾驭工程/解密多轮对话Claude Code如何计算token消耗#用 claude-tap 对比相邻请求|客户端版本与观测工具]]

## 关联

- [[wiki/sources/Claude Code：请求结构、SSE 与缓存 Token 计量]]
- [[wiki/sources/Claude Code：tool_use、tool_result 与客户端工具闭环]]
- [[wiki/sources/Claude Code：模型、工具、注入与 TTL 的缓存命中边界]]
- [[wiki/sources/Claude Code：cache_control 断点与 20 Block 前缀回溯]]
- [[wiki/sources/Claude Code：第三方 API 的 cch 缓存失效与 Attribution Header]]
- [[wiki/sources/模型推理优化：KV Cache 与 Prompt Cache 的复用层级]]
- [[wiki/sources/Claude Code：ToolSearch 延迟加载与缓存保持]]
- [[wiki/sources/模型推理优化：Codex 自动前缀缓存]]
- [[wiki/syntheses/上下文工程：有限窗口中的信息治理]]
- [[wiki/syntheses/驾驭工程：模型之外的 Agent Harness]]
