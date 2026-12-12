---
title: "为什么你的Agent总翻车？Harness Engineering全拆解：Anthropic、OpenAI、DeepMind都在押注的Agent Runtime"
source: https://www.bilibili.com/video/BV1VBX9BrEon
author: 唐国梁Tommy
created: 2026-03-29
tags:
  - AI
  - Agent
  - Agent Harness
  - Harness Engineering
  - 驾驭工程
updated: 2026-12-12
---

# 为什么你的Agent总翻车？Harness Engineering全拆解：Anthropic、OpenAI、DeepMind都在押注的Agent Runtime

当模型已经足够强，Agent 仍然会在真实任务中翻车。问题往往不只在 Prompt 或模型本身，还在模型外部的运行系统：任务怎样拆解、上下文怎样管理、工具怎样编排、权限怎样设定、状态怎样交接、结果怎样验证、失败怎样恢复，以及什么时候把控制权交还给人类。这套运行系统就是 Agent Harness。

## 一、什么是 Harness Engineering（定义）

Harness 原指控制马匹的一整套马具。对应到 Agent，模型像一匹能力强、速度快却不知道方向的马，人类工程师负责确定方向，Harness 则把模型的原始能力导向有用工作。Harness Engineering 因而不是教模型怎样回答，而是设计模型怎样工作。

资料将 Prompt、Context 与 Harness 放在一条逐层包含的链路中（Harness 包含 Context，Context 包含 Prompt）：
- **Prompt Engineering**：关注怎样措辞、少样本示例与思维链，本质是优化单轮文本输入。
- **Context Engineering**：在操作系统层面管理工作内存（如 RAG、记忆注入、对话历史管理），解决“让模型看到什么”。
- **Harness Engineering**：管理模型能使用什么工具、拥有什么权限、怎样保持状态、必须通过什么验证、失败后怎样重试及何时由人接管。

> **概念追踪**：近年来，“Engineer the Harness”逐渐成为业内共识。包括 HashiCorp 联合创始人 Mitchell Hashimoto 的技术博客，以及 OpenAI 和 Anthropic 等头部厂商的技术探讨中，都曾提及通用 Agent Harness 及相关概念，强调系统运行环境的重要性。

## 二、兴起原因

为何 Harness Engineering 会在当前阶段集中升温？作者综合资料归纳了以下原因：

1. **系统设计成为主要差异**：模型能力提高后，只有在合适的工作环境约束下，才能稳定发挥能力。
2. **长时程任务的系统性缺陷**：跨上下文窗口的长任务容易导致裸模型耗尽上下文或提前宣布完成，更换模型不能自动消除此类问题。
3. **局部失败的累积效应**：假设第一步成功率为 95%，之后每一步在此前各步均成功的条件下也有 95% 的成功率，连续 20 步全成功的概率为 $0.95^{20} \approx 35.85\%$。作者将其概括为约 36%。各步独立且成功率恒定是该算例成立的一种情形。
4. **模型能力趋同（作者观点）**：随着各大基础模型核心能力差距缩小，围绕模型构建的运行系统成为新的差异化竞争力。

## 三、跨组织案例对比与共性

不同厂商在构建 Harness 时采用了不同的架构，但“生成与评估分离”以及“外部化状态”成为高度共性的设计模式。

| 组织/项目 | 核心 Harness 架构与机制 | 效果与数据自述 | 备注与第三方评论 |
| :--- | :--- | :--- | :--- |
| **Anthropic** | 早期由初始化 Agent 创建功能清单和环境，编码 Agent 在后续会话逐项实现，依靠进度文件与 Git 历史衔接。后续实验引入 Planner、Generator、Evaluator。 | 评估器通过交互测试检查程序是否满足需求。 | [多窗口工作记录](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)与[三角色实验](https://www.anthropic.com/engineering/harness-design-long-running-apps)对应不同阶段。 |
| **OpenAI（Codex）** | 用可观测数据、定制 Linter 和结构测试约束架构，定期检查文档与代码的一致性。 | [团队记录](https://openai.com/index/harness-engineering/)称，约五个月内建成百万行量级的仓库，合并约 1,500 个 PR。 | 统计范围包括应用、基础设施、工具和文档，结果受团队经验与任务分布影响。 |
| **Google DeepMind（Aletheia）** | Generator 提出候选解，Verifier 检查，Reviser 修订，直至通过或达到尝试上限。 | [论文图 1、图 2a 与表 2](https://arxiv.org/pdf/2602.10177v1)分别给出循环、竞赛题评分和开放问题复核结果。 | 竞赛题与开放问题使用不同样本和分母，详见下文。 |
| **Google ADK 与 Gemini** | [ADK](https://adk.dev/evaluate/) 支持评估集、pytest 和命令行评测，[Agent Starter Pack](https://github.com/GoogleCloudPlatform/agent-starter-pack/blob/v0.28.0/README.md#L93) 提供 CI/CD 脚手架。 | [Thought Signatures](https://aistudio.google.com/docs/thought-signatures?generate-content=true) 随相应消息部分回传，帮助跨步骤保留推理上下文。 | 该字段在 [2025 年 5 月的 SDK 提交](https://github.com/googleapis/python-genai/commit/303f9069f508e544fe2f9c680a700624057b6341)中已经出现。作者提到的 2026 年 3 月晚于这条记录。 |
| **Vercel** | 在内部数据 Agent 中精简工具，开放文件系统供模型查阅已有详细文档的语义层。 | [五条 SQL 查询对照](https://vercel.com/blog/we-removed-80-percent-of-our-agents-tools)中，成功数从 4 增至 5，平均耗时从 274.8 秒降至 77.4 秒，平均步数从约 12 降至约 7。 | 工具集和获取上下文的方式一起变化，结果受语义层文档质量影响。 |
| **Stripe（Minions）** | 在预热、隔离的开发环境中运行，从内部 MCP 服务 Toolshed 获取工具。 | [Stripe 架构说明](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2)列出近 500 项可用工具。 | 单个 Minion 默认只获得与任务有关的一小部分工具。 |
| **Manus** | 作者提到六个月内五次重写。 | [2025 年 7 月团队文章](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)记录了四次重构，[10 月访谈记录](https://rlancemartin.github.io/2025/10/15/manus/#build-with-the-bitter-lesson-in-mind)称自 3 月上线以来重构五次。 | 记录随时间更新，未说明每次均为完整重写。 |

Aletheia 的两组结果尤其容易混淆。按 Feng 等的[论文第 2 节及表 2](https://arxiv.org/pdf/2602.10177v1)，在禁用互联网的 30 道 IMO‑ProofBench Advanced 题上，专家评分为 95.07%。另一次研究从 700 道当时标为开放的 Erdős 问题中筛出 212 份候选解，其中 12 份未能判定。在其余 200 份中，137 份有根本性错误，即 68.5%。两项比例的样本、筛选条件和计分方式均不同。

**共性总结**
- **生成与评估分离**：作者从这些案例中归纳出两种常见做法，分别由独立评估器检查产出质量，或由 Linter 和结构测试核验可明确规定的约束。
- **状态外部化**：进度文件和 Git 提交可用于交接项目状态。Gemini 的推理签名承担对话协议内的上下文延续，恢复工程文件仍依赖相应制品。

## 四、成熟 Harness 的六个模块

结合行业实践，成熟的 Harness 包含以下六个模块：

1. **上下文工程与知识管理**：利用 `AGENTS.md` 等预置指令和动态日志注入，使用子 Agent 隔离任务，并对溢出窗口进行压缩。
2. **工具编排与权限设计**：精心筛选工具集（避免冗余），管理 MCP 集成、文件系统访问与沙箱隔离。
3. **验证机制与硬约束**：使用 Linter、结构测试等不依赖模型判断的**确定性规则**拦截幻觉。
4. **状态管理与记忆持续性**：通过进度追踪、功能清单、增量检查点，解决会话重置问题。
5. **可观测性与反馈闭环**：记录轨迹，将生产失败归因至具体 Harness 缺陷，驱动系统迭代。
6. **人类接管与生命周期管理**：在关键风险节点（删除、扣费等）主动挂起并请求确认，提供重试与 Hook。

### 三类控制的责任边界（加深建议）

为了防止 Agent 失控，Harness 必须明确三类控制机制的责任边界：
- **确定性约束（代码/系统级）**：由 Linter、类型系统、沙箱权限负责。它们拥有**一票否决权**，绝不允许模型绕过规则（如语法错误、越权访问）。
- **模型评判（Evaluator Agent）**：负责语义层面的质量检查（如“逻辑是否自洽”、“是否满足需求”）。提供重试反馈，但不能替代确定性约束的安全底线。
- **人类接管（Human-in-the-loop）**：负责高价值决策（发布、扣费、销毁）。当系统遇到无法确定的风险或超脱预定义重试逻辑时，必须无条件将控制权交还人类。

## 五、风险与局限

1. **过度工程化与模型升级包袱**：Harness 必须随模型能力变化而删减。原本用于补偿旧模型缺陷的复杂机制，在新模型上可能变为累赘。
   - *Harness 回归验证清单（随模型升级时执行）*：
     1. 该模块最初是为了规避旧模型的什么缺陷而建？
     2. 移除该模块后，新模型在基准测试中的表现是否依然达标？
     3. 引入的中间层 Agent（如 Planner/Evaluator）是否拖慢了新模型本可一步完成的推理？
2. **风险放大效应**：多 Agent 配置和复杂的搜索逻辑可能增加意外污染。例如在类似 BrowseComp 等基准的评测复盘中，有时会观察到多 Agent 配置下非预期解法的发生率反而高于单 Agent 配置。这表明不当的 Harness 可能成为风险放大器。
3. **证据基础局限**：支持 Harness Engineering 的多数证据来自 AI 工具厂商（存在利益关系）。如 OpenAI 百万行代码案例使用的是熟悉 AI 系统的专家团队，缺乏在普通工程团队中的可复现性证明。

## 六、三步落地路径

针对准备引入 Agent 的团队，作者建议按以下三步逐步落地：

1. **短期起步**：立即在项目根目录创建 `AGENTS.md`，每当 Agent 重复犯错，就工程化一条经过验证的规则。
2. **中期巩固**：建立由 Linter、结构测试、Pre-commit Hook 和基本可观测性组成的**确定性验证层**。
3. **长期架构**：设计模块化、可替换的 Harness 系统，确保在底层大模型升级时能够平滑迁移，并及时剥离不再需要的冗余机制。

## 来源与版本

| 编号 | 标题 | 作者 | 发布日期 | URL | 支持范围 |
| --- | --- | --- | --- | --- | --- |
| 原始资料 | 为什么你的Agent总翻车？Harness Engineering全拆解：Anthropic、OpenAI、DeepMind都在押注的Agent Runtime | 唐国梁Tommy | 2026-03-29 | [原始链接](https://www.bilibili.com/video/BV1VBX9BrEon) | 本文原始转述来源；不替代文中外部研究原件 |
