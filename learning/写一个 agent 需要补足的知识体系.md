# 写一个 agent 需要补足的知识体系

不是清单式罗列"AI/LLM 课程"，而是**按真实建造顺序**梳理。分**五层必修 → 进阶专题 → 思维方式 → 学习顺序 → 反模式**。

---

## 一、五层必修知识（按抽象层从下到上）

### Layer 1：操作系统与沙箱（最容易被忽视，但最重要）

| 主题 | 为什么必学 | 关键概念 | 文档 |
|---|---|---|---|
| **进程/线程/信号** | agent 的取消、超时、子进程清理全靠它 | wait/waitpid、SIGTERM/SIGKILL、process group |[进程线程信号](../layer1/进程线程信号.md)|
| **macOS Seatbelt** | OS 级沙箱 | `sandbox-exec`、profile DSL |[macOS Seatbelt 沙箱](../layer1/macOS-Seatbelt沙箱.md)|
| **Linux Landlock + seccomp** | Linux 沙箱 | ruleset、syscall filter |[Linux Landlock 与 seccomp 沙箱](../layer1/Linux-Landlock与seccomp沙箱.md)|
| **Windows Job Object** | Win 沙箱 | nested jobs、kill-on-close |[Windows Job Object 沙箱](../layer1/Windows-Job-Object沙箱.md)|
| **WASI / WASM** | 跨语言沙箱插件 | capability token、resource limits |[WASI WASM 沙箱](../layer1/WASI-WASM沙箱.md)|
| **文件锁、原子写、fsync** | session/memory 存储一致性 | flock、rename(2) 原子性 |[文件锁 原子写 fsync](../layer1/文件锁-原子写-fsync.md)|

→ **缺这一层，你的 agent 就只能靠 prompt 自律。**

### Layer 2：并发与异步模型

| 主题 | 为什么必学 | 关键概念 | 文档 |
|---|---|---|---|
| **Structured concurrency** | task 的取消必须可传播 | Trio、Kotlin、Rust 1.75+ |[Structured Concurrency](../layer2/Structured-Concurrency.md)|
| **Actor / CSP** | RunManager 本质是 actor | Erlang/Akka 思路、tokio channels |[Actor CSP](../layer2/Actor-CSP.md)|
| **Backpressure** | provider 流可能比 UI 快 / 慢 | bounded channel、drop strategy |[Backpressure](../layer2/Backpressure.md)|
| **Cancellation propagation** | 取消必须可达 | ctx cancel、cooperative vs preemptive |[Cancellation Propagation](../layer2/Cancellation-Propagation.md)|
| **Race conditions in lifecycle** | 终态幂等 / wait 投递 | happens-before、CAS、memory ordering |[Race Conditions in Lifecycle](../layer2/Race-Conditions-in-Lifecycle.md)|

→ **缺这一层，你的 lifecycle 会有难以复现的 bug。**

### Layer 3：状态机与类型驱动设计

| 主题 | 为什么必学 | 关键概念 | 文档 |
|---|---|---|---|
| **有限状态机正式建模** | RunState 转移正确性 | sealed enum、exhaustive match |[有限状态机正式建模](../layer3/有限状态机正式建模.md)|
| **Make illegal states unrepresentable** | 让编译器替你查 | sum types、phantom types、newtype |[Make Illegal States Unrepresentable](../layer3/Make-Illegal-States-Unrepresentable.md)|
| **Property-based testing** | 状态机覆盖太大 | quickcheck、proptest |[Property Based Testing](../layer3/Property-Based-Testing.md)|
| **Invariant 驱动设计** | 不变量在哪检查 | DbC（design by contract） |[Invariant 驱动设计](../layer3/Invariant-驱动设计.md)|
| **Event sourcing** | replay 与 audit 的基础 | append-only log、snapshot |[Event Sourcing](../layer3/Event-Sourcing.md)|

→ **缺这一层，你的 agent 会出"理论上不可能发生"的状态。**

### Layer 4：LLM 工程（不是"prompt 工程"）

| 主题 | 为什么必学 | 关键概念 | 文档 |
|---|---|---|---|
| **token 经济学** | 上下文管理的基础 | tokenizer、BPE、context window 拆分 |[Token 经济学](../layer4/Token-经济学.md)|
| **streaming 协议** | provider 流式细节 | SSE、chunk boundary、partial JSON |[Streaming 协议](../layer4/Streaming-协议.md)|
| **Tool calling / Function calling 格式** | 各家协议差异 | OpenAI tools、Anthropic tool_use、Gemini parts |[Tool Calling 格式](../layer4/Tool-Calling-格式.md)|
| **Structured output** | 工具结果可验证 | JSON Schema、Pydantic、Zod |[Structured Output](../layer4/Structured-Output.md)|
| **Context engineering** | 压缩、淘汰、检索时机 | sliding window、summarization、RAG 何时不用 |[Context Engineering](../layer4/Context-Engineering.md)|
| **Prompt injection 防御** | 工具/Web 内容污染 | system instruction 与 user data 分离 |[Prompt Injection 防御](../layer4/Prompt-Injection-防御.md)|
| **模型差异性** | 同 prompt 跨模型不一致 | sampling、temperature、top_p、seed |[模型差异性](../layer4/模型差异性.md)|
| **失败模式分类** | timeout / refusal / hallucination / loop | retry policy 设计 |[失败模式分类](../layer4/失败模式分类.md)|

→ **缺这一层，你只是"调 API"，不是"做 agent"。**

### Layer 5：Agent 系统设计模式

| 主题 | 为什么必学 | 关键概念 | 文档 |
|---|---|---|---|
| **Capability-based security** | 权限模型基石 | object capabilities、不可伪造的句柄 |[Capability-based Security](../layer5/Capability-based-Security.md)|
| **Replay & audit** | debug 与合规 | deterministic replay、 audit log schema |[Replay and Audit](../layer5/Replay-and-Audit.md)|
| **Subagent / 多 agent 协调** | 委派模型 | snapshot 继承、blast radius |[Subagent 多Agent协调](../layer5/Subagent-多Agent协调.md)|
| **Memory 分级** | trusted / diagnostic / skipped | provenance tag |[Memory 分级](../layer5/Memory-分级.md)|
| **Compact / handoff** | 长任务存续 | summary contract、anchor 引用 |[Compact and Handoff](../layer5/Compact-and-Handoff.md)|
| **Hook 系统** | 外部扩展 | fail-closed、紧急绕过 |[Hook 系统](../layer5/Hook-系统.md)|
| **Agent Team 协调** | 持久多 Agent 协作 | Leader/Worker、Mailbox、Team Memory |[Agent Team 协调](../layer5/Agent-Team-协调.md)|

→ **缺这一层，你只能写出 demo，做不出产品。**

---

## 二、进阶专题（按你想差异化的方向选）

| 方向 | 必学专题 | 文档 |
|---|---|---|
| **想做安全沙箱强的 agent** | OS 沙箱 deep dive、Sigstore/SLSA、supply chain、WASM 隔离 |
| **想做长跑型 agent** | event sourcing、CRDT、SQLite WAL、checkpoint/resume 论文 |
| **想做多 agent 协同** | 分布式共识简版、Paxos/Raft 直觉、leader election、CRDT |
| **想做 IDE 嵌入式 agent** | LSP / DAP 协议、editor protocol、incremental parsing、tree-sitter |
| **想做本地模型 agent** | llama.cpp 内部、量化、KV cache、speculative decoding |
| **想做企业版 agent** | OAuth/OIDC、RBAC/ABAC、audit log 合规、零信任架构 |

---

## 三、思维方式（最难补，但最值钱）

这一层是工程师与"系统设计者"的分水岭：

1. **"Make illegal states unrepresentable" 信仰**
   阅读：Yaron Minsky《Effective ML》、Scott Wlaschin《Domain Modeling Made Functional》。

2. **失败模式优先思维（Failure-mode-first）**
   设计时先列"这能怎么坏"，再设计能力。读 Google SRE Book + Brendan Gregg 的 systems performance。

3. **可观测性是一等公民**
   读 Charity Majors《Observability Engineering》。不可观测的系统在 production 等于不存在。

4. **契约（Contract）思维**
   每个边界都写"输入约束 + 输出保证"。读 Bertrand Meyer《Object-Oriented Software Construction》经典章节。

5. **可逆性偏好**
   在两个方案之间选择时，**永远先选可逆的**。读 Jeff Bezos 的"one-way door vs two-way door"。

6. **复杂度预算**
   每个概念都有维护成本，加之前先付预算。读 John Ousterhout《A Philosophy of Software Design》。

---

## 四、推荐学习顺序（12 个月路径）

如果你从今天开始：

| 月份 | 主题 | 产出 |
|---|---|---|
| **M1–M2** | OS / 沙箱 / 文件系统原语 | 自己写个能跑沙箱命令的小 CLI |
| **M3** | 并发模型 + structured concurrency | 用 tokio 或 trio 写个可取消的 fetch pool |
| **M4** | 状态机 + 类型驱动 | 把上面 fetch pool 改成不可表达非法状态 |
| **M5–M6** | LLM 工程基础 + tool calling | 写个最小 tool-calling loop，不要写 lifecycle |
| **M7** | Event sourcing + replay | 给你的 loop 加 audit log + 能 replay |
| **M8** | Capability-based security | 把工具权限改成 capability token |
| **M9** | Sandboxing 集成 | 把工具调用真正放进 OS 沙箱 |
| **M10** | Memory 分级 + RAG 进阶 | 加 trusted/diagnostic 记忆 |
| **M11** | Subagent + 多 agent | 加 task 委派 |
| **M12** | Long-task / resume | 加 compact + resume_context |

→ **不要打乱顺序**。跳过 M1–M4 直接做 M5 之后的人，会在 M9 之后崩溃。

---

## 五、必读 / 必看资源（精选，每类不超过 3 个）

### 书
- John Ousterhout《A Philosophy of Software Design》（复杂度管理）
- Martin Kleppmann《Designing Data-Intensive Applications》（事件、replay、一致性）
- Charity Majors et al.《Observability Engineering》

### 论文
- "Capability-Based Computer Systems" — Henry Levy（capability 模型源头）
- "Out of the Tar Pit" — Moseley & Marks（管理 state complexity）
- "Why Functional Programming Matters" — Hughes（contract / composability）

### 代码（按价值排序读）
- **Codex CLI**（Rust）—— 看 `session.rs`、`task.rs`、`sandbox/`
- **Aider**（Python）—— 看它的 git integration 与 repo map
- **OpenDevin/OpenHands** —— 多 agent 与 sandboxing
- **Continue.dev** —— IDE 集成模式
- **Mistral 的 mistral.rs / candle** —— 本地推理

### 博客 / 文章
- Anthropic Engineering Blog（最近几篇 agent 设计）
- Simon Willison 的 LLM tag（务实视角）
- Phillip Carter（Honeycomb）—— LLM observability
- Hamel Husain —— evaluation methodology

### 标准 / 规范
- Anthropic Tool Use 规范
- OpenAI Function Calling / Structured Output
- MCP（Model Context Protocol）规范
- WASI 0.3 capability model

---

## 六、反模式（节省你的时间）

### 不要花时间在以下话题（早期）

| 反模式 | 为什么 |
|---|---|
| Prompt 工程"技巧"（CoT/ToT/各种 chain-XX） | 90% 是噪音，对架构无用 |
| LangChain / LangGraph 教程 | 框架是别人的架构，学不到原理 |
| AGI / Alignment 哲学讨论 | 对 build agent 帮助为零 |
| "用 GPT 写 GPT" 类视频 | 全是表演 |
| 各家 model card / 评测 | 月月变，没积累价值 |
| AutoGPT 早期代码 | 反面教材，看一眼就够 |
| "10 个 agent 框架对比"文章 | 没有架构深度 |

### 不要陷入的认知陷阱

- "更大的模型会解决一切" —— 不会
- "等下一代模型出来再重构" —— 永远等不到
- "先做 MVP 再补架构" —— MVP 的架构就是你的最终架构
- "Python 写 prototype，Rust 写 prod" —— 大多数永远停在 prototype

---

## 七、自测 checkpoint（学完每层后问自己）

| Layer | 自测题 |
|---|---|
| 1 | 我能在 macOS 上用 `sandbox-exec` 限制一个进程**只能读**某目录吗？ |
| 2 | 我能解释为什么 `select!` 里的 future 被 drop 时未必释放资源吗？ |
| 3 | 我能用类型让"取消后再取消"在编译期失败吗？ |
| 4 | 我能在不看文档的情况下解释 Anthropic 的 tool_use 和 OpenAI 的 function call 在 streaming 时的字段差异吗？ |
| 5 | 我能解释 capability token 为什么不可伪造、和 string-based permission 的区别是什么吗？ |

每一题答不上来的层，回去补。

---

## 八、一句话总结

> **写好一个 agent，70% 的难点不在 LLM，在系统工程；20% 在设计哲学，10% 才在 prompt 与模型。**
>
> **大多数失败的 agent 项目，都是把这个比例搞反了。**

---

如果你想，我可以基于这份清单：
- 出一份**12 个月学习路径 todo（带每周交付物）**
- 或挑某一层（比如 Layer 1 沙箱或 Layer 3 状态机）展开成一份**深度学习指南**

告诉我你最想先深入哪一块。

---

## 九、源码实现对照

> 基于 Claude Code (TypeScript) 和 Codex CLI (Rust) 的真实源码，对照各主题的实现方式。
>
> 👉 完整文档：[源码实现对照：Claude Code vs Codex](../reference/源码实现对照-Claude-Code-vs-Codex.md)

| 主题 | Codex (Rust) | Claude Code (TypeScript) |
|---|---|---|
| 状态机 | 显式 Turn + TurnContext + 可重建 | React AppState + 隐式状态 |
| 权限 | Policy 文件 + AskForApproval 枚举 | ToolPermissionContext + Classifier |
| 沙箱 | **跨平台生产级**（Seatbelt/Landlock/Win） | 无（依赖外部） |
| 工具调用 | MCP + 内置工具 | **43+ 内置工具** + 插件 |
| 压缩 | **客户端可控**（3 种实现 + Hook） | API 服务端 |
| 记忆 | **两阶段管道**（提取+合并+脱敏） | 简单 CLAUDE.md |
| Hooks | 10 事件 + 深度集成 | **25+ 事件** + 3 种类型 |
| 提示词 | 多模型适配 + 模板 crate | 动态组合 + CLAUDE.md |
| 多 Agent | 基础委派 | **Swarm + Coordinator + Task** |
| 审计 | **Rollout 追踪 + OTEL** | 基础 logEvent |
| Team | 无 | **25+ 文件完整实现** |