# Event Sourcing：Replay 与 Audit 的基础

### 一、为什么 Agent 必须理解 Event Sourcing？

Agent 的审计需求比普通应用严苛得多：

```
普通应用：出 bug 了 → 看日志 → 修
Agent：出 bug 了 → 需要回答：
  1. LLM 做了什么决策？→ 审计
  2. 为什么做了这个决策？→ 回放
  3. 工具执行了什么命令？→ 审计
  4. 文件被修改了什么？→ 回放
  5. 用户给了什么权限？→ 审计
  6. 如果重新跑一遍会怎样？→ 重放

如果只存"当前状态"（CRUD）：
  → 只知道"当前在 Running"
  → 不知道怎么到的 Running
  → 不知道经过了几次 ToolCall
  → 不知道取消过几次
  → 无法回放，无法审计
```

**Agent 天然需要 Event Sourcing**——每次状态转移都是一个事件，事件序列是唯一的真相来源。

---

### 二、CRUD vs Event Sourcing

#### 2.1 CRUD：只存当前状态

```
CRUD 模型：

时刻 T1: state = Queued,   tool_call = None,    result = None
时刻 T2: state = Running,  tool_call = None,    result = None
时刻 T3: state = WaitingTool, tool_call = Some(bash), result = None
时刻 T4: state = Running,  tool_call = Some(bash), result = Some(output)
时刻 T5: state = Completed, tool_call = Some(bash), result = Some(output)

问题：
  → T4 时刻 tool_call 仍然是 Some(bash)，但这是上一个 ToolCall 的残留
  → 只看最终状态，不知道经过了哪些步骤
  → 不知道 bash 工具执行了什么命令
  → 不知道权限裁决的结果
```

#### 2.2 Event Sourcing：存事件序列

```
Event Sourcing 模型：

Event 1: RunStarted { run_id, session, prompt }
Event 2: TurnStarted { turn_id: 1 }
Event 3: LLMResponseStreaming { tokens: [...] }
Event 4: ToolCalled { tool: "bash", command: "ls -la" }
Event 5: PermissionRequested { class: SourceCode, path: "/src/main.rs" }
Event 6: PermissionGranted { class: SourceCode, path: "/src/main.rs" }
Event 7: ToolCompleted { output: "main.rs ...", exit_code: 0 }
Event 8: TurnStarted { turn_id: 2 }
Event 9: LLMResponseComplete { full_text: "Here are the files..." }
Event 10: RunCompleted { result: Success, duration: 12.5s }

优势：
  → 每一步都有记录
  → 可以从事件序列重建任意时刻的状态
  → 可以回答"为什么做了这个决策"
  → 可以回放整个 Run
```

#### 2.3 对比

| 维度 | CRUD | Event Sourcing |
|---|---|---|
| 存储 | 当前状态 | 事件序列 |
| 历史 | 丢失 | 完整保留 |
| 审计 | 需要额外日志 | 天然支持 |
| 回放 | 不可能 | 重放事件即可 |
| 写入 | UPDATE（覆盖） | APPEND（追加） |
| 并发 | 需要锁 | 无锁追加 |
| 复杂度 | 低 | 高 |
| 查询 | 直接查状态 | 需要投影/物化视图 |

---

### 三、Event Sourcing 核心概念

#### 3.1 事件（Event）

```rust
/// Agent 的领域事件——不可变、有序、自描述
#[derive(Clone, Debug, Serialize, Deserialize)]
pub enum RunEvent {
    // 生命周期事件
    RunStarted {
        run_id: RunId,
        session: SessionPath,
        prompt: String,
        timestamp: Instant,
    },
    RunCanceled {
        run_id: RunId,
        reason: CancelReason,
        by: CancelSource,
        timestamp: Instant,
    },
    RunCompleted {
        run_id: RunId,
        result: RunResult,
        duration: Duration,
        timestamp: Instant,
    },
    RunTimedOut {
        run_id: RunId,
        last_turn: TurnId,
        timestamp: Instant,
    },
    RunErrored {
        run_id: RunId,
        error: RunError,
        timestamp: Instant,
    },

    // Turn 事件
    TurnStarted {
        run_id: RunId,
        turn_id: TurnId,
        timestamp: Instant,
    },

    // LLM 事件
    LLMTokenStreamed {
        run_id: RunId,
        turn_id: TurnId,
        token_count: u32,
        timestamp: Instant,
    },
    LLMResponseComplete {
        run_id: RunId,
        turn_id: TurnId,
        full_response: String,
        timestamp: Instant,
    },

    // 工具事件
    ToolCalled {
        run_id: RunId,
        turn_id: TurnId,
        tool_name: String,
        command: String,        // 完整命令
        sandbox_path: PathBuf,  // 在沙箱内的路径
        timestamp: Instant,
    },
    ToolCompleted {
        run_id: RunId,
        turn_id: TurnId,
        output: String,
        exit_code: i32,
        duration: Duration,
        timestamp: Instant,
    },

    // 权限事件
    PermissionRequested {
        run_id: RunId,
        class: EvidenceClass,
        path: PathBuf,
        operation: PermissionOp,
        timestamp: Instant,
    },
    PermissionGranted {
        run_id: RunId,
        class: EvidenceClass,
        path: PathBuf,
        timestamp: Instant,
    },
    PermissionDenied {
        run_id: RunId,
        class: EvidenceClass,
        path: PathBuf,
        reason: String,
        timestamp: Instant,
    },
}
```

**事件的特性**：
- **不可变**：事件一旦写入不可修改
- **有序**：每个 Run 的事件按时间排序
- **自描述**：事件名和数据足以理解发生了什么
- **细粒度**：每次状态转移对应一个事件

#### 3.2 事件存储（Event Store）

```rust
/// 事件存储——append-only log
pub struct EventStore {
    /// 事件日志文件
    file: tokio::fs::File,
    /// 内存中的事件缓冲（用于快速回放）
    buffer: Vec<RunEvent>,
    /// 序列号
    next_seq: u64,
}

impl EventStore {
    /// 追加事件——唯一的写入操作
    pub async fn append(&mut self, event: RunEvent) -> Result<u64> {
        let seq = self.next_seq;
        self.next_seq += 1;

        // 1. 序列化
        let json = serde_json::to_string(&event)?;
        let line = format!("{}\n", json);

        // 2. 写入文件（append-only）
        self.file.write_all(line.as_bytes()).await?;

        // 3. 缓冲到内存
        self.buffer.push(event);

        Ok(seq)
    }

    /// 刷盘——确保持久化
    pub async fn flush(&mut self) -> Result<()> {
        self.file.flush().await?;
        Ok(())
    }

    /// 读取某个 Run 的所有事件
    pub fn events_for_run(&self, run_id: RunId) -> Vec<&RunEvent> {
        self.buffer.iter()
            .filter(|e| e.run_id() == run_id)
            .collect()
    }
}
```

#### 3.3 状态重建（Rehydration）

```rust
/// 从事件序列重建 Run 的当前状态
pub fn rehydrate(events: &[RunEvent]) -> Result<Run> {
    let mut run = Run::new(events[0].run_id());

    for event in events {
        run.apply(event)?;
    }

    Ok(run)
}

impl Run {
    /// 应用事件到状态——纯函数，无副作用
    pub fn apply(&mut self, event: &RunEvent) -> Result<()> {
        match event {
            RunEvent::RunStarted { prompt, .. } => {
                self.state = RunState::Running { turn_count: 0 };
                self.prompt = prompt.clone();
            }
            RunEvent::ToolCalled { tool_name, command, .. } => {
                let call = ToolCall {
                    name: tool_name.clone(),
                    command: command.clone(),
                };
                self.state = RunState::WaitingTool { call, turn: self.current_turn() };
            }
            RunEvent::ToolCompleted { output, exit_code, .. } => {
                self.state = RunState::Running { turn_count: self.turn_count() + 1 };
                self.last_tool_output = Some(output.clone());
            }
            RunEvent::PermissionRequested { class, path, .. } => {
                let request = PermissionRequest {
                    class: *class,
                    path: path.clone(),
                };
                self.state = RunState::WaitingPermission { request, turn: self.current_turn() };
            }
            RunEvent::PermissionGranted { .. } => {
                self.state = RunState::Running { turn_count: self.turn_count() };
            }
            RunEvent::PermissionDenied { reason, .. } => {
                self.state = RunState::Canceled {
                    reason: CancelReason::PermissionDenied(reason.clone()),
                    by: CancelSource::System,
                };
            }
            RunEvent::RunCanceled { reason, by, .. } => {
                self.state = RunState::Canceled {
                    reason: reason.clone(),
                    by: *by,
                };
            }
            RunEvent::RunCompleted { result, .. } => {
                self.state = RunState::Completed { result: result.clone() };
            }
            RunEvent::RunTimedOut { .. } => {
                self.state = RunState::TimedOut;
            }
            RunEvent::RunErrored { error, .. } => {
                self.state = RunState::Errored { error: error.clone() };
            }
            // 其他事件不改变状态
            _ => {}
        }

        // 追加到本地事件列表
        self.events.push(event.clone());

        Ok(())
    }
}
```

---

### 四、快照（Snapshot）

#### 4.1 为什么需要快照？

```
问题：回放 10000 个事件来重建状态太慢

解决：定期保存快照，回放时从最近的快照开始

Event 1 ... Event 5000 → [Snapshot at 5000] → Event 5001 ... Event 10000

回放时：
  加载 Snapshot at 5000
  + 重放 Event 5001 ... Event 10000
  = 当前状态
```

#### 4.2 快照实现

```rust
/// 快照——某个时刻的完整状态
#[derive(Clone, Serialize, Deserialize)]
pub struct RunSnapshot {
    pub seq: u64,           // 快照对应的事件序号
    pub run_id: RunId,
    pub state: RunState,
    pub turn_count: u32,
    pub tool_call_count: u32,
    pub permission_count: u32,
    pub timestamp: Instant,
}

impl EventStore {
    /// 创建快照
    pub fn create_snapshot(&self, run_id: RunId) -> Result<RunSnapshot> {
        let events = self.events_for_run(run_id);
        let run = rehydrate(&events.iter().cloned().collect::<Vec<_>>())?;

        Ok(RunSnapshot {
            seq: events.last().map(|e| self.next_seq - 1).unwrap_or(0),
            run_id,
            state: run.state,
            turn_count: run.turn_count(),
            tool_call_count: run.tool_call_count(),
            permission_count: run.permission_count(),
            timestamp: Instant::now(),
        })
    }

    /// 从快照 + 增量事件重建状态
    pub fn rehydrate_from_snapshot(
        &self,
        snapshot: &RunSnapshot,
        events_after: &[RunEvent],
    ) -> Result<Run> {
        // 1. 从快照恢复状态
        let mut run = Run::from_snapshot(snapshot);

        // 2. 重放快照之后的事件
        for event in events_after {
            run.apply(event)?;
        }

        Ok(run)
    }
}
```

**快照策略**：

| 策略 | 说明 | Agent 适用 |
|---|---|---|
| 每 N 个事件 | 每累积 N 个事件保存一次 | ✅ 推荐，N=100 |
| 时间间隔 | 每隔 T 秒保存一次 | 适合长时间运行的 Run |
| 终态时 | 每次到达终态保存 | 必做，终态快照是最终真相 |

---

### 五、Agent 中的 CQRS

#### 5.1 CQRS = 命令查询职责分离

```
命令侧（写）：
  RunManager → 发出事件 → EventStore.append()

查询侧（读）：
  UI → 读物化视图 → 不需要重放事件

物化视图 = 事件投影的结果
```

#### 5.2 Agent 的物化视图

```rust
/// 物化视图：UI 需要的数据
#[derive(Clone, Serialize)]
pub struct RunView {
    pub run_id: RunId,
    pub state: RunState,
    pub current_turn: u32,
    pub tool_calls: Vec<ToolCallSummary>,
    pub permissions: Vec<PermissionSummary>,
    pub token_count: u32,
    pub duration: Duration,
    pub last_update: Instant,
}

/// 从事件构建物化视图
pub fn project_run_view(events: &[RunEvent]) -> RunView {
    let mut view = RunView::default();

    for event in events {
        match event {
            RunEvent::RunStarted { run_id, .. } => {
                view.run_id = *run_id;
                view.state = RunState::Running { turn_count: 0 };
            }
            RunEvent::ToolCalled { tool_name, command, .. } => {
                view.tool_calls.push(ToolCallSummary {
                    tool: tool_name.clone(),
                    command: command.clone(),
                    status: ToolStatus::Running,
                });
            }
            RunEvent::ToolCompleted { exit_code, .. } => {
                if let Some(last) = view.tool_calls.last_mut() {
                    last.status = if *exit_code == 0 {
                        ToolStatus::Success
                    } else {
                        ToolStatus::Failed(*exit_code)
                    };
                }
            }
            RunEvent::PermissionRequested { class, path, .. } => {
                view.permissions.push(PermissionSummary {
                    class: *class,
                    path: path.clone(),
                    status: PermissionStatus::Pending,
                });
            }
            RunEvent::PermissionGranted { .. } => {
                if let Some(last) = view.permissions.last_mut() {
                    last.status = PermissionStatus::Granted;
                }
            }
            RunEvent::LLMTokenStreamed { token_count, .. } => {
                view.token_count += token_count;
            }
            _ => {}
        }
        view.last_update = event.timestamp();
    }

    view
}
```

---

### 六、审计与 Replay

#### 6.1 审计 = 事件序列本身就是审计日志

```
传统方式：状态转移 + 额外的审计日志
  → 状态和日志可能不一致
  → 日志可能遗漏

Event Sourcing：事件序列 = 审计日志
  → 不可能遗漏（每个状态转移都产生事件）
  → 不可能不一致（状态从事件重建）
  → 不可篡改（append-only）
```

#### 6.2 Replay = 重放事件序列

```rust
/// 回放 Run 的整个生命周期
pub async fn replay_run(events: &[RunEvent]) -> Result<ReplayResult> {
    let mut replay = ReplayResult::new();
    let mut run = Run::new(events[0].run_id());

    for (i, event) in events.iter().enumerate() {
        let state_before = run.state.clone();
        run.apply(event)?;
        let state_after = run.state.clone();

        replay.steps.push(ReplayStep {
            seq: i as u64,
            event: event.clone(),
            state_before,
            state_after,
            is_legal: is_legal_transition(&state_before, &state_after),
        });
    }

    Ok(replay)
}

/// 回放结果——包含每一步的详细信息
pub struct ReplayResult {
    pub steps: Vec<ReplayStep>,
    pub total_events: usize,
    pub illegal_transitions: usize,
}

pub struct ReplayStep {
    pub seq: u64,
    pub event: RunEvent,
    pub state_before: RunState,
    pub state_after: RunState,
    pub is_legal: bool,
}
```

#### 6.3 Replay 的用途

| 用途 | 说明 |
|---|---|
| **调试** | 重现 bug 发生的完整路径 |
| **审计** | 验证每个状态转移是否合法 |
| **测试** | 用真实事件序列作为测试输入 |
| **回滚** | 回放到某个事件，然后走不同的路径 |
| **分析** | 统计工具调用频率、权限裁决模式 |

---

### 七、常见陷阱

#### 陷阱 1：事件包含派生数据

```rust
// 错误：事件中包含可以从其他事件计算的数据
RunEvent::ToolCompleted {
    output: "main.rs ...",
    exit_code: 0,
    duration: 5.2s,
    total_tool_calls: 3,  // ← 派生数据！可以从事件计数得到
}

// 正确：事件只包含"发生了什么"，不包含"由此推导的结论"
RunEvent::ToolCompleted {
    output: "main.rs ...",
    exit_code: 0,
    duration: 5.2s,
}
```

#### 陷阱 2：修改已发布的事件

```rust
// 错误：修改已写入的事件
event_store.update(seq, new_event)?;  // Event Store 没有 update！

// 正确：发布补偿事件
event_store.append(RunEvent::ToolOutputCorrected {
    original_seq: seq,
    corrected_output: new_output,
})?;
```

#### 陷阱 3：事件太大

```rust
// 错误：事件中包含大量数据
RunEvent::ToolCompleted {
    output: String,  // 可能是几 MB 的输出
}

// 正确：事件中只存引用，大数据单独存储
RunEvent::ToolCompleted {
    output_ref: OutputRef,  // 指向独立文件或对象存储
    output_summary: String,  // 前 100 行的摘要
    output_size: u64,
}
```

#### 陷阱 4：不用快照导致回放太慢

```rust
// 错误：每次查询都从头重放所有事件
let run = rehydrate(&all_events)?;  // 10000 个事件 → 很慢

// 正确：从最近的快照 + 增量事件
let snapshot = load_latest_snapshot(run_id)?;
let incremental = events_after(snapshot.seq);
let run = rehydrate_from_snapshot(&snapshot, &incremental)?;
```

---

### 八、生产级实现参考

以下内容来自 Claude Code (TypeScript) 和 Codex CLI (Rust) 的真实源码，展示生产级 Agent 如何实现事件溯源与审计。

#### 8.1 Codex CLI：Rollout JSONL + SQLite 审计 + OpenTelemetry

**关键文件**：`state/src/audit.rs`、`state/src/log_db.rs` (23.8KB)、`core/src/session/rollout_reconstruction.rs` (14.7KB)

Codex 的实现是本文档 Event Sourcing 模式的**最完整生产级实践**：

```
Rollout 文件（JSONL 格式）：
  → 每个 Turn 记录完整的事件流
  → 包含：LLM 调用、工具调用、决策、状态转换
  → 等价于本文档的 EventStore.append()
  → append-only，不可修改

Rollout 重建（rollout_reconstruction.rs 14.7KB）：
  → 从 rollout 日志重建 Session 状态
  → 等价于本文档的 rehydrate()
  → 支持从任意检查点重建

审计存储（audit.rs）：
  → ThreadStateAuditRow: id + rollout_path + archived + source + model_provider
  → read_thread_state_audit_rows() 以只读模式打开 SQLite
  → create_if_missing(false) → 不会创建或修复
  → 等价于本文档的物化视图

Turn 元数据（turn_metadata.rs 17.4KB）：
  → 追踪每个 Turn 的详细元数据
  → 包含：trace_id、model_info、truncation_policy
  → 等价于本文档的事件 metadata 字段

OpenTelemetry 集成（otel/ crate）：
  → 标准化的分布式追踪
  → CompactionEvent / HookRunFact 遥测事件
  → 等价于本文档的 CQRS 查询侧
```

**与本文档 Event Sourcing 概念的对应**：

| ES 概念 | Codex 实现 |
|---|---|
| Event | Rollout JSONL 中的每一行 |
| EventStore | log_db.rs (23.8KB) |
| append() | Rollout 文件的 append-only 写入 |
| rehydrate() | rollout_reconstruction.rs (14.7KB) |
| Snapshot | TurnContext + CompactionTurnMetadata |
| 物化视图 | SQLite audit（只读查询） |
| CQRS 读侧 | OTEL + audit 查询 |

#### 8.2 Claude Code：Transcript + CostTracker

**关键文件**：`src/services/`、`src/utils/costTracker.ts` (10.5KB)

```
Claude Code 的事件记录：
  → recordTranscript() 记录对话（类似 EventStore）
  → flushSessionStorage() 持久化
  → logEvent() 分析事件记录

CostTracker（costTracker.ts 10.5KB）：
  → 追踪每次 LLM 调用的 token 成本
  → 精确到 input_tokens / output_tokens
  → 累计成本控制
  → 类似物化视图但只有成本维度

Compaction 感知：
  → SDKCompactBoundaryMessage 标记压缩边界
  → 类似快照——压缩边界是状态的检查点

缺失：
  → 没有 rollout_reconstruction 等价物
  → 没有 append-only event store
  → 没有从事件重建状态的能力
  → 依赖 API 侧的 session 持久化
```

#### 8.3 对照与启示

| 维度 | Codex | Claude Code |
|---|---|---|
| 事件存储 | **Rollout JSONL** | Transcript |
| 状态重建 | **rollout_reconstruction** | 依赖 API |
| 审计查询 | **SQLite 只读** | logEvent |
| 物化视图 | **audit.rs** | costTracker |
| 快照 | TurnContext + CompactionMetadata | CompactBoundaryMessage |
| 遥测 | **OpenTelemetry** | 无 |

**关键启示**：
1. **Rollout 是 Event Sourcing 在 Agent 中的实际形态**——不是通用的 EventStore，而是专门为 Agent 设计的 JSONL 追踪文件；每个 Turn 是一个事件批次
2. **rollout_reconstruction 是 rehydrate() 的生产实现**——从 JSONL 重建 Session 状态，这是 Event Sourcing 最核心的价值
3. **audit.rs 是物化视图的实践**——SQLite 只读查询，不创建不修复，这是 CQRS 读侧的安全实践
4. **Claude Code 缺少 Event Sourcing 能力**——没有 rollout_reconstruction，意味着无法从事件重建状态，这对调试和合规是重大缺失

> 完整对照见 [源码实现对照文档](../源码实现对照-Claude-Code-vs-Codex.md)

---

### 九、自测题

1. **Event Sourcing 和 CRUD 的核心区别？**
   - → CRUD 只存当前状态，Event Sourcing 存事件序列。ES 可以重建任意时刻的状态

2. **事件的四个特性是什么？**
   - → 不可变、有序、自描述、细粒度

3. **为什么需要快照？**
   - → 回放大量事件太慢，快照定期保存完整状态，回放时从最近快照 + 增量事件

4. **Event Sourcing 如何天然支持审计？**
   - → 事件序列本身就是审计日志，每个状态转移都产生事件，不可能遗漏或篡改

5. **为什么事件不应包含派生数据？**
   - → 派生数据可以从事件序列计算，包含它会导致不一致和冗余

---

### 十、推荐阅读与资源

| 顺序 | 资源 | 重点 |
|---|---|---|
| 1 | Martin Fowler "Event Sourcing" 博文 | 概念入门 |
| 2 | Azure "Event Sourcing Pattern" | 架构模式详解 |
| 3 | "Building Event-Sourced Apps in Rust" | Rust 实现 |
| 4 | "Versioning in an Event Sourced System" | 事件版本演化 |
| 5 | Greg Young "CQRS and Event Sourcing" | CQRS + ES 的经典演讲 |
| 6 | Codex CLI 审计日志实现 | 生产级 Agent 的 ES 实践 |

---

### 十一、三句话总结

1. **Agent 天然需要 Event Sourcing——每次状态转移都是一个事件，事件序列是唯一的真相来源，天然支持审计和回放**
2. **Append-only 事件日志 + 快照 + 物化视图 = 不可篡改的审计 + 高效查询 + 任意时刻状态重建**
3. **事件只存"发生了什么"，不存"由此推导的结论"——派生数据从事件序列计算，包含它会导致不一致和冗余**
