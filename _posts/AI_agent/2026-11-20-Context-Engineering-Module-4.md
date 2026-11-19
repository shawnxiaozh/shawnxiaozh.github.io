---
layout: post
title: "Context Engineering · Module 4"
date: 2026-11-20 12:00:00 +0800
tags: [ai-agent, context-engineering]
excerpt: "Module 4 笔记：agentic memory——事实 / 规则 / 产物三类记忆，读记忆、写记忆的两阶段，
以及怎么评估 memory 对用户体验的影响 — Module 4 notes in one place."
---

<div class="lang-zh" lang="zh" markdown="1">

> DeepLearning.AI × Chroma｜Context Engineering 课程 Module 4（Agentic Memory）的
> 模块介绍、各节视频笔记、模块总结和课程收尾（不含 lab）

## 从 Module 3 到 Module 4
Module 3 解决的是 **right format**：用一组 context management 操作，
让 agent 在复杂多步任务里自己管理上下文。其中把数据从上下文窗口**卸到 scratchpad**
是关键一步——tool 输出、查询计划的原文都能留着以后用。
但 scratchpad 是**短期存储**：只装原始数据，只活一次运行、一个 session。

Module 4 只盯 **right time**：构建一种新的数据源——**memory**，
作为精选上下文的**长期存储**，在 agent 需要时及时取回。

## Module 4 学了什么

```mermaid
flowchart LR
    H["Message history<br/>JSONL 原始记录"] -->|"session 空闲后<br/>写入 hook"| P1["Phase 1<br/>抽取 / 摘要成候选记录"]
    P1 --> P2["Phase 2<br/>和旧记忆比对"]
    P2 -->|"ADD / UPDATE / NO-OP"| V["Vector store<br/>memory 记录"]
    A["Agents.md"] -->|"session 开始时 hook 加载"| W["上下文窗口"]
    V -->|"search_memory tool<br/>行动前读"| W
    H -.->|"grep 兜底"| W
```

- **什么值得记**：关于用户的**事实**、做事的**规则**、调用慢或贵的工具得到的**产物**。
- **怎么存**：在 vector store 里存成结构化记录，**数据 + metadata**。
  用上一模块的抽取和摘要来精选内容，加上来源、时间戳等标签，方便过滤和排序。
- **怎么更新**：新记录和旧记录比对，覆盖过时信息、避免重复。

贯穿全模块的例子是一个**邮件助手**：在处理你的邮件时，慢慢了解你、你的同事和你的项目。
Context management 让 agent **不会越用越差**，memory 让它**越用越好**。

## 各节笔记

| # | 视频 | 一句话 |
|---|---|---|
| 1 | [Introduction to Agentic Memory](#m4-zh-01) | 从短期的 scratchpad 到长期的 memory：精选数据、存进 vector store、跨 session 保留 |
| 2 | [Example: Email Agent](#m4-zh-02) | 邮件助手的四个数据源；今天问过的问题，明天靠 memory 不用再问 |
| 3 | [Reading Memories](#m4-zh-03) | 行动前读；Agents.md 常驻、vector store 按需搜；metadata 决定排序 |
| 4 | [Writing Memories](#m4-zh-04) | session 空闲后两阶段写入：抽取候选，再 ADD / UPDATE / NO-OP |
| 5 | [Evaluating Agentic Memory](#m4-zh-05) | 复用前几模块的组件 eval；用追问次数、负面情绪、消融看用户体验 |
| 6 | [Guest Speaker Drew Breunig (Part 4)](#m4-zh-06) | 把任务定义和实现分开；GEPA 自动优化 prompt；学会拆 agent |

<a id="m4-zh-01"></a>

## 01 Introduction to Agentic Memory

### 回顾：scratchpad 做了什么
Module 3 之前，agent 只**读**数据源（网站、代码库、数据库），从不写。
Scratchpad 不一样，agent 会往里**写**——把放不下、
或和当前任务无关但值得留着的数据移出上下文。

- **剪枝**用它：抽取 hook 只留相关部分，全文存进 scratchpad；以后要别的部分直接读回，
  不用再搜。
- **压缩**用它：摘要可能丢掉查询计划这类关键事实，scratchpad 在上下文外记下每一步，
  压缩改不了它。

### Scratchpad 的三个局限
设想一周后你追问研究 agent：「再查查和那位学者合编 2018 年那本书的人。」
那个名字其实在上周的搜索结果里。

| 局限 | 后果 |
|---|---|
| **短期**：只活一个 session，模型本身无状态 | 新 session 从头重建上下文：每次搜索加延迟、费 token、付费 API 要钱，用户还得反复解释 |
| **是文件**：就算跨 session 留着，也只是 Markdown / JSON 平面文件 | 不支持语义搜索之类的策略，agent 只能 grep |
| **是原始数据**：没有组织、排序，也没标出重点 | 「搜得到」和「用得上」是两回事，原始数据不好用 |

### Memory = 精选数据 + vector store + 跨 session
- 平面文件换成 **vector store**，原始数据换成**精选数据**。
- 每条记录只装早先 session 里**值得保留**的信息，而且**单独拿出来也看得懂**，
  不依赖周围的对话。
- 研究 agent 的例子：上周的记忆里有一条那本 2018 年书的简短摘要，写着编者、书名、年份。
  就算摘要里写的是缩写「Eds」而不是 editors，语义搜索也能找到。

### Memory 在 harness 里的位置
Tool 和 hook 是 harness 里检索、管理上下文的组件，而 harness 也可以有**自己的数据源**。
和 scratchpad 一样，memory 是 harness 读写的数据源：

- **Scratchpad**：session **内**的短期存储。
- **Memory**：session **之间**的长期存储。它不取代 scratchpad。

判断一条事实、规则或决策要不要变成 memory：**以后的任务能不能复用它？**
能，才抽取或摘要关键信息、加上来源等 metadata 写进去。换个问法：
**这次写进去的东西，会不会让 agent 在以后的 session 里表现更好？**
好的 memory 通过更少的重复和打断，同时省了 agent 的时间、成本和用户的精力。

### 为什么用 vector store 而不是文件
- Memory 让上下文**可迁移**：在不同 agent、不同用户之间共享。
- Vector store 天生是共享数据源，有 **tenant**，支持多个 agent、多个用户。
- 想试另一个 agent，就通过搜索工具把同一批 memory 暴露给它。几天几周攒下的上下文，
  换了 agent 也还在。
- 上下文锁在某个 agent 里，换 agent 就得从头来；存成可迁移的记录，
  就**不被任何一个 agent 绑住**，开发者对自己的数据更有掌控。

<a id="m4-zh-02"></a>

## 02 Example: Email Agent

### 场景
Jeff（Chroma CEO）工作邮箱的助手。每个 session 拉取未读邮件，一封一封处理。
能做的操作：搜索邮箱、加星、标记已读、归档、起草回复——但**从不发送**。

### 三类值得存的记忆

| 类型 | 例子 | 说明 |
|---|---|---|
| **事实 fact** | 「Robert 是我的同事」 | 关于我、同事、项目；反复出现的偏好、对之前假设的纠正也算 |
| **规则 rule** | 「Robert 的邮件都加星」「营销邮件标已读并归档」 | 告诉它**做什么**。知道 Robert 是同事，推不出要给他加星——动作来自指令 |
| **产物 artifact** | 我亲手写的邮件 | 可复用的具体东西，比如展示文风、语气的范例 |

**不值得存**的：临时事实，比如今天有几封未读，或「今天的例会改到下午 3 点」。

### 四个数据源
这些都和邮箱本身分开：agent 用工具搜索、修改邮件，但 harness 不把自己的数据存在邮箱里。

| 数据源 | 原始 / 精选 | 文件 / vector store | 谁改 |
|---|---|---|---|
| Scratchpad | 原始 | 文件 | agent，动态 |
| Message history | 原始 | 文件（JSONL） | agent，动态 |
| Agents.md | 精选 | 文件 | 用户或团队手动编辑，相对**静态** |
| Memory | 精选 | vector store | agent，动态 |

后三个组成 memory 系统。

**Agents.md**：session 开始时由 hook 加载，紧跟在 system prompt 后面。
这里放的是 agent **每个 session 都要知道**的东西，比如「用户叫 Jeff，是 Chroma 的 CEO，
邮件用英文」，以后也可以加一句「永远不要用破折号」。
不写进 system prompt 本身，是为了让你和队友都能看到、能改、能共享，
所有人的 agent 用同一份上下文。

### 第一天：memory 是空的

```mermaid
sequenceDiagram
    participant A as Agent
    participant M as search_memory
    participant U as ask_user
    A->>M: "how to handle email from Robert"
    M-->>A: 0 条结果
    A->>U: 该怎么处理 Robert 的邮件？
    U-->>A: "Robert is my coworker. Please star every email from him."
    Note over A: 调 star 工具，结果确认已加星
    A->>M: 营销邮件怎么处理？
    M-->>A: 0 条结果
    A->>U: 问第二次
    U-->>A: "Mark marketing emails as read and archive them."
    Note over A: 标已读 + 归档，两个结果都确认
```

Agent 是在**即将对一个一无所知的人的邮件采取行动**、Agents.md 又没说怎么处理时，才去问的。
这天它做了 3 次动作、问了 2 个问题——后面评估 memory 时，正要数这两样：
问了几次、每个动作对不对。

**Message history** 用 JSONL 在 session 进行中逐行追加每条消息，在任何剪枝、压缩**之前**。
所以它是保存完整原文的**备份存储**，vector store 里找不到时，agent 还可以搜它。

### Session 结束后：hook 写入 memory
- **Phase 1** 从我的回答里抽出可复用的记录：一条事实（Robert 是同事）、两条规则
  （发件人是 Robert → 加星；营销邮件 → 标已读并归档）。三条都直接来自我说的话，
  所以 source 标成**用户本人**。
- **Phase 2** 把每条新记录并入 memory store：先搜相关的旧记录，store 是空的，
  三条全部加入。

每条记录分两部分：**data**（事实或规则本身）和 **metadata**（来源、时间戳等，
读记忆时用来过滤和排序）。

### 第二天：memory 起作用
新 session，上下文窗口是空的。Hook 加载同一份 Agents.md，memory store 里有三条记录。

- **Robert 那封邮件**（加星不会标已读，所以还是未读）：搜索返回加星规则和同事事实。
  Harness 按 metadata 里的**类型**把规则排在前面——处理邮件时，规则说做什么，
  事实只是背景。Agent 检查到已经加过星，不动。
- **一封促销邮件**：搜「怎么处理促销邮件」，排第一的是营销规则。
  「promotion」和「marketing」是不同的词，但 vector store 支持混合搜索，能对上。

同样的邮件，没有 memory 的话，助手得把那两个问题再问一遍，我得把那两条指令再说一遍，
邮箱最后的样子一样。Memory 让 agent **不用我插手**就处理完。

光存不够：要用 context management **写**记忆，让它格式清楚、有组织，
再在对的时间通过 agentic search **读**回来——接下来两节。

<a id="m4-zh-03"></a>

## 03 Reading Memories

### 先讲读，再讲写
读依赖写，写操作的很多实现细节是由读操作决定的，所以先讲读。

### 什么时候读：行动之前
System prompt 里给模型读记忆的指令，大意是：
「任务涉及人、项目或之前的决定时，搜 memory；只有任务明显自成一体时才不搜。」
默认是读。最坏情况多一次 tool 调用、多几条记录进上下文，总比再问我一遍或模型瞎猜好。

这条指令给了模型两次机会：
1. **对一封邮件采取第一个动作之前**——读记忆的理想时机。
2. **行动过程中**——遇到反复出错、行为令人困惑，或怀疑之前别的 session 里的上下文有关时。

### 两个读的位置：常驻 vs 按需

| | Agents.md | Vector store |
|---|---|---|
| 怎么进上下文 | Hook 在每个 session 开始时加载，放在 system prompt 后面 | Agent 主动搜索，相关记录作为 tool 输出进来 |
| agent 要不要决定读 | 不用 | 要 |
| 内容 | 每个 session 都要的；要**短而简单**，因为不管需不需要都在上下文里 | 早先 session 精选出来、会变的规则、事实、决定 |
| 谁写 | 通常用户或团队手动写，不常改 | agent 写 |

这和 Module 2 的 **tool registry** 一个道理：一些 tool 定义常驻上下文，其余的需要时才从
registry 加载。Memory 也一样。

### 一条记录长什么样
- **Data**：比如关于 Robert 邮件的记录，写明 Robert 和我的名字，所以脱离原对话也看得懂。
  用 Markdown 分成几节：偏好、可复用的知识、常见失败、确切引用。
  搜索工具会把 data **原样**放进上下文，所以格式就是 Module 3 讲的「把信息组织好」。
- **Metadata**：决定返回哪些相关记录、按什么顺序。Data 说这条**是关于什么**的，
  metadata 说它**什么时候创建或被访问、从哪来、在别的 session 里被怎么用过**。
  其中一部分会以 XML 格式和 data 一起进上下文，让模型看到来源、时间、类型、任务结果。

字段由你按应用来选。讲师分享了一些通用字段（来自 Chroma 自己的 memory 系统
**Foundation**）：

| 维度 | 字段 | 作用 |
|---|---|---|
| 时效 recency | `time_created`、`last_accessed` | 用户偏好可能在 session 之间变了，新指令更值得注意 |
| 可复用性 reusability | `source` | 读回时重排：我的直接反馈比 agent 总结出来的间接反馈更有用 |
| 可复用性 reusability | `access_count` | 被取回的次数；常能区分有用和几乎没用过的记忆，适合做 eval |
| 类型 | memory type | 事实、规则，还是产物（包括决定和结果） |

### 例子：两条规则打架
Robert 转给我一封 Chroma 关于即将发布产品的营销邮件。涉及人（Robert）和项目（发布），
所以按指令先读记忆，返回加星规则、营销规则、同事事实。

两条规则冲突：一条说加星，一条说标已读并归档。两条都来自我的回答，也都适用——
这就是 Module 1 的 **context clash**。模型可以再搜一次找例外规则，但现在没有。
于是它要么按排名猜，要么调 ask_user，我会补一句：Robert 转来的营销邮件要加星。

还有第三条路：**读 message history**。假设之前某个 session 我说过：
「Robert 这周会发我一封产品发布的营销邮件，我要看。」
这条指令只在一段时间内有效，所以没进 memory，但 message history 里有原话。
Agent 用 grep 对文件做**词法搜索**「product launch」，找到这句，就会加星并留在收件箱。

### 要点
当前 session 读进上下文的每一条记忆，都得是**以前某个 session 写进去的**——
事实、规则要和类型、来源、时间戳等 metadata 一起存在 vector store 里。

<a id="m4-zh-04"></a>

## 04 Writing Memories

### 什么时候写：session 空闲之后
有些 harness 在 session 中途就随时写，让新上下文立即可用。但用户的指令在 session
里可能会变。
建议用一个 hook，在 **session 空闲后**从 message history 写进 vector store。
例如 OpenAI Codex 默认的空闲期在 6 小时到 10 天之间：消息够旧，但还没旧到过时。

Hook 只读**上次写入之后新增**的消息，分两阶段：

```mermaid
flowchart TD
    H["Message history<br/>上次写入后的新消息"] --> S["找来源<br/>user direct / user indirect / model"]
    S --> X["抽取（事实、规则）<br/>或摘要（产物）"]
    X --> C["候选记录<br/>data + metadata"]
    C --> Q["search_memory<br/>用候选的 data 找相似旧记忆"]
    Q --> D{"比对 metadata 和内容"}
    D -->|"没有重复"| ADD["ADD 新增"]
    D -->|"完全重复"| NOOP["NO-OP 不动"]
    D -->|"近似重复"| UPD["UPDATE<br/>MERGE 或 OVERRIDE"]
    ADD --> L["记录每个操作的日志"]
    NOOP --> L
    UPD --> L
```

上半部分是 Phase 1，下半部分是 Phase 2。Phase 2 就是在 memory 这一层，
把重复、过时、质量差、不一致的信息挡在外面——和 Module 3 把它们挡在上下文窗口外是一回事。

### Phase 1：做出候选记录
**1. 从哪里找可复用的上下文**——记在 metadata 的 `source` 字段：

| source | 含义 | 例子 |
|---|---|---|
| user direct | 我亲口说的 | 回答 ask_user 时说「Robert 的邮件都加星」 |
| user indirect | 模型从我的消息里**推测**出的偏好或规则 | |
| model | 模型对自己推理和 tool 输出的反思 | 哪些计划成功了、哪些草稿被原样发出 |

排序：user direct > user indirect > model。

用户消息很多，重点是**我不得不插手**的那些：重复请求、纠正做法、叫停某个动作、
追问一个 agent 本该预料到的后续。这些最能改善用户体验（下一节 eval 会讲）。

**2. 填 data**：用的就是 Module 3 的操作——**抽取**适合事实和规则，
**摘要**适合产物，尤其是长结果或复杂决定。
Data 必须**能独立成立**：「发件人是 Robert 就加星」脱离对话也看得懂；
「他是发件人就加星」就看不懂。

**3. 填 metadata**：source 之外，还有类型、创建时间等。它们既用于读时的过滤和重排，
也用于 Phase 2。

### Phase 2：和旧记忆比对
新候选不直接写入，因为 vector store 里可能有和它不一致或重复的旧记忆。
记录多了没法逐条比，所以只比一部分：直接复用**读记忆的 search_memory 工具**
（它本来就是以 vector store 为数据源的混合搜索），用新候选的 data 当查询找相似旧记忆。

找到的结果用 Module 3 的**去重**思路判断：
1. **先比 metadata**：比如时间戳接近，可能是相关记录。
2. **再比内容**：新候选是重复了已有信息、补充了有用细节，还是改变了范围？

| 判断 | 操作 |
|---|---|
| 不是重复，也不是近似重复 | **ADD**：新增一条 |
| 完全重复 | **NO-OP**：保留原有指令，不再存一份 |
| 近似重复 | **UPDATE**：**MERGE** 把新细节并进去；或 **OVERRIDE** 不改 ID 直接改写——换措辞、缩小范围、加例外。两条直接指令冲突时，新的覆盖旧的 |

OVERRIDE 是**有损**的。无损的替代是 **VERSIONING**：新旧两条都留在 vector store，
用不同的 metadata 区分：
- **生效日期**字段（像 Module 1 那样）记录随时间的变化；
- **user** 字段，用于在队友之间共享的 memory；
- **scope** 字段，用于需要隔离的多个数据源——比如同一个 agent 管工作邮箱和家里的邮箱，
  两边规则不同。

### 例子：四句话，四种结果
起点是 Module 开头那三条记忆（Robert 是同事、给他加星、营销邮件归档）。

| 我说 | 搜到的旧记录 | 操作 |
|---|---|---|
| 「Robert 是 Chroma 的工程师」 | Robert 同事事实 | **UPDATE（MERGE）**：把职位并进去 |
| 「Flag every email from Robert」 | 混合搜索把 flag 和 star 对上，找到加星规则 | **NO-OP**：都来自我、时间更新，但内容没变 |
| 「Kelly 是 Chroma 的研究科学家，在写一份技术报告」 | 没有 | **ADD**：新增 Kelly 的记录 |
| 「Newsletter 不算营销邮件，留在收件箱里保持未读」 | 营销规则 | **UPDATE（OVERRIDE）**：这是**澄清**而不是上一节那种例外，改写规则区分促销和 newsletter |

### 每个操作都要记日志
记下 Phase 1 的新记忆、Phase 2 找到的旧记忆，以及最终是 ADD、UPDATE 还是 NO-OP。
**NO-OP 也要记**，否则根本不知道发生了什么：metadata 填对没有？搜到几条近似重复？
为什么是 NO-OP 而不是 UPDATE？下一节就用这些 trace 来评估。

<a id="m4-zh-05"></a>

## 05 Evaluating Agentic Memory

### 思路
还是 Module 3 那两类 eval：**组件 eval** 和**端到端 eval**。
先看读、写这两个组件，再简单讲把**用户体验**纳入考量的端到端 eval——
在这之前，用户体验从没进过 eval，但对 memory 很重要。

和之前一样从数据开始：建一小批例子，既有要修的失败 trace，
也有已经能跑通的成功例子（抓回归）。
先查 tool 读到的和 hook 写进去的是否符合预期，再查这些操作**有没有、在什么时候**发生，
以及是否带来了更好的用户体验。

### 组件 eval：复用前几个模块

| 操作 | 本质 | 复用哪个 eval | 要注意的 |
|---|---|---|---|
| 读 memory | agentic search | Module 2：precision、recall | Module 2 的数据源不变；这里 vector store 随每次 ADD / UPDATE 变化，**参考集里的 ground-truth 记录也要跟着加、跟着改**。比如营销规则已被澄清为保留 newsletter，参考集还期望查 newsletter 时召回旧规则，recall 就会被错误地算低 |
| 写入 Phase 1 | 抽取 / 摘要 | Module 3 的压缩 eval：同事名字、规则例外这类关键细节在不在 | 也要测**没写进**无用的上下文：临时事实、本该进 scratchpad 的大块原始输出。如果 vector store 要和队友共享，还要查 **PII** |
| 写入 Phase 2 | 去重 | Module 3 的去重 eval | 例：先说「Star every email from Robert」，后来又说「flag」，检查结果是 NO-OP 而不是 ADD |

### 时机和用户体验
组件 eval 测的是实现对不对，但还有**时机**：读记忆的工具是在对的时候调用，还是根本不调？
ask_user 是在对的时候调用，还是一直在问？

Memory 最终要改善用户体验：**更少重复、更少打断**。
读的时机不对，我就得插手，message history 里会出现「不，把 newsletter 标回未读」；
模型反复调 ask_user，我就得重复自己。
这些消息带着**负面情绪**，说明缺乏个性化，或者 session 之间不连贯。

三种衡量方法：

| 方法 | 看什么 | 局限 |
|---|---|---|
| `access_count` | 记录被读进上下文的次数；值低可能是没用的记忆 | 不能直接说明它帮 agent 做对了没有，有些记忆本来就少用；但能简单衡量可复用性 |
| ask_user 调用次数 | 例行任务上应该随着有用记忆变多而越来越少 | 新偏好仍需要用户反馈；要避免的是**问已经给过的指令** |
| 用户消息里的负面情绪 | 数提到重复指令或被打断动作的用户消息，比如「I already told you」「Don't do that again」 | 看前后消息，判断摩擦来自**读的时机不对**还是**写错了信息** |

### 消融 Ablation
Module 3 里开 / 关 context management 跑 agent，就是 ML 里说的**消融**：
去掉或禁用 harness 的一个组件、其他不变，在同样的任务上评估它贡献了多少。

邮件助手：把同一天或同一周的邮件在不同 session 里重放，一个开 memory、一个关 memory，
比较重复和插手的次数——开了应该更少，但少多少？处理邮件的错误有没有因此变多？

<a id="m4-zh-06"></a>

## 06 Guest Speaker Drew Breunig (Part 4)

> 这一段的字幕从对话中途开始，前面的上下文缺失。

### Agent 能自己优化 harness 吗？
主持人问：给 agent 做的那些事——拆分任务、加 specificity、隔离、类型、测试——
18 个月后，「苦涩的教训」会不会也落到这些手法上，由 agent 自己在开发期甚至持续地完成？

Drew 的回答是**既是也不是**。

**能做到的一面**：以 RLM（Recursive Language Model）为例。每次让 RLM 探索一批 trace，
它头几步都在搞清楚 trace 长什么样；问新问题，它又重新摸索一遍。
把这些 trace 交给模型，问它「能总结出哪些经验或重复行为，写进 RLM 的指令里，
免得它再走一遍？」
效果很好。他们还训练了一个小 LLM judge，判断 RLM 每一步是在**探索**还是在**解题**；
探索步数减少，预算就能花在综合和知识上。

**做不到的一面**：任务的结构和护栏还是得你来定（这正是 RLM 和 DSPy signature 的用处）。
没有清楚的任务定义（**做什么和怎么做分开**——DSPy 的一大教训）、没有类型化的输入输出、
没有重试和管理，每次新模型出来你都要原地打转。模型越来越聪明，但依然**有怪癖**，
是在自然语言上训练、由某些人用某些 trace 训练出来的产物。

他举的例子：有个模型老在比喻里扯哥布林之类的怪物，源头是很多人用「nerdy」语音风格生成编码
trace，满是龙与地下城的比喻，混进了训练数据。于是你得用 system prompt、用 harness
把它抹平。
今天要说「不要哥布林」，昨天不用——明年又要说什么？
**实现方式随每个新模型变，核心任务不变**。花时间把任务定义好最值，因为它的保质期最长。

### GEPA：自动写 prompt
任何 prompt 优化器的出发点都是：**这些模型很古怪**。
- 某家的提示指南里说，换个词效果能好 20%。难道要抱着同义词词典一个个试？
  而且 Claude、Qwen 各家吃的词都不一样。拿词典暴力试指令，这听起来是 LLM 的活，
  不是人的活。
- 人们发明了各种奇怪的 hack：全大写、威胁、贿赂。有人在一个小模型上反复跑 GEPA，
  最优 prompt 结尾总是「good luck」，原因没人知道。

所以要把**要做什么**和**怎么做**分开。Prompt 的具体写法是「怎么做」；
「要做什么」可以定义得很紧，比如「输入一封邮件字符串，找出里面讨论到的所有人」——就是一组类型。

```mermaid
flowchart LR
    T["任务定义<br/>类型化输入输出"] --> G["GEPA"]
    E["Eval 数据<br/>100–200 条"] --> G
    M["Metric<br/>或 LLM judge"] --> G
    G -->|"跑任务、打分、带反馈<br/>让模型写更好的 prompt<br/>进化式迭代找 Pareto 前沿"| P["针对这个模型的最优 prompt"]
```

GEPA 的好处：
- 比微调**便宜、快得多**，而且结果**可审查**：产出的 prompt 能直接看、直接改，
  微调后的权重做不到。改 prompt 常常和微调效果一样好，两者叠加更好，「1 + 1 = 3」。
- 一旦 eval 数据、metric、优化器搭好，**新模型明天出来，30 分钟就能测出它有多好**，
  不用重写 prompt、不用自己摸它的怪癖。

Drew 借进化论打了个比方：人们常说「适者生存」，完整的意思是**在给定条件下**的适者生存。
GEPA 找的就是「对这个任务、这个模型」最优的 prompt，换个模型答案就不一样。

### 最后的建议：三件值得花时间的事
1. **把任务定义好**：输入、输出、类型，跑几遍，推倒重想。这是保质期最长的东西。
   他有一些 DSPy signature（本质就是任务定义）用了三年没改，靠 prompt 优化配给新模型就行。
2. **定义 eval 数据和 metric**：唯一重要的 benchmark 是你自己的。除了数据，
   判断「什么是好」并把信息反馈给系统的 metric 本身是门手艺，大家会越来越擅长。
3. **学会什么时候把 agent 拆成多步**：拆得太细是另一种诅咒，但要知道为什么拆：
   - **性能**：某一步可以交给更小更快的模型。
   - **可审计性**：医院根据症状推荐诊断，你要黑盒大 agent，还是能看清症状怎么连到诊断、
     依据是什么的分步流程？这时你会拿大 agent 的灵活性换组合式 agent 的可审计性。
   - **好评估**：deep research 的最终报告很难评，但第一步「问澄清问题」很好评，
     一杯咖啡、两小时就能建起 eval 集，再用 GEPA 或微调优化、换小模型提速——
     那正是用户在交互、而不是在等待的时刻。拆分的主要目的是**提高可靠性**。
   - **UX**：agent 十次错一次，用户就不信任它，得通读全部输出。设计好让用户和 agent
     **中途确认**的交互，同样的错误率下也能建立信心。

## 模块总结
- Agent 可以在 **session 之间存储上下文**，跨任务使用和复用信息。
- Memory 实现为**结构化记录**，由 **data** 和 **metadata** 组成，持久化在 **vector
  store** 里。
- 用**抽取和摘要**从上下文中精选重要信息组成记录。
- 用**类型、来源、时间戳**等 metadata，过滤和排序与当前任务相关的记录。
- 通过**覆盖、合并、版本化**把新记忆和旧记忆对齐，更新 vector store。

学完后，你能构建**随时间进步**的 agent：存下重要信息、需要时找到它、情况变了就更新或删除。

## 课程收尾：下一步
Context engineering 是一个活跃的研究领域。讲师特别点了两个方向：

- **Continual learning（持续学习）**：随着模型变强，工程师要搭好系统，
  让 agent 随时间自我改进它的 **harness、权重和上下文**。
- **Context Layer（上下文层）**：一个全面的 memory 系统，了解一个人、一个团队，
  甚至整个组织的一切。

未来强大的 agent，来自两者结合：**持续学习**让它越做越好，**Context Layer**
给它全面的信息。

回顾整门课：

| 模块 | 定义里的哪一项 | 做了什么 |
|---|---|---|
| Module 2 Agentic Search | right information | Agent 自己决定要什么、用什么工具去找 |
| Module 3 Context Management | right format | 去重、抽取、截断、压缩、scratchpad |
| Module 4 Agentic Memory | right time | 跨 session 的长期记忆，需要时及时取回 |

</div>

<div class="lang-en" lang="en" markdown="1">

> DeepLearning.AI × Chroma | Context Engineering, Module 4 (Agentic Memory):
> introduction, notes for each video, conclusion and course wrap-up (labs not included)

## From Module 3 to Module 4
Module 3 was about the **right format**: context management operations that let an agent
manage its own context on complex multi-step queries. A key one was **offloading data to a
scratchpad**, keeping the full original text of tool outputs or query plans for later. But
a scratchpad is **short-term storage**: raw data for a single run, a single session.

Module 4 is about the **right time**: building a new kind of data source — **memories** —
as **long-term storage of curated context** that the agent uses just when it's needed.

## What Module 4 Covers

```mermaid
flowchart LR
    H["Message history<br/>raw JSONL"] -->|"write hook<br/>after the session goes idle"| P1["Phase 1<br/>extract / summarize candidates"]
    P1 --> P2["Phase 2<br/>compare with old memories"]
    P2 -->|"ADD / UPDATE / NO-OP"| V["Vector store<br/>memory records"]
    A["Agents.md"] -->|"loaded by a hook at session start"| W["Context window"]
    V -->|"search_memory tool<br/>read before acting"| W
    H -.->|"grep fallback"| W
```

- **What's worth storing**: **facts** about the user, **rules** for taking actions, and
  **artifacts** from tool calls that are slow or expensive to repeat.
- **How to store it**: structured records in a vector store, **data + metadata**. Curate
  the content with extraction and summarization from the last module, and add tags such as
  source and timestamp to help filter and rank.
- **How to update it**: compare new records with old ones to overwrite stale information
  and avoid duplicates.

The running example is an **email assistant** that learns about you, your teammates and
your projects as it works through your email. Context management keeps the agent **from
getting worse** over time; memory helps it **get better**.

## Lesson Notes

| # | Video | In one line |
|---|---|---|
| 1 | [Introduction to Agentic Memory](#m4-en-01) | From short-term scratchpads to long-term memory: curated data in a vector store that persists across sessions |
| 2 | [Example: Email Agent](#m4-en-02) | The assistant's four data sources; questions asked today don't need asking tomorrow |
| 3 | [Reading Memories](#m4-en-03) | Read before acting; Agents.md always loaded, the vector store searched on demand; metadata sets the ranking |
| 4 | [Writing Memories](#m4-en-04) | Two-phase writes after the session goes idle: extract candidates, then ADD / UPDATE / NO-OP |
| 5 | [Evaluating Agentic Memory](#m4-en-05) | Reuse earlier component evals; measure user experience with ask-user counts, negative sentiment and ablation |
| 6 | [Guest Speaker Drew Breunig (Part 4)](#m4-en-06) | Separate the task from how it's done; GEPA optimizes prompts; learn when to decompose |

<a id="m4-en-01"></a>

## 01 Introduction to Agentic Memory

### Recap: What Scratchpads Did
Before Module 3, agents only **read** from data sources (websites, repositories,
databases). Scratchpads were different: the agent **wrote** to them, moving data out of
the context window that didn't fit or wasn't relevant now but was worth keeping.

- **Pruning** used them: the extraction hook kept the relevant parts and stored the full
  document, so a different part could be read back later instead of searching again.
- **Compaction** used them: a summary might lose key facts such as the query plan, so the
  scratchpad recorded each step outside the window, where compaction couldn't change it.

### Three Limits of a Scratchpad
A week later you ask the research agent a follow-up: "Find out more about the person who
co-edited that 2018 book with the scholar." The name was in last week's search results.

| Limit | Consequence |
|---|---|
| **Short-term**: lasts one session; the model is stateless | The new session rebuilds context from scratch: every search adds latency, costs tokens and maybe paid API calls, and the user has to explain again |
| **A file**: even if persisted, it's flat Markdown or JSON | No search strategies like semantic search; the agent is stuck with grep |
| **Raw**: nothing organizes it, orders it or marks what matters | Findable isn't the same as usable |

### Memory = Curated Data + Vector Store + Across Sessions
- Replace the flat file with a **vector store**, and raw data with **curated data**.
- Each record holds only what's **worth keeping** from earlier sessions, written to **make
  sense on its own** later, without the surrounding messages.
- For the research agent, last week's memory might hold a short summary of the 2018 book
  naming the editors, title and year. Even if it says "Eds" instead of "editors",
  semantic search still finds it.

### Where Memory Sits in the Harness
Tools and hooks retrieve and manage context, but the harness can also have **its own data
sources**. Like a scratchpad, memory is one the harness writes to and reads from:

- **Scratchpad**: short-term storage **within** a session.
- **Memory**: long-term storage **between** sessions. It doesn't replace scratchpads.

To decide whether a fact, rule or decision should become a memory: **can a later task
reuse it?** Only then extract or summarize the key information and add metadata such as
its source. Put another way: **will the agent do better in a future session because of
what I write now?** A useful memory saves the agent time and cost, and saves the user
effort, through less repetition and fewer interruptions.

### Why a Vector Store, Not a File
- Memory makes context **portable** across agents and users.
- A vector store is built as a shared data source, with **tenants** supporting multiple
  agents and multiple users.
- To try another agent, expose the same memories to it through a search tool. Context
  built up over days or weeks stays available as you change the agent around it.
- Context stuck inside one agent means starting over when you switch; stored as portable
  records, you're **not locked in** to any agent, and you stay in control of your data.

<a id="m4-en-02"></a>

## 02 Example: Email Agent

### The Scenario
An assistant for Jeff's (CEO of Chroma) work inbox. Each session it fetches unread emails
and handles them one at a time. It can search the inbox, star, mark as read, archive or
draft a reply — but it **never sends** anything.

### Three Kinds of Memory Worth Storing

| Type | Example | Notes |
|---|---|---|
| **Fact** | "Robert is my coworker" | About me, teammates or projects; recurring preferences and corrections to earlier assumptions belong here too |
| **Rule** | "Star every email from Robert"; "Mark marketing emails as read and archive them" | Says **what to do**. Knowing Robert is a coworker doesn't imply starring his email — the action comes from an instruction |
| **Artifact** | Emails I wrote by hand | Something concrete to reuse, e.g. examples of style and tone |

**Not worth storing**: temporary facts, like today's unread count or "the daily meeting
moved to 3 p.m. today".

### Four Data Sources
All separate from the inbox: the agent searches and changes emails with tools, but the
harness doesn't keep its own data there.

| Data source | Raw / curated | File / vector store | Who changes it |
|---|---|---|---|
| Scratchpad | Raw | File | The agent, dynamic |
| Message history | Raw | File (JSONL) | The agent, dynamic |
| Agents.md | Curated | File | A user or team, by hand; relatively **static** |
| Memory | Curated | Vector store | The agent, dynamic |

The last three make up the memory system.

**Agents.md** is loaded by a hook at the start of a session, right after the system
prompt. It holds what the agent needs **every session** — "the user is Jeff, CEO of
Chroma; his emails are in English" — and you can add things like "never use em dashes".
It's kept out of the system prompt itself so you and your teammates can see it, edit it
and share it, giving everyone's agent the same context.

### Day One: Memory Is Empty

```mermaid
sequenceDiagram
    participant A as Agent
    participant M as search_memory
    participant U as ask_user
    A->>M: "how to handle email from Robert"
    M-->>A: 0 results
    A->>U: How should I handle Robert's email?
    U-->>A: "Robert is my coworker. Please star every email from him."
    Note over A: calls star; result confirms it
    A->>M: how to handle a marketing email
    M-->>A: 0 results
    A->>U: asks a second time
    U-->>A: "Mark marketing emails as read and archive them."
    Note over A: marks read + archives; both results confirm
```

The agent asks because it's **about to act on email from someone it knows nothing
about**, and Agents.md doesn't say how. That day it made 3 actions and asked 2 questions —
exactly what you'll count later when evaluating memory: how many questions, and whether
each action was right.

The **message history** appends every message as a JSONL line while the session runs,
**before** any pruning or compaction. It's backup storage with the full original text,
which the agent can search when the vector store comes up empty.

### After the Session: A Hook Writes Memories
- **Phase 1** extracts reusable records from my answers: one fact (Robert is my coworker)
  and two rules (sender is Robert → star; marketing → mark read and archive). All three
  came straight from me, so each is marked with **the user** as its source.
- **Phase 2** incorporates each into the store: it searches for related records, finds
  none in the empty store, and adds all three.

Each record has **data** (the fact or rule) and **metadata** (source, timestamps and so
on, used to filter and rank results when reading).

### Day Two: Memory Pays Off
A fresh context window. The hook loads the same Agents.md, and the store holds three
records.

- **Robert's email** (still unread, since starring doesn't mark it read): the search
  returns the star rule and the coworker fact. The harness ranks the rule first by the
  **type** in its metadata — to handle an email, the rule says what to do and the fact is
  just background. The agent sees it's already starred and leaves it.
- **A promotional email**: searching "how to handle a promotional email" returns the
  marketing rule first. "Promotion" and "marketing" are different words, but hybrid
  search over a vector store connects them.

Same emails without memory: the assistant asks the same two questions, I repeat the same
two instructions, and the inbox ends up the same. Memory lets the agent handle them
**without my intervention**.

Storing isn't enough: you **write** memories with context management so they're formatted
and organized, then **read** them back at the right time with agentic search — the next
two videos.

<a id="m4-en-03"></a>

## 03 Reading Memories

### Reading First, Then Writing
Reading depends on writing, and much of how you implement writing is driven by how you
read, so reading comes first.

### When to Read: Before Acting
The system prompt tells the model something like: "Search for memories when the task
involves people, projects or earlier decisions. Don't search only when the task is clearly
self-contained." Reading is the default. At worst it costs one more tool call and a couple
of records in context — better than asking me again or guessing.

That gives the model two chances:
1. **Before its first action on an email** — the ideal time.
2. **During the action**, if it hits repeated errors or confusing behavior, or suspects
   context from an earlier session matters.

### Two Places to Read From: Always Loaded vs On Demand

| | Agents.md | Vector store |
|---|---|---|
| How it enters context | A hook loads it at every session start, after the system prompt | The agent searches; relevant records arrive as tool output |
| Agent decides to read? | No | Yes |
| Contents | What every session needs; keep it **short and simple** because it's always in context | Curated, changing rules, facts and decisions from earlier sessions |
| Who writes it | Usually the user or team, by hand; rarely changes | The agent |

Same idea as Module 2's **tool registries**: some tool definitions are always in context,
the rest load from the registry when needed. Memory works the same way.

### What a Record Looks Like
- **Data**: the record about Robert's emails names Robert and me, so it still makes sense
  without the original conversation. Markdown sections separate preferences, reusable
  knowledge, common failures and exact references. The search tool puts the data into
  context **verbatim**, so formatting is the Module 3 job of organizing information.
- **Metadata** decides which records come back and in what order. Data says what a record
  is **about**; metadata says **when** it was created or accessed, **where** it came from
  and **how** it's been used in other sessions. A subset goes into context as XML next to
  the data, so the model sees source, time, type and task outcome.

You choose the fields for your application. Fields useful across most applications, from
Chroma's own memory system, **Foundation**:

| Dimension | Field | Use |
|---|---|---|
| Recency | `time_created`, `last_accessed` | Preferences can change between sessions; newer instructions deserve attention |
| Reusability | `source` | Rerank on read: my direct feedback beats indirect feedback the agent summarized |
| Reusability | `access_count` | How often it's been retrieved; often separates helpful memories from barely used ones, and useful for evals |
| Type | memory type | Fact, rule, or artifact (including decisions and results) |

### Example: Two Rules Disagree
Robert forwards me a Chroma marketing email about an upcoming product launch. It involves
a person (Robert) and a project (the launch), so the agent reads memories first: the star
rule, the marketing rule and the coworker fact.

The rules conflict — star it, or mark it read and archive it — and both came from me and
both apply. That's Module 1's **context clash**. The model could search again for an
exception, but there isn't one. So it either guesses by rank, or calls ask_user and I add
that marketing emails forwarded by Robert should be starred.

There's a third option: **read the message history**. Suppose that in an earlier session I
said, "Robert is sending me a marketing email this week about our product launch. I want
to review it." It applied only for a limited time, so it never became a memory, but the
message history has it word for word. A **lexical search** with grep for "product launch"
finds it, and the agent stars the email and keeps it in the inbox.

### Takeaway
Every memory read into context in this session had to be **written in an earlier one** —
facts and rules stored in the vector store along with metadata such as type, source and
timestamp.

<a id="m4-en-04"></a>

## 04 Writing Memories

### When to Write: After the Session Goes Idle
Some harnesses write throughout a session so new context is available right away. But
user instructions can change during a session, so the suggestion is a hook that writes
from the message history to the vector store **after the session goes idle**. OpenAI
Codex, for example, defaults to an idle period between 6 hours and 10 days: old enough to
be settled, not so old it's outdated.

The hook reads only messages added **since its last write**, then works in two phases:

```mermaid
flowchart TD
    H["Message history<br/>new since last write"] --> S["Find sources<br/>user direct / user indirect / model"]
    S --> X["Extract (facts, rules)<br/>or summarize (artifacts)"]
    X --> C["Candidate record<br/>data + metadata"]
    C --> Q["search_memory<br/>query with the candidate's data"]
    Q --> D{"Compare metadata and content"}
    D -->|"no duplicate"| ADD["ADD"]
    D -->|"exact duplicate"| NOOP["NO-OP"]
    D -->|"near duplicate"| UPD["UPDATE<br/>MERGE or OVERRIDE"]
    ADD --> L["Log every operation"]
    NOOP --> L
    UPD --> L
```

The top half is Phase 1, the bottom half Phase 2. Phase 2 keeps duplicate, stale, poor and
inconsistent information out of memory, just as Module 3 kept it out of the context
window.

### Phase 1: Make Candidate Records
**1. Where to look for reusable context** — recorded in the `source` metadata field:

| source | Meaning | Example |
|---|---|---|
| user direct | I said it | "Star every email from Robert", in reply to ask_user |
| user indirect | The model **inferred** a preference or rule from my messages | |
| model | The model's reflections on its own reasoning and tool outputs | Which plans worked, which drafts were sent verbatim |

Ranking: user direct > user indirect > model.

There are many user messages; focus on the ones where **I had to intervene**: repeating a
request, correcting how something was done, stopping an action, or asking for a follow-up
the agent should have anticipated. These improve user experience the most (see evals).

**2. Fill in the data** with the Module 3 operations: **extraction** for facts and rules,
**summarization** for artifacts, especially long results or complicated decisions. The
data must **stand on its own**: "if the sender is Robert, star the email" makes sense
without the conversation; "if he is the sender, star the email" doesn't.

**3. Fill in the metadata**: type and creation time alongside source. It's used for
filtering and reranking on read, and in Phase 2.

### Phase 2: Compare with Old Memories
Candidates aren't added straight away, since the store may hold old memories that are
inconsistent or duplicates. With too many records to compare one by one, compare against
a subset: reuse the **search_memory tool** from reading (it's already a hybrid search over
the memory store), querying with the candidate's data to find similar old memories.

Then apply Module 3's **deduplication** thinking:
1. **Compare metadata** first: nearby timestamps can flag related records.
2. **Compare content**: does the candidate repeat what's there, add useful detail, or
   change the scope?

| Finding | Operation |
|---|---|
| Neither a duplicate nor a near duplicate | **ADD** a new record |
| Exact duplicate | **NO-OP**: keep the existing instruction, don't store another copy |
| Near duplicate | **UPDATE**: **MERGE** extra detail in, or **OVERRIDE** without changing the ID to change phrasing, reduce scope or add exceptions. When two direct instructions conflict, the newer one overrides |

OVERRIDE is **lossy**. **VERSIONING** is the lossless alternative: old and new records
stay
side by side, distinguished by metadata:
- an **effective date** field (as in Module 1) for changes over time;
- a **user** field for memories shared between teammates;
- a **scope** field for data sources that need isolated memories — e.g. one agent handling
  a work inbox and a home inbox, with different rules for each.

### Example: Four Statements, Four Outcomes
Starting from the three memories from the start of the module (Robert is a coworker, star
his email, archive marketing).

| I say | Old record found | Operation |
|---|---|---|
| "Robert is Chroma's engineer" | The Robert coworker fact | **UPDATE (MERGE)**: merge in his role |
| "Flag every email from Robert" | Hybrid search links "flag" to "star" and finds the star rule | **NO-OP**: both from me, newer timestamp, but the content hasn't changed |
| "Kelly is a research scientist at Chroma working on a technical report" | None | **ADD**: a new record about Kelly |
| "Newsletters are not marketing. Keep newsletters unread in my inbox." | The marketing rule | **UPDATE (OVERRIDE)**: a **clarification**, not an exception like last video, so the rule is rewritten to separate promotions from newsletters |

### Log Every Operation
Record the new memories from Phase 1, the related old memories from Phase 2, and the
resulting ADD, UPDATE or NO-OP. **Log NO-OPs too**, or you can't tell what happened: were
the metadata fields right? How many near duplicates did search find? Why NO-OP rather than
UPDATE? The next video uses these traces for evals.

<a id="m4-en-05"></a>

## 05 Evaluating Agentic Memory

### The Approach
The same two kinds of eval as Module 3: **component** and **end to end**. First the read
and write components, then briefly end-to-end evals that bring in **user experience** —
which hasn't been part of the evals so far, but matters a lot for memory.

As before, start with your data: a small set of examples, including failing traces to fix
and working ones to catch regressions. Check that what the tool reads and what the hook
writes are as expected, then whether and when those operations happen, and whether they
make the user experience better.

### Component Evals: Reuse Earlier Modules

| Operation | What it is | Reuse which eval | Watch out for |
|---|---|---|---|
| Reading memories | Agentic search | Module 2: precision and recall | Module 2's data sources didn't change; here the store changes with every ADD and UPDATE, so **update the ground-truth records in your reference set** too. If the marketing rule now keeps newsletters, but the reference set still expects a newsletter query to retrieve the old rule, recall comes out wrongly low |
| Writing, Phase 1 | Extraction / summarization | Module 3's compaction evals: do key details like a coworker's name or a rule's exceptions survive? | Also test that useless context **isn't written**: temporary facts, large raw outputs that belong in a scratchpad. If the store will be shared with teammates, check for **PII** |
| Writing, Phase 2 | Deduplication | Module 3's dedup evals | E.g. "Star every email from Robert", later "flag every email from Robert": check it's a NO-OP, not an ADD |

### Timing and User Experience
Component evals test the implementation, but there's also **timing**: is the read tool
called at the right times, or not at all? Is ask_user called at the right times, or
nonstop?

Memory should ultimately improve the user experience: **less repetition, fewer
interruptions**. Reading at the wrong time means I intervene, and the message history
shows "No, mark the newsletter as unread." Calling ask_user over and over means I repeat
myself. These messages carry **negative sentiment** — a lack of personalization or of
continuity between sessions.

Three ways to measure it:

| Method | What it looks at | Limits |
|---|---|---|
| `access_count` | How often a record was read into context; low may mean an unhelpful memory | Doesn't show whether it led to the right action, and some memories are rarely needed; but a simple read on reusability |
| Number of ask_user calls | Should fall for routine tasks as useful memories accumulate | New preferences still need feedback; what to avoid is **asking for instructions already given** |
| Negative sentiment in user prompts | Count prompts mentioning repeated instructions or interrupted actions, like "I already told you" or "Don't do that again" | Check surrounding messages to tell whether the friction came from **reading at the wrong time** or **writing the wrong information** |

### Ablation
Running the agent with and without context management in Module 3 was what ML
practitioners call an **ablation**: remove or disable one component of the harness, keep
the rest the same, and evaluate on the same tasks to measure what it contributes.

For the email assistant, replay the same day or week of email in different sessions, one
with memory and one without, and compare repetitions and interventions. They should be
fewer with memory — but by how much? And did that come with more mistakes handling email?

<a id="m4-en-06"></a>

## 06 Guest Speaker Drew Breunig (Part 4)

> The transcript for this clip starts mid-conversation, so some earlier context is
> missing.

### Can the Agent Optimize Its Own Harness?
The host asks: the tactics for building agents — decomposition, specificity, isolation,
types, tests — will the Bitter Lesson come for them too, 18 months out, with the agent
doing them itself at development time or even continuously?

Drew's answer: **yes and no**.

**The upside**: take an RLM (Recursive Language Model). Each time you ask it to explore a
set of traces, its first several steps are figuring out what the traces look like, and it
rediscovers that with every new question. Hand the traces to a model and ask what
learnings or repeated behaviors could go into the RLM's instructions so it doesn't have to
repeat them — it works well. They even trained a small LLM judge to label each RLM step as
**discovery** or **problem solving**; fewer discovery steps means more budget for
synthesis and knowledge.

**The downside**: you still have to supply the task structure and the rails (which is
where RLMs and DSPy signatures come in). Without a clear task definition **separate from
how it's achieved** — a big lesson from DSPy — plus typed inputs and outputs, retries and
management, you'll spin your wheels with every new model. Models get smarter but stay
**quirky**, products of training on natural language, by particular people, on particular
traces.

His example: a model that kept reaching for goblins and other monsters in metaphors,
traced
back to many people generating coding traces with a "nerdy" voice full of Dungeons &
Dragons references, which made it into the training data. Now you smooth it over with the
system prompt and the harness. Today you say "no goblins"; yesterday you didn't — what
will
you say no to next year? **The implementation changes with each model; the core task
doesn't.** Time spent defining the task is worth the most because it has the longest
shelf life.

### GEPA: Let a Model Write the Prompt
Any prompt optimizer starts from one premise: **these models are weird**.
- One vendor's prompting guide noted that changing a single word made a program 20%
  better. Are you supposed to go through a thesaurus keyword by keyword? And the right
  words differ for Claude, Qwen and the rest. Brute-forcing your instructions with a
  thesaurus sounds like a job for an LLM, not a human.
- People invent odd hacks — all caps, threats, bribes. Someone ran GEPA many times on a
  small model and the optimal prompt always ended with "good luck". Nobody knows why.

So separate **what you want** from **how you get it**. The exact wording of the prompt is
the how. The what can be defined tightly: "given an email string, identify all the people
being discussed" — just a set of types.

```mermaid
flowchart LR
    T["Task definition<br/>typed inputs and outputs"] --> G["GEPA"]
    E["Eval data<br/>100–200 records"] --> G
    M["Metric<br/>or LLM judge"] --> G
    G -->|"run, score, give feedback<br/>ask a model for a better prompt<br/>evolve toward a Pareto front"| P["Best prompt for this model"]
```

Why it's useful:
- Much **cheaper and faster** than fine-tuning, and **inspectable**: you can read and
  edit the prompt it produces, which you can't do with adjusted weights. Editing the
  prompt often matches fine-tuning, and the two together do even better — "1 + 1 = 3".
- Once the eval data, metric and optimizer are in place, **a new model released tomorrow
  can be tested in about 30 minutes**, without rewriting the prompt or hunting for its
  quirks.

Drew's evolution analogy: people quote "survival of the fittest", but the full idea is
fittest **for the given conditions**. GEPA finds the best prompt for this task and this
model, and the answer differs from model to model.

### Closing Advice: Three Things Worth Your Time
1. **Define the task well**: inputs, outputs, types; run it a few times, go back to zero
   and rethink. It has the longest shelf life. He has DSPy signatures — task definitions,
   essentially — that he's used unchanged for three years, matching them to new models
   with prompt optimization.
2. **Define eval data and metrics**: the only benchmark that matters is your own. Beyond
   the data, the metric that judges what good looks like and feeds information back to
   the system is a craft people will get better at.
3. **Learn when to decompose an agent into steps**. Over-decomposition is its own curse,
   but know the reasons to split:
   - **Performance**: route a step to a smaller, faster model.
   - **Auditability**: for recommending diagnoses from symptoms at a hospital, do you want
     a black-box agent, or steps that show how symptoms connect to diagnoses and on what
     evidence? You trade a big agent's flexibility for a compound agent's auditability.
   - **Evaluability**: a deep research agent's final report is hard to judge, but its
     first step — asking a clarifying question — is easy; you can build an eval set over a
     cup of coffee in a couple of hours, then optimize it with GEPA or fine-tuning on a
     smaller, faster model, right where the user is interacting rather than waiting. The
     main point of decomposing is to **drive reliability up**.
   - **UX**: if an agent fails one time in ten, people stop trusting it and read
     everything. Design the right **check-ins** with the agent and you can build
     confidence even at the same error rate.

## Module Recap
- Agents can **store context between sessions** to use and reuse information across tasks.
- Memories are **structured records** of **data** and **metadata**, persisted in a
  **vector store**.
- **Extraction and summarization** curate the important information from context into
  records.
- Metadata such as **type, source and timestamps** filters and ranks the records relevant
  to the current task.
- The vector store is updated by reconciling new memories with old ones through
  **overwriting, merging and versioning**.

You now have the foundations for agents that **improve over time**: storing important
information, finding it when needed, and updating or deleting it when things change.

## Course Wrap-Up: Next Steps
Context engineering is an active area of research. Two topics called out for what's next:

- **Continual learning**: as models improve, engineers need systems that let agents
  self-improve their **harness, weights and context** over time.
- **Context Layer**: a comprehensive memory system that knows everything about a person, a
  team or a whole organization.

Powerful agents will come from the combination: **continual learning** to get better at
tasks, and **Context Layers** for comprehensive information.

The course at a glance:

| Module | Part of the definition | What it did |
|---|---|---|
| Module 2 Agentic Search | right information | The agent decides what it needs and which tool finds it |
| Module 3 Context Management | right format | Deduplication, extraction, truncation, compaction, scratchpads |
| Module 4 Agentic Memory | right time | Long-term memory across sessions, retrieved just when needed |

</div>
