# 效率（Productivity）

通用的工作流工具，不限于写代码。

## 用户调用（User-invoked）

只有在你输入它们时才会触发（Claude Code：`disable-model-invocation: true`；Codex：`agents/openai.yaml` 中的 `policy.allow_implicit_invocation: false`）。

- **[grill-me](./grill-me/SKILL.md)**：就某个计划或设计接受连番追问，直到设计树的每个分支都有了答案。
- **[handoff](./handoff/SKILL.md)**：把当前对话压缩成一份交接文档，让另一个代理可以接着做。
- **[teach](./teach/SKILL.md)**：通过多次会话教用户一项新技能或新概念，把当前目录当作一个会保存进度的教学工作区。
- **[to-questionnaire](./to-questionnaire/SKILL.md)**：把一个你独自无法回答的决策变成一份 Markdown 问卷，交给唯一能回答的那个人（可以异步填写，也可以开会时一起填）。
- **[wait-what](./wait-what/SKILL.md)**：一旦某条消息没看懂，马上用它。代理会补上你缺少的背景，用平实的语言和你 `GLOSSARY.md` 里的词汇重新讲一遍。

## 模型调用（Model-invoked）

模型或用户都可以调用（描述中带有丰富的触发措辞，方便模型自动选用）。

- **[grilling](./grilling/SKILL.md)**：就某个计划、决策或想法对用户连番追问，直到设计树的每个分支都有了答案。
- **[writing-for-agents](./writing-for-agents/SKILL.md)**：为代理撰写文档：技能、AGENTS.md/CLAUDE.md，以及代理通过指引找到的任何文档。
