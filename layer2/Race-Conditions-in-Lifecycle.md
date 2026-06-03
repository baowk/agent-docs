# Race Conditions in Lifecycle：终态的幂等与一致性

### 一、为什么 Agent 必须理解生命周期竞态？

Agent 的生命周期中有多个并发事件可能同时到达：

```
同一时刻可能发生的并发事件：

1. 工具执行完成（ToolComplete）+ 超时（Timeout）
   → RunManager 应该进入 ToolComplete 还是 Timeout？

2. 用户取消（Cancel）+ 工具执行完成（ToolComplete）
   → RunManager 应该进入 Canceled 还是 ToolComplete？

3. 两次权限请求同时到达
   → RunManager 的 CanWrite 裁决是否一致？

4. LLM 返回结果 + 网络断开
   → Provider 状态应该是 Complete 还是 Error？
```

**如果状态转移不是原子的**：

```
Thread A: 读 state = Running
Thread B: 读 state = Running
Thread A: 写 state = Canceled
Thread B: 写 state = ToolComplete
→ 最终状态不确定！取决于谁先写
→ 审计日志显示 Canceled，但实际状态是 ToolComplete
→ 或者反过来
```

**如果终态不是幂等的**：

```
取消操作执行两次：
  第一次：SIGTERM 子进程 → 子进程退出 → 清理临时文件
  第二次：SIGTERM 子进程 → 子进程已死 → PID 被复用 → 杀了错误的进程！
```

---

### 二、Happens-Before：并发推理的基础

#### 2.1 什么是 Happens-Before？

Lamport 1978 年提出的 **happens-before（→）** 关系是推理并发正确性的基础：

```
事件 A happens-before 事件 B（A → B）= A 的效果对 B 可见

规则：
1. 同一线程内：先执行的 → 后执行的
2. 同步操作：unlock → 后续的 lock
3. 传递性：A → B 且 B → C ⇒ A → C
```

#### 2.2 没有 Happens-Before 的场景

```
Thread A                    Thread B
─────────                   ─────────
data = 42;                  
ready = true;               
                            if ready {
                                print(data); // 可能打印 0！
                            }

问题：ready = true 和 data = 42 之间没有同步
Thread B 可能看到 ready = true 但 data 还是 0
→ 没有 happens-before 关系 → 结果不确定
```

#### 2.3 建立 Happens-Before

```
Thread A                    Thread B
─────────                   ─────────
data = 42;                  
ready.store(true, Release);  
                            if ready.load(Acquire) {
                                print(data); // 一定打印 42！
                            }

Release-Acquire 对建立 happens-before：
  ready.store(true, Release) → ready.load(Acquire)
  → data = 42 happens-before print(data)
```

#### 2.4 Agent 中的 Happens-Before

```
RunManager（Actor 内部，串行处理）：

Command 1: ToolComplete(result)  ──→ state = ToolComplete
Command 2: Timeout               ──→ state 已经是终态 → 忽略

Actor 模式天然保证 happens-before：
  所有命令串行处理，没有并发写
  → 不需要 memory ordering！
```

**这就是 Actor 模式的隐性好处**：串行处理 = 天然的 happens-before = 无竞态。

---

### 三、CAS（Compare-And-Swap）：无锁状态转移

#### 3.1 什么是 CAS？

```
CAS(addr, expected, desired):
  原子地：
    if *addr == expected:
      *addr = desired
      return Ok
    else:
      return Err(*addr)  // 返回当前值
```

**CAS 是无锁编程的基石**——所有无锁数据结构都基于它。

#### 3.2 用 CAS 实现原子状态转移

```rust
use std::sync::atomic::{AtomicU8, Ordering};

/// Agent 运行状态的原子表示
#[repr(u8)]
#[derive(Clone, Copy, PartialEq, Eq, Debug)]
enum RunState {
    Queued = 0,
    Running = 1,
    WaitingPermission = 2,
    WaitingTool = 3,
    // 终态
    Completed = 10,
    Canceled = 11,
    TimedOut = 12,
    Errored = 13,
}

impl RunState {
    fn is_terminal(self) -> bool {
        matches!(self, Self::Completed | Self::Canceled | Self::TimedOut | Self::Errored)
    }
}

/// 原子状态转移：只有合法转移才成功
struct AtomicRunState {
    inner: AtomicU8,
}

impl AtomicRunState {
    fn new(initial: RunState) -> Self {
        Self { inner: AtomicU8::new(initial as u8) }
    }

    /// CAS 状态转移——只有从 expected 转移才成功
    fn try_transition(&self, from: RunState, to: RunState) -> Result<RunState, RunState> {
        loop {
            let current = self.inner.load(Ordering::Acquire);
            let current_state = RunState::from_u8(current);

            if current_state != from {
                return Err(current_state);  // 当前状态不是期望的
            }

            // CAS：如果当前值仍然是 from，就替换为 to
            match self.inner.compare_exchange(
                from as u8,
                to as u8,
                Ordering::AcqRel,   // 成功时的 ordering
                Ordering::Acquire,  // 失败时的 ordering
            ) {
                Ok(_) => return Ok(to),
                Err(actual) => {
                    // CAS 失败——其他线程已经修改了状态
                    // 重新读取并重试
                    let actual_state = RunState::from_u8(actual);
                    if actual_state.is_terminal() {
                        return Err(actual_state);  // 已经是终态，不重试
                    }
                    // 否则继续重试
                }
            }
        }
    }

    /// 转移到终态——任何非终态都可以转移
    fn try_transition_to_terminal(&self, terminal: RunState) -> Result<RunState, RunState> {
        debug_assert!(terminal.is_terminal());

        loop {
            let current = self.inner.load(Ordering::Acquire);
            let current_state = RunState::from_u8(current);

            if current_state.is_terminal() {
                return Err(current_state);  // 已经是终态
            }

            match self.inner.compare_exchange(
                current,
                terminal as u8,
                Ordering::AcqRel,
                Ordering::Acquire,
            ) {
                Ok(_) => return Ok(terminal),
                Err(_) => continue,  // 重试
            }
        }
    }
}
```

#### 3.3 竞态场景的 CAS 解决

```
场景：Timeout 和 ToolComplete 同时到达

Thread A (Timeout):             Thread B (ToolComplete):
  CAS(Running → TimedOut)         CAS(Running → Completed)

只有一个会成功！
- 如果 A 先完成 CAS → state = TimedOut
  → B 的 CAS 失败（当前是 TimedOut ≠ Running）
  → B 收到 Err(TimedOut)，知道超时已经赢了

- 如果 B 先完成 CAS → state = Completed
  → A 的 CAS 失败
  → A 收到 Err(Completed)，知道工具已经完成

结果：终态唯一确定！
```

---

### 四、终态幂等性

#### 4.1 什么是幂等性？

**幂等（Idempotent）**：同一操作执行多次，效果和执行一次相同。

```
幂等操作：
  设置 state = Canceled       → 执行 N 次和 1 次效果相同
  删除临时文件                  → 文件已删则忽略
  关闭连接                      → 连接已关则忽略

非幂等操作：
  SIGTERM PID                  → PID 可能被复用，杀错进程
  计数器 ++                    → 执行 N 次结果是 N
  创建文件                      → 第二次可能覆盖
```

#### 4.2 终态幂等的核心规则

```
规则 1：终态只能设置一次
  try_transition_to_terminal() → Ok 或 Err(已经是终态)

规则 2：到达终态后所有操作都短路
  cancel() → 已终态 → return Ok(())  // 不报错，也不重复操作

规则 3：清理操作必须幂等
  kill_subprocess() → 已死 → return Ok(())  // 不 SIGTERM
  remove_temp_file() → 不存在 → return Ok(())
  close_connection() → 已关 → return Ok(())
```

#### 4.3 非幂等终态的灾难

```rust
// 危险：非幂等的取消
async fn cancel_run(run_id: RunId) -> Result<()> {
    let process = get_process(run_id).await?;
    // ⚠️ 如果调用两次：
    // 第一次：SIGTERM PID 12345 → 成功
    // 第二次：PID 12345 可能已被其他进程复用 → 杀错进程！
    unsafe { libc::kill(process.pid, libc::SIGTERM); }
    Ok(())
}

// 安全：幂等的取消
async fn cancel_run(run_id: RunId) -> Result<()> {
    // 先检查状态——如果已经是终态，短路返回
    let state = get_state(run_id).await?;
    if state.is_terminal() {
        return Ok(());  // 幂等：已取消，不重复操作
    }

    // CAS 设置终态——只有一个调用者会成功
    match try_transition_to_terminal(Canceled) {
        Ok(Canceled) => {
            // 只有 CAS 成功的调用者才执行清理
            let process = get_process(run_id).await?;
            unsafe { libc::kill(process.pid, libc::SIGTERM); }
            Ok(())
        }
        Err(already_terminal) => {
            // 其他调用者已经设置了终态
            Ok(())  // 幂等
        }
    }
}
```

---

### 五、Memory Ordering：Rust 原子操作的排序

#### 5.1 为什么需要 Memory Ordering？

```
CPU 和编译器会重排指令！

源代码顺序：                可能的实际执行顺序：
  data = 42;                  ready = true;
  ready = true;               data = 42;

在单线程中没问题（结果相同）
在多线程中可能是灾难（Thread B 看到 ready=true 但 data 还是 0）
```

#### 5.2 Rust 的五种 Ordering

| Ordering | 保证 | 开销 | 适用场景 |
|---|---|---|---|
| **Relaxed** | 无排序保证，只保证原子性 | 最低 | 计数器、统计 |
| **Release** | 之前的写对 Acquire 可见 | 中 | 写端（发布数据） |
| **Acquire** | 之后的读看到 Release 的写 | 中 | 读端（获取数据） |
| **AcqRel** | Acquire + Release | 中高 | 读写同一次操作（如 CAS） |
| **SeqCst** | 全局总序 | 最高 | 需要全局一致顺序 |

#### 5.3 Agent 状态转移用哪种 Ordering？

```rust
// 状态转移：CAS 用 AcqRel
self.inner.compare_exchange(
    from as u8,
    to as u8,
    Ordering::AcqRel,   // 成功：Release 写 + Acquire 读
    Ordering::Acquire,  // 失败：只需读当前值
)

// 读取状态：Acquire
let state = self.inner.load(Ordering::Acquire);

// 设置终态标志：Release
self.terminal.store(true, Ordering::Release);
```

**为什么不用 SeqCst？**
- SeqCst 保证全局总序，但 Agent 的状态转移不需要全局总序
- 只需要 "转移 A happens-before 转移 B"——AcqRel 足够
- SeqCst 在 x86 上开销不大，但在 ARM 上可能有显著性能影响

#### 5.4 Agent 场景的 Ordering 选择

```
场景                          Ordering        原因
─────────────────────────────────────────────────────────
状态转移 CAS                   AcqRel/Acquire  需要建立 happens-before
终态标志读取                   Acquire         需要看到 Release 的写
计数器（如审计条目数）          Relaxed         不需要排序保证
进度百分比                     Relaxed         近似值即可
终止信号（cancel flag）         Release/Acquire 需要确保清理代码可见
```

---

### 六、Wait 投递：等待终态的正确姿势

#### 6.1 问题：如何等待 Run 到达终态？

```
错误方式 1：忙等待
while !state.is_terminal() {
    tokio::time::sleep(Duration::from_millis(10)).await;
}
// 浪费 CPU，延迟 10ms

错误方式 2：condvar + timeout
// 复杂且容易出错

正确方式：通过 channel 通知
```

#### 6.2 事件驱动等待

```rust
use tokio::sync::watch;

/// RunManager 的终态等待
pub struct RunWaiter {
    state_rx: watch::Receiver<RunState>,
}

impl RunWaiter {
    /// 等待 Run 到达终态
    pub async fn wait_for_terminal(&mut self) -> RunState {
        loop {
            if self.state_rx.borrow().is_terminal() {
                return *self.state_rx.borrow();
            }
            // 等待状态变更
            if self.state_rx.changed().await.is_err() {
                // sender 被 drop → RunManager 已退出
                return *self.state_rx.borrow();
            }
        }
    }

    /// 等待终态，带超时
    pub async fn wait_for_terminal_with_timeout(
        &mut self,
        timeout: Duration,
    ) -> Result<RunState, Elapsed> {
        tokio::time::timeout(timeout, self.wait_for_terminal()).await
    }
}
```

#### 6.3 终态等待的竞态

```
场景：RunManager 刚转移到终态，Waiter 还没来得及 subscribe

Thread A (RunManager):         Thread B (Waiter):
  state = Completed             
  notify_all()                  
                                 subscribe()  ← 太晚！
                                 wait()       ← 永远等不到？

解决：先 subscribe，再检查状态
  subscribe()
  if state.is_terminal() { return }  // 已经是终态
  wait()  // 等待后续变更
```

```rust
/// 安全的终态等待：先 subscribe 再检查
pub async fn safe_wait_for_terminal(
    mut rx: watch::Receiver<RunState>,
) -> RunState {
    // 先检查当前状态
    if rx.borrow().is_terminal() {
        return *rx.borrow();
    }

    // 然后等待变更
    loop {
        if rx.changed().await.is_err() {
            return *rx.borrow();
        }
        if rx.borrow().is_terminal() {
            return *rx.borrow();
        }
    }
}
```

---

### 七、完整的 Agent 生命周期竞态防护

#### 7.1 状态机定义

```
合法状态转移：

Queued → Running
Running → WaitingPermission
Running → WaitingTool
Running → Completed (LLM 直接完成)
Running → Canceled
Running → TimedOut
Running → Errored
WaitingPermission → Running (批准)
WaitingPermission → Canceled
WaitingPermission → TimedOut
WaitingTool → Running (工具完成)
WaitingTool → Canceled
WaitingTool → TimedOut

终态：Completed / Canceled / TimedOut / Errored
  → 一旦到达终态，不可再转移
```

#### 7.2 Actor + CAS 双保险

```rust
/// Agent 生命周期管理——Actor 保证串行，CAS 保证原子
pub struct LifecycleManager {
    // 方式 1：Actor 模式（推荐）
    // 所有状态转移通过 Actor 串行处理 → 天然无竞态
    actor_handle: RunManagerHandle,

    // 方式 2：CAS 模式（用于 Actor 外部的快速检查）
    // 例如：在发送命令前快速检查是否已终态
    atomic_state: AtomicRunState,
}

impl LifecycleManager {
    /// 请求状态转移
    pub async fn request_transition(&self, transition: StateTransition) -> Result<RunState> {
        // 快速路径：CAS 检查
        if self.atomic_state.load().is_terminal() {
            return Err("already terminal");  // 短路，不发命令
        }

        // 慢路径：通过 Actor 处理（保证串行）
        self.actor_handle.transition(transition).await
    }

    /// Actor 内部的状态转移（串行，无竞态）
    fn handle_transition(&mut self, transition: StateTransition) -> Result<RunState> {
        let current = self.state;

        // 检查合法性
        let new_state = transition.apply(current)?;  // 非法转移返回 Err

        // 如果是终态，CAS 也更新（供快速路径检查）
        if new_state.is_terminal() {
            self.atomic_state.store(new_state);
        }

        self.state = new_state;

        // 记录审计日志
        self.audit.record(transition, current, new_state);

        // 如果是终态，通知所有等待者
        if new_state.is_terminal() {
            self.state_tx.send(new_state)?;
        }

        Ok(new_state)
    }
}
```

---

### 八、常见陷阱

#### 陷阱 1：先操作后设状态

```rust
// 错误：先杀进程，后设状态
async fn cancel(&self) {
    kill_subprocess().await;    // 如果这里 panic → 状态没更新
    self.state = Canceled;      // 永远到不了
}

// 正确：先设终态，后操作（操作必须幂等）
async fn cancel(&self) {
    match self.try_transition_to_terminal(Canceled) {
        Ok(Canceled) => {
            // 只有成功设终态的调用者才执行清理
            kill_subprocess().await;  // 幂等：已杀则忽略
        }
        Err(_) => {}  // 其他调用者已设终态
    }
}
```

#### 陷阱 2：终态后再操作

```rust
// 错误：到达终态后还执行操作
fn handle(&mut self, cmd: Command) {
    match cmd {
        Command::Cancel => {
            self.state = Canceled;
            // ⚠️ 如果有其他命令排队，它们还会被处理！
            // 下一条命令可能看到 state = Canceled 但还是执行了
        }
        Command::ToolResult(r) => {
            // 应该检查是否已终态！
            self.state = ToolComplete;  // 覆盖了 Canceled！
        }
    }
}

// 正确：每条命令处理前检查终态
fn handle(&mut self, cmd: Command) {
    if self.state.is_terminal() {
        return;  // 终态短路——所有后续命令直接忽略
    }
    match cmd {
        Command::Cancel => { self.state = Canceled; }
        Command::ToolResult(r) => { self.state = ToolComplete; }
    }
}
```

#### 陷阱 3：watch channel 的初始值

```rust
// 危险：subscribe 时状态可能已经变更
let (tx, rx) = watch::channel(RunState::Queued);
// ... RunManager 运行，状态变为 Completed ...
let mut rx2 = tx.subscribe();  // 新的订阅者
// rx2 看到的是 Completed（watch 保留最新值）→ OK

// 但如果用 mpsc：
let (tx, mut rx) = mpsc::channel(32);
// ... 发送了很多消息 ...
let mut rx2 = ???  // mpsc 不支持 subscribe！
```

#### 陷阱 4：用 Mutex 保护状态但忘记通知

```rust
// 错误：设了状态但没通知等待者
let mut state = self.mutex.lock().await;
*state = Canceled;
drop(state);
// 等待者还在等 → 永远阻塞

// 正确：设状态后通知
let mut state = self.mutex.lock().await;
*state = Canceled;
drop(state);
self.condvar.notify_all();  // 或 self.state_tx.send(Canceled)
```

---

### 九、自测题

1. **Happens-Before 关系的三条规则是什么？**
   - → 同线程内顺序、同步操作建立、传递性

2. **为什么 Actor 模式天然避免生命周期竞态？**
   - → Actor 串行处理所有命令，天然 happens-before，无并发写

3. **CAS 解决竞态的核心原理是什么？**
   - → 原子地比较并交换，只有一个线程/任务能成功，失败者知道当前状态

4. **终态幂等的三个规则是什么？**
   - → 终态只设一次、到达终态后所有操作短路、清理操作本身必须幂等

5. **为什么先设终态再执行清理？**
   - → 如果先执行清理后设状态，清理可能 panic 导致状态未更新。先设终态保证只有一次清理执行，且清理操作幂等

---

### 十、推荐阅读与资源

| 顺序 | 资源 | 重点 |
|---|---|---|
| 1 | Lamport "Time, Clocks, and the Ordering of Events" | happens-before 的源头 |
| 2 | Rust Nomicon "Atomic Operations" | Rust memory ordering 详解 |
| 3 | Herb Sutter "atomic Weapons" 演讲 | hardware memory model 深度 |
| 4 | "The Art of Multiprocessor Programming" | CAS / 无锁编程教科书 |
| 5 | Paul McKenney "Memory Barriers" | Linux 内核视角的 memory ordering |
| 6 | Codex CLI lifecycle 实现 | 生产级 Agent 状态机 |

---

### 十一、三句话总结

1. **生命周期竞态 = 多个并发事件同时到达时状态转移不确定——CAS 保证只有一个成功，终态幂等保证重复操作安全**
2. **Actor 串行处理是天然的抗竞态方案——但 Actor 外部的快速检查需要 CAS + 正确的 memory ordering**
3. **先设终态再清理、终态短路所有后续命令、清理操作必须幂等——这三条规则是你的 lifecycle 不会出 bug 的底线**
