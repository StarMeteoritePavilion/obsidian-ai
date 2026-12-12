---
title: Agent 记忆：MemRL 运行时强化学习
source: https://www.bilibili.com/video/BV18twWzuELh
author: 唐国梁Tommy
published: 2026-03-14
ingested: 2026-09-03
updated: 2026-12-12
tags:
- AI
- 应用工程
- 记忆工程
- Agent
- 强化学习
- 资料摘要
---

# Agent 记忆：MemRL 运行时强化学习

原始资料：[[raw/sources/应用工程/AI Agent/AI Agent终于能边用边学了？MemRL这篇论文太有工程价值了！MemRL给出新解法，提出无参数化Runtime Learning|冻结权重的记忆效用学习：MemRL 无参数化 Runtime Learning]]

## 核心结论

MemRL 冻结语言模型权重，用环境奖励更新情景记忆的历史效用（Q-value）。语义相近的经验在不同环境下可能产生相反效果。把执行结果计入后续检索排序，可以在运行时调整记忆选择，减少反复微调的算力成本及灾难性遗忘风险。[[raw/sources/应用工程/AI Agent/AI Agent终于能边用边学了？MemRL这篇论文太有工程价值了！MemRL给出新解法，提出无参数化Runtime Learning#记忆困境：语义相关不等于功能实用|相关性与效用]]

## 两阶段检索与反馈更新

每条记忆包含意图、经验和 Q-value。论文 v2 第 4.2 节用两个阶段选择记忆。[[raw/sources/应用工程/AI Agent/AI Agent终于能边用边学了？MemRL这篇论文太有工程价值了！MemRL给出新解法，提出无参数化Runtime Learning#两阶段检索：从语义匹配到 Q-value 决策|检索公式]]

1. 先按余弦相似度过滤未过阈值的条目，再取相似度最高的至多 $k_1$ 条。候选为空时不注入记忆。
2. 在候选池内对相似度和 Q-value 分别做 z-score 标准化。按 $(1-\lambda)\widehat{\mathrm{sim}}+\lambda\widehat{Q}$ 排序，取前 $k_2$ 条注入提示词。$\lambda$ 越大，历史效用的权重越高。

冻结模型据此生成动作。环境返回奖励 $r$ 后，控制器只更新当前动作使用的记忆，按 $Q(m)\leftarrow Q(m)+\alpha(r-Q(m))$ 调整效用，再把轨迹摘要、意图与初始 Q-value 写为新记忆。相似度阈值只控制召回，低效记忆的淘汰需要另设规则。[[raw/sources/应用工程/AI Agent/AI Agent终于能边用边学了？MemRL这篇论文太有工程价值了！MemRL给出新解法，提出无参数化Runtime Learning#反馈更新：效用更新、冷启动与淘汰机制|反馈与写回]]

## 实验与限制

论文 v2 表 1 的累计成功率指 10 轮中至少成功一次的任务占比。实验覆盖 HLE、BigCodeBench、ALFWorld 和 Lifelong Agent Bench，后者分 OS 与 DB 两列。MemRL 的平均累计成功率为 79.8%，MemP 为 76.0%，相差 3.8 个百分点。ALFWorld 从 91.9% 升至 98.1%，OS 从 74.2% 升至 80.4%，各提高 6.2 个百分点。作者另列的 WebArena、ALFWorld、SciWorld 和 InterCode 与该表的任务集不同，以上增幅只适用于论文表 1。[[raw/sources/应用工程/AI Agent/AI Agent终于能边用边学了？MemRL这篇论文太有工程价值了！MemRL给出新解法，提出无参数化Runtime Learning#实验结果与边界|任务与统计口径]]

附录 F 在 HLE 上比较了同样需要推理和总结的 MemRL 与 MemP。MemRL 平均每题约 32K Token，两者用量与每轮运行时间相近。成本结论限于 HLE 和该基线。系统效果还依赖可靠奖励、记忆规模管理与冲突处理。多 Agent 共享记忆时，错误经验可能跨实例传播。[[raw/sources/应用工程/AI Agent/AI Agent终于能边用边学了？MemRL这篇论文太有工程价值了！MemRL给出新解法，提出无参数化Runtime Learning#实验结果与边界|成本与适用范围]]

## 关联

- [[wiki/syntheses/上下文工程：有限窗口中的信息治理]]
- [[wiki/syntheses/大模型后训练：从模仿到行为选择]]
- [[wiki/sources/大模型后训练：SKILLRL 技能增强强化学习]]
- [[wiki/sources/长序列建模：Memory Caching]]
