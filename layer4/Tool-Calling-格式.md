# Tool Calling / Function Calling 格式：各家的协议差异

### 一、为什么 Agent 必须理解各家 Tool Calling 差异？

Agent 的核心循环是 **LLM → Tool Call → Execute → Result → LLM**。但三家的格式完全不同：

```
同样的"调用 bash 工具执行 ls -la"：

OpenAI：
  "tool_calls": [{"function": {"name": "bash", "arguments": "{\"command\": \"ls -la\"}"}}]

Anthropic：
  "content": [{"type": "tool_use", "name": "bash", "input": {"command": "ls -la"}}]

Gemini：
  "parts": [{"functionCall": {"name": "bash", "args": {"command": "ls -la"}}}]

三家的名字不同、结构不同、参数名不同
→ 你的 Agent 必须适配三种格式，或用统一抽象层
```

**如果硬编码某一家格式**：

```
只支持 OpenAI → 切换 Claude 时：
  1. tool_calls → content[tool_use]
  2. function.arguments → input
  3. arguments 是字符串 → input 是对象
  4. tool_call_id → 没有对应字段
  → 到处改代码 → bug 爆炸
```

---

### 二、Tool 定义格式

#### 2.1 OpenAI：tools 数组 + JSON Schema

```json
{
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "bash",
        "description": "Execute a bash command in the sandbox",
        "parameters": {
          "type": "object",
          "properties": {
            "command": {
              "type": "string",
              "description": "The bash command to execute"
            },
            "timeout": {
              "type": "integer",
              "description": "Timeout in seconds",
              "default": 30
            }
          },
          "required": ["command"]
        }
      }
    }
  ]
}
```

**特点**：
- `type: "function"` 是固定的
- `parameters` 使用 JSON Schema
- `required` 字段在 `parameters` 内
- 支持 `default` 值
- 一个工具 = 一个 `function` 对象

#### 2.2 Anthropic：tools 数组 + input_schema

```json
{
  "tools": [
    {
      "name": "bash",
      "description": "Execute a bash command in the sandbox",
      "input_schema": {
        "type": "object",
        "properties": {
          "command": {
            "type": "string",
            "description": "The bash command to execute"
          },
          "timeout": {
            "type": "integer",
            "description": "Timeout in seconds"
          }
        },
        "required": ["command"]
      }
    }
  ]
}
```

**与 OpenAI 的区别**：

| 维度 | OpenAI | Anthropic |
|---|---|---|
| 外层键 | `function` | 无（name/description 直接在外层） |
| 参数键 | `parameters` | `input_schema` |
| type 字段 | `"type": "function"` 必需 | 无 `type` 字段 |
| default 值 | 支持 | 不支持 |
| 必填字段 | 在 `parameters` 内 | 在 `input_schema` 内 |

#### 2.3 Gemini：functionDeclarations

```json
{
  "tools": [
    {
      "functionDeclarations": [
        {
          "name": "bash",
          "description": "Execute a bash command in the sandbox",
          "parameters": {
            "type": "object",
            "properties": {
              "command": {
                "type": "string",
                "description": "The bash command to execute"
              },
              "timeout": {
                "type": "integer",
                "description": "Timeout in seconds"
              }
            },
            "required": ["command"]
          }
        }
      ]
    }
  ]
}
```

**与前两者的区别**：

| 维度 | OpenAI | Anthropic | Gemini |
|---|---|---|---|
| 外层键 | `function` | 直接 | `functionDeclarations` 数组 |
| 参数键 | `parameters` | `input_schema` | `parameters` |
| 嵌套层级 | `tools[].function` | `tools[]` | `tools[].functionDeclarations[]` |
| 可选参数 | 支持 `default` | 不支持 `default` | 不支持 `default` |

---

### 三、Tool Call 响应格式

#### 3.1 OpenAI：tool_calls 数组

```json
{
  "id": "chatcmpl-abc",
  "choices": [{
    "message": {
      "role": "assistant",
      "content": null,
      "tool_calls": [{
        "id": "call_abc123",
        "type": "function",
        "function": {
          "name": "bash",
          "arguments": "{\"command\": \"ls -la\"}"
        }
      }]
    },
    "finish_reason": "tool_calls"
  }]
}
```

**关键**：
- `tool_calls` 是数组——**一次响应可能调用多个工具**
- `arguments` 是 **JSON 字符串**（不是对象！）→ 必须再 `JSON.parse`
- `id`（`call_abc123`）用于后续匹配 tool result
- `finish_reason: "tool_calls"` 表示"我要调用工具"

#### 3.2 Anthropic：content blocks

```json
{
  "id": "msg_abc",
  "content": [
    {
      "type": "text",
      "text": "I'll run that command for you."
    },
    {
      "type": "tool_use",
      "id": "toolu_abc123",
      "name": "bash",
      "input": {
        "command": "ls -la"
      }
    }
  ],
  "stop_reason": "tool_use"
}
```

**关键区别**：
- 工具调用是 **content block**，和文本混在一起
- `input` 是 **JSON 对象**（不是字符串！）→ 直接可用
- 文本和工具调用可以**同时出现**（先说一句话，再调用工具）
- `id` 格式是 `toolu_` 前缀

#### 3.3 Gemini：functionCall parts

```json
{
  "candidates": [{
    "content": {
      "parts": [
        {
          "functionCall": {
            "name": "bash",
            "args": {
              "command": "ls -la"
            }
          }
        }
      ],
      "role": "model"
    },
    "finishReason": "STOP"
  }]
}
```

**关键区别**：
- 工具调用是 `parts` 数组中的一个元素
- `args` 是 **JSON 对象**（和 Anthropic 一样）
- 没有工具调用的 `id`！→ 需要自己维护映射
- `finishReason: "STOP"` 不是专门的 "tool_calls"

---

### 四、Tool Result 提交格式

#### 4.1 OpenAI：tool role message

```json
{
  "messages": [
    {"role": "user", "content": "List files"},
    {"role": "assistant", "content": null, "tool_calls": [
      {"id": "call_abc123", "type": "function", "function": {"name": "bash", "arguments": "{\"command\": \"ls -la\"}"}}
    ]},
    {"role": "tool", "tool_call_id": "call_abc123", "content": "main.rs\nlib.rs\ntest.rs"}
  ]
}
```

**关键**：
- `role: "tool"` 是专门的角色
- `tool_call_id` 必须匹配之前的 call id
- `content` 是字符串（即使是多行输出）
- 多个工具调用 → 多条 tool message

#### 4.2 Anthropic：tool_result content block

```json
{
  "messages": [
    {"role": "user", "content": "List files"},
    {"role": "assistant", "content": [
      {"type": "tool_use", "id": "toolu_abc123", "name": "bash", "input": {"command": "ls -la"}}
    ]},
    {"role": "user", "content": [
      {"type": "tool_result", "tool_use_id": "toolu_abc123", "content": "main.rs\nlib.rs\ntest.rs"}
    ]}
  ]
}
```

**关键区别**：
- Tool result 用 **user role**（不是 tool role！）
- `tool_result` 是 content block（和 tool_use 配对）
- `tool_use_id` 匹配之前的 `id`
- `content` 可以是字符串或 content block 数组（支持图片等）
- 支持 `is_error: true` 标记错误结果

#### 4.3 Gemini：functionResponse part

```json
{
  "contents": [
    {"role": "user", "parts": [{"text": "List files"}]},
    {"role": "model", "parts": [{"functionCall": {"name": "bash", "args": {"command": "ls -la"}}}]},
    {"role": "function", "parts": [{"functionResponse": {"name": "bash", "response": {"output": "main.rs\nlib.rs\ntest.rs"}}}]}
  ]
}
```

**关键区别**：
- `role: "function"` 是专门的角色
- `functionResponse` 包含 `name` + `response` 对象
- `response` 是 JSON 对象（不是字符串）
- 没有 id 匹配——用 `name` 匹配

---

### 五、统一抽象层

#### 5.1 内部模型

```rust
/// Agent 内部的统一工具调用模型——不依赖任何 Provider
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct UnifiedToolCall {
    pub id: String,
    pub name: String,
    pub arguments: serde_json::Value,  // JSON 对象，不是字符串
}

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct UnifiedToolResult {
    pub call_id: String,
    pub name: String,
    pub result: String,
    pub is_error: bool,
}
```

#### 5.2 Provider 适配器

```rust
/// OpenAI 适配器
impl ProviderAdapter for OpenAIAdapter {
    fn parse_tool_calls(&self, response: &OpenAIResponse) -> Vec<UnifiedToolCall> {
        response.choices[0]
            .message
            .tool_calls
            .iter()
            .map(|tc| UnifiedToolCall {
                id: tc.id.clone(),
                name: tc.function.name.clone(),
                arguments: serde_json::from_str(&tc.function.arguments)
                    .unwrap_or(serde_json::Value::Object(Default::default())),
            })
            .collect()
    }

    fn format_tool_result(&self, result: &UnifiedToolResult) -> OpenAIToolMessage {
        OpenAIToolMessage {
            role: "tool".to_string(),
            tool_call_id: result.call_id.clone(),
            content: result.result.clone(),
        }
    }
}

/// Anthropic 适配器
impl ProviderAdapter for AnthropicAdapter {
    fn parse_tool_calls(&self, response: &AnthropicResponse) -> Vec<UnifiedToolCall> {
        response.content
            .iter()
            .filter(|block| block.block_type == "tool_use")
            .map(|block| UnifiedToolCall {
                id: block.id.clone(),
                name: block.name.clone(),
                arguments: block.input.clone(),  // 已经是 JSON 对象
            })
            .collect()
    }

    fn format_tool_result(&self, result: &UnifiedToolResult) -> AnthropicToolResult {
        AnthropicToolResult {
            role: "user".to_string(),
            content: vec![ToolResultBlock {
                block_type: "tool_result".to_string(),
                tool_use_id: result.call_id.clone(),
                content: result.result.clone(),
                is_error: result.is_error,
            }],
        }
    }
}
```

---

### 六、关键差异汇总表

| 维度 | OpenAI | Anthropic | Gemini |
|---|---|---|---|
| **工具定义键** | `tools[].function` | `tools[]` | `tools[].functionDeclarations[]` |
| **参数键** | `parameters` | `input_schema` | `parameters` |
| **调用位置** | `message.tool_calls[]` | `content[tool_use]` | `parts[functionCall]` |
| **参数类型** | JSON **字符串** | JSON **对象** | JSON **对象** |
| **调用 ID** | `call_xxx` | `toolu_xxx` | 无 |
| **结果角色** | `role: "tool"` | `role: "user"` | `role: "function"` |
| **结果格式** | `tool_call_id` + `content` | `tool_use_id` + content block | `functionResponse` |
| **文本+工具** | content=null 或有文本 | 文本和工具混排 | 文本和工具混排 |
| **错误标记** | 无 | `is_error: true` | 无 |
| **多工具调用** | ✅ tool_calls 数组 | ✅ 多个 content block | ✅ 多个 parts |
| **流式** | `delta.tool_calls` | `input_json_delta` | `functionCall.args` |

---

### 七、常见陷阱

#### 陷阱 1：OpenAI arguments 是字符串

```rust
// 错误：直接把 arguments 当对象用
let args = tool_call.function.arguments;  // 是 String！
let command = args["command"];            // 编译错误！

// 正确：先 JSON.parse
let args: Value = serde_json::from_str(&tool_call.function.arguments)?;
let command = args["command"].as_str().unwrap();
```

#### 陷阱 2：Anthropic tool result 用 user 角色

```rust
// 错误：用 "tool" 角色
{"role": "tool", ...}  // Anthropic 不认识 "tool" 角色！

// 正确：用 "user" 角色 + tool_result content block
{"role": "user", "content": [{"type": "tool_result", "tool_use_id": "...", "content": "..."}]}
```

#### 陷阱 3：Gemini 没有 tool call id

```rust
// 问题：Gemini 的 functionCall 没有 id
// 如果一次调用两个同名工具 → 无法区分

// 解决：用 (name, index) 组合标识
fn gemini_call_id(name: &str, index: usize) -> String {
    format!("{}_{}", name, index)
}
```

#### 陷阱 4：忘记处理"文本+工具"混合响应

```rust
// Anthropic 可能返回：
// [text("I'll help"), tool_use(bash, {command: "ls"})]

// 如果只处理 tool_use → 丢失了文本部分
// 正确：遍历所有 content blocks
for block in response.content {
    match block.block_type.as_str() {
        "text" => { /* 显示文本 */ }
        "tool_use" => { /* 执行工具 */ }
        _ => {}
    }
}
```

---

### 八、生产级实现参考

以下内容来自 Claude Code (TypeScript) 和 Codex CLI (Rust) 的真实源码，展示生产级 Agent 如何处理工具调用。

#### 8.1 Codex CLI：MCP 工具调用 + 内置工具

**关键文件**：`core/src/mcp_tool_call.rs` (71.1KB)、`tools/src/` (30 文件)

```
MCP 工具调用（71.1KB 的巨大文件）：
  → 完整的 MCP（Model Context Protocol）协议实现
  → mcp_tool_approval_templates.rs (12.0KB) 审批模板
  → mcp_tool_exposure.rs 控制工具可见性
  → skill_dependencies.rs 工具依赖管理

内置工具（tools/src/30 文件）：
  → Shell 执行、文件操作、搜索
  → 每个工具有独立的 approval 逻辑
  → apply_patch 工具有专属的 assess_patch_safety

Hook 集成：
  → PreToolUse hook → 可以阻止/修改工具调用
  → PreToolUseHookResult: Continue { updated_input } / Blocked(reason)
  → PostToolUse hook → 记录审计、通知
```

**工具审批流程**（结合 exec_policy + safety）：
```
1. LLM 输出工具调用
2. exec_policy 检查 → Decision::Allow / Prompt / Forbidden
3. safety 检查 → SafetyCheck::AutoApprove / AskUser / Reject
4. PreToolUse hook → Continue / Blocked
5. 执行工具
6. PostToolUse hook → 审计记录
```

#### 8.2 Claude Code：43+ 工具 + AgentTool

**关键文件**：`src/tools/` (43 子目录)

```
工具目录（43 个！）：
  AgentTool/ (15 items) — 子 Agent 管理
  BashTool/ (18 items) — Shell 执行
  FileEditTool/ (6 items) — 文件编辑
  FileReadTool/ (5 items) — 文件读取
  FileWriteTool/ (3 items) — 文件写入
  GrepTool/ (3 items) — 搜索
  GlobTool/ (3 items) — 文件匹配
  MCPTool/ (4 items) — MCP 协议
  PowerShellTool/ (14 items) — Windows PowerShell
  TaskCreateTool/ — 任务管理
  WebFetchTool/ — Web 抓取
  WebSearchTool/ — Web 搜索

每个工具是独立目录（description.ts + 实现）：
  → description.ts 动态生成工具描述（基于输入参数）
  → 工具描述即 Prompt 的一部分

useMergedTools.ts：
  → 合并内置 + MCP + 插件工具
  → 统一的工具注册表
```

**Claude Code 的工具审批流程**：
```
1. LLM 输出工具调用
2. hasPermissionsToUseTool() → PermissionDecision
   → allow → 直接执行
   → deny → 记录 autoModeDenials + 拒绝
   → ask → 三种审批路径
3. handleCoordinatorPermission（协调者模式）
   handleSwarmWorkerPermission（Swarm 工作者）
   handleInteractivePermission（交互式用户确认）
4. bashPermissions 预判 bash 命令风险
5. 执行工具
```

#### 8.3 对照与启示

| 维度 | Codex | Claude Code |
|---|---|---|
| 工具数 | ~10 内置 + MCP | **43+ 内置** + MCP + 插件 |
| MCP 实现 | 71.1KB 完整协议 | MCPTool/ (4 items) |
| 工具可见性 | mcp_tool_exposure | useMergedTools 合并 |
| 审批模板 | mcp_tool_approval_templates | useCanUseTool 分类 |
| Hook 集成 | PreToolUse/PostToolUse | PreToolUse/PostToolUse |
| 动态描述 | 无 | description.ts 动态生成 |

**关键启示**：
1. **工具描述是 Prompt 的一部分**——Claude Code 的每个工具有独立的 description.ts 动态生成描述；工具越多，描述越长，这就是 "工具选择" 问题的根源
2. **MCP 是工具扩展的标准协议**——两个 Agent 都实现了 MCP，Codex 更完整（71.1KB），Claude Code 更轻量
3. **审批流程和工具调用紧密耦合**——每个工具调用都必须经过权限检查（exec_policy 或 hasPermissionsToUseTool），这是本文档描述的统一抽象层在实践中的具体体现

> 完整对照见 [源码实现对照文档](../源码实现对照-Claude-Code-vs-Codex.md)

---

### 九、自测题

1. **OpenAI 和 Anthropic 的 tool call 参数类型有什么区别？**
   - → OpenAI 是 JSON 字符串（需要 parse），Anthropic 是 JSON 对象（直接可用）

2. **Anthropic 的 tool result 用什么角色？**
   - → `role: "user"`，不是 `role: "tool"`

3. **为什么 Agent 需要统一抽象层？**
   - → 三家格式完全不同，硬编码某一家格式会导致切换 Provider 时到处改代码

4. **Gemini 的 functionCall 为什么缺少 id？如何解决？**
   - → Gemini 不提供 tool call id。用 (name, index) 组合生成伪 id

5. **"文本+工具"混合响应怎么处理？**
   - → Anthropic 和 Gemini 的 content/parts 可以同时包含文本和工具调用，必须遍历所有 block/part

---

### 十、推荐阅读与资源

| 顺序 | 资源 | 重点 |
|---|---|---|
| 1 | OpenAI Function Calling 文档 | OpenAI 的工具调用规范 |
| 2 | Anthropic Tool Use 文档 | Anthropic 的工具调用规范 |
| 3 | Gemini Function Calling 文档 | Gemini 的工具调用规范 |
| 4 | Simon Willison "How streaming LLM APIs work" | 三家格式的实际抓包对比 |
| 5 | LiteLLM 源码 | 统一抽象层的开源实现 |
| 6 | Codex CLI provider 适配器 | 生产级 Agent 的多 Provider 适配 |

---

### 十一、三句话总结

1. **三家的 Tool Calling 格式完全不兼容——OpenAI 用 `tool_calls` + JSON 字符串、Anthropic 用 `content[tool_use]` + JSON 对象、Gemini 用 `parts[functionCall]` + 无 id——必须用统一抽象层隔离差异**
2. **最容易踩的坑：OpenAI 的 `arguments` 是字符串要 parse、Anthropic 的 tool result 用 `user` 角色、Gemini 没有 tool call id——这些差异不搞清楚就会浪费大量调试时间**
3. **统一抽象层的核心是 `UnifiedToolCall { id, name, arguments: Value }`——所有 Provider 的工具调用都转换到这个模型，业务代码只依赖统一模型**
