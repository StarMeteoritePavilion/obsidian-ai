---
title: 模型架构：MoE 稀疏专家路由
source: https://www.bilibili.com/video/BV1CgZABxEcy
author: 隔壁的程序员老王
published: 2026-02-19
ingested: 2026-09-04
updated: 2026-12-12
tags:
  - AI
  - 模型架构
  - MoE
  - 混合专家
  - DeepSeek
  - 资料摘要
---

# 模型架构：MoE 稀疏专家路由

来源　[[raw/sources/模型原理/模型架构/MoE为什么这么快 —— 从小学数学到MoE 大模型进化史|MoE 的稀疏计算与模型容量]]

MoE 用多个较小 FFN 替换一个大型稠密 FFN，再由 Router 为每个 Token 选择少量路由专家并加权汇总。总参数决定模型可容纳的专家容量，激活参数更直接决定单次计算量。稀疏激活让模型扩大总容量，而不必让全部参数参与每个 Token 的计算。

## 从 FFN 到 MoE

线性层与非线性激活组成 FFN。当“老王爱”和“恋爱”中的“爱”拥有相同输入向量时，按位置独立执行的 FFN 会给出相同输出。Attention 先形成带有上下文的表示，再交给 FFN。Dense 模型用同一组庞大 FFN 参数处理所有 Token，MoE 则把 FFN 拆成多个 Expert，并加入 Router 动态选择。

[DeepSeek-V3 配置](https://huggingface.co/deepseek-ai/DeepSeek-V3/blob/e815299b0bcbac849fa540c768ef21845365c9eb/config.json) 的前 3 层使用稠密 FFN，后续每个 MoE 层有 256 个路由专家。每个 Token 选中其中 8 个，另有 1 个共享专家始终参与计算，负责承载通用知识。具体专家的分工随训练形成。

## 容量、计算量与损失

[DeepSeekMoE v1 表 6](https://arxiv.org/pdf/2401.06066v1) 在两种模型均训练 245B Token 的条件下给出以下结果。

| 模型 | 总参数 | 激活参数 | 每 4K Token 的 FLOPs | Pile Loss |
| --- | ---: | ---: | ---: | ---: |
| DeepSeek 67B Dense | 67.4B | 67.4B | 2057.5T | 1.905 |
| DeepSeekMoE 145B | 144.6B | 22.2B | 585.6T | 1.876 |

MoE 的总参数约为稠密基线的 2.15 倍，激活参数约为其 32.9%，每 4K Token 的 FLOPs 约为其 28.5%。端到端速度和服务价格还取决于硬件、通信、调度与计费方式。

[[wiki/sources/模型架构：DeepSeek V4 的长上下文与训练稳定性|DeepSeek V4]] 在训练出现损失尖峰时，临时用历史路由参数预先计算专家索引，减弱路由概率与专家更新之间的即时正反馈。SwiGLU Clamping 另行限制异常激活。

## 相关主题

- [[wiki/sources/模型架构：MoE 路由、Top-K 与负载均衡]]
- [[wiki/sources/模型架构：Linear、Activation 与 MLP]]
- [[wiki/sources/模型架构：多头注意力与 QKV]]
- [[wiki/sources/模型架构：MoBA 混合块注意力]]
- [[wiki/sources/大语言模型：Kimi K2 Thinking 的 MoE 架构与 Agent 训练]]
- [[wiki/sources/大语言模型：Qwen 3.5 的 MoE、混合注意力与应用演示]]
- [[wiki/syntheses/模型推理：从 Token、Latent 到多模态交错思维]]
