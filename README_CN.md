# Awesome Opus 5.6 Skills

中文版 · [English README](./README.md)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

<p align="left">
  <a href="https://www.luxreal.ai/?utm_source=github&utm_medium=readme_top&utm_campaign=awesome-opus-5.6-skills"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/luxreal-logo-dark.png"><img src="./assets/luxreal-logo.png" alt="LuxReal" height="36"></picture></a>
  <br>
  <sub>由 <a href="https://www.luxreal.ai/?utm_source=github&utm_medium=readme_top&utm_campaign=awesome-opus-5.6-skills"><b>LuxReal</b></a> 策划与维护。LuxReal 是 AI 制片厂。<a href="https://www.luxreal.ai/?utm_source=github&utm_medium=readme_top&utm_campaign=awesome-opus-5.6-skills">创作自由，生产有序 →</a></sub>
</p>

> 从大家用 **Claude Opus 5.6** 真实做出来的作品里，反向提炼出可直接安装复用的 Agent Skill 合集。每个 Skill 都附原作者的 X 原帖、Demo 和源码链接。

Anthropic 于 2026-12-21 发布 Claude Opus 5.6。发布后一天内，X 上的创作者就晒出了用它做的浏览器游戏、可探索的 3D 城市、代码渲染的影片和广告、3D 模型、大型代码库改写和幻灯片工作流。这个仓库做两件事：

1. **12 个可安装的 Skill**，从其中最亮眼的案例里提炼。每个 Skill 写明适用场景、工作流、关键 Prompt 或规则、质量自检清单，并在 `Source Case & Showcase` 一节给出原作者、原帖链接和 Demo / 仓库链接。
2. **84 条已核实的 X 案例索引**，按 5 大场景分类，包含作者、原帖链接、采集时的互动数和附带链接。

仓库里没有任何编造内容：所有 X 链接、账号、互动数和 Demo / 仓库链接都来自 [`cases/`](./cases/all-84-cases.md) 中采集并核对过的案例数据。细节来自转述帖、或第三方仓库未打开核对的，都已标注。

## 目录

- [快速开始](#快速开始)
- [Skill 列表](#skill-列表)
- [精选案例示意](#精选案例示意)
- [全部 84 条案例](#全部-84-条案例)
- [出处处理原则](#出处处理原则)
- [参与贡献](#参与贡献)
- [由 LuxReal 策划与维护](#由-luxreal-策划与维护)
- [许可证](#许可证)

## 快速开始

克隆仓库：

```bash
git clone https://github.com/LuxRealGrowth/awesome-opus-5.6-skills.git
cd awesome-opus-5.6-skills
```

把一个 Skill 装进 Claude Code（个人 Skill 目录）：

```bash
mkdir -p ~/.claude/skills
cp -r skills/reference-render-critique-loop ~/.claude/skills/
```

安装全部 Skill：

```bash
mkdir -p ~/.claude/skills
cp -r skills/* ~/.claude/skills/
```

只想在某个项目里用，就把 Skill 文件夹复制到该项目的 `.claude/skills/`。其他能读取 `SKILL.md` 格式（带 `name` 和 `description` 的 YAML frontmatter）的 Agent，也可以用同样方式加载。

然后用日常语言提需求，例如：*「用 reference-render-critique-loop 这个 skill，在浏览器里做一个 3D 赛车游戏。」*

## Skill 列表

| Skill | 作用 | 主要出处案例 |
|---|---|---|
| [reference-render-critique-loop](./skills/reference-render-critique-loop/SKILL.md) | 先研究参考，渲染后对比修改，再让新的 subagent 挑刺，最后再完整改一轮 | [@alexalbert__](https://x.com/alexalbert__/status/2135109365401309225) |
| [code-rendered-commercial-video](./skills/code-rendered-commercial-video/SKILL.md) | 用代码逐帧渲染广告片和动效 | [@whothefukboris](https://x.com/whothefukboris/status/2135271918433362227) |
| [multi-shot-ad-batch-generator](./skills/multi-shot-ad-batch-generator/SKILL.md) | 一条消息生成 8 条踩点广告：先生成镜头，再用代码剪辑 | [@0xAIlabs](https://x.com/0xAIlabs/status/2135300907441033322) |
| [procedural-cinematic-renderer](./skills/procedural-cinematic-renderer/SKILL.md) | 用 C++ 逐帧计算短片，含物理模拟和程序化音效 | [@suh_sunaneko](https://x.com/suh_sunaneko/status/2135277774449574394) |
| [multi-agent-3d-world-builder](./skills/multi-agent-3d-world-builder/SKILL.md) | 多个 Agent 各做很小的任务，配合自测 Bot 和性能优化小队，共建大型 3D 世界 | [@anmoltukrel](https://x.com/anmoltukrel/status/2135147978532737435) |
| [zero-engine-browser-game](./skills/zero-engine-browser-game/SKILL.md) | 不用游戏引擎，只用代码和数学做可玩的浏览器游戏 | [@Leo_Elory](https://x.com/Leo_Elory/status/2135137966590984366) |
| [unreal-blender-mcp-pipeline](./skills/unreal-blender-mcp-pipeline/SKILL.md) | 用 Blender 和素材 MCP 在 Unreal Engine 里做游戏 | [@adilinthewild](https://x.com/adilinthewild/status/2135131690951712842)、[@higgsfield_ai](https://x.com/higgsfield_ai/status/2135155048070230497) |
| [consulting-slide-dual-skill](./skills/consulting-slide-dual-skill/SKILL.md) | 两阶段：先做幻灯片设计图，再做咨询风幻灯片 | [@uchita_success](https://x.com/uchita_success/status/2135224101518324075) |
| [compiler-and-systems-rewriter](./skills/compiler-and-systems-rewriter/SKILL.md) | 移植大型系统，验证结果一致，并做性能基准测试 | [@theo](https://x.com/theo/status/2135114423237067215) |
| [interactive-3d-product-showcase](./skills/interactive-3d-product-showcase/SKILL.md) | 把平面图、建筑和产品变成可交互 3D | [@MarcForrest](https://x.com/MarcForrest/status/2135292746285924569)、[@techartist_](https://x.com/techartist_/status/2135285389959274650) |
| [data-to-3d-city-visualization](./skills/data-to-3d-city-visualization/SKILL.md) | 把个人数据或 App 数据变成一座 3D 城市 | [@yusukelp](https://x.com/yusukelp/status/2135307256954818919) |
| [director-worker-video-studio](./skills/director-worker-video-studio/SKILL.md) | 导演 Agent 规划并给工作 Agent 写指令，完成视频和科普片 | [@ai_ai_ailover](https://x.com/ai_ai_ailover/status/2135259308480684253)、[@jrpj2010](https://x.com/jrpj2010/status/2135254998217044433) |

## 精选案例示意

下面的图片是 X 原帖附带的预览帧或截图，从 X 公开媒体下载后压缩。每张图都注明了原作者。

### 参考 → 渲染 → 挑刺

同一个 prompt，对比 Opus 4.5 与 Opus 5.6：骑车的鹈鹕。

| Opus 4.5 | Opus 5.6 |
|---|---|
| ![鹈鹕，Opus 4.5](./assets/showcases/pelican-opus-4-5-alexalbert.jpg) | ![鹈鹕，Opus 5.6](./assets/showcases/pelican-opus-5-6-alexalbert.jpg) |

*Source: [@alexalbert__ on X](https://x.com/alexalbert__/status/2135100921264971953) · Skill: [reference-render-critique-loop](./skills/reference-render-critique-loop/SKILL.md)*

![鹈鹕复现](./assets/showcases/pelican-recreation-hashir.jpg)

*同一 prompt 的复现。Source: [@hashir on X](https://x.com/hashir/status/2135165504021279203) · 代码：[github.com/hashmil/pelican-bicycle](https://github.com/hashmil/pelican-bicycle)*

### 3D 世界与浏览器游戏

![100+ 个 Agent 重建的曼哈顿](./assets/showcases/manhattan-100-agents-anmoltukrel.jpg)

*Source: [@anmoltukrel on X](https://x.com/anmoltukrel/status/2135147978532737435) · Demo：[bikearoundnyc.com](https://bikearoundnyc.com) · Skill: [multi-agent-3d-world-builder](./skills/multi-agent-3d-world-builder/SKILL.md)*

![冲浪游戏](./assets/showcases/surfing-game-leo-elory.jpg)

*Source: [@Leo_Elory on X](https://x.com/Leo_Elory/status/2135137966590984366) · Skill: [zero-engine-browser-game](./skills/zero-engine-browser-game/SKILL.md)*

![暗黑奇幻 Boss 战](./assets/showcases/dark-fantasy-boss-leo-elory.jpg)

*Source: [@Leo_Elory on X](https://x.com/Leo_Elory/status/2135219553596743873)*

![Slopwater](./assets/showcases/slopwater-theo.jpg)

*Source: [@theo on X](https://x.com/theo/status/2135100311656366451) · 浏览器版：[games.tslop.org/slopwater-opus](https://games.tslop.org/slopwater-opus/)*

### Unreal + Blender + MCP

![拆迁游戏](./assets/showcases/demolition-game-adilinthewild.jpg)

*Source: [@adilinthewild on X](https://x.com/adilinthewild/status/2135131690951712842) · Skill: [unreal-blender-mcp-pipeline](./skills/unreal-blender-mcp-pipeline/SKILL.md)*

![开放世界赛车](./assets/showcases/open-world-racing-higgsfield.jpg)

*Source: [@higgsfield_ai on X](https://x.com/higgsfield_ai/status/2135155048070230497)*

### 代码渲染视频与广告

![Spotify 风格广告](./assets/showcases/spotify-ad-whothefukboris.jpg)

*Source: [@whothefukboris on X](https://x.com/whothefukboris/status/2135271918433362227) · Skill: [code-rendered-commercial-video](./skills/code-rendered-commercial-video/SKILL.md)*

![C++ 恐怖短片](./assets/showcases/cpp-horror-short-suh-sunaneko.jpg)

*Source: [@suh_sunaneko on X](https://x.com/suh_sunaneko/status/2135277774449574394) · Skill: [procedural-cinematic-renderer](./skills/procedural-cinematic-renderer/SKILL.md)*

![一条消息做出的 8 条广告](./assets/showcases/eight-ads-0xailabs.jpg)

*Source: [@0xAIlabs on X](https://x.com/0xAIlabs/status/2135300907441033322) · Skill: [multi-shot-ad-batch-generator](./skills/multi-shot-ad-batch-generator/SKILL.md)*

### 3D 建模与幻灯片

![霓虹街道](./assets/showcases/neon-street-techartist.jpg)

*Source: [@techartist_ on X](https://x.com/techartist_/status/2135285389959274650) · 代码：[github.com/iamtechartist/threejs-neon-street](https://github.com/iamtechartist/threejs-neon-street) · Skill: [interactive-3d-product-showcase](./skills/interactive-3d-product-showcase/SKILL.md)*

![咨询风幻灯片](./assets/showcases/consulting-slides-uchita-success.jpg)

*Source: [@uchita_success on X](https://x.com/uchita_success/status/2135224101518324075) · Skill: [consulting-slide-dual-skill](./skills/consulting-slide-dual-skill/SKILL.md)*

### 工程

![ts-rattle 基准测试图](./assets/showcases/ts-rattle-theo.jpg)

*Source: [@theo on X](https://x.com/theo/status/2135114423237067215) · Skill: [compiler-and-systems-rewriter](./skills/compiler-and-systems-rewriter/SKILL.md)*

### 案例示意卡：原帖没有附图的案例

部分关键原帖没有附带媒体。这类案例不用图片，改用结构化的案例示意卡，例如 [@MarcForrest 的平面图转 3D 漫游](./skills/interactive-3d-product-showcase/SKILL.md#source-case--showcase)。示意卡示例：[@alexalbert__ 公开的提示词片段](https://x.com/alexalbert__/status/2135109365401309225)（采集时 1,503 赞、2,963 收藏）。

- **输入：** 一段追加在 3D 游戏 / 视频需求后面的提示词。
- **核心思路：** 定下专业水准，先研究参考，先跑通一个粗糙的端到端版本，把大部分时间花在看成品和修改上，再让一个新的 subagent 挑刺，然后完整再改一轮。
- **流程：**

```mermaid
flowchart LR
  A[研究参考] --> B[粗糙版本端到端跑通]
  B --> C[渲染、放大、对比]
  C --> D[先修最差的地方]
  D --> C
  C --> E[以为完成 = 初稿]
  E --> F[新 subagent 挑刺]
  F --> G[完整再改一轮]
  G --> H[高清最终渲染 + 列出仍弱的地方]
```

## 全部 84 条案例

2026-12-22（Asia/Shanghai）通过 X 公开搜索采集。互动数是采集当时 X 返回的数值，之后会变化。完整描述、备注和原帖正文见 [cases/all-84-cases.md](./cases/all-84-cases.md) · [cases/all-84-cases.csv](./cases/all-84-cases.csv)。

### 游戏 / 可交互 3D 世界（22）

| # | 作者 | 案例 | 原帖 | 赞 | 收藏 | 附带链接 |
|---:|---|---|---|---:|---:|---|
| 1 | @anmoltukrel | 100+ 个 Opus 5.6 Agent 用代码重建曼哈顿，可在浏览器里骑车探索 | [原帖](https://x.com/anmoltukrel/status/2135147978532737435) | 11,507 | 9,417 | Demo: [bikearoundnyc.com](https://bikearoundnyc.com) (备用 [bikenyc.netlify.app](https://bikenyc.netlify.app) ) ；做法 thread: [thread](https://x.com/anmoltukrel/status/2135147981095506203) |
| 2 | @Leo_Elory | 1 小时做出可在浏览器运行的大浪冲浪游戏 | [原帖](https://x.com/Leo_Elory/status/2135137966590984366) | 11,794 | 4,075 | — |
| 3 | @theo | 用 Opus 5.6 做深海探索游戏《Slopwater》，浏览器版 + Unreal 版 | [原帖](https://x.com/theo/status/2135100311656366451) | 3,836 | 632 | 浏览器版: [games.tslop.org/slopwater-opus](https://games.tslop.org/slopwater-opus/) ；thread: [thread](https://x.com/theo/status/2135104473207120158) |
| 4 | @Leo_Elory | 3 小时做出暗黑奇幻 Boss 战游戏（Three.js + 自定义 shader） | [原帖](https://x.com/Leo_Elory/status/2135219553596743873) | 497 | 294 | — |
| 5 | @adilinthewild | 花 1.51 亿 token、6 小时做出拆迁游戏，自写物理求解器 | [原帖](https://x.com/adilinthewild/status/2135131690951712842) | 585 | 176 | — |
| 6 | @higgsfield_ai | 单条 prompt 在 Unreal 里做开放世界赛车游戏，每圈世界都会变化 | [原帖](https://x.com/higgsfield_ai/status/2135155048070230497) | 1,632 | 860 | — |
| 7 | @alexalbert__ | Opus 5.6 纯代码 one-shot 赛车模拟 | [原帖](https://x.com/alexalbert__/status/2135115179168072052) | 7,673 | 2,122 | — |
| 8 | @ForkedPush | Blender 建模 A-10 疣猪，再用 Godot 做成可玩空战游戏 | [原帖](https://x.com/ForkedPush/status/2135294658268053989) | 6 | 2 | 试玩: [forkedpush.itch.io/brrrrt-dogfight](https://forkedpush.itch.io/brrrrt-dogfight) |
| 9 | @qingzhoucloud | C++17 + OpenGL 冲浪游戏，4 种巨浪 | [原帖](https://x.com/qingzhoucloud/status/2135308095081599332) | 3 | 0 | — |
| 10 | @imeronn | 把 App 数据做成可玩的 3D 小镇（Three.js） | [原帖](https://x.com/imeronn/status/2135304813046862319) | 3 | 0 | 试玩: [town.appeeky.com](https://town.appeeky.com) |
| 11 | @RichUmrella | 不到 24 小时做出 4 人联机游戏 | [原帖](https://x.com/RichUmrella/status/2135309673867911636) | 1 | 0 | Demo: [richumbrella.itch.io/bre](https://richumbrella.itch.io/bre) |
| 12 | @sanjukannadiga1 | 把班加罗尔做成游戏（含当地交通）并做了预告片，代码开源 | [原帖](https://x.com/sanjukannadiga1/status/2135309575251542157) | 1 | 0 | GitHub: [github.com/sanju3014/sanjay-city-life-2027](https://github.com/sanju3014/sanjay-city-life-2027) |
| 13 | @mayankfalcon | 不到 1 小时做出海豚海洋探索游戏 | [原帖](https://x.com/mayankfalcon/status/2135308178154033397) | 1 | 0 | 试玩: [beyond-the-blue.vercel.app](https://beyond-the-blue.vercel.app/) |
| 14 | @boxmining | 根据原游戏通关录像，3 小时复刻 2015 年的游戏 | [原帖](https://x.com/boxmining/status/2135300887300165832) | 2 | 0 | — |
| 15 | @kaizo_xyz | 20 个 subagent 44 分钟做出浏览器射击游戏，并写 bot 自己玩 | [原帖](https://x.com/kaizo_xyz/status/2135312924889817467) | 5 | 2 | — |
| 16 | @KscYusuf | Opus 5.6 + Blyth MCP 做浏览器赛车游戏 | [原帖](https://x.com/KscYusuf/status/2135298931705659850) | 1 | 1 | 帖中称链接在下方 (未展开到具体 URL) |
| 17 | @cwm122849634 | 同 prompt 对比 Opus 5.6 与 GPT-6.3 Astra 做海上钻井平台 FPS | [原帖](https://x.com/cwm122849634/status/2135294340339769499) | 6 | 3 | 试玩链接作者称在评论区 |
| 18 | @roburon | 对比 Opus 5.6 与 GPT-6.3 Astra 做台风摧毁城市的 3D 生存游戏 | [原帖](https://x.com/roburon/status/2135252635729158176) | 2 | 0 | — |
| 19 | @TylerNishida | 用几张照片把自家猫放进自己的游戏 | [原帖](https://x.com/TylerNishida/status/2135121396691050799) | 11 | 1 | — |
| 20 | @xiaozhang0218 | 「许愿式生成」第二弹：格斗游戏 | [原帖](https://x.com/xiaozhang0218/status/2135279075141013660) | 5 | 2 | — |
| 21 | @MemesVsMachine | 用 Opus 5.6 重做自己游戏 Kittyhawkz（对比 5.5 版本） | [原帖](https://x.com/MemesVsMachine/status/2135307607061766633) | 0 | 0 | — |
| 22 | @souhiro_meem_ch | 让 Opus 5.6 重绘战术 SRPG 战场地图 | [原帖](https://x.com/souhiro_meem_ch/status/2135297304219537480) | 19 | 3 | — |

### 3D 建模 / Blender / CAD / 空间设计（10）

| # | 作者 | 案例 | 原帖 | 赞 | 收藏 | 附带链接 |
|---:|---|---|---|---:|---:|---|
| 31 | @exploraX_ | 让 Opus 5.6 用 3D 建白宫，约 40 分钟 | [原帖](https://x.com/exploraX_/status/2135284601031405954) | 22 | 3 | — |
| 32 | @MarcForrest | 把 13 页室内设计平面图变成可交互 3D 模型和漫游 | [原帖](https://x.com/MarcForrest/status/2135292746285924569) | 2 | 0 | 项目: [mykaeforrest.com/project.html](https://mykaeforrest.com/project.html) |
| 33 | @nokxi95 | Blender 里用 1,700 行 Python 建埃菲尔铁塔 | [原帖](https://x.com/nokxi95/status/2135304241694572731) | 0 | 0 | — |
| 34 | @irinatoxi | 在 Blender 重建古代巴比伦，30 秒镜头 | [原帖](https://x.com/irinatoxi/status/2135310507045269881) | 3 | 2 | — |
| 35 | @max7dev | 云端 3D Artifact 用 Blender 做马：完整绑定、17 个动画、5 种毛色 | [原帖](https://x.com/max7dev/status/2135308000181227691) | 0 | 0 | — |
| 36 | @korodesign | Opus 5.6 + Three.js + C++ 做照片级 3D 视频，并公开可交互 3D 网站 | [原帖](https://x.com/korodesign/status/2135307345446178843) | 2 | 0 | 网站: [shirasagi-kappa.vercel.app](https://shirasagi-kappa.vercel.app/) |
| 37 | @techartist_ | 开源 360 米「永远走不到尽头」的霓虹街道（Three.js） | [原帖](https://x.com/techartist_/status/2135285389959274650) | 20 | 7 | GitHub: [github.com/iamtechartist/threejs-neon-street](https://github.com/iamtechartist/threejs-neon-street) |
| 38 | @Developerjoe123 | 用 Three.js 做高精度生物：毛孔、牙齿和 10 万+ 根毛发全由代码生成 | [原帖](https://x.com/Developerjoe123/status/2135303208398381477) | 0 | 0 | — |
| 39 | @afterthewinddev | 用自写 rigging skill 给未绑定 3D 模型做绑定和舞蹈动画（与 Astra 对比） | [原帖](https://x.com/afterthewinddev/status/2135289140061282730) | 19 | 7 | 无 (提到自有 rigging skill，未给链接) |
| 40 | @studioNY3 | 让 Opus 5.6 做衣服，并按杂志风格拍摄 | [原帖](https://x.com/studioNY3/status/2135309117329985614) | 2 | 1 | — |

### 代码生成视频 / 动效 / 广告片（31）

| # | 作者 | 案例 | 原帖 | 赞 | 收藏 | 附带链接 |
|---:|---|---|---|---:|---:|---|
| 41 | @alexalbert__ | 同一 prompt 对比 Opus 4.5 与 Opus 5.6：骑车的鹈鹕 | [原帖](https://x.com/alexalbert__/status/2135100921264971953) | 25,336 | 6,954 | — |
| 42 | @hashir | 复现鹈鹕骑车 prompt，并开源代码 | [原帖](https://x.com/hashir/status/2135165504021279203) | 31 | 7 | GitHub: [github.com/hashmil/pelican-bicycle](https://github.com/hashmil/pelican-bicycle) |
| 43 | @konmari_tweet | 几乎只说「做个视频」，做出 63 秒纯代码视频 | [原帖](https://x.com/konmari_tweet/status/2135262689530093602) | 18 | 2 | — |
| 44 | @suh_sunaneko | C++ 逐帧计算的 27 秒写实恐怖片，附完整 prompt 和技术拆解 | [原帖](https://x.com/suh_sunaneko/status/2135277774449574394) | 16 | 6 | — |
| 45 | @JangXiin | 一次生成同时包含滑雪和冲浪的代码画面 | [原帖](https://x.com/JangXiin/status/2135279336718512629) | 15 | 0 | — |
| 46 | @posi_posi8 | 不用 Blender/Three.js，C++ 自写渲染引擎出片 | [原帖](https://x.com/posi_posi8/status/2135301842003427642) | 13 | 3 | — |
| 47 | @0xAIlabs | 一条手机消息做出 8 条广告，附完整可复用 prompt | [原帖](https://x.com/0xAIlabs/status/2135300907441033322) | 12 | 10 | — |
| 48 | @SolTraderLS | 1 条 prompt + 2 张截图，做出全 3D、60FPS、带配乐的交易机器人宣传剪辑 | [原帖](https://x.com/SolTraderLS/status/2135293713563693311) | 6 | 1 | — |
| 49 | @akshdeeps_001 | 一条 prompt 做出 93 秒 3D 西部短片《SALTWIND》，自带配乐 | [原帖](https://x.com/akshdeeps_001/status/2135305510035538246) | 5 | 0 | — |
| 50 | @Walrus_systems | 一条 prompt 3D 展示 B-2 轰炸机的组装过程（6,575 个零件） | [原帖](https://x.com/Walrus_systems/status/2135308455892156584) | 4 | 4 | — |
| 51 | @xsuchanti | 一镜到底从 3 米拉到 140 万公里的 1962 玩具家庭场景 | [原帖](https://x.com/xsuchanti/status/2135304641311375695) | 4 | 0 | — |
| 52 | @yusukelp | 把 479 条自己的 X 帖子变成一座城市，附可复用 prompt | [原帖](https://x.com/yusukelp/status/2135307256954818919) | 15 | 0 | Prompt 在 thread: [thread](https://x.com/yusukelp/status/2135307459510329792) |
| 53 | @burakbuilds | 只给一句「impress me」，把句号拆成 100 万个点构建宇宙 | [原帖](https://x.com/burakbuilds/status/2135304719761326232) | 1 | 0 | — |
| 54 | @elvijserglis | 15 个词的 prompt，把一个简单 App demo 变成动画广告 | [原帖](https://x.com/elvijserglis/status/2135302625381728328) | 1 | 0 | — |
| 55 | @ashawv5i | 代码生成电影感短片《Inside a Raindrop》 | [原帖](https://x.com/ashawv5i/status/2135298940929028427) | 1 | 0 | — |
| 56 | @Mileson07 | 第一视角飞行视频，570 行代码算出画面和配乐 | [原帖](https://x.com/Mileson07/status/2135307040167960837) | 0 | 0 | — |
| 57 | @kuroneko1o31 | 把之前程序画的一张「异世界」图变成 5 秒运镜动画 | [原帖](https://x.com/kuroneko1o31/status/2135306858441126080) | 2 | 0 | — |
| 58 | @Ansyn_07 | 根据年终信和个人知识库做「年终 MV」 | [原帖](https://x.com/Ansyn_07/status/2135311455578943556) | 2 | 1 | — |
| 59 | @jrpj2010 | 把 5 分钟诊疗说明做成 5 分 39 秒的 4K 科普视频 | [原帖](https://x.com/jrpj2010/status/2135254998217044433) | 4 | 0 | [vibemaker.jp](http://vibemaker.jp) |
| 60 | @cryptowluha | 只用代码、用 Three.js 做皮克斯风格卡通，耗时 12 小时 | [原帖](https://x.com/cryptowluha/status/2135309432024183027) | 8 | 6 | — |
| 61 | @k_kaori_dododo | 「用 1 分钟视频展示你现在能做什么」，约 2 小时出片 | [原帖](https://x.com/k_kaori_dododo/status/2135245229292961832) | 42 | 18 | — |
| 62 | @primalrobin | 为不存在的产品做发布片，每帧都是 Three.js 代码 | [原帖](https://x.com/primalrobin/status/2135306225420235112) | 5 | 5 | — |
| 63 | @xie_Dl | 3.5 小时做出《权力的游戏》风格的京都纯代码 3D 街景 | [原帖](https://x.com/xie_Dl/status/2135273040544251986) | 6 | 0 | — |
| 64 | @atsu_mada | 30 秒游戏风视频「击退搭讪僵尸」 | [原帖](https://x.com/atsu_mada/status/2135309528191406505) | 0 | 0 | — |
| 65 | @preangelleo | 只给一个网址和一句简单 prompt，约 1 小时 50 分钟 one-shot 出视频 | [原帖](https://x.com/preangelleo/status/2135264159034200291) | 1 | 0 | 对话: [claude.ai/share/8273c45d-2ea8-48fd-bd0d-0cbdf43c8184](https://claude.ai/share/8273c45d-2ea8-48fd-bd0d-0cbdf43c8184) |
| 66 | @RichardNG_ai | 4 个 sub-agent 做 47 秒 1080p 视频 | [原帖](https://x.com/RichardNG_ai/status/2135307592780120528) | 0 | 0 | 帖中称有仓库 (链接未展开) |
| 67 | @ai_ai_ailover | 一条指令让 Opus 5.6 自己当导演，调度 2 个工作 Agent 做动效和剪辑样片 | [原帖](https://x.com/ai_ai_ailover/status/2135259308480684253) | 14 | 25 | X Article: [thread](https://x.com/i/article/2135247957993590784) |
| 68 | @newbeeyu | 一句话生成表达观点的视频 | [原帖](https://x.com/newbeeyu/status/2135309620541624543) | 1 | 0 | — |
| 69 | @ajaymaurya18329 | 一条指令做 3 个代码演示：7 缸发动机剖面、星系碰撞、1000 个摆 | [原帖](https://x.com/ajaymaurya18329/status/2135302572001099943) | 0 | 0 | — |
| 70 | @anuj_shashimal | 60 秒科幻预告片《THE DEEP》，海洋、风暴和声音全部代码生成 | [原帖](https://x.com/anuj_shashimal/status/2135301827621175695) | 0 | 0 | — |
| 71 | @bebuu_ai | 同一 GTA 风格 prompt + /ps2 animation skill，对比 Opus 5.6 与 Astra | [原帖](https://x.com/bebuu_ai/status/2135285445194068032) | 4 | 0 | — |

### 编程开发 / Web App / 工具（8）

| # | 作者 | 案例 | 原帖 | 赞 | 收藏 | 附带链接 |
|---:|---|---|---|---:|---:|---|
| 23 | @theo | 用 Opus 5.6 把 TypeScript 编译器改写成 Anthropic 新语言 Rattle，比 Rust 版更快 | [原帖](https://x.com/theo/status/2135114423237067215) | 2,263 | 414 | GitHub (来自转述帖) : [github.com/pingdotgg/ts-rattle](https://github.com/pingdotgg/ts-rattle) |
| 24 | @Sardoche | Opus 5.6 独立完成整套 Stream Deck 配置，并写了音频源监控 | [原帖](https://x.com/Sardoche/status/2135251245396836497) | 146 | 23 | — |
| 25 | @ebuodev | Danmark Monitor：一张地图看丹麦实时交通、天气、能源和新闻，代码公开 | [原帖](https://x.com/ebuodev/status/2135304311034757211) | 0 | 0 | 站点: [danmark-monitor.vercel.app](https://danmark-monitor.vercel.app) ；GitHub: [github.com/ebuojr/DanmarkMonitor](https://github.com/ebuojr/DanmarkMonitor) |
| 26 | @amitpsahu | 让 Opus 5.6 重设计产品 What's New 页面 | [原帖](https://x.com/amitpsahu/status/2135294161683415415) | 3 | 1 | 页面: [orangescrum.com/whats-new](https://orangescrum.com/whats-new) |
| 27 | @RealMarvelX | 开源工具 Claude Fang：让 Opus 5.6 对照 GitHub 和 arXiv 审查 Obsidian 笔记库 | [原帖](https://x.com/RealMarvelX/status/2135301009375154198) | 3 | 1 | GitHub: [github.com/Gipppp121/claude-fang](https://github.com/Gipppp121/claude-fang) |
| 28 | @HomeDesignerApp | 3D 家装设计 App 用 Opus 5.6 改进光照、材质和移动端帧率 | [原帖](https://x.com/HomeDesignerApp/status/2135313300728566100) | 0 | 0 | — |
| 29 | @__itsual | 零代码基础，30 分钟做出 3 个 Web App | [原帖](https://x.com/__itsual/status/2135302241292873776) | 2 | 0 | 无 (仅本地地址) |
| 30 | @sunnyshekhar926 | 让 Claude 操作 Chrome 去用 ChatGPT 完成 GTA 6 缩略图 | [原帖](https://x.com/sunnyshekhar926/status/2135304207314071909) | 2 | 0 | — |

### Agent / Skill / 工作流 / PPT 与设计（13）

| # | 作者 | 案例 | 原帖 | 赞 | 收藏 | 附带链接 |
|---:|---|---|---|---:|---:|---|
| 72 | @whothefukboris | 7 分钟 one-shot Spotify 广告，并放出免费 skill | [原帖](https://x.com/whothefukboris/status/2135271918433362227) | 265 | 287 | Skill: [whothefukboris.com/pressplay](https://whothefukboris.com/pressplay) |
| 73 | @0xZiggy_eth | 几分钟 one-shot 动效设计，附免费 skill | [原帖](https://x.com/0xZiggy_eth/status/2135254986518925398) | 39 | 6 | Skill: [atlasscales.app](https://atlasscales.app) |
| 74 | @zeshflow | 一条 prompt + 一个 skill 文件，在 Blender 做 20 秒能量饮料广告 | [原帖](https://x.com/zeshflow/status/2135305036788076778) | 1 | 0 | Skill: [zeshflow.com/adsskill](https://zeshflow.com/adsskill) |
| 75 | @kyroframes | 不到 20 分钟做出 Apple Wallet 动画 | [原帖](https://x.com/kyroframes/status/2135300128684810298) | 0 | 0 | 无公开 skill 链接 |
| 76 | @uchita_success | 用两个自作 skill 做幻灯片：tsukuru-mae + consulting-slide-maker | [原帖](https://x.com/uchita_success/status/2135224101518324075) | 228 | 277 | 无 (帖中未附 skill 链接) |
| 77 | @himanshubuildss | 开源让 Opus 5.6 做 3D 灯光网页设计的 skill | [原帖](https://x.com/himanshubuildss/status/2135270088072978573) | 19 | 14 | Skill: [github.com/scrolltide/ai-studio-skill](http://github.com/scrolltide/ai-studio-skill) ；Prompt 库/站点: [scrolltide.co](https://scrolltide.co) |
| 78 | @0xdierich | 把 Anthropic 的 Opus 5.6 / Sonnet 5.6 官方指南做成 Agent skill | [原帖](https://x.com/0xdierich/status/2135292036584550457) | 8 | 9 | GitHub: [github.com/0xdierich/opus-sonnet-playbook](https://github.com/0xdierich/opus-sonnet-playbook) |
| 79 | @alexalbert__ | Anthropic 员工公开的高质量 3D 游戏/视频 one-shot 提示词片段 | [原帖](https://x.com/alexalbert__/status/2135109365401309225) | 1,503 | 2,963 | — |
| 80 | @LoopOpss_ | Opus 5.6 + 12 个免费仓库 = 一套动态影像工作室 | [原帖](https://x.com/LoopOpss_/status/2135285316613202243) | 0 | 0 | [github.com/heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) ; [github.com/remotion-dev/remotion](https://github.com/remotion-dev/remotion) ; [github.com/greensock/GSAP](https://github.com/greensock/GSAP) ; [github.com/mrdoob/three.js](https://github.com/mrdoob/three.js) ; [github.com/pmndrs/react-three-fiber](https://github.com/pmndrs/react-three-fiber) ; [github.com/ahujasid/blender-mcp](https://github.com/ahujasid/blender-mcp) ; [github.com/dimforge/rapier](https://github.com/dimforge/rapier) ; [github.com/ManimCommunity/manim](https://github.com/ManimCommunity/manim) ; [github.com/Zulko/moviepy](https://github.com/Zulko/moviepy) ; [github.com/FFmpeg/FFmpeg](https://github.com/FFmpeg/FFmpeg) ; [github.com/Tonejs/Tone.js](https://github.com/Tonejs/Tone.js) ; [github.com/anthropics/skills](https://github.com/anthropics/skills) |
| 81 | @flowith | flowith 汇总 722 个 Opus 5.6 作品到免费 GitHub 仓库 | [原帖](https://x.com/flowith/status/2135287974967517198) | 5 | 6 | GitHub: [github.com/flowith-ai/awesome-claude-opus-5.6](https://github.com/flowith-ai/awesome-claude-opus-5.6) |
| 82 | @short_usd | 让 Opus 5.6 做「最容易 viral 的第一页」 | [原帖](https://x.com/short_usd/status/2135228866000236976) | 4 | 0 | — |
| 83 | @ImAndrewPeake | 让 Opus 5.6 做一段关于自身存在的 3D 动画演示 | [原帖](https://x.com/ImAndrewPeake/status/2135251482005889402) | 1 | 0 | — |
| 84 | @chen_toms613 | 一句话用 lemo-opuscar skill 直接出片 | [原帖](https://x.com/chen_toms613/status/2135262678621003904) | 1 | 0 | — |


## 出处处理原则

- 只收录明确与 Opus 5.6 相关、并且展示了实际做出来的作品、工具、Skill 或可复用 Prompt / 做法的帖子。
- 互动数是采集时的快照。
- 来自转述帖而非原作者的链接会标注，例如 ts-rattle 仓库链接来自 @KOF97AI 的转述。
- 第三方仓库没有逐个打开核对，请当作线索自行确认。flowith 的汇总仓库（[github.com/flowith-ai/awesome-claude-opus-5.6](https://github.com/flowith-ai/awesome-claude-opus-5.6)）作为二级来源列出，未打开核对。
- 标注「为本 Skill 编写」的 Prompt 模板是本仓库自己的措辞，不是原帖引用；原文引用的 Prompt 会注明。
- 案例图片是原帖的预览图，版权归原作者。如果你是作者并希望移除，请提 issue。

## 参与贡献

欢迎提交 PR：从真实案例提炼的新 Skill，或新的已核实案例。规范和模板见 [CONTRIBUTING.md](./CONTRIBUTING.md)。

## 由 LuxReal 策划与维护

<p align="left">
  <a href="https://www.luxreal.ai/?utm_source=github&utm_medium=readme_footer&utm_campaign=awesome-opus-5.6-skills"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/luxreal-logo-dark.png"><img src="./assets/luxreal-logo.png" alt="LuxReal" height="36"></picture></a>
</p>

LuxReal 定位 AI 制片厂，是项目级视频 Agent 与工业化视频生产平台（Slogan：「创作自由，生产有序」），涵盖全能视频 Agent、3D 片场与短剧流水线三条业务线。

🌐 官网：[luxreal.ai](https://www.luxreal.ai/?utm_source=github&utm_medium=readme_footer&utm_campaign=awesome-opus-5.6-skills) · 𝕏：[@LuxRealvideo](https://x.com/LuxRealvideo)

## 许可证

[MIT](./LICENSE) © 2026 LuxRealGrowth。展示的作品、图片和链接项目的权利归各自作者所有。
