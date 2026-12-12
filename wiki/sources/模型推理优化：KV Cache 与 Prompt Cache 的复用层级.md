---
title: 模型推理优化：KV Cache 与 Prompt Cache 的复用层级
source: https://www.bilibili.com/video/BV1DsG76AEEc
author: 张司机在路上
published: 2026-05-24
ingested: 2026-09-14
updated: 2026-12-12
tags:
  - AI
  - Transformer
  - Attention
  - KV Cache
  - Prompt Caching
  - Prefill
  - Decode
  - 推理优化
  - 模型工程
  - 资料摘要
---

# 模型推理优化：KV Cache 与 Prompt Cache 的复用层级

来源　[[raw/sources/模型工程/推理与服务/提示词缓存里到底存了什么？和KV Cache有什么区别？|提示词缓存与 KV Cache 的关系]]

KV Cache 保留当前请求已经处理的输入和输出 Token 的 Key 与 Value，使解码时只需计算新增位置。Prompt Cache 将稳定前缀的 KV 状态留给后续请求复用。命中前缀能跳过对应的预填充，新增后缀和本次回答仍需计算。

## 注意力为什么只缓存 K 和 V

标准缩放点积注意力可写为

$$
\operatorname{Attention}(Q,K,V)
=\operatorname{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V
$$

对 $n$ 个 Token、$d$ 维向量，$Q$ 为 $n\times d$，$K^T$ 为 $d\times n$，$V$ 为 $n\times d$，分数矩阵为 $n\times n$。Prefill 批量建立输入前缀的 K／V。Decode 每步产生新的 Query、Key、Value，新 Query 读取历史及当前位置的 K／V。因果掩码限制了各行可读取的范围。

Query 只在当前生成步骤使用一次，Key 与 Value 则会被后续每一步重复读取，因此 KV Cache 保存 K／V 而不保存历史 Query。

## 复用范围与成本

- **请求内**　Prefill 初始化输入的 K／V，Decode 逐步追加。固定维度、历史长度为 $n$ 时，每步从重算全部历史注意力的 $O(n^2)$ 降为一个新 Query 扫描已有 K／V 的 $O(n)$。请求结束后解除引用，完整前缀块仍可能保留。[[wiki/sources/模型推理优化：PagedAttention 分页、前缀共享与驱逐#回收不等于作废|引用与物理块回收]]
- **跨请求**　若前缀及缓存条件完全匹配，可直接使用此前的 K／V。把命中部分的重复 Prefill 记为 $O(1)$ 只表示省去了该段注意力重算。查找缓存、读取显存、调度、后缀计算和解码都占用时间。

## 多轮用量与缓存寿命

在一次 [[wiki/sources/Claude Code：多轮对话的前缀缓存与 Token 成本|Claude Code 多轮请求]] 中，首轮写入 48,654 Token，第二轮读取这 48,654 Token 并新增写入 24 Token。读取量对应复用的前缀，模型仍需为第二轮生成答案。

[[wiki/sources/Claude Code：模型、工具、注入与 TTL 的缓存命中边界|Claude Code 的缓存有效期]] 有默认 5 分钟与可选 1 小时两种设置。有效期（TTL）决定条目能保留多久，最近最少使用（LRU）策略则决定空间不足时先淘汰谁。平台公开的 TTL 无法确定服务端具体采用哪种淘汰策略。

## 相关主题

- [[wiki/sources/模型推理优化：Codex 自动前缀缓存]]
- [[wiki/sources/模型推理优化：Token 成本、KV Cache 与缓存机制]]
- [[wiki/sources/模型架构：KV Cache 显存公式与 MHA、MQA、GQA]]
- [[wiki/syntheses/模型推理：从 Token、Latent 到多模态交错思维]]
- [[wiki/syntheses/上下文工程：有限窗口中的信息治理]]
