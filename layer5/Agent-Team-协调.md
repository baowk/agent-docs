# Agent Team 协调：从 Subagent 到 Team 的演进

### 一、为什么需要 Agent Team？

前文（Subagent / 多 Agent 协调）讨论了四种多 Agent 架构——Subagent、Skills、Handoff、Router。但生产级 Agent 系统需要的不只是"调用子 Agent"：

```
Subagent 的局限：
  → 子 Agent 是无状态的——每次调用都是全新的，无法累积上下文
  → 子 Agent 之间不能直接通信——所有交互必须经过主 Agent
  → 子 Agent 生命周期短暂——任务完成即销毁，无法持久协作
  → 没有"团队"概念——无法管理一组 Agent 的共享状态和权限

Team 解决的问题：
  → 持久协作——多个 Agent 组成团队，在整个任务期间保持活跃
  → 直接通信——Agent 之间可以互发消息，不必经过中心节点
  → 共享状态——团队级别的记忆、权限、任务列表
  → 生命周期管理——创建、加入、离开、销毁团队
  → 权限代理——Worker 需要权限时可以请求 Team Leader 审批
```

```
Subagent vs Team 的核心区别：

Subagent（集中式）：
  主 Agent ──调用──→ 子 Agent A（无状态，用完即销毁）
  主 Agent ──调用──→ 子 Agent B（无状态，用完即销毁）
  所有通信经过主 Agent

Team（分布式）：
  Team Leader ←──mailbox──→ Worker A（有状态，持久活跃）
  Team Leader ←──mailbox──→ Worker B（有状态，持久活跃）
  Worker A ←──mailbox──→ Worker B（直接通信）
  共享 Team File + Task List + Team Memory
```

---

### 二、Team 的核心概念模型

#### 2.1 Team 的组成

```
Team（团队）：
  ├── TeamFile（团队配置文件）
  │   ├── name: 团队名称
  │   ├── description: 团队目的
  │   ├── createdAt: 创建时间
  │   ├── leadAgentId: Leader 的 Agent ID
  │   ├── leadSessionId: Leader 的 Session UUID（用于发现）
  │   ├── teamAllowedPaths: 团队共享的文件权限
  │   ├── hiddenPaneIds: 隐藏的 Pane ID
  │   └── members: 成员列表
  │       ├── agentId: "researcher@team-name"
  │       ├── name: "researcher"
  │       ├── agentType: 角色
  │       ├── model: 使用的模型
  │       ├── color: UI 颜色
  │       ├── isActive: 活跃/空闲
  │       ├── mode: 当前权限模式
  │       ├── tmuxPaneId: tmux Pane 标识
  │       ├── cwd: 工作目录
  │       ├── worktreePath: Git Worktree 路径
  │       ├── sessionId: Session UUID
  │       └── subscriptions: 订阅的消息类型
  ├── Task List（任务列表）
  ├── Mailboxes（邮箱系统）
  └── Team Memory（共享记忆）
```

#### 2.2 Agent ID 格式

```
Agent ID 格式：{agentName}@{teamName}
  例如：researcher@my-team
       test-runner@my-team
       team-lead@my-team

设计考量：
  → @ 分隔符——唯一且不会出现在 agentName 中（sanitizeAgentName 会替换 @）
  → team-lead 是保留名称——Leader 的 Agent ID 由 TeamCreate 确定
  → 确定性生成——同一 team + 同一 name = 同一 agentId

Agent ID 的用途：
  → 邮箱路由：inboxes/{agentName}.json
  → 权限标识：permission_request.agent_id
  → 审计追踪：ShutdownRequest.from / IdleNotification.from
  → UI 显示：颜色分配、Pane 标题
```

#### 2.3 两种 Teammate 运行模式

```
模式 1：tmux 模式（进程级隔离）
  → 每个 Teammate 在独立的 tmux/iTerm2 Pane 中运行
  → 独立的 Claude Code 进程
  → 通过 CLI 参数传递身份：--agent-id, --team-name, --agent-color
  → 通过文件系统通信：Mailbox + TeamFile
  → 优点：完全的进程隔离、可见的 Pane 界面
  → 缺点：需要 tmux/iTerm2 环境、资源开销大

模式 2：in-process 模式（线程级隔离）
  → 多个 Teammate 在同一进程中并发运行
  → 通过 AsyncLocalStorage 提供隔离的执行上下文
  → 通过内存队列通信（queuePendingMessage）
  → 优点：无需外部终端、轻量级
  → 缺点：共享进程资源、错误传播风险更高

身份解析优先级：
  1. AsyncLocalStorage（in-process Teammate）
  2. dynamicTeamContext（tmux Teammate 通过 CLI args）
  3. AppState.teamContext（Leader 自身）
```

---

### 三、Team 的生命周期

#### 3.1 创建 Team

```
TeamCreate 工具执行流程：

1. 检查是否已在 Team 中
   → 已在 Team → Error: "Already leading team X"
   → 不在 Team → 继续

2. 生成唯一 Team 名称
   → 提供的名称不存在 → 使用提供的名称
   → 提供的名称已存在 → generateWordSlug() 生成随机名称

3. 生成 Leader 的 Agent ID
   → formatAgentId(TEAM_LEAD_NAME, teamName)
   → 例如：team-lead@my-team

4. 创建 TeamFile
   → 写入 ~/.claude/teams/{team-name}/config.json
   → 包含 Leader 作为第一个 member

5. 创建 Task List
   → resetTaskList(sanitizedName)
   → 每个 Team 有独立的 Task 目录

6. 注册 Session 清理
   → registerTeamForSessionCleanup(teamName)
   → 确保进程退出时清理 Team 目录

7. 更新 AppState
   → teamContext: { teamName, teamFilePath, leadAgentId, teammates }

8. 记录分析事件
   → logEvent('tengu_team_created', { team_name, teammate_count, lead_agent_type, teammate_mode })
```

#### 3.2 加入 Team（Worker 角度）

```
Worker 加入 Team 的两种方式：

方式 1：tmux 模式
  → Leader 通过 AgentTool 启动新的 Claude Code 进程
  → 传递 CLI 参数：--agent-id, --team-name, --agent-color, --agent-type
  → 新进程启动后设置 dynamicTeamContext
  → initializeTeammateHooks() 注册 Stop Hook

方式 2：in-process 模式
  → Leader 通过 AgentTool 在同一进程内创建 Teammate
  → 创建 TeammateContext（包含 agentId, agentName, teamName, color, planModeRequired, parentSessionId, abortController）
  → runWithTeammateContext(context, fn) 在 AsyncLocalStorage 中执行
  → isInProcessTeammate() 返回 true

初始化流程（initializeTeammateHooks）：
  1. 读取 TeamFile → 获取 leadAgentId
  2. 应用 teamAllowedPaths → 将团队共享的文件权限注入 toolPermissionContext
  3. 注册 Stop Hook → Teammate 空闲时通知 Leader
     → setMemberActive(teamName, agentName, false)
     → writeToMailbox(leadAgentName, idleNotification)
```

#### 3.3 运行中的 Team

```
运行中 Team 的状态管理：

1. 成员活跃状态
   → setMemberActive(teamName, memberName, true/false)
   → isActive: true → Agent 正在处理任务
   → isActive: false → Agent 空闲，可接受新任务
   → TeamDelete 检查是否有活跃成员才允许清理

2. 权限模式
   → setMemberMode(teamName, memberName, mode)
   → Leader 可以通过 TeamsDialog 切换 Worker 的权限模式
   → syncTeammateMode() → Worker 主动同步自己的模式到 TeamFile

3. 隐藏/显示 Pane
   → addHiddenPaneId(teamName, paneId)
   → removeHiddenPaneId(teamName, paneId)
   → 管理大型 Swarm 中的 Pane 可见性

4. Team Discovery
   → getTeammateStatuses(teamName) → 读取 TeamFile 获取所有成员状态
   → TeamsDialog 组件每秒刷新（useInterval(() => setRefreshKey(k + 1), 1000)）
```

#### 3.4 销毁 Team

```
TeamDelete 工具执行流程：

1. 检查是否有活跃成员
   → 有活跃 Worker → Error: "Cannot cleanup team with N active member(s)"
   → 只有 Leader 或所有 Worker 空闲 → 继续

2. 清理 Team 目录
   → cleanupTeamDirectories(teamName)
     → 销毁所有 Git Worktrees（destroyWorktree）
     → 删除 Team 目录（~/.claude/teams/{team-name}/）
     → 删除 Task 目录（~/.claude/tasks/{taskListId}/）

3. 清理 Session 注册
   → unregisterTeamForSessionCleanup(teamName)
   → clearTeammateColors()
   → clearLeaderTeamName()

4. 清理 AppState
   → teamContext: undefined
   → inbox: { messages: [] }

5. 记录分析事件
   → logEvent('tengu_team_deleted', { team_name })
```

---

### 四、Mailbox 消息系统

#### 4.1 架构

```
Mailbox 是 Team 的通信核心——基于文件系统的消息队列

目录结构：
  ~/.claude/teams/{team-name}/
  ├── config.json              ← TeamFile
  ├── inboxes/
  │   ├── researcher.json      ← Worker A 的收件箱
  │   ├── test-runner.json     ← Worker B 的收件箱
  │   └── team-lead.json       ← Leader 的收件箱

消息格式（TeammateMessage）：
  {
    from: "researcher",        ← 发送者
    text: "{...}",             ← 消息内容（JSON 字符串）
    timestamp: "2024-...",     ← 时间戳
    read: false,               ← 是否已读
    color: "red",              ← 发送者颜色
    summary: "5-10 word..."    ← 消息摘要（UI 预览用）
  }
```

#### 4.2 并发安全

```
Mailbox 使用文件锁（proper-lockfile）确保并发安全：

写入流程（writeToMailbox）：
  1. ensureInboxDir() → 确保目录存在
  2. 创建收件箱文件（如果不存在）
  3. 获取文件锁（带重试：10次，5ms-100ms 退避）
  4. 重新读取消息（获取锁后必须重新读取——防止竞态）
  5. 追加新消息
  6. 写入文件
  7. 释放锁

读取流程（readMailbox）：
  1. 读取文件 → jsonParse → TeammateMessage[]
  2. ENOENT → 返回空数组

标记已读（markMessagesAsRead）：
  1. 获取文件锁
  2. 重新读取
  3. 标记所有未读消息为已读
  4. 写入文件
  5. 释放锁
```

#### 4.3 消息协议（10 种消息类型）

```
消息类型分为三层：

第一层：文本消息（自由格式）
  → SendMessage 工具发送
  → to: "researcher" → 定向消息
  → to: "*" → 广播消息
  → 普通文本会被 getTeammateMailboxAttachments 当作附件显示

第二层：结构化协议消息（10 种类型）
  这些消息由 useInboxPoller 路由到专用处理器，不作为 LLM 附件：

  1. idle_notification      → Worker → Leader：我空闲了
  2. permission_request     → Worker → Leader：我需要权限
  3. permission_response    → Leader → Worker：权限审批结果
  4. sandbox_permission_request  → Worker → Leader：沙箱网络权限请求
  5. sandbox_permission_response → Leader → Worker：沙箱权限结果
  6. shutdown_request       → Leader → Worker：请关闭
  7. shutdown_approved      → Worker → Leader：同意关闭
  8. shutdown_rejected      → Worker → Leader：拒绝关闭
  9. plan_approval_request  → Worker → Leader：计划审批请求
  10. plan_approval_response → Leader → Worker：计划审批结果

第三层：Team 管理消息
  → team_permission_update  → Leader → Worker：团队权限更新
  → mode_set_request        → Leader → Worker：切换权限模式
  → task_assignment         → Leader → Worker：任务分配

isStructuredProtocolMessage() 函数判断消息是否是结构化协议消息
  → 是 → 路由到专用处理器
  → 否 → 当作 LLM 附件显示
```

#### 4.4 关键消息流程

**空闲通知流程**：
```
Worker 完成任务 → Stop Hook 触发：
  1. setMemberActive(teamName, agentName, false) → 标记为空闲
  2. createIdleNotification(agentName, {
       idleReason: 'available',    ← 原因：空闲/中断/失败
       summary: getLastPeerDmSummary(messages),  ← 最后一条 DM 摘要
     })
  3. writeToMailbox(leadAgentName, notification) → 通知 Leader

IdleNotificationMessage 结构：
  {
    type: 'idle_notification',
    from: 'researcher',
    timestamp: '...',
    idleReason: 'available' | 'interrupted' | 'failed',
    summary: '[to test-runner] fixed the auth bug',
    completedTaskId: '...',
    completedStatus: 'resolved' | 'blocked' | 'failed',
    failureReason: '...'
  }
```

**权限请求流程**：
```
Worker 需要执行受限操作 → 发送权限请求：
  1. createPermissionRequestMessage({
       request_id: generateRequestId(),
       agent_id: getAgentId(),
       tool_name: 'Bash',
       tool_use_id: '...',
       description: '...',
       input: { command: 'npm test' },
       permission_suggestions: [...]
     })
  2. writeToMailbox(leadAgentName, request)

Leader 收到请求 → 处理：
  3. useSwarmPermissionPoller 检测到新消息
  4. handleSwarmWorkerPermission() 处理
  5. 用户审批/拒绝
  6. createPermissionResponseMessage({ request_id, subtype, ... })
  7. writeToMailbox(workerName, response)

Worker 收到响应 → 执行或拒绝
```

**关闭流程**：
```
Leader 想要关闭 Worker：
  1. sendShutdownRequestToMailbox(workerName, teamName, reason?)
  2. writeToMailbox(workerName, shutdownRequest)

Worker 收到关闭请求：
  3. 选项 A：同意 → createShutdownApprovedMessage() → writeToMailbox(leaderName)
  4. 选项 B：拒绝 → createShutdownRejectedMessage({ reason }) → writeToMailbox(leaderName)

Leader 收到批准：
  5. removeTeammateFromTeamFile(teamName, { name: workerName })
  6. 清理 Worker 的 Pane 和 Worktree
```

---

### 五、Team Memory（共享记忆）

#### 5.1 双层记忆架构

```
Claude Code 的记忆系统分为两层：

Private Memory（个人记忆）：
  → 路径：~/.claude/projects/{project}/memory/
  → 作用域：当前用户 + 当前项目
  → 跨会话持久化
  → 其他人不可见

Team Memory（团队记忆）：
  → 路径：~/.claude/projects/{project}/memory/team/
  → 作用域：整个团队 + 当前项目
  → 团队成员共享
  → 会话开始时同步

两级记忆的区别：
  → private: memories between you and the current user
  → team: memories shared with all users in this project directory
  → team memories 在每次会话开始时同步
  → 禁止在 team memory 中保存敏感数据（API keys、用户凭证）
```

#### 5.2 安全性

```
Team Memory 的安全措施（PSR M22186/M22187）：

1. 路径遍历防护
   → sanitizePathKey()：拒绝 null 字节、URL 编码遍历、Unicode 规范化攻击、反斜杠、绝对路径
   → validateTeamMemWritePath()：两阶段验证
     Phase 1: path.resolve() + startsWith 检查（快速拒绝）
     Phase 2: realpathDeepestExisting() + isRealPathWithinTeamDir()（symlink 检测）

2. Symlink 逃逸检测
   → realpathDeepestExisting()：解析最深现有祖先的符号链接
   → lstat() 区分：dangling symlink（攻击向量）vs 真正不存在的路径
   → ELOOP → Symlink 循环检测
   → fail closed：无法验证时返回 false

3. 写入验证
   → validateTeamMemKey(relativeKey)：先 sanitize，再 resolve，再 realpath
   → 确保写入路径的"真实位置"在 team 目录内

4. 前缀攻击防护
   → teamDir 末尾有分隔符，防止 "/foo/team-evil" 匹配 "/foo/team/"
```

#### 5.3 记忆类型系统

```
四种记忆类型（Closed Taxonomy）：

1. user —— 用户的偏好和习惯
   → scope: private（存入个人目录）

2. feedback —— 用户对 Agent 行为的反馈
   → scope: private（存入个人目录）

3. project —— 项目相关的技术知识
   → scope: team（存入团队目录，所有成员共享）

4. reference —— 常用参考信息
   → scope: private 或 team（取决于内容）
```

---

### 六、Team 的权限模型

#### 6.1 三层权限控制

```
Team 的权限控制比单 Agent 更复杂——需要协调多个 Agent 的权限

第一层：Team Leader 控制
  → Leader 决定 Worker 的初始权限模式
  → Leader 可以通过 TeamsDialog 实时切换 Worker 的权限模式
  → Leader 通过 mode_set_request 消息通知 Worker

第二层：Worker 权限请求
  → Worker 遇到受限操作 → 通过 Mailbox 请求 Leader 审批
  → permission_request / permission_response 协议
  → sandbox_permission_request / sandbox_permission_response 协议

第三层：团队共享权限
  → teamAllowedPaths：Leader 设定的团队共享路径
  → Worker 加入时自动应用：applyPermissionUpdate(addRules, ...)
  → team_permission_update：Leader 广播权限更新给所有 Worker
```

#### 6.2 Plan Mode 强制

```
planModeRequired 标志：

  → Worker 加入 Team 时携带 planModeRequired: boolean
  → 如果为 true → Worker 必须先制定计划、获得 Leader 批准后才能写代码
  → plan_approval_request / plan_approval_response 消息协议
  → 防止 Worker 在未经审查的情况下直接修改代码

适用场景：
  → 高风险操作（生产环境修改）
  → 新加入的 Worker（还不确定其能力）
  → 复杂任务（需要先审查方案再执行）
```

#### 6.3 权限模式切换

```
Leader 可以切换 Worker 的权限模式：
  → TeamsDialog UI：选择 Worker → cycleTeammateMode
  → setMemberMode(teamName, memberName, newMode) → 写入 TeamFile
  → createModeSetRequestMessage({ mode, from }) → 发送 Mailbox 消息
  → Worker 收到 → 更新自己的 toolPermissionContext

支持批量模式切换：
  → setMultipleMemberModes(teamName, [{ memberName, mode }])
  → 原子操作——避免部分更新导致的竞态条件

Worker 主动同步：
  → syncTeammateMode(mode) → Worker 切换模式后主动同步到 TeamFile
  → 确保 Leader 能看到 Worker 的最新权限状态
```

---

### 七、Team 的 UI 与可见性

#### 7.1 颜色系统

```
8 种 Agent 颜色（Round-Robin 分配）：
  red, blue, green, yellow, purple, orange, pink, cyan

分配逻辑：
  → assignTeammateColor(teammateId)
  → 如果已分配 → 返回已有颜色
  → 如果未分配 → 从 AGENT_COLORS 数组中按序分配
  → Team 销毁时 clearTeammateColors() 重置

颜色用途：
  → UI 显示：TeammateSpinnerLine、TeammateSpinnerTree
  → 消息标记：TeammateMessage.color
  → Pane 标题：tmux/iTerm2 的 Pane 标题着色
  → 日志追踪：日志中的 Agent 颜色标识
```

#### 7.2 Swarm 视图

```
Swarm 视图（tmux/iTerm2）：

tmux 模式：
  → Leader 在左侧（30%）
  → Worker 在右侧（70%）
  → enablePaneBorderStatus() 显示 Pane 标题
  → 可以隐藏/显示 Pane（hiddenPaneIds）

iTerm2 模式：
  → 使用 iTerm2 原生分屏
  → 需要安装 it2 CLI 工具

自动检测后端：
  → isInsideTmux() → TmuxBackend
  → hasIT2CLI() → ITermBackend
  → 都没有 → TmuxBackend + 外部 claude-swarm session
```

#### 7.3 TeamsDialog

```
TeamsDialog（715行）—— Team 管理 UI：

两层 Dialog：
  Level 1: TeammateList → 显示所有成员和状态
  Level 2: TeammateDetail → 单个成员的详细操作

支持的操作：
  → 查看成员状态（running / idle）
  → 切换权限模式（cycleTeammateMode）
  → 发送关闭请求（sendShutdownRequestToMailbox）
  → 隐藏/显示 Pane
  → 批量模式切换

每秒刷新：
  → useInterval(() => setRefreshKey(k + 1), 1000)
  → 读取 TeamFile 获取最新状态
```

---

### 八、Team 与 Subagent 的关系

```
Agent Team 是 Subagent 模式的升级版：

                ┌─────────────┐
                │   Subagent   │ ← 无状态、短暂、集中控制
                └──────┬──────┘
                       │ 演进
                       ▼
                ┌─────────────┐
                │  Agent Team  │ ← 有状态、持久、分布式协调
                └─────────────┘

关键演进：
  1. 通信模型：主 Agent → Worker 的单向调用 → 双向 Mailbox 消息
  2. 状态管理：无状态 → TeamFile + isActive + mode
  3. 生命周期：任务完成即销毁 → 持久活跃直到 Team 解散
  4. 权限模型：继承父 Agent 权限 → 独立权限模式 + 请求/审批协议
  5. 共享知识：无 → Team Memory（共享记忆目录）
  6. 任务管理：无 → 6 个 Task 工具 + TaskListWatcher

但 Team 仍然遵循 Subagent 的核心原则：
  → 权限只减不增：Worker 的权限不能超过 Leader
  → 上下文隔离：每个 Worker 有独立的 context window
  → 爆炸半径控制：Worker 出错不影响其他 Worker
  → 审批路由：Worker 的权限请求必须经过 Leader
```

---

### 九、常见陷阱

#### 陷阱 1：Mailbox 竞态条件

```
错误：多个 Agent 同时写入同一个 Mailbox 不加锁
  → 消息丢失——后写者覆盖先写者的内容
  → 消息损坏——部分写入交叉

正确：使用文件锁（proper-lockfile）
  → 获取锁 → 重新读取 → 追加 → 写入 → 释放锁
  → 重试退避：10 次，5ms-100ms
  → finally 块确保锁释放
```

#### 陷阱 2：Team Memory 路径遍历

```
错误：直接用 Agent 提供的路径写入 Team Memory
  → "../../../etc/passwd" → 路径遍历攻击
  → symlink → 写入 Team 目录外的文件

正确：两阶段验证
  → Phase 1: sanitizePathKey() + resolve() + startsWith()
  → Phase 2: realpathDeepestExisting() + isRealPathWithinTeamDir()
  → fail closed：无法验证时拒绝写入
```

#### 陷阱 3：Worker 权限提升

```
错误：Worker 可以自行切换到更高权限模式
  → Worker 被注入攻击 → 自行切换到 bypass 模式 → 完全控制

正确：权限模式由 Leader 控制
  → mode_set_request 从 Leader 发出
  → Worker 不能自行提升权限
  → planModeRequired 强制审查
```

#### 陷阱 4：Team 资源泄漏

```
错误：创建 Team 后不清理
  → Team 目录、Git Worktree、tmux Pane 永远存在
  → 磁盘空间持续增长

正确：注册 Session 清理
  → registerTeamForSessionCleanup(teamName)
  → cleanupSessionTeams() 在进程退出时调用
  → TeamDelete 显式清理
  → killOrphanedTeammatePanes() 处理 SIGINT/SIGTERM 场景
```

#### 陷阱 5：Worker 间直接通信的可见性

```
错误：Worker 发送消息但 Leader 不知道
  → Leader 无法追踪 Worker 之间的协作
  → 可能导致重复工作或冲突

正确：广播消息（to: "*"） sparingly 使用
  → 定向消息（to: "researcher"）是最常见的通信方式
  → Leader 通过 IdleNotification.summary 获取 Worker 最后的通信摘要
  → getLastPeerDmSummary() 提取最后一条定向消息的摘要
```

---

### 十、生产级实现参考

以下内容来自 Claude Code (TypeScript) 的真实源码。Codex CLI (Rust) 目前没有 Agent Team 概念——只有 Subagent（codex_delegate.rs）。

#### 10.1 Claude Code 的 Agent Team 实现

**核心文件清单（25+ 文件）**：

```
Team 管理：
  src/tools/TeamCreateTool/TeamCreateTool.ts (240行)  → 创建团队
  src/tools/TeamDeleteTool/TeamDeleteTool.ts (139行)  → 销毁团队
  src/utils/swarm/teamHelpers.ts (683行)              → 团队配置管理
  src/utils/teamDiscovery.ts (81行)                   → 团队发现
  src/utils/swarm/constants.ts                        → TEAM_LEAD_NAME 等常量

通信系统：
  src/utils/teammateMailbox.ts (1184行)               → 邮箱消息系统
  src/tools/SendMessageTool/SendMessageTool.ts (917行)→ 发送消息工具

身份与上下文：
  src/utils/teammate.ts (292行)                       → 身份解析
  src/utils/teammateContext.ts (96行)                  → AsyncLocalStorage 上下文

初始化与生命周期：
  src/utils/swarm/teammateInit.ts (129行)             → Worker 初始化
  src/utils/swarm/teammateLayoutManager.ts (107行)    → Pane 和颜色管理
  src/utils/swarm/teammateModeSnapshot.ts (87行)      → 模式快照

记忆系统：
  src/memdir/teamMemPaths.ts (292行)                  → Team Memory 路径与安全
  src/memdir/teamMemPrompts.ts (100行)                → Team Memory 提示词
  src/utils/teamMemoryOps.ts (88行)                   → Team Memory 操作

UI：
  src/components/teams/TeamsDialog.tsx (715行)        → 团队管理界面
  src/components/teams/TeamStatus.tsx (80行)          → 团队状态组件
  src/components/Spinner/TeammateSpinner*.tsx         → Worker 加载动画
  src/components/TeammateViewHeader.tsx (82行)        → Worker 视图头部
```

#### 10.2 关键实现细节

**TeamFile 持久化**：
```
TeamFile 存储：~/.claude/teams/{sanitized-team-name}/config.json

TeamFile 结构（TypeScript 类型）：
  type TeamFile = {
    name: string
    description?: string
    createdAt: number
    leadAgentId: string
    leadSessionId?: string         → Session UUID（用于发现）
    hiddenPaneIds?: string[]       → 隐藏的 Pane ID
    teamAllowedPaths?: TeamAllowedPath[]  → 团队共享路径权限
    members: Array<{
      agentId: string              → "researcher@my-team"
      name: string                 → "researcher"
      agentType?: string           → 角色类型
      model?: string               → 使用的模型
      prompt?: string              → 自定义提示词
      color?: string               → UI 颜色
      planModeRequired?: boolean   → 是否强制计划模式
      joinedAt: number             → 加入时间
      tmuxPaneId: string           → tmux Pane 标识
      cwd: string                  → 工作目录
      worktreePath?: string        → Git Worktree 路径
      sessionId?: string           → Session UUID
      subscriptions: string[]      → 订阅的消息类型
      backendType?: BackendType    → tmux/iTerm2/in-process
      isActive?: boolean           → 活跃/空闲
      mode?: PermissionMode        → 当前权限模式
    }>
  }

读写模式：
  → 同步读取（readTeamFile）：用于 React 渲染路径
  → 异步读取（readTeamFileAsync）：用于工具处理器
  → 异步写入（writeTeamFileAsync）：用于工具处理器
  → 成员变更：读-改-写模式（非原子，但文件锁保护 Mailbox）
```

**Mailbox 消息系统**：
```
1184 行 teammateMailbox.ts 的关键设计：

1. 文件锁保护：
   → proper-lockfile 库
   → lockFilePath: `${inboxPath}.lock`
   → 重试：10 次，5ms-100ms 退避
   → 获取锁后必须重新读取（防止竞态）

2. 10 种结构化消息类型：
   idle_notification / permission_request / permission_response
   sandbox_permission_request / sandbox_permission_response
   shutdown_request / shutdown_approved / shutdown_rejected
   plan_approval_request / plan_approval_response
   team_permission_update / mode_set_request / task_assignment

3. 消息路由：
   isStructuredProtocolMessage() 判断消息类型
   → 结构化 → useInboxPoller 路由到专用处理器
   → 非结构化 → getTeammateMailboxAttachments 当作 LLM 附件

4. 消息生命周期：
   写入 → 未读 → 读取后标记已读 → 清理
   markMessageAsReadByPredicate() → 按条件标记已读
   clearMailbox() → 清空收件箱
```

**AsyncLocalStorage 隔离**：
```
teammateContext.ts 的设计：

  const teammateContextStorage = new AsyncLocalStorage<TeammateContext>()

  TeammateContext = {
    agentId, agentName, teamName, color,
    planModeRequired, parentSessionId,
    isInProcess: true,
    abortController: AbortController  → 独立的生命周期控制
  }

  → runWithTeammateContext(context, fn)
  → getTeammateContext() → TeammateContext | undefined
  → isInProcessTeammate() → boolean

身份解析优先级：
  1. teammateContextStorage（in-process）
  2. dynamicTeamContext（tmux via CLI args）
  3. AppState.teamContext（Leader）
```

#### 10.3 对照与启示

| 维度 | Codex | Claude Code |
|---|---|---|
| Team 概念 | **无**（只有 Subagent） | **完整实现**（25+ 文件） |
| 通信方式 | bounded channel | **文件系统 Mailbox**（1184行） |
| 消息协议 | 无 | **10+ 种结构化消息类型** |
| 共享记忆 | 无 | **Team Memory**（双层：private + team） |
| 权限代理 | 父 Session 审批 | **Mailbox 权限请求/响应协议** |
| 成员状态 | 无 | **isActive + mode**（实时同步） |
| 生命周期 | Task 完成即销毁 | **Team 级别创建/销毁** |
| UI | 无 | **TeamsDialog**（715行） |
| Worker 隔离 | 进程级 | **进程级 + 线程级**（AsyncLocalStorage） |
| 资源清理 | 无 | **Git Worktree + Session 清理注册** |

**关键启示**：
1. **生产级多 Agent 系统必须从 Subagent 演进到 Team**——Subagent 是无状态的短期调用，Team 是有状态的长期协作；两者互补而非替代
2. **文件系统 Mailbox 是最简可行的 Agent 间通信方案**——不需要额外基础设施，利用文件锁保证并发安全，但性能受限于磁盘 I/O
3. **AsyncLocalStorage 是同一进程内多 Agent 隔离的关键**——比启动多进程轻量得多，但需要小心共享状态（AbortController 必须独立）
4. **Team Memory 的安全性是底线**——路径遍历、symlink 逃逸、敏感数据泄漏是真实攻击向量；两阶段验证（resolve + realpath）是必要措施
5. **10 种消息类型构成完整的 Agent 协议**——从空闲通知到权限请求到关闭握手，每种消息都有明确的发送方、接收方和处理逻辑

> 完整对照见 [源码实现对照文档](../reference/源码实现对照-Claude-Code-vs-Codex.md)
> 前置知识见 [Subagent / 多 Agent 协调](./Subagent-多Agent协调.md)

---

### 十一、推荐阅读与资源

| 顺序 | 资源 | 重点 |
|---|---|---|
| 1 | Claude Code TeamCreateTool 源码 | 生产级 Team 创建流程 |
| 2 | Claude Code teammateMailbox.ts 源码 | 文件系统消息队列的实现 |
| 3 | Claude Code teammateContext.ts 源码 | AsyncLocalStorage 多 Agent 隔离 |
| 4 | Claude Code teamMemPaths.ts 源码 | Team Memory 的安全防护 |
| 5 | Actor Model (Hewitt, 1973) | Mailbox 模式的理论基础 |
| 6 | CSP (Communicating Sequential Processes) | 通道通信的数学模型 |

---

### 十二、三句话总结

1. **Agent Team 是 Subagent 的演进——从无状态短期调用到有状态长期协作，核心是 TeamFile（配置持久化）+ Mailbox（异步消息）+ Team Memory（共享知识）三件套**
2. **Mailbox 是 Team 的通信心脏——10 种结构化消息类型覆盖了空闲通知、权限请求/审批、关闭握手、计划审批等全部协作场景，文件锁保证并发安全**
3. **安全性是 Team 的底线——Worker 权限由 Leader 控制、Team Memory 有两阶段路径验证、资源清理有 Session 注册机制，任何一环缺失都会导致真实的安全漏洞**
