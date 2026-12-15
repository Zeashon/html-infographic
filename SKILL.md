---
name: html-infographic
description: Build infographics as HTML/CSS pages rendered to pixel-perfect PNG via headless-browser screenshot. Text is typeset by the browser, so every Chinese character, digit, and English word is 100% accurate — fundamentally eliminating the wrong-glyph errors inherent to AI image generation. Use ONLY when the user explicitly requests the HTML route for an infographic, e.g. "用HTML做信息图", "HTML制图", "用网页做图", "别用AI生图，用代码画", "make this infographic in HTML", or equivalent. When the user does NOT explicitly request HTML, use the `infographic` skill (AI image generation) instead — do not trigger this skill on generic infographic requests. Exception — for text-dense Chinese card sets (自媒体贴图 / 文件解读卡片 / 方法论拆解 / 清单式干货图) where every character must render exactly, default to this HTML route even without an explicit request, because at that text density AI image generation cannot guarantee glyph accuracy.
name_cn: HTML制图大法
description_cn: 用 HTML/CSS 编写信息图页面，经无头浏览器截图导出像素级 PNG。文字由浏览器排版，中文、数字、英文 100% 精确零错字，源文件可随时改字重新导出。仅在用户明确指定"用 HTML 制作信息图"时使用；普通信息图请求走 AI 生图技能。例外：文字密集的中文贴图/解读卡片默认走本技能（零错字硬要求）。
create_source: super-agent-skill-creator
AIGC:
  ContentProducer: '001191110102MAD55U9H0F10002'
  ContentPropagator: '001191110102MAD55U9H0F10002'
  Label: '1'
  ProduceID: '25f01ba0-1acb-4c8e-bdf0-8bc03933e0f0'
  PropagateID: '25f01ba0-1acb-4c8e-bdf0-8bc03933e0f0'
  ReservedCode1: 'dd71eceb-c0b5-484c-981d-df1510bd7efb'
  ReservedCode2: 'dd71eceb-c0b5-484c-981d-df1510bd7efb'
---

# HTML 制图大法

单文件 HTML（内嵌 CSS）→ 无头浏览器渲染 → 截图导出 PNG。文字由浏览器排版而非模型"画"出来，**零错别字**是本技能的立身之本；HTML 源文件保留，改字 30 秒重导出新图。

与 `infographic` 技能（AI 生图）分工：用户点名 HTML → 本技能；未点名 → infographic。**例外**：文字密集的中文卡片组（自媒体贴图、文件解读卡、方法论拆解、清单式干货图）对零错字是硬要求，用户未点名 HTML 也默认走本技能——该文字密度下 AI 生图无法保证字形准确（实战：Anthropic Agent 手册解读 → 5 张 3:4 贴图，未点名 HTML，HTML 路线零错字交付并通过两轮迭代验收）。两者共享同一套 22 种视觉风格与 21 种布局语言，本技能提供其 CSS 实现。

## 工作流

### Step 0: 问清两个参数，立即开工

用户触发本技能时，只确认 **比例** 和 **风格** 两件事（若用户消息已明确指定则直接跳过）。用 Question 工具一次性问完：

- **比例**：竖版 9:16（小红书/抖音/朋友圈）、方形 1:1、横版 16:9（PPT/公众号头图）、3:4、4:3，或自定义 W:H
- **风格**：从下方风格速查表推荐 3-4 个适合内容调性的选项，让用户挑

参数确定后**不再追问、不设额外确认门**，直接进入制作。素材不足时（无内容来源），请用户提供内容。

### Step 1: 画布像素化

按确认的比例换算画布像素，写死在 CSS 中（`html, body { width: Wpx; height: Hpx; overflow: hidden; }`）：

| 比例 | 像素 | 典型用途 |
|------|------|----------|
| 9:16 | 1440×2560 | 小红书、抖音、朋友圈竖图（标准） |
| 9:16 | 1800×3200 | 同上，发抖音/视频号等压缩平台时用（576万像素，字更清晰） |
| 3:4 | 1536×2048 | 小红书图文 |
| 1:1 | 2048×2048 | 方形分享图 |
| 4:3 | 2048×1536 | PPT 插页 |
| 16:9 | 2560×1440 | 公众号头图、PPT 封面 |
| 2.35:1 | 2560×1088 | 网页横幅 |

自定义比例按短边 1440-2048 等比换算，保证总像素在 200 万-600 万之间。

**自定义长度长图（如 1080×N 超长图）严禁预先写死高度**：高度未知时先按内容写 HTML（grid 行全 `auto`、不设 html/body 高度），渲染后 evaluate 量出 `.poster` 自然高度，再把该值锁定为画布高度重渲染。预先拍脑袋定高度（如 7200px）而内容实际只需 3500px 时，`1fr` 弹性行会把缺口全部吞成一条巨大空白带。

### Step 2: 内容结构化

从用户素材提取：标题（1 句）、模块（3-6 个信息区）、数据点（逐字保留，严禁改写数字）、落款/地址行。为每个模块分配：模块标题、正文要点、视觉强调元素。

HTML 路径的文字策略与 AI 生图相反：**放心写长文字和精确数字**——浏览器排版不怕字多，但仍遵循信息图密度原则，每个模块控制在 3-6 条短句，关键数字放大突出。

**内容预算（防溢出第一道关）**：固定画布下每个模块的可用高度 ≈ (画布高 - padding - gap×行数) / 模块数。例如 9:16 画布 2560px、8 行 grid、gap 12px、padding 72px → 每模块约 290px。多页 PDF/长文摘要时，**先按预算裁剪内容再写 HTML**，而非写完再压缩——从 4000px 压到 2560px 需要多轮迭代，而从 2700px 微调到 2560px 只需一轮。

### Step 3: 查风格 CSS 参考，选定布局模式

1. 读 `references/styles-css.md` 中用户选定风格的章节，取其 palette、字体栈、边框阴影、背景纹理的具体 CSS 片段
2. 读 `references/layouts-css.md`，按内容结构选定布局（并列选 bento-grid/dense-modules，流程选 linear-progression，对比选 binary-comparison/comparison-matrix，层级选 hierarchical-layers 等），取其 grid 骨架
3. 两者自由组合，风格速查表中的适配等级提示该风格的 CSS 还原度（A级扁平几何完美复刻，B级质感近似）

### Step 4: 编写单文件 HTML

写 `infographic/{topic-slug}/infographic.html`（目录不存在时先 `New-Item -ItemType Directory -Force` 创建）：

- 单文件，`<style>` 内嵌全部 CSS，不依赖外部资源（截图环境离线可用）
- `.poster` 容器用 CSS Grid 划分模块，`grid-template-rows` 中**预留一个 `1fr` 弹性行**（通常放装饰带或拉大某个模块），用于吸收高度误差。**⚠️ `1fr` 仅适用于"内容≈画布高"的固定比例画布**：内容远小于画布时（尤其自定义长度长图），`1fr` 行会把全部剩余高度吞成一条巨大空白带（实测 7200px 画布、内容 3533px，某区块被拉到 4193px，卡下方约 3600px 空白）——此时改用全 `auto` 行 + 量高锁定（见 Step 1 与 rendering-pipeline.md 第 2 节）
- 装饰图案优先用纯 CSS：`repeating-conic-gradient` 棋盘格、`repeating-linear-gradient` 斜纹、`radial-gradient` 波点、`box-shadow` 硬阴影位移
- 中文字体栈 `'Microsoft YaHei', 'PingFang SC', sans-serif`；等宽 `Consolas, monospace`；衬线 `Georgia, 'SimSun', serif`；手写感 `'KaiTi', 'STKaiti'`
- 文字对比度必须达标：深色文字配浅底，浅色文字配深底，禁用灰底灰字

### Step 5: 渲染验证循环

按 `references/rendering-pipeline.md` 执行（该文件包含完整命令模板与踩坑清单）：

1. 起 HTTP 服务器（Playwright 禁止 `file://` 协议，必须走 `http://localhost:PORT/`）
2. Playwright 打开页面 → `evaluate` 检查布局：`scrollHeight == 画布高`、底部模块 `bottomFullyVisible: true`
3. **溢出修复优先级**（按溢出量分级处理）：
   - **溢出 > 100px（大溢出）**：先砍内容——删减模块内条目数、合并同类项、长句改短句。1fr 弹性行只能吸收 10-30px 误差，无法消化大溢出，CSS 压缩再怎么调也救不回来
   - **溢出 30-100px（中溢出）**：压 grid gap（14→12→10）→ 压模块 padding（20→16→14）→ 压非关键字号（正文 17→16→15.5，标题等比缩）
   - **溢出 < 30px（微溢出）**：压弹性行 `min-height`（20→12→0）→ 微调 `padding` 上下各 2-4px → gap 再减 1-2px
   - 每改一轮 evaluate 一次，确认 `bodyHeight ≤ 画布高` 且 `bottomFullyVisible: true`
4. 截图前先把浏览器视口宽度调成画布宽度（`playwright_browser_resize` 到 W×800）——fullPage 截图按**视口宽度**而非画布 CSS 宽度输出，视口比画布宽时 PNG 右侧会出现整条空白（实测 1447px 视口截 1080px 画布，PNG 变成 1447 宽）。然后截图（fullPage）→ 用 `image_understanding` 逐字验证图上全部文字；视觉模型报告的"错别字"**先 grep HTML 源文件核对**——小字号中文的 OCR 误读率很高（实测把"林泽川"读成"林泽州"、"$50"读成"$550"），源文件正确即无需修改
5. 零错误 + 布局完整才算通过；有任何问题回到 Step 4 改 HTML 重渲染（HTML 路径的迭代是确定性的，改什么好什么，不存在 AI 生图"重新掷骰子"的回归风险）

### Step 6: 归档交付，停服务器

- PNG 归档为 `infographic/{topic-slug}/infographic-html.png`，HTML 源文件一并保留在目录中
- 按 Question 工具或文字向用户报告：比例、风格、输出路径、图上文字验证结果
- 停掉 HTTP 服务器（验证 PID 归属后 kill，模板见 rendering-pipeline.md）
- 用户后续改字/改版请求：直接改 HTML 源文件 → 重走 Step 5 渲染导出，30 秒级完成，**严禁**因改字推翻整体设计

### Step 7: 多页信息图（N 页一套）

用户要"13页/多页/一套图"时，**不要拆成 N 个 HTML 文件**——单文件内放 N 个 `.poster`（每页一个，同尺寸），JS 切换显示后逐页截图。**页数规划先估密度**：用户对大片留白的容忍度远低于对页数变化的容忍度，密度阶梯逐级上调——单条目页内容占不到画布 70% 时升到每页 2 个条目（左右分栏、结构完全对称）；条目多（≥8 个）且单条内容中等（照片+6 个左右信息模块）时，双条目两根高窄栏的观感仍可能被打回，直接上**每页 4 条目 2×2 网格**（`grid-template-columns:1fr 1fr; grid-template-rows:1fr 1fr`，每格约 660×1150px，字号/边框/阴影较双条目版整体缩约 15%，照片框 380→330px）。实战演进：12 条目"1 总览+12 单条目页"（留白约 40% 被打回）→"1 总览+6 双条目页"（页面已填满仍被嫌丑）→"1 总览+3 个 2×2 页"共 4 页（验收通过）：

1. **数据驱动生成**：数据量大（如 12 个鱼种 × 每页 8 项指标）时，先写 Python 生成脚本（结构化数据 + 渲染循环），输出单文件 HTML。手写 N 份近重复 HTML 又慢又易错；脚本改数据 30 秒重生成。改脚本用 multiedit 批量替换报"找不到 oldString"时**勿假设零改动**——multiedit 非原子，报错前可能已应用部分编辑留下半成品（实战：多余 </div> + 页脚被误替换），失败后先重读文件核实实际状态再修。**报成功同样勿假设零丢失**：multiedit 偶发静默丢一条编辑（实战 5 条丢 1 条，`<br>` 未落盘，重截图后识图 QA 仍报旧问题、一度误判修复无效），关键编辑后 grep 复核落盘再重渲染。
2. **页面结构**：每个 `.poster` 独立成页，默认 `display: none`，仅当前页 `flex`。
3. **逐页布局验证**：for 循环 evaluate 每页 `scrollHeight == 画布高` 且 `bottomFullyVisible: true`（脚本见 rendering-pipeline.md 第 2 节，套进循环即可）。
4. **逐页截图**：`run_code_unsafe` 循环 `page.evaluate` 切换显示 → `waitForTimeout(200)` → `page.screenshot(fullPage)`，文件名 `page01.png … pageNN.png`。
5. **文字验证抽样**：总览页 + 含安全警示/特殊字符的页（如毒刺、汞风险、过敏提示）必验，其余页可跳过——HTML 路径零错字是常态，抽样是保险。
6. **归档**：源 HTML + `page01.png…pageNN.png` 同目录交付，改字仍走"改源文件→重渲染"。

**变体：自媒体贴图成套卡片（纵向堆叠 + 元素截图）**。文字密集的解读贴图（小红书/公众号图文，N ≤ 10 张）可不用 display:none 切换：N 张 `.sheet` 纵向堆叠在同一 HTML，`body{zoom:2}` 以 1080 逻辑宽设计、viewport 调到 2160×2880 后逐张元素截图（`target:"#sN"`）直接导出 2K。内容规划（叙事弧、钩子标题、张数映射）、逐卡溢出检查、识图 QA 循环与布局坑位清单见 `references/social-card-sets.md`。

### Step 8: 实物照片入图（PPTX/本地图片素材）

用户要求"带上实物照片/配图"时（素材常在 PPTX 里），细节按 `references/photos-and-density.md` 执行，核心规则：

1. **提取**：PPTX 本质是 ZIP，解压后实拍照片在 `ppt/media/`（jpeg/jpg；1-2KB 的 png/svg 多为图标装饰，一般用不上）。
2. **映射**：按 `ppt/slides/slideN.xml` 中 `r:embed` 的**出现顺序**对照 `ppt/slides/_rels/slideN.xml.rels` 翻译成 media 文件名——rId 编号与画面顺序不保证一致，禁止靠猜。
3. **嵌入**：照片转 base64 data URI 内嵌进单文件 HTML，保持离线自包含（2MB 级 HTML 渲染无压力）；缺图条目用 CSS 插画兜底，并在交付说明中注明。
4. **object-fit 铁律**：主体完整优先的照片（动物/产品/人物）一律 `object-fit: contain` + 同色系底，**禁用 cover**——cover 截头去尾，用户零容忍；纯装饰背景图才可用 cover。
5. **照片弹性填满空白**：照片块用 `flex:1` 弹性填充剩余空间，消除模块间留白——但**必须给 grid 容器和 grid items 都加 `min-height:0`**，否则 grid 内容的 min-height 会撑溢出画布（实测 3200→3483）。完整写法：`.fish-grid { flex:1; min-height:0; }` + `.fish-card { min-height:0; overflow:hidden; }` + `.fc-photo { flex:1; min-height:120px; }`。早期版本曾因漏加 `min-height:0` 导致溢出而误判"禁用 flex:1"，实际 flex:1 + min-height:0 才是正解。

## 风格速查表（22 种）

提问时从中推荐；制作时读 `references/styles-css.md` 对应章节取 CSS 实现。

| 风格 | 一句话特征 | CSS 适配 |
|------|-----------|---------|
| retro-pop-grid | 70s 复古波普+瑞士网格+粗黑边+纯色块 | A 已实战验证 |
| retro-popup-pop | 80/90s 弹窗+像素+青色画布 | A |
| pop-laboratory | 蓝图网格+坐标标签+荧光强调 | A |
| corporate-memphis | 扁平矢量+饱和色+无描边 | A |
| bold-graphic | 漫画粗描边+半调网点+冲击色 | A |
| technical-schematic | 工程蓝图+标注+等宽字 | A |
| ui-wireframe | 灰阶线框+占位符 | A |
| subway-map | 交通线路+45°/90° 折线+站点 | A |
| pixel-art | 8-bit 像素+硬边+扫描线 | A |
| knolling | 俯视平铺+90° 排列+等距 | A |
| ikea-manual | 极简线条+步骤编号+箭头 | A |
| chalkboard | 黑板底+彩色粉笔+手绘涂鸦 | B |
| cyberpunk-neon | 深底霓虹发光+故障效果 | A |
| aged-academia | 羊皮纸+衬线+科学插画 | B |
| morandi-journal | 莫兰迪色+手帐+胶带贴纸 | B |
| hand-drawn-edu | 马卡龙色块+手绘抖动+火柴人 | B |
| kawaii | 粉彩+圆角+爱心星星 | B |
| craft-handmade | 剪纸拼贴+暖色纸纹 | B |
| storybook-watercolor | 水彩晕染+柔和插画 | B |
| claymation | 黏土质感+圆角+指纹感 | B |
| origami | 折纸几何+折痕+硬影 | B |
| lego-brick | 积木凸点+原色块+拼装感 | B |

A级=扁平几何类，CSS 完美复刻；B级=材质质感类，用渐变/阴影/滤镜近似还原，选它们时向用户说明"质感近似"。

## Resources

- `references/styles-css.md` — 22 种风格的 CSS 实现（palette、字体栈、纹理片段、装饰代码）
- `references/layouts-css.md` — 21 种布局的 Grid 骨架模式
- `references/rendering-pipeline.md` — 渲染管线：HTTP 服务器模板、截图限制、布局验证脚本、溢出修复、踩坑清单
- `references/photos-and-density.md` — 实物照片入图：PPTX 图片提取与条目映射、base64 嵌入、object-fit 规则、照片位置与留白密度
- `references/social-card-sets.md` — 自媒体贴图成套卡片：路线决策（文字密集默认 HTML）、zoom 2K 技法（含 zoom 下测量口径）、逐卡溢出检查、识图 QA 循环、布局坑位清单（含断词手动 <br> 修复）、交付卫生