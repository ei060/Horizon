---
layout: default
title: "Horizon Summary: 2026-12-02 (ZH)"
date: 2026-12-02
lang: zh
---

> 从 166 条内容中筛选出 23 条重要资讯。

---

**科技新闻**
1. [NSA 建议立即向后量子密码迁移](#item-tech-news-1) ⭐️ 8.0/10
2. [Astral 的 Python 类型检查器 ty 发布 1.0](#item-tech-news-2) ⭐️ 8.0/10
3. [AT Protocol Spaces 公测上线，支持私密数据共享](#item-tech-news-3) ⭐️ 8.0/10
4. [亚马逊发布首个开放权重模型 Ergo：1.1 万亿参数并上线 Bedrock](#item-tech-news-4) ⭐️ 8.0/10
5. [小米发布 Xiaomi-Robotics-U1 多视角生成与编辑模型](#item-tech-news-5) ⭐️ 8.0/10
6. [DeepMind 推出 CellGemma 癌症疗法发现模型](#item-tech-news-6) ⭐️ 7.0/10
7. [Simon Willison 主张代码驱动 AI 插图更实用](#item-tech-news-7) ⭐️ 7.0/10
8. [AWS 首次将 Anthropic Claude 引入本地部署](#item-tech-news-8) ⭐️ 7.0/10
9. [Motional 在拉斯维加斯推出全无人出租车](#item-tech-news-9) ⭐️ 7.0/10
10. [42 州总检察长寻求阻止 Character.AI 出售用户数据](#item-tech-news-10) ⭐️ 7.0/10
11. [斯坦福团队称新互连材料越细电阻率越低](#item-tech-news-11) ⭐️ 7.0/10
12. [Anthropic 协助论文：MLWE 理论攻击并非实际破解](#item-tech-news-12) ⭐️ 7.0/10
13. [阶跃 Step 5 发布：以更少 Token 换取更高智能指数](#item-tech-news-13) ⭐️ 7.0/10
14. [腾讯拟削减至多半数英伟达预算，阿里字节加码国产芯片](#item-tech-news-14) ⭐️ 7.0/10
15. [中科院空天院完成 1 Tbps 激光通信实验](#item-tech-news-15) ⭐️ 7.0/10

**科技博客**
1. [satmux：用地面中转与连接复用加速机上 Wi-Fi](#item-tech-blog-1) ⭐️ 5.0/10
2. [巡影：AI 搜片、网盘转存与虚拟 Emby](#item-tech-blog-2) ⭐️ 4.0/10

**财经新闻**
1. [沃伦·巴菲特去世，享年 96 岁](#item-finance-news-1) ⭐️ 8.0/10
2. [香港政府动议二读虚拟资产服务修订条例草案 拟强制交易及托管等服务提供者发牌或注册](#item-finance-news-2) ⭐️ 8.0/10
3. [中国将限制大型人形机器人及配套技术出口](#item-finance-news-3) ⭐️ 7.0/10
4. [美国批准能源基础设施开发大规模改革](#item-finance-news-4) ⭐️ 7.0/10
5. [八达通网络攻击致约 60 万项「转数快」收款人资料被存取](#item-finance-news-5) ⭐️ 7.0/10
6. [美国 2026 年人口或现 1790 年以来首次年度下降](#item-finance-news-6) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [NSA 建议立即向后量子密码迁移](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ⭐️ 8.0/10

美国国家安全局（NSA）公开建议各组织立即优先向后量子密码（PQC）迁移，以保护与国家安全相关的系统和通信。该发布属于安全建议，而非新算法发布或已确认的现有密码被破解事件，重点在于把迁移提上当前日程。建议对象包括运行 TLS、SSH 等常见协议及企业基础设施的组织；现有材料未列出具体截止时间、强制合规要求或推荐算法清单。

hackernews · intunderflow · 12月2日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50730738)

**「背景」** 后量子密码指旨在抵御未来量子计算机攻击的加密算法；迁移的紧迫性主要来自“先收集、后解密”的风险，即对手可保存今天截获的加密流量，待量子能力成熟后再解密。NSA 此前已要求国家安全系统从 2027 年起在新采购中采用抗量子密码，这使当前“立即迁移”的建议更像是要求机构尽早启动跨越多年的替换工作。

**「对运维团队的实际影响」** 对仍在 TLS、SSH 和 VPN（如 WireGuard、IKEv2）中依赖量子脆弱算法的运维团队来说，这意味着工作要从密码资产清点开始：先找出哪些系统和证书仍使用旧算法、按暴露风险排序，再分批替换，而不是等待一次性切换。相关迁移研究指出，企业级后量子迁移的复杂度远超 SHA-1 到 SHA-2 或 TLS 1.3 这类过往升级，时间线预计长达 5–15 年以上，因此混合算法的支持情况需要尽早纳入证书、终端设备和云服务的采购与生命周期管理。

**「社区讨论」** 评论者对紧迫性看法不一：有人引用同日另一份新闻稿称，近期“SI”进展并不构成即时且广泛的威胁，但同一表述仍要求业界与政府尽快升级；也有人指出，NSA 使用的是“迁移”和“必须优先实施”，而不是“必须立即停止使用”，因此这更像预防性推动，而非 RSA/ECDSA 已被攻破的警报。还有系统管理员追问普通场景下 TLS、WireGuard、SSH、IKEv2 的混合算法配置指南，显示可操作的迁移资料是实际需求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thequantuminsider.com/2026/05/08/post-quantum-migration-timelines-government-industry-impact/?trk=article-ssr-frontend-pulse_little-text-block">Quantum Security Deadlines are Here - What Happens Next?</a></li>
<li><a href="https://postquantum.com/security-pqc/enterprise-pqc-migration-study/">Enterprise PQC Migration: New Study Predicts 5–15+ Year Timelines</a></li>
<li><a href="https://www.forescout.com/resources/guide-post-quantum-cryptography-migration-a-readiness-roadmap/">Post-Quantum Cryptography Migration: A Readiness Roadmap</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#cybersecurity`, `#NSA`, `#TLS/SSH`, `#standards adoption`

---

<a id="item-tech-news-2"></a>
### [Astral 的 Python 类型检查器 ty 发布 1.0](https://simonwillison.net/2026/Dec/1/ty/) ⭐️ 8.0/10

Astral 的 Python 类型检查器 ty 已发布 1.0，官方表示现在“建议用于生产环境”。Astral 称，ty 已成为 OpenAI 默认且部署最广的类型检查器，覆盖数百万行关键 Python 代码；OpenAI 内部迁移后报告速度中位数提升 24 倍、峰值内存占用降低 73%。ty 还内置 Django 支持，但前提是同时安装 django-types 包。

rss · Simon Willison · 12月1日 21:53

**「背景」** Python 代码通常用类型标注描述变量和函数接口，类型检查器则在运行前静态分析这些标注并报告不一致。ty 是 Astral 针对这一环节推出的实现，1.0 表示该工具从早期版本进入稳定版本线。

**「影响」** 对已使用 Django 的 Python 团队，采用 ty 时需要额外安装 django-types 才能获得内置 Django 支持；其他团队可将 ty 作为生产环境的类型检查选项，但上述速度与内存收益来自 OpenAI 的迁移报告，尚非独立基准测试结果。

**标签**: `#Python`, `#type checker`, `#Astral`, `#developer tools`, `#static analysis`

---

<a id="item-tech-news-3"></a>
### [AT Protocol Spaces 公测上线，支持私密数据共享](https://simonwillison.net/2026/Dec/1/at-protocol-spaces/) ⭐️ 8.0/10

AT Protocol 已上线 Spaces 公开测试版，为 Bluesky 生态引入私密数据和按群体共享的机制；此前在该协议上发布的内容都是公开的，并会被公开网络广泛镜像。一个 space 相当于一个群组，其他用户可以加入成为成员，从而获得权限，从数据所有者的 PDS（个人数据服务器）读取其中的私密数据；数据本身仍留在用户自己的 PDS 上，免费的 bsky.social 是目前最流行的托管选择。该功能被定位为供开发者构建应用的平台，而不是现成的终端用户功能，因此实际用途和影响仍待观察。公开测试版也意味着相关能力和稳定性尚未最终定型。

rss · Simon Willison · 12月1日 20:48

**「背景」** AT Protocol 是 Bluesky 所基于的开放协议，用户发布的数据存放在个人数据服务器（PDS）上，其中免费的 bsky.social 是最主流的托管选择。此前该网络上的数据默认全部公开，并被广泛镜像到公共网络中，协议本身没有提供私密或按组共享的能力。Spaces 正是为这一公开数据模型补上按成员授权读取的机制。

**「对开发者的直接影响」** 对构建在 AT Protocol 上的开发者来说，接入路径已经明确：参考 PDS 已内置 Spaces 支持，官方同时提供 TypeScript 与 Go 版 SDK 以及 Jetstream 的 spaces 工具；使用其他语言或自行运维 PDS 的团队则需要按规范自行实现，才能读写 space 内受成员权限约束的记录。第三方报道称上线一天内已有超过 1300 个 PDS 主机启用该能力，这意味着客户端和索引服务需要处理“同一 PDS 内既有公开数据、又有仅限成员读取的数据”这一新状态，而不是假定所有记录都可公开抓取。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://atproto.com/blog/the-spaces-public-beta-is-now-live">The Spaces Public Beta is Now Live - AT Protocol</a></li>
<li><a href="https://appdevelopermagazine.com/at-protocol-spaces-public-beta-adds-private-data-for-bluesky-apps/">AT Protocol Spaces Public Beta Adds Private Data for Bluesky ...</a></li>

</ul>
</details>

**标签**: `#AT Protocol`, `#Bluesky`, `#decentralized social`, `#privacy`, `#public beta`

---

<a id="item-tech-news-4"></a>
### [亚马逊发布首个开放权重模型 Ergo：1.1 万亿参数并上线 Bedrock](https://www.solidot.org/story?sid=86048) ⭐️ 8.0/10

亚马逊于 12 月 1 日在 re:Invent 大会上发布其首个自研开放权重模型 Ergo，并已上线 Amazon Bedrock；该模型面向长时程智能体任务，总参数 1.1 万亿，采用 MoE 架构，每个 token 激活 550 亿参数，输入和输出定价分别为每百万 token 1 美元和 3 美元。亚马逊称 Ergo 在开放权重模型中跑分排第一或第二，仅次于月之暗面的 Kimi，但仍落后 OpenAI 和 Anthropic 的闭源模型，并称其代码任务成本仅为 Claude Opus 5.5 的十分之一、比 Kimi K3.1 Pro 低 10%。该模型针对 AWS Trainium3 和 Bedrock 优化，在这两类环境下每秒可输出逾 400 个 token，turbo 模式可提升到 2000 至 2200 个 token；其许可证禁止为绕过拒绝响应机制而修改模型权重。上述跑分和性能均为亚马逊方面说法，尚无独立基准验证。

rss · Solidot · 12月2日 07:13

**「背景」** Ergo 由亚马逊 Frontier Model Research 团队开发，采用混合专家（MoE）架构：总参数为 1.1 万亿，但每个 token 只激活约 550 亿参数，并支持 100 万 token 上下文和最多 12.8 万 token 输出。WIRED 将其定位为美国本土的开放权重模型，以同时应对中国开放权重模型和闭源 AI 实验室的竞争。

**「影响」** 对通过 Bedrock 调用模型的团队而言，Ergo 提供了一个按输入每百万 token 1 美元、输出 3 美元计费，并可切换 turbo 模式的长时程智能体选项；但许可证禁止为绕过拒绝机制而修改权重，自行改造或再分发前需核对条款。由于缺乏独立基准，其成本与代码能力比较应视为厂商声明而非已验证结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.wired.com/story/amazon-says-its-open-weight-ergo-ai-model-is-the-most-capable-to-date/">Amazon Says Its Open - Weight Ergo AI Model Is the ‘Most... | WIRED</a></li>
<li><a href="https://www.youtube.com/watch?v=ubMhz8-NsGU">Amazon is now a frontier AI lab ( Ergo , explained) - YouTube</a></li>

</ul>
</details>

**标签**: `#Amazon`, `#open-weight models`, `#large language models`, `#AI agents`, `#Trainium`

---

<a id="item-tech-news-5"></a>
### [小米发布 Xiaomi-Robotics-U1 多视角生成与编辑模型](https://card.weibo.com/article/m/show/id/2309405371737000247323) ⭐️ 8.0/10

小米于 12 月 2 日发布具身智能模型 Xiaomi-Robotics-U1，把多视角生成与编辑统一到同一模型，支持迁移、替换、添加、移除和移动五类操作。小米称，在自建评测集上，该模型的总分、指令遵循和多视角一致性三项得分均排名最高；在每项仅使用 1—8 小时真实示范时，用编辑数据训练 Xiaomi-Robotics-1，未见环境中五项任务的平均成功率从 11.1% 升至 82.2%。这些结果均为厂商自报，基于自建评测集，尚无独立验证，来源也未给出完整技术细节。

telegram · zaihuapd · 12月2日 11:42

**「背景」** 小米在具身数据生成上已有前作：据公开资料，小米于 7 月 15 日发布的 Xiaomi-Robotics-U0 是一个 38B 参数的统一多模态自回归模型，可在多种机器人本体上生成多视角场景，并进行结构化、可控的具身迁移编辑，同时保持多视角一致性。此次 Xiaomi-Robotics-U1 延续这一方向，将生成与编辑统一到同一模型中，并支持迁移、替换、添加、移除、移动五类操作。

**「影响」** 对机器人学习团队而言，这一方案声称可以用编辑后的多视角数据补充稀缺的真实示范；但小米未说明模型权重、代码或接口是否开放，实际复现与接入成本仍无法评估。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/html/2607.11643">Xiaomi - Robotics - U 0: Unified Embodied Synthesiswith World...</a></li>
<li><a href="https://www.xiaomi-mimo-ai.com/blog/xiaomi-robotics-u0.html">Xiaomi - Robotics - U 0: 38B Embodied Foundation Model for Robot...</a></li>

</ul>
</details>

**标签**: `#embodied AI`, `#robotics`, `#multi-view generation`, `#model editing`, `#Xiaomi`

---

<a id="item-tech-news-6"></a>
### [DeepMind 推出 CellGemma 癌症疗法发现模型](https://deepmind.google/models/gemma/cellgemma/) ⭐️ 7.0/10

DeepMind 推出了 CellGemma，这是一个基于 Gemma、旨在加速新癌症疗法发现的模型。现有信息未包含模型规模、训练数据、基准结果或可用范围，相关能力仍需独立验证。Hacker News 上有评论者称，相关论文中多个对比模型未能超过均值偏移（mean-shift）基线，而 CellGemma 作为微调 LLM，其上下文窗口已包含不同情境下的平均表达量，只需超过该基线即可。

hackernews · estebandalelr · 12月2日 08:41 · [社区讨论](https://news.ycombinator.com/item?id=50726701)

**「背景」** 细胞扰动反应预测通常以基线基因表达谱为参照，估计药物或其他扰动后表达谱会怎样变化。CellGemma 是 Google DeepMind 基于 Gemma 4 E4B 架构微调的轻量级开放模型，专门把基线表达与扰动信息一起作为输入来完成这类预测。

**「对研究团队的实际影响」** 对癌症研究团队来说，CellGemma 的直接用途是把候选治疗方案作为输入、预测人细胞会如何响应，从而在开展湿实验之前对治疗策略排序、决定优先级。开发者在构造输入时需注意：该模型为人类基因单独分配了近 2 万个专用 token，基因名不会被拆成普通子词，这与一般语言模型的文本预处理方式不同。

**「社区讨论」** LarsDu88 认为评测基线存在问题：部分对比模型连均值偏移基线都未超过，而 CellGemma 能直接获得不同情境下的平均表达量。另有评论者怀疑这类高层建模对细胞真实机制的理解不足，awongh 也质疑高层 token 预测为何能预测化学、细胞因子、遗传和临床输入的效果；同时有人称赞 DeepMind 的进展并认为该方向值得推进。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gemma.ai/models/cellgemma/model-card/">CellGemma model card - Gemma Docs</a></li>
<li><a href="https://deepmind.google/models/gemma/cellgemma/">CellGemma — Google DeepMind</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/">CellGemma : Predicting cell responses to help accelerate cancer ...</a></li>

</ul>
</details>

**标签**: `#AI for biology`, `#cancer research`, `#Gemma`, `#model evaluation`, `#DeepMind`

---

<a id="item-tech-news-7"></a>
### [Simon Willison 主张代码驱动 AI 插图更实用](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 7.0/10

在一篇评论文章中，Simon Willison 主张，由大语言模型生成代码、再渲染出的 AI 插图，比图像生成模型的直接输出更适合商业视觉设计，因为结果可编辑、可修改。这里的“更有用”是作者基于可编辑性和工作流适用性的论点，并非新模型发布或独立评测结论。Willison 在讨论中补充认为，Anthropic 未提供文生图模型，但 Claude 已足以按业务客户需求生成这类基于代码的视觉设计资产。

hackernews · gmays · 12月2日 01:56 · [社区讨论](https://news.ycombinator.com/item?id=50724017)

**「背景」** 多数 AI 图像生成工具依赖直接输出位图的模型，Stable Diffusion、DALL-E 和 Midjourney 是这一路线的早期代表。代码驱动的插图则让大模型编写代码来生成图形，因此产物可以继续编辑，适合需要反复调整版式和细节的商业视觉设计。

**「实际影响」** 对需要业务视觉素材的团队而言，实际变化是交付物从不可编辑的位图变成可纳入版本管理的代码：Anthropic 于 2026 年 4 月推出 Claude Design，可在 Claude 对话、Claude Code 和 Artifacts 中生成设计稿并支持画布内编辑，因此后续修改可以靠调整提示或直接改动生成结果完成，而不必整张重新生成。代价是接手者需要能读懂生成的 SVG/HTML 结构，编辑能力才真正可用。

**「社区讨论」** 评论者 jjcm 认同代码产物可编辑，但质疑最终效果是否够好，并认为大语言模型在缺少可验证目标时容易做得平庸；bambax 说结果仍像常见的 AI 生成图，不过用代码驱动 Blender 或 FreeCAD 并保留可调参数很有价值。jillesvangurp 则报告 ChatGPT 可操作 Darktable 或 Photoshop 完成有依据的编辑，显示这类工具驱动方式已在实际工作流中出现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/">Code - driven AI illustrations are more useful than images from...</a></li>
<li><a href="https://www.anthropic.com/news/claude-design-anthropic-labs">Introducing Claude Design by Anthropic Labs</a></li>
<li><a href="https://claude.com/product/design">Claude Design | More than an AI design assistant</a></li>

</ul>
</details>

**标签**: `#AI code generation`, `#LLM applications`, `#design tools`, `#image generation`, `#developer workflows`

---

<a id="item-tech-news-8"></a>
### [AWS 首次将 Anthropic Claude 引入本地部署](https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/) ⭐️ 7.0/10

AWS 将把 Anthropic Claude 作为其全托管 AI Factories 基础设施的一个选项提供给客户，使 Claude 首次能够部署在客户自己的数据中心内。当前披露仅确认了这一产品方向，尚未公布技术架构、定价、可用区域或正式上线时间。

rss · TechCrunch · 12月2日 14:00

**「背景」** AWS AI Factories 是 AWS 提供的全托管 AI 基础设施方案，把算力、模型与相关服务整体部署到客户自有的数据中心内运行。据 TechCrunch 报道，AWS 与 Anthropic 在 re:Invent 大会上宣布，企业客户将首次能够在自己本地数据中心运行 Claude；此前 Claude 只能通过 AWS 的云端服务调用。

**「受监管客户可在本地运行 Claude」** 对于受监管行业或有严格数据主权要求的客户，这一选项使他们能在自有数据中心运行 Claude，并让特定数据保留在本地。采用前提是使用 AWS 的托管 AI Factories 基础设施，而不是获得可脱离 AWS 独立部署的模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/">AWS is making Anthropic Claude available on - premises for the first...</a></li>
<li><a href="https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories">Run Claude on premises via AWS AI Factories</a></li>
<li><a href="https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents">AWS and Anthropic bring Claude on-premises via AI Factories</a></li>
<li><a href="https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/">AWS AI Factories now bring Anthropic and OpenAI models to ...</a></li>

</ul>
</details>

**标签**: `#Anthropic Claude`, `#AWS`, `#on-premises AI`, `#enterprise AI infrastructure`, `#cloud computing`

---

<a id="item-tech-news-9"></a>
### [Motional 在拉斯维加斯推出全无人出租车](https://techcrunch.com/2026/12/02/uber-speeds-up-robotaxi-push-as-motional-goes-driverless-in-las-vegas/) ⭐️ 7.0/10

Motional 通过 Uber 在拉斯维加斯上线了完全无人的机器人出租车服务。Motional 由现代汽车集团多数持股，此次推出的服务意味着车辆在载客时车内没有驾驶员。来源未披露车队规模、运营范围、收费标准或安全记录等细节。

rss · TechCrunch · 12月2日 13:00

**「背景」** 背景：Motional 是由现代汽车集团多数持股的自动驾驶公司。所谓“完全无人驾驶”robotaxi，是指车辆在公开道路载客时不需要车内安全员；此次服务通过 Uber 平台提供，因而其运营形态涉及自动驾驶车辆与网约车叫车入口的配合。

**「对乘客的影响」** 对拉斯维加斯的 Uber 乘客来说，现在可以通过应用呼叫没有人类安全操作员的 Motional 车辆，服务覆盖拉斯维加斯大道上的指定上车点、市中心路边以及购物、餐饮和娱乐区域等数百个目的地。实际使用时仍需遵循指定上下车点和运营区域限制，并非全城任意地点都能上下车。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://investor.uber.com/news-events/news/press-release-details/2026/Motional-Robotaxis-Now-Fully-Driverless-on-Uber-in-Las-Vegas/default.aspx">Motional Robotaxis Now Fully Driverless on Uber in Las Vegas</a></li>
<li><a href="https://www.reuters.com/technology/hyundai-backed-motional-launches-driverless-robotaxis-uber-las-vegas-2026-12-02/">Hyundai-backed Motional launches driverless robotaxis on Uber ...</a></li>

</ul>
</details>

**标签**: `#autonomous-driving`, `#robotaxis`, `#Motional`, `#Uber`, `#Hyundai`

---

<a id="item-tech-news-10"></a>
### [42 州总检察长寻求阻止 Character.AI 出售用户数据](https://techcrunch.com/2026/12/01/once-worth-over-1b-bankrupt-character-ai-is-poised-to-sell-user-data-for-10m-to-an-anonymous-bidder/) ⭐️ 7.0/10

曾估值超过 10 亿美元、现已破产的 Character.AI，其破产财产拟以 1000 万美元把用户数据出售给一位匿名竞标者，交易尚未完成。42 位州总检察长正试图阻止该交易，理由是买家将不受 Character.AI 隐私政策的约束。

rss · TechCrunch · 12月1日 21:21

**「背景」** Character.AI 的破产财产此前已推进用户数据拍卖方案，据媒体报道待售的是约 2100 万用户的私人聊天记录，其中包含 210 万未成年人的数据。该拍卖计划公布后，42 位州总检察长介入破产程序寻求阻止交易，他们的核心理由是买方不会受该聊天机器人原有隐私政策的约束。

**「用户影响」** 若这笔拟议中的 1000 万美元交易获批，超过 2100 万个美国账户（其中 210 万注册者为未成年人）的私聊记录和 IP 地址将转给匿名买家，而买家不受 Character.AI 现有隐私政策约束，这些用户将失去原政策对其数据的保护。原隐私政策无法约束买家，用户需依赖监管或司法程序阻止交易，才能避免数据被转移；42 位州检察长正以数据（尤其涉及儿童）缺乏保护为由寻求阻止交易。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/2026/11/25/state-ags-fight-character-ais-plan-to-auction-off-users-private-chats/">Character.AI’s plan to auction off users’ private chats ...</a></li>
<li><a href="https://www.yahoo.com/news/us/articles/42-states-move-block-character-181244774.html?fr=sycsrp_catchall">42 States Move to Block Character.AI’s Auction of 21 Million ...</a></li>
<li><a href="https://www.businessinsider.com/state-attorneys-want-to-stop-characterai-from-selling-private-chat-2026-11">42 State Attorneys Want to Stop Character.ai From Selling ...</a></li>
<li><a href="https://techcrunch.com/2026/11/25/state-ags-fight-character-ais-plan-to-auction-off-users-private-chats/">Character.AI’s plan to auction off users’ private chats ...</a></li>
<li><a href="https://oag.ca.gov/news/press-releases/attorney-general-bonta-opposes-asset-sale-characterai-amid-child-safety-concerns">Attorney General Bonta Opposes Asset Sale of Character.AI ...</a></li>

</ul>
</details>

**标签**: `#Character.AI`, `#AI privacy`, `#data sale`, `#bankruptcy`, `#state attorneys general`

---

<a id="item-tech-news-11"></a>
### [斯坦福团队称新互连材料越细电阻率越低](https://arstechnica.com/science/2026/12/building-nanowires-that-conduct-better-as-they-get-thinner/) ⭐️ 7.0/10

斯坦福大学电气工程师 Haotian Su 在报道中称，其团队用一种与铜行为相反的互连材料制出导线：线宽越窄，电阻率反而越低，目标是绕过芯片内部铜互连在微缩后电阻飙升的瓶颈。铜在室温下的电子平均自由程约为 40 纳米，线宽低于约 20 纳米后电阻率会明显上升，10 至 20 纳米区间尤其糟糕；Su 还称到 180 纳米节点时，铜互连延迟已经超过晶体管速度成为限制。该报道目前只给出研究者的描述，未披露材料成分、具体电阻率数据或同行评审信息，因此尚不能视为已验证的量产方案。

rss · Ars Technica · 12月2日 17:05

**「背景：材料身份与铜的物理极限」** 这项工作所用的材料是磷化铌（niobium phosphide）纳米带：斯坦福大学在 2026 年 11 月公布的成果中介绍，第一作者、电机工程研究生 Haotian Su 负责纳米带的图形化与电学探测，并参与建立了解释其电阻率随线宽变细而下降的理论框架。这一方向针对的是一个既有的物理限制——铜中电子在室温下的平均自由程约为 40 纳米，当线宽低于约 20 纳米时，电子更多与导线表面和晶界碰撞，电阻率随之陡升，因此继续缩小铜线反而会拖慢信号传输。

**「对互连工艺与设计规则的影响」** 对芯片设计者而言，约束点已经很具体：据 Haotian Su 所述，铜在厚度低于约 20 纳米时电阻率会明显上升，10–20 纳米是铜「变得非常糟」的区间，因此自 180 纳米节点起，决定电路节奏的已是布线而非晶体管本身。这意味着继续向更先进节点推进时，互连的电阻和功耗预算必须优先解决（有业界数据称布线已占芯片功耗约三分之一），但该「越细电阻率越低」的材料目前只有研究者的定性描述，缺少定量结果与同行评审，短期内不足以改变现有的铜互连工艺与设计规则。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.stanford.edu/stories/2026/11/energy-efficient-semimetals-copper-wires-computer-chips">Tiny wires could make computer chips more efficient ...</a></li>
<li><a href="https://www.eetasia.com/applied-materials-chip-wiring-breakthrough-enables-scaling-to-3nm-and-beyond/">Applied Materials &#x27; Chip Wiring Breakthrough Enables Scaling to 3nm...</a></li>

</ul>
</details>

**标签**: `#semiconductors`, `#chip interconnects`, `#materials science`, `#hardware`

---

<a id="item-tech-news-12"></a>
### [Anthropic 协助论文：MLWE 理论攻击并非实际破解](https://arstechnica.com/security/2026/12/forget-the-hyperbole-heres-what-anthropics-encryption-paper-really-means/) ⭐️ 7.0/10

借助 Anthropic AI 模型协助起草的一篇论文已经发布，但它并未给出可实际破解当今密码系统的方法。Ars Technica 指出，论文描述的只是针对 MLWE（module learning with errors）的理论性攻击，而 MLWE 是后量子密码标准 ML-KEM 和 ML-DSA 的基础。论文对最弱的 ML-KEM-512 也会产生超过 2^10400（约 10^3131）维的中间数学问题，说明其距离实际可行仍极其遥远。此前关于“加密末日”的说法来自夸张的标题和社交媒体帖子，而非论文本身。

rss · Ars Technica · 12月1日 19:17

**「背景」** MLWE 是一种后量子密码所依赖的数学问题，ML-KEM 和 ML-DSA 将其困难性作为安全基础，因此针对 MLWE 的密码分析进展会受到关注。此次争议的关键在于，理论上的算法描述与能在现实参数下运行的攻击是两回事，而论文展示的是前者。

**「影响」** 对使用 ML-KEM 或 ML-DSA 的组织而言，这篇论文不构成需要立即更换算法或调整部署的实操威胁；更直接的教训是，评估此类研究时应区分理论复杂度与可运行攻击。

**标签**: `#cryptography`, `#AI-assisted research`, `#security`, `#encryption`, `#media hype`

---

<a id="item-tech-news-13"></a>
### [阶跃 Step 5 发布：以更少 Token 换取更高智能指数](https://www.ifanr.com/1697546?utm_source=rss&amp;utm_medium=rss&amp;utm_campaign) ⭐️ 7.0/10

阶跃星辰发布新一代旗舰基座模型 Step 5，称其在 Artificial Analysis 的综合智能指数从 Preview 版的 29 分升至 40 分，同时整套评测输出 Token 总量减少约 38%、单任务加权平均输出 Token 减少 53%、API 成本降低 36%。这些是文章引用的评测与厂商数据，尚未独立验证。文章的自测显示，Step 5 在 Three.js 扑克牌任务上从 Preview 版的 71 分钟缩短到 14 分 38 秒；在广州海珠区机甲动画任务中，它输出 62,416 个 Token、调用工具 83 次、零人工干预并通过八项预设验收。模型提供低、中、高、最高四档思考强度，最低档约 22 秒、2,019 个输出 Token 生成骑自行车鹈鹕。

rss · iFanr · 12月2日 09:01

**「背景」** 阶跃在 2026 年 9 月先上线了 Step 5 Preview，此次发布的 Step 5 是同一系列基座模型的正式版本，两代之间的对比构成了本次效率提升的主要参照。当前推理模型通常靠延长思维链换取更高分数，代价是输出 Token 与 API 账单同步膨胀，阶跃因此把「Token 效率」列为 Step 5 的核心优化目标。第三方评测机构 Artificial Analysis 的智能指数是衡量这一取舍的常用标尺，其公开页面显示 Step 5 得分 40、单任务成本约 2.53 美元。

**「对开发者的影响」** 对开发者而言，最直接的变化是可按任务难度选择思考档位：文章测试中最低档已能完成简单生成，而复杂 Agent 任务能自行获取数据、调整方案并做验收，从而减少人工排错和二次修改。若 36% 的 API 成本降幅在正式服务中成立，频繁调用模型的高 Token 工作流会最先受益；但文章未给出具体定价、开放范围或第三方复现结果，采用前仍需按自身任务验证质量与账单。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://artificialanalysis.ai/models/step-5">Step 5: Intelligence, Performance &amp; Price Analysis</a></li>
<li><a href="https://artificialanalysis.ai/models/creators/stepfun">StepFun Models: Intelligence, Performance &amp; Price</a></li>

</ul>
</details>

**标签**: `#StepFun`, `#Step 5`, `#large language models`, `#inference efficiency`, `#AI benchmarks`

---

<a id="item-tech-news-14"></a>
### [腾讯拟削减至多半数英伟达预算，阿里字节加码国产芯片](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/) ⭐️ 7.0/10

据路透社报道（经 Telegram 频道转述），因美国收紧海外数据中心高端算力租用限制，腾讯、阿里巴巴和字节跳动正将部分 2027 年英伟达芯片及算力预算转向国产芯片。腾讯原计划明年投入至少 300 亿元采购英伟达芯片，现拟将至多一半预算转投国内，并加大华为和燧原科技采购；英伟达预算更高的阿里和字节也在推进类似转移，阿里增持自研平头哥，字节继续采购华为和寒武纪并加码自研。报道同时指出，受先进制程代工收紧和国内扩产限制影响，国产产能短期仍难满足需求，腾讯明年总支出预计回落，阿里也可能下调 20 吉瓦数据中心长期目标。上述内容为消息人士转述的采购计划，并非已完成的芯片交付或经独立验证的产能数据。

telegram · zaihuapd · 12月2日 05:34

**「背景」** 美国出口管制此前已促使中国云厂商集中采购合规的英伟达产品：路透 2026 年 10 月报道称，字节跳动、阿里巴巴和腾讯合计下单逾 300 万块英伟达 RTX PRO 5500，按约 1.14 万美元单价计算价值超过 350 亿美元。这一既有大额订单构成最新预算调整的背景——三家公司是在原有英伟达采购计划之上，开始把部分 2027 年预算转向国产芯片。

**「对 AI 算力采购的影响」** 对依赖腾讯云、阿里云和火山引擎的 AI 团队而言，直接后果是 2027 年新增高端加速器供给可能收紧：三家公司把部分英伟达预算转向华为、燧原、平头哥和寒武纪等国产芯片，但先进制程代工和国内扩产受限，短期产能难以补位。企业应据此按国产芯片型号重新评估训练与推理集群的交付周期和兼容性，并为腾讯总支出预计回落、阿里可能下调 20 吉瓦数据中心目标带来的扩容放缓预留替代方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bnnbloomberg.ca/business/company-news/2026/10/20/bytedance-alibaba-tencent-place-over-us35-billion-worth-of-nvidia-chip-orders-reuters-exclusive/">ByteDance , Alibaba , Tencent order Nvidia chips : Reuters</a></li>
<li><a href="https://www.globalbankingandfinance.com/exclusive-bytedance-alibaba-tencent-place-over-35-billion/">ByteDance , Alibaba , Tencent Order $35B+ Nvidia Chips Amid US ...</a></li>

</ul>
</details>

**标签**: `#AI chips`, `#China tech`, `#NVIDIA`, `#semiconductor supply chain`, `#data center procurement`

---

<a id="item-tech-news-15"></a>
### [中科院空天院完成 1 Tbps 激光通信实验](https://www.ithome.com/1/035/627.htm) ⭐️ 7.0/10

中国科学院空天信息创新研究院联合多家单位，在中国遥感卫星地面站密云站完成超高速率激光通信实验，称实现最高下行 1 Tbps，并刷新国内激光通信速率纪录。实验在较强大气湍流条件下取得小时级稳定零误码传输，传输效率保持在 95% 以上。研究团队表示，该方案可为遥感卫星和 6G 卫星网络提供 Tbps 级通信技术方案；不过该消息来自聚合帖，尚无独立验证或公开的原始论文、技术参数。

telegram · zaihuapd · 12月2日 10:40

**「背景」** 激光通信以激光作为信息载波，相比传统微波频段可提供更高的传输带宽，因此被视为遥感卫星、深空探测和卫星网络下行链路的重要技术方向；相关综述也把提升传输能力列为深空激光通信发展的核心目标。此次实验在中国遥感卫星地面站密云站开展，团队特别强调在较强大气湍流条件下仍保持小时级稳定零误码，表明验证重点之一是地面接收环节在真实大气环境中的适应能力。

**「影响」** 对遥感卫星数据回传和 6G 卫星网络研究而言，这一结果目前更适合作为地面站实验参考：公开信息未给出链路距离、调制格式、天线口径等关键参数，也未说明星地链路或业务系统验证，因此不能直接据此规划现网容量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.researching.cn/ArticlePdf/m00002/2024/61/7/0706007.pdf">深 空 激 光 通 信 研 究 进展及发展方向(特邀)</a></li>

</ul>
</details>

**标签**: `#laser communication`, `#satellite communications`, `#6G`, `#networking`, `#Chinese research`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [satmux：用地面中转与连接复用加速机上 Wi-Fi](https://www.appinn.com/satmux/) ⭐️ 5.0/10

rss · Appinn · 12月2日 06:13

**「背景」** 你看到的内容可能由第三方 AI 基于小众软件文章提炼总结而成，可能与原文真实意图存在偏差。不代表小众软件观点和立场。请&lt;a href=&quot;https://www.appinn.com/satmux/&quot; target=&quot;\_blank&quot;&gt;点击链接阅读原文&lt;/a&gt;细致比对和校验。&lt;br /&gt;&lt;br /&gt;传统航空互联网依赖距地面约 36,000 公里的地球静止轨道卫星，信号单次往返约需 600 毫秒；而打开一个网页要经历 DNS 查询、TCP 握手、TLS 握手和 HTTP 请求等多轮往返，每多一轮就多等半秒以上，因此即便带宽充足，体验也可能很差。

**「方案」** satmux 的思路是把能在陆地完成的交互尽量交给地面中转服务器，减少飞机与卫星之间的往返次数：提前建立多条采用 Google BBR 拥塞控制的 TCP 长连接供后续请求复用，避免反复握手和 TCP 慢启动；由地面服务器完成目标网站的 TLS 握手，把往返压到 1-RTT（Ground-TLS）；再用 zlib 压缩网页、JSON 和代码，减少过卫星链路的数据量。项目用纯 Python 3 编写、无第三方依赖，采用 MIT 许可。开发者在 Inmarsat GX 网络（往返约 620 毫秒）的航班上并发访问 6 个网站：总耗时从 19.13 秒降至 5.35 秒，约 3.6 倍；MDN 从 12.01 秒降至 2.30 秒，约 5.2 倍；GitHub 仓库与 Hacker News 由超时变为 4.66 秒和 2.28 秒，GitHub API 由连接重置变为 2.66 秒。使用需一台地面 Linux VPS 和一台带上飞机的电脑，并在登机前完成配置；对已用 Starlink 等低轨卫星的航班，效果可能不明显。

**「启示」** 文章的核心论点是：高延迟链路上的网页慢主要慢在往返次数而非带宽，把握手和压缩下沉到地面能明显改善体验。不过原文只是简短的项目转述，未展开测试方法与实现细节，本文作者青小蛙也认为它属于“看看就好”的项目。

**标签**: `#卫星网络加速`, `#高延迟网络`, `#TCP BBR`, `#TLS`, `#机上 Wi-Fi`

---

<a id="item-tech-blog-2"></a>
### [巡影：AI 搜片、网盘转存与虚拟 Emby](https://www.appinn.com/mediaryscout/) ⭐️ 4.0/10

rss · Appinn · 12月2日 09:22

**「背景」** 你看到的内容可能由第三方 AI 基于小众软件文章提炼总结而成，可能与原文真实意图存在偏差。不代表小众软件观点和立场。请&lt;a href=&quot;https://www.appinn.com/mediaryscout/&quot; target=&quot;\_blank&quot;&gt;点击链接阅读原文&lt;/a&gt;细致比对和校验。&lt;br /&gt;&lt;br /&gt;2022 年出现的 AList 能聚合阿里云盘、百度网盘、PikPak 等 18 款网盘并直接播放视频，其后的自托管工具「小雅」在此基础上自带资源库，靠转存网盘实现自动获取影片、自动刮削、免下载即开即看，并整合 Emby 形成海量影视库。但小雅需要装在自己电脑上，当时又没有 AI 辅助，配置相当折腾，加上网盘政策不断变化，热度已不如从前。作者因此把来自发现频道的「巡影」称作「小雅 2.0 AI 版」。

**「方案」** 巡影支持夸克、UC、115、123、光鸭、天翼六款网盘，提供 Windows、macOS 与 Docker 客户端；用户扫码登录至少一个网盘后，即可由 AI 做语义搜片，例如输入「男主每天醒来都在同一天的科幻动作片」就能得到匹配结果，背后可使用内置的免费模型池，也可自行配置大模型 API。作者介绍，Agent 还会在后台开箱查验真实视频文件与集数、剔除假片和广告文件，再规范命名并挂上外挂中文字幕，整理成 Movies/、TV/、Anime/ 标准目录树；对画质或字幕不满意时，一句话就能换源并拉黑旧源，此外还开放 REST 形式的 Agent API，供 Claude Code、Codex 等外部助手查库、找片和下发追更任务。部署上，想 7×24 运行最好放在服务器或 NAS，桌面客户端则直接运行即可；播放前需启动虚拟 Emby 服务器，目前它只支持本机使用，作者用管理员 PowerShell 执行 netsh 端口转发把 5667 映射到本机 3000 端口，并添加仅对专用网络、本地子网放行的防火墙规则，最终在 VidHub 中作为 Emby 服务器接入并播放成功。需要说明的是，原文以功能演示和操作步骤为主，并未系统验证可靠性、安全性、成本与失败场景。

**「启示」** 在作者看来，把语义搜索、自动转存与虚拟 Emby 串成一条链路，让「小雅」式的免下载自托管观影体验以 AI 版形态回归；但其长期可用性仍系于网盘政策与尚未被验证的稳定性。

**标签**: `#网盘聚合`, `#AI搜索`, `#Emby`, `#自托管`, `#影视工具`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [沃伦·巴菲特去世，享年 96 岁](https://www.cnbc.com/2026/12/01/warren-buffett-dies-at-age-96.html) ⭐️ 8.0/10

伯克希尔·哈撒韦宣布，前董事长兼首席执行官沃伦·巴菲特于周二去世，享年 96 岁，个人财富约 1600 亿美元。他已于 2025 年底卸任 CEO、2026 年 9 月卸任董事长，分别由格雷格·阿贝尔和霍华德·巴菲特接任。

rss · CNBC Finance · 12月2日 01:10

**「背景」** 巴菲特在 1960 年代投资并掌控一家濒临衰落的纺织公司伯克希尔·哈撒韦，后来把它用作收购保险、铁路和消费品牌等企业的控股平台。

**标签**: `#Warren Buffett`, `#Berkshire Hathaway`, `#Investing`, `#Philanthropy`, `#Corporate succession`

---

<a id="item-finance-news-2"></a>
### [香港政府动议二读虚拟资产服务修订条例草案 拟强制交易及托管等服务提供者发牌或注册](https://news.rthk.hk/rthk/ch/component/k2/1880081-20261202.htm) ⭐️ 8.0/10

香港政府于 12 月 2 日在立法会动议二读《2026 年虚拟资产服务法例（修订）条例草案》，建议修订《打击洗钱及恐怖分子资金筹集条例》，规定任何人在香港从事虚拟资产交易、托管、提供意见或管理业务，必须获证监会发牌或注册。财经事务及库务局局长许正宇表示，受金管局监管的银行及储值支付工具持牌人如要在港提供相关虚拟资产服务，亦须向证监会注册；证监会与金管局将分别担任持牌人及注册人的前线监管机构，并获授权视察业务处所、要求提交文件、调查不合规行为及施加纪律处分。

rss · RTHK Finance · 12月2日 09:43

**「背景」** 香港此前已把虚拟资产交易平台纳入监管，据 Lexology 的整理，在 2025 年及 2026 年初进行公众咨询后，监管范围将进一步从交易平台扩展至虚拟资产交易、托管、提供意见及管理服务。政府表示，已就各项修例建议完成两轮公众咨询，并获得广泛支持。

**「受影响范围」** 若草案获通过，现时或计划在香港提供虚拟资产交易、托管、意见或管理服务的企业，以及提供相关服务的银行和储值支付工具持牌人，将须向证监会领取牌照或注册，并分别接受证监会或金管局的前线监管。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.lexology.com/library/detail.aspx?g=190cd5e2-e7bb-4849-8f8c-16d2ab4c045c">From regulatory tolerance to licensing obligations: How... - Lexology</a></li>

</ul>
</details>

**标签**: `#虚拟资产监管`, `#香港证监会`, `#香港金管局`, `#反洗钱`, `#立法会`

---

<a id="item-finance-news-3"></a>
### [中国将限制大型人形机器人及配套技术出口](https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html) ⭐️ 7.0/10

中国商务部和海关总署宣布，计划自 12 月 29 日起对大型人形机器人及相关软件和技术实施出口许可管理，理由是相关物项可能同时用于民用和军事领域、涉及国家安全。新规覆盖带电池重量至少 80 公斤、或不带电池至少 65 公斤的足式或轮式机器人。

rss · CNBC Finance · 12月2日 13:11

**「背景」** 中国正寻求规范快速扩张的人形机器人产业；当局一年前曾警告该行业有超过 150 家企业，而美国联邦通信委员会此前也以网络安全为由限制相关进口。

**「影响」** Counterpoint Research 分析师预计，合规成本上升将促使中国人形机器人企业更谨慎地设计产品，并可能加速供应链多元化。

**标签**: `#China export controls`, `#humanoid robotics`, `#technology policy`, `#supply chain`, `#national security`

---

<a id="item-finance-news-4"></a>
### [美国批准能源基础设施开发大规模改革](https://www.ft.com/content/400d40d1-96b3-442f-ba86-6247f678110e?syn-25a6b1a6=1) ⭐️ 7.0/10

美国批准了对能源基础设施建设的一次大规模改革。据英国《金融时报》报道，这项被其称为“里程碑式”的改革可能释放数十亿美元投资，但因削弱环境保护而让环保团体产生分歧；报道未提供具体投资规模、涉及机构或实施时间表。

rss · FT Markets · 12月1日 23:15

**「背景」** 这项立法经历多年推动，旨在改革繁琐的联邦能源项目审批程序；众议院于 2026 年 12 月 1 日通过法案并送交总统特朗普。哥伦比亚大学全球能源政策中心主任 Jason Bordoff 称，这是美国数十年来最全面的审批法改革，而环保团体对保护力度可能被削弱存在分歧。

**「受影响范围」** 据 Roll Call 报道，这项改革涉及输电线路、风电和太阳能电站、硬岩采矿及石油钻探的联邦许可流程；若实施，相关项目开发商的建设审批等待时间可能缩短，而项目附近社区则面临环保审查被削弱的争议。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ft.com/content/400d40d1-96b3-442f-ba86-6247f678110e?syn-25a6b1a6=1">US approves sweeping overhaul of energy infrastructure ...</a></li>
<li><a href="https://hotair.com/tree-hugging-sister/2026/12/01/the-house-has-passed-the-permitting-bill-n3821514">The House Has Passed the Permitting Bill – HotAir</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-01/house-passes-landmark-permitting-overhaul-sending-bill-to-trump">House Passes Landmark Permitting Overhaul , Sending... - Bloomberg</a></li>
<li><a href="https://rollcall.com/2026/11/19/sweeping-permitting-overhaul-passes-senate-on-to-house">Sweeping permitting overhaul passes Senate, on to House</a></li>
<li><a href="https://www.technologyreview.com/2026/11/05/1148062/permitting-reform/">A new bill could change how the US builds energy infrastructure</a></li>

</ul>
</details>

**标签**: `#US energy policy`, `#infrastructure permitting`, `#environmental regulation`, `#energy investment`

---

<a id="item-finance-news-5"></a>
### [八达通网络攻击致约 60 万项「转数快」收款人资料被存取](https://news.rthk.hk/rthk/ch/component/k2/1880095-20261202.htm) ⭐️ 7.0/10

八达通卡公司表示，上月 27 日遭受网络攻击期间，第三方未经授权存取约 60 万项经八达通连接「转数快」的收款人资料，以及约 700 名个人八达通申请人的身份证明文件副本；公司称事件不涉及银行户口号码、信用卡资料、登入凭证、密码或资金转移，暂未发现客户蒙受财务损失。

rss · RTHK Finance · 12月2日 12:07

**「背景」** 「转数快」是连接香港银行户口与储值支付工具的即时转帐系统；八达通透过它处理跨平台转帐，因此这次被存取的收款人资料会同时涉及银行或储值支付工具营运商名称。八达通称，未经授权存取发生在 11 月 27 日网络攻击期间，12 月 2 日公布的是调查进展。

**「影响」** 部分客户以手机号码从八达通银包转帐至银行户口可能短暂受影响，八达通称他们可改用银行户口号码转帐。

**标签**: `#八达通`, `#网络安全`, `#资料外泄`, `#转数快`, `#支付系统`

---

<a id="item-finance-news-6"></a>
### [美国 2026 年人口或现 1790 年以来首次年度下降](https://finance.yahoo.com/economy/articles/us-population-poised-historic-decline-110000703.html) ⭐️ 7.0/10

美国企业研究所和布鲁金斯学会预计，受特朗普政府收紧移民政策影响，美国总人口 2026 年可能减少，成为 1790 年有统计以来首次年度下降。两家智库估计，全年移民净流出 61.5 万人，超过同期人口自然增量。

telegram · zaihuapd · 12月2日 11:59

**「背景」** 美国人口自 1790 年有统计以来从未出现年度下降；人口普查局 2023 年曾预计要到 2081 年才转降，而当前预测认为，收紧移民政策使净移民转为流出，从而把这一转折提前。

**「影响」** 与每年净流入约 100 万人的基准相比，这两家智库估计，移民减少可能使 2026 年美国 GDP 增速降低 0.16 至 0.21 个百分点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.straitstimes.com/world/united-states/us-population-poised-for-historic-decline-under-trumps-immigration-crackdown">US population set to shrink under Trump immigration crackdown</a></li>
<li><a href="https://www.independent.co.uk/news/world/americas/us-politics/us-population-shrinking-trump-immigration-b3095003.html">US population to shrink for first time in history due... | The Independent</a></li>

</ul>
</details>

**标签**: `#U.S. population`, `#immigration policy`, `#GDP outlook`, `#demographics`, `#macroeconomy`

---