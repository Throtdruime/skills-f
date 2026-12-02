# 开发中（In Progress）

测试版。这些技能是有意公开的：欢迎试用，并告诉我哪里出了问题。在升级到稳定分类之前，它们不会包含在插件和顶层 README 中，也没有文档页面，并且随时可能变更或消失，恕不另行通知。

插件不会提供这些技能。请直接单独安装：

```bash
npx skills@latest add mattpocock/skills --skill=<name>
```

- **[loop-me](./loop-me/SKILL.md)**：通过多次会话接受追问，把你的想法逐步打磨成可落地的工作流规格，并把当前目录当作一个会保存进度的工作区。由用户调用。
- **[writing-beats](./writing-beats/SKILL.md)**：像“自选冒险”互动故事那样，把文章塑造成由一个个节拍构成的旅程。先选一个起始节拍，只写这一个节拍，再转向下一个，直到文章自然结束。
- **[writing-fragments](./writing-fragments/SKILL.md)**：一场追问会，从你身上挖掘写作片段（形式各异的零散素材），并把它们追加到同一份文档中，作为将来写文章的原始素材。
- **[writing-shape](./writing-shape/SKILL.md)**：拿一份装有原始素材的 markdown 文件，逐段把它打磨成一篇文章，每一步都推敲格式上的选择。
- **[claude-handoff](./claude-handoff/SKILL.md)**：把当前对话交接给一个全新的后台代理，让它立即接手工作，通过 `claude --bg` 传入一份交接摘要作为起点。由用户调用。
- **[setup-ts-deep-modules](./setup-ts-deep-modules/SKILL.md)**：在 TypeScript 仓库中接入 dependency-cruiser，让每个包都成为深模块：实现细节藏在子文件夹中，只能通过入口文件访问，测试也通过这些入口来进行。由用户调用。
- **[software-factory](./software-factory/SKILL.md)**：设计软件工厂的共享语言：它运行哪些任务，接入哪些服务。配合追问会一起使用。由用户调用。
- **[chief-of-staff](./chief-of-staff/SKILL.md)**：把工作委派给全新的子代理，并把从中学到的东西记在按日期整理的 wiki 里，方便下一次会话接着做。由用户调用。
- **[perfect-docs](./perfect-docs/SKILL.md)**：软件库文档站的目标状态：快速开始、Learn、Guides 与 Reference，每条事实只保留唯一出处，按学习图谱顺序组织概念，每个代码示例都对照源码校验，覆盖全部导出项，并配齐严格的交叉链接与重定向。
