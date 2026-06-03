# WASI / WASM 沙箱：Agent 的跨语言插件安全指南

### 一、为什么 Agent 需要 WASM 插件沙箱？

前面的沙箱（Seatbelt/Landlock/Job Object）都是**进程级**隔离——整个工具执行在独立子进程中。但 Agent 还需要更细粒度的隔离：

| 场景 | 进程级沙箱 | WASM 插件沙箱 |
|---|---|---|
| 第三方开发的 Skill/Plugin | 需要启动子进程，开销大 | 直接在进程内运行，开销小 |
| 语言中立 | 需要各语言 runtime | 编译为 WASM，统一 runtime |
| 能力控制 | OS 级（路径/网络） | 函数级（精确到每个 API 调用） |
| 启动延迟 | ~5-30ms（fork + exec） | <1ms（直接调用） |
| 可分发性 | 需要目标机器有对应 runtime | 单个 .wasm 文件，跨平台 |

**Agent 架构中的定位**：
```
┌────────────────────────────────────────────────────┐
│  Agent 主进程                                      │
│                                                    │
│  ├── 核心工具（文件读写、shell 执行）               │
│  │   └── OS 沙箱（Seatbelt/Landlock/Job Object）   │
│  │                                                 │
│  └── 第三方 Skills / Plugins                       │
│      └── WASM 沙箱（WASI + Component Model）  ← 这层 │
└────────────────────────────────────────────────────┘
```

---

### 二、WebAssembly 沙箱基础

#### 2.1 WASM 的安全模型

WASM 从设计之初就是**沙箱化**的：

| 安全特性 | 说明 |
|---|---|
| **线性内存隔离** | WASM 模块只能访问自己的线性内存，无法读写宿主进程的内存 |
| **类型安全** | 所有操作经过验证（validation），非法指令无法执行 |
| **控制流完整性** | 间接调用必须类型匹配，无法跳转到任意地址 |
| **无原始指针** | 没有指针算术，只能通过索引访问内存 |
| **栈机模型** | 操作数栈由运行时管理，无法溢出到其他区域 |

**关键结论**：WASM 模块**不能**直接访问宿主的文件系统、网络、进程——所有外部交互必须通过导入的函数（host functions）。

#### 2.2 WASM 与进程级沙箱的对比

| 维度 | OS 进程沙箱 | WASM 沙箱 |
|---|---|---|
| 隔离粒度 | 整个进程 | 单个模块 |
| 隔离边界 | 内核态（syscall） | 用户态（虚拟机） |
| 逃逸难度 | 需要内核漏洞 | 需要 WASM runtime 漏洞 |
| 启动开销 | 5-30ms | <1ms |
| 通信开销 | IPC/管道 | 直接函数调用 |
| 语言支持 | 任意 | 编译为 WASM 的语言 |
| 文件系统访问 | OS 控制 | WASI capability 控制 |
| 网络访问 | OS 控制 | WASI capability 控制 |

---

### 三、WASI —— WebAssembly 的系统能力接口

#### 3.1 WASI 是什么？

WASI（WebAssembly System Interface）是 WASM 访问操作系统资源的标准接口。它定义了文件系统、网络、时钟、随机数等能力的 API。

**关键设计原则**：WASI 实现了 **capability-based security**（基于能力的安全模型）。

#### 3.2 Capability-based Security 详解

**ACL 模型（传统 OS）**：
```
进程请求：我要打开 /etc/passwd
内核检查：这个用户有权限吗？→ 有 → 允许
```
问题：进程可以尝试打开任何路径，权限由用户身份决定。

**Capability 模型（WASI）**：
```
运行时启动：给你一个 /workspace 的 capability handle
WASM 模块请求：我要打开 /etc/passwd
运行时检查：你有 /etc/passwd 的 capability 吗？→ 没有 → 拒绝
WASM 模块请求：我要打开 /workspace/src/main.rs
运行时检查：你有 /workspace 的 capability 吗？→ 有 → 允许
```

**核心区别**：

| 维度 | ACL | Capability |
|---|---|---|
| 权限依据 | 用户身份 | 持有的 capability handle |
| 可访问范围 | 用户有权限的所有资源 | 只能访问 capability 指向的资源 |
| 路径遍历 | 可能被 `../` 绕过 | WASI 运行时自动阻止 |
| 可伪造性 | 无（由内核保证） | 无（handle 是不可伪造的索引） |
| 最小权限 | 难（用户权限通常过宽） | 天然（只持有显式赋予的 capability） |

#### 3.3 WASI 的 Capability 实现机制

WASI 通过 **preopen**（预打开）机制实现 capability：

```
1. WASM runtime 启动时，宿主指定可访问的目录：
   wasmtime --dir=/workspace --dir=/tmp my_skill.wasm

2. Runtime 在 WASM 模块执行前，预先打开这些目录，
   生成 file descriptor（fd）作为 capability handle

3. WASM 模块中的 open() 调用被 WASI-libc 拦截：
   - 转换为 openat()，使用 preopen 的 fd
   - find_relpath() 查找路径是否在 preopen 范围内
   - 不在范围内 → ENOENT（等价于"没有 capability"）
   - 在范围内 → 检查 rights（读/写/执行权限）

4. 路径遍历攻击自动阻止：
   wasmtime --dir=/tmp skill.wasm
   → 模块尝试 open("/tmp/../etc/passwd")
   → WASI 运行时 resolve 路径为 /etc/passwd
   → 不在 /tmp 的 capability 范围内 → 拒绝
```

**代码层面**（WASI-libc 的 `open()` 实现）：
```c
// WASI-libc 将 open() 转换为基于 preopen 的 openat()
int open(const char *path, int oflag) {
    char *relative_path;
    int dirfd = find_relpath(path, &relative_path);

    if (dirfd == -1) {
        // 没有匹配的 preopen → 没有 capability → 拒绝
        errno = ENOENT;
        return -1;
    }

    // 有 capability → 检查 rights → 允许
    return openat(dirfd, relative_path, oflag);
}
```

#### 3.4 Rights —— Capability 的权限细分

每个 file descriptor 不仅有路径 capability，还有**权限 rights**：

| Right | 含义 |
|---|---|
| `FD_READ` | 读取文件 |
| `FD_WRITE` | 写入文件 |
| `FD_READDIR` | 读取目录 |
| `FD_DATASYNC` | 数据同步（fsync） |
| `FD_ALLOCATE` | 分配文件空间 |
| `FD_FILESTAT_SET_SIZE` | 修改文件大小 |
| `FD_EXECUTE` | 执行文件 |
| `PATH_CREATE_FILE` | 创建文件 |
| `PATH_CREATE_DIRECTORY` | 创建目录 |
| `PATH_REMOVE_FILE` | 删除文件 |
| `PATH_RENAME_SOURCE` | 重命名源 |
| `PATH_RENAME_TARGET` | 重命名目标 |

**Rights 的继承**：打开文件时，新 fd 的 rights 不能超过父目录的 rights（单向限制，与 Landlock/seccomp 相同的 fail-closed 原则）。

---

### 四、WASI 版本演进

| 版本 | 时间 | 特性 | Agent 相关 |
|---|---|---|---|
| Preview 1 (0.1) | 2019 | 基础文件 I/O、环境变量、随机数 | 仅基础能力，无网络 |
| Preview 2 (0.2) | 2024 | Component Model、HTTP、Sockets、CLI | 关键突破：网络能力 + 组件化 |
| 0.3 | 2026（预期） | 原生 async、stream/future 类型 | 长时间任务 + 流式处理 |
| 1.0 | TBD | 标准化 | 生产级稳定 |

#### 4.1 Component Model —— 关键突破

**Preview 1 的问题**：WASM 模块只能导出函数，不能定义接口类型——所有参数都是 `i32/i64/f32/f64`，复杂数据需要手写序列化。

**Component Model 的解决**：
- 定义 **WIT（WebAssembly Interface Types）** 接口描述语言
- 支持结构体、枚举、资源类型等高级类型
- 组件之间通过类型安全的接口通信
- 资源类型（`resource`）直接表达 capability

```
// WIT 接口定义示例
package agent:skills;

interface filesystem {
    resource directory {
        read: func() -> list<dir-entry>;
        write: func(name: string, data: list<u8>) -> result;
    }
}

interface network {
    resource connection {
        send: func(data: list<u8>) -> result<u32, error>;
        receive: func(len: u32) -> result<list<u8>, error>;
    }
}

world skill {
    import filesystem: directory;  // 声明需要的 capability
    export run: func() -> result<string, error>;
}
```

#### 4.2 Resource Type —— Capability 的类型化表达

Component Model 的 `resource` 类型是 capability 的**类型安全**表达：

```wit
// 定义一个 file capability 资源类型
resource file {
    read: func(len: u32) -> list<u8>;
    write: func(data: list<u8>);
    close: func();
}

// skill 只能通过传入的 file capability 访问文件
// 不能自己创建 file —— 没有导入文件系统接口
world read-only-skill {
    import input: file;  // 只有一个只读的 file capability
    export process: func(input: file) -> string;
}
```

**为什么这比 string-based permission 安全？**

| 维度 | String-based Permission | Resource Type Capability |
|---|---|---|
| 伪造 | 可以构造任意字符串 | 不可伪造，由 runtime 管理 |
| 类型安全 | 运行时检查 | 编译时检查 |
| 范围 | 字符串可能匹配意外路径 | 只能操作传入的 handle |
| 最小权限 | 需要手动限制 | 天然最小（没有 import 就没有能力） |

---

### 五、Agent 中的 WASM Skills 架构

#### 5.1 整体架构

```
┌─────────────────────────────────────────────────────────────┐
│  Agent 主进程                                                │
│                                                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  Skill Runtime（Wasmtime / Wasmer）                    │  │
│  │                                                       │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌──────────────┐  │  │
│  │  │ Skill A     │  │ Skill B     │  │ Skill C      │  │  │
│  │  │ (.wasm)     │  │ (.wasm)     │  │ (.wasm)      │  │  │
│  │  │             │  │             │  │              │  │  │
│  │  │ capability: │  │ capability: │  │ capability:  │  │  │
│  │  │ - read /ws  │  │ - read /ws  │  │ - read /ws   │  │  │
│  │  │ - network   │  │             │  │ - write /tmp │  │  │
│  │  │             │  │             │  │              │  │  │
│  │  │ 不能:       │  │ 不能:       │  │ 不能:        │  │  │
│  │  │ - write /ws │  │ - network   │  │ - network    │  │  │
│  │  │ - read ~/.ssh│ │ - write /ws │  │ - read ~/.ssh│  │  │
│  │  └─────────────┘  └─────────────┘  └──────────────┘  │  │
│  │                                                       │  │
│  │  Host Functions（Agent 提供给 Skill 的 API）           │  │
│  │  ├── log(message: string)                             │  │
│  │  ├── read_file(path: string) → bytes                  │  │
│  │  ├── write_file(path: string, data: bytes)            │  │
│  │  └── http_get(url: string) → bytes                    │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

#### 5.2 Rust 实现：使用 Wasmtime 加载 Skill

```rust
use wasmtime::*;
use wasmtime_wasi::{WasiCtxBuilder, DirPerms, FilePerms};
use wasmtime_wasi_http::WasiHttpCtx;

/// Skill 的 capability 配置
struct SkillCapability {
    readable_paths: Vec<PathBuf>,
    writable_paths: Vec<PathBuf>,
    network_access: bool,
    max_memory: u64,       // WASM 线性内存上限
    max_cpu_time: Duration, // CPU 时间限制
}

/// 在沙箱中运行 Skill
async fn run_skill(
    wasm_path: &Path,
    capability: &SkillCapability,
) -> Result<String> {
    // 1. 创建 WASM engine（带资源限制）
    let mut config = Config::new();
    config.max_wasm_stack(2 * 1024 * 1024);  // 栈上限 2MB
    config.consume_fuel(true);                 // 启用 fuel 计量（CPU 限制）

    let engine = Engine::new(&config)?;
    let mut store = Store::new(&engine, ());

    // 2. 设置 fuel 上限（防止无限循环）
    store.set_fuel(capability.max_cpu_time.as_millis() as u64)?;

    // 3. 配置 WASI context（capability）
    let mut wasi_ctx = WasiCtxBuilder::new();

    // 只读路径
    for path in &capability.readable_paths {
        wasi_ctx.preopened_dir(
            path,
            path.to_string_lossy().to_string(),
            DirPerms::READ,
            FilePerms::READ,
        )?;
    }

    // 可写路径
    for path in &capability.writable_paths {
        wasi_ctx.preopened_dir(
            path,
            path.to_string_lossy().to_string(),
            DirPerms::READ | DirPerms::WRITE,
            FilePerms::READ | FilePerms::WRITE,
        )?;
    }

    // 网络（如果允许）
    if capability.network_access {
        wasi_ctx.enable_http();
    }

    let wasi = wasi_ctx.build();

    // 4. 加载 WASM 模块
    let module = Module::from_file(&engine, wasm_path)?;

    // 5. 创建 instance
    let instance = Linker::new(&engine)
        .define_wasi()?  // 链接 WASI
        .instantiate(&mut store, &module)?;

    // 6. 调用 skill 的 run 函数
    let run = instance.get_typed_func::<(), String>(&mut store, "run")?;
    let result = run.call(&mut store, ())?;

    Ok(result)
}
```

#### 5.3 定义 Skill 接口（WIT）

```
// skills/format-code.wit
package agent:skills;

/// 代码格式化 Skill 的接口
interface format-code {
    /// 格式化给定文件
    format-file: func(path: string) -> result<string, error>;

    /// 检查文件是否需要格式化
    check-file: func(path: string) -> result<bool, error>;
}

world format-code-skill {
    /// 需要的 capability：只能读写的目录
    import wasi-filesystem: types;

    /// 导出的功能
    export format-code;
}
```

#### 5.4 Skill 的安全配置

```toml
# .codex/skills/format-code/config.toml
[skill]
name = "format-code"
wasm = "format-code.wasm"

[capability]
# 文件系统：只读项目目录，可写临时目录
readable_paths = ["./src", "./tests"]
writable_paths = ["./src"]  # 格式化需要写回文件

# 网络：不需要
network_access = false

# 资源限制
max_memory_mb = 64
max_cpu_time_seconds = 30
```

---

### 六、与 OS 沙箱的协作

WASM 沙箱和 OS 沙箱**不冲突，而是互补**：

```
┌──────────────────────────────────────────────────────────┐
│  Agent 的双层沙箱架构                                      │
│                                                          │
│  外层：OS 沙箱（Seatbelt / Landlock / Job Object）         │
│  ├── 控制整个 Agent 进程的资源访问                         │
│  ├── 内核级强制执行                                       │
│  └── 保护宿主系统                                         │
│                                                          │
│  内层：WASM 沙箱（WASI + Component Model）                 │
│  ├── 控制第三方 Skill 的能力                              │
│  ├── Runtime 级强制执行                                   │
│  └── 保护 Agent 核心 + 隔离 Skill 之间                    │
│                                                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │  攻击场景分析                                       │  │
│  │                                                    │  │
│  │  恶意 Skill 尝试：                                 │  │
│  │  ├── 读取 ~/.ssh → WASI 无此 capability → 拒绝 ✅   │  │
│  │  ├── 无限循环 → fuel 耗尽 → 拒绝 ✅                 │  │
│  │  ├── 越权写文件 → WASI rights 不足 → 拒绝 ✅        │  │
│  │  ├── 逃逸 WASM runtime → 遇到 OS 沙箱 → 拒绝 ✅     │  │
│  │  └── 利用 runtime bug 逃逸 → OS 沙箱兜底 ✅         │  │
│  └────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
```

**纵深防御（Defense in Depth）**：
1. WASM runtime 的 capability 模型是第一道防线
2. OS 沙箱是第二道防线（即使 WASM runtime 有漏洞，也无法突破 OS 限制）
3. 即使两层都突破，agent 的 audit log 仍记录了所有操作

---

### 七、WASI 当前局限

| 局限 | 说明 | 影响 |
|---|---|---|
| **多线程** | WASM threads 标准仍在推进 | CPU 密集型 Skill 性能受限 |
| **异步 I/O** | WASI 0.3 才原生支持 | 当前需要回调模式，不够优雅 |
| **运行时兼容性** | Preview 1 和 Preview 2 不兼容 | 需要适配器转换旧模块 |
| **语言支持** | Rust/Go/C 支持好，Python/JS 有限 | Skill 开发者选择受限 |
| **性能开销** | 文件 I/O 比原生慢 2-10x | I/O 密集型 Skill 需要优化 |
| **调试** | WASM 调试工具不如原生 | Skill 开发体验待提升 |
| **标准未稳定** | WASI 1.0 尚未发布 | 生产环境需评估风险 |

---

### 八、与其他 OS 沙箱的对比

| 特性 | WASM/WASI | macOS Seatbelt | Linux Landlock | Windows Job Object |
|---|---|---|---|---|
| 隔离层级 | 用户态（虚拟机） | 内核态 | 内核态 | 内核态 |
| 粒度 | 函数/资源级 | 路径/网络级 | 路径/端口级 | 进程/资源级 |
| Capability 模型 | ✅ 原生 | ❌（白名单） | ❌（ruleset） | ❌ |
| 语言中立 | ✅ 编译为 WASM | 任意 | 任意 | 任意 |
| 启动延迟 | <1ms | ~5ms | ~5ms | ~5ms |
| 进程内隔离 | ✅ | ❌ | ❌ | ❌ |
| 可分发 | ✅ 单 .wasm 文件 | N/A | N/A | N/A |
| 文件系统控制 | ✅ preopen + rights | ✅ SBPL | ✅ PathBeneath | ❌（需 AppContainer） |
| 网络控制 | ✅ 0.2+ HTTP/Socket | ✅ | ✅ TCP 端口 | ❌ |
| 逃逸风险 | Runtime 漏洞 | 内核漏洞 | 内核漏洞 | 内核漏洞 |

---

### 九、常见陷阱

#### 陷阱 1：WASI preopen 的路径遍历

WASI 运行时会自动阻止路径遍历，但自定义 host function 不会：

```rust
// 危险：自定义 host function 不经过 WASI 的 capability 检查
fn host_read_file(path: String) -> Vec<u8> {
    std::fs::read(&path).unwrap()  // 可以读任何文件！
}

// 安全：通过 WASI preopen 访问
fn host_read_file_via_wasi(dir_fd: u32, relative_path: String) -> Vec<u8> {
    // WASI 会检查 dir_fd 的 capability 和路径范围
}
```

**原则**：所有资源访问都走 WASI 标准 API，不要添加绕过 capability 的 host function。

#### 陷阱 2：fuel 计量不是实时限制

WASM 的 fuel 计量在函数调用边界检查，不是每条指令：

```rust
// fuel 在 WASM 函数调用时扣减
// 如果 WASM 模块有一个无限循环的纯计算函数
// fuel 会耗尽，但可能延迟几十毫秒才检查
store.set_fuel(1_000_000)?;
```

**解决**：配合 `epoch interruption` 实现更及时的取消：

```rust
// Wasmtime 的 epoch 机制
engine.increment_epoch();  // 定期调用（如每 100ms）
// WASM 模块在下一个 epoch 边界被中断
```

#### 陷阱 3：内存上限不等于进程内存上限

WASM 的线性内存上限只限制 WASM 模块自身的内存，不包括：
- WASM runtime 自身的内存
- host function 分配的内存
- 缓冲区和缓存

**解决**：在进程级也设内存限制（OS 沙箱或 cgroup/Job Object）。

---

### 十、自测题

1. **WASI 的 capability 模型与 Linux 的 ACL 有什么本质区别？**
   - → ACL 基于用户身份授权，capability 基于持有的不可伪造 handle 授权。WASI 模块只能访问显式赋予的 capability

2. **为什么 WASI 的 preopen 机制能阻止 `../` 路径遍历？**
   - → WASI 运行时在 resolve 路径后检查是否在 preopen 目录范围内，`/tmp/../etc/passwd` resolve 为 `/etc/passwd`，不在 `/tmp` 范围内

3. **WASM 沙箱和 OS 沙箱为什么要组合使用？**
   - → 纵深防御。WASM runtime 可能有漏洞，OS 沙箱兜底；OS 沙箱管不了进程内的 Skill 隔离，WASM 管得了

4. **Component Model 的 `resource` 类型为什么比 string-based permission 安全？**
   - → resource handle 由 runtime 管理，不可伪造；字符串可以被构造。类型安全保证编译期检查

5. **WASM Skill 如何限制 CPU 使用时间？**
   - → fuel 计量 + epoch interruption。fuel 在函数调用边界扣减，epoch 提供更及时的中断

---

### 十一、推荐阅读与资源

| 顺序 | 资源 | 重点 |
|---|---|---|
| 1 | wasi.dev 官方文档 | WASI 规范和路线图 |
| 2 | Yuki Nakata "WASI's Capability-based Security Model" | capability 实现机制深度解析 |
| 3 | Bytecode Alliance Component Model 规范 | WIT 接口定义 + resource 类型 |
| 4 | Wasmtime 文档 + security 页面 | Rust WASM runtime 最佳实践 |
| 5 | "Capability Myths Demolished" 论文 | 理解 capability 的理论基础 |
| 6 | Codex Skills 文档 | Agent Skill 系统的产品设计 |
| 7 | wasm-skill-sandbox (GitHub) | Capability-based WASM skill 实现 |

---

### 十二、三句话总结

1. **WASI 实现了 capability-based security——WASM 模块只能访问显式赋予的 capability，路径遍历和越权访问被运行时自动阻止**
2. **Component Model 的 resource 类型是 capability 的类型安全表达——不可伪造、编译时检查、天然最小权限**
3. **WASM 沙箱和 OS 沙箱是纵深防御的两层——WASM 管进程内的 Skill 隔离，OS 沙箱兜底 runtime 漏洞**
