# Capability-based Security：权限模型基石

### 一、为什么 Agent 必须理解 Capability-based Security？

Agent 有工具访问权限——**权限模型决定了 Agent 能做什么、不能做什么**：

```
String-based Permission（大多数人写的）：
  if tool_name == "bash" {
      if user.has_role("admin") {  // ← 角色检查
          execute(command)
      }
  }

  问题：
  1. 字符串可以伪造——"bash" 谁都能拼
  2. 角色是全局的——admin 能做一切
  3. 权限蔓延——新工具忘了加检查
  4. 无法委托——不能把"只读 bash"传给子 Agent

Capability-based Permission（应该写的）：
  let bash_cap = capability::bash(BashRights::ReadOnly);
  agent.execute(bash_cap, command);

  特性：
  1. 不可伪造——bash_cap 是编译时/运行时对象，不是字符串
  2. 最小权限——只传需要的 capability
  3. 权限只能减少——子 Agent 不能获得比父 Agent 更大的权限
  4. 可委托——把 bash_cap 传给子 Agent
```

**知识体系文档的自测题**：*"我能解释 capability token 为什么不可伪造、和 string-based permission 的区别是什么吗？"*

---

### 二、核心概念

#### 2.1 什么是 Capability？

```
Capability = 不可伪造的权限句柄

一个 capability 同时编码了两件事：
  1. WHAT——你能操作的对象（哪个文件、哪个工具）
  2. HOW——你能进行的操作（读、写、执行）

类比：
  → ACL（Access Control List）= 门上的名牌（谁能进）
  → Capability = 钥匙（拿着就能开，没有就开不了）
```

#### 2.2 Capability 的四条公理

```
1. 不可伪造（Unforgeability）
   → 不能凭空创造一个 capability
   → 只能从已有的 capability 派生
   → 不是字符串，不是整数 ID——是受运行时保护的对象

2. 不可提升（No Escalation）
   → 从一个 capability 只能派生出权限相等或更小的 capability
   → 有"只读" capability → 不能派生出"读写" capability
   → 子 Agent 永远不能比父 Agent 权限更大

3. 可传递（Transferable）
   → Capability 可以传给其他实体
   → 父 Agent 把 capability 传给子 Agent
   → 传递时可以降权

4. 可撤销（Revocable）
   → 授予的 capability 可以被撤销
   → 父 Agent 撤销子 Agent 的 capability
   → 撤销后子 Agent 立刻失去权限
```

---

### 三、ACL vs Capability vs RBAC

#### 3.1 对比表

| 维度 | ACL | RBAC | Capability |
|---|---|---|---|
| **权限绑定** | 绑定在资源上 | 绑定在角色上 | 绑定在句柄上 |
| **检查方式** | 资源侧检查身份 | 角色侧检查权限 | 持有即授权 |
| **可委托** | 困难 | 困难 | 天然支持 |
| **最小权限** | 难实现 | 中等 | 天然实现 |
| **权限蔓延** | 容易 | 容易 | 难（只能减少） |
| **可撤销** | 改 ACL | 改角色 | 撤销句柄 |
| **伪造风险** | 低 | 低 | 极低（不可伪造） |
| **Agent 适用性** | 差 | 中等 | 优秀 |

#### 3.2 为什么 ACL/RBAC 不适合 Agent？

```
ACL 的问题：
  → 资源侧检查身份 → Agent 的"身份"是什么？
  → 动态创建的子 Agent 没有预定义身份
  → 每次新操作都要更新 ACL → 运维噩梦

RBAC 的问题：
  → 角色是全局的 → admin 角色能做一切
  → 新工具忘了加角色检查 → 权限漏洞
  → 子 Agent 继承角色 → 权限蔓延

Capability 的优势：
  → 不需要身份 → 持有即授权
  → 子 Agent 只能获得显式传递的 capability
  → 权限只能减少 → 天然最小权限
  → 新工具 → 新 capability → 没有默认权限
```

---

### 四、Agent 中的 Capability 设计

#### 4.1 Capability 定义

```rust
use std::sync::Arc;

/// 工具权限
#[derive(Clone, Debug)]
pub enum ToolRight {
    Execute,           // 可以执行
    ReadOutput,        // 可以读输出
    WriteInput,        // 可以写输入
}

/// 文件系统权限
#[derive(Clone, Debug)]
pub enum FsRight {
    Read,
    Write,
    Create,
    Delete,
}

/// 网络权限
#[derive(Clone, Debug)]
pub enum NetworkRight {
    Connect,           // 可以发起连接
    Listen,            // 可以监听
}

/// Capability —— 不可伪造的权限句柄
/// 关键：Arc 保证不可伪造（外部无法构造 Arc<Inner>）
#[derive(Clone)]
pub struct Capability {
    inner: Arc<CapabilityInner>,
}

struct CapabilityInner {
    /// 权限来源（用于审计）
    provenance: Provenance,
    /// 工具权限
    tool_rights: Vec<(String, Vec<ToolRight>)>,
    /// 文件系统权限
    fs_rights: Vec<(PathBuf, Vec<FsRight>)>,
    /// 网络权限
    network_rights: Vec<NetworkRight>,
    /// 是否可以派生子 capability
    can_delegate: bool,
}

impl Capability {
    /// 只有 CapabilityManager 能创建新的 capability
    /// → 外部无法凭空构造
    fn new(inner: CapabilityInner) -> Self {
        Self { inner: Arc::new(inner) }
    }

    /// 派生子 capability——权限只能相等或更小
    pub fn derive<F>(&self, restrict: F) -> Option<Capability>
    where
        F: FnOnce(&CapabilityInner) -> Option<CapabilityInner>,
    {
        if !self.inner.can_delegate {
            return None;
        }
        restrict(&self.inner).map(|inner| Capability {
            inner: Arc::new(inner),
        })
    }

    /// 检查是否有某个工具的某个权限
    pub fn has_tool_right(&self, tool_name: &str, right: &ToolRight) -> bool {
        self.inner.tool_rights.iter()
            .any(|(name, rights)| name == tool_name && rights.contains(right))
    }

    /// 检查是否有某个路径的某个权限
    pub fn has_fs_right(&self, path: &Path, right: &FsRight) -> bool {
        self.inner.fs_rights.iter()
            .any(|(allowed_path, rights)| {
                path.starts_with(allowed_path) && rights.contains(right)
            })
    }

    /// 来源（用于审计）
    pub fn provenance(&self) -> &Provenance {
        &self.inner.provenance
    }
}
```

#### 4.2 Capability Manager

```rust
/// Capability 的唯一创建者——保证不可伪造
pub struct CapabilityManager {
    root_capability: Capability,
}

impl CapabilityManager {
    /// 创建根 capability——包含所有权限
    pub fn new(run_id: &str) -> Self {
        let root = Capability::new(CapabilityInner {
            provenance: Provenance::Root { run_id: run_id.to_string() },
            tool_rights: vec![
                ("bash".into(), vec![ToolRight::Execute, ToolRight::ReadOutput, ToolRight::WriteInput]),
                ("read".into(), vec![ToolRight::Execute, ToolRight::ReadOutput]),
                ("write".into(), vec![ToolRight::Execute, ToolRight::ReadOutput]),
            ],
            fs_rights: vec![
                (PathBuf::from("/workspace"), vec![FsRight::Read, FsRight::Write, FsRight::Create]),
            ],
            network_rights: vec![],
            can_delegate: true,
        });

        Self { root_capability: root }
    }

    /// 为子 Agent 创建受限 capability
    pub fn create_subagent_capability(
        &self,
        allowed_tools: &[&str],
        fs_paths: &[&Path],
        provenance: Provenance,
    ) -> Capability {
        let inner = &self.root_capability.inner;

        let tool_rights: Vec<_> = inner.tool_rights.iter()
            .filter(|(name, _)| allowed_tools.contains(&name.as_str()))
            .cloned()
            .collect();

        let fs_rights: Vec<_> = inner.fs_rights.iter()
            .filter(|(path, _)| fs_paths.iter().any(|p| path.starts_with(p)))
            .cloned()
            .collect();

        Capability::new(CapabilityInner {
            provenance,
            tool_rights,
            fs_rights,
            network_rights: vec![],   // 子 Agent 默认无网络权限
            can_delegate: false,       // 子 Agent 不能再派生
        })
    }

    /// 创建只读 capability
    pub fn create_readonly_capability(&self, fs_paths: &[&Path]) -> Capability {
        let inner = &self.root_capability.inner;

        let fs_rights: Vec<_> = inner.fs_rights.iter()
            .filter(|(path, _)| fs_paths.iter().any(|p| path.starts_with(p)))
            .map(|(path, _)| (path.clone(), vec![FsRight::Read]))
            .collect();

        Capability::new(CapabilityInner {
            provenance: Provenance::Derived {
                from: "root".to_string(),
                restriction: "readonly".to_string(),
            },
            tool_rights: vec![
                ("read".into(), vec![ToolRight::Execute, ToolRight::ReadOutput]),
            ],
            fs_rights,
            network_rights: vec![],
            can_delegate: false,
        })
    }
}
```

#### 4.3 工具执行时的 Capability 检查

```rust
/// 带权限检查的工具执行器
pub struct SecureToolExecutor {
    cap_manager: CapabilityManager,
}

impl SecureToolExecutor {
    pub async fn execute(
        &self,
        capability: &Capability,
        tool_call: &ToolCall,
    ) -> Result<ToolOutput, SecurityError> {
        // 1. 检查工具权限
        if !capability.has_tool_right(&tool_call.name, &ToolRight::Execute) {
            return Err(SecurityError::UnauthorizedTool {
                tool: tool_call.name.clone(),
                provenance: capability.provenance().clone(),
            });
        }

        // 2. 根据工具类型检查具体权限
        match tool_call.name.as_str() {
            "bash" => {
                let command = &tool_call.arguments["command"];
                // 检查命令是否涉及文件系统操作
                if involves_path_deletion(command) {
                    if !capability.has_fs_right(
                        &get_target_path(command),
                        &FsRight::Delete,
                    ) {
                        return Err(SecurityError::UnauthorizedFsOp {
                            operation: "delete".into(),
                            provenance: capability.provenance().clone(),
                        });
                    }
                }
            }
            "write" => {
                let path = Path::new(&tool_call.arguments["path"]);
                if !capability.has_fs_right(path, &FsRight::Write) {
                    return Err(SecurityError::UnauthorizedFsOp {
                        operation: "write".into(),
                        provenance: capability.provenance().clone(),
                    });
                }
            }
            _ => {}
        }

        // 3. 执行工具
        let output = tool_call.execute().await?;

        // 4. 审计记录
        audit_log(AuditEvent::ToolExecution {
            tool: tool_call.name.clone(),
            provenance: capability.provenance().clone(),
            result: output.summary(),
        });

        Ok(output)
    }
}
```

---

### 五、Capability 的传递与子 Agent

#### 5.1 权限递减原则

```
父 Agent 的 Capability:
  tools: [bash(RWX), read(R), write(RW)]
  fs: [/workspace(RW), /tmp(RW)]
  network: []

  ↓ 派生给子 Agent

子 Agent 的 Capability:
  tools: [read(R)]           ← 只保留 read
  fs: [/workspace/src(R)]    ← 路径更窄，权限只读
  network: []                ← 无网络
  can_delegate: false        ← 不能再派生

关键：子 Agent 的权限是父 Agent 权限的子集
  → 不能获得父 Agent 没有的权限
  → 不能提升权限
  → 不能再委托
```

#### 5.2 子 Agent 启动时的 Capability 注入

```rust
/// 启动子 Agent 时注入受限 Capability
pub async fn spawn_subagent(
    parent_capability: &Capability,
    task: SubAgentTask,
) -> Result<SubAgentResult> {
    // 根据任务类型创建受限 capability
    let sub_cap = match task {
        SubAgentTask::ReadFiles { paths } => {
            parent_capability.derive(|inner| {
                Some(CapabilityInner {
                    provenance: Provenance::Derived {
                        from: format!("{:?}", inner.provenance),
                        restriction: "subagent-read-only".into(),
                    },
                    tool_rights: vec![
                        ("read".into(), vec![ToolRight::Execute, ToolRight::ReadOutput]),
                    ],
                    fs_rights: paths.iter()
                        .map(|p| (p.clone(), vec![FsRight::Read]))
                        .collect(),
                    network_rights: vec![],
                    can_delegate: false,
                })
            })
        }
        SubAgentTask::ExecuteCommand { allowed_commands } => {
            parent_capability.derive(|inner| {
                Some(CapabilityInner {
                    provenance: Provenance::Derived {
                        from: format!("{:?}", inner.provenance),
                        restriction: "subagent-bash-limited".into(),
                    },
                    tool_rights: vec![
                        ("bash".into(), vec![ToolRight::Execute, ToolRight::ReadOutput]),
                    ],
                    fs_rights: inner.fs_rights.clone(),
                    network_rights: vec![],
                    can_delegate: false,
                })
            })
        }
    };

    let sub_cap = sub_cap.ok_or(SecurityError::CannotDerive)?;

    // 子 Agent 只能使用 sub_cap 授权的操作
    let sub_agent = SubAgent::new(sub_cap, task);
    sub_agent.run().await
}
```

---

### 六、可撤销的 Capability

```rust
/// 可撤销的 Capability
/// 使用 Arc<RwLock<>> 实现——撤销时修改共享状态
pub struct RevocableCapability {
    /// 是否仍然有效
    valid: Arc<RwLock<bool>>,
    /// 内部 capability
    capability: Capability,
}

impl RevocableCapability {
    /// 检查是否仍有效
    pub async fn is_valid(&self) -> bool {
        *self.valid.read().await
    }

    /// 撤销——所有持有此 capability 的实体都立即失效
    pub async fn revoke(&self) {
        *self.valid.write().await = false;
    }
}

/// 带撤销检查的工具执行
impl SecureToolExecutor {
    pub async fn execute_with_revocable(
        &self,
        cap: &RevocableCapability,
        tool_call: &ToolCall,
    ) -> Result<ToolOutput, SecurityError> {
        // 先检查是否被撤销
        if !cap.is_valid().await {
            return Err(SecurityError::CapabilityRevoked);
        }

        // 再检查权限
        self.execute(&cap.capability, tool_call).await
    }
}
```

---

### 七、Capsicum：操作系统级的 Capability

```
Capsicum 是 FreeBSD/Linux 的 capability 模式：

1. cap_enter() → 进入 capability 模式
   → 进程失去对全局命名空间的访问
   → 不能打开新文件（没有路径访问权）
   → 不能创建新 socket
   → 只能使用已有的 file descriptor（capability）

2. 文件描述符 → Capability
   → 打开文件后，fd 包装为 capability
   → capability 可以限制权限（只读、只写等）
   → capability 可以传给子进程（通过 fork/exec 或 UNIX socket）

3. 和 Agent 的关系
   → Agent 的沙箱 = Capsicum 的 capability 模式
   → 工具只能操作 Agent 已有的 capability
   → 不能"越狱"到未授权的资源

4. 与 Layer 1 沙箱的呼应
   → macOS Seatbelt → 类似 ACL（基于规则的访问控制）
   → Linux Landlock → 类似 Capability（基于规则的文件系统 capability）
   → Capsicum → 纯 Capability 模型
```

---

### 八、常见陷阱

#### 陷阱 1：用字符串代替 Capability

```rust
// 错误：字符串可以伪造
let tool_name = "bash";  // 任何人都能拼出这个字符串
if user.can_use(tool_name) { execute() }

// 正确：不可伪造的对象
let bash_cap = cap_manager.get_capability("bash");  // 只有 cap_manager 能创建
bash_cap.execute(command)  // 没有 cap 就无法执行
```

#### 陷阱 2：子 Agent 继承全部权限

```
错误：子 Agent 和父 Agent 共享同一个 capability
  → 子 Agent 能做父 Agent 能做的一切
  → 权限蔓延

正确：子 Agent 获得派生的受限 capability
  → 权限只能减少
  → can_delegate: false → 不能再派生
```

#### 陷阱 3：Capability 不和沙箱配合

```
Capability 是软件层的权限控制
→ LLM 被注入攻击 → 可能绕过软件检查

沙箱是操作系统层的权限控制
→ 即使软件检查被绕过 → 沙箱阻止实际危害

正确：Capability + 沙箱 纵深防御
  → Capability 决定"允许做什么"（白名单）
  → 沙箱确保"只能做允许的事"（强制执行）
```

#### 陷阱 4：忘记审计 Capability 的来源

```
错误：不记录 capability 从哪来
  → 子 Agent 执行了危险操作 → 不知道谁授权的

正确：每个 capability 都有 provenance
  → Provenance::Root { run_id } —— 根权限
  → Provenance::Derived { from, restriction } —— 派生权限
  → 审计日志记录完整的权限链
```

---

### 九、自测题

1. **Capability 和 ACL 的本质区别？**
   - → ACL 绑定在资源上（谁能访问 X），Capability 绑定在句柄上（持有即授权）。Capability 可传递、可委托、天然最小权限

2. **Capability 的四条公理？**
   - → 不可伪造、不可提升（权限只能减少）、可传递、可撤销

3. **为什么用 Arc 保证不可伪造？**
   - → Arc 是受 Rust 运行时保护的引用计数对象，外部无法凭空构造 Arc<CapabilityInner>——只有 CapabilityManager 能创建

4. **子 Agent 的权限为什么必须比父 Agent 小？**
   - → 不可提升公理——从 capability 只能派生出权限相等或更小的 capability。防止权限蔓延

5. **Capability 和沙箱为什么必须配合？**
   - → Capability 是软件层控制，可能被 Prompt Injection 绕过；沙箱是 OS 层强制执行。纵深防御

---

### 十、生产级实现参考

以下内容来自 Claude Code (TypeScript) 和 Codex CLI (Rust) 的真实源码，展示了生产级 Agent 如何实现权限控制。

#### 10.1 Codex CLI：Policy 文件 + SafetyCheck 三态枚举

**关键文件**：`core/src/safety.rs`、`core/src/exec_policy.rs` (1048行)

Codex 的权限模型不是纯 Capability-based，而是一种**Policy-based + 沙箱担保**的混合模型：

```
SafetyCheck 三态枚举（safety.rs）
  AutoApprove { sandbox_type, user_explicitly_approved }
  AskUser
  Reject { reason }

关键设计：AutoApprove 携带 sandbox_type——
  → 如果沙箱可用，权限由沙箱担保
  → 如果沙箱不可用，退回到 AskUser
  → 这体现了"Capability + 沙箱 纵深防御"的实践
```

安全检查流程（assess_patch_safety）：
```
1. 空补丁 → 直接 Reject
2. AskForApproval::UnlessTrusted → 直接 AskUser
3. 写路径是否约束在可写范围内？
   → 是：检查 PermissionProfile
     → Disabled/External → AutoApprove { sandbox_type: None }
     → Default → get_platform_sandbox() 获取沙箱类型
       → 有沙箱 → AutoApprove { sandbox_type }
       → 无沙箱 → Reject 或 AskUser（取决于 policy）
   → 否：Reject 或 AskUser
```

ExecPolicy（exec_policy.rs 1048行）核心机制：
```
BANNED_PREFIX_SUGGESTIONS：硬编码危险命令前缀列表
  → python -c, bash -lc, sudo, node -e, perl -e, ruby -e 等
  → 这些前缀不会被建议为 allow 规则

AskForApproval 五级枚举：
  Never          → 从不提示（危险命令自动 Forbidden）
  OnFailure      → 失败时提示
  OnRequest      → 按需提示
  UnlessTrusted  → 未信任时提示
  Granular(config) → 细粒度控制（sandbox_approval / rules 独立）

Decision 三态：
  Allow   → 允许执行（可能跳过沙箱）
  Prompt  → 需要用户审批
  Forbidden → 拒绝执行

Policy 文件系统：
  .codex/rules/default.rules
  → Starlark 语法的策略文件
  → 支持 prefix rule（命令前缀匹配）和 network rule
  → 多层 ConfigLayerStack 合并
```

子 Agent 策略继承（child_uses_parent_exec_policy）：
```
检查条件：
  → config_folders 相同
  → ignore_user_and_project_exec_policy_rules 相同
  → requirements.exec_policy 相同
→ 相同 → 子 Agent 继承父 Agent 的 exec_policy
→ 不同 → 子 Agent 使用自己的 exec_policy
→ 体现"权限只减不增"原则：子 Agent 不能通过配置获得更大的权限
```

#### 10.2 Claude Code：ToolPermissionContext + Classifier 自动判断

**关键文件**：`src/hooks/useCanUseTool.tsx` (39.3KB)、`src/utils/permissions/`

Claude Code 的权限模型是**应用层 Classifier + 多模式审批**：

```
工具权限流程（useCanUseTool）：
  1. hasPermissionsToUseTool() → PermissionDecision
     → behavior: "allow" | "deny" | "ask"

  2. allow → 直接执行
     → 如果 classifier 决定允许，设置 YoloClassifierApproval

  3. deny → 拒绝 + 记录 autoModeDenials
     → 通知用户工具被 auto mode 拒绝

  4. ask → 三种审批路径：
     a. handleCoordinatorPermission（协调者模式）
        → Swarm 协调者集中审批
     b. handleSwarmWorkerPermission（Swarm 工作者）
        → 工作者权限轮询
     c. handleInteractivePermission（交互式用户确认）
        → 弹出确认对话框

bashPermissions：
  → consumeSpeculativeClassifierCheck / peekSpeculativeClassifierCheck
  → 预判 bash 命令是否需要审批
  → 减少不必要的用户中断

BypassPermissionsMode：
  → 可被远程配置禁用（安全开关）
  → awaitAutomatedChecksBeforeDialog：先检查再弹框
```

#### 10.3 对照与启示

| 维度 | Codex | Claude Code |
|---|---|---|
| 权限模型 | Policy 文件 + Decision 枚举 | Classifier + PermissionDecision |
| 沙箱集成 | **深度**（SafetyCheck 携带 sandbox_type） | 间接（沙箱在执行层） |
| 自动审批 | 沙箱担保 + Policy 规则 | Classifier 预判 + auto-mode |
| 危险命令 | BANNED_PREFIX 硬编码 + 启发式 | Classifier + bashPermissions |
| 子 Agent 继承 | exec_policy 继承检查 | handleSwarmWorkerPermission |
| 审批粒度 | Granular（sandbox/rules 独立） | allow/deny/ask 三态 |

**关键启示**：
1. **纯 Capability-based 模型在生产中很少见**——Codex 用 Policy + 沙箱担保混合，Claude Code 用 Classifier + 多模式审批
2. **沙箱是 Capability 的强制执行层**——Codex 的 SafetyCheck 携带 sandbox_type，体现"软件层 Capability + OS 层沙箱"的纵深防御
3. **BANNED_PREFIX 启发式是实用的 Capability 近似**——不是编译时不可伪造的对象，而是运行时的硬编码列表 + Policy 规则，在工程上更务实
4. **子 Agent 权限继承必须显式检查**——Codex 的 child_uses_parent_exec_policy 和 Claude Code 的 handleSwarmWorkerPermission 都确保子 Agent 不超越父 Agent 权限

> 完整对照见 [源码实现对照文档](../reference/源码实现对照-Claude-Code-vs-Codex.md)

---

### 十一、推荐阅读与资源

| 顺序 | 资源 | 重点 |
|---|---|---|
| 1 | Henry Levy《Capability-Based Computer Systems》 | Capability 模型的源头 |
| 2 | "Capability Myths Demolished" 论文 | ACL ≠ Capability 的关键区别 |
| 3 | Mark Miller "Robust Composition" | Object Capability 的理论基础 |
| 4 | Capsicum 论文/文档 | OS 级 Capability 实现 |
| 5 | WASI 0.3 capability model | WebAssembly 的 Capability 设计 |
| 6 | Singularity/Midori OS | 用 Capability 替代特权级的操作系统 |

---

### 十二、三句话总结

1. **Capability = 不可伪造的权限句柄——不是字符串、不是 ID，是受运行时保护的对象，持有即授权，没有就没有**
2. **四条公理：不可伪造、不可提升（子 Agent 权限只能减少）、可传递、可撤销——这是 Agent 权限模型的数学基础**
3. **Capability 是软件层，沙箱是 OS 层——两者配合才是纵深防御——Capability 决定"允许做什么"，沙箱确保"只能做允许的事"**
