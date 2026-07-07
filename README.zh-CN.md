# FrontierUpdater

**语言：** [English](README.md) | 简体中文

FrontierUpdater 是一个面向 Codex、Claude 以及类似 AI Agent 的初版 skill，用于给 Obsidian 技术文档维护“前沿信息同步”板块。

它适合用于个人或团队的技术知识库。给定一篇 Markdown 技术文档后，该 skill 会引导 Agent 完成以下流程：

1. 阅读文档内容，判断文档对应的技术主题。
2. 根据主题提出 3-10 个“前沿同步优先信息源”候选。
3. 先询问用户：哪些保留、哪些删除、是否需要补充。
4. 用户确认后，将信息源写入文档末尾的 `前沿同步优先信息源` 板块。
5. 再根据确认的信息源和网络资料收集该技术的最新发展。
6. 在 `前沿信息同步` 板块下按日期追加本次更新，不删除历史更新。

目前 skill 支持三种使用模式：

- **interactive（交互模式）**：适合首次配置或手动刷新，需要用户确认信息源。
- **scheduled（定时模式）**：适合 Codex scheduled automation，使用已有确认信息源自动追加有价值的更新。
- **review（审阅模式）**：只收集候选更新并输出建议，不直接修改文件。

这是该 skill 的初版，目标是先把流程跑通并固化下来。它目前还比较朴素，后续仍需要结合真实使用继续优化，例如更好的信息源筛选、更稳健的文档结构识别、更完善的链接校验等。

## 仓库结构

```text
frontier-sync/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    └── section-templates.md
```

## 安装方式

将 `frontier-sync` 文件夹复制到你的 Agent skill 目录中。

对于 Codex 风格的本地 skill，常见位置包括：

```text
~/.codex/skills/frontier-sync
<你的 Obsidian 仓库>/.codex/skills/frontier-sync
```

复制完成后，如有需要，重启或刷新你的 Agent 环境。

## 使用方式

示例请求：

```text
使用 frontier-sync 更新我的 MCP 技术文档的前沿信息同步板块。
```

按照 skill 设计，Agent 应先提出优先信息源候选，并等待用户确认，然后再写入信息源板块和追加本次前沿同步内容。

## 定时同步

FrontierUpdater 可以和 Codex scheduled automation 结合使用。

推荐流程：

1. 先对每篇目标文档手动运行一次 interactive 模式。
2. 确认并写入该文档的 `前沿同步优先信息源`。
3. 再创建 Codex 定时任务，例如每三天运行一次。
4. 定时模式下，automation 使用已有确认信息源，不再反复询问用户确认来源。

定时任务提示词示例：

```text
使用 frontier-sync scheduled 模式更新以下 Obsidian 技术文档：

- D:\path\to\MCP.md
- D:\path\to\Agent.md

规则：
1. 使用每篇文档已有的“前沿同步优先信息源”。
2. 如果某篇文档没有已确认的信息源板块，则跳过并报告需要先完成 interactive 配置。
3. 只有发现有意义的新信息时，才追加新的“前沿信息同步”日期条目。
4. 不删除、不改写历史日期条目。
5. 完成后报告哪些文件已更新、跳过或无变化。
```

对大多数技术文档来说，每三天或每周同步通常比每天同步更合适，可以减少低价值噪声。

## 设计原则

- 追加式历史：不删除已有日期的前沿同步内容。
- 信息源需确认：先让用户确认优先信息源，再写入文档。
- 优先参考一手资料：官方规范、官方文档、SDK 仓库、工程博客和论文。
- 兼容 Obsidian Markdown：保留 frontmatter、wikilink、callout、标题结构和原有顺序。
- 总结必须有来源：附带链接，并区分事实和推断。

## 当前状态

这是一个初版实现，还有不少可以改进的地方。可能的后续方向包括：

- 针对小众技术做更好的信息源筛选。
- 更稳健地处理标题结构不规范的文档。
- 增加链接有效性和板块位置校验。
- 补充 Codex 之外更多 Agent 环境的使用示例。

欢迎提出 issue、改进建议或实际使用反馈。

## English

English documentation is available in [README.md](README.md).
