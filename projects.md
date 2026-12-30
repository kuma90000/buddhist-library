# 哪些 GitHub 项目值得用来研究佛教

[总纲与对读](README.md)　·　[哲学与逻辑](questions.md)　·　[宗教主张](claims.md)　·　[人物考辨](people.md)　·　[思想史](history.md)　·　[读法与出处](sources.md)　·　[对读书单](bibliography.md)　·　[GitHub 项目](projects.md)

筛选日 2026-12-30　｜　26 个公开仓库　｜　中文学习、概念关系、人物史、查经与数字研究

**想先搭一个框架**，用 [中文佛学 Wiki](https://github.com/jun7799/buddhist-wiki) 找问题，配合 [开放佛教大学](https://github.com/buddhist-uni/buddhist-uni.github.io) 的课程和书目。**想知道概念之间为什么能连起来**，看 [空性图谱](https://github.com/joyboseroy/emptiness-graph) 的关系表和 [巴利教理模型](https://github.com/guoxiangng/dhamma-ontology) 的段落引证。**想查历史上的人和事**，先辨认[人物编号](https://github.com/DILA-edu/Authority-Databases)，再查[汉传佛教历史社会网络](https://github.com/mbingenheimer/ChineseBuddhism_SNA)和[传记原文](https://github.com/DILA-edu/biographies)。

## 用一个问题试读三个仓库

### 缘起和空在所有佛教传统里都能画等号吗？

1. **找到命题。** [空性与相关哲学概念](https://github.com/joyboseroy/emptiness-graph) 的[关系表第一行](https://github.com/joyboseroy/emptiness-graph/blob/main/data/edges.jsonl#L1)把两者标为同一，并注明中观。这里已经有一项哲学判断。
2. **核对经论。** [《中论》卷四〈观四谛品〉](https://cbetaonline.dila.edu.tw/zh/T1564_004)第十八偈将缘生、空、假名与中道放在一起。CBETA 的大正藏排印本 T30 页 33 中栏第 11 行偈文用“無”，第 15 行释文用“空”。对照[梵文根颂 24.18](https://gretil.sub.uni-goettingen.de/gretil/corpustei/transformations/html/sa_nAgArjuna-mUlamadhyamakakArikA.htm)，再判断怎样翻译。两字在同一页的不同文体里出现，不能把后者悄悄换进前者作为逐字引文。
3. **找较早的平行讨论。** 由 [SuttaCentral](https://github.com/suttacentral/sc-data) 比较 [SN 12.15](https://suttacentral.net/sn12.15/zh/zhuang) 与 [《杂阿含》第 301 经](https://suttacentral.net/sa301/lzh/taisho)。两者借生灭的条件关系离开有、无二边。要推到一切法无自性，还需说明中观论证增加了哪些前提。
4. **回看入门词条。** [中文 Wiki 的空性页](https://github.com/jun7799/buddhist-wiki/blob/master/wiki/concepts/空性.md)方便记忆。更严谨的笔记要同时写下是哪一传统的解释、什么版本、哪一段，以及其他读法。

## 清单

每项的仓库名可直接打开。核查包括说明文件、公开目录及代表性样本，未逐条核对库内全部断言，也未安装第三方程序。公开浏览、自由改作、商业再利用各有不同条件。涉及现代译文、影像或模型输出时请看对应文件的授权。

### 中文学习与概念

**01　中文佛学 Wiki**　[jun7799/buddhist-wiki](https://github.com/jun7799/buddhist-wiki)　·　[空性词条](https://github.com/jun7799/buddhist-wiki/blob/master/wiki/concepts/空性.md)

适合先读四圣谛、空性，再沿链接找相关经典、人物和宗派。我借鉴这种分层浏览方式。抽查的空性页只标 Wikipedia，汉传佛教页的来源栏为空。适合找问题，论断要另证。

**02　空性与相关哲学概念**　[joyboseroy/emptiness-graph](https://github.com/joyboseroy/emptiness-graph)　·　[关系表](https://github.com/joyboseroy/emptiness-graph/blob/main/data/edges.jsonl)

概念表实读 25 行，关系表 38 行。区分所涉传统、原典和关系种类，适合研究概念如何连接。“相同”“先导”是作者对文献的判断。第一条将缘起与空标成同一，须连同中观限定和原偈上下文来读。

**03　可回查段落的巴利教理模型**　[guoxiangng/dhamma-ontology](https://github.com/guoxiangng/dhamma-ontology)　·　[覆盖与边界](https://github.com/guoxiangng/dhamma-ontology/blob/main/COVERAGE.md)

能追溯到经号、段号与巴英对读，并有中文检索标签。适合看一个概念如何落实在不同段落中。个人与 AI 合作，覆盖报告中完整编码集中于《相应部》，有些经只处理局部。作者说明仍待专业审阅。

**04　开放佛教大学**　[buddhist-uni/buddhist-uni.github.io](https://github.com/buddhist-uni/buddhist-uni.github.io)　·　[哲学课](https://buddhistuniversity.net/courses/philosophy)

从一门课沿书目读原典和研究。另有开放的 BibTeX 文件，已单列在阅览室的“研究书目”。具体课程方向有别。十周哲学课侧重上座部。书目也含通识和跨学科内容。

**05　一花一世界**　[nannyu/buddha-concepts](https://github.com/nannyu/buddha-concepts)　·　[概念数据](https://github.com/nannyu/buddha-concepts/blob/main/public/data/concepts.js)

中文概念的简释、关键词、相关概念，串联经典和人物，适合观察面向初学者的界面。生活比喻有选择性。资料可直接在仓库中看，无须配置 AI 服务。

### 人物与历史

**06　佛教传记文学**　[DILA-edu/biographies](https://github.com/DILA-edu/biographies)　·　[佛学规范资料库](https://authority.dila.edu.tw/)

以 TEI 标注《高僧传》《续高僧传》《比丘尼传》等文献的人物、地点和年代，可查传记叙述的依据。写传时间、所述时代与作者立场均须区分。传中一次相遇不足以证明师承。

**07　法鼓佛学规范资料库**　[DILA-edu/Authority-Databases](https://github.com/DILA-edu/Authority-Databases)　·　[官方数据](https://authority.dila.edu.tw/docs/open_content/download.php)

可查人名异称、年代与地点。阅览室采用官方 2026 年 12 月人名 XML，依编号消歧。资料汇编含传统人物和年代异说，也收相关世俗人物。查询更新版本用官方下载区。

**08　汉传佛教历史社会网络**　[mbingenheimer/ChineseBuddhism_SNA](https://github.com/mbingenheimer/ChineseBuddhism_SNA)　·　[项目与论文](https://mbingenheimer.net/tools/socnet/)

马德伟将高僧传等资料整理为网络。实读 2021-06 文件得 18,127 个节点、33,976 行关系，有方向的师承与无方向的关联可分开查。行数包括多条记录，不能直接当作唯一人际关系数。和法鼓人名库有共同资料来源，重合部分不能当作两份独立佐证。

**09　因陀罗之网**　[YuanJue-JigmeDorje/indra-net](https://github.com/YuanJue-JigmeDorje/indra-net)　·　[互动图谱](https://yuanjue-jigmedorje.github.io/indra-net/app/prototype/index.html)

用《藏密佛教史》组织人物、事件、传承，并以叙述类型区分史传、典据、授记等。可参考其史料分层。一部传统史书的 AI 辅助整理，年代和传承需与其他材料比较。现代译本使用条件另计。

### 查经与版本

**10　CBETA 汉文佛典**　[cbeta-org/xml-p5](https://github.com/cbeta-org/xml-p5)　·　[在线阅读](https://cbetaonline.dila.edu.tw/zh/T1564_004)

带行号、版面、校勘、异读和头部著录。确定藏别、册、编号、卷次及页栏后，回到 XML 核对。卷首题署不自动证明历史作者。使用和再发布须看底本分类及声明。

**11　汉文佛典著录与缺字**　[DILA-edu/cbeta-metadata](https://github.com/DILA-edu/cbeta-metadata)　·　[作品资料](https://github.com/DILA-edu/cbeta-metadata/tree/f111a72885a27656ebf033684279b13a2295338a/work-info)

经名、译者、卷数、经号关系等，适合与正文分开维护。阅览室合并书目和原文时用到此类数据。README 提醒原 catalog 目录已停用。译撰年代不能一律当作印度成书年代。

**12　跨语种早期经律论与平行经**　[suttacentral/sc-data](https://github.com/suttacentral/sc-data)　·　[迦旃延经](https://suttacentral.net/sn12.15/zh/zhuang)

可读原文、分段、编号与跨传统平行关系。辨别全篇平行、局部相似和提及，适合比较尼柯耶与阿含。平行关系不保证逐字相同。新分段文本与旧翻译的授权有别。

**13　VRI 巴利三藏及义注**　[VipassanaTech/tipitaka-xml](https://github.com/VipassanaTech/tipitaka-xml)　·　[阅读入口](https://www.tipitaka.org/romn/)

按藏、部、书和文件收录。可比较根本典籍、注释、复注与其他文献的层次。罗马字母是巴利语的书写方式。项目要求非商业使用和署名。

**14　德格版甘珠尔**　[Esukhia/derge-kangyur](https://github.com/Esukhia/derge-kangyur)　·　[对读《心经》](https://84000.co/translation/toh21)

按实体册录入藏文佛语部类。可与 rKTs 编号和 84000 英文译目相互参照。跨册与重录须查叶面。藏文与梵、汉版本可能有增减。

**15　德格版丹珠尔**　[Esukhia/derge-tengyur](https://github.com/Esukhia/derge-tengyur)　·　[目录对照](https://www.rkts.org/)

藏译论书、注释与相关文献。适合追踪印度论师作品的藏译传承。分书标记偶有缺失。阅览室标注了推定起点，严谨引用须回查原册。

**16　藏文多版本对勘目录**　[buda-base/rKTs](https://github.com/buda-base/rKTs)　·　[项目说明](https://www.rkts.org/pages/about.html)

同一标准编号下查不同版本、卷叶和题名，也收宁玛古续与部分蒙古文记录。一个作品在多个版本中出现。版次条目数、书号数、作品数各有含义。

### 数字研究工具

**17　汉文佛典的 AI 辅助索引**　[luohy-qh/buddhist-canons](https://github.com/luohy-qh/buddhist-canons)　·　[引文索引](https://github.com/luohy-qh/buddhist-canons/blob/main/references/citation_index.json)

可参考部类、分段、证据卡与反查原卷的分工。抽查了引文索引和生成摘要。抽查时概念表文件仍是模板，项目也说明有模型误抽、误归属风险。本导读不把其生成结论当原典。

**18　佛典知识评测数据集**　[DILA-edu/BK-EVAL](https://github.com/DILA-edu/BK-EVAL)　·　[项目说明](https://github.com/DILA-edu/BK-EVAL)

用来了解如何检验语言模型是否记得原句、误引出处或混淆题名。属于测试集。能答对原文考题，也未必能解释不同传统的分歧。

**19　佛教数字本体**　[buda-base/owl-schema](https://github.com/buda-base/owl-schema)　·　[作品与版本](https://www.bdrc.io/buda-user-guide/search-by-work-version/)

为作品、版本、人物与馆藏等对象设计数据模型，有助于辨别“某一著作”与“某一版本”。属于图书馆与文献学基础设施，概念之间的教义推论需要另行论证。

**20　佛津检索与问答平台**　[xr843/fojin](https://github.com/xr843/fojin)　·　[项目首页](https://github.com/xr843/fojin)

可了解多语查经、引用回链与语义检索怎样组合。仓库说明区分查询客户端和远端数据服务。开源客户端和可下载的语料是两件事。仅核看仓库说明，未安装，也没有向平台提交问题。

### 更多传本与目录

**21　汉籍目录的佛部**　[kanripo/KR-Catalog](https://github.com/kanripo/KR-Catalog)　·　[核对般若部类](https://github.com/kanripo/KR-Catalog/blob/781711923e2ce6f82f6dacfb8576cd80774b7ec0/KR/KR6c.txt)

KR6 从阿含到石刻，把规范号、底本、朝代和其他可参读文献连在一起。这里按条另编了佛部目录，保留了它给出的相关项标签。原目录对一部经及其分号的认定有时与当前电子本不同。参见关系不必是注释，也不保证两版等长。

**22　藏文校订本与校勘记录**　[yytt132/dhammareader-tibetan-edition](https://github.com/yytt132/dhammareader-tibetan-edition)　·　[数据说明](https://github.com/yytt132/dhammareader-tibetan-edition/blob/60ad034b1a0a01fe59be20f0b85e8ff57bf01675/DATASHEET.md)

收 ACIP 转写的拉萨甘珠尔、德格丹珠尔及松绷。把旧转写、Unicode 转换、校订与清理层分开，可以查一次改动从哪里来。有些边界仍属暂定，题名包括现代拟名。引用前请看状态、校勘记和原始转写。

**23　斯里兰卡佛诞纪念版**　[pathnirvana/tipitaka.lk](https://github.com/pathnirvana/tipitaka.lk)　·　[许可与适用范围](https://github.com/pathnirvana/tipitaka.lk/blob/dbc3a84f3a9b13e72efd1e726cb14eafbe019ac5/LICENSE.md)

公开按页组保存的巴利原文与僧伽罗译文。可补充缅甸第六次结集版，核对同一部类里不同的次序和读法。查 BJT 目录时应留意 file-map 中的编号。项目明确说明其许可适用的文本，其他材料要另查。

**24　东北目录的机器转录**　[kengoharimoto/ui-1934-tohoku-catalogue](https://github.com/kengoharimoto/ui-1934-tohoku-catalogue)　·　[目录与已知局限](https://github.com/kengoharimoto/ui-1934-tohoku-catalogue/blob/2f8dfbf4297938d0c4657325ffc559b4740ca373/README.md)

1934 年东北帝国大学藏经目录的可搜索转录，连接日语、梵语和藏文著录，适合作为旧版目录线索。OCR 有误识和条目边界错误。例如第一行夹有凡例文字。查证时应回到书页、德格原册和较新目录。未用此转录替代规范编号。

**25　中文藏经目录与注释关系线索**　[xr843/tibetan-canon-zh](https://github.com/xr843/tibetan-canon-zh)　·　[整理说明与上游来源](https://github.com/xr843/tibetan-canon-zh/blob/d9c36f2592cd7b5cb11515b838ebbbd89016267b/NOTICE.md)

将版本、注释关系、译名和可能的对应汉译拆开整理。这个结构有助于先找异名和可能的注本，再回到证据。作者明示中文拟名、注释关系和译稿由 AI 生成，未经专家审定。这里仅列为查找线索，未把这些拟译稿作为经论或史实的依据。

**26　泰国王室版巴利文**　[jorgecaa/tipitaka.rte](https://github.com/jorgecaa/tipitaka.rte)　·　[文件格式](https://github.com/jorgecaa/tipitaka.rte/blob/master/FORMAT.md)

45 册正藏与 70 册注释等文献。每册的页码、校读符号和正文都可检索，可以与缅甸及斯里兰卡版互查。源项目说明把解码修复与原字异读分开。册名未必概括整册，引用要看内题、页码和校记。

## 建议保留的字段

- 读经笔记写明作品、译者或编者、版本、卷页或偈号、原词、当段问题、自己的释义。
- 概念关系写清起点、关系、终点、适用传统、文献位置、解释者及争议。汉文同一个“空”字，可能出现在不同的修习、哲学与论辩语境。
- 人物关系保留两端的编号、日期范围、史料类型和原始出处。传记提到另一人、两人同处一地、师徒承传，证据要求各不相同。
- 有编辑判断的地方应注明。学术考证、传承自述、现代通俗化解释，可并列阅读。

这份索引与《佛教哲学与思想史》配套。导读依据经论与学术研究重新撰写，仓库帮助设计目录、关系表达及查证方法。
