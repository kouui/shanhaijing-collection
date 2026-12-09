# names/

《山海经》取名素材 100 个，用于小说人物、地名、门派、法宝等命名。

- `source/article.md`：起点素材，公众号文章《从〈山海经〉里偷100个惊艳好名》（原文只列了 40 个）。
- `names.json`：结构化数据（100 条）。
- `names.md`：按类别排版的可读版本。

## 整理方式

1. 文章中的 40 个名字逐一对照 `raw/entries.jsonl` 核查，标注判定并订正错误；
2. 另从原文按卷挖掘 60 个冷门名字补全到 100 个（四类各 25 个）；
3. 所有出处引文（`quote`）和译文（`translation`）均经程序校验，为原数据的逐字子串。

判定（`verdict`）：

| 判定 | 含义 | 数量 |
|---|---|---|
| 准确 | 原文实有，文章说法无误（或为新补充） | 72 |
| 有误已修正 | 原文实有，但文章描述有错误或夸大，见 `corrections` | 16 |
| 化用（非原词） | 改字或拼合而来，`derived_from` 给出原词 | 5 |
| 不见于山海经 | 原文无此词，多为编造或出自其他古籍，见 `notes` | 7 |

不见于山海经：琢光、重明（《拾遗记》）、白泽（《白泽图》等）、流宛、灵泽、封阳、迦南（《圣经》地名）。

## names.json 字段

`no` 序号、`name`、`pinyin`、`category`（山与玉 / 草与木 / 兽与鸟 / 地名与状态）、`type`（山、水、草、木、兽、鸟、鱼、神、国族…）、`origin`（article / added）、`verdict`、`derived_from`、`sources`（`id` 条目编号、`volume`、`section`、`quote` 原文、`translation` 译文）、`description` 依据原文的说明、`imagery` 意象与适用人设、`article_text` 文章原话、`corrections` 订正、`notes` 备注。
