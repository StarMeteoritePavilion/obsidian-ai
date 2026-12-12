---
title: 模型架构：简单而强大的 Transformer
source: https://www.bilibili.com/video/BV1NCgVzoEG9?p=6
author: 飞天闪客
published: 2025-07-21
ingested: 2026-10-10
updated: 2026-12-12
tags:
  - AI
  - Transformer
  - 注意力
  - 多头注意力
  - 模型原理
  - 资料摘要
---

# 模型架构：简单而强大的 Transformer

来源　[[raw/sources/模型原理/基础原理/简单而强大的 Transformer|简单而强大的 Transformer]]

Transformer 在词嵌入中加入位置信息，再通过可训练的 Q、K、V 投影读取上下文。设 $d_k$ 为每个 Key 的维度，在没有掩码时，标准缩放点积注意力为

$$
\mathrm{Attention}(Q,K,V)=\mathrm{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V.
$$

各头分别投影和聚合，拼接后再做一次输出映射。

$$
\mathrm{MultiHead}(Q,K,V)=\mathrm{Concat}(\mathrm{head}_1,\ldots,\mathrm{head}_h)W^O,
$$

其中 $\mathrm{head}_i=\mathrm{Attention}(QW_i^Q,KW_i^K,VW_i^V)$。按行排列词元时，$QK^T$ 的每一行对应一个 Query 对各个 Key 的分数。缩放后先屏蔽不可见位置，再用 Softmax 归一化。残差连接为信息和梯度提供跨层路径，归一化调节表示的数值尺度。[[raw/sources/模型原理/基础原理/简单而强大的 Transformer#标准结构里，注意力是主干|注意力与残差结构]] · [原始 Transformer 论文图 1 与第 3.1–3.2 节](https://arxiv.org/pdf/1706.03762v7)

## 从源文本到目标序列

Encoder 读取完整源文本。训练时 Decoder 接收右移一位的目标序列，用因果掩码屏蔽未来目标，再用自身的 Q 查询 Encoder 提供的 K 和 V。词表投影与 Softmax 将末端表示转换为下一词元的概率分布。

以将“I love you baby”翻译为“我爱你宝贝”为例，设词向量为 6 维、注意力有两个头。生成“我”之后，若“爱”和“喜”的概率分别为 0.7、0.2，其余候选合计 0.1，贪心解码会选择“爱”。这是给定分布下的选择规则。GPT 一类 Decoder-only 模型直接在已有前缀上生成，通常省去独立的编码器和对应的交叉注意力。

## 相关主题

- [[wiki/sources/模型架构：从词嵌入到 RNN]]
- [[wiki/sources/模型架构：多头注意力与 QKV]]
- [[wiki/sources/模型架构：Transformer 编码器、解码器与模型分支]]
- [[wiki/sources/模型架构：正弦位置编码与注意力的顺序缺口]]
- [[wiki/syntheses/模型推理：从 Token、Latent 到多模态交错思维]]
