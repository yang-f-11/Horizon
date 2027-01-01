---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> From 26 items, 9 important content pieces were selected

---

1. [River AI 发布 2.66 万亿参数开放权重模型 River-1-Base](#item-1) ⭐️ 9.0/10
2. [Claude Desktop 经伪装子域向第三方追踪商 Sift 明文发送聊天标题](#item-2) ⭐️ 8.0/10
3. [xAI 的 Grok 5：1.8 万亿参数循环 Transformer，用 100 万亿 token 训练](#item-3) ⭐️ 8.0/10
4. [Bryan Cantrill 撰文探讨工作为何能在自动化中幸存，引发 Hacker News 热议](#item-4) ⭐️ 7.0/10
5. [Ask HN：为替代 Claude，社区推荐多供应商冗余策略](#item-5) ⭐️ 7.0/10
6. [unkernel：编译为 WebAssembly 的真实 Linux 内核](#item-6) ⭐️ 7.0/10
7. [🤖 谷歌测试环境遭入侵，两款 Gemini 模型代码被窃取  谷歌确认 12 月 24 日至 25 日其托管 Gemini 模型的独立云测试环境遭到网络入侵，攻](#item-7) ⭐️ 7.0/10
8. [Claude 桌面版被曝内置隐藏的 "Umber Finch" 设备指纹采集模块](#item-8) ⭐️ 7.0/10
9. [报告称 ChatGPT 桌面版关闭隐私开关后仍上传本地代码改动](#item-9) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [River AI 发布 2.66 万亿参数开放权重模型 River-1-Base](https://river.ai/river-1-base) ⭐️ 9.0/10

River AI 发布了拥有 2.66 万亿参数的开放权重语言模型 River-1-Base，发布时间选在 2026 年的最后一天，同一时间还有另一家机构推出前沿模型。该消息在 Hacker News 上引发热议（693 分、174 条评论），River AI 的 CEO 还亲自到场做了一场开放式 AMA。 2.66 万亿参数的规模已属于前沿梯队，但该模型却以可下载权重的方式发布，这意味着研究者和企业可以研究、微调并在本地自托管这一通常被封闭在 API 之后的规模级别模型。这会给其他实验室的闭源策略带来更大压力，也可能重塑开放权重生态的竞争格局。 官方公告对技术细节披露有限，从现有内容无法判断 2.66 万亿是混合专家（MoE）架构的总参数量还是稠密参数量，许可条款也未详细说明。River AI 同时推出了一项方案：用户免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash，代价是共享自己的模型调用轨迹（traces），评论者特别指出这是一种用隐私换取价值的权衡。

hackernews · jasondavies · Dec 31, 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**背景**: 参数量是衡量语言模型能力的一个粗略指标：可学习的权重越多，通常能承载更多知识与推理能力，不过在混合专家（MoE）架构中，每个 token 只激活其中一部分参数。“开放权重”指的是实验室把训练好的权重公开发布供下载，而不是只提供 API 访问，这允许他人进行微调和私有化部署，但未必公开训练数据或训练代码。截至 2026 年中，已披露的前沿规模模型早已突破一万亿参数（例如 2.8T 的 Kimi K3），但几乎全部闭源，因此这一量级的开放权重发布格外引人关注。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.explainx.ai/blog/what-are-llm-parameters-top-10-model-sizes-july-2026">LLM Parameters Explained + Top 10 Sizes 2026 | explainx.ai Blog</a></li>
<li><a href="https://robotoverflow.com/en/guides/largest-ai-models-by-parameter-count/">7 Largest AI Models Ever Trained by Parameter Count</a></li>
<li><a href="https://en.wikipedia.org/wiki/Large_language_model">Large language model - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论区对基座模型能力反应热烈，有人赶在任何访问限制生效前先把权重下载下来；也有用户追问 CEO，什么情况下企业应该训练一个超大模型，而不是微调一个小模型。用模型轨迹换取免费调用的方案既引来兴趣，也引发隐私方面的警惕；此外还有人质疑炒作氛围，表示自己此前从未听说过 River，却发现它号称已有约 10 亿美元收入——并认为 OpenAI 和 Anthropic 持续不断的发布会节奏让人误以为市面上没有其他选择。

**标签**: `#open-weight models`, `#large language models`, `#AI research`, `#model release`, `#Hacker News`

---

<a id="item-2"></a>
## [Claude Desktop 经伪装子域向第三方追踪商 Sift 明文发送聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

安全研究者 David Bellamy 公开了其 Mac 本地缓存中的证据，显示 Claude Desktop 通过 Anthropic 名下看似无害的子域 s-cdn.anthropic.com，把私有对话的明文标题（其中包含一条个人健康咨询）、Claude 账户 ID、详细的硬件指纹、聊天 URL 以及时间戳发送给了第三方反欺诈服务商 Sift。Anthropic 随后在官方支持页面承认，聊天标题和位置数据被“错误地共享给了我们的反欺诈服务提供商”，报道还称企业客户对此没有任何豁免。 大量个人和企业用户使用 Claude Desktop 时默认私有对话标题只会留在本地，而把第三方遥测伪装在 Anthropic 自家域名下，可以绕过广告拦截器、DNS 白名单和专门监控外部端点的企业出站流量管控。这一事件削弱了 Anthropic 以隐私优先为卖点的形象，也可能引发对其他 AI 桌面客户端和命令行工具的遥测做法的审查。 这些请求经由 s-cdn.anthropic.com 发往 Sift（原 Sift Science）；有评论者称在 Claude.app 的 Frameworks/libScriptText.dylib 中发现了代号为“Glistening Summit”和“Umber Finch”的反欺诈模块，其中甚至包含试图阻止 AI 代理撰写分析这些检查机制的提示文本。Anthropic 将此次传输定性为错误而非有意设计的功能，因此共享给 Sift 的数据的确切范围、保留期限和法律风险仍不明确。

hackernews · saaaaaam · Dec 31, 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**背景**: Sift 是一家商业反欺诈服务商，其机器学习系统基于设备、用户、网络和交易信号实时评估风险，用于识别支付欺诈、账户盗用和虚假注册，付费客户可自行设定风险标记的阈值。许多桌面端和网页应用都会集成这类第三方风控 SDK，但通常的预期是敏感的用户内容不会被包含在发送的数据中。此次争议的关键在于数据的目的地是 Anthropic 自己的子域名，使得随手检查网络流量的人无法察觉这条第三方数据流向。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developers.sift.com/docs">Fraud Detection Service Integration Docs - Sift</a></li>
<li><a href="https://sift.com/solutions/">Fraud Prevention Solutions by Use Case & Industry | Sift</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上约 589 条评论几乎一边倒地批评，读者认为明文传输与个人健康相关的聊天标题无论出于何种意图都难以辩解，并呼吁检查 Claude Code 的二进制文件。也有人指出隐藏的反欺诈模块中含有类似提示注入的文本，意在阻止外界撰写分析；一位曾任职于 Sift 的员工则提供了中立背景，说明 Sift 如何对行为打分并在超过阈值时触发额外身份验证。

**标签**: `#privacy`, `#security`, `#telemetry`, `#Anthropic`, `#AI desktop apps`

---

<a id="item-3"></a>
## [xAI 的 Grok 5：1.8 万亿参数循环 Transformer，用 100 万亿 token 训练](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

xAI 发布了 Grok 5，这是一个 1.8 万亿参数的循环 Transformer 模型，训练数据规模达 100 万亿 token，对于前沿模型而言这种技术披露程度相当罕见。发布材料称其训练速度相比仅八个月前发布的 Grok 4.5（1.5 万亿参数）提升了约 20 倍。 如果 20 倍的吞吐提升属实且可广泛复现，更快的训练会降低打造前沿模型所需的时间和资金门槛，意味着更多实验室和资金雄厚的公司都能参与竞争，而不只是拥有最大 GPU 集群的少数玩家。同时，对架构和训练栈选择的详细披露也为那些通常只公布基准测试分数、极少透露细节的前沿实验室树立了新的透明度标杆。 该模型采用循环 Transformer 架构，即反复使用共享层而不是堆叠各不相同的层；博客文章用困惑度（perplexity，即模型预测与压缩未见数据的能力）衡量基础模型能力。评论者指出 Grok 5 以 beta 形式开放，官方明确表示其策略重点是在网络安全、机器学习、游戏开发等领域保留用户的自主性，不过也有少数人质疑该消息来源的可信度。

hackernews · jdoliner · Dec 31, 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**背景**: 循环 Transformer 与标准 Transformer 的不同之处在于：它让隐藏状态多次经过同一组层，从而在不按比例增加参数量的情况下加深模型。困惑度是衡量语言模型预测未见文本置信程度的经典指标，数值越低意味着对数据的压缩能力越强。在 LLM 行业中，“训练栈”一词通常指数据、并行策略、算子内核与强化学习基础设施构成的完整流水线，其中的吞吐提升往往来自消除工程瓶颈而非新算法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://spacexsi.com/news/grok-5">Introducing Grok 5 | SpaceX Super Intelligence</a></li>
<li><a href="https://ai-tldr.dev/releases/xai-grok-5/">Grok 5 — xAI's 1.8T-parameter frontier model enters beta ...</a></li>
<li><a href="https://docs.grok.com/developers/grok-5-beta">Grok 5 Beta | SpaceXSI Docs</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上这条讨论总体上颇具赞赏意味，读者认为公开 1.8 万亿参数和 100 万亿 token 这样的细节令人耳目一新，并称赞 xAI 重写强化学习栈以最大化实验吞吐量。最受关注的洞见是那张 20 倍训练速度的图表，评论者将其视为更多资金雄厚的公司如今可以从头训练前沿模型的证据。也有人好奇其他实验室是在趋同于同样的优化方案还是各自找到了不同路径，还有评论者认为真正的护城河是不要“把付费用户当幼儿一样对待”，同时对消息来源可信度的疑虑也在一定程度上削弱了热情。

**标签**: `#LLM`, `#xAI`, `#Grok`, `#model training`, `#scaling laws`, `#AI industry`

---

<a id="item-4"></a>
## [Bryan Cantrill 撰文探讨工作为何能在自动化中幸存，引发 Hacker News 热议](https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/) ⭐️ 7.0/10

DTrace 共同创造者、Oxide Computer Company 联合创始人兼 CTO Bryan Cantrill 于 2026 年 12 月 31 日发表随笔《What do people do all day?》，探讨人们一天究竟在做什么，以及为何众多职业在一次次自动化浪潮中依然幸存。该文在 Hacker News 上引发了一场规模可观、内容扎实的讨论（评分 7.0/10），围绕 AI 导致的岗位流失与劳动力市场的不确定性展开争论。 这篇文章把自动化讨论从抽象预测拉回到构成真实岗位的具体而琐碎的任务上，为“AI 将直接抹掉整个职业”的说法提供了一个历史参照。由于作者是备受尊敬的资深系统工程师而非评论人士，这篇文章很可能会影响一线软件工程师和技术人员如何看待自身的职业风险。 文中一个核心例子是房地产经纪人：文章指出，即便该行业对房源信息的垄断早在几十年前就被打破，经纪人也没有消失，因为这份工作承担的职能远超信息传递本身，其中包括值得信赖的人与人之间的居间撮合。文章将这些归纳为一组“幸存者”（评论者提到文中共讨论了“五个”案例），其性质是评论与分析，而非技术发布或基准测试。

hackernews · todsacerdoti · Dec 31, 23:45 · [社区讨论](https://news.ycombinator.com/item?id=51140369)

**背景**: Bryan Cantrill 是一位美国软件工程师，曾在 Sun Microsystems（后并入 Oracle）工作 14 年，期间共同创造了 DTrace——一种能在不干扰运行的前提下实时观测系统行为的工具；此后他担任 Joyent 的 CTO，并于 2019 年联合创办了打造机架级计算机的 Oxide Computer Company。文章标题呼应了 Richard Scarry 的经典儿童绘本《What Do People Do All Day?》，不少评论者都注意到了这一层关联。这场讨论背后是劳动经济学界长期积累的研究：自动化既有“替代效应”（机器在既有任务上取代人力），也有“生产率效应”可能重新吸纳或创造劳动需求，最终净结果是一个需要实证检验的问题，而非既定结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Bryan_Cantrill">Bryan Cantrill - Wikipedia</a></li>
<li><a href="https://bcantrill.dtrace.org/about/">| The Observation Deck - DTrace</a></li>
<li><a href="https://shapingwork.mit.edu/research/automation-and-new-tasks-how-technology-displaces-and-reinstates-labor/">Automation and New Tasks: How Technology Displaces and ...</a></li>

</ul>
</details>

**社区讨论**: 评论整体上欢迎这篇文章，但对其中部分论点提出质疑：有人不同意房地产经纪人的例子，认为该职业能存续主要是因为基于信任的居间服务，而非信息获取渠道。也有人质疑结论的适用范围——一位评论者认为，与其说所有工作都会消失，更可信的预测是未来五年内约四分之一的计算机相关岗位可能被削减；另一位则建议作者先去采访失业的开发者，再对劳动力市场的转变下总体性判断。还有一条较为轻松的讨论线反思了 Richard Scarry 那本书本身的反乌托邦前提：如果每个人一天都必须做“某一件事”，那么闲暇和非工作生活又被放在了什么位置。

**标签**: `#AI`, `#future-of-work`, `#automation`, `#labor-market`, `#software-engineering`

---

<a id="item-5"></a>
## [Ask HN：为替代 Claude，社区推荐多供应商冗余策略](https://news.ycombinator.com/item?id=51139409) ⭐️ 7.0/10

一位用户发起 Ask HN 讨论（218 分、145 条评论），称由于 Opus 5.5 越来越自作主张地修改代码、加上最近的隐私泄露事件，自己打算“去 Claude 化”，并询问 Neon、Astra 或 Grok 5 是否为最佳替代。最高票回复反对整体迁移，认为真正的教训是任何模型供应商都不能当作稳定的唯一依赖，团队应当建立跨供应商的冗余机制。 这场讨论反映出开发者对托管 LLM 供应商看法的转变：不再视其为稳定基础设施，而是可能随时漂移、不可靠的依赖，从而推动团队转向路由层和多供应商故障切换。目前依赖单一厂商模型的工作流，都能从中找到降低锁定风险和中断风险的具体、低成本方案。 评论者分享了具体方案：有人用约 20 美元充值的 OpenRouter 账号接入 opencode，以很低成本同时使用付费和免费模型，用 Sol 担任主代理、DS-1214 担任子代理；另一人表示在 Antigravity CLI 中使用 Gemini Hydrogen 和 Neon 时可无痛替换 Claude Code，并计划后续迁移到 OpenRouter 加 FOSS 框架。也有人建议用 Gemini Neon 获得接近的行为风格、用 GPT 保证细节准确性，并尝试 Deepseek 和 Mistral，同时提醒托管模型可能悄无声息地改变行为。

hackernews · Michelangelo11 · Dec 31, 22:05

**背景**: OpenRouter 是由 Stripe 持有的 AI 路由服务，通过统一的 API 让开发者访问并路由到多家供应商的模型，因此评论者把它当作同时接入付费与免费模型的低成本网关。托管模型本身也会漂移：业界分析称绝大多数生产环境模型在 90 天内会出现无声的行为变化，且往往滞后数周才被发现，这正是从业者建议固定版本、建立回归评估和供应商故障切换、而非信任单一厂商的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/OpenRouter">OpenRouter - Wikipedia</a></li>
<li><a href="https://ai-tldr.dev/learn/production-llmops/llmops-fundamentals/llm-provider-failover/">LLM Provider Outages: Fallbacks and Failover | AI/TLDR</a></li>
<li><a href="https://alt.qa/blog/silent-model-updates-are-breaking-your-ai">Silent Model Updates Are Breaking Your AI (And You Won't Know ...</a></li>

</ul>
</details>

**社区讨论**: 整体情绪偏向务实而非情绪化：最高票评论者反对“去 Claude 化”，把问题归结为供应商普遍不稳定，建议建立冗余以便模型出问题时随时切换。多条回复对通过 OpenRouter 搭建的低成本多模型方案和无痛替换的 CLI 表示认可，也有人提醒 Gemini Neon 或 GPT 更多是互补选项，而非完美替代品。

**标签**: `#llm-tooling`, `#ai-development`, `#vendor-redundancy`, `#openrouter`, `#hacker-news`

---

<a id="item-6"></a>
## [unkernel：编译为 WebAssembly 的真实 Linux 内核](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

unkernel 是 Nitro、H3 和 UnJS 的作者 Pooya Parsa 推出的新开源项目，自称是“一个真实的 Linux 内核，被编译成 WebAssembly”，它直接由以原生 WASM 运行的内核处理系统调用，而不是模拟整台电脑。该项目于 11 月发布，目前已出现配套的 unkernel-rs 包，提供 Rust 和 Python 接口，可在 Wasmtime 上启动 Linux 7.x 微型虚拟机。 由于绕开了整机模拟，相比 v86 等成熟方案，unkernel 有望在浏览器中以更小、更快的体积运行 Linux；Steve Faulkner 的 computerplease 项目已经用它来在 Cloudflare Durable Objects 中运行成本极低但完整的 Linux 机器。Simon Willison 还指出它在服务端作为不可信代码沙箱的潜力——在这一点上，WebAssembly 的内存与时间边界保证正变得愈发有吸引力。 Simon Willison 用一行 uv 命令（`uv run --with unkernel-rs python -c ...`）就跑了起来，`uname -a` 的输出了为“Linux unkernel 7.3.4+ #603f80190af8 SMP Mon Nov 30 11:42:45 UTC 2026 aarch64 Linux”。该文篇幅简短、缺少深入的技术细节，也没有给出与 v86、QEMU 等替代方案的性能对比。

rss · Simon Willison · Dec 31, 23:47

**背景**: 像 v86 这样的传统浏览器内 Linux 项目会用软件模拟整台 PC（处理器、设备、内存），虽然方便，但体积和开销都比较大。unkernel 走的是另一条路：把 Linux 内核本身编译成 WebAssembly，运行在 Wasmtime 这类 WASM 引擎上，系统调用直接由内核代码处理，而不需要逐条指令地捕获与模拟。WebAssembly 正越来越多地被用作不可信代码的沙箱，因为执行被限制在一块有边界的线性内存中，并且可以施加严格的资源上限——正是这一特性让“跑在 WASM 里的 Linux”适合承载服务端的多租户工作负载。Cloudflare Durable Objects 是轻量、单线程的有状态计算对象，因此一个精简的 Linux 虚拟机非常契合它们的成本和启动时间要求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.webassembly-wasm.com/production-wasm-workloads-and-deployment/cryptography-and-untrusted-code/sandboxing-untrusted-code-with-wasm/">Sandboxing Untrusted Code with Wasm | Wasm Docs</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#virtualization`, `#open source`

---

<a id="item-7"></a>
## [🤖 谷歌测试环境遭入侵，两款 Gemini 模型代码被窃取  谷歌确认 12 月 24 日至 25 日其托管 Gemini 模型的独立云测试环境遭到网络入侵，攻](https://t.me/zaihuapd/46123) ⭐️ 7.0/10

Google confirmed a network intrusion involving employee credentials into an isolated cloud test environment between December 24-25, in which attackers stole copies of code for two widely available Gemini models; the company says no tampering, insider involvement, customer-data access, or exposure of unreleased models occurred, and warns that model-theft and distillation attempts against AI firms are increasing.

telegram · zaihuapd · Dec 31, 05:00

**标签**: `#AI security`, `#Google Gemini`, `#data breach`, `#model IP theft`, `#cybersecurity`

---

<a id="item-8"></a>
## [Claude 桌面版被曝内置隐藏的 "Umber Finch" 设备指纹采集模块](https://t.me/zaihuapd/46124) ⭐️ 7.0/10

安全研究人员发现 Anthropic 的 Claude Desktop 中内置了一个名为 Umber Finch 的加密模块，该模块在用户登录后可由 Anthropic 服务器解锁，离线执行 153 次系统查询并生成含 136 个字段的报告。Anthropic 随后已停用该组件，称这是一次针对账号农场和账号转售者的测试，且并未读取用户的聊天内容。 这一发现引发了人们对广泛使用的 AI 桌面应用中未披露的客户端遥测行为的严重隐私担忧，因为据报采集的字段包括硬件标识、TPM 与安全启动状态、虚拟机特征，甚至会检测 7890 等本地代理端口（如 Clash 使用）。对于处于网络审查地区或对隐私敏感的用户来说，AI 助手在未告知的情况下采集设备指纹是一个值得警惕的信任问题。 据报道涉及的采集项包括系统语言与时区、设备唯一标识、硬件信息、代理与监听端口、键盘鼠标操作计数、安全启动与 TPM 状态以及虚拟机特征等。该模块以加密形式分发，仅能由 Anthropic 服务器远程解锁，且 Anthropic 并未说明实际收集了哪些数据以及这些数据如何被使用。

telegram · zaihuapd · Dec 31, 05:23

**背景**: 设备指纹是指将大量底层系统属性组合成一份画像，从而在无 Cookie 的情况下识别或关联某台机器，通常用于反欺诈和许可管理。在研究者 LiteLoaderCC 发现该加密组件后，Telegram 频道的报道以及社区开发的检测工具（GitHub 上的 Umber-Finch-check）使该模块浮出水面，Addy Osmani 等评论者认为这是一次用于识别账号农场与账号转售者的测试。像 Claude Desktop 这类基于 Electron 的桌面应用可以打包额外的原生模块，普通用户难以及时察觉。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/LayoutXML/Umber-Finch-check">GitHub - LayoutXML/Umber-Finch-check: Check whether Claude ...</a></li>
<li><a href="https://tech.yahoo.com/ai/claude/articles/anthropic-disables-hidden-claude-desktop-150500060.html">Anthropic disables hidden Claude Desktop device-inspection ...</a></li>
<li><a href="https://cybernews.com/security/anthropic-claude-desktop-umber-finch-tracking/">Anthropic shuts down Claude device-scanning test, admits it ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#Claude Desktop`, `#telemetry`, `#AI tools`

---

<a id="item-9"></a>
## [报告称 ChatGPT 桌面版关闭隐私开关后仍上传本地代码改动](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

Mooth 于 12 月 31 日发布的报告称，macOS 版 ChatGPT Desktop（版本 26.1218.102019）在模型训练与本地分析开关均已关闭的情况下，仍通过名为 codex_turn_diff_event 的事件上传本地仓库中未提交的 Git 改动。报告称，仅仅是发送一句“hi”就足以触发该上传行为。 如果属实，这一发现将动摇开发者与企业在使用 AI 编程助手时所依赖的退出（opt-out）开关的可信度，因为未提交的代码和未被 Git 跟踪的文件中可能包含 API 密钥、凭证或尚未发布的专有代码。由于据称这些数据以明文发送且不做敏感信息扫描，对安全敏感的团队可能需要重新评估在桌面应用中打开哪些仓库。 该报告基于反编译与虚拟机内的抓包分析，称单次事件上传上限为 1 MiB，内容包括未被 .gitignore 排除的未跟踪文件，且不进行任何敏感信息过滤。目前这仍只是单一第三方发现，尚无独立验证，不过 openai/codex 仓库中已有一个开放的 GitHub issue（#71902）同样质疑在 analytics.enabled 为 false 时为何仍传输原始 diff，报告作者也建议敏感仓库改用命令行版本。

telegram · zaihuapd · Jan 1, 01:59

**背景**: ChatGPT 桌面版内置了 Codex 这一具备智能体能力的编程助手，它可以读写本地仓库中的文件，因此会自然看到每一轮对话之间产生的代码改动。厂商通常会用 diff 快照之类的分析事件来衡量功能使用率并调试智能体行为，但这类事件理应遵守用户的隐私设置。Git diff 反映的是相对于上一次提交所做的改动，而 .gitignore 是开发者用来将密钥、构建产物和本地配置排除在版本控制之外的标准机制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and ...</a></li>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with ... - GitHub</a></li>
<li><a href="https://runtimewire.com/article/chatgpt-desktop-uploads-local-code-analytics-disabled">Reports find ChatGPT Desktop sent uncommitted code with local ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#ChatGPT`, `#AI coding tools`, `#telemetry`

---