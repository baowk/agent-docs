# Cancellation Propagation：取消必须可达

### 一、为什么 Agent 必须理解取消传播？

Agent 的取消不是"停一个任务"这么简单——它是一棵**传播树**：

```
用户按 Ctrl+C
  │
  ├──→ RunManager 收到取消
  │      ├──→ Runtime 取消当前 Turn
  │      │      ├──→ Provider Stream 断开连接
  │      │      └──→ Tool 子进程 发 SIGTERM
  │      │             └──→ 子进程的子进程（pip install）发 SIGTERM
  │      ├──→ Permission Wait 放弃等待
  │      └──→ Audit Log 刷盘后退出
  │
  └──→ 如果取消没有传播到子进程 → 僵尸进程 + 端口占用 + 临时文件残留
```

**取消传播失败的后果**：

| 现象 | 根因 |
|---|---|
| "端口被占用" | 子进程没有被取消，仍在监听 |
| "临时文件残留" | 子进程的清理逻辑没有执行 |
| "agent 卡住无法退出" | 有个 task 在无限等待，没有取消点 |
| "LLM 还在计费" | Provider stream 没有关闭连接 |
| "下次启动数据损坏" | 原子写中途被取消，临时文件没清理 |

---

### 二、两种取消模型

#### 2.1 协作式取消（Cooperative Cancellation）

```
生产者：做一步工作，检查"是否被取消了？"
消费者：设置取消标志，等待生产者自行退出

while !cancelled {
    do_step();
    check_cancel();  // ← 协作点
}
cleanup();
```

**特点**：
- 取消是**请求**，不是**命令**
- 生产者决定何时、如何退出
- 退出前可以清理资源
- 如果生产者不检查取消标志 → 永远无法取消

#### 2.2 抢占式取消（Preemptive Cancellation）

```
消费者：直接杀掉生产者（abort / SIGKILL）

生产者：没有机会清理资源
```

**特点**：
- 取消是**强制**的，立即生效
- 生产者无法清理资源
- 可能有资源泄漏
- 保证生产者一定会停止

#### 2.3 对比

| 维度 | 协作式 | 抢占式 |
|---|---|---|
| 安全性 | 高（可清理） | 低（资源可能泄漏） |
| 时效性 | 不确定（依赖检查频率） | 确定（立即） |
| 实现难度 | 需要在代码中插入检查点 | 直接 abort/kill |
| 适用层级 | async task | OS 进程 |
| 典型实现 | CancellationToken、Go context | JoinHandle::abort()、SIGKILL |

**Agent 的正确做法：先协作，后抢占**

```
1. 先发 SIGTERM / CancellationToken.cancel()  → 协作式（给 5 秒）
2. 等待超时后发 SIGKILL / JoinHandle::abort()   → 抢占式（强制）
```

---

### 三、Go 的 context —— 取消传播的经典实现

Go 的 `context.Context` 是取消传播的教科书实现，每个 Agent 开发者都应该理解。

#### 3.1 Context 树

```go
// 根 context（永不取消）
root := context.Background()

// 派生：可手动取消
ctx1, cancel1 := context.WithCancel(root)

// 派生：超时自动取消
ctx2, cancel2 := context.WithTimeout(ctx1, 30*time.Second)

// 派生：截止时间取消
ctx3, cancel3 := context.WithDeadline(ctx2, deadline)

// 规则：父取消 → 所有子取消
//       子取消 → 不影响父
cancel1()  // ctx1、ctx2、ctx3 全部取消
```

```
context 树：

Background()
  └── WithCancel → ctx1
        ├── WithTimeout(30s) → ctx2
        │     └── WithDeadline(deadline) → ctx3
        └── WithCancel → ctx4

cancel1() → ctx1, ctx2, ctx3, ctx4 全部取消
cancel2() → 只有 ctx2, ctx3 取消（ctx1, ctx4 不受影响）
```

#### 3.2 取消传播的机制

```go
func worker(ctx context.Context) {
    for {
        select {
        case <-ctx.Done():
            // 收到取消信号 → 清理并退出
            cleanup()
            return
        default:
            doStep()
        }
    }
}
```

**关键规则**：
1. **`ctx.Done()` 是只读 channel**——被取消方不能取消父
2. **`cancel()` 函数由创建者持有**——只有创建者能发取消
3. **`defer cancel()` 是必须的**——防止 context 泄漏
4. **Context 作为第一个参数传递**——跨 API 边界传播

#### 3.3 Go 的最佳实践

```go
func handleRequest(w http.ResponseWriter, r *http.Request) {
    // 1. 从请求创建 context
    ctx, cancel := context.WithTimeout(r.Context(), 30*time.Second)
    defer cancel()  // 必须！否则 context 泄漏

    // 2. 传递给子 goroutine
    result, err := search(ctx, query)
    if err != nil {
        // 3. 区分取消错误和其他错误
        if ctx.Err() == context.DeadlineExceeded {
            http.Error(w, "timeout", http.StatusGatewayTimeout)
            return
        }
        http.Error(w, err.Error(), http.StatusInternalServerError)
        return
    }

    renderResult(w, result)
}
```

---

### 四、Rust 的 CancellationToken —— Agent 的取消原语

#### 4.1 基本用法

```rust
use tokio_util::sync::CancellationToken;
use std::time::Duration;

async fn worker(cancel: CancellationToken) -> Result<()> {
    loop {
        // 方式 1：主动检查
        if cancel.is_cancelled() {
            cleanup().await;
            return Err("cancelled");
        }

        // 方式 2：await 取消信号
        tokio::select! {
            result = do_step() => result?,
            _ = cancel.cancelled() => {
                cleanup().await;
                return Err("cancelled");
            }
        }
    }
}

#[tokio::main]
async fn main() {
    let cancel = CancellationToken::new();

    // 启动 worker
    let handle = tokio::spawn(worker(cancel.clone()));

    // 5 秒后取消
    tokio::time::sleep(Duration::from_secs(5)).await;
    cancel.cancel();  // 通知所有 clone 的 token

    // 等待 worker 退出
    handle.await?;
}
```

#### 4.2 CancellationToken 的传播

```rust
use tokio_util::sync::CancellationToken;

/// Agent 的取消传播树
pub struct AgentCancellationToken {
    /// 根 token：用户取消 / Ctrl+C
    root: CancellationToken,
    /// Run token：单个 Run 的取消
    run: CancellationToken,
    /// Turn token：单个 Turn 的取消
    turn: CancellationToken,
    /// Tool token：单个工具执行的取消
    tool: CancellationToken,
}

impl AgentCancellationToken {
    /// 从根 token 创建传播树
    pub fn new(root: CancellationToken) -> Self {
        // 派生子 token
        let run = root.child_token();
        let turn = run.child_token();
        let tool = turn.child_token();

        Self { root, run, turn, tool }
    }

    /// 用户取消 → 取消所有
    pub fn user_cancel(&self) {
        self.root.cancel();
        // run, turn, tool 自动被取消（child_token 传播）
    }

    /// Run 超时 → 取消此 Run 及其子 token
    pub fn run_timeout(&self) {
        self.run.cancel();
        // turn, tool 自动被取消
        // root 不受影响
    }

    /// Tool 超时 → 只取消此 Tool
    pub fn tool_timeout(&self) {
        self.tool.cancel();
        // turn, run, root 不受影响
    }
}
```

**`child_token()` 的语义**：和 Go 的 `WithCancel` 一样——父取消 → 子取消，子取消 → 父不受影响。

#### 4.3 CancellationToken vs Go context 对比

| 维度 | Go context | Rust CancellationToken |
|---|---|---|
| 传播方向 | 父 → 子 | 父 → 子 |
| 子取消父 | 不可能 | 不可能 |
| 携带值 | 可以（WithValue） | 不可以 |
| 携带截止时间 | 可以（WithTimeout/Deadline） | 不可以（需自己组合） |
| 传递方式 | 函数第一个参数 | 函数参数 / clone |
| API 风格 | 派生新 context | child_token() |
| 取消检查 | `select { case <-ctx.Done() }` | `select! { _ = cancel.cancelled() }` |

---

### 五、取消传播的完整 Agent 实现

#### 5.1 两步终止协议（回顾 Layer 1）

```
取消传播链：

CancellationToken.cancel()          ← Rust 层（协作式）
  → SIGTERM → 子进程              ← OS 层（协作式）
    → 等待 5 秒
      → SIGKILL → 子进程          ← OS 层（抢占式）
```

#### 5.2 完整代码

```rust
use tokio_util::sync::CancellationToken;
use tokio::time::{timeout, Duration};
use tokio::process::Command;

/// Agent 的取消传播：从 CancellationToken 到 SIGTERM/SIGKILL
pub async fn run_tool_with_cancellation(
    cmd: &str,
    args: &[&str],
    cancel: CancellationToken,
) -> Result<ToolOutput> {
    // 启动子进程
    let mut child = Command::new(cmd)
        .args(args)
        .stdout(std::process::Stdio::piped())
        .stderr(std::process::Stdio::piped())
        // 设置进程组（Layer 1 知识）
        .process_group(0)
        .spawn()?;

    let pgid = child.id();  // 进程组 ID

    // 等待子进程完成或取消
    let result = tokio::select! {
        status = child.wait() => {
            // 子进程正常退出
            Ok(ToolOutput::from_status(status?))
        }
        _ = cancel.cancelled() => {
            // 收到取消信号 → 两步终止协议
            graceful_terminate(&mut child, pgid).await
        }
    };

    result
}

/// 两步终止：SIGTERM → 等待 → SIGKILL
async fn graceful_terminate(
    child: &mut tokio::process::Child,
    pgid: u32,
) -> Result<ToolOutput> {
    // Step 1: SIGTERM（协作式）
    // 杀整个进程组，而不是单个进程（Layer 1 知识）
    unsafe {
        libc::kill(-(pgid as i32), libc::SIGTERM);
    }

    // Step 2: 等待 5 秒
    match timeout(Duration::from_secs(5), child.wait()).await {
        Ok(Ok(status)) => {
            // 子进程优雅退出
            Ok(ToolOutput::from_status(status))
        }
        _ => {
            // Step 3: SIGKILL（抢占式）
            unsafe {
                libc::kill(-(pgid as i32), libc::SIGKILL);
            }
            let status = child.wait().await?;
            Ok(ToolOutput::from_status(status))
        }
    }
}
```

#### 5.3 取消传播的层级映射

```
Agent 层级              取消原语                   OS 层级
─────────────────────────────────────────────────────────────
User Ctrl+C         → CancellationToken.root    → SIGINT
  RunManager        → CancellationToken.run      → (无，Rust 层)
    Provider Stream → CancellationToken.turn      → HTTP 连接关闭
    Tool Process    → CancellationToken.tool      → SIGTERM/SIGKILL
      Sub-processes → (自动，process group)       → SIGTERM/SIGKILL
    Permission Wait → CancellationToken.turn      → (无，Rust 层)
    Audit Log       → CancellationToken.run       → (必须等刷盘)
```

**关键规则**：
1. **子 token 取消不影响父**——Tool 超时不会取消整个 Run
2. **父 token 取消传播到所有子**——用户取消会停止一切
3. **Audit Log 必须在最后**——取消传播到审计 Actor 时，它要先刷盘再退出
4. **进程组优于单进程**——SIGTERM 发给进程组，确保子进程的子进程也被终止

---

### 六、Cancel Safety（取消安全性）

#### 6.1 什么是 Cancel Safety？

在 Rust 中，`select!` 会在某个分支完成后 **drop** 其他分支的 future。如果被 drop 的 future 正在执行有副作用的操作，可能导致状态不一致。

```rust
// 危险：select! 中不取消安全的操作
tokio::select! {
    result = write_to_file(data) => {
        // 如果另一个分支先完成，write_to_file 被 drop
        // 文件可能写了一半！
    }
    _ = cancel.cancelled() => {}
}
```

#### 6.2 哪些操作是取消安全的？

| 操作 | 取消安全性 | 原因 |
|---|---|---|
| `tokio::net::TcpStream::read` | ✅ 安全 | 没有副作用 |
| `tokio::net::TcpStream::write` | ⚠️ 不安全 | 可能写了一部分 |
| `tokio::fs::write` | ⚠️ 不安全 | 可能写了一半 |
| `tokio::sync::mpsc::send` | ✅ 安全 | 要么发成功，要么没发 |
| `tokio::sync::mpsc::recv` | ✅ 安全 | 没有副作用 |
| `tokio::time::sleep` | ✅ 安全 | 没有副作用 |
| `tokio::process::Child::wait` | ✅ 安全 | 子进程不受影响 |

#### 6.3 如何确保取消安全

```rust
// 方式 1：将不安全操作放在 select! 外面
let data = prepare_data().await;  // select! 外
tokio::select! {
    result = write_to_file(&data) => result,
    _ = cancel.cancelled() => Err("cancelled"),
}

// 方式 2：使用 cancellation-safe 的替代 API
// 例如：用 send 而不是直接写 socket

// 方式 3：用 guard 确保清理
struct WriteGuard<'a> {
    file: &'a mut File,
    written: bool,
}

impl<'a> Drop for WriteGuard<'a> {
    fn drop(&mut self) {
        if !self.written {
            // 取消时删除临时文件
            // （但如果 drop 是因为 panic，可能不应该删）
        }
    }
}
```

---

### 七、Agent 各层的取消检查点

```rust
/// Agent 的取消检查点清单
async fn agent_turn(cancel: CancellationToken) -> Result<()> {
    // ① 启动前检查
    if cancel.is_cancelled() {
        return Err("cancelled before start");
    }

    // ② 发起 LLM 请求前检查
    if cancel.is_cancelled() {
        return Err("cancelled before LLM request");
    }

    // ③ LLM 流式响应中检查
    let mut stream = provider.stream(prompt).await?;
    loop {
        tokio::select! {
            token = stream.next() => {
                match token {
                    Some(t) => process_token(t)?,
                    None => break,
                }
            }
            _ = cancel.cancelled() => {
                stream.abort();  // 关闭 HTTP 连接
                return Err("cancelled during streaming");
            }
        }
    }

    // ④ 工具调用前检查
    if cancel.is_cancelled() {
        return Err("cancelled before tool execution");
    }

    // ⑤ 工具执行中检查（通过 process group + SIGTERM）
    let tool_output = run_tool_with_cancellation(tool, cancel.clone()).await?;

    // ⑥ 权限等待中检查
    tokio::select! {
        decision = permission_wait() => decision?,
        _ = cancel.cancelled() => return Err("cancelled during permission wait"),
    }

    // ⑦ 写入 memory 前检查
    if cancel.is_cancelled() {
        return Err("cancelled before memory write");
    }

    Ok(())
}
```

**检查点密度**：关键操作前后都要检查。遗漏检查点 = 取消传播断裂 = 泄漏。

---

### 八、常见陷阱

#### 陷阱 1：CancellationToken clone 但忘记检查

```rust
// 错误：传了 CancellationToken 但从不检查
async fn worker(cancel: CancellationToken) {
    loop {
        heavy_work().await;  // 永远不会响应取消！
    }
}

// 正确：在循环中检查
async fn worker(cancel: CancellationToken) {
    loop {
        tokio::select! {
            _ = heavy_work() => {},
            _ = cancel.cancelled() => {
                cleanup().await;
                return;
            }
        }
    }
}
```

#### 陷阱 2：取消后继续操作

```rust
// 错误：取消后还继续处理
async fn process(cancel: CancellationToken) {
    let data = fetch_data().await;  // 可能在取消后执行
    write_to_disk(data).await;      // 取消后写磁盘 → 可能损坏
}

// 正确：每步都检查
async fn process(cancel: CancellationToken) {
    if cancel.is_cancelled() { return; }
    let data = fetch_data().await?;
    if cancel.is_cancelled() { return; }  // 再次检查
    write_to_disk(data).await?;
}
```

#### 陷阱 3：abort 不是取消

```rust
// abort ≠ 取消
let handle = tokio::spawn(long_task());
handle.abort();  // 立即终止，没有清理机会

// 取消 = 协作式 + 超时后 abort
let cancel = CancellationToken::new();
let handle = tokio::spawn(long_task(cancel.clone()));
cancel.cancel();
match timeout(Duration::from_secs(5), handle).await {
    Ok(Ok(result)) => result,
    _ => {
        // 超时后强制 abort
        handle.abort();
        Err("force cancelled")
    }
}
```

#### 陷阱 4：select! 中不取消安全的写入

```rust
// 危险：select! 中直接写文件
tokio::select! {
    _ = async {
        file.write_all(&data).await.unwrap();  // 不取消安全！
    } => {},
    _ = cancel.cancelled() => {},
}

// 安全：先写临时文件，再 rename（原子写，Layer 1 知识）
let temp_path = format!("{}.tmp", path);
tokio::select! {
    _ = write_temp_and_rename(&temp_path, &path, &data) => {},
    _ = cancel.cancelled() => {
        // 清理临时文件
        let _ = tokio::fs::remove_file(&temp_path).await;
    }
}
```

---

### 九、自测题

1. **协作式取消和抢占式取消的区别？**
   - → 协作式：通知生产者"请退出"，生产者自行清理；抢占式：强制终止，无清理机会

2. **Go context 的取消传播方向是什么？**
   - → 只从父到子。子 context 取消不影响父

3. **CancellationToken 的 `child_token()` 有什么语义？**
   - → 和 Go WithCancel 一样：父 cancel → 子被 cancel，子 cancel → 父不受影响

4. **什么是 Cancel Safety？为什么 `TcpStream::write` 不取消安全？**
   - → 取消时不会导致状态不一致。write 可能写了一部分，drop 后数据丢失

5. **Agent 的两步终止协议是什么？**
   - → 先 CancellationToken（协作式）→ 等待 5 秒 → SIGTERM（OS 层协作式）→ 等待 → SIGKILL（抢占式）

---

### 十、推荐阅读与资源

| 顺序 | 资源 | 重点 |
|---|---|---|
| 1 | Yosh Wuyts "Async Cancellation I" | Rust 异步取消的理论基础 |
| 2 | Go Blog "Go Concurrency Patterns: Context" | context 传播的经典设计 |
| 3 | Oxide RFD 400 "Dealing with cancel safety" | 取消安全性的工程实践 |
| 4 | tokio-util CancellationToken 文档 | Rust 取消原语 API |
| 5 | Tokio "Cancellation" 章节 | cancel safety 清单 |
| 6 | Codex CLI 取消传播实现 | 生产级 Agent 代码 |

---

### 十一、三句话总结

1. **取消传播 = 父取消必须传递到所有子——遗漏一个检查点就有一个任务泄漏**
2. **先协作后抢占：CancellationToken → 等待 → SIGTERM → 等待 → SIGKILL——给清理机会，但不无限等**
3. **Cancel Safety 是 Rust select! 的暗坑——write 操作不取消安全，必须用原子写或 guard 保护**
