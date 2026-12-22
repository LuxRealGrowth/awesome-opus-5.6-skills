---
name: procedural-cinematic-renderer
description: Create realistic or stylized short films whose every frame is computed by code (for example a C++ renderer written from scratch), including lighting, physics, cloth and hair simulation, camera effects, and procedurally synthesized sound. Use when the user asks for a cinematic shot or short film "made with code", without game engines or video generation models, and is willing to let the render take hours.
---

# Procedural Cinematic Renderer

A pipeline where the model writes a renderer (commonly C++) that computes a short film frame by frame: geometry, light transport, simulation, camera effects, and sound synthesized from waveforms.

## When to use

- The user wants a cinematic short (a few seconds to ~30 seconds) rendered entirely from code.
- The user explicitly excludes game engines, 3D packages, or video generation models, or wants to prove the result is not AI video.
- Long compute is acceptable (the source case took about 6 hours for 27 seconds).

## Core workflow

1. **Brief:** subject, mood, length limit, target quality reference (e.g. "a level people would assume was made in a top game engine").
2. **Plan the scene as code:** environment, characters or objects, camera path, lighting, and shot timing.
3. **Write the renderer:** per-pixel light transport or ray tracing, materials, shadows, reflections.
4. **Add simulation:** rigged characters, cloth and hair driven by gravity and motion, destruction or particles where needed.
5. **Add camera and film effects:** handheld shake, depth of field, film grain, auto exposure.
6. **Synthesize sound from waveforms:** ambience, sound effects, music, reverb.
7. **Render, denoise, and encode:** render frames, denoise (the source used Intel Open Image Denoise), assemble with FFmpeg.
8. **Review frames** and iterate with the [reference-render-critique-loop](../reference-render-critique-loop/SKILL.md).

## Key prompt (source post, Japanese, verbatim)

```text
c++でリアルなホラー映像を作ってみよう。新しく登場したopus5.6の全ての力を発揮してくれ。全部任せるぞ。UE6でつくったと思われるレベルの品質で30秒以内でいいからさ。
```

English gist: "Let's make a realistic horror video in C++. Use all the power of the newly released Opus 5.6. I'm leaving it all to you. Quality that people would think was made in UE6, up to 30 seconds is fine."

## Execution rules

- List every borrowed asset (materials, base meshes, denoisers, encoders) in the delivery notes, as the source author did.
- Keep the render budget explicit: resolution, frames, and estimated time.
- Do not import finished 3D scenes that would make the result not code-built, unless the user allows it.

## Quality checklist

- [ ] All frames render without missing geometry or crashes.
- [ ] Lighting, shadows, and reflections are consistent across frames.
- [ ] Simulations (cloth, hair, particles) do not jitter.
- [ ] Sound is in sync and free of clipping.
- [ ] Borrowed assets are credited.

## Source Case & Showcase

**Primary source:** [@suh_sunaneko on X](https://x.com/suh_sunaneko/status/2135277774449574394). Posted 2026-12-22 15:34 (Asia/Shanghai). At collection time: 16 likes, 6 bookmarks, 1,303 views.

- **What was made:** a 27-second realistic horror short, 648 frames computed by a C++ program, about 6 hours, with no game engine and no video generation AI.
- **Techniques described in the post:** tracing light reflections per pixel; a rigged ghost with cloth and hair simulated under gravity and motion (about 70,000 hair strands); handheld shake, depth of field, film grain, and auto exposure in the dark; all sound computed from waveforms.
- **Borrowed assets listed by the author:** Poly Haven materials, Blender's official base human model, Intel Open Image Denoise, FFmpeg.

![Frame from the C++ horror short](../../assets/showcases/cpp-horror-short-suh-sunaneko.jpg)

*Source: [@suh_sunaneko on X](https://x.com/suh_sunaneko/status/2135277774449574394).*

**Related cases from the 84-case index:**

| Case | Author | Post | What was made |
|---|---|---|---|
| C++ renderer from scratch | @posi_posi8 | [link](https://x.com/posi_posi8/status/2135301842003427642) | No Blender or Three.js; procedural trees and birds; ceiling collapse and dust; bell reverb and BGM |
| Skiing + surfing in one generation | @JangXiin | [link](https://x.com/JangXiin/status/2135279336718512629) | All frames built from code in one generation |
| Pelican recreation | @hashir | [link](https://x.com/hashir/status/2135165504021279203) | Python driving Blender, music and lettering in Python, FFmpeg assembly; [code](https://github.com/hashmil/pelican-bicycle) |
