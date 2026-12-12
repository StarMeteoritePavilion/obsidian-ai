---
title: 大语言模型：Qwen 3.5 的 MoE、混合注意力与应用演示
source: https://www.bilibili.com/video/BV1BCZBBSEJj
author: 唐国梁Tommy
published: 2026-02-20
ingested: 2026-09-04
updated: 2026-12-12
tags:
  - 模型专题
  - AI
  - 模型原理
  - 大语言模型
  - Qwen-3.5
  - MoE
  - 多模态
  - Agent
  - 资料摘要
---

# 大语言模型：Qwen 3.5 的 MoE、混合注意力与应用演示

原始资料　[[raw/sources/模型原理/模型专题/Qwen 3.5 为何爆火？ 从架构到应用：MoE、混合注意力、Agent 工作流一次讲透|Qwen 3.5 为何爆火？]]

## 核心结论

Qwen3.5-397B-A17B 用稀疏 MoE 将 397B 的总容量与每个 Token 约 17B 的激活参数分开。线性注意力层承担大部分序列处理，全注意力层周期性建模远距离关系。激活参数量反映部分计算开销，显存、通信、端到端时延与价格还取决于部署方式。

## 架构与上下文

[官方模型卡](https://huggingface.co/Qwen/Qwen3.5-397B-A17B/blob/8472618112abcbd45acbcdc58436aff4233c23f7/README.md)列出 201 种语言和方言。语言模型的隐藏维度为 4,096，补齐后的嵌入表有 248,320 行。每个 MoE 层从 512 个路由专家中为每个 Token 选择 10 个，另有 1 个共享专家。

[模型卡与配置所列的 60 层](https://huggingface.co/Qwen/Qwen3.5-397B-A17B/blob/8472618112abcbd45acbcdc58436aff4233c23f7/config.json)按 15 个周期排列，每个周期先用 3 层 Gated DeltaNet，再用 1 层门控全注意力。[[raw/sources/模型原理/模型专题/Qwen 3.5 为何爆火？ 从架构到应用：MoE、混合注意力、Agent 工作流一次讲透#混合注意力：在线性成本与长程依赖之间取舍|两类注意力]]分别占 45 层和 15 层，即 75% 和 25%。

| 配置 | 上下文长度 |
| --- | --- |
| 开放模型原生窗口 | 262,144 Token |
| 开放模型扩展配置 | 1,010,000 Token |
| 托管版 Qwen3.5-Plus | 模型卡标为默认 1M，作者所列上限为 1,048,576 Token |

作者报告，在 32K、256K 上下文下，Qwen3.5-397B-A17B 的解码吞吐分别为 Qwen3-Max 的 8.6 倍和 19.0 倍。硬件和并发条件未完整披露，作者所称 60% 的成本降幅也缺少明确基线，无法直接用于部署预算。

## 训练与视觉任务

按作者描述的[[raw/sources/模型原理/模型专题/Qwen 3.5 为何爆火？ 从架构到应用：MoE、混合注意力、Agent 工作流一次讲透#强化学习、并行环境与多 Token 预测|训练方案]]，模型在 20,000 个并行环境中进行异步强化学习，目标是改进多步规划和工具调用。多 Token 预测（MTP）让一次前向传播预测多个 Token。各项设计的独立增益缺少对应消融实验。

[[raw/sources/模型原理/模型专题/Qwen 3.5 为何爆火？ 从架构到应用：MoE、混合注意力、Agent 工作流一次讲透#原生多模态与视觉 Agent|Early Fusion]] 从预训练阶段共同处理文本和视觉 Token。作者列出的图像分辨率上限为 $1344\times1344$，应用包括 PDF、图表和界面理解。视觉 Agent 可以识别按钮、输入框与菜单，规划点击、输入和滑动等动作。

[[raw/sources/模型原理/模型专题/Qwen 3.5 为何爆火？ 从架构到应用：MoE、混合注意力、Agent 工作流一次讲透#网页端多模态演示|网页端案例]]中，太阳系图片描述符合作者判断。对同一段库里投篮视频，一次运行正确识别 5 次投篮且全部命中，并在错误诱导下坚持判断，另一次曾误判为 7 次。运行间差异表明计数能力仍需重复评测。

## API 调用与执行责任

[[raw/sources/模型原理/模型专题/Qwen 3.5 为何爆火？ 从架构到应用：MoE、混合注意力、Agent 工作流一次讲透#通过阿里云百炼和 Cline 调用 API|三维太阳系网页案例]]通过阿里云百炼接入模型。在 VS Code 的 Cline 中选择 `OpenAI Compatible`，配置 DashScope 的 Base URL、API Key 和模型名 `qwen3.5-plus`，再使用 Act 模式执行任务。模型负责理解和生成，[[wiki/syntheses/驾驭工程：模型之外的 Agent Harness|Cline 等 Harness]] 管理工具、文件和执行流程，交付质量取决于实际运行和验收结果。

比较长上下文方案时，可将这一[[wiki/syntheses/模型推理：从 Token、Latent 到多模态交错思维#表示机制、RAG 推理扩展与执行优化是三条轴|混合注意力结构]]与[[wiki/syntheses/长上下文模型架构：共享、筛选、压缩与可增长记忆#先压缩再筛选|压缩后筛选历史信息]]的路线分开评估。

## 相关主题

- [[wiki/sources/模型架构：MoE 稀疏专家路由]]
- [[wiki/sources/模型架构：GQA、DSA 与 MSA 长上下文优化]]
- [[wiki/sources/大语言模型：Kimi K2 Thinking 的 MoE 架构与 Agent 训练]]
