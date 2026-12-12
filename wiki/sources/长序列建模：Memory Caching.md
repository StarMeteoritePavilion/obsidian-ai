---
title: 长序列建模：Memory Caching
source: https://www.bilibili.com/video/BV1GHP4zZESk
author: 唐国梁Tommy
published: 2026-03-06
ingested: 2026-09-02
updated: 2026-12-12
tags:
  - AI
  - 模型架构
  - 长序列建模
  - Memory Caching
  - 资料摘要
---

# 长序列建模：Memory Caching

来源　[[raw/sources/模型原理/模型架构/RNN不再“金鱼记忆”！一篇论文讲透Memory Caching，Mamba长上下文终于能打了|Memory Caching 与递归模型的长程记忆]]

Memory Caching 为递归模型保存分段状态，让可查询的历史容量随段数增长。它缓解固定大小的递归状态难以保留长程信息的问题，代价是额外存储和检索。密集 Transformer 的 KV Cache 则随历史长度线性增长，训练和 Prefill 含平方级注意力计算，缓存 K/V 后 Decode 的单步扫描为线性计算。[[raw/sources/模型原理/模型架构/RNN不再“金鱼记忆”！一篇论文讲透Memory Caching，Mamba长上下文终于能打了#先分清状态容量与计算量|状态容量与计算量]]

## 分段写入和查询

序列按固定长度切段并保存段末状态。当前 Token 查询段内在线记忆和已完成的历史段，由跨段聚合器组合结果。段间可以接续上一段的终态，也可以独立初始化。训练时梯度是否跨段传播取决于实现。缓存状态与截断梯度是两个不同选择。[[raw/sources/模型原理/模型架构/RNN不再“金鱼记忆”！一篇论文讲透Memory Caching，Mamba长上下文终于能打了#分段写入、缓存与查询|分段状态与训练]]

分段器、段内递归模块和跨段聚合器可以分别配置，因而可接入 Linear Attention、Mamba、Titans 等内部结构不同的记忆模块。RAG 与摘要压缩则在应用层决定哪些外部信息进入当前窗口。

## 四种跨段聚合策略

- **Residual Memory**　等权聚合所有段的查询结果。
- **Gated Residual Memory（GRM）**　按当前 Token 与各段摘要的相关性动态加权。
- **Memory Soup**　先混合各段的记忆参数，再执行一次查询。
- **Sparse Selective Caching（SSC）**　对全部段摘要评分，只加载和查询 Top-k 状态。固定 $k$ 限制了大状态的读取数，评分与选段开销仍随段数增加。[[raw/sources/模型原理/模型架构/RNN不再“金鱼记忆”！一篇论文讲透Memory Caching，Mamba长上下文终于能打了#四种聚合策略|四种聚合策略]]

若第 $s$ 段的记忆为 $M_s$，查询为 $q$，两种路径采用相同权重 $w_s$，且查询算子对记忆参数线性，则 GRM 与 Memory Soup 满足

$$
\sum_s w_s(M_s q)=\left(\sum_s w_sM_s\right)q.
$$

DLA、Titans 等深度或非线性记忆通常不具备该线性条件。先加权混合多个 MLP 的参数再计算，与先分别计算各 MLP 的输出再加权求和，可能得到不同结果。[[raw/sources/模型原理/模型架构/RNN不再“金鱼记忆”！一篇论文讲透Memory Caching，Mamba长上下文终于能打了#GRM 与 Memory Soup 何时等价|等价条件]]

## 段长与检索成本

设序列长 $L$、段长 $S$、每份记忆占用 $m$、查询一份记忆的成本为 $c$。维度固定时，缓存规模约为 $O(Lm/S)$，遍历全部历史段的单步额外成本约为 $O(Lc/S)$，全序列聚合含 $O(L^2c/S)$ 项。短段保留更多检查点，长段需要把更多历史压入单个状态。只有在段长为 1、特定向量值且无 Value 的记忆形式下，论文第 3.5 节才推导出门控全局注意力。

Fenwick 树式对数分段减少访问段数，使全序列复杂度含 $O(L\log L)$ 项。与等长分段相比，部分很长的历史只保留一个状态。论文将该组消融中的召回劣势归因于这种分辨率分配。[[raw/sources/模型原理/模型架构/RNN不再“金鱼记忆”！一篇论文讲透Memory Caching，Mamba长上下文终于能打了#段长、容量与树状分段|段长与树状分段]]

## 长程检索与常识推理

[Memory Caching v1](https://arxiv.org/html/2602.24281v1) 表 2 的 S-NIAH-3（UUID）16K 实验中，加入 GRM 后，DLA 从 4.0% 升至 18.2%，Titans（LMM）从 21.2% 升至 32.2%，两者仍低于 Transformer 的 40.8%。

表 1 的常识推理实验另用 1.3B 参数、100B 训练 Token、4K 训练上下文和默认段长 256。Titans 加 GRM 为 58.33%，自身基线为 56.82%，Samba 为 54.46%，Transformer++ 为 53.19%。两组实验的任务和训练条件不同。[[raw/sources/模型原理/模型架构/RNN不再“金鱼记忆”！一篇论文讲透Memory Caching，Mamba长上下文终于能打了#论文实验支持什么|实验设置与结果]]

## 相关主题

- [[wiki/syntheses/上下文工程：有限窗口中的信息治理]]
- [[wiki/sources/上下文工程：第二期 窗口与 Token]]
- [[wiki/sources/上下文工程：第五期 上下文工程压缩]]
- [[wiki/sources/模型架构：MoBA 混合块注意力]]
