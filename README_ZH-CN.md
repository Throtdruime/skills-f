<p>
  <a href="https://www.aihero.dev/s/skills-newsletter">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skills-repo-dark_2x.png">
      <source media="(prefers-color-scheme: light)" srcset="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skill-repo-light_2x.png">
      <img alt="Skills" src="https://res.cloudinary.com/total-typescript/image/upload/v1777382277/skill-repo-light_2x.png" width="369">
    </picture>
  </a>
</p>

# 给真正工程师的技能集（Skills For Real Engineers）

[![skills.sh](https://skills.sh/b/mattpocock/skills)](https://skills.sh/mattpocock/skills)

这是我每天都在用的代理技能（agent skills），用来做真正的工程开发，而不是凭感觉写代码（vibe coding）。

开发真正的应用很难。GSD、BMAD 和 Spec-Kit 等方法试图通过接管整个流程来帮忙。但这样做的同时，它们拿走了你的控制权，流程中出了 bug 也很难解决。

这些技能的设计原则是：小巧、易于改造、可以自由组合。它们适用于任何模型，背后是几十年的工程经验。尽管拿去折腾，改成你自己的样子。玩得开心。

如果你想及时了解这些技能的更新以及我新做的技能，可以和其他约 60,000 名开发者一起订阅我的通讯：

[订阅通讯](https://www.aihero.dev/s/skills-newsletter)

## 安装（30 秒搞定）

插件会自动更新。[skills.sh](https://skills.sh/mattpocock/skills) 会把可编辑的文件复制到你的项目里，需要你手动更新。每个代理只选其中一种方式，两种都装的话每个技能都会出现两次。

### 1. 获取技能

<details>
<summary><strong>Claude Code</strong></summary>

```bash
claude plugin install mattpocock-skills@claude-plugins-official
```

默认会自动更新。

</details>

<details>
<summary><strong>Codex</strong></summary>

```bash
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
```

启动时自动更新。

</details>

<details>
<summary><strong>GitHub Copilot</strong>（CLI 和 VS Code）</summary>

```bash
copilot plugin marketplace add mattpocock/skills
copilot plugin install mattpocock-skills@mattpocock
```

然后，在 `~/.copilot/settings.json` 中添加以下内容（只需一次）：

```json
{
  "extraKnownMarketplaces": {
    "mattpocock": { "source": { "source": "github", "repo": "mattpocock/skills" }, "autoUpdate": true }
  }
}
```

在 VS Code 中，运行 **Chat: Install Plugin From Source** 并输入 `https://github.com/mattpocock/skills`。它每天自动更新。

</details>

<details>
<summary><strong>Gemini CLI</strong>（手动更新）</summary>

```bash
gemini skills install https://github.com/mattpocock/skills.git --path skills/engineering
gemini skills install https://github.com/mattpocock/skills.git --path skills/productivity
```

重新运行这两条命令即可更新。

</details>

<details>
<summary><strong>其他任何代理，或想要可编辑的文件</strong>（手动更新）</summary>

```bash
npx skills@latest add mattpocock/skills -a <agent>  # cursor, opencode, devin, windsurf, amp, pi; omit -a to choose
```

安装程序询问要安装哪些技能时，记得选上 `setup-matt-pocock-skills`。更新时运行 `npx skills@latest update`，想获取新技能则重新运行 `add`。

</details>

### 2. 运行 `/setup-matt-pocock-skills`

在你的代理中，每个仓库运行一次。它会：

- 问你想用哪个议题跟踪器（GitHub、GitLab、本地文件，或你描述的其他任何工具）
- 问你分诊工单时会打哪些标签（`/triage` 会用到标签）
- 问你想把我们生成的文档保存在哪里

### 3. 搞定，可以开工了。

## 为什么要做这些技能

我做这些技能，是为了解决我在 Claude Code、Codex 和其他编程代理身上反复看到的常见失败模式。

### 问题一：代理没做我想要的事

> "No-one knows exactly what they want"（没有人确切知道自己想要什么）
>
> David Thomas & Andrew Hunt, [The Pragmatic Programmer](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**问题所在**：软件开发中最常见的失败模式是理解不一致。你以为开发者知道你想要什么，结果看到他们做出来的东西，才发现对方根本没理解你。

AI 时代也是一样。你和代理之间存在沟通鸿沟。解决办法是一场**追问会（grilling session）**：让代理就你要做的东西向你提出细致的问题。

**解决办法**是使用：

- [`/grill-me`](./skills/productivity/grill-me/SKILL.md)：用于和代码无关的场景
- [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md)：和 [`/grill-me`](./skills/productivity/grill-me/SKILL.md) 一样，但多了一些好东西（见下文）

这两个是我最受欢迎的技能。它们能帮你在动手之前和代理达成一致，并深入思考你要做的改动。*每次*想做改动时都用一下。

### 问题二：代理太啰嗦了

> With a ubiquitous language, conversations among developers and expressions of the code are all derived from the same domain model.（有了通用语言，开发者之间的对话和代码的表达都源自同一个领域模型。）
>
> Eric Evans, [Domain-Driven-Design](https://www.amazon.co.uk/Domain-Driven-Design-Tackling-Complexity-Software/dp/0321125215)

**问题所在**：项目刚开始时，开发者和他们服务的人（领域专家）通常说着不同的语言。

我和我的代理之间也有同样的隔阂。代理通常是被直接丢进一个项目，然后被要求边做边弄懂各种行话。所以本来 1 个词能说清的事，它们要用 20 个词。

**解决办法**是建立一套共享语言。它是一份文档，帮助代理读懂项目里用到的行话。

<details>
<summary>
示例
</summary>

这是一个[术语表](https://github.com/mattpocock/course-video-manager/blob/076a5a7a182db0fe1e62971dd7a68bcadf010f1c/CONTEXT.md)示例，来自我的 `course-video-manager` 仓库（在那个固定的提交里它还叫 `CONTEXT.md`，那时这些技能还没有更改这个命名约定）。哪一种更好读？

- **之前**：“当课程某个章节里的一节课被变成‘真实的’（也就是在文件系统中给它分配一个位置）时，会出问题”
- **之后**：“物化级联（materialization cascade）出问题了”

这种简洁会在一次又一次的会话中持续带来回报。

</details>

这项能力内置在 [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md) 中。它是一场追问会，同时还帮你和 AI 建立共享语言，并把难以解释的决策记录到 ADR（架构决策记录）里。

这有多强大很难说清楚。它可能是这个仓库里最酷的一项技巧。试试就知道了。

> [!TIP]
> 共享语言除了减少啰嗦，还有很多其他好处：
>
> - **变量、函数和文件的命名保持一致**，都使用这套共享语言
> - 因此，代理**更容易在代码库中找到方向**
> - 代理**花在思考上的 token 也更少**，因为它掌握了一套更简洁的语言

### 问题三：代码跑不起来

> "Always take small, deliberate steps. The rate of feedback is your speed limit. Never take on a task that’s too big."（始终小步、审慎地前进。反馈的速度就是你的速度上限。永远不要接手过大的任务。）
>
> David Thomas & Andrew Hunt, [The Pragmatic Programmer](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**问题所在**：假设你和代理已经就要做什么达成了一致。如果代理*仍然*写出了垃圾代码，怎么办？

这时就该检查你的反馈循环了。如果得不到关于代码实际运行情况的反馈，代理就是在盲飞。

**解决办法**：你需要那一套常规的反馈循环：静态类型、浏览器访问和自动化测试。

对自动化测试来说，红-绿-重构（red-green-refactor）循环至关重要。也就是让代理先写一个会失败的测试，再修复代码让测试通过。这能给代理稳定的反馈，从而写出好得多的代码。

我做了一个 **[`/tdd`](./skills/engineering/tdd/SKILL.md) 技能**，你可以把它放进任何项目。它鼓励红-绿-重构，并就什么是好测试、什么是坏测试给代理提供充分的指导。

针对调试，我还做了一个 **[`/diagnosing-bugs`](./skills/engineering/diagnosing-bugs/SKILL.md)** 技能，把最佳调试实践整合成一个严谨的循环，每个阶段都设有关卡。

### 问题四：我们造出了一团泥球

> "Invest in the design of the system _every day_."（*每天*都要在系统设计上投入。）
>
> Kent Beck, [Extreme Programming Explained](https://www.amazon.co.uk/Extreme-Programming-Explained-Embrace-Change/dp/0321278658)

> "The best modules are deep. They allow a lot of functionality to be accessed through a simple interface."（最好的模块是深的。它们让你通过一个简单的接口就能使用大量功能。）
>
> John Ousterhout, [A Philosophy Of Software Design](https://www.amazon.co.uk/Philosophy-Software-Design-2nd/dp/173210221X)

**问题所在**：大多数用代理做出来的应用都很复杂，难以修改。代理能大幅加快编码速度，同时也加速了软件熵增。代码库正以前所未有的速度变得越来越复杂。

**解决办法**是一种全新的 AI 辅助开发方式：重视代码的设计。

这一点贯穿了这些技能的每一层：

- [`/to-spec`](./skills/engineering/to-spec/SKILL.md) 在创建规格文档之前，会先问清楚你要改动哪些模块

最关键的是，[`/improve-codebase-architecture`](./skills/engineering/improve-codebase-architecture/SKILL.md) 会扫描代码库，寻找让模块更“深”的机会，并把候选项交给你。我建议每隔几天在你的代码库上运行一次。它负责勘察，不负责救场：在真正老旧的代码库上，它能找到真实的候选项，但不会替你把泥球理顺。

### 总结

软件工程的基本功比以往任何时候都更重要。这些技能是我尽最大努力的成果：把这些基本功提炼成可重复的实践，帮你交付职业生涯中最好的应用。玩得开心。

## 参考

这些技能按一个维度划分：谁能调用它们。**用户调用**的技能只有在你输入它们时（例如 `/grill-me`）才会触发，它们的职责是编排流程。**模型调用**的技能既可以由你调用，*也可以*在任务合适时由代理自动选用，它们承载可复用的方法。用户调用的技能可以调用模型调用的技能，但绝不会调用另一个用户调用的技能。

### 工程（Engineering）

我每天写代码时用的技能。

**用户调用**

- **[ask-matt](./skills/engineering/ask-matt/SKILL.md)**：询问哪个技能或流程适合你的情况。本仓库所有用户调用技能的导航入口。
- **[grill-with-docs](./skills/engineering/grill-with-docs/SKILL.md)**：一场追问会，同时构建项目的领域模型，随时打磨术语，并同步更新 `GLOSSARY.md` 和 ADR。
- **[triage](./skills/engineering/triage/SKILL.md)**：让 issue 在由分诊角色组成的状态机中流转。
- **[improve-codebase-architecture](./skills/engineering/improve-codebase-architecture/SKILL.md)**：扫描代码库，寻找让模块更“深”的机会，以可视化 HTML 报告呈现，再针对你选中的那一项深入追问。
- **[setup-matt-pocock-skills](./skills/engineering/setup-matt-pocock-skills/SKILL.md)**：为工程类技能配置本仓库（议题跟踪器、分诊标签、领域文档布局）。在使用其他工程类技能之前，每个仓库运行一次。
- **[to-spec](./skills/engineering/to-spec/SKILL.md)**：把当前对话整理成规格文档并发布到议题跟踪器。不再追问，只汇总已经讨论过的内容。
- **[to-tickets](./skills/engineering/to-tickets/SKILL.md)**：把任意计划、规格文档或对话拆分成一组曳光弹式工单，每个工单都注明它的阻塞关系，可以写成本地文件中的文本，也可以是真正跟踪器上的原生阻塞链接。
- **[implement](./skills/engineering/implement/SKILL.md)**：完成规格文档或一组工单所描述的工作，在事先约定好的接缝处运用 `/tdd`，提交前用 `/code-review` 收尾。
- **[implement-spec](./skills/engineering/implement-spec/SKILL.md)**：在一个集成分支上实现整份规格文档。把工单当作任务图来推进，在所有已就绪的工单上同时运行实现子代理，最大限度并发，最后用 `/code-review` 收尾。
- **[wayfinder](./skills/engineering/wayfinder/SKILL.md)**：把一大块工作（超出单个代理会话能容纳的量）规划成议题跟踪器上一张共享的决策工单地图，再逐个解决，直到通往目标的路径变得清晰。
- **[retro](./skills/engineering/retro/SKILL.md)**：在一次会话结束后，为编程代理的工作环境（导航、自动化检查、编码规范、引导文件、工具）提出改进建议，按严重程度从高到低排列。

**模型调用**

- **[prototype](./skills/engineering/prototype/SKILL.md)**：构建一个用完即弃的原型来回答设计问题：针对状态或逻辑问题，做一个可分享的单个 HTML 文件；针对 UI 问题，在同一个路由里做几个差异很大、可来回切换的 UI 方案。
- **[diagnosing-bugs](./skills/engineering/diagnosing-bugs/SKILL.md)**：针对疑难 bug 和性能退化的严谨诊断循环：建立一个遇到这个 bug 就会亮红灯的反馈循环 → 最小化 → 提出假设 → 埋点观测 → 修复 → 回归测试。
- **[research](./skills/engineering/research/SKILL.md)**：基于高可信度的一手资料调查问题，并把结论整理成仓库中带引用的 Markdown 文件，以后台代理的方式运行。
- **[tdd](./skills/engineering/tdd/SKILL.md)**：采用红-绿-重构循环的测试驱动开发。一次一个垂直切片地开发功能或修复 bug。
- **[domain-modeling](./skills/engineering/domain-modeling/SKILL.md)**：主动构建并打磨项目的领域模型：对照术语表推敲术语，用边界场景做压力测试，并同步更新 `GLOSSARY.md` 和 ADR。
- **[codebase-design](./skills/engineering/codebase-design/SKILL.md)**：设计深模块的共享方法与词汇：小接口背后藏着大量行为，放在干净的接缝处，并能通过这个接口进行测试。
- **[code-review](./skills/engineering/code-review/SKILL.md)**：对自某个固定点以来的改动做两个维度的审查：**规范**（是否遵循本仓库的编码规范，以及 Fowler 代码坏味道基线？）和**规格**（是否忠实实现了最初的 issue 或规格文档？），两项审查在并行的子代理中运行，互不干扰。
- **[pr](./skills/engineering/pr/SKILL.md)**：PR 描述应有的结构：用最精简的可视化方式讲清改动的摘要，证明改动有效的前后对比，以及合并风险判断（单向门还是双向门，以及影响范围）。
- **[wizard](./skills/engineering/wizard/SKILL.md)**：生成一个交互式 bash 向导，带人一步步完成只有人才能执行的操作：配置基础设施、设置凭据或 CI 密钥、操作不熟悉的第三方控制台，或执行一次性的迁移或切换。

### 效率（Productivity）

通用的工作流工具，不限于写代码。

**用户调用**

- **[grill-me](./skills/productivity/grill-me/SKILL.md)**：就某个计划或设计接受连番追问，直到设计树的每个分支都有了答案。
- **[handoff](./skills/productivity/handoff/SKILL.md)**：把当前对话压缩成一份交接文档，让另一个代理可以接着做。
- **[teach](./skills/productivity/teach/SKILL.md)**：通过多次会话教用户一项新技能或新概念，把当前目录当作一个会保存进度的教学工作区。
- **[to-questionnaire](./skills/productivity/to-questionnaire/SKILL.md)**：把一个你独自无法回答的决策变成一份 Markdown 问卷，交给唯一能回答的那个人，可以异步填写，也可以开会时一起填。它追问的是这份问卷怎么发（发给谁、你需要拿回什么），而不是问卷涉及的话题本身。
- **[wait-what](./skills/productivity/wait-what/SKILL.md)**：一旦某条消息没看懂，马上用它。代理会补上你缺少的背景，用平实的语言和你 `GLOSSARY.md` 里的词汇重新讲一遍。

**模型调用**

- **[grilling](./skills/productivity/grilling/SKILL.md)**：就某个计划、决策或想法对用户连番追问，直到设计树的每个分支都有了答案。它是 `grill-me`、`grill-with-docs`、`triage`、`wayfinder` 和 `improve-codebase-architecture` 背后可复用的追问基础能力。
- **[writing-for-agents](./skills/productivity/writing-for-agents/SKILL.md)**：为代理撰写文档：技能、AGENTS.md/CLAUDE.md，以及代理通过指引找到的任何文档。
