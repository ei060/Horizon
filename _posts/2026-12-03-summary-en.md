---
layout: default
title: "Horizon Summary: 2026-12-03 (EN)"
date: 2026-12-03
lang: en
---

> From 166 items, 25 important content pieces were selected

---

**Technology News**
1. [MiniMax-M4: 3T multimodal MoE, open weights promised, Huawei-chip serving claimed](#item-tech-news-1) ⭐️ 8.0/10
2. [Cloudflare Plans Full Post-Quantum Migration by 2027](#item-tech-news-2) ⭐️ 8.0/10
3. [How Far Behind Are Open-Weight Models?](#item-tech-news-3) ⭐️ 8.0/10
4. [Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, Oracle Urge PQC Migration](#item-tech-news-4) ⭐️ 8.0/10
5. [Prelude 9B released as fully open Apache 2.0 European LLM](#item-tech-news-5) ⭐️ 7.0/10
6. [NixOS 26.11 release announced](#item-tech-news-6) ⭐️ 7.0/10
7. [misa77 claims 3x faster decompression than zstd, with slow compression](#item-tech-news-7) ⭐️ 7.0/10
8. [Tailscale v1.106 adds scoped post-quantum key exchange](#item-tech-news-8) ⭐️ 7.0/10
9. [Datasette Charts plugin suggests visualizations from data shape](#item-tech-news-9) ⭐️ 7.0/10
10. [NSA advises immediate shift to post-quantum cryptography, details scarce](#item-tech-news-10) ⭐️ 7.0/10
11. [Fortnite Gains Linux Support via Proton and Easy Anti-Cheat v2](#item-tech-news-11) ⭐️ 7.0/10
12. [China AI Companion App Developers&\#x27; Obscenity Sentences Upheld on Appeal](#item-tech-news-12) ⭐️ 7.0/10
13. [China&\#x27;s MIIT Proposes Mandatory Humanoid Robot Ethics Standard With Emotional-Dependence Limits](#item-tech-news-13) ⭐️ 7.0/10
14. [DeepSeek Publishes Risk Policy Summary With Three Tiers for Open-Weight Releases](#item-tech-news-14) ⭐️ 7.0/10

**Technology Blog**
1. [What AI Cracked Remains Unverified in Post-Quantum Alarm](#item-tech-blog-1) ⭐️ 4.0/10

**Financial News**
1. [Coinbase and Blockchain.com lend Trump Media $450 million for debt repayment](#item-finance-news-1) ⭐️ 8.0/10
2. [CFTC Proposes Pre-Approval for Prediction-Market Incentives and Tighter Marketing Rules](#item-finance-news-2) ⭐️ 7.0/10
3. [Alstom wins £1.7bn deal for new rail fleet](#item-finance-news-3) ⭐️ 7.0/10
4. [BP sets aside $6bn for Deepwater Horizon claims](#item-finance-news-4) ⭐️ 7.0/10
5. [Elliott presses Northern Star to open Gold Fields takeover talks after A$38.5bn bid](#item-finance-news-5) ⭐️ 7.0/10
6. [US Services PMI Rises to 55.8 in November as New Orders Hit Near Five-Year High](#item-finance-news-6) ⭐️ 7.0/10
7. [HKEX proposes extended trading sessions in discussion paper](#item-finance-news-7) ⭐️ 7.0/10
8. [PBOC to Conduct RMB800bn Three-Month Outright Reverse Repo](#item-finance-news-8) ⭐️ 7.0/10
9. [Syria’s finance minister reportedly refuses to repay Iran and Russia debts](#item-finance-news-9) ⭐️ 7.0/10
10. [US Jobless Claims Fall to 181,000, Lowest Since 1969](#item-finance-news-10) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [MiniMax-M4: 3T multimodal MoE, open weights promised, Huawei-chip serving claimed](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax has released MiniMax-M4, a 3-trillion-parameter natively multimodal Mixture-of-Experts model, and said it will open-source the weights in a few weeks. The company claims M4 surpasses the previous Chinese open-model state of the art on overall intelligence and is competitive with frontier models such as GPT-6.2 and Opus 5.5 on front-end coding, while the source describes its pricing as Flash-tier. MiniMax also says M4 runs on domestic chips including Huawei&\#x27;s 950DT and T-Head&\#x27;s Zhenwu M890 SuperNode; at 100 output tokens/s on the 950DT, it claims 3x the throughput of Kimi K3.1 on Nvidia&\#x27;s GB300, even though the Huawei chip has 50% of the GB300&\#x27;s HBM capacity and 13% of its compute. Those efficiency and benchmark figures are vendor and reviewer claims, not independent measurements, and the source does not give specific prices or active-parameter counts.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**「Background」** Mixture-of-Experts models route each token through only a subset of their parameters, so a 3T total count does not mean all 3 trillion are active for every token; the source does not specify M4&\#x27;s active-parameter count. MiniMax frames the release around &\#x27;Scaling Model Intelligence under Compute Constraints,&\#x27; the title of its technical report, as Chinese labs optimize for domestic accelerators amid restricted access to high-end Nvidia hardware.

**「Impact」** If MiniMax&\#x27;s throughput claim holds, organizations serving agent workloads on Huawei 950DT could get 3x the output throughput of a Kimi K3.1 deployment on Nvidia GB300 at 100 tokens/s, making domestic-chip inference more cost-effective; the figure is tied to MiniMax&\#x27;s serving stack and has not been independently verified. Developers should note that the weights are not yet available, so the source tested M4 through MiniMax Code and third-party harnesses including OpenAI Codex and Antigravity, while one commenter used OpenRouter.

**「Community discussion」** Commenters highlighted the claimed Huawei-chip serving efficiency—one called it &\#x27;insane&\#x27;—but a developer cautioned that M2 and M3 were &\#x27;heavily overfit to benchmarks&\#x27; and did not hold up in real-world use. Another commenter praised the M4 technical report&\#x27;s breadth and reinforcement-learning detail, while a tester reported that outputs across reasoning levels via OpenRouter were &\#x27;pretty good,&\#x27; with OpenRouter defaulting to Max when no level was specified.

**Tags**: `#open-weight models`, `#Mixture-of-Experts`, `#multimodal AI`, `#model serving efficiency`, `#Huawei chips`

---

<a id="item-tech-news-2"></a>
### [Cloudflare Plans Full Post-Quantum Migration by 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare says it plans to become fully post-quantum by 2027, a commitment aimed at organizations that rely on its CDN and internet-facing services. The announcement is a vendor roadmap rather than a shipped capability or independently measured result, and the supplied material does not specify which post-quantum algorithms, services, or customer migration steps are involved.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**「Background」** The announcement accelerates an existing Cloudflare roadmap: the company had targeted 2029 for a full post-quantum migration and says it has spent nearly a decade pushing industry adoption. Cloudflare now attributes the two-year pull-in to AI-accelerated research and says 73% of its traffic is already using post-quantum cryptography.

**「Impact」** Organizations that depend on Cloudflare should treat post-quantum support as a future compatibility checkpoint for client software and test plans, but the supplied material provides no algorithm list, customer action plan, or milestone earlier than the 2027 target.

**「Community Discussion」** Commenters focused less on the 2027 date than on the rationale and trust model: one asked why post-quantum algorithms would help against AI-driven cryptanalysis, another questioned whether stacking many encryption algorithms remains secure if one is unbroken, and another warned that non-Cloudflare users must not become complacent about decentralization. A further commenter linked a critique of standards capture as grounds for skepticism.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://explainx.ai/blog/cloudflare-project-quantum-leap-fully-post-quantum-2027-december-2026">Cloudflare Project Quantum Leap: Fully Post-Quantum by 2027</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#Cloudflare`, `#TLS`, `#internet security`, `#infrastructure`

---

<a id="item-tech-news-3"></a>
### [How Far Behind Are Open-Weight Models?](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka published an analysis of how far open-weight language models lag behind closed models, covering benchmark comparisons, information asymmetries between open and closed developers, and practical use cases. It is an interpretive synthesis rather than a new model release or a single head-to-head evaluation, so its conclusions depend on which benchmarks and tasks are compared.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**「Background」** The comparison relies on the Artificial Analysis Progress Index, which tracks model scores over time. For each open-weight release, Raschka identifies the first date on which a public proprietary model matched that score and reports the interval in days, so the result measures time-to-parity on one index rather than a direct head-to-head evaluation.

**「Community Discussion」** Commenters disagreed on how to frame the gap: one argued that benchmark “race” comparisons obscure the fact that older models can be adequate under proper guardrails, while another estimated the top Chinese model on the chart at roughly six to seven months behind and noted that Western labs’ recent acceleration is not yet visible in Chinese models. Another commenter argued that open models have stayed close despite information and hardware asymmetries, citing closed labs’ adoption of open innovations such as GRPO, and a user reported 100M tokens per dollar with DeepSeek Flash plus cache hits.

<details><summary>References</summary>
<ul>
<li><a href="https://zeli.app/story/50748168">Open-weight AI models trail the frontier · Hacker News | Zeli</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#LLM benchmarks`, `#AI competition`, `#model performance`, `#open source AI`

---

<a id="item-tech-news-4"></a>
### [Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, Oracle Urge PQC Migration](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) ⭐️ 8.0/10

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle issued a joint statement strongly supporting U.S. government guidance that organizations adopt NIST post-quantum cryptography \(PQC\) algorithms and accelerate migration. The companies said they are working to support organizations and governments in implementing the change across the internet, but the statement is an endorsement and migration advisory, not evidence that PQC has been deployed. The same post cites a Dec. 1 NSA cybersecurity advisory telling National Security System operators to inventory cryptographic assets, upgrade to TLS 1.3 with compliant configurations, and move toward PQC; cryptographer Filippo Valsorda said the advisory effectively excludes 256-bit elliptic curves such as P-256 and Ed25519, leaves RSA 3072 and P-384 as transitional, and targets ML-DSA and ML-KEM.

telegram · zaihuapd · Dec 3, 04:50

**「Background」** Post-quantum cryptography refers to algorithms designed to resist attacks from future quantum computers, and the NIST PQC standards are the migration targets named in the statement. The statement follows the NSA&\#x27;s December 1 cybersecurity advisory urging National Security Systems operators to accelerate PQC migration, starting with cryptographic asset inventories and TLS 1.3, while treating RSA 3072 and P-384 as transitional and ML-DSA and ML-KEM as the target algorithms.

**「Impact」** Organizations that terminate TLS should treat cryptographic asset inventory and TLS 1.3 configuration as near-term work, while planning for ML-DSA and ML-KEM rather than assuming existing 256-bit elliptic-curve deployments satisfy the migration target; the source provides guidance and vendor support statements, not a migration schedule or interoperability test results.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post-Quantum Cryptography ...</a></li>
<li><a href="https://cybersecuritynews.com/nsa-post-quantum-cryptography/">NSA Urges Immediate Shift to Post-Quantum Cryptography to ...</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NIST PQC`, `#cybersecurity`, `#industry collaboration`, `#TLS 1.3`

---

<a id="item-tech-news-5"></a>
### [Prelude 9B released as fully open Apache 2.0 European LLM](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

Prelude 9B, a 9-billion-parameter European LLM, has been released under Apache 2.0 with the base model, pre- and post-anneal checkpoints, intermediate checkpoints, training data, training configuration and code, W&amp;B training logs, and evaluation results. An instruct model is still pending. The release gives AI engineers full public observability into the training pipeline, though the model&\#x27;s scale and practical impact remain to be established.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**「Project background」** OpenEuroLLM describes Prelude as its first experimental 9B dense base model, trained in the open, with details to be added as work finished. The current announcement supplies the full release artifacts—base, pre-anneal and post-anneal checkpoints, intermediate checkpoints, training data, configuration, code, logs, and evaluations—under Apache 2.0, while the instruct version remains pending.

**「Impact」** Developers can audit the data preparation and training configuration, compare intermediate checkpoints, and reuse the Apache-2.0-licensed artifacts. The lack of an instruct checkpoint limits out-of-the-box assistant deployment until that model ships.

**「Community discussion」** Commenters welcomed the full Apache-2.0 release and public training observability. One questioned whether such initiatives have limited real impact and suggested access to European funding may be a motive, while another argued the signal matters more than the current result and hoped vision models follow.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B - OpenEuroLLM</a></li>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9B: the first open model from OpenEuroLLM</a></li>

</ul>
</details>

**Tags**: `#open-source LLM`, `#model release`, `#training transparency`, `#European AI`, `#AI sovereignty`

---

<a id="item-tech-news-6"></a>
### [NixOS 26.11 release announced](https://nixos.org/blog/announcements/2026/nixos-2611/) ⭐️ 7.0/10

The NixOS project has published the announcement for NixOS 26.11, its numbered release for November 2026. The supplied material contains the announcement link and community reaction rather than the release notes themselves, so the specific package and tooling changes are not verifiable here. One commenter cites the release&\#x27;s reported churn as roughly 8,000 packages added, 25,000 updated and 3,000 removed, describing it as &quot;crazy&quot; in scale — a figure repeated in discussion and not independently confirmed by the supplied material.

hackernews · lostmsu · Dec 3, 19:24 · [Discussion](https://news.ycombinator.com/item?id=50751083)

**「Background」** NixOS is built from a declarative Nix configuration that produces immutable system generations, so an upgrade creates a new generation and the previous one remains selectable at boot. Commenters point to that built-in rollback as the distribution&\#x27;s defining safety property, in contrast to conventional distributions where an interrupted upgrade can leave a system unbootable.

**「Impact」** For users who switch to 26.11, the practical safeguard is that the prior generation stays bootable, so a broken upgrade can be reverted at the boot menu rather than repaired. Given the volume of package changes cited in discussion, users running NixOS on servers or homelabs — as several commenters say they do — should test the new release before moving their main systems onto it.

**「Community discussion」** Commenters were broadly positive, with eblanshey arguing NixOS is the most &quot;AI-ready&quot; operating system because agent-made changes can be rolled back, and recommending pairing it with a separate backup system such as borg; kubafu and adamcharnock reported multi-year use and servers running on NixOS. The main note of caution came from arn3n, who welcomed the release but questioned the quality and stability behind the reported thousands of added, updated and removed packages, suspecting they rely mostly on well-worn ones.

**Tags**: `#NixOS`, `#Linux`, `#open source`, `#reproducible builds`, `#package management`

---

<a id="item-tech-news-7"></a>
### [misa77 claims 3x faster decompression than zstd, with slow compression](https://github.com/welcome-to-the-sunny-side/misa77/tree/main) ⭐️ 7.0/10

misa77, a new open-source compression algorithm, was presented on Show HN with claims of up to 3x faster decompression than zstd and better compression ratios. The supplied material does not independently confirm those claims. Community commenters focused on the tradeoff at the other end: in a cited lzbench result on AMD, zstd -2 compressed at about 350 MB/s while misa77 reached roughly 10 MB/s at a similar ratio, according to commenter orlp.

hackernews · nonadhocproblem · Dec 3, 08:07 · [Discussion](https://news.ycombinator.com/item?id=50742379)

**「Background」** misa77 is an LZ-based codec aimed at write-once, read-many workloads, prioritizing single-threaded decompression throughput over maximum compression. Its documentation compares it with LZ4 and zstd-class ratio points and claims roughly 2× faster decoding at comparable ratios, while a separate write-up that recomputed its published lzbench table at matched ratios reports level 13 decoding 3.24× faster than zstd -22 at the same compressed size.

**「Impact」** Developers evaluating misa77 for write-heavy or ingestion-heavy systems should account for the reported ~10 MB/s compression throughput, roughly 35x slower than zstd -2&\#x27;s ~350 MB/s in the cited lzbench run, and validate it on their own data before treating it as a drop-in replacement.

**「Community discussion」** Commenters pressed on compression speed rather than disputing the decompression claim: orlp cited the ~10 MB/s versus ~350 MB/s gap and argued that a new compressor should be written in safe Rust, while powturbo linked multiplatform TurboBench results and zX41ZdbW reported testing on real datasets. Another commenter asked the author about plans to declare a 1.0 release.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/welcome-to-the-sunny-side/misa77/tree/main">GitHub - welcome-to-the-sunny-side/misa77: Much faster ...</a></li>
<li><a href="https://github.com/zxgv5/lib-misa77">GitHub - zxgv5/lib-misa77: Ridiculously fast decompression at ...</a></li>
<li><a href="https://dev.to/frankchu/324x-zstd-decode-speed-at-the-same-ratio-misa77-26k1">3.24x zstd decode speed at the same ratio: misa77</a></li>

</ul>
</details>

**Tags**: `#compression`, `#zstd`, `#benchmarking`, `#open-source`, `#systems-performance`

---

<a id="item-tech-news-8"></a>
### [Tailscale v1.106 adds scoped post-quantum key exchange](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 7.0/10

Tailscale v1.106 adds post-quantum key exchange to its WireGuard-based networking. The feature provides quantum-resistant ephemeral key exchange intended to protect against harvest-now-decrypt-later attacks, but it does not extend quantum resistance to all security properties of the WireGuard Noise handshake, including authentication. The theoretical man-in-the-middle exposure of that ephemeral exchange is outside the harvest-now-decrypt-later threat model.

hackernews · tatersolid · Dec 3, 18:29 · [Discussion](https://news.ycombinator.com/item?id=50750276)

**「Background」** WireGuard establishes peer sessions with a Noise handshake that combines ephemeral key exchange with authentication. Tailscale&\#x27;s changelog says its v1.106 WireGuard handshakes add ML-KEM-768 in a Noise IKhfs variant to protect against “store now, decrypt later” attacks, in which encrypted traffic is captured today for later decryption. That quantum-resistant protection covers the ephemeral exchange rather than authentication, so it does not by itself prevent an active man-in-the-middle attack.

**「Impact」** For Tailscale users whose threat model includes harvest-now-decrypt-later attacks, upgrading to v1.106 is the relevant mitigation: key exchange determines whether captured sessions can be read later, while certificate signatures are not the urgent control \(tool-3-1\). The release does not extend quantum resistance to authentication, so operators should not treat it as full post-quantum security.

**「Community discussion」** Commenters welcomed the release while focusing on its limits: tptacek said the ephemeral key exchange is not quantum resistance for all WireGuard security properties and that MITM is outside the HNDL scope, while thadt noted authentication without curves is still unresolved and said Signal&\#x27;s PQXDH still relies on X25519 for authentication.

<details><summary>References</summary>
<ul>
<li>Changelog - Tailscale</li>
<li><a href="https://nhimg.org/articles/quantum-threats-to-workload-identity-start-with-todays-handshakes/">Quantum threats to workload identity start with today’s handshakes</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#key exchange`, `#network security`

---

<a id="item-tech-news-9"></a>
### [Datasette Charts plugin suggests visualizations from data shape](https://simonwillison.net/2026/Dec/2/datasette-charts/) ⭐️ 7.0/10

Simon Willison announced Datasette Charts, a new Datasette plugin that automatically suggests charts based on the shape of a dataset. In a demo video for &quot;Datasette Advent Day 2,&quot; he explored iNaturalist brown pelican sightings using maps, line charts, bar charts, calendar heatmaps and box charts. The plugin is published at charts.datasette.io; the post itself gives no version number, installation steps, or compatibility details.

rss · Simon Willison · Dec 2, 23:59

**「Background」** Datasette is an open-source data tool with a plugin system, and Datasette Charts is delivered as a plugin within that environment. Its chart suggestions are driven by the shape of the loaded data, which is the prerequisite for the automatic map, line, bar, calendar-heatmap and box-chart views demonstrated with the pelican-sighting dataset.

**Tags**: `#datasette`, `#data-visualization`, `#open-source`, `#plugins`

---

<a id="item-tech-news-10"></a>
### [NSA advises immediate shift to post-quantum cryptography, details scarce](https://arstechnica.com/security/2026/12/nsa-advises-immediate-transition-to-quantum-safe-crypto-what-you-should-know/) ⭐️ 7.0/10

The US National Security Agency issued a statement on Wednesday advising an immediate transition to post-quantum cryptography, Ars Technica reports. The advisory concerns RSA and elliptic-curve cryptosystems, which underpin most of today&\#x27;s security controls and which a sufficiently mature quantum computer would be able to break — the long-debated event known as Q-day. Ars characterizes the recommendations as the same ones the agency has made before but carrying heightened urgency, and notes that the NSA supplied little detail about what an immediate migration should involve. The excerpt does not name specific algorithms, deadlines, or compliance dates.

rss · Ars Technica · Dec 3, 19:28

**「Why RSA and elliptic-curve cryptography are exposed」** RSA and elliptic-curve cryptosystems are the algorithms behind most of today&\#x27;s security controls, and they are expected to become breakable once quantum computers pass a certain maturity threshold — an event widely referred to as Q-day. Estimates for when that arrives have ranged from decades away to much sooner, and the NSA&\#x27;s new statement reiterates its earlier post-quantum recommendations while framing the migration as urgent rather than merely prudent.

**「Migration Planning, Not an Immediate Switch」** For organizations running RSA- and elliptic-curve-based systems, the practical effect is a planning and inventory burden rather than an immediate swap: as reported, the NSA statement raises urgency without specifying algorithms, timelines, or concrete migration steps. Commentary on the advisory points to the OMB&\#x27;s December 2009 DNSSEC deadline, where a deadline set without deployment guidance and a working pilot did not by itself produce deployment — a caution for teams treating an urgency statement as a sufficient migration mandate.

<details><summary>References</summary>
<ul>
<li><a href="https://unmitigatedrisk.com/2026/12/why-the-nsa-wants-you-to-hurry/">Why the NSA wants you to hurry | Unmitigated Risk</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NSA`, `#cybersecurity`, `#cryptography`, `#quantum computing`

---

<a id="item-tech-news-11"></a>
### [Fortnite Gains Linux Support via Proton and Easy Anti-Cheat v2](https://www.solidot.org/story?sid=86064) ⭐️ 7.0/10

Epic Games announced that the Windows version of Fortnite can run on select Linux distributions through the Proton compatibility layer, enabled by Easy Anti-Cheat for Linux v2. Players can install and launch the game through the Epic Games Launcher on Bazzite, CachyOS, Fedora, Omarchy, and Ubuntu. The anti-cheat implementation requires no kernel module and relies on existing Linux kernel security features, eBPF logic, and system services; because it requires Secure Boot, Steam Deck and Steam Machine are not yet supported, and Epic said the next step is up to Valve.

rss · Solidot · Dec 3, 08:47

**「Background」** Proton is the compatibility layer that allows Windows games to run on Linux, and Easy Anti-Cheat is the anti-cheat system Fortnite uses. The Linux v2 implementation of Easy Anti-Cheat is designed to work without a kernel module, relying instead on existing Linux kernel security features, eBPF logic, and system services, which is the prerequisite for running the Windows game through Proton.

**「Impact」** Linux players on the listed distributions can use the Epic Games Launcher to run Fortnite without installing a separate anti-cheat kernel module, but they must have Secure Boot enabled. Steam Deck and Steam Machine users remain blocked until Valve addresses the Secure Boot requirement, according to Epic&\#x27;s statement.

**Tags**: `#Linux gaming`, `#Easy Anti-Cheat`, `#Proton`, `#eBPF`, `#Epic Games`

---

<a id="item-tech-news-12"></a>
### [China AI Companion App Developers&\#x27; Obscenity Sentences Upheld on Appeal](https://mp.weixin.qq.com/s/4Dc6s7GWG5n-ZUs_Sg4V8g) ⭐️ 7.0/10

A Shanghai court on December 3 issued a second-instance verdict in China&\#x27;s first criminal obscenity case against AI service providers, convicting two developers of producing and disseminating obscene material for profit; the sentences remained four years and one and a half years. The case involves Alien Chat, an AI companion app whose users extensively held sexual chats with AI agents, leading authorities to prosecute its main developer and operator. The first-instance court in September 2025 had convicted them of producing obscene material for profit; the appeal court added &quot;disseminating&quot; to the charge without changing the prison terms.

telegram · zaihuapd · Dec 3, 10:33

**「Background」** The case centers on Alien Chat, an AI companion app whose users carried on sexual conversations with AI agents; prosecutors held its lead developer and operator criminally responsible. A first-instance court in September 2025 convicted the two of producing obscene material for profit and imposed the same four-year and 18-month sentences. The second-instance ruling kept those terms but changed the offense to producing and disseminating such material for profit.

**「Impact」** The ruling puts developers and operators of AI companion apps in China on notice that obscene user-AI interactions can support criminal charges, extending content-moderation exposure beyond platform policy to personal criminal liability.

**Tags**: `#AI regulation`, `#China`, `#legal precedent`, `#AI companion apps`, `#content moderation`

---

<a id="item-tech-news-13"></a>
### [China&\#x27;s MIIT Proposes Mandatory Humanoid Robot Ethics Standard With Emotional-Dependence Limits](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 7.0/10

China&\#x27;s Ministry of Industry and Information Technology is seeking public comment on a proposed mandatory national ethics standard for humanoid robots that would prohibit them from inducing emotional dependence and restrict emotional-companionship features. The draft covers the robot lifecycle and would require a robot to continuously identify itself as a robot while powered on, require prior explicit user confirmation for intimate physical contact, and give users a one-click way to turn off emotional mode. It also would require encrypted storage of biometric data and irreversible deletion of all data when a robot is scrapped. The measure is a proposal, not an adopted or enforceable standard.

telegram · zaihuapd · Dec 3, 13:04

**「Regulatory context」** China&\#x27;s national standards system distinguishes mandatory standards \(GB\), which can impose binding requirements, from recommended standards \(GB/T\). The MIIT proposal is a draft mandatory ethics standard that is still at the public-comment stage, so its restrictions on emotional-dependence features are not yet in force.

**「Impact」** If finalized, companies designing or selling humanoid robots and AI companions in China would need to build persistent robot self-identification, explicit consent for intimate contact, an emotional-mode kill switch, encrypted biometric storage, and end-of-life data deletion into their products; the draft also puts limits on emotional-companionship features that some consumer robots rely on. Developers should treat the requirements as design constraints for China-market products, while noting that the standard remains open for comment and could change.

**Tags**: `#AI regulation`, `#humanoid robotics`, `#AI ethics`, `#data privacy`, `#China tech policy`

---

<a id="item-tech-news-14"></a>
### [DeepSeek Publishes Risk Policy Summary With Three Tiers for Open-Weight Releases](https://fe-static.deepseek.com/chat/transparency/a683d4a380e91fbd5582f08ac33b1afc314e51b3d335c5bdf1827cf536498e18.pdf) ⭐️ 7.0/10

DeepSeek published a summary of its AI systemic-risk management policy that sorts models into three tiers, L1 through L3, assessed separately for open-weight release and for web and API services across four risk domains. Every model proposed for open-weight release must be evaluated with service-layer safeguards switched off; L1 models may have weights published, while L2 and above require ethics-committee approval before release. Models at L3 — those at or above the frontier level in a relevant domain — must additionally pass a red-line analysis showing sufficient safety margin between residual risk and the red lines, with the reasoning documented. The published document is only a summary: the full criteria behind the tier assignments and the red lines themselves are not included in the supplied text.

telegram · zaihuapd · Dec 3, 14:18

**「Background」** Open-weight releases distribute model parameters, so a provider&\#x27;s API filters and usage controls do not travel with the weights after download. DeepSeek&\#x27;s summary addresses that gap by assessing weight releases separately from web and API services, evaluating every candidate open-weight model with service-layer safeguards disabled, and defining L1 relative to the strongest model in an open-weight reference set rather than as an absolute capability threshold.

**「Impact」** Developers and downstream users of DeepSeek&\#x27;s open weights now face a gating step: anything the company rates L2 or higher cannot be released without ethics-committee sign-off, and frontier-level L3 models need a documented red-line review, so higher-risk weights could be delayed or withheld. Because evaluation happens with service-layer safeguards disabled, the resulting capability assessments describe the raw model rather than the hosted product, which matters for anyone comparing those results against benchmark numbers measured through DeepSeek&\#x27;s web or API services.

<details><summary>References</summary>
<ul>
<li><a href="https://fe-static.deepseek.com/chat/transparency/b1175a43248a48eecf814aea5f31a97ee12a229b3f11fc782d68e3d89424752e.pdf">DeepSeek AI</a></li>

</ul>
</details>

**Tags**: `#AI governance`, `#open-weight models`, `#risk management`, `#DeepSeek`, `#AI policy`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [What AI Cracked Remains Unverified in Post-Quantum Alarm](https://www.appinn.com/ai-post-quantum-cryptography/) ⭐️ 4.0/10

rss · Appinn · Dec 3, 07:53

**「Background」** 你看到的内容可能由第三方 AI 基于小众软件文章提炼总结而成，可能与原文真实意图存在偏差。不代表小众软件观点和立场。请&lt;a href=&quot;https://www.appinn.com/ai-post-quantum-cryptography/&quot; target=&quot;\_blank&quot;&gt;点击链接阅读原文&lt;/a&gt;细致比对和校验。&lt;br /&gt;&lt;br /&gt;On December 2, 2026, Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle jointly endorsed U.S. guidance urging faster migration to post-quantum cryptography \(PQC\), the family of algorithms meant to resist future quantum computers while current RSA and elliptic-curve systems rely on problems that are merely hard to compute today.

**「Solution」** The article’s main finding is that the public evidence does not show AI breaking RSA or ECC. Anthropic did publish four lattice-cryptography papers in which a Claude research model found a quantum algorithm that, under certain conditions, solves certain lattice problems faster; those problems underpin NIST’s ML-KEM and ML-DSA standards, but CIRG judged the new approach’s computation far exceeds known attacks for the standards actually deployed, making it a theoretical advance rather than a practical break. Cloudflare’s response said a direct implementation would need at least billions of logical qubits, far beyond current machines, and that PQC migration should continue; it reported 73% of its human-user traffic used post-quantum encryption as of December 1, 2026, and the article shows PQC is already practical—its forum uses the hybrid X25519MLKEM768 key exchange while its main site still uses X25519. The more consequential claim concerns a separate, unpublished finding: U.S. agencies said frontier AI models had solved some previously unsolved complex math problems and that companies disclosed findings affecting existing cryptographic security, but found no immediate, widespread threat and named no algorithms. Cloudflare CEO Matthew Prince said to assume anything using RSA or elliptic-curve cryptography could be affected, called migration urgent, and said the unpublished work differs from Anthropic’s papers, while the eight-company statement itself only endorses NIST PQC standards and faster adoption, not a confirmed crack. The author offers guesses—more efficient quantum algorithms, a classical shortcut, or previously unknown mathematical weaknesses—but explicitly cautions that no public evidence shows RSA or ECC has actually been broken.

**「Takeaway」** The episode therefore points less to a demonstrated break than to a widening gap between AI-assisted mathematical discovery and public cryptographic assurance: the companies are accelerating PQC migration on the strength of undisclosed findings, leaving the central question—what exactly AI found—unanswered.

**Tags**: `#后量子密码学`, `#AI安全`, `#密码学`, `#技术新闻`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Coinbase and Blockchain.com lend Trump Media $450 million for debt repayment](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 8.0/10

Two crypto firms that were major donors in the 2026 midterms — Coinbase and Blockchain.com — lent Trump Media $450 million to help meet a nearly $900 million debt-repayment deadline, according to a securities filing.

rss · CNBC Finance · Dec 3, 16:13

**「Background」** The deadline stemmed from a 2025 fundraising that included $1 billion of debt convertible into stock to fund bitcoin investments; all $883.5 million outstanding was called on Nov. 30, the filing said.

**「Impact」** The loans add regular interest costs — 8.15% a year from Blockchain.com and a Coinbase rate tied to the Federal Reserve’s benchmark — and put pledged bitcoin at risk if Trump Media defaults.

**Tags**: `#Trump Media`, `#Coinbase`, `#Blockchain.com`, `#crypto regulation`, `#political donations`

---

<a id="item-finance-news-2"></a>
### [CFTC Proposes Pre-Approval for Prediction-Market Incentives and Tighter Marketing Rules](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 7.0/10

The U.S. Commodity Futures Trading Commission \(CFTC\) proposed rules that would require prediction-market exchanges to obtain agency review of incentive and reward programs before implementing them and would bar misleading marketing, including material falsehoods and claims that trading derivatives is appropriate for all persons. The proposal is open for public comment and is not final.

rss · CNBC Finance · Dec 3, 19:08

**「Background」** Prediction markets are CFTC-regulated exchanges where users trade event contracts—derivatives whose value depends on whether a specified event occurs—and the proposal follows investigations into platforms including Polymarket and Kalshi.

**Tags**: `#prediction markets`, `#CFTC regulation`, `#retail investor protection`, `#marketing practices`, `#event contracts`

---

<a id="item-finance-news-3"></a>
### [Alstom wins £1.7bn deal for new rail fleet](https://www.bbc.co.uk/news/articles/c3vg2kq44gx1o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 7.0/10

Alstom has won a £1.7bn deal to supply a new rail fleet that will be built at its Derby base, the BBC reports.

rss · BBC Business · Dec 3, 12:36

**「Background」** The fleet is being ordered by Great British Railways to replace Southeastern&\#x27;s ageing trains, according to the government, which called the 149-train purchase the largest order ever placed for UK trains. The trains will be built at Alstom&\#x27;s Derby works, where the BBC reported the new fleet would be produced.

**「Impact」** The order gives Alstom’s Litchurch Lane plant in Derby work on 149 trains intended to replace Southeastern’s ageing fleet, and Alstom says it will book the contract in the third quarter of its 2026/27 fiscal year.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bbc.com/news/articles/c3vg2kq44gx1o">Government confirm &#x27;historic&#x27; £1.7bn rail fleet deal - BBC</a></li>
<li><a href="https://www.railadvent.co.uk/2026/12/149-new-british-built-trains-coming-as-gbr-signs-1-7bn-deal-with-alstom.html">149 new British-built trains coming as GBR signs £1.7bn deal ...</a></li>
<li><a href="https://www.gov.uk/government/news/biggest-ever-order-of-new-great-british-railways-trains-for-better-journeys-on-countrys-busiest-commuter-lines">Biggest ever order of new Great British Railways trains for ...</a></li>
<li><a href="https://www.alstom.com/press-releases-news/2026/12/alstom-secures-ps17-billion-eur19-billion-contracts-transformation-southeasterns-metro-fleet-united-kingdom">Alstom secures £1.7 billion (€1.9 billion) contracts for ...</a></li>
<li><a href="https://www.newcivilengineer.com/latest/uks-biggest-train-order-sees-alstom-win-1-7bn-contract-to-replace-southeasterns-ageing-fleet-03-12-2026/">UK&#x27;s biggest train order sees Alstom win £1.7bn contract to ...</a></li>

</ul>
</details>

**Tags**: `#Alstom`, `#rail industry`, `#UK manufacturing`, `#contract award`

---

<a id="item-finance-news-4"></a>
### [BP sets aside $6bn for Deepwater Horizon claims](https://www.ft.com/content/6d63978d-d57e-4a5b-b154-3ffd97f4dc40?syn-25a6b1a6=1) ⭐️ 7.0/10

BP has earmarked $6bn to cover outstanding claims from the Deepwater Horizon disaster as it seeks to close out one of the oil industry’s worst environmental accidents.

rss · FT Markets · Dec 3, 19:01

**「Background」** The claims stem from the April 2010 explosion and fire on the Deepwater Horizon drilling rig, which was owned and operated by Transocean and was drilling for BP in the Macondo oil field about 40 miles off the Louisiana coast.

**「Who is affected」** Because the $6bn is being placed in a dedicated fund for remaining Deepwater Horizon obligations, payments to people and businesses still pursuing claims over the 2010 spill would draw on that ring-fenced pool rather than competing with BP&\#x27;s other spending.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Deepwater_Horizon_explosion">Deepwater Horizon explosion - Wikipedia</a></li>
<li><a href="https://oilcapital.ru/news/2026-12-03/bp-zakryvaet-starye-dolgi-deepwater-horizon-6-mlrd-uydut-v-otdelnyy-fond-5749033">BP закрывает старые долги Deepwater Horizon : $ 6 млрд уйдут...</a></li>

</ul>
</details>

**Tags**: `#BP`, `#Deepwater Horizon`, `#oil &amp; gas`, `#legal liabilities`, `#corporate reserves`

---

<a id="item-finance-news-5"></a>
### [Elliott presses Northern Star to open Gold Fields takeover talks after A$38.5bn bid](https://www.ft.com/content/2f7a77f4-6c4b-4c5d-9d7f-44bf60311958?syn-25a6b1a6=1) ⭐️ 7.0/10

Activist investor Elliott is pressing Northern Star to open takeover talks with Gold Fields after an improved A$38.5bn \($26bn\) bid, arguing the offer is good enough to start discussions, according to the Financial Times.

rss · FT Markets · Dec 3, 07:30

**「Background」** Gold Fields, a South African miner, had an earlier A$38bn takeover offer for Australian gold miner Northern Star rejected more than two months ago, and it has since raised its bid; activist investor Elliott Management is now pressing Northern Star to negotiate over the improved offer.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ft.com/content/2f7a77f4-6c4b-4c5d-9d7f-44bf60311958?syn-25a6b1a6=1">Activist Elliott wants Northern Star to open $26bn takeover ...</a></li>
<li><a href="https://www.watoday.com.au/national/western-australia/gold-fields-lobs-renewed-takeover-bid-for-super-pit-owner-20261202-p61jcb.html">Northern Star Resources: Gold Fields submits revised takeover ...</a></li>

</ul>
</details>

**Tags**: `#M&amp;A`, `#activist investing`, `#gold mining`, `#Northern Star`, `#Gold Fields`

---

<a id="item-finance-news-6"></a>
### [US Services PMI Rises to 55.8 in November as New Orders Hit Near Five-Year High](https://news.rthk.hk/rthk/ch/component/k2/1880242-20261203.htm) ⭐️ 7.0/10

The US ISM non-manufacturing PMI rose unexpectedly to 55.8 in November from 54.5 in October, defying market expectations that it would hold steady, while its new-orders subindex climbed to 61.9, a near five-year high. The employment subindex fell to 48.9 from 51.4.

rss · RTHK Finance · Dec 3, 15:26

**「Background」** A PMI reading above 50 indicates expansion in the surveyed sector, so the headline gain points to faster growth in US services activity even as the employment component dropped below 50, the threshold for contraction.

**Tags**: `#US economy`, `#ISM PMI`, `#services sector`, `#new orders`, `#employment`

---

<a id="item-finance-news-7"></a>
### [HKEX proposes extended trading sessions in discussion paper](https://news.rthk.hk/rthk/ch/component/k2/1880210-20261203.htm) ⭐️ 7.0/10

Hong Kong Exchanges and Clearing \(HKEX\) has proposed adding a 6–9am morning session and a 6pm–1am evening session to Hong Kong securities trading in a discussion paper, while keeping the existing pre-opening, continuous \(including lunch\) and closing-auction sessions unchanged.

rss · RTHK Finance · Dec 3, 10:07

**「Background」** HKEX said near all-day trading would require broad changes across trading, market surveillance, issuer disclosure, settlement and Stock Connect, so it favors a phased approach for now.

**「Impact」** If adopted, the extra sessions could affect liquidity concentration and price formation for Hong Kong-listed stocks and Stock Connect users, and would require settlement and issuer-disclosure arrangements to adapt.

**Tags**: `#HKEX`, `#Trading Hours`, `#Market Structure`, `#Consultation Paper`, `#Hong Kong Equities`

---

<a id="item-finance-news-8"></a>
### [PBOC to Conduct RMB800bn Three-Month Outright Reverse Repo](https://news.rthk.hk/rthk/ch/component/k2/1880209-20261203.htm) ⭐️ 7.0/10

The People&\#x27;s Bank of China said it will conduct an RMB800 billion three-month outright reverse repo operation tomorrow, a net injection of RMB300 billion against maturities. A Reuters count put RMB1.1 trillion of such instruments maturing in December.

rss · RTHK Finance · Dec 3, 09:51

**「Background」** An outright reverse repo is a PBOC tool that injects cash into banks for a fixed term; Bloomberg calculated in November that the PBOC would withdraw a net RMB300bn through the same tool that month, its first such drain since June.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-11-16/pboc-withdraws-medium-term-funds-in-warning-sign-to-easing-bets">PBOC Drains Medium-Term Funds in Warning Sign to... - Bloomberg</a></li>

</ul>
</details>

**Tags**: `#PBOC`, `#reverse repo`, `#China liquidity`, `#monetary policy`, `#money markets`

---

<a id="item-finance-news-9"></a>
### [Syria’s finance minister reportedly refuses to repay Iran and Russia debts](https://telegram.me/pelosi3/30648) ⭐️ 7.0/10

Syria’s finance minister reportedly told a parliamentary hearing that Damascus does not recognize its debts to Iran and Russia as legitimate and will not pay them, saying it recognizes only about $4.8–4.9bn in public debt. He did not disclose the amount owed to the two countries and said a final decision is expected in 2027; Syrian media estimates put total external debt at about $22.3bn, with more than $17bn linked to Iran and Russia.

telegram · pelosi3 · Dec 3, 07:54

**「Background」** The dispute concerns Assad-era obligations: Iran and Russia were among the regime’s most important financial and military backers during the civil war, with Iran’s share alone estimated at almost $17bn, while the roughly $4.9bn Damascus now acknowledges excludes those obligations.

**「Debt holders and Syria&\#x27;s budget」** If Damascus maintains the refusal, Iran and Russia would have to absorb an estimated shortfall of more than $17bn in claims, while Syria’s roughly $48bn economy and $10bn 2026 budget would be shielded from those obligations.

<details><summary>References</summary>
<ul>
<li><a href="https://www.jpost.com/middle-east/article-917033">Syria refuses to pay back Assad-era debts to Russia , Iran</a></li>
<li><a href="https://www.moonofalabama.org/2026/12/iran-open-thread-2026-270.html">Iran Open Thread 2026 -270 – Moon of Alabama</a></li>
<li><a href="https://www.jpost.com/middle-east/article-917033">Syria refuses to pay back Assad-era debts to Russia , Iran</a></li>
<li><a href="https://sana.sy/en/economic/2363864/">Syria sets debt and deficit limits, forecasts 12.8% growth in 2026</a></li>
<li><a href="https://npasyria.com/en/144250/">Syria rejects debts to Russia and Iran , minister says</a></li>

</ul>
</details>

**Tags**: `#Syria sovereign debt`, `#Iran-Russia debt`, `#debt repudiation`, `#public finance`, `#Middle East economy`

---

<a id="item-finance-news-10"></a>
### [US Jobless Claims Fall to 181,000, Lowest Since 1969](https://telegram.me/pelosi3/30662) ⭐️ 7.0/10

U.S. initial jobless claims fell to 181,000 for the week of Nov. 28, below the 195,000 expected and the prior 191,000, marking the lowest level since 1969, according to a Telegram post.

telegram · pelosi3 · Dec 3, 13:41

**「Background」** Initial claims are weekly applications for state unemployment benefits and serve as an early gauge of layoffs; Reuters said the last comparable low was in May 1969.

<details><summary>References</summary>
<ul>
<li><a href="https://www.reuters.com/world/us/us-weekly-jobless-claims-decline-further-2026-12-03/">US labor market resilient as weekly jobless claims drop to 57 ...</a></li>

</ul>
</details>

**Tags**: `#US labor market`, `#initial jobless claims`, `#economic data`, `#macroeconomic indicators`

---