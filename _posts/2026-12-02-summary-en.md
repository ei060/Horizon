---
layout: default
title: "Horizon Summary: 2026-12-02 (EN)"
date: 2026-12-02
lang: en
---

> From 166 items, 23 important content pieces were selected

---

**Technology News**
1. [NSA issues advisory urging post-quantum cryptography transition](#item-tech-news-1) ⭐️ 8.0/10
2. [Astral&\#x27;s ty 1.0 reaches production readiness for Python type checking](#item-tech-news-2) ⭐️ 8.0/10
3. [AT Protocol launches Spaces public beta for private group data](#item-tech-news-3) ⭐️ 8.0/10
4. [Amazon releases Ergo, a 1.1T-parameter open-weight model](#item-tech-news-4) ⭐️ 8.0/10
5. [Xiaomi releases embodied multi-view model Xiaomi-Robotics-U1](#item-tech-news-5) ⭐️ 8.0/10
6. [CellGemma: DeepMind&\#x27;s Gemma-Based Model for Cancer Therapy Discovery](#item-tech-news-6) ⭐️ 7.0/10
7. [Simon Willison argues code-driven AI illustrations are more useful than image models](#item-tech-news-7) ⭐️ 7.0/10
8. [AWS to offer Anthropic Claude on-premises via AI Factories](#item-tech-news-8) ⭐️ 7.0/10
9. [Motional launches fully driverless Uber robotaxi service in Las Vegas](#item-tech-news-9) ⭐️ 7.0/10
10. [42 State AGs Move to Block Character.AI&\#x27;s $10M User-Data Sale](#item-tech-news-10) ⭐️ 7.0/10
11. [Stanford researcher describes nanowires that conduct better as they thin](#item-tech-news-11) ⭐️ 7.0/10
12. [Anthropic-assisted paper describes theoretical MLWE attack, not practical encryption break](#item-tech-news-12) ⭐️ 7.0/10
13. [StepFun&\#x27;s Step 5 cuts output tokens and API cost while raising benchmark score](#item-tech-news-13) ⭐️ 7.0/10
14. [Tencent, Alibaba, ByteDance Said to Shift Nvidia Budgets to Domestic Chips](#item-tech-news-14) ⭐️ 7.0/10
15. [CAS institute reports domestic-record 1 Tbps laser downlink](#item-tech-news-15) ⭐️ 7.0/10

**Technology Blog**
1. [satmux: Speeding Up In-Flight Satellite Wi-Fi](#item-tech-blog-1) ⭐️ 5.0/10
2. [MediaryScout: AI Search, Cloud Transfers, Virtual Emby](#item-tech-blog-2) ⭐️ 4.0/10

**Financial News**
1. [Warren Buffett, longtime Berkshire Hathaway leader, dies at 96](#item-finance-news-1) ⭐️ 8.0/10
2. [Hong Kong Moves Virtual Asset Licensing Bill to Second Reading](#item-finance-news-2) ⭐️ 8.0/10
3. [China to Require Licenses for Large Humanoid Robot Exports](#item-finance-news-3) ⭐️ 7.0/10
4. [US approves sweeping overhaul of energy infrastructure development](#item-finance-news-4) ⭐️ 7.0/10
5. [Octopus says cyberattack exposed 600,000 Faster Payment System payee records](#item-finance-news-5) ⭐️ 7.0/10
6. [U.S. Population May Decline in 2026 for First Time Since 1790](#item-finance-news-6) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [NSA issues advisory urging post-quantum cryptography transition](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ⭐️ 8.0/10

The NSA has issued an advisory urging organizations to prioritize transitioning to post-quantum cryptography, with the release title describing the move as immediate. The supplied material does not provide specific algorithm guidance, versions, deadlines, or compatibility requirements, and it does not claim that RSA or ECDSA have been broken. Commenters read the rationale as focusing on adversaries collecting encrypted data now for later decryption, rather than a present cryptographic break.

hackernews · intunderflow · Dec 2, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50730738)

**「Background」** The advisory comes alongside an existing federal migration schedule. Under CNSA 2.0, the NSA requires quantum-resistant cryptography for new national-security systems acquired from 2027, while NIST maintains a separate migration timeline; CISA has described the transition as a complex, multi-year process.

**「Migration timeline drives planning」** For enterprise operators, the advisory&\#x27;s practical effect is to move cryptography inventory and prioritization ahead of protocol upgrades: hybrid key exchange in TLS, SSH and VPNs must be rolled out across long-lived infrastructure that one December 2025 migration study estimated takes 5–15+ years to convert, far slower than the SHA-1-to-SHA-2 or TLS 1.3 transitions. Readiness guidance frames the first step as identifying quantum-vulnerable cryptography across IT, OT, IoT and medical-device environments before remediation can be sequenced.

**「Community discussion」** Commenters focused on urgency and implementation: one quoted a separate same-day release saying recent advances do not pose an immediate and widespread threat while still calling for expeditious upgrades, and another argued the NSA&\#x27;s &quot;transition&quot; and &quot;must prioritize implementation&quot; language stops short of declaring RSA/ECDSA broken. Others asked for practical guidance on hybrid post-quantum configurations for TLS, WireGuard, SSH, and IKEv2, and one questioned BitLocker&\#x27;s AES-128 default given its post-quantum security margin.

<details><summary>References</summary>
<ul>
<li><a href="https://thequantuminsider.com/2026/05/08/post-quantum-migration-timelines-government-industry-impact/?trk=article-ssr-frontend-pulse_little-text-block">Quantum Security Deadlines are Here - What Happens Next?</a></li>
<li><a href="https://dev.to/pqbuilder/four-post-quantum-deadlines-on-the-calendar-most-developers-know-about-zero-of-them-4e2e">Four post - quantum deadlines on the calendar. - DEV Community</a></li>
<li><a href="https://www.nationaldefensemagazine.org/articles/2026/3/24/postquantum-era-poses-unique-threats-to-space-systems">Post - Quantum Era Poses Unique Threats to Space Systems</a></li>
<li><a href="https://postquantum.com/security-pqc/enterprise-pqc-migration-study/">Enterprise PQC Migration: New Study Predicts 5–15+ Year Timelines</a></li>
<li><a href="https://www.forescout.com/resources/guide-post-quantum-cryptography-migration-a-readiness-roadmap/">Post-Quantum Cryptography Migration: A Readiness Roadmap</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#cybersecurity`, `#NSA`, `#TLS/SSH`, `#standards adoption`

---

<a id="item-tech-news-2"></a>
### [Astral&\#x27;s ty 1.0 reaches production readiness for Python type checking](https://simonwillison.net/2026/Dec/1/ty/) ⭐️ 8.0/10

Astral&\#x27;s ty, a fast Python type checker, has reached 1.0, and Astral now recommends it for production use. The announcement reports that ty is now OpenAI&\#x27;s default and most widely deployed type checker, covering many millions of lines of critical Python, and that an internal migration produced a median 24x speedup and a 73% reduction in peak memory usage. ty includes built-in Django support when the separate django-types package is installed.

rss · Simon Willison · Dec 1, 21:53

**「Background」** Python&\#x27;s type annotations are optional and are not enforced by the interpreter at runtime; separate static-analysis tools read them and report inconsistencies before code runs. ty is Astral&\#x27;s implementation of such a type checker, and its built-in Django support requires the separate django-types package to be installed.

**「Impact」** Teams can use ty&\#x27;s built-in Django support only if they also install the django-types package. The reported 24x median speedup and 73% peak-memory reduction come from Astral&\#x27;s announcement rather than an independent measurement.

**Tags**: `#Python`, `#type checker`, `#Astral`, `#developer tools`, `#static analysis`

---

<a id="item-tech-news-3"></a>
### [AT Protocol launches Spaces public beta for private group data](https://simonwillison.net/2026/Dec/1/at-protocol-spaces/) ⭐️ 8.0/10

AT Protocol has launched a public beta of Spaces, a model for publishing private or selectively shared data to a defined group rather than the entire public network. Data remains on the user&\#x27;s Personal Data Server—including the free Bluesky-hosted bsky.social—where members of a space receive permission to read it. The project is positioned as a platform for developers to build on rather than an end-user feature, and the source provides no details on client support or rollout beyond the public beta.

rss · Simon Willison · Dec 1, 20:48

**「Why this is a departure」** AT Protocol stores each user&\#x27;s records in a repository hosted on their Personal Data Server, and until now every record in that repository was public, with the network&\#x27;s relays and mirrors copying it broadly. That design made the public-firehose model the default for the Bluesky ecosystem, so access control for non-public data had no place in the protocol. Spaces introduces a group-membership permission layer on top of the same PDS-hosted storage rather than moving private content to a separate server.

**「Impact」** Developers can begin integrating members-only Spaces, but the implementation path is concrete: the reference PDS now includes Spaces support, with SDKs available in TypeScript and Go plus a Jetstream Spaces utility. Because support is enabled per PDS host—more than 1,300 had done so within a day—apps should verify that a user’s host supports Spaces before relying on permissioned records.

<details><summary>References</summary>
<ul>
<li><a href="https://atproto.com/blog/the-spaces-public-beta-is-now-live">The Spaces Public Beta is Now Live - AT Protocol</a></li>
<li><a href="https://appdevelopermagazine.com/at-protocol-spaces-public-beta-adds-private-data-for-bluesky-apps/">AT Protocol Spaces Public Beta Adds Private Data for Bluesky ...</a></li>

</ul>
</details>

**Tags**: `#AT Protocol`, `#Bluesky`, `#decentralized social`, `#privacy`, `#public beta`

---

<a id="item-tech-news-4"></a>
### [Amazon releases Ergo, a 1.1T-parameter open-weight model](https://www.solidot.org/story?sid=86048) ⭐️ 8.0/10

Amazon released Ergo, its first open-weight model, at re:Invent on December 1: a 1.1-trillion-parameter mixture-of-experts model with 55 billion active parameters per token, aimed at long-horizon agent tasks. Ergo is available on Amazon Bedrock at $1 per million input tokens and $3 per million output tokens; Amazon says it emits more than 400 tokens per second on Trainium3 and Bedrock, with a turbo mode reaching 2,000–2,200. Its license prohibits modifying the weights to bypass refusal behavior. Amazon claims Ergo ranks first or second among open-weight models, trailing only Moonshot&\#x27;s Kimi while remaining behind OpenAI&\#x27;s and Anthropic&\#x27;s closed models, and says coding-task costs are one-tenth of Claude Opus 5.5 and 10% below Kimi K3.1 Pro, though the report provides no independent benchmarks.

rss · Solidot · Dec 2, 07:13

**「Background」** Open-weight models publish their trained weights so others can download, inspect, or adapt them, unlike models available only through a hosted API. Ergo was built by Amazon&\#x27;s Frontier Model Research team and announced at AWS re:Invent as a mixture-of-experts transformer that activates 55 billion of its 1.1 trillion parameters per token, a design choice that affects how much specialized hardware is needed to run it.

**「Impact」** Teams can deploy Ergo through Bedrock at $1 per million input tokens and $3 per million output tokens, but the reported 400-plus tokens per second and 2,000–2,200 turbo figures are specific to Trainium3 and Bedrock, so performance on other infrastructure is unstated.

<details><summary>References</summary>
<ul>
<li><a href="https://www.testingcatalog.com/amazon-releases-ergo-open-weights-model-for-coding-agents/">Amazon releases Ergo open - weights model for coding agents</a></li>
<li><a href="https://www.youtube.com/watch?v=ubMhz8-NsGU">Amazon is now a frontier AI lab ( Ergo , explained) - YouTube</a></li>

</ul>
</details>

**Tags**: `#Amazon`, `#open-weight models`, `#large language models`, `#AI agents`, `#Trainium`

---

<a id="item-tech-news-5"></a>
### [Xiaomi releases embodied multi-view model Xiaomi-Robotics-U1](https://card.weibo.com/article/m/show/id/2309405371737000247323) ⭐️ 8.0/10

Xiaomi released Xiaomi-Robotics-U1 on December 2, an embodied-intelligence model that combines multi-view generation and editing and supports five operations: transfer, replacement, addition, removal, and movement. Xiaomi claims the model ranks highest on total score, instruction following, and multi-view consistency on its own benchmark. It also reports that, with only 1–8 hours of real demonstrations per task, training Xiaomi-Robotics-1 on edited data raised average success on five tasks in unseen environments from 11.1% to 82.2%. These are self-reported results on a self-built evaluation set, without independent verification or full technical details in the supplied material.

telegram · zaihuapd · Dec 2, 11:42

**「Prior model」** Xiaomi-Robotics-U1 follows Xiaomi-Robotics-U0, which Xiaomi described on its research blog as a 38B-parameter unified embodied foundation model released on July 15, 2026 for generating robot training data. The U0 arXiv paper presented it as supporting multi-view scene generation across multiple robot embodiments along with structured, controllable editing that preserves multi-view consistency and interaction dynamics — the capabilities U1 now consolidates into a single generation-and-editing model with five operation types. Note that the July release date comes from Xiaomi&\#x27;s own blog post, not from the current source item.

**「Impact」** For robot-learning teams, the reported result points to edited multi-view synthetic demonstrations as a way to stretch scarce real teleoperation data, with as little as 1–8 hours per task in Xiaomi&\#x27;s setup. However, the 11.1%-to-82.2% gain should be treated as preliminary until the benchmark and training details are available. The source does not state whether model weights, code, or the evaluation set have been released, so organizations cannot yet test compatibility or reproduce the claim.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/html/2607.11643">Xiaomi - Robotics - U 0: Unified Embodied Synthesiswith World...</a></li>
<li><a href="https://www.xiaomi-mimo-ai.com/blog/xiaomi-robotics-u0.html">Xiaomi - Robotics - U 0: 38B Embodied Foundation Model for Robot...</a></li>

</ul>
</details>

**Tags**: `#embodied AI`, `#robotics`, `#multi-view generation`, `#model editing`, `#Xiaomi`

---

<a id="item-tech-news-6"></a>
### [CellGemma: DeepMind&\#x27;s Gemma-Based Model for Cancer Therapy Discovery](https://deepmind.google/models/gemma/cellgemma/) ⭐️ 7.0/10

DeepMind&\#x27;s CellGemma is a Gemma-based model intended to help accelerate discovery of new cancer therapies. The available material does not specify model size, training data, benchmark results, release date, or access conditions, so the performance claim cannot be verified from the supplied item. On Hacker News, discussion centered on whether the model&\#x27;s evaluations and baselines support its biological claims.

hackernews · estebandalelr · Dec 2, 08:41 · [Discussion](https://news.ycombinator.com/item?id=50726701)

**「Background」** CellGemma is built on DeepMind&\#x27;s Gemma 4 E4B architecture and fine-tuned for cellular-response prediction rather than trained from scratch. Its model card describes a lightweight, open model designed to take baseline gene expression together with perturbational information and predict how cells respond; a secondary report says it beat its baseline across 32 data splits.

**「Researcher takeaway」** Cancer researchers can use CellGemma to prioritize candidate treatments for experimental follow-up, but they should treat its rankings as hypotheses: one commenter argues the evaluation is skewed because CellGemma receives mean expression in context while some comparison models do not, so a mean-expression baseline is needed. Teams adapting the model must also account for its roughly 20,000 dedicated human-gene tokens rather than standard LLM gene-name tokenization.

**「Community Discussion」** LarsDu88 argued that many comparison models fail to beat a mean-shift baseline, and that CellGemma receives mean-expression context that some compared models do not, making the comparison hard to interpret. awongh questioned whether high-level token prediction can capture cellular effects, while other commenters expressed optimism about the approach; the substantive disagreement was about baselines and biological assumptions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.marktechpost.com/2026/12/01/google-deepmind-cellgemma-open-model-cell-response/">Google DeepMind Releases CellGemma, an Open Model for Cell ...</a></li>
<li><a href="https://gemma.ai/models/cellgemma/model-card/">CellGemma model card - Gemma Docs</a></li>
<li><a href="https://deepmind.google/models/gemma/cellgemma/">CellGemma — Google DeepMind</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/">CellGemma : Predicting cell responses to help accelerate cancer ...</a></li>

</ul>
</details>

**Tags**: `#AI for biology`, `#cancer research`, `#Gemma`, `#model evaluation`, `#DeepMind`

---

<a id="item-tech-news-7"></a>
### [Simon Willison argues code-driven AI illustrations are more useful than image models](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 7.0/10

In a post, Simon Willison argues that AI-generated illustrations built from code are more useful than image-model outputs because the code can be edited and adapted for business visual-design work. He points to Anthropic not offering a text-to-image model while Claude can still produce visual design assets from code, suggesting image generation is not required for those tasks. The piece is a perspective essay, not a measured comparison of output quality, and its central claim rests on editability and fitness for business use rather than independent evaluation.

hackernews · gmays · Dec 2, 01:56 · [Discussion](https://news.ycombinator.com/item?id=50724017)

**「Background」** Most AI image-generation tools rely on models that directly output bitmap graphics; Stable Diffusion, DALL-E, and Midjourney were early leaders in that approach. Simon Willison&\#x27;s essay examines the alternative of having an LLM write code that produces an editable visual asset rather than generating the image pixels directly.

**「Editing workflow, not re-prompting」** Teams producing business visuals get an artifact they can revise directly: code-driven illustrations arrive as editable HTML, SVG, or components with exposed parameters that can be versioned and folded into an existing design system, rather than a raster image that must be re-prompted to change. Anthropic&\#x27;s Claude Design, launched April 17, 2026, already ships this pattern inside Claude and Claude Code, generating prototypes, slides, and one-pagers with on-canvas editing instead of relying on a text-to-image model. The practical check for adopters is therefore whether the generated code matches their existing components and design tokens, since editability alone does not settle whether the visual result is good.

**「Community discussion」** Commenters disagreed mainly on output quality: jjcm, who says he left Figma to build an image-model-based UI design tool, accepted that code-driven results are editable but questioned whether they look good, while bambax said they look recognizably LLM-generated yet are useful for 3D work such as Blender and FreeCAD because parameters can be tweaked. jillesvangurp reported having ChatGPT drive Darktable to make photo edits, describing the model as reasoning about composition rather than randomly pushing buttons.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/">Code - driven AI illustrations are more useful than images from...</a></li>
<li><a href="https://www.anthropic.com/news/claude-design-anthropic-labs">Introducing Claude Design by Anthropic Labs</a></li>
<li><a href="https://claude.com/product/design">Claude Design | More than an AI design assistant</a></li>

</ul>
</details>

**Tags**: `#AI code generation`, `#LLM applications`, `#design tools`, `#image generation`, `#developer workflows`

---

<a id="item-tech-news-8"></a>
### [AWS to offer Anthropic Claude on-premises via AI Factories](https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/) ⭐️ 7.0/10

AWS will offer Anthropic Claude as an option in its fully managed AI Factories infrastructure. The arrangement is Claude&\#x27;s first on-premises deployment for customers, placing the model in their own data centers. No availability date, pricing, supported Claude models, or deployment requirements were specified.

rss · TechCrunch · Dec 2, 14:00

**「What AWS AI Factories changes」** Until now, AWS customers have accessed Anthropic&\#x27;s Claude as a hosted cloud service rather than as something running inside their own facilities — which is why this is described as Claude&\#x27;s first on-premises option. The new choice sits inside AWS&\#x27;s AI Factories, the fully managed infrastructure offering AWS sells for AI workloads, and the companies announced it at the AWS re:Invent conference, according to TechCrunch&\#x27;s report.

**「Impact」** For organizations bound by data-sovereignty or regulatory rules, the practical change is that Claude inference can run inside their own data centers instead of requiring data to leave for an AWS cloud region; AWS describes each AI Factory as a bundle of AI accelerators, high-performance networking, compute, storage and AWS services delivered as a managed deployment. The supplied material gives no pricing, capacity, or general-availability date, so teams planning regulated workloads cannot yet compare on-premises cost or lead time against cloud-hosted Claude.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/">AWS is making Anthropic Claude available on - premises for the first...</a></li>
<li><a href="https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories">Run Claude on premises via AWS AI Factories</a></li>
<li><a href="https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents">AWS and Anthropic bring Claude on-premises via AI Factories</a></li>
<li><a href="https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/">AWS AI Factories now bring Anthropic and OpenAI models to ...</a></li>

</ul>
</details>

**Tags**: `#Anthropic Claude`, `#AWS`, `#on-premises AI`, `#enterprise AI infrastructure`, `#cloud computing`

---

<a id="item-tech-news-9"></a>
### [Motional launches fully driverless Uber robotaxi service in Las Vegas](https://techcrunch.com/2026/12/02/uber-speeds-up-robotaxi-push-as-motional-goes-driverless-in-las-vegas/) ⭐️ 7.0/10

Motional, which is majority-owned by Hyundai Motor Group, said it has launched a fully driverless robotaxi service in Las Vegas through Uber, meaning the vehicles operate without a human safety driver. The brief announcement did not disclose fleet size, service area, operating hours, pricing, safety data, or regulatory conditions, so the service&\#x27;s scale and practical availability remain unclear. The account is based on Motional&\#x27;s announcement and includes no independent verification.

rss · TechCrunch · Dec 2, 13:00

**「Background」** “Fully driverless” generally means the robotaxi operates without a human safety driver in the vehicle, a stricter operational stage than testing with a backup driver. The source identifies Motional as majority-owned by Hyundai Motor Group and says the Las Vegas service runs through Uber.

**「Impact」** For Las Vegas riders, Uber can now dispatch Motional vehicles without a human safety operator, serving hundreds of destinations including designated pickup points on the Strip and curbside service Downtown. Riders using the Strip should expect to meet vehicles at designated pickup locations rather than at arbitrary curbside spots.

<details><summary>References</summary>
<ul>
<li><a href="https://investor.uber.com/news-events/news/press-release-details/2026/Motional-Robotaxis-Now-Fully-Driverless-on-Uber-in-Las-Vegas/default.aspx">Motional Robotaxis Now Fully Driverless on Uber in Las Vegas</a></li>
<li><a href="https://www.reuters.com/technology/hyundai-backed-motional-launches-driverless-robotaxis-uber-las-vegas-2026-12-02/">Hyundai-backed Motional launches driverless robotaxis on Uber ...</a></li>

</ul>
</details>

**Tags**: `#autonomous-driving`, `#robotaxis`, `#Motional`, `#Uber`, `#Hyundai`

---

<a id="item-tech-news-10"></a>
### [42 State AGs Move to Block Character.AI&\#x27;s $10M User-Data Sale](https://techcrunch.com/2026/12/01/once-worth-over-1b-bankrupt-character-ai-is-poised-to-sell-user-data-for-10m-to-an-anonymous-bidder/) ⭐️ 7.0/10

Forty-two state attorneys general are trying to block a proposed deal in which bankrupt Character.AI&\#x27;s estate would sell user data for $10 million to an anonymous bidder. The attorneys general argue that the buyer would not be obligated to honor the chatbot company&\#x27;s privacy policy. The sale is a proposed transaction being challenged, not a completed transfer, and the available account does not establish that any user data has changed hands. Character.AI was once valued at more than $1 billion.

rss · TechCrunch · Dec 1, 21:21

**「Background」** Character.AI&\#x27;s proposed data sale arises from its bankruptcy proceedings, in which the estate has sought to auction off users&\#x27; private chatbot conversations. Earlier reporting said 42 state attorneys general had already intervened to block that auction, which reportedly involved chats from about 21 million users, including 2.1 million minors.

**「Who is affected」** The disputed sale covers sensitive personal data from more than 21 million U.S. accounts, including 2.1 million registered to minors, according to the state attorneys general, so the outcome determines whether those users&\#x27; chat histories and IP addresses transfer to an unidentified buyer that the AGs say would not be bound by Character.AI&\#x27;s privacy policy. California Attorney General Rob Bonta called the plan to auction user data &quot;with zero protection for those users&quot; appalling.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/11/25/state-ags-fight-character-ais-plan-to-auction-off-users-private-chats/">Character.AI’s plan to auction off users’ private chats ...</a></li>
<li><a href="https://www.yahoo.com/news/us/articles/42-states-move-block-character-181244774.html?fr=sycsrp_catchall">42 States Move to Block Character.AI’s Auction of 21 Million ...</a></li>
<li><a href="https://www.businessinsider.com/state-attorneys-want-to-stop-characterai-from-selling-private-chat-2026-11">42 State Attorneys Want to Stop Character.ai From Selling ...</a></li>
<li><a href="https://techcrunch.com/2026/11/25/state-ags-fight-character-ais-plan-to-auction-off-users-private-chats/">Character.AI’s plan to auction off users’ private chats ...</a></li>
<li><a href="https://oag.ca.gov/news/press-releases/attorney-general-bonta-opposes-asset-sale-characterai-amid-child-safety-concerns">Attorney General Bonta Opposes Asset Sale of Character.AI ...</a></li>

</ul>
</details>

**Tags**: `#Character.AI`, `#AI privacy`, `#data sale`, `#bankruptcy`, `#state attorneys general`

---

<a id="item-tech-news-11"></a>
### [Stanford researcher describes nanowires that conduct better as they thin](https://arstechnica.com/science/2026/12/building-nanowires-that-conduct-better-as-they-get-thinner/) ⭐️ 7.0/10

Stanford electrical engineer Haotian Su described wires made from a material whose resistivity falls as the wire narrows — the opposite of copper, whose resistance climbs sharply once wires shrink below roughly 20 nanometers. Su attributes the problem to copper&\#x27;s electron mean free path of about 40 nanometers at room temperature, so in thinner wires electrons scatter off the wire&\#x27;s surfaces and grain boundaries; he pegs 10–20 nanometers as the range where copper &quot;becomes really bad.&quot; He also said interconnect delay, not transistor speed, had already become the pacing factor for circuits by the 180-nanometer node. The supplied excerpt does not name the material, give quantitative resistivity or performance measurements, or indicate peer review, so the claim remains a researcher&\#x27;s description rather than an independently verified result.

rss · Ars Technica · Dec 2, 17:05

**「Background」** Copper&\#x27;s resistivity climbs in narrow wires because electrons travel roughly 40 nanometers between scattering events at room temperature; once wire dimensions drop below that, collisions with the wire&\#x27;s own surfaces and grain boundaries dominate, a regime the source places at about 10–20 nanometers. The material at the center of the work is niobium phosphide: Stanford&\#x27;s November 25, 2026 release on the study reported that niobium phosphide nanoribbons showed resistivity decreasing as they became skinnier, with first author Haotian Su leading the patterning and probing and helping develop the theoretical framework for the scaling behavior.

**「What it means for chip designers」** For chip designers, the operative constraint stays the same until measured data exists: copper resistivity climbs sharply below roughly 20 nanometers, the regime where Su says it &quot;becomes really bad,&quot; so any replacement has to show lower resistivity at those dimensions and survive existing fabrication flows — neither of which the excerpt quantifies. The payoff would be substantial, since wiring already consumes about a third of a smartphone chip&\#x27;s power, according to Applied Materials&\#x27; Prabu Raja, and a single chip carries tens of billions of copper interconnects.

<details><summary>References</summary>
<ul>
<li><a href="https://news.stanford.edu/stories/2026/11/energy-efficient-semimetals-copper-wires-computer-chips">Tiny wires could make computer chips more efficient ...</a></li>
<li><a href="https://www.eetasia.com/applied-materials-chip-wiring-breakthrough-enables-scaling-to-3nm-and-beyond/">Applied Materials &#x27; Chip Wiring Breakthrough Enables Scaling to 3nm...</a></li>

</ul>
</details>

**Tags**: `#semiconductors`, `#chip interconnects`, `#materials science`, `#hardware`

---

<a id="item-tech-news-12"></a>
### [Anthropic-assisted paper describes theoretical MLWE attack, not practical encryption break](https://arstechnica.com/security/2026/12/forget-the-hyperbole-heres-what-anthropics-encryption-paper-really-means/) ⭐️ 7.0/10

The published paper, drafted with help from Anthropic AI models, describes a theoretical attack on module learning with errors \(MLWE\), not a practical method for defeating today&\#x27;s encryption. MLWE underpins the post-quantum standards ML-KEM and ML-DSA, but for ML-KEM-512 the attack&\#x27;s intermediate mathematical problems exceed 2^10,400 dimensions, roughly 10^3,131. The paper&\#x27;s release followed hyperbolic headlines and social media posts suggesting it would reveal a practical cryptography break.

rss · Ars Technica · Dec 1, 19:17

**「Background」** MLWE is a lattice-based mathematical problem that underlies the post-quantum cryptographic standards ML-KEM and ML-DSA. The significance of the paper therefore depends on whether it demonstrates a feasible attack against those deployed schemes, rather than merely describing an abstract computational route.

**「Impact」** No immediate remediation is indicated for ML-KEM or ML-DSA deployments; the paper&\#x27;s described attack operates at a scale—more than 2^10,400 dimensions for ML-KEM-512—that does not translate into a practical break.

**Tags**: `#cryptography`, `#AI-assisted research`, `#security`, `#encryption`, `#media hype`

---

<a id="item-tech-news-13"></a>
### [StepFun&\#x27;s Step 5 cuts output tokens and API cost while raising benchmark score](https://www.ifanr.com/1697546?utm_source=rss&amp;utm_medium=rss&amp;utm_campaign) ⭐️ 7.0/10

StepFun released Step 5, a new flagship base model, claiming its Artificial Analysis composite intelligence index rose from 29 for the September Step 5 Preview to 40 while total output tokens for the full evaluation fell about 38%, per-task weighted average output tokens fell 53%, and API cost fell 36%. Before launch, an early build ran anonymously as &quot;HungerG&quot; on Qoder and OpenCode, where the article says it held top-three spots on OpenCode&\#x27;s daily and weekly token-usage charts for three days. In the author&\#x27;s own Three.js tests — same agent harness, prompts, tool permissions, and environment for both models — a virtual card table finished in 14 min 38 s versus 71 minutes for Preview \(about 79% less\), and a 2.5D pixel island took 15 min 38 s versus 47 min 34 s \(about 67% less\). Step 5 adds four thinking levels, ranging from 22 seconds and 2,019 output tokens for a &quot;pelican on a bicycle&quot; at the lowest to 90 seconds and 8,493 tokens at the highest, and a city-to-mecha task ran 36 min 54 s using 62,416 output tokens and 83 tool calls with zero human intervention.

rss · iFanr · Dec 2, 09:01

**「Background」** Step 5 is the successor to Step 5 Preview, the earlier flagship StepFun released in September 2026; the source&\#x27;s comparisons run both models under the same agent harness, prompts, tool permissions and environment, so the reported time and token gaps reflect the model change rather than harness differences. Artificial Analysis, the third-party evaluator the article cites for its intelligence and cost figures, now lists Step 5 as StepFun&\#x27;s highest-scoring model at 40 on its Intelligence Index, with the lowest measured cost per task \($2.53\) and time per task in the company&\#x27;s lineup.

**「Impact」** Developers running Step 5 behind an existing agent harness can expect shorter wall-clock times and smaller token bills on unchanged prompts, since the author reports no harness changes were needed when swapping Preview for Step 5. However, the 38% token and 36% API-cost reductions are StepFun figures corroborated only by the publication&\#x27;s own runs, not an independent audit, so per-workload savings should be measured before budgets are set. The four thinking levels give teams a direct cost dial: the lowest level finished a simple generation task in 22 seconds and 2,019 tokens, under a quarter of the 8,493 tokens consumed at the top level.

<details><summary>References</summary>
<ul>
<li><a href="https://artificialanalysis.ai/models/creators/stepfun">StepFun Models: Intelligence, Performance &amp; Price</a></li>

</ul>
</details>

**Tags**: `#StepFun`, `#Step 5`, `#large language models`, `#inference efficiency`, `#AI benchmarks`

---

<a id="item-tech-news-14"></a>
### [Tencent, Alibaba, ByteDance Said to Shift Nvidia Budgets to Domestic Chips](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/) ⭐️ 7.0/10

Reuters reported that Tencent, Alibaba, and ByteDance are redirecting part of their 2027 Nvidia chip and compute budgets to domestic Chinese suppliers after new U.S. restrictions on access to overseas AI compute. Tencent had planned to spend at least RMB 30 billion on Nvidia chips next year and may move up to half of that budget to domestic options, while Alibaba and ByteDance, which have larger Nvidia budgets, are making similar shifts. Tencent is expected to buy more from Huawei and Enflame; Alibaba is increasing use of its in-house T-Head chips; and ByteDance is expanding in-house development while continuing to purchase from Huawei and Cambricon. The report said tight advanced-node foundry capacity and constrained domestic expansion mean Chinese supply cannot meet demand in the near term, and it added that Tencent&\#x27;s total spending is expected to decline next year while Alibaba may lower its 20-gigawatt long-term data-center target.

telegram · zaihuapd · Dec 2, 05:34

**「Background」** The reallocation follows a Reuters report cited by BNN Bloomberg in October 2026 that ByteDance, Alibaba and Tencent had placed more than $35 billion of Nvidia chip orders—over 3 million RTX PRO 5500 cards at roughly $11,400 each—for export-compliant supply. Those orders were already shaped by Washington&\#x27;s restrictions and Beijing&\#x27;s encouragement of domestic chips, showing that the same three buyers had been stockpiling Nvidia hardware before shifting part of their 2027 budgets.

**「Impact」** Tencent&\#x27;s reported reallocation is not budget-neutral: its total 2027 spending is expected to fall, and Alibaba may lower its 20 GW data-center target, even as Huawei, Enflame, T-Head, and Cambricon gain orders. The U.S. restrictions target overseas data-center and neocloud access, so renting Nvidia capacity abroad remains a constrained alternative rather than a full substitute.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bnnbloomberg.ca/business/company-news/2026/10/20/bytedance-alibaba-tencent-place-over-us35-billion-worth-of-nvidia-chip-orders-reuters-exclusive/">ByteDance , Alibaba , Tencent order Nvidia chips : Reuters</a></li>
<li><a href="https://www.globalbankingandfinance.com/exclusive-bytedance-alibaba-tencent-place-over-35-billion/">ByteDance , Alibaba , Tencent Order $35B+ Nvidia Chips Amid US ...</a></li>
<li><a href="https://www.cnbc.com/2026/11/30/nvidia-ai-chip-export-controls-jensen-huang.html">Nvidia expands export controls and chip tracking with Huang in DC</a></li>
<li><a href="https://www.dw.com/en/how-chinese-companies-circumvent-chips-sanctions-in-southeast-asia/a-80041002">US tries to restrict Chinese offshore computing capacity</a></li>

</ul>
</details>

**Tags**: `#AI chips`, `#China tech`, `#NVIDIA`, `#semiconductor supply chain`, `#data center procurement`

---

<a id="item-tech-news-15"></a>
### [CAS institute reports domestic-record 1 Tbps laser downlink](https://www.ithome.com/1/035/627.htm) ⭐️ 7.0/10

The Aerospace Information Research Institute of the Chinese Academy of Sciences, working with multiple institutions, says it achieved a 1 Tbps downlink in an ultra-high-rate laser communication experiment at the Miyun station of China&\#x27;s remote-sensing satellite ground station, calling it a domestic speed record. The team reported hour-level stable, zero-error transmission with efficiency above 95% under strong atmospheric turbulence, and said the approach could support Tbps-class links for remote-sensing satellites and 6G satellite networks. The report is an aggregator account without a primary paper, independent measurement, or technical details such as link distance and terminal design.

telegram · zaihuapd · Dec 2, 10:40

**「Background」** Free-space laser communication carries data between terminals on optical beams rather than radio frequencies, and this experiment was aimed at links for remote-sensing satellites and future 6G satellite networks. The article notes that those applications face steadily rising requirements for transmission rate and bandwidth capacity, and it highlights operation under strong atmospheric turbulence as the condition for the reported hour-level zero-error result.

**「Impact」** For organizations assessing satellite downlinks, the result is a research claim rather than an operational service specification: the reported 1 Tbps rate and above-95% efficiency have not been independently verified, and the source gives no link distance, terminal compatibility, or availability details needed to assess deployment.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ithome.com/1/035/627.htm">面向 6G 卫星网络，我国完成 Tbps ...</a></li>

</ul>
</details>

**Tags**: `#laser communication`, `#satellite communications`, `#6G`, `#networking`, `#Chinese research`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [satmux: Speeding Up In-Flight Satellite Wi-Fi](https://www.appinn.com/satmux/) ⭐️ 5.0/10

rss · Appinn · Dec 2, 06:13

**「Background」** 你看到的内容可能由第三方 AI 基于小众软件文章提炼总结而成，可能与原文真实意图存在偏差。不代表小众软件观点和立场。请&lt;a href=&quot;https://www.appinn.com/satmux/&quot; target=&quot;\_blank&quot;&gt;点击链接阅读原文&lt;/a&gt;细致比对和校验。&lt;br /&gt;&lt;br /&gt;The post introduces satmux as an open-source accelerator for high-latency satellite links on aircraft. Geostationary satellites about 36,000 km away impose roughly 600 ms per round trip, so DNS, TCP, TLS and HTTP exchanges each add delay even when bandwidth is adequate.

**「Solution」** The author&\#x27;s approach is to place a relay server on the ground and move as much work there as possible, reducing plane-to-ground round trips. satmux pre-establishes and reuses BBR-based TCP connections to avoid repeated handshakes and slow start, terminates the target site&\#x27;s TLS handshake at the ground server so the plane-ground exchange can take one round trip, and compresses pages, JSON and code with zlib. The project is pure Python 3 with no third-party dependencies and an MIT license. In the developer&\#x27;s test on an Inmarsat GX flight link with about 620 ms RTT, six concurrent site requests fell from 19.13 s to 5.35 s, about 3.6x overall; MDN dropped from 12.01 s to 2.30 s, about 5.2x, while GitHub repo and Hacker News went from timeout to 4.66 s and 2.28 s. The post says setup requires a ground Linux VPS, an onboard computer and in-flight Wi-Fi, configured before boarding, and notes less benefit on low-earth-orbit services such as Starlink. It is a brief secondhand write-up without detailed methodology or independent verification.

**「Takeaway」** The project illustrates that on high-latency links, cutting round trips and shifting handshakes and compression to a ground relay can matter more than raw bandwidth. The reported gains are promising but come from a brief, developer-run test and are expected to shrink on low-earth-orbit services such as Starlink.

**Tags**: `#卫星网络加速`, `#高延迟网络`, `#TCP BBR`, `#TLS`, `#机上 Wi-Fi`

---

<a id="item-tech-blog-2"></a>
### [MediaryScout: AI Search, Cloud Transfers, Virtual Emby](https://www.appinn.com/mediaryscout/) ⭐️ 4.0/10

rss · Appinn · Dec 2, 09:22

**「Background」** 你看到的内容可能由第三方 AI 基于小众软件文章提炼总结而成，可能与原文真实意图存在偏差。不代表小众软件观点和立场。请&lt;a href=&quot;https://www.appinn.com/mediaryscout/&quot; target=&quot;\_blank&quot;&gt;点击链接阅读原文&lt;/a&gt;细致比对和校验。&lt;br /&gt;&lt;br /&gt;The author recalls Xiaoya, a self-hosted AList-based tool that combined a resource library, cloud-drive transfers, scraping, and Emby for download-free viewing. It needed local installation, was cumbersome before AI, and lost momentum as cloud-drive policies changed; MediaryScout is presented as its AI-era successor.

**「Solution」** MediaryScout aggregates six cloud drives—Quark, UC, 115, 123, Guangya, and Tianyi—and runs on Windows, macOS, or Docker. After logging into at least one drive by QR code, users can search a built-in library semantically via an LLM API \(a free model pool is included\); the author’s example query describes a sci-fi action film where the hero wakes up on the same day. The agent checks actual video files and episode counts, removes fake or advertising files, renames items, attaches external Chinese subtitles, and organizes them into Movies/, TV/, and Anime/ trees. A follow-up instruction can replace a source—say, episode 3 with a 4K version carrying Chinese subtitles—and blacklist the old one. A REST Agent API lets external assistants such as Claude Code, Codex, or OpenClaw query the library and issue follow tasks. The output is a virtual Emby server, currently local-only; the author gives port-forwarding and firewall commands for LAN access and tests playback in VidHub. For 24/7 use he recommends a server or NAS; desktop clients are simpler to run directly. The piece is a setup walkthrough and does not systematically test reliability, security, cost, or failure cases.

**「Takeaway」** The author’s thesis is that MediaryScout revives Xiaoya’s download-free media-library idea by putting an AI agent in charge of search, transfer, cleanup, and source replacement. Its broader appeal is a conversational, self-hosted media hub; the article demonstrates the workflow but does not establish that it is dependable.

**Tags**: `#网盘聚合`, `#AI搜索`, `#Emby`, `#自托管`, `#影视工具`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Warren Buffett, longtime Berkshire Hathaway leader, dies at 96](https://www.cnbc.com/2026/12/01/warren-buffett-dies-at-age-96.html) ⭐️ 8.0/10

Warren Buffett, Berkshire Hathaway’s former chairman and CEO, died Tuesday at 96, the company announced. He had amassed a personal fortune of about $160 billion and had already been succeeded as CEO by Greg Abel and as chairman by his son Howard.

rss · CNBC Finance · Dec 2, 01:10

**「Background」** Buffett led Berkshire for six decades with a nearly 20% compounded annual return, almost double the S&amp;P 500’s, and the company became the first nontechnology company to top a $1 trillion market capitalization in August 2024.

**Tags**: `#Warren Buffett`, `#Berkshire Hathaway`, `#Investing`, `#Philanthropy`, `#Corporate succession`

---

<a id="item-finance-news-2"></a>
### [Hong Kong Moves Virtual Asset Licensing Bill to Second Reading](https://news.rthk.hk/rthk/ch/component/k2/1880081-20261202.htm) ⭐️ 8.0/10

Hong Kong’s government moved the second reading of the 2026 Virtual Asset Services \(Amendment\) Bill, which would require anyone conducting virtual asset trading, custody, advisory, or management business in Hong Kong to be licensed or registered by the Securities and Futures Commission. Banks and stored-value payment licensees supervised by the Hong Kong Monetary Authority would also need SFC registration to provide those virtual asset services.

rss · RTHK Finance · Dec 2, 09:43

**「Background」** Hong Kong’s virtual-asset rules had previously concentrated on trading platforms, and the bill follows two rounds of public consultation that the government says drew broad support.

**「Impact」** Under the proposed regime, virtual-asset trading, custody, advisory and management firms operating in Hong Kong—including banks and stored-value-facility licensees—would need SFC licensing or registration, making compliance checks and inspections a direct operational requirement.

<details><summary>References</summary>
<ul>
<li><a href="https://www.lexology.com/library/detail.aspx?g=190cd5e2-e7bb-4849-8f8c-16d2ab4c045c">From regulatory tolerance to licensing obligations: How... - Lexology</a></li>
<li><a href="https://conventuslaw.com/featured-content/hong-kong-introduces-comprehensive-licensing-for-virtual-asset-services-in-2026/">Hong Kong Introduces Comprehensive Licensing For Virtual Asset ...</a></li>

</ul>
</details>

**Tags**: `#虚拟资产监管`, `#香港证监会`, `#香港金管局`, `#反洗钱`, `#立法会`

---

<a id="item-finance-news-3"></a>
### [China to Require Licenses for Large Humanoid Robot Exports](https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html) ⭐️ 7.0/10

China’s Commerce Ministry and Customs Agency said they will require export licenses starting Dec. 29 for humanoid robots with legs or wheels that weigh at least 80 kilograms \(about 177 pounds\) with a battery, or 65 kilograms without one, as well as related software and technology, citing security concerns over civilian and military uses.

rss · CNBC Finance · Dec 2, 13:11

**「Background」** China has been trying to regulate a humanoid-robot industry that authorities warned a year earlier had more than 150 companies.

**「Impact」** Counterpoint Research analyst Shaochen Wang expects the licensing rules to raise compliance costs for Chinese humanoid-robot makers and accelerate supply-chain diversification.

**Tags**: `#China export controls`, `#humanoid robotics`, `#technology policy`, `#supply chain`, `#national security`

---

<a id="item-finance-news-4"></a>
### [US approves sweeping overhaul of energy infrastructure development](https://www.ft.com/content/400d40d1-96b3-442f-ba86-6247f678110e?syn-25a6b1a6=1) ⭐️ 7.0/10

The US has approved a sweeping overhaul of how energy infrastructure projects are developed, the Financial Times reported. The FT said the landmark reforms could unlock billions in investment but have divided environmental groups over weakened protections; the report did not specify the scope, agencies involved, timing, or any investment figures.

rss · FT Markets · Dec 1, 23:15

**「Background」** Federal permitting is the multi-agency approval process that energy projects must clear before construction; the House passed the overhaul on December 1, 2026, capping a years-long effort, Bloomberg reported.

**「Impact」** The overhaul would change federal permitting for power lines, wind and solar farms, hard-rock mining and oil drilling, potentially speeding approvals for developers in those industries.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-01/house-passes-landmark-permitting-overhaul-sending-bill-to-trump">House Passes Landmark Permitting Overhaul , Sending... - Bloomberg</a></li>
<li><a href="https://rollcall.com/2026/11/19/sweeping-permitting-overhaul-passes-senate-on-to-house">Sweeping permitting overhaul passes Senate, on to House</a></li>

</ul>
</details>

**Tags**: `#US energy policy`, `#infrastructure permitting`, `#environmental regulation`, `#energy investment`

---

<a id="item-finance-news-5"></a>
### [Octopus says cyberattack exposed 600,000 Faster Payment System payee records](https://news.rthk.hk/rthk/ch/component/k2/1880095-20261202.htm) ⭐️ 7.0/10

Octopus Cards said a cyberattack on Nov. 27 led to unauthorized access to about 600,000 Faster Payment System payee records and copies of identity documents for about 700 personal Octopus card applicants; the accessed data did not include bank account numbers, login credentials or passwords, and no fund transfers were involved.

rss · RTHK Finance · Dec 2, 12:07

**「Background」** The Faster Payment System \(FPS\) is Hong Kong’s instant-transfer network connecting banks and stored-value payment operators, which is how Octopus users can move money between Octopus Wallet and bank accounts.

**「Impact」** Some customers transferring from Octopus Wallet to a bank account by mobile number may face temporary disruption, though transfers using a bank account number remain available.

**Tags**: `#八達通`, `#網絡安全`, `#資料外洩`, `#轉數快`, `#支付系統`

---

<a id="item-finance-news-6"></a>
### [U.S. Population May Decline in 2026 for First Time Since 1790](https://finance.yahoo.com/economy/articles/us-population-poised-historic-decline-110000703.html) ⭐️ 7.0/10

The U.S. population may decline in 2026 for the first time since 1790, with the American Enterprise Institute and Brookings Institution estimating net migration outflow of 615,000 for the year, versus a baseline of about 1 million net arrivals annually. The two think tanks estimate the reduced immigration would lower 2026 GDP growth by 0.16 to 0.21 percentage point; the Census Bureau in 2023 projected no population decline until 2081.

telegram · zaihuapd · Dec 2, 11:59

**「Background」** The Census Bureau projected in 2023 that the U.S. population would not begin declining until 2081. The new estimate attributes the earlier decline to reduced immigration under the Trump administration and compares it with a baseline of about 1 million net migrants a year—arrivals minus departures.

**Tags**: `#U.S. population`, `#immigration policy`, `#GDP outlook`, `#demographics`, `#macroeconomy`

---