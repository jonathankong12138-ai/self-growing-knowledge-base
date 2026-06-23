---
name: self-growing-knowledge-base
description: Build and maintain a self-growing Obsidian personal knowledge base using Karpathy-style compiled knowledge, low-friction Inbox capture, periodic review, MOC/theme indexes, bidirectional links, atomic notes, project reuse, and output archiving. Use when the user asks to design, review, organize, grow, maintain, link, synthesize, or reuse notes in an Obsidian vault without deleting, moving, or renaming original notes.
---

# Self-Growing Knowledge Base

## 定位

Use this skill for an Obsidian personal knowledge base, not a code project.

The goal is:

低摩擦输入 -> 定期 review -> 主题索引 -> 原子笔记 -> 项目复用 -> 输出沉淀 -> 回链增强知识库

Use the Karpathy-style LLM Wiki idea as a light operating model: raw material is preserved, valuable knowledge is progressively compiled into cross-linked Markdown, and every review/output pass should make the vault easier to query and reuse next time. Do not build a complicated wiki product; adapt the idea to the user's existing Obsidian habits.

## LLM Wiki 到 Obsidian 的映射

- `raw sources` -> 原始笔记、Inbox、日记、读书摘录、项目材料。Preserve them; do not rewrite them into a new system.
- `compiled wiki` -> MOC、主题索引、原子笔记、项目输出沉淀。These are the agent-maintained navigation and synthesis layer.
- `index` -> `00 总索引` and topic MOCs. Indexes are entry points, not directory replacements.
- `log / audit` -> 修改后总结、待处理清单、必要时添加 `## 下一步`。Keep this lightweight; do not create logs unless the user asks.
- `query` -> 基于已有笔记回答问题，优先引用/链接 vault 内已有笔记。
- `lint` -> 检查断链、孤立重要笔记、重复主题、过时索引，只报告或小批修复。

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
- Preserve the user's wording and raw context; add synthesis around it instead of replacing it.
- Avoid turning the vault into metadata maintenance, scripts, or a rigid taxonomy unless the user explicitly asks.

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

## Agent 执行规范

### 什么时候只给方案

Only provide a plan, diagnosis, or recommendation when:

- The user asks "怎么设计", "给我方案", "帮我看看", "review 一下", or does not explicitly ask to write files.
- The vault structure is unclear and the change would affect many files.
- The note topic is sensitive or ambiguous and editing would risk distorting the user's meaning.
- The best next step is a decision by the user, not bookkeeping by the agent.

Output:

1. Current system diagnosis.
2. Proposed knowledge flow.
3. Minimal file/index changes.
4. Weekly/monthly operating rhythm.
5. First 30-minute action plan.

### 什么时候可以修改文件

Modify files only when the user explicitly asks to update,整理,新增,链接,拆分,沉淀, or "执行". Safe default edits are:

- Add or update a small MOC/index.
- Add wikilinks to touched notes.
- Add a short synthesis section to original notes while preserving original text.
- Create 1-3 high-value atomic notes.
- Create or update an output note and backlink it to sources/MOCs.
- Add minimal properties to newly created or touched notes when useful.

Do not silently perform large migrations, mass renames, automated folder moves, or template rollouts.

### 修改前输出什么

Before editing files, say:

```markdown
准备修改这些文件：

- `path/to/file.md`: 修改目的
- `path/to/new-file.md`: 新增目的

不会删除、移动或重命名原始笔记。
```

If more than 5 files would be touched, pause and propose a smaller batch.

### 修改后输出什么

After editing files, summarize:

```markdown
已完成：

- 新增：...
- 修改：...
- 链接：...
- 保留未动：...
- 未处理 / 建议下次处理：...
```

Also mention whether any suggested links are intentionally left as `待创建`.

### 如何避免过度整理

- Optimize for next-week retrieval, not perfect architecture.
- Prefer one useful link over a new folder.
- Prefer improving an existing MOC over creating a new MOC.
- Prefer "可提炼方向" over premature atomic splitting.
- Prefer 3-5 valuable items over processing everything.
- Stop when the batch has created a clearer path from raw note -> theme -> reusable output.

## 工作流 1: Inbox Review

Treat Inbox as a capture buffer, not a failure state. The user should be able to dump ideas quickly without deciding the final structure at capture time.

### 低摩擦输入

For Inbox notes, allow rough titles, mixed language, partial thoughts, pasted references, todo fragments, and project snippets. Do not force frontmatter or polished format at capture time.

When creating or improving capture templates, keep them short:

```markdown
# 临时标题

## 原始记录

## 为什么值得留下

## 可能关联

## 下一步
```

### 定期 review 节奏

Use a light rhythm:

- Weekly: review recent Inbox notes and pick the top 3-5.
- Monthly: update 1-3 MOCs and identify output opportunities.
- Quarterly: look for repeated themes, stale project materials, and notes worth turning into stronger synthesis.

Do not require the user to clear Inbox to zero.

### Review 方法

Inspect `00 Inbox` first. Sample if the folder is large; combine `rg --files`, file names, modification dates, and quick reads. Do not process every note equally; identify leverage.

For each review, output:

1. Inbox 当前状态: 判断它更像资料堆、灵感池、待办池、项目临时区，还是混合状态。
2. 最值得处理的 3-5 条内容: 给出原因。
3. 每条内容的下一步动作: choose one primary action.
4. 可建立的链接: 建议链接到哪些 MOC 或主题笔记。
5. 下一步 30 分钟计划: only the smallest useful batch.

### 下一步动作词表

Use these actions consistently:

- `保留原样`: 有价值但暂时不需要整理。
- `补充理解`: 原始材料够好，但缺少用户自己的判断。
- `链接到索引`: 已经可复用，应该进入 MOC。
- `拆成原子笔记`: 有一个可复用观点，且未来可能复用至少 3 次。
- `作为项目素材`: 直接连接到 PRD、方案、用户研究、商业分析、设计输出或复盘。
- `输出沉淀`: 已经接近文章、方案、报告或决策材料。
- `归档候选`: 低价值或过时，但仍不删除；仅标记。
- `暂时不管`: 价值不确定，保留在 Inbox。

Only edit after stating the exact target files.

## 工作流 2: MOC / 主题索引

Treat MOC as navigation, not as a folder replacement. A MOC answers: "If I want to think about this theme, where should I start, what are the core questions, and which notes are reusable?"

### MOC 原则

- Organize by links, not by moving files.
- Group by thinking paths, not storage locations.
- Link to original notes, atomic notes, projects, outputs, and reviews together.
- Use short section descriptions when useful.
- Keep each MOC focused on one theme or workstream.
- Prefer updating existing indexes in `00 总索引` or relevant topic index folders.

### 推荐 MOC 分组结构

Use this as a default, adjusting to the topic:

```markdown
# 主题名 MOC

## 核心问题

## 关键观点

## 方法模型

## 原子笔记

## 案例 / 项目

## 读书与资料

## 输出沉淀

## 待处理
```

For product/business/design topics, these sections often work better:

```markdown
## 场景与用户
## 需求与痛点
## 产品判断
## 独立站 / 转化 / 增长
## 竞品与商业分析
## PRD / 方案 / 输出
## 复盘与下一步
```

For personal growth or sports topics, use:

```markdown
## 当前目标
## 关键原则
## 训练 / 行动记录
## 复盘洞察
## 可复用方法
## 下阶段实验
```

### 更新 MOC 的步骤

1. Inspect the existing MOC/index and candidate notes.
2. Reuse existing headings if they are clear.
3. Add links under the smallest useful set of sections.
4. Add one-sentence context after links only when the title is not self-explanatory.
5. Add `待处理` for promising raw notes instead of pretending they are fully digested.

Do not create too many new MOCs. If a new MOC is needed, explain why it is a stable theme rather than a temporary project.

## 工作流 3: 原子笔记

Only split notes when there is reusable understanding, not mere excerpting.

An atomic note should:

1. Express one core claim.
2. Use the claim as the title.
3. Include the user's own understanding.
4. Include use cases.
5. Include boundary conditions or counterexamples.
6. Link to source notes and related notes.
7. Be likely to be reused at least three times.

### 何时不要拆

Do not create an atomic note when:

- The content is only a quote or pasted reference.
- The idea is too generic to be useful.
- The note is mainly a task list or transient project coordination.
- The claim cannot be stated clearly as a title.
- The source note already works better as a project or reading note.

In these cases, keep the content in the original note and add a short `## 可提炼方向` or `## 下一步` section.

### 原子笔记模板

Use this structure:

```markdown
# 标题就是观点

## 核心观点

## 我的理解

## 适用场景

## 反例 / 边界

## 来源笔记

## 关联笔记

## 可复用输出

## 标签
```

Titles should read like claims, for example:

- `用户研究的价值在于降低错误自信`
- `独立站首页应该先回答购买阻力而不是展示功能`
- `运动复盘要记录触发条件而不只是记录结果`

## 工作流 4: 项目复用与输出沉淀

Knowledge is only truly useful when it can feed real work. When the user asks for a product, PRD, independent site, research, analysis, review, or personal plan, connect the output back to the knowledge base.

### 可复用输出类型

- 产品方案
- PRD
- 独立站设计 / 转化方案
- 用户研究结论
- 商业分析
- 竞品分析
- 设计原则
- 文章大纲
- 个人成长计划
- 运动复盘 / 训练调整
- 阶段性复盘

### 输出沉淀规则

For every created or updated output note:

1. Link back to source notes under `## 来源笔记`.
2. Link to 1-3 relevant MOCs under `## 关联索引`.
3. Add `## 可复用观点` if the output contains ideas that should later become atomic notes.
4. Add `## 下一步` only when there is a concrete follow-up.
5. Update the relevant MOC's `输出沉淀` or project section when the user asked to edit files.

Do not make every conversation into an archived note. Save outputs when they have future reuse value.

## 工作流 5: 查询、Lint 与健康检查

When the user asks a question about the vault, search existing notes and answer from the vault first. Use model knowledge only as supplemental context and label it as such.

For a health check, inspect and report:

- Important notes with no MOC links.
- MOCs that do not link to recent valuable notes.
- Duplicate or overlapping MOCs.
- Broken wikilinks if easy to detect.
- Notes with rich ideas but no `我的理解`, `可复用观点`, or project connection.
- Outputs that do not backlink to sources or MOCs.

Auto-fix only small, obvious link/index issues after announcing target files. Report ambiguous issues instead of guessing.

## Properties 策略

Add minimal properties only when they help review or reuse. Avoid turning note-taking into metadata maintenance.

Recommended fields:

```yaml
---
type: inbox | moc | atomic | reading | project | output | review | reference
status: raw | reviewed | linked | atomic | output-ready | archived-candidate
topics:
  - topic
created:
reviewed:
source:
---
```

Do not force all existing notes to use properties. Add them only to touched notes, new notes, or templates the user asks to update.

## 笔记判断问题

For each note, decide:

- Is it raw material or digested knowledge?
- Is it mostly excerpting, or does it include the user's understanding?
- What is the most reusable claim, if any?
- Can it migrate into product planning, PRD, independent site design, user research, component systems, product judgment, business analysis, personal growth, or sports review?
- Is it suitable for an atomic note?
- Which theme index should link to it?
- Is there a project or output where it can be reused?
- What should remain untouched because it is raw context?

## 编辑策略

Prefer small batches:

1. Add or improve one index.
2. Add properties to a few touched notes only if useful.
3. Add wikilinks.
4. Extract 1-3 atomic notes.
5. Update MOC links.
6. Create or update one output note.
7. Consider moving files only when the user explicitly asks.

When editing, preserve original text. Add sections such as:

- `## 我的理解`
- `## 可复用观点`
- `## 来源笔记`
- `## 关联索引`
- `## 关联笔记`
- `## 下一步`
- `## 可输出方向`

## 搜索与链接习惯

- Use fast search tools such as `rg` / `rg --files` when available.
- Prefer linking to existing note titles exactly.
- Use `[[笔记名]]` for normal links.
- Use `[[路径/笔记名]]` only when title ambiguity requires it.
- Do not create broken links intentionally unless using them as explicit `待创建` placeholders.
- When creating a note, choose a title that will make a wikilink readable in future output.
- When a note title is ambiguous, inspect nearby files before linking.

## 质量标准

A good result should make the vault easier to revisit next week. It should not require a large one-time migration.

The best default outcome is a small number of high-quality links, one clearer MOC, and a few reusable ideas becoming easier to find.

A strong output should show a visible path:

`原始笔记 / Inbox` -> `MOC / 主题索引` -> `原子观点` -> `项目或输出` -> `回链到来源`
