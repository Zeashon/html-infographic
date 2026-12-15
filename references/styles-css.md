---
AIGC:
  ContentProducer: '001191110102MAD55U9H0F10002'
  ContentPropagator: '001191110102MAD55U9H0F10002'
  Label: '1'
  ProduceID: 'bd4df582-09d0-4139-97e3-512081b383fd'
  PropagateID: 'bd4df582-09d0-4139-97e3-512081b383fd'
  ReservedCode1: '119c80c5-36fa-43ed-8767-70a7ec7b217d'
  ReservedCode2: '119c80c5-36fa-43ed-8767-70a7ec7b217d'
---

# 22 种视觉风格的 CSS 实现

每种风格包含：视觉特征、色板（hex）、CSS 实现要点（背景/字体/边框阴影/纹理装饰的可复制片段）。
适配等级：A = 扁平几何类，CSS 完美复刻；B = 材质质感类，用渐变/阴影近似还原。

## retro-pop-grid（A级 · 已实战验证）

70s 复古波普 + 瑞士网格 + 粗黑边 + 纯色块，无渐变无柔影。

```css
:root { /* 色板 */
  --bg: #F5F0E6;        /* 复古米色画布 */
  --ink: #000000;       /* 纯黑线条与反白块 */
  --pink: #FA8C84; --blue: #7EC8E3; --yellow: #F5C542; --green: #98CBB9;
}
body { font-family: 'Microsoft YaHei','PingFang SC',sans-serif; background: var(--bg); }
/* 万能模块：白底粗黑框，硬阴影位移 */
.mod { border: 8px solid #000; background: #fff; box-shadow: 10px 10px 0 #000; }
/* 黑底反白标题条 */
.mod-head { background: #000; color: #fff; padding: 14px 28px; font-weight: 900; }
/* 四种网格填充图案 */
.checker { background: repeating-conic-gradient(#000 0% 25%, #F5F0E6 0% 50%); background-size: 50px 50px; }
.diag   { background: repeating-linear-gradient(45deg, #000 0 14px, #F5F0E6 14px 28px); }
.dots   { background-image: radial-gradient(#000 30%, transparent 30%); background-size: 34px 34px; }
.solid  { background: #000; }
```

要点：所有元素锚定在网格单元格内，粗黑边 6-10px；留 1-2 个纯装饰格（棋盘/斜纹/波点/纯黑）做呼吸位；数字坐标标签（MOD-1、R-20）用等宽字体压角。

## retro-popup-pop（A级）

80/90s 桌面弹窗堆叠 + 像素感按钮 + 青色画布。

```css
:root { --cyan: #12B8DE; --cream: #F5F0E6; --ink: #000; }
body { background: var(--cyan); font-family: Consolas,'Microsoft YaHei',monospace; }
/* 弹窗：奶油底 + 粗黑框 + 标题栏 + 偏移硬影 */
.win { background: var(--cream); border: 6px solid #000; box-shadow: 14px 14px 0 #000; }
.win-title { background: #000; color: #fff; padding: 8px 14px; font-weight: 900; display: flex; justify-content: space-between; }
/* 复古按钮 */
.btn { border: 5px solid #000; background: #fff; padding: 10px 24px; font-weight: 900; box-shadow: 6px 6px 0 #000; }
/* 进度条 */
.bar { border: 5px solid #000; height: 40px; padding: 6px; }
.bar i { display: block; height: 100%; background: #F5C542; width: 72%; }
```

要点：每个信息块装进窗口/对话框/按钮，禁止漂浮元素；强调块用 ERROR/ALERT 标题栏；装饰文件名（PROBLEMS.EXE）等宽全大写。

## pop-laboratory（A级）

实验室手册 + 蓝图网格 + 荧光强调色。

```css
:root { --grid-bg: #F2F2F2; --teal: #B8D8BE; --alert: #E91E63; --hl: #FFF200; --line: #2D2926; }
body { background: var(--grid-bg);
  background-image: linear-gradient(var(--line) 1px, transparent 1px),
                    linear-gradient(90deg, var(--line) 1px, transparent 1px);
  background-size: 80px 80px; } /* 细网格 */
.coord { font-family: Consolas,monospace; font-size: 26px; letter-spacing: 2px; opacity: .75; }
.hl { background: linear-gradient(transparent 40%, #FFF200 40%, #FFF200 90%, transparent 90%); } /* 荧光笔划过 */
```

要点：每模块压坐标标签（R-20/G-02）；荧光粉 #E91E63 仅用于警示和关键数据；大标题 brutalist 加粗与小号 8pt 式注释形成反差张力；避免彩虹色。

## corporate-memphis（A级）

扁平矢量 + 饱和大色块 + 无描边 + 圆角几何。

```css
:root { --purple: #8B5CF6; --orange: #F97316; --teal: #14B8A6; --yellow: #FACC15; }
.card { border-radius: 24px; background: var(--teal); color: #fff; padding: 32px; } /* 无 border */
body { font-family: 'Microsoft YaHei',sans-serif; background: #FAFAFA; }
```

要点：无任何描边与阴影，靠色块本身的对比分层；几何装饰元素（圆、半圆、波浪）absolute 定位点缀；标题粗黑无衬线。

## bold-graphic（A级）

漫画粗描边 + 半调网点 + 高饱和撞色。

```css
:root { --red: #E63946; --yellow: #FDC500; --blue: #1D6FB8; }
.panel { border: 8px solid #000; background: #fff; }
/* 半调网点背景 */
.halftone { background-image: radial-gradient(#000 45%, transparent 46%); background-size: 18px 18px; }
/* 对话气泡 */
.bubble { border: 6px solid #000; border-radius: 30px; background: #fff; padding: 20px; position: relative; }
```

要点：动作线用 repeating-linear-gradient 细射线；POW/BANG 式爆炸星形用 clip-path polygon；漫画分格 border 分隔。

## technical-schematic（A级）

工程蓝图 + 尺寸标注 + 等宽字。

```css
:root { --bp: #1E3A5F; --bp-line: #7FA8D9; --amber: #F59E0B; }
body { background: var(--bp); color: #fff;
  background-image: linear-gradient(rgba(127,168,217,.25) 1px, transparent 1px),
                    linear-gradient(90deg, rgba(127,168,217,.25) 1px, transparent 1px);
  background-size: 60px 60px; }
.dim { font-family: Consolas,monospace; color: var(--amber); } /* 标注 */
.frame { border: 2px solid var(--bp-line); } /* 细线框，区别于波普粗边 */
```

要点：白线细框 + 琥珀色标注 + 十字准星（::before/::after 定位短交叉线）；全大写等宽标签；尺寸线用 border + 端点短竖线。

## ui-wireframe（A级）

灰阶线框 + 占位符 + 红线标注。

```css
:root { --l: #E5E5E5; --m: #9CA3AF; --d: #374151; --blue: #3B82F6; --red: #EF4444; }
.box { border: 2px solid var(--m); background: #fff; border-radius: 8px; }
.xmark::before { content: '✕'; } /* 图片占位叉 */
.note { font-family: Consolas,monospace; color: var(--red); font-size: 20px; } /* 红线标注 */
```

要点：整体灰阶，仅交互蓝与强调红两色；框内画占位骨架（灰条 .ph { background: var(--l); height: 16px; }）。

## subway-map（A级）

交通线路图 + 45°/90° 折线 + 站点圆点。

```css
.line { height: 14px; border-radius: 7px; background: #E63946; } /* 水平线段 */
.line.v { width: 14px; height: 120px; }
.station { width: 28px; height: 28px; border-radius: 50%; background: #fff; border: 6px solid #E63946; }
/* 45° 转角：用正方形旋转或 clip-path */
.corner { width: 14px; height: 14px; background: #E63946; transform: rotate(45deg); }
```

要点：线路色板红/蓝/绿/黄/橙各配一条信息线；换乘站用双环（outline 叠加）；站名标签贴站点，白底小字框。

## pixel-art（A级）

8-bit 像素 + 硬边 + 扫描线。

```css
body { font-family: Consolas,monospace; background: #0A0A1A; color: #fff;
  image-rendering: pixelated; }
/* 像素字效：多重硬阴影模拟像素厚度 */
.px-text { text-shadow: 4px 4px 0 #E91E63, 8px 8px 0 #000; font-weight: 900; }
/* 扫描线覆层 */
.scanlines::after { content:''; position: absolute; inset: 0;
  background: repeating-linear-gradient(transparent 0 6px, rgba(0,0,0,.35) 6px 8px); }
```

要点：色板限 NES 五色内；像素图标用 box-shadow 位移画格子（1 个 div 的多重 box-shadow 可画 8×8 像素图）；渐变禁用，用 dithering 错位小格子模拟过渡。

## knolling（A级）

俯视平铺 + 90° 排列 + 等距网格。

```css
:root { --mat: #1A1A1A; } /* 深色垫布 */
body { background: var(--mat); }
.grid-flat { display: grid; grid-template-columns: repeat(4, 1fr); gap: 24px; }
.item { background: #fff; border-radius: 8px; padding: 20px; text-align: center; }
```

要点：一切 90° 对齐、等距分布、零重叠；每件"物品"是圆角白卡 + 物品名标签；阴影统一右下 8px 淡影，模拟俯拍浮起。

## ikea-manual（A级）

极简线条 + 步骤编号 + 箭头。

```css
body { background: #fff; color: #111; font-family: 'Microsoft YaHei',sans-serif; }
.step-num { font-family: Consolas,monospace; font-size: 64px; font-weight: 700; color: #111; }
.frame { border: 4px solid #111; border-radius: 12px; } /* 无底色，只描线 */
.arrow { font-size: 48px; color: #111; }
.warn { color: #E63946; } /* 仅警示用红 */
```

要点：大量留白，细线描边不加底色填充；步骤号大而突出；文字极少，靠编号与箭头叙事；火柴人插画用简笔 SVG/CSS 圆头线条。

## cyberpunk-neon（A级）

深底霓虹发光 + 故障效果（CSS 发光是强项，完美适配）。

```css
:root { --pink: #FF00FF; --cyan: #00FFFF; --bg: #0A0A0A; }
body { background: var(--bg); background-image: linear-gradient(rgba(0,255,255,.06) 1px, transparent 1px),
                    linear-gradient(90deg, rgba(0,255,255,.06) 1px, transparent 1px);
  background-size: 50px 50px; color: #eee; font-family: Consolas,'Microsoft YaHei',monospace; }
.neon-p { color: #fff; text-shadow: 0 0 10px var(--pink), 0 0 30px var(--pink), 0 0 60px rgba(255,0,255,.5); }
.neon-c { color: #fff; text-shadow: 0 0 10px var(--cyan), 0 0 30px var(--cyan); }
.frame-p { border: 3px solid var(--pink); box-shadow: 0 0 20px rgba(255,0,255,.6), inset 0 0 20px rgba(255,0,255,.2); }
/* 故障抖动：双色错位残影 */
.glitch { position: relative; }
.glitch::before { content: attr(data-t); position: absolute; left: -4px; top: 0; color: var(--cyan); opacity: .8; clip-path: inset(0 0 55% 0); }
.glitch::after  { content: attr(data-t); position: absolute; left: 4px; top: 2px; color: var(--pink); opacity: .8; clip-path: inset(60% 0 0 0); }
```

要点：深底 + 网格 + 双色霓虹（品红/青）限定主色；文字和边框加多层 glow；扫描线覆层同 pixel-art。

## chalkboard（B级）

黑板底 + 彩色粉笔 + 手绘涂鸦。

```css
:root { --board: #1C2B1C; --chalk: #F5F5F5; }
body { background: var(--board); color: var(--chalk);
  font-family: 'KaiTi','STKaiti','Microsoft YaHei',serif; }
/* 粉笔质感：多层细阴影扩散模拟粉尘 */
.chalk-y { color: #FFE566; text-shadow: 0 0 1px #FFE566, 0 0 6px rgba(255,229,102,.4); }
.chalk-p { color: #FF9999; text-shadow: 0 0 1px #FF9999, 0 0 6px rgba(255,153,153,.4); }
.chalk-b { color: #66B3FF; } .chalk-g { color: #90EE90; } .chalk-o { color: #FFB366; }
.frame { border: 6px dashed rgba(245,245,245,.85); border-radius: 12px; } /* 手绘虚线框 */
```

要点：楷体字体栈给手写感；粉笔色板黄/粉/蓝/绿/橙五色做层级；装饰涂鸦（星、箭头、下划线）用 Unicode 字符 ✦ ➜ ⌒ 直接排版；禁用完美几何与光效。

## aged-academia（B级）

羊皮纸 + 衬线 + 老派科学插画。

```css
:root { --paper: #F4E4BC; --sepia: #704214; --faded-red: #A34A3A; }
body { background: var(--paper); color: var(--sepia);
  font-family: Georgia,'STZhongsong','SimSun',serif; }
/* 纸张做旧：大颗粒噪点 */
.paper-grain::before { content:''; position: absolute; inset: 0; opacity: .5;
  background-image: radial-gradient(rgba(112,66,20,.12) 1px, transparent 1px); background-size: 7px 7px; }
.frame { border: 3px double var(--sepia); padding: 6px; } /* 双线老式框 */
.frame > div { border: 1px solid var(--sepia); }
.annotation { font-style: italic; color: var(--faded-red); font-size: .85em; } /* 红色批注 */
```

要点：衬线字体 + 首字下沉 + 拉丁文式编号（Fig. 1 / I. II. III.）；双线边框；红色斜体批注是灵魂；咖啡渍用 radial-gradient 褐色半透明圆。

## morandi-journal（B级）

莫兰迪暖色 + 手帐胶带 + 圆角卡片。

```css
:root { --cream: #F5F0E6; --teal: #7BA3A8; --terra: #D4956A; --ink-brown: #4A4540; --pale: #F5E6C8; }
body { background: var(--cream); color: var(--ink-brown); font-family: 'KaiTi','STKaiti','Microsoft YaHei',serif; }
.card { background: #fff; border: 3px dashed var(--teal); border-radius: 18px; padding: 24px; }
.badge { background: #6B9080; color: #fff; border-radius: 999px; padding: 8px 20px; }
.num { color: var(--terra); font-size: 1.2em; font-weight: 700; }
/* 和纸胶带 */
.washi { width: 160px; height: 36px; background: repeating-linear-gradient(45deg, var(--pale) 0 10px, #D4B483 10px 20px);
  transform: rotate(-3deg); opacity: .85; position: absolute; top: -18px; left: 24px; }
```

要点：圆角卡 + 虚线框 + 斜贴胶带营造手帐拼贴感；莫兰迪色克制低饱和；角落装饰小房子/星星用 Unicode 🏠 ✦ ☁；数字用陶土橙放大。

## hand-drawn-edu（B级）

马卡龙色块 + 手绘抖动 + 火柴人。

```css
:root { --cream: #F5F0E8; --charcoal: #2D2D2D;
  --mac-blue: #A8D8EA; --mac-mint: #B5E5CF; --mac-lav: #D5C6E0; --mac-peach: #FFD5C2; --coral: #E8655A; }
body { background: var(--cream); color: var(--charcoal); font-family: 'KaiTi','STKaiti','Microsoft YaHei',serif; }
/* 手绘抖动边：不规则 border-radius */
.wobble { border: 4px solid var(--charcoal); border-radius: 255px 15px 225px 15px / 15px 225px 15px 255px; padding: 20px; }
.zone-blue { background: var(--mac-blue); } .zone-mint { background: var(--mac-mint); }
```

要点：每信息区一块马卡龙色（最多 4 色）；所有框用不规则 border-radius 制造手绘感；珊瑚红只给关键数据；火柴人/简笔图标可用 Unicode（🏃 💡 ✔）或 CSS 线条；区块间留白要足。

## kawaii（B级）

粉彩 + 圆角 + 爱心星星。

```css
:root { --pink: #FFB6C1; --mint: #98D8C8; --lav: #E6E6FA; --cream: #FFF9F4; }
body { background: var(--cream); font-family: 'Microsoft YaHei',sans-serif; }
.card { background: var(--pink); border-radius: 30px; border: 6px solid #FFF; box-shadow: 0 8px 0 rgba(255,182,193,.5); padding: 28px; }
.blush { color: #FF8FA3; } /* 腮红粉强调 */
```

要点：超大圆角 + 白色粗描边 + 糖果软影；装饰 ❤ ★ ✧ 随处散落（低透明度）；字体圆体优先（'Yuanti SC','YouYuan' 备选）。

## craft-handmade（B级）

剪纸拼贴 + 暖纸纹 + 手作感。

```css
:root { --paper: #FFF8F0; --kraft: #F5F0E6; }
body { background: var(--paper); font-family: 'KaiTi','Microsoft YaHei',serif; }
/* 纸片层叠：柔和投影 + 微旋转 */
.cut { background: #fff; border: 3px solid #2D2D2D; box-shadow: 4px 6px 0 rgba(0,0,0,.12); transform: rotate(-1.5deg); }
.tape { background: rgba(245,230,150,.7); transform: rotate(4deg); padding: 4px 18px; }
```

要点：每张纸片微旋转 ±3° 错落；胶带贴角；锯齿撕裂边可用 radial-gradient 锯齿 mask 近似；暖色纸底 + 蜡笔色系。

## storybook-watercolor（B级）

水彩晕染 + 柔和插画。

```css
:root { --wash-blue: #C5D8E4; --wash-green: #C8DCC0; --wash-earth: #E4D5C0; --paper: #FDFBF5; }
body { background: var(--paper); font-family: Georgia,'KaiTi',serif; }
/* 水彩晕染：多层 radial-gradient 半透明叠 */
.wash { background:
  radial-gradient(closest-side, rgba(197,216,228,.9), rgba(197,216,228,.4) 70%, transparent),
  radial-gradient(closest-side at 70% 60%, rgba(200,220,192,.7), transparent 80%); }
```

要点：色块边缘必须虚化（radial-gradient 渐隐或 blur 滤镜）；同区叠 2-3 层透明度不同的色斑模拟颜料沉积；大量留白 + 细线插画；衬线/楷体慢节奏排版。

## claymation（B级）

黏土质感 + 圆润 + 指纹感。

```css
:root { --clay-bg: #E8E4DC; }
body { background: var(--clay-bg); font-family: 'Microsoft YaHei',sans-serif; }
/* 黏土字/块：内高光 + 内阴影 + 大圆角 */
.clay { background: #F49FBC; border-radius: 32px;
  box-shadow: inset 0 10px 14px rgba(255,255,255,.55), inset 0 -12px 16px rgba(0,0,0,.18), 0 12px 24px rgba(0,0,0,.15); }
/* 指纹纹路覆层 */
.thumb::after { content:''; position: absolute; inset: 0; border-radius: inherit; opacity: .18;
  background-image: repeating-radial-gradient(circle at 30% 30%, transparent 0 5px, rgba(0,0,0,.5) 5px 6px); }
```

要点：饱和黏土色块 + 强圆角 + 内高光内阴影组合出体积感；无锐利直角；浅影摄影棚灰底。

## origami（B级）

折纸几何 + 折痕 + 硬影。

```css
:root { --paper-w: #FAFAF7; }
body { background: #EDEDEA; font-family: 'Microsoft YaHei',sans-serif; }
/* 折痕面：两半不同明度的 linear-gradient 硬分界 */
.fold { background: linear-gradient(115deg, #F08080 0 50%, #D96060 50% 100%); }
.fold-2 { background: linear-gradient(25deg, #87CEEB 0 50%, #5F9EC9 50% 100%); }
/* 硬投影 */
.cast { filter: drop-shadow(10px 12px 0 rgba(0,0,0,.28)); }
```

要点：低多边形感——每形状切 2-4 个折面（linear-gradient 50% 硬线即折痕）；纯色硬投影禁用羽化；多面体用 clip-path polygon 切角。

## lego-brick（B级）

积木凸点 + 原色块 + 拼装感。

```css
:root { --brick-red: #C4281C; --brick-blue: #0055BF; --brick-yellow: #F2CD37; --brick-green: #237841; }
body { background: #D3D3D3; font-family: 'Microsoft YaHei',sans-serif; } /* 灰色底板 */
.brick { background: var(--brick-red); border-radius: 6px; padding: 18px;
  box-shadow: inset 0 6px 8px rgba(255,255,255,.35), inset 0 -8px 10px rgba(0,0,0,.25); }
/* 凸点：网格排布的圆 */
.studs { display: grid; grid-template-columns: repeat(4, 26px); gap: 10px; }
.stud { width: 26px; height: 26px; border-radius: 50%;
  background: inherit; box-shadow: inset 0 4px 5px rgba(255,255,255,.4), inset 0 -4px 5px rgba(0,0,0,.3); }
```

要点：经典四原色 + 灰底板；每模块顶部一排凸点圆；塑料高光用 inset 上白下黑；步数编号用积木说明书式圆形编号。