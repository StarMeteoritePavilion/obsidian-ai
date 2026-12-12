---
title: 模型架构：Linear、Activation 与 MLP
source: https://www.bilibili.com/video/BV1i5koBtEUU
author: 隔壁的程序员老王
published: 2025-11-13
ingested: 2026-09-04
updated: 2026-12-12
tags:
  - 基础原理
  - 模型原理
  - AI
  - 模型架构
  - Transformer
  - Linear
  - MLP
  - 资料摘要
---

# 模型架构：Linear、Activation 与 MLP

来源　[[raw/sources/模型原理/基础原理/从Linear到MLP AI模型的数学本质【Transformer结构拆解】|Linear、MLP 与 Transformer 前馈网络]]

带偏置的 Linear 实现仿射映射，省去偏置时是线性映射。直接串联多个 Linear 仍可合并为一次仿射变换。在线性层之间加入 ReLU、Sigmoid、tanh 或 GELU 等非线性激活函数，才能组成可以拟合复杂函数的 FFN／MLP。Transformer 的 Feed Forward 模块建立在这类结构之上。

## 仿射映射与参数训练

在 $y=Wx+b$ 中，$W$ 是输入特征的权重矩阵，$b$ 是偏置。若输入是各类活动的数量，矩阵的两行可分别对应热量与耗时。GPT-2 XL 的输出投影则把 1,600 维隐藏表示映射为 50,257 个词元分数。[[wiki/sources/模型原理：定义问题，预测下一个词|另一种 GPT-2 配置]] 使用 768 维隐藏表示和 `768→3072→768` 的 FFN，输出仍有 50,257 个词元分数。

手写参数可以逐项解释，大模型的参数由训练获得。反向传播求出损失对参数的梯度，普通梯度下降沿负梯度方向更新。训练完成只说明整组参数能够实现相应映射，不代表每个数字都具有稳定、可读的单独含义。

## 非线性激活与拟合能力

两个仿射函数复合得到 $W_2(W_1x+b_1)+b_2=(W_2W_1)x+(W_2b_1+b_2)$，仍无法拟合先上升、再趋平、最后下降的曲线。ReLU 以 $\max(0,x)$ 引入转折。Sigmoid 与 tanh 更平滑，但输入绝对值较大时容易饱和，梯度很小。GELU 还能保留部分负值信号。

标准 ReLU、Sigmoid、tanh 和 GELU 本身都没有可训练参数。门控 FFN 另有投影矩阵，例如 SwiGLU 使用两路输入投影和一路输出投影。[[raw/sources/模型原理/基础原理/从Linear到MLP AI模型的数学本质【Transformer结构拆解】#Transformer 中的位置|Transformer 的前馈结构]]

用 2,000 条随机训练数据拟合三段曲线时，可采用 `1→128→256→1` 三个 Linear，前两层后接 ReLU。计入每个输出神经元的偏置，参数量为 $(1+1)\times128+(128+1)\times256+(256+1)\times1=33{,}537$。[[raw/sources/模型原理/基础原理/从Linear到MLP AI模型的数学本质【Transformer结构拆解】#MLP/FFN：前馈网络的组成|拟合示例]]

## 相关主题

- [[wiki/sources/模型架构：Transformer 编码器、解码器与模型分支]]
- [[wiki/sources/模型训练：PyTorch 手写数字识别实战]]
- [[wiki/sources/模型训练：梯度下降与均方误差]]
- [[wiki/sources/模型架构：多头注意力与 QKV]]
- [[wiki/sources/模型架构：MoE 稀疏专家路由]]
- [[wiki/sources/模型架构：Attention Residuals 层间选择性聚合]]
- [[wiki/sources/大语言模型：Token、Embedding 与 Latent Space]]
- [[wiki/syntheses/模型推理：从 Token、Latent 到多模态交错思维]]
- [[wiki/sources/模型原理：从函数到神经网络]]
