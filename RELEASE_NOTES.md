## 词形还原与分义修订

现在可以按词性查询原形。例如，`happily` 对应 `happy`，`running` 对应 `run`。`leaves` 同时保留名词单数 `leaf` 和动词原形 `leave`。

- `balloon flowers` 可直接查到“桔梗”，并关联单数 `balloon flower`。
- `smash` 的撞击声、猛击、扣球、破产等含义分行展示，近义表达保留在同一行。
- 相对 v0.2.0，修订 18,907 个已有词头，新增 60,525 个词头，其中 60,506 个是名词词组复数。

全库现有 **819,022 个词头**、64,828 条别名和 125,767 条带类型的词形关系。经过全库自动筛查及重点校订，部分词义或词形仍可能有误。

## 下载与兼容性

下载下方 **ecdict-revised-v0.3.0.zip** 并解压。SQLite、三张表的 CSV、动词词形 JSON、逐词前后对照和许可都在压缩包内。

原有 `entries`、`aliases` 表和 `verb-inflections.json` 继续可用。新增 `word_forms` 表及 `word_forms.csv`。如要从 CSV 重建，请使用随包附带的新脚本。

SQLite 完整性及 CSV 往返测试通过。[数据格式与用法](https://github.com/sliuhaob/ecdict-revised/blob/v0.3.0/SCHEMA.md) · [校验结果](https://github.com/sliuhaob/ecdict-revised/blob/v0.3.0/VALIDATION.json)

发布附件中的 SHA256SUMS 用于核对 ZIP。解压后的 SHA256SUMS 用于核对包内文件。
