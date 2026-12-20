# 图解中国古典系列 · Chinese Classics Illustrated

> Illustrated interactive guides & EPUB editions for Chinese classics — gongbi-style artwork, original texts, and annotations.  
> 图解中国古典系列：以统一工笔古画风格重绘中华典籍，提供可交互网页图鉴与 EPUB 电子书典藏。

**GitHub Topics**: `chinese-classics` `shanhaijing` `illustrated-book` `gongbi` `epub` `chinese-mythology` `digital-humanities` `classical-chinese`

---

## 在线预览 / Live Demo

| 平台 | 丛书首页 | 《山海经异兽图鉴》直达 |
| --- | --- | --- |
| **GitHub Pages** | https://davidzhanghui.github.io/chinese-classics-illustrated/ | https://davidzhanghui.github.io/chinese-classics-illustrated/shanhaijing/ |
| **Cloudflare Workers** | https://chinese-classics-illustrated.zkf15138.workers.dev | https://chinese-classics-illustrated.zkf15138.workers.dev/shanhaijing/ |

- **EPUB 3 典藏直链下载**：[山海经异兽图鉴.epub（42.6 MB）](https://github.com/davidzhanghui/chinese-classics-illustrated/raw/main/shanhaijing/%E5%B1%B1%E6%B5%B7%E7%BB%8F%E5%BC%82%E5%85%BD%E5%9B%BE%E9%89%B4.epub)

---

## 收录书目 / Collection

| 编号 | 典籍 | 卷数 / 规模 | 交互网页 | EPUB 典藏 | 状态 |
| :---: | --- | --- | --- | --- | :---: |
| 01 | **山海经异兽图鉴** (*Shan Hai Jing*) | 全十卷 · 418 种工笔精绘 | [`shanhaijing/index.html`](./shanhaijing/index.html) | [`shanhaijing/山海经异兽图鉴.epub`](./shanhaijing/山海经异兽图鉴.epub)（42.6 MB） | ✅ 已完成 |
| 02 | 诗经草木鸟兽图鉴 (*Classic of Poetry*) | 规划中 | — | — | 🗓 筹备中 |
| 03 | 天工开物图解 (*Tiangong Kaiwu*) | 规划中 | — | — | 🗓 筹备中 |
| 04 | 本草纲目百草图谱 (*Compendium of Materia Medica*) | 规划中 | — | — | 🗓 筹备中 |

---

## 第一部：《山海经异兽图鉴》

- **统一画风**：418 张独立工笔淡彩 WebP 图绘（宣纸底、细密铁线描、克制矿物设色，无文字印章边框）
- **交互网页**（[`shanhaijing/index.html`](./shanhaijing/index.html)）：
  - 支持关键词检索（异兽名、特征、出处、原文）
  - 按 **七大分类**（四凶、神兽、瑞兽灵兽、凶兽、异鸟、水族、陆兽）与 **十卷卷帙** 筛选
  - 支持「随机遇一兽」、本地收藏夹、弹窗详览与词条复制
  - 附维基文库原文链接与古图参考来源
- **EPUB 3 电子书**（[`shanhaijing/山海经异兽图鉴.epub`](./shanhaijing/山海经异兽图鉴.epub)）：
  - 兼容 EPUB 2（内置 `toc.ncx`），适配 Apple Books、微信读书、Kindle、Kobo、Calibre
  - 418 张配图均已转为全平台兼容的高清标准 JPEG（最长边 800 px）
  - 十卷扉页 + 一兽一页 + 两级侧栏目录 + 附录七大分类速查索引
  - 含 `1200×1600` 古风宣纸双框典藏封面

---

## 目录结构 / Repository Structure

```text
chinese-classics-illustrated/
├── index.html                    # 丛书总导航页
├── README.md                     # 中英双语说明
├── LICENSE                       # MIT License
├── wrangler.jsonc                # Cloudflare Workers Static Assets 配置
├── .assetsignore                 # Cloudflare 静态资产排除清单（排除超 25 MiB 的 EPUB）
└── shanhaijing/                  # 第一部：山海经异兽图鉴
    ├── index.html                # 交互网页图鉴
    ├── 山海经异兽图鉴.epub        # EPUB 3 电子书
    └── images/
        └── redrawn/              # 418 张工笔精绘 (1.webp - 418.webp)
```

---

## 本地预览 / Local Preview

```bash
# 直接在仓库根目录起一个静态服务（也可直接双击打开 index.html）
npx serve .
# 或
python3 -m http.server 8000
```

然后访问 `http://localhost:8000/`（丛书首页）或 `http://localhost:8000/shanhaijing/`（《山海经异兽图鉴》）。

---

## English Overview

**Chinese Classics Illustrated** is an open digital-humanities collection bringing classical Chinese texts to life through unified Ming–Qing gongbi-style ink-and-watercolor illustrations, interactive web galleries, and carefully formatted EPUB editions.

The inaugural volume, **Shan Hai Jing (Classic of Mountains and Seas)**, features:
- **418** individually illustrated mythical beasts, deities, birds, and aquatic creatures in unified WebP plates
- A zero-dependency interactive web gallery with full-text search, category/scroll filters, random encounters, and local favorites
- A validated **EPUB 3** (with EPUB 2 NCX fallback) edition formatted one-beast-per-page with a custom classical cover and two-level table of contents

---

## License

Code and layout templates are released under the [MIT License](./LICENSE).
