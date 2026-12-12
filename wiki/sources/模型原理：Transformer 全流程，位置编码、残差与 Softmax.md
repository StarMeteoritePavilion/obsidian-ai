---
title: 模型原理：Transformer 全流程，位置编码、残差与 Softmax
source: https://www.bilibili.com/video/BV15z4C6SEHT?p=6
author: 飞天闪客
published: 2026-08-29
ingested: 2026-10-10
updated: 2026-12-12
tags:
  - AI
  - Transformer
  - 位置编码
  - 残差连接
  - Softmax
  - 模型原理
  - 资料摘要
---

# 模型原理：Transformer 全流程，位置编码、残差与 Softmax

原始资料　[[raw/sources/模型原理/基础原理/Transformer 全流程：位置编码、残差与 Softmax]]

## 核心结论

自回归 Transformer 解码器先把 Token ID 转成向量，再通过一组重复堆叠的模块融合上下文、变换各位置的特征。最终线性投影产生词表分数，Softmax 将分数归一化为下一个 Token 的概率分布。

## 位置、残差与归一化

1. **[[raw/sources/模型原理/基础原理/Transformer 全流程：位置编码、残差与 Softmax#位置编码补上远近|位置编码]]。** 在采用可训练绝对位置嵌入的结构中，把对应位置的向量加到 Token Embedding 上，再送入多头注意力。[[wiki/sources/模型架构：正弦位置编码与注意力的顺序缺口|正弦编码]]用固定函数构造位置向量，[[wiki/sources/模型架构：RoPE 相对位置与旋转点积|RoPE]] 则把相对位置信息引入 Query 与 Key 的点积。
2. **注意力与前馈层。** 多头注意力汇总可见位置的信息。例如“今天、天气、真”三个位置的权重可以为 $0.2,0.3,0.5$。前馈网络再对每个位置独立变换。两者组成可以重复堆叠的 Transformer Block。
3. **[[raw/sources/模型原理/基础原理/Transformer 全流程：位置编码、残差与 Softmax#残差是把输入再加回去|残差连接]]。** 子层输入与输出维度相同时，可以用 $y=x+g(wx+b)$ 把输入直接加到变换结果上，为信号和梯度保留直通路径。
4. **[[raw/sources/模型原理/基础原理/Transformer 全流程：位置编码、残差与 Softmax#归一化把数值收到更稳的范围|归一化]]。** 以均值和总体标准差做标准化时，向量 $(13,22,6,5,81,4,55,90)$ 的均值为 34.5，标准差约为 33.34。减去均值再除以标准差，得到约 $(-0.64,-0.37,-0.85,-0.88,1.39,-0.91,0.61,1.66)$。具体归一化算法、可学习参数和插入位置随架构而变。

## 从词表分数到生成概率

[[raw/sources/模型原理/基础原理/Transformer 全流程：位置编码、残差与 Softmax#线性投影出来的是 logits|输出层]]将每个候选的 logit $x_i$ 转成概率

$$
p_i=\frac{e^{x_i}}{\sum_j e^{x_j}},\qquad \sum_i p_i=1.
$$

若只有“求”“三连”“谢谢”“好”“帅”五个候选，logits 分别为 $4,2,1,5,3$，对应概率约为 $0.23,0.03,0.01,0.64,0.09$。“好”的概率最高。

词表 Softmax 沿候选 Token 归一化，决定输出分布。[[wiki/sources/模型原理：注意力，从加权求和到多头|注意力内部的 Softmax]] 则沿可见的 Key 位置归一化，决定每个 Value 对当前表示的贡献。

## 相关主题

- [[wiki/sources/模型原理：模型训练，预训练、后训练与思维链]]
- [[wiki/sources/模型原理：前馈神经网络与线性投影]]
- [[wiki/sources/模型原理：定义问题，预测下一个词]]
- [[wiki/sources/模型架构：简单而强大的 Transformer]]
- [[wiki/syntheses/模型推理：从 Token、Latent 到多模态交错思维]]
