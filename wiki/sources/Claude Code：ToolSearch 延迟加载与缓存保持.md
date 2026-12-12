---
title: Claude Code：ToolSearch 延迟加载与缓存保持
source: https://www.bilibili.com/video/BV1Bd7X64EeF
author: 张司机在路上
published: 2026-06-03
ingested: 2026-09-14
updated: 2026-12-12
tags:
  - AI
  - Claude Code
  - Anthropic
  - ToolSearch
  - Deferred Tools
  - Prompt Caching
  - MCP
  - 上下文工程
  - 驾驭工程
  - 应用工程
  - 资料摘要
---

# Claude Code：ToolSearch 延迟加载与缓存保持

原始资料：[[raw/sources/应用工程/驾驭工程/Claude Code如何利用ToolSearch调用任意多个工具|Claude Code如何利用ToolSearch调用任意多个工具]]

## 核心结论

在支持延迟加载的配置下，ToolSearch 将工具发现与工具使用拆成两轮。System Prompt 先列出 Deferred Tool 名称，模型需要某项能力时用 `select:<tool_name>` 请求完整定义。下一轮再通过带 `defer_loading: true` 的工具定义和 `tool_reference` 让模型正式调用。初始上下文由此省去未使用工具的完整定义。

## 调用链路

以 `AskUserQuestion` 为例，首轮请求的 `tools` 数组含 10 个完整定义，System Prompt 另列 23 个只有名称的 Deferred Tools。模型先向 ToolSearch 提交以下参数。

```json
{
  "query": "select:AskUserQuestion",
  "max_results": 1
}
```

下一轮 `tools` 增加完整的 `AskUserQuestion`，对话末尾增加 `{"type":"tool_reference","tool_name":"AskUserQuestion"}`。模型得到 Schema 后才发起真正的询问工具调用。ToolSearch 因而多一次往返，但只为当前需要的工具支付完整定义成本。

## 缓存保持

在支持该协议的服务端，带 `defer_loading: true` 的工具不参与原有 Cache 前缀 Hash，`tool_reference` 则追加在历史末尾并由服务端展开。原有的 `tools → system → messages` 前缀保持稳定，在模型、有效期等其他条件满足时仍能命中。[[raw/sources/应用工程/驾驭工程/Claude Code如何利用ToolSearch调用任意多个工具#动态增加工具为什么没有破坏缓存|缓存前缀]]

按 [Claude Code 网关文档](https://code.claude.com/docs/en/mcp#tool-search-through-a-gateway)，v2.1.304 之前的客户端在第三方网关后默认关闭 Tool Search，从 v2.1.304 起默认开启。实际可用性仍取决于模型是否支持，以及网关能否转发相应协议字段。

## 上下文成本与工具选择准确率

[Anthropic 工程文章](https://www.anthropic.com/engineering/advanced-tool-use)的五服务器示例含 58 个工具，定义约占 55K Token。总上下文示例从约 77K 降到 8.7K，按 `1 − 8.7 ÷ 77` 计算降幅约 88.7%。文章另报降幅 85%，未说明该数值的计算依据。见 [[raw/sources/应用工程/驾驭工程/Claude Code如何利用ToolSearch调用任意多个工具#Anthropic 给出的 Token 对照|数值与分母]]。

同一 MCP 评估中，Opus 4 的工具选择准确率从 49% 提升到 74%，Opus 4.5 从 79.5% 提升到 88.1%。这些数字来自对应文章的配置，不能外推为其他模型和工具库的固定收益。

## 关联

- [[wiki/sources/Claude Code：compact 上下文压缩与工作现场恢复|Claude Code：/compact 上下文压缩与工作现场恢复]]
- [[wiki/sources/Claude Code：Skill 渐进式披露与第三方执行边界]]
- [[wiki/sources/Claude Code：请求结构、SSE 与缓存 Token 计量]]
- [[wiki/sources/Claude Code：模型、工具、注入与 TTL 的缓存命中边界]]
- [[wiki/sources/Claude Code：WebSearch 子 Agent、服务端搜索与攻击面隔离]]
- [[wiki/sources/Codex：请求结构、服务端通信与 Token 计量]]
- [[wiki/syntheses/上下文工程：有限窗口中的信息治理]]
- [[wiki/syntheses/驾驭工程：模型之外的 Agent Harness]]
