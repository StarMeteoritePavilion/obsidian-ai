---
title: AI 计算硬件：DRAM、内存墙与 HBM 封装
source: https://www.bilibili.com/video/BV1v3CVzsEa2
author: 隔壁的程序员老王
published: 2026-12-10
ingested: 2026-12-10
updated: 2026-12-10
tags:
  - AI
  - 模型工程
  - 计算硬件
  - DRAM
  - HBM
  - 资料摘要
---

# AI 计算硬件：DRAM、内存墙与 HBM 封装

原始资料：[[raw/sources/模型工程/计算基础设施/DDR HBM内存有什么区别]]

## 核心结论

- **DRAM 按行激活和恢复**。字线控制整行晶体管，位线检测并恢复各列电容的状态。电容也会自行漏电，因此各行需要定期刷新。见 [[raw/sources/模型工程/计算基础设施/DDR HBM内存有什么区别#DRAM 如何存储与刷新数据|单元与动态刷新]]。
- **接口峰值带宽由数据线数量与单线速率共同决定**。取对应接口的总宽度时，DDR4-3200 为 25.6 GB/s、DDR5-6400 为 51.2 GB/s，64 位 LPDDR5X 的示例约为 85 GB/s。RTX 5090 汇集 16 颗 GDDR7 芯片，总宽度 512 位，带宽约 1.8 TB/s。单条内存、单颗芯片和整张卡的数字分别对应各自的接口范围。见 [[raw/sources/模型工程/计算基础设施/DDR HBM内存有什么区别#DDR、LPDDR 与 GDDR 如何提高带宽|接口与规格口径]]。
- **读权重的时间可以用数据量除以带宽估算**。在每步从显存完整读取权重的假设下，70B 参数各占 2 字节，需要搬运 140 GB。按 1.8 TB/s 峰值，单步仅权重读取约需 78 毫秒。算例假设权重能放入显存，而 RTX 5090 的实际容量为 32 GB。见 [[raw/sources/模型工程/计算基础设施/DDR HBM内存有什么区别#大模型生成为什么会遇到内存墙|内存墙算例]]。
- **HBM 通过宽接口和立体堆叠同时处理布线与容量约束**。硅中介层在 GPU 与堆栈之间提供短而密的线路，硅通孔连接堆栈各层。资料按 HBM4 单堆栈 2,048 位、单线 8 Gb/s 算得约 2 TB/s。NVIDIA Rubin 的 288 GB 与 19.2 TB/s 是该产品的整颗 GPU 规格。堆栈散热和制造良率分别影响运行与成本。见 [[raw/sources/模型工程/计算基础设施/DDR HBM内存有什么区别#HBM 用硅中介层和堆叠拓宽接口|封装与散热]]、[[raw/sources/模型工程/计算基础设施/DDR HBM内存有什么区别#HBM 为什么昂贵|成本讨论]]。

## 适用范围

- 78 毫秒是由参数量、精度和标称峰值带宽推得的读取时间下界。作者对计算耗时的估计未给出测量配置。实际生成还受批量、算子实现和内存访问影响，与 [[wiki/sources/AI 计算硬件：内存带宽、互联与软件生态|参数读取与批量复用]] 的分析一并使用。
- 作者称当时的 AI 计算卡均采用 HBM。NVIDIA 的 RTX PRO 6000 Blackwell Server Edition 产品页明确将 AI 列为用途，并列出 96 GB GDDR7。HBM 的封装优势适用于资料所讨论的高带宽场景，选型应按具体型号和工作负载判断。[NVIDIA 产品页](https://www.nvidia.com/en-us/data-center/rtx-pro-6000-blackwell-server-edition/)
- SK 海力士的 80% 是报道中的良率目标。三星的 35% 与约 10% 分别是作者转述的工艺良率与样品良率，测量口径由各自报道决定。开场价格来自作者的单款内存案例。

## 关联

- [[wiki/syntheses/模型推理：从 Token、Latent 到多模态交错思维#推理慢、显存高、费用高时先查什么|推理的性能与成本排查]]
- [[wiki/sources/模型推理优化：FlashAttention 算子融合、在线 Softmax 与 Tiling|算子如何减少 HBM 数据搬运]]
