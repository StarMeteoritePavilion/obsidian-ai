---
title: 模型架构：KV Cache 显存公式与 MHA、MQA、GQA
source: https://www.bilibili.com/video/BV1reKb6PEnw
author: 张司机在路上
published: 2026-07-21
ingested: 2026-09-14
updated: 2026-12-12
tags:
  - AI
  - KV Cache
  - Attention
  - MHA
  - MQA
  - GQA
  - 模型架构
  - 模型原理
  - 资料摘要
---

# 模型架构：KV Cache 显存公式与 MHA、MQA、GQA

来源　[[raw/sources/模型原理/模型架构/KV Cache真正在GPU上占用多少显存？多头注意力是什么？|KV Cache 的显存占用与多头注意力]]

KV Cache 保存每一层已经处理的 Token 对应的 Key 和 Value。若各层的 KV 头数、头维度和精度一致，单个请求保留全部历史时，缓存有效数据量为

$$
\text{KV Cache bytes}=2\times n\times d\times h_{kv}\times L\times \text{bytes per element}
$$

$n$ 是 Token 数，$d$ 是 Head Dimension，$h_{kv}$ 是 KV Head 数，$L$ 是 Decoder 层数，2 代表 Key 和 Value。上下文长度与 KV Cache 大小呈线性关系。MHA、MQA 和 GQA 的主要存储差异落在 $h_{kv}$。

## 三种 Attention 的存储取舍

- MHA 让每个 Query Head 保存独立 KV，因此 $h_{kv}$ 等于 Query Head 数。
- MQA 让所有 Query Head 共享一套 KV，因此 $h_{kv}=1$。
- GQA 将 Query Head 分组，组内共享 KV，使 $h_{kv}$ 介于两者之间。

当其他条件相同时，MQA 所需的 KV 存储最少，GQA 可以通过分组数调整共享程度。质量还取决于模型结构与训练，无法仅凭头数排序。

## Qwen3-8B 计算案例

[Qwen3-8B 固定配置](https://huggingface.co/Qwen/Qwen3-8B/blob/b968826d9c46dd6066d109eabc6255188de91218/config.json) 包含 36 层、32 个注意力头和 8 个 KV 头，每头 128 维。以 BF16 每元素 2 字节计，LMCache 算例中 $n=100{,}000$ 时共有 7,372,800,000 个 KV 元素，占 14,745,600,000 字节，即 14.7456 GB 或约 13.7329 GiB。

该配置的 `max_position_embeddings` 为 40,960。100,000 是容量估算的输入，实际运行还需支持相应的上下文扩展，并为其他显存开销留出余量。

## 相关主题

- [[wiki/sources/模型推理优化：FlashAttention 算子融合、在线 Softmax 与 Tiling]]
- [[wiki/sources/模型架构：多头注意力与 QKV]]
- [[wiki/sources/模型架构：GQA、DSA 与 MSA 长上下文优化]]
- [[wiki/sources/模型推理优化：Token 成本、KV Cache 与缓存机制]]
- [[wiki/syntheses/模型推理：从 Token、Latent 到多模态交错思维]]
- [[wiki/syntheses/长上下文模型架构：共享、筛选、压缩与可增长记忆]]
