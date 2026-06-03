# 写一个 Agent 需要多大团队

短答：**比你想的小**。Agent 项目是少数"加人加不动反而更慢"的领域之一。下面按**产品形态 → 各阶段配置 → 必备角色 → 业界参照 → 反模式**展开。

---

## 一、Agent 项目的"反规模"特性

先讲一个反直觉的事实：**agent 项目对团队规模的弹性极差**。原因有四：

1. **跨层耦合极高**：lifecycle / intelligence / UX / safety 任一改动牵动全栈，难以切片并行
2. **非确定性放大沟通成本**：普通软件"bug 复现一次"，agent 要"看 50 个 trace 才能讨论"
3. **共享心智模型权重极大**：每加一人，团队的"agent 是什么"定义就被稀释一次
4. **eval 是瓶颈**：再多人也只能等 eval 集跑完判断改动好坏

→ **结论**：Brooks 法则在 agent 项目里乘以 2。

---

## 二、按产品形态决定团队规模

| 产品形态 | 推荐人数 | 备注 |
|---|---|---|
| **个人工具 / 开源 OSS** | 1–2 人 | Aider 模式，单人可持续 |
| **小团队内部工具** | 2–4 人 | 不上 marketplace，无 multi-tenant |
| **垂直行业 SaaS（已有 PMF）** | 6–12 人 | 含运营/支持 |
| **通用 coding agent 产品（Cursor 类）** | 15–40 人 | 跨平台 + 多 surface + 商业化 |
| **平台型 agent（CC / Codex 类）** | 30–80 人 | 公司战略产品级 |
| **下一代基础设施级 agent** | 100+ | OpenAI / Anthropic 整公司支撑 |

→ **多数人想做的是前 3 档**。**3–10 人**是甜区。

---

## 三、四个阶段的最佳人员配置（推荐路径）

### 阶段 0 · 验证想法（0–3 个月）

```
1–2 个 senior 全栈工程师
```

| 角色 | 人数 | 必备技能 |
|---|---|---|
| 全栈 agent 工程师 | 1–2 | OS / 并发 / LLM 工程 / UX 直觉俱备 |

**关键**：**不要加人**。两人的最大输出比四人多。
**产出**：能跑通核心 loop 的 MVP，不可发布。

---

### 阶段 1 · 找 PMF（3–9 个月）

```
3–4 人
```

| 角色 | 人数 | 职责 |
|---|---|---|
| Agent core 工程师 | 2 | lifecycle / runtime / provider |
| Tool & UX 工程师 | 1 | 工具、UI、surface adapter |
| 评估 / 数据 工程师 ✨ | 1 | **关键**，建 eval 集 + dogfood + 失败案例库 |

**关键**：第 4 个人**必须**是 evals 角色，不是又一个写代码的。  
**反模式**：第 4 个人来做"前端"或"DevOps"——agent 还没成型，这俩没用。  
**产出**：内测可用、有数据支持的产品判断。

---

### 阶段 2 · 上线 v1（9–18 个月）

```
6–10 人
```

| 角色 | 人数 | 职责 |
|---|---|---|
| Agent core | 2–3 | runtime / lifecycle 持续硬化 |
| Tool & Plugin | 1–2 | 工具丰富 / MCP / 插件 SDK |
| UX / Surface | 1–2 | CLI / TUI / Web UI / IDE |
| **Safety & Eval** | 1 | red-team / eval 平台 / prompt injection 防御 |
| **SRE / Observability** | 1 | SLO / metrics / 告警 / on-call 设计 |
| 产品 / 设计 | 1 | UX 决策、用户研究 |

**关键**：Safety 和 SRE **必须独立角色**，不能由 core 工程师兼。  
**反模式**：上线前才加 SRE。**应该在阶段 1 就有兼任者，阶段 2 转正**。  
**产出**：production 可用，有 SLO，有 incident playbook。

---

### 阶段 3 · 规模化（18 个月+）

```
15–30 人
```

| 团队 | 人数 | 备注 |
|---|---|---|
| Core platform | 5–6 | lifecycle / 模型抽象 / 性能 |
| Tools & Skills | 3–4 | 工具生态、第三方集成 |
| Surfaces | 3–4 | CLI / IDE / Web / Mobile 各 1 |
| Safety & Trust | 2–3 | 持续 red-team + 合规 |
| Eval & Data | 2–3 | benchmark + feedback loop |
| SRE & Observability | 2 | production 运维 |
| Product / Design | 2 | PM + designer |
| DevRel / 文档 | 1–2 | 社区 / 文档 / 示例 |

**关键**：每个团队保持 **≤6 人**，超过就拆。  
**反模式**：单一 50 人大团队"做 agent"。会变成内部沟通公司。

---

## 四、必备角色 vs 兼任角色

不是每个角色都需要一个人。下表区分**必须独立** vs **可兼任**：

| 角色 | 必须独立的最早时机 |
|---|---|
| Lifecycle / runtime 主力 | **永远独立** |
| Eval & Data | **阶段 1 必须独立** |
| Safety & Security | **阶段 2 必须独立** |
| SRE / Observability | **阶段 2 必须独立** |
| UX / Design | 阶段 2 独立（之前可兼） |
| 工具 / 插件 | 阶段 2 独立 |
| 产品 PM | 阶段 2–3 |
| DevRel | 阶段 3 |
| 法务 / 合规 | 阶段 3 兼职，阶段 4 全职 |
| Sales / Support | 阶段 3+ |

**铁律**：**Eval 和 Safety 比 PM 早**。多数团队搞反顺序。

---

## 五、业界参照（公开估计 / 推断）

| 项目 | 团队规模 | 备注 |
|---|---|---|
| **Aider**（Paul Gauthier） | 1 + 社区 | 单人撑起一个有竞争力的 coding agent |
| **Cline**（前 Claude Dev） | 3–5 | VS Code 插件起家 |
| **Continue.dev** | ~10 | YC 出来 |
| **Cursor** | 4 创始人 → 现在 ~40 | 从小到大典型路径 |
| **Codex CLI**（OpenAI） | 推断 5–10 核心 | Rust 重写后精简 |
| **Claude Code**（Anthropic） | 推断 10–25 | 含模型集成、surface、eval |
| **GitHub Copilot Workspace** | 推断 30+ | Microsoft 资源 |
| **Devin**（Cognition） | 报道 ~15 | 早期 |
| **OpenHands / OpenDevin** | 100+ 开源贡献者 / ~5 核心 | 典型开源模式 |
| **Sweep / Sourcegraph Cody** | 10–20 | |

→ **5–15 人**段位已经能做出**业界第一梯队**的 agent 产品。

---

## 六、Solo 也可以做的范围（如果你是一个人）

**能做**：
- ✅ 单一目标的开源 agent（Aider 证明可行）
- ✅ 垂直工具（"只做 git commit message"、"只做 PR review"）
- ✅ 教学 / demo / 论文项目
- ✅ 内部工具 / 个人生产力

**做不了**（独自）：
- ❌ 跨平台 + 多 surface 产品
- ❌ 商业 SaaS 含运维
- ❌ 通用 coding agent 与 Cursor 正面竞争
- ❌ 复杂插件 / MCP 生态

**Solo 的最大风险**：**bus factor = 1**。生病一周，用户全跑。

---

## 七、反模式（容易踩的坑）

| 反模式 | 为什么错 |
|---|---|
| **一开始就招 10 人** | 还没找到 PMF 时，10 人 = 10 种 agent 定义 |
| **先招 DevOps / 前端，再招 core** | core 还没成型，DevOps 没东西可运维 |
| **PM 比 Eval 早** | PM 没数据决策，决策全靠 vibe |
| **Eval 是兼职** | eval 是 80% 时间的工作，兼职等于没有 |
| **Safety 上线前才考虑** | safety 是设计期决策，事后补极痛苦 |
| **Core 工程师按"前端/后端"分** | agent 是端到端，强分会破坏一致性 |
| **外包 core** | 心智模型流失，永远追不上 |
| **加人解决 latency / 质量问题** | 这俩是模型 + 架构问题，加人没用 |
| **创始团队全是 ML 背景** | 缺系统工程，lifecycle 永远做不稳 |
| **创始团队全是系统背景** | 缺 LLM 直觉，prompt / context 永远做不智能 |

---

## 八、最佳组合公式（创始团队）

**3 人创始组合（黄金配置）**：

| 人 | 强项 | 兼任 |
|---|---|---|
| **Systems Engineer** | OS / 并发 / 沙箱 / lifecycle | DevOps / SRE 早期 |
| **LLM / Product Engineer** | prompt / tool / UX / eval | PM 早期 |
| **Full-stack Engineer** | surface / 工具 / 集成 | Designer 早期 |

→ 这三人必须**互相听得懂对方的话**，否则 agent 项目活不过 6 个月。

**4 人时第 4 个应该是**：**Eval / Safety 工程师**（不是又一个 dev）。

---

## 九、给团队加人的红绿灯

每次想加人前，问这 5 个问题：

| 信号 | 解读 |
|---|---|
| 🟢 Eval 集没人维护 | 应该加人 |
| 🟢 Production incident 没人 on-call | 应该加人 |
| 🟢 Prompt injection 没人定期 red-team | 应该加人 |
| 🔴 "想推进更多 feature" | **不要加人**，是优先级问题 |
| 🔴 "想做更多 surface" | **不要加人**，是聚焦问题 |
| 🔴 "想加快开发速度" | **不要加人**，先看是不是 eval / 决策瓶颈 |

---

## 十、决策矩阵：你应该多大团队？

| 你的情况 | 推荐人数 |
|---|---|
| 个人项目，业余 | **1 人** |
| 想做开源被 100 人用 | **1–2 人** |
| 想做开源被 10 万人用 | **3–5 人 + 社区** |
| 想做收费 SaaS，垂直行业 | **6–10 人** |
| 想做通用 coding agent 创业 | **start with 3，scale to 15 in 18 months** |
| 想做下一代基础设施级 agent | **想清楚再说，至少 30 人 + 长期资金** |

---

## 十一、一句话总结

> **Agent 项目最常见的死法不是人不够，是人太多太早。**
>
> **3 个高级工程师做 12 个月，比 12 个中级工程师做 3 个月的成功率高 10 倍。**

---

## 十二、给你的具体建议

如果你正在想 build 一个 agent：

- **0–3 个月**：自己 + 最多 1 个伙伴。验证 loop。
- **3–9 个月**：加 1 个 eval/data，加 1 个 UX/full-stack。**总数封在 4**。
- **9–18 个月**：如果数据显示 PMF，扩到 8–10，**第一个加 SRE + Safety**。
- **18 个月后**：每 6 个月评估一次"加人是不是 ROI 最高的投资"。**通常不是**。

加人之前，永远先问：**这一份工作我们的 eval 集能验证它做对了吗**？如果答案是 No，先建 eval，不加人。

---

要不要我把"团队规模 + 角色配置 + 各阶段演进"也整理一份文档？比如 `docs/team-sizing-for-agent-projects.md` 或者放到你的个人 notes 里？或者你想问"具体怎么招到合适的人"这种下一步话题？