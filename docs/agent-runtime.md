# 第 3 章：Agent 运行机制

`run_agent.py` 是 Hermes Agent 的执行心脏。它不是简单封装一次 LLM 调用，而是管理一个可多轮工具调用、可压缩、可 fallback、可中断、可持久化的同步执行循环。

## 3.1 构造与入口

源码锚点：

- `AIAgent` 类：`run_agent.py:326`
- 构造函数：`run_agent.py:349`
- 完整入口：`run_conversation()`，`run_agent.py:3848`
- 简化入口：`chat()`，`run_agent.py:3861`

`chat()` 是面向简单调用的便利层，核心行为在 `run_conversation()`。构造函数接收大量参数，包括 provider/base_url/api_key/api_mode/model、工具集、quiet mode、session id、memory 开关、callbacks、fallback、iteration budget、credential pool 等。这说明 Hermes 把“运行时上下文”显式注入 agent，而不是从全局单例硬取。

## 3.2 一次 turn 的主要阶段

抽象流程：

```text
run_conversation(user_message)
  1. 准备 task_id、session、history、todo/memory 状态
  2. 构造 system prompt 和工具 schema
  3. 根据 provider/api_mode 转换消息格式
  4. 调用模型
  5. 如果返回 tool_calls，执行工具并追加 tool result
  6. 回到第 3 步继续
  7. 如果返回最终文本，持久化、同步 memory、返回
```

Hermes 内部消息基本采用 OpenAI 风格：

```python
{"role": "system", "content": "..."}
{"role": "user", "content": "..."}
{"role": "assistant", "content": "...", "tool_calls": [...]}
{"role": "tool", "tool_call_id": "...", "content": "..."}
```

不同 provider 的格式差异在边界处转换：Chat Completions、Codex Responses、Anthropic Messages 最终都要和这套内部结构互通。

## 3.3 Agent-level tools 截获

不是所有工具都直接进入 registry dispatch。`model_tools.py:485` 定义：

```python
_AGENT_LOOP_TOOLS = {"todo", "memory", "session_search", "delegate_task"}
```

`handle_function_call()` 在 `model_tools.py:761` 对这些工具返回保护性错误，避免它们绕过 agent 状态执行。真正执行发生在 `run_agent.py` 的 agent loop 中，因为它们需要 agent 私有状态：

- `todo` 需要当前 agent 的 todo store，并能从历史恢复，见 `run_agent.py:2101`。
- `memory` 需要写入持久记忆，并受 memory flush 与上下文压缩约束。
- `session_search` 需要访问 agent 的 session DB。
- `delegate_task` 需要创建子 agent，入口封装在 `run_agent.py:3782`。

这是一种清晰的边界：普通工具是 stateless 或外部状态；agent-level tools 修改 agent 内部状态。

## 3.4 工具调用并发与限制

当模型一次返回多个 tool call，Hermes 可以并发执行，但会对特殊工具施加约束。

源码锚点：

- `delegate_task` 并发上限裁剪：`run_agent.py:2252`
- 单点委派调用：`run_agent.py:3782`
- 工具 dispatch：`model_tools.py:731`

`_cap_delegate_task_calls()` 用于限制同一轮中模型发出的过量 `delegate_task` 调用，避免子 agent 爆炸式扩散。这个设计很重要：LLM 可以自由产生多个 tool call，但系统必须在执行前强制资源边界。

## 3.5 Provider/API mode

Hermes 支持多种 provider 后端，`AIAgent` 需要知道：

- `provider`：逻辑供应商，如 `openrouter`、`anthropic`、`openai-codex`。
- `model`：模型名。
- `base_url`：实际 endpoint。
- `api_mode`：调用协议，典型值是 `chat_completions`、`codex_responses`、`anthropic_messages`。
- `api_key`：凭证。

Provider runtime 的解析不应该散落在入口里，而是由 `hermes_cli/runtime_provider.py`、`hermes_cli/auth.py`、`providers/` 和 provider plugin 共同完成。`AIAgent` 接收解析结果并负责在失败时 fallback。

## 3.6 Fallback 行为

Fallback 是 agent loop 的运行时恢复策略。官方 provider runtime 文档说明 fallback 会在 401/403/404、429、5xx 或无效响应达到重试上限后尝试切换。源码侧的关键点是：fallback 不是重新开始任务，而是替换当前 agent 的 provider/client/model 状态后继续当前 conversation。

设计收益：

- 用户看到的是一个连续 turn。
- session history 不丢。
- 失败 provider 的中间异常不会直接终止任务。

风险点：

- 不同 provider 的 tool schema 和消息格式支持程度不同，fallback 后仍要保证消息转换兼容。
- Fallback 不能掩盖认证配置长期错误；否则用户可能误以为主 provider 正常。

## 3.7 预算与停止条件

`run_agent.py:84` 引入 `IterationBudget`。构造函数接收 `iteration_budget`，并且默认最大迭代数由配置传入。预算的意义不是 token budget，而是工具调用/模型调用循环的最大步数，防止 agent 无休止执行。

预算与 delegation 的关系：

- 父 agent 有自己的 `max_iterations`。
- 子 agent 通常有独立预算，上限由 delegation 配置控制。
- 因此总执行量可能大于父 agent 的单一预算，需要通过 delegation 并发数、子任务 timeout、审批策略共同约束。

## 3.8 压缩与上下文保护

`agent/context_compressor.py` 负责上下文压缩，核心类在 `agent/context_compressor.py:454`。它不是简单截断，而是有几类保护：

- 保护最近 N 条消息。
- 保持 tool call/result 对。
- 对 `delegate_task`、`memory`、`todo` 等工具结果生成简短摘要，见 `agent/context_compressor.py:403`、`agent/context_compressor.py:423`、`agent/context_compressor.py:428`。
- 明确提醒 persistent memory 不应因为压缩摘要被覆盖，见 `agent/context_compressor.py:45`。

这说明 Hermes 区分三类上下文：

- 当前 conversation history：可压缩。
- persistent memory：权威长期状态，不应被压缩摘要污染。
- session DB：完整历史，可检索。

## 3.9 Memory 同步

源码锚点：

- 关闭 memory provider：`run_agent.py:1897`
- commit memory session：`run_agent.py:1924`
- turn 完成后同步外部 memory：`run_agent.py:1949`

Memory provider 被设计成独立生命周期，不是每次 tool call 立即完成所有持久化。这样能避免阻塞主 turn，但也要求 agent 在 session 边界、压缩前、最终响应后做 flush/sync。

## 3.10 中断模型调用

官方文档描述了 `_interruptible_api_call()` 的思想：HTTP 调用在后台线程，主线程监控 interrupt event。这样 `/stop`、新消息、进程退出可以放弃等待。实际价值在 Gateway 和 TUI 尤其明显，因为这些入口不能因为一个慢 provider call 永久挂起。

## 3.11 架构评价

`AIAgent` 是高内聚但超大文件。它把跨入口一致性做得很好：CLI、Gateway、TUI 都共享同一个 loop、工具、provider 和 memory 语义。但维护时要注意：

- 新增 agent-level tool 要同时考虑 schema 注册、loop 截获、history 恢复、压缩摘要、测试。
- 修改消息格式要同时覆盖三种 API mode。
- 修改 memory/压缩逻辑要避免污染 persistent memory。
- 修改 delegation 要同时考虑并发、timeout、审批死锁和工具集继承。
