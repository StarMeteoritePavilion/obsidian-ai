---
title: 上下文工程：LLM Wiki 的摄取时编译与知识治理
source: https://www.bilibili.com/video/BV1NG9xBUEju
author: 唐国梁Tommy
published: 2026-04-29
ingested: 2026-09-04
updated: 2026-12-12
tags:
- AI
- 应用工程
- 上下文工程
- LLM-Wiki
- RAG
- GraphRAG
- 知识工程
- 资料摘要
---

# 上下文工程：LLM Wiki 的摄取时编译与知识治理

原始资料：[[raw/sources/应用工程/上下文与知识工程/RAG vs GraphRAG vs LLM Wiki 一次讲透：Karpathy引爆的LLM Wiki，是知识工程的下一次革命，还是又一个被高估的"自我进化"|RAG vs GraphRAG vs LLM Wiki 一次讲透：Karpathy引爆的LLM Wiki，是知识工程的下一次革命，还是又一个被高估的"自我进化"]]

## 核心结论

LLM Wiki 在摄取资料时就把跨来源结论、适用条件和链接写入结构化页面，后续查询可以复用这些成果。RAG 负责局部召回，GraphRAG 补充实体关系和全局主题，LLM Wiki 保存需要长期更新的综合判断。[[raw/sources/应用工程/上下文与知识工程/RAG vs GraphRAG vs LLM Wiki 一次讲透：Karpathy引爆的LLM Wiki，是知识工程的下一次革命，还是又一个被高估的"自我进化"#从查询时合成到摄取时编译|摄取与查询]]

## 架构与运行控制面

Raw sources 保存不可变的原始材料，Wiki 保存可更新的派生知识，Schema 规定命名、引用和冲突处理方式。[[raw/sources/应用工程/上下文与知识工程/RAG vs GraphRAG vs LLM Wiki 一次讲透：Karpathy引爆的LLM Wiki，是知识工程的下一次革命，还是又一个被高估的"自我进化"#Raw、Wiki 与 Schema 三层架构|三层职责]]

在作者比较的实现中，`index.md` 提供内容导航，`log.md` 记录变更，`overview.md` 保存当前结论，`hot.md` 缓存近期上下文，`purpose.md` 规定知识库目标。`state/` 保存增量状态，`review/queue` 收集需人工审核的问题，`graph.json` 支持图谱查询。[[raw/sources/应用工程/上下文与知识工程/RAG vs GraphRAG vs LLM Wiki 一次讲透：Karpathy引爆的LLM Wiki，是知识工程的下一次革命，还是又一个被高估的"自我进化"#运行控制面|文件职责]]

知识页可以包括 Source、Entity、Concept、Comparison、Question、Synthesis、Decision、Gap 和 Meta。Frontmatter 是结构化治理的基础。`llm-wiki-compiler` 中的 `confidence`、`provenanceState`、`contradictedBy` 和 `inferredParagraphs` 分别标记置信度、来源覆盖、冲突和模型推断。[[raw/sources/应用工程/上下文与知识工程/RAG vs GraphRAG vs LLM Wiki 一次讲透：Karpathy引爆的LLM Wiki，是知识工程的下一次革命，还是又一个被高估的"自我进化"#知识页面与 Frontmatter|页面类型与字段]]

## 增量编译与持续运行

在部分实现中，一次 Ingest 可能更新 8～15 个页面。八步管线依次接收和规范化原始材料、读取 Schema、分析与生成页面、建立交叉引用、更新控制面并进入 Review Queue。`llm_wiki` 用两次 LLM 调用分离结构分析与页面生成。`atomicmemory` 通过 SHA-256 Hash 只重新编译变化部分。[[raw/sources/应用工程/上下文与知识工程/RAG vs GraphRAG vs LLM Wiki 一次讲透：Karpathy引爆的LLM Wiki，是知识工程的下一次革命，还是又一个被高估的"自我进化"#Ingest 是增量编译|增量编译实例]]

摄取后，Query 查询编译结果。Save／Crystallization 把高价值对话写回知识库。Lint 分别检查结构问题和语义问题。Research 从知识缺口发起外部研究。写回之前需要校验来源，避免错误沿交叉链接传播。[[raw/sources/应用工程/上下文与知识工程/RAG vs GraphRAG vs LLM Wiki 一次讲透：Karpathy引爆的LLM Wiki，是知识工程的下一次革命，还是又一个被高估的"自我进化"#让 Wiki 持续运行的四项动作|查询、写回与检查]]

## 检索、对抗与治理

大规模 Wiki 可以组合 BM25、Vector 与 Graph，再用 RRF 融合结果。路由依据是查询类型。Single-hop 事实检索优先 Vanilla RAG，多跳、跨实体和全局理解再使用 GraphRAG，长期综合结果由 LLM Wiki 保存。

`nvk/llm-wiki` 的 Thesis Mode 为争议命题派出 5～10 个立场分化的 Agent 并行取证，输出 `supported`、`partially supported`、`contradicted`、`insufficient evidence` 或混合证据。该方案可能使 Token 消耗和延迟增加数倍，适用于高风险或需要主动检验共识偏差的命题。[[raw/sources/应用工程/上下文与知识工程/RAG vs GraphRAG vs LLM Wiki 一次讲透：Karpathy引爆的LLM Wiki，是知识工程的下一次革命，还是又一个被高估的"自我进化"#对抗性 Ingest|争议命题的并行取证]]

置信度（Confidence）影响检索排序。处理结论替代（Supersession）时，系统需标明当前适用的判断，同时保留旧结论的来源、时间和适用范围。最大风险是幻觉回写闭环，即派生页面中的错误在后续 Ingest 中被当作事实继续扩展。段落级来源标注、定期检查和置信度调整可以降低风险。高风险声明仍需进入人工审核队列。[[raw/sources/应用工程/上下文与知识工程/RAG vs GraphRAG vs LLM Wiki 一次讲透：Karpathy引爆的LLM Wiki，是知识工程的下一次革命，还是又一个被高估的"自我进化"#幻觉回写与维护成本|错误传播与审核]]

## 共享、隐私与生命周期

Agent Memory 保存会话、任务过程和执行轨迹，LLM Wiki 沉淀可长期维护的结论。Obsidian 与 Notion 更接近前端容器，Schema、Ingest、Lint、Review 和 Save-back 才构成知识维护工作流。Graph 适合导航和影响分析，Page 适合解释、引用和人工审校，二者应共存。

Wiki 还可以通过 `llms.txt`、JSON-LD、GraphML 和 MCP Resources 分别向其他 Agent 提供自然语言说明、结构化语义、图谱交换和资源接口。启用外部 Research、Web Search 或云模型后，内部知识可能离开本地边界，因此本地优先、访问控制、审计日志和数据驻留应在系统设计阶段确定。[[raw/sources/应用工程/上下文与知识工程/RAG vs GraphRAG vs LLM Wiki 一次讲透：Karpathy引爆的LLM Wiki，是知识工程的下一次革命，还是又一个被高估的"自我进化"#导出、隐私与生命周期|共享与访问控制]]

保留与遗忘（Retention 与 Forgetting）可以通过排序实现。旧资料继续归档，长期未验证、很少访问或被新证据削弱的内容在检索和上下文注入时逐步降权。可用 Source Coverage、Index Freshness、Citation Coverage、Review Backlog 和 Query Save Rate 五项指标分别检查来源覆盖、索引更新、引用覆盖、待审积压和高价值回答回写。

## 关联

- [[wiki/sources/上下文工程：RAG 从个人知识库到生产检索]]
- [[wiki/sources/上下文工程：GraphRAG 从知识图谱到分层检索]]
- [[wiki/syntheses/上下文工程：有限窗口中的信息治理]]
- [[wiki/sources/Agent 记忆：MemRL 运行时强化学习]]
