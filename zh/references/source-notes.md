# 文献要点卡

> 由 `scripts/build_references.py build` 从 `sources.json` 生成，请勿手改（要点写在 `sources.json` 的 note / caveat 字段）。
> 每条 = 正文该写的短引用 → 这篇文献说了什么（转述）→ 引用边界。引用前先读这里：不确定一篇文献说了什么，就不要替它说更多。
> 要点是转述，不是摘录；不要把原文段落复制进 skill（版权）。

## 数据思维的理论基础

- **Gitelman (2013)** Raw data is an oxymoron. “原始数据”不是天然存在的中性事实，而是在特定制度、技术与惯例中被制造出来的：采集、整理、标注与呈现的每一步都包含选择与解释，因此必须追问数据从何而来、为谁而造。 *边界*：以科学史、信息史与档案史的案例为主的概念性文集，不提供量化方法或可操作的评估指标。
- **Borgman (2015)** Big Data, Little Data, No Data: Scholarship in the Networked World. 通过考察科学实践指出，“大数据”“小数据”与“没有数据”是同一知识基础的不同面向：数据的价值取决于可持续的数据管理与社群实践，而不是规模本身；主张把研究数据当作基础设施来治理。 *边界*：基于 2010 年代中期的科研数据实践，偏信息学与科学社会学；不涉及生成式模型训练数据。
- **Cronbach & Meehl (1955)** Construct validity in psychological tests. 提出构念效度：一个测量是否有效，要看它在“名义网络”中与理论构念及其预测关系是否一致；信度高不等于有效，变量名相同也不等于测量了同一个东西。 *边界*：针对心理测验的经典框架，不涉及机器学习基准或大规模数据集；可作为概念依据而非操作手册。
- **Donoho (2017)** 50 Years of Data Science. 把“数据科学”追溯为统计学、计算与数据分析的结合：区分大数据科学的若干“学派”与传统统计学的严谨推断，核心主张是数据科学要成为科学，需要可复现、可检验的方法论而不只是工具。 *边界*：立场性综述，不是技术方法论文；不评估具体统计方法的优劣。
- **Drucker (2011)** Humanities approaches to graphical display. 批评“数据可视化就是把数据忠实地翻译成图形”的朴素观，提出“capta”等概念：图表是对数据的解释性再表达而非镜像，比例、分层与时间性等设计选择会构造读者对数据的理解。 *边界*：理论性/方法性论文，不提供实证评估或具体统计规范；要点据摘要与通识，未核全文。
- **Kitchin (2014a)** The data revolution: Big data, open data, data infrastructures and their consequences. 数据革命由大数据、开放数据与数据基础设施三股力量构成；数据不是中立的资源，而是被平台、机构与政策塑造的产物，需要从认识论、政治经济学与伦理角度重新审视。 *边界*：概念性专著，非实证研究；写作于 2014 年，对生成式 AI 训练数据的问题需补充后续文献。
- **Leonelli (2016)** Data-Centric Biology: A Philosophical Study. 以生物学为例论证“以数据为中心”的科学中，数据是开放、可重用的对象：数据的意义不能脱离采集、标注、打包与流通的基础设施及使用社群；哲学上应把数据视为可操作的资源而非孤立事实。 *边界*：案例集中在生物学与模式生物数据库；不涉及商业数据或中文语境。
- **Mayer-Schönberger & Cukier (2013)** Big data: A revolution that will transform how we live, work, and think. 大众化地提出大数据带来的三个转变：从样本到全量（N=all）、从追求精确到接受混杂、从寻找因果到寻找相关；主张数据化（datafication）与相关性足以指导决策。 *边界*：面向商业与公众的论点式著作，其中“N=all”与“相关即够”后来被大量统计与社会科学文献批评，不可当作方法论依据。
- **Stevens (1946)** On the Theory of Scales of Measurement. 把测量分为定类、定序、定距、定比四种标度，并指出不同标度允许的运算与统计量不同：先问测量尺度，才能判断什么统计有意义。 *边界*：四种标度的划分后来受到批评（如心理物理学与统计教育中的争议），不能机械套用；短文，不涉及现代测量模型。
- **Tukey (1962)** The Future of Data Analysis. 主张“数据分析”应被当作一门独立科学：它关心的是从数据中提取结论的整个过程（探索、绘图、检验与迭代），而不只是把统计当作正式概率推断；为后来的探索性数据分析（EDA）与数据科学铺路。 *边界*：展望性/方法论文，未提供可操作的数据质量评估框架。

## 数据集的构建

- **Akhtar et al. (2024)** Croissant: A Metadata Format for ML-Ready Datasets. 提出 Croissant 元数据格式：用统一的、可被工具读取的 schema 描述机器学习数据集的结构、文件、特征、划分、许可与来源，使数据集可发现、可验证、可复用，并与数据卡/数据说明书互补。 *边界*：arXiv 预印本（对应 NeurIPS 2024 Datasets & Benchmarks 版）；格式普及与工具生态仍在发展中。
- **Bender & Friedman (2018)** Data Statements for Natural Language Processing: Toward Mitigating System Bias and Enabling Better Science. 面向 NLP 提出“数据声明”（data statements）：记录语言变体、说话人与标注者特征、采集与标注方法、用途限制等，让数据集偏差可追溯、可比较，并让使用者知道数据能代表谁。 *边界*：主要是规范性提案，未提供质量评分方法；实施效果取决于作者是否如实填写。
- **Cohen (1960)** A Coefficient of Agreement for Nominal Scales. 提出 Cohen's kappa：在扣除随机一致之后衡量两名评定者在名义类别上的一致程度，使“标注一致性”有了可比较的基准。 *边界*：仅适用于两名评定者与名义尺度；对类别不平衡敏感，且高 kappa 只说明一致，不等于标注正确或有效。
- **Gebru et al. (2021)** Datasheets for datasets. 借鉴软件工程的“数据说明书”（datasheets），为数据集记录动机、构成、采集过程、清洗与标注、用途、分发与维护；主张数据集文档应随数据集一起发布，成为数据产品的一部分。 *边界*：提出的是文档模板与流程主张，不保证所填内容真实完整；CACM 版与 arXiv 2018 版细节略有差异。
- **Hayes & Krippendorff (2007)** Answering the Call for a Standard Reliability Measure for Coding Data. 介绍并用示例说明 Krippendorff's alpha 作为标准化信度指标：可处理多名编码者、多种测量尺度与缺失值，并报告置信区间；主张研究报告编码信度应交代指标与抽样设计。 *边界*：指标选择与抽样方式会影响结果；高信度只说明一致性，不说明内容效度。
- **Mitchell et al. (2019)** Model Cards for Model Reporting. 提出“模型卡”（model cards）：为模型记录用途、按子群分层的性能、适用与不适用场景、局限与伦理考量；主张模型报告应像产品说明一样标准化、透明。 *边界*：针对模型而非数据集本身；性能指标依赖报告者选择的评测集与划分。
- **Paullada et al. (2021)** Data and its (dis)contents: A survey of dataset development and use in machine learning research. 综述机器学习数据集从构想到使用的生命周期：采集、标注、文档化中的价值判断会进入模型，评估数据与基准也存在代表性、污染与“有用即真理”的循环；呼吁把数据集当作有政治与认识论后果的基础设施来审视。 *边界*：综述性文章，覆盖以计算机视觉与 NLP 为主，不提供统一的量化评估指标。
- **Sambasivan et al. (2021)** “Everyone wants to do the model work, not the data work”: Data Cascades in High-Stakes AI. 基于对高风险 AI 项目（如印度、非洲的健康与农业应用）的访谈提出“数据级联”：上游的数据采集、标注与本地情境缺失会在下游复合放大，损害模型性能与信任；根源常是数据工作被系统性低估。 *边界*：质性研究、样本有限，不能量化某类系统的失败率；结论针对高收入与低收入地区的高风险 AI 团队。
- **Snow et al. (2008)** Cheap and fast—but is it good? Evaluating non-expert annotations for natural language tasks. 用 Mechanical Turk 做非专家标注的实验：在若干大规模自然语言任务上，非专家多数投票的标注质量可接近专家，但需要合理的冗余与质量控制，且成本远低于专家标注。 *边界*：任务以分类、情感等为主；结论依赖众包平台与当时的任务设计，不能推广到需要专业判断的标注。
- **Vanschoren et al. (2014)** OpenML: networked science in machine learning. 介绍 OpenML：一个开放、联网的机器学习实验平台，把数据集、任务、算法与实验结果标准化并共享，使数据集的元数据（特征、来源、任务）可被机器读取与复用。 *边界*：平台覆盖面以经典机器学习任务为主，不等于所有领域数据集的治理方案；要点据摘要与通识，未核全文。

## 城市数据

- **Arcaute et al. (2015)** Constructing cities, deconstructing scaling laws. 用英国不同“城市”定义（行政边界、通勤流、聚类等）检验标度律：标度指数对不同边界定义与城市划分方式高度敏感，部分结论不再显著；“城市”本身的界定是标度研究的关键选择。 *边界*：基于英国数据；说明的是城市定义与标度估计的敏感性，不是否定城市标度现象。
- **Batty (2013)** The New Science of Cities. 提出“新城市科学”：城市是网络与流构成的复杂系统，形态、规模与标度源于个体互动与流动；应以流与关系（而非单纯位置）重新定义城市，连接复杂性科学、空间分析与城市计算。 *边界*：理论性专著，不涉及具体预测模型或数据采集规范；案例多来自西方城市。
- **Bettencourt (2014)** The Uses of Big Data in Cities. 讨论大数据在城市科学中的用途：把规划形式化为计算问题，并指出即使数据充足，大规模城市的全面规划在计算上也不可行；城市本质上是嵌入空间的自组织社会网络，大数据的首要作用是促进信息流动、学习与协调。 *边界*：观点性/综述性文章，不提供具体数据集或实证模型。
- **Bettencourt et al. (2007)** Growth, innovation, scaling, and the pace of life in cities. 用美国都市区数据发现城市规模与大量社会经济指标（GDP、专利、工资、犯罪等）呈超线性标度律（约 N^1.15），而与基础设施（道路长度、加油站等）呈亚线性（约 N^0.85）；提出城市标度源于社会互动密度，规模越大“生活节奏”越快。 *边界*：基于美国都市区截面数据；标度指数随国家、城市边界定义与指标而变，不是因果律。
- **Blondel et al. (2015)** A survey of results on mobile phone datasets analysis. 综述手机数据集分析的统计结果与方法：手机数据可用于研究人口流动、社交网络、经济与公共服务，但存在覆盖率、抽样偏差（单运营商、用户群体）、隐私与数据获取等局限；强调跨学科方法与数据治理。 *边界*：2015 年前后的综述，覆盖运营商通话与位置数据；不涉及之后的手机定位精度与平台数据变化。
- **Kitchin (2014b)** The real-time city? Big data and smart urbanism. 讨论“实时城市”：大数据与城市传感器让城市治理趋向实时监测与预报；但数据是选择性的、算法与仪表盘并非中立，城市应由“数据驱动的实时治理”转向对数据政治与城市权力的反思。 *边界*：理论性评论，案例为西方智慧城市，不是实证评估。与 Kitchin (2014a) 的专著同年，故正文写作须用 Kitchin (2014a) 与 Kitchin (2014b)，以 source-notes 的短引用为准。
- **Pappalardo et al. (2015)** Returners and explorers dichotomy in human mobility. 用大规模手机与出行调查数据发现人类移动的“返回者/探索者”二分：个体在访问地点数量上高度异质，一部分人主要回到少数常去地点（返回者），另一部分人持续探索新地点（探索者）；个体可按移动熵可靠分类，并影响流行病等模型。 *边界*：基于欧美手机数据与调查样本；分类依赖数据的时间窗口与地点识别方法。
- **Zheng (2015)** Trajectory Data Mining: An Overview. 综述轨迹数据挖掘：从轨迹预处理、停留点检测、异常与模式挖掘到交通预测与位置推荐，把轨迹数据视为城市计算的核心数据类型；强调数据质量、隐私与可解释性。 *边界*：综述性文章；方法以当时的 GPS、手机与出租车轨迹为主，未覆盖深度学习时代的新模型。
- **Zheng et al. (2014)** Urban Computing: Concepts, Methodologies, and Applications. 提出“城市计算”的概念、方法与框架：以城市大数据（交通、轨迹、POI、社交媒体、环境传感器等）为输入，结合数据挖掘、机器学习与可视化解决城市问题；综述城市感知、城市数据分析与城市服务设计。 *边界*：综述性文章，以 2014 年前的案例为主；不提供统一的数据质量标准。
- **Zhou & Ma (2005)** China's Urban Population Statistics: A Critical Evaluation. 系统评估中国城市人口统计口径：由于行政区划（市辖区、县级市、常住人口与户籍人口）定义变化，不同数据源给出的中国城市化率差异很大；使用中国城市人口数据必须先统一口径并说明数据来源。 *边界*：讨论的是 2000 年前后的统计口径与数据；不涉及之后的普查与常住人口制度变化。

## AI 数据与基准

- **Bai et al. (2022)** Training a Helpful and Harmless Assistant with Reinforcement Learning from Human Feedback. 发布 Helpful and Harmless 助手的人类反馈训练方法：先做有用性与无害性的偏好标注，再训练奖励模型与策略模型；强调无害性评估需要红队测试与对齐，并公开了部分数据与模型。 *边界*：arXiv 预印本；无害性标注依赖标注者与准则，不能保证对所有文化与语境的适用性。
- **Deng et al. (2009)** ImageNet: A large-scale hierarchical image database. 介绍 ImageNet：按 WordNet 层级组织的大规模标注图像数据库（当时 120 万以上图像、1000 多个类别），推动视觉识别从手工特征走向大规模数据驱动，也确立了“众包标注 + 层级类别”的数据集构建范式。 *边界*：面向图像分类基准；类别体系与图片来源（搜索引擎、Flickr）带有当时的选择偏差。
- **Gao et al. (2021)** The Pile: An 800GB Dataset of Diverse Text for Language Modeling. 发布 The Pile：约 800GB、22 个子集组成的英文文本语料（学术、代码、网页、对话等），并记录各来源的构成与去重方法，用于语言模型预训练研究；也引发对数据许可与污染的讨论。 *边界*：arXiv 预印本（年份按 arXiv 为 2021，种子常写 2020）；语料含大量网络内容，存在偏差与版权争议。
- **Hendrycks et al. (2020)** Measuring Massive Multitask Language Understanding. 提出 MMLU：覆盖 57 个学科、约 1.6 万道多项选择题的大规模多任务语言理解基准，用来评估模型的知识广度与推理能力；当时最大的 GPT-3 也远未达到人类专家水平。 *边界*：arXiv 预印本（年份按 arXiv 为 2020，ICLR 2021 版常被引作 2021）；题目来自考试与教材，存在数据污染与“知识记忆”混杂的问题。
- **Lin et al. (2014)** Microsoft COCO: Common Objects in Context. 提出 Microsoft COCO：面向场景理解的数据集，包含 30 余万张图像、80 类常见物体，提供像素级分割、关键点与多条图像描述；强调非图标式（non-iconic）场景与多任务标注，成为检测、分割与图像描述的标准基准。 *边界*：类别以日常物体与场景为主，不覆盖医学、遥感等专业影像；标注与划分版本会更新（如 2017 划分）。
- **Ouyang et al. (2022)** Training language models to follow instructions with human feedback. 用人类反馈强化学习（RLHF）对 GPT-3 做指令微调：先收集人工示范做监督微调，再用偏好排序训练奖励模型并做 PPO；13 亿参数的 InstructGPT 在人类偏好评估上优于 1750 亿参数的 GPT-3。 *边界*：arXiv 预印本（对应 NeurIPS 2022 版）；依赖大量人工标注与特定标注者群体，偏好评估的主观性与标注规范会影响结果。
- **Rajpurkar et al. (2016)** SQuAD: 100,000+ Questions for Machine Comprehension of Text. 发布 SQuAD：10 万以上由众包工人基于维基百科段落提出的阅读理解问题，答案是从段落中抽取的片段；作为抽取式阅读理解的标准基准，推动了机器阅读理解研究。 *边界*：基于维基百科，领域与语言受限；评测用精确匹配与词重叠，存在标注与答案歧义。
- **Schuhmann et al. (2022)** LAION-5B: An open large-scale dataset for training next generation image-text models. 发布 LAION-5B：从 Common Crawl 抓取并用 CLIP 过滤的 58.5 亿图像-文本对，配有 LAION-2B 等子集与工具，使大规模图文对比学习成为可能，并公开了可复现的构建流程。 *边界*：arXiv 预印本（对应 NeurIPS 2022 版）；数据不含原图只含 URL，存在链接失效、安全过滤与版权问题，未逐条人工审核。
- **Soldaini et al. (2024)** Dolma: an Open Corpus of Three Trillion Tokens for Language Model Pretraining Research. 发布 Dolma：包含约 3 万亿 token 的开放英文预训练语料，并详细记录来源（Common Crawl、学术、代码、书籍、Reddit 等）、过滤与去重流程；同时发布 Dolma Toolkit 与数据文档，便于复现与审计。 *边界*：arXiv 预印本；以英文为主，过滤器与去重策略会改变语料构成，未逐一核对版权与许可。
- **Wang et al. (2018)** GLUE: A Multi-Task Benchmark and Analysis Platform for Natural Language Understanding. 提出 GLUE：包含 9 个自然语言理解任务的多任务基准与诊断集，统一评估模型在蕴含、相似度、情感等任务上的迁移能力，并为各任务设定指标与人类基线。 *边界*：arXiv 预印本（ICLR 2019 版常被引作 2019）；后续 GLUE 出现饱和与版本更新（SuperGLUE），基准的构念覆盖有限。

## 复杂系统与网络数据

- **Barabási & Albert (1999)** Emergence of Scaling in Random Networks. 提出增长与优先连接（preferential attachment）机制，解释为什么许多真实网络呈幂律度分布（无标度网络）：新节点更倾向于连接度数高的节点，产生“富者愈富”的枢纽。 *边界*：给出的是理想化的生成机制；真实网络是否符合幂律需要统计检验，不能仅凭双对数图判断（见 Clauset et al., 2009）。
- **Broido & Clauset (2019)** Scale-free networks are rare. 用严格统计检验重新分析近 1000 个真实网络，发现只有少数（约 4%）的度分布符合幂律，且多数也只在有限尾部成立；“无标度网络”在经验上远比想象中罕见。 *边界*：结论依赖数据集选择与检验标准；不是否定度异质性或枢纽的存在。
- **Cimini et al. (2019)** The statistical physics of real-world networks. 综述真实网络的统计物理：从最大熵与指数随机图模型到配置模型与零模型，讨论度关联、社区、富人俱乐部等结构的统计检验，强调需要与零模型比较而不是只看描述性指标。 *边界*：综述性文章；方法偏网络结构与零模型，不涉及深度学习。
- **Clauset et al. (2008)** Hierarchical structure and the prediction of missing links in networks. 提出用层次随机图模型（HRG）预测网络中的缺失边：真实网络（如蛋白质网络、社交网络）常呈层次模块结构，HRG 能较好拟合网络结构并预测未观测到的连接。 *边界*：模型假设网络具有层次模块性；对不存在层次结构的网络效果有限。
- **Clauset et al. (2009)** Power-Law Distributions in Empirical Data. 给出幂律分布的经验数据检验与参数估计方法：用最大似然估计指数、KS 距离检验，并与对数正态、指数等备择分布做似然比比较；批评仅用直方图与双对数线性的做法。 *边界*：方法依赖样本量与尾部选择；不能证明生成机制。
- **Kolaczyk & Csárdi (2014)** Statistical Analysis of Network Data with R. 网络数据分析的 R 实践教材：涵盖网络数据的导入与表示、描述性统计、图模型、社区发现、网络抽样与推断，并配套 igraph 等工具；把网络数据当作有依赖结构的统计数据来处理。 *边界*：教材，侧重静态网络与 R 工具；不涉及时空网络或图神经网络。
- **Leskovec & Faloutsos (2006)** Sampling from large graphs. 系统比较大规模图的各种抽样方法（随机节点、随机边、随机游走、森林火灾等），发现随机游走与森林火灾抽样能较好保留度分布与路径等结构性质；为网络数据的抽样偏差与可扩展分析提供依据。 *边界*：比较基于特定大型真实网络；抽样效果依赖图类型与目标统计量。
- **Newman (2010)** Networks: An introduction. 网络科学的系统教材：从图论与网络度量、随机图与配置模型、社区结构到网络上的动力学与传播，给出网络数据采集、统计分析与建模的统一框架。 *边界*：教材（2010 年版）；不涉及后来的图神经网络与大模型。
- **Shalizi & Thomas (2011)** Homophily and Contagion Are Generically Confounded in Observational Social Network Studies. 论证在观测性社会网络研究中，同质性（homophily，相似的人相连）与传染/影响（contagion）在横截面数据上一般不可区分：两者都会产生相同的网络—行为相关性；需要纵向数据、工具变量或实验设计才能识别因果影响。 *边界*：理论性论文；不否认影响的存在，而是指出识别条件。
- **Stumpf et al. (2005)** Subnets of scale-free networks are not scale-free: Sampling properties of networks. 证明对无标度网络抽样得到的子网通常不再是标度无关的：有限的点或边抽样会截断尾部，并在小样本下产生近似指数型的度分布；提醒研究者区分“网络本身无标度”与“抽样导致的表象”。 *边界*：理论/模拟分析，针对随机节点抽样；不同抽样机制（如按边抽样）结论不同。

## 数据集的评价

- **Batini et al. (2009)** Methodologies for data quality assessment and improvement. 系统梳理数据质量评估与改进的方法论：从质量维度、度量指标、评估流程到改进策略，比较以数据、流程与元数据为中心的多种方法；主张数据质量需要组织层面的治理而不只是清洗。 *边界*：综述偏信息系统与数据库领域、止于 2010 年前；不涉及机器学习数据的标签质量与基准评估。
- **Jacobs & Wallach (2021)** Measurement and Fairness. 从测量理论看“公平性”：公平性指标是对构念（如“公平”）的操作化，选择哪个指标本身包含价值判断；主张用效度（构念效度、收敛效度、内容效度）评估公平性测量，而不是把某个指标当作公平本身。 *边界*：概念与方法论论文，不提供新的公平性算法；对效度检验的具体操作仍需研究者自行设计。
- **Kiela et al. (2021)** Dynabench: Rethinking Benchmarking in NLP. 提出 Dynabench：用“人在回路”的动态数据收集与模型对抗来评测 NLP，让模型与数据共同演化，以缓解静态基准的饱和、过拟合与刷榜问题；主张评测是持续过程而非一次性榜单。 *边界*：平台依赖人工标注与持续投入；对抗数据会随时间被模型再次适应。
- **Northcutt et al. (2021)** Pervasive Label Errors in Test Sets Destabilize Machine Learning Benchmarks. 用模型辅助的置信学习估计测试集标签错误，发现常用基准（如 ImageNet、CIFAR-10）的测试集存在显著比例的标注错误；修正测试集后，许多模型的排名与精度会明显变化，说明基准分数部分反映的是标签噪声。 *边界*：错误率是统计估计而非人工逐一核验；主要针对分类基准，不直接外推到生成式模型评测。
- **Plank (2022)** The “Problem” of Human Label Variation: On Ground Truth in Data, Modeling and Evaluation. 指出“人工标注分歧”不是噪声而是数据固有属性：同一文本可有多种合理标注，唯一金标准与一致性指标会抹平这种多解性；主张在数据、模型与评估中显式建模标注分布与解释多样性。 *边界*：立场性/综述性论文，不提供统一的多标注建模方法。
- **Pushkarna et al. (2022)** Data Cards: Purposeful and Transparent Dataset Documentation for Responsible AI. 提出 Data Cards：在数据集文档中记录来源、意图、构成、代表性、公平性与使用边界，并用可视化与结构化模板降低书写成本，把数据集透明性嵌入负责式 AI 的产品流程。 *边界*：偏产品与组织实践的规范性框架；卡片内容与格式由团队自选，不是强制审计标准。
- **Sainz et al. (2023)** NLP Evaluation in trouble: On the Need to Measure LLM Data Contamination for each Benchmark. 指出 LLM 评测面临“数据污染”危机：训练语料可能已包含基准测试样本，使分数失真；主张对每个基准建立可复现的污染检测流程并报告污染水平。 *边界*：聚焦基准污染，不讨论模型能力本身或评测饱和；检测依赖基准与训练语料的可获得性。
- **Shankar et al. (2017)** No Classification without Representation: Assessing Geodiversity Issues in Open Data Sets for the Developing World. 审计图像分类数据集的国别分布，指出开放数据集中“全球南方”国家的样本严重不足，导致模型在这些地区的精度下降；主张报告数据集的代表性与地理多样性。 *边界*：分析的是 ImageNet、Open Images 等视觉数据集与特定标签（如消费品），结论不能直接外推到其他模态。
- **Torralba & Efros (2011)** Unbiased look at dataset bias. 用跨数据集的“数据集偏差实验”揭示常用视觉数据集的样本选择与命名偏差：在一个数据集上训练的模型换到另一个数据集时性能显著下降，数据集名称会把隐含的拍摄与采样偏差带入模型。 *边界*：基于 2010 年前后的数个视觉数据集，不能直接量化今天大规模数据集的偏差。
- **Wang & Strong (1996)** Beyond Accuracy: What Data Quality Means to Data Consumers. 从数据消费者视角提出数据质量的多维框架：除准确性外还包括完整性、一致性、时效性、可解释性与可访问性等，并归纳为内在、情境、表征、可及四类；质量是“适合使用”（fitness for use），取决于使用者与任务。 *边界*：基于信息系统用户问卷，维度权重随任务而变；不是自动化的质量度量方法。

## 数据越多越好吗

- **Bender et al. (2021)** On the dangers of stochastic parrots: Can language models be too big?. 从环境成本、偏见与不可审计性等角度批评无边界扩张的语言模型：训练与推理消耗大量资源，网络文本的规模并不保证多样性或代表性，模型可能固化并放大社会偏见；主张在构建前先问“值不值得”。 *边界*：立场性论文（FAccT 2021）；不是对所有大模型用途的否定，也不提供替代方案的效果证据。
- **Feldman (2020)** Does learning require memorization? A short tale about a long tail. 理论证明在长尾分布下，若想在不看测试分布的情况下达到高精度，模型必须“记住”稀有类样本；小类样本的记忆是泛化的必要条件，不能简单把记住样本视为过拟合。 *边界*：理论论文（STOC 2020），模型与数据分布假设较理想化，不直接给出工程配方。
- **Gadre et al. (2023)** DataComp: In search of the next generation of multimodal datasets. 提出 DataComp：以“固定计算预算下的下游性能”为标准的受控数据筛选基准，比较过滤、去重、CLIP 分数等不同策展方法在 12.8B 图像-文本对上的效果；表明数据质量与筛选策略对模型性能影响巨大。 *边界*：arXiv 预印本（对应 NeurIPS 2023 版）；结论针对图像-文本对比学习，不自动适用于语言模型数据。
- **Halevy et al. (2009)** The Unreasonable Effectiveness of Data. 反驳“复杂模型或语义网能解决一切”的路线，主张简单模型配上海量数据往往更有效；数据的规模与覆盖可以弥补算法的朴素，促使业界把注意力转向数据获取与清洗。 *边界*：观点性文章（IEEE Intelligent Systems），写于 2009 年；不讨论数据偏差、隐私与标注质量。
- **Hoffmann et al. (2022)** Training Compute-Optimal Large Language Models. 重新拟合计算最优训练：在固定计算预算下，模型参数与训练 token 应大致等比例扩展（约每个参数 20 个 token），当时的主流大模型普遍训练不足；同等计算量下 Chinchilla 优于更大的模型。 *边界*：arXiv 预印本；结论依赖其拟合公式与实验设置，对数据质量、架构和训练方法的变化敏感。
- **Kaplan et al. (2020)** Scaling Laws for Neural Language Models. 在语言模型上系统拟合缩放律：测试损失随模型参数量、数据量与计算量呈平滑的幂律下降，且三者需要协调扩展；为“继续加大规模”提供了经验规律。 *边界*：arXiv 预印本；基于 2020 年前后、以网络文本训练的模型，不保证对指令微调或多模态模型同样成立。
- **Muennighoff et al. (2023)** Scaling Data-Constrained Language Models. 研究“数据受限”下的缩放：当可用数据少于计算最优所需时，重复训练数据仍有收益但边际递减，过度重复（超过约 4 个 epoch）几乎无益，可用小幅增加参数量来补偿；数据受限时应优先考虑质量与去重。 *边界*：arXiv 预印本（对应 NeurIPS 2023 版）；基于特定语料与训练配方，重复训练的收益随数据与模型规模变化。
- **Paul et al. (2021)** Deep Learning on a Data Diet: Finding Important Examples Early in Training. 提出“data diet”视角：在训练早期根据样本对损失的贡献（如梯度范数等指标）就能识别重要样本，剪掉大量“易学”样本后仍能保持精度，说明并非所有数据都同等有价值。 *边界*：arXiv 预印本（对应 NeurIPS 2021 版）；指标与剪枝比例依赖模型与数据集，未给出通用最优策略。
- **Sorscher et al. (2022)** Beyond neural scaling laws: beating power law scaling via data pruning. 通过理论分析与实验提出“数据剪枝”可以改变化石般的数据缩放律：保留信息量大或难例样本、剪掉冗余后，相同数据量下测试损失可低于幂律外推，甚至提高缩放指数；说明数据的选择性比数量更关键。 *边界*：arXiv 预印本（对应 NeurIPS 2022 版）；依赖参考模型与置信度估计，剪枝效果随任务与模型而变。
- **Zha et al. (2023)** Data-centric Artificial Intelligence: A Survey. 综述 data-centric AI：把重心从模型架构转向数据（训练数据、标签与评估数据）的开发、评估与维护，梳理数据获取、标注、增强、质量控制与数据管理中的方法与挑战。 *边界*：arXiv 预印本综述；覆盖面广但缺乏统一实验基准，所引性能数字不可直接比较。

## 数据伦理与治理

- **Birhane (2020)** Algorithmic Colonization of Africa. 讨论算法与 AI 在非洲的“殖民”问题：技术转移常以西方数据、概念与基础设施为中心，忽视非洲本地情境与知识；主张去殖民化的 AI 研究与实践，包括本地数据主权与参与。 *边界*：评论性文章（SCRIPTed 2020，按 Crossref 注册年份为 2020；种子常写 2021）；非实证研究。
- **Carroll et al. (2020)** The CARE Principles for Indigenous Data Governance. 提出 CARE 原则（Collective Benefit, Authority to Control, Responsibility, Ethics）：原住民数据治理应兼顾集体利益、原住民对数据的控制权、责任与伦理；与 FAIR 原则互补，强调数据主权。 *边界*：面向原住民数据治理的规范性框架；不适用于一般商业数据集。
- **D'Ignazio & Klein (2020)** Data Feminism. 提出数据女性主义：数据不是中立的，权力结构决定谁被计数、如何分类、为谁服务；主张用交叉性视角与参与式方法重新审视数据收集、可视化与算法，把数据实践与正义目标联系起来。 *边界*：理论性/规范性著作，案例以欧美为主；不提供统一的技术方案。
- **de Montjoye et al. (2013)** Unique in the Crowd: The privacy bounds of human mobility. 分析 150 万匿名手机用户的移动元数据，发现人类轨迹高度独特：仅需 4 个时空点（小时级精度）即可唯一识别 95% 的个体；常规匿名化（粗化、哈希）难以有效防止重识别，移动数据需要新的隐私框架。 *边界*：单一国家手机数据；“4 个点”的结论依赖数据的时空分辨率。
- **Dwork & Roth (2014)** The Algorithmic Foundations of Differential Privacy. 差分隐私的权威入门：通过在输出上加噪，使数据集中任何个体的存在与否几乎不改变输出分布，从而提供可证明、可组合的隐私保证；系统介绍 Laplace/指数机制、组合定理与差分隐私机器学习。 *边界*：理论教材；隐私预算 ε 与效用之间的权衡需结合具体应用，不给出位置数据特有的处理方法。
- **Floridi & Taddeo (2016)** What is data ethics?. 界定“数据伦理”的三大议题：信息与数据本身的价值与隐私、数据处理的伦理（如算法决策与责任）以及数据治理与政策；主张数据伦理是应对数字社会伦理问题的新框架，而非隐私法的附属。 *边界*：纲领性文章，未给出具体规则或合规标准。
- **Khatri & Brown (2010)** Designing data governance. 提出数据治理的决策框架：明确决策权与问责制（谁决定、谁负责），围绕数据原则、数据质量、元数据、数据访问与数据生命周期五类决策领域；主张数据治理是组织层面的设计与协商，不只是 IT 项目。 *边界*：面向企业数据治理，2010 年的框架；不涉及个人数据保护法的合规义务。
- **Zuboff (2019)** The age of surveillance capitalism: The fight for a human future at the new frontier of power. 提出“监控资本主义”：平台把人类经验转化为可预测的行为数据，用于行为修正与商业变现；数据不是副产品而是核心资产，主张这种逻辑侵蚀个体自主与民主制度。 *边界*：观点性/理论性著作，案例以大型科技公司为主；不是实证评估，也不代表所有数据商业模式的结论。
- **个人信息保护法 (2021)** 中华人民共和国个人信息保护法. 规定个人信息处理的基本原则与合法性基础、告知同意、敏感个人信息、跨境提供、个人权利与处理者义务、监管与法律责任；适用于在中国境内处理自然人个人信息的活动。 *边界*：2021-11-01 施行；具体适用以中国人大网官方文本与配套规定为准，本条为概览性转述。
- **数据安全法 (2021)** 中华人民共和国数据安全法. 确立数据分类分级保护、数据安全审查、数据出口管制与跨境提供等制度，界定数据处理者的安全义务与法律责任；适用于在中国境内开展的数据处理活动。 *边界*：2021-09-01 施行；条文以中国人大网官方文本为准，本条为概览性转述。

## 数据保护与使用规则（主要国家与地区）

- **CCPA (2018)** California Consumer Privacy Act (CCPA) (Cal. Civ. Code § 1798.100 et seq., as amended by the California Privacy Rights Act of 2020). 赋予加州消费者知情、删除、更正、退出“出售或共享”、限制敏感个人信息使用等权利，要求企业提供隐私通知并履行服务商与合同管理义务；2020 年 CPRA 修正（2023-01-01 生效）强化了敏感信息、数据最小化，并设立加州隐私保护局。 *边界*：以加州总检察长与 CPRA 官方文本为准；本条为概览性转述，不构成法律意见，未逐条核对全文。
- **PDL 1.0 (2024)** Public Data License (Version 1.0). 日本公共数据利用规约第 1.0 版（2024-07-05 制定，取代政府标准利用规约 2.0）：与 CC BY 4.0 兼容，允许商业与非商业利用、复制、改编与再分发，但须标明出处、不得歪曲或冒用官方身份、须遵守法令与公序良俗，且不保证数据的准确性。 *边界*：英文页面为非正式参考译本，以日文原文为准；本条为概览性转述，未逐条核对全文。
- **GDPR (2016)** Regulation (EU) 2016/679 of the European Parliament and of the Council of 27 April 2016 on the protection of natural persons with regard to the processing of personal data and on the free movement of such data (General Data Protection Regulation). 欧盟数据保护的基线规则：规定处理个人数据的合法性基础（同意、合同、法定义务等）、数据主体权利（访问、更正、删除、可携带等）、控制者与处理者义务、数据保护官与影响评估、跨境传输规则及监管机构；适用于在欧盟设立的处理者，以及向欧盟居民提供商品服务或监控其行为的境外处理者。 *边界*：以 EUR-Lex 官方最新版本（含更正）为准；本条为概览性转述，不构成法律意见，未逐条核对全文。
- **DATA.GOV.HK Terms (2025)** Terms and Conditions of Use of DATA.GOV.HK. 允许免费浏览、下载、分发、复制、链接与打印数据，商业与非商业用途均可，但须遵守使用条款、明确标示数据来源并确认政府及相关机构的知识产权、就相关索赔作出弥偿，且不得暗示官方认可；页面标注 Version 1.2（2025-05-26 更新）。 *边界*：以 data.gov.hk 最新版条款为准；本条为概览性转述，未逐条核对全文。
- **Greenleaf (2021)** Global Data Privacy Laws 2021: Despite COVID Delays, 145 Laws Show GDPR Dominance. 统计全球已有 145 个司法辖区制定数据保护或隐私法，GDPR 已成为事实上的全球模板与“充分性”参照；同时指出各国在执法、豁免与跨境规则上仍有显著差异。 *边界*：SSRN 工作论文/预印本，统计截至 2021 年；需与更新版本及各法域官方文本对照。
- **PDPO (1995)** Personal Data (Privacy) Ordinance (Cap. 486). 香港个人资料私隐的核心法例（1995 年制定，2012 年重大修订）：通过六项保护资料原则（DPP1–6）规范个人资料的收集（合法、公平、目的限定）、准确性、保存期限、安全、开放政策与查阅更正权利，适用于公私机构，并规定直接促销与资料披露等义务。 *边界*：条文以香港电子版法例最新版本为准；本条为概览性转述，不构成法律意见，未逐条核对全文。
- **APPI (2003)** Act on the Protection of Personal Information (Act No. 57 of 2003). 日本个人信息保护的基本法：规定个人信息处理者的义务、要配慮個人情報（敏感信息）的保护、第三方提供与跨境提供规则、匿名加工信息与假名加工信息的处理，以及个人信息保护委员会（PPC）的监督。 *边界*：仅日文原文具法律效力，英文译本仅供参考；条文以 PPC 最新版本为准，本条为概览性转述。
- **OGL 3.0 (2014)** Open Government Licence for public sector information (Version 3.0). 允许复制、发布、分发、改编并以商业或非商业方式利用公共部门信息，免版税、全球、永久、非排他；使用须署名（注明来源并提供许可链接）、不得暗示官方背书、不得歪曲信息，且不授予个人信息或第三方权利。 *边界*：以英国国家档案馆最新版本为准；只适用于标注该许可的信息，不覆盖个人数据或第三方内容；本条为概览性转述。
- **HIPAA (1996)** Health Insurance Portability and Accountability Act of 1996 (HIPAA), Public Law 104-191. 美国联邦健康信息隐私与安全框架：HIPAA 授权制订隐私规则（使用与披露、最小必要、患者权利）与安全规则（电子健康信息的行政、物理与技术保障），适用于医疗提供者、健康计划、清算所及其业务伙伴。 *边界*：细则见 45 CFR Parts 160/164 与 HHS 官方页面；本条为概览性转述，不构成法律意见，未逐条核对全文。
- **DPA 2018 (2018)** Data Protection Act 2018. 英国落实 GDPR 并建立“英国 GDPR”的主要立法（2018 c. 12）：规定个人数据处理规则、执法与情报用途的特殊处理、信息专员办公室（ICO）的职责与处罚，以及数据主体权利与豁免。 *边界*：以 legislation.gov.uk 最新版本为准；本条为概览性转述，不构成法律意见，未逐条核对全文。

## 科研数据与可复现性

- **Gelman & Loken (2014)** The Statistical Crisis in Science. 提出“研究者自由度”与“分岔路径的花园”（garden of forking paths）：即使没有显式 p-hacking，数据依赖的分析选择也会导致假阳性；主张预先指定分析计划并报告不确定性。 *边界*：评论性文章，案例来自心理学；不提供如何纠正已发表结果的统一方法。
- **Goodman et al. (2016)** What does research reproducibility mean?. 区分“可复现性”的多种含义：方法可复现（methods reproducibility）、结果可复现（results reproducibility）与推断可复现（inferential reproducibility），并讨论各层面对数据、代码与报告的要求。 *边界*：概念性文章；术语在不同学科仍有混用。
- **Ioannidis (2005)** Why Most Published Research Findings Are False. 论证在多数研究设计下，已发表的研究发现为真的概率可能低于 50%：小样本、小效应、大量检验、研究者灵活性、利益冲突与热门领域都会降低正预测值；给出提高可靠性的原则。 *边界*：是概率论证与元研究，不是对某个具体领域的实证审计；“多数为假”的结论依赖假设参数。
- **Michener (2015)** Ten Simple Rules for Creating a Good Data Management Plan. 给出撰写数据管理计划的十条简单规则：说明数据的类型、格式、标准与元数据，明确存储、备份、安全、归档与共享安排，以及角色与预算；强调数据管理计划应贯穿项目全周期。 *边界*：面向科研项目的数据管理建议，不涉及具体法规合规；要点据摘要与通识，未核全文。
- **Munafò et al. (2017)** A manifesto for reproducible science. 提出可复现科学的宣言：从研究设计、预注册、数据与代码开放、报告规范、同行评审到激励机制，系统性改革科研实践；把可复现性视为科学方法的核心而非事后补救。 *边界*：纲领性文章；具体改革措施的效果需逐项评估。
- **Nosek et al. (2018)** The preregistration revolution. 倡导预注册（preregistration）：在收集或分析数据前公开研究设计与分析计划，区分验证性研究与探索性研究，减少研究者自由度与报告偏倚；并讨论预注册的模板、平台与局限。 *边界*：预注册不能消除设计本身的缺陷；探索性研究需要以不同方式报告。
- **Open Science Collaboration (2015)** Estimating the reproducibility of psychological science. 对 100 项心理学研究进行大样本重复实验：仅约 36% 的重复研究达到统计显著，效应量平均约为原研究的一半；说明已发表心理学结果的可重复性被高估。 *边界*：针对 2008 年前后的心理学期刊论文，样本与领域有限；重复标准与选择性纳入会影响结果。
- **Simmons et al. (2011)** False-Positive Psychology: Undisclosed Flexibility in Data Collection and Analysis Allows Presenting Anything as Significant. 通过实验与模拟表明，研究者未披露的“分析自由度”（选择因变量、剔除被试、增加协变量、选择分组等）可以轻易把不显著结果变成显著；主张报告所有变量、样本与分析决策，或做预注册。 *边界*：模拟基于心理学常见做法；不意味着所有显著结果都不可信。
- **Starr et al. (2015)** Achieving human and machine accessibility of cited data in scholarly publications. 提出实现“被引用数据”的人机可访问性的建议：用持久标识符（如 DOI）标识数据集，把数据引用与文献引用关联，提供机器可读的元数据与许可，让数据可被发现、引用与重用。 *边界*：立场性/建议性文章；实施依赖数据仓储与出版商的协作。
- **Wilkinson et al. (2016)** The FAIR Guiding Principles for scientific data management and stewardship. 提出 FAIR 原则：科学数据应可发现（Findable）、可访问（Accessible）、可互操作（Interoperable）、可复用（Reusable），并对每项给出具体要求（持久标识符、元数据、开放许可、溯源等）；主张数据管理要让机器也能发现和使用数据。 *边界*：原则性框架，不是合规标准或认证；实施需要领域元数据规范与基础设施。

## 数据的局限与偏差

- **Groves & Lyberg (2010)** Total Survey Error: Past, Present, and Future. 总结“总调查误差”框架：调查估计的误差来自代表性（抽样、覆盖、无响应、调整）与测量（问卷、受访者、访谈员、处理）两大部分，各误差源相互权衡；评估调查数据应报告整体误差结构而非只看抽样误差。 *边界*：框架以传统抽样调查为主，不直接处理大数据与非概率样本的误差；用于概念性评估而非数值校正。
- **Hand (2008)** Statistics: A Very Short Introduction. 以“变化与不确定性”为主线介绍统计学：从数据收集、描述、抽样、推断到模型，强调统计是对不确定性的测量与沟通，而不是产生确定性结论的机器。 *边界*：入门教材，不提供技术细节；要点据摘要与通识，未核全文。
- **Kapoor & Narayanan (2023)** Leakage and the reproducibility crisis in machine-learning-based science. 系统审查基于机器学习的科学论文中的泄漏问题：常见模式包括用整个数据集做预处理或特征选择、划分不当、时间/空间/个体层面的信息泄漏等；调查发现大量论文存在可复现性风险，并给出检测清单。 *边界*：覆盖 2010 年代后的 ML 科学应用文献，不代表所有领域；清单是诊断性的，不保证消除泄漏。
- **Kaufman et al. (2012)** Leakage in data mining: Formulation, detection, and avoidance. 形式化数据挖掘中的“泄漏”（leakage）：训练与评估过程中混入了真实预测时不可获得的信息（如未来信息、与目标相关的特征）；给出泄漏的成因、检测与避免方法，强调泄漏会让离线评估严重高估模型。 *边界*：面向表格与商业数据挖掘；不覆盖深度学习中的预训练数据污染等问题。
- **Little & Rubin (2019)** Statistical analysis with missing data. 缺失数据分析的系统教材：从缺失机制、完整案例分析、加权、多重插补到似然与贝叶斯方法，说明不同机制下哪些方法有效，并强调缺失机制假设必须显式说明。 *边界*：教材，偏统计方法；不涉及机器学习中缺失值处理的工程细节。
- **Mehrabi et al. (2022)** A Survey on Bias and Fairness in Machine Learning. 综述机器学习中的偏差与公平性：从数据偏差（历史偏差、代表性不足、测量偏差、标签偏差）到算法偏差与评估偏差，梳理定义、指标与缓解方法（预处理、处理中、后处理），并指出公平性定义之间的冲突。 *边界*：综述性文章，覆盖到 2020 年左右；本条年份按 Crossref 注册记录为 2022（ACM CSUR 54(6)），引用时以 source-notes 的短引用为准。
- **Obermeyer et al. (2019)** Dissecting racial bias in an algorithm used to manage the health of populations. 分析美国医疗系统中用于分配健康管理资源的风险预测算法：算法用医疗费用作为“健康需求”的代理，因不同群体在医疗可及性上的差异，黑人患者在同等疾病负担下被系统性低估并得到更少资源；说明标签（代理变量）本身携带结构性偏差。 *边界*：基于美国特定医疗系统与一个商业算法；说明的是代理标签问题，不是所有医疗算法的普遍结论。
- **Olteanu et al. (2019)** Social Data: Biases, Methodological Pitfalls, and Ethical Boundaries. 系统梳理社交媒体“社会数据”的偏差与陷阱：数据生成、选择、过滤与解释各环节都会引入偏差（如平台用户不代表总体、算法推荐与内容审核），并讨论研究伦理边界；主张报告数据的产生过程与限制。 *边界*：综述性文章，以西方社交媒体平台为主；不提供具体的偏差校正公式。
- **Rubin (1976)** Inference and missing data. 提出缺失数据的三种机制（MCAR、MAR、MNAR）与基于似然的推断框架：在 MAR 下忽略缺失机制的似然推断仍可得到有效估计，而简单删除或完整案例分析可能产生偏倚。 *边界*：经典统计框架，依赖模型正确设定；对不可检验的 MNAR 需做敏感性分析。
- **Suresh & Guttag (2021)** A Framework for Understanding Sources of Harm throughout the Machine Learning Life Cycle. 提出贯穿机器学习生命周期的“危害来源”框架：数据创建、问题设定、模型构建与部署各阶段都可能产生分配性、代表性、质量与测量层面的危害；主张在生命周期各环节识别与缓解。 *边界*：概念框架，不是实证评估；覆盖面广但不深入单一技术方案。

## 地理数据与中国数据规范

- **Han et al. (2025)** Research on multiscale OpenStreetMap in China: data quality assessment with EWM-TOPSIS and GDP modeling. 用 EWM-TOPSIS 与 GDP 建模评估 2014–2020 年中国多尺度 OSM 数据质量：全国尺度质量先升后降再趋稳，省、市尺度差异显著并受人口与地理环境影响；评价指标包括路网长度完整性、道路名称属性完整度、POI 名称属性完整度与 POI 更新频率等。 *边界*：评价指标与权重是作者构建的；数据截至 2020 年，不保证今天仍相同。
- **Heuvelink (1998)** Error Propagation in Environmental Modelling with GIS. 系统论述 GIS 与环境模型中的误差传播：输入不确定性可用随机场误差模型刻画，经空间操作与模型运算后传播到输出，可通过泰勒近似或蒙特卡洛模拟量化；结果对模型非线性与输入误差的空间相关结构敏感。 *边界*：1998 年专著，侧重连续型数值误差与确定性环境模型；不涉及分类误差、深度学习或现代时空误差方法。
- **Olofsson et al. (2014)** Good practices for estimating area and assessing accuracy of land change. 给出土地变化面积估计与精度评估的“良好实践”：用概率抽样（推荐分层随机抽样）获取参考数据，以混淆矩阵为基础、按各层地图面积加权估计用户精度、生产者精度与总体精度，并用误差调整得到无偏面积估计与置信区间。 *边界*：面向基于样本的精度评估；参考数据本身的质量与时空一致性是前提，不适用于便利样本。
- **Openshaw (1984)** The modifiable areal unit problem. 提出可塑性面积单元问题（MAUP）：普查区、网格、行政区等统计单元并非自然单元，聚合分析的结果同时依赖单元大小（尺度效应）与划分方式（分区效应）；分析者应检验结论对单元划分的敏感性。 *边界*：1984 年专著，偏统计敏感性分析；对个体层面数据不适用。出版记录标为 1983，通行引用为 1984。
- **Ploton et al. (2020)** Spatial validation reveals poor predictive performance of large-scale ecological mapping models. 比较随机交叉验证与空间交叉验证对大规模生态制图模型的评估：随机划分下的高精度在空间独立验证下大幅下降，说明空间自相关导致随机验证严重高估模型的外推能力。 *边界*：基于特定生态遥感制图案例；结论强调验证设计，而非否定具体模型。
- **Roberts et al. (2017)** Cross‐validation strategies for data with temporal, spatial, hierarchical, or phylogenetic structure. 系统说明交叉验证在具有时间、空间、层级或系统发育结构的数据上会失效：随机划分会让训练与测试样本相关，导致过高的泛化估计；给出分块（block）、留一区域等划分策略与选择建议。 *边界*：方法学综述，不提供自动选择划分方案的算法；效果依赖块大小与数据的相关结构。
- **Zhang & Goodchild (2002)** Uncertainty in Geographical Information. 从地理信息科学角度系统讨论“不确定性”：区分位置、属性、时间与关系的不确定性，介绍概率、模糊与证据等表示与传播方法，主张把不确定性显式纳入 GIS 数据模型与分析流程。 *边界*：2002 年专著，偏经典空间数据模型；不涉及机器学习与遥感深度学习的预测不确定性。
- **Zhang et al. (2015)** Density and diversity of OpenStreetMap road networks in China. 用 2014 年 5 月中国 OSM 路网分析 340 个地级市的道路密度与类型多样性：东部整体较高、中部差异明显、西部路网密度低；并讨论了 OSM 的信息采集机制。 *边界*：只反映 2014 年 5 月的 OSM 路网；分析的是密度与类型多样性，不是完整性或位置精度评估。
- **Zheng & Zheng (2014)** Assessing the Completeness and Positional Accuracy of OpenStreetMap in China. 以百度地图为参照评估中国 OpenStreetMap 的完整性与位置精度：2011–2013 年全国超过 94% 的区域属于要素很少或没有的“不完整区域”，北京、上海最完整；约 71% 的 OSM 数据比百度简略，平均约 66% 的数据准确。 *边界*：数据为 2011–2013 年；参照是百度地图而非权威测绘数据；不能当作今天中国 OSM 的现状。
- **全国人大常委会 (2017)** 中华人民共和国测绘法. 规定测绘活动的基本制度：测绘资质、测绘基准与系统（含国家测绘基准与坐标系统）、基础测绘、地理信息成果管理与安全、地图管理及法律责任；为地理数据采集、生产与使用提供法律依据。 *边界*：2017 年修订，2017-07-01 施行；条文以中国人大网官方文本为准，本条为概览性转述。
- **国务院 (2015)** 地图管理条例. 确立地图编制、审核（审图号）、出版、展示与互联网地图服务的管理制度；公开地图须依法送审，地图内容须符合国家有关规定（国务院令第664号，2016-01-01 施行）。 *边界*：行政法规，具体适用以官方最新文本为准；本条为概览性转述，未逐条核对全文。
- **自然资源部 (2023)** 公开地图内容表示规范. 规定公开地图在表示中国版图、台湾、藏南、南海诸岛、钓鱼岛等时的内容要求与审图依据；编制和发布公开地图须按标准表示，不得漏绘、错绘（自然资规〔2023〕2号）。 *边界*：部门规范性文件，具体条款以中国政府网发布的官方文本为准；本条为概览性转述，未逐条核对全文。

## 研究范式综述

- **Jain et al. (2020)** Overview and Importance of Data Quality for Machine Learning Tasks. 从机器学习任务角度综述数据质量：模型性能上界由数据质量决定；主张按设计好的指标评估数据质量并配套转换操作，强调使用数据集前先理解数据，否则分析不可靠、决策不可信。 *边界*：KDD 2020 教程短文（2 页），为概览性综述而非实证评估；具体质量指标与阈值需按任务设计。
- **Roh et al. (2021)** A Survey on Data Collection for Machine Learning: A Big Data - AI Integration Perspective. 综述机器学习的数据收集：把数据收集拆为数据获取（data acquisition）、数据标注（labeling）与对已有数据/模型的改进，梳理各技术适用场景、数据管理视角下的取舍与研究挑战，并指出深度学习使标注数据需求更大。 *边界*：从数据管理与机器学习交叉视角写的综述，覆盖到 2019 年前后的技术；不提供统一的质量度量或法规合规条款。

