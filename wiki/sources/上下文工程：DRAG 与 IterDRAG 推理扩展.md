---
title: 上下文工程：DRAG 与 IterDRAG 推理扩展
source: https://www.bilibili.com/video/BV1gFBtYwEMG
author: 唐国梁Tommy
published: 2024-11-24
ingested: 2026-09-03
updated: 2026-12-12
tags:
- AI
- 应用工程
- 上下文工程
- RAG
- 推理扩展
- 资料摘要
---

# 上下文工程：DRAG 与 IterDRAG 推理扩展

原始资料：[[raw/sources/应用工程/上下文与知识工程/Google发表最新推理Scaling研究，从DRAG到IterDRAG，大模型RAG性能更上一层楼|Google发表最新推理Scaling研究，从DRAG到IterDRAG，大模型RAG性能更上一层楼]]

## 核心结论

长上下文 RAG 的测试时预算可以分给检索文档、示例和迭代查询。增加文档可能引入噪声，增加示例会挤占当前证据的空间，多轮调用还会重复传入历史。合适的分配取决于问题结构和累计输入预算。

## 两种方法

- **DRAG** 将多个完整的“上下文—问题—答案”示例与当前文档、问题合并为一次长提示，让模型学习如何定位和组合证据。[[raw/sources/应用工程/上下文与知识工程/Google发表最新推理Scaling研究，从DRAG到IterDRAG，大模型RAG性能更上一层楼#DRAG：用完整 RAG 示例演示怎样使用证据|示例结构]]
- **IterDRAG** 交替生成子查询、检索新文档和回答子问题，把累积证据用于最终回答。例如，要判断某部电影的演员中谁出生最早，可以先查演员名单，再查出生日期并比较。论文 v1 第 3.3 节的实现允许提前作答，最多进行 5 轮查询分解。[[raw/sources/应用工程/上下文与知识工程/Google发表最新推理Scaling研究，从DRAG到IterDRAG，大模型RAG性能更上一层楼#IterDRAG：让检索与中间推理交替推进|迭代与停止条件]]

## 预算模型与实验结果

每个问题在所有推理轮次累计输入的 Token 数都要满足上限 $L_{\max}$，重复输入也重复计数。在此约束下，联合选择文档数 $k$、示例数 $m$ 和最大迭代次数 $n$，使数据集平均性能最高。在包含 10 个问题、每题预算为 16K 的算例中，`k=20, m=5, n=1` 用 14K，平均得分 0.85。`k=50, m=10, n=2` 用 18K，超出预算。[[raw/sources/应用工程/上下文与知识工程/Google发表最新推理Scaling研究，从DRAG到IterDRAG，大模型RAG性能更上一层楼#在固定上下文预算下分配计算|预算与优化目标]]

Gemini 1.5 Flash 的实验覆盖 Bamboogle、HotpotQA、MuSiQue 和 2WikiMultiHopQA。Acc 衡量预测中是否包含标准答案。各方法所用的累计输入预算并不完全相同，不能直接视为等成本比较。[[raw/sources/应用工程/上下文与知识工程/Google发表最新推理Scaling研究，从DRAG到IterDRAG，大模型RAG性能更上一层楼#五种方法的平均表现|论文 v1 表 1]]

| 方法 | 累计预算 | 四项平均 Acc |
| --- | ---: | ---: |
| Zero-shot QA | 16K | 20.4 |
| Many-shot QA | 16K | 23.5 |
| RAG | 128K | 42.2 |
| DRAG | 1M | 约 45.3 |
| IterDRAG | 5M | 58.2 |

DRAG 在 1M 档的四项表值为 57.6、52.2、18.2、53.3，均值 45.325，作者另报 45.4。表中按已取整的分项值计算。DRAG 在 16K、32K 档更有优势，IterDRAG 从 128K 起扩展性更强。1M 档同时报告两者，5M 档仅报告 IterDRAG。5M 通过多轮输入累积而成，单次窗口上限仍是 1M。扩展曲线采用对数横轴，近似线性关系针对预算的数量级。[[raw/sources/应用工程/上下文与知识工程/Google发表最新推理Scaling研究，从DRAG到IterDRAG，大模型RAG性能更上一层楼#不同上下文长度需要不同策略|预算档位]]

论文摘要报告最优配置相对于标准 RAG 的性能增幅最高为 58.9%，与 5M 档的平均 Acc 是不同指标。在 $k=5,m=4$ 的对比中，2WikiMultiHopQA 的 EM 从 CoT 的 33.0 升至 IterDRAG 的 57.5，相差 24.5 个百分点。DRAG 热图中，100 篇文档和 32 个示例对应 EM 41.2、F1 50.8、Acc 44.8。聚合曲线显示，文档过多后性能下降，增加示例的收益也会饱和。[[raw/sources/应用工程/上下文与知识工程/Google发表最新推理Scaling研究，从DRAG到IterDRAG，大模型RAG性能更上一层楼#来源与版本|论文 v1 第 4 节及附录]]

## 优化对象

分块、混合检索和重排提高证据进入候选集和最终窗口的概率。DRAG 与 IterDRAG 调整应用层的输入分配和推理轮次，DSpark 则优化模型生成 Token 的执行过程。

## 关联

- [[wiki/sources/上下文工程：RAG 从个人知识库到生产检索]]
- [[wiki/syntheses/上下文工程：有限窗口中的信息治理]]
- [[wiki/sources/模型推理优化：DSpark 投机解码]]
