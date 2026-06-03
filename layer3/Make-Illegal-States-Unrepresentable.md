# Make Illegal States Unrepresentable：让编译器替你查

### 一、为什么 Agent 必须让非法状态不可表示？

Agent 的数据模型有很多**隐含约束**——如果不编码到类型系统中，就只能靠运行时检查：

```
隐含约束的例子：

1. Run 的 state 如果是 WaitingTool，则 tool_call 一定存在
   → 如果 tool_call 是 Option<ToolCall>，它可能是 None → 非法状态

2. PermissionRequest 一定有对应的 EvidenceClass
   → 如果 class 是 Option<EvidenceClass>，它可能是 None → 非法状态

3. TerminalRun 不可能再有 tool_call
   → 如果 TerminalRun 也有 tool_call 字段 → 浪费 + 可能误用

4. Session 的 run 一定是活跃的或终态的，不会是"半初始化"
   → 如果用多个 bool 表示 → 可能出现不一致的组合
```

**Yaron Minsky（Jane Street）的名言**：

> "Make illegal states unrepresentable."
> ——如果非法状态在类型层面不可能构造，你就不需要写测试去验证它不会出现。

---

### 二、Sum Types（代数数据类型）

#### 2.1 什么是 Sum Type？

Sum Type（和类型）= **"或"关系**——值是变体 A **或**变体 B **或**变体 C。

Rust 的 `enum` 就是 Sum Type：

```rust
enum RunState {
    Queued,                        // 无数据的变体
    Running,                       // 无数据的变体
    WaitingTool { call: ToolCall }, // 带数据的变体
    WaitingPermission { request: PermissionRequest }, // 带数据的变体
    Completed { result: RunResult },  // 带数据的变体
    Canceled { reason: CancelReason }, // 带数据的变体
    TimedOut,                       // 无数据的变体
    Errored { error: RunError },    // 带数据的变体
}
```

**关键**：每个变体可以携带不同类型和数量的数据。这就是"让非法状态不可表示"的第一步——**状态和它需要的数据绑定在一起**。

#### 2.2 反模式：状态和数据分离

```rust
// 反模式：状态和数据分离
struct Run {
    state: RunStateSimple,  // 简单枚举，无数据
    tool_call: Option<ToolCall>,       // 可能是 None
    permission_request: Option<PermissionRequest>,  // 可能是 None
    result: Option<RunResult>,         // 可能是 None
    cancel_reason: Option<CancelReason>, // 可能是 None
    error: Option<RunError>,           // 可能是 None
}

enum RunStateSimple {
    Queued, Running, WaitingTool, WaitingPermission,
    Completed, Canceled, TimedOut, Errored,
}

// 问题：
// 1. state = WaitingTool 但 tool_call = None → 非法状态！
// 2. state = Completed 但 result = None → 非法状态！
// 3. state = Running 但 tool_call = Some(...) → 浪费 + 误用
// 4. 每次访问数据都要 unwrap → 可能 panic
// 5. 新增状态时容易忘记添加对应的 Option 字段
```

#### 2.3 正确做法：状态和数据绑定

```rust
// 正确：状态和数据绑定——每个状态只携带它需要的数据
enum RunState {
    Queued,
    Running {
        turn_count: u32,
    },
    WaitingTool {
        call: ToolCall,        // 一定存在，不是 Option
        start_time: Instant,
    },
    WaitingPermission {
        request: PermissionRequest,  // 一定存在
        timeout: Duration,
    },
    Completed {
        result: RunResult,     // 一定存在
        duration: Duration,
    },
    Canceled {
        reason: CancelReason,  // 一定存在
        audit_trail: AuditTrail,
    },
    TimedOut {
        last_state: Box<RunState>,  // 超时前在哪个状态
    },
    Errored {
        error: RunError,       // 一定存在
        partial_result: Option<PartialResult>,  // 部分结果可能存在
    },
}

// 使用：
fn process(state: &RunState) {
    match state {
        RunState::WaitingTool { call, start_time } => {
            // call 一定存在，直接使用，不需要 unwrap
            println!("Waiting for tool: {:?}", call);
            let elapsed = start_time.elapsed();
        }
        RunState::Completed { result, duration } => {
            // result 一定存在
            println!("Completed in {:?}", duration);
        }
        _ => {}
    }
}
```

**效果**：
- `WaitingTool` 一定有 `ToolCall`——不可能构造没有 `ToolCall` 的 `WaitingTool`
- `Completed` 一定有 `RunResult`——不可能构造没有结果的完成状态
- 编译器帮你保证——如果你遗漏了某个字段，编译不通过

---

### 三、Newtype Pattern：给类型加语义

#### 3.1 问题：原始类型没有语义

```rust
// 危险：原始类型没有语义
fn can_write(run_id: u64, class: u8) -> bool { ... }

// 调用时参数传反了？
can_write(class, run_id);  // 编译通过！u64 和 u8 可以隐式转换

// run_id = 0 是合法的吗？
// class = 255 是合法的吗？
```

#### 3.2 Newtype：零成本加语义

```rust
// Newtype：给原始类型加语义
#[derive(Clone, Copy, PartialEq, Eq, Hash, Debug)]
pub struct RunId(pub u64);

#[derive(Clone, Copy, PartialEq, Eq, Debug)]
pub struct EvidenceClass(pub u8);

// 现在参数传反了 → 编译错误！
fn can_write(run_id: RunId, class: EvidenceClass) -> bool { ... }

// can_write(class, run_id);  // 编译错误！类型不匹配

impl RunId {
    pub fn new(id: u64) -> Result<Self, InvalidRunId> {
        if id == 0 {
            Err(InvalidRunId)
        } else {
            Ok(Self(id))
        }
    }
}

impl EvidenceClass {
    pub const SOURCE_CODE: Self = Self(1);
    pub const TEST: Self = Self(2);
    pub const CONFIG: Self = Self(3);
    pub const DATA: Self = Self(4);
}
```

**Agent 中的 Newtype 应用**：

| 原始类型 | Newtype | 额外保证 |
|---|---|---|
| `u64` | `RunId` | ≠ 0 |
| `u64` | `TurnId` | 单调递增 |
| `String` | `SessionPath` | 一定是绝对路径 |
| `String` | `ToolName` | 一定是白名单中的工具 |
| `Vec<u8>` | `EvidenceDigest` | 一定是 SHA-256 |
| `PathBuf` | `SandboxPath` | 一定是沙箱内的路径 |

#### 3.3 Newtype 的零成本保证

```rust
// Newtype 在运行时和原始类型完全相同——零开销
#[repr(transparent)]
pub struct RunId(pub u64);

// 内存布局和 u64 完全一样
// 但编译器把它们当成不同类型
assert_eq!(std::mem::size_of::<RunId>(), std::mem::size_of::<u64>());
```

---

### 四、Phantom Types：编译时标记

#### 4.1 问题：运行时才能检查的状态

```rust
// 问题：Session 可能有不同的验证状态
struct Session {
    path: PathBuf,
    is_validated: bool,  // 运行时标志
    config: Option<SessionConfig>,  // 验证后才有
}

impl Session {
    fn load(&self) -> Result<()> {
        if !self.is_validated {
            return Err("not validated");  // 运行时检查
        }
        // ...
    }
}
```

#### 4.2 Phantom Type：编译时标记

```rust
use std::marker::PhantomData;

// 编译时标记
struct Unvalidated;
struct Validated;

// Session 的验证状态编码在类型参数中
struct Session<V> {
    path: PathBuf,
    config: Option<SessionConfig>,
    _phantom: PhantomData<V>,  // 零大小，编译时标记
}

// 只有 Unvalidated 的 Session 可以创建
impl Session<Unvalidated> {
    pub fn new(path: PathBuf) -> Self {
        Session { path, config: None, _phantom: PhantomData }
    }

    // 只有 Unvalidated 的 Session 可以验证
    pub fn validate(self) -> Result<Session<Validated>, ValidationError> {
        let config = load_config(&self.path)?;
        Ok(Session {
            path: self.path,
            config: Some(config),
            _phantom: PhantomData,
        })
    }
}

// 只有 Validated 的 Session 可以加载
impl Session<Validated> {
    pub fn load(&self) -> Result<()> {
        // 不需要运行时检查 is_validated
        let config = self.config.as_ref().unwrap(); // 安全！Validated 一定有 config
        Ok(())
    }

    pub fn config(&self) -> &SessionConfig {
        self.config.as_ref().unwrap()
    }
}

// 使用：
let session = Session::<Unvalidated>::new(path);
// session.load();  // 编译错误！Unvalidated 没有 load 方法
let session = session.validate()?;  // 验证后变成 Validated
session.load()?;  // OK
```

**效果**：
- `Unvalidated` 的 `Session` 不能 `load()`——编译错误
- `Validated` 的 `Session` 不能再 `validate()`——编译错误
- 不需要 `is_validated: bool` 运行时标志

#### 4.3 Agent 中的 Phantom Type 应用

```rust
// 权限裁决的编译时保证
struct Pending;
struct Approved;
struct Denied;

struct PermissionRuling<V> {
    request: PermissionRequest,
    _phantom: PhantomData<V>,
}

impl PermissionRuling<Pending> {
    fn new(request: PermissionRequest) -> Self { ... }
    fn approve(self) -> PermissionRuling<Approved> { ... }
    fn deny(self, reason: String) -> PermissionRuling<Denied> { ... }
}

impl PermissionRuling<Approved> {
    fn allow_path(&self) -> &Path { ... }  // 只有批准的才能获取路径
}

impl PermissionRuling<Denied> {
    fn denial_reason(&self) -> &str { ... }  // 只有拒绝的才有理由
}
```

---

### 五、Agent 数据模型的完整重构

#### 5.1 重构前：充满 Option 的"万能结构"

```rust
// 重构前：所有字段平铺，大量 Option
struct Run {
    id: u64,
    state: String,
    tool_call: Option<ToolCall>,
    tool_result: Option<ToolOutput>,
    permission_request: Option<PermissionRequest>,
    cancel_reason: Option<String>,
    error: Option<String>,
    result: Option<RunResult>,
    start_time: Option<Instant>,
    end_time: Option<Instant>,
}

// 5 个 Option = 2^5 = 32 种组合
// 但只有 ~8 种是合法的
// → 24 种非法状态可以在类型层面表示！
```

#### 5.2 重构后：非法状态不可表示

```rust
// 重构后：状态和数据绑定
#[derive(Clone, Debug)]
pub struct Run {
    id: RunId,                    // Newtype：不可能为 0
    session: SessionPath,         // Newtype：一定是绝对路径
    audit: AuditTrail,            // 一定存在
    state: RunState,              // Sum type：状态和数据绑定
    created_at: Instant,          // 一定存在
}

#[derive(Clone, Debug)]
pub enum RunState {
    Queued,

    Running {
        turn: TurnId,             // Newtype
        started_at: Instant,
    },

    WaitingTool {
        call: ToolCall,           // 一定存在
        turn: TurnId,
        started_at: Instant,
        tool_started_at: Instant,
    },

    WaitingPermission {
        request: PermissionRequest, // 一定存在
        turn: TurnId,
        started_at: Instant,
    },

    Completed {
        result: RunResult,         // 一定存在
        started_at: Instant,
        completed_at: Instant,
    },

    Canceled {
        reason: CancelReason,      // Newtype
        by: CancelSource,          // 枚举：User / Timeout / System
        started_at: Instant,
        canceled_at: Instant,
    },

    TimedOut {
        last_turn: TurnId,
        started_at: Instant,
        timed_out_at: Instant,
    },

    Errored {
        error: RunError,           // 一定存在
        started_at: Instant,
        errored_at: Instant,
        partial_result: Option<PartialResult>,
    },
}

// 检查：有没有非法状态可以表示？
// - WaitingTool 一定有 ToolCall ✅
// - Completed 一定有 RunResult ✅
// - Canceled 一定有 CancelReason ✅
// - Errored 一定有 RunError ✅
// - 没有 Option 字段可能为 None 的非法组合 ✅
// → 所有非法状态在类型层面不可表示！
```

#### 5.3 重构效果对比

| 维度 | 重构前 | 重构后 |
|---|---|---|
| 非法状态数 | 24 种可表示 | 0 种可表示 |
| unwrap 调用 | 多处 | 0 处 |
| panic 风险 | 高 | 无 |
| 运行时验证 | 大量 | 不需要 |
| 代码可读性 | 低（到处 Option） | 高（match 模式匹配） |
| 新增状态时 | 容易遗漏字段 | 编译器报错 |

---

### 六、常见陷阱

#### 陷阱 1：过度使用 Option

```rust
// 反模式：所有字段都是 Option
struct User {
    name: Option<String>,
    email: Option<String>,
    age: Option<u32>,
    is_admin: Option<bool>,
}
// 4 个 Option = 16 种组合，但可能只有 2-3 种合法

// 正确：用 enum 区分合法状态
enum UserState {
    Guest,
    Registered { name: String, email: String },
    Admin { name: String, email: String, department: String },
}
```

#### 陷阱 2：用 bool 表示状态

```rust
// 反模式：用多个 bool 表示状态
struct Run {
    is_running: bool,
    is_waiting: bool,
    is_completed: bool,
    is_canceled: bool,
}
// 4 个 bool = 16 种组合
// 但只有 5 种合法（Queued, Running, Waiting, Completed, Canceled）
// is_running=true + is_canceled=true = 非法状态但可表示！

// 正确：用 enum
enum RunState {
    Queued, Running, Waiting, Completed, Canceled,
}
// 正好 5 种，不多不少
```

#### 陷阱 3：Phantom Type 滥用

```rust
// 滥用：每个字段都用 Phantom Type
struct Run<A, B, C, D> {
    _phantom_a: PhantomData<A>,
    _phantom_b: PhantomData<B>,
    _phantom_c: PhantomData<C>,
    _phantom_d: PhantomData<D>,
}
// 类型签名爆炸，可读性为零

// 正确：只在关键的编译时保证上使用
struct Run<V> {
    _phantom: PhantomData<V>,  // 一个就够了
}
```

#### 陷阱 4：Newtype 忘记实现 trait

```rust
// Newtype 不自动继承原始类型的 trait
struct RunId(u64);

// 以下都不自动实现：
// - Clone, Copy
// - PartialEq, Eq, Hash
// - Debug, Display
// - FromStr

// 必须手动 derive 或实现
#[derive(Clone, Copy, PartialEq, Eq, Hash, Debug)]
struct RunId(u64);
```

---

### 七、自测题

1. **"Make Illegal States Unrepresentable" 的核心思想是什么？**
   - → 用类型系统让非法状态在编译时就不可能构造，而不是运行时检查

2. **Sum Type 如何让非法状态不可表示？**
   - → 枚举的每个变体只携带它需要的数据。WaitingTool 一定有 ToolCall，不需要 Option

3. **Newtype Pattern 解决什么问题？**
   - → 给原始类型加语义，防止参数传反，可以在构造时验证

4. **Phantom Type 和运行时 bool 标志的区别？**
   - → Phantom Type 在编译时保证状态约束，bool 在运行时检查。前者不可能遗漏检查

5. **为什么 `Option<ToolCall>` 在 `WaitingTool` 状态中是反模式？**
   - → 因为它允许构造 `WaitingTool { tool_call: None }` 这个非法状态。正确做法是把 ToolCall 直接绑在变体上

---

### 八、推荐阅读与资源

| 顺序 | 资源 | 重点 |
|---|---|---|
| 1 | Yaron Minsky "Making Illegal States Unrepresentable" (Jane Street) | 这句话的源头 |
| 2 | "Domain Modeling Made Functional" (Scott Wlaschin) | 用 F# 讲类型驱动设计，语言无关 |
| 3 | Rust Book "Enums" + "Pattern Matching" | Rust enum 的官方教程 |
| 4 | Will Crichton "Type-Directed API Design" | Type State + Phantom Type |
| 5 | "Algebraic Data Types in Rust" (博客) | ADT 的 Rust 实践 |
| 6 | Codex CLI 类型定义 | 生产级 Agent 的类型设计 |

---

### 九、三句话总结

1. **Sum Type 把状态和数据绑定——WaitingTool 一定有 ToolCall，Completed 一定有 RunResult，非法状态在类型层面不可能构造**
2. **Newtype 给原始类型加语义——RunId ≠ u64，参数传反编译不通过，构造时验证合法性**
3. **Phantom Type 在编译时标记状态——Unvalidated 的 Session 不能 load，Validated 的 Session 不能再 validate，运行时检查变成编译时保证**
