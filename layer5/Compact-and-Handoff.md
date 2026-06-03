# Compact / Handoff：长任务存续

### 一、为什么 Agent 必须理解 Compact / Handoff？

长任务的 Agent 迟早会遇到 context window 不够的问题——**不是"会不会"，是"什么时候"**：

```
Agent 执行长任务的 Context 生命周期：

Turn 1-10：   context 健康，一切正常
Turn 11-30：  context 开始膨胀，工具输出积累
Turn 31-50：  context 接近上限，性能下降
Turn 51+：    context 溢出 → 崩溃，或者被压缩 → 信息丢失

65% 的企业 Agent 失败不是 token 耗尽，
而是 context 退化导致的多步推理失败（Zylos Research 2026）
```

**Compact（压缩）和 Handoff（交接）是两个不同的概念**：

```
Compact：在同一会话内压缩 context
  → 保留头（system prompt）+ 摘要中间 + 保留尾（最近几轮）
  → Agent 继续在同一个 context 中工作

Handoff：把任务交接给一个新的 context
  → 写"交接摘要" → 新 Agent 接手
  → 旧 context 完全释放
  → 类似换班——下班前写交接文档，接班的人从头开始
```

---

### 二、Compact 的三段式模型

#### 2.1 通用模式

```
所有生产级 Agent 的 Compact 都遵循同一个模式：

压缩前的 Context：
  [System Prompt] [Turn 1] [Turn 2] ... [Turn 40] [Turn 41] [Turn 42]

压缩后的 Context：
  [System Prompt] [摘要：Turn 1-40 的关键信息] [Turn 41] [Turn 42]
   ↑ 头（保护）    ↑ 中间（摘要）                ↑ 尾（原文保留）

三段：
  1. Head（头）：System Prompt + 最初几轮 → 始终保留原文
  2. Middle（中间）：历史对话 → 摘要压缩
  3. Tail（尾）：最近几轮 → 始终保留原文
```

#### 2.2 三个关键决策

| 决策 | 含义 | 影响 |
|---|---|---|
| **何时触发？** | context 占用达到多少时压缩？ | 太早 → 频繁压缩丢信息；太晚 → 可能溢出 |
| **保留多少原文？** | Tail 保留最近 N 轮还是 M tokens？ | 太少 → 丢正在工作的上下文；太多 → 压缩效果差 |
| **摘要还是丢弃？** | 中间部分是摘要还是直接丢弃？ | 丢弃 → 丢所有历史；摘要 → 保留关键线索但有损 |

---

### 三、两种生产实现对比

#### 3.1 Hermes Agent：四阶段压缩

```
Hermes 的两层压缩：

1. Agent Compressor（50% 触发）
   → 在 Agent 循环内运行
   → 有精确的 token 计数
   → 四阶段算法

2. Gateway Safety Net（85% 触发）
   → 在消息处理前运行
   → 用粗略的字符估算
   → 只防止极端溢出

为什么偏移？
  → 两个都设 50% → 每轮都过早压缩
  → Gateway 设 85% → 不干扰 Agent Compressor
```

**四阶段算法**：

```
Phase 1: 修剪旧工具输出
  → 超过 200 字符的旧工具输出替换为占位符
  → 不需要 LLM 调用，纯字符串操作
  → 省大量 tokens

Phase 2: 确定边界
  → 保护前 3 条消息（protect_first_n）
  → 从尾部倒推，直到 tail token 预算用完
  → 保证 tool_call / tool_result 对不被拆开

Phase 3: 生成摘要
  → 用 LLM 把中间部分摘要为结构化文本
  → 摘要模板包含：决策列表、文件操作、当前状态
  → 摘要有 token 上限

Phase 4: 重组
  → [Head] + [摘要] + [Tail] = 新的 context
```

#### 3.2 Claude Code：服务端 Compaction

```
Claude Code 的 Compaction API：

触发条件：
  → context 使用超过 95% 时自动触发（auto-compact）
  → 或用户手动 /compact 触发

实现：
  → 服务端处理——一个参数 compact-2026-01-12
  → 不可配置触发阈值
  → 不可配置保留轮数
  → 简单但不灵活

特点：
  → 换简洁性牺牲可配置性
  → 不需要客户端实现压缩逻辑
  → 但也无法针对特定场景调优
```

#### 3.3 对比

| 维度 | Hermes | Claude Code |
|---|---|---|
| 触发阈值 | 50%（可配置） | 95%（不可配置） |
| 压缩位置 | 客户端 | 服务端 |
| 可配置性 | 高（阈值、保留数、摘要模型） | 低（一个 header） |
| 工具输出处理 | Phase 1 主动修剪 | 服务端黑盒 |
| 摘要模型 | 可指定不同模型 | 使用主模型 |
| 安全网 | 85% Gateway 兜底 | 无 |
| 摘要模板 | 结构化 handoff prompt | 服务端控制 |

---

### 四、Summary Contract（摘要合约）

#### 4.1 什么是 Summary Contract？

```
摘要不是"随便写写"——它是一份合约
新 Agent（或压缩后的 Agent）必须能仅凭摘要继续工作

Summary Contract 的必须包含：
  1. 用户目标：用户到底要做什么
  2. 已完成步骤：已经做了什么
  3. 当前状态：现在处于什么阶段
  4. 待办事项：还需要做什么
  5. 关键约束：用户明确说的限制
  6. 文件操作：创建了/修改了哪些文件
  7. 依赖关系：步骤之间的先后依赖
  8. 错误记录：遇到了什么问题、怎么解决的
```

#### 4.2 Hermes 的 Handoff Prompt

```python
# Hermes 的摘要 prompt（简化版）
HANDOFF_PROMPT = """
You are performing a CONTEXT CHECKPOINT COMPACTION.
Create a handoff summary for the AI assistant that will resume this conversation.

The summary MUST include:

1. USER_GOAL: What the user wants to accomplish (preserve exact wording if possible)
2. COMPLETED_STEPS: What has been done so far (with file paths and results)
3. CURRENT_STATE: Where we are in the process right now
4. REMAINING_WORK: What still needs to be done
5. KEY_CONSTRAINTS: Any hard constraints the user specified (exact values, forbidden actions)
6. FILES_MODIFIED: List of all files created or modified (with paths)
7. DECISIONS_MADE: Important decisions and their rationale
8. ERRORS_ENCOUNTERED: Problems hit and how they were resolved

CRITICAL: Preserve exact values (numbers, paths, names) verbatim.
Do not summarize or paraphrase exact values — they are not recoverable once lost.
"""
```

#### 4.3 Rust 实现

```rust
/// 摘要合约——压缩或交接时必须满足的信息保证
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct SummaryContract {
    /// 用户目标（保留原始措辞）
    pub user_goal: String,
    /// 已完成步骤
    pub completed_steps: Vec<StepSummary>,
    /// 当前状态
    pub current_state: AgentState,
    /// 待办事项
    pub remaining_work: Vec<String>,
    /// 关键约束（精确值）
    pub key_constraints: Vec<ExactConstraint>,
    /// 修改的文件
    pub files_modified: Vec<FileOperation>,
    /// 做出的决策
    pub decisions_made: Vec<Decision>,
    /// 遇到的错误
    pub errors_encountered: Vec<ErrorRecord>,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct StepSummary {
    pub step: String,
    pub result: String,
    pub artifacts: Vec<String>,
}

/// 精确约束——不允许模糊化
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct ExactConstraint {
    /// 约束的原始措辞（不摘要、不改写）
    pub original_wording: String,
    /// 约束来源（哪一轮说的）
    pub source_turn: u32,
    /// 约束类型
    pub kind: ConstraintKind,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub enum ConstraintKind {
    Forbidden,   // "不要修改 B 文件"
    Required,    // "必须用 TypeScript"
    ExactValue,  // "超时设为 30 秒"
    Preference,  // "尽量简洁"
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct FileOperation {
    pub path: String,
    pub operation: String,  // created / modified / deleted
    pub summary: String,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct Decision {
    pub decision: String,
    pub rationale: String,
    pub alternatives: Vec<String>,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct ErrorRecord {
    pub error: String,
    pub resolution: String,
    pub step: u32,
}
```

---

### 五、Anchor 引用

#### 5.1 什么是 Anchor？

```
Anchor = 压缩后仍可引用原始信息的锚点

问题：压缩后，"Turn 8 说的 '不要修改 config.yaml'" 在摘要中变成了
  "用户说不要修改某个配置文件"——模糊了

Anchor 解决：在摘要中保留指向原始信息的引用
  "用户约束 [anchor:turn-8]: '不要修改 config.yaml'"

需要查看原文 → 从 event trace 中读取 Turn 8 的完整内容
不需要查看原文 → 摘要中的 anchor 标记足够理解
```

#### 5.2 Anchor 的实现

```rust
/// Anchor——压缩后仍可追溯原始信息
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct Anchor {
    /// Anchor ID
    pub id: String,
    /// 指向的事件追踪位置
    pub trace_ref: TraceReference,
    /// Anchor 的摘要（一句话）
    pub summary: String,
    /// 精确值（如果有的话）
    pub exact_value: Option<String>,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct TraceReference {
    pub run_id: String,
    pub step_id: u64,
    pub kind: EventKind,
}

/// 带锚点的摘要合约
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct AnchoredSummaryContract {
    pub contract: SummaryContract,
    /// 关键信息的锚点
    pub anchors: Vec<Anchor>,
}

impl AnchoredSummaryContract {
    /// 从事件追踪中恢复原始信息
    pub async fn resolve_anchor(
        &self,
        anchor_id: &str,
        trace_store: &dyn TraceStore,
    ) -> Result<TraceEvent> {
        let anchor = self.anchors.iter()
            .find(|a| a.id == anchor_id)
            .ok_or(anyhow!("Anchor not found: {}", anchor_id))?;

        trace_store.get_event(
            &anchor.trace_ref.run_id,
            anchor.trace_ref.step_id,
        ).await
    }
}
```

---

### 六、Handoff 流程

```
Handoff 是 Compact 的升级版——不是压缩 context，而是交接给新 Agent

触发条件：
  → Compact 后仍不够用
  → 任务切换到完全不同的领域
  → Context 已经"腐烂"（大量过时信息）

Handoff 流程：
  1. 当前 Agent 写 Summary Contract
  2. 创建 Anchors 指向关键原始信息
  3. 新 Agent 启动，接收 Summary Contract + Anchors
  4. 新 Agent 从 Summary Contract 重建工作上下文
  5. 旧 Agent 的 context 完全释放

vs Compact：
  → Compact：同一个 context，压缩后继续
  → Handoff：新 context，从头开始但带交接信息
  → Compact 丢失信息较少，但不能"重启"
  → Handoff 是彻底的重启，但 Summary Contract 保证连续性
```

```rust
/// Handoff 执行器
pub struct HandoffExecutor;

impl HandoffExecutor {
    /// 执行 Handoff——当前 Agent 交接给新 Agent
    pub async fn execute_handoff(
        current_run: &AgentRun,
        trace_writer: &mut TraceWriter,
    ) -> Result<AgentRun> {
        // 1. 生成 Summary Contract
        let contract = Self::generate_contract(current_run).await?;

        // 2. 创建 Anchors
        let anchors = Self::create_anchors(current_run);

        // 3. 记录 handoff 事件
        trace_writer.record(
            EventKind::Decision,
            serde_json::to_value(&contract)?,
            serde_json::json!({"action": "handoff"}),
            serde_json::json!({"anchors": anchors.len()}),
        )?;

        // 4. 创建新 Agent Run
        let new_run = AgentRun::new_from_handoff(
            &current_run.run_id,
            AnchoredSummaryContract { contract, anchors },
            current_run.capability_manager.clone(),
        );

        // 5. 旧 Run 标记为 handed_off
        // 新 Run 从 Summary Contract 重建 context

        Ok(new_run)
    }

    async fn generate_contract(run: &AgentRun) -> Result<SummaryContract> {
        // 用 LLM 生成结构化摘要
        // 遵循 Summary Contract 的所有必须字段
        // 保留精确值，不模糊化
        todo!()
    }

    fn create_anchors(run: &AgentRun) -> Vec<Anchor> {
        // 从 trace 中为关键信息创建锚点
        // 每个关键决策、精确值、用户约束都创建一个 Anchor
        todo!()
    }
}
```

---

### 七、常见陷阱

#### 陷阱 1：摘要模糊化精确值

```
错误：摘要把 "timeout 设为 30 秒" 改成 "设了超时"
  → 新 Agent 不知道精确值 → 用默认值或猜

正确：Summary Contract 保留精确值
  → ExactConstraint { original_wording: "timeout 设为 30 秒", kind: ExactValue }
  → Anchor 指向原文 → 可追溯
```

#### 陷阱 2：Compact 触发太晚

```
错误：等到 95% 才压缩
  → 已经有很多信息需要摘要 → 摘要质量下降
  → 可能来不及就溢出了

正确：Hermes 的做法——50% 触发
  → 还有足够空间做高质量摘要
  → 85% 还有安全网
```

#### 陷阱 3：工具输出不修剪

```
错误：压缩时把工具输出和对话一起摘要
  → bash 输出 5000 行 → 摘要消耗大量 token
  → 大部分工具输出已经没用了

正确：Phase 1 先修剪旧工具输出
  → 超过 200 字符的旧输出 → 替换为占位符
  → 最近的工具输出 → 保留原文
```

#### 陷阱 4：拆开 tool_call / tool_result 对

```
错误：Tail 边界正好切在 tool_call 和 tool_result 之间
  → Agent 看到 tool_call 但没有结果 → 困惑

正确：边界对齐——保证 tool_call 和对应的 tool_result 在同一边
  → _align_boundary_backward() 回退到完整的对
```

---

### 八、自测题

1. **Compact 和 Handoff 的区别？**
   - → Compact：同一 context 内压缩，保留头+摘要中间+保留尾；Handoff：交接给新 context，写 Summary Contract 后完全释放旧 context

2. **Hermes 的四阶段压缩算法？**
   - → Phase 1 修剪旧工具输出、Phase 2 确定边界（保护 tool_call/result 对）、Phase 3 生成摘要、Phase 4 重组

3. **Summary Contract 的 8 个必须字段？**
   - → 用户目标、已完成步骤、当前状态、待办事项、关键约束、文件操作、决策记录、错误记录

4. **为什么精确值不能模糊化？**
   - → 模糊化后无法恢复——"30 秒"变成"设了超时"→新 Agent 用默认值→行为偏差

5. **Anchor 引用的作用？**
   - → 压缩后在摘要中保留指向原始信息的锚点，需要时从 event trace 恢复原文

---

### 九、推荐阅读与资源

| 顺序 | 资源 | 重点 |
|---|---|---|
| 1 | Mem0 "Hermes vs Claude Code Context Compression" | 两种生产实现的深度对比 |
| 2 | Hermes Agent context_compressor.py | 四阶段压缩的源码 |
| 3 | Claude Code Compaction API 文档 | 服务端压缩的实现 |
| 4 | Factory AI "Evaluating Context Compression" | 压缩策略的评估框架 |
| 5 | Zylos Research 2026 Survey | 65% 失败来自 context 退化 |
| 6 | Layer 4 Context Engineering 文档 | Write/Select/Compress/Isolate |
| 7 | 源码实现对照文档 | Codex 三种压缩实现 + Claude Code API 侧压缩 |

---

### 十、生产级实现参考

| Agent | 压缩实现 | 关键文件 |
|---|---|---|
| **Codex** (Rust) | 客户端 3 种实现 | `core/src/compact.rs` (20.8KB) + `compact_remote.rs` (15.1KB) + `compact_remote_v2.rs` (25.0KB) |
| **Claude Code** (TS) | API 服务端 | `QueryEngine.ts` 引用 compact 边界 |

**Codex 的压缩流程**：
```rust
// compact.rs 核心逻辑
run_pre_compact_hooks()          // Hook 可阻止压缩
    → Continue / Stopped
clone_history()                  // 复制对话历史
LLM 生成摘要（Prompt + history）
ContextWindowExceeded?
    → remove_first_item()       // 从头部删除最旧消息
    → 重试
run_post_compact_hooks()         // Hook 可注入上下文

CompactionTrigger: Auto | Manual
CompactionReason: UserRequested | ContextWindowApproaching | MidTurn
CompactionPhase: StandaloneTurn | MidTurn
compact_user_message_max_tokens = 20,000
```

**Claude Code 的压缩方式**：
```
使用 Anthropic API 的 Compaction 功能：
  → compact-2026-01-12 beta header
  → 服务端处理，客户端不实现压缩逻辑
  → SDKCompactBoundaryMessage 感知压缩边界
  → 更简单但不可控
```

> 完整对照见 [源码实现对照文档](../reference/源码实现对照-Claude-Code-vs-Codex.md)

---

### 十一、三句话总结

1. **Compact = 同 context 内压缩（保留头+摘要中间+保留尾），Handoff = 交接给新 context（写 Summary Contract 后完全释放旧 context）——前者轻量但有损，后者彻底但需精心设计交接**
2. **Summary Contract 是交接的核心——用户目标、已完成步骤、当前状态、关键约束、精确值必须原样保留——模糊化的精确值永远无法恢复**
3. **Anchor 引用让压缩后的摘要仍可追溯原始信息——摘要中保留锚点指向 event trace → 需要时恢复原文，不需要时摘要足够理解**
