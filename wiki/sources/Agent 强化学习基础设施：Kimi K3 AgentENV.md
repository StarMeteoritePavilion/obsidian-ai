---
title: Agent 强化学习基础设施：Kimi K3 AgentENV
source: https://www.bilibili.com/video/BV1iXuH6UEd5
author: 唐国梁Tommy
published: 2026-08-06
ingested: 2026-09-03
updated: 2026-12-12
tags:
  - AI
  - 模型工程
  - 训练基础设施
  - AgentENV
  - 资料摘要
---

# Agent 强化学习基础设施：Kimi K3 AgentENV

原始资料：[[raw/sources/模型工程/计算基础设施/让AI学会“存档”！Kimi K3的5122万个Agent沙箱揭秘：Agent强化学习基础设施到底有多复杂？|AgentENV：长任务强化学习的环境快照与恢复]]

## 核心结论

AgentENV 用 Firecracker microVM 隔离并保存 Agent 正在操作的外部环境，包括文件系统、进程、内存和依赖。恢复长任务时还需接续另外两类状态。训练系统跟踪模型版本，推理系统管理消息历史、工具轨迹和 KV Cache。[[raw/sources/模型工程/计算基础设施/让AI学会“存档”！Kimi K3的5122万个Agent沙箱揭秘：Agent强化学习基础设施到底有多复杂？#长时程 Agent 需要保存三类状态|状态分工]]

## Partial Rollout 的暂停与更新条件

Kimi K3 技术报告 v2 第 4.1.2 节规定，每轮为 $N$ 个提示各采样 $K$ 条回答。总计 $NK$ 条轨迹中有 $\lambda NK$ 条完成时，系统暂停本轮生成。只有同一提示的 $K$ 条回答全部完成，该组才进入策略优化。未完成的轨迹下一轮优先恢复，这样可以减少整批更新等待少数长任务的时间。[[raw/sources/模型工程/计算基础设施/让AI学会“存档”！Kimi K3的5122万个Agent沙箱揭秘：Agent强化学习基础设施到底有多复杂？#Partial Rollout 如何缓解长尾延迟|调度条件]]

同一条轨迹可能跨越多个策略版本，旧策略生成的数据会逐渐偏离更新时的策略。模型侧通过逐 Token 正则化缓解这种离策略数据陈旧，环境侧负责恢复任务现场。[[raw/sources/模型工程/计算基础设施/让AI学会“存档”！Kimi K3的5122万个Agent沙箱揭秘：Agent强化学习基础设施到底有多复杂？#跨模型版本轨迹带来的 Off-Policy 问题|策略版本]]

## 沙箱生命周期与成本

- **Pause / Resume** 在等待模型时暂停沙箱并释放 CPU 和内存，收到下一步动作后恢复。部分工作负载中，等待模型推理的时间最高占沙箱生命周期的 98%。
- **Fork** 创建独立副本，允许在副本中测试和评分，避免改变原始轨迹。
- **Snapshot** 定期保存恢复点，增量检查点只记录修改过的内存页。快照仍占用存储空间。[[raw/sources/模型工程/计算基础设施/让AI学会“存档”！Kimi K3的5122万个Agent沙箱揭秘：Agent强化学习基础设施到底有多复杂？#Pause and Resume、Fork 与 Snapshot|沙箱操作]]

技术报告 v2 第 5.3.2 节给出的累计规模为 51,219,741 个沙箱、1,505,678 种镜像。检查点与恢复的最低延迟分别约为 133 毫秒和 49 毫秒。写时复制和页面缓存优化使分配给沙箱的账面内存最高达到物理内存的 6.5 倍。这些数字取决于 Kimi K3 的工作负载，累计沙箱数也不同于并发数。[[raw/sources/模型工程/计算基础设施/让AI学会“存档”！Kimi K3的5122万个Agent沙箱揭秘：Agent强化学习基础设施到底有多复杂？#让海量沙箱可承受的底层机制|存储与内存优化]]、[[raw/sources/模型工程/计算基础设施/让AI学会“存档”！Kimi K3的5122万个Agent沙箱揭秘：Agent强化学习基础设施到底有多复杂？#来源与版本|Kimi K3 技术报告]]

快照只能恢复本地 microVM。远程 API 调用、外部数据库事务和已发送的消息仍然有效，因此可恢复任务要为外部操作设计幂等键、操作日志和补偿流程。[[raw/sources/模型工程/计算基础设施/让AI学会“存档”！Kimi K3的5122万个Agent沙箱揭秘：Agent强化学习基础设施到底有多复杂？#快照边界：外部系统不会随 microVM 回滚|外部副作用]]

## 关联

- [[wiki/syntheses/大模型后训练：从模仿到行为选择]]
- [[wiki/syntheses/循环工程：从逐轮操作到外部调度]]
- [[wiki/syntheses/AI Agent：从工具调用到可信行动]]
- [[wiki/sources/大语言模型：Kimi K2 Thinking 的 MoE 架构与 Agent 训练]]
