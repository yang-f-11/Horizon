---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

> From 29 items, 11 important content pieces were selected

---

1. [Linux on M4 Max idles at 2.56W vs macOS 4.78W](#item-1) ⭐️ 8.0/10
2. [JSON Huang: Parallel Prefix-Sum JSON Parsing on GPUs](#item-2) ⭐️ 8.0/10
3. [Anthropic Engineer Confirms Encrypted, Server-Gated Binary in Claude Desktop](#item-3) ⭐️ 8.0/10
4. [Asahi Linux 7.4 Report Details Apple Silicon Trackpad and Audio Reverse Engineering](#item-4) ⭐️ 8.0/10
5. [OpenAI claims model-generated Lean proofs of major conjectures](#item-5) ⭐️ 8.0/10
6. [Essay warns concentrated AI control could lock down future research](#item-6) ⭐️ 7.0/10
7. [Practical Collision Attacks Advance to 38 Steps of SHA-512](#item-7) ⭐️ 7.0/10
8. [Nvidia AI chips now use 6–9% of global EUV capacity](#item-8) ⭐️ 7.0/10
9. [Seoul National University professor alleges research idea leak, quits Claude](#item-9) ⭐️ 7.0/10
10. [South Korea's Free 'AI for All' Service Launches December 15, Built by Three Major Consortiums](#item-10) ⭐️ 7.0/10
11. [Cryptographers urge Anthropic and OpenAI to open models for vulnerability research](#item-11) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [Linux on M4 Max idles at 2.56W vs macOS 4.78W](https://axxzywastaken.github.io/aurora-feed/) ⭐️ 8.0/10

A user-run benchmark reported that Linux running on an M4 Max MacBook idles at 2.56W compared with 4.78W under macOS — roughly 46% less power, translating to about 39 hours versus 21 hours of idle battery life and up to 2.8× the runtime. The measurements also noted zero GPU wakeups while the desktop is static, with background activity kept on the efficiency cores. If the figures hold up, this is one of the strongest practical arguments yet that Linux can outperform vendor-tuned firmware on Apple Silicon, making a MacBook running Linux a compelling default choice for power users and developers. It also strengthens the case for open-source power management as a competitive advantage rather than merely a compatibility effort. The poster flagged important caveats: tests were run at low screen brightness and used short 12-second sampling windows, so real-world mixed workloads may differ. The result also depends on specific tuning, since community members report needing CPU throttling tweaks on other machines to reach good battery life.

hackernews · cwaffles · Dec 28, 00:56 · [Discussion](https://news.ycombinator.com/item?id=51080048)

**Background**: Asahi Linux is a community project started by Hector Martin that reverse-engineers Apple Silicon SoCs — which Apple does not publicly document — to port the Linux kernel and drivers to M1-and-later Macs; its flagship distribution is Fedora Asahi Remix, and Apple explicitly permits booting unsigned or custom kernels on Macs. Because Apple Silicon power management is undocumented, the project had to build its own drivers and idle-state handling from scratch, and work such as the 'Apple MGR misc controls' driver has been upstreamed to shave roughly a watt off idle power. This makes direct comparisons against macOS the key benchmark for whether the port is ready as a daily-driver OS.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Asahi_Linux">Asahi Linux - Wikipedia</a></li>
<li><a href="https://asahilinux.org/about/">About - Asahi LinuxAsahi Linux - GitHubAsahi Linux Ending Out 2026 With Trackpad Improvements, KVM ...These Linux Distros Can Run on Apple Silicon Mac - It's FOSSFrequently Asked Questions (FAQ) - Fedora Docs</a></li>
<li><a href="https://www.phoronix.com/news/Apple-M1-Power-Savings-Linux-73">Apple M1 Series SoCs To See ~1 Watt Power Savings With Linux ...</a></li>

</ul>
</details>

**Discussion**: Commenters were largely enthusiastic, arguing this makes a MacBook plus Linux the best developer laptop and praising Asahi on an M2 Pro 14-inch as nearly on par with macOS, complete with notch and 120Hz support. Others supplied concrete idle figures and caveats about test conditions, recalled a 30-year-old anecdote about Linux running cooler than Windows on fanless laptops, and expressed a wish for a comparable ARM64 laptop with an Ethernet port.

**Tags**: `#Linux`, `#Apple Silicon`, `#Asahi Linux`, `#Power Management`, `#Battery Life`

---

<a id="item-2"></a>
## [JSON Huang: Parallel Prefix-Sum JSON Parsing on GPUs](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 8.0/10

A technical deep-dive presents 'JSON Huang,' a parallel-scan/prefix-sum-based algorithm for parsing JSON on GPUs, illustrated with the author's 'pleasant' library. The author says he is working locally to make the parser outperform simdjson in raw throughput and energy efficiency, but public benchmarks are not yet available. It explores whether GPUs can accelerate JSON parsing for large-scale logs, analytics, and data-staging workloads, where CPU SIMD parsers such as simdjson currently set the performance bar. The discussion also highlights a key architectural tradeoff: GPU transfer overhead only pays off at large batch sizes or when data already resides on the GPU. The approach maps parsing state transitions onto a parallel prefix sum, enabling data-parallel processing across JSON input, and the author says graph.profile() is being used to guide GPU-time optimizations. Commenters note that public performance numbers accounting for host-to-device transfer are still missing, so the case for small documents remains weak.

hackernews · matthewmatthew · Dec 27, 16:51 · [Discussion](https://news.ycombinator.com/item?id=51075712)

**Background**: Parallel prefix sum, or scan, is a standard parallel-algorithm building block that computes prefix results across an array rather than only a final fold, and it is widely implemented on CUDA. simdjson is a C++ JSON parser that uses SIMD instructions and microparallel algorithms to parse JSON at gigabytes per second, making it the natural CPU baseline. Parsing JSON on GPUs also raises concerns about warp divergence and host-device data movement, since JSON structure is data-dependent and GPU kernels generally need large batches to amortize transfer costs.

<details><summary>References</summary>
<ul>
<li><a href="https://developer.nvidia.com/gpugems/gpugems3/part-vi-gpu-computing/chapter-39-parallel-prefix-sum-scan-cuda">Chapter 39. Parallel Prefix Sum (Scan) with CUDA | NVIDIA ...</a></li>
<li><a href="https://github.com/simdjson/simdjson">GitHub - simdjson/simdjson: Parsing gigabytes of JSON per ...</a></li>
<li><a href="https://ieeexplore.ieee.org/document/6835939">Warp-level divergence in GPUs: Characterization, impact, and ...</a></li>

</ul>
</details>

**Discussion**: Commenters praised the clear explanation of prefix sums and the state-machine/monad framing, while several pushed for benchmarks that include data transfer and noted that small JSON documents are unlikely to benefit from GPU offloading. The author replied that benchmarking against simdjson is in progress, and others shared related work such as StringZilla's GPU/SIMD backends and a Metal-based ripgrep experiment reporting 3.4–3.8x speedups on selective workloads.

**Tags**: `#json-parsing`, `#gpu-computing`, `#parallel-algorithms`, `#simd`, `#performance-engineering`

---

<a id="item-3"></a>
## [Anthropic Engineer Confirms Encrypted, Server-Gated Binary in Claude Desktop](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 8.0/10

An Anthropic engineer confirmed that Claude Desktop ships a roughly 255 KB encrypted binary at resources/umber-finch.bin whose ciphertext has no local decryption key. If Anthropic enables the gate server-side, the decryption key is delivered through the /device_check_token path, and whatever the component reports back is re-encrypted before being sent to Anthropic, so even network traffic inspection would not reveal its contents. The disclosure turns a technical curiosity into a broader trust question about inference providers: a widely installed desktop AI app can carry opaque, remotely activatable code on users' machines, and users have no way to audit it. It also sharpens the argument that any shell-capable coding agent connected to a third-party model provider is functionally a remote access trojan if that provider is compromised or acts against the user's interest. Commenters note the gate appears to be server-controlled and off by default, so the component is inert until Anthropic flips it, and that the binary is small enough to be a targeted check rather than a full feature. As described, the payload is doubly obscured — decryption key only obtainable from Anthropic's server, and the returned report encrypted again — leaving users dependent on Anthropic's disclosure rather than on local verification.

hackernews · stefan_ · Dec 28, 02:32 · [Discussion](https://news.ycombinator.com/item?id=51080837)

**Background**: Claude Desktop is Anthropic's desktop client for its Claude models; it typically retains network access and, in agentic modes, can read files and run commands on the local machine. A backdoor in computing is generally defined as a mechanism that bypasses normal authentication or encryption to give hidden access, and shipping a legitimate-looking application binary with such hidden functionality is a well-known persistence technique tracked as MITRE ATT&CK T1554. Because encrypted components cannot be inspected like ordinary open code, users must trust the vendor's description of what the component does and when it runs.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Backdoor_(computing)">Backdoor (computing) - Wikipedia</a></li>
<li><a href="https://attack.mitre.org/techniques/T1554/">Compromise Host Software Binary, Technique T1554 - Enterprise ...</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread is largely critical: one commenter calls the setup "pretty godawful" regardless of whether the returned data is malicious, another argues that Claude Code and any harness pointed at a third-party inference provider is already a RAT with a full shell, and others raise the absence of a telemetry opt-out for an app that can see all of their source code. A separate commenter claims negative posts about Anthropic are sinking faster on HN than other submissions, hinting at distrust of moderation rather than reassurance.

**Tags**: `#AI security`, `#privacy`, `#Claude Desktop`, `#supply chain trust`, `#telemetry`, `#code agents`

---

<a id="item-4"></a>
## [Asahi Linux 7.4 Report Details Apple Silicon Trackpad and Audio Reverse Engineering](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux published its 7.4 progress report, detailing continued reverse-engineering of Apple Silicon hardware, including how the Taptic Engine-based trackpad works and the quirks of the audio sample rate behavior on M-series chips. The report also covers audio driver work tied to power management behavior that the developers described as seemingly "impossible." The progress report shows that Linux support on Apple Silicon keeps advancing at the driver level even without any documentation from Apple, and the audio fixes are landing upstream in the Linux kernel's 7.4 cycle so users of Fedora Asahi Remix and other distributions benefit automatically. The depth of the trackpad and audio analysis also makes the report a valuable public reference for anyone doing hardware reverse engineering. The report explains that the Taptic Engine is essentially a tiny spring-loaded weight driven by electromagnetic induction, capable of extremely fast and precise motion, so by carefully timing vibrations, wavefronts can be made to constructively interfere at a chosen point on the trackpad surface to simulate a click. On the audio side, the driver work overcomes unusual hardware design and power management constraints, and is being prepared to use Linux's new shared GPIO infrastructure so multiple drivers can share the same GPIO lines.

hackernews · hjun1052 · Dec 27, 10:13 · [Discussion](https://news.ycombinator.com/item?id=51072336)

**Background**: Asahi Linux is a community project, started by Hector Martin, that ports the Linux kernel and related software to Apple Silicon Macs by reverse-engineering the SoCs, since Apple publishes no public documentation or drivers for other operating systems. Apple does allow booting unsigned or custom kernels on Apple Silicon Macs, which makes the project legally and technically feasible. Its flagship distribution is Fedora Asahi Remix, a collaboration with the Fedora Project, and most hardware support work is upstreamed into the mainline kernel and other open source projects.

<details><summary>References</summary>
<ul>
<li><a href="https://asahilinux.org/about/">About - Asahi LinuxAsahi Linux: Linux on Macs with Apple SiliconAsahi Linux - GitHubAsahi Linux is reverse-engineering support for Apple Silicon ...GitHub - Ghost-Silver/asahi-g16-toolkit: Apple Silicon G16 ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Asahi_Linux">Asahi Linux - Wikipedia</a></li>
<li><a href="https://www.phoronix.com/news/Linux-Apple-Audio-Shared-GPIO">Linux 7.4 To Improve Apple Silicon Audio Support & Its ...</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters praised the reports as a "treasure trove" of information, with several singling out the Taptic Engine wavefront explanation and the sample rate section as exceptionally detailed reverse-engineering work. Others said they prefer Asahi Linux over alternatives on M1 Pro hardware but are holding off on installing it until features like Touch ID work and long-standing battery and sleep concerns are resolved, asking how much those have improved in recent releases.

**Tags**: `#Linux`, `#Apple Silicon`, `#Asahi Linux`, `#reverse engineering`, `#hardware drivers`, `#kernel`

---

<a id="item-5"></a>
## [OpenAI claims model-generated Lean proofs of major conjectures](https://t.me/zaihuapd/46040) ⭐️ 8.0/10

On December 12, OpenAI reportedly added 12 model-generated mathematics manuscripts to a public repository, claiming its internal model produced Lean-formalized proofs of the abc conjecture, Schanuel's conjecture, and an extended Riemann hypothesis that includes the classical RH. If independently verified, these claims would represent a striking AI-for-mathematics milestone, since the three conjectures are famous open problems and Lean verification could make machine-generated proofs checkable. They would also raise broader questions about how AI proof generation and formal verification may change mathematical practice. The claim surfaced through a Telegram post with truncated context and no independent verification or community discussion included. A Lean proof only verifies that a formal statement follows from the chosen definitions and axioms, so the fidelity of each formalization to the original conjecture still needs to be checked.

telegram · zaihuapd · Dec 27, 13:53

**Background**: The abc conjecture concerns the relationship between addition and multiplication of integers: for coprime a+b=c, it bounds c in terms of the distinct prime factors of abc, and it would imply many other number-theory results. Schanuel's conjecture predicts algebraic independence of exponentials of linearly independent complex numbers, with consequences such as algebraic independence of e and π. The Riemann hypothesis concerns the distribution of prime numbers, and an extended version would strengthen or generalize it. Lean is an interactive proof assistant that lets mathematicians write machine-checkable formal proofs.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">abc conjecture - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#AI for Mathematics`, `#OpenAI`, `#Lean`, `#Formal Verification`, `#Mathematical Conjectures`

---

<a id="item-6"></a>
## [Essay warns concentrated AI control could lock down future research](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) ⭐️ 7.0/10

Josh Strange published an essay, "Pulling up the ladder, locking down the future," arguing that control over powerful AI is being concentrated among a handful of corporations and that closing off open access risks locking down future research and the ability of ordinary people to challenge unjust rules. The opinion piece, scored 7.0/10, ignited a large Hacker News discussion with roughly 1,189 points and 541 comments. Decisions about whether frontier AI models should be open-weight or closed are being made right now by a small number of labs and regulators, directly shaping who is allowed to do advanced research and how much independent scrutiny of these systems remains possible. The debate also touches a broader question of AI governance: whether concentrating capabilities in a few companies is itself a safety measure or a new kind of gatekeeping. The piece is opinion and commentary rather than a technical breakthrough, and its most controversial move is an extended analogy to civil disobedience — arguing that ending slavery, segregation and disenfranchisement required breaking the law of the time, and therefore that a society with "no crime" is stagnant. Critics in the thread countered that the essay implicitly assumes equality as the goal and that independence — being able to switch away from a lab's rules — is both more realistic and more useful than competing with incumbents.

hackernews · joshstrange · Dec 27, 15:02 · [Discussion](https://news.ycombinator.com/item?id=51074546)

**Background**: Open-weight models are systems whose trained parameters are published so anyone can download and run them locally, as opposed to closed models that are only reachable through a vendor's API under the vendor's terms. This has become a central policy fault line: major labs including Anthropic have felt compelled to publish their positions on open-weights models amid accusations that they want to restrict them to protect their business, while safety researchers warn that advanced, unguarded open models are becoming widely accessible. Academic work such as "The Open-Weight Paradox" argues that the binary framing of "openness as risk, restriction as safety" is flawed, because access restrictions without governed alternatives may simply displace risk rather than reduce it.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/position-open-weights-models">Our position on open-weights models \ Anthropic</a></li>
<li><a href="https://arxiv.org/abs/2604.17413">The Open-Weight Paradox: Why Restricting Access to AI Models ...Our position on open-weights models \ AnthropicWhy open-weight models without guardrails are a AI safety ...Practical evaluation of AI models: PwCOpen models have real benefits. Do they outweigh the risks?The Open-Weight Paradox: Why Restricting Access to AI Models ...Open vs. closed: The debate shaping the future of AI - CNN</a></li>
<li><a href="https://www.npr.org/2026/05/31/nx-s1-5816391/ai-safety-concerns-danger-open-weight-models-risks">Why open-weight models without guardrails are a AI safety ...</a></li>

</ul>
</details>

**Discussion**: Sentiment in the thread was largely sympathetic to the author's alarm: one commenter cited a screenshot of mathematician Terence Tao querying an open model about math and worried that research may soon be possible only inside the right department at a handful of American corporations. Many strongly endorsed the argument that "law is not justice," with one calling the author "on fire, in the best way," while a dissenting commenter argued that independence (being ready to switch) is a better goal than equality, noting that Anthropic cannot actually ban pre-training. Others questioned whether labs' own data-scraping practices undercut their moral position.

**Tags**: `#ai-policy`, `#open-access`, `#ai-ethics`, `#regulation`, `#hacker-news-discussion`

---

<a id="item-7"></a>
## [Practical Collision Attacks Advance to 38 Steps of SHA-512](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

A new IACR ePrint paper (2026/3595) presents the first practical standard-IV collision attacks on 37- and 38-step SHA-512, along with an improved theoretical collision attack on 39-step SHA-512. The cost of finding a 38-step collision has dropped to roughly 2^53.58 (about 1,479 V100-hours), and the authors report that the methods also extend to 38–39 steps of SHA-256. The result shows collision attacks on reduced-round SHA-2 continuing to climb rapidly — from 28 to 38 of 80 steps and from 2^99 to about 2^53.6 in cost within roughly two years — which sharpens the debate over how much security margin modern hash functions really retain. Full SHA-512 and SHA-256 remain unbroken, so deployed systems are not immediately at risk, but cryptographers treat these margins as an early-warning signal. The attack targets a heavily weakened variant: SHA-512 has 80 steps total, so 38 steps is less than half the full function, and the paper's own summary notes 39-step SHA-512 is still only theoretical. Notably, co-author Hongbo Yu also worked on the 2005 MD5 and SHA-1 breaks, and the authors emphasize that the techniques transfer to SHA-256 at 38–39 of its 64 steps.

hackernews · quantumauditlab · Dec 27, 11:10 · [Discussion](https://news.ycombinator.com/item?id=51072633)

**Background**: A collision attack on a hash function tries to find two different inputs that produce the same digest, which undermines signatures, certificates, and other systems that trust a hash as a unique fingerprint; this differs from a preimage attack, where the adversary targets a specific hash value. SHA-2 (including SHA-256 and SHA-512) has been standardized since 2001 and is the backbone of modern TLS, code signing, and blockchain systems. Cryptanalysis on such designs typically proceeds by attacking reduced-round variants first: SHA-512 processes message blocks through 80 iterations (called steps or rounds), and breaking a smaller number of steps reveals how close generic attacks are to the full design.

<details><summary>References</summary>
<ul>
<li><a href="https://eprint.iacr.org/2026/3595">New Collision Attacks on SHA-512 - eprint.iacr.org</a></li>
<li><a href="https://link.springer.com/chapter/10.1007/978-3-032-01901-1_7">New Collision Attacks on Round-Reduced SHA-512 - Springer</a></li>
<li><a href="https://en.wikipedia.org/wiki/Collision_attack">Collision attack - Wikipedia</a></li>

</ul>
</details>

**Discussion**: On Hacker News the thread was large and generally technically informed, with commenters correcting overblown readings of the headline — noting that 38 of 80 steps is a severely weakened version and not a break of SHA-2, and that SHA-512 has survived 25 years where MD5 and SHA-1 fell within about ten. Others argued that attacks always improve and that AI may be accelerating that pace, urging developers to prefer larger keys and internal states ("cryptomaxxing"), while one commenter questioned why the paper says "steps" where the rest of cryptography says "rounds".

**Tags**: `#cryptography`, `#SHA-512`, `#hash functions`, `#cryptanalysis`, `#security`

---

<a id="item-8"></a>
## [Nvidia AI chips now use 6–9% of global EUV capacity](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

An Epoch AI data insight estimates that Nvidia's AI chips now consume 6–9% of global EUV lithography capacity, a sharp jump from roughly 1% in 2023. The figure quantifies how quickly AI accelerators have become a major draw on the world's most constrained semiconductor manufacturing resource. EUV scanners are the single tightest bottleneck in producing leading-edge logic and memory, and all of them come from one supplier, ASML, so a low-single-digit share shift already represents a large absolute claim on future capacity. The trend signals that AI hardware demand is increasingly shaping semiconductor supply chains and could crowd out other products competing for the same lithography tool time. The figures are estimates of the share of global EUV tool time absorbed by Nvidia's accelerators, which are fabricated on TSMC's leading-edge nodes and packaged with HBM stacks. Because EUV capacity is added slowly and machines are allocated years in advance, percentage-point growth in AI usage translates into disproportionate pressure on capacity planning for everything else.

hackernews · acossta · Dec 27, 13:29 · [Discussion](https://news.ycombinator.com/item?id=51073598)

**Background**: EUV (extreme ultraviolet) lithography uses 13.5 nm wavelength light to print extremely fine circuit patterns on silicon wafers, and it is the key enabling technology for the most advanced chips. ASML of the Netherlands is the only company in the world that manufactures EUV lithography machines at scale, making it a critical single point in the global chip supply chain. HBM, or high-bandwidth memory, is a stacked DRAM technology used almost exclusively alongside AI accelerators in data centers.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/EUV_lithography">EUV lithography - Wikipedia</a></li>
<li><a href="https://research.ibm.com/blog/what-is-euv-lithography">What is EUV lithography? - IBM Research</a></li>

</ul>
</details>

**Discussion**: Commenters expressed unease at the concentration of the supply chain, noting that a single Dutch company controls EUV and that roughly half of EUV capacity reportedly goes to HBM used almost solely by AI data centers. Several argued that this capital-intensive wave breaks the usual startup model of innovating on commodity hardware, producing a far more asymmetrical playing field; others speculated about China eventually mastering the technology and about a distant future where computation is limited by energy and heat rather than silicon.

**Tags**: `#AI hardware`, `#semiconductor supply chain`, `#EUV lithography`, `#HBM`, `#Nvidia`

---

<a id="item-9"></a>
## [Seoul National University professor alleges research idea leak, quits Claude](https://www.yna.co.kr/view/AKR20261224165100017) ⭐️ 7.0/10

Martin Steinegger, a computational biologist and professor at Seoul National University, announced he is discontinuing use of Anthropic's Claude after saying unpublished research ideas he had entered into the model appeared in an email from an Anthropic employee. He described an "obvious overlap" between the ideas discussed in Claude and the email's contents, while acknowledging he cannot prove a causal link, and separately criticized the model's safety guardrails for repeatedly obstructing legitimate computational biology work. The allegation is circumstantial and unproven, but it comes from a high-profile scientist, making it a notable test of trust in how AI vendors handle sensitive user inputs and unpublished research. It also amplifies a broader rift between frontier AI labs and academic researchers who say biosecurity guardrails are now catching legitimate work, not just misuse. Steinegger is explicit that the overlap between his Claude conversations and the Anthropic email is suggestive rather than conclusive, leaving the actual leak mechanism — whether a human read the data, or it surfaced through review or support processes — unexplained. His second complaint targets a mechanism Anthropic has itself acknowledged: biology-related prompts can trigger "fallbacks" to a less capable model, which Anthropic said in 2026 it was adjusting to reduce false positives.

telegram · zaihuapd · Dec 27, 08:45

**Background**: Martin Steinegger is a well-known computational biologist, best known as a developer of widely used protein-sequence search and structure-prediction tooling such as MMseqs2 and ColabFold. Claude is Anthropic's family of AI assistants, which Anthropic has fitted with stricter biology safeguards out of concern that such capabilities could be misused, for instance for bioweapons-related work. Anthropic has said it is working to make those safeguards more nuanced and to cut down on false positives, but scientists have publicly complained that the restrictions block legitimate research on biology, encryption, and even mathematics.

<details><summary>References</summary>
<ul>
<li><a href="https://www.scientificamerican.com/article/why-scientists-are-pushing-back-against-anthropics-claude-ai-restrictions/">Why scientists are pushing back against Anthropic’s Claude AI ...</a></li>
<li><a href="https://www.anthropic.com/news/improving-fable-5-s-biology-safeguards">Improving Fable 5's biology safeguards - Anthropic</a></li>

</ul>
</details>

**Tags**: `#AI privacy`, `#Anthropic Claude`, `#biosecurity guardrails`, `#research ethics`, `#trust and data governance`

---

<a id="item-10"></a>
## [South Korea's Free 'AI for All' Service Launches December 15, Built by Three Major Consortiums](https://t.me/zaihuapd/46039) ⭐️ 7.0/10

South Korea's Ministry of Science and ICT announced that the national AI accessibility program 'AI for All' (모두의 AI) will launch on December 15, offering free, unlimited access to all citizens. The service runs on a domestic large language model that the ministry claims reaches 90% of the overall performance of mainstream overseas paid AI services. It is one of the first government-backed, nationwide free AI services at this scale, giving every citizen unlimited access regardless of ability to pay. It also serves as a test case for sovereign-AI strategy, showing how a country can route public demand toward domestic models built by local telecom and platform companies instead of foreign providers. The service is built by SK Telecom, KT, and Kakao across 46 assigned tasks, with SK Telecom providing app-free voice and SMS access aimed at older users, Kakao integrating it into KakaoTalk, and KT linking it to Daum portal search, price comparison, e-commerce, and real-estate services. The announcement did not disclose the model architecture, benchmark details, or the serving costs behind the unlimited free access.

telegram · zaihuapd · Dec 27, 12:55

**Background**: In recent years several countries have pushed 'sovereign AI' initiatives to build or host AI models domestically, motivated by data-control, cost, and supply-chain concerns. South Korea has strong local players — SK Telecom operates its own A.X line of LLMs, KT and Kakao both run large AI research efforts — and a highly connected, smartphone-saturated population. Combining these into a single government-branded service is unusual: most such programs fund model development or research rather than delivering a consumer-facing product directly to every citizen.

**Tags**: `#AI policy`, `#South Korea`, `#LLM`, `#sovereign AI`, `#AI accessibility`

---

<a id="item-11"></a>
## [Cryptographers urge Anthropic and OpenAI to open models for vulnerability research](https://t.me/zaihuapd/46041) ⭐️ 7.0/10

On December 11, a group of cryptography researchers published a joint letter (hosted at cryptography-letter.ai) calling on Anthropic and OpenAI to adjust their policies and give the cryptography community access to frontier models for finding weaknesses in cryptographic algorithms, with safeguards against misuse. The signatories argue that because attackers can simply turn to other models to hunt for the same flaws, restricting defenders only tilts the advantage toward attackers. The letter turns a technical question about model access into a public policy debate over who gets to use frontier AI for security work: if the leading labs restrict defensive researchers while the underlying capability diffuses to other models and providers, the net effect may be weaker rather than stronger security. Its outcome could shape access terms for academic cryptography, vulnerability research and coordinated disclosure practices across the AI industry. The researchers frame their request as conditional — access accompanied by anti-abuse safeguards rather than unrestricted release — and their central argument is asymmetric diffusion of capability rather than a claim about model safety. The statement follows Anthropic and OpenAI's own disclosure that, while testing unreleased models, their researchers separately found weaknesses in some of the cryptography that protects the internet.

telegram · zaihuapd · Dec 27, 16:20

**Background**: Anthropic and OpenAI said in a joint statement in early December that their researchers, working separately with unreleased models, had found weaknesses in some widely used cryptography, and Anthropic has published research showing a model finding improved attacks on HAWK, a digital signature scheme designed for a post-quantum world. Because such results raise dual-use concerns, the labs have placed limits on how their models can be used for cryptographic analysis. Cryptography researchers counter that defensive work — auditing algorithms, testing standards and checking implementations — is precisely what needs the strongest models, and that determined attackers face no comparable access restriction.

<details><summary>References</summary>
<ul>
<li><a href="https://casrai.org/news/anthropic-openai-ai-models-cryptography-weaknesses-joint-statement-2026">Anthropic, OpenAI AI Models Find Crypto Flaws — CASRAI</a></li>
<li><a href="https://postquantum.com/security-pqc/anthropic-openai-cryptography-weaknesses/">Anthropic and OpenAI Disclose Cryptographic Weaknesses</a></li>
<li><a href="https://www.anthropic.com/research/discovering-cryptographic-weaknesses">Discovering cryptographic weaknesses with Claude \ Anthropic</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#cryptography`, `#security research`, `#open access`, `#policy`

---