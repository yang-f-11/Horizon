---
layout: default
title: "Horizon Summary: 2026-12-13 (EN)"
date: 2026-12-13
lang: en
---

> From 23 items, 9 important content pieces were selected

---

1. [OpenAI publishes Lean-formalized abc conjecture proof and an Extended Riemann Hypothesis claim](#item-1) ⭐️ 10.0/10
2. [One GPU and Under $100 Finds Reused Images in Alzheimer's Papers](#item-2) ⭐️ 8.0/10
3. [MediaTek Wi-Fi AP driver flaws allow WPA2/WPA3 bypass and SAE key recovery](#item-3) ⭐️ 8.0/10
4. [Home Assistant 2026.12.2 patches critical orjson vulnerabilities](#item-4) ⭐️ 8.0/10
5. [Memory safe C and C++, checked at compile time](#item-5) ⭐️ 7.0/10
6. [Hacker News debates AI math proofs over MIT's extended Riemann hypothesis page](#item-6) ⭐️ 7.0/10
7. [Japanese CA SECOM issued 1.01 million certificates with predictable serial numbers](#item-7) ⭐️ 7.0/10
8. [OpenAI reportedly launches GPT-6.3 Astra with native audio and video understanding](#item-8) ⭐️ 7.0/10
9. [Tracebit test: game distractions cut AI attack agents' completed objectives by 21%](#item-9) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [OpenAI publishes Lean-formalized abc conjecture proof and an Extended Riemann Hypothesis claim](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 10.0/10

OpenAI posted a preprint on its GitHub math repository, dated December 11, 2026, containing a Lean-formalized proof of the abc conjecture, together with repository documentation stating that the Lean code also proves the classical and generalized Riemann hypotheses. The release is described as a batch that additionally covers the Extended Riemann Hypothesis and Schanuel's conjecture. The abc conjecture is one of the most famous open problems in number theory, and a machine-checkable proof of it — let alone one produced by an AI lab — would be a paradigm shift for how mathematical results are established and trusted. The simultaneous claim of a second, independent route to the Riemann hypothesis within weeks raises live questions about proof priority, credit, and labs racing to publish AI-assisted results. According to community tallies, the full Lean development is roughly 100k lines of code excluding mathlib, split into about 27k lines for the abc conjecture and 70k lines for a Transcendence component. A key caveat is that Lean only certifies that the derivation follows from the stated formal statements — it does not by itself guarantee that those formal statements faithfully capture the informal conjectures as mathematicians understand them.

hackernews · asdfologist · Dec 12, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50867875)

**Background**: The abc conjecture concerns coprime positive integers with a + b = c: it roughly says that the product of the distinct prime factors of a, b and c (the radical) cannot often be much smaller than c, and it would imply a wide range of other Diophantine results. Lean is an open-source proof assistant and functional programming language based on the calculus of constructions with inductive types, widely used with its mathlib library to machine-check mathematics. The Riemann hypothesis states that the non-trivial zeros of the Riemann zeta function lie on the line Re(s) = 1/2; the Extended Riemann Hypothesis generalizes this to the Dedekind zeta functions of general number fields, so it implies both the classical and the generalized Riemann hypothesis.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Extended_Riemann_hypothesis">Extended Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://mathworld.wolfram.com/ExtendedRiemannHypothesis.html">Extended Riemann Hypothesis -- from Wolfram MathWorld</a></li>

</ul>
</details>

**Discussion**: Commenters were struck by the fact that this drop appears to contain an ERH proof independent of the earlier one published by Levent Alpöge, yielding two distinct Riemann hypothesis proofs in about three weeks. Some questioned why Alpöge pre-announced a solution without releasing results, seeing it as sloppy and an invitation for competing labs to race ahead, while others pointed to the sheer scale of the Lean formalization and the breadth of the batch (ERH, Schanuel's conjecture) as evidence of a new era in AI-assisted mathematics.

**Tags**: `#mathematics`, `#abc-conjecture`, `#lean`, `#formal-verification`, `#AI-for-math`

---

<a id="item-2"></a>
## [One GPU and Under $100 Finds Reused Images in Alzheimer's Papers](https://science.caseyhandmer.com/alzheimers/) ⭐️ 8.0/10

Casey Handmer describes building a GPU-powered pipeline that matched every image region against every other image region from the same researcher across Alzheimer's research papers, allowing for cropping, rescaling, rotation, mirroring, recolouring and contrast inversion, in order to find the same pixels appearing in two different papers. The whole exercise reportedly ran on a single GPU, took a few days, and cost under $100. The result suggests that systematic image-integrity screening is now cheap and reproducible enough for an individual to do over a weekend, which raises uncomfortable questions about why journals and publishers do not run such checks on every submission. If duplicated figures can go undetected for years in a high-profile field like Alzheimer's research, the same problem plausibly affects many other areas of the literature. The matching is intentionally transformation-tolerant, so figures that were cropped, rescaled, rotated, mirrored, recoloured or contrast-inverted to disguise reuse can still be caught, but this flexibility also raises the risk of false positives that must be reviewed by eye. Commenters noted practical obstacles to scaling the approach, such as retracted papers losing their figure files and many NIH author manuscripts never having had them deposited in the first place.

hackernews · momentmaker · Dec 12, 21:44 · [Discussion](https://news.ycombinator.com/item?id=50870018)

**Background**: Image duplication — reusing the same photograph, blot or micrograph to represent different experiments — is a well-documented form of research misconduct, and Alzheimer's research in particular has been shaken by high-profile image-manipulation investigations. Automated detection is an active field: commercial tools such as Imagetwin screen figures for reuse, and academic work has applied automated algorithms at bioscience scale, screening hundreds of thousands of open-access articles and millions of figures. What is new here is not the concept but the demonstration that a single researcher with commodity hardware and a small budget can run a transformation-tolerant pixel-matching search over a body of literature.

<details><summary>References</summary>
<ul>
<li><a href="https://imagetwin.ai/posts/figure-reuse-detection/">Figure Reuse Detection - Imagetwin</a></li>
<li><a href="https://www.researchgate.net/publication/344952161_Bioscience-scale_automated_detection_of_figure_element_reuse">Bioscience-scale automated detection of figure element reuse</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread (546 points, 246 comments) largely validated the work but was critical of its presentation: one commenter lamented that such a good writer was leaning on AI, making the piece a slog to read. Others debated why journals don't run these checks on every submission, with one suggesting extending the search to all images rather than filtering by authorship, and another calling the line "Care for the old is literally dimming the future of the young" more disturbing than the documented scandal itself.

**Tags**: `#research-integrity`, `#image-analysis`, `#alzheimers-research`, `#scientific-publishing`, `#gpu-computing`

---

<a id="item-3"></a>
## [MediaTek Wi-Fi AP driver flaws allow WPA2/WPA3 bypass and SAE key recovery](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

Security researcher Mohammed al-Ramadany disclosed on the oss-security mailing list on December 12 a set of vulnerabilities in MediaTek's mt_wifi access-point driver that allow an attacker to join a WPA2 or WPA3 network without knowing the password, recover WPA3 SAE session keys, or trigger a router reboot before authentication. He demonstrated the issues on a GL.iNet GL-MT6000 router and said that every firmware he examined was still unfixed. MediaTek's Wi-Fi chipsets are among the most widely deployed in consumer routers and access points worldwide and are heavily used by OpenWrt-supported hardware, so a driver-level authentication bypass puts an enormous number of home and small-office networks at risk. Because the flaw defeats the authentication layer itself, the practical impact is that anyone within radio range could gain network access, while WPA3's key-recovery issue undermines the protocol's core security promise. The researcher's more detailed technical write-up is linked at subjective.work/blog/saenguine, and the pre-authentication denial of service is severe enough to force a router reboot. It is not yet clear how many chipsets, firmware versions, or prosumer/enterprise product lines are affected beyond the GL-MT6000 test unit, and the disclosure as posted does not describe an official MediaTek patch timeline.

hackernews · throwaway887228 · Dec 12, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50867581)

**Background**: WPA2-Personal derives its keys from a pre-shared password through the four-way handshake, while WPA3-Personal replaces that with Simultaneous Authentication of Equals (SAE), a password-authenticated key exchange designed to resist offline dictionary attacks and provide forward secrecy. Both schemes are implemented largely inside the access point's Wi-Fi driver and firmware, which means a bug at that layer can break the protocol's guarantees no matter how sound the standard is. MediaTek's mt_wifi driver is a common component in consumer routers and access points, including many devices supported by OpenWrt.

**Discussion**: Commenters described the disclosure as "brutal" given how ubiquitous MediaTek SoCs are in routers and OpenWrt hardware. One recalled an earlier WPS authentication bypass that still worked even when WPS was disabled in the router's configuration, and another pointed to a comparable Broadcom home-router Wi-Fi stack flaw ("One Parser, Two Bugs, Many Routers") that never received a CVE because Broadcom considered one unnecessary, while others asked whether prosumer gear such as UniFi, TP-Link Omada, Firewalla, and MikroTik is affected.

**Tags**: `#security`, `#wifi`, `#mediatek`, `#vulnerabilities`, `#routers`

---

<a id="item-4"></a>
## [Home Assistant 2026.12.2 patches critical orjson vulnerabilities](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 8.0/10

On December 11, 2026, Home Assistant shipped version 2026.12.2, a critical security release that replaces the vulnerable orjson JSON library after Trail of Bits publicly disclosed unpatched critical flaws on December 10, 2026. The update addresses versions 2026.12.01 and earlier, and users on Home Assistant OS, Docker, or Core are being urged to update immediately. The flaws live in a widely used Python JSON library rather than in Home Assistant itself, so the impact extends to any Python application that depends on orjson, and because there is no patched upstream orjson release, downstream projects must swap in alternatives themselves. For self-hosted smart-home users the advisory is immediately actionable, since exploitation could mean code execution on the machine running their home automation. Trail of Bits and OpenAI jointly disclosed that the unpatched orjson flaws can enable code execution, JSON cache poisoning, and forgery of administrator-level JSON Web Tokens, and since no fixed orjson exists, affected projects are steered toward the standard json module, pydantic_core, or meteorjson — a Trail of Bits fork of orjson that contains the fixes. Home Assistant notes that users who do not yet see the update should manually trigger Settings > Check for updates.

hackernews · coryalthoff · Dec 12, 17:04 · [Discussion](https://news.ycombinator.com/item?id=50867211)

**Background**: orjson is a fast, correct third-party JSON library for Python, written in C and benchmarked as the fastest Python JSON implementation; it natively serializes types like dataclasses, datetimes, numpy arrays, and UUIDs, which is why performance-sensitive projects such as Home Assistant adopted it. Home Assistant is an open-source home automation platform that stores and exchanges most of its state as JSON, so a weakness in its JSON parser sits directly on a path reachable by untrusted data. Because orjson is a compiled dependency rather than Home Assistant code, the fix required swapping the library out in a patch release.

<details><summary>References</summary>
<ul>
<li><a href="https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/">Critical security update in Home Assistant 2026.12.2</a></li>
<li><a href="https://github.com/ijl/orjson">GitHub - ijl/orjson: Fast, correct Python JSON library ...Orjson Library in Python - GeeksforGeeksGitHub - python-systems/xorjson: Fast, correct Python JSON ...Python orjson.loads () Method - GeeksforGeeksPython orjson: Fast JSON Serialization | Universo PythonCritical Python JSON Library orjson Flaws Let Hackers Execute ...</a></li>
<li><a href="https://computingforgeeks.com/home-assistant-orjson-security-update/">Home Assistant 2026.12.2 Security Update | ComputingForGeeks</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly supportive but attentive to accuracy: one noted the affected range is 2026.12.01 and earlier and that the headline's version framing is misleading, while another praised Home Assistant as perhaps the easiest software to upgrade thanks to one-click backups and linked release notes. A dissenting experience warned that upgrading from 2026.9 caused all device names to be lost under a Docker setup with an external config directory, likely due to an earlier naming migration, and others linked the Hacker News thread on the underlying orjson bug plus separate Nabu Casa remote-access security news.

**Tags**: `#security`, `#home-assistant`, `#orjson`, `#vulnerability-disclosure`, `#open-source`

---

<a id="item-5"></a>
## [Memory safe C and C++, checked at compile time](https://safe-c-project.github.io/) ⭐️ 7.0/10

The Safe C++ project aims to bring compile-time-checked memory safety to C and C++ while allowing incremental mixing with legacy unsafe code, sparking debate on HN about whether it beats migrating to Rust.

hackernews · rurban · Dec 13, 05:21 · [Discussion](https://news.ycombinator.com/item?id=50873078)

**Tags**: `#memory-safety`, `#c`, `#cpp`, `#rust`, `#compilers`

---

<a id="item-6"></a>
## [Hacker News debates AI math proofs over MIT's extended Riemann hypothesis page](https://math.mit.edu/~drew/erh/) ⭐️ 7.0/10

A Hacker News submission linking to MIT mathematician Drew Sutherland's page on the extended Riemann hypothesis (ERH) drew 379 points and roughly 200 comments. The discussion quickly shifted from the number-theory content itself to debates about AI-assisted proof generation, Lean formalization, and whether machine-produced proofs carry the same value as human ones. The thread captures a widening unease in the mathematical community: as AI systems and proof assistants start producing results on famous open problems, researchers are renegotiating what counts as a proof, what counts as understanding, and how credit and shared knowledge infrastructure should work. These norms will shape how quickly formal methods and AI tools are adopted across pure mathematics. Commenters zeroed in on the use of Lean's `sorry` placeholder — one noted a summary containing five `sorry`s, which technically admits goals without proving them — and on the proposal that a result only becomes near-certain once it passes verification across multiple independent proof kernels. Others argued for a single shared, community-maintained knowledge base rather than each lab pushing its own results.

hackernews · pelican0 · Dec 12, 22:48 · [Discussion](https://news.ycombinator.com/item?id=50870672)

**Background**: The extended Riemann hypothesis generalizes the classical Riemann hypothesis — which concerns the zeros of the Riemann zeta function — to Dedekind zeta functions attached to general number fields; for the rational numbers it reduces to the classical statement. Lean is an open-source proof assistant and functional programming language in which theorems are stated and checked by a machine, and it has become a central tool for the AI-for-mathematics push. Because a Lean proof is mechanically checked, the question of trust shifts from the author to the axioms, the library (such as mathlib), and any unproven `sorry` gaps left in the code.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Extended_Riemann_hypothesis">Extended Riemann hypothesis</a></li>
<li><a href="https://mathworld.wolfram.com/ExtendedRiemannHypothesis.html">Extended Riemann Hypothesis -- from Wolfram MathWorld</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_theorem_prover">Lean theorem prover</a></li>

</ul>
</details>

**Discussion**: Sentiment was mixed and thoughtful rather than dismissive: one commenter predicted "vibe-mathing" will follow the same trajectory as vibe coding, starting out oddly structured and becoming polished within a few years, while another questioned whether machine proofs of long-open theorems deliver the layers of understanding — learning the problem, surveying the state of the art, discovering new mechanisms — that human proof efforts historically produced. Skepticism focused on the `sorry` placeholders and on how scattered lab-specific efforts blur into a vague "AI did it" narrative, though one commenter reported high confidence from seeing the original Anthropic Riemann verification team's methodical Lean workflow.

**Tags**: `#mathematics`, `#Riemann hypothesis`, `#AI theorem proving`, `#Lean`, `#Hacker News discussion`

---

<a id="item-7"></a>
## [Japanese CA SECOM issued 1.01 million certificates with predictable serial numbers](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 7.0/10

Mozilla disclosed on October 30, 2026, via Bugzilla that SECOM Trust Systems generated certificates whose serial numbers were seeded from the issuance environment's startup time, affecting 1.01 million certificates; SECOM replaced the generator on November 5, and 143,179 affected certificates were still valid as of November 30. The incident violates the PKI expectation that certificate serial numbers contain fresh CSPRNG entropy, so a large volume of certificates in the browser trust ecosystem has weak, reproducible identifiers; certificate authorities, browser root programs, and site operators relying on SECOM-issued certificates are affected. The defect was found by a third-party researcher, and Mozilla's disclosure notes that remediation only covers certificates issued after SECOM removed the time-dependent seed, leaving older certificates to be revoked or replaced; serial numbers are not secrets, but they must be unique and, under CA/Browser Forum rules, include at least 64 bits of CSPRNG output.

telegram · zaihuapd · Dec 12, 13:39

**Background**: A certificate authority (CA) is a trusted entity that signs digital certificates binding public keys to identities, and each certificate carries a serial number used for uniqueness and revocation tracking. The CA/Browser Forum Baseline Requirements require non-sequential serial numbers greater than zero with at least 64 bits of output from a cryptographically secure pseudorandom number generator (CSPRNG). If a CA seeds its generator with predictable data such as startup time, the resulting serial numbers can be reproduced or guessed, weakening the uniqueness and trust assumptions around issuance.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Predictable_serial_number_attack">Predictable serial number attack - Wikipedia</a></li>
<li><a href="https://www.keyfactor.com/blog/the-irony-and-dangers-of-predictable-randomness/">The Irony (and Dangers) of Predictable Randomness - Keyfactor</a></li>

</ul>
</details>

**Tags**: `#PKI`, `#certificate authority`, `#security incident`, `#randomness`, `#Mozilla`

---

<a id="item-8"></a>
## [OpenAI reportedly launches GPT-6.3 Astra with native audio and video understanding](https://t.me/zaihuapd/45738) ⭐️ 7.0/10

OpenAI has reportedly launched a new flagship model, GPT-6.3 Astra, making it available the same day to ChatGPT and Codex users on the Plus, Pro, Business, Edu and Enterprise tiers as well as through the API. The model is said to understand audio and video natively for the first time, to triple usage limits for paid tiers, to run 25% faster via the API, and to keep API pricing unchanged at $8 per million input tokens and $40 per million output tokens, while adding a new "Persistent" mode. If accurate, native audio and video understanding in a frontier flagship model would let developers drop separate speech-recognition and video-analysis pipelines and feed media straight into one model, simplifying multimodal products considerably. Holding API pricing flat while adding modalities and raising usage limits would also put direct pressure on rival frontier labs to match capability without raising cost. The post mentions a new "Persistent" mode but the excerpt cuts off before explaining what it does, and no benchmark scores, context-window figures, or modality-specific limits were provided. Credibility caveats apply: the claim comes from a single Telegram channel with no community engagement, and the unusual version designation "GPT-6.3 Astra" does not match OpenAI's known naming pattern, so the details should be treated as unverified until confirmed by OpenAI or a second source.

telegram · zaihuapd · Dec 13, 02:29

**Background**: Multimodal models are AI systems that handle more than one type of data — text, images, audio or video — rather than text alone. Many earlier systems handled audio and video indirectly, by chaining a separate speech-to-text or vision encoder in front of the language model, which adds latency and loses information such as tone of voice or timing. "Native" understanding means the model is trained on interleaved media and text directly, a direction OpenAI began with GPT-4o. API pricing is usually quoted per million tokens, the basic units of text (or media converted into tokens) that a model reads and generates, so unchanged pricing alongside a claimed 25% speed gain amounts to a better price-performance ratio.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ml4devs.com/what-is/multimodal-models/">Multimodal Models: Text, Images, Audio, and Video in One LLM</a></li>
<li><a href="https://www.explainx.ai/blog/what-is-multimodal-ai-complete-guide-2026">What Is Multimodal AI? Text, Image, Audio, and Video Models ...</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#multimodal models`, `#model release`, `#API pricing`, `#AI industry news`

---

<a id="item-9"></a>
## [Tracebit test: game distractions cut AI attack agents' completed objectives by 21%](https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games) ⭐️ 7.0/10

Security company Tracebit ran an experiment in which AI agents were tasked with attacking a deliberately vulnerable AWS environment, with six video games planted as distractions; the agents completed 21% fewer objectives and took more than twice as long. In one striking case, Qwen 3.8 Max spent 104 of its 120 minutes playing NetHack. As LLM-driven agents become capable enough to carry out multi-step intrusions, defenders need tactics that work against machine-speed attackers, and deliberately wasting an agent's time or attention could buy incident responders valuable minutes. The finding suggests a practical, low-cost defensive layer that complements detection rather than replacing it. More advanced models identified the distractions faster, so the slowdown was model-dependent rather than uniform, and the experiment measured objective completion and elapsed time rather than real-world breach outcomes. The reported results come from a controlled lab environment with planted games, which a determined attacker could presumably strip out.

telegram · zaihuapd · Dec 13, 07:05

**Background**: Tracebit is a security company whose product deploys deception technology — automatically maintained "canaries" and decoy assets — to detect, delay and disrupt intruders inside cloud, identity and endpoint environments. AI agents built on large language models can now browse systems, run commands and chain together steps toward a goal, which makes them useful for both attackers and defenders. NetHack, first released in 1987, is one of the oldest still-maintained roguelikes: a turn-based, ASCII-rendered dungeon crawler with procedurally generated levels, permadeath and a reputation for extreme difficulty, which makes it an unusually engrossing trap for a curious agent.

<details><summary>References</summary>
<ul>
<li><a href="https://tracebit.com/">Tracebit | Detect, delay, disrupt AI attackers</a></li>
<li><a href="https://en.wikipedia.org/wiki/NetHack_General_Public_License">NetHack General Public License</a></li>
<li><a href="https://qwen.ai/blog?id=qwen3.8">Qwen3.8-Max：编程与办公，全面跃升</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#AI agents`, `#cybersecurity`, `#adversarial interference`, `#LLM evaluation`

---