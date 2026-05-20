# 第 8 章：状态、记忆与上下文

Hermes 把“当前上下文”“完整历史”“长期记忆”“外部 memory provider”分成不同层。这个区分是理解它为何能长时间运行的关键。

## 8.1 SessionDB：完整历史与检索

`hermes_state.py` 是 SQLite 会话库：

- Schema 定义：`hermes_state.py:186` 起。
- `sessions` 表：`hermes_state.py:190`
- `messages` 表：`hermes_state.py:224`
- FTS5 表：`hermes_state.py:254`
- CJK/substring trigram FTS5 表：`hermes_state.py:283`
- `SessionDB` 类：`hermes_state.py:309`

它保存的不只是聊天文本，还包括：

- source/user/model/model_config/system_prompt
- parent_session_id
- token 与 cost 统计字段
- tool_calls/tool_name/tool_call_id
- reasoning/reasoning_details/codex items
- session title
- api_call_count

这让 session DB 同时服务恢复、搜索、计费统计、压缩 lineage 和跨平台隔离。

## 8.2 并发写入

多个 Hermes 进程可能共享同一个 `state.db`，尤其是 Gateway、CLI、worktree agent 同时运行。`SessionDB` 的并发策略包括：

- 初始化 WAL，失败时 fallback 到 DELETE journal。
- 写事务使用 `BEGIN IMMEDIATE`，见 `hermes_state.py:375`。
- 应用层 jitter retry，避免 SQLite 内部固定 backoff 造成竞争同步。
- 周期性 PASSIVE WAL checkpoint。

这比“默认 SQLite timeout 等 30 秒”更适合长驻 agent，因为用户界面不能被数据库写锁长期阻塞。

## 8.3 Session lineage

`sessions.parent_session_id` 在 schema 中定义，见 `hermes_state.py:197` 和外键 `hermes_state.py:221`。它用于：

- 压缩后的 child session。
- branch/fork session。
- delegate subagent session。

关键方法：

- `create_session()`：`hermes_state.py:713`
- `get_messages_as_conversation()`：`hermes_state.py:1686`
- lineage 相关恢复逻辑：`hermes_state.py:1624` 起。
- compression tip：`hermes_state.py:1126`

这个设计避免压缩后把原 session 覆盖掉。父 session 可以以 `end_reason='compression'` 结束，子 session 继续写新消息，读取时再按 lineage 解析。

## 8.4 FTS5 搜索

搜索入口：

- `search_messages()`：`hermes_state.py:1880`
- `search_sessions()`：`hermes_state.py:2151`
- FTS query sanitization：`hermes_state.py:1798`

重要细节：

- 默认 FTS5 用于一般文本检索。
- trigram FTS5 用于 CJK 和 substring 检索。
- schema version 11 重新索引，使 `tool_name` 和 `tool_calls` 也能覆盖到搜索。

这对 `session_search` 很重要：Hermes 不只从自然语言 assistant/user 文本检索，也能从工具调用和工具结果里找历史证据。

## 8.5 Memory：长期事实，不等于历史

`agent/prompt_builder.py` 对 memory 的定位很明确：

- persistent memory 用于 durable facts。
- 临时任务状态不应写 memory。
- 不确定或会在短期过期的信息不应写 memory。
- 跨 session 任务细节优先用 `session_search`。

源码锚点：

- memory 写入指导：`agent/prompt_builder.py:151` 起。
- session search 优先提示：`agent/prompt_builder.py:175`。
- memory 与系统状态区别：`agent/prompt_builder.py:289` 起。

这说明 Hermes 不把 memory 当“无限聊天摘要”。长期记忆是用户画像、偏好、长期项目事实；完整历史留在 session DB；当前上下文靠 prompt 和压缩维持。

## 8.6 Memory provider

Memory provider ABC 在 `agent/memory_provider.py:42`。Memory manager 在 `agent/memory_manager.py` 管理多个 provider：

- provider 列表：`agent/memory_manager.py:198`
- `add_provider()`：`agent/memory_manager.py:204`
- session switch 相关：`agent/memory_manager.py:419`

插件发现位于 `plugins/memory/__init__.py`：

- `load_memory_provider()`：`plugins/memory/__init__.py:160`
- provider 目录加载：`plugins/memory/__init__.py:185`
- fallback 查找 `MemoryProvider` subclass：`plugins/memory/__init__.py:274`

内置 provider 包括 honcho、mem0、supermemory、byterover、hindsight、holographic、openviking、retaindb 等。它们通过统一 ABC 接入 agent，不应在核心文件硬编码 provider 专用逻辑。

## 8.7 Context engine 与压缩

Context engine ABC 在 `agent/context_engine.py:32`。默认实现是 `agent/context_compressor.py::ContextCompressor`，见 `agent/context_compressor.py:454`。

压缩要解决的是当前 context window，不是永久历史：

- 压缩前要保护 memory 权威性。
- 最近消息保护。
- tool call/result 成对保留。
- 对大型工具结果做摘要。
- 压缩后可生成 child session 继续写。

Context engine 插件加载在 `plugins/context_engine/__init__.py`：

- `load_context_engine()`：`plugins/context_engine/__init__.py:82`
- 目录加载：`plugins/context_engine/__init__.py:105`
- subclass fallback：`plugins/context_engine/__init__.py:192`

## 8.8 Prompt builder 的上下文组合

`agent/prompt_builder.py` 把多种上下文合并进 system prompt：

- personality/SOUL
- memory
- USER profile
- skills
- context files，如 `AGENTS.md`、`.hermes.md`、`CLAUDE.md`
- tool-use guidance
- model-specific guidance

因此 Hermes 的“上下文”不是单一字符串，而是按优先级和来源组合的 prompt 层。压缩只处理 conversation history，不应破坏更高优先级的持久层。

## 8.9 架构评价

亮点：

- session DB 是事实完整记录，memory 是长期抽象，context 是当前工作集，三者分工清楚。
- FTS5 + trigram 让中文和 substring 检索成为一等能力。
- lineage 让压缩不丢历史。
- Memory provider 和 context engine 都可替换，核心只依赖 ABC。

风险和维护点：

- Memory 写入策略依赖 prompt 纪律和 tool 实现，过度写入会污染长期记忆。
- FTS5 query sanitizer 很重要，修改搜索语法时要防止 MATCH 查询异常。
- 多进程共享 SQLite 仍可能遇到极端锁竞争，需要持续观察 Gateway 场景。
- 外部 memory provider 失败必须不影响主响应，源码中也采用 try/except 包裹同步路径。
