---
title: 模型训练：过拟合、正则化与 Dropout
source: https://www.bilibili.com/video/BV1NCgVzoEG9?p=3
author: 飞天闪客
published: 2025-07-21
ingested: 2026-10-09
updated: 2026-12-12
tags:
  - AI
  - 过拟合
  - 泛化
  - 正则化
  - Dropout
  - 模型训练
  - 资料摘要
---

# 模型训练：过拟合、正则化与 Dropout

来源　[[raw/sources/模型原理/基础原理/调教神经网络的方法|调教神经网络的方法]]

训练损失下降而未见样本上的表现变差，是过拟合的典型信号。评估泛化能力时，需要用训练之外的样本衡量模型对新数据的适应程度。

可以降低模型复杂度、增加样本，或在保持标签含义的前提下用旋转、翻转、裁剪、加噪声做数据增强。训练时还可以提前停止、约束参数大小，或用 Dropout 降低对特定激活的依赖。

## L1 与 L2 正则化

在原损失上分别增加以下两种惩罚项，可得到 L1 和常用的平方 L2 正则化。

$$
\lambda\sum |w_i|\quad\text{与}\quad\lambda\sum w_i^2
$$

$\lambda$ 控制正则化强度，与学习率、批量大小一样属于超参数。L2 范数为 $\sqrt{\sum_i w_i^2}$，这里的惩罚项使用它的平方。[[raw/sources/模型原理/基础原理/调教神经网络的方法#训练也可以提前停，或给参数加惩罚|提前停止与参数惩罚]]

## Dropout 在训练和评估时的差异

[Srivastava、Hinton 等人](https://jmlr.org/papers/v15/srivastava14a.html) 提出在训练时随机丢弃单元及其连接。[PyTorch 2.7.0 的 `nn.Dropout`](https://github.com/pytorch/pytorch/blob/v2.7.0/torch/nn/modules/dropout.py#L35) 在训练时以概率 $p$（$0\leq p<1$）将输入张量元素置零，并将保留值乘以 $1/(1-p)$，维持输出的期望尺度。可训练权重始终保留。切换到评估模式后，Dropout 为恒等映射。

## 相关主题

- [[wiki/sources/模型训练：损失函数、梯度下降与反向传播]]
- [[wiki/sources/模型训练：梯度下降与均方误差]]
- [[wiki/sources/模型架构：从全连接矩阵到卷积神经网络]]
- [[wiki/sources/模型原理：从函数到神经网络]]
- [[wiki/sources/模型架构：Linear、Activation 与 MLP]]
- [[wiki/syntheses/模型推理：从 Token、Latent 到多模态交错思维]]
