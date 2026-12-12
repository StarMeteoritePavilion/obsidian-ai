---
title: Claude Code：cache_control 断点与 20 Block 前缀回溯
source: https://www.bilibili.com/video/BV1FjRtBmEaH
author: 张司机在路上
published: 2026-05-07
ingested: 2026-09-14
updated: 2026-12-12
tags:
  - AI
  - Claude Code
  - Anthropic
  - Prompt Caching
  - cache_control
  - Prefix Caching
  - 上下文工程
  - 驾驭工程
  - 应用工程
  - 资料摘要
---

# Claude Code：cache_control 断点与 20 Block 前缀回溯

原始资料：[[raw/sources/应用工程/驾驭工程/Claude Code提示词缓存 Prompt Caching算法详解|Claude Code提示词缓存 Prompt Caching算法详解]]

## 核心结论

Claude Code 的显式缓存示例使用 `cache_control`，在 `system[1]`、`system[2]` 和最新用户消息上设置三个 Breakpoint。每个断点写入从请求开头到当前位置的累积前缀。读取时若当前位置未命中，最多向前回溯 20 个 Block，寻找此前实际写入的条目。

## 三层断点

示例的第一个断点覆盖 29 个工具、`system[0]` 和身份提示，第二个继续覆盖行为准则，第三个覆盖到当前用户消息。前两个保持不动，第三个依次从 `hello` 移到 `fine`、`thank you`。

Automatic 模式由服务器自动在最后一个可缓存的 Block 设置一个断点。Explicit 模式由客户端选定 Block，最多设置 4 个。三个断点的 `cache_control` 均显示 `type: ephemeral`、`ttl: 1h`。

## 三轮读写

第一轮三个位置均未命中，每个断点各写入一条累积前缀。第二轮从 `fine` 向前检查，在 Assistant 回复处仍未命中，到 `hello` 命中。第三轮从 `thank you` 回溯到 `fine` 命中。命中点之前从缓存读取，之后的新增 Block 重新计算，再在最新用户消息处写入新条目。

工具密集的一轮可能加入二三十个 `tool_use`／`tool_result` Block。下一轮若在 20 Block 内找不到上一条缓存，移动断点便不能复用那段长对话前缀。这一上限只限制查询范围。既有缓存可能仍然存在，两个固定系统断点也可以独立命中。

## 跨请求复用条件

按 [Claude Code 缓存范围说明](https://code.claude.com/docs/en/prompt-caching#cache-scope)，组织之间隔离，部分提供商还会隔离工作区。即使在同一范围内，也须满足模型、速度模式、前缀匹配与有效期等条件。自动断点的位置由 [Messages 请求类型](https://github.com/anthropics/anthropic-sdk-python/blob/main/src/anthropic/types/message_create_params.py)中的 `cache_control` 定义。

本例有 29 个工具，[[wiki/sources/Claude Code：多轮对话的前缀缓存与 Token 成本|多轮计量案例]]有 31 个。工具数和内容随配置而变。同版本的客户端也可能发出不同前缀。例如 Claude Code 2.1.119 的 `system[0]` 含每轮变化的 `cch`，按原文匹配系统块的第三方代理可能在三个断点全部失配。

缓存命中后可以复用 Prefill 生成的 K／V 状态。断点和回溯规则描述可用前缀的查找范围，服务端具体的哈希、存储与淘汰实现无法从客户端请求推定。[[raw/sources/应用工程/驾驭工程/Claude Code提示词缓存 Prompt Caching算法详解#20 个 Block 的回溯上限|回溯限制]]

## 关联

- [[wiki/sources/Claude Code：多轮对话的前缀缓存与 Token 成本]]
- [[wiki/sources/Claude Code：WebSearch 子 Agent、服务端搜索与攻击面隔离]]
- [[wiki/sources/Claude Code：Thinking 模式、Adaptive 与 Effort]]
- [[wiki/sources/Claude Code：模型、工具、注入与 TTL 的缓存命中边界]]
- [[wiki/sources/Claude Code：第三方 API 的 cch 缓存失效与 Attribution Header]]
- [[wiki/sources/模型推理优化：KV Cache 与 Prompt Cache 的复用层级]]
- [[wiki/syntheses/上下文工程：有限窗口中的信息治理]]
- [[wiki/syntheses/驾驭工程：模型之外的 Agent Harness]]
