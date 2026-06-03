# Delta — Agent 知识体系文档

> 写好一个 Agent，70% 的难点不在 LLM，在系统工程；20% 在设计哲学，10% 才在 prompt 与模型。

基于 Claude Code (TypeScript) 和 Codex CLI (Rust) 的真实源码，系统化整理的 Agent 构建知识体系。

---

## 目录结构

```
docs/                          ← 知识体系（本仓库）
├── layer1/                    OS 与沙箱（6 篇）
├── layer2/                    并发与异步（5 篇）
├── layer3/                    状态机与类型驱动（5 篇）
├── layer4/                    LLM 工程（8 篇）
├── layer5/                    Agent 系统设计（7 篇）
├── learning/                  学习路径（3 篇）
├── reference/                 参考对照（2 篇）
└── strategy/                  策略文档（3 篇）

delta/                         ← 代码工程（独立目录）
├── docs/architecture.md       项目架构设计
├── Cargo.toml                 workspace root
└── crates/                    Rust crates
```

---

## Layer 1：OS 与沙箱

> 缺这一层，你的 Agent 就只能靠 prompt 自律。

| 文档 | 核心内容 |
|---|---|
| [进程线程信号](layer1/进程线程信号.md) | wait/waitpid、SIGTERM/SIGKILL、process group |
| [macOS Seatbelt 沙箱](layer1/macOS-Seatbelt沙箱.md) | `sandbox-exec`、profile DSL |
| [Linux Landlock 与 seccomp 沙箱](layer1/Linux-Landlock与seccomp沙箱.md) | ruleset、syscall filter |
| [Windows Job Object 沙箱](layer1/Windows-Job-Object沙箱.md) | nested jobs、kill-on-close |
| [WASI WASM 沙箱](layer1/WASI-WASM沙箱.md) | capability token、resource limits |
| [文件锁 原子写 fsync](layer1/文件锁-原子写-fsync.md) | flock、rename(2) 原子性 |

## Layer 2：并发与异步

> 缺这一层，你的 lifecycle 会有难以复现的 bug。

| 文档 | 核心内容 |
|---|---|
| [Structured Concurrency](layer2/Structured-Concurrency.md) | Trio、Kotlin、Rust 1.75+ |
| [Actor CSP](layer2/Actor-CSP.md) | Erlang/Akka 思路、tokio channels |
| [Backpressure](layer2/Backpressure.md) | bounded channel、drop strategy |
| [Cancellation Propagation](layer2/Cancellation-Propagation.md) | ctx cancel、cooperative vs preemptive |
| [Race Conditions in Lifecycle](layer2/Race-Conditions-in-Lifecycle.md) | happens-before、CAS、memory ordering |

## Layer 3：状态机与类型驱动

> 缺这一层，你的 Agent 会出"理论上不可能发生"的状态。

| 文档 | 核心内容 |
|---|---|
| [有限状态机正式建模](layer3/有限状态机正式建模.md) | sealed enum、exhaustive match |
| [Make Illegal States Unrepresentable](layer3/Make-Illegal-States-Unrepresentable.md) | sum types、phantom types、newtype |
| [Property Based Testing](layer3/Property-Based-Testing.md) | quickcheck、proptest |
| [Invariant 驱动设计](layer3/Invariant-驱动设计.md) | DbC（design by contract） |
| [Event Sourcing](layer3/Event-Sourcing.md) | append-only log、snapshot |

## Layer 4：LLM 工程

> 缺这一层，你只是"调 API"，不是"做 Agent"。

| 文档 | 核心内容 |
|---|---|
| [Token 经济学](layer4/Token-经济学.md) | tokenizer、BPE、context window 拆分 |
| [Streaming 协议](layer4/Streaming-协议.md) | SSE、chunk boundary、partial JSON |
| [Tool Calling 格式](layer4/Tool-Calling-格式.md) | OpenAI tools、Anthropic tool_use、Gemini parts |
| [Structured Output](layer4/Structured-Output.md) | JSON Schema、Pydantic、Zod |
| [Context Engineering](layer4/Context-Engineering.md) | sliding window、summarization、RAG 何时不用 |
| [Prompt Injection 防御](layer4/Prompt-Injection-防御.md) | system instruction 与 user data 分离 |
| [模型差异性](layer4/模型差异性.md) | sampling、temperature、top_p、seed |
| [失败模式分类](layer4/失败模式分类.md) | timeout / refusal / hallucination / loop |

## Layer 5：Agent 系统设计

> 缺这一层，你只能写出 demo，做不出产品。

| 文档 | 核心内容 |
|---|---|
| [Capability-based Security](layer5/Capability-based-Security.md) | object capabilities、不可伪造的句柄 |
| [Replay and Audit](layer5/Replay-and-Audit.md) | deterministic replay、audit log schema |
| [Subagent 多Agent协调](layer5/Subagent-多Agent协调.md) | 五种架构模式、委派模型、snapshot 继承 |
| [Agent Team 协调](layer5/Agent-Team-协调.md) | Leader/Worker、Mailbox 消息协议、Team Memory |
| [Memory 分级](layer5/Memory-分级.md) | trusted / diagnostic / skipped、provenance tag |
| [Compact and Handoff](layer5/Compact-and-Handoff.md) | summary contract、anchor 引用 |
| [Hook 系统](layer5/Hook-系统.md) | fail-closed、紧急绕过 |

---

## 学习路径

| 文档 | 内容 |
|---|---|
| [写一个 Agent 需要补足的知识体系](learning/写一个%20agent%20需要补足的知识体系.md) | 五层必修 + 进阶专题 + 思维方式 + 反模式 |
| [12 个月 Agent 学习路径](learning/12%20个月%20Agent%20学习路径（带资源%20+%20顺序）.md) | 每月核心书/章节 → 必看 talk → 必读代码 → 必做练习 |
| [12 个月骨架之外，还该补的知识](learning/12%20个月骨架之外，还该补的知识.md) | Evals、安全攻防、产品 UX、运维 SLO、成本工程 |

## 参考对照

| 文档 | 内容 |
|---|---|
| [源码实现对照：Claude Code vs Codex](reference/源码实现对照-Claude-Code-vs-Codex.md) | 11 个核心主题的逐项实现对比 |
| [Agent 测评：方法论与基准](reference/Agent测评-方法论与基准.md) | pass@k vs pass^k、LLM-as-Judge、Golden Set |

## 策略文档

| 文档 | 内容 |
|---|---|
| [如何架构一个 Agent](strategy/如何架构一个agent.md) | 六条第一性原理、顶层骨架、关键抽象、反向决策 |
| [写一个 Agent 需要多大团队](strategy/写一个%20Agent%20需要多大团队.md) | 反规模特性、按产品形态配置、必备角色 |
| [让 AI 来写 Agent 的优劣与红线](strategy/让%20AI%20来写%20Agent%20的优劣与红线.md) | 红利、陷阱、绝对红线、协作模式 |

---

## Delta 项目

项目代码位于 `../delta/`，架构设计文档：[Delta 架构设计](../delta/docs/architecture.md)
