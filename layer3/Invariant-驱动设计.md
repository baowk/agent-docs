# Invariant 驱动设计：不变量在哪检查

### 一、为什么 Agent 必须用不变量驱动设计？

Agent 的每一层都有**隐含的不变量**——如果不显式声明和检查，它们迟早会被违反：

```
Agent 的隐含不变量：

1. RunManager 层
   - "RunState 只能按合法路径转移"     → 谁检查？
   - "终态后不可再转移"                → 谁检查？
   - "每个 Run 有且仅有一个 RunManager" → 谁检查？

2. 权限层
   - "写操作必须经过 CanWrite 裁决"     → 谁检查？
   - "只读文件不需要裁决"               → 谁检查？
   - "裁决结果和实际操作一致"           → 谁检查？

3. 审计层
   - "每次状态转移都有审计记录"         → 谁检查？
   - "审计记录的顺序和实际转移一致"     → 谁检查？
   - "审计日志不可篡改"                 → 谁检查？

4. 资源层
   - "子进程在 Run 终态时一定被杀"      → 谁检查？
   - "临时文件在 Run 终态时一定被删"    → 谁检查？
   - "网络连接在 Run 终态时一定关闭"    → 谁检查？
```

**如果不显式声明不变量**：

```
Bug 现象：Run 已 Canceled，但子进程还在跑
调试过程：
  → 为什么子进程没被杀？
  → 取消时没发 SIGTERM？发了但失败了？
  → 不变量"子进程在终态时一定被杀"被谁检查了？
  → 没人检查 → 只能等 bug 出现才发现

如果用不变量驱动：
  → 在 RunManager 的 handle 方法末尾加 assert
  → 开发时立即发现不变量违反
  → 不可能带着被违反的不变量上线
```

---

### 二、Design by Contract（按契约设计）

#### 2.1 核心概念

Bertrand Meyer 在 Eiffel 语言中提出的 DbC 方法论：

```
每个操作都有三方契约：

┌────────────────────────────────────────┐
│  调用者（Caller）的义务：              │
│  保证前置条件（Precondition）成立      │
│                                        │
│  被调用者（Callee）的保证：            │
│  如果前置条件成立 → 后置条件成立       │
│                                        │
│  不变量（Invariant）：                 │
│  操作前后都成立                        │
└────────────────────────────────────────┘

前置条件：调用前必须为真
后置条件：返回后一定为真
不变量：在任何可观察时刻都为真
```

#### 2.2 Agent 中的契约示例

```rust
/// RunManager 的 try_transition 方法契约

// 前置条件：当前状态不是终态
// PRE: !self.state.is_terminal()

// 后置条件：如果返回 Ok，新状态是合法转移
// POST: Ok(new_state) → is_legal_transition(old, new)
// POST: Err(_) → self.state 未改变

// 不变量：审计日志的条目数等于成功转移的次数
// INV: self.audit.len() == self.successful_transitions

fn try_transition(&mut self, event: TransitionEvent) -> Result<RunState, TransitionError> {
    // PRE 检查
    debug_assert!(!self.state.is_terminal(), "Cannot transition from terminal state");

    let old_state = self.state;
    let result = self.state.try_transition(event.clone());

    match &result {
        Ok(new_state) => {
            // POST 检查
            debug_assert!(is_legal_transition(old_state, *new_state));

            self.audit.record(event, old_state, *new_state);

            // INV 检查
            debug_assert_eq!(
                self.audit.len(), self.successful_transitions + 1,
                "Audit trail must record every successful transition"
            );
            self.successful_transitions += 1;
        }
        Err(_) => {
            // POST 检查：状态未改变
            debug_assert_eq!(self.state, old_state, "State must not change on failed transition");
        }
    }

    result
}
```

---

### 三、Rust 中的断言层级

#### 3.1 三种断言

| 断言 | 检查时机 | 开销 | 用途 |
|---|---|---|---|
| `assert!` | 始终（Release + Debug） | 有 | 必须保证的条件，违反 = bug |
| `debug_assert!` | 仅 Debug | Release 零开销 | 开发时检查，生产不加开销 |
| `test_assert` | 仅 `#[cfg(test)]` | 非测试零开销 | 测试时检查，等价于"慢但正确"的实现 |

#### 3.2 Agent 中的断言层级选择

```rust
impl RunManager {
    /// 状态转移——必须在正确状态才能调用
    pub async fn transition(&mut self, event: TransitionEvent) -> Result<RunState> {
        // ──── assert!（生产也检查）────
        // 不变量违反 = 不可恢复的 bug → 必须在生产品检查
        assert!(
            !self.state.is_terminal(),
            "CRITICAL: Attempted transition from terminal state {:?}",
            self.state
        );

        // ──── debug_assert!（开发时检查）────
        // 开发时帮助发现 bug，生产不加开销
        debug_assert!(
            self.audit.is_healthy(),
            "Audit trail unhealthy before transition"
        );

        let old_state = self.state;
        let result = self.state.try_transition(event.clone())?;

        // ──── debug_assert!（后置条件）────
        debug_assert!(
            is_legal_transition(old_state, self.state),
            "Illegal transition: {:?} → {:?}",
            old_state, self.state
        );

        // ──── test_assert（测试时检查）────
        // 测试时对比"慢但正确"的实现
        #[cfg(test)]
        {
            let expected = self.reference_model.apply(old_state, &event);
            assert_eq!(self.state, expected, "SUT disagrees with reference model");
        }

        Ok(self.state)
    }
}
```

#### 3.3 断言层级选择指南

| 场景 | 推荐层级 | 原因 |
|---|---|---|
| 终态不可转移 | `assert!` | 违反 = 不可恢复的 bug |
| 审计日志一致性 | `debug_assert!` | 开发时捕获，生产不加开销 |
| SUT vs Model 一致性 | `#[cfg(test)]` | 只在测试时对比 |
| 参数范围检查 | `assert!` | 公共 API 的前置条件 |
| 内部数据结构一致性 | `debug_assert!` | 性能敏感路径 |
| 权限裁决一致性 | `assert!` | 安全关键 |

---

### 四、Agent 的不变量清单

#### 4.1 RunManager 不变量

| ID | 不变量 | 检查时机 | 检查方式 |
|---|---|---|---|
| INV-1 | 终态后不可再转移 | 每次 transition 前 | assert! |
| INV-2 | 每次成功转移都有审计记录 | 每次 transition 后 | debug_assert! |
| INV-3 | 审计记录的顺序 = 实际转移顺序 | 每次 transition 后 | debug_assert! |
| INV-4 | WaitingTool 状态一定有 tool_call | 每次 state 赋值后 | debug_assert! |
| INV-5 | WaitingPermission 状态一定有 request | 每次 state 赋值后 | debug_assert! |
| INV-6 | 每个非终态 Run 一定有活跃的 Actor | 每次 state 读取时 | debug_assert! |
| INV-7 | 终态 Run 的子进程一定已终止 | Run 终态时 | assert! |

#### 4.2 权限层不变量

| ID | 不变量 | 检查时机 | 检查方式 |
|---|---|---|---|
| INV-P1 | 所有写操作经过 CanWrite 裁决 | 每次写操作前 | assert! |
| INV-P2 | CanWrite 裁决和实际操作一致 | 每次写操作后 | debug_assert! |
| INV-P3 | 只读文件不需要裁决 | 每次读操作前 | debug_assert! |
| INV-P4 | 裁决结果不可篡改 | 每次裁决后 | assert! |

#### 4.3 资源层不变量

| ID | 不变量 | 检查时机 | 检查方式 |
|---|---|---|---|
| INV-R1 | 终态 Run 的子进程已终止 | Run 终态时 | assert! |
| INV-R2 | 终态 Run 的临时文件已删除 | Run 终态时 | debug_assert! |
| INV-R3 | 终态 Run 的网络连接已关闭 | Run 终态时 | debug_assert! |
| INV-R4 | 每个子进程有且仅有一个 wait() | wait() 调用前 | assert! |

---

### 五、不变量的实现模式

#### 5.1 结构体不变量方法

```rust
impl Run {
    /// 检查 Run 的所有不变量
    /// 在 debug 模式下自动调用
    #[cfg(debug_assertions)]
    fn check_invariants(&self) {
        // INV-1: 终态后不可再转移（由 try_transition 保证）
        // INV-4: WaitingTool 一定有 tool_call
        if let RunState::WaitingTool { call, .. } = &self.state {
            debug_assert!(!call.tool_name.is_empty(), "ToolCall must have a name");
        }
        // INV-5: WaitingPermission 一定有 request
        if let RunState::WaitingPermission { request, .. } = &self.state {
            debug_assert!(!request.path.as_os_str().is_empty(), "Permission request must have a path");
        }
        // INV-6: 非终态 Run 一定有活跃的 Actor
        if !self.state.is_terminal() {
            debug_assert!(self.actor_handle.is_some(), "Active run must have actor handle");
        }
    }
}

impl RunManager {
    fn handle(&mut self, cmd: Command) {
        // 处理前检查不变量
        #[cfg(debug_assertions)]
        self.run.check_invariants();

        // 处理命令
        match cmd {
            Command::Transition(event) => {
                if let Ok(new_state) = self.run.state.try_transition(event) {
                    self.run.state = new_state;
                }
            }
            _ => {}
        }

        // 处理后检查不变量
        #[cfg(debug_assertions)]
        self.run.check_invariants();
    }
}
```

#### 5.2 Drop 时检查不变量

```rust
impl Drop for Run {
    fn drop(&mut self) {
        // 终态不变量：资源一定已清理
        if self.state.is_terminal() {
            // INV-R1: 子进程已终止
            debug_assert!(
                self.child_process.is_none(),
                "Child process must be killed before Run is dropped (state={:?})",
                self.state
            );

            // INV-R3: 网络连接已关闭
            debug_assert!(
                self.provider_conn.is_none(),
                "Provider connection must be closed before Run is dropped"
            );
        }
    }
}
```

#### 5.3 contracts crate：声明式契约

```rust
use contracts::*;

impl RunManager {
    /// 状态转移——声明式契约
    #[requires(!self.state.is_terminal(), "Cannot transition from terminal state")]
    #[ensures(ret.is_ok() -> !old(self.state.clone()).is_terminal() || ret.unwrap().is_terminal())]
    pub fn transition(&mut self, event: TransitionEvent) -> Result<RunState, TransitionError> {
        self.state.try_transition(event)
    }

    /// 权限裁决——声明式契约
    #[requires(!path.as_os_str().is_empty(), "Path must not be empty")]
    #[ensures(ret.is_ok())]  // 裁决一定有结果
    pub fn can_write(&self, path: &Path, class: EvidenceClass) -> Result<WriteDecision> {
        self.run.can_write(path, class)
    }
}
```

**contracts crate 的三种模式**：

| 宏 | 行为 | 用途 |
|---|---|---|
| `#[requires]` | assert!（始终检查） | 生产也必须保证的前置条件 |
| `#[debug_requires]` | debug_assert!（仅 Debug） | 开发时辅助 |
| `#[test_requires]` | 仅 `#[cfg(test)]` | 测试时检查 |

---

### 六、不变量的传播

#### 6.1 不变量的层级

```
类型系统不变量（编译时）
  │  "非法状态不可表示"（Layer 3 前一个主题）
  │  → WaitingTool 一定有 ToolCall（enum 变体绑数据）
  │  → 终态不可再转移（exhaustive match）
  │
  ├──→ 运行时不变量（本主题）
  │     → 子进程在终态时一定被杀（Drop 检查）
  │     → 审计日志完整性（transition 后检查）
  │     → 权限裁决一致性（写操作后检查）
  │
  └──→ 测试时不变量（PBT，前一个主题）
        → Model vs SUT 一致性
        → 状态机属性（终态幂等、取消可达）
```

**原则**：能编译时检查的不用运行时检查，能运行时检查的不用测试时检查。

```
编译时 > 运行时 > 测试时

编译时：enum 变体绑数据 → 不可能构造非法状态
运行时：assert! / debug_assert! → 违反时立即发现
测试时：PBT 属性 → 随机输入覆盖更多路径
```

#### 6.2 不可编译时检查的不变量

有些不变量**不可能**在编译时检查：

```rust
// 不可能编译时检查的不变量：

// 1. 子进程在终态时已终止
//    → 进程是 OS 级别的资源，类型系统不知道
//    → 必须 Drop 时 debug_assert

// 2. 审计日志的条目数等于成功转移数
//    → 日志和状态是两个不同的数据
//    → 必须 transition 后 debug_assert

// 3. 网络连接在终态时已关闭
//    → 连接是运行时资源
//    → 必须 Drop 时 debug_assert

// 4. 权限裁决和实际操作一致
//    → 裁决和操作是不同时刻的行为
//    → 必须 debug_assert 或 PBT
```

---

### 七、常见陷阱

#### 陷阱 1：不变量太多太散

```rust
// 反模式：不变量散落在代码各处
fn handle(&mut self, cmd: Command) {
    debug_assert!(!self.state.is_terminal());  // 这里检查
    // ... 100 行代码
    debug_assert!(self.audit.len() > 0);       // 那里检查
    // ... 50 行代码
    debug_assert!(self.child.is_none());        // 另一个地方检查
}

// 正确：不变量集中在一个 check_invariants 方法
fn handle(&mut self, cmd: Command) {
    self.check_invariants();  // 处理前
    // ... 业务逻辑
    self.check_invariants();  // 处理后
}
```

#### 陷阱 2：不变量检查有副作用

```rust
// 危险：不变量检查本身修改状态
fn check_invariants(&self) {
    self.audit.record("invariant check");  // ← 副作用！
    debug_assert!(self.audit.len() > 0);
}

// 正确：不变量检查是纯函数，只读不写
fn check_invariants(&self) {
    debug_assert!(self.audit.len() > 0);  // 只读
}
```

#### 陷阱 3：Release 模式不检查关键不变量

```rust
// 危险：关键不变量用 debug_assert，Release 不检查
debug_assert!(!self.state.is_terminal(), "Cannot transition from terminal");

// 正确：安全关键不变量用 assert!
assert!(!self.state.is_terminal(), "Cannot transition from terminal");
```

#### 陷阱 4：不变量太弱

```rust
// 太弱：只检查状态不为空
debug_assert!(self.state.is_some());

// 有意义：检查状态和数据的关联
debug_assert!(match &self.state {
    RunState::WaitingTool { call, .. } => !call.tool_name.is_empty(),
    _ => true,
}, "WaitingTool must have a valid ToolCall");
```

---

### 八、自测题

1. **DbC 的三个核心概念是什么？**
   - → 前置条件（Precondition）：调用前必须为真；后置条件（Postcondition）：返回后一定为真；不变量（Invariant）：任何时刻都为真

2. **`assert!` 和 `debug_assert!` 的区别？什么时候用哪个？**
   - → assert! 在 Release 也检查，debug_assert! 仅 Debug 检查。安全关键用 assert!，性能敏感用 debug_assert!

3. **为什么有些不变量不可能编译时检查？**
   - → 涉及运行时资源（子进程、网络连接）和跨时刻的行为（审计日志 vs 状态转移），类型系统无法表达

4. **Drop 时检查不变量有什么好处？**
   - → 确保资源清理的不变量一定被检查。如果不变量被违反，在 Drop 时立即发现而不是等到后续操作

5. **"能编译时检查的不用运行时检查"——这个原则的例外是什么？**
   - → 涉及 OS 资源、网络状态、文件系统等运行时环境的不变量，类型系统无法表达

---

### 九、推荐阅读与资源

| 顺序 | 资源 | 重点 |
|---|---|---|
| 1 | Bertrand Meyer "Object-Oriented Software Construction" | DbC 的源头 |
| 2 | contracts crate 文档 | Rust 的声明式契约 |
| 3 | "Rust's Two Kinds of Assert Make for Better Code" | assert vs debug_assert |
| 4 | Eiffel DbC 教程 | DbC 的经典语言实现 |
| 5 | "Design by Contract for Rust" (博客) | Rust 中 DbC 实践 |
| 6 | Codex CLI 断言使用 | 生产级 Agent 的不变量检查 |

---

### 十、三句话总结

1. **不变量 = 系统在任何时刻都必须满足的条件——不显式声明和检查，它们迟早会被违反**
2. **三种断言层级对应三种保证：assert!（生产也检查）、debug_assert!（开发时检查）、cfg(test)（测试时检查）——选错层级 = 要么性能浪费，要么 bug 漏网**
3. **编译时 > 运行时 > 测试时——能编译时保证的不用运行时检查，能运行时检查的不用测试时发现**
