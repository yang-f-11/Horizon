---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

> From 30 items, 9 important content pieces were selected

---

1. [Backdoor Found in Upstream anacron Releases Since December 2025](#item-1) ⭐️ 9.0/10
2. [Researcher details full zero-click AirDrop exploit chain via TLS bug](#item-2) ⭐️ 8.0/10
3. [ARM Hackintosh Gets a Custom Metal Driver for AMD RDNA3 GPUs](#item-3) ⭐️ 8.0/10
4. [Dutch court orders Meta to halt smart glasses sales over bystander privacy](#item-4) ⭐️ 8.0/10
5. [Jensen Huang: Nvidia Will Become a Frontier AI Model Company](#item-5) ⭐️ 8.0/10
6. [Notre Dame sensor diagnoses four deadly diseases in under an hour from a small blood sample](#item-6) ⭐️ 7.0/10
7. [Show HN: 5.3 km of the Berlin Wall rebuilt in 3D with 1984 graffiti](#item-7) ⭐️ 7.0/10
8. [Tencent Hunyuan Launches Hy4 Flash: 224B MoE With 12B Active, 1M Context](#item-8) ⭐️ 7.0/10
9. [Eight Tech Giants Endorse U.S. Guidance on Post-Quantum Cryptography Migration](#item-9) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [Backdoor Found in Upstream anacron Releases Since December 2025](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

An oss-security disclosure reports that a backdoor was introduced into upstream anacron releases starting in December 2025, affecting versions 2.3-46 through 2.3-53. The tainted packages shipped in Ubuntu 26.10, Kali Linux, and Debian testing/sid. This is a confirmed malicious backdoor in an upstream open-source package that reached real distribution releases, making it a major supply-chain security event in the same category as the 2024 xz-utils incident. Because anacron is pulled in by default desktop/laptop task packages, ordinary workstation users — not just servers — are in scope, and the episode raises hard questions about how a large, seemingly purposeless change passed review. According to the discussion, the backdoor appears limited to local privilege escalation, with its payload read from a file in /tmp, so an attacker first needs the ability to write files there. Debian stable is unaffected (trixie ships only 2.3-43), but Debians testing/sid, Ubuntu 26.10 desktop and its 27.04 dailies, and Debian testing live images all carry the bad version. A naive search for 4096-byte files in /tmp may miss the payload once it has run, because anacron prepends mail headers and grows the file to roughly 4300 bytes — hence the suggested check: sudo grep -laF 'Message-ID:1_LbOyJPOl_kNlU008ZLv4k_Uym-q9aY08ZfuTlk0B0=' /tmp/anacron-*.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**Background**: anacron is a periodic job scheduler that, unlike the cron daemon, does not assume the machine is running continuously, making it suited to laptops and desktops that sleep or power off; it reads jobs from anacrontab and tracks last-run timestamps in a spooldir. Debian distributes software through three main branches — stable (currently Debian 13 "Trixie"), testing (the next release in preparation), and unstable (Sid) — so a package reaching testing/sid can also flow into derivatives like Ubuntu and Kali. The comparison to xz-utils refers to the March 2024 incident (CVE-2024-3094), where a trusted contributor spent years building credibility before inserting a backdoor into a widely used compression library.

<details><summary>References</summary>
<ul>
<li><a href="https://www.man7.org/linux/man-pages/man8/anacron.8.html">anacron (8) - Linux manual page - man7.org</a></li>
<li><a href="https://www.linuxteck.com/debian-stable-vs-testing-vs-sid/">Debian Stable vs Testing vs Sid Explained: 3 Branches (2026)</a></li>
<li><a href="https://en.wikipedia.org/wiki/XZ_Utils_backdoor">XZ Utils backdoor - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters mapped the exact affected distribution versions and flagged that Debian stable users are safe, while questioning how such a large, pointless change to an old and stable package was merged — wondering whether it was merely rubber-stamped. Others analyzed the attacker's likely target and constraint set (anacron's dependents are mostly desktop/laptop task packages, and the /tmp payload requires write access), and shared a refined grep detection command after discovering in a VM that anacron's mail-header mutation inflates the payload beyond 4096 bytes.

**Tags**: `#supply-chain-security`, `#backdoor`, `#linux`, `#open-source-security`, `#package-management`

---

<a id="item-2"></a>
## [Researcher details full zero-click AirDrop exploit chain via TLS bug](https://calif.io/research/airdrop) ⭐️ 8.0/10

A security researcher has published a full zero-click AirDrop exploit chain that combines a TLS flaw in AirDrop with an iOS PDF viewer vulnerability. The chain is presented as a complete remote compromise path requiring no user interaction. This suggests an attacker could compromise an iPhone without persuading the user to tap, open a file, or approve a prompt, raising the risk for AirDrop users and especially high-value targets. It also shows how chaining a network-protocol flaw with a local parser exploit can bypass multiple layers of iOS defense. According to community discussion, the chain relies on a forged identity so the AirDrop request appears to come from a trusted device or even the victim's own device; Lockdown Mode asks before accepting a file, but the forged identity still works. Commenters also mention that the researcher is reportedly holding three additional critical iOS exploits, including a sandbox escape, while the public summary does not specify affected iOS versions or CVE identifiers.

hackernews · tech234a · Dec 24, 21:42 · [Discussion](https://news.ycombinator.com/item?id=51043148)

**Background**: AirDrop is Apple's proximity file-sharing feature, built on Apple Wireless Direct Link (AWDL), a proprietary 802.11-based ad hoc protocol that lets devices discover and connect directly without a router or internet access. Because nearby devices can initiate AirDrop connections to an iPhone, flaws in its pairing and authentication layer are especially sensitive. Zero-click means the victim does not need to tap a link, open a file, or approve a prompt for the attack to trigger. PDF viewers are recurring exploit targets because PDF is a complex format with many parsers and embedded features, which makes memory-corruption bugs more likely.

<details><summary>References</summary>
<ul>
<li><a href="https://portswigger.net/research/fickle-pdfs-exploiting-browser-rendering-discrepancies">Fickle PDFs: exploiting browser rendering discrepancies</a></li>

</ul>
</details>

**Discussion**: Commenters expressed alarm at how frequently iOS PDF viewers are exploitable and questioned why the viewer or library is not more strictly sandboxed. They also pressed whether the researcher disclosed the three other critical iOS exploits, including a sandbox escape, to Apple, and noted that Lockdown Mode's confirmation prompt is undermined by forged AirDrop identities.

**Tags**: `#security`, `#iOS`, `#AirDrop`, `#exploit-chain`, `#zero-click`

---

<a id="item-3"></a>
## [ARM Hackintosh Gets a Custom Metal Driver for AMD RDNA3 GPUs](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling published a blog post documenting an ARM-based Hackintosh — macOS running on a non-Apple ARM machine, a System76 Thelio Astra — together with a custom Metal driver he wrote for AMD RDNA3 GPUs, an architecture Apple has never supported in macOS. It demonstrates that discrete GPU acceleration on non-Apple ARM hardware is achievable, a key missing piece for the small but growing ARM Hackintosh scene, and it underlines how locked-down Apple's graphics driver stack remains. Metal is not publicly specified for third-party driver authors, so writing a driver for RDNA3 requires reverse engineering the interface, and a commenter offered to run the resulting driver against the metal2vulkan conformance suite to validate it.

hackernews · trollied · Dec 24, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51039008)

**Background**: Metal is Apple's low-overhead graphics and compute API used across macOS and iOS, and Apple ships closed drivers only for the specific GPUs in its own Macs — Intel-based Macs had some AMD support, but Apple silicon macOS has none for discrete AMD cards. A Hackintosh is macOS running on non-Apple hardware; historically that meant Intel PCs, but projects like HackintARM and Snapintosh have recently shown unmodified macOS booting on non-Apple AArch64 machines. RDNA3 is AMD's Radeon RX 7000 series GPU architecture, which no version of macOS has ever officially supported.

**Discussion**: Commenters were enthusiastic and largely nostalgic, with long-time Hackintosh users recalling building Macs on a budget and debugging kernel panics and kext installers, while metal2vulkan's author offered his conformance suite to validate the driver. One dissenting voice argued that Apple's hardware is best-in-class and it's the OS, not the hardware, that people want to escape.

**Tags**: `#hackintosh`, `#metal`, `#amd-gpu`, `#arm`, `#gpu-drivers`

---

<a id="item-4"></a>
## [Dutch court orders Meta to halt smart glasses sales over bystander privacy](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 8.0/10

A Dutch court ruled in summary proceedings that Meta must stop selling its smart glasses in the Netherlands, siding with privacy group The Firewall and the Offlimits foundation. The judges reasoned that the glasses look like ordinary eyewear, leaving bystanders to guess in any situation whether they are being filmed and whether a recording indicator LED is visible. This is an early instance of a court treating a wearable's form factor — not just its data practices — as the privacy harm at issue, which could set a precedent for regulating camera glasses across Europe. It may complicate Meta's commercial rollout of Ray-Ban-style glasses and encourage consumer groups to seek similar injunctions in other EU jurisdictions. The order arose from a kort geding (summary injunction) brought by consumers rather than a regulator, and covers sales in the Netherlands while the underlying dispute continues. Meta's glasses do carry a capture LED on the right temple and an August 2026 firmware update added tamper detection, but privacy advocates note that a simple sticker can still defeat the light.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**Background**: Meta's smart glasses are built with eyewear giant Luxottica's Ray-Ban brand and can capture photos and video hands-free, with a small white LED as the only outward sign of recording. Dutch criminal law (Articles 139a–b and 441b of the Penal Code) already restricts secretly filming or audio-recording people in public, and GDPR requires a lawful basis for capturing bystanders' personal data. European courts are increasingly being asked whether the look of such devices makes bystander consent impossible to obtain in practice.

<details><summary>References</summary>
<ul>
<li><a href="https://www.pcmag.com/explainers/are-you-being-secretly-recorded-heres-how-to-spot-smart-camera-glasses">Are You Being Secretly Recorded? Here's How to Spot Smart ...</a></li>
<li><a href="https://www.techbuzz.ai/articles/meta-s-always-recording-smart-glasses-raise-privacy-stakes">How to Tell If Meta Ray-Ban Glasses Are Recording (And Why ...</a></li>
<li><a href="https://gdprlocal.com/gdpr-for-wearable-technology/">GDPR for Wearable Technology: Compliance Guide</a></li>

</ul>
</details>

**Discussion**: Commenters largely backed the plaintiff group, with one quoting the court's reasoning approvingly and another pointing out that secretly filming or audio-recording strangers in public is already a criminal offence in the Netherlands. Critics asked why retail CCTV and a phone in a shirt pocket are treated differently, and one noted that Luxottica was also sued while the Ray-Ban brand — popular as a status symbol — largely escaped mention.

**Tags**: `#privacy`, `#Meta`, `#smart-glasses`, `#regulation`, `#Netherlands`

---

<a id="item-5"></a>
## [Jensen Huang: Nvidia Will Become a Frontier AI Model Company](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 8.0/10

Jensen Huang announced that Nvidia is repositioning itself as a frontier AI model company while shifting its hardware business toward a subscription-like model in which Nvidia retains ownership of its chips. Speaking about chip location and end-use, Huang said "rather than selling the product, we're essentially going to be renting the product." Nvidia is the dominant supplier of the GPUs that OpenAI, Anthropic, Google and others train their models on, so entering model development puts it in direct competition with its own customers. The shift from selling chips to renting them could reshape data-center economics and Nvidia's revenue accounting, and it signals that a hardware vendor now sees model ownership as strategic. According to reports, Nvidia would keep ownership of the complete AI systems it supplies to regional cloud providers for their entire useful life and track where each system is and who uses it, a framework Huang first floated as a measure to prevent illegal export and use of Nvidia hardware. The move from sales to leasing could add fresh accounting complexity to Nvidia's books.

hackernews · theanonymousone · Dec 24, 11:33 · [Discussion](https://news.ycombinator.com/item?id=51036170)

**Background**: Nvidia designs the GPUs and full systems that underpin most large-scale AI training, and its customers include the leading model developers as well as cloud providers. Export controls on advanced AI chips have made it harder for vendors to know where their hardware ends up, which is why tracking and retained ownership are being framed as compliance tools. Frontier models are the largest, most expensive class of AI systems, trained at massive scale on thousands of accelerators, so the companies that build them are also Nvidia's biggest buyers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.barrons.com/articles/nvidia-leasing-hardware-megaspeed-exports-219f1d1b">Did Nvidia Just Change Its Business Model? - Barron's</a></li>
<li><a href="https://fourweekmba.com/ai-nvidias-rent-not-sell-plan-explained-who-owns-the-gpus/">Nvidia’s Rent-Not-Sell Plan, Explained: Who Owns the GPUs</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/nvidia-chips-rental-model-could-033109771.html?fr=sycsrp_catchall">Nvidia’s Chips Rental Model Could Offer ‘Substantially More ...</a></li>

</ul>
</details>

**Discussion**: Commenters widely praised Huang for turning export-control pressure into a new growth engine, while warning that competing with its own customers is risky — one invoked the 3dfx cautionary tale of a company that ended up acquired by Nvidia. Others noted that robotics and factory use cases will keep demand for on-premise inference hardware for latency, safety and continuity reasons, and that the biggest obstacle to Nvidia building frontier models is talent, since the small group of people who know how to train them is concentrated at OpenAI, Anthropic and Google DeepMind and often ideologically aligned with AI safety.

**Tags**: `#nvidia`, `#ai-industry`, `#business-model`, `#llm`, `#hardware`

---

<a id="item-6"></a>
## [Notre Dame sensor diagnoses four deadly diseases in under an hour from a small blood sample](https://conductorshare.nd.edu/news/new-technology-can-diagnose-four-deadly-diseases-in-an-hour/) ⭐️ 7.0/10

Researchers at the University of Notre Dame have demonstrated a diagnostic technique that uses the Brownian motion of micron-sized, metal-coated "Janus" beads binding to exosomes in a small blood sample to identify four deadly diseases in less than an hour. The approach replaces bulky lab instrumentation with an optical readout of how the beads rotate and scatter light once they attach to disease-linked exosomes. If the technique generalizes beyond the four target diseases, it could enable cheap, fast point-of-care screening that bypasses centralized labs and long turnaround times. That would matter most in low-resource and emergency settings where early detection of conditions like cancer, sepsis, or cardiovascular disease is bottlenecked by test availability. The beads are fluorescent microparticles coated with metal on one side, so they are only visible when the metal faces away from the detector; when they bind to exosomes their Brownian motion and rotation change measurably, and the analysis infers the disease signature from that motion. The work is still a lab-stage proof of concept covering four diseases, with no reported clinical validation or commercial deployment yet.

hackernews · giuliomagnifico · Dec 24, 10:20 · [Discussion](https://news.ycombinator.com/item?id=51035653)

**Background**: Exosomes are tiny lipid-bound vesicles that cells release into the bloodstream and other fluids, carrying proteins and nucleic acids that can serve as disease signals; exosome biosensing is an active research area because it enables minimally invasive "liquid biopsy." Janus particles are asymmetrical particles with two faces having different surface properties, a design being explored for point-of-care testing because the asymmetry allows directional binding and orientation-dependent optical behavior. Brownian motion is the random thermal jostling of particles suspended in a fluid, and here it acts as the measurement signal rather than unwanted noise.

<details><summary>References</summary>
<ul>
<li><a href="https://www.mdpi.com/2079-6374/12/9/689">Application of Janus Particles in Point-of-Care Testing - MDPI</a></li>
<li><a href="https://www.sciencedirect.com/science/article/pii/S0956566325002362">Biosensor-based methods for exosome detection with ...</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC12384618/">Cutting-Edge Sensor Technologies for Exosome Detection ...</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly positive but substantively skeptical: one linked the actual published study and walked through the Janus-bead/exosome Brownian-motion sensing mechanism, several revived Theranos comparisons as a caution about single-drop claims, and one argued that minimizing blood volume is the wrong goal if a larger draw yields more accurate and comprehensive results. Others asked how far the approach generalizes beyond the initial four diseases and what the hardest technical step in the detection is.

**Tags**: `#medical-diagnostics`, `#biotech`, `#exosome-sensing`, `#hacker-news`, `#research`

---

<a id="item-7"></a>
## [Show HN: 5.3 km of the Berlin Wall rebuilt in 3D with 1984 graffiti](https://mackgrenfell.com/berlin-wall) ⭐️ 7.0/10

A developer has published an interactive web project at mackgrenfell.com that rebuilds 5.3 km of the Berlin Wall in 3D as it stood in June 1984, placing archival graffiti in its original positions, naming the people who died there, and tracking where some wall segments ended up. The project reached the front page of Hacker News with 223 upvotes and 88 comments, where it was praised as a concept but heavily criticized for using generative AI to recreate graffiti rather than the original photographs. The project shows both the promise and the pitfall of applying generative AI to cultural heritage: it makes an inaccessible historical site explorable in a browser, but AI inpainting of incomplete photographic references visibly alters the artwork, erasing meaning and creative intent. The debate highlights that for digital humanities work, faithful sourcing of archival material matters more than smooth visual completion. Commenters found concrete errors, such as an anti-war piece where an AK-47 snapped in half above the word “peace” was regenerated by the model as a vague childlike handgun, and a memorial structure and wreath to Ernst Mundt being rendered as paint on the wall even though it visibly rises above the wall and is labeled “in front of the wall” in the caption. Several suggested projecting the archival photographs onto the wall geometry where available instead of generating new artwork.

hackernews · mektrik · Dec 24, 11:07 · [Discussion](https://news.ycombinator.com/item?id=51035998)

**Background**: The Berlin Wall divided East and West Berlin from August 13, 1961 until November 9, 1989, and its western side became a canvas for thousands of graffiti pieces painted by visitors and residents. Because the wall was largely demolished after 1989 and surviving segments have been relocated or painted over, archival photographs — many held by institutions such as the Bild archive of the Bundesarchiv and the Berlin Wall Foundation — are the main record of what the wall looked like. Generative image inpainting is the technique of filling in missing or unclear regions of an image with an AI model, and it is commonly used when archival photos only partially capture a surface.

<details><summary>References</summary>
<ul>
<li><a href="https://mackgrenfell.com/berlin-wall">The Berlin Wall, reconstructed</a></li>
<li><a href="https://websitedesignawards.com/site/the-berlin-wall-reconstructed">The Berlin Wall, reconstructed — Site of the Day, 8.6/10 ...</a></li>
<li><a href="https://www.mdpi.com/2073-8994/18/1/94">Image Inpainting Methods: A Review of Deep Learning ... - MDPI</a></li>

</ul>
</details>

**Discussion**: The 88-comment thread is broadly positive about the concept — “this is an amazing concept,” “still amazing” — but nearly unanimous in criticizing the AI-recreated graffiti as simplified or simply wrong, with several users citing side-by-side comparisons to the Bundesarchiv original photos. Some also raised a cultural concern that personal graffiti from forty years ago is being commodified and fed through an algorithm, while the creator acknowledged the need to use the original artwork.

**Tags**: `#3D reconstruction`, `#generative AI`, `#digital humanities`, `#web graphics`, `#Berlin Wall`

---

<a id="item-8"></a>
## [Tencent Hunyuan Launches Hy4 Flash: 224B MoE With 12B Active, 1M Context](https://t.me/zaihuapd/45978) ⭐️ 7.0/10

Tencent Hunyuan released Hy4 flash, a multimodal Mixture-of-Experts model with 224B total parameters and only 12B activated per token, supporting a 1M-token context window. Tencent says its overall performance is slightly better than Hy4 preview while its per-task cost on the internal WorkIndex benchmark is 1/13 that of Hy4 preview and 1/20 that of the full Hy4, with API pricing set at ¥0.5 per million input tokens and ¥2 per million output tokens. The release pushes cost-efficiency rather than raw capability, and the claimed 13x–20x per-task cost reduction is aimed squarely at cost-sensitive production deployments where token prices and per-task spending directly determine whether agentic workloads are viable. Tencent has also said the model will be open-sourced, which would put another large multimodal open-weight model into competition with Chinese and international rivals. Hy4 flash is already live on Tencent's TokenHub cloud service, WorkBuddy and the Yuanbao assistant, with a promotional window before November 30 offering free use on WorkBuddy and 50% off API calls. Note that the headline 1/13 and 1/20 figures refer to end-to-end per-task cost on Tencent's internal WorkIndex set — which factors in output length, tool-call counts and runtime — rather than to per-token pricing, and the model is an efficiency-focused incremental release rather than a capability breakthrough.

telegram · zaihuapd · Dec 24, 07:34

**Background**: Mixture-of-Experts (MoE) models replace a single dense feed-forward network with many expert sub-networks, and a routing mechanism activates only a small subset for each token — so a 224B-total model can run with roughly 12B active parameters per token, cutting inference compute while keeping large model capacity. This is why "total parameters" and "active parameters" are distinct numbers, and why a model's per-million-token price is not the same as its per-task cost: shorter outputs, faster inference and fewer tool calls can lower end-to-end cost even at similar token prices. Tencent argues Hy4 flash reduces task cost through architecture optimization and reinforcement learning rather than through pricing alone.

<details><summary>References</summary>
<ul>
<li><a href="https://cloud.tencent.com/developer/techpedia/2753/22719">Hy4 flash 的单任务成本与竞品模型相比处于什么水平？</a></li>
<li><a href="https://blog.csdn.net/weixin_32830601/article/details/162467195">MoE模型参数激活机制深度解析：原理、误区与工程实践-CSDN博客</a></li>
<li><a href="https://codexqa.cn/articles/tencent-hy4-flash-workindex-zh">单任务成本是 Hy4 的 1/20：混元用 WorkIndex 评 Hy4 flash 的日常工...</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#MoE`, `#Tencent Hunyuan`, `#open-source`, `#inference-cost`, `#multimodal`

---

<a id="item-9"></a>
## [Eight Tech Giants Endorse U.S. Guidance on Post-Quantum Cryptography Migration](https://t.me/zaihuapd/45990) ⭐️ 7.0/10

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle issued a joint statement declaring strong support for U.S. government guidance that urges organizations to adopt the algorithms in NIST's post-quantum cryptography (PQC) standards and to speed up migration, adding that they are working to help organizations and governments implement the change across the internet. The statement follows a December 1 NSA cybersecurity advisory recommending that national security system operators immediately accelerate PQC migration, starting with an inventory of cryptographic assets and upgrading TLS to 1.3. The eight signatories collectively operate a large share of global cloud infrastructure, browsers, operating systems and AI services, so their public endorsement signals that post-quantum migration has shifted from standards-making to actual deployment pressure on the wider ecosystem. Organizations handling long-lived sensitive data — and the security and infrastructure engineers who support them — now face a clearer expectation to inventory their cryptography and begin hybrid deployments rather than wait for a final deadline. The NSA advisory's concrete first steps are compiling a cryptographic asset inventory (often called a cryptographic bill of materials, or CBOM) and moving to TLS 1.3, with NIST's three standards — ML-KEM for key encapsulation plus ML-DSA and SLH-DSA for digital signatures — already available for immediate use. Hybrid key exchange such as X25519MLKEM768, which combines a classical elliptic-curve scheme with ML-KEM, is already shipping in current browsers and TLS libraries, though the joint statement itself is an endorsement rather than new technical research and sets no binding timeline.

telegram · zaihuapd · Dec 25, 03:01

**Background**: Post-quantum cryptography refers to algorithms designed to resist attacks from future quantum computers, which would run Shor's algorithm to break the RSA and elliptic-curve cryptography that underpins most of today's TLS traffic. NIST ran a multi-year standardization process and finalized three standards in 2024: ML-KEM (derived from CRYSTALS-Kyber), ML-DSA (from CRYSTALS-Dilithium), and SLH-DSA (from SPHINCS+), the last intended as a hash-based backup in case lattice-based ML-DSA proves vulnerable. The urgency comes largely from "harvest now, decrypt later" attacks, in which adversaries record encrypted traffic today and store it until a quantum computer can decrypt it, meaning data with long secrecy requirements is already at risk.

<details><summary>References</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC</a></li>
<li><a href="https://en.wikipedia.org/wiki/NIST_Post-Quantum_Cryptography_Standardization">NIST Post-Quantum Cryptography Standardization - Wikipedia</a></li>
<li><a href="https://www.sonarsource.com/blog/why-you-need-a-cbom/">Cryptographic Bill of Materials (CBOM) | Crypto Agility | Sonar</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#security`, `#NIST standards`, `#TLS 1.3`, `#industry announcement`

---