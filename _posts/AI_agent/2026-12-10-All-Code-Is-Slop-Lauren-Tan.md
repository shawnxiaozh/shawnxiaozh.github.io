---
layout: post
title: "All Code Is Slop (Except Mine) — Lauren Tan"
date: 2026-12-10 12:00:00 +0800
tags: [ai-agent, coding-agent, verification]
excerpt: "AI Engineer 演讲笔记：Grok Bot 团队怎么靠代码库约束、lint、运行时和形式化验证，
一个月合并 11,000 个 PR、回滚率约 0.5% — talk notes on trusting coding agents."
---

<div class="lang-zh" lang="zh" markdown="1">

> AI Engineer Code Summit｜Lauren Tan（poteto），SpaceXSI Grok Bot 团队，
> [All Code Is Slop (Except Mine)](https://www.youtube.com/watch?v=O_zcc6Xl12g)，约 17 分钟

## 一句话
Agent 时代，软件工程师的「元能力」是：**大幅提高产出的同时，保持甚至提高代码质量**。
做到这一点靠的是**信任**——不是盲信，而是投资 agent 的工作环境，让你能相信它默认会做对。

## 总览：poteto 金字塔

```mermaid
flowchart TD
    C["1 代码库<br/>API 设计、架构、重构"] --> S["2 静态分析<br/>lint、类型系统、编译器"]
    S --> V["3 验证<br/>运行时 + 形式化"]
    V --> P["4 Prose<br/>rules、skills、AGENTS.md"]
    P --> H["5 人工 review"]
```

讲者用一个**倒金字塔**表示时间该花在哪：越往上越该多投入，越往下成本越高、越不该依赖。

- **前两层是确定性的**：用代码本身和静态分析把 agent 框住，让它**默认就做对**。
- **验证**用来找 bug、检查系统不变量，也检查 agent 有没有理解你的目标和意图。
- **Prose**（规则、skill、AGENTS.md）只放需要判断力的东西，薄薄一层。
- 人工 review 在最底，应该越来越少。

## 各节笔记

| # | 章节 | 一句话 |
|---|---|---|
| 1 | [把 slop 变成金子](#acs-zh-01) | 人人都能当 coding machine；关键是从低信任循环走到高信任循环 |
| 2 | [信任金字塔与代码即输入](#acs-zh-02) | 代码库是 agent 最大的输入，像花园一样要除草 |
| 3 | [Dune：可强制执行的架构](#acs-zh-03) | 需要分寸才能用好的东西就禁掉；目录结构就是上下文 |
| 4 | [用 lint 规则代替注释](#acs-zh-04) | 注释给 agent 留了「不做对」的借口；每次纠正都变成确定性检查 |
| 5 | [运行时验证与 feature map](#acs-zh-05) | 让 agent 自己跑代码，用一张功能地图对齐词汇 |
| 6 | [形式化验证与 UI 测试](#acs-zh-06) | TLA+ 做模型检查，Lean 证明算法，Bombadil 做 UI 性质测试 |
| 7 | [token 花在验证上](#acs-zh-07) | 70% 的 token 用于验证；agent 让测试进入黄金时代 |
| 8 | [11,000 个 PR，0.5% 回滚率](#acs-zh-08) | 产出、参与者、发布频率、性能都在变好 |
| 9 | [先打地基，再建软件工厂](#acs-zh-09) | 别把一个坏循环自动化；地基好了外层循环才能 automerge |

<a id="acs-zh-01"></a>

## 01 把 slop 变成金子

- 讲者上个月自己合并了 **3,000 个 PR** 到生产环境，很多是在睡觉时完成的。
- 以前大家不关心产出量，除了少数异类——她前公司把这种人叫 **coding machine**，
  比如传说一个周末重写了整个 Google Maps 的 Bret Taylor。有了 agent，
  **人人都能是 coding machine**。
- 有人把这叫「软件工厂」，她更愿意简单地叫**信任**。达到这个状态她花了 6 个月，
  但别人可以快得多。

两种循环的区别（下图）：低信任时 agent 写 slop、人来验证，大多数人卡在这里；
高信任时 agent 写好代码、agent 自己验证。

![低信任与高信任两种循环](../../assets/images/all-code-is-slop/01-low-vs-high-trust.png)

<a id="acs-zh-02"></a>

## 02 信任金字塔与代码即输入

### 代码库是最大的输入
Agent 的输出取决于输入，而**代码库正好是最大的输入之一**。所以每次纠正 agent，
先想能不能把它变成**确定性检查**，而不是往 rules 或 AGENTS.md 里再加一行：
写在代码里更可复现，也更值得信任。

### 花园的比喻
- 2024 年她上班要 review 同事写的 3 个 PR，现在是 **300 个**。每个工程师都是几百、
  几千个 agent 的团队，代码像一条连续的流，几乎像有生命的东西在长。
- 代码库、你施加的约束、护栏，
  是新代码**围绕着生长的混凝土地基**——幻灯片上是一栋长满植物的楼，
  她称之为 **organic architecture**。
- 所以工程师的工作越来越像**园艺**：变通写法、反模式、废弃代码、技术债，
  都会被下一个 agent 当成既定模式复制，像杂草和害虫一样蔓延。
  要让代码库尽量干净，agent 才会**一直复制好的东西**。

<a id="acs-zh-03"></a>

## 03 Dune：可强制执行的架构

Dune 是团队为 Grok Bot 写的客户端框架，可以理解成「Electron 应用的 Next.js」。
技术上不稀奇，有意思的是它把做桌面应用的教训编码成了**约束和 lint 规则**：

| 约束 | 例子 | 效果 |
|---|---|---|
| **需要分寸才能用好的，直接禁** | React 的 `useEffect`：有用处但常被误用，「用它得有博士学位」，agent 用不好 | 产品代码里禁用，只允许在 Dune 内部 API 里用；这类问题被**从类别上消除**，review 时不用再抓 |
| **目录结构就是上下文** | Cursor（也是 Electron 应用）里 agent 常把主线程代码 import 进渲染线程，导致长任务和卡顿 | 顶层两个目录就叫 `electron-renderer/` 和 `electron-main/`，互相 import 由依赖图分析器和 lint 禁止，「连类型都不行」，只能经过 `shared/` |

![Dune：app 框架加三条约束](../../assets/images/all-code-is-slop/02-dune-framework.png)

幻灯片上还有个副业项目 tibo.dog 的例子：`tick.hot.ts` 这种命名本身就告诉 agent
「每一帧都跑、不许分配内存」。

![目录结构就是上下文](../../assets/images/all-code-is-slop/03-directory-structure.png)

<a id="acs-zh-04"></a>

## 04 用 lint 规则代替注释

### Agent 爱写 Markdown
文档、代码注释、rules、skills——agent 会在这些地方写下**为什么不做对的理由**；
或者对你一次小纠正矫枉过正，把它当成永远不能破的硬规则。

### 例子：183 个定时器
在 Cursor 里，agent 特别爱用命令式定时器（`setTimeout`、`requestAnimationFrame`、
`requestIdleCallback`）做快速修复，掩盖的其实是 VS Code 命令式风格和 React
声明式风格之间的
**架构冲突**。架构选择让客户端和 agent 的表现都变差了：

1. 9 月 9 日：一个 `setTimeout(..., 0)` 修好了闪烁，agent 说「改根因会是更大的改动」，
   还写了注释解释为什么这么修是合理的。
2. 10 月 3 日：被复制进一个共享模块。
3. 10 月 17 日：**183 个定时器**。大量定时器反复创建销毁，引发 major GC，应用卡顿。

![快速修复有害](../../assets/images/all-code-is-slop/04-quick-fixes-timers.png)

### 禁掉 99% 的注释
在 Grok Bot 里他们吸取教训，**禁掉了 99% 的注释**：

- 注释容易过时，人其实也不读；
- 注释给 agent 一个**逃生舱**，为「因为难所以不做对」找理由；
- 最糟的是**注释不能被强制执行**——「告诉下一个 agent 别这么做」看似好意，
  最后没有一样是你能信任的。

现在 Dune 用 lint 规则给出清楚的错误信息，告诉 agent **修根因**而不是绕过去。
注释数从 7 月 31 日的 65,824 条降到 1,227 条。

![注释是负债](../../assets/images/all-code-is-slop/05-comments-are-liabilities.png)

### 总原则

```mermaid
flowchart LR
    F["纠正了 agent 一次"] --> Q{"能从代码层面<br/>消除这类问题吗"}
    Q -->|"能"| A["改 API 设计或架构"]
    Q -->|"不能完全"| L["写成 lint / 类型 / 测试<br/>错误信息指向根因"]
    Q -.->|"最后才考虑"| R["写进 rules / AGENTS.md"]
    A --> D["review 时少看一件事"]
    L --> D
```

这样做的次数够多，review 要看的东西就越来越少；到某一天会发现**没什么可 review 的了**，
大部分 PR 可以让 agent 自己合并。

<a id="acs-zh-05"></a>

## 05 运行时验证与 feature map

验证是让 agent 更自主、也让人更信任它的关键。他们的 code review 已经缩成了**看验证产物**：
视频、截图、图、形式化验证结果。

**运行时验证**：让 agent 自己运行代码，用人类开发者也用的调试工具，比如 Chrome DevTools
Protocol。

- **Feature map**：从用户视角列出应用里所有功能的「站点地图」：有哪些功能、用户怎么到达、
  什么能证明它在工作。你说「左边栏那个东西」时 agent 不用猜，双方有了共同词汇。
- 验证 skill 里用**自定义 CLI**：agent 每次复用同一套 CLI 和 driver，省 token，而且 CLI
  本身可测试。

![运行时验证：feature map](../../assets/images/all-code-is-slop/06-runtime-verification-feature-map.png)

<a id="acs-zh-06"></a>

## 06 形式化验证与 UI 测试

| 工具 | 用来做什么 | 例子 |
|---|---|---|
| **TLA+** | 对状态机做模型检查，确认所有状态都被正确处理 | 跨多设备、多平台的通知等主要用户流程 |
| **Lean** | 写关于代码的证明，检查实现里的 bug | 自研的虚拟化列表库，证明不会闪烁或抖动 |
| **Bombadil** | UI 的 property-based testing | 已经抓到几个 UI bug |

形式化验证还在实验，但已经找到不少 bug。它**不是银弹**，只是 agent 环境里的又一层工具。

![形式化验证：TLA+ 和 Lean](../../assets/images/all-code-is-slop/07-formal-verification.png)

<a id="acs-zh-07"></a>

## 07 token 花在验证上

Cindy Sridharan 半年前抱怨不敢信 agent，因为有细微 bug 的 PR 被合进去了；
半年后她说**缺的就是验证流程**，现在每天 70% 的 token 花在验证补丁上，只有 20–30%
用来生成。
讲者说自己的情况也一样。

![70% 的 token 花在验证上](../../assets/images/all-code-is-slop/08-verification-token-spend.png)

这些都**不是新技术**，只是好的软件工程工具——以前太难理解、编写、维护，贵得用不起。
Agent 把成本打了下来，所以我们正在进入**软件测试和验证的黄金时代**：
可以把所有东西测到以前不划算的程度。

![从上线前到上线后，各种测试手段](../../assets/images/all-code-is-slop/09-testing-everywhere.png)

形式化方法还能帮你想清楚产品该怎么工作、agent 是否理解你的意图。
她在插件 **pstack** 里做了个 `/statechart` skill，从用户视角把状态机画出来，
和视频、截图一起 review 更容易。

![/statechart：把状态机画出来](../../assets/images/all-code-is-slop/10-statechart.png)

<a id="acs-zh-08"></a>

## 08 11,000 个 PR，0.5% 回滚率

这些投入换来了什么：

| 指标 | 数字 |
|---|---|
| 团队上个月合并到生产的 PR | **11,000 个** |
| 桌面客户端发布 | 8 月 7 次、9 月 19 次、10 月 15 次，发布间隔中位数从 44 小时降到 25–28 小时，大约一天一个稳定版 |
| 10 月至少提过 1 个 PR 的人 | **227 人**，包括很多缺少上下文的顺手贡献者 |
| 回滚的 commit 比例 | 6 月 0.98%，之后稳定在 **约 0.47%** |

![每月桌面应用发布次数](../../assets/images/all-code-is-slop/11-desktop-releases.png)

![每个人都更高产](../../assets/images/all-code-is-slop/12-everyone-more-productive.png)

![回滚率](../../assets/images/all-code-is-slop/13-revert-rate.png)

**不是一堆 slop 吗？** 正相反：回滚率相对更低了，而且 Grok Bot
的**性能**在多个维度上比上线时更好——
冷启动、打字、打开和切换对话都更快。它还是 Electron 应用，有天花板，但已经比很多 agent UI
快。
幻灯片上的对比（5 月 → 现在）：冷启动 2,304 ms → 1,395 ms（-39%），长对话打字中位数 8.4
ms → 2.9
ms（-65%）；
也有变差的，比如空闲内存 +12%、启动时 JS+CSS +285%。

![速度和质量不必二选一](../../assets/images/all-code-is-slop/14-velocity-without-compromise.png)

<a id="acs-zh-09"></a>

## 09 先打地基，再建软件工厂

在急着建软件工厂、把一切自动化之前：

1. 每次纠正 agent，**先改代码库**：写一条 lint 规则挡住新的反模式，再把旧的清理掉。
2. 确保**验证**这一环很强。
3. 这些本来就是自动化的前提。**内循环产出 slop，自动化它只会产出更多 slop**，
   还要不断砸更多 token。

地基打好之后，外层循环就很好搭了。比如每次切新版本，Grok Bot 会自动起一个 Cursor 项目，
像真实用户一样把整个应用 fuzz 一遍，发现 bug 就开修复 PR，**还会自动合并**——
因为代码库足够好，PR 默认就是好的。大部分产品代码已经不需要深度人工 review。

![Grok Bot 作为外层循环](../../assets/images/all-code-is-slop/15-grok-bot-outer-loop.png)

外层循环的触发源包括：X 上的反馈、新建的 Linear 工单、新的 Slack 消息、定时任务、
Datadog / Sentry 告警。

## 总结
- 想**又快又好**，靠的是对 agent 的信任，而信任来自对 agent 环境的投资。
- 投资顺序按金字塔：**代码库和静态分析**（确定性、默认做对）> **验证**（运行时 + 形式化）>
  **prose** > 人工 review。
- 纠正 agent 时，优先把它变成**代码里的确定性检查**，而不是一句规则或一行注释。
- Agent 让测试和验证变便宜了，把大部分 token 花在验证上是合理的。
- **别把坏循环自动化**：先把内循环做到高信任，再建软件工厂。

</div>

<div class="lang-en" lang="en" markdown="1">

> AI Engineer Code Summit | Lauren Tan (poteto), Grok Bot team at SpaceXSI,
> [All Code Is Slop (Except Mine)](https://www.youtube.com/watch?v=O_zcc6Xl12g), about 17 minutes

## In One Line
With agents, the meta-skill of a software engineer is **massively increasing output while
keeping or improving code quality**. That comes down to **trust** — not blind trust, but
investing in your agents' environment so you can trust them to do the right thing by
default.

## Overview: the poteto Pyramid

```mermaid
flowchart TD
    C["1 Codebase<br/>API design, architecture, refactoring"] --> S["2 Static analysis<br/>lint, type systems, compilers"]
    S --> V["3 Verification<br/>runtime + formal"]
    V --> P["4 Prose<br/>rules, skills, AGENTS.md"]
    P --> H["5 Human review"]
```

An **inverse pyramid** for where to spend time on the agents' environment: invest most at
the top; the lower layers cost more and should be relied on less.

- **The first two layers are deterministic**: use the code itself and static analysis to
  constrain agents so they **do the right thing by default**.
- **Verification** finds bugs, checks the invariants you want to hold, and checks whether
  the agent understood your goals and intent.
- **Prose** (rules, skills, AGENTS.md) is a thin layer for things that need judgment.
- Human review sits at the bottom and should keep shrinking.

## Section Notes

| # | Chapter | In one line |
|---|---|---|
| 1 | [Turning slop into gold](#acs-en-01) | Anyone can be a coding machine; the key is moving from a low-trust loop to a high-trust one |
| 2 | [The trust pyramid and code as input](#acs-en-02) | The codebase is the agent's biggest input; weed it like a garden |
| 3 | [Dune and enforceable architecture](#acs-en-03) | Ban what needs nuance to use well; directory structure is context |
| 4 | [Replacing comments with lint rules](#acs-en-04) | Comments give agents an excuse not to do the right thing; every correction becomes a deterministic check |
| 5 | [Runtime verification and feature maps](#acs-en-05) | Let the agent run the code; a feature map gives shared vocabulary |
| 6 | [Formal verification and UI testing](#acs-en-06) | TLA+ for model checking, Lean for proofs, Bombadil for UI property tests |
| 7 | [Spending tokens on verification](#acs-en-07) | 70% of tokens on verification; agents usher in a golden age of testing |
| 8 | [11,000 PRs and a 0.5% revert rate](#acs-en-08) | Output, contributors, release pace and performance all improve |
| 9 | [Foundations before software factories](#acs-en-09) | Don't automate a bad loop; with good foundations the outer loop can automerge |

<a id="acs-en-01"></a>

## 01 Turning Slop into Gold

- Last month the speaker shipped **3,000 pull requests** to production herself, many of
  them while she slept.
- Before agents nobody cared much about volume, except for outliers — her previous company
  called them **coding machines**, like Bret Taylor, who famously rewrote Google Maps in a
  weekend. With agents, **anyone can be a coding machine**.
- Some call this a software factory; she keeps it simple and calls it **trust**. It took
  her six months to get there, and it can take others much less.

The two loops (below): at low trust the agent writes slop and a human verifies it — where
most people get stuck; at high trust the agent writes good code and an agent verifies it.

![Low-trust and high-trust loops](../../assets/images/all-code-is-slop/01-low-vs-high-trust.png)

<a id="acs-en-02"></a>

## 02 The Trust Pyramid and Code as Input

### The Codebase Is the Biggest Input
Agents generate outputs from their inputs, and **your codebase is one of the largest**.
So whenever you correct an agent, ask how to make it a **deterministic check** instead of
another line in your rules or AGENTS.md: in code it's far more reproducible and easier to
trust.

### The Garden Analogy
- In 2024 she'd go to work and review the 3 PRs her colleagues wrote; today it's more like
  **300**. Every engineer is a team of hundreds or thousands of agents, and code arrives
  as
  a continuous stream that feels almost organic, like a living thing.
- Your codebase, constraints and guardrails are the **concrete foundations** new code
  grows
  around — the slide shows a building covered in plants; she calls it **organic
  architecture**.
- So engineering is becoming **gardening**: workarounds, anti-patterns, deprecated code
  and
  tech debt get copied by the next agent because they look like established patterns, and
  spread like weeds and pests. Keep the codebase pristine so agents **always copy the good
  stuff**.

<a id="acs-en-03"></a>

## 03 Dune and Enforceable Architecture

Dune is the client framework the team built for Grok Bot — think "Next.js for Electron
apps". Technically unremarkable; what matters is that it encodes lessons from building
desktop apps as **constraints and lint rules**:

| Constraint | Example | Effect |
|---|---|---|
| **Ban what needs nuance to use well** | React's `useEffect`: it has uses but is often misused ("you need a PhD"), and agents aren't good at it | Banned in product code, allowed only inside some Dune APIs; the problem is **categorically eliminated** and never needs catching in review |
| **Directory structure is context** | In Cursor (also Electron), agents often imported main-thread code into the renderer, causing long tasks and jank | Two top-level directories literally named `electron-renderer/` and `electron-main/`; imports between them — "not even types" — are banned by a dependency-graph analyzer and lint rules, with `shared/` in between |

![Dune: an app framework plus three constraints](../../assets/images/all-code-is-slop/02-dune-framework.png)

The slide also shows a side project, tibo.dog, where a filename like `tick.hot.ts` tells
the agent "runs every tick, no allocations".

![Directory structure is a form of context](../../assets/images/all-code-is-slop/03-directory-structure.png)

<a id="acs-en-04"></a>

## 04 Replacing Comments with Lint Rules

### Agents Love Markdown
Documentation, code comments, rules, skills — agents use them to write down
**justifications for not doing the right thing**, or over-rotate on a small correction and
treat it as a hard rule never to be broken.

### Example: 183 Timers
In Cursor, agents loved imperative timers (`setTimeout`, `requestAnimationFrame`,
`requestIdleCallback`) as quick fixes, patching over an **architecture clash** between
VS Code's imperative style and React's declarative style. The architecture made both the
client and the agents perform worse:

1. Sep 9: a `setTimeout(..., 0)` fixes a flicker; the agent says "it would be a larger
   change" and writes a comment justifying the quick fix.
2. Oct 3: copied into a shared module.
3. Oct 17: **183 timers**. Rapidly created and destroyed timers trigger major garbage
   collection, and the app lags.

![Quick fixes considered harmful](../../assets/images/all-code-is-slop/04-quick-fixes-timers.png)

### Ban 99% of Comments
In Grok Bot they learned the lesson and **banned 99% of comments**:

- they go stale easily, and humans don't read the comment slop anyway;
- they give the agent an **escape hatch** to justify not doing the right thing because
  it's
  hard;
- worst of all, **comments aren't enforceable** — "I'll tell the next agent not to do
  this"
  seems well-intentioned but never becomes anything you can trust.

Dune now has lint rules with clear error messages telling the agent to **fix the root
cause** rather than patch around it. Comments went from 65,824 on Jul 31 to 1,227.

![Comments are liabilities](../../assets/images/all-code-is-slop/05-comments-are-liabilities.png)

### The General Principle

```mermaid
flowchart LR
    F["Corrected the agent once"] --> Q{"Can the code<br/>eliminate this class of problem?"}
    Q -->|"yes"| A["Change the API design or architecture"]
    Q -->|"not fully"| L["Lint / types / tests<br/>errors point to the root cause"]
    Q -.->|"last resort"| R["Write it in rules / AGENTS.md"]
    A --> D["One less thing to review"]
    L --> D
```

Do this enough times and there's less and less to look out for in review, until there's
**nothing left to review** and agents can merge most of their own pull requests.

<a id="acs-en-05"></a>

## 05 Runtime Verification and Feature Maps

Verification makes agents more autonomous and raises confidence in their work. Code review
has shrunk to **looking at verification artifacts**: videos, screenshots, diagrams, formal
verification.

**Runtime verification** means letting the agent run the code itself, with the debugging
tools human developers use, like the Chrome DevTools Protocol.

- **Feature map**: a site map of every feature from the user's point of view — what
  features exist, how users reach them, what proves they work. When you say "the thingy in
  the left sidebar", the agent doesn't have to guess; you share a vocabulary.
- The verification skills use **custom CLIs** that agents reuse along with the driver
  every
  time, which cuts token usage and is itself testable.

![Runtime verification: a feature map](../../assets/images/all-code-is-slop/06-runtime-verification-feature-map.png)

<a id="acs-en-06"></a>

## 06 Formal Verification and UI Testing

| Tool | Used for | Example |
|---|---|---|
| **TLA+** | Model-check state machines; check every state is handled | Major user flows such as notifications across devices and platforms |
| **Lean** | Write proofs about code; check the implementation for bugs | Their custom virtualization library, proving no flickering or jittering |
| **Bombadil** | Property-based testing for UIs | Already caught a few UI bugs |

Formal verification is still an experiment but has already found quite a few bugs. It's
**not a silver bullet** — just another layer in the agents' environment.

![Formal verification: TLA+ and Lean](../../assets/images/all-code-is-slop/07-formal-verification.png)

<a id="acs-en-07"></a>

## 07 Spending Tokens on Verification

Six months ago Cindy Sridharan couldn't trust her agents because PRs with subtle bugs were
getting merged. Six months later she says **what was missing was the verification
process**: 70% of her daily tokens now go into verifying patches and only 20–30% into
creating them. The speaker sees the same in her own usage.

![70% of tokens go into verification](../../assets/images/all-code-is-slop/08-verification-token-spend.png)

None of this is **new** — these are good software engineering tools that used to be
prohibitively expensive to understand, write or maintain. Agents cut that cost, so we're
entering a **golden age of testing and verification**, testing everything to a degree that
used to be uneconomical.

![Testing from pre-production to post-release](../../assets/images/all-code-is-slop/09-testing-everywhere.png)

Formal methods also help you reason about how the product should work and whether the
agent
understood your intent. Her plugin **pstack** has a `/statechart` skill that visualizes
state machines from the user's point of view, which is easier to review alongside videos
and screenshots.

![/statechart visualizes state machines](../../assets/images/all-code-is-slop/10-statechart.png)

<a id="acs-en-08"></a>

## 08 11,000 PRs and a 0.5% Revert Rate

What the investment buys:

| Metric | Number |
|---|---|
| PRs the team shipped to production last month | **11,000** |
| Desktop releases | 7 in Aug, 19 in Sep, 15 in Oct; median time between releases fell from 44 hours to 25–28, about one stable release a day |
| People with at least one PR in October | **227**, including many drive-by contributors without much context |
| Share of commits reverted | 0.98% in June, then steady at **about 0.47%** |

![Desktop app releases a month](../../assets/images/all-code-is-slop/11-desktop-releases.png)

![Everyone is more productive](../../assets/images/all-code-is-slop/12-everyone-more-productive.png)

![Revert rate](../../assets/images/all-code-is-slop/13-revert-rate.png)

**Isn't it chaos?** The opposite: reverts went down relatively, and Grok Bot's
**performance** improved on several dimensions since launch — startup, typing, opening and
switching chats are all faster. It's still an Electron app, so there's a ceiling, but it's
faster than many agent UIs. From the slide (May → now): cold launch 2,304 ms → 1,395 ms
(-39%), long-chat typing median 8.4 ms → 2.9 ms (-65%); some got worse, such as idle
memory
(+12%) and JS+CSS at startup (+285%).

![Velocity without compromise](../../assets/images/all-code-is-slop/14-velocity-without-compromise.png)

<a id="acs-en-09"></a>

## 09 Foundations Before Software Factories

Before building a software factory and automating everything:

1. Whenever you correct an agent, **improve the codebase first**: add a lint rule to block
   new occurrences of an anti-pattern, then clean up the old ones.
2. Make sure your **verification** story is strong.
3. This is a prerequisite for automation anyway. **If the inner loop produces slop,
   automating it just produces more slop**, and you throw ever more tokens at the problem.

With those foundations, the outer loop is easy to build. Whenever they cut a release, Grok
Bot spins up a Cursor project that fuzzes the whole app like a real user, opens a fix PR
for each bug it finds, and **automerges it** — because the codebase is good enough that
PRs
tend to be good by default. Most product code no longer needs deep human review.

![Grok Bot as your outer loop](../../assets/images/all-code-is-slop/15-grok-bot-outer-loop.png)

Outer-loop triggers include feedback on X, a new Linear ticket, a new Slack message, a
cron schedule, and Datadog / Sentry alerts.

## Summary
- **Velocity with quality** comes from trusting your agents, and that trust comes from
  investing in their environment.
- Invest along the pyramid: **codebase and static analysis** (deterministic, right by
  default) > **verification** (runtime + formal) > **prose** > human review.
- When you correct an agent, prefer a **deterministic check in code** over a rule or a
  comment.
- Agents make testing and verification cheap; spending most tokens on verification is
  reasonable.
- **Don't automate a bad loop**: get the inner loop to high trust before building a
  software factory.

</div>
