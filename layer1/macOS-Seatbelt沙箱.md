# macOS Seatbelt 沙箱：Agent 开发者的 OS 级隔离指南

### 一、为什么 Agent 必须用 OS 级沙箱？

你的 agent 执行工具时（shell 命令、文件操作、代码运行），LLM 生成的指令可能：

1. **误删系统文件** —— `rm -rf /` 不是段子，真的会发生
2. **读取敏感数据** —— SSH 密钥、环境变量、其他项目代码
3. **建立网络外连** —— 把你的代码传到外部服务器
4. **提权执行** —— 利用 sudo、setuid 二进制做不该做的事

**靠 prompt 说"请不要做坏事"是没用的**——prompt injection 可以绕过任何 prompt 级约束。只有 OS 内核级别的强制隔离，才是可信的安全边界。

> **沙箱是 OS 级，不是 prompt 级。** —— 你的架构文档第一性原理第 3 条

---

### 二、Seatbelt 是什么？

**Seatbelt** 是 macOS 内核级沙箱机制（也称为 App Sandbox），由以下组件构成：

| 组件 | 路径 | 作用 |
|---|---|---|
| 内核扩展 | `/System/Library/Extensions/Sandbox.kext` | 在所有系统调用中插入钩子，根据策略允许/拒绝 |
| 私有框架 | `/System/Library/PrivateFrameworks/AppSandbox.framework` | 用户空间沙箱管理 |
| 守护进程 | `/usr/libexec/sandboxd` | 沙箱策略执行与违规日志 |
| 命令行工具 | `/usr/bin/sandbox-exec` | 用指定策略启动受沙箱保护的进程 |

**工作原理**：
```
Agent 主进程
  └─ sandbox-exec -f profile.sb -- bash -c "危险命令"
       │
       │  内核在每个 syscall 前检查策略
       │  ├── open("/etc/passwd", O_RDONLY) → 策略允许 → 通过
       │  ├── open("/Users/x/.ssh/id_rsa", O_RDONLY) → 策略拒绝 → EPERM
       │  └── connect(外部 IP:443) → 策略拒绝 → EPERM
```

**关键特性**：
- 策略在进程启动时加载，**运行时不可修改**（fail-closed）
- 拒绝由内核强制执行，进程无法绕过
- 默认拒绝（deny default），白名单模式

---

### 三、`sandbox-exec` 命令

#### 3.1 基本用法

```bash
# 用 profile 文件启动受沙箱保护的进程
sandbox-exec -f /path/to/profile.sb /path/to/command

# 用内联 profile 启动
sandbox-exec -p '(version 1)(deny default)(allow file-read* (subpath "/tmp"))' /bin/ls /tmp

# 带变量定义启动（Agent 动态配置的关键）
sandbox-exec -DWORKSPACE=/Users/walker/myproject -f profile.sb -- bash -c "make test"
```

#### 3.2 弃用警告

```bash
$ sandbox-exec
sandbox-exec: sandbox-exec is DEPRECATED. The developers encourage you ...
```

**现实情况**：
- 自 macOS Sierra（2016）被标记为 deprecated
- 但 Apple 自己的系统服务仍在大量使用（`/usr/share/sandbox/`、`/System/Library/Sandbox/Profiles/`）
- Codex CLI（OpenAI）在 2025 年的代码中仍使用 `sandbox-exec` 作为 macOS 沙箱方案
- 短期内不会消失——没有替代的命令行接口

**结论**：deprecated 不等于不能用。对 agent 开发者来说，`sandbox-exec` 仍是 macOS 上最实用的沙箱工具。

---

### 四、SBPL —— 沙箱策略语言

SBPL（Sandbox Profile Language）是 Seatbelt 的配置语言，基于 **Scheme** 的一个子集。

#### 4.1 基本结构

```scheme
(version 1)           ; 必须是第一行，声明版本

(deny default)        ; 默认拒绝所有操作（白名单模式的核心）

; 以下逐条放行需要的操作
(allow file-read*     ; 允许文件读取
  (subpath "/tmp")    ; 路径前缀匹配
  (literal "/etc/resolv.conf")  ; 精确路径匹配
  (regex #"^/usr/share/.*")     ; 正则匹配
)

(allow file-write*    ; 允许文件写入
  (subpath "/tmp/output")
)

(allow network*)      ; 允许所有网络访问（危险！）

(deny network*)       ; 拒绝所有网络访问
```

#### 4.2 操作类型（Action）—— Agent 最常用的

| 操作类型 | 含义 | Agent 场景 |
|---|---|---|
| `file-read*` | 读取文件/目录 | 工具读取项目源码 |
| `file-write*` | 写入文件/目录 | 工具修改项目文件 |
| `file-read-metadata` | 读取文件元信息（stat、ls） | 进程遍历符号链接需要 |
| `process-exec` | 执行二进制 | 工具运行 bash/python/node |
| `process-fork` | fork 子进程 | bash 需要此权限 |
| `network*` | 网络连接 | npm install 需要网络 |
| `network-outbound` | 出站连接 | 限制方向 |
| `network-inbound` | 入站连接 | 一般不需要 |
| `mach-lookup` | Mach IPC 服务查找 | 访问系统服务 |
| `signal` | 信号发送 | 进程间通信 |
| `sysctl-read` | 读取内核参数 | 运行时获取系统信息 |
| `iokit-open` | IOKit 设备访问 | 低级硬件操作 |

#### 4.3 路径匹配方式

```scheme
; 精确匹配
(literal "/usr/bin/python3")

; 前缀匹配（最常用）
(subpath "/Users/walker/project")

; 正则匹配
(regex #"^/private/tmp/agent-.*")

; 变量引用（Agent 动态配置的关键！）
(subpath (param "WORKSPACE"))
; 配合 sandbox-exec -DWORKSPACE=/path 使用
```

#### 4.4 组合条件

```scheme
; require-all：所有条件都满足才允许（AND）
(allow file-write*
  (require-all
    (subpath (param "WORKSPACE"))
    (require-not (subpath (param "WORKSPACE") "/.git"))  ; 排除 .git 目录
  )
)

; require-any：任一条件满足即允许（OR）
(allow file-read*
  (require-any
    (subpath "/usr/lib")
    (subpath "/System/Library")
  )
)

; require-not：排除条件（NOT）
(allow file-write*
  (require-all
    (subpath (param "WORKSPACE"))
    (require-not (literal (param "WORKSPACE") "/.env"))  ; 不能写 .env
  )
)
```

---

### 五、Agent 沙箱 Profile 实战

#### 5.1 最小可运行 Profile

```scheme
; agent_minimal.sb —— 最小可运行的 agent 沙箱
(version 1)

; 默认拒绝一切
(deny default)

; 导入系统基础策略（BSD 基本权限：locale、系统库、基础工具）
(import "/System/Library/Sandbox/Profiles/bsd.sb")

; 允许执行命令
(allow process-exec)
(allow process-fork)

; 允许读取工作区
(allow file-read*
  (subpath (param "WORKSPACE"))
)

; 允许写入工作区
(allow file-write*
  (subpath (param "WORKSPACE"))
)

; 禁止网络（默认）
(deny network*)
```

```bash
# 使用
sandbox-exec -DWORKSPACE=/Users/walker/myproject -f agent_minimal.sb -- bash -c "ls -la"
```

#### 5.2 生产级 Profile（参考 Codex CLI）

Codex CLI 的 `seatbelt_base_policy.sbpl` 是当前最好的生产级参考。核心设计：

```scheme
; seatbelt_base_policy.sbpl —— 参考自 Codex CLI
(version 1)

; 默认拒绝一切
(deny default)

; ===== 进程管理 =====
(allow process-exec)      ; 允许执行命令
(allow process-fork)      ; 允许 fork（bash 需要）
(allow signal (target same-sandbox))  ; 允许同沙箱内信号

; ===== 系统信息 =====
(allow sysctl-read
  (sysctl-name "hw.activecpu")
  (sysctl-name "hw.memsize")
  (sysctl-name "kern.hostname")
  (sysctl-name "kern.osrelease")
  (sysctl-name "kern.ostype")
  (sysctl-name "kern.version")
  (sysctl-name "kern.bootargs")
)

; ===== IOKit =====
(allow iokit-open
  (iokit-registry-entry-class "RootDomainUserClient")
)

; ===== 文件系统：只读 =====
; 系统目录只读
(allow file-read-data
  (subpath "/usr/share")
  (subpath "/usr/lib")
  (subpath "/System/Library")
  (subpath "/etc")
  (subpath "/dev")
  (subpath "/private/etc")
  (subpath "/private/tmp")
)

; 工作区只读（默认）
(allow file-read*
  (subpath (param "WORKSPACE"))
)

; ===== 文件系统：可写（动态生成）=====
; 这部分由 Agent 代码动态生成，关键逻辑：
; 1. 枚举所有可写目录（writable_roots）
; 2. 自动排除 .git 目录为只读
; 3. 支持配置特定子路径为只读

; 示例：工作区可写，但 .git 目录只读
(allow file-write*
  (require-all
    (subpath (param "WORKSPACE"))
    (require-not (subpath (param "WORKSPACE") "/.git"))
  )
)

; ===== 临时目录 =====
(allow file-write*
  (subpath (param "TMPDIR"))
)

; ===== 网络（默认拒绝，可配置开启）=====
; 当 network_access = false 时：
(deny network*)

; 当 network_access = true 时，追加以下策略：
; (allow network-outbound
;   (remote tcp "*:80")
;   (remote tcp "*:443")
; )
```

#### 5.3 网络策略（独立文件）

```scheme
; seatbelt_network_policy.sbpl —— Codex 的网络策略
(version 1)

; 允许出站 TCP 连接到常见端口
(allow network-outbound
  (remote tcp "*:80")
  (remote tcp "*:443")
)

; 允许 DNS 解析
(allow network-outbound
  (remote udp "*:53")
)

; 允许本地回环（用于 MCP 等本地服务）
(allow network-outbound
  (remote tcp "127.0.0.1")
  (remote tcp "localhost")
)

; 其他网络访问仍被拒绝
(deny network*)
```

---

### 六、Agent 中的动态策略生成

Agent 的沙箱策略不能写死——每次执行的工作区不同、权限需求不同。Codex 的做法是**代码动态生成 SBPL**。

#### 6.1 Rust 实现示例（参考 Codex seatbelt.rs）

```rust
use std::path::PathBuf;
use std::process::Command;

/// 沙箱策略配置
struct SandboxPolicy {
    writable_roots: Vec<WritableRoot>,
    network_access: bool,
    exclude_tmpdir: bool,
}

struct WritableRoot {
    root: PathBuf,
    read_only_subpaths: Vec<PathBuf>,  // 如 .git 目录
}

/// 动态生成 sandbox-exec 命令参数
fn create_seatbelt_command_args(
    command: Vec<String>,
    policy: &SandboxPolicy,
    workspace: &Path,
) -> Vec<String> {
    let mut args = vec![];
    
    // 1. 加载基础策略
    args.push("-f".to_string());
    args.push("/path/to/seatbelt_base_policy.sbpl".to_string());
    
    // 2. 定义变量：工作区路径
    let workspace_str = workspace.canonicalize()
        .unwrap_or_else(|_| workspace.to_path_buf())
        .to_string_lossy()
        .to_string();
    args.push(format!("-DWORKSPACE={workspace_str}"));
    
    // 3. 定义变量：临时目录
    if let Ok(tmpdir) = std::env::var("TMPDIR") {
        args.push(format!("-DTMPDIR={tmpdir}"));
    }
    
    // 4. 动态生成可写目录规则
    let mut writable_policies = vec![];
    for (index, wr) in policy.writable_roots.iter().enumerate() {
        let root_param = format!("WRITABLE_ROOT_{index}");
        let canonical = wr.root.canonicalize()
            .unwrap_or_else(|_| wr.root.clone());
        args.push(format!("-D{root_param}={}", canonical.to_string_lossy()));
        
        if wr.read_only_subpaths.is_empty() {
            writable_policies.push(
                format!("(allow file-write* (subpath (param \"{root_param}\")))")
            );
        } else {
            // 有排除的只读子路径（如 .git）
            let mut parts = vec![
                format!("(subpath (param \"{root_param}\"))")
            ];
            for (si, ro) in wr.read_only_subpaths.iter().enumerate() {
                let ro_param = format!("{root_param}_RO_{si}");
                let ro_canonical = ro.canonicalize()
                    .unwrap_or_else(|_| ro.clone());
                args.push(format!("-D{ro_param}={}", ro_canonical.to_string_lossy()));
                parts.push(format!("(require-not (subpath (param \"{ro_param}\")))"));
            }
            writable_policies.push(
                format!("(allow file-write* (require-all {}))", parts.join(" "))
            );
        }
    }
    
    // 5. 追加动态规则
    for p in &writable_policies {
        args.push("-p".to_string());
        args.push(p.clone());
    }
    
    // 6. 网络策略
    if !policy.network_access {
        args.push("-p".to_string());
        args.push("(deny network*)".to_string());
    } else {
        args.push("-f".to_string());
        args.push("/path/to/seatbelt_network_policy.sbpl".to_string());
    }
    
    // 7. 命令分隔符
    args.push("--".to_string());
    
    // 8. 实际要执行的命令
    args.extend(command);
    
    args
}

/// 在沙箱中启动命令
pub async fn spawn_under_seatbelt(
    command: Vec<String>,
    cwd: PathBuf,
    policy: &SandboxPolicy,
    workspace: &Path,
) -> std::io::Result<std::process::Child> {
    let args = create_seatbelt_command_args(command, policy, workspace);
    
    Command::new("/usr/bin/sandbox-exec")
        .args(&args)
        .current_dir(cwd)
        .env("CODEX_SANDBOX", "seatbelt")  // 标记进程在沙箱中
        .spawn()
}
```

#### 6.2 .git 目录自动保护

Codex 的一个精妙设计：**自动检测工作区是否是 Git 仓库，如果是，将 `.git` 目录设为只读**。

```rust
fn detect_git_repo(workspace: &Path) -> Option<PathBuf> {
    let git_dir = workspace.join(".git");
    if git_dir.exists() {
        Some(git_dir)
    } else {
        None
    }
}

// 在构建 writable_roots 时自动添加
let mut writable_roots = vec![WritableRoot {
    root: workspace.to_path_buf(),
    read_only_subpaths: vec![],
}];

if let Some(git_dir) = detect_git_repo(workspace) {
    writable_roots[0].read_only_subpaths.push(git_dir);
}
```

这保证了即使 LLM 生成了 `rm -rf .git`，沙箱也会拒绝。

---

### 七、调试与排查

#### 7.1 查看沙箱拒绝日志

当沙箱拒绝操作时，内核会记录日志。查看方法：

```bash
# 实时查看沙箱拒绝日志
log show --style syslog --predicate 'eventMessage contains[c] "sandbox"' --last 30s

# 持续监控
log stream --predicate 'eventMessage contains[c] "sandbox"'
```

输出示例：
```
Sandbox: python3(12345) deny(1) file-read-data /Users/walker/.ssh/id_rsa
Sandbox: bash(12346) deny(1) network-outbound 192.168.1.100:443
Sandbox: node(12347) deny(1) file-write-data /etc/hosts
```

#### 7.2 Trace 模式 —— 自动生成策略

当你不确定某个命令需要哪些权限时，可以用 trace 模式自动生成：

```bash
# trace 模式：记录所有需要的权限，而不是拒绝
sandbox-exec -n no-network -p '(version 1)(allow default)(deny network*)' -- python3 script.py

# 或用系统内置的 trace profile
sandbox-exec -n /usr/share/sandbox/trace -p '(version 1)(allow default)' -- python3 script.py
```

然后用日志反推出需要的最小权限集。

#### 7.3 渐进式调试流程

```
1. 先用 (allow default) 运行命令 → 记录所有操作
2. 从日志中提取需要的权限
3. 逐步收紧策略
4. 最终得到最小权限 profile
```

**工具推荐**：[n8henrie 的 sandbox-trace 脚本](https://gist.github.com/n8henrie/eaaa1a25753fadbd7715e85a38b99831)，可以自动逐行移除规则，找到最小权限集。

---

### 八、系统内置 Profile 参考

macOS 自带大量系统级沙箱 profile，是学习 SBPL 语法的最佳参考：

| 路径 | 内容 |
|---|---|
| `/usr/share/sandbox/` | 系统服务沙箱 profile |
| `/System/Library/Sandbox/Profiles/` | 核心系统沙箱 profile |
| `bsd.sb` | BSD 守护进程基础权限 |
| `system.sb` | 系统级基础权限（被 bsd.sb 引入） |
| `application.sb` | App Store 应用默认 profile |
| `nist_hash.sb` | NIST 哈希验证沙箱 |
| `nointernet.sb` | 禁止网络的模板 |

```bash
# 查看系统内置 profile
ls /usr/share/sandbox/
ls /System/Library/Sandbox/Profiles/

# 阅读系统 profile（学习 SBPL 语法的最好方式）
less /System/Library/Sandbox/Profiles/bsd.sb
```

在线参考：[s7ephen/OSX-Sandbox--Seatbelt--Profiles](https://github.com/s7ephen/OSX-Sandbox--Seatbelt--Profiles)

---

### 九、Agent 沙箱安全检查清单

| 检查项 | 要求 | 验证方法 |
|---|---|---|
| 默认拒绝 | Profile 以 `(deny default)` 开头 | 检查 profile 第一行 |
| 工作区隔离 | 只允许访问指定工作区 | `sandbox-exec` 内 `ls /` 应失败 |
| .git 保护 | `.git` 目录只读 | 尝试 `rm -rf .git`，应被拒绝 |
| 网络控制 | 默认禁止网络，按需开启 | `curl google.com` 应失败 |
| 系统目录只读 | `/etc`、`/System` 等只读 | 尝试写入应被拒绝 |
| 敏感文件不可读 | `~/.ssh`、`~/.gnupg` 不可读 | `cat ~/.ssh/id_rsa` 应失败 |
| 环境变量隔离 | 敏感变量不传入子进程 | 检查 `env` 输出 |
| 无逃逸路径 | 不允许加载内核扩展等 | 检查 profile 中无危险 allow |

---

### 十、Agent 集成架构

将 Seatbelt 沙箱集成到 Agent 的完整架构：

```
┌──────────────────────────────────────────────────────────┐
│  Agent 主进程                                             │
│                                                          │
│  ┌─────────────┐     ┌──────────────────────────────┐   │
│  │ RunManager  │────→│ Sandbox Policy Generator      │   │
│  │ (生命周期)   │     │ - 检测 workspace              │   │
│  │             │     │ - 检测 .git                   │   │
│  │             │     │ - 读取 config.toml            │   │
│  │             │     │ - 生成 SBPL + 变量             │   │
│  └─────────────┘     └──────────────┬───────────────┘   │
│                                     │                    │
│  ┌──────────────────────────────────▼─────────────────┐ │
│  │  sandbox-exec -DWORKSPACE=... -f base_policy.sbpl  │ │
│  │      -- bash -c "用户命令"                          │ │
│  │                                                     │ │
│  │  ┌───────────────────────────────────────────┐     │ │
│  │  │  受沙箱保护的子进程                         │     │ │
│  │  │  - 只能读写 workspace（.git 只读）          │     │ │
│  │  │  - 不能访问 ~/.ssh 等                      │     │ │
│  │  │  - 默认无网络                              │     │ │
│  │  │  - 由内核强制执行，不可绕过                  │     │ │
│  │  └───────────────────────────────────────────┘     │ │
│  └─────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────┘
```

**关键设计决策**（对应你的架构文档）：

1. **沙箱是 OS 级，不是 prompt 级** —— 第一性原理第 3 条
2. **Fail-closed** —— 默认拒绝，显式允许
3. **策略不可运行时修改** —— 进程启动后策略固定，防止运行时放宽
4. **Capability snapshot 继承** —— 子 agent 继承父 agent 的权限快照，不是 live 引用

---

### 十一、与其他 OS 沙箱的对比

| 特性 | macOS Seatbelt | Linux Landlock | Windows Job Object |
|---|---|---|---|
| 粒度 | 文件/网络/进程/IPC | 文件系统 | CPU/内存/进程 |
| 默认策略 | deny default | 显式 ruleset | 限制型 |
| 配置语言 | SBPL（Scheme 子集） | Rust/C API | Win32 API |
| 命令行工具 | `sandbox-exec` | 无（需编码） | 无（需编码） |
| 网络控制 | ✅ 原生支持 | ❌ 需配合 cgroup/seccomp | ❌ 需配合防火墙 |
| 动态配置 | ✅ `-D` 变量 | ✅ 运行时 ruleset | ⚠️ 有限 |
| 成熟度 | 生产级（Apple 内部使用） | 内核 5.13+ 可用 | 成熟 |
| 弃用状态 | 标记 deprecated 但仍可用 | 活跃开发 | 活跃 |

---

### 十二、常见陷阱

#### 陷阱 1：`(allow default)` 会导致一切放行

```scheme
; 错误：这等于没有沙箱
(version 1)
(allow default)

; 正确：白名单模式
(version 1)
(deny default)
(allow file-read* (subpath "/tmp"))
```

#### 陷阱 2：忘记允许系统库加载

进程启动时需要读取 `/usr/lib/dyld`（动态链接器）等系统文件。如果不允许，进程连启动都失败：

```scheme
; 必须允许读取系统基础文件
(allow file-read-data
  (subpath "/usr/lib")
  (subpath "/System/Library")
  (literal "/usr/lib/dyld")
  (literal "/")
)

; 或直接 import 系统基础策略
(import "/System/Library/Sandbox/Profiles/bsd.sb")
```

#### 陷阱 3：`/tmp` vs `/private/tmp`

macOS 上 `/tmp` 是 `/private/tmp` 的符号链接。SBPL 中写 `(subpath "/tmp")` 不会匹配 `/private/tmp`：

```scheme
; 错误：可能匹配不到
(allow file-write* (subpath "/tmp"))

; 正确：使用 canonical path
(allow file-write* (subpath "/private/tmp"))

; 更好：使用环境变量
(allow file-write* (subpath (param "TMPDIR")))
```

#### 陷阱 4：正则表达式语法是 `#"..."` 不是 `"..."`

```scheme
; 错误
(regex "^/usr/share/.*")

; 正确
(regex #"^/usr/share/.*")
```

#### 陷阱 5：允许 process-exec 不等于允许读取该二进制

进程需要先读取二进制文件（file-read-data），再执行它（process-exec）。两者都需要放行：

```scheme
(allow process-exec (literal "/usr/bin/python3"))
(allow file-read-data (literal "/usr/bin/python3"))
; 还需要允许读取 python3 加载的所有共享库...
; 所以通常直接 allow process-exec 不限路径
```

---

### 十三、自测题

1. **我能在 macOS 上用 `sandbox-exec` 限制一个进程只能读某目录吗？**
   - → 能。写一个 `(deny default)(allow file-read* (subpath "/path"))` 的 profile

2. **如果沙箱内的进程 fork 了子进程，子进程也受沙箱约束吗？**
   - → 是。沙箱约束继承给所有子进程和孙进程

3. **如何在运行时修改已加载的沙箱策略？**
   - → 不能。策略在进程启动时加载，运行时不可修改。这是 fail-closed 的保证

4. **Codex 为什么自动把 `.git` 设为只读？**
   - → 防止 LLM 生成的命令破坏版本控制历史。这是 blast radius 控制的体现

5. **`(deny default)` 和 `(deny default with no-log)` 的区别？**
   - → `with no-log` 不记录拒绝日志。调试时不要用，生产环境可减少日志噪音

6. **`sandbox-exec` 已被 deprecated，我该用什么替代？**
   - → 目前没有命令行替代。Apple 的 App Sandbox API 只适用于 GUI 应用。`sandbox-exec` 仍是 CLI 工具的唯一选择

---

### 十四、推荐阅读与资源

| 顺序 | 资源 | 重点 |
|---|---|---|
| 1 | Dionysus Blazakis "The Apple Sandbox" (Black Hat 2011) | Seatbelt 内部机制论文，必读 |
| 2 | `/usr/share/sandbox/` 目录下的系统 profile | SBPL 语法的最佳实战参考 |
| 3 | Codex CLI `codex-rs/core/src/seatbelt.rs` | 生产级 Agent 沙箱代码 |
| 4 | Codex CLI `seatbelt_base_policy.sbpl` | 基础策略模板 |
| 5 | reverse.put.as "Apple Sandbox Guide v1.0" | SBPL 操作类型完整列表 |
| 6 | [s7ephen/OSX-Sandbox--Seatbelt--Profiles](https://github.com/s7ephen/OSX-Sandbox--Seatbelt--Profiles) | 系统级 profile 收集 |
| 7 | n8henrie 的 sandbox-trace 脚本 | 调试工具 |

---

> **源码实现对照**：Codex CLI 的完整 macOS Seatbelt 沙箱实现（seatbelt.rs + SBPL 策略文件 + policy_transforms.rs）与 Claude Code 的对比，详见 [源码实现对照文档](../源码实现对照-Claude-Code-vs-Codex.md) 的"3. 沙箱"章节。

---

### 十五、三句话总结

1. **Seatbelt 是 macOS 内核级沙箱，策略由 SBPL 声明，由内核强制执行，进程无法绕过**
2. **Agent 沙箱的核心模式：deny default + 白名单放行 + 动态变量 + .git 只读保护**
3. **sandbox-exec 虽标 deprecated 但仍是 CLI 工具唯一选择，Codex CLI 验证了其生产可用性**
