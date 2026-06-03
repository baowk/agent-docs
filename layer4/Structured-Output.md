# Structured Output：工具结果可验证

### 一、为什么 Agent 必须理解 Structured Output？

Agent 的每一步都需要**解析 LLM 的输出**——如果输出格式不对，整个 Agent 就崩溃了：

```
Agent 的解析依赖链：

LLM 输出 → 解析 tool_call → 提取工具名和参数 → 执行工具
LLM 输出 → 解析 JSON → 提取字段 → 写入数据库
LLM 输出 → 解析决策 → 判断下一步操作

如果 LLM 输出不是合法 JSON → parse 报错 → Agent 崩溃
如果 LLM 输出缺少必需字段 → unwrap 报错 → Agent 崩溃
如果 LLM 输出字段类型不对 → 类型转换失败 → Agent 崩溃
```

**没有 Structured Output 的世界**：

```
你让 LLM 返回 JSON：
  "请以 JSON 格式返回工具调用结果"

LLM 可能返回：
  1. 合法 JSON ✅
  2. ```json\n{...}\n``` ← Markdown 包裹
  3. Here is the result: {...} ← 前缀文字
  4. {"command": "ls -la" ← 不完整的 JSON
  5. {command: "ls -la"} ← 不合法的 JSON（键没有引号）
  6. 完全不是 JSON

→ 你需要写大量解析逻辑 → 到处 try/catch → 依然可能失败
```

**Structured Output 的保证**：LLM 的输出**一定**符合你提供的 JSON Schema——不是"大概率"，是"100%"。

---

### 二、三家的 Structured Output 支持

#### 2.1 对比表

| 维度 | OpenAI | Anthropic | Gemini |
|---|---|---|---|
| 功能名称 | Structured Outputs | JSON Mode / Tool Use | JSON Mode / Tool Use |
| Schema 提供 | `response_format.json_schema` | `tool_use` 的 `input_schema` | `responseSchema` |
| 保证级别 | **100% 保证**符合 Schema | 高概率但不保证 | 高概率但不保证 |
| 实现方式 | **约束解码**（Constrained Decoding） | Prompt + 后处理 | Prompt + 后处理 |
| 嵌套对象 | ✅ 支持 | ✅ 支持 | ✅ 支持 |
| 数组 | ✅ 支持（含 items） | ✅ 支持 | ✅ 支持 |
| 枚举 | ✅ 支持 | ✅ 支持 | ✅ 支持 |
| 可选字段 | ✅ 支持 | ✅ 支持 | ✅ 支持 |
| 递归/引用 | ❌ 不支持 `$ref` | ❌ 不支持 | ❌ 不支持 |
| 流式 | ✅ 支持 | ✅ 支持 | ✅ 支持 |

#### 2.2 约束解码（Constrained Decoding）——OpenAI 的秘密武器

```
普通解码：
  模型预测下一个 token 的概率分布 → 选择概率最高的
  → 可能生成任何文本

约束解码：
  模型预测下一个 token 的概率分布
  → 只保留符合 JSON Schema 的 token
  → 从合法 token 中选择概率最高的

例如，Schema 要求 {"type": "object", "properties": {"x": {"type": "integer"}}}
  → 第一个 token 只能是 {
  → 下一个只能是 "x"
  → 然后 :
  → 然后只能是数字
  → 然后 }
  → 不可能生成不符合 Schema 的输出
```

**Anthropic 和 Gemini 没有约束解码**——它们通过 prompt 引导 + 输出后验证来尽量保证格式，但不是 100%。

---

### 三、OpenAI Structured Outputs

#### 3.1 基本用法

```json
{
  "model": "gpt-4o",
  "messages": [{"role": "user", "content": "List files in current directory"}],
  "response_format": {
    "type": "json_schema",
    "json_schema": {
      "name": "tool_call",
      "strict": true,
      "schema": {
        "type": "object",
        "properties": {
          "tool_name": {"type": "string", "enum": ["bash", "read", "write"]},
          "arguments": {
            "type": "object",
            "properties": {
              "command": {"type": "string"},
              "timeout": {"type": "integer"}
            },
            "required": ["command"],
            "additionalProperties": false
          }
        },
        "required": ["tool_name", "arguments"],
        "additionalProperties": false
      }
    }
  }
}
```

**关键**：
- `strict: true` → 启用约束解码，100% 保证
- `additionalProperties: false` → 必须！不允许额外字段
- 所有 `required` 必须列出
- 支持 `enum` 约束

#### 3.2 支持的 JSON Schema 特性

| 特性 | 支持 | 备注 |
|---|---|---|
| `type` | ✅ | string, integer, number, boolean, array, object |
| `properties` | ✅ | 嵌套对象 |
| `required` | ✅ | 必须列出所有必需字段 |
| `additionalProperties` | ✅ | 必须为 false |
| `enum` | ✅ | 枚举值约束 |
| `items` | ✅ | 数组元素类型 |
| `minimum/maximum` | ✅ | 数值范围 |
| `minLength/maxLength` | ✅ | 字符串长度 |
| `pattern` | ✅ | 正则约束 |
| `$ref` | ❌ | 不支持递归引用 |
| `anyOf/oneOf/allOf` | ❌ | 不支持组合 |

---

### 四、验证层设计

#### 4.1 三层验证

```
Layer 1: Provider 保证（约束解码 / JSON Mode）
  → OpenAI: 100% 保证
  → Anthropic/Gemini: 高概率但不保证

Layer 2: Schema 验证（JSON Schema / Pydantic / Zod）
  → 所有 Provider 的输出都经过验证
  → 不符合 → 重试或修复

Layer 3: 业务验证（Agent 自己的逻辑）
  → 即使格式正确，语义可能不对
  → command 是空字符串？timeout 是负数？
```

#### 4.2 Rust 中的验证实现

```rust
use serde_json::Value;
use jsonschema::{JSONSchema, ValidationError};

/// LLM 输出的验证器
pub struct OutputValidator {
    schema: JSONSchema,
}

impl OutputValidator {
    pub fn new(schema: &Value) -> Result<Self, SchemaError> {
        let compiled = JSONSchema::compile(schema)?;
        Ok(Self { schema: compiled })
    }

    /// 验证 LLM 输出——返回验证结果和可选的修复建议
    pub fn validate(&self, output: &Value) -> ValidationResult {
        let result = self.schema.validate(output);

        match result {
            Ok(()) => ValidationResult::Valid,
            Err(errors) => {
                let issues: Vec<ValidationIssue> = errors
                    .map(|e| ValidationIssue {
                        path: e.instance_path.to_string(),
                        message: e.to_string(),
                    })
                    .collect();

                ValidationResult::Invalid { issues }
            }
        }
    }
}

pub enum ValidationResult {
    Valid,
    Invalid { issues: Vec<ValidationIssue> },
}

pub struct ValidationIssue {
    pub path: String,
    pub message: String,
}
```

#### 4.3 验证失败的处理策略

```rust
/// 验证失败的处理策略
pub enum ValidationStrategy {
    /// 重试：重新请求 LLM
    Retry { max_attempts: u32 },
    /// 修复：尝试自动修复不合法的输出
    Repair,
    /// 降级：回退到默认值
    Fallback { default: Value },
    /// 报错：直接返回错误
    Error,
}

impl OutputValidator {
    pub async fn validate_and_handle(
        &self,
        output: &Value,
        strategy: &ValidationStrategy,
        provider: &mut dyn Provider,
    ) -> Result<Value> {
        match self.validate(output) {
            ValidationResult::Valid => Ok(output.clone()),
            ValidationResult::Invalid { issues } => {
                match strategy {
                    ValidationStrategy::Retry { max_attempts } => {
                        // 带验证错误提示的重试
                        for attempt in 0..*max_attempts {
                            let retry_prompt = format!(
                                "Your previous output was invalid: {:?}. Please try again.",
                                issues
                            );
                            let new_output = provider.chat(retry_prompt).await?;
                            if let ValidationResult::Valid = self.validate(&new_output) {
                                return Ok(new_output);
                            }
                        }
                        Err(anyhow!("Failed after {} retries", max_attempts))
                    }
                    ValidationStrategy::Repair => {
                        // 尝试自动修复
                        let repaired = self.try_repair(output)?;
                        Ok(repaired)
                    }
                    ValidationStrategy::Fallback { default } => {
                        tracing::warn!("Using fallback: {:?}", issues);
                        Ok(default.clone())
                    }
                    ValidationStrategy::Error => {
                        Err(anyhow!("Output validation failed: {:?}", issues))
                    }
                }
            }
        }
    }
}
```

---

### 五、Agent 中的 Structured Output 场景

#### 5.1 场景映射

| 场景 | 输出类型 | Schema 严格度 | 验证策略 |
|---|---|---|---|
| Tool Call 参数 | JSON 对象 | 严格（enum + required） | Retry |
| 工具执行结果 | 字符串 | 宽松 | Fallback |
| 权限裁决结果 | JSON 对象 | 严格（enum） | Error |
| 会话摘要 | 文本 | 无 | N/A |
| 状态转移决策 | JSON 对象 | 严格（enum） | Retry |
| 文件修改 diff | JSON 对象 | 严格 | Repair |

#### 5.2 Tool Call 的 Schema 设计原则

```rust
/// Tool Call Schema 设计原则
///
/// 1. 用 enum 限制选项（而不是自由文本）
/// 2. 用 required 标记必需字段
/// 3. 用 additionalProperties: false 禁止额外字段
/// 4. 用 minimum/maximum 限制数值范围
/// 5. 用 pattern 限制字符串格式
///
/// 反模式：太宽松
/// {
///   "type": "object",
///   "properties": {
///     "action": {"type": "string"},        // ← 太宽松，可能是任何字符串
///     "target": {"type": "string"}         // ← 太宽松
///   }
/// }
///
/// 正确：严格约束
/// {
///   "type": "object",
///   "properties": {
///     "action": {"type": "string", "enum": ["read", "write", "execute"]},
///     "target": {"type": "string", "pattern": "^/[a-zA-Z0-9_/.-]+$"}
///   },
///   "required": ["action", "target"],
///   "additionalProperties": false
/// }
```

---

### 六、Pydantic / Zod / serde：三语言的验证工具

| 语言 | 工具 | 特点 |
|---|---|---|
| Python | Pydantic | 类型注解 → JSON Schema + 运行时验证 |
| TypeScript | Zod | Schema 定义 → 类型推导 + 运行时验证 |
| Rust | serde + jsonschema | serde 反序列化 + JSON Schema 编译验证 |

**Pydantic 示例**：

```python
from pydantic import BaseModel, Field
from enum import Enum

class ToolName(str, Enum):
    bash = "bash"
    read = "read"
    write = "write"

class ToolCall(BaseModel):
    tool_name: ToolName = Field(..., description="The tool to call")
    command: str = Field(..., min_length=1, max_length=1000)
    timeout: int = Field(default=30, ge=1, le=300)

# Pydantic 自动生成 JSON Schema
schema = ToolCall.model_json_schema()
```

**Rust/serde 示例**：

```rust
use serde::{Deserialize, Serialize};

#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct ToolCall {
    pub tool_name: ToolName,
    pub command: String,
    #[serde(default = "default_timeout")]
    pub timeout: u32,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum ToolName {
    Bash,
    Read,
    Write,
}

fn default_timeout() -> u32 { 30 }
```

---

### 七、常见陷阱

#### 陷阱 1：信任 LLM 输出格式

```rust
// 错误：直接 unwrap LLM 输出
let args: ToolArgs = serde_json::from_str(&llm_output).unwrap();

// 正确：验证 + 优雅处理
let args: Result<ToolArgs, _> = serde_json::from_str(&llm_output);
match args {
    Ok(args) => { /* 使用 */ }
    Err(e) => {
        tracing::warn!("LLM output invalid: {}", e);
        // 重试 / 修复 / 降级
    }
}
```

#### 陷阱 2：Schema 太宽松

```json
// 错误：没有 enum、没有 required、没有 additionalProperties
{"type": "object", "properties": {"x": {"type": "string"}}}

// 正确：严格约束
{
  "type": "object",
  "properties": {"x": {"type": "string", "minLength": 1}},
  "required": ["x"],
  "additionalProperties": false
}
```

#### 陷阱 3：忘记 additionalProperties: false

```json
// 没有 additionalProperties: false → LLM 可能返回额外字段
{"command": "ls", "extra_field": "surprise!"}

// 加了 additionalProperties: false → 只能返回 Schema 定义的字段
{"command": "ls"}
```

#### 陷阱 4：验证失败后无限重试

```rust
// 危险：无限重试
loop {
    let output = provider.chat(prompt).await?;
    if validator.validate(&output).is_valid() {
        return Ok(output);
    }
    // 可能无限循环！
}

// 正确：限制重试次数
for attempt in 0..3 {
    let output = provider.chat(prompt).await?;
    if validator.validate(&output).is_valid() {
        return Ok(output);
    }
}
Err(anyhow!("Validation failed after 3 attempts"))
```

---

### 八、自测题

1. **Structured Output 和普通 JSON Mode 的区别？**
   - → JSON Mode 保证输出是合法 JSON；Structured Output 保证输出符合指定的 JSON Schema

2. **OpenAI 的约束解码是什么？为什么其他 Provider 没有这个保证？**
   - → 约束解码在每个 token 生成时只保留符合 Schema 的选项，100% 保证。其他 Provider 依赖 prompt 引导 + 后处理

3. **三层验证是什么？**
   - → Provider 保证（约束解码）、Schema 验证（JSON Schema / Pydantic）、业务验证（Agent 逻辑）

4. **为什么 Schema 设计要尽量严格？**
   - → 越严格的 Schema → LLM 可输出的范围越小 → 出错概率越低。enum > 自由文本，required > optional

5. **验证失败的三种处理策略？**
   - → 重试（带错误提示重请求）、修复（自动修非法值）、降级（用默认值）

---

### 九、推荐阅读与资源

| 顺序 | 资源 | 重点 |
|---|---|---|
| 1 | OpenAI "Structured Outputs" 文档 | 约束解码 + JSON Schema 限制 |
| 2 | Anthropic "Structured Outputs" 文档 | Claude 的 JSON 输出控制 |
| 3 | Pydantic 文档 | Python 的类型验证 + Schema 生成 |
| 4 | Zod 文档 | TypeScript 的 Schema 验证 |
| 5 | jsonschema crate 文档 | Rust 的 JSON Schema 验证 |
| 6 | "Constrained Decoding" 论文 | 约束解码的理论基础 |

---

### 十、三句话总结

1. **Structured Output = LLM 输出一定符合 JSON Schema——OpenAI 用约束解码 100% 保证，其他 Provider 高概率但不保证，所以你必须自己加验证层**
2. **三层验证：Provider 保证 + Schema 验证 + 业务验证——缺一层就可能出 bug，验证失败后用重试/修复/降级三种策略处理**
3. **Schema 设计越严格越好——enum 代替自由文本、required 代替 optional、additionalProperties: false 禁止额外字段——严格的 Schema = 更少的解析错误**
