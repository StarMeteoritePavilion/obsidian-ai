---
title: AI Agent：工具调用、MCP 与最小实现
source:
  - https://www.bilibili.com/video/BV1aeLqzUE6L
  - https://www.bilibili.com/video/BV1UMVKzEESL
author:
  - 隔壁的程序员老王
published: 2025-05-01
ingested: 2026-09-04
updated: 2026-12-12
tags:
  - AI
  - AI Agent
  - MCP
  - Pydantic AI
  - 应用工程
  - 资料摘要
---

# AI Agent：工具调用、MCP 与最小实现

原始资料：[[raw/sources/应用工程/AI Agent/AI Agent 入门：工具调用、MCP 与最小实现|AI Agent 入门：工具调用、MCP 与最小实现]]

## 核心结论

模型提出工具调用，Agent 校验参数和权限，执行操作并把结果或错误传回模型。用户请求由 User Prompt 承载，稳定规则由 System Prompt 或 `instructions` 承载。模型能看到的工具定义与程序允许的操作范围由应用分别控制。[[raw/sources/应用工程/AI Agent/AI Agent 入门：工具调用、MCP 与最小实现#Agent 各方职责|消息与执行职责]]

## Function Calling 与 MCP

Function Calling 负责模型与应用之间的调用约定，工具定义包含名称、用途和参数结构，应用还需明确返回值与错误处理。MCP 连接应用中的 Client 与外部 Server。2026-07-28 版规范定义了 Tools、Resources 和 Prompts，分别提供可调用操作、上下文数据与消息模板。标准传输为 stdio 和 Streamable HTTP，后者可在协议流程内使用 SSE。[[raw/sources/应用工程/AI Agent/AI Agent 入门：工具调用、MCP 与最小实现#Function Calling 与 MCP 的两段接口|调用接口与传输规范]]

以网页搜索为例，Client 发现 Server 上的搜索工具，Agent 把它转换成模型 API 接受的工具定义。模型提出搜索请求后，Agent 通过 MCP 调用 Server，将返回的内容交给模型生成答案。本地 Python 函数可以直接注册给 Agent，省去 MCP 服务。

## Pydantic AI 的临时文件示例

- `Agent.run_sync` 负责参数校验、工具执行、消息回传和预算限制。示例提供列目录、读文件与改名三种操作，限定在私有临时目录内，拒绝把目录当作文件、覆盖目标、访问越界路径或跟随指向外部的符号链接。改名依赖本地文件系统支持硬链接。[[raw/sources/应用工程/AI Agent/AI Agent 入门：工具调用、MCP 与最小实现#工具定义与完整离线示例|工具实现]]
- 跨调用的上下文由应用保存。把上一轮 `all_messages()` 的结果作为下一轮 `message_history` 传入，进程退出后内存中的历史随之消失。[[raw/sources/应用工程/AI Agent/AI Agent 入门：工具调用、MCP 与最小实现#消息历史回传与 Gemini 接口|消息历史]]
- Python 3.14.4、`pydantic-ai-slim` 2.40.0 与 `google-genai` 2.22.0 是示例的运行环境，传递依赖未完整锁定。2025 年的 `GeminiModel` 预览接口对应历史版本。上述环境的在线入口使用 `GoogleModel`、`GoogleProvider`、`GEMINI_API_KEY` 和 `--online-model` 指定的可用模型。[[raw/sources/应用工程/AI Agent/AI Agent 入门：工具调用、MCP 与最小实现#可安装环境与运行入口|安装与启动]]
- 离线测试用 `FunctionModel` 生成工具请求，覆盖正常操作、缺失文件、越界、符号链接、两次工具调用后拦截第三次、模型请求上限和两轮历史。结果适用于单进程临时目录内的工具调度。在线 Gemini 的工具选择能力、并发文件替换风险、多用户授权和崩溃恢复均需单独评估。[[raw/sources/应用工程/AI Agent/AI Agent 入门：工具调用、MCP 与最小实现#验证结果与能力边界|测试范围]]

## 关联

- [[wiki/syntheses/AI Agent：从工具调用到可信行动]]
- [[wiki/syntheses/上下文工程：有限窗口中的信息治理]]
- [[wiki/syntheses/驾驭工程：模型之外的 Agent Harness]]
