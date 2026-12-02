---
layout: default
title: "Horizon Summary: 2026-12-02 (EN)"
date: 2026-12-02
lang: en
---

> From 28 items, 12 important content pieces were selected

---

1. [NSA Urges Immediate Shift to Post-Quantum Cryptography for National Security Systems](#item-1) ⭐️ 8.0/10
2. [Simon Willison Argues Code-Driven AI Illustrations Beat Image Models for Design Assets](#item-2) ⭐️ 8.0/10
3. [Astral's ty Python type checker reaches 1.0 with production recommendation](#item-3) ⭐️ 8.0/10
4. [AT Protocol launches Spaces public beta for private, group-scoped data](#item-4) ⭐️ 8.0/10
5. [Amazon Reportedly Launches Ergo, a 1.1T-Parameter Open-Weight Model on Bedrock](#item-5) ⭐️ 8.0/10
6. [OpenAI reportedly launches GPT-6 Cyber security model with Daybreak Red access](#item-6) ⭐️ 8.0/10
7. [DeepMind releases CellGemma, a Gemma model for predicting cellular perturbation responses](#item-7) ⭐️ 7.0/10
8. [Nscale Leases ~$3B of GPU Capacity to Tencent and ByteDance](#item-8) ⭐️ 7.0/10
9. [Microsoft Outlook, Teams and Copilot hit by 12-hour global outage](#item-9) ⭐️ 7.0/10
10. [CAS institute sets 1 Tbps domestic laser communication record](#item-10) ⭐️ 7.0/10
11. [Malicious EXE Files Disguised as Wallpapers Found on Wallpaper Engine Workshop](#item-11) ⭐️ 7.0/10
12. [Xiaomi Releases Xiaomi-Robotics-U1 Embodied Multiview Generation and Editing Model](#item-12) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [NSA Urges Immediate Shift to Post-Quantum Cryptography for National Security Systems](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ⭐️ 8.0/10

The NSA published a press release advising owners, operators, and vendors of National Security Systems (NSS) to immediately accelerate their transition to post-quantum cryptography (PQC), warning that delaying modernization exposes sensitive information, raises costs, and disrupts critical mission systems. The advisory stops short of declaring current public-key algorithms broken, framing the move as a transition that must be prioritized now rather than an emergency stop-use order. Because NSS requirements cascade down to commercial vendors and government suppliers, the advisory effectively pulls forward PQC deadlines across the whole procurement chain, following earlier rules that all new commercial NSS must support quantum-resistant algorithms starting in 2027 and that legacy systems be phased out by 2030. It signals that the US government now treats quantum migration as an operational priority with budget and compliance consequences, not a long-horizon research topic. The primary rationale given is the "harvest now, decrypt later" threat — adversaries collecting encrypted data today to decrypt once a cryptographically relevant quantum computer exists — rather than any evidence of an imminent RSA/ECDSA break, and the release offers no new technical assessment or timeline. Under the NSA-promoted CNSA 2.0 suite, only AES-256, SHA-384 and SHA-512 remain permitted as classical algorithms, with everything older deprecated.

hackernews · intunderflow · Dec 2, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50730738)

**Background**: Post-quantum cryptography refers to cryptographic algorithms designed to remain secure against attacks by both classical and quantum computers; the concern is that a sufficiently large quantum computer running Shor's algorithm could break RSA and elliptic-curve cryptography, which underpin most of today's TLS, code signing and identity systems. NIST finalized its first PQC standards in 2024 — ML-KEM for key encapsulation and ML-DSA and SLH-DSA for digital signatures — which are expected to form the foundation of most deployments. PQC algorithms typically require larger keys and ciphertexts than the pre-quantum public-key algorithms they replace, which is one reason migration takes years of inventory, testing and re-engineering.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post-Quantum Cryptography ...</a></li>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC</a></li>
<li><a href="https://docs.paloaltonetworks.com/network-security/quantum-security/administration/quantum-security-concepts/the-quantum-computing-threat">The Quantum Computing Threat - Palo Alto Networks</a></li>

</ul>
</details>

**Discussion**: Commenters broadly read the advisory as a "where there's smoke there's fire" signal that should accelerate PQC adoption, while stressing that the language is "transition" and "must prioritize implementation" rather than an instruction to immediately stop using non-PQC algorithms — so it is not an RSA/ECDSA break announcement. Several criticized the lack of technical detail behind the urgency, with the most cited rationale being harvest-now-decrypt-later rather than any foreseeable break, and one reader noted CNSA 2.0 permits only AES-256 and SHA-384/512 among classical algorithms, while another questioned the assumption that PQC is inherently stronger than long-battle-tested existing cryptography.

**Tags**: `#post-quantum cryptography`, `#NSA`, `#cybersecurity`, `#cryptography`, `#quantum computing`

---

<a id="item-2"></a>
## [Simon Willison Argues Code-Driven AI Illustrations Beat Image Models for Design Assets](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 8.0/10

In a post published on November 28, 2026, Simon Willison argued that having an LLM generate illustrations as code (SVG, HTML/canvas, or even Blender/FreeCAD scripts) is often a better bet than text-to-image models for explanatory diagrams, editable poster designs, UI components, visualizations and game assets. The post sparked a substantive Hacker News debate about whether the output is actually good, and Willison later clarified that his real point was how striking it is that Anthropic ships no text-to-image model at all yet still serves business design needs. The argument reframes what "AI design tooling" should optimize for: not photo-realistic pixels but assets that are editable, diffable, version-controllable and re-runnable, which matters to developers and designers who need brand-consistent, tweakable output rather than a one-shot image. It also highlights a notable strategic divergence among frontier labs, since Anthropic's lack of an image model has not visibly hurt Claude's adoption for business visual work. Willison's case rests on practicality rather than aesthetics: code output can be edited, iterated on and regenerated deterministically, and works well for structured artifacts like diagrams, posters, UI and 3D parameterized models, though it concedes that image models still win on some purely pictorial tasks. Commenters noted that the generated results can still look distinctly "LLM-made" (one compared it to the generic art now common on restaurant menus), and that code-driven approaches are strongest when the model has something verifiable to target.

hackernews · gmays · Dec 2, 01:56 · [Discussion](https://news.ycombinator.com/item?id=50724017)

**Background**: Text-to-image models such as ChatGPT's image generation, Google's Nano Banana (Gemini's image model) and Midjourney produce raster images — a grid of pixels that is hard to edit precisely or reproduce exactly. Code-driven generation instead asks a coding LLM (like Claude or GPT) to write SVG markup, HTML/CSS, JavaScript canvas code or a Python script for tools like Blender and FreeCAD, so the "illustration" is a text file that can be re-run, adjusted and versioned like any other source code. Simon Willison is a well-known developer, co-creator of Django and author of Datasette, who writes frequently about practical LLM use on his blog simonwillison.net.

<details><summary>References</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/">Code-driven AI illustrations are more useful than images from ...</a></li>
<li><a href="https://explainx.ai/blog/code-driven-ai-illustrations-svg-vs-image-models-willison-gemini-4-neon-november-2026">Code-Driven AI Illustrations: SVG vs Image Models - explainx.ai</a></li>

</ul>
</details>

**Discussion**: Sentiment was mixed but engaged: jjcm, who left Figma to build an image-model-based UI design tool, agreed the output is editable but questioned whether it is good ("would you want that parrot on a t-shirt?"), arguing LLMs flounder without a verifiable objective; jillesvangurp reported that ChatGPT could drive Darktable and Photoshop directly with reasoned, mask-aware edits; bambax said the results still look like typical LLM imagery but praised code output for 3D work in Blender/FreeCAD; and EdwardDiego highlighted a concrete win — correct macrons in "kākāpō" — showing code handles typographic detail that image models often mangle.

**Tags**: `#AI`, `#LLMs`, `#generative-AI`, `#design-tools`, `#code-generation`

---

<a id="item-3"></a>
## [Astral's ty Python type checker reaches 1.0 with production recommendation](https://simonwillison.net/2026/Dec/1/ty/) ⭐️ 8.0/10

Astral released ty 1.0, an extremely fast Python type checker and language server written in Rust, and now explicitly recommends it for production use. The announcement highlights that ty has become the default and most widely-deployed type checker at OpenAI, where migrating to it produced a median 24x speedup and a 73% reduction in peak memory usage across millions of lines of critical Python code. Type checking is a core part of modern Python workflows, and a Rust-based implementation that is dramatically faster and lighter than incumbent tools can make strict typing practical even on very large codebases. The OpenAI adoption gives Astral strong production validation, strengthening its position alongside its existing uv and Ruff tools as a near-complete Rust-powered Python toolchain. ty is both a type checker and a language server, and its built-in Django support requires the separate django-types package to be installed. That package is a fork of django-stubs that removes the mypy plugin dependency so that non-mypy checkers such as pyright and ty work better with Django's dynamic patterns.

rss · Simon Willison · Dec 1, 21:53

**Background**: Python's type hints (PEP 484) are optional annotations that tools can use to catch type errors before runtime, but the annotations are not enforced by the interpreter itself — a separate static type checker must analyze the code. The long-standing incumbents are mypy, the original reference implementation written in Python, and Pyright, Microsoft's Node.js-based checker. Because these tools are slow on large projects, Astral — the team behind the uv package manager and the Ruff linter and formatter — built ty in Rust to make type checking fast enough to run continuously in editors and CI.

<details><summary>References</summary>
<ul>
<li><a href="https://astral.sh/blog/ty-1.0">ty 1.0: an extremely fast Python type checker and language server</a></li>
<li><a href="https://docs.astral.sh/ty/">ty - docs.astral.sh</a></li>
<li><a href="https://pypi.org/project/django-types/">django-types · PyPI</a></li>

</ul>
</details>

**Tags**: `#python`, `#type-checking`, `#astral`, `#developer-tooling`, `#django`

---

<a id="item-4"></a>
## [AT Protocol launches Spaces public beta for private, group-scoped data](https://simonwillison.net/2026/Dec/1/at-protocol-spaces/) ⭐️ 8.0/10

AT Protocol, the open protocol and network behind Bluesky, has launched a public beta of Spaces, adding a way for users to publish private or selectively shared data on a network that until now has been entirely public and widely mirrored. The data still lives on the user's own Personal Data Server (PDS) — most commonly the free Bluesky-hosted bsky.social — but it can now be attached to a "space", a group whose members are granted permission to read those records. This is a substantial architectural expansion for a widely used open social network: AT Protocol's public-by-default, fully mirrorable design had long been cited as a blocker for privacy-sensitive applications. Spaces turns the protocol into a platform where developers can build journals, private communities and group-scoped apps ranging from a handful of people to millions, without abandoning user-controlled hosting. The atproto team frames Spaces as more of a platform primitive for developers than an end-user feature, and it is still in beta, so tooling and client support are likely to be thin at launch. Notably, the privacy model is access-control based — the data remains hosted on each member's own PDS rather than being moved to a central private store.

rss · Simon Willison · Dec 1, 20:48

**Background**: AT Protocol (Authenticated Transfer Protocol, or atproto) is an open, decentralized protocol for self-authenticating social data, and it is the technical foundation of Bluesky and the wider ecosystem of interoperable apps known as the ATmosphere. Every account's posts and records are stored in a signed repository hosted on a Personal Data Server (PDS), which handles storage and authenticated account operations; Bluesky's free bsky.social is by far the most popular PDS, though self-hosting is supported. Because these repositories are relayed, indexed and mirrored across the public network, everything published on atproto has historically been public and globally readable. Spaces introduces a permission layer so a PDS can hold data that only members of a defined group are allowed to read.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/AT_Protocol">AT Protocol</a></li>
<li><a href="https://dallol.observer/2026/09/25/what-is-a-pds-in-at-protocol-personal-data-servers-explained/">What Is a PDS in AT Protocol? Personal Data Servers Explained</a></li>
<li><a href="https://atproto.com/guides/self-hosting">Self-hosting - AT Protocol</a></li>

</ul>
</details>

**Tags**: `#at-protocol`, `#bluesky`, `#decentralized-social`, `#privacy`, `#protocol-design`

---

<a id="item-5"></a>
## [Amazon Reportedly Launches Ergo, a 1.1T-Parameter Open-Weight Model on Bedrock](https://pasqualepillitteri.it/en/news/38315/amazon-launches-ergo-open-weights-model-1-1-trillion-parameters) ⭐️ 8.0/10

Amazon reportedly announced Ergo on December 1 at its re:Invent conference, its first self-developed open-weight model, featuring a 1.1-trillion-parameter mixture-of-experts (MoE) architecture that activates 55 billion parameters per token. The model is said to be live on Amazon Bedrock at $1 per million input tokens and $3 per million output tokens. If confirmed, this would make Amazon the first major US hyperscaler to ship a frontier-scale open-weight flagship model, giving enterprises a domestic alternative to Chinese open-weight models at a time when US policymakers are weighing restrictions on them. It also puts direct pressure on the pricing of both Chinese open models and closed US APIs, particularly for cost-sensitive coding workloads. Amazon claims Ergo ranks first or second among open-weight models, trailing only Moonshot's Kimi and still behind closed models from OpenAI and Anthropic, while coding costs are reportedly one-tenth of Claude Opus 5.5 and 10% cheaper than Kimi K3.1 Pro. The report is a brief single-source snippet with no published license terms, benchmark tables, context window or independent verification, so the performance and pricing figures should be treated as unconfirmed.

telegram · zaihuapd · Dec 2, 02:00

**Background**: A mixture-of-experts (MoE) model splits its parameters into many specialized sub-networks and routes each token to only a few of them, so a 1.1-trillion-parameter model can run at roughly the cost of a 55-billion-parameter dense model — this is the same design family used by many recent flagship models. "Open-weight" is not the same as "open-source": it means the trained parameters are published and can be downloaded and run, while training code, training data and often the license remain restricted, which determines whether a company may redistribute the model or ship products built on it. Amazon Bedrock, launched in 2023, is AWS's fully managed service that exposes foundation models from multiple providers through a unified API; re:Invent is AWS's annual customer conference, where it typically unveils its major AI and cloud announcements.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Amazon_Bedrock">Amazon Bedrock - Wikipedia</a></li>
<li><a href="https://www.promptquorum.com/local-llms/open-weight-vs-open-source-ai-models">Open Weight vs Open Source AI Models 2026: Key Differences</a></li>

</ul>
</details>

**Tags**: `#AI`, `#open-weight models`, `#Amazon`, `#MoE`, `#AWS Bedrock`

---

<a id="item-6"></a>
## [OpenAI reportedly launches GPT-6 Cyber security model with Daybreak Red access](https://t.me/zaihuapd/45502) ⭐️ 8.0/10

A Telegram tech channel reports that OpenAI has released GPT-6 Cyber, a security-focused frontier model that it claims delivers major progress in security research with stronger capabilities and better alignment. According to the post, the model powered the Linux kernel research disclosed yesterday and is already being used by security teams at Mozilla, Palo Alto Networks, and Cisco, with access currently limited to select 'Daybreak Red' customers and slated for gradual expansion. If accurate, this would be a frontier-model release that pairs claimed safety/alignment gains with immediate real-world defensive adoption at major Linux, browser, and network-security organizations, rather than a purely benchmark-driven launch. It also signals a pattern of AI vendors shipping powerful cyber-capable models behind gated, vetted-access programs, which will shape how both defenders and attackers can obtain such capabilities. The report gives no benchmarks, model card, parameter details, or pricing, and comes from a single aggregator channel with no independent confirmation, so the 'GPT-6 Cyber' naming and capability claims should be treated as unverified. OpenAI does operate a Trusted Access for Cyber program called Daybreak with Blue and Red tiers, available through the Codex app, CLI, and API, which matches the 'Daybreak Red' detail in the post.

telegram · zaihuapd · Dec 2, 02:10

**Background**: In AI, 'alignment' refers to steering a model's goals and behavior toward human intentions, values, and safety rules, so a claim of 'better alignment' means the model is supposedly less likely to pursue unintended or harmful objectives. OpenAI's Daybreak program is a gated access scheme for cyber defense: eligible organizations are vetted and then granted specialized cyber models through tiers such as Daybreak Blue and Daybreak Red, and API access must be enabled in a named (non-default) project after approval. Security-focused model releases are closely watched because the same capabilities that help defenders audit kernels or find vulnerabilities can also be repurposed for offensive work, which is why vendors restrict distribution.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/daybreak/">Daybreak: Frontier Intelligence for Cyber Defense | OpenAI</a></li>
<li><a href="https://help.openai.com/en/articles/20001258-openai-daybreak-trusted-access-for-cyber-overview">OpenAI Daybreak - Trusted Access for Cyber overview</a></li>
<li><a href="https://en.wikipedia.org/wiki/AI_alignment">AI alignment - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#AI safety`, `#security research`, `#frontier models`, `#model release`

---

<a id="item-7"></a>
## [DeepMind releases CellGemma, a Gemma model for predicting cellular perturbation responses](https://deepmind.google/models/gemma/cellgemma/) ⭐️ 7.0/10

DeepMind introduced CellGemma, a model in the Gemma family built to accelerate the discovery of new cancer therapies by predicting how cells respond to perturbations such as chemical compounds, cytokines, genetic edits, and clinical conditions. The release presents CellGemma alongside comparisons to other perturbation-prediction models, and it quickly became a major discussion topic on Hacker News with roughly 517 points and 108 comments. If perturbation-response prediction works reliably, it could let researchers prioritize experiments and hypotheses computationally instead of running every wet-lab assay, which would meaningfully speed up drug discovery and functional genomics. The release also lands in the middle of an active debate over whether foundation models in this space actually outperform simple statistical baselines, so it shapes expectations for the whole AI-for-biology field. CellGemma is an LLM-style model fine-tuned for perturbation prediction, and according to community reading of the paper it can supply mean expression values for different contexts within its context window, which critics argue gives it an advantage that some comparison models do not receive as input. The broader caveat raised is methodological: several competing models in the comparison reportedly fail to beat a simple mean-shift baseline, complicating claims of across-the-board progress.

hackernews · estebandalelr · Dec 2, 08:41 · [Discussion](https://news.ycombinator.com/item?id=50726701)

**Background**: Perturbation-response prediction is a long-standing goal in computational biology: given a cell and a intervention — a drug, a cytokine, a CRISPR knockout — predict how gene expression will change. Recent work has applied foundation models trained on large single-cell gene-expression atlases to this task, but published benchmarks have produced contradictory conclusions about whether these models genuinely beat simple baselines. Gemma is Google DeepMind's family of open lightweight models, and CellGemma extends that lineage into the biology domain.

<details><summary>References</summary>
<ul>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC13557097/">A systematic comparison of single-cell perturbation response ...</a></li>
<li><a href="https://www.biorxiv.org/content/10.64898/2026.02.18.706454v1">Foundation Models Improve Perturbation Response Prediction</a></li>
<li><a href="https://www.cell.com/cell/fulltext/S0092-8674(26)00921-9">Predicting cellular responses to perturbation across diverse ...</a></li>

</ul>
</details>

**Discussion**: Commenters were notably expert and skeptical rather than hyped: one reader pointed out that many comparison models fail to beat a mean-shift baseline and that CellGemma is effectively advantaged by having mean expression available in context, while another argued that high-level predictive approaches rest on layers of assumptions about cell biology we barely understand. A more positive view held that the model's near-term value lies in interpreting -omics experiments — quickly judging whether an observed effect maps to known biology or signals something genuinely new.

**Tags**: `#AI for Science`, `#Computational Biology`, `#DeepMind`, `#Drug Discovery`, `#LLM Applications`

---

<a id="item-8"></a>
## [Nscale Leases ~$3B of GPU Capacity to Tencent and ByteDance](https://t.me/zaihuapd/45506) ⭐️ 7.0/10

UK-based AI cloud provider Nscale has signed undisclosed leases with Tencent and ByteDance for at least 30MW of GPU capacity, which the Financial Times estimates is worth roughly $3 billion. Tencent is taking 6,000 Nvidia GB300 GPUs at Nscale's Indonesia site — half of that site's initial 24MW capacity, with delivery in early 2027 — while ByteDance is a customer at Nscale's Iceland and Norway sites. The deal shows Chinese hyperscalers increasingly routing AI training and inference capacity through third-country neoclouds to work around tightening US chip restrictions, and it makes Nscale a notable new entrant in the global GPU-rental market. Because these leases now fall under US export-licensing rules that took effect November 19, the contracts also serve as an early test case for how far Washington will let such cross-border arrangements proceed. Tencent's 6,000 GB300s account for half of the Indonesia site's initial 24MW build-out, and delivery is not expected until early 2027, so the capacity will not come online soon. The leases are now under review by US authorities, meaning approval — or denial — under the new licensing regime could materially change the economics and timing of the arrangement.

telegram · zaihuapd · Dec 2, 05:34

**Background**: Nscale is a London-headquartered company founded in 2024 that builds data centers and GPU cloud infrastructure across the US, Europe and Asia; such GPU-rental providers are often called "neoclouds." The Nvidia GB300 is part of Nvidia's Blackwell Ultra generation, a rack-scale platform designed for large-scale AI training and inference. US export controls restrict the sale of advanced AI chips to China, and the new rules effective November 19 extend licensing requirements to transactions in which chips located abroad are rented out to Chinese customers.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Nscale">Nscale - Wikipedia</a></li>
<li><a href="https://www.nvidia.com/en-us/data-center/gb300-nvl72/">NVIDIA GB300 NVL72</a></li>

</ul>
</details>

**Tags**: `#AI infrastructure`, `#GPU compute`, `#export controls`, `#Nvidia`, `#data centers`

---

<a id="item-9"></a>
## [Microsoft Outlook, Teams and Copilot hit by 12-hour global outage](https://t.me/zaihuapd/45509) ⭐️ 7.0/10

On November 13, Microsoft Outlook, Teams and Copilot remained down for more than 12 hours in a worldwide outage that disrupted communications for enterprises and government agencies. Microsoft attributed the incident to a server-side problem, said it found no evidence of malicious activity, and reported that it had widened its remediation efforts and was seeing signs of recovery. Outlook and Teams are foundational communication infrastructure for many organizations, so a multi-hour global outage cascades into daily operations — this time hitting government agencies in Australia, Japan and the US, blocking email at exchange operator Euronext, and forcing Taiwanese financial institutions to confirm trades by fax. It is the second major Microsoft 365 disruption this year, reinforcing cloud-reliability and business-continuity concerns for IT teams everywhere. Microsoft has not published a detailed root-cause explanation, describing the trigger only as a server issue with no sign of a cyberattack, and the full scope of affected tenants and any SLA credits remain unclear. The incident is operationally notable because it simultaneously degraded email, chat and the Copilot assistant, leaving many organizations with no in-suite fallback.

telegram · zaihuapd · Dec 2, 07:30

**Background**: Microsoft 365 is a cloud subscription bundle that includes Exchange Online (which powers Outlook email), Teams chat and meetings, and the Copilot AI assistant, all hosted in Microsoft's own data centers rather than on customer premises. Because these services share underlying identity, networking and storage infrastructure, a fault in one layer can degrade several products at once. Microsoft publishes service-level agreements (SLAs) that promise a certain monthly uptime percentage and provide for credits when that target is missed, which is why customers typically ask about SLA compensation after an outage of this length.

<details><summary>References</summary>
<ul>
<li><a href="https://csp.zerone.com.tw/News/3a38cc1f-057b-49f3-9941-6c186a373a73/【零壹科技公告】微軟+Microsoft+365+全球服務異常事件與+SLA+補償機制說明+(2026/11/13)">【零壹科技公告】微軟 Microsoft 365 全球服務異常事件與 SLA 補償機...</a></li>
<li><a href="https://www.microsoft.com/licensing/docs/view/service-level-agreements-sla-for-online-services">Licensing Resources and Documents - microsoft.com</a></li>

</ul>
</details>

**Tags**: `#Microsoft 365`, `#Outage`, `#Cloud Reliability`, `#Enterprise Software`, `#Incident`

---

<a id="item-10"></a>
## [CAS institute sets 1 Tbps domestic laser communication record](https://www.ithome.com/1/035/627.htm) ⭐️ 7.0/10

The Aerospace Information Research Institute of the Chinese Academy of Sciences (CAS), working with multiple partners, completed an ultra-high-speed laser communication experiment at the Miyun station of China's Remote Sensing Satellite Ground Station, achieving a peak downlink rate of 1 Tbps, which the institute says is a new domestic record. The trial sustained hour-level stable, zero-error transmission with efficiency held above 95% even under strong atmospheric turbulence. A 1 Tbps optical downlink represents roughly an order-of-magnitude leap over conventional radio-frequency satellite links, which matters for moving the enormous data volumes produced by high-resolution remote-sensing satellites and for the proposed 6G-era satellite networks. Demonstrating hour-long stability in turbulent atmosphere rather than a brief laboratory burst is what moves free-space laser links closer to operational ground-segment use. The reported figures cover the downlink peak rate, hour-level zero-error operation and >95% transmission efficiency, but the public summary does not disclose the link budget, modulation and coding scheme, aperture size, distance, or the specific adaptive-optics and turbulence-mitigation techniques used. Ground-to-satellite optical links are also highly weather-dependent, since clouds and fog can block the beam entirely.

telegram · zaihuapd · Dec 2, 10:40

**Background**: Free-space optical communication (FSO) transmits data by modulating a laser or other light beam through the air or vacuum instead of an optical fiber, offering very high bandwidth with a narrow, hard-to-intercept beam. Its weak point is the atmosphere: turbulence causes intensity fluctuations and phase distortion (scintillation), which can corrupt the signal, so adaptive optics, precise pointing and tracking, and robust coding are needed to keep bit errors at zero. China's remote-sensing ground stations receive data from Earth-observation satellites, whose growing sensor resolution makes radio-frequency downlinks a bottleneck.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Free-space_optical_communication">Free-space optical communication - Wikipedia</a></li>
<li><a href="https://www.sciencedirect.com/topics/physics-and-astronomy/free-space-optical-communication">Free-Space Optical Communication - an overview ...</a></li>

</ul>
</details>

**Tags**: `#laser communication`, `#satellite networks`, `#6G`, `#space technology`, `#optical communications`

---

<a id="item-11"></a>
## [Malicious EXE Files Disguised as Wallpapers Found on Wallpaper Engine Workshop](https://www.bilibili.com/video/av117715910007539/) ⭐️ 7.0/10

An anonymous tip claims that Wallpaper Engine's Steam Workshop has been infiltrated across all its categories, with some entries that look like scene or video wallpapers actually delivering EXE executables after download. The tipster says these entries are being boosted with fake positive reviews and awards, and warns users to be especially wary of items labeled "4K 60FPS." Wallpaper Engine has tens of millions of Steam users who routinely subscribe to Workshop items with little scrutiny, so a malware campaign hiding inside normal-looking wallpapers can reach a very large audience. It also highlights how user-generated content platforms remain an attractive supply-chain vector when trust signals like reviews and awards can be gamed. The report is brief and offers no technical analysis — no hashes, file names, or affected item IDs are given — and it is unclear whether the malicious executables are the wallpapers themselves or bundled droppers. The practical takeaway is to avoid Workshop items that prompt for or ship standalone .exe files, since legitimate Wallpaper Engine wallpapers are normally scene (.pkg) or video files loaded by the app itself.

telegram · zaihuapd · Dec 2, 11:06

**Background**: Wallpaper Engine is a Windows (and Android) application released in 2016 that lets users set animated and interactive wallpapers, and it has over 27 million users on Steam. Its Workshop lets community members upload and share wallpapers, which other users subscribe to and download directly through Steam. Steam Workshop is Valve's user-generated content hub where players submit, rate, and download mods and other content for games and apps, and its review and award systems are normally used as signals of quality.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Wallpaper_Engine">Wallpaper Engine - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Steam_Workshop">Steam Workshop</a></li>
<li><a href="https://www.wallpaperengine.io/en">Wallpaper Engine: Animated Wallpapers on Windows</a></li>

</ul>
</details>

**Tags**: `#security`, `#malware`, `#supply-chain`, `#Wallpaper Engine`, `#Steam Workshop`

---

<a id="item-12"></a>
## [Xiaomi Releases Xiaomi-Robotics-U1 Embodied Multiview Generation and Editing Model](https://card.weibo.com/article/m/show/id/2309405371737000247323) ⭐️ 7.0/10

On December 2, Xiaomi released Xiaomi-Robotics-U1, an embodied AI model that unifies multiview generation and editing in a single model, supporting five operation types: transfer, replacement, addition, removal, and movement. Xiaomi claims the model scored highest on its self-built benchmark in overall score, instruction following, and multiview consistency, and that training Xiaomi-Robotics-1 on its edited data raised average success across five tasks in unseen environments from 11.1% to 82.2% when only 1–8 hours of real demonstrations per task were available. Robot imitation learning is bottlenecked by the cost of collecting real demonstrations, so a model that can synthesize and controllably edit consistent multiview training data could sharply reduce data requirements for embodied policies. If the reported gains hold up, this kind of data-engine approach would be directly relevant to anyone building general-purpose manipulation robots, and it signals Xiaomi's push into embodied AI foundation models. A single natural-language instruction can simultaneously modify what the robot's head camera and both wrist cameras observe, producing cross-view-consistent edits rather than independent per-image changes. The headline 11.1% to 82.2% result is measured on Xiaomi's own benchmark and five self-defined tasks, and the release so far offers no independent validation or peer-reviewed evaluation.

telegram · zaihuapd · Dec 2, 11:42

**Background**: Modern robot manipulation policies are often trained by imitation learning, where a human teleoperates the robot to collect demonstration trajectories; these setups typically record synchronized video from a head-mounted camera and two wrist cameras to capture both global scene context and fine-grained gripper motion. Because real demonstrations are slow and expensive to collect, researchers increasingly use generative models to synthesize or augment training data, and the hard part is keeping the multiple camera views physically consistent so the generated footage looks like a plausible robot trajectory. Xiaomi-Robotics-U1 targets exactly this: generating robot-view scenes from robot state and editing them along controllable dimensions such as object replacement or movement, then using the edited data to train the downstream policy Xiaomi-Robotics-1.

<details><summary>References</summary>
<ul>
<li><a href="https://phemex.com/news/article/xiaomi-launches-first-general-embodied-multiview-generation-editing-model-for-robotics-105397">Xiaomi Launches First General Embodied Multi-View Generation ...</a></li>
<li><a href="https://github.com/XiaomiRobotics/Xiaomi-Robotics-U1/blob/main/">GitHub - XiaomiRobotics/Xiaomi-Robotics-U1: Controllable ...</a></li>
<li><a href="https://finance.biggo.com/news/63d4bbe0-fca5-4042-b743-a948c553791e">Xiaomi Unveils First General-Purpose Multi-View Embodied ...</a></li>

</ul>
</details>

**Tags**: `#robotics`, `#embodied AI`, `#multiview generation`, `#multimodal models`, `#Xiaomi`

---