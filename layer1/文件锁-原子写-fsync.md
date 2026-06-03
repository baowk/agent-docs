# 文件锁、原子写、fsync：Agent 存储一致性指南

### 一、为什么 Agent 必须懂这个？

你的 agent 要持久化 session、memory、audit log、配置文件。当以下场景发生时：

1. **Agent 进程被 SIGKILL** —— 正在写 session 文件，写了一半
2. **系统断电/崩溃** —— 刚写完的 memory 文件是否落盘？
3. **多个 Agent 实例并发** —— 同时写同一个 SQLite 数据库
4. **用户 Ctrl+C** —— 写到一半的文件是旧的还是新的？

**如果处理不当，你会得到**：
- 空文件（元数据更新了但数据没落盘）
- 截断文件（写了一半被中断）
- 损坏文件（部分新数据 + 部分旧数据）
- 丢失数据（以为写完了但还在 page cache 里）

**这就是 crash consistency（崩溃一致性）问题**——Agent 的存储必须在任何崩溃场景下要么是旧状态，要么是新状态，不能是"中间态"。

---

### 二、核心概念：write ≠ 持久化

#### 2.1 Page Cache —— 数据不一定在磁盘上

```
应用调用 write()
  │
  ▼
数据写入 Page Cache（内存中的缓存）
  │
  │  ← 此时 write() 已返回，应用以为"写完了"
  │  ← 但数据可能还在内存中，断电就丢！
  │
  ▼ （异步，由内核决定何时刷新）
数据从 Page Cache 写入磁盘
```

**关键理解**：

| 操作 | 数据到达位置 | 断电是否丢失 |
|---|---|---|
| `write()` | Page Cache（内存） | **会丢失** |
| `write()` + `fsync()` | 磁盘 | 不会丢失 |
| `write()` + 等待内核自动刷盘 | 磁盘（延迟 5-30 秒） | 可能丢失 |

**这是 Agent 最常见的存储 bug**：调了 `write()` 或 `std::fs::write()` 就以为数据安全了，结果崩溃后文件是空的或损坏的。

#### 2.2 fsync —— 强制刷盘

```c
int fsync(int fd);     // 数据 + 元数据 都刷到磁盘
int fdatasync(int fd); // 只刷数据（不刷访问时间等元数据）
```

```rust
use std::fs::File;
use std::io::Write;

let mut f = File::create("data.json")?;
f.write_all(b"hello")?;
f.sync_all()?;    // 等价于 fsync() —— 数据 + 元数据
// f.sync_data()?; // 等价于 fdatasync() —— 仅数据
```

**fsync 的保证**：调用返回后，数据一定在磁盘上（即使断电也不丢）。

**fsync 的代价**：磁盘 I/O 延迟（机械盘 ~10ms，SSD ~0.1-1ms，NVMe ~0.01-0.1ms）。

---

### 三、原子写：write-temp + fsync + rename 模式

#### 3.1 为什么不能直接写？

```
直接写 data.json：
  t=0: open("data.json", O_TRUNC)   ← 文件被清空！
  t=1: write("hell")                ← 写了一半
  t=2: 崩溃！
  t=3: 重启后 data.json 内容是 "hell" ← 损坏！
```

**问题**：TRUNC 模式先清空再写入，崩溃后既没有旧数据也没有新数据。

#### 3.2 原子写模式

```
原子写 data.json：
  t=0: 创建 data.json.tmp
  t=1: 写入完整新数据到 data.json.tmp
  t=2: fsync(data.json.tmp)          ← 新数据落盘
  t=3: rename("data.json.tmp", "data.json")  ← 原子替换！
  t=4: fsync(目录)                   ← 目录项更新落盘
  t=5: 崩溃后 data.json 要么是旧的，要么是新的 ← 一致性保证
```

**为什么 rename 是原子的？**

POSIX 标准规定 `rename()` 是原子操作：
- 要么旧名字还存在，要么新名字已替换
- 不存在"两个名字都存在但都指向半截数据"的中间态
- 在同一文件系统上，rename 不复制数据，只修改目录项

#### 3.3 Rust 完整实现

```rust
use std::fs::{self, File, OpenOptions};
use std::io::{self, Write};
use std::path::Path;

/// 原子写入文件：write temp → fsync → rename → fsync dir
///
/// 保证：崩溃后文件要么是旧内容，要么是新内容，不会损坏
pub fn atomic_write(path: &Path, data: &[u8]) -> io::Result<()> {
    // 1. 创建临时文件（在同一目录下，保证同一文件系统）
    let tmp_path = path.with_extension("tmp");

    {
        let mut f = OpenOptions::new()
            .create(true)
            .write(true)
            .truncate(true)
            .open(&tmp_path)?;

        // 2. 写入完整数据
        f.write_all(data)?;

        // 3. fsync —— 确保数据落盘
        f.sync_all()?;
    } // 关闭文件（close 也会 flush，但 sync_all 已经保证了）

    // 4. rename —— 原子替换
    fs::rename(&tmp_path, path)?;

    // 5. fsync 目录 —— 确保目录项更新落盘
    if let Some(parent) = path.parent() {
        if let Ok(dir) = File::open(parent) {
            let _ = dir.sync_all();  // best effort，不影响正确性
        }
    }

    Ok(())
}
```

#### 3.4 每一步的作用

| 步骤 | 作用 | 不做的后果 |
|---|---|---|
| 写入临时文件 | 新数据先不覆盖旧文件 | 直接写原文件可能损坏 |
| `fsync(临时文件)` | 新数据一定在磁盘上 | rename 后数据可能还没落盘，崩溃丢失 |
| `rename` | 原子切换到新文件 | 用 copy 替代的话中间态可能损坏 |
| `fsync(目录)` | 目录项更新落盘 | rename 的效果可能在缓存中，崩溃后回滚 |

#### 3.5 常见错误模式

**错误 1：忘了 fsync**
```rust
// 错误：write 后直接 rename，数据可能还在 page cache
fs::write(&tmp_path, data)?;   // 没有 fsync！
fs::rename(&tmp_path, path)?;  // rename 后崩溃 → 可能得到空文件
```

**错误 2：不在同一目录创建临时文件**
```rust
// 错误：临时文件在不同文件系统，rename 会变成 copy
let tmp_path = PathBuf::from("/tmp/data.json.tmp");  // 不同文件系统！
fs::rename(&tmp_path, "/workspace/data.json")?;       // 变成 copy，不原子！
```

**错误 3：忘了 fsync 目录**
```rust
// rename 完成后，目录项更新可能还在 page cache
// 崩溃后目录可能还指向旧文件（或临时文件）
// 这取决于文件系统和挂载选项，某些配置下确实会出问题
fs::rename(&tmp_path, path)?;
// 缺少：dir.sync_all()?;
```

---

### 四、文件锁：flock vs fcntl

当多个 Agent 实例或多个进程需要访问同一文件/数据库时，需要文件锁。

#### 4.1 flock() —— 建议锁（Advisory Lock）

```rust
use nix::fcntl::{flock, FlockArg};
use std::fs::File;

let f = File::open("session.db")?;

// 获取排他锁（阻塞等待）
flock(&f, FlockArg::LockExclusive)?;

// 获取共享锁（阻塞等待）
flock(&f, FlockArg::LockShared)?;

// 释放锁
flock(&f, FlockArg::LockUnblock)?;
```

**flock 特性**：

| 特性 | 说明 |
|---|---|
| 锁粒度 | 整个文件 |
| 锁类型 | 共享锁（LOCK_SH）+ 排他锁（LOCK_EX） |
| 锁性质 | **建议锁**（advisory）—— 不遵守锁的进程仍可读写 |
| 锁绑定 | 绑定到 fd，fork 后子进程继承 |
| close 行为 | 关闭任意一个指向同一文件的 fd 都释放锁 |
| NFS | 不支持 |
| macOS | 支持 |

#### 4.2 fcntl() —— POSIX 字节范围锁

```rust
use nix::fcntl::{fcntl, FcntlArg, Flock};
use std::os::unix::io::AsRawFd;

let f = File::open("session.db")?;

// 锁定字节 0-1023（排他锁）
let lock = Flock {
    l_type: nix::fcntl::FlockType::F_WRLCK,
    l_whence: nix::fcntl::Whence::SEEK_SET,
    l_start: 0,
    l_len: 1024,
    l_pid: 0,
};
fcntl(f.as_raw_fd(), FcntlArg::F_SETLKW(&lock))?;  // 阻塞等待
```

**fcntl 锁特性**：

| 特性 | 说明 |
|---|---|
| 锁粒度 | 字节范围 |
| 锁类型 | 共享锁 + 排他锁 |
| 锁性质 | **建议锁**（advisory） |
| 锁绑定 | 绑定到 (pid, inode)，不是 fd |
| close 行为 | **关闭任意指向同一 inode 的 fd 都释放所有锁**（最阴险的行为） |
| NFS | 理论上支持，实际不可靠 |
| macOS | 有已知 bug |

#### 4.3 flock vs fcntl 对比

| 维度 | flock | fcntl |
|---|---|---|
| 标准化 | BSD，非 POSIX | POSIX |
| 粒度 | 整个文件 | 字节范围 |
| 绑定对象 | fd | (pid, inode) |
| close 释放 | 关闭该 fd 时释放 | **关闭任意指向同一 inode 的 fd 时释放所有锁** |
| 锁升级 | 不可靠（可能丢锁） | 原子（共享→排他） |
| 死锁检测 | 无 | 有（EDEADLK） |
| NFS | 不支持 | 理论支持，实际不可靠 |
| SQLite 使用 | 不用 | 用（但只用排他锁） |
| Agent 推荐 | 简单场景用 | 需要字节范围锁时用 |

#### 4.4 Agent 场景：用什么锁？

| 场景 | 推荐 | 理由 |
|---|---|---|
| SQLite 数据库 | **让 SQLite 自己管** | SQLite 内部用 fcntl 实现了完整的锁协议 |
| JSON/YAML 配置文件 | flock 排他锁 | 简单场景，不需要字节范围 |
| Session 文件 | 原子写（不需要锁） | write-temp + fsync + rename 本身是原子的 |
| Audit log | 追加写 + flock 共享锁 | 多进程追加，用 flock LOCK_SH |

#### 4.5 fcntl 锁的陷阱：close 释放所有锁

这是 fcntl 最阴险的行为，也是 Agent 开发中最容易踩的坑：

```rust
// 场景：Agent 主进程持有 session.db 的 fcntl 排他锁

let db = File::open("session.db")?;
// 获取排他锁
fcntl(db.as_raw_fd(), FcntlArg::F_SETLKW(&lock))?;

// ... 某处代码打开了同一个文件
let other = File::open("session.db")?;
// 读取一些数据
let data = read_data(&other)?;
drop(other);  // 关闭 other fd
// 💥 此时 db 上的排他锁也被释放了！
// 因为 fcntl 锁绑定到 (pid, inode)，关闭任意 fd 都释放
```

**解决方法**：
1. 使用 `flock` 代替 `fcntl`（flock 绑定到 fd，不受影响）
2. 使用 SQLite（内部已处理了这个问题）
3. 使用 openat + fd 而非路径名，避免中途打开同一文件

---

### 五、Agent 存储架构实战

#### 5.1 Session 存储

```rust
/// Agent Session 的崩溃安全存储
pub struct SessionStore {
    path: PathBuf,
}

impl SessionStore {
    /// 保存 session（崩溃安全）
    pub fn save(&self, session: &Session) -> Result<()> {
        let json = serde_json::to_vec(session)?;
        atomic_write(&self.path, &json)?;
        Ok(())
    }

    /// 加载 session
    /// 保证：无论上次保存是否崩溃，要么读到完整数据，要么读到旧数据
    pub fn load(&self) -> Result<Option<Session>> {
        match fs::read(&self.path) {
            Ok(data) => {
                let session: Session = serde_json::from_slice(&data)?;
                Ok(Some(session))
            }
            Err(e) if e.kind() == io::ErrorKind::NotFound => Ok(None),
            Err(e) if e.kind() == io::ErrorKind::InvalidData => {
                // 文件损坏（不应该发生，但防御性处理）
                log::error!("Corrupted session file, resetting");
                let _ = fs::remove_file(&self.path);
                Ok(None)
            }
            Err(e) => Err(e.into()),
        }
    }
}
```

#### 5.2 Audit Log 追加写

```rust
/// Agent Audit Log 的追加写（崩溃安全）
pub struct AuditLog {
    file: File,
    path: PathBuf,
}

impl AuditLog {
    pub fn open(path: &Path) -> Result<Self> {
        let file = OpenOptions::new()
            .create(true)
            .append(true)  // 追加模式
            .open(path)?;
        Ok(Self { file, path: path.to_path_buf() })
    }

    /// 追加一条审计记录
    pub fn append(&mut self, entry: &AuditEntry) -> Result<()> {
        let line = serde_json::to_string(entry)? + "\n";

        // 追加写入
        self.file.write_all(line.as_bytes())?;

        // fsync —— 审计数据必须落盘
        // 可选：每 N 条 fsync 一次，权衡性能和安全性
        self.file.sync_all()?;

        Ok(())
    }
}
```

#### 5.3 SQLite + WAL —— Agent 的推荐存储方案

SQLite 是 Agent 存储的最佳选择，因为它**内部已经处理了所有崩溃一致性问题**：

```rust
use rusqlite::Connection;

fn open_agent_db(path: &Path) -> Result<Connection> {
    let conn = Connection::open(path)?;

    // 启用 WAL 模式
    // WAL = Write-Ahead Logging
    // - 写操作追加到 WAL 文件，不直接修改主数据库
    // - 读操作可以和写操作并发
    // - checkpoint 时将 WAL 合并到主数据库
    conn.execute_batch("PRAGMA journal_mode=WAL;")?;

    // 启用 full fsync（最安全的模式）
    // - 每次事务提交都 fsync
    // - 保证崩溃后数据不丢
    // - 代价：写入性能降低
    conn.execute_batch("PRAGMA synchronous=FULL;")?;

    Ok(conn)
}
```

**SQLite WAL 模式的工作原理**：

```
┌────────────────────────────────────────────────────────┐
│  SQLite WAL 模式                                        │
│                                                        │
│  主数据库文件 (db.sqlite)                                │
│  ├── 旧数据（只读）                                     │
│  └── checkpoint 后才更新                                │
│                                                        │
│  WAL 文件 (db.sqlite-wal)                               │
│  ├── 新写入的数据（追加）                                │
│  ├── 事务 1 的修改                                      │
│  ├── 事务 2 的修改                                      │
│  └── ...                                               │
│                                                        │
│  读取：                                                 │
│  ├── 先查 WAL（有更新数据就用 WAL 的）                   │
│  └── WAL 没有再查主数据库                               │
│                                                        │
│  写入：                                                 │
│  ├── 追加到 WAL 文件（不修改主数据库）                   │
│  ├── fsync WAL 文件                                     │
│  └── 事务完成                                           │
│                                                        │
│  Checkpoint：                                           │
│  ├── 将 WAL 合并到主数据库                              │
│  └── 截断 WAL 文件                                      │
│                                                        │
│  崩溃恢复：                                             │
│  ├── WAL 文件存在 → 重放 WAL 中的已提交事务             │
│  └── WAL 中的未提交事务 → 忽略                          │
│  → 保证：崩溃后数据库状态一致                           │
└────────────────────────────────────────────────────────┘
```

**SQLite synchronous 模式对比**：

| 模式 | fsync 频率 | 崩溃安全性 | 性能 |
|---|---|---|---|
| OFF | 从不 | 可能损坏整个数据库 | 最快 |
| NORMAL | checkpoint 时 | 应用崩溃安全，系统崩溃可能丢失最近事务 | 快 |
| FULL | 每次事务提交 | 应用崩溃 + 系统崩溃都安全 | 较慢 |
| EXTRA | 每次事务 + 额外检查 | 最安全 | 最慢 |

**Agent 推荐**：`synchronous=FULL`——审计日志和 session 数据不能丢。

---

### 六、跨 OS 注意事项

| 问题 | Linux | macOS | Windows |
|---|---|---|---|
| rename 原子性 | 同一文件系统上原子 | 同一文件系统上原子 | 同一卷上原子（MoveFileEx） |
| flock | 支持 | 支持 | 不支持（用 LockFileEx） |
| fcntl 字节范围锁 | 支持 | 有已知 bug | 不支持（用 LockFileEx） |
| fsync | 支持 | 支持 | 支持（FlushFileBuffers） |
| fdatasync | 支持 | 不支持（等价于 fsync） | 不支持 |
| NFS 上的锁 | 不可靠 | 不可靠 | N/A |
| 文件系统默认挂载选项 | 可能不 fsync | 通常安全 | 通常安全 |

**macOS 特殊注意**：
- `fdatasync` 不存在，`fcntl(F_FULLFSYNC)` 才能保证真正落盘（HFS+/APFS 的写回缓存很激进）
- SQLite 在 macOS 上用 `F_FULLFSYNC`，比普通 `fsync` 更安全但更慢

**Windows 原子写**：
```rust
// Windows 上没有 rename 的原子替换
// 需要用 MoveFileEx + MOVEFILE_REPLACE_EXISTING
#[cfg(target_os = "windows")]
fn atomic_write_windows(path: &Path, data: &[u8]) -> io::Result<()> {
    let tmp_path = path.with_extension("tmp");

    {
        let mut f = File::create(&tmp_path)?;
        f.write_all(data)?;
        f.sync_all()?;
    }

    // Windows 上用 std::fs::rename 也是原子的
    fs::rename(&tmp_path, path)?;

    if let Some(parent) = path.parent() {
        if let Ok(dir) = File::open(parent) {
            let _ = dir.sync_all();
        }
    }

    Ok(())
}
```

---

### 七、常见陷阱汇总

### 陷阱 1：std::fs::write 不保证崩溃安全

```rust
// 错误：以为 write 完就安全了
std::fs::write("session.json", &data)?;
// 如果此时崩溃，文件可能为空或损坏

// 正确：使用原子写
atomic_write(Path::new("session.json"), &data)?;
```

### 陷阱 2：fcntl 锁被无关 close 释放

```rust
// 详见 4.5 节
// 解决：用 flock 或 SQLite
```

### 陷阱 3：在 /tmp 创建临时文件再 rename

```rust
// 错误：/tmp 和 /workspace 可能在不同文件系统
let tmp = PathBuf::from("/tmp/session.json.tmp");
fs::write(&tmp, &data)?;
fs::rename(&tmp, "/workspace/session.json")?;  // 跨文件系统 → 变成 copy！

// 正确：临时文件在同一目录
let tmp = path.with_extension("tmp");  // 同一目录 → 同一文件系统
```

### 陷阱 4：SQLite 用 OFF 模式追求性能

```sql
-- 危险：崩溃可能损坏整个数据库
PRAGMA synchronous=OFF;

-- 正确：Agent 数据不能丢
PRAGMA synchronous=FULL;
```

### 陷阱 5：忘了处理损坏文件

```rust
// 原子写保证不会损坏，但以下场景仍可能损坏：
// 1. 磁盘故障
// 2. 内核 bug
// 3. 用户手动编辑

// 必须有损坏检测和恢复
pub fn load(&self) -> Result<Option<Session>> {
    match fs::read(&self.path) {
        Ok(data) => Ok(Some(serde_json::from_slice(&data)?)),
        Err(e) if e.kind() == io::ErrorKind::NotFound => Ok(None),
        Err(e) if e.kind() == io::ErrorKind::InvalidData => {
            // 防御性处理：损坏时重置而非崩溃
            log::error!("Corrupted file, resetting: {}", self.path.display());
            let _ = fs::remove_file(&self.path);
            Ok(None)
        }
        Err(e) => Err(e.into()),
    }
}
```

---

### 八、自测题

1. **为什么 `write()` 返回后数据不一定在磁盘上？**
   - → write 只把数据写入 page cache（内存），内核异步刷盘。断电丢失

2. **原子写模式的 5 个步骤是什么？每步不做的后果？**
   - → 创建临时文件 → 写数据 → fsync（不做到话数据可能在缓存中） → rename（不做到话直接写可能损坏旧文件） → fsync 目录（不做到话 rename 可能回滚）

3. **flock 和 fcntl 的最大区别是什么？**
   - → flock 绑定到 fd，fcntl 绑定到 (pid, inode)。fcntl 关闭任意 fd 都释放所有锁

4. **为什么 SQLite WAL 模式适合 Agent 存储？**
   - → 读写并发、崩溃恢复自动重放、内部处理了所有一致性问题

5. **为什么临时文件必须和目标文件在同一目录？**
   - → rename 在不同文件系统上变成 copy（非原子），同目录保证同一文件系统

6. **macOS 上 `fsync` 和 `F_FULLFSYNC` 的区别？**
   - → macOS 的 fsync 不保证数据真正落盘（只到磁盘缓存），F_FULLFSYNC 才保证。SQLite 在 macOS 上用 F_FULLFSYNC

---

### 九、推荐阅读与资源

| 顺序 | 资源 | 重点 |
|---|---|---|
| 1 | SQLite "Atomic Commit" 文档 | 崩溃一致性的教科书级实现 |
| 2 | 0xkiire "Crash Consistency: fsync, rename, and Durable Writes" | 原子写模式完整解析 |
| 3 | apenwarr "Everything you never wanted to know about file locking" | flock/fcntl/lockf 所有坑 |
| 4 | LWN "A way to do atomic writes" | Linux 内核级原子写提案 |
| 5 | SQLite WAL 模式文档 | WAL 原理和配置 |
| 6 | `fs2` crate (Rust) | 跨平台文件锁 |
| 7 | `atomicwrites` crate (Rust) | 原子写 Rust 封装 |

---

### 十、三句话总结

1. **write() ≠ 持久化——数据在 page cache 中，必须 fsync 才能保证落盘**
2. **原子写模式（write temp → fsync → rename → fsync dir）保证崩溃后文件要么是旧状态要么是新状态**
3. **Agent 存储首选 SQLite + WAL + synchronous=FULL——它内部处理了所有崩溃一致性问题，你不需要自己造轮子**
