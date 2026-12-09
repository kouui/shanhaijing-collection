# raw/

内容抓取自 [https://shanhaijing.5000yan.com/](https://shanhaijing.5000yan.com/)，版权归原网站及原作者所有。

## 目录结构

```
.
├── index.json          # 目录树：18 卷 → 篇（山经各卷分子篇）→ 条目编号，含卷/篇导语
├── entries.jsonl       # 全部 862 条，一行一条（原文 / 译文 / 注释 / 附图 / 故事）
├── text/               # 按篇整理的 Markdown，便于阅读和检索
│   ├── 01_南山经/
│   │   ├── 00_导语.md
│   │   ├── 01_南山一经.md
│   │   └── ...
│   └── ...
├── intro/              # 简介.md、系统.md
└── images/
    ├── entries/        # 条目附图，文件名 {卷:02}.{条:03}_{序号}.jpg
    └── intro/          # 卷/篇导语中的路线示意图等
```

## entries.jsonl 字段

| 字段 | 说明 |
|---|---|
| `id` | 条目编号，如 `1.8`（第一卷第 8 条），与网站正文中的编号一致 |
| `source_id` / `url` | 网站页面编号与链接（注意：`source_id` 与 `id` 不一定一致，如 8.1 对应 `7-24.html`） |
| `volume` / `section` | 所属卷、篇（无子篇的卷 `section` 为 `null`） |
| `original` | 原文（网站「原文」模式） |
| `translation` | 译文（网站「译文」模式；与 `original` 合起来即「对照」模式） |
| `original_annotated` | 带 ①②… 注释标号的原文（网站「注释对照」模式） |
| `notes` | 注释列表：`mark` 标号（无标号的补充注为 `null`）、`term` 词条、`text` 释义 |
| `glossary` | 生僻字词：字、拼音、释义 |
| `figures` | 附图：`file` 本地路径（相对 `raw/`）、`src` 原图地址、`caption` 图注 |
| `figure_caption_raw` | 网站原始图注文本（部分图注无法逐图对应时可参考） |
| `stories` | 译文后附带的神话故事，如【羽山】【仓颉造字】 |
| `issues` | 源站数据异常说明（少数条目原文与注释错乱等） |
