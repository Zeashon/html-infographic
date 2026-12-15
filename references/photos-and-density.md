---
AIGC:
  ContentProducer: '001191110102MAD55U9H0F10002'
  ContentPropagator: '001191110102MAD55U9H0F10002'
  Label: '1'
  ProduceID: 'd01f0aa0-ba1f-4f5a-89cd-3649b0ae5020'
  PropagateID: 'd01f0aa0-ba1f-4f5a-89cd-3649b0ae5020'
  ReservedCode1: '9b3f08d1-160f-4a19-950f-eac9dff5d428'
  ReservedCode2: '9b3f08d1-160f-4a19-950f-eac9dff5d428'
---

# 实物照片入图：提取、映射、嵌入与密度

从 PPTX/本地图片把实拍照片放进 HTML 信息图的完整打法（实战验证：12 条目套图从 13 页迭代到 4 页，经三轮用户打回修正总结）。

## 1. 从 PPTX 提取照片

PPTX 本质是 ZIP，实拍照片都在 `ppt/media/`：

```powershell
Add-Type -AssemblyName System.IO.Compression.FileSystem
[System.IO.Compression.ZipFile]::ExtractToDirectory($pptxPath, $extractDir)
# 实拍照片：ppt/media/*.jpeg|*.jpg（几十 KB 以上）
# 图标装饰：*.png / *.svg（1-2KB），一般用不上
```

## 2. 照片 → 条目映射（禁止靠猜）

rId 编号与画面顺序**不保证一致**，必须按 XML 出现顺序映射：

1. 用 MarkItDown 转出 PPTX 文字（`<!-- Slide number: N -->` 分隔），确认每页条目的排列顺序
2. 读 `ppt/slides/slideN.xml`，按出现顺序提取 `r:embed="(rId\d+)"`——这个顺序 = 该页条目在画面上的排列顺序
3. 读 `ppt/slides/_rels/slideN.xml.rels`，把每个 rId 翻译成 `../media/imageNN.jpeg`

```powershell
$xml = Get-Content "ppt\slides\slide5.xml" -Raw
$ridOrder = [regex]::Matches($xml, 'r:embed="(rId\d+)"') | ForEach-Object { $_.Groups[1].Value }
```

## 3. base64 嵌入单文件 HTML

照片转 data URI 内嵌，保住"单文件、离线可用"的立身之本：

```python
def img_to_base64(filepath):
    with open(filepath, "rb") as f:
        return f"data:image/jpeg;base64,{base64.b64encode(f.read()).decode('utf-8')}"
```

- 11 张 jpeg 共约 1MB → 最终 HTML 约 2.1MB，Playwright 渲染无压力
- 缺照片的条目：CSS 插画/emoji 兜底，交付说明中注明哪个条目无实拍图

## 4. object-fit 铁律：主体完整优先

| 场景 | object-fit | 理由 |
|------|-----------|------|
| 动物/产品/人物等主体照片 | `contain` + 同色系底 | `cover` 截头去尾，用户零容忍（实战翻车点：鱼头鱼尾被裁，直接打回） |
| 纯装饰背景、纹理 | `cover` | 需要填满，裁切无伤 |

```css
.fb-photo img { width:100%; height:100%; object-fit:contain; background:#fff; }
```

## 5. 照片位置与密度规则

1. **汇总卡片**：照片放卡片主体空白区（指标文字下方、脚注行上方），固定高度填满；**不要**塞角上当小缩略图——与分类标签挤在一起局促难看（实战翻车点）。
2. **照片弹性填满空白（flex:1 + min-height:0）**：照片块用 `flex:1` 吸收剩余空间消除留白，但**必须给 grid 容器和 grid items 都加 `min-height:0`**，否则 grid 内容 min-height 撑溢画布（实测 3200→3483）。完整写法：`.fish-grid { flex:1; min-height:0; }` + `.fish-card { min-height:0; overflow:hidden; }` + `.fc-photo { flex:1; min-height:120px; }`。早期版本因漏加 `min-height:0` 导致溢出而误判"禁用 flex:1"，改用固定高度后用户又抱怨留白太多——flex:1 + min-height:0 才是正解。
3. **单条目页留白 >30% → 逐级加密条目密度**：先试每页 2 条目——左右分栏、模块结构完全对称（标题/照片/指标/详解/特点/指南一一对应），条目内容 `justify-content: space-between` 均匀填满整页；条目多（≥8 个）且单条内容中等时，两根高窄栏的观感仍可能被打回（实战：页面已填满无留白，用户仍嫌"太丑"），直接上**每页 4 条目 2×2 网格**——`grid-template-columns/rows: 1fr 1fr`，每格约 660×1150px，四格结构完全一致，字号/边框/阴影较双条目版整体缩约 15%。
4. 高度起步参考（9:16 画布，其他比例等比换算）：4 条目 2×2 页照片框 ~330px；双鱼并列页照片框 ~380px；3×4 汇总网格卡片照片 ~300px。

## 6. 渲染环境自检

共享浏览器/多任务环境下截图可能抓到别人的页面：起服务器后验证返回内容、截图前查 `document.title`、关闭外来标签页——详见 `rendering-pipeline.md` 踩坑速查表。