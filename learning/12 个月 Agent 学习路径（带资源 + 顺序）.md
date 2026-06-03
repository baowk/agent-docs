# 12 个月 Agent 学习路径（带资源 + 顺序）

按上次给的 12 个月骨架展开，每月给：**核心书/章节 → 必看 talk → 必读代码 → 必做练习 → 时间预算**。资源按"必读 → 推荐 → 可选"三档，**全部按顺序**，不要跳。

---

## Phase 0 · 起跑前 2 周（前置）

| 资源 | 类型 | 价值 |
|---|---|---|
| **John Ousterhout《A Philosophy of Software Design》** | 📕 必读 | 整本，奠定复杂度审美 |
| **Rob Pike "Concurrency Is Not Parallelism"** | 🎥 必看 | YouTube，30 分钟 |
| **Codex CLI README + ARCHITECTURE.md** | 💻 必读 | GitHub `openai/codex`，通读 |
| 选语言：Rust 或 Go | 🛠️ | 推荐 Rust（greenfield 路线）；已会 Go 可继续 |
| **Rust：The Rust Programming Language（官方书）第 1–10 章** | 📕 必读 | 仅基础够用，10 章足够上手 |
| **Go：Effective Go + Concurrency Patterns by Sameer Ajmani** | 📕 必读 | 二选一 |

**练习**：用 Rust/Go 写一个"接收 SIGTERM 后优雅退出的 HTTP server"。  
**checkpoint**：能解释 Ousterhout 的 "deep module vs shallow module" 并举例。

---

## M1–M2 · 操作系统与沙箱（最容易被跳过，最该认真）

### 必读
- 📕 **Robert Love《Linux Kernel Development》** 第 3 章（process）、第 5 章（syscall）、第 7 章（signal）
- 📕 **Michael Kerrisk《The Linux Programming Interface》** —— 不全读，挑：process、signal、fork/exec、file lock 几章
- 📕 **W. Richard Stevens《Advanced Programming in the Unix Environment》** —— 经典对照

### 沙箱专题（按 OS）
- **macOS Seatbelt**：
  - Apple 文档 `sandbox_init(3)` + Dionysus Blazakis "The Apple Sandbox" 论文（Black Hat 2011）
  - 实操：把 `sandbox-exec -p` profile 写一遍
- **Linux Landlock**：
  - 内核官方文档 `kernel.org/doc/html/latest/userspace-api/landlock.html`
  - Mickaël Salaün 在 Linux Plumbers 的几个 talk
- **Linux seccomp**：
  - kernel 文档 `Documentation/userspace-api/seccomp_filter.rst`
  - Jessie Frazelle 的 docker seccomp profile 博文
- **Windows Job Object**：
  - MSDN "Job Objects" 主页 + ProcessExplorer 实操
- **WASI / WASM**：
  - Bytecode Alliance 官方 `wasi.dev`
  - Lin Clark "WebAssembly's Road to 1.0" + WASI Preview 2 / 0.3 spec

### 必读代码
- 💻 **Codex CLI 的 `codex-rs/sandbox/`** —— 看人家怎么对接三大 OS
- 💻 **`isolate`**（GitHub `ioi/isolate`）—— 竞赛级沙箱，C 写的，几千行
- 💻 **`nsjail`** —— Google 的命名空间沙箱

### 练习
1. macOS 上用 `sandbox-exec` 让 `find /` 只能看见某目录
2. Linux 上用 Landlock + Rust 写一个"只读 /tmp"的 launcher
3. Windows 上写 Job Object 限制子进程 CPU 时间

**checkpoint**：能在三个 OS 上各自跑通"工具子进程**写不了**它不该写的文件"。

⏱️ 预算：6–8 周

---

## M3 · 并发与异步

### 必读
- 📕 **"Notes on Structured Concurrency" — Nathaniel J. Smith（trio 作者）**
  搜博文 "Notes on structured concurrency, or: Go statement considered harmful"
- 📕 **Bryan Cantrill "Is It Time to Rewrite the Operating System in Rust?"** —— talk + slides，理解 OS 视角
- 📕 **Carl Hewitt "Actor Model of Computation" 综述**
- 📕 Rust 路线：**`tokio` 官方 tutorial** + **"Async Rust" by Maciej Hirsz / "Rust for Rustaceans" Jon Gjengset 的 async 章节**
- 📕 Go 路线：**Concurrency in Go — Katherine Cox-Buday**

### 必看 Talk
- 🎥 **Eric Niebler "Working with Asynchrony Generically" (CppCon)** —— async 通用思路
- 🎥 **Jon Gjengset "Crust of Rust: Channels"** —— 通道实现细节
- 🎥 **Roman Elizarov "Structured Concurrency"** —— Kotlin 视角但理论通用

### 必读代码
- 💻 **`tokio` 的 `task::JoinSet` 和 `select!`**
- 💻 **Codex 的 `session.rs` 取消传播**
- 💻 **trio (Python)** —— `nursery` 实现

### 练习
- 实现一个**带 cancellation token、能优雅传播取消、不留 zombie task** 的并发 HTTP fetcher
- 写测试覆盖：父取消 / 子超时 / 父子同时失败

**checkpoint**：能解释 "为什么 `select!` 的未中选分支的 future 被 drop 不保证资源释放" 且能避免它。

⏱️ 预算：4 周

---

## M4 · 状态机与类型驱动设计

### 必读
- 📕 **Scott Wlaschin《Domain Modeling Made Functional》** —— 整本，最值钱的一本
- 📕 **Yaron Minsky "Effective ML"** —— 博文 + 后续 Real World OCaml 相关章节
- 📕 Rust：**"Type-Driven API Design in Rust" — Will Crichton**（YouTube）
- 📕 **"Parse, don't validate" — Alexis King**（必读博文）

### Property-Based Testing
- 📕 **John Hughes "QuickCheck" 原始论文** + **"Don't Write Tests"（Hughes）**
- 💻 Rust：**`proptest` crate** + **`bolero`**
- 💻 Go：**`gopter`** 或 **`rapid`**

### 必读代码
- 💻 **`typestate-rs` 或 sealed trait pattern 示例**
- 💻 **Kite 自己的 `RunState` 转移**（你的项目里就有，对照学习）

### 练习
- 把 M3 的并发 fetcher 改写成"非法状态不可表达"
- 给状态机写 proptest，断言不变量在任何转移序列下成立

**checkpoint**：你的状态机的非法转移在**编译期**就报错，不是运行期。

⏱️ 预算：4 周

---

## M5–M6 · LLM 工程基础（不是 prompt 工程）

### 必读
- 📕 **Andrej Karpathy "Let's build GPT: from scratch" + "Intro to LLMs"**（YouTube，两个加起来 5 小时）
- 📕 **Jay Alammar "The Illustrated Transformer" + "Illustrated GPT-2"**
- 📕 **Hugging Face NLP Course**（章节 1–5 必读，6+ 跳过）
- 📕 **Simon Willison 博客 tag `llms` 全部**（务实视角的金矿）
- 📕 **Eugene Yan 博客 "Patterns for LLM Apps"** + "Evals"

### Tool Calling / Streaming
- 📄 **OpenAI 官方 Function Calling Guide** + Structured Outputs Guide
- 📄 **Anthropic 官方 Tool Use Documentation**
- 📄 **MCP（Model Context Protocol）spec**（modelcontextprotocol.io）
- 💻 实读：`openai-python` 与 `anthropic-sdk-python` 的 streaming 实现
- 📕 **"Anthropic's Building Effective Agents"**（官方博文，必读两遍）

### Context Engineering
- 📕 **"Lost in the Middle" 论文（Liu et al.）** —— 长上下文衰减
- 📕 **"Retrieval-Augmented Generation" 原始论文（Lewis et al. 2020）**
- 📕 **Hamel Husain "Your AI Product Needs Evals"** —— 必读

### Prompt Injection / Safety
- 📕 **Simon Willison 关于 prompt injection 的系列博文**（搜 "prompt injection simonwillison"）
- 📄 **OWASP Top 10 for LLM Applications**
- 📕 **NIST AI RMF**（瞄一眼即可）

### 必读代码
- 💻 **`llm` CLI（Simon Willison）** —— 最干净的 LLM 客户端
- 💻 **`anthropic-cookbook` 的 tool_use 例子**
- 💻 **`openai-cookbook` 的 function calling 例子**

### 练习
- 用裸 HTTP（不用 SDK）实现：流式响应 + 工具调用 + 错误重试
- 给 3 个不同 provider 写统一接口（这就是 Provider Driver 雏形）

**checkpoint**：能在不看文档的情况下解释 OpenAI vs Anthropic 在 streaming tool call 时 chunk 结构的区别。

⏱️ 预算：8 周

---

## M7 · Event Sourcing 与 Replay

### 必读
- 📕 **Martin Kleppmann《Designing Data-Intensive Applications》**：
  - 第 3 章（存储引擎）、第 5 章（replication）、第 7 章（事务）、**第 11 章（流处理）必读**
- 📕 **Greg Young "CQRS Documents"**（PDF，免费）—— Event Sourcing 教父
- 📕 **Martin Fowler "Event Sourcing" + "Event Collaboration"** 博文
- 📕 **Pat Helland "Immutability Changes Everything"** —— 论文

### SQLite 深入（推荐它做 agent 存储）
- 📕 **SQLite 官方 "When To Use SQLite" + "WAL mode"**
- 📕 **"SQLite Internals" by Jay Kreibich**（O'Reilly）
- 🎥 **Richard Hipp "An Introduction to SQLite"**（多个版本，挑一个）

### 必读代码
- 💻 **EventStoreDB** —— 概念学习
- 💻 **`rusqlite` + `sqlx`** —— Rust 接入
- 💻 **Litestream**（SQLite 实时备份）—— 学 replay 友好的存储设计

### 练习
- 给 M6 的 LLM 客户端加 event log：每个请求/响应/工具调用落库
- 实现 "replay 任意历史 session" 命令

**checkpoint**：你能拿出任意一个历史 run 的 event log，**位级别** replay 出当时的状态。

⏱️ 预算：4 周

---

## M8 · Capability-Based Security

### 必读
- 📕 **Henry Levy《Capability-Based Computer Systems》**（免费 PDF，整本，1984 的书但仍是金标准）
- 📕 **Mark Miller PhD thesis "Robust Composition"**（capability OS 鼻祖）—— 挑前几章
- 📕 **"Capability Myths Demolished"（Miller, Yee, Shapiro）** —— 必读论文，纠正常见误解
- 📕 **"Object-capability model" Wikipedia + 引用文献**

### 现代实践
- 📕 **WASI Preview 2 capability model** —— 当代最干净的 capability 实现
- 📕 **Fuchsia OS Zircon handles documentation** —— Google 重新发明 capability OS
- 📕 **macaroons 论文 (Google)** —— delegatable capabilities

### 对比反例
- 📕 **POSIX ACL / RBAC / ABAC 简介**（任意 OS 安全教科书）—— 知道 capability 比这些好在哪

### 必读代码
- 💻 **Cap'n Proto rpc 的 capability passing**
- 💻 **WebAssembly Component Model 的 resource type**

### 练习
- 把 M7 的工具系统改造成 capability-based：工具收到的不是 path string，而是 file capability handle
- 故意试图"偷"一个 capability，证明你的设计阻止了

**checkpoint**：能向同事解释为什么 string-based permission 不可能做到真正的 least privilege。

⏱️ 预算：4 周

---

## M9 · Sandboxing 真正集成

把 M1–M2 学的沙箱**真的**接进 M8 的 capability 系统。

### 必读
- 📕 **Codex CLI 的 sandbox 代码**（重读，这次带着设计意图读）
- 📕 **Firejail / Bubblewrap 文档**（Linux 用户态沙箱）
- 📕 **Docker 安全模型**（不是用 Docker，是学习它的层）
- 📕 **gVisor 设计文档**（Google 用户态内核）

### 必读代码
- 💻 **`youki`**（Rust 写的 OCI runtime，比 runc 容易读）
- 💻 **`crun`** —— C 版本
- 💻 **`nsjail`** —— 简洁

### 练习
- 把 M8 的工具系统**真正**放进 OS 沙箱
- 写攻击测试：让工具尝试 read 不该 read 的文件、exec 不该 exec 的命令
- 全部应该被 kernel 拦住，**不是** prompt 拦

**checkpoint**：你能演示"即使工具代码被替换成恶意代码，也无法越权"。

⏱️ 预算：4 周

---

## M10 · Memory 分级与 RAG 进阶

### 必读
- 📕 **"Retrieval-Augmented Generation" 原论文（Lewis 2020）**
- 📕 **"Lost in the Middle"（Liu 2023）**
- 📕 **"Self-RAG"（Asai 2023）** —— 何时不检索
- 📕 **"RAPTOR: Recursive Abstractive Processing"（Sarthi 2024）**
- 📕 **Anthropic "Contextual Retrieval" 博文** —— 当代最佳实践
- 📕 **Jerry Liu (LlamaIndex) 的几篇 RAG patterns 文章**

### Memory 设计
- 📕 **Letta（前 MemGPT）论文 "MemGPT: Towards LLMs as Operating Systems"**
- 📕 **Claude Code 的 CLAUDE.md 文档**（产品视角的简洁设计）
- 📕 **Kite 自己的 memory 模块**（你的项目里就有）

### 向量检索基础
- 📕 **"Billion-scale similarity search with GPUs" (FAISS 论文)**
- 📕 **`sqlite-vec` 与 `pgvector`** 文档 —— 实践入手
- 📕 **Vespa / Qdrant / LanceDB** 任选一个深入

### 必读代码
- 💻 **`txtai`** —— 简洁的 embedding 应用
- 💻 **Aider 的 RepoMap 实现** —— 不靠 embedding 的检索范例
- 💻 **`sweep` (GitHub bot)** —— 大规模 code RAG

### 练习
- 给你的 agent 加三级 memory：trusted / diagnostic / skipped
- 每次写入必须带 evidence_class + reason
- 写一个 evaluation：相同 query 在不同 memory class 下的回答质量差异

**checkpoint**：能解释为什么 "all RAG is good" 是错的，举出 3 个不该用 RAG 的场景。

⏱️ 预算：4 周

---

## M11 · Subagent 与多 agent 委派

### 必读
- 📕 **Anthropic "Building Effective Agents"**（重读，这次重点看 workflow vs agent 那段）
- 📕 **Anthropic "How we built our multi-agent research system"**（最重要的多 agent 工程博文）
- 📕 **ReAct 论文（Yao 2022）**
- 📕 **Reflexion 论文（Shinn 2023）**
- 📕 **Voyager 论文（Wang 2023）** —— 长期任务的技能积累

### Agent 框架（读其设计，不要用）
- 💻 **AutoGen (Microsoft) 设计文档**
- 💻 **CrewAI 文档**
- 💻 **OpenAI Swarm 源码**（极简，必读一遍）
- 💻 **LangGraph 源码** —— 工程化复杂度的反例 + 正例

### 必读代码
- 💻 **OpenHands (前 OpenDevin)** —— sub-agent + sandboxing 集成最完整的开源例子
- 💻 **Claude Code 的 Team 架构源码** —— Leader/Worker + Mailbox + Team Memory，详见 [Agent Team 协调](../layer5/Agent-Team-协调.md)
- 💻 **Claude Code 的 Task tool 行为**（黑盒，通过实验观察）

### 练习
- 实现 subagent：父 run 委派 child run
- 强制 child 继承的是 **capability snapshot**，不是父 live 引用
- 测试：父 revoke 一个权限，child in-flight 还能用 snapshot 完成，但下次拿不到

**checkpoint**：你能解释为什么"父 agent 死了 child 立刻死"和"父 capability 变了 child 立刻变"是两件事，且哪个该有哪个不该有。

⏱️ 预算：4 周

---

## M12 · Long-task / Resume / Compact

### 必读
- 📕 **MemGPT 论文重读**（这次关注 paging）
- 📕 **"A Survey on Long Text Modeling with Transformers"**
- 📕 **Anthropic "Prompt Caching" 文档**（实操工具）
- 📕 **OpenAI "Reasoning models guide"** —— o-series 的长任务模式

### Checkpoint / Resume
- 📕 **Erlang OTP 的 supervision tree** —— 经典 resume 模型
- 📕 **Kubernetes Job/CronJob 的 restart policy**
- 📕 **Temporal.io 设计文档** —— durable execution 当代标杆
- 📕 **Akka Persistence 文档**

### 必读代码
- 💻 **Temporal Go SDK** —— durable workflow 怎么实现
- 💻 **Kite 自己的 compact / handoff / resume_context**（项目里就有）

### 练习
- 给你的 agent 加 compact：上下文超阈值时生成 summary，重启 turn
- 加 resume_context：跨 session 也能续上目标
- 写一个 1 小时跑完的任务，中断 5 次，验证最终结果一致

**checkpoint**：你的 agent 跨日 resume 不丢主目标。

⏱️ 预算：4 周

---

## 全程贯穿（不要等到最后）

这些主题**每月都要读一点**，不是 phase：

| 主题 | 资源 | 频率 |
|---|---|---|
| **Observability** | Charity Majors《Observability Engineering》、Honeycomb 博客 | 每周 1 篇 |
| **可读代码** | Codex / Aider / OpenHands 三选一持续读 | 每周 1 小时 |
| **失败案例** | Hacker News 上的 agent post-mortem、Twitter 上的 Karpathy/Willison | 每周浏览 |
| **学术追踪** | arXiv 的 cs.AI/cs.CL 新 paper（用 Semantic Scholar 推荐） | 每周 30 分钟 |
| **思维方式** | Ousterhout / Kleppmann / Hickey talks 反复重看 | 每月 1 个 |

---

## 推荐的学习"环境"

- **第二大脑**：用 Obsidian 或 Logseq 做笔记，按这 12 个月分文件夹
- **代码 lab**：建一个 `agent-lab/` 仓库，**每月一个子目录**，每月练习成果都进去；12 个月后你有一个真正能跑的 agent
- **阅读小组**：找 1–2 个朋友按这表同步进度，每月 1 次 1 小时讨论；独学坚持不下来
- **公开输出**：每月写 1 篇博文，把这月学的讲给"过去的自己"听。讲不清就没真学会

---

## 加速器（可选）

如果时间紧，下面三件事可以省 30% 时间：

1. **跳过 Hugging Face course 6+ 章 + 跳过所有 prompt 技巧文章**
2. **不要学 LangChain / LangGraph / LlamaIndex 的 API**，只读它们的源码学反模式
3. **把所有"AGI/对齐/哲学"内容拉黑**，对 build agent 帮助为零

---

## 最后：进度自查表

| 月份 | 自查问题 | 通过判据 |
|---|---|---|
| M2 | 我能在 macOS / Linux / Windows 上写出沙箱启动器吗？ | 三平台都跑通拒绝访问的 demo |
| M4 | 我的状态机非法转移在编译期就拒绝吗？ | 删掉 runtime check 仍然安全 |
| M6 | 我能不用 SDK 直连两家以上 provider 跑通 streaming tool call 吗？ | 不看文档 30 分钟内做到 |
| M8 | 我能把"工具拿到的不是 path string 而是 capability"演示给同事吗？ | 5 分钟内讲清并展示反例 |
| M10 | 我能解释 evidence_class 为什么必须由调用方而不是 memory 模块决定吗？ | 能反驳常见错论点 |
| M12 | 我的 agent 中断 5 次后能续上吗？ | 真实跑过一次 |

如果某月 checkpoint 没过，**不要进下一月**，回去补。

---

如果你想把这份学习路径**存成文档**（比如 `docs/learning/agent-builder-roadmap.md`，或者放到你的个人 notes），告诉我即可。也可以挑某一月（比如 M1–M2 沙箱）让我展开成**周级别的精细日程**。