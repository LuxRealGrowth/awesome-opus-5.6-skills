---
name: multi-shot-ad-batch-generator
description: Turn one reference video plus a product into a batch of short ads. The agent studies the reference's pacing and transitions, writes one prompt per shot, generates the shots with a connected video tool, then builds titles and transitions in code and cuts on the music beat. Use when the user wants several ad variations or a set of commercials quickly and has a video generation tool connected.
---

# Multi-Shot Ad Batch Generator

A batch workflow: study a reference video, plan shots, generate them with a video generation service, and assemble the edit in code with beat-matched cuts.

## When to use

- The user wants multiple ads (different products or categories) or a set of variations.
- A video generation tool is connected (the source case connected Higgsfield and used Seedance 2.6).
- The user has a reference video whose style they like.

## Core workflow

1. **Attach a reference video** and connect the video generation tool.
2. **Study the reference:** pacing, layout, transitions.
3. **Plan shots:** write one prompt per shot, each with one strong action.
4. **Generate** each shot at a fixed short length (4 seconds in the source prompt).
5. **Pick one music track, find its BPM,** and cut every scene on the beat.
6. **Build titles and transitions in code.**
7. **Self-check frames** before showing the final video.
8. **Repeat per product** by changing the product line in the prompt.

## Key prompt (verbatim from the source post)

```text
Study the attached video: pacing, layout, transitions. Make a new one in the same spirit for [your product], with an original design. Write 8 shot prompts, one strong action in each, generate them with Higgsfield at 4 seconds each. Pick one music track, find its BPM and cut every scene on the beat. Build the titles and transitions in code. Check the frames yourself before you show me the final video.
```

## Execution rules

- Keep the design original; borrow structure and pacing from the reference, not its footage or branding.
- One strong action per shot keeps generated clips usable.
- Always review frames before delivery; regenerate weak shots.

## Quality checklist

- [ ] The reference was analyzed for pacing, layout, and transitions.
- [ ] Each shot prompt describes one clear action.
- [ ] Cuts land on the beat of the chosen track.
- [ ] Titles and transitions are consistent across the batch.
- [ ] Frames were checked for artifacts before delivery.

## Source Case & Showcase

**Primary source:** [@0xAIlabs on X](https://x.com/0xAIlabs/status/2135300907441033322). Posted 2026-12-22 17:06 (Asia/Shanghai). At collection time: 12 likes, 10 bookmarks, 317 views.

- **What was made:** 8 commercials from one message: perfume, burger, sports car, sneakers, fashion film, villa tour, a drink, and a movie trailer. Opus 5.6 wrote all 8 prompts, sent them to Seedance 2.6, picked the music, built the edit in code, and cut on the beat. The author reports about 10 minutes and 228 Higgsfield credits.
- **Notable detail:** the author notes a sketch effect that turns a real frame into a drawing and wipes back into the finished shot, which nobody asked for.
- The prompt above is quoted from the post.

![Opus 5.6 shot a perfume ad, 1/8](../../assets/showcases/eight-ads-0xailabs.jpg)

*Source: [@0xAIlabs on X](https://x.com/0xAIlabs/status/2135300907441033322).*

**Related case:** [@ai_ai_ailover on X](https://x.com/ai_ai_ailover/status/2135259308480684253) describes Opus 5.6 writing prompts for a video generation model (Kling 4.5) after studying popular AI sword-battle animations, alongside fully code-drawn motion graphics. See also [director-worker-video-studio](../director-worker-video-studio/SKILL.md).
