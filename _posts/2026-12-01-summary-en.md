---
layout: default
title: "Horizon Summary: 2026-12-01 (EN)"
date: 2026-12-01
lang: en
---

> From 167 items, 32 important content pieces were selected

---

**Technology News**
1. [Homomorphic-encrypted Llama 3.1 8B runs at 1.7 tokens per second](#item-tech-news-1) ⭐️ 8.0/10
2. [Galactic quasi-polynomial quantum algorithms for integral and module lattices](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic Delays Next-Gen Claude Training as OpenAI Urges Superintelligence Limits](#item-tech-news-3) ⭐️ 8.0/10
4. [OpenAI Policy Essay Calls for Human Control of Superintelligence](#item-tech-news-4) ⭐️ 7.0/10
5. [Cloudflare Releases Clairic System One Extraction Models as Open-Weight](#item-tech-news-5) ⭐️ 7.0/10
6. [Nvdriver claims clean-room Rust driver for Nvidia Linux GPUs](#item-tech-news-6) ⭐️ 7.0/10
7. [LLMs Weaken Papers as Signals of Understanding, Blog Argues](#item-tech-news-7) ⭐️ 7.0/10
8. [Anthropic Lattice-Crypto Findings: No Practical Break, Quantum Caveats](#item-tech-news-8) ⭐️ 7.0/10
9. [Netflix details GlowNet for low-fidelity to HDR conversion](#item-tech-news-9) ⭐️ 7.0/10
10. [USB2shell shows root on Linux via crafted USB plug-in](#item-tech-news-10) ⭐️ 7.0/10
11. [Dario Amodei&\#x27;s Part 2 Essay Argues for Pacing the AI Frontier](#item-tech-news-11) ⭐️ 7.0/10
12. [China expands robot export controls, targeting heavy robots and integrated joints](#item-tech-news-12) ⭐️ 7.0/10
13. [Anthropic Delays Next Model Pretraining Six Weeks for Safety Work](#item-tech-news-13) ⭐️ 7.0/10
14. [OpenAI sues Apple, alleging stolen secrets and blocked suppliers](#item-tech-news-14) ⭐️ 7.0/10
15. [Amazon unveils Quick Docs and Quick Sheets to challenge Microsoft Office](#item-tech-news-15) ⭐️ 7.0/10
16. [Valve cancels February Steam Next Fest amid review backlog and demo surge](#item-tech-news-16) ⭐️ 7.0/10
17. [Ghana Central Bank Limits Withdrawals After Cyberattack](#item-tech-news-17) ⭐️ 7.0/10
18. [Anthropic posts four lattice-crypto papers from unreleased Claude; reviewers say standards hold](#item-tech-news-18) ⭐️ 7.0/10
19. [Anthropic Publishes Four Lattice-Cryptography Papers, Says No Practical Threat to PQC Standards](#item-tech-news-19) ⭐️ 7.0/10
20. [Cursor Reportedly Rebranded as Grok Build After Rewrite](#item-tech-news-20) ⭐️ 7.0/10
21. [NVIDIA to Require Fleet Intelligence Checks for Non-US Cloud Providers](#item-tech-news-21) ⭐️ 7.0/10
22. [OpenAI Proposes Adjustable Capability Limits for Superintelligence](#item-tech-news-22) ⭐️ 7.0/10

**Technology Blog**
1. [To Use AI Well, Be Disagreeable](#item-tech-blog-1) ⭐️ 6.0/10
2. [Linux usb2shell: A USB insertion can yield root](#item-tech-blog-2) ⭐️ 5.0/10
3. [File Browser Archives as File Browser Quantum Reaches 2.0](#item-tech-blog-3) ⭐️ 5.0/10

**Financial News**
1. [China to Require Licenses for Exports of Large Humanoid Robots](#item-finance-news-1) ⭐️ 7.0/10
2. [Thames Water lenders submit last-ditch rescue plan](#item-finance-news-2) ⭐️ 7.0/10
3. [Nevis offers ‘Destiny’ project court system and tax exemptions](#item-finance-news-3) ⭐️ 7.0/10
4. [Eni reportedly moves ahead with floating LNG project in Argentina](#item-finance-news-4) ⭐️ 7.0/10
5. [Morgan Stanley: China home-price correction may accelerate](#item-finance-news-5) ⭐️ 7.0/10
6. [Nscale signs AI compute leases with Tencent and ByteDance under US review](#item-finance-news-6) ⭐️ 7.0/10
7. [China extends visa-free entry for France and 48 other countries to end-2028](#item-finance-news-7) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Homomorphic-encrypted Llama 3.1 8B runs at 1.7 tokens per second](https://bel.belfortlabs.com/) ⭐️ 8.0/10

A Belfort Labs project page reports homomorphic-encrypted inference on Llama 3.1 8B at 1.7 tokens per second. The figure is the central claimed capability; the supplied material provides no independent benchmark, hardware details, accuracy measurement, or latency breakdown, so it is best treated as a demonstration rather than a verified production result. The work targets privacy-preserving inference for developers weighing encrypted cloud processing against local hosting or confidential computing.

hackernews · solyin · Nov 30, 22:27 · [Discussion](https://news.ycombinator.com/item?id=50707490)

**「What FHE inference means」** Fully homomorphic encryption \(FHE\) lets a server compute directly on encrypted data and return an encrypted result, so the machine running the model never sees the plaintext prompt or output; the decryption key stays with the client. Llama 3.1 8B is Meta&\#x27;s open-weight 8-billion-parameter model, distributed in instruct-tuned form through repositories such as Hugging Face and commonly run on local hardware. Applying FHE to a model at that scale, rather than to small algebraic workloads, is what makes the reported throughput figure the central number here.

**「Impact」** At 1.7 tokens per second, generating a 100-token response would take roughly 59 seconds before network overhead, so this setup is more plausible for privacy-sensitive asynchronous or batch work than for responsive chat. Users also need to account for the provider still learning each message&\#x27;s length, a limitation raised in the comments.

**「Community discussion」** Commenters welcomed the demonstration but questioned its practicality: one expected better throughput and doubted FHE would scale efficiently to larger mixture-of-experts models, while another argued confidential computing offers reasonably comparable confidentiality when providers supply a strong attestation trail. Another commenter noted that the model provider still learns each message&\#x27;s length, which a malicious provider could exploit, and asked why matrix-heavy LLM inference carries a high FHE penalty.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/unsloth/Meta-Llama-3.1-8B-Instruct">unsloth/Meta- Llama - 3 . 1 - 8 B -Instruct · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#homomorphic encryption`, `#privacy-preserving ML`, `#Llama 3.1`, `#FHE inference`, `#confidential computing`

---

<a id="item-tech-news-2"></a>
### [Galactic quasi-polynomial quantum algorithms for integral and module lattices](https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf) ⭐️ 8.0/10

A paper posted in the anthropics/formal-math repository presents galactic quasi-polynomial quantum algorithms for integral and module lattices. Its running-time bounds are asymptotic, and a commenter quotes the paper&\#x27;s caveat that the algorithms are not practical for the parameter sets of ML-KEM and ML-DSA. The paper appears in a four-paper lattice release that includes a Lean 4 formalization, according to a commenter who linked the repository directory.

hackernews · Skrillor · Nov 30, 23:00 · [Discussion](https://news.ycombinator.com/item?id=50707904)

**「Background」** Anthropic published the lead paper as part of a four-paper theoretical release on lattice cryptography dated Nov. 30, 2026; external coverage describes the result as AI-discovered, previewed by Scott Aaronson, and evaluated by the Cryptography Incident Review Group \(CIRG\). The “galactic” label qualifies the asymptotic running-time bounds rather than claiming a practical break of deployed ML-KEM or ML-DSA parameter sets.

**「Practical impact」** For organizations deploying ML-KEM or ML-DSA, the result does not justify changing parameters or delaying migration: Cloudflare assessed that attacking either scheme with this approach would be orders of magnitude slower than the best known classical attacks, and the paper&\#x27;s running-time bounds are asymptotic.

**「Community Discussion」** Commenters focused on the gap between the theoretical result and near-term cryptography, with one quoting the paper&\#x27;s &\#x27;galactic&\#x27; caveat and another linking related Hacker News threads on Anthropic&\#x27;s lattice-cryptography findings. One commenter described the proof as 283 pages and contrasted it with 2015-era RNN-generated LaTeX, while another argued Anthropic should publish more technical AI papers instead of work outside that field.

<details><summary>References</summary>
<ul>
<li><a href="https://quantumcomputingreport.com/anthropic-publishes-ai-discovered-quasi-polynomial-quantum-algorithm-for-structured-lattices/">Anthropic Publishes AI-Discovered Quasi-Polynomial Quantum ...</a></li>
<li><a href="https://aiweekly.co/alerts/anthropics-quantum-lattice-attack-lands-but-at-galactic-scale">Anthropic&#x27;s quantum lattice attack lands, but at &#x27;galactic ...</a></li>
<li><a href="https://blog.cloudflare.com/pq-is-still-safe/">Post- quantum cryptography is still safe | Cloudflare Blog</a></li>
<li><a href="https://thehackernews.com/2026/12/anthropics-ai-discovers-new-attack-on.html">Claude AI Finds Quantum Attack on ML - KEM and ML - DSA Math, but...</a></li>

</ul>
</details>

**Tags**: `#quantum algorithms`, `#lattice cryptography`, `#Lean 4`, `#formal verification`, `#research paper`

---

<a id="item-tech-news-3"></a>
### [Anthropic Delays Next-Gen Claude Training as OpenAI Urges Superintelligence Limits](https://www.ifanr.com/1696778?utm_source=rss&amp;utm_medium=rss&amp;utm_campaign) ⭐️ 8.0/10

Anthropic has pushed pretraining of its next-generation Claude model from November to January—a delay of at least six weeks—and plans to move more than 100 technical staff from capability research to safety work, according to CEO Dario Amodei. Amodei said the delay is a voluntary tightening of safety standards, not a response to a specific incident, and that Anthropic would extend it if work on model-weight security and alignment did not meet expectations by January. In an essay titled “We Must Pace the Frontier, Part 2,” Amodei proposed five legislative principles for frontier AI, including a 60-to-90-day waiting period before a newly trained frontier model can be used to improve future frontier models, plus authority for regulators to halt training. On the same day, OpenAI CEO Sam Altman and President Greg Brockman called for shared safety standards for superintelligence and limits on how far it may exceed human intelligence; OpenAI said it had paused training and evaluation of its most powerful model in September for safety research.

rss · iFanr · Nov 30, 22:16

**「Background」** Amodei&\#x27;s earlier essay, &quot;We Must Pace the Frontier,&quot; argued that recursive self-improvement — AI systems increasingly used to conduct AI research — was already starting to happen across the industry, including at Anthropic, and that left unchecked it could outrun humans&\#x27; ability to understand and control these systems. The new post is explicitly a Part 2, moving from that diagnosis to an outline of possible frontier AI legislation built on five principles: risk assessment requirements, testing and auditing, embedded evaluators, speed limits to prevent full recursive self-improvement, and pacing the frontier itself. Business Insider characterized the proposal as &quot;speed limits&quot; plus a &quot;traffic cop&quot; to keep frontier labs researching at a safe pace.

**「What it changes for builders」** Teams planning around a next-generation Claude release should treat January as the earliest possible date rather than a commitment: Anthropic moved pretraining from November to January, says it will extend the delay further if weight-security and alignment work falls short, and has shifted more than 100 engineers off capability teams, so product and integration roadmaps built on the previous cadence need a fallback. The company&\#x27;s self-imposed rule also bars using any newly trained frontier model for capability research for 14 days after training — shorter than the 60 to 90 days it wants legislators to mandate. On the OpenAI side, the proposed standard would make demonstrating adequate safeguards a precondition for crossing each new capability threshold, which if adopted as an industry norm would add a safety gate to model release schedules.

<details><summary>References</summary>
<ul>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier-part-2">Dario Amodei — We Must Pace the Frontier, Part 2</a></li>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier">We Must Pace the Frontier - Dario Amodei</a></li>
<li><a href="https://www.businessinsider.com/dario-amodei-essay-pacing-frontier-part-2-speed-limits-rsi-2026-11">8 Takeaways From Dario Amodei&#x27;s New AI Essay - Business Insider</a></li>
<li><a href="https://openai.com/index/people-must-remain-in-control-of-the-future/">People must remain in control of the future | OpenAI</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#AI regulation`, `#Anthropic`, `#OpenAI`, `#frontier models`

---

<a id="item-tech-news-4"></a>
### [OpenAI Policy Essay Calls for Human Control of Superintelligence](https://openai.com/index/people-must-remain-in-control-of-the-future/) ⭐️ 7.0/10

OpenAI published a policy essay arguing that people must remain in control of advanced AI. According to a passage quoted in the discussion, the essay proposes two principles: evolving limits on how intelligent superintelligence becomes relative to people, and required demonstrations that sufficient safeguards are in place before progress past successive capability thresholds. It is an advocacy position rather than a shipped product, technical result, or binding rule.

hackernews · j4mie · Nov 30, 18:49 · [Discussion](https://news.ycombinator.com/item?id=50704063)

**「What the essay proposes」** The piece is a policy statement rather than a product or research release: OpenAI presents it as a starting point for shared AI safety standards and proposes two principles — evolving limits on how intelligent superintelligence becomes relative to people, and a requirement that progress past successive capability thresholds come with demonstrated safeguards. The argument concerns &quot;superintelligence,&quot; a hypothetical system substantially more capable than humans, and its threshold approach assumes capability can be measured in stages that would trigger stricter obligations.

**「Impact」** If adopted by regulators or frontier labs, the second principle would create a gate before advancing past capability thresholds: developers would need to show adequate safeguards, which could delay releases and shift compliance work onto frontier labs. As published, the essay does not itself impose such a requirement.

**「Community discussion」** Commenters disputed both the risk framing and the essay&\#x27;s implications. tmsh argued the larger danger is decentralized misuse outrunning defensive AI and called for stronger institutions, while tomrod, a self-described closed-AI skeptic, said the principles resemble a regulatory moat for big providers; CuriouslyC called for nationalizing industrial-scale compute.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/people-must-remain-in-control-of-the-future/">People must remain in control of the future | OpenAI</a></li>
<li><a href="https://linux.do/t/topic/3277296">民众必须始终掌控未来 | OpenAI - 前沿快讯 - LINUX DO</a></li>

</ul>
</details>

**Tags**: `#AI governance`, `#OpenAI`, `#superintelligence`, `#AI safety`, `#regulation`

---

<a id="item-tech-news-5"></a>
### [Cloudflare Releases Clairic System One Extraction Models as Open-Weight](https://blog.cloudflare.com/open-clairic/) ⭐️ 7.0/10

Cloudflare has made its Clairic System One document-extraction models available as open-weight models under an Apache license. The release covers document extraction for developers who want to run or adapt the models themselves, but the supplied material does not give model sizes, versions, benchmark results, or weight-download details. Commenters welcomed the Apache license while raising questions about pricing and about whether the models can extract an unknown number of objects, such as all line items on a receipt.

hackernews · reddmachine · Dec 1, 03:08 · [Discussion](https://news.ycombinator.com/item?id=50710269)

**「Background」** Clairic is Cloudflare&\#x27;s System One extraction model: it returns typed values from text or up to four images and computes or forecasts without generating prose, while the related Clef model selects from preset options. Cloudflare had previously said it intended to publish Clairic with open weights, but as of 20 October 2026 its Hugging Face organization listed only Clef, Clef-flash and Clef-omni source, with no release date or license given; the current release makes Clairic and Clairic-flash open-weight as Clairic graduates from preview.

**「Deployment and validation impact」** Developers can download and self-host the open-weight Clairic extraction models, giving teams an alternative to the hosted Workers AI preview for document-extraction workloads. Cloudflare&\#x27;s comparisons with Liquid AI D1.2 and Scaledown Extract are self-reported, so adopters should benchmark accuracy on their own documents before replacing existing OCR or extraction pipelines.

**「Community Discussion」** Commenters welcomed the Apache license but debated cost and accuracy: one reported that the original Clairic preview was meaningfully worse than Scaledown, while a re-run found them comparable but Clairic Flash and Full 2x and 5x more expensive, and another said the price was more than double Jev&\#x27;s. A separate user said Clairic does not appear to handle extraction of an unknown number of objects, such as every unique item on a receipt, while others described custom local OCR pipelines that combine layout detection with specialized table and text models.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/open-clairic/">An updated Clairic and Clairic -flash are now open - weight , from the...</a></li>
<li><a href="https://www.anchorterminal.com/tools/cloudflare-clairic">Clairic review (2026): pricing, alternatives and grade B</a></li>
<li><a href="https://lmspeed.net/model/clairic">Cloudflare Clairic API Pricing &amp; Benchmarks | LMSpeed</a></li>
<li><a href="https://blog.cloudflare.com/open-clairic/">An updated Clairic and Clairic-flash are now open-weight ...</a></li>
<li><a href="https://developers.cloudflare.com/workers-ai/models/clairic/">clairic - Cloudflare AI docs</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#document extraction`, `#OCR`, `#Cloudflare`, `#model licensing`

---

<a id="item-tech-news-6"></a>
### [Nvdriver claims clean-room Rust driver for Nvidia Linux GPUs](https://github.com/QuixiAI/nvdriver) ⭐️ 7.0/10

A GitHub project called Nvdriver describes itself as a clean-room, open-source Rust driver for Nvidia GPUs in the Linux kernel. The posting attracted Hacker News discussion, but the available description does not specify supported GPU models, kernel-version requirements, a release version, or confirmed working functionality. It should therefore be treated as a claimed project rather than a demonstrated replacement for existing Nvidia drivers.

hackernews · rreyes1979 · Nov 30, 12:24 · [Discussion](https://news.ycombinator.com/item?id=50698903)

**「Background」** A kernel driver is the software layer Linux uses to operate hardware, and a clean-room driver is developed without copying the vendor&\#x27;s proprietary source. Nvdriver describes itself as a \`\#\!\[no\_std\]\` Rust driver intended as a drop-in replacement for NVIDIA&\#x27;s proprietary kernel driver, aiming to keep existing NVIDIA applications and companion modules working.

**「Impact」** For Linux users and kernel developers, the practical consequence is that compatibility cannot yet be assessed from the available description: without a supported-hardware list, build instructions, or feature scope, would-be testers lack the details needed to evaluate it against a specific Nvidia card.

**「Community Discussion」** Commenters are split on feasibility and novelty: one developer who worked on AMD GPU drivers questioned how a clean-room effort could recover undocumented hardware controls, while another asked how Nvdriver differs from Nvidia&\#x27;s existing open GPU kernel modules and whether the remaining proprietary parts are in user space. Others described interest in using such a driver with older GV100 cards and argued that LLM agents can now reach parity on well-measured driver tasks.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/QuixiAI/nvdriver">GitHub - QuixiAI / nvdriver · GitHub</a></li>
<li><a href="https://www.youtube.com/watch?v=UdY0JIIA_kA">Nvdriver : The Open-Source Rust Driver for Nvidia GPUs - YouTube</a></li>

</ul>
</details>

**Tags**: `#Rust`, `#Linux kernel`, `#Nvidia GPU drivers`, `#open source`, `#clean-room reverse engineering`

---

<a id="item-tech-news-7"></a>
### [LLMs Weaken Papers as Signals of Understanding, Blog Argues](https://lemire.me/blog/2026/11/30/writing-a-paper-is-no-longer-a-signal/) ⭐️ 7.0/10

A blog post argues that, for academic reviewers and engineering organizations, a paper or technical document is no longer a reliable signal that its author understands the material, because LLM-assisted writing makes polished prose cheap to produce. The post treats this as a broad erosion of signal value rather than a measured finding; the supplied material provides no data quantifying how often LLM assistance changes a document’s substance or accuracy.

hackernews · zdw · Nov 30, 21:27 · [Discussion](https://news.ycombinator.com/item?id=50706635)

**「Why papers carried signal」** Written artifacts have long served as proxies for authorial understanding precisely because producing them was expensive. Daniel Lemire, an editor of a well-established journal, frames the current shift against that baseline: a highly productive professor might write about five solid manuscripts a year, and even the outliers publishing 30 or 50 rarely wrote them all, with names added for funding or lab leadership instead. He pairs that history with the weekly manuscript counts he now receives, which is the comparison the argument rests on.

**「Impact」** For peer reviewers and engineering managers, the practical consequence is that a clean document is a weaker proxy for competence; commenters describe shifting evaluation toward direct questioning because LLM-assisted artifacts can look polished yet collapse under scrutiny.

**「Community Discussion」** A computer-science reviewer on two top-conference program committees reported that across roughly 30 submissions this year, typos and grammar mistakes had nearly vanished while many papers became “essentially incomprehensible,” suggesting heavy LLM use without corresponding understanding. An industry commenter described the same pattern for design documents, saying they no longer reliably mark the move to senior engineer because they can be generated without understanding and “fall apart under scrutiny.”

<details><summary>References</summary>
<ul>
<li><a href="https://lemire.me/blog/2026/11/30/writing-a-paper-is-no-longer-a-signal/">Writing a paper is no longer a signal – Daniel Lemire&#x27;s blog</a></li>
<li><a href="https://lemire.me/blog/author/lemire/">Daniel Lemire – Daniel Lemire&#x27;s blog</a></li>

</ul>
</details>

**Tags**: `#LLMs`, `#academic publishing`, `#peer review`, `#software engineering careers`, `#AI and society`

---

<a id="item-tech-news-8"></a>
### [Anthropic Lattice-Crypto Findings: No Practical Break, Quantum Caveats](https://cirg.org/statements/1/) ⭐️ 7.0/10

An initial assessment of Anthropic&\#x27;s lattice-cryptography findings says the work concerns possible quantum attacks on hypothetical larger post-quantum schemes, not a practical break of currently deployed systems. It notes no practical break today and identifies some post-quantum alternatives as unaffected.

hackernews · nwcs · Nov 30, 22:55 · [Discussion](https://news.ycombinator.com/item?id=50707834)

**「Background」** ML-KEM and ML-DSA are the NIST post-quantum standards built on structured lattices, and organizations have been migrating to them. Anthropic&\#x27;s four theoretical papers, released in late November 2026, described a quantum algorithm that attacks the math behind those schemes faster than any known method, but only at key sizes far larger than those used in real-world deployments — which is why CIRG&\#x27;s November 30 assessment recommended that organizations continue migrating to post-quantum cryptography.

**「What changes for implementers」** The finding bears on structured \(module\) lattices, the family underlying ML-KEM and ML-DSA, so the concrete follow-up is a revision of the security estimates used to size those parameters rather than an emergency migration — coverage states cryptographers still consider both standards safe as deployed. Teams standardizing or deploying post-quantum cryptography should therefore track updated attack-complexity figures for module lattices and keep the reported unaffected unstructured-lattice or alternative schemes in their contingency planning.

**「Community Discussion」** Commenters described the result as a theoretical &quot;galactic algorithm&quot; that cannot be run today because no cryptographically relevant quantum computer exists, while noting that other post-quantum algorithms remain unaffected. Another commenter argued the precise issue is that an assumption about structured lattices resisting asymptotic quantum shortcuts was weakened, not that a NIST security target was broken.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cyberkendra.com/2026/12/anthropic-lattice-papers-quantum-attack-ml-kem.html">Anthropic Lattice Papers: Quantum Attack on ML-KEM Math</a></li>
<li><a href="https://xenospectrum.com/en/cirg-quantum-lattice-cryptography/">Anthropic&#x27;s Claude Finds Quantum Lattice Algorithm, but ...</a></li>
<li><a href="https://casrai.org/news/anthropic-post-quantum-lattice-cryptography-research-nist-standards-2026">Anthropic Lattice Cryptography &amp; NIST PQC Safety — CASRAI</a></li>
<li><a href="https://cybersecuritynews.com/claude-post-quantum-cryptography-attack/">Anthropic&#x27;s Claude Discovers Theoretical Attack on NIST Post ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/01/anthropic-ai-math-security-shortcut.html">Anthropic finds vulnerable cryptography standards, but pose ...</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#lattice cryptography`, `#quantum computing`, `#cryptography`, `#security`

---

<a id="item-tech-news-9"></a>
### [Netflix details GlowNet for low-fidelity to HDR conversion](https://netflixtechblog.com/how-netflix-turns-low-fidelity-media-into-production-grade-hdr-with-glownet-a13b8b1ae8da) ⭐️ 7.0/10

Netflix&\#x27;s tech blog describes GlowNet, an approach for turning low-fidelity media into production-grade HDR video. The supplied item provides no model architecture, video-quality measurements, release version, or public availability, so the post should be read as a vendor description rather than an independently verified result. Commenters asked whether GlowNet can be used outside a Netflix production and noted that the post includes no download or test link.

hackernews · mfrw · Nov 30, 18:56 · [Discussion](https://news.ycombinator.com/item?id=50704184)

**「Background」** GlowNet is a Netflix Studios production tool rather than a public download: Netflix&\#x27;s user guide describes Glownet 3 as a production-grade fidelity engine for Netflix Studio productions that expands color gamut, dynamic range, and bit depth—and optionally upscales—in one pass. A report on Netflix&\#x27;s engineering post adds that GlowNet takes compressed 8-bit SDR video and reconstructs 16-bit HDR in ACES2065-1, the format used in post-production studios.

**「Impact」** As described, GlowNet has no stated download, API, or licensing path for non-Netflix users, so external teams cannot test it on their own low-fidelity footage. A commenter instead pointed to Runway&\#x27;s Ruby as an existing tool used by filmmakers, indicating demand for accessible alternatives.

**「Community Discussion」** Commenters focused on access and alternatives: one asked whether GlowNet can be used without a Netflix production and noted the absence of a download or test link, while another cited Runway&\#x27;s Ruby as a comparable tool already used by filmmakers. Others described practical upscaling needs, including brightening videos from elderly users and restoring pixelated 2012 game footage, and one raised concern that automatic enhancement could become the default before viewers see original footage.

<details><summary>References</summary>
<ul>
<li><a href="https://partnerhelp.netflixstudios.com/hc/en-us/articles/52223799452691-Content-Hub-Tool-Library-Glownet-User-Guide">Content Hub - Tool Library - Glownet User Guide – Netflix</a></li>
<li><a href="https://tproger.ru/news/netflix-nauchil-glownet-prevrashhat-8-bitnyj-sdr-v-hdr-dlya-prodakw">Netflix научил GlowNet превращать 8-битный SDR в HDR для...</a></li>

</ul>
</details>

**Tags**: `#HDR video`, `#video upscaling`, `#machine learning`, `#media infrastructure`, `#Netflix`

---

<a id="item-tech-news-10"></a>
### [USB2shell shows root on Linux via crafted USB plug-in](https://usb2shell.com/) ⭐️ 7.0/10

USB2shell is a public demonstration of gaining root on Linux by plugging in a crafted USB device. Discussion describes it as a SCSI-driver exploit rather than only BadUSB-style keyboard or mouse impersonation, with a commenter reporting that it works even when the machine is locked or no one is logged in. Commenters also say the flaw was fixed in Linux 7.2.8 and that systems on maintained, recently updated distributions likely already carry the fix; those patching details come from the discussion, not supplied project documentation.

hackernews · matanyall · Nov 30, 21:26 · [Discussion](https://news.ycombinator.com/item?id=50706614)

**「Background」** The demo exploits CVE-2026-98232, a stack out-of-bounds bug in the Linux SCSI core&\#x27;s scsi\_cdl\_enable\(\) that is reached while the kernel automatically scans a newly connected USB storage device. According to the project, Linux 6.5 and later is affected, and fixes shipped in 6.6.158, 6.12.112, 6.18.54, 7.2.8 and 7.3.

**「Impact」** The practical consequence is that a brief physical plug-in can be enough to escalate to root, so screen locking or logging out is not a sufficient defense against an attacker with USB access, according to the discussion. Defenders should verify that their kernel includes the reported fix—commenters cite Linux 7.2.8—and limit or isolate USB ports where physical access is untrusted.

**「Community discussion」** Commenters push back on dismissing the attack as a routine rubber-ducky-style input spoof, emphasizing that it exploits the SCSI driver and can yield root from brief physical access, though it is not remote. Others note that maintained distributions may already be patched, while one commenter points to Qubes OS&\#x27;s disposable USB VM as a way to contain kernel USB-handling exploits.

<details><summary>References</summary>
<ul>
<li><a href="https://usb2shell.com/">usb 2 shell : Root on Linux from a USB Plug-In ( CVE -2026-98232)</a></li>

</ul>
</details>

**Tags**: `#Linux security`, `#USB attacks`, `#privilege escalation`, `#kernel vulnerabilities`, `#physical access`

---

<a id="item-tech-news-11"></a>
### [Dario Amodei&\#x27;s Part 2 Essay Argues for Pacing the AI Frontier](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐️ 7.0/10

Dario Amodei published “We Must Pace the Frontier, Part 2,” an essay arguing that frontier AI development should be paced and that pausing models is on the table. The supplied material frames it as opinion and policy commentary, not a shipped capability or independently measured result, and does not include the essay&\#x27;s specific thresholds, timelines, or enforcement mechanism. It drew a large Hacker News discussion about AI safety, slowdown proposals, and competition among frontier labs.

hackernews · denysvitali · Nov 30, 13:35 · [Discussion](https://news.ycombinator.com/item?id=50699609)

**「Background」** Part 2 is a follow-up to Amodei&\#x27;s earlier &quot;We Must Pace the Frontier&quot; essay; a secondary account says it repeats his call to slow AI development. A separate report says the essay coincided with Anthropic delaying pretraining of its next frontier model by at least six weeks—moving a November start to January—to strengthen weight security and alignment first.

**「Community Discussion」** Commenters disagreed sharply about whether voluntary pacing could work: one described adding a slowdown feature to the GoModel AI gateway as a practical way to discourage expensive model use, while others argued that labs outside Anthropic and OpenAI have little reason to agree and that announced pauses have been followed by new model releases. One commenter also questioned the existential-risk framing and asked for plausible fiction that lays out a concrete failure sequence.

<details><summary>References</summary>
<ul>
<li><a href="https://dailycaller.com/2026/11/30/dario-amodei-follow-up-essay-pace-artificial-intelligence/">‘Pace The Frontier, Part 2’: Anthropic CEO Says ‘No One ...</a></li>
<li><a href="https://explainx.ai/blog/dario-amodei-pace-frontier-part-2-six-week-pretraining-delay-november-2026">Anthropic Delays Next Model Six Weeks: Amodei Essay ...</a></li>

</ul>
</details>

**Tags**: `#AI governance`, `#AI safety`, `#frontier models`, `#Anthropic`, `#tech industry competition`

---

<a id="item-tech-news-12"></a>
### [China expands robot export controls, targeting heavy robots and integrated joints](https://arstechnica.com/gadgets/2026/11/chinas-new-export-rules-may-block-us-access-to-robotics-hardware/) ⭐️ 7.0/10

China’s Ministry of Commerce announced on November 30 that expanded export controls on robots and robotics hardware and software will take effect by the end of the year, potentially limiting foreign access to Chinese-made robotics components. The controls cover dual-use items including legged and wheeled robots weighing more than 65 kg without the battery, as well as robots with radio or satellite communications, extreme-temperature operation, or specified speed, range, jumping, and climbing capabilities. They also target integrated joints used in robotic arms and legs, a component category that could affect U.S. companies such as Tesla, which relies heavily on Chinese-made parts for its Optimus humanoid robot. The announcement sets out the scope and timing but does not establish that access has already been blocked.

rss · Ars Technica · Nov 30, 22:07

**「Background」** Dual-use export controls cover items that can have both civilian and military applications, and China’s November 30 notice places certain robots and robotics technologies in that category. The measure, due to take effect by year’s end, names complete legged and wheeled robots above specified weight and performance thresholds as well as integrated joints used in robotic arms and legs.

**「Impact」** Buyers outside China of qualifying legged robots, high-torque integrated joints, or related software will face new licensing and customs requirements from December 29, 2026, so procurement teams should verify whether specific hardware falls under Announcement No. 63 and secure licenses before placing orders.

<details><summary>References</summary>
<ul>
<li><a href="https://casrai.org/news/china-mofcom-announcement-63-legged-robots-export-controls-2026">China Legged Robot Export Controls: 2026 Rules — CASRAI</a></li>

</ul>
</details>

**Tags**: `#robotics`, `#export controls`, `#supply chain`, `#China`, `#hardware`

---

<a id="item-tech-news-13"></a>
### [Anthropic Delays Next Model Pretraining Six Weeks for Safety Work](https://arstechnica.com/ai/2026/11/anthropic-delays-ai-model-training-to-address-safety-self-improvement-concerns/) ⭐️ 7.0/10

Anthropic is delaying pretraining of its next frontier model by six weeks, moving the training cycle from November to January, CEO Dario Amodei said in a blog post. Amodei said the delay was proactive, not prompted by a specific security incident, and is meant to address newly identified internal security concerns, replace third-party dependencies with internally developed code, and meet a higher alignment and security standard. Dozens of technical employees have been reassigned indefinitely to alignment, security, monitoring, and safeguards work, with more than 100 others now making a similar internal move.

rss · Ars Technica · Nov 30, 17:22

**「Background」** Pretraining is the large-scale phase in which a frontier model learns from broad data before later alignment and deployment work. The delay follows CEO Dario Amodei&\#x27;s September argument that the AI industry may need to slow frontier-model development to address safety and alignment concerns; the new post turns that argument into a concrete scheduling decision.

**「Impact」** For teams tracking Anthropic&\#x27;s frontier-model cadence, the pretraining start moves from November to January and is tied to completion of internal security and dependency-replacement work. The post does not give a release date, so January should not be read as model availability.

**Tags**: `#AI safety`, `#Anthropic`, `#frontier models`, `#model training`, `#alignment`

---

<a id="item-tech-news-14"></a>
### [OpenAI sues Apple, alleging stolen secrets and blocked suppliers](https://arstechnica.com/tech-policy/2026/11/openai-says-apple-is-trying-to-crush-its-hardware-ambitions/) ⭐️ 7.0/10

OpenAI filed a lawsuit against Apple in a California court on Friday, accusing the iPhone maker of stealing its trade secrets and blocking its access to hardware suppliers to &quot;compete unfairly by any means available.&quot; The action responds to Apple&\#x27;s accusation this summer that OpenAI stole top-secret information and escalates a dispute over OpenAI&\#x27;s hardware ambitions. The two companies had partnered two years ago to embed ChatGPT in the iPhone; the supplied excerpt does not include the filing&\#x27;s specific claims, requested relief, or Apple&\#x27;s response.

rss · Ars Technica · Nov 30, 14:40

**「Background」** The dispute follows Apple’s lawsuit earlier this year accusing OpenAI of stealing trade secrets, including by allegedly poaching Apple employees, according to Reuters. OpenAI had signaled in October that it would file a counterclaim before bringing the suit on Friday, MacRumors reported.

**「Impact」** The dispute puts new strain on the ChatGPT-iPhone partnership and makes supplier access a central legal issue for OpenAI&\#x27;s hardware plans.

<details><summary>References</summary>
<ul>
<li><a href="https://www.reuters.com/technology/openai-countersues-apple-stealing-trade-secrets-ft-reports-2026-11-27/">OpenAI countersues Apple for stealing trade secrets | Reuters</a></li>
<li><a href="https://www.macrumors.com/2026/11/30/openai-apple-counterclaim/">OpenAI Accuses Apple of Stealing Hardware Secrets and ...</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#Apple`, `#hardware`, `#legal dispute`, `#trade secrets`

---

<a id="item-tech-news-15"></a>
### [Amazon unveils Quick Docs and Quick Sheets to challenge Microsoft Office](https://www.solidot.org/story?sid=86038) ⭐️ 7.0/10

Amazon has unveiled AI-assisted Quick Docs and Quick Sheets, word-processing and spreadsheet apps aimed at Microsoft Word and Excel, with Quick Slides also planned. The apps will be available online first, with native versions planned for HP devices under a partnership that runs lighter tasks locally on AI PCs and sends more complex requests to the cloud; they can import Microsoft Word, Excel and PowerPoint files and export to Microsoft formats. Quick Docs is due to enter preview in December, while Quick Sheets and Quick Slides are planned for preview in January 2027; enterprises can deploy the apps at no additional charge, but employees must subscribe to AWS Quick to use them. AWS vice president Swami Sivasubramanian said the apps were developed with AI-agent assistance; the report framed the move against Azure revenue reaching 72% of AWS revenue, up from 58% two years earlier.

rss · Solidot · Dec 1, 08:58

**「Background」** The new apps are part of AWS Quick, Amazon&\#x27;s AI workspace for work that is designed to let people and agents work together. A Quick subscription is the prerequisite for employees to use Quick Docs and Quick Sheets, even when an enterprise deploys the apps for its staff at no additional charge.

**「Impact」** Organizations can deploy the apps to employees at no extra deployment charge, but each user still needs an AWS Quick subscription, and native local execution is planned only for HP AI PCs. Office file import and export is the main compatibility bridge, while teams on other hardware would rely on the online versions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.aboutamazon.com/news/aws/aws-quick-ai-for-work">AWS Quick: One AI workspace for work, starting on your PC</a></li>

</ul>
</details>

**Tags**: `#Amazon`, `#AI productivity apps`, `#Microsoft Office`, `#AWS`, `#enterprise software`

---

<a id="item-tech-news-16"></a>
### [Valve cancels February Steam Next Fest amid review backlog and demo surge](https://www.solidot.org/story?sid=86037) ⭐️ 7.0/10

Valve has cancelled the February Steam Next Fest, citing a backlog of game reviews and a surge of demos submitted ahead of the event. Independent developers had reported that reviews that used to take 3–5 business days now take weeks, and Valve said the extra review load around Next Fest would worsen the problem. Valve said it is spending more time on improvements, but those measures will not be ready before February, and it will hire additional staff to handle the review surge. Valve did not mention generative AI in its announcement; the source links the influx of demos to AI-generated games and notes that the October 2026 Next Fest included 7,240 games, many using AI.

rss · Solidot · Dec 1, 07:43

**「Background」** Steam Next Fest is Valve’s recurring limited-time demo event, where developers post playable demos and players sample upcoming games. Its October 2026 edition included 7,240 games, many of which used AI; TechPowerUp reported that the event was inundated with AI-generated clones and low-effort titles, drawing a backlash that Valve had already begun responding to.

**「Impact on developers」** Developers who planned to use the February 2027 Steam Next Fest to build wishlists with a demo lose that scheduled visibility window; Showgamer notes the event normally runs three times a year, in February, June and October. TechPowerUp reports that Valve intends to rework much of the submission and review process for Next Fest, so studios should expect participation requirements to change before the next edition rather than assume the old process still applies.

<details><summary>References</summary>
<ul>
<li><a href="https://www.techpowerup.com/355348/steam-next-fest-february-2027-canceled-to-address-influx-of-games">Steam Next Fest February 2027 Canceled To Address Influx of ...</a></li>
<li><a href="https://www.techpowerup.com/355348/steam-next-fest-february-2027-canceled-to-address-influx-of-games">Steam Next Fest February 2027 Canceled To Address Influx of Games</a></li>
<li><a href="https://showgamer.com/en/news/9476-valve-otmenila-fevralskiy-festival-steam-next-fest-2027-nazvany-prichiny">Valve Cancels Steam Next Fest for February 2027, Reveals Three...</a></li>

</ul>
</details>

**Tags**: `#Steam Next Fest`, `#Valve`, `#AI-generated content`, `#content moderation`, `#game development`

---

<a id="item-tech-news-17"></a>
### [Ghana Central Bank Limits Withdrawals After Cyberattack](https://www.solidot.org/story?sid=86031) ⭐️ 7.0/10

Ghana&\#x27;s central bank temporarily restricted withdrawals from bank accounts and mobile wallets after a weekend cyberattack disrupted digital payments and account access. The report described the attackers as an “agent cluster” without confirming an identity, and the central bank and cybersecurity authorities said they were assessing the incident and working to restore services. Banks were required to extend opening hours to relieve pressure on affected institutions, and the central bank said customer funds had not been altered while transactions were being monitored.

rss · Solidot · Nov 30, 14:33

**「Background」** When digital payment channels are disrupted, a central bank can limit withdrawals to keep the remaining system stable while it checks whether balances or transaction records were compromised. In Ghana, the measure covers both bank accounts and mobile wallets, so the restriction reaches customers who rely entirely on phone-based payments.

**「Impact」** Customers who depend on mobile wallets or branch withdrawals face continued limits until the central bank restores services; banks have been told to extend hours, but no restoration timetable was given.

**Tags**: `#cybersecurity`, `#financial infrastructure`, `#mobile payments`, `#service outage`, `#Ghana`

---

<a id="item-tech-news-18"></a>
### [Anthropic posts four lattice-crypto papers from unreleased Claude; reviewers say standards hold](https://www.ifanr.com/1696846?utm_source=rss&amp;utm_medium=rss&amp;utm_campaign) ⭐️ 7.0/10

Anthropic published four lattice-cryptography papers produced with an unreleased Claude model, distributed as drafts to outside cryptographers and the US government, and the independent 21-member Cryptography Incident Review Group \(CIRG\) released a preliminary assessment alongside them; the article does not link the papers, so the results are reported secondhand. CIRG&\#x27;s read is that existing standards remain safe: the most-discussed paper proposes a quantum algorithm that beats known methods on some structured-lattice problems only once problem parameters grow very large, and at the parameter sizes used by current standards it is far slower than existing attacks, with even 2^1000 quantum operations falling well short of breaking the lowest security levels of ML-KEM and ML-DSA. Anthropic said the work lowered its long-term confidence in structured lattice cryptography, the basis of NIST&\#x27;s 2024 ML-KEM and ML-DSA standards, while the other three papers raised its confidence in unstructured lattices. The Information separately reported that OpenAI chief research officer Mark Chen asked internal researchers on November 12 to stop using company models, including unreleased internal ones, on integer factorization, discrete logarithms, lattice problems and Boolean satisfiability work that could lead to breaking cryptosystems.

rss · iFanr · Dec 1, 03:22

**「Background: lattice cryptography and the NIST standards」** Lattice cryptography is the main technical route of post-quantum cryptography: the first NIST post-quantum standards, published in 2024, include ML-KEM for key exchange and ML-DSA for digital signatures, and both rest on the hardness of structured lattice problems. That is the mathematical foundation the newly published papers examine. Crypto Briefing reported that Anthropic shared the results with several members of the Cryptography Incident Review Group on November 16, giving the reviewers roughly two weeks to assess the claims before the public release and same-day initial assessment.

**「Migration guidance unchanged」** CIRG&\#x27;s initial assessment concludes the reported attack falls far short of compromising the current NIST standards, so organizations planning post-quantum migration should continue rather than delay the transition. The group also recommends hybrid schemes built on different mathematical assumptions and systems that can swap underlying algorithms quickly, since the result lowers confidence in structured-lattice assumptions over the long term even though deployed parameters remain out of reach.

<details><summary>References</summary>
<ul>
<li><a href="https://casrai.org/news/anthropic-post-quantum-lattice-cryptography-research-nist-standards-2026">Anthropic Lattice Cryptography &amp; NIST PQC Safety — CASRAI</a></li>
<li><a href="https://cryptobriefing.com/anthropic-lattice-cryptography-quantum/">Anthropic releases lattice cryptography papers, says quantum ...</a></li>
<li><a href="https://thehackernews.com/2026/12/anthropics-ai-discovers-new-attack-on.html">Claude AI Finds Quantum Attack on ML-KEM and ML-DSA Math, but...</a></li>
<li><a href="https://cirg.org/statements/1/">Initial Assessment of Anthropic’s Findings on Lattice... — CIRG</a></li>

</ul>
</details>

**Tags**: `#AI research`, `#cryptography`, `#lattice cryptography`, `#Anthropic`, `#Claude`

---

<a id="item-tech-news-19"></a>
### [Anthropic Publishes Four Lattice-Cryptography Papers, Says No Practical Threat to PQC Standards](https://cirg.org/statements/1/) ⭐️ 7.0/10

Anthropic reportedly published four lattice-cryptography theory papers, one of which presents a quantum algorithm with a faster asymptotic method for some mathematical problems underlying the ML-KEM and ML-DSA post-quantum standards. The algorithm applies only at key lengths far beyond practical use and is much slower than existing methods at real-world key lengths. Anthropic said attempts to turn it into a practical threat failed, and it still considers both standards among the strongest public-key algorithms. The results came from an unreleased Claude model, and drafts were reviewed by external cryptographers and the U.S. government, according to the report.

telegram · zaihuapd · Nov 30, 23:32

**「Background」** ML-KEM and ML-DSA are post-quantum public-key standards built on lattice problems. The claim is asymptotic—it concerns how an algorithm&\#x27;s cost scales as key sizes grow—so a faster theoretical rate does not by itself imply an attack at deployed key sizes.

**「Impact」** Anthropic recommended continuing migration to post-quantum cryptography with hybrid schemes and systems that can be switched quickly. For operators deploying ML-KEM or ML-DSA, that points to preserving crypto-agility rather than reparameterizing or abandoning the standards on the basis of this asymptotic result.

**Tags**: `#post-quantum cryptography`, `#lattice cryptography`, `#Anthropic`, `#AI for science`, `#ML-KEM/ML-DSA`

---

<a id="item-tech-news-20"></a>
### [Cursor Reportedly Rebranded as Grok Build After Rewrite](https://x.com/build/status/2127470300136964424) ⭐️ 7.0/10

According to a Telegram post, Cursor was renamed Grok Build on November 30, unifying its brand with the terminal product Grok Build TUI while retaining the Cursor logo. The post says the product was rewritten from scratch, with claims of 3–10x faster performance and lower memory use; the terminal version now uses Cursor&\#x27;s agent framework and supports third-party models including Anthropic and Google. The rewritten Agents Window opened for public beta the same day, with a wider rollout planned over the coming weeks. Starting December 7, users of Slack, GitHub, and similar integrations must switch the app name from Cursor to Build, while command-line and API automation are unaffected.

telegram · zaihuapd · Dec 1, 00:24

**「Background」** Before the change, Cursor was a standalone AI coding editor, while Grok Build TUI was a separate terminal-based agent. The November 30, 2026 rebrand makes Cursor the Grok Build desktop app and positions the existing terminal agent as its companion TUI, bringing both products under one name.

**「Impact」** Teams using the Slack or GitHub integrations face a concrete rename deadline of December 7, though CLI and API automation remain unaffected. Because the 3–10x speed and memory figures are vendor claims without published benchmarks or independent confirmation, organizations should validate them on their own workloads before migrating.

<details><summary>References</summary>
<ul>
<li><a href="https://grok.com/news/cursor-is-now-grok-build">Cursor is now Grok Build | Grok</a></li>
<li><a href="https://www.comss.ru/page.php?id=23172">Cursor стал Grok Build : SpaceXSI объединила продукты для...</a></li>

</ul>
</details>

**Tags**: `#AI coding tools`, `#Cursor`, `#Grok Build`, `#developer tools`, `#product rebrand`

---

<a id="item-tech-news-21"></a>
### [NVIDIA to Require Fleet Intelligence Checks for Non-US Cloud Providers](https://nvidianews.nvidia.com/news/nvidia-announces-expanded-national-security-and-export-controls-compliance-programs) ⭐️ 7.0/10

NVIDIA announced an expanded national security and export-control compliance program that will require non-US emerging cloud service providers to use its Fleet Intelligence tool to verify GPU identity and location, in support of U.S. Bureau of Industry and Security audits. The company said the tool already covers more than 100,000 data-center GPUs, and that it will continue on-site checks at customer facilities after shipment. NVIDIA is also implementing the Commerce Department&\#x27;s new remote-access rules globally and creating chief compliance officer and vice president of global intelligence and national security roles, with the chief security officer reporting directly to the CEO. These are announced requirements and company claims, not an independent measurement or a published list of affected providers.

telegram · zaihuapd · Dec 1, 01:30

**「Background」** The backdrop is the US Commerce Department&\#x27;s new remote-access rule, which NVIDIA says it is implementing worldwide as part of its export-control program. The expanded checks extend compliance beyond initial GPU shipments by verifying device identity and location after delivery.

**「Impact」** Non-US emerging cloud providers covered by the program will need to support device-level identity and location verification and be prepared for BIS-related audits and post-shipment site checks; the announcement does not specify which providers or when the requirements take effect.

**Tags**: `#export controls`, `#NVIDIA`, `#AI infrastructure`, `#cloud computing`, `#compliance`

---

<a id="item-tech-news-22"></a>
### [OpenAI Proposes Adjustable Capability Limits for Superintelligence](https://openai.com/index/people-must-remain-in-control-of-the-future/) ⭐️ 7.0/10

OpenAI on November 30 called on AI developers to jointly set safety standards that would cap how far superintelligence can exceed human intelligence, with the ceiling adjustable as safety techniques mature and human capabilities improve. In the policy proposal, the company said developers should have to prove adequate safeguards are in place before crossing each capability threshold. It suggested combining model perplexity with other evaluations to define those thresholds, and said the first threshold should focus on whether a model can be effectively monitored, since monitoring becomes harder as capabilities grow. The post is an advocacy proposal and does not set out enforceable standards or binding commitments.

telegram · zaihuapd · Dec 1, 02:54

**「Background」** OpenAI&\#x27;s November 30 essay was co-signed by Sam Altman and Greg Brockman, and it describes the proposed limits as relative to human capability rather than as a fixed technical cutoff. The document is a policy proposal, not a published standard or a binding commitment.

**「Impact」** If adopted, the proposal would turn capability thresholds into a gating process for frontier AI developers: before advancing past a threshold, teams would need to demonstrate sufficient safety measures and, at the first threshold, effective monitoring, using combined evaluations such as perplexity plus other tests. Because the cap is meant to be adjustable as safety techniques and human capabilities improve, developers would face moving rather than fixed requirements, but the proposal does not yet define who sets thresholds or how compliance is verified.

<details><summary>References</summary>
<ul>
<li><a href="https://explainx.ai/blog/openai-superintelligence-capability-limits-human-control-november-2026">OpenAI: Human Control Over Superintelligence (Nov 30 ...</a></li>
<li><a href="https://aicoder.com/news/news-20261130-openai-people-must-remain-in-control-superintelligence-evolving-limits-capability-thresholds-perplexity-september-training-pause-altman-brockman">OpenAI Publishes &quot;People Must Remain in Control of the Future ...</a></li>
<li><a href="https://finance.biggo.com/news/87824d60-73ba-47d5-8290-980edccc3e24">OpenAI Proposes Cap on Superintelligence Capabilities , Says It...</a></li>

</ul>
</details>

**Tags**: `#AI 安全`, `#OpenAI`, `#超级智能`, `#能力上限`, `#AI 治理`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [To Use AI Well, Be Disagreeable](https://seangoedecke.com/you-have-to-be-disagreeable-to-use-AI-well/) ⭐️ 6.0/10

rss · Sean Goedecke · Dec 1, 00:00

**「Background」** Sean Goedecke argues that LLMs resemble the palantir: they sound authoritative and know more facts than any person, so users need the willpower to resist trusting them blindly; intelligence is not enough.

**「Solution」** His core skill is continuous disagreement: when an agent returns a thousand-line diff or ten suggestions, the user must reject most of it, even smart-looking items, because models can flood a person with more plausible advice than they can evaluate. He cites philosopher Graham Priest, who interrupted seminars on the assumption that his confusion meant the speaker had explained badly and the audience was confused too—the ego needed to challenge a seemingly more knowledgeable model. Yet the author does not advocate pure mistrust: LLM value comes from agency, delegating aggressively, then refusing to simply say “go do all that.” For writing, he runs every post through LLMs, which catch typos, math errors, and bad references; about 80% of published posts still contain a point the models wanted changed, sometimes elevating a footnote to the “real idea,” and he ignores up to 90% of their smart-sounding advice. His rule: never accept more than half an agent’s suggestions, since that signals slipping will; for coding he rejects closer to 50%.

**「Takeaway」** The author’s thesis is that using AI well depends less on intelligence than on accountable judgment: the human has skin in the game and must remain the one who is happy with the result.

**Tags**: `#AI-assisted coding`, `#LLM trust`, `#human-AI collaboration`, `#writing workflow`, `#software engineering judgment`

---

<a id="item-tech-blog-2"></a>
### [Linux usb2shell: A USB insertion can yield root](https://www.appinn.com/linux-usb2shell/) ⭐️ 5.0/10

rss · Appinn · Dec 1, 09:21

**「Background」** 你看到的内容可能由第三方 AI 基于小众软件文章提炼总结而成，可能与原文真实意图存在偏差。不代表小众软件观点和立场。请&lt;a href=&quot;https://www.appinn.com/linux-usb2shell/&quot; target=&quot;\_blank&quot;&gt;点击链接阅读原文&lt;/a&gt;细致比对和校验。&lt;br /&gt;&lt;br /&gt;The article describes a Linux kernel vulnerability, usb2shell \(CVE-2026-98232\), in which simply inserting a crafted USB device can give an attacker root on a machine—no password, login, button press, file opening, mounting, or even an unlocked screen is required. The author frames this as the movie-style “plug in a USB and own the computer” scenario becoming real, and notes that the mechanism is a kernel memory out-of-bounds issue during USB device identification.

**「Solution」** The article&\#x27;s central claim is that the kernel automatically talks to a USB storage device to identify its type, capacity, and other properties before the user sees its contents, and usb2shell exploits an out-of-bounds memory flaw in that kernel-side identification path. Because no user action beyond physical insertion is needed, the author stresses that the attack can complete before the device is mounted or its files opened, and that lock screens do not necessarily prevent it. The practical exposure is broad: besides servers, Linux runs in NAS boxes, car infotainment systems, EV charging piles, kiosks, POS terminals, in-flight entertainment systems, and industrial controls, so any accessible USB port may matter. The bug was introduced in Linux 6.5; fixed releases listed are 6.6.158, 6.12.112, 6.18.54, 7.2.8, and 7.3-rc4, though the author warns that distributions such as Ubuntu, Debian, and Red Hat may backport patches, so checking \`uname -r\` alone is not sufficient to judge exposure. Researchers found the flaw in August, achieved root command execution two days later, privately reported it on September 2, had a fix committed on September 9, saw the CVE published on October 6, and published a detailed demonstration on November 30—leaving nearly three months for vendors to patch but, as the author notes, still leaving many unupdated systems. On Android, which also uses the Linux kernel, tests against Android GKI and a Samsung Galaxy A16 produced only a kernel memory information leak, not root. The account stops at the level of the USB-identification out-of-bounds bug; it does not provide the root cause, full exploit chain, mitigations, or independent verification.

**「Takeaway」** The author&\#x27;s larger point is that a vulnerability requiring only physical USB insertion undermines the usual security assumptions around login, user interaction, and even locked screens, and that the real risk persists in the long tail of unpatched Linux-based devices. The disclosure timeline shows coordinated patching can work, but it also highlights how much depends on vendors and users actually applying fixes.

**Tags**: `#Linux 内核`, `#USB 安全`, `#CVE-2026-98232`, `#权限提升`, `#漏洞披露`

---

<a id="item-tech-blog-3"></a>
### [File Browser Archives as File Browser Quantum Reaches 2.0](https://www.appinn.com/file-browser-quantum/) ⭐️ 5.0/10

rss · Appinn · Dec 1, 08:58

**「Background」** 你看到的内容可能由第三方 AI 基于小众软件文章提炼总结而成，可能与原文真实意图存在偏差。不代表小众软件观点和立场。请&lt;a href=&quot;https://www.appinn.com/file-browser-quantum/&quot; target=&quot;\_blank&quot;&gt;点击链接阅读原文&lt;/a&gt;细致比对和校验。&lt;br /&gt;&lt;br /&gt;File Browser, a lightweight open-source web file manager that let users turn a folder on a server, NAS, or desktop into a private cloud drive, was archived on September 1, 2026, ending feature work, bug fixes, and security updates after reaching 35,800 GitHub stars. Its author, Henrique Dias, built it at age 15 as a single-binary tool for managing files through a browser and never expected it to become popular.

**「Solution」** In a July 28, 2026 farewell post, “Goodbye File Browser, for Real This Time,” Dias argued the project never escaped the limitations of code he wrote as a teenager. He had already handed it to the community once, in 2020; maintainers came and went, leaving roughly a year with no maintenance, and he took it back in late 2025 only to face a stream of security reports that consumed weekend hours, sometimes aided by Claude, without reaching the code quality he wanted. Missing security and API design could not be patched, he said, only rewritten. Two flaws were left explicitly unfixed: command-execution issues requiring a full rewrite, and JWT login tokens that cannot be revoked, so tokens issued before a logout or password change remain valid until they expire. He advises remaining users to avoid exposing it directly to the internet, to put it behind a reverse proxy with its own authentication, to keep command execution disabled, and to run it unprivileged in a container with only the necessary directories mounted, while recommending migration away. The Apache 2.0 fork File Browser Quantum, now at a stable 2.0, keeps the simple deployment model but refactors heavily, adding multiple file sources, WebDAV, indexed real-time search and filtering, Office document previews, two-factor/OIDC/LDAP login, expiring share links, quotas, activity logs, long-lived API tokens, and Swagger docs, while permanently removing shell command execution. The gains cost resources: minimum memory rises from 128MB to 512MB and the Docker image from 31MB to 180MB including FFmpeg. Because configuration, database, and permission systems changed, users cannot simply swap the Docker image and should back up data first; the article also notes Quantum is an independent fork, not the original author&\#x27;s designated successor.

**「Takeaway」** The author&\#x27;s closing point is that open source lets a maintainer walk away while the code keeps growing in other hands — and he wonders aloud whether such stories will still happen now that AI-assisted programming is displacing hand-written code.

**Tags**: `#File Browser`, `#File Browser Quantum`, `#开源维护`, `#迁移安全`, `#文件管理器`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China to Require Licenses for Exports of Large Humanoid Robots](https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html) ⭐️ 7.0/10

China&\#x27;s Commerce Ministry and Customs Agency said in a joint announcement that from Dec. 29, exports of humanoid robots weighing at least 80 kilograms with a battery — or 65 kilograms without — will require a license, citing national-security and dual-use concerns. The rules also cover robots able to operate in extreme heat or cold, certain robotic joints, and related software and technology such as data-collection and model-training systems and operating systems for legged, dexterous-hand robots.

rss · CNBC Finance · Dec 1, 02:56

**「Background」** The licensing regime is China&\#x27;s latest measure aimed at keeping advanced technology from going overseas, and it follows U.S. restrictions announced in late July on imports of humanoid and other &quot;advanced robotic devices&quot; from foreign countries over cybersecurity concerns.

**「Who is affected」** Robot makers shipping large humanoid units abroad will need a Commerce Ministry export license before delivery, while lighter consumer models such as Unitree&\#x27;s sub-30-kilogram R1 fall below the weight threshold and sit outside the criteria.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html">China restricts exports of humanoid robots — and underlying tech</a></li>
<li><a href="https://www.bbc.com/news/articles/cm8x012rged9o">US issues rare warning over risks of doing business in China</a></li>
<li><a href="https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html">China restricts exports of humanoid robots — and underlying tech</a></li>

</ul>
</details>

**Tags**: `#China export controls`, `#humanoid robots`, `#robotics industry`, `#dual-use technology`, `#market reaction`

---

<a id="item-finance-news-2"></a>
### [Thames Water lenders submit last-ditch rescue plan](https://www.bbc.co.uk/news/articles/cqy4jpx8l1g3o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 7.0/10

Lenders to Thames Water have reportedly proposed a rescue plan that would write off 40% of the company&\#x27;s £17bn debt, inject new funds and set aside £1.5bn to cover future fines, according to a BBC report. The proposal&\#x27;s details and whether it will be finalised remain unclear.

rss · BBC Business · Dec 1, 10:46

**「Background」** Thames Water is a private UK utility that supplies water and wastewater services across most of Greater London and the Thames Valley. Its main lender group, London &amp; Valley Water, has warned that the company would run out of cash within months without a fresh investment rescue.

**「Who bears the cost」** The 40% write-off would fall on Thames Water&\#x27;s lenders — the holders of the £17bn debt — while the £1.5bn set-aside keeps money inside the company to cover future regulatory fines; because the utility supplies most of Greater London and the Thames Valley, its households depend on the restructuring holding together.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Thames_Water">Thames Water - Wikipedia</a></li>
<li><a href="https://www.bbc.co.uk/news/articles/cgleg70r7rno">Why is Thames Water in so much trouble? - BBC News</a></li>
<li><a href="https://en.wikipedia.org/wiki/Thames_Water">Thames Water - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#Thames Water`, `#utility debt restructuring`, `#UK water industry`, `#creditor rescue plan`, `#regulatory fines`

---

<a id="item-finance-news-3"></a>
### [Nevis offers ‘Destiny’ project court system and tax exemptions](https://www.ft.com/content/c2e6d3dc-eaae-48ca-96be-a48c2f72c07f?syn-25a6b1a6=1) ⭐️ 7.0/10

Nevis has offered the ‘Destiny’ development project its own court system and exemptions from tax and environmental laws, according to the Financial Times.

rss · FT Markets · Dec 1, 05:00

**「Background」** The Destiny project sits on Nevis, a tiny Caribbean island that is considering a $1bn development deal with a Bitcoin tycoon as it seeks new revenue after phasing out its citizenship-by-investment program, AP reported.

**「Who is affected」** Nevis residents would lose recourse to the island’s ordinary courts for disputes involving the project, while the territorial government gives up tax revenue and environmental oversight that would otherwise apply to a development of this scale.

<details><summary>References</summary>
<ul>
<li><a href="https://apnews.com/article/nevis-destiny-development-brantley-olivier-cbi-626eecbe2fae34762127b19aebdbd436">Tiny Caribbean island turns to Bitcoin tycoon to help save... | AP News</a></li>

</ul>
</details>

**Tags**: `#Caribbean`, `#crypto`, `#regulation`, `#tax policy`, `#environmental law`

---

<a id="item-finance-news-4"></a>
### [Eni reportedly moves ahead with floating LNG project in Argentina](https://www.ft.com/content/637689ab-bce8-4f9f-ad26-bc004561f77a?syn-25a6b1a6=1) ⭐️ 7.0/10

Eni is reportedly proceeding with a large floating LNG project in Argentina that could generate about $10bn a year in export revenues over two decades, according to a Financial Times report. The report did not specify the investment size, timeline or partners involved.

rss · FT Markets · Nov 30, 20:37

**「Background」** Eni, Argentina’s YPF and UAE-based XRG approved the project on 30 November, with first production expected in 2030; it would tap the Vaca Muerta shale formation and use two floating plants that chill gas into liquid for shipment \(tool-1-2, tool-1-3\).

**「Who is affected」** If built, the project would convert Vaca Muerta shale gas into hard-currency export earnings for Argentina through two floating liquefaction plants with a combined capacity of 12 million tonnes of LNG a year, tying the country&\#x27;s export receipts to LNG prices and to the project&\#x27;s construction schedule.

<details><summary>References</summary>
<ul>
<li><a href="https://www.trend.az/world/europe/4252478.html">Eni , YPF and XRG take FID on $50 billion Argentina LNG project</a></li>
<li><a href="https://finance.yahoo.com/energy/articles/argentina-greenlights-50-billion-lng-152107104.html">Argentina Greenlights $50 Billion LNG Megaproject With Eni and...</a></li>
<li><a href="https://finance.yahoo.com/energy/articles/argentina-greenlights-50-billion-lng-152107104.html">Argentina Greenlights $50 Billion LNG Megaproject With Eni and...</a></li>

</ul>
</details>

**Tags**: `#LNG`, `#Eni`, `#Argentina`, `#energy infrastructure`, `#exports`

---

<a id="item-finance-news-5"></a>
### [Morgan Stanley: China home-price correction may accelerate](https://news.rthk.hk/rthk/ch/component/k2/1879935-20261201.htm) ⭐️ 7.0/10

Morgan Stanley said China&\#x27;s home-price adjustment may accelerate in the coming months, citing November data showing average secondary-home prices across 100 cities fell 0.59% month on month and 6.39% year on year, while sales at the top 100 developers fell 14% month on month and 22% year on year.

rss · RTHK Finance · Dec 1, 11:01

**「Background」** The &quot;828&quot; policy cited by the analyst is a package issued on 28 August 2026, when five ministries — housing, natural resources, the central bank, the financial regulator and the securities regulator — released eight property documents, with local implementation rules expected to become clearer in the fourth quarter of 2026. That is why the source links faster destocking — clearing unsold inventory — and a possible new-home supply gap to the policy.

**「Impact」** Centaline China&\#x27;s president forecast that prices in second- and lower-tier cities could fall another 5%-8% next year, while core first-tier areas may bottom and rise by no more than 5%, a split that would directly affect homeowners&\#x27; property values and developers&\#x27; pricing power.

<details><summary>References</summary>
<ul>
<li><a href="https://view.inews.qq.com/a/20261002A068EQ00">中信建投：“828”房地产新政最新解读_腾讯新闻</a></li>
<li><a href="https://baike.baidu.com/en/item/828+New+Real+Estate+Policy/5560544">828 New Real Estate Policy_Baiduwiki - 百度百科</a></li>

</ul>
</details>

**Tags**: `#China property market`, `#home prices`, `#developer sales`, `#Morgan Stanley forecast`, `#first-tier cities`

---

<a id="item-finance-news-6"></a>
### [Nscale signs AI compute leases with Tencent and ByteDance under US review](https://www.ft.com/content/29cbb76b-4482-4515-913b-3f0fb090f20f) ⭐️ 7.0/10

UK-based compute rental firm Nscale has signed undisclosed AI capacity leases with Tencent and ByteDance for at least 30MW, which the Financial Times estimates are worth about $3 billion. The deals fall under a US licensing rule effective Nov. 19 that requires permits to rent chip compute to Chinese customers, and are under review.

telegram · zaihuapd · Dec 1, 09:18

**「Background」** Nscale is a London-based AI cloud provider that rents data-center capacity, measured in megawatts \(MW\). The US Bureau of Industry and Security rule that took effect Nov. 19, 2026 extended export controls to remote access, requiring licenses for Chinese companies to use advanced US computing power.

<details><summary>References</summary>
<ul>
<li><a href="https://akta.pro/company-profiles/000000b/nscale">Nscale company profile: firmographics, business model... | akta.pro</a></li>
<li><a href="https://www.mayerbrown.com/en/insights/publications/2026/11/bis-extends-chip-controls-to-remote-access-and-tightens-license-requirements">BIS Extends Chip Controls to Remote Access and Tightens ...</a></li>

</ul>
</details>

**Tags**: `#AI算力租赁`, `#美国出口管制`, `#腾讯`, `#字节跳动`, `#Nscale`

---

<a id="item-finance-news-7"></a>
### [China extends visa-free entry for France and 48 other countries to end-2028](https://telegram.me/pelosi3/30591) ⭐️ 7.0/10

China&\#x27;s Foreign Ministry said on December 1 that it will extend its unilateral visa-free policy for France and 48 other countries through December 31, 2028, according to spokesperson Mao Ning. The policy had been due to expire at the end of this year; the ministry said details will be published by its consular department and Chinese embassies abroad.

telegram · pelosi3 · Dec 1, 07:36

**「Background」** The unilateral visa-free arrangement already covered 49 countries including France and was due to expire at the end of 2026, so the announcement extends an existing policy rather than creating a new one.

**「Who benefits」** Ordinary passport holders from the 49 countries can enter China visa-free for up to 30 days for business, tourism, family visits or transit through 2028, reducing planning barriers for inbound travellers and related tourism and aviation demand.

<details><summary>References</summary>
<ul>
<li><a href="https://www.channelstv.com/2026/12/01/china-prolongs-visa-free-travel-for-49-countries-until-2028/">China Prolongs Visa - Free Travel For 49 Countries Until 2028</a></li>
<li><a href="https://e.vnexpress.net/news/travel/visa/china-extends-visa-free-policy-for-49-countries-to-end-2028-5151080.html">China extends visa-free policy for 49 countries to end-2028</a></li>

</ul>
</details>

**Tags**: `#visa policy`, `#China`, `#inbound travel`, `#tourism`, `#foreign openness`

---