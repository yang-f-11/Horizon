---
layout: default
title: "Horizon Summary: 2026-12-19 (EN)"
date: 2026-12-19
lang: en
---

> From 45 items, 17 important content pieces were selected

---

1. [Meta Releases Muse Glimmer 1.5, a 30B Dense Open-Weights Model](#item-1) ⭐️ 8.0/10
2. [chonk.cpp runs 95B Mistral 5 Nano at 107.9 tok/s on one RTX 3090](#item-2) ⭐️ 8.0/10
3. [CockroachDB's New Versions Will Be Closed Source](#item-3) ⭐️ 8.0/10
4. [Anthropic Releases Rattle, a Rust-Like Language Built for Verified AI-Generated Code](#item-4) ⭐️ 8.0/10
5. [libjpeg-turbo Maintainer Questions Project's Future After 17 Years](#item-5) ⭐️ 8.0/10
6. [Three Bugs Found in Anthropic's Verified Rattle Parser](#item-6) ⭐️ 7.0/10
7. [Redis confirms GitHub org breach exposing package signing key](#item-7) ⭐️ 7.0/10
8. [OpenAI's GPT-Live-1.2 adds full-duplex live video to ChatGPT and API](#item-8) ⭐️ 7.0/10
9. [Google Releases Gemini Helium for High-Volume, Latency-Sensitive Workloads](#item-9) ⭐️ 7.0/10
10. [LiteRT Adds Desktop Accelerators, Running Gemma 4 ~1.5x Faster on Apple Neural Engine](#item-10) ⭐️ 7.0/10
11. [Hamel Husain essay: AI benchmarks mislead, evaluation needs real rigor](#item-11) ⭐️ 7.0/10
12. [Immich v4.0 marks a major milestone for the self-hosted Google Photos alternative](#item-12) ⭐️ 7.0/10
13. [HMRC Hacked, 8.5 Million Victims Never Notified; ICO Reprimands](#item-13) ⭐️ 7.0/10
14. [Anna's Archive Takedown Sparks Distributed Preservation Push](#item-14) ⭐️ 7.0/10
15. [Cryptographers Urge Anthropic and OpenAI to Open Frontier Models for Vulnerability Research](#item-15) ⭐️ 7.0/10
16. [U.S. Investigates TP-Link Routers on National-Security Grounds](#item-16) ⭐️ 7.0/10
17. [Nvidia Tells Cloud Partners to Vet Downstream Customers and Report Suspected Export Violations](#item-17) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [Meta Releases Muse Glimmer 1.5, a 30B Dense Open-Weights Model](https://dev.meta.ai/models/muse-glimmer) ⭐️ 8.0/10

Meta released Muse Glimmer 1.5, a 30B dense open-weights image-text-to-text model now available on Hugging Face, positioned as its strongest local open model with best-in-class agentic and coding performance for its size. The release is a direct follow-up to Muse Glimmer 1.0, with the most visible gains in coding and vision capabilities. A capable 30B open-weights release from Meta strengthens the local, self-hosted model tier that developers can run on their own machines, and its arrival just a day after Mistral 5 Nano shows how quickly open models are converging on comparable benchmark levels. It also signals Meta's continued investment in vision-heavy models aimed at reading screens and documents. Because it is a dense 30B model rather than a mixture-of-experts design, community members expect slower inference than sparse rivals such as Mistral 5 Nano, whose activated parameter count is only 7B. Meta did not prominently list the Hugging Face link on the announcement page, so community members circulated the direct model card URL.

hackernews · giancarlostoro · Dec 18, 21:24 · [Discussion](https://news.ycombinator.com/item?id=50957517)

**Background**: Open-weights models are AI models whose trained parameters anyone can download, though the rights to modify, fine-tune, or redistribute them depend on the accompanying license. Dense models activate all their parameters for every token, which typically makes them heavier to run on consumer hardware than mixture-of-experts models of similar total size. Muse Glimmer is Meta's local-oriented multimodal model line, and version 1.5 is a refresh focused on coding and vision, including reading screens and documents.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B">meta-models/Muse-Glimmer-1.5-30B · Hugging Face</a></li>
<li><a href="https://dev.meta.ai/models/muse-glimmer">Muse Glimmer 1.5 | Meta</a></li>
<li><a href="https://huggingface.co/meta-models/Muse-Glimmer-30B">meta-models/Muse-Glimmer-30B · Hugging Face</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were largely positive but measured: one hands-on tester praised the model for volunteering a custom context-menu solution in Swift that required heavy prompting with Qwen 4 35B, while noting it is much slower than that model and that v1.0 was already slow on an M1 Mac. Others highlighted benchmark parity with Mistral 5 Nano despite the larger dense footprint, and an independent image-to-HTML evaluation found a huge improvement over 1.0 that is still only "barely usable" for production-grade work, with good structural capture but little finesse.

**Tags**: `#open-weights LLM`, `#Meta`, `#language models`, `#vision-language models`, `#model benchmarks`

---

<a id="item-2"></a>
## [chonk.cpp runs 95B Mistral 5 Nano at 107.9 tok/s on one RTX 3090](https://github.com/V3sr/chonk.cpp) ⭐️ 8.0/10

Developer V3sr released chonk.cpp, an MIT-licensed patch set for llama.cpp that runs the 95B Mistral 5 Nano preview on a single 24 GB RTX 3090 at 107.9 tok/s decode and roughly 1.6K tok/s prefill at 32K context. A v1.1 update pushed 32K-context prefill from 412.51 to 1,625.37 tok/s and decode from 67.63 to 79.33 tok/s, with both runs using Q8_0 quantization and MTP-2. It shows that a near-frontier-scale MoE model can be served at high interactive throughput on a single consumer GPU, reinforcing the trend of mixture-of-experts sparsity plus quantization bringing large models into the 24 GB VRAM budget of hobbyists and small teams. The strong Show HN reception, including reproductions on RTX 4090s and Strix Halo hardware, suggests these techniques are quickly becoming practical rather than theoretical. The numbers are workload-specific: the maintainer's 32K prompt repeats a paragraph and a Python function with changing record numbers, and a separate Q6_K run reported 1,605 tok/s prefill for 4K of mixed prose cycling through 12 paragraphs. Since a 95B model cannot fit in 24 GB even at Q8_0, the setup depends on keeping attention and KV cache on the GPU while offloading idle MoE experts to system RAM, so throughput will vary with RAM bandwidth and the degree of expert reuse.

hackernews · V3sr · Dec 18, 19:57 · [Discussion](https://news.ycombinator.com/item?id=50956530)

**Background**: Mistral 5 Nano is a sparse mixture-of-experts model with 95 billion total parameters but only about 6.7–7 billion active per token, using top-10 routing plus a shared expert, a shortcut MoE, multi-token prediction (MTP) trained from scratch, and a GDP linear-attention hybrid across 40 decoder blocks. Because only a small slice of experts fires for each token, such models can run far faster than their parameter count implies, especially when quantized to 8-bit or lower. chonk.cpp builds on llama.cpp, the widely used C/C++ inference engine, adding patches and optimizations tailored to this architecture.

<details><summary>References</summary>
<ul>
<li><a href="/go/v1/AW6wTeinVsl9ayX3aAGwWmLG_Q6sTnBUoNmfadJ1gGYa-UtZ8TgSqmRTU9Mf4vA47oYR-rCKKMKvnOLCZdX3s3AorhP6FvNy9uSil4fQN-8gYmvy29JD2sd_YTKfl2fS41sLwO1dOyVbWRMR50z-8XMpmkHw97a6vIsJIrmdOwIjPdTD7ZhoHrI6AGxKuqMxCaDjWinpCazM9yw_CZcL">chonk.cpp — the 95B Mistral 5 Nano at 107.9… | AI/TLDR</a></li>
<li><a href="/go/v1/AQ2GW1mafy5hayX3aAHQHZ5IkLlNthjoE3va2H0hgDxrNO_6EmGq4lV_tz0KSnWcsWm67PpZXfxHbi1zJhpZ3St3atS03IVe17sqOLSKo0sUfejdF6uAVQ9pR3BI_efr7xMk7ohs1gOSAF-7FqX0bB52vRbOIKOB9n3m15lyAqXfvjDoMIoP9OnpR3VXqlH784fO1NkWOg62yfmqOSyHZAH3HRwYjm9axfxXEb9DAnpF0QSZF8G0lXDyAQ">Mistral 5 Architecture Notes | Sebastian Raschka, PhD</a></li>
<li><a href="/go/v1/ASJDBStI3UChayX3aAH0vOURT978YqTlT7crRw5OgPaf_rUYi6OCkjBUUW5tu-pXR9tWPlrWjp0Obs767F9B6TXrSeijvCEjXOFSYdd4ckspYdsAAXS8VnX-qjl9D5wr8RJVCKtygQkQ5_SvnAYaYRrTaepKGdru1d54VCZsuqCXzifnbeTFE3FAhNlAqv3AKQGq9qJISYlq1s6_UaXd4ngI6VBGud3lLxmh4EBPan3nCA">Understanding MoE Offloading - DEV Community</a></li>

</ul>
</details>

**Discussion**: Commenters were largely enthusiastic: one reported the model making Strix Halo "suddenly shine" with 2K prefill and 70–140 tok/s generation, while noting speeds collapse with multiple parallel slots, and another got 70 tok/s running it on an RTX 4090. A user weighing Qwen3.8 and Inkling-2-Mini within a 24 GB budget asked whether Mistral 5 Nano's vision support and MoE RAM offloading translate into real-world quality, and one commenter expressed surprise that Nvidia itself has not shipped comparable tooling for a model it sponsored.

**Tags**: `#local LLM inference`, `#GPU optimization`, `#quantization`, `#MoE models`, `#Show HN`

---

<a id="item-3"></a>
## [CockroachDB's New Versions Will Be Closed Source](https://www.cockroachlabs.com/blog/source-code-protection/) ⭐️ 8.0/10

Cockroach Labs announced in a blog post titled "CockroachDB Moves to Private Source Code Development" (dated September 15, 2026) that new versions of CockroachDB will be developed privately, so their source code will no longer be publicly visible. The company states there is no change to the CockroachDB Software License, pricing, or existing customer rights — only to where new versions are developed and whether that source is published. CockroachDB is a widely deployed distributed SQL database, and its move to fully closed development ends even source-available access for future releases, affecting operators who depend on code auditing, self-built patches, or forks. It also adds a prominent data point to the broader trend of infrastructure vendors tightening source access, with Cockroach Labs framing the change around protecting its code in the AI era. The change concerns development and source visibility only: licensing terms, pricing, and existing customer rights are explicitly unchanged, and no new restrictions beyond visibility are being introduced. Community members point out that the last Business Source License release was 23.1.28 (subsequently relicensed under Apache 2.0), so downstream forks such as Oxide's are effectively pinned to 22.1 while Cloudflare maintains its own fork used by Durable Objects.

hackernews · aghuang · Dec 18, 20:50 · [Discussion](https://news.ycombinator.com/item?id=50957123)

**Background**: CockroachDB is a distributed SQL database designed for horizontal scalability and high availability, often compared to Google's Spanner. It started out under the Apache 2.0 license, but in 2019 Cockroach Labs relicensed new releases (beginning with 19.2) under the Business Source License, which barred use in commercial database-as-a-service offerings, and in 2024 it consolidated around the CockroachDB Software License. As a result, CockroachDB has not been offered under an OSI-approved open-source license since 2019, so this announcement is about no longer releasing source code at all rather than about a first shift away from open source.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cockroachlabs.com/blog/source-code-protection/">CockroachDB Moves to Private Source Code Development</a></li>
<li><a href="https://docs.cockroachlabs.com/docs/stable/licensing-faqs">Licensing FAQs - CockroachDB</a></li>
<li><a href="https://innovationhublive.com/cockroachdb-goes-closed-source-what-it-means-for-2026/">CockroachDB Goes Closed-Source: Impact for Founders</a></li>

</ul>
</details>

**Discussion**: Commenters traced the licensing history and catalogued existing forks — Oxide's branch on 22.1 and Cloudflare's private fork — noting that Cloudflare was recruiting engineers for its CockroachDB fork just as the news broke. One prominent thread argued that closed source is a form of security through obscurity that AI-powered reverse engineering of compiled code weakens considerably, while others were more pragmatic, saying the move simply reflects what is better for Cockroach Labs' business.

**Tags**: `#databases`, `#open-source`, `#licensing`, `#cockroachdb`, `#industry-news`

---

<a id="item-4"></a>
## [Anthropic Releases Rattle, a Rust-Like Language Built for Verified AI-Generated Code](https://github.com/anthropics/rattle) ⭐️ 8.0/10

Anthropic published Rattle, an early research programming language and compiler, as an open research artifact on GitHub. The language targets low-level systems programming with Rust-level expressiveness while offering end-to-end formal verification reaching all the way down to x86 executable bytes, and it aims for roughly 10x faster debug builds than Rust with under 100ms edit-to-binary turnaround in incremental mode. The release signals that Anthropic is investing in language-level infrastructure designed for a future in which AI models write most of the code, where machine-checkable correctness guarantees matter more than human authoring convenience. If the verification story holds up, it could reshape how high-assurance systems software — kernels, drivers, runtimes, distributed systems — is written and trusted. Rattle is explicitly an early research artifact rather than a production-ready tool, and community readers found the refinement theorem's assumptions poorly documented, with the compiler documentation offering a list of unsupported cases instead of a clear statement of assumed properties such as the fairness notion used. The repository also promises fast incremental compilation and suitability for OS kernels, drivers, language runtimes, and distributed systems.

hackernews · guybedo · Dec 18, 16:15 · [Discussion](https://news.ycombinator.com/item?id=50953345)

**Background**: Formal verification is the practice of mathematically proving that a program satisfies a specification, and refinement types are a technique that uses automated theorem provers to check semantically rich properties with less manual effort. Verified artifacts such as the seL4 microkernel and the CompCert C compiler showed that full verification is possible but extremely costly, while recent work has explored using large language models to generate code alongside formal specifications and verification toolchains. Rattle sits in that intersection: a language designed so that AI-generated code can be mechanically checked rather than merely reviewed.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/anthropics/rattle">GitHub - anthropics/rattle</a></li>
<li><a href="https://hackernoon.com/rattle-vs-rust-anthropics-new-programming-language-proves-code-correct-down-to-the-x86-bytes">Rattle vs. Rust: Anthropic's New Programming Language Proves ...</a></li>
<li><a href="https://x.com/i/trending/2133962584076460340">Anthropic Releases Rattle, Rust-Like Language for Verifie...</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread (591 points, 365 comments) included direct participation from the authors, who described Rattle as a research artifact shared to gather feedback and invited interested readers to join their team. Sentiment was technically engaged but skeptical: one commenter said the refinement theorem's assumptions — such as which notion of fairness is used — were buried under examples of unsupported features, making the verification claims hard to assess; another argued that new AI-era languages need a fourth pillar of human comprehension; one developer announced a parallel prerelease language, Cinch; and others speculated that Anthropic is scaling formal verification with its models to secure its own dependencies.

**Tags**: `#programming-languages`, `#formal-verification`, `#Anthropic`, `#compilers`, `#AI-assisted-coding`

---

<a id="item-5"></a>
## [libjpeg-turbo Maintainer Questions Project's Future After 17 Years](https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959) ⭐️ 8.0/10

The maintainer of libjpeg-turbo has published a candid GitHub discussion laying out options for the project's future and asking whether 17 years of experience with the codebase is worth anything to the companies that depend on it. Coverage of the post frames it as a de facto freeze on new features until at least 2028, with an explicit appeal to commercial beneficiaries to fund continued stewardship. libjpeg-turbo is a quietly load-bearing component of the modern software stack — it is the JPEG codec behind countless browsers, operating systems, image tools and language runtimes — yet it has always depended on donations and sponsored development. The post makes the funding and burnout crisis of critical open-source infrastructure concrete, and the large Hacker News thread shows the debate has moved from abstract warnings to concrete proposals like paid test suites and vetted contributions. libjpeg-turbo uses SIMD instructions on x86, x86-64, Arm, PowerPC and MIPS to run roughly 2–6x faster than the reference libjpeg, and is distributed under three compatible BSD-style licenses; the project states it relies on patronage and funded development to stay independent, with sponsors able to buy things like extended support on older release series. The maintainer notes that even a good year of funding pays several times less than corporate employment, and commenters point out that a $100 donation is often harder for a company to approve than a $10,000 support contract.

hackernews · Y-bar · Dec 18, 14:18 · [Discussion](https://news.ycombinator.com/item?id=50951802)

**Background**: libjpeg-turbo is an open-source JPEG image codec that provides the traditional libjpeg API plus the simpler TurboJPEG API and colorspace extensions; on common architectures it is generally 2–6x faster than libjpeg while remaining mathematically compatible. It descends from libjpeg/SIMD, an MMX-accelerated derivative of libjpeg v6b written by Miyasaka Masaru, and was enhanced by the TigerVNC and VirtualGL developers before spinning off as an independent project in early 2010. It is also an ISO/IEC and ITU-T reference implementation of the JPEG standard, which makes its long-term maintenance a matter of standards as well as convenience.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/libjpeg-turbo/libjpeg-turbo">GitHub - libjpeg-turbo/libjpeg-turbo: Main libjpeg-turbo ...Documentation - libjpeg-turbolibjpeg - Wikipedialibjpeg-turbo/libjpeg-turbo | DeepWikilibjpeg-turbo · GitHublibjpeg-turbo/libjpeg-turbo | DeepWiki</a></li>
<li><a href="https://libjpeg-turbo.org/About/Sponsors">libjpeg-turbo | About / Sponsors</a></li>
<li><a href="https://freenode.net/article/libjpeg-turbo-freezes-new-features-until-at-least-2028">libjpeg-turbo freezes new features until at least 2028</a></li>

</ul>
</details>

**Discussion**: Commenters largely agreed the write-up is one of the clearest accounts of the problem, with one predicting a shift to "one-way open source" in which contributions require membership and vetting rather than being accepted arbitrarily. Others recommended adopting an SQLite-style model — free code but a paid, non-public test suite and benchmark, no pull requests, feature requests only via sponsors — or urged the maintainer to pick the most drastic option early and let forks compete before burnout sets in. Several pushed back on the idea that donations can measure open-source value, citing corporate bureaucracy, and one commenter disputed the claim that browser vendors have gone quiet on security reports, saying they filed one in 2024.

**Tags**: `#open-source`, `#sustainability`, `#libjpeg-turbo`, `#maintainer-burnout`, `#funding-models`

---

<a id="item-6"></a>
## [Three Bugs Found in Anthropic's Verified Rattle Parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/) ⭐️ 7.0/10

A blog post documents three concrete bugs in Anthropic's Rattle compiler, an effort to build a formally verified compiler in Lean, showing that the parser/frontend rejects valid-looking source with errors such as "expected a pattern" and "expected `{`". A commenter independently rebuilt the compiler and reproduced all three failures locally, confirming the report. The bugs illustrate the gap between a verified compiler core and the unverified trusted frontend around it, a reminder that formal guarantees only extend as far as the trusted computing base. As Lean-based proofs draw growing attention, this case sharpens the debate over what "verified compiler" actually promises to users. Rattle's own documentation states that because the surface language has no defined semantics, the frontend's compilation to MIR is trusted, and the threat model README even contains a "Known bugs in the front end" section, so the maintainers already acknowledge the frontend may be incorrect. The reported failures include a rejected `#[allow(unreachable_patterns)]` attribute and a parse error on `trait Shown: spec {}`.

hackernews · modulovalue · Dec 18, 23:17 · [Discussion](https://news.ycombinator.com/item?id=50958822)

**Background**: Formal verification proves or disproves that a system satisfies a formal specification using mathematical methods, and a trusted computing base (TCB) is the set of components that must be trusted without proof — keeping it small is essential for verification to mean anything. Rattle, from Anthropic, is a compiler written and reasoned about in the Lean proof assistant that targets Rust's MIR, where only the core passes are verified and the parser/surface frontend remains outside that guarantee.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Formal_verification">Formal verification - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Trusted_computing_base">Trusted computing base - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters broadly agreed the bugs are real and reproducible, but debated the deeper issue: one argued that formal verification of software is far messier than for math because correctness specifications are themselves huge, subjective, and bug-prone, while another warned that generating a specification from the code or prompt and then verifying against it is really validation, not verification. Others pointed out that Rattle's README already flags the frontend as trusted, so the finding underscores the trust boundary rather than contradicting the project's claims.

**Tags**: `#formal verification`, `#compilers`, `#parsers`, `#software correctness`, `#Lean`

---

<a id="item-7"></a>
## [Redis confirms GitHub org breach exposing package signing key](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key) ⭐️ 7.0/10

Redis confirmed that its GitHub organization was breached, with two compromised developer accounts used to reach a package signing key. The disclosure has triggered discussion about CI/CD secret hygiene and trust in Redis's published packages. A package signing key is the root of trust that lets users verify they are installing authentic Redis packages, so its exposure could undermine confidence in the entire distribution chain. Any team that pulls Redis releases through apt, yum, or similar repositories should review how they verify package authenticity. The public account gives no specifics on how the two developer accounts were compromised, and commenters noted the key URL itself changed, causing at least one user's server build script to fail. Redis has not publicly detailed the rotation timeline or whether any signed packages were actually affected.

hackernews · MadrasThorn · Dec 18, 20:56 · [Discussion](https://news.ycombinator.com/item?id=50957204)

**Background**: Linux distributions verify packages using GPG signing keys: a repository operator signs its metadata or packages with a private key, and clients check those signatures against a published public key before installing, which is why a leaked private key is a serious supply-chain risk. The key itself is often stored as a CI/CD secret so that automated pipelines can sign and publish releases. A compromise of that secret, or of the developer accounts that can reach it, turns an ordinary automation pipeline into an attack path.

<details><summary>References</summary>
<ul>
<li><a href="https://nhimg.org/linux-package-signing-and-repository-trust-guide">Linux Package Signing and Repository Trust (APT, RPM)</a></li>
<li><a href="https://khimananda.com/blog/ci-cd-secrets-management-best-practices">CI CD Secrets Management Best Practices: Secure Pipelines 2026</a></li>
<li><a href="https://www.harness.io/blog/ci-cd-security-best-practices">CI/CD Security Best Practices: A 2026 Pipeline Checklist</a></li>

</ul>
</details>

**Discussion**: Commenters converged on the idea that stolen CI/CD secrets are the recurring weak point, with one arguing that a second factor for secrets should become standard for anything with sensitive read/write access, especially publishing or deploying. Others pressed for details on how two separate developer accounts were compromised, complained that personal GitHub accounts appear better protected than corporate ones, and reported that a changed public key URL broke their build scripts.

**Tags**: `#security`, `#supply-chain`, `#github`, `#redis`, `#ci-cd`

---

<a id="item-8"></a>
## [OpenAI's GPT-Live-1.2 adds full-duplex live video to ChatGPT and API](https://openai.com/index/introducing-gpt-live-1-2/) ⭐️ 7.0/10

OpenAI released GPT-Live-1.2, a speech model that lets ChatGPT listen, speak, and watch simultaneously, adding live camera video and phone screen sharing on iOS and Android. Plus, Pro, Business and Enterprise users get the model by default, Free and Go users default to a GPT-Live-1.2 Quip variant, developers can use the model and video features via the API, and ChatGPT adds 15 new voices for a total of 41. Continuous two-way video turns voice agents from turn-based Q&A into always-on real-time companions, opening use cases from live gaming help and screen troubleshooting to field work and accessibility. It also pushes OpenAI's live multimodal API further ahead in the race with other real-time voice and video agent platforms, while sharpening privacy questions about streaming a user's camera feed to the cloud. The model is built around a turnless, full-duplex architecture rather than the request-response loop of conventional voice pipelines, and video/screen sharing is currently limited to iOS and Android apps while API access is opened to developers. Differences between the default GPT-Live-1.2 and the GPT-Live-1.2 Quip tier used by Free/Go users have not been detailed, and some early users report latency and conversational-quality regressions compared with earlier live models.

hackernews · ilkkao · Dec 18, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50953208)

**Background**: Most voice AI pipelines alternate between listening and speaking: speech recognition transcribes your utterance, an LLM generates a reply, and text-to-speech speaks it, which forces the user to wait for a turn to end. Full-duplex models instead process input and output streams continuously and simultaneously, like a phone call, so the model can be interrupted, can react to what it sees, and no longer depends on explicit turn detection. GPT-Live is OpenAI's line of such continuous voice models, and version 1.2 extends the streaming loop from audio to video frames.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/continuous-voice-interaction-with-gpt-live/">How we built a realtime system for responsive voice AI in six ...</a></li>
<li><a href="https://aws.amazon.com/blogs/machine-learning/bi-directional-streaming-for-real-time-agent-interactions-now-available-in-amazon-bedrock-agentcore-runtime/">Bi-directional streaming for real-time agent interactions now ...</a></li>

</ul>
</details>

**Discussion**: Commenters were enthusiastic about applied uses—one developer wired GPT-Live-1.2 into a custom PS5 MCP server that streams the console's H.264 video, turning it into a hands-free gaming companion that can also take control—but others raised privacy objections to continuously streaming their screen or camera to OpenAI. Several long-time users reported that recent OpenAI audio models feel worse than earlier live versions in latency and conversational naturalness, and one asked who the product is actually for since the strategy is hard to follow; some also misread "full-duplex video" as meaning a human-like avatar video stream.

**Tags**: `#openai`, `#multimodal-ai`, `#real-time-video`, `#voice-agents`, `#privacy`

---

<a id="item-9"></a>
## [Google Releases Gemini Helium for High-Volume, Latency-Sensitive Workloads](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) ⭐️ 7.0/10

Google announced Gemini Helium (gemini-helium), a new model built for fast, cost-effective, high-volume workloads, parallel subagents, and complex everyday tasks. At the default thinking level it matches Gemini 4 Hydrogen's top intelligence score while using over 40% fewer output tokens. Helium is available starting today in the Gemini API, Google AI Studio, Google Antigravity, Gemini for enterprise, the Gemini app, Google Search, and to Google AI Pro and Ultra subscribers. Helium targets the cost and latency bottleneck that dominates production agentic workloads: matching flagship intelligence with far fewer output tokens and an expected 20%-30% cost reduction in medium thinking mode directly lowers the price of running multi-step agents at scale. Its availability across the Gemini API, AI Studio, Antigravity, and consumer subscriptions on day one makes it immediately usable across both developer and end-user surfaces. Pricing is $1.50 per million input tokens and $7.50 per million output tokens, with a 1 million token context window; Google says the expected 20%-30% cost reduction for medium thinking mode comes from internal real-time coding tests. Optimization for a 1M-token context window and mixed-length video processing, per documentation, and the model is tuned for parallel subagent workflows.

hackernews · _hmj · Dec 18, 16:33 · [Discussion](https://news.ycombinator.com/item?id=50953587)

**Background**: Google's Gemini 4 lineup uses element names such as Hydrogen, Helium, Neon, and Argon, each tuned to different mixes of intelligence, speed, and cost, which is why benchmarks and docs frequently compare them against each other. Gemini models also expose a thinking level parameter (low, medium, high, and in some models xhigh) that controls how many internal reasoning tokens the model spends before answering, trading latency and cost for quality. Helium sits in that family as the efficiency-focused option rather than the top-intelligence one.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/">Gemini Helium: fast AI for high-volume workloads - The Keyword</a></li>
<li><a href="https://docs.cloud.google.com/gemini/platform/models/gemini/helium">Gemini Helium | Gemini platform | Google Cloud Documentation</a></li>
<li><a href="https://deepmind.google/models/model-cards/gemini-helium/">Gemini Helium - Model Card — Google DeepMind</a></li>

</ul>
</details>

**Discussion**: The Hacker News thread (633 points, 517 comments) was dominated by frustration over Google's cryptic, element-based naming, with commenters saying it makes comparing Gemini models to other providers difficult and evokes the chaotic mid-2010s JS framework churn. Amid the noise, a commenter running a multi-agent Minecraft benchmark (KradleBench) reported Helium as the best-performing Google model for latency-sensitive work, while Simon Willison noted that SVG pelican renders diverge more across thinking levels than with any model he has seen recently.

**Tags**: `#AI/ML`, `#LLM`, `#Google Gemini`, `#model-release`, `#benchmarking`

---

<a id="item-10"></a>
## [LiteRT Adds Desktop Accelerators, Running Gemma 4 ~1.5x Faster on Apple Neural Engine](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/) ⭐️ 7.0/10

Google's LiteRT on-device runtime has gained new desktop accelerators, including support for the Apple Neural Engine (ANE), enabling the portable Gemma 4 E2B model to finish document summarization 1.5x faster while consuming 13.2x less energy than LiteRT's GPU path on a MacBook Pro with M4 Pro. The announcement is framed around running Gemma-family models natively on desktop NPUs rather than falling back to GPU or CPU. It shows desktop and laptop NPUs becoming practically usable for LLM inference, where the main payoff is battery life and sustained efficiency rather than peak throughput. Because LiteRT is the successor to TensorFlow Lite and a shared runtime across CPU, GPU and NPU backends, developers can target Apple silicon accelerators without building a bespoke ANE pipeline. The headline numbers come from a prefill-heavy workload — summarizing a 16k-token document down to a 128-token output — which is exactly the compute-bound regime where NPUs shine relative to GPUs. Decode-heavy generation is not the same story, and on a unified-memory device a plausible strategy is to run prefill on the NPU and decoding on the GPU.

hackernews · xnx · Dec 18, 14:57 · [Discussion](https://news.ycombinator.com/item?id=50952346)

**Background**: LiteRT, formerly known as TensorFlow Lite, is Google's framework for running ML and generative AI models on-device with CPU, GPU and NPU acceleration, and Google has broadened its vision beyond TensorFlow to cover models authored in PyTorch, JAX and Keras. The Apple Neural Engine is the dedicated, energy-efficient ML accelerator inside Apple silicon, which Apple has previously shown can be targeted for transformer inference. Generally, NPUs are designed for high-throughput, low-power dense computation, which matches the parallel, compute-bound nature of prefill but makes them less effective than GPUs for memory-bandwidth-bound autoregressive decode. Gemma 4 E2B is the small, portable variant of Google's Gemma open-model family, aimed at edge and consumer hardware.

<details><summary>References</summary>
<ul>
<li><a href="https://developers.google.com/edge/litert">LiteRT: High-Performance On-Device Machine Learning Framework ...</a></li>
<li><a href="https://developers.googleblog.com/en/tensorflow-lite-is-now-litert/">TensorFlow Lite is now LiteRT - Google Developers Blog</a></li>
<li><a href="https://machinelearning.apple.com/research/neural-engine-transformers">Deploying Transformers on the Apple Neural Engine</a></li>

</ul>
</details>

**Discussion**: Commenters praised the energy savings and the choice of a prefill/power-oriented benchmark, noting that the 16k-to-128 summarization task exercises prefill far more than decode and is a sweet spot for NPUs; several pointed out that NPU decode performance still lags GPUs and suggested hybrid NPU-prefill/GPU-decode strategies on shared-memory devices. Others welcomed the arrival of consumer hardware running moderately capable models at moderate token rates, while a few low-value comments simply asked when Gemma 5 is coming.

**Tags**: `#on-device AI`, `#LLM inference`, `#Apple Neural Engine`, `#LiteRT`, `#Gemma`, `#NPU optimization`

---

<a id="item-11"></a>
## [Hamel Husain essay: AI benchmarks mislead, evaluation needs real rigor](https://hamel.dev/blog/posts/benchmarks/) ⭐️ 7.0/10

Practitioner Hamel Husain published a blog essay, "Lies, Damned Lies, and AI Benchmarks," arguing that widely cited AI benchmarks are misleading because of benchmark gaming, models guessing what tests check, and poorly controlled model-to-model comparisons. The post triggered a Hacker News thread with roughly 497 points and 179 comments debating how (or whether) benchmarks can be trusted. Leaderboard scores are routinely used by teams and buyers to choose models and justify spending, so methodological flaws can distort procurement decisions and misdirect research effort. The essay pushes the field toward treating evaluation as an experimental discipline rather than a marketing scoreboard. The critique focuses on three failure modes—gaming benchmarks, models effectively guessing what a hidden test expects, and comparisons that fail to control variables—and argues for far tighter experimental design rather than yet another new benchmark. Commenters added that even well-intentioned coding benchmarks break down when models write code that trivially passes visible tests, while hiding tests merely measures test-guessing ability.

hackernews · matt_d · Dec 18, 08:44 · [Discussion](https://news.ycombinator.com/item?id=50948647)

**Background**: LLM benchmarks are standardized test sets—such as multiple-choice knowledge exams or coding tasks with unit tests—whose pass rates are published as leaderboard rankings. Because models are trained on web-scale corpora, test items can leak into training data, a problem known as benchmark data contamination, which inflates reported scores. Recent surveys of contamination research (arXiv:2406.04244 and a 2025 systematic review) document how common this is and the shift toward dynamic, continuously refreshed evaluation sets.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2406.04244">[2406.04244] Benchmark Data Contamination of Large Language ...</a></li>
<li><a href="https://aclanthology.org/2026.gem-main.50.pdf">Are LLM Benchmarks Already Contaminated? A Systematic Review ...</a></li>

</ul>
</details>

**Discussion**: Commenters largely agreed with the critique but reframed it: one argued frontier models are so "jagged" that benchmarks are useless and each model must be probed empirically for one's own tasks, another characterized AI as a pseudo-experimental science still awaiting engineering-grade rigor. Others noted coding benchmarks are genuinely hard to construct, and one proposed a simpler junk detector—computing the signal-to-noise ratio from per-run scores already published for some benchmarks.

**Tags**: `#ai-benchmarks`, `#model-evaluation`, `#llm`, `#experimental-methodology`, `#hacker-news`

---

<a id="item-12"></a>
## [Immich v4.0 marks a major milestone for the self-hosted Google Photos alternative](https://immich.app/blog/v4.0.0-release) ⭐️ 7.0/10

Immich has shipped version 4.0, a major release of the open-source, self-hosted photo and video management platform positioned as a private Google Photos alternative. The release landed with 187 points and 73 comments on Hacker News, where the discussion quickly shifted to backup and restore ergonomics rather than new features. Immich is one of the most popular self-hosted photo projects, so a major version bump signals growing maturity for the self-hosting ecosystem and for users who want to leave cloud photo services without giving up features like mobile backup, face recognition, and semantic search. For many households it is now a realistic primary photo library rather than an experiment, which raises the stakes around data durability. The project itself still carries warnings that it is under very active development, that users should expect breaking changes, and that it should not be the only place photos are stored — the team recommends following a 3-2-1 backup plan. Related design constraints are also visible in the community: end-to-end encryption conflicts with Immich's server-side processing architecture, and requests for optional client-side encryption or transparent data encryption remain open discussions.

hackernews · crtasm · Dec 18, 21:51 · [Discussion](https://news.ycombinator.com/item?id=50957839)

**Background**: Immich is a self-hosted, free and open-source photo and video backup application whose first version appeared in February 2022, offering mobile auto-backup, face recognition, semantic search, maps, and shared albums on your own server instead of a cloud provider. It is commonly described as an open-source alternative to Google Photos, and the project marked its first stable release with version 2.0.0 in October 2025. Because the server keeps photos as ordinary files on disk and does heavy processing server-side, it trades away end-to-end encryption for features like search and face grouping — a tradeoff users compare against alternatives such as Ente.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Immich">Immich - Wikipedia</a></li>
<li><a href="https://github.com/immich-app/immich">GitHub - immich-app/immich: High performance self-hosted ...Immich Is a Google Photos Alternative You Can Host YourselfGitHub - daemonless/immich: High performance self-hosted ...Top StoriesDownload Immich | ImmichImmich - WikipediaImmich: Self-hosted photo and video management with automatic ...</a></li>
<li><a href="https://github.com/immich-app/immich/discussions/33933">[Feature] Optional end-to-end encryption with per-user client ...</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly positive about the project, but the dominant thread was operational rather than feature-focused: one user argued Immich badly needs a "my spouse died and I'm not an IT person" mode, since backing up today involves stopping the container and writing custom shell scripts. Others defended the deliberate no-encryption design because unencrypted files on disk stay recoverable if the installation breaks, while a long-time user currently running the app over Tailscale noted that dropped connections are a recurring annoyance and asked for better remote-access and backup strategies; another user described maintaining a personal fork that adds better EXIF tag search and JXL thumbnail/DNG support.

**Tags**: `#self-hosted`, `#photo-management`, `#open-source`, `#release`, `#backup-strategy`

---

<a id="item-13"></a>
## [HMRC Hacked, 8.5 Million Victims Never Notified; ICO Reprimands](https://therecord.media/british-tax-agency-hacked-and-never-told-victims) ⭐️ 7.0/10

The UK's tax authority, HMRC, suffered a data breach affecting 8.5 million people but never informed the individuals whose data was stolen, instead receiving a reprimand from the Information Commissioner's Office (ICO) over its handling of the incident. The exposed data included callers' names, addresses, and the dates and times they contacted the agency. The case is a notable test of how a major government body applies UK GDPR's notification duties, since HMRC apparently judged the data too low-sensitivity to warrant informing the public rather than weighing how useful it would be to fraudsters. It raises questions about breach-disclosure accountability across the public sector, where agencies hold identity and contact metadata for millions of citizens. Reports indicate HMRC classified the leaked fields as low sensitivity and argued that notifying victims could itself cause distress, a position critics say inverts the risk logic at the heart of UK GDPR Article 34, which requires direct notification where a breach is likely to result in a high risk to individuals' rights and freedoms. The sanction was a reprimand rather than a fine, and commenters noted difficulty locating the full reprimand text on the ICO site.

hackernews · dp-hackernews · Dec 18, 18:20 · [Discussion](https://news.ycombinator.com/item?id=50955223)

**Background**: Under UK GDPR, organisations must report a personal data breach to the ICO within 72 hours if it is likely to result in a risk to individuals, and must additionally notify affected data subjects directly and without undue delay when the breach poses a high risk to their rights and freedoms. The risk assessment is explicitly framed around potential negative consequences for individuals rather than the inconvenience to the organisation. HMRC is the UK's tax, payments and customs authority and holds records on essentially every UK taxpayer, making its security posture a matter of public interest.

<details><summary>References</summary>
<ul>
<li><a href="https://ico.org.uk/for-organisations/report-a-breach/personal-data-breach/">UK GDPR data breach reporting (DPA 2018) | ICO</a></li>
<li><a href="https://www.gov.uk/government/publications/model-action-plan-for-responding-to-significant-data-breaches/model-action-plan-for-responding-to-significant-data-breaches-html">Model Action Plan for Responding to Significant Data Breaches ...</a></li>

</ul>
</details>

**Discussion**: Commenters pushed back hard on HMRC's framing, arguing that names, addresses and contact timestamps are precisely the metadata needed to run convincing HMRC-impersonation scams or unlawful targeted advertising, and that the agency appears to reason about data valuable to itself rather than to a scammer. Some compared HMRC unfavourably with the Canada Revenue Agency, noting its layered authentication (such as dual two-factor options) possibly tightened after a 2020 breach, and one flagged an unreported multi-day outage of the FCA developer portal.

**Tags**: `#security`, `#data-breach`, `#privacy`, `#government`, `#incident-response`

---

<a id="item-14"></a>
## [Anna's Archive Takedown Sparks Distributed Preservation Push](https://murugappan.com/long-live-annas-archive/) ⭐️ 7.0/10

A widely discussed Hacker News thread and accompanying blog post examine the takedown of shadow library Anna's Archive and the community's response. Commenters report that the site went offline after losing server access, and point to surviving options such as WeLib and Anna's Archive's existing torrents as paths to preserve the collection. Anna's Archive billed itself as the largest truly open library in human history, aggregating records from Z-Library, Sci-Hub, and Library Genesis, so its disappearance affects researchers, students, and readers who depend on open-access shadow libraries. The discussion highlights a broader shift toward resilient, censorship-resistant infrastructure, where preservation depends on distributed torrent seeding and mirror sites rather than a single host. According to commenters, the torrents themselves remain available, but finding a specific book inside the huge torrent bundles is currently very difficult or impossible, prompting proposals to split large torrents into smaller ones and build a healthy volunteer seeding cohort. Commenters also note that WeLib is still active, hosting all of Anna's Archive's material alongside its own collection.

hackernews · illo · Dec 18, 13:33 · [Discussion](https://news.ycombinator.com/item?id=50951237)

**Background**: Anna's Archive is an open-source search engine for shadow libraries, launched by a pseudonymous operator called Anna shortly after law enforcement efforts shut down Z-Library in 2022. It aggregated records from Z-Library, Sci-Hub, and Library Genesis (LibGen), among other sources, and presented itself as an open-data library. Like other shadow libraries, it has relied on rotating mirror domains and torrent distribution to stay reachable when individual hosts go down.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna's_Archive">Anna's Archive - Wikipedia</a></li>
<li><a href="https://annas-archive.gd/">annas-archive.gd</a></li>

</ul>
</details>

**Discussion**: Sentiment in the thread is sympathetic to the archive and focused on practical resilience, with commenters sharing working alternatives like WeLib and proposing volunteer-seeding and torrent-splitting strategies. Others mention having rushed to download books before the shutdown, while one commenter drew a literary parallel to a scene in Blood Meridian about erasing an original drawing.

**Tags**: `#digital-preservation`, `#copyright`, `#file-sharing`, `#censorship-resistance`, `#distributed-systems`

---

<a id="item-15"></a>
## [Cryptographers Urge Anthropic and OpenAI to Open Frontier Models for Vulnerability Research](https://t.me/zaihuapd/45860) ⭐️ 7.0/10

On December 11, a group of cryptography researchers published an open letter (cryptography-letter.ai) urging Anthropic and OpenAI to revise their usage policies and grant the cryptography community controlled access to frontier models for hunting weaknesses in cryptographic algorithms. The researchers argue that since attackers can simply use other models to find the same flaws, restricting defenders creates an advantage for attackers. The letter puts public pressure on the two leading AI labs over a core AI-safety dilemma: whether to restrict dual-use capability to prevent misuse, or to widen access so defenders are not outpaced. Its outcome could shape how frontier-model access policies are written for security research across the industry, and whether independent cryptographers can audit widely deployed encryption with the best available tools. The appeal is framed as conditional access for defenders rather than unrestricted release, and follows Anthropic's December 8 policy update banning Claude from developing "novel or improved methods to break widely used cryptography" or solving related mathematical problems. Neither company has publicly responded to the letter as of the summary, and the Telegram item contains no further technical detail on the proposed access mechanism.

telegram · zaihuapd · Dec 18, 11:28

**Background**: Anthropic and OpenAI jointly disclosed on December 5 that, while testing unreleased models, their researchers had separately found weaknesses in some of the cryptography protecting the internet. Anthropic then updated its usage policy to bar Claude from work aimed at breaking widely deployed encryption, citing misuse risk and noting that such research is normally the domain of governments and specialized experts. Cryptography researchers worry that broad restrictions also block legitimate defensive work such as auditing algorithms, which is why they are asking for vetted, controlled access.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/joint-statement-cryptography">Joint statement from Anthropic and OpenAI on recent advances ...</a></li>
<li><a href="https://www.politico.com/news/2026/12/08/anthropic-claude-ban-encryption-01199469">Anthropic bans Claude from work that could break encryption</a></li>
<li><a href="https://www.cnbc.com/2026/12/08/anthropic-claude-ai-cryptography.html">Anthropic restricts Claude AI models from being used to break ...</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#cryptography`, `#vulnerability research`, `#AI policy`, `#open access`

---

<a id="item-16"></a>
## [U.S. Investigates TP-Link Routers on National-Security Grounds](https://t.me/zaihuapd/45862) ⭐️ 7.0/10

U.S. authorities are assessing potential national-security risks posed by TP-Link routers and are reportedly considering a ban on their use in American homes and institutions. The investigation carries particular weight because TP-Link holds roughly 65% of the U.S. home and small-business router market and is a top-selling brand on Amazon. A potential restriction on TP-Link would directly affect a majority of American household and small-business networks, and it signals that networking hardware — not just telecom equipment from large vendors — is now squarely in the crosshairs of U.S. technology and supply-chain policy. It also sets a precedent that could reshape competition in the consumer networking market and prompt other vendors to reassess their manufacturing and corporate structures. The concerns are tied to TP-Link devices having been connected to network-attack incidents, and the company's equipment is also used by the Department of Defense and other federal agencies, which amplifies the security stakes. TP-Link was founded in China in 1996, and in 2022 its business was split from China's TP-LINK (普联技术), leaving the now U.S.-headquartered entity — a corporate separation that will likely be central to how the review unfolds.

telegram · zaihuapd · Dec 18, 12:36

**Background**: Routers are the gateway device in homes and small offices that direct all incoming and outgoing internet traffic, which is why they are an attractive target: a compromised router can be used to redirect, intercept, or monitor data. Unlike enterprise-grade networking gear from major vendors, consumer routers are usually cheap and rarely patched, making them a common weak point in botnet and attack campaigns. TP-Link is one of the world's largest consumer networking brands; its 2022 restructuring separated the U.S.-headquartered business from the Chinese entity that remains known as 普联技术, a distinction U.S. officials are likely to examine closely when assessing who ultimately controls the products.

**Tags**: `#national security`, `#networking hardware`, `#supply chain risk`, `#TP-Link`, `#technology policy`

---

<a id="item-17"></a>
## [Nvidia Tells Cloud Partners to Vet Downstream Customers and Report Suspected Export Violations](https://thenextweb.com/news/nvidia-neoclouds-export-controls-vet-downstream-customers-cnbc) ⭐️ 7.0/10

Nvidia is now instructing cloud providers that rent out its chips to vet the end users behind their direct customers and to report suspected export-control violations, with requests to produce vetting records. The guidance (reported by CNBC and relayed by The Next Web) follows US rules that took effect on November 19 restricting Chinese firms' remote access to advanced AI chips. Nvidia is pushing the burden of export-control due diligence onto neoclouds, effectively creating a know-your-customer regime for AI compute worldwide. This directly shapes how global AI compute is procured and puts smaller cloud operators without compliance teams at real risk, while drawing attention to the gap between corporate compliance posture and Nvidia's own public statements. Under the new rules, data centers, foreign foundries and chip exporters must perform robust due diligence on customers, including any direct or indirect ownership or control by persons in Country Group D:5 or Macau. The scrutiny extends beyond immediate customers to downstream users, a step that contrasts with Jensen Huang's December 3 Senate testimony that chipmakers have almost no way of knowing who is using a chip several layers down the supply chain.

telegram · zaihuapd · Dec 18, 14:24

**Background**: The US Bureau of Industry and Security (BIS) closed a long-standing "remote access" gap with an interim final rule: previously, export controls covered shipping a chip to a restricted destination, but not letting a restricted end user rent equivalent compute remotely through a cloud. The rule extends chip-based controls to data centers worldwide serving covered customers, revives targeted licensing requirements for parts of Southeast Asia and Brazil, and tightens the foundry pathway — in substance imposing a services-style KYC regime that BIS had long declined to adopt. A separate Remote Access Security Act, already passed by the House, would expressly authorize BIS to control remote access through network or cloud connections.

<details><summary>References</summary>
<ul>
<li><a href="https://www.federalregister.gov/documents/2026/11/19/2026-23529/addressing-remote-access-to-advanced-semiconductors">Addressing Remote Access to Advanced ... - Federal Register</a></li>
<li><a href="https://www.kirkland.com/publications/kirkland-alert/2026/11/bis-closes-the-remote-access-gap">BIS Closes the “Remote Access” Gap: New Interim Final Rule ...</a></li>
<li><a href="https://www.hklaw.com/en/insights/publications/2026/11/controls-in-the-cloud-bis-extends-export-controls">Controls in the Cloud: BIS Extends Export Controls on ...</a></li>

</ul>
</details>

**Tags**: `#export-controls`, `#nvidia`, `#ai-chips`, `#geopolitics`, `#cloud-computing`

---