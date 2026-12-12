---
title: 模型推理优化：FlashAttention 算子融合、在线 Softmax 与 Tiling
source: https://www.bilibili.com/video/BV1TU8x6hEVb
author: 张司机在路上
published: 2026-08-23
ingested: 2026-09-14
updated: 2026-12-12
tags:
  - AI
  - FlashAttention
  - Attention
  - GPU
  - HBM
  - SRAM
  - Online Softmax
  - Tiling
  - 推理优化
  - 模型工程
  - 资料摘要
---

# 模型推理优化：FlashAttention 算子融合、在线 Softmax 与 Tiling

来源　[[raw/sources/模型工程/推理与服务/FlashAttention为什么又快又节省GPU显存？|FlashAttention 的计算与显存占用]]

## 核心结论

在无掩码稠密自注意力下，FlashAttention 仍计算全部 $n\times n$ 分数，主要收益来自减少 HBM I/O 和避免在 HBM 中物化完整分数与概率矩阵。Kernel Fusion 把点积、Softmax 和乘 $V$ 串成一个流程，Online Softmax 使最大值、分母与输出可以稳定地边扫描边更新，Tiling 再把单行递推扩展为多行分块并行。

## 存储约束

以 40 GB 版 A100 为例，片上 SRAM 合计约 20 MB、带宽约 19 TB/s，HBM 带宽约 1.5 TB/s。$Q$、$K$、$V$ 和 $O$ 的形状均为 $n\times d$，分数与概率矩阵则为 $n\times n$。长序列的完整分数矩阵放不进单个 SM 的 SRAM，逐阶段计算需要反复读写 HBM。分块后，每次只需在片上处理一小片分数。

## 在线递推

设 $x_i$ 为一行中的第 $i$ 个注意力分数，$v_i$ 为对应的 Value。扫描至第 $i$ 项时，最大值和归一化分母满足

$$
m_i=\max(m_{i-1},x_i)
$$

$$
d_i'=d_{i-1}'e^{m_{i-1}-m_i}+e^{x_i-m_i}
$$

归一化输出按相同基准更新。

$$
o_i'=o_{i-1}'\frac{d_{i-1}'e^{m_{i-1}-m_i}}{d_i'}+\frac{e^{x_i-m_i}}{d_i'}v_i
$$

最大值变化时，修正因子把已经累计的分母与输出换到新基准，无需重新读取此前所有元素。分块实现把 $m$、$d$ 和 $o$ 从标量或向量扩展为多行状态，每个分数 Tile 在 SRAM 中消费后立即丢弃。

## 训练用时与 HBM 读写量

- [论文 v2 表 2](https://arxiv.org/pdf/2205.14135v2) 在 8 张 A100 上训练 GPT-2 small。Hugging Face、Megatron-LM 和 FlashAttention 分别用时 9.5、4.7、2.7 天，OpenWebText 困惑度均为 18.2。
- 论文图 2 左图测量 GPT-2 medium 注意力前向与反向的 HBM 读写量，标准实现为 40.3 GB，FlashAttention 为 4.4 GB。两组测量的模型规模和指标不同。[[raw/sources/模型工程/推理与服务/FlashAttention为什么又快又节省GPU显存？#论文基准给出的结果|实验配置]]

## 相关主题

- [[wiki/sources/模型架构：多头注意力与 QKV]]
- [[wiki/sources/模型架构：KV Cache 显存公式与 MHA、MQA、GQA]]
- [[wiki/sources/模型推理优化：PagedAttention 分页、前缀共享与驱逐]]
- [[wiki/sources/AI 计算硬件：内存带宽、互联与软件生态]]
- [[wiki/syntheses/模型推理：从 Token、Latent 到多模态交错思维]]
- [[wiki/sources/模型推理优化：Continuous Batching 与 Ragged Batching]]
