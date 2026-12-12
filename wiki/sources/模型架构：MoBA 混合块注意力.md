---
title: 模型架构：MoBA 混合块注意力
source: https://www.bilibili.com/video/BV1gkPieREDw
author: 唐国梁Tommy
published: 2025-02-25
ingested: 2026-09-03
updated: 2026-12-12
tags:
  - AI
  - 模型架构
  - 注意力机制
  - MoBA
  - 资料摘要
---

# 模型架构：MoBA 混合块注意力

来源　[[raw/sources/模型原理/模型架构/月之暗面发布面向大模型的MoBA（混合块注意力）架构 结合MoE和稀疏注意力 算法原理详解（2026-10-10 修订版）|月之暗面 MoBA 算法原理详解]]

MoBA（Mixture of Block Attention）把 Mixture of Experts 的动态路由思想引入注意力层。系统把上下文划分为 KV 块，为每个 Query 计算块级相关性。按论文脚注 3，Top-k 的总预算包括必选的当前块，可再选择至多 $k-1$ 个历史块。

当前块启用因果掩码，历史块可以完整读取。路由本身也不能访问未来块。实现先建立 Query 与 KV 块的映射，再重排 Query、使用可变长度 FlashAttention 计算、恢复顺序，并通过 online Softmax 合并当前块与历史块的输出。

## 计算成本与召回

设序列长 $N$、块长 $B$，每个 Query 最多选择 $k$ 个块。固定头数与维度时，密集注意力需要 $O(N^2)$ 计算。MoBA 用各块 Key 的均值做路由，完整块评分含 $O(N^2/B)$ 项，选块后的主注意力含 $O(NkB)$ 项。总体复杂度取决于 $B$ 和 $k$ 如何随序列增长。[MoBA v1 算法 1 与脚注 3](https://arxiv.org/pdf/2502.13189v1)

稀疏化的收益取决于块大小、Top-k、任务所需的跨块依赖和底层实现。块级路由先使用聚合表示筛选，因此仍需验证关键细节是否因粗粒度选择而丢失。

## Llama-8B-1M 的预填充实验

[论文 v1 第 3.3 节、表 2 与图 2、7](https://arxiv.org/pdf/2502.13189v1) 采用块长 4,096、Top-k 为 12 的配置。前 29 层使用 MoBA，最后 3 层保留全注意力。评测只在 Prefill 使用 MoBA，生成阶段恢复全注意力。

| 任务 | MoBA | 全注意力 |
| --- | ---: | ---: |
| RULER 128K | 0.7818 | 0.7849 |
| LongBench 32K | 0.4828 | 0.4821 |

在百万 Token 的 Needle-in-a-Haystack 实验中，检索整体保持高召回。第 3.4 节报告的最高 6.5 倍加速只计 1M Token 预填充时注意力层的前向计算，不能直接换算为端到端生成速度。多模态输入、复杂推理和关键跨块依赖需要单独评估。

## 与其他长序列方法的关系

MoBA 保留 Transformer，通过块级稀疏路由减少参与注意力的 KV。Memory Caching 面向递归模型，通过保存分段隐状态检查点增加可检索历史。两者都在效率与长程召回之间增加可调参数，但修改的是不同架构层。

应用层上下文工程决定哪些外部信息进入窗口，MoBA 则决定窗口内 Token 如何计算注意力，二者不能互相替代。

## 相关主题

- [[wiki/sources/模型架构：GQA、DSA 与 MSA 长上下文优化]]
- [[wiki/sources/长序列建模：Memory Caching]]
- [[wiki/sources/上下文工程：第二期 窗口与 Token]]
- [[wiki/syntheses/上下文工程：有限窗口中的信息治理]]
