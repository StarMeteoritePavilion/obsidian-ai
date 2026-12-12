---
title: Claude Code：tool_use、tool_result 与客户端工具闭环
source: https://www.bilibili.com/video/BV1sJ9tBQEmr
author: 张司机在路上
published: 2026-04-30
ingested: 2026-09-14
updated: 2026-12-12
tags:
  - AI
  - Claude Code
  - Anthropic
  - Opus
  - Tool Use
  - Bash
  - SSE
  - 驾驭工程
  - 应用工程
  - 资料摘要
---

# Claude Code：tool_use、tool_result 与客户端工具闭环

原始资料：[[raw/sources/应用工程/驾驭工程/揭秘Opus模型如何指挥Claude Code调用工具|揭秘Opus模型如何指挥Claude Code调用工具]]

## 核心结论

Claude Code 通过两次或多次模型请求完成一轮客户端工具调用。Opus 先用 `tool_use` 指定工具与参数，Claude Code 在本地执行命令并以相同 ID 返回 `tool_result`，Opus 再读取结果、生成自然语言总结并以 `end_turn` 结束。

## Bash 查询 Git 状态

在 Claude Code 2.1.119 和 Opus 4.7 的示例中，用户询问 Git 仓库有哪些改动。第一次响应的工具 Block 使用 `type: tool_use`、以 `toolu_01` 开头的唯一 `id` 和 `name: Bash`。客户端将 `input_json_delta` 流式片段组装成以下参数。

```json
{
  "command": "git status && echo \"---DIFF---\" && git diff",
  "description": "Show git status and diff"
}
```

响应末尾的 `stop_reason: tool_use` 表示模型等待客户端返回结果。Claude Code 执行命令后，在第二次请求的 `user` 消息中加入 `type: tool_result`。其 `tool_use_id` 与上一轮 `tool_use.id` 完全一致，`content` 保存 `git status` 和 `git diff` 的原始输出。

第二次响应只有普通 `text` Block，概括 `main` 分支中 `README.md`、`hello.py` 的修改以及 `.traces/`、`notes.md` 等未跟踪内容，最终 `stop_reason` 为 `end_turn`。[[raw/sources/应用工程/驾驭工程/揭秘Opus模型如何指挥Claude Code调用工具#第二次响应：模型解释结果|模型回复]]

## 执行位置边界

- Bash、Edit 等 Client-executed Tool 在用户电脑上执行。模型只能读取客户端返回的结果，不能直接观察终端执行过程。
- [[wiki/sources/Claude Code：WebSearch 子 Agent、服务端搜索与攻击面隔离|搜索案例]]中，外层 `WebSearch` 由客户端编排，内层 `web_search` 由服务端执行。`WebSearch` 与 `WebFetch` 的职责见[官方工具参考](https://code.claude.com/docs/en/tools-reference#websearch-tool-behavior)。

两类工具可以使用相似的 `tool_use` 决策入口，但执行位置、可见数据、权限和返回链路不同，不能仅凭“模型调用了工具”判断动作发生在哪里。

配对成功只说明结果对应哪一次调用。判断命令是否执行成功，还要看退出状态、实际文件状态或独立测试。客户端能执行的操作受工具定义、权限配置和运行环境约束。[[raw/sources/应用工程/驾驭工程/揭秘Opus模型如何指挥Claude Code调用工具#客户端执行并构造 `tool_result`|调用与结果配对]]

## 关联

- [[wiki/sources/Claude Code：多轮对话的前缀缓存与 Token 成本]]
- [[wiki/sources/Claude Code：WebSearch 子 Agent、服务端搜索与攻击面隔离]]
- [[wiki/sources/Claude Code：请求结构、SSE 与缓存 Token 计量]]
- [[wiki/sources/Claude Code：ToolSearch 延迟加载与缓存保持]]
- [[wiki/syntheses/AI Agent：从工具调用到可信行动]]
- [[wiki/syntheses/驾驭工程：模型之外的 Agent Harness]]
