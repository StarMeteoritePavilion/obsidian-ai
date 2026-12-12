---
title: 模型架构：Attention Residuals 层间选择性聚合
source: https://www.bilibili.com/video/BV1MRX2B2ECg
author: 隔壁的程序员老王
published: 2026-04-02
ingested: 2026-09-04
updated: 2026-12-12
tags:
  - AI
  - 模型架构
  - 残差连接
  - Attention-Residuals
  - Kimi
  - 资料摘要
---

# 模型架构：Attention Residuals 层间选择性聚合

来源　[[raw/sources/模型原理/模型架构/注意力残差是什么？ [白话读论文]|Attention Residuals：让深层网络选择前序表示]]

AttnRes 沿深度轴选择历史子层输出，区别于沿序列轴读取 Token 的注意力。标准残差以固定系数 1 累加输出。Full AttnRes 让每个子层持有可训练 pseudo-query，对输入嵌入及此前子层输出打分，再沿前序层轴做 Softmax 聚合。（[[raw/sources/模型原理/模型架构/注意力残差是什么？ [白话读论文]#Full AttnRes：每层一个pseudo-query|Full 机制]]）

## 逐层选择历史输出

每个子层有自己的 pseudo-query，训练后参数固定。不同 Token 仍能得到不同权重，因为用作 Key 的历史子层输出随输入变化。打分前只对 Key 做 RMSNorm，Value 沿用原始子层输出。这样可以独立选择各子层贡献，避免把不同阶段的残差累积和反复纳入聚合。

权重构成凸组合，聚合结果的范数不超过所选输出的最大范数。被聚合输出自身仍可增长，因此权重和为 1 不构成整个网络无条件稳定的证明。

## Block AttnRes 与开销

Block AttnRes 将同块子层输出相加，保留已完成块的摘要与当前块部分和。每个 Attention 或 MLP 子层前都会查询输入嵌入、历史块和当前部分和。块边界只负责归档与重置。分块减少历史表示数量，同时牺牲对已完成块内各子层的独立选择。（[[raw/sources/模型原理/模型架构/注意力残差是什么？ [白话读论文]#Block AttnRes：保存块摘要，仍在每个子层前聚合|Block 与 Figure 2]]）

设共有 $L$ 个子层、$N$ 个块，隐藏维度为 $d$。对单个 Token，Full 的全深度查询计算量为 $O(L^2d)$，历史表示占 $O(Ld)$。Block 将两者分别降为 $O(LNd)$ 与 $O(Nd)$。训练时反向传播本就需要部分激活，实际额外显存还取决于激活重算、流水线和通信方式。

[AttnRes v1](https://arxiv.org/pdf/2603.15031v1) 以总参数 48B、激活参数 3B 的 Kimi Linear 为基础，训练 1.4T Token，报告层输出和梯度分布更均匀，所测下游任务也有改善。[[raw/sources/模型原理/模型架构/注意力残差是什么？ [白话读论文]#深度、显存与带宽的代价|开销与实验条件]]

[[wiki/sources/模型架构：DeepSeek V4 的长上下文与训练稳定性|DeepSeek V4 的 mHC]] 约束多通道残差的混合矩阵，AttnRes 则在历史子层或历史块中选择要聚合的表示。

## 相关主题

- [[wiki/sources/模型架构：Linear、Activation 与 MLP]]
- [[wiki/sources/模型架构：多头注意力与 QKV]]
- [[wiki/sources/模型架构：MoE 稀疏专家路由]]
- [[wiki/sources/大语言模型：Token、Embedding 与 Latent Space]]
- [[wiki/syntheses/模型推理：从 Token、Latent 到多模态交错思维]]
