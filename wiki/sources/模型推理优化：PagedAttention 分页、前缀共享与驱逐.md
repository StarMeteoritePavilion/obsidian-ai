---
title: 模型推理优化：PagedAttention 分页、前缀共享与驱逐
source: https://www.bilibili.com/video/BV1go836fECf
author: 张司机在路上
published: 2026-08-18
ingested: 2026-09-14
updated: 2026-12-12
tags:
  - AI
  - PagedAttention
  - vLLM
  - KV Cache
  - Prompt Caching
  - 推理优化
  - 模型工程
  - 资料摘要
---

# 模型推理优化：PagedAttention 分页、前缀共享与驱逐

来源　[[raw/sources/模型工程/推理与服务/PagedAttention帮vLLM把分页机制搬进大模型|vLLM 的 PagedAttention 分页机制]]

PagedAttention 将 KV Cache 切成固定大小的物理 Block，再用每个请求的 Block Table 把连续逻辑块映射到分散的 GPU 块。它不再为每个请求预留最大连续显存，也不要求请求使用的物理块相邻，因而缩小内部碎片和外部碎片。

在分页管理之上，启用自动前缀缓存的 vLLM 可以通过链式 Block Hash 命中相同前缀的完整物理块。命中后无需复制 KV，只需让两个 Block Table 指向同一 `KVCacheBlock` 并增加 `ref_cnt`。未命中的块才分配新物理空间并执行 Prefill。

## 核心数据结构

- `free_block_queue` 在 CPU 内存中组织空闲块元数据，每个节点是 `KVCacheBlock`。
- `KVCacheBlock` 保存 `block_id`、`ref_cnt`、`_block_hash`、空闲队列前后指针。vLLM v0.10.2 对应字段是 `prev_free_block` 和 `next_free_block`。
- `BlockPool` 通过哈希定位完整前缀块。在 vLLM v0.10.2 的同一组内，一个哈希可以对应多个物理块。[[raw/sources/模型工程/推理与服务/PagedAttention帮vLLM把分页机制搬进大模型#两张表连接前缀与物理块|前缀与物理块映射]]
- `req_to_blocks` 为每个请求保存按逻辑顺序排列的物理块列表。
- 在各层同构且 K、V 头维度相同时，每层单块的逻辑形状为 $[2,\text{block\_size},\text{num\_kv\_heads},\text{head\_dim}]$。

前缀键由前一块哈希与当前块 Token 串联而成，还可纳入 LoRA 标识和多模态输入哈希等条件。只有填满的块才具有稳定的完整块哈希。以每块 4 个 Token 为例，末块若只写入 `XYZ` 三个 Token，后续解码仍可继续填充，暂不能按完整块复用。若每块改为 16 个 Token，单段提示词仍只会在末块留下不足一块的空位。

## 回收不等于作废

`ref_cnt` 降至 0 时，物理块返回 `free_block_queue`。已缓存的完整块继续保留 KV 和哈希映射，在重新分配前仍可被其他请求命中。若该块即将被新内容覆盖，分配器才驱逐旧哈希。

vLLM v0.10.2 的常规释放流程将块逆序加入队尾。若按 0、1、3 排列的块一同释放，入队顺序为 3、1、0。此后若命中 0 和 1，它们会脱离空闲队列。下次实际分配的块号还取决于队列中原有的空闲块。[[raw/sources/模型工程/推理与服务/PagedAttention帮vLLM把分页机制搬进大模型#时刻 4：捡回空闲块并在覆盖时驱逐旧哈希|释放、复用与驱逐]]

[[wiki/sources/模型推理优化：SGLang RadixAttention|SGLang RadixAttention]] 通过分割树中的连续 Token 段定位公共前缀。两种机制都能减少重复 Prefill。[[wiki/sources/模型推理优化：Codex 自动前缀缓存|Codex 的缓存用量]] 相邻增加 512 Token，只反映计量结果，无法据此确定服务端实现或块大小。

## 相关主题

- [[wiki/sources/模型推理优化：Continuous Batching 与 Ragged Batching]]
- [[wiki/sources/模型推理优化：FlashAttention 算子融合、在线 Softmax 与 Tiling]]
- [[wiki/sources/模型架构：KV Cache 显存公式与 MHA、MQA、GQA]]
- [[wiki/sources/模型推理优化：Token 成本、KV Cache 与缓存机制]]
- [[wiki/syntheses/模型推理：从 Token、Latent 到多模态交错思维]]
