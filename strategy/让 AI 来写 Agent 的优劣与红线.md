# 让 AI 来写 Agent 的优劣与红线

这是一个**递归讽刺**的问题：用 AI 写 AI agent。它有真红利、有真陷阱、有几条不能越的红线。下面分**五段**讲：能用的地方 → 不能用的地方 → 绝对红线 → 协作模式 → 检测堕落。

---

## 一、AI 真正擅长的（放心用）

这些场景下 AI 写得比人快、还差不多准：

| 任务类型 | 为什么 AI 行 | 例子 |
|---|---|---|
| **样板 / scaffolding** | 模式化、无创造性 | provider driver adapter、HTTP handler 框架 |
| **DTO / schema 定义** | 纯结构化 | tool 参数类型、event payload 类型 |
| **简单工具实现** | 模式重复 | read / grep / list 类工具 |
| **migration / 转换脚本** | 一次性、可验证 | 数据格式升级、字段重命名 |
| **文档 / 注释 / README** | AI 拿手 | API 文档、模块说明 |
| **测试用例的"扩展"** | 给定一个测试，生成 20 个变体 | edge case 枚举 |
| **既定模式的批量重构** | 给样板 + 范围 | "把所有 handler 加上 traceId 参数" |
| **跨语言 / 跨框架翻译** | AI 擅长映射 | Python → Go 转译参考实现 |
| **日志 / 错误消息文案** | 文字工作 | error string、help text |
| **第三方 SDK 集成** | 文档量大、模式化 | OpenAI/Anthropic SDK 接入 |
| **配置 schema** | 结构化 | TOML/JSON config 定义 |

→ **判断标准**：**任务越接近"模式重复"，AI 越能用；越接近"判断不变量"，越不能用**。

---

## 二、AI 容易做错且后果严重的（必须人主导）

这些地方 AI 写出来**看起来对、跑起来对、但 6 个月后崩溃**：

| 任务 | AI 的典型错法 | 后果 |
|---|---|---|
| **Lifecycle 状态机** | 加新状态而不考虑全局不变量 | 终态幂等被破坏 |
| **取消传播** | 写"看起来取消了"的代码 | leak runtime / zombie task |
| **并发 / async** | 看似合理实则有竞态 | 偶发难复现 bug |
| **权限边界** | "让它跑起来"先于"让它安全" | capability 静默放宽 |
| **沙箱 profile** | 抄网上的不完整模板 | 漏洞百出 |
| **回退路径 (fallback)** | AI 极爱加"安全兜底" | 把 fail-closed 改成 fail-open |
| **错误分类** | 把 fatal 误判 retryable | 错误循环 |
| **写 lock / 互斥** | 局部正确但全局死锁 | production hang |
| **日志 / PII 处理** | 不知道什么不能记 | 合规事故 |
| **prompt 工程** | 写出"听起来对"的 prompt | 模型行为漂移 |
| **eval 集** | 生成"模型自己答得对"的题 | 评估失效 |
| **架构决策代码** | 不知道这次决策影响哪 5 个文件 | 偷偷违反 invariant |
| **跨模块边界改动** | 走最短路径 = 打穿边界 | 包依赖图劣化 |
| **删除"看起来没用"的代码** | 不懂为什么有 | 删掉关键 invariant 检查 |

→ **共同点**：这些都需要**全局不变量直觉**，而 AI 只有**局部模式匹配**。

---

## 三、绝对红线（这些事 AI 不能做，哪怕看起来能）

这是**不能商量的禁止区**。违反一条，6 个月内代码必定腐烂：

### 🚫 红线 1：让 AI 自主决策状态机转移规则
- 状态 / 转移 / 不变量必须人画在白板上
- AI 只能**实现**已定义的状态机，不能**定义**它

### 🚫 红线 2：让 AI 写权限引擎 / capability 系统的核心
- capability check、permission resolution、escalation 这三处必须人审到行
- AI 写适配器可以，写决策逻辑禁止

### 🚫 红线 3：让 AI 写沙箱 profile
- macOS seatbelt / Linux seccomp / WASI capability
- AI 抄来的模板**永远有漏洞**，必须 OS 专家审

### 🚫 红线 4：让 AI 决定"添加 fallback 路径"
- AI 默认审美是"让它别挂"
- 而 agent 的正确审美是"挂了告诉我，别静默兜底"
- 任何 fallback PR 都需要架构师签字

### 🚫 红线 5：让 AI 写 agent 自己使用的 prompt
- 递归风险：AI 写 prompt 让另一个 AI 跑
- AI 写的 prompt 偏向"AI 听得懂的话"，不是"产品要的行为"
- prompt 改动必须走 eval gate，AI 不能直接提

### 🚫 红线 6：让 AI 写 eval 集
- 模型会"知道"AI 出题的偏好
- 模型会"暗合"AI 的语料分布
- 结果：eval 跑分虚高、production 翻车
- Eval 必须人写 + 真实用户行为采样

### 🚫 红线 7：让 AI 重构核心 lifecycle / orchestrator 模块
- 这些模块的复杂度是**故意的**
- AI 看到"复杂 = 该简化"，但简化会破坏 invariant
- 这种模块永远只准小范围、严格 review 的改动

### 🚫 红线 8：让 AI 决定什么进日志、什么脱敏
- 合规事故的源头
- PII / token / credential / user content 边界必须人定

### 🚫 红线 9：让 AI 自主跨包 / 跨边界改动
- AI 喜欢走最短路径
- 最短路径常常 = 违反 layering / 引入循环依赖
- 跨包改动必须人 review **包依赖图**

### 🚫 红线 10：让 AI 决定什么是 production-ready
- "测试都过了"≠ ready
- 真正的 ready 标准（SLO、eval 通过率、red-team 通过率）只有人能拍板

---

## 四、AI 写 Agent 的"递归风险"（特别警告）

用 AI 写 agent 有**普通 AI 编程没有的特殊陷阱**：

| 陷阱 | 解释 |
|---|---|
| **AI 不理解 agent runtime 是它自己的同类** | 它假设的"AI 行为"和实际部署的模型不一致 |
| **AI 倾向把 agent 写成"和我聊天的助手"** | 但 production agent 是 headless / scriptable 的 |
| **AI 倾向加更多 prompt 引导** | 而正确方向常常是更少 prompt + 更多工具 |
| **AI 把自己的失败模式投射到 agent 设计** | "我有时会幻觉，所以加个 self-check"——结果是无限循环 |
| **AI 写的 prompt 让另一个 AI 执行，行为反馈链很长** | 一个 PR 改的是字符串，影响的是运行时分布 |
| **AI 把 prompt 当代码写** | 而 prompt 是配置 + 行为契约，不是代码 |
| **AI 写"智能"工具** | "让模型自己判断要不要写"——结果是不可预测 |

→ **结论**：**让 AI 写 agent 时，prompt / lifecycle / 安全 三块必须人独立思考，不能被 AI 的"建议"带偏**。

---

## 五、安全的协作模式（怎么用才对）

不是"用不用 AI"，是"**怎么把 AI 限制在它擅长的范围**"。下面是经过验证的协作模式：

### 模式 A：人定接口，AI 填实现

```
人：写好 trait / interface / type signature + 不变量注释
AI：在不改 signature 的前提下实现
人：review 实现是否真满足 invariant
```
适用：90% 的常规代码。

### 模式 B：人写 1 个范例，AI 复制 N 个

```
人：手写第一个 provider driver（OpenAI），写到完美
AI：照样子写 Anthropic / Gemini / 本地模型 driver
人：diff review 而不是从头读
```
适用：模式化批量代码。

### 模式 C：AI 提案，人决策，AI 执行

```
AI：给 3 个方案 + 优缺点
人：选一个、提附加约束
AI：实现
人：审 invariant
```
适用：边界设计、API 设计。

### 模式 D：人写不变量测试，AI 写实现

```
人：先写 property test / invariant assertion
AI：写让测试通过的实现
人：审是否"作弊通过"
```
适用：状态机、并发原语。

### 模式 E：AI 写文档 / 注释 / 解释

```
AI 全权负责
人：读一遍校对
```
适用：README、API doc、error message。

### 反模式：让 AI "全权负责" 一个 PR

```
AI：从读 issue 到写代码到自测全自动
人：只看 CI 绿
```
→ **agent 项目里这种模式必然导致架构腐烂**。CI 不能验证 invariant。

---

## 六、如何检测 AI 已经悄悄毁了你的 codebase

10 个"中毒症状"。一周做一次 audit，命中任何一条立刻刹车：

| 症状 | 解读 |
|---|---|
| 1. 同一概念出现两个名字 | AI 不知道既有命名 |
| 2. fallback 路径变多了 | AI 在加兜底 |
| 3. 测试数量爆涨但覆盖关键不变量没增加 | test theater |
| 4. 权限检查在多个地方出现 | capability 边界被绕开 |
| 5. interface 越长越宽 | 边界被打穿 |
| 6. 出现大量 `// TODO: handle this case` | AI 留的债 |
| 7. 出现 `if err != nil { /* ignore */ }` 类沉默 | AI 想让它跑 |
| 8. import 图新增循环 | AI 走捷径 |
| 9. prompt 字符串散落多处 | 没有统一 prompt 管理 |
| 10. 同一逻辑两个实现 | AI 不知道已有实现 |

→ **每一项都是"AI 写的代码越多，发生概率越高"**。

---

## 七、量化建议：AI 在 Agent 项目里的合理占比

经验值（不是科学，但反复观察到）：

| 阶段 | 推荐 AI 写代码占比 | 注意 |
|---|---|---|
| **架构 / 设计** | 0–5% | AI 只能列方案，不能拍板 |
| **核心 lifecycle / runtime** | 5–15% | 只用模式 A/D |
| **权限 / 沙箱 / 安全** | 0–10% | 只用模式 A，人审到行 |
| **工具实现** | 30–60% | 模式 A/B 主力 |
| **provider driver / adapter** | 50–70% | 模式 B 大量 |
| **测试样例扩展** | 40–60% | 注意 test theater |
| **文档 / 注释** | 70–90% | 模式 E |
| **migration / 一次性脚本** | 60–80% | 反正不长期维护 |
| **配置 schema / 样板** | 60–80% | 模式 A |
| **整体平均** | **30–40%** | 超过 50% 风险高 |

→ **"全 AI 写"是神话。100% AI 写出来的 agent codebase 在 6 个月内必腐烂**。

---

## 八、一个常被忽视的事实

> **AI 写 agent 时最危险的不是它写错，而是它把"什么是好 agent 架构"这件事的判断权偷偷接管过去。**

举个具体例子：

- 你说"加一个 retry"
- AI 写出"3 次指数退避 + 失败后 fallback 到默认值"
- 你 merge 了
- **你没意识到**：你的 agent 从此就有了"静默兜底"
- 6 个月后某个 production incident 找不到根因，因为日志里没有失败记录

**这一类决策侵蚀**是 AI 在 agent 项目里**最难察觉、最致命**的损害。

---

## 九、给你的具体行动建议

如果你要 AI 大量参与你的 agent 开发：

1. **建一份 `AGENTS.md`**（或类似），把这些红线写进去，让 AI 每次都读
2. **每月一次"AI 写代码占比 audit"**，看上面那 10 个症状
3. **关键模块加"AI ban label"**：repo 里某些目录 PR 必须人写，禁止 AI 主导
4. **架构 / lifecycle / prompt 改动走特殊流程**：必须有人写 RFC + 决策记录
5. **让 AI 自己做"AI 红线 self-review"**：每次 PR 让另一个 AI 实例对照红线 checklist 审一遍
6. **保留一个"人独立写"的核心团队成员**：不依赖 AI、能完整推理 invariant 的人，**不能少于 1 个**

---

## 十、一句话总结

> **AI 是优秀的施工队，但永远不是合格的总建筑师。**
>
> **让 AI 写 80% 的砖，让人画 100% 的图——agent 项目才不会塌。**

---

要不要我把"AI 协作模式 + 红线 + 检测 checklist"做成一份可直接放到你 repo 的 `AGENTS.md` 模板？还是想继续展开某一条（比如"让 AI 写 prompt 的具体危险"或"AI 写并发代码的典型陷阱"）？