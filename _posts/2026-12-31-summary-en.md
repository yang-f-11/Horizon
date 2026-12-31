---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

> From 31 items, 11 important content pieces were selected

---

1. [Ladybird browser engine ships its first Windows alpha build](#item-1) ⭐️ 8.0/10
2. [Eight Tech Giants Back NIST Post-Quantum Cryptography Migration](#item-2) ⭐️ 8.0/10
3. [NIST Crypto Transitions Page Sets Deprecation Deadlines for RSA and ECC](#item-3) ⭐️ 7.0/10
4. [A visual, intuitive guide to how large language models work](#item-4) ⭐️ 7.0/10
5. [USB-C's Hidden Failure Modes: Missing Resistors and Silent Incompatibility](#item-5) ⭐️ 7.0/10
6. [40C3 Talk Fingerprints Terminal Emulators via Crafted Escape Sequences](#item-6) ⭐️ 7.0/10
7. [NYT Reports SpaceX Used Anthropic's Claude to Train xAI's Grok](#item-7) ⭐️ 7.0/10
8. [Rust-based standalone WeChat client reimplements native protocol](#item-8) ⭐️ 7.0/10
9. [Xiaomi Releases Xiaomi-Robotics-U1 Embodied Multi-View Generation and Editing Model](#item-9) ⭐️ 7.0/10
10. [China Issues First Mandatory National Standard for L2 Driver Assistance, Effective 2027](#item-10) ⭐️ 7.0/10
11. [UK to Ban Under-16s from Major Social Media Starting 26 May 2027](#item-11) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [Ladybird browser engine ships its first Windows alpha build](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

The Ladybird browser initiative has released an alpha build for Windows, extending its from-scratch engine beyond the macOS and Linux alphas it already offered. The project is an independent, non-Chromium browser engine developed by a non-profit and funded entirely through donations. Windows is where most desktop users and application developers live, so this port substantially widens Ladybird's potential reach and makes it a more realistic candidate as an embedding engine for app frameworks. With almost the entire browser market running on Chromium (Blink), WebKit or Gecko, a viable independent engine is widely seen as important for web standards competition and for reducing dependence on a single vendor. This is an early alpha, not a finished product, and the project is prioritizing correctness and web-standard compliance over raw speed at this stage. Ladybird is licensed under BSD 2-Clause, is backed by a 501(c)(3) non-profit with sponsors including Cloudflare, FUTO, Shopify, Proton and 37signals, and explicitly promises no default search deals or other user monetization. Community testers report memory figures like 112MB on an empty first launch, roughly 570MB with YouTube playing, and about 1.5GB across five or six heavy sites, with memory dropping quickly once tabs are closed.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**Background**: A browser engine is the core component that turns HTML, CSS and JavaScript into what you actually see on screen; Chrome and Edge use Blink (a fork of WebKit), Safari uses WebKit, and Firefox uses Gecko. Because those engines are effectively the only ones left, many developers and standards advocates worry about single-vendor influence over the web platform, and about embedding options — most desktop apps that render web content use Chromium Embedded Framework (CEF) or platform webviews such as WebView2 and WKWebView. Ladybird began as a component of the SerenityOS hobby operating system before being spun out into its own non-profit initiative to build a fully independent engine from scratch.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Ladybird_(web_browser)">Ladybird (web browser) - Wikipedia</a></li>
<li><a href="https://ladybird.org/">Ladybird</a></li>
<li><a href="https://en.wikipedia.org/wiki/Browser_engine">Browser engine - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Chromium_Embedded_Framework">Chromium Embedded Framework - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters are broadly enthusiastic: several call Ladybird the first non-Chromium engine genuinely well suited to embedding, citing small runtime size, good APIs and a permissive license, and predict Electron/Tauri-style frameworks adopting it. One user reports some canvas-heavy sites and a WASM musical instrument running roughly 50–100ms slower than Chrome but still finds the project impressive, another praises the absence of monetization, and a few highlight surprisingly quick memory release after closing tabs and the fact that it makes no outbound requests on first launch.

**Tags**: `#browser-engine`, `#ladybird`, `#windows`, `#open-source`, `#web-standards`

---

<a id="item-2"></a>
## [Eight Tech Giants Back NIST Post-Quantum Cryptography Migration](https://t.me/zaihuapd/46117) ⭐️ 8.0/10

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle issued a joint statement strongly endorsing U.S. government guidance that urges organizations to adopt the NIST post-quantum cryptography (PQC) standards and to accelerate their migration timelines. The statement, which comes after a December 1 NSA cybersecurity advisory telling national security systems operators to speed up PQC migration, pledges that the companies are working to help organizations and governments implement the change across the internet. Having the largest cloud, browser, AI and enterprise software vendors line up behind the same migration message signals that PQC is shifting from a research topic to a mainstream engineering requirement that will affect virtually every TLS endpoint and enterprise IT roadmap. Coordinated vendor backing reduces fragmentation risk and puts practical pressure on organizations that have so far deferred cryptographic inventory and upgrade work. The advisory reportedly directs operators to begin by inventorying cryptographic assets and upgrading to TLS 1.3, which is where post-quantum key exchange is deployed in practice. NIST's three published standards — ML-KEM (FIPS 203), ML-DSA (FIPS 204) and the hash-based SLH-DSA (FIPS 205), the last intended as a backup should ML-DSA prove vulnerable — are available for implementation now, with hybrid schemes such as X25519MLKEM768 used in TLS 1.3 to protect against a future cryptographically relevant quantum computer.

telegram · zaihuapd · Dec 31, 01:54

**Background**: Post-quantum cryptography refers to algorithms designed to resist attacks from both classical computers and future quantum computers, which could run Shor's algorithm to break today's RSA and elliptic-curve key exchange. The urgency stems from the "harvest now, decrypt later" risk: adversaries can record encrypted traffic today and decrypt it once quantum hardware matures. In August 2024 NIST finalized its first three PQC standards, and because TLS 1.3 already supports pluggable key exchange, hybrid post-quantum handshakes can be rolled out incrementally without breaking existing clients.

<details><summary>References</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC</a></li>
<li><a href="https://en.wikipedia.org/wiki/NIST_Post-Quantum_Cryptography_Standardization">NIST Post-Quantum Cryptography Standardization - Wikipedia</a></li>
<li><a href="https://datatracker.ietf.org/doc/draft-ietf-tls-hybrid-design/">RFC 9954 - Hybrid Key Exchange in TLS 1.3 - IETF DatatrackerPeople also ask Yahoo ScoutPost-Quantum TLS - Microsoft ResearchPost-Quantum Cryptography Implementation Considerations in TLSPost-quantum cryptography (PQC) · Cloudflare SSL/TLS docsWindows, TLS 1.3 and Post Quantum Crypto FAQ | Microsoft ...Quantum-Safe TLS Key Exchange with ML-KEM | DigiCert</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#cybersecurity`, `#NIST standards`, `#industry coalition`, `#encryption migration`

---

<a id="item-3"></a>
## [NIST Crypto Transitions Page Sets Deprecation Deadlines for RSA and ECC](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 7.0/10

NIST's Cryptographic Algorithm Transitions project page lays out concrete deprecation timelines for classical public-key cryptography, stating that RSA and elliptic-curve cryptography on P-384 and larger curves are deprecated after December 31, 2028, while pushing toward full migration to post-quantum algorithms rather than merely larger curves. Because RSA and elliptic-curve cryptography underpin virtually all of today's infrastructure — TLS, SSH, JWTs, code signing and certificate authorities — these deadlines force a coordinated migration across nearly every piece of software and hardware in the ecosystem. The page is notable for an aggressive push to full post-quantum adoption rather than just larger curves, and it publishes a machine-readable JSON file at the bottom that commenters suggest using as a canary for future timeline changes.

hackernews · jacobedawson · Dec 30, 22:47 · [Discussion](https://news.ycombinator.com/item?id=51125724)

**Background**: NIST published three post-quantum standards on 13 August 2024: ML-KEM (FIPS 203) for key establishment, plus ML-DSA (FIPS 204) and SLH-DSA (FIPS 205) for digital signatures, together intended to replace RSA and elliptic-curve cryptography. The urgency is driven in part by the 'harvest now, decrypt later' threat, in which adversaries record encrypted traffic today and store it until a sufficiently capable quantum computer can break it.

<details><summary>References</summary>
<ul>
<li><a href="https://www.quantumemotion.com/blog/articles/nist-post-quantum-standards-explained">ML-KEM (Kyber), ML-DSA (Dilithium) and SLH-DSA Explained</a></li>
<li><a href="https://en.wikipedia.org/wiki/Harvest_now,_decrypt_later">Harvest now, decrypt later - Wikipedia</a></li>
<li><a href="https://emudhra.com/en/blog/nist-pqc-standards-ml-kem-ml-dsa-slh-dsa">NIST PQC Standards: ML-KEM, ML-DSA, SLH-DSA 2026</a></li>

</ul>
</details>

**Discussion**: Commenters debated the timelines sharply: one argued that two-year deadlines are far too slow for such a fast-moving threat landscape, while another speculated that NIST is preparing a more concrete announcement in mid-January. Others asked for plain-English guidance on which algorithms to use now for SSH keys and JWTs, and praised the page's JSON file as a useful change-tracking canary.

**Tags**: `#post-quantum cryptography`, `#NIST`, `#security`, `#cryptography standards`, `#migration`

---

<a id="item-4"></a>
## [A visual, intuitive guide to how large language models work](https://www.jonathanlhuang.com/llms/) ⭐️ 7.0/10

Jonathan Huang published an interactive, visual explainer at jonathanlhuang.com/llms/ that walks readers through how large language models work, focusing on the attention mechanism and token-by-token prediction. The piece reached the front page of Hacker News with 852 points and 182 comments. Visual explainers like this are among the fastest ways for non-specialists to build accurate mental models of transformer internals, and the lively comment thread shows that popular explanations of "how LLMs work" now need updating for the era of reasoning models and tool use. Strong educational content of this kind shapes how a broad developer audience understands model behavior, capabilities, and limitations. The guide is an educational deep-dive covering largely well-trodden ground rather than presenting new research, and it includes a tip that repeating your instruction at the end of a prompt can improve accuracy — a claim commenters argued no longer holds for reasoning models, where reasoning tokens can serve a similar role. Commenters also requested follow-up posts on tool calling and reasoning tokens, and one pointed out that multi-step quantitative questions (e.g., how much baking soda and vinegar make 456 ml of CO2) remain unexplained by simple next-token intuition.

hackernews · jonathanhuang · Dec 30, 16:38 · [Discussion](https://news.ycombinator.com/item?id=51120884)

**Background**: Modern LLMs are built on the Transformer architecture introduced in the 2017 paper "Attention is All You Need", in which each token is contextualized against other tokens in the context window via parallel multi-head attention, amplifying signals from important tokens and dampening less relevant ones. During generation the model works autoregressively: it predicts the next token from everything written so far, appends it, and repeats. Reasoning models extend this by spending extra compute on intermediate reasoning steps, which may be shown to the user or kept internal, before producing a final answer.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Transformer_(deep_learning)">Transformer (deep learning) - Wikipedia</a></li>
<li><a href="https://ai-tldr.dev/learn/llm-fundamentals/text-generation/next-token-prediction/">What Is Next-Token Prediction? How LLMs Actually Generate Text</a></li>
<li><a href="https://en.wikipedia.org/wiki/Reasoning_model">Reasoning model - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Sentiment was overwhelmingly positive, with readers praising the visual presentation and wishing their math textbooks had been in the same format, while one commenter recommended Stephen Wolfram's 2023 explainer "What Is ChatGPT Doing… and Why Does It Work?" as a companion read. Substantive pushback came on the prompt-engineering tip about repeating instructions, which commenters said is superseded by reasoning tokens, and several asked for follow-ups on tool calls, reasoning, and how LLMs handle multi-step calculations.

**Tags**: `#LLMs`, `#education`, `#visualization`, `#attention-mechanism`, `#transformers`

---

<a id="item-5"></a>
## [USB-C's Hidden Failure Modes: Missing Resistors and Silent Incompatibility](https://chuck.is/usb-c/) ⭐️ 7.0/10

A technical deep-dive post, "Down the USB-C rabbit hole," documents how cheap USB-C devices fail to charge from PD-compliant chargers because they omit the two CC1/CC2 pull-down resistors the spec requires, and it catalogues silent cable and port failures plus tools for diagnosing cable capabilities. The post drew a 221-comment Hacker News discussion full of concrete diagnoses and workarounds. USB-C was supposed to unify charging and data into one connector, but non-compliant implementations mean identical-looking cables and ports fail silently, leaving users unable to tell whether the cable, port, or device is at fault. This affects anyone who has consolidated on USB-C chargers, and it turns the standard's optional complexity into a real-world interoperability problem for consumers and hardware engineers alike. Per the discussion, basic 5V/3A charging only requires the CC1/CC2 pull-down resistors plus VBUS and GND, so cheap cables often omit the D+/D- and SuperSpeed pairs entirely while still calling themselves USB-C; anything above 60W (20V/3A) additionally requires an active e-marker chip in the plug. Free diagnostic tooling includes whatcable for macOS, usbeehive (written in Rust, with a GNOME extension called usbee) for Linux, and WhatBlocknCable, which reports e-marker details, advertised Power Delivery profiles, charging state, attached devices, and negotiated USB speed.

hackernews · speckx · Dec 30, 17:21 · [Discussion](https://news.ycombinator.com/item?id=51121362)

**Background**: USB-C replaces the older rectangular USB-A/B connectors with a reversible 24-pin design, and USB Power Delivery (PD) negotiates voltage and current over the configuration channel (CC) pins. The spec requires a device acting as a power sink to present pull-down resistors on CC1 and CC2 so a charger can detect it and offer power, but many low-cost manufacturers apparently tested only against other non-compliant chargers or cheap USB-A-to-USB-C cables. On Linux, utilities such as lsusb, the kernel's USB Type-C class, and dedicated tools like WhatBlocknCable are the usual way to inspect what a cable and port are actually capable of.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/aiden0rchad/WhatBlocknCable">GitHub - aiden0rchad/WhatBlocknCable: Inspect USB-C cables ...</a></li>
<li><a href="https://www.man7.org/linux/man-pages/man8/lsusb.8.html">lsusb (8) - Linux manual page - man7.org</a></li>

</ul>
</details>

**Discussion**: Commenters broadly validated the frustration: one noted the irony that cheap devices were clearly never tested against compliant chargers, and suggested carrying a short USB-A-to-USB-C cable as the least annoying workaround. Others argued USB-C merely pushed complexity one level deeper, trading obvious physical incompatibility for silent failures, while several shared pointers to tooling (whatcable, usbeehive/usbee) and explained that most buyer confusion comes from unmarked cables and the e-marker requirement above 60W.

**Tags**: `#usb-c`, `#hardware`, `#standards-compliance`, `#consumer-electronics`, `#linux-tools`

---

<a id="item-6"></a>
## [40C3 Talk Fingerprints Terminal Emulators via Crafted Escape Sequences](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

A talk at the 40th Chaos Communication Congress (40C3) demonstrated that terminal emulators leak enough identifying information when fed a few kilobytes of crafted escape sequences to be fingerprinted. The researcher showed that distinguishing signals include font metrics, the response latency of automatic replies such as the Cursor Position Report, and even filesystem side channels in terminals that implement protocol extensions like kitty's file transfer. The terminal is the interface through which developers reach remote servers, so any program you run over SSH or in a web-based terminal can silently probe your emulator and build a tracking identifier that survives cookie clearing and IP changes. This turns a mundane piece of desktop software into another browser-style fingerprinting surface that security researchers, terminal developers and privacy-conscious users need to account for. The fingerprinting builds on standard query-and-response escape sequences — device attributes (DA1/DA2), XTVERSION and cursor position reports — whose exact replies, timing and side effects vary by implementation. Notably, terminals that implement filesystem-adjacent extensions can be probed through observable filesystem behaviour, and the talk argues that identifying information accumulates from many small quirks rather than a single reliable marker.

hackernews · ryan-c · Dec 30, 13:37 · [Discussion](https://news.ycombinator.com/item?id=51118740)

**Background**: Terminal emulators interpret ANSI/VT escape sequences, and that protocol includes query sequences such as DA1 (CSI c), which reports a device's VT compatibility level, and XTVERSION, which returns a human-readable emulator name and version. Because environment variables like $TERM are unreliable and do not survive multiplexers such as tmux, applications commonly fall back to sending these escape-sequence queries and reading the replies. Every emulator answers slightly differently, so an attacker who controls the application — or the remote host — can treat those differences as a fingerprint.

<details><summary>References</summary>
<ul>
<li><a href="https://vtdn.dev/docs/dcs/xtversion/">XTVERSION | vtdn</a></li>
<li><a href="https://terminfo.dev/fundamentals/term-detection">Terminal Detection: $TERM, DA1, DECRPM, Runtime Probing</a></li>

</ul>
</details>

**Discussion**: Commenters were largely positive and added related work: jquast described years of research using unique Unicode width measurements and cursor-position-report latency to identify terminals that do not self-identify, while icecheese noted a real use case where an ASCII-art editor benefits from knowing the user's font. Others pushed back, with nuc1e0n arguing that heuristic auto-detection is unreliable and itself a privacy invasion and suggesting asking the user instead, and Bender praised the client-leak demo while asking whether the fingerprinting code would be released.

**Tags**: `#security`, `#privacy`, `#fingerprinting`, `#terminals`, `#escape-sequences`

---

<a id="item-7"></a>
## [NYT Reports SpaceX Used Anthropic's Claude to Train xAI's Grok](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 7.0/10

The New York Times reported on December 30, 2026 that SpaceX covertly used Anthropic's Claude AI models to assist in training xAI's Grok, with Reuters subsequently summarizing the report. According to the account, Anthropic raised objections with SpaceX, which then cut off access. The report puts a spotlight on model distillation — training a competing system on another company's outputs — which major AI providers such as OpenAI, Anthropic and Google explicitly forbid in their terms of service. It also raises questions about potential conflicts of interest in tech journalism, since news organizations like the NYT have their own legal and commercial relationships with the AI companies they cover. Community readers noted the article's framing is vague: it describes SpaceX using Claude for work and coding as well as for training, defines distillation, but does not explicitly state that SpaceX performed distillation, leaving it ambiguous whether this is genuinely newsworthy. Commenters also pointed out that Musk has previously acknowledged under oath, during his litigation against OpenAI, that xAI distilled frontier models and that "all the AI companies" do so.

hackernews · mraniki · Dec 30, 18:09 · [Discussion](https://news.ycombinator.com/item?id=51121955)

**Background**: Model distillation generally refers to using the outputs of one AI system — its responses to large numbers of carefully crafted prompts — to train a smaller or cheaper competing model. AI model creators typically attach restrictive terms of use to their models and outputs that prohibit using them to build competing systems, though each provider carves out narrow exceptions, mostly for its own fine-tuning and distillation features. The legality of the practice remains a legal gray zone, which is why disputes like this one attract attention.

<details><summary>References</summary>
<ul>
<li><a href="https://infro.io/blog/distillation-terms-of-service-model-outputs">Can you train on AI outputs? What provider terms say - infro.io</a></li>
<li><a href="https://btlj.org/2026/11/learning-or-extraction-the-legal-gray-zone-of-ai-model-distillation/">Learning or Extraction? The Legal Gray Zone of AI Model ...</a></li>

</ul>
</details>

**Discussion**: Sentiment was largely skeptical of the report's premise: several commenters argued that distillation is standard, widespread industry behavior and that Musk has already admitted to it publicly, while others questioned whether training on outputs you effectively own or that derive from collective human knowledge is wrong at all. A prominent thread criticized the NYT's own conflicts of interest, noting it is suing SpaceX and OpenAI but not Anthropic despite being aware of Anthropic's use of its content. Many found the article poorly worded and hard to classify as genuine news.

**Tags**: `#AI`, `#xAI`, `#Anthropic`, `#model-distillation`, `#AI-ethics`, `#media-journalism`

---

<a id="item-8"></a>
## [Rust-based standalone WeChat client reimplements native protocol](https://t.me/zaihuapd/46105) ⭐️ 7.0/10

A GitHub project called agent-wechat reportedly reimplements WeChat's native protocol stack from scratch in pure Rust, with no official client, DLL hooking, or RPA automation, and also adds in-place read/write access to the official Linux encrypted database. It claims broad feature coverage including 1:1 and group audio/video calls, SILK voice messages, Channels, Moments, favorites/notes, transfers and red packets, official accounts, and mini programs, with a unified Rust core exposed via native desktop, CLI, and HTTP/SSE/WebSocket interfaces. If verified, this would be one of the most complete from-scratch protocol reimplementations of a major closed messaging platform, and its buildability to WASM plus a multi-interface architecture could make WeChat interoperability reusable in third-party tooling and agents. It is a notable moment for the reverse-engineering and interoperability community, though the claimed scope is far beyond typical research projects. The project reportedly avoids OpenSSL entirely and can be compiled to WebAssembly for reuse by third parties, and it issues SILK audio without relying on the official client. Important caveats: the claim comes from a single Telegram aggregation post with no discussion or independent verification, and it involves reading and writing WeChat's encrypted local database, which carries legality, terms-of-service, and account-ban risks.

telegram · zaihuapd · Dec 30, 10:42

**Background**: WeChat's client is closed source, so third-party tools that automate it historically relied on DLL hooking into the official Windows client or RPA (screen and UI automation), both of which are fragile and easy for the vendor to detect. Reimplementing the native protocol stack means speaking WeChat's encryption and message formats directly over the network, which is much harder but far more robust. WeChat voice messages use the SILK codec, originally developed by Skype, which is why separate open-source tools exist just to convert .silk files to WAV or MP3.

<details><summary>References</summary>
<ul>
<li><a href="https://www.x-cmd.com/install/silk/">WeChat Voice Messages Stuck as .silk? silk Decodes/Encodes ...</a></li>
<li><a href="https://github.com/ljh-sh/silk">GitHub - ljh-sh/silk: Convert WeChat SILK to MP3/WAV/Opus/AAC ...</a></li>

</ul>
</details>

**Tags**: `#Rust`, `#reverse-engineering`, `#WeChat`, `#protocol-implementation`, `#open-source`

---

<a id="item-9"></a>
## [Xiaomi Releases Xiaomi-Robotics-U1 Embodied Multi-View Generation and Editing Model](https://t.me/zaihuapd/46106) ⭐️ 7.0/10

On December 2, Xiaomi released Xiaomi-Robotics-U1, an embodied model that unifies multi-view generation and editing and supports five editing operations: transfer, replacement, addition, removal, and movement. Xiaomi reports that on its self-built benchmark the model ranks highest in overall score, instruction following, and multi-view consistency, and that training the Xiaomi-Robotics-1 policy on its edited data raised the average success rate on five tasks in unseen environments from 11.1% to 82.2% with only 1–8 hours of real demonstrations per task. Data scarcity is one of the biggest bottlenecks in robot learning, so a model that can synthesize and edit multi-view robot observations from a handful of real demonstrations could substantially lower the cost of collecting training data for manipulation policies. If the claims generalize, it would significantly reduce the burden on Chinese robotics and embodied AI practitioners to collect large-scale teleoperation data. Per the project's GitHub repository, Xiaomi-Robotics-U1 is a 34B pure autoregressive model that generates and edits head-camera and two wrist-camera views through next-token prediction over visual tokens, with no task-specific diffusion denoising, and takes robot state, scene descriptions, and visual observations as inputs. All reported results (benchmark scores and the 11.1% → 82.2% success-rate gain) come from Xiaomi's self-built evaluation set and have not yet been independently verified.

telegram · zaihuapd · Dec 30, 11:40

**Background**: In embodied AI, manipulation policies are typically trained by imitation learning from human teleoperation demonstrations, which are expensive and slow to collect, and policies often fail when the camera viewpoints, objects, or backgrounds differ from the training set. A generative "world model" that can render and edit the robot's multi-view observations — head camera plus wrist cameras — lets researchers expand a small real dataset with diverse synthetic variations. Xiaomi-Robotics-1 is Xiaomi's manipulation policy, which serves as the downstream consumer of the edited data in this experiment.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2612.01730">Xiaomi-Robotics-U1: Controllable Multi-View Generation and ...</a></li>
<li><a href="https://github.com/XiaomiRobotics/Xiaomi-Robotics-U1">GitHub - XiaomiRobotics/Xiaomi-Robotics-U1: Controllable ...</a></li>
<li><a href="https://robotics.xiaomi.com/xiaomi-robotics-u1.html">Xiaomi-Robotics-U1 · Xiaomi Robotics</a></li>

</ul>
</details>

**Tags**: `#robotics`, `#embodied-ai`, `#multi-view-generation`, `#robot-learning`, `#data-augmentation`

---

<a id="item-10"></a>
## [China Issues First Mandatory National Standard for L2 Driver Assistance, Effective 2027](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 7.0/10

China's State Administration for Market Regulation announced on December 30 that the mandatory national standard GB 47955—2026, "Safety Requirements for Intelligent Connected Vehicle Combined Driving Assistance Systems," will take effect on January 1, 2027. It is the country's first mandatory national standard for L2-level combined driving assistance, classifying such systems into three categories: basic single-lane, basic multi-lane, and navigate-on-autopilot (NOA). The standard turns previously voluntary and inconsistent industry practice into a legally enforceable baseline, meaning automakers and ADAS suppliers must redesign or certify their driver monitoring, human-machine interfaces, and test validation before the 2027 deadline. Because China is the world's largest market for L2-equipped vehicles, the technical requirements set here are likely to influence global product designs and be referenced by other regulators. Beyond function classification, the standard mandates requirements for driver state monitoring and human-machine interaction, clarifies the boundary of responsibility between driver and system, adds data-recording (DSSAD) rules, and incorporates China-specific test scenarios such as construction zone recognition and response and roundabout driving. It explicitly does not cover automated parking, and the draft was released for public comment in April 2026 before being approved and published by the SAMR and SAC on June 27, 2026 under the administration of the Ministry of Industry and Information Technology.

telegram · zaihuapd · Dec 30, 13:38

**Background**: L2 "combined driving assistance" means the vehicle can handle steering and speed control simultaneously, but the driver must continuously monitor traffic and remain in control—so the system assists rather than replaces the human. In China such features have spread quickly: the China Passenger Car Association reported that 66.3% of new energy passenger cars sold in January–February 2025 had L2 or above. Chinese national standards marked "GB" are mandatory, unlike recommended ("GB/T") standards, so compliance failures can block a vehicle from sale rather than simply being best practice.

<details><summary>References</summary>
<ul>
<li><a href="https://www.miit.gov.cn/jgsj/zbys/qcgy/art/2026/art_7bcb480b0db5432f8542157a9fc12841.html">《智能网联汽车 组合驾驶辅助系统安全要求》强制性国家标准正式发布</a></li>
<li><a href="https://openstd.samr.gov.cn/bzgk/std/newGbInfo?hcno=A606486C4B8AFC2BE009FE3705E31B2E">国家标准|Gb 47955-2026</a></li>
<li><a href="https://news.qq.com/rain/a/20260417A05KLY00">L2级辅助驾驶新国标征求意见，对数据记录提出明确要求</a></li>

</ul>
</details>

**Tags**: `#autonomous-driving`, `#regulation`, `#ADAS`, `#automotive-safety`, `#China`

---

<a id="item-11"></a>
## [UK to Ban Under-16s from Major Social Media Starting 26 May 2027](https://t.me/zaihuapd/46112) ⭐️ 7.0/10

The UK government announced on 7 December that from 26 May 2027, under-16s will be barred from major social platforms including YouTube, X, Facebook, Instagram, TikTok and Snapchat, with Ofcom publishing the final list of regulated services on 7 May 2027. Platforms covered by the ban must deploy "highly effective" age-verification measures or face fines of up to 10% of global turnover. This is one of the strictest under-16 social media restrictions adopted by a major economy, and it will force global platforms to re-engineer sign-up flows, identity checks and account handling for UK users rather than just tweak content policies. It also adds momentum to a wider wave of age-verification laws — from US state statutes to Australia's under-16 ban — raising the compliance bar and privacy stakes for any service with UK users. Ofcom will publish the definitive list of in-scope platforms on 7 May 2027, and covered services must meet its "highly effective" age-assurance standard; instant messaging, online gaming and music streaming are exempted. The headline phrasing about "next year" conflicts with the stated 2027 date, so the three-year-plus runway gives platforms a long compliance window.

telegram · zaihuapd · Dec 30, 15:23

**Background**: The requirement builds on the UK's Online Safety Act, under which Ofcom already obliges services likely to be accessed by children to use age assurance that is "highly effective" — judged against criteria covering robustness, accuracy, and data-protection safeguards. Age-verification regimes generally rely on ID document scanning, facial age estimation, or credit-card and mobile-operator checks, all of which raise trade-offs between child protection and user privacy, since proving age means collecting and retaining more sensitive data. Several jurisdictions have moved in the same direction, including US states such as Utah and Texas and Australia's under-16 social media ban, making age assurance a global product and compliance problem for platforms.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ofcom.org.uk/online-safety/protecting-children/age-assurance?language=en">Age assurance duties under the Online Safety Act - Ofcom</a></li>
<li><a href="https://cdt.org/insights/mitigating-risk-to-rights-with-age-verification-privacy-preserving-guardrails-that-should-accompany-deployments-of-age-verification-approaches/">Mitigating risk to rights with age verification: Privacy ...</a></li>
<li><a href="https://certevera.com/insights/ofcom-highly-effective-age-assurance/">Ofcom highly effective age assurance: what the UK requires</a></li>

</ul>
</details>

**Tags**: `#regulation`, `#social-media`, `#age-verification`, `#platform-policy`, `#privacy`

---