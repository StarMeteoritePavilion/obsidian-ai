---
title: 模型推理优化：SGLang RadixAttention
source: https://www.bilibili.com/video/BV1e9h969EJk
author: 张司机在路上
published: 2026-09-26
ingested: 2026-09-26
updated: 2026-12-12
tags:
  - AI
  - SGLang
  - RadixAttention
  - Radix Tree
  - KV Cache
  - Prompt Caching
  - 推理优化
  - 模型工程
  - 资料摘要
---

# 模型推理优化：SGLang RadixAttention

来源　[[raw/sources/模型工程/推理与服务/SGLang的核心注意力机制 RadixAttention|SGLang 的 RadixAttention]]

SGLang 使用 Radix Tree 组织不同请求的公共前缀。树节点保存连续 Token 段及其 KV Cache 物理槽位下标。命中公共前缀后，系统跳过该部分 Prefill，只计算未命中的后缀。节点分割会拆分 Token 序列和下标列表，GPU 中的 KV 数据留在原位。

每层分别预分配 K、V 缓存，`free_pages` 存放空闲槽位下标。显存不足时，可用按 `last_access_time` 排列的最小堆选择叶子，优先回收引用计数为零且最久未访问的叶子。并发中的活跃请求仍持有引用，可以保护相应前缀。[SGLang 论文第 3 节](https://arxiv.org/pdf/2312.07104v2) · [[raw/sources/模型工程/推理与服务/SGLang的核心注意力机制 RadixAttention#物理槽位与空闲池|物理槽位与空闲池]]

## 四个请求如何共享槽位

以下分词、时间与槽位编号用于说明树的变化。[[raw/sources/模型工程/推理与服务/SGLang的核心注意力机制 RadixAttention#四个时刻中的匹配、分割与淘汰|前缀匹配、节点分割与淘汰]]

| 时刻 | 请求 | 共享与分配 |
| --- | --- | --- |
| 0 | 为什么我的代码会报错 | 5 个 Token 均未命中，分配 1–5 |
| 1 | 为什么显存老是不够用 | 拆出“为什么”，复用 1，新增 6–9 |
| 2 | 为什么我的代码这么慢 | 再拆出“我的代码”，复用 1–3，新增 10–11 |
| 3 | 为什么我的代码不能编译 | 沿现有边复用 1–3，释放 6–9 后分配 6、7 |

时刻 1 的两个叶子访问时间均为 1。时刻 2 分割后，“会报错”和“这么慢”的访问时间均为 2，“显存老是不够用”仍为 1。第四个请求缺少空间时，后者是可回收叶子中最久未访问的一个，因而先释放 6–9。

## 前缀组织与请求调度

[[wiki/sources/模型推理优化：PagedAttention 分页、前缀共享与驱逐|vLLM 的自动前缀缓存]] 用固定块的链式哈希查表，RadixAttention 沿树上的连续 Token 段查找最长公共前缀。两者都减少重复 Prefill，实际速度还取决于工作负载与实现。[[wiki/sources/模型推理优化：Continuous Batching 与 Ragged Batching|连续批处理]] 负责决定每轮换入、移出哪些请求，可与前缀复用组合。

## 相关主题

- [[wiki/sources/模型推理优化：KV Cache 与 Prompt Cache 的复用层级]]
- [[wiki/sources/模型架构：KV Cache 显存公式与 MHA、MQA、GQA]]
- [[wiki/syntheses/模型推理：从 Token、Latent 到多模态交错思维]]
