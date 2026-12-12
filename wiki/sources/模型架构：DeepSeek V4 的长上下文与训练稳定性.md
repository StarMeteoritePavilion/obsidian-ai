---
title: 模型架构：DeepSeek V4 的长上下文与训练稳定性
source: https://www.bilibili.com/video/BV153oRBXEsG
author: 唐国梁Tommy
published: 2026-04-25
ingested: 2026-09-04
updated: 2026-12-12
tags:
  - 模型专题
  - AI
  - 模型原理
  - 模型架构
  - DeepSeek-V4
  - 长上下文
  - MoE
  - 资料摘要
---

# 模型架构：DeepSeek V4 的长上下文与训练稳定性

来源　[[raw/sources/模型原理/模型专题/DeepSeek V4 硬核全面拆解｜1.6万亿参数+百万级上下文+33万亿token同时不崩，CSA、mHC、Muon、OPD四大核心模块逐条拆解|DeepSeek V4 架构分析]]

DeepSeek-V4-Pro 预览版拥有 1.6 万亿参数，每个 Token 激活约 490 亿参数，预训练规模为 33 万亿 Token。它用压缩和稀疏注意力支持百万 Token 上下文，以 mHC 约束残差传播、Muon 控制矩阵更新，并在训练出现损失尖峰时调整专家路由。后训练通过 On-Policy Distillation（OPD）整合领域专家。[[wiki/sources/研究报告：DeepSeek-V4 的缓存容量与评测条件|模型配置与评测条件]]

## 长上下文的两级压缩

CSA 先以四倍压缩率把百万 Token 转成约 25 万个压缩 KV，再为当前 Query 选择 Top-k。DeepSeek-V4-Pro 使用 1024 项。重叠窗口使每项最多聚合八个原始位置，1024 项对应约 8K 个位置的聚合覆盖量。这些位置可能重叠，逐 Token 独立精确检索能力需另行评测。HCA 以 128 倍压缩率把百万 Token 压到约 8000 个 KV，并直接执行 Dense Attention。两者在层间交错，分别保留较细粒度选择和重压缩后的全局视野。（[[wiki/sources/研究报告：DeepSeek-V4 的缓存容量与评测条件#CSA、HCA 与缓存容量|压缩窗口与覆盖含义]]）

在 1024K（1,048,576）Token 下，按固定官方配置计算骨干层低精度缓存，V4-Pro 有效数据约 5.179 GB，V3.2 约 49.124 GB。前者约为后者的 10.54%，相当于缩小约 9.5 倍。若取 1,000,000 Token，Pro 约 4.939 GB（4.600 GiB），V3.2 约 46.848 GB。GB 按 $10^9$ 字节、GiB 按 $2^{30}$ 字节换算。分页、滑动窗口、量化元数据、对齐、批量和工作区会增加实际显存占用。[[wiki/sources/研究报告：DeepSeek-V4 的缓存容量与评测条件#低精度 KV 缓存容量|缓存公式与精度]]

唐国梁 Tommy 在 2026-04-25 估计百万 Token 下 Pro 与 V3.2 分别占 4.6 GB 和 15 GB，两项估算的统计范围与单位未明确统一。技术报告图 1 的模型间比例适用于上述低精度骨干层数据，参考实现采用 BF16 缓冲区时需另外计量。[[raw/sources/模型原理/模型专题/DeepSeek V4 硬核全面拆解｜1.6万亿参数+百万级上下文+33万亿token同时不崩，CSA、mHC、Muon、OPD四大核心模块逐条拆解#CSA 与 HCA：先压缩，再选择|缓存估算]]

## 三类训练稳定性约束

mHC 对四通道残差混合矩阵施加非负双随机约束，并用 20 次 Sinkhorn-Knopp 迭代近似归一化。理想双随机矩阵的谱范数不超过 1，连续相乘仍保持同类约束。这一性质约束残差混合路径。有限迭代和有限精度属于工程近似，不能据此保证包含非线性子层的整个模型处处非膨胀或训练始终稳定。（[[wiki/sources/研究报告：DeepSeek-V4 的缓存容量与评测条件#mHC 与优化器|矩阵性质与实现边界]]）

Muon 用 Hybrid Newton-Schulz 近似正交化大部分二维权重矩阵的更新。前八步快速拉近奇异值，后两步精修。Embedding、预测头、mHC 的静态偏置与门控参数和 RMSNorm 权重仍使用 AdamW。Muon 与 mHC 分别约束权重更新和残差传播。

Anticipatory Routing 预先用历史路由参数计算专家索引，特征、门控权重和专家前向仍用当前参数，从而减弱路由概率与专家更新之间的即时正反馈。系统仅在检测到损失尖峰后回滚并临时启用，恢复稳定后切回标准训练。SwiGLU Clamping 则在预训练全程限制异常激活。

## OPD 与能力边界

数学、代码、Agent 和指令遵循等领域从同一底座分别训练教师模型。这些教师是独立的后训练模型，与单层 MoE 里的路由专家分属不同层级。学生用自己的策略生成轨迹，教师在这些轨迹上提供目标分布，学生最小化相对教师的反向 KL。新增领域可以独立加入教师池，最终整合无需重新调度混合强化学习的多种奖励。[[wiki/sources/多模态推理：DeepSeek 视觉原语|视觉专家蒸馏]] 也采用先分训后整合的思路，具体任务与训练目标有所不同。

Pro-Max 的内部 Codeforces 估算评分为 3206，Putnam-2025 在高计算量混合证明流程下达到 120/120。MRCR 1M 的 MMR 为 83.5，低于 Claude Opus 4.6 Max 的 92.9。Apex 为 38.3，低于 Gemini-3.1-Pro 的 60.9。数学竞赛、长文检索与新题泛化的结果需按各自协议解释。百万 Token 上下文下每生成一个 Token 约 0.00089 美元的估算还依赖具体模式和服务价格。

## 工程条件

DeepGEMM 与 TileLang 支持算子实现，3FS 负责分布式数据读取，DeepSeek Elastic Compute（DSec）提供沙箱，DualPipe 负责流水线调度。mHC、Muon 和 CSA 对归一化与数值精度的要求相互影响，替换局部实现后需要重新验证训练稳定性。

## 相关主题

- [[wiki/sources/模型架构：GQA、DSA 与 MSA 长上下文优化]]
- [[wiki/sources/模型架构：Attention Residuals 层间选择性聚合]]
- [[wiki/sources/模型架构：MoE 稀疏专家路由]]
- [[wiki/sources/模型架构：MoE 路由、Top-K 与负载均衡]]
- [[wiki/sources/大语言模型：Kimi K2 Thinking 的 MoE 架构与 Agent 训练]]
- [[wiki/syntheses/大模型后训练：从模仿到行为选择#专家分训与统一模型：SFT、RL 和 OPD|SFT、RL 与专家统一蒸馏]]
- [[wiki/syntheses/模型推理：从 Token、Latent 到多模态交错思维]]
