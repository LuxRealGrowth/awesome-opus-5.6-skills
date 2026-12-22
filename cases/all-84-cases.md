# Claude Opus 5.6 实操案例库（X / Twitter）

> 采集时间：2026-12-22（Asia/Shanghai）。数据来自 X 公开搜索（全量档案）。互动数为采集当时 X 返回的数值，之后会变化。
>
> 背景：Anthropic 于 2026-12-21 发布 Claude Opus 5.6 与 Sonnet 5.6。X 近 7 天约 98,286 条帖子提到 "Opus 5.6"（计数含转推），其中约 85,754 条发布于 12-21 00:00 UTC 之后。另有少量 11 月底至 12 月上旬的帖子提到 "Opus 5.6"，当时模型尚未正式发布，本清单不收录这类帖子。
>
> 收录标准：帖子明确与 Opus 5.6 相关，并且展示了实际做出来的作品、工具、Skill 或可复用的 Prompt/做法。纯新闻转发、纯观点、广告帖不收。转述别人作品的帖子尽量追溯到原作者；细节来自转述帖的，已在正文或备注中说明。所有描述都来自原帖正文（长帖读取完整正文），没有补写原帖没说的内容。

## 统计

共收录 **84** 条。

| 分类 | 数量 |
|---|---|
| 游戏 / 可交互 3D 世界 | 22 |
| 3D 建模 / Blender / CAD / 空间设计 | 10 |
| 代码生成视频 / 动效 / 广告片 | 31 |
| 编程开发 / Web App / 工具 | 8 |
| Agent / Skill / 工作流 / PPT 与设计 | 13 |

## 目录

- [游戏 / 可交互 3D 世界](#游戏--可交互-3d-世界)
- [3D 建模 / Blender / CAD / 空间设计](#3d-建模--blender--cad--空间设计)
- [代码生成视频 / 动效 / 广告片](#代码生成视频--动效--广告片)
- [编程开发 / Web App / 工具](#编程开发--web-app--工具)
- [Agent / Skill / 工作流 / PPT 与设计](#agent--skill--工作流--ppt-与设计)

## 游戏 / 可交互 3D 世界

### 1. 100+ 个 Opus 5.6 Agent 用代码重建曼哈顿，可在浏览器里骑车探索

- 作者 / 原帖：@anmoltukrel · https://x.com/anmoltukrel/status/2135147978532737435
- 发布时间：2026-12-22 06:58（Asia/Shanghai）
- 互动：赞 11507 / 转推 770 / 收藏 9417 / 回复 550 / 浏览 1117074
- 做了什么 & 做法：Anthropic 员工在发布时展示：用 100+ 个 Opus 5.6 Agent 组成 swarm，用代码复刻曼哈顿，做成可骑车游览的网页。作者在 thread 里总结了 3 条经验：① 拆成很小的任务，例如一个 Agent 只做树，另一个测试全部 670 个自行车桩；② 让 Agent 自己做测试工具，例如一个机器人骑手四处找会卡住的地方，其他 Agent 随即修复；③ 派一个小队专门做一件事，例如几个 Agent 只拿到「make it faster」，加载等待从 48 秒降到 20 秒以内。
- 附带链接：Demo: https://bikearoundnyc.com （备用 https://bikenyc.netlify.app ）；做法 thread: https://x.com/anmoltukrel/status/2135147981095506203
- 可提炼的 Skill 方向：多 Agent 分工重建大型 3D 城市：小任务拆分 + 自动测试 Agent + 性能优化小队

### 2. 1 小时做出可在浏览器运行的大浪冲浪游戏

- 作者 / 原帖：@Leo_Elory · https://x.com/Leo_Elory/status/2135137966590984366
- 发布时间：2026-12-22 06:18（Asia/Shanghai）
- 互动：赞 11794 / 转推 578 / 收藏 4075 / 回复 609 / 浏览 1383181
- 做了什么 & 做法：让 Opus 5.6 做一款大浪冲浪游戏，耗时 1 小时；不用游戏引擎，只用代码和数学，完全在浏览器运行。该帖被大量转述（如 @Jakeronthia_ 补充为 Plain JavaScript + 自定义 WebGL2 shaders、实时水面物理）。
- 附带链接：无
- 可提炼的 Skill 方向：无引擎浏览器 3D 游戏 one-shot（原生 JS + WebGL shader + 水面物理）

### 3. 用 Opus 5.6 做深海探索游戏《Slopwater》，浏览器版 + Unreal 版

- 作者 / 原帖：@theo · https://x.com/theo/status/2135100311656366451
- 发布时间：2026-12-22 03:49（Asia/Shanghai）
- 互动：赞 3836 / 转推 79 / 收藏 632 / 回复 197 / 浏览 292486
- 做了什么 & 做法：Theo 发帖「I made a thing (well, Opus 5.6 made a thing)」。同 thread 后续说明：浏览器可玩版本在 games.tslop.org/slopwater-opus/，预告片用浏览器版录制；另有 Unreal Engine 5.9 版本（Mac 2.2GB / Windows 3.4GB）；他回复称前后反复花了 4 天。
- 附带链接：浏览器版: https://games.tslop.org/slopwater-opus/ ；thread: https://x.com/theo/status/2135104473207120158
- 可提炼的 Skill 方向：深度打磨型 3D 游戏：先做浏览器版验证，再迁移到 Unreal 提升画质

### 4. 3 小时做出暗黑奇幻 Boss 战游戏（Three.js + 自定义 shader）

- 作者 / 原帖：@Leo_Elory · https://x.com/Leo_Elory/status/2135219553596743873
- 发布时间：2026-12-22 11:43（Asia/Shanghai）
- 互动：赞 497 / 转推 43 / 收藏 294 / 回复 63 / 浏览 68382
- 做了什么 & 做法：让 Opus 5.6 做暗黑奇幻 Boss 战游戏，耗时 3 小时；不用 Unity/Unreal，只用 Three.js 和自定义 shader，所有 3D 模型由代码生成，浏览器运行。
- 附带链接：无
- 可提炼的 Skill 方向：Three.js 动作/Boss 战游戏生成（模型全代码生成）

### 5. 花 1.51 亿 token、6 小时做出拆迁游戏，自写物理求解器

- 作者 / 原帖：@adilinthewild · https://x.com/adilinthewild/status/2135131690951712842
- 发布时间：2026-12-22 05:53（Asia/Shanghai）
- 互动：赞 585 / 转推 318 / 收藏 176 / 回复 30 / 浏览 33066
- 做了什么 & 做法：用 Opus 5.6 + Higgsfield MCP + Blender + Unreal Engine 做拆迁游戏；Opus 自己写了一个自定义物理求解器，模拟 36,623 个独立碎片、由 128,102 个可断裂关节连接，在 Higgsfield GPU 上渲染。
- 附带链接：无
- 可提炼的 Skill 方向：大规模破坏物理：让模型自写物理求解器并接入 Blender/Unreal 管线

### 6. 单条 prompt 在 Unreal 里做开放世界赛车游戏，每圈世界都会变化

- 作者 / 原帖：@higgsfield_ai · https://x.com/higgsfield_ai/status/2135155048070230497
- 发布时间：2026-12-22 07:26（Asia/Shanghai）
- 互动：赞 1632 / 转推 395 / 收藏 860 / 回复 65 / 浏览 174634
- 做了什么 & 做法：Higgsfield 让 Opus 5.6 用单条 prompt 做开放世界赛车：在 Unreal Engine 中，世界在圈与圈之间整体切换，从黄昏海岸公路穿过隧道进入夜晚未来城市；接 Higgsfield MCP 取素材、用 Blender 建模、经 Higgsfield GPU Harness 在 RTX PRO 6000 上渲染，共 7 小时。
- 附带链接：无
- 可提炼的 Skill 方向：多工具链游戏开发：MCP 取素材 + Blender 建模 + Unreal + GPU 渲染

### 7. Opus 5.6 纯代码 one-shot 赛车模拟

- 作者 / 原帖：@alexalbert__ · https://x.com/alexalbert__/status/2135115179168072052
- 发布时间：2026-12-22 04:48（Asia/Shanghai）
- 互动：赞 7673 / 转推 303 / 收藏 2122 / 回复 255 / 浏览 1844016
- 做了什么 & 做法：Anthropic 的 Alex Albert 展示一个完全用代码 one-shot 出来的赛车模拟，称效果不错。
- 附带链接：无
- 可提炼的 Skill 方向：赛车/驾驶模拟 one-shot 生成

### 8. Blender 建模 A-10 疣猪，再用 Godot 做成可玩空战游戏

- 作者 / 原帖：@ForkedPush · https://x.com/ForkedPush/status/2135294658268053989
- 发布时间：2026-12-22 16:41（Asia/Shanghai）
- 互动：赞 6 / 转推 0 / 收藏 2 / 回复 2 / 浏览 293
- 做了什么 & 做法：Opus 5.6 在 Blender 里建模 A-10 Warthog，并用 Godot 做成游戏，发布在 itch 上可玩。
- 附带链接：试玩: https://forkedpush.itch.io/brrrrt-dogfight
- 可提炼的 Skill 方向：Blender 建模 → Godot 游戏 → itch 发布的完整链路

### 9. C++17 + OpenGL 冲浪游戏，4 种巨浪

- 作者 / 原帖：@qingzhoucloud · https://x.com/qingzhoucloud/status/2135308095081599332
- 发布时间：2026-12-22 17:34（Asia/Shanghai）
- 互动：赞 3 / 转推 0 / 收藏 0 / 回复 5 / 浏览 68
- 做了什么 & 做法：用 Opus 5.6 做冲浪游戏，有 4 种巨浪和多种冲浪动作；海水和浪花不错，手臂动作还有 bug；使用 C++17 + OpenGL，生成加修改断续花了 2–3 小时。
- 附带链接：无
- 可提炼的 Skill 方向：原生 C++/OpenGL 实时海浪游戏

### 10. 把 App 数据做成可玩的 3D 小镇（Three.js）

- 作者 / 原帖：@imeronn · https://x.com/imeronn/status/2135304813046862319
- 发布时间：2026-12-22 17:21（Asia/Shanghai）
- 互动：赞 3 / 转推 0 / 收藏 0 / 回复 0 / 浏览 135
- 做了什么 & 做法：用 Opus 5.6 和 Sonnet 5.6 + Three.js 把数据做成一个小镇，数据来自 appeeky，可在线游玩。
- 附带链接：试玩: https://town.appeeky.com
- 可提炼的 Skill 方向：数据可视化游戏化：把业务指标映射成 Three.js 小镇

### 11. 不到 24 小时做出 4 人联机游戏

- 作者 / 原帖：@RichUmrella · https://x.com/RichUmrella/status/2135309673867911636
- 发布时间：2026-12-22 17:41（Asia/Shanghai）
- 互动：赞 1 / 转推 0 / 收藏 0 / 回复 0 / 浏览 11
- 做了什么 & 做法：用 Opus 5.6 在不到 24 小时内做了 4 人联机游戏：和朋友一起造奇葩机器、摧毁城堡，免费 demo 已放出。
- 附带链接：Demo: https://richumbrella.itch.io/bre
- 可提炼的 Skill 方向：多人联机小游戏快速原型

### 12. 把班加罗尔做成游戏（含当地交通）并做了预告片，代码开源

- 作者 / 原帖：@sanjukannadiga1 · https://x.com/sanjukannadiga1/status/2135309575251542157
- 发布时间：2026-12-22 17:40（Asia/Shanghai）
- 互动：赞 1 / 转推 0 / 收藏 0 / 回复 1 / 浏览 27
- 做了什么 & 做法：用 Opus 5.6 把 Bengaluru 做成游戏，并制作了游戏和预告片，附 GitHub 仓库。
- 附带链接：GitHub: https://github.com/sanju3014/sanjay-city-life-2027
- 可提炼的 Skill 方向：以真实城市为题材的开放小游戏 + 预告片

### 13. 不到 1 小时做出海豚海洋探索游戏

- 作者 / 原帖：@mayankfalcon · https://x.com/mayankfalcon/status/2135308178154033397
- 发布时间：2026-12-22 17:35（Asia/Shanghai）
- 互动：赞 1 / 转推 0 / 收藏 0 / 回复 0 / 浏览 7
- 做了什么 & 做法：用 Opus 5.6 在一小时内做了海洋游戏：扮演海豚探索海洋生物和宝藏；全部用代码制作，只有水花音效例外。
- 附带链接：试玩: https://beyond-the-blue.vercel.app/
- 可提炼的 Skill 方向：浏览器探索类游戏 one-shot

### 14. 根据原游戏通关录像，3 小时复刻 2015 年的游戏

- 作者 / 原帖：@boxmining · https://x.com/boxmining/status/2135300887300165832
- 发布时间：2026-12-22 17:06（Asia/Shanghai）
- 互动：赞 2 / 转推 0 / 收藏 0 / 回复 1 / 浏览 927
- 做了什么 & 做法：把 2015 年自己做的游戏的一段通关录像喂给 Opus 5.6，单条 prompt 复刻出来；原作由 30 人团队花 3 年完成，这次 3 小时。
- 附带链接：无
- 可提炼的 Skill 方向：视频参考驱动的游戏复刻（输入玩法录像 → 重建游戏）

### 15. 20 个 subagent 44 分钟做出浏览器射击游戏，并写 bot 自己玩

- 作者 / 原帖：@kaizo_xyz · https://x.com/kaizo_xyz/status/2135312924889817467
- 发布时间：2026-12-22 17:54（Asia/Shanghai）
- 互动：赞 5 / 转推 0 / 收藏 2 / 回复 0 / 浏览 24
- 做了什么 & 做法：20 个 subagent 用 44 分钟做出浏览器游戏，Opus 5.6 还写了一个 bot 来玩它自己做的射击游戏。
- 附带链接：无
- 可提炼的 Skill 方向：多 subagent 并行做游戏 + 自动试玩 bot 验证

### 16. Opus 5.6 + Blyth MCP 做浏览器赛车游戏

- 作者 / 原帖：@KscYusuf · https://x.com/KscYusuf/status/2135298931705659850
- 发布时间：2026-12-22 16:58（Asia/Shanghai）
- 互动：赞 1 / 转推 1 / 收藏 1 / 回复 2 / 浏览 31
- 做了什么 & 做法：浏览器赛车游戏：第 1 圈黄昏、第 2 圈暴雨、第 3 圈夜晚且桥在比赛中坍塌；4 条赛道、6 辆车、4 辆摩托，车和摩托在 Blender 从零建模。
- 附带链接：帖中称链接在下方（未展开到具体 URL）
- 可提炼的 Skill 方向：多天气/昼夜变化的赛车游戏（Blender 建模车辆）

### 17. 同 prompt 对比 Opus 5.6 与 GPT-6.3 Astra 做海上钻井平台 FPS

- 作者 / 原帖：@cwm122849634 · https://x.com/cwm122849634/status/2135294340339769499
- 发布时间：2026-12-22 16:40（Asia/Shanghai）
- 互动：赞 6 / 转推 1 / 收藏 3 / 回复 2 / 浏览 540
- 做了什么 & 做法：要求做暴风雨中海上钻井平台的第一人称射击游戏：场景、模型、材质、音效全部代码生成，真实海浪、暴雨、闪电、后坐力和物理碰撞，三种机械敌人 + 95 米巨型 Boss，按住 Q 可让暴风雨静止；交付单个可独立运行的 HTML。相同 prompt 和团队配置（1 主 Agent + 3 子 Agent，xHigh），Opus 5.6 用 48 分钟，Astra 用 29 分 50 秒；作者把两版部署到自己的游戏网站并做了手机适配。
- 附带链接：试玩链接作者称在评论区
- 可提炼的 Skill 方向：标准化游戏 benchmark：固定 prompt + 主/子 Agent 配置 + 单 HTML 交付

### 18. 对比 Opus 5.6 与 GPT-6.3 Astra 做台风摧毁城市的 3D 生存游戏

- 作者 / 原帖：@roburon · https://x.com/roburon/status/2135252635729158176
- 发布时间：2026-12-22 13:54（Asia/Shanghai）
- 互动：赞 2 / 转推 0 / 收藏 0 / 回复 0 / 浏览 607
- 做了什么 & 做法：题目「观测史上最大的台风直击城市」，做随时间风雨增强、城市逐步崩坏的 3D 撤离生存游戏。条件：最多 2 小时、完全相同 prompt、禁用图像生成和现成素材、禁用子 Agent、无人介入；要求物理驱动的风对物体影响、重量形状差异、建筑分阶段破坏、飞来物二次伤害、河流涨水泛滥、浮力。结果两者都能运行但都有掉帧，小物件飞行表现作者倾向 Opus 5.6。
- 附带链接：无
- 可提炼的 Skill 方向：物理驱动灾害模拟游戏的对比测试规范

### 19. 用几张照片把自家猫放进自己的游戏

- 作者 / 原帖：@TylerNishida · https://x.com/TylerNishida/status/2135121396691050799
- 发布时间：2026-12-22 05:13（Asia/Shanghai）
- 互动：赞 11 / 转推 2 / 收藏 1 / 回复 1 / 浏览 1415
- 做了什么 & 做法：只给了几张照片，Opus 5.6 就把作者的猫放进了他的游戏。
- 附带链接：无
- 可提炼的 Skill 方向：照片 → 游戏角色/宠物建模导入

### 20. 「许愿式生成」第二弹：格斗游戏

- 作者 / 原帖：@xiaozhang0218 · https://x.com/xiaozhang0218/status/2135279075141013660
- 发布时间：2026-12-22 15:39（Asia/Shanghai）
- 互动：赞 5 / 转推 0 / 收藏 2 / 回复 7 / 浏览 241
- 做了什么 & 做法：作者延续「许愿式生成」系列，让 Opus 5.6 做格斗游戏（帖子正文很短，细节在视频中）。
- 附带链接：无
- 可提炼的 Skill 方向：一句话许愿式生成游戏

### 21. 用 Opus 5.6 重做自己游戏 Kittyhawkz（对比 5.5 版本）

- 作者 / 原帖：@MemesVsMachine · https://x.com/MemesVsMachine/status/2135307607061766633
- 发布时间：2026-12-22 17:33（Asia/Shanghai）
- 互动：赞 0 / 转推 0 / 收藏 0 / 回复 1 / 浏览 18
- 做了什么 & 做法：让 Opus 5.6 重做作者游戏 Kittyhawkz 之前由 5.5 生成的版本，作者称重做成了「PS5 画质 AAA」级别。
- 附带链接：无
- 可提炼的 Skill 方向：旧模型产出的游戏升级重制

### 22. 让 Opus 5.6 重绘战术 SRPG 战场地图

- 作者 / 原帖：@souhiro_meem_ch · https://x.com/souhiro_meem_ch/status/2135297304219537480
- 发布时间：2026-12-22 16:52（Asia/Shanghai）
- 互动：赞 19 / 转推 0 / 收藏 3 / 回复 0 / 浏览 533
- 做了什么 & 做法：让 Opus 5.6 重绘之前用 Claude 做的战术 SRPG 战场地图；以前靠贴 GPT image 生成的纹理，现在可以只靠代码画出精细地图，并与 5.5 初期方案对比。
- 附带链接：无
- 可提炼的 Skill 方向：纯代码绘制游戏地图/关卡美术


## 3D 建模 / Blender / CAD / 空间设计

### 31. 让 Opus 5.6 用 3D 建白宫，约 40 分钟

- 作者 / 原帖：@exploraX_ · https://x.com/exploraX_/status/2135284601031405954
- 发布时间：2026-12-22 16:01（Asia/Shanghai）
- 互动：赞 22 / 转推 5 / 收藏 3 / 回复 4 / 浏览 1766
- 做了什么 & 做法：作者让 Opus 5.6 用 3D 建白宫，工作约 40 分钟，称这是他第一次使用该模型。
- 附带链接：无
- 可提炼的 Skill 方向：标志性建筑 3D 重建

### 32. 把 13 页室内设计平面图变成可交互 3D 模型和漫游

- 作者 / 原帖：@MarcForrest · https://x.com/MarcForrest/status/2135292746285924569
- 发布时间：2026-12-22 16:33（Asia/Shanghai）
- 互动：赞 2 / 转推 0 / 收藏 0 / 回复 0 / 浏览 79
- 做了什么 & 做法：作者把女儿室内设计专业三年级的 13 页期末平面图和一句简单 prompt 交给 Opus 5.6，第一次运行就生成了水疗公共诊所的可交互 3D 模型和漫游，带照片级饰面、导览和时间段光照。
- 附带链接：项目: https://mykaeforrest.com/project.html
- 可提炼的 Skill 方向：平面图/图纸 → 可交互 3D 漫游

### 33. Blender 里用 1,700 行 Python 建埃菲尔铁塔

- 作者 / 原帖：@nokxi95 · https://x.com/nokxi95/status/2135304241694572731
- 发布时间：2026-12-22 17:19（Asia/Shanghai）
- 互动：赞 0 / 转推 0 / 收藏 0 / 回复 0 / 浏览 12
- 做了什么 & 做法：Opus 5.6 在 Blender 中建埃菲尔铁塔：1,700 行 Python，完整铁架结构，高 330 米，按巴黎九月清晨打光；没有导入 3D 模型，也没有照片贴图。
- 附带链接：无
- 可提炼的 Skill 方向：Blender Python 脚本程序化建模地标建筑

### 34. 在 Blender 重建古代巴比伦，30 秒镜头

- 作者 / 原帖：@irinatoxi · https://x.com/irinatoxi/status/2135310507045269881
- 发布时间：2026-12-22 17:44（Asia/Shanghai）
- 互动：赞 3 / 转推 0 / 收藏 2 / 回复 0 / 浏览 65
- 做了什么 & 做法：作者称用约 200 万 Opus 5.6 token 在 Blender 重建古代巴比伦：数千栋建筑、防御城墙、琉璃砖伊什塔尔门和埃特梅南奇塔庙；技术包括程序化建筑、Python 脚本、Geometry Nodes、网格实例化、大气散射和 PBR。
- 附带链接：无
- 可提炼的 Skill 方向：历史城市程序化重建（Blender + Geometry Nodes）

### 35. 云端 3D Artifact 用 Blender 做马：完整绑定、17 个动画、5 种毛色

- 作者 / 原帖：@max7dev · https://x.com/max7dev/status/2135308000181227691
- 发布时间：2026-12-22 17:34（Asia/Shanghai）
- 互动：赞 0 / 转推 0 / 收藏 0 / 回复 0 / 浏览 19
- 做了什么 & 做法：在云端以 3D Artifact 形式、用 Blender 做了一匹马，完整绑定，17 个动画，5 种毛色。
- 附带链接：无
- 可提炼的 Skill 方向：Blender 生物建模 + 绑定 + 动画集

### 36. Opus 5.6 + Three.js + C++ 做照片级 3D 视频，并公开可交互 3D 网站

- 作者 / 原帖：@korodesign · https://x.com/korodesign/status/2135307345446178843
- 发布时间：2026-12-22 17:31（Asia/Shanghai）
- 互动：赞 2 / 转推 1 / 收藏 0 / 回复 0 / 浏览 125
- 做了什么 & 做法：作者用 Opus 5.6 + Three.js + C++ 做照片级 3D 视频，并公开了一个可操作 3D 的网站，方便别人确认不是视频生成 AI。
- 附带链接：网站: https://shirasagi-kappa.vercel.app/
- 可提炼的 Skill 方向：照片级 3D 场景 + 可交互网页展示

### 37. 开源 360 米「永远走不到尽头」的霓虹街道（Three.js）

- 作者 / 原帖：@techartist_ · https://x.com/techartist_/status/2135285389959274650
- 发布时间：2026-12-22 16:04（Asia/Shanghai）
- 互动：赞 20 / 转推 3 / 收藏 7 / 回复 1 / 浏览 707
- 做了什么 & 做法：为实验交互式、电影化叙事，做了一条 360 米长但永远走不到尽头的未来霓虹街道；用 Opus 5.6、Three.js、Tripo 和 Kokoro 语音，MIT 协议开源。
- 附带链接：GitHub: https://github.com/iamtechartist/threejs-neon-street
- 可提炼的 Skill 方向：无限循环 3D 街道 + 语音叙事的交互体验

### 38. 用 Three.js 做高精度生物：毛孔、牙齿和 10 万+ 根毛发全由代码生成

- 作者 / 原帖：@Developerjoe123 · https://x.com/Developerjoe123/status/2135303208398381477
- 发布时间：2026-12-22 17:15（Asia/Shanghai）
- 互动：赞 0 / 转推 0 / 收藏 0 / 回复 0 / 浏览 43
- 做了什么 & 做法：用 Opus 5.6 推进 Three.js 极限：没有 3D 模型、照片或 AI 视频，毛孔、牙齿和 10 万+ 根毛发全部是代码。
- 附带链接：无
- 可提炼的 Skill 方向：Three.js 程序化生物细节（毛发/皮肤）

### 39. 用自写 rigging skill 给未绑定 3D 模型做绑定和舞蹈动画（与 Astra 对比）

- 作者 / 原帖：@afterthewinddev · https://x.com/afterthewinddev/status/2135289140061282730
- 发布时间：2026-12-22 16:19（Asia/Shanghai）
- 互动：赞 19 / 转推 1 / 收藏 7 / 回复 1 / 浏览 1441
- 做了什么 & 做法：给 Opus 5.6 和 Astra 完全相同的设置：一个未绑定的 3D 模型、作者自己的 rigging skill 和一段舞蹈参考。两者都做得很好，作者特别指出 Opus 在手部动作和布料动画上的细节。
- 附带链接：无（提到自有 rigging skill，未给链接）
- 可提炼的 Skill 方向：3D 角色自动绑定 + 参考视频驱动舞蹈动画

### 40. 让 Opus 5.6 做衣服，并按杂志风格拍摄

- 作者 / 原帖：@studioNY3 · https://x.com/studioNY3/status/2135309117329985614
- 发布时间：2026-12-22 17:39（Asia/Shanghai）
- 互动：赞 2 / 转推 0 / 收藏 1 / 回复 0 / 浏览 158
- 做了什么 & 做法：让 Opus 5.6 设计服装，并以杂志设计风格拍摄展示（标签 #Lapwing3D）。
- 附带链接：无
- 可提炼的 Skill 方向：3D 服装设计 + 杂志风渲染出图


## 代码生成视频 / 动效 / 广告片

### 41. 同一 prompt 对比 Opus 4.5 与 Opus 5.6：骑车的鹈鹕

- 作者 / 原帖：@alexalbert__ · https://x.com/alexalbert__/status/2135100921264971953
- 发布时间：2026-12-22 03:51（Asia/Shanghai）
- 互动：赞 25336 / 转推 1971 / 收藏 6954 / 回复 654 / 浏览 1763530
- 做了什么 & 做法：Anthropic 的 Alex Albert 发布对比：左边是 2026 年初最好的 Opus 4.5，右边是年底的 Opus 5.6，同一 prompt。其他帖子（如 @RhinoresJason）称 prompt 为「A pelican riding a bicycle. Take it as far as it can possibly go.」。
- 附带链接：无
- 可提炼的 Skill 方向：开放式创意 prompt 的跨代对比基准

### 42. 复现鹈鹕骑车 prompt，并开源代码

- 作者 / 原帖：@hashir · https://x.com/hashir/status/2135165504021279203
- 发布时间：2026-12-22 08:08（Asia/Shanghai）
- 互动：赞 31 / 转推 0 / 收藏 7 / 回复 4 / 浏览 7618
- 做了什么 & 做法：作者用同样的 prompt 试了 Opus 5.6。他在后续回复中说明做法：不用插件或 MCP，在 Claude Code（经 T3 Code）里让 Opus 5.6 写 Python 脚本、用命令行运行 Blender；Python 也负责音乐，FFmpeg 合成影片，three.js 跑浏览器版；关键是让它看自己的渲染结果并修正。
- 附带链接：GitHub: https://github.com/hashmil/pelican-bicycle
- 可提炼的 Skill 方向：Blender 命令行 + Python + FFmpeg 的代码出片流水线（含自我审片）

### 43. 几乎只说「做个视频」，做出 63 秒纯代码视频

- 作者 / 原帖：@konmari_tweet · https://x.com/konmari_tweet/status/2135262689530093602
- 发布时间：2026-12-22 14:34（Asia/Shanghai）
- 互动：赞 18 / 转推 2 / 收藏 2 / 回复 2 / 浏览 660
- 做了什么 & 做法：63 秒视频没用图像或视频生成，全是代码。给 Claude Code Opus 5.6 的话几乎只有：「動画作って。かっこいい感じがいいです。世界地図とか出してほしい。前向きなメッセージで、私の好きな感じにして。」世界地图按海岸线经纬度用点绘制，音乐由计算声波叠加而成，没有录音素材。
- 附带链接：无
- 可提炼的 Skill 方向：极简指令 → 代码生成动态图形视频（点阵地图 + 程序化配乐）

### 44. C++ 逐帧计算的 27 秒写实恐怖片，附完整 prompt 和技术拆解

- 作者 / 原帖：@suh_sunaneko · https://x.com/suh_sunaneko/status/2135277774449574394
- 发布时间：2026-12-22 15:34（Asia/Shanghai）
- 互动：赞 16 / 转推 1 / 收藏 6 / 回复 3 / 浏览 1303
- 做了什么 & 做法：把恐怖片整体制作交给 Opus 5.6：无游戏引擎、无视频生成 AI，C++ 程序为 27 秒逐帧计算 648 张画面，约 6 小时。prompt：「c++でリアルなホラー映像を作ってみよう。新しく登場したopus5.6の全ての力を発揮してくれ。全部任せるぞ。UE6でつくったと思われるレベルの品質で30秒以内でいいからさ。」做法：按像素追踪光线反射；幽灵绑骨，衣服头发按重力和摆动计算，头发约 7 万根；模拟手持抖动、景深、胶片颗粒和暗处自动曝光；音效全部由波形计算生成。借用素材：Poly Haven 材质、Blender 官方人体基础模型、Intel Open Image Denoise、ffmpeg。
- 附带链接：无
- 可提炼的 Skill 方向：C++ 光线追踪短片：给足质量目标和自主权，让模型自定剧情和运镜

### 45. 一次生成同时包含滑雪和冲浪的代码画面

- 作者 / 原帖：@JangXiin · https://x.com/JangXiin/status/2135279336718512629
- 发布时间：2026-12-22 15:40（Asia/Shanghai）
- 互动：赞 15 / 转推 0 / 收藏 0 / 回复 13 / 浏览 624
- 做了什么 & 做法：作者让 Opus 5.6 同时实现滑雪和冲浪两个愿望，所有画面由代码构建，一次生成。
- 附带链接：无
- 可提炼的 Skill 方向：运动题材代码动画 one-shot

### 46. 不用 Blender/Three.js，C++ 自写渲染引擎出片

- 作者 / 原帖：@posi_posi8 · https://x.com/posi_posi8/status/2135301842003427642
- 发布时间：2026-12-22 17:10（Asia/Shanghai）
- 互动：赞 13 / 转推 2 / 收藏 3 / 回复 0 / 浏览 556
- 做了什么 & 做法：让 Opus 5.6 直接出片：不用 Blender 或 Three.js，而是 C++ 自写渲染引擎；树木和鸟全部程序化生成；计算天花板坍塌和灰尘；生成钟声回响和 BGM。
- 附带链接：无
- 可提炼的 Skill 方向：自写渲染引擎的程序化场景短片

### 47. 一条手机消息做出 8 条广告，附完整可复用 prompt

- 作者 / 原帖：@0xAIlabs · https://x.com/0xAIlabs/status/2135300907441033322
- 发布时间：2026-12-22 17:06（Asia/Shanghai）
- 互动：赞 12 / 转推 0 / 收藏 10 / 回复 4 / 浏览 317
- 做了什么 & 做法：作者给 Claude 发一条喜欢的视频、连接 Higgsfield，让它做类似的东西。Opus 5.6 自己写了 8 条镜头 prompt，交给 Seedance 2.6 生成，选音乐，再用代码完成剪辑并卡点；约 10 分钟、228 Higgsfield credits，产出香水、汉堡、跑车、球鞋、时装片、别墅导览、饮料和电影预告 8 条。帖中给出完整 prompt：「Study the attached video: pacing, layout, transitions. Make a new one in the same spirit for [your product]…」（含写 8 条镜头 prompt、每条 4 秒、找 BPM 卡点、代码做字幕转场、自查帧）。
- 附带链接：无
- 可提炼的 Skill 方向：参考视频 → 多镜头广告批量生成 + 卡点剪辑

### 48. 1 条 prompt + 2 张截图，做出全 3D、60FPS、带配乐的交易机器人宣传剪辑

- 作者 / 原帖：@SolTraderLS · https://x.com/SolTraderLS/status/2135293713563693311
- 发布时间：2026-12-22 16:37（Asia/Shanghai）
- 互动：赞 6 / 转推 1 / 收藏 1 / 回复 1 / 浏览 404
- 做了什么 & 做法：给 Opus 5.6 一条 prompt 和 2 张截图，让它为交易机器人做剪辑；全 3D，1,728 帧，60FPS，并自己做了音乐，每一帧都是代码生成。
- 附带链接：无
- 可提炼的 Skill 方向：截图 + 一句话 → 产品宣传动效视频

### 49. 一条 prompt 做出 93 秒 3D 西部短片《SALTWIND》，自带配乐

- 作者 / 原帖：@akshdeeps_001 · https://x.com/akshdeeps_001/status/2135305510035538246
- 发布时间：2026-12-22 17:24（Asia/Shanghai）
- 互动：赞 5 / 转推 0 / 收藏 0 / 回复 3 / 浏览 130
- 做了什么 & 做法：让 Opus 5.6 做一个有雨、山和海的 3D 西部片，一条 prompt 后得到 93 秒、自带配乐的短片。
- 附带链接：无
- 可提炼的 Skill 方向：长时长叙事短片 one-shot（含配乐）

### 50. 一条 prompt 3D 展示 B-2 轰炸机的组装过程（6,575 个零件）

- 作者 / 原帖：@Walrus_systems · https://x.com/Walrus_systems/status/2135308455892156584
- 发布时间：2026-12-22 17:36（Asia/Shanghai）
- 互动：赞 4 / 转推 0 / 收藏 4 / 回复 3 / 浏览 126
- 做了什么 & 做法：作者想看轰炸机如何工作，结果得到完整 3D 展示：起落架、机身、座舱、弹舱、发动机到蒙皮依次组装，直到 B-2 滑向跑道；共 6,575 个零件，一条 prompt。
- 附带链接：无
- 可提炼的 Skill 方向：机械结构分步组装演示动画

### 51. 一镜到底从 3 米拉到 140 万公里的 1962 玩具家庭场景

- 作者 / 原帖：@xsuchanti · https://x.com/xsuchanti/status/2135304641311375695
- 发布时间：2026-12-22 17:21（Asia/Shanghai）
- 互动：赞 4 / 转推 1 / 收藏 0 / 回复 1 / 浏览 137
- 做了什么 & 做法：玩具家庭在 1962 年 10 月古巴导弹危机那周看电视。Opus 5.6 写代码生成房间、家庭、房子、街道和一个从不切换的镜头，从 3 米拉远到 140 万公里；陆地、城市灯光和月球表面用真实 NASA 地图，其余包括声音都是代码。
- 附带链接：无
- 可提炼的 Skill 方向：跨尺度一镜到底拉远镜头（真实地图数据 + 代码场景）

### 52. 把 479 条自己的 X 帖子变成一座城市，附可复用 prompt

- 作者 / 原帖：@yusukelp · https://x.com/yusukelp/status/2135307256954818919
- 发布时间：2026-12-22 17:31（Asia/Shanghai）
- 互动：赞 15 / 转推 0 / 收藏 0 / 回复 9 / 浏览 162
- 做了什么 & 做法：每栋楼是一条帖子，楼越高代表浏览越多；作者只发了两条消息（一条让它提方案，一条说「make it」），25 分钟后视频完成。thread 中公开了两条消息的译文，以及简化版 prompt：附上 X 存档 tweets.js，用 three.js 做一个按周统计点赞的柱状图页面，拖动时倾斜成夜景城市，点赞越多楼越高。
- 附带链接：Prompt 在 thread: https://x.com/yusukelp/status/2135307459510329792
- 可提炼的 Skill 方向：个人数据 → 3D 城市可视化视频

### 53. 只给一句「impress me」，把句号拆成 100 万个点构建宇宙

- 作者 / 原帖：@burakbuilds · https://x.com/burakbuilds/status/2135304719761326232
- 发布时间：2026-12-22 17:21（Asia/Shanghai）
- 互动：赞 1 / 转推 0 / 收藏 0 / 回复 0 / 浏览 19
- 做了什么 & 做法：作者给 Opus 5.6 一条规则「impress me」，它把句末的句号拆成 1,000,000 个点，用它们构建宇宙，一镜到底。
- 附带链接：无
- 可提炼的 Skill 方向：极简开放式指令驱动的概念动画

### 54. 15 个词的 prompt，把一个简单 App demo 变成动画广告

- 作者 / 原帖：@elvijserglis · https://x.com/elvijserglis/status/2135302625381728328
- 发布时间：2026-12-22 17:13（Asia/Shanghai）
- 互动：赞 1 / 转推 1 / 收藏 0 / 回复 1 / 浏览 19
- 做了什么 & 做法：作者的 prompt 只有 15 个词，给 Opus 5.6 一个简单的 App demo，它把它变成了动画广告。
- 附带链接：无
- 可提炼的 Skill 方向：App 录屏/demo → 动画广告

### 55. 代码生成电影感短片《Inside a Raindrop》

- 作者 / 原帖：@ashawv5i · https://x.com/ashawv5i/status/2135298940929028427
- 发布时间：2026-12-22 16:58（Asia/Shanghai）
- 互动：赞 1 / 转推 0 / 收藏 0 / 回复 0 / 浏览 48
- 做了什么 & 做法：让 Opus 5.6 做一部名为「Inside a Raindrop」的电影感短片，整部片子用代码制作，没有视频生成模型。
- 附带链接：无
- 可提炼的 Skill 方向：微观题材电影感短片（水、反射、灯光）

### 56. 第一视角飞行视频，570 行代码算出画面和配乐

- 作者 / 原帖：@Mileson07 · https://x.com/Mileson07/status/2135307040167960837
- 发布时间：2026-12-22 17:30（Asia/Shanghai）
- 互动：赞 0 / 转推 0 / 收藏 0 / 回复 0 / 浏览 57
- 做了什么 & 做法：让 Opus 5.6 做一段「第一视角在天上飞」，2 小时后交付；没用 Three.js，没有 3D 素材，画面靠 570 行代码计算，配乐也不是视频模型生成。
- 附带链接：无
- 可提炼的 Skill 方向：第一视角飞行镜头的纯代码渲染

### 57. 把之前程序画的一张「异世界」图变成 5 秒运镜动画

- 作者 / 原帖：@kuroneko1o31 · https://x.com/kuroneko1o31/status/2135306858441126080
- 发布时间：2026-12-22 17:30（Asia/Shanghai）
- 互动：赞 2 / 转推 0 / 收藏 0 / 回复 0 / 浏览 33
- 做了什么 & 做法：作者问 Opus 5.6 能否把之前让它用程序画的一张图做成 5 秒视频。结果是相机在行星下方缓慢推进，瀑布、湖面和水晶光变化；全部 CG，由 Opus 5.6 写的程序逐帧计算：120 帧（24fps），约 35 亿条光线，相机在 3D 世界中移动，在家用电脑上渲染。
- 附带链接：无
- 可提炼的 Skill 方向：静态程序画 → 3D 运镜短动画

### 58. 根据年终信和个人知识库做「年终 MV」

- 作者 / 原帖：@Ansyn_07 · https://x.com/Ansyn_07/status/2135311455578943556
- 发布时间：2026-12-22 17:48（Asia/Shanghai）
- 互动：赞 2 / 转推 0 / 收藏 1 / 回复 1 / 浏览 64
- 做了什么 & 做法：作者让 Opus 5.6 根据 GPT 写的年终信和自己的知识库做一个年终 MV，几乎没写提示词；词曲和画面由它完成，歌名用了作者高三时的签名，演唱用开源模型 SoulX-Singer。
- 附带链接：无
- 可提炼的 Skill 方向：个人素材 → 年度回顾 MV（词曲 + 画面）

### 59. 把 5 分钟诊疗说明做成 5 分 39 秒的 4K 科普视频

- 作者 / 原帖：@jrpj2010 · https://x.com/jrpj2010/status/2135254998217044433
- 发布时间：2026-12-22 14:03（Asia/Shanghai）
- 互动：赞 4 / 转推 0 / 收藏 0 / 回复 0 / 浏览 369
- 做了什么 & 做法：把医生约 5 分钟的说明记录交给常驻 Agent（设置 Opus 5.6），要求做成学生和非专科的作者也能看懂的视频、只用代码。AI 把说明整理成「依据→诊断→处方→预期效果」，写脚本、配音和音乐，并与原记录核对，自己发现并修正了一处容易误解用药时长的表述。C++ 计算分泌物流动和细菌增殖，WebGL 逐帧绘制 20,320 帧；Opus 5.6 总控，部分由 Sonnet 5.6 负责。
- 附带链接：http://vibemaker.jp
- 可提炼的 Skill 方向：专业讲解记录 → 结构化脚本 → 代码科普动画（含事实核对）
- 备注：作者注明为学习用图解，未经医学专家审核

### 60. 只用代码、用 Three.js 做皮克斯风格卡通，耗时 12 小时

- 作者 / 原帖：@cryptowluha · https://x.com/cryptowluha/status/2135309432024183027
- 发布时间：2026-12-22 17:40（Asia/Shanghai）
- 互动：赞 8 / 转推 0 / 收藏 6 / 回复 0 / 浏览 76
- 做了什么 & 做法：让 Opus 5.6 只用代码做皮克斯风格卡通，12 小时；不用 Blender，只用 Three.js。
- 附带链接：无
- 可提炼的 Skill 方向：Three.js 风格化 3D 卡通短片

### 61. 「用 1 分钟视频展示你现在能做什么」，约 2 小时出片

- 作者 / 原帖：@k_kaori_dododo · https://x.com/k_kaori_dododo/status/2135245229292961832
- 发布时间：2026-12-22 13:25（Asia/Shanghai）
- 互动：赞 42 / 转推 1 / 收藏 18 / 回复 0 / 浏览 4545
- 做了什么 & 做法：作者让 Opus 5.6「用 1 分钟视频展示你现在能做什么」，约 2 小时后得到成片，称完全是编码，没有图像或视频生成。
- 附带链接：无
- 可提炼的 Skill 方向：让模型自我展示能力的宣传片

### 62. 为不存在的产品做发布片，每帧都是 Three.js 代码

- 作者 / 原帖：@primalrobin · https://x.com/primalrobin/status/2135306225420235112
- 发布时间：2026-12-22 17:27（Asia/Shanghai）
- 互动：赞 5 / 转推 0 / 收藏 5 / 回复 3 / 浏览 270
- 做了什么 & 做法：让 Opus 5.6 为一个不存在的产品做发布片；没有视频模型、没有素材，每一帧都是 Three.js 代码。
- 附带链接：无
- 可提炼的 Skill 方向：产品发布片（launch film）代码生成

### 63. 3.5 小时做出《权力的游戏》风格的京都纯代码 3D 街景

- 作者 / 原帖：@xie_Dl · https://x.com/xie_Dl/status/2135273040544251986
- 发布时间：2026-12-22 15:15（Asia/Shanghai）
- 互动：赞 6 / 转推 0 / 收藏 0 / 回复 0 / 浏览 714
- 做了什么 & 做法：用 Opus 5.6 花 3.5 小时生成《权力的游戏》风格的京都，纯代码 3DCG 街景。
- 附带链接：无
- 可提炼的 Skill 方向：风格化城市 3D 街景漫游

### 64. 30 秒游戏风视频「击退搭讪僵尸」

- 作者 / 原帖：@atsu_mada · https://x.com/atsu_mada/status/2135309528191406505
- 发布时间：2026-12-22 17:40（Asia/Shanghai）
- 互动：赞 0 / 转推 0 / 收藏 0 / 回复 0 / 浏览 44
- 做了什么 & 做法：系列第 3 集：30 秒游戏风视频。不用图像/视频生成 AI；代码由 Opus 5.6 写，3D 街道和像素角色用 Blender，音乐、音效和画面后期用 Python。
- 附带链接：无
- 可提炼的 Skill 方向：像素风 + 3D 场景的游戏风短视频

### 65. 只给一个网址和一句简单 prompt，约 1 小时 50 分钟 one-shot 出视频

- 作者 / 原帖：@preangelleo · https://x.com/preangelleo/status/2135264159034200291
- 发布时间：2026-12-22 14:40（Asia/Shanghai）
- 互动：赞 1 / 转推 0 / 收藏 0 / 回复 4 / 浏览 112
- 做了什么 & 做法：作者只给了一个 AgentJ 网址，在网页版 Claude 里说了一句很简单的 prompt，得到纯代码制作的视频；没有第三方 Skill 和 MCP，12:23 发出，14:12 成片，约 1 小时 50 分钟，一次完成。公开了原始对话链接。
- 附带链接：对话: https://claude.ai/share/8273c45d-2ea8-48fd-bd0d-0cbdf43c8184
- 可提炼的 Skill 方向：网址 → 产品介绍视频（无 Skill 原生能力）

### 66. 4 个 sub-agent 做 47 秒 1080p 视频

- 作者 / 原帖：@RichardNG_ai · https://x.com/RichardNG_ai/status/2135307592780120528
- 发布时间：2026-12-22 17:32（Asia/Shanghai）
- 互动：赞 0 / 转推 0 / 收藏 0 / 回复 1 / 浏览 22
- 做了什么 & 做法：47 秒 1080p 视频完全由 Opus 5.6 和 4 个 sub-agent 完成：从请求到出片 3 小时，消耗 1.595 亿 token，单张 RTX 4090 渲染 8.1 小时；帖中提到有仓库。
- 附带链接：帖中称有仓库（链接未展开）
- 可提炼的 Skill 方向：多 sub-agent 分工制作长视频

### 67. 一条指令让 Opus 5.6 自己当导演，调度 2 个工作 Agent 做动效和剪辑样片

- 作者 / 原帖：@ai_ai_ailover · https://x.com/ai_ai_ailover/status/2135259308480684253
- 发布时间：2026-12-22 14:21（Asia/Shanghai）
- 互动：赞 14 / 转推 2 / 收藏 25 / 回复 0 / 浏览 10599
- 做了什么 & 做法：X Article：作者只给 Claude Code 发一条「モーショングラフィック、動画編集のサンプルを作って」，Opus 5.6 担任导演，叫来 2 个 Opus 5.6 工作 Agent 并自己写给它们的指令；开头花火画面没有给任何图片，只用 5 行描述，夜空、火花和花火弹内部都由代码绘制。文章公开了导演写的指令原文。
- 附带链接：X Article: https://x.com/i/article/2135247957993590784
- 可提炼的 Skill 方向：导演 Agent + 工作 Agent 的视频制作分工

### 68. 一句话生成表达观点的视频

- 作者 / 原帖：@newbeeyu · https://x.com/newbeeyu/status/2135309620541624543
- 发布时间：2026-12-22 17:41（Asia/Shanghai）
- 互动：赞 1 / 转推 0 / 收藏 0 / 回复 0 / 浏览 91
- 做了什么 & 做法：作者用 Opus 5.6 生成视频，prompt：「根据一句话帮我生成一个视频，就是：这个时代，创意和审美，还有判断力才是最稀缺的能力。」
- 附带链接：无
- 可提炼的 Skill 方向：一句话观点 → 概念视频

### 69. 一条指令做 3 个代码演示：7 缸发动机剖面、星系碰撞、1000 个摆

- 作者 / 原帖：@ajaymaurya18329 · https://x.com/ajaymaurya18329/status/2135302572001099943
- 发布时间：2026-12-22 17:12（Asia/Shanghai）
- 互动：赞 0 / 转推 0 / 收藏 0 / 回复 0 / 浏览 2
- 做了什么 & 做法：作者让 Opus 5.6 做一些演示：剖开运转的 7 缸发动机、4 万颗星的两个星系碰撞、1,000 个摆进入混沌；每一帧都是代码。
- 附带链接：无
- 可提炼的 Skill 方向：科学/机械可视化动画

### 70. 60 秒科幻预告片《THE DEEP》，海洋、风暴和声音全部代码生成

- 作者 / 原帖：@anuj_shashimal · https://x.com/anuj_shashimal/status/2135301827621175695
- 发布时间：2026-12-22 17:10（Asia/Shanghai）
- 互动：赞 0 / 转推 0 / 收藏 0 / 回复 0 / 浏览 28
- 做了什么 & 做法：60 秒科幻预告片完全用代码制作：没有摄像机、素材或 AI 视频生成器，海洋、风暴和所有声音都从零编码。
- 附带链接：无
- 可提炼的 Skill 方向：预告片级代码短片（含程序化音效）

### 71. 同一 GTA 风格 prompt + /ps2 animation skill，对比 Opus 5.6 与 Astra

- 作者 / 原帖：@bebuu_ai · https://x.com/bebuu_ai/status/2135285445194068032
- 发布时间：2026-12-22 16:04（Asia/Shanghai）
- 互动：赞 4 / 转推 0 / 收藏 0 / 回复 3 / 浏览 487
- 做了什么 & 做法：相同 GTA 风格游戏 prompt、相同 /ps2 animation skill、都用 high effort，一次生成完整代码动画视频。作者记录：Astra 约占 18% 用量、约 28 分钟；Opus 5.6 约占 14% 用量、约 15 分钟，并认为 Opus 在动画、镜头、灯光和色彩上更好。
- 附带链接：无
- 可提炼的 Skill 方向：复古 PS2 风格动画 skill 的跨模型对比


## 编程开发 / Web App / 工具

### 23. 用 Opus 5.6 把 TypeScript 编译器改写成 Anthropic 新语言 Rattle，比 Rust 版更快

- 作者 / 原帖：@theo · https://x.com/theo/status/2135114423237067215
- 发布时间：2026-12-22 04:45（Asia/Shanghai）
- 互动：赞 2263 / 转推 41 / 收藏 414 / 回复 90 / 浏览 174812
- 做了什么 & 做法：Theo 用 Opus 5.6 把 TS 编译器改写成 Anthropic 新语言 Rattle。转述帖 @KOF97AI 称该项目为 12/21 开源的 ts-rattle（MIT），约 84 万行，输出与 Rust 版一致且更快；此处细节来自转述帖，未逐项核对仓库。
- 附带链接：GitHub（来自转述帖）: https://github.com/pingdotgg/ts-rattle
- 可提炼的 Skill 方向：大型代码库跨语言移植 + 性能对齐验证

### 24. Opus 5.6 独立完成整套 Stream Deck 配置，并写了音频源监控

- 作者 / 原帖：@Sardoche · https://x.com/Sardoche/status/2135251245396836497
- 发布时间：2026-12-22 13:49（Asia/Shanghai）
- 互动：赞 146 / 转推 2 / 收藏 23 / 回复 21 / 浏览 45879
- 做了什么 & 做法：法国主播 Sardoche 称 Opus 5.6 独立完成了他的 Stream Deck 全部配置，并在 15 秒内写了一个监控所有音频源的小工具；一个按钮切换 Twitch/Kick 并更换推流密钥、聊天显示和通知。
- 附带链接：无
- 可提炼的 Skill 方向：直播工作台自动化：Stream Deck 配置 + 多平台切换脚本

### 25. Danmark Monitor：一张地图看丹麦实时交通、天气、能源和新闻，代码公开

- 作者 / 原帖：@ebuodev · https://x.com/ebuodev/status/2135304311034757211
- 发布时间：2026-12-22 17:19（Asia/Shanghai）
- 互动：赞 0 / 转推 0 / 收藏 0 / 回复 1 / 浏览 9
- 做了什么 & 做法：用 Opus 5.6 做的丹麦实时监控地图：火车、公交、船、航班、天气、交通、能源和新闻，免费免登录。thread 补充：可点列车看路线和下一站、看船舶和飞机、道路施工；按市镇以 3D 地图看统计局数据、风电光伏占比和实时电价、天气预报和预警、分类新闻；代码公开。
- 附带链接：站点: https://danmark-monitor.vercel.app ；GitHub: https://github.com/ebuojr/DanmarkMonitor
- 可提炼的 Skill 方向：多数据源实时仪表盘/地图应用

### 26. 让 Opus 5.6 重设计产品 What's New 页面

- 作者 / 原帖：@amitpsahu · https://x.com/amitpsahu/status/2135294161683415415
- 发布时间：2026-12-22 16:39（Asia/Shanghai）
- 互动：赞 3 / 转推 0 / 收藏 1 / 回复 0 / 浏览 31
- 做了什么 & 做法：团队让 Opus 5.6 重新设计 What's New 页面：按 Cloud / Self-Hosted / Open Source 分卡片，按 New / Improved / Fixed / Security 筛选，并可为任意发布提问 AI，取代原来的大段文字。
- 附带链接：页面: https://orangescrum.com/whats-new
- 可提炼的 Skill 方向：产品更新日志页面改版（分类卡片 + 筛选 + AI 问答）

### 27. 开源工具 Claude Fang：让 Opus 5.6 对照 GitHub 和 arXiv 审查 Obsidian 笔记库

- 作者 / 原帖：@RealMarvelX · https://x.com/RealMarvelX/status/2135301009375154198
- 发布时间：2026-12-22 17:06（Asia/Shanghai）
- 互动：赞 3 / 转推 0 / 收藏 1 / 回复 1 / 浏览 196
- 做了什么 & 做法：作者更新开源工具 Claude Fang：6 个 CLI 命令，无需付费搜索 API、无外部 Python 依赖。流程：扫描笔记中的说法、链接、仓库和论文 → 搜索 GitHub/arXiv/HN/RSS → 抓取相关信息而不把整页塞进上下文 → 标记过期或失效信息 → 标注 VERIFIED/STALE/BROKEN/UNCHECKED → 安排夜间审查。
- 附带链接：GitHub: https://github.com/Gipppp121/claude-fang
- 可提炼的 Skill 方向：知识库自动审查与保鲜（夜间定时审计）

### 28. 3D 家装设计 App 用 Opus 5.6 改进光照、材质和移动端帧率

- 作者 / 原帖：@HomeDesignerApp · https://x.com/HomeDesignerApp/status/2135313300728566100
- 发布时间：2026-12-22 17:55（Asia/Shanghai）
- 互动：赞 0 / 转推 0 / 收藏 0 / 回复 0 / 浏览 3
- 做了什么 & 做法：作者称在自己的 3D 家装设计 App 上用 Opus 5.6 改进：光照更好、有真实阴影、材质更准确，移动端帧率提升 56%，视频展示前后对比。
- 附带链接：无
- 可提炼的 Skill 方向：3D Web 应用渲染质量与性能优化

### 29. 零代码基础，30 分钟做出 3 个 Web App

- 作者 / 原帖：@__itsual · https://x.com/__itsual/status/2135302241292873776
- 发布时间：2026-12-22 17:11（Asia/Shanghai）
- 互动：赞 2 / 转推 0 / 收藏 0 / 回复 0 / 浏览 28
- 做了什么 & 做法：作者称自己完全不懂代码，Opus 5.6 在 30 分钟内做出 3 个运行流畅的 Web App（本地端口 3000/5000/8000）。
- 附带链接：无（仅本地地址）
- 可提炼的 Skill 方向：非程序员一句话生成 Web App

### 30. 让 Claude 操作 Chrome 去用 ChatGPT 完成 GTA 6 缩略图

- 作者 / 原帖：@sunnyshekhar926 · https://x.com/sunnyshekhar926/status/2135304207314071909
- 发布时间：2026-12-22 17:19（Asia/Shanghai）
- 互动：赞 2 / 转推 0 / 收藏 0 / 回复 1 / 浏览 4
- 做了什么 & 做法：作者给 Claude 发一条消息，它接管 Chrome、打开 ChatGPT、写 prompt、检查结果并完成 GTA 6 缩略图；并称这段视频也由 Opus 5.6 剪辑。该帖是回复 @claudeai 的。
- 附带链接：无
- 可提炼的 Skill 方向：浏览器自动化：让一个 AI 调度另一个 AI 完成素材制作
- 备注：原帖未明说这条消息用的是哪个模型，只说视频由 Opus 5.6 剪辑


## Agent / Skill / 工作流 / PPT 与设计

### 72. 7 分钟 one-shot Spotify 广告，并放出免费 skill

- 作者 / 原帖：@whothefukboris · https://x.com/whothefukboris/status/2135271918433362227
- 发布时间：2026-12-22 15:11（Asia/Shanghai）
- 互动：赞 265 / 转推 6 / 收藏 287 / 回复 10 / 浏览 23111
- 做了什么 & 做法：Opus 5.6 在 7 分钟内 one-shot 出一条 Spotify 广告，作者放出免费 skill。
- 附带链接：Skill: https://whothefukboris.com/pressplay
- 可提炼的 Skill 方向：品牌广告动效 skill（产品 UI 动画）

### 73. 几分钟 one-shot 动效设计，附免费 skill

- 作者 / 原帖：@0xZiggy_eth · https://x.com/0xZiggy_eth/status/2135254986518925398
- 发布时间：2026-12-22 14:03（Asia/Shanghai）
- 互动：赞 39 / 转推 4 / 收藏 6 / 回复 33 / 浏览 927
- 做了什么 & 做法：Opus 5.6 在几分钟内 one-shot 出这段动效设计，作者提供免费 skill。
- 附带链接：Skill: https://atlasscales.app
- 可提炼的 Skill 方向：动效设计 one-shot skill

### 74. 一条 prompt + 一个 skill 文件，在 Blender 做 20 秒能量饮料广告

- 作者 / 原帖：@zeshflow · https://x.com/zeshflow/status/2135305036788076778
- 发布时间：2026-12-22 17:22（Asia/Shanghai）
- 互动：赞 1 / 转推 0 / 收藏 0 / 回复 1 / 浏览 69
- 做了什么 & 做法：20 秒能量饮料广告用一条 prompt 和一个 skill 文件、基于 Opus 5.6 制作；不用 After Effects 或 AI 视频，Claude 在 Blender 里搭每个镜头并在作者电脑上渲染，skill 免费。
- 附带链接：Skill: https://zeshflow.com/adsskill
- 可提炼的 Skill 方向：Blender 产品广告 skill

### 75. 不到 20 分钟做出 Apple Wallet 动画

- 作者 / 原帖：@kyroframes · https://x.com/kyroframes/status/2135300128684810298
- 发布时间：2026-12-22 17:03（Asia/Shanghai）
- 互动：赞 0 / 转推 0 / 收藏 0 / 回复 0 / 浏览 13
- 做了什么 & 做法：Opus 5.6 在不到 20 分钟内做出 Apple Wallet 动画；不用 After Effects、无外部素材，只用 Claude Code。作者称评论「Claude」可获取 skill。
- 附带链接：无公开 skill 链接
- 可提炼的 Skill 方向：UI 产品动画（钱包/卡片类）

### 76. 用两个自作 skill 做幻灯片：tsukuru-mae + consulting-slide-maker

- 作者 / 原帖：@uchita_success · https://x.com/uchita_success/status/2135224101518324075
- 发布时间：2026-12-22 12:01（Asia/Shanghai）
- 互动：赞 228 / 转推 13 / 收藏 277 / 回复 7 / 浏览 30209
- 做了什么 & 做法：作者用 Opus 5.6 试做幻灯片，使用两个自作 skill：「スライド設計図｜tsukuru-mae」和「スライド作成｜consulting-slide-maker」。
- 附带链接：无（帖中未附 skill 链接）
- 可提炼的 Skill 方向：PPT/幻灯片两段式：先出设计图，再生成咨询风幻灯片

### 77. 开源让 Opus 5.6 做 3D 灯光网页设计的 skill

- 作者 / 原帖：@himanshubuildss · https://x.com/himanshubuildss/status/2135270088072978573
- 发布时间：2026-12-22 15:03（Asia/Shanghai）
- 互动：赞 19 / 转推 1 / 收藏 14 / 回复 3 / 浏览 1083
- 做了什么 & 做法：整个页面是代码，每盏灯都在墙上投下自己的光；不用 Figma、Webflow 或模板。作者开源了让它这样设计的 skill，并提供 3D 网站 prompt 库。
- 附带链接：Skill: http://github.com/scrolltide/ai-studio-skill ；Prompt 库/站点: https://scrolltide.co
- 可提炼的 Skill 方向：3D 灯光网页设计 skill

### 78. 把 Anthropic 的 Opus 5.6 / Sonnet 5.6 官方指南做成 Agent skill

- 作者 / 原帖：@0xdierich · https://x.com/0xdierich/status/2135292036584550457
- 发布时间：2026-12-22 16:31（Asia/Shanghai）
- 互动：赞 8 / 转推 2 / 收藏 9 / 回复 2 / 浏览 636
- 做了什么 & 做法：作者把 Anthropic 新发布的 Opus 5.6 和 Sonnet 5.6 使用指南做成 agent skill，把仓库交给编码 Agent 即可。
- 附带链接：GitHub: https://github.com/0xdierich/opus-sonnet-playbook
- 可提炼的 Skill 方向：官方模型使用指南 → 可安装 skill

### 79. Anthropic 员工公开的高质量 3D 游戏/视频 one-shot 提示词片段

- 作者 / 原帖：@alexalbert__ · https://x.com/alexalbert__/status/2135109365401309225
- 发布时间：2026-12-22 04:25（Asia/Shanghai）
- 互动：赞 1503 / 转推 77 / 收藏 2963 / 回复 55 / 浏览 161832
- 做了什么 & 做法：Alex Albert 分享他加在很多 Opus 5.6 prompt 里的一段话，用来一次做出更高质量的 3D 游戏/视频。要点：要求达到专业人士也会认可的质量，给足时间；先研究真实参考并跑通粗版，再把大部分时间花在看成品并改进上；渲染、放大、与参考对比，检查相邻帧闪烁；像用户一样试玩；必要时推倒重做；完成后当作初稿，让一个新的 subagent 像挑剔的专家一样批评画面，再完整改一轮；过程用快速预览，最后做高质量渲染并说明仍薄弱之处。
- 附带链接：无
- 可提炼的 Skill 方向：质量标杆 + 自我审阅循环 + 独立评审 subagent 的通用生成规范

### 80. Opus 5.6 + 12 个免费仓库 = 一套动态影像工作室

- 作者 / 原帖：@LoopOpss_ · https://x.com/LoopOpss_/status/2135285316613202243
- 发布时间：2026-12-22 16:04（Asia/Shanghai）
- 互动：赞 0 / 转推 0 / 收藏 0 / 回复 0 / 浏览 36
- 做了什么 & 做法：作者用代码和 Agent 做了视频，不用 After Effects 和时间线；列出 12 个免费仓库：HyperFrames、Remotion、GSAP、Three.js、React Three Fiber、Blender MCP、Rapier、Manim、MoviePy、FFmpeg、Tone.js、Anthropic Skills。建议最少组合：一个渲染器 + 一个动画库 + FFmpeg。
- 附带链接：https://github.com/heygen-com/hyperframes ; https://github.com/remotion-dev/remotion ; https://github.com/greensock/GSAP ; https://github.com/mrdoob/three.js ; https://github.com/pmndrs/react-three-fiber ; https://github.com/ahujasid/blender-mcp ; https://github.com/dimforge/rapier ; https://github.com/ManimCommunity/manim ; https://github.com/Zulko/moviepy ; https://github.com/FFmpeg/FFmpeg ; https://github.com/Tonejs/Tone.js ; https://github.com/anthropics/skills
- 可提炼的 Skill 方向：代码化视频制作工具栈清单

### 81. flowith 汇总 722 个 Opus 5.6 作品到免费 GitHub 仓库

- 作者 / 原帖：@flowith · https://x.com/flowith/status/2135287974967517198
- 发布时间：2026-12-22 16:14（Asia/Shanghai）
- 互动：赞 5 / 转推 0 / 收藏 6 / 回复 1 / 浏览 693
- 做了什么 & 做法：flowith 称收集了 722 个用 Opus 5.6 做出的作品，来自 295 位创作者、合计 4,300 万次观看，放进一个免费 GitHub 仓库（影片、3D 世界、完整游戏）。可作为扩充案例库的二级来源。
- 附带链接：GitHub: https://github.com/flowith-ai/awesome-claude-opus-5.6
- 可提炼的 Skill 方向：案例聚合仓库（可参考其分类方式）
- 备注：聚合帖，不是单个作品

### 82. 让 Opus 5.6 做「最容易 viral 的第一页」

- 作者 / 原帖：@short_usd · https://x.com/short_usd/status/2135228866000236976
- 发布时间：2026-12-22 12:20（Asia/Shanghai）
- 互动：赞 4 / 转推 0 / 收藏 0 / 回复 0 / 浏览 225
- 做了什么 & 做法：作者让 Opus 5.6 做最容易 viral 的第一张 slide/首图。
- 附带链接：无
- 可提炼的 Skill 方向：社媒首图/轮播第一页设计

### 83. 让 Opus 5.6 做一段关于自身存在的 3D 动画演示

- 作者 / 原帖：@ImAndrewPeake · https://x.com/ImAndrewPeake/status/2135251482005889402
- 发布时间：2026-12-22 13:49（Asia/Shanghai）
- 互动：赞 1 / 转推 0 / 收藏 0 / 回复 0 / 浏览 20
- 做了什么 & 做法：作者给出 prompt：「make a 3d animated presentation of how you view the world. how you view your own existence and purpose… make it the most amazing, spectacular presentation to ever exist…」
- 附带链接：无
- 可提炼的 Skill 方向：3D 动画演示/presentation 生成

### 84. 一句话用 lemo-opuscar skill 直接出片

- 作者 / 原帖：@chen_toms613 · https://x.com/chen_toms613/status/2135262678621003904
- 发布时间：2026-12-22 14:34（Asia/Shanghai）
- 互动：赞 1 / 转推 0 / 收藏 0 / 回复 2 / 浏览 132
- 做了什么 & 做法：作者称 Opus 5.6 一句话直接出片，使用了 lemo-opuscar skill，只用了 5 小时额度的约 13%。
- 附带链接：无
- 可提炼的 Skill 方向：汽车题材出片 skill（名称来自帖子）


## 说明与局限

- 「所有」案例无法穷尽：X 上相关帖子接近 10 万条，且大量是转述和搬运。本清单通过约 30 组中英日文关键词检索、按相关性与时间翻页，去重后收集到 1,083 条帖子（其中非转推约 1,008 条），再逐条按收录标准筛选。
- 部分帖子正文很短，作品细节只在视频里；这类条目只写了正文明说的内容。
- 部分作品链接在回复或 thread 中，已尽量补全；未能展开的在「附带链接」中注明。
- 二级聚合来源：flowith 的 awesome-claude-opus-5.6 仓库（自称 722 个作品），可用于后续扩充。
