# 第 2 章：源码地图

这一页按目录给出阅读路线。Hermes 代码量很大，直接全文搜索某个功能容易被兼容层、测试 helper、平台 adapter 和插件实现淹没；更有效的方式是先锁定 ownership boundary。

## 2.1 根入口

| 路径 | 作用 |
| --- | --- |
| `hermes` | 仓库根目录下的启动脚本。 |
| `hermes_bootstrap.py` | 启动/引导逻辑。 |
| `hermes_cli/main.py` | `hermes` CLI 子命令入口，包含安装、配置、模型、gateway、skills、curator 等命令族。 |
| `pyproject.toml` | Python 包、依赖、entry points 和工具配置。 |
| `README.md` / `README.zh-CN.md` | 产品层介绍，不等于源码机制说明。 |

## 2.2 Agent runtime

| 路径 | 作用 |
| --- | --- |
| `run_agent.py` | `AIAgent` 主类。负责 prompt、provider、tool loop、fallback、compression、memory/session persistence。 |
| `agent/prompt_builder.py` | system prompt 组装：personality、memory、skills、context files、tool guidance。 |
| `agent/context_compressor.py` | 默认 context engine 和压缩逻辑。 |
| `agent/context_engine.py` | ContextEngine ABC。 |
| `agent/prompt_caching.py` | Anthropic/OpenRouter prompt cache marker 与统计。 |
| `agent/auxiliary_client.py` | vision、compression、session_search、curator 等辅助模型路由。 |
| `agent/background_review.py` | 会话后 memory/skill 自改进复盘 fork。 |

## 2.3 工具系统

| 路径 | 作用 |
| --- | --- |
| `model_tools.py` | 工具 schema 生成、MCP/插件发现、dispatch、hook、agent-level tool guard。 |
| `tools/registry.py` | 工具自注册表、可用性检查、schema 返回、handler dispatch。 |
| `toolsets.py` | toolset 定义，决定哪些工具暴露给哪些平台/配置。 |
| `toolset_distributions.py` | toolset distribution 和预设相关逻辑。 |
| `tools/approval.py` | 危险命令检测、session/permanent approval。 |
| `tools/terminal_tool.py` | terminal tool orchestration 和 approval callback 接入。 |
| `tools/environments/` | local、docker、ssh、modal、daytona、singularity 等终端后端。 |
| `tools/mcp_tool.py` | MCP server 工具发现与调用。 |
| `tools/skill_manager_tool.py` | `skill_manage`，agent 写入/维护 skills 的主工具。 |

## 2.4 CLI / TUI / Gateway

| 路径 | 作用 |
| --- | --- |
| `cli.py` | 经典交互 CLI，包含 `HermesCLI`、prompt_toolkit、Rich 输出、slash command dispatch。 |
| `hermes_cli/commands.py` | Slash command 中央注册表，驱动 CLI/Gateway/TUI/Telegram/Slack 的命令面。 |
| `hermes_cli/config.py` | `DEFAULT_CONFIG`、`.env` metadata、配置迁移、secret 保存、profile/env 注入。 |
| `hermes_cli/skin_engine.py` | CLI skin/theme 系统。 |
| `gateway/run.py` | GatewayRunner，消息平台事件处理、授权、session routing、agent execution。 |
| `gateway/platforms/` | Telegram、Discord、Slack、WhatsApp、Matrix、Email、Webhook 等 adapter。 |
| `ui-tui/` | Ink/React 终端 UI。 |
| `tui_gateway/server.py` | TUI Python JSON-RPC 后端，拥有真实 agent/session runtime。 |

## 2.5 状态、记忆、上下文

| 路径 | 作用 |
| --- | --- |
| `hermes_state.py` | SQLite session DB、messages、FTS5、trigram FTS、session lineage。 |
| `hermes_constants.py` | `HERMES_HOME`、profile-aware path、config/env/skills path helper。 |
| `hermes_logging.py` | profile-aware 日志、secret redaction、安全权限。 |
| `agent/memory_manager.py` | Memory provider 编排、prefetch、sync、session lifecycle。 |
| `agent/memory_provider.py` | MemoryProvider ABC。 |
| `tools/memory_tool.py` | memory tool 实现。 |
| `tools/skill_usage.py` | skill usage sidecar、agent-created provenance、stale/archive/pin 状态。 |
| `tools/skill_provenance.py` | 用 ContextVar 区分 foreground 和 background_review skill writes。 |
| `agent/curator.py` | agent-created skills 的定期治理、LLM review、报告。 |
| `agent/curator_backup.py` | curator snapshot 和 rollback。 |

## 2.6 插件与 Provider

| 路径 | 作用 |
| --- | --- |
| `hermes_cli/plugins.py` | 通用 PluginManager、PluginContext、tool/hook/provider registration。 |
| `providers/base.py` | `ProviderProfile` dataclass。 |
| `providers/__init__.py` | provider registry、lazy discovery、user override。 |
| `plugins/model-providers/` | bundled model provider plugins。 |
| `plugins/memory/` | built-in memory provider plugins。 |
| `plugins/context_engine/` | context engine plugin loader。 |
| `plugins/image_gen/` | image generation provider plugins。 |
| `agent/image_gen_registry.py` / `agent/web_search_registry.py` / `agent/browser_registry.py` | specialized provider registries。 |

## 2.7 Skills

| 路径 | 作用 |
| --- | --- |
| `skills/` | bundled skills，默认可用。 |
| `optional-skills/` | 官方 optional skills，需要显式安装。 |
| `agent/skill_utils.py` | skills 目录扫描和过滤。 |
| `agent/skill_commands.py` | skill slash command 注入。 |
| `tools/skills_tool.py` | skill list/view/search 等工具。 |
| `tools/skills_hub.py` | hub skill 安装/同步相关工具。 |
| `website/docs/user-guide/features/skills.md` | skills 用户文档。 |
| `website/docs/developer-guide/creating-skills.md` | skill authoring 文档。 |

## 2.8 网站文档和测试

| 路径 | 作用 |
| --- | --- |
| `website/docs/` | Docusaurus 文档源码，本分析优先以当前源码为准，但会用它校验公开叙述。 |
| `tests/` | Pytest suite，适合反推边界条件和兼容承诺。 |
| `docs/` | 仓库内补充文档。 |

## 2.9 阅读建议

先读 `run_agent.py` 的 `AIAgent` 构造和 `run_conversation()`，再读 `model_tools.py` 与 `tools/registry.py`。理解工具面之后，转到 `hermes_state.py` 看 session persistence，再看 `agent/background_review.py`、`tools/skill_manager_tool.py`、`agent/curator.py` 理解自进化。最后再回到 `cli.py`、`gateway/run.py`、`tui_gateway/server.py` 看不同入口如何接入同一 runtime。
