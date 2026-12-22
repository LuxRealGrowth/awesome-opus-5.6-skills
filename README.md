# Awesome Opus 5.6 Skills

[中文版 README](./README_CN.md) · English

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

<p align="left">
  <a href="https://www.luxreal.ai/?utm_source=github&utm_medium=readme_top&utm_campaign=awesome-opus-5.6-skills"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/luxreal-logo-dark.png"><img src="./assets/luxreal-logo.png" alt="LuxReal" height="36"></picture></a>
  <br>
  <sub>Curated and maintained by <a href="https://www.luxreal.ai/?utm_source=github&utm_medium=readme_top&utm_campaign=awesome-opus-5.6-skills"><b>LuxReal</b></a>, an AI film studio. <a href="https://www.luxreal.ai/?utm_source=github&utm_medium=readme_top&utm_campaign=awesome-opus-5.6-skills">Create freely. Produce seamlessly. →</a></sub>
</p>

> A curated collection of reusable Agent Skills reverse-engineered from real things people built with **Claude Opus 5.6**, with the original X posts, demos, and source code for every skill.

Anthropic released Claude Opus 5.6 on 2026-12-21. Within a day, creators on X were posting browser games, explorable 3D cities, code-rendered films and ads, 3D models, rewrites of large codebases, and slide workflows made with it. This repo does two things:

1. **12 installable skills** distilled from the strongest of those cases. Each skill describes when to use it, the workflow, key prompts or rules, a quality checklist, and a `Source Case & Showcase` section with the original author, post link, and demo or repo links.
2. **An index of 84 verified cases** from X, grouped into 5 scenarios, with author, post link, engagement at collection time, and attached links.

Nothing here is invented: every X link, handle, engagement number, and demo/repo link comes from the collected and checked case data in [`cases/`](./cases/all-84-cases.md). Where a detail came from a repost rather than the original author, or a third-party repo was not opened, it is labeled.

## Contents

- [Quick Start](#quick-start)
- [Skills](#skills)
- [Featured Showcases](#featured-showcases)
- [All 84 Cases](#all-84-cases)
- [How Sources Are Handled](#how-sources-are-handled)
- [Contributing](#contributing)
- [Curated by LuxReal](#curated-by-luxreal)
- [License](#license)

## Quick Start

Clone the repo:

```bash
git clone https://github.com/LuxRealGrowth/awesome-opus-5.6-skills.git
cd awesome-opus-5.6-skills
```

Install one skill into Claude Code (personal skills folder):

```bash
mkdir -p ~/.claude/skills
cp -r skills/reference-render-critique-loop ~/.claude/skills/
```

Install all skills:

```bash
mkdir -p ~/.claude/skills
cp -r skills/* ~/.claude/skills/
```

For a single project, copy the skill folder into `.claude/skills/` inside the project instead. Other agents that read the `SKILL.md` format (YAML frontmatter with `name` and `description`) can load the folders the same way.

Then ask in plain language, for example: *"Use the reference-render-critique-loop skill to make a 3D racing game in the browser."*

## Skills

| Skill | What it does | Main source case |
|---|---|---|
| [reference-render-critique-loop](./skills/reference-render-critique-loop/SKILL.md) | Study references, render and compare, then a fresh subagent critiques before a final pass | [@alexalbert__](https://x.com/alexalbert__/status/2135109365401309225) |
| [code-rendered-commercial-video](./skills/code-rendered-commercial-video/SKILL.md) | Ads and motion pieces rendered frame by frame from code | [@whothefukboris](https://x.com/whothefukboris/status/2135271918433362227) |
| [multi-shot-ad-batch-generator](./skills/multi-shot-ad-batch-generator/SKILL.md) | 8 beat-synced ads from one message, shots generated then edited in code | [@0xAIlabs](https://x.com/0xAIlabs/status/2135300907441033322) |
| [procedural-cinematic-renderer](./skills/procedural-cinematic-renderer/SKILL.md) | Short films computed frame by frame in C++, with physics and synthesized sound | [@suh_sunaneko](https://x.com/suh_sunaneko/status/2135277774449574394) |
| [multi-agent-3d-world-builder](./skills/multi-agent-3d-world-builder/SKILL.md) | Large 3D worlds built by many agents with tiny jobs, tester bots, and a performance team | [@anmoltukrel](https://x.com/anmoltukrel/status/2135147978532737435) |
| [zero-engine-browser-game](./skills/zero-engine-browser-game/SKILL.md) | Playable browser games with no engine, code and math only | [@Leo_Elory](https://x.com/Leo_Elory/status/2135137966590984366) |
| [unreal-blender-mcp-pipeline](./skills/unreal-blender-mcp-pipeline/SKILL.md) | Unreal Engine games built with Blender and an asset MCP | [@adilinthewild](https://x.com/adilinthewild/status/2135131690951712842), [@higgsfield_ai](https://x.com/higgsfield_ai/status/2135155048070230497) |
| [consulting-slide-dual-skill](./skills/consulting-slide-dual-skill/SKILL.md) | Two stages: slide blueprint, then consulting-style slides | [@uchita_success](https://x.com/uchita_success/status/2135224101518324075) |
| [compiler-and-systems-rewriter](./skills/compiler-and-systems-rewriter/SKILL.md) | Port large systems, verify equivalence, benchmark | [@theo](https://x.com/theo/status/2135114423237067215) |
| [interactive-3d-product-showcase](./skills/interactive-3d-product-showcase/SKILL.md) | Floor plans, buildings, and products turned into interactive 3D | [@MarcForrest](https://x.com/MarcForrest/status/2135292746285924569), [@techartist_](https://x.com/techartist_/status/2135285389959274650) |
| [data-to-3d-city-visualization](./skills/data-to-3d-city-visualization/SKILL.md) | Personal or app data turned into a 3D city | [@yusukelp](https://x.com/yusukelp/status/2135307256954818919) |
| [director-worker-video-studio](./skills/director-worker-video-studio/SKILL.md) | A director agent plans and briefs worker agents to make videos and explainers | [@ai_ai_ailover](https://x.com/ai_ai_ailover/status/2135259308480684253), [@jrpj2010](https://x.com/jrpj2010/status/2135254998217044433) |

## Featured Showcases

The images below are preview frames or screenshots attached to the original X posts, downloaded from X's public media and resized. Each is credited to its author.

### Reference → render → critique

Same prompt, Opus 4.5 vs Opus 5.6, a pelican riding a bicycle.

| Opus 4.5 | Opus 5.6 |
|---|---|
| ![Pelican, Opus 4.5](./assets/showcases/pelican-opus-4-5-alexalbert.jpg) | ![Pelican, Opus 5.6](./assets/showcases/pelican-opus-5-6-alexalbert.jpg) |

*Source: [@alexalbert__ on X](https://x.com/alexalbert__/status/2135100921264971953) · Skill: [reference-render-critique-loop](./skills/reference-render-critique-loop/SKILL.md)*

![Pelican recreation](./assets/showcases/pelican-recreation-hashir.jpg)

*Recreation of the same prompt. Source: [@hashir on X](https://x.com/hashir/status/2135165504021279203) · Code: [github.com/hashmil/pelican-bicycle](https://github.com/hashmil/pelican-bicycle)*

### 3D worlds and browser games

![Manhattan rebuilt by 100+ agents](./assets/showcases/manhattan-100-agents-anmoltukrel.jpg)

*Source: [@anmoltukrel on X](https://x.com/anmoltukrel/status/2135147978532737435) · Demo: [bikearoundnyc.com](https://bikearoundnyc.com) · Skill: [multi-agent-3d-world-builder](./skills/multi-agent-3d-world-builder/SKILL.md)*

![Surfing game](./assets/showcases/surfing-game-leo-elory.jpg)

*Source: [@Leo_Elory on X](https://x.com/Leo_Elory/status/2135137966590984366) · Skill: [zero-engine-browser-game](./skills/zero-engine-browser-game/SKILL.md)*

![Dark fantasy boss fight](./assets/showcases/dark-fantasy-boss-leo-elory.jpg)

*Source: [@Leo_Elory on X](https://x.com/Leo_Elory/status/2135219553596743873)*

![Slopwater](./assets/showcases/slopwater-theo.jpg)

*Source: [@theo on X](https://x.com/theo/status/2135100311656366451) · Browser build: [games.tslop.org/slopwater-opus](https://games.tslop.org/slopwater-opus/)*

### Unreal + Blender + MCP

![Demolition game](./assets/showcases/demolition-game-adilinthewild.jpg)

*Source: [@adilinthewild on X](https://x.com/adilinthewild/status/2135131690951712842) · Skill: [unreal-blender-mcp-pipeline](./skills/unreal-blender-mcp-pipeline/SKILL.md)*

![Open-world racing](./assets/showcases/open-world-racing-higgsfield.jpg)

*Source: [@higgsfield_ai on X](https://x.com/higgsfield_ai/status/2135155048070230497)*

### Code-rendered video and ads

![Spotify-style ad](./assets/showcases/spotify-ad-whothefukboris.jpg)

*Source: [@whothefukboris on X](https://x.com/whothefukboris/status/2135271918433362227) · Skill: [code-rendered-commercial-video](./skills/code-rendered-commercial-video/SKILL.md)*

![C++ horror short](./assets/showcases/cpp-horror-short-suh-sunaneko.jpg)

*Source: [@suh_sunaneko on X](https://x.com/suh_sunaneko/status/2135277774449574394) · Skill: [procedural-cinematic-renderer](./skills/procedural-cinematic-renderer/SKILL.md)*

![8 ads from one message](./assets/showcases/eight-ads-0xailabs.jpg)

*Source: [@0xAIlabs on X](https://x.com/0xAIlabs/status/2135300907441033322) · Skill: [multi-shot-ad-batch-generator](./skills/multi-shot-ad-batch-generator/SKILL.md)*

### 3D modeling and slides

![Neon street](./assets/showcases/neon-street-techartist.jpg)

*Source: [@techartist_ on X](https://x.com/techartist_/status/2135285389959274650) · Code: [github.com/iamtechartist/threejs-neon-street](https://github.com/iamtechartist/threejs-neon-street) · Skill: [interactive-3d-product-showcase](./skills/interactive-3d-product-showcase/SKILL.md)*

![Consulting-style slide](./assets/showcases/consulting-slides-uchita-success.jpg)

*Source: [@uchita_success on X](https://x.com/uchita_success/status/2135224101518324075) · Skill: [consulting-slide-dual-skill](./skills/consulting-slide-dual-skill/SKILL.md)*

### Engineering

![ts-rattle benchmark chart](./assets/showcases/ts-rattle-theo.jpg)

*Source: [@theo on X](https://x.com/theo/status/2135114423237067215) · Skill: [compiler-and-systems-rewriter](./skills/compiler-and-systems-rewriter/SKILL.md)*

### Showcase card: a case without an attached image

**Slide blueprint → consulting slides (@uchita_success)** is shown above with its image. Some key posts have no attached media; for those, skills use a structured card instead of an image. Example: [@alexalbert__'s prompt snippet](https://x.com/alexalbert__/status/2135109365401309225) (1,503 likes, 2,963 bookmarks at collection time).

- **Input:** a prompt snippet appended to 3D game/video requests.
- **Core idea:** set a professional bar, study references, get a rough version working end to end, spend most time looking and improving, then have a fresh subagent critique and do another pass.
- **Flow:**

```mermaid
flowchart LR
  A[Study references] --> B[Rough version end to end]
  B --> C[Render, zoom in, compare]
  C --> D[Fix the worst thing]
  D --> C
  C --> E[First draft "done"]
  E --> F[Fresh subagent critiques]
  F --> G[Another full pass]
  G --> H[Sharp final render + list weaknesses]
```

## All 84 Cases

Collected on 2026-12-22 (Asia/Shanghai) from public X search. Engagement numbers are what X returned at collection time and will change. Full descriptions, notes, and original post text: [cases/all-84-cases.md](./cases/all-84-cases.md) · [cases/all-84-cases.csv](./cases/all-84-cases.csv).

### Games & Interactive 3D Worlds (22)

| # | Author | Case | Post | Likes | Bookmarks | Links |
|---:|---|---|---|---:|---:|---|
| 1 | @anmoltukrel | 100+ Opus 5.6 agents rebuild Manhattan in code, explorable by bike in the browser | [post](https://x.com/anmoltukrel/status/2135147978532737435) | 11,507 | 9,417 | Demo: [bikearoundnyc.com](https://bikearoundnyc.com) (backup [bikenyc.netlify.app](https://bikenyc.netlify.app)) ; method thread: [thread](https://x.com/anmoltukrel/status/2135147981095506203) |
| 2 | @Leo_Elory | Big-wave surfing game playable in the browser, made in 1 hour | [post](https://x.com/Leo_Elory/status/2135137966590984366) | 11,794 | 4,075 | — |
| 3 | @theo | Underwater exploration game Slopwater: browser build + Unreal build | [post](https://x.com/theo/status/2135100311656366451) | 3,836 | 632 | browser build: [games.tslop.org/slopwater-opus](https://games.tslop.org/slopwater-opus/) ; thread: [thread](https://x.com/theo/status/2135104473207120158) |
| 4 | @Leo_Elory | Dark fantasy boss fight in 3 hours (Three.js + custom shaders) | [post](https://x.com/Leo_Elory/status/2135219553596743873) | 497 | 294 | — |
| 5 | @adilinthewild | Demolition game using 151M tokens over 6 hours, with a custom physics solver | [post](https://x.com/adilinthewild/status/2135131690951712842) | 585 | 176 | — |
| 6 | @higgsfield_ai | Open-world racing game in Unreal from one prompt, world changes every lap | [post](https://x.com/higgsfield_ai/status/2135155048070230497) | 1,632 | 860 | — |
| 7 | @alexalbert__ | Racing simulation one-shotted entirely in code | [post](https://x.com/alexalbert__/status/2135115179168072052) | 7,673 | 2,122 | — |
| 8 | @ForkedPush | A-10 Warthog modeled in Blender, turned into a playable dogfight in Godot | [post](https://x.com/ForkedPush/status/2135294658268053989) | 6 | 2 | play: [forkedpush.itch.io/brrrrt-dogfight](https://forkedpush.itch.io/brrrrt-dogfight) |
| 9 | @qingzhoucloud | Surfing game in C++17 + OpenGL with 4 kinds of giant waves | [post](https://x.com/qingzhoucloud/status/2135308095081599332) | 3 | 0 | — |
| 10 | @imeronn | App data turned into a playable 3D town (Three.js) | [post](https://x.com/imeronn/status/2135304813046862319) | 3 | 0 | play: [town.appeeky.com](https://town.appeeky.com) |
| 11 | @RichUmrella | 4-player online game made in under 24 hours | [post](https://x.com/RichUmrella/status/2135309673867911636) | 1 | 0 | Demo: [richumbrella.itch.io/bre](https://richumbrella.itch.io/bre) |
| 12 | @sanjukannadiga1 | Bengaluru turned into a game (with local traffic) plus a trailer, code open-sourced | [post](https://x.com/sanjukannadiga1/status/2135309575251542157) | 1 | 0 | GitHub: [github.com/sanju3014/sanjay-city-life-2027](https://github.com/sanju3014/sanjay-city-life-2027) |
| 13 | @mayankfalcon | Dolphin ocean exploration game made in under 1 hour | [post](https://x.com/mayankfalcon/status/2135308178154033397) | 1 | 0 | play: [beyond-the-blue.vercel.app](https://beyond-the-blue.vercel.app/) |
| 14 | @boxmining | Recreated a 2015 game in 3 hours from a playthrough video | [post](https://x.com/boxmining/status/2135300887300165832) | 2 | 0 | — |
| 15 | @kaizo_xyz | Browser shooter made by 20 subagents in 44 minutes, plus a bot that plays it | [post](https://x.com/kaizo_xyz/status/2135312924889817467) | 5 | 2 | — |
| 16 | @KscYusuf | Browser racing game with Opus 5.6 + Blyth MCP | [post](https://x.com/KscYusuf/status/2135298931705659850) | 1 | 1 | post says the link is below (no URL captured) |
| 17 | @cwm122849634 | Same prompt: Opus 5.6 vs GPT-6.3 Astra on an offshore oil rig FPS | [post](https://x.com/cwm122849634/status/2135294340339769499) | 6 | 3 | author says the play link is in the replies |
| 18 | @roburon | Opus 5.6 vs GPT-6.3 Astra on a 3D survival game where a typhoon destroys a city | [post](https://x.com/roburon/status/2135252635729158176) | 2 | 0 | — |
| 19 | @TylerNishida | Put the family cat into a game from a few photos | [post](https://x.com/TylerNishida/status/2135121396691050799) | 11 | 1 | — |
| 20 | @xiaozhang0218 | "Wish-style generation" part 2: a fighting game | [post](https://x.com/xiaozhang0218/status/2135279075141013660) | 5 | 2 | — |
| 21 | @MemesVsMachine | Remade the author's game Kittyhawkz (compared with the 5.5 version) | [post](https://x.com/MemesVsMachine/status/2135307607061766633) | 0 | 0 | — |
| 22 | @souhiro_meem_ch | Redrew tactical SRPG battle maps | [post](https://x.com/souhiro_meem_ch/status/2135297304219537480) | 19 | 3 | — |

### 3D Modeling, Blender, CAD & Spatial Design (10)

| # | Author | Case | Post | Likes | Bookmarks | Links |
|---:|---|---|---|---:|---:|---|
| 31 | @exploraX_ | Built the White House in 3D, about 40 minutes | [post](https://x.com/exploraX_/status/2135284601031405954) | 22 | 3 | — |
| 32 | @MarcForrest | 13-page interior design floor plan turned into an interactive 3D model and walkthrough | [post](https://x.com/MarcForrest/status/2135292746285924569) | 2 | 0 | project: [mykaeforrest.com/project.html](https://mykaeforrest.com/project.html) |
| 33 | @nokxi95 | Eiffel Tower in Blender with 1,700 lines of Python | [post](https://x.com/nokxi95/status/2135304241694572731) | 0 | 0 | — |
| 34 | @irinatoxi | Ancient Babylon rebuilt in Blender, 30-second shot | [post](https://x.com/irinatoxi/status/2135310507045269881) | 3 | 2 | — |
| 35 | @max7dev | Horse made in Blender as a cloud 3D artifact: full rig, 17 animations, 5 coats | [post](https://x.com/max7dev/status/2135308000181227691) | 0 | 0 | — |
| 36 | @korodesign | Photoreal 3D video with Three.js + C++, plus a public interactive 3D site | [post](https://x.com/korodesign/status/2135307345446178843) | 2 | 0 | site: [shirasagi-kappa.vercel.app](https://shirasagi-kappa.vercel.app/) |
| 37 | @techartist_ | Open-sourced 360 m neon street that never ends (Three.js) | [post](https://x.com/techartist_/status/2135285389959274650) | 20 | 7 | GitHub: [github.com/iamtechartist/threejs-neon-street](https://github.com/iamtechartist/threejs-neon-street) |
| 38 | @Developerjoe123 | High-detail creature in Three.js: pores, teeth and 100,000+ hairs all code | [post](https://x.com/Developerjoe123/status/2135303208398381477) | 0 | 0 | — |
| 39 | @afterthewinddev | Rigged and dance-animated an unrigged 3D model with a custom rigging skill (vs Astra) | [post](https://x.com/afterthewinddev/status/2135289140061282730) | 19 | 7 | — (mentions the author's own rigging skill, no link given) |
| 40 | @studioNY3 | Designed clothing and shot it in a magazine style | [post](https://x.com/studioNY3/status/2135309117329985614) | 2 | 1 | — |

### Code-Rendered Video, Motion & Ads (31)

| # | Author | Case | Post | Likes | Bookmarks | Links |
|---:|---|---|---|---:|---:|---|
| 41 | @alexalbert__ | Same prompt, Opus 4.5 vs Opus 5.6: a pelican riding a bicycle | [post](https://x.com/alexalbert__/status/2135100921264971953) | 25,336 | 6,954 | — |
| 42 | @hashir | Recreated the pelican prompt and open-sourced the code | [post](https://x.com/hashir/status/2135165504021279203) | 31 | 7 | GitHub: [github.com/hashmil/pelican-bicycle](https://github.com/hashmil/pelican-bicycle) |
| 43 | @konmari_tweet | Said almost only "make a video", got a 63-second all-code video | [post](https://x.com/konmari_tweet/status/2135262689530093602) | 18 | 2 | — |
| 44 | @suh_sunaneko | 27-second realistic horror short computed frame by frame in C++, with prompt and breakdown | [post](https://x.com/suh_sunaneko/status/2135277774449574394) | 16 | 6 | — |
| 45 | @JangXiin | Skiing and surfing in one generation, all frames built from code | [post](https://x.com/JangXiin/status/2135279336718512629) | 15 | 0 | — |
| 46 | @posi_posi8 | No Blender/Three.js: C++ renderer written from scratch | [post](https://x.com/posi_posi8/status/2135301842003427642) | 13 | 3 | — |
| 47 | @0xAIlabs | 8 ads from one phone message, with a reusable prompt | [post](https://x.com/0xAIlabs/status/2135300907441033322) | 12 | 10 | — |
| 48 | @SolTraderLS | 1 prompt + 2 screenshots → full 3D, 60 FPS promo with music for a trading bot | [post](https://x.com/SolTraderLS/status/2135293713563693311) | 6 | 1 | — |
| 49 | @akshdeeps_001 | 93-second 3D western short SALTWIND from one prompt, with music | [post](https://x.com/akshdeeps_001/status/2135305510035538246) | 5 | 0 | — |
| 50 | @Walrus_systems | 3D assembly of a B-2 bomber from one prompt (6,575 parts) | [post](https://x.com/Walrus_systems/status/2135308455892156584) | 4 | 4 | — |
| 51 | @xsuchanti | One continuous shot from 3 m to 1.4 million km over a 1962 toy family scene | [post](https://x.com/xsuchanti/status/2135304641311375695) | 4 | 0 | — |
| 52 | @yusukelp | Turned 479 of the author's X posts into a city, with a reusable prompt | [post](https://x.com/yusukelp/status/2135307256954818919) | 15 | 0 | prompt in thread: [thread](https://x.com/yusukelp/status/2135307459510329792) |
| 53 | @burakbuilds | Only "impress me": a period split into 1 million points to build a universe | [post](https://x.com/burakbuilds/status/2135304719761326232) | 1 | 0 | — |
| 54 | @elvijserglis | 15-word prompt turned a simple app demo into an animated ad | [post](https://x.com/elvijserglis/status/2135302625381728328) | 1 | 0 | — |
| 55 | @ashawv5i | Code-generated cinematic short Inside a Raindrop | [post](https://x.com/ashawv5i/status/2135298940929028427) | 1 | 0 | — |
| 56 | @Mileson07 | First-person flight video, 570 lines of code for visuals and music | [post](https://x.com/Mileson07/status/2135307040167960837) | 0 | 0 | — |
| 57 | @kuroneko1o31 | Turned a program-drawn "other world" image into a 5-second camera move | [post](https://x.com/kuroneko1o31/status/2135306858441126080) | 2 | 0 | — |
| 58 | @Ansyn_07 | Year-end MV from a year-end letter and a personal knowledge base | [post](https://x.com/Ansyn_07/status/2135311455578943556) | 2 | 1 | — |
| 59 | @jrpj2010 | 5-minute doctor explanation turned into a 5:39 4K explainer video | [post](https://x.com/jrpj2010/status/2135254998217044433) | 4 | 0 | [vibemaker.jp](http://vibemaker.jp) |
| 60 | @cryptowluha | Pixar-style cartoon made only with code in Three.js, 12 hours | [post](https://x.com/cryptowluha/status/2135309432024183027) | 8 | 6 | — |
| 61 | @k_kaori_dododo | "Show what you can do now in a 1-minute video", about 2 hours | [post](https://x.com/k_kaori_dododo/status/2135245229292961832) | 42 | 18 | — |
| 62 | @primalrobin | Launch film for a product that doesn't exist, every frame Three.js code | [post](https://x.com/primalrobin/status/2135306225420235112) | 5 | 5 | — |
| 63 | @xie_Dl | Game of Thrones-style 3D Kyoto street scene, all code, 3.5 hours | [post](https://x.com/xie_Dl/status/2135273040544251986) | 6 | 0 | — |
| 64 | @atsu_mada | 30-second game-style video, code + Blender + Python, no image/video generation AI | [post](https://x.com/atsu_mada/status/2135309528191406505) | 0 | 0 | — |
| 65 | @preangelleo | One URL and a simple prompt, one-shot in about 1 hour 50 minutes | [post](https://x.com/preangelleo/status/2135264159034200291) | 1 | 0 | shared chat: [claude.ai/share/8273c45d-2ea8-48fd-bd0d-0cbdf43c8184](https://claude.ai/share/8273c45d-2ea8-48fd-bd0d-0cbdf43c8184) |
| 66 | @RichardNG_ai | 47-second 1080p video made by 4 sub-agents | [post](https://x.com/RichardNG_ai/status/2135307592780120528) | 0 | 0 | post mentions a repo (link not captured) |
| 67 | @ai_ai_ailover | One instruction: Opus 5.6 directs 2 worker agents for motion graphics samples | [post](https://x.com/ai_ai_ailover/status/2135259308480684253) | 14 | 25 | X Article: [article](https://x.com/i/article/2135247957993590784) |
| 68 | @newbeeyu | One sentence generates a video expressing an opinion | [post](https://x.com/newbeeyu/status/2135309620541624543) | 1 | 0 | — |
| 69 | @ajaymaurya18329 | One instruction, 3 code demos: 7-cylinder engine cutaway, galaxy collision, 1000 pendulums | [post](https://x.com/ajaymaurya18329/status/2135302572001099943) | 0 | 0 | — |
| 70 | @anuj_shashimal | 60-second sci-fi trailer THE DEEP, ocean, storm and sound all code-generated | [post](https://x.com/anuj_shashimal/status/2135301827621175695) | 0 | 0 | — |
| 71 | @bebuu_ai | Same GTA-style prompt + /ps2 animation skill, Opus 5.6 vs Astra | [post](https://x.com/bebuu_ai/status/2135285445194068032) | 4 | 0 | — |

### Coding, Web Apps & Tools (8)

| # | Author | Case | Post | Likes | Bookmarks | Links |
|---:|---|---|---|---:|---:|---|
| 23 | @theo | Rewrote the TypeScript compiler in Anthropic's new language Rattle, faster than the Rust version | [post](https://x.com/theo/status/2135114423237067215) | 2,263 | 414 | GitHub (from a repost, community-reported) : [github.com/pingdotgg/ts-rattle](https://github.com/pingdotgg/ts-rattle) |
| 24 | @Sardoche | Set up a whole Stream Deck configuration and wrote an audio-source monitor | [post](https://x.com/Sardoche/status/2135251245396836497) | 146 | 23 | — |
| 25 | @ebuodev | Danmark Monitor: one map for Denmark's live transport, weather, energy and news, code public | [post](https://x.com/ebuodev/status/2135304311034757211) | 0 | 0 | site: [danmark-monitor.vercel.app](https://danmark-monitor.vercel.app) ; GitHub: [github.com/ebuojr/DanmarkMonitor](https://github.com/ebuojr/DanmarkMonitor) |
| 26 | @amitpsahu | Redesigned a product's What's New page into cards and filters | [post](https://x.com/amitpsahu/status/2135294161683415415) | 3 | 1 | page: [orangescrum.com/whats-new](https://orangescrum.com/whats-new) |
| 27 | @RealMarvelX | Open-source tool Claude Fang: checks notes against GitHub, arXiv and more | [post](https://x.com/RealMarvelX/status/2135301009375154198) | 3 | 1 | GitHub: [github.com/Gipppp121/claude-fang](https://github.com/Gipppp121/claude-fang) |
| 28 | @HomeDesignerApp | 3D home design app improved lighting, materials and mobile frame rate | [post](https://x.com/HomeDesignerApp/status/2135313300728566100) | 0 | 0 | — |
| 29 | @__itsual | No coding background, 3 web apps in 30 minutes | [post](https://x.com/__itsual/status/2135302241292873776) | 2 | 0 | — (local address only) |
| 30 | @sunnyshekhar926 | Claude operates Chrome to use ChatGPT for a GTA 6 thumbnail (see note) | [post](https://x.com/sunnyshekhar926/status/2135304207314071909) | 2 | 0 | — |

### Agents, Skills, Workflows, Slides & Design (13)

| # | Author | Case | Post | Likes | Bookmarks | Links |
|---:|---|---|---|---:|---:|---|
| 72 | @whothefukboris | One-shot Spotify ad in 7 minutes, plus a free skill | [post](https://x.com/whothefukboris/status/2135271918433362227) | 265 | 287 | skill: [whothefukboris.com/pressplay](https://whothefukboris.com/pressplay) |
| 73 | @0xZiggy_eth | Motion design one-shotted in minutes, plus a free skill | [post](https://x.com/0xZiggy_eth/status/2135254986518925398) | 39 | 6 | skill: [atlasscales.app](https://atlasscales.app) |
| 74 | @zeshflow | 20-second energy drink ad in Blender from one prompt + one skill file | [post](https://x.com/zeshflow/status/2135305036788076778) | 1 | 0 | skill: [zeshflow.com/adsskill](https://zeshflow.com/adsskill) |
| 75 | @kyroframes | Apple Wallet animation in under 20 minutes | [post](https://x.com/kyroframes/status/2135300128684810298) | 0 | 0 | — (no public skill link) |
| 76 | @uchita_success | Slides made with two custom skills: tsukuru-mae + consulting-slide-maker | [post](https://x.com/uchita_success/status/2135224101518324075) | 228 | 277 | — (no skill link in the post) |
| 77 | @himanshubuildss | Open-sourced skill for 3D lit web design | [post](https://x.com/himanshubuildss/status/2135270088072978573) | 19 | 14 | skill: [github.com/scrolltide/ai-studio-skill](http://github.com/scrolltide/ai-studio-skill) ; prompt library: [scrolltide.co](https://scrolltide.co) |
| 78 | @0xdierich | Anthropic's Opus 5.6 / Sonnet 5.6 guides turned into an agent skill | [post](https://x.com/0xdierich/status/2135292036584550457) | 8 | 9 | GitHub: [github.com/0xdierich/opus-sonnet-playbook](https://github.com/0xdierich/opus-sonnet-playbook) |
| 79 | @alexalbert__ | Prompt snippet from Anthropic for high-quality one-shot 3D games/videos | [post](https://x.com/alexalbert__/status/2135109365401309225) | 1,503 | 2,963 | — |
| 80 | @LoopOpss_ | Opus 5.6 + 12 free repos = a motion studio | [post](https://x.com/LoopOpss_/status/2135285316613202243) | 0 | 0 | [github.com/heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) ; [github.com/remotion-dev/remotion](https://github.com/remotion-dev/remotion) ; [github.com/greensock/GSAP](https://github.com/greensock/GSAP) ; [github.com/mrdoob/three.js](https://github.com/mrdoob/three.js) ; [github.com/pmndrs/react-three-fiber](https://github.com/pmndrs/react-three-fiber) ; [github.com/ahujasid/blender-mcp](https://github.com/ahujasid/blender-mcp) ; [github.com/dimforge/rapier](https://github.com/dimforge/rapier) ; [github.com/ManimCommunity/manim](https://github.com/ManimCommunity/manim) ; [github.com/Zulko/moviepy](https://github.com/Zulko/moviepy) ; [github.com/FFmpeg/FFmpeg](https://github.com/FFmpeg/FFmpeg) ; [github.com/Tonejs/Tone.js](https://github.com/Tonejs/Tone.js) ; [github.com/anthropics/skills](https://github.com/anthropics/skills) |
| 81 | @flowith | flowith collected 722 Opus 5.6 works into a free GitHub repo | [post](https://x.com/flowith/status/2135287974967517198) | 5 | 6 | GitHub: [github.com/flowith-ai/awesome-claude-opus-5.6](https://github.com/flowith-ai/awesome-claude-opus-5.6) |
| 82 | @short_usd | Asked Opus 5.6 for "the most viral first page" | [post](https://x.com/short_usd/status/2135228866000236976) | 4 | 0 | — |
| 83 | @ImAndrewPeake | 3D animated demo about its own existence | [post](https://x.com/ImAndrewPeake/status/2135251482005889402) | 1 | 0 | — |
| 84 | @chen_toms613 | One sentence renders a video with the lemo-opuscar skill | [post](https://x.com/chen_toms613/status/2135262678621003904) | 1 | 0 | — |


## How Sources Are Handled

- Cases are included only if the post is clearly about Opus 5.6 and shows something actually made: a work, tool, skill, or reusable prompt or method.
- Engagement numbers are snapshots from collection time.
- Links that came from reposts rather than the original author are labeled, for example the ts-rattle repository link from @KOF97AI.
- Third-party repositories were not opened one by one; treat them as pointers to check yourself. The flowith collection ([github.com/flowith-ai/awesome-claude-opus-5.6](https://github.com/flowith-ai/awesome-claude-opus-5.6)) is listed as a secondary source and was not opened.
- Prompt templates marked "written for this skill" are our own wording, not quotes. Verbatim prompts are labeled as such.
- Showcase images are previews from the original posts and belong to their authors. If you are an author and want yours removed, open an issue.

## Contributing

Pull requests are welcome: new skills distilled from real cases, or new verified cases. See [CONTRIBUTING.md](./CONTRIBUTING.md) for the rules and templates.

## Curated by LuxReal

<p align="left">
  <a href="https://www.luxreal.ai/?utm_source=github&utm_medium=readme_footer&utm_campaign=awesome-opus-5.6-skills"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/luxreal-logo-dark.png"><img src="./assets/luxreal-logo.png" alt="LuxReal" height="36"></picture></a>
</p>

LuxReal is an AI film studio — a project-level video Agent and industrialized AI video production platform (*"Create freely. Produce seamlessly."*), covering All-in-One Video Agent, 3D Studio, and Short-Drama Pipeline.

🌐 Website: [luxreal.ai](https://www.luxreal.ai/?utm_source=github&utm_medium=readme_footer&utm_campaign=awesome-opus-5.6-skills) · 𝕏: [@LuxRealvideo](https://x.com/LuxRealvideo)

## License

[MIT](./LICENSE) © 2026 LuxRealGrowth. Showcased works, images, and linked projects remain the property of their respective authors.
