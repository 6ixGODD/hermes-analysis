# 第 1 章：整体架构

Hermes Agent 的核心形态是“多入口、多 provider、多工具、多平台，但一个同步 agent loop”。CLI、Gateway、TUI、ACP、cron、batch runner 都不是各自实现一套 agent，而是围绕 `run_agent.py` 中的 `AIAgent` 组装输入、配置、回调和持久化。

## 1.1 顶层分层

```text
用户入口
  cli.py / gateway/run.py / ui-tui + tui_gateway / acp_adapter / cron / batch_runner
        |
        v
核心 agent
  run_agent.py::AIAgent
        |
        +-- prompt: agent/prompt_builder.py, context files, skills, memory
        +-- provider: hermes_cli/runtime_provider.py, providers/, plugins/model-providers/
        +-- tools: model_tools.py, tools/registry.py, toolsets.py
        +-- state: hermes_state.py
        +-- memory/context: agent/memory_manager.py, agent/context_compressor.py, plugins/memory/, plugins/context_engine/
        |
        v
外部能力
  shell / file / browser / MCP / web / image / messaging platform / model API
```

如果把它画成“控制面 + 执行面 + 记忆面”，Hermes 的核心更清楚：

```text
控制面
  config.yaml / .env / profiles / toolsets / COMMAND_REGISTRY / plugins

执行面
  AIAgent loop
    -> provider transport
    -> tool dispatch
    -> callbacks
    -> approval

记忆面
  SessionDB 完整历史
  MEMORY.md / USER.md 长期事实
  skills/ 程序化经验
  curator usage sidecar
```

这三层不是文档抽象，而是直接对应源码中的边界：`hermes_cli/config.py` 负责配置面，`run_agent.py` 与 `model_tools.py` 负责执行面，`hermes_state.py`、`agent/memory_manager.py`、`tools/skill_usage.py` 负责记忆面。

源码锚点：

- `AIAgent` 类定义在 `run_agent.py:326`，构造函数从 `run_agent.py:349` 开始。
- 简化入口 `chat()` 和完整入口 `run_conversation()` 分别在 `run_agent.py:3861`、`run_agent.py:3848`。
- 工具 schema 入口是 `model_tools.get_tool_definitions()`，见 `model_tools.py:263`。
- 工具 dispatch 入口是 `model_tools.handle_function_call()`，见 `model_tools.py:731`。
- 工具注册表是 `tools/registry.py::ToolRegistry`，见 `tools/registry.py:151`。
- 会话库是 `hermes_state.py::SessionDB`，见 `hermes_state.py:309`。
- CLI 命令注册中心是 `hermes_cli/commands.py::COMMAND_REGISTRY`，见 `hermes_cli/commands.py:64`。
- 通用插件管理器是 `hermes_cli/plugins.py::PluginManager`，见 `hermes_cli/plugins.py:770`。

## 1.2 入口层

### 1.2.1 CLI

`cli.py` 是经典交互 CLI。它负责加载 CLI 配置、显示皮肤、prompt_toolkit 输入、Rich 输出、slash command dispatch，然后把普通用户输入交给 `AIAgent`。

关键点：

- `load_cli_config()` 在 `cli.py:271`，它是 CLI 专用配置加载器。
- `HermesCLI` 在 `cli.py:2503`。
- `process_command()` 在 `cli.py:7683`，通过 `hermes_cli/commands.py` 的注册中心解析 canonical command。
- 皮肤系统在 `hermes_cli/skin_engine.py:785` 初始化，CLI 启动处也调用它。

### 1.2.2 Gateway

`gateway/run.py` 是长驻消息网关，把 Telegram、Discord、Slack、WhatsApp、Matrix、Signal、Email、Webhook 等平台事件统一转成 Hermes session。

关键点：

- Gateway 会在消息处理时做用户授权、session key 解析、模型 runtime 解析，再构造 `AIAgent`。
- Gateway 授权逻辑集中在 `gateway/run.py:5576` 附近，处理 pairing、平台 allowlist、group allowlist、全局 allowlist。
- Gateway 对密钥和环境变量有额外桥接，例如辅助模型配置映射在 `gateway/run.py:489` 附近。

### 1.2.3 TUI

TUI 是 `ui-tui/` 的 Ink/React 终端 UI 加 `tui_gateway/` 的 Python JSON-RPC 后端。前端只渲染界面和发 RPC，真正 agent turn 仍由 Python 侧执行。

关键点：

- `prompt.submit` 方法在 `tui_gateway/server.py:3001`。
- `_run_prompt_submit()` 在 `tui_gateway/server.py:3134`，负责把 TUI 输入转成 agent turn。
- TUI slash 命令先走本地 handler，再走 `slash.exec` 或 `command.dispatch`，相关 RPC 在 `tui_gateway/server.py:5512` 和 `tui_gateway/server.py:4580`。
- 前端提交入口在 `ui-tui/src/app/useSubmission.ts:110`。

### 1.2.4 ACP、Cron、Batch

这些入口没有重写 agent 能力，而是复用相同运行时：

- `acp_adapter/` 把 Hermes 暴露成编辑器可用的 ACP server。
- `cron/` 用 agent 执行计划任务，而不是只跑 shell。
- `batch_runner.py` 面向批处理、轨迹生成和评测。

## 1.3 核心层

### 1.3.1 AIAgent 是汇聚点

`AIAgent` 的职责很重：prompt 构造、provider/client、工具 schema、工具执行、fallback、压缩、记忆、session persistence、回调、interrupt 处理都集中在一个对象中。这使它成为多入口共享的唯一核心，但也让 `run_agent.py` 成为高复杂度文件。

设计含义：

- 优点：CLI/Gateway/TUI/ACP 行为一致，工具和 provider 能力不需要在每个入口重做。
- 代价：`run_agent.py` 变大，局部变更容易碰到多个机制，需要靠模块化 helper 和测试维持边界。

### 1.3.2 工具运行时是第二个核心轴

工具链由三层组成：

- `tools/*.py`：具体工具实现，模块导入时调用 `registry.register()`。
- `tools/registry.py`：保存 `ToolEntry`、执行可用性检查、dispatch handler。
- `model_tools.py`：发现内置工具、发现 MCP/插件工具、根据 toolsets 生成模型 schema、执行 dispatch 前后的 hook。

这条链路使“新增工具”与“暴露工具给模型”分离：工具文件自注册，但只有被 `toolsets.py` 引用或动态 toolset 启用时，才会进入模型 schema。

### 1.3.3 状态库是持久化核心

`hermes_state.py` 用 SQLite 保存 session、messages、FTS5 索引、状态元数据。它不是普通聊天记录存储，还承担：

- session lineage：压缩或分叉后的父子关系。
- FTS5 检索：跨 session recall。
- CJK/substring 搜索：`messages_fts_trigram`。
- 并发写入：WAL、`BEGIN IMMEDIATE`、jitter retry。

## 1.4 扩展层

Hermes 有多套扩展机制，边界不同：

- 通用插件：`hermes_cli/plugins.py`，注册 tool、hook、CLI command。
- 模型 provider 插件：`providers/` + `plugins/model-providers/`，声明 provider profile。
- Memory provider：`agent/memory_provider.py` + `plugins/memory/`。
- Context engine：`agent/context_engine.py` + `plugins/context_engine/`。
- Image/video/web/browser provider registry：`agent/*_registry.py`。
- Skills：`skills/` 和 `optional-skills/` 是 prompt/流程知识，不是 Python 插件。

这种设计把“能力扩展”分成 runtime plugin 和 prompt skill 两类：前者改执行能力，后者改 agent 知识与行为策略。

## 1.5 自进化层

Hermes 所谓自进化不是模型神秘地改写自身核心代码，而是一个比较工程化的闭环：

```text
一次会话产生新经验
  -> background_review fork 复盘本轮对话
  -> memory tool 保存长期事实
  -> skill_manage 创建/补丁化 procedural knowledge
  -> skill_usage 记录 skill 使用/查看/补丁次数
  -> curator 定期清理、合并、归档 agent-created skills
  -> backup/rollback 保留恢复路径
```

源码锚点：

- 背景复盘入口：`run_agent.py:1103`
- 复盘 agent 构造与工具白名单：`agent/background_review.py:309`
- skill 写入工具：`tools/skill_manager_tool.py:713`
- skill provenance：`tools/skill_provenance.py:48`
- usage sidecar：`tools/skill_usage.py:320`
- curator 编排：`agent/curator.py:1369`

这个机制更像“经验沉淀系统”：把一次成功工作流程压缩成可重用技能，再用 curator 控制技能库熵增。详细拆解见 [第 9 章：自进化机制](self-evolution.md)。

## 1.6 总体数据流

普通 CLI turn：

```text
用户输入
  -> HermesCLI
  -> AIAgent.run_conversation()
  -> prompt builder 组装 system/context
  -> get_tool_definitions() 生成工具 schema
  -> provider client 调用模型
  -> 模型返回文本或 tool_calls
  -> tool_calls 经 agent loop 或 model_tools dispatch
  -> 追加 tool result，再次调用模型
  -> final response
  -> SessionDB 保存 messages/session metadata
```

Gateway turn：

```text
平台事件
  -> platform adapter
  -> GatewayRunner 授权和 session 路由
  -> 载入历史
  -> 构造 AIAgent + Gateway callbacks
  -> run_conversation()
  -> 平台 adapter 发送响应
```

TUI turn：

```text
Ink 前端
  -> JSON-RPC prompt.submit
  -> tui_gateway/server.py
  -> _run_prompt_submit()
  -> AIAgent
  -> message/tool/status events 回推前端
```

## 1.7 和官网文档的关系

官网架构页把 Hermes 描述为入口层、`AIAgent`、prompt/provider/tool/session/gateway/plugin/cron/ACP 等子系统的组合。当前源码与这个叙述一致，但本仓库的具体数字会随版本变化：不要把工具数量、provider 数量、测试数量写死，除非直接从当前 checkout 统计。
