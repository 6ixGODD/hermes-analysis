# 第 4 章：工具运行时与 Toolset

Hermes 的工具系统是“自注册工具 + toolset 显式暴露 + registry dispatch + plugin/MCP 动态扩展”。这套设计把工具实现、工具选择、工具可用性和实际执行分开。

## 4.1 文件链路

```text
tools/registry.py
  -> tools/*.py 自注册
  -> model_tools.py 发现工具并生成 schema
  -> toolsets.py 决定哪些工具暴露给模型
  -> run_agent.py / cli.py / gateway 调用
```

源码锚点：

- 内置工具发现：`tools/registry.py:57`
- `ToolRegistry`：`tools/registry.py:151`
- schema 生成：`tools/registry.py:337`
- dispatch：`tools/registry.py:390`
- `get_tool_definitions()`：`model_tools.py:263`
- `handle_function_call()`：`model_tools.py:731`
- 核心工具列表：`toolsets.py:31`
- toolset 表：`toolsets.py:78`

## 4.2 自注册机制

工具模块在 import 时调用：

```python
registry.register(
    name="...",
    toolset="...",
    schema={...},
    handler=...,
    check_fn=...,
)
```

`discover_builtin_tools()` 会扫描 `tools/*.py`，用 AST 判断是否有顶层 `registry.register()`，再 import 对应模块。这个 AST 预筛选很关键：它避免把纯 helper 文件当成工具模块 import，也避免 import 副作用过大。

自注册解决“新增工具需要维护 import 列表”的问题，但 Hermes 仍然要求在 `toolsets.py` 显式暴露工具。这能防止一个工具文件被加入后自动进入所有 agent 的 schema。

## 4.3 Toolset 是能力边界

`toolsets.py` 有两层含义：

1. `_HERMES_CORE_TOOLS`：默认核心工具名列表，见 `toolsets.py:31`。
2. `TOOLSETS`：把工具组织成 logical bundle，见 `toolsets.py:78`。

其中平台预设很重要：

- `hermes-acp`：`toolsets.py:331`
- `hermes-cli`：`toolsets.py:383`
- `hermes-gateway`：`toolsets.py:530`

这意味着同一个工具可以存在于 registry 中，但不同入口是否暴露给模型，由平台 toolset 决定。

## 4.4 Schema 生成

`model_tools.get_tool_definitions()` 的职责不是简单返回全部工具：

- 根据 `enabled_toolsets` 和 `disabled_toolsets` 解析工具名集合。
- 兼容旧 toolset 名称。
- 调用 registry 的 `get_definitions()`。
- 运行 `check_fn`，过滤当前不可用工具。
- 对部分 schema 做动态补丁，例如让 `execute_code` 只引用当前可用工具。
- 记录最后一次实际可用工具名集合，供运行时参考。

`check_fn` 是安全和用户体验边界：缺少 API key、缺少本地二进制、服务未启动时，工具不会出现在模型 schema 中。模型看不到不可用工具，就更少产生无效调用。

## 4.5 Dispatch 流程

普通工具执行路径：

```text
模型返回 tool_call
  -> run_agent.py 解析 tool call
  -> model_tools.handle_function_call()
  -> pre_tool_call plugin hook
  -> registry.dispatch()
  -> handler(args, task_id, ...)
  -> post_tool_call plugin hook
  -> 返回 JSON 字符串给模型
```

异常处理分两层：

- `registry.dispatch()` 捕获 handler 异常，返回 JSON error。
- `handle_function_call()` 再包一层兜底，保证模型收到字符串，而不是 Python exception。

这个设计符合 agent loop 的需求：工具失败应该成为模型可观察的 tool result，而不是直接炸掉整个进程。

## 4.6 Agent-level tools

`model_tools.py:485` 明确列出：

```python
{"todo", "memory", "session_search", "delegate_task"}
```

这些工具虽然有 schema，但不走普通 dispatch。原因：

- `todo` 修改当前 agent task 状态。
- `memory` 受持久记忆文件、memory manager、压缩边界影响。
- `session_search` 依赖当前 session DB 和上下文。
- `delegate_task` 需要构造子 agent，并继承/裁剪工具集和配置。

这类工具如果允许外部 plugin 或普通 registry handler 直接执行，会破坏 agent 状态一致性。

## 4.7 Async bridging

`model_tools.py` 中有 async handler 桥接逻辑。其价值是让工具系统仍暴露同步 dispatch 接口，同时支持异步客户端：

- CLI 没有 running loop 时，可复用持久事件循环。
- Gateway 已有 event loop 时，不能直接嵌套 `asyncio.run()`，需要线程桥接。
- 并发工具 worker 线程需要独立 loop。

这是典型的“同步核心 + 异步外设”折中，避免把整个 agent loop 改成 async。

## 4.8 终端工具与审批

终端能力是最强也最危险的工具。审批系统在 `tools/approval.py`：

- 危险模式列表：`DANGEROUS_PATTERNS`，`tools/approval.py:316`
- 编译后模式：`tools/approval.py:419`
- 检测函数：`detect_dangerous_command()`，`tools/approval.py:470`
- 永久 allowlist 读写：`tools/approval.py:665`、`tools/approval.py:683`
- 审批入口：`approval_callback` 相关逻辑在 `tools/approval.py:701`

终端工具把审批 callback 接入运行环境，见 `tools/terminal_tool.py:244`、`tools/terminal_tool.py:257`、`tools/terminal_tool.py:327`。

## 4.9 MCP 和插件工具

内置工具发现之后，Hermes 还会加载：

- MCP server 注册的动态工具。
- 通用插件通过 `PluginContext.register_tool()` 注册的工具，见 `hermes_cli/plugins.py:317`。

这意味着工具集合不是静态的。写分析或测试时不要假设“仓库里有多少工具”就是运行时工具数量：MCP、用户插件、profile 配置都会改变 schema。

## 4.10 工程评价

优点：

- 自注册降低新增工具成本。
- toolset 显式暴露控制 blast radius。
- `check_fn` 在 schema 层过滤不可用能力，减少模型无效调用。
- dispatch 始终返回字符串/JSON，适合 LLM tool loop。
- agent-level tools 的截获边界清楚。

需要注意：

- 工具 schema 描述也是 prompt，错误描述会直接影响模型行为。
- `check_fn` 不应有昂贵副作用，因为每次 schema 生成可能触发。
- 新增危险能力时必须接入审批、日志脱敏和权限边界。
- 插件工具命名冲突会后注册覆盖，需要审计插件来源。
