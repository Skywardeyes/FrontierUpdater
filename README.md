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

It now supports three usage modes:

- **Interactive mode**: first-time setup or manual refresh with user-confirmed sources.
- **Scheduled mode**: recurring automation that uses existing confirmed sources and appends useful updates.
- **Review mode**: collect candidate updates without editing files.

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

## Usage Guide

### 1. Interactive Setup

Use this mode for a new technical note, or when you want to rebuild the priority source list.

Example:

```text
Use frontier-sync in interactive mode to set up frontier information sync for:

D:\path\to\MCP.md

First propose 3-10 priority information sources, ask me which ones to keep or add, then write the confirmed sources into the note and append today's frontier update.
```

Expected behavior:

1. The agent reads the target note.
2. The agent proposes priority sources.
3. The user confirms sources.
4. The agent writes `前沿同步优先信息源`.
5. The agent appends a dated `前沿信息同步` update.

### 2. Manual Refresh

Use this when a note already has confirmed sources and you want to manually refresh it now.

Example:

```text
Use frontier-sync to refresh the frontier information section of:

D:\path\to\MCP.md

Use the existing priority sources in the note. Append a new dated update only if there is meaningful new information.
```

### 3. Review Mode

Use this when you want to preview possible updates before editing the note.

Example:

```text
Use frontier-sync in review mode for:

D:\path\to\Agent.md

Collect recent frontier updates from the note's priority sources, but do not edit the file. Show me the proposed dated update first.
```

### 4. Scheduled Mode

FrontierUpdater can be combined with Codex scheduled automations.

Recommended workflow:

1. Run the skill once in interactive mode for each target note.
2. Confirm and write the note's `前沿同步优先信息源` section.
3. Create a scheduled Codex automation that runs every few days.
4. In scheduled mode, the automation uses existing confirmed sources and does not ask for source confirmation.

Example scheduled prompt:

```text
Use frontier-sync in scheduled mode to update the following Obsidian technical notes:

- D:\path\to\MCP.md
- D:\path\to\Agent.md

Rules:
1. Use each document's existing "前沿同步优先信息源" section.
2. Skip documents that have no confirmed priority source section.
3. Append a new dated "前沿信息同步" entry only when there is meaningful new information.
4. Never delete or rewrite previous dated entries.
5. Report which files were updated, skipped, or unchanged.
```

For most technical notes, every three days or weekly is usually better than daily, because it reduces noisy low-value updates.

### 5. Creating a Codex Scheduled Automation

In Codex, ask for a recurring automation in plain language.

Example:

```text
Create a Codex scheduled automation named "Frontier sync for Agent notes".

Run every 3 days at 9:00 AM.

Use frontier-sync in scheduled mode to update:

- D:\path\to\MCP.md
- D:\path\to\Prompt.md
- D:\path\to\Agent.md

Use each note's existing priority sources, skip notes without confirmed sources, append only meaningful updates, and never delete previous dated entries.
```

### 6. Changing the Schedule

Users can change the schedule later by asking Codex in natural language.

Examples:

```text
Change "Frontier sync for Agent notes" to run every day at 9:00 AM.
```

```text
Change "Frontier sync for Agent notes" to run every Monday at 9:00 AM.
```

```text
Change "Frontier sync for Agent notes" to run every Monday and Thursday at 9:00 AM.
```

```text
Change "Frontier sync for Agent notes" to run on the first day of every month at 9:00 AM.
```

Recommended frequencies:

| Frequency | When to use |
|-----------|-------------|
| Daily | Fast-moving technologies, active standards, security-sensitive topics |
| Every 3 days | General frontier tracking with moderate noise |
| Weekly | Stable technologies or personal knowledge bases |
| Monthly | Mature technologies or low-change reference notes |

### 7. Pausing, Resuming, or Deleting the Automation

Examples:

```text
Pause "Frontier sync for Agent notes".
```

```text
Resume "Frontier sync for Agent notes".
```

```text
Delete "Frontier sync for Agent notes".
```

### 8. Adding or Removing Target Notes

Example:

```text
Update "Frontier sync for Agent notes" to also include:

D:\path\to\NewTechnology.md
```

Example:

```text
Remove D:\path\to\OldTechnology.md from "Frontier sync for Agent notes".
```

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
