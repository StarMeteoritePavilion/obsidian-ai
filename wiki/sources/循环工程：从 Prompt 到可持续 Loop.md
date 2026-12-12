---
title: 循环工程：从 Prompt 到可持续 Loop
source:
  - https://www.bilibili.com/video/BV12MKp6oEKr
  - https://www.bilibili.com/video/BV1UnKh6QE5D
author:
  - 晴天AI实战
published: 2026-07-20
ingested: 2026-07-25
updated: 2026-12-12
tags:
  - AI
  - 循环工程
  - 应用工程
  - 资料摘要
---

# 循环工程：从 Prompt 到可持续 Loop

原始资料　[[raw/sources/应用工程/循环工程/循环工程入门：从 Prompt 到可持续运行的 Loop|循环工程入门：从 Prompt 到可持续运行的 Loop]]

## 核心结论

Loop Engineering 让系统在一轮任务结束后，根据验证结果和持久状态决定是否继续。人负责指定目标、权限、验收标准、停止条件、失败恢复方式和成本上限。定时器只能唤醒任务，是否完成要看实际结果。

## Prompt、Context、Loop 与 Harness

[[raw/sources/应用工程/循环工程/循环工程入门：从 Prompt 到可持续运行的 Loop#Prompt、Context、Loop 与 Harness 外壳|三层职责]]对应三个不同的设计问题。

| 层次 | 要解决的问题 |
| --- | --- |
| Prompt | 这一次要做什么，用哪些指令、角色和示例表达？ |
| Context | 本轮要看哪些资料、历史、约束和工具结果？ |
| Loop | 何时触发、怎样分工、如何验证和回写，下一轮是否继续？ |

Harness 为三层共同提供工具、执行环境、权限控制、安全边界与恢复机制。子 Agent 可以分开起草与审查，单个执行者也可以构成有状态的循环。

## 跨轮状态与停止条件

[[raw/sources/应用工程/循环工程/循环工程入门：从 Prompt 到可持续运行的 Loop#唤醒、子 Agent、状态回写|最小循环]]由时间或事件触发，读取上轮状态，分配并执行任务，然后验证结果、写回状态，最后判断是否停止。持久状态要能区分已经尝试的工作、已通过验证的结果和仍需处理的问题。

错误状态也会跨轮传播。权限越大、运行越久，越需要[[raw/sources/应用工程/循环工程/循环工程入门：从 Prompt 到可持续运行的 Loop#验证、停止、回退和成本|独立验证与可恢复检查点]]。系统应明确谁能决定继续、谁有权停止，以及预算耗尽或验证失败时如何回退和转交人工。

## 相关主题

- [[wiki/syntheses/循环工程：从逐轮操作到外部调度]]
- [[wiki/sources/循环工程：第二期 三大流派与四笔代价]]
- [[wiki/sources/循环工程：组件、搭建与上线检查]]
