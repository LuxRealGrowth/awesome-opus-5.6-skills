---
name: multi-agent-3d-world-builder
description: Build a large interactive 3D world (a city, an open map, a sandbox) by splitting the work across many small agents, each with a tiny job, plus agents that build their own testers and a small team dedicated to one goal such as performance. Use when the user wants a large explorable 3D or browser world that is too big for one agent pass.
---

# Multi-Agent 3D World Builder

A swarm pattern for large interactive worlds. Instead of one agent building everything, many agents take tiny, well-defined jobs; some agents build automated testers; a dedicated small team owns a single non-functional goal such as speed.

## When to use

- The user wants a large 3D world, city, or map explorable in the browser.
- One agent run would be too slow or would leave many unfinished details.
- Parallel subagents are available in the coding environment.

## Core workflow

1. **Define the world and the interaction** (for example, ride a bike through a city in the browser).
2. **Break the world into tiny jobs.** One agent owns one kind of object or one checklist (the source: one agent did only the trees; another tested all 670 bike docks).
3. **Assign integration** to a coordinating agent that merges outputs and keeps a consistent style and scale.
4. **Ask agents to build their own testers.** In the source, a robot cyclist rode around looking for places to get stuck, and other agents fixed what it found.
5. **Put a small team on one mission,** such as performance (the source: a couple of agents got only the prompt "make it faster").
6. **Measure before and after** for the mission metric (load time, frame rate).
7. **Ship a public demo link** and write down what each agent group owned.

## Key prompts / lessons (quoted from the source thread)

> 1. tiny jobs work best. one agent did only the trees. another tested all 670 bike docks
>
> 2. ask them to build their own tester: a robot cyclist that rode around looking for places to get stuck (which the other agents quickly fixed!)
>
> 3. put a small team on one mission: a couple agents got only the prompt "make it faster", and the wait before you ride went from 48 seconds to under 20

## Execution rules

- Each subagent gets a single, checkable job and a clear interface to the shared world.
- Testers must run the world as a user would, not just read code.
- Record metrics before and after optimization.

## Quality checklist

- [ ] Every part of the world has an owning agent or checklist.
- [ ] An automated tester traversed the world and its findings were fixed.
- [ ] The mission metric improved and is reported with before/after numbers.
- [ ] The world runs in the target browser at an acceptable frame rate.

## Source Case & Showcase

**Primary source:** [@anmoltukrel on X](https://x.com/anmoltukrel/status/2135147978532737435). Posted 2026-12-22 06:58 (Asia/Shanghai). At collection time: 11,507 likes, 9,417 bookmarks, 1,117,074 views.

- **What was made:** 100+ Opus 5.6 agents recreated Manhattan in code as a web experience where you can ride a bike around it.
- **Demo:** [bikearoundnyc.com](https://bikearoundnyc.com) (backup: [bikenyc.netlify.app](https://bikenyc.netlify.app)).
- **Method thread:** [lessons 1–3](https://x.com/anmoltukrel/status/2135147981095506203).

![Manhattan rebuilt by 100+ agents](../../assets/showcases/manhattan-100-agents-anmoltukrel.jpg)

*Source: [@anmoltukrel on X](https://x.com/anmoltukrel/status/2135147978532737435).*
