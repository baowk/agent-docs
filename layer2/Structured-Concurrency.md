# Structured Concurrency：Agent 的任务生命周期保证

### 一、为什么 Agent 必须理解结构化并发？

你的 agent 运行时会同时做很多事：

```
Agent Runtime
  ├── LLM Provider 流式响应（正在读 token）
  ├── 工具子进程执行（正在跑 bash 命令）
  ├── UI 事件循环（等待用户输入）
  ├── 超时计时器（工具执行 30 秒超时）
  └── 取消信号监听（用户按了 Ctrl+C）
```

**当用户取消时，你必须保证**：
- 所有子任务都被终止，不留"僵尸任务"
- 所有资源都被释放（管道、端口、临时文件）
- 状态机正确转移到 `Canceled` 终态
- 不会出现"取消操作本身卡住"的死锁

**非结构化并发的典型 bug**：
```
用户取消 → 主任务退出 → 子任务还在跑 → 子任务持有资源 → 
下次启动报"端口被占用" → 只能 kill -9 → 数据可能损坏
```

**结构化并发保证**：父任务退出前，所有子任务一定已经退出。就像函数返回前所有局部变量一定已经离开作用域。

---

### 二、从 goto 到 go：历史的重演

#### 2.1 goto 的问题

1968 年 Dijkstra 写了著名的 "Go To Statement Considered Harmful"。goto 的问题：

```
main:
  x = 1
  goto label_b      ← 控制流跳到别处
  x = 2             ← 这行永远不会执行？不确定！
label_b:
  print(x)          ← x 是 1 还是 2？不确定！
```

**goto 破坏了函数抽象**：调用一个函数时，你不知道它内部 goto 到了哪里，也不知道控制流何时回来。

#### 2.2 go 语句是完全一样的问题

```go
// Golang
go myfunc()   // 启动一个 goroutine，立即返回
```

**go 语句的语义**：控制流分叉——父继续执行，子跳到 `myfunc`。**子任务何时结束？不知道。子任务出错怎么办？不知道。父任务退出了子任务还在跑吗？不知道。**

这就是 Nathaniel J. Smith 的核心洞见：**go 语句是并发的 goto**。

#### 2.3 结构化编程的解决

结构化编程用 `if/for/while` 替代了 `goto`，保证了：

| 保证 | 含义 |
|---|---|
| **入口唯一** | 控制流只能从函数顶部进入 |
| **出口唯一** | 控制流只能从函数底部退出 |
| **词法作用域** | 变量的生命周期由代码结构决定 |

#### 2.4 结构化并发的对应

结构化并发用 **nursery / scope** 替代 `go`，保证了：

| 保证 | 含义 |
|---|---|
| **入口唯一** | 子任务只能在 nursery 块内创建 |
| **出口唯一** | nursery 块退出时，所有子任务一定已完成 |
| **错误传播** | 任一子任务出错 → 传播到父任务 |
| **取消传播** | 父任务取消 → 所有子任务被取消 |

---

### 三、Nursery 模式

#### 3.1 Python Trio 的 nursery（概念原型）

```python
async def main():
    async with trio.open_nursery() as nursery:
        nursery.start_soon(task_a)
        nursery.start_soon(task_b)
        nursery.start_soon(task_c)
    # ← 到这里时，task_a/b/c 一定全部完成
    # ← 如果任何一个出错，其余自动取消
```

**关键语义**：
1. `nursery` 块退出时，等待所有子任务完成
2. 任一子任务抛异常 → 取消其余子任务 → 传播异常
3. 不可能在 nursery 外部创建"逃逸"的任务

#### 3.2 Kotlin 的 structured concurrency

```kotlin
val scope = CoroutineScope(Dispatchers.Default)

scope.launch {
    // 所有子协程都在这个 scope 内
    val job1 = launch { taskA() }
    val job2 = launch { taskB() }
    // scope 取消时，job1 和 job2 自动取消
}
// scope 取消 → 所有子协程取消
```

#### 3.3 Rust 的现状：tokio::spawn 是非结构化的

```rust
// tokio::spawn 是 "go 语句"——非结构化
let handle = tokio::spawn(async {
    do_something().await;
});
// handle 被 drop 后，任务仍在运行！
// 没有任何机制保证任务在某个点完成
```

**Rust 目前没有原生的 nursery**，但可以通过组合实现。

---

### 四、Rust 中的结构化并发实践

#### 4.1 tokio::JoinSet —— 最接近 nursery 的 API

```rust
use tokio::task::JoinSet;

async fn run_tasks() -> Result<()> {
    let mut set = JoinSet::new();

    // 在 JoinSet 内启动子任务
    set.spawn(task_a());
    set.spawn(task_b());
    set.spawn(task_c());

    // 等待所有任务完成
    while let Some(result) = set.join_next().await {
        result??;  // 任一出错 → 其余自动 abort
    }

    Ok(())
}
// ← 到这里时，所有子任务一定已完成
```

**JoinSet 的保证**：
- `JoinSet` drop 时，所有未完成的任务被 abort
- 任一任务 panic → `join_next()` 返回 `JoinError::Panic`
- 任一任务出错 → 你可以选择 abort 其余任务

#### 4.2 tokio::select! —— 竞争等待

```rust
use tokio::time::{timeout, Duration};

async fn run_with_timeout() -> Result<()> {
    let result = tokio::select! {
        // 等待工具执行完成
        result = tool_execution() => {
            result
        }
        // 超时
        _ = tokio::time::sleep(Duration::from_secs(30)) => {
            Err("timeout")
        }
        // 用户取消
        _ = tokio::signal::ctrl_c() => {
            Err("cancelled")
        }
    };

    // ⚠️ select! 会 drop 未完成的分支！
    // 如果 tool_execution 被取消，它持有的资源可能不会释放
    result
}
```

**select! 的关键陷阱**：未中选的 future 被 **drop**，不是 **cancel**。

```
select! {
    r = task_a() => ...  // 如果 task_b 先完成，task_a 被 drop
    r = task_b() => ...  // 如果 task_a 先完成，task_b 被 drop
}

// drop future ≠ 优雅取消
// drop 只是释放 future 的内存
// 如果 future 内部持有子进程、网络连接、文件句柄
// 这些资源可能不会被正确清理！
```

**这就是你的架构文档中说的**：*"为什么 `select!` 里的 future 被 drop 时未必释放资源"*。

#### 4.3 正确的 select! 使用模式：CancellationToken

```rust
use tokio_util::sync::CancellationToken;

async fn run_with_cancellation() -> Result<()> {
    let cancel_token = CancellationToken::new();

    // 启动工具执行（传入 cancel token）
    let tool_handle = tokio::spawn(tool_execution(cancel_token.clone()));

    tokio::select! {
        result = tool_handle => {
            result??;
        }
        _ = tokio::time::sleep(Duration::from_secs(30)) => {
            // 超时 → 通知任务取消（而非直接 drop）
            cancel_token.cancel();
            // 等待任务响应取消
            let _ = tokio::time::timeout(
                Duration::from_secs(5),
                tool_handle
            ).await;
        }
        _ = tokio::signal::ctrl_c() => {
            // 用户取消 → 同样通知
            cancel_token.cancel();
            let _ = tokio::time::timeout(
                Duration::from_secs(5),
                tool_handle
            ).await;
        }
    }

    Ok(())
}

async fn tool_execution(cancel: CancellationToken) -> Result<()> {
    // 在关键点检查取消
    loop {
        if cancel.is_cancelled() {
            // 优雅清理
            cleanup().await;
            return Err("cancelled");
        }

        // 执行一步工作
        do_step().await?;

        // 也可以用 select! 在等待时响应取消
        tokio::select! {
            result = wait_for_io() => result?,
            _ = cancel.cancelled() => {
                cleanup().await;
                return Err("cancelled");
            }
        }
    }
}
```

#### 4.4 完整的 Agent 结构化并发框架

```rust
use tokio::task::JoinSet;
use tokio_util::sync::CancellationToken;
use std::time::Duration;

/// Agent 的结构化并发运行时
pub struct AgentRuntime {
    cancel: CancellationToken,
    timeout: Duration,
}

impl AgentRuntime {
    /// 在结构化作用域内运行一个 turn
    pub async fn run_turn(&self, turn: Turn) -> Result<TurnOutcome> {
        let mut tasks = JoinSet::new();

        // 任务 1：LLM 流式响应
        tasks.spawn(self.provider_stream(turn.clone()));

        // 任务 2：工具执行（如果有）
        if let Some(tool_call) = &turn.tool_call {
            tasks.spawn(self.execute_tool(tool_call.clone()));
        }

        // 任务 3：超时监控
        tasks.spawn(self.timeout_monitor());

        // 任务 4：取消信号监听
        tasks.spawn(self.cancel_monitor());

        // 等待：任一任务完成即检查结果
        while let Some(result) = tasks.join_next().await {
            match result {
                Ok(Ok(TaskResult::ProviderComplete(response))) => {
                    // LLM 响应完成 → 取消其余任务
                    tasks.abort_all();
                    return Ok(TurnOutcome::Response(response));
                }
                Ok(Ok(TaskResult::ToolComplete(result))) => {
                    // 工具执行完成 → 取消其余任务
                    tasks.abort_all();
                    return Ok(TurnOutcome::ToolResult(result));
                }
                Ok(Ok(TaskResult::Timeout)) => {
                    // 超时 → 取消其余任务
                    tasks.abort_all();
                    return Ok(TurnOutcome::Timeout);
                }
                Ok(Ok(TaskResult::Cancelled)) => {
                    // 用户取消 → 取消其余任务
                    tasks.abort_all();
                    return Ok(TurnOutcome::Cancelled);
                }
                Ok(Err(e)) => {
                    // 任务出错 → 取消其余 → 传播错误
                    tasks.abort_all();
                    return Err(e);
                }
                Err(e) => {
                    // 任务 panic → 取消其余 → 传播错误
                    tasks.abort_all();
                    return Err(anyhow!("Task panicked: {}", e));
                }
            }
        }

        Ok(TurnOutcome::NoResult)
    }

    async fn cancel_monitor(&self) -> Result<TaskResult> {
        self.cancel.cancelled().await;
        Ok(TaskResult::Cancelled)
    }

    async fn timeout_monitor(&self) -> Result<TaskResult> {
        tokio::time::sleep(self.timeout).await;
        Ok(TaskResult::Timeout)
    }
}
```

---

### 五、结构化并发 vs 非结构化并发

| 维度 | 非结构化（tokio::spawn） | 结构化（JoinSet + CancellationToken） |
|---|---|---|
| 子任务生命周期 | 不受父任务控制 | 父退出前子一定退出 |
| 错误传播 | 需手动处理 JoinHandle | 自动传播到父 |
| 取消传播 | 不自动传播 | CancellationToken 传播 |
| 资源泄漏 | 可能（子任务逃逸） | 不可能（JoinSet drop abort 所有） |
| 代码可读性 | 难以追踪任务关系 | 任务关系由代码结构体现 |
| 调试 | 难（"谁启动的这个任务？"） | 易（nursery 块就是边界） |

---

### 六、Agent 中的结构化并发映射

你的架构文档中 `RunManager` 的生命周期，天然需要结构化并发：

```
RunManager
  │
  ├── Nursery: Turn 执行
  │     ├── Provider Stream（LLM 流式响应）
  │     ├── Tool Execution（工具子进程）
  │     ├── Timeout Monitor（超时监控）
  │     └── Cancel Listener（取消信号）
  │
  ├── Nursery: Permission Wait
  │     ├── User Response（等待用户审批）
  │     └── Timeout（审批超时）
  │
  └── 保证：RunManager 退出时，所有 nursery 一定已完成
```

**违反结构化并发的后果**：

```
非结构化：
  RunManager 进入 Terminal 状态
  → 但 Provider Stream 还在跑
  → Stream 写入已关闭的管道
  → panic 或数据损坏

结构化：
  RunManager 进入 Terminal 状态前
  → Nursery 确保所有子任务已完成
  → 资源已释放
  → 安全进入 Terminal
```

---

### 七、常见陷阱

#### 陷阱 1：tokio::spawn 后不 await JoinHandle

```rust
// 错误：spawn 后丢弃 handle，任务变成"孤儿"
tokio::spawn(async {
    do_something().await;
});
// handle 被 drop → 任务仍在运行，但无法取消或等待

// 正确：要么在 JoinSet 中管理，要么 await handle
let handle = tokio::spawn(async { ... });
handle.await?;
```

#### 陷阱 2：select! 中未处理资源释放

```rust
// 错误：select! drop 未中选的 future，可能泄漏资源
tokio::select! {
    _ = long_running_task() => {}  // 如果超时分支先完成，此任务被 drop
    _ = tokio::time::sleep(Duration::from_secs(5)) => {}
}

// 正确：用 CancellationToken 让任务自行清理
let cancel = CancellationToken::new();
tokio::select! {
    _ = long_running_task(cancel.clone()) => {}
    _ = tokio::time::sleep(Duration::from_secs(5)) => {
        cancel.cancel();  // 通知任务取消
        // 然后等待任务清理完成
    }
}
```

#### 陷阱 3：JoinSet::abort_all 不保证优雅退出

```rust
// abort_all() 立即取消所有任务（相当于 SIGKILL）
// 任务没有机会清理资源

tasks.abort_all();

// 如果需要优雅退出：
while let Some(handle) = tasks.join_next().await {
    // 让任务自行完成（配合 CancellationToken）
}
```

#### 陷阱 4：在 async 函数中持有跨 await 的锁

```rust
// 错误：跨 await 持有 Mutex
let guard = mutex.lock().await;
some_async_operation().await;  // ← 此时仍持有锁
// 如果此任务被 cancel，锁可能永远不会释放！

// 正确：用 tokio::sync::Mutex 的MappedMutexGuard 或缩小锁范围
{
    let data = mutex.lock().await.clone();  // 克隆数据
    drop(guard);  // 立即释放锁
}
some_async_operation().await;  // 在锁外执行异步操作
```

---

### 八、自测题

1. **go 语句和 goto 语句的共性是什么？**
   - → 都是单向跳转，破坏了控制流的结构。goto 破坏了函数的入口/出口保证，go 破坏了任务的父子关系保证

2. **nursery 的核心保证是什么？**
   - → nursery 块退出时，所有子任务一定已完成；任一子任务出错则取消其余并传播错误

3. **为什么 `select!` drop future 不等于优雅取消？**
   - → drop 只是释放 future 的内存，不会执行清理逻辑（如关闭连接、终止子进程、释放锁）

4. **JoinSet 的 drop 行为是什么？**
   - → drop 时 abort 所有未完成的任务。等价于 SIGKILL，不是优雅取消

5. **CancellationToken 的作用是什么？为什么比直接 abort 好？**
   - → CancellationToken 是协作式取消：通知任务"请退出"，任务在合适时机自行清理后退出。比 abort（强制终止）更安全

---

### 九、推荐阅读与资源

| 顺序 | 资源 | 重点 |
|---|---|---|
| 1 | Nathaniel J. Smith "Notes on structured concurrency" | 核心思想来源，必读 |
| 2 | Roman Elizarov "Structured Concurrency" (KotlinConf) | Kotlin 视角但理论通用 |
| 3 | tokio JoinSet 文档 | Rust 结构化并发的实践 API |
| 4 | tokio-util CancellationToken 文档 | Rust 协作式取消 |
| 5 | Eric Niebler "Working with Asynchrony Generically" (CppCon) | 异步通用思路 |
| 6 | Codex CLI `session.rs` 取消传播 | 生产级 Agent 代码 |

---

### 十、三句话总结

1. **go 语句是并发的 goto——它破坏了任务的父子关系，导致子任务可能逃逸、泄漏资源、无法取消**
2. **结构化并发用 nursery/scope 替代 go 语句——保证父退出前子一定退出、错误自动传播、取消自动传递**
3. **Rust 中用 JoinSet + CancellationToken 实现结构化并发——JoinSet 保证生命周期，CancellationToken 保证优雅取消**
