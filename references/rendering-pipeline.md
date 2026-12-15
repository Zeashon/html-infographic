---
AIGC:
  ContentProducer: '001191110102MAD55U9H0F10002'
  ContentPropagator: '001191110102MAD55U9H0F10002'
  Label: '1'
  ProduceID: 'db180158-ac4b-47a3-8b64-51c792bccc40'
  PropagateID: 'db180158-ac4b-47a3-8b64-51c792bccc40'
  ReservedCode1: '97e6cf06-6b66-4e06-b414-9614d21ace6e'
  ReservedCode2: '97e6cf06-6b66-4e06-b414-9614d21ace6e'
---

# 渲染管线：HTML → PNG 的标准流程与踩坑清单

本文件是实战验证过的管线（含踩坑修复），照做即可一次通过。

## 管线总览

```
写 HTML → 起 HTTP 服务器 → Playwright 打开 → evaluate 布局检查
→ (不通过则改 HTML，循环) → fullPage 截图 → image_understanding 文字验证
→ 归档 PNG + HTML → 停服务器
```

## 1. 为什么必须起 HTTP 服务器

Playwright 浏览器环境禁止 `file://` 协议直接打开本地 HTML（安全策略）。必须经 `http://localhost:PORT/` 访问。

启动（在 HTML 所在目录执行，后台运行）：

```powershell
python -m http.server 8199
```

端口建议 8100-8300 随机选一个。**必须走后台任务管理**（按平台后台命令模板 registry/start/poll/cleanup 流程），记录 PID 与日志，交付后停止；不要裸 `Start-Process` 后放任不管。

若上轮任务遗留的服务器还在，先复用（检查 `http://localhost:8199/` 可达性）。

起服务器后必须验证返回内容是自己的（`Invoke-WebRequest` 看内容长度/标题）——端口被其他进程占用时 python 绑定失败**不报错**，URL 会命中别人的服务，后续布局验证与截图全错。

## 2. 布局验证（截图前必做）

Playwright `evaluate` 检查，标准脚本：

```js
() => {
  const bottom = document.querySelector('.poster').lastElementChild.getBoundingClientRect();
  return {
    scrollHeight: document.documentElement.scrollHeight,   // 必须 == 画布高（如 2560）
    contentHeight: document.querySelector('.poster').scrollHeight,
    bottomFullyVisible: bottom.bottom <= <画布高> && bottom.top >= 0,
  };
}
```

**通过标准**：`scrollHeight == 画布高度` 且 `bottomFullyVisible: true`。

### 溢出修复优先级（按顺序尝试）

1. **弹性行技巧（首选）**：`.poster` 的 grid rows 里预留 `1fr` 行（放装饰带），把该行子元素的固定 `height` 删掉，让其自动拉伸填满剩余空间——一步到位且零留白。实战案例：内容超 1px 时，删掉装饰块 `height: 84px` 后 `scrollHeight` 精确等于 2560。
2. 压 grid `gap`（每减 2px，n 行共省 2n px）
3. 压模块 `padding`
4. 最后才压字号/行高（伤可读性）

反向问题（内容不足、底部大片空白）：加高 `1fr` 行内容或放大字号，别留尴尬空档。

**内容远小于画布（自定义长度长图）——量高锁定流程**：不要用 `1fr` 硬填。`1fr` 行会把全部缺口吞成一条巨大空白带（实测 7200px 画布、内容 3533px，交通区被拉到 4193px，卡片下方约 3600px 空白，用户直接报"有巨大的空白"）。正确流程：

1. grid 行全 `auto`，去掉 html/body 与 `.poster` 的固定 `height`
2. evaluate 量 `.poster` 自然高度（`document.querySelector('.poster').getBoundingClientRect().height`）
3. 把量出的值写死回 CSS（html/body 与 `.poster` 同值）
4. 重渲染验证 `scrollHeight == 画布高` 且 `bottomFullyVisible: true`

后续增删内容（如加新区块）时重走 1-4，高度永远跟着内容走。

## 3. 截图

```
playwright_browser_take_screenshot
  filename: .temp\infographic-html.png   （相对工作区路径）
  fullPage: true
  type: png
```

**踩坑**：filename 参数只接受两类路径——工作区目录或 playwright-mcp 目录。先存 `.temp/`，验证通过后归档复制到正式目录。fullPage 必须开，否则只截视口。

**踩坑（相对路径落在 playwright 服务器进程 CWD，实战 2026-12）**：filename 写相对路径（如 `.temp\s1.png`）时，实际落点是 **Playwright MCP 服务器进程的工作目录**，不是当前任务工作区——可能是完全无关的项目目录（实战：任务在工作区 A，截图却落在无关项目 B 的 `.temp\` 下）。对策：批量截图前先截 1 张并立即定位落点（预期目录没有就按文件名搜索），确认后再继续；全部截完统一 `Move-Item` 到交付目录并复核尺寸。"工具报告保存成功"不等于"保存在你以为的地方"。

**踩坑（视口宽度 ≠ 画布宽度）**：fullPage 截图的输出宽度 = **视口宽度**，不是画布 CSS 宽度。视口比画布宽时（如默认 1447px 视口截 1080px 画布），PNG 右侧多出整条空白（用户报"右侧有巨大的空白"）。截图前必须 `playwright_browser_resize` 把视口宽度调成画布宽度（高度随意，如 800），再 fullPage 截图；导出后用 `System.Drawing` 读 PNG 实际尺寸复核（宽 == 画布宽）：

```powershell
Add-Type -AssemblyName System.Drawing
$img = [System.Drawing.Image]::FromFile('xxx.png'); "$($img.Width) x $($img.Height)"; $img.Dispose()
```

## 4. 文字验证（零错误是底线）

用 `image_understanding` 对截图做逐字核验：

- prompt 要求逐字提取图上全部文字，并点名核对高风险项：英文单词拼写（如 `transcribe_sensevoice`）、数字、专有名词、中文近形字
- 明确问"是否存在错别字、缺字、多字、英文拼写错误"

HTML 路径理论零错误，此步是保险——若真发现错误，检查 HTML 源文件是否写错（源头错而非渲染错），改 HTML 重导出。**注意区分**：图案在格内的自然截断（如棋盘格 50px 周期在非整倍宽度处的截断）是纹理特性不是缺陷，别误判为裁切。

**OCR 误读是常态，HTML 源文件才是真相**：视觉模型对小字号中文的误读率很高（实测把"林泽川"读成"林泽州"、"智呼"读成"暂聘"、"$50"读成"$550"、"中国电信"读成"中国电建"）。视觉模型报告"错别字/数字错误"时，先 grep HTML 源文件核对被质疑的字符串——源文件正确就是 OCR 误读，不要改 HTML；只有源文件本身写错才改源重导。把 OCR 报告当假设，把源文件当 ground truth。

## 5. 归档结构

```
infographic/{topic-slug}/
├── infographic.html          # 源文件（交付必需，改字入口）
├── infographic-html.png      # 本技能产出（与 AI 生图版 infographic.png 区分命名）
├── analysis.md               # 内容结构化（可选，沿用 infographic 技能格式）
└── prompts/…                 # 仅 AI 生图路径需要，本技能无
```

HTML 开发位置可用 `.temp/`，归档时把源文件复制到正式目录（正文引用它做后续修改）。

多页套图（Step 7）：归档为 `page01.png … pageNN.png` + 源 HTML 同目录。批量复制 PNG 时用 `Get-ChildItem -Filter "*.png"` 枚举实际文件再按名复制，**不要用 `"{0:02d}" -f $i` 拼文件名**——PowerShell 会误解析出 `page12d.png` 之类的错误名导致 Copy-Item 失败。

## 6. 改字重导出（本技能核心优势）

用户提出改字/改版：直接编辑归档的 `infographic.html` → 重走第 2-4 步（服务器可复用）→ 覆盖归档 PNG。改字是确定性修改，**改什么好什么**，不存在 AI 生图重掷骰子的回归风险。因此：

- 严禁因小改推翻整体设计
- 严禁在有 HTML 源文件时改用 AI 生图重做
- 用户手动改过 HTML 时，基于现有文件增量修改，不得覆盖

**multiedit 偶发静默丢编辑（实战 2026-12）**：multiedit 报告 "Edit applied successfully" 也可能丢掉其中一条（5 条编辑丢 1 条，`<br>` 没落盘，重截图后识图 QA 仍报旧问题，一度误判为修复无效）。批量编辑含关键改动时，改完先 grep/Select-String 复核每处是否真的在文件里，再重载页面重截图——"报成功"不等于"全部落盘"。

## 7. 交付后清理

按后台任务 inspect→cleanup 流程停止 HTTP 服务器：

1. inspect 读 registry 中该 job 的 purpose 与进程命令行，确认是本任务的 `python -m http.server` 后才 kill
2. kill 后复查进程不存在，报告 `status=stopped`
3. 服务器不保留——每次任务按需重启（成本仅 1 秒）

## 踩坑速查表

| 症状 | 原因 | 修复 |
|------|------|------|
| Playwright 打不开本地文件 | `file://` 被禁 | 起 HTTP 服务器，URL 用 `http://localhost:PORT/` |
| 截图保存被拒 | filename 不在允许目录 | 用工作区 `.temp\` 相对路径 |
| 内容底部被裁 | 内容实际高 > 画布高 | 弹性行技巧 → 压 gap → 压 padding（见第 2 节） |
| 底部大片空白 | 内容不足画布高 | 放大 1fr 行/字号补齐 |
| 中文字体不生效 | 字体栈缺失回退 | `font-family: 'Microsoft YaHei','PingFang SC',sans-serif` |
| 装饰块"被裁切"假警报 | 图案周期自然截断 | 对照 HTML 源确认，属纹理特性则不修 |
| 截图字体发虚 | 视口缩放 | 保持 `deviceScaleFactor` 默认，画布用整数像素尺寸 |
| 服务器 kill 不掉 | 子进程需强杀 | `taskkill /PID <pid> /T /F`，复查后报告 |
| 批量复制 PNG 文件名错乱（如 page12d.png） | PowerShell `"{0:02d}" -f $i` 格式串被误解析 | 用 `Get-ChildItem -Filter "*.png"` 枚举实际文件按名复制，不拼文件名 |
| 打开的页面不是自己的信息图 | 端口被其他进程占用，python 绑定失败不报错，URL 命中别人的服务；或浏览器残留其他会话的标签页 | 起服务器后 `Invoke-WebRequest` 验证内容；布局验证/截图前 evaluate `document.title`；`playwright_browser_tabs` 列出并关闭外来标签页 |
| 实物照片截头去尾 | `object-fit: cover` 填满式裁切 | 主体完整优先的照片用 `contain` + 同色底（见 photos-and-density.md） |
| 卡片照片区把整页撑溢出 | grid 容器作为 flex 子项默认 `min-height:auto`，内容 min-height 超过可用空间 | grid 容器和 grid items 都加 `min-height:0`，照片块用 `flex:1` 弹性填充（详见 photos-and-density.md §5.2） |
| 模块间大片横向空白带 | 照片固定高度 + `justify-content:space-between` 把剩余空间均摊成间隙 | 照片改 `flex:1` + `min-height:0` 弹性填满，消除空白带 |
| 发抖音/视频号字体模糊 | 平台压缩图片，低分辨率源图压缩后失真 | 画布分辨率从 1440×2560 提升到 1800×3200（576万像素，9:16 不变），字更清晰 |
| 长图中部一条巨大空白带 | 内容远小于画布高，`1fr` 弹性行吞掉全部缺口 | 量高锁定：全 `auto` 行 → evaluate 量自然高 → 写死画布高重渲染（见第 2 节） |
| PNG 右侧整条空白 | fullPage 截图宽度 = 视口宽度，视口比画布宽 | 截图前 `playwright_browser_resize` 视口宽 = 画布宽，导出后读 PNG 尺寸复核（见第 3 节） |
| 视觉模型报"错别字"但源文件正确 | 小字号中文 OCR 误读（近形字、数字多读一位） | grep HTML 源核对被质疑字符串，源对即不改（见第 4 节） |
| 截图文件在预期目录找不到 | 相对路径按 Playwright 服务器进程 CWD 解析，落在无关项目目录 | 先截 1 张定位落点再批量；按文件名搜索后 Move-Item 到交付目录（见第 3 节） |
| 改完 HTML 重截图，识图 QA 仍报旧问题 | multiedit 报成功但静默丢了一条编辑，改动没落盘 | grep 复核每处关键编辑是否在文件里，补上后再重载重截（见第 6 节） |