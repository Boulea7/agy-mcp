# agy-mcp (繁體中文)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](../LICENSE)
[![Python](https://img.shields.io/badge/python-3.11%2B-blue.svg)](../pyproject.toml)
[![CI](https://github.com/Boulea7/agy-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/Boulea7/agy-mcp/actions/workflows/ci.yml)

[简体中文](../README.md) · 繁體中文 · [English](README_EN.md) · [日本語](README_JA.md) · [Русский](README_RU.md)

透過 MCP 將程式碼審查交給 Google Antigravity CLI（`agy`）。短任務可以直接取得結果，長任務則先取得 `job_id`，再查詢進度。

`MCP → agymcp (stdio) → bridge → agy / gemini`

## 安裝與試跑

需要 Python 3.11 以上版本與 [uv](https://astral.sh/uv/)。請另外安裝 Google 的 `agy`，確認 `agy --version` 能執行，再執行 `agy` 互動式登入。

```bash
uv tool install agy-mcp
agy-doctor
agy-bridge --cd . --PROMPT "Review README.md" --mode review --backend agy --dry-run --debug
```

檢查 `healthy` 和 `auth`。試跑成功時會回傳 `success=true`，可在 `command_preview` 查看遮蔽敏感資訊後的指令。這兩步都不會呼叫模型，也無法確認剩餘額度或線上回應。

## 連接用戶端

在 Claude Code 中註冊並檢查連線。

```bash
claude mcp add agy -s user --transport stdio -- agymcp
claude mcp list
```

使用 Codex 時，請在 `~/.codex/config.toml` 新增或更新以下設定，再重新啟動工作階段。Cursor、Cline 和 Continue 也能透過 stdio 啟動 `agymcp`。

```toml
[mcp_servers.agy]
command = "agymcp"
args = []
```

先在用戶端呼叫 `agy_doctor`，再用以下參數呼叫 `agy`。將 `cd` 換成專案的絕對路徑。確認可以將專案內容送給模型後，再移除 `dry_run`。實際請求會用到額度，`agy_start` 不支援試跑。

預設的 `auto` 模式會在 `agy` 無法使用時嘗試 Gemini CLI。範例指定了後端，避免自動切換。

```json
{
  "PROMPT": "Review README.md for missing setup steps. Report findings only.",
  "cd": "/path/to/project",
  "backend": "agy",
  "mode": "review",
  "dry_run": true
}
```

選用的 Skill 會引導代理程式選擇模式。用 `agy-install-skill --list-targets` 查看目錄，再視需要執行 `agy-install-skill --target codex`。

| `--target` | `--scope user` |
|---|---|
| `claude` | `~/.claude/skills/` |
| `codex` | `~/.agents/skills/` |
| `antigravity` | `~/.agy/skills/` |

<details>
<summary>交給本機代理程式安裝</summary>

> 使用 uv tool 從 PyPI 安裝 agy-mcp，在目前的用戶端註冊 agymcp。寫入前說明要修改的檔案，保留原有設定。只執行 doctor 和試跑，回報是否看得到 11 個工具、登入檢查結果及待辦事項。安裝 Skill 前先確認平台。

</details>

## 11 個 MCP 工具

| 工具 | 用途 |
|---|---|
| `agy` | 同步送出 `PROMPT`，用 `cd` 指定工作目錄 |
| `agy_continue` | 以 `SESSION_ID` 延續對話 |
| `agy_start` | 在背景啟動任務，傳回 `job_id` |
| `agy_status` | 查詢狀態 (`running`, `completed`, `failed`, `cancelled`, `upstream_error`, `unknown`) |
| `agy_read` | 讀取事件串流 (`raw`, `claude`, `codex`) |
| `agy_result` | 取得結果，省略 ID 時會選取最近完成的任務 |
| `agy_cancel` | 終止任務的行程群組 |
| `agy_sessions` | 列出最近的工作階段 |
| `agy_doctor` | 檢查環境、登入狀態與 CLI 功能 |
| `agy_install_skill` | 安裝協作技能 |
| `agy_purge` | 清理本機舊的工作階段 (`days > 0`) |

查詢狀態、讀取事件、取得結果與取消任務都接受可唯一識別任務的 `job_id` 前綴。

## 模式與寫入範圍

`agy` 不會沿用用戶端的對話。用 `review` 檢驗假設，用 `prototype` 產生待審查的修補檔，長任務搭配 `agy_start` 和 `mode="long"`。

`execute` 需明確設定 `allow_write=true`，預設在獨立的 Git 工作樹中執行。合併前請檢查差異。提示詞過濾、記錄遮蔽與工作樹都無法提供系統層級的沙箱隔離，請勿提交機密資訊。

## 參考資料

- [安裝與疑難排解](installation.md) · [範例](examples.md) · [安全限制](security.md)
- [架構](architecture.md) · [輸出協定](output-strategy.md) · [CLI 功能](cli-capabilities.md) · [封裝方式比較](comparison-with-cli-wrappers.md)
- [Claude Code](../prompts/CLAUDE.md) · [Codex](../prompts/AGENTS.md) · [Antigravity](../prompts/antigravity-system.md)
- [貢獻指南](../CONTRIBUTING.md) · [發布](release.md) · [Changelog](../CHANGELOG.md) · [MIT](../LICENSE)
