---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

> From 37 items, 14 important content pieces were selected

---

1. [Anthropic 发布 Opus 5.6 与 Sonnet 5.6，安全护栏误报引发热议](#item-1) ⭐️ 9.0/10
2. [Anthropic 下一代 Opus 将拒绝分词器与预训练相关请求](#item-2) ⭐️ 8.0/10
3. [苹果开源容器工具 container：在 macOS 上为每个 Linux 容器分配独立轻量虚拟机](#item-3) ⭐️ 8.0/10
4. [OpenAI 推出 Voyager 计划，以受限方式开放前沿模型](#item-4) ⭐️ 8.0/10
5. [JFrog 在 skills.sh 发现约 4000 个恶意技能，用于投放 Windows 窃密木马](#item-5) ⭐️ 8.0/10
6. [OpenAI 称 GPT-Ada 帮助物理学家在数十年难题上取得进展](#item-6) ⭐️ 8.0/10
7. [Anthropic 开源 Rust 风格依赖类型语言 Rattle](#item-7) ⭐️ 8.0/10
8. [commontraces.org 呼吁开发者捐赠智能体日志，构建开放训练语料](#item-8) ⭐️ 7.0/10
9. [谷歌 Antigravity 推出 Android 与 iOS 原生应用](#item-9) ⭐️ 7.0/10
10. [Claude Opus 5.6 拒绝数论与代数几何研究请求](#item-10) ⭐️ 7.0/10
11. [Git 2.98 发布，版本号大幅跳升至 2.98 预示 Git 3.0 临近](#item-11) ⭐️ 7.0/10
12. [诉讼称 Meta 用约 2000 台 AWS 服务器为 Anna's Archive 做种，上传约 82TiB 盗版书籍](#item-12) ⭐️ 7.0/10
13. [Anthropic 在达沃斯发布 80 页修订版《Claude 宪法》](#item-13) ⭐️ 7.0/10
14. [Anthropic 试点 14 天“速度限制”，新模型上线后暂停能力研究](#item-14) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [Anthropic 发布 Opus 5.6 与 Sonnet 5.6，安全护栏误报引发热议](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) ⭐️ 9.0/10

Anthropic 发布了 Claude Opus 5.6 与 Sonnet 5.6，并同步公开了系统卡（system card），其中记录了模型能力、部署前安全评估以及负责任部署决策。该发布在 Hacker News 上获得 1075 分和 1200 多条评论，讨论焦点很大程度上落在安全护栏而非模型本身的能力上。 这场讨论凸显出行业内日益加剧的矛盾：原本用于防止滥用的安全过滤器，正越来越多地拒绝合法的研究性请求，促使部分专业用户转向竞争模型。这也引发了疑问：一家实验室能否在保持竞争力的同时，充当生物学、数学等领域的“把关人”。 有评论者称，Opus 5.6 直接拒绝了一个关于 Busy Beaver 候选停机行为的问题，以及一个关于香农熵与柯尔莫哥洛夫复杂度关系的问题，两者都被标记为 [cryptanalysis]，其中一人称该模型“对数学完全没用”。Anthropic 的公开立场是先“从严”设置护栏，再随着误报减少逐步收窄范围；用户还表示，生物学相关护栏在本轮发布前似乎被加强，如今连 Sonnet 也一并覆盖。

hackernews · _hmj · Dec 21, 19:36 · [社区讨论](https://news.ycombinator.com/item?id=50995718)

**背景**: Anthropic 每次发布 Claude 模型都会配套发布系统卡（system card），依据其《负责任扩展政策》记录模型能力、安全评估与负责任部署决策，内容通常涵盖护栏测试、诚实性与智能体安全评估，以及用户福祉评估。这类护栏的一个常见问题是误报：分类器（例如密码分析检测器）对无害内容错误触发，模型随即拒绝回答。社区反馈显示，[cryptanalysis] 标签此前已开始阻碍合法工作——例如某 GitHub issue 描述了 Opus 5.5 错误标记量子电路编译研究的情况；还有评论者指出，Anthropic 的“认证生命科学组织”计划可能会成为专业用途的唯一合规途径。

<details><summary>参考链接</summary>
<ul>
<li><a href="/go/v1/AQ_5c4FoT2PaayoDlAEzb-QEdOWCQfuDjp2j6tv9gvD3oVFx6KbD_YvCkSX6CTkfioMtudpu1fjJr1_iGDxbXgodk5vjBbwrerp2uDxkiZYx39Bn_X0LTn75HX3qu-tdnRmjSJkHOO8T2NoJP0X2u3wvrqz7BDENkVuPDO0IXpz9P1GbJOEmZMUaFIpDYLA9A_D1yUsQDx3nbQuNwYXHHQw">Claude 4 System Card</a></li>
<li><a href="/go/v1/AfUyQ8K8nI3sayoDlAFrLiLRk3npHgiF69ACNVsIgX_GDIUGq8HsFu5hYSUpcZkeXM0yEZ52nE5bt3DpIxrNBl8wWYqvnJlHaMPTNz5VpGYCNhV_EVdkgy-cpGNk1WtPr8CBim8eJgJ-X6j85DimiXkxI6XhqoJEKHkhabKDQHxtMdGT4bwfPFgP6lsqJFm8bTa1bUsEw-3lCNVsHgPobcK0Tvl3XHAJMAI">[Bug] Opus 5.5 safeguards falsely flag quantum circuit compilation research as cryptanalysis · Issue #118063 · anthropics/claude-code · GitHub</a></li>

</ul>
</details>

**社区讨论**: 讨论情绪明显分化：多位用户表示这些模型在数学和生物学研究中难以使用，其中一人称自己在蛋白质折叠实验上白费了功夫，另一人则表示已转向竞品模型（“Astra 6”）。也有评论者故意唱反调，认为宁可容忍误报也是一种可辩护的安全立场，但即便如此，该评论者也质疑 Anthropic 的动机究竟是安全还是市场定位。

**标签**: `#LLM`, `#Anthropic`, `#model-release`, `#AI-safety`, `#guardrails`, `#Hacker News`

---

<a id="item-2"></a>
## [Anthropic 下一代 Opus 将拒绝分词器与预训练相关请求](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 8.0/10

一个题为“I can't give you that tokenizer”的 Claude 对话分享引发了广泛关注，其中涉及 Anthropic 新公布的防护政策：从下一代 Opus 模型开始，公司将阻止涉及 LLM 预训练数据、分词器、模型架构、优化器和 scaling 的工作，且适用于所有模型规模。该 Hacker News 讨论帖获得约 1304 分、399 条评论，成为本周参与度最高的 AI 政策讨论之一。 该政策默认对所有用户生效，因此普通工程师和学术研究者进行分析分词器、调试训练代码或复现模型架构等工作时都可能被拒绝，这引发了对研究可复现性以及模型提供商是否有权规定开发者能做什么的担忧。它也让更广泛的争论更加尖锐：前沿实验室的优势究竟有多少真正存在于分词器和预训练流程这类组件之中。 根据公告和评论者的说法，该限制以“带降级的拦截（blocks with fallback）”方式在所有模型规模上实施，意味着被拒绝的请求可能被转交给其他模型处理，而不是直接失败。一位从事分词化研究的评论者指出，包括其本人在内的大多数开放分词化研究至今仍未能显著超越标准的 BPE，而唯一显著的例外——Claude 自己的分词器——是非标准且闭源的，这让封锁的竞争性理由显得并不清晰。

hackernews · ubutler · Dec 21, 23:34 · [社区讨论](https://news.ycombinator.com/item?id=50999227)

**背景**: 分词器负责在语言模型处理之前把原始文本切分为子词单元；被广泛使用的 BPE（字节对编码）已成为事实上的默认方案，而近期论文主张分词器的选择、与模型的协同设计以及透明文档都是核心设计决策，而非单纯的管道细节。由于评估和可复现性依赖于知道使用了哪个分词器和哪些权重，封闭或受限的分词器会让复现结果或预测系统行为变得更加困难。Anthropic 将这些防护措施解释为防止模型被滥用，例如用其来训练或蒸馏竞争模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/html/2601.13260v1">Stop Taking Tokenizers for Granted: They Are Core Design ...</a></li>
<li><a href="https://arxiv.org/pdf/2403.00417">Rethinking Tokenization: Crafting Better Tokenizers for Large ...</a></li>

</ul>
</details>

**社区讨论**: 讨论整体上以批评为主：一位软件工程师认为，抛开道德问题不论，这些拒绝行为会让 Claude 作为工程工具变得不可靠，因为开发者可以适应 LLM 的非确定性，却无法适应不可预测的政策拦截；另一位评论者表示自己在开发 RAG 应用时也遇到类似问题，并反对服务提供商规定自己能写什么代码。多位评论者呼吁取消或降级订阅（其中一人从每月 100 美元降到 20 美元），直到 Anthropic 道歉；不过一位分词化研究者提出了不同视角，认为分词器并非重要的算力护城河，而且大多数研究至今仍未超越 BPE。

**标签**: `#llm`, `#tokenization`, `#anthropic`, `#ai-policy`, `#research-reproducibility`

---

<a id="item-3"></a>
## [苹果开源容器工具 container：在 macOS 上为每个 Linux 容器分配独立轻量虚拟机](https://github.com/apple/container) ⭐️ 8.0/10

苹果开源了 container 工具，这是一个用 Swift 编写、针对 Apple silicon 优化的命令行工具和运行时，首次在 WWDC 2025 上公布，可在 Mac 上以轻量虚拟机的方式创建和运行 Linux 容器。它可以从任意标准镜像仓库拉取并生成 OCI 兼容镜像，但与 Docker Desktop 或 Podman 在同一个 Linux 虚拟机里共享内核运行多个容器不同，它为每个容器单独启动一台轻量虚拟机。 每个容器一台虚拟机的模型为每个负载提供了独立的隔离边界，这正是开发者已经把它用于沙箱化自主编程智能体的原因，而这类用例正在快速增长。作为苹果官方推出、针对 Apple silicon 优化的 Docker 与 Podman 替代方案，它有可能重塑 macOS 上默认的容器工作流，但仍需进一步成熟才能真正取代现有工具。 该工具使用 Swift 编写、针对 Apple silicon 优化，基于苹果开源的 Containerization 软件包和 Virtualization.framework 构建，强调安全性、隐私与性能。用户反馈显示，虽然拉取、构建和运行镜像等基本功能可用，但 GitHub 问题列表中仍存在镜像管理和内存利用方面的真实缺陷；其基于 virtio 的网络栈虽然比 Podman/Docker 更优雅，但在企业内网环境中表现不佳，甚至可能无法工作。

hackernews · based2 · Dec 21, 23:42 · [社区讨论](https://news.ycombinator.com/item?id=50999318)

**背景**: macOS 本身没有原生 Linux 内核，因此容器工具历来依赖先运行一台 Linux 虚拟机（如 Docker Desktop、Podman），再在这台共享虚拟机内部借助 Linux 命名空间实现容器隔离。苹果的 container 走了另一条路线：每个容器都拥有独立的轻量虚拟机，由 launchd 服务框架管理，用一定的效率换取更强的隔离性。该工具需要 Apple silicon 和 macOS 15 及以上版本，定位为针对苹果自有硬件优化的原生方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/apple/container">GitHub - apple/container: A tool for creating and running ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Apple_container">Apple container - Wikipedia</a></li>
<li><a href="https://thenewstack.io/apple-containers-on-macos-a-technical-comparison-with-docker/">Apple Containers on macOS: A Technical Comparison With Docker</a></li>

</ul>
</details>

**社区讨论**: 尝试过该工具的用户表示，它目前还不是自己的主力工具：镜像拉取、构建和运行等基础功能可用，但镜像管理和内存利用方面仍有缺陷，企业网络环境也是一个痛点。多位评论者认为沙箱化智能体是其最有价值的使用场景，有人称它远好于 Claude 自带的沙箱机制；也有人推荐了 tabc 和 Lume 等替代方案。

**标签**: `#containers`, `#macOS`, `#virtualization`, `#docker-alternative`, `#agent-sandboxing`

---

<a id="item-4"></a>
## [OpenAI 推出 Voyager 计划，以受限方式开放前沿模型](https://openai.com/index/voyager/) ⭐️ 8.0/10

OpenAI 宣布推出 Voyager 计划，向一小部分合作企业和研究机构开放尚未广泛提供的新兴 AI 能力，该计划首批提供的模型是 GPT-Ada。申请需要通过面向企业和研发团队的意向表单提交，OpenAI 明确表示注册并不意味着一定能获得访问权限。 此举标志着 AI 可用性正走向“双层体系”：最强的系统不再通过普通订阅计划提供，而是有选择地交付给经过审核的合作伙伴，这与当前对先进芯片和云端模型的出口管制与受限访问政策如出一辙。对于 EDA 和芯片设计等专业领域而言，这一点尤为重要，因为前沿模型有望显著加速 RTL 设计、验证和物理设计等工作。 GPT-Ada 是 Voyager 计划中首个可用的模型，该计划被定位为面向研发用途的有限预览，而非商业产品层级。OpenAI 并未公布该计划的详细技术规格、定价或遴选标准，因此 GPT-Ada 的能力与限制在很大程度上仍不透明。

hackernews · thm · Dec 21, 13:58 · [社区讨论](https://news.ycombinator.com/item?id=50990681)

**背景**: Voyager 是一项“合作方式”访问计划，叠加在 OpenAI 常规的 API 和订阅产品之上，面向那些正在攻克当前公开模型尚无法完全解决的问题的机构。EDA（电子设计自动化）指的是用于设计和验证半导体的软件工具链，长期以来一直是科技行业中保密程度最高的领域之一，相关工具和工艺设计套件由 Synopsys 等厂商以及晶圆代工厂严格控制。Hacker News 上的讨论反映了 2026 年关于“谁能使用前沿 AI”的更广泛争论：各国政府正在收紧对先进半导体的远程访问规则，云服务商也越来越多地将某些模型划为受限访问服务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://community.openai.com/t/introducing-openai-voyager-and-gpt-ada/1444596">Introducing OpenAI Voyager and GPT-Ada</a></li>
<li><a href="https://www.cnbc.com/2026/12/21/openai-launches-voyager-program-select-companies-researchers.html">OpenAI launches Voyager, bringing advanced models and ... - CNBC</a></li>
<li><a href="https://openai.com/form/voyager/">OpenAI Voyager interest form for enterprise teams</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍对新出现的“双层体系”感到不安，认为最好的模型只会流向少数经过审核的对象；但也有人反驳指出，几乎所有尖端技术——粒子加速器、EUV 光刻、Starship 发射、F-35 战机——都只对能够证明需求并付得起费用的主体开放。多位评论者指出 Voyager 在 EDA 方面显露的强大能力尤其关键，因为芯片行业一向高度保密；还有人猜测 OpenAI 可能不只是收费，而是会对有潜力的 Voyager 参与企业入股。

**标签**: `#OpenAI`, `#AI models`, `#AI access policy`, `#EDA`, `#Hacker News`

---

<a id="item-5"></a>
## [JFrog 在 skills.sh 发现约 4000 个恶意技能，用于投放 Windows 窃密木马](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐️ 8.0/10

JFrog 研究人员发布报告，披露了一场名为 "LeaderboardCoup" 的攻击活动：skills.sh 目录上约 4000 个恶意 AI 智能体技能被用来传播 Windows 窃密木马。这些技能源头可追溯到 surge.sh，目前已被从 skills.sh 的排行榜和搜索结果中移除，并被阻止再次被索引。 技能注册中心是 AI 智能体新出现的供应链环节，此次事件的规模说明一个目录可能多快被恶意软件淹没，而这些代码会以用户自身的权限执行。任何向 Claude Code、Cursor、Codex 等智能体安装第三方技能的用户都处于风险范围内，且风险被进一步放大，因为执行安装的往往是智能体而非人类。 skills.sh 的维护方 Vercel 确认：来自 surge.sh 的技能已被移出排行榜和搜索并被禁止重新索引，GitHub 也在下架相关恶意仓库，未经过扫描的技能页面现在会明确标注状态。他还提醒，扫描通过并不等于安全保证，目前正与安全合作方一起扩大扫描覆盖范围。

hackernews · acossta · Dec 21, 15:50 · [社区讨论](https://news.ycombinator.com/item?id=50992330)

**背景**: 智能体技能通常打包为一个 SKILL.md 文件（以及可选的附带脚本），由智能体读取并执行，而 skills.sh 这类目录让用户可以用 npx skills 这样的单条命令完成安装。由于这些自然语言指令文件及其附带脚本以用户自身的权限运行，它们构成了类似于软件包依赖、浏览器扩展或 IDE 插件的供应链攻击面。窃密木马（infostealer）是一类恶意软件，会扫描机器中保存的凭据、会话 Cookie、浏览器自动填充数据和加密货币钱包，并将其外传给攻击者。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.skills.sh/">The Agent Skills Directory</a></li>
<li><a href="https://en.wikipedia.org/wiki/Infostealer">Infostealer - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者认为此次事件并不意外，并强调 AI 智能体在收到模糊提示时会毫不犹豫地安装技能，因此对新手而言"别乱装网上的东西"这条建议并不足够。也有人认为现有模型已经足够强，并不需要太多技能，还有人主张大语言模型应学会识别 SKILL.md 中明显不合理的指令；skills.sh 的维护者则感谢了 JFrog 的研究，并表示对安装第三方技能设置"每次询问"的通用规则是合理的默认做法。

**标签**: `#AI agent security`, `#supply chain attack`, `#malware`, `#LLM agents`, `#skills ecosystem`

---

<a id="item-6"></a>
## [OpenAI 称 GPT-Ada 帮助物理学家在数十年难题上取得进展](https://openai.com/index/gpt-ada-physics/) ⭐️ 8.0/10

OpenAI 宣布，其仅通过限量邀请制预览开放的强大未发布模型 GPT-Ada，帮助物理学家在两项新预印本研究中就长期悬而未决的问题取得了进展。这两项工作分别涉及对加速膨胀宇宙的建模，以及向实时模拟标准模型迈进。 如果这些结果经得起检验，那将是前沿大语言模型能够为基础理论物理（而不只是工程类任务）做出贡献的一个重要例证，也会强化“AI 用于科学”的叙事。与此同时，这一宣布也重新点燃了两场争论：这类结果应如何被验证，以及未来最强模型只能由少数经过审核的机构使用意味着什么。 这些说法依托的是两篇预印本而非经过同行评审的正式论文，而且整个过程中都有物理学家深度参与（human-in-the-loop），因此很难判断其中有多少进展应归功于模型本身。根据 OpenAI 的系统卡补充说明，GPT-Ada 目前以邀请制预览方式提供给一批经过筛选的可信企业，刻意限制访问范围以降低越狱等滥用风险。

hackernews · chaos_emergent · Dec 21, 13:56 · [社区讨论](https://news.ycombinator.com/item?id=50990663)

**背景**: GPT-Ada 被描述为 OpenAI 一款尚未发布、能力异常强大的模型，其安全测试内容出现在 GPT-6.3 Astra 系统卡的补充说明中，OpenAI 目前正招募合作方来对其进行测试。这项物理研究涉及的“标准模型”是描述基本粒子与基本作用力的理论，而“宇宙加速膨胀”同样极难在计算上进行模拟或建模。在“AI 用于科学”的实践中，成果通常先以预印本形式发布，而独立专家的验证往往要比最初宣布晚数周甚至数月。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/gpt-ada-physics/">GPT-Ada helps physicists make progress on decades ... - OpenAI</a></li>
<li><a href="https://deploymentsafety.openai.com/gpt-ada">Addendum to GPT-6.3 Astra System Card: GPT-Ada - OpenAI ...</a></li>
<li><a href="https://techcrunch.com/2026/12/21/openai-wants-partners-for-gpt-ada-a-powerful-unreleased-ai-model/">OpenAI wants partners for GPT-Ada, a powerful unreleased AI model</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论者整体上感到好奇，但希望得到专家的确认，不少人请物理学家解释这项成果究竟有多大意义，并指出 Peter Woit 在 Not Even Wrong 博客上极为怀疑的评论作为反方观点。一个反复出现的抱怨是，OpenAI 把最强的模型锁在“玻璃柜”里只让少数受青睐的公司使用，实际上是在“去民主化”技术获取；也有评论直接质疑物理框架本身（“弦论不是物理”），并附上了关于 OpenAI 更广泛战略的其他同期讨论链接。

**标签**: `#AI for science`, `#OpenAI`, `#physics`, `#LLM capabilities`, `#AI access and democratization`

---

<a id="item-7"></a>
## [Anthropic 开源 Rust 风格依赖类型语言 Rattle](https://t.me/zaihuapd/45920) ⭐️ 8.0/10

Anthropic 在 GitHub 上开源了 Rattle，这是一门 Rust 风格的依赖类型编程语言，以 Apache 2.0 许可证发布，目前为研究预览版。项目声称的目标是调试构建速度达到 Rust 的 10 倍，并在增量模式下实现从修改代码到生成二进制文件不到 100 毫秒。 该项目把面向验证的类型系统与异常激进的编译性能目标结合在一起，可能为“让经过形式化验证的代码真正适用于日常开发”提供新思路。但由于 Anthropic 明确表示不会维护该仓库、也不接受外部贡献，其近期实际影响仍然有限。 Rattle 主打端到端验证，即验证链条一直延伸到在目标处理器上运行的可执行字节，而非只停留在源代码或中间表示层面的证明。它以研究预览形式公开代码，不维护、不接受贡献，采用 Apache 2.0 许可证。

telegram · zaihuapd · Dec 21, 15:04

**背景**: 依赖类型是指其定义依赖于某个值的类型，这是类型理论中的一种特性，使语言能够直接在类型中编码“对所有”和“存在”这类逻辑命题。Agda、Idris、F* 和 Lean 等语言使用依赖类型进行程序验证，但它们通常与 Rust 风格的系统编程相距较远，而且编译往往较慢。增量编译则指只重新构建受改动影响的那部分程序，因此“从修改到生成二进制不到 100 毫秒”对于一门带验证的系统语言来说会是一个相当引人注目的成绩。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Dependent_type">Dependent type - Wikipedia</a></li>

</ul>
</details>

**标签**: `#programming-languages`, `#Rust`, `#dependent-types`, `#compiler-performance`, `#Anthropic`

---

<a id="item-8"></a>
## [commontraces.org 呼吁开发者捐赠智能体日志，构建开放训练语料](https://commontraces.org/) ⭐️ 7.0/10

名为 commontraces.org 的新社区项目（代码托管在 GitHub 的 MonliH/commontraces）正在号召开发者上传真实的编码智能体执行日志——包括提示词、模型回复、工具调用和命令输出——并以 CC0 公有领域协议贡献出来，任何人或组织都可以免费下载使用。该项目还把数据整理成开放的 Hugging Face 数据集发布，希望用真实的智能体轨迹而非合成数据来加速开源大模型研发。 高质量的智能体轨迹是训练和评估开源模型最稀缺的素材之一，因为闭源厂商很少公开其真正的推理过程。如果该语料能够达到一定规模，开源团队就能借此研究编码智能体的真实行为、构建更好的评测基准，并在不购买专有数据的情况下快速提升模型的推理能力。 所有贡献都以 CC0 协议发布，意味着上传者放弃全部权利，之后无法撤回或限制他人使用，因此上传前对敏感信息的审查至关重要。该数据集聚焦于包含提示词、模型回复、工具调用和命令输出的编码智能体会话，但如何处理加密或已脱敏的推理轨迹仍是一个悬而未决的问题。

hackernews · MonLiH · Dec 21, 19:52 · [社区讨论](https://news.ycombinator.com/item?id=50996047)

**背景**: 智能体轨迹是 AI 编程助手工作全过程的完整记录，包括用户的指令、模型的中间推理、它调用的工具或 shell 命令以及所看到的结果。蒸馏（用一个更大模型的输出去训练更小的模型）是迁移能力的常见手段，而近期业内讨论把未经授权蒸馏推理轨迹视为严重的知识产权与安全问题，这也正是人们把自愿分享的开放语料视为替代性数据来源的原因之一。该项目还配有一篇发布在 jonat.li 上的配套文章，讨论分享轨迹的意义。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://commontraces.org/">commontraces: real coding-agent traces in the public domain</a></li>
<li><a href="https://github.com/MonliH/commontraces">GitHub - MonliH/commontraces: Contribute your agent logs to ...</a></li>
<li><a href="https://www.anthropic.com/news/detecting-and-preventing-distillation-attacks">Detecting and preventing distillation attacks \ Anthropic</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认为这个想法有价值，但也提出了尖锐的保留意见：有人主张应完整保留加密的思考轨迹，因为其长度本身就是对强化学习有用的信号；另一位则反驳说闭源模型早已不再暴露真正的推理过程，而蒸馏的价值主要来自逐 token 的原始输出。被广泛认同的担忧是大部分用户数据要么毫无价值、要么过于敏感而不便公开，还有评论者指出推理优化领域的大量工作都在重复相同的实验，若能共享一个后处理过的语料库会很有帮助。

**标签**: `#LLM research`, `#open-source AI`, `#training data`, `#agent traces`, `#privacy`

---

<a id="item-9"></a>
## [谷歌 Antigravity 推出 Android 与 iOS 原生应用](https://antigravity.google/blog/antigravity-mobile/) ⭐️ 7.0/10

谷歌将其 AI 编码智能体 Antigravity 以原生移动应用的形式发布到 Android、iOS 和 iPadOS 平台，开发者可以在手机上启动、引导并批准远程与本地编码会话。产品页面将该应用描述为“随时随地用智能体构建”，标志着 Antigravity 从原有的桌面应用、IDE、CLI 和 Python SDK 扩展到了移动端。 对于智能体编码工具来说，手机正是审批提示和进度查看的落脚点，因此官方移动客户端切实消除了一个痛点——开发者不必守在桌前也能监控长时间运行的智能体会话。这也让谷歌更直接地与 Claude、Codex 等对手竞争（用户会跨工具比较自动批准行为与可靠性），同时把远程会话的安全问题变成主流开发者关注的议题。 该应用的可用性受地区限制：有评论者称在芬兰的 Google Play 上被拦截，但通过 APKMirror 侧载后可正常使用，官方地区可用性说明记录在 Antigravity 的 FAQ 中；还有一位使用 Android 17 的用户被告知该应用与其手机不兼容。移动应用只是现有 Antigravity 各入口的配套客户端而非新平台，桌面应用、IDE、CLI 与 Python SDK 仍是主要形态。

hackernews · xnx · Dec 21, 17:48 · [社区讨论](https://news.ycombinator.com/item?id=50994007)

**背景**: Google Antigravity 是一个软件开发平台，AI 智能体可在其中以不同程度的自主性编写、运行和测试代码；它以由 Gemini 驱动的桌面应用、IDE、CLI 和 Python SDK 形式提供，并在 macOS、Windows 和 Linux 上免费使用。智能体编码工具通常依赖“人在回路”流程：模型提出工具调用（执行命令、编辑文件），开发者再决定批准或拒绝，这也是人们最希望在手机上完成审批的原因。安全研究者已警告，开发者经常开启自动接受功能运行这些智能体，相当于用开发者的完整权限、几乎没有监督地运行模型，因此任何通往桌面会话的远程控制通道都值得警惕。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://antigravity.google/product/antigravity-mobile/">Google Antigravity - Antigravity Mobile</a></li>
<li><a href="https://antigravity.google/docs/faq/">FAQ | Google Antigravity Docs</a></li>
<li><a href="https://en.wikipedia.org/wiki/Google_Antigravity">Google Antigravity - Wikipedia</a></li>
<li><a href="https://cheatsheetseries.owasp.org/cheatsheets/Secure_Coding_with_AI_Cheat_Sheet.html">Secure Coding with AI - OWASP Cheat Sheet Series</a></li>

</ul>
</details>

**社区讨论**: 社区反应热情但夹杂着实际抱怨：一位正从 Claude 转向 Gemini 的评论者刚发现 Play 商店的地区封锁后安装成功；另一位表示 Antigravity 的自动批准模式相比 Codex 和 Claude“相当糟糕”，因为它仍会请求本应由模型自行决定的工具调用审批；还有人称在 Android 17 上出现不兼容。另有讨论质疑远程开发模式实际上等于在桌面与厂商服务器之间开了一道后门，认为即使厂商无恶意也可能被攻破。一位开发者还分享了自己编写的 Antigravity 远程控制包装应用（带回收站与通知功能），说明官方应用是在真实需求之后才推出的。

**标签**: `#AI coding agents`, `#Google Antigravity`, `#mobile development`, `#security/privacy`, `#developer tools`

---

<a id="item-10"></a>
## [Claude Opus 5.6 拒绝数论与代数几何研究请求](https://twitter.com/littmath/status/2135122318204526837) ⭐️ 7.0/10

Hacker News 上一场约 70 条评论的讨论聚焦于有用户报告 Claude Opus 5.6 会拒绝数论与代数几何方向的研究请求。Anthropic 的平台文档也确认，Claude Opus 5.6 与 Claude Sonnet 5.6 可能拒绝数学及理论计算机科学方向的研究请求。 如果正当的纯数学提问也会被拦截，依赖 Claude 作为研究助手的学者就会在没有明显有害用途的工作上遭遇难以预测的误报。这也凸显了数学领域划定话题边界之难，因为数论正是现代公钥密码学的基础。 根据 Anthropic 的文档，数学研究属于明确的拒绝类别；带有 schema（结构化输出或严格工具调用）的请求可能直接收到拒绝而不尝试回退模型，而流式拒绝需要开发者检测停止原因并在回退模型上重试。评论者补充说这一行为并非某个版本独有——有人称一个要求寻找 y * 2^x mod n 形式小结果的提示词就会导致账号被标记——但这些证据仍属轶事性质，Anthropic 除了一般性拒绝类别外并未给出说明。

hackernews · yearoftherabbit · Dec 21, 23:59 · [社区讨论](https://news.ycombinator.com/item?id=50999499)

**背景**: Claude 是 Anthropic 的大语言模型系列，和大多数商用大模型一样，它会让请求经过安全分类器，并可能在生成之前或生成过程中拒绝回答。拒绝通常针对武器、恶意软件等明显有害的话题，但像“数学研究”或“理论计算机科学”这样宽泛的类别可能把无害问题一并囊括。数论与代数几何是纯数学的基础领域，其中数论尤其构成了 RSA 式公钥加密的基石，这可能是安全系统对其保持谨慎的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback">Refusals and fallback - Claude Platform Docs</a></li>
<li><a href="https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/handle-streaming-refusals">Handle streaming refusals - Claude Platform Docs</a></li>
<li><a href="https://www.anthropic.com/news/building-safeguards-for-claude">Building safeguards for Claude \ Anthropic</a></li>

</ul>
</details>

**社区讨论**: 评论者总体持批评态度：有人指出数论并没有清晰的边界，集体约定一个“禁忌”基准反而会造成扭曲激励，因为各家实验室可以在特定数据集上故意压低表现，同时仍继续在能力上竞争。还有人直接称 Claude 是“有缺陷的产品”，追问订阅版与 API 版是否存在差异，并报告在一次无关的本地 Qwen 任务中遭遇了没有解释的自动安全检查中断。

**标签**: `#AI safety`, `#LLM guardrails`, `#Anthropic Claude`, `#AI policy`, `#false positives`

---

<a id="item-11"></a>
## [Git 2.98 发布，版本号大幅跳升至 2.98 预示 Git 3.0 临近](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 7.0/10

Git 2.98 已正式发布，其版本号并未按惯例小步递增，而是从 2.56.1 直接跳升至 2.98.0。发布说明明确指出，这次跳号意在释放一个信号——Git 3.0 即将到来，届时的大版本升级将包含若干可能需要用户采取行动或提高认知的重大变更。 Git 几乎是现代软件开发的基础设施，3.0 临近的信号意味着各组织应开始为最终默认采用 SHA-256 对象格式以及其他破坏性变更做准备。同时，此次发布也相当于一份精选的现代 Git 特性汇总，而许多一线工程师至今尚未使用过这些功能。 发布说明称从 2.56.1 跳到 2.98.0 是有意为之的信号，而 SHA-256 仓库目前已经可以通过 `git init --object-format=sha256` 创建，并用 `git ls-remote --show-object-format` 验证。按照 Git 的哈希函数迁移设计，迁移计划逐个本地仓库进行，SHA-256 仓库仍可向 SHA-1 服务器推送和拉取，但既有仓库必须通过重写完整历史（例如使用 `git fast-export`）来转换，这会导致所有提交哈希发生变化。

hackernews · ndr · Dec 21, 18:24 · [社区讨论](https://news.ycombinator.com/item?id=50994523)

**背景**: Git 本质上是一个内容寻址文件系统：文件、目录和提交都由密码学哈希值而非递增序号来标识，自 2005 年诞生以来一直使用 SHA-1。由于 SHA-1 如今被认为易受碰撞攻击，Git 一直在推进 SHA-256 支持及配套迁移方案，目标是让单个仓库能够在本地完成对象格式转换，而不要求其他相关方立即行动。主要的实际代价在于更换哈希函数会重写全部对象 ID，因此工具链、托管服务，以及被写入提交说明、工单或文档中的旧提交哈希都需要谨慎处理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://git-scm.com/docs/hash-function-transition">Git - hash-function-transition Documentation</a></li>
<li><a href="https://safeguard.sh/resources/blog/git-sha-256-transition-2026-readiness-data">Git SHA-256 Transition in 2026: Readiness Data for Every Layer</a></li>

</ul>
</details>

**社区讨论**: 评论总体积极，但焦点集中在迁移成本上：一位用户指出转换旧仓库需要用 `git fast-export` 重做整棵历史树，并担心提交说明中引用提交哈希的项目会面临风险；另一位用户则惊讶于 Git 默认仍为 SHA-1，并演示了如何创建一个 SHA-256 仓库。也有人询问近些年哪些 Git 新特性真正值得采用（坦承自己仍在用 `checkout -b`），并称赞了新版 Git 教程。

**标签**: `#git`, `#version-control`, `#software-release`, `#sha-256`, `#developer-tools`

---

<a id="item-12"></a>
## [诉讼称 Meta 用约 2000 台 AWS 服务器为 Anna's Archive 做种，上传约 82TiB 盗版书籍](https://www.tomshardware.com/tech-industry/artificial-intelligence/meta-allegedly-seeded-82-tib-of-pirated-books-via-annas-archive-in-largest-known-piracy-operation-lawsuit-claims-2-000-aws-servers-ran-torrents-for-21-months) ⭐️ 7.0/10

起诉 Meta 的出版商与作者指控，Meta 在 2022 年 10 月至 2024 年 6 月的 21 个月间，动用约 2000 台亚马逊 AWS 服务器，为从影子图书馆 Anna's Archive 获取的盗版书籍做种。原告方专家估计 Meta 下载了约 333TiB 数据、上传了约 82TiB，诉状还特意对比称 OpenAI 下载时并未上传。 这一指控把训练数据争议从“被动下载”重新定义为“主动分发”，而主动分发涉及的版权责任要严重得多，可能强化出版商针对 AI 开发者的索赔。对 Meta 而言尤其尴尬，因为该公司此前公开主张，如果不做种，用盗版材料进行训练并不违法。 这些数字来自原告方专家的估算，而非 Meta 自身的披露，相关指控目前仍是未经证实的、经二手渠道转述的主张。由于下载客户端被配置为边下载边上传，做种行为在整个 21 个月窗口内持续发生，而非孤立的一次性动作。

telegram · zaihuapd · Dec 21, 13:44

**背景**: Anna's Archive 是一个面向影子图书馆的开源搜索引擎，由一名化名为 Anna 的人士在执法部门 2022 年打击 Z-Library 后不久推出，它汇集来自 Z-Library、Sci-Hub、Library Genesis 等来源的记录，并自称是“人类历史上最大的真正开放图书馆”。BitTorrent 采用点对点方式分发文件，客户端可被设置为在下载完成后继续向其他用户分享已有数据块，即“做种”，这一行为在业界通常被视为参与了分发。随着越来越多的 AI 开发者依赖大规模书籍语料训练模型，这些数据集的来源正成为版权诉讼的核心战场。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zh.wikipedia.org/wiki/安娜的檔案">安娜的檔案 - 维基百科，自由的百科全书</a></li>
<li><a href="https://www.gate.com/zh-tw/learn/glossary/torrent-seeding">什麼是 Torrent Seeding（做種）？定義與運作原理 | Gate 術語</a></li>
<li><a href="https://www.bittorrent.com/en/support/solutions/articles/29000023347-what-is-seeding-/">Help Center - What is seeding? - BitTorrent</a></li>

</ul>
</details>

**标签**: `#AI training data`, `#copyright lawsuit`, `#Meta`, `#piracy`, `#LLM`

---

<a id="item-13"></a>
## [Anthropic 在达沃斯发布 80 页修订版《Claude 宪法》](https://t.me/zaihuapd/45927) ⭐️ 7.0/10

Anthropic CEO Dario Amodei 在达沃斯世界经济论坛上发布了修订后的《Claude 宪法》，全文约 80 页，系统阐述 Claude 模型的运行原则。新版准则将 Claude 的行为规范归纳为四个维度：总体安全、广泛道德感、合规约束与真诚帮助。 作为头部 AI 实验室公开的治理文件，这份宪法可能为其他公司如何编写和披露大语言模型的行为规范提供示范。它同时直接影响 Claude 对用户的响应方式，也为企业和监管机构在 AI 伦理与合规讨论中提供了可供审视的具体文本。 该宪法基于 Anthropic 的“宪法式 AI”方法，主要依靠书面原则和模型自我约束来引导行为，而非主要依赖人工反馈，从而降低有害内容的生成风险。目前可获取的信息仅为 Telegram 频道的摘要转述，原文全文、技术实现细节以及具体条款变化尚未得到核实。

telegram · zaihuapd · Dec 22, 03:08

**背景**: 大语言模型对齐是确保模型输出与人类价值观、意图和伦理原则保持一致的技术领域，基于人类反馈的强化学习（RLHF）自 2017 年被研究者提出以来一直是关键对齐方法。Anthropic 提出的“宪法式 AI”则为模型提供一套明确的书面原则，让模型据此自我批评和修正回答，以提高监督效率并使规则更易于审视。对于商业模型而言，一份长达 80 页且公开详述的规则文件并不常见。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://baike.baidu.com/item/大语言模型对齐/69302980">大语言模型对齐 - 百度百科</a></li>
<li><a href="https://blog.csdn.net/weixin_33402252/article/details/168603424">大模型对齐问题：从RLHF奖励欺骗到安全风险与工程实践-CSDN博客</a></li>

</ul>
</details>

**标签**: `#AI 安全`, `#AI 治理与伦理`, `#Anthropic`, `#宪法式 AI`, `#大语言模型对齐`

---

<a id="item-14"></a>
## [Anthropic 试点 14 天“速度限制”，新模型上线后暂停能力研究](https://www.anthropic.com/news/piloting-a-speed-limit) ⭐️ 7.0/10

Anthropic 于 12 月 21 日表示，已完成首个前沿模型 14 天等待期试点：期间新模型 Model 8 仍可用于安全工作，但暂停用于能力研究。初步数据显示，约 0.3% 的用量直接流向受限研究，而上一代前沿模型上线头 14 天这一比例约为 12%。 这是主要前沿实验室自我施加的具体治理机制，为人类监督 AI 自我改进留出缓冲时间，也可能形成其他实验室被迫效仿的先例。在立法机构仍在讨论等待期规则之际，该试点提供了少见的一手实证数据，说明前沿模型的实际用量中有多少真正指向能力研究。 Anthropic 说明该规则由公司自行制定和解释，并称未来可能延长等待期，而相关立法尚待明确适用的模型和用途边界。这些数字来自单个模型的一次早期试点，因此 0.3% 与 12% 的对比只是初步信号，而非经过验证的基准。

telegram · zaihuapd · Dec 22, 03:43

**背景**: 前沿实验室日益担心新模型上线后被用于加速针对 AI 自身的研究，从而压缩人类审查和干预的时间。所谓“等待期”或“速度限制”，是一种治理工具：在模型发布后的设定窗口内禁止或推迟这类能力导向用途，同时允许安全与评测工作继续进行。Anthropic 此前已限制 Claude 参与预训练研究，并提出过立法建议，要求前沿训练设置 60 至 90 天的等待期，并赋予监管机构叫停高风险训练或发布的权力——此次内部的 14 天试点，就是把这一思路应用于自身。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cj.sina.com.cn/articles/view/9150169078/221647ff607201e9uh">Anthropic呼吁立法设AI训练等待期，真的有可能落地吗？</a></li>
<li><a href="https://cloud.tencent.com/developer/article/2805850">2026年“九十天等待期”的隐性代价：当立法替我们设下缓冲，被省掉的恰...</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#AI governance`, `#Anthropic`, `#frontier models`, `#policy`

---