# am_raysea → Markdown Preview Enhanced

基于 `raysea.thmx` 的全部 18 个幻灯片版式，整合 Awesome-Marp 常用修饰类的 Markdown Preview Enhanced（reveal.js）单文件主题。

## 文件说明

- `am_raysea_mpe.bundle.css`：零外链单文件完整主题（约 106 KB）。内联 5 张 WebP 品牌图形（`:root` data URI），不包含 Font Awesome 或任何外部字体/图片请求，推荐直接 `@import`。
- `am_raysea_mpe.bundle.less`：与 `am_raysea_mpe.bundle.css` 内容一致的 Less 副本，兼容 MPE 的 `.less` 编译管线。
- `am_raysea_demo.md`：示例 deck，覆盖全部 18 个 `raysea.thmx` 版式及常用修饰类（使用远程 `@import`）。
- `am_raysea_demo_local.md`：同一示例的本地 `@import "am_raysea_mpe.bundle.css"` 版，用于离线演示或本地排查。

## 引入方式

### 远程 `@import`（推荐）

MPE 会把远程 `.css` 转为 `<link rel="stylesheet">`，可在任意仓库直接复用：

```markdown
@import "https://docs.maple367.eu.org/Awesome-Marp/mpe/am_raysea_mpe.bundle.css"
```

也可使用 jsDelivr 镜像（如需锁定版本，将 `@main` 替换为具体 commit SHA）：

```markdown
@import "https://cdn.jsdelivr.net/gh/maple367/Awesome-Marp@main/mpe/am_raysea_mpe.bundle.css"
```

> **不要使用 `raw.githubusercontent.com`**：其对 CSS 返回 `Content-Type: text/plain` 且附带 `X-Content-Type-Options: nosniff`，浏览器会拒绝应用样式。GitHub Pages（`docs.maple367.eu.org`）与 jsDelivr 均返回正确的 `text/css`。

### 本地 `@import`（离线）

将 `am_raysea_mpe.bundle.css` 放在 Markdown 同目录，开头写：

```markdown
---
presentation:
  theme: none.css
  width: 1920
  height: 1080
  margin: 0
  minScale: 0.01
  slideNumber: true
  controls: false
  progress: false
  center: false
  transition: none
---

@import "am_raysea_mpe.bundle.css"
```

逻辑画布为 **1920×1080**（16:9，`raysea.thmx` 母版的 1 pt 对应 2 px）。旧稿须同步修改 `presentation.width` 和 `presentation.height`；`minScale: 0.01` 允许窄分屏继续缩小画布，避免被 reveal.js 默认最小缩放值截断。

## 18 个 `raysea.thmx` 版式对照

| 编号 | `raysea.thmx` 版式 | Slide 类名（含别名） | 推荐结构 / 容器 |
| --- | --- | --- | --- |
| L01 | RaySea — Cover A | `cover_a` | `#` 主标题 + `######` 副标题 + 底部 `<p>`（自动隐藏页码） |
| L02 | RaySea — Title and Content | 默认 / `content` / `title-content` | `##` 标题 + 常规正文（列表、公式、引用、表格） |
| L03 | RaySea — Transition | `trans` / `transition` | `# 01` 左侧梯形大号章节号 + `##` 右侧章节标题（可选 `<p>` 副标题） |
| L04 | RaySea — Columns 50/50 | `cols-2` / `cols-2-55` | `##` + `.ldiv` / `.rdiv`（或 `.limg` / `.rimg`） |
| L05 | RaySea — Comparison | `comparison` / `cols-2-comp` | `##` + `.ldiv`（底部对齐加粗）+ `.rdiv`（顶部对齐常规） |
| L06 | RaySea — Title Only | `title-only` / `title_only` | 仅 `##` 标题与标准顶底装饰 |
| L07 | RaySea — Blank | `blank` | 空白白底页（无装饰、自动隐藏页码） |
| L08 | RaySea — Picture and Caption | `pic-caption` / `pic_caption` | `##` + 左 70% `.limg`（或 `.pic`）+ 右 30% `.rdiv`（或 `.caption-box`） |
| L09 | RaySea — Figure 70 + Text 30 | `fig-73` / `figure-73` | `##` + 左 70% `.ldiv`/`.limg` + 右 30% `.rdiv` |
| L10 | RaySea — Columns 70/30 | `cols-2-73` | `##` + 左 70% `.ldiv` + 右 30% `.rdiv` |
| L11 | RaySea — Columns 60/40 | `cols-2-64` | `##` + 左 60% `.ldiv` + 右 40% `.rdiv` |
| L12 | RaySea — Columns 40/60 | `cols-2-46` | `##` + 左 40% `.ldiv` + 右 60% `.rdiv` |
| L13 | RaySea — Columns 30/70 | `cols-2-37` | `##` + 左 30% `.ldiv` + 右 70% `.rdiv` |
| L14 | RaySea — Three Columns | `cols-3` | `##` + `.ldiv` + `.mdiv` + `.rdiv` |
| L15 | RaySea — Two Rows | `rows-2` | `##` + `.tdiv` + `.bdiv` |
| L16 | RaySea — Pin 3 | `pin-3` | `##` + 顶部通栏 `.tdiv` + 底部左右 `.ldiv` / `.rdiv` |
| L17 | RaySea — Lastpage | `lastpage` | `#` 居中大标语 + `######` 联系方式 + 底部 `<p>` 公司名（自动隐藏页码） |
| L18 | 标题幻灯片 | `title-slide` / `title_slide` | 白底居中 `#` 主标题 + `<p>`/`######` 副标题（自动隐藏页码） |

## 保留的 Awesome-Marp 扩展类（无 Font Awesome 依赖）

- **扩展封面与目录**：`cover_b`–`cover_e`、`toc_a`、`toc_b`、`fglass`、`col1_ol_sq` / `col1_ol_ci`、`cols2_ol_sq` / `cols2_ol_ci`、`cols2_ul_sq` / `cols2_ul_ci`。
- **彩色引用盒子**：`bq-blue`、`bq-red`、`bq-green`、`bq-purple`、`bq-black`（标题栏首段使用纯 Unicode 几何标记 `■ ▲ ◆ ★ ●`，后续段落为浅色内容区）。
- **辅助布局与字号**：`navbar`、`caption`、`fixedtitleA`、`fixedtitleB`、`footnote`、`tinytext` / `smalltext` / `largetext` / `hugetext`、`no_mark`。

## Marp → MPE 写法对照

| Marp 写法 | MPE 写法 |
| --- | --- |
| `marp: true` + `---` 分页 | `<!-- slide -->` 分页 |
| `<!-- _class: cover_a -->` | `<!-- slide class="cover_a" -->` |
| `headingDivider: [2,3]` | 手动 `<!-- slide -->` |
| `paginate: true` | `presentation.slideNumber: true` |
| `header:` / `footer:` 指令 | 在 slide 内写 `<header>...</header>` / `<footer>...</footer>` |
| `theme: am_raysea` | `@import "am_raysea_mpe.bundle.css"` |

### 分栏内的图片尺寸

MPE 把 Marp 的 `![height:600](...)` 中的 `height:600` 当作替代文字。改用 MPE 的图片属性，并保留 `<div>` 与 Markdown 图片之间的空行：

```markdown
<div class="ldiv">

![图片说明](figure.png){height=600}

</div>
```

也可以直接使用 `<img src="figure.png" alt="图片说明" height="600">`。显式指定的宽高以逻辑画布为单位，不受分栏宽高限制；未指定尺寸的图片仍自动适应容器。图片、SVG 等内容可以越过分栏边界，只有超出 1920×1080 画布的部分会被裁切。

### 导出 PDF（Puppeteer / Chrome）

使用 MPE 的 Puppeteer PDF 导出即可，不需要在 Markdown 里加入打印专用 `<style>`。主题会在 reveal.js 的 `print-pdf` 模式保留预览中的内边距、分栏和布局。幻灯片顶层表格（包括 CSV 导入）在预览和 PDF 中共用相同的宽度与字号规则：1–3 列使用普通表格字号，4 列起每多一列字号减小，最低为 1920×1080 逻辑画布上的 15 px。长字段仍可换行，无需加类或改写 Markdown。

## 兼容性与验证说明

- **零外链**：5 张品牌素材（`--raysea-bg`、`--raysea-logo`、`--raysea-title-mark`、`--raysea-corner`、`--raysea-trans-bg`）全部内联为 WebP data URI；移除 Font Awesome 及其外部字体/图片请求，离线可直接渲染。
- **reveal.js 适配**：页码使用 reveal.js 的 `--slide-scale` 跟随画布缩放，并锚定在画布内左下角；reveal.js 的 `?print-pdf` 模式下锚定到各页。`L01`、`L07`、`L17`、`L18` 隐藏页码。`slideNumber: false` 仍可关闭全部页码。
- **布局缩放**：18 个版式的绝对长度由已校准的 1280×720 基准按 1.5 倍换算，保留原有版式比例；封面和过渡页的内联位图也按新画布生成。
