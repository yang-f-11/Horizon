---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30
lang: en
---

> From 36 items, 14 important content pieces were selected

---

1. [26-year-old glibc flaw lets local users get root without a password](#item-1) ⭐️ 9.0/10
2. [Google discloses attacker exfiltrated Gemini-related code via employee credential](#item-2) ⭐️ 9.0/10
3. [ConfusedTCP: Remote Linux Kernel Memory Corruption on Default Configurations](#item-3) ⭐️ 9.0/10
4. [Anonymous GitHub repo claims proof of Langlands reciprocity for GL_n and Grand Riemann Hypothesis](#item-4) ⭐️ 9.0/10
5. [WeChat for Windows' wcprobe.dll Allegedly Runs 113 Device Checks](#item-5) ⭐️ 8.0/10
6. [Telegram open-sources TinyASR: 75-language on-device speech recognition](#item-6) ⭐️ 8.0/10
7. [380kv.eu Launches Live Interactive Map of Europe's Power Grid](#item-7) ⭐️ 7.0/10
8. [40C3 talk: privacy is a means, not a goal](#item-8) ⭐️ 7.0/10
9. [40C3 talk: conversational Flask app trains 10M-parameter LLM from scratch](#item-9) ⭐️ 7.0/10
10. [EWM: An Emacs Wayland Manager That Runs a Compositor Inside Emacs](#item-10) ⭐️ 7.0/10
11. [Nadella: AI Has Not Yet Delivered Real Economic Value](#item-11) ⭐️ 7.0/10
12. [SpaceX Files With FCC for 605-Satellite Lunar 'Lunarlink' Constellation](#item-12) ⭐️ 7.0/10
13. [NHTSA Escalates Tesla Door-Handle Probe to Engineering Analysis of ~3.7M Vehicles](#item-13) ⭐️ 7.0/10
14. [Sony tells PlayStation users their personal data may train AI models](#item-14) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [26-year-old glibc flaw lets local users get root without a password](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 9.0/10

Researchers at Wakefield published details of a 26-year-old glibc vulnerability, tracked as CVE-2026-136270, that allows any local user on most Linux distributions to escalate to root without a password. The flaw, which affects glibc versions 2.2 through 2.44 and dates back to around 2000, was fixed on December 8, 2026, with patched packages available for Ubuntu and Debian. Because glibc is the core C library used by essentially every Linux distribution, and the bug is reachable through ordinary setuid programs such as su, the exposure is extremely broad and requires only a local unprivileged account — no user interaction or password. It is part of a wave of findings that is fueling debate about the long-term security of the traditional desktop Linux stack. The root cause is that glibc fails to sanitize the OUTPUT_CHARSET environment variable before handing it to programs running in secure-execution mode (AT_SECURE), letting an attacker control the character encoding used for translated error messages in setuid binaries. A related flaw, CVE-2026-146837 (rated 7.0), affects the catopen() message-catalog function, and although the write-up shows a terminal transcript ending in a root shell, the exploit code itself has not been released.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**Background**: glibc (the GNU C Library) implements the standard C library functions on Linux, including locale and character-set handling for translated messages, and is used by nearly every distribution. Setuid programs like su run with elevated privileges, so glibc deliberately ignores dangerous environment variables such as LD_PRELOAD when a process starts in "secure execution" mode to prevent exactly this kind of attack. This bug shows that the blacklist approach to privileged environment variables is fragile: one forgotten variable name (OUTPUT_CHARSET, added around 1999) is enough to reopen privilege escalation.

<details><summary>References</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">A 26-year-old glibc bug gives you root without a password</a></li>
<li><a href="https://www.uptycs.com/resources/threat-bulletins/20261210/cve-2026-136270-glibc-privilege-escalation-via-unsanitized-output-charset-variable">CVE-2026-136270: glibc Privilege Escalation via Unsanitized ...</a></li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>

</ul>
</details>

**Discussion**: Commenters focused on the underlying anti-patterns in glibc's string handling: a blacklist that missed OUTPUT_CHARSET, a charset "name" that accepts programmable substitution rules, unknown options being silently ignored, and NUL-separated lists inside strings — with one noting that UTF-7 encoding turns a NUL into "+AA" and changes computed lengths. Others argued the discovery vindicates GrapheneOS's criticisms of the desktop Linux stack and predicted AI-assisted auditing will force rewrites of glibc, GCC, LLVM and browser codebases, while some readers complained the article omits the actual exploit script, making it hard to verify.

**Tags**: `#glibc`, `#security`, `#local-privilege-escalation`, `#linux`, `#vulnerability-research`

---

<a id="item-2"></a>
## [Google discloses attacker exfiltrated Gemini-related code via employee credential](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 9.0/10

Google disclosed an unauthorized exfiltration from a testing environment in which an attacker used an employee credential, reportedly over the Christmas period, to obtain copies of code tied to two widely available Gemini models. Google said it has seen no indication that user data was affected or that the perpetrator accessed its other models. Proprietary model and serving code is among the most valuable assets a frontier AI lab holds, so a credential-based breach of an internal test environment raises hard questions about whether Zero Trust controls and isolation really hold at AI companies. The incident also fuels the wider debate about the security gap between frontier labs and open-weight model developers, and about how much disclosure the public should expect from AI firms. The blog describes theft of "code" from "versions of two widely available AI models" rather than the model weights themselves, a wording many readers found ambiguous and speculated might mean inference or serving code was taken. Notably, the entry point was a testing environment rather than production, and Google chose to publicize the incident even though no user data was reported as exposed.

hackernews · acossta · Dec 29, 14:16 · [Discussion](https://news.ycombinator.com/item?id=51104011)

**Background**: Data exfiltration refers to the unauthorized, often covert transfer of data out of a system by an attacker. Test and QA environments are a well-known weak point in cloud security: they are frequently over-permissioned, less monitored than production, and treated as "shadow" infrastructure, which is why many breaches start there. Zero Trust is the security model that assumes no implicit trust based on network location and requires continuous verification of every identity and request, while sandboxing isolates workloads so that compromising one environment does not grant access to others.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Data_Exfiltration">Data exfiltration - Wikipedia</a></li>
<li><a href="https://blog.qualys.com/qualys-insights/2026/05/06/before-the-breach-there-was-a-test-environment-qa-cloud-security">Before the Breach: Why Test Environments Are a Major Cloud ...</a></li>
<li><a href="https://www.sentinelone.com/cybersecurity-101/endpoint-security/what-is-sandboxing/">What Is Sandboxing in Cybersecurity? Detecting Threats</a></li>

</ul>
</details>

**Discussion**: Commenters on the Hacker News thread expressed surprise that an organization with Google's security track record could be breached via an employee credential, framing it as a test of Zero Trust assumptions. Several found the post hard to parse, noting the shift from stealing "code" to assurances about "other models," and speculated the inference engine was the real target. Others questioned why Google voluntarily publicized a breach with no user impact, and used the news to argue about frontier labs "pulling the ladder up" versus open-weight labs suspected of extracting frontier weights.

**Tags**: `#security`, `#AI`, `#Google`, `#Gemini`, `#data-breach`

---

<a id="item-3"></a>
## [ConfusedTCP: Remote Linux Kernel Memory Corruption on Default Configurations](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 9.0/10

A newly disclosed Linux kernel vulnerability dubbed ConfusedTCP (CVE-2026-157840) allows a remote attacker, without any authentication, to corrupt kernel memory on systems running the default configuration. Details were published to the oss-security mailing list along with the researcher's writeup and an interim workaround. A remotely triggerable memory-corruption bug that works against the default configuration affects essentially every networked Linux deployment, so distributions must rush out backported kernel updates and operators need an interim mitigation. It underscores how a single flaw in the networking stack has near-universal blast radius, which is why it drew an unusually high-severity score. The interim mitigation proposed on the mailing list uses an iptables u32 match to drop ICMP destination-unreachable messages, but the command as archived is mangled because part of it looked like an email address, so readers need the corrected version. Importantly, the affected range is not truly universal — one commenter notes that 7.4 is explicitly listed as unaffected — and the technical writeup is at agus.red/ConfusedTCP.

hackernews · agusnicco · Dec 29, 20:17 · [Discussion](https://news.ycombinator.com/item?id=51109304)

**Background**: ConfusedTCP sits in the Linux TCP/IP stack: the suggested iptables rule filters ICMP destination-unreachable messages whose embedded original packet is a TCP segment aimed at loopback, hinting that the flaw lies in how the kernel correlates incoming ICMP error messages with existing TCP sockets and their state. Such remote, pre-authentication memory-corruption bugs in the networking stack are comparatively rare and are normally handled through coordinated disclosure, where the reporter waits until a fix has landed in the upstream kernel and in distribution branches before publishing details. The Linux kernel's TCP stack has come under renewed scrutiny recently after other high-profile remote flaws, and interim iptables workarounds are the standard stopgap while kernel packages are rebuilt and rolled out.

<details><summary>References</summary>
<ul>
<li><a href="https://coreupdate.com/en/cybersecurity/cve-2026-157840-confusedtcp/">CVE-2026-157840 (ConfusedTCP): Real-World Risks and Patches</a></li>
<li><a href="https://securityonline.info/confusedtcp-cve-2026-157840-linux/">ConfusedTCP (CVE-2026-157840): Linux Remote Crash Explained</a></li>
<li><a href="https://arabhardware.net/en/news/confusedtcp-linux-kernel-flaw">ConfusedTCP Linux flaw can crash servers | ArabHardware</a></li>

</ul>
</details>

**Discussion**: Commenters were skeptical that very large codebases can ever be fully secured, describing a cycle where each patch creates a new gap that needs an even bigger patch. Others noted OpenBSD's preemptive removal of IPv4 support from IPv6 sockets as a design tradeoff worth emulating, questioned why vulnerabilities keep surfacing only after patched kernel releases, and corrected the mangled iptables command while pointing out that the claimed universal blast radius overstates the affected versions since 7.4 is not affected.

**Tags**: `#linux-kernel`, `#security-vulnerability`, `#networking`, `#tcp-ip`, `#exploitation`

---

<a id="item-4"></a>
## [Anonymous GitHub repo claims proof of Langlands reciprocity for GL_n and Grand Riemann Hypothesis](https://github.com/constantterm/gln) ⭐️ 9.0/10

On 29 December 2026, an anonymous user posted a repository (github.com/constantterm/gln) containing a claimed proof of Langlands reciprocity for the general linear group GL_n over number fields, together with the Grand Riemann Hypothesis, accompanied by a Lean formalization that Andrew Sutherland is reportedly verifying. The post triggered a 306-point, 209-comment Hacker News thread in which commenters linked the work to Alpoge and collaborators by diffing it against an earlier redacted release. If the proof holds up, it would resolve several of the hardest open problems in mathematics at once, including Langlands reciprocity, modularity of elliptic curves over number fields, the Fontaine–Mazur conjecture, the generalized Ramanujan conjecture and the weight-monodromy conjecture. It would also be a landmark test case for Lean-based formal verification and, as commenters note, for how automated or AI-assisted mathematics could reshape the asymmetry between discovering problems and solving them. Nothing is yet verified and the author is formally anonymous, though commenters identified Alpoge and collaborators as the likely source by matching the repository's exact 100-column line breaks against an earlier redacted release. Commenters also caution that it is unclear whether the Fontaine–Mazur result claimed is the full conjecture or a special case, and the accompanying Lean formalization is still under review.

hackernews · eab- · Dec 29, 11:58 · [Discussion](https://news.ycombinator.com/item?id=51102377)

**Background**: The Langlands program is a broad web of conjectures, named for Robert Langlands, that links number theory and representation theory by relating Galois representations to automorphic forms; reciprocity for GL_n over number fields is among its central claims. The Grand Riemann Hypothesis extends the classical Riemann Hypothesis, which asserts that the non-trivial zeros of the Riemann zeta function lie on the critical line Re(s) = 1/2, to all automorphic L-functions. Lean is an interactive theorem prover in which proofs can be checked mechanically by computer, which is why a formalization makes this claim unusually testable for an anonymous mathematical release.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Langlands_program">Langlands program - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Grand_Riemann_hypothesis">Grand Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Riemann_hypothesis">Riemann hypothesis - Wikipedia</a></li>

</ul>
</details>

**Discussion**: The thread is broadly intrigued but cautious: commenters openly speculate the author is Alpoge or collaborators based on the 100-column formatting fingerprint, and one catalogues exactly which ProofAtlas top-100 problems (Langlands reciprocity, modularity of elliptic curves, Fontaine–Mazur, generalized Ramanujan, weight-monodromy and more) would fall if the proof survives scrutiny. A prominent meta-commentary argues that the deeper implication is structural—if formalized problems now routinely yield solutions within a week, the academic machinery built on a large asymmetry between problem discovery and solution would need to be rethought.

**Tags**: `#mathematics`, `#Langlands program`, `#Riemann Hypothesis`, `#number theory`, `#proof verification`

---

<a id="item-5"></a>
## [WeChat for Windows' wcprobe.dll Allegedly Runs 113 Device Checks](https://x.com/sanyueqi879/status/2137759185391739310) ⭐️ 8.0/10

An X user disclosed that wcprobe.dll, the device-probing module embedded in WeChat for Windows, generates collection records across 113 check dimensions during both user interactions and background events. The claimed coverage spans local processes and some command-line arguments, Wi-Fi and neighbor-table network data, cross-process TCP connection records, hardware serial numbers and peripherals, keyboard/mouse input characteristics and idle duration, plus detection of remote desktop, remote-control tools, UI automation, virtual machines, debuggers, and memory integrity checks. If accurate, the scope of this telemetry touches on privacy boundaries and regulatory compliance (such as personal-information protection rules) for a client used by hundreds of millions of users, and could draw scrutiny from security researchers and regulators alike. It also matters for anti-cheat and client-hardening design, since environment fingerprinting of this breadth is typically associated with risk control and bot detection. Triggers reportedly include login, adding friends, posting to Moments, opening red packets, sending messages, taking screenshots, and folded-chat operations, along with idle and scheduled full checks. The claims come from a social-media account with no official confirmation or independent verification, and the disclosure does not clarify whether the collected records stay on-device or are uploaded to servers.

telegram · zaihuapd · Dec 29, 09:06

**Background**: Device fingerprinting typically combines hardware identifiers, network details, and behavioral signals to build a stable machine identity used for risk control, anti-fraud, or anti-cheat purposes. Wi-Fi neighbor tables list nearby access points' BSSIDs (essentially AP MAC addresses), which can act as a location fingerprint and are therefore considered sensitive; BSSID-based geolocation is a well-documented technique. Anti-debug and VM detection, meanwhile, are standard techniques for resisting reverse engineering and automation — the same techniques that make privacy auditing of closed-source clients difficult.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nodeseek.com/post-1166038-1">微信 Windows 端 wcprobe.dll 被指含 113 项设备检查，多场景触发</a></li>
<li><a href="https://www.goodresourcehub.com/zh-tw/article/wechat-windows-device-checks-11627">微信 Windows 版裝置檢查爭議：傳涉及 113 項檢查</a></li>
<li><a href="https://wenku.baidu.com/view/69ffba3d06768e9951e79b89680203d8cf2f6a10.html">BSSID定位技术全解析：室内定位如何靠Wi-Fi MAC地址实现？</a></li>

</ul>
</details>

**Tags**: `#微信`, `#隐私合规`, `#客户端安全`, `#设备指纹`, `#反调试`

---

<a id="item-6"></a>
## [Telegram open-sources TinyASR: 75-language on-device speech recognition](https://github.com/dkaraush/tinyasr) ⭐️ 8.0/10

Telegram has published TinyASR on GitHub and Hugging Face, an open-source library of INT4-quantized Zipformer speech recognition models covering 75 languages, with each model weighing roughly 30–38 MiB. Telegram founder Pavel Durov said the models run on phones, desktops, and in browsers via WebAssembly, and can be used free of charge in anyone's project. A major messaging platform releasing a permissively usable, multilingual on-device ASR library lowers the barrier for developers who want private speech interfaces without sending audio to the cloud; 30–38 MiB per model makes it practical for mobile apps and browser-based tools, not just server deployments. This could accelerate adoption of offline transcription and voice input in messaging and edge-AI applications. The models are built on the Zipformer encoder architecture and quantized to 4-bit integers (INT4) to shrink size, which typically trades a small amount of accuracy for major memory and bandwidth savings. The headline claims, that TinyASR ranks first on Hugging Face across all categories and is the best on-device speech-to-text model in 75 languages, are self-reported by Durov rather than independently benchmarked, and no community discussion validating them was included.

telegram · zaihuapd · Dec 29, 16:11

**Background**: Zipformer is a speech-recognition encoder introduced in an ICLR 2024 paper as an evolution of the popular Conformer, using a U-Net-like multi-rate structure that runs middle layers at lower frame rates for faster, more memory-efficient inference. INT4 quantization stores model weights in 4-bit integers instead of 32-bit floats, cutting model size dramatically with only a small accuracy drop — a common technique for fitting AI models on phones. WebAssembly lets such models run inside a web browser locally, so audio never leaves the user's device.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2310.11230">[2310.11230] Zipformer: A faster and better encoder for ...Zipformer: A faster and better encoder for automatic speech ...People also ask Yahoo ScoutZipformer, explained · Quran LabVideosStructure Reorganization of Zipformer for Automatic Speech ...Zipformer Architecture | k2-fsa/icefall | DeepWikiZipformer Architecture and Implementation | amd/LIRA | DeepWikiZipformer - Qualcomm AI Hub</a></li>
<li><a href="https://keras.io/guides/int4_quantization_in_keras/">INT4 Quantization in Keras</a></li>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/tinyasr: Lightweight speech recognition ...</a></li>
<li><a href="https://dkaraush.github.io/tinyasr/web/">tinyasr on device</a></li>

</ul>
</details>

**Tags**: `#speech-recognition`, `#open-source-models`, `#on-device-ai`, `#quantization`, `#multilingual-asr`

---

<a id="item-7"></a>
## [380kv.eu Launches Live Interactive Map of Europe's Power Grid](https://380kv.eu/) ⭐️ 7.0/10

380kv.eu presents a live, interactive visualization of Europe's electricity system, displaying real-time generation mixes by country alongside cross-border interconnector flows and wholesale prices. The site surfaced on Hacker News, drawing 627 upvotes and 253 comments. It turns scattered transmission-system and market data into one open, publicly readable view, letting anyone see how physically interconnected Europe's grid is and how power — and price — moves across borders. Such transparency is valuable for energy analysts, journalists, traders, and citizens tracking the energy transition. The map highlights striking national contrasts — France at roughly 65% nuclear, Germany at roughly 65% wind, Norway at roughly 68% hydro and Italy at roughly 70% gas — plus price spreads such as France exporting to Switzerland at about 30.5 €/MWh while Switzerland exports to Italy at around 65.7 €/MWh. Commenters noted the site does not yet break down what the imported power was generated from.

hackernews · plurby · Dec 29, 16:56 · [Discussion](https://news.ycombinator.com/item?id=51106419)

**Background**: Europe's electricity system is built around cross-border interconnectors — high-voltage links that let national grids trade power with neighbours — and many operate at 380 kilovolts, hence the site's name. Wholesale prices in European markets are typically set hour by hour on day-ahead exchanges through the merit order model, where the most expensive unit needed to meet demand determines the price, so cheap generation in one country can profitably flow to a pricier neighbour. Live trackers like this (for example Electricity Maps) aggregate data from transmission system operators and market operators to show generation mix, flows, and prices in near real time.

<details><summary>References</summary>
<ul>
<li><a href="https://www.gridx.ai/knowledge/wholesale-energy-markets-explained">Everything you need to know about wholesale energy markets ...</a></li>
<li><a href="https://www.eurelectric.org/in-detail/electricity_prices_explained/">How are EU electricity prices formed and why have they soared?Electricity Price Breakdown in Europe and the Merit OrderEuropean Wholesale Electricity Price Data - EmberWholesale Electricity Prices in Europe - euenergyprices.euElectricity prices - Energy - European Commission</a></li>
<li><a href="https://en.wikipedia.org/wiki/Electricity_generation">Electricity generation - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters were impressed by the stark divergence in national energy mixes and by the visible arbitrage opportunity — one summed it up as a genuinely good gig for Switzerland buying French power at ~30 €/MWh and reselling to Italy at ~66 €/MWh. The thread also drifted into policy debate, with one commenter arguing nuclear is France's least harmful and most climate-friendly source and blaming both green opposition to nuclear and right-wing opposition to renewables, while another pointed readers to Electricity Maps as a comparable alternative.

**Tags**: `#energy`, `#data-visualization`, `#electricity-grid`, `#open-data`, `#europe`

---

<a id="item-8"></a>
## [40C3 talk: privacy is a means, not a goal](https://media.ccc.de/v/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal) ⭐️ 7.0/10

A talk at the 40th Chaos Communication Congress (40C3), titled "We have forgotten that privacy is a means, not a goal," argues that the privacy-engineering community has conflated privacy-enhancing technologies (PETs) with privacy itself. The speaker proposes treating privacy as an instrument for broader objectives — such as individual autonomy and protection against malicious use — rather than as a terminal goal in its own right. The framing challenges how privacy engineers, cryptographers and advocates measure success, suggesting that shipping better PETs is not automatically the same as achieving privacy. It lands amid intensifying debate over real-ID requirements online, proposals to restrict VPNs, and pervasive app-level logging, where practitioners must decide whether to optimize tools or fight the political battle directly. The talk is a conceptual argument rather than a technical release — no new tool or protocol is introduced, which several commenters noted as the limit of the contribution. The video is hosted on media.ccc.de, and a commenter linked to the slides on the congress user-content server; the item scored 7.0/10 with 174 points and 88 comments on Hacker News.

hackernews · layer8 · Dec 29, 19:14 · [Discussion](https://news.ycombinator.com/item?id=51108394)

**Background**: The Chaos Communication Congress is an annual four-day hacker conference organized by the Chaos Computer Club, held at the end of December since 1984 and counted among the largest events of its kind alongside DEF CON, with a program covering security, cryptography, privacy and online freedom of speech. Privacy-enhancing technologies (PETs) are tools such as encryption, anonymizing networks like Tor and anonymous credentials that limit how much data is exposed or linkable. The talk's premise is that the community has quietly shifted from pursuing privacy outcomes to building and defending PETs, so the two no longer get distinguished in practice.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Chaos_Communication_Congress">Chaos Communication Congress</a></li>
<li><a href="https://events.ccc.de/congress/2026/infos/startpage.html">40th Chaos Communication Congress</a></li>

</ul>
</details>

**Discussion**: Commenters largely accepted the underlying critique but disputed the semantics: one argued the talk conflates PETs with privacy, so the correct conclusion is that PETs are not privacy while privacy remains the goal, and another distinguished privacy from anti-big-tech activism, noting that PETs do technically solve the narrow problems they target. The dominant practical objection was urgency — with real-ID mandates, VPN bans and ubiquitous logging spreading, one commenter asked who cares whether privacy is a means or a goal when privacy as an achievable thing for ordinary people is being destroyed.

**Tags**: `#privacy`, `#surveillance`, `#privacy-enhancing-technologies`, `#cryptography`, `#security-conference`

---

<a id="item-9"></a>
## [40C3 talk: conversational Flask app trains 10M-parameter LLM from scratch](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch) ⭐️ 7.0/10

At the 40th Chaos Communication Congress (40C3), Aurelie Herbelot gave a 38-minute talk about a Flask app her team built that lets anyone train a 10-million-parameter language model simply by holding a conversation with it. Using this or earlier tooling, they trained a chatbot called "Botchen" on roughly 300,000 words, steering its persona toward an interest in small animals and environmentalism. The project is framed as an art and research effort to democratize LLM training, showing that model building need not be reserved for well-funded labs with GPU clusters. It also deliberately surfaces the deficiencies of tiny models, making it a practical probe into what small language models can and cannot represent. The model is extremely small at roughly 10 million parameters and trained on only about 3×10^5 words, and training is designed as a human-in-the-loop conversation rather than a conventional batch pipeline. One slide listed phenomena the models omit, including negation, quantification, genericity, possible worlds, intension, modality, abduction, and idiolects; the talk is a 38-minute video hosted on media.ccc.de, and attendees asked whether such training would fit in 8GB of VRAM.

hackernews · freelaptops · Dec 29, 16:30 · [Discussion](https://news.ycombinator.com/item?id=51106023)

**Background**: Modern large language models typically contain billions of parameters and are trained on trillions of tokens, so a 10-million-parameter model trained on 300,000 words is several orders of magnitude smaller — closer in spirit to early neural language models than to today's chat systems. "Democratization" in this context refers to making model training accessible to individuals and small groups without large compute budgets, a theme that has grown alongside research arguing that small language models are sufficient and more economical for many practical tasks. The 40C3 talk took place at the Chaos Communication Congress, the annual hacker and tech conference organized by the Chaos Computer Club, a venue known for critical and experimental technical work.

<details><summary>References</summary>
<ul>
<li><a href="https://saltmarch.com/insight/the-rise-of-small-large-language-models-democratizing-ai">The Rise of “Small” Large Language Models: Democratizing AI</a></li>
<li><a href="https://arxiv.org/pdf/2409.06857v4">What is the Role of Small Models in the LLM Era: A Survey</a></li>
<li><a href="https://arxiv.org/pdf/2506.02153">Small Language Models are the Future of Agentic AI - arXiv.org</a></li>

</ul>
</details>

**Discussion**: The Hacker News discussion was mixed: one commenter supplied a helpful tl;dw summary, while another pointed to the "linguistic omissions" slide and wished the talk had explored how well-defined those gaps (negation, modality, genericity, possible worlds) are and what causes them. Others asked practical questions about whether the training would fit in 8GB of VRAM, and there was at least one snarky comment about needing permission from OpenAI or Anthropic.

**Tags**: `#language models`, `#small-scale LLM training`, `#LLM democratization`, `#linguistics/capabilities`, `#conference talk`

---

<a id="item-10"></a>
## [EWM: An Emacs Wayland Manager That Runs a Compositor Inside Emacs](https://codeberg.org/ezemtsov/ewm) ⭐️ 7.0/10

EWM (Emacs Wayland Manager) has surfaced as a Wayland compositor and desktop environment that runs as a dynamic module inside the user's Emacs session, with its compositor core written in Rust on top of Smithay and the desktop driven by Emacs Lisp. Graphical applications appear as ordinary Emacs buffers, so they are managed with the same commands, keybindings, and workflows as the rest of an Emacs configuration. It realizes a long-discussed Emacs community ambition — a Wayland compositor that can be configured entirely in Elisp — and offers Emacs users a path off X11-only window managers. Its audience is narrow (Emacs users on Linux desktops), but for that niche it turns the window manager into just another piece of editable configuration. Because the compositor work happens in Rust/Smithay rather than pure Elisp, the project is less a Lisp-written display server than a Rust compositor exposed through Emacs as a dynamic module. A disclaimer in the project repository notes that writing a Wayland compositor from scratch is a staggering amount of work, that the initial bootstrap was done with Claude, and that it involved reverse-engineering the niri codebase to extract the relevant pieces — worth keeping in mind for anyone weighing its maturity.

hackernews · long____cat · Dec 29, 05:16 · [Discussion](https://news.ycombinator.com/item?id=51099258)

**Background**: Wayland is a protocol and C library for a windowing system that replaces the X Window System; a Wayland compositor is the display server that also performs the duties of a compositing window manager, rendering the UI itself via EGL. Emacs users have historically run their desktop through EXWM, an Emacs package that turns Emacs into an X11 window manager so that X clients become Emacs buffers, but that approach depends on X11. EWM applies the same "everything is a buffer" idea to Wayland, and the December 2022 Hacker News thread "Emacs should become a Wayland compositor" is widely cited as the origin of the dream it fulfills.

<details><summary>References</summary>
<ul>
<li><a href="https://codeberg.org/ezemtsov/ewm">ezemtsov/ewm: ewm - Emacs Wayland Manager - Codeberg.org</a></li>
<li><a href="https://github.com/ezemtsov/ewm">GitHub - ezemtsov/ewm: ewm mirror · GitHub</a></li>
<li><a href="https://en.wikipedia.org/wiki/Wayland_(protocol)">Wayland (protocol) - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Sentiment is enthusiastic: commenters call it "a thing of beauty" and "genuinely a game changer," with one reporting that a fully customized desktop driven by Elisp changes on a whim pairs extremely well with AI agents. Skepticism is directed at the platform rather than the project — one commenter says they still dislike Wayland enough to stay on X11 — and another asks for a macOS analogue.

**Tags**: `#emacs`, `#wayland`, `#window-manager`, `#linux`, `#elisp`

---

<a id="item-11"></a>
## [Nadella: AI Has Not Yet Delivered Real Economic Value](https://t.me/zaihuapd/46077) ⭐️ 7.0/10

In a February 2025 podcast, Microsoft CEO Satya Nadella said that despite Microsoft's massive investment in OpenAI, AI has not yet generated meaningful economic growth, urging the industry to focus on measurable productivity gains rather than AGI hype. He set a benchmark of roughly 10% annual global economic growth — comparable to an industrial revolution — as the bar for a genuine AI breakthrough. The remarks are notable because they come from the CEO of the company with the deepest financial and strategic ties to OpenAI, lending credibility to skeptics who question whether AI capex is translating into macroeconomic returns. Such commentary from a top industry figure could shape investor expectations and corporate AI adoption strategies amid a global boom in AI infrastructure spending. Nadella pointed out that current AI systems still require substantial human supervision and suffer from technical shortcomings such as hallucinations, limiting their ability to fundamentally drive the economy. He added that the benchmark for an 'industrial revolution'-style breakthrough would be AI lifting global growth to around 10% per year, well above typical historical rates.

telegram · zaihuapd · Dec 29, 13:24

**Background**: Large language models can produce 'hallucinations' — fluent, plausible-sounding outputs that lack factual grounding — a problem researchers trace to the compression of training data and to inconsistent, outdated or unreliable data sources, and which remains unsolved even in the most advanced systems. Microsoft has committed tens of billions of dollars to OpenAI and is building out data centers at an unprecedented pace, so Nadella's skepticism about near-term economic payoff is a significant signal for the broader AI investment debate. The 'industrial revolution' comparison refers to the historical argument that transformative technologies should show up as measurable jumps in aggregate productivity and growth.

<details><summary>References</summary>
<ul>
<li><a href="https://zhuanlan.zhihu.com/p/662550362">大模型的幻觉 (Hallucination) 因何而来？如何解决幻觉问题？迈向可信AI：LLM幻觉的分析与优化 - 腾讯网全网最详细解读 OpenAI 最新论文：为什么大模型会存在“幻觉”？为什么大模型会产生幻觉？OpenAI最新研究终于搞清楚了大模型幻觉现象深度解析：成因、影响与系统化解决方案-百度开发者中心</a></li>
<li><a href="https://news.qq.com/rain/a/20250814A065NG00">迈向可信AI：LLM幻觉的分析与优化 - 腾讯网</a></li>

</ul>
</details>

**Tags**: `#AI`, `#economics`, `#Microsoft`, `#Satya Nadella`, `#AGI`

---

<a id="item-12"></a>
## [SpaceX Files With FCC for 605-Satellite Lunar 'Lunarlink' Constellation](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 7.0/10

SpaceX has submitted an FCC application for 'Lunarlink', a 605-satellite lunar communications and relay system, with 288 satellites placed in lunar orbit to cover the lunar surface and 317 in cislunar space to relay traffic for Starships and other spacecraft. The lunar segment uses up to 10 orbital shells between 300 and 1,800 km, plus a dedicated sub-300 km layer for high-resolution lunar surface imaging. If approved, the system would give SpaceX its own communications, navigation and teleoperation infrastructure across the Moon and cislunar space, a role NASA has historically filled with government-owned relay assets and that is now opening to commercial providers. It signals that commercial lunar infrastructure build-out is moving from single missions toward persistent, always-on networks. Each satellite weighs roughly 2,500 kg with a five-year design life and would be launched by Starship, backhauling data to the Starlink network primarily through optical inter-satellite links. Phased-array antennas are intended to support lunar rover teleoperation, lunar surface navigation and crewed spacecraft data transmission, though the filing is only a request and still requires FCC approval.

telegram · zaihuapd · Dec 29, 16:39

**Background**: Cislunar space is the region between Earth and the Moon, and missions operating there traditionally rely on NASA's Deep Space Network and dedicated relay satellites for tracking, telemetry and command. NASA has been developing a broader Lunar Communications and Navigation Architecture, including commercial position, navigation and timing (PNT) services, as Artemis-era traffic on and around the Moon is expected to grow. Optical inter-satellite links like those planned for Lunarlink allow spacecraft to pass data between one another without routing everything back through ground stations on Earth.

<details><summary>References</summary>
<ul>
<li><a href="https://interestingengineering.com/space/spacex-lunarlink-satellite-network-moon-fcc-approval">SpaceX seeks FCC approval for 605-satellite Lunarlink network ...</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-29/spacex-asks-to-launch-satellite-network-for-moon-communications">SpaceX Seeks FCC Approval for Lunarlink Satellite Network ...</a></li>
<li><a href="https://www.nasa.gov/wp-content/uploads/2024/01/lunar-communications-and-navigation-architecture.pdf?emrc=6b33f76c222fa">NASA’s Lunar Communications and Navigation Architecture</a></li>

</ul>
</details>

**Tags**: `#spacex`, `#satellite-communications`, `#lunar-infrastructure`, `#fcc-filing`, `#space-systems`

---

<a id="item-13"></a>
## [NHTSA Escalates Tesla Door-Handle Probe to Engineering Analysis of ~3.7M Vehicles](https://static.nhtsa.gov/odi/inv/2026/INOA-EA26008-95646.pdf) ⭐️ 7.0/10

On December 28, the U.S. National Highway Traffic Safety Administration opened an engineering analysis (case INOA-EA26008) that expands its September 2025 preliminary evaluation of Tesla electronic door handles to roughly 3.7 million vehicles, covering Model S, Model X, Model 3, Model Y and Cybertruck. The agency says it has received 34 complaints of electronic door-handle failures, 29 of which reported occupants trapped inside, along with one reported injury. Moving from a preliminary evaluation to an engineering analysis is the formal step that typically precedes a recall request in NHTSA's defect process, so Tesla could face a large-scale remedy affecting millions of vehicles in its most popular lines. The case also puts a spotlight on electronic, 12V-dependent door-release designs across the auto industry, where regulators may scrutinize e-latch architectures more broadly. NHTSA attributes the problem to the fact that after the high-voltage system is disconnected, door handles and locks rely solely on the 12V battery, requiring an external jump-start connection to open the doors when that battery is depleted. The vehicles do have a mechanical release lever inside, but the agency notes that occupants who cannot locate or operate it remain at risk; NHTSA's stated target for completing an engineering analysis is 18 months.

telegram · zaihuapd · Dec 30, 00:05

**Background**: NHTSA's formal defect investigations generally progress through stages: a preliminary evaluation, then an engineering analysis, and in some cases a recall query, with the engineering analysis being the more intensive, data-driven phase that often ends in a recall request. On Tesla vehicles, the doors use electric latches rather than purely mechanical handles, and the 12V battery is the low-voltage supply that keeps electronics — including door controls — alive after the high-voltage pack is disconnected (for example, in a crash or when a battery isolator is pulled).

<details><summary>References</summary>
<ul>
<li><a href="https://vehicleverdict.app/blog/nhtsa-investigations-explained-pe-ea-rq">NHTSA Investigations Explained: PE, EA, and RQ Stages</a></li>
<li><a href="https://www.nhtsa.gov/resources-investigations-recalls">Resources Related to Investigations and Recalls - NHTSA</a></li>

</ul>
</details>

**Tags**: `#Tesla`, `#NHTSA`, `#vehicle safety`, `#recall/investigation`, `#automotive engineering`

---

<a id="item-14"></a>
## [Sony tells PlayStation users their personal data may train AI models](https://therecord.media/playstation-privacy-policy-ai) ⭐️ 7.0/10

Sony emailed PlayStation users to notify them that an updated privacy policy allows their personal data to be used to develop and train AI and machine learning models. The revised policy took effect on September 29, but users were only informed by email after Christmas, and the policy offers no way to opt out of having their data used for model training. It is a high-profile example of a major consumer platform quietly expanding AI training data rights without meaningful consent, which could draw regulatory scrutiny under data protection regimes and push other platforms to clarify their own AI data practices. Millions of PlayStation account holders are affected, and the lack of an opt-out raises transparency and consent concerns for the wider games and consumer-tech industry. Users can still limit the scope of data collection, turn off targeted advertising and restrict voice data collected for the Chat Transcription feature, but there is no switch to block AI/ML training use. Sony says the change makes the policy "more consistent and easier to understand," yet it has not specified which categories of data feed model training or confirmed whether training has actually begun.

telegram · zaihuapd · Dec 30, 01:24

**Background**: PlayStation accounts hold large amounts of personal data, including profile details, purchase and play history, chat and voice data, and device telemetry, all governed by Sony Interactive Entertainment's privacy policy. AI and machine learning models are typically trained on large volumes of such real-world data, which is why platforms increasingly write training rights into their terms of service. Privacy regulators in several jurisdictions require informed consent or at least a clear opt-out for new uses of personal data, so retroactive policy updates without notice tend to attract attention.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ithome.com/1/048/017.htm">索尼 PlayStation 更新隐私政策：可使用玩家个人信息训练 AI，未提供...</a></li>
<li><a href="https://news.qq.com/rain/a/20261228A06AI100">索尼更新《PlayStation隐私政策》：允许使用玩家个人数据训练AI</a></li>
<li><a href="https://www.playstation.com/zh-hans-hk/support/account/privacy-settings/">如何在PlayStation上管理隐私设定</a></li>

</ul>
</details>

**Tags**: `#AI training data`, `#consumer privacy`, `#Sony PlayStation`, `#privacy policy`, `#data governance`

---