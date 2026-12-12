---
title: 模型架构：RoPE 相对位置与旋转点积
source: https://www.bilibili.com/video/BV1kqYe6DEvF
author: 张司机在路上
published: 2026-09-13
ingested: 2026-09-14
updated: 2026-12-12
tags:
  - AI
  - Transformer
  - Attention
  - 位置编码
  - RoPE
  - 模型架构
  - 模型原理
  - 资料摘要
---

# 模型架构：RoPE 相对位置与旋转点积

来源　[[raw/sources/模型原理/模型架构/RoPE 旋转位置编码比正弦位置编码好在哪里|旋转位置编码与正弦位置编码]]

正弦位置编码与 RoPE 都利用正弦、余弦建立相对位置结构，但进入 Attention 的方式不同。正弦编码在投影前与 Embedding 相加，点积展开后产生语义—位置交叉项，投影矩阵也会作用于位置编码。RoPE 在投影后旋转 Query 和 Key，使两个绝对旋转合并为只依赖 $n-m$ 的相对旋转。

$$
(q'_m)^Tk'_n=(W_Qx_m)^TRoPE(n-m)(W_Kx_n)
$$

在“张三／打／李四／谁／疼”的切分中，若两个目标词元的索引从 1、4 一同移到 1,474、1,477，位置差始终为 3。保持输入表示不变时，RoPE 对这一对词元施加的相对旋转也相同。[[raw/sources/模型原理/模型架构/RoPE 旋转位置编码比正弦位置编码好在哪里#注意力更需要相对位置|分词与位置]]

## 正弦编码的相对位置性质

这里采用 $PE_i(pos)=(\cos(\omega_i pos),\sin(\omega_i pos))^T$ 的列向量顺序。若把正弦分量放在前面，旋转矩阵中的两个正弦项也要相应交换符号。在这里的约定下，位置编码满足

$$
PE_i(pos+k)=R_i(k)PE_i(pos)
$$

$$
PE_i(m)^TPE_i(n)=\cos\bigl(\omega_i(m-n)\bigr)
$$

但在 $q_m=W_Q(x_m+PE(m))$、$k_n=W_K(x_n+PE(n))$ 的形式下，$q_m^Tk_n$ 会展开为四项，其中两项混合单个绝对位置，最后一项还夹有 $W_Q^TW_K$。当它是单位矩阵的标量倍数时，最后一项仍只含位置差，但通常仍有两项交叉项。

## 投影后再旋转

RoPE 则使用 $q'_m=RoPE(m)(W_Qx_m)$ 与 $k'_n=RoPE(n)(W_Kx_n)$。由于 $RoPE(m)^T=RoPE(-m)$、$RoPE(-m)RoPE(n)=RoPE(n-m)$，点积只留下相对位置。

DeepSeek V3、GLM-4.5 和 Qwen3 均采用 RoPE，具体配置可以不同。旋转点积只描述位置如何进入注意力分数。准确率、训练长度以外的泛化和运行效率仍需分别评测。

## 相关主题

- [[wiki/sources/模型架构：正弦位置编码与注意力的顺序缺口]]
- [[wiki/sources/模型架构：多头注意力与 QKV]]
- [[wiki/sources/模型架构：Transformer 编码器、解码器与模型分支]]
- [[wiki/sources/模型架构：KV Cache 显存公式与 MHA、MQA、GQA]]
- [[wiki/syntheses/模型推理：从 Token、Latent 到多模态交错思维]]
