---
title: 模型推理优化：Continuous Batching 与 Ragged Batching
source: https://www.bilibili.com/video/BV1Nqp46GETj
author: 张司机在路上
published: 2026-10-09
ingested: 2026-10-09
updated: 2026-12-12
tags:
  - AI
  - Continuous Batching
  - Ragged Batching
  - KV Cache
  - Attention
  - 推理优化
  - 模型工程
  - 资料摘要
---

# 模型推理优化：Continuous Batching 与 Ragged Batching

来源　[[raw/sources/模型工程/推理与服务/Continuous Batching如何实现高并发推理|Continuous Batching 的高并发推理机制]]

连续批处理（Continuous Batching）按轮调度请求，不等长批处理（Ragged Batching）将同轮的有效 Token 紧密排列。前者减少请求结束后的空闲席位，后者减少补齐产生的计算。两者主要改善吞吐，单个请求的等待时间还取决于队列与负载。

## 按轮调度

小批量解码常受显存带宽限制，GPU 的计算单元可能仍有余量。最简单的静态批处理按最长输入补齐，等整批都生成结束标记 EOS 后再接收新请求。连续批处理在每轮前向结束后移出已完成请求、补入等待请求，因而可以在同一轮中混合新请求的 Prefill 和旧请求的 Decode。

## 三个请求的张量与缓存

设隐藏维度为 $d$。D 的 Prefill 输入形状为 $[4,d]$，B、C 的 Decode 输入各为 $[1,d]$。补齐到相同长度得到 $[3,4,d]$，首尾相接只需 $[6,d]$。LayerNorm、QKV 投影与 FFN 均按 Token 独立计算，可以直接处理拼接结果。[[raw/sources/模型工程/推理与服务/Continuous Batching如何实现高并发推理#不等长输入不要先补齐|补齐与拼接]]

| 请求 | 新增 Query | 已缓存 KV | 本轮可用 KV | 注意力分数形状 |
| --- | ---: | ---: | ---: | --- |
| D | 4 | 0 | 4 | $4\times4$，下三角可见 |
| B | 1 | 4 | 5 | $1\times5$ |
| C | 1 | 2 | 3 | $1\times3$ |

`cu_seqlens = [0, 4, 5, 6]` 给出三个请求在六行 Query 中的起止偏移。注意力内核分别读取本请求的历史与新增 KV，并对每个 Query 位置输出一行，合并后仍为 $[6,d]$。生成下一 Token 时使用各请求的末位置。跨请求及未来位置的注意力权重须为零，直接把 Softmax 前的分数置零仍会产生非零权重。[[raw/sources/模型工程/推理与服务/Continuous Batching如何实现高并发推理#Ragged Batching 只在本请求内做点积|掩码与输出]]

vLLM 和 SGLang 均支持连续批处理。具体内核的布局可以不同。KV 可按 [[wiki/sources/模型推理优化：PagedAttention 分页、前缀共享与驱逐|物理页]] 分块读取，每块用 [[wiki/sources/模型推理优化：FlashAttention 算子融合、在线 Softmax 与 Tiling|在线 Softmax]] 更新累积量。[[wiki/sources/模型推理优化：SGLang RadixAttention|RadixAttention]] 通过前缀树复用历史 KV，调度器则决定每轮运行哪些请求。[[raw/sources/模型工程/推理与服务/Continuous Batching如何实现高并发推理#用边界表把合并矩阵切回每个请求|请求边界与分块读取]]

## 相关主题

- [[wiki/sources/模型推理优化：KV Cache 与 Prompt Cache 的复用层级]]
- [[wiki/sources/模型架构：KV Cache 显存公式与 MHA、MQA、GQA]]
- [[wiki/syntheses/模型推理：从 Token、Latent 到多模态交错思维]]
