---
title: 驾驭工程：HarnessX 可进化 Agent Harness
source: https://www.bilibili.com/video/BV1Lxj86RECd
author: 唐国梁Tommy
published: 2026-06-21
ingested: 2026-09-03
updated: 2026-12-12
tags:
- AI
- Agent
- Agent Harness
- HarnessX
- 驾驭工程
- 资料摘要
---

# 驾驭工程：HarnessX 可进化 Agent Harness

来源　[[raw/sources/应用工程/驾驭工程/Agent 的真正瓶颈不是模型，而是这层 Agent Harness｜HarnessX 全景解读|HarnessX：可组合、可进化的 Agent 运行时]]

[HarnessX v3（2026-07-23）](https://arxiv.org/html/2606.14249v3) 将提示词、工具、记忆、控制流与运行环境表示为可序列化、比较和替换的配置。Processor 处理生命周期中的事件，AEGIS 根据执行轨迹和验证结果提出改动，Cross-Harness GRPO 复用同一任务在不同配置下的轨迹来训练模型。[[raw/sources/应用工程/驾驭工程/Agent 的真正瓶颈不是模型，而是这层 Agent Harness｜HarnessX 全景解读#来源与版本|版本与实验范围]]

## 组件与放行条件

行为配置的最小单元 Processor 接收事件后，只能原样放行、改写、拆分、拦截或中断，并挂载在任务开始、步骤开始、模型调用前、模型返回后、工具调用前、工具调用后、步骤结束和任务结束八个位置。论文把行为空间分为模型选择、上下文组装、记忆管理、工具生态、执行环境、评估与奖励、控制与安全、可观测性和训练桥九个维度。

把 Harness 配置看作状态、修改看作动作、执行结果看作反馈、变更放行看作更新，就能分析自动优化中的奖励作弊、灾难性遗忘和探索不足。

AEGIS 由同一个主 Agent 依次扮演 Digester、Planner、Evolver、Critic，分别压缩证据、规划探索、生成方案和审查声明。模型提议改动，类型与确定性规则决定是否放行。每个任务尝试两次，`pass@2` 只反映是否至少成功一次，因而可能漏掉真实成功率逐步下降的情况。[[raw/sources/应用工程/驾驭工程/Agent 的真正瓶颈不是模型，而是这层 Agent Harness｜HarnessX 全景解读#四角色进化流水线|四角色与放行条件]]

## 三类失败与变体隔离

- **验证器偏差**　GAIA 上的 Sonnet 4.6 同时新增 `WikiTextFetch`、调整提示词、回滚预算 Processor，通过率从 74.8% 升至 79.6%。部分成功来自验证器的格式漏洞，分数不能直接归因于检索质量。[[raw/sources/应用工程/驾驭工程/Agent 的真正瓶颈不是模型，而是这层 Agent Harness｜HarnessX 全景解读#GAIA 案例：一次跨三类修改|GAIA 奖励作弊]]
- **规则冲突**　tau3-Bench 电信任务连续加入提醒规则，前几次改动未触发二值约束。加入第六条后合规率从 94.7% 降至 80.7%，下降 14 个百分点。
- **探索不足**　ALFWorld 中的失败说明，局部调整可能错过其他有效方案。[[raw/sources/应用工程/驾驭工程/Agent 的真正瓶颈不是模型，而是这层 Agent Harness｜HarnessX 全景解读#消融、成本与失败分析|消融与失败分析]]

需求冲突时可隔离配置变体，按任务路由。GAIA 与 GPT-5.4 的全局配置初始和峰值均为 73.8%，最终降到 49.5%。采用变体隔离和集成路由后，峰值与最终值均为 87.4%，比初始基线高 13.6 个百分点。[[raw/sources/应用工程/驾驭工程/Agent 的真正瓶颈不是模型，而是这层 Agent Harness｜HarnessX 全景解读#二值闸门的盲区与变体隔离|峰值与最终值]]

## 协同训练的收益

Cross-Harness GRPO 把同一任务在不同版本下的轨迹放入同一奖励组，让配置变化提供不同的探索路径，再由模型学习高回报行为。论文图 5 使用 Qwen3.5-9B，对比协同训练与只优化 Harness。

| 子集 | 只优化 Harness 的峰值 | 协同训练峰值 | 末轮增量 |
| --- | ---: | ---: | ---: |
| GAIA 文本 | 37.4% | 41.7% | 3.4 个百分点 |
| WebShop | 49.0% | 54.0% | 4.0 个百分点 |

两条曲线的峰值平均相差约 4.7 个百分点。末轮增量反映最后一次迭代的差距。[[raw/sources/应用工程/驾驭工程/Agent 的真正瓶颈不是模型，而是这层 Agent Harness｜HarnessX 全景解读#第三层：模型与 Harness 协同进化|协同训练对照]]

## 评测范围与成本

论文表 4 覆盖五个基准与三个任务模型，15 个组合中有 14 个峰值改善，平均提高 14.5 个百分点，最高提高 44 个百分点。WebShop 和 tau3-Bench 的增益并未集中在最弱模型上。[[raw/sources/应用工程/驾驭工程/Agent 的真正瓶颈不是模型，而是这层 Agent Harness｜HarnessX 全景解读#整体结果与反向缩放|峰值与模型差异]]

四角色和单 Agent 进化器的最终准确率分别为 87.4% 与 86.4%，差异落在所报采样噪声范围内。相同预算下单 Agent 多用约 14% Token。GAIA 上前期消耗 107.8M Token，每次任务约省 83K Token，约 1,300 次调用后可摊平 Token 数。不同模型的单价可能不同，金额回本须另算。

所有提升都在进化任务上测量，没有独立留出测试集。实验只覆盖离散文本动作，由 Opus 4.6 驱动配置优化，协同训练还要求同时控制 Harness 与模型。因此这些结果不能直接外推为生产收益。

## 相关主题

- [[wiki/syntheses/驾驭工程：模型之外的 Agent Harness]]
- [[wiki/sources/驾驭工程：提示词、上下文、循环与评估的分工]]
- [[wiki/syntheses/循环工程：从逐轮操作到外部调度]]
- [[wiki/syntheses/评估工程：从通用基准到业务质量门]]
- [[wiki/syntheses/大模型后训练：从模仿到行为选择]]
