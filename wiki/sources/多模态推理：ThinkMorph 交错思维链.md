---
title: 多模态推理：ThinkMorph 交错思维链
source: https://www.bilibili.com/video/BV1SFCqBFEfC
author: 唐国梁Tommy
published: 2025-11-17
ingested: 2026-09-03
updated: 2026-12-12
tags:
  - 视觉与多模态
  - AI
  - 模型原理
  - 多模态模型
  - ThinkMorph
  - Interleaved-CoT
  - 资料摘要
---

# 多模态推理：ThinkMorph 交错思维链

原始资料　[[raw/sources/模型原理/视觉与多模态/ThinkMorph：多模态交错思维链的三种涌现能力|ThinkMorph：多模态交错思维链的三种涌现能力]]

## 核心结论

ThinkMorph 用 24,990 条轨迹微调 BAGEL-7B，使同一模型能在文本规划、视觉操作、图像验证和文字回答之间切换。需要放大细节或验证空间关系时，生成中间图像能补充信息。已有视觉特征足以回答时，直接用文本推理可以节省图像 Token。

## 视觉操作与模式选择

- **组合新操作。** 模型生成了训练轨迹中未出现的多框标记、运动预测、视角转换和裁剪等[[raw/sources/模型原理/视觉与多模态/ThinkMorph：多模态交错思维链的三种涌现能力#第一种涌现能力：未见过的视觉操作|视觉操作]]。
- **选择推理模式。** 识别香蕉茎的细节需要放大图像，判断校车窗户则可以直接利用已编码的特征。[[raw/sources/模型原理/视觉与多模态/ThinkMorph：多模态交错思维链的三种涌现能力#第二种涌现能力：自主切换推理模式|MMVP 域外评测]]中，一组样本有 5.3% 自动切换为纯文本推理。这部分样本的准确率为 81.25%，强制使用交错推理时为 73.96%。
- **增加候选路径。** [[raw/sources/模型原理/视觉与多模态/ThinkMorph：多模态交错思维链的三种涌现能力#第三种涌现能力：测试时扩展|Best-of-N 实验]]把采样数从 1 增至 8。BLINK-J 上交错推理从 65.33% 升至 73.33%，纯视觉路线下降 2 个百分点。交错推理在 VSP、VStar 和 MMVP 上分别提高 5.2、1.0 和 0.7 个百分点。作者将增益归因于文本与图像提供了更多解题路径。

## 数据与结果边界

[ThinkMorph，arXiv:2510.27492v3（2026-02-28）](https://arxiv.org/html/2510.27492v3) 表 1 的训练数据包括 Jigsaw Assembly、Spatial Navigation 和 Chart Refocus 各 6,000 条，Visual Search 6,990 条。图 5 的 Chart Refocus 和 Jigsaw Assembly 表示训练任务，MMVP 是域外评测。

[[raw/sources/模型原理/视觉与多模态/ThinkMorph：多模态交错思维链的三种涌现能力#实验结果及其边界|两组评测]]分别比较推理模式和联合微调后的跨任务表现。

| 评测设置 | 结果 |
| --- | --- |
| 表 2，推理模式比较 | VSP 上交错推理为 86.67%，基座为 0.83%。VSP、VStar、VisPuzzle 和 BLINK-J 四列等权平均，相对基座高 34.74 个百分点。ChartQA 上交错推理略低于最佳模式。 |
| 表 3，四类任务联合微调 | VSP 为 75.83%，域外 SAT 为 52.67%，MMVP 为 80.33%，与同表 Gemini 2.5 Flash 持平。 |

这些结果来自单一基座和四类训练任务。部分任务由 GPT-5 评判，得分可能受裁判偏好和判断错误影响。判断是否值得生成中间图像，要同时考虑新增视觉信息、准确率和推理成本。

## 相关主题

- [[wiki/syntheses/模型推理：从 Token、Latent 到多模态交错思维]]
- [[wiki/sources/大语言模型：Token、Embedding 与 Latent Space]]
