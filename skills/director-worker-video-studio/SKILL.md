---
name: director-worker-video-studio
description: Produce motion graphics, edited videos, or explainer videos by having one lead agent act as director, plan the piece, and write briefs for worker agents (or sub-agents) that build individual shots or parts, then assemble and check the result. Use when the user gives a short instruction and wants a finished video, or when an expert's spoken explanation should become a clear explainer video.
---

# Director–Worker Video Studio

One lead agent takes the director role: it decides the concept, splits the work, writes instructions for worker agents, and reviews the assembled result. Worker agents build shots, graphics, or audio parts. The same structure works for explainer videos, where the director first organizes expert content into a clear story.

## When to use

- A short, open instruction such as "make a motion graphics / video editing sample".
- Longer pieces where several shots can be built in parallel.
- Turning a recorded explanation, lecture, or consultation into an explainer video.

## Core workflow

1. **Director plans:** concept, length, shot list, style, and audio.
2. **For expert content:** restructure it into a clear sequence (the source case used 根拠→診断→処方→期待する効果, i.e. evidence → diagnosis → prescription → expected effect) and write the script.
3. **Director writes briefs** for each worker agent, one shot or part per brief.
4. **Workers build** their parts, drawing frames from code where required (the source fireworks frames were drawn from a 5-line description with no input images).
5. **Assemble** visuals, voice, and music.
6. **Check against the source material** for accuracy; fix misleading wording.
7. **Deliver** and list what was checked.

## Key prompt / instruction (source, Japanese)

```text
モーショングラフィック、動画編集のサンプルを作って
```

("Make a motion graphics / video editing sample.")

## Execution rules

- The director reviews every worker output before assembly.
- For educational or medical content, check the script against the source and label it as not expert-reviewed when applicable.

## Quality checklist

- [ ] The plan and shot list exist before production.
- [ ] Each worker brief is self-contained.
- [ ] Shots are consistent in style.
- [ ] Audio matches the visuals.
- [ ] Content matches the source material.

## Source Case & Showcase

**Primary source:** [@ai_ai_ailover on X](https://x.com/ai_ai_ailover/status/2135259308480684253) (X Article: [link](https://x.com/i/article/2135247957993590784)). Posted 2026-12-22 14:21 (Asia/Shanghai). At collection time: 14 likes, 25 bookmarks, 10,599 views.

- **What was made:** the author sent Claude Code one instruction, 「モーショングラフィック、動画編集のサンプルを作って」. Opus 5.6 acted as director, called 2 worker Opus 5.6 agents, and wrote their instructions itself. The opening fireworks frames used no input images, only 5 lines of description; the night sky, sparks, and the inside of the firework shells were all drawn by code. The article publishes the director's instructions.

**Related source:** [@jrpj2010 on X](https://x.com/jrpj2010/status/2135254998217044433). A doctor's explanation of about 5 minutes became a 5:39 4K explainer video about 2 hours later. The agent organized the explanation into evidence → diagnosis → prescription → expected effect, wrote the script, added voice and music, and checked against the original record, finding and fixing a phrase that could mislead about medication duration. C++ computed fluid flow and bacterial growth, and WebGL drew 20,320 frames. Opus 5.6 directed overall and Sonnet 5.6 handled parts. The author notes it is a learning illustration based on a consultation and was not reviewed by medical experts. Site: [vibemaker.jp](http://vibemaker.jp).

```mermaid
flowchart TD
  U[Short instruction or expert record] --> D[Director agent: plan + shot list]
  D --> W1[Worker agent: shots / graphics]
  D --> W2[Worker agent: audio / other parts]
  W1 --> A[Assemble]
  W2 --> A
  A --> C[Director checks against plan and source]
  C --> F[Final video]
```

No preview image was collected for these posts; see the original posts.
