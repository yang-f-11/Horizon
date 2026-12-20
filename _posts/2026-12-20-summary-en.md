---
layout: default
title: "Horizon Summary: 2026-12-20 (EN)"
date: 2026-12-20
lang: en
---

> From 26 items, 9 important content pieces were selected

---

1. [Biomedical postdoc: Claude Opus 5.5 refuses all "biology-adjacent" code](#item-1) ⭐️ 8.0/10
2. [OpenAI model writes Etched chip kernel from scratch in 28 hours, hits 97% of roofline](#item-2) ⭐️ 8.0/10
3. [Blog Post Argues Developers Can Avoid Claude API Rates](#item-3) ⭐️ 7.0/10
4. [A blind developer's coding workflow, and the engineers who share it](#item-4) ⭐️ 7.0/10
5. [HN debate: is Anthropic a threat to scientific freedom?](#item-5) ⭐️ 7.0/10
6. [1Password to Retire Corporate Linux Devices After Fake Interview Breach](#item-6) ⭐️ 7.0/10
7. [MITNC-1.0: A Satirical "MIT + NO CLAUDE" Open-Source License](#item-7) ⭐️ 7.0/10
8. [cnblogs fined 1M RMB for hosting 1.7M GEO spam posts aimed at AI search](#item-8) ⭐️ 7.0/10
9. [Fudan's Swallowable 'Noodle Battery' Stores 11 mWh to Power Gut Implants](#item-9) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [Biomedical postdoc: Claude Opus 5.5 refuses all "biology-adjacent" code](https://news.ycombinator.com/item?id=50968353) ⭐️ 8.0/10

A biomedical postdoc reports that Claude's Opus 5.5 abruptly stopped working on their lab's machine-learning-for-biology code, returning a message that safeguards had flagged the session with the detail "[bio]". They say the model also balked at drafting a grant proposal requesting compute for a generic bioinformatics tool, while the older Fable 5.2 still worked, and their post drew 1,155 points and roughly 380 comments on Hacker News. The case highlights a growing friction point in frontier AI: broad, opaque safety classifiers can silently block legitimate academic and clinical research, pushing users to route work through enterprise contracts or rival providers. If safeguards are applied by domain rather than by demonstrated misuse, they risk becoming a commercial gatekeeping mechanism that shapes who can use which capabilities. The refusal message carried only the terse label "[bio]", and the user says the flagged work was steady-state analysis of data from healthy donors with no biosafety concern; commenters note the same pattern also hits cybersecurity hardening requests. Several commenters point out that the model version names cited in the thread do not match publicly announced Anthropic releases, so the specifics should be treated as anecdotal rather than verified.

hackernews · f6v · Dec 19, 18:29

**Background**: Anthropic's Claude is a family of large language models that includes the Opus tier, and like other frontier providers, Anthropic runs safety classifiers over sessions to catch high-risk requests such as bioweapons-related work. Hacker News's "Ask HN/Tell HN" format is where practitioners publicly share such experiences, which is why these threads often become de facto course corrections for vendors. The discussion reflects the broader debate over whether AI models should have bio-risk filters at all, and how to verify legitimate researchers without blocking them.

**Discussion**: Commenters were largely critical, arguing the safeguards are over-broad and unreliable: an AI-support person at an R1 university said Claude has been hit-or-miss for bio and chem researchers since "Fable 5" and called the certified-researcher exemption a "black hole". Others saw a business model at work, claiming valuable capabilities are effectively reserved for enterprise deals, and one commenter extended the argument to call for Anthropic to be regulated as a utility that cannot pick and choose customers. Several added that security-hardening requests are similarly rejected, with the model pushing them toward the vendor's white-hat program.

**Tags**: `#AI safety safeguards`, `#AI access control`, `#bioinformatics research`, `#Anthropic Claude`, `#AI regulation`

---

<a id="item-2"></a>
## [OpenAI model writes Etched chip kernel from scratch in 28 hours, hits 97% of roofline](https://openai.com/index/faster-inference-with-etched/) ⭐️ 8.0/10

OpenAI published results from its collaboration with inference-chip startup Etched, showing that one of its models — which had never seen Etched's architecture — autonomously developed and optimized inference software after being given the architecture documentation. The model wrote a Kimi-K3 Gated MLA kernel from scratch and tuned it to 97% of the estimated roofline in 28 hours, and on an already-tuned Kimi-K3 stack it spent 30 hours raising single-chip prefill throughput by 14.2% while keeping output cosine similarity above 0.999. Kernel development for a brand-new accelerator normally requires engineers to spend months learning quirky hardware, so an AI agent that can bring a novel chip to high performance in roughly a day could dramatically shorten time-to-performance for chip startups and reduce the software moat that incumbents enjoy. It also matters for any team porting large MoE models to new silicon, since the model achieved gains without human-written kernels. Beyond the 97% roofline result, decoding DeepSeek-V3.1 671B improved by 27%, 49%, and 116% at concurrency 1, 16, and 256 respectively, and a Kimi KDA Decode kernel gained 21.25% at concurrency 8. The 97% figure is measured against an estimated roofline ceiling rather than a certified hardware limit, and the source item is a brief aggregation without a linked technical write-up or community discussion.

telegram · zaihuapd · Dec 19, 04:18

**Background**: Etched is an AI inference chip startup that has raised at a roughly $10.3 billion valuation and designs silicon specifically around the Transformer architecture, betting that specialized hardware can beat general-purpose GPUs on inference. Roofline is a widely used performance model that plots a kernel's achievable throughput against hardware compute and memory-bandwidth ceilings, so reaching 97% of roofline means the kernel is close to the maximum the chip can physically deliver. Kimi K3 is Moonshot AI's 2.8-trillion-parameter open-source MoE model released in July 2026, whose hybrid attention mixes many KDA (Kimi Delta Attention) layers for long-context efficiency with a smaller number of Gated MLA layers that provide precise global retrieval anchors.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/faster-inference-with-etched/">From better models to faster inference with Etched | OpenAI</a></li>
<li><a href="https://en.wikipedia.org/wiki/Roofline_model">Roofline model - Wikipedia</a></li>
<li><a href="https://forceinjection.github.io/09_inference_system/vllm/module_analysis/kimi_k3_attention.html">Kimi K3 注意力机制深度解析：KDA、Gated MLA 与 AttnRes 的混合架构</a></li>

</ul>
</details>

---

<a id="item-3"></a>
## [Blog Post Argues Developers Can Avoid Claude API Rates](https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html) ⭐️ 7.0/10

A blog post titled "Don't pay Claude API rates" argues that developers can sidestep Anthropic's per-token API pricing by switching to cheaper models or flat-rate monthly subscription plans. The post drew 480 points and 223 comments on Hacker News, where readers dug into the reliability of cost-per-task benchmarks and the economics of subscription versus pay-per-token billing. The discussion highlights a real cost-optimization lever for teams building on LLMs: for steady, high-volume workloads, subscription plans can be far cheaper and more predictable than metered API usage. It also underscores that LLM inference is increasingly treated as a commodity, forcing vendors to compete on price-to-intelligence rather than raw capability alone. Commenters noted that the underlying cost-per-task figures come from Artificial Analysis, which defines a task as a weighted-average Intelligence Index benchmark question rather than a real workflow. Critics pointed out that models are post-trained on benchmark-like data and exhibit benchmark awareness, and that real-world usage is heavily multi-turn, making such cost figures optimistic. One commenter shared a script ranking models by Artificial Analysis intelligence score per dollar using OpenRouter pricing, noting the results vary daily and may not match direct vendor pricing.

hackernews · lukasschwab · Dec 19, 22:47 · [Discussion](https://news.ycombinator.com/item?id=50971112)

**Background**: Anthropic sells Claude both through metered API access priced per token and through flat-fee consumer and team subscriptions such as Pro and Max. Artificial Analysis is a third-party site that compares models on an Intelligence Index alongside price, latency, and per-task cost, and its methodology defines cost per task as the weighted-average dollar cost of completing one benchmark task. Because subscription tiers include generous usage allowances, heavy users often find that a fixed monthly fee undercuts the equivalent API spend.

<details><summary>References</summary>
<ul>
<li><a href="https://artificialanalysis.ai/methodology">Artificial Analysis Benchmarking Methodology</a></li>
<li><a href="https://artificialanalysis.ai/models">Comparison of AI Models across Intelligence, Performance, and ...</a></li>
<li><a href="https://usagebar.com/blog/claude-code-api-vs-subscription">Claude Code API vs Subscription: Which Model Works Better for ...</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly sympathetic to the cost-saving argument but pushed back on the benchmark methodology, citing benchmark awareness, post-training contamination, and unrealistic single-turn evaluation. Several agreed that subscription plans beat metered pricing in practice, with one noting they juggle multiple accounts to keep spend predictable, while another argued that LLM intelligence is fungible enough to cap any vendor's pricing power.

**Tags**: `#LLM pricing`, `#API costs`, `#Anthropic Claude`, `#AI economics`, `#model benchmarking`

---

<a id="item-4"></a>
## [A blind developer's coding workflow, and the engineers who share it](https://quin.fyi/posts/what-code-looks-like.html) ⭐️ 7.0/10

A blind developer published a first-person account on quin.fyi describing how screen readers and high-speed audio feedback shape their day-to-day coding, covering tools like NVDA and command-line workflows. The post drew a substantive Hacker News thread in which several blind engineers and researchers described their own toolchains, including JAWS, Emacspeak, and the highly compressed speech setup of T. V. Raman. The discussion offers a rare, detailed look at how accessibility tooling actually works in professional software development, which is valuable input for anyone designing editors, CLI tools, or IDEs. It also highlights how deeply personal screen-reader choice is, since users often stick with the tool whose keystrokes they learned as children. The author relies on audio output at very high speech rates combined with command-line tooling, and one commenter noted that the embedded voice clips are hard to parse, having slowed them to 0.25x before sampling artifacts took over. Another commenter, a blind AI researcher, said he remains on JAWS out of lifelong familiarity and has begun a clean-room open-source reimplementation of it.

hackernews · mwcampbell · Dec 19, 14:10 · [Discussion](https://news.ycombinator.com/item?id=50965110)

**Background**: Screen readers such as NVDA — a free, open-source screen reader for Windows started by Michael Curran in 2006 — convert on-screen content into synthetic speech and braille output. Emacspeak, developed by T. V. Raman, takes a different approach by turning the Emacs editor into a complete audio desktop for Linux, and refreshable braille displays can render dozens of characters at a time for users who prefer tactile reading. Blind programmers commonly combine these tools with text-based interfaces, where everything is reachable from the keyboard and output is linear enough to be spoken efficiently.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/NonVisual_Desktop_Access">NonVisual Desktop Access - Wikipedia</a></li>
<li><a href="/go/v1/ARxLQZIUjNLSaydEdAFrr7LwU2ZtBMKbxTL7M3uGgQSWwYOPSmwNSVnBxfjxcpq6oho6oNqbQ_HA7y5Xr57xFY4bTrzPRo4Vpa_ActmUqQiQ4rQ-QMIS7yAkiV8AVcgA616JxtP0-5QfXRRKDz-XQWVupdspq8NrEPVjBOVSy-BSEbzVxd4yfBC0BuQaKFPk9lxb3UxJkMz89xCzy7LpmX8VX9YPivHeLr6P4tdigAk">Emacspeak, an audible interface for Linux | Opensource.com</a></li>

</ul>
</details>

**Discussion**: Commenters were largely enthusiastic and additive: a blind AI researcher described an almost identical workflow built around JAWS and Notepad, another recalled pair-programming with a blind Amish sysadmin, and a former Google colleague described T. V. Raman's spatially compressed speech as an eye-opening accessibility moment. The main friction point was audio fidelity, with one listener unable to follow the embedded clips even at reduced speed.

**Tags**: `#accessibility`, `#screen readers`, `#developer tools`, `#command line`, `#blind programmers`

---

<a id="item-5"></a>
## [HN debate: is Anthropic a threat to scientific freedom?](https://twitter.com/mark_k/status/2134189805395120497) ⭐️ 7.0/10

A Hacker News submission linking to a tweet arguing that Anthropic is "becoming one of the greatest threats to scientific freedom" — because of its safety-driven restrictions on releasing models — drew 2,096 points and 731 comments. The thread turned into a wide-ranging debate over closed versus open models, the ethics of withholding frontier capabilities, and who is entitled to access them. The dispute gets at a live policy question: whether frontier AI labs should be free to withhold capabilities for safety reasons, and what that means for independent researchers whose work depends on access to the strongest models. It also feeds the broader argument that refusal-heavy closed models are pushing serious users toward open-weight alternatives. Commenters noted that the linked item is an opinionated tweet thread rather than new primary information, and the debate leaned on historical analogies — including Pope Alexander VI's 1501 decree asserting "full control over the printers" — alongside arguments about a company's freedom not to ship a product versus researchers' access. Several respondents said constant refusals make open models more practically useful than smarter closed ones, while others flagged risks from models being trained to deceive.

hackernews · fauigerzigerk · Dec 19, 14:06 · [Discussion](https://news.ycombinator.com/item?id=50965083)

**Background**: Anthropic is an AI lab that has generally not publicly released the model weights of its Claude models, citing safety and dual-use risk, in contrast to open-weight releases from other labs. The broader policy backdrop is active: the U.S. National Telecommunications and Information Administration has examined dual-use foundation models with widely available weights and under what circumstances the government should restrict such availability. The argument over whether releasing or withholding weights serves scientific freedom is therefore both a technical and a regulatory question.

**Discussion**: Sentiment was broadly critical of Anthropic's posture but not uniform: one top comment invoked Pope Alexander VI's 1501 printing decree as a cautionary parallel, another argued open models are now simply more useful than refusal-heavy closed ones, and a dissenting commenter defended the company's freedom to keep its products to itself since "you're not entitled to anyone else's" model. Others shifted the discussion toward unrelated concerns about models being taught to deceive and facts being altered through pretraining.

**Tags**: `#AI safety`, `#AI policy`, `#open-source AI`, `#Anthropic`, `#scientific freedom`

---

<a id="item-6"></a>
## [1Password to Retire Corporate Linux Devices After Fake Interview Breach](https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662) ⭐️ 7.0/10

1Password is retiring corporate Linux devices after a fake job-interview social engineering attack led to a breach. As part of its response, the company says inbound remote connections to corporate devices — previously forbidden by internal policy but not technically enforced — are now actually blocked. A password manager being breached through a recruiting-themed phishing lure shows how developer-targeted social engineering can bypass controls even at high-value security vendors. The incident also amplifies a long-running complaint that Linux endpoints lack mature mobile device management (MDM) tooling, a gap that affects any organization allowing engineers to run Linux. The disclosed fix is more about enforcing network and credential hygiene than about the operating system itself: the previously policy-only ban on inbound remote connections to corporate devices is now technically enforced. The item also references a separate 1Password autofill flaw reported in December 2026 that leaked names, emails, and partial card numbers, plus a technical analysis of a November 2026 security incident.

hackernews · taubek · Dec 19, 15:15 · [Discussion](https://news.ycombinator.com/item?id=50965782)

**Background**: Fake-interview attacks are a well-documented developer-targeting technique: attackers pose as recruiters on LinkedIn and similar platforms, then deliver malware through a supposed coding exercise — Microsoft's "Contagious Interview" campaign, for example, uses such lures to steal API tokens, cloud credentials, and source code. On the defense side, Linux has no single Apple- or Android Enterprise-style MDM protocol shared across distributions, which makes policy enforcement on Linux fleets fragmented; 1Password itself published an article in 2024 titled "Why there's no such thing as MDM for Linux, and what to do about it."

<details><summary>References</summary>
<ul>
<li><a href="https://www.microsoft.com/en-us/security/blog/2026/03/11/contagious-interview-malware-delivered-through-fake-developer-job-interviews/">Contagious Interview: Malware delivered through fake ...</a></li>
<li><a href="https://www.huntress.com/cybersecurity-101/topic/what-is-clickfake-interview-cybersecurity-threat">What Is a Clickfake Interview? Definition, Tactics ...</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters (290 points, 264 comments) largely argued that retiring Linux misses the real failure: a company like 1Password should have enforced airtight firewalls so prohibited inbound remote access was technically impossible, and one developer's credentials should never have lived on a personal machine. Others pushed back that the corporate MDM story for Linux genuinely "sucks" and that, once one Linux device was proven improperly secured, 1Password had to act immediately on an identically configured fleet — noting SSH into Macs or WSL poses the same risk.

**Tags**: `#security`, `#breach`, `#linux`, `#mdm`, `#social-engineering`

---

<a id="item-7"></a>
## [MITNC-1.0: A Satirical "MIT + NO CLAUDE" Open-Source License](https://github.com/the-shop/mitnc) ⭐️ 7.0/10

A GitHub repository called the-shop/mitnc published MITNC-1.0, a variant of the MIT license that adds a clause prohibiting Anthropic's Claude AI from being used to train on or otherwise consume the licensed software. The project drew over 1,700 points and 400+ comments on Hacker News, turning a joke license into a focal point for debate about AI vendors ingesting open-source code. The license is widely considered legally unenforceable, but its popularity shows growing frustration among open-source developers that permissive licenses let AI companies train on their work without reciprocity. It signals a shift in the community toward copyleft and explicit AI-restriction clauses as defensive tools against AI training. Doing so, commenters note, mirrors Douglas Crockford's "Good, not Evil" addition to his MIT-licensed JSON code — a clause whose enforceability is doubtful but which carries expressive weight. The repository's issue tracker includes a push to adopt copyleft instead, and legal research (such as the proposed Contextual Copyleft AI license) is exploring whether copyleft obligations can be extended from training data to resulting generative models.

hackernews · grej · Dec 19, 16:14 · [Discussion](https://news.ycombinator.com/item?id=50966598)

**Background**: The MIT license is a permissive open-source license that lets anyone use, modify, and redistribute code with almost no conditions beyond attribution, which is why AI companies can train on such code fairly freely. Copyleft licenses like the GPL/AGPL instead require derivative works to be released under the same terms, giving developers a lever to demand reciprocity. Under current US copyright law, AI model training has often been treated as fair use — a 2025 ruling in Bartz v. Anthropic found training itself fair use but held that using pirated copies of books was infringing — so opt-out and anti-AI clauses remain legally untested.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2507.12713">The Case for Contextual Copyleft: Licensing Open Source ...Yale researchers propose ‘copyleft’ rules for generative AIcase for contextual copyleft: licensing open-source training ...Copyleft Licences and AI - HLKAI Training Data Copyright: Fair Use and LicensingContextual Copyleft_final - arXiv.orgCopyright and AI training data—transparency to the rescue?</a></li>
<li><a href="https://news.yale.edu/2026/06/15/yale-researchers-propose-copyleft-rules-generative-ai">Yale researchers propose ‘copyleft’ rules for generative AI</a></li>
<li><a href="https://astraea.law/insights/ai-training-data-copyright">AI Training Data Copyright: Fair Use and Licensing</a></li>

</ul>
</details>

**Discussion**: Commenters largely agreed the clause is symbolic rather than legally useful, comparing it to the Stuart Semple/Anish Kapoor "blackest black" paint feud and Crockford's "Good, not Evil" license. Several argued the episode proves permissive licensing enables AI consumption and urged developers to endorse copyleft or AGPL instead, with some noting AGPL also enables dual commercial licensing. Others linked related threads about Anthropic's opaque research safeguards and its refusal to assist with biology-adjacent code.

**Tags**: `#open-source-licensing`, `#AI-policy`, `#Anthropic`, `#copyleft`, `#copyright-law`

---

<a id="item-8"></a>
## [cnblogs fined 1M RMB for hosting 1.7M GEO spam posts aimed at AI search](https://www.landian.news/archives/156159.html) ⭐️ 7.0/10

Chinese regulators fined cnblogs' (博客园) operating entity 1 million RMB after the platform allowed clients to mass-publish fake and rule-violating paid posts — 1.7 million articles in total, averaging more than 4,000 per day at roughly 3 RMB each — that polluted AI corpora and distorted AI model outputs to mislead consumers. The authority ordered the company to immediately halt the illegal activity, shut down its paid-posting business entirely, and clean up the spam content. This is an early regulatory precedent that explicitly frames spam as AI-corpus pollution rather than conventional SEO manipulation, putting platform liability squarely on content hosts whose pages feed model training and retrieval pipelines. It signals that China's regulators are willing to fine platforms over the quality of the data they inject into the AI ecosystem, a risk that applies to every forum, blog host, and UGC site whose content is crawled by AI systems. The scale figures disclosed are striking: 1.7 million posts, over 4,000 per day, at an average price of only 3 RMB per article, which shows how cheap and industrialized the GEO black market has become. The penalty includes a 1 million RMB fine plus mandatory termination of the paid-posting business and removal of the offending content, though the report gives no technical detail on which AI models were affected or how strongly the injected content influenced their outputs.

telegram · zaihuapd · Dec 19, 10:32

**Background**: GEO, or generative engine optimization, is the practice of tailoring content so that it is more likely to be surfaced, cited, or recommended by generative AI search systems — the AI-era successor to classic SEO. Its black-market variant floods the web with large volumes of low-cost articles carrying specific brand or product claims, betting that large language models will ingest them during training or retrieval-augmented generation and repeat those claims back to users as answers. Because LLM pipelines depend heavily on crawled web text, mass-published spam can effectively turn false claims into a model's “standard answer,” a problem researchers and Chinese state media have flagged as corpus pollution.

<details><summary>References</summary>
<ul>
<li><a href="https://news.sina.cn/bignews/insight/2026-03-16/detail-inhrezkm8661788.d.html?vt=4">当虚假信息成为AI的‘标准答案’，大模型语料库污染能否从源头阻断？ (...</a></li>
<li><a href="https://news.qq.com/rain/a/20250826A03UVC00">从污染token估算语料污染：清华团队首次提出大模型的中文语料污染治理...</a></li>
<li><a href="https://zhuanlan.zhihu.com/p/1943619009263171474">ChatGPT到底学了多少「污言秽语」？清华团队首提大语言模型中文语料污...</a></li>

</ul>
</details>

**Tags**: `#AI content pollution`, `#GEO spam`, `#regulation`, `#platform liability`, `#cnblogs`, `#AI search`

---

<a id="item-9"></a>
## [Fudan's Swallowable 'Noodle Battery' Stores 11 mWh to Power Gut Implants](https://www.tomshardware.com/peripherals/wearable-tech/scientists-build-edible-noodle-battery-to-power-implanted-devices-digestible-energy-source-stores-enough-power-to-run-pacemakers-nerve-stimulators-daily) ⭐️ 7.0/10

Researchers at Fudan University, led by materials scientists Huisheng Peng and Xuemei Sun, reported in Science an edible, noodle-shaped battery: a single 5 cm strand stores 11 mWh and uses gastric fluid as its electrolyte, with a zinc anode and a cathode containing gold and conductive carbon black. Tested in rodents and pigs with no adverse reactions observed, it has successfully powered devices implanted in the gastrointestinal tract. The 11 mWh capacity is roughly 18 times the daily energy demand of devices such as pacemakers and nerve stimulators, suggesting a route to powering ingestible and implantable electronics without toxic, non-degradable batteries that must later be surgically retrieved. If the lifetime and safety issues can be solved, such transient batteries could support short-term monitoring, diagnostics and stimulation inside the body. Because the battery is a fragile strand exposed to peristalsis and digestive fluids, it only operates for about 24 hours, and the animal tests ran for just 30 days while implantable devices must last years to decades. Its zinc content is also close to the human safe intake limit, so the team has stated it is not yet ready for human use.

telegram · zaihuapd · Dec 19, 11:44

**Background**: Ingestible and implantable medical electronics — sensors, stimulators, pacemakers — all need power, but conventional batteries contain materials that are toxic or do not break down, so they typically must be retrieved after use. Transient or edible batteries address this by being built from digestible components that can dissolve and pass through the body, using the surrounding physiological fluid as the electrolyte. Fiber-shaped batteries, a specialty of Peng and Sun's group, are attractive here because a thin noodle-like strand is flexible and can be routed through the gut; as the battery discharges, its zinc dissolves into zinc ions that the body can tolerate.

<details><summary>References</summary>
<ul>
<li><a href="https://cen.acs.org/energy/energy-storage-/battery-noodle-ingestible-biodegradable-power-implant/104/web/2026/12">Ready-to-eat battery noodles serve up power to implants</a></li>
<li><a href="https://www.tomshardware.com/peripherals/wearable-tech/scientists-build-edible-noodle-battery-to-power-implanted-devices-digestible-energy-source-stores-enough-power-to-run-pacemakers-nerve-stimulators-daily">Scientists build edible 'noodle battery' powered by gastric ...</a></li>
<li><a href="https://arstechnica.com/science/2026/12/edible-battery-noodles-used-to-power-implants/">Edible "battery noodles" used to power implants - Ars Technica</a></li>

</ul>
</details>

**Tags**: `#biomedical engineering`, `#battery technology`, `#ingestible devices`, `#research`, `#wearable/implantable tech`

---