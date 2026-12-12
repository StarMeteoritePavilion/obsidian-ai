---
title: 多模态模型：ViT 图像分块与编码
source: https://www.bilibili.com/video/BV1TFG56XERd
author: 隔壁的程序员老王
published: 2026-05-28
ingested: 2026-09-04
updated: 2026-12-12
tags:
  - 视觉与多模态
  - AI
  - 模型原理
  - 多模态模型
  - Vision Transformer
  - ViT
  - 资料摘要
---

# 多模态模型：ViT 图像分块与编码

原始资料　[[raw/sources/模型原理/视觉与多模态/大模型如何看懂图片 ViT Vision Transformer|大模型如何看懂图片 ViT Vision Transformer]]

## 核心结论

Vision Transformer（ViT）把图像切成图块，将每块投影成一个向量，加上位置信息后送入 Transformer 编码器。自注意力让每块的表示包含全图上下文。分类任务可以读取汇总向量，需要定位细节的任务则可以保留各图块的特征。

## 从像素到图块特征

RGB 图片每个像素含三个通道值。[[raw/sources/模型原理/视觉与多模态/大模型如何看懂图片 ViT Vision Transformer#像素输入|像素数量]]由长宽决定，$244\times244$ 的图片有 59,536 个像素、178,608 个标量。以另一张 $224\times224$ 的彩色图片为例，[[raw/sources/模型原理/视觉与多模态/大模型如何看懂图片 ViT Vision Transformer#Patchify（图块化）|切分前后]]的标量总数不变。

| 计算对象 | 结果 |
| --- | --- |
| 输入 | $224\times224=50{,}176$ 个像素，共 150,528 个标量 |
| 每块 | $16\times16\times3=768$ 个标量 |
| 图块数 | 每边 14 块，共 $14\times14=196$ 块 |
| 分类序列 | 196 个投影后的图块向量加 1 个 Class Token，共 197 个位置 |

[[raw/sources/模型原理/视觉与多模态/大模型如何看懂图片 ViT Vision Transformer#线性投影与位置编码|线性投影]]把展平的图块映射到模型的隐藏维度。位置编码保留各块的排列关系。[[raw/sources/模型原理/视觉与多模态/大模型如何看懂图片 ViT Vision Transformer#Transformer Encoder|编码器]]允许每个位置关联全部有效图块，因此眼睛附近的局部特征可以结合耳朵、毛发等其他区域的信息。输出是融合了上下文的数字向量。

## 编码器与多模态输入

[[raw/sources/模型原理/视觉与多模态/大模型如何看懂图片 ViT Vision Transformer#来源与版本|原始 ViT]] 使用 Class Token 汇总分类信息。语言模型可以只取图块特征，本例对应 196 行，也可以先做池化。[[raw/sources/模型原理/视觉与多模态/大模型如何看懂图片 ViT Vision Transformer#多模态接口与语言模型|模态接口]]负责把视觉特征接入语言模型。经 Projector 或 Q-Former 处理后，视觉表示可以与文本嵌入拼接。采用交叉注意力的模型则可单独读取视觉特征。

视觉编码器还可以采用 CNN 或混合结构。选择[[wiki/sources/多模态模型：架构、数据、推理与检索#架构与数据|编码器和接口]]时，需结合任务对空间细节的要求、可用上下文和训练数据，同一架构的图块数与分类序列长度也不能混用。

## 相关主题

- [[wiki/sources/模型架构：Transformer 编码器、解码器与模型分支]]
- [[wiki/sources/模型架构：多头注意力与 QKV]]
- [[wiki/sources/大语言模型：Token、Embedding 与 Latent Space]]
- [[wiki/sources/图像重建：DLSS 与 FSR 的时序超分辨率]]
- [[wiki/syntheses/模型推理：从 Token、Latent 到多模态交错思维]]
