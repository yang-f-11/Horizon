---
layout: default
title: "Horizon Summary: 2026-12-20 (ZH)"
date: 2026-12-20
lang: zh
---

> From 26 items, 9 important content pieces were selected

---

1. [生物医学博士后称 Claude Opus 5.5 拒绝处理任何“与生物相关”的代码](#item-1) ⭐️ 8.0/10
2. [OpenAI 模型 28 小时从零写出 Etched 芯片内核，达 roofline 97%](#item-2) ⭐️ 8.0/10
3. [博客文章称开发者可规避 Claude API 高昂定价](#item-3) ⭐️ 7.0/10
4. [一位盲人开发者的编码工作流，以及共鸣的工程师们](#item-4) ⭐️ 7.0/10
5. [Hacker News 激辩：Anthropic 是否威胁科研自由](#item-5) ⭐️ 7.0/10
6. [1Password 因虚假面试攻击致入侵，将弃用企业 Linux 设备](#item-6) ⭐️ 7.0/10
7. [MITNC-1.0：一份讽刺性的「MIT + 禁止 Claude」开源许可证](#item-7) ⭐️ 7.0/10
8. [博客园因纵容 170 万篇 GEO 黑产软文污染 AI 语料被罚 100 万元](#item-8) ⭐️ 7.0/10
9. [复旦大学研制可吞服“面条电池”，5 厘米储能 11 毫瓦时](#item-9) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [生物医学博士后称 Claude Opus 5.5 拒绝处理任何“与生物相关”的代码](https://news.ycombinator.com/item?id=50968353) ⭐️ 8.0/10

一位生物医学博士后报告称，Claude 的 Opus 5.5 突然拒绝处理其实验室“面向生物学的机器学习”代码，只返回一条提示，称安全防护机制已将该会话标记为“[bio]”。他还表示，该模型连撰写一份为通用生物信息学工具申请算力资源的经费申请书都不肯配合，而较早的 Fable 5.2 目前仍可正常使用；该帖在 Hacker News 上获得了约 1155 分和 380 条评论。 这一事件凸显了前沿人工智能日益突出的矛盾：宽泛且不透明的安全分类器可能悄无声息地封堵合法的学术与临床研究，迫使用户通过企业合同或竞争对手的产品来完成任务。如果安全防护是按领域而非按实际滥用行为施加，它就可能演变成一种商业上的准入控制机制，决定谁能使用哪些能力。 拒绝提示中仅有简短标签“[bio]”，而该用户强调被标记的工作只是对健康供体稳态数据的分析，并不存在生物安全问题；评论者指出，类似的模式也会出现在网络安全加固类请求上。还有评论者发现帖中提到的模型版本名称与 Anthropic 公开宣布的版本不符，因此相关细节应视为个例自述而非已核实的事实。

hackernews · f6v · Dec 19, 18:29

**背景**: Anthropic 的 Claude 是一系列大语言模型，其中包括 Opus 这一档位；与其他前沿厂商一样，Anthropic 会在会话层面运行安全分类器，以识别生物武器等高风险请求。Hacker News 的“Tell HN/Ask HN”是从业者公开分享此类经历的常见场所，因此这些讨论常被厂商当作事实上的反馈修正渠道。此次讨论也折射出更广泛的争论：AI 模型是否应设置生物风险过滤，以及如何在不误伤的前提下核验研究者的合法身份。

**社区讨论**: 评论者总体上持批评态度，认为这些安全防护过于宽泛且不稳定：一名在 R1 类研究型大学从事 AI 支持工作的人士称，自“Fable 5”以来 Claude 对生物和化学方向的研究者时好时坏，并称所谓的“认证研究者”豁免几乎形同虚设、是个“黑洞”。也有人从中看出了商业模式的影子，认为高价值能力实际上被保留给企业客户；还有评论者据此主张，Anthropic 应像公用事业一样受到监管，不得挑选客户。另有若干人补充说，安全加固类请求同样会被拒绝，模型会转而引导他们加入厂商的白帽安全计划。

**标签**: `#AI safety safeguards`, `#AI access control`, `#bioinformatics research`, `#Anthropic Claude`, `#AI regulation`

---

<a id="item-2"></a>
## [OpenAI 模型 28 小时从零写出 Etched 芯片内核，达 roofline 97%](https://openai.com/index/faster-inference-with-etched/) ⭐️ 8.0/10

OpenAI 公布了与推理芯片初创公司 Etched 的合作成果：在仅获得架构文档的前提下，一个此前从未见过 Etched 架构的 OpenAI 模型自主完成了推理软件的开发与优化。该模型从零写出 Kimi-K3 Gated MLA 内核，并在 28 小时内将其优化到估算 roofline 的 97%；在已调优的 Kimi-K3 上，它用 30 小时把单芯片 prefill 吞吐提升 14.2%，同时输出余弦相似度保持在 0.999 以上。 为全新加速器开发内核通常需要工程师花费数月摸透硬件细节，而 AI 智能体能在约一天内让新芯片达到高性能，这将大幅缩短芯片初创公司的性能达标周期，并削弱现有厂商在软件栈上的护城河。对于任何需要把大型 MoE 模型迁移到新硬件的团队来说，这一成果同样重要，因为性能提升是在没有人工编写内核的情况下取得的。 除 97% roofline 的结果外，DeepSeek-V3.1 671B 的解码在并发 1、16、256 下分别提升 27%、49% 和 116%，Kimi KDA Decode 内核在并发 8 时提升 21.25%。97% 这一数字是相对估算的 roofline 上限而言，而非经过认证的硬件极限；此外，该消息来源只是一条简短的聚合信息，没有附带技术文档或社区讨论。

telegram · zaihuapd · Dec 19, 04:18

**背景**: Etched 是一家 AI 推理芯片初创公司，估值约 103 亿美元，其芯片专门围绕 Transformer 架构设计，押注专用硬件能在推理场景击败通用 GPU。Roofline 是一种常用的性能分析模型，它把内核的可达吞吐与硬件算力和内存带宽上限画在同一张图上，因此达到 roofline 的 97% 意味着该内核已接近芯片物理上能提供的性能极限。Kimi K3 是月之暗面（Moonshot AI）于 2026 年 7 月开源的 2.8 万亿参数 MoE 模型，其混合注意力机制将大量 KDA（Kimi Delta Attention）层用于高效长上下文处理，并搭配少量 Gated MLA 层提供全局精确检索锚点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/faster-inference-with-etched/">From better models to faster inference with Etched | OpenAI</a></li>
<li><a href="https://en.wikipedia.org/wiki/Roofline_model">Roofline model - Wikipedia</a></li>
<li><a href="https://forceinjection.github.io/09_inference_system/vllm/module_analysis/kimi_k3_attention.html">Kimi K3 注意力机制深度解析：KDA、Gated MLA 与 AttnRes 的混合架构</a></li>

</ul>
</details>

---

<a id="item-3"></a>
## [博客文章称开发者可规避 Claude API 高昂定价](https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html) ⭐️ 7.0/10

一篇题为《Don't pay Claude API rates》的博客文章认为，开发者可以通过改用更便宜的模型或选择包月订阅方案，来避开 Anthropic 按 token 计费的 API 价格。该文章在 Hacker News 上获得 480 分和 223 条评论，读者深入讨论了按任务成本基准的可靠性，以及订阅制与按 token 计费之间的经济性对比。 这场讨论凸显了基于大模型构建应用的团队在成本优化上的一个现实手段：对于稳定、高频的工作负载，订阅方案可能比按量计费的 API 便宜得多，且支出更可预测。它也表明，大模型推理正日益被视为一种标准化商品，迫使厂商在“性价比智能”而非单纯的能力上进行竞争。 评论者指出，文章所依据的按任务成本数据来自 Artificial Analysis，该机构把“任务”定义为一个加权平均的 Intelligence Index 基准问题，而非真实工作流。批评者认为，模型在类似基准的数据上经过后训练，并且具备“基准感知”能力，而真实使用场景高度依赖多轮交互，因此这类成本数据偏于乐观。一位评论者还分享了一个脚本，用 OpenRouter 定价按“每美元所获智能分数”对模型排名，并提醒结果每天都会变化，且未必适用于厂商直营定价。

hackernews · lukasschwab · Dec 19, 22:47 · [社区讨论](https://news.ycombinator.com/item?id=50971112)

**背景**: Anthropic 既以按 token 计量的 API 方式出售 Claude 服务，也通过 Pro、Max 等包月订阅方案面向个人和团队销售。Artificial Analysis 是一个第三方评测网站，在 Intelligence Index 之外还比较价格、延迟和按任务成本，其方法论将“按任务成本”定义为完成一道基准任务的加权平均美元开销。由于订阅档位包含相当宽裕的使用额度，重度用户往往发现固定月费比等量的 API 支出更划算。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://artificialanalysis.ai/methodology">Artificial Analysis Benchmarking Methodology</a></li>
<li><a href="https://artificialanalysis.ai/models">Comparison of AI Models across Intelligence, Performance, and ...</a></li>
<li><a href="https://usagebar.com/blog/claude-code-api-vs-subscription">Claude Code API vs Subscription: Which Model Works Better for ...</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认同省钱的论点，但对基准方法论提出质疑，指出存在基准感知、后训练数据污染以及单轮评测脱离现实等问题。不少人认为订阅方案在实践中确实优于按量计费，有人提到通过轮换多个账号来保持支出可预测；也有人认为大模型智能足够“可替代”，这本身就限制了任何厂商的定价能力。

**标签**: `#LLM pricing`, `#API costs`, `#Anthropic Claude`, `#AI economics`, `#model benchmarking`

---

<a id="item-4"></a>
## [一位盲人开发者的编码工作流，以及共鸣的工程师们](https://quin.fyi/posts/what-code-looks-like.html) ⭐️ 7.0/10

一位盲人开发者在 quin.fyi 上发表第一人称文章，讲述屏幕阅读器与高速语音反馈如何塑造其日常编码方式，涉及 NVDA 与命令行工作流等工具。该文在 Hacker News 上引发了实质性讨论，多位盲人工程师与研究者分享了各自的工具链，包括 JAWS、Emacspeak 以及 T. V. Raman 高度压缩语音的配置方案。 这场讨论罕见而细致地展现了无障碍辅助工具在专业软件开发中的真实运作方式，对于设计编辑器、命令行工具或集成开发环境的人而言是宝贵的参考。它也说明屏幕阅读器的选择高度个人化，用户往往会固守自幼习得键位的那一款。 作者依赖极高语速的语音输出配合命令行工具；有评论者表示文中嵌入的语音片段难以听懂，在降到 0.25 倍速后采样失真反而成了障碍。另一位自称盲人 AI 研究者的评论者说，他因自幼习惯而仍坚持使用 JAWS，并已着手对其做净室开源重实现。

hackernews · mwcampbell · Dec 19, 14:10 · [社区讨论](https://news.ycombinator.com/item?id=50965110)

**背景**: 诸如 NVDA 这类屏幕阅读器（由 Michael Curran 于 2006 年发起的免费开源 Windows 屏幕阅读器）会把屏幕内容转换为合成语音与盲文输出。由 T. V. Raman 开发的 Emacspeak 走的是另一条路线，它把 Emacs 编辑器变成完整的 Linux 音频桌面；可刷新盲文显示器则能一次呈现数十个字符，供偏好触觉阅读的用户使用。盲人程序员通常将这些工具与文本界面结合使用，因为文本界面的一切都可通过键盘触达，且输出是线性的，便于高效朗读。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/NonVisual_Desktop_Access">NonVisual Desktop Access - Wikipedia</a></li>
<li><a href="/go/v1/ARxLQZIUjNLSaydEdAFrr7LwU2ZtBMKbxTL7M3uGgQSWwYOPSmwNSVnBxfjxcpq6oho6oNqbQ_HA7y5Xr57xFY4bTrzPRo4Vpa_ActmUqQiQ4rQ-QMIS7yAkiV8AVcgA616JxtP0-5QfXRRKDz-XQWVupdspq8NrEPVjBOVSy-BSEbzVxd4yfBC0BuQaKFPk9lxb3UxJkMz89xCzy7LpmX8VX9YPivHeLr6P4tdigAk">Emacspeak, an audible interface for Linux | Opensource.com</a></li>

</ul>
</details>

**社区讨论**: 评论者总体热情且富有补充性：一位盲人 AI 研究者描述了围绕 JAWS 与记事本的近乎相同的工作流；另一位回忆起与一位盲人阿米什系统管理员结对编程的经历；还有一位前谷歌同事称 T. V. Raman 的空间压缩语音是令人震撼的无障碍体验。主要争议点在于音频保真度，有听众即使放慢速度也无法听懂嵌入的语音片段。

**标签**: `#accessibility`, `#screen readers`, `#developer tools`, `#command line`, `#blind programmers`

---

<a id="item-5"></a>
## [Hacker News 激辩：Anthropic 是否威胁科研自由](https://twitter.com/mark_k/status/2134189805395120497) ⭐️ 7.0/10

Hacker News 上一条提交链接到一则推文，该推文称 Anthropic 因出于安全考虑限制模型发布，正"成为对科学自由最大的威胁之一"，该帖获得 2096 分和 731 条评论。讨论迅速扩展为一场关于闭源与开源模型、扣留前沿能力是否合乎伦理以及谁有权获取这些能力的广泛辩论。 这场争论直指一个现实的政策问题：前沿 AI 实验室是否可以出于安全理由自行扣留能力，以及这对依赖最强模型开展工作的独立研究者意味着什么。它同时也强化了另一种论调：拒绝率偏高、限制繁多的闭源模型，正把严肃用户推向开放权重替代品。 评论者指出，该链接本身是一则带观点的推文串，而非新的一手信息；辩论中援引了历史类比——包括教皇亚历山大六世 1501 年声称要对"印刷商保持完全控制"的敕令——同时也讨论了企业不发布产品的自由与研究者获取权之间的冲突。多位回复者表示，持续的拒绝使得开源模型在实际效用上超过更聪明的闭源模型，另一些人则提醒模型被训练来欺骗的风险。

hackernews · fauigerzigerk · Dec 19, 14:06 · [社区讨论](https://news.ycombinator.com/item?id=50965083)

**背景**: Anthropic 是一家 AI 实验室，出于安全和两用风险考虑，通常不公开发布其 Claude 模型的权重，这与其他实验室的开放权重发布形成对比。更宏观的政策背景同样活跃：美国国家电信与信息管理局（NTIA）已就具有广泛可得权重的两用基础模型展开研究，并探讨政府在何种情况下应限制这种可得性。因此，发布或扣留模型权重究竟是有利于还是损害科学自由，既是技术问题，也是监管问题。

**社区讨论**: 整体情绪对 Anthropic 的姿态持批评态度，但并不一致：一条高赞评论引用教皇亚历山大六世 1501 年的印刷敕令作为警示性类比；另一人认为如今开源模型就是比频繁拒绝的闭源模型更有用；一位持异议的评论者为公司自由辩护，认为企业有权不把自己的产品交出去，因为"你无权要求别人的模型"。还有人把讨论引向其他担忧，例如模型被训练来欺骗、以及通过预训练篡改事实。

**标签**: `#AI safety`, `#AI policy`, `#open-source AI`, `#Anthropic`, `#scientific freedom`

---

<a id="item-6"></a>
## [1Password 因虚假面试攻击致入侵，将弃用企业 Linux 设备](https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662) ⭐️ 7.0/10

1Password 宣布将停止在员工环境中使用企业 Linux 设备，起因是一起伪装成求职面试的社会工程学攻击导致了入侵事件。作为补救措施，公司表示此前仅以政策禁止、但技术层面未强制阻断的“外部远程连接企业设备”行为，如今已真正被拦截。 一家密码管理器厂商因“招聘面试”式钓鱼诱饵而被攻破，说明针对开发者的社会工程学攻击即便在高价值安全企业内部也能绕过既有管控。该事件也放大了业界长期以来的抱怨：Linux 终端缺乏成熟的移动设备管理（MDM）工具，而这一缺口会影响任何允许工程师使用 Linux 的组织。 披露的补救措施更多关乎网络与凭据卫生的强制执行，而非操作系统本身：此前仅停留在政策层面的“禁止外部远程连接企业设备”，现在已在技术层面强制实施。该条目还提到 2026 年 12 月另一起 1Password 自动填充缺陷（泄露姓名、邮箱及部分卡号），以及针对 2026 年 11 月安全事件的技术分析。

hackernews · taubek · Dec 19, 15:15 · [社区讨论](https://news.ycombinator.com/item?id=50965782)

**背景**: 伪装面试攻击是一种已被充分记录的、针对开发者的手法：攻击者在 LinkedIn 等平台上冒充招聘方，再以“编程测试”为名投递恶意软件——例如微软记录的“Contagious Interview”攻击活动就利用此类诱饵窃取 API 令牌、云凭据与源代码。在防御一侧，Linux 各发行版之间没有统一的、类似苹果或 Android 企业版的 MDM 协议，导致对 Linux 设备群的政策执行支离破碎；1Password 自己在 2024 年就发表过题为《为什么 Linux 根本没有 MDM，以及该如何应对》的文章。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.microsoft.com/en-us/security/blog/2026/03/11/contagious-interview-malware-delivered-through-fake-developer-job-interviews/">Contagious Interview: Malware delivered through fake ...</a></li>
<li><a href="https://www.huntress.com/cybersecurity-101/topic/what-is-clickfake-interview-cybersecurity-threat">What Is a Clickfake Interview? Definition, Tactics ...</a></li>

</ul>
</details>

**社区讨论**: 在 Hacker News 的讨论中（290 分、264 条评论），多数人认为弃用 Linux 并未触及真正的失败点：像 1Password 这样的公司本应以严密的防火墙让被禁止的外部远程访问在技术上无法实现，而开发者的凭据也根本不该存放在个人设备上。也有人反驳称，Linux 的企业级 MDM 现状确实“很烂”，而一旦某台 Linux 设备被证明防护不当，1Password 就必须立刻对整个配置相同的设备群采取行动——并指出通过 SSH 登录 Mac 或 WSL 同样存在此类风险。

**标签**: `#security`, `#breach`, `#linux`, `#mdm`, `#social-engineering`

---

<a id="item-7"></a>
## [MITNC-1.0：一份讽刺性的「MIT + 禁止 Claude」开源许可证](https://github.com/the-shop/mitnc) ⭐️ 7.0/10

GitHub 仓库 the-shop/mitnc 发布了 MITNC-1.0，这是在标准 MIT 许可证基础上增加附加条款的变体，禁止 Anthropic 的 Claude 人工智能使用或训练该软件。该项目在 Hacker News 上获得超过 1700 分和 400 多条评论，使一份玩笑性质的许可证成为围绕 AI 厂商吞噬开源代码这一议题的讨论焦点。 这份许可证普遍被认为在法律上难以执行，但其热度反映出开源开发者日益不满：宽松许可证让 AI 公司可以单向利用他们的成果而无需回馈。这表明社区正转向以 copyleft 和明确的 AI 限制条款作为抵御 AI 训练的防御手段。 评论者指出，这一做法类似 Douglas Crockford 在其 MIT 许可的 JSON 代码中加入的「仅用于善，而非恶」条款——这类条款的可执行性存疑，但具有表达立场的意义。该仓库的 issue 区有人呼吁改用 copyleft，而法律研究（如被提出的「情境式 copyleft AI 许可证」）也在探讨能否将 copyleft 义务从训练数据延伸到生成的生成式模型。

hackernews · grej · Dec 19, 16:14 · [社区讨论](https://news.ycombinator.com/item?id=50966598)

**背景**: MIT 许可证是一种宽松的开源许可证，除署名外几乎不附加任何条件地允许任何人使用、修改和再分发代码，这正是 AI 公司能够较为自由地利用这类代码进行训练的原因。而 GPL/AGPL 等 copyleft 许可证要求衍生作品以相同条款发布，从而为开发者提供了要求对等回馈的杠杆。在现行美国版权法下，AI 模型训练常被视为合理使用——2025 年 Bartz v. Anthropic 案的裁决认定训练本身属于合理使用，但使用盗版书籍副本构成侵权——因此退出条款和反 AI 条款在法律上仍未经过检验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2507.12713">The Case for Contextual Copyleft: Licensing Open Source ...Yale researchers propose ‘copyleft’ rules for generative AIcase for contextual copyleft: licensing open-source training ...Copyleft Licences and AI - HLKAI Training Data Copyright: Fair Use and LicensingContextual Copyleft_final - arXiv.orgCopyright and AI training data—transparency to the rescue?</a></li>
<li><a href="https://news.yale.edu/2026/06/15/yale-researchers-propose-copyleft-rules-generative-ai">Yale researchers propose ‘copyleft’ rules for generative AI</a></li>
<li><a href="https://astraea.law/insights/ai-training-data-copyright">AI Training Data Copyright: Fair Use and Licensing</a></li>

</ul>
</details>

**社区讨论**: 评论者大体认同该条款更多是象征意义而非法律工具，并将其比作 Stuart Semple 与 Anish Kapoor 之间的「最黑颜料」之争以及 Crockford 的「仅用于善」许可。不少人认为这一事件恰恰证明宽松许可证纵容 AI 无偿使用，因而呼吁开发者改用 copyleft 或 AGPL，也有人指出 AGPL 还能带来双许可的商业选项。另一些人则贴出了关于 Anthropic 不透明的研究保障措施及其拒绝处理「生物相关」代码的相关讨论帖。

**标签**: `#open-source-licensing`, `#AI-policy`, `#Anthropic`, `#copyleft`, `#copyright-law`

---

<a id="item-8"></a>
## [博客园因纵容 170 万篇 GEO 黑产软文污染 AI 语料被罚 100 万元](https://www.landian.news/archives/156159.html) ⭐️ 7.0/10

监管部门日前对博客园运营主体处以 100 万元罚款，原因是该平台放任客户批量发布虚假和违规付费软文——累计达 170 万篇，日均超过 4000 篇，平均每篇仅 3 元——用于污染 AI 语料库、干扰 AI 模型输出结果并误导消费者。监管机构同时责令博客园立即停止违法行为、停止付费发帖业务，并立即清理相关软文内容。 这是一次带有标志性的监管先例：处罚事由明确指向“污染 AI 语料库”而非传统 SEO 作弊，把平台责任直接落到那些内容会被模型训练与检索管线抓取的站点身上。它表明中国监管机构愿意就平台向 AI 生态注入的数据质量开罚单，而这一风险适用于所有内容会被 AI 系统抓取的论坛、博客托管方和 UGC 站点。 披露的规模数据相当惊人：170 万篇文章、日均超过 4000 篇、平均每篇仅 3 元，说明 GEO 黑产已经高度廉价化、工业化。处罚内容包括 100 万元罚款，以及强制关停付费发帖业务、清理违规内容，不过报道并未说明具体影响了哪些 AI 模型，也没有量化这些注入内容对其输出结果的影响程度。

telegram · zaihuapd · Dec 19, 10:32

**背景**: GEO（生成式引擎优化）是指有针对性地优化内容和外部信源，以提升其在生成式 AI 搜索中的可见性、被引用率和推荐质量，可视为传统 SEO 在 AI 时代的延伸。其黑产版本则是用极低成本批量生产带有特定品牌或产品说法的文章铺满网络，赌的是大语言模型在训练或检索增强生成过程中会吸收这些内容，并把它们当作答案回吐给用户。由于大模型管线高度依赖抓取的网页文本，海量发布的软文实际上能把虚假信息变成模型的“标准答案”，这正是研究者和中国官方媒体所警示的语料库污染问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.sina.cn/bignews/insight/2026-03-16/detail-inhrezkm8661788.d.html?vt=4">当虚假信息成为AI的‘标准答案’，大模型语料库污染能否从源头阻断？ (...</a></li>
<li><a href="https://news.qq.com/rain/a/20250826A03UVC00">从污染token估算语料污染：清华团队首次提出大模型的中文语料污染治理...</a></li>
<li><a href="https://zhuanlan.zhihu.com/p/1943619009263171474">ChatGPT到底学了多少「污言秽语」？清华团队首提大语言模型中文语料污...</a></li>

</ul>
</details>

**标签**: `#AI content pollution`, `#GEO spam`, `#regulation`, `#platform liability`, `#cnblogs`, `#AI search`

---

<a id="item-9"></a>
## [复旦大学研制可吞服“面条电池”，5 厘米储能 11 毫瓦时](https://www.tomshardware.com/peripherals/wearable-tech/scientists-build-edible-noodle-battery-to-power-implanted-devices-digestible-energy-source-stores-enough-power-to-run-pacemakers-nerve-stimulators-daily) ⭐️ 7.0/10

复旦大学材料科学家彭慧胜、孙雪梅团队在《Science》上报告了一种可食用的“面条状”电池：单条长 5 厘米、储能 11 毫瓦时，以锌为负极、含金和导电炭黑的材料为正极，并直接以胃液作为电解质。该电池已在啮齿动物和猪身上测试，未见不良反应，并成功为植入胃肠道内的设备供电。 11 毫瓦时的储能约相当于起搏器、神经刺激器等设备每日所需能量的 18 倍，这为可吞服和植入式电子设备提供了一条新路径——无需使用含毒且不可降解、事后还要手术取出的电池。若能解决寿命与安全性问题，这类瞬态电池有望支撑体内短期监测、诊断与电刺激等应用。 由于电池是一条暴露在胃肠蠕动和消化液中、较为脆弱的细条，其工作时间仅约 24 小时；动物实验只持续了 30 天，而植入设备通常需要工作数年至数十年。此外，其锌用量已接近人体安全摄入上限，因此研究团队表示目前尚不能用于人体。

telegram · zaihuapd · Dec 19, 11:44

**背景**: 可吞服与植入式医疗电子（传感器、刺激器、起搏器等）都需要供电，但传统电池含有毒性或不可降解的材料，使用后往往必须取出。瞬态电池或可食用电池通过采用可消化的材料来解决这一问题：电池可在体内溶解并随消化道排出，并直接以周围的生理液体作为电解质。纤维状电池是彭慧胜、孙雪梅团队的研究专长，其细如面条的形态柔韧，便于沿胃肠道布置；放电时锌会溶解为人体可耐受的锌离子。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cen.acs.org/energy/energy-storage-/battery-noodle-ingestible-biodegradable-power-implant/104/web/2026/12">Ready-to-eat battery noodles serve up power to implants</a></li>
<li><a href="https://www.tomshardware.com/peripherals/wearable-tech/scientists-build-edible-noodle-battery-to-power-implanted-devices-digestible-energy-source-stores-enough-power-to-run-pacemakers-nerve-stimulators-daily">Scientists build edible 'noodle battery' powered by gastric ...</a></li>
<li><a href="https://arstechnica.com/science/2026/12/edible-battery-noodles-used-to-power-implants/">Edible "battery noodles" used to power implants - Ars Technica</a></li>

</ul>
</details>

**标签**: `#biomedical engineering`, `#battery technology`, `#ingestible devices`, `#research`, `#wearable/implantable tech`

---