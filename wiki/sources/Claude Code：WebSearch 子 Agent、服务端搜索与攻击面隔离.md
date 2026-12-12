---
title: Claude Code：WebSearch 子 Agent、服务端搜索与攻击面隔离
source: https://www.bilibili.com/video/BV1CgRzBnEvM
author: 张司机在路上
published: 2026-05-05
ingested: 2026-09-14
updated: 2026-12-12
tags:
  - AI
  - Claude Code
  - Anthropic
  - WebSearch
  - Server Tools
  - Subagent
  - Prompt Injection
  - Brave
  - 上下文工程
  - 驾驭工程
  - 应用工程
  - 资料摘要
---

# Claude Code：WebSearch 子 Agent、服务端搜索与攻击面隔离

原始资料：[[raw/sources/应用工程/驾驭工程/揭秘在Claude Code里WebSearch是如何搜索网页的|揭秘在Claude Code里WebSearch是如何搜索网页的]]

## 核心结论

Claude Code 查询伦敦天气的案例涉及三次 API 请求、两个模型。Opus 4.7 先决定搜索，Haiku 4.5 在只有 `web_search` 的独立上下文中执行服务器端搜索并压缩结果，Opus 4.7 再根据 10 条链接和摘要生成最终回答。约 30 KB 的 `encrypted_content` 没有进入主 Agent，上下文与可执行工具边界因此同时收窄。

## 三次请求

1. **主 Agent 决策**　Opus 4.7 收到用户问题和 28 个工具定义，返回名为 `WebSearch` 的 `tool_use`，`stop_reason` 也为 `tool_use`。这一轮只生成搜索参数。
2. **子 Agent 搜索**　Claude Code 另开 Haiku 4.5 对话，只提供类型为 `web_search_20250305` 的 `web_search`。响应先返回 `server_tool_use`，ID 以 `srvtoolu_` 开头，再返回 `web_search_tool_result`、10 条结果、约 30 KB `encrypted_content` 和天气摘要。`server_tool_use.web_search_requests` 为 1。
3. **主 Agent 回答**　第三次请求切回 Opus 4.7。主 Agent 只接收 10 条 URL 与标题，以及 Haiku 的英文摘要，不接收搜索结果中的加密内容，再据此生成最终回复。

“单次 API 调用内自动搜索”指第二次请求内的服务端搜索。主 Agent 的决策和回答各占一次额外调用。[[raw/sources/应用工程/驾驭工程/揭秘在Claude Code里WebSearch是如何搜索网页的#第三次请求：Opus 生成最终回答|主上下文的输入]]

## 隔离与安全边界

- **上下文隔离**　搜索原始结果与加密内容留在 Haiku 子上下文，主 Agent 只获得链接和摘要，避免中间材料挤占主上下文。
- **攻击面隔离**　主 Agent 的工具包含 `Bash`、`Edit` 和 `Write`，Haiku 只有 `web_search`。网页中的 Prompt Injection 即使影响子 Agent，也不能直接调用本地文件和命令工具。剩余风险是误导性文字继续影响主 Agent。

主 Agent 在执行后续动作前仍需验证搜索结论，并独立检查工具权限。[[raw/sources/应用工程/驾驭工程/揭秘在Claude Code里WebSearch是如何搜索网页的#为什么使用 Haiku 子 Agent|上下文与工具范围]]

## 加密内容与计费

客户端可读取 URL、标题和引用，无法直接解读服务端返回的 `encrypted_content`。作者认为这种设计允许模型使用正文作答，同时限制客户端直接获取网页全文。作者将底层搜索服务归于 Brave，响应字段本身只显示 Anthropic 的接口，不能确定供应商及结算关系。[[raw/sources/应用工程/驾驭工程/揭秘在Claude Code里WebSearch是如何搜索网页的#第二次请求：Haiku 执行服务器端搜索|搜索结果结构]]

2026 年 5 月案例采用的 Claude API 费率为每 1,000 次 WebSearch 10 美元，另收标准 Token 费用。通过 Anthropic 接口调用时无需另行提供 Brave API Key。作为对照，作者使用 OpenClaw 的 Brave Search API 时需要自行配置并支付搜索费用。[[raw/sources/应用工程/驾驭工程/揭秘在Claude Code里WebSearch是如何搜索网页的#WebSearch 的独立计费|计费单位]]

模型组合、工具数量、请求轮数与返回大小均取决于当时的客户端配置，客户端记录只能反映可见请求和响应。

## 关联

- [[wiki/sources/Claude Code：tool_use、tool_result 与客户端工具闭环]]
- [[wiki/sources/Claude Code：cache_control 断点与 20 Block 前缀回溯]]
- [[wiki/sources/Claude Code：请求结构、SSE 与缓存 Token 计量]]
- [[wiki/sources/Claude Code：多轮对话的前缀缓存与 Token 成本]]
- [[wiki/sources/Claude Code：模型、工具、注入与 TTL 的缓存命中边界]]
- [[wiki/sources/Claude Code：ToolSearch 延迟加载与缓存保持]]
- [[wiki/syntheses/上下文工程：有限窗口中的信息治理]]
- [[wiki/syntheses/驾驭工程：模型之外的 Agent Harness]]
