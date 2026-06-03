# Subagent / 多 Agent 协调：委派模型

### 一、为什么 Agent 必须理解多 Agent 协调？

单个 Agent 的能力有上限——**context window 有限、工具太多会混乱、长任务会漂移**：

```
单 Agent 的极限：
  → 50 个工具 → 工具选择准确率下降
  → 100 轮对话 → context 溢出或性能下降
  → 复杂任务 → 目标漂移（Layer 4 失败模式）
  → 一个 Agent 出错 → 整个任务失败

多 Agent 的优势：
  → 每个 Agent 专注一个领域 → 工具少、准确率高
  → 每个 Agent 有独立 context → 不溢出
  → 子 Agent 出错 → 爆炸半径（blast radius）受限于 capability
  → 并行执行 → 速度更快

Anthropic 的研究数据：
  → 多 Agent（Opus 主 + Sonnet 子）比单 Agent Opus 强 90.2%
  → 分布式 context + 并行推理 = 单 Agent 无法达到的效果
```

---

### 二、五种多 Agent 架构模式

#### 2.1 总览

| 模式 | 协调方式 | 状态管理 | 并行 | 适用场景 |
|---|---|---|---|---|
| **Subagent** | 主 Agent 调用子 Agent | 主 Agent 持有状态，子 Agent 无状态 | ✅ | 多领域 + 集中控制 |
| **Team** | Leader + Worker + Mailbox | TeamFile 持久化，Worker 有状态 | ✅ | 持久协作 + 共享状态 |
| **Skills** | 单 Agent 按需加载技能 | 单 Agent 状态，技能上下文累积 | ⚠️ | 多专业化 + 轻量组合 |
| **Handoff** | Agent 之间转交控制 | 状态随转交传递 | ❌ | 多阶段流程 + 用户交互 |
| **Router** | 路由器分发 + 合成 | 无状态 | ✅ | 多垂直领域 + 并行查询 |

> **Team 模式**是 Subagent 的演进版——从无状态短期调用升级到有状态长期协作，详见 [Agent Team 协调](./Agent-Team-协调.md)。

#### 2.2 Subagent：集中式编排

```
主 Agent（Supervisor）
  ├── 子 Agent A（日历专家）    ← 调用 bash 工具
  ├── 子 Agent B（邮件专家）    ← 调用 read/write 工具
  └── 子 Agent C（研究专家）    ← 调用 search 工具

关键特性：
  1. 主 Agent 持有完整对话上下文
  2. 子 Agent 是无状态的——每次调用都是全新的
  3. 子 Agent 不直接与用户交互
  4. 结果必须回流主 Agent

优点：
  → 集中控制——主 Agent 决定一切
  → 上下文隔离——子 Agent 的 context 不污染主 Agent
  → 并行执行——多个子 Agent 可以同时跑

缺点：
  → 额外一次 LLM 调用（结果回流主 Agent）
  → 延迟 + token 成本
```

#### 2.3 Team：有状态的持久协作

```
Team Leader（协调者）
  ├── Worker A（研究员）    ← 有状态，持久活跃
  │   └── Mailbox ← 接收/发送消息
  ├── Worker B（测试员）    ← 有状态，持久活跃
  │   └── Mailbox ← 接收/发送消息
  └── Worker C（开发者）    ← 有状态，持久活跃
      └── Mailbox ← 接收/发送消息

关键特性：
  1. Worker 是有状态的——可以累积上下文
  2. Worker 之间可以直接通信——通过 Mailbox
  3. 共享 TeamFile + Task List + Team Memory
  4. Worker 有独立的权限模式——由 Leader 控制

与 Subagent 的区别：
  → Subagent 是无状态的短暂调用
  → Team 是有状态的持久协作
  → Subagent 不能直接通信
  → Team Worker 通过 Mailbox 通信
  → 详见 [Agent Team 协调](./Agent-Team-协调.md)
```

#### 2.4 Skills：渐进式披露

```
单 Agent + 按需加载技能

启动时：
  Agent 只知道技能名称和描述
  → skills: [sql_assistant, code_reviewer, doc_writer]

按需加载：
  用户问 SQL 问题 → 加载 sql_assistant 的完整 prompt + 工具

三级上下文：
  Level 1: 技能名称 + 一行描述（始终在 context 中）
  Level 2: 技能的完整 prompt + 工具定义（按需加载）
  Level 3: 技能内的详细文档（深入时加载）

优点：
  → 轻量——不需要多个 Agent 实例
  → 用户始终与同一个 Agent 交互
  → 团队可以独立维护不同技能

缺点：
  → 加载的技能上下文累积 → token 膨胀
  → 不如子 Agent 的上下文隔离
```

#### 2.5 Handoff：状态驱动转交

```
Agent A（收集信息）→ Handoff → Agent B（处理请求）→ Handoff → Agent C（确认完成）

关键特性：
  1. 控制权在 Agent 之间转移
  2. 状态随转交传递（对话历史 + 收集的信息）
  3. 每个 Agent 可以直接与用户交互
  4. 顺序约束——下一步的能力依赖前一步完成

适用场景：
  → 客户支持流程（收集→诊断→解决→确认）
  → 多阶段审批
  → 需要用户逐步交互的流程

缺点：
  → 有状态——需要小心管理状态
  → 不支持并行
```

#### 2.6 Router：并行分发 + 合成

```
Router
  ├── Agent A（搜索数据库1）──┐
  ├── Agent B（搜索数据库2）──┼── 合成结果 → 返回用户
  └── Agent C（搜索数据库3）──┘

关键特性：
  1. Router 分解查询 → 分发到多个专业 Agent
  2. 多个 Agent 并行执行
  3. Router 合成结果
  4. 无状态——每个请求独立处理

适用场景：
  → 多垂直领域知识库
  → 需要跨多个数据源查询并合成
  → 企业级搜索

缺点：
  → 无状态 → 不适合需要对话历史的场景
  → 合成质量依赖 Router 能力
```

---

### 三、Snapshot 继承

#### 3.1 什么是 Snapshot？

```
当主 Agent 启动子 Agent 时，需要传递上下文——
Snapshot 就是子 Agent 启动时的"初始状态"

Snapshot 包含：
  1. 任务描述（子 Agent 要做什么）
  2. 相关上下文（主 Agent 的摘要、关键约束）
  3. Capability（子 Agent 的权限——从主 Agent 派生）
  4. 工具定义（子 Agent 可用的工具）
```

#### 3.2 Snapshot 的继承规则

```
规则 1：上下文只减不增
  主 Agent 的完整 context → 子 Agent 只拿到相关部分
  → 避免 context 溢出
  → 避免信息泄露

规则 2：权限只减不增
  主 Agent 的 Capability → 子 Agent 只拿到派生的受限 Capability
  → Layer 5 Capability 公理：不可提升

规则 3：工具只减不增
  主 Agent 可用的工具 → 子 Agent 只拿到任务相关的工具
  → 减少工具选择错误
  → 减少攻击面

规则 4：返回值只取摘要
  子 Agent 的完整输出 → 主 Agent 只拿摘要
  → 避免 context 膨胀
  → 子 Agent 的 context 不回流主 Agent
```

#### 3.3 Rust 实现

```rust
/// 子 Agent 的 Snapshot——启动时的初始状态
pub struct SubAgentSnapshot {
    /// 子 Agent 的 run_id
    pub run_id: String,
    /// 任务描述
    pub task: String,
    /// 从主 Agent 继承的上下文摘要
    pub context_summary: String,
    /// 从主 Agent 派生的受限 Capability
    pub capability: Capability,
    /// 可用工具（只包含任务相关的）
    pub tools: Vec<ToolDefinition>,
    /// 父 Agent 的 run_id（用于审计追踪）
    pub parent_run_id: String,
}

/// 创建子 Agent 的 Snapshot
pub fn create_snapshot(
    parent_run: &AgentRun,
    task: &str,
    tool_filter: &[&str],
) -> SubAgentSnapshot {
    // 1. 上下文摘要——只包含相关部分
    let context_summary = summarize_relevant_context(
        &parent_run.conversation_history,
        task,
    );

    // 2. 派生受限 Capability
    let capability = parent_run.capability_manager
        .create_subagent_capability(
            tool_filter,
            &parent_run.allowed_paths,
            Provenance::Derived {
                from: parent_run.run_id.clone(),
                restriction: format!("subagent-for-{}", task),
            },
        );

    // 3. 过滤工具
    let tools: Vec<_> = parent_run.tools.iter()
        .filter(|t| tool_filter.contains(&t.name.as_str()))
        .cloned()
        .collect();

    SubAgentSnapshot {
        run_id: format!("sub-{}-{}", parent_run.run_id, uuid::Uuid::new_v4()),
        task: task.to_string(),
        context_summary,
        capability,
        tools,
        parent_run_id: parent_run.run_id.clone(),
    }
}
```

---

### 四、Blast Radius（爆炸半径）

#### 4.1 什么是 Blast Radius？

```
Blast Radius = 一个 Agent 出错时的影响范围

单 Agent 的 Blast Radius：
  → Agent 出错 → 整个任务失败
  → 无法隔离错误
  → 全有或全无

多 Agent 的 Blast Radius：
  → 子 Agent 出错 → 只影响该子任务
  → 主 Agent 可以：重试、换策略、降级
  → 其他子 Agent 不受影响

Blast Radius 的三层控制：
  1. Capability 限制——子 Agent 只能操作授权的资源
  2. 沙箱隔离——子 Agent 的操作被 OS 层限制
  3. 结果验证——子 Agent 的返回值经过验证才使用
```

#### 4.2 Blast Radius 设计原则

```
原则 1：最小权限委派
  → 子 Agent 只获得完成任务所需的最小 Capability
  → 只读任务 → 只给 Read 权限
  → 不需要网络 → 不给 Network 权限

原则 2：单向数据流
  → 主 Agent → 子 Agent：只传摘要和任务描述
  → 子 Agent → 主 Agent：只传结果摘要
  → 不共享完整 context → 不会互相污染

原则 3：独立生命周期
  → 子 Agent 有独立的超时
  → 子 Agent 超时不影响主 Agent
  → 主 Agent 可以取消子 Agent

原则 4：错误不传播
  → 子 Agent 出错 → 返回 Error 给主 Agent
  → 主 Agent 决定如何处理（重试 / 降级 / 放弃）
  → 错误不会级联到其他子 Agent
```

#### 4.3 Blast Radius 的量化

```rust
/// 子 Agent 的 Blast Radius 评估
pub struct BlastRadiusAssessment {
    /// 可访问的文件路径
    pub accessible_paths: Vec<PathBuf>,
    /// 可使用的工具
    pub accessible_tools: Vec<String>,
    /// 是否有网络权限
    pub has_network: bool,
    /// 最大执行时间
    pub max_duration: Duration,
    /// 最大 token 预算
    pub max_tokens: u32,
    /// 是否可派生子 Agent
    pub can_spawn_subagents: bool,
}

impl BlastRadiusAssessment {
    /// 风险评级
    pub fn risk_level(&self) -> RiskLevel {
        let mut score = 0;

        // 文件访问范围
        if self.accessible_paths.len() > 3 { score += 2; }
        else if !self.accessible_paths.is_empty() { score += 1; }

        // 危险工具
        let dangerous = ["bash", "write", "delete", "exec"];
        if self.accessible_tools.iter().any(|t| dangerous.contains(&t.as_str())) {
            score += 3;
        }

        // 网络权限
        if self.has_network { score += 2; }

        // 可派生子 Agent
        if self.can_spawn_subagents { score += 2; }

        match score {
            0..=2 => RiskLevel::Low,
            3..=5 => RiskLevel::Medium,
            _ => RiskLevel::High,
        }
    }
}

pub enum RiskLevel {
    Low,     // 只读，无危险工具
    Medium,  // 有限写权限，无网络
    High,    // bash/网络/可派生子 Agent
}
```

---

### 五、编排模式

#### 5.1 顺序编排

```
主 Agent → 子 Agent A → 结果 → 子 Agent B → 结果 → 子 Agent C

适用：步骤之间有依赖
  A 的输出是 B 的输入

注意：
  → 每步都可能失败 → 需要错误处理
  → 总延迟 = 所有步骤之和
```

#### 5.2 并行扇出

```
主 Agent ┬→ 子 Agent A ─┐
         ├→ 子 Agent B ─┼→ 合成结果
         └→ 子 Agent C ─┘

适用：步骤之间无依赖
  A、B、C 可以同时执行

注意：
  → 需要"等待所有完成"的逻辑
  → 部分失败 → 需要降级策略
  → 总延迟 = max(A, B, C)
```

#### 5.3 并行扇出 + 顺序合成

```
主 Agent ┬→ 子 Agent A（搜索）─┐
         ├→ 子 Agent B（搜索）─┼→ 子 Agent D（合成）→ 结果
         └→ 子 Agent C（搜索）─┘

适用：先并行收集，再顺序合成
  搜索阶段并行，合成阶段串行

Anthropic 的研究系统就用这个模式：
  → 并行搜索多个来源
  → 合成为统一报告
```

#### 5.4 Rust 实现

```rust
/// 并行扇出编排
pub async fn fan_out<T: Send + 'static>(
    parent: &AgentRun,
    tasks: Vec<(String, SubAgentTask)>,
) -> Vec<Result<T>> {
    let mut handles = Vec::new();

    for (name, task) in tasks {
        let snapshot = create_snapshot(parent, &name, &task.tool_filter());
        let handle = tokio::spawn(async move {
            let sub_agent = SubAgent::new(snapshot);
            sub_agent.execute::<T>(task).await
        });
        handles.push(handle);
    }

    // 等待所有完成
    let mut results = Vec::new();
    for handle in handles {
        match handle.await {
            Ok(result) => results.push(result),
            Err(e) => results.push(Err(anyhow!("SubAgent panicked: {}", e))),
        }
    }

    results
}
```

---

### 六、子 Agent 的返回值合约

```
子 Agent 不能把完整 context 返回给主 Agent——
必须按"合约"返回结构化的摘要

返回值合约：
  1. status: Success / PartialSuccess / Failure
  2. summary: 结果的一句话摘要
  3. data: 结构化结果数据
  4. artifacts: 创建的文件/修改的路径列表
  5. errors: 遇到的错误列表
  6. tokens_used: 消耗的 token 数

注意：
  → 不返回完整对话历史（太长）
  → 不返回中间推理步骤（通常不需要）
  → 只返回主 Agent 需要的信息
```

```rust
/// 子 Agent 的返回值合约
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct SubAgentResult {
    pub status: SubAgentStatus,
    pub summary: String,
    pub data: serde_json::Value,
    pub artifacts: Vec<Artifact>,
    pub errors: Vec<String>,
    pub tokens_used: u32,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub enum SubAgentStatus {
    Success,
    PartialSuccess,
    Failure,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct Artifact {
    pub path: PathBuf,
    pub operation: ArtifactOp,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub enum ArtifactOp {
    Created,
    Modified,
    Read,
}
```

---

### 七、常见陷阱

#### 陷阱 1：子 Agent 共享完整 context

```
错误：把主 Agent 的完整对话历史传给子 Agent
  → 子 Agent 的 context 立刻很大
  → 50 轮对话 → 100K tokens → 子 Agent 还没开始就快溢出了

正确：只传相关摘要
  → 任务描述 + 关键约束 + 相关上下文摘要
  → 通常 1K-3K tokens 足够
```

#### 陷阱 2：子 Agent 返回完整输出

```
错误：子 Agent 返回 10000 行的工具输出
  → 主 Agent 的 context 立刻膨胀

正确：子 Agent 返回摘要
  → "找到了 3 个相关文件：main.rs, lib.rs, test.rs"
  → 主 Agent 按需再读取具体文件
```

#### 陷阱 3：没有超时和取消

```
错误：子 Agent 可能无限运行
  → 循环、卡死、LLM 超时

正确：每个子 Agent 有独立的超时
  → 子 Agent 超时 → 主 Agent 收到 Timeout
  → 主 Agent 决定重试或放弃
  → CancellationToken 传播到子 Agent
```

#### 陷阱 4：爆炸半径不受控

```
错误：子 Agent 和主 Agent 共享 Capability
  → 子 Agent 能做主 Agent 能做的一切
  → 子 Agent 被注入攻击 → 全局影响

正确：每个子 Agent 有独立的受限 Capability
  → 最小权限委派
  → can_delegate: false → 不能再派生
  → 沙箱隔离
```

---

### 八、自测题

1. **五种多 Agent 架构模式是什么？各自适用场景？**
   - → Subagent（多领域集中控制）、Team（持久协作+共享状态）、Skills（轻量专业化）、Handoff（多阶段流程）、Router（并行查询合成）

2. **Snapshot 继承的四条规则？**
   - → 上下文只减不增、权限只减不增、工具只减不增、返回值只取摘要

3. **Blast Radius 的三层控制？**
   - → Capability 限制（权限层）、沙箱隔离（OS 层）、结果验证（逻辑层）

4. **为什么子 Agent 不能返回完整输出？**
   - → 主 Agent 的 context 会膨胀，违反"返回值只取摘要"规则

5. **Anthropic 的多 Agent 研究系统为什么比单 Agent 强 90.2%？**
   - → 分布式 context（每个子 Agent 有独立窗口）+ 并行推理 = 单 Agent 无法达到的效果

---

### 十、生产级实现参考

以下内容来自 Claude Code (TypeScript) 和 Codex CLI (Rust) 的真实源码，展示生产级 Agent 如何实现多 Agent 协调。

#### 10.1 Codex CLI：codex_delegate 委派模型

**关键文件**：`core/src/codex_delegate.rs` (862行)、`core/src/session/multi_agents.rs` (1.0KB)

Codex 实现了本文档描述的 Subagent 集中式编排模式：

```
run_codex_thread_interactive() 核心流程：
  1. 创建 bounded channel（tx_sub, rx_sub）
  2. 创建 ops channel（tx_ops, rx_ops）
  3. Codex::spawn() 启动子 Agent
     → 继承父 Session 的服务：
       - auth_manager
       - models_manager
       - environment_manager
       - skills_manager
       - plugins_manager
       - mcp_manager
       - extensions
     → 设置 SessionSource::SubAgent(subagent_source)
     → 设置 ThreadSource::Subagent
     → 继承父 Agent 的 exec_policy（inherited_exec_policy）
     → 设置 parent_thread_id → 审计追踪链

关键设计：
  → 子 Agent 的审批请求路由到父 Session
  → 子 Agent 不直接与用户交互
  → 子 Agent 有独立的 CancellationToken
  → 初始历史可以是新建（New）或分叉（Forked）
```

**Snapshot 继承实现**：
```
CodexSpawnArgs 结构体：
  config: Config                    → 继承的配置
  session_source: SessionSource::SubAgent → 标记来源
  parent_thread_id: Some(parent_id) → 审计追踪
  thread_source: Some(ThreadSource::Subagent) → 类型标记
  inherited_exec_policy: Some(Arc<clone>) → 继承的执行策略
  dynamic_tools: Vec::new()         → 无动态工具（工具只减不增）
  forked_from_thread_id             → 分叉来源

child_uses_parent_exec_policy()：
  → 检查 config_folders / ignore_rules / requirements 是否相同
  → 相同 → 继承父 Agent 的 exec_policy
  → 不同 → 使用子 Agent 自己的 exec_policy
  → 体现"权限只减不增"原则
```

**Blast Radius 控制**：
```
1. Capability 限制：
   → 子 Agent 继承 exec_policy（可更严格）
   → BANNED_PREFIX_SUGGESTIONS 阻止危险命令建议

2. 沙箱隔离：
   → 子 Agent 的命令在沙箱中执行
   → 子 Agent 的文件系统操作受 writable roots 限制

3. 结果验证：
   → 子 Agent 的事件通过 channel 传回
   → 非审批事件传回（approval 由父 Agent 处理）
   → 父 Agent 可以通过 ops_tx 提交额外 Op
```

#### 10.2 Claude Code：AgentTool + Swarm + Coordinator

**关键文件**：`src/tools/AgentTool/` (15 items)、`src/hooks/useSwarmInitialization.ts` (4.8KB)、`src/hooks/useSwarmPermissionPoller.ts` (9.4KB)

Claude Code 实现了本文档描述的三种多 Agent 模式：

**Subagent 模式（AgentTool）**：
```
AgentTool 目录（15 个文件）：
  → loadAgentsDir() 从 .claude/agents/ 加载 Agent 定义
  → 每个 Agent 有独立的 system prompt + 工具集
  → 支持 TaskResult 类型的结构化返回

Agent 定义：
  → 独立的 system prompt（每个 Agent 的"人格"）
  → 独立的工具集（体现"工具只减不增"）
  → 独立的生命周期（有超时和取消）
```

**Swarm 模式**：
```
useSwarmInitialization.ts (4.8KB)：
  → Swarm 初始化：多个 Agent 协同工作
  → 每个 Agent 有独立的 context window
  → Coordinator 分配任务

useSwarmPermissionPoller.ts (9.4KB)：
  → Swarm 权限轮询：Worker 请求权限 → Coordinator 审批
  → handleSwarmWorkerPermission：Worker 权限处理
  → handleCoordinatorPermission：Coordinator 权限处理

useSessionBackgrounding.ts：
  → 会话后台化：Agent 可以在后台运行
  → 前台 Agent 不被阻塞
```

**Task 管理**（6 个工具）：
```
TaskCreateTool / TaskGetTool / TaskListTool / TaskOutputTool / TaskStopTool / TaskUpdateTool

useTasksV2.ts (8.6KB)：
  → Task 管理 V2：创建、查询、更新、停止
  → Task 列表监控（useTaskListWatcher.ts 6.7KB）
  → 结构化 TaskResult 返回

Team 管理：
  → TeamCreateTool + TeamDeleteTool
  → 团队级别的 Agent 编排
```

#### 10.3 对照与启示

| 维度 | Codex | Claude Code |
|---|---|---|
| 架构模式 | **Subagent（集中式）** | Subagent + Swarm + Coordinator + Router |
| 子 Agent 实现 | codex_delegate.rs (862行) | AgentTool/ (15 items) |
| 权限继承 | inherited_exec_policy | handleSwarmWorkerPermission |
| 审批路由 | 父 Session 处理 | Coordinator + Worker 轮询 |
| Task 管理 | 无 | **6 个 Task 工具** |
| 并行执行 | 有（async channel） | 有（Swarm + backgrounding） |
| 成熟度 | 基础委派 | **生产级** |

**关键启示**：
1. **生产级多 Agent 系统必须有独立的权限通道**——Codex 把审批路由到父 Session，Claude Code 用 Coordinator + Worker 轮询，都是为了避免子 Agent 绕过权限控制
2. **Snapshot 继承的关键是 exec_policy/config**——不是传完整 context，而是传权限配置和初始状态；Codex 的 inherited_exec_policy 是最佳实践
3. **Task 管理是多 Agent 系统的必要基础设施**——Claude Code 的 6 个 Task 工具 + TaskListWatcher 提供了完整的生命周期管理；Codex 目前缺失
4. **Blast Radius 在代码层面体现为 channel 隔离**——子 Agent 通过 bounded channel 通信，父 Agent 通过 ops_tx 控制子 Agent，这是 Actor 模型的具体实践

> 完整对照见 [源码实现对照文档](../reference/源码实现对照-Claude-Code-vs-Codex.md)

---

### 十一、推荐阅读与资源

| 顺序 | 资源 | 重点 |
|---|---|---|
| 1 | LangChain "Choosing the Right Multi-Agent Architecture" | 四种模式的对比框架 |
| 2 | Anthropic "How we contain Claude" | 三种隔离模式 |
| 3 | Anthropic Multi-Agent Research | 多 Agent 比单 Agent 强 90.2% 的数据 |
| 4 | AWS Multi-Agent Architectures | 托管编排器的设计 |
| 5 | Wiz "AI Agent Orchestration Security" | Blast Radius 的安全视角 |
| 6 | Codex CLI session.rs | 生产级 Agent 的子任务编排 |

---

### 十二、三句话总结

1. **五种多 Agent 架构：Subagent（集中编排）、Team（持久协作）、Skills（渐进披露）、Handoff（状态转交）、Router（并行分发）——选择取决于是否需要并行、是否需要用户交互、是否需要上下文隔离、是否需要持久协作**
2. **Snapshot 继承的核心是"只减不增"——上下文只传摘要、权限只能派生减少、工具只给需要的、返回值只取摘要——这是控制 Blast Radius 的关键**
3. **Blast Radius 决定了子 Agent 出错的影响范围——最小权限委派 + 单向数据流 + 独立生命周期 + 错误不传播——把爆炸半径控制在最小**
