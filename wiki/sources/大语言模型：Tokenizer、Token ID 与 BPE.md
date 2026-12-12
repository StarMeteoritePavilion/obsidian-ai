---
title: 大语言模型：Tokenizer、Token ID 与 BPE
source: https://www.bilibili.com/video/BV1LjTX6ZEJV
author: 张司机在路上
published: 2026-07-06
ingested: 2026-09-13
updated: 2026-12-12
tags:
  - AI
  - Token
  - Tokenizer
  - BPE
  - 基础原理
  - 模型原理
  - 资料摘要
---

# 大语言模型：Tokenizer、Token ID 与 BPE

原始资料　[[raw/sources/模型原理/基础原理/Codex里token是啥？文字是如何变成token的|Codex里token是啥？文字是如何变成token的]]

## 核心结论

[[raw/sources/模型原理/基础原理/Codex里token是啥？文字是如何变成token的#Tokenizer 的两步工作|Tokenizer]] 把文本切分成 Token，再把每个 Token 映射为词表中的整数 ID。ID 用于查找[[wiki/sources/模型原理：词向量与嵌入矩阵|嵌入矩阵]]的行，得到 Transformer 处理的连续向量。生成时，模型给词表内的候选打分，选出的 Token ID 再解码为文本。

## 分词粒度与 BPE

- **整词切分**通常让序列较短，但词表大，未登录词（OOV）可能只能映射到 `[UNK]`。
- **字符切分**可以用较小的词表拼出新词，代价是语义单元被拆散、序列变长。标准全注意力的成对计算量随长度平方增长，稀疏、线性或混合注意力需按具体结构估算。
- **子词切分**用较大的单元表示常见组合，用较小的单元拼出罕见词，在覆盖范围、词表大小和序列长度之间折中。

OpenAI 的 `tiktoken` 使用[[raw/sources/模型原理/基础原理/Codex里token是啥？文字是如何变成token的#BPE 怎样建立和应用词表|字节对编码（BPE）]]。训练时反复统计相邻单元，合并最高频的一对，并记录合并顺序。推理时按已学到的合并规则处理新文本。Token 的边界还受字符编码、预分词、特殊 Token 和具体词表影响，因此没有固定的字符数或单词数换算关系。

## Codex 的输出计量

同一次 GPT-5.5 对话中，[[raw/sources/模型原理/基础原理/Codex里token是啥？文字是如何变成token的#Codex 输出文本与计量 Token|三次响应]]的计量结果如下。

| 可见输出重新分词 | API 返回的 `usage.output_tokens` | 差值 |
| ---: | ---: | ---: |
| 15 | 19 | 4 |
| 11 | 15 | 4 |
| 4 | 8 | 4 |

作者把差额解释为系统开销。三个样本不足以将 4 个 Token 当作其他请求或版本的固定开销。核算费用应使用实际模型的 API 统计，[[wiki/sources/Codex：请求结构、服务端通信与 Token 计量|输入端]]还需计入系统规则、运行时注入、项目上下文与工具定义。

## 相关主题

- [[wiki/sources/大语言模型：Token、Embedding 与 Latent Space]]
- [[wiki/syntheses/模型推理：从 Token、Latent 到多模态交错思维]]
- [[wiki/syntheses/上下文工程：有限窗口中的信息治理]]
