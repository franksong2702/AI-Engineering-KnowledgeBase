---
type: quarterly-reevaluation-report
abstraction_layer: 运营机制（定期重估报告）
date: 2026-12-25
course: ai-engineering-knowledge-base
quarter: 2027-Q1
status: adjudicated-and-executed
tags: [AI工程, 定期重估, 方法层, Harness]
---

# 2027-Q1 方法层季度重估

> 按 [[QUARTERLY_REEVALUATION_PROTOCOL|季度定期重估协议]] 执行的第二次季度重估。计划日期 2027-01-01，经维护者同意提前到 2026-12-25，并把 Agent harness 纳入本轮范围。
> 下面的明细是裁决前的**建议**，保留原文；维护者已于 2026-12-25 裁决，执行情况见文末"裁决记录"。

## 本轮范围

- [[llm-design-patterns/00_INDEX|LLM Design Patterns]]：INDEX + 5 个家族共 22 个现行模式。3 个历史模式维持退役，不重复评估。
- [[multi-agent-patterns-handbook/00_INDEX|Multi-Agent 架构手册]]：INDEX + 16 个模式，含上季度留下的 Swarm 复看。
- 新增：Agent harness。库里原来没有对应条目，所以不是逐条重估，而是新写了 [[agent-harness-guide/00_INDEX|Agent harness 专题]]，再反查两本书和 ADS 与它有没有冲突或缺口。

每个条目回答协议的四问：推理强 100 倍、上下文与工具强 100 倍、成本降 100 倍时还成立吗？不再默认成立时，是补边界还是进历史区？

## 结论摘要

| 标签 | 条数 | 含义 |
|---|---:|---|
| KEEP | 32 | 不改 |
| BOUNDARY | 12 | 仍有用，需要补边界或改写局部 |
| HISTORY_CANDIDATE | 0 | 本轮没有新的退役候选 |
| ESCALATE | 3 | 影响 ADS、协议或跨书结构，需要维护者裁决 |

**一句话结论**：没有模式需要退役。要改的集中在三处：**审查和拆分不该默认到处加**，**多 Agent 要和同样预算的单 Agent 比**，**Swarm 已经从“几乎没有用例”变成“有公开实验、但优势主要是速度”**。

## 本季度的关键证据

| 编号 | 来源 | 说明了什么 | 局限 |
|---|---|---|---|
| E1 | [Paradigm 3，2026-11-24](https://www.paradigm3.org/research/swarms) | 总预算相同时，8 个 Agent 平均快约 6 倍、质量低约 7%；一个代码移植任务上，分段重开的单 Agent（97.0%）高于 8 个 Agent（93.2%） | 四个任务；重开对照只做了一个 |
| E2 | [Salesforce AI Research，2026-12-18](https://arxiv.org/abs/2612.31265) | 去中心化编码 swarm 与单 Agent 互有胜负，取决于模型和任务 | 预印本；多数配置只跑三次；未比较总花费 |
| E3 | [Anthropic，2026-08-13](https://www.anthropic.com/research/multiagent-systems) | 45 个 Agent 靠共享论坛找漏洞，共找到 266 个；限定在相同目录时，单位 token 的产出与独立并行相近 | 厂商自述；两组搜索范围不同 |
| E4 | [Cursor，2026-07-20](https://cursor.com/blog/agent-swarm-model-economics) | 名为 swarm，实为规划者与执行者组成的树；强模型规划、便宜模型执行 | 厂商自述；作者称是初步结果 |
| E5 | [Google Research，2026-01-28](https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/) | 可拆分任务上中心化多 Agent 提高 80.9%；顺序任务上所有多 Agent 方案下降 39%–70% | 结论依赖任务能否拆分 |
| E6 | [Anthropic 长任务 harness，2026-03-24](https://anthropic.com/engineering/harness-design-long-running-apps) | 换用更新的模型后去掉强制分段；评审只在任务超出模型稳定能力时才值得 | 个案，非对照实验 |
| E7 | [Anthropic harness 瘦身，2026-12-08](https://claude.dev/blog/unhobbling-agent-harnesses/) | 每次工具调用都审查，花费约增 89%，准确率没有提高；强制委派约增 55% | 玩具级测试，毛病是故意植入的 |
| E8 | [Claude Code 子 Agent 文档](https://code.claude.com/docs/en/sub-agents) | 默认允许子 Agent 再向下派生，最多三层 | 单一产品的默认值 |
| E9 | [多 Agent 辩论评测，2025-06 版](https://arxiv.org/abs/2502.08788) | 辩论常常不如简单的单 Agent 方法；换用不同模型能稳定改善 | 不是本季度的新证据 |

以上来源都没有在本库复现。完整的 harness 证据见[[agent-harness-guide/04_Harness现状快照_2026-12|现状快照]]。

## 候选明细 · LLM Design Patterns

| 编号 | 文件 | 条目 | 标签 | 证据（四问） | 建议动作 |
|---|---|---|---|---|---|
| B1 | 00_INDEX | 原则 5 的例子“Planner + 每步 Reflection + 出口 Judge” | BOUNDARY | 推理变强后，每步反思的收益下降而花费不变（E6、E7）。原则本身成立，例子会让人照抄 | 例子改为“Planner + 关键节点的客观检查 + 出口把关”，补一句“审查放在关键节点，不默认每步都加” |
| — | 00_INDEX | 其余 5 条原则与成本速查 | KEEP | 上季度已修订 | — |
| — | 01_推理模式 | CoT、Self-Consistency、ReAct、Self-Critique | KEEP（4） | 上季度的边界说明仍准确 | — |
| — | 02_提示结构模式 | Few-shot、Role、Structured Output、Prompt Chaining、意图澄清 | KEEP（5） | 传达口径、接口契约、可测试性和信息缺失，都不随能力消失 | — |
| B2 | 03_知识与记忆模式 | 3. Tool Use | BOUNDARY | 工具强 100 倍时，瓶颈从“会不会调用”变成“工具太多，怎么按需看到”。渐进加载和 Skill 已有公开规范，正文没有提到 | 在“未来方向”后补一条说明：工具多时按需加载定义；“怎么做”的知识用 Skill；链接到 harness 专题 |
| — | 03_知识与记忆模式 | RAG、Memory Retrieval、Context Compression | KEEP（3） | 上季度已补 agentic search 与状态外置 | — |
| B3 | 04_质量控制模式 | 1. Critic-Refine | BOUNDARY | 正文说“可嵌入任何 Agent 的输出环节”，没有说位置与频率（E6、E7） | “什么时候不要使用”补：任务在模型稳定能力之内时；对每个中间动作都审查时。优先程序检查，模型审查放在关键节点 |
| — | 04_质量控制模式 | LLM-as-Judge、Debate、Voting、Guardrails | KEEP（4） | Debate 的“真差异”硬前提与 E9 一致 | — |
| B4 | 05_编排模式 | 1. Planner-Executor | BOUNDARY | Prompt 里“每任务应≤10次工具调用”是按较弱模型定的颗粒度，会逼出过碎的拆分（E6） | 改为“每个任务有独立可验证的完成标准；颗粒度按你的模型实测，不预设调用次数” |
| — | 05_编排模式 | Map-Reduce、Routing、Orchestrator-Workers | KEEP（3） | — | — |

小计：KEEP 20（INDEX 其余内容计 1），BOUNDARY 4。

## 候选明细 · Multi-Agent 架构手册

| 编号 | 文件 | 条目 | 标签 | 证据（四问） | 建议动作 |
|---|---|---|---|---|---|
| B5 | 00_INDEX | 开篇“单 Agent 基线对照” | BOUNDARY | 没有说基线怎么定才公平。E1 显示，同预算下分段重开的单 Agent 可以胜过团队 | 补：基线要用**同样总预算**，并包含“状态写到外面、分段重开”的单 Agent；同时报告质量、花费和耗时 |
| B6 | 00_INDEX | 组合原则“每个 Executor 内嵌 Reflection + 出口加 Judge 闸门” | BOUNDARY | 同 B1 | 改为“Executor 用客观检查自验，关键节点再加模型审查” |
| — | 00_INDEX | 五条跨模式原则；选型决策树 | KEEP（2） | “上下文隔离是第一收益”“独立性是聚合的前提”仍成立。决策树里 Swarm 一行随 B10 同步 | — |
| — | 01–04 | Pipeline、MapReduce、Tree、Recursive | KEEP（4） | E5 支持“先看任务能不能拆” | — |
| B7 | 05 | Planner-Executor | BOUNDARY | 同 B4：“10 次工具调用内完成，否则继续拆” | 同 B4 |
| B8 | 06 | Hierarchical | BOUNDARY | “每过一层，信息保真度按 60-80% 折损”没有来源，也没有标注性质，违反维护手册第 4 条 | 删去数字，改为“每过一层都会丢信息”，保留“直达通道”的建议 |
| — | 07 | DynamicRouting | KEEP | — | — |
| B9 | 08 | MixtureOfExperts | BOUNDARY（排版） | 上季度加的“名称提示”插进了正文句子中间，引用符号显示成普通字符，与开头的说明也重复 | 删去重复的一段，恢复原句 |
| — | 09–13 | Reflection、Judge、Committee、Voting、RedBlueTeam | KEEP（5） | Reflection 章已强调要有客观锚点；Committee 已有硬前提（E9） | — |
| B10 | 14 | Swarm（上季度留待复看） | BOUNDARY | 见下节 | 见下节 |
| B11 | 15 | Blackboard | BOUNDARY | 公开的 swarm 实验多靠共享论坛或任务板协调（E2、E3），形态更接近黑板，而不是信息素 | 补一段：共享任务板是黑板思想的现代形态；要写清认领规则、冲突处理和停止条件 |
| B12 | 16 | 子 Agent 委派 | BOUNDARY | “默认不再派生子 Agent”作为**建议**仍稳妥，但已有主流产品默认允许多层（E8）。读者照默认配置用，会得到与本章不同的行为 | 补：先查产品默认值，再显式设层数和总数上限；委派由主 Agent 判断，不写成强制步骤（E7） |

小计：KEEP 12，BOUNDARY 8。

## Swarm 复看结论

**建议标签：BOUNDARY，不进历史区，也不升为推荐方法。**

1. **“当前生产环境的成熟用例很少”要更新。** 2026 年已有多项公开的大规模实验（E1–E4），但多为厂商自述或研究，还不能说成熟。
2. **名字对不上。** 本章讲“简单个体 + 信息素 → 涌现”。业内现在说的 swarm，多指一组能力很强的 Agent 通过任务板、代码仓库或消息自行分工，有的甚至有规划者。应在开头区分三种用法：涌现型、自组织团队、带规划者的团队。
3. **收益要说清楚。** 目前证据较稳的是**速度和搜索覆盖面**，不是同预算下的质量。E1 平均质量更低；E2 互有胜负；E3 在相同范围内单位产出相近。
4. **成本降 100 倍会怎样？** 用更多 token 换时间会更常见，但协调、重复劳动和验收不会自动消失。

建议动作：改写“为什么存在”的注和“适合解决什么问题”，补三种用法的区分与适用条件（可独立拆分、有客观验收、时间比花费重要），INDEX 决策树和成熟度同步。原有的涌现内容保留。

## ESCALATE（需要维护者裁决）

1. **ADS 查不到子 Agent 委派。** 手册称模式 16 是最常见的多 Agent 形态，但 ADS 的 20 张模式卡没有它，SIT-06 也没有推荐它，只有 SIT-09 用一句“子 Agent 上下文隔离”带过。使用 ADS 的 Agent 因此会被引向更重的方案。**建议**：新增 PAT-21，接入 SIT-06、SIT-09 和快速索引，重新生成 `_machine/*.yaml`，README 的模式卡数量 20 → 21。
2. **季度协议的范围。** 协议默认只查两本方法书，这一轮如果照做，会漏掉 harness。**建议**：把 harness 专题的 3 页正文列入默认范围；快照按自己的 `review_by` 复核，不等季度。
3. **旧正文要不要指向 harness 专题。** 本轮只在导航页加了入口。**建议**：在教材第 8 章 8.6 节后加一小段“Skills 与 hooks”，并在《人机协作》第六章“权限落在哪一层”加一个链接，各不超过几句话，不改原有定义。

## 裁决记录

2026-12-25，维护者裁决：**全部按建议执行**。

| 项 | 执行 |
|---|---|
| B1–B12 | 已执行：两本方法书共 12 处，原有模式全部保留 |
| ESCALATE-1 ADS 子 Agent 委派 | 已执行：新增 [[agent-decision-system/02_PATTERN-CARDS#PAT-21 · Sub-Agent Delegation（子 Agent 委派）\|PAT-21]]，接入 SIT-06、SIT-09 与快速索引，重新生成 YAML；两个检查脚本的预期卡片数同步为 21 |
| ESCALATE-2 季度协议范围 | 已执行：默认范围加入 harness 专题 3 页正文，快照按 `review_by` 复核；维护手册与日历样例同步 |
| ESCALATE-3 旧正文指向 harness 专题 | 已执行：教材 8.6 节加一段 Skills 与 hooks，《人机协作》第六章加一个链接 |

**本轮重估完成**（2026-12-25）。下一轮为 2027-Q2。

## 不改动声明

裁决前没有改动任何正文。裁决后的改动只限上表所列；Laws、宪法、ADS 反模式检测器与运行时约束均未改动。
