---
title: AI 计算硬件：内存带宽、互联与软件生态
source: https://www.bilibili.com/video/BV1MjN16oE84
author: 隔壁的程序员老王
published: 2026-07-16
ingested: 2026-09-04
updated: 2026-12-12
tags:
  - AI
  - 模型工程
  - 计算硬件
  - NVIDIA
  - 资料摘要
---

# AI 计算硬件：内存带宽、互联与软件生态

原始资料：[[raw/sources/模型工程/计算基础设施/英伟达的护城河究竟是什么？|英伟达的护城河究竟是什么？]]

## 核心结论

- CPU可以执行模型运算；单请求大模型推理常先受参数读取带宽限制，批量增大后计算吞吐的重要性上升。
- HBM缩短数据路径并提高带宽；模型跨卡后，推理传递激活，训练还需要同步梯度，因此互联成为另一层瓶颈。
- NVIDIA优势来自HBM、GPU、NVLink与CUDA、cuBLAS、cuDNN、框架适配和开发习惯共同形成的生态，不是单一硬件指标。

## 限制

文中硬件数字是指定模型、精度和设备下的教学估算。量化、批量、算子、框架和整机配置都会改变结果；没有厂商报价页支持的价格不作为结论。

## 关联

- [[wiki/sources/AI 计算硬件：从 DDR 到 HBM 的带宽、堆叠与良率|DDR 与 HBM]] 从单线速率和并行位宽解释短距离布线的作用，补充堆叠容量、散热与良率的取舍。该文用 70B 模型假设性地估算读取时间，本篇用 405B 模型说明批量请求如何共享参数搬运。两例的设备和数据量见 [[wiki/syntheses/模型推理：从 Token、Latent 到多模态交错思维#容量、带宽与实际搬运量|推理带宽估算]]。
- [[wiki/syntheses/模型推理：从 Token、Latent 到多模态交错思维]]
- [[wiki/sources/模型推理优化：Token 成本、KV Cache 与缓存机制]]
- [[wiki/sources/模型推理优化：FlashAttention 算子融合、在线 Softmax 与 Tiling]]
