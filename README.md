# ECDICT Revised

基于 [ECDICT](https://github.com/skywind3000/ECDICT) 官方基础版的非官方英汉词库修订版，提供 SQLite、CSV 和配套处理脚本。

采用 AI 辅助修订，重点处理误译、乱码、错别字、词性和词形说明，并拆分混写义项。

**v0.3.0** · 2026-12-20 · [下载完整词库](https://github.com/sliuhaob/ecdict-revised/releases/download/v0.3.0/ecdict-revised-v0.3.0.zip) · [版本说明和校验值](https://github.com/sliuhaob/ecdict-revised/releases/tag/v0.3.0)

## 本版更新

| 查询 | 可查看的词条 |
| --- | --- |
| `happily`、`gently` | 原词及对应形容词 `happy`、`gentle` |
| `balloon flowers` | 桔梗，单数为 `balloon flower` |
| `leaves` | 名词单数 `leaf` 和动词原形 `leave` |
| `running`、`lying` | 保留原有释义，也可查 `run`、`lie` |
| `smash` | 打碎、撞击声、猛击、扣球、破产等意思分行，近义表达同列 |

相对 v0.2.0，修订 18,907 个已有词头，新增 60,525 个词头，其中 60,506 个是名词词组复数。原有词头、音标和别名均保留。[逐词前后对照](changes/translations-vs-v0.2.0.jsonl.gz) · [新增别名](changes/aliases-vs-v0.2.0.jsonl.gz)

## 数据概况

| 项目 | 数量 |
| --- | ---: |
| 当前词条 | 819,022 |
| 单目标别名 | 64,828 |
| 带类型的词形关系 | 125,767 |
| 保留的动词词形记录 | 17,436 |
| ECDICT 原版词条 | 770,611 |
| 与原版共有且释义有修订的词头 | 125,828 |
| 相对原版新增词头 | 73,991 |
| 原版未保留的词头 | 25,580 |

与[固定版本的官方 CSV](https://github.com/skywind3000/ECDICT/blob/82c9872576b23118d7c42e920c11beb77f510ae2/ecdict.csv) 直接对照，纯大小写和首尾空白变化单列。详见 [UPSTREAM.json](UPSTREAM.json)。词形和释义经过全库自动筛查及重点校订，仍可能有误判或遗漏。

## 使用

解压 [v0.3.0 数据包](https://github.com/sliuhaob/ecdict-revised/releases/download/v0.3.0/ecdict-revised-v0.3.0.zip) 后，直接查询 `data/ecdict.sqlite`。SQLite 保留 `entries` 和 `aliases` 两张表，增加 `word_forms` 表，允许同一词形对应多个原形和词性。查询时保留原词条并展示全部匹配项。

~~~sql
SELECT f.kind, e.word, e.translation
FROM word_forms AS f JOIN entries AS e ON f.lemma=e.word
WHERE f.form='leaves';
~~~

`data/` 中另有 `entries.csv`、`aliases.csv`、`word_forms.csv` 和 `verb-inflections.json`。使用过去式、过去分词等信息时，请将 JSON 保留在数据库旁。CSV 各列请按文本导入。完整数据随 Release 分发。

使用 Node.js 24 或更新版本，在解压目录验证文件。

~~~sh
node scripts/verify.cjs data/ecdict.sqlite --checksums SHA256SUMS
~~~

## 文档与许可

- [修订方法](METHODOLOGY.md)：流程、比较口径和已知限制。
- [数据格式与工具](SCHEMA.md)：查询、导出、重建和原版对比。
- [变更记录](CHANGELOG.md)：版本概况；逐条对照位于 `changes/`。
- [来源署名](ATTRIBUTION.md) · [校验结果](VALIDATION.json) · [提交纠错](CONTRIBUTING.md)。

基础 ECDICT 内容和配套脚本采用 MIT；新增中文修订采用 CC BY-SA 4.0。使用时保留相应署名与许可，详见 [LICENSE](LICENSE)。
