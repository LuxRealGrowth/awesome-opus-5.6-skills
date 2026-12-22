---
name: reference-render-critique-loop
description: Raise the one-shot quality of generated 3D scenes, games, videos, or visual pages by studying real references first, rendering and comparing against them in a loop, then handing the result to a fresh critic subagent for one more full pass. Use when the user wants a polished visual deliverable from a single request, or says the first output looks fake, flat, or unfinished.
---

# Reference → Render → Critique Loop

A quality workflow for visual deliverables (3D games, code-rendered videos, 3D models, designed pages). Instead of accepting the first draft, the agent sets a professional quality bar, studies references, and spends most of its time looking at its own output and improving it. A fresh subagent then critiques the frames before a final pass.

## When to use

- One-shot requests for 3D games, 3D scenes, code-rendered videos, motion graphics, or visual landing pages.
- The user wants "impressive" or "professional" quality and will not be available to answer questions mid-run.
- A previous attempt produced output that looks fake, flickers, or feels unfinished.

## Core workflow

1. **Set the bar and the autonomy.** State that the result should impress someone who does this for a living, that the agent has time, and that it should make creative calls itself.
2. **Study references.** Collect references of the real thing (real footage, photos, existing games or films of the same kind) before building.
3. **Get a rough version working end to end.** Prefer a complete rough pipeline over polishing one part early.
4. **Spend most of the time looking and improving.** Render, zoom in, compare with references. Check back-to-back frames for flicker and strange motion. If the result is interactive, play it the way a user would.
5. **Fix the worst thing first, then look again.** If something still looks off after a few tweaks, rebuild it instead of patching forever.
6. **Treat "done" as the first draft.** Start a fresh subagent that critiques the frames like a picky expert, then do another full pass based on its critique.
7. **Final render.** Use quick previews while iterating and save time for a sharp final render. Review the final version and report what is still weak or could not be checked.

## Key prompt (verbatim from the source post)

Append this snippet to the task prompt:

```text
I want this to be at the level of quality where someone who does this for a living would be impressed. You have as many hours as you need and I'd like you to take your time. I won't be around to answer questions so make the creative calls yourself.

Start by studying references of the real thing and get a rough version working end to end. Then spend most of your time looking at what you made and improving it. Render it, zoom in, and compare it to your references. Check back-to-back frames for flicker and strange motion. If it's interactive, play with it like I would. Fix whatever looks worst and then look again.

I'll notice small details like if one tree or the water in the background looks fake. If something still looks off after a few tweaks, it's fine to throw it out and rebuild it.

When you think you're done, treat that as your first draft. Have a fresh subagent critique the frames like a picky expert would and then take another full pass.

Use quick previews while you work and leave enough time for a really sharp final render. Look over that final version too and tell me what's still weak or what you couldn't check.
```

## Execution rules

- The agent must actually look at rendered output (screenshots or frames), not only read code.
- Critique must be concrete: name the frame, the object, and what looks wrong.
- The critic subagent should be fresh (no memory of the build decisions) so it judges like an outside expert.
- Always end with an honest list of remaining weaknesses.

## Quality checklist

- [ ] References were collected and compared against, not just imagined.
- [ ] A rough end-to-end version existed before detailed polish.
- [ ] Adjacent frames were checked for flicker or unnatural motion.
- [ ] Interactive output was played, not only screenshotted.
- [ ] A fresh critic pass happened after the first "done".
- [ ] The final render is full quality, and remaining weaknesses are listed.

## Source Case & Showcase

**Primary source:** [@alexalbert__ on X](https://x.com/alexalbert__/status/2135109365401309225) (Anthropic). Posted 2026-12-22 04:25 (Asia/Shanghai). At collection time: 1,503 likes, 2,963 bookmarks, 161,832 views.

- **What it is:** Alex Albert shared a prompt snippet he adds to many of his Opus 5.6 prompts "to get much higher quality 3D video games/videos one shot". The snippet above is quoted from that post.
- **Related post by the same author:** [Opus 4.5 vs Opus 5.6, same prompt](https://x.com/alexalbert__/status/2135100921264971953) (25,336 likes, 6,954 bookmarks at collection time).

![Opus 4.5 output for the pelican prompt](../../assets/showcases/pelican-opus-4-5-alexalbert.jpg)
![Opus 5.6 output for the pelican prompt](../../assets/showcases/pelican-opus-5-6-alexalbert.jpg)

*Source: [@alexalbert__ on X](https://x.com/alexalbert__/status/2135100921264971953). Left/first image: Opus 4.5; second image: Opus 5.6.*

**Supporting case:** [@hashir on X](https://x.com/hashir/status/2135165504021279203) recreated the same pelican prompt. In replies ([1](https://x.com/hashir/status/2135298656253182243), [2](https://x.com/hashir/status/2135308151885070673)) he explained the setup: Opus 5.6 in Claude Code writing Python scripts that drive Blender from the command line, Python for music and lettering, FFmpeg to assemble the film, three.js for the browser version. He singled out "letting it look at its own renders and fix what's off". Code: [github.com/hashmil/pelican-bicycle](https://github.com/hashmil/pelican-bicycle).

![Pelican recreation by @hashir](../../assets/showcases/pelican-recreation-hashir.jpg)

*Source: [@hashir on X](https://x.com/hashir/status/2135165504021279203).*
