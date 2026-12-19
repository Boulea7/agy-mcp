# agy-mcp (Русский)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](../LICENSE)
[![Python](https://img.shields.io/badge/python-3.11%2B-blue.svg)](../pyproject.toml)
[![CI](https://github.com/Boulea7/agy-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/Boulea7/agy-mcp/actions/workflows/ci.yml)

[简体中文](../README.md) · [繁體中文](README_ZH-TW.md) · [English](README_EN.md) · [日本語](README_JA.md) · Русский

Поручите проверку кода Google Antigravity CLI (`agy`) прямо из MCP-клиента. Короткий запрос возвращает ответ сразу. Долгую задачу можно запустить в фоне и следить за её ходом по `job_id`.

`MCP → agymcp (stdio) → bridge → agy / gemini`

## Установка и пробный запуск

Понадобятся Python 3.11 или новее и [uv](https://astral.sh/uv/). Отдельно установите `agy` от Google. Проверьте версию командой `agy --version`, затем запустите `agy` и войдите в аккаунт.

```bash
uv tool install agy-mcp
agy-doctor
agy-bridge --cd . --PROMPT "Review README.md" --mode review --backend agy --dry-run --debug
```

Проверьте `healthy` и отдельно пункт `auth`. При успешном пробном запуске вы увидите `success=true` и команду со скрытыми конфиденциальными данными в `command_preview`. Обе проверки обходятся без обращения к модели и не проверяют остаток квоты.

## Подключение клиента

Зарегистрируйте сервер в Claude Code и проверьте подключение.

```bash
claude mcp add agy -s user --transport stdio -- agymcp
claude mcp list
```

Для Codex добавьте или обновите этот раздел в `~/.codex/config.toml` и перезапустите сеанс. В Cursor, Cline и Continue укажите команду `agymcp` и транспорт stdio.

```toml
[mcp_servers.agy]
command = "agymcp"
args = []
```

Вызовите `agy_doctor` из клиента, затем передайте инструменту `agy` параметры ниже. Замените `cd` абсолютным путём к проекту. Убирайте `dry_run`, только если содержимое проекта можно отправить модели. Реальный запрос может расходовать квоту. У `agy_start` нет пробного режима.

В режиме `auto` по умолчанию при недоступности `agy` возможен переход на Gemini CLI. В примере явно указан нужный провайдер.

```json
{
  "PROMPT": "Review README.md for missing setup steps. Report findings only.",
  "cd": "/path/to/project",
  "backend": "agy",
  "mode": "review",
  "dry_run": true
}
```

Необязательные навыки помогают агенту выбрать режим. Посмотрите каталоги командой `agy-install-skill --list-targets` и установите нужный навык, например `agy-install-skill --target codex`.

| `--target` | `--scope user` |
|---|---|
| `claude` | `~/.claude/skills/` |
| `codex` | `~/.agents/skills/` |
| `antigravity` | `~/.agy/skills/` |

<details>
<summary>Запрос для установки через локального агента</summary>

> Установи agy-mcp из PyPI через uv tool и зарегистрируй agymcp в этом клиенте. Перед записью объясни, какие файлы изменятся, и сохрани текущие настройки. Выполни только диагностику и пробный запуск. Сообщи, видны ли все 11 инструментов, как прошла проверка входа и что осталось сделать. Перед установкой навыков уточни платформу.

</details>

## 11 инструментов MCP

| Инструмент | Назначение |
|---|---|
| `agy` | Выполнить `PROMPT` в каталоге `cd` и дождаться ответа |
| `agy_continue` | Продолжить сеанс по `SESSION_ID` |
| `agy_start` | Запустить фоновую задачу и получить `job_id` |
| `agy_status` | Проверить состояние задачи (`running`, `completed`, `failed`, `cancelled`, `upstream_error`, `unknown`) |
| `agy_read` | Прочитать поток событий (`raw`, `claude`, `codex`) |
| `agy_result` | Получить результат. Без ID выбирается последняя завершённая задача |
| `agy_cancel` | Остановить группу процессов задачи |
| `agy_sessions` | Показать недавние сеансы |
| `agy_doctor` | Проверить окружение, признаки авторизации и возможности CLI |
| `agy_install_skill` | Установить навыки для совместной работы |
| `agy_purge` | Удалить старые локальные сеансы (`days > 0`) |

Для проверки состояния, чтения событий, получения результата и отмены достаточно уникального префикса `job_id`.

## Режимы и права записи

У `agy` свой контекст разговора. Выберите `review` для проверки гипотезы, `prototype` для подготовки патча к проверке или `agy_start` с `mode="long"` для длительной работы.

Для `execute` явно задайте `allow_write=true`. По умолчанию изменения остаются в отдельном рабочем дереве Git. Проверьте их перед слиянием. Фильтрация запросов, маскирование данных в журналах и рабочие деревья не изолируют процесс на уровне ОС. Не передавайте секреты.

## Справочные материалы

- [Установка и диагностика](installation.md) · [Примеры](examples.md) · [Ограничения защиты](security.md)
- [Архитектура](architecture.md) · [Протоколы вывода](output-strategy.md) · [Возможности CLI](cli-capabilities.md) · [Сравнение обёрток](comparison-with-cli-wrappers.md)
- [Claude Code](../prompts/CLAUDE.md) · [Codex](../prompts/AGENTS.md) · [Antigravity](../prompts/antigravity-system.md)
- [Участие в разработке](../CONTRIBUTING.md) · [Выпуск версий](release.md) · [Changelog](../CHANGELOG.md) · [MIT](../LICENSE)
