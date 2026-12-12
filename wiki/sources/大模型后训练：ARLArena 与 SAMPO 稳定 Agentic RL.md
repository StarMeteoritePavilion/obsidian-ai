---
title: 大模型后训练：ARLArena 与 SAMPO 稳定 Agentic RL
source: https://www.bilibili.com/video/BV1vcPEzuERE
author: 唐国梁Tommy
published: 2026-03-02
ingested: 2026-09-04
updated: 2026-12-12
tags:
  - AI
  - 模型工程
  - 大模型后训练
  - 强化学习
  - Agent
  - ARLArena
  - SAMPO
  - 资料摘要
---

# 大模型后训练：ARLArena 与 SAMPO 稳定 Agentic RL

原始资料　[[raw/sources/模型工程/训练与后训练/ARLArena：4B小模型用SAMPO训练，Agent任务成功率碾压GPT-5.2|ARLArena：多轮 Agent 强化学习的稳定性与 SAMPO]]

## 核心结论

ARLArena 将多轮 Agent 的策略梯度设计拆成损失聚合、重要性采样裁剪、优势估计和动态采样四个维度。[[raw/sources/模型工程/训练与后训练/ARLArena：4B小模型用SAMPO训练，Agent任务成功率碾压GPT-5.2#容忍型裁剪为何会积累危险梯度|训练崩塌的一个重要原因]]是容忍型裁剪在采样比率越界后仍保留部分梯度。负优势且重要性采样比率过低的序列因此持续影响策略。此类梯度反复累积，可能造成梯度爆炸。

行为克隆初始化、格式惩罚与 KL 正则化先限定合理行为范围。SAMPO 再联合调整裁剪、优势与采样，减少异常轨迹的影响，同时保留有效的学习信号。

## 三项关键机制

1. **[[raw/sources/模型工程/训练与后训练/ARLArena：4B小模型用SAMPO训练，Agent任务成功率碾压GPT-5.2#从 Token 级判断改为序列级裁剪|序列级裁剪]]**对整条轨迹中各 Token 的重要性采样比率取几何平均，再判断该序列是否参与更新，减弱个别极端 Token 对梯度的支配。论文实验中，这一单项设计对稳定性的影响最大。
2. **[[raw/sources/模型工程/训练与后训练/ARLArena：4B小模型用SAMPO训练，Agent任务成功率碾压GPT-5.2#用步骤级优势缓解信用分配|步骤级优势]]**用 GiGPO 比较不同轨迹在相同环境状态下采取的动作，让同一轨迹上的不同决策获得各自的相对评价。
3. **[[raw/sources/模型工程/训练与后训练/ARLArena：4B小模型用SAMPO训练，Agent任务成功率碾压GPT-5.2#动态采样依赖优势设计|动态采样]]**过滤全成功或全失败且组内优势为零的轨迹组。直接与 GRPO 组合会损失早期格式学习信号，配合更细的步骤级优势时效果更稳定。

## 实验与比较边界

[论文 v1](https://arxiv.org/pdf/2602.21534v1) 和 [v3](https://arxiv.org/pdf/2602.21534v3) 表 3 使用经过 SFT 的 Qwen3-4B。[[raw/sources/模型工程/训练与后训练/ARLArena：4B小模型用SAMPO训练，Agent任务成功率碾压GPT-5.2#四项任务的实验结果|SAMPO 各任务得分与成功率]]如下。

| 任务 | Score | Success |
| --- | ---: | ---: |
| ALFWorld | 7.04 | 92.72% |
| WebShop | 88.37 | 77.73% |
| Sokoban | 6.56 | 88.86% |
| TIR Math | 不适用 | 不适用 |

按前三项的六个数值等权平均，SAMPO 为 60.21，GRPO 为 48.08，前者相对高约 25.2%。该均值混合了得分和以百分数表示的成功率。表 3 中 GRPO 在 ALFWorld 上的成功率为 62.36%，比 SAMPO 低 30.36 个百分点。Sokoban 上 CISPO、SAPO 和 GRPO 的成功率分别为 26.02%、30.25% 和 83.90%。

**两版表 3 的表注与数据行存在差异。** 表注列出的平均分为 59.55，WebShop 成功率为 74.08%。v3 附录表 8 的 WebShop 得分为 88.04，成功率为 74.08%，代入六列计算即得 59.55。表 8 中 GRPO 在 ALFWorld 上的成功率也另列为 72.61%。同表比较采用对应数据行，两表差异的成因尚不明确。

同一 ALFWorld 任务上，GPT-5.2 单 Agent 和 o3 多 Agent 系统分别为 51.56% 和 56.25%。两者未接受相同的环境专项训练。这组成绩反映特定任务适配的价值，不能推导出通用模型排名或开放网络环境下的成功率。

## 相关主题

- [[wiki/syntheses/大模型后训练：从模仿到行为选择]]
- [[wiki/sources/大模型后训练：强化学习如何选择反馈与算法]]
- [[wiki/sources/大模型后训练：SKILLRL 技能增强强化学习]]
- [[wiki/syntheses/评估工程：从通用基准到业务质量门]]
