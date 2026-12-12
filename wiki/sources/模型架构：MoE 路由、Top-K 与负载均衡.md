---
title: 模型架构：MoE 路由、Top-K 与负载均衡
source: https://www.bilibili.com/video/BV1HW4X6QEuh
author: 张司机在路上
published: 2026-08-30
ingested: 2026-09-14
updated: 2026-12-12
tags:
  - AI
  - MoE
  - 混合专家
  - Router
  - Top-K
  - 负载均衡
  - 模型架构
  - 模型原理
  - 资料摘要
---

# 模型架构：MoE 路由、Top-K 与负载均衡

来源　[[raw/sources/模型原理/模型架构/MoE混合专家架构如何让模型参数越做越大|MoE 混合专家与参数扩展]]

MoE 把稠密 FFN 扩展为多个 Expert，由 Router 为每个 Token 选择少量路径。总专家数可以增加模型容量，而每个 Token 的活跃专家数不必同比增加。模型总参数量与单 Token 活跃计算量因此需要分开统计。

## 一次前向如何选择专家

Router 为每个 Token 的候选专家打分，Top-K 选出分数最高的若干专家。Dispatch 把该 Token 的表示分发到选中路径，Expert 分别计算，Combine 按归一化后的选中权重合并各路结果。

[DeepSeek-V4-Pro 固定配置](https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro/blob/5607980f3a4b8ea0371b9f11e1848ac41f14979e/inference/config.json) 从 384 个路由专家中选择 6 个，[Kimi K3 报告 v2 第 2.3 节](https://arxiv.org/pdf/2607.24653v2) 从 896 个中选择 16 个。共享专家另计。固定激活数能限制专家计算量，实际耗时还受通信、存储和硬件利用率影响。

## Router 与梯度

路由打分可由 [[wiki/sources/模型架构：MoE 稀疏专家路由|线性层]] 或小型 FFN 完成。以 FFN 后接 Softmax 的 Top-1 路由为例，离散的 `argmax` 不可导。若把所选专家的原始概率乘到输出上，损失仍可沿这条连续的权重路径回传到 Router 的评分参数。

## 负载均衡

某个专家若在初始化时收到更多 Token，就有更多机会更新并进一步吸引路由，可能导致专家坍塌。设 $E$ 为专家数，$P_i$ 为 Router 分给专家 $i$ 的平均概率，$f_i$ 为该专家在 Top-1 分配中的实际选择频率。辅助损失用系数 $\alpha$ 控制均衡约束的强度。

$$
\operatorname{Auxiliary\ Loss}=\alpha E\sum_{i=1}^{E}f_iP_i
$$

取 $E=4$、$\alpha=1$，两种分配的结果如下。

| 分配 | 平均概率 $P$ | 选择频率 $f$ | 辅助损失 |
| --- | --- | --- | ---: |
| 集中 | `[0.58, 0.19, 0.11, 0.12]` | `[1, 0, 0, 0]` | $4\times0.58=2.32$ |
| 均衡 | `[0.28, 0.23, 0.27, 0.22]` | `[0.25, 0.25, 0.25, 0.25]` | $1.00$ |

两组数值说明集中路由如何受到额外惩罚。实际系数与均衡效果需要结合训练损失和各专家负载评估。

## 相关主题

- [[wiki/sources/模型架构：DeepSeek V4 的长上下文与训练稳定性]]
- [[wiki/sources/模型架构：Linear、Activation 与 MLP]]
- [[wiki/sources/模型架构：多头注意力与 QKV]]
- [[wiki/syntheses/模型推理：从 Token、Latent 到多模态交错思维]]
- [[wiki/syntheses/深层模型训练稳定性：残差、更新与路由]]
