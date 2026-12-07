---
layout: default
title: "Horizon Summary: 2026-12-07 (EN)"
date: 2026-12-07
lang: en
---

> From 31 items, 14 important content pieces were selected

---

1. [Anonymous Lean Proof Claims to Resolve Singularities](#item-1) ⭐️ 9.0/10
2. [Tencent's Hy4 and HyProver solve 65 of 140 open math problems](#item-2) ⭐️ 8.0/10
3. [NSA Weighs Restrictions on AI-Powered Cryptography Research](#item-3) ⭐️ 8.0/10
4. [Blog argues local open-weight models are "good enough" now, sparking debate](#item-4) ⭐️ 8.0/10
5. [China's Tianwen-2 Completes First Sample Collection on Asteroid 2016 HO3](#item-5) ⭐️ 8.0/10
6. [Google DeepMind open-sources Formal Papers: Lean 4 formalizations of ~28,000 papers](#item-6) ⭐️ 8.0/10
7. [LLM UI Smells: Gist Cataloging AI's Generic Design Tells Goes Viral](#item-7) ⭐️ 7.0/10
8. [Lutnick Accused of Interfering in Nvidia Probes; Deputies Went to FBI](#item-8) ⭐️ 7.0/10
9. [ecdlp.live: An Interactive Site for Gauging How Fast Elliptic Curves Break](#item-9) ⭐️ 7.0/10
10. [Datasette Apps lets you build sandboxed HTML+JS apps inside Datasette](#item-10) ⭐️ 7.0/10
11. [China's cyber police: over 60% of filed AI model services have training-data compliance problems](#item-11) ⭐️ 7.0/10
12. [MiniMax M4: 2.74T-Parameter Native Multimodal MoE With 1M-Token Context](#item-12) ⭐️ 7.0/10
13. [Nasdaq Officially Launches 23-Hour, 5-Day Trading](#item-13) ⭐️ 7.0/10
14. [Dario Amodei Rules Out Unilateral AI Pause, Open to Verifiable Global Deal With China](#item-14) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [Anonymous Lean Proof Claims to Resolve Singularities](https://www.math.ias.edu/~bhatt/resolutions/index.html) ⭐️ 9.0/10

An anonymous webpage hosted on the personal site of algebraic geometer Bhargav Bhatt presents a Lean formalization purporting to resolve the long-open problem of resolution of singularities in algebraic geometry. The file has no named author, no accompanying paper, and no peer review, leaving the community to judge both its validity and its provenance. If the proof holds up, it would settle a central open problem in algebraic geometry that has resisted general solution for roughly 60 years, and do so in a machine-checked form. It would also mark a striking case of a major research result arriving as an anonymous, fully formalized artifact — potentially a paradigm shift for how mathematical results are produced and verified. The claim is presented as a Lean formalization rather than a conventional paper, so verification depends on compiling and auditing the code against Mathlib. Crucial open questions include whether the formalization proves the full statement (including the positive-characteristic case, which remains open in general) or only a characteristic-zero version, and whether its assumptions contain any axioms or unproven dependencies.

hackernews · fireflysentinel · Dec 7, 01:58 · [Discussion](https://news.ycombinator.com/item?id=50790089)

**Background**: In algebraic geometry, an algebraic variety is the solution set of polynomial equations, and it can have singular points where the geometry degenerates. A resolution of singularities is a well-behaved (proper and birational) map from a smooth variety onto the singular one that replaces bad points with nicer geometric data without changing the variety up to birational equivalence; it is usually built from sequences of blow-ups. Heisuke Hironaka won a Fields Medal in 1970 for proving resolution in characteristic zero, while the positive-characteristic case remains open in general. Lean is an open-source proof assistant and dependent type theory language, developed since 2013 with support from the Lean FRO, in which proofs are written as code that the kernel checks mechanically.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lean_theorem_prover">Lean theorem prover</a></li>
<li><a href="https://en.wikipedia.org/wiki/Resolution_of_singularities">Resolution of singularities - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters are intrigued but cautious: one notes that Hironaka won a Fields Medal for only a restricted case and the general problem has stayed open for 60 years, underscoring the stakes. The most provocative thread asks who would fund what may be millions of dollars of inference cost to drop an anonymous result into someone's lap, framing the outsourced-anonymous-proof angle as potentially the bigger story; others link to the Lean Zulip discussion, a related formalization post at resolution.org, and a live Lean compilation server for inspection.

**Tags**: `#algebraic-geometry`, `#lean-prover`, `#formal-verification`, `#mathematics`, `#ai-assisted-proofs`

---

<a id="item-2"></a>
## [Tencent's Hy4 and HyProver solve 65 of 140 open math problems](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

Tencent researchers released Hy4 and HyProver, an open-source LLM system for mathematics, which together solved 65 of 140 open benchmark problems. Of those, 52 were solved by the standalone Hy4 model (800B total parameters, 50B active) and 13 more were cracked once Hy4 was paired with HyProver, a multi-agent theorem-proving system that works in Lean. The result suggests that compact open-weight models paired with a verification-driven prover harness can produce genuinely new mathematical findings rather than only textbook answers, narrowing the gap with far larger proprietary systems. It also gives the open-source community a concrete, reproducible target for research-level math and Lean formalization work. The 65 figure refers only to problems solved out of the 140-problem open benchmark, and the team's own model card notes a remaining gap to top proprietary models on challenging internal benchmarks for research-level mathematics and long-horizon coding. The gains depend heavily on the Lean feedback loop, where candidate proofs are compiled and iteratively repaired until they type-check, so the compute and token budget available to the harness is a major factor.

hackernews · iamjs · Dec 6, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50784883)

**Background**: Lean is an open-source proof assistant and functional programming language based on dependent type theory, widely used to formalize mathematics — the ongoing Fermat's Last Theorem project is one prominent example. Because Lean mechanically checks every proof step, an LLM can draft a proof, compile it, read the compiler's error messages, and retry, turning theorem proving into a search problem with an automatic correctness signal. Systems like HyProver wrap this loop in multiple cooperating agents, which is why the same base model can solve more problems with the prover than alone.

<details><summary>References</summary>
<ul>
<li><a href="https://hy.tencent.ai/research/hy4">Tencent Hy</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>
<li><a href="https://leanprover.github.io/theorem_proving_in_lean4/">Theorem Proving in Lean 4</a></li>

</ul>
</details>

**Discussion**: Commenters were impressed that a model scoring only 35 on the Artificial Analysis Intelligence Index, and compared against systems roughly triple its size, still found new results, with some betting that recent local Qwen models plus good harnesses could do similar work. Others clarified the 52+13 breakdown of the 65 figure, while one commenter reported independent Lean formalization benchmarking where Hy4-Flash reached 32% on a 74-question AutoFormBench subset — respectable but far behind Astra 6.2's 74%. A recurring counterargument was that Lean's trial-and-error loop makes this largely a matter of tokens and money, with Lean itself rather than the models being the real star, and skeptics doubted open models can genuinely attack open math problems.

**Tags**: `#LLM`, `#mathematics`, `#Lean theorem proving`, `#open-source models`, `#benchmarks`

---

<a id="item-3"></a>
## [NSA Weighs Restrictions on AI-Powered Cryptography Research](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 8.0/10

Reuters reported that the NSA is considering restricting AI-assisted cryptography and cryptanalysis work, potentially requiring researchers to hold security clearances and giving the agency priority access to any major AI-driven code-breaking discoveries. Google, OpenAI and Anthropic have reportedly paused such research at the NSA's request, which OpenAI and Anthropic warned on Saturday would not stop adversaries from achieving similar results. The move could set the tightest U.S. controls on cryptographic research since the 1990s export battles, extending government oversight from the export of encryption products to the conduct of frontier AI research itself. If widely deployed schemes turn out to be weaker than assumed, the implications would reach every bank, browser, and messaging app relying on today's public-key cryptography. The reported options include security-clearance requirements for researchers and pre-publication government review of breakthroughs, a mechanism that critics say would be hard to justify legally for domestic research. No formal rule has been announced, and it remains unclear how such restrictions would apply to work done inside private AI labs rather than in federally funded settings.

hackernews · m-hodges · Dec 6, 20:29 · [Discussion](https://news.ycombinator.com/item?id=50787397)

**Background**: Cryptography research has long been treated as a national-security domain: the U.S. classified work on code-breaking, fought 1990s 'crypto wars' over exporting strong encryption, and now watches the rise of AI models that can assist with mathematical discovery. Many experts expect future quantum computers to break widely used public-key schemes such as RSA and elliptic-curve cryptography, which is why NIST has been standardizing post-quantum cryptography algorithms designed to resist both classical and quantum attacks. The concern raised here is different but related: that large language models and other AI systems could accelerate classical cryptanalysis well before quantum machines arrive.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography - Wikipedia</a></li>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC</a></li>

</ul>
</details>

**Discussion**: Commenters were largely skeptical: several read the move as a sign the NSA believes major classical weaknesses exist in popular schemes (perhaps already discovered years ago), while others compared it to 1990s encryption bans and questioned what legal authority the agency has to restrict domestic research. Some worried the episode signals government pressure toward nationalizing or steering frontier AI labs, and a few argued the U.S. is overreaching as its global influence declines.

**Tags**: `#cryptography`, `#AI policy`, `#NSA`, `#security regulation`, `#post-quantum`

---

<a id="item-4"></a>
## [Blog argues local open-weight models are "good enough" now, sparking debate](https://www.potluria.com/blog/local-models-are-good-enough-now) ⭐️ 8.0/10

A blog post on potluria.com titled "Local models are good enough now" argues that open-weight models such as Qwen3.8-27B are now sufficient for many real workloads, to the point that the author dropped a paid Claude subscription a few months earlier. The post reached the front page of Hacker News, drawing 554 points and 437 comments. The local-versus-hosted tradeoff directly affects AI/ML practitioners choosing where to run inference, and the arguments here hinge on data privacy, cost and resilience rather than raw benchmark leadership. Because the claim is that a mid-sized open-weight model is "good enough," it could shift teams that currently default to hosted frontier APIs toward self-hosting. Commenters pushed back hard on how generalizable the author's experience is: one noted that Qwen3.8-27B is impressive for its size but, in their experience, only trades blows with Haiku on average, and warned readers that this person's experience "is not normal." Others pointed out the recycling of the genre, noting a near-identical post six months earlier that cited Gemma 4 26B A4B as the turning point, and compared ECI scores of these models against Opus 4.5.

hackernews · potluri · Dec 6, 12:32 · [Discussion](https://news.ycombinator.com/item?id=50783316)

**Background**: Open-weight models are released with downloadable parameters that anyone can run and fine-tune, which is not the same as open source: the training data and full training code are often not published, even though the weights themselves are. Running such a model "locally" means hosting it on your own GPUs or workstation rather than calling a vendor's API, which buys privacy and independence from rate limits or price changes but requires capital outlay and operational effort. Judging whether a model is "good enough" therefore depends less on generic leaderboards than on task-specific evaluations — a private benchmark or integration test that mirrors your actual workload. ECI (Epoch Capabilities Index) is a composite capability score used to compare models on a common scale.

<details><summary>References</summary>
<ul>
<li><a href="https://www.promptquorum.com/local-llms/open-weight-vs-open-source-ai-models">Open Weight vs Open Source AI Models 2026: Key Differences</a></li>
<li><a href="https://llm-bench.io/">Local LLM Performance Benchmarks | llm-bench.io</a></li>

</ul>
</details>

**Discussion**: The discussion was substantive and largely skeptical. Commenters argued that "good enough" must be defined per task through your own benchmark or eval harness, stressed that the real drivers are privacy, cost and resilience, and noted that local economics still don't pencil out while hardware prices are overheated and cloud inference keeps getting cheaper — except for those whose work genuinely requires privacy.

**Tags**: `#local-llms`, `#open-weight-models`, `#model-evaluation`, `#ai-infrastructure`, `#hackernews-discussion`

---

<a id="item-5"></a>
## [China's Tianwen-2 Completes First Sample Collection on Asteroid 2016 HO3](https://www.globaltimes.cn/page/202612/1375665.shtml) ⭐️ 8.0/10

On Saturday, December 5, 2026, China's Tianwen-2 probe successfully collected a sample from asteroid 2016 HO3, with the China National Space Administration confirming the sample was acquired. The spacecraft autonomously aligned itself over the sampling zone from 30 meters above the surface, descended vertically, touched down at 11:59, and lifted off again after sampling. This makes China the third country after Japan and the United States to bring back material from an asteroid, and 2016 HO3 is the smallest body ever sampled, which pushes autonomous close-proximity navigation to new limits. The returned material could shed light on near-Earth asteroid composition and on the origin of Earth's quasi-satellites. Sampling was conducted fully autonomously from just 30 meters above a body only a few tens of meters across, leaving very little margin for error, and the mission is not finished: Tianwen-2 will continue sampling and science work before departing the asteroid around April 2027 for its Earth return. Since rendezvousing with 2016 HO3 on July 1, 2026, the probe has already gathered high-resolution imagery, spectral data, and thermal radiation measurements.

telegram · zaihuapd · Dec 6, 07:39

**Background**: Asteroid 2016 HO3, internationally designated 469219 and named Kamoʻoalewa, was discovered on April 27, 2016 by the Pan-STARRS 1 survey telescope on Haleakalā in Hawaii. It is a very small near-Earth asteroid, roughly a few tens of meters in diameter, that orbits the Sun on a path nearly identical to Earth's and acts as a quasi-satellite of our planet, staying companionably close over decades; it also rotates very rapidly, completing a spin in about 28 minutes. Because such bodies are so small and their gravity is negligible, sampling requires touch-and-go maneuvers guided by autonomous optical navigation rather than orbiting or anchoring, the same approach pioneered by Japan's Hayabusa2 and NASA's OSIRIS-REx.

<details><summary>References</summary>
<ul>
<li><a href="https://earthsky.org/space/asteroid-sample-china-2016-ho3-kamooalewa/">China collects asteroid sample from 2016 HO3 Kamo’oalewa</a></li>
<li><a href="https://theskylive.com/2016ho3-info">Asteroid 2016 HO3: Complete Information & Live Data | TheSkyLive2016-07-01-2016_HO3 - NASAChina collects asteroid sample from 2016 HO3 Kamo’oalewa2016 HO3（An asteroid discovered by the Pan-STARRS 1 telescope .....Asteroid 2016 HO3 Orbit - 3D Solar System Viewer | TheSkyLiveAsteroid Kamo`oalewa | Space Reference</a></li>

</ul>
</details>

**Tags**: `#space-exploration`, `#asteroid-sampling`, `#tianwen-2`, `#robotics`, `#science-news`

---

<a id="item-6"></a>
## [Google DeepMind open-sources Formal Papers: Lean 4 formalizations of ~28,000 papers](https://github.com/google-deepmind/formal-papers) ⭐️ 8.0/10

Google DeepMind has open-sourced Formal Papers on GitHub, a collection of 43 repositories containing AI-generated, Lean 4 kernel-checked formalizations of nearly 28,000 mathematics and computer science papers. In the initial release, 1,109 papers are flagged as having a key conclusion potentially disproven, meaning the formal proof shows the negation of a headline result. This is one of the largest known applications of machine-checked formal verification to real research literature, turning proof assistants from a niche tool into a potential large-scale auditing mechanism for published mathematics. If the flagged cases hold up, it suggests AI-driven formalization could become a routine way to catch errors in papers at a scale human reviewers cannot match. DeepMind cautions that it expects many of the 1,109 flagged papers to contain errors on its own side, since the automatically generated theorem statements may not faithfully capture the original paper's claims — the kernel only guarantees that the proof matches the stated theorem, not that the statement matches the paper. The dataset is distributed across 43 repositories and is described as an initial release, so coverage and statement fidelity should be treated as provisional.

telegram · zaihuapd · Dec 7, 00:19

**Background**: Lean 4 is an interactive theorem prover and programming language in which mathematical statements are written as precise formal propositions and proofs are checked by a small trusted kernel, so a verified proof cannot contain a logical gap. 'Formalization' means translating an informal paper proof into such code, historically a slow, expert-intensive task done by hand — Mathlib, Lean's main mathematics library, has taken years to build. Large language models are now being used to draft these formalizations automatically, which makes it possible to process thousands of papers but also introduces a new failure mode: the formal statement may drift from what the authors actually claimed.

**Tags**: `#formal verification`, `#Lean 4`, `#DeepMind`, `#AI for math`, `#open source`

---

<a id="item-7"></a>
## [LLM UI Smells: Gist Cataloging AI's Generic Design Tells Goes Viral](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) ⭐️ 7.0/10

A short GitHub gist titled "LLM UI Smells" catalogs the recurring anti-patterns that LLMs produce when asked to build user interfaces, and offers practical rules for avoiding them. Although intended only as a private checklist to paste at a coding agent, it reached the front page of Hacker News, drawing roughly 870 points and 294 comments. As more production code is written or scaffolded by AI agents, the default look of software risks converging on the same over-decorated, generic aesthetic, so a lint-style reference gives teams and agents a concrete way to enforce restraint. The discussion also touches a wider question about what UI/UX is actually for, and whether humans at large companies are drifting in the same direction. The document is deliberately brief and pragmatic rather than a formal article, framed as a set of smells and rules an agent can be pointed at after it has produced a sloppy interface. The author later clarified in the comments that the piece was never submitted to Hacker News, was not written for a broad audience, and that its all-caps quote was simply a recollection of what a film-school professor would say.

hackernews · supermatt · Dec 6, 13:36 · [Discussion](https://news.ycombinator.com/item?id=50783703)

**Background**: In software engineering, a "code smell" is a surface-level pattern that suggests a deeper problem without being a bug in itself; the gist applies this idea to interface design, calling out tells such as gratuitous gradients, excessive cards, and decorative flourishes that serve no functional purpose. "Slop" is the informal term for low-effort, mass-produced AI output, and "UI/UX" covers the visual layout of an interface plus the overall experience of using it. The core principle the gist invokes is that visual flourish and layout should exist to orient the user, communicate state, and reduce cognitive friction rather than to decorate.

<details><summary>References</summary>
<ul>
<li><a href="https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb">LLM UI Smells · GitHub</a></li>
<li><a href="https://emergent.sh/news/llm-ui-smells-how-avoid-ai-generated-design">LLM UI Smells: How to Avoid AI-Generated Design Tells</a></li>
<li><a href="https://tamiz.pro/insights/llm-ui-smells-anti-patterns-refactoring">LLM UI Smells: The Anti-Patterns Every Developer Is Shipping ...</a></li>

</ul>
</details>

**Discussion**: Commenters largely agreed the problem is real but debated its causes: one argued that prompting an agent for "good and professional" output yields the most average result — the centroid of the embedding cluster — and that the designer's job is to push toward the edges through iteration, while another noted that Apple has been drifting toward similar over-decoration under human direction. The author himself expressed embarrassment at the attention, stressing it was only ever a quick gist for an agent, and one commenter pushed back on the gist's camera-panning analogy, pointing out that panning away from a moving subject can be purposeful and expository.

**Tags**: `#llm`, `#ui-design`, `#ux`, `#ai-generated-code`, `#design-principles`

---

<a id="item-8"></a>
## [Lutnick Accused of Interfering in Nvidia Probes; Deputies Went to FBI](https://newrepublic.com/post/218584/lutnick-intefered-nvidia-probes-deputies-fbi) ⭐️ 7.0/10

Commerce Secretary Howard Lutnick allegedly intervened repeatedly in federal investigations involving Nvidia, to the point that his own deputies reported the conduct to the FBI. According to the report, the interference was not a one-off: the probes in question reportedly numbered "50 or 60 investigations" in total. The Commerce Department is the agency that writes and enforces US export controls on advanced AI chips, so allegations of political meddling in its Nvidia-related cases raise direct questions about whether semiconductor policy is being shaped by politics rather than national-security analysis. If substantiated, an FBI referral against a sitting cabinet secretary would be an extraordinary governance story with implications for how AI hardware export rules are applied to Nvidia and its customers. The reporting provides no confirmed specifics on which cases were allegedly influenced or what the outcome was, and the allegations remain unproven; the detail that roughly 50 to 60 investigations were involved suggests a pattern rather than an isolated incident. Community commenters also raised a potential conflict-of-interest angle, noting Lutnick previously chaired Cantor Fitzgerald, which reportedly disclosed about 3.5 million Nvidia shares in 2025, and that his son Brandon Lutnick now holds the chairman role.

hackernews · cdrnsf · Dec 6, 20:21 · [Discussion](https://news.ycombinator.com/item?id=50787332)

**Background**: The US Commerce Department, through its Bureau of Industry and Security, administers export controls that determine which advanced semiconductors — including Nvidia's high-end AI accelerators — can be sold to which countries, with China being the central focus. Nvidia has repeatedly been at the center of these rules and of investigations into whether its chips reached restricted buyers via third countries. In this context, a cabinet secretary's alleged intervention in such investigations touches on the integrity of the export-control process itself, which is why a referral to the FBI is treated as a serious escalation.

**Discussion**: Commenters focused on the scale of the alleged interference, with one highlighting that "50 or 60 investigations" implies a pattern and flagging Lutnick's former chairmanship of Cantor Fitzgerald — and his son's current chairmanship — as a conflict-of-interest concern. Others were skeptical of the underlying premise of the chip restrictions, arguing that China's open models remain far behind US capabilities and questioning whether technology transfer was a tacit way for Washington and Beijing to manage strategic competition.

**Tags**: `#nvidia`, `#ai-chips`, `#export-controls`, `#policy`, `#corruption`

---

<a id="item-9"></a>
## [ecdlp.live: An Interactive Site for Gauging How Fast Elliptic Curves Break](https://ecdlp.live/) ⭐️ 7.0/10

A new interactive website, ecdlp.live, lets visitors explore how quickly the elliptic-curve discrete logarithm problem (ECDLP) can actually be solved, apparently by walking through a gradient of effort and cost across a series of deliberately weakened "model" curves rather than a production curve. The page drew a substantive Hacker News thread focused on attack cost models, model curves, and the real-world security of deployed curves such as BN254. Concrete, cost-annotated demonstrations of ECDLP attacks make abstract "bits of security" numbers tangible, which matters as zkSNARK systems and blockchains lean on pairing-friendly curves whose security margins are thinner than those of standard NIST curves. Better public intuition about attack cost directly informs curve selection, key-size policy, and migration decisions across the ecosystem. Commenters stress that the site works on toy or model curves because a demonstrated break of a real 256-bit curve like P-256 (roughly 128-bit security) remains economically out of reach — one estimate put a demonstrated exploit against an 80-bit-security target at an eight-figure cost, or seven figures with AI assistance. A reader also flagged a typography issue where the kerning makes "2^126" read like "2^1 26", a real annoyance on a page whose whole point is numeric precision.

hackernews · grittygrease · Dec 6, 17:44 · [Discussion](https://news.ycombinator.com/item?id=50785772)

**Background**: Elliptic-curve cryptography derives its security from the elliptic-curve discrete logarithm problem: given points P and Q = kP on a curve, recovering the secret scalar k is believed to be hard. The best known general attacks, such as Pollard's rho, take roughly the square root of the curve's order, so a 256-bit curve yields about 128 bits of security — halving the bit count halves the security level. Standards bodies such as NIST list recommended curves and security levels, while projects like SafeCurves catalog criteria for choosing curves that resist known implementation and structural pitfalls; pairing-friendly curves used in zero-knowledge proofs, such as BN254, are a frequent source of debate because their parameters trade security margin for efficient proving.

<details><summary>References</summary>
<ul>
<li><a href="https://csrc.nist.gov/Projects/Elliptic-Curve-Cryptography">Elliptic Curve Cryptography | CSRC</a></li>
<li><a href="https://safecurves.cr.yp.to/">SafeCurves: Introduction</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread was technically engaged and mostly appreciative, with one commenter guessing that the author (identified as Nick Sullivan) expects a site where Python code visibly breaks a toy curve with a new attack to become valuable soon. Others offered lighter critiques — disappointment that the title didn't promise a hand-calculator exercise, and irritation at the bad kerning — while a more serious thread noted that BN254 is deployed in production at a work factor around 2^100 and that the Ethereum Foundation has since warned it is not safe. A final commenter raised a thought experiment about why Satoshi's roughly 80-bit-security 1024-bit DSA PGP key has never been cracked, imagining a well-funded firm shorting markets after signing a message with it.

**Tags**: `#elliptic curve cryptography`, `#ECDLP`, `#security`, `#cryptanalysis`, `#Hacker News`

---

<a id="item-10"></a>
## [Datasette Apps lets you build sandboxed HTML+JS apps inside Datasette](https://simonwillison.net/2026/Dec/6/datasette-apps/) ⭐️ 7.0/10

Simon Willison published Day 6 of the Datasette Advent series: a video demo of Datasette Apps, a new plugin that lets users build self-contained HTML+JavaScript applications that live inside Datasette and run in a sandbox with controlled query access to attached databases. In the demo he builds a custom dashboard app over iNaturalist pelican sightings data. It offers a lightweight middle ground between static dashboards and full separate web apps: you get a custom front end without leaving Datasette's data and permissions model. For the Datasette ecosystem this opens a path for publishing small, shareable data apps alongside datasets, which matters for journalists, researchers and data-curious tinkerers. Each app is a single file containing HTML, JavaScript and CSS, and the sandbox restricts both the data it can query and the external sites it may talk to; reads are done via JavaScript-issued read-only SQL, while writes require configuring the app with stored queries. The announcement is a short demo video pointing at the datasette-apps README rather than a deep technical writeup.

rss · Simon Willison · Dec 6, 21:40

**Background**: Datasette is Simon Willison's open-source tool for exploring and publishing SQLite databases as a web interface, with a plugin system for extending it. Datasette Apps is itself a plugin: instead of writing a separate web application and wiring up an API, you drop one HTML file into Datasette and it runs there under a sandbox that limits database access and outbound network calls. This keeps custom visualizations close to the underlying data while containing the security risk of running arbitrary user-supplied JavaScript.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Dec/6/datasette-apps/">Datasette Apps - build custom HTML+JS apps against your data ...</a></li>
<li><a href="https://simonwillison.net/2026/Jun/18/datasette-apps/">Datasette Apps: Host custom HTML applications inside Datasette</a></li>
<li><a href="https://datasette.io/blog/2026/datasette-apps/">Host applications inside Datasette with Datasette Apps</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#web-apps`, `#sandboxing`, `#open-source`, `#data-tools`

---

<a id="item-11"></a>
## [China's cyber police: over 60% of filed AI model services have training-data compliance problems](https://mp.weixin.qq.com/s/fdZUBgsiKn0VWarOst-XnA) ⭐️ 7.0/10

China's Ministry of Public Security Cybersecurity Bureau (公安部网安局) said that in its 2026 round of supervision and inspection of registered AI large models and services, more than 60% of the enterprises inspected had problems in training-data sourcing, labeling, and usage, and that over 200 AI services had failed to implement the mandatory Multi-Level Protection Scheme (等保). The notice makes clear that filing a base model does not grant downstream developers a compliance exemption: anyone offering a public-facing AI application must independently complete registration and security assessment, which raises the compliance bar and potential enforcement risk for the many companies building applications on top of already-filed models. Authorities said shortcomings were widespread across information security, network security, and data security, and that most operators still concentrate their defenses on "making the model say fewer wrong things" rather than on verifiable control capabilities; the notice did not disclose penalties, the number of models inspected, or a list of affected companies.

telegram · zaihuapd · Dec 6, 08:43

**Background**: China's Multi-Level Protection Scheme (等保, or MLPS) 2.0 has been in force since December 1, 2019, and extends the country's baseline cybersecurity obligations from traditional IT systems to cloud computing, big data, IoT, and other new scenarios. Separately, generative AI services are subject to a filing regime under the Interim Measures for the Administration of Generative AI Services, and the AI compliance landscape distinguishes between filing a self-developed model and registering an application that calls someone else's model — the distinction this notice is emphasizing. Practical compliance guides estimate these filing and registration processes take roughly two to three months, with unregistered launches exposed to fines, product takedowns, and suspension of operations.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ithome.com/1/037/692.htm">公安部网安局通报 2026 年 AI 大模型监督检查情况：超六成企业训练数...</a></li>
<li><a href="https://zhuanlan.zhihu.com/p/2072642978825368197">一文说清算法备案、大模型备案和大模型登记（2026最新合规指南）</a></li>
<li><a href="https://cloud.tencent.com/developer/article/2514261">什么是等保2.0？定义、等级划分、基本要求和未来趋势</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#large models`, `#data compliance`, `#cybersecurity`, `#China policy`

---

<a id="item-12"></a>
## [MiniMax M4: 2.74T-Parameter Native Multimodal MoE With 1M-Token Context](https://t.me/zaihuapd/45601) ⭐️ 7.0/10

On December 3, MiniMax published a technical report introducing M4, a natively multimodal Mixture-of-Experts model with 2.74 trillion total parameters, 66 billion parameters activated per token, and a 1-million-token context window. MiniMax claims the model leads open models on long-horizon coding and agentic tasks, and says it delivers 1,589 tokens-per-second decoding throughput on a single Huawei Ascend 950DT chip at 100 tps per user. M4 pushes the parameter and context frontier for Chinese open models, and its benchmark claims are framed against smaller open models running on NVIDIA GB300, positioning domestic Ascend hardware as a credible inference alternative. If those throughput numbers hold up in independent testing, it strengthens the case for Chinese labs building frontier-scale multimodal models on domestic silicon rather than NVIDIA GPUs. The model weights have not been released, so all performance claims currently rest on MiniMax's own report and cannot be independently verified, and the source is a short Telegram summary rather than the full technical report. The Ascend 950DT is the high-bandwidth variant of Huawei's fourth-generation Ascend chip with a 144GB HiZQ 2.0 HBM memory system, which helps explain the single-chip decode throughput claim.

telegram · zaihuapd · Dec 6, 12:31

**Background**: Mixture-of-Experts (MoE) models split their parameters into many specialized sub-networks and route each token through only a few of them, so a model can have a huge total parameter count while activating a much smaller slice per token — hence M4's 2.74 trillion total versus 66 billion active. Context window refers to how much text (and, for multimodal models, other input) the model can consider at once; a 1-million-token window enables whole-codebase or long-document reasoning. Huawei's Ascend 950DT is the high-bandwidth member of the fourth-generation Ascend family and is reported to arrive on Huawei Cloud in 2026, while NVIDIA's GB300 is the Blackwell Ultra generation GPU used in rack-scale GB300 NVL72 systems, making the two the natural comparison points for Chinese inference hardware.

<details><summary>References</summary>
<ul>
<li><a href="https://mirrorfrog.com/en/docs/cards/huawei/ascend-950dt/">Huawei Ascend 950DT | AI 算力卡百科 | 252 款 AI 芯片规格对比</a></li>
<li><a href="https://flopper.io/gpu/huawei-ascend-950dt">Huawei Ascend 950DT Specs: FP4, FP8, 144 GB | Flopper.io</a></li>
<li><a href="https://grokipedia.com/page/NVIDIA_GB300">NVIDIA GB300</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#multimodal`, `#MoE`, `#context-window`, `#MiniMax`

---

<a id="item-13"></a>
## [Nasdaq Officially Launches 23-Hour, 5-Day Trading](https://www.nasdaq.com/newsroom/nasdaq-explains-what-is-23-5-trading?hl=zh-CN) ⭐️ 7.0/10

Nasdaq officially switched on a 23-hours-a-day, five-days-a-week trading schedule on December 6, 2026 local time (10:00 Beijing time on December 7). In Beijing-time terms the day is now split into an overnight session from 10:00 to 17:00 (with Nasdaq closing at 16:55), a pre-market session from 17:00 to 22:30, the regular session from 22:30 to 05:00 the next day, and after-hours from 05:00 to 09:00, followed by a one-hour maintenance halt from 09:00 to 10:00. Stretching the US trading day to nearly round-the-clock creates several hours of overlap with China's A-share sessions, so US market-moving events and A-share moves can now feed into each other within the same trading day rather than overnight. That affects global portfolio managers, brokers routing cross-border orders, and the operations teams and infrastructure that keep trading, clearing and settlement running outside traditional US hours. The overnight window is not a continuous 24-hour market: trading still pauses daily from 09:00 to 10:00 Beijing time for maintenance and remains closed on weekends and US holidays, and the overnight book ends slightly early at 16:55 Beijing time. Because volumes in extended sessions are typically far thinner than in the regular session, price discovery and liquidity during the new overnight hours are the key open questions for market participants.

telegram · zaihuapd · Dec 7, 02:41

**Background**: Nasdaq is a major US electronic stock exchange whose traditional trading day consisted of a regular session plus pre-market and after-hours extensions, leaving large stretches of the global clock with no US equity trading. A-shares are renminbi-denominated shares of mainland Chinese companies traded on the Shanghai and Shenzhen exchanges, and their sessions fall in Beijing-time morning and afternoon windows that historically had almost no overlap with US hours. Extending US hours compresses that gap, which is why the change is being framed as much as a cross-market story as a US market one.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/A-share_(mainland_China)">A-share (mainland China) - Wikipedia</a></li>
<li><a href="https://www.investopedia.com/terms/a/a-shares.asp">Understanding China A-Shares: Definition, History ...A-share (mainland China) - WikipediaH-Shares vs. A-Shares: What’s the Difference? - InvestopediaSSE A Share Index (000002.SS) - Yahoo FinanceAgilent Technologies, Inc. (A) Stock Price, News, Quote ...All A-share Lookup Tools - HKEXSHAI | Shanghai A Share Index Overview | MarketWatch</a></li>

</ul>
</details>

**Tags**: `#Nasdaq`, `#trading hours`, `#financial markets`, `#market infrastructure`, `#global markets`

---

<a id="item-14"></a>
## [Dario Amodei Rules Out Unilateral AI Pause, Open to Verifiable Global Deal With China](https://x.com/darioamodei/status/2129780817027379486) ⭐️ 7.0/10

On December 7, Anthropic CEO Dario Amodei posted on X restating his position that neither Anthropic nor the US AI industry should unilaterally pause AI R&D, but that he would participate in a verifiable global pause agreement that includes China. He conceded, however, that such a deal is very unlikely to be reached or sustained over the long run. The statement captures how a leading frontier lab is positioning itself in the US–China AI competition debate: rejecting unilateral restraint while keeping the door open to a multilateral deal, which gives policymakers a concrete framework for discussing moratoriums versus controls. It also signals that Anthropic expects competition, not cooperation, to shape the near-term trajectory of frontier AI. Rather than a pause, Amodei advocates a "coordinated global slowdown" that combines strong regulation of frontier models in democracies, chip export controls, crackdowns on model distillation, and stronger lab security, which he estimates would buy at least one to two years for AI safety and alignment research. He explicitly rates the probability of a durable global pause as very low, making the slowdown package the operative recommendation.

telegram · zaihuapd · Dec 7, 04:19

**Background**: Anthropic is an AI safety-focused lab that builds the Claude family of frontier models, and "alignment" refers to research aimed at making AI systems reliably pursue human-intended goals. The US has restricted exports of advanced AI chips such as Nvidia accelerators to China since 2022, tightening the rules repeatedly, including moves in late 2026 to curb remote access to US compute. "Distillation" means training a model on another model's outputs to imitate its capabilities cheaply, a practice US labs argue lets competitors close the gap without paying training costs.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/11/16/us-tightens-ai-chip-export-controls-to-deter-chinese-companies-from-accessing-compute-remotely/">US tightens AI chip export controls to deter Chinese ...</a></li>
<li><a href="https://apnews.com/article/nvidia-export-controls-chips-china-remote-access-60f868d3bb430b85a8657b27d421096e">Trump administration moves to restrict China from indirect ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/AI_alignment">AI alignment - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#AI safety`, `#Anthropic`, `#US-China tech competition`, `#export controls`

---