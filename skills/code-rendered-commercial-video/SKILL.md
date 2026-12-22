---
name: code-rendered-commercial-video
description: Produce ads, product promos, launch films, and motion-graphics videos by writing code that renders every frame (and often the music), instead of using a video generation model. Use when the user asks for a commercial, promo, product animation, launch video, or motion design piece and wants output that can be edited and re-rendered by changing code.
---

# Code-Rendered Commercial & Motion Video

Opus 5.6 is not a video model: it writes programs that draw moving pictures. This skill turns a product, brand, or app into a short commercial or motion piece rendered from code, with titles, transitions, and soundtrack produced in the same pipeline.

## When to use

- Product ads, app promos, launch films, brand stingers, UI animations (for example wallet or card animations).
- The user wants to tweak text, colors, or timing later without regenerating footage.
- The user provides screenshots, an app demo, or a short brief rather than footage.

## Core workflow

1. **Clarify the brief in one line.** Product, audience, mood, length, aspect ratio. If the user gives almost no direction, propose a concept before rendering.
2. **Pick the rendering stack.** Common choices seen in the source cases: HTML/CSS/JS or canvas animation rendered frame by frame, Three.js for 3D product shots, Blender driven by Python scripts, Remotion, or tools such as HyperFrames. Finish with FFmpeg.
3. **Storyboard as shots.** Write a shot list: opening hook, product reveal, 2–4 feature beats, closing brand frame.
4. **Build every shot in code.** Model products procedurally or from provided screenshots; animate camera, lighting, and typography.
5. **Make or source the music in code or from the user's track.** Several source cases generated music procedurally.
6. **Render a low-resolution preview, review frames, then render the final.** Combine with the [reference-render-critique-loop](../reference-render-critique-loop/SKILL.md) for quality.
7. **Deliver** the MP4 plus the source code so the user can change copy and re-render.

## Key prompt template

```text
Make a [length]-second [aspect ratio] commercial for [product].
Audience: [who]. Mood: [e.g. clean, premium, playful].
Render every frame from code (no video generation model). Include an opening hook,
a product reveal, [N] feature beats and a closing brand frame.
Create the soundtrack in code unless I provide a track.
Render a quick preview first, look at the frames, fix what looks off, then render the final MP4.
Give me the source so I can change text and colors and re-render.
```

This template is written for this skill; it is not quoted from a source post.

## Execution rules

- Do not claim footage is "filmed" or "AI video generated" when it is code-rendered.
- Keep text legible at the target resolution; check it on preview frames.
- Keep all brand assets supplied by the user; do not invent logos.

## Quality checklist

- [ ] Every shot in the shot list exists in the final video.
- [ ] Text is readable and correctly spelled.
- [ ] Cuts and motion are smooth; no flicker between frames.
- [ ] Audio is present, in sync, and not clipping.
- [ ] Source code is delivered and re-renders successfully.

## Source Case & Showcase

**Primary source:** [@whothefukboris on X](https://x.com/whothefukboris/status/2135271918433362227). Posted 2026-12-22 15:11 (Asia/Shanghai). At collection time: 265 likes, 287 bookmarks, 23,111 views.

- **What it shows:** "OPUS 5.6 JUST ONE-SHOTTED THIS SPOTIFY AD IN 7 MINUTES". The author shares a free skill at [whothefukboris.com/pressplay](https://whothefukboris.com/pressplay).

![Spotify-style ad frame](../../assets/showcases/spotify-ad-whothefukboris.jpg)

*Source: [@whothefukboris on X](https://x.com/whothefukboris/status/2135271918433362227).*

**Related cases from the 84-case index:**

| Case | Author | Post | What was made |
|---|---|---|---|
| Motion design one-shot + free skill | @0xZiggy_eth | [link](https://x.com/0xZiggy_eth/status/2135254986518925398) | Motion design one-shotted in minutes; free skill at [atlasscales.app](https://atlasscales.app) |
| Energy drink ad with one skill file | @zeshflow | [link](https://x.com/zeshflow/status/2135305036788076778) | 20 s ad; Claude built every shot in Blender and rendered locally; skill at [zeshflow.com/adsskill](https://zeshflow.com/adsskill) |
| Apple Wallet animation | @kyroframes | [link](https://x.com/kyroframes/status/2135300128684810298) | Wallet animation in under 20 minutes, Claude Code only |
| Trading bot promo edit | @SolTraderLS | [link](https://x.com/SolTraderLS/status/2135293713563693311) | One prompt + 2 screenshots → full 3D, 1,728 frames, 60 FPS, with music |
| App demo → animated ad | @elvijserglis | [link](https://x.com/elvijserglis/status/2135302625381728328) | 15-word prompt turned an app demo into an animated ad |
| Launch film, all Three.js | @primalrobin | [link](https://x.com/primalrobin/status/2135306225420235112) | Launch film for a product that doesn't exist; every frame Three.js code |
| Motion studio stack | @LoopOpss_ | [link](https://x.com/LoopOpss_/status/2135285316613202243) | Lists 12 free repos (HyperFrames, Remotion, GSAP, Three.js, Blender MCP, FFmpeg, Tone.js, etc.) |
