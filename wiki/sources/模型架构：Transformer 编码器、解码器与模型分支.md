---
title: 模型架构：Transformer 编码器、解码器与模型分支
source: https://www.bilibili.com/video/BV1k6yWBEEmH
author: 隔壁的程序员老王
published: 2025-10-30
ingested: 2026-09-04
updated: 2026-12-12
tags:
  - AI
  - 模型架构
  - Transformer
  - Encoder
  - Decoder
  - 资料摘要
---

# 模型架构：Transformer 编码器、解码器与模型分支

来源　[[raw/sources/模型原理/模型架构/Transformer如何成为AI模型的地基|Transformer 架构导论：Encoder、Decoder 与生成模型]]

原始 Transformer 用 Encoder 编码整个源序列，Decoder 结合源表示与已生成的目标 Token 预测下一项。原始结构采用 Post-LN，在残差相加后归一化，Pre-LN 则把归一化放到子层之前。各层的隐藏表示随上下文变化，单个维度通常没有固定词义。[[raw/sources/模型原理/模型架构/Transformer如何成为AI模型的地基#原始Encoder：编码全部源文本|原始 Encoder]]

## 三种架构路线

| 架构 | 可见上下文 | 常用训练目标 | 输出与用途 |
| --- | --- | --- | --- |
| Encoder—Decoder | Encoder 读取源序列。Decoder 读取源表示与已有目标 | 条件序列预测 | 翻译、摘要等输入到输出转换 |
| Decoder-only | 当前及此前 Token | 下一个 Token 预测 | 自回归文本或结构化生成 |
| Encoder-only | 全部有效输入，按任务屏蔽部分 Token | 如 BERT 的遮盖 Token 恢复 | 分类、实体提取等表示任务 |

Decoder-only 通常省去读取 Encoder 输出的交叉注意力。Encoder-only 常用于表示学习，也能作为生成系统中的编码组件。[[raw/sources/模型原理/模型架构/Transformer如何成为AI模型的地基#三类Transformer的职责|三种模型分支]]

训练时将正确目标序列右移一位，因果掩码屏蔽未来标签，从而并行计算各位置的损失。自回归推理依赖刚生成的 Token，须逐步推进。源输入不变时，一次翻译的各解码步骤可以复用同一份 Encoder 输出。[[raw/sources/模型原理/模型架构/Transformer如何成为AI模型的地基#训练不等于逐次运行完整生成|训练与推理]]

## 生成与采样

对 $T>0$，温度采样的概率满足 $p_i\propto e^{z_i/T}$，其中 $z_i$ 是词元分数。$T=0$ 不能直接代入此式，是否采用贪心选择由接口约定。Top-K 保留分数最高的固定数量候选，例如 $K=1$ 或 $K=2$。Top-P 按累计概率阈值保留候选集。两者在解码时改变选择范围，无需重训模型。[[raw/sources/模型原理/模型架构/Transformer如何成为AI模型的地基#解码补充：Temperature、Top-K与Top-P|采样定义]]

输出越长通常带来更多串行生成步骤。API 价差还取决于平台、模型、硬件、缓存与并发，不能仅由架构推导报价。

## 相关主题

- [[wiki/sources/模型架构：Linear、Activation 与 MLP]]
- [[wiki/sources/模型架构：多头注意力与 QKV]]
- [[wiki/sources/模型架构：RoPE 相对位置与旋转点积]]
- [[wiki/sources/大语言模型：Token、Embedding 与 Latent Space]]
- [[wiki/sources/模型推理优化：Token 成本、KV Cache 与缓存机制]]
- [[wiki/syntheses/模型推理：从 Token、Latent 到多模态交错思维]]
