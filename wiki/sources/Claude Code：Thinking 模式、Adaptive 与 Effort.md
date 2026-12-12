---
title: Claude Code：Thinking 模式、Adaptive 与 Effort
source: https://www.bilibili.com/video/BV1fc5j62E1Q
author: 张司机在路上
published: 2026-05-10
ingested: 2026-09-14
updated: 2026-12-12
tags:
  - AI
  - Claude Code
  - Anthropic
  - Thinking
  - Reasoning
  - Transformer
  - 驾驭工程
  - 应用工程
  - 资料摘要
---

# Claude Code：Thinking 模式、Adaptive 与 Effort

原始资料：[[raw/sources/应用工程/驾驭工程/Thinking模式是如何让Claude Code变聪明的|Thinking模式是如何让Claude Code变聪明的]]

## 核心结论

Thinking 模式允许模型在回答或请求工具之前生成中间推理。`thinking.type` 决定是否采用自适应思考，`output_config.effort` 调节推理投入。两者都不能单独预测最终答案的质量。[[raw/sources/应用工程/驾驭工程/Thinking模式是如何让Claude Code变聪明的#响应中的 Thinking Block 与 Text Block|响应结构]]

## 运行时控制

- `thinking.type = "adaptive"` 让模型根据任务复杂度决定是否思考及思考深度，不表示每次请求都强制生成相同长度的推理。
- `effort: high` 表示当次请求的推理强度。可选档位包括 `low`、`medium`、`high`、`xhigh` 和 `max`。不同模型支持的档位有别，升档通常会增加推理投入，无法由档位直接读出固定的 Token 预算。见 [官方模型配置](https://code.claude.com/docs/en/model-config#adjust-effort-level)。
- TTL 案例的 `content` 数组先出现 `type: thinking` 再出现 Text Block。[Anthropic SDK 的自适应思考类型](https://github.com/anthropics/anthropic-sdk-python/blob/main/src/anthropic/types/thinking_config_adaptive_param.py) 允许返回思考摘要或省略思考文本。可见内容和模型内部使用的完整推理上下文应分开看。

## TTL 缓存案例

`cache.js` 提供 `set` 与 `get`。`app.js` 写入 `user:1` 并设置一秒 TTL，两秒后读取时预期为 `null`，实际仍返回原值。该请求使用 `thinking.type = "adaptive"` 与 `output_config.effort = "high"`。

Thinking Block 将根因定位为 `get` 只读取值、没有检查过期时间。Text Block 建议在读取时比较 `Date.now()` 与 `entry.expiry`，过期后从 `Map` 删除并返回 `null`。这种按读取时机清理过期条目的策略称为惰性淘汰（Lazy Eviction）。[[raw/sources/应用工程/驾驭工程/Thinking模式是如何让Claude Code变聪明的#TTL 缓存案例|失效条件与修复]]

该案例只有一次响应，无法量化开启 Thinking 对正确率、延迟或 Token 消耗的影响。判断收益需要同题对照与重复测试。

## 训练能力与可见推理

预训练、指令微调、RLHF 与推理训练可以解释模型如何习得逐步作答的习惯。例如，训练样本可以将 $2(x-3)=14$ 拆成 $x-3=7$ 和 $x=10$。这是作者提出的训练示意，Claude 各型号的具体训练配方与消融结果并未由此确定。[[raw/sources/应用工程/驾驭工程/Thinking模式是如何让Claude Code变聪明的#推理习惯怎样形成|逐步样本]]

可见的 Thinking Block 可以是推理摘要。它只反映返回给客户端的内容，无法展示模型全部内部计算，也不能保证推理忠实或结论正确。

## 关联

- [[wiki/sources/Claude Code：cache_control 断点与 20 Block 前缀回溯]]
- [[wiki/sources/Claude Code：请求结构、SSE 与缓存 Token 计量]]
- [[wiki/sources/Claude Code：模型、工具、注入与 TTL 的缓存命中边界]]
- [[wiki/syntheses/模型推理：从 Token、Latent 到多模态交错思维]]
- [[wiki/syntheses/大模型后训练：从模仿到行为选择]]
- [[wiki/syntheses/驾驭工程：模型之外的 Agent Harness]]
