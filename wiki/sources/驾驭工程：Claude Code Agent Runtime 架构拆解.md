---
title: 驾驭工程：Claude Code Agent Runtime 架构拆解
source: https://www.bilibili.com/video/BV1zR9JBREua
author: 唐国梁Tommy
published: 2026-04-02
ingested: 2026-09-04
updated: 2026-12-12
tags:
- AI
- Agent
- Agent Runtime
- Claude Code
- 驾驭工程
- 资料摘要
---

# 驾驭工程：Claude Code Agent Runtime 架构拆解

来源　[[raw/sources/应用工程/驾驭工程/Claude Code源码曝光 底层技术硬核拆解：1884个文件背后，Anthropic如何构建Agent Runtime？|Claude Code 的 Agent Runtime 架构分析]]

Claude Code 的 Agent Runtime 负责准备上下文、调用模型、管理工具权限、执行动作和恢复异常。唐国梁 Tommy 于 2026-04-02 发布的分析涉及 1,884 个 TypeScript 文件和 42 种以上工具能力。`main.tsx` 负责 CLI 编排，`claude.ts` 提供 API 客户端，`query.ts` 执行 Agent 循环。该分析缺少可独立复核的版本号、提交或快照，内部数量与行为仅适用于作者描述的实现。

## 运行闭环与恢复

核心 ReAct 循环依次执行上下文准备、模型流式调用、工具执行、附件收集和终止／继续判断。模型提出工具调用后，系统先经过权限与 Hook，再通过流式或批量执行器运行。工具结果、任务通知、记忆和文件变更重新进入下一轮上下文。

上下文过长引发 413 响应时，Reactive Compact 压缩上下文后重试。输出遭截断时，最大输出 Token 从 8K 提升至 64K，最多恢复三次。其余恢复机制包括 API 指数退避、529 过载处理、上下文排空、模型回退和无人值守持久重试。循环通过异步生成器的 `yield` 向界面持续推送消息与进度。[[raw/sources/应用工程/驾驭工程/Claude Code源码曝光 底层技术硬核拆解：1884个文件背后，Anthropic如何构建Agent Runtime？#七层恢复策略|异常恢复]]

## 六项实现取舍

- `SYSTEM_PROMPT_DYNAMIC_BOUNDARY` 把可全局缓存的静态提示与记忆、MCP、环境等动态提示分开。
- Snip、Micro Compact、Auto Compact 与 Reactive Compact 形成四级压缩，并在压缩后恢复近期文件、Plan 与 Skill。
- Copy-on-Write Overlay 可在确认前将投机执行的写入限制在临时覆盖层，同意后合并，拒绝后丢弃。该能力受特性开关控制。
- BashTool 以 20 项检查和解释器黑名单约束 Shell 攻击面。
- 自研 Zustand 风格 Store 用 `Object.is`、Selector 和 `useSyncExternalStore` 控制终端 UI 更新。
- 六类 Hook 与 24 种事件把工具、权限、会话、压缩和用户输入暴露为扩展点。

## 多 Agent、记忆与提示编排

多 Agent 层支持 Fork、In-Process 和 Split-Pane 三种执行模型。Coordinator 按研究、综合、实现和验证分派任务，相关内置角色包括 `PlanAgent`、`ExploreAgent`、`VerificationAgent` 和 `ClaudeCodeGuide`。Coordinator 的可用性受特性开关控制。

记忆分为短期、工作、长期、摘要与 Checkpoint 五层。长期记忆由 `MEMORY.md` 索引 `user`、`feedback`、`project` 和 `reference` 四类主题，每次最多加载五个相关文件。Checkpoint 可通过 `--resume` 恢复会话、文件变更和代码归因信息。

提示词工厂按 Override、Coordinator、Agent、Custom、Default、Append 六级组装。工具描述通过 API 的 `tools[]` 独立传递。这份实现中，工具超过 20 个时由 Tool Search 按需发现，[[wiki/sources/Claude Code：ToolSearch 延迟加载与缓存保持#缓存保持|不同版本的工具发现条件]] 可能有差异。

## 权限、观测与代码搜索

安全链路由 Zod Schema、八源权限、两阶段权限分类、Hook、文件边界、Shell 检查和 Docker 沙箱组成。自动模式连续拒绝五次后回到交互模式。日志中的敏感内容还通过专门的类型标记限制误记录。

遥测、任务通知、文件变更与代码归因可以帮助定位运行异常。具体采集范围和消费方式没有公开的版本化实现可供确认。

代码定位依赖模型推理配合 `grep`、`glob` 实时搜索，省去预建 Embedding 索引与 AST 分析的开销。超大代码库中，重复搜索可能成为效率瓶颈。[[raw/sources/应用工程/驾驭工程/Claude Code源码曝光 底层技术硬核拆解：1884个文件背后，Anthropic如何构建Agent Runtime？#总体评价与适用边界|搜索策略与适用条件]]

## 相关主题

- [[wiki/syntheses/驾驭工程：模型之外的 Agent Harness]]
- [[wiki/syntheses/循环工程：从逐轮操作到外部调度]]
- [[wiki/syntheses/上下文工程：有限窗口中的信息治理]]
- [[wiki/sources/驾驭工程：HarnessX 可进化 Agent Harness]]
