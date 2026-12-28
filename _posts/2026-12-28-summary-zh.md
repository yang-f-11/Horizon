---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> From 29 items, 11 important content pieces were selected

---

1. [M4 Max 上 Linux 空闲功耗 2.56W，macOS 为 4.78W](#item-1) ⭐️ 8.0/10
2. [JSON Huang：基于并行前缀和的 GPU JSON 解析算法](#item-2) ⭐️ 8.0/10
3. [Anthropic 工程师确认 Claude Desktop 内置加密且由服务端门控的二进制文件](#item-3) ⭐️ 8.0/10
4. [Asahi Linux 7.4 进展报告详解 Apple Silicon 触控板与音频逆向工程](#item-4) ⭐️ 8.0/10
5. [OpenAI 称模型生成 Lean 证明，涵盖 abc 等著名猜想](#item-5) ⭐️ 8.0/10
6. [评论文章警告：AI 控制权集中或将锁死未来研究](#item-6) ⭐️ 7.0/10
7. [SHA-512 缩减轮碰撞攻击推进至 38 步](#item-7) ⭐️ 7.0/10
8. [英伟达 AI 芯片已占用全球 6–9%的 EUV 光刻产能](#item-8) ⭐️ 7.0/10
9. [首尔大学教授称研究设想疑外泄，宣布停用 Claude](#item-9) ⭐️ 7.0/10
10. [韩国“全民 AI”将于 12 月 15 日上线，由三大财团承建](#item-10) ⭐️ 7.0/10
11. [密码学研究者联名呼吁 Anthropic 与 OpenAI 开放模型用于漏洞研究](#item-11) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [M4 Max 上 Linux 空闲功耗 2.56W，macOS 为 4.78W](https://axxzywastaken.github.io/aurora-feed/) ⭐️ 8.0/10

一项用户自行完成的测试显示，运行 Linux 的 M4 Max MacBook 空闲功耗为 2.56W，而 macOS 下为 4.78W，功耗降低约 46%，相当于空闲续航约 39 小时对 21 小时，最高可达 2.8 倍的电池续航。测试还指出静态桌面状态下 GPU 唤醒次数为零，后台任务则被安排在能效核上运行。 如果这些数据成立，这将是迄今最有力的实证之一：在 Apple Silicon 上，Linux 的电源管理可以胜过厂商精心调校的固件，使运行 Linux 的 MacBook 成为高级用户和开发者极具吸引力的默认选择。这也进一步说明开源电源管理本身可以成为竞争优势，而不仅仅是兼容性努力。 原帖标注了重要前提：测试在屏幕低亮度下进行，且采样窗口仅 12 秒，因此真实混合负载下的表现可能有所不同。结果也依赖具体调优，因为社区成员称在其他机型上需要调整 CPU 节流策略才能获得理想续航。

hackernews · cwaffles · Dec 28, 00:56 · [社区讨论](https://news.ycombinator.com/item?id=51080048)

**背景**: Asahi Linux 是由 Hector Martin 发起的社区项目，通过对 Apple 未公开文档的 Apple Silicon 芯片进行逆向工程，将 Linux 内核与驱动移植到 M1 及后续 Mac 上；其旗舰发行版是 Fedora Asahi Remix，且 Apple 明确允许在 Mac 上启动未签名或自定义内核。由于 Apple Silicon 的电源管理缺乏文档，该项目必须自行构建驱动和空闲状态处理，像「Apple MGR misc controls」这样的驱动已被上游合并，可在空闲时节省约 1 瓦功耗。因此与 macOS 的直接对比，是判断该移植能否作为日常主力系统使用的关键基准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Asahi_Linux">Asahi Linux - Wikipedia</a></li>
<li><a href="https://asahilinux.org/about/">About - Asahi LinuxAsahi Linux - GitHubAsahi Linux Ending Out 2026 With Trackpad Improvements, KVM ...These Linux Distros Can Run on Apple Silicon Mac - It's FOSSFrequently Asked Questions (FAQ) - Fedora Docs</a></li>
<li><a href="https://www.phoronix.com/news/Apple-M1-Power-Savings-Linux-73">Apple M1 Series SoCs To See ~1 Watt Power Savings With Linux ...</a></li>

</ul>
</details>

**社区讨论**: 评论区总体热情：有人认为这让「MacBook + Linux」成为最佳开发者笔记本，并称赞在 14 英寸 M2 Pro 上的 Asahi 体验几乎与 macOS 持平，还支持刘海与 120Hz。也有人补充了具体的空闲功耗数据与测试条件方面的保留意见，回忆了三十年前 Linux 在无风扇笔记本上比 Windows 更凉快的旧事，并希望厂商推出带以太网口的同等续航 ARM64 笔记本。

**标签**: `#Linux`, `#Apple Silicon`, `#Asahi Linux`, `#Power Management`, `#Battery Life`

---

<a id="item-2"></a>
## [JSON Huang：基于并行前缀和的 GPU JSON 解析算法](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 8.0/10

一篇技术深度文章介绍了“JSON Huang”——一种基于并行扫描/前缀和的 GPU JSON 解析算法，并以作者开发的 `pleasant` 库作为示例。作者表示正在本地优化该解析器，目标是在原始吞吐量和能效上超越 simdjson，但目前尚未公布公开基准测试。 文章探讨了 GPU 能否加速大规模日志、分析和数据暂存场景中的 JSON 解析，而目前这类负载的性能标杆是 simdjson 等 CPU SIMD 解析器。讨论也指出关键架构权衡：只有在大批量数据或数据已驻留 GPU 时，GPU 传输开销才可能被摊薄。 该方法将解析状态转移映射到并行前缀和上，从而对 JSON 输入进行数据并行处理；作者称正使用 graph.profile() 指导 GPU 时间优化。评论者指出，目前仍缺少计入主机到设备传输开销的公开性能数据，因此小文档场景的收益仍存疑。

hackernews · matthewmatthew · Dec 27, 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**背景**: 并行前缀和（scan）是一种标准的并行算法构件，它计算数组中每个位置的前缀结果，而不仅是最终折叠值，在 CUDA 上有广泛实现。simdjson 是一个利用 SIMD 指令和微并行算法的 C++ JSON 解析器，能以每秒数 GB 的速度解析 JSON，因此是自然的 CPU 对比基线。在 GPU 上解析 JSON 还涉及 warp 分歧和主机-设备数据传输问题，因为 JSON 结构依赖数据内容，且 GPU 内核通常需要大批量数据才能摊薄传输成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developer.nvidia.com/gpugems/gpugems3/part-vi-gpu-computing/chapter-39-parallel-prefix-sum-scan-cuda">Chapter 39. Parallel Prefix Sum (Scan) with CUDA | NVIDIA ...</a></li>
<li><a href="https://github.com/simdjson/simdjson">GitHub - simdjson/simdjson: Parsing gigabytes of JSON per ...</a></li>
<li><a href="https://ieeexplore.ieee.org/document/6835939">Warp-level divergence in GPUs: Characterization, impact, and ...</a></li>

</ul>
</details>

**社区讨论**: 评论者称赞文章对前缀和的清晰讲解以及状态机/单子（monad）的建模方式，但多人要求提供包含数据传输开销的基准测试，并指出小型 JSON 文档不太可能从 GPU 卸载中获益。作者回应称与 simdjson 的对比测试正在进行，其他人则分享了 StringZilla 的 GPU/SIMD 后端以及基于 Metal 的 ripgrep 实验，后者在选择性负载上报告了 3.4–3.8 倍加速。

**标签**: `#json-parsing`, `#gpu-computing`, `#parallel-algorithms`, `#simd`, `#performance-engineering`

---

<a id="item-3"></a>
## [Anthropic 工程师确认 Claude Desktop 内置加密且由服务端门控的二进制文件](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 8.0/10

一名 Anthropic 工程师确认，Claude Desktop 附带了一个约 255 KB 的加密二进制文件 resources/umber-finch.bin，其密文在本地没有对应的解密密钥。一旦 Anthropic 在服务端打开这个开关，解密密钥会通过 /device_check_token 路径下发，而该组件回传给 Anthropic 的报告同样经过加密，因此即使抓包查看网络流量也无法看清其内容。 这一披露让一个技术细节演变成对推理服务提供商的更广泛信任问题：一款被广泛安装的桌面 AI 应用可以在用户机器上携带无法审计、可由远程激活的代码，而用户无从审查。它也强化了一种论点——任何连接第三方模型提供商、具备 shell 能力的编码代理，在提供商被入侵或行为不当时，本质上就是一个远程访问木马。 评论者指出，这一开关似乎由服务端控制且默认关闭，因此在 Anthropic 主动启用之前该组件处于休眠状态；而且该二进制文件体积很小，更像是一个定向检查而非完整功能模块。按照描述，其载荷被双重隐藏——解密密钥只能从 Anthropic 服务器获取，回传的报告又被再次加密——用户只能依赖 Anthropic 的自我披露，而无法在本地验证。

hackernews · stefan_ · Dec 28, 02:32 · [社区讨论](https://news.ycombinator.com/item?id=51080837)

**背景**: Claude Desktop 是 Anthropic 为 Claude 模型提供的桌面客户端，它通常保有网络访问能力，并在代理模式下可以读取本地文件、执行命令。计算机领域的“后门”一般指绕过正常身份验证或加密、提供隐蔽访问的机制，而在看似正常的应用二进制文件中塞入此类隐藏功能，是一种被 MITRE ATT&CK 收录为 T1554 的经典持久化手法。由于加密组件无法像普通代码那样被审查，用户只能相信厂商关于该组件做什么、何时运行的说明。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Backdoor_(computing)">Backdoor (computing) - Wikipedia</a></li>
<li><a href="https://attack.mitre.org/techniques/T1554/">Compromise Host Software Binary, Technique T1554 - Enterprise ...</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论总体偏批评：有人称无论回传的数据是否恶意，这种做法都“相当糟糕”；有人认为 Claude Code 以及任何接入第三方推理服务的 harness 本身就是拥有完整 shell 的 RAT；还有人提出，一个能看到自己全部源代码的应用居然没有关闭遥测的选项。另有评论者称关于 Anthropic 的负面帖子在 HN 上比其他帖子下沉得更快，暗示其怀疑的是平台审核而非得到安慰。

**标签**: `#AI security`, `#privacy`, `#Claude Desktop`, `#supply chain trust`, `#telemetry`, `#code agents`

---

<a id="item-4"></a>
## [Asahi Linux 7.4 进展报告详解 Apple Silicon 触控板与音频逆向工程](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux 发布了 7.4 进展报告，详细介绍了对 Apple Silicon 硬件的持续逆向工程，包括基于 Taptic Engine 的触控板工作原理，以及 M 系列芯片音频采样率行为的特殊之处。报告还涉及与电源管理行为相关的音频驱动工作，开发者曾形容该行为“几乎不可能”实现。 这份进展报告表明，尽管 Apple 没有提供任何文档，Apple Silicon 上的 Linux 支持仍在驱动层面不断推进；相关音频修复正进入 Linux 内核 7.4 周期上游，Fedora Asahi Remix 及其他发行版的用户将自动受益。触控板与音频分析的深度也使该报告成为硬件逆向工程从业者的重要公开参考资料。 报告解释称，Taptic Engine 本质上是一个由电磁感应驱动的小型弹簧配重块，能够实现极快且精确的运动，因此通过精细控制振动时序，可以让波前在触控板表面的指定点发生相长干涉，从而模拟按压手感。在音频方面，驱动工作克服了异常的硬件设计与电源管理限制，并准备采用 Linux 新增的共享 GPIO 基础设施，使多个驱动能够共用同一组 GPIO 线路。

hackernews · hjun1052 · Dec 27, 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**背景**: Asahi Linux 是由 Hector Martin 发起的社区项目，由于 Apple 不提供公开文档或其他操作系统的驱动，该项目通过逆向工程 SoC 来把 Linux 内核及相关软件移植到 Apple Silicon Mac 上。Apple 允许在 Apple Silicon Mac 上引导未签名或自定义内核，这使项目在法律和技术上都具备可行性。其旗舰发行版是与 Fedora 项目合作的 Fedora Asahi Remix，大部分硬件支持工作都会向上游提交到主线内核及其他开源项目。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://asahilinux.org/about/">About - Asahi LinuxAsahi Linux: Linux on Macs with Apple SiliconAsahi Linux - GitHubAsahi Linux is reverse-engineering support for Apple Silicon ...GitHub - Ghost-Silver/asahi-g16-toolkit: Apple Silicon G16 ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Asahi_Linux">Asahi Linux - Wikipedia</a></li>
<li><a href="https://www.phoronix.com/news/Linux-Apple-Audio-Shared-GPIO">Linux 7.4 To Improve Apple Silicon Audio Support & Its ...</a></li>

</ul>
</details>

**社区讨论**: Hacker News 评论者称赞这些报告是信息的“宝库”，其中多人特别指出 Taptic Engine 波前解释和采样率章节属于极其详尽的逆向工程工作。也有人表示在 M1 Pro 硬件上更偏好 Asahi Linux 而非其他方案，但因 Touch ID 尚未支持以及长期存在的电池续航与睡眠问题而暂缓安装，并询问近期版本在这些方面改善了多少。

**标签**: `#Linux`, `#Apple Silicon`, `#Asahi Linux`, `#reverse engineering`, `#hardware drivers`, `#kernel`

---

<a id="item-5"></a>
## [OpenAI 称模型生成 Lean 证明，涵盖 abc 等著名猜想](https://t.me/zaihuapd/46040) ⭐️ 8.0/10

12 月 12 日，OpenAI 据称在公开数学仓库中新增 12 篇由内部模型生成的文稿，声称已用 Lean 形式化证明了 abc 猜想、沙纽尔猜想以及涵盖经典黎曼假设的扩展黎曼假设。 如果这些声称得到独立验证，将是 AI 数学领域的重大里程碑，因为这三项都是著名未解猜想，而 Lean 验证能让机器生成的证明可被检查。这也将引发关于 AI 证明生成与形式化验证如何改变数学实践的更广泛讨论。 这一说法来自一条上下文被截断的 Telegram 帖子，未附独立验证或社区讨论。此外，Lean 证明只能验证形式化陈述能否从所选定义和公理推出，因此仍需检查每个形式化表述是否忠实对应原猜想。

telegram · zaihuapd · Dec 27, 13:53

**背景**: abc 猜想研究整数加法与乘法（质因数）之间的关系：对于互质的 a+b=c，它用 abc 的不同质因数之积来约束 c，并可推出许多数论结果。沙纽尔猜想预测线性无关复数的指数之间存在代数独立性，其推论包括 e 与 π 的代数独立性。黎曼假设关乎质数分布，扩展版本则是对它的加强或推广。Lean 是一种交互式证明助手，可让数学家编写可被机器检查的形式化证明。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">abc conjecture - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>

</ul>
</details>

**标签**: `#AI for Mathematics`, `#OpenAI`, `#Lean`, `#Formal Verification`, `#Mathematical Conjectures`

---

<a id="item-6"></a>
## [评论文章警告：AI 控制权集中或将锁死未来研究](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) ⭐️ 7.0/10

Josh Strange 发表了一篇题为《Pulling up the ladder, locking down the future》（抽走梯子，锁死未来）的文章，认为对强大 AI 的控制权正日益集中于少数几家公司手中，而封锁开放访问的做法可能会锁死未来的研究，并削弱普通人挑战不公规则的能力。这篇观点性文章评分为 7.0/10，在 Hacker News 上引发激烈讨论，获得约 1189 分和 541 条评论。 前沿 AI 模型应当采用开放权重还是封闭模式，这一决定眼下正由少数几家实验室和监管者做出，它直接决定了谁能从事高水平研究，以及外界还能对这些系统保留多少独立审查的空间。这场争论还触及更广泛的 AI 治理问题：把能力集中在少数公司手里究竟是一种安全措施，还是形成了一种新的守门机制。 这篇文章属于观点评论而非技术突破，其最具争议之处在于用大量篇幅类比公民不服从：作者认为废除奴隶制、种族隔离和剥夺选举权都需要打破当时的法律，因此一个“零犯罪”的社会是停滞的。评论区的批评者则反驳说，文章隐含地把“平等”当作目标，而“独立性”——即随时可以切换到别家、摆脱某家实验室规则的束缚——比与在位者正面竞争更现实也更有用。

hackernews · joshstrange · Dec 27, 15:02 · [社区讨论](https://news.ycombinator.com/item?id=51074546)

**背景**: 开放权重模型指的是把训练好的参数公开发布、任何人都可以下载并在本地运行的模型，与之相对的是只能通过厂商 API 按其条款访问的封闭模型。这已成为 AI 政策的核心分歧点：包括 Anthropic 在内的主要实验室都被迫公开表明自己对开放权重模型的立场，因为它们被指想借此限制开放模型以保护自身业务；与此同时，安全研究者警告说，能力强且缺乏防护的开放模型正变得触手可及。学术论文《The Open-Weight Paradox》则认为“开放即风险、限制即安全”的二元框架本身有问题，因为在缺乏受监管替代方案时，访问限制可能只是转移了风险，而非真正降低风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/position-open-weights-models">Our position on open-weights models \ Anthropic</a></li>
<li><a href="https://arxiv.org/abs/2604.17413">The Open-Weight Paradox: Why Restricting Access to AI Models ...Our position on open-weights models \ AnthropicWhy open-weight models without guardrails are a AI safety ...Practical evaluation of AI models: PwCOpen models have real benefits. Do they outweigh the risks?The Open-Weight Paradox: Why Restricting Access to AI Models ...Open vs. closed: The debate shaping the future of AI - CNN</a></li>
<li><a href="https://www.npr.org/2026/05/31/nx-s1-5816391/ai-safety-concerns-danger-open-weight-models-risks">Why open-weight models without guardrails are a AI safety ...</a></li>

</ul>
</details>

**社区讨论**: 讨论区整体上对作者的忧虑抱有同情：一位评论者提到数学家陶哲轩向开放模型提问数学问题的截图，并担心未来研究可能只有在少数美国公司的特定部门里才能进行。许多人对“法律不等于正义”这一论点表示强烈赞同，其中一位称作者“火力全开，而且开得漂亮”；但也有不同意见认为，与其追求平等，不如追求独立性（做好随时切换的准备），并指出 Anthropic 其实无法真正禁止预训练。还有人质疑，各家实验室自己在训练数据抓取上的做法是否已经削弱了它们的道德立场。

**标签**: `#ai-policy`, `#open-access`, `#ai-ethics`, `#regulation`, `#hacker-news-discussion`

---

<a id="item-7"></a>
## [SHA-512 缩减轮碰撞攻击推进至 38 步](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

一篇新的 IACR ePrint 论文（2026/3595）首次给出了针对 37 步和 38 步 SHA-512 的实用标准初始值（standard-IV）碰撞攻击，并改进了 39 步 SHA-512 的理论碰撞攻击。找到一次 38 步碰撞的代价已降至约 2^53.58（约 1,479 个 V100 小时），作者还指出相关方法可以扩展到 SHA-256 的 38–39 步。 这一结果表明，针对缩减轮 SHA-2 的碰撞攻击正在快速推进——大约两年内从 80 步中的 28 步提升到 38 步，攻击代价从 2^99 降到约 2^53.6——这让人们更加关注现代哈希函数究竟还剩多少安全余量。完整的 SHA-512 和 SHA-256 仍未被攻破，已部署的系统目前并无直接风险，但密码学界通常把这类余量变化视为预警信号。 该攻击针对的是大幅削弱的变体：SHA-512 总共 80 步，38 步还不到完整函数的一半，而且论文本身也说明 39 步 SHA-512 仍只是理论结果。值得注意的是，共同作者 Hongbo Yu 也是 2005 年攻破 MD5 和 SHA-1 的论文作者之一；作者强调这些技术同样适用于 SHA-256，可达到其 64 步中的 38–39 步。

hackernews · quantumauditlab · Dec 27, 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**背景**: 哈希函数的碰撞攻击是指寻找两个不同输入却产生相同摘要，从而破坏数字签名、证书等把哈希当作唯一指纹来信任的系统；这与原像攻击不同，后者是针对某个指定的哈希值。SHA-2（包括 SHA-256 和 SHA-512）自 2001 年标准化以来，是现代 TLS、代码签名和区块链系统的基石。针对这类设计的密码分析通常先攻击缩减轮变体：SHA-512 会把每个消息块处理 80 次迭代（称为步或轮），能在多少步上实现碰撞，反映了通用攻击距离完整设计还有多远。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://eprint.iacr.org/2026/3595">New Collision Attacks on SHA-512 - eprint.iacr.org</a></li>
<li><a href="https://link.springer.com/chapter/10.1007/978-3-032-01901-1_7">New Collision Attacks on Round-Reduced SHA-512 - Springer</a></li>
<li><a href="https://en.wikipedia.org/wiki/Collision_attack">Collision attack - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论规模很大且整体颇具技术含量：许多评论者纠正了对标题的夸大解读，指出 80 步中的 38 步只是被严重削弱的版本，并非攻破 SHA-2，而且 SHA-512 已安全服役 25 年，而 MD5 和 SHA-1 大约十年内就被攻破。另一些人认为攻击只会越来越强，AI 可能进一步加速这一进程，因此建议开发者选择更长的密钥和更大的内部状态（所谓 "cryptomaxxing"）；也有评论者提出疑问，为何论文使用 "steps" 这一说法，而密码学其他领域通常说 "rounds"。

**标签**: `#cryptography`, `#SHA-512`, `#hash functions`, `#cryptanalysis`, `#security`

---

<a id="item-8"></a>
## [英伟达 AI 芯片已占用全球 6–9%的 EUV 光刻产能](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Epoch AI 的一项数据洞察估计，英伟达的 AI 芯片目前消耗了全球 EUV 光刻产能的 6–9%，相比 2023 年的约 1%大幅跃升。这一数字量化了 AI 加速器在多大程度上已成为全球最紧张半导体制造资源的消耗大户。 EUV 光刻机是生产先进制程逻辑芯片和存储芯片最紧的瓶颈，而且全部来自唯一供应商 ASML，因此哪怕只是几个百分点的份额变化，也意味着对未来产能的巨大绝对占用。这一趋势表明，AI 硬件需求正在越来越深地重塑半导体供应链，并可能挤出争夺同一批光刻机工时的其他产品。 这些数字是对英伟达加速器所占全球 EUV 机台工时份额的估算，这些芯片由台积电先进制程代工，并搭配 HBM 堆叠封装。由于 EUV 产能扩张缓慢、机台需要提前数年分配，AI 用量每上升一个百分点，都会对其他产品产能规划造成不成比例的压力。

hackernews · acossta · Dec 27, 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**背景**: EUV（极紫外）光刻使用 13.5 纳米波长的光在硅片上印制极其精细的电路图案，是制造最先进芯片的关键使能技术。荷兰的 ASML 是全球唯一能够大规模生产 EUV 光刻机的公司，因此成为全球芯片供应链中一个关键的单点。HBM（高带宽内存）是一种堆叠式 DRAM 技术，几乎只与数据中心中的 AI 加速器搭配使用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/EUV_lithography">EUV lithography - Wikipedia</a></li>
<li><a href="https://research.ibm.com/blog/what-is-euv-lithography">What is EUV lithography? - IBM Research</a></li>

</ul>
</details>

**社区讨论**: 评论者对供应链的集中度表示不安，指出只有一家荷兰公司掌握 EUV 技术，而且据称约一半的 EUV 产能用于几乎只服务 AI 数据中心的 HBM。一些人认为，这种资本密集的浪潮打破了初创公司依靠通用硬件进行创新的传统模式，造成更加不对称的竞争格局；也有人猜测中国最终会掌握这项技术，并畅想未来算力的瓶颈可能变成能源与散热而非硅本身。

**标签**: `#AI hardware`, `#semiconductor supply chain`, `#EUV lithography`, `#HBM`, `#Nvidia`

---

<a id="item-9"></a>
## [首尔大学教授称研究设想疑外泄，宣布停用 Claude](https://www.yna.co.kr/view/AKR20261224165100017) ⭐️ 7.0/10

计算生物学家、首尔大学教授马丁·施泰内格（Martin Steinegger）宣布停用 Anthropic 的 AI 模型 Claude。他表示，自己曾把未公开的研究设想输入 Claude，近期却收到 Anthropic 员工发来的、内容与之相关邮件；他称两者存在“明显重叠”，但也承认无法证明因果关系，同时还批评该模型的安全防护频繁干扰正当的计算生物学研究。 这一指控虽属间接证据且未获证实，但出自有影响力的科学家之口，因此成为检验 AI 厂商如何处理敏感用户输入与未发表研究成果的一次重要信任事件。它也放大了前沿 AI 实验室与学术界之间的分歧：许多研究者认为，生物安全防护如今拦下的是正当科研工作，而非真正的滥用行为。 施泰内格明确指出，其 Claude 对话内容与 Anthropic 邮件之间的重叠只具提示性而非结论性，因此真正的泄露路径——究竟是人工查看了数据，还是经由审核或支持流程流出——仍不得而知。他的第二项抱怨则指向 Anthropic 自己也承认的机制：涉及生物学的提问可能触发“降级回退”（fallback），改用能力较弱的模型，而 Anthropic 表示已在 2026 年调整相关策略以减少误判。

telegram · zaihuapd · Dec 27, 08:45

**背景**: 马丁·施泰内格是知名的计算生物学家，以开发广泛使用的蛋白质序列搜索与结构预测工具（如 MMseqs2 和 ColabFold）而闻名。Claude 是 Anthropic 的 AI 助手系列，出于对该类能力被滥用（例如用于生物武器相关研究）的担忧，Anthropic 为其加装了更严格的生物学防护。Anthropic 表示正在让这些防护更具分寸、减少误判，但不少科学家公开抱怨，这些限制妨碍了生物学、加密甚至数学等领域的正当研究。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.scientificamerican.com/article/why-scientists-are-pushing-back-against-anthropics-claude-ai-restrictions/">Why scientists are pushing back against Anthropic’s Claude AI ...</a></li>
<li><a href="https://www.anthropic.com/news/improving-fable-5-s-biology-safeguards">Improving Fable 5's biology safeguards - Anthropic</a></li>

</ul>
</details>

**标签**: `#AI privacy`, `#Anthropic Claude`, `#biosecurity guardrails`, `#research ethics`, `#trust and data governance`

---

<a id="item-10"></a>
## [韩国“全民 AI”将于 12 月 15 日上线，由三大财团承建](https://t.me/zaihuapd/46039) ⭐️ 7.0/10

韩国科学技术信息通信部宣布，国家级人工智能普惠项目“全民 AI”（모두의 AI）将于 12 月 15 日正式上线，面向全体国民免费、无限量开放。该服务基于韩国本土大模型，科技部称其综合性能达到海外主流付费 AI 服务的 90%。 这是首批由政府在国家级层面背书、面向全体国民免费开放的 AI 服务之一，让每位公民无论支付能力如何都能无限量使用。它同时也是“主权 AI”战略的一次试验：展示一个国家如何把公众需求引导至由本土电信与平台企业自研的模型，而非依赖海外供应商。 该服务由 SK 电讯、KT 和 Kakao 三大财团在 46 项课题上分工承建：SK 电讯提供无需安装 App 的语音和短信接入，方便老年用户；Kakao 将其接入 KakaoTalk；KT 则联动 Daum 门户的搜索、比价、电商和房产服务。官方公告未披露模型架构、具体评测基准，也未说明支撑“无限量免费”的推理服务成本由谁承担。

telegram · zaihuapd · Dec 27, 12:55

**背景**: 近年来，多个国家出于数据主权、成本和供应链安全的考虑，推动“主权 AI”计划，力图在本土构建或托管人工智能模型。韩国拥有实力较强的本地玩家——SK 电讯运营自研的 A.X 系列大模型，KT 和 Kakao 也都有大规模的 AI 研发投入——同时拥有高普及率的智能手机与网络环境。把这些资源整合进一个统一由政府冠名的服务并不常见：此类计划大多只是资助模型研发，而不是直接向全体国民交付面向消费者的产品。

**标签**: `#AI policy`, `#South Korea`, `#LLM`, `#sovereign AI`, `#AI accessibility`

---

<a id="item-11"></a>
## [密码学研究者联名呼吁 Anthropic 与 OpenAI 开放模型用于漏洞研究](https://t.me/zaihuapd/46041) ⭐️ 7.0/10

12 月 11 日，一批密码学研究者发表联名声明（发布在 cryptography-letter.ai），呼吁 Anthropic 和 OpenAI 调整政策，在防范滥用的前提下向密码学界开放前沿模型，用于寻找密码算法的弱点。研究者指出，由于攻击者可以改用其他模型去寻找同样的漏洞，限制防御方反而会让攻击者占据优势。 这封联名声明把模型访问权限这一技术问题变成了公共政策议题：谁有权用前沿 AI 从事安全研究。如果头部实验室限制防御性研究者，而相同能力却扩散到其他模型和厂商手中，最终结果可能是安全性下降而非提升。声明的结果可能影响学术界密码学研究、漏洞研究以及漏洞协同披露实践在整个 AI 行业中的访问规则。 研究者提出的诉求是附条件的——在配套防滥用保障措施的前提下开放，而非无限制发布；其核心论点是模型能力的不对称扩散，而不是对模型安全性的主张。这份声明出现在 Anthropic 与 OpenAI 披露其研究者在测试未发布模型时分别发现了互联网所依赖的部分密码学算法的弱点之后。

telegram · zaihuapd · Dec 27, 16:20

**背景**: Anthropic 与 OpenAI 在 12 月初的联合声明中表示，各自的研究人员在使用未发布模型时分别发现了部分广泛使用的密码学算法的弱点；Anthropic 还发表研究，展示了模型发现了针对为后量子时代设计的数字签名方案 HAWK 的改进攻击方法。由于这类结果具有明显的军民两用性质，两家公司对模型在密码分析中的使用设定了限制。密码学研究者则认为，审计算法、测试标准、检查实现等防御性工作恰恰最需要最强的模型，而决心实施攻击的人并不会受到同等限制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://casrai.org/news/anthropic-openai-ai-models-cryptography-weaknesses-joint-statement-2026">Anthropic, OpenAI AI Models Find Crypto Flaws — CASRAI</a></li>
<li><a href="https://postquantum.com/security-pqc/anthropic-openai-cryptography-weaknesses/">Anthropic and OpenAI Disclose Cryptographic Weaknesses</a></li>
<li><a href="https://www.anthropic.com/research/discovering-cryptographic-weaknesses">Discovering cryptographic weaknesses with Claude \ Anthropic</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#cryptography`, `#security research`, `#open access`, `#policy`

---