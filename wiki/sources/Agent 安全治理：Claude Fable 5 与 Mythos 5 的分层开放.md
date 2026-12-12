---
title: Agent 安全治理：Claude Fable 5 与 Mythos 5 的分层开放
source: https://www.bilibili.com/video/BV1yyjN6vEZz
author: 唐国梁Tommy
published: 2026-06-15
ingested: 2026-09-04
updated: 2026-12-12
tags:
- AI
- 模型原理
- 大语言模型
- Claude
- Agent
- AI安全
- Anthropic
- 资料摘要
---

# Agent 安全治理：Claude Fable 5 与 Mythos 5 的分层开放

原始资料：[[raw/sources/应用工程/AI Agent/刚发布几天就被美国政府紧急叫停：Claude 最强模型 Fable 5 ／ Mythos 到底强在哪？|Claude Fable 5 与 Mythos 5：模型能力与服务安全分析 (2026年6月)]]

## 核心结论

按 Anthropic 2026 年 6 月的发布说明，Claude Mythos 5 与 Fable 5 共享模型底座，面向不同的访问群体。Mythos 5 面向经过审查的网络安全、关键基础设施与 Project Glasswing 合作方。Fable 5 面向普通用户和开发者，在同一底座外增加安全分类器、自动回退和访问控制。

Agentic Execution 依赖模型与运行环境协作。模型负责推理、代码理解、长上下文处理与工具选择，外部系统负责命令执行、文件编辑、测试、浏览器操作、调试、权限、日志和验证。

## 发布价格

2026 年 6 月 9 日发布报价为每百万输入 Token 10 美元、每百万输出 Token 50 美元，限于该发布时点和服务口径。（[[raw/sources/应用工程/AI Agent/刚发布几天就被美国政府紧急叫停：Claude 最强模型 Fable 5 ／ Mythos 到底强在哪？#从模型能力转向 Agentic Execution|历史报价与运行环境]]）

## 网络安全门控

Mythos 5 通过 Project Glasswing 向合作方受控开放。N-day 指已公开的漏洞。发布补丁不意味着所有受影响系统已完成更新，资产盘点、补丁落地与运行时权限仍需单独治理。（[[raw/sources/应用工程/AI Agent/刚发布几天就被美国政府紧急叫停：Claude 最强模型 Fable 5 ／ Mythos 到底强在哪？#Project Glasswing 与网络安全边界|访问与防御边界]]）

Anthropic 在发布页的 Safety classifiers 一节报告，超过 95% 的 Fable 5 **会话（sessions）**未触发回退。分类器判定请求落入受限领域时，服务自动交给 Opus 4.8 响应并通知用户。统计单位是整个会话，一个会话可以包含多次请求。（[[raw/sources/应用工程/AI Agent/刚发布几天就被美国政府紧急叫停：Claude 最强模型 Fable 5 ／ Mythos 到底强在哪？#同一底座的四层区别架构|分类器、回退与会话分母]]）

## 生命科学与工程价值

Mythos 5 在内部蛋白设计流程中涉及 14 个靶点，其中 9 个产生了值得继续研究的结果，某些药物设计环节约提速 10 倍。厂商称其分子生物学假设在盲评中约 80% 的情况下比 Opus 级模型更受科学家偏好。这些结果来自厂商材料，不等于独立复现或已经验证的临床收益，也不能外推为其他实验室或任务的固定收益。（[[raw/sources/应用工程/AI Agent/刚发布几天就被美国政府紧急叫停：Claude 最强模型 Fable 5 ／ Mythos 到底强在哪？#生命科学领域的收益与双重用途|生命科学案例与限制]]）

Anthropic 与 Stripe 联合公布的案例中，Fable 5 在约 5,000 万行的 Ruby 代码库里用一天完成了预计需团队工作两个多月的迁移。其他应用包括长文档分析、图表读取、截图转网页和视觉游戏操作。实际收益取决于代码库、工具与验收条件。成本敏感的系统可以把普通任务分给低成本模型，把复杂长任务分给高能力模型。[[raw/sources/应用工程/AI Agent/刚发布几天就被美国政府紧急叫停：Claude 最强模型 Fable 5 ／ Mythos 到底强在哪？#三类高价值应用场景|工程案例]]

## 治理边界

Agent 安全必须覆盖工具权限、生产环境访问、沙箱、审计、人工审批、独立验证、回滚与 Prompt Injection 检测。按发布时政策，Fable 5 与 Mythos 5 要求保留数据 30 天，用于安全监测、攻击检测和减少误判，不用于训练新模型。[[raw/sources/应用工程/AI Agent/刚发布几天就被美国政府紧急叫停：Claude 最强模型 Fable 5 ／ Mythos 到底强在哪？#安全对象从模型扩展到整个系统|运行时控制与数据保留]]

Anthropic 于 2026 年 6 月 9 日发布两款模型，6 月 12 日公告称收到美国政府出口管制指令并暂停访问，7 月 1 日宣布恢复访问。厂商公告能证明其访问政策及公开说法，政府命令的具体条款须以命令原件为准。（[[raw/sources/应用工程/AI Agent/刚发布几天就被美国政府紧急叫停：Claude 最强模型 Fable 5 ／ Mythos 到底强在哪？#发布与访问状态时间线|发布及访问政策]]、[[raw/sources/应用工程/AI Agent/刚发布几天就被美国政府紧急叫停：Claude 最强模型 Fable 5 ／ Mythos 到底强在哪？#来源与版本|来源归属]]）

[[wiki/questions/结论的适用条件与证据边界#应用工程|政府指令的证据范围]]

## 关联

- [[wiki/syntheses/驾驭工程：模型之外的 Agent Harness]]
- [[wiki/sources/Agent 安全评估：AutoControl Arena 与对齐幻觉]]
- [[wiki/sources/驾驭工程：Claude Code Agent Runtime 架构拆解]]
- [[wiki/sources/大语言模型：Qwen 3.5 的 MoE、混合注意力与应用演示]]
