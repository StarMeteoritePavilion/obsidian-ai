---
title: 驾驭工程：模型之外的 Agent Harness
updated: 2026-12-17
tags:
  - AI
  - Agent
  - Agent Harness
  - 驾驭工程
  - 综合
---

# 驾驭工程：模型之外的 Agent Harness

Agent Harness 是模型输出与真实执行之间的工程外壳：它组装输入、提供工具、控制授权与执行、保存状态，并组织验证、恢复和审计。判断一个 Harness 是否完整，关键是每项运行责任是否有明确承担者；接通工具、保存消息或增加推理预算，都只能覆盖其中一部分。（[[wiki/sources/驾驭工程：Harness Engineering 运行系统全景|运行系统全景]]、[[wiki/sources/AI Agent：工具调用、MCP 与最小实现|最小 Agent 实现]]）

## 六种来源口径

| 来源 | Harness 的范围 | 这一定义回答什么 |
| --- | --- | --- |
| [[wiki/sources/上下文工程：提示词、上下文与 Harness 的职责边界\|Prompt／Context／Harness 对照]] | 以预设工作流、权限和检查约束执行 | 怎样区分任务表达、信息组织和执行治理 |
| [[wiki/syntheses/循环工程：从逐轮操作到外部调度\|循环工程]] | 包住 Prompt、Context 与 Loop 的共同外壳 | 工具、安全、隔离和恢复位于架构何处 |
| [[wiki/sources/驾驭工程：系列完结，下一步该往哪走？\|系列收尾篇]] | 模型之外的治理、优化和编排 | 作者怎样总括工程领域；明确不是统一定义 |
| [[wiki/sources/驾驭工程：HarnessX 可进化 Agent Harness\|HarnessX]] | 可序列化的配置、Processor 与生命周期挂载点 | 怎样把运行外壳变成可组合、可替换的优化对象 |
| [[wiki/sources/驾驭工程：Harness Engineering 运行系统全景\|运行系统全景]] | 覆盖任务完整生命周期，Harness 包含 Context、Context 包含 Prompt | 怎样统一任务、工具、状态、验证、恢复和接管 |
| [[wiki/sources/驾驭工程：Freehand 与模型自主决策的边界\|Freehand]] | 保留执行与反馈循环，让模型选择步骤、命令等待时间和历史取舍 | 哪些预设仍能帮助当前模型完成任务 |

这些资料讨论的层次不同。运行系统全景列出需要有人承担的职责，Freehand 研究其中哪些决定可以交给模型。引用时应保留各自的适用范围，不能把 HarnessX 的实现维度或某位作者的宽泛定义当成所有系统必须采用的标准。

## 从模型提议到验证与恢复

工具链的起点是模型提出动作。Function Calling 规范模型与应用之间的调用结构，MCP 规范应用与外部服务之间的连接；实际操作由客户端或服务执行。Claude Code 的 `tool_use`／`tool_result` 抓包显示，工具结果回到模型后才继续回答，但协议闭环本身不证明环境已经达到目标。（[[wiki/sources/AI Agent：工具调用、MCP 与最小实现|接口边界]]、[[wiki/sources/Claude Code：tool_use、tool_result 与客户端工具闭环|工具闭环抓包]]）

完整运行链还需要以下责任：

| 环节 | Harness 必须处理的问题 | 依据 |
| --- | --- | --- |
| 输入与能力准备 | 当前任务需要哪些规则、证据、工具及参数契约 | [[wiki/sources/上下文工程：提示词、上下文与 Harness 的职责边界\|职责边界]] |
| 授权 | 动作是否符合路径、工具、模式与人工审批规则 | [[wiki/sources/Claude Code：权限规则、Permission Mode 与本地放行\|权限系统]] |
| 执行与观测 | 在受控环境运行，记录返回、文件变化、通知与轨迹 | [[wiki/sources/驾驭工程：Claude Code Agent Runtime 架构拆解\|Runtime 架构]] |
| 独立验证 | 根据测试或环境状态判断结果，而非采用生成者的自我评价 | [[wiki/sources/驾驭工程：Harness Engineering 运行系统全景\|生成与验证分离]] |
| 继续、恢复或停止 | 区分传输失败、上下文溢出、输出截断与任务失败，保存可继续的状态 | [[wiki/sources/驾驭工程：Claude Code Agent Runtime 架构拆解\|运行闭环与恢复]] |

原文转述的 Anthropic Planner／Generator／Evaluator 与 Google DeepMind 相关验证架构的 Generator／Verifier／Reviser 支持同一判断：灵活生成与严格放行应由不同角色承担。这些机构案例仅用于比较生成、验证与修订职责，具体实现须以对应项目的代码与版本为依据。（[[wiki/sources/驾驭工程：Harness Engineering 运行系统全景#实践中的共同模式|组织案例与证据边界]]）Harness 执行质量门，[[wiki/syntheses/评估工程：从通用基准到业务质量门|评估工程]]定义合格证据；要跨轮自治，还须由[[wiki/syntheses/循环工程：从逐轮操作到外部调度|循环工程]]接上外部触发、持久状态、预算与停止条件。

故障处理也必须按责任定位。Codex 重连案例只在 HTTPS 可用、WebSocket 链路不稳定时调整传输能力，保留 Responses API 与身份验证；它支持区分传输、API 语义与认证，不能作为所有重连故障的通用修复。（[[wiki/sources/Codex：禁用 WebSocket 解决重复重连|传输故障边界]]）

## 状态必须分层保存

“Agent 有记忆”不足以解释恢复能力。Claude Code Runtime、`/compact` 与 AgentENV 分别展示了不同状态及其保存范围：

| 状态 | 保存目的 | 不能替代什么 |
| --- | --- | --- |
| 当前消息与工作摘要 | 让后续调用理解意图、约束与进度 | 无法单独恢复真实文件和进程 |
| 近期工具消息与附件 | 保持调用／返回配对，重新提供工作材料 | 不是完整执行环境快照 |
| 长期经验与会话检查点 | 跨任务复用知识，或继续已有会话 | 经验记忆不等于当前环境状态 |
| 文件系统、内存、进程和依赖 | 恢复本地执行现场 | 不回滚远程 API、外部事务或已发送消息 |

前两层由[[wiki/sources/Claude Code：compact 上下文压缩与工作现场恢复|压缩与工作现场恢复]]具体说明，长期记忆与会话状态见[[wiki/sources/驾驭工程：Claude Code Agent Runtime 架构拆解|Runtime 架构]]；环境层见[[wiki/sources/Agent 强化学习基础设施：Kimi K3 AgentENV|AgentENV]]。外部副作用仍需幂等键、日志和补偿流程，microVM 快照不会自动撤销已经发生的远程操作。

因此，子上下文隔离、Worktree 与沙箱不能互相替代：它们分别侧重信息、文件和执行环境。信息选择、压缩、缓存及按需加载的具体取舍由[[wiki/syntheses/上下文工程：有限窗口中的信息治理|上下文工程综合]]展开，运行责任需要明确“谁保存什么、能恢复到哪里”。

## 安全边界不能交给提示词独自承担

Claude Code 权限资料把模型提出动作与客户端放行分开：聊天约束指导模型，规则、Permission Mode 与 Sandbox 控制执行。无人值守也不等于放宽权限；资料中的 `dontAsk` 拒绝未预先允许且需要询问的操作，`bypassPermissions` 则只适合隔离、可重置的环境。具体优先级和模式行为受资料版本边界限制。（[[wiki/sources/Claude Code：权限规则、Permission Mode 与本地放行|权限系统]]）

能力加载与信任判断同样不同。Skill 按需读取只降低初始上下文成本，第三方说明和脚本仍可能接触项目、Shell 与凭据。WebSearch 子 Agent 只拥有搜索工具，缩小了不可信网页直接调用高权限工具的机会，但它返回的误导文字仍可能影响主 Agent；隔离不能替代来源核验。（[[wiki/sources/Claude Code：Skill 渐进式披露与第三方执行边界|Skill 信任边界]]、[[wiki/sources/Claude Code：WebSearch 子 Agent、服务端搜索与攻击面隔离|搜索隔离]]）

服务门控则控制另一层责任。Fable 5／Mythos 5 资料讨论身份、领域风险、分类器和回退策略；这些措施不能替代工具权限、生产访问控制、审计与回滚。原文记录的超过 95% 不触发回退以会话为分母，不是一般请求；不能从这项早期数据推出开放环境绝对安全。（[[wiki/sources/Agent 安全治理：Claude Fable 5 与 Mythos 5 的分层开放#网络安全门控|服务层门控与会话分母]]）

## 检查器是最小的行动模型

当主要失败来自非法动作时，确定性检查器可以只保留与合法性有关的状态，在执行前拒绝无效动作，无需先建设完整环境模拟器。AutoHarness 的游戏实验支持这种局部做法；它没有证明检查器能判断所有任务是否完成。（[[wiki/sources/Agent 世界模型：服务于行动的选择性压缩|检查器与世界模型]]）

检查器仍可能过期或被钻漏洞。应按已观察到的失败选择检查范围，再用真实执行和独立测试校准；动作合法、任务成功与业务合格是不同判定，不能共用一个未经验证的通过信号。

## 从静态外壳到可进化对象

HarnessX 用 Processor 与固定生命周期挂载点分离行为配置，再让 AEGIS 根据轨迹提出修改，由确定性闸门决定是否接受。这把外壳变为可优化对象，也把奖励作弊、遗忘和探索不足带入配置维护。（[[wiki/sources/驾驭工程：HarnessX 可进化 Agent Harness|HarnessX]]）

确定性闸门本身仍需检验：资料中的 `pass@2` 可以拒绝明显任务翻转，却看不到成功概率缓慢下降；tau3-Bench 中提醒规则逐次累积，最终形成合规率退化。放行规则可重复执行，不代表其覆盖已经充分。

不同任务对提示、工具或控制策略产生经评测确认的冲突时，多个 Harness 变体与任务路由可以缓解单一配置的反复牺牲；代价是版本、路由、回归测试和审计成本。变体应回应实际冲突，不作为默认架构。

训练协同还有两条不同路线：[[wiki/sources/大模型后训练：RLM Harness 组合泛化|RLM Harness]]通过外移上下文和程序化子调用学习可组合的分解方式；[[wiki/sources/大模型后训练：SKILLRL 技能增强强化学习|SKILLRL]]把轨迹蒸馏为技能并训练模型使用。HarnessX 则共享不同外壳产生的轨迹进行协同训练。三者共同扩大了学习对象，但不意味着不改模型也能获得所有训练收益；训练机制由[[wiki/syntheses/大模型后训练：从模仿到行为选择|后训练综合]]承接。

## 工程收益需要与模型升级比较

运行责任需要保留，实现组件需要复测。Harness 全景资料转述 Vercel 删减冗余工具后减少步骤、Token 与响应时间，并建议模型升级后通过移除组件复测其必要性。这支持维护最小充分工具集、删除已失效补偿措施，权限、验证和恢复仍是运行责任；组件删减的收益必须在具体模型升级前后对照验证。（[[wiki/sources/驾驭工程：Harness Engineering 运行系统全景|工程收益与模型升级]]、[[raw/sources/应用工程/驾驭工程/为什么你的Agent总翻车？Harness Engineering全拆解：Anthropic、OpenAI、DeepMind都在押注的Agent Runtime#五、风险与局限|升级回归与证据边界]]）

上述组织案例多来自厂商自述或行业归纳，不能拼接成统一效果证明；BrowseComp 的单／多 Agent 风险差异也只适用于对应配置。Claude Code Runtime 资料缺少源码仓库、Commit 和可复核快照，支持运行职责的结构性判断，不能保证其内部名称和数量适用于其他版本。

可进化外壳至少需要版本化配置、完整轨迹、可验证任务、确定性回退和独立回归集。HarnessX 实验没有独立留出测试集，只覆盖离散文本动作并依赖强根 Agent；RLM 与 SKILLRL 也受底座、任务可分解性或教师模型限制。现有证据支持 Harness 是重要优化对象，不能得出“瓶颈永远不在模型”。（[[wiki/sources/驾驭工程：HarnessX 可进化 Agent Harness|HarnessX 限制]]、[[wiki/sources/大模型后训练：RLM Harness 组合泛化|RLM 边界]]、[[wiki/sources/大模型后训练：SKILLRL 技能增强强化学习|SKILLRL 限制]]）

## 模型升级后，哪些决定可以交还给模型？

即使任务相同，换一款模型也会改变框架的相对表现。在 Terminal-Bench 4 上，从 Claude Code 换到 Freehand，Claude Sonnet 5.5 的平均通过率从 41.6% 降至 34.9%，Claude Opus 5.5 却从 54.9% 升至 61.9%。这种反转说明模型升级后值得复测旧规则。较弱模型只在这项基准上复测，不能把结果推广到主实验的全部五个领域。见 [[wiki/sources/驾驭工程：Freehand 与模型自主决策的边界#同一套预设为什么会有相反效果|模型与任务范围]]、[Freehand v2 图 5](https://arxiv.org/html/2612.02442v2#S5.F5)。

复测时先固定任务和验收条件，再从执行记录中选出要调整的规则。财报全文反复进入请求，可以尝试在窗口外筛选。编译期间不断查日志，可以让模型按任务设置等待时间。桌面操作丢失目标，则分别检查能否合并动作、清理旧截图时能否保留目标。每次调整都要比较完成率、每项费用与耗时。只统计工具数量，无法发现 mini-swe-agent 和 Freehand 同样只提供 Bash，等待策略却截然不同。见 [[wiki/sources/驾驭工程：Freehand 与模型自主决策的边界#三个任务中的额外开销|三个运行实例]]、[[wiki/syntheses/上下文工程：有限窗口中的信息治理#压缩：摘要历史，恢复工作现场|上下文取舍]]。

**把执行方法交给模型，权限和验收仍由外部系统负责**。例如模型可以决定一条编译命令等多久，评测环境仍限定整项任务的时间预算、可用资源和权限，并用独立验证器判分。Freehand 的实验在隔离环境中完成，没有验证直接放开生产环境权限的安全性。见 [论文 v2 附录 C](https://arxiv.org/html/2612.02442v2#A3.SS0.SSS0.Px3)、[[wiki/sources/驾驭工程：Freehand 与模型自主决策的边界#版本与比较范围|实验边界]]、[[wiki/sources/Claude Code：权限规则、Permission Mode 与本地放行|客户端放行]]和[[wiki/syntheses/评估工程：从通用基准到业务质量门#Agent 评估：从文本扩展到状态|按环境结果验收]]。

## 实现细节的阅读入口

以下资料保留协议字段、配置条件和当次实验数字；这些细节用于诊断具体系统，不作为 Harness 的固定架构：

- 请求组成与计量：[[wiki/sources/Codex：请求结构、服务端通信与 Token 计量|Codex 请求]]、[[wiki/sources/Claude Code：请求结构、SSE 与缓存 Token 计量|Claude Code 请求]]、[[wiki/sources/Claude Code：Thinking 模式、Adaptive 与 Effort|Thinking 控制]]。
- 缓存与配置生命周期：[[wiki/sources/Claude Code：多轮对话的前缀缓存与 Token 成本|多轮成本]]、[[wiki/sources/Claude Code：cache_control 断点与 20 Block 前缀回溯|缓存断点]]、[[wiki/sources/Claude Code：模型、工具、注入与 TTL 的缓存命中边界|命中边界]]、[[wiki/sources/Claude Code：第三方 API 的 cch 缓存失效与 Attribution Header|第三方缓存兼容]]。
- 能力发现与加载：[[wiki/sources/Claude Code：ToolSearch 延迟加载与缓存保持|ToolSearch]]、[[wiki/sources/Claude Code：Skill 渐进式披露与第三方执行边界|Skill]]。
- 模型接入应用的实例：[[wiki/sources/大语言模型：Qwen 3.5 的 MoE、混合注意力与应用演示|Qwen 3.5 与 Cline]]；跨模型的行动闭环见[[wiki/syntheses/AI Agent：从工具调用到可信行动|AI Agent 综合]]。
