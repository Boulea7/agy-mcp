# 参与 agy-mcp 开发

本项目采用 [MIT 许可证](LICENSE)。先用 [README](README.md) 中的预演命令核对参数，再按改动范围选择测试。

## 从调用入口追踪

| 改动 | 入口 | 相关测试 |
|---|---|---|
| MCP 参数、结构化响应 | [server.py](src/agy_mcp/server.py)、[models.py](src/agy_mcp/models.py) | [MCP 工具](tests/test_mcp_server.py) |
| 命令构造和后端选择 | [bridge.py](src/agy_mcp/bridge.py)、[routing.py](src/agy_mcp/routing.py)、[适配器](src/agy_mcp/adapters/) | [桥接流程](tests/test_bridge.py)、[能力探测](tests/test_capability_detection.py) |
| 后台任务与持久化 | [supervisor.py](src/agy_mcp/supervisor.py)、[session_store.py](src/agy_mcp/session_store.py) | [任务生命周期](tests/test_supervisor.py)、[会话存储](tests/test_session_store.py) |
| 写入权限和隔离 | [safety.py](src/agy_mcp/safety.py)、[worktree.py](src/agy_mcp/worktree.py) | [安全策略](tests/test_safety.py)、[工作树](tests/test_worktree.py) |
| Skill 安装 | [install.py](src/agy_mcp/install.py) | [两份内容一致性](tests/test_install_skill_drift.py) |

修改 [skills](skills/) 时同步更新 [包内副本](src/agy_mcp/_skill_bodies/)。提交问题或失败用例时，优先用 [模拟 CLI](tests/fixtures/) 和临时目录复现，移除私人路径、认证信息和真实会话内容。

## 本地验证

在仓库根目录使用 uv 和 Python 3.12 复现 [CI](.github/workflows/ci.yml) 主任务。兼容性任务还会在 Ubuntu 和 macOS 上使用 Python 3.11、3.13 运行测试。

```bash
uv sync --python 3.12
uv run --python 3.12 ruff check src tests scripts
uv run --python 3.12 pytest -q
uv build
uv run --python 3.12 python scripts/check_release_artifacts.py
```

手动测试 stdio 服务可让 MCP 客户端从仓库根目录启动 `uv run agymcp`，先调用 `agy_doctor`。只检查命令构造可运行以下预演。

```bash
uv run agy-bridge --cd . --PROMPT "Review README.md" --mode review --dry-run --debug
```

## 提交 PR

- 说明要解决的问题、复现方法、改动前后的结果和实际执行的检查。明确区分模拟 CLI、预演和真实调用。
- 改动工具字段时，检查旧客户端的默认值、错误响应和 [调用示例](docs/examples.md)。涉及写入权限时，覆盖拒绝写入和工作树创建失败两种情况。
- 文档改动请检查五种语言的导航、参数名和文件路径，运行 `git diff --check`。根 README 也会显示在 PyPI 上。请在文末用完整的 GitHub 链接引用仓库文件，其他文档可使用相对路径。
- 仓库文档与源码发行包的文件列表有区别。如需调整发行内容，请同时核对 [Hatch 配置](pyproject.toml)、[产物检查器](scripts/check_release_artifacts.py) 和 [发行测试](tests/test_release_artifacts.py)。详见[发布手册](docs/release.md)。
