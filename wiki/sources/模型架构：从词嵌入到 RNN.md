---
title: 模型架构：从词嵌入到 RNN
source: https://www.bilibili.com/video/BV1NCgVzoEG9?p=5
author: 飞天闪客
published: 2025-07-21
ingested: 2026-10-09
updated: 2026-12-12
tags:
  - AI
  - 词嵌入
  - 词向量
  - RNN
  - 模型原理
  - 资料摘要
---

# 模型架构：从词嵌入到 RNN

来源　[[raw/sources/模型原理/基础原理/从词嵌入到 RNN|从词嵌入到 RNN]]

词 ID 只用于区分词条。若词表有 10 万个词，one-hot 向量也有 10 万维，且不同词的向量相互正交。训练得到的稠密词嵌入可用点积或余弦比较相似度，单个维度通常没有固定的自然语言含义。按列存储时，每个词 ID 对应嵌入矩阵的一列。[[wiki/sources/模型原理：词向量与嵌入矩阵|按行查表]] 则使用转置后的排布。

## 句长与输入宽度

“他、开心、我、就、生气”共 5 个词，每词 300 维。按词序展平得到 1,500 维向量，各词位置仍有区别，但输入宽度随句长变化。RNN 每步只读取一个词向量，每个时间步使用相同的状态更新规则。[[raw/sources/模型原理/基础原理/从词嵌入到 RNN#整句展平后，输入宽度随句长变化|展平与状态传递]]

## 递归更新隐藏状态

设 $X^{\langle t\rangle}$ 是当前词向量，$h^{\langle t-1\rangle}$ 是上一时刻隐藏状态。RNN 的隐藏状态和输出分别满足

$$
h^{\langle t\rangle}=g_1(W_{xh}X^{\langle t\rangle}+W_{hh}h^{\langle t-1\rangle}+b_h),
\qquad y^{\langle t\rangle}=g_2(W_{hy}h^{\langle t\rangle}+b_y).
$$

$W_{xh}$ 映射当前输入，$W_{hh}$ 传递历史状态，$W_{hy}$ 把当前状态映射到输出。每一步都依赖前一步，因此时间维度上的计算有先后顺序。较早的信息要经过多次状态更新才能影响远处输出，长距离依赖容易丢失。[[raw/sources/模型原理/基础原理/从词嵌入到 RNN#隐藏状态把前一个词带下去|状态更新与权重]]

## 相关主题

- [[wiki/sources/模型架构：简单而强大的 Transformer]]
- [[wiki/sources/模型架构：从全连接矩阵到卷积神经网络]]
- [[wiki/sources/大语言模型：Token、Embedding 与 Latent Space]]
- [[wiki/sources/模型原理：从函数到神经网络]]
- [[wiki/syntheses/模型推理：从 Token、Latent 到多模态交错思维]]
