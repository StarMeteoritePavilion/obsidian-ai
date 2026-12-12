---
title: 驾驭工程：Harness Engineering 运行系统全景
source: https://www.bilibili.com/video/BV1VBX9BrEon
author: 唐国梁Tommy
published: 2026-03-29
ingested: 2026-09-04
updated: 2026-12-12
tags:
- AI
- Agent
- Agent Harness
- Harness Engineering
- 驾驭工程
- 资料摘要
---

# 驾驭工程：Harness Engineering 运行系统全景

来源　[[raw/sources/应用工程/驾驭工程/为什么你的Agent总翻车？Harness Engineering全拆解：Anthropic、OpenAI、DeepMind都在押注的Agent Runtime|Harness Engineering 与 Agent Runtime]]

Harness Engineering 负责模型外部运行系统的设计。在这一框架中，Prompt 描述任务，Context 包含提示词及本次可见的信息，Harness 再将上下文与工具、权限、状态、验证、恢复和人工接管组合起来。

长任务中的失败会逐步累积。假设第一步成功率为 95%，之后每一步在此前各步均成功时也有 95% 的成功率，20 步全部成功的概率只有 $0.95^{20}\approx35.85\%$。这个计算直接使用条件成功率，无须额外假设各步独立。[[raw/sources/应用工程/驾驭工程/为什么你的Agent总翻车？Harness Engineering全拆解：Anthropic、OpenAI、DeepMind都在押注的Agent Runtime#二、兴起原因|条件概率算例]]

## 六类运行职责

| 职责 | 实现方式 |
| --- | --- |
| 上下文与知识管理 | 通过 `AGENTS.md` 提供规则，用子 Agent 隔离上下文，按需压缩 |
| 工具编排与权限 | 精简工具集，管理 MCP、文件访问与沙箱边界 |
| 验证与硬约束 | 用 Linter、结构测试和 Pre-commit Hook 检查可确定的条件 |
| 状态与持续记忆 | 用进度文件、功能清单和检查点接续任务 |
| 可观测性与反馈 | 记录运行轨迹，定位失败环节并比较版本 |
| 人类接管与生命周期 | 在高风险节点挂起并确认，提供重试和恢复入口 |

确定性规则保留安全否决权，模型评判语义质量并提供重试反馈，人工处理高价值决策和超出恢复逻辑的风险。权限必须由执行系统落实。[[raw/sources/应用工程/驾驭工程/为什么你的Agent总翻车？Harness Engineering全拆解：Anthropic、OpenAI、DeepMind都在押注的Agent Runtime#三类控制的责任边界（加深建议）|三类控制的职责]]

## 实践中的共同模式

- **Anthropic**　初始化 Agent 建立清单和环境，编码 Agent 借助进度文件与 Git 历史跨会话接续。三角色实验将计划、生成和评估拆给 Planner、Generator、Evaluator。
- **Google DeepMind**　Aletheia 用 Generator、Verifier、Reviser 形成生成、验证、修订循环，并限制尝试次数。禁用互联网时，30 道 IMO-ProofBench Advanced 竞赛题的专家评分为 95.07%，另有 200 份可判定的开放问题候选解，其中 68.5% 出现根本错误。两者样本与计分方式不同。[论文图 1、图 2a 与表 2](https://arxiv.org/pdf/2602.10177v1)
- **OpenAI 与 Stripe**　OpenAI 将动态观测数据、定制 Linter、结构测试和后台清理结合。Stripe Minions 在预热且隔离的 Devbox 中运行，通过 MCP 访问与任务有关的内部工具。
- **Manus**　2025 年 7 月团队文章记录四次重构，10 月访谈记录自 3 月上线以来五次重构。两个数字覆盖的时间范围不同。[[raw/sources/应用工程/驾驭工程/为什么你的Agent总翻车？Harness Engineering全拆解：Anthropic、OpenAI、DeepMind都在押注的Agent Runtime#三、跨组织案例对比与共性|组织实践与时间范围]]

## 精简组件与评估收益

Vercel 同时精简工具并开放文件系统，让模型直接查阅语义层文档。[五条内部 SQL 查询](https://vercel.com/blog/we-removed-80-percent-of-our-agents-tools) 的成功数从 4 增至 5，平均用时由 274.8 秒降至 77.4 秒，平均步数由约 12 降至约 7。平均 Token 用量从约 102K 降至约 61K，按这两个近似值计算降幅约为 40.2%，Vercel 的汇总表报告 37%。样本很少且两项机制同时变化，无法把收益单独归给删减工具。

模型升级时可以逐项移除补偿旧模型缺陷的组件，复测原有任务与延迟。复杂搜索和多 Agent 协作也可能扩大非预期行为。厂商案例的任务、团队经验和工具条件各异，OpenAI 的百万行代码案例尤其依赖熟悉系统的工程团队。[[raw/sources/应用工程/驾驭工程/为什么你的Agent总翻车？Harness Engineering全拆解：Anthropic、OpenAI、DeepMind都在押注的Agent Runtime#五、风险与局限|风险与适用范围]]

## 相关主题

- [[wiki/syntheses/驾驭工程：模型之外的 Agent Harness]]
- [[wiki/sources/上下文工程：提示词、上下文与 Harness 的职责边界]]
- [[wiki/sources/驾驭工程：Claude Code Agent Runtime 架构拆解]]
- [[wiki/sources/驾驭工程：HarnessX 可进化 Agent Harness]]
- [[wiki/syntheses/循环工程：从逐轮操作到外部调度]]
- [[wiki/syntheses/评估工程：从通用基准到业务质量门]]
