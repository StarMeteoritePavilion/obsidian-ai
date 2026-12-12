---
title: AI知识图谱 GraphRAG 是怎么回事？
source: https://www.bilibili.com/video/BV1zoKuzoENM
author: 隔壁的程序员老王
created: 2025-06-26
tags:
  - AI
  - GraphRAG
  - 上下文工程
  - 应用工程
updated: 2026-09-06
---

# AI知识图谱 GraphRAG 是怎么回事？

传统 RAG 存在分块粒度矛盾：片段过大容易漏检局部细节，片段过小又会切断原本相连的语义关系。GraphRAG 通过构建知识图谱来补充仅依赖片段相似度的检索，在保留细节的同时显式组织实体、关系和层次结构。

本文围绕图谱构建与查询两条主线展开。涉及默认配置时，以原片发布前可取得的 Microsoft GraphRAG v2.3.0 标准索引流程为核对依据。

## 图谱构建流水线

GraphRAG 的图谱构建是一个高度依赖大语言模型（LLM）的流水线，负责从纯文本中提取并构建层级化的知识结构。

### 1. 提取属性图（LPG）
知识图谱在 GraphRAG 中通常以属性图（Labeled Property Graph, LPG）的形式存在。LPG 包含三个核心要素：
- **实体（Entity）**：图的节点。
- **关系（Relationship）**：连接节点的边。
- **属性（Property）**：节点和边上附带的键值对描述（如标签、类型、权重、自然语言摘要等）。

### 2. 实体抽取与关系抽取
系统首先对原文进行分块，然后通过 Prompt 交由大模型执行命名实体识别（NER）和关系抽取任务。
官方默认提取的实体类型包括团体（Organization）、人（Person）、位置（Geo）和事件（Event）。模型同时识别实体之间的连接，并为生成的实体和关系生成简要文字描述。

### 3. Data Gleaning 补充提取
由于大模型在单次提取中可能会遗漏信息，GraphRAG 引入了 Data Gleaning（数据拾遗）机制。它会在初始提取后，将生成的图谱与原文再次交给模型，询问是否存在遗漏。如果发现遗漏，系统会继续提取并合并，直到达到配置的最大循环次数（`max_gleanings`）或模型认为无需补充为止。

### 4. 协变量（Covariate）抽取
系统可在实体和关系之外抽取主张（Claims），并将这些主张保存为协变量记录。v2.3.0 的 `extract_claims.enabled` 默认为 `false`，只有启用后，标准索引流程才加入 `extract_covariates`。
在代码实现中（如 `extract_covariates` 和 `claim_extractor`），Covariate 不是简单的文字性总结，而是具有主语、宾语、类型、描述和状态等高度结构化的事实陈述。原作者将其类比为原文片段的总结，并认为实际业务价值有限。

### 5. 实体消歧与合并
v2.3.0 的抽取流程按实体名称与类型（`title`、`type`）分组，关系按来源和目标（`source`、`target`）分组。系统聚合分散的描述，再由大模型整理出连贯的总结。
**风险提示**：这一步极易出现同名实体合并错误。如果文章中出现两个同名同类型但指代不同的实体（例如两个名叫“张三”的人），按上述字段合并可能将它们的特征混入同一个节点，给后续检索带来严重的方向性偏差。

### 6. Leiden 社区检测与总结
文章越长，图谱越庞大。GraphRAG 采用 Leiden 社区检测算法，将连接密集的节点聚合成子图（社区），并逐层向上抽象。
底层是包含具体实体的细粒度社区，高层是更加宏观的抽象社区。系统会让模型对每一个层级的每一个社区生成一份社区摘要报告（Community Report），形成“叶子节点包含细节，根节点包含全局”的层级树。

### 7. 索引构建
作者用节点、边的描述和原文片段解释向量索引。索引产物和默认向量化字段有不同的范围。v2.3.0 根据 `embed_text.names` 选择要嵌入的内容，默认生成实体描述、社区报告全文、原文块三类向量。关系描述可以另行配置，协变量通过关联记录参与检索。

## 图谱查询主线

查询阶段，用户问题同样会被转化为向量或直接作为 Prompt 输入。这里讨论 Local Search 和 Global Search 两种策略。v2.3.0 还提供 Basic Search 和 DRIFT Search。

### Local Search：从细节向外扩展
- **适用问题**：细节丰富、需要准确定位具体实体和事实的问题（例如“文中提到的某某技术具体有什么优缺点？”）。
- **输入与执行**：通过实体描述向量寻找与问题最接近的实体节点。找到后，系统利用映射关系沿边扩展，提取：
  1. 生成这些节点和边的原始文本片段；
  2. 已抽取的相关 Covariate（主张，如有）；
  3. 与所选实体关联的社区报告；
  4. 邻接的其他节点和边。
- **返回材料**：将上述结构化片段、摘要和原文块拼接后，与用户问题一起交给大模型，生成具备高颗粒度事实支撑的回答。

### Global Search：汇总所选层级的社区报告
- **适用问题**：抽象程度较高的全局性或总结性问题（例如“这篇文章的核心观点和未来趋势是什么？”）。
- **输入与执行**：老王用“从高层开始，逐层向下追溯”描述全局查询。微软原论文第 2 节的固定层级方案则选定一个社区层级（如 Level 2），把该层级的社区报告分批交给模型生成局部回答，再汇总成全局答案。
- **返回材料**：高度依赖模型预先生成的社区层级报告，不深入具体的原始文本块或细碎的邻接实体信息。

## 实施成本与风险

尽管 GraphRAG 补足了传统向量检索缺乏全局关联的短板，但其在实际落地中面临显著的边界挑战：

1. **高昂的图谱构建成本**：不仅全量文本需要过一遍大模型，Data Gleaning 的多轮轮询、实体合并重写以及 Leiden 社区逐层生成摘要报告，都会消耗海量的 Token 及处理时间，使得构建成本远超普通 RAG 系统。
2. **模型推断污染与幻觉注入**：GraphRAG 的社区报告完全由模型生成，模型可能会结合图谱关系自行推断出未在原文中直接表达的结论。一旦这种推断出现幻觉（Hallucination），生成的错误描述就会作为“知识”被固化在社区报告中，进而污染后续所有的 Global Search 结果，而在复杂的层级图中排查这类污染极为困难。

## 来源与版本

| 编号 | 准确标题 | 作者/机构 | 发布日期/版本 | URL | 定位 | 支持范围 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | AI知识图谱 GraphRAG 是怎么回事？ | 隔壁的程序员老王 | 2025-06-26 | [Bilibili](https://www.bilibili.com/video/BV1zoKuzoENM) | 全文 | GraphRAG 原理与流程（去重构重组） |
| 2 | From Local to Global: A Graph RAG Approach to Query-Focused Summarization | Darren Edge 等 | 2024-04-24 | [arXiv v1](https://arxiv.org/html/2404.16130v1) | §2 | 社区检测、分层摘要与全局查询 |
| 3 | microsoft/graphrag | Microsoft | v2.3.0 | [默认配置](https://github.com/microsoft/graphrag/blob/v2.3.0/graphrag/config/defaults.py#L144-L180)、[标准工作流](https://github.com/microsoft/graphrag/blob/v2.3.0/graphrag/index/workflows/factory.py#L60-L73) | ExtractClaimsDefaults、ExtractGraphDefaults | 主张开关、默认实体类型和补充提取次数 |
| 4 | microsoft/graphrag | Microsoft | v2.3.0 | [分组字段](https://github.com/microsoft/graphrag/blob/v2.3.0/graphrag/index/operations/extract_graph/extract_graph.py#L98-L123)、[向量字段](https://github.com/microsoft/graphrag/blob/v2.3.0/graphrag/config/embeddings.py#L15-L29)、[查询工厂](https://github.com/microsoft/graphrag/blob/v2.3.0/graphrag/query/factory.py) | groupby、default_embeddings、查询引擎 | 实体合并、向量索引与查询范围 |
