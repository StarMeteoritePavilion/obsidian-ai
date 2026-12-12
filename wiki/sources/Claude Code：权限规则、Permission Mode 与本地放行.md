---
title: Claude Code：权限规则、Permission Mode 与本地放行
source: https://www.bilibili.com/video/BV19AEq66Epq
author: 张司机在路上
published: 2026-06-11
ingested: 2026-09-14
updated: 2026-12-12
tags:
  - AI
  - Claude Code
  - Permission
  - 权限控制
  - Sandbox
  - Prompt Injection
  - 驾驭工程
  - 应用工程
  - 资料摘要
---

# Claude Code：权限规则、Permission Mode 与本地放行

原始资料：[[raw/sources/应用工程/驾驭工程/Claude Code权限系统Permission是如何工作的|Claude Code权限系统Permission是如何工作的]]

## 核心结论

Claude 模型负责提出 `Read`、`Edit` 或 `Bash` 等动作，运行在用户电脑上的 Claude Code 在真正执行前检查工具类型、权限规则与 Permission Mode。`CLAUDE.md` 和聊天约束主要指导模型。`allow`、`ask`、`deny`、模式与更底层的沙箱共同限制实际可执行的操作。

## 权限规则

项目规则通常写在 `.claude/settings.json` 的 `permissions` 中，可通过 `/permissions` 查看。示例按 `deny > ask > allow` 处理命中多条规则的操作。只读工具通常可以直接执行，但仍受路径和明确规则限制。[[raw/sources/应用工程/驾驭工程/Claude Code权限系统Permission是如何工作的#`allow`、`ask` 与 `deny`|权限配置]]

| 规则 | 处理方式 | 示例 |
| --- | --- | --- |
| `allow` | 自动允许 | `Bash(npm run test)`、`Bash(git status)`、`Read(src/**)`、`WebFetch(domain:example.com)` |
| `ask` | 向用户确认 | `Bash(git commit *)` |
| `deny` | 直接拒绝 | `Bash(git push *)`、`Read(./.env)` |

## 六种 Permission Mode

| 模式 | 默认行为与适用范围 |
| --- | --- |
| `default` | 通常允许读取，对可能产生副作用的动作询问用户。 |
| `acceptEdits` | 自动接受工作目录内的编辑和部分文件操作，敏感路径、依赖安装和远程操作仍可能受限。 |
| `plan` | 以只读方式探索和规划。 |
| `auto` | 先处理明确规则，再把许多需要审批的动作和上下文交给后台分类器。 |
| `dontAsk` | 执行已允许的操作，拒绝原本需要弹窗确认的动作，适合 CI 和后台任务。 |
| `bypassPermissions` | 跳过大部分提示，仅适合隔离且可重置的环境。 |

启动时可用 `claude --permission-mode acceptEdits` 指定模式，或配置 `permissions.defaultMode`。按[官方模式切换说明](https://code.claude.com/docs/en/permission-modes#switch-permission-modes)，`Shift+Tab` 可在 `default`、`acceptEdits`、`plan` 等模式间切换，只有当前会话满足可用性条件时，`auto` 才加入循环。[[raw/sources/应用工程/驾驭工程/Claude Code权限系统Permission是如何工作的#Permission Mode 是本次任务的基线|任务基线]]

## 工作目录、无人值守与隔离

`acceptEdits` 的示例覆盖 `Edit`、`Write`、`MultiEdit` 以及 `mkdir`、`touch`、`rm`、`rmdir`、`mv`、`cp`、`sed` 等操作。修改 `~/.ssh/config`、执行 `npm install` 或 `git push` 仍可能提示或被阻止。在 `dontAsk` 下，未预先允许且原本需要确认的 `npm install` 会被拒绝。[[raw/sources/应用工程/驾驭工程/Claude Code权限系统Permission是如何工作的#`acceptEdits` 只放宽工作目录内的编辑|编辑范围]]、[[raw/sources/应用工程/驾驭工程/Claude Code权限系统Permission是如何工作的#`dontAsk` 用拒绝代替无人值守等待|无人值守]]

`auto` 的分类器可能参考聊天中的限制，但长对话和压缩会使这些信息丢失。持续有效的禁止项应写入 `deny`。`bypassPermissions` 的旧参数为 `claude --dangerously-skip-permissions`，应将其使用范围限制在独立容器、Dev Container、虚拟机或可重置沙盒内，避免暴露真实 Home 目录、生产仓库和云资源。[[raw/sources/应用工程/驾驭工程/Claude Code权限系统Permission是如何工作的#`auto` 用 Classifier 减少审批疲劳|自动审批]]、[[raw/sources/应用工程/驾驭工程/Claude Code权限系统Permission是如何工作的#`bypassPermissions` 必须配合隔离环境|环境隔离]]

## 关联

- [[wiki/sources/Claude Code：compact 上下文压缩与工作现场恢复|Claude Code：/compact 上下文压缩与工作现场恢复]]
- [[wiki/sources/Claude Code：Skill 渐进式披露与第三方执行边界]]
- [[wiki/sources/Claude Code：tool_use、tool_result 与客户端工具闭环]]
- [[wiki/syntheses/AI Agent：从工具调用到可信行动]]
- [[wiki/syntheses/驾驭工程：模型之外的 Agent Harness]]
