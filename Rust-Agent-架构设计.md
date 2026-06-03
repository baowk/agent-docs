# Rust Agent 架构设计文档

> 本文档是项目的唯一技术蓝图。所有实现决策以本文为准。

---

## 一、设计宣言与约束

### 1.1 六条第一性原理

1. **Run 是唯一的一等生命周期实体** — session / turn / task / message 全部是 Run 的投影
2. **控制面追求确定性，运行时追求聪明** — lifecycle 必须笨、必须可证；intelligence 留给 runtime
3. **沙箱是 OS 级，不是 prompt 级** — 提示词不能用作安全边界
4. **不可表达的非法状态** — 状态机用类型系统表达，能在编译期阻止的事不放到运行期
5. **Provider 是物理边界** — Provider 崩了，lifecycle 继续；lifecycle 崩了，audit 仍可读
6. **Audit 是 feature 不是 config** — 每个决策（取消、降级、拒绝、超时）都留 reason code

### 1.2 硬约束

| 约束 | 说明 |
|---|---|
| 语言 | Rust (edition 2021, MSRV 1.75+) |
| Surface | CLI only（MVP 到 P1 结束只有 CLI） |
| 平台 | macOS (x86_64 + aarch64), Linux (x86_64 + aarch64), Windows 8+ (x86_64) |
| 异步运行时 | tokio multi-thread |
| 存储 | SQLite (WAL mode) |
| 最小 Provider | 统一 Provider trait，P1 先实现 OpenAI，P2 加 Anthropic + Local |

### 1.3 不做清单（所有阶段明确排除）

| 不做 | 理由 |
|---|---|
| GUI / TUI / Web UI (P1) | Surface adapter 留给后续阶段 |
| Prompt-as-permission | 提示词不可作为安全边界 |
| 模型决定权限 | 权限是契约层，不是语义层 |
| In-process 多 agent 共享内存 | Subagent 走独立 runtime + capability snapshot |
| Marketplace / 插件商店 | 引入信任和发版问题 |
| Fallback 路径 | Fail-closed，留诊断而不留兜底 |
| "智能取消" | 取消是 deterministic 的，由 source + reason 决定 |

---

## 二、Workspace 与 Crate 划分

### 2.1 目录结构

```
agent/
├── Cargo.toml              # workspace root
├── Cargo.lock
├── config/                  # 默认配置模板
│   ├── default.toml
│   └── permissions.toml
├── crates/
│   ├── agent-core/          # 生命周期状态机
│   ├── agent-runtime/       # Turn 执行引擎
│   ├── agent-provider/      # LLM Provider 驱动
│   ├── agent-sandbox/       # OS 沙箱抽象 + 三平台
│   ├── agent-tools/         # 内置工具集
│   ├── agent-memory/        # Memory 分级 + CanWrite
│   ├── agent-store/         # SQLite 存储层
│   ├── agent-audit/         # Event sourcing + Replay
│   ├── agent-skills/        # WASM 插件宿主 (P3)
│   ├── agent-config/        # 配置 + Permission DSL
│   └── agent-cli/           # CLI 入口 (bin crate)
└── tests/                   # workspace-level 集成测试
```

### 2.2 Crate 依赖关系（DAG）

```
agent-cli
  ├── agent-core
  ├── agent-runtime
  ├── agent-config
  └── agent-store

agent-runtime
  ├── agent-core (types only)
  ├── agent-provider
  ├── agent-tools
  └── agent-sandbox

agent-tools
  ├── agent-core (types only)
  └── agent-sandbox

agent-memory
  ├── agent-core (types only)
  └── agent-store

agent-audit
  ├── agent-core (types only)
  └── agent-store

agent-provider
  └── agent-core (types only)

agent-sandbox
  └── agent-core (types only)

agent-store
  └── (无内部依赖)

agent-config
  └── agent-core (types only)

agent-skills (P3)
  ├── agent-core (types only)
  └── agent-sandbox
```

### 2.3 各 Crate 职责

| Crate | 职责 | Phase |
|---|---|---|
| `agent-core` | Run/RunState/AuditEvent/Capability 等核心类型，零业务逻辑 | P1 |
| `agent-runtime` | RunManager 状态机、Turn 调度、Permission 匹配 | P1 |
| `agent-provider` | 统一 Provider trait + OpenAI/Anthropic/Local 实现 + streaming + tool_use 协议适配 | P1 |
| `agent-sandbox` | 沙箱抽象层 + macOS/Linux/Windows 具体实现 | P1 |
| `agent-tools` | 内置工具 trait + read/write/grep/shell 实现 | P1 |
| `agent-store` | SQLite 连接池、schema migration、CRUD | P1 |
| `agent-memory` | CanWrite 裁决、Memory 分级、provenance 标记 | P2 |
| `agent-audit` | Event append、Replay engine、Snapshot | P2 |
| `agent-config` | TOML 解析、Permission DSL、runtime config | P1 |
| `agent-cli` | clap 命令解析、streaming 输出、signal 处理 | P1 |
| `agent-skills` | wasmtime 宿主、skill manifest、capability 注入 | P3 |

---

## 三、核心类型设计

### 3.1 Run — 唯一生命周期实体

```rust
// agent-core/src/run.rs

use std::time::Instant;

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct RunId(pub uuid::Uuid);

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct SessionId(pub uuid::Uuid);

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct WaitId(pub uuid::Uuid);

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum RunKind {
    Chat,           // 交互式对话
    CliExec,        // 单次命令执行
    Background,     // 后台任务
    Probe,          // 探测（dry-run）
}

#[derive(Debug, Clone)]
pub struct Run {
    pub id: RunId,
    pub kind: RunKind,
    pub session_id: Option<SessionId>,
    pub state: RunState,
    pub created_at: Instant,
    pub audit: Vec<AuditEvent>,
}
```

### 3.2 RunState — 编译期阻止非法转移

```rust
// agent-core/src/state.rs

#[derive(Debug, Clone, PartialEq, Eq)]
pub enum RunState {
    Queued,
    Running {
        provider_phase: ProviderPhase,
        turn_id: u64,
        last_progress: Instant,
    },
    WaitingPermission {
        wait_id: WaitId,
        capability: Capability,
        since: Instant,
    },
    Compacting {
        reason: CompactReason,
    },
    Blocked {
        source: BlockSource,
        recoverable: bool,
    },
    Terminal(TerminalReason),
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub enum TerminalReason {
    Completed,
    Canceled { source: CancelSource },
    Failed { error: ErrorCode, recoverable: bool },
    Expired { timeout_ms: u64 },
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub enum ProviderPhase {
    Idle,
    Streaming,
    ToolExecuting { tool_name: String },
    WaitingResponse,
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub enum CompactReason {
    TokenLimitApproaching { usage_pct: u8 },
    ExplicitRequest,
    TurnCountThreshold { count: u64 },
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub enum BlockSource {
    ProviderError { code: String },
    SandboxViolation,
    RateLimit { retry_after_ms: u64 },
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub enum CancelSource {
    User,
    Timeout,
    ParentRun,
    System,
}
```

### 3.3 状态转移函数

```rust
// agent-runtime/src/state_machine.rs

impl RunManager {
    /// 所有状态转移都经过此函数，外部无法构造非法转移
    pub fn transition(&mut self, run_id: RunId, event: RunEvent) -> Result<(), TransitionError> {
        let run = self.runs.get_mut(&run_id).ok_or(TransitionError::NotFound)?;
        let new_state = match (&run.state, &event) {
            // Queued -> Running
            (RunState::Queued, RunEvent::Start { turn_id }) => RunState::Running {
                provider_phase: ProviderPhase::Idle,
                turn_id: *turn_id,
                last_progress: Instant::now(),
            },

            // Running -> WaitingPermission
            (RunState::Running { .. }, RunEvent::PermissionRequired { wait_id, cap }) => {
                RunState::WaitingPermission {
                    wait_id: *wait_id,
                    capability: cap.clone(),
                    since: Instant::now(),
                }
            }

            // WaitingPermission -> Running (granted)
            (RunState::WaitingPermission { .. }, RunEvent::PermissionGranted { turn_id }) => {
                RunState::Running {
                    provider_phase: ProviderPhase::Idle,
                    turn_id: *turn_id,
                    last_progress: Instant::now(),
                }
            }

            // Running -> Compacting
            (RunState::Running { .. }, RunEvent::CompactNeeded { reason }) => {
                RunState::Compacting { reason: reason.clone() }
            }

            // Compacting -> Running
            (RunState::Compacting { .. }, RunEvent::CompactDone { turn_id }) => {
                RunState::Running {
                    provider_phase: ProviderPhase::Idle,
                    turn_id: *turn_id,
                    last_progress: Instant::now(),
                }
            }

            // Running -> Blocked
            (RunState::Running { .. }, RunEvent::Blocked { source, recoverable }) => {
                RunState::Blocked {
                    source: source.clone(),
                    recoverable: *recoverable,
                }
            }

            // Blocked -> Running (recovery)
            (RunState::Blocked { recoverable: true, .. }, RunEvent::Recovered { turn_id }) => {
                RunState::Running {
                    provider_phase: ProviderPhase::Idle,
                    turn_id: *turn_id,
                    last_progress: Instant::now(),
                }
            }

            // Any non-terminal -> Terminal
            (s, RunEvent::Terminate { reason }) if !matches!(s, RunState::Terminal(_)) => {
                RunState::Terminal(reason.clone())
            }

            // 所有其他组合 -> 非法
            (current, event) => {
                return Err(TransitionError::Illegal {
                    from: current.clone(),
                    event: event.clone(),
                });
            }
        };

        // 记录 audit
        run.audit.push(AuditEvent::transition(
            run_id,
            run.state.clone(),
            new_state.clone(),
            event,
        ));
        run.state = new_state;
        Ok(())
    }
}
```

### 3.4 TurnContext 与 TurnOutcome

```rust
// agent-core/src/turn.rs

pub struct TurnContext {
    pub run_id: RunId,
    pub turn_id: u64,
    pub model: ModelConfig,
    pub messages: Vec<Message>,
    pub tools: Vec<ToolDef>,
    pub capabilities: CapabilitySet,
    pub token_budget: TokenBudget,
}

pub enum TurnOutcome {
    /// LLM 返回最终回复，本轮结束
    Response { content: String, usage: TokenUsage },
    /// LLM 请求调用工具，继续本轮
    ToolCalls { calls: Vec<ToolCall> },
    /// 需要 compact（token 将耗尽）
    CompactNeeded { reason: CompactReason, summary_request: String },
    /// Provider 错误
    Error { error: ProviderError, recoverable: bool },
}

pub struct TokenBudget {
    pub max_context: u32,
    pub max_output: u32,
    pub compact_threshold_pct: u8,  // 超过此比例触发 compact
}

pub struct TokenUsage {
    pub input_tokens: u32,
    pub output_tokens: u32,
    pub cache_read_tokens: u32,
    pub cache_write_tokens: u32,
}
```

### 3.5 Capability 与 Permission

```rust
// agent-core/src/capability.rs

#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub enum Capability {
    FsRead { pattern: GlobPattern },
    FsWrite { pattern: GlobPattern },
    Exec { command: Option<String> },
    Network { host: Option<String>, port: Option<u16> },
    Memory { class: EvidenceClass },
}

#[derive(Debug, Clone)]
pub struct CapabilitySet(pub Vec<Capability>);

#[derive(Debug, Clone, PartialEq, Eq)]
pub enum WriteDecision {
    Allow,
    Downgrade { to: EvidenceClass, reason: ReasonCode },
    Reject { reason: ReasonCode },
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub enum EvidenceClass {
    Trusted,        // 用户明确确认的
    Diagnostic,     // Agent 自己产生的推理/总结
    Unverified,     // 外部来源未验证
    Skipped,        // 标记为不可信
}

/// 权限策略：从配置文件加载，运行时不可变
#[derive(Debug, Clone)]
pub struct PermissionPolicy {
    pub allow: Vec<Capability>,
    pub deny: Vec<Capability>,
    pub ask: Vec<Capability>,  // 需要用户确认的
}
```

### 3.6 AuditEvent

```rust
// agent-core/src/audit.rs

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct AuditEvent {
    pub timestamp: DateTime<Utc>,
    pub run_id: RunId,
    pub turn_id: Option<u64>,
    pub kind: AuditKind,
    pub reason: ReasonCode,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum AuditKind {
    StateTransition { from: String, to: String },
    PermissionCheck { capability: String, decision: String },
    ToolExecution { tool: String, duration_ms: u64, success: bool },
    ProviderCall { model: String, tokens_in: u32, tokens_out: u32 },
    MemoryWrite { class: String, key: String },
    Error { code: String, message: String },
    Cancel { source: String },
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct ReasonCode(pub String);  // e.g. "user_cancel", "token_limit", "sandbox_violation"
```

### 3.7 Tool 定义

```rust
// agent-core/src/tool.rs

#[derive(Debug, Clone)]
pub struct ToolDef {
    pub name: String,
    pub description: String,
    pub parameters: serde_json::Value,  // JSON Schema
    pub required_capabilities: CapabilitySet,
}

pub struct ToolCall {
    pub id: String,
    pub tool_name: String,
    pub arguments: serde_json::Value,
}

pub enum ToolResult {
    Success { output: String },
    Error { message: String, retryable: bool },
    PermissionDenied { capability: Capability },
}

/// 所有内置工具实现此 trait
#[async_trait]
pub trait Tool: Send + Sync {
    fn definition(&self) -> ToolDef;

    async fn execute(
        &self,
        args: serde_json::Value,
        ctx: &ToolContext,
    ) -> ToolResult;
}

pub struct ToolContext {
    pub run_id: RunId,
    pub workspace: PathBuf,
    pub sandbox: Arc<dyn SandboxExecutor>,
    pub capabilities: CapabilitySet,
}
```

---

## 四、数据流与通信

### 4.1 整体数据流

```
User Input (stdin/args)
    │
    ▼
┌─────────────────────────────────────────────────────┐
│  CLI Surface                                         │
│  parse_request() → AdapterRequest                    │
│  subscribe(EventStream) → render to stdout           │
└────────────┬──────────────────────────▲──────────────┘
             │ AdapterRequest           │ Event
             ▼                          │
┌────────────────────────────────────────┐
│  RunManager                            │
│  owns: HashMap<RunId, Run>             │
│  transition() → AuditEvent            │
│  spawn_turn() → tokio::spawn          │
└───┬───────────────────────────────▲────┘
    │ TurnContext                   │ TurnOutcome
    ▼                               │
┌───────────────────────────────────┐
│  Runtime (per-turn task)          │
│  loop:                            │
│    provider.stream() → chunks     │
│    if tool_call → sandbox.exec()  │
│    yield TurnOutcome              │
└───┬───────────────────────────▲───┘
    │ ProviderRequest           │ StreamChunk
    ▼                           │
┌───────────────────────────────┐
│  Provider Driver              │
│  HTTP/SSE → parse → typed     │
└───────────────────────────────┘
```

### 4.2 Channel 设计

```rust
// RunManager 与 Runtime 通信
type CommandTx = mpsc::Sender<RuntimeCommand>;
type EventRx = mpsc::Receiver<RuntimeEvent>;

enum RuntimeCommand {
    StartTurn(TurnContext),
    Cancel,
    UpdateCapabilities(CapabilitySet),
}

enum RuntimeEvent {
    TurnComplete(TurnOutcome),
    Progress(ProgressEvent),
    PermissionNeeded(WaitId, Capability),
    StreamChunk(StreamDelta),
}

// CLI Surface 订阅
type EventBroadcast = broadcast::Sender<DisplayEvent>;

enum DisplayEvent {
    Text(String),
    ToolStart { name: String },
    ToolEnd { name: String, success: bool },
    StateChange(RunState),
    TokenUsage(TokenUsage),
    Error(String),
}
```

### 4.3 统一 Provider Trait

```rust
// agent-provider/src/lib.rs

/// 所有 LLM 后端实现此 trait，保证上层与具体厂商解耦
#[async_trait]
pub trait Provider: Send + Sync {
    /// 模型标识
    fn model_id(&self) -> &str;

    /// 流式调用（主路径）
    async fn stream(
        &self,
        request: ProviderRequest,
    ) -> Result<ProviderStream, ProviderError>;

    /// 非流式调用（用于内部任务如 compact summary）
    async fn complete(
        &self,
        request: ProviderRequest,
    ) -> Result<ProviderResponse, ProviderError>;

    /// 查询模型能力（用于适配工具格式等差异）
    fn capabilities(&self) -> ProviderCapabilities;
}

/// 统一请求格式，与厂商无关
pub struct ProviderRequest {
    pub messages: Vec<Message>,
    pub tools: Vec<ToolDef>,
    pub max_tokens: u32,
    pub temperature: Option<f32>,
    pub system: Option<String>,
    pub stop_sequences: Vec<String>,
}

/// 统一响应格式
pub struct ProviderResponse {
    pub content: String,
    pub tool_calls: Vec<ToolCall>,
    pub usage: TokenUsage,
    pub stop_reason: StopReason,
}

pub enum StopReason {
    EndTurn,
    ToolUse,
    MaxTokens,
    StopSequence,
}

/// 模型能力声明（各厂商差异点）
pub struct ProviderCapabilities {
    pub max_context_tokens: u32,
    pub max_output_tokens: u32,
    pub supports_tools: bool,
    pub supports_vision: bool,
    pub supports_cache: bool,
    pub tool_call_format: ToolCallFormat,  // OpenAI vs Anthropic 差异
}

pub enum ToolCallFormat {
    OpenAI,       // function_call / tools 格式
    Anthropic,    // tool_use content block
    Generic,      // 通用格式（local model）
}
```

**实现分层**：

```
agent-provider/
├── src/
│   ├── lib.rs           # Provider trait + ProviderRequest/Response
│   ├── stream.rs        # ProviderStream + StreamChunk
│   ├── openai/
│   │   ├── mod.rs       # OpenAiProvider impl Provider
│   │   ├── types.rs     # OpenAI API 专属类型
│   │   └── stream.rs    # SSE 解析 → StreamChunk 转换
│   ├── anthropic/       # (P2) AnthropicProvider impl Provider
│   │   ├── mod.rs
│   │   ├── types.rs
│   │   └── stream.rs
│   ├── local/           # (P2) LocalProvider impl Provider
│   │   └── mod.rs
│   └── registry.rs      # ProviderRegistry: 按 model_id 路由到具体实现
```

**Provider 注册与路由**：

```rust
// agent-provider/src/registry.rs

pub struct ProviderRegistry {
    providers: HashMap<String, Arc<dyn Provider>>,
}

impl ProviderRegistry {
    pub fn register(&mut self, model_prefix: &str, provider: Arc<dyn Provider>) {
        self.providers.insert(model_prefix.to_string(), provider);
    }

    /// 根据 model_id 自动路由到对应 Provider
    /// e.g. "gpt-4o" → OpenAiProvider
    ///      "claude-sonnet-4-20250514" → AnthropicProvider
    ///      "local:qwen2" → LocalProvider
    pub fn resolve(&self, model_id: &str) -> Option<Arc<dyn Provider>> {
        self.providers.iter()
            .find(|(prefix, _)| model_id.starts_with(prefix.as_str()))
            .map(|(_, p)| Arc::clone(p))
    }
}
```

**P1 只实现 OpenAI**，但 Runtime 通过 trait 调用，永不直接依赖具体实现：

```rust
// agent-runtime 中的使用方式（与厂商解耦）
async fn execute_turn(
    provider: &dyn Provider,  // ← trait object，不知道背后是 OpenAI 还是 Anthropic
    ctx: TurnContext,
) -> TurnOutcome {
    let request = build_request(&ctx);
    let stream = provider.stream(request).await?;
    // ...处理 stream
}
```

---

### 4.4 Provider Streaming 的 Backpressure

```rust
// agent-provider/src/stream.rs

/// Provider 流采用 bounded channel + drop 策略
const STREAM_BUFFER_SIZE: usize = 256;

pub struct ProviderStream {
    rx: mpsc::Receiver<StreamChunk>,
    abort: AbortHandle,
}

/// 当 buffer 满时（consumer 慢于 producer）：
/// - 文本 chunk：合并（不丢失内容，只丢失实时性）
/// - tool_use 开始/结束：不丢弃（语义关键）
/// - 心跳/ping：直接丢弃
impl ProviderStream {
    pub async fn next(&mut self) -> Option<StreamChunk> {
        self.rx.recv().await
    }
}
```

### 4.4 工具调用的 Sandbox 执行路径

```
Runtime 收到 ToolCall
    │
    ▼
Permission Check (CapabilitySet 匹配)
    │
    ├── Deny → ToolResult::PermissionDenied
    │
    ├── Ask → 挂起 Run (WaitingPermission)
    │         等待用户 stdin 确认
    │         → Allow / Deny
    │
    └── Allow ─┐
               │
               ▼
         Tool.execute(args, ctx)
               │
               ├── fs 操作 → sandbox.check_path() → 直接执行
               │
               └── shell 命令 → sandbox.spawn_process()
                                    │
                                    ▼
                              OS Sandbox 包裹
                              (Seatbelt/Landlock/JobObject)
                                    │
                                    ▼
                              子进程 (timeout guard)
                                    │
                                    ▼
                              ToolResult
```

---

## 五、平台沙箱设计

### 5.1 沙箱抽象层

```rust
// agent-sandbox/src/lib.rs

#[async_trait]
pub trait SandboxExecutor: Send + Sync {
    /// 在沙箱内执行命令
    async fn exec(
        &self,
        cmd: &str,
        args: &[&str],
        opts: ExecOptions,
    ) -> Result<ExecOutput, SandboxError>;

    /// 检查路径是否在允许范围内
    fn check_path(&self, path: &Path, mode: AccessMode) -> Result<(), SandboxError>;

    /// 获取当前平台信息
    fn platform(&self) -> Platform;
}

pub struct ExecOptions {
    pub working_dir: PathBuf,
    pub env: HashMap<String, String>,
    pub timeout: Duration,
    pub allowed_paths_read: Vec<PathBuf>,
    pub allowed_paths_write: Vec<PathBuf>,
    pub network_allowed: bool,
}

pub struct ExecOutput {
    pub exit_code: i32,
    pub stdout: String,
    pub stderr: String,
    pub duration: Duration,
}

pub enum AccessMode {
    Read,
    Write,
    Execute,
}

pub enum Platform {
    MacOS,
    Linux,
    Windows,
}
```

### 5.2 macOS — Seatbelt

```rust
// agent-sandbox/src/macos.rs

#[cfg(target_os = "macos")]
pub struct SeatbeltSandbox {
    workspace: PathBuf,
    profile: String,  // 动态生成的 sandbox profile
}

#[cfg(target_os = "macos")]
impl SeatbeltSandbox {
    pub fn new(workspace: PathBuf, caps: &CapabilitySet) -> Self {
        let profile = Self::generate_profile(&workspace, caps);
        Self { workspace, profile }
    }

    /// 生成 Seatbelt profile DSL
    fn generate_profile(workspace: &Path, caps: &CapabilitySet) -> String {
        // (version 1)
        // (deny default)
        // (allow file-read* (subpath "/path/to/workspace"))
        // (allow file-write* (subpath "/path/to/workspace"))
        // (allow process-exec)
        // (deny network*)  -- 除非 cap 允许
        todo!()
    }

    /// 通过 sandbox-exec -p <profile> 包裹子进程
    async fn spawn_sandboxed(&self, cmd: &str, args: &[&str]) -> Result<Child, SandboxError> {
        Command::new("sandbox-exec")
            .args(&["-p", &self.profile, cmd])
            .args(args)
            .spawn()
            .map_err(SandboxError::Spawn)
    }
}
```

### 5.3 Linux — Landlock + seccomp

```rust
// agent-sandbox/src/linux.rs

#[cfg(target_os = "linux")]
pub struct LandlockSandbox {
    workspace: PathBuf,
    ruleset: LandlockRuleset,
}

#[cfg(target_os = "linux")]
impl LandlockSandbox {
    pub fn new(workspace: PathBuf, caps: &CapabilitySet) -> Self {
        let ruleset = Self::build_ruleset(&workspace, caps);
        Self { workspace, ruleset }
    }

    fn build_ruleset(workspace: &Path, caps: &CapabilitySet) -> LandlockRuleset {
        // Landlock ABI v3+:
        // - 默认 deny all
        // - workspace 目录: read + write
        // - /tmp: read + write (临时文件)
        // - 系统库: read only
        // - 网络: 按 cap 决定
        todo!()
    }

    /// fork 前应用 Landlock ruleset + seccomp filter
    async fn spawn_sandboxed(&self, cmd: &str, args: &[&str]) -> Result<Child, SandboxError> {
        // 使用 pre_exec hook:
        // 1. landlock_restrict_self(ruleset)
        // 2. seccomp: 禁止 ptrace/mount/reboot 等危险 syscall
        // 3. PR_SET_NO_NEW_PRIVS
        todo!()
    }
}
```

### 5.4 Windows — Job Object

```rust
// agent-sandbox/src/windows.rs

#[cfg(target_os = "windows")]
pub struct JobObjectSandbox {
    workspace: PathBuf,
    job_handle: HANDLE,
}

#[cfg(target_os = "windows")]
impl JobObjectSandbox {
    pub fn new(workspace: PathBuf, caps: &CapabilitySet) -> Self {
        let job_handle = Self::create_job(caps);
        Self { workspace, job_handle }
    }

    fn create_job(caps: &CapabilitySet) -> HANDLE {
        // CreateJobObject
        // SetInformationJobObject:
        //   - JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE (父退子亡)
        //   - JOB_OBJECT_LIMIT_ACTIVE_PROCESS (限制进程数)
        //   - JOB_OBJECT_LIMIT_PROCESS_TIME (CPU 时间限制)
        //   - JOB_OBJECT_UILIMIT_* (UI 限制)
        todo!()
    }

    /// AssignProcessToJobObject 将子进程纳入 Job
    async fn spawn_sandboxed(&self, cmd: &str, args: &[&str]) -> Result<Child, SandboxError> {
        // 1. CREATE_SUSPENDED 创建进程
        // 2. AssignProcessToJobObject
        // 3. ResumeThread
        todo!()
    }
}
```

### 5.5 条件编译结构

```rust
// agent-sandbox/src/lib.rs

pub fn create_sandbox(
    workspace: PathBuf,
    caps: &CapabilitySet,
) -> Box<dyn SandboxExecutor> {
    #[cfg(target_os = "macos")]
    { Box::new(macos::SeatbeltSandbox::new(workspace, caps)) }

    #[cfg(target_os = "linux")]
    { Box::new(linux::LandlockSandbox::new(workspace, caps)) }

    #[cfg(target_os = "windows")]
    { Box::new(windows::JobObjectSandbox::new(workspace, caps)) }
}
```

### 5.6 子进程生命周期管理

```rust
/// 所有沙箱子进程通用的生命周期管理
pub struct ProcessGuard {
    child: Child,
    timeout: Duration,
    kill_on_drop: bool,
}

impl ProcessGuard {
    pub async fn wait_with_timeout(&mut self) -> Result<ExecOutput, SandboxError> {
        tokio::select! {
            result = self.child.wait_with_output() => {
                Ok(ExecOutput::from(result?))
            }
            _ = tokio::time::sleep(self.timeout) => {
                // 超时：先 SIGTERM，等 2s，再 SIGKILL
                self.graceful_kill().await;
                Err(SandboxError::Timeout(self.timeout))
            }
        }
    }

    async fn graceful_kill(&mut self) {
        #[cfg(unix)]
        {
            // 发送 SIGTERM 给 process group
            unsafe { libc::kill(-(self.child.id() as i32), libc::SIGTERM); }
            tokio::time::sleep(Duration::from_secs(2)).await;
            let _ = self.child.kill();  // SIGKILL
        }
        #[cfg(windows)]
        {
            // TerminateJobObject (Job 内所有进程)
            let _ = self.child.kill();
        }
    }
}

impl Drop for ProcessGuard {
    fn drop(&mut self) {
        if self.kill_on_drop {
            let _ = self.child.start_kill();
        }
    }
}
```

---

## 六、存储设计

### 6.1 SQLite Schema

```sql
-- agent-store/migrations/001_init.sql

PRAGMA journal_mode = WAL;
PRAGMA synchronous = NORMAL;
PRAGMA foreign_keys = ON;

-- Runs
CREATE TABLE runs (
    id          TEXT PRIMARY KEY,        -- UUID
    kind        TEXT NOT NULL,           -- chat / cli_exec / background / probe
    session_id  TEXT,
    state       TEXT NOT NULL,           -- JSON: RunState 序列化
    created_at  TEXT NOT NULL,           -- ISO 8601
    updated_at  TEXT NOT NULL,
    terminal_reason TEXT                 -- 非 null 表示已终结
);

CREATE INDEX idx_runs_session ON runs(session_id);
CREATE INDEX idx_runs_state ON runs(terminal_reason) WHERE terminal_reason IS NULL;

-- Turns
CREATE TABLE turns (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    run_id      TEXT NOT NULL REFERENCES runs(id),
    turn_number INTEGER NOT NULL,
    messages    TEXT NOT NULL,           -- JSON: Vec<Message>
    token_usage TEXT,                    -- JSON: TokenUsage
    outcome     TEXT NOT NULL,           -- JSON: TurnOutcome 摘要
    created_at  TEXT NOT NULL,
    duration_ms INTEGER
);

CREATE INDEX idx_turns_run ON turns(run_id, turn_number);

-- Events (append-only, event sourcing)
CREATE TABLE events (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    run_id      TEXT NOT NULL REFERENCES runs(id),
    turn_id     INTEGER,
    timestamp   TEXT NOT NULL,
    kind        TEXT NOT NULL,
    payload     TEXT NOT NULL,           -- JSON
    reason_code TEXT NOT NULL
);

CREATE INDEX idx_events_run ON events(run_id, timestamp);

-- Memory
CREATE TABLE memory (
    id          TEXT PRIMARY KEY,
    run_id      TEXT NOT NULL,
    class       TEXT NOT NULL,           -- trusted / diagnostic / unverified / skipped
    key         TEXT NOT NULL,
    value       TEXT NOT NULL,
    provenance  TEXT NOT NULL,           -- JSON: 来源追踪
    created_at  TEXT NOT NULL,
    updated_at  TEXT NOT NULL,
    UNIQUE(key, class)
);

CREATE INDEX idx_memory_class ON memory(class);

-- Sessions
CREATE TABLE sessions (
    id          TEXT PRIMARY KEY,
    created_at  TEXT NOT NULL,
    last_run_id TEXT,
    metadata    TEXT                     -- JSON: 扩展字段
);
```

### 6.2 Event Sourcing 格式

```rust
// agent-audit/src/event_log.rs

/// 事件日志采用 append-only 写入 events 表
/// Replay 时按 (run_id, timestamp) 顺序读取并重放

pub struct EventStore {
    db: Pool<Sqlite>,
}

impl EventStore {
    pub async fn append(&self, event: AuditEvent) -> Result<(), StoreError> {
        sqlx::query(
            "INSERT INTO events (run_id, turn_id, timestamp, kind, payload, reason_code) 
             VALUES (?, ?, ?, ?, ?, ?)"
        )
        .bind(&event.run_id.0.to_string())
        .bind(event.turn_id.map(|t| t as i64))
        .bind(event.timestamp.to_rfc3339())
        .bind(serde_json::to_string(&event.kind)?)
        .bind(serde_json::to_string(&event)?)
        .bind(&event.reason.0)
        .execute(&self.db)
        .await?;
        Ok(())
    }

    pub async fn replay(&self, run_id: RunId) -> Result<Vec<AuditEvent>, StoreError> {
        let events = sqlx::query_as::<_, EventRow>(
            "SELECT * FROM events WHERE run_id = ? ORDER BY timestamp ASC"
        )
        .bind(run_id.0.to_string())
        .fetch_all(&self.db)
        .await?;
        Ok(events.into_iter().map(|e| e.into()).collect())
    }
}
```

### 6.3 Replay 重建路径

```
Replay 流程:
  1. 从 events 表按 run_id 读取所有事件
  2. 创建空 RunManager
  3. 逐事件 apply:
     - StateTransition → transition()
     - ToolExecution → 记录（不重新执行）
     - ProviderCall → 记录（不重新调用）
  4. 每步后断言: run.state == expected_state
  5. 最终状态 == 原始 terminal_reason
```

---

## 七、分四阶段 Milestone

### Phase 1（3 个月）：能跑、能稳

**目标**：最小可用 CLI Agent，能在三平台完成实际编码任务。

**涉及 Crate**：
- `agent-core` (完整)
- `agent-runtime` (RunManager + Turn loop)
- `agent-provider` (统一 trait + OpenAI 实现)
- `agent-sandbox` (三平台)
- `agent-tools` (read, write, grep, shell, list_dir)
- `agent-store` (schema + 基础 CRUD)
- `agent-config` (TOML 解析 + Permission 基础)
- `agent-cli` (exec / chat 两种模式)

**核心 API**：
```rust
// CLI 入口
agent exec "fix the bug in main.rs"
agent chat  // 进入交互模式

// RunManager public API
impl RunManager {
    pub fn create_run(&mut self, kind: RunKind, config: RunConfig) -> RunId;
    pub fn transition(&mut self, run_id: RunId, event: RunEvent) -> Result<()>;
    pub fn cancel(&mut self, run_id: RunId, source: CancelSource) -> Result<()>;
    pub fn get_state(&self, run_id: &RunId) -> Option<&RunState>;
}
```

**Acceptance Criteria**：
1. macOS/Linux/Windows 三平台 CI green
2. endurance soak: 连续 8 小时运行多种任务无脏状态
3. sandbox 验证: 工具调用无法写出 workspace 之外
4. 状态机验证: 穷举 fuzzing 无法触发非法转移
5. 优雅退出: SIGTERM/SIGINT → 清理子进程 → Terminal state

---

### Phase 2（3 个月）：能记、能审

**目标**：完整的 Memory 系统和 Audit/Replay 能力。

**新增 Crate**：
- `agent-memory` (完整)
- `agent-audit` (完整)

**增强**：
- `agent-provider`: 增加 Anthropic + Local model
- `agent-runtime`: 增加 Hooks 系统
- `agent-config`: 增加 Hook 配置

**核心 API**：
```rust
// Memory
pub trait MemoryStore {
    async fn write(&self, key: &str, value: &str, class: EvidenceClass) -> WriteDecision;
    async fn read(&self, key: &str, min_class: EvidenceClass) -> Option<MemoryEntry>;
    async fn search(&self, query: &str, limit: usize) -> Vec<MemoryEntry>;
}

// CanWrite 裁决
pub fn can_write(run_id: RunId, class: EvidenceClass, policy: &PermissionPolicy) -> WriteDecision;

// Audit replay
pub async fn replay_run(store: &EventStore, run_id: RunId) -> Result<ReplayResult>;

// Hooks
pub trait Hook: Send + Sync {
    fn event_filter(&self) -> Vec<HookEvent>;
    async fn execute(&self, event: &AuditEvent, ctx: &HookContext) -> HookResult;
}

pub enum HookResult {
    Continue,
    Abort { reason: ReasonCode },  // fail-closed
}
```

**Acceptance Criteria**：
1. 能 replay 任意历史 run 并精确复现状态序列
2. Memory write 经过 CanWrite 裁决，未经裁决的写入编译期失败
3. Hooks fail-closed: hook 报错 → run 终止而非跳过
4. 多 Provider 切换不影响 lifecycle

---

### Phase 3（3 个月）：能扩、能委托

**目标**：第三方能写 WASM Skill，支持 Subagent 委派。

**新增 Crate**：
- `agent-skills` (完整)

**增强**：
- `agent-runtime`: Subagent spawning + capability snapshot
- `agent-provider`: MCP as Provider

**核心 API**：
```rust
// WASM Skill manifest
pub struct SkillManifest {
    pub name: String,
    pub version: semver::Version,
    pub required_capabilities: CapabilitySet,
    pub tools: Vec<ToolDef>,
    pub wasm_path: PathBuf,
}

// Subagent
pub struct SubagentConfig {
    pub parent_run_id: RunId,
    pub capability_snapshot: CapabilitySet,  // 快照，不是 live 引用
    pub task: String,
    pub model: ModelConfig,
}

impl RunManager {
    pub fn spawn_subagent(&mut self, config: SubagentConfig) -> Result<RunId>;
}
```

**Acceptance Criteria**：
1. 第三方 WASM Skill 能注册工具并执行，不能逃逸沙箱
2. Subagent 继承 capability snapshot: 父 revoke → 子 in-flight 不受影响
3. 父 Run 终止 → 子 Run 收到 Cancel(ParentRun)
4. MCP Provider 能连接外部 MCP server

---

### Phase 4（3 个月）：能续、能主动

**目标**：跨日长任务不丢目标，受控的 proactive 行为。

**增强**：
- `agent-runtime`: Compact/Handoff 状态机分支、resume_context
- `agent-memory`: Long-term memory + summary contract
- `agent-core`: ProactiveEvent 类型

**核心 API**：
```rust
// Compact
pub struct CompactResult {
    pub summary: String,
    pub anchor_refs: Vec<AnchorRef>,  // 关键上下文锚点
    pub tokens_freed: u32,
}

// Resume
pub struct ResumeContext {
    pub original_goal: String,
    pub progress_summary: String,
    pub anchor_refs: Vec<AnchorRef>,
    pub remaining_tasks: Vec<String>,
}

impl RunManager {
    pub fn compact(&mut self, run_id: RunId, result: CompactResult) -> Result<()>;
    pub fn resume(&mut self, session_id: SessionId, ctx: ResumeContext) -> Result<RunId>;
}

// Proactive (受控：只通知，不动作)
pub enum ProactiveEvent {
    Notify { message: String, priority: Priority },
    // 不做: Suggest / AutoExecute
}
```

**Acceptance Criteria**：
1. 跨日任务 resume 不丢主目标（人工验证 10 个 case）
2. Compact 后 token 使用 < 阈值 且关键上下文可通过 anchor 追溯
3. Proactive 只通知不动作（类型系统保证无 AutoExecute variant）
4. 多 agent 协同在 capability snapshot 框架内工作

---

## 八、依赖选型

| Crate | 版本策略 | 用途 | 理由 |
|---|---|---|---|
| `tokio` | ^1.35 | async runtime | 生态最成熟、multi-thread 默认 |
| `clap` | ^4 | CLI 解析 | derive macro 体验好 |
| `serde` + `serde_json` | ^1 | 序列化 | 事实标准 |
| `rusqlite` | ^0.31 | SQLite binding | bundled 编译、WAL 支持好 |
| `reqwest` | ^0.12 | HTTP client | tokio 原生、rustls 默认 |
| `tokio-stream` | ^0.1 | Stream 抽象 | SSE 解析基础 |
| `eventsource-stream` | ^0.2 | SSE 解析 | reqwest 配合好 |
| `tracing` + `tracing-subscriber` | ^0.1/^0.3 | 结构化日志 | span 级追踪 |
| `thiserror` | ^1 | 错误类型 | 编译期零开销 |
| `anyhow` | ^1 | 顶层错误处理 | CLI bin crate 用 |
| `uuid` | ^1 | ID 生成 | v7 时间排序 |
| `chrono` | ^0.4 | 时间 | audit timestamp |
| `glob` | ^0.3 | 路径匹配 | capability pattern |
| `semver` | ^1 | 版本号 | skill manifest |
| `wasmtime` | ^17 (P3) | WASM 运行时 | 最成熟的 WASI 实现 |
| `proptest` | ^1 (dev) | PBT | 状态机 fuzzing |
| `insta` | ^1 (dev) | 快照测试 | audit 输出验证 |

**不用的**：

| 不用 | 理由 |
|---|---|
| `axum` / `actix-web` | P1 无 Web surface |
| `sqlx` | rusqlite bundled 更适合单文件分发 |
| `tui` / `ratatui` | P1 无 TUI |
| `langchain-rust` 类框架 | 框架是别人的架构，自己写 |

---

## 九、错误处理与可观测性

### 9.1 错误分层

```rust
// 每个 crate 定义自己的错误类型

// agent-core: 类型错误（编译期为主）
#[derive(Debug, thiserror::Error)]
pub enum CoreError {
    #[error("illegal state transition: {from:?} -> {event:?}")]
    IllegalTransition { from: RunState, event: RunEvent },
}

// agent-provider: IO/网络错误
#[derive(Debug, thiserror::Error)]
pub enum ProviderError {
    #[error("HTTP error: {status}")]
    Http { status: u16, body: String },
    #[error("stream interrupted")]
    StreamInterrupted,
    #[error("rate limited, retry after {retry_after_ms}ms")]
    RateLimit { retry_after_ms: u64 },
    #[error("auth failed")]
    AuthFailed,
}

// agent-sandbox: 平台错误
#[derive(Debug, thiserror::Error)]
pub enum SandboxError {
    #[error("process spawn failed: {0}")]
    Spawn(std::io::Error),
    #[error("timeout after {0:?}")]
    Timeout(Duration),
    #[error("path violation: {path:?} requires {mode:?}")]
    PathViolation { path: PathBuf, mode: AccessMode },
}

// agent-cli: 顶层用 anyhow::Result
fn main() -> anyhow::Result<()> { ... }
```

### 9.2 Tracing Span 设计

```rust
// 三层 span 嵌套: run > turn > tool_call

#[tracing::instrument(skip_all, fields(run_id = %run.id))]
async fn execute_run(run: &mut Run) { ... }

#[tracing::instrument(skip_all, fields(turn = turn_ctx.turn_id))]
async fn execute_turn(turn_ctx: TurnContext) { ... }

#[tracing::instrument(skip_all, fields(tool = call.tool_name))]
async fn execute_tool(call: ToolCall) { ... }
```

输出格式（开发环境）：
```
2025-01-15T10:30:00Z INFO  run{id=abc123} turn{n=3} tool{name=shell}: executing cmd="cargo test"
2025-01-15T10:30:05Z INFO  run{id=abc123} turn{n=3} tool{name=shell}: completed exit_code=0 duration=5012ms
```

### 9.3 Audit Event 持久化

```
每个 audit event 同时:
1. 写入 SQLite events 表 (持久化)
2. 发送到 tracing subscriber (实时可观测)
3. 通过 broadcast channel 推给 CLI surface (用户可见)

三路独立，互不阻塞。events 表写入失败 → run 终止（fail-closed）。
```

---

## 十、测试策略

### 10.1 单元测试 — 状态机转移穷举

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_all_valid_transitions() {
        // 穷举所有合法 (state, event) → new_state
        let cases = vec![
            (RunState::Queued, RunEvent::Start { turn_id: 1 }, expect_running()),
            (running(), RunEvent::Terminate { .. }, expect_terminal()),
            // ... 所有合法路径
        ];
        for (state, event, expected) in cases {
            let mut mgr = RunManager::new();
            let id = mgr.create_run_with_state(state);
            assert_eq!(mgr.transition(id, event), Ok(()));
            assert_eq!(mgr.get_state(&id), Some(&expected));
        }
    }

    #[test]
    fn test_illegal_transitions_rejected() {
        // 穷举所有非法 (state, event) → TransitionError
        let illegal = vec![
            (RunState::Terminal(..), RunEvent::Start { .. }),  // 终态不可复活
            (RunState::Queued, RunEvent::CompactDone { .. }), // 未运行不可 compact
            // ...
        ];
        for (state, event) in illegal {
            let mut mgr = RunManager::new();
            let id = mgr.create_run_with_state(state);
            assert!(mgr.transition(id, event).is_err());
        }
    }
}
```

### 10.2 Property-Based Testing

```rust
#[cfg(test)]
mod proptest_state_machine {
    use proptest::prelude::*;

    proptest! {
        #[test]
        fn run_never_reaches_illegal_state(
            events in prop::collection::vec(arb_run_event(), 1..100)
        ) {
            let mut mgr = RunManager::new();
            let id = mgr.create_run(RunKind::CliExec, default_config());

            for event in events {
                match mgr.transition(id, event) {
                    Ok(()) => {
                        // 不变量: 终态后不可再转移
                        if matches!(mgr.get_state(&id), Some(RunState::Terminal(_))) {
                            // 后续所有 event 必须被拒绝
                        }
                    }
                    Err(_) => {
                        // 状态不变
                    }
                }
            }

            // 不变量: audit 事件数 == 成功转移数
            let run = mgr.get_run(&id).unwrap();
            let successful_transitions = run.audit.iter()
                .filter(|e| matches!(e.kind, AuditKind::StateTransition { .. }))
                .count();
            assert!(successful_transitions <= events.len());
        }
    }
}
```

### 10.3 集成测试 — Sandbox 真实子进程

```rust
#[tokio::test]
async fn sandbox_blocks_write_outside_workspace() {
    let workspace = tempdir().unwrap();
    let sandbox = create_sandbox(workspace.path().to_path_buf(), &CapabilitySet::default());

    // 尝试写入 workspace 外
    let result = sandbox.exec(
        "touch", &["/tmp/evil_file"],
        ExecOptions { allowed_paths_write: vec![workspace.path().to_path_buf()], ..default() }
    ).await;

    // 平台验证:
    // macOS: sandbox-exec deny
    // Linux: Landlock EACCES
    // Windows: Job Object + ACL deny
    assert!(result.is_err() || result.unwrap().exit_code != 0);
}

#[tokio::test]
async fn sandbox_kills_on_timeout() {
    let workspace = tempdir().unwrap();
    let sandbox = create_sandbox(workspace.path().to_path_buf(), &CapabilitySet::default());

    let result = sandbox.exec(
        "sleep", &["60"],
        ExecOptions { timeout: Duration::from_secs(2), ..default() }
    ).await;

    assert!(matches!(result, Err(SandboxError::Timeout(_))));
}
```

### 10.4 Replay 测试

```rust
#[tokio::test]
async fn replay_reproduces_state_sequence() {
    // 1. 执行一个真实 run
    let mut mgr = RunManager::new();
    let id = mgr.create_run(RunKind::CliExec, config());
    mgr.transition(id, RunEvent::Start { turn_id: 1 }).unwrap();
    mgr.transition(id, RunEvent::Terminate { reason: TerminalReason::Completed }).unwrap();

    // 2. 持久化 events
    let store = EventStore::new_memory().await;
    for event in mgr.get_run(&id).unwrap().audit.iter() {
        store.append(event.clone()).await.unwrap();
    }

    // 3. Replay
    let replay_result = replay_run(&store, id).await.unwrap();

    // 4. 验证
    assert_eq!(replay_result.final_state, RunState::Terminal(TerminalReason::Completed));
    assert_eq!(replay_result.transition_count, 2);
}
```

### 10.5 CI 矩阵

```yaml
# .github/workflows/ci.yml 关键配置
strategy:
  matrix:
    os: [macos-latest, ubuntu-latest, windows-latest]
    rust: [stable, "1.75"]  # MSRV 验证

steps:
  - cargo test --workspace
  - cargo test --workspace -- --ignored  # 集成测试（需 sandbox）
  - cargo clippy --workspace -- -D warnings
  - cargo fmt --all -- --check
```

---

## 附录 A：CLI 命令设计

```
agent exec <prompt>        # 单次执行模式
agent chat                 # 交互对话模式
agent replay <run-id>      # 重放历史 run
agent status               # 查看当前/最近 run 状态
agent cancel [run-id]      # 取消指定 run（默认当前）
agent config               # 打开配置文件
agent config show          # 显示当前有效配置

# Flags
--model <name>             # 覆盖默认模型
--workspace <path>         # 指定工作区（默认 cwd）
--verbose                  # tracing 输出详细日志
--dry-run                  # probe 模式，不执行工具
--timeout <seconds>        # 全局超时
```

---

## 附录 B：配置文件格式

```toml
# ~/.config/agent/config.toml

[model]
default = "gpt-4o"
fallback = "claude-sonnet-4-20250514"  # provider 不可用时

[model.anthropic]
api_key_env = "ANTHROPIC_API_KEY"
max_tokens = 8192

[model.openai]
api_key_env = "OPENAI_API_KEY"
max_tokens = 4096

[sandbox]
timeout_seconds = 30
network_allowed = false

[permissions]
# 默认 deny，显式 allow
allow = [
    "fs:read:**",
    "fs:write:$workspace/**",
    "exec:cargo,git,rg,fd",
]
deny = [
    "fs:write:/etc/**",
    "exec:rm,sudo,curl",
    "network:*",
]
ask = [
    "exec:*",           # 未列入 allow/deny 的命令需确认
    "fs:write:**",      # workspace 外写入需确认
]

[memory]
evidence_threshold = "diagnostic"  # 最低写入级别
max_entries = 10000

[compact]
token_threshold_pct = 80
strategy = "summary"  # summary / truncate

[hooks]
fail_mode = "closed"  # closed (默认) / open (仅开发时)
```

---

## 附录 C：术语表

| 术语 | 定义 |
|---|---|
| Run | 一次完整的 Agent 执行生命周期 |
| Turn | 一次 LLM 调用 + 工具执行循环 |
| Surface | 用户交互界面（CLI/TUI/Web），只做 IO |
| Provider | LLM 服务驱动（OpenAI/Anthropic/Local） |
| Capability | 不可伪造的权限令牌，编译期声明 |
| CanWrite | Memory 写入的唯一裁决函数 |
| EvidenceClass | Memory 可信度分级 |
| Sandbox | OS 级进程隔离 |
| Compact | 上下文压缩（释放 token 预算） |
| Handoff | 跨 session 任务续接 |
| Replay | 从事件日志重建完整执行过程 |
| Skill | WASM 插件，提供额外工具 |
| Subagent | 子 Agent，继承 capability snapshot |
| ReasonCode | 每个决策的机器可读原因标识 |
