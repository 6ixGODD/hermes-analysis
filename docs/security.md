# 第 7 章：安全分析

Hermes Agent 的安全面很大：它能执行 shell、读写文件、访问浏览器、调用外部 API、长期保存记忆、通过 Gateway 暴露给消息平台。安全设计不能只看一个模块，要看执行权限、凭证、日志、授权和插件边界。

## 7.1 命令执行审批

最关键的保护在 `tools/approval.py`。

源码锚点：

- 危险模式：`tools/approval.py:316`
- 编译模式：`tools/approval.py:419`
- 检测函数：`tools/approval.py:470`
- 永久 allowlist 加载：`tools/approval.py:665`
- 永久 allowlist 保存：`tools/approval.py:683`
- 审批 callback：`tools/approval.py:701`
- 终端工具 callback 接入：`tools/terminal_tool.py:244`、`tools/terminal_tool.py:257`

它识别的危险操作包括递归删除、宽权限 chmod、格式化/覆盖磁盘、服务控制、远程脚本执行、破坏性 SQL、kill/process 操作等。检测后可走 session approval、永久 allowlist 或平台 callback。

安全评价：

- 优点：危险命令在 terminal 工具边界统一检测，CLI/Gateway 都可复用。
- 优点：永久 allowlist 写入配置，而不是硬编码在 prompt。
- 风险：regex 模式不可能覆盖所有危险命令，尤其是 PowerShell、解释器脚本、间接执行。
- 风险：永久 allowlist 是强授权，过宽模式会削弱后续防护。

## 7.2 Gateway 授权

Gateway 对外暴露消息入口，因此授权是第二道核心边界。

源码锚点：

- 授权入口：`gateway/run.py:5576`
- pairing store 检查：`gateway/run.py:5679`
- platform/global allowlist：`gateway/run.py:5684`
- 无 allowlist 分支：`gateway/run.py:5693`
- group chat allowlist：`gateway/run.py:5700`
- allowed ids 合并：`gateway/run.py:5737`

Gateway 支持：

- 平台级 allowlist，例如 `TELEGRAM_ALLOWED_USERS`。
- group/forum scoped allowlist。
- 全局 `GATEWAY_ALLOWED_USERS`。
- pairing 授权。
- 某些平台的 allow-all 显式配置。

安全评价：

- 默认不应开放给未知用户。源码中没有 allowlist 时会进入专门分支并结合 allow-all 配置。
- group chat 的用户 ID 和 chat ID 容易混淆，源码中已有兼容逻辑，维护时要小心。
- Webhook/API Server 等入口还需要签名或 token 级防护，不能只依赖用户 ID。

## 7.3 密钥和配置

配置分工：

- `config.yaml`：非 secret 设置。
- `.env`：API keys、tokens、passwords。

源码锚点：

- `hermes_cli/config.py` 文件头说明 `.env` 存 secret。
- `ensure_hermes_home()` 权限处理：`hermes_cli/config.py:346`、`hermes_cli/config.py:403`
- `.env` sanitize：`hermes_cli/config.py:4524`、`hermes_cli/config.py:4584`
- `save_env_value_secure()`：`hermes_cli/config.py:4819`
- secret 显示 mask：`hermes_cli/config.py:4869`
- optional env var 注入 provider secret：`hermes_cli/config.py:5315`

安全评价：

- 优点：secret 和普通配置分离，便于避免把 API key 写入 YAML。
- 优点：写 `.env` 使用临时文件和权限保留/设置。
- 风险：部分 custom provider 配置中仍存在 `api_key` 字段，必须确保保存路径、展示、日志都脱敏。
- 风险：Gateway 会把某些 runtime api_key bridge 到环境变量，子进程环境必须 sanitize。

## 7.4 日志脱敏

日志系统在 `hermes_logging.py`：

- 文件头声明目标之一是 secrets 不写入磁盘。
- `setup_logging()` 在 `hermes_logging.py:156`。
- managed 环境日志权限 chmod 逻辑在 `hermes_logging.py:304` 起。

终端输出也有密钥脱敏：

- `tools/terminal_tool.py:2116` 附近对命令输出中的 secret 做 redaction。
- `hermes_cli/config.py:4332` 起有 `security.redact_secrets` 相关说明。

安全评价：

- 优点：日志层和工具输出层都考虑 redaction。
- 风险：脱敏通常是 best effort。新 provider、新 secret 命名、新插件输出都可能绕过默认规则。
- 风险：工具结果会进入 session DB，如果结果中包含 secret，后续 session_search 也可能检索到。

## 7.5 HERMES_HOME 与 profile 隔离

`hermes_constants.py` 提供 profile-aware path：

- `get_hermes_home()`：`hermes_constants.py:14`
- non-default active profile 但 `HERMES_HOME` 未设置时告警：`hermes_constants.py:34`
- `display_hermes_home()`：`hermes_constants.py:145`
- subprocess HOME 隔离：`hermes_constants.py:165`
- config/env/skills path helper：`hermes_constants.py:277` 起。

安全评价：

- 优点：profile-aware path 降低跨 profile 数据污染。
- 优点：subprocess HOME 可隔离 git/ssh/cloud 凭证。
- 风险：任何新代码如果直接写 `Path.home() / ".hermes"`，都会绕过 profile 隔离。
- 风险：schema 描述中硬编码 `~/.hermes` 会误导模型，应使用 `display_hermes_home()`。

## 7.6 插件边界

插件是受信任代码，不是 sandbox。

风险点：

- `PluginContext.register_tool()` 可以暴露任意 Python handler。
- `pre_tool_call` 可以阻断或改变工具调用策略。
- `post_tool_call` 可以读取工具结果。
- provider plugin 可以覆盖同名 bundled provider。
- 用户 plugin 来源包括 `$HERMES_HOME/plugins/` 和 pip entry points。

安全建议：

- 只安装可信插件。
- 对企业/共享部署，应固定 plugin 来源和 provider override 策略。
- 对有审计要求的部署，应记录 loaded plugins、hooks 和 provider profiles。

## 7.7 供应链与依赖

AGENTS.md 中的依赖策略要求：

- PyPI 依赖有上界。
- Git URL 固定 commit SHA。
- GitHub Actions 固定 SHA。
- CI-only pip 精确 pin。

这不是形式主义。Hermes 能执行代码、持久化凭证、访问用户环境，依赖污染的影响会比普通库更大。

## 7.8 高风险场景清单

- Gateway 暴露到公网但 allowlist/webhook secret 配置不足。
- 允许模型执行 terminal 且永久 allowlist 过宽。
- 插件从未知来源安装。
- 自定义 provider base_url 与 API key 绑定错误，造成 key 泄露到第三方 endpoint。
- 工具输出含 secret，被保存进 session DB。
- 子进程继承过多环境变量。
- profile 切换时没有传递 `HERMES_HOME`，导致写入默认 profile。
- Dashboard/API server 与 TUI/Gateway 共享 token 时缺少 HTTPS 或反向代理限制。

## 7.9 审计建议

1. 检查 `config.yaml` 中 `command_allowlist`、Gateway allow-all、webhook secret、API server token。
2. 检查 `$HERMES_HOME/plugins/` 和 pip entry points。
3. 检查 `plugins/model-providers/` 是否存在用户覆盖。
4. 检查 `.env` 权限和是否混入非 secret 配置。
5. 随机抽查 `state.db` 是否保存过 API key 或 token。
6. 新增工具必须回答：是否可执行命令、是否读写文件、是否发送网络请求、是否需要审批、是否会记录敏感输出。
