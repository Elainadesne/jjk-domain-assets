# jjk-domain-assets

《咒术回战·领域之境》酒馆角色卡的美术素材库。前端和正则通过 jsDelivr 拉取，也可以给其他卡复用。

> 状态：v0.2.1。v0.1.0 第一批：6 张时代主视觉、12 张领域原型、3 张家门、薨星宫、「帐」过场、24 个地点、15 张笔触；v0.1.1 补了时代与领域缩略图、E6 像素字体子集。v0.2.0 第二批：主角剪影 8 张、修炼方向 6 张、特殊体质 5 张、咒具 29 件、原创咒灵图鉴 12 只、术式特效 5 张。v0.2.1：原作领域专属背景 3 张（坐杀博徒、三重疾苦、胎藏遍野），其余原作领域仍借用原型图。

## 怎么引用

一律钉 tag，不用 `@main`：

```
https://cdn.jsdelivr.net/gh/Elainadesne/jjk-domain-assets@v0.2.1/eras/e2/hero.webp
```

- 带 tag 的链接会被 jsDelivr 永久缓存。分支链接只缓存 12 小时，而且内容会变。
- 换图就发新 tag（比如 `v0.1.1`），不要移动旧 tag。
- 前缀 `https://cdn.jsdelivr.net/gh/Elainadesne/jjk-domain-assets@<tag>/` 要写成一个变量。国内访问不稳时，可以改成 `fastly.jsdelivr.net` 或 `gcore.jsdelivr.net`。
- 体积上限：单个文件不超过 20 MB，单个 tag 整包不超过 150 MB。

## 目录

| 目录 | 内容 | 规格 |
| :--- | :--- | :--- |
| `eras/<e1…e6>/hero.webp` | 时代主视觉 | 2048×1152（e1、e5 为 1255×706），右侧约 40% 留给标题 |
| `sites/<地点 id>.webp` | 地点卡（用于选项卡） | 1024×683 灰阶 |
| `sites/full/<地点 id>.webp` | 地点大图 | 1536×1024 灰阶 |
| `domains/dNN_*.webp` | 领域原型 | 1820×1024（d01 为 1507×848），左侧三分之一留给竖排名牌 |
| `clans/{zenin,kamo,gojo}.webp` | 御三家家门 | 1020×1360 |
| `special/tengen_palace.webp` | 薨星宫 | 1820×1024 |
| `transitions/tobari.webp` | 「帐」降下过场 | 2048×1152 |
| `ui/brush/*.webp` | 笔触：飞白、墨溅、圆相、垂墨、血线，每种 3 张 | 黑色加透明通道 |
| `eras/<e1…e6>/thumb.webp` | 时代缩略图（选择卡用） | 640×360 |
| `domains/thumbs/dNN_*.webp` | 领域缩略图 | 480×270 |
| `domains/dx_<施术者>.webp` | 原作领域专属背景（领域面板的名帖与过场用，不出缩略图） | 1820×1024，左侧三分之一留给竖排名牌 |
| `player/sil_*.webp` | 主角无脸剪影（第 2 页介绍片） | 1024×1365 灰阶，黑底细线稿；前端滤色叠时代色 |
| `schools/<id>.webp` | 修炼方向（第 3 页） | 1536×1024 灰阶，意象在右半、左侧压字 |
| `constitutions/<id>.webp` | 特殊体质（第 3 页） | 1024×1024 灰阶 |
| `tools/<咒具 id>.webp` | 咒具（第 4 页挂签） | 1024×1024 灰阶＋透明通道，物件居中留 7%；前端按等级染色 |
| `yokai/y_<等级>_<n>.webp` | 原创咒灵图鉴：蝇头、4～1 级、特级各 2 只（以后战斗面板用） | 1024×1365 白底灰阶 |
| `fx/fx_*.webp` | 术式特效：黑闪、咒力外放、反转术式、结界碎裂、领域收束 | 1920×1080 纯黑底彩色，前端滤色叠加 |
| `fonts/fusion-pixel-12px/<哈希>.woff2` | E6 像素字体：[缝合像素字体](https://github.com/TakWolf/fusion-pixel-font) 2026.11.10 的 12px proportional 简中子集（GB2312 一级字＋界面用字） | 许可 OFL-1.1，见同目录 `OFL.txt` |

完整清单（尺寸、体积、用途）见 `manifest.json`，地点 id 与卡里的 `data/eras.ts` 一致。

## 用法提示

- **地点卡**：图是灰阶，时代色由前端叠上去。可以用 CSS `mix-blend-mode`，也可以用 SVG `feColorMatrix` 映射成双色调，同一张图能在不同时代复用。
- **笔触**：图本身是黑色，用 `mask-image: url(...)` 加 `background-color` 染成任意颜色。
- **压字**：时代主视觉在右侧、领域图在左侧叠一层从深到透明的渐变，再放文字。`d08_flower_field` 左侧偏亮，名牌要用深色底。
- 图里没有任何文字，标题、名牌都由前端用字体排上去。

## 原图存档

收图原图转成**无损 webp** 放在孤立分支 `originals`（分支根目录按类分子目录，`sources.json` 记源文件 sha256）。这个分支不打 tag，不进 jsDelivr 的 tag 包，只用来留底和以后重新处理。入库脚本在卡仓库：`scripts/process_jjk_batch_assets.py`（第二批非立绘）、`scripts/archive_jjk_originals.py`（原图存档）。

## 来源与许可

- 图片由仓库所有者使用 AI 图像模型生成。模型与日期：（待填；e1、e5、d01 为 NovelAI V5）。风格基准是「墨版志怪」：木版画、绘卷线描、限色平涂。
- 提示词里不写原作角色名和领域名，参考图只用公有领域的古画。
- 第二批（2026-12）同为 NovelAI `nai-diffusion-5-full` 生成；咒灵图鉴是原创设计。
- 原作领域专属背景（v0.2.1）由仓库所有者另行生成，提示词同样不写原作名。
- 许可：（待仓库所有者填写）
- 本仓库与《咒术回战》原作及其权利人（芥見下々、集英社、呪術廻戦製作委員会）没有关联。
