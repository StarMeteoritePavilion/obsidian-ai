---
title: Claude Code：第三方 API 的 cch 缓存失效与 Attribution Header
source: https://www.bilibili.com/video/BV1m2LG6WEdH
author: 张司机在路上
published: 2026-05-16
ingested: 2026-09-14
updated: 2026-12-12
tags:
  - AI
  - Claude Code
  - Anthropic
  - Prompt Caching
  - Attribution Header
  - CCH
  - 第三方 API
  - Bun
  - Zig
  - 上下文工程
  - 驾驭工程
  - 应用工程
  - 资料摘要
---

# Claude Code：第三方 API 的 cch 缓存失效与 Attribution Header

原始资料：[[raw/sources/应用工程/驾驭工程/如何修复Claude Code给第三方大模型用户挖的坑|如何修复Claude Code给第三方大模型用户挖的坑]]

## 核心结论

Claude Code 2.1.119 的首个系统块包含每轮变化的 `cch`。逐字匹配整个系统前缀的第三方代理可能因此无法复用任一断点的缓存。作者将该行为追溯到 2.1.36，具体请求字段来自 2.1.119。

## 三轮请求的系统前缀

同一会话依次输入 `hello`、`fine`、`thank you`。首个系统块包含三个字段。

- `cc_version=2.1.119.af2` 中，版本号为 2.1.119，`af2` 为三位十六进制完整性指纹。
- `cc_entrypoint=cli` 表示普通 CLI 入口。`-p` 模式使用 `sdk-cli`。
- `cch` 的三轮取值依次为 `97bd6`、`24c2d`、`ead88`。

`x-anthropic-billing-header` 位于请求体的 System Prompt 文本中，独立于 HTTP 头。它位于三个 `cache_control` 断点之前，因此任一字符变化都会改变三个断点之前的完整前缀。第一轮写入的缓存可能在后两轮全部失去匹配。

## 生成链路

以下生成逻辑对应未标明提交号的源码快照，TypeScript 入口位于 `src/constants/system.ts`。

- `getAttributionHeader(fingerprint: string)` 负责组装 Attribution Header。
- `isAttributionHeaderEnabled()` 决定是否返回空字符串。
- `NATIVE_CLIENT_ATTESTATION` 启用时，JavaScript 层先写入 `cch=00000`。
- Bun Native HTTP Stack 在请求发送前原位覆盖占位符。
- 源码注释将原生实现指向 `bun-anthropic/src/http/Attestation.zig`。

五个零与真实 `cch` 等长，因此替换时不用改变 `Content-Length` 或重新分配 Buffer。计算发生在 JavaScript 引擎之外，仅拦截 `fetch` 或 Monkey Patch JavaScript HTTP 层无法取得最终值。

## 官方端点与第三方代理

[Claude Code 网关协议](https://code.claude.com/docs/en/llm-gateway-protocol#system-prompt-attribution-block)规定，`api.anthropic.com` 在处理前移除原样位于首个系统块的归因信息，其余上游会收到这段提示文本。第三方是否命中缓存取决于转发和前缀处理方式。作者将 `cch` 的用途解释为客户端证明（Attestation），服务端具体的认证与缓存键实现无法从请求字段推定。

## 第三方 API 的缓存诊断

适用条件是第三方 API 无需官方订阅的客户端证明，且连续请求中 `cch` 的变化与缓存失配相对应。在这一条件下，示例使用以下 `~/.claude/settings.json` 配置关闭归因信息。

```json
{
  "env": {
    "CLAUDE_CODE_ATTRIBUTION_HEADER": "0"
  }
}
```

重启后比较系统块和缓存读取量。2.1.119 案例中，Billing Header 消失，系统块从 3 个减至 2 个，稳定前缀不再被 `cch` 改写。该配置只针对这种失配原因，适用范围不包括 Anthropic 自有服务或订阅 OAuth 路径。[[raw/sources/应用工程/驾驭工程/如何修复Claude Code给第三方大模型用户挖的坑#关闭 Attribution Header|配置与适用条件]]

## 关联

- [[wiki/sources/Claude Code：多轮对话的前缀缓存与 Token 成本]]
- [[wiki/sources/Claude Code：模型、工具、注入与 TTL 的缓存命中边界]]
- [[wiki/sources/Claude Code：请求结构、SSE 与缓存 Token 计量]]
- [[wiki/sources/Claude Code：ToolSearch 延迟加载与缓存保持]]
- [[wiki/syntheses/上下文工程：有限窗口中的信息治理]]
- [[wiki/syntheses/驾驭工程：模型之外的 Agent Harness]]
