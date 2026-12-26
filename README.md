# agy-mcp

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)][license]
[![Python](https://img.shields.io/badge/python-3.11%2B-blue.svg)][pyproject]
[![CI](https://github.com/Boulea7/agy-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/Boulea7/agy-mcp/actions/workflows/ci.yml)

简体中文 · [繁體中文][zh-tw] · [English][en] · [日本語][ja] · [Русский][ru]

通过 MCP 把代码审查交给 Google Antigravity CLI（`agy`）。短任务直接取回结果，长任务可以先拿到 `job_id`，再查看进度。

`MCP → agymcp (stdio) → bridge → agy / gemini`

## 安装与预演

需要 Python 3.11+ 和 [uv](https://astral.sh/uv/)。请另行安装 Google 的 `agy`，确认 `agy --version` 可用，再运行 `agy` 交互登录。

```bash
uv tool install agy-mcp
agy-doctor
agy-bridge --cd . --PROMPT "Review README.md" --mode review --backend agy --dry-run --debug
```

检查 `healthy` 和 `auth`。预演成功时 `success=true`，可在 `command_preview` 查看脱敏后的命令。两步都不调用模型，无法验证额度或在线响应。

## 连接客户端

在 Claude Code 中注册并检查连接。

```bash
claude mcp add agy -s user --transport stdio -- agymcp
claude mcp list
```

使用 Codex 时，在 `~/.codex/config.toml` 新增或更新以下配置，重启会话。Cursor、Cline 和 Continue 也可通过 stdio 启动 `agymcp`。

```toml
[mcp_servers.agy]
command = "agymcp"
args = []
```

先在客户端调用 `agy_doctor`，再用以下参数调用 `agy`。将 `cd` 换成项目的绝对路径。确认可以向模型发送项目内容后，再移除 `dry_run`。真实请求会消耗额度，`agy_start` 不支持预演。

默认的 `auto` 模式会在 `agy` 不可用时尝试 Gemini CLI。示例指定了后端，避免自动切换。

```json
{
  "PROMPT": "Review README.md for missing setup steps. Report findings only.",
  "cd": "/path/to/project",
  "backend": "agy",
  "mode": "review",
  "dry_run": true
}
```

可选的 Skill 会指导代理选择模式。用 `agy-install-skill --list-targets` 查看目录，再按需执行 `agy-install-skill --target codex`。

| `--target` | `--scope user` |
|---|---|
| `claude` | `~/.claude/skills/` |
| `codex` | `~/.agents/skills/` |
| `antigravity` | `~/.agy/skills/` |

<details>
<summary>交给本地代理安装</summary>

> 用 uv tool 从 PyPI 安装 agy-mcp，在当前客户端注册 agymcp。写入前告诉我会修改哪些文件，保留已有配置。只运行 doctor 和预演，报告 11 个工具是否可见、登录检查和待办项。安装 Skill 前先确认目标平台。

</details>

## 11 个 MCP 工具

| 工具 | 用途 |
|---|---|
| `agy` | 同步提交 `PROMPT`，用 `cd` 指定工作目录 |
| `agy_continue` | 用 `SESSION_ID` 继续会话 |
| `agy_start` | 后台启动任务，返回 `job_id` |
| `agy_status` | 查询状态 (`running`, `completed`, `failed`, `cancelled`, `upstream_error`, `unknown`) |
| `agy_read` | 读取事件流 (`raw`, `claude`, `codex`) |
| `agy_result` | 获取结果，省略 ID 则取最近完成的任务 |
| `agy_cancel` | 终止任务进程组 |
| `agy_sessions` | 列出最近会话 |
| `agy_doctor` | 检查环境、登录状态和 CLI 能力 |
| `agy_install_skill` | 安装协作技能 |
| `agy_purge` | 清理旧的本地会话 (`days > 0`) |

状态查询、事件读取、结果获取和取消都接受唯一的 `job_id` 前缀。

## 模式与写入范围

`agy` 不继承客户端对话。用 `review` 验证假设，用 `prototype` 请求待审查的补丁，长任务用 `agy_start` 和 `mode="long"`。

`execute` 要求显式设置 `allow_write=true`，默认在独立的 Git 工作树中运行。合并前检查差异。提示词过滤、日志脱敏和工作树都无法提供系统级沙箱隔离，请勿提交秘密信息。

## 参考资料

- [安装与排错][installation] · [示例][examples] · [安全边界][security]
- [架构][architecture] · [输出协议][output-strategy] · [CLI 能力][cli-capabilities] · [封装方式对比][comparison-with-cli-wrappers]
- [Claude Code][claude] · [Codex][agents] · [Antigravity][antigravity-system]
- [贡献指南][contributing] · [发布][release] · [Changelog][changelog] · [MIT][license]

[license]: https://github.com/Boulea7/agy-mcp/blob/main/LICENSE
[pyproject]: https://github.com/Boulea7/agy-mcp/blob/main/pyproject.toml
[zh-tw]: https://github.com/Boulea7/agy-mcp/blob/main/docs/README_ZH-TW.md
[en]: https://github.com/Boulea7/agy-mcp/blob/main/docs/README_EN.md
[ja]: https://github.com/Boulea7/agy-mcp/blob/main/docs/README_JA.md
[ru]: https://github.com/Boulea7/agy-mcp/blob/main/docs/README_RU.md
[installation]: https://github.com/Boulea7/agy-mcp/blob/main/docs/installation.md
[examples]: https://github.com/Boulea7/agy-mcp/blob/main/docs/examples.md
[security]: https://github.com/Boulea7/agy-mcp/blob/main/docs/security.md
[architecture]: https://github.com/Boulea7/agy-mcp/blob/main/docs/architecture.md
[output-strategy]: https://github.com/Boulea7/agy-mcp/blob/main/docs/output-strategy.md
[cli-capabilities]: https://github.com/Boulea7/agy-mcp/blob/main/docs/cli-capabilities.md
[comparison-with-cli-wrappers]: https://github.com/Boulea7/agy-mcp/blob/main/docs/comparison-with-cli-wrappers.md
[claude]: https://github.com/Boulea7/agy-mcp/blob/main/prompts/CLAUDE.md
[agents]: https://github.com/Boulea7/agy-mcp/blob/main/prompts/AGENTS.md
[antigravity-system]: https://github.com/Boulea7/agy-mcp/blob/main/prompts/antigravity-system.md
[contributing]: https://github.com/Boulea7/agy-mcp/blob/main/CONTRIBUTING.md
[release]: https://github.com/Boulea7/agy-mcp/blob/main/docs/release.md
[changelog]: https://github.com/Boulea7/agy-mcp/blob/main/CHANGELOG.md
