---
name: zero-engine-browser-game
description: Build a playable browser game without a game engine, using plain JavaScript or TypeScript, Three.js or WebGL, custom shaders, and math-based physics, with all models generated in code. Use when the user wants a small game, boss fight, exploration game, or racing sim that runs in the browser from a single prompt or short session.
---

# Zero-Engine Browser Game

Build complete, playable games that run in the browser with no Unity or Unreal. Rendering, physics, models, and effects are written in code.

## When to use

- The user wants a browser game: surfing, boss fights, underwater exploration, racing.
- The user wants no engine dependency and a build that is easy to share as a URL.
- A one-shot or short-session build is the goal.

## Core workflow

1. **Define the core loop:** what the player does every few seconds, the goal, and the fail state.
2. **Choose the stack:** plain JavaScript with custom WebGL2 shaders, or Three.js with custom shaders (both seen in the source cases).
3. **Generate assets in code:** models, terrain, water, characters, particles.
4. **Implement physics with math:** waves, buoyancy, collisions, vehicle handling.
5. **Add controls, camera, HUD, and audio.**
6. **Playtest in the browser** like a player would; fix what feels worst first.
7. **Polish visuals** with the [reference-render-critique-loop](../reference-render-critique-loop/SKILL.md).
8. **Deliver** the source and, if possible, a hosted playable link.

## Key prompt template

```text
Make a playable [genre] game that runs entirely in the browser.
Do not use a game engine. Use code and math only; generate all 3D models in code.
Core loop: [what the player does]. Goal: [win condition].
Include controls, camera, and sound.
Play it yourself in the browser, fix what feels worst, then polish the visuals.
```

This template is written for this skill; it is not quoted from a source post.

## Execution rules

- Keep the game playable from the first working version; polish after the loop works.
- Do not add external model downloads unless the user allows them.

## Quality checklist

- [ ] The game loads and is playable in a standard browser.
- [ ] Controls respond and the camera does not clip through geometry.
- [ ] The core loop has a clear goal and feedback.
- [ ] Frame rate stays smooth on typical hardware.
- [ ] The author played it and fixed the worst issues.

## Source Case & Showcase

**Primary source:** [@Leo_Elory on X](https://x.com/Leo_Elory/status/2135137966590984366). Posted 2026-12-22 06:18 (Asia/Shanghai). At collection time: 11,794 likes, 4,075 bookmarks, 1,383,181 views.

- **What was made:** a big-wave surfing game made in 1 hour. No game engine, only code and math, running entirely in the browser. Reposts (for example @Jakeronthia_) describe plain JavaScript, custom WebGL2 shaders, and real-time water physics.

![Surfing game frame](../../assets/showcases/surfing-game-leo-elory.jpg)

*Source: [@Leo_Elory on X](https://x.com/Leo_Elory/status/2135137966590984366).*

**Related cases:**

| Case | Author | Post | What was made |
|---|---|---|---|
| Dark fantasy boss fight | @Leo_Elory | [link](https://x.com/Leo_Elory/status/2135219553596743873) | 3 hours; Three.js and custom shaders; all 3D models generated in code; runs in the browser |
| Slopwater underwater exploration | @theo | [link](https://x.com/theo/status/2135100311656366451) | Browser version at [games.tslop.org/slopwater-opus](https://games.tslop.org/slopwater-opus/); also an Unreal Engine 5.9 build; about 4 days of iteration ([thread](https://x.com/theo/status/2135104473207120158)) |
| One-shot racing sim | @alexalbert__ | [link](https://x.com/alexalbert__/status/2135115179168072052) | A racing simulation made entirely in code in one shot |

![Dark fantasy boss fight](../../assets/showcases/dark-fantasy-boss-leo-elory.jpg)

*Source: [@Leo_Elory on X](https://x.com/Leo_Elory/status/2135219553596743873).*

![Slopwater frame](../../assets/showcases/slopwater-theo.jpg)

*Source: [@theo on X](https://x.com/theo/status/2135100311656366451).*
