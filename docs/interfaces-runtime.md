# 第 5 章：CLI、Gateway 与 TUI

Hermes 的交互层不是三个独立产品，而是三种壳：经典 CLI、消息 Gateway、Ink TUI。它们共享 command registry、配置系统、session DB、tool runtime 和 `AIAgent`。

## 5.1 CLI

源码锚点：

- `load_cli_config()`：`cli.py:271`
- `HermesCLI`：`cli.py:2503`
- `process_command()`：`cli.py:7683`
- prompt submit key binding：`cli.py:2168`
- 皮肤初始化：`cli.py:640`、`hermes_cli/skin_engine.py:785`

CLI 负责：

- 加载 CLI 配置。
- 初始化 skin。
- prompt_toolkit 输入与补全。
- Rich 输出、spinner、tool progress。
- slash command 解析。
- 构造 `AIAgent` 并注入 callbacks。

CLI 的特点是交互最完整：clarify、sudo、审批、流式输出和本地 terminal callback 都可直接阻塞等待用户输入。

## 5.2 Slash command registry

`hermes_cli/commands.py` 是命令系统中心：

- `CommandDef`：`hermes_cli/commands.py:46`
- `COMMAND_REGISTRY`：`hermes_cli/commands.py:64`
- `resolve_command()`：`hermes_cli/commands.py:237`
- Gateway help：`hermes_cli/commands.py:422`
- Telegram bot commands：`hermes_cli/commands.py:473`
- Slack subcommand map：`hermes_cli/commands.py:1053`

这套注册中心避免命令散落：

- CLI dispatch 从这里解析 alias。
- Gateway help 从这里生成。
- Telegram menu 从这里生成。
- Slack `/hermes` subcommands 从这里生成。
- TUI parity 测试也可对照它。

新增 slash command 的正确路径是先改 `COMMAND_REGISTRY`，再补 CLI/Gateway/TUI 处理，而不是只在某个入口硬编码。

## 5.3 Gateway

Gateway 是长驻服务。它接收平台事件，做授权和 session 路由，然后把消息交给 `AIAgent`。

关键源码锚点：

- 平台 adapters：`gateway/platforms/`
- Gateway 用户授权：`gateway/run.py:5576`
- allowlist 处理：`gateway/run.py:5684` 起。
- 无 allowlist 时的默认策略：`gateway/run.py:5693`
- group/user/global allowlist 合并：`gateway/run.py:5737`
- session/model override 中的 api_key/base_url 处理：`gateway/run.py:1826` 起。

Gateway 的难点不是调用模型，而是：

- 多平台事件标准化。
- 用户授权和 pairing。
- 会话隔离。
- slash command 与普通消息的差异。
- 长任务期间的 progress delivery。
- 避免审批/clarify 在子 agent 或后台任务中死锁。

## 5.4 TUI

TUI 架构：

```text
ui-tui/ Ink 前端
  <newline JSON-RPC over stdio>
tui_gateway/server.py Python 后端
  -> AIAgent
```

源码锚点：

- `prompt.submit` RPC：`tui_gateway/server.py:3001`
- `_run_prompt_submit()`：`tui_gateway/server.py:3134`
- `command.dispatch` RPC：`tui_gateway/server.py:4580`
- `slash.exec` RPC：`tui_gateway/server.py:5512`
- 前端提交：`ui-tui/src/app/useSubmission.ts:110`
- 前端 slash fallback：`ui-tui/src/app/createSlashHandler.ts:77`、`ui-tui/src/app/createSlashHandler.ts:90`

TUI 前端不重新实现 agent，只处理：

- transcript 渲染。
- composer。
- slash command 本地处理和 fallback。
- prompt/approval/clarify UI。
- tool activity 和 status event。

Python 后端拥有：

- session state。
- `AIAgent`。
- slash worker。
- command dispatch。
- 历史持久化。

这也解释了 dashboard `/chat` 为什么嵌入真实 TUI，而不是 React 重写聊天体验：主 transcript/composer/terminal 行为应来自 Ink TUI。

## 5.5 三个入口的共同点

```text
输入层差异
  CLI prompt / platform event / Ink RPC
        |
命令层共享
  hermes_cli/commands.py
        |
配置层共享
  cli.py load_cli_config()
  hermes_cli/config.py load_config()
  gateway direct YAML + bridges
        |
执行层共享
  AIAgent + model_tools + SessionDB
```

共同核心带来的收益：

- 工具行为一致。
- Provider fallback 一致。
- Session persistence 一致。
- Skills、memory、context files 一致。
- slash command help/menu/autocomplete 更容易保持一致。

## 5.6 配置加载差异

AGENTS.md 中特别指出三条配置路径：

- `load_cli_config()`：CLI 模式，位于 `cli.py`。
- `load_config()`：大多数 CLI 子命令，位于 `hermes_cli/config.py`。
- Gateway direct YAML load：`gateway/run.py` + `gateway/config.py`。

这意味着新增配置键时，不能只在一个 loader 中测试。尤其是 Gateway 如果直接读 YAML，没有走 DEFAULT_CONFIG deep-merge，缺省值和迁移逻辑可能不同。

## 5.7 工程评价

亮点：

- 命令注册中心统一了 CLI/Gateway/TUI/Telegram/Slack 的命令元数据。
- TUI 采用 JSON-RPC 后端，避免 TypeScript 重写 Python agent runtime。
- Gateway 把平台差异压到 adapter 层，核心仍是 `AIAgent`。
- Dashboard 复用 TUI，减少“第二聊天界面”造成的行为漂移。

维护风险：

- `cli.py` 和 `gateway/run.py` 都是大文件，功能集中，改动前要定位共享 helper 是否已经存在。
- 配置 loader 不统一，新增配置要跨入口验证。
- slash command fallback 路径复杂，TUI 的 `slash.exec` 与 `command.dispatch` 要保持 parity。
- Gateway approval/clarify 不能假设同步用户输入，否则会造成后台任务阻塞。
