---
title: 大语言模型：Token、Embedding 与 Latent Space
source:
  - https://www.bilibili.com/video/BV1oNv8BPE2m
  - https://www.bilibili.com/video/BV1ABRyBqEoR
author:
  - 隔壁的程序员老王
  - 唐国梁Tommy
published: 2026-01-08
ingested: 2026-09-03
updated: 2026-12-12
tags:
  - 基础原理
  - AI
  - 模型原理
  - 大语言模型
  - Token
  - Embedding
  - Latent-Space
  - RAG
  - 资料摘要
---

# 大语言模型：Token、Embedding 与 Latent Space

原始资料　[[raw/sources/模型原理/基础原理/Token、Embedding 与 Latent Space：文本表示与生成|Token、Embedding 与 Latent Space：文本表示与生成]]

## 核心结论

语言模型通过离散 Token 接收和生成文本，在连续向量上完成主要计算。[[raw/sources/模型原理/基础原理/Token、Embedding 与 Latent Space：文本表示与生成#Token Embedding、隐藏状态与logits|每一步的表示]]都有特定位置和用途。定位模型行为时，需要说明观察的是嵌入、残差、层内激活、注意力缓存还是输出分数。

| 位置 | 表示与用途 |
| --- | --- |
| 分词 | Tokenizer 将文本转为 Token ID。编号相邻不保证语义相近。 |
| 嵌入 | 按 ID 读取 Token Embedding 矩阵的一行，得到该位置的初始向量。 |
| 层间计算 | 残差流累积注意力和前馈层的写入，形成依赖上下文的隐藏状态。层内激活是具体计算步骤的中间值。 |
| 注意力 | KV Cache 保存可供后续位置复用的 Key 和 Value。加法式位置编码可直接加到输入嵌入，[[wiki/sources/模型架构：RoPE 相对位置与旋转点积\|RoPE]] 则旋转 Query 和 Key。 |
| 解码 | 输出投影为词表中每个候选生成 logit。采用温度采样时，先按温度缩放 logits，再做 Softmax 并采样。 |

## 嵌入矩阵与检索向量

[[raw/sources/模型原理/基础原理/Token、Embedding 与 Latent Space：文本表示与生成#Tokenizer与Token ID|查表]]等价于独热向量乘嵌入矩阵，无需显式构造独热输入。[[wiki/sources/模型原理：词向量与嵌入矩阵|GPT-2 示例]]与 GPT-2 XL 的词表同为 50,257 项，前者使用 768 维嵌入，后者按[配置文件](https://huggingface.co/openai-community/gpt2-xl/blob/main/config.json)使用 1,600 维嵌入。预训练向量是否继续更新取决于训练设置。

[[raw/sources/模型原理/基础原理/Token、Embedding 与 Latent Space：文本表示与生成#Token Embedding与RAG Embedding|RAG Embedding]] 通常将整个句子或段落聚合为检索向量，训练目标和使用粒度都与生成模型的逐 Token 嵌入不同。检索模型可以采用不同架构。分词本身也有[[raw/sources/模型原理/基础原理/Token、Embedding 与 Latent Space：文本表示与生成#三类替代固定分词的路线|替代路线]]，如 BLT 的字节动态分块、SuperBPE 的跨空格长单元、T-Free 的字符 n-gram，节省幅度要按任务和模型测量。

## 内部表示能解释什么

稀疏自编码器（SAE）尝试用稀疏特征重构隐藏状态，Circuit Tracing 进一步追踪特征间的计算路径。[[wiki/sources/大语言模型：Abliteration 与拒绝方向干预|拒绝方向研究]]对 13 个模型分别估计残差方向，再用双向干预与无害问题的输出分布检验其作用。由局部激活推断行为，需要说明层、Token 位置和干预结果。单看最终文本难以判断错误来自分词、检索、指令、内部计算还是采样。

[[raw/sources/模型原理/基础原理/Token、Embedding 与 Latent Space：文本表示与生成#Latent Reasoning：隐藏步骤仍然需要计算|Coconut 与 Soft Thinking]] 将部分中间步骤保留在连续状态中。可见 Token 变少后，隐藏步骤仍需前向计算，总 FLOPs 与延迟未必下降，逐步审计也更困难。

## 相关主题

- [[wiki/sources/大语言模型：Tokenizer、Token ID 与 BPE]]
- [[wiki/sources/模型架构：Transformer 编码器、解码器与模型分支]]
- [[wiki/sources/模型架构：Linear、Activation 与 MLP]]
- [[wiki/sources/模型架构：多头注意力与 QKV]]
- [[wiki/syntheses/模型推理：从 Token、Latent 到多模态交错思维]]
