<p align="center">
  <img src="docs/readme/being-pixelfx-banner.png" width="100%" alt="pixelfx — 244 个用代码画出来的像素特效，Being · 简单节奏 策展版">
</p>

<p align="center">
  <img alt="244 effects" src="https://img.shields.io/badge/effects-244-ff3dd6?style=for-the-badge">
  <img alt="21 categories" src="https://img.shields.io/badge/categories-21-00b8d9?style=for-the-badge">
  <img alt="Zero dependency" src="https://img.shields.io/badge/dependencies-0-2ea44f?style=for-the-badge">
  <img alt="MIT License" src="https://img.shields.io/badge/license-MIT-f5c518?style=for-the-badge">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-ES%20Modules-f7df1e?style=for-the-badge&logo=javascript&logoColor=black">
</p>

<p align="center">
  <b>🎮 在线画廊</b> <a href="https://mrpipi.github.io/pixelfx/">mrpipi.github.io/pixelfx</a>
  &nbsp;·&nbsp; <b>📚 完整目录</b> <a href="docs/CATALOG.md">CATALOG</a>
  &nbsp;·&nbsp; <b>🧩 Claude Code Skill</b> <a href="#-claude-code-skill让-ai-帮你做新特效">安装</a>
  &nbsp;·&nbsp; <b>⭐ 原项目</b> <a href="https://github.com/patch-gg/pixelfx">patch-gg/pixelfx</a>
</p>

⭐ 觉得有用？点个 Star

# pixelfx · 代码生成的像素游戏特效库

> **244 个像素特效与动画，每一个都是一小段代码。**
> 不是图片素材包，不用逐帧画。火焰、爆炸、魔法、天气、UI、拾取物、小生物……
> 直接在浏览器里播放、换配色、镜像翻转，塞进网页游戏；或导出精灵图，喂给 Godot、Unity 等任何引擎。

<p align="center">
  <img src="docs/readme/montage.gif" width="860" alt="像素特效拼贴动画：篝火、燃烧的骷髅、瀑布、等离子球、传送门、龙卷风等同时播放">
</p>

---

## ✦ 为什么我把这个项目收进自己的 GitHub

我是 **[Being · 简单节奏](https://github.com/MRpipi)** —— stay hungry，币圈流浪狗，多模态情感协议栈工程师。

我长期在代码、图像和真实世界之间来回切换。pixelfx 打动我的，是它把这三件事拧成了一股绳：

| 我的主线 | 在 pixelfx 里对应什么 |
|---|---|
| 🤖 **多模态 / Agent 协同** | 自带 Claude Code skill：AI 不是抽卡生成图片，而是写代码、渲染、看图、再改——一个可控的创作闭环 |
| 🎨 **审美与视觉表达** | 每个特效都可换色板（palette）：同一团火可以烧成蓝色，同一个治疗可以泛粉光，风格由你定义 |
| 🧱 **代码即素材** | 零依赖、种子确定性、双缓冲（颜色 + 光照）：特效是函数，不是文件，改一个参数就是新版本 |
| 🎮 **游戏感 / 打击感** | 带角色的特效是「演」出来的：蓄力、出招、命中定格、收招、目标受击——juice 拉满 |

所以这不是随手 Fork。**这是我策展的「代码生成视觉」收藏里的一件**，和 [PuLID](https://github.com/MRpipi/PuLID)（身份一致性生成）、[OneLine Universe](https://github.com/MRpipi/oneline-universe)（一句话哈希成星图）放在同一条线上：**让生成变得可控、可复现、有审美。**

> 本仓库 Fork 自 [patch-gg/pixelfx](https://github.com/patch-gg/pixelfx)（MIT），中文介绍、视觉包装与策展说明由 Being 整理。原作者与方法出处见文末[致谢与许可](#-致谢与许可)。

---

## ⚡ 30 秒看懂：三条使用路线

| 路线 | 适合谁 | 怎么做 |
|---|---|---|
| 🌐 **网页游戏直接用代码** | Canvas / Phaser / PixiJS / Kaplay / three.js | `npm i github:MRpipi/pixelfx`，import 特效函数逐帧绘制，零依赖 |
| 🕹️ **其他引擎用精灵图** | Godot / Unity / GameMaker / Defold / LÖVE / Bevy | 一条命令导出透明 PNG 精灵图 + Aseprite 风格 JSON |
| 🧩 **让 AI 做新特效** | Claude Code 用户 | 装上 pixelfx skill，用一句话描述想要的特效，AI 草拟→渲染→看图→精修 |

```mermaid
flowchart LR
    A["📄 一个特效 = 一个 .js 文件<br/>src/fx/&lt;分类&gt;/&lt;名字&gt;.js"] --> B["🎨 color 缓冲<br/>像素：不透明 / 抖动 / 半透明"]
    A --> C["💡 light 缓冲<br/>叠加辉光，让热的东西真的发烫"]
    B --> D["🌐 浏览器逐帧合成<br/>Canvas / Phaser / PixiJS"]
    C --> D
    B --> E["🖼️ 导出精灵图 PNG + JSON<br/>Godot / Unity / 任何引擎"]
    C --> E
    F["🎛️ palette 换色 · flip 镜像<br/>seed 换种子 · angle 旋转"] -.-> A
```

---

## 🗂️ 里面有什么：21 个分类 · 244 个特效

| | 分类 | 数量 | 代表特效 |
|---|---|---|---|
| ⚔️ | **moves 招式** | 12 | 射箭、冲刺斩、地震踩踏、火球投掷、圣光惩击 |
| 🔥 | **fire 火焰** | 12 | 篝火、蜡烛、喷火、火环、火焰龙卷、陨石 |
| 💥 | **explosions 爆炸** | 12 | 油桶爆炸、大爆炸、卡通 POW、烟花绽放 |
| 💧 | **water 水** | 12 | 气泡、滴水、喷泉、间歇泉、涟漪 |
| ❄️ | **ice 冰霜** | 10 | 暴风雪旋涡、冻结、冰霜新星、冰晶、冰枪 |
| ⚡ | **lightning 雷电** | 11 | 球状闪电、连锁闪电、落雷、等离子球 |
| 🚀 | **sci-fi 科幻** | 12 | EMP、能量核心、力场、故障、全息、喷气背包 |
| 🗡️ | **melee 近战** | 12 | 爪击、匕首乱舞、双斩、重锤、镰刀收割 |
| 👊 | **impacts 命中** | 11 | 钝击、子弹命中、暴击、地面重击、命中闪光 |
| 🏹 | **projectiles 投射物** | 13 | 箭、子弹曳光、能量盘、信号弹、追踪导弹 |
| ✨ | **spawn & death 生成与消散** | 10 | 金币掉落、解体、孵蛋、砰地消失、复活光束 |
| 🔮 | **arcane 奥术** | 12 | 奥术射线、奥术飞弹、传送门、魔法阵、时停 |
| 🕊️ | **holy 神圣** | 10 | 祝福、神圣护盾、羽毛绽放、光环、治疗 |
| 🌑 | **shadow 暗影** | 12 | 黑洞、诅咒、暗影爆炸、日蚀、抓握之手 |
| 🧪 | **status 状态** | 13 | 流血、燃烧、魅惑、混乱、诅咒、冻结 |
| 🌿 | **nature 自然** | 13 | 酸液飞溅、巨石、地刺、叶暴风、毒云 |
| 🌦️ | **weather 天气** | 12 | 极光、暴风雪、樱花、云、落叶、萤火虫 |
| 🏆 | **ui 界面** | 12 | 成就、金币收集、连击计数、五彩纸屑、倒计时 |
| 💎 | **pickups 拾取物** | 11 | 开宝箱、金币旋转、宝石、爱心拾取、经验球 |
| 🎬 | **transitions 转场** | 10 | 百叶窗、烧毁、CRT 关机、菱形擦除、故障擦除 |
| 🦇 | **critters 小生物** | 12 | 蝙蝠、鸟、蝴蝶、眼球、鱼群、飞行骷髅 |

每个特效就是一个文件：`src/fx/<分类>/<名字>.js`。全部清单见 [docs/CATALOG.md](docs/CATALOG.md)。

---

## 🚀 快速开始

### 🌐 路线一：网页游戏（Canvas / Phaser / PixiJS / Kaplay / three.js）

```bash
npm i github:MRpipi/pixelfx
# 也可以装原项目：npm i github:patch-gg/pixelfx
# 或者直接把 src/core 和你想要的特效文件拷进项目
```

```js
import { createFrame, clearFrame, createFx, composite } from "pixelfx";
import * as frostNova from "pixelfx/fx/ice/frost-nova";

const frame = createFrame(320, 180);                   // 你游戏的像素分辨率
const img = new ImageData(320, 180);
const fx = createFx(frostNova, { x: 160, y: 140 });   // 还可传 flip / angle / seed / palette / light

function tick(dt) {
  fx.update(dt);
  clearFrame(frame);
  fx.draw(frame, "back");                              // 画在角色身后
  drawCharacters();
  fx.draw(frame, "front");                             // 画在角色身前
  composite(frame, img.data, backgroundColor);         // 先颜色，再叠加光照
  ctx.putImageData(img, 0, 0);                         // 放大时记得 image-rendering: pixelated
}
```

### 🕹️ 路线二：Godot / Unity 等引擎（导出精灵图）

```bash
node tools/render.mjs ice/frost-nova --sheet   # 单个特效
node tools/sheets.mjs                          # 整个库导出到 sheets/
```

导出的是一张透明 PNG（所有帧排成网格）+ 一份 Aseprite 风格 JSON（每帧位置、时长，以及 `meta.pixelfx` 里的 fps、是否循环、列数、锚点）。Phaser 的 atlas 加载器、Godot 与 Unity 的 Aseprite 导入器都能直接读。

### 🎨 换个配色，同一个特效立刻变身

每个特效都接受 `palette`（一条由暗到亮的色阶）。火可以烧成蓝色，治疗可以泛粉光，不用动一行特效代码：

```bash
node tools/render.mjs fire/torch --gif --opts '{"palette": ["#102","#215","#43a","#8cf","#cff","#fff"]}'
```

镜像（`flip`）、旋转（`angle`）、换种子（`seed`，同一特效的另一种随机长相）同理，都是参数的事。

---

## 🎭 打击感是「演」出来的

<p align="center">
  <img src="docs/readme/acts.gif" width="860" alt="灰色小人对着稻草靶子出招：三段剑连招、重锤、地面重击、圣光惩击、冰霜新星和残影奔跑，每招都有蓄力、命中定格与收招">
</p>

单独一个特效像贴纸。真正卖出「打中了」的，是身体：蓄力告诉你大事要来，命中瞬间定格，靶子被打得后仰，然后收招。

所以 61 个带角色的特效和 12 个完整招式，都写明了身体在什么时候做什么。把 `createFx` 换成 `createAct`，角色和靶子一起播放：

```js
import { createFrame, clearFrame, createAct, composite } from "pixelfx";
import * as slash from "pixelfx/fx/melee/sword-slash";

const act = createAct(slash, { x: 80, y: 140 });

function tick(dt) {
  act.update(dt);                    // 定格期间自己会停住
  clearFrame(frame);
  act.draw(frame);                   // { body: false } / { target: false } 可去掉角色或靶子
  composite(frame, img.data, backgroundColor);
  const [sx, sy] = act.shake;        // 震屏偏移
  ctx.putImageData(img, sx, sy);
}
```

有自己的角色？特效 id 没变，精灵图也还是只有特效本身。时序是纯数据：读 `slash.act`，或精灵图 JSON 里的 `meta.pixelfx.act`（蓄力时长、收招时长、每次命中的定格秒数），照着排你自己的动画即可。

---

## 🧩 Claude Code Skill：让 AI 帮你做新特效

pixelfx 自带一个 skill，教 Claude Code 像挑剔的像素画师一样工作：**草拟 → 渲染 → 亲眼看 → 精修**，而不是生成完就交差。

```
/plugin marketplace add MRpipi/pixelfx
/plugin install pixelfx@pixelfx
```

或者把 `skills/pixelfx` 拷到 `~/.claude/skills/`。装好后直接说人话：

- 「给我的法师大招加一个冰霜新星」
- 「做五版金币拾取闪光，挑最好的两版给我看」
- 「把火焰和爆炸两个分类导出成 Godot 用的精灵图」
- 「这个命中特效太飘了，让它更有劲」
- 「给这个法术加蓄力动作，让敌人有受击反应」

---

## 🛠️ 做你自己的特效

```bash
node tools/new.mjs arcane/my-spell       # 生成一个能跑的起点（--loop 做循环特效）
node tools/render.mjs arcane/my-spell    # 渲染接触表：亲眼看它长什么样
node tools/check.mjs arcane/my-spell     # 检查溢出、接缝、未播种随机、慢帧
```

然后循环：看接触表 → 修最差的那一处 → 再渲染。`--gif` / `--mp4` 看动态，`--all` 看每一帧。`node tools/serve.mjs` 在本地跑画廊，你的新特效也在里面。创作规范、绘图 API 和质量标准见 [docs/AUTHORING.md](docs/AUTHORING.md)。

---

## 🔬 它是怎么工作的

- **两种特效，零图片。** 纯函数特效导出 `draw(p, t, o)`，任意时刻的画面只由 `t` 决定，循环无接缝；模拟特效导出 `create(o)`，以 120 Hz 步进真实粒子、碎片与光源，火花会弹跳、烟会翻滚，任何帧率下都一致。
- **双缓冲。** `color` 装像素（不透明、抖动或真半透明），`light` 装叠加辉光。热的东西看起来热，靠的就是光照缓冲。
- **全种子确定性。** 每个随机数都来自特效的种子，第 40 帧永远是第 40 帧——可复现、可回归测试。
- **局部坐标。** 特效绕自己的原点绘制，画家负责摆放、镜像、旋转；方向性特效默认朝右。
- **真骨骼，画到像素。** 那个灰色小人是 3D 骨骼（骨长固定），以 12 fps 姿势步进、粒子全速运行，像手绘精灵一样动。骨骼数据也能拿去挂你自己的东西：`skeleton(pose)`、`posedParts(pose)`。

---

## 🗺️ Being 版后续计划

这是我的策展仓，后续想在这条线上继续长：

- [ ] **Dawn Voyage 配色包**：把我做 AI 穿搭与赛车美学的色感，做成一组可直接套用的 palette 预设
- [ ] **中文示例小游戏**：一个能直接打开玩的 Canvas demo，演示特效 + 打击感的完整接法
- [ ] **特效中文索引**：给 244 个特效补中文名与使用场景标签，方便检索
- [ ] 与上游保持同步，重要更新及时跟进

有想法欢迎开 Issue，或者去原项目给 Patch 点个 Star ⭐。

---

## 🙏 致谢与许可

- 原项目：**[patch-gg/pixelfx](https://github.com/patch-gg/pixelfx)**，由 [Patch](https://patch.gg) 制作。也可以在 Patch 上直接玩：[play pixelfx on Patch](https://patch.gg/patch/pixel-effects)。
- 方法源自 [Hugo Duprez](https://x.com/HugoDuprez) 的《How to make (good) pixel art effects with Claude》：**code is clay, trust your eyes, feed your references**（代码是黏土，相信你的眼睛，喂它参考图）。`src/core/sim.js` 及标注的特效改编自他在 Sprite Fusion 的开源特效。
- **许可：MIT**，代码与特效可用于任何用途，包括商业。部分内容改编自 Hugo Duprez 与 Hollow Crown 的 MIT 源码；`gallery/fonts` 里的 Patch Pixel 字体是 Patch 自有，不在 MIT 范围内。详见 [LICENSE](LICENSE) 与 [NOTICE.md](NOTICE.md)。

---

<p align="center">
  <b>Being · 简单节奏</b> 策展整理 · stay hungry<br>
  <a href="https://github.com/MRpipi">GitHub 主页</a> ·
  <a href="https://github.com/MRpipi/oneline-universe">OneLine Universe 一句话宇宙</a> ·
  <a href="https://github.com/MRpipi/PuLID">PuLID</a> ·
  <a href="https://x.com/Being04278052">X @Being04278052</a>
</p>

<p align="center"><i>代码是黏土，像素是火花。保持好奇，持续构建。</i></p>
