---
title: AI Agent 框架选型：十大框架与五大范式
source: https://www.bilibili.com/video/BV1SqAVzLEci
author: 唐国梁Tommy
published: 2026-03-19
ingested: 2026-09-02
updated: 2026-12-12
tags:
- AI
- AI Agent
- 框架选型
- 资料摘要
---

# AI Agent 框架选型：十大框架与五大范式

原始资料：[[raw/sources/应用工程/AI Agent/2026 AI Agent框架终极指南：从入门到生产部署的选型地图，10大框架五大范式，一期全讲透|2026 AI Agent框架终极指南：从入门到生产部署的选型地图，10大框架五大范式，一期全讲透]]

## 核心结论

Agent 框架没有脱离场景的统一最优解。选型应依次检查团队技术栈、核心使用场景、部署云平台和模型偏好，再把许可证之外的托管、解析、可观测性、权限与云服务成本纳入判断。

按唐国梁 2026 年 3 月的判断，MCP 统一工具接入，A2A 支持跨 Agent 协作，上下文工程决定每次调用能用到哪些信息。框架之间的差异因此更多地体现在任务编排和状态控制上。[[raw/sources/应用工程/AI Agent/2026 AI Agent框架终极指南：从入门到生产部署的选型地图，10大框架五大范式，一期全讲透#三项重塑竞争格局的变化|协议与上下文]]

## 五种范式与生态位

| 组织方式 | 框架与适用需求 |
| --- | --- |
| 图状态机 | LangGraph 以 Node、Edge、State 提供高控制力，适合复杂有状态工作流，但学习成本高。 |
| 角色驱动 | CrewAI 以 Role、Goal、Backstory 组织协作，适合内容管线、调研与原型，但复杂状态控制有限。 |
| 事件驱动 | LlamaIndex 强在数据连接与文档处理。AgentScope 强调过程透明、微调集成和国内生态。 |
| SDK 封装 | OpenAI Agents SDK 以 Agents、Handoffs、Guardrails 保持简洁。PydanticAI 以类型验证、自动重试和 TestModel 支持确定性测试。 |
| 低代码平台 | Dify 提供可视化工作流、模型、知识库、API 与日志管理，入门门槛低，深度定制受平台限制。 |

企业平台还可考虑两个框架。Microsoft Agent Framework 继承 AutoGen 与 Semantic Kernel 并集成 Azure。Google ADK 支持多语言开发并集成 Google Cloud。需要从原型到部署共用一套多模态开发框架的初创团队还可评估 Agno。[[raw/sources/应用工程/AI Agent/2026 AI Agent框架终极指南：从入门到生产部署的选型地图，10大框架五大范式，一期全讲透#两个企业统一型框架|企业框架]]、[[raw/sources/应用工程/AI Agent/2026 AI Agent框架终极指南：从入门到生产部署的选型地图，10大框架五大范式，一期全讲透#面向三类团队的建议|Agno 的适用场景]]

## 四步决策树

1. **按技术栈初筛**　.NET/C# 看 Microsoft Agent Framework，Java 看 Google ADK 或 AgentScope，TypeScript 看 OpenAI Agents SDK 或 LangGraph.js，多语言团队看 Google ADK，Python 再按场景选择。
2. **按场景筛选**　数据密集型 RAG 看 LlamaIndex，角色协作看 CrewAI，复杂有状态流程看 LangGraph，快速原型看 CrewAI 或 OpenAI Agents SDK，低代码看 Dify，国内私有化看 AgentScope 或 Dify。
3. **匹配部署平台**　Azure 对应微软方案，Google Cloud 对应 Google ADK，阿里云对应 AgentScope，自托管与私有化对应 Dify。
4. **匹配模型偏好**　OpenAI 对应 OpenAI Agents SDK，Gemini 对应 Google ADK，国内模型对应 AgentScope 或 Dify，模型无关性对应 PydanticAI。

以上是作者的[[raw/sources/应用工程/AI Agent/2026 AI Agent框架终极指南：从入门到生产部署的选型地图，10大框架五大范式，一期全讲透#四步选型决策树|初筛建议]]。技术栈、场景、云平台与模型约束冲突时，先确定哪些条件必须满足，再比较候选框架的成本与控制能力。

## 生产成本与版本条件

除了代码许可，部署预算还要计入 LangGraph Platform 的托管、LlamaParse 的文档解析、Dify 的商业功能，以及 Azure、Google Cloud 等云服务。Dify 1.10.1 对多租户服务和前端标识另有许可条件。只需类型验证与工具编排的团队可以优先评估 PydanticAI。[[raw/sources/应用工程/AI Agent/2026 AI Agent框架终极指南：从入门到生产部署的选型地图，10大框架五大范式，一期全讲透#“免费”与“生产可用”之间的隐性成本|许可与服务成本]]

截至 2026-03-19，CrewAI 1.11.0 已发布，官方提供 A2A 指南。Google ADK 的 Python 和 Go 版本分别已到 1.27.2 和 v0.6.0。OpenAI Agents SDK Python v0.12.4 的示例用应用代码组织并行和循环，选型时需分清框架内置的编排能力和应用自行实现的控制逻辑。[[raw/sources/应用工程/AI Agent/2026 AI Agent框架终极指南：从入门到生产部署的选型地图，10大框架五大范式，一期全讲透#发布时的版本核对|版本与许可证]]

唐国梁预计框架会继续整合，核心能力会拆分为独立模块，语音和视觉会逐渐成为基础能力。他认为国内框架在国产模型、私有化和合规适配方面有优势，在国际社区、英文文档和第三方集成方面仍有差距。[[raw/sources/应用工程/AI Agent/2026 AI Agent框架终极指南：从入门到生产部署的选型地图，10大框架五大范式，一期全讲透#三项演进趋势|生态趋势]]、[[raw/sources/应用工程/AI Agent/2026 AI Agent框架终极指南：从入门到生产部署的选型地图，10大框架五大范式，一期全讲透#国内生态的差距与优势|国内生态]]

## 关联

- [[wiki/syntheses/上下文工程：有限窗口中的信息治理]]
- [[wiki/syntheses/循环工程：从逐轮操作到外部调度]]
- [[wiki/sources/评估工程：第六期 Agent 评估为什么比 LLM 评估难一个数量级？]]
