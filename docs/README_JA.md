# agy-mcp (日本語)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](../LICENSE)
[![Python](https://img.shields.io/badge/python-3.11%2B-blue.svg)](../pyproject.toml)
[![CI](https://github.com/Boulea7/agy-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/Boulea7/agy-mcp/actions/workflows/ci.yml)

[简体中文](../README.md) · [繁體中文](README_ZH-TW.md) · [English](README_EN.md) · 日本語 · [Русский](README_RU.md)

MCP クライアントから Google Antigravity CLI（`agy`）にコードレビューを依頼できます。短い処理はその場で結果を受け取り、時間のかかる処理はバックグラウンドで実行して `job_id` で進捗を確認できます。

`MCP → agymcp (stdio) → bridge → agy / gemini`

## インストールと動作確認

Python 3.11 以上と [uv](https://astral.sh/uv/) が必要です。Google の `agy` は別途インストールしてください。`agy --version` で動作を確認し、`agy` を起動してログインします。

```bash
uv tool install agy-mcp
agy-doctor
agy-bridge --cd . --PROMPT "Review README.md" --mode review --backend agy --dry-run --debug
```

`healthy` と `auth` の両方を確認してください。試行が成功すると `success=true` が返り、機密情報を伏せたコマンドを `command_preview` で確認できます。どちらの確認もモデルを呼び出さないため、残りの利用枠や実際の応答は確認できません。

## クライアントの設定

Claude Code にサーバーを登録して接続を確認します。

```bash
claude mcp add agy -s user --transport stdio -- agymcp
claude mcp list
```

Codex では `~/.codex/config.toml` に次の設定を追加または反映し、セッションを再起動します。Cursor、Cline、Continue でも stdio 経由で `agymcp` を起動できます。

```toml
[mcp_servers.agy]
command = "agymcp"
args = []
```

クライアントで `agy_doctor` を呼び出し、次の引数で `agy` を試します。`cd` はプロジェクトの絶対パスに置き換えます。内容をモデルに送信してよいことを確認してから `dry_run` を外してください。実際のリクエストは利用枠を消費することがあります。`agy_start` では試行できません。

既定の `auto` では `agy` が使えない場合に Gemini CLI を試します。この例では切り替えを防ぐため、バックエンドを指定しています。

```json
{
  "PROMPT": "Review README.md for missing setup steps. Report findings only.",
  "cd": "/path/to/project",
  "backend": "agy",
  "mode": "review",
  "dry_run": true
}
```

モードの選択を支援するスキルは任意です。`agy-install-skill --list-targets` で保存先を確認してから、必要に応じて `agy-install-skill --target codex` を実行してください。

| `--target` | `--scope user` |
|---|---|
| `claude` | `~/.claude/skills/` |
| `codex` | `~/.agents/skills/` |
| `antigravity` | `~/.agy/skills/` |

<details>
<summary>ローカルエージェントにインストールを依頼する</summary>

> uv tool で PyPI から agy-mcp をインストールし、このクライアントに agymcp を登録してください。変更するファイルを事前に説明し、既存の設定は残してください。確認は doctor と試行だけに限定し、11 個のツールが見えるか、認証の確認結果、残りの手順を報告してください。スキルを入れる前に対象を確認してください。

</details>

## 11 個の MCP ツール

| ツール | 用途 |
|---|---|
| `agy` | 作業ディレクトリ `cd` で `PROMPT` を実行し、結果を待つ |
| `agy_continue` | `SESSION_ID` で会話を再開する |
| `agy_start` | バックグラウンドで実行し、`job_id` を返す |
| `agy_status` | 進捗を確認する (`running`, `completed`, `failed`, `cancelled`, `upstream_error`, `unknown`) |
| `agy_read` | イベントを読み取る (`raw`, `claude`, `codex`) |
| `agy_result` | 結果を取得する。ID を省略すると直近に完了したジョブが対象 |
| `agy_cancel` | ジョブのプロセスグループを停止する |
| `agy_sessions` | 最近のセッションを一覧表示する |
| `agy_doctor` | 環境、認証状態の手がかり、CLI の機能を確認する |
| `agy_install_skill` | 連携用スキルを導入する |
| `agy_purge` | 古いローカルセッションを削除する (`days > 0`) |

状態の確認、イベントの読み取り、結果の取得、キャンセルには、一意に識別できる `job_id` の先頭部分も使えます。

## モードと書き込み権限

`agy` はクライアントの会話を引き継ぎません。仮説の検証には `review`、レビュー用の差分作成には `prototype`、長時間の処理には `agy_start` と `mode="long"` を使います。

`execute` には明示的な `allow_write=true` が必要です。既定では別の Git ワークツリーを使います。マージ前に差分を確認してください。入力の検査、ログのマスキング、ワークツリーだけでは OS レベルの隔離はできません。機密情報を入力しないでください。

## 参考資料

- [導入とトラブル対応](installation.md) · [使用例](examples.md) · [安全対策と制限](security.md)
- [構成](architecture.md) · [出力形式](output-strategy.md) · [CLI の機能](cli-capabilities.md) · [ラッパーの比較](comparison-with-cli-wrappers.md)
- [Claude Code](../prompts/CLAUDE.md) · [Codex](../prompts/AGENTS.md) · [Antigravity](../prompts/antigravity-system.md)
- [開発への参加](../CONTRIBUTING.md) · [リリース](release.md) · [Changelog](../CHANGELOG.md) · [MIT](../LICENSE)
