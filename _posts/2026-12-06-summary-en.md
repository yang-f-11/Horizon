---
layout: default
title: "Horizon Summary: 2026-12-06 (EN)"
date: 2026-12-06
lang: en
---

> From 32 items, 14 important content pieces were selected

---

1. [Anthropic and OpenAI Restrict Publication of New Cryptography Findings](#item-1) ⭐️ 8.0/10
2. [OpenSSH switches default generated key type to ECDSA NIST P-384](#item-2) ⭐️ 8.0/10
3. [Hacker News Debates Whether P-256 Elliptic-Curve Cryptography Is 'Cooked'](#item-3) ⭐️ 8.0/10
4. [NIST to accelerate retirement of quantum-vulnerable cryptography](#item-4) ⭐️ 8.0/10
5. [Bitter Lesson Doesn't Apply Cleanly to Agent Memory, Blog Argues](#item-5) ⭐️ 7.0/10
6. [DKIM's unlucky launch: 20 years of CVE-2008-0166 in email keys](#item-6) ⭐️ 7.0/10
7. [Essay Argues Buying Attention Costs Startups $100k](#item-7) ⭐️ 7.0/10
8. [ESLint maintainers push back on recurring "rewrite it in Rust" requests](#item-8) ⭐️ 7.0/10
9. [Anthropic: Most 2026 Claude Models Trained Below 10²⁶ FLOPs, Urges Lower Regulatory Threshold](#item-9) ⭐️ 7.0/10
10. [Huang: Trump Sought 50% of Nvidia China Chip Sales, Settled at 25%](#item-10) ⭐️ 7.0/10
11. [TSMC Adds $100B Arizona Investment as Q2 Profit Jumps 77% to Record High](#item-11) ⭐️ 7.0/10
12. [OpenAI Shifts North Star From Users to Revenue Ahead of 2027 IPO](#item-12) ⭐️ 7.0/10
13. [Musk Admits Tesla HW3 Chip Defect Affecting About 4 Million Vehicles](#item-13) ⭐️ 7.0/10
14. [Intel Confirms Hyper-Threading Hardware Defect Across Multiple Core Generations, With No Fix](#item-14) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [Anthropic and OpenAI Restrict Publication of New Cryptography Findings](https://www.anthropic.com/news/joint-statement-cryptography) ⭐️ 8.0/10

Anthropic and OpenAI published a joint statement announcing that they have restricted access to recent cryptography-related findings, tightened security around their most capable models, and are not publishing their methods or exact discovery timelines. The statement invokes Turing Award-winning cryptographer Shafi Goldwasser's argument that slowing legitimate research will not prevent adversaries from making similar discoveries. Two of the leading AI labs jointly withholding a security-relevant research result is highly unusual and could set a precedent for how AI companies handle dual-use discoveries. If the finding genuinely weakens widely deployed elliptic-curve cryptography, defenders and infrastructure operators need enough information to make sound risk-management decisions. Neither statement discloses technical specifics, the affected curves or systems, or when the work might be published, and the submitted link itself is only a pointer to the two companies' statements. Commenters highlight a tension in the text, which cites Goldwasser against suppressing research while simultaneously stating that the companies are restrictively handling their own findings.

hackernews · aghuang · Dec 5, 17:22 · [Discussion](https://news.ycombinator.com/item?id=50775641)

**Background**: Elliptic-curve cryptography (ECC) underpins much of modern secure communication, including TLS and messaging apps, and its security rests on the hardness of the elliptic-curve discrete logarithm problem (DLP). Because of generic attacks such as Pollard's rho, an N-bit curve is generally believed to provide roughly N/2 bits of security, which is why 256-bit curves are considered to offer about 128-bit security. Responsible-disclosure norms in security research normally involve privately notifying affected vendors before publishing details, and this joint statement is notable because the labs are withholding the work entirely rather than following a coordinated timeline.

**Discussion**: The Hacker News thread (roughly 1,000 points and nearly 700 comments) is largely skeptical of the secrecy: one top commenter argues that since both companies independently made the discovery, others with similar resources could too, and that defenders gain nothing from being kept in the dark. Others point out the apparent contradiction between citing Goldwasser against research suppression and practicing suppression, while noted cryptographer djb's remark is quoted to the effect that a break of curves like NIST P-256 can be certified convincingly without revealing the attack itself. A widely shared hypothesis holds that a new algorithm reduces the security of an N-bit elliptic-curve key from N/2 bits to N/3 bits, though this remains unconfirmed speculation.

**Tags**: `#cryptography`, `#responsible-disclosure`, `#AI-safety`, `#elliptic-curve-cryptography`, `#industry-announcement`

---

<a id="item-2"></a>
## [OpenSSH switches default generated key type to ECDSA NIST P-384](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8) ⭐️ 8.0/10

A commit in the OpenSSH portable repository (5b63da24) changes the default key type produced by ssh-keygen from Ed25519 to ECDSA on the NIST P-384 curve. The very next commit (fc6f2653) adds support for composite ML-DSA-87 / ECDSA-P384 post-quantum keys, implemented according to the IETF SSH composite-signature draft. OpenSSH is one of the most widely deployed security-critical tools, so a change to its default key type silently alters what millions of newly generated host and user keys will look like across servers and clients. Pairing that shift with hybrid post-quantum key support signals that practical PQC migration has begun in the SSH ecosystem, well before large-scale quantum computers arrive. P-384 provides roughly 192-bit classical security versus about 128-bit for Ed25519/Curve25519, but critics point out that Curve448 offers a larger ~224-bit margin plus nothing-up-my-sleeve parameters and less NSA association. The composite scheme deliberately keeps a classical ECDSA component alongside the lattice-based ML-DSA-87 (the highest security level of the Dilithium-derived NIST standard), so keys remain safe if either algorithm is later broken.

hackernews · throw0101d · Dec 5, 12:51 · [Discussion](https://news.ycombinator.com/item?id=50772977)

**Background**: ssh-keygen has changed its default key type several times: from RSA to ECDSA, then to Ed25519 since OpenSSH 6.5 in 2013, because Ed25519 offers strong security with small, fast keys. ECDSA is the Elliptic Curve Digital Signature Algorithm, which signs data with a private key and verifies it with a public key, delivering RSA-level security with much smaller keys; P-384 is one of the NIST-standardized curves it can use. ML-DSA (formerly Dilithium, from the CRYSTALS family) is a NIST-approved post-quantum signature algorithm designed to resist attacks from quantum computers. Because post-quantum algorithms are newer and less battle-tested, the industry favors "composite" or hybrid keys that combine a classical and a post-quantum algorithm so that security holds if either one fails.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/ML-DSA">ML-DSA - Wikipedia</a></li>
<li><a href="https://en.m.wikipedia.org/wiki/Elliptic_Curve_Digital_Signature_Algorithm">Elliptic Curve Digital Signature Algorithm - Wikipedia</a></li>
<li><a href="https://www.digicert.com/insights/post-quantum-cryptography/mldsa">ML-DSA | Post-Quantum Cryptography | DigiCert Insights</a></li>

</ul>
</details>

**Discussion**: The 293-comment thread is technically substantive: several readers question why Curve448 is not preferred over P-384, citing its larger security margin, nothing-up-my-sleeve parameters and lack of NSA affiliation, while others note Curve448's poor support across internet standards. A Bitcoin-focused commenter raises the downstream risk of old wallets with exposed public keys and the possibility of a fork to lock them out, and another commenter offers operational advice: back up existing keys, test the new key against the oldest servers of each distribution before removing the old authorized_keys entry.

**Tags**: `#OpenSSH`, `#cryptography`, `#post-quantum`, `#elliptic-curve`, `#security`

---

<a id="item-3"></a>
## [Hacker News Debates Whether P-256 Elliptic-Curve Cryptography Is 'Cooked'](https://www.int08h.com/post/how-cooked-are-your-keys/) ⭐️ 8.0/10

A blog post titled "Yes, P-256 is probably cooked" on int08h.com sparked a large Hacker News thread (266 points, 144 comments) arguing over whether NIST's P-256 elliptic curve has been meaningfully weakened. No official cryptanalytic breakthrough was published, and the debate hinges on interpreting hints — including claims about shifting government guidance — that point to an elliptic-curve-specific attack rather than a general one. P-256 underpins a huge share of deployed public-key infrastructure, including TLS certificates, code signing and FIDO2/WebAuthn hardware security keys, so even a partial weakening would force a costly migration across the ecosystem. As commenters note, it would also mean encrypted traffic captured today could plausibly be decrypted in the future, turning secrets like API keys and passwords sent over HTTPS into plaintext retroactively. Commenters stress that this looks like a "little b" break rather than a full break: if P-384 and RSA-2048 remain safe, the practical damage is limited to targets protected at roughly 128-bit strength. Discussion of attack complexity centers on whether a new algorithm might reach O(2^(n/3)) or even O(2^(n/4)) instead of the ~2^128 classical cost of breaking P-256, with several readers pointing out that even 2^(n/3) is still wildly impractical with current hardware.

hackernews · int08h · Dec 5, 17:37 · [Discussion](https://news.ycombinator.com/item?id=50775795)

**Background**: P-256, also known as secp256r1 or NIST P-256, is an elliptic curve standardized by NIST and used with ECDSA and ECDH in TLS, hardware tokens such as YubiKey, and many secure messaging protocols. Elliptic-curve cryptography gets roughly 128 bits of security from a 256-bit key because the best known attacks must solve the elliptic-curve discrete logarithm problem in about 2^128 steps. A "little b" break means reducing that effective security level, whereas a full break would let an attacker recover private keys outright. Suspicion around NIST curves has lingered since the Dual_EC_DRBG scandal raised concerns about NSA influence over standards bodies.

**Discussion**: The overall mood is skeptical but uneasy: commenters doubt the strongest claims yet take the implications seriously. dragontamer argues that if P-384 and RSA-2048 stay safe this is only a "little b" break, and finds it deeply strange that any new mathematics would kill ECC-256 but leave RSA-2048 standing, while TheBlight bets on a theoretical attack giving roughly a one-third reduction in security strength that still needs undiscovered intermediate optimizations. SkyPuncher warns about harvest-now-decrypt-later exposure of credentials, ibobev questions whether even an O(2^(n/3)) algorithm is remotely practical, and peatmoss jokes about regretting a recent YubiKey Bio purchase.

**Tags**: `#cryptography`, `#elliptic-curves`, `#P-256`, `#security`, `#NSA`

---

<a id="item-4"></a>
## [NIST to accelerate retirement of quantum-vulnerable cryptography](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security) ⭐️ 8.0/10

NIST announced it will soon publish a revised, accelerated timeline for retiring cryptography that is vulnerable to quantum computers, though it did not give a specific publication date. The agency said that after reviewing research findings reported by Anthropic, it retains confidence in the security of its own post-quantum cryptography standards, and it urged organizations to migrate to post-quantum algorithms faster, prioritizing high-risk and critical applications and systems. NIST timelines function as de facto global deadlines, so compressing the deprecation schedule forces enterprises, cloud providers, and embedded/OT vendors to rework long-term security roadmaps that often span a decade or more. The explicit call to prioritize critical systems signals that migration should begin now rather than after the standards-retirement dates arrive. The statement does not name specific algorithms or new deadlines, and the date given in the report (2026-12-03) appears inconsistent with the "will soon publish" framing, so the exact schedule remains unconfirmed. Notably, NIST's reaffirmation of confidence came specifically in response to external research attributed to Anthropic, suggesting the review focused on updated estimates of the resources needed to break current public-key cryptography.

telegram · zaihuapd · Dec 5, 14:16

**Background**: Public-key algorithms such as RSA and elliptic-curve cryptography (ECC) underpin TLS, code signing, and most secure boot and identity systems, but a sufficiently large quantum computer running Shor's algorithm could break them. NIST responded by running a multi-year standardization process that produced post-quantum algorithms such as ML-KEM (FIPS 203), ML-DSA (FIPS 204), and SLH-DSA (FIPS 205), designed to resist both classical and quantum attacks. A draft guidance document (NIST IR 8547) previously proposed deprecating RSA and ECC around 2030 and disallowing them by 2035, with the accelerated timeline now under discussion tightening those dates. The urgency is driven partly by "harvest now, decrypt later" attacks, in which encrypted traffic is recorded today to be decrypted once quantum hardware matures.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Quantum_mechanics">Quantum mechanics - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NIST`, `#security standards`, `#migration`, `#quantum computing`

---

<a id="item-5"></a>
## [Bitter Lesson Doesn't Apply Cleanly to Agent Memory, Blog Argues](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) ⭐️ 7.0/10

A blog post on hatchery.build argues that Rich Sutton's "bitter lesson"—the idea that general methods which scale with compute eventually beat hand-crafted, human-engineered heuristics—applies poorly to LLM agent memory, because naive memory systems actively degrade agent behavior rather than improving with scale. The post drew a 189-point, 64-comment Hacker News discussion in which practitioners traded concrete failure modes and described hand-rolled alternatives. Memory has quietly become a default feature of commercial coding agents such as Claude Code, yet there is still no consensus on how to build it well, so a community-validated argument that naive scaling fails has direct implications for anyone shipping or relying on agents. If the bitter lesson really doesn't transfer, teams cannot just throw more storage and retrieval at the problem and must instead invest in curation, scoping, and review pipelines. Commenters describe memory systems that balloon to roughly 50KB of injected memories per session, agents that over-generalize a one-off statement and then "lawyer" against future conflicting requests, and confusion over temporality and scope because users rarely specify either when making statements. The author's proposed remedy is less scaling and more structure: pipelines that classify claims, an ontology for the data, and initially human-in-the-loop review to approve, amend, or resolve conflicting facts.

hackernews · tosh · Dec 6, 00:06 · [Discussion](https://news.ycombinator.com/item?id=50779419)

**Background**: The "bitter lesson" is an influential 2019 essay by AI researcher Rich Sutton arguing that across chess, speech recognition, and computer vision, approaches that leverage massive compute and general learning methods have consistently beaten systems built on hand-crafted human knowledge. LLM agents are models that act over multiple steps, calling tools and reading files, and "memory" refers to context persisted across sessions and injected back into the prompt so the agent can recall earlier preferences, project facts, or decisions. Because a model's context window is finite, memory systems must decide what to store and what to retrieve, and that selection step is where practitioners report things going wrong.

<details><summary>References</summary>
<ul>
<li><a href="https://en.m.wikipedia.org/wiki/Large_language_model">Large language model - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Sentiment on Hacker News was broadly agreeing, with commenters calling naive memory systems a "disaster" and one reporting that their only reliable memory rule was forbidding memories entirely. Several shared homegrown designs—dated directories of specs and research kept off the agent's hot path—while one commenter offered a "grug brain" counterpoint that real memory should update model weights at interaction time rather than squeezing experience into a handful of database columns or markdown files.

**Tags**: `#AI agents`, `#LLM memory`, `#agent architecture`, `#bitter lesson`, `#retrieval systems`

---

<a id="item-6"></a>
## [DKIM's unlucky launch: 20 years of CVE-2008-0166 in email keys](https://dreamstation.systems/personal/dkimdebian.html) ⭐️ 7.0/10

A new article on dreamstation.systems argues that DKIM's standardization happened to coincide with the Debian OpenSSL bug (CVE-2008-0166), so a portion of the DKIM signing keys deployed in the late 2000s were generated with predictable randomness and remain weak or outright compromised today. The piece ties the mailing-standard timeline (RFC 4871 in 2007) to the bug's lifespan (introduced 2006, fixed 2008) and to the continued presence of affected keys in DNS. DKIM keys that can be derived by an attacker let anyone forge signed mail from the affected domain, undermining the authentication chain that SPF, DKIM and DMARC-based filtering depends on. Because DKIM keys are typically published once in DNS and rarely rotated, a single bad generation event can leave a domain exposed for a decade or more, affecting both the domain owner's reputation and every receiver that trusts its signatures. The Debian patch that caused the flaw removed most entropy sources from OpenSSL's PRNG, leaving essentially the process ID as the only variable input, so key generation produced a small set of guessable outputs — the article notes cases of private keys even being published in DNS by mistake. Hanno Böck's badkeys project and his 2024 disclosure at 16years.secvuln.info scanned the internet and confirmed that a significant number of hosts still use affected keys even after that warning.

hackernews · robinpie · Dec 5, 19:12 · [Discussion](https://news.ycombinator.com/item?id=50776787)

**Background**: DKIM (DomainKeys Identified Mail) is an email authentication method in which the sending domain signs a message with a private key, and receivers verify that signature using a public key published in a DNS TXT record for that domain. It was developed in 2005 from Yahoo!'s DomainKeys and Cisco's Identified Internet Mail, and published as RFC 4871 in 2007. CVE-2008-0166 is a Debian-specific OpenSSL bug: a 2006 maintenance change intended to silence Valgrind warnings crippled the random number generator, so for roughly two years all keys generated on affected Debian and Ubuntu systems — SSH keys, TLS certificates, and DKIM keys alike — were drawn from a tiny, enumerable pool.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/DKIM">DKIM - Wikipedia</a></li>
<li><a href="https://dkim.org/">DomainKeys Identified Mail (DKIM)</a></li>
<li><a href="https://www.cloudflare.com/learning/email-security/dmarc-dkim-spf/">What are DMARC, DKIM, and SPF? - Cloudflare</a></li>

</ul>
</details>

**Discussion**: The discussion adds first-hand context: hannob, author of badkeys, repeats his 2024 point about the timing overlap and confirms that a significant number of affected hosts remain even after his disclosures, while AntiRush links to his Debian conference talk on breaking DKIM. Another practitioner recounts choosing 1024-bit DKIM keys in 2019 because legacy DNS providers could not handle TXT values over 255 characters, only moving to 2048-bit keys this year, and one commenter asks how private keys can end up published in DNS at all.

**Tags**: `#DKIM`, `#Debian OpenSSL bug`, `#CVE-2008-0166`, `#email security`, `#cryptography`

---

<a id="item-7"></a>
## [Essay Argues Buying Attention Costs Startups $100k](https://tornikeo.com/your-attention-costs-100k/) ⭐️ 7.0/10

The essay 'Your Attention Costs $100k' argues that buying attention through marketing agencies now costs around $100,000, with one commenter saying the figure has risen to $200,000. It sparked a 1,103-point Hacker News discussion with 460 comments about whether paid attention actually works. It highlights how visibility has become a capital-intensive input for startups, influencing which products get discovered and forcing founders to treat marketing as a core budget item. The debate also matters to investors and readers trying to distinguish genuine traction from purchased attention. In the thread, a small AI startup CEO says about 80% of cash burn goes to advertising and that cost-per-lead signups are the second-best channel after a sponsored creator video. Commenters also debate whether a $100k spend can act as costly signaling or 'proof of stake' for seriousness, and whether Hacker News itself resists such orchestration.

hackernews · tornikeo · Dec 5, 10:41 · [Discussion](https://news.ycombinator.com/item?id=50772169)

**Background**: The attention economy treats human attention as a scarce commodity and studies how information and marketing compete for it. In this framing, a large marketing spend can work as costly signaling: an expensive action that is credible because it is hard to fake. Hacker News is a widely read technology forum where startup launches and marketing tactics are often scrutinized.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Attention_economy">Attention economy - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters were divided: a startup CEO said paid acquisition works and accounts for roughly 80% of burn, while a devil's-advocate comment framed a $100k spend as costly 'proof of stake' that can signal seriousness. Others questioned whether Hacker News's viral Jev launch was organic or orchestrated and described unease at sensing heavy marketing behind it.

**Tags**: `#attention-economy`, `#marketing`, `#startups`, `#hacker-news-discussion`, `#advertising`

---

<a id="item-8"></a>
## [ESLint maintainers push back on recurring "rewrite it in Rust" requests](https://github.com/eslint/eslint/discussions/21626) ⭐️ 7.0/10

A GitHub discussion on the ESLint repository (discussion #21626), titled "Why not rewrite ESLint in Rust?", has accumulated 223 comments in which maintainers and community members debate whether the JavaScript linter should be ported to Rust. The thread drew a notable intervention from Rust project member Josh Triplett, who asked users not to pester maintainers of the projects they use about Rust rewrites. The thread captures a broader shift in the JavaScript tooling ecosystem, where performance-critical tools such as Oxc/Oxlint, Biome and Rspack are being rebuilt in Rust, and it surfaces the social cost that this trend imposes on volunteer maintainers of long-established JavaScript projects. How ESLint handles this pressure will shape the linting experience of millions of JavaScript and TypeScript developers who rely on it in editors and CI. The thread is a discussion rather than a formal roadmap or vote, so no rewrite commitment has been made; participants instead weigh arguments like "ESLint is fast enough for most users" against the claim that a faster program is simply a better one. Commenters also repeatedly point to Oxlint, the Rust-based linter built on the Oxc (Oxidation Compiler) stack, as an already-available alternative rather than waiting for an ESLint port.

hackernews · ksec · Dec 5, 13:19 · [Discussion](https://news.ycombinator.com/item?id=50773224)

**Background**: ESLint is a widely used linter for JavaScript and TypeScript that is itself written in JavaScript, and its rule and parser plugin ecosystem depends on plugins running as JavaScript code, which complicates any wholesale port to a systems language like Rust. Rust has become a popular target for rewriting developer tooling because it offers C-like performance with memory safety, and Oxc/Oxlint is one such project: a suite of high-performance JavaScript and TypeScript tools written in Rust that includes a linter. "Don't pester maintainers about Rust rewrites" has become a familiar piece of open-source etiquette as more projects receive such requests.

<details><summary>References</summary>
<ul>
<li><a href="https://grokipedia.com/page/oxlint">Oxlint</a></li>

</ul>
</details>

**Discussion**: Sentiment is mixed but leans toward respecting maintainer boundaries: Josh Triplett's plea not to pester maintainers was widely echoed, while others argued that "it's fast enough" should not be used to shut down performance work, with one commenter calling building dev tools and servers in JavaScript a mistake given how JavaScript's inefficiency shows up at CI scale. Several people flagged ESLint's slowness bluntly and pointed to Oxlint as the practical answer, and a commenter linked the Oxc linter documentation directly.

**Tags**: `#eslint`, `#rust`, `#dev-tooling`, `#javascript`, `#performance`

---

<a id="item-9"></a>
## [Anthropic: Most 2026 Claude Models Trained Below 10²⁶ FLOPs, Urges Lower Regulatory Threshold](https://x.com/sam_mccandlish/status/2128885908955160845) ⭐️ 7.0/10

On December 4, Anthropic's Sam McCandlish said that most Claude models the company ships in 2026 will be trained with less than 10²⁶ FLOPs of compute, including some that set new capability ceilings. He argued that a 10²⁶ FLOPs regulatory threshold alone would miss highly capable models, and noted that since June Anthropic has recommended lowering the training-compute threshold for regulating large developers' models to 10²⁵ FLOPs. This is a rare public disclosure from a frontier lab that capability-leading models may fall below the compute thresholds regulators currently use to decide which models get scrutiny, which directly undercuts the assumption that raw training FLOPs track risk. If policymakers accept the argument, more models — and more developers — would be pulled into transparency, evaluation, and reporting obligations. The claim rests on compute alone and says nothing about the training techniques, data, or inference-time scaling behind those capability gains, so it implies thresholds must be paired with other risk indicators. Anthropic's proposed 10²⁵ FLOPs figure is an order of magnitude below the 10²⁶ FLOPs level that has anchored recent frontier-model reporting regimes.

telegram · zaihuapd · Dec 5, 05:22

**Background**: FLOPs (floating-point operations) are used as a rough proxy for how much computation went into training a model, and regulators have adopted compute thresholds to decide which systems count as "frontier" or high-risk. The US executive order on AI from October 2023 used 10²⁶ FLOPs as its reporting trigger, while the EU AI Act presumes systemic risk at 10²⁵ FLOPs. Labs and civil-society groups have debated whether such fixed compute cutoffs still capture the most capable systems as training methods become more efficient.

**Tags**: `#AI regulation`, `#Anthropic`, `#compute thresholds`, `#AI governance`, `#frontier models`

---

<a id="item-10"></a>
## [Huang: Trump Sought 50% of Nvidia China Chip Sales, Settled at 25%](https://www.theinformation.com/briefings/huang-says-trump-asked-50-nvidia-china-chip-sales) ⭐️ 7.0/10

Nvidia CEO Jensen Huang told a closed-door congressional hearing on December 1 that Trump initially demanded a 50% cut of Nvidia's chip sales in China, that Huang countered with 15%, and that the two ultimately settled on 25%. The House Foreign Affairs Committee and the Select Committee on China released the 253-page hearing transcript on the evening of December 4. This is an unusual, on-the-record confirmation that a leading US chipmaker is handing a share of its China revenue directly to the federal government, effectively turning export licensing into a pay-to-export arrangement. It signals that Washington may apply similar revenue-share or equity terms to other semiconductor firms, with direct consequences for AI chip supply chains, US-China tech relations and corporate pricing. Huang also said no one in the Trump administration asked Nvidia for an equity stake, and pointed out that the US government had previously taken a 10% stake in Intel. The figures come from an official 253-page congressional transcript rather than anonymous sourcing, giving the disclosure more weight than earlier press reports of a 15% revenue-share deal.

telegram · zaihuapd · Dec 5, 07:04

**Background**: The US has for years restricted exports of advanced AI chips to China through a Commerce Department licensing system, and under the Trump administration licenses for China-eligible Nvidia parts were reportedly conditioned on the company giving up a share of the resulting revenue. The Intel case is part of the same pattern: in 2025 Washington took a roughly 10% equity stake in the struggling chipmaker. Huang's remarks matter because they confirm, in an official record, how that revenue-share figure was negotiated.

**Tags**: `#Nvidia`, `#semiconductor policy`, `#US-China tech`, `#export controls`, `#AI chips`

---

<a id="item-11"></a>
## [TSMC Adds $100B Arizona Investment as Q2 Profit Jumps 77% to Record High](https://t.me/zaihuapd/45581) ⭐️ 7.0/10

TSMC announced it will invest an additional $100 billion in new fabs in Arizona, bringing its total announced US investment on top of a previously disclosed $165 billion commitment. The same day it reported record second-quarter net profit of NT$706.6 billion (about $22 billion), up 77% year over year and well above the NT$632.6 billion market consensus, while raising its 2026 capital expenditure guidance to $60-64 billion. TSMC is the world's dominant advanced-node foundry, so its spending plans effectively set the pace of global AI chip supply and signal how fast advanced manufacturing is shifting onto US soil. The record profit and raised capex guidance reinforce that AI demand remains strong, which matters for Nvidia, AMD, Apple and every hyperscaler dependent on TSMC capacity. CEO C.C. Wei said confidence in the multi-year AI megatrend is unchanged, and the company expects full-year dollar revenue growth of slightly more than 40%. Arizona already hosts some of TSMC's US fabs, and the new outlay pushes the total announced US commitment to roughly $265 billion, though the news did not specify timelines, node allocations or how much of the spending is government-subsidized.

telegram · zaihuapd · Dec 5, 07:53

**Background**: TSMC manufactures chips for customers that design but do not fabricate their own silicon, and it controls the vast majority of the most advanced nodes used in AI accelerators. Advanced fabs cost billions of dollars each and take years to build, so capital expenditure guidance is closely watched as a forward indicator of chip demand. TSMC has been expanding in Arizona largely in response to US policy pressure to onshore critical semiconductor capacity.

**Tags**: `#semiconductors`, `#TSMC`, `#AI infrastructure`, `#manufacturing`, `#geopolitics`

---

<a id="item-12"></a>
## [OpenAI Shifts North Star From Users to Revenue Ahead of 2027 IPO](https://news.bloomberglaw.com/antitrust/openai-tells-staff-to-target-revenue-as-north-star-before-ipo) ⭐️ 7.0/10

OpenAI president Greg Brockman reportedly told staff in an internal memo to prioritize work that drives revenue in the near term, rather than focusing first on expanding the user base. As part of the push to improve its financials before a planned 2027 IPO, OpenAI is said to be adopting "time-discounted revenue" — the present value of future revenue — as its key metric for the next phase. The shift signals that monetization pressure is now overriding the growth-at-all-costs playbook that has defined the consumer AI era, and it could reshape how OpenAI prices products and allocates compute across ChatGPT, the API and enterprise offerings. Because OpenAI is the bellwether for the sector, its new yardstick may push other AI labs and their investors toward revenue-based rather than usage-based valuation logic. The metric in question is a discounted-revenue construct, which weighs near-term cash flows more heavily than usage or sign-ups, and the memo reportedly frames it as the target for the next stage ahead of the 2027 listing timeline. Notably, this is a reported internal directive rather than a published financial policy, and it does not by itself indicate a change to consumer pricing or any confirmed IPO filing.

telegram · zaihuapd · Dec 5, 08:54

**Background**: An IPO (initial public offering) is the process by which a private company lists its shares on a public exchange, and it typically requires several years of audited financials and a credible path to profit — which is why growth-stage AI companies face pressure to convert popularity into revenue. "Time-discounted revenue" borrows from discounted cash flow (DCF) analysis, a standard valuation method that converts future cash flows into today's value because money received later is worth less than money received now. For a company spending heavily on data centers and compute, investors applying such logic tend to reward predictable, near-term revenue over large but unmonetized user counts.

**Discussion**: Discussion was minimal, with one member offering a blunt reading of the news: that OpenAI is effectively saying it no longer cares about subscription users. The tone was skeptical rather than analytical, treating the pivot as an admission that user growth alone no longer sells the story.

**Tags**: `#OpenAI`, `#IPO`, `#AI industry`, `#monetization`, `#business strategy`

---

<a id="item-13"></a>
## [Musk Admits Tesla HW3 Chip Defect Affecting About 4 Million Vehicles](https://electrek.co/2026/12/04/musk-admits-tesla-hw3-chip-defect-millions/?utm_source=chatgpt.com) ⭐️ 7.0/10

At Tesla's annual shareholder meeting, Elon Musk admitted that the HW3 self-driving chip has a hardware defect affecting about 4 million vehicles, caused by a third-party network controller design issue that leaves effective memory bandwidth at only about one-eighth of AI4 instead of the planned one-third. He also said HW3 owners who already bought FSD can transfer it to a new HW4 vehicle and receive a purchase discount, but no detailed terms were announced. The admission undermines Tesla's earlier promise that HW3 vehicles had the hardware needed for full self-driving and could force owners to pay for upgrades or buy newer cars to access advanced FSD features. It also raises legal, regulatory, and reputational risks for Tesla's autonomy roadmap and affects millions of existing customers. Musk quantified the issue as a third-party network controller design problem that reduces effective memory bandwidth to roughly one-eighth of AI4, compared with an intended one-third. The offered remedy is FSD transfer plus a discount for HW3 owners who already purchased FSD and buy a new HW4 vehicle, but Tesla has not disclosed eligibility, pricing, or timing.

telegram · zaihuapd · Dec 5, 09:48

**Background**: HW3 is Tesla's earlier-generation self-driving computer, while AI4 is its newer successor used in more recent vehicles. FSD, or Full Self-Driving, is Tesla's paid driver-assistance and autonomy software, and Tesla had marketed HW3 vehicles as having the hardware needed for full autonomy. Memory bandwidth is the rate at which a chip can move data to and from memory; a large shortfall can limit how much sensor data the system can process in real time.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Tesla,_Inc.">Tesla, Inc. - Wikipedia</a></li>
<li><a href="https://www.tesla.com/">Electric Cars, Solar & Clean Energy | Tesla</a></li>

</ul>
</details>

**Tags**: `#Tesla`, `#autonomous driving`, `#FSD`, `#hardware defect`, `#AI chips`

---

<a id="item-14"></a>
## [Intel Confirms Hyper-Threading Hardware Defect Across Multiple Core Generations, With No Fix](https://www.notebookcheck.net/Intel-finds-Hyper-Threading-bug-affecting-multiple-Core-CPU-generations-but-has-no-fix-for-it.1468434.0.html) ⭐️ 7.0/10

In its latest processor specification update errata documents, Intel has confirmed a hyper-threading defect catalogued as ADL095, RPL081 and MTL085, which affects 12th Gen Core, 13th/14th Gen Core, first-generation Core Ultra, and some Core Ultra 200U series processors. When hyper-threading is enabled, under certain microarchitectural conditions one logical thread on a physical core can delay instruction execution on its sibling logical thread, and the erratum is currently marked as having no fix. These are some of the most widely deployed consumer and commercial CPUs of the past four years, so a defect that can perturb instruction timing matters to anyone running latency-sensitive, real-time, or correctness-sensitive workloads such as audio processing, trading systems, virtualisation and some cryptography or synchronisation code. It also adds to Intel's recent run of hardware credibility problems, following the 13th/14th Gen Core instability saga. Intel has not disclosed which instructions trigger the erratum or how large the resulting performance penalty is, and the only mitigation mentioned is that motherboard firmware may offer some relief. In practice, the remaining workaround for affected users is to disable hyper-threading in the BIOS, which trades multi-threaded throughput for predictable per-thread timing.

telegram · zaihuapd · Dec 5, 11:23

**Background**: Hyper-Threading is Intel's implementation of simultaneous multithreading (SMT): a single physical core presents two logical threads to the operating system and interleaves their instructions to keep execution units busy, which boosts throughput but means the two threads share microarchitectural resources. Intel publishes 'specification updates' — errata sheets — for each processor family, listing known hardware bugs, their affected steppings, and workarounds, and an erratum marked 'no fix' means the issue cannot be corrected in silicon already shipped. Historically such errata are common and mostly invisible, but ones involving timing or data correctness draw scrutiny because they can surface only in rare race conditions.

<details><summary>References</summary>
<ul>
<li><a href="https://en.m.wikipedia.org/wiki/Intel">Intel - Wikipedia</a></li>
<li><a href="https://en.m.wikipedia.org/wiki/List_of_Intel_processors">List of Intel processors - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#Intel`, `#CPU`, `#hyper-threading`, `#hardware-bug`, `#errata`

---