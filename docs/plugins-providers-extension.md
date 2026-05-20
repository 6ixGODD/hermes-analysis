# 第 6 章：插件、Provider 与扩展面

Hermes 的扩展系统分多层。理解这些层的边界很重要：通用插件、模型 provider、memory provider、context engine、skills 不是同一种东西。

## 6.1 通用插件

通用插件管理器在 `hermes_cli/plugins.py`。

源码锚点：

- `PluginContext.register_tool()`：`hermes_cli/plugins.py:317`
- `PluginContext.register_hook()`：`hermes_cli/plugins.py:701`
- `PluginManager`：`hermes_cli/plugins.py:770`
- entry point 扫描：`hermes_cli/plugins.py:1137`
- hook 调用：`hermes_cli/plugins.py:1296`
- 全局 `discover_plugins()`：`hermes_cli/plugins.py:1395`
- 全局 `invoke_hook()`：`hermes_cli/plugins.py:1404`
- pre-tool block helper：`hermes_cli/plugins.py:1428`

通用插件可以：

- 注册工具。
- 注册 hooks，如 `pre_tool_call`、`post_tool_call`、`pre_llm_call`、`post_llm_call`。
- 注册 CLI 子命令。
- 注册 specialized providers，如 image/web/browser/video。

发现来源包括用户目录、项目目录和 pip entry points。插件系统还会识别某些目录属于 specialized plugin，避免重复导入 provider profile。

## 6.2 Hook 模型

Hook 让插件能观察或影响执行：

- `pre_tool_call`：工具执行前，可用于审计、阻断、策略检查。
- `post_tool_call`：工具执行后，可用于日志、清理、观测。
- `pre_llm_call` / `post_llm_call`：模型调用前后。
- session lifecycle hooks：session start/end。

`get_pre_tool_call_block_message()` 允许 pre-tool hook 返回阻断指令。这个能力很强，适合安全策略插件，也意味着插件本身必须被信任。

## 6.3 模型 Provider 插件

模型 provider 是独立于通用 PluginManager 的注册系统。

源码锚点：

- `ProviderProfile`：`providers/base.py:39`
- `register_provider()`：`providers/__init__.py:53`
- `get_provider_profile()`：`providers/__init__.py:65`
- `list_providers()`：`providers/__init__.py:76`
- provider discovery：`providers/__init__.py:140`
- bundled provider 目录：`plugins/model-providers/`

每个 provider 插件通常在 `plugins/model-providers/<name>/__init__.py` 中创建 `ProviderProfile` 或子类，并调用 `register_provider(profile)`。

这个系统的关键设计：

- lazy discovery：首次 `get_provider_profile()` 或 `list_providers()` 才发现。
- bundled provider 与 `$HERMES_HOME/plugins/model-providers/` 用户 provider 都支持。
- 同名用户 provider 后注册，覆盖 bundled provider。
- 通用 PluginManager 识别 model-provider 后不 import，避免重复注册。

ProviderProfile 把 `base_url`、`api_mode`、`env_vars`、fallback model、特殊请求参数等集中在一个声明中，减少 `runtime_provider.py` 中的分支。

## 6.4 Memory provider

Memory provider ABC 在 `agent/memory_provider.py:42`。内置 provider 目录在 `plugins/memory/`。

源码锚点：

- `load_memory_provider()`：`plugins/memory/__init__.py:160`
- 目录加载：`plugins/memory/__init__.py:185`
- subclass fallback：`plugins/memory/__init__.py:274`
- Memory manager provider 列表：`agent/memory_manager.py:198`

Memory provider 的职责是长期记忆后端，例如 Honcho、Mem0、Supermemory 等。它们与普通工具不同：需要 session lifecycle、prefetch、sync_turn、shutdown 等接口。

AGENTS.md 中的 policy 很重要：新的 memory backend 不应继续加入 in-tree `plugins/memory/`，而应该作为外部 plugin repo 发布。核心只扩展通用接口，不硬编码 provider。

## 6.5 Context engine

Context engine ABC 在 `agent/context_engine.py:32`。默认压缩器实现了这个接口，第三方也可以提供自己的 context engine。

源码锚点：

- context engine loader：`plugins/context_engine/__init__.py:82`
- 目录加载：`plugins/context_engine/__init__.py:105`
- subclass fallback：`plugins/context_engine/__init__.py:192`

Context engine 处理的是上下文窗口管理和压缩，不是 memory。它影响当前 prompt 可承载的历史，而不是长期事实存储。

## 6.6 Image/Web/Browser/Video provider

这些 provider 使用各自 registry：

- Image：`agent/image_gen_provider.py:51`、`agent/image_gen_registry.py`
- Web search：`agent/web_search_registry.py`
- Browser：`agent/browser_registry.py`
- Video：`agent/video_gen_registry.py`

通用插件可通过 `PluginContext` 注册这些 provider。例如 `hermes_cli/plugins.py:535` 附近处理 image provider。

这类扩展的好处是：工具名可以稳定，例如 image generation 工具不必关心底层是 OpenAI、xAI 还是其他 provider。

## 6.7 Skills 不是 Python 插件

`skills/` 与 `optional-skills/` 更像 prompt-level 能力包。它们通过 SKILL.md、脚本、模板等给 agent 增加工作方法，但不一定注册 Python callback 或工具。

边界：

- 插件改变 runtime 能力。
- Skills 改变 agent 的知识、流程和 prompt。
- Optional skills 是官方但默认不加载的重型/小众技能。

## 6.8 扩展设计评价

亮点：

- 模型 provider 独立注册，减少 auth/runtime 分支膨胀。
- 通用插件支持工具和 hook，能覆盖大多数扩展需求。
- Specialized provider 使用 ABC/registry，避免每种后端写进 core。
- 同名用户 provider 覆盖 bundled provider，利于私有修补和企业部署。

风险：

- 插件是代码执行边界，必须按受信任代码处理。
- `pre_tool_call` 能阻断工具，恶意插件也能干扰 agent。
- 用户 provider 覆盖 bundled provider 虽然灵活，但可能造成运行时行为和文档不一致。
- 多套 discovery 机制增加心智负担，新增扩展前必须确认属于哪一层。

## 6.9 新增能力的判断规则

- 只是告诉 agent 怎么做某类任务：写 skill。
- 需要调用新 API 或本地能力：写通用插件工具。
- 新增模型供应商：写 `plugins/model-providers/<name>` 或用户 provider plugin。
- 新增长期记忆后端：写外部 memory provider plugin。
- 新增上下文压缩/检索策略：写 context engine。
- 新增图像/浏览器/web search 后端：写对应 provider plugin，不改核心工具名。
