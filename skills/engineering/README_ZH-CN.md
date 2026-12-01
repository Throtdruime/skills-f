# 工程（Engineering）

我每天写代码时用的技能。

## 用户调用（User-invoked）

只有在你输入它们时才会触发（Claude Code：`disable-model-invocation: true`；Codex：`agents/openai.yaml` 中的 `policy.allow_implicit_invocation: false`）。

- **[ask-matt](./ask-matt/SKILL.md)**：询问哪个技能或流程适合你的情况。本仓库所有用户调用技能的导航入口。
- **[grill-with-docs](./grill-with-docs/SKILL.md)**：一场追问会，同时构建项目的领域模型，随时打磨术语，并同步更新 `GLOSSARY.md` 和 ADR。
- **[triage](./triage/SKILL.md)**：让 issue 在由分诊角色组成的状态机中流转。
- **[improve-codebase-architecture](./improve-codebase-architecture/SKILL.md)**：扫描代码库，寻找让模块更“深”的机会，以可视化 HTML 报告呈现，再针对你选中的那一项深入追问。
- **[setup-matt-pocock-skills](./setup-matt-pocock-skills/SKILL.md)**：为工程类技能配置本仓库（议题跟踪器、分诊标签、领域文档布局）。每个仓库运行一次。
- **[to-spec](./to-spec/SKILL.md)**：把当前对话整理成规格文档并发布到议题跟踪器。
- **[to-tickets](./to-tickets/SKILL.md)**：把任意计划、规格文档或对话拆分成一组曳光弹式工单，每个工单都注明它的阻塞关系，可以写成本地文件中的文本，也可以是真正跟踪器上的原生阻塞链接。
- **[implement](./implement/SKILL.md)**：完成规格文档或一组工单所描述的工作，在事先约定好的接缝处运用 `/tdd`，提交前用 `/code-review` 收尾。
- **[implement-spec](./implement-spec/SKILL.md)**：在一个集成分支上实现整份规格文档。把工单当作任务图来推进，在所有已就绪的工单上同时运行实现子代理，最大限度并发，最后用 `/code-review` 收尾。
- **[wayfinder](./wayfinder/SKILL.md)**：把一大块工作（超出单个代理会话能容纳的量）规划成议题跟踪器上一张共享的决策工单地图，逐个解决，直到通往目标的路径变得清晰。
- **[retro](./retro/SKILL.md)**：在一次会话结束后，为编程代理的工作环境（导航、自动化检查、编码规范、引导文件、工具）提出改进建议，按严重程度从高到低排列。

## 模型调用（Model-invoked）

模型或用户都可以调用（描述中带有丰富的触发措辞，方便模型自动选用）。

- **[prototype](./prototype/SKILL.md)**：构建一个用完即弃的原型来回答设计问题：针对状态或逻辑，做一个可分享的单个 HTML 文件；或者做几个可来回切换的 UI 方案。

- **[diagnosing-bugs](./diagnosing-bugs/SKILL.md)**：针对疑难 bug 和性能退化的严谨诊断循环：建立一个遇到这个 bug 就会亮红灯的反馈循环 → 最小化 → 提出假设 → 埋点观测 → 修复 → 回归测试。
- **[research](./research/SKILL.md)**：基于高可信度的一手资料调查问题，并把结论整理成仓库中带引用的 Markdown 文件，以后台代理的方式运行。
- **[tdd](./tdd/SKILL.md)**：采用红-绿-重构循环的测试驱动开发。一次一个垂直切片地开发功能或修复 bug。
- **[domain-modeling](./domain-modeling/SKILL.md)**：主动构建并打磨项目的领域模型：推敲术语，用场景做压力测试，并同步更新 `GLOSSARY.md` 和 ADR。
- **[codebase-design](./codebase-design/SKILL.md)**：设计深模块的共享方法与词汇：小接口、干净的接缝，并能通过接口进行测试。
- **[code-review](./code-review/SKILL.md)**：对自某个固定点以来的改动做两个维度的审查：**规范**（是否遵循本仓库的编码规范，以及 Fowler 代码坏味道基线？）和**规格**（是否忠实实现了最初的 issue 或规格文档？），两项审查在并行的子代理中运行。
- **[pr](./pr/SKILL.md)**：PR 描述应有的结构：用最精简的可视化方式讲清改动的摘要，证明改动有效的前后对比，以及合并风险判断（单向门还是双向门，以及影响范围）。
- **[wizard](./wizard/SKILL.md)**：生成一个交互式 bash 向导，带人一步步完成只有人才能执行的操作：配置基础设施、设置凭据或 CI 密钥、操作不熟悉的第三方控制台，或执行一次性的迁移或切换。
