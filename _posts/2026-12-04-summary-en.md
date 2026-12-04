---
layout: default
title: "Horizon Summary: 2026-12-04 (EN)"
date: 2026-12-04
lang: en
---

> From 173 items, 35 important content pieces were selected

---

**Technology News**
1. [Qwen4-35B-A3B: Apache 2.0 multimodal MoE with 1M context](#item-tech-news-1) ⭐️ 8.0/10
2. [Tailscale v1.106 adds post-quantum key exchange to WireGuard tunnels](#item-tech-news-2) ⭐️ 8.0/10
3. [Cloudflare targets fully post-quantum infrastructure by 2027](#item-tech-news-3) ⭐️ 8.0/10
4. [OpenEuroLLM releases Prelude 9B with full training artifacts under Apache 2.0](#item-tech-news-4) ⭐️ 7.0/10
5. [MiniMax-M4: 2.74T-parameter natively multimodal MoE with 1M context](#item-tech-news-5) ⭐️ 7.0/10
6. [Claimed 748B DeepSeek-v4.1-Flash Run on a Single RTX 4090](#item-tech-news-6) ⭐️ 7.0/10
7. [Solo engineer cuts physics-engine agent pipeline from 89 steps to 15](#item-tech-news-7) ⭐️ 7.0/10
8. [Ethereum quantum-emergency hard-fork proposal draws feasibility debate](#item-tech-news-8) ⭐️ 7.0/10
9. [Chrome to stop trusting ECDSA P-256 CA keys in 2027](#item-tech-news-9) ⭐️ 7.0/10
10. [How Far Behind Are Open-Weight Models? Analysis and Debate](#item-tech-news-10) ⭐️ 7.0/10
11. [Intellectual Debt After Generative AI: When Coders Outsource Judgment](#item-tech-news-11) ⭐️ 7.0/10
12. [SemiAnalysis: Amazon Trainium3 beats GB300 on performance per dollar](#item-tech-news-12) ⭐️ 7.0/10
13. [TechCrunch: bank applicants&\#x27; SSNs reached Reddit and X via tracking code](#item-tech-news-13) ⭐️ 7.0/10
14. [NSA issues six-step post-quantum cryptography migration checklist](#item-tech-news-14) ⭐️ 7.0/10
15. [Mastodon 5.0 Released With Redesigned UI and Moderation Tools](#item-tech-news-15) ⭐️ 7.0/10
16. [China&\#x27;s MIIT Seeks Comment on Humanoid Robot Ethics Standard](#item-tech-news-16) ⭐️ 7.0/10
17. [ETH Zurich-led study finds AI agents can mass-profile people cheaply](#item-tech-news-17) ⭐️ 7.0/10
18. [Anthropic opens public beta of Claude Terraform provider](#item-tech-news-18) ⭐️ 7.0/10

**Technology Blog**
1. [vLLM&\#x27;s Day-0 Serving Stack for Qwen4-35B-A3B](#item-tech-blog-1) ⭐️ 8.0/10
2. [AI Mathematics Relies on Natural-Language Proofs, Not Brute Force](#item-tech-blog-2) ⭐️ 6.0/10
3. [Enabling Post-Quantum SSH on Windows via a One-Line winget Install](#item-tech-blog-3) ⭐️ 5.0/10
4. [Enabling Post-Quantum SSH Key Exchange on macOS With One Config Line](#item-tech-blog-4) ⭐️ 5.0/10
5. [Chrome to Stop Trusting ECDSA P-256 Certificates in 2027](#item-tech-blog-5) ⭐️ 4.0/10
6. [WSM Brings macOS Apps to Windows via Virtualization](#item-tech-blog-6) ⭐️ 4.0/10

**Financial News**
1. [Coinbase and Blockchain.com lend Trump Media $450 million to meet debt deadline](#item-finance-news-1) ⭐️ 8.0/10
2. [India&\#x27;s central bank unexpectedly raises benchmark rate by half a point to 6%](#item-finance-news-2) ⭐️ 8.0/10
3. [CFTC Proposes Review of Prediction-Market Incentives and Tighter Marketing Rules](#item-finance-news-3) ⭐️ 7.0/10
4. [Alstom selected for £1.7bn UK rail fleet deal](#item-finance-news-4) ⭐️ 7.0/10
5. [TeraWulf seeks $5bn bond for Anthropic-linked data centre](#item-finance-news-5) ⭐️ 7.0/10
6. [BP sets aside $6bn for outstanding Deepwater Horizon claims](#item-finance-news-6) ⭐️ 7.0/10
7. [Nasdaq, NYSE to Launch 23-Hour Trading From Dec 6](#item-finance-news-7) ⭐️ 7.0/10
8. [Trump Signs Law Easing Power Infrastructure Permitting](#item-finance-news-8) ⭐️ 7.0/10
9. [美国初请失业金人数降至18.1万，为1969年以来最低](#item-finance-news-9) ⭐️ 7.0/10
10. [US Congress Moves Closer to Stricter China AI Chip Limits](#item-finance-news-10) ⭐️ 7.0/10
11. [OpenAI November Revenue Reportedly 20% Below Internal Target, WSJ Says](#item-finance-news-11) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Qwen4-35B-A3B: Apache 2.0 multimodal MoE with 1M context](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

The Qwen team released the weights for Qwen4-35B-A3B on Hugging Face and ModelScope under Apache 2.0, allowing developers to download, deploy, and use it commercially. The model is a native multimodal mixture-of-experts system with a 1 million-token context window and 3 billion active parameters per inference; Qwen says quantized versions can run on a single GPU. A commenter linked an Artificial Analysis result of 25 on AA Intelligence Index v5.0.2, below Mistral Large 4 at 26 and Qwen3.8-Flash-Next at 28, while reporting usable local inference and coding performance.

hackernews · Philpax · Dec 4, 02:12 · [Discussion](https://news.ycombinator.com/item?id=50755448)

**「Background」** Qwen4-35B-A3B is a mixture-of-experts model: the 35B figure is the total parameter count, while the “A3B” label indicates that only about 3 billion parameters are active at a time during inference. That sparse design is what makes a model of this nominal size plausible for local deployment, and it is the key distinction from a dense 35B model with comparable memory and compute demands.

**「Deployment consideration」** Teams can download and commercially deploy the Apache-2.0 weights, with quantized builds intended to run on a single GPU; its Artificial Analysis Intelligence Index score of 25 gives a concrete baseline for deciding whether local hosting meets their quality bar.

**「Community discussion」** Commenters treated Qwen4-35B-A3B as a strong local open model: one reported 438 tokens/s on an RTX 6000 with NVFP4 and 1M context but said it still trailed Qwen3.8-Flash-Next on complex prompt adherence, while another found image-to-HTML output impressive for a local model despite weak tool use. Others pointed to Unsloth&\#x27;s quantized GGUF weights and argued that Apache 2.0 licensing plus laptop-capable size make it a likely base for fine-tuning, similar to the earlier Qwen3.8-27B ecosystem.

<details><summary>References</summary>
<ul>
<li><a href="https://artificialanalysis.ai/models/qwen4-35b-a3b">Qwen 4 35 B A 3 B - Intelligence , Performance... | Artificial Analysis</a></li>

</ul>
</details>

**Tags**: `#Qwen`, `#local LLMs`, `#model benchmarks`, `#open models`, `#LLM inference`

---

<a id="item-tech-news-2"></a>
### [Tailscale v1.106 adds post-quantum key exchange to WireGuard tunnels](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale v1.106 ships post-quantum key exchange for its WireGuard-based tunnels, aimed at protecting traffic against “harvest now, decrypt later” attacks. The change makes the ephemeral key exchange quantum-resistant, but it does not make every security property of WireGuard’s Noise handshake quantum-resistant. The exchange remains theoretically vulnerable to man-in-the-middle attacks, which the discussion treats as outside the HNDL threat model. The supplied material does not identify which key-encapsulation mechanism Tailscale uses.

hackernews · tatersolid · Dec 3, 18:29 · [Discussion](https://news.ycombinator.com/item?id=50750276)

**「Background」** &quot;Harvest now, decrypt later&quot; refers to attackers recording encrypted traffic today in the hope that a future quantum computer can recover the keys. WireGuard&\#x27;s Noise handshake has relied on classical elliptic-curve key agreement, so recorded sessions are exposed to that threat. ML-KEM-768, the NIST-standardized lattice-based key-encapsulation mechanism formerly known as CRYSTALS-Kyber, is the post-quantum primitive Tailscale combines with WireGuard: per Tailscale, an attacker would have to break both WireGuard and ML-KEM-768 to recover keys from recorded traffic sent by updated clients.

**「Impact」** For organizations using Tailscale to carry traffic from applications or infrastructure that are not post-quantum ready, the v1.106 exchange can provide HNDL protection only while data is inside the tunnel; traffic on untunneled segments and data at rest still need separate protection.

**「Community discussion」** Commenters focused on scope: tptacek said the design provides a quantum-resistant ephemeral key exchange but not quantum resistance for all WireGuard Noise security properties, and that MITM is outside the HNDL threat model. gz5 described tunneling non-PQC applications across non-PQC infrastructure as a broader use case, while warning that untunneled segments and data at rest remain outside that protection.

<details><summary>References</summary>
<ul>
<li><a href="https://tailscale.com/blog/pqc-key-exchange">Post - quantum key exchange in Tailscale v 1 . 106</a></li>
<li><a href="https://ncse.info/post-quantum-cryptography/">Post - Quantum Cryptography: ML - KEM Implementation Guide</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#networking`, `#key exchange`

---

<a id="item-tech-news-3"></a>
### [Cloudflare targets fully post-quantum infrastructure by 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare announced plans to make its internet infrastructure fully post-quantum by 2027. The commitment sets a target for the infrastructure provider and its customers, but it is an announced roadmap rather than a shipped migration; the available material does not specify which algorithms, services, or customer-facing milestones are covered. No independent validation of the 2027 goal was provided.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**「Background」** Post-quantum cryptography refers to algorithms designed to resist the known speedups available to quantum computers, especially Shor&\#x27;s algorithm, which threatens RSA and elliptic-curve cryptography. Cloudflare&\#x27;s 2027 goal builds on earlier partial work: discussion of the announcement notes that Cloudflare Tunnel has been post-quantum for some time, and Cloudflare says it will be ready to issue post-quantum MTC certificates in Q1 2027 for the WebPKI and its future certificate authority.

**「Impact for Cloudflare customers and suppliers」** Cloudflare&\#x27;s 2027 commitment covers all of its own products and internal infrastructure, and the company says it will mandate that critical vendors use post-quantum cryptography to protect its data — so sites whose traffic terminates at Cloudflare&\#x27;s edge get post-quantum key exchange without changing their own code, while Cloudflare&\#x27;s suppliers face a contractual push. Organizations that use other CDNs, or whose origin connections and third-party services fall outside that mandate, still need to verify post-quantum support themselves; one commenter noted that Cloudflare Tunnel has been post-quantum for some time and that Cloudflare already offers post-quantum connections to the origin, which means hybrid or multi-vendor setups should be audited hop by hop rather than assumed covered.

**「Community discussion」** Commenters welcomed the effort but challenged the threat model and the reliance on one vendor: one asked why post-quantum schemes designed against Shor&\#x27;s algorithm would help with AI-driven cryptanalysis, another cited Anthropic findings that some post-quantum algorithms were weaker than previously thought, and a third argued that non-Cloudflare users must take their own security seriously rather than treat the announcement as a reason for complacency. Others recommended skepticism about cryptographic standardization and vendor trust.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://news.ycombinator.com/item?id=50744609">Cloudflare will be fully post - quantum in 2027 | Hacker News</a></li>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://news.ycombinator.com/item?id=50744609">Cloudflare will be fully post - quantum in 2027 | Hacker News</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#Cloudflare`, `#internet security`, `#internet infrastructure`, `#quantum computing`

---

<a id="item-tech-news-4"></a>
### [OpenEuroLLM releases Prelude 9B with full training artifacts under Apache 2.0](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

OpenEuroLLM has released Prelude 9B, a fully open European language model published under the Apache 2.0 license. The release includes the base model, pre-anneal and post-anneal checkpoints \(with an instruct variant still pending\), intermediate checkpoints, the training data, training configuration and code, W&amp;B training logs, and evaluation results. A 32B model is described as next, with its training progress trackable through a public Hugging Face Space. The project&\#x27;s openness claim rests on the availability of data-prep and training code plus public observability into the runs, rather than on a new capability claim.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**「Background」** Prelude 9B is OpenEuroLLM&\#x27;s first open model release and was built on Leonardo, according to the project. Its Hugging Face model card says the base model was trained on 10T tokens, with 80% English, code, and math and 20% multilingual data, and that intermediate checkpoints are provided.

**「Impact」** Because the data, code, intermediate checkpoints, and logs are all published, teams that need to audit training mixtures or study how the model evolves across annealing can do so directly instead of relying on a final weights-only drop. Practical deployment is constrained for now: the instruct variant is still pending, so the current artifacts are most useful for fine-tuning and reproducibility work than for chat use.

**「Community Discussion」** Commenters welcomed a release that is open at the level of training and data-prep code rather than weights alone, with one noting the public observability into runs as the notable part. Others were more skeptical, arguing that such national or EU-funded efforts tend to have limited impact and questioning whether access to European funding is a motivating factor, while expressing hope that the project proves them wrong.

<details><summary>References</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9 B : the first open model from OpenEuroLLM ... | OpenEuroLLM</a></li>
<li><a href="https://huggingface.co/openeurollm/prelude">openeurollm / prelude · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#open-source LLM`, `#model release`, `#reproducibility`, `#European AI`, `#training transparency`

---

<a id="item-tech-news-5"></a>
### [MiniMax-M4: 2.74T-parameter natively multimodal MoE with 1M context](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 7.0/10

MiniMax published a technical report for M4 on December 3, describing a natively multimodal mixture-of-experts model with 2.74 trillion total parameters, 660 billion activated per token, and a 1-million-token context window; the model weights had not been released at publication. MiniMax claims the model ranks among the leading open models on long-horizon coding and agentic tasks, and says a single Huawei Ascend 950DT chip decodes 1,589 tokens per second, or about 100 tokens per second per user, which it compares favorably against smaller open models running on Nvidia&\#x27;s GB300. Those throughput and efficiency figures are vendor claims that have not been independently verified, and the release is a technical report rather than a downloadable checkpoint.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**「Why MoE matters here」** MiniMax-M4 is a Mixture-of-Experts model, an architecture in which each token activates only a subset of the model&\#x27;s parameters, separating total model size from per-token compute. That design underlies the stated 2.74 trillion total parameters with 66 billion active per token, and MiniMax frames the release around reaching its &quot;intelligence frontier under compute constraints,&quot; which explains the emphasis on serving efficiency.

**「Deployment path」** Organizations drawn to the claimed 1,589 tps single-chip decode throughput would have to serve M4 on Huawei Ascend 950DT hardware, which means building on Huawei&\#x27;s CANN stack instead of CUDA; external comparisons of the two platforms flag that porting effort as a real cost for teams already standardized on Nvidia tooling. Because the weights have not been published yet, that evaluation cannot start until the release actually lands, and the efficiency figures remain a vendor claim rather than a reproduced result.

**「Community discussion」** Commenters focused on MiniMax&\#x27;s claim, quoted from its blog, that M4 on the 950DT delivers roughly 3× the throughput of Kimi K3.1 on Nvidia&\#x27;s GB300 despite having only 50% of the GB300&\#x27;s HBM capacity and 13% of its compute, with one reader calling the serving cost efficiency &quot;insane.&quot; Skepticism came from experience with earlier releases: one user said M2 and M3 were &quot;heavily overfit to benchmarks&quot; and did not hold up in real-world coding, while another reported that testing M4 at several reasoning levels through OpenRouter produced &quot;pretty good&quot; results.

<details><summary>References</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax -AI/ MiniMax - M 4 · GitHub</a></li>
<li><a href="https://www.spheron.network/blog/huawei-ascend-950-vs-nvidia-b300-b200-llm-inference-2026/">Huawei Ascend 950 vs NVIDIA B300 and B200 for LLM Inference:</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#multimodal AI`, `#mixture-of-experts`, `#AI inference`, `#Huawei chips`

---

<a id="item-tech-news-6"></a>
### [Claimed 748B DeepSeek-v4.1-Flash Run on a Single RTX 4090](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) ⭐️ 7.0/10

A research post claims to run an unmodified 748B DeepSeek-v4.1-Flash model on a single RTX 4090. The setup relies heavily on RAM offloading rather than fitting the model in GPU memory, making it a technical experiment for developers probing consumer-GPU inference limits. Hacker News discussion treated the result as notable but impractical for most users because of the large memory cost, while pointing to NVMe offloading and multi-GPU alternatives.

hackernews · bobbitybobob · Dec 3, 20:30 · [Discussion](https://news.ycombinator.com/item?id=50751970)

**「Why one RTX 4090 still needs a large host-memory pool」** DeepSeek-V4.1-Flash has 748 billion parameters, far more than the 24 GB of VRAM on an RTX 4090, so serving it on one GPU requires keeping most weights in system RAM and streaming the active portion to the card. Axel Labs&\#x27; setup paired the RTX 4090 with one AMD EPYC 9534 socket and 468.1 GiB of host RAM; the reported 78.76 tokens/s for a single filmed request and 42.81 tokens/s averaged over 18 shorter requests are the lab&\#x27;s own figures, not an independent benchmark.

**「RAM, not the GPU, is the real constraint」** The practical constraint moves from the GPU to system RAM: a third-party hardware guide lists DeepSeek V4.1 Flash at 510 GB on disk and roughly 614 GB of GPU memory, so a 24 GB RTX 4090 cannot hold the model and any single-card run depends on a very large host memory pool. Practitioners planning to replicate this should budget for RAM capacity and bandwidth — and expect quantized throughput in the tens of tokens per second, as one commenter reports about 40 tok/s on a 512 GB Epyc system with four GPUs — rather than treating the 4090 result as a deployment recipe.

**「Community Discussion」** Commenters compared their own offloading setups: one reported running a Qwen4 28B MoE model on a 6 GB RTX 2060 with 64 GB DDR4 at about 30 tok/s with a two-minute prefill, while another reported roughly 40 tok/s on an Epyc system with 512 GB DDR4 and four GPUs using a quantized model. Others argued that serious NVMe-offloading optimization would be more broadly useful than relying on very large RAM pools, and several highlighted the cost of that RAM.

<details><summary>References</summary>
<ul>
<li><a href="https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090">Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090</a></li>
<li><a href="https://letsdatascience.com/news/axel-runs-unmodified-748b-deepseek-v41-flash-on-one-rtx-4090-d1056e3d">Axel runs unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090</a></li>
<li><a href="https://www.yottalabs.ai/post/deepseek-v4-1-flash-hardware-requirements-gpu-memory-2026">DeepSeek V4.1 Flash Hardware Requirements: GPU, Memory, and ...</a></li>
<li><a href="https://computingforgeeks.com/run-deepseek-v4-flash-locally/">DeepSeek V4 Flash: Local RAM and Speed Tested | ComputingForGeeks</a></li>

</ul>
</details>

**Tags**: `#LLM inference`, `#memory offloading`, `#consumer GPUs`, `#DeepSeek`, `#inference optimization`

---

<a id="item-tech-news-7"></a>
### [Solo engineer cuts physics-engine agent pipeline from 89 steps to 15](https://drawsolve.com/blog/building-with-ai) ⭐️ 7.0/10

In a first-person account, a mechanical/product-design engineer who left Big Tech in April reports building a deterministic physics engine solo with LLM coding agents: the agents formulate symbolic residual equations R\(x\) = 0, while an independent deterministic solver handles the math and goal-seeking. Over 1,000+ sessions, roughly 300k lines of code, and a test suite about 75% the size of the product, the author says newer frontier models obsoleted most of a five-month, 89-step stateless agent pipeline. He refactored it to 15 steps and deleted about 100k lines of code, reporting that the engine became stronger across new domains. The claims are a single practitioner&\#x27;s anecdotal account, not an independently benchmarked result.

hackernews · James\_Stryker\_D · Dec 4, 00:55 · [Discussion](https://news.ycombinator.com/item?id=50754860)

**「What DrawSolve is」** DrawSolve, the project behind the post, is a neurosymbolic engineering engine: a user sketches a part and states a problem, LLMs determine which physical scenarios apply and formulate symbolic equations, and a separate deterministic solver handles the numerical computation. Stryker is a mechanical/product-design engineer with 23 years of hardware experience who left Big Tech in April to build the engine solo; the post describes his first substantial software project.

**「Impact」** For developers building agentic systems, the account highlights a maintenance risk: orchestration built around one model generation can become unnecessary scaffolding when newer models handle multi-step work in a single freeform step. The author’s reported 89-to-15-step reduction and ~100k-line deletion are a concrete case for re-testing pipeline complexity after model upgrades, but the evidence comes from one project, so teams should validate any simplification against their own test suites.

**「Community discussion」** Commenters largely agreed on the mental-load trade-off: fathermarz described an onslaught of tough calls, and kstenerud said a year of agentic coding is more mentally demanding but also more rewarding. hologramofham disputed the idea that the earlier scaffolding was wasted, arguing it likely gave the agents needed context, while binarymax warned that many less complex glue-code jobs are at risk.

<details><summary>References</summary>
<ul>
<li><a href="https://aicrier.com/post/tclbtxfrrskkxlao4m7e">DrawSolve founder details 300k-LOC coding-agent build</a></li>
<li><a href="https://www.linkedin.com/in/james-stryker-2babab27">James Stryker - Founder &amp; CEO, DrawSolve | Ex-Apple | LinkedIn Build an engineering physics engine with coding agents An Engineer Spent 5 Months Building With AI #shorts 5 Months Building With AI — Both the Doomers &amp; Hype Crowd Are ... DrawSolve — sketch in, interactive engineering model out I quit big tech to build with AI | Hacker News</a></li>
<li><a href="https://agentusecases.ai/use-case/build-an-engineering-physics-engine-with-coding-agents">Build an engineering physics engine with coding agents</a></li>

</ul>
</details>

**Tags**: `#AI coding agents`, `#LLM-assisted development`, `#software architecture`, `#physics engine`, `#solo engineering`

---

<a id="item-tech-news-8"></a>
### [Ethereum quantum-emergency hard-fork proposal draws feasibility debate](https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901) ⭐️ 7.0/10

An ethresear.ch proposal examines how Ethereum could hard-fork in a quantum emergency to save most user funds; it is exploratory research, not an implemented or scheduled protocol change. The discussion describes the approach as reverting blocks after the first point at which large-scale theft is evident, and commenters note that making a transaction exposes a user&\#x27;s public key, which a quantum break could turn into the private key. The proposal does not claim to preserve all funds, and no deployment or governance approval is reported.

hackernews · olaird25 · Dec 3, 20:15 · [Discussion](https://news.ycombinator.com/item?id=50751763)

**「Background」** The proposal dates to a March 9, 2024 post on the Ethereum Research Forum, which argued that infrastructure for a contingency hard fork could in principle be built before a quantum emergency. An April 12, 2024 follow-up framed the technical goal as adding a post-quantum signature scheme while preserving backward compatibility with Ethereum&\#x27;s existing ECDSA signatures.

**「Impact」** Ethereum users would need to treat a quantum emergency as a governance and compatibility event, not just a wallet-security problem: a rollback would also reverse transactions for assets and applications built on Ethereum, and dependent projects could contest it.

**「Community discussion」** Commenters focused on feasibility: one argued that Ethereum&\#x27;s early DAO rollback would be much harder now because stolen funds would move beyond the chain&\#x27;s reach and dependent cryptocurrencies would also be reverted, possibly leading to lawsuits. Another asked whether public-key exposure truly makes funds recoverable, and a third questioned why crypto would be hit harder than banking by broken encryption.

<details><summary>References</summary>
<ul>
<li><a href="https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901">How to hard-fork to save most users&#x27; funds in a quantum emergency</a></li>
<li><a href="https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901?page=2">How to hard-fork to save most users&#x27; funds in a quantum emergency</a></li>

</ul>
</details>

**Tags**: `#Ethereum`, `#quantum computing`, `#blockchain security`, `#hard forks`, `#cryptography`

---

<a id="item-tech-news-9"></a>
### [Chrome to stop trusting ECDSA P-256 CA keys in 2027](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 7.0/10

Chrome&\#x27;s security team said on December 3 that Chrome intends to stop trusting certification authority keys that use ECDSA P-256 \(secp256r1\) as of March 15, 2027; sites whose certificate chains depend on such CAs must obtain new certificates or visitors will see a full-screen warning page. On the same day, Mozilla said Firefox will adjust its key-share configuration in response to NSA advice to migrate to post-quantum cryptography, preferring P-384 over P-256 when a hybrid post-quantum option cannot be used. Both are announced plans rather than shipped behavior, and the supplied material does not include the full technical rationale from either vendor.

hackernews · arwt · Dec 4, 05:16 · [Discussion](https://news.ycombinator.com/item?id=50756729)

**「Background」** ECDSA P-256 \(secp256r1\) is an elliptic-curve signature algorithm commonly used in TLS certificates, and browser default-trust decisions determine whether certificates chaining to a given CA are accepted. Chrome&\#x27;s Root Program, launched in 2022, is the mechanism through which Google sets and enforces those default trust requirements.

**「Impact」** Site operators need to determine whether any CA key in their certificate chain uses ECDSA P-256 and arrange reissuance or a CA switch before March 15, 2027; the stated trigger is the CA key, so checking only the leaf certificate is not enough. Organizations that do not act face Chrome&\#x27;s full-screen warning page for affected connections.

**「Community Discussion」** Commenters debated the motive and scope: one cited an unverified Bruce Schneier blog update claiming ECC P-256 had been &quot;broken,&quot; while others asked why browsers are converging on the hybrid X25519MLKEM768 rather than SecP384r1MLKEM1024 and whether secp256k1 is also affected. These are reader questions and speculation, not confirmed explanations from Google or Mozilla.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome - The Keyword</a></li>
<li><a href="https://blog.google/security/new-security-requirements-adopted-by/">New security requirements adopted by HTTPS certificate industry</a></li>

</ul>
</details>

**Tags**: `#HTTPS`, `#Chrome`, `#post-quantum cryptography`, `#PKI`, `#ECDSA`

---

<a id="item-tech-news-10"></a>
### [How Far Behind Are Open-Weight Models? Analysis and Debate](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

A blog post on Sebastian Raschka&\#x27;s site analyzes how far open-weight AI models lag closed models for developers and researchers comparing model choices. It uses benchmark comparisons rather than announcing a new model release, and Hacker News commenters dispute whether those scores capture practical capability. The debate also covers the information and hardware asymmetry between open and closed labs.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**「Context」** Sebastian Raschka’s comparison tracks open-weight and proprietary LLMs from 2024 to 2026 and quantifies the gap in days: how long it took an open-weight model to reach a score previously achieved by a frontier proprietary model. That method makes benchmark scores the measuring stick, so the resulting lag estimate reflects benchmark-score lag rather than a direct test of practical task performance.

**「Impact」** For teams choosing models, the thread&\#x27;s concrete example is cost: one commenter says Deepseek Flash 1017 through a US provider with cache hits costs about $7 a month for near-constant use, and that they have not paid for frontier models in over six months. That is a single user&\#x27;s report, not an independent benchmark, so it supports workload-specific evaluation rather than a general claim that open-weight models are equivalent.

**「Community Discussion」** Commenters split on the framing: one argues the “race” mindset produces unhelpful benchmark comparisons because older models are adequate for many tasks with the right guardrails, while another says open models keep pace despite less information and hardware and that closed labs have benefited from open innovations such as GRPO. A third estimates the gap at 6–7 months based on the post&\#x27;s chart and warns that Western labs may be accelerating in a way Chinese models do not yet show.

<details><summary>References</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open - Weight ... | Sebastian Raschka , PhD</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#AI benchmarks`, `#model evaluation`, `#open source AI`, `#community discussion`

---

<a id="item-tech-news-11"></a>
### [Intellectual Debt After Generative AI: When Coders Outsource Judgment](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 7.0/10

Noema Magazine has published an essay, “Intellectual Debt After Generative AI,” arguing that generative AI can create intellectual debt when developers delegate understanding and technical judgment rather than only implementation. A Hacker News discussion around the piece focused on where that line falls in AI-assisted coding, connecting it to code review, maintainability, and technical decision-making. The item reports an argument and a discussion, not a new tool, benchmark, or measured result.

hackernews · theanonymousone · Dec 4, 07:24 · [Discussion](https://news.ycombinator.com/item?id=50757517)

**「Background」** “Intellectual debt” has circulated as a counterpart to technical debt: the understanding a team or institution owes when it depends on systems, or outputs, whose reasoning it cannot reconstruct. The NOEMA essay extends that framing beyond software to institutions, arguing that organizations accrue intellectual debt when they continue to claim the authority of expertise while neglecting the practices that sustain it, and it draws on recent cognitive-science and education research — including MIT&\#x27;s “Your Brain on ChatGPT” work — to argue that routinely outsourcing writing, coding and problem-solving to large language models erodes critical thinking.

**「Impact」** For teams using AI coding assistants, the discussion points to a review requirement: authors should be able to explain and maintain AI-generated changes before those changes are merged, because the team inherits the code and its future bugs.

**「Community Discussion」** Commenters largely agreed that delegating implementation is acceptable but delegating technical judgment is not; one described rejecting an AI-written pull request because the author could not explain code the team would have to maintain. Another cautioned that easy cognitive offloading can “dumb you down,” while a counterpoint described AI agents as producing “technical dividends” through faster CI/CD and improved monitoring.

<details><summary>References</summary>
<ul>
<li><a href="https://www.noemamag.com/intellectual-debt-after-generative-ai/">Intellectual Debt After Generative AI | NOEMA - noemamag.com</a></li>
<li><a href="https://explainx.ai/blog/intellectual-debt-generative-ai-noema-zittrain-december-2026">Intellectual Debt and AI: Cognitive Debt ChatGPT MIT Study ...</a></li>
<li><a href="https://tldr.tech/story/ff5a95da-177d-42d5-8c80-b3d71d2be08d">Author argues generative AI increases intellectual debt</a></li>

</ul>
</details>

**Tags**: `#generative AI`, `#intellectual debt`, `#AI-assisted coding`, `#software engineering`, `#cognitive offloading`

---

<a id="item-tech-news-12"></a>
### [SemiAnalysis: Amazon Trainium3 beats GB300 on performance per dollar](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 7.0/10

SemiAnalysis reports that Amazon&\#x27;s Trainium3 is now listed on InferenceX and shows better performance per dollar than Nvidia&\#x27;s GB300 in its evaluation, with microbenchmarks supporting Annapurna&\#x27;s ML-specific design; the supplied excerpt omits the underlying benchmark figures and pricing assumptions. At Re:Invent 2026, Amazon also introduced Trainium3SR, an SRAM-based low-latency decode chip, and released Amazon Ergo, a 1.1-trillion-parameter open-weights mixture-of-experts model with 55 billion active parameters. CEO Andy Jassy said on Amazon&\#x27;s Q3 2026 earnings call that Trainium3 would be sold externally next year, and Annapurna now operates as a separate organization under Peter DeSantis reporting to Jassy rather than to the AWS CEO.

rss · Semianalysis · Dec 4, 04:01

**「Background」** SemiAnalysis previously covered Amazon&\#x27;s custom silicon in a Trainium2 deep dive and later described Trainium3 as an &quot;Amazon Basics TPU,&quot; establishing the trajectory that the new benchmark analysis evaluates. In December 2025, Amazon moved Annapurna, its internal silicon group, under a separate organization led by Peter DeSantis that reports directly to CEO Andy Jassy rather than the AWS CEO, giving it a distinct P&amp;L outside AWS; Jassy said on the Q3 2026 earnings call that external Trainium3 sales would begin the next year.

**「Impact」** For AI inference teams, the relevant comparison is cost efficiency rather than peak throughput: SemiAnalysis&\#x27;s claim puts Trainium3 ahead of GB300 on performance per dollar, but the excerpt does not provide the benchmark configuration or prices needed to verify that result. External merchant availability is only planned for next year, so customers cannot yet buy Trainium3 outside AWS.

**Tags**: `#Amazon Trainium3`, `#AI accelerators`, `#custom silicon`, `#inference benchmarking`, `#Annapurna`

---

<a id="item-tech-news-13"></a>
### [TechCrunch: bank applicants&\#x27; SSNs reached Reddit and X via tracking code](https://techcrunch.com/2026/12/03/us-banks-are-sharing-social-security-numbers-with-advertising-giants-reddit-and-x/) ⭐️ 7.0/10

A TechCrunch report states that US banks have been passing the Social Security numbers and other personal information of people applying for bank accounts to technology and advertising companies, including Reddit and X, through data-collecting code embedded in online applications. According to the report, one bank removed the offending code after researchers flagged the practice. The available excerpt does not name the affected banks, say how many were involved, or describe how the tracking code was implemented or how long it operated, so the full scope of the exposure is not established here. The finding rests on the researchers&\#x27; account as reported by TechCrunch rather than on an independently published technical analysis.

rss · TechCrunch · Dec 3, 22:10

**「Background」** The mechanism described is third-party tracking code embedded in bank websites, where analytics or advertising scripts can capture data entered into application forms. Digital Trends reported that researchers found U.S. banks and credit unions transmitted hashed personal data to Reddit and X before customers submitted their applications, and TechCrunch reported that one bank removed the code after researchers flagged it.

**「Impact」** For anyone who has submitted an online bank account application, the reported exposure involves data that cannot be reissued the way a compromised card number can, leaving applicants dependent on the affected institutions for notification and remediation. For engineers who maintain customer-facing forms that collect regulated identifiers, the report points to third-party tags and analytics embeds on application pages as the element warranting audit, since the described leak occurred through data-collecting code rather than a breach of a bank&\#x27;s own systems.

<details><summary>References</summary>
<ul>
<li><a href="https://tech.yahoo.com/cybersecurity/articles/us-banks-sharing-social-security-221001482.html">US banks are sharing Social Security numbers with advertising ...</a></li>
<li><a href="https://www.digitaltrends.com/computing/you-havent-even-submitted-your-bank-application-but-reddit-and-x-could-already-have-your-personal-data/">You haven&#x27;t even submitted your bank application, but Reddit ...</a></li>
<li><a href="https://www.renascence.io/news/223720/us-banks-shared-social-security-numbers-with-reddit-and-x-ad-platforms">US Banks Shared Social Security Numbers With Reddit and X Ad ...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#security`, `#ad-tech`, `#data-leak`, `#web-tracking`

---

<a id="item-tech-news-14"></a>
### [NSA issues six-step post-quantum cryptography migration checklist](https://arstechnica.com/gadgets/2026/12/the-nsas-six-steps-to-prepare-for-post-quantum-cryptography/) ⭐️ 7.0/10

The NSA issued an advisory memo, “Immediate Actions to Push Toward Post-Quantum,” urging National Security Systems operators to accelerate migration to post-quantum cryptography and align with Executive Order 14412. The memo lays out six ordered steps, starting with inventorying cryptographic systems and dependencies across TLS, IPsec, SSH, PKI, Wi-Fi, credentials, and code signing, then hardening or replacing vulnerable systems. It prioritizes systems that do not use CNSA 2.0 algorithms, advises CNSA 1.0 as a baseline where post-quantum algorithms are unsupported, and directs anything that cannot meet even CNSA 1.0 into a mitigation plan with hardware refresh as the eventual fix. The guidance is a checklist of recommended actions, not a claim that post-quantum cryptography deployment is complete.

rss · Ars Technica · Dec 3, 22:46

**「Background」** Post-quantum migration is driven by the eventual arrival of “Q-day,” when a sufficiently mature quantum computer could break the RSA and elliptic-curve cryptosystems that underpin much of today’s security. The NSA memo is an ordered checklist emphasizing “quick wins with the broadest reach first,” and UzDaily reports that the seven-page document sets no new transition deadlines, instead aligning with the government’s existing plan under Executive Order 14412.

**「Procurement lead time is the binding constraint」** The memo&\#x27;s own ordering makes the first step the heaviest lift: administrators must inventory systems by algorithm suite, and anything that cannot be upgraded even to CNSA 1.0 goes onto a mitigation plan that the NSA says will eventually require a hardware refresh — so those hosts need to be identified and budgeted now, not at a migration deadline. The advisory sets no new deadline of its own and aligns instead with Executive Order 14412, which sets federal dates of December 31, 2030 for PQC key establishment and December 31, 2031 for digital signatures, though those targets apply to high-value assets outside National Security Systems rather than to the NSS operators this checklist addresses.

<details><summary>References</summary>
<ul>
<li><a href="https://www.uzdaily.uz/ru/anb-ssha-prizvalo-uskorit-perekhod-na-postkvantovuiu-kriptografiiu/">АНБ США призвало ускорить переход на... — UzDaily.uz</a></li>
<li><a href="https://postquantum.com/security-pqc/trump-pqc-executive-order-2030-deadline/">EO 14412: Hard 2030 and 2031 Federal PQC Deadlines</a></li>
<li><a href="https://topfloorsecurity.com/resources/regulatory-radar/pqc-eo-14412/">EO 14412: Federal PQC Deadlines Set for 2030-31 | Top Floor</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NSA`, `#cybersecurity`, `#cryptography migration`, `#security policy`

---

<a id="item-tech-news-15"></a>
### [Mastodon 5.0 Released With Redesigned UI and Moderation Tools](https://www.solidot.org/story?sid=86076) ⭐️ 7.0/10

Mastodon released version 5.0, a major update to the open-source federated microblogging platform. The release centers the post composer in a modal, makes core features easier to find, and consolidates moderation tools onto a single page. It also reduces the number of notifications sent to other servers when an account is deleted, and lets users create custom feeds in the sidebar and switch between them; the sidebar can now be collapsed. The source describes these as release changes but does not provide independent performance measurements or details on upgrade compatibility.

rss · Solidot · Dec 4, 08:26

**「Background」** Mastodon is an open-source, decentralized microblogging platform whose independent servers, or instances, interoperate through federation rather than a single central service. Because accounts and posts span multiple servers, features such as moderation, account deletion, and cross-server notifications involve coordination beyond one site.

**Tags**: `#Mastodon`, `#Fediverse`, `#Open Source`, `#Social Media`, `#Software Release`

---

<a id="item-tech-news-16"></a>
### [China&\#x27;s MIIT Seeks Comment on Humanoid Robot Ethics Standard](https://www.solidot.org/story?sid=86074) ⭐️ 7.0/10

China&\#x27;s Ministry of Industry and Information Technology has opened a public consultation on nine draft mandatory national standards, one of which sets ethical design requirements for humanoid robots. The draft would require robots to periodically remind users that they are not human, obtain user consent before physical contact, and provide a one-click way to turn off an emotional-companionship mode. It would also require basic safety and companionship functions to remain free with no paywall. The drafting group includes humanoid-robot makers such as Unitree, and the proposal remains a draft open for comment; the report notes China is the world&\#x27;s largest humanoid-robot producer, with output expected to exceed 100,000 units this year.

rss · Solidot · Dec 4, 07:33

**「Background」** China’s mandatory national standards go through drafted plan projects and public consultation before they can be finalized and take effect. The MIIT notice covers nine standards, with the humanoid-robot ethics requirements as one part of the package, so the provisions described remain proposals rather than enforceable rules.

**「Compliance impact」** If finalized, humanoid-robot makers subject to the standard would need to redesign interaction flows to add periodic non-human reminders, obtain consent before physical contact, and provide a one-click exit from emotional modes, while keeping basic safety and companionship functions free. That creates a concrete product-design and compliance burden for vendors in the drafting group, such as Unitree, as well as others selling into China.

<details><summary>References</summary>
<ul>
<li><a href="https://explainx.ai/blog/china-miit-humanoid-robot-ethics-emotional-dependence-draft-december-2026">China MIIT Humanoid Robot Ethics Draft: Emotional Dependence ...</a></li>
<li><a href="https://www.unite.ai/miit-unit-consults-on-nine-proposed-mandatory-humanoid-standards/">MIIT Unit Consults on Nine Proposed Mandatory Humanoid Standards</a></li>

</ul>
</details>

**Tags**: `#humanoid robots`, `#AI ethics`, `#safety standards`, `#regulation`, `#China tech policy`

---

<a id="item-tech-news-17"></a>
### [ETH Zurich-led study finds AI agents can mass-profile people cheaply](https://www.ifanr.com/1698594?utm_source=rss&amp;utm_medium=rss&amp;utm_campaign) ⭐️ 7.0/10

An ETH Zurich–led team, with Cedar Research and METR, published a Dec. 1 paper reporting that AI agents can assemble detailed personal profiles from public web sources and commercial data services at a fraction of professional investigator costs. In tests with about 140 consenting volunteers, profiles averaged 12,800 words and 12 photos and cost about $100 each; among 89 participants who read theirs, 80% found at least one shocking item, the median was 11 surprises, accuracy was rated 8.2/10, and 27% said the material could cause serious harm. On a smaller seven-person, 88-question benchmark, three experienced private investigators averaged 55% at $284, while the AI reached 55% for $16 and 78% for $70. The researchers withheld the agent’s implementation to limit abuse.

rss · iFanr · Dec 4, 08:48

**「Background」** The study builds on the concept of “practical obscurity”: public records and posts are scattered across sites, and the effort required to aggregate them has historically shielded ordinary people from sustained investigation. The arXiv paper argues that agentic AI changes that calculus by automating cross-source collection and inference at low cost, a capability previously affordable mainly for a small number of high-profile targets.

**「Impact」** The results imply that organizations deploying or relying on agentic web research cannot treat high accuracy as reliability: 97% of volunteers found at least one error in their profile, and 13% of evaluated false statements were judged potentially seriously harmful. The authors argue that AI developers should assess intrusive profiling of individuals as a misuse risk before model release, alongside cyber-offense evaluations.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/html/2612.02638">AI Agents Enable Mass Profiling - arXiv.org</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#privacy`, `#security`, `#mass profiling`, `#AI safety`

---

<a id="item-tech-news-18"></a>
### [Anthropic opens public beta of Claude Terraform provider](https://x.com/ClaudeDevs/status/2128621163396088106) ⭐️ 7.0/10

Anthropic has launched a public beta of its Terraform provider, \`anthropics/anthropic\`, allowing developers to create and manage Claude managed agents, workspaces, and members through configuration code. Configurations can be versioned alongside other infrastructure and changes previewed and reviewed before they are applied; in a demo, one command created a workspace, a member, and an agent.

telegram · zaihuapd · Dec 4, 04:35

**「How the provider fits Terraform」** A Terraform provider is the plugin that translates Terraform configuration into API calls for a specific platform. Anthropic&\#x27;s provider exposes organization resources such as workspaces, service accounts, environments, and vaults, along with Claude Managed Agents, as Terraform resources, allowing \`terraform plan\` to preview changes before they are applied.

**「Impact」** Teams using Terraform can bring Claude workspace, membership, and agent setup into their existing plan-and-review workflows instead of managing those resources separately. Because this is a public beta, no general-availability date or long-term interface stability is stated.

<details><summary>References</summary>
<ul>
<li><a href="https://registry.terraform.io/providers/anthropics/anthropic/latest/docs">Docs overview | anthropics/anthropic | Terraform | Terraform ...</a></li>
<li><a href="https://www.computelabs.ai/research/2026-12-03/anthropic-opened-terraform-provider-public-beta-testing-letting-developers">Anthropic opened its Terraform provider for public beta ...</a></li>

</ul>
</details>

**Tags**: `#Terraform`, `#Anthropic`, `#Claude`, `#Infrastructure as Code`, `#AI agents`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [vLLM&\#x27;s Day-0 Serving Stack for Qwen4-35B-A3B](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 8.0/10

rss · vLLM Blog · Dec 4, 00:00

**「Background」** Qwen4-35B-A3B, the first open model of the Qwen4 series, is a multimodal MoE with 35B total but only 3B active parameters, plus a 20B N-gram embedding table, a 2B MTP module and a native 1M-token context. That mix — tiny active compute, huge side tables, very long context — is what makes serving it awkward, and vLLM reports day-0 support on NVIDIA Blackwell and Hopper, AMD MI350X/MI355X and Alibaba T-Head Zhenwu PPUs.

**「Solution」** The memory problem is solved by placement and sparsity. vLLM keeps the N-gram table in pinned host memory \(20.5 GB in the FP8 checkpoint\) and gathers the few rows each token reads on a side stream while the preceding layer runs. Only the 10 Qwen Sparse Attention layers hold a KV cache, stored in NVFP4 via FlashInfer kernels \(CAKE and PrimTS on datacenter Blackwell, sparse paged attention on Ada/Hopper, CAKE on RTX Pro Blackwell\), while the 30 Gated DeltaNet layers keep a fixed-size state; a 1M-token context therefore costs 8 GiB instead of the 80 GiB that BF16 full attention in all 40 layers would need. Because 3B active parameters make a decode step roughly 4 ms, the team&\#x27;s remaining effort went into per-step overhead: MTP draft steps 2 and 3 now update indexer metadata in place on the GPU so they replay as one CUDA graph, top-k/top-p masking for MTP verification is split across SMs rather than one program per token \(a 4-position verify previously used at most 4 of 148 SMs\), and programmatic dependent launch overlaps dependent kernels in the gated-residual and DeltaNet chains. On one B300 the FP8 model reaches 514 output tok/s for a single request and 336 tok/s at four concurrent requests, with 2.25 accepted tokens per MTP step. For RL, VLLM\_BATCH\_INVARIANT=1 on GB200 gave bitwise-identical rollout and Megatron-LM logprobs — 0 of 682,536 mismatches over 10 DAPO steps, versus 97.8% token divergence without it — while keeping NVFP4 KV, FP8 indexer, MTP-3, prefix caching and CUDA graphs, at 92.7% of standard rollout throughput \(6,322 tok/s\).

**「Takeaway」** The author&\#x27;s point is that day-0 support for a small-active-parameter MoE is less a port than a campaign against memory footprint and per-step latency, where host-resident tables, sparse NVFP4 caches and PDL each buy real headroom. The RL result further argues that bitwise determinism is now attainable alongside the recommended serving optimizations, at a measurable but modest throughput cost.

**Tags**: `#vLLM`, `#LLM inference`, `#MoE`, `#KV cache quantization`, `#batch invariance`

---

<a id="item-tech-blog-2"></a>
### [AI Mathematics Relies on Natural-Language Proofs, Not Brute Force](https://seangoedecke.com/ai-mathematics-does-not-rely-on-brute-force/) ⭐️ 6.0/10

rss · Sean Goedecke · Dec 4, 00:00

**「Background」** Sean Goedecke argues against the common view that AI&\#x27;s recent mathematical results come from brute force—generating millions of candidate proofs for a formal checker such as Lean to filter—while acknowledging that most lab work happens behind closed doors.

**「Solution」** The evidence he cites points to a different pipeline: models find proofs in natural language, write them up, and only later formalize them in Lean for verification. OpenAI&\#x27;s August proofs were prepared into manuscripts before formalization, and its October results were discovered in natural language on October 16 and formalized the next day; Kevin Buzzard reports being told that the May Unit Distance disproof was formalized by a separate group a week later, and that a colleague generated a counterexample with Sol before turning to Fable for Lean. Anthropic&\#x27;s Riemann Hypothesis lower-bound work was supposedly produced informally before formalization, and a released subagent transcript contains natural-language reasoning but no Lean code. The author notes that brute-force-style efforts exist—DeepMind&\#x27;s AlphaProof uses a formalized approach and Harmonic&\#x27;s Aristotle mixes formal search with natural language—but says they do not explain the headline results. He concedes that LLM proofs may try many human-like lines of reasoning and have not yet produced brand-new mathematical ideas, but argues they combine existing ideas more like human mathematicians than like exhaustive solvers. He suggests the brute-force story survives because it protects the belief that AI cannot have creative insight.

**「Takeaway」** Goedecke concludes that headline AI mathematics is best explained by human-like natural-language reasoning followed by formal verification, not exhaustive search; the brute-force framing, in his view, is misleading and mainly serves to explain away evidence of AI creativity.

**Tags**: `#AI mathematics`, `#Lean formalization`, `#LLM reasoning`, `#proof generation`, `#AI capability evaluation`

---

<a id="item-tech-blog-3"></a>
### [Enabling Post-Quantum SSH on Windows via a One-Line winget Install](https://www.appinn.com/windows-ssh-post-quantum-cryptography/) ⭐️ 5.0/10

rss · Appinn · Dec 4, 06:21

**「Background」** Windows 10/11 users face a more basic obstacle than macOS users did: the OpenSSH client shipped with the OS has no post-quantum algorithms at all. The author frames the motivation around &quot;harvest now, decrypt later&quot; attacks, where traffic captured today is stored until quantum computers—or AI-driven cryptanalysis—can break the classical key exchange protecting it.

**「Solution」** The author&\#x27;s check is two commands in PowerShell: \`ssh -V\` for the version and \`ssh -Q kex\` to list supported key-exchange algorithms; if no name begins with sntrup or mlkem, the client is still classical. A live connection can be inspected with \`ssh -vT git@github.com 2&gt;&amp;1 \| Select-String &quot;kex: algorithm:&quot;\`. On the author&\#x27;s Windows 11 machine the built-in client was OpenSSH\_for\_Windows\_9.5p2, and the version table shows no PQ support at all through 9.8 \(October 2024\). Microsoft&\#x27;s separately maintained Win32-OpenSSH project is the way out: an elevated PowerShell running \`winget install &quot;openssh preview&quot; --override &quot;ADDLOCAL=Client&quot;\` installs the preview client, after which PowerShell must be reopened and the tests rerun. Support first appears in 10.0 — released October 2025, when Microsoft&\#x27;s 10.0.0.0p2-Preview announced two hybrid post-quantum key-exchange algorithms — adding both SNTRUP761 and ML-KEM-768, and continues in 10.4 \(October 2026\). The author also notes a shortcut: Git for Windows already bundled OpenSSH 10.5p1, newer than Microsoft&\#x27;s standalone build, offering four hybrid algorithms \(mlkem768x25519-sha256, mlkem768nistp256-sha256, sntrup761x25519-sha512 and its @openssh.com variant\), verifiable via the full path \`C:\\Program Files\\Git\\usr\\bin\\ssh.exe\`. No SSH keys are regenerated and no per-server login details need reconfiguring. The guide does not address whether the remote server supports the same algorithms, how negotiation defaults are set, or how to fall back.

**「Takeaway」** For Windows users, post-quantum SSH is a client upgrade rather than a configuration change: the &quot;one line&quot; is a winget install of the OpenSSH preview, and the protection it buys is only real once the other end of the connection also speaks the hybrid algorithms.

**Tags**: `#SSH`, `#后量子密码学`, `#Windows`, `#OpenSSH`, `#Win32-OpenSSH`

---

<a id="item-tech-blog-4"></a>
### [Enabling Post-Quantum SSH Key Exchange on macOS With One Config Line](https://www.appinn.com/macos-ssh-post-quantum-cryptography/) ⭐️ 5.0/10

rss · Appinn · Dec 4, 03:12

**「Background」** 你看到的内容可能由第三方 AI 基于小众软件文章提炼总结而成，可能与原文真实意图存在偏差。不代表小众软件观点和立场。请&lt;a href=&quot;https://www.appinn.com/macos-ssh-post-quantum-cryptography/&quot; target=&quot;\_blank&quot;&gt;点击链接阅读原文&lt;/a&gt;细致比对和校验。&lt;br /&gt;&lt;br /&gt;After major technology companies including Anthropic, OpenAI, Apple, Google and Microsoft jointly called for faster post-quantum cryptography \(PQC\) migration, the author offers a concrete first step for macOS SSH users. The article cites the “harvest now, decrypt later” risk: attackers may store encrypted traffic today and decrypt it once quantum computers become capable.

**「Solution」** The author notes that macOS’s built-in SSH client already supports hybrid post-quantum key exchange \(KEX\), but Apple’s configuration makes it prefer classical algorithms. Running \`ssh -v git@github.com 2&gt;&amp;1 \| grep &\#x27;kex: algorithm&\#x27;\` reports \`ecdh-sha2-nistp256\` for a classical ECDH connection; \`mlkem768x25519-sha256\` or \`sntrup761x25519-sha512\` outputs indicate hybrid PQC. The fix is one line atop \`~/.ssh/config\`: \`KexAlgorithms ^mlkem768x25519-sha256,sntrup761x25519-sha512@openssh.com\`; the caret raises them to top priority. No installation, admin rights, or reboot is needed, and unsupported servers fall back to classical KEX. Re-running the check showed \`mlkem768x25519-sha256\`. The author stresses this changes only KEX preference, not login keys, server authentication, or SSH itself, and servers must support PQC: OpenSSH 9.0+ defaults to sntrup761, 9.9+ adds ML-KEM, and 10.0+ prioritizes it. The post gives compatibility tables but no independent performance tests or broader tradeoff analysis.

**「Takeaway」** The author frames this as a low-friction first step, not a full PQC upgrade: it protects new SSH key exchanges when both endpoints support hybrid algorithms, while authentication and the rest of the SSH stack remain unchanged.

**Tags**: `#Post-Quantum Cryptography`, `#SSH`, `#macOS`, `#OpenSSH`, `#Key Exchange`

---

<a id="item-tech-blog-5"></a>
### [Chrome to Stop Trusting ECDSA P-256 Certificates in 2027](https://www.appinn.com/chrome-distrust-ecdsa-p256-certificates/) ⭐️ 4.0/10

rss · Appinn · Dec 4, 09:47

**「Background」** 你看到的内容可能由第三方 AI 基于小众软件文章提炼总结而成，可能与原文真实意图产生偏差。不代表小众软件观点和立场。请&lt;a href=&quot;https://www.appinn.com/chrome-distrust-ecdsa-p256-certificates/&quot; target=&quot;\_blank&quot;&gt;点击链接阅读原文&lt;/a&gt;细致比对和校验。&lt;br /&gt;&lt;br /&gt;On December 3, Google announced that from March 15, 2027, Chrome will stop trusting certificate authorities whose certificates use ECDSA P-256 keys, the widely deployed elliptic-curve signature algorithm that lets browsers verify a site&\#x27;s identity over HTTPS. Affected sites will show a full-screen security warning, and Google says it has contacted every CA using the affected keys — leaving them roughly three months of runway.

**「Solution」** The author&\#x27;s central puzzle is why P-256 specifically, and why so fast. RSA and ECDSA P-384 lack quantum resistance too, yet are not on the list; Google even recommends CNSA 1.0 algorithms such as RSA-3072 and ECDSA P-384 as an interim step, which undercuts a purely post-quantum rationale since those will eventually need replacing as well. The article links the timing to recent claimed AI breakthroughs in cryptography — it notes eight major tech companies speaking out one day earlier and Google naming a specific algorithm a day later — but explicitly flags this as unproven: Google has not published a technical reason for the urgent distrust, has not confirmed any tie to AI cryptanalysis research, and no public evidence shows P-256 is breakable under real-world conditions. Separately, Google plans to push Merkle Tree Certificates in early 2027, which the author describes as a way to reduce the network transmission overhead of post-quantum signatures ahead of a broader migration.

**「Takeaway」** The author&\#x27;s conclusion is that regardless of the undisclosed motive, the migration of the internet&\#x27;s encryption infrastructure has shifted from advocacy to enforced, dated execution. Ordinary users need do nothing for now, but site operators should start checking which certificates they serve.

**Tags**: `#HTTPS 证书`, `#ECDSA P-256`, `#Chrome`, `#后量子密码学`, `#技术新闻`

---

<a id="item-tech-blog-6"></a>
### [WSM Brings macOS Apps to Windows via Virtualization](https://www.appinn.com/wsm-macos-apps-on-windows/) ⭐️ 4.0/10

rss · Appinn · Dec 4, 09:06

**「Background」** 你看到的内容可能由第三方 AI 基于小众软件文章提炼总结而成，可能与原文真实意图存在偏差。不代表小众软件观点和立场。请&lt;a href=&quot;https://www.appinn.com/wsm-macos-apps-on-windows/&quot; target=&quot;\_blank&quot;&gt;点击链接阅读原文&lt;/a&gt;细致比对和校验。&lt;br /&gt;&lt;br /&gt;WSM \(Windows Subsystem for macOS\) is a newly released experimental project that, according to 小众软件, runs a full macOS Tahoe system in the background and exposes Mac applications as separate windows on the Windows desktop. Instead of presenting a complete macOS desktop, it appears as a launcher from which users can start Safari, Terminal, and other Mac software much like ordinary Windows programs.

**「Solution」** Under the hood, the project combines QEMU, OpenCore, EDK2, and the reims-vgpu virtual GPU, automatically downloading and installing macOS from Apple’s servers. It supports launching apps from the Start menu or taskbar, shared clipboard, access to Windows disks from macOS, installation of .dmg, .pkg, and .app packages, Metal acceleration through the virtual GPU, and pausing the VM when idle; users have also reached the hidden macOS desktop over VNC. The requirements are Windows 10 21H2 or Windows 11 x64, hardware virtualization, at least 6 GB of RAM, a Vulkan-capable GPU, and an SSD, while the 64 MB installer still pulls nearly 20 GB of macOS data and the developer reports an 18.7 GB virtual disk. The author relays the developer’s timings—47–49 s cold boot, about 2.5 s to resume and open an app, 1.4–2.4 s to launch an app while running, and a median 46 ms input-to-display latency—but stresses that this is an Intel macOS build, so Apple Silicon-only apps cannot run, and no public cases yet show Xcode or Final Cut Pro working. As of version 0.2.3 on December 4, 2026, many users report installation failures at 42%, 92%, or 96%, and one instance was stuck after reaching the login screen, though the developer said a fix was coming that day.

**「Takeaway」** WSM is an intriguing proof of concept that macOS applications can be integrated into Windows through a hidden virtual machine, but its early reliability, Intel-only compatibility, and unproven support for demanding software mean it is not yet a dependable workflow. The author’s conclusion is to treat it as a weekend experiment rather than a production-ready bridge.

**Tags**: `#macOS虚拟化`, `#Windows`, `#QEMU`, `#虚拟GPU`, `#实验性项目`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Coinbase and Blockchain.com lend Trump Media $450 million to meet debt deadline](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 8.0/10

Coinbase and Blockchain.com, major donors in the 2026 midterm elections, lent Trump Media a combined $450 million — $250 million from a Coinbase subsidiary and $200 million from a Blockchain.com affiliate — to help meet a nearly $900 million debt repayment deadline, pledging bitcoin as collateral, according to a securities filing.

rss · CNBC Finance · Dec 3, 16:13

**「Background」** Trump Media took on the debt in 2025 to fund bitcoin investments, and all $883.5 million still held by investors was recalled on Nov. 30; the Coinbase loan came less than a month after the Trump administration granted Coinbase final conditional approval for a national trust bank.

**「Impact」** Trump Media now faces regular interest payments — 8.15% a year on Blockchain.com’s loan and a Federal Reserve-linked rate on Coinbase’s — and has pledged bitcoin that could be lost if it defaults.

**Tags**: `#Trump Media`, `#Coinbase`, `#Blockchain.com`, `#crypto regulation`, `#political donations`

---

<a id="item-finance-news-2"></a>
### [India&\#x27;s central bank unexpectedly raises benchmark rate by half a point to 6%](https://news.rthk.hk/rthk/ch/component/k2/1880320-20261204.htm) ⭐️ 8.0/10

The Reserve Bank of India raised its benchmark interest rate by 50 basis points to 6%, double the 0.25-point increase economists had expected. The central bank said headline inflation has climbed above 6% and that inflation pressures are becoming entrenched, adding that it may raise rates further if conditions require.

rss · RTHK Finance · Dec 4, 07:16

**「Background」** The benchmark repo rate — the rate at which the Reserve Bank of India lends short-term funds to commercial banks — had been held at 5.5% at the monetary policy committee&\#x27;s August meeting, according to the RBI, so the half-point move raises it above that level.

**「Who is affected」** Indian households and businesses with loans linked to the benchmark rate face higher borrowing costs, a mechanism experts cited by Fortune India say could weigh on consumption and investment and test India&\#x27;s growth outlook.

<details><summary>References</summary>
<ul>
<li><a href="https://www.rbi.org.in/scripts/PublicationsView.aspx?id=23426">Publications | Official Website of Reserve Bank of India</a></li>
<li><a href="https://www.fortuneindia.com/economy/rbis-50-bps-rate-hike-raises-borrowing-costs-puts-growth-outlook-to-test-experts/173892">RBI&#x27;s 50-bps Rate Hike: Impact on Borrowing Costs and Growth ...</a></li>

</ul>
</details>

**Tags**: `#India monetary policy`, `#central bank rate hike`, `#inflation`, `#interest rates`, `#emerging markets`

---

<a id="item-finance-news-3"></a>
### [CFTC Proposes Review of Prediction-Market Incentives and Tighter Marketing Rules](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 7.0/10

The Commodity Futures Trading Commission proposed rules that would require prediction-market exchanges to obtain agency review of incentive programs before launching them and tighten marketing standards, including liability for third-party advertising. The proposal, now open for public comment, would also bar marketing with material falsehoods and claims that derivatives trading is appropriate for all people.

rss · CNBC Finance · Dec 3, 19:08

**「Background」** CFTC-regulated prediction-market exchanges such as Kalshi let users trade contracts on real-world outcomes, and their incentive programs previously only needed self-certification by the exchange—approval without advance agency review—rather than prior CFTC scrutiny.

**「Impact」** If finalized, platforms such as Kalshi and Polymarket would need CFTC approval for reward programs and could face liability for third-party ads, adding compliance burdens as they court retail traders.

<details><summary>References</summary>
<ul>
<li><a href="https://kalshi.com/">Kalshi - Prediction Market for Trading the Future</a></li>

</ul>
</details>

**Tags**: `#prediction markets`, `#CFTC regulation`, `#retail trading protections`, `#Kalshi`, `#Polymarket`

---

<a id="item-finance-news-4"></a>
### [Alstom selected for £1.7bn UK rail fleet deal](https://www.bbc.co.uk/news/articles/c3vg2kq44gx1o?at_medium=RSS&amp;at_campaign=rss) ⭐️ 7.0/10

Alstom has been selected to supply a new train fleet under a £1.7bn rail deal, with the trains to be built at its Derby works, the BBC reported. The report did not identify the customer, the number of trains, or a delivery timetable.

rss · BBC Business · Dec 3, 12:36

**「Background」** The order covers 149 trains for Southeastern and is the first major fleet order since the operator moved into public ownership in 2021; it is described as the UK’s largest-ever mainline train order by number of units.

<details><summary>References</summary>
<ul>
<li><a href="https://eandt.theiet.org/2026/12/03/ps1-7bn-government-order-149-trains-serve-south-east">£1.7bn Alstom deal will deliver 149 new trains for ...</a></li>

</ul>
</details>

**Tags**: `#Alstom`, `#rail manufacturing`, `#UK industry`, `#contract award`, `#Derby`

---

<a id="item-finance-news-5"></a>
### [TeraWulf seeks $5bn bond for Anthropic-linked data centre](https://www.ft.com/content/e72636f9-7cc4-483f-b280-7244627dbb56?syn-25a6b1a6=1) ⭐️ 7.0/10

TeraWulf, an Anthropic data-centre partner, is seeking $5 billion in a bond offering to fund construction of a Kentucky data-centre facility linked to Anthropic, the Financial Times reported.

rss · FT Markets · Dec 4, 04:00

**「Background」** The offering is TeraWulf’s first since its IPO and would fund a Kentucky data-center campus leased to Anthropic for 20 years, with the debt backed by that lease and Google credit support, the FT reported.

<details><summary>References</summary>
<ul>
<li><a href="https://cryptobriefing.com/terawulf-5-billion-bond-sale-kentucky/">TeraWulf plans $3.5 billion debt raise for Kentucky AI data ...</a></li>
<li><a href="https://fourweekmba.com/ai-terawulf-seeks-5b-debt-for-anthropics-kentucky-campus-ft/">TeraWulf Seeks $5B Debt for Anthropic’s Kentucky Campus: FT</a></li>

</ul>
</details>

**Tags**: `#TeraWulf`, `#Anthropic`, `#bond offering`, `#data centers`, `#AI infrastructure`

---

<a id="item-finance-news-6"></a>
### [BP sets aside $6bn for outstanding Deepwater Horizon claims](https://www.ft.com/content/6d63978d-d57e-4a5b-b154-3ffd97f4dc40?syn-25a6b1a6=1) ⭐️ 7.0/10

BP has earmarked $6bn to cover outstanding claims tied to the 2010 Deepwater Horizon disaster, the UK oil major&\#x27;s effort to draw a line under one of the industry&\#x27;s worst environmental accidents. The item did not specify the timing of the payments or how the figure compares with earlier provisions.

rss · FT Markets · Dec 3, 19:01

**「Background」** The Deepwater Horizon was a drilling rig owned by Transocean and drilling for BP that exploded in April 2010 off the Louisiana coast, causing one of the industry’s worst environmental disasters.

**「Impact」** The $6bn set-aside means BP plans to use cash to settle the remaining claims, which the FT says is part of a wider effort to strengthen its balance sheet with this year’s higher oil-price windfall.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Deepwater_Horizon_explosion">Deepwater Horizon explosion - Wikipedia</a></li>
<li><a href="https://www.ft.com/content/6d63978d-d57e-4a5b-b154-3ffd97f4dc40?syn-25a6b1a6=1">BP earmarks $ 6 bn for outstanding Deepwater Horizon claims</a></li>

</ul>
</details>

**Tags**: `#BP`, `#Deepwater Horizon`, `#oil and gas`, `#legal liabilities`, `#corporate provisions`

---

<a id="item-finance-news-7"></a>
### [Nasdaq, NYSE to Launch 23-Hour Trading From Dec 6](https://news.rthk.hk/rthk/ch/component/k2/1880301-20261204.htm) ⭐️ 7.0/10

Nasdaq and the New York Stock Exchange will begin 23-hour trading five days a week from Dec 6, pausing only from 8pm to 9pm US time each night. A BSS Securities co-CEO, Hui Yik-bun, said the overlap with Hong Kong trading hours could let investors act immediately on price gaps between Hong Kong-listed shares and their US depositary receipts, potentially lifting turnover in some Hong Kong stocks.

rss · RTHK Finance · Dec 4, 04:09

**「Background」** Hong Kong Exchanges and Clearing \(HKEX\) published a discussion paper on 3 December 2026 seeking market views until 29 January 2027 on adding early-morning and evening trading sessions, a move that could extend its securities trading day beyond the current 5.5 hours.

<details><summary>References</summary>
<ul>
<li><a href="https://www.dimsumdaily.hk/hkex-consults-market-on-extending-stock-trading-to-15-5-hours-with-morning-and-evening-sessions%EF%BF%BC/">HKEX consults market on extending stock trading to 15.5 hours ...</a></li>
<li><a href="https://clb.org.hk/en/business/HKEX-proposes-extended-trading-hours-with-early-morning-and-44fd47">HKEX proposes extended trading hours with early morning and ...</a></li>

</ul>
</details>

**Tags**: `#US stock exchanges`, `#extended trading hours`, `#Hong Kong stocks`, `#ADR arbitrage`, `#HKEX`

---

<a id="item-finance-news-8"></a>
### [Trump Signs Law Easing Power Infrastructure Permitting](https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-trump-signs-bipartisan-american-affordability-and-jobs-act-into-law/) ⭐️ 7.0/10

President Trump signed the &quot;Bipartisan American Affordability and Jobs Act&quot; into law, shortening environmental review and permitting for power stations, transmission grids and pipelines and barring later administrations from intervening in already-approved projects, with data-center operators required to cover all transmission costs. Trump said the US would catch up with China, while environmental groups called the law the biggest rollback of environmental protection in 60 years.

telegram · zaihuapd · Dec 4, 01:20

**「Background」** The measure is the Bipartisan American Affordability and Jobs Act of 2026 \(S. 5653\), which passed the Senate 62–33 on Nov. 19, 2026, and targets federal environmental review and permitting under laws including NEPA.

**「Impact」** Because data-center operators must now cover the full transmission costs their projects add to the grid, those expenses shift away from other utility ratepayers and onto the data-center industry, according to the New York Times&\#x27; description of the bill.

<details><summary>References</summary>
<ul>
<li><a href="https://bipartisanpolicy.org/explainer/explaining-the-senate-permitting-bill-the-bipartisan-american-affordability-and-jobs-act/">Explaining the Senate Permitting Bill, the Bipartisan ...</a></li>
<li><a href="https://www.congress.gov/crs_external_products/R/PDF/R49510/R49510.8.pdf">Bipartisan American Affordability and Jobs Act (BAAJA) of ...</a></li>
<li><a href="https://www.nytimes.com/2026/11/16/climate/permitting-bill-data-centers-electricity-rates.html">Permitting Bill Would Charge Data Centers Billions for Power - The...</a></li>

</ul>
</details>

**Tags**: `#US energy policy`, `#infrastructure permitting`, `#electricity grid`, `#data centers`, `#environmental regulation`

---

<a id="item-finance-news-9"></a>
### [美国初请失业金人数降至18.1万，为1969年以来最低](https://telegram.me/pelosi3/30662) ⭐️ 7.0/10

据报道，截至11月28日当周，美国初请失业金人数降至18.1万，低于19.5万的预期和19.1万的前值，为1969年以来最低水平。

telegram · pelosi3 · Dec 3, 13:41

**「Background」** Initial jobless claims are weekly counts of people filing for unemployment insurance for the first time, an early gauge of layoffs. The 1969 comparison is notable because the U.S. labor force was then less than half its current size, according to ZeroHedge.

<details><summary>References</summary>
<ul>
<li><a href="https://www.investing.com/economic-calendar/initial-jobless-claims-294">United States Initial Jobless Claims</a></li>
<li><a href="https://www.zerohedge.com/personal-finance/labor-market-strength-mocks-vibecession-jobless-claims-crash-lowest-1969">Labor Market Strength Mocks The &quot;Vibecession&quot; As Jobless Claims ...</a></li>

</ul>
</details>

**Tags**: `#US jobless claims`, `#labor market`, `#macroeconomic data`, `#US economy`

---

<a id="item-finance-news-10"></a>
### [US Congress Moves Closer to Stricter China AI Chip Limits](https://telegram.me/pelosi3/30670) ⭐️ 7.0/10

Bloomberg reported that the U.S. Congress is moving closer to passing stricter limits on Nvidia AI-chip and ASML semiconductor-equipment sales to China, after Senate Banking Committee Chairman Tim Scott agreed to attach three bills to must-pass defense legislation, according to people familiar with the matter. The package, which makes only minor changes to the AI Overwatch Act, Chip Security Act and Match Act, is expected to be unveiled as soon as this week but has not yet passed.

telegram · pelosi3 · Dec 4, 02:40

**「Background」** The three measures had already been added to the Senate version of the National Defense Authorization Act, the annual must-pass defense policy bill, in July 2026, and Senate Banking Chair Tim Scott’s backing was the last support needed to keep them in the final package.

**「Impact」** If enacted, the measures would directly constrain Nvidia&\#x27;s AI-chip sales to China and ASML&\#x27;s equipment exports, affecting both companies and their China-related business.

<details><summary>References</summary>
<ul>
<li><a href="https://ari.us/senate-ndaa-takes-major-step-to-strengthen-ai-chip-export-controls/">Senate NDAA Takes Major Step to Strengthen AI Chip Export ...</a></li>
<li><a href="https://www.politico.com/live-updates/2026/12/03/congress/scott-endorses-chip-measures-for-year-end-defense-bill-01191224">Scott endorses chip measures for year-end defense bill</a></li>

</ul>
</details>

**Tags**: `#美中科技政策`, `#AI芯片`, `#半导体出口管制`, `#英伟达/阿斯麦`, `#美国国会立法`

---

<a id="item-finance-news-11"></a>
### [OpenAI November Revenue Reportedly 20% Below Internal Target, WSJ Says](https://telegram.me/pelosi3/30671) ⭐️ 7.0/10

OpenAI’s November revenue was running at about a $50 billion annualized rate, roughly flat versus September and 20% below its internal target, The Wall Street Journal reported, citing people familiar. The report weighed on AI-related sentiment and U.S. stock futures, with Nasdaq futures down as much as 1.6%.

telegram · pelosi3 · Dec 4, 06:16

**「Background」** The internal target the November figure is measured against was set for the fourth quarter, and the Wall Street Journal had reported in recent months that OpenAI was already missing its revenue and new-user goals as it prepared for a possible initial public offering.

**「Market impact」** The report triggered a selloff in AI-linked technology stocks worldwide, as investors questioned whether the sector&\#x27;s heavy spending on chips and computing capacity will pay off.

<details><summary>References</summary>
<ul>
<li><a href="https://www.zerohedge.com/markets/bad-worse-openai-stuck-50-billion-20-below-its-own-q4-target-gpt-62-disappoints-and-token">&quot;From Bad To Worse&quot;: OpenAI Stuck At $50 Billion, 20... | ZeroHedge</a></li>
<li><a href="https://finance.yahoo.com/markets/stocks/articles/openai-falls-short-of-revenue-and-user-targets-as-it-races-toward-ipo-wsj-reports-031016046.html">OpenAI falls short of revenue and user targets as it races toward IPO ...</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-04/openai-is-falling-behind-internal-revenue-target-wsj-says">OpenAI Revenue Slowdown Report Fuels Global AI Selloff</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/04/openai-missing-revenue-targets-tech-sell-off">Fears over OpenAI missing revenue targets prompt tech sell-off</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#AI股`, `#美股期货`, `#营收不及预期`, `#市场担忧`

---