# ECDICT Revised v0.2.0

2026-12-04 发布。按词头顺序完成 76 批筛查，重点复核容易混写的义项、短语和词形。完成顺序筛查后，结合应用的动词原形查询复查了 11 个词头，包括 discard、thong、bedsit 及相关词形。

- 相对 v0.1.1，45,158 个词头的中文释义有更新。全库收录 758,497 个词头、57,647 条词形映射。
- `walkthrough` 分列游戏攻略、操作演示、实地走查和排演。`wound` 标明表示伤口与表示缠绕、上发条时的读音和用法。
- 附逐词新旧释义、相对固定 ECDICT 原版的差异、查证来源索引和文件校验和。

下载 `ecdict-revised-v0.2.0.zip` 即可获得完整 SQLite、两个 CSV 及配套动词词形文件。解压后可用 Node.js 24+ 校验所有文件。

```sh
node scripts/verify.cjs data/ecdict.sqlite --checksums SHA256SUMS
```

[使用说明](https://github.com/sliuhaob/ecdict-revised/blob/v0.2.0/README.md) · [修订及来源署名](https://github.com/sliuhaob/ecdict-revised/blob/v0.2.0/ATTRIBUTION.md)。基础 ECDICT 内容和脚本采用 MIT，新增中文修订采用 CC BY-SA 4.0。
