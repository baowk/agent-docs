# 如何架构一个agent

抛开 Kite，纯粹从 Codex / CC / Kite 三者的经验里提炼。下面分**第一性原理 → 骨架 → 关键抽象 → 反向决策（不做什么）→ 技术栈 → 分阶段交付**六段说。

---

## 一、六条第一性原理

我会先把这六条钉在墙上，所有后续设计都从它们派生：

1. **Run 是唯一的一等生命周期实体**。session / turn / task / message 全部是 run 的投影。
2. **控制面追求确定性，运行时追求聪明**。lifecycle 必须笨、必须可证；intelligence 留给 runtime。
3. **沙箱是 OS 级，不是 prompt 级**。提示词不能用作安全边界。
4. **不可表达的非法状态**。状态机用类型系统表达，能在编译期阻止的事不放到运行期。
5. **Provider 是物理边界**。Provider 崩了，lifecycle 继续；lifecycle 崩了，audit 仍可读。
6. **Audit 是 feature 不是 config**。每个决策（取消、降级、拒绝、超时）都留 reason code。

---

## 二、顶层骨架

```
┌──────────────────────────────────────────────────┐
│  Surface Adapters                                │
│  CLI │ TUI │ Web (IPC)│ IDE │ Hook │ Scheduled  │  ← 只做请求解析 / 响应渲染
└────────────────┬─────────────────────────────────┘
                 │ adapter API（ask / cancel / attach / read projection）
┌────────────────▼─────────────────────────────────┐
│  RunManager（生命周期唯一所有者）                  │  ← Rust enum 状态机
│  Run · Owner · Wait · Cancel · Release · Audit  │
└──┬─────────────────┬─────────────────────────┬──┘
   │ contract        │ projection              │ capability check
┌──▼──────────┐ ┌────▼──────────┐ ┌────────────▼──────┐
│  Runtime     │ │  Audit/Replay │ │  Memory + Sessio  │
│  （turn 执行）│ │  Store        │ │  CanWrite-gated   │
└──┬──────────┘ └───────────────┘ └───────────────────┘
   │ ProviderStatus（只读上行） + ToolCall（下行）
┌──▼─────────────────────────────────────────────┐
│  Provider Drivers（model + stream + tool）      │
└──┬─────────────────────────────────────────────┘
   │ syscalls
┌──▼─────────────────────────────────────────────┐
│  OS Sandbox（Seatbelt / Landlock / WASI）       │
└────────────────────────────────────────────────┘
```

四条不可越界的箭头：
- Surface **从不直接** mutate Run state，只走 adapter API
- Runtime **从不直接**写 memory/session，只走 CanWrite
- Provider **从不**回写 lifecycle，只发 ProviderStatus（read-only）
- 任何工具调用**最终**落到沙箱边界

---

## 三、关键抽象（按重要性排序）

### 1. `Run` —— 唯一实体

```rust
struct Run {
    id: RunId,
    owner: Owner,                   // 唯一可 mutate 的 actor
    kind: RunKind,                  // chat / cli-exec / scheduled / background / probe
    origin: Origin,                 // 入口点声明（强制）
    session_id: Option<SessionId>,  // sessionless 必须由 kind 解释
    state: RunState,                // 有限状态机
    waits: Vec<PermissionWait>,     // 终态幂等
    audit: AuditTrail,              // 每次 mutation 必留 reason
}
```

### 2. `RunState` —— 用类型阻止非法转移

```rust
enum RunState {
    Queued,
    Running { provider_phase: ProviderPhase, last_progress: Instant },
    WaitingPermission { wait_id: WaitId, since: Instant },
    Compacting { reason: CompactReason },
    Blocked { source: BlockSource, recoverable: bool },
    Terminal(TerminalReason),       // canceled / failed / completed / restored_no_runtime
}
```
转移函数是 RunManager 内部的 match arms。**任何外部代码无法构造非法转移**。

### 3. `RuntimeExecutable` —— 智能与生命周期的边界

```rust
trait RuntimeExecutable: Send {
    async fn execute_turn(&mut self,
        ctx: TurnContext,
        events: EventSink,
        status: ProviderStatusSink,
    ) -> TurnOutcome;

    fn snapshot(&self) -> RuntimeSnapshot;
    fn release(&mut self, now: Instant);
}
```
Runtime 只对 RunManager 输出 outcome + 状态，**不能反向决定 Run 是否终止**。

### 4. `CanWrite` —— 写入唯一裁决

```rust
fn can_write(run: RunId, class: EvidenceClass) -> WriteDecision;

enum WriteDecision {
    Allow,
    Downgrade { to: EvidenceClass, reason: ReasonCode },
    Reject { reason: ReasonCode },
}
```
Memory 模块绝不本地判断 trust，永远 ask。

### 5. `Permission` —— 静态契约 + 动态匹配

每个工具**编译期**声明它需要的 capability 集合：
```rust
#[capabilities(fs::read("**"), fs::write("$workspace/**"), exec::deny)]
fn edit_file(...) -> ToolResult { ... }
```
permission engine 匹配 allowlist，**不**问 LLM"这个安全吗"。

### 6. `Surface` —— 薄到可被替换

每个 surface 只实现：
```
parse_request() → AdapterRequest
render_response(projection) → display
on_user_signal(cancel/attach/detach)
```
Surface **不持有** lifecycle 状态。WebUI / TUI / IDE 之间换皮不换骨。

---

## 四、关键设计决策（敢/不敢）

### 敢做的

| 决策 | 原因 |
|---|---|
| **Headless 是默认，UI 是 adapter** | 反 CC，向 Codex；让 CI / 远程 / 嵌入永远是一等场景 |
| **WASM 插件而不是 native plugin** | 沙箱内运行第三方代码，语言中立 |
| **SQLite 单体存储**（runs / sessions / memory / audit） | 备份、迁移、replay 都是一个文件 |
| **Replay 是 built-in 不是 nice-to-have** | 每个 run 可从事件日志重放 |
| **Subagent 继承 permission snapshot 而非 live 引用** | 父 revoke 不会让子 agent 突然失权 |
| **Compact / Resume 是 RunState 而非 adapter 行为** | 用户能看到"我在 compact" |
| **Streaming 与 Lifecycle 解耦** | provider 流事件挂消息总线，lifecycle 订阅 |
| **MCP 包成 Provider，不是顶层概念** | 外部模型/工具一致入口 |

### 敢不做的

| 决策 | 原因 |
|---|---|
| **不做 fallback 路径** | fail closed，留诊断而不留兜底 |
| **不做"prompt-as-permission"** | 提示词不可作为安全边界 |
| **不做 multi-agent 自主协同（v1）** | 在 lifecycle 稳定前是负资产 |
| **不做 marketplace（v1）** | 引入信任问题、发版问题 |
| **不做 IDE 内嵌 agent UI** | IDE 是 surface adapter，不是 host |
| **不做"智能取消"** | 取消是 deterministic 的，由 source + reason 决定 |
| **不做共享内存的 in-process 多 agent** | subagent 走独立 runtime + capability snapshot |

---

## 五、技术栈选择

| 层 | 选择 | 理由 |
|---|---|---|
| 核心（lifecycle / sandbox / provider） | **Rust** | 内存安全、并发模型、OS sandbox 绑定成熟 |
| 沙箱 | Seatbelt(macOS) / Landlock(Linux) / Job Object(Win) | OS 提供，零信任设计 |
| 插件 / Skills | **WASM (WASI 0.3)** | 语言中立、沙箱、可分发 |
| Provider 驱动 | Rust trait + 各厂商 SDK | OpenAI/Anthropic/Google/local 平等 |
| 存储 | **SQLite + WAL** | 单文件、可备份、replay 友好 |
| TUI | 同进程 Rust（ratatui） | 启动快、无 IPC |
| Web UI | **本地 HTTP + WebSocket**，独立前端 | 不嵌入；前后端可独立升级 |
| IDE | LSP / DAP-style 协议 | adapter 走标准协议 |
| 配置 | TOML（用户）+ JSON（机器） | 人改 TOML，agent 写 JSON |

---

## 六、分阶段交付（4 阶段，约 12 个月）

### Phase 1（3 个月）：能跑、能稳

最小可用集合：
- RunManager 状态机（带 audit）
- Runtime trait + 一个 Provider（OpenAI 或 Anthropic）
- OS sandbox（macOS 优先）
- CLI surface（exec / loop）
- SQLite 存储
- 基础工具：read / write / grep / shell（带 capability）

**结束信号**：endurance soak 通宵无脏状态、CLI 能跑实际项目任务。

### Phase 2（3 个月）：能记、能审

- Memory + CanWrite 完整
- Audit / Replay 完整
- Web UI adapter（独立前端）
- 多 Provider（含 local model）
- Hooks（fail-closed）

**结束信号**：能 replay 任意历史 run 复现 bug。

### Phase 3（3 个月）：能扩、能委托

- WASM Skills 系统
- Subagent（带 permission snapshot）
- MCP（作为 Provider 子类）
- IDE adapter

**结束信号**：第三方能写出非平凡的 skill 而不破坏 lifecycle。

### Phase 4（3 个月）：能续、能主动

- Long-task memory + resume_context
- Compact handoff
- 受控 proactive behavior（通知不动作）
- 多 agent 协同（在 capability snapshot 框架内）

**结束信号**：跨日任务能 resume 而不丢目标。

---

## 七、和现有系统的关系

| 借鉴 / 反对 | 来源 | 内容 |
|---|---|---|
| 借鉴 | Codex | 收敛 lifecycle、OS sandbox、headless-first、可审计 |
| 借鉴 | CC | 工具 UX 打磨、CLAUDE.md 结构记忆、subagent 模式 |
| 借鉴 | Kite | RunManager 所有权、CanWrite、ProviderStatus、structural decisions |
| 反对 | CC | session-centric、prompt-as-permission、闭源黑盒 |
| 反对 | Codex | 工具生态薄、长任务能力弱、记忆系统单薄 |
| 反对 | Kite | Agent 包未瘦身、CC-style fallback 残留 |

---

## 八、一句话设计宣言

> **生命周期是机械的，智能是可解释的，安全是物理的，状态是不可表达非法的。**

这一句能解释上面所有决策。如果哪一天我做 v2，违反这一句的提案直接退回。

---

## 九、最容易被人质疑的几个点

我先替反对者把质疑列出来，并给出我的回应：

| 质疑 | 我的回应 |
|---|---|
| Rust 太慢上线 | 接受。3 个月 MVP 比 2 个月 Python MVP 慢 1 个月，但少 6 个月返工 |
| WASM 插件生态太小 | 接受 v1 体验。v3 起飞，长期赌 |
| Web UI 独立前端没人爱看 | 反对。Web UI 嵌入式才是产品级，独立才能在 Lifecycle 出事时不连累用户 |
| 不让 LLM 决定权限会显得不智能 | 故意的。智能放语义层，权限是契约层 |
| 不做 in-process 多 agent 是反潮流 | 故意的。先稳，2 年后再说 |
| Replay 投资过早 | 反对。replay 不是为了用户，是为了让你能 debug 自己的 agent |

---

## 十、如果只能听一条建议

> **把"生命周期"从"智能"里彻底拆出来，永远不要让 LLM 拥有 lifecycle decision。**

这一条是 Codex 做对的核心、CC 做模糊的核心、Kite 折腾三轮 plan 才意识到的核心。所有其他设计都是它的派生。

---

需要的话我可以**把这份设计也存成文档**（比如 `docs/architecture/greenfield-agent-design.md` 或者放到一个个人 notes 仓库里），你说一声即可。