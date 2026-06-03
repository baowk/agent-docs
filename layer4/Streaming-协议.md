# Streaming 协议：Provider 流式细节

### 一、为什么 Agent 必须理解 Streaming 协议？

Agent 的 LLM 响应**必须流式**——原因不是 UX，而是功能需求：

```
1. 实时检测 Tool Call
   → LLM 可能在第 50 个 token 才开始输出 tool_call
   → 如果等完整响应，需要等 10+ 秒才能知道"要调用工具"
   → 流式处理：看到 tool_call 的第一个 token 就开始准备

2. 用户取消
   → 用户按 Ctrl+C 时，必须立即断开连接
   → 非流式：请求发出后无法取消（或者要等完整响应）
   → 流式：每个 SSE chunk 之间都可以检查取消

3. 超时检测
   → 如果 LLM 30 秒没产出任何 token → 可能卡死了
   → 流式：监控 time-to-first-token 和 chunk 间隔
   → 非流式：只能等最终超时

4. Token 计数与成本控制
   → 流式：实时累计 token 数，接近预算时提前终止
   → 非流式：只有最终才知道消耗了多少 token
```

---

### 二、SSE（Server-Sent Events）基础

#### 2.1 SSE 协议格式

所有主流 LLM Provider 都使用 SSE 流式：

```
HTTP/1.1 200 OK
Content-Type: text/event-stream; charset=utf-8

data: {"id":"chatcmpl-xxx","choices":[{"delta":{"content":"Hello"}}]}\r\n\r\n
data: {"id":"chatcmpl-xxx","choices":[{"delta":{"content":" world"}}]}\r\n\r\n
data: {"id":"chatcmpl-xxx","choices":[{"delta":{"content":"!"}}]}\r\n\r\n
data: {"id":"chatcmpl-xxx","choices":[{"finish_reason":"stop"}]}\r\n\r\n
data: [DONE]\r\n\r\n
```

**SSE 的关键规则**：
- 每个事件以 `data: ` 开头
- 事件之间以 `\r\n\r\n` 分隔
- `data: [DONE]` 表示流结束
- 内容类型是 `text/event-stream`

#### 2.2 SSE 的陷阱

```
陷阱 1：浏览器 EventSource 只支持 GET
  → LLM API 都是 POST → 不能用 EventSource
  → 必须用 fetch + ReadableStream 或专用库

陷阱 2：SSE 事件可能跨 TCP 包
  → 一个 `data: {...}` 可能被拆成两个 TCP 包
  → 必须缓冲直到收到 \r\n\r\n

陷阱 3：data 行可能为空
  → SSE 规范允许空行作为事件分隔
  → 解析时要跳过空行

陷阱 4：网络断开时没有 [DONE]
  → 连接断开 → 不会收到 data: [DONE]
  → 必须有超时机制
```

---

### 三、OpenAI Streaming 格式

#### 3.1 文本流式

```
data: {"id":"chatcmpl-A8dy","object":"chat.completion.chunk","created":1726623632,
       "model":"gpt-4o-mini","choices":[{"index":0,
       "delta":{"role":"assistant","content":""},
       "finish_reason":null}],"usage":null}

data: {"id":"chatcmpl-A8dy","choices":[{"index":0,
       "delta":{"content":"Why"},
       "finish_reason":null}]}

data: {"id":"chatcmpl-A8dy","choices":[{"index":0,
       "delta":{"content":" did"},
       "finish_reason":null}]}

data: {"id":"chatcmpl-A8dy","choices":[{"index":0,
       "delta":{"content":" the"},
       "finish_reason":null}]}

data: {"id":"chatcmpl-A8dy","choices":[{"index":0,
       "delta":{},
       "finish_reason":"stop"}]}

data: {"id":"chatcmpl-A8dy","choices":[],
       "usage":{"prompt_tokens":11,"completion_tokens":18,"total_tokens":29}}

data: [DONE]
```

**关键字段**：
- `delta.content`：增量文本（1-2 个 token）
- `delta.role`：仅第一个 chunk 包含，表示角色
- `finish_reason`：仅最后一个 chunk，值 `"stop"` / `"tool_calls"` / `"length"`
- `usage`：仅最后一个 chunk（需设置 `stream_options.include_usage: true`）

#### 3.2 Tool Call 流式——Partial JSON 问题

```
Tool Call 的流式响应：

data: {"choices":[{"delta":{"role":"assistant","content":null,
       "tool_calls":[{"index":0,"id":"call_abc","type":"function",
                       "function":{"name":"bash","arguments":""}}]}}]}

data: {"choices":[{"delta":{"tool_calls":[{"index":0,
       "function":{"arguments":"{\"co"}}]}}]}

data: {"choices":[{"delta":{"tool_calls":[{"index":0,
       "function":{"arguments":"mmand"}}]}}]}

data: {"choices":[{"delta":{"tool_calls":[{"index":0,
       "function":{"arguments":"\":\"ls "}}]}}]}

data: {"choices":[{"delta":{"tool_calls":[{"index":0,
       "function":{"arguments":"-la\"}"}}]}}]}

data: {"choices":[{"delta":{},"finish_reason":"tool_calls"}]}
```

**关键**：`function.arguments` 是**增量拼接**的！

```
Chunk 1: arguments = "{\"co"           ← 不完整的 JSON！
Chunk 2: arguments = "mmand"           ← 拼接后 = "{\"command"
Chunk 3: arguments = "\":\"ls "        ← 拼接后 = "{\"command\":\"ls "
Chunk 4: arguments = "-la\"}"          ← 拼接后 = "{\"command\":\"ls -la\"}"

完整 JSON：{"command":"ls -la"}
```

**这就是 Partial JSON 问题**：每个 chunk 的 arguments 是增量片段，需要拼接，拼接过程中不是合法 JSON。

---

### 四、Anthropic Streaming 格式

#### 4.1 事件类型

Anthropic 的 SSE 比 OpenAI 更结构化——每个事件都有 `event:` 行：

```
event: message_start
data: {"type":"message_start","message":{"id":"msg_01","role":"assistant","content":[]}}

event: content_block_start
data: {"type":"content_block_start","index":0,"content_block":{"type":"text","text":""}}

event: ping
data: {"type":"ping"}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"Here"}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"'s a"}}

event: content_block_stop
data: {"type":"content_block_stop","index":0}

event: content_block_start
data: {"type":"content_block_start","index":1,"content_block":{"type":"tool_use","id":"toolu_01","name":"bash","input":{}}}

event: content_block_delta
data: {"type":"content_block_delta","index":1,"delta":{"type":"input_json_delta","partial_json":"{\"co"}}

event: content_block_delta
data: {"type":"content_block_delta","index":1,"delta":{"type":"input_json_delta","partial_json":"mmand"}}

event: content_block_stop
data: {"type":"content_block_stop","index":1}

event: message_delta
data: {"type":"message_delta","delta":{"stop_reason":"tool_use"}}

event: message_stop
data: {"type":"message_stop"}
```

**与 OpenAI 的关键区别**：

| 维度 | OpenAI | Anthropic |
|---|---|---|
| 事件类型 | 无（只有 data） | 有 `event:` 行 |
| 内容块 | 扁平的 `choices` | 结构化的 `content_block` |
| 文本 delta | `delta.content` | `delta.text_delta.text` |
| Tool arguments | `delta.tool_calls[].function.arguments` | `delta.input_json_delta.partial_json` |
| 块边界 | 无 | `content_block_start/stop` |
| 多 Tool Call | `tool_calls` 数组 + index | 独立的 content_block |
| Ping | 无 | `event: ping` |

**Anthropic 的优势**：`content_block_start/stop` 明确标记了内容块的边界——你知道一个 tool call 从哪开始、到哪结束。

---

### 五、Partial JSON 解析

#### 5.1 问题的本质

```
Tool arguments 的流式拼接：

{"co          ← 不完整：缺少右引号、冒号、值
{"command     ← 不完整：缺少右引号
{"command":   ← 不完整：缺少值
{"command":"l ← 不完整：字符串没结束
{"command":"ls -la"   ← 完整！

每个中间状态都不是合法 JSON → 无法解析
```

#### 5.2 错误方案：等完整再解析

```
问题：
  等完整 JSON → 用户看到空白 → 突然出现完整 tool call
  → 5-10 秒的"冻结"感
```

#### 5.3 正确方案：增量 JSON 补全

```rust
/// 增量 JSON 补全器——有状态的 O(n) 解析
pub struct IncrementalJsonCompleter {
    /// 已处理的字符位置
    last_index: usize,
    /// 上下文栈：追踪 { [ 的嵌套
    context_stack: Vec<char>,
    /// 是否在字符串内
    in_string: bool,
    /// 是否在转义序列中
    escape_next: bool,
    /// 累积的完整 JSON
    accumulated: String,
}

impl IncrementalJsonCompleter {
    pub fn new() -> Self {
        Self {
            last_index: 0,
            context_stack: Vec::new(),
            in_string: false,
            escape_next: false,
            accumulated: String::new(),
        }
    }

    /// 处理增量 chunk → 返回补全后可解析的 JSON
    pub fn complete(&mut self, delta: &str) -> String {
        self.accumulated.push_str(delta);

        // 只处理新增部分（O(n) 关键）
        for ch in self.accumulated[self.last_index..].chars() {
            self.process_char(ch);
        }
        self.last_index = self.accumulated.len();

        // 补全：关闭所有未闭合的结构
        self.close_all()
    }

    fn process_char(&mut self, ch: char) {
        if self.escape_next {
            self.escape_next = false;
            return;
        }

        if self.in_string {
            match ch {
                '\\' => self.escape_next = true,
                '"' => self.in_string = false,
                _ => {}
            }
            return;
        }

        match ch {
            '"' => self.in_string = true,
            '{' | '[' => self.context_stack.push(ch),
            '}' => { self.context_stack.pop(); }
            ']' => { self.context_stack.pop(); }
            _ => {}
        }
    }

    /// 关闭所有未闭合的结构
    fn close_all(&self) -> String {
        let mut result = self.accumulated.clone();

        // 如果在字符串中，关闭字符串
        if self.in_string {
            result.push('"');
        }

        // 关闭未闭合的 { 和 [
        for ch in self.context_stack.iter().rev() {
            match ch {
                '{' => result.push('}'),
                '[' => result.push(']'),
                _ => {}
            }
        }

        result
    }

    /// 重置状态（新的 tool call 开始时）
    pub fn reset(&mut self) {
        self.last_index = 0;
        self.context_stack.clear();
        self.in_string = false;
        self.escape_next = false;
        self.accumulated.clear();
    }
}
```

#### 5.4 使用方式

```rust
/// 流式 tool call 的解析
pub struct ToolCallParser {
    completer: IncrementalJsonCompleter,
    tool_name: String,
    tool_id: String,
}

impl ToolCallParser {
    /// 处理 OpenAI 格式的 delta
    pub fn on_openai_delta(&mut self, delta: &serde_json::Value) -> Result<()> {
        if let Some(name) = delta["function"]["name"].as_str() {
            self.tool_name = name.to_string();
        }

        if let Some(args) = delta["function"]["arguments"].as_str() {
            let completed = self.completer.complete(args);
            let parsed: serde_json::Value = serde_json::from_str(&completed)
                .unwrap_or(serde_json::Value::Object(Default::default()));

            // 可以实时预览 tool call 参数
            self.on_partial_args(&parsed);
        }

        Ok(())
    }

    /// 处理 Anthropic 格式的 delta
    pub fn on_anthropic_delta(&mut self, delta: &serde_json::Value) -> Result<()> {
        if delta["type"] == "input_json_delta" {
            if let Some(partial) = delta["partial_json"].as_str() {
                let completed = self.completer.complete(partial);
                let parsed: serde_json::Value = serde_json::from_str(&completed)
                    .unwrap_or(serde_json::Value::Object(Default::default()));

                self.on_partial_args(&parsed);
            }
        }
        Ok(())
    }
}
```

---

### 六、Chunk Boundary 问题

#### 6.1 SSE Chunk 可能跨 TCP 包

```
TCP 包 1: data: {"choices":[{"delta":{"content":"Hel
TCP 包 2: lo"}}]}\r\n\r\n

→ 一个完整的 SSE 事件被拆成两个 TCP 包
→ 必须缓冲直到收到 \r\n\r\n
```

```rust
/// SSE 流解析器
pub struct SseParser {
    buffer: String,
}

impl SseParser {
    /// 处理新到的数据
    pub fn feed(&mut self, data: &str) -> Vec<SseEvent> {
        self.buffer.push_str(data);
        let mut events = Vec::new();

        while let Some(pos) = self.buffer.find("\r\n\r\n") {
            let raw = self.buffer[..pos].to_string();
            self.buffer = self.buffer[pos + 4..].to_string();

            if let Some(event) = self.parse_event(&raw) {
                events.push(event);
            }
        }

        events
    }

    fn parse_event(&self, raw: &str) -> Option<SseEvent> {
        let mut event_type = None;
        let mut data = None;

        for line in raw.lines() {
            if line.starts_with("event:") {
                event_type = Some(line[6..].trim().to_string());
            } else if line.starts_with("data:") {
                let data_str = line[5..].trim();
                if data_str == "[DONE]" {
                    return Some(SseEvent::Done);
                }
                data = Some(data_str.to_string());
            }
        }

        match (event_type, data) {
            (_, Some(data)) => Some(SseEvent::Data { event_type, data }),
            _ => None,
        }
    }
}
```

---

### 七、三家的流式对比

| 维度 | OpenAI | Anthropic | Gemini |
|---|---|---|---|
| Content-Type | text/event-stream | text/event-stream | text/event-stream |
| 事件类型标记 | 无（只有 data） | 有 `event:` 行 | 无 |
| 文本增量 | `delta.content` | `delta.text_delta.text` | `parts[0].text` |
| Tool Call 增量 | `delta.tool_calls[i].function.arguments` | `delta.input_json_delta.partial_json` | `parts[0].functionCall.args` |
| 多 Tool Call | `index` 字段区分 | 独立 `content_block` | 独立 `part` |
| 完成信号 | `finish_reason: "stop"` | `event: message_stop` | `finishReason: "STOP"` |
| Usage 信息 | 最后一个 chunk | `message_start` + `message_delta` | 每个 chunk 都有 |
| Chunk 大小 | ~1-2 tokens | ~1-3 tokens | ~10-20 tokens（更大） |
| Ping | 无 | `event: ping` | 无 |

---

### 八、常见陷阱

#### 陷阱 1：直接用浏览器 EventSource

```
EventSource 只支持 GET → LLM API 都是 POST → 不能用！
必须用 fetch + ReadableStream 或专用 HTTP 客户端
```

#### 陷阱 2：Partial JSON 直接解析

```rust
// 危险：每个 chunk 的 arguments 不是合法 JSON
let args: Value = serde_json::from_str(delta_arguments)?;
// → 第一个 chunk: "{\"co" → 解析失败！

// 正确：增量拼接 + 补全
let completed = completer.complete(delta_arguments);
let args: Value = serde_json::from_str(&completed)?;
```

#### 陷阱 3：O(n²) 的 JSON 补全

```
每个 chunk 从头重新解析整个 JSON → O(n²)
12KB 的 tool call，5 字符/chunk → 16.7 秒

正确：有状态的增量解析 → O(n)
同样的数据 → 43 毫秒（快 388 倍）
```

#### 陷阱 4：SSE 事件跨 TCP 包

```
假设一个 SSE 事件一定在一个 TCP 包中 → 错误！
必须缓冲直到收到 \r\n\r\n 分隔符
```

---

### 九、自测题

1. **为什么 Agent 必须用流式响应？**
   - → 实时检测 tool call、支持取消、监控超时、实时 token 计数

2. **Partial JSON 问题是什么？**
   - → Tool arguments 流式传输时，每个 chunk 的 JSON 片段不完整，不能直接解析

3. **OpenAI 和 Anthropic 的流式格式最大区别？**
   - → Anthropic 有 `event:` 行和 `content_block_start/stop` 边界标记；OpenAI 是扁平的 `choices` 结构

4. **增量 JSON 补全为什么必须是 O(n)？**
   - → O(n²) 每次从头重新解析，12KB 数据需要 16.7 秒；O(n) 有状态增量解析只需 43 毫秒

5. **SSE 事件为什么可能跨 TCP 包？**
   - → TCP 是流式协议，一个逻辑上的 SSE 事件可能被拆成多个 TCP 包发送

---

### 十、推荐阅读与资源

| 顺序 | 资源 | 重点 |
|---|---|---|
| 1 | Simon Willison "How streaming LLM APIs work" | 三家格式的实际抓包对比 |
| 2 | Aha! "Streaming AI responses and the incomplete JSON problem" | Partial JSON 的经典解法 |
| 3 | OpenAI Streaming 文档 | OpenAI 流式 API 规范 |
| 4 | Anthropic Streaming 文档 | Anthropic 流式 API 规范 |
| 5 | SSE (W3C) 规范 | SSE 协议的标准定义 |
| 6 | Codex CLI streaming 实现 | 生产级 Agent 的流式处理 |

---

### 十一、三句话总结

1. **所有 LLM Provider 都用 SSE 流式——但 OpenAI 扁平、Anthropic 结构化、Gemini 大块，三家格式不兼容，必须分别适配**
2. **Partial JSON 是流式 Tool Call 的核心难题——每个 chunk 的 arguments 不完整，必须有状态增量解析而非每次从头重解析**
3. **SSE 事件可能跨 TCP 包——必须缓冲到 `\r\n\r\n` 才算一个完整事件，不能用浏览器 EventSource（只支持 GET）**
