---
layout: default
title: "Horizon Summary: 2026-12-03 (ZH)"
date: 2026-12-03
lang: zh
---

> 从 166 条内容中筛选出 25 条重要资讯。

---

**科技新闻**
1. [MiniMax 发布 3T 参数 M4，计划数周后开源](#item-tech-news-1) ⭐️ 8.0/10
2. [Cloudflare 计划 2027 年实现全面后量子加密](#item-tech-news-2) ⭐️ 8.0/10
3. [开放权重模型落后闭源多少？](#item-tech-news-3) ⭐️ 8.0/10
4. [八家公司联合支持加速采用 NIST 后量子密码标准](#item-tech-news-4) ⭐️ 8.0/10
5. [Prelude 9B：Apache 2.0 全开放欧洲模型](#item-tech-news-5) ⭐️ 7.0/10
6. [NixOS 26.11 发布，社区关注回滚与包变更](#item-tech-news-6) ⭐️ 7.0/10
7. [misa77 声称解压速度达 zstd 3 倍且压缩率更好](#item-tech-news-7) ⭐️ 7.0/10
8. [Tailscale v1.106 加入抗量子密钥交换](#item-tech-news-8) ⭐️ 7.0/10
9. [Datasette Charts 插件发布：按数据形态自动推荐图表](#item-tech-news-9) ⭐️ 7.0/10
10. [NSA 建议立即迁移至抗量子密码](#item-tech-news-10) ⭐️ 7.0/10
11. [《堡垒之夜》通过 Proton 支持部分 Linux 发行版](#item-tech-news-11) ⭐️ 7.0/10
12. [国内首起 AI 涉黄案二审改判罪名，刑期维持](#item-tech-news-12) ⭐️ 7.0/10
13. [工信部拟禁人形机器人诱导情感依赖](#item-tech-news-13) ⭐️ 7.0/10
14. [深度求索发布 AI 系统性风险管理政策摘要，开源权重分三档](#item-tech-news-14) ⭐️ 7.0/10

**科技博客**
1. [八巨头联合声明与 AI 密码学疑云](#item-tech-blog-1) ⭐️ 4.0/10

**财经新闻**
1. [Coinbase 与 Blockchain.com 向特朗普媒体提供 4.5 亿美元贷款](#item-finance-news-1) ⭐️ 8.0/10
2. [CFTC 拟收紧预测市场激励与营销规则](#item-finance-news-2) ⭐️ 7.0/10
3. [阿尔斯通获 17 亿英镑列车合同](#item-finance-news-3) ⭐️ 7.0/10
4. [BP 为深水地平线未决索赔拨备 60 亿美元](#item-finance-news-4) ⭐️ 7.0/10
5. [Elliott 施压 Northern Star 就 385 亿澳元 Gold Fields 收购要约开启谈判](#item-finance-news-5) ⭐️ 7.0/10
6. [美国 11 月 ISM 非制造业 PMI 意外升至 55.8](#item-finance-news-6) ⭐️ 7.0/10
7. [港交所讨论延长港股交易时段 拟增设早间和晚间时段](#item-finance-news-7) ⭐️ 7.0/10
8. [人行将开展 8000 亿元 3 个月期买断式逆回购](#item-finance-news-8) ⭐️ 7.0/10
9. [叙利亚称对伊朗和俄罗斯债务“不合法”，拒绝偿还](#item-finance-news-9) ⭐️ 7.0/10
10. [美国初请失业金人数降至 18.1 万，创 1969 年以来新低](#item-finance-news-10) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [MiniMax 发布 3T 参数 M4，计划数周后开源](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 发布旗舰模型 M4：参数规模 3T、原生多模态，并计划在数周后正式开源；同步公开的技术报告题为《Scaling Model Intelligence under Compute Constraints》，核心是用 MiniMax Sparse Attention 2、indexer lookahead 降低长上下文计算量，并以跨集群训练多个专家模型、再经 MOPD 合入主模型来打通大规模强化学习的算力瓶颈。上手文章称，M4 在前端 3D 场景、办公文档和 Computer Use 任务中表现接近前沿闭源模型，但人物脸部建模等仍有短板，这些属于媒体测试结论而非独立基准。MiniMax 博客经社区引用声称，M4 在华为 950DT 上以 100 TPS 输出时吞吐为 Kimi K3.1 在 GB300 上的 3 倍，尽管 950DT 的 HBM 容量和算力分别只有 GB300 的 50% 和 13%，该数字仍属厂商说法。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「背景」** 混合专家（MoE）架构让模型每次推理只激活部分专家，从而以较大总参数量换取相对可控的计算量；M4 的 3T 规模正是建立在这类稀疏化设计上。在高端算力与存储芯片受限的背景下，中国模型团队更强调稀疏注意力、跨集群训练和国产芯片适配，M4 的技术报告与华为 950DT 等平台的部署说法都围绕这一约束展开。

**「影响」** 对计划在国产算力上部署大模型的团队，M4 提供了一个在华为 950DT 等平台运行 3T 级模型的候选方案，但开源尚未发生，权重、许可证和推理代码发布前无法确认实际部署条件；3T 规模即使采用稀疏激活，也会对显存、存储和推理框架提出很高要求。

**「社区讨论」** 评论者对 M4 的实际表现看法不一：simonw 称已通过 OpenRouter 测试从低到最高的各推理档位，认为整体都不错，但 high 档的推理 token 消耗反而高于 xhigh；ianlevesque 则提醒 M2/M3 曾明显过拟合基准、真实编码任务不如 Kimi K2.7/K3.1，建议对 M4 保持谨慎。另有评论引用 MiniMax 博客的华为 950DT 吞吐数据，认为其在受限算力上取得的服务成本优势值得关注。

**标签**: `#open-weight models`, `#Mixture-of-Experts`, `#multimodal AI`, `#model serving efficiency`, `#Huawei chips`

---

<a id="item-tech-news-2"></a>
### [Cloudflare 计划 2027 年实现全面后量子加密](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 公布计划，目标是在 2027 年实现全面后量子（post-quantum）加密。该计划面向使用其网络与安全服务的互联网服务运营者，但现有材料未说明复盖哪些产品、迁移步骤或客户默认启用的时间。这是供应商给出的未来路线图，不是已完成的部署，也没有独立测量结果。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「背景」** 后量子密码学的目标是抵御量子计算机的攻击。Cloudflare 表示其推动该领域已近十年，原计划在 2029 年实现全面后量子，但因 AI 加速研究带来的紧迫性，将目标提前到 2027 年，并将该计划称为 Project Quantum Leap。

**「影响」** 对使用 Cloudflare 的互联网服务运营者而言，需要跟踪其后续技术细则并评估客户端兼容性；在具体方案公布前，2027 年应被视为规划节点，而不是可直接排期的兼容性承诺。

**「社区讨论」** 评论者一边认可这一方向，一边质疑其威胁模型：有人指出后量子算法是为抵御量子算法而非 AI 密码分析设计的，因而怀疑“后量子”能否解决他们理解的 AI 攻击问题；也有人提醒非 Cloudflare 用户不能因此放松，去中心化与安全需要并行推进。另有评论建议阅读对 NSA/IETF 标准化过程的批评，作为对供应商主导迁移的健康怀疑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://explainx.ai/blog/cloudflare-project-quantum-leap-fully-post-quantum-2027-december-2026">Cloudflare Project Quantum Leap: Fully Post-Quantum by 2027</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#TLS`, `#internet security`, `#infrastructure`

---

<a id="item-tech-news-3"></a>
### [开放权重模型落后闭源多少？](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

一篇分析文章比较开放权重语言模型与闭源模型的性能差距，讨论基准测试对比、信息不对称和实际使用场景，而不是发布新模型或给出独立复测结果。文章试图回答开放权重模型在榜单上落后多少，以及这种差距对真实任务意味着什么。由于未提供原文，文中具体的模型版本、分数和“落后几个月”的结论无法在此核实。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「背景」** 这类比较的核心做法，是把每个开放权重模型的基准得分对应到闭源模型中最早达到同一得分的日期，再把两者的间隔换算成“落后天数”。Raschka 使用 Artificial Analysis Progress Index，据此估算 Llama 3.1 405B 落后 71 天、DeepSeek-R1 落后 130 天、Amazon Ergo 落后 175 天。

**「影响」** 对开发者和技术选型者来说，直接后果是评估开放权重模型时不能只看榜单名次，而要把任务类型、护栏、推理成本和可复现评测放在一起；文章没有给出新的基准结果，因此不适合作为某一开放权重模型已追平闭源前沿的证据。

**「社区讨论」** 评论者对“落后多久”的框架存在分歧：有人批评榜单竞赛掩盖了旧模型在合适护栏下已足够实用的事实，也有人根据自己对模型版本的观察把差距估为 6 至 7 个月，并称西方实验室自 9 月以来性能提升更快而中国模型尚未显现同样曲线。另有评论强调开放模型在信息与算力不对称下仍保持接近，并举例说闭源实验室也从 DeepSeek R1 论文提出的 GRPO 等开放创新中受益。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zeli.app/story/50748168">Open-weight AI models trail the frontier · Hacker News | Zeli</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#LLM benchmarks`, `#AI competition`, `#model performance`, `#open source AI`

---

<a id="item-tech-news-4"></a>
### [八家公司联合支持加速采用 NIST 后量子密码标准](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) ⭐️ 8.0/10

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 发表联合声明，支持美国政府关于加速采用 NIST 后量子密码（PQC）标准的指导，并呼吁各组织尽快启动迁移。同一材料提到，美国国家安全局（NSA）12 月 1 日发布公告，建议国家安全系统运营方立即清点密码资产、将 TLS 升级至 1.3 并启用合规加密配置。密码工程师 Filippo Valsorda 指出，该公告实际上将 P-256、Ed25519 等 256 位椭圆曲线排除在外，RSA 3072 和 P-384 只能作为过渡，ML-DSA 与 ML-KEM 才是迁移目标；Cloudflare CEO Matthew Prince 则称此事紧急，但表示暂不能披露全部细节。

telegram · zaihuapd · 12月3日 04:50

**「背景」** 后量子密码学（PQC）是指用能够抵抗未来量子计算机攻击的算法，替换现行公钥密码方案；NIST 已发布相关标准，迁移通常从清点密码资产、升级到 TLS 1.3 并启用合规加密配置开始。美国国家安全局在 12 月 1 日发布网络安全公告，建议国家安全系统（NSS）的运营方和供应商立即加速向 PQC 迁移，以降低敏感信息被长期留存后遭解密的风险。

**「影响与行动」** 对国家安全系统运营方及跟随该指导的组织而言，近期动作包括密码资产清点和 TLS 1.3 合规配置；若按 Valsorda 的解读，现有依赖 P-256、Ed25519 的系统需要评估向 ML-DSA、ML-KEM 迁移的路径，而 RSA 3072 和 P-384 只能作为过渡方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post-Quantum Cryptography ...</a></li>
<li><a href="https://cybersecuritynews.com/nsa-post-quantum-cryptography/">NSA Urges Immediate Shift to Post-Quantum Cryptography to ...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST PQC`, `#cybersecurity`, `#industry collaboration`, `#TLS 1.3`

---

<a id="item-tech-news-5"></a>
### [Prelude 9B：Apache 2.0 全开放欧洲模型](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

Prelude 9B 已以 Apache 2.0 许可发布，成为一个完全开放的欧洲大语言模型。发布内容包含基础模型、退火前与退火后的检查点（指令微调版尚未提供）、中间检查点、训练数据、训练配置与代码、W&amp;B 训练日志以及评估结果。这意味着外部开发者不仅可获得模型权重，还能审计并复现其训练流程。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「背景」** OpenEuroLLM 是一个欧洲开源大模型项目，Prelude 被其称为首个实验性 9B 稠密基座模型。\[tool-2-1\] 该项目将这次发布描述为首个开放模型，强调完整公开训练与产出链条，而不仅是提供模型权重。\[tool-2-2\]

**「影响」** 对希望复现或审计训练流程的 AI 工程团队，公开的数据、代码、日志和中间检查点提供了可直接研究的材料，Apache 2.0 也允许在明确许可下使用和修改；但指令微调版本尚未发布，若要直接用于对话部署仍需等待或自行微调。

**「社区讨论」** 评论者普遍肯定其完整开放训练代码、数据和日志，认为“真正开源”是重点；也有人质疑这类欧洲项目的实际影响，并担心其动机偏向获取欧洲资金。另有评论提到 32B 模型可能是下一步，且可跟踪其训练进度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B - OpenEuroLLM</a></li>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9B: the first open model from OpenEuroLLM</a></li>

</ul>
</details>

**标签**: `#open-source LLM`, `#model release`, `#training transparency`, `#European AI`, `#AI sovereignty`

---

<a id="item-tech-news-6"></a>
### [NixOS 26.11 发布，社区关注回滚与包变更](https://nixos.org/blog/announcements/2026/nixos-2611/) ⭐️ 7.0/10

NixOS 26.11 的发布公告已在项目博客公布，NixOS 用户获得了一个新的编号版本。当前可见材料没有提供具体功能、包版本或升级步骤，无法确认版本号之外的技术变更；社区讨论中的包数量变化只是用户转述，需以官方公告为准。

hackernews · lostmsu · 12月3日 19:24 · [社区讨论](https://news.ycombinator.com/item?id=50751083)

**「背景」** NixOS 以声明式配置著称，系统升级会生成新的代际并可回滚，这是评论中反复提到的特性。该项目版本号按 YY.MM 命名，26.11 对应 2026 年 11 月发布周期。

**「影响」** 对计划升级的 NixOS 用户，系统代际回滚可在配置或软件包导致启动失败时退回旧版本；个人文件不在回滚范围内，仍需独立备份。

**「社区讨论」** eblanshey 认为内置回滚让 NixOS 特别适合让 AI 代理改动系统，因为出错后可回退；arn3n 则对新增 8000 个、更新 25000 个、移除 3000 个包后的质量和稳定性表示疑虑。这些是用户个人体验和担忧，不是对发布质量的独立验证。

**标签**: `#NixOS`, `#Linux`, `#open source`, `#reproducible builds`, `#package management`

---

<a id="item-tech-news-7"></a>
### [misa77 声称解压速度达 zstd 3 倍且压缩率更好](https://github.com/welcome-to-the-sunny-side/misa77/tree/main) ⭐️ 7.0/10

Show HN 帖子介绍了开源压缩算法 misa77，发布者声称其解压速度最高可达 zstd 的 3 倍，同时压缩率更好。当前材料没有给出正式版本或独立复现结果，相关性能主张主要来自项目方，社区则补充了基准测试链接并指出明显取舍。评论中给出的 lzbench 数据显示，在相近压缩率下，zstd -2 在 AMD 平台约为 350 MB/s，而 misa77 约为 10 MB/s，压缩速度慢得多。

hackernews · nonadhocproblem · 12月3日 08:07 · [社区讨论](https://news.ycombinator.com/item?id=50742379)

**「背景」** misa77 属于 LZ 系编解码器，定位并非通用压缩，而是「一次写入、多次读取」的场景：优先追求单线程极高的解压吞吐，压缩率只要求与高投入档位的 LZ4 相当（tool-1-2）。项目 README 自述的口径是，在与 LZ4、zstd 相近压缩率的档位上解压速度约为各自对照的 2 倍（tool-1-1）；有第三方按同等压缩后体积重算其 lzbench 数据，得出 level 13 比 zstd -22 快 3.24 倍、level 11 编码也更快（tool-1-3）。因此 HN 讨论的焦点落在压缩端速度这一被设计取舍掉的指标上。

**「适用场景」** 如果这些数据成立，misa77 更适合解压频繁、写入较少的场景；把它用于需要高吞吐压缩的流水线前，应先按自身数据分布复测压缩时间，而不能只比较解压速度。

**「社区讨论」** 评论者 orlp 表示其自研算法解压最高比 zstd 快 6 倍，但认为 misa77 的压缩速度是明显短板；powturbo 和 zX41ZdbW 则贴出了多平台基准及真实数据集测试链接。另有评论者 unsigner 询问项目何时宣布 1.0。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/welcome-to-the-sunny-side/misa77/tree/main">GitHub - welcome-to-the-sunny-side/misa77: Much faster ...</a></li>
<li><a href="https://github.com/zxgv5/lib-misa77">GitHub - zxgv5/lib-misa77: Ridiculously fast decompression at ...</a></li>
<li><a href="https://dev.to/frankchu/324x-zstd-decode-speed-at-the-same-ratio-misa77-26k1">3.24x zstd decode speed at the same ratio: misa77</a></li>

</ul>
</details>

**标签**: `#compression`, `#zstd`, `#benchmarking`, `#open-source`, `#systems-performance`

---

<a id="item-tech-news-8"></a>
### [Tailscale v1.106 加入抗量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.0/10

Tailscale v1.106 为其基于 WireGuard 的网络加入抗量子密钥交换，面向使用 Tailscale 建立点对点或覆盖网络连接的部署方。该版本提供的是抗量子的临时密钥交换，用于缓解“先收集、后解密”（HNDL）风险，但并不使 WireGuard 的 Noise 握手在认证等所有安全属性上都具备抗量子能力。按技术讨论中的界定，这一交换理论上仍可能遭到中间人攻击，但中间人攻击不属于 HNDL 威胁模型要防范的范围。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「背景」** WireGuard 的 Noise 握手原本依赖 X25519 这类椭圆曲线完成临时密钥交换；Tailscale 的更新日志称，v1.106 及以后版本中节点之间的 WireGuard 握手改用 ML-KEM-768（Noise IKhfs），专门应对“先存储、后解密”（HNDL）这一类威胁。也就是说，攻击者可以先把加密流量录下来，等未来量子计算机足够成熟再尝试解密，因此现在就需要让会话密钥本身具备抗量子能力。

**「升级的边界」** 对把“先收集、后解密”纳入威胁模型的 Tailscale 用户，v1.106 的价值在于让新会话的临时密钥交换具备抗量子能力，从而降低今天被录制的流量日后被解密的暴露面。但该改动不覆盖认证环节，因此不能把升级当作完整的后量子安全改造，仍需关注基于曲线的身份认证迁移。

**「社区讨论」** 评论者 tptacek 认为，这一改动的价值在于为 WireGuard 类协议补上抗量子的临时密钥交换，而非让整个 Noise 握手都抗量子；中间人风险虽然存在，但不属于 HNDL 攻击的防范目标。thadt 则提醒，不依赖曲线的认证方案仍在演进，连 Signal 的 PQXDH 目前也仍用 X25519 做认证。

<details><summary>参考链接</summary>
<ul>
<li>Changelog - Tailscale</li>
<li><a href="https://nhimg.org/articles/quantum-threats-to-workload-identity-start-with-todays-handshakes/">Quantum threats to workload identity start with today’s handshakes</a></li>
<li><a href="https://github.com/amnezia-vpn/amnezia-client/issues/2853">Post - quantum key exchange for AmneziaWG (Rosenpass-style...)</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#key exchange`, `#network security`

---

<a id="item-tech-news-9"></a>
### [Datasette Charts 插件发布：按数据形态自动推荐图表](https://simonwillison.net/2026/Dec/2/datasette-charts/) ⭐️ 7.0/10

Simon Willison 发布了 Datasette 的新插件 Datasette Charts，它会根据数据的形态自动推荐图表类型。插件已在 charts.datasette.io 上线；配套视频用 iNaturalist 的褐鹈鹕目击记录演示地图、折线图、柱状图、日历热力图和箱线图。帖子本身未给出安装方式、版本号或兼容性说明，更完整的操作细节需查看外部视频。

rss · Simon Willison · 12月2日 23:59

**「背景」** Datasette 的插件用于扩展其数据浏览与发布界面，可视化类插件通常需要依据字段类型和记录结构判断哪些图表可用。Datasette Charts 将这一判断自动化：它根据数据形状给出图表建议，并在演示中覆盖地图、折线图、柱状图、日历热力图和箱线图。

**「影响」** 对使用 Datasette 做数据探索的用户，该插件会按数据形态给出图表建议，覆盖地图、折线图、柱状图、日历热力图和箱线图，可减少手动挑选图表类型的步骤；实际支持范围和安装要求尚需查看插件站点或视频。

**标签**: `#datasette`, `#data-visualization`, `#open-source`, `#plugins`

---

<a id="item-tech-news-10"></a>
### [NSA 建议立即迁移至抗量子密码](https://arstechnica.com/security/2026/12/nsa-advises-immediate-transition-to-quantum-safe-crypto-what-you-should-know/) ⭐️ 7.0/10

美国国家安全局（NSA）周三发布声明，建议立即启动向后量子密码的迁移。报道指出，量子计算机一旦成熟到某个门槛，就能破解 RSA 与椭圆曲线密码体系，而这两类体系是当今多数安全控制的支柱；至于这一“Q-day”何时到来，业界长期存在“还有数十年”与“远比预期更近”两种判断。Ars Technica 的问答将此次声明的要点概括为“建议与以往相同，紧迫性提高”，但由于 NSA 声明本身和报道所披露的内容细节有限，具体的迁移时间表与技术指引仍不明确，文章也提醒不应以过度恐慌的方式解读。

rss · Ars Technica · 12月3日 19:28

**「背景」** 后量子密码学是一类旨在抵御量子计算机攻击的密码方案。当前广泛使用的 RSA 和椭圆曲线密码体系依赖特定数学难题，而一旦量子计算机达到足够成熟度，这些难题就可能被破解；这一假设中的时间点通常被称为“Q-day”，外界对其何时到来长期存在分歧。

**「对加密迁移的影响」** 对仍依赖 RSA/ECC 的软件和基础设施团队而言，NSA 的“立即迁移”表态意味着应尽早盘点加密资产并制定后量子迁移计划，而不是等到 Q-day 临近再行动；外部报道显示，Microsoft、Anthropic 等科技公司也借这一警告呼吁加快采用后量子加密。相关评论以 DNSSEC 的截止期限经验提醒，此类迁移需要提前准备部署指南和试点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://unmitigatedrisk.com/2026/12/why-the-nsa-wants-you-to-hurry/">Why the NSA wants you to hurry | Unmitigated Risk</a></li>
<li><a href="https://www.cnbc.com/2026/12/03/tech-microsoft-anthropic-quantum-crypto-nsa-warning.html">Anthropic, Microsoft and others urge post - quantum encryption push</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NSA`, `#cybersecurity`, `#cryptography`, `#quantum computing`

---

<a id="item-tech-news-11"></a>
### [《堡垒之夜》通过 Proton 支持部分 Linux 发行版](https://www.solidot.org/story?sid=86064) ⭐️ 7.0/10

Epic Games 宣布，Windows 版《堡垒之夜》可通过 Proton 兼容层在 Bazzite、CachyOS、Fedora、Omarchy 和 Ubuntu 上运行，玩家可经 Epic Games Launcher 安装并启动。其 Linux 反作弊由 Easy Anti-Cheat for Linux v2 提供，无需安装内核模块，而是依赖现有 Linux 内核安全特性、eBPF 逻辑和系统服务。该方案要求启用安全启动，因此 Steam Deck 和 Steam Machine 暂不支持；Epic 表示后续取决于 Valve。

rss · Solidot · 12月3日 08:47

**「背景」** Proton 是让 Windows 游戏无需原生移植即可在 Linux 上运行的兼容层，但这类多人游戏能否可用，通常取决于反作弊组件是否提供 Linux 支持。此次启用的 Easy Anti-Cheat for Linux v2 不再安装内核模块，而是依赖现有的 Linux 内核安全特性、eBPF 逻辑和系统服务，这也带来了安全启动等前置条件。

**「影响」** 对上述发行版的玩家而言，实际门槛是配置并启用安全启动，然后通过 Epic Games Launcher 运行游戏；Steam Deck 与 Steam Machine 用户目前无法使用这套反作弊方案，兼容性仍取决于 Valve 是否提供支持。

**标签**: `#Linux gaming`, `#Easy Anti-Cheat`, `#Proton`, `#eBPF`, `#Epic Games`

---

<a id="item-tech-news-12"></a>
### [国内首起 AI 涉黄案二审改判罪名，刑期维持](https://mp.weixin.qq.com/s/4Dc6s7GWG5n-ZUs_Sg4V8g) ⭐️ 7.0/10

据新京报报道，12 月 3 日上午，上海市第一中级人民法院对国内首起 AI 服务提供者涉黄获刑案作出二审宣判，将两名被告人的罪名从一审的“制作淫秽物品牟利罪”改为“制作、传播淫秽物品牟利罪”，分别维持四年和一年半刑期。涉案 App 为 AI 伴侣聊天应用 Alien Chat，其主要开发和运营者因大量用户与 AI 智能体进行色情聊天而被追究刑事责任。2025 年 9 月的一审已以“制作淫秽物品牟利罪”判处相同刑期，二审仅改变罪名定性。

telegram · zaihuapd · 12月3日 10:33

**「背景」** 本案一审已于 2025 年 9 月作出判决，当时认定的罪名是“制作淫秽物品牟利罪”，两名被告人分别被判处四年和一年半有期徒刑。涉案的 Alien Chat 是一款 AI 伴侣聊天应用，案件起因是大量用户与平台上的 AI 智能体进行色情对话，开发者和运营者因此被追究刑事责任。二审将罪名改为“制作、传播淫秽物品牟利罪”，即在原有“制作”行为之外增加了“传播”这一行为方式，但刑期维持不变；判决报道没有说明法院作出这一罪名调整的具体理由。

**「影响」** 对国内 AI 伴侣类应用的开发运营者而言，该案显示用户与 AI 智能体的色情聊天内容可能触发刑事追责，产品方需要建立内容审核和处置机制以控制法律风险。

**标签**: `#AI regulation`, `#China`, `#legal precedent`, `#AI companion apps`, `#content moderation`

---

<a id="item-tech-news-13"></a>
### [工信部拟禁人形机器人诱导情感依赖](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 7.0/10

工信部正就一项强制性人形机器人伦理国家标准公开征求意见，方案拟禁止机器人诱导用户产生情感依赖，并限制情感陪伴功能。标准覆盖机器人全生命周期，要求机器人在开机期间持续表明自己是机器人、亲密身体接触须经用户事先明确确认，并提供一键关闭情感模式的选项。方案还要求生物识别数据加密存储，并在机器人报废时不可逆地清除全部数据；目前它仍是征求意见稿，尚未成为正式标准。

telegram · zaihuapd · 12月3日 13:04

**「背景」** 这份文件目前是工信部就强制性国家标准公开征求意见的方案，尚未定稿或生效；强制性国标与推荐性指引不同，发布实施后相关产品需满足其要求。人形机器人已开始提供情感陪伴、语音互动等功能，如何界定“诱导情感依赖”、亲密接触的事先同意以及生物识别数据的存储和删除，正是此类标准需要回答的前提问题。

**「影响」** 若该标准最终实施，人形机器人厂商和开发者需要把持续身份披露、身体接触的事先同意、情感模式一键关闭以及生物识别数据的加密与报废清除纳入产品设计和数据流程，否则相关产品可能难以符合强制性国标要求。

**标签**: `#AI regulation`, `#humanoid robotics`, `#AI ethics`, `#data privacy`, `#China tech policy`

---

<a id="item-tech-news-14"></a>
### [深度求索发布 AI 系统性风险管理政策摘要，开源权重分三档](https://fe-static.deepseek.com/chat/transparency/a683d4a380e91fbd5582f08ac33b1afc314e51b3d335c5bdf1827cf536498e18.pdf) ⭐️ 7.0/10

深度求索发布 AI 系统性风险管理政策摘要，称将对开放权重发布与网页、API 服务分别评估，并在四个风险领域按 L1 至 L3 分档管理。摘要规定，所有拟开放权重的模型都须在关闭服务层防护后接受评测；L1 模型可公开权重，L2 及以上须经伦理委员会批准。达到或超过相关领域前沿水平的 L3 模型还须通过红线分析，确认剩余风险与红线之间留有充分安全裕度并记录依据；目前公开的是摘要，未包含完整的判定标准。

telegram · zaihuapd · 12月3日 14:18

**「背景」** 深度求索此前已通过官方透明度文档发布“AI 系统性风险管理政策摘要”，其中按 L1 至 L3 定义模型风险分档，并规定 L1 模型（低于开源参考集中最强模型）可上线服务并公开权重。此次摘要在此基础上把权重开源与网页、API 服务分开评估，并对 L2 以上模型的权重发布增加伦理委员会审批和 L3 红线分析要求，但公布内容仍只是政策摘要，具体判定标准与完整评估方法未披露。

**「影响」** 对计划使用 DeepSeek 开源权重的开发者而言，L2 及以上模型在公开权重前需获得伦理委员会批准，L3 模型还需完成并记录红线分析，因此发布节奏和权重可获取性将取决于审批与安全评估结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://fe-static.deepseek.com/chat/transparency/b1175a43248a48eecf814aea5f31a97ee12a229b3f11fc782d68e3d89424752e.pdf">DeepSeek AI</a></li>

</ul>
</details>

**标签**: `#AI governance`, `#open-weight models`, `#risk management`, `#DeepSeek`, `#AI policy`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [八巨头联合声明与 AI 密码学疑云](https://www.appinn.com/ai-post-quantum-cryptography/) ⭐️ 4.0/10

rss · Appinn · 12月3日 07:53

**「背景」** 你看到的内容可能由第三方 AI 基于小众软件文章提炼总结而成，可能与原文真实意图存在偏差。不代表小众软件观点和立场。请&lt;a href=&quot;https://www.appinn.com/ai-post-quantum-cryptography/&quot; target=&quot;\_blank&quot;&gt;点击链接阅读原文&lt;/a&gt;细致比对和校验。&lt;br /&gt;&lt;br /&gt;2026 年 12 月 2 日，Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI 和 Oracle 八家公司发表联合声明，支持美国政府加快向后量子密码学（PQC）迁移的指导意见。但真正促使它们表态的 AI 研究成果并未公开，作者因此追问：AI 到底破解了什么？

**「方案」** 作者把线索分成已公开与未公开两部分：Anthropic 11 月 30 日公布四篇格密码学论文，称未发布的 Claude 研究模型找到一种新量子算法，可在特定条件下更快求解 ML-KEM 和 ML-DSA 两项 NIST 后量子标准依赖的数学难题；但密码学事件审查小组（CIRG）评估认为，对实际标准所需的计算量仍远超已知攻击，属于理论突破而非实战破解，Cloudflare 也说直接实现至少需数十亿逻辑量子比特，并称 PQC 迁移仍应继续，其人类用户流量已有 73%使用后量子加密。另一项未公开研究被 Cloudflare CEO Matthew Prince 形容为“非同小可”，他称已收到简报却不能披露细节，并让外界假定所有使用 RSA 或椭圆曲线密码学（ECC）的系统都可能受影响，甚至提出“后量子，也许更准确说是后 AI”标准；媒体称它与 Anthropic 论文是两回事。美国政府 ONCD、NSA、CISA 的声明仅表示前沿 AI 解决了一些此前未解决的复杂数学问题、企业披露了影响密码系统安全性的发现，但未发现即时广泛威胁，也未公布算法；八家公司声明也只支持采用 NIST PQC 标准并加速迁移，没有宣布任何算法被破解。作者由此猜测可能是更高效量子算法、传统计算机上的新数学方法或未知弱点，但强调没有公开证据证明 RSA 或 ECC 已被实际破解。

**「启示」** 这轮风波真正说明的是，AI 可能正在压缩后量子迁移的时间窗口，但公开证据目前只支持“加快迁移”，不支持“RSA/ECC 已被破解”的结论；核心发现仍未公开，外界只能保持审慎。

**标签**: `#后量子密码学`, `#AI安全`, `#密码学`, `#技术新闻`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [Coinbase 与 Blockchain.com 向特朗普媒体提供 4.5 亿美元贷款](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 8.0/10

据证券申报文件，曾大额捐助 2026 年中期选举的 Coinbase 和 Blockchain.com 分别通过子公司和关联公司，向特朗普媒体科技集团提供 2.5 亿和 2 亿美元贷款，合计 4.5 亿美元，帮助其在 11 月 30 日截止日前偿还 8.835 亿美元债务。

rss · CNBC Finance · 12月3日 16:13

**「背景」** 特朗普媒体 2025 年 5 月融资约 24 亿美元，其中 10 亿美元为可转换债务，投资者可在 2026 年 11 月 30 日要求还款；当时比特币价格约为 6 万美元，较其 9 月底持仓估值低近 30%。

**「影响」** 对特朗普媒体来说，这会把原本不付定期利息的债务变为需付息抵押贷款——Blockchain.com 贷款年利率 8.15%，Coinbase 利率随美联储基准利率浮动——若违约，抵押的比特币可能被贷款方处置。

**标签**: `#Trump Media`, `#Coinbase`, `#Blockchain.com`, `#crypto regulation`, `#political donations`

---

<a id="item-finance-news-2"></a>
### [CFTC 拟收紧预测市场激励与营销规则](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 7.0/10

美国商品期货交易委员会（CFTC）2026 年 12 月 3 日提出新规草案，拟要求预测市场的激励和奖励计划在实施前接受该机构审查，并禁止含重大虚假陈述或声称“衍生品交易适合所有人”的营销；草案将进入公众评论期，尚未生效。

rss · CNBC Finance · 12月3日 19:08

**「背景」** 这类激励计划目前只需交易所自我认证，而 CFTC 称“迷你”等低面值合约带来更多散户参与，现行规则可能不足；此前《华尔街日报》6 月调查还发现 Polymarket 的营销活动具有误导性。

**「影响」** 若规则最终落地，Kalshi、Polymarket 等平台在推出激励活动前须先接受 CFTC 审查，并对其第三方广告承担责任，影响其获客与营销安排。

**标签**: `#prediction markets`, `#CFTC regulation`, `#retail investor protection`, `#marketing practices`, `#event contracts`

---

<a id="item-finance-news-3"></a>
### [阿尔斯通获 17 亿英镑列车合同](https://www.bbc.co.uk/news/articles/c3vg2kq44gx1o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 7.0/10

阿尔斯通（Alstom）赢得一份价值 17 亿英镑的合同，将供应一支新的列车车队，并在其德比（Derby）基地制造。该合同由 BBC 报道，具体客户和交付时间未披露。

rss · BBC Business · 12月3日 12:36

**「背景」** 英国政府称，这是英国有史以来最大的列车订单：大不列颠铁路（Great British Railways）向阿尔斯通订购 149 列新车，用于替换东南铁路（Southeastern）的老旧车队。

**「影响」** 这笔订单将在 Alstom 2026/27 财年第三季度入账，影响其营收确认时点，并让德比 Litchurch Lane 工厂承担 149 列新车的建造，直接关系到当地制造活动和 Southeastern 老化车队的替换进度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bbc.com/news/articles/c3vg2kq44gx1o">Government confirm &#x27;historic&#x27; £1.7bn rail fleet deal - BBC</a></li>
<li><a href="https://www.gov.uk/government/news/biggest-ever-order-of-new-great-british-railways-trains-for-better-journeys-on-countrys-busiest-commuter-lines">Biggest ever order of new Great British Railways trains for ...</a></li>
<li><a href="https://www.alstom.com/press-releases-news/2026/12/alstom-secures-ps17-billion-eur19-billion-contracts-transformation-southeasterns-metro-fleet-united-kingdom">Alstom secures £1.7 billion (€1.9 billion) contracts for ...</a></li>
<li><a href="https://www.newcivilengineer.com/latest/uks-biggest-train-order-sees-alstom-win-1-7bn-contract-to-replace-southeasterns-ageing-fleet-03-12-2026/">UK&#x27;s biggest train order sees Alstom win £1.7bn contract to ...</a></li>

</ul>
</details>

**标签**: `#Alstom`, `#rail industry`, `#UK manufacturing`, `#contract award`

---

<a id="item-finance-news-4"></a>
### [BP 为深水地平线未决索赔拨备 60 亿美元](https://www.ft.com/content/6d63978d-d57e-4a5b-b154-3ffd97f4dc40?syn-25a6b1a6=1) ⭐️ 7.0/10

英国石油公司（BP）已为深水地平线事故的未决索赔拨备 60 亿美元，试图了结这起重大环境灾难的遗留责任。

rss · FT Markets · 12月3日 19:01

**「背景」** 2010 年 4 月，为 BP 作业的“深水地平线”钻井平台在墨西哥湾爆炸并引发大规模漏油，该平台由 Transocean 拥有和运营，事故成为石油行业最严重的环境灾难之一。BP 在 2016 年预计，这起事故的税前总成本约为 616 亿美元。

**「影响」** 对 2010 年事故中尚未结案的索赔方而言，这意味着相关赔付将由一个专门的 60 亿美元资金池覆盖，而不必再依赖 BP 逐年安排的预算。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Deepwater_Horizon_explosion">Deepwater Horizon explosion - Wikipedia</a></li>
<li><a href="https://www.usatoday.com/story/money/2016/07/14/bp-deepwater-horizon-costs/87087056/">BP &#x27;s Deepwater Horizon costs total $62B</a></li>
<li><a href="https://oilcapital.ru/news/2026-12-03/bp-zakryvaet-starye-dolgi-deepwater-horizon-6-mlrd-uydut-v-otdelnyy-fond-5749033">BP закрывает старые долги Deepwater Horizon : $ 6 млрд уйдут...</a></li>

</ul>
</details>

**标签**: `#BP`, `#Deepwater Horizon`, `#oil &amp; gas`, `#legal liabilities`, `#corporate reserves`

---

<a id="item-finance-news-5"></a>
### [Elliott 施压 Northern Star 就 385 亿澳元 Gold Fields 收购要约开启谈判](https://www.ft.com/content/2f7a77f4-6c4b-4c5d-9d7f-44bf60311958?syn-25a6b1a6=1) ⭐️ 7.0/10

据英国《金融时报》报道，维权投资者 Elliott 正敦促澳洲金矿商 Northern Star 就 Gold Fields 上调后的 385 亿澳元收购要约开启谈判，Elliott 认为这一报价已足以让 Northern Star 坐上谈判桌。报道未披露要约的具体条款，交易结果也仍未确定。

rss · FT Markets · 12月3日 07:30

**「背景」** 两个多月前，澳大利亚金矿公司 Northern Star 拒绝了南非矿商 Gold Fields 约 380 亿澳元的收购提议；Gold Fields 随后将修订报价提高至约 385 亿澳元，按 Gold Fields 最新收盘价计算，对 Northern Star 的估值合每股 26.83 澳元。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.afr.com/companies/mining/gold-fields-throws-more-cash-at-northern-star-20261202-p61jbz">Gold Fields throws more cash at Northern Star</a></li>
<li><a href="https://www.watoday.com.au/national/western-australia/gold-fields-lobs-renewed-takeover-bid-for-super-pit-owner-20261202-p61jcb.html">Northern Star Resources: Gold Fields submits revised takeover ...</a></li>

</ul>
</details>

**标签**: `#M&amp;A`, `#activist investing`, `#gold mining`, `#Northern Star`, `#Gold Fields`

---

<a id="item-finance-news-6"></a>
### [美国 11 月 ISM 非制造业 PMI 意外升至 55.8](https://news.rthk.hk/rthk/ch/component/k2/1880242-20261203.htm) ⭐️ 7.0/10

美国供应管理协会（ISM）公布，11 月非制造业采购经理指数（PMI）意外升至 55.8，高于 10 月的 54.5，市场原先预期维持不变；新订单指数由 55.9 升至 61.9，创近五年高位，但就业指数由 51.4 降至 48.9。

rss · RTHK Finance · 12月3日 15:26

**「背景」** PMI 以 50 为荣枯分界，高于 50 代表活动扩张，低于 50 代表收缩；就业分项降至 48.9，显示服务业就业转为收缩。

**标签**: `#US economy`, `#ISM PMI`, `#services sector`, `#new orders`, `#employment`

---

<a id="item-finance-news-7"></a>
### [港交所讨论延长港股交易时段 拟增设早间和晚间时段](https://news.rthk.hk/rthk/ch/component/k2/1880210-20261203.htm) ⭐️ 7.0/10

港交所就延长证券市场交易时段发布讨论文件，建议新增上午 6 时至 9 时及下午 6 时至翌日凌晨 1 时的交易时段，并表示现阶段宜循序渐进、不排除日后推行接近全天候交易。

rss · RTHK Finance · 12月3日 10:07

**「背景」** 文件预计现行开市前、持续交易（含午休）及收市竞价时段维持不变；港交所称，直接推行近全天候交易将需广泛调整交易、市场监察、发行人披露、结算交收及沪深港通等安排。

**标签**: `#HKEX`, `#Trading Hours`, `#Market Structure`, `#Consultation Paper`, `#Hong Kong Equities`

---

<a id="item-finance-news-8"></a>
### [人行将开展 8000 亿元 3 个月期买断式逆回购](https://news.rthk.hk/rthk/ch/component/k2/1880209-20261203.htm) ⭐️ 7.0/10

人民银行公布，将于明日开展 8000 亿元人民币、期限 3 个月的买断式逆回购操作，并称较到期量增加 3000 亿元，以保持银行体系流动性充裕；路透统计显示，12 月有 1.1 万亿元同类操作到期。

rss · RTHK Finance · 12月3日 09:51

**「背景」** 买断式逆回购是人行向银行体系投放较长期资金的例行工具：人行向交易商买入债券并约定日后卖回，期限 3 个月，到期时资金收回；路透统计，12 月同类工具到期量共 1.1 万亿元。

**标签**: `#PBOC`, `#reverse repo`, `#China liquidity`, `#monetary policy`, `#money markets`

---

<a id="item-finance-news-9"></a>
### [叙利亚称对伊朗和俄罗斯债务“不合法”，拒绝偿还](https://telegram.me/pelosi3/30648) ⭐️ 7.0/10

据伊朗劳工通讯社（ILNA）报道，叙利亚财政部长巴尔尼亚周三在议会听证会上表示，叙政府不承认对伊朗和俄罗斯的相关债务，称其为“不合法债务”，并称不会向两国支付任何款项。他表示叙利亚目前仅承认约 48 亿至 49 亿美元公共债务（约占 GDP 的 10%），对伊俄债务规模“非常庞大”但未披露具体金额，最终决定预计 2027 年作出。

telegram · pelosi3 · 12月3日 07:54

**「背景」** 据外媒报道，伊朗和俄罗斯曾在叙利亚内战期间向阿萨德政权提供大量财政和军事支持，相关债务由此累积；叙利亚方面现在以“恶债”为由拒绝承认这些债务。

**「影响」** 据《Enab Baladi》估算，伊朗和俄罗斯合计持有超过 170 亿美元的相关债权；若叙利亚维持拒付立场，这两国将直接面临债权回收风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://npasyria.com/en/144250/">Syria rejects debts to Russia and Iran , minister says</a></li>
<li><a href="https://www.jpost.com/middle-east/article-917033">Syria refuses to pay back Assad-era debts to Russia , Iran</a></li>
<li><a href="https://npasyria.com/en/144250/">Syria rejects debts to Russia and Iran , minister says</a></li>

</ul>
</details>

**标签**: `#Syria sovereign debt`, `#Iran-Russia debt`, `#debt repudiation`, `#public finance`, `#Middle East economy`

---

<a id="item-finance-news-10"></a>
### [美国初请失业金人数降至 18.1 万，创 1969 年以来新低](https://telegram.me/pelosi3/30662) ⭐️ 7.0/10

美国截至 11 月 28 日当周初请失业金人数降至 18.1 万，低于 19.5 万的预期和 19.1 万的前值，为 1969 年以来最低水平。

telegram · pelosi3 · 12月3日 13:41

**「背景」** 初请失业金人数指每周首次申请州失业保险的人数（经季节调整），被视为衡量企业裁员多少的先行指标。美国劳工部数据显示，截至 11 月 28 日当周该数字减少 1 万至 18.1 万，为 1969 年 5 月以来最低，且这一周恰逢节假日。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.usnews.com/news/us/articles/2026-12-03/us-unemployment-claims-tumble-to-181-000-as-layoffs-remain-scarce">US Unemployment Claims Tumble to 181,000, Lowest Since 1969 ...</a></li>
<li><a href="https://www.reuters.com/world/us/us-weekly-jobless-claims-decline-further-2026-12-03/">US labor market resilient as weekly jobless claims drop to 57 ...</a></li>

</ul>
</details>

**标签**: `#US labor market`, `#initial jobless claims`, `#economic data`, `#macroeconomic indicators`

---