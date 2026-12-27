---
layout: default
title: "Horizon Summary: 2026-12-27 (ZH)"
date: 2026-12-27
lang: zh
---

> From 23 items, 10 important content pieces were selected

---

1. [HN 热议：AI 时代软件供给过剩，却无人真正使用](#item-1) ⭐️ 8.0/10
2. [朝鲜黑客借美国 AI 开发恶意软件，窃取逾 1400 名受害者文件](#item-2) ⭐️ 8.0/10
3. [Rust 从零重写微信客户端，声称完整复刻原生协议栈](#item-3) ⭐️ 8.0/10
4. [黑客借 AI 攻击国内 50 余家支付机构结算账户，企业被划走数百万元](#item-4) ⭐️ 8.0/10
5. [Epoch AI：前沿 AI 约 11 个月后落地笔记本级开源模型](#item-5) ⭐️ 7.0/10
6. [文章认为生物学难以套用 AI 的“苦涩教训”算力定律](#item-6) ⭐️ 7.0/10
7. [Proxmox VE 控制台漏洞可让容器用户获得宿主机 root 权限](#item-7) ⭐️ 7.0/10
8. [NamiOS 宣称要做更简单、更快的 Nix 声明式替代方案](#item-8) ⭐️ 7.0/10
9. [蚂蚁百灵开源 Ling-3.3-flash，AA 智能指数居全球开源模型第二](#item-9) ⭐️ 7.0/10
10. [Google Antigravity 向所有用户开放云端部署](#item-10) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [HN 热议：AI 时代软件供给过剩，却无人真正使用](https://news.ycombinator.com/item?id=51061881) ⭐️ 8.0/10

一篇题为《每个人都在造东西，却没有人用任何东西》的 Hacker News 帖子获得 1421 分和 1019 条评论，作者指出如今每天都有成千上万个并非“随手糊出来”的项目发布，但几乎没有人真正安装和使用它们。作者认为，原本属于各个小众社区的受众如今全都变成了开发者，不再消费他人的作品，并建议让 AI agent 去执行由大型组织定义的任务，或者给用户提供一份“代币该花在哪里”的多选题清单。 这场讨论反映出开发者群体日益增长的焦虑：AI 辅助编程几乎让软件生产变得免费，但注意力和分发渠道依然稀缺，供需关系被彻底倒转。对于正在做工具的人来说，它提出了一个尖锐问题——快速发布是否还能创造价值，并暗示行业可能向那些为 agent 定义任务的平台集中，而非由个人各自提示自己的小项目。 原帖是纯粹的观点表达，并没有提供数据支撑，但它用“发布即遗忘的垃圾项目”（fire and forget slop）这一说法，形象描述了仓库里泛滥的项目与各自埋头做小众工具的人群。评论区进一步延伸了这一观点，有人称行业“基本已经死了”，一位有 20 年经验的开发者投递了约 1000 个岗位却只拿到寥寥几次面试，还有人认为低价值软件再也无法卖出高价。

hackernews · thelamer · Dec 26, 15:10

**背景**: 所谓“vibe coding”（氛围编程），指的是用自然语言描述需求、让大模型或 agent 生成代码，如今已成为一种主流做法；自主编码 agent 已经能够规划跨文件改动、运行测试套件并提交 pull request，几乎不需要人工盯守。这使得做一个小应用的成本几乎被压缩到所消耗 token 的价格，而关于 token 经济学的研究显示，agentic 编程的主要开销其实在于后续的细化与验证，而非最初的代码生成。结果是，发布出去的项目数量增长得远比愿意尝试它们的用户数量快得多。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Vibe_coding">Vibe coding - Wikipedia</a></li>
<li><a href="https://www.ibm.com/think/topics/vibe-coding">What is Vibe Coding? | IBM</a></li>
<li><a href="https://arxiv.org/abs/2601.14470">Tokenomics: Quantifying Where Tokens Are Used in Agentic ...The Economics of Agentic AI: How Much Does One Agentic ...AI agent token spend management - IBMAgentic AI Enterprise Token Cost | EY - USHow Do AI Agents Spend Your Money? Analyzing and Predicting ...Gartner Predicts AI Coding Costs Will Surpass Average ...</a></li>

</ul>
</details>

**社区讨论**: 讨论情绪分裂但颇具反思性：得票最高的评论把当下 agent 生成的软件比作早期留声机录音——里面全是人们在对着麦克风说“testing 123”，那只是新奇感，后来人们才意识到听众想要的是顶尖艺术家的高质量作品。另一些人则从根本上否定了原帖的前提，他们描述自己做的都是只有自己一个用户的专属工具，二十年来乐在其中，甚至采用近乎零配置的“suckless/Gentoo”哲学。

**标签**: `#AI code generation`, `#software industry`, `#developer culture`, `#open source`, `#Hacker News discussion`

---

<a id="item-2"></a>
## [朝鲜黑客借美国 AI 开发恶意软件，窃取逾 1400 名受害者文件](https://www.wsj.com/tech/cybersecurity/north-koreas-hackers-used-american-ai-to-steal-faces-files-and-crypto-64824c5b?st=6SzTEH) ⭐️ 8.0/10

据《华尔街日报》调查，朝鲜黑客利用包括 Anthropic 的 Claude 在内的美国商业 AI 工具开发恶意软件并实施社会工程学攻击，相关服务器中存有窃自 1400 多名受害者的文件。在今年 10 月据报发生的币安 60 亿美元失窃案之前，该团伙已入侵至少 5 名币安员工的电脑，其中包括 2 名高管。 这是国家背景攻击者将西方主流大模型武器化、用于开发恶意软件和诈骗的具体证据，说明商业 AI 的安全护栏已成为网络防御的前线。加密货币交易所以及任何被朝鲜社会工程学攻击锁定的机构，如今面对的对手能力正随 AI 的进步而同步放大。 Claude 的聊天会话标题显示，黑客当时在试探如何窃取密码和记录键盘输入；他们反复使用的手法是以虚假视频通话偷录受害者，再诱导对方“更新”某款应用以植入恶意软件，随后用这段录像去诱骗下一个目标。报道记录了这种滥用行为，但并未量化 AI 工具相较传统手法在其中贡献了多少。

telegram · zaihuapd · Dec 26, 05:56

**背景**: Claude 是 Anthropic 推出的大语言模型，此前已有记录显示恶意软件开发者滥用 Claude Code 来开发勒索软件和实施数据勒索活动。社会工程学指的是操纵人的信任与行为而非利用技术漏洞，这也是虚假视频通话和“立即更新”这类紧急诱导能对防护严密的组织奏效的原因。与朝鲜有关联的团伙长期以加密货币公司为目标，因为窃取的加密货币难以追踪，并且可以为其国家提供资金。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/malware-devs-abuse-anthropics-claude-ai-to-build-ransomware/">Malware devs abuse Anthropic’s Claude AI to build ransomware</a></li>
<li><a href="https://zh.wikipedia.org/wiki/社会工程学">社会工程学 - 维基百科，自由的百科全书</a></li>
<li><a href="https://cloud.tencent.com/developer/article/2736348">社会工程学攻击机理、风险演化与综合防御体系研究-腾讯云开发者社区-...</a></li>

</ul>
</details>

**标签**: `#AI security`, `#cybersecurity`, `#LLM misuse`, `#North Korea`, `#cryptocurrency`

---

<a id="item-3"></a>
## [Rust 从零重写微信客户端，声称完整复刻原生协议栈](https://github.com/thisnick/agent-wechat) ⭐️ 8.0/10

GitHub 项目 thisnick/agent-wechat 声称用纯 Rust 从零复刻了微信原生协议栈，并支持对官方 Linux 客户端加密数据库的原地读写，完全抛弃了官方客户端、DLL Hook 和 RPA。据称其功能覆盖一对一/群组音视频通话、SILK 语音、视频号、朋友圈、收藏笔记、转账红包、公众号和小程序，并以统一的 Rust 核心同时输出原生桌面端、CLI、HTTP/SSE/WebSocket API 和 AI Agent 插件，作者称在不到 11 个月内以近乎单人加 AI 的方式写了约 75 万行代码。 长期以来，第三方微信自动化与研究依赖脆弱的 DLL Hook 或界面自动化，每次客户端更新就可能失效；一个提供稳定 API 和 Agent 插件的原生协议实现，有望大幅降低 AI Agent 自动化的门槛，并为逆向工程与安全研究社区提供一个可复用的参考客户端。如果其声称的通话、小程序乃至支付等覆盖范围属实，它将是公开渠道中最完整的非官方微信实现之一。 该项目使用纯 Rust 编写，不依赖 OpenSSL，甚至可编译为 WASM 供第三方复用。但 75 万行代码与“完整功能对齐”的说法源自一个没有评论、也无独立验证的 Telegram 聚合频道，在代码被审计或他人复现之前应保持怀疑；此外，非官方客户端对使用者而言还存在封号与法律/服务条款风险。

telegram · zaihuapd · Dec 26, 14:33

**背景**: 微信客户端与服务端之间的通信使用腾讯自研的 MMTLS 协议，Citizen Lab 的安全研究者已通过逆向工程对其（包括类 TLS 的握手流程）做了公开分析。微信语音消息采用最初由 Skype 开发的 SILK 编码，因此社区中存在专门的 Rust、Go 工具用于把 .silk 转成 WAV。桌面端方面，较新的微信 4.x 版本使用 SQLCipher 加密的 SQLite 数据库存储聊天记录，第三方工具通常需要先提取密钥才能读取消息。因此，一个能直接说原生协议并原地读写该数据库的客户端，既绕开了 Hook 也绕开了官方客户端，其工程量远大于界面自动化。

<details><summary>参考链接</summary>
<ul>
<li><a href="/go/v1/AQKUwJ5KhL2TazCIzAFKfVzW7ti4rUeI_MMVk-2AgJGJ1qBmMHB4U37mcpN-1FE03gJepbS5-qx_8OQ7PmeBp8Yd5bdVr2vhU7HCYDzUI7xYuZnoCOLJTji0L5k3RsgJcbAM_qkceJ6mmJmUcZ1SilEN2xdRPSB6-HyEe6RijmTPcQ_ZDEYNn8sMzJz08-PNbAJZTzSoIXj14dNFq_yCDY5pTkdi0DdWzG5d192ORyJhxoqPr9gJVubYUgw6a5-CNxAfOaK0scLUl3oAij__1IRL1PI4BDctmltWAA">Should We Chat, Too? Security Analysis of WeChat’s MMTLS Encryption Protocol - The Citizen Lab</a></li>
<li><a href="https://silk.ljh.sh/">Home | silk</a></li>
<li><a href="https://deepwiki.com/ylytdeng/wechat-decrypt/2-database-decryption-pipeline">Database Decryption Pipeline | ylytdeng/wechat-decrypt | DeepWiki</a></li>

</ul>
</details>

**标签**: `#Rust`, `#reverse-engineering`, `#WeChat`, `#protocol-implementation`, `#open-source`, `#AI-agents`

---

<a id="item-4"></a>
## [黑客借 AI 攻击国内 50 余家支付机构结算账户，企业被划走数百万元](https://finance.caixin.com/2026-12-26/102519369.html) ⭐️ 8.0/10

据财新 12 月 26 日报道，多位支付行业人士称，国内 50 多家第三方支付机构银企直连业务端口的结算账户遭黑客借助 AI 工具入侵，最近一波攻击发生在 12 月 24 日夜间，个别企业账户被划走数百万元。财新称，这是 2026 年 9 月末以来黑客借 AI 密集攻击全球金融系统浪潮中，首个中国内地案例。 该事件表明 AI 工具已被用于攻击银企直连这一大型企业资金划转的可信通道，受影响机构数量众多说明这已是行业层面的普遍风险而非孤立的单点事故。同时，面向企业转售银企直连接口的代理商（第四方机构）以及承载划款指令的企业侧 ERP、OA 系统安全，也将因此受到更严格的审视。 支付行业人士透露，攻击路径是先利用漏洞进入企业侧的 ERP、OA 系统，篡改系统代码后再向银行下发划款指令。两位人士证实，一家出现资金损失的企业所用银企直连接口服务，由上海某第三方支付机构的代理商（即第四方机构）提供。

telegram · zaihuapd · Dec 26, 15:08

**背景**: 银企直连是银行系统与企业 ERP 或财务系统直接对接的电子银行服务模式，企业可在自身财务系统界面上实时办理账户查询、单笔或批量转账、回单下载等资金管理业务，主要服务于建有 ERP 系统的大型集团企业，第三方支付机构及其代理商往往会转售或聚合此类接口。由于划款指令是由企业自身系统发出的，一旦该系统被入侵，攻击者就能以企业名义发出看似合法的付款指令。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://baike.baidu.com/item/银企直连系统/7800657">银企互联 - 百度百科</a></li>
<li><a href="https://bank.pingan.com/gongsi/dianziyinhang/yinqizhilian.shtml">银企直联-平安银行 - Ping An Bank</a></li>
<li><a href="https://tech.ifeng.com/c/8zBtDkmIZ4L">黑客被指借AI入侵银企直连账户，50多家支付机构端口受波及</a></li>

</ul>
</details>

**标签**: `#security`, `#AI-attacks`, `#fintech`, `#payment-systems`, `#incident-report`

---

<a id="item-5"></a>
## [Epoch AI：前沿 AI 约 11 个月后落地笔记本级开源模型](https://epoch.ai/data-insights/laptop-open-models-eci-gap) ⭐️ 7.0/10

Epoch AI 发布了一则数据洞察，称按照其 Epoch 能力指数（ECI）衡量，前沿级别的 AI 能力大约在前沿模型发布 11 个月后就会出现在笔记本可运行的开源权重模型中。该结论的依据是：当今前沿系统的 ECI 分数，已被小到能在消费级硬件上运行的开放模型追平。 约 11 个月的时间差，是衡量能力从闭源前沿实验室扩散到本地可运行开源模型速度的一个便捷指标，会影响端侧部署、隐私敏感型工作负载的决策，以及判断闭源模型的技术领先期到底能维持多久。它同时也给基准聚合方法带来压力，因为把小尺寸开源模型视作与前沿系统“等价”，意味着一种从业者在实际使用中往往感受不到的持平。 这一比较是通过 Epoch 能力指数完成的，它把众多基准的分数汇入单一通用能力量表，从而能在单个基准已经饱和的长时间跨度上比较模型。批评者指出，聚合分数掩盖了实际差异——上下文窗口大小、上下文崩塌的倾向、函数调用是否难用、是否会陷入循环等；而被广泛提及的约 300 亿参数这一本地模型尺寸，实际上反映的是消费级 GPU 与 Mac 统一内存在可用量化精度下的容量限制，而非能力上限。

hackernews · ksec · Dec 26, 16:19 · [社区讨论](https://news.ycombinator.com/item?id=51062875)

**背景**: Epoch 能力指数（ECI）是 Epoch AI 的一个项目，它把 50 多个不同 AI 基准的结果合并成单一“通用能力”量表，使分析者即使在单个基准失去区分度之后仍能跨年度比较模型。约 300 亿参数区间的开放权重模型是笔记本与单张消费级显卡的实用甜点，因此“笔记本级”其实是一个受硬件约束的代称，指普通用户真正能跑起来的东西。静态基准聚合分数一直受到批评，因为在杂乱、交互式、长上下文的任务中，它们只是真实世界效用的不完美代理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://epoch.ai/eci">Epoch Capabilities Index | Epoch AI</a></li>
<li><a href="https://epoch.ai/data/eci-documentation">ECI documentation – Overview | Epoch AI</a></li>
<li><a href="https://www.honeyhive.ai/learn/epoch-capabilities-index">Epoch Capabilities Index (ECI) - honeyhive.ai</a></li>

</ul>
</details>

**社区讨论**: 评论者总体上对这一框架提出反驳，认为 ECI 聚合分数错误地暗示了一个 270 亿参数的 Qwen 模型与 GPT-5 大致相当，却忽略了更小的上下文窗口、上下文崩塌、脆弱的函数调用以及循环问题。若干人补充了具体的本地部署视角——内存限制与统一内存定价解释了为何众多开源模型集中在 300 亿参数附近，而在 128GB 机器上更大尺寸的量化模型才是更现实的前沿替代品——另一些人则仍怀疑约 350 亿参数的模型在困难的多步任务上离前沿系统还相差甚远。

**标签**: `#open-source-models`, `#ai-benchmarks`, `#local-llm`, `#model-efficiency`, `#ai-hardware`

---

<a id="item-6"></a>
## [文章认为生物学难以套用 AI 的“苦涩教训”算力定律](https://aaronfeller.substack.com/p/the-bitter-lesson-of-biology) ⭐️ 7.0/10

Aaron Feller 在 Substack 上发表文章，认为生物学与软件和人工智能不同，并不遵循那条“苦涩教训”——即依靠算力和规模的通用的方法终将胜过人工设计的领域知识。该文在 Hacker News 上引发大量讨论（305 分、336 条评论），多位领域专家普遍认同并进一步拓展了其论点。 这篇文章反驳了一种常见假设：算力和数据规模的扩张会像解锁计算机视觉与自然语言处理那样解锁生物学——而这正是当下大量“AI for Biology”和 AI 药物研发投入的核心前提。如果真正的瓶颈在于领域结构和数据质量，那么针对生物学的专用工具与测量标准，其重要性至少不亚于更大的模型。 该内容是一篇观点分析文章，而非新研究成果或产品发布，因此其主张是论证性的而非实证性的。评论者提供了具体佐证：例如时间生物学研究大多默认只在单一时间点采样，从而抹掉了对细胞有意义的相位与时间结构信息；此外生物学不存在“API”式的边界，因为 DNA 是物理分子，RNA 有时也能充当酶。

hackernews · JohnHammersley · Dec 26, 14:51 · [社区讨论](https://news.ycombinator.com/item?id=51061657)

**背景**: “苦涩教训”指的是 Rich Sutton 于 2019 年发表的同名文章，它指出在人工智能发展史上，利用不断增长算力（搜索与学习）的方法，总是胜过那些依赖人工精心设计领域知识的系统。这一思想构成了现代“规模定律”（scaling laws）的基础：用更多数据训练的更大模型，凭借相对通用的架构就能取得更好的效果。然而生物学以噪声大、高度依赖上下文而著称：生命系统在物理和化学层面彼此纠缠，缺乏清晰的模块化抽象层，其产生的数据也难以在不同实验室和实验之间标准化。

**社区讨论**: 评论区整体持支持态度：一位有五年合成生物学经验的从业者称作者“说得太对了”，并列出生物学缺乏“API”边界、RNA 有时充当酶、蛋白质功能依赖上下文等原因，说明生物学难以像计算机领域那样标准化。一位时间生物学家补充说，多数研究默认只取单一时间点，抹掉了有意义的时间结构，而现有 AI 无法恢复；另有评论者引用了一篇关于自然系统中归纳偏置的新论文，还有人援引 Gary Marcus 的神经符号观点，认为 AI 的实际进展往往来自确定性的约束机制而非单纯的规模扩张。

**标签**: `#AI/ML`, `#biology`, `#scaling laws`, `#science`, `#data quality`

---

<a id="item-7"></a>
## [Proxmox VE 控制台漏洞可让容器用户获得宿主机 root 权限](https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root) ⭐️ 7.0/10

Proxmox VE 的安全漏洞 CVE-2026-157312 允许仅拥有某个容器只读控制台（VNC/SPICE）权限的已登录宿主机用户在 Proxmox 宿主机上以 root 身份执行命令。安全厂商 StepSecurity 复现了该问题，并指出 spiceterm 3.4.3 已修复此漏洞，同时修复了同一转义序列解析器中的越界写漏洞 CVE-2026-157311。 Proxmox VE 是部署非常广泛的开源虚拟化平台，该漏洞能把一个低权限的控制台只读授权直接变成对宿主机的完全控制，对于多租户或委派运维的环境而言是非常严重的权限提升。它同时也会推动业界继续争论：与 Firecracker 这类微虚拟机相比，共享宿主机内核的 LXC 容器是否仍适合运行隔离性要求高的工作负载。 社区分析强调这不是容器逃逸：攻击者必须已经持有宿主机级凭据并具备对该容器的控制台读取权限，因此大多数 Proxmox 部署并不受影响。漏洞根源在于 spiceterm 对 CSI 转义序列的处理，此外 Proxmox 还单独修复了 pve-container 6.1.29 中一个涉及自定义环境配置的同类本地权限提升问题。

hackernews · acossta · Dec 26, 17:35 · [社区讨论](https://news.ycombinator.com/item?id=51063954)

**背景**: Proxmox VE 在一个管理界面中同时提供 KVM 虚拟机和 LXC 系统容器，容器控制台由名为 spiceterm 的工具负责渲染 SPICE/VNC 会话。LXC 容器与宿主机共享 Linux 内核，因此宿主机侧控制台或配置路径上的任何缺陷都可能完全绕过容器边界。而 Firecracker 这类微虚拟机为每个工作负载运行独立的轻量级客户机内核，用少量启动时间和内存开销换取小得多的故障影响范围。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root">Proxmox VE CVE-2026-157312: Console Flaw Lets Container Users ...</a></li>
<li><a href="https://app.opencve.io/cve/?vendor=proxmox">Proxmox CVEs and Security Vulnerabilities - OpenCVE</a></li>
<li><a href="https://www.pandastack.ai/blog/firecracker-vs-lxc-lxd/">Firecracker vs LXC/LXD: microVM vs containers · PandaStack</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认为该漏洞影响面较窄而非灾难性，有人总结称对大多数 Proxmox 部署来说几乎可以忽略，并澄清它并非容器逃逸。多位评论者主张对不可信工作负载应以微虚拟机取代 LXC 容器——其中一位指出 AI 让漏洞利用变得更容易——但也有人认为 LXC 在家庭实验室和资源受限场景中依然合适，一位恶意软件沙箱运营者则表示用容器做样本引爆一直风险较高。

**标签**: `#security`, `#vulnerability`, `#proxmox`, `#virtualization`, `#containers`

---

<a id="item-8"></a>
## [NamiOS 宣称要做更简单、更快的 Nix 声明式替代方案](https://namios.dev/#) ⭐️ 7.0/10

namios.dev 上的新项目推出了 namiOS，这是一个声明式包管理与系统配置工具，主打作为 Nix 的更简单、更快的替代方案。据评论者指出，它提供了可读性更强的 DSL，避开了 Nix 的求值开销，并使用基于 bubblewrap 的构建沙箱，而非 Nix 自研的沙箱实现。 Nix 与 NixOS 在可复现的声明式系统配置领域占据主导地位，但其陡峭的学习曲线是公认的采用门槛，因此一个门槛更低的替代方案有望吸引那些想要可复现性却不想学 Nix 语言的开发者。讨论还涉及一个现实争议：前沿 AI 工具是否已让这一学习曲线不再成为问题，这直接关系到更简单的封装型工具是否真有市场。 功能对等性是最大的疑问：评论者指出该工具似乎完全缺乏条件逻辑，而在管理多台设备时条件逻辑很快就会变得必不可少；同时也不清楚 namiOS 与底层操作系统的集成有多深，是否有类似于 NixOS 模块系统的等价机制。从目前定位看，它更像是包管理层面的替代品，而非可无缝替代 NixOS 的整机工作站管理方案。

hackernews · kunnbb · Dec 26, 13:08 · [社区讨论](https://news.ycombinator.com/item?id=51060641)

**背景**: Nix 是一个包管理器与构建系统，它用纯函数式语言描述软件包与配置，并把它们构建为可复现的隔离产物。NixOS 则更进一步，用单一声明式配置（以 Nix 语言与 NixOS 模块系统编写）来构建整个操作系统，包括软件包、配置文件、服务、用户账户与硬件设置。声明式配置与命令式方式相对，它描述的是期望的最终状态，而不是达成该状态所需的逐步命令，这正是这类系统能够实现可复现性的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nixos.org/learn/">Learn - Nix & NixOS</a></li>
<li><a href="https://wiki.nixos.org/wiki/NixOS_system_configuration">NixOS system configuration - Official NixOS Wiki</a></li>
<li><a href="https://nixos.org/guides/how-nix-works/">How Nix Works | Nix & NixOS</a></li>

</ul>
</details>

**社区讨论**: 整体情绪褒贬不一：一些人称赞其可读性更强的 DSL、省去的求值开销以及标准的 bubblewrap 沙箱，另一些人则认为该项目在同轮子重造，因为前沿 LLM 已经让编写 Nix flake 变得又快又简单。最尖锐的质疑集中在两点：缺少面向多设备场景的条件逻辑，以及与 NixOS 及其模块生态相比，其操作系统集成深度不足。

**标签**: `#nix`, `#package-management`, `#declarative-config`, `#linux`, `#devops`

---

<a id="item-9"></a>
## [蚂蚁百灵开源 Ling-3.3-flash，AA 智能指数居全球开源模型第二](https://www.bjnews.com.cn/detail/1798260168129048.html) ⭐️ 7.0/10

12 月 26 日，蚂蚁百灵发布并开源 Ling-3.3-flash 模型，支持 1M Token 上下文。据第三方机构 Artificial Analysis 的智能指数，该模型得分从上一代的 30 分升至 41 分，在全球开源模型中排第二，在开源 Flash 模型中居首。 在一项被广泛引用的综合智能指数上提升 11 分，让一款中国开源权重模型跻身开源阵营前列；而 Flash 级别的定位则表明，低价、长上下文的推理能力正成为新的竞争焦点。对于需要低成本处理超长上下文的开发者而言，这提供了一个可信的新选择。 API 定价为每百万 Token 输入 2.2 元、输出 8.8 元，缓存命中 0.22 元，属于同级别中较为低廉的一档。目前报道仅为一则简讯，未附技术报告、代码仓库细节，也没有除该指数得分之外的独立长上下文的评测结果。

telegram · zaihuapd · Dec 26, 07:55

**背景**: Ling（又称百灵）是蚂蚁集团的大模型家族，包含 Ling 非思考模型、Ring 思考（推理）模型以及 Ming 多模态系列；2025 年 10 月，蚂蚁还开源了万亿参数的 Ling-1T 旗舰模型。Artificial Analysis 智能指数是一项综合基准，汇集了覆盖知识工作、编程、科学和通用知识的多项高难度评测，用于给出一个可横向比较的模型能力指标。Flash 模型通常以牺牲部分能力换取更低的延迟和成本，因此该成绩在廉价模型这一细分层级中尤其值得关注。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.antgroup.com/en/news-media/press-releases/1759982400000">Ant Group Unveils Ling AI Model Family and Launches Trillion ...</a></li>
<li><a href="https://artificialanalysis.ai/methodology/intelligence-benchmarking">Artificial Analysis Intelligence Benchmarking Methodology</a></li>

</ul>
</details>

**标签**: `#LLM`, `#open-source models`, `#Ant Group`, `#model release`, `#benchmarks`

---

<a id="item-10"></a>
## [Google Antigravity 向所有用户开放云端部署](https://x.com/_mohansolo/status/2136898716070227969) ⭐️ 7.0/10

Google DeepMind 的 Varun Mohan 宣布，所有 Antigravity 用户现在都可以直接从 Google Cloud 远程代理部署应用，无需在本地配置任何云工具。符合条件的 Google AI Pro 与 Ultra 个人账号免绑信用卡即可获得最多 10 个免费线上应用部署额度，系统会自动配置 Cloud Run、Firestore 和 Google 登录，并生成可分享的 HTTPS 链接。 这消除了氛围编程（vibe-coding）工作流中最后一个主要摩擦点——此前 AI 生成的应用常常因用户不具备云配置能力而卡在部署环节。这也表明 AI 编码代理与云基础设施正在加速整合，Google 希望把代理辅助的原型开发直接转化为 Google Cloud 的使用量，从而在 AI 编码赛道对抗竞争对手。 部署通过对话方式触发：用户在聊天中描述应用后，远程代理会负责配置用于无服务器计算的 Cloud Run、用于数据存储的 Firestore 以及用于身份验证的 Google 登录。10 个免费部署名额仅限符合条件的 Google AI Pro 或 Ultra 个人账号，且额度用尽后是否会自动开始计费目前尚不明确。

telegram · zaihuapd · Dec 27, 03:00

**背景**: Google Antigravity 是 Google 的代理式编码平台，AI 代理可以在不同自主程度上编写、运行和测试代码；它以桌面应用、IDE、命令行工具和 Python SDK 的形式提供，支持 macOS、Windows 和 Linux，由 Gemini 模型驱动。Cloud Run 是 Google Cloud 的全托管无服务器平台，用于运行容器化应用，Firestore 则是其 NoSQL 文档数据库。在兴起的“氛围编程”领域中，生成代码已经变得很容易，但托管上线仍是障碍，把一键部署打包进代理正是为填补这一缺口。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Google_Antigravity">Google Antigravity - Wikipedia</a></li>
<li><a href="https://antigravity.google/">Google Antigravity — AI Agent Platform for Coding & Work</a></li>
<li><a href="https://cloud.google.com/serverless">Serverless - Google Cloud</a></li>

</ul>
</details>

**标签**: `#ai-coding`, `#google-cloud`, `#antigravity`, `#serverless-deployment`, `#developer-tools`

---