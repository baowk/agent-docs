# Actor / CSP：RunManager 的并发模型基础

### 一、为什么 Agent 必须理解 Actor 和 CSP？

你的架构文档说 **RunManager 是生命周期的唯一所有者**。这意味着：

```
RunManager
  ├── 拥有 Run 的状态（RunState）
  ├── 是唯一可以修改状态的角色
  ├── 所有外部请求都通过它处理
  └── 内部数据不需要加锁——因为只有一个 task 访问
```

这**就是 Actor 模式**。

如果不用 Actor，你会写出这样的代码：

```rust
// 反模式：Arc<Mutex<RunState>>
let run_state: Arc<Mutex<RunState>> = Arc::new(Mutex::new(RunState::Queued));

// Task A: 超时检查
let state = run_state.lock().await;
if *state == RunState::Running { ... }

// Task B: 取消请求
let mut state = run_state.lock().await;
*state = RunState::Terminal(TerminalReason::Canceled);

// 问题：
// 1. 谁先拿到锁？不确定 → 竞态
// 2. 锁持有时间？不确定 → 死锁风险
// 3. 状态转移是否合法？没人检查 → 可能出现非法状态
// 4. 每次修改都要加锁 → 性能差
```

用 Actor 模式，同一个场景：

```rust
// Actor 模式：只有一个 task 访问状态
struct RunManager {
    state: RunState,  // 不需要 Mutex！只有一个 task 访问
    receiver: mpsc::Receiver<Command>,
}

impl RunManager {
    async fn run(&mut self) {
        while let Some(cmd) = self.receiver.recv().await {
            self.handle(cmd);  // 串行处理，无竞态
        }
    }
}
```

**核心好处**：Actor 内部不需要锁——因为只有一个 task 在运行，所有状态访问都是串行的。

---

### 二、Actor 模型

#### 2.1 什么是 Actor？

Actor 模型由 Carl Hewitt 于 1973 年提出，核心理念：**一切皆 Actor**。

**Actor 的三个基本操作**：

```
1. 创建更多 Actor
2. 向其他 Actor 发送消息
3. 决定如何处理下一条消息（基于当前状态）
```

**Actor 的特性**：

| 特性 | 说明 |
|---|---|
| **有身份** | 每个 Actor 有唯一地址，消息发到地址 |
| **私有状态** | 状态只有自己能访问，不共享内存 |
| **异步消息** | 发送消息不等回复，消息进入邮箱（mailbox） |
| **串行处理** | 一次只处理一条消息，无竞态 |
| **无共享** | Actor 之间只通过消息通信 |

```
┌─────────────┐     消息     ┌─────────────┐
│  Actor A    │ ───────────→ │  Actor B    │
│             │              │             │
│ state: ... │              │ state: ... │
│ mailbox:[] │ ←─────────── │ mailbox:[] │
└─────────────┘     消息     └─────────────┘

Actor 内部：
  while let msg = mailbox.recv() {
      match msg {
          Command::X => ... // 修改自己的状态
          Command::Y => ... // 发消息给其他 Actor
      }
  }
```

#### 2.2 Actor 的邮箱（Mailbox）

```
发送方                  邮箱                     Actor
  │                     │                        │
  │── msg1 ───────────→│ [msg1]                 │
  │── msg2 ───────────→│ [msg1, msg2]           │
  │                     │         ── msg1 ────→ │ 处理 msg1
  │── msg3 ───────────→│ [msg2, msg3]           │
  │                     │         ── msg2 ────→ │ 处理 msg2
  │                     │         ── msg3 ────→ │ 处理 msg3
```

**邮箱的关键性质**：
- **异步**：发送方不等接收方处理，消息排入邮箱
- **FIFO**：消息按发送顺序处理（同一发送方）
- **有界/无界**：邮箱可以设容量上限（bounded）防止内存爆炸

#### 2.3 Erlang / OTP —— Actor 的工业级实现

Erlang 的 Actor（叫 "process"）是工业级 Actor 的标杆：

```erlang
% Erlang Actor
loop(State) ->
    receive
        {cancel, Reason} ->
            NewState = transition(State, canceled, Reason),
            loop(NewState);
        {timeout, Duration} ->
            NewState = transition(State, timed_out, Duration),
            loop(NewState);
        {tool_result, Result} ->
            NewState = transition(State, tool_complete, Result),
            loop(NewState)
    end.
```

**Erlang Actor 的保证**：
- 每个 Actor 有独立堆，不共享内存
- Actor 崩溃不影响其他 Actor
- Supervisor 监督 Actor，崩溃后自动重启
- "Let it crash" 哲学——不防御性编程，让监督者处理

---

### 三、CSP（Communicating Sequential Processes）

#### 3.1 什么是 CSP？

CSP 由 Tony Hoare 于 1978 年提出，核心理念：**通过通道（Channel）通信的顺序进程**。

**CSP 的特性**：

| 特性 | 说明 |
|---|---|
| **进程匿名** | 进程没有身份，只有通道有身份 |
| **通道通信** | 进程通过命名通道收发消息 |
| **同步** | 发送方阻塞直到接收方接收（ rendezvous ） |
| **无邮箱** | 通道本身可以缓冲，但不需要每个进程一个邮箱 |
| **顺序组合** | 进程内部是顺序执行的 |

```
CSP 模型（Go 风格）：

ch := make(chan int)  // 创建通道

go func() {           // 匿名进程
    ch <- 42          // 发送到通道
}()

value := <-ch         // 从通道接收
```

#### 3.2 CSP 的通道同步

```
CSP 同步模式（无缓冲通道）：

发送方            通道            接收方
  │                │                │
  │── 42 ────────→│                │
  │   （阻塞等待） │ ── 42 ────────→│
  │   （解除阻塞） │                │
```

发送方和接收方在通道上 **会合（rendezvous）**——双方都准备好才完成传输。

#### 3.3 CSP 的缓冲通道

```
CSP 缓冲模式（有缓冲通道）：

ch := make(chan int, 3)  // 缓冲区容量 3

发送方            通道            接收方
  │             [_, _, _]          │
  │── 1 ──────→[1, _, _]          │
  │── 2 ──────→[1, 2, _]          │
  │── 3 ──────→[1, 2, 3]          │
  │── 4 ──────→（阻塞！缓冲区满）   │
  │             [1, 2, 3]── 1 ────→│
  │── 4 ──────→[4, 2, 3]          │
```

---

### 四、Actor vs CSP 对比

| 维度 | Actor | CSP |
|---|---|---|
| **进程身份** | 有唯一地址/ID | 匿名，只有通道有名字 |
| **通信方式** | 直接发到 Actor 的邮箱 | 通过命名通道收发 |
| **同步性** | 异步（消息排入邮箱） | 同步（rendezvous）或缓冲 |
| **耦合度** | 发送方需要知道接收方的地址 | 发送方只需知道通道 |
| **消息顺序** | 邮箱 FIFO | 通道 FIFO |
| **分布式** | 天然支持（Actor 可在不同机器） | 需要通道扩展 |
| **典型语言** | Erlang, Elixir, Akka(Scala) | Go, Limbo |
| **Rust 实现** | mpsc channel + 单 task | mpsc channel + 多 task |
| **状态管理** | Actor 内部私有 | 进程内部私有 |
| **监督/容错** | Supervisor 树 | 无内置机制 |

**关键洞察**：在 Rust 中，Actor 和 CSP **共享同一个底层原语**——`tokio::sync::mpsc` channel。区别在于你怎么组织代码。

---

### 五、Rust 中的 Actor 实现（Alice Ryhl 模式）

这是 Rust 社区公认的最佳实践，由 Alice Ryhl 推广。

#### 5.1 三件套：Actor + Message + Handle

```rust
use tokio::sync::{mpsc, oneshot};

// ========== 1. Message 枚举 ==========
// 描述 Actor 能接收的所有命令
enum RunCommand {
    // 无回复的命令
    Cancel { reason: CancelReason },
    Timeout,
    ToolResult { result: ToolOutput },

    // 需要回复的命令（嵌入 oneshot channel）
    GetState { respond_to: oneshot::Sender<RunState> },
    CanWrite { class: EvidenceClass, respond_to: oneshot::Sender<WriteDecision> },
}

// ========== 2. Actor ==========
// 拥有私有状态，串行处理所有消息
struct RunManagerActor {
    receiver: mpsc::Receiver<RunCommand>,
    run: Run,          // 私有状态！不需要 Mutex
}

impl RunManagerActor {
    fn new(receiver: mpsc::Receiver<RunCommand>, run: Run) -> Self {
        Self { receiver, run }
    }

    /// Actor 的主循环——串行处理所有命令
    async fn run(&mut self) {
        while let Some(cmd) = self.receiver.recv().await {
            self.handle(cmd);
        }
        // 所有 Handle 被 drop → receiver 返回 None → Actor 退出
    }

    fn handle(&mut self, cmd: RunCommand) {
        match cmd {
            RunCommand::Cancel { reason } => {
                // 状态转移在 Actor 内部完成——不可能竞态
                if let Some(new_state) = self.run.state.try_transition(
                    RunStateTransition::Cancel(reason.clone())
                ) {
                    self.run.state = new_state;
                    self.run.audit.record("cancel", &reason);
                    // 发起子进程取消（Layer 1 的知识）
                    // self.cancel_subprocesses();
                }
            }
            RunCommand::Timeout => {
                if let Some(new_state) = self.run.state.try_transition(
                    RunStateTransition::Timeout
                ) {
                    self.run.state = new_state;
                    self.run.audit.record("timeout", &"exceeded limit");
                }
            }
            RunCommand::ToolResult { result } => {
                if let Some(new_state) = self.run.state.try_transition(
                    RunStateTransition::ToolComplete(result)
                ) {
                    self.run.state = new_state;
                }
            }
            RunCommand::GetState { respond_to } => {
                // 读取状态——通过 oneshot 返回
                let _ = respond_to.send(self.run.state.clone());
            }
            RunCommand::CanWrite { class, respond_to } => {
                let decision = self.run.can_write(class);
                let _ = respond_to.send(decision);
            }
        }
    }
}

// ========== 3. Handle ==========
// 可克隆的公开 API，持有 mpsc::Sender
#[derive(Clone)]
pub struct RunManagerHandle {
    sender: mpsc::Sender<RunCommand>,
}

impl RunManagerHandle {
    /// 创建 Actor 并返回 Handle
    pub fn spawn(run: Run) -> Self {
        let (sender, receiver) = mpsc::channel(256);
        let mut actor = RunManagerActor::new(receiver, run);
        tokio::spawn(async move { actor.run().await });
        Self { sender }
    }

    /// 无回复命令
    pub async fn cancel(&self, reason: CancelReason) -> Result<()> {
        self.sender.send(RunCommand::Cancel { reason }).await?;
        Ok(())
    }

    /// 需要回复的命令
    pub async fn get_state(&self) -> Result<RunState> {
        let (tx, rx) = oneshot::channel();
        self.sender.send(RunCommand::GetState { respond_to: tx }).await?;
        Ok(rx.await?)
    }

    pub async fn can_write(&self, class: EvidenceClass) -> Result<WriteDecision> {
        let (tx, rx) = oneshot::channel();
        self.sender.send(RunCommand::CanWrite { class, respond_to: tx }).await?;
        Ok(rx.await?)
    }
}
```

#### 5.2 为什么 Handle 模式比 Arc<Mutex> 好？

| 维度 | Arc<Mutex<Run>> | Actor + Handle |
|---|---|---|
| 状态访问 | 需要加锁 | 串行处理，无锁 |
| 竞态 | 可能（多个 task 同时锁） | 不可能（只有一个 task 处理） |
| 死锁 | 可能（锁的获取顺序） | 不可能（无锁） |
| 状态转移原子性 | 需要手动保证 | 天然原子（串行处理） |
| 请求-响应 | 需要条件变量 | oneshot channel |
| 可测试性 | 难（需要模拟并发） | 易（串行处理，可逐步验证） |

#### 5.3 Agent 中的 Actor 拓扑

```
┌────────────────────────────────────────────────────────────┐
│  Agent Actor 拓扑                                          │
│                                                            │
│  ┌──────────────┐  Command  ┌──────────────────────────┐  │
│  │ Surface      │ ────────→ │ RunManager Actor          │  │
│  │ (CLI/TUI/    │           │                          │  │
│  │  Web/IDE)    │ ←──────── │ state: RunState          │  │
│  │              │  Response │ audit: AuditTrail        │  │
│  └──────────────┘           └──────────┬───────────────┘  │
│                                        │                   │
│                              ToolCall  │  PermissionWait   │
│                                        ▼                   │
│                             ┌────────────────────┐        │
│                             │ Runtime Actor       │        │
│                             │ (turn 执行)         │        │
│                             └────────┬───────────┘        │
│                                      │                     │
│                           ProviderStatus │ ToolResult       │
│                                      ▼                     │
│                             ┌────────────────────┐        │
│                             │ Provider Actor      │        │
│                             │ (LLM 流式响应)      │        │
│                             └────────────────────┘        │
│                                                            │
│  关键约束：                                                 │
│  - Surface 从不直接 mutate Run state                       │
│  - Runtime 从不直接写 memory/session                       │
│  - Provider 从不回写 lifecycle                             │
│  → 所有通信通过 Handle 的消息传递                           │
└────────────────────────────────────────────────────────────┘
```

**对应你架构文档中的四条不可越界箭头**：
1. Surface **从不直接** mutate Run state → 走 Handle 消息
2. Runtime **从不直接**写 memory/session → 走 CanWrite Handle
3. Provider **从不**回写 lifecycle → 只发 ProviderStatus 消息
4. 任何工具调用**最终**落到沙箱边界 → Actor 不能直接执行，通过 ToolCommand 消息

---

### 六、Actor 的错误处理与监督

#### 6.1 Erlang 的 "Let It Crash" 哲学

```
Supervisor Actor
  ├── RunManager Actor
  │     ├── Runtime Actor
  │     └── Provider Actor
  └── AuditLog Actor
```

**Erlang 的监督策略**：

| 策略 | 说明 | Agent 场景 |
|---|---|---|
| `one_for_one` | 只重启崩溃的 Actor | Provider 崩溃 → 只重启 Provider |
| `one_for_all` | 崩溃一个，重启所有 | Runtime 崩溃 → 重启整个 Run |
| `rest_for_one` | 重启崩溃的及其后面的 | 不太适合 Agent |

#### 6.2 Rust 中的监督模式

```rust
/// 简单的监督者：重启崩溃的 Actor
pub async fn supervise_run_manager(
    run: Run,
    cancel: CancellationToken,
) -> Result<RunOutcome> {
    let handle = RunManagerHandle::spawn(run);

    // 监督循环
    loop {
        tokio::select! {
            state = handle.get_state() => {
                match state? {
                    RunState::Terminal(reason) => {
                        // 正常终态 → 退出监督
                        return Ok(RunOutcome::from(reason));
                    }
                    _ => {
                        // 非终态 → 继续监督
                    }
                }
            }
            _ = cancel.cancelled() => {
                // 外部取消 → 通知 Actor
                handle.cancel(CancelReason::User).await?;
            }
        }
    }
}
```

---

### 七、CSP 在 Agent 中的应用

CSP 模式在 Agent 中主要用于**数据管道**——Provider 的流式响应处理：

```rust
use tokio::sync::mpsc;

/// Provider 流式 token → Runtime 处理 → UI 显示
/// 这是一个 CSP 风格的数据管道
pub async fn stream_pipeline(
    provider_rx: mpsc::Receiver<ProviderEvent>,
    runtime_tx: mpsc::Sender<RuntimeEvent>,
    ui_tx: mpsc::Sender<UIEvent>,
) {
    let mut provider_rx = provider_rx;

    while let Some(event) = provider_rx.recv().await {
        match event {
            ProviderEvent::Token(token) => {
                // 转发给 UI 显示
                let _ = ui_tx.send(UIEvent::Token(token)).await;
            }
            ProviderEvent::ToolCall(call) => {
                // 转发给 Runtime 处理
                let _ = runtime_tx.send(RuntimeEvent::ToolCall(call)).await;
            }
            ProviderEvent::Done => {
                let _ = runtime_tx.send(RuntimeEvent::TurnComplete).await;
                let _ = ui_tx.send(UIEvent::TurnComplete).await;
                break;
            }
            ProviderEvent::Error(e) => {
                let _ = runtime_tx.send(RuntimeEvent::Error(e)).await;
                break;
            }
        }
    }
}
```

**CSP 管道 vs Actor 的选择**：

| 场景 | 推荐模式 | 原因 |
|---|---|---|
| RunManager（状态管理） | Actor | 需要私有状态 + 串行处理 |
| Provider 流式响应 | CSP 管道 | 数据流转换，无状态 |
| UI 事件分发 | CSP 管道 | 扇出分发，无状态 |
| Memory 写入裁决 | Actor | 需要状态 + 裁决逻辑 |
| Audit Log 追加 | CSP 管道 | 简单的数据转发 |

---

### 八、常见陷阱

#### 陷阱 1：Actor 处理消息时阻塞

```rust
// 错误：Actor 主循环中执行阻塞操作
fn handle(&mut self, cmd: RunCommand) {
    match cmd {
        RunCommand::HeavyCompute => {
            std::thread::sleep(Duration::from_secs(10));  // 阻塞整个 Actor！
        }
    }
}

// 正确：用 spawn_blocking 或异步处理
fn handle(&mut self, cmd: RunCommand) {
    match cmd {
        RunCommand::HeavyCompute => {
            // 不在 Actor 内阻塞，而是发到后台
            // 结果通过另一个消息返回
        }
    }
}
```

#### 陷阱 2：无界邮箱导致 OOM

```rust
// 危险：无界 channel
let (tx, rx) = mpsc::unbounded_channel();
// 如果发送方比接收方快 → 内存爆炸

// 正确：有界 channel
let (tx, rx) = mpsc::channel(256);  // 背压！满了发送方会等待
```

#### 陷阱 3：oneshot 响应丢失

```rust
// 危险：Actor 处理消息时忘记回复
RunCommand::GetState { respond_to } => {
    // 忘记调用 respond_to.send(...)
    // 调用方会永远等待（或超时）
}

// 正确：每个 respond_to 都必须 send 或 drop
RunCommand::GetState { respond_to } => {
    let _ = respond_to.send(self.state.clone());  // 用 let _ = 忽略错误
}
```

#### 陷阱 4：Actor 之间循环等待

```
Actor A 发消息给 Actor B，等回复
Actor B 发消息给 Actor A，等回复
→ 死锁！

解决：Actor 不应该在处理消息时同步等待另一个 Actor 的回复
```

---

### 九、自测题

1. **Actor 模型的核心保证是什么？**
   - → 每个 Actor 的状态只能自己访问，串行处理消息，不需要锁

2. **Actor 和 CSP 的最大区别是什么？**
   - → Actor 有身份（消息发到地址），CSP 进程匿名（消息发到通道）。Actor 异步（邮箱），CSP 同步（rendezvous）

3. **为什么 RunManager 用 Actor 模式比 Arc<Mutex> 好？**
   - → 无锁、无竞态、状态转移天然原子、可测试性强

4. **Rust Actor 模式的三件套是什么？**
   - → Actor（私有状态 + 消息循环）、Message（命令枚举）、Handle（可克隆的公开 API）

5. **为什么 Actor 邮箱必须有界？**
   - → 防止发送方比接收方快导致 OOM。有界邮箱提供背压

---

### 十、推荐阅读与资源

| 顺序 | 资源 | 重点 |
|---|---|---|
| 1 | Carl Hewitt "Actor Model of Computation" 综述 | Actor 理论源头 |
| 2 | Alice Ryhl "Actors with Tokio" 演讲/博文 | Rust Actor 最佳实践 |
| 3 | Erlang OTP 设计原则 | 监督树、Let it crash |
| 4 | Tony Hoare "Communicating Sequential Processes" | CSP 理论源头 |
| 5 | Go 并发模式（Sameer Ajmani 演讲） | CSP 实践 |
| 6 | Rust Cookbook "Actor Pattern" | Rust Actor 代码模板 |

---

### 十一、三句话总结

1. **Actor 的核心保证：私有状态 + 串行处理 = 无锁无竞态——这就是 RunManager 应该是 Actor 的原因**
2. **Rust Actor = Message 枚举 + Actor 结构体（状态 + recv 循环）+ Handle（mpsc::Sender 封装）——三件套缺一不可**
3. **Actor 管状态，CSP 管数据流——RunManager 用 Actor，Provider 管道用 CSP，两者通过 channel 互补**
