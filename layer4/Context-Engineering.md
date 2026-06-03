# Context Engineering：压缩、淘汰、检索时机

### 一、为什么 Agent 必须理解 Context Engineering？

Karpathy 的比喻：**LLM 是 CPU，Context Window 是 RAM**。Context Engineering 就是"操作系统管理内存"——把正确的信息在正确的时刻放进 context window。

```
Agent 的 Context 灾难：

Turn 1:  3K tokens   ← 还好
Turn 5:  15K tokens  ← 还行
Turn 10: 40K tokens  ← 开始慢了
Turn 20: 100K tokens ← 接近溢出，LLM 注意力也稀释了
Turn 25: 128K tokens ← 溢出！或者成本/延迟翻倍

更糟糕的是——context 越长，LLM 表现越差：
  Context Poisoning：一个幻觉进入了 context → 后续输出都受影响
  Context Distraction：太多信息 → LLM 被无关内容干扰
  Context Confusion：冗余信息影响判断
  Context Clash：context 中互相矛盾的信息
```

**Cognition（Devin 团队）说的**：*"Context engineering is effectively the #1 job of engineers building AI agents."*

---

### 二、Context Engineering 的四大策略

LangChain 的分类框架——**Write / Select / Compress / Isolate**：

```
┌─────────────────────────────────────────────────────┐
│  Context Engineering 四大策略                         │
│                                                       │
│  Write：写出去——把信息存到 context window 外          │
│    → Scratchpad、Memory、文件系统                     │
│                                                       │
│  Select：选进来——从外部存储检索相关信息到 context      │
│    → RAG、Memory 检索、工具选择                       │
│                                                       │
│  Compress：压下去——减少 context 中的 token 数         │
│    → 摘要、截断、Sliding Window                       │
│                                                       │
│  Isolate：隔离开——不同类型的信息用不同 context         │
│    → 子 Agent、独立 session                           │
└─────────────────────────────────────────────────────┘
```

---

### 三、Write：写出去

#### 3.1 Scratchpad（草稿本）

```
Agent 在执行任务时做笔记，保存到 context window 外

用途：
  → 计划和步骤（"我接下来要做 X"）
  → 中间结果（"文件 A 有 100 行"）
  → 依赖关系（"需要先安装 X 再执行 Y"）

实现：
  → 工具调用写文件
  → Runtime state 字段
  → 数据库记录
```

```rust
/// Scratchpad 工具——让 Agent 把信息写到 context 外
pub struct ScratchpadTool;

impl Tool for ScratchpadTool {
    fn name(&self) -> &str { "save_note" }
    
    fn description(&self) -> &str {
        "Save important information for later use. Use this when you need to \
         remember something across multiple steps but don't want to keep it \
         in the conversation history."
    }
    
    async fn execute(&self, args: SaveNoteArgs) -> Result<ToolOutput> {
        // 写到文件系统（context window 外）
        let path = format!("/tmp/agent/notes/{}.md", args.key);
        tokio::fs::write(&path, &args.content).await?;
        Ok(ToolOutput::text(format!("Note saved to {}", args.key)))
    }
}
```

#### 3.2 Memory（长期记忆）

```
跨会话的记忆——不像 Scratchpad 只在当前会话

三类记忆：
  1. Episodic（情景记忆）：具体的事件和例子
     → "上次用户喜欢简洁的回答"
  2. Semantic（语义记忆）：事实和知识
     → "项目的数据库用的是 PostgreSQL"
  3. Procedural（程序记忆）：行为规范
     → "修改代码后要跑测试"
```

---

### 四、Select：选进来

#### 4.1 RAG（检索增强生成）

```
RAG 的流程：
  1. 用户提问
  2. 将问题转为向量
  3. 在向量数据库中检索相关文档
  4. 将相关文档注入 context
  5. LLM 基于增强的 context 回答

RAG 的适用场景：
  ✅ 知识库查询（文档、代码库）
  ✅ 大规模文件检索
  ✅ 代码补全（检索相关代码片段）

RAG 的不适用场景：
  ❌ 当前对话上下文（已经在 context 中）
  ❌ 简单的规则和指令（直接写在 system prompt 更可靠）
  ❌ 需要精确匹配的场景（向量检索是近似的）
```

**Windsurf 的经验**：*"Indexing code ≠ context retrieval...embedding search becomes unreliable as the codebase grows...we must rely on a combination of techniques like grep/file search, knowledge graph based retrieval, and a re-ranking step."*

#### 4.2 工具选择

```
问题：给 Agent 100 个工具 → tool description 占 20K tokens
  → LLM 被大量工具描述干扰
  → 选择准确率下降

解决：RAG for Tools
  1. 把工具描述向量化
  2. 根据当前任务检索最相关的 5-10 个工具
  3. 只把相关工具的描述放进 context

效果：工具选择准确率提升 3 倍
```

---

### 五、Compress：压下去

#### 5.1 Sliding Window

```
保留最近 N 轮对话，丢弃更早的

Window = 5 turns：

Turn 6 进入 → 丢弃 Turn 1
Turn 7 进入 → 丢弃 Turn 2
...

优点：简单、token 开销固定
缺点：丢失早期上下文
```

#### 5.2 Summarization（摘要压缩）

```
Claude Code 的 auto-compact：
  当 context 使用超过 95% 时
  → 自动将完整对话历史压缩为摘要
  → 摘要 + 最近几轮 → 新的 context

摘要策略：
  1. 整体摘要：一次摘要整个历史
  2. 递归摘要：分层摘要（每 5 轮一个摘要，摘要再摘要）
  3. 渐进摘要：最早的轮次摘要，最近的保留原文
```

```rust
/// Context 压缩策略
pub enum CompressionStrategy {
    /// Sliding Window：保留最近 N 轮
    SlidingWindow { window_size: usize },
    /// 摘要：压缩旧轮次为摘要
    Summarization { keep_recent: usize },
    /// 渐进摘要：远处摘要、近处原文
    Progressive {
        recent_turns: usize,    // 最近 N 轮保留原文
        summary_turns: usize,   // 更早的 M 轮压缩为摘要
    },
    /// Token Budget：按 token 数裁剪
    TokenBudget { max_tokens: u32 },
}

impl CompressionStrategy {
    pub async fn compress(&self, history: &[Turn], tokenizer: &Tokenizer) -> Vec<Message> {
        match self {
            Self::SlidingWindow { window_size } => {
                history.iter().rev().take(*window_size).rev()
                    .map(|t| t.to_message())
                    .collect()
            }

            Self::Summarization { keep_recent } => {
                let recent: Vec<_> = history.iter().rev().take(*keep_recent).rev().collect();
                let old: Vec<_> = history.iter().take(history.len() - keep_recent).collect();

                // 用 LLM 压缩旧轮次
                let summary = summarize_turns(old).await;

                let mut messages = vec![Message::system(&format!(
                    "Previous conversation summary: {}", summary
                ))];
                messages.extend(recent.iter().map(|t| t.to_message()));
                messages
            }

            Self::Progressive { recent_turns, summary_turns } => {
                let recent: Vec<_> = history.iter().rev().take(*recent_turns).rev().collect();
                let mid: Vec<_> = history.iter()
                    .rev().skip(*recent_turns).take(*summary_turns).rev().collect();
                // mid 轮压缩为摘要
                let mid_summary = summarize_turns(&mid).await;
                // 更早的轮次直接丢弃

                let mut messages = vec![Message::system(&format!(
                    "Earlier conversation summary: {}", mid_summary
                ))];
                messages.extend(recent.iter().map(|t| t.to_message()));
                messages
            }

            Self::TokenBudget { max_tokens } => {
                // 从最新的轮次开始填充，直到达到 token 预算
                let mut messages = Vec::new();
                let mut used = 0u32;
                for turn in history.iter().rev() {
                    let tokens = tokenizer.count(&turn.to_string());
                    if used + tokens > *max_tokens { break; }
                    used += tokens;
                    messages.push(turn.to_message());
                }
                messages.reverse();
                messages
            }
        }
    }
}
```

#### 5.3 各策略对比

| 策略 | 信息保留 | Token 效率 | 实现复杂度 | 适用场景 |
|---|---|---|---|---|
| Sliding Window | 低（丢旧） | 高 | 低 | 短任务 |
| Summarization | 中（摘要可能丢细节） | 中 | 中 | 长对话 |
| Progressive | 高（近处原文+远处摘要） | 中高 | 高 | 生产级 Agent |
| Token Budget | 看情况 | 精确 | 低 | 成本敏感 |

---

### 六、Isolate：隔离开

#### 6.1 子 Agent 隔离

```
主 Agent context 太大 → 把子任务委托给子 Agent

主 Agent（大 context）：
  → 规划任务
  → 分配子任务
  → 汇总结果

子 Agent（小 context）：
  → 执行子任务
  → 返回结果摘要（不是完整输出！）

关键：子 Agent 的 context 不回传给主 Agent
  → 只有结果摘要回传
  → 主 Agent 的 context 不会被子任务撑爆
```

#### 6.2 Context 隔离模式

```
模式 1：子 Agent
  主 Agent → 启动子 Agent → 子 Agent 返回摘要

模式 2：独立 Session
  大任务拆成多个独立 session
  每个 session 有自己的 context window

模式 3：分层 Context
  System Prompt（全局）
  → Session Context（会话级）
  → Turn Context（当前轮次级）
  不同层级的信息不互相污染
```

---

### 七、Agent 的 Context 管理实现

```rust
/// Agent 的 Context Manager
pub struct ContextManager {
    /// Token 预算
    budget: TokenBudget,
    /// 压缩策略
    strategy: CompressionStrategy,
    /// Token 计数器
    tokenizer: Tokenizer,
}

impl ContextManager {
    /// 构建下一个 turn 的 messages
    pub async fn build_context(
        &self,
        system: &str,
        history: &[Turn],
        new_message: &str,
        tools: &[ToolDefinition],
    ) -> ContextResult {
        let system_tokens = self.tokenizer.count(system);
        let tools_tokens = tools.iter().map(|t| self.tokenizer.count(&t.description)).sum::<u32>();
        let new_tokens = self.tokenizer.count(new_message);

        let fixed_cost = system_tokens + tools_tokens + new_tokens + self.budget.max_output;
        let remaining = self.budget.context_window.saturating_sub(fixed_cost);

        // 检查是否需要压缩
        let history_tokens: u32 = history.iter()
            .map(|t| self.tokenizer.count(&t.to_string())).sum();

        let messages = if history_tokens > remaining {
            // 需要压缩
            tracing::warn!(
                "History {} tokens exceeds budget {}. Compressing...",
                history_tokens, remaining
            );
            self.strategy.compress(history, &self.tokenizer).await
        } else {
            history.iter().map(|t| t.to_message()).collect()
        };

        // 组装最终 context
        let mut all_messages = vec![Message::system(system)];
        all_messages.extend(messages);
        all_messages.push(Message::user(new_message));

        // 验证 token 数
        let total: u32 = all_messages.iter()
            .map(|m| self.tokenizer.count(&m.to_string())).sum();

        ContextResult {
            messages: all_messages,
            total_tokens: total,
            was_compressed: history_tokens > remaining,
            budget_remaining: self.budget.context_window.saturating_sub(total),
        }
    }
}
```

---

### 八、常见陷阱

#### 陷阱 1：RAG 万能论

```
错误：所有上下文问题都用 RAG 解决
  → 简单指令也走向量检索 → 检索不准 → 回答错误
  → 当前对话信息也走 RAG → 不如直接在 context 中

正确：RAG 用于大规模知识检索，简单指令直接写 system prompt
```

#### 陷阱 2：摘要丢失关键信息

```
问题：摘要压缩后，LLM 忘记了之前的决策依据
  → 摘要说"用户要求修改 A 文件"
  → 但丢了"用户说不要修改 B 文件"
  → LLM 修改了 B 文件 → bug

解决：渐进摘要——最近几轮保留原文，只摘要很早的轮次
```

#### 陷阱 3：工具描述占太多 context

```
50 个工具 × 平均 200 tokens = 10,000 tokens
→ 占了 128K context 的 8%
→ 而且干扰 LLM 选择

解决：RAG for Tools——根据任务只注入 5-10 个相关工具
```

#### 陷阱 4：不监控 context 使用率

```
错误：不跟踪 token 使用 → 突然溢出 → API 报错

正确：每个 turn 后计算 token 数
  → 接近 80% → 触发压缩
  → 接近 95% → 强制压缩
```

---

### 九、生产级实现参考

以下内容来自 Claude Code (TypeScript) 和 Codex CLI (Rust) 的真实源码，展示生产级 Agent 如何实现上下文管理与压缩。

#### 9.1 Codex CLI：客户端三种压缩 + Hook 集成

**关键文件**：`core/src/compact.rs` (20.8KB)、`core/src/compact_remote.rs` (15.1KB)、`core/src/compact_remote_v2.rs` (25.0KB)

Codex 在客户端实现了本文档描述的 Compress 策略：

```
三种压缩实现：
  1. compact.rs — 内联压缩（用 LLM 生成摘要）
  2. compact_remote.rs — 远程压缩任务
  3. compact_remote_v2.rs — 远程压缩 V2

CompactionTrigger:
  Auto | Manual

CompactionReason:
  UserRequested           → 用户主动触发
  ContextWindowApproaching → 接近上下文窗口限制
  MidTurn                 → Turn 中途压缩

压缩流程：
  1. run_pre_compact_hooks() → PreCompactHookOutcome::Continue/Stopped
     → Hook 可以阻止压缩
  2. clone_history() → 复制对话历史
  3. 用 LLM 生成摘要（Prompt + history → summary）
     → SUMMARIZATION_PROMPT / SUMMARY_PREFIX 来自 codex-prompts crate
  4. ContextWindowExceeded → remove_first_item() 从头删除
  5. run_post_compact_hooks() → PostCompactHookOutcome
     → Hook 可以注入额外上下文

关键参数：
  compact_user_message_max_tokens = 20,000
```

**与本文档四大策略的对应**：

| 策略 | Codex 实现 |
|---|---|
| Write | rollout JSONL 记录 + 记忆管道 |
| Select | 记忆 usage_count 选择 + context 注入 |
| Compress | **三种压缩实现** + Auto/Manual 触发 |
| Isolate | 子 Agent 独立 context + bounded channel |

#### 9.2 Claude Code：API 侧压缩 + Context 注入

**关键文件**：`src/QueryEngine.ts` (45.5KB)、`src/context/` (32 文件)

```
Claude Code 使用 API 侧的 Compaction：
  → compact-2026-01-12 beta header
  → 服务端处理压缩
  → 客户端只需接收 compacted messages

SDKCompactBoundaryMessage / SDKMessage 类型：
  → 客户端感知压缩边界
  → 但不实现压缩逻辑本身

Context 注入（src/context/ 32 文件）：
  → environment_context.rs → OS/Shell/项目信息
  → permissions_instructions.rs → 权限规则注入
  → collaboration_mode_instructions.rs → 协作模式
  → skill_instructions.rs → 技能描述
  → subagent_notification.rs → 子 Agent 通知
```

**Claude Code 的 Write 策略**：
```
loadMemoryPrompt()：
  → 从 memdir 加载记忆
  → CLAUDE.md 自动加载
  → 等价于动态 system prompt

Transcript 记录：
  → recordTranscript() 记录对话
  → 不像 Codex 的 rollout 那样支持重建
```

#### 9.3 对照与启示

| 维度 | Codex | Claude Code |
|---|---|---|
| 压缩位置 | **客户端**（三种实现） | API 服务端 |
| 触发方式 | Auto + Manual + MidTurn | API 侧自动 |
| Hook 集成 | **PreCompact + PostCompact** | 无 |
| 摘要模型 | 可配置（auxiliary model） | 使用主模型 |
| Context 注入 | InitialContextInjection 枚举 | API 侧处理 |
| 可重建性 | rollout 保留完整历史 | 依赖 API |

**关键启示**：
1. **客户端压缩 vs 服务端压缩是核心架构选择**——Codex 在客户端做压缩，可控性更强（Hook、多种策略、MidTurn）；Claude Code 依赖 API 侧压缩，简单但不够灵活
2. **PreCompact/PostCompact Hook 是压缩的安全网**——压缩是不可逆操作，Hook 允许外部系统阻止压缩或注入额外上下文
3. **Context 注入是 Write 策略的具体实现**——Codex 用 32 个 context 模块，Claude Code 用 CLAUDE.md + 工具描述；两者都是在 LLM 调用前把必要信息写入 context
4. **MidTurn 压缩是生产级 Agent 的必要功能**——单个 Turn 可能包含大量工具输出，中途压缩防止 context 溢出

> 完整对照见 [源码实现对照文档](../源码实现对照-Claude-Code-vs-Codex.md)

---

### 十、自测题

1. **Context Engineering 的四大策略是什么？**
   - → Write（写出去）、Select（选进来）、Compress（压下去）、Isolate（隔离开）

2. **RAG 什么时候不该用？**
   - → 简单指令直接写 system prompt、当前对话上下文已在 context 中、需要精确匹配的场景

3. **Sliding Window 和 Summarization 的优缺点？**
   - → Sliding Window 简单但丢旧信息；Summarization 保留语义但摘要可能丢细节

4. **Claude Code 的 auto-compact 是什么策略？**
   - → Summarization——context 超过 95% 时，将完整对话历史压缩为摘要

5. **子 Agent 如何隔离 context？**
   - → 子 Agent 有独立的 context window，只返回结果摘要给主 Agent，不让子任务的 context 污染主 Agent

---

### 十一、推荐阅读与资源

| 顺序 | 资源 | 重点 |
|---|---|---|
| 1 | LangChain "Context Engineering for Agents" | Write/Select/Compress/Isolate 框架 |
| 2 | Karpathy "Context Engineering" 推文 | LLM = CPU, Context = RAM 的比喻 |
| 3 | Anthropic "Building Effective Agents" | Claude Code 的 auto-compact |
| 4 | Cognition "Context Engineering" | Devin 团队的观点 |
| 5 | Drew Breunig "Context Poisoning" 系列 | Context 越长表现越差的原因 |
| 6 | Windsurf 代码检索实践 | RAG 在代码 Agent 中的挑战 |

---

### 十二、三句话总结

1. **Context Engineering = 在正确的时刻把正确的信息放进 context window——LLM 是 CPU，Context 是 RAM，你是操作系统**
2. **四大策略：Write（写出去存外部）、Select（RAG/检索选进来）、Compress（摘要/截断压下去）、Isolate（子 Agent 隔离开）——组合使用而非单选**
3. **Context 越长表现越差（Poisoning/Distraction/Confusion/Clash）——监控使用率、80% 触发压缩、95% 强制压缩，而不是等到溢出**
