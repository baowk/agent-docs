# Property-Based Testing：状态机的覆盖面灾难

### 一、为什么 Agent 必须用 PBT？

Agent 状态机的测试挑战：

```
状态：8 个（Queued, Running, WaitingTool, WaitingPermission, Completed, Canceled, TimedOut, Errored）
事件：10 个（Start, LLMComplete, ToolCall, ToolComplete, PermissionRequired, PermissionGranted, PermissionDenied, Cancel, Timeout, LLMError）

状态 × 事件的组合 = 80 种
其中合法转移 ≈ 15 种
非法转移 ≈ 65 种

如果考虑连续转移（3 步）：
  80 × 80 × 80 = 512,000 种路径

手写单元测试覆盖？不可能。
→ Property-Based Testing 让计算机帮你穷举
```

**示例：你手写的测试可能遗漏的 bug**

```rust
#[test]
fn test_cancel_during_running() { ... }

#[test]
fn test_cancel_during_waiting_tool() { ... }

// 但你忘了测：
// - Cancel 在 WaitingPermission 时
// - Cancel 后紧接着 Timeout
// - 两次 Cancel（幂等性）
// - Cancel 和 ToolComplete 同时到达
// → PBT 自动发现这些路径
```

---

### 二、什么是 Property-Based Testing？

#### 2.1 Example-Based Testing vs Property-Based Testing

```
Example-Based（传统测试）：
  输入：具体值
  断言：具体输出

  #[test]
  fn test_add() {
      assert_eq!(1 + 1, 2);
      assert_eq!(2 + 3, 5);
  }

  问题：只测了 2 个例子，遗漏了无数情况

Property-Based（基于属性的测试）：
  输入：随机生成的值
  断言：属性（对所有输入都成立的规律）

  proptest! {
      |(a in 0..1000i32, b in 0..1000i32)| {
          // 属性 1：加法交换律
          assert_eq!(a + b, b + a);
          // 属性 2：加法结合律
          assert_eq!((a + b) + a, a + (b + a));
      }
  }

  优势：自动测试成百上千个随机输入
```

#### 2.2 PBT 的核心流程

```
1. 定义属性（property）：对所有合法输入都成立的断言
2. 生成随机输入
3. 运行测试
4. 如果失败 → shrink（缩小到最小失败用例）
5. 报告最小失败用例
```

**Shrinking 是 PBT 的杀手锏**：

```
测试失败时：
  输入：[Cancel, ToolComplete, Timeout, Start, Cancel, LLMError, ...]

Shrinking 过程：
  去掉最后一个 → 仍然失败
  去掉倒数第二个 → 仍然失败
  ...
  最小失败用例：[Start, Cancel, Cancel]  ← 两次取消导致 bug！

你拿到的是一个最小的、可复现的失败用例
```

---

### 三、Rust 的 PBT 工具

#### 3.1 proptest vs quickcheck

| 维度 | proptest | quickcheck |
|---|---|---|
| 生成策略 | 组合式 Strategy | Arbitrary trait |
| Shrinking | 自动 + 可自定义 | 自动 |
| 状态机测试 | proptest-state-machine crate | 无原生支持 |
| 生态 | 更活跃（Rust 社区偏好） | 较少更新 |
| 失败用例持久化 | ✅ 自动保存到文件 | ❌ |
| 推荐 | ✅ Agent 项目首选 | - |

#### 3.2 proptest 基础用法

```rust
use proptest::prelude::*;

proptest! {
    #[test]
    fn test_run_state_terminal_is_idempotent(
        state in any::<RunState>().prop_filter("must be terminal", |s| s.is_terminal())
    ) {
        // 属性：终态不接受任何转移
        for event in all_transition_events() {
            let result = state.try_transition(event);
            assert!(matches!(result, Err(TransitionError::AlreadyTerminal { .. })));
        }
    }

    #[test]
    fn test_transition_preserves_invariants(
        state in any::<RunState>(),
        event in any::<TransitionEvent>()
    ) {
        // 属性：转移后状态一定合法
        if let Ok(new_state) = state.try_transition(event) {
            // 不变量 1：终态后不可再转移
            if new_state.is_terminal() {
                for next_event in all_transition_events() {
                    assert!(matches!(
                        new_state.try_transition(next_event),
                        Err(TransitionError::AlreadyTerminal { .. })
                    ));
                }
            }
            // 不变量 2：状态一定在合法集合中
            assert!(is_valid_state(&new_state));
        }
    }
}
```

---

### 四、状态机的 Property-Based Testing

#### 4.1 状态机 PBT 的核心模型

```
Model（抽象模型）
  ↓ 生成命令序列
Command Sequence [Start, ToolCall, Cancel, ...]
  ↓ 执行
SUT（被测系统）
  ↓ 比较
Model 预期结果 == SUT 实际结果？
```

**三要素**：
1. **Model**：状态的纯函数抽象（不需要 I/O）
2. **Command**：可以发给 SUT 的命令
3. **Precondition / Postcondition**：命令的前置/后置条件

#### 4.2 Agent 状态机的 PBT 实现

```rust
use proptest::prelude::*;

/// Agent 状态机的抽象模型
#[derive(Clone, Debug)]
struct RunModel {
    state: RunState,
    tool_call_count: u32,
    permission_request_count: u32,
    cancel_count: u32,
}

impl RunModel {
    fn new() -> Self {
        Self {
            state: RunState::Queued,
            tool_call_count: 0,
            permission_request_count: 0,
            cancel_count: 0,
        }
    }

    /// 模型的转移——纯函数，无副作用
    fn apply(&mut self, event: TransitionEvent) -> Result<RunState, TransitionError> {
        let new_state = self.state.try_transition(event.clone())?;

        // 更新模型状态
        match &event {
            TransitionEvent::ToolCall(_) => self.tool_call_count += 1,
            TransitionEvent::PermissionRequired(_) => self.permission_request_count += 1,
            TransitionEvent::Cancel(_) => self.cancel_count += 1,
            _ => {}
        }

        self.state = new_state;
        Ok(new_state)
    }
}

/// 可以生成的命令
#[derive(Clone, Debug)]
enum RunCommand {
    Start,
    LLMComplete,
    LLMError(String),
    ToolCall(ToolCall),
    ToolComplete(ToolOutput),
    ToolError(String),
    PermissionRequired(PermissionRequest),
    PermissionGranted,
    PermissionDenied,
    Cancel(CancelReason),
    Timeout,
}

impl RunCommand {
    /// 命令的前置条件——只有满足时才生成
    fn precondition(&self, model: &RunModel) -> bool {
        use RunCommand::*;
        match self {
            Start => matches!(model.state, RunState::Queued),
            LLMComplete => matches!(model.state, RunState::Running),
            LLMError(_) => matches!(model.state, RunState::Running),
            ToolCall(_) => matches!(model.state, RunState::Running),
            ToolComplete(_) => matches!(model.state, RunState::WaitingTool),
            ToolError(_) => matches!(model.state, RunState::WaitingTool),
            PermissionRequired(_) => matches!(model.state, RunState::Running),
            PermissionGranted => matches!(model.state, RunState::WaitingPermission),
            PermissionDenied => matches!(model.state, RunState::WaitingPermission),
            Cancel(_) => !model.state.is_terminal(),
            Timeout => !model.state.is_terminal(),
        }
    }
}

/// 生成满足前置条件的命令序列
fn generate_commands(model: &RunModel) -> Vec<RunCommand> {
    let all = vec![
        RunCommand::Start,
        RunCommand::LLMComplete,
        RunCommand::ToolCall(ToolCall::default()),
        RunCommand::ToolComplete(ToolOutput::default()),
        RunCommand::PermissionRequired(PermissionRequest::default()),
        RunCommand::PermissionGranted,
        RunCommand::PermissionDenied,
        RunCommand::Cancel(CancelReason::User),
        RunCommand::Timeout,
        RunCommand::LLMError("test".into()),
        RunCommand::ToolError("test".into()),
    ];

    all.into_iter()
        .filter(|cmd| cmd.precondition(model))
        .collect()
}

proptest! {
    /// 核心属性：对任意合法命令序列，模型和 SUT 的结果一致
    #[test]
    fn test_state_machine_model_consistency(
        commands in prop::collection::vec(
            any::<TransitionEvent>(),
            0..20  // 最多 20 步的随机命令序列
        )
    ) {
        let mut model = RunModel::new();
        let mut sut = RunStateMachine::new();  // 实际的状态机实现

        for event in commands {
            // 模型转移
            let model_result = model.apply(event.clone());

            // SUT 转移
            let sut_result = sut.try_transition(event);

            // 后置条件：模型和 SUT 必须一致
            match (model_result, sut_result) {
                (Ok(model_state), Ok(sut_state)) => {
                    assert_eq!(model_state, sut_state);
                }
                (Err(_), Err(_)) => {
                    // 两者都拒绝转移 → 一致
                }
                (model_result, sut_result) => {
                    panic!(
                        "Model and SUT disagree!\n  Model: {:?}\n  SUT: {:?}",
                        model_result, sut_result
                    );
                }
            }
        }
    }
}
```

---

### 五、Agent 状态机的关键属性

#### 5.1 终态幂等性

```
属性：对任意终态 S 和任意事件 E，try_transition(S, E) 一定返回 AlreadyTerminal
```

```rust
proptest! {
    #[test]
    fn terminal_state_is_idempotent(
        terminal in prop_oneof![
            Just(RunState::Completed),
            Just(RunState::Canceled),
            Just(RunState::TimedOut),
            Just(RunState::Errored),
        ],
        event in any::<TransitionEvent>()
    ) {
        let result = terminal.try_transition(event);
        assert!(matches!(result, Err(TransitionError::AlreadyTerminal { .. })));
    }
}
```

#### 5.2 转移保终态

```
属性：如果转移成功且结果是终态，则后续所有转移一定失败
```

```rust
proptest! {
    #[test]
    fn transition_to_terminal_is_final(
        initial in any::<RunState>().prop_filter("must be active", |s| !s.is_terminal()),
        event in any::<TransitionEvent>()
    ) {
        if let Ok(new_state) = initial.try_transition(event) {
            if new_state.is_terminal() {
                // 到达终态后，任何转移都必须失败
                for next_event in all_transition_events() {
                    assert!(matches!(
                        new_state.try_transition(next_event),
                        Err(TransitionError::AlreadyTerminal { .. })
                    ));
                }
            }
        }
    }
}
```

#### 5.3 取消从任何活跃状态可达

```
属性：对任意非终态 S，Cancel 事件一定导致终态
```

```rust
proptest! {
    #[test]
    fn cancel_always_reaches_terminal(
        state in any::<RunState>().prop_filter("must be active", |s| !s.is_terminal()),
        reason in any::<CancelReason>()
    ) {
        let result = state.try_transition(TransitionEvent::Cancel(reason));
        assert!(matches!(result, Ok(RunState::Canceled { .. })));
    }
}
```

#### 5.4 审计日志完整性

```
属性：状态转移的次数 == 审计日志的条目数
```

```rust
proptest! {
    #[test]
    fn audit_trail_completeness(
        commands in prop::collection::vec(any::<TransitionEvent>(), 0..20)
    ) {
        let mut model = RunModel::new();
        let mut audit_count = 0;

        for event in commands {
            if let Ok(_) = model.apply(event) {
                audit_count += 1;
            }
        }

        // 审计日志条目数必须等于成功转移次数
        assert_eq!(model.audit_count(), audit_count);
    }
}
```

---

### 六、proptest-state-machine：有状态 PBT

#### 6.1 为什么需要专门的状态机库？

普通的 proptest 测试**无状态**——每次测试是独立的。但 Agent 的状态机是**有状态**的——前一个命令的结果影响后一个命令的前置条件。

`proptest-state-machine` crate 专门解决这个问题。

#### 6.2 使用模式

```rust
use proptest_state_machine::{ReferenceStateMachine, StateMachineTest};

/// 参考状态机（模型）——纯函数，定义合法行为
enum RunCommand {
    Start,
    ToolCall(ToolCall),
    Cancel,
    Timeout,
    ToolComplete,
}

/// 参考模型
#[derive(Clone, Debug)]
struct RefModel {
    state: RunState,
}

impl ReferenceStateMachine for RefModel {
    type State = Self;
    type Transition = RunCommand;

    fn init_state() -> BoxedStrategy<Self::State> {
        Just(RefModel { state: RunState::Queued }).boxed()
    }

    fn transitions(state: &Self::State) -> BoxedStrategy<Self::Transition> {
        let available: Vec<_> = match state.state {
            RunState::Queued => vec![RunCommand::Start],
            RunState::Running => vec![
                RunCommand::ToolCall(ToolCall::default()),
                RunCommand::Cancel,
                RunCommand::Timeout,
            ],
            RunState::WaitingTool => vec![
                RunCommand::ToolComplete,
                RunCommand::Cancel,
                RunCommand::Timeout,
            ],
            _ => vec![],  // 终态不接受命令
        };

        if available.is_empty() {
            proptest::arbitrary::empty().boxed()
        } else {
            proptest::sample::select(available).boxed()
        }
    }

    fn preconditions(state: &Self::State, transition: &Self::Transition) -> bool {
        // 只有满足前置条件的命令才会被生成
        transition.precondition(&state.state)
    }

    fn apply(mut state: Self::State, transition: &Self::Transition) -> Self::State {
        state.state = state.state.try_transition(transition.into()).unwrap();
        state
    }
}

/// SUT（被测系统）——实际的 RunManager
struct RunManagerTest {
    handle: RunManagerHandle,
    actual_state: RunState,
}

impl StateMachineTest for RunManagerTest {
    type SystemUnderTest = Self;
    type Reference = RefModel;

    fn init_test(
        ref_state: &<Self::Reference as ReferenceStateMachine>::State,
    ) -> Self::SystemUnderTest {
        RunManagerTest {
            handle: RunManagerHandle::spawn(Run::new()),
            actual_state: ref_state.state,
        }
    }

    fn apply(
        mut sut: Self::SystemUnderTest,
        ref_state: &<Self::Reference as ReferenceStateMachine>::State,
        transition: <Self::Reference as ReferenceStateMachine>::Transition,
    ) -> Self::SystemUnderTest {
        // 执行命令
        match transition {
            RunCommand::Start => {
                let _ = block_on(sut.handle.start());
            }
            RunCommand::Cancel => {
                let _ = block_on(sut.handle.cancel(CancelReason::User));
            }
            _ => {}
        }

        // 后置条件：SUT 状态和模型一致
        let actual = block_on(sut.handle.get_state()).unwrap();
        assert_eq!(actual, ref_state.state);

        sut.actual_state = actual;
        sut
    }

    fn check_invariants(
        &self,
        ref_state: &<Self::Reference as ReferenceStateMachine>::State,
    ) {
        // 不变量检查
        assert_eq!(self.actual_state, ref_state.state);
    }
}
```

---

### 七、常见陷阱

#### 陷阱 1：属性太弱

```rust
// 太弱的属性：几乎永远通过，但不验证有意义的东西
proptest! {
    |(state in any::<RunState>())| {
        assert!(state.is_terminal() || !state.is_terminal());  // 废话！
    }
}

// 有意义的属性：
proptest! {
    |(state in any::<RunState>())| {
        // 终态不可再转移
        if state.is_terminal() {
            for event in all_events() {
                assert!(state.try_transition(event).is_err());
            }
        }
    }
}
```

#### 陷阱 2：前置条件太严格

```rust
// 太严格：几乎所有命令都被过滤，测试空转
fn precondition(cmd: &RunCommand, model: &RunModel) -> bool {
    false  // 没有命令满足条件 → 测试什么都没测
}

// 正确：基于当前状态过滤
fn precondition(cmd: &RunCommand, model: &RunModel) -> bool {
    cmd.is_valid_in(&model.state)
}
```

#### 陷阱 3：忘记 Shrinking

```rust
// 如果自定义 Strategy 但没实现 shrink，失败用例可能很大
prop::collection::vec(any::<TransitionEvent>(), 0..100)
// → 失败时可能有一个 50 步的序列
// → 如果实现了 shrink，会缩小到 3-5 步

// proptest 自带的 Strategy 有自动 shrinking
// 自定义 Strategy 需要手动实现
```

#### 陷阱 4：模型和 SUT 不一致

```rust
// 最常见的 bug：模型的行为和 SUT 不一致
// 但你只测模型，没有对比 SUT

// 正确：模型是"规范"，SUT 是"实现"
// 每一步都比较两者的结果
```

---

### 八、自测题

1. **PBT 和传统单元测试的核心区别？**
   - → 传统测试用具体输入，PBT 用随机输入 + 属性断言。PBT 自动穷举大量输入

2. **Shrinking 是什么？为什么重要？**
   - → 测试失败时自动缩小到最小失败用例。没有它，失败用例可能有几百步，无法定位 bug

3. **Agent 状态机的四个关键属性是什么？**
   - → 终态幂等性、转移保终态、取消从任何活跃状态可达、审计日志完整性

4. **为什么需要状态机 PBT（proptest-state-machine）？**
   - → 普通 PBT 是无状态的，但 Agent 状态机是有状态的——前一步的结果影响后一步的前置条件

5. **"属性太弱"是什么意思？**
   - → 属性几乎永远通过，但没有验证有意义的东西。例如 `assert!(true)` 永远通过但什么都不测

---

### 九、推荐阅读与资源

| 顺序 | 资源 | 重点 |
|---|---|---|
| 1 | "Property-Based Testing" (propertesting.com) | 在线教科书，从入门到状态机 |
| 2 | proptest crate 文档 | Rust PBT 工具 |
| 3 | proptest-state-machine crate 文档 | Rust 有状态 PBT |
| 4 | John Hughes "Testing the Hard Stuff" 演讲 | QuickCheck 创始人的经验 |
| 5 | "Finding Race Conditions with QuickCheck" | 并发 bug 的 PBT 发现 |
| 6 | Scott Wlaschin "Property-Based Testing in a Nutshell" | F# 视角但理论通用 |

---

### 十、三句话总结

1. **Agent 状态机有 80+ 种 (state, event) 组合、50 万+ 种 3 步路径——手写测试不可能覆盖，必须用 PBT 自动穷举**
2. **PBT 的核心是属性——不是"输入 X 输出 Y"，而是"对所有合法输入，某个规律一定成立"——终态幂等、取消可达、审计完整**
3. **状态机 PBT = Model（规范）+ SUT（实现）+ 自动生成命令序列 + 每步比较——发现你没想到的路径组合**
