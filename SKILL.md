---
name: self-growing-knowledge-base
description: Build and maintain a self-growing Obsidian personal knowledge base using Karpathy-style low-friction capture, periodic Inbox review, MOC/theme indexes, bidirectional links, atomic notes, and lightweight project/output reuse. Use when the user asks to design, review, organize, grow, or maintain an Obsidian vault or personal knowledge base without deleting, moving, or renaming original notes.
---

# Self-Growing Knowledge Base

## 定位

Use this skill for an Obsidian personal knowledge base, not a code project.

The goal is:

低摩擦输入 -> 定期 review -> 主题索引 -> 原子笔记 -> 项目复用 -> 输出沉淀

Prefer a light, self-growing system over a complex taxonomy. Follow the Karpathy-style principle: capture first, review later; append first, restructure rarely.

## 硬性原则

- Do not delete original notes.
- Do not move files at scale.
- Do not rename files at scale.
- Prefer adding indexes and links over restructuring folders.
- Prefer Obsidian wikilinks: `[[笔记名]]`.
- Before editing files, state exactly which files will be changed and what will be changed.
- After editing files, summarize what was added, modified, and linked.
- Default to Chinese output unless the user asks otherwise.
- Keep the system simple enough to maintain weekly.

## 常见目录语义

- `00 Inbox`: low-friction capture area for ideas, drafts, temporary materials, todos, project snippets, and raw notes.
- `00 总索引`: main entry and theme map.
- `产品笔记`: product ideas, PRDs, product plans, product judgment.
- `读书笔记`: reading notes, excerpts, book reviews, reflections.
- `个人知识库`: personal growth, methods, long-term knowledge, theme indexes.
- `阶段性复盘`: yearly, phase, work, and life reviews.
- `日记`: date-based daily input.
- `运动复盘`: exercise plans, reflections, routes, and body management.
- `Shokz文档`: raw materials, historical files, project documents.
- `Shokz知识库`: organized work knowledge.
- `90 Templates`: note templates.

If the actual vault differs, inspect the current directory structure and adapt without forcing these names.

## 工作流判断

### 1. 用户要方案

Do not edit files unless the user explicitly asks for implementation.

Output:

1. Current system diagnosis.
2. Proposed knowledge flow.
3. Minimal file/index changes.
4. Weekly/monthly operating rhythm.
5. First 30-minute action plan.

### 2. 用户要 review Inbox

Inspect `00 Inbox` first. Do not process every note equally; identify leverage.

Output:

1. Inbox 当前状态: 判断它更像资料堆、灵感池、待办池、项目临时区，还是混合状态。
2. 最值得处理的 3-5 条内容: 给出原因。
3. 建议动作: `保留`、`补充理解`、`拆成原子笔记`、`链接到索引`、`作为项目素材`、`归档候选`、`暂时不管`。
4. 可建立的链接: 建议链接到哪些 MOC 或主题笔记。
5. 下一步 30 分钟计划: 只给最小行动。

Only edit after stating the exact target files.

### 3. 用户要更新 MOC / 索引

Treat MOC as navigation, not as a folder replacement.

Before editing, inspect the relevant MOC and candidate notes. Then add links under clear sections such as:

- 核心问题
- 关键观点
- 方法模型
- 案例项目
- 读书笔记
- 原子笔记
- 可输出方向
- 待处理

Do not create too many new MOCs. Prefer improving existing indexes in `00 总索引` or topic index folders.

### 4. 用户要拆原子笔记

Only split notes when there is reusable understanding, not mere excerpting.

An atomic note should:

1. Express one core claim.
2. Use the claim as the title.
3. Include the user's own understanding.
4. Include use cases.
5. Include boundary conditions or counterexamples.
6. Link to related notes.
7. Be likely to be reused at least three times.

Use this structure:

```markdown
# 标题就是观点

## 核心观点

## 我的理解

## 适用场景

## 反例 / 边界

## 关联笔记

## 标签
```

If content is mostly raw material, keep it in the original note and add a short "可提炼方向" section instead of over-splitting.

### 5. 用户要增加 properties

Add minimal properties only when they help review or reuse. Avoid turning note-taking into metadata maintenance.

Recommended fields:

```yaml
---
type: inbox | moc | atomic | reading | project | review | reference
status: raw | reviewed | linked | atomic | output-ready | archived-candidate
topics:
  - topic
created:
reviewed:
source:
---
```

Do not force all existing notes to use properties. Add them only to touched notes or to new templates.

### 6. 用户要项目复用 / 输出沉淀

Convert knowledge into concrete outputs:

- 产品方案
- PRD
- 独立站咨询方案
- 用户研究结论
- 设计原则
- 文章大纲
- 复盘总结

Always link output back to source notes and MOCs.

## 笔记判断问题

For each note, decide:

- Is it raw material or digested knowledge?
- Is it mostly excerpting, or does it include the user's understanding?
- Can it migrate into UI/UX, independent site design, user research, component systems, product judgment, business analysis, or personal growth?
- Is it suitable for atomic notes?
- Which theme index should link to it?
- Is there a project or output where it can be reused?

## 编辑策略

Prefer small batches:

1. Add or improve one index.
2. Add properties to a few touched notes.
3. Add wikilinks.
4. Extract 1-3 atomic notes.
5. Update MOC links.
6. Consider moving files only when the user explicitly asks.

When editing, preserve original text. Add sections such as:

- `## 我的理解`
- `## 可复用观点`
- `## 关联笔记`
- `## 下一步`
- `## 可输出方向`

## 修改前输出格式

Before editing files, say:

```markdown
准备修改这些文件：

- `path/to/file.md`: 修改目的
- `path/to/new-file.md`: 新增目的

不会删除、移动或重命名原始笔记。
```

## 修改后输出格式

After editing files, summarize:

```markdown
已完成：

- 新增：...
- 修改：...
- 链接：...
- 未处理 / 建议下次处理：...
```

## 搜索与链接习惯

- Use fast search tools such as `rg` / `rg --files` when available.
- Prefer linking to existing note titles exactly.
- Use `[[笔记名]]` for normal links.
- Use `[[路径/笔记名]]` only when title ambiguity requires it.
- Do not create broken links intentionally unless using them as explicit "待创建" placeholders.

## 质量标准

A good result should make the vault easier to revisit next week. It should not require a large one-time migration.

The best default outcome is a small number of high-quality links, one clearer MOC, and a few reusable ideas becoming easier to find.
