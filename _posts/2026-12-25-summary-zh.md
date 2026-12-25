---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> From 30 items, 9 important content pieces were selected

---

1. [上游 anacron 自 2025 年 12 月起被植入后门](#item-1) ⭐️ 9.0/10
2. [研究员披露完整零点击 AirDrop 攻击链](#item-2) ⭐️ 8.0/10
3. [ARM 黑苹果配上自研 Metal 驱动，支持 AMD RDNA3 显卡](#item-3) ⭐️ 8.0/10
4. [荷兰法院以旁观者隐私为由下令 Meta 停售智能眼镜](#item-4) ⭐️ 8.0/10
5. [黄仁勋：英伟达将转型为前沿 AI 模型公司](#item-5) ⭐️ 8.0/10
6. [圣母大学新技术凭少量血液一小时内诊断四种致命疾病](#item-6) ⭐️ 7.0/10
7. [Show HN：开发者以 3D 重建 5.3 公里柏林墙及其 1984 年涂鸦](#item-7) ⭐️ 7.0/10
8. [腾讯混元发布 Hy4 flash：224B 参数、激活 12B，支持 1M 上下文](#item-8) ⭐️ 7.0/10
9. [八大科技巨头联合支持美国政府后量子密码迁移指导](#item-9) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [上游 anacron 自 2025 年 12 月起被植入后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

oss-security 邮件列表披露，上游 anacron 自 2025 年 12 月起被植入后门，受影响版本为 2.3-46 至 2.3-53。这些被污染的软件包已随 Ubuntu 26.10、Kali Linux 以及 Debian testing/sid 分发。 这是一个已确认的上游开源软件包恶意后门，且已进入真实发行版版本，属于与 2024 年 xz-utils 事件同级别的重大供应链安全事件。由于 anacron 会被桌面/笔记本默认任务包一并安装，受影响的不只是服务器，普通工作站用户也在范围内；同时该事件也让人质疑：一个庞大却看似毫无价值的改动究竟是如何通过审查的。 讨论中指出，该后门似乎仅限本地权限提升，其载荷从一个位于 /tmp 的文件读取，因此攻击者首先需要具备在该目录写入文件的能力。Debian 稳定版不受影响（trixie 仅为 2.3-43），但 Debian testing/sid、Ubuntu 26.10 桌面版及其 27.04 每日构建镜像、Debian testing 的 live 镜像都包含问题版本。若简单地在 /tmp 中搜索 4096 字节的文件，载荷运行后可能检测不到，因为 anacron 会给该文件加上邮件头，使其增长到约 4300 字节——因此建议的检测命令为：sudo grep -laF 'Message-ID:1_LbOyJPOl_kNlU008ZLv4k_Uym-q9aY08ZfuTlk0B0=' /tmp/anacron-*。

hackernews · amlweems · Dec 24, 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**背景**: anacron 是一种周期性任务调度工具，与 cron 守护进程不同，它不假设机器一直开机运行，因此适合会休眠或关机的笔记本与桌面设备；它从 anacrontab 读取任务，并在 spool 目录中记录上次运行的时间戳。Debian 主要通过三个分支分发软件——稳定版（当前为 Debian 13 "Trixie"）、准备中的下一个版本 testing，以及不稳定版 Sid——因此进入 testing/sid 的软件包也可能流向 Ubuntu、Kali 等衍生发行版。与之类比的 xz-utils 事件发生在 2024 年 3 月（CVE-2024-3094），当时一名获得信任的贡献者花费数年建立信誉，随后在一个被广泛使用的压缩库中植入后门。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.man7.org/linux/man-pages/man8/anacron.8.html">anacron (8) - Linux manual page - man7.org</a></li>
<li><a href="https://www.linuxteck.com/debian-stable-vs-testing-vs-sid/">Debian Stable vs Testing vs Sid Explained: 3 Branches (2026)</a></li>
<li><a href="https://en.wikipedia.org/wiki/XZ_Utils_backdoor">XZ Utils backdoor - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者梳理了各发行版的具体受影响版本，并指出 Debian 稳定版用户是安全的；同时质疑这样一个庞大且毫无意义的改动是如何被合并进一个陈旧而稳定的软件包的，怀疑只是被走过场地盖章通过。也有人分析了攻击者可能的目标与限制条件（anacron 的依赖者多为桌面/笔记本任务包，/tmp 中的载荷需要写入权限），并在虚拟机中发现 anacron 会添加邮件头、使载荷超过 4096 字节后，给出了一条更精确的 grep 检测命令。

**标签**: `#supply-chain-security`, `#backdoor`, `#linux`, `#open-source-security`, `#package-management`

---

<a id="item-2"></a>
## [研究员披露完整零点击 AirDrop 攻击链](https://calif.io/research/airdrop) ⭐️ 8.0/10

一名安全研究员公开披露了一条完整的零点击 AirDrop 利用链，将 AirDrop 的 TLS 漏洞与 iOS PDF 查看器漏洞串联起来，可在无需用户交互的情况下触发。 这意味着攻击者可能在不诱骗用户点击的情况下远程攻破 iPhone，对高价值目标和普通 AirDrop 用户都构成更高风险，也说明网络协议漏洞与本地解析漏洞的组合能绕过 iOS 的多层防护。 据社区讨论，该利用链依赖伪造身份，使 AirDrop 请求看起来来自受信任设备甚至受害者自己的设备；Lockdown Mode 会要求用户先确认再接收文件，但伪造身份仍然有效。评论还提到研究者据称持有另外三个关键 iOS 漏洞（包括一个沙盒逃逸），但公开摘要未说明具体的受影响 iOS 版本或 CVE 编号。

hackernews · tech234a · Dec 24, 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**背景**: AirDrop 是苹果的近距离文件分享功能，底层依赖 Apple Wireless Direct Link（AWDL），一种基于 802.11 的私有自组网协议，让设备无需路由器或互联网即可发现并直连。由于附近设备可以直接向 iPhone 发起 AirDrop 连接，其配对与认证层一旦存在缺陷就格外敏感。零点击（0-click）意味着受害者不需要点击链接、打开文件或确认弹窗即可被触发。PDF 查看器之所以反复成为攻击目标，是因为 PDF 格式复杂、解析器和嵌入特性众多，容易产生内存破坏类漏洞。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://portswigger.net/research/fickle-pdfs-exploiting-browser-rendering-discrepancies">Fickle PDFs: exploiting browser rendering discrepancies</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍对 iOS PDF 查看器反复出现可利用漏洞感到担忧，并质疑为何不把该查看器或库放进更严格的沙箱中。他们还在追问研究者所称持有的另外三个关键 iOS 漏洞（包括沙盒逃逸）是否已披露给苹果，并指出 Lockdown Mode 的确认提示会被伪造的 AirDrop 身份削弱。

**标签**: `#security`, `#iOS`, `#AirDrop`, `#exploit-chain`, `#zero-click`

---

<a id="item-3"></a>
## [ARM 黑苹果配上自研 Metal 驱动，支持 AMD RDNA3 显卡](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling 发布博文，记录了他在一台非苹果 ARM 设备（System76 Thelio Astra）上跑起 macOS 的 ARM 黑苹果方案，并展示了他自己编写的 Metal 驱动，让 Apple 从未在 macOS 中支持过的 AMD RDNA3 显卡得以工作。 这证明在非苹果 ARM 硬件上实现独立显卡加速是可行的，填补了规模虽小但不断壮大的 ARM 黑苹果社区的一块关键空白，同时也凸显出苹果图形驱动栈依然高度封闭。 Metal 并未向第三方驱动作者公开规范，因此为 RDNA3 编写驱动需要逆向分析其接口；评论区中有人提出可以用 metal2vulkan 一致性测试套件来验证这个驱动的正确性。

hackernews · trollied · Dec 24, 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**背景**: Metal 是苹果在 macOS 和 iOS 上通用的低开销图形与计算 API，苹果只为自家 Mac 中的特定 GPU 提供闭源驱动——Intel 版 Mac 曾支持部分 AMD 显卡，但 Apple 芯片版 macOS 完全不为独立 AMD 显卡提供驱动。黑苹果指的是在非苹果硬件上运行 macOS，过去通常指 Intel PC，而 HackintARM、Snapintosh 等项目近来已证明未经修改的 macOS 可以在非苹果 AArch64 机器上启动。RDNA3 是 AMD Radeon RX 7000 系列显卡所用的架构，macOS 任何版本都从未正式支持过它。

**社区讨论**: 评论者总体上热情且充满怀旧情绪，资深黑苹果用户回忆起当年为省钱自己攒“Mac”、折腾内核崩溃和 kext 安装器的日子，metal2vulkan 的作者则主动提出用自己的一致性测试套件来验证这个驱动。也有反对声音认为苹果硬件本身就是业界最佳，真正拖后腿的是操作系统而非硬件。

**标签**: `#hackintosh`, `#metal`, `#amd-gpu`, `#arm`, `#gpu-drivers`

---

<a id="item-4"></a>
## [荷兰法院以旁观者隐私为由下令 Meta 停售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 8.0/10

荷兰一家法院在简易程序中裁定，Meta 必须停止在荷兰销售其智能眼镜，支持了隐私组织 The Firewall 与 Offlimits 基金会的诉求。法官认为，这类眼镜外观与普通眼镜无异，只能让旁观者在任何场合自行判断是否正被拍摄、以及是否看得见那盏录制指示灯。 这是法院首次将可穿戴设备的外观形态本身（而不仅仅是数据处理方式）认定为隐私损害，可能为欧洲各国监管带摄像头眼镜树立先例。它可能给 Meta 类似 Ray-Ban 智能眼镜的商业推广带来阻力，并鼓励消费者组织在欧盟其他司法辖区申请类似禁令。 该命令源于消费者组织而非监管机构提起的 kort geding（简易禁令程序），仅针对荷兰境内的销售，实体争议仍在继续审理。Meta 的智能眼镜右镜腿确实配有录制指示灯，2026 年 8 月的固件更新还加入了防篡改检测，但隐私倡导者指出一枚简单的贴纸仍可遮住这盏灯。

hackernews · jacquesm · Dec 24, 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**背景**: Meta 的智能眼镜由眼镜巨头 Luxottica 旗下的 Ray-Ban 品牌共同打造，可以免手拍摄照片和视频，唯一的外部提示是镜腿上的一颗白色小灯。荷兰刑法（第 139a–b 条与第 441b 条）本就限制在公共场合秘密拍摄或录音他人，GDPR 也要求收集旁观者个人数据必须具备合法依据。欧洲法院正越来越多地被要求回答：这类设备的外观是否让旁观者的知情同意在实践中根本无法取得。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.pcmag.com/explainers/are-you-being-secretly-recorded-heres-how-to-spot-smart-camera-glasses">Are You Being Secretly Recorded? Here's How to Spot Smart ...</a></li>
<li><a href="https://www.techbuzz.ai/articles/meta-s-always-recording-smart-glasses-raise-privacy-stakes">How to Tell If Meta Ray-Ban Glasses Are Recording (And Why ...</a></li>
<li><a href="https://gdprlocal.com/gdpr-for-wearable-technology/">GDPR for Wearable Technology: Compliance Guide</a></li>

</ul>
</details>

**社区讨论**: 评论者总体上支持原告一方，有人赞赏法官的论证，也有人指出在公共场合用隐蔽摄像或录音设备偷拍陌生人在荷兰本就构成刑事犯罪。质疑者则反问为何商场监控摄像头和衬衫口袋里的手机不受同样限制；还有人指出 Luxottica 同样被起诉，而作为身份象征广受欢迎的 Ray-Ban 品牌却几乎未被提及。

**标签**: `#privacy`, `#Meta`, `#smart-glasses`, `#regulation`, `#Netherlands`

---

<a id="item-5"></a>
## [黄仁勋：英伟达将转型为前沿 AI 模型公司](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 8.0/10

黄仁勋宣布英伟达将重新定位为一家前沿 AI 模型公司，同时把硬件业务转向类似订阅制的模式，由英伟达保留对芯片的所有权。在谈到芯片位置与最终用途时，黄仁勋表示：“我们与其说是出售产品，不如说是在本质上出租产品。” 英伟达是 OpenAI、Anthropic、谷歌等公司训练模型所用 GPU 的主要供应商，因此进军模型研发意味着它将与自己的客户直接竞争。从销售芯片转向出租芯片可能重塑数据中心的成本结构和英伟达的收入确认方式，也表明这家硬件厂商如今把模型所有权视为战略要地。 据报道，英伟达将对其供应给区域云服务商的整套 AI 系统在使用寿命期内保留所有权，并追踪每套系统的位置和使用者，这一框架最初是黄仁勋作为防止英伟达硬件被非法出口和使用的措施提出的。从销售转向租赁可能给英伟达的账务处理带来新的复杂性。

hackernews · theanonymousone · Dec 24, 11:33 · [社区讨论](https://news.ycombinator.com/item?id=51036170)

**背景**: 英伟达设计支撑着大多数大规模 AI 训练的 GPU 和完整系统，其客户既包括领先的模型开发商，也包括云服务提供商。对先进 AI 芯片的出口管制让厂商更难掌握硬件的最终去向，这也是追踪和保留所有权被包装成合规手段的原因。前沿模型是规模最大、成本最高的一类 AI 系统，需要在数千个加速器上进行大规模训练，因此开发这些模型的公司同时也是英伟达最大的买家。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.barrons.com/articles/nvidia-leasing-hardware-megaspeed-exports-219f1d1b">Did Nvidia Just Change Its Business Model? - Barron's</a></li>
<li><a href="https://fourweekmba.com/ai-nvidias-rent-not-sell-plan-explained-who-owns-the-gpus/">Nvidia’s Rent-Not-Sell Plan, Explained: Who Owns the GPUs</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/nvidia-chips-rental-model-could-033109771.html?fr=sycsrp_catchall">Nvidia’s Chips Rental Model Could Offer ‘Substantially More ...</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍称赞黄仁勋把出口管制压力转化为新的增长引擎，但也警告与自己的客户竞争存在风险——有人举出 3dfx 被英伟达低价收购的警示案例。还有人指出，出于延迟、安全和业务连续性考虑，机器人工厂等场景仍会需要部署在本地的推理硬件；而英伟达打造前沿模型的最大障碍是人才，因为真正懂得训练这类模型的人很少，且集中在 OpenAI、Anthropic 和 Google DeepMind，并往往在理念上与 AI 安全阵营一致。

**标签**: `#nvidia`, `#ai-industry`, `#business-model`, `#llm`, `#hardware`

---

<a id="item-6"></a>
## [圣母大学新技术凭少量血液一小时内诊断四种致命疾病](https://conductorshare.nd.edu/news/new-technology-can-diagnose-four-deadly-diseases-in-an-hour/) ⭐️ 7.0/10

圣母大学（University of Notre Dame）的研究人员展示了一种诊断技术：利用微米级、单侧镀金属的“Janus”微球与少量血液样本中的外泌体结合后布朗运动发生的变化，在不到一小时内即可识别四种致命疾病。该方法无需庞大的实验室仪器，而是通过光学方式读取微球结合外泌体后旋转与闪光的改变。 如果该技术能够推广到目标四种疾病之外，就有望实现低成本、快速的床旁筛查，摆脱对中心化实验室和漫长检测周期的依赖。这在医疗资源匮乏或急诊场景中尤为重要——癌症、脓毒症或心血管疾病等疾病的早期发现往往受限于检测手段的可及性。 这些微球是单侧镀金属的荧光微粒，只有当金属面背向探测器时才能被看到；当它们与外泌体结合后，布朗运动与旋转会发生可测量的变化，分析系统据此推断疾病的特征信号。目前该工作仍处于实验室原理验证阶段，仅针对四种疾病，尚未见临床验证或商业化落地的报道。

hackernews · giuliomagnifico · Dec 24, 10:20 · [社区讨论](https://news.ycombinator.com/item?id=51035653)

**背景**: 外泌体是细胞释放到血液等体液中的微小脂质囊泡，携带着可作为疾病信号的蛋白质和核酸；基于外泌体的生物传感是当前的研究热点，因为它是实现微创“液体活检”的途径之一。Janus 微球是一种具有两个表面性质不同半球的不对称颗粒，因其不对称性可实现定向结合与依赖取向的光学行为，正被探索用于床旁检测。布朗运动是悬浮于流体中的微粒受热扰动产生的随机运动，而在这项技术中，它被当作测量信号使用，而非需要消除的噪声。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.mdpi.com/2079-6374/12/9/689">Application of Janus Particles in Point-of-Care Testing - MDPI</a></li>
<li><a href="https://www.sciencedirect.com/science/article/pii/S0956566325002362">Biosensor-based methods for exosome detection with ...</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC12384618/">Cutting-Edge Sensor Technologies for Exosome Detection ...</a></li>

</ul>
</details>

**社区讨论**: 评论区总体积极但也不乏实质性质疑：有人直接贴出了已发表的原始研究链接，并详细解释了 Janus 微球结合外泌体后布朗运动变化这一传感机理；也有人重提 Theranos 作为对“一滴血”式宣传的警示；还有观点认为，如果多抽一些血能换来更准确、更全面的结果，那么一味追求减少血量本身就是错误目标。此外，不少人追问该方法能否推广到最初四种疾病之外，以及整个检测中最困难的技术环节究竟是什么。

**标签**: `#medical-diagnostics`, `#biotech`, `#exosome-sensing`, `#hacker-news`, `#research`

---

<a id="item-7"></a>
## [Show HN：开发者以 3D 重建 5.3 公里柏林墙及其 1984 年涂鸦](https://mackgrenfell.com/berlin-wall) ⭐️ 7.0/10

一位开发者在 mackgrenfell.com 上线了一个交互式网页项目，用 3D 方式重建了 1984 年 6 月时长达 5.3 公里的柏林墙，将档案涂鸦放回其原始位置，标注了在此丧生者的姓名，并展示了部分墙体构件的去向。该项目登上 Hacker News 首页，获得 223 个赞和 88 条评论，社区称赞其创意，但批评其用生成式 AI 而非原始照片来还原涂鸦。 该项目同时展现了生成式 AI 用于文化遗产领域的潜力与陷阱：它让一个难以亲临的历史遗迹可以在浏览器中被探索，但 AI 对不完整照片素材的修补明显改变了涂鸦原作，抹去了其中的含义与创作意图。这场讨论表明，在数字人文工作中，忠实使用档案素材比让画面看起来完整平滑更重要。 评论者指出了具体错误：一幅反战涂鸦原本是在“peace”字样上方画着一支被掰成两截的 AK-47，模型却生成了一把模糊的孩童风格手枪；献给 Ernst Mundt 的纪念结构和花圈被渲染成墙面上的颜料，尽管它明明高出墙体，且在说明中被标注为“墙前”。不少人建议在素材允许的情况下，把档案照片直接投影到墙体几何表面，而不是生成新的画作。

hackernews · mektrik · Dec 24, 11:07 · [社区讨论](https://news.ycombinator.com/item?id=51035998)

**背景**: 柏林墙自 1961 年 8 月 13 日起分割东柏林与西柏林，直到 1989 年 11 月 9 日，其西侧墙面成为成千上万游客与居民涂鸦的画布。由于柏林墙在 1989 年后大部分被拆除，现存墙段也已被搬迁或覆盖重绘，档案照片——许多收藏于德国联邦档案馆的 Bild 图和柏林墙基金会等机构——成为还原当年样貌的主要依据。生成式图像修补（inpainting）是指用 AI 模型填充图像中缺失或不清晰区域的技术，常被用于档案照片只拍到墙面一部分的情况。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mackgrenfell.com/berlin-wall">The Berlin Wall, reconstructed</a></li>
<li><a href="https://websitedesignawards.com/site/the-berlin-wall-reconstructed">The Berlin Wall, reconstructed — Site of the Day, 8.6/10 ...</a></li>
<li><a href="https://www.mdpi.com/2073-8994/18/1/94">Image Inpainting Methods: A Review of Deep Learning ... - MDPI</a></li>

</ul>
</details>

**社区讨论**: 88 条评论总体对创意持肯定态度——“这是绝妙的概念”“依然很惊艳”——但几乎一致批评 AI 重绘的涂鸦被简化甚至完全画错，多位用户贴出了与联邦档案馆原始照片的对比。也有人提出文化层面的担忧，认为四十年前的个人涂鸦被商品化并被算法咀嚼后再抛给大众，而作者本人也承认应当使用原始作品。

**标签**: `#3D reconstruction`, `#generative AI`, `#digital humanities`, `#web graphics`, `#Berlin Wall`

---

<a id="item-8"></a>
## [腾讯混元发布 Hy4 flash：224B 参数、激活 12B，支持 1M 上下文](https://t.me/zaihuapd/45978) ⭐️ 7.0/10

腾讯混元发布 Hy4 flash，这是一款总参数 224B、每 token 仅激活 12B 的多模态混合专家（MoE）模型，支持 1M 上下文窗口。官方称其综合效果略优于 Hy4 preview，而在内部评测集 WorkIndex 上的单任务成本仅为 Hy4 preview 的 1/13、Hy4 正式版的 1/20，API 定价为每百万 Token 输入 0.5 元、输出 2 元。 这次发布主打成本效率而非能力上限，官方所称单任务成本降至 1/13 至 1/20，直接瞄准对成本敏感的生产部署场景——在这些场景中，Token 单价和单任务开销往往决定智能体类工作负载是否可行。腾讯同时表示计划开源该模型，这将使开源权重阵营再添一个大型多模态模型，与国内外竞品正面竞争。 Hy4 flash 已在腾讯云 TokenHub、WorkBuddy 和元宝上线，并在 11 月 30 日前提供 WorkBuddy 限免与 API 5 折优惠。需要注意的是，1/13 和 1/20 这两个数字指的是腾讯内部 WorkIndex 评测集上的端到端单任务成本（综合了输出长度、工具调用次数与运行时间），而非每百万 Token 的报价；此外，该模型属于以效率为导向的渐进式发布，而非能力层面的范式突破。

telegram · zaihuapd · Dec 24, 07:34

**背景**: 混合专家（MoE）模型将原本单一的稠密前馈网络替换为多个专家子网络，由路由机制为每个 token 只激活其中一小部分，因此一个总参数 224B 的模型每 token 实际只需约 12B 激活参数参与计算，在保留大模型容量的同时显著降低推理开销。这也是“总参数”与“激活参数”必须区分的原因，同时也说明每百万 Token 报价并不等于单任务成本——在 Token 单价相近的情况下，更短的输出、更快的推理和更少的工具调用同样能降低端到端成本。腾讯称 Hy4 flash 是通过架构优化与强化学习压缩任务成本，而非单纯依靠降价。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cloud.tencent.com/developer/techpedia/2753/22719">Hy4 flash 的单任务成本与竞品模型相比处于什么水平？</a></li>
<li><a href="https://blog.csdn.net/weixin_32830601/article/details/162467195">MoE模型参数激活机制深度解析：原理、误区与工程实践-CSDN博客</a></li>
<li><a href="https://codexqa.cn/articles/tencent-hy4-flash-workindex-zh">单任务成本是 Hy4 的 1/20：混元用 WorkIndex 评 Hy4 flash 的日常工...</a></li>

</ul>
</details>

**标签**: `#LLM`, `#MoE`, `#Tencent Hunyuan`, `#open-source`, `#inference-cost`, `#multimodal`

---

<a id="item-9"></a>
## [八大科技巨头联合支持美国政府后量子密码迁移指导](https://t.me/zaihuapd/45990) ⭐️ 7.0/10

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 联合发表声明，强烈支持美国政府发布的指导意见，敦促各组织机构采用美国国家标准与技术研究院（NIST）后量子密码（PQC）标准中的算法并尽快加快迁移进程，同时表示正在努力支持各机构和政府在互联网上落实这一变革。该声明紧随美国国家安全局 12 月 1 日发布的网络安全公告，后者建议国家安全系统运营方立即加速向后量子密码迁移，第一步是清点密码资产并将 TLS 升级至 1.3。 这八家签署方共同运营着全球相当大比例的云基础设施、浏览器、操作系统和 AI 服务，因此它们的公开背书意味着后量子迁移已经从标准制定阶段转向对整个生态施加实际部署压力。处理长期敏感数据的组织机构，以及为其提供支持的安全与基础设施工程师，如今面临更明确的预期：应当清点自身密码资产并开始混合部署，而不是等待最终期限。 NSA 公告给出的具体第一步是编制密码资产清单（通常称为密码物料清单，即 CBOM）并迁移到 TLS 1.3，而 NIST 的三套标准——用于密钥封装的 ML-KEM 以及用于数字签名的 ML-DSA 和 SLH-DSA——现已可立即投入使用。诸如 X25519MLKEM768 这类将经典椭圆曲线方案与 ML-KEM 结合的混合密钥交换已在当前浏览器和 TLS 库中落地，但这份联合声明本身属于表态背书而非新的技术研究，也未设定具有约束力的时间表。

telegram · zaihuapd · Dec 25, 03:01

**背景**: 后量子密码是指为抵御未来量子计算机攻击而设计的算法：量子计算机可运行 Shor 算法，从而破解支撑当今绝大多数 TLS 流量的 RSA 和椭圆曲线密码。NIST 开展了多年的标准化流程，并于 2024 年最终确定了三套标准：ML-KEM（源自 CRYSTALS-Kyber）、ML-DSA（源自 CRYSTALS-Dilithium）以及 SLH-DSA（源自 SPHINCS+），其中最后一套是基于哈希的后备方案，以防基于格的 ML-DSA 被证明存在弱点。紧迫性主要来自“先窃取、后解密”攻击，即攻击者今天录制加密流量并存储起来，等未来量子计算机出现后再解密，这意味着具有长期保密要求的数据如今已经处于风险之中。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC</a></li>
<li><a href="https://en.wikipedia.org/wiki/NIST_Post-Quantum_Cryptography_Standardization">NIST Post-Quantum Cryptography Standardization - Wikipedia</a></li>
<li><a href="https://www.sonarsource.com/blog/why-you-need-a-cbom/">Cryptographic Bill of Materials (CBOM) | Crypto Agility | Sonar</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#security`, `#NIST standards`, `#TLS 1.3`, `#industry announcement`

---