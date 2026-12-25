---
type: knowledge-graph-master
abstraction_layer: 图谱层（总编辑视图）
date: 2026-07-06
course: ai-engineering-knowledge-base
tags: [AI工程, 知识图谱, 统一框架, 总编辑]
---

# 《AI Engineering Knowledge Graph》总图

> 这是整套 AI Engineering 知识库的总编辑视图。**十五本书**（原九本核心 + 审计后补齐的六本：数据、模型定制、人机协作、生产系统、人机交互、多模态）、228 个文件、约 400 个知识单元，被统一成一个理论框架、一张知识地图、一条学习路径和一张使用路由。
> 四份总编辑文档：本篇（统一框架与地图）· [编辑审计（重复/矛盾/缺失/层级）](01_编辑审计.md) · [概念依赖·学习路径·未来扩展](02_学习路径与未来扩展.md) · [使用路径与任务路由](03_使用路径与任务路由.md)

## 知识库全景

| # | 书 | 定位 | 抽象层 | 单元数 |
|---|----|------|--------|--------|
| 1 | [从零到 Agent 专家](textbook-zero-to-agent/00_INDEX.md) | 入门教材 | 技巧+方法 | 12 章 |
| 2 | [Multi-Agent 架构手册](multi-agent-patterns-handbook/00_INDEX.md) | 多体协调模式 | 方法 | 15 模式 |
| 3 | [AI 决策框架大全](decision-frameworks-guide/00_INDEX.md) | 决策工具箱 | 方法+原则 | 27 框架 |
| 4 | [LLM Design Patterns](llm-design-patterns/00_INDEX.md) | 推理与推断模式 | 方法 | 24 模式 |
| 5 | [Agent 圣经](agent-bible/00_INDEX.md) | Agent 角色入口 + 能力运行规则 | 方法 | 21 个角色卡 + 5 个生产级运行规则样板 |
| 6 | [The Laws of AI Engineering](laws-of-ai-engineering/00_INDEX.md) | Law System / 约束库 | 规律 | 102 Law |
| 7 | [The Foundation of AI Engineering](foundation-of-ai-engineering/00_INDEX.md) | 隐性知识蒸馏 | 原则+元规律 | 7 章 |
| 8 | [The Evaluation of AI Systems](evaluation-of-ai-systems/00_INDEX.md) | 评价理论 | 原则+方法 | 7 部 |
| 9 | [AI Engineering Anti-Patterns](ai-engineering-anti-patterns/00_INDEX.md) | 反面教材 | 方法+警示 | 102 反模式 |
| 10 | [The Data Foundation of AI Systems](data-foundation-of-ai-systems/00_INDEX.md) | 数据工程（补 M1） | 方法+原则 | 5 部 |
| 11 | [Model Adaptation](model-adaptation/00_INDEX.md) | 模型定制（补 M2） | 方法+原则 | 5 部 |
| 12 | [Human-AI Collaboration Foundation](human-ai-collaboration-foundation/00_INDEX.md) | 人机长期协作（补） | 原则+方法 | 10 章 |
| 13 | [AI Systems in Production](ai-systems-in-production/00_INDEX.md) | 生产部署与运维（补 M4） | 方法+原则 | 6 部 |
| 14 | [Human-AI Interaction Design](human-ai-interaction-design/00_INDEX.md) | 人机交互界面设计（补 M5） | 方法+原则 | 6 章 |
| 15 | [Multimodal Systems](multimodal-systems/00_INDEX.md) | 多模态系统工程（补 M3） | 方法+原则 | 6 章 |

（说明：**1–9 是原始核心九本，10–15 是[编辑审计](01_编辑审计.md)之后补齐的六本（数据、模型定制、人机协作、生产系统、人机交互、多模态）。** 各书正文里的"第八本/第九本/前九本"指的是它写作时的历史位置，均为当时事实；本图谱描述的是知识库当前总量——十五本，另有案例库、Agent 决策系统、[不写代码的 AI 入门](everyday-ai-guide/00_INDEX.md)、[Personal Agent 专题](personal-agent-guide/00_INDEX.md)与[Agent harness 专题](agent-harness-guide/00_INDEX.md)五个非书目模块。另：用户曾提到的"Principles"不是独立的一本，而是散布在 Foundation 第 4 章、Laws、Design Patterns 中的设计原则，见审计。）

（Law System 说明：这里的 `Laws` 指 [Law System / 约束库](laws-of-ai-engineering/00_INDEX.md)，不是把 102 条都视为同等全局公理。全局入口层优先看 [Core Laws](laws-of-ai-engineering/00_CORE-LAWS.md)、[Law Relation Graph](laws-of-ai-engineering/00_LAW-RELATION-GRAPH.md) 与 [Reference Policy](laws-of-ai-engineering/00_REFERENCE-POLICY.md)；A/B 级 Law 只在 family 或场景中引用。）

## 一、统一理论框架：整个知识库其实只有一个根

作为总编辑，最重要的发现是：**这十五本书表面上讲十五件事，实际上全部从同一个根命题派生。** 把它讲清楚，整个知识库就有了脊椎。

### 根命题（The Root）

> **AI 工程的本质，是用不可靠的概率部件，造出可靠的系统；而在这个时代，生成变得廉价，验证成为瓶颈与人类控制的席位。**

这句话里藏着整套知识库的全部基因。从它出发，用纯粹的演绎，能推出十五本书的几乎所有核心结论。下面是这棵演绎树。

### 从根命题到全部书的演绎链

```
根命题：不可靠部件 → 可靠系统 ｜ 生成廉价 → 验证稀缺
│
├─【上游前提层】喂进去的东西决定上限
│   数据质量 ← 信息守恒(垃圾进垃圾出) → 质量>数量>算法
│        （这一层 = 《Data Foundation》，补 M1，是一切方法的上游）
│
├─【地基公理层】不依赖模型、扎在数学/信息/人性上的约束
│   ├─ 信息守恒·参数事实无来源保证 ─→ 关键事实需证据 → 知识外置(RAG/工具)
│   ├─ 有可靠验证器时，验证可低于生成 → 可验证任务的委托经济学
│   ├─ 误差多步累积 ──────────────→ 分解、编排、纠错的全部理由
│   ├─ 可靠性证据有分布边界 ───────→ 能力边界判断、变化后复评
│   ├─ 古德哈特 ──────────────────→ 评价/对齐/KPI 的头号敌人
│   ├─ 校准 ──────────────────────→ 信任分配、不确定性外显
│   ├─ 复杂度累积·简单性存活 ──────→ 一切"过度设计"反模式的解药
│   ├─ 不可逆性·爆炸半径 ──────────→ 人在回路、权限、自主性边界
│   └─ 信任与可靠性校准 ────────────→ 过度信任/信任不足风险
│        （这一层 = 《Laws》作为 Law System：约束库 + Core Laws + 引用边界）
│
├─【原则层】把公理转成设计取向（少数几条元原则）
│   简单优先·风险与恢复决定审慎·边界即安全·可观测·显式·为验证而设计
│        （这一层 = 《Foundation》第4章，是公理的工程化）
│
├─【方法层】把原则落成可复用的做法
│   ├─ 推理怎么组织 → 《LLM Design Patterns》(CoT/ReAct/反思…)
│   ├─ 多体怎么协调 → 《Multi-Agent 手册》(Pipeline/Planner/委员会…)
│   ├─ 决策怎么做   → 《决策框架》(可逆性/期望值/古德哈特…)
│   ├─ 角色怎么落地 → 《Agent 圣经》(研究员/CEO/评审…)
│   ├─ 模型怎么定制 → 《Model Adaptation》(优化阶梯/微调/对齐，补 M2，方法层最上一级)
│   └─ 系统怎么在生产运转 → 《AI Systems in Production》(serving/可观测/发布/降级，补 M4)
│
├─【判断层】怎么知道造得好不好
│   《Evaluation》——因为"验证是瓶颈"，评价是整个体系的闭环
│
├─【人机层】人与系统怎么长期共事
│   《Human-AI Collaboration》——不可逆性+信任剪刀差 → 人机分工/信任校准/责任归属
│   └─ 交互界面怎么设计 → 《Human-AI Interaction Design》(政策的界面实现，补 M5)
│   └─ 非文本输入怎么治理 → 《Multimodal Systems》(感知通道的可靠性，补 M3)
│
├─【避坑层】怎么不掉进看似合理的陷阱
│   《Anti-Patterns》——方法层的镜像，负空间
│
└─【入口层】怎么从零走进来
    《从零到 Agent 专家》——技巧+方法的教学化封装
```

**这棵树是本知识库真正的统一框架。** 它揭示了一个此前分散在各书里、从未被明说的结构：**越靠上（公理/原则）越保值、越少、越抽象；越靠下（方法/技巧）越易变、越多、越具体。** 这正是《Foundation》的"五层"（技巧<方法<原则<规律<元规律）在整个知识库尺度上的体现。（补齐的四本各归其位：数据在最上游——喂进去的决定上限；模型定制在方法层最上一级——prompt/RAG 之上的最后手段；人机协作在判断与安全之间——规定人的位置与责任；生产系统在方法与判断之间——让一切在真实流量、真实故障、真实账单下持续运转。）

### 一句话统一框架

**十五本书 = 一层上游前提（Data Foundation）→ 一套 Law System 约束库（Laws：Core Laws + family/contextual Laws）→ 一组设计原则（Foundation）→ 六类落地方法（Design Patterns / Multi-Agent / 决策框架 / Agent 圣经 / Model Adaptation / Production）→ 一套判断闭环（Evaluation）→ 一块人机协作横切治理层（Human-AI Collaboration）→ 一层交互界面实现（Interaction Design）→ 一条感知输入扩展层（Multimodal Systems）→ 一面避坑镜像（Anti-Patterns）→ 一个教学入口（教材）。全部从"不可靠部件造可靠系统、生成廉价验证稀缺"这一根命题派生。**

## 二、知识地图（概念星系图）

把整个知识库的核心概念画成一张关系图。中心是根命题，向外是四个概念星系，每个星系的概念相互引力，星系之间也有桥梁。

```
                        ┌─────────────────────────────┐
                        │   根命题：不可靠→可靠         │
                        │   生成廉价 · 验证稀缺         │
                        └──────────────┬──────────────┘
                                       │
        ┌──────────────────────┬───────┴───────┬──────────────────────┐
        │                      │               │                      │
  ★信息与计算星系        ★系统与可靠星系   ★认识与判断星系        ★人机与安全星系
  ─────────────         ─────────────    ─────────────         ─────────────
  信息守恒               复杂度累积        验证>生成             信任梯度
  参数事实无来源保证       瓶颈定律          古德哈特              信任-可靠校准
  分布证据边界          反馈回路          校准/贝叶斯           人在回路
  上下文即状态          单点/冗余         证据分级              责任不可委托
  误差累积             显式失败/降级     流畅非充分证据        一切输入皆指令
  分解降难             可观测性          判断可能成瓶颈        致命三重奏
        │                   │               │                权限>自觉
        │                   │               │                      │
        └─── RAG/工具/记忆   └─ 编排/工作流   └─ 决策框架/评价       └─ 红队/护栏
             (方法投影)        (方法投影)      (方法投影)            (方法投影)
```

**读图法**：四个星系是四组相互引力的概念群，它们各自向下"投影"成具体方法（图底部）。跨星系的桥梁是知识库最有价值的连接——比如"验证>生成"（认识星系）桥接到"评价"（判断）又桥接到"人机分工"（人机星系），三者其实是一件事的三个面。

## 三、十五本书的相互关系（依赖与镜像）

```
   Data Foundation(上游前提) ──喂料给全部方法──┐
                                              ▼
        教材(入口)
          │ 教学化封装了↓
   ┌──────┴──────────────────────────────────┐
   │        方法层五书                          │
   │  Design Patterns ── Multi-Agent           │  ← 5个模式重叠(见审计)
   │        │              │                   │
   │   决策框架 ── Agent 圣经 ── Model Adaptation│  (模型定制=方法层最上一级)
   └──────┬──────────────────────┬────────────┘
          │ 建立在↓                │ 镜像↕
     ┌────┴────┐             Anti-Patterns
   Foundation  Laws               │
   (原则/隐性) (公理)             │ 避开方法层的陷阱
     │          │
     └────┬─────┘
          │ 判断闭环↓
      Evaluation ←── 检验以上一切"造得好不好"（也评价 Data 的输入侧）
```

（图未画出：《Human-AI Collaboration Foundation》是横切治理层，与 Laws 人机信任家族、Evaluation Part 5、Agent Decision System 的审批/责任边界相接，规定人在上述全部系统中的位置与责任，见其 INDEX 的"与其他书的关系"；《Human-AI Interaction Design》是它的界面实现层——政策在协作书，像素在交互书。）

**三种关系类型**：
- **派生**（纵向）：Data Foundation（上游）→ Laws/Foundation → 方法五书 → 具体应用。上层/上游是下层的"为什么/前提"。
- **镜像**（横向）：Design Patterns ↔ Anti-Patterns 是正反两面；Evaluation 是所有"造"的对照检验（输出侧），Data Foundation 是它在输入侧的镜像。
- **重叠**（需处理）：Design Patterns 与 Multi-Agent 有 5 个共享模式；多本书共享一批核心定律。详见[编辑审计](01_编辑审计.md)。

## 四、这张图揭示的、此前没说清的三件事

作为总编辑通读全库后，有三个结构性洞察是任何单本书里都没有完整表达的：

**其一，整个知识库是一个"倒金字塔"的稳定结构。** 少数公理（约 10 条真正的根定律）支撑起 102 条定律、又支撑起数百个方法和反模式。这意味着：**掌握顶端的 10 条，就能重新推导出底下的大部分。** 一个只背方法的人和一个懂公理的人，差别是前者要记数百条、后者只需记十条再推导。这是本知识库最该被传递的元结构。

**其二，"验证"是贯穿全库的隐藏主线。** 它在 Laws 里是"先判断有没有可靠验证器"、在 Foundation 里是"必须掌握的能力之首"、在 Evaluation 里是整本书、在 Anti-Patterns 里是"无评测上线"的致命错、在 Data Foundation 里是"评价输入侧"、在人机星系里是"信任的基础"。**十五本书其实都在反复讲同一件事的不同侧面：在生成廉价的时代，会判断、会构造证据、会设计验证器，是持续稀缺的核心能力。** 这条主线此前分散在各书，这里第一次被点明为贯穿全库的脊柱。

**其三，知识库的抽象层与保值期严格正相关，这本身可作为使用指南。** 读者应该按"投入与保值期成正比"来分配学习精力：把深度学习投给公理和原则（顶端，几乎不过时），把够用的熟悉给方法和技巧（底端，会重洗）。这张图的纵轴，同时也是"值得投入多少"的刻度尺。

---

**下一步**：[编辑审计](01_编辑审计.md)诚实列出重复、矛盾、缺失、层级问题；[学习路径](02_学习路径与未来扩展.md)给出概念依赖顺序、四条读者路径和未来该补的领域；[使用路径与任务路由](03_使用路径与任务路由.md)回答有具体目标/问题/系统时从哪里进入。
