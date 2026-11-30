# am_raysea → Markdown Preview Enhanced

把 `Awesome-Marp/themes/am_raysea.scss` + `am_template.scss` 编译后移植到 MPE 的 reveal.js 幻灯片。

## 文件

- `am_raysea_mpe.css`：可直接 `@import` 的完整主题（含原主题全部自定义类）。
- `am_raysea_demo.md`：示例 deck，覆盖封面、目录、过渡页、正文、分栏、引用、导航栏、尾页；使用远程 jsDelivr import。
- `am_raysea_demo_local.md`：同一示例的本地 import 版（`am_raysea_mpe.css` 需与 md 同目录），用于离线或对照排查。

## 远程 import（推荐）

MPE 会把远程 `.css` 转成 `<link rel="stylesheet">`，所以可以把主题推到 GitHub 后在多个仓库复用：

```markdown
@import "https://cdn.jsdelivr.net/gh/maple367/Awesome-Marp@main/mpe/am_raysea_mpe.css"
```

**不要用 `raw.githubusercontent.com`**：它给 CSS 返回 `Content-Type: text/plain` 且带 `X-Content-Type-Options: nosniff`，浏览器拒绝应用，样式会静默失效。jsDelivr 和 GitHub Pages 返回正确的 `text/css`。实测：raw 的 CSS 加载后 `line-height: normal`，jsDelivr 同一文件为 `25.6px`。

jsDelivr 有 CDN 缓存，更新后可能延迟几分钟；需要固定版本可用 commit SHA 替代 `@main`。离线场景保留本地副本更稳。

## 使用

把两个文件放在同一目录，Markdown 开头写：

```markdown
---
presentation:
  theme: none.css
  width: 1280
  height: 720
  margin: 0
  slideNumber: true
  controls: false
  progress: false
  center: false
  transition: none
---

@import "am_raysea_mpe.css"
```

几何尺寸固定为 1280×720：原主题的标题栏位置（如 `top:28px; left:90px; width:1000px`）和装饰图尺寸都按这个画布写死。改 `width`/`height` 需要同步改这些像素值。

## Marp → MPE 对照

| Marp 写法 | MPE 写法 |
| --- | --- |
| `marp: true` + `---` 分页 | `<!-- slide -->` 分页 |
| `<!-- _class: cover_a -->` | `<!-- slide class="cover_a" -->` |
| `headingDivider: [2,3]` | 手动 `<!-- slide -->` |
| `paginate: true` | `presentation.slideNumber: true` |
| `header: ...` / `footer: ...` 指令 | 在 slide 内写 `<header>...</header>` / `<footer>...</footer>` |
| `theme: am_raysea` | `@import "am_raysea_mpe.css"` |

所有原主题类均已保留：`cover_a`–`cover_e`、`toc_a`/`toc_b`、`cols-2*` / `cols-3` / `rows-2` / `pin-3`、`col1_ol_*` / `cols2_ol_*` / `cols2_ul_*`、`bq-*`、`fglass`、`navbar`、`trans`、`caption`、`lastpage`、`fixedtitleA/B`、`tinytext`–`hugetext`、`no_mark` 等。

尾页标题用六级标题 `###### Thanks`，图标用 `<div class="icons"><ul><li>…</li></ul></div>` 加 `fa-envelope` / `fa-weixin` / `fa-phone-volume` / `fa-house`。

## 已处理的兼容性差异

- reveal.js 会给当前页写内联 `display:block`，覆盖主题的 grid/flex。移植 CSS 为这些页补了 `.present` 规则并用 `!important` 恢复原布局。
- Marp 的 `header`/`footer` 默认脱离文档流；移植层补了 `position:absolute`，否则目录页、导航栏会把正文挤下去。
- Marp 的 `data-marpit-pagination` 页码改为 reveal 的 `.slide-number`，样式保持主题右下角（raysea 为左下角）药丸样式。
- 图片 alt 里的 `#l` / `#r` / `#c` 对齐选择器原样保留；Marp 的 `bg`、`w:`、`h:` 指令在 MPE 中无效。
- 主题仍从 jsDelivr 加载装饰图，从 FontAwesome / Google 字体源加载字体；离线时需替换为本地资源。

## 验证

用 reveal.js 4.6.0 按 MPE 的 DOM（`.markdown-preview > .reveal > .slides > section`）渲染 8 页示例，1280×720 截图逐页检查：封面标题/Logo、目录两列与水印、正文标题栏与引用盒子、分栏、导航栏、过渡页、尾页均正常，无裁切或重叠。
