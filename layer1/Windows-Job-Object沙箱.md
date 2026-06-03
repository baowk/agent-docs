# Windows Job Object 沙箱：Agent 开发者的进程级隔离指南

### 一、为什么 Agent 需要 Windows 沙箱？

你的 agent 在 Windows 上执行工具时，面临与其他 OS 相同的威胁：误删文件、读取敏感数据、网络外连、提权执行。但 Windows 的隔离机制与 Unix 系完全不同——没有 `fork/exec`，没有信号，没有 Landlock。

**Windows 提供的核心隔离原语是 Job Object**：
- 将一组进程作为单元管理
- 限制资源（CPU、内存、I/O）
- 限制 UI 操作（剪贴板、桌面、窗口句柄）
- **当 Job 关闭时自动终止所有关联进程**（kill-on-close）

这解决了 agent 在 Windows 上最痛的问题：**如何确保子进程树被完全清理**。

---

### 二、Job Object 是什么？

Job Object 是 Windows 内核对象，允许将多个进程编组为一个管理单元。

```
┌──────────────────────────────────────────────────────┐
│  Job Object（内核对象）                                │
│                                                      │
│  限制配置：                                           │
│  ├── CPU 速率上限                                     │
│  ├── 内存上限                                         │
│  ├── 进程数上限                                       │
│  ├── UI 限制（剪贴板、桌面等）                         │
│  └── KILL_ON_JOB_CLOSE 标志                          │
│                                                      │
│  关联的进程：                                         │
│  ├── Process A (子进程)                               │
│  ├── Process B (孙进程，自动继承)                      │
│  └── Process C (曾孙进程，自动继承)                    │
│                                                      │
│  当 Job Object 句柄关闭 → 所有进程自动终止             │
└──────────────────────────────────────────────────────┘
```

**与 Unix 进程组的对比**：

| 概念 | Unix | Windows |
|---|---|---|
| 进程编组 | Process Group / Session | Job Object |
| 创建方式 | `setpgid()` | `CreateJobObject()` |
| 加入方式 | 自动（fork 继承） | `AssignProcessToJobObject()` |
| 终止整组 | `kill(-pgid, SIGTERM)` | `TerminateJobObject()` 或关闭句柄 |
| 资源限制 | cgroup / ulimit | Job Object limits |
| UI 限制 | 无 | `JOBOBJECT_BASIC_UI_RESTRICTIONS` |

---

### 三、核心 API

#### 3.1 创建 Job Object

```c
HANDLE CreateJobObjectW(
    LPSECURITY_ATTRIBUTES lpJobAttributes,  // 安全描述符
    LPCWSTR               lpName            // 可选名称
);
```

```rust
// Rust（windows crate）
use windows::Win32::System::JobObjects::*;

let job = unsafe { CreateJobObjectW(None, None)? };
```

#### 3.2 设置限制

```c
BOOL SetInformationJobObject(
    HANDLE             hJob,
    JOBOBJECTINFOCLASS JobObjectInformationClass,
    LPVOID             lpJobObjectInformation,
    DWORD              cbJobObjectInformationLength
);
```

**Agent 最常用的 Information Class**：

| Information Class | 用途 |
|---|---|
| `JobObjectExtendedLimitInformation` | 资源限制 + kill-on-close |
| `JobObjectBasicUIRestrictions` | UI 操作限制 |
| `JobObjectCpuRateControlInformation` | CPU 速率控制 |
| `JobObjectNotificationLimitInformation` | 超限通知 |

#### 3.3 关联进程

```c
BOOL AssignProcessToJobObject(
    HANDLE hJob,     // Job Object 句柄
    HANDLE hProcess  // 进程句柄
);
```

**关键行为**：
- 子进程自动继承父进程的 Job 关联（除非设置了 breakaway 标志）
- 一旦关联，**不可断开**（进程生命周期内）
- Windows 8+ 支持嵌套 Job（一个进程可以属于多个 Job）

#### 3.4 终止 Job 中所有进程

```c
BOOL TerminateJobObject(
    HANDLE hJob,
    UINT   uExitCode  // 所有进程的退出码
);
```

---

### 四、Agent 必须用的三个核心功能

#### 4.1 KILL_ON_JOB_CLOSE —— 进程树自动清理

这是 Job Object 对 agent 最重要的功能。

```rust
use windows::Win32::System::JobObjects::*;
use windows::Win32::Foundation::*;

fn create_job_with_kill_on_close() -> Result<HANDLE> {
    // 1. 创建 Job Object
    let job = unsafe { CreateJobObjectW(None, None)? };

    // 2. 设置 KILL_ON_JOB_CLOSE
    let mut info = JOBOBJECT_EXTENDED_LIMIT_INFORMATION::default();
    info.BasicLimitInformation.LimitFlags = JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE;

    unsafe {
        SetInformationJobObject(
            job,
            JobObjectExtendedLimitInformation,
            &info as *const _ as *const _,
            std::mem::size_of::<JOBOBJECT_EXTENDED_LIMIT_INFORMATION>() as u32,
        )?;
    }

    Ok(job)
}
```

**工作原理**：

```
Agent 主进程（持有 Job Object 句柄）
  │
  ├── 创建 Job Object（KILL_ON_JOB_CLOSE）
  ├── 启动子进程 → AssignProcessToJobObject()
  │     └── 子进程启动孙进程 → 自动继承 Job
  │
  ├── Agent 正常退出 → Job Object 句柄关闭 → 所有进程终止 ✅
  ├── Agent 崩溃 → 句柄自动关闭 → 所有进程终止 ✅
  └── Agent 被 Task Manager 杀死 → 句柄关闭 → 所有进程终止 ✅
```

**与 Unix 的对比**：

| 场景 | Unix（进程组） | Windows（Job Object） |
|---|---|---|
| Agent 正常退出 | 需要手动 kill 进程组 | 句柄关闭 → 自动终止 ✅ |
| Agent 崩溃 | 需要外部监控清理 | 句柄关闭 → 自动终止 ✅ |
| Agent 被 kill -9 | 子进程成孤儿 | 句柄关闭 → 自动终止 ✅ |

**Windows 在这一点上比 Unix 更优雅**：不需要两步终止协议（SIGTERM → SIGKILL），Job Object 的句柄生命周期天然与进程树绑定。

#### 4.2 UI 限制 —— 防止沙箱进程干扰桌面

```rust
fn set_ui_restrictions(job: HANDLE) -> Result<()> {
    let restrictions = JOBOBJECT_BASIC_UI_RESTRICTIONS {
        UIRestrictionsClass: 
            JOB_OBJECT_UILIMIT_READCLIPBOARD |      // 禁止读剪贴板
            JOB_OBJECT_UILIMIT_WRITECLIPBOARD |     // 禁止写剪贴板
            JOB_OBJECT_UILIMIT_EXITWINDOWS |         // 禁止关机/注销
            JOB_OBJECT_UILIMIT_DESKTOP |             // 禁止创建/切换桌面
            JOB_OBJECT_UILIMIT_DISPLAYSETTINGS |     // 禁止改显示设置
            JOB_OBJECT_UILIMIT_GLOBALATOMS |         // 隔离全局原子表
            JOB_OBJECT_UILIMIT_SYSTEMPARAMETERS |    // 禁止改系统参数
            JOB_OBJECT_UILIMIT_HANDLES,              // 隔离 USER 句柄
    };

    unsafe {
        SetInformationJobObject(
            job,
            JobObjectBasicUIRestrictions,
            &restrictions as *const _ as *const _,
            std::mem::size_of::<JOBOBJECT_BASIC_UI_RESTRICTIONS>() as u32,
        )?;
    }

    Ok(())
}
```

**各 UI 限制的含义**：

| 标志 | 含义 | Agent 场景 |
|---|---|---|
| `UILIMIT_READCLIPBOARD` | 禁止读剪贴板 | 防止读取用户复制的密码 |
| `UILIMIT_WRITECLIPBOARD` | 禁止写剪贴板 | 防止污染剪贴板 |
| `UILIMIT_EXITWINDOWS` | 禁止关机/注销 | 防止 LLM 生成关机命令 |
| `UILIMIT_DESKTOP` | 禁止创建/切换桌面 | 防止桌面钓鱼攻击 |
| `UILIMIT_HANDLES` | 隔离窗口句柄 | 防止操控其他窗口 |
| `UILIMIT_GLOBALATOMS` | 隔离全局原子表 | 防止跨进程通信 |
| `UILIMIT_SYSTEMPARAMETERS` | 禁止改系统参数 | 防止修改系统设置 |
| `UILIMIT_DISPLAYSETTINGS` | 禁止改显示设置 | 防止干扰用户 |

#### 4.3 资源限制 —— 防止资源耗尽

```rust
fn set_resource_limits(job: HANDLE) -> Result<()> {
    let mut info = JOBOBJECT_EXTENDED_LIMIT_INFORMATION::default();

    info.BasicLimitInformation.LimitFlags = 
        JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE |        // 关闭时终止
        JOB_OBJECT_LIMIT_PROCESS_TIME |             // CPU 时间限制
        JOB_OBJECT_LIMIT_JOB_MEMORY |               // 内存限制
        JOB_OBJECT_LIMIT_ACTIVE_PROCESS;            // 进程数限制

    // 单个进程最多使用 60 秒 CPU 时间
    info.BasicLimitInformation.PerProcessUserTimeLimit = 60_000_000; // 100ns 单位

    // 整个 Job 最多使用 2GB 内存
    info.JobMemoryLimit = 2 * 1024 * 1024 * 1024;

    // 最多 64 个进程
    info.BasicLimitInformation.ActiveProcessLimit = 64;

    unsafe {
        SetInformationJobObject(
            job,
            JobObjectExtendedLimitInformation,
            &info as *const _ as *const _,
            std::mem::size_of::<JOBOBJECT_EXTENDED_LIMIT_INFORMATION>() as u32,
        )?;
    }

    Ok(())
}
```

**可用资源限制**：

| 限制 | 标志 | 含义 |
|---|---|---|
| CPU 时间 | `LIMIT_PROCESS_TIME` | 单进程/Job 的用户态 CPU 时间 |
| 内存 | `LIMIT_JOB_MEMORY` | Job 的提交内存上限 |
| 进程数 | `LIMIT_ACTIVE_PROCESS` | Job 内最大同时存活进程数 |
| 优先级 | `LIMIT_PRIORITY_CLASS` | 进程优先级上限 |
| 工作集 | `LIMIT_WORKINGSET` | 最小/最大工作集大小 |
| CPU 速率 | `LIMIT_CPU_RATE_CONTROL` | CPU 使用率硬上限（百分比） |

---

### 五、嵌套 Job（Windows 8+）

#### 5.1 历史问题

**Windows 7 及之前**：一个进程只能属于一个 Job。这导致了一个严重问题：

```
Agent 主进程属于 Job A（如由 Windows Service 管理）
  └── 想把子进程放入 Job B（agent 沙箱）
       → 失败！进程已经在 Job A 中了
```

这曾是在 Windows 上实现沙箱的最大障碍。

#### 5.2 Windows 8+ 的嵌套 Job

从 Windows 8 开始，一个进程可以属于多个 Job，形成层级：

```
Job A（系统级 Job，由服务管理器创建）
  └── Agent 主进程
       └── Job B（Agent 沙箱 Job）
            ├── 子进程 1
            ├── 子进程 2
            └── 孙进程（自动继承 Job B）
```

**规则**：
- 子 Job 的限制不能比父 Job 宽松（取最严格的限制）
- 如果任一 Job 设置了 `KILL_ON_JOB_CLOSE`，关闭该 Job 会终止所有进程
- breakaway 标志控制子进程是否脱离当前 Job

#### 5.3 Breakaway —— 子进程脱离 Job

```rust
// 允许子进程脱离 Job
info.BasicLimitInformation.LimitFlags |= JOB_OBJECT_LIMIT_BREAKAWAY_OK;

// 或静默脱离（子进程不需要 CREATE_BREAKAWAY_FROM_JOB 标志）
info.BasicLimitInformation.LimitFlags |= JOB_OBJECT_LIMIT_SILENT_BREAKAWAY_OK;
```

**Agent 通常不需要 breakaway**——你希望所有子进程都在沙箱内。

---

### 六、Job Object 的局限

Job Object **不是完整的沙箱**，它有以下局限：

| 局限 | 说明 | 解决方案 |
|---|---|---|
| **无文件系统隔离** | 不能限制可读/可写的路径 | 配合 AppContainer 或 Write-Restricted Token |
| **无网络隔离** | 不能限制网络访问 | 配合 Windows Firewall 或 Network Isolation |
| **无注册表隔离** | 不能限制注册表访问 | 配合 AppContainer |
| **无系统调用过滤** | 没有 Linux seccomp 等价物 | 无原生方案，需用户态 hook |
| **句柄继承风险** | 默认继承父进程句柄 | 显式设置 `bInheritHandle = false` |

**结论**：Job Object 解决了**进程生命周期管理**和**资源限制**，但**不解决文件系统/网络隔离**。Agent 需要组合使用多种 Windows 机制。

---

### 七、Codex CLI 的 Windows 沙箱架构

Codex CLI 在 Windows 上采用 **Job Object + AppContainer + Write-Restricted Token** 三层组合：

```
┌─────────────────────────────────────────────────────────────┐
│  Codex Windows 沙箱架构                                      │
│                                                             │
│  第一层：Job Object                                          │
│  ├── KILL_ON_JOB_CLOSE → 进程树自动清理                     │
│  ├── UI 限制 → 禁止剪贴板/关机/桌面切换                      │
│  └── 资源限制 → CPU/内存/进程数上限                          │
│                                                             │
│  第二层：AppContainer                                        │
│  ├── 文件系统隔离 → 只能访问声明的路径                        │
│  ├── 注册表隔离 → 只能访问声明的注册表项                      │
│  ├── 网络隔离 → 只能访问声明的网络能力                        │
│  └── 命名对象隔离 → 不能访问全局命名对象                      │
│                                                             │
│  第三层：Write-Restricted Token                              │
│  ├── 创建特殊 SID（sandbox-write SID）                       │
│  ├── 写操作需要 DACL 同时允许真实用户和 sandbox-write SID     │
│  └── 非工作区目录的 DACL 不包含 sandbox-write SID → 写被拒绝  │
└─────────────────────────────────────────────────────────────┘
```

#### 7.1 AppContainer

AppContainer 是 Windows 8 引入的沙箱机制，原本用于 UWP 应用，但也可以用于桌面进程：

```rust
// 创建 AppContainer profile
// 指定可访问的路径、注册表项、网络能力
let sid = create_app_container_sid("Codex-Sandbox")?;
let capabilities = vec![
    // 文件系统访问
    FileAccess("C:\\workspace", ReadWrite),
    FileAccess("C:\\Windows", ReadOnly),
    FileAccess("C:\\Program Files", ReadOnly),
    // 网络能力
    NetworkAccess(InternetClient),  // 只允许出站连接
];
```

**AppContainer 的限制通过 DACL（自主访问控制列表）实现**：
- AppContainer 进程有一个特殊的 SID
- 文件/注册表的 DACL 必须显式允许该 SID
- 未显式允许的资源 → 访问被拒绝

#### 7.2 Write-Restricted Token

Codex 的创新：创建一个特殊的 **sandbox-write SID**，写入操作需要 DACL 同时允许真实用户和 sandbox-write SID：

```
普通用户 token:
  → 读取：检查 DACL 是否允许用户 → 大部分文件允许
  → 写入：检查 DACL 是否允许用户 → 大部分文件允许（危险！）

Write-Restricted Token:
  → 读取：检查 DACL 是否允许用户 → 大部分文件允许
  → 写入：检查 DACL 是否同时允许用户 + sandbox-write SID
           → 工作区文件的 DACL 包含 sandbox-write SID → 允许
           → 系统文件的 DACL 不包含 sandbox-write SID → 拒绝 ✅
```

---

### 八、完整 Rust 实现

```rust
use std::process::Command;
use windows::Win32::System::JobObjects::*;
use windows::Win32::Foundation::*;

/// Agent Windows 沙箱配置
struct WindowsSandboxConfig {
    workspace: String,
    cpu_time_seconds: u64,
    memory_limit_bytes: usize,
    max_processes: u32,
    kill_on_close: bool,
    restrict_ui: bool,
}

/// 创建并配置 Job Object
fn create_agent_job(config: &WindowsSandboxConfig) -> Result<HANDLE> {
    // 1. 创建 Job Object
    let job = unsafe { CreateJobObjectW(None, None)? };

    // 2. 配置扩展限制
    let mut info = JOBOBJECT_EXTENDED_LIMIT_INFORMATION::default();

    if config.kill_on_close {
        info.BasicLimitInformation.LimitFlags |= JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE;
    }

    if config.cpu_time_seconds > 0 {
        info.BasicLimitInformation.LimitFlags |= JOB_OBJECT_LIMIT_PROCESS_TIME;
        // Windows 用 100ns 为单位
        info.BasicLimitInformation.PerProcessUserTimeLimit =
            config.cpu_time_seconds * 10_000_000;
    }

    if config.memory_limit_bytes > 0 {
        info.BasicLimitInformation.LimitFlags |= JOB_OBJECT_LIMIT_JOB_MEMORY;
        info.JobMemoryLimit = config.memory_limit_bytes as u64;
    }

    if config.max_processes > 0 {
        info.BasicLimitInformation.LimitFlags |= JOB_OBJECT_LIMIT_ACTIVE_PROCESS;
        info.BasicLimitInformation.ActiveProcessLimit = config.max_processes;
    }

    unsafe {
        SetInformationJobObject(
            job,
            JobObjectExtendedLimitInformation,
            &info as *const _ as *const _,
            std::mem::size_of::<JOBOBJECT_EXTENDED_LIMIT_INFORMATION>() as u32,
        )?;
    }

    // 3. 配置 UI 限制
    if config.restrict_ui {
        let ui_restrictions = JOBOBJECT_BASIC_UI_RESTRICTIONS {
            UIRestrictionsClass:
                JOB_OBJECT_UILIMIT_READCLIPBOARD |
                JOB_OBJECT_UILIMIT_WRITECLIPBOARD |
                JOB_OBJECT_UILIMIT_EXITWINDOWS |
                JOB_OBJECT_UILIMIT_DESKTOP |
                JOB_OBJECT_UILIMIT_HANDLES,
        };

        unsafe {
            SetInformationJobObject(
                job,
                JobObjectBasicUIRestrictions,
                &ui_restrictions as *const _ as *const _,
                std::mem::size_of::<JOBOBJECT_BASIC_UI_RESTRICTIONS>() as u32,
            )?;
        }
    }

    Ok(job)
}

/// 在沙箱中启动命令
fn spawn_sandboxed(
    command: &str,
    job: HANDLE,
) -> Result<std::process::Child> {
    let mut child = Command::new("cmd")
        .args(&["/C", command])
        .stdin(std::process::Stdio::null())
        .stdout(std::process::Stdio::piped())
        .stderr(std::process::Stdio::piped())
        .spawn()?;

    // 将子进程关联到 Job Object
    let process_handle = HANDLE(child.id() as *mut _);
    unsafe {
        AssignProcessToJobObject(job, process_handle)?;
    }

    Ok(child)
}

/// 使用示例
fn main() -> Result<()> {
    let config = WindowsSandboxConfig {
        workspace: r"C:\workspace".to_string(),
        cpu_time_seconds: 300,       // 5 分钟 CPU 时间
        memory_limit_bytes: 2 * 1024 * 1024 * 1024, // 2GB
        max_processes: 64,
        kill_on_close: true,
        restrict_ui: true,
    };

    let job = create_agent_job(&config)?;
    let mut child = spawn_sandboxed("python script.py", job)?;

    // 等待子进程完成
    let status = child.wait()?;

    // 关闭 Job Object 句柄（KILL_ON_JOB_CLOSE 确保所有子进程终止）
    unsafe { CloseHandle(job)? };

    Ok(())
}
```

---

### 九、句柄继承陷阱

**Windows 最大的陷阱**：默认情况下，子进程会继承父进程的所有可继承句柄。这可能导致：

1. 子进程持有 Job Object 句柄 → 关闭父进程的句柄不会终止子进程（还有其他句柄引用）
2. 子进程持有文件/管道句柄 → 资源泄漏

**解决方法**：

```rust
// 方法 1：创建 Job Object 时设置 bInheritHandle = false
let sa = SECURITY_ATTRIBUTES {
    nLength: std::mem::size_of::<SECURITY_ATTRIBUTES>() as u32,
    lpSecurityDescriptor: std::ptr::null_mut(),
    bInheritHandle: false.into(),  // 不继承！
};

let job = unsafe { CreateJobObjectW(Some(&sa), None)? };

// 方法 2：启动子进程时使用 CREATE_BREAKAWAY_FROM_JOB 的反面
// 确保子进程不脱离 Job
let child = Command::new("cmd")
    .args(&["/C", command])
    .stdin(std::process::Stdio::null())   // 不继承 stdin
    .stdout(std::process::Stdio::piped()) // 不继承 stdout
    .stderr(std::process::Stdio::piped()) // 不继承 stderr
    .spawn()?;
```

---

### 十、调试与排查

#### 10.1 Process Explorer 查看 Job Object

1. 打开 Process Explorer
2. 找到目标进程
3. 右键 → Properties → Job 标签页
4. 可以看到进程所属的所有 Job 及其配置

#### 10.2 常见错误

| 错误 | 原因 | 解决 |
|---|---|---|
| `Access denied` (AssignProcessToJobObject) | 进程已属于不兼容的 Job（Win7） | 升级到 Win8+ 或确保进程不在其他 Job 中 |
| `Invalid parameter` (SetInformationJobObject) | 限制标志与信息结构不匹配 | 检查 LimitFlags 是否与结构体字段对应 |
| 子进程没被终止 | Job Object 句柄被其他进程持有 | 确保 `bInheritHandle = false` |
| 子进程无法启动 | UI 限制太严 | 逐步放宽 UI 限制排查 |
| 资源限制不生效 | LimitFlags 没有设置对应位 | 每个限制需要同时设置 flag 和值 |

#### 10.3 检查进程是否在 Job 中

```rust
use windows::Win32::System::JobObjects::IsProcessInJob;

let mut in_job = BOOL(0);
unsafe {
    IsProcessInJob(process_handle, None, &mut in_job)?;
}
if in_job.as_bool() {
    println!("Process is already in a job");
}
```

---

### 十一、与其他 OS 沙箱的对比

| 特性 | Windows Job Object | macOS Seatbelt | Linux Landlock | Linux seccomp |
|---|---|---|---|---|
| 文件系统隔离 | ❌（需 AppContainer） | ✅ SBPL | ✅ PathBeneath | ❌ |
| 网络隔离 | ❌（需 AppContainer/Firewall） | ✅ | ✅ TCP 端口级 | ✅ syscall 级 |
| 进程生命周期 | ✅ kill-on-close | ❌ | ❌ | ❌ |
| 资源限制 | ✅ CPU/内存/进程数 | ❌ | ❌ | ❌ |
| UI 限制 | ✅ 剪贴板/桌面等 | ❌ | ❌ | ❌ |
| 系统调用过滤 | ❌ | ❌ | ❌ | ✅ BPF |
| 需要 root/admin | ❌ | ❌ | ❌ | ❌ |
| 注册表隔离 | ❌（需 AppContainer） | N/A | N/A | N/A |

**Windows 的独特优势**：`KILL_ON_JOB_CLOSE` 是所有 OS 中最优雅的进程树清理机制。

**Windows 的独特劣势**：文件系统/网络/注册表隔离需要额外机制（AppContainer），没有 Linux seccomp 那样的系统调用过滤。

---

### 十二、自测题

1. **Job Object 的 `KILL_ON_JOB_CLOSE` 如何保证子进程树被完全清理？**
   - → 当最后一个 Job Object 句柄关闭时，内核自动终止所有关联进程。无需手动逐个 kill

2. **为什么 Job Object 句柄不能被继承？**
   - → 如果子进程继承了句柄，即使父进程关闭了自己的句柄，子进程仍持有引用，Job 不会被销毁，进程不会被终止

3. **Windows 7 上为什么不能把进程放入两个 Job？**
   - → Windows 7 及之前一个进程只能属于一个 Job。Windows 8+ 支持嵌套 Job

4. **Job Object 能防止沙箱进程读取 `C:\Users\x\.ssh\id_rsa` 吗？**
   - → 不能。Job Object 只管进程生命周期、资源限制和 UI 限制。文件系统隔离需要 AppContainer 或 Write-Restricted Token

5. **`JOB_OBJECT_UILIMIT_HANDLES` 限制的作用是什么？**
   - → 防止沙箱进程使用其他进程拥有的 USER 句柄（窗口、菜单等），阻止跨进程窗口操控

---

### 十三、推荐阅读与资源

| 顺序 | 资源 | 重点 |
|---|---|---|
| 1 | Microsoft Learn "Job Objects" | 官方文档，所有 API 参考 |
| 2 | Microsoft Learn `JOBOBJECT_BASIC_UI_RESTRICTIONS` | UI 限制标志完整列表 |
| 3 | Microsoft Learn `JOBOBJECT_EXTENDED_LIMIT_INFORMATION` | 资源限制结构体 |
| 4 | Codex CLI Windows 沙箱架构（OpenAI 博客） | AppContainer + Write-Restricted Token 实战 |
| 5 | Pavel Yosifovich "Job Objects" YouTube 视频 | 直观理解 |
| 6 | `win32job` crate（Rust） | 安全的 Job Object Rust 封装 |
| 7 | `Meziantou.Framework.Win32.Jobs` NuGet 包 | C# 封装参考 |

---

### 十四、三句话总结

1. **Job Object 是 Windows 进程组管理的核心——kill-on-close 是所有 OS 中最优雅的进程树清理机制**
2. **Job Object 管生命周期和资源，但不碰文件系统/网络——需要配合 AppContainer 和 Write-Restricted Token 才是完整沙箱**
3. **句柄继承是 Windows 上最容易出 bug 的地方——bInheritHandle 必须设为 false，否则 kill-on-close 失效**
