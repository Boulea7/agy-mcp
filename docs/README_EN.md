# agy-mcp (Русский)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](../LICENSE)
[![Python](https://img.shields.io/badge/python-3.11%2B-blue.svg)](../pyproject.toml)
[![CI](https://github.com/Boulea7/agy-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/Boulea7/agy-mcp/actions/workflows/ci.yml)

[简体中文](../README.md) · [繁體中文](README_ZH-TW.md) · English · [日本語](README_JA.md) · [Русский](README_RU.md)

Ask Google Antigravity CLI (`agy`) to review code from your MCP client. Get a reply in one call or start a background job and follow its progress by `job_id`.

`MCP → agymcp (stdio) → bridge → agy / gemini`

## Install and test locally

Start with Python 3.11+ and [uv](https://astral.sh/uv/). Install Google's `agy` separately, check that `agy --version` works, then run `agy` to sign in interactively.

```bash
uv tool install agy-mcp
agy-doctor
agy-bridge --cd . --PROMPT "Review README.md" --mode review --backend agy --dry-run --debug
```

Check both `healthy` and the `auth` entry. A successful dry run returns `success=true` and a redacted `command_preview`. Neither check calls the model or verifies available quota.

## Connect a client

Register the server in Claude Code and check the connection.

```bash
claude mcp add agy -s user --transport stdio -- agymcp
claude mcp list
```

For Codex, add or update this section in `~/.codex/config.toml` and restart the session. Cursor, Cline and Continue can also launch `agymcp` over stdio.

```toml
[mcp_servers.agy]
command = "agymcp"
args = []
```

Call `agy_doctor` in your client, then call `agy` with the arguments below. Replace `cd` with the absolute project path. Remove `dry_run` only when ready to share project content with the model. Live requests can use quota. `agy_start` has no dry run.

The default `auto` mode can fall back to Gemini CLI if `agy` is unavailable. The example selects the backend explicitly to prevent switching.

```json
{
  "PROMPT": "Review README.md for missing setup steps. Report findings only.",
  "cd": "/path/to/project",
  "backend": "agy",
  "mode": "review",
  "dry_run": true
}
```

Optional skills help agents choose a mode. Check destinations with `agy-install-skill --list-targets`, then install only what you need, e.g. `agy-install-skill --target codex`.

| `--target` | `--scope user` |
|---|---|
| `claude` | `~/.claude/skills/` |
| `codex` | `~/.agents/skills/` |
| `antigravity` | `~/.agy/skills/` |

<details>
<summary>Installation prompt for a local agent</summary>

> Install agy-mcp from PyPI with uv tool and register agymcp in this client. Explain file changes before writing and preserve existing settings. Run only doctor and a dry run. Report whether all 11 tools are visible, the auth check and remaining steps. Ask which platform to target before installing skills.

</details>

## 11 MCP tools

| Tool | Purpose |
|---|---|
| `agy` | Send `PROMPT` synchronously in directory `cd` |
| `agy_continue` | Resume a conversation by `SESSION_ID` |
| `agy_start` | Start a background job and return its `job_id` |
| `agy_status` | Check job status (`running`, `completed`, `failed`, `cancelled`, `upstream_error`, `unknown`) |
| `agy_read` | Read events (`raw`, `claude`, `codex`) |
| `agy_result` | Get the result, defaulting to the last finished job |
| `agy_cancel` | Stop the job's process group |
| `agy_sessions` | List recent sessions |
| `agy_doctor` | Check environment, auth indicators and CLI capabilities |
| `agy_install_skill` | Install collaboration skills |
| `agy_purge` | Prune old local sessions (`days > 0`) |

Status, read, result and cancel accept a unique prefix of `job_id`.

## Modes and write access

`agy` has its own conversation. Use `review` to check a hypothesis, `prototype` to request a patch for review, or `agy_start` with `mode="long"` for extended work.

`execute` requires explicit `allow_write=true` and uses a separate Git worktree by default. Review changes before merging. Prompt filtering, log redaction and worktrees provide no OS sandbox. Keep secrets out of prompts.

## Reference

- [Installation and troubleshooting](installation.md) · [Examples](examples.md) · [Security limits](security.md)
- [Architecture](architecture.md) · [Output protocols](output-strategy.md) · [CLI capabilities](cli-capabilities.md) · [Wrapper comparison](comparison-with-cli-wrappers.md)
- [Claude Code](../prompts/CLAUDE.md) · [Codex](../prompts/AGENTS.md) · [Antigravity](../prompts/antigravity-system.md)
- [Contributing](../CONTRIBUTING.md) · [Releases](release.md) · [Changelog](../CHANGELOG.md) · [MIT](../LICENSE)
