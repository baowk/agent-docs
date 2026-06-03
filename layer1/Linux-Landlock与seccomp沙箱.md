# Linux Landlock + seccomp 沙箱：Agent 开发者的内核级隔离指南

### 一、为什么 Agent 需要 Linux 沙箱？

在 Linux 上，agent 执行工具时面临与 macOS 相同的威胁：

1. **LLM 生成的命令可能破坏系统** —— `rm -rf /`、覆盖 `/etc/passwd`
2. **读取敏感数据** —— SSH 密钥、环境变量、其他项目源码
3. **网络外连** —— 把代码/数据发送到攻击者控制的服务器
4. **利用 SUID 二进制提权** —— 通过 `sudo`、`pkexec` 等获取更高权限

Linux 提供了两层互补的沙箱原语：

| 原语 | 粒度 | 作用 | 需要特权 |
|---|---|---|---|
| **Landlock** | 文件系统路径 + TCP 端口 | 限制可读/可写/可执行的路径，限制可连接的端口 | 不需要 root |
| **seccomp-bpf** | 系统调用 | 限制进程可使用的系统调用集合 | 不需要 root |

**两者组合使用**：Landlock 管"能访问哪些资源"，seccomp 管"能用哪些系统调用"。

> 与 macOS Seatbelt 类似，这两者都是**内核级强制执行**，进程无法绕过。

---

### 二、Landlock 详解

#### 2.1 Landlock 是什么？

Landlock 是 Linux 内核自 5.13 起内置的**非特权访问控制**机制（LSM——Linux Security Module）。

**核心特性**：
- **非特权**：任何进程都可以对自己施加限制，不需要 root
- **单向**：限制只能增加，不能减少（一旦生效，无法放宽）
- **继承**：限制自动传递给所有子进程和孙进程
- **可组合**：多个 ruleset 叠加，取最严格的那个

**架构**：
```
┌──────────────────────────────────────────────────────────┐
│  用户空间                                                  │
│                                                          │
│  1. 创建 ruleset（声明要控制哪些 access rights）            │
│  2. 添加规则（允许访问 /workspace，拒绝其他）               │
│  3. prctl(PR_SET_NO_NEW_PRIVS, 1)  ← 防止提权             │
│  4. landlock_restrict_self()  ← 约束生效                  │
│  5. 执行工具命令                                           │
│                                                          │
├──────────────────────────────────────────────────────────┤
│  内核空间                                                  │
│                                                          │
│  Landlock LSM 在每个相关 syscall 前检查规则：               │
│  ├── open("/workspace/src/main.rs") → 规则允许 → 通过      │
│  ├── open("/etc/shadow") → 无匹配规则 → 拒绝 (EACCES)     │
│  └── connect(恶意IP:443) → 端口不在白名单 → 拒绝 (EACCES)  │
└──────────────────────────────────────────────────────────┘
```

#### 2.2 Landlock ABI 版本

Landlock 通过 ABI 版本控制功能可用性，**写代码时必须处理版本兼容**：

| ABI 版本 | 内核版本 | 新增功能 |
|---|---|---|
| V1 | 5.13 | 基础文件系统访问控制 |
| V2 | 5.19 | 文件重命名/链接跨目录（`REFER`） |
| V3 | 6.2 | 文件截断（`TRUNCATE`） |
| V4 | 6.7 | TCP 端口绑定/连接 |
| V5 | 6.9 | ioctl 设备限制 |
| V6 | 6.10 | Unix socket / signal 作用域 |
| V7 | 6.12 | 审计日志控制 |
| V8 | 6.13 | 多线程同步强制（`TSYNC`） |
| V9 | 6.14+ | Unix socket 解析控制 |

**关键原则**：运行时检测 ABI 版本，只使用当前内核支持的功能。高版本内核上获得更强保护，低版本上优雅降级。

#### 2.3 文件系统访问权限（AccessFs）

Landlock 将文件系统操作细分为以下权限位（白名单模式——未声明的操作默认拒绝）：

| 权限 | 含义 | Agent 场景 |
|---|---|---|
| `EXECUTE` | 执行文件 | 允许执行 bash/python/node |
| `WRITE_FILE` | 写入文件 | 允许修改项目源码 |
| `READ_FILE` | 读取文件 | 允许读取项目文件 |
| `READ_DIR` | 读取目录 | 允许 ls/find 遍历 |
| `REMOVE_DIR` | 删除目录 | 一般不允许 |
| `REMOVE_FILE` | 删除文件 | 一般不允许（或仅限工作区） |
| `MAKE_DIR` | 创建目录 | 允许在工作区创建目录 |
| `MAKE_REG` | 创建普通文件 | 允许在工作区创建文件 |
| `MAKE_SYM` | 创建符号链接 | 按需 |
| `REFER` | 跨目录重命名/链接 | ABI v2+，按需 |
| `TRUNCATE` | 截断文件 | ABI v3+，按需 |
| `IOCTL_DEV` | 设备 ioctl | ABI v5+，一般不允许 |

**快捷组合**（rust-landlock crate 提供）：
```rust
use landlock::AccessFs;

AccessFs::from_all(abi)           // 所有权限（用于 handled_access）
AccessFs::from_read(abi)          // 所有读权限
AccessFs::from_write(abi)         // 所有写权限
```

#### 2.4 网络访问权限（AccessNet）

自 ABI v4 起，Landlock 支持 TCP 端口级控制：

| 权限 | 含义 | Agent 场景 |
|---|---|---|
| `CONNECT_TCP` | 发起 TCP 连接 | 允许连接 443（HTTPS） |
| `BIND_TCP` | 监听 TCP 端口 | 一般不允许 |

**限制**：Landlock 只能控制端口，不能控制目标 IP。如需 IP/HTTP 级控制，需配合 seccomp user notification 或网络命名空间。

#### 2.5 Rust 实现：rust-landlock crate

```rust
use landlock::*;
use std::path::Path;

/// 在 Landlock 沙箱中运行
fn setup_landlock_sandbox(
    workspace: &Path,
    writable: bool,
    network_ports: &[u16],
) -> Result<(), landlock::RulesetError> {
    // 1. 检测当前内核的 ABI 版本
    let abi = ABI::V4; // 期望最高版本，crate 会自动降级

    // 2. 创建 ruleset：声明要控制哪些权限
    let mut ruleset = Ruleset::new()
        .handle_access(AccessFs::from_all(abi))?;  // 控制所有文件系统操作

    // 如果内核支持网络控制（ABI v4+），也加入
    if abi >= ABI::V4 {
        ruleset = ruleset.handle_access(AccessNet::from_all(abi))?;
    }

    let mut ruleset = ruleset.create()?;

    // 3. 添加规则：工作区可读
    let read_access = AccessFs::from_read(abi);
    ruleset = ruleset.add_rule(
        PathBeneath::new(workspace, read_access)
    )?;

    // 4. 添加规则：工作区可写（如果配置允许）
    if writable {
        let write_access = AccessFs::from_write(abi);
        ruleset = ruleset.add_rule(
            PathBeneath::new(workspace, write_access)
        )?;
    }

    // 5. 添加规则：系统目录只读（进程需要加载共享库等）
    let sys_paths = ["/usr", "/lib", "/lib64", "/etc", "/dev", "/proc", "/sys"];
    for path in &sys_paths {
        if Path::new(path).exists() {
            ruleset = ruleset.add_rule(
                PathBeneath::new(Path::new(path), read_access)
            )?;
        }
    }

    // 6. 添加规则：临时目录可写
    if let Ok(tmpdir) = std::env::var("TMPDIR").or_else(|_| std::env::var("XDG_RUNTIME_DIR")) {
        let tmp_path = Path::new(&tmpdir);
        if tmp_path.exists() {
            ruleset = ruleset.add_rule(
                PathBeneath::new(tmp_path, AccessFs::from_all(abi))
            )?;
        }
    }

    // 7. 添加规则：允许连接指定 TCP 端口（ABI v4+）
    if abi >= ABI::V4 {
        for &port in network_ports {
            ruleset = ruleset.add_rule(
                NetPort::new(port, AccessNet::CONNECT_TCP)
            )?;
        }
    }

    // 8. 防止提权
    prctl::set_no_new_privs(true)?;

    // 9. 约束生效！
    let status = ruleset.restrict_self()?;

    match status {
        RulesetStatus::FullyEnforced => {
            // 所有规则都已生效
        }
        RulesetStatus::PartiallyEnforced => {
            // 部分规则因 ABI 版本限制未生效，需记录日志
            log::warn!("Landlock partially enforced (older kernel)");
        }
        RulesetStatus::NotEnforced => {
            // Landlock 不可用（内核太旧或未启用）
            log::warn!("Landlock not enforced (unsupported kernel)");
        }
    }

    Ok(())
}
```

#### 2.6 .git 目录保护

与 macOS Seatbelt 相同，需要保护 `.git` 目录。Landlock 中通过**不添加写规则**来实现：

```rust
// 工作区可读
ruleset = ruleset.add_rule(
    PathBeneath::new(workspace, AccessFs::from_read(abi))
)?;

// 工作区可写，但 .git 目录只读
// 方法：只给具体的工作子目录添加写权限
for entry in std::fs::read_dir(workspace)? {
    let entry = entry?;
    let path = entry.path();
    if path.is_dir() && path.file_name() != Some(std::ffi::OsStr::new(".git")) {
        ruleset = ruleset.add_rule(
            PathBeneath::new(&path, AccessFs::from_write(abi))
        )?;
    }
}
// .git 目录没有写规则 → 默认拒绝写入
```

---

### 三、seccomp-bpf 详解

#### 3.1 seccomp 是什么？

seccomp（SECure COMPuting）是 Linux 内核提供的**系统调用过滤**机制。

**两种模式**：
- **严格模式（STRICT）**：只允许 `read/write/exit/sigreturn` 四个系统调用
- **过滤模式（FILTER/BPF）**：用 BPF 程序自定义过滤规则

Agent 使用的是**过滤模式**——精细控制哪些系统调用被允许。

#### 3.2 seccomp-bpf 工作原理

```
进程发起系统调用
  │
  ▼
内核执行 BPF 过滤程序
  │
  ├── SECCOMP_RET_ALLOW     → 允许执行系统调用
  ├── SECCOMP_RET_ERRNO     → 拒绝，返回 errno（温和）
  ├── SECCOMP_RET_TRAP      → 拒绝，发送 SIGSYS 信号
  ├── SECCOMP_RET_TRACE     → 通知 ptrace 跟踪器
  └── SECCOMP_RET_KILL      → 立即杀死进程（最严厉）
```

**关键特性**：
- BPF 程序只能检查系统调用号和参数值，**不能解引用指针**（防止 TOCTOU 攻击）
- 过滤在系统调用执行前进行
- 一旦安装，只能添加更多限制，不能移除
- 子进程继承所有过滤规则

#### 3.3 seccomp 的前提：no_new_privs

在安装 seccomp 过滤器之前，必须先调用：

```c
prctl(PR_SET_NO_NEW_PRIVS, 1, 0, 0, 0);
```

**`PR_SET_NO_NEW_PRIVS` 的作用**：
- 确保 execve() 执行的 SUID/SGID 程序不会获得更多权限
- 防止子进程通过 sudo/setuid 绕过沙箱
- 一旦设置，不可撤销
- Landlock 同样需要这个前提

#### 3.4 seccomp 与 Landlock 的分工

| 维度 | Landlock | seccomp-bpf |
|---|---|---|
| **控制粒度** | 资源级（路径、端口） | 系统调用级 |
| **表达能力** | "这个路径可以写" | "这个系统调用可以调" |
| **典型用途** | 文件系统隔离、网络端口限制 | 禁止危险系统调用 |
| **举例** | 禁止写 `/etc` | 禁止调用 `mount`、`reboot` |
| **互补关系** | Landlock 管不了 mount/reboot 等操作 | seccomp 管不了"这个路径可不可写" |

#### 3.5 Rust 实现：seccompiler crate

```rust
use seccompiler::{
    BpfMap, SeccompAction, SeccompCmpArgLen, SeccompCmpOp,
    SeccompCondition, SeccompFilter, SeccompRule, TargetArch,
};
use std::collections::BTreeMap;

/// Agent 工具执行的 seccomp profile
fn build_agent_seccomp_filter() -> Result<BpfMap> {
    let mut rules = BTreeMap::new();

    // ===== 必须允许的基础系统调用 =====

    // 进程管理
    allow(&mut rules, libc::SYS_exit);
    allow(&mut rules, libc::SYS_exit_group);
    allow(&mut rules, libc::SYS_getpid);
    allow(&mut rules, libc::SYS_gettid);

    // 内存管理
    allow(&mut rules, libc::SYS_brk);
    allow(&mut rules, libc::SYS_mmap);
    allow(&mut rules, libc::SYS_munmap);
    allow(&mut rules, libc::SYS_mprotect);
    allow(&mut rules, libc::SYS_madvise);

    // 线程同步
    allow(&mut rules, libc::SYS_futex);
    allow(&mut rules, libc::SYS_sched_yield);

    // 信号处理
    allow(&mut rules, libc::SYS_rt_sigaction);
    allow(&mut rules, libc::SYS_rt_sigprocmask);
    allow(&mut rules, libc::SYS_rt_sigreturn);

    // 时间
    allow(&mut rules, libc::SYS_clock_gettime);
    allow(&mut rules, libc::SYS_gettimeofday);
    allow(&mut rules, libc::SYS_nanosleep);

    // 文件操作（Landlock 管路径，seccomp 只需允许 syscall 本身）
    allow(&mut rules, libc::SYS_openat);
    allow(&mut rules, libc::SYS_read);
    allow(&mut rules, libc::SYS_write);
    allow(&mut rules, libc::SYS_close);
    allow(&mut rules, libc::SYS_lseek);
    allow(&mut rules, libc::SYS_fstat);
    allow(&mut rules, libc::SYS_stat);
    allow(&mut rules, libc::SYS_newfstatat);
    allow(&mut rules, libc::SYS_getdents64);
    allow(&mut rules, libc::SYS_readlink);
    allow(&mut rules, libc::SYS_access);
    allow(&mut rules, libc::SYS_faccessat);
    allow(&mut rules, libc::SYS_faccessat2);

    // 文件描述符
    allow(&mut rules, libc::SYS_dup);
    allow(&mut rules, libc::SYS_dup2);
    allow(&mut rules, libc::SYS_dup3);
    allow(&mut rules, libc::SYS_pipe2);

    // 进程创建
    allow(&mut rules, libc::SYS_clone);     // fork
    allow(&mut rules, libc::SYS_clone3);
    allow(&mut rules, libc::SYS_execve);
    allow(&mut rules, libc::SYS_execveat);
    allow(&mut rules, libc::SYS_wait4);

    // 网络（Landlock 管端口，seccomp 只需允许 syscall）
    allow(&mut rules, libc::SYS_socket);
    allow(&mut rules, libc::SYS_connect);
    allow(&mut rules, libc::SYS_bind);
    allow(&mut rules, libc::SYS_listen);
    allow(&mut rules, libc::SYS_accept4);
    allow(&mut rules, libc::SYS_sendto);
    allow(&mut rules, libc::SYS_recvfrom);
    allow(&mut rules, libc::SYS_setsockopt);
    allow(&mut rules, libc::SYS_getsockopt);
    allow(&mut rules, libc::SYS_shutdown);

    // epoll（tokio/async 需要）
    allow(&mut rules, libc::SYS_epoll_create1);
    allow(&mut rules, libc::SYS_epoll_ctl);
    allow(&mut rules, libc::SYS_epoll_wait);
    allow(&mut rules, libc::SYS_epoll_pwait);

    // 事件通知
    allow(&mut rules, libc::SYS_eventfd2);

    // ===== 明确禁止的危险系统调用 =====
    // （不需要显式禁止——默认拒绝模式，只允许上面列出的）

    // 以下系统调用不会被允许：
    // mount / umount / pivot_root —— 挂载文件系统
    // reboot / kexec_load —— 重启/加载内核
    // ptrace —— 跟踪/修改其他进程（沙箱逃逸风险）
    // keyctl / add_key / request_key —— 内核密钥环
    // bpf —— 加载 BPF 程序（可能修改 seccomp 规则）
    // perf_event_open —— 性能监控（可能泄露信息）
    // chroot —— 改变根目录
    // setuid / setgid / setgroups —— 改变身份

    // 构建过滤器：默认拒绝，允许规则中的系统调用
    let filter = SeccompFilter::new(
        rules,
        SeccompAction::Errno(libc::EPERM),  // 拒绝时返回 EPERM（而非杀死）
        SeccompAction::Allow,                 // 匹配到规则时允许
        TargetArch::x86_64,                   // 注意：需要匹配目标架构！
    )?;

    filter.try_into()
}

fn allow(rules: &mut BTreeMap<i64, Vec<SeccompRule>>, syscall: i64) {
    rules.insert(syscall, vec![SeccompRule::new(vec![]).unwrap()]);
}

/// 应用 seccomp 过滤器
pub fn apply_seccomp() -> Result<()> {
    let filter = build_agent_seccomp_filter()?;
    seccompiler::apply_filter(&filter)?;
    Ok(())
}
```

#### 3.6 seccomp 的架构问题

**重要**：系统调用号在不同 CPU 架构上不同！

```rust
// 错误：硬编码 x86_64 的系统调用号
// 在 aarch64 上会全部失败

// 正确：运行时检测架构
let arch = TargetArch::from_build();  // seccompiler 提供
```

x86_64 上 `openat` 是 257，aarch64 上是 56。**必须使用架构检测或 `libc::SYS_*` 常量**。

---

### 四、Landlock + seccomp 组合：Agent 完整沙箱

#### 4.1 组合架构

```
┌─────────────────────────────────────────────────────────────┐
│  Agent 主进程                                                │
│                                                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  沙箱初始化流程（在 fork 子进程后、exec 命令前）        │  │
│  │                                                       │  │
│  │  1. prctl(PR_SET_NO_NEW_PRIVS, 1)  ← 防止提权        │  │
│  │  2. Landlock restrict_self()        ← 文件/网络限制    │  │
│  │  3. seccomp apply_filter()          ← 系统调用限制     │  │
│  │  4. execve("bash", "-c", command)   ← 执行工具命令    │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  受沙箱保护的子进程                                     │  │
│  │                                                       │  │
│  │  Landlock 限制：                                       │  │
│  │  ├── 只能读/写 /workspace（.git 只读）                  │  │
│  │  ├── 只能读 /usr, /lib, /etc, /dev, /proc             │  │
│  │  └── 只能连接 TCP 443（如果网络开启）                   │  │
│  │                                                       │  │
│  │  seccomp 限制：                                        │  │
│  │  ├── 允许 ~50 个基础系统调用                           │  │
│  │  └── 禁止 mount, ptrace, reboot, bpf 等危险调用       │  │
│  │                                                       │  │
│  │  任何违反限制的操作 → EACCES / EPERM / SIGSYS          │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

#### 4.2 完整 Rust 实现

```rust
use std::path::{Path, PathBuf};
use std::process::Command;
use nix::unistd::{fork, ForkResult, Pid};
use nix::sys::prctl;

/// Agent 沙箱配置
struct SandboxConfig {
    workspace: PathBuf,
    writable: bool,
    network_ports: Vec<u16>,      // 允许的 TCP 端口
    allow_network: bool,
    read_only_paths: Vec<PathBuf>, // 额外只读路径
    writable_paths: Vec<PathBuf>,  // 额外可写路径
}

/// 在沙箱中执行命令
fn spawn_sandboxed(command: &str, config: &SandboxConfig) -> Result<std::process::Child> {
    Command::new("bash")
        .arg("-c")
        .arg(command)
        .env("LANDLOCK_ENFORCED", "1")  // 标记沙箱已启用
        .pre_exec(|| {
            // 在子进程中：fork 之后、exec 之前
            setup_sandbox_inner(&config)?;
            Ok(())
        })
        .spawn()
}

/// 子进程中的沙箱初始化
fn setup_sandbox_inner(config: &SandboxConfig) -> Result<()> {
    // Step 1: 防止提权（必须最先执行）
    prctl::set_no_new_privs(true)?;

    // Step 2: 配置 Landlock（文件系统 + 网络）
    setup_landlock(config)?;

    // Step 3: 配置 seccomp（系统调用过滤）
    apply_seccomp()?;

    Ok(())
}

fn setup_landlock(config: &SandboxConfig) -> Result<()> {
    let abi = ABI::V4;

    let mut ruleset = Ruleset::new()
        .handle_access(AccessFs::from_all(abi))?;

    if abi >= ABI::V4 {
        ruleset = ruleset.handle_access(AccessNet::from_all(abi))?;
    }

    let mut ruleset = ruleset.create()?;

    // 工作区可读
    let read_access = AccessFs::from_read(abi);
    ruleset = ruleset.add_rule(
        PathBeneath::new(&config.workspace, read_access)
    )?;

    // 工作区可写（如果允许）
    if config.writable {
        let write_access = AccessFs::from_write(abi);
        ruleset = ruleset.add_rule(
            PathBeneath::new(&config.workspace, write_access)
        )?;
    }

    // 系统目录只读
    for path in &["/usr", "/lib", "/lib64", "/etc", "/dev", "/proc", "/sys"] {
        let p = Path::new(path);
        if p.exists() {
            ruleset = ruleset.add_rule(
                PathBeneath::new(p, read_access)
            )?;
        }
    }

    // 额外只读路径
    for path in &config.read_only_paths {
        ruleset = ruleset.add_rule(
            PathBeneath::new(path, read_access)
        )?;
    }

    // 额外可写路径
    let full_access = AccessFs::from_all(abi);
    for path in &config.writable_paths {
        ruleset = ruleset.add_rule(
            PathBeneath::new(path, full_access)
        )?;
    }

    // 临时目录
    if let Ok(tmpdir) = std::env::var("TMPDIR")
        .or_else(|_| std::env::var("XDG_RUNTIME_DIR"))
    {
        let tmp_path = Path::new(&tmpdir);
        if tmp_path.exists() {
            ruleset = ruleset.add_rule(
                PathBeneath::new(tmp_path, full_access)
            )?;
        }
    }
    // /tmp 也需要（很多工具依赖）
    if Path::new("/tmp").exists() {
        ruleset = ruleset.add_rule(
            PathBeneath::new(Path::new("/tmp"), full_access)
        )?;
    }

    // 网络端口（ABI v4+）
    if abi >= ABI::V4 {
        if config.allow_network {
            for &port in &config.network_ports {
                ruleset = ruleset.add_rule(
                    NetPort::new(port, AccessNet::CONNECT_TCP)
                )?;
            }
        }
        // 不允许 BIND_TCP（工具不需要监听端口）
    }

    // 生效
    let status = ruleset.restrict_self()?;
    match status {
        RulesetStatus::FullyEnforced => log::info!("Landlock fully enforced"),
        RulesetStatus::PartiallyEnforced => log::warn!("Landlock partially enforced"),
        RulesetStatus::NotEnforced => log::error!("Landlock not enforced!"),
    }

    Ok(())
}
```

---

### 五、Codex CLI 的 Linux 沙箱实现

Codex CLI（OpenAI）在 Linux 上采用 **bubblewrap + Landlock + seccomp** 三层组合：

#### 5.1 架构

```
┌───────────────────────────────────────────────────────────┐
│  Codex Linux Sandbox 架构                                  │
│                                                           │
│  第一层：bubblewrap（bwrap）                               │
│  ├── 创建 mount namespace                                 │
│  ├── bind-mount 工作区为可写                               │
│  ├── bind-mount 系统目录为只读                             │
│  ├── 创建新的 /tmp（tmpfs）                                │
│  └── 隔离 IPC / PID / 网络 namespace                      │
│                                                           │
│  第二层：Landlock                                          │
│  ├── 文件系统访问控制（补充 bwrap 无法做到的细粒度）        │
│  └── 在 bubblewrap 内部作为 in-process 约束                │
│                                                           │
│  第三层：seccomp                                           │
│  ├── 禁止危险系统调用                                      │
│  └── no_new_privs 防提权                                   │
└───────────────────────────────────────────────────────────┘
```

#### 5.2 为什么需要 bubblewrap？

Landlock 有局限：
- **不能创建新的文件系统视图**（如隐藏其他用户的 home 目录）
- **不能隔离 PID / IPC / 网络 namespace**
- **不能创建 tmpfs**

bubblewrap（bwrap）弥补了这些不足：

```bash
bwrap \
  --ro-bind /usr /usr \           # 系统目录只读
  --ro-bind /lib /lib \
  --ro-bind /lib64 /lib64 \
  --ro-bind /etc /etc \
  --bind /workspace /workspace \   # 工作区可写
  --dev /dev \                     # 设备文件
  --proc /proc \                   # proc 文件系统
  --tmpfs /tmp \                   # 隔离的 /tmp
  --unshare-all \                  # 隔离所有 namespace
  --die-with-parent \              # 父进程死时子进程也死
  -- bash -c "command"
```

#### 5.3 Codex 的沙箱后端选择

Codex 在 Linux 上根据配置选择后端：

| 后端 | 需要 | 隔离强度 | 启动开销 |
|---|---|---|---|
| **bubblewrap** | bwrap 已安装 | 强（namespace + Landlock + seccomp） | ~30ms |
| **Landlock-only** | 内核 5.13+ | 中（文件系统 + 网络 + seccomp） | ~5ms |
| **无沙箱** | — | 无 | 0ms |

```rust
// Codex 的沙箱后端选择逻辑（简化）
fn choose_sandbox_backend() -> SandboxBackend {
    if Path::new("/usr/bin/bwrap").exists() && !is_wsl1() {
        SandboxBackend::Bubblewrap
    } else if kernel_supports_landlock() {
        SandboxBackend::Landlock
    } else {
        SandboxBackend::None  // 降级：无沙箱，记录警告
    }
}
```

---

### 六、新兴项目：Sandlock

**Sandlock**（2026, ASPLOS Agentic OS Workshop）是专为 AI Agent 设计的 Linux 沙箱，组合了 Landlock + seccomp-bpf + seccomp user notification：

| 特性 | Sandlock | Docker | bubblewrap | Landlock-only |
|---|---|---|---|---|
| 无需 root | ✅ | 需配置 | ✅ | ✅ |
| 无需镜像 | ✅ | ❌ | ✅ | ✅ |
| 启动延迟 | ~6ms | ~300ms | ~30ms | ~5ms |
| 文件系统 ACL | Landlock | overlay | bind mount | Landlock |
| 网络控制 | HTTP 级 | netns | netns | TCP 端口级 |
| 运行时回调 | policy_fn | ❌ | ❌ | ❌ |
| Copy-on-Write | ✅ | overlay | ❌ | ❌ |

**Sandlock 的创新**：
- **seccomp user notification**：将 `connect()` 的目标地址传回父进程判断，实现 HTTP 级网络策略
- **COW workspace**：不修改原始文件，所有写入捕获到 COW 层，支持 commit/abort/dry-run
- **policy_fn**：运行时回调，可动态调整策略（如安装完成后关闭网络）

GitHub: `multikernel/sandlock`

---

### 七、调试与排查

#### 7.1 检查 Landlock 是否可用

```bash
# 检查内核版本（需要 >= 5.13）
uname -r

# 检查 Landlock LSM 是否启用
dmesg | grep landlock
# 应该看到: landlock: Up and running

# 检查 Landlock ABI 版本
python3 -c "
import ctypes, os
libc = ctypes.CDLL(None)
abi = libc.syscall(444, 0, 0, 0)  # __NR_landlock_create_ruleset
print(f'Landlock ABI version: {abi}')
"
```

#### 7.2 查看 seccomp 违规日志

```bash
# 查看被 seccomp 拒绝的系统调用
dmesg | grep seccomp
journalctl -k | grep seccomp

# 实时监控
journalctl -kf | grep -i "seccomp\|landlock\|sandbox"
```

#### 7.3 常见错误及解决

| 错误 | 原因 | 解决 |
|---|---|---|
| `EACCES` 读写文件 | Landlock 未允许该路径 | 添加 `PathBeneath` 规则 |
| `EPERM` 系统调用 | seccomp 过滤了该 syscall | 将 syscall 加入允许列表 |
| `SIGSYS` 信号 | seccomp 以 TRAP/KILL 模式拒绝 | 改用 `Errno(EPERM)` 模式方便调试 |
| `Operation not permitted` (Landlock) | 内核不支持该 ABI 版本 | 检测 ABI 版本，降级处理 |
| `EPERM` (no_new_privs) | 未设置 PR_SET_NO_NEW_PRIVS | 在 restrict_self 前调用 prctl |
| 进程启动就崩溃 | seccomp 过滤了必要的 syscall | 先用宽松模式运行，记录所需 syscall |

#### 7.4 渐进式调试流程

```
1. 先只用 Landlock（不用 seccomp）→ 确认文件/网络隔离工作
2. 再加 seccomp → 先允许所有 syscall，记录实际使用的 syscall
3. 从日志中提取需要的 syscall 列表
4. 逐步收紧 seccomp 规则
5. 最终得到最小权限组合
```

---

### 八、与其他 OS 沙箱的对比

| 特性 | Linux Landlock | Linux seccomp | macOS Seatbelt | Windows Job Object |
|---|---|---|---|---|
| 粒度 | 文件路径 + TCP 端口 | 系统调用号 + 参数 | 文件/网络/进程/IPC | CPU/内存/进程 |
| 需要 root | ❌ | ❌ | ❌ | ❌ |
| 配置方式 | 编程 API | BPF 程序 | SBPL 文本 | Win32 API |
| 运行时修改 | 只能增加限制 | 只能增加限制 | ❌ 不可修改 | 有限 |
| 文件系统控制 | ✅ 路径级 | ❌ | ✅ 路径级 | ❌ |
| 网络控制 | ✅ TCP 端口级 | ✅ syscall 级 | ✅ 完整 | ❌ |
| 进程控制 | ❌ | ✅ 可禁止 fork/exec | ✅ | ✅ |
| 成熟度 | 内核 5.13+，活跃开发 | 成熟（内核 3.5+） | 成熟（deprecated） | 成熟 |

---

### 九、常见陷阱

#### 陷阱 1：Landlock ABI 版本不匹配

```rust
// 错误：假设 ABI v4 可用，但在旧内核上运行
let abi = ABI::V4;  // 内核 5.13 只支持 ABI v1

// 正确：运行时检测
let abi = match landlock::ABI::V4 {
    // rust-landlock crate 会自动降级
};
```

#### 陷阱 2：seccomp 过滤了 dynlib 加载需要的 syscall

进程启动时需要 `openat`、`mmap`、`mprotect` 等加载动态库。如果 seccomp 在 execve 之前就安装，进程可能无法启动：

```rust
// 正确顺序：先 execve，再在子进程中安装 seccomp
// 使用 Command::new().pre_exec() 在 execve 前安装
```

#### 陷阱 3：seccomp 系统调用号因架构不同

```rust
// 错误：硬编码
rules.insert(257, ...);  // x86_64 的 openat

// 正确：使用 libc 常量
rules.insert(libc::SYS_openat as i64, ...);
```

#### 陷阱 4：Landlock 不控制 `/proc` 和 `/sys` 的读写

Landlock 对 `/proc` 和 `/sys` 的控制有限——某些 procfs 条目不受 Landlock 约束。需要配合 namespace 或 seccomp 补充。

#### 陷阱 5：bubblewrap 需要用户命名空间

```bash
# 如果 bwrap 失败，检查用户命名空间是否可用
cat /proc/sys/kernel/unprivileged_userns_clone
# 应该是 1

# 某些发行版默认禁用
echo 1 | sudo tee /proc/sys/kernel/unprivileged_userns_clone
```

---

### 十、自测题

1. **Linux 上用 Landlock 限制一个进程只能读某目录，如何实现？**
   - → 创建 ruleset，添加 `PathBeneath` 规则只允许 `AccessFs::from_read()`，然后 `restrict_self()`

2. **Landlock 和 seccomp 的分工是什么？**
   - → Landlock 管"能访问哪些资源"（路径、端口），seccomp 管"能用哪些系统调用"

3. **为什么必须在安装 seccomp/Landlock 之前调用 `PR_SET_NO_NEW_PRIVS`？**
   - → 防止子进程通过 SUID/SGID 二进制获取更多权限绕过沙箱

4. **Landlock 的限制为什么是单向的（只能增加，不能减少）？**
   - → 这是安全保证。如果可以放宽，恶意代码就可以移除所有限制

5. **bubblewrap 和 Landlock 有什么关系？为什么要组合使用？**
   - → bwrap 提供 namespace 隔离（PID/IPC/网络/mount），Landlock 提供细粒度文件系统 ACL。两者互补

6. **seccomp-bpf 为什么不能解引用指针？**
   - → 防止 TOCTOU（Time-of-Check-Time-of-Use）攻击。BPF 程序在内核空间执行，如果允许解引用用户空间指针，检查时和使用时指针指向的内容可能已被修改

---

### 十一、推荐阅读与资源

| 顺序 | 资源 | 重点 |
|---|---|---|
| 1 | Linux 内核文档 `Documentation/userspace-api/landlock.rst` | Landlock 官方规范 |
| 2 | Linux 内核文档 `Documentation/userspace-api/seccomp_filter.rst` | seccomp-bpf 官方规范 |
| 3 | rust-landlock crate 文档 + examples/sandboxer.rs | Rust Landlock 实战代码 |
| 4 | seccompiler crate 文档 | Rust seccomp 实战代码 |
| 5 | Codex CLI `codex-rs/linux-sandbox/` | 生产级 Agent 沙箱代码 |
| 6 | Sandlock 论文 (arXiv:2605.26298) | AI Agent 沙箱前沿研究 |
| 7 | compartment (github.com/nmicic/compartment) | 轻量级 Agent 沙箱工具 |
| 8 | `man 2 landlock_create_ruleset` / `man 2 seccomp` | 系统调用手册 |

---

> **源码实现对照**：Codex CLI 的完整 Linux 沙箱实现（bubblewrap + Landlock + seccomp 三层组合 + 沙箱后端选择逻辑）与 Claude Code 的对比，详见 [源码实现对照文档](../源码实现对照-Claude-Code-vs-Codex.md) 的"3. 沙箱"章节。

---

### 十二、三句话总结

1. **Landlock 管资源（文件路径 + TCP 端口），seccomp 管系统调用，两者互补组合实现完整沙箱**
2. **两者都无需 root、都是单向限制（只能增加不能减少）、都由内核强制执行——这是 fail-closed 的保证**
3. **Codex 的实践验证了 bubblewrap + Landlock + seccomp 三层组合是当前 Linux Agent 沙箱的最佳方案**
