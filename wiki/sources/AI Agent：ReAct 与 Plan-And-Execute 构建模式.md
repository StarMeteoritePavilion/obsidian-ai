---
title: AI Agent：ReAct 与 Plan-And-Execute 构建模式
source: https://www.bilibili.com/video/BV1TSg7zuEqR/
author: 马克的技术工作坊
published: 2025-07-22
ingested: 2026-09-22
updated: 2026-12-12
tags:
  - AI
  - AI Agent
  - ReAct
  - Plan-And-Execute
  - 应用工程
  - 资料摘要
---

# AI Agent：ReAct 与 Plan-And-Execute 构建模式

原始资料：[[raw/sources/应用工程/AI Agent/Agent 的概念、原理与构建模式 —— 从零打造一个简化版的 Claude Code|Agent 的概念、原理与构建模式 —— 从零打造一个简化版的 Claude Code]]

## 核心结论

ReAct 根据每次工具返回的结果决定下一步。模型生成 Thought、Action 或 Final Answer，Agent 主程序用 `while` 循环解析响应、执行函数，把 Observation 写入消息历史后再请求模型。系统提示词约定消息格式，工具的实际权限由执行程序和操作系统决定。[[raw/sources/应用工程/AI Agent/Agent 的概念、原理与构建模式 —— 从零打造一个简化版的 Claude Code#三个工具与一个主循环|工具与循环]]

Plan-And-Execute 适合需要追踪多步依赖的任务。Plan 模型拆分初始计划，执行 Agent 逐项行动，Re-Plan 模型根据结果调整剩余任务或给出最终答案。执行 Agent 内部仍可用 ReAct 处理每一步。[[raw/sources/应用工程/AI Agent/Agent 的概念、原理与构建模式 —— 从零打造一个简化版的 Claude Code#Plan-And-Execute：先规划，再动态调整|规划与重规划]]

## 目标目录与权限边界

示例将 `snake` 用作目标目录。程序检查目录是否存在，并把文件列表放进提示词。空目录没有可供模型推断路径的文件名，程序也不单独传入目录名。启动前可用 `(cd snake && pwd -P)` 取得绝对路径，在任务输入中指定这个路径。[[raw/sources/应用工程/AI Agent/Agent 的概念、原理与构建模式 —— 从零打造一个简化版的 Claude Code#按该版本准备并启动|启动步骤与输入示例]]

`read_file`、`write_to_file` 直接使用传入路径，没有项目目录范围校验。`run_terminal_command` 沿用启动进程的工作目录，只在运行终端命令前要求人工确认。文件读写不经过这一步，实际可访问范围仍取决于进程权限。要强制限制访问范围，还需要路径校验或沙箱。[[raw/sources/应用工程/AI Agent/Agent 的概念、原理与构建模式 —— 从零打造一个简化版的 Claude Code#目标项目目录不构成权限边界|三个工具的路径处理]]

## 运行环境与依赖

- **ReAct 示例**使用 [MarkTechStation/VideoCode](https://github.com/MarkTechStation/VideoCode) 的提交 `27052e6db5b91d5f65e8de008f37a090471c77a1`。运行条件为 Python 3.12、uv、`OPENROUTER_API_KEY` 和已存在的 `snake` 目录。锁定的直接依赖为 Click 8.2.1、OpenAI SDK 1.91.0、python-dotenv 1.1.1。2025 年 7 月示例用 `openai/gpt-4o` 同步返回结果。源码与锁文件能确定调用方式和依赖版本，无法据此判断在线模型调用能否成功或生成的游戏是否可玩。[[raw/sources/应用工程/AI Agent/Agent 的概念、原理与构建模式 —— 从零打造一个简化版的 Claude Code#作者源码与固定版本|源码与依赖]]
- **Plan-And-Execute 示例**采用 LangChain 的[[raw/sources/应用工程/AI Agent/Agent 的概念、原理与构建模式 —— 从零打造一个简化版的 Claude Code#Plan-And-Execute 的官方实现与版本边界|历史 Notebook]]，借鉴 Plan-and-Solve 与 BabyAGI。该示例需要 OpenAI 和 Tavily 两种凭据，依赖版本未完整锁定，与上述 ReAct 项目的配置不同。

## 与长期 Loop 的衔接

ReAct 和重规划都能推进单次任务。Re-Plan 依据执行结果调整计划，交付质量仍需独立验收。要跨运行持续工作，还需要[[wiki/sources/循环工程：组件、搭建与上线检查|外部触发、持久状态、停止条件和故障恢复]]。具体分工见[[wiki/syntheses/AI Agent：从工具调用到可信行动#单任务执行循环与长期 Loop 的边界|单任务执行循环与长期 Loop 的边界]]。

## 关联

- [[wiki/syntheses/循环工程：从逐轮操作到外部调度]]
- [[wiki/syntheses/驾驭工程：模型之外的 Agent Harness]]
