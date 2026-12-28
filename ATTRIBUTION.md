# 来源与署名

## 基础词库与修订

- **ECDICT**：[skywind3000/ECDICT](https://github.com/skywind3000/ECDICT)，Copyright (c) 2025 Linwei，MIT。
- **ECDICT Revised contributors**：新增中文修订、补充说明及修订材料，CC BY-SA 4.0。引用时请注明项目、版本及后续修改。

对照用的上游版本、文件哈希及内容关系见 [UPSTREAM.json](UPSTREAM.json)。

## 查证与补充来源

- **Open English WordNet contributors**：English WordNet 2025+，基于 Princeton WordNet；[项目](https://github.com/globalwordnet/english-wordnet)，CC BY 4.0。用于部分词义参照。
- **Princeton University**：WordNet 3.0，Copyright 2006；[许可](https://wordnet.princeton.edu/license-and-commercial-use)。用于后续词义核验。
- **Wiktionary contributors**：CC BY-SA。保留的条目链接包括 [Eric](https://en.wiktionary.org/w/index.php?title=Eric&oldid=92414193)、[we'd](https://en.wiktionary.org/w/index.php?title=we%27d&oldid=88230133)、[emptive](https://en.wiktionary.org/w/index.php?title=emptive&oldid=75847513) 和 [swaggy](https://en.wiktionary.org/wiki/swaggy)；贡献者见页面历史。
- **Wikipedia contributors**：CC BY-SA 4.0。用于部分专名和实体事实参考，中文表述经编辑；逐条链接及署名见 `attribution/supplement-sources.json.gz`。
- **MDN contributors**：[HTTPS](https://developer.mozilla.org/en-US/docs/Glossary/HTTPS)，CC BY-SA。
- **Robyn Speer**：wordfreq 3.1.1，用于前期审核范围选择；数据 CC BY-SA 4.0、代码 Apache 2.0，见[许可说明](https://github.com/rspeer/wordfreq#license)。

部分条目还参考过 Oxford、Longman、Cambridge、Merriam-Webster、Collins，以及政府、大学和专业机构资料。相关来源保留各自权利，本项目为独立编辑成果。

## v0.3.2 辅助资料

[BAAI 的中文向量模型](https://huggingface.co/BAAI/bge-small-zh-v1.5)和[通义千问 Qwen3](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507)用于本地筛查。发行包不含模型权重。bicker 等词的部分查证链接列在 [SOURCES.json](SOURCES.json)。这些链接仅涉及指定词条，无法覆盖每一条释义。

## v0.3.0 辅助数据

- [Chinese Open WordNet](https://bond-lab.github.io/cow/)，Francis Bond、Shan Wang，2013–2014。利用中文同义关系辅助分义。[许可](licenses/COW-LICENSE.txt)
- [LemmInflect 0.2.4](https://github.com/bjascob/LemmInflect)，Brad Jascob，2019。用词形表辅助核对动词变形和名词复数。[MIT 许可](licenses/LEMMINFLECT-LICENSE.txt)
- 参考 Princeton WordNet 3.0 的词性、同义集合、不规则词形及副词与形容词的派生关系。[许可](licenses/WORDNET-3.0.txt)

## 来源记录与许可

`attribution/consultation-index.jsonl.gz` 保存已有终审记录中的来源链接和访问时间。部分为合并检索返回的候选链接，具体支持范围需核对原页面；索引覆盖情况见 [SOURCES.json](SOURCES.json)。

v0.2.0 的[分义修订来源索引](attribution/sense-review-v0.2.0.jsonl.gz)保留本轮记录的公开参考链接。带有主题的记录可按词头或话题查询，只有批号的记录对应整批查证。

许可全文位于 `licenses/`。`HISTORICAL-CORRECTIONS.txt` 保留早期修订的署名与历史记录。分发相关材料时请保留这些声明；查证链接不授予链接网站全文的再发布权。本包仅提供来源索引，不附网页正文缓存。
