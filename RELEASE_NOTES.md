下载 **ecdict-revised-v0.3.2.zip** 并解压，直接使用 `data/ecdict.sqlite`。查词程序需要动词词形时，请同时更新同目录下的 `verb-inflections.json`。

与 v0.3.0 相比，14,573 个词头的中文释义有修订。保留全部词头、音标和别名，校正 3 条复数原形关系。词库结构未变。

| 查询 | 更新后的释义 |
| --- | --- |
| `bicker` | 区分斗嘴、溪水潺潺而流、火光闪烁、口角和流水声，共 5 项 |
| `shotgun` | 霰弹枪、副驾驶座、被迫的等用法分为 10 项 |
| `proactive` | 区分主动行事、提前采取措施和心理学中的前摄作用 |
| `batter` | 区分击球员、面糊、连续猛击等意思 |
| `attaches` | 动词用法与名词复数“使馆随员”分开 |
| `constructor` | 区分建造者、造船技师及计算机领域的用法，兼容旧版查词程序 |

三个复数词形 cardines、limites 和 pedes 现在分别指向 cardo、limes 和 pes。17,436 个动词词形保留，JSON 另含一个兼容旧版读取器的空数组。

SQLite 完整性、CSV 重建、全库查词及 6 项工具测试均已通过。自动筛查和重点校订仍可能遗漏个别用法。

[逐词对照](https://github.com/sliuhaob/ecdict-revised/blob/v0.3.2/changes/translations-vs-v0.3.0.jsonl.gz) · [数据格式](https://github.com/sliuhaob/ecdict-revised/blob/v0.3.2/SCHEMA.md) · [验证记录](https://github.com/sliuhaob/ecdict-revised/blob/v0.3.2/VALIDATION.json)
