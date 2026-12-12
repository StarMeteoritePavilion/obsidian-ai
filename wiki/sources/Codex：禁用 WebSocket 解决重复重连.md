---
title: Codex：禁用 WebSocket 解决重复重连
source: https://www.bilibili.com/video/BV1ASjx6XEcu
author: 张司机在路上
published: 2026-06-21
ingested: 2026-09-13
updated: 2026-12-12
tags:
  - AI
  - Codex
  - WebSocket
  - 驾驭工程
  - 应用工程
  - 资料摘要
---

# Codex：禁用 WebSocket 解决重复重连

原始资料：[[raw/sources/应用工程/驾驭工程/如何修复Codex总是重新连接Reconnecting|如何修复Codex总是重新连接Reconnecting]]

## 核心结论

当普通 HTTPS 请求可用、WebSocket 链路却受代理、VPN 或防火墙影响时，Codex 可能在回答前连续显示 `Reconnecting`。确认重连源于 WebSocket 不稳定后，可在用户级配置 `~/.codex/config.toml` 中保留 Responses API 与 OpenAI 身份验证，仅把模型提供方的 `supports_websockets` 设为 `false`，让传输直接进入 HTTPS Streaming 路径。

## 路径选择机制

2026 年 6 月的 `codex-rs/core/src/client.rs` 实现先由 `stream()` 检查 `wire_api`，再由 `responses_websocket_enabled()` 读取模型提供方的 `supports_websockets` 和会话级 `disable_websockets`。模型提供方声明不支持 WebSocket，或当前会话已在重试失败后关闭 WebSocket，都会使请求回退到 HTTPS Streaming。

以下配置选择 `openai_http` 提供方，由 `supports_websockets = false` 控制传输分支。

```toml
model_provider = "openai_http"

[model_providers.openai_http]
name = "OpenAI HTTP"
wire_api = "responses"
requires_openai_auth = true
supports_websockets = false
```

[提交 d1209bd 的传输选择](https://github.com/openai/codex/blob/d1209bddfce79e8f6cafd7f9212a2df6915aec5d/codex-rs/core/src/client.rs#L841-L853)包含这两个判断。根据 [增量请求代码](https://github.com/openai/codex/blob/d1209bddfce79e8f6cafd7f9212a2df6915aec5d/codex-rs/core/src/client.rs#L1046-L1129)，连接可用、上一响应 ID 有效且输入与配置匹配时，客户端才能复用既有上下文。

## 兼容条件

HTTPS Streaming 逐次发送 HTTP POST，服务器通过 SSE 返回响应。WebSocket 则可复用长连接，满足条件时只传输增量。两种传输的延迟差异取决于网络环境、会话长度与连接复用情况。只支持 Chat Completions 的服务还缺少 Responses API 兼容能力，切换传输无法解决这一差异。[[raw/sources/应用工程/驾驭工程/如何修复Codex总是重新连接Reconnecting#Responses API 的两种传输方式|连接与流式响应]]、[[raw/sources/应用工程/驾驭工程/如何修复Codex总是重新连接Reconnecting#为什么作者选择 HTTPS|兼容范围]]

## 关联

- [[wiki/syntheses/驾驭工程：模型之外的 Agent Harness]]
- [[wiki/sources/上下文工程：提示词、上下文与 Harness 的职责边界]]
