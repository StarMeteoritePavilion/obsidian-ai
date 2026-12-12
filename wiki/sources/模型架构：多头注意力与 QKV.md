---
title: 模型架构：多头注意力与 QKV
source: https://www.bilibili.com/video/BV1of6cBAEuJ
author: 隔壁的程序员老王
published: 2026-02-05
ingested: 2026-09-04
updated: 2026-12-12
tags:
  - AI
  - 模型架构
  - 注意力机制
  - Transformer
  - 资料摘要
---

# 模型架构：多头注意力与 QKV

来源　[[raw/sources/模型原理/模型架构/多头注意力 MultiHeadAttention 是什么|多头注意力：从 Q、K、V 到上下文表示]]

多头注意力对当前子层表示执行多组独立的 Q、K、V 投影。每个头按自己的权重读取可见上下文，所有头的结果拼接后再通过输出投影 $W^O$。各头关注的模式由训练形成。

## 缩放点积注意力

用 $M$ 表示掩码，第 $i$ 个头的计算为

$$
H_i=\operatorname{softmax}_{\text{Key轴}}\left(\frac{Q_iK_i^T}{\sqrt{d_k}}+M\right)V_i.
$$

Softmax 对每个 Query、每个头沿 Key 轴归一化。因果掩码屏蔽未来，填充掩码屏蔽补齐位置。若整行都被屏蔽，常规归一化将失效。假设点积分量近似独立、均值为 0、方差为 1，点积方差会随 $d_k$ 增长。除以 $\sqrt{d_k}$ 有助于避免 Softmax 过度饱和。（[[raw/sources/模型原理/模型架构/多头注意力 MultiHeadAttention 是什么#从分数到上下文|缩放与掩码]]）

设批量为 $B$、序列长为 $T$、模型维度为 $d$、头数为 $h$。标准配置 $d_k=d_v=d/h$ 下，输入为 `[B,T,d]`，分头后为 `[B,h,T,d_k]`，分数为 `[B,h,T,T]`，聚合结果拼接回 `[B,T,h*d_v]`，再投影到 `[B,T,d]`。只有第一层入口直接接收词嵌入和位置信息，后续层使用前一层表示。（[[raw/sources/模型原理/模型架构/多头注意力 MultiHeadAttention 是什么#投影、分头与形状|形状]]、[[raw/sources/模型原理/模型架构/多头注意力 MultiHeadAttention 是什么#拼接之后还有输出投影|输出投影]]）

## 三种注意力的信息来源

Encoder 自注意力从同一编码层输入取得 Q/K/V，读取全部有效源位置。Decoder 因果自注意力读取当前及此前位置。交叉注意力的 Q 来自 Decoder，K/V 来自 Encoder，Query 与 Key 长度可以不同。（[[raw/sources/模型原理/模型架构/多头注意力 MultiHeadAttention 是什么#三种注意力的输入来源|输入与可见范围]]）

以三维向量为例，$(20,5,100)\cdot(60,70,80)=9550$。这只是缩放和掩码之前的一个点积。要得到该 Key 的权重，还须与同一 Query 对其他可见 Key 的缩放分数一起归一化。

## 相关主题

- [[wiki/sources/模型架构：正弦位置编码与注意力的顺序缺口]]
- [[wiki/sources/模型架构：RoPE 相对位置与旋转点积]]
- [[wiki/sources/模型架构：GQA、DSA 与 MSA 长上下文优化]]
- [[wiki/sources/模型架构：MoBA 混合块注意力]]
- [[wiki/sources/模型架构：MoE 稀疏专家路由]]
- [[wiki/sources/模型架构：Attention Residuals 层间选择性聚合]]
- [[wiki/sources/大语言模型：Token、Embedding 与 Latent Space]]
- [[wiki/syntheses/模型推理：从 Token、Latent 到多模态交错思维]]
- [[wiki/sources/模型推理优化：Token 成本、KV Cache 与缓存机制]]
