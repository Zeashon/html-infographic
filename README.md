---
AIGC:
  ContentProducer: '001191110102MAD55U9H0F10002'
  ContentPropagator: '001191110102MAD55U9H0F10002'
  Label: '1'
  ProduceID: '25f01ba0-1acb-4c8e-bdf0-8bc03933e0f0'
  PropagateID: '25f01ba0-1acb-4c8e-bdf0-8bc03933e0f0'
  ReservedCode1: 'dd71eceb-c0b5-484c-981d-df1510bd7efb'
  ReservedCode2: 'dd71eceb-c0b5-484c-981d-df1510bd7efb'
---

# html-infographic · HTML 制图大法

**用 HTML/CSS 画信息图，让无头浏览器把文字排版好，再截图导出像素级 PNG。**

文字由浏览器排版而不是模型"画"出来——中文、数字、英文、标点**零错字**，分辨率由画布决定（200 万—600 万像素可控），源文件留着，改一个字 30 秒重新导出。这是本技能存在的唯一理由：把"AI 生图改错字改到崩溃"换成"改文本再截图"。

## 为什么走 HTML 而不是 AI 生图

| 维度 | AI 生图 | HTML 制图（本技能） |
|---|---|---|
| 错字率 | 中文贴图几乎必出错，报错还改不动 | 0，浏览器排版天然准确 |
| 改字成本 | 重掷骰子，常连构图一起变 | 改 HTML 源文件 → 重截图，30 秒 |
| 分辨率 | 受模型输出上限 | 画布写多少像素就是多少，2K/4K 随意 |
| 版式一致性 | 多张套图风格漂移 | 同一套 CSS，N 张严格一致 |
| 适合内容 | 插画、氛围、艺术海报 | 文字密集的解读卡、方法论拆解、清单式干货 |

分工原则：**用户点名 HTML → 本技能；图片为主、文字点缀的艺术海报 → AI 生图技能（infographic / infographic-xhs）**。
例外：文字密集的中文卡片组（自媒体贴图、文件解读卡、方法论拆解、检查清单）对零错字是硬要求，即使没点名 HTML，也默认走本路线。

## 它能做什么

| 能力 | 说明 | 参考文件 |
|---|---|---|
| 22 种视觉风格 | 复古波普、工程蓝图、赛博霓虹、莫兰迪手帐、黑板粉笔、像素 8-bit……每种附色板/字体栈/纹理 CSS 片段，A 级扁平几何可完美复刻 | `references/styles-css.md` |
| 21 种布局骨架 | bento 宫格、密集模块、线性流程、蜿蜒路线、二元对比、对比矩阵、层级剖面、中心辐射、环形流程…… | `references/layouts-css.md` |
| 单图出片 | 9:16、3:4、1:1、4:3、16:9、2.35:1，按目标平台换算像素并写死画布 | `SKILL.md` Step 1 |
| 自定义长度长图 | 高度未知时先全 `auto` 行写内容，量出自然高度再锁定画布，避免 `1fr` 吞成空白带 | `SKILL.md` Step 1 |
| 多页一套图 | 单文件内放 N 个 `.poster`，JS 切换逐页截图；密度不足时升级到 2×2 四条目版 | `SKILL.md` Step 7 |
| 自媒体成套贴图 | 纵向堆叠 + `zoom` 2K 技法 + 逐张元素截图，一次导出全套 2160×2880 | `references/social-card-sets.md` |
| 实物照片入图 | 从 PPTX 的 `ppt/media/` 按 `r:embed` 顺序提图，base64 内嵌保持单文件离线可用 | `references/photos-and-density.md` |
| 渲染验证 | HTTP 服务器 + Playwright 布局校验 + 溢出三分级修复 + 识图逐字 QA | `references/rendering-pipeline.md` |

## 工作流

```mermaid
graph LR
  A[问清比例与风格] --> B[画布像素化]
  B --> C[内容结构化与预算]
  C --> D[查风格/布局 CSS]
  D --> E[写单文件 HTML]
  E --> F[渲染验证循环]
  F -->|布局未过| E
  F -->|零错字且不溢出| G[归档 PNG + 源文件]
  G --> H[多页/成套扩展]
```

八步详解见 `SKILL.md`：参数确认 → 画布 → 内容预算 → 选风格与布局 → 写 HTML → 渲染验证 → 归档 → 多页/照片扩展。

## 三条最关键的经验

1. **溢出按量分级处理，不要一律压 CSS**：溢出 >100px 是内容超量，先砍内容（1fr 弹性行只能吸收 10—30px）；30—100px 压 gap 与 padding；<30px 才微调 `min-height`。写完再压通常要迭代三、四轮，按预算写一次就过。
2. **截图宽度必须等于画布宽度**：`fullPage` 按视口宽度输出，视口 1447px 截 1080px 画布会得到一条 1447px 宽的 PNG，右侧全空。截图前先把视口 resize 到画布宽度。
3. **识图报的错别字，先 grep 源文件**：视觉模型对小字号中文误读率很高（把"林泽川"读成"林泽州"、"$50"读成"$550"）。源文件是 ground truth，对的就不改；只有源文件真错才重导。

## 快速开始

本仓库遵循 Agent Skills 惯例：`SKILL.md` 是给智能体读的操作手册，`references/` 是它按需查阅的实现细节（CSS 片段、命令模板、踩坑清单）。

```bash
git clone https://github.com/Zeashon/html-infographic.git

# 放进技能的 skills 目录即可被自动加载，例如：
#   Claude Code / Claude Skills 兼容客户端 → <skills 目录>/html-infographic/
#   TeleAgent → %USERPROFILE%\.config\TeleAgent\users\<用户>\skills\html-infographic\
```

人也可以直接用：按 `SKILL.md` 的步骤写一个单文件 HTML，起 `python -m http.server`，用 Playwright（或其他无头浏览器）打开，`fullPage` 截图即可。

依赖：Python 3（起静态服务器）、Node（可选脚本化）、Playwright（或任意无头 Chromium）。无第三方前端库，HTML 单文件自包含、离线可渲染。

## 目录结构

```
html-infographic/
├── SKILL.md                        # 技能定义：触发条件、8 步工作流、风格速查
├── references/
│   ├── styles-css.md               # 22 种视觉风格的 CSS 实现
│   ├── layouts-css.md              # 21 种布局的 Grid 骨架
│   ├── rendering-pipeline.md       # 渲染管线：服务器模板、截图限制、验证脚本、踩坑
│   ├── photos-and-density.md       # 实物照片：PPTX 提取、映射、base64、object-fit
│   └── social-card-sets.md         # 自媒体成套贴图：叙事弧、zoom 2K、QA 循环
├── README.md
└── LICENSE
```

## 版本

- v1.0.0（2026-12-15）首次公开：8 步工作流、22 风格、21 布局、多页与成套贴图、照片入图、渲染踩坑清单。

## License

MIT，见 [LICENSE](LICENSE)。
