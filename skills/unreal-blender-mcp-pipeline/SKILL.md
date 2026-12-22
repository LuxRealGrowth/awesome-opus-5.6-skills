---
name: unreal-blender-mcp-pipeline
description: Build physics-heavy games or open-world scenes in Unreal Engine by letting the agent drive Blender for modeling and fetch assets through an MCP connection, then write custom physics or world logic. Use when the user wants an engine-based 3D game or cinematic scene and has Unreal, Blender, and optionally an asset or GPU MCP available.
---

# Unreal + Blender + MCP Pipeline

For engine-grade results, the agent orchestrates tools: an MCP server for assets, Blender for modeling, and Unreal Engine for the world, physics, and rendering. The agent can also write its own physics code when built-in systems are not enough.

## When to use

- The user wants a game or scene in Unreal Engine (destruction, open-world racing, cinematic levels).
- Blender is available for modeling, and an MCP connection can supply assets or GPU rendering.
- The scene needs custom physics (many breakable pieces) or large world transitions.

## Core workflow

1. **Define the experience:** genre, world, and the signature moment (a collapse, a world changing between laps).
2. **Connect tools:** asset MCP (the source cases used Higgsfield MCP), Blender, Unreal Engine.
3. **Model in Blender** and import into Unreal.
4. **Write gameplay and physics.** Where needed, write a custom physics solver (the demolition case simulated 36,623 fragments joined by 128,102 breakable joints).
5. **Render** on available GPU hardware.
6. **Play or watch the result, fix issues,** and iterate.
7. **Report cost and time** (tokens, hours) if tracked.

## Key prompt template

```text
Build a [game / scene] in Unreal Engine.
Use Blender for modeling and the connected asset MCP for assets.
[Signature requirement, e.g. realistic destruction of the whole structure / the world changes between laps.]
If the built-in physics is not enough, write your own solver.
Play/watch the result, fix what looks or feels wrong, and report time and resources used.
```

This template is written for this skill; it is not quoted from a source post.

## Execution rules

- Confirm the tools are actually connected before starting; if one is missing, tell the user and propose a fallback.
- Keep licenses of fetched assets in mind and list them.

## Quality checklist

- [ ] Assets import cleanly into Unreal with correct scale and materials.
- [ ] Physics behaves plausibly (fragments, collisions, joints).
- [ ] The signature moment works as described.
- [ ] Frame rate is acceptable on the target hardware.

## Source Case & Showcase

**Primary sources:**

- [@adilinthewild on X](https://x.com/adilinthewild/status/2135131690951712842). Posted 2026-12-22 05:53 (Asia/Shanghai). At collection time: 585 likes, 176 bookmarks, 33,066 views. A demolition game made with Opus 5.6 + Higgsfield MCP + Blender + Unreal Engine, using 151 million tokens over 6 hours. Opus wrote its own custom physics solver simulating 36,623 individual fragments connected by 128,102 breakable joints, rendered on Higgsfield GPUs.
- [@higgsfield_ai on X](https://x.com/higgsfield_ai/status/2135155048070230497). Posted 2026-12-22 07:26 (Asia/Shanghai). At collection time: 1,632 likes, 860 bookmarks, 174,634 views. An open-world racing game in Unreal Engine from a single prompt, where the world shifts between laps: from a dusk coastal road through a tunnel into a futuristic city at night. It used Higgsfield MCP for assets, Blender for modeling, and the Higgsfield GPU Harness on an RTX PRO 6000, taking 7 hours.

![Demolition game frame](../../assets/showcases/demolition-game-adilinthewild.jpg)

*Source: [@adilinthewild on X](https://x.com/adilinthewild/status/2135131690951712842).*

![Open-world racing frame](../../assets/showcases/open-world-racing-higgsfield.jpg)

*Source: [@higgsfield_ai on X](https://x.com/higgsfield_ai/status/2135155048070230497).*

**Related case:** [@theo on X](https://x.com/theo/status/2135100311656366451) made Slopwater with both a browser version and an Unreal Engine 5.9 build.
