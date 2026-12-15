---
AIGC:
  ContentProducer: '001191110102MAD55U9H0F10002'
  ContentPropagator: '001191110102MAD55U9H0F10002'
  Label: '1'
  ProduceID: '1b68efd8-489f-4997-96ae-b2190cb8ae85'
  PropagateID: '1b68efd8-489f-4997-96ae-b2190cb8ae85'
  ReservedCode1: '12c210ab-aba7-4c49-99fe-cbb20426d224'
  ReservedCode2: '12c210ab-aba7-4c49-99fe-cbb20426d224'
---

# 21 种布局的 CSS Grid 骨架

布局决定信息结构。选择依据内容形态：并列 → bento-grid/dense-modules；流程 → linear-progression/winding-roadmap；对比 → binary-comparison/comparison-matrix；层级 → hierarchical-layers；辐射 → hub-spoke/circular-flow。

所有骨架基于 `.poster` 单容器 CSS Grid。通用模式：`grid-template-rows` 预留一个 `1fr` 弹性行吸收高度误差（见 SKILL.md Step 4）。

## 并列总览类

### bento-grid（多主题总览，默认推荐）

不等宽模块混排，主次分明。

```css
.poster { display: grid; grid-template-columns: repeat(4, 1fr); gap: 24px; }
.big   { grid-column: span 2; grid-row: span 2; }  /* 焦点大格 */
.wide  { grid-column: span 2; }
.small { grid-column: span 1; }
```

### dense-modules（高密度模块化，竖版首选，已实战验证）

纵向堆叠：标题块 → 3-5 个功能模块 → 装饰弹性行 → 底部落款。

```css
.poster { display: grid; grid-template-rows: auto auto auto auto auto 1fr auto; gap: 20px; }
.mod { border: 8px solid #000; display: flex; flex-direction: column; }
.mod-head { display: flex; justify-content: space-between; padding: 14px 28px;
  border-bottom: 8px solid #000; font-size: 46px; font-weight: 900; }
```

### periodic-table（分类收藏）

元素周期表式网格，类别按列分区。

```css
.table { display: grid; grid-template-columns: repeat(6, 1fr); gap: 12px; }
.element { border: 5px solid #000; padding: 12px; text-align: center; }
.gap-cell { visibility: hidden; }  /* 周期表留空格制造节奏 */
```

### knolling 平铺 / dashboard（指标看板）

dashboard：KPI 大数字卡。

```css
.kpis { display: grid; grid-template-columns: repeat(4, 1fr); gap: 24px; }
.kpi { text-align: center; }
.kpi .num { font-size: 96px; font-weight: 900; }  /* 大数字是主角 */
.kpi .label { font-size: 28px; opacity: .8; }
```

## 流程时序类

### linear-progression（线性步骤）

```css
.steps { display: grid; grid-template-columns: repeat(4, 1fr); gap: 20px; }
.step { position: relative; text-align: center; padding-top: 56px; }
.step .num { position: absolute; top: -20px; left: 50%; transform: translateX(-50%);
  width: 74px; height: 74px; border-radius: 50%; background: #000; color: #fff;
  display: flex; align-items: center; justify-content: center; font-size: 44px; font-weight: 900; }
/* 列间箭头：步骤卡之间用 ::after 短横线+箭头字符 */
.step::after { content: '➜'; position: absolute; right: -24px; top: 40%; font-size: 40px; }
.step:last-child::after { content: ''; }
```

### winding-roadmap（蜿蜒路线图）

S 形路径节点：奇偶行左右交替。

```css
.road { display: flex; flex-direction: column; gap: 0; }
.milestone { display: flex; align-items: center; gap: 32px; }
.milestone:nth-child(odd)  { flex-direction: row; padding-left: 15%; }
.milestone:nth-child(even) { flex-direction: row-reverse; padding-right: 15%; }
.node { width: 88px; height: 88px; border-radius: 50%; border: 8px solid #000; flex-shrink: 0; }
```

### comic-strip（连环画格）

```css
.strip { display: grid; grid-template-columns: repeat(3, 1fr); grid-auto-rows: 380px; gap: 16px; }
.panel { border: 8px solid #000; }
.panel.wide { grid-column: span 2; }  /* 宽窄格制造叙事节奏 */
```

### story-mountain（故事山形弧线）

节点沿山形起伏：用固定高度序列模拟弧线。

```css
/* 5 节点山形：底部起 → 顶点 → 回落 */
.peak-1 { margin-top: 200px; } .peak-2 { margin-top: 100px; }
.peak-3 { margin-top: 0; }     .peak-4 { margin-top: 120px; } .peak-5 { margin-top: 220px; }
.arc-row { display: grid; grid-template-columns: repeat(5, 1fr); gap: 20px; align-items: start; }
```

## 对比类

### binary-comparison（A vs B）

```css
.versus { display: grid; grid-template-columns: 1fr auto 1fr; gap: 24px; align-items: stretch; }
.vs-mark { align-self: center; font-size: 120px; font-weight: 900; }
```

### comparison-matrix（多因素对比矩阵）

```css
.matrix { display: grid; grid-template-columns: 220px repeat(3, 1fr); border: 6px solid #000; }
.matrix > div { border: 2px solid #000; padding: 16px; }
.matrix .head-row { background: #000; color: #fff; font-weight: 900; }
.matrix .row-label { font-weight: 900; }
/* 注意：矩阵用「逐格独立」写法（每格一个 div），不要用 rowspan 跨行——HTML 路径虽无 AI 生图错位风险，但跨行仍伤可读性 */
```

### bridge（问题-解决之桥）

左问题区 + 拱桥 + 右方案区：`grid-template-columns: 1fr 300px 1fr`，中间拱形用 border-radius 大圆弧。

### iceberg（冰山显隐）

上下两半区，水线分隔：

```css
.iceberg { display: grid; grid-template-rows: 40% 4px 1fr; }
.waterline { background: repeating-linear-gradient(90deg, #2D6FB8 0 30px, transparent 30px 45px); }
.above { background: #E8F2FC; } .below { background: #1E3A5F; color: #fff; }
```

## 层级结构类

### hierarchical-layers（金字塔层级）

```css
.pyramid { display: flex; flex-direction: column; align-items: center; gap: 12px; }
.layer { border: 6px solid #000; text-align: center; padding: 16px 8px; }
.layer:nth-child(1) { width: 34%; } .layer:nth-child(2) { width: 56%; }
.layer:nth-child(3) { width: 78%; } .layer:nth-child(4) { width: 100%; }
```

### tree-branching（树形分类）

父节点居中在上，子节点横排在下，连线用 ::before 垂直短线 + 一条水平汇流线。

### structural-breakdown（结构分解）

上下堆叠 + 左侧引线标注：主结构块在中央，组件块纵向排列，`border-left + ::after 短横线` 做引线。

### isometric-map（立体关系）

CSS 3D 近似：`transform: rotateX(60deg) rotateZ(-45deg)` 作用在 grid 平面上制造伪等距视角；复杂场景建议退化为俯视平面图 + 阴影，声明取舍。

## 辐射循环类

### hub-spoke（中心辐射）

```css
.hub-wrap { position: relative; height: 100%; }
.hub { position: absolute; left: 50%; top: 50%; transform: translate(-50%,-50%);
  width: 260px; height: 260px; border-radius: 50%; background: #000; color: #fff;
  display: flex; align-items: center; justify-content: center; font-size: 44px; font-weight: 900; }
.spoke { position: absolute; width: 300px; }  /* 6-8 个，按角度手写 left/top 定位 */
```

### circular-flow（循环环）

中心圆 + 四向节点 + 弧形箭头。弧线用 `border` + `border-radius` 半圆环裁切实现；4 节点布局用 `grid-template-areas` 四角排布。

### venn-diagram（交集）

```css
.venn { position: relative; height: 520px; }
.circle { position: absolute; width: 380px; height: 380px; border-radius: 50%;
  mix-blend-mode: multiply; opacity: .8; }
.circle.a { left: 18%; background: #7EC8E3; }
.circle.b { left: 38%; background: #FA8C84; }
```

### jigsaw（拼图咬合）

模块间凸凹槽咬合：主块 `clip-path` 加凸头，邻块留凹槽；简化实现为模块紧贴 + `border` 共用（负 margin 重叠制造咬合感）。

### funnel（漏斗转化）

```css
.funnel { display: flex; flex-direction: column; align-items: center; gap: 10px; }
.stage { border: 6px solid #000; text-align: center; padding: 18px; }
.stage:nth-child(1) { width: 100%; } .stage:nth-child(2) { width: 76%; }
.stage:nth-child(3) { width: 54%; } .stage:nth-child(4) { width: 34%; }
```