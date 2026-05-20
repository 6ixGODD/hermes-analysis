# 第 9 章：自进化机制

Hermes Agent 被宣传较多的“自进化”并不是一种神秘的在线训练，也不是 agent 自动修改 `run_agent.py` 这类核心源码。源码里真实存在的是一套持续经验沉淀机制：每次会话后，后台 fork 一个复盘 agent，把值得长期保留的内容写入 memory 或 skills；随后 curator 定期维护 agent-created skill library，避免技能库无限膨胀。

更准确地说，它是：

```text
self-improvement = background review + memory write + skill_manage + usage telemetry + curator
```

## 9.1 机制总览

```text
主会话
  用户任务 -> AIAgent.run_conversation()
          -> 最终响应
          -> 根据触发条件决定是否做 background review

后台复盘
  run_agent.py::_spawn_background_review()
          -> agent.background_review.spawn_background_review_thread()
          -> forked AIAgent
          -> 只允许 memory / skills 工具
          -> 写 MEMORY.md / USER.md 或调用 skill_manage

技能沉淀
  tools/skill_manager_tool.py
          -> create/edit/patch/delete/write_file/remove_file
          -> skill_usage.bump_patch()
          -> skill_provenance 标记 background_review 创建的 skill

技能治理
  agent/curator.py
          -> should_run_now()
          -> apply_automatic_transitions()
          -> run_curator_review()
          -> forked curator AIAgent 合并/归档/修补 skill
          -> run.json + REPORT.md + backup/rollback
```

关键源码入口：

- `_spawn_background_review()`：`run_agent.py:1103`
- `spawn_background_review_thread()`：`agent/background_review.py:535`
- `_run_review_in_thread()`：`agent/background_review.py:309`
- `skill_manage()`：`tools/skill_manager_tool.py:713`
- `mark_agent_created()`：`tools/skill_usage.py:430`
- `is_background_review()`：`tools/skill_provenance.py:75`
- `run_curator_review()`：`agent/curator.py:1369`
- `maybe_run_curator()`：`agent/curator.py:1763`

## 9.2 第一层：会话后复盘

`agent/background_review.py` 文件头直接说明了它的定位：在每个 turn 后，`AIAgent.run_conversation` 可能触发一个 daemon thread，复制当前 conversation snapshot，问另一个 forked `AIAgent`：“这轮对话有没有值得保存到 memory 或 skill 的东西？”

源码锚点：

- 复盘提示词常量：`agent/background_review.py:30`
- memory review prompt：`agent/background_review.py:32`
- skill review prompt：`agent/background_review.py:45`
- combined review prompt：`agent/background_review.py:118`
- review action summary：`agent/background_review.py:219`
- fork worker：`agent/background_review.py:309`

### 9.2.1 复盘提示词在教 agent 学什么

Skill review prompt 不是让 agent 随便写总结，而是明确要求：

- 捕捉用户对风格、格式、流程的纠正。
- 捕捉非平凡技巧、修复、workaround、debug path。
- 如果当前 loaded skill 过时或缺步骤，优先 patch 当前 skill。
- 如果没有 loaded skill，查找 existing umbrella skill。
- 如果没有 umbrella，才创建新的 class-level skill。
- 不要把一次性任务叙事写成技能。
- 不要把“缺依赖、没配置、工具暂时失败”固化成长期负面规则。

这说明自进化目标不是“记住更多”，而是“把可复用的 procedural knowledge 写到正确抽象层级”。

### 9.2.2 为什么用 forked AIAgent

`_run_review_in_thread()` 会重新构造一个 `AIAgent`，但继承父 agent 的 live runtime：

- model/provider/base_url/api_key/api_mode。
- credential pool。
- parent session id。
- cached system prompt。

源码锚点：

- fork 构造：`agent/background_review.py:381`
- 写入 origin 标记：`agent/background_review.py:394`
- 复用父 memory store：`agent/background_review.py:396`
- 禁止递归 nudge：`agent/background_review.py:399`
- 继承 cached prompt：`agent/background_review.py:419`
- pin session_start/session_id：`agent/background_review.py:427`

这不是随便开一个 agent。它这样做有几个工程目的：

- OAuth/session-scoped credentials 不需要重新解析。
- prompt cache 能命中，降低复盘成本。
- review 不污染主对话。
- review 可以使用 Hermes 自己的 tool loop，而不是交给 Codex app server 之类外部 runtime。

### 9.2.3 工具白名单

后台复盘不是全权限 agent。它通过 `get_tool_definitions(enabled_toolsets=["memory", "skills"])` 获取工具名，再调用 plugin 层的 thread whitelist。

源码锚点：

- 获取 memory/skills 工具集：`agent/background_review.py:436`
- 设置 whitelist：`agent/background_review.py:444`
- prompt 中再次提示“只能 call memory 和 skill management tools”：`agent/background_review.py:451`

这点很重要：自进化复盘不应该跑 terminal、browser、network 等高风险工具。它的职责是“写长期记忆/技能”，不是继续执行任务。

### 9.2.4 防死锁审批

后台线程如果触发危险命令审批，不能等待用户交互，否则会卡住 CLI/TUI/Gateway。因此 `_run_review_in_thread()` 在线程内安装了 auto-deny approval callback。

源码锚点：

- auto deny 函数：`agent/background_review.py:329`
- 安装 callback：`agent/background_review.py:337`
- 退出时清理 callback：`agent/background_review.py:527`

这是自进化机制里一个很实用的安全细节：后台学习可以失败，但不能把主交互拖死。

## 9.3 第二层：skill_manage 是程序化记忆写入器

`tools/skill_manager_tool.py` 把 skills 定义为 procedural memory：不是“用户是谁”，而是“这类任务应该怎么做”。

源码锚点：

- 文件头职责说明：`tools/skill_manager_tool.py:2`
- name/category/frontmatter/path validation：`tools/skill_manager_tool.py:178` 起。
- atomic write：`tools/skill_manager_tool.py:337`
- create：`tools/skill_manager_tool.py:373`
- edit：`tools/skill_manager_tool.py:430`
- patch：`tools/skill_manager_tool.py:463`
- delete/archive：`tools/skill_manager_tool.py:557`
- write_file：`tools/skill_manager_tool.py:614`
- remove_file：`tools/skill_manager_tool.py:666`
- public tool handler：`tools/skill_manager_tool.py:713`
- registry 注册：`tools/skill_manager_tool.py:915`

### 9.3.1 可写内容不只 SKILL.md

`skill_manage` 支持：

- `create`：创建新 skill。
- `edit`：完整替换 `SKILL.md`。
- `patch`：对 `SKILL.md` 或 supporting file 做 targeted replace。
- `write_file`：写 `references/`、`templates/`、`scripts/`、`assets/` 下的支持文件。
- `remove_file`：删除支持文件。
- `delete`：删除或归档 skill。

这让技能可以逐步长大：一开始是一个 `SKILL.md`，后续可以把研究摘录放进 `references/`，把复用脚本放进 `scripts/`，把模板放进 `templates/`。

### 9.3.2 路径安全

`write_file/remove_file` 有路径约束：

- 禁止 `..` traversal。
- 只能写入 `references`、`templates`、`scripts`、`assets`。
- 每个支持文件大小有限制。

源码锚点：

- `ALLOWED_SUBDIRS`：`tools/skill_manager_tool.py:169`
- `_validate_file_path()`：`tools/skill_manager_tool.py:298`
- `_resolve_skill_target()`：`tools/skill_manager_tool.py:326`

这说明 Hermes 允许 agent 写程序化知识，但不允许 `skill_manage` 成为任意文件写入工具。

### 9.3.3 Pinned skill 只防删除，不防改进

`_pinned_guard()` 只在 delete/archive 路径拒绝。Prompt 和注释都强调：pin 保护不可逆损失，但 patch/edit 仍允许。

源码锚点：

- `_pinned_guard()`：`tools/skill_manager_tool.py:137`
- delete 中检查 pin：`tools/skill_manager_tool.py:573`
- schema 描述 pin 行为：`tools/skill_manager_tool.py:824`

这是一个微妙但合理的取舍：用户可能希望某个 umbrella skill 不被归档，但仍希望 agent 持续修补它。

### 9.3.4 Agent-created 的定义不是“在 ~/.hermes/skills”

早期直觉可能是：凡是 `~/.hermes/skills/` 下非 bundled/hub 的 skill 都是 agent-created。但当前源码更严格：只有 background review fork 创建的 skill 才会被标记为 curator-managed。

源码锚点：

- `skill_manage()` 中 create 后判断 background origin：`tools/skill_manager_tool.py:773`
- `is_background_review()`：`tools/skill_provenance.py:75`
- `mark_agent_created()`：`tools/skill_usage.py:430`
- `list_agent_created_skill_names()` 只枚举 curator-managed record：`tools/skill_usage.py:287` 附近逻辑。

这解决了一个严重治理问题：用户前台明确要求 agent 创建的 skill，应视为用户资产，不应该被后台 curator 自动合并/归档。

## 9.4 第三层：skill_usage 是治理数据库

`tools/skill_usage.py` 用 sidecar JSON 保存技能使用遥测：

```text
~/.hermes/skills/.usage.json
```

源码锚点：

- lifecycle states：`tools/skill_usage.py:52`
- usage file：`tools/skill_usage.py:320`
- atomic save：`tools/skill_usage.py:340`
- `bump_view()`：`tools/skill_usage.py:405`
- `bump_use()`：`tools/skill_usage.py:413`
- `bump_patch()`：`tools/skill_usage.py:422`
- `mark_agent_created()`：`tools/skill_usage.py:430`
- `set_pinned()`：`tools/skill_usage.py:455`
- `archive_skill()`：`tools/skill_usage.py:479`
- `restore_skill()`：`tools/skill_usage.py:518`
- `agent_created_report()`：`tools/skill_usage.py:592`

### 9.4.1 为什么 sidecar，而不是写进 frontmatter

文件头写得很清楚：usage telemetry 放 sidecar，避免污染用户写的 `SKILL.md`，也避免 bundled/hub skills 产生冲突。

这符合职责分离：

- `SKILL.md` 是知识内容。
- `.usage.json` 是运行时治理元数据。

### 9.4.2 跨进程锁

`_usage_file_lock()` 用 `fcntl` 或 Windows `msvcrt` 锁，序列化 read-modify-write。

源码锚点：

- lock helper：`tools/skill_usage.py:63`

这对 Gateway 很重要：多个平台消息、CLI、后台 curator 都可能同时更新 `.usage.json`。

### 9.4.3 状态机

Skill lifecycle：

```text
active
  -> stale       未使用超过 stale_after_days
  -> archived    未使用超过 archive_after_days，移动到 .archive/
```

`pinned` 是正交标记，不是状态。Pinned skill 跳过自动 transition。

## 9.5 第四层：Curator 控制技能库熵增

如果 background review 只会创建和 patch skill，长期运行后技能库会越来越大、重复、过时。`agent/curator.py` 就是为治理这个问题存在。

源码锚点：

- 默认周期：`agent/curator.py:56`
- stale/archive 默认天数：`agent/curator.py:58`
- `.curator_state`：`agent/curator.py:66`
- `should_run_now()`：`agent/curator.py:199`
- `apply_automatic_transitions()`：`agent/curator.py:256`
- curator prompt：`agent/curator.py:330`
- run report：`agent/curator.py:970`
- candidate list：`agent/curator.py:1349`
- orchestrator：`agent/curator.py:1369`
- review runtime：`agent/curator.py:1557`
- LLM review fork：`agent/curator.py:1622`
- schedule gate：`agent/curator.py:1763`

### 9.5.1 触发条件

Curator 不是 cron daemon，而是 inactivity-triggered：

- `curator.enabled` 为 true。
- 未 paused。
- `last_run_at` 超过 `interval_hours`。
- 调用方还要检查 idle time。

`should_run_now()` 对第一次运行很保守：没有 `last_run_at` 时不会立刻运行，而是 seed 当前时间，等一个完整 interval。源码注释说明这是为了避免升级后首次 tick 立刻改动技能库。

### 9.5.2 两阶段治理

`run_curator_review()` 做两类事情：

1. deterministic transition：`apply_automatic_transitions()` 根据 usage timestamp 标记 stale/archive。
2. LLM review：fork 一个 curator agent，读取 candidate list，决定合并、patch、create umbrella、archive。

Dry-run 会跳过实际 mutation，只生成报告。真实运行前会尝试创建 skills snapshot。

源码锚点：

- dry-run 说明：`agent/curator.py:1386`
- pre-run backup：`agent/curator.py:1412`
- LLM pass：`agent/curator.py:1476`
- background thread：`agent/curator.py:1547`

### 9.5.3 Curator prompt 的治理哲学

`CURATOR_REVIEW_PROMPT` 把 curator 的目标写得很强：

- 它是 background skill curator。
- 它处理 agent-created skills。
- 它最大破坏性动作是 archive 到 `.archive/`，不是永久删除。
- pinned skill 不可触碰。
- 不以 usage counter 作为跳过合并的理由。
- 鼓励把 narrow sibling 合并进 umbrella skill。
- `skill_manage(delete)` 必须声明 `absorbed_into`。

源码锚点：

- prompt 起点：`agent/curator.py:330`
- destructive boundary：`agent/curator.py:348`
- pinned rule：`agent/curator.py:350`
- umbrella consolidation guidance：`agent/curator.py:367`
- allowed actions：`agent/curator.py:403`
- structured summary requirement：`agent/curator.py:435`

这说明 curator 不是普通清理脚本，而是第二个“元 agent”：它对 agent 之前写出的 skills 做抽象层级提升。

## 9.6 第五层：报告、备份和回滚

Curator 每次运行会写：

```text
~/.hermes/logs/curator/<timestamp>/
  run.json
  REPORT.md
```

源码锚点：

- reports root：`agent/curator.py:452`
- `_write_run_report()`：`agent/curator.py:970`
- markdown render：`agent/curator.py:1162`

同时 CLI 提供：

- `hermes curator status`
- `hermes curator run --dry-run`
- `hermes curator pause/resume`
- `hermes curator pin/unpin`
- `hermes curator restore`
- `hermes curator backup`
- `hermes curator rollback`

源码锚点：

- status：`hermes_cli/curator.py:40`
- run：`hermes_cli/curator.py:169`
- pause/resume：`hermes_cli/curator.py:220`
- pin/unpin：`hermes_cli/curator.py:234`
- restore：`hermes_cli/curator.py:260`
- backup：`hermes_cli/curator.py:372`
- rollback：`hermes_cli/curator.py:391`
- subparser 注册：`hermes_cli/curator.py:481`

这让自进化从“黑箱自动改东西”变成可审计、可暂停、可预览、可回滚的维护流程。

## 9.7 Gateway/CLI 如何触发 curator

Curator 可以手动运行，也会在后台 tick 中 best-effort 触发。Gateway 中有注释说明 `maybe_run_curator()` 内部已经按 interval gate。

源码锚点：

- Gateway tick 调用：`gateway/run.py:16775`
- CLI 更新后 curator 首次提示：`hermes_cli/main.py:6029`
- 最近 curator 运行提示：`hermes_cli/main.py:6070`
- CLI 启动附近提示调用：`hermes_cli/main.py:6398`

这说明 curator 是 profile-level 背景维护，不依赖某个特定聊天窗口。

## 9.8 自进化的真实边界

Hermes 的自进化能力很强，但边界也很明确。

它能做：

- 从对话中提取可复用经验。
- 保存用户长期偏好到 memory。
- 创建或 patch skill。
- 给 skill 增加 references/templates/scripts。
- 统计 skill 使用。
- 合并 narrow skills 为 umbrella skill。
- 归档长期不用或被吸收的 agent-created skills。
- 生成报告和回滚点。

它不能或不应该做：

- 自动训练模型权重。
- 自动修改 Hermes 核心源码。
- 自动绕过工具审批。
- 自动管理 bundled/hub skills。
- 自动删除不可恢复的数据。
- 把所有会话细节都写进 skill/memory。

## 9.9 关键设计判断

### 9.9.1 判断一：技能是 procedural memory

Memory 解决“用户是谁、偏好是什么”；skill 解决“这类任务怎么做”。这让自进化的结果可读、可编辑、可版本化。

### 9.9.2 判断二：后台复盘只允许 memory/skills

这个白名单是安全边界。否则自进化 agent 可能在用户不知情时继续执行 shell 或网络动作。

### 9.9.3 判断三：只 curator-managed skills 自动治理

通过 `tools/skill_provenance.py` 的 ContextVar，Hermes 把 foreground user-directed skill 和 background-review skill 区分开。这是尊重用户资产边界的关键改动。

### 9.9.4 判断四：curator 优先抽象，不只是删除

Curator prompt 明确鼓励 class-level umbrella skill。它的目标不是把不用的东西删掉，而是让技能库从“事件日志”变成“可复用方法库”。

### 9.9.5 判断五：可恢复比自动化更重要

Archive、backup、rollback、REPORT.md 都说明：项目承认 LLM curator 会犯错，所以把恢复路径作为一等功能。

## 9.10 风险分析

自进化系统的主要风险不是代码执行，而是长期知识污染：

- 错误经验被写入 skill，之后反复影响 agent。
- 环境瞬时失败被固化成“某工具不可用”。
- 用户一次性偏好被误当成长期规则。
- Curator 合并时丢失 narrow skill 的关键细节。
- Pinned 只防删除，不防内容 patch。
- `skills.guard_agent_created` 默认关闭，agent-created skill 不一定经过安全扫描。

源码中已经针对前几项用 prompt 明确禁止，但 prompt 约束不是形式化保证。真正的治理依赖 dry-run、REPORT.md、pin、rollback 和用户审计。

## 9.11 一句话结论

Hermes 的“自进化”不是模型变聪明了，而是系统把每次任务后的经验沉淀成可读写的技能资产，再用 curator 定期整理这些资产。它的工程价值在于把 agent 的学习结果从不可见的上下文残影，变成 `~/.hermes/skills/` 下可审计、可回滚、可持续维护的程序化知识库。
