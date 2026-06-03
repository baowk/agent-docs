# Hook 系统：外部扩展

### 一、为什么 Agent 必须理解 Hook 系统？

Agent 的核心循环是 **LLM → Tool Call → Execute → Result → LLM**——但有些逻辑**不应该由 LLM 决定，而应该在 LLM 之外强制执行**：

```
LLM 能做的：
  → 决定调用哪个工具
  → 决定传什么参数
  → 决定下一步做什么

LLM 不应该做的（但 Prompt 无法保证）：
  → 拒绝执行危险命令（LLM 可能被注入攻击）
  → 在工具执行前验证参数（LLM 可能幻觉参数）
  → 在工具执行后检查结果（LLM 可能忽略错误）
  → 记录审计日志（LLM 可能跳过）
  → 通知外部系统（LLM 不知道外部系统存在）

Hook = 在 LLM 的决策和工具的执行之间插入"不可绕过的检查点"
```

**AWS 的观点**：*"Tool bypass behavior: the agent confirms success without calling mandatory validation tools. The root cause is architectural: prompts are text, not code."*

---

### 二、Hook 的生命周期

#### 2.1 Hook 事件分类

```
会话级（一次会话触发一次）：
  SessionStart    → 会话开始
  SessionEnd      → 会话结束

Turn 级（每轮触发一次）：
  UserPromptSubmit  → 用户提交 prompt 前
  Stop              → Agent 完成响应
  StopFailure       → Agent 因错误停止

工具级（每次工具调用触发）：
  PreToolUse          → 工具执行前（可阻止）
  PostToolUse         → 工具执行成功后
  PostToolUseFailure  → 工具执行失败后
  PostToolBatch       → 一批并行工具调用完成后

子 Agent 级：
  SubagentStart   → 子 Agent 启动
  SubagentStop    → 子 Agent 结束

压缩级：
  PreCompact      → context 压缩前
  PostCompact     → context 压缩后

其他：
  FileChanged     → 文件变化
  Notification    → 通知
```

#### 2.2 Hook 的执行流

```
Agent 循环中 Hook 的位置：

  LLM 决策 → [PreToolUse Hook] → 工具执行 → [PostToolUse Hook] → 结果返回 LLM
                ↑ 可阻止                  ↑ 可修改/记录

  用户输入 → [UserPromptSubmit Hook] → LLM 处理
                ↑ 可修改/阻止

  Agent 完成 → [Stop Hook] → 结束
                ↑ 可阻止（强制继续）

  Context 满了 → [PreCompact Hook] → 压缩 → [PostCompact Hook]
                    ↑ 可注入额外信息
```

---

### 三、Fail-Closed 设计

#### 3.1 什么是 Fail-Closed？

```
Fail-Closed = 任何不确定情况都拒绝，而不是放行

对比：
  Fail-Open：Hook 出错 → 放行（默认允许）
  Fail-Closed：Hook 出错 → 阻止（默认拒绝）

为什么必须 Fail-Closed？

  场景 1：Hook 进程崩溃
    → Fail-Open：危险命令执行了 → 灾难
    → Fail-Closed：危险命令被阻止 → 安全

  场景 2：Hook 网络超时
    → Fail-Open：未验证的操作执行了 → 安全漏洞
    → Fail-Closed：未验证的操作被阻止 → 安全

  场景 3：Hook 配置错误
    → Fail-Open：缺失的检查被跳过 → 漏洞
    → Fail-Closed：缺失的检查阻止操作 → 安全但可能误报
```

#### 3.2 退出码语义

```
Hook 的退出码决定行为：

Exit 0：放行
  → 工具正常执行
  → Agent 正常继续

Exit 2：阻止
  → PreToolUse：工具调用被阻止
  → Stop：Agent 被强制继续工作
  → Agent 收到 "blocked by hook" 的反馈

非 0 非 2：错误
  → Fail-Closed：等同于 Exit 2（阻止）
  → Fail-Open：等同于 Exit 0（放行）
  → Agent 必须用 Fail-Closed！
```

#### 3.3 Rust 实现

```rust
/// Hook 执行结果
#[derive(Clone, Debug)]
pub enum HookDecision {
    /// 放行
    Allow,
    /// 阻止（带原因）
    Deny(String),
    /// 修改（替换参数）
    Modify(serde_json::Value),
}

/// Hook 执行器——Fail-Closed
pub struct HookExecutor {
    hooks: Vec<Hook>,
}

impl HookExecutor {
    /// 执行 PreToolUse Hook——Fail-Closed
    pub async fn execute_pre_tool_use(
        &self,
        tool_name: &str,
        tool_input: &serde_json::Value,
    ) -> HookDecision {
        for hook in &self.hooks {
            // 匹配检查
            if !hook.matches(tool_name) {
                continue;
            }

            match hook.execute(tool_input).await {
                Ok(decision) => {
                    match decision {
                        HookDecision::Deny(reason) => return HookDecision::Deny(reason),
                        HookDecision::Modify(new_input) => return HookDecision::Modify(new_input),
                        HookDecision::Allow => continue,
                    }
                }
                Err(e) => {
                    // Fail-Closed：Hook 出错 = 阻止
                    tracing::error!("Hook {} failed: {}. Denying (fail-closed).", hook.name, e);
                    return HookDecision::Deny(format!(
                        "Hook '{}' failed. Fail-closed: denying. Error: {}",
                        hook.name, e
                    ));
                }
            }
        }

        // 所有 Hook 都放行
        HookDecision::Allow
    }

    /// 执行 PostToolUse Hook
    pub async fn execute_post_tool_use(
        &self,
        tool_name: &str,
        tool_input: &serde_json::Value,
        tool_output: &ToolOutput,
    ) {
        for hook in &self.hooks {
            if !hook.matches(tool_name) {
                continue;
            }

            match hook.execute_post(tool_input, tool_output).await {
                Ok(action) => {
                    // 记录审计、通知外部系统等
                    if let Some(audit) = action.audit_record {
                        audit_log(audit);
                    }
                    if let Some(notification) = action.notification {
                        send_notification(notification).await;
                    }
                }
                Err(e) => {
                    // Post hook 失败不影响工具结果，但记录错误
                    tracing::warn!("Post-hook {} failed: {}", hook.name, e);
                }
            }
        }
    }
}
```

---

### 四、Hook 的类型

#### 4.1 Command Hook

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "/path/to/block-rm.sh",
            "args": []
          }
        ]
      }
    ]
  }
}
```

```
Command Hook：
  → 执行 shell 命令
  → JSON 输入通过 stdin
  → JSON 输出通过 stdout
  → 退出码决定放行/阻止
  → 最灵活，可以执行任何逻辑

适用：参数验证、危险操作阻止、自定义审批
```

#### 4.2 HTTP Hook

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "http",
            "url": "https://policy-server.internal/validate"
          }
        ]
      }
    ]
  }
}
```

```
HTTP Hook：
  → 发送 HTTP POST 请求
  → JSON 输入作为 request body
  → JSON 输出作为 response body
  → HTTP 状态码决定放行/阻止

适用：集中式策略服务器、企业级审批、远程策略执行
```

#### 4.3 Prompt Hook

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Check if this bash command is safe. Command: {{tool_input.command}}"
          }
        ]
      }
    ]
  }
}
```

```
Prompt Hook：
  → 用 LLM 判断是否放行
  → 输入作为 prompt 的一部分
  → LLM 的输出决定放行/阻止

适用：复杂的安全判断、上下文相关的策略
注意：比 command/http 慢（多一次 LLM 调用）
```

---

### 五、紧急绕过

#### 5.1 为什么需要紧急绕过？

```
Fail-Closed 很安全，但有时会误报：

  → Hook 阻止了合法的 rm 命令（删除临时文件）
  → Hook 因为网络问题无法连接策略服务器
  → Hook 的规则太严格（开发环境不需要）

如果没有任何绕过机制 → 用户被锁死
```

#### 5.2 绕过的设计原则

```
原则 1：绕过不是默认——必须显式请求
  → 正常流程：Hook 执行 → 放行/阻止
  → 绕过流程：用户显式确认 → 跳过 Hook

原则 2：绕过必须有审计记录
  → 谁绕过的
  → 什么时候绕过的
  → 绕过了哪个 Hook
  → 为什么绕过

原则 3：绕过有时效性
  → 一次绕过只对当前操作有效
  → 不创建持久的绕过规则
  → 下次同样的操作仍然需要绕过

原则 4：有些 Hook 不可绕过
  → 安全关键操作（删除生产数据）
  → 合规要求的检查（审计日志）
  → 这些 Hook 标记为 mandatory: true
```

#### 5.3 Rust 实现

```rust
/// Hook 配置
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct HookConfig {
    pub name: String,
    pub matcher: String,
    pub hook_type: HookType,
    /// 是否可以绕过
    pub bypassable: bool,
    /// 绕过需要审批
    pub bypass_requires_approval: bool,
}

/// 绕过请求
#[derive(Clone, Debug, Serialize, Deserialize)]
pub struct BypassRequest {
    pub hook_name: String,
    pub reason: String,
    pub requested_by: String,
    pub tool_name: String,
    pub tool_input: serde_json::Value,
}

/// 绕过处理
impl HookExecutor {
    pub async fn request_bypass(
        &self,
        request: BypassRequest,
    ) -> Result<BypassDecision> {
        // 1. 检查 Hook 是否允许绕过
        let hook = self.hooks.iter()
            .find(|h| h.name == request.hook_name)
            .ok_or(anyhow!("Hook not found"))?;

        if !hook.config.bypassable {
            return Ok(BypassDecision::Denied {
                reason: "This hook is mandatory and cannot be bypassed".to_string(),
            });
        }

        // 2. 记录审计
        audit_log(AuditEvent::BypassRequested {
            hook: request.hook_name.clone(),
            reason: request.reason.clone(),
            requested_by: request.requested_by.clone(),
        });

        // 3. 如果需要审批，请求审批
        if hook.config.bypass_requires_approval {
            let approved = request_approval(&request).await?;
            if !approved {
                return Ok(BypassDecision::Denied {
                    reason: "Bypass approval denied".to_string(),
                });
            }
        }

        // 4. 批准绕过
        audit_log(AuditEvent::BypassGranted {
            hook: request.hook_name,
            reason: request.reason,
            requested_by: request.requested_by,
        });

        Ok(BypassDecision::Granted {
            expires_after: Some(Duration::from_secs(60)),  // 60 秒后失效
        })
    }
}

pub enum BypassDecision {
    Granted { expires_after: Option<Duration> },
    Denied { reason: String },
}
```

---

### 六、生产级 Hook 示例

#### 6.1 危险命令阻止

```bash
#!/bin/bash
# .claude/hooks/block-dangerous-commands.sh
COMMAND=$(jq -r '.tool_input.command')

# 阻止 rm -rf
if echo "$COMMAND" | grep -q 'rm -rf'; then
  jq -n '{
    hookSpecificOutput: {
      hookEventName: "PreToolUse",
      permissionDecision: "deny",
      permissionDecisionReason: "Destructive rm -rf command blocked"
    }
  }'
  exit 0
fi

# 阻止 curl | bash
if echo "$COMMAND" | grep -qE 'curl.*\|.*bash'; then
  jq -n '{
    hookSpecificOutput: {
      hookEventName: "PreToolUse",
      permissionDecision: "deny",
      permissionDecisionReason: "Remote code execution pattern blocked"
    }
  }'
  exit 0
fi

# 放行
exit 0
```

#### 6.2 审计日志

```bash
#!/bin/bash
# .claude/hooks/audit-log.sh
TOOL_NAME=$(jq -r '.tool_name')
TOOL_INPUT=$(jq -r '.tool_input')

# 写入审计日志（PostToolUse）
echo "$(date -Iseconds) | $TOOL_NAME | $TOOL_INPUT" >> /var/log/agent/audit.log

exit 0
```

#### 6.3 自动格式化

```bash
#!/bin/bash
# .claude/hooks/auto-format.sh
FILE_PATH=$(jq -r '.tool_input.file_path')

# PostToolUse：写文件后自动格式化
if [[ "$FILE_PATH" == *.rs ]]; then
  rustfmt "$FILE_PATH" 2>/dev/null
elif [[ "$FILE_PATH" == *.py ]]; then
  black "$FILE_PATH" 2>/dev/null
fi

exit 0
```

---

### 七、常见陷阱

#### 陷阱 1：Hook 不是安全边界

```
Hook 是软件层的检查 → 可能被绕过（修改配置、删除 Hook 文件）

安全边界 = Hook + 沙箱
  → Hook：阻止 LLM 主动执行危险操作
  → 沙箱：即使 Hook 被绕过，OS 层仍然限制

不要只依赖 Hook——Hook 是第一道防线，沙箱是最后一道
```

#### 陷阱 2：Hook 阻止后不告诉 LLM 为什么

```
错误：Hook 返回 "denied" 但没有原因
  → LLM 不知道为什么被阻止 → 可能重试同样的操作 → 循环

正确：Hook 返回 "denied" + 原因 + 建议
  → "rm -rf 被阻止。如果需要清理临时文件，用 rm（不带 -rf）或删除特定文件"
  → LLM 可以调整策略
```

#### 陷阱 3：Post Hook 影响工具执行

```
错误：PostToolUse Hook 修改了工具的返回值
  → LLM 看到被篡改的结果 → 可能做出错误决策

正确：PostToolUse Hook 只做"旁路"操作
  → 审计记录
  → 通知外部系统
  → 自动格式化（不影响返回值）
  → 不修改工具输出本身
```

#### 陷阱 4：所有 Hook 都可绕过

```
错误：所有 Hook 的 bypassable = true
  → Prompt Injection 诱导用户绕过安全 Hook → 等于没有 Hook

正确：安全关键 Hook 标记为 bypassable = false
  → 审计日志 Hook → 不可绕过
  → 危险命令阻止 → 可以绕过（带审批+审计）
  → 格式化 Hook → 默认放行
```

---

### 八、自测题

1. **Hook 和 Prompt 指令的区别？**
   - → Prompt 指令是文本（LLM 可能不听），Hook 是代码（LLM 无法绕过）。Hook 在 LLM 决策和工具执行之间强制插入

2. **Fail-Closed 是什么？为什么必须用？**
   - → Hook 出错时默认阻止（而不是放行）。因为出错意味着不确定，不确定就应该拒绝

3. **三种 Hook 类型的适用场景？**
   - → Command（参数验证、危险操作阻止）、HTTP（集中式策略服务器）、Prompt（复杂安全判断，但有额外 LLM 成本）

4. **紧急绕过的四条设计原则？**
   - → 绕过不是默认（显式请求）、必须有审计记录、有时效性（一次性）、有些 Hook 不可绕过

5. **为什么 Hook 不能替代沙箱？**
   - → Hook 是软件层检查，可能被绕过（修改配置、删除文件）；沙箱是 OS 层强制，即使 Hook 被绕过也安全

---

### 九、推荐阅读与资源

| 顺序 | 资源 | 重点 |
|---|---|---|
| 1 | Claude Code Hooks 官方文档 | 生命周期事件 + 配置格式 |
| 2 | AWS "AI Agent Guardrails" | Prompt 不是代码的根因分析 |
| 3 | Strands Agents SDK Hooks | Hook 的通用设计模式 |
| 4 | Codex CLI harness 架构 | 生产级 Hook 系统 |
| 5 | arXiv "Building AI Coding Agents" | Scaffolding + Harness 设计 |
| 6 | Layer 4 Prompt Injection 防御 | Hook 作为防御层 |
| 7 | 源码实现对照文档 | Claude Code 25+ Hook 事件、Codex 10 事件 + PreCompact/PostCompact |

---

### 十、生产级实现参考

| Agent | Hook 事件数 | 关键实现文件 |
|---|---|---|
| **Codex** (Rust) | 10 事件 | `codex-rs/hooks/src/lib.rs` + `core/src/hook_runtime.rs` (31.3KB) |
| **Claude Code** (TS) | 25+ 事件 | `claude-code-src/src/hooks/` (85 items) |

**Codex 的 Hook 集成方式**：
```
hook_runtime.rs (31.3KB) 核心：
  PreToolUseHookResult: Continue { updated_input } / Blocked(reason)
  → Hook 可以修改工具输入（不仅是放行/阻止）
  → Hook 可以注入额外上下文到 Agent 的 context
  → PreCompact/PostCompact Hook 控制压缩流程
  → SubagentStart/Stop Hook 追踪子 Agent 生命周期
```

**Claude Code 的 Hook 三种类型**：
```
command — Shell 命令（stdin JSON → stdout JSON）
http — HTTP POST 端点（request body → response body）
prompt — LLM 判断（额外一次 LLM 调用）

退出码语义：
  0 → 放行
  2 → 阻止 (PreToolUse) 或强制继续 (Stop)
  其他 → 错误
```

> 完整对照见 [源码实现对照文档](../reference/源码实现对照-Claude-Code-vs-Codex.md)

---

### 十一、三句话总结

1. **Hook = 在 LLM 决策和工具执行之间强制插入不可绕过的检查点——Prompt 是文本（LLM 可能不听），Hook 是代码（LLM 无法绕过）**
2. **Fail-Closed 是 Hook 的铁律——任何不确定情况都拒绝而不是放行，Hook 出错 = 阻止，网络超时 = 阻止，配置缺失 = 阻止**
3. **Hook 是第一道防线，沙箱是最后一道——Hook 阻止 LLM 主动做危险操作，沙箱确保即使 Hook 被绕过也不会有实际危害——两者配合才是纵深防御**
