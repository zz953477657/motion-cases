# 美术风格升级规划（2026-12-04）

## 0. 先把「审美不够」量出来

按类别分层抽了 60 张（见 `out/look-audit.png`，六列十行，每格下面是卡 id），配合全库 grep 的统计：

| 指标 | 实测 | 含义 |
| --- | --- | --- |
| 深底画面 | **62%** | 近黑 `#0a0d12` 一类反复出现 |
| 画面彩相数 ≤ 2 | **80%** | 绝大多数是「一个底色 + 一个强调色」 |
| 「近黑底 + 单强调色」 | **42%** | 这就是本库的 house style |
| 反复出现的强调色 | `#5ee0a0` 薄荷 / `#e6c169` 金 / `#48cae4` 青 / `#f27070` 珊瑚 | 四个色撑起大半个库 |
| 用 `ui-monospace` 当主字体 | 110 张 | 「代码 demo」味的主要来源 |
| 用了渐变 | 262 张，但 90% 是「深底中心发光」 | 材质单一 |
| 有噪点/颗粒 | 77 张 | 纹理几乎是装饰，不是材质 |
| 用了 `fixtures/Look.tsx` 的 8 套调色板 | **75 / 692** | 系统在，但 89% 的卡自己手写色值 |

结论：**机制是多元的（692 张、10 个技术栈），美术方向只有一条**——「深色科技 demo」。所以问题不是缺细节、缺特效，而是缺**彼此不同的视觉世界**。把细节再加厚，只会让同一个世界更精致。

## 1. 外部参照：12 个能搬进代码的美术方向

### A 组：纯代码可做（1–3 小时/张，建议先做）

| # | 方向 | 参照（真实来源） | 视觉语法 | 本仓可用的代码手段 | 成本 |
| --- | --- | --- | --- | --- | --- |
| A1 | **瑞士编辑排版** Swiss Editorial | [Studio Dumbar](https://studiodumbar.com)、[Fonts In Use](https://fontsinuse.com)、[Typewolf](https://www.typewolf.com) | 12 栏网格、衬线大标 + 发丝线（0.5px）、大留白、左对齐、只有黑/纸/一色 | CSS grid + 本地衬线字体 + `hairline` 组件 | S |
| A2 | **动态字排** Kinetic Type | [Awwwards 字体类](https://www.awwwards.com/websites/typography/)、DIA Studio、Sagmeister | 逐字遮罩上升、字距呼吸、基线下沉、字重脉冲 | `clip-path` + spring + 变体字重（可变字体轴） | S |
| A3 | **孔版/丝网印刷** Riso & Halftone | [Risograph 视觉语汇](https://designbycurio.com/zh/learn/risograph-print-2010s)、独立出版圈 | 双色叠印（multiply）、网点大小随明度、纸白、套印错位 2px | 已有 `fixtures/canvas/RisoOverprint.tsx`，加 `mix-blend-mode: multiply` + 网点 shader | S–M |
| A4 | **绘图仪/钢笔线稿** Plotter Pen | 绘图仪艺术、[p5.js 例子](https://p5js.org/examples/) | 单墨、纸底、机械笔顺、抖动线、留白呼吸 | 已装 `roughjs` + 已移植的墨线系统（`fixtures/lineart/`） | S |
| A5 | **构成主义/包豪斯** Constructivist | 包豪斯 100、俄罗斯构成主义海报 | 三色以内、几何块、对角张力、超粗无衬线、网格可旋转 15° | SVG 几何 + 裁剪 + 硬切节奏 | S |
| A6 | **数据即艺术** Data as Art | [itsnicethat](https://www.itsnicethat.com)、[Are.na](https://www.are.na) 里的数据版画频道 | 弦图/桑基图当构图主体、极坐标、刻度即纹样 | 已有 `composition/graph/stats` 模块，换美术包装 | S |
| A7 | **电影片头** Film Title | Saul Bass、片头设计集 | 大字距大写、慢推、光漏、颗粒、字从几何图形里露出来 | 已装 `@remotion/light-leaks`、`@remotion/motion-blur`、`grain` | S–M |
| A8 | **日式极简/和纸** Paper & Ink | 日本装帧、墨线族已有 | 米白纸、墨黑、朱红一点、竖排、印章 | 已有纸纹/墨线资产 | S |
| A9 | **CRT/扫描线复古** Retro CRT | 80s 终端、VHS 界面 | 扫描线、色偏（RGB 错位）、荧光拖影、等宽字体 | Canvas 2D + `blur` + 通道偏移 | S |

### B 组：可行但要 shader/3D（半天/张，做完前先验证）

| # | 方向 | 参照 | 关键做法 | 风险 |
| --- | --- | --- | --- | --- |
| B1 | **液态铬 Y2K** | 2000 年代金属质感、[three.js 例子](https://threejs.org/examples/) | `PMREMGenerator` + 环境贴图 + 高光流动；文字用 `TextGeometry` 或 shader 位移 | 容易做成「廉价广告」；要控制高光强度 |
| B2 | **玻璃与折射** | 玻璃拟态 | `MeshPhysicalMaterial` 的 `transmission`（**注意：这是折射近似，不是次表面散射**） | 与现有卡重复度高，只在有真背景折射时做 |
| B3 | **ASCII/半调转译** | Codrops《Beyond the Luminance Ramp: A Shape-Aware ASCII Renderer in Three.js》 | 亮度→字符网格，按形状选字符而不是按亮度 | 汉字不能进 ASCII 网格，只能给拉丁/数字 |
| B4 | **体积光/大气** | 电影光效 | raymarch + 噪声 + 体积散射近似 | 之前两轮失败过，headless 下成本高，**不硬做** |

### C 组：不建议做（会把库带偏）

- **实拍拼贴 / 品牌摄影**：要素材库与版权，和「代码动画」定位冲突。
- **真实产品级 3D 资产**：模型/贴图成本远高于收益，程序化近似容易假。
- **逐帧手绘**：可用毛笔字体 + 笔画动画近似，但真手绘是另一个工种。

## 2. 已经具备、但没被用起来的东西

盘点下来，缺的不是"造新的"，是**把已有的东西接上**：

1. `fixtures/Look.tsx` 里已经有 8 套完整调色板（`midnight / aurora / ember / graphite / lime / paper / porcelain / sand`，每套含 bg 三段渐变、surface、line、ink 三档、accent 两个、阴影色），但只有 **75/692** 张在用，其余手写色值 → 这就是 house style 的来源。
2. `@remotion/effects`、`light-leaks`、`motion-blur`、`starburst`、`noise` 五个包已装，几乎没进过场景。
3. `fixtures/canvas/` 已有 6 个材质件：`RisoOverprint / DryBrush / InkBrush / PaperGrain / ChalkSmear / WetEdge`，但只有零星卡用。
4. 墨线族（`fixtures/lineart/`）是目前**唯一**一套自成世界的美术系统（笔宽 1.35、手抖滤镜、纸色 `#fdfcf8`、墨色 `#1c1c1c`）—— 它证明了"有美术方向"的卡和"演示机制"的卡看起来是两个库。
5. 字体：中文只有黑体/宋体两档能直接用，display 字体缺位（这是"字大而无性格"的原因）。

## 3. 字体这一刀（收益最大、成本最低）

实测这些开源字体可以直接用 `fastly.jsdelivr.net` 拉（本机 `cdn.jsdelivr.net` 不通、`fastly` 通）：

| 用途 | 字体 | 体积 | 地址 |
| --- | --- | --- | --- |
| 中文大标（宋） | Noto Serif SC | 712K | `@fontsource/noto-serif-sc@5` |
| 中文大标（黑，更紧） | Noto Sans SC | 652K | `@fontsource/noto-sans-sc@5` |
| 中文展示衬线 | ZCOOL XiaoWei 站酷小薇 | 635K | `@fontsource/zcool-xiaowei@5` |
| 中文毛笔 | Ma Shan Zheng 马善政 | 583K | `@fontsource/ma-shan-zheng@5` |
| 拉丁海报体 | Anton | 18K | `@fontsource/anton@5` |
| 拉丁编辑衬线 | Instrument Serif | 21K | `@fontsource/instrument-serif@5` |

落地方式：下载到 `fixtures/fonts/`（一次性、离线可用），写 `fixtures/art/fonts.tsx` 用 `FontFace` + `document.fonts.load` 预载，Remotion 侧用 `delayRender()` 等就绪，再提供 `FONT.display / FONT.text / FONT.num` 三个角色常量。**同一张卡只换字体角色，观感就换一个世界**——这是 692 张里最划算的一次性改动。

## 4. 分阶段计划

### 阶段 0（2–3 小时）：风格样板间 ✅ 已完成（见 4.1）

- 做 **8 块「风格牌」**：每块 40 字以内的同一句文案 + 同一段 3 秒动作，只换美术方向（A1/A2/A3/A4/A5/A6/A9 + 墨线族），全部用真字体、真材质。
- 产出：`out/style-plates.jpg`（8 格静帧联系表）+ 8 段 3 秒 mp4（`out/plate-*.mp4`），直接给张老师挑。
- 验收：能指着图说「第 3 块和第 7 块是两种世界」，而不是「都挺好看」。
- 成本可控、完全可逆（不碰现有 692 张）。

### 阶段 1（半天）：把美术方向做成系统

- 新建 `fixtures/art/`：`fonts.tsx`（字体角色）+ `ArtDirection.tsx`（={palette, type, texture, grid, motionGrammar} 五件套）。
- 先落 **4 个方向**（阶段 0 里选出的），每个方向一套 token，不允许卡里再手写色值。
- `LOOKS` 保留为调色板底层，`ArtDirection` 引用它；新卡必须声明方向 id。

### 阶段 2（1–2 天）：重皮（不新增卡，只改观感）

- 先重做**首屏 24 张**（打开页面第一眼的那一屏），再按类别分批把「近黑底 + 单强调色」的卡（约 200+ 张）迁到 4 个美术方向里。
- 每批 3–5 张，跑 `render-all --only` + 联系表逐张看，沿用现有流水线。
- 不删卡、不改 id、不动提示词结构。

### 阶段 3（半天）：把"审美"变成可测

- 新增 `tools/style_audit.py`：算配色熵（彩相数分布）、强调色集中度、字体角色覆盖率、纹理覆盖率、文字占比、动效语法种类，输出 `out/look-audit.png` 与一行可比较的分数。
- 接进 build 前检查：新卡不得让「≤2 彩相」的比例回升。

### 阶段 4（可选）：与现有索引打通

- `card-themes.json` / `theme-cards.json` 增加「美术方向」维度，画风推荐按方向过滤（现在只按配色相似）。

## 4.1 阶段 0 结果：十四块样板（2026-12-04 → 12-05 完成）

同一句文案、同一条 90 帧时间轴，只换美术方向。产物：`scenes/plate-*.tsx`、`out/plate-*.png`（定妆帧）、`out/plate-*.mp4`（各 3 秒）、联系表 `out/style-plates.jpg`、串片 `scenes/style-film.tsx` → `out/style-film.mp4`（10 块 × 99 帧、9 段 10 帧切边 = **900 帧 / 30.0 秒**）。

| # | 风格 | 核心技术（全部纯代码） | 单块成本 | 结论 |
|---|---|---|---|---|
| 01 | 瑞士编辑 | 12 栏网格、发丝线、展示衬线 150px、单点朱红 | 1.5h | 直接可用 |
| 02 | 动态字排 | 逐字遮罩错峰 1.5 帧、字距呼吸、超粗黑 210px | 2h | 直接可用 |
| 03 | 孔版印刷 | 双版套印（multiply）、波场半调网点、套准标记 | 2.5h | 可用，需再调网点位置 |
| 04 | 绘图仪钢笔 | 54 条玫瑰线逐条 `dashoffset` 生长、笔尖跟随、尺寸标注、标题栏 | 3h | 直接可用 |
| 05 | 构成主义 | 斜切黑带 + 朱红圆 + **两版套印反白**（`clip-path` 四边形） | 3h | 可用（最"用力"的一块） |
| 06 | 数据即艺术 | 12 节点弦图，权重/弦宽/生长序全部由数据算，非装饰 | 2.5h | 直接可用 |
| 07 | 电影片头 | 字距 0.34→0.06em 呼吸、双光源 light-leak、2.39 遮幅、极缓推镜 | 2h | 直接可用 |
| 08 | 和纸与墨 | 竖排毛笔、四层纸纹、印泥不均的朱红印章、竖排剪裁写入 | 2.5h | 可用，墨晕仍偏"灰雾" |
| 09 | 液态铬（B 组） | three.js 形变二十面体（84.5k 面、顶点正弦/法线逐帧重算）+ `RoomEnvironment` 里自摆 7 块灯箱/黑旗烘 PMREM | 3h | 可用；单球"塑形"偏呼吸，要更明显的液态得加低频扰动 |
| 10 | 玻璃折射（B 组） | `MeshPhysicalMaterial(transmission 1 / thickness 2.4 / ior 1.52 / dispersion 0.6)` + 背后 7 条实体彩色光带 | 3h | 可用；玻璃面刻意不做镜面反射，靠厚边与折射折断识别 |
| 11 | ASCII 半调（B 组） | 96×46 网格对自转环面做稀疏 raymarch（包围球预剔 + 40 步），9 级字符梯度 `' .:-=+*#%'` | 3h | 可用；掠射区字符会退化成横条，症状已知 |
| 12 | 包豪斯构成（C 组） | 2×2 模块台（圆/方/三角/半圆）+ 三原色平涂 + 900 大字；模块从格心缩出、带反向旋转 | 2h | 直接可用；层次靠位置与尺寸，无渐变无阴影 |
| 13 | 扫描线终端（C 组） | 3px 扫描线 + 竖向荫罩栅格 + 磷光 `text-shadow` + 一份模糊副本当余辉 + 44 帧一趟滚动亮带 + 开机白闪 | 2.5h | 可用；曲面是圆角蒙版近似、余辉不是帧累积，卡上写明边界 |
| 14 | 剪纸分层（C 组） | 四层纸片从深到浅依次落下、每层带固定方向投影与切口高光；纸字是两层同形错位 | 2.5h | 直接可用；投影/层深是 shadow + 明度，不是真光照 |

**四条跨样板的结论**

1. **拉开差距的不是特效，是"真字体 + 真留白 + 真网格"**。八块里没有一块用发光、渐变描边、粒子上千；却每一块都和现有卡的 house style 站在两个世界。原因是现有卡几乎全是"深底 + 单强调色 + 等宽小字"，缺的是排版纪律与字体对比，不是效果。
2. **字体是最便宜的一刀**：7 个 woff2 共 11MB、一次接入，所有卡都能用。但有两个真坑：① `bundle()` 必须显式传 `publicDir`（`render.mjs` / `render-all.mjs` / `tools/one.mjs` 三处已补），否则 `staticFile()` 拼出的 `/public/...` 会 404 而**静默回退到系统字体**；② 并发 7 个 `FontFace` 网络加载实测挂 3 个（`NetworkError`），改成 `fetch → ArrayBuffer → new FontFace` 顺序加载才稳；③ 下载的 woff2 可能被截断，必须用 fontTools 校验（`error brotli: decoder failed` 就是半截文件）。
3. **"材质感"不需要引擎**：孔版的网点、绘图仪的描线、和纸的纤维与印章、片头的颗粒，全是确定性函数 + CSS/SVG，没有一张贴图、没有 shader。
4. **边界也要说清**：和纸的墨晕用径向渐变只能做到"灰雾"，要真墨的扩散得上纹理/流体；构造主义的"带子穿字"必须套印两版（`-webkit-text-stroke` 在 168px 下会把字掏空）；书法笔画是字体本身给的，不是代码画出来的。

**验证**：14 张全部 1920×1080 / 30fps / 90 帧；无 `Math.random`、无 `Date`（12–14 三块用 `sin(frame)` 做闪烁/呼吸，仍是确定函数），重复渲染字节一致；每张都看过 0.9s / 2.2–2.6s / 2.9s 三个时点（B/C 组另做 2.9s 定妆帧；C 组的 CRT 另看 0.16s 开机帧）。联系表 `out/style-plates.jpg` 为 4×4（3410×2134，末行空两格）。样板**没有**写进 `cases.json` / `Root.tsx`——它们是"方向样品"，要变成案例卡得再过一道"机制"关（见 4.2）。

**串片（C2）**：`scenes/style-film.tsx` 用 `TransitionSeries` 把 10 块串成 30.0 秒（`10×99 − 9×10 = 900` 帧），转场只用 wipe（7 段）与 flip（2 段，进 07 电影片头 / 13 扫描线终端两个暗场）。选择不是审美偏好而是硬约束：本机 headless 不支持 html-in-canvas 的 `captureElementImage`，`@remotion/transitions` 里 film-burn / dissolve / zoom-blur / crosswarp / book-flip / swap / ripple / dreamy-zoom / cross-zoom / zoom-in-out / linear-blur 全部会抛 `DOMException: captureElementImage requires the canvas to have the content=drawable attribute`；安全的只有 wipe / fade / slide / flip / iris / clock-wipe / none。另外淡入淡出在两块底色差得远时（米白 ↔ 墨黑）会出现"两边各一半"的糊帧，所以主体用切边。角标与进度条不依赖各块内部变量：角标按 `Math.floor((frame − XFADE/2) / (SEG − XFADE))` 取当前块，进度条按 `frame / 900`——两者都能和画面逐帧对上（实测 25s/26s 是 09/10 扫描线终端、28.5s 是 10/10 剪纸分层）。

## 4.2 阶段 1 的第一刀：三族 9 张真卡 + 皮肤对照实验（2026-12-04 完成）

**9 张卡**（已进库，线上 692 → 701；12-05 孔版族再扩 3 张 → 自研工坊 12 张、线上 704，三种新机制见 [README](README.md#自研工坊-12-张2026-12-04--12-05孔版--绘图仪--数据即艺术)）：孔版 `riso-duotone-title` / `riso-stamp-grid` / `riso-poster-turn`，绘图仪 `plotter-curve-trace` / `plotter-network-map` / `plotter-title-block`，数据艺术 `dataart-chord-expand` / `dataart-sunburst-drift` / `dataart-flow-ribbon`。共用 `fixtures/art/`（`fonts.tsx` 字体层、`plate.tsx` 文案与时间轴、`public/fonts/` 7 个 woff2）。逐条说明见 [README](README.md#自研工坊-9-张2026-12-04孔版--绘图仪--数据即艺术)。

**样板 → 卡片的差别**（也是"能不能量产"的判据）：

- 样板只需要"一眼成立"，卡还需要**一个可命名、可复用的机制**：套印收拢、笔尖生长、流带堆叠。
- 样板可以不吃文案槽位；卡必须有 2–4 条槽位，且 `original` 逐字在源码里（否则被 `merge_batches.py` 静默丢弃）。
- 样板允许"静帧好看、动起来一般"；卡在 1.2s / 3.6s 两个时点都要有内容——`plotter-curve-trace` 第一版 1.2s 右侧 2/3 是白纸，返工成三条线同时起笔。

**皮肤对照实验**（`scenes/skin-probe.tsx` → `out/skin-probe.png` / `.mp4`）：同一骨架（同一个 kicker、两行标题、四根柱、一个数字）只换 token，八套皮肤并排。量化结果：

| 皮肤 | 平均亮度 | 亮度标准差 | 平均饱和 | 有效色相数 |
|---|---|---|---|---|
| 现役（深底单色） | 0.083 | 0.118 | 0.122 | 1 |
| 瑞士（纸面衬线） | 0.906 | 0.087 | 0.317 | 1 |
| 孔版（双色叠印） | 0.900 | 0.087 | 0.361 | 3 |
| 图纸（钢笔钢蓝） | 0.914 | 0.104 | 0.364 | 2 |
| 构成（奶油+红） | 0.850 | 0.138 | 0.332 | 3 |
| 和纸（暖纸墨） | 0.867 | 0.078 | 0.391 | 2 |
| 片头（近黑冷白） | 0.098 | 0.124 | 0.110 | 0 |
| 终端（黑底 mono） | 0.072 | 0.083 | 0.073 | 1 |

结论：**亮度跨度 12 倍、色相数 0–3**，说明"换 token 就是换一个世界"成立；但只有把**字族**和**纹理**（颗粒/纸纹/扫描线/网点）也纳入 token 才够——只换颜色会停在"同一个设计师换了配色"。

**下一步（阶段 1 剩余）**：把这三族的 token 抽成 `fixtures/art/tokens.ts`（`--paper`/`--ink`/`--accent`/`--texture`/`--head-font`），让新增卡不写裸色值；再挑 3–5 张老卡按 token 重皮，对照前后。

## 4.3 阶段 2 的第一刀：token 层落地 + 两张老卡重皮（2026-12-05 完成）

**token 层**（`fixtures/art/tokens.ts`）：语义字段 `bg / panel / ink / muted / accent / accent2 / rule / head / body / weight / tracking / frame / radius / texture`，八套皮肤 `SKIN_LIST`，取用 `skin('swiss')`（找不到直接抛错，不静默兜底）。附带四个助手：`isLight(hex)`（相对亮度判底）、`grainOpacity(s)`（浅底 0.06 / 暗底 0.09）、`hairline(s)`（浅底 6% 墨线 / 暗底 7% 白线）、`textureStyle(s)`（扫描线 / 纸纹 / 网点的 CSS 背景，网点用 `rgba(accent2, 0.85)`）、`rgba(hex, a)`。

**纯重构的验收**：`scenes/skin-probe.tsx` 从内联八套色值改成 `SKIN_LIST`，改前/改后各渲一帧 1920×1080 逐像素比对 —— 差异像素（通道和 > 8）**1 / 2073600**，平均差 0.14、最大 4（纯抗锯齿噪声）。结论：token 化没有偷偷改观感，改的是"颜色写在哪"。

**两张老卡重皮**（`out/reskin-sheet.png`，上「改前 / 改后」、下同）：

| 卡 | 原调子 | 重皮 | 动的东西 | 没动的东西 |
|---|---|---|---|---|
| `rc-period-drop` 句点砸落 | 近黑底 + 橙红弹珠 + 无衬线 | `skin('swiss')` 纸面 + 衬线 + 细红点投影 | 底色 / 字色 / 重音 / 字族 / 颗粒 / 落款语言（`PERIOD 坠落` → `句点 · 坠落`） | 弹簧上升、-260→0→-54→0 的弹跳关键帧、49 帧压扁 0.62 |
| `type-caption-rounded-box` 圆角字幕块 | 深紫底 + 亮块 + 无衬线 | `skin('plotter')` 纸面、纸色块、重音蓝描边、衬线正文 | 底 / 块面 / 描边 / 正文与落款字族 | `createRoundedTextBox` 路径、0–34 帧 wipe、逐词弹簧、1.0→1.045 推近 |

两张都只改**皮**：帧数 100、fps 30、关键帧常量、文档槽位全部未动，`git diff` 里没有一行动效逻辑。这说明"重皮"是可控操作，不是重做。

**这一刀暴露的两个系统问题（都已修）**：

1. **提示词抽配色会串色**：`tools/prompts.py` 的 `palette()` 从场景源码（含它 import 的本地文件）抓十六进制，token 卡的颜色不在卡里而在 `tokens.ts`（八套皮肤几十个色值）——会拿到别人的调色板。修法：`_sources()` 遇 `tokens.ts` 直接返回空；新增 `declared_skin(code_rel)` 解析场景里的 `skin('key')`，去 token 表取该套皮肤的 bg/ink/accent，并在【配色】行尾注明「美术 token「swiss」，换皮只改这个 key」。
2. **帧号正则吃十六进制**（更早就存在的坑，这次才被 token 卡的 `#14130f` 触发）：`zh_extra()` 里 `(\d+)f` → 「第 N 帧」会把 `#14130f` 变成 `#第 14130 帧`。修法：先把 `#hex` 换成占位符、替换完再还原。修后全库 701 张的【配色】行 0 条含「帧」字错误（修前 2 张）。

**验收器上线**（`tools/verify_live.mjs`）：过门禁 → 数卡 → 抽 id 核文案/媒体 → 数风格库 → **慢网竞态回归**（700ms 延迟下先点页签，数据迟到必须自动重绘）→ console/网络失败为 0。它当场抓到第三个 bug：异步数据（灵感/画风/风格库）到达前点页签，页面会停在「0 条」且不再重绘；修法 `refreshAfterLoad()` 在数据到达后重放当前页签并保住搜索词。线上复验 10/10 项通过。

**三张补齐，跨度拉满**（A3，2026-12-05）：从"深底近黑 + 等宽"那 42% 里挑了三张**起点最不像**的老卡，各换一套 token：

| 卡 | 起点 | 换成 | 这一换改变了什么 |
| --- | --- | --- | --- |
| `vk-minline` 极简单线 | 白底、1.6px 黑线、300 字重无衬线 | 「终端」`term` | 从"平面设计稿"读成"示波器量测"：深底 + 近灰线 + 3px 扫描线，标注改等宽、标题 50→46px 让给等宽字族 |
| `vk-artdeco` 装饰艺术 | 黑底金线、光扫、镀金光晕 | 「构成」`construct` | 从"1925 夜场"读成"宣言海报"：纸底 + 朱红骨线 + 黑体 900 标题，光扫由 `screen` 改 `multiply`（纸上不能发光，只能压色） |
| `vb-letters3d` 立体大字 | 暗场橙光舞台 + 暖橙挤出色阶 | 「和纸」`ink` | 从"3D 渲染"读成"活字压印"：纸底、毛笔字、挤出色阶由暖橙 `hsl(9+15k, 86-24k%, 15+30k%)` 换成墨阶 `hsl(34,12%,22+50k%)`，地面光斑改纸纹、投影改柔和墨影 |

对照表：`out/reskin-sheet.png`（5 卡 × 前/后 = 10 格，1854×2808），生成器是新增的 `tools/reskin_sheet.py`（可传 `--manifest` 换成任意成对静帧）。五张卡里现在有 5 套不同 token（swiss/plotter/term/construct/ink），全库用 token 的卡从 2 张到 5 张。

**诚实的边界**：几何、帧序、Easing 一行未改，但**不是零改动**——为可读性做了两处微调：`vk-minline` 标题 50→46px（等宽字族更宽），`vk-artdeco` 品牌位 `bottom 40→78` 并提亮（移到画框内，原来在纸上是压在边线外看不见）。这类"同骨架、允许为字族让位"的微调都写在卡内注释里，对照表也是按改后状态出的；不把这种调整说成"一个像素没动"。

**还没做的**：来源徽标仍是 remocn/vibeknow，重皮后观感已与原始组件无关——是否改成「自研工坊（重皮）」需要一次口径决定，暂不动。阶段 2 剩余的机制缺口（网点渐变海报、半调人像、套色错位字）在 B1。

## 5. 验收指标

| 指标 | 现在 | 阶段 2 后目标 |
| --- | --- | --- |
| 近黑底 + 单强调色 | 42% | < 20% |
| 彩相数 ≤ 2 | 80% | < 50% |
| 用了 `ArtDirection` 的卡 | 0 | ≥ 250 |
| 字体角色种类 | 2（黑/宋） | 5（黑/宋/展示衬线/毛笔/等宽数字） |
| 纹理/材质覆盖率 | 11% | ≥ 35% |
| 首屏 24 张的视觉差异 | 同一风格 | 至少 4 种世界 |

## 6. 边界与风险

1. **审美不能靠"加特效"解决**。已装的 effects/light-leaks 只能强化方向，方向错了会更俗。
2. **确定性**：所有新材质必须由 frame 推导（现有约束不变），不能用 `Math.random`。
3. **渲染成本**：shader/3D 类（B 组）单张渲染从 4 秒涨到分钟级，所以 A 组优先。
4. **中文与拉丁不能混用同一套字形规则**：汉字进 ASCII 网格、按空格分词这类坑之前都踩过。
5. **尾随风险**：重皮会动到 200+ 张卡的 `media/` 与 `thumbs/`（约 180MB 重新编码），发布仍走 `build_static.py` + `publish_pages.py`，一次约 15 分钟。
