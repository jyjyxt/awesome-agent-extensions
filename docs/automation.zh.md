<!-- AUTO-GENERATED FILE. DO NOT EDIT DIRECTLY. Run `npm run build` instead. -->

# 自动化与 Hooks

> Hooks、在 CI 中运行的 Agent 工作流，以及定时或事件驱动的 Agent 自动化。

[← 返回主目录](../README.zh.md) · [English](automation.md)

> 🛡️ 安全分由官方 GitHub Actions 使用 [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) 自动扫描生成（满分 100，越高越安全：🟢 80–100 · 🟡 50–79 · 🔴 0–49），不可手动提交。

## 云与运维

| 名称 | 简介 | 兼容工具 | 安装 / 标签 | 安全分 | 活跃度 |
| --- | --- | --- | --- | --- | --- |
| **[Claude Code GitHub Action](https://github.com/anthropics/claude-code-action)** `官方` | Anthropic 官方 GitHub Action，可在 Issue 与 Pull Request 中运行 Claude Code，响应 @claude 提及、审查改动，或在任意工作流事件中自动执行任务。 | `Claude Code` | `uses: anthropics/claude-code-action@v1` | — | ⭐ 10.3k<br><sub>2026-12-10</sub> |
| **[Run Gemini CLI](https://github.com/google-github-actions/run-gemini-cli)** `官方` | Google 官方 GitHub Action，通过 Gemini CLI 在定时或事件触发下完成 Issue 分诊、PR 审查，以及按需的 @gemini-cli 协作。 | `Gemini CLI` | `/setup-github` | — | ⭐ 2.2k<br><sub>2026-11-29</sub> |
| **[Codex GitHub Action](https://github.com/openai/codex-action)** `官方` | OpenAI 官方 GitHub Action，可在 CI 中以受控权限运行 Codex，适用于 Pull Request 审查及其他自动化 Agent 任务。 | `Codex` | `uses: openai/codex-action@v1` | — | ⭐ 1.3k<br><sub>2026-12-07</sub> |

## 编排与多代理协作

| 名称 | 简介 | 兼容工具 | 安装 / 标签 | 安全分 | 活跃度 |
| --- | --- | --- | --- | --- | --- |
| **[GitHub Agentic Workflows](https://github.com/github/gh-aw)** `官方` | GitHub 官方 CLI 扩展，用 Markdown 编写 Agent 工作流并编译为带沙箱的 GitHub Actions，支持 Copilot、Claude Code、Codex、Gemini 与 Pi。 | `GitHub Copilot` `Claude Code` `Codex` `Gemini CLI` `+1` | `gh extension install github/gh-aw` | — | ⭐ 5.8k<br><sub>2026-12-10</sub> |
| **[Claude Code Hooks Mastery](https://github.com/disler/claude-code-hooks-mastery)** | Claude Code Hooks 实战参考仓库，提供可复制的示例，覆盖钩子生命周期、校验流程与团队自动化模式。 | `Claude Code` | `hooks` `examples` `lifecycle` | — | ⭐ 4.0k<br><sub>2026-03-04</sub> |

## 安全与合规

| 名称 | 简介 | 兼容工具 | 安装 / 标签 | 安全分 | 活跃度 |
| --- | --- | --- | --- | --- | --- |
| **[Destructive Command Guard](https://github.com/Dicklesworthstone/destructive_command_guard)** | 跨 Agent 安全 Hook，在编码 Agent 执行前拦截危险的 shell、Git 与文件系统命令，提供 50+ 规则包及 CI 扫描模式。 | `通用` `Claude Code` `Cursor` `GitHub Copilot` `+5` | `dcg install` | — | ⭐ 6.4k<br><sub>2026-12-09</sub> |

