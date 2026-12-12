---
title: 大语言模型：Kimi K2 Thinking 的 MoE 架构与 Agent 训练
source: https://www.bilibili.com/video/BV1sJCnBGESj
author: 唐国梁Tommy
published: 2025-11-12
ingested: 2026-09-03
updated: 2026-12-12
tags:
  - 模型专题
  - AI
  - 模型原理
  - 大语言模型
  - Kimi-K2-Thinking
  - MoE
  - Agent
  - 资料摘要
---

# 大语言模型：Kimi K2 Thinking 的 MoE 架构与 Agent 训练

原始资料　[[raw/sources/模型原理/模型专题/KIMI K2 Thinking 深度解析：从万亿MoE到智能体时代的架构革命｜超越DeepSeek的思考模型｜MoonshotAI｜AI Agent|Kimi K2 Thinking 深度解析]]

## 核心结论

Kimi K2 Thinking 通过稀疏 MoE 扩大总参数容量，用 MLA 处理注意力，并在长任务中结合工具与上下文管理。[Thinking 官方模型卡](https://huggingface.co/moonshotai/Kimi-K2-Thinking/blob/a51ccc050d73dab088bf7b0e2dd9b30ae85a4e55/README.md)列出 1T 总参数、32B 激活参数、61 层（含 1 个 Dense 层）、160K 词表和 256K 上下文。每个 Token 从 384 个路由专家中选择 8 个，另有 1 个共享专家。[[raw/sources/模型原理/模型专题/KIMI K2 Thinking 深度解析：从万亿MoE到智能体时代的架构革命｜超越DeepSeek的思考模型｜MoonshotAI｜AI Agent#架构摘要|基础模型技术报告]]给出的 1.04T 与模型卡的 1T 分别是更精细的估计与取整值。

## Kimi K2 的预训练与数据效率

[Kimi K2 技术报告 v2](https://arxiv.org/html/2507.20534v2) 第 2.1 节的 [[raw/sources/模型原理/模型专题/KIMI K2 Thinking 深度解析：从万亿MoE到智能体时代的架构革命｜超越DeepSeek的思考模型｜MoonshotAI｜AI Agent#基础模型如何稳定完成预训练|MuonClip]] 结合 Muon、权重衰减、更新量 RMS 匹配和 QK-Clip。QK-Clip 读取前向计算中每个注意力头的最大 logit，超过 $\tau=100$ 时缩放对应的 Query／Key 权重。报告称 K2 在 15.5T Token 的预训练中未出现损失尖峰。

[[raw/sources/模型原理/模型专题/KIMI K2 Thinking 深度解析：从万亿MoE到智能体时代的架构革命｜超越DeepSeek的思考模型｜MoonshotAI｜AI Agent#Data Rephrasing提高高质量数据利用率|Data Rephrasing]] 使用多样化提示、分块自回归改写与一致性检查来提高数据利用率。报告表 1 的早期 K2 检查点在 SimpleQA 上有以下结果。

| 数据 | 训练轮数 | SimpleQA |
| --- | ---: | ---: |
| 原文 | 10 | 23.76 |
| 改写 1 次 | 10 | 27.39 |
| 改写 10 次 | 1 | 28.94 |

大规模知识语料的实际训练最多改写两次。表中 10 次改写用于比较数据多样性与重复训练的效果。

## Kimi K2 的 Agent 后训练

报告第 3.1.1 节的[[raw/sources/模型原理/模型专题/KIMI K2 Thinking 深度解析：从万亿MoE到智能体时代的架构革命｜超越DeepSeek的思考模型｜MoonshotAI｜AI Agent#Agent数据合成|轨迹合成]]先构建工具规范，再生成 Agent、任务和评分规则。工具库包括 GitHub 上 3,000 多个 MCP 工具和 20,000 多个合成工具。用户模拟器与工具环境维护交互状态，Judge Agent 根据规则筛选成功轨迹，编码任务还使用真实沙箱。

第 3.2 节的[[raw/sources/模型原理/模型专题/KIMI K2 Thinking 深度解析：从万亿MoE到智能体时代的架构革命｜超越DeepSeek的思考模型｜MoonshotAI｜AI Agent#强化学习机制的证据边界|联合强化学习]]为可验证任务使用结果检查器，为开放任务使用 Self-Critique Rubric Reward。任务 Token 预算、PTX Loss 和温度衰减分别约束成本、遗忘和随机性。Thinking 的公开资料未逐项披露这些机制的具体训练配置。

## Thinking 的部署与评测

[Thinking 发布页](https://moonshotai.github.io/Kimi-K2/thinking.html)说明，MoE 组件在后训练中使用[[raw/sources/模型原理/模型专题/KIMI K2 Thinking 深度解析：从万亿MoE到智能体时代的架构革命｜超越DeepSeek的思考模型｜MoonshotAI｜AI Agent#原生INT4部署|仅量化权重的 INT4 量化感知训练]]。厂商称低延迟模式的生成速度约为基线的 2 倍，结果取决于服务和硬件配置，发布页基准按 INT4 精度报告。

- **[[raw/sources/模型原理/模型专题/KIMI K2 Thinking 深度解析：从万亿MoE到智能体时代的架构革命｜超越DeepSeek的思考模型｜MoonshotAI｜AI Agent#长程工具调用与测试时扩展|调用上限]]。** 厂商称可连续完成 200～300 次工具调用。HLE 最多 120 步，每步 48K 推理 Token。Agent Search 最多 300 步，每步 24K。输入超过 256K 时隐藏此前工具输出，实际成功率还取决于工具质量和状态管理。
- **[[raw/sources/模型原理/模型专题/KIMI K2 Thinking 深度解析：从万亿MoE到智能体时代的架构革命｜超越DeepSeek的思考模型｜MoonshotAI｜AI Agent#评测应按设置阅读|基准结果]]。** HLE 工具设置为 44.9，BrowseComp 为 60.2，SWE-bench Verified 为 71.3。HLE 限制访问 Hugging Face 以减少数据泄漏。Heavy Mode 并行生成 8 条轨迹后反思汇总，计算预算和单轨迹模式不同。
- **编码任务。** 模型卡第 3 节注 4～6 说明，Terminal-Bench 使用默认 Terminus-2 框架，其他编码任务使用内部 Harness。每项取 5 次独立运行平均值，部分对照分数按相同条件重测。

## 相关主题

- [[wiki/syntheses/大模型后训练：从模仿到行为选择]]
- [[wiki/syntheses/模型推理：从 Token、Latent 到多模态交错思维]]
- [[wiki/syntheses/驾驭工程：模型之外的 Agent Harness]]
- [[wiki/sources/模型推理优化：Token 成本、KV Cache 与缓存机制]]
