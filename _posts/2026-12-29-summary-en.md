---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 31 items, 15 important content pieces were selected

---

1. [Anthropic Removes Hidden Fraud-Prevention Device Check from Claude Desktop](#item-1) ⭐️ 8.0/10
2. [Ansible Galaxy registry breached, users told to verify collections](#item-2) ⭐️ 8.0/10
3. [Linux man-pages project halts maintenance over funding shortfall](#item-3) ⭐️ 8.0/10
4. [Researchers Hack Starlink User Terminal at 39C3, SpaceX Patches Same Day](#item-4) ⭐️ 8.0/10
5. [China's First National AI Law Submitted for First Reading](#item-5) ⭐️ 8.0/10
6. [Critical Cacti flaw allows unauthenticated admin account creation under certain nginx configs](#item-6) ⭐️ 8.0/10
7. [Claymation: A Three.js Browser Tool for Stop-Motion Animation](#item-7) ⭐️ 7.0/10
8. [Essay on a DeepSeek Engineer's Mindset Sparks Hacker News Debate](#item-8) ⭐️ 7.0/10
9. [Morris Worm's original source code recovered 38 years later](#item-9) ⭐️ 7.0/10
10. [Hacker News Debates "Time to DeClaude" Protest and Trust in Cloud AI](#item-10) ⭐️ 7.0/10
11. [Hackers Use AI to Breach Settlement Accounts at 50+ Chinese Payment Firms](#item-11) ⭐️ 7.0/10
12. [DeepSeek Joins Hands-On With Huawei on Future AI Chip Design](#item-12) ⭐️ 7.0/10
13. [Google Prototypes Chrome's Tab Strip, Address Bar and Toolbar in Rust](#item-13) ⭐️ 7.0/10
14. [OpenAI Codex Cloud Now Builds and Previews iOS Apps on iPhone Without Xcode](#item-14) ⭐️ 7.0/10
15. [Moore Threads Unveils KUAE 3.0 100,000-GPU Cluster for 10T-Parameter Training](#item-15) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [Anthropic Removes Hidden Fraud-Prevention Device Check from Claude Desktop](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) ⭐️ 8.0/10

Anthropic has published a support article announcing it removed a covert fraud-prevention device check from Claude Desktop for Windows and macOS, stating that the test ran on fewer than 10% of Free, Pro, Max, and Ultra accounts between December 15 and 27 and that the data collected is being deleted. The module, which researchers dubbed "Umber Finch," was disabled only after a researcher publicly exposed it. The episode is a significant trust and privacy incident for a major AI vendor: users learned that a desktop client silently collected more data than intended, and the takedown notice is widely read as damage control rather than a voluntary disclosure. It also raises questions about whether such undisclosed device fingerprinting complies with privacy policies and regulations like the EU's. Anthropic concedes the scope of collection exceeded its original intent, and its answer to the question "Was my account included?" only says the test ran on fewer than 10% of accounts between December 15 and 27; the disclosed data list says details "varied by device, but included" certain items, without confirming it is exhaustive. Even "fewer than 10%" represents a very large number of users across the mentioned paid and free tiers.

hackernews · matthieu_bl · Dec 29, 01:18 · [Discussion](https://news.ycombinator.com/item?id=51097445)

**Background**: Device fingerprinting is a common fraud-prevention technique in which a client app gathers signals about a machine — such as hardware, OS, and network characteristics — to distinguish legitimate users from abusers; it is typically used by banks and customer-support platforms. In AI desktop apps, some call-home telemetry is normal and disclosed in documentation, but shipping an undisclosed fingerprinting module is a different matter. BleepingComputer reported that the Claude Desktop module was uncovered by an external researcher, prompting Anthropic to disable it for Windows and macOS and publish the removal notice.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/">Anthropic removes Claude app system scanner after privacy ...</a></li>
<li><a href="https://claude.com/docs/third-party/claude-desktop/telemetry">Telemetry and connections to Anthropic - Claude.ai Documentation</a></li>

</ul>
</details>

**Discussion**: Commenters on Hacker News were overwhelmingly critical, stressing that the notice contains no apology and no admission of wrongdoing and was issued only because Anthropic was caught. Several pointed out the vague wording that data collection "included" certain items rather than listing everything, the non-answer to whether a given account was affected, and the fact that "fewer than 10%" of accounts is still an enormous number; a linked earlier thread on the disclosure drew 768 comments.

**Tags**: `#privacy`, `#anthropic`, `#claude-desktop`, `#security-incident`, `#ai-trust`

---

<a id="item-2"></a>
## [Ansible Galaxy registry breached, users told to verify collections](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Lava Security reported that Ansible's official Galaxy registry was compromised via an exploited zero-day, and that the attack took place on December 7. Organizations that pulled collections from Galaxy on or after that date — directly or through a mirror or cache — are being advised to verify the integrity of what they downloaded. Ansible is a widely used infrastructure-automation tool, so malicious content in Galaxy can be executed across servers and CI pipelines at thousands of organizations, especially since collections are frequently redistributed through mirrors and caches. The incident reinforces a broader trend of attackers targeting package registries as high-leverage supply-chain entry points. The December 7 date is the key cutoff for exposure, and the advisory explicitly extends verification duties to anyone whose collections passed through mirrors or caches rather than being fetched straight from Galaxy. As cybersecurity firms typically do, Lava Security credits its own discovery of the exploited zero-day, so independent technical write-ups on the exact mechanism are still worth watching for.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**Background**: Ansible Galaxy is the official registry for Ansible content, distributing "roles" and "collections" — pre-packaged bundles that can include playbooks, modules and plugins — which users pull with the ansible-galaxy command line tool or reference in playbooks. Because a collection runs with the privileges Ansible is given, a tampered artifact can execute arbitrary automation across an entire fleet of managed hosts. Package registries have become a favored target for attackers precisely because one poisoned artifact under a trusted namespace reaches everyone downstream, as seen in recent npm supply-chain campaigns.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://docs.ansible.com/collections.html">Ansible collections - Ansible Documentation</a></li>
<li><a href="https://galaxy.ansible.com/">Ansible Galaxy - Welcome to Galaxy</a></li>

</ul>
</details>

**Discussion**: Commenters were largely alarmed: one framed AI as opening a new attack "dimension" that bypasses protections designed for an earlier era, and another argued that package repositories are currently the highest-risk target. Several focused on practical response — cross-posting a guide on how to list which collections, versions, sources and dates are installed on a system — while others said the incident pushed them toward self-hosting behind a VPN to shrink their exposed attack surface.

**Tags**: `#security`, `#supply-chain`, `#ansible`, `#open-source`, `#incident-response`

---

<a id="item-3"></a>
## [Linux man-pages project halts maintenance over funding shortfall](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

The Linux man-pages project, the upstream collection of manual pages documenting Linux system calls, library interfaces and /proc files, has stopped being maintained because no funding could be secured for the work. The announcement was posted to the linux-man mailing list and quickly spread to LWN and aggregators, drawing comments about the sustainability of volunteer-driven documentation. Man pages are the reference documentation bundled with nearly every Linux distribution and are consulted daily by developers debugging syscalls, permissions and edge cases. Losing a maintained upstream means fixes and clarifications for new kernel and glibc behavior will no longer flow to distributions, exposing how fragile critical open-source documentation infrastructure is when it depends on a single funded maintainer. The man-pages project documents both the current state of the Linux kernel and glibc APIs and how they have changed over time, and its pages are written in the roff/groff markup language rather than a modern authoring format. Michael Kerrisk maintained the project from 2004 until 2021, taking over from Andries Brouwer, and the current maintainer's departure follows his earlier handover.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**Background**: A man page (short for manual page) is the traditional form of software documentation on Unix and Unix-like systems, covering programs, system libraries, system calls and file formats, and it is typically read in a terminal via the man command. Each installed Linux system ships a large set of these pages, and many of the most authoritative ones for kernel and glibc interfaces are developed upstream in the man-pages project and then packaged by distributions. Open-source projects of this kind are often sustained by a mix of sponsorship, grants and volunteer effort, which leaves them vulnerable when no organization will pay for the work.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Michael_Kerrisk">Michael Kerrisk - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Man_page">man page - Wikipedia</a></li>
<li><a href="https://www.kernel.org/doc/man-pages/maintaining.html">Maintaining Linux man-pages - The Linux Kernel Archives</a></li>

</ul>
</details>

**Discussion**: Commenters largely framed the news as a serious loss, praising Michael Kerrisk's meticulous nroff editing and noting how much man pages shaped their early careers. Several argued that documentation engineering was one of the roles most damaged by AI-driven layoffs, yet others countered that LLM-generated docs still need heavy human guidance—producing over-explanation, poor organization and bug descriptions dressed up as features.

**Tags**: `#Linux`, `#open-source`, `#documentation`, `#sustainability`, `#man-pages`

---

<a id="item-4"></a>
## [Researchers Hack Starlink User Terminal at 39C3, SpaceX Patches Same Day](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

At the 39C3 Chaos Communication Congress, researchers presented a talk titled "A SpaceX Odyssey: Hacking the Starlink User Terminal," documenting how they reverse-engineered and exploited the Starlink user terminal (Dishy), including a flaw in its TFTP daemon. SpaceX patched the TFTP daemon on the same calendar day the report was submitted, paid a $100,000 bounty, and flew two student researchers to Redmond to collaboratively harden the remaining stack with PAC, MDWE, and seccomp. It is a rare example of a satellite/ISP vendor responding to an embedded-device vulnerability report within hours rather than months, contrasting sharply with the typical IoT and router vendor behavior of ignoring initial emails. The talk also demonstrates that consumer satellite terminals are now a serious reverse-engineering target, and that vendor-funded hardening of memory-safety mitigations can follow from good-faith disclosure. The same-day fix covered the TFTP daemon specifically, while broader hardening — ARM pointer authentication (PAC), Memory Denial of Write-Execute (MDWE), and seccomp sandboxing — was pursued jointly with the researchers afterward. The full session recording is available on media.ccc.de, with the same-day TFTP patch discussion appearing around the 34:30 mark.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**Background**: Starlink's user terminal, nicknamed "Dishy," is a consumer phased-array satellite antenna that connects users to SpaceX's low-Earth-orbit broadband network; it runs embedded firmware and network services on the customer premises, making it an attractive target for attackers. The Chaos Communication Congress is the annual hacker conference organized by the Chaos Computer Club and is the largest European gathering of its kind, where fundamental security research on widely deployed hardware is regularly presented. SpaceX has run a bug bounty program through Bugcrowd since 2020 offering rewards of up to $100,000 for in-scope findings.

<details><summary>References</summary>
<ul>
<li><a href="https://bugbounty.fyi/programs/spacex-starlink">SpaceX/Starlink bug bounty program: up to $100,000 rewards</a></li>
<li><a href="https://abgoyal.com/posts/starlink-dish-rf-deep-dive/">Inside the Starlink Dish: How SpaceX Commoditized the Phased Array</a></li>

</ul>
</details>

**Discussion**: Commenters were overwhelmingly impressed by SpaceX's responsiveness, with one noting that most IoT and router vendors would not reply to an initial email for nine months or more. Others pointed users to the media.ccc.de recording link and highlighted the roughly 34:30 mark where the same-day TFTP fix is discussed, while one commenter questioned the ethics of reporting to SpaceX rather than to Ukrainian users given Starlink's role in the war.

**Tags**: `#security-research`, `#starlink`, `#reverse-engineering`, `#vulnerability-disclosure`, `#embedded-systems`

---

<a id="item-5"></a>
## [China's First National AI Law Submitted for First Reading](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

On December 28, the draft Artificial Intelligence Law of the People's Republic of China was submitted for its first reading at the 26th session of the 14th NPC Standing Committee. The draft runs 6 chapters and 81 articles, covering overall requirements, promotion of AI development, strengthening AI governance, international cooperation, and legal liability. The draft would become China's first foundational and comprehensive legislation in the AI field, elevating AI rules from departmental measures to national law and setting binding expectations for developers and deployers — domestic and foreign — operating in China's market. Its risk-tiered, lifecycle-based governance framework is likely to be watched as a reference model by other regulators worldwide. The draft explicitly balances development and safety, calling for a national AI coordination mechanism, a full-lifecycle safety risk prevention and control system, tiered and classified governance with a dynamically adaptive regulatory regime, and special provisions for critical AI. It also sets out legal liability for failing to perform safety obligations or causing safety risks or serious consequences, while leaving institutional room for AI applications across industries.

telegram · zaihuapd · Dec 28, 08:18

**Background**: A submission for a "first reading" is only the opening step of the NPC Standing Committee's standard three-review process, established by the Legislation Law in 2000, in which a bill is normally deliberated three times before being put to a vote. China had previously regulated AI mainly through lower-level instruments such as rules on algorithm labeling and interim measures for generative AI, which is why this draft is described as the country's first foundational AI law. It is intended to be a comprehensive statute spanning development, governance, and international cooperation, rather than a narrowly focused safety rule.

<details><summary>References</summary>
<ul>
<li><a href="https://zh.wikipedia.org/wiki/中华人民共和国人工智能法">中华人民共和国人工智能法 - 维基百科，自由的百科全书</a></li>
<li><a href="https://news.cctv.cn/2026/12/28/ARTIHRWoQyO0oz5pe6TTRxUA261228.shtml">人工智能法草案提请全国人大常委会会议初次审议</a></li>
<li><a href="http://www.npc.gov.cn/npc/c2/c30834/202010/t20201026_308443.html">我国的立法程序 - 中国人大网</a></li>
<li><a href="https://baike.baidu.com/item/三审制/67039410">三审制（全国人大常委会立法的一般程序）_百度百科</a></li>

</ul>
</details>

**Tags**: `#AI Policy`, `#AI Regulation`, `#China`, `#AI Governance`, `#Legislation`

---

<a id="item-6"></a>
## [Critical Cacti flaw allows unauthenticated admin account creation under certain nginx configs](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

A CVSS 9.8 vulnerability affects Cacti versions 1.2.0 through 1.2.31, letting an unauthenticated attacker create persistent administrator accounts when nginx hands requests to PHP-FPM without first checking that the requested file exists. No patch is available yet — the issue is tracked as GHSA-qpc4-4j9q-wc9g with no CVE assigned — but mitigations and public proof-of-concept code are already circulating. Cacti is widely deployed for network and infrastructure monitoring, so an unauthenticated path to full administrative control is operationally urgent for defenders — especially since public exploit code exists and no vendor fix has shipped. The flaw also highlights how a long-known nginx/PHP-FPM path-info misconfiguration pattern can turn a web application bug into a complete compromise. Researchers reproduced the attack in a lab and identified three nginx configurations that block it, and there was no confirmed in-the-wild exploitation at the time of the advisory. Recommended mitigations include restricting access to the Cacti interface, adding a file-existence check (such as try_files) to the PHP location block, or setting cgi.fix_pathinfo=0 in php.ini, plus auditing administrator accounts and SNMP community strings for signs of tampering.

telegram · zaihuapd · Dec 28, 13:57

**Background**: Cacti is an open-source, PHP-based network monitoring and graphing tool that polls devices via SNMP, and it is commonly fronted by nginx passing PHP requests to PHP-FPM. The PHP directive cgi.fix_pathinfo, when enabled, causes PHP to rewrite SCRIPT_FILENAME and PATH_INFO so that a request for a non-PHP file (such as an image) with a .php suffix appended can be executed as PHP — a well-documented abuse technique on nginx/FastCGI deployments. Correctly configured nginx servers guard against this by verifying file existence before forwarding requests to the FastCGI backend, which is exactly the check missing in the vulnerable setups here.

<details><summary>References</summary>
<ul>
<li><a href="https://serverfault.com/questions/627903/is-the-php-option-cgi-fix-pathinfo-really-dangerous-with-nginx-php-fpm">security - Is the PHP option 'cgi.fix_pathinfo' really ...</a></li>
<li><a href="https://www.acunetix.com/vulnerabilities/web/nginx-php-code-execution-via-fastcgi/">Nginx PHP code execution via FastCGI - Acunetix</a></li>
<li><a href="https://cacti.net/docs/develop/SNMP-Options.html">Automation SNMP Options - Cacti Documentation</a></li>

</ul>
</details>

**Tags**: `#security-vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`, `#network-monitoring`

---

<a id="item-7"></a>
## [Claymation: A Three.js Browser Tool for Stop-Motion Animation](https://github.com/fournarin/claymation) ⭐️ 7.0/10

An open-source GitHub project named Claymation (fournarin/claymation) provides a browser-based tool built on Three.js for drawing and animating claymation-style figures, and it reached the front page of Hacker News with 737 points and 127 comments. The project lets users draw clay-like shapes directly in the browser and assemble them into stop-motion-style animations without any dedicated capture hardware. It is a strong showcase of accessible creative coding on the web: a zero-install, GPU-accelerated WebGL sandbox that turns a nostalgic, hardware-heavy craft into something a child can use within minutes. Such projects highlight how Three.js continues to lower the barrier to browser-based 3D authoring and interactive art, even when they are not research or industry breakthroughs. The tool runs entirely client-side on Three.js/WebGL, so quality depends on the user's GPU and browser rather than a render farm or a physically rigged camera setup. A recurring critique is that the results look like "stop motion with a claymation style" rather than true claymation — the frames are too clean and lack the frame-to-frame material variation a human animator brings.

hackernews · _doctor_love · Dec 28, 16:52 · [Discussion](https://news.ycombinator.com/item?id=51090336)

**Background**: Three.js is a JavaScript 3D library that aims to make 3D content on a webpage as easy as possible; it usually relies on WebGL, a low-level API that only draws points, lines, and triangles, so the library handles the scene graph, materials, and rendering loop. Claymation is a form of stop-motion animation in which each character or background element is "deformable" and made from a malleable substance such as plasticine. In traditional production, animators shoot one frame at a time and nudge the clay slightly between frames, which is why real claymation shows fingerprints, smudges, and subtle per-frame inconsistency.

<details><summary>References</summary>
<ul>
<li><a href="https://threejs.org/">Three.js – JavaScript 3D Library</a></li>
<li><a href="https://www.geeksforgeeks.org/javascript/three-js/">Three.js - JavaScript 3D Library - GeeksforGeeks</a></li>
<li><a href="https://en.wikipedia.org/wiki/Claymation">Claymation - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters were overwhelmingly enthusiastic: one parent reported their kids enjoying it and then moving on to play with real clay, while another called the drawing interface's UX "nothing short of delightful" and a five-year-old's verdict was simply "fun as hell." Others shared nostalgia for 1990s single-frame capture rigs built from a Creative Video Spigot ISA card and a VHS camcorder, and one commenter offered the pointed caveat that the output feels uncannily perfect — closer to stop motion in a clay style than authentic claymation.

**Tags**: `#three.js`, `#webgl`, `#creative-coding`, `#animation`, `#claymation`

---

<a id="item-8"></a>
## [Essay on a DeepSeek Engineer's Mindset Sparks Hacker News Debate](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) ⭐️ 7.0/10

A blog post at fredgao.com, "Inside the Mind of a DeepSeek Engineer," offers a close reading of how a DeepSeek engineer views the world and the AI race, and it drew 414 points and 217 comments on Hacker News. The thread quickly broadened from the essay itself into local inference benchmarks, translation critique, and the strategic role of open models. DeepSeek has become a lightning rod for debates about open-weight models, Chinese AI lab culture, and whether frontier capability can be built economically; commentary that humanizes its engineers shapes how the wider developer community perceives the company. The discussion also shows how readers use such essays as a contrast to the more alarmist public rhetoric coming from some Western lab engineers. Commenters noted that the essay's attached English translation is opinionated: the original Chinese line "有一种人类黄金时代的错觉" frames that golden age explicitly as an illusion, so a more literal rendering would read "I had the illusion of a kind of golden age of humanity." One reader posted an alternative Gemini translation as a gist for comparison.

hackernews · airhangerf15 · Dec 28, 19:51 · [Discussion](https://news.ycombinator.com/item?id=51093131)

**Background**: DeepSeek is a Chinese AI lab whose V3 model is built on Multi-head Latent Attention (MLA) for efficient inference and DeepSeekMoE for economical training, and whose weights have been widely released for local use. Open-weight releases differ from fully open-source models in that the trained parameters are published under specific terms, while training data and code may not be. Because such weights can run on consumer hardware, they are central to arguments about reducing dependence on large data centers.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2412.19437">[2412.19437] DeepSeek-V3 Technical Report - arXiv.orgPeople also ask Yahoo ScoutDeepSeek-V3 Explained 1: Multi-head Latent AttentionModel Architecture Overview | deepseek-ai/DeepSeek-V3 | DeepWikiMLA Chapter 4 Guide | Sebastian Raschka, PhDModel Architecture | deepseek-ai/DeepSeek-V3 | DeepWikiDeepSeek-V3 MoE Architecture: Multi-Head Latent Test -Videos</a></li>
<li><a href="https://en.wikipedia.org/wiki/Open_weights">Open weights - Wikipedia</a></li>
<li><a href="https://towardsdatascience.com/deepseek-v3-explained-1-multi-head-latent-attention-ed6bee2a67c4/">DeepSeek-V3 Explained 1: Multi-head Latent Attention</a></li>

</ul>
</details>

**Discussion**: Commenters shared concrete local-inference numbers, arguing that models like deepseek-flash and Muse-glimmer-30b already run at practical speeds on consumer GPUs (one cites 87.9 tok/s decode on a single RTX 3090 with 256GB of system RAM). Others framed open models as a human-resources and decentralization issue, contending that capable local models will erode the power of big data-center operators, and several praised the essay as a breath of fresh air compared with rhetoric from some Anthropic engineers.

**Tags**: `#deepseek`, `#llm`, `#open-source-models`, `#local-inference`, `#ai-culture`

---

<a id="item-9"></a>
## [Morris Worm's original source code recovered 38 years later](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

An investigation published by Stratosphere IPS recounts how the original source code of the 1988 Morris Worm — the first major internet worm — was tracked down and recovered nearly four decades after the incident. The author began by assuming someone still possessed the code, compiled a list of more than 30 people connected to the 1988 analysis, and wrote to all of them. The worm remains a foundational case in computer security history, and having the authentic source is valuable for digital archaeology, teaching, and verifying decades of secondhand descriptions of how the attack actually worked. It also underscores how fragile historical malware artifacts are, since such code typically survives only in private archives rather than in official records. Despite contacting more than 30 people from the original analysis effort, the author conspicuously never reached out to Robert Morris himself, and commentators also questioned why no FOIA request was filed with any of the agencies that investigated the incident. The recovered code is now publicly mirrored on the Internet Archive, attracting scrutiny from readers who criticized the write-up as AI-bloated.

hackernews · WaluigiBSOD · Dec 28, 22:13 · [Discussion](https://news.ycombinator.com/item?id=51095312)

**Background**: In November 1988, a self-replicating program written by Cornell graduate student Robert T. Morris spread across the early internet, exploiting a buffer overflow in the fingerd network service, a hole in the debug mode of Unix sendmail, weak passwords guessable by dictionary attack, and trust relationships in rsh/rexec and .rhosts files. Roughly 6,000 machines — a substantial fraction of the then-internet — were affected, prompting the FBI investigation and Morris's conviction under the Computer Fraud and Abuse Act. The episode made Robert Morris the first person convicted under that 1986 law, and it is widely credited with catalyzing the creation of the CERT Coordination Center and modern incident response practice.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://www.fbi.gov/history/cases-and-criminals/morris-worm">Morris Worm — FBI</a></li>
<li><a href="https://www.bcs.org/articles-opinion-and-research/the-morris-worm-at-30/">The Morris worm at 30 - BCSPeople also ask Yahoo ScoutMorris Worm — FBIMorris worm — GrokipediaThe Morris Worm — FBIWhat Is Morris Worm? Definition & Examples - nhimg.orgThe Day the Internet Stood Still: The Morris Worm and the ...Videos</a></li>

</ul>
</details>

**Discussion**: Commenters added useful context, noting that Robert T. Morris later co-founded ViaWeb and Y Combinator with Paul Graham, and pointing directly to the source code hosted on archive.org. Several readers criticized the article for AI-generated bloat and for failing to contact Morris or pursue FOIA requests, while one noted that safety safeguards prevented them from examining the code themselves.

**Tags**: `#security`, `#malware`, `#computer-history`, `#digital-archaeology`, `#vulnerability-research`

---

<a id="item-10"></a>
## [Hacker News Debates "Time to DeClaude" Protest and Trust in Cloud AI](https://de-claude.net/) ⭐️ 7.0/10

A protest site titled "Time to DeClaude" (de-claude.net) hit Hacker News, drawing 1,467 points and 327 comments in a debate over whether users should abandon Anthropic's Claude. Commenters cited recent controversies, including an alleged trojan pushed to some Claude Desktop installs and an employee's remarks about Claude's capabilities, as reasons to switch to local alternatives. The discussion signals shifting community sentiment toward Anthropic, which was widely regarded as the "good guy" of AI labs only months ago, and shows growing concern among developers about sharing prompts and proprietary ideas with cloud AI providers. It also highlights how low switching costs and the absence of a durable moat make LLM labs vulnerable to rapid reputational backlash. The linked site itself is a thin protest page, so the value lies almost entirely in the comment thread; participants raised data-leak scenarios (e.g., an algorithm idea surfaced to other users) and pointed to hobbyist alternatives that run models locally. One commenter also promoted an open-source, agent-agnostic document layer (smalldocs) as a Claude Docs alternative with 7k installs and 250 GitHub stars.

hackernews · hdjY28 · Dec 28, 20:36 · [Discussion](https://news.ycombinator.com/item?id=51093837)

**Background**: Anthropic is the AI lab behind Claude and Claude Code, and Claude Desktop is its consumer app. In the LLM industry, "moat" refers to a durable competitive advantage — typically proprietary data, distribution, or switching costs — and critics argue that because users can swap model providers easily, labs have little stickiness. Local AI, which runs models on the user's own hardware, is often promoted as the privacy-preserving alternative to sending prompts to cloud providers, though it generally sacrifices frontier-model quality.

<details><summary>References</summary>
<ul>
<li><a href="https://mljar.com/blog/local-cloud-security-comparison/">Local vs Cloud Data Processing: Security, Privacy, and ...</a></li>
<li><a href="https://www.local-llm.net/learn/local-vs-cloud-ai/">Local AI vs Cloud AI in 2026: Key Tradeoffs - local-llm.net</a></li>
<li><a href="https://www.investopedia.com/ask/answers/05/economicmoat.asp">Economic Moats Explained: Ensure Market Dominance and ...Widening the moat: a compounding advantage framework for AI ...LLM Moats Quickly Evaporating - HackadayLLM Fine-Tuning for Startups: Build a Strong AI MoatWhat Is an AI Moat and Why Most LLM Wrapper Startups Have ...</a></li>

</ul>
</details>

**Discussion**: Commenters were largely sympathetic to the protest: one framed it as a "fall from grace" given Claude's recent reputation, while another argued there is "no moat with LLMs and virtually zero switching cost," predicting many AI labs will fade into irrelevance. Others shared privacy anecdotes and pitched local-first or open-source alternatives, though a few floated speculation that the shift toward government contracts and in-house work might be intentional.

**Tags**: `#AI privacy`, `#Anthropic`, `#Claude`, `#vendor lock-in`, `#local AI`

---

<a id="item-11"></a>
## [Hackers Use AI to Breach Settlement Accounts at 50+ Chinese Payment Firms](https://t.me/zaihuapd/46053) ⭐️ 7.0/10

According to a Caixin report dated December 26, industry sources say hackers used AI tools to compromise the bank-direct connection (银企直连) settlement accounts of more than 50 Chinese third-party payment institutions, with at least one corporate account losing several million yuan; the most recent wave of attacks occurred on the night of December 24. Caixin framed this as the first mainland China case in a wave of AI-enabled attacks on global financial systems that has been intensifying since late September 2026. The incident moves AI-enabled attacks from theoretical forecasting into confirmed losses at Chinese financial infrastructure, prompting risk warnings from security vendors and forcing payment institutions and their corporate clients to reassess the security of bank-enterprise direct-link channels. Because settlement accounts are the final point where funds actually leave an enterprise, a compromise there means attackers can siphon money directly rather than merely steal credentials, and the implicated ERP/OA entry points are widespread across Chinese enterprises. The attack path points at enterprise-side systems: hackers reportedly exploited vulnerabilities to enter ERP and OA systems, modified system code, and then issued payment instructions to banks through the bank-enterprise direct-link interface. The item is a truncated secondhand summary of the Caixin report and provides no technical detail on the specific vulnerabilities, AI tools, or affected institutions.

telegram · zaihuapd · Dec 28, 08:00

**Background**: Bank-enterprise direct link (银企直连) is a system that connects a company's internal financial software or ERP directly to its bank's systems, letting payment institutions and large enterprises query balances and send payment instructions without logging into online banking manually. That convenience makes the interface a high-value target: whoever controls the enterprise-side system can appear to the bank as a legitimate instruction sender. AI tooling is increasingly used by attackers to automate reconnaissance of exposed assets and credentials, interpret responses, retry failed steps, and coordinate campaigns across many targets at once, which security reports in 2026 have linked to a sharp rise in attack volume and shrinking detection windows.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.sina.com.cn/roll/2026-12-28/doc-inkfsxeh1694829.shtml">银企直联通道安全风险浮水面，网络安全需求再定价</a></li>
<li><a href="https://www.51cto.com/article/865191.html">50多家支付机构银企直联结算账户遭攻击，企业安全防线如何升级？-51CT...</a></li>
<li><a href="https://stock.10jqka.com.cn/20261227/c683307701.shtml">银企直联资金安全风险预警，绿盟科技发布风险提示与应对举措</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#AI-enabled attacks`, `#fintech`, `#China`, `#incident report`

---

<a id="item-12"></a>
## [DeepSeek Joins Hands-On With Huawei on Future AI Chip Design](https://t.me/zaihuapd/46057) ⭐️ 7.0/10

According to a report from The Information relayed via Telegram, DeepSeek is working closely with Huawei on the design of future AI chips, with Huawei engineers stationed at DeepSeek's offices for extended periods. DeepSeek's feedback on model computation and inter-processor data movement is reportedly being folded into chips slated to launch in 2027 and beyond. This goes well beyond the usual customer-supplier relationship and represents genuine hardware-software co-design between a frontier model lab and a domestic chipmaker, which could help China build cutting-edge models with less reliance on Nvidia. It also signals that Huawei's Ascend line is being shaped by real workload feedback from a leading AI developer, strengthening the domestic stack. The report is a brief, secondhand and unconfirmed account with no technical specifics, and it notes that DeepSeek has not abandoned Nvidia — it is still seeking access to the company's advanced processors. Huawei has separately partnered with DeepSeek to build programming tools optimized for Ascend chips.

telegram · zaihuapd · Dec 28, 09:15

**Background**: Hardware-software co-design is a methodology in which chip architecture and the software that runs on it are developed together rather than sequentially, so the full system can hit its performance, power and latency targets; it matters most for AI and data-processing chips, where data movement between processors is often the bottleneck. Huawei's Ascend AI chips are China's main domestic alternative to Nvidia GPUs, and by Huawei's own estimate Ascend now outsells Nvidia's chips in China. US export restrictions on advanced Nvidia hardware have pushed Chinese AI firms such as DeepSeek and Moonshot AI toward Ascend-based platforms.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Hardware/software_co-design">Hardware/software co-design - Wikipedia</a></li>
<li><a href="https://www.reuters.com/world/asia-pacific/deepseek-partners-with-huawei-develop-chip-programming-tools-reducing-reliance-2026-09-30/">DeepSeek partners with Huawei to develop chip programming tools ...</a></li>
<li><a href="https://www.notebookcheck.net/Ascend-AI-chips-surpass-Nvidia-in-China-as-Huawei-weans-off-American-tech.1418406.0.html">Ascend AI chips surpass Nvidia in China as Huawei weans off American ...</a></li>

</ul>
</details>

**Tags**: `#AI chips`, `#DeepSeek`, `#Huawei`, `#hardware-software co-design`, `#semiconductors`

---

<a id="item-13"></a>
## [Google Prototypes Chrome's Tab Strip, Address Bar and Toolbar in Rust](https://www.windowslatest.com/2026/12/29/google-engineers-are-rebuilding-chromes-tabs-address-bar-and-toolbar-in-rust-for-windows-11-and-mac-as-google-weighs-rust-against-a-web-based-ui/) ⭐️ 7.0/10

Google engineers have posted two independent Rust prototypes for Chrome's top-level UI — the tab strip, address bar and toolbar — to Chromium's public code review, with one submitted on December 18; neither has been merged and the toolbar prototype is disabled by default. In parallel, Google is also evaluating a competing approach that would build this top-level UI with HTML, CSS and TypeScript via WebUI. Chrome's browser chrome is one of the most heavily used UI surfaces on desktop, so prototyping it in Rust is a meaningful signal of how far Google is willing to push Rust into a flagship consumer product beyond small, isolated components. The outcome will also shape the direction of Chromium's UI architecture, which downstream browsers such as Edge and other Chromium-based products inherit. The prototypes span Windows, macOS, Linux and ChromeOS, but early measurements show the new tab page starting about 13–14 milliseconds slower than the existing implementation. The work is confined to the UI layer and does not touch Blink or V8, and the experimental submissions remain out of tree and off by default.

telegram · zaihuapd · Dec 29, 01:11

**Background**: Chrome's desktop browser UI — including the address bar, tabs and menus — is currently built with Views, Chromium's in-house C++ UI framework, which has served the project for well over a decade. Chromium separately maintains WebUI, a framework for building interface elements with HTML, CSS and TypeScript that is already used for chrome:// pages and many system setting screens. Rust has been gradually introduced into Chromium for specific, safety-sensitive components, motivated mainly by memory safety, but rewriting a large, mature UI surface like the tab strip is a far bigger step.

<details><summary>References</summary>
<ul>
<li><a href="https://www.chromium.org/chromium-os/developer-library/guides/views/intro/">Views (Chromium UI Framework)</a></li>
<li><a href="https://new.chromium.org/developers/webui/">Creating Chrome WebUI Interfaces - new.chromium.org</a></li>
<li><a href="https://github.com/chromium/chromium/blob/main/chrome/browser/ui/views/tabs/tab_strip.cc">chromium/chrome/browser/ui/views/tabs/tab_strip.cc at main ...</a></li>

</ul>
</details>

**Tags**: `#rust`, `#chrome`, `#chromium`, `#browser-ui`, `#systems-programming`

---

<a id="item-14"></a>
## [OpenAI Codex Cloud Now Builds and Previews iOS Apps on iPhone Without Xcode](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 7.0/10

On December 28, OpenAI Developers announced that users can now build and preview iOS apps directly from an iPhone through Codex Cloud, without setting up Xcode. In a demo, a prompt to 'add a backflip to the iOS game' caused the model to edit Tricks.swift and add a new Flip button that can be tapped mid-air, with a live preview shown beside the conversation. It pushes agentic coding onto mobile itself, letting developers and non-developers prototype iOS apps from a phone and removing the traditional Xcode toolchain as an entry barrier. This extends Codex Cloud's reach beyond desktop workflows and lowers the cost of trying out an app idea to a single sentence. Codex Cloud runs tasks on OpenAI-managed computers, and environments can be started and continued from desktop, web, or mobile, with the app preview rendering in the browser. However, installation still requires a Mac to sign and deploy the app to a device, so this is a preview-and-iterate workflow rather than a full replacement for Xcode.

telegram · zaihuapd · Dec 29, 02:35

**Background**: Codex Cloud is OpenAI's cloud-hosted coding agent: you describe a task and agents run it in a prepared, reusable sandbox environment, letting you review changes and iterate from web, mobile, or desktop. iOS development traditionally requires a Mac with Xcode installed to compile, preview, and install apps, which has kept iPhone apps out of reach for many casual or mobile-only users.

<details><summary>References</summary>
<ul>
<li><a href="https://help.openai.com/en/articles/20001545-using-codex-cloud">Using Codex Cloud - OpenAI Help Center</a></li>
<li><a href="https://thenextweb.com/news/openai-codex-cloud-iphone-apps-without-xcode">OpenAI’s Codex can now preview iPhone apps in a ... - TNW</a></li>
<li><a href="https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/">Codex Cloud lets you preview iPhone apps without a Mac - 9to5Mac</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#Codex`, `#AI coding agents`, `#iOS development`, `#developer tooling`

---

<a id="item-15"></a>
## [Moore Threads Unveils KUAE 3.0 100,000-GPU Cluster for 10T-Parameter Training](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 7.0/10

At its MUSA Developer Conference 2026 (MDC 2026) on December 29, Moore Threads launched the KUAE 3.0 100,000-card supercomputing cluster, claiming 240 EFLOPS of AI compute, 25PB of system memory, 350PB of storage, and support for training models with more than 10 trillion parameters. The company also released an AI training toolkit that includes the KUAE Insight training diagnostics tool and the SimuMax performance simulation tool, with support for common reinforcement learning frameworks. This is a significant scale-up for a domestic Chinese GPU vendor: a 100,000-card cluster and 10T-parameter training claims put Moore Threads' roadmap directly against NVIDIA-class infrastructure, which matters for China's efforts to build frontier-model training capacity on domestic silicon. The accompanying diagnostics and simulation tooling addresses a practical pain point, since large clusters are only useful if operators can find and fix stragglers and utilization losses at scale. The cluster is described as a single liquid-cooled supernode design running at roughly 185MW of system power, with Moore Threads claiming 95%+ operational stability. These figures are vendor-provided and have not been independently verified, and no benchmark results, interconnect topology, or availability timeline were disclosed in the announcement.

telegram · zaihuapd · Dec 29, 04:22

**Background**: KUAE (夸娥) is Moore Threads' full-stack AI data center solution, first unveiled in December 2023 as China's first large-scale compute cluster built on a domestic full-function GPU, the MTT S5000, and its self-developed MUSA unified system architecture. The original platform combined the compute cluster with the KUAE Platform cluster management system and KUAE ModelStudio model service platform, targeting trillion-parameter model training. A supernode architecture of this type typically uses fanless, fully liquid-cooled racks with orthogonal backplane-free interconnect, packing around 128 GPUs per cabinet and scaling elastically to the 100,000-card level. In such designs the hard problems are networking, memory access efficiency, power and cooling, and fault tolerance rather than raw card count.

<details><summary>References</summary>
<ul>
<li><a href="https://www.mthreads.com/product/KUAE">MTT KUAE | 智算中心全栈解决方案 | 摩尔线程</a></li>
<li><a href="https://baike.baidu.com/item/KUAE（夸娥）智算中心/63862920">KUAE（夸娥）智算中心 - 百度百科</a></li>
<li><a href="https://news.qq.com/rain/a/20261229A088YT00">摩尔线程发布夸娥3.0十万卡超级智算集群：支持10万亿参数AI训练</a></li>

</ul>
</details>

**Tags**: `#AI infrastructure`, `#GPU clusters`, `#Moore Threads`, `#large-scale AI training`, `#China AI`

---