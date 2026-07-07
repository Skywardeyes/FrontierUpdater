# Frontier Sync Section Templates

## Priority Source Section

```markdown
## 前沿同步优先信息源

以后更新本文的“前沿信息同步”时，优先参考以下信息源中最近发布或更新的相关内容：

| 优先级 | 信息源 | 类型 | 关注重点 |
|--------|--------|------|----------|
| 1 | [Source Name](https://example.com) | 官方文档 | 关注点 |
| 2 | [Source Name](https://example.com) | 论文/综述 | 关注点 |
```

## Frontier Update Section

```markdown
## 前沿信息同步

### YYYY-MM-DD

本次同步时，{技术主题} 的前沿主要集中在 ...

几个值得关注的方向：

1. **方向一**：简要说明，并说明为什么重要。
2. **方向二**：简要说明，并说明为什么重要。
3. **方向三**：简要说明，并说明为什么重要。

可继续跟踪：

- [Source](https://example.com)
- [Source](https://example.com)
```

## Candidate Source Proposal

```markdown
我建议将以下来源作为该文档的“前沿同步优先信息源”：

| 保留? | 信息源 | 类型 | 为什么优先参考 |
|------|--------|------|----------------|
| 建议保留 | [Official Spec](https://example.com) | 官方规范 | 该技术的主规范来源 |
| 建议保留 | [SDK Docs](https://example.com) | SDK 文档 | 反映工程实践和接口变化 |

你希望保留哪些、删除哪些、或者补充哪些？你回复“都保留”也可以。
```

## Scheduled Automation Prompt

```text
Use frontier-sync in scheduled mode to update the following Obsidian technical notes:

- <absolute-path-to-note-1.md>
- <absolute-path-to-note-2.md>

Rules:
1. Use each document's existing "前沿同步优先信息源" section.
2. Do not ask for source confirmation during this scheduled run.
3. If a document has no confirmed priority source section, skip it and report that it needs interactive setup.
4. Search confirmed priority sources first, then recent official docs, SDK release notes, papers, or engineering posts when relevant.
5. Append a new dated "前沿信息同步" entry only when there is meaningful new information.
6. Never delete or rewrite previous dated entries.
7. Report which files were updated, skipped, or unchanged.
```

## Review Mode Output

```markdown
以下是建议追加到 `{document}` 的前沿信息同步草稿。本次未修改文件。

### YYYY-MM-DD

本次同步时，...

可继续跟踪：

- [Source](https://example.com)
```

## Source Type Vocabulary

- 官方规范
- 官方文档
- SDK / 仓库
- 工程博客
- 论文 / 综述
- 标准组织
- 框架文档
