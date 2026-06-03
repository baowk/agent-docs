# Token 经济学：上下文管理的基础

### 一、为什么 Agent 必须理解 Token 经济学？

Agent 的每次 LLM 调用都在消耗 token——而 token = 钱 + 延迟 + 容量：

```
一次 Agent Turn 的 token 消耗：

System Prompt          ~500 tokens    ← 固定成本
Context (会话历史)       ~2000-100000  ← 可变成本，最大头
User Message           ~100 tokens
Tool Definitions       ~300-2000      ← 每个工具的定义
Tool Results           ~500-50000     ← 工具输出可能很大
LLM Response           ~200-2000     ← 包含推理 + 工具调用

总计：3,600 - 155,000 tokens / turn

一个 Run 可能 5-50 个 turn → 18,000 - 7,750,000 tokens

GPT-4o 价格：$2.5/1M input, $10/1M output
→ 一个 50-turn Run 可能花费 $0.05 - $50
→ 成本差异 1000 倍！
```

**不理解 token 经济学的后果**：

```
1. 上下文溢出 → API 报错 → Run 失败
2. 成本爆炸 → 一个 Run 花了 $50
3. 延迟飙升 → 100K token 的请求需要 10+ 秒
4. 工具输出太大 → 一个 find / 的结果占了 50K token
5. 多轮对话累积 → 会话历史越来越长 → 线性增长 → 最终溢出
```

---

### 二、Token 基础

#### 2.1 什么是 Token？

Token 是 LLM 处理文本的最小单位。**不是字符，不是单词**——是子词（subword）。

```
英文："Hello world" → ["Hello", " world"] = 2 tokens
中文："你好世界" → ["你好", "世界"] = 2 tokens（取决于 tokenizer）
混合："Hello世界" → ["Hello", "世界"] = 2-3 tokens
代码：fn main() → ["fn", " main", "("] ≈ 3 tokens
Emoji："🚀" → 2-4 tokens（取决于编码）
```

**经验法则**（仅用于粗略估算）：

| 语言 | 1 token ≈ |
|---|---|
| 英文 | 4 个字符 / 0.75 个单词 |
| 中文 | 1-2 个汉字 |
| 代码 | 2-3 个字符 |
| Emoji | 1 个 Emoji = 2-4 tokens |

**⚠️ 经验法则误差可达 37%——生产环境必须用 tokenizer 精确计数。**

#### 2.2 BPE（Byte Pair Encoding）

BPE 是 OpenAI/GPT 系列使用的分词算法：

```
BPE 的核心思想：
  1. 从字符级开始：h, e, l, l, o
  2. 找到最频繁的字符对：l + l → ll
  3. 合并：he, ll, o
  4. 重复：he + ll → hell
  5. 最终：hell, o

为什么 "tokenizing" 是 3 个 token？
  → ["token", "iz", "ing"]
  → "token" 是常见词，整体一个 token
  → "izing" 不在词表中，拆成 "iz" + "ing"
```

**BPE 的关键性质**：
- **可逆**：encode → decode 一定恢复原文
- **确定性**：同样的文本 → 同样的 token 序列（同版本 tokenizer）
- **版本相关**：不同版本的 tokenizer 对同一文本可能产生不同 token 数

#### 2.3 各家的 Tokenizer

| Provider | Tokenizer | 词表大小 | 特点 |
|---|---|---|---|
| OpenAI GPT-4/4o | cl100k_base / o200k_base | 100K/200K | tiktoken 库 |
| Anthropic Claude | 自定义 BPE | ~未知 | 无公开 tokenizer |
| Google Gemini | SentencePiece | ~256K | 多语言优化 |
| Meta Llama | SentencePiece | 32K | 开源 |
| Mistral | SentencePiece | 32K | 开源 |

**跨模型 token 数不同**：

```
同一段文本：
  OpenAI: 1000 tokens
  Claude: ~1100 tokens（估计）
  Gemini: ~950 tokens
  Llama: ~1200 tokens
```

---

### 三、Context Window 管理

#### 3.1 各模型的 Context Window

| 模型 | Context Window | 最大输出 |
|---|---|---|
| GPT-4o | 128K | 16K |
| GPT-4 Turbo | 128K | 4K |
| GPT-3.5 Turbo | 16K | 4K |
| Claude 3.5 Sonnet | 200K | 8K |
| Gemini 1.5 Pro | 1M-2M | 8K |
| Llama 3.1 405B | 128K | 4K |

**Agent 的现实**：即使有 128K context，Agent 的多轮对话很容易溢出。

```
5 轮对话的 token 增长：

Turn 1: 3K tokens (system + user + response)
Turn 2: 6K tokens (system + 2轮历史 + user + response)
Turn 3: 12K tokens
Turn 4: 24K tokens
Turn 5: 48K tokens
...

→ 线性增长？不——如果工具输出大，可能是指数增长
→ 10 轮后可能就超过 128K
```

#### 3.2 Context Window 的三段式

```
┌────────────────────────────────────────────────────┐
│  Context Window (128K)                              │
│  ┌──────────┐  ┌─────────────────┐  ┌───────────┐ │
│  │ System   │  │ Conversation    │  │ New Turn  │ │
│  │ Prompt   │  │ History         │  │ Input     │ │
│  │ ~500     │  │ 可变，需要管理   │  │ ~100-2K  │ │
│  └──────────┘  └─────────────────┘  └───────────┘ │
│                                                      │
│  固定成本          最大变量            固定成本       │
└────────────────────────────────────────────────────┘

管理策略：
1. System Prompt：尽量精简，≤ 500 tokens
2. Conversation History：裁剪/压缩/摘要
3. New Turn Input：工具输出截断
```

#### 3.3 Agent 的 Token 预算分配

```rust
/// Agent 的 Token 预算
pub struct TokenBudget {
    /// 模型的 context window
    pub context_window: u32,
    /// 最大输出 token
    pub max_output: u32,
    /// System prompt 预算
    pub system_prompt_budget: u32,
    /// 工具定义预算
    pub tool_definitions_budget: u32,
    /// 会话历史预算（可变部分）
    pub conversation_budget: u32,
    /// 当前 turn 输入预算
    pub turn_input_budget: u32,
}

impl TokenBudget {
    pub fn for_gpt4o() -> Self {
        Self {
            context_window: 128_000,
            max_output: 16_000,
            system_prompt_budget: 500,
            tool_definitions_budget: 2_000,
            conversation_budget: 100_000,  // 可变部分
            turn_input_budget: 9_500,       // 剩余空间
        }
    }

    /// 检查是否还有空间
    pub fn has_room(&self, used: u32, new_tokens: u32) -> bool {
        used + new_tokens + self.max_output <= self.context_window
    }
}
```

---

### 四、工具输出的 Token 管理

#### 4.1 问题：工具输出可能无限大

```
工具输出的 token 消耗：

bash "ls -la"         → ~200 tokens
bash "cat README.md"  → ~500 tokens
bash "find /"          → ~500,000 tokens ← 灾难！
bash "npm test" (大量输出) → ~10,000 tokens
web search result      → ~2,000 tokens
file read (源代码)     → ~1,000-50,000 tokens
```

#### 4.2 解决：截断 + 摘要 + 分页

```rust
/// 工具输出的 Token 管理
pub struct ToolOutputManager {
    max_output_tokens: u32,
    tokenizer: Tokenizer,
}

impl ToolOutputManager {
    /// 处理工具输出：截断到预算内
    pub fn process_output(&self, raw: &str) -> ProcessedOutput {
        let tokens = self.tokenizer.count(raw);

        if tokens <= self.max_output_tokens {
            return ProcessedOutput::Full { content: raw.to_string(), tokens };
        }

        // 截断策略
        let truncated = self.truncate_to_token_limit(raw, self.max_output_tokens);
        ProcessedOutput::Truncated {
            content: truncated,
            original_tokens: tokens,
            truncated_tokens: self.max_output_tokens,
            truncation_notice: format!(
                "Output truncated: {} → {} tokens",
                tokens, self.max_output_tokens
            ),
        }
    }

    /// 智能截断：保留头部和尾部
    fn truncate_to_token_limit(&self, text: &str, limit: u32) -> String {
        let head_budget = limit * 80 / 100;  // 80% 给头部
        let tail_budget = limit * 20 / 100;  // 20% 给尾部

        let lines: Vec<&str> = text.lines().collect();
        let mut result = String::new();
        let mut token_count = 0u32;

        // 头部
        for line in &lines {
            let line_tokens = self.tokenizer.count(line);
            if token_count + line_tokens > head_budget { break; }
            result.push_str(line);
            result.push('\n');
            token_count += line_tokens;
        }

        // 省略标记
        result.push_str("\n... [truncated] ...\n\n");

        // 尾部
        let mut tail_lines = Vec::new();
        let mut tail_tokens = 0u32;
        for line in lines.iter().rev() {
            let line_tokens = self.tokenizer.count(line);
            if tail_tokens + line_tokens > tail_budget { break; }
            tail_lines.push(*line);
            tail_tokens += line_tokens;
        }
        tail_lines.reverse();
        for line in tail_lines {
            result.push_str(line);
            result.push('\n');
        }

        result
    }
}
```

---

### 五、会话历史的 Token 管理

#### 5.1 问题：会话历史线性增长

```
Turn 1: [System] [User1] [Response1]                           = 3K
Turn 2: [System] [User1] [Response1] [User2] [Response2]       = 6K
Turn 3: [System] [User1] [Response1] [User2] [Response2] ...   = 12K
...
Turn N: ≈ 3K × N

→ 必须裁剪历史，否则终将溢出
```

#### 5.2 裁剪策略

| 策略 | 做法 | 优缺点 |
|---|---|---|
| **Sliding Window** | 只保留最近 N 轮 | 简单，但丢失早期上下文 |
| **Token Budget** | 按 token 数裁剪 | 精确，但可能截断在中间 |
| **Summarization** | 早期对话压缩为摘要 | 保留语义，但摘要可能丢失细节 |
| **Priority Queue** | 按重要性保留 | 最优，但需要重要性评估 |

```rust
/// 会话历史的 Token 管理
pub struct ConversationManager {
    budget: TokenBudget,
    tokenizer: Tokenizer,
}

impl ConversationManager {
    /// 构建 API 请求的 messages——确保不超预算
    pub fn build_messages(
        &self,
        system: &str,
        history: &[Turn],
        new_message: &str,
    ) -> Vec<Message> {
        let system_tokens = self.tokenizer.count(system);
        let new_tokens = self.tokenizer.count(new_message);
        let tool_def_tokens = self.budget.tool_definitions_budget;

        // 剩余预算
        let remaining = self.budget.context_window
            - system_tokens
            - new_tokens
            - tool_def_tokens
            - self.budget.max_output;  // 给输出留空间

        // 从最新的 turn 开始，往前填充
        let mut messages = vec![Message::system(system)];
        let mut used = system_tokens;

        // 从旧到新，但跳过超出预算的旧 turn
        for turn in history.iter().rev() {
            let turn_tokens = self.tokenizer.count(&turn.to_string());
            if used + turn_tokens > remaining {
                // 超预算——停止添加旧 turn
                // 可选：添加摘要代替
                break;
            }
            used += turn_tokens;
        }

        // 添加选中的 turn（从旧到新）
        // ... 构建 messages

        messages.push(Message::user(new_message));
        messages
    }
}
```

---

### 六、Token 计数的工程实践

#### 6.1 精确计数 vs 估算

```
精确计数（生产必须）：
  tiktoken (OpenAI)
  anthropic-tokenizer (Anthropic)
  sentencepiece (Llama/Gemini)

估算（仅用于快速判断）：
  英文：len(text) / 4
  中文：len(text.chars()) / 1.5
  ⚠️ 误差 20-40%，不可用于预算计算
```

#### 6.2 流式 Token 计数

```rust
/// 流式响应的 token 计数
pub struct StreamingTokenCounter {
    count: u32,
}

impl StreamingTokenCounter {
    /// SSE 事件到达时调用
    pub fn on_token(&mut self, token: &str) {
        // 每个 SSE chunk 通常包含 1 个 token
        // 但有些 chunk 可能包含多个 token（如特殊 token）
        self.count += 1;
    }

    /// 获取当前计数
    pub fn count(&self) -> u32 {
        self.count
    }

    /// 流结束时验证——用 tiktoken 精确计数
    pub fn verify(&self, full_text: &str, tokenizer: &Tokenizer) -> bool {
        let actual = tokenizer.count(full_text);
        // 流式计数和实际计数的差异应该很小（<5%）
        (self.count as f64 - actual as f64).abs() / actual as f64 < 0.05
    }
}
```

#### 6.3 Token 计数的缓存

```rust
/// Token 计数缓存——避免重复计算
pub struct TokenCountCache {
    cache: HashMap<String, u32>,
    tokenizer: Tokenizer,
}

impl TokenCountCache {
    pub fn count(&mut self, text: &str) -> u32 {
        if let Some(&count) = self.cache.get(text) {
            return count;
        }

        // 用 hash 的前 64 字符作为 key（避免存大字符串）
        let count = self.tokenizer.count(text);
        self.cache.insert(text.to_string(), count);
        count
    }
}
```

---

### 七、常见陷阱

#### 陷阱 1：用字符数估算 token

```rust
// 危险：误差 20-40%
let estimated_tokens = text.len() / 4;

// 正确：用 tiktoken 精确计数
let actual_tokens = tiktoken::count(&text);
```

#### 陷阱 2：忘记 system prompt 和 tool 定义

```
只算了会话历史：50K tokens
加上 system prompt + tool 定义：53K tokens
加上新 turn 输入：55K tokens
加上 max_output 预留：55K + 16K = 71K

你以为只有 50K → 实际 71K → 超了！
```

#### 陷阱 3：工具输出无限大

```
bash "find / -name '*.log'" 的输出可能 500K+ tokens
→ 直接塞进 context → 溢出 → API 报错
→ 必须截断或摘要
```

#### 陷阱 4：跨模型 token 数不同

```
同一段文本：
  GPT-4o: 1000 tokens
  Claude: ~1100 tokens
  Llama: ~1200 tokens

用 tiktoken 算的是 GPT 的 token 数
→ 切换到 Claude 时预算计算错误
```

---

### 八、自测题

1. **1 token 大约等于多少英文单词？多少中文字符？**
   - → 英文：~0.75 词（~4 字符）；中文：~1-2 个汉字

2. **为什么不能用 `len(text) / 4` 估算 token？**
   - → 误差可达 20-40%，特别是中文、代码、Emoji。生产环境必须用 tokenizer 精确计数

3. **Context Window 的三段式是什么？**
   - → System Prompt（固定）+ Conversation History（可变，需要管理）+ New Turn Input（固定）

4. **工具输出太大的三种处理策略？**
   - → 截断（保留头尾）、摘要（压缩语义）、分页（让 LLM 请求更多）

5. **会话历史的四种裁剪策略？**
   - → Sliding Window、Token Budget、Summarization、Priority Queue

---

### 九、推荐阅读与资源

| 顺序 | 资源 | 重点 |
|---|---|---|
| 1 | OpenAI Tiktoken 文档 | GPT 系列 tokenizer 的权威实现 |
| 2 | OpenAI Cookbook "How to count tokens" | 精确计数的实践指南 |
| 3 | "Token Economics for LLM Agents" (arXiv) | Agent 场景的 token 经济学分析 |
| 4 | Andrej Karpathy "Let's build the GPT Tokenizer" | BPE 的可视化讲解 |
| 5 | 各模型的 pricing page | token 单价的实时数据 |
| 6 | Codex CLI token 管理 | 生产级 Agent 的 token 预算实现 |

---

### 十、三句话总结

1. **Token = 钱 + 延迟 + 容量——不理解 token 经济学的 Agent，要么成本爆炸，要么上下文溢出**
2. **Context Window 的管理是 Agent 最核心的工程问题——System Prompt 固定、会话历史可变需要裁剪、工具输出必须截断**
3. **生产环境必须用 tokenizer 精确计数——经验法则误差 20-40%，一次估算错误就可能让 API 调用失败或成本翻倍**
