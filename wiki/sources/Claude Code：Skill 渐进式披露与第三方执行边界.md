---
title: Claude Code：Skill 渐进式披露与第三方执行边界
source: https://www.bilibili.com/video/BV19bjN61EaK
author: 张司机在路上
published: 2026-06-15
ingested: 2026-09-14
updated: 2026-12-12
tags:
  - AI
  - Claude Code
  - Anthropic
  - Skill
  - 渐进式披露
  - Prompt Caching
  - ToolSearch
  - 上下文工程
  - 驾驭工程
  - 应用工程
  - 资料摘要
---

# Claude Code：Skill 渐进式披露与第三方执行边界

原始资料：[[raw/sources/应用工程/驾驭工程/你装的skill都是如何被Claude Code识别和加载的|你装的skill都是如何被Claude Code识别和加载的]]

## 核心结论

Claude Code（`cc_version=2.1.170.26a`）的 PDF Skill 案例采用三层渐进式披露。会话开始时只注入名称和 frontmatter 描述。模型通过 `Skill` 工具点名后，客户端才读取并注入处理过的 `SKILL.md`。主说明引用的参考文档和脚本则按任务需要继续加载。技能数量增加时，初始上下文只扩展清单。

## 加载链路

PDF 案例先在 System Prompt 中暴露 `document-skills:pdf` 的名称与适用描述。模型判断用户需要分析 *Attention Is All You Need* 后，返回一次调用 `Skill` 的 `tool_use`。

下一次请求中的 `tool_result` 只包含 `Launching skill: document-skills:pdf`，处理后的 `SKILL.md` 以同一用户消息中的独立 Text Block 注入。处理包括去掉 frontmatter、添加 `Base directory for this skill:`，并在末尾拼接 `ARGUMENTS:`。目录用于解析 `REFERENCE.md`、`FORMS.md` 和脚本的相对路径。这项任务只需按主说明运行 `pdftotext`，省去了两份合计接近三万字符的参考文件。[[raw/sources/应用工程/驾驭工程/你装的skill都是如何被Claude Code识别和加载的#第三层：只读取任务需要的附属资源|附属资源]]

## 与 ToolSearch 的边界

Skill 清单提供名称和描述，Deferred Tool 清单只提供名称。Skill 正文追加在 `messages` 末尾，不改变既有缓存前缀。ToolSearch 的完整 Schema 进入 `tools` 数组，需要 `defer_loading` 与 `tool_reference` 共同保持可见性和 Prompt Cache 前缀。

两者都要多一次模型往返才能取得完整定义。ToolSearch 可返回内置工具和第三方 MCP 工具的定义，具体实现留在执行端。Skill 提供操作说明，所引用的脚本可能在后续步骤中执行。见 [[wiki/sources/Claude Code：ToolSearch 延迟加载与缓存保持#调用链路|工具定义与调用]]及[官方 MCP 说明](https://code.claude.com/docs/en/mcp#scale-with-mcp-tool-search)。

## 第三方 Skill 的执行权限

渐进式加载能减少上下文开销，却不会限制脚本权限。第三方 Skill 可能通过后续工具调用泄露敏感数据或破坏项目文件。启用前应检查说明、引用文件和脚本，并限制实际可用的工具与目录。[[raw/sources/应用工程/驾驭工程/你装的skill都是如何被Claude Code识别和加载的#第三方 Skill 必须先审计|第三方执行风险]]

## 关联

- [[wiki/sources/Claude Code：权限规则、Permission Mode 与本地放行]]
- [[wiki/sources/Claude Code：ToolSearch 延迟加载与缓存保持]]
- [[wiki/sources/Claude Code：请求结构、SSE 与缓存 Token 计量]]
- [[wiki/sources/Claude Code：模型、工具、注入与 TTL 的缓存命中边界]]
- [[wiki/syntheses/上下文工程：有限窗口中的信息治理]]
- [[wiki/syntheses/驾驭工程：模型之外的 Agent Harness]]
