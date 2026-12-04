---
layout: default
title: "Horizon Summary: 2026-12-04 (EN)"
date: 2026-12-04
lang: en
---

> From 39 items, 17 important content pieces were selected

---

1. [Chrome to Stop Trusting ECDSA P-256 CA Keys by 2027](#item-1) ⭐️ 8.0/10
2. [Engineer quits Big Tech, builds physics engine solo with AI coding agents](#item-2) ⭐️ 8.0/10
3. [Sebastian Raschka analyzes how far open-weight models lag closed frontier models](#item-3) ⭐️ 8.0/10
4. [Noema Essay Warns Generative AI Is Accumulating 'Intellectual Debt'](#item-4) ⭐️ 8.0/10
5. [Cloudflare pledges to be fully post-quantum by 2027](#item-5) ⭐️ 8.0/10
6. [Qwen releases Qwen4-35B-A3B, a sparse MoE built for local inference](#item-6) ⭐️ 8.0/10
7. [Tailscale v1.106 ships post-quantum key exchange for its WireGuard mesh VPN](#item-7) ⭐️ 8.0/10
8. [MiniMax-M4: open-weight, natively multimodal MoE with 2.74T parameters](#item-8) ⭐️ 8.0/10
9. [OpenEuroLLM releases Prelude 9B, a fully open Apache 2.0 model](#item-9) ⭐️ 8.0/10
10. [Eight Tech Giants Jointly Endorse U.S. Post-Quantum Cryptography Guidance](#item-10) ⭐️ 8.0/10
11. [Superlogical launches Rex, a cross-platform terminal with mobile apps and AI agents](#item-11) ⭐️ 7.0/10
12. [748B DeepSeek-v4.1-Flash Runs Unmodified on a Single RTX 4090](#item-12) ⭐️ 7.0/10
13. [Ethereum contingency plan: hard-forking to rescue funds in a quantum emergency](#item-13) ⭐️ 7.0/10
14. [OpenAI Reportedly Falls Short of Fundraising Targets as AI Bubble Debate Grows](#item-14) ⭐️ 7.0/10
15. [Nvidia's Jensen Huang faces Senate grilling over China business](#item-15) ⭐️ 7.0/10
16. [Google releases Gemini 4 Neon for coding agents and science workflows](#item-16) ⭐️ 7.0/10
17. [China's MIIT Drafts Mandatory Ethics Standard Banning Humanoid Robots from Inducing Emotional Dependency](#item-17) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [Chrome to Stop Trusting ECDSA P-256 CA Keys by 2027](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Google Chrome announced that, as of March 15, 2027, it intends to stop trusting Certification Authority (CA) keys that use ECDSA P-256 (secp256r1). The policy change is framed as part of keeping HTTPS connections safe, and it pushes the certificate ecosystem toward other curves and post-quantum-ready algorithms. CA keys are the root of trust for essentially every HTTPS connection, so changing which algorithms Chrome accepts forces certificate authorities and site operators to rotate or reissue roots and intermediates on a fixed schedule. Because Chrome dominates browser market share, its trust decisions effectively become requirements for the entire public PKI, and other browsers often follow. The announced deprecation date is March 15, 2027, and it targets P-256 specifically rather than all elliptic-curve cryptography, leaving stronger curves and newer hybrid schemes as the migration path. The discussion around the change is entangled with post-quantum migration, where browsers are converging on hybrid key exchange designs such as X25519MLKEM768.

hackernews · arwt · Dec 4, 05:16 · [Discussion](https://news.ycombinator.com/item?id=50756729)

**Background**: A certificate authority (CA) is an entity that issues digital certificates binding a public key to an identity; the matching private key is kept secret by the owner, and browsers ship with a store of trusted CA root keys. ECDSA P-256, also called secp256r1, is a NIST-standardized elliptic curve that has been one of the most widely used signature algorithms for both TLS leaf certificates and CA keys. Post-quantum migration is the industry-wide transition from classical algorithms, which a sufficiently powerful quantum computer could break, to quantum-resistant ones — typically deployed in hybrid mode so that both a classical and a post-quantum algorithm must be defeated. Chrome's decision means operators must re-issue certificates and CAs must generate new keys under a different algorithm before the 2027 cutoff.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Certificate_authority">Certificate authority - Wikipedia</a></li>
<li><a href="https://grokipedia.com/page/Post-Quantum_Cryptography_Migration">Post-Quantum Cryptography Migration</a></li>

</ul>
</details>

**Discussion**: Commenters were largely substantive but split on the motivation: several read the move as evidence of a material weakening of ECC, citing a Bruce Schneier blog update claiming a reliable source said P-256 was 'broken,' while others stressed that cryptographers' notion of 'broken' differs from practical compromise and that details matter. Others pointed to Mozilla's comparable post-quantum transition post for Firefox, and asked why browsers are converging on the hybrid X25519MLKEM768 rather than NSA-recommended P-384/MLKEM-1024 combinations, with practical constraints such as packet MTUs raised as a likely factor; some also wondered whether the restriction applies only to secp256r1 or also to curves like secp256k1.

**Tags**: `#HTTPS`, `#TLS`, `#cryptography`, `#Chrome`, `#post-quantum`

---

<a id="item-2"></a>
## [Engineer quits Big Tech, builds physics engine solo with AI coding agents](https://drawsolve.com/blog/building-with-ai) ⭐️ 8.0/10

A mechanical engineer with 23 years of hardware experience left Big Tech in April and, using LLM coding agents across 1,000+ sessions, built a first-principles engineering physics engine of roughly 300k lines of code as his first real software project. He reports that newer frontier models (named "Fable 5.2" and "Carbon 4") obsoleted most of his five-month, 89-step stateless pipeline, letting him collapse it to 15 steps and delete about 100k lines of code while making the engine stronger across new domains. It is a concrete, unusually quantified first-person data point on how rapidly improving frontier models can invalidate carefully engineered agent scaffolding, an architecture question facing every team building with coding agents. It also illustrates a shift in career paths: a hardware engineer shipping a substantial software product solo with AI assistance rather than a team. The architecture splits responsibilities: the LLM only formulates symbolic residual equations R(x) = 0, while an independent deterministic solver handles all the math and goal-seeking, which limits how far the agent can drift. The project carries a test suite about 75% the size of the product code, and the author notes the account is a single anecdotal build rather than a benchmarked result.

hackernews · James_Stryker_D · Dec 4, 00:55 · [Discussion](https://news.ycombinator.com/item?id=50754860)

**Background**: Coding agents are LLM-driven systems that can plan and execute multi-step software tasks, and developers often wrap them in scaffolding — fixed pipelines of steps that constrain and verify the agent's work. A physics engine is software that simulates physical behavior by solving equations of motion; a solver is the numerical routine that finds values satisfying those equations, and a deterministic solver produces identical results for identical inputs, which matters for reproducible simulation. The author's approach borrows from engineering practice: rather than having the model do arithmetic, it has the model write equations that a conventional solver then solves.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Residual_(numerical_analysis)">Residual (numerical analysis) - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Newton_Game_Dynamics">Newton Game Dynamics - Wikipedia</a></li>

</ul>
</details>

**Discussion**: The 300+ comment Hacker News thread largely validated the author's point about mental load, with several practitioners describing agentic development as a relentless stream of hard trade-offs rather than less work. Commenters pushed back on the "wasted work" framing, arguing the original scaffolding provided the context that made later agent success possible, while one experienced developer suggested some problems (test bloat, unnecessary complexity) stem from the author's lack of prior software experience rather than from AI itself.

**Tags**: `#ai-coding-agents`, `#llm-engineering`, `#software-architecture`, `#physics-engine`, `#career-transition`

---

<a id="item-3"></a>
## [Sebastian Raschka analyzes how far open-weight models lag closed frontier models](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

ML educator Sebastian Raschka published a blog post, "How far behind are open-weight models?", that estimates the performance gap between openly licensed models and closed frontier models. The post reached the front page of Hacker News, where it gathered roughly 690 points and 554 comments. The open-versus-closed gap is the central question for anyone deciding whether to build on a downloadable model or pay for an API, and it shapes investment in open-source AI. A well-regarded explainer plus a large practitioner debate gives teams a shared reference point for judging whether older or open models are 'good enough' for their workloads. The analysis is built on benchmark scores, which commenters note are increasingly gamed as models 'benchmaxx' toward leaderboards. Some readers also dispute the article's headline lag estimate, arguing the true gap is closer to 6-7 months, and point out that Western labs' rate of improvement has itself accelerated recently.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**Background**: Open-weight models are ones whose trained parameters can be downloaded and run or fine-tuned locally (for example Llama-style releases), as opposed to closed models accessible only through an API such as GPT or Claude. Because open releases typically trail the newest proprietary systems, the community tracks a 'lag' measured in months, usually estimated by comparing scores on standardized benchmarks like MMLU or coding and math test sets. That lag figure is a rough proxy at best, since benchmarks measure narrow capabilities rather than real-world usefulness.

<details><summary>References</summary>
<ul>
<li><a href="https://openk3.org/blog/open-weight-vs-closed-weight-models">Open Weight vs Closed-Weight Models: Key Differences</a></li>
<li><a href="https://plotly.com/blog/open-models-vs-closed-models-2026/">Open Models vs. Closed Models in 2026 - Plotly</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread pushes back on the 'race' framing, with several commenters arguing that two-year-old models are already sufficient for many tasks given proper guardrails, and that benchmark leaderboards are largely useless because every lab optimizes for them. Others highlight the asymmetric information dynamics, noting that closed labs have benefited from open innovations such as DeepSeek's GRPO, and share anecdotal costs of running open models very cheaply through providers with cache hits.

**Tags**: `#open-weight-models`, `#LLM`, `#AI-benchmarks`, `#open-source-AI`, `#model-comparison`

---

<a id="item-4"></a>
## [Noema Essay Warns Generative AI Is Accumulating 'Intellectual Debt'](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 8.0/10

Noema Magazine published an essay arguing that generative AI has made 'intellectual debt' routine in knowledge work — the growing gap between what AI systems produce and what the people relying on them actually understand. The piece argues this debt has spread beyond high-stakes domains like hospitals and credit bureaus into how culture is consumed and, more importantly, produced. The essay lands as AI coding assistants and agents become standard tooling, raising the risk that teams ship code nobody can fully explain, debug, or maintain. It matters most for software engineers and other knowledge workers whose value depends on judgment that erodes quietly when outputs are accepted without understanding. Coverage of the essay ties its argument to empirical work on 'cognitive debt,' including the MIT Media Lab 'Your Brain on ChatGPT' study and METR's finding that experienced open-source developers were about 19% slower when using AI tools. The analogy is deliberately financial: like technical debt, intellectual debt buys short-term speed by borrowing against future comprehension.

hackernews · theanonymousone · Dec 4, 07:24 · [Discussion](https://news.ycombinator.com/item?id=50757517)

**Background**: Technical debt is a familiar software-engineering concept: shipping a quick, hacky solution now creates future costs in maintenance and rework. Intellectual debt is the cognitive analogue, a term popularized by Harvard law professor Jonathan Zittrain, describing the cost of depending on systems whose reasoning nobody can reconstruct. Generative AI amplifies the problem because large language models produce fluent, plausible output without exposing how they reached it, making it easy to accept answers without building the understanding needed to verify them.

<details><summary>References</summary>
<ul>
<li><a href="https://www.noemamag.com/intellectual-debt-after-generative-ai/">Intellectual Debt After Generative AI - noemamag.com</a></li>
<li><a href="https://explainx.ai/blog/intellectual-debt-generative-ai-noema-zittrain-december-2026">Intellectual Debt and AI: Cognitive Debt ChatGPT MIT Study ...</a></li>
<li><a href="https://machucavalley.tech/blog/generative-ai-intellectual-debt/">The Hidden Tax: Is Generative AI Creating 'Intellectual Debt'?</a></li>

</ul>
</details>

**Discussion**: Hacker News discussion (205 points, 181 comments) largely agreed with the essay's warning while refining it: delegating code is fine, but delegating technical decision-making is not, and several commenters argued that 'outsourcing your brain' to models ultimately dulls it. One developer described rejecting a first AI-written pull request not because AI was used but because the author couldn't explain and therefore couldn't maintain the code; a dissenting commenter reported the opposite experience, with agents delivering 'technical dividends' that sped up CI/CD, monitoring, and debugging.

**Tags**: `#generative AI`, `#intellectual debt`, `#software engineering`, `#AI-assisted coding`, `#knowledge work`

---

<a id="item-5"></a>
## [Cloudflare pledges to be fully post-quantum by 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare announced a plan, framed as "Project Quantum Leap," to make its entire network and product lineup fully post-quantum by 2027, moving beyond today's hybrid key-exchange deployments to post-quantum cryptography as the default for the traffic it handles. The commitment covers the company's edge and the services built on it, rather than a single product or protocol. Cloudflare sits in front of a large share of the web, so a default-on post-quantum rollout means a substantial slice of global HTTPS traffic becomes quantum-resistant without individual site owners doing anything. It also pressures browser vendors, other CDNs, and enterprise TLS stacks to accelerate their own migration timelines, and it makes "harvest now, decrypt later" attacks on archived traffic less attractive against Cloudflare-fronted sites. The migration is really two problems: post-quantum key agreement (ML-KEM-style hybrid exchange, which Cloudflare has already been enabling by default) and the harder half, post-quantum authentication via new signature algorithms and certificate hierarchies that must coexist with legacy clients. Cloudflare also has to keep hybrid classical-plus-post-quantum modes in place, since the security of the new algorithms is "thought, but not proven," and interoperability with older devices remains a constraint through the transition.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**Background**: Post-quantum cryptography (PQC) refers to public-key algorithms designed to remain secure against attack by both classical computers and future large-scale quantum computers, which could break widely used RSA and elliptic-curve cryptography via Shor's algorithm. NIST ran a multi-year standardization process and published the first PQC standards (ML-KEM for key encapsulation, ML-DSA and SLH-DSA for signatures) in 2024. Because quantum machines capable of breaking today's crypto do not yet exist, deployment today is largely insurance against "harvest now, decrypt later" — adversaries recording encrypted traffic in the hope of decrypting it years from now.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography - Wikipedia</a></li>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were broadly supportive of the effort but skeptical of the framing: one recommended Daniel J. Bernstein's critique of NSA and IETF standardization influence, warning that standards can be weakened by design. Others questioned why "post-quantum" is the operative label when no useful quantum computers exist and when AI-assisted cryptanalysis is also a concern, asking whether AI could simply find flaws in the new PQC algorithms. A recurring theme was decentralization — commenters argued that people who don't rely on Cloudflare must take their own initiative rather than let one provider's rollout become a marketing point.

**Tags**: `#post-quantum cryptography`, `#Cloudflare`, `#internet security`, `#cryptography`, `#Hacker News`

---

<a id="item-6"></a>
## [Qwen releases Qwen4-35B-A3B, a sparse MoE built for local inference](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

Qwen published Qwen4-35B-A3B on Hugging Face, a sparse mixture-of-experts model with 35B total parameters but only about 3B active per token. Independent Artificial Analysis benchmarking places it at 25 on the Intelligence Index v5.0.2, close to Mistral Large 4 (26) and Qwen3.8-Flash-Next (28). The release puts near-frontier benchmark scores onto hardware that individuals and small businesses can actually afford to run, making it immediately actionable for the local-LLM community. Because it sits at a size and intelligence level similar to Qwen3.8-27B, commenters expect it to spawn a similar ecosystem of finetunes and quantized variants. Community testing reports roughly 438 tokens/s with NVFP4 plus DFlash2 on an RTX 6000 MaxQ 96GB with 1M context and vision/video support, or about 359 tokens/s with FP8, with accuracy loss from NVFP4 described as within measurement error. Unsloth has published GGUF quantizations with analysis charts, though at least one user could not exceed ~35 tokens/s in llama.cpp regardless of flags.

hackernews · Philpax · Dec 4, 02:12 · [Discussion](https://news.ycombinator.com/item?id=50755448)

**Background**: A sparse mixture-of-experts model splits its feed-forward layers into many separate 'expert' subnetworks and uses a learned router to send each token to only a small subset of them. This separates two numbers: total parameters determine how much memory is needed to hold the model, while active parameters determine how much computation and memory bandwidth each generated token costs. That is why a 35B-total model with ~3B active parameters can run fast on a single workstation GPU while behaving like a much larger model.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Mixture_of_experts">Mixture of experts - Wikipedia</a></li>
<li><a href="https://inferensys.com/glossary/small-language-model-engineering/efficient-model-architectures/sparse-mixture-of-experts">Sparse Mixture of Experts (MoE) Explained | Inference Systems</a></li>
<li><a href="https://www.llms.blog/posts/what-is-a-mixture-of-experts-model-moe-explained-in-plain-english">Mixture of Experts (MoE) Explained: Total vs Active Params</a></li>

</ul>
</details>

**Discussion**: Sentiment is broadly enthusiastic: users shared concrete hardware configurations, throughput numbers and quantization results, and one ran a head-to-head image-to-HTML test calling it the first local model to get that task right. Skeptics noted it falls short of Qwen3.8-Flash-Next on prompt adherence for complex tasks, and others reported disappointing llama.cpp speeds, tempering the hype.

**Tags**: `#LLM`, `#Qwen`, `#open-weight models`, `#local inference`, `#model benchmarks`

---

<a id="item-7"></a>
## [Tailscale v1.106 ships post-quantum key exchange for its WireGuard mesh VPN](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale released version 1.106, which adds a post-quantum-resistant ephemeral key exchange to the WireGuard-based handshake used by its mesh VPN, so that tunnel sessions are protected against future quantum decryption. The implementation follows the now-familiar hybrid pattern — a post-quantum key encapsulation combined with classical elliptic-curve key agreement — rather than replacing WireGuard's cryptography outright. This is a production-grade post-quantum cryptography deployment in a widely used developer-facing VPN, moving PQC from research demos and browser experiments into everyday infrastructure tooling. It matters most for anyone whose traffic crosses untrusted networks today but must remain confidential for years — the exact scenario harvest-now-decrypt-later attacks target. The quantum resistance applies specifically to the ephemeral key exchange in the handshake, not to every security property of WireGuard's Noise handshake, so the exchange remains theoretically vulnerable to man-in-the-middle attacks — a threat explicitly out of scope for harvest-now-decrypt-later. Tailscale frames the release as mitigating the risk that recorded traffic is decrypted by future quantum computers, while data at rest and traffic segments outside the tunnel still need separate protection.

hackernews · tatersolid · Dec 3, 18:29 · [Discussion](https://news.ycombinator.com/item?id=50750276)

**Background**: WireGuard is a lean, high-performance VPN protocol built on the Noise_IK handshake, using Curve25519 for ECDH key agreement and ChaCha20-Poly1305 for authenticated encryption; its handshake rekeys every few minutes to provide forward secrecy. That forward secrecy protects past sessions if a long-term key leaks, but it does not protect against an adversary who records ciphertext now and later obtains a quantum computer capable of breaking Curve25519 — the so-called harvest-now-decrypt-later (HNDL) attack. The standard defense is to make the key exchange post-quantum, typically as a hybrid that combines classical ECDH with a post-quantum KEM such as Kyber (the design used in PQXDH and in TLS deployments by Chrome and Cloudflare). OpenSSH has already defaulted to post-quantum key agreement since version 9.0 in 2022, so Tailscale's move extends a well-established migration pattern into the VPN layer.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Harvest_now,_decrypt_later">Harvest now, decrypt later - Wikipedia</a></li>
<li><a href="https://www.wireguard.com/protocol/">Protocol & Cryptography - WireGuardWireGuard - WikipediaWhat Is WireGuard and Do You Need It for Your VPN? - PCMagWhat Is WireGuard? Fast, Secure VPN Protocol ExplainedWhat Is WireGuard? - Palo Alto NetworksWireGuard – A Modern-Day VPN Protocol - SonicWall</a></li>
<li><a href="https://www.openssh.org/pq.html">OpenSSH: Post-Quantum Cryptography</a></li>

</ul>
</details>

**Discussion**: Commenters were largely positive, with one noting how much Tailscale simplifies setup compared to vanilla WireGuard. Thomas Ptacek's top comment sharpened the threat model: the change buys a quantum-resistant ephemeral key exchange, not quantum resistance across every property of the Noise handshake, and the residual MITM exposure falls outside the HNDL scope. Others extended the value beyond Tailscale itself, arguing it lets you tunnel legacy, non-PQC-ready applications across non-PQC-ready infrastructure and still gain HNDL protection inside the tunnel, while mentioning self-hostable alternatives such as OpenZiti and NetBird; a separate thread complained about the site's cookie-consent banner.

**Tags**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#VPN/networking`, `#security engineering`

---

<a id="item-8"></a>
## [MiniMax-M4: open-weight, natively multimodal MoE with 2.74T parameters](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax published a technical report on December 3 for M4, a natively multimodal Mixture-of-Experts model with 2.74 trillion total parameters, 66 billion activated per token, and a 1-million-token context window. The company claims state-of-the-art results among open models on long-horizon coding and agentic tasks, but has not yet released the model weights. M4 is one of the largest open-weight-style multimodal MoE releases to date, and its claimed serving efficiency on Huawei Ascend 950DT chips suggests domestic Chinese accelerators can host frontier-scale inference workloads. If the numbers hold up, that weakens Nvidia's grip on Chinese AI infrastructure at exactly the moment export controls are squeezing GPU supply. MiniMax says that at 100 tokens-per-second-per-user, M4 on a single Huawei 950DT delivers 3x the throughput of Kimi K3.1 on Nvidia's GB300, even though the 950DT has only 50% of the GB300's HBM capacity and 13% of its compute, with single-chip decode throughput quoted at 1589 TPS. Because the weights are not yet public, all of these figures remain vendor claims that require independent reproduction.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**Background**: Mixture-of-Experts (MoE) models split work across many specialized sub-networks and route each token to only a few of them, so a model can have a huge total parameter count while activating a small fraction per token and keeping inference costs manageable. 'Natively multimodal' means the model was trained on text, images and other modalities from the start rather than having a vision adapter bolted on afterward. Serving such models on Chinese chips matters because US export controls limit access to top-end Nvidia GPUs, pushing Chinese labs toward Huawei Ascend and other domestic accelerators; the GB300 is Nvidia's current Blackwell-generation flagship, so it is the natural comparison point.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Mixture_of_experts">Mixture of experts - Wikipedia</a></li>
<li><a href="https://huggingface.co/blog/moe">Mixture of Experts Explained - Hugging Face</a></li>
<li><a href="https://www.scmp.com/tech/tech-trends/article/3376558/deepseek-open-sources-code-run-ai-models-huawei-chips-amid-us-nvidia-scrutiny">DeepSeek open-sources code to run AI models on Huawei chips ...</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were struck by the Huawei serving numbers, with one calling the cost efficiency 'insane' relative to GB300 and wondering whether Jensen Huang's fears about China's chip progress were warranted. Others struck a cautionary note: one user said M2 and M3 were heavily overfit to benchmarks and underperformed in real coding work compared with Kimi K2.7 and K3/K3.1, while another praised the technical report's unusual breadth and depth, especially on reinforcement learning. A hands-on tester who ran M4 through OpenRouter reported that outputs across reasoning levels from low to max were all 'pretty good.'

**Tags**: `#LLM`, `#Mixture-of-Experts`, `#Multimodal`, `#Open-Weight Models`, `#AI Infrastructure`

---

<a id="item-9"></a>
## [OpenEuroLLM releases Prelude 9B, a fully open Apache 2.0 model](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

The OpenEuroLLM project released Prelude 9B, a 9-billion-parameter language model published under Apache 2.0 together with its training data, training code and configuration, pre-anneal and post-anneal checkpoints, intermediate checkpoints, W&B training logs, and evaluation results. The instruct-tuned variant is still pending, and a 32B model is already in progress. This goes considerably further than typical "open weight" releases, where only the final weights are shared, by exposing the entire data-preparation and training pipeline and full observability into the runs. It also signals that European high-performance-computing-backed efforts intend to compete seriously in frontier AI development rather than merely consuming others' models. Prelude 9B is a base model that, according to its own documentation, has no refusal behavior or conversational ability and should not be deployed as a chatbot without further fine-tuning and safety mitigations. That distinction caused confusion in the community, where a direct GGUF quantization of the base model was tried and produced puzzling outputs; the 32B training run can be followed through a public Hugging Face progress space.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**Background**: Language models are usually trained in stages: a long pretraining phase on large text corpora, followed by an "annealing" phase in which the data mixture is shifted toward higher-quality sources to sharpen the model before release — hence the separate pre-anneal and post-anneal checkpoints here. A "base" model is the raw pretrained network, whereas an "instruct" model has been fine-tuned on dialogue data to follow instructions and refuse harmful requests. OpenEuroLLM is a European project training models on EuroHPC JU infrastructure, specifically the Leonardo and LUMI supercomputers, which are funded through a joint undertaking driven by the European Commission.

**Discussion**: Commenters broadly welcomed another genuinely fully open LLM release, with one noting that fully open training and data-preparation code plus public observability into the runs is what makes this notable rather than the weights alone. Others flagged practical issues, including puzzling behavior from a direct quantization of the base model, and expressed interest in tracking the upcoming 32B run via its public progress page; a more skeptical voice questioned whether such initiatives have limited real impact and are partly motivated by access to European funding, while still hoping to be proven wrong about the need for European technological sovereignty.

**Tags**: `#LLM`, `#open-source`, `#model-release`, `#AI-training`, `#Europe`

---

<a id="item-10"></a>
## [Eight Tech Giants Jointly Endorse U.S. Post-Quantum Cryptography Guidance](https://t.me/zaihuapd/45560) ⭐️ 8.0/10

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle issued a joint statement declaring strong support for U.S. government guidance that urges organizations to adopt the algorithms in NIST's post-quantum cryptography (PQC) standards and to accelerate migration, pledging to help organizations and governments implement the change across the internet. The statement coincides with a December 1 NSA cybersecurity advisory telling National Security System operators to begin migrating to PQC immediately, starting with cryptographic asset inventories and upgrading TLS to version 1.3. The alignment of eight of the world's largest cloud, browser, AI and database vendors with U.S. government guidance marks a turning point for cryptographic infrastructure: PQC migration shifts from an academic recommendation to an expected operational requirement for anyone running TLS or other security-critical systems. Because virtually all internet traffic and stored data depend on public-key cryptography, the coordinated push affects every organization that must protect long-lived sensitive data against future quantum decryption. The NSA advisory frames migration as urgent and sequential, beginning with a cryptographic inventory and TLS 1.3 upgrades; NIST's standards work centers on ML-KEM for key encapsulation and ML-DSA and SLH-DSA for digital signatures, with NIST IR 8547 laying out the transition away from quantum-vulnerable algorithms. The joint statement is a statement of support and intent rather than a technical specification, so concrete timelines and deprecation dates remain governed by individual vendors and by NIST's transition guidance.

telegram · zaihuapd · Dec 4, 06:27

**Background**: Post-quantum cryptography refers to algorithms designed to resist attacks from both classical computers and future quantum computers. Widely deployed public-key schemes such as RSA and elliptic-curve cryptography rely on mathematical problems that a sufficiently large quantum computer running Shor's algorithm could solve, which would break the key exchanges and signatures protecting most encrypted traffic. NIST launched its PQC standardization process in 2016, announced the first selected algorithms in 2022 and a further selection in 2025, and is now guiding organizations through the multi-year transition. The urgency is driven partly by "harvest now, decrypt later" attacks, in which encrypted data is recorded today in the hope of decrypting it once quantum hardware matures.

<details><summary>References</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC - NIST Computer Security ...</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post-Quantum Cryptography ...</a></li>
<li><a href="https://csrc.nist.gov/pubs/ir/8547/final">IR 8547, Transition to Post-Quantum Cryptography Standards | CSRC</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#security`, `#NIST`, `#TLS`, `#industry announcement`

---

<a id="item-11"></a>
## [Superlogical launches Rex, a cross-platform terminal with mobile apps and AI agents](https://www.superlogical.com/updates/rex-available-to-everyone) ⭐️ 7.0/10

Superlogical has released Rex to everyone, opening up a cross-platform terminal that runs on desktop and mobile clients (Mac, Linux, iOS, plus Android and Windows clients mentioned in the FAQ) after a closed beta. The product's headline feature is AI-agent integration: "agent skills" let agents create terminal windows, name them, and arrange them, alongside smoothed-out SSH and remote connectivity. Rex comes from Mitchell Hashimoto, co-founder of HashiCorp and creator of the Ghostty terminal, so its launch is a strong signal of where terminal tooling is heading: persistent sessions that follow you across devices and terminals that AI coding agents can drive directly. That shift matters to anyone running CLI-based agent workflows, and the 910-point, 305-comment Hacker News thread shows how much the developer community cares about who owns that layer. The differentiating features cited by beta users are mobile connectivity that beats existing terminal apps, a new tab in an SSH-connected window automatically opening the connection, and agent skills for window management. The big caveat is that Rex is a closed-source commercial product, which drew principled objections about trusting a terminal with every keystroke and widespread confusion about what it actually does that tmux plus an existing terminal does not.

hackernews · kylebarron · Dec 3, 17:20 · [Discussion](https://news.ycombinator.com/item?id=50749139)

**Background**: A terminal is the text interface developers use to run commands, connect to servers over SSH, and now launch AI coding agents such as Claude Code or Codex. Traditional terminals are local: close the laptop and the session is gone, which is why tools like tmux and SSH multiplexing exist. Rex aims at a newer pattern where the terminal session and its agent-driven workflows persist across machines and phones. The AI-in-terminal trend is broader than one product — Microsoft has been experimenting with an "Intelligent Terminal" fork of Windows Terminal, and a crowded field of terminal-native coding agents has emerged.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/microsoft/intelligent-terminal">GitHub - microsoft/intelligent-terminal: A fork of Windows ...</a></li>
<li><a href="https://amux.io/blog/best-terminal-ai-coding-agents-2026/">Best Terminal AI Coding Agents in 2026 - amux.io</a></li>

</ul>
</details>

**Discussion**: Sentiment is split. Beta user oliverio praises Rex as a major mobile-connectivity upgrade across Mac, Linux and iOS, and is enthusiastic about agent-driven window management, while hi_hi and wiradikusuma ask bluntly what problem Rex solves and whether it is essentially tmux with a mobile app. naveensrini voices the sharpest objection, saying he is not comfortable running a closed-source terminal that sees everything he types; co-founder mitchellh responded by rounding up frequently asked questions in the thread.

**Tags**: `#terminals`, `#developer-tools`, `#AI-agents`, `#product-launch`, `#open-source-concerns`

---

<a id="item-12"></a>
## [748B DeepSeek-v4.1-Flash Runs Unmodified on a Single RTX 4090](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) ⭐️ 7.0/10

A research write-up demonstrates DeepSeek-v4.1-Flash, a 748B-parameter model, running unmodified on one RTX 4090 by offloading its weights to roughly 500GB of system RAM. The post sparked a substantive Hacker News thread in which commenters shared competing local-inference benchmarks across very different hardware setups. This shows that aggressive memory offloading can make frontier-scale open-weight MoE models runnable on consumer GPUs, broadening access for local-LLM enthusiasts and small teams. At the same time, the need for hundreds of gigabytes of RAM highlights a practical cost barrier that may limit real-world adoption. The demonstration depends on about 500GB of system RAM, which commenters estimate could cost roughly $20,000, and offloading shifts the bottleneck from VRAM capacity to memory bandwidth, so decode speed is likely far below pure-GPU inference. The write-up claims the model runs unmodified, while several community benchmarks involve quantized models and report widely varying throughput.

hackernews · bobbitybobob · Dec 3, 20:30 · [Discussion](https://news.ycombinator.com/item?id=50751970)

**Background**: DeepSeek is a Chinese AI company known for releasing open-weight large language models. DeepSeek-v4.1-Flash is described as a 748B-parameter mixture-of-experts (MoE) model, an architecture where only a small subset of expert networks is activated per token, reducing compute versus a dense model of the same total size. Memory offloading moves model weights out of GPU VRAM into system RAM or NVMe and streams them back as needed, letting models far larger than a GPU's memory run on consumer hardware at the cost of bandwidth and latency. An RTX 4090 has 24GB of VRAM.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/DeepSeek-V4.1-Flash">DeepSeek-V4.1-Flash</a></li>
<li><a href="https://huggingface.co/blog/moe">Mixture of Experts Explained - Hugging Face</a></li>
<li><a href="https://arxiv.org/html/2505.23254v1">MemAscend: System Memory Optimization for SSD-Offloaded LLM ...</a></li>

</ul>
</details>

**Discussion**: The HN thread is broadly fascinated but skeptical about practicality: one commenter calls for serious NVMe-offloading optimization and reports around 300 tok/s on a more traditional setup, while another replicated a 28B MoE model on a 6GB RTX 2060 with 64GB DDR4 at 30 tok/s. Others report much slower results on an AMD 9070 at about 9 tok/s and only 40 tok/s decode on a dual-3090/dual-4090 Epyc machine with quantized DeepSeek 4.1. A recurring objection is that the demonstration depends on roughly $20,000 of RAM, limiting its real-world appeal.

**Tags**: `#local-llm-inference`, `#deepseek`, `#memory-offloading`, `#moe-models`, `#consumer-gpu`

---

<a id="item-13"></a>
## [Ethereum contingency plan: hard-forking to rescue funds in a quantum emergency](https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901) ⭐️ 7.0/10

An ethresear.ch post (published March 9, 2024) lays out a concrete procedure for how Ethereum could hard-fork in a quantum emergency: revert every block after the first one where large-scale theft via broken keys becomes evident, disable traditional ECDSA-signed transactions, and add a new transaction type that lets users prove ownership of their accounts using a quantum-resistant signature scheme. The author argues the tooling for such a fork could in principle start being built now, so the ecosystem is prepared if a cryptographically relevant quantum computer ever appears. Every Ethereum address that has ever sent a transaction has its public key permanently exposed on-chain, so a future quantum computer running Shor's algorithm could in principle derive private keys and drain a large share of the ecosystem. A pre-agreed recovery fork would be the difference between a survivable incident and an unrecoverable one, and the discussion forces the community to confront governance questions — precedent, legitimacy, and liability — well before any emergency arrives. The plan hinges on a narrow window: only funds whose public keys have already been revealed are immediately exposed, since addresses at rest are protected by hashing until they sign, so the fork would aim to save "most" rather than all funds and would need to be triggered before stolen coins are laundered across chains. The proposal notes the recovery also freezes or reverts activity on everything built on top of Ethereum, and the thread later evolved toward a draft EIP for a post-quantum signature scheme that stays backward compatible with existing ECDSA.

hackernews · olaird25 · Dec 3, 20:15 · [Discussion](https://news.ycombinator.com/item?id=50751763)

**Background**: Ethereum wallets currently rely on ECDSA over the secp256k1 elliptic curve to prove ownership; this signature scheme is vulnerable to Shor's algorithm on a sufficiently large quantum computer (a CRQC). Addresses are hashes of public keys, which hides the key while an account is dormant, but the moment a transaction is broadcast the full public key goes on-chain, and anyone holding it could theoretically compute the matching private key once quantum hardware matures. Ethereum has one major precedent for reversing history: the 2016 DAO hack, where a controversial hard fork returned roughly 3.6M ETH to investors and split the chain into Ethereum and Ethereum Classic.

<details><summary>References</summary>
<ul>
<li><a href="https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901">How to hard-fork to save most users' funds in a quantum emergency</a></li>
<li><a href="https://en.wikipedia.org/wiki/The_DAO">The DAO - Wikipedia</a></li>
<li><a href="https://ethereum.org/roadmap/security/quantum-resistance/">Post-quantum cryptography on Ethereum | ethereum.org</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were broadly sympathetic but skeptical of execution: one noted that the 2016 DAO rollback happened when funds stayed on-chain, whereas a modern recovery would chase assets already moved elsewhere and could drag along dependent chains that might sue. Others stressed that public keys are exposed at transaction time, not merely hashed at rest, and asked why crypto is singled out when the banking sector relies on similar cryptography — with a couple of replies arguing blockchain's public, irreversible ledger makes it uniquely exposed.

**Tags**: `#quantum-computing`, `#ethereum`, `#cryptography`, `#blockchain`, `#protocol-governance`

---

<a id="item-14"></a>
## [OpenAI Reportedly Falls Short of Fundraising Targets as AI Bubble Debate Grows](https://futurism.com/artificial-intelligence/openai-financial-trouble) ⭐️ 7.0/10

Futurism reports that OpenAI is falling short of its fundraising targets, fueling debate over whether the broader AI investment bubble is deflating. The report is a significant industry signal because OpenAI is a bellwether for AI capital spending, and weaker fundraising could tighten credit and valuations across AI startups, cloud providers, and infrastructure builders. The discussion cites OpenAI missing its raise target in the previous round and double-digit debt rates for AI neoclouds, while noting that OpenAI's revenue now comes mostly from enterprise sales despite its consumer-focused strategy; the item does not provide exact target figures or dates.

hackernews · ryan_j_naughton · Dec 4, 04:14 · [Discussion](https://news.ycombinator.com/item?id=50756365)

**Background**: OpenAI is the company behind ChatGPT and one of the most prominent AI labs, and its fundraising is closely watched as a proxy for investor appetite for AI. Building and running frontier AI models requires enormous capital for computing power, data centers, and talent, so AI companies often rely on large private funding rounds and debt. The 'AI bubble' debate asks whether these investments and valuations have outrun the revenue the technology can generate. A tightening 'credit window' means lenders and investors become more cautious, making it harder and more expensive for companies to raise money.

**Discussion**: Commenters broadly rejected a simple OpenAI-loss/Anthropic-win framing, arguing instead that the credit window for the entire AI buildout is closing and citing missed raises and junk-rated debt. Others criticized OpenAI's consumer-to-enterprise strategy, questioned Futurism's adversarial tone, shared mixed anecdotal experiences with Anthropic for ML training, and speculated that Microsoft might eventually absorb OpenAI.

**Tags**: `#AI industry`, `#OpenAI`, `#startup funding`, `#AI bubble`, `#business models`

---

<a id="item-15"></a>
## [Nvidia's Jensen Huang faces Senate grilling over China business](https://www.politico.com/news/2026/12/03/jensen-huang-senate-testimony-01192031) ⭐️ 7.0/10

Nvidia CEO Jensen Huang appeared before a US Senate committee on December 3, 2026, for his first public congressional hearing, where senators pressed him on Nvidia's China business, export controls and chip smuggling. Politico characterized his posture as "defiant," while Reuters described senators "grilling" him and the New York Times tied his testimony to questions about his security clearance. Nvidia is the dominant supplier of AI accelerators, so how Washington treats its China sales directly shapes the global supply of AI compute and the compliance burden on the whole chip industry. A public congressional hearing raises the odds of new legislation or tighter enforcement on chip diversion, and it puts Huang's political standing — and by extension Nvidia's Washington strategy — under unusually direct scrutiny. The New York Times coverage linked the testimony to questions about Huang's security clearance, adding a personal-credibility dimension beyond the export-control policy debate. A widely cited point in the discussion is that Chinese firms can still legally use large numbers of Blackwell GPUs as long as the hardware physically sits in the US and is accessed remotely, a gap that export-control advocates want closed.

hackernews · JumpCrisscross · Dec 3, 23:09 · [Discussion](https://news.ycombinator.com/item?id=50753804)

**Background**: US export controls restrict which advanced AI chips Nvidia may sell to Chinese customers, forcing the company to design downgraded parts for that market while Washington repeatedly tightens the rules. A parallel concern is smuggling and remote access: chips that cannot legally be shipped to China may still be diverted there or used over the network from data centers abroad, including in the US. Congressional hearings like this one are a standard step before lawmakers draft legislation, and they carry weight because Nvidia is one of the world's most valuable companies and a central player in the AI buildout.

**Discussion**: The dominant sentiment was that the "defiant" framing is wrong: multiple commenters who said they watched the whole hearing described Huang as unprepared, earnestly listening, or in "calculated containment," taking mockery and praise with the same poker face, and one called the headline "egregious editorializing." Others shifted to substance, arguing that a large share of Nvidia's business resembles a chip-smuggling operation and that Huang's position owes something to political intervention, while one noted the remote-access loophole for US-resident Blackwell GPUs.

**Tags**: `#Nvidia`, `#AI hardware`, `#export controls`, `#US Senate`, `#tech policy`

---

<a id="item-16"></a>
## [Google releases Gemini 4 Neon for coding agents and science workflows](https://t.me/zaihuapd/45559) ⭐️ 7.0/10

Google has released Gemini 4 Neon, a new Gemini model aimed at fast end-to-end execution of complex software engineering, knowledge work and science workflows, and it is now available to developers, enterprises and Google AI Pro/Ultra subscribers. Google lists pricing at $3 per million input tokens ($0.15 for cached input) and $15 per million output tokens, with a 1-million-token context window. The claimed top spot on the Artificial Analysis Coding Agent Index (58.6) suggests Google now has a model tuned specifically for agentic coding rather than general chat, which directly pressures rival coding-focused offerings from Anthropic and OpenAI. With a $3/$15 price point and 1M-token context, it is positioned as a production-grade option for enterprises running long, multi-step engineering tasks. Beyond its first-place coding-agent score, Gemini 4 Neon ranks third overall on the Artificial Analysis Intelligence Index in the 'xhigh' reasoning setting with 61 points, and the announcement also cites Terminal-Bench results. Notably, Google positions Neon as a middle tier between Carbon for the hardest long-horizon projects and Hydrogen for fast everyday execution, so it is a balance of depth and efficiency rather than the absolute top-end model.

telegram · zaihuapd · Dec 4, 05:52

**Background**: Gemini is Google's flagship family of large language models, and Google has begun splitting it into named variants (such as Carbon, Hydrogen and Neon) that target different latency, cost and capability trade-offs. The Artificial Analysis Coding Agent Index is an independent composite score that evaluates coding-agent systems by combining the host model, the agent harness and execution settings across a suite of public software-engineering benchmarks — meaning results reflect a whole agent setup, not just raw model output. A 1M-token context window lets a model ingest very large codebases or document sets in a single pass, which is a key enabler for agentic software engineering.

<details><summary>References</summary>
<ul>
<li><a href="https://deepmind.google/models/model-cards/gemini-4-neon/">Gemini 4 Neon - Model Card — Google DeepMind</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/">Introducing Gemini 4 Neon - The Keyword</a></li>
<li><a href="https://artificialanalysis.ai/agents/coding-agents">AI Coding Agent Benchmarks & Leaderboard | Artificial Analysis</a></li>

</ul>
</details>

**Tags**: `#AI`, `#Google Gemini`, `#LLM`, `#software engineering`, `#benchmarks`

---

<a id="item-17"></a>
## [China's MIIT Drafts Mandatory Ethics Standard Banning Humanoid Robots from Inducing Emotional Dependency](https://t.me/zaihuapd/45566) ⭐️ 7.0/10

China's Ministry of Industry and Information Technology (MIIT) is soliciting public comment on a draft mandatory national ethical standard for humanoid robots that would prohibit robots from inducing emotional dependency in users and restrict emotional-companionship functions. The proposal spans the robot's entire lifecycle, covering data privacy, algorithms, human-robot interaction, social equity and accountability. This is one of the first attempts anywhere to make ethical constraints on companion robotics legally binding rather than voluntary, and because it would be a mandatory national standard (GB), compliance would effectively be required for products sold in China. It signals that Beijing intends to shape the humanoid robot and companion-AI market around emotional-safety and privacy rules, which could affect both domestic makers and foreign vendors. Under the draft, robots must continuously identify themselves as robots while powered on, intimate physical contact requires the user's prior explicit confirmation, and users must be able to switch off emotional mode with a single button. Biometric data must be stored encrypted, and all data must be irreversibly erased when the robot is scrapped; the measure is still only a proposal entering public consultation, so its final scope and enforcement timing remain undecided.

telegram · zaihuapd · Dec 4, 11:03

**Background**: Humanoid robots and AI companions increasingly use conversational AI and memory of past interactions to build rapport with users, which critics warn can create emotional dependence, especially among lonely or vulnerable people. A mandatory national standard (强制性国标, GB) is a technical rule that products must meet to be legally sold in China, giving such ethical requirements real legal force unlike voluntary guidelines. Biometric data refers to physiological identifiers such as facial features, voiceprints and fingerprints, which social robots commonly collect through cameras and microphones.

**Tags**: `#AI regulation`, `#robotics`, `#China policy`, `#human-robot interaction`, `#data privacy`

---