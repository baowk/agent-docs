# Claude Code vs Codex CLI：生产级 Agent 源码实现对照

> 基于 Claude Code (TypeScript) 和 Codex CLI (Rust) 的真实源码，对照 11 个核心主题的实现方式。

---

## 1. 状态机 / 生命周期

### Codex (Rust)

**关键文件**：`codex-rs/core/src/session/` (124.9KB mod.rs + 57.2KB session.rs + 83.4KB turn.rs)

```
Session 生命周期：
  SessionStart → UserInput → TurnLoop → Stop → SessionEnd

Turn 生命周期（session/turn.rs 83.4KB）：
  TurnStarted → [LLM Call → ToolCall → ToolResult]* → TurnCompleted

关键设计：
  - Turn 是最小执行单元，每个 Turn 有独立的 turn_context (33.9KB)
  - TurnContext 包含：trace_id、sub_id、model_info、truncation_policy
  - CompactionTurnMetadata 追踪压缩的原因和触发方式
  - rollout_reconstruction.rs (14.7KB) 从 rollout 日志重建状态

状态持久化：
  - state/ crate (SQLite) 存储 thread 元数据
  - rollout 文件（JSONL）记录完整执行轨迹
  - audit.rs 只读查询 thread 状态
```

### Claude Code (TypeScript)

**关键文件**：`src/state/AppStateStore.ts` (21.3KB)、`src/QueryEngine.ts` (45.5KB)

```
AppState 结构：
  - toolPermissionContext: ToolPermissionContext（权限状态）
  - speculationState: SpeculationState（推测执行状态）
  - messageHistory: Message[]（对话历史）

QueryEngine 生命周期：
  - 单个 query = 一个完整的 LLM 调用 + 工具执行循环
  - 每轮查询维护：abortController、costTracker、fileHistoryState

关键设计：
  - 没有显式的 FSM 枚举——状态由 React 组件 + hooks 隐式管理
  - useCanUseTool.tsx (39.3KB) 管理工具权限状态机
  - PermissionDecision: allow / deny / ask 三态
  - Bypass permissions mode 可以被远程设置禁用
```

### 对照

| 维度 | Codex | Claude Code |
|---|---|---|
| 语言 | Rust | TypeScript |
| 状态表示 | 显式 Turn + TurnContext 结构体 | React AppState + 隐式状态 |
| 持久化 | SQLite + rollout JSONL | sessionStorage + transcript |
| 可重建性 | rollout_reconstruction 从日志重建 | 依赖 API 侧的 compact |
| 复杂度 | 极高（session/mod.rs 124.9KB） | 高（QueryEngine.ts 45.5KB） |

---

## 2. 权限 / 安全

### Codex (Rust)

**关键文件**：`core/src/safety.rs` (6.7KB)、`core/src/exec_policy.rs` (36.0KB)、`sandboxing/src/` 全部

```
SafetyCheck 三态枚举：
  AutoApprove { sandbox_type, user_explicitly_approved }
  AskUser
  Reject { reason }

ExecPolicy（36KB）核心机制：
  - BANNED_PREFIX_SUGGESTIONS: 硬编码的危险命令前缀列表
    → python -c, bash -lc, sudo, node -e, perl -e, ruby -e 等
  - Policy 文件系统：.codex/rules/default.rules
  - AskForApproval 枚举：
    Never / OnFailure / OnRequest / UnlessTrusted / Granular(config)
  - Granular 模式：sandbox_approval + rules 独立控制

PermissionProfile：
  Disabled → 不用沙箱
  External → 外部执行，不用文件系统沙箱
  Default → 根据 OS 选择沙箱 + 文件系统策略
```

### Claude Code (TypeScript)

**关键文件**：`src/hooks/useCanUseTool.tsx` (39.3KB)、`src/utils/permissions/` 

```
工具权限流程（useCanUseTool）：
  1. hasPermissionsToUseTool() → PermissionDecision
  2. result.behavior == "allow" → 直接执行
  3. result.behavior == "deny" → 拒绝 + 记录 autoModeDenials
  4. result.behavior == "ask" → 
     a. handleCoordinatorPermission (协调者模式)
     b. handleSwarmWorkerPermission (Swarm 工作者)
     c. handleInteractivePermission (交互式用户确认)

权限模式：
  - Bypass permissions mode: 可被远程配置禁用
  - Classifier (auto-mode): 自动判断是否需要用户确认
  - toolPermissionContext.awaitAutomatedChecksBeforeDialog: 先检查再弹框

bashPermissions：
  - consumeSpeculativeClassifierCheck / peekSpeculativeClassifierCheck
  - 预判 bash 命令是否需要审批
```

### 对照

| 维度 | Codex | Claude Code |
|---|---|---|
| 权限模型 | Policy 文件 + AskForApproval 枚举 | ToolPermissionContext + Classifier |
| 沙箱集成 | 深度集成（安全检查返回 sandbox_type） | 间接（沙箱在执行层） |
| 审批粒度 | Granular（sandbox_approval / rules 独立） | PermissionMode + per-tool 决策 |
| 危险命令检测 | BANNED_PREFIX 硬编码 + Policy 规则 | Classifier + bashPermissions |
| 自动审批 | AutoApprove + sandbox 担保 | auto-mode classifier |

---

## 3. 沙箱

### Codex (Rust) — 最完整的跨平台沙箱实现

**关键文件**：`sandboxing/src/` 全部 (14 文件)

```
SandboxType 四种：
  None
  MacosSeatbelt    → seatbelt.rs (26.4KB) + .sbpl 策略文件
  LinuxSeccomp     → landlock.rs + bwrap.rs (6.6KB)
  WindowsRestrictedToken → windows_sandbox.rs (13.6KB)

策略文件：
  restricted_read_only_platform_defaults.sbpl (7.6KB)
  seatbelt_base_policy.sbpl (4.0KB)
  seatbelt_network_policy.sbpl (1.1KB)

SandboxCommand 结构：
  program + args + cwd + env + additional_permissions

SandboxExecRequest 结构：
  command + cwd + env + network + sandbox_type
  + permission_profile + file_system_sandbox_policy
  + network_sandbox_policy

关键：policy_transforms.rs (19.2KB)
  → 将 PermissionProfile 转换为具体沙箱参数
  → effective_permission_profile() 合并多层配置
```

### Claude Code (TypeScript) — 无自有沙箱

```
Claude Code 是纯 TypeScript 应用，运行在 Node.js/Bun 中
→ 没有操作系统级沙箱实现
→ 依赖外部机制（Docker 容器、用户手动沙箱）
→ 权限控制在应用层（useCanUseTool）
```

### 对照

| 维度 | Codex | Claude Code |
|---|---|---|
| macOS | Seatbelt (26.4KB) + SBPL 策略 | 无 |
| Linux | Landlock + bwrap | 无 |
| Windows | Restricted Token (13.6KB) | 无 |
| 策略文件 | .sbpl + .rules | 无 |
| 深度 | 生产级，全平台 | 依赖外部 |

---

## 4. 工具调用

### Codex (Rust)

**关键文件**：`core/src/mcp_tool_call.rs` (71.1KB)、`tools/src/` (30 文件)

```
MCP 工具调用（71.1KB）：
  - 完整的 MCP 协议实现
  - mcp_tool_approval_templates.rs (12.0KB) 审批模板
  - mcp_tool_exposure.rs 控制工具可见性
  - skill_dependencies.rs 工具依赖

内置工具（tools/src/30 文件）：
  - Shell 执行、文件操作、搜索
  - 每个工具有独立的 approval 逻辑

Hook 集成：
  - PreToolUse hook → 可以阻止/修改工具调用
  - PostToolUse hook → 记录审计、通知
```

### Claude Code (TypeScript)

**关键文件**：`src/tools/` (43 子目录，每个工具一个目录)

```
工具目录（43 个！）：
  AgentTool/ (15 items) — 子 Agent 管理
  BashTool/ (18 items) — Shell 执行
  FileEditTool/ (6 items) — 文件编辑
  FileReadTool/ (5 items) — 文件读取
  FileWriteTool/ (3 items) — 文件写入
  GrepTool/ (3 items) — 搜索
  GlobTool/ (3 items) — 文件匹配
  MCPTool/ (4 items) — MCP 协议
  PowerShellTool/ (14 items) — Windows PowerShell
  TaskCreateTool/ — 任务管理
  WebFetchTool/ — Web 抓取
  WebSearchTool/ — Web 搜索
  ...更多

关键设计：
  - 每个工具是独立目录（description.ts + 实现）
  - AgentTool 支持子 Agent（Swarm 模式）
  - useMergedTools.ts 合并内置 + MCP + 插件工具
```

### 对照

| 维度 | Codex | Claude Code |
|---|---|---|
| 工具数 | ~10 内置 + MCP | ~43 内置 + MCP + 插件 |
| 子 Agent | 有 (codex_delegate.rs 29.5KB) | 有 (AgentTool/ 15 items) |
| MCP 支持 | 完整 (71.1KB) | 完整 (MCPTool/) |
| 工具可见性 | mcp_tool_exposure 控制 | useMergedTools 合并 |
| 审批模板 | mcp_tool_approval_templates | useCanUseTool 分类 |

---

## 5. 上下文 / 压缩

### Codex (Rust)

**关键文件**：`core/src/compact.rs` (20.8KB)、`core/src/compact_remote.rs` (15.1KB)、`core/src/compact_remote_v2.rs` (25.0KB)

```
三种压缩实现：
  1. compact.rs — 内联压缩（用 LLM 生成摘要）
  2. compact_remote.rs — 远程压缩任务
  3. compact_remote_v2.rs — 远程压缩 V2

CompactionTrigger:
  Auto | Manual

CompactionReason:
  UserRequested | ContextWindowApproaching | MidTurn

CompactionPhase:
  StandaloneTurn | MidTurn

压缩流程：
  1. run_pre_compact_hooks() → PreCompactHookOutcome::Continue/Stopped
  2. clone_history() → 复制对话历史
  3. 用 LLM 生成摘要（Prompt + history → summary）
  4. ContextWindowExceeded → remove_first_item() 从头删除
  5. run_post_compact_hooks() → PostCompactHookOutcome

SUMMARIZATION_PROMPT / SUMMARY_PREFIX（来自 codex-prompts crate）

关键：compact_user_message_max_tokens = 20,000
```

### Claude Code (TypeScript)

**关键文件**：`src/QueryEngine.ts` (45.5KB) 中引用 compact 逻辑

```
Claude Code 使用 API 侧的 Compaction：
  - compact-2026-01-12 beta header
  - 服务端处理压缩
  - 客户端只需接收 compacted messages

SDKCompactBoundaryMessage / SDKMessage 类型：
  - 客户端感知压缩边界
  - 但不实现压缩逻辑本身

context/ 目录（32 文件）：
  - environment_context.rs → 环境信息注入
  - permissions_instructions.rs → 权限指令注入
  - collaboration_mode_instructions.rs → 协作模式指令
  - subagent_notification.rs → 子 Agent 通知
```

### 对照

| 维度 | Codex | Claude Code |
|---|---|---|
| 压缩位置 | 客户端（三种实现） | API 服务端 |
| 触发方式 | Auto + Manual + MidTurn | API 侧自动 |
| 摘要模型 | 可配置（auxiliary model） | 使用主模型 |
| Hook 集成 | PreCompact + PostCompact | 无 |
| 上下文注入 | InitialContextInjection 枚举 | API 侧处理 |
| 可重建性 | rollout 保留完整历史 | 依赖 API |

---

## 6. 记忆

### Codex (Rust) — 最完整的记忆系统

**关键文件**：`memories/` 目录 + README.md (7.3KB)

```
两阶段记忆管道：

Phase 1: Rollout Extraction（每个 thread）
  → 从 state DB 选择符合条件的 rollout
  → 条件：允许的 session source + 年龄窗口 + 空闲时间
  → 并行发送到 LLM 提取结构化记忆
  → 输出：raw_memory + rollout_summary + rollout_slug
  → 秘密脱敏后存入 state DB

Phase 2: Global Consolidation（全局）
  → 获取全局 phase-2 锁（只允许一个合并运行）
  → 加载 top-N stage-1 输出（按 usage_count 排序）
  → 同步文件系统工件：
    - raw_memories.md（合并的原始记忆）
    - rollout_summaries/（每个 rollout 一个摘要文件）
  → 生成 git-style diff（phase2_workspace_diff.md）
  → 启动合并子 Agent：
    - 无审批、无网络、只本地写
    - 禁用 collab（防递归委派）
  → 成功后重置 git baseline

选择策略：
  - 按 usage_count 降序 + last_usage 时间排序
  - max_unused_days 窗口外的记忆被忽略
  - 新生成的记忆可按 generated_at 排序

两个独立 crate：
  - codex-memories-read：读路径（注入 + 引用解析 + 遥测）
  - codex-memories-write：写路径（模板渲染 + 工件同步）
```

### Claude Code (TypeScript)

**关键文件**：`src/memdir/` (8 items)

```
CLAUDE.md 记忆系统：
  - loadMemoryPrompt() 从 memdir 加载记忆
  - hasAutoMemPathOverride() 自动记忆路径覆盖
  - 记忆存储在用户目录的 CLAUDE.md 文件中

简单模型：
  → 用户手动或 Agent 自动写入 CLAUDE.md
  → 下次会话自动加载
  → 没有结构化的阶段管道
```

### 对照

| 维度 | Codex | Claude Code |
|---|---|---|
| 记忆架构 | 两阶段管道（提取+合并） | 简单文件存储（CLAUDE.md） |
| 记忆提取 | LLM 结构化提取 + 脱敏 | 手动/自动写入 |
| 记忆合并 | 子 Agent 合并 + git diff | 无 |
| 选择策略 | usage_count + 时间窗口 | 全部加载 |
| 持久化 | SQLite + 文件系统 | 文件系统 |
| 复杂度 | 极高（两阶段 + 锁 + 水印） | 低 |

---

## 7. Hooks

### Codex (Rust)

**关键文件**：`hooks/src/` (12 文件)、`core/src/hook_runtime.rs` (31.3KB)

```
10 个 Hook 事件：
  PreToolUse / PermissionRequest / PostToolUse
  PreCompact / PostCompact / SessionStart
  UserPromptSubmit / SubagentStart / SubagentStop / Stop

Hook 运行时（hook_runtime.rs 31.3KB）：
  - PreToolUseHookResult: Continue { updated_input } / Blocked(reason)
  - run_pending_session_start_hooks()
  - run_context_injecting_hook() — Hook 可以注入额外上下文
  - HookRuntimeOutcome: should_stop + additional_contexts

PreCompact/PostCompact 集成：
  - 压缩前 → PreCompact hook 可阻止压缩
  - 压缩后 → PostCompact hook 可注入上下文

子 Agent Hook：
  - SubagentHookContext: agent_id + agent_type
  - ThreadSpawn 子 Agent 触发 SubagentStart/Stop

Hook 来源：
  - 用户配置文件
  - Plugin 声明（PluginHookDeclaration）
```

### Claude Code (TypeScript) — 最完整的 Hook 系统

**关键文件**：`src/hooks/` (85 items)

```
Hook 事件（比 Codex 更多）：
  PreToolUse / PostToolUse / PermissionRequest
  PreCompact / PostCompact
  SessionStart / SessionEnd
  UserPromptSubmit / UserPromptExpansion
  SubagentStart / SubagentStop
  TaskCreated / TaskCompleted
  Stop / StopFailure
  TeammateIdle / Notification / MessageDisplay
  FileChanged / ConfigChange / CwdChanged
  InstructionsLoaded / WorktreeCreate / WorktreeRemove
  Elicitation / ElicitationResult

Hook 类型：
  command — Shell 命令
  http — HTTP 端点
  prompt — LLM 提示

退出码语义：
  0 → 放行
  2 → 阻止 (PreToolUse) 或强制继续 (Stop)
  其他 → 错误

Hook 配置：
  JSON 格式，支持 matcher + if 条件过滤
  可按工具名、文件路径、正则匹配
```

### 对照

| 维度 | Codex | Claude Code |
|---|---|---|
| Hook 事件数 | 10 | 25+ |
| Hook 类型 | Command | Command + HTTP + Prompt |
| 上下文注入 | additional_contexts | additional_contexts |
| 子 Agent 支持 | SubagentStart/Stop | SubagentStart/Stop + TaskCreated/Completed |
| 压缩集成 | PreCompact/PostCompact | PreCompact/PostCompact |
| 文件监控 | 无 | FileChanged |
| 配置格式 | JSON | JSON + matcher + if |

---

## 8. 提示词

### Codex (Rust)

**关键文件**：`core/src/gpt_5_1_prompt.md` (23.7KB)、`core/src/gpt_5_2_prompt.md` (21.7KB)、`prompts/src/` (13 文件)

```
多版本 Prompt：
  - gpt_5_1_prompt.md (23.7KB) — GPT-5.1 Codex 专用
  - gpt_5_2_prompt.md (21.7KB) — GPT-5.2 Codex 专用
  - gpt-5.1-codex-max_prompt.md (7.4KB)
  - prompt_with_apply_patch_instructions.md (23.4KB)

Prompt 模板系统（prompts/ crate）：
  - templates/ 目录（7 个模板）
  - SUMMARIZATION_PROMPT / SUMMARY_PREFIX
  - 模板变量替换

context/ 指令注入（32 文件）：
  - environment_context.rs → OS/Shell/项目信息
  - permissions_instructions.rs → 权限规则
  - collaboration_mode_instructions.rs → 协作模式
  - skill_instructions.rs → 技能描述
  - personality_spec_instructions.rs → 人格设定
```

### Claude Code (TypeScript)

**关键文件**：`src/utils/queryContext.ts` (fetchSystemPromptParts)

```
System Prompt 构建：
  - fetchSystemPromptParts() 组合多个部分
  - CLAUDE.md 自动加载（相当于动态 system prompt）
  - asSystemPrompt() 类型安全包装

工具描述即 Prompt：
  - 每个工具目录有独立的 description.ts
  - 工具描述动态生成（基于输入参数）
  - 合并内置 + MCP + 插件工具描述

记忆注入：
  - loadMemoryPrompt() 从 memdir 加载
```

### 对照

| 维度 | Codex | Claude Code |
|---|---|---|
| Prompt 大小 | 23.7KB 主 prompt | 动态组合 |
| 多模型适配 | 每个模型独立 prompt | 通用 + 动态注入 |
| 指令注入 | 32 个 context 模块 | CLAUDE.md + 工具描述 |
| 模板系统 | 独立 crate + 文件 | TypeScript 函数 |
| 人格设定 | personality_spec | CLAUDE.md |

---

## 9. 多 Agent

### Codex (Rust)

**关键文件**：`core/src/codex_delegate.rs` (29.5KB)、`core/src/session/multi_agents.rs` (1.0KB)

```
委派模型（codex_delegate.rs 29.5KB）：
  - 主 Agent 可以委派任务给子 Agent
  - 子 Agent 有独立的 session 和 context
  - 子 Agent 继承父 Agent 的 exec_policy（可更严格）
  - child_uses_parent_exec_policy() 检查策略继承

multi_agents.rs (1.0KB)：
  - 目前是占位符，多 Agent 协调还在开发中
  - 主要逻辑在 codex_delegate.rs

Swarm 模式：
  - ThreadSpawn 类型的子 Agent
  - SubagentHookContext: agent_id + agent_type
  - SessionSource::SubAgent 标记来源
```

### Claude Code (TypeScript)

**关键文件**：`src/tools/AgentTool/` (15 items)

```
AgentTool（15 个文件）：
  - 完整的子 Agent 管理系统
  - 支持 Swarm 模式（多个 Agent 协同）
  - Agent 定义：loadAgentsDir 加载 .claude/agents/ 目录
  - 每个 Agent 有独立的 system prompt + 工具集

Swarm 支持：
  - useSwarmInitialization.ts (4.8KB) — Swarm 初始化
  - useSwarmPermissionPoller.ts (9.4KB) — Swarm 权限轮询
  - handleSwarmWorkerPermission — Swarm 工作者权限

Coordinator 模式：
  - handleCoordinatorPermission — 协调者权限
  - getCoordinatorUserContext — 协调者上下文
  - useSessionBackgrounding.ts — 会话后台化

Task 管理：
  - TaskCreateTool / TaskGetTool / TaskListTool / TaskOutputTool / TaskStopTool / TaskUpdateTool
  - useTasksV2.ts (8.6KB) — Task 管理 V2
  - useTaskListWatcher.ts (6.7KB) — Task 列表监控
```

### 对照

| 维度 | Codex | Claude Code |
|---|---|---|
| 子 Agent | codex_delegate.rs (29.5KB) | AgentTool/ (15 items) |
| Swarm | 基础（SubagentStart/Stop） | 完整（初始化+权限+后台化） |
| Coordinator | 无 | 完整（handleCoordinatorPermission） |
| Task 管理 | 无 | 完整（6 个 Task 工具） |
| Team 管理 | 无 | TeamCreateTool + TeamDeleteTool |
| 成熟度 | 开发中 | 生产级 |

---

## 10. 审计 / 可观测性

### Codex (Rust)

**关键文件**：`state/src/audit.rs` (1.6KB)、`state/src/log_db.rs` (23.8KB)、`state/src/telemetry.rs` (5.5KB)

```
审计（audit.rs）：
  - ThreadStateAuditRow: id + rollout_path + archived + source + model_provider
  - read_thread_state_audit_rows() 只读查询
  - SQLite 存储，只读模式打开

日志数据库（log_db.rs 23.8KB）：
  - 完整的 rollout 日志存储
  - 支持 rollout 重建（rollout_reconstruction.rs 14.7KB）

遥测（telemetry.rs 5.5KB）：
  - CompactionEvent: trigger + reason + strategy + status
  - HookRunFact: hook 执行指标
  - OpenTelemetry 集成（otel/ crate）

Rollout 追踪：
  - 每个 Turn 记录完整的事件流
  - 支持 replay（从 rollout 重建状态）
  - turn_metadata.rs (17.4KB) 追踪每个 Turn 的元数据
```

### Claude Code (TypeScript)

```
审计和可观测性：
  - recordTranscript() 记录对话
  - flushSessionStorage() 持久化
  - costTracker.ts (10.5KB) 追踪成本
  - logEvent() 分析事件记录

无结构化审计 Receipt：
  - 没有类似 Codex 的 HMAC 签名 Receipt
  - 没有 Nonce 防重放
  - 依赖 API 侧的日志

Rollout 追踪：
  - 没有 Codex 那样的 rollout_reconstruction
  - 依赖 API 侧的 session 持久化
```

### 对照

| 维度 | Codex | Claude Code |
|---|---|---|
| 审计存储 | SQLite (只读查询) | sessionStorage |
| Rollout 追踪 | 完整（reconstruction 14.7KB） | 依赖 API |
| 遥测 | OpenTelemetry + CompactionEvent | logEvent 分析 |
| 成本追踪 | 内置 | costTracker.ts (10.5KB) |
| 可重建性 | 高（rollout JSONL） | 低（依赖 API） |
| 合规级审计 | 有基础 | 无 |

---

## 11. Agent Team 协调

### Codex (Rust)

**无 Team 概念**。Codex 只有 Subagent（codex_delegate.rs），没有持久化的团队管理、Worker 间通信、共享记忆等功能。子 Agent 通过 bounded channel 通信，任务完成即销毁。

### Claude Code (TypeScript)

**完整的 Agent Team 系统（25+ 文件）**。

```
Team 核心架构：

1. Team 管理（3 文件）：
   → TeamCreateTool (240行)：创建团队 + 生成 TeamFile + 注册 Session 清理
   → TeamDeleteTool (139行)：销毁团队 + 清理 Worktree + 检查活跃成员
   → teamHelpers.ts (683行)：TeamFile 读写 + 成员管理 + 权限模式 + 资源清理

2. 通信系统（2 文件）：
   → teammateMailbox.ts (1184行)：文件系统消息队列
     - 10+ 种结构化消息类型（idle / permission / shutdown / plan / task / mode）
     - 文件锁保护（proper-lockfile + 重试退避）
     - isStructuredProtocolMessage() 路由机制
   → SendMessageTool (917行)：发送消息工具
     - 支持定向、广播、UDS、Bridge

3. 身份与隔离（2 文件）：
   → teammateContext.ts (96行)：AsyncLocalStorage 隔离
     - TeammateContext: agentId, agentName, teamName, color, planModeRequired, parentSessionId, abortController
   → teammate.ts (292行)：身份解析优先级
     - AsyncLocalStorage > dynamicTeamContext > AppState.teamContext

4. 共享记忆（3 文件）：
   → teamMemPaths.ts (292行)：Team Memory 路径 + 两阶段安全验证
     - sanitizePathKey: null字节/URL编码/Unicode规范化/反斜杠/绝对路径
     - validateTeamMemWritePath: resolve + realpathDeepestExisting
     - isRealPathWithinTeamDir: symlink 逃逸检测
   → teamMemPrompts.ts (100行)：双层记忆提示词（private + team）
   → teamMemoryOps.ts (88行)：Team Memory 操作

5. UI（3+ 文件）：
   → TeamsDialog.tsx (715行)：团队管理界面
   → TeamStatus.tsx (80行)：团队状态
   → TeammateSpinnerLine/Tree：加载动画
```

| 维度 | Codex | Claude Code |
|---|---|---|
| Team 概念 | 无 | 25+ 文件完整实现 |
| 通信方式 | bounded channel | 文件系统 Mailbox (1184行) |
| 消息协议 | 无 | 10+ 种结构化类型 |
| 共享记忆 | 无 | Team Memory (双层) |
| 权限代理 | 父 Session 审批 | Mailbox 权限请求/响应 |
| Worker 隔离 | 进程级 | 进程级 + 线程级 (AsyncLocalStorage) |
| 成员状态 | 无 | isActive + mode 实时同步 |
| 资源清理 | 无 | Git Worktree + Session 注册 |

> 详见 [Agent Team 协调](../layer5/Agent-Team-协调.md)

---

## 总结对照表

| 主题 | Codex 优势 | Claude Code 优势 |
|---|---|---|
| 状态机 | 显式结构 + 可重建 | React 响应式 + 灵活 |
| 权限 | Policy 文件 + Granular | Classifier + 交互式审批 |
| 沙箱 | **跨平台生产级** | 无（依赖外部） |
| 工具调用 | MCP + 内置工具 | **43+ 内置工具** + 插件 |
| 压缩 | **客户端可控** + Hook | API 侧简单 |
| 记忆 | **两阶段管道** + 脱敏 | 简单 CLAUDE.md |
| Hooks | 10 事件 + 深度集成 | **25+ 事件** + 3 种类型 |
| 提示词 | 多模型适配 + 模板 | 动态组合 + CLAUDE.md |
| 多 Agent | 基础委派 | **Swarm + Coordinator + Task** |
| 审计 | **Rollout 追踪 + OTEL** | 基础 logEvent |
| Team | 无 | **25+ 文件完整实现** |
