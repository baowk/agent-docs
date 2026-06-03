# Replay & Audit：debug 与合规

### 一、为什么 Agent 必须理解 Replay & Audit？

Agent 的 debug 比传统软件难一个数量级——**传统软件可以重现 bug，Agent 不能**：

```
传统软件的 debug：
  → 复现 bug → 设断点 → 看变量 → 找到根因
  → 99% 的 bug 可以复现

Agent 的 debug：
  → 同样的 prompt → 不同的输出（LLM 非确定性）
  → 工具返回了不同的结果（外部状态变化）
  → 多 Agent 交错顺序不同（并发不确定）
  → 温度、模型版本、安全过滤都可能变了
  → 99% 的 Agent bug 无法精确复现

没有 Replay → 无法 debug
没有 Audit → 无法合规
```

**AgenticRail 的核心观点**：*"The fundamental problem with AI agent audit logs: the model writes them. An LLM-based agent records what it believes it did — not what it provably executed."*

---

### 二、为什么 Agent 不能自己写审计日志？

```
LLM 是概率系统——它"推断"下一步，不是"执行"程序

自我报告的失败模式：
  → Agent 处理贷款申请
  → Agent 认为"身份验证已经执行了"（因为上下文暗示应该执行了）
  → 实际上身份验证从未执行
  → Agent 记录 "identity_verified: true"
  → 审计日志看起来正确——但实际是错的

这是幻觉吗？不完全是。
  → LLM 在做"统计上最合理的推断"
  → 但推断 ≠ 执行
  → 把推断记录为执行 = 伪造审计日志

OWASP LLM Top 10 把这叫做"Excessive Agency"——模型跳过了必需步骤
```

---

### 三、Deterministic Replay 的两大原语

#### 3.1 原语一：结构化执行追踪

```
每一个有意义的步骤都必须被捕获为结构化的 append-only 事件
→ 这不是日志（logs），是事件溯源（event sourcing）

传统日志 vs 结构化追踪：

传统日志：
  "User asked to list files"
  "Called bash tool"
  "Returned 5 files"
  → 非结构化、有损、人和机器混在一起

结构化追踪：
  {"run_id": "abc", "step_id": 3, "kind": "llm_call",
   "input": {"prompt": "..."}, "output": {"tool_calls": [...]},
   "metadata": {"model": "gpt-4o-2024-08-06", "temperature": 0}}

  {"run_id": "abc", "step_id": 4, "kind": "tool_call",
   "input": {"tool": "bash", "args": {"command": "ls"}},
   "output": {"stdout": "main.rs\nlib.rs", "exit_code": 0},
   "metadata": {"tool_version": "1.2.0"}}
```

**必须记录的字段**：

| 字段 | 为什么 |
|---|---|
| `run_id` | 标识一次完整执行 |
| `step_id` | 单调递增，保证顺序 |
| `timestamp` | 时间依赖逻辑 + 时钟虚拟化 |
| `kind` | 事件类型（llm_call / tool_call / decision） |
| `input` | 结构化输入 |
| `output` | 结构化输出 |
| `metadata` | model_id、temperature、tool_version 等 |

#### 3.2 Rust 实现

```rust
use serde::{Deserialize, Serialize};
use std::io::Write;

/// 单个追踪事件
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct TraceEvent {
    pub run_id: String,
    pub step_id: u64,
    pub timestamp_ms: u64,
    pub kind: EventKind,
    pub input: serde_json::Value,
    pub output: serde_json::Value,
    pub metadata: serde_json::Value,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum EventKind {
    LlmCall,
    ToolCall,
    Decision,
    StateTransition,
    Error,
}

/// Append-only JSONL 追踪写入器
pub struct TraceWriter {
    run_id: String,
    step_counter: u64,
    file: std::fs::File,
}

impl TraceWriter {
    pub fn new(run_id: &str, path: &std::path::Path) -> Result<Self> {
        let file = std::fs::OpenOptions::new()
            .create(true)
            .append(true)    // append-only！
            .open(path)?;

        Ok(Self {
            run_id: run_id.to_string(),
            step_counter: 0,
            file,
        })
    }

    /// 记录一个事件——append-only，不可修改
    pub fn record(
        &mut self,
        kind: EventKind,
        input: serde_json::Value,
        output: serde_json::Value,
        metadata: serde_json::Value,
    ) -> Result<TraceEvent> {
        self.step_counter += 1;
        let now = std::time::SystemTime::now()
            .duration_since(std::time::UNIX_EPOCH)?
            .as_millis() as u64;

        let event = TraceEvent {
            run_id: self.run_id.clone(),
            step_id: self.step_counter,
            timestamp_ms: now,
            kind,
            input,
            output,
            metadata,
        };

        // 写入 JSONL
        let mut line = serde_json::to_string(&event)?;
        line.push('\n');
        self.file.write_all(line.as_bytes())?;
        self.file.flush()?;  // 确保 fsync

        Ok(event)
    }
}
```

---

### 四、Replay 引擎

#### 4.1 非确定性来源与替换

```
Agent 执行中的 6 种非确定性：

1. LLM 采样 → 用记录的响应替换
2. 工具返回值 → 用记录的输出替换
3. 系统时钟 → 用记录的时间戳替换（时钟虚拟化）
4. 数据漂移 → 用记录的数据替换
5. 并发顺序 → 用 step_id 排序
6. 配置漂移 → 用记录的 metadata 验证
```

#### 4.2 Replay 实现

```rust
/// Replay 引擎——从追踪记录重建执行
pub struct ReplayEngine {
    events: Vec<TraceEvent>,
    cursor: usize,
}

impl ReplayEngine {
    pub fn from_trace(path: &std::path::Path) -> Result<Self> {
        let content = std::fs::read_to_string(path)?;
        let events: Vec<TraceEvent> = content
            .lines()
            .filter(|l| !l.is_empty())
            .map(|l| serde_json::from_str(l))
            .collect::<Result<_, _>>()?;

        Ok(Self { events, cursor: 0 })
    }

    /// 替换 LLM 调用——返回记录的响应
    pub fn replay_llm_call(
        &mut self,
        _request: &LlmRequest,
    ) -> Result<LlmResponse> {
        let event = self.next_event(EventKind::LlmCall)?;
        let response: LlmResponse = serde_json::from_value(event.output)?;
        Ok(response)
    }

    /// 替换工具调用——返回记录的输出
    pub fn replay_tool_call(
        &mut self,
        _tool_name: &str,
        _args: &serde_json::Value,
    ) -> Result<ToolOutput> {
        let event = self.next_event(EventKind::ToolCall)?;
        let output: ToolOutput = serde_json::from_value(event.output)?;
        Ok(output)
    }

    /// 时钟虚拟化——返回记录的时间
    pub fn replay_timestamp(&mut self) -> Result<u64> {
        // 返回当前事件的时间戳
        Ok(self.events.get(self.cursor)
            .map(|e| e.timestamp_ms)
            .unwrap_or(0))
    }

    fn next_event(&mut self, expected_kind: EventKind) -> Result<&TraceEvent> {
        if self.cursor >= self.events.len() {
            return Err(anyhow!("No more events in trace"));
        }

        let event = &self.events[self.cursor];

        // 验证事件类型匹配
        if std::mem::discriminant(&event.kind) != std::mem::discriminant(&expected_kind) {
            return Err(anyhow!(
                "Event kind mismatch: expected {:?}, got {:?} at step {}",
                expected_kind, event.kind, event.step_id
            ));
        }

        self.cursor += 1;
        Ok(event)
    }

    /// 验证 replay 的完整性——检查是否所有事件都被消费
    pub fn verify_complete(&self) -> Result<()> {
        if self.cursor != self.events.len() {
            return Err(anyhow!(
                "Incomplete replay: consumed {} of {} events",
                self.cursor, self.events.len()
            ));
        }
        Ok(())
    }
}
```

---

### 五、审计日志的六大要求

来自 AgenticRail 的生产级审计日志规范：

| # | 要求 | 应用层日志 | 基础设施层 Receipt |
|---|---|---|---|
| 1 | **执行前记录** | ❌ 执行后写（或失败时丢失） | ✅ Gate 决定在执行前写入 |
| 2 | **Nonce 防重放** | ❌ 相同步骤可以重复记录 | ✅ Nonce 只能用一次 |
| 3 | **密码学完整性** | ❌ 数据库记录可以修改 | ✅ HMAC 签名，修改即破坏 |
| 4 | **序列封印** | ❌ 可以追加"没发生"的步骤 | ✅ 封印后不可追加 |
| 5 | **独立于模型** | ❌ 模型决定记什么 | ✅ Gate 是独立系统 |
| 6 | **Fail-closed** | ❌ 没检查就 ALLOW | ✅ 任何歧义都 DENY/HALT |

#### 5.1 执行前 Receipt

```
关键原则：先记录，后执行

错误流程：
  Agent 决定 → 执行 bash → 记录"执行了 bash"
  → 执行失败 → 没有记录 → 审计日志缺失
  → LLM 幻觉 → 记录了"执行了"但实际没执行

正确流程：
  Agent 决定 → Gate 写 Receipt → 然后执行
  → 执行失败 → Receipt 仍在（记录了"尝试执行"）
  → LLM 幻觉 → 没有 Receipt = 没执行
```

#### 5.2 HMAC 签名的 Receipt

```rust
use hmac::{Hmac, Mac};
use sha2::Sha256;

type HmacSha256 = Hmac<Sha256>;

/// 密码学签名的审计 Receipt
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct AuditReceipt {
    pub sequence_id: String,
    pub step: String,
    pub step_order: u32,
    pub decision: GateDecision,
    pub nonce: String,          // UUID，只用一次
    pub timestamp_ms: u64,
    pub hmac: String,           // 签名——任何修改都破坏
    pub key_id: String,         // 签名密钥 ID
}

#[derive(Clone, Debug, Serialize, Deserialize)]
#[serde(rename_all = "UPPERCASE")]
pub enum GateDecision {
    Allow,
    Deny,
    Halt,
}

impl AuditReceipt {
    /// 创建并签名 Receipt
    pub fn create(
        sequence_id: &str,
        step: &str,
        step_order: u32,
        decision: GateDecision,
        nonce: &str,
        signing_key: &[u8],
        key_id: &str,
    ) -> Result<Self> {
        let timestamp_ms = std::time::SystemTime::now()
            .duration_since(std::time::UNIX_EPOCH)?
            .as_millis() as u64;

        // 先构造不含 hmac 的 receipt
        let mut receipt = Self {
            sequence_id: sequence_id.to_string(),
            step: step.to_string(),
            step_order,
            decision,
            nonce: nonce.to_string(),
            timestamp_ms,
            hmac: String::new(),
            key_id: key_id.to_string(),
        };

        // 计算签名——覆盖所有字段（hmac 为空）
        let canonical = receipt.canonical_json();
        let mut mac = HmacSha256::new_from_slice(signing_key)?;
        mac.update(canonical.as_bytes());
        let result = mac.finalize();
        receipt.hmac = hex::encode(result.into_bytes());

        Ok(receipt)
    }

    /// 验证签名——任何修改都会失败
    pub fn verify(&self, signing_key: &[u8]) -> bool {
        let mut receipt = self.clone();
        let stored_hmac = receipt.hmac.clone();
        receipt.hmac = String::new();

        let canonical = receipt.canonical_json();
        let mut mac = HmacSha256::new_from_slice(signing_key).unwrap();
        mac.update(canonical.as_bytes());
        let result = mac.finalize();
        let computed = hex::encode(result.into_bytes());

        computed == stored_hmac
    }

    /// 规范化 JSON（key 排序，无空格）
    fn canonical_json(&self) -> String {
        // 确定性序列化：key 排序，无额外空格
        let mut map = serde_json::Map::new();
        map.insert("sequence_id".into(), serde_json::Value::String(self.sequence_id.clone()));
        map.insert("step".into(), serde_json::Value::String(self.step.clone()));
        map.insert("step_order".into(), serde_json::Value::Number(self.step_order.into()));
        map.insert("decision".into(), serde_json::to_value(&self.decision).unwrap());
        map.insert("nonce".into(), serde_json::Value::String(self.nonce.clone()));
        map.insert("timestamp_ms".into(), serde_json::Value::Number(self.timestamp_ms.into()));
        map.insert("hmac".into(), serde_json::Value::String(self.hmac.clone()));
        map.insert("key_id".into(), serde_json::Value::String(self.key_id.clone()));

        serde_json::to_string(&serde_json::Value::Object(map)).unwrap()
    }
}
```

---

### 六、Nonce 防重放

```
每个 Gate 请求携带一个 UUID nonce——只使用一次

三种需要防重放的场景：

1. 网络重试循环
   → Agent 超时后重试 → 同一请求执行两次
   → 没有 nonce → 审计日志有两条记录
   → 有 nonce → 第二次被拒绝（REPLAY_NONCE）

2. 对抗性重放
   → 攻击者捕获合法请求 → 重新提交
   → nonce + 时间窗口 → 即使改时间戳也被拒绝

3. Agent 循环
   → Agent 在循环中重复提交已完成的步骤
   → nonce 拒绝 → Agent 收到明确错误
```

```rust
/// Nonce 验证器
pub struct NonceLedger {
    used_nonces: HashSet<String>,
    sequence_id: String,
}

impl NonceLedger {
    pub fn new(sequence_id: &str) -> Self {
        Self {
            used_nonces: HashSet::new(),
            sequence_id: sequence_id.to_string(),
        }
    }

    /// 检查并记录 nonce
    pub fn check_and_record(&mut self, nonce: &str) -> NonceResult {
        if self.used_nonces.contains(nonce) {
            NonceResult::ReplayDetected
        } else {
            self.used_nonces.insert(nonce.to_string());
            NonceResult::FirstUse
        }
    }
}

pub enum NonceResult {
    FirstUse,
    ReplayDetected,
}
```

---

### 七、时间戳新鲜度与序列封印

```
时间戳新鲜度（Timestamp Freshness）：
  → ts_ms 必须在当前时间的 ±300 秒内
  → 超出范围 → STALE_TIMESTAMP 拒绝
  → 防止"旧请求重新提交"攻击

序列封印（Sequence Sealing）：
  → 所有步骤完成后，序列被"封印"
  → 封印后不能再追加步骤
  → 防止"事后插入没发生的步骤"

封印的 Receipt：
  {
    "sequence_id": "run-abc",
    "step": "SEAL",
    "step_order": 42,
    "decision": "SEALED",
    "nonce": "...",
    "timestamp_ms": 1746748812041,
    "hmac": "..."
  }

  → 封印 Receipt 的 step_order 比所有步骤都大
  → 验证时检查封印存在 → 序列完整
```

---

### 八、合规框架对齐

```
同一个 Receipt Chain 满足三大合规框架：

ISO 42001 A.6.1.6（运行日志）：
  → 要求能够重建 AI 系统行为
  → Receipt Chain 提供逐步重建 + 密码学完整性

EU AI Act Article 12（日志义务）：
  → 要求高风险 AI 系统的日志支持事后监控和事故调查
  → 执行前 Receipt + 独立于模型 → 直接满足

NIST AI RMF Measure 2.5（运行监控）：
  → 要求监控机制检测性能下降和异常行为
  → Gate 决策实时暴露策略违规、步骤乱序、重放尝试

一个 Receipt Chain → 三个框架同时满足
```

---

### 九、常见陷阱

#### 陷阱 1：用应用层日志代替审计日志

```
错误：让 Agent 自己写日志
  → LLM 幻觉 → 记录了没执行的操作
  → 执行失败 → 没有记录
  → 恶意 Agent → 篡改日志

正确：基础设施层 Receipt
  → Gate 在执行前写入
  → 独立于 LLM
  → HMAC 签名不可篡改
```

#### 陷阱 2：追踪记录不包含足够信息

```
错误：只记录 input/output
  → 不知道用的什么模型 → replay 可能用错版本
  → 不知道 temperature → replay 行为可能不同
  → 不知道工具版本 → replay 可能调不同 API

正确：metadata 包含所有上下文
  → model_id, temperature, top_p, max_tokens
  → tool_version, tool_config
  → system_prompt hash
```

#### 陷阱 3：忘记时钟虚拟化

```
错误：replay 时用真实时间
  → 代码中有 if time.now() > deadline → 永远不会触发
  → 或者提前触发

正确：replay 时用记录的时间戳
  → replay_timestamp() 返回事件记录时的时间
  → 所有时间依赖逻辑用虚拟时钟
```

#### 陷阱 4：不验证 replay 完整性

```
错误：replay 后不检查是否消费了所有事件
  → 可能遗漏了步骤 → replay 不完整

正确：replay 结束后 verify_complete()
  → 确认消费的事件数 == 追踪中的事件数
  → 不等 → 说明有遗漏或多余
```

---

### 十二、自测题

1. **为什么 Agent 不能自己写审计日志？**
   - → LLM 是概率系统，它"推断"下一步而非"执行"程序。推断 ≠ 执行，自我报告的日志可能记录了"推断的执行"而非"实际执行"

2. **Deterministic Replay 需要替换哪 6 种非确定性来源？**
   - → LLM 采样、工具返回值、系统时钟、数据漂移、并发顺序、配置漂移

3. **审计日志的六大要求？**
   - → 执行前记录、Nonce 防重放、密码学完整性、序列封印、独立于模型、Fail-closed

4. **Nonce 防重放解决哪三种场景？**
   - → 网络重试循环、对抗性重放、Agent 循环重复提交

5. **一个 Receipt Chain 如何满足三个合规框架？**
   - → ISO 42001 需要重建行为、EU AI Act 需要事后调查、NIST 需要异常检测——执行前 Receipt + 独立于模型 + HMAC 完整性同时满足三者

---

### 十、生产级实现参考

以下内容来自 Claude Code (TypeScript) 和 Codex CLI (Rust) 的真实源码，展示生产级 Agent 如何实现审计与可观测性。

#### 10.1 Codex CLI：Rollout 追踪 + SQLite 审计 + OpenTelemetry

**关键文件**：`state/src/audit.rs`、`state/src/log_db.rs` (23.8KB)、`core/src/session/rollout_reconstruction.rs` (14.7KB)、`state/src/telemetry.rs` (5.5KB)

Codex 实现了本文档描述的大部分审计要求：

**审计存储（audit.rs）**：
```
ThreadStateAuditRow 结构：
  id: String              → thread 唯一标识
  rollout_path: PathBuf   → 完整 rollout 日志路径
  archived: bool          → 是否归档
  source: String          → 来源（Main/SubAgent）
  model_provider: String  → 模型提供者

关键设计：
  → read_thread_state_audit_rows() 以只读模式打开 SQLite
  → create_if_missing(false) → 不会创建或修复数据库
  → log_statements(LevelFilter::Off) → 审计查询不产生日志噪声
  → 满足"独立于模型"要求——审计系统不依赖 LLM
```

**Rollout 追踪（完整执行轨迹）**：
```
Rollout 文件（JSONL 格式）：
  → 每个 Turn 记录完整的事件流
  → 包含：LLM 调用、工具调用、决策、状态转换
  → 满足"结构化执行追踪"要求

Rollout 重建（rollout_reconstruction.rs 14.7KB）：
  → 从 rollout 日志重建 Session 状态
  → 支持 replay（从记录恢复状态）
  → 满足"Deterministic Replay"的前提条件

Turn 元数据（turn_metadata.rs 17.4KB）：
  → 追踪每个 Turn 的详细元数据
  → 包含：trace_id、model_info、truncation_policy
  → 满足"metadata 包含所有上下文"要求
```

**遥测系统（telemetry.rs）**：
```
CompactionEvent：
  trigger: CompactionTrigger (Auto/Manual)
  reason: CompactionReason (UserRequested/ContextWindowApproaching/MidTurn)
  strategy: CompactionPhase (StandaloneTurn/MidTurn)
  status: 成功/失败

HookRunFact：
  hook 执行指标
  → 执行时间、结果、上下文注入量

OpenTelemetry 集成（otel/ crate）：
  → 标准化的分布式追踪
  → 可对接 Grafana/Jaeger 等可观测性平台
  → 满足"合规级审计"的遥测需求
```

**与本文档六大要求的对照**：

| 要求 | Codex 实现状态 | 说明 |
|---|---|---|
| 执行前记录 | ✅ 部分 | Rollout 记录完整轨迹，但非 HMAC 签名 |
| Nonce 防重放 | ❌ | 无 Nonce 机制 |
| 密码学完整性 | ❌ | 无 HMAC 签名 |
| 序列封印 | ❌ | 无封印机制 |
| 独立于模型 | ✅ | 审计系统不依赖 LLM |
| Fail-closed | ✅ | SafetyCheck 无沙箱时回退到 AskUser/Reject |

#### 10.2 Claude Code：Transcript 记录 + CostTracker

**关键文件**：`src/services/`、`src/utils/`、`src/QueryEngine.ts`

```
审计机制：
  → recordTranscript() 记录对话
  → flushSessionStorage() 持久化
  → logEvent() 分析事件记录

CostTracker（costTracker.ts 10.5KB）：
  → 追踪每次 LLM 调用的 token 成本
  → 精确到 input_tokens / output_tokens
  → 累计成本控制

Compaction 感知：
  → SDKCompactBoundaryMessage 标记压缩边界
  → compact-2026-01-12 beta header 启用服务端压缩
  → 客户端感知但不确定制压缩逻辑

缺失的生产级审计：
  → 没有 HMAC 签名 Receipt
  → 没有 Nonce 防重放
  → 没有 Rollout 重建
  → 依赖 API 侧的 session 持久化
```

#### 10.3 对照与启示

| 维度 | Codex | Claude Code |
|---|---|---|
| 审计存储 | SQLite（只读查询） | sessionStorage |
| Rollout 追踪 | **完整**（reconstruction 14.7KB） | 依赖 API |
| 遥测 | **OpenTelemetry + 自定义事件** | logEvent 分析 |
| 成本追踪 | 内置 | costTracker.ts (10.5KB) |
| 可重建性 | **高**（rollout JSONL） | 低（依赖 API） |
| 合规级审计 | 基础（缺 HMAC/Nonce） | 无 |

**关键启示**：
1. **两个生产级 Agent 都未实现完整的 Receipt Chain**——本文档描述的 HMAC 签名、Nonce 防重放、序列封印是理想状态，当前产品更依赖基础日志 + 沙箱 + 权限控制的组合
2. **Codex 的 Rollout 追踪是最接近 Deterministic Replay 的实现**——JSONL 格式记录完整轨迹，支持状态重建，但缺少密码学完整性保证
3. **审计和可观测性是不同层次**——Codex 用 OpenTelemetry 做运行时可观测性，用 SQLite audit 做事后审计；两者互补
4. **"独立于模型"是最基本也最重要的要求**——两个 Agent 都做到了审计系统不依赖 LLM 写日志

> 完整对照见 [源码实现对照文档](../reference/源码实现对照-Claude-Code-vs-Codex.md)

---

### 十一、推荐阅读与资源

| 顺序 | 资源 | 重点 |
|---|---|---|
| 1 | Sakura Sky "Deterministic Replay for AI Agents" | 结构化追踪 + Replay 引擎实现 |
| 2 | AgenticRail "AI Agent Audit Log Best Practices" | 六大审计要求 + HMAC Receipt |
| 3 | arXiv "Agent Record & Replay" | AgentRR 范式 |
| 4 | OWASP LLM Top 10 "Excessive Agency" | Agent 跳过必需步骤的攻击面 |
| 5 | Martin Kleppmann《DDIA》第11章 | Event Sourcing + 状态重建 |
| 6 | Layer 3 Event Sourcing 文档 | Agent 中的 append-only log |

---

### 十三、三句话总结

1. **Agent 不能自己写审计日志——LLM 会记录"推断的执行"而非"实际执行"，必须用基础设施层 Gate 在执行前写 Receipt，独立于模型，HMAC 签名不可篡改**
2. **Deterministic Replay 需要结构化 append-only 追踪——记录 LLM 调用、工具调用、决策、模型参数、工具版本、时间戳——replay 时用记录值替换所有非确定性来源**
3. **一个 Receipt Chain 同时满足 ISO 42001 / EU AI Act / NIST 三大合规框架——执行前记录 + Nonce 防重放 + 密码学完整性 + 序列封印 + Fail-closed = 生产级审计**
