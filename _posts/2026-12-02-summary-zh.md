---
layout: default
title: "Horizon Summary: 2026-12-02 (ZH)"
date: 2026-12-02
lang: zh
---

> From 28 items, 12 important content pieces were selected

---

1. [NSA 敦促国家安全系统立即转向后量子密码学](#item-1) ⭐️ 8.0/10
2. [Simon Willison 认为代码驱动的 AI 插图比图像模型更实用](#item-2) ⭐️ 8.0/10
3. [Astral 的 ty Python 类型检查器发布 1.0，获官方推荐用于生产环境](#item-3) ⭐️ 8.0/10
4. [AT Protocol 推出 Spaces 公开测试版，支持私密与分组共享数据](#item-4) ⭐️ 8.0/10
5. [亚马逊据称发布 Ergo：1.1 万亿参数开放权重模型上线 Bedrock](#item-5) ⭐️ 8.0/10
6. [OpenAI 据报发布 GPT-6 Cyber 安全模型，仅向 Daybreak Red 客户开放](#item-6) ⭐️ 8.0/10
7. [DeepMind 发布 CellGemma：用于预测细胞扰动响应的 Gemma 系列模型](#item-7) ⭐️ 7.0/10
8. [Nscale 与腾讯、字节跳动签下约 30 亿美元算力租约](#item-8) ⭐️ 7.0/10
9. [微软 Outlook、Teams 与 Copilot 全球宕机超 12 小时](#item-9) ⭐️ 7.0/10
10. [中科院空天院实现国内最高 1 Tbps 激光通信速率](#item-10) ⭐️ 7.0/10
11. [壁纸引擎创意工坊出现伪装成壁纸的可执行文件](#item-11) ⭐️ 7.0/10
12. [小米发布具身多视角生成与编辑模型 Xiaomi-Robotics-U1](#item-12) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [NSA 敦促国家安全系统立即转向后量子密码学](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ⭐️ 8.0/10

美国国家安全局（NSA）发布新闻稿，建议国家安全系统（NSS）的所有者、运营者和供应商立即加快向后量子密码学（PQC）迁移，并警告拖延现代化改造会暴露敏感信息、增加成本并扰乱关键任务系统。该建议并未宣称现有公钥算法已被攻破，而是将其定位为现在就必须优先推进的迁移，而非立即停止使用的紧急命令。 由于国家安全系统的要求会逐级传导到商业厂商和政府供应商，这一建议实际上把整个采购链的 PQC 截止时间整体提前；此前的规定已要求从 2027 年起所有新的商用国家安全系统必须支持抗量子算法，并在 2030 年前淘汰无法支持的遗留系统。这表明美国政府已将量子迁移视为具有预算与合规后果的实际运营优先事项，而非遥远的科研议题。 官方给出的主要理由是“先收集、后解密”的威胁——对手现在就截获加密数据，等具备密码学相关能力的量子计算机出现后再解密——而非有任何 RSA/ECDSA 即将被攻破的证据，新闻稿也没有提供新的技术评估或时间表。在 NSA 推动的 CNSA 2.0 算法套件中，仅允许继续使用 AES-256、SHA-384 和 SHA-512 这三种经典算法，更旧或更弱的算法均被弃用。

hackernews · intunderflow · Dec 2, 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50730738)

**背景**: 后量子密码学指的是能够同时抵御经典计算机和量子计算机攻击的密码算法。其担忧在于，足够强大的量子计算机运行 Shor 算法后，可能攻破 RSA 和椭圆曲线密码学，而这两者是当今大多数 TLS、代码签名和身份系统的基础。NIST 已于 2024 年敲定首批 PQC 标准：用于密钥封装的 ML-KEM，以及用于数字签名的 ML-DSA 和 SLH-DSA，它们预计将成为大多数部署的基础。PQC 算法通常比其所取代的前量子公钥算法需要更大的密钥和密文，这也是迁移需要多年清点、测试和重构工作的原因之一。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post-Quantum Cryptography ...</a></li>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC</a></li>
<li><a href="https://docs.paloaltonetworks.com/network-security/quantum-security/administration/quantum-security-concepts/the-quantum-computing-threat">The Quantum Computing Threat - Palo Alto Networks</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍将这份建议解读为“无风不起浪”的信号，认为应加快 PQC 采用，但同时强调其措辞是“迁移”和“必须优先实施”，而不是要求立即停止使用非 PQC 算法，因此这并不是 RSA/ECDSA 被攻破的宣告。不少人批评这份紧迫性背后缺乏技术细节，最常被引用的理由是先收集后解密，而非任何可预见的算法攻破；一位读者指出 CNSA 2.0 在经典算法中只允许 AES-256 和 SHA-384/512，另一位则质疑“PQC 天生比久经考验的现有密码学更强”这一假设。

**标签**: `#post-quantum cryptography`, `#NSA`, `#cybersecurity`, `#cryptography`, `#quantum computing`

---

<a id="item-2"></a>
## [Simon Willison 认为代码驱动的 AI 插图比图像模型更实用](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 8.0/10

在 2026 年 11 月 28 日发表的一篇文章中，Simon Willison 提出：让大模型以代码形式（SVG、HTML/canvas，甚至 Blender/FreeCAD 脚本）生成插图，对于说明性图表、可编辑的海报设计、UI 组件、可视化和游戏素材而言，往往比文本生成图像模型更值得选择。该文在 Hacker News 上引发了实质性讨论，争论焦点在于这类产物的质量究竟如何；Willison 随后澄清，他真正想强调的是一种反差——Anthropic 根本没有推出文本生成图像模型，却依然能满足企业的设计需求。 这一观点重新定义了“AI 设计工具”应当优化的目标：不是逼真的像素，而是可编辑、可 diff、可版本控制、可重复生成的产物，这对需要品牌一致性和可微调输出的开发者与设计师意义重大，而非一次性出图。它也凸显了前沿实验室之间的战略分歧——Anthropic 没有图像模型，却并未明显影响 Claude 在企业视觉工作中的采用。 Willison 的论据立足实用性而非美学：代码产物可以被编辑、迭代并确定性地重新生成，尤其适合图表、海报、UI 和参数化 3D 模型等结构化资产；但他也承认，在某些纯图像类任务上图像模型仍然占优。评论者指出，生成结果仍可能带有明显的“大模型味”（有人将其比作如今餐厅菜单上常见的通用插图），并且当模型有可验证的目标时，代码驱动的方式才最为有效。

hackernews · gmays · Dec 2, 01:56 · [社区讨论](https://news.ycombinator.com/item?id=50724017)

**背景**: ChatGPT 的图像生成、Google 的 Nano Banana（Gemini 的图像模型）以及 Midjourney 等文本生成图像模型输出的是位图——由像素构成的网格，难以精确编辑或完全复现。代码驱动的生成方式则让编程类大模型（如 Claude、GPT）编写 SVG 标记、HTML/CSS、JavaScript canvas 代码，或为 Blender、FreeCAD 等工具编写 Python 脚本，于是“插图”变成了一个文本文件，可以像源代码一样重跑、调整和版本管理。Simon Willison 是知名开发者、Django 联合创始人、Datasette 作者，长期在其博客 simonwillison.net 上撰文讨论大模型的实用场景。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/">Code-driven AI illustrations are more useful than images from ...</a></li>
<li><a href="https://explainx.ai/blog/code-driven-ai-illustrations-svg-vs-image-models-willison-gemini-4-neon-november-2026">Code-Driven AI Illustrations: SVG vs Image Models - explainx.ai</a></li>

</ul>
</details>

**社区讨论**: 讨论情绪褒贬参半但相当投入：离开 Figma 去做基于图像模型 UI 设计工具的 jjcm 认可产物“可编辑”，但质疑其质量（“你愿意把那隻鹦鹉印在 T 恤上吗？”），并认为大模型缺少可验证目标时就容易跑偏；jillesvangurp 表示 ChatGPT 能直接操控 Darktable 和 Photoshop，做出合理且带蒙版的编辑；bambax 认为结果仍像典型的大模型图像，但赞赏代码输出在 Blender/FreeCAD 三维工作中的表现；EdwardDiego 则举出一个具体优势——模型正确写出了“kākāpō”的长音符，说明代码路径能处理图像模型常出错的排版细节。

**标签**: `#AI`, `#LLMs`, `#generative-AI`, `#design-tools`, `#code-generation`

---

<a id="item-3"></a>
## [Astral 的 ty Python 类型检查器发布 1.0，获官方推荐用于生产环境](https://simonwillison.net/2026/Dec/1/ty/) ⭐️ 8.0/10

Astral 正式发布 ty 1.0——一个用 Rust 编写的极速 Python 类型检查器兼语言服务器，并明确表示推荐在生产环境中使用。公告指出，ty 已成为 OpenAI 内部默认且部署最广的类型检查器，在迁移到 ty 后，覆盖数百万行关键 Python 代码的检查工作实现了中位数 24 倍加速，峰值内存占用下降 73%。 类型检查是现代 Python 开发流程的核心环节，而一个基于 Rust、相比现有工具快得多且更省内存的实现，可以让严格类型检查在超大型代码库中也变得切实可行。OpenAI 的采用为 Astral 提供了有力的生产环境背书，使其在已有的 uv 和 Ruff 之外，进一步补齐了一套几乎完整的 Rust 版 Python 工具链。 ty 既是类型检查器，也是语言服务器；其内置的 Django 支持需要额外安装 django-types 包才能生效。该包是 django-stubs 的一个分支，去掉了对 mypy 插件的依赖，从而让 pyright、ty 等非 mypy 检查器能更好地处理 Django 的动态特性。

rss · Simon Willison · Dec 1, 21:53

**背景**: Python 的类型提示（PEP 484）是一种可选注解，工具可以借此在运行前发现类型错误，但解释器本身并不强制执行这些注解，需要由独立的静态类型检查器来分析代码。长期占据主导地位的是 mypy（最早的参考实现，用 Python 编写）和微软基于 Node.js 的 Pyright。由于这些工具在大型项目上速度较慢，打造了 uv 包管理器和 Ruff 代码检查与格式化工具的 Astral 团队用 Rust 编写了 ty，使类型检查快到足以在编辑器和 CI 中持续运行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://astral.sh/blog/ty-1.0">ty 1.0: an extremely fast Python type checker and language server</a></li>
<li><a href="https://docs.astral.sh/ty/">ty - docs.astral.sh</a></li>
<li><a href="https://pypi.org/project/django-types/">django-types · PyPI</a></li>

</ul>
</details>

**标签**: `#python`, `#type-checking`, `#astral`, `#developer-tooling`, `#django`

---

<a id="item-4"></a>
## [AT Protocol 推出 Spaces 公开测试版，支持私密与分组共享数据](https://simonwillison.net/2026/Dec/1/at-protocol-spaces/) ⭐️ 8.0/10

AT Protocol（Bluesky 背后的开放协议与网络）正式推出 Spaces 公开测试版，让用户可以在一个此前完全公开且被广泛镜像的网络上发布私密或选择性共享的数据。这些数据依然存放在用户自己的个人数据服务器（PDS，最常见的是 Bluesky 免费提供的 bsky.social）上，但现在可以归属于一个“space”（空间）——即一个由成员组成、被授予读取这些记录权限的群体。 对一个被广泛使用的开放社交网络而言，这是一次重大的架构扩展：AT Protocol 默认公开、完全可被镜像的设计长期以来被认为是阻碍隐私敏感型应用落地的关键限制。Spaces 让该协议升级为一个可供开发者构建应用平台——从个人日记、私密社群到覆盖数百万人的分组应用——同时不放弃由用户自主掌控的托管模式。 atproto 团队将 Spaces 定位为面向开发者的平台级基础能力，而非直接面向终端用户的功能，且目前仍处于测试阶段，因此初期工具链与客户端支持可能较为有限。值得注意的是，其隐私模型基于访问控制——数据依然托管在每位成员各自的 PDS 上，而不是被迁移到某个中心化的私密存储中。

rss · Simon Willison · Dec 1, 20:48

**背景**: AT Protocol（Authenticated Transfer Protocol，简称 atproto）是一套用于自认证社交数据的开放去中心化协议，也是 Bluesky 以及被称为 ATmosphere 的可互操作应用生态的技术基础。每个账号的帖子和记录都存放在个人数据服务器（PDS）上经过签名的仓库中，PDS 负责存储数据并处理需要认证的账号操作；Bluesky 免费的 bsky.social 是用户量最大的 PDS，同时也支持自托管。由于这些仓库会在公共网络中被中继、索引和镜像，过去在 atproto 上发布的一切内容都是公开、全球可读的。Spaces 引入了一层权限机制，使 PDS 能够存放仅允许特定群体成员读取的数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/AT_Protocol">AT Protocol</a></li>
<li><a href="https://dallol.observer/2026/09/25/what-is-a-pds-in-at-protocol-personal-data-servers-explained/">What Is a PDS in AT Protocol? Personal Data Servers Explained</a></li>
<li><a href="https://atproto.com/guides/self-hosting">Self-hosting - AT Protocol</a></li>

</ul>
</details>

**标签**: `#at-protocol`, `#bluesky`, `#decentralized-social`, `#privacy`, `#protocol-design`

---

<a id="item-5"></a>
## [亚马逊据称发布 Ergo：1.1 万亿参数开放权重模型上线 Bedrock](https://pasqualepillitteri.it/en/news/38315/amazon-launches-ergo-open-weights-model-1-1-trillion-parameters) ⭐️ 8.0/10

据报道，亚马逊于 12 月 1 日在 re:Invent 大会上发布其首个自研开放权重模型 Ergo，采用 1.1 万亿参数的混合专家（MoE）架构，每个 token 激活 550 亿参数。该模型据称已上线 Amazon Bedrock，定价为每百万输入 token 1 美元、每百万输出 token 3 美元。 如果消息得到证实，亚马逊将成为首家推出前沿规模开放权重旗舰模型的美国大型云厂商，在美国政策制定者考虑限制中国模型之际，为企业提供一个本土替代选项。同时，这也会对中国的开放模型和美国闭源 API 的定价形成直接压力，尤其是在对成本敏感的代码生成场景中。 亚马逊声称 Ergo 在开放权重模型中排名第一或第二，仅次于月之暗面的 Kimi，但仍落后于 OpenAI 和 Anthropic 的闭源模型；跑代码的成本据称只有 Claude Opus 5.5 的十分之一，比 Kimi K3.1 Pro 低 10%。该报道仅来自单一信源且内容简短，没有公布许可证条款、跑分明细、上下文窗口，也没有独立验证，因此性能与价格数据应视为未经证实。

telegram · zaihuapd · Dec 2, 02:00

**背景**: 混合专家（MoE）模型把参数拆分成许多专门的子网络，每个 token 只路由到其中少数几个，因此一个 1.1 万亿参数的模型可以以接近 550 亿参数稠密模型的成本运行，这也是近期许多旗舰模型采用的设计路线。“开放权重”并不等于“开源”：它意味着训练好的参数会被公开、可以下载和运行，但训练代码、训练数据乃至许可证往往仍受限制，而这决定了企业能否再分发该模型或基于它发布产品。Amazon Bedrock 是 AWS 于 2023 年推出的全托管服务，通过统一 API 提供多家厂商的基础模型；re:Invent 则是 AWS 的年度客户大会，通常也是其发布重大 AI 与云产品的地方。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Amazon_Bedrock">Amazon Bedrock - Wikipedia</a></li>
<li><a href="https://www.promptquorum.com/local-llms/open-weight-vs-open-source-ai-models">Open Weight vs Open Source AI Models 2026: Key Differences</a></li>

</ul>
</details>

**标签**: `#AI`, `#open-weight models`, `#Amazon`, `#MoE`, `#AWS Bedrock`

---

<a id="item-6"></a>
## [OpenAI 据报发布 GPT-6 Cyber 安全模型，仅向 Daybreak Red 客户开放](https://t.me/zaihuapd/45502) ⭐️ 8.0/10

一个 Telegram 科技频道称，OpenAI 已发布面向安全领域的 GPT-6 Cyber 模型，宣称其在安全研究方面取得重大进展，能力更强且模型对齐更好。据该帖文，这一模型驱动了昨日公布的 Linux 内核研究，Mozilla、Palo Alto Networks 和 Cisco 的安全团队已在使用，目前仅向部分“Daybreak Red”客户开放，后续将逐步扩大访问范围。 如果消息属实，这将是一次前沿模型发布，其特点不只是跑分，而是把所称的安全与对齐改进直接与 Linux、浏览器和网络安全巨头的一线防御应用结合起来。它也表明 AI 厂商正把具备强大网络攻防能力的模型放入带审核门槛的受控访问计划中，这将影响防御方与攻击方获取此类能力的方式。 该报道没有提供任何基准测试、模型卡、参数细节或定价信息，且来源仅为单一聚合频道、无独立核实，因此“GPT-6 Cyber”的命名与能力说法都应视为未经证实。OpenAI 确实运营着一个名为 Daybreak 的“可信网络访问”（Trusted Access for Cyber）计划，分为 Blue 和 Red 两档，可通过 Codex 应用、CLI 和 API 使用，这与帖文中“Daybreak Red”的细节相吻合。

telegram · zaihuapd · Dec 2, 02:10

**背景**: 在人工智能领域，“对齐”（alignment）指的是让模型的目标和行为符合人类的意图、价值观与安全规则，因此“对齐更好”意味着该模型据称更不容易追求非预期或有害的目标。OpenAI 的 Daybreak 计划是一套面向网络防御的受控访问机制：符合条件的机构先经过审核，再按 Daybreak Blue、Daybreak Red 等层级获得专用网络模型，API 访问还需在获批后在具名（非默认）项目中手动开启。安全专用模型的发布之所以备受关注，是因为帮助防御者审计内核、发现漏洞的能力，同样可能被用于攻击用途，这也是厂商限制分发范围的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/daybreak/">Daybreak: Frontier Intelligence for Cyber Defense | OpenAI</a></li>
<li><a href="https://help.openai.com/en/articles/20001258-openai-daybreak-trusted-access-for-cyber-overview">OpenAI Daybreak - Trusted Access for Cyber overview</a></li>
<li><a href="https://en.wikipedia.org/wiki/AI_alignment">AI alignment - Wikipedia</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#AI safety`, `#security research`, `#frontier models`, `#model release`

---

<a id="item-7"></a>
## [DeepMind 发布 CellGemma：用于预测细胞扰动响应的 Gemma 系列模型](https://deepmind.google/models/gemma/cellgemma/) ⭐️ 7.0/10

DeepMind 推出了 CellGemma，这是 Gemma 模型家族中的新成员，目标是通过预测细胞对化学药物、细胞因子、基因编辑和临床条件等扰动的响应，加速新型癌症疗法的发现。该发布同时给出了 CellGemma 与其他扰动预测模型的对比结果，并迅速在 Hacker News 上引发热议，获得约 517 分和 108 条评论。 如果扰动响应预测能够可靠地工作，研究人员就可以先用计算方式筛选实验方向和假设，而不必对每个想法都做湿实验，从而显著加快药物发现和功能基因组学的进程。与此同时，这一发布正好处在“基础模型是否真的优于简单统计基线”的争论中心，因此会影响外界对整个 AI for Biology 领域的预期。 CellGemma 是一个面向扰动预测进行微调的大语言模型式模型；根据社区对论文的解读，它能够在上下文窗口内提供不同情境下的平均表达值，批评者认为这赋予了它一项其他对比模型并未获得的输入优势。更受关注的隐患在于方法学层面：据称对比中的若干竞争模型未能击败简单的均值偏移基线，这使得“整体进展”的说法难以成立。

hackernews · estebandalelr · Dec 2, 08:41 · [社区讨论](https://news.ycombinator.com/item?id=50726701)

**背景**: 扰动响应预测是计算生物学长期追求的目标：给定一个细胞和一种干预手段（药物、细胞因子或 CRISPR 敲除），预测其基因表达会如何变化。近期研究开始在单细胞基因表达图谱上训练基础模型来完成这一任务，但已发表的基准测试对于这些模型是否真的优于简单基线得出了相互矛盾的结论。Gemma 是 Google DeepMind 的开放轻量级模型家族，CellGemma 将这一谱系延伸到了生物领域。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC13557097/">A systematic comparison of single-cell perturbation response ...</a></li>
<li><a href="https://www.biorxiv.org/content/10.64898/2026.02.18.706454v1">Foundation Models Improve Perturbation Response Prediction</a></li>
<li><a href="https://www.cell.com/cell/fulltext/S0092-8674(26)00921-9">Predicting cellular responses to perturbation across diverse ...</a></li>

</ul>
</details>

**社区讨论**: 评论者整体表现出专业而审慎的态度，而非一味追捧：有读者指出许多对比模型连均值偏移基线都打不过，而 CellGemma 实际上因为能在上下文中拿到平均表达值而占据优势；也有人认为这类高层预测方法建立在层层假设之上，而我们对细胞内部机制的理解仍十分有限。也有更为积极的看法认为，该模型近期最大的价值在于解读组学实验——快速判断观测到的效应属于已知生物学，还是提示了真正的新现象。

**标签**: `#AI for Science`, `#Computational Biology`, `#DeepMind`, `#Drug Discovery`, `#LLM Applications`

---

<a id="item-8"></a>
## [Nscale 与腾讯、字节跳动签下约 30 亿美元算力租约](https://t.me/zaihuapd/45506) ⭐️ 7.0/10

英国 AI 算力云服务商 Nscale 与腾讯、字节跳动签下了未公开条款的租约，容量至少 30MW，《金融时报》估算其价值约为 30 亿美元。腾讯将在 Nscale 的印尼站点获得 6000 张 Nvidia GB300 GPU，占该站点初始 24MW 容量的一半，于 2027 年初交付；字节跳动则是 Nscale 冰岛和挪威站点的客户。 这笔交易表明，中国超大规模云厂商正越来越多地借助第三国的“新型云”（neocloud）来获取 AI 训练与推理算力，以绕开美国不断收紧的芯片限制，同时让 Nscale 成为全球 GPU 租赁市场中的新晋重要玩家。由于这些租约已落入美国 11 月 19 日生效的出口许可新规管辖范围，该合同也成为检验华盛顿将在多大程度上放行此类跨境安排的早期样本。 腾讯获得的 6000 张 GB300 占该印尼站点初始 24MW 建设规模的一半，且预计要到 2027 年初才交付，因此这批算力短期内无法上线。这些租约目前正处于美国相关部门的审查之中，意味着在新的许可制度下获批或被拒，都可能实质性改变该安排的成本结构与时间表。

telegram · zaihuapd · Dec 2, 05:34

**背景**: Nscale 是一家总部位于伦敦的公司，成立于 2024 年，在美国、欧洲和亚洲建设和运营数据中心及 GPU 云基础设施，这类 GPU 租赁商通常被称为“新型云”（neocloud）。Nvidia GB300 属于英伟达 Blackwell Ultra 代际产品，是面向大规模 AI 训练与推理的机架级平台。美国出口管制限制向中国出售先进 AI 芯片，而 11 月 19 日生效的新规把许可要求扩展到了“将位于境外的芯片出租给中国客户”这类交易上。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Nscale">Nscale - Wikipedia</a></li>
<li><a href="https://www.nvidia.com/en-us/data-center/gb300-nvl72/">NVIDIA GB300 NVL72</a></li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#GPU compute`, `#export controls`, `#Nvidia`, `#data centers`

---

<a id="item-9"></a>
## [微软 Outlook、Teams 与 Copilot 全球宕机超 12 小时](https://t.me/zaihuapd/45509) ⭐️ 7.0/10

11 月 13 日，微软 Outlook、Teams 和 Copilot 在全球范围内宕机超过 12 小时，打乱了企业与政府机构的通信。微软称故障源于服务器问题，未发现恶意活动迹象，并表示已扩大修复范围，已看到服务回稳的迹象。 Outlook 和 Teams 是许多组织的基础通信设施，因此长达数小时的全球性中断会直接冲击日常运营：此次澳大利亚、日本和美国的政府机构受到影响，泛欧交易所（Euronext）邮件受阻，台湾有金融机构被迫改用传真确认交易。这也是微软 365 服务今年第二次重大中断，进一步加剧了各地 IT 团队对云可靠性与业务连续性的担忧。 微软尚未公布详细的根本原因说明，只将触发因素描述为服务器问题且没有网络攻击迹象，受影响的租户范围以及是否会给出 SLA 补偿目前仍不明确。此次事件在运维层面值得关注，因为邮件、即时聊天和 Copilot 助手同时降级，许多组织在同一套服务内没有可用的备用方案。

telegram · zaihuapd · Dec 2, 07:30

**背景**: Microsoft 365 是一套云端订阅服务包，包含支撑 Outlook 邮箱的 Exchange Online、Teams 聊天与会议，以及 Copilot 人工智能助手，全部托管在微软自有数据中心而非客户本地。由于这些服务共用底层的身份认证、网络与存储基础设施，某一层的故障可能同时拖垮多个产品。微软会公布服务级别协议（SLA），承诺一定的月度正常运行时间比例，并在未达标时提供补偿额度，因此客户在这次长时间中断后普遍关心 SLA 赔付问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csp.zerone.com.tw/News/3a38cc1f-057b-49f3-9941-6c186a373a73/【零壹科技公告】微軟+Microsoft+365+全球服務異常事件與+SLA+補償機制說明+(2026/11/13)">【零壹科技公告】微軟 Microsoft 365 全球服務異常事件與 SLA 補償機...</a></li>
<li><a href="https://www.microsoft.com/licensing/docs/view/service-level-agreements-sla-for-online-services">Licensing Resources and Documents - microsoft.com</a></li>

</ul>
</details>

**标签**: `#Microsoft 365`, `#Outage`, `#Cloud Reliability`, `#Enterprise Software`, `#Incident`

---

<a id="item-10"></a>
## [中科院空天院实现国内最高 1 Tbps 激光通信速率](https://www.ithome.com/1/035/627.htm) ⭐️ 7.0/10

中国科学院空天信息创新研究院联合多家单位，在中国遥感卫星地面站密云站完成超高速率激光通信实验，最高实现下行 1 Tbps，称刷新国内激光通信速率纪录。实验在大气湍流较强的条件下实现小时级稳定零误码传输，传输效率稳定在 95% 以上。 1 Tbps 的激光下行速率相比传统卫星射频链路提升了一个数量级左右，对于回传高分辨率遥感卫星产生的海量数据、以及未来 6G 卫星网络建设都具有直接意义。更关键的是，这次实验是在真实大气湍流环境下实现小时级稳定传输，而不是实验室里的短时演示，这让自由空间激光链路更接近地面段实际业务运行。 公开信息只给出了下行峰值速率、小时级零误码和 95% 以上的传输效率，但并未披露链路预算、调制编码方式、光学口径、通信距离，以及所采用的自适应光学等湍流补偿具体方案。此外，星地激光链路受天气影响很大，云层和雾会直接阻断光束传输。

telegram · zaihuapd · Dec 2, 10:40

**背景**: 自由空间光通信（FSO）不依赖光纤，而是把激光等光束调制后在空气或真空中传输，带宽极高，且波束窄、难以被截获。它的短板在于大气：湍流会造成光强起伏和相位畸变（闪烁效应），从而导致误码，因此需要自适应光学、高精度瞄准跟踪以及强纠错编码来维持零误码。中国遥感卫星地面站负责接收对地观测卫星的数据，随着卫星传感器分辨率不断提升，传统射频下行链路已成为数据回传的瓶颈。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Free-space_optical_communication">Free-space optical communication - Wikipedia</a></li>
<li><a href="https://www.sciencedirect.com/topics/physics-and-astronomy/free-space-optical-communication">Free-Space Optical Communication - an overview ...</a></li>

</ul>
</details>

**标签**: `#laser communication`, `#satellite networks`, `#6G`, `#space technology`, `#optical communications`

---

<a id="item-11"></a>
## [壁纸引擎创意工坊出现伪装成壁纸的可执行文件](https://www.bilibili.com/video/av117715910007539/) ⭐️ 7.0/10

有匿名投稿称，壁纸引擎的 Steam 创意工坊所有分区均遭到入侵，部分看似场景或视频壁纸的条目在下载后实际得到的是 EXE 可执行文件。投稿者称有人为这类条目刷好评和奖杯，并提醒用户特别留意标有“4K 60FPS”的条目。 壁纸引擎在 Steam 上拥有数千万用户，用户订阅创意工坊内容时通常警惕性不高，因此藏在普通壁纸中的恶意程序可能触达极大规模的人群。这也说明，当好评和奖杯等信任信号可以被操纵时，用户生成内容平台仍然是极具吸引力的供应链攻击入口。 该报道内容简短且缺乏技术分析，没有提供哈希值、文件名或受影响条目的 ID，也不清楚恶意可执行文件究竟是壁纸本身还是捆绑的下载器。实际可行的建议是避开那些要求运行或附带独立 .exe 文件的创意工坊条目，因为正常的壁纸引擎壁纸通常是场景（.pkg）或视频文件，由应用自身加载。

telegram · zaihuapd · Dec 2, 11:06

**背景**: 壁纸引擎（Wallpaper Engine）是一款 2016 年发布的 Windows（及 Android）应用，可让用户设置动态和可交互壁纸，在 Steam 上拥有超过 2700 万用户。其创意工坊允许社区成员上传和分享壁纸，其他用户可直接通过 Steam 订阅并下载。Steam 创意工坊是 Valve 的用户生成内容中心，玩家可以提交、评分和下载游戏及应用的模组等内容，其评测和奖杯系统通常被视为质量信号。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Wallpaper_Engine">Wallpaper Engine - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Steam_Workshop">Steam Workshop</a></li>
<li><a href="https://www.wallpaperengine.io/en">Wallpaper Engine: Animated Wallpapers on Windows</a></li>

</ul>
</details>

**标签**: `#security`, `#malware`, `#supply-chain`, `#Wallpaper Engine`, `#Steam Workshop`

---

<a id="item-12"></a>
## [小米发布具身多视角生成与编辑模型 Xiaomi-Robotics-U1](https://card.weibo.com/article/m/show/id/2309405371737000247323) ⭐️ 7.0/10

12 月 2 日，小米发布具身智能模型 Xiaomi-Robotics-U1，将多视角生成与编辑统一在一个模型中，支持迁移、替换、添加、移除、移动五类操作。小米称该模型在自建评测集上的总分、指令遵循和多视角一致性三项得分最高；在每项任务仅有 1—8 小时真实示范的情况下，用其编辑数据训练 Xiaomi-Robotics-1，使未见环境中五项任务的平均成功率从 11.1% 提升至 82.2%。 机器人模仿学习长期受制于真实示范数据的采集成本，而一个能合成并可控编辑多视角一致性训练数据的模型，有望大幅降低具身策略对数据量的依赖。如果报告的性能提升能够得到验证，这类“数据引擎”式方法将直接惠及所有研发通用操作机器人的团队，也显示小米正在加码具身智能基础模型。 单条自然语言指令可以同时修改机器人头部相机和两个腕部相机的观测内容，生成的是跨视角一致的编辑结果，而非对单张图像的独立修改。11.1% 到 82.2% 的关键结果是在小米自建评测集和五项自定义任务上测得的，目前发布信息尚未提供第三方独立验证或同行评审的评估。

telegram · zaihuapd · Dec 2, 11:42

**背景**: 当前机器人操作策略常通过模仿学习训练，即由人遥操作机器人采集示范轨迹；这类系统通常同步录制头部相机和两个腕部相机的视频，以同时捕捉全局场景信息和精细的夹爪动作。由于真实示范采集慢、成本高，研究者越来越多地用生成模型合成或增广训练数据，而难点在于保持多个相机视角之间的物理一致性，让生成画面看起来像一条合理的机器人轨迹。Xiaomi-Robotics-U1 正是针对这一点：它根据机器人状态生成机器人视角的场景，并能沿物体替换、移动等可控维度进行编辑，再用编辑后的数据训练下游策略 Xiaomi-Robotics-1。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://phemex.com/news/article/xiaomi-launches-first-general-embodied-multiview-generation-editing-model-for-robotics-105397">Xiaomi Launches First General Embodied Multi-View Generation ...</a></li>
<li><a href="https://github.com/XiaomiRobotics/Xiaomi-Robotics-U1/blob/main/">GitHub - XiaomiRobotics/Xiaomi-Robotics-U1: Controllable ...</a></li>
<li><a href="https://finance.biggo.com/news/63d4bbe0-fca5-4042-b743-a948c553791e">Xiaomi Unveils First General-Purpose Multi-View Embodied ...</a></li>

</ul>
</details>

**标签**: `#robotics`, `#embodied AI`, `#multiview generation`, `#multimodal models`, `#Xiaomi`

---