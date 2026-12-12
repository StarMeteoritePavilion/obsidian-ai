---
title: 模型训练：PyTorch 手写数字识别实战
source:
  - https://www.bilibili.com/video/BV1ypUkB7Eki
  - https://www.bilibili.com/video/BV1SdBcB7EtG
author:
  - 隔壁的程序员老王
published: 2025-11-27
ingested: 2026-09-04
updated: 2026-12-12
tags:
  - AI
  - 模型工程
  - PyTorch
  - MNIST
  - 资料摘要
---

# 模型训练：PyTorch 手写数字识别实战

来源　[[raw/sources/模型工程/训练与后训练/用 PyTorch 搭建并训练 MNIST 手写数字识别模型|用 PyTorch 搭建并训练 MNIST 手写数字识别模型]]

MNIST 手写数字分类把 $28\times28$ 的灰度图映射到 10 个类别。网络采用 `784→256→128→10` 三个 Linear 层，前两层后接 ReLU，末层直接输出未归一化的类别分数（Logits）。

## 数据处理与参数更新

1. `Dataset` 按索引提供图像和标签。`to_tensor` 将本例的八位 PIL 灰度图转换为 `[1, 28, 28]` 浮点张量，将像素除以 255 缩放到 $[0,1]$，再用 `flatten()` 展为 784 个特征。[[raw/sources/模型工程/训练与后训练/用 PyTorch 搭建并训练 MNIST 手写数字识别模型#展平归一化与批量加载|归一化与数据划分]]
2. `DataLoader` 随机组建每批 50 张的训练数据。每轮覆盖全部 60,000 张训练图，测试集按顺序每批读取 1,000 张。
3. 每批先用 `optimizer.zero_grad()` 清空旧梯度，前向计算后将 Logits 与整数标签直接传给 `CrossEntropyLoss`。执行 `loss.backward()` 求梯度，再由 `optimizer.step()` 用学习率 0.01 的 Adam 更新参数。[[raw/sources/模型工程/训练与后训练/用 PyTorch 搭建并训练 MNIST 手写数字识别模型#CrossEntropyLoss、梯度与优化器|训练循环]]
4. 测试时用 `eval()` 设置评估模式，在 `no_grad()` 中关闭梯度记录。对 `[batch, 10]` 的输出用 `argmax(dim=1)` 提取各图类别。需要概率时再沿类别维做 Softmax。

## 独立测试与保存加载

实验环境为 macOS 26.4.1 arm64、Python 3.14.4、PyTorch 2.14.0、torchvision 0.29.0。CPU 使用 4 线程与 float32，随机种子为 42。训练 5 轮后，在 10,000 张独立测试图上平均损失为 0.14691142849624156，正确 9,635 张，准确率 **96.35%**。

将 `state_dict` 保存后载入同架构模型，固定 1,000 张测试图的预测类别全部一致，Logits 最大绝对误差为 0.0。结果适用于上述运行条件，其他硬件和版本可能产生不同数值。[[raw/sources/模型工程/训练与后训练/用 PyTorch 搭建并训练 MNIST 手写数字识别模型#独立测试与保存加载结果|测试与重载结果]]

## 相关主题

- [[wiki/sources/模型训练：梯度下降与均方误差]]
- [[wiki/syntheses/深层模型训练稳定性：残差、更新与路由]]
