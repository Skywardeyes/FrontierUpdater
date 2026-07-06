# FrontierUpdater

**Language:** English | [简体中文](README.zh-CN.md)

FrontierUpdater is an early-stage Codex/agent skill for maintaining append-only frontier research updates in Obsidian technical notes.

It is designed for users who manage technical knowledge bases with tools such as Codex, Claude, or similar AI agents. Given a Markdown technical document, the skill helps the agent:

1. Read the document and infer its technical topic.
2. Propose 3-10 priority information sources.
3. Ask the user which sources to keep, remove, or add.
4. Write the confirmed sources into a `前沿同步优先信息源` section.
5. Search recent official docs, papers, SDK updates, and other high-quality sources.
6. Append a dated `前沿信息同步` update without deleting previous updates.

This repository currently contains the first version of the skill. It is intentionally modest and procedural. The workflow should improve over time through real use, better source-ranking heuristics, stronger validation, and broader compatibility testing.

## Repository Layout

```text
frontier-sync/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    └── section-templates.md
```

## Installation

Copy the `frontier-sync` folder into your agent's skill directory.

For Codex-style local skills, this is commonly one of:

```text
~/.codex/skills/frontier-sync
<your-vault>/.codex/skills/frontier-sync
```

Restart or reload your agent environment if needed.

## Usage

Example request:

```text
Use frontier-sync to update the frontier information section of my MCP technical note.
```

The skill should first propose priority sources and ask for confirmation before writing the source section or appending the update.

## Design Principles

- Append-only history: never delete previous dated frontier updates.
- User-confirmed sources: ask before writing the priority source list.
- Prefer primary sources: official specs, official docs, SDK repos, engineering blogs, and papers.
- Obsidian-friendly Markdown: preserve frontmatter, wikilinks, callouts, headings, and existing section order.
- Source-backed summaries: include links and distinguish inference from stable facts.

## Current Status

This is an initial version and almost certainly has room for improvement. Areas that may need iteration include:

- Better source selection for niche technologies.
- More robust handling of documents with unusual heading structures.
- Optional automation for validating links and section placement.
- Examples for more agent environments beyond Codex-style skills.

Contributions, issues, and practical feedback are welcome.

## 中文说明

中文说明请见 [README.zh-CN.md](README.zh-CN.md)。
