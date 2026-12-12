---
title: Claude Code：模型、工具、注入与 TTL 的缓存命中边界
source: https://www.bilibili.com/video/BV1ZQ5u6bEJ7
author: 张司机在路上
published: 2026-05-12
ingested: 2026-09-14
updated: 2026-12-12
tags:
  - AI
  - Claude Code
  - Anthropic
  - Prompt Caching
  - KV Cache
  - Token
  - 上下文工程
  - 驾驭工程
  - 应用工程
  - 资料摘要
---

# Claude Code：模型、工具、注入与 TTL 的缓存命中边界

原始资料：[[raw/sources/应用工程/驾驭工程/教你最大化Claude Code缓存命中来节省token|教你最大化Claude Code缓存命中来节省token]]

## 核心结论

前缀缓存按 `tools → system → messages` 的顺序匹配。在同一缓存范围和有效期内，变化越靠前，可复用的内容通常越少。实际成本还取决于前缀长度、缓存状态及后续请求数量。[[raw/sources/应用工程/驾驭工程/教你最大化Claude Code缓存命中来节省token#稳定前缀的实践原则|前缀稳定性]]

## 四类失效因素

1. **模型切换**会改变生成 Key／Value Tensor 的架构或权重。Opus 累积的十万个 Token 缓存不能直接供 Sonnet 使用。需要其他模型协助时，可以用独立子 Agent 处理，再把结果交回主会话。2026 年 5 月的示例中，Explore 和 WebSearch 子 Agent 使用 Haiku，实际路由取决于配置。[[raw/sources/应用工程/驾驭工程/教你最大化Claude Code缓存命中来节省token#中途切换模型|模型与缓存]]
2. **工具集合变化**可能改写请求最前面的 `tools`。恢复或重载时将新的完整定义加入前缀，会影响后面的缓存断点。支持延迟加载的连接可以保留原前缀。详见 [MCP 与缓存说明](https://code.claude.com/docs/en/prompt-caching#connecting-or-removing-an-mcp-server)。
3. **消息注入内容变化**会从实际插入位置开始影响匹配。示例的 Skill 清单和 `CLAUDE.md` 分别位于 `block[2]` 和 `block[3]`。按[项目记忆说明](https://code.claude.com/docs/en/memory#how-claude-md-files-load)和 [Skill 更新说明](https://code.claude.com/docs/en/skills#live-change-detection)，根目录规则可在压缩后重读，子目录规则可按需加载，受监视的 Skill 目录可在会话内更新。
4. **TTL 到期**后需要重新写入，命中则会重置计时。按[缓存有效期说明](https://code.claude.com/docs/en/prompt-caching#cache-lifetime)，订阅额度内的主会话与 API Key 请求可能分别采用一小时和五分钟。2026 年 5 月案例用 `ENABLE_PROMPT_CACHING_1H=1` 申请一小时，实际默认值和可配置项取决于版本、渠道与请求类型。

按案例费率，缓存读取为普通输入价格的 `0.1×`，五分钟缓存写入为 `1.25×`，一小时缓存写入为 `2×`。只有额外的缓存命中节省足够多的重写成本时，延长 TTL 才能降低总费用。[[raw/sources/应用工程/驾驭工程/教你最大化Claude Code缓存命中来节省token#请求间隔超过五分钟|有效期与写入成本]]

## 延迟加载与工具变更

ToolSearch 从延迟工具目录按需取得定义。在支持 `defer_loading` 与 `tool_reference` 的协议中，新增的延迟定义不参与原前缀的哈希，引用追加到历史末尾。判断中途接入 MCP 是否影响缓存，要看网关和模型是否支持这套协议，以及客户端是否改写了已缓存的工具定义。

## 第三方代理中的 Attribution Header

Claude Code 2.1.119 在第一个系统块加入 `x-anthropic-billing-header`。其中 `cch` 在同一会话的三轮请求中依次为 `97bd6`、`24c2d`、`ead88`。第三方代理若逐字匹配完整的 System Prompt，位于其后的三个断点都会失配。具体影响取决于代理对归因信息的处理方式。[[wiki/sources/Claude Code：第三方 API 的 cch 缓存失效与 Attribution Header|归因信息与缓存失效]]

## 关联

- [[wiki/sources/Claude Code：多轮对话的前缀缓存与 Token 成本]]
- [[wiki/sources/模型推理优化：KV Cache 与 Prompt Cache 的复用层级]]
- [[wiki/sources/Claude Code：ToolSearch 延迟加载与缓存保持]]
- [[wiki/sources/Claude Code：请求结构、SSE 与缓存 Token 计量]]
- [[wiki/sources/模型推理优化：Token 成本、KV Cache 与缓存机制]]
- [[wiki/syntheses/上下文工程：有限窗口中的信息治理]]
- [[wiki/syntheses/驾驭工程：模型之外的 Agent Harness]]
