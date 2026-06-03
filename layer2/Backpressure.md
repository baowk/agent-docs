# Backpressure：Agent 的流控生命线

### 一、为什么 Agent 必须理解背压？

Agent 运行时中有多个速度不匹配的生产者-消费者对：

```
速度不匹配的场景：

1. LLM Provider → UI
   Provider 每秒吐 50+ tokens
   UI 渲染（尤其是 TUI）每秒只能处理 30 帧
   → Token 堆积在内存中 → OOM

2. Tool 子进程 → Runtime
   子进程 stdout 大量输出（如 find / 的结果）
   Runtime 逐行解析 + 权限检查
   → 管道缓冲区满 → 子进程被 SIGPIPE 杀死 → 数据丢失

3. 用户输入 → Agent
   用户快速输入多条消息
   Agent 一次只能处理一条
   → 消息堆积 → 响应延迟越来越大

4. Audit Log → 磁盘
   每次状态转移都写审计日志
   磁盘 I/O 偶尔卡顿
   → 日志堆积在内存 → 最终 OOM
```

**没有背压的后果**：

```
Provider 吐 token → 塞入 channel → channel 满了
  → 用 unbounded channel？→ 内存无限增长 → OOM
  → 用 bounded channel 但不 await？→ 消息丢失
  → 用 bounded channel 且 await？→ Provider 被阻塞 → 超时
  → 怎么选？这就是背压问题
```

---

### 二、什么是背压？

**背压（Backpressure）**：当消费者处理不过来时，通过某种机制告知生产者"慢一点"，防止系统被淹没。

```
无背压：
Producer ──→ [msg1, msg2, msg3, msg4, ...无限增长...] ──→ Consumer (慢)

有背压：
Producer ──→ [msg1, msg2, msg3] ──→ Consumer (慢)
              ↑ 满了！
Producer 收到"满了"信号 → 等待 / 丢弃 / 降级
```

**背压的三种策略**：

| 策略 | 行为 | 适用场景 |
|---|---|---|
| **等待（Await）** | 生产者阻塞直到有空间 | 不能丢数据（审计日志） |
| **丢弃（Drop）** | 丢弃最新或最旧的消息 | 可以丢数据（UI token） |
| **降级（Downsample）** | 合并/采样减少消息量 | 流式数据（token 批量渲染） |

---

### 三、Rust 中的背压原语

#### 3.1 Bounded mpsc Channel —— 最基本的背压

```rust
use tokio::sync::mpsc;

// 创建有界 channel，容量 32
let (tx, mut rx) = mpsc::channel::<Token>(32);

// 生产者：send 会 await（自动背压）
tokio::spawn(async move {
    for token in produce_tokens() {
        // channel 满了 → send.await 会挂起生产者
        // 这就是背压！
        if tx.send(token).await.is_err() {
            break; // 接收方已关闭
        }
    }
});

// 消费者
tokio::spawn(async move {
    while let Some(token) = rx.recv().await {
        render(token).await; // 处理慢 → channel 满 → 生产者被背压
    }
});
```

**关键**：`send().await` 就是背压。channel 满了，生产者自动等待。

#### 3.2 Unbounded Channel —— 没有背压，危险

```rust
let (tx, mut rx) = mpsc::unbounded_channel::<Token>();

// send 不会 await → 永远成功 → 没有背压
tokio::spawn(async move {
    for token in produce_tokens() {
        tx.send(token).unwrap(); // 永远成功！channel 无限增长！
    }
});

// 如果消费慢 → 内存爆炸
```

**唯一安全的用途**：消息速率有严格上限且消费者永远跟得上（如配置变更通知）。

#### 3.3 try_send —— 非阻塞发送 + 自定义策略

```rust
let (tx, mut rx) = mpsc::channel::<Token>(32);

tokio::spawn(async move {
    for token in produce_tokens() {
        match tx.try_send(token) {
            Ok(()) => {} // 发送成功
            Err(mpsc::error::TrySendError::Full(token)) => {
                // channel 满了！选择你的策略：
                
                // 策略 A：丢弃最新（最简单的背压）
                // 直接丢弃，不做任何事
                
                // 策略 B：等待 + 超时
                // tokio::time::timeout(
                //     Duration::from_millis(100),
                //     tx.send(token)
                // ).await
                
                // 策略 C：降级（合并 token）
                // 将 token 缓存到本地，下次一起发送
            }
            Err(mpsc::error::TrySendError::Closed(_)) => {
                break; // 接收方已关闭
            }
        }
    }
});
```

#### 3.4 tokio::sync::watch —— 只保留最新值

```rust
use tokio::sync::watch;

// watch channel：只保留最新值，旧值自动覆盖
let (tx, rx) = watch::channel(RunState::Queued);

// 生产者：send 覆盖旧值，永远不阻塞
tx.send(RunState::Running).unwrap();
tx.send(RunState::Running).unwrap(); // 旧的 Running 被覆盖，无堆积

// 消费者：只看到最新值
if rx.changed().await.is_ok() {
    let state = rx.borrow();
    // 一定是最新状态
}
```

**适用场景**：状态通知（RunState 变更）。消费者不需要看到每一次变更，只需要最新状态。

---

### 四、Agent 中的背压实战

#### 4.1 Provider Token Stream → UI 的背压

```
LLM Provider 速度：~50 tokens/s
TUI 渲染速度：~30 fps
→ Provider 比 UI 快

策略：降级（批量渲染）
```

```rust
use tokio::sync::mpsc;
use tokio::time::{interval, Duration};

/// Provider token 流的背压处理
pub struct TokenStream {
    rx: mpsc::Receiver<Token>,
    buffer: Vec<Token>,    // 累积 token 用于批量渲染
    render_interval: Duration,
}

impl TokenStream {
    pub fn new(rx: mpsc::Receiver<Token>) -> Self {
        Self {
            rx,
            buffer: Vec::with_capacity(64),
            render_interval: Duration::from_millis(33), // ~30fps
        }
    }

    /// 消费 token 并批量渲染
    pub async fn run(&mut self, ui: &mut dyn UI) {
        let mut tick = interval(self.render_interval);

        loop {
            tokio::select! {
                // 接收 token
                Some(token) = self.rx.recv() => {
                    self.buffer.push(token);
                    // 不立即渲染！累积到下一个 tick
                }
                // 渲染 tick
                _ = tick.tick() => {
                    if !self.buffer.is_empty() {
                        // 批量渲染——一次渲染多个 token
                        ui.render_tokens(&self.buffer);
                        self.buffer.clear();
                    }
                }
                else => {
                    // channel 关闭
                    if !self.buffer.is_empty() {
                        ui.render_tokens(&self.buffer);
                    }
                    break;
                }
            }
        }
    }
}
```

**效果**：Provider 每秒 50 token，UI 每 33ms 渲染一次，每次渲染 ~1.7 token。Token 不会堆积——在 channel 满之前就被消费了。

#### 4.2 Tool 子进程 stdout → Runtime 的背压

```
子进程输出速度：可能非常高（find / 的结果）
Runtime 解析速度：受权限检查限制
→ 子进程比 Runtime 快

策略：等待（bounded channel 自动背压）+ 超时
```

```rust
use tokio::process::Command;
use tokio::sync::mpsc;

/// 工具子进程的背压安全输出读取
pub async fn run_tool_with_backpressure(
    cmd: &str,
    args: &[&str],
    output_tx: mpsc::Sender<ToolOutputLine>,
) -> Result<()> {
    let mut child = Command::new(cmd)
        .args(args)
        .stdout(std::process::Stdio::piped())
        .stderr(std::process::Stdio::piped())
        .spawn()?;

    let stdout = child.stdout.take().unwrap();
    let reader = tokio::io::BufReader::new(stdout);

    // 逐行读取子进程输出
    let mut lines = reader.lines();
    while let Some(line) = lines.next_line().await? {
        // send().await = 背压
        // 如果 output_tx 满了（Runtime 处理不过来），
        // 这里会阻塞 → 子进程 stdout 管道满 → 子进程被 OS 挂起
        // 这就是 OS 级别的背压！
        if output_tx.send(ToolOutputLine::Stdout(line)).await.is_err() {
            // Runtime 已关闭 → 终止子进程
            child.kill().await?;
            break;
        }
    }

    let status = child.wait().await?;
    Ok(())
}
```

**关键洞察**：bounded channel 的背压会通过管道传播到子进程。当 channel 满了：
1. `send().await` 挂起 → 子进程 stdout 管道缓冲区填满
2. 子进程的 `write()` 阻塞 → 子进程被 OS 挂起
3. 子进程暂停输出 → 不会 OOM

**但如果用 unbounded channel**：channel 无限增长 → OOM。

#### 4.3 用户输入队列的背压

```
用户输入速度：不可控
Agent 处理速度：受 LLM 响应时间限制（可能 10s+）
→ 用户可能比 Agent 快

策略：丢弃中间消息（只处理最新）
```

```rust
use tokio::sync::mpsc;

/// 用户输入的背压处理——只处理最新消息
pub async fn handle_user_input(
    mut input_rx: mpsc::Receiver<UserMessage>,
    agent: &mut Agent,
) -> Result<()> {
    while let Some(msg) = input_rx.recv().await {
        // 在处理前，排空队列中所有待处理消息
        // 只保留最新的一条
        let mut latest = msg;
        while let Ok(next) = input_rx.try_recv() {
            latest = next; // 丢弃旧消息
        }

        // 处理最新消息
        agent.handle_message(latest).await?;
    }
    Ok(())
}
```

#### 4.4 Audit Log 的背压——不能丢数据

```
审计日志速度：每次状态转移 1 条
磁盘 I/O 速度：偶尔卡顿
→ 日志不能丢

策略：等待（bounded + await）+ 超时告警
```

```rust
use tokio::sync::mpsc;
use tokio::time::timeout;
use std::time::Duration;

/// 审计日志的背压——绝不能丢数据
pub async fn audit_writer(
    mut rx: mpsc::Receiver<AuditEntry>,
    file: &mut tokio::fs::File,
) -> Result<()> {
    while let Some(entry) = rx.recv().await {
        // 写入磁盘——如果磁盘慢，send 端会被背压
        let json = serde_json::to_string(&entry)?;
        file.write_all(json.as_bytes()).await?;
        file.write_all(b"\n").await?;
    }
    // 确保 flush
    file.flush().await?;
    Ok(())
}

/// 发送端——带超时告警
pub async fn send_audit(
    tx: &mpsc::Sender<AuditEntry>,
    entry: AuditEntry,
) -> Result<()> {
    // 等待发送，但设置超时告警
    match timeout(Duration::from_secs(5), tx.send(entry)).await {
        Ok(Ok(())) => Ok(()),
        Ok(Err(_)) => Err(anyhow!("Audit channel closed")),
        Err(_) => {
            // 超时！说明审计日志写入太慢
            // 这是严重问题——审计日志不能丢
            // 但我们仍然等待（不丢弃）
            tracing::error!("Audit backpressure: channel full for >5s");
            tx.send(entry).await?; // 继续等待
            Ok(())
        }
    }
}
```

---

### 五、四种 Tokio Channel 的背压特性

| Channel 类型 | 容量 | 背压 | 适用 Agent 场景 |
|---|---|---|---|
| `mpsc::channel(n)` | n 条 | 有（send.await 挂起） | Tool 输出、审计日志 |
| `mpsc::unbounded_channel()` | 无限 | 无（永不阻塞） | 仅限速率可控的通知 |
| `watch::channel(init)` | 1（覆盖写） | 有（send 返回是否有人读） | RunState 变更通知 |
| `broadcast::channel(n)` | n 条/接收者 | 部分（慢接收者被 lagged） | 多 UI 监听同一 Run |
| `oneshot::channel()` | 1（一次性） | 无（只发一次） | Actor 请求-响应 |

**broadcast 的 lagged 陷阱**：

```rust
use tokio::sync::broadcast;

let (tx, _) = broadcast::channel::<Token>(100);

// 慢接收者
let mut rx1 = tx.subscribe();
// 快接收者
let mut rx2 = tx.subscribe();

// 如果 rx1 太慢，channel 中旧消息被覆盖
// rx1 会收到 Err(RecvError::Lagged(n))
// n = 被丢弃的消息数量
```

**broadcast 适合**：多 UI 同时看同一个 Run 的 token 流。慢的 UI 会丢 token，但这是可接受的。

---

### 六、Channel 容量选择指南

| 场景 | 推荐容量 | 原因 |
|---|---|---|
| Provider Token → UI | 64-256 | token 小、频率高、可降级 |
| Tool stdout → Runtime | 32-64 | 行可能大、需完整处理 |
| Audit Log → Writer | 1024+ | 不能丢、但频率低 |
| User Input → Agent | 8-16 | 用户不太可能连续发很多 |
| RunState → Watchers | 1 (watch) | 只需最新状态 |
| Command → Actor | 64-256 | 取决于并发度 |

**经验法则**：
- 容量太小 → 生产者频繁阻塞 → 吞吐下降
- 容量太大 → 延迟增加 + 内存浪费
- 从 32 开始，压测后调整

---

### 七、常见陷阱

#### 陷阱 1：unbounded channel 导致 OOM

```rust
// 危险！
let (tx, rx) = mpsc::unbounded_channel();

// 如果 Provider 吐 token 比消费快 → channel 无限增长 → OOM
// 几乎所有 OOM bug 的根源都是 unbounded channel
```

#### 陷阱 2：select! 中的 recv 丢失消息

```rust
// 危险：select! 分支没中选时，recv 的消息可能丢失
loop {
    tokio::select! {
        msg = input_rx.recv() => {
            // 处理 msg
        }
        _ = tokio::time::sleep(Duration::from_secs(1)) => {
            // 超时——但 input_rx 中可能有消息被跳过！
        }
    }
}

// 正确：先 recv，再 select
loop {
    let msg = input_rx.recv().await;
    // 然后在处理中 select
}
```

#### 陷阱 3：广播 channel 的 Lagged 错误未处理

```rust
// 错误：忽略 Lagged 错误
loop {
    match rx.recv().await {
        Ok(msg) => process(msg),
        Err(broadcast::error::RecvError::Lagged(n)) => {
            // 丢了 n 条消息！
            // 必须处理：重同步状态或通知用户
            tracing::warn!("Dropped {} messages", n);
        }
        Err(_) => break,
    }
}
```

#### 陷阱 4：在 Actor 中用 unbounded channel 做 Handle

```rust
// 危险：Actor 的 Handle 用 unbounded
let (tx, rx) = mpsc::unbounded_channel();

// 如果多个地方同时发命令 → Actor 的邮箱无限增长 → OOM

// 正确：Actor Handle 一定用 bounded
let (tx, rx) = mpsc::channel(256);
// 满了 → 发送方 await → 自然背压
```

---

### 八、自测题

1. **什么是背压？为什么 Agent 需要它？**
   - → 消费者处理不过来时通知生产者减速。Agent 有多个速度不匹配的生产者-消费者对

2. **bounded channel 的 `send().await` 和 `try_send()` 的区别是什么？**
   - → send.await 在 channel 满时挂起（自动背压）；try_send 在满时立即返回错误（需自定义策略）

3. **为什么 unbounded channel 几乎总是错误的选择？**
   - → 没有背压，消费者慢时 channel 无限增长，最终 OOM

4. **watch channel 适合什么场景？**
   - → 只需最新状态的场景（RunState 变更通知），旧值自动覆盖，无堆积

5. **Tool 子进程的 stdout 通过 bounded channel 传给 Runtime 时，背压如何传播？**
   - → channel 满 → send.await 挂起 → stdout 管道满 → 子进程 write() 阻塞 → OS 挂起子进程

---

### 九、推荐阅读与资源

| 顺序 | 资源 | 重点 |
|---|---|---|
| 1 | Tokio Tutorial "Channels" | bounded vs unbounded，基础中的基础 |
| 2 | Tokio mpsc API 文档 | try_send / send / send_timeout 的区别 |
| 3 | "Reactive Streams" 规范 (JVM) | 背压的理论模型，跨语言通用 |
| 4 | Go channel 缓冲策略 | CSP 视角的背压 |
| 5 | Reactor Pattern (Doug Lea) | 事件驱动中的流控 |
| 6 | Codex CLI token 渲染逻辑 | 生产级 Agent 的背压实现 |

---

### 十、三句话总结

1. **背压 = 消费者告诉生产者"慢一点"——没有它，慢消费者会让 channel 无限增长直到 OOM**
2. **Rust 中 bounded channel 的 `send().await` 就是背压——满了自动挂起生产者，这是最简单也最安全的机制**
3. **四种策略对应四种场景：等待（审计日志）、丢弃（用户输入）、降级（UI token 渲染）、覆盖（状态通知）——选错策略比没有背压更危险**
