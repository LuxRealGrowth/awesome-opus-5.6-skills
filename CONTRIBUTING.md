# Contributing

Thanks for helping grow this collection. Two kinds of contributions are welcome: **new skills** distilled from real Opus 5.6 cases, and **new cases** for the case index.

[中文说明见文末](#中文说明)

## Rules

1. **Real sources only.** Every case needs a link to the original X post (or the original author's page) and the author's handle. Do not invent links, numbers, prompts, or results.
2. **Credit the original author.** If you found a case through a repost or an aggregator, link the original and say where you found it.
3. **Label second-hand details.** If a detail or repository link comes from a repost and you did not check it, write "community-reported" or "from a repost".
4. **No fabricated images.** Showcase images must come from the original post's public media. If there is none, use a showcase card (links, input summary, output, Mermaid flow).
5. **Quote prompts verbatim** when you copy them, and mark your own templates as written for the skill.
6. Keep skills in English; Chinese descriptions in the case files are fine.

## Add a new skill

Create `skills/<skill-slug>/SKILL.md` with this template:

```markdown
---
name: skill-slug
description: What the skill does and when an agent should use it.
---

# Skill Title

## When to use

## Core workflow

1. ...

## Key prompt / execution rules

## Quality checklist

- [ ] ...

## Source Case & Showcase

**Primary source:** [@handle on X](https://x.com/handle/status/...)
- What was made and key highlights
- Demo / repo links (label if community-reported)

![caption](<relative path to assets/showcases/your-image.jpg>)

*Source: [@handle on X](https://x.com/handle/status/...)*
```

Then add the skill to the tables in `README.md` and `README_CN.md`.

## Add a new case

Add a row to `cases/all-84-cases.csv` and an entry to `cases/all-84-cases.md`, then add it to the index tables in both READMEs. Use this format:

```text
Category: Games & Interactive 3D Worlds | 3D Modeling, Blender, CAD & Spatial Design | Code-Rendered Video, Motion & Ads | Coding, Web Apps & Tools | Agents, Skills, Workflows, Slides & Design
Title:
Author: @handle
Post URL: https://x.com/<handle>/status/<id>
Posted at (Asia/Shanghai):
Likes / Reposts / Bookmarks / Replies / Views (at collection time):
What was made and how:
Attached links (demo, repo, prompt):
Skill direction:
Notes (e.g. details from a repost):
```

## Before opening a PR

- Check that every relative link resolves.
- Check that every `SKILL.md` starts with YAML frontmatter containing `name` and `description`.
- Check that every source link opens the post you describe.

## 中文说明

欢迎两类贡献：从真实 Opus 5.6 案例提炼的**新 Skill**，以及案例索引里的**新案例**。

1. 只接受真实出处：每条案例都要有原作者的 X 原帖链接和 @handle，不编造链接、数字、Prompt 或结果。
2. 通过转述或聚合帖找到的案例，要链接到原作者，并说明从哪里找到。
3. 细节或仓库链接来自转述、且未核对的，标注「来自转述」或「社区转述」。
4. 不伪造图片：示意图片必须来自原帖公开媒体；没有就用案例示意卡（链接、输入摘要、产出、Mermaid 流程）。
5. 引用 Prompt 要原文照录；自己写的模板要注明是为本 Skill 编写。
6. 新 Skill 请按上面的模板创建，并同步更新 `README.md` 和 `README_CN.md` 的表格。
