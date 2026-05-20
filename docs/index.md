# Hermes Agent 源码深度分析

本文档面向已经具备工程背景、希望理解 Hermes Agent 内部结构的读者，包括准备参与开发、评估架构、做安全审计，或需要在工具、插件、Gateway、TUI、provider、自进化等边界上继续扩展系统的人。

它不是用户手册，也不是 API 索引。这里关心的是源码如何组织关键职责：`AIAgent` 如何执行一次 turn，工具如何注册和暴露，CLI/Gateway/TUI 如何共享同一个 runtime，session/memory/skills 如何形成长期状态，自进化机制如何把会话经验沉淀为可维护资产。

阅读时可以把 Hermes 先理解为一个本地优先的 agent runtime：外部入口、消息平台、模型 provider、工具、插件、skills 和 memory 最终都会回到 `AIAgent`、tool runtime、SessionDB 和 profile-aware state 这组核心抽象。后续章节会围绕这些抽象展开，而不是按目录逐文件复述。

## 阅读路径

建议按以下顺序阅读：

1. [第 1 章：整体架构](architecture.md)：Hermes 的入口层、agent runtime、工具平面、状态平面、扩展平面如何组合。
2. [第 2 章：源码地图](source-map.md)：按目录说明核心职责和适合继续深读的入口文件。
3. [第 3 章：Agent 运行机制](agent-runtime.md)：`AIAgent` 的 turn 生命周期、工具调用、fallback、预算、压缩与记忆同步。
4. [第 4 章：工具运行时与 Toolset](tools-runtime.md)：工具自注册、toolset 解析、schema 过滤、dispatch、agent-level tools。
5. [第 5 章：CLI、Gateway 与 TUI](interfaces-runtime.md)：交互入口、slash command registry、Gateway 授权、TUI JSON-RPC。
6. [第 6 章：插件、Provider 与扩展面](plugins-providers-extension.md)：通用插件、ProviderProfile、memory/context/image provider。
7. [第 7 章：安全分析](security.md)：命令审批、Gateway allowlist、密钥、日志脱敏、profile 隔离、插件供应链。
8. [第 8 章：状态、记忆与上下文](state-memory-context.md)：SQLite/FTS5、session lineage、memory provider、context engine、压缩。
9. [第 9 章：自进化机制](self-evolution.md)：background review、`skill_manage`、usage telemetry、curator、归档与回滚。
10. [第 10 章：架构亮点与风险点](architecture-highlights.md)：值得学习的设计，以及继续审计时应优先看的薄弱面。
11. [第 11 章：Final Summary](final-summary.md)：对本轮源码绑定分析的最终归纳。

## 信息来源

主要来源是本仓库源码，尤其是：

- `run_agent.py`
- `model_tools.py`
- `tools/registry.py`
- `toolsets.py`
- `hermes_state.py`
- `hermes_constants.py`
- `hermes_logging.py`
- `cli.py`
- `hermes_cli/commands.py`
- `hermes_cli/plugins.py`
- `providers/`
- `plugins/`
- `gateway/`
- `ui-tui/`
- `tui_gateway/`
- `agent/curator.py`
- `agent/background_review.py`
- `tools/skill_manager_tool.py`
- `tools/skill_usage.py`
- `tools/skill_provenance.py`

辅助校验来源：

- 官方文档首页：<https://hermes-agent.nousresearch.com/docs/>
- 官方架构文档：<https://hermes-agent.nousresearch.com/docs/developer-guide/architecture>
- 官方 Agent Loop 文档：<https://hermes-agent.nousresearch.com/docs/developer-guide/agent-loop/>
- 官方 Tools Runtime 文档：<https://hermes-agent.nousresearch.com/docs/developer-guide/tools-runtime>
- 官方 Session Storage 文档：<https://hermes-agent.nousresearch.com/docs/developer-guide/session-storage>
- 官方 Provider Runtime 文档：<https://hermes-agent.nousresearch.com/docs/developer-guide/provider-runtime>

本仓库也包含这些官网文档的 Docusaurus 源文件，位于 `website/docs/`。若官网内容和当前 checkout 源码不一致，本文档以当前源码为准。

## 核心结论

Hermes 的核心不是单一聊天界面，而是一个以 `AIAgent` 为执行内核的本地 agent runtime。CLI、Gateway、TUI、ACP、cron、batch runner 都不是各跑一套 agent，而是给同一个 runtime 提供不同入口、回调、会话上下文和权限边界。

最重要的源码边界包括：

- `AIAgent` 是执行主路径：入口在 `run_agent.py`。
- 工具系统是能力平面：入口在 `model_tools.py`、`tools/registry.py`、`toolsets.py`。
- SessionDB 是完整历史和检索平面：入口在 `hermes_state.py`。
- CLI/Gateway/TUI 是不同交互壳：入口分别在 `cli.py`、`gateway/run.py`、`ui-tui/` + `tui_gateway/`。
- Provider 插件把模型供应商差异从 agent loop 移开：入口在 `providers/` 和 `plugins/model-providers/`。
- 自进化不是训练模型，而是 background review + skills + curator 形成的经验治理闭环。

更有效的阅读方式，是先看一次用户输入如何进入 `AIAgent`，再看工具 schema 如何生成、session 如何保存、memory/skills 如何被写入，最后回到具体入口或插件实现。
