---
layout: default
title: "Horizon Summary: 2026-12-17 (ZH)"
date: 2026-12-17
lang: zh
---

> From 39 items, 15 important content pieces were selected

---

1. [加拿大 C-22 法案生效，Windscribe 宣布迁出加拿大](#item-1) ⭐️ 8.0/10
2. [影子图书馆聚合站 Anna's Archive 疑似关停](#item-2) ⭐️ 8.0/10
3. [DirtyWrap 内核 TLS 漏洞波及 v4.20 以来全部 Linux 内核，可本地提权至 root](#item-3) ⭐️ 8.0/10
4. [iOS 相机权限绕过：点「不允许」后应用仍能调用摄像头](#item-4) ⭐️ 8.0/10
5. [谷歌发布 Gemini Live 1 与实验性 Gemini Live Duplex 1](#item-5) ⭐️ 8.0/10
6. [fast.ai：AI 直奔答案的做法，忽视了数十年的“问题发现”研究](#item-6) ⭐️ 8.0/10
7. [Oracle24Shell：潜伏 24 年的 Oracle XML DB 漏洞可无认证远程执行命令](#item-7) ⭐️ 8.0/10
8. [吉林大学两团队实现 270K 超导转变，刷新世界纪录](#item-8) ⭐️ 8.0/10
9. [“Own Your Phone”运动呼吁保障用户购机后的代码控制权](#item-9) ⭐️ 7.0/10
10. [Redis 确认遭入侵：26 个客户数据库共 8.4 MB 备份被窃取](#item-10) ⭐️ 7.0/10
11. [Allstate 承认其系统遭近乎持续的 AI 攻击](#item-11) ⭐️ 7.0/10
12. [谷歌推出面向受审查防御者的 Gemini Titanium 网络安全模型](#item-12) ⭐️ 7.0/10
13. [字节跳动豆包日活跃用户破亿，推广成本创公司破亿产品新低](#item-13) ⭐️ 7.0/10
14. [苹果与美光签署 85 亿美元协议，在美国生产未来调制解调器内存](#item-14) ⭐️ 7.0/10
15. [美科技巨头游说参议院，推动十年内禁止各州自定 AI 立法](#item-15) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [加拿大 C-22 法案生效，Windscribe 宣布迁出加拿大](https://news.ycombinator.com/item?id=50927980) ⭐️ 8.0/10

加拿大的《合法访问法》（C-22 法案）已获得御准正式成为法律，赋予政府在无需事先司法授权的情况下，秘密要求数字服务提供商在其产品中内置合法访问与监控能力。作为回应，总部位于多伦多的 VPN 服务商 Windscribe 宣布拒绝遵守，并将把公司总部迁出加拿大。 该法律开创了政府可以强制即时通讯应用、智能家居设备乃至手机和笔记本电脑为监控目的重新设计的先例，直接影响所有在加拿大提供数字服务的公司以及数百万用户的隐私。它也折射出全球“合法访问”立法的更广泛趋势（类似欧盟 Chat Control 与英国《调查权力法》的争论），并出现了企业宁愿迁出也不愿合规的现象。 据加拿大公民自由协会（CCLA）称，该法案允许政府在无司法授权的情况下命令服务商在产品中内置监控工具，可能追踪用户位置、联系人和应用使用情况，并将数据保留最长六个月，且相关义务可以秘密方式施加。C-22 法案于 2026 年 3 月 12 日提出，2026 年 12 月 16 日获御准，其对《刑法》《刑事事项司法协助法》和加拿大安全情报局（CSIS）法的修订将于 2027 年 6 月 14 日生效；Windscribe 表示迁址后其服务和“不记录日志”政策保持不变。

hackernews · slopinthebag · Dec 16, 23:44

**背景**: C-22 法案又称《合法访问法》，是加拿大试图更新执法与情报机构从电信运营商和在线服务获取数据规则的最新努力。此前的合法访问立法尝试（如 2002 年和 2009 年的版本）因隐私争议而告吹，但本次版本新增了强制性的“技术能力”要求，实际上迫使服务商预先建设拦截基础设施。批评者指出，这类强制访问系统本身就不安全：美国已确认，被称为“盐台风”（Salt Typhoon）的与中国有关联的攻击者曾入侵 AT&T、Verizon 等运营商为合法监听而建设的监听系统，使合规要求本身成为攻击面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.justice.gc.ca/eng/csj-sjc/pl/c22/">Changes to laws on timely access to information (Bill C-22 ...</a></li>
<li><a href="https://ccla.org/take-action/civil-liberties-alerts/bill-c-22-lawful-access-threatens-your-privacy-and-security/">Bill C-22: Lawful Access Threatens Your Privacy and Security</a></li>
<li><a href="https://whogoverns.ca/bills/c22">Bill C-22: Lawful Access & Surveillance Act, WhoGoverns</a></li>

</ul>
</details>

**社区讨论**: 评论整体上持批评和警觉态度。Windscribe 创始人 Yegor 指出，C-22 早在 3 月就已提出，却在媒体几乎完全沉默的情况下走完众议院和参议院程序，他呼吁公众关注政府举动并尽早发声。其他评论者认为强制访问系统已被证明是攻击面（盐台风/CALEA 案例），预计会面临《权利与自由宪章》第 8 条的挑战，担心 Signal 等应用退出加拿大，并呼吁联系本区议员，不过也有人表示写了信却未获回复。

**标签**: `#privacy`, `#surveillance`, `#public-policy`, `#canada`, `#security`

---

<a id="item-2"></a>
## [影子图书馆聚合站 Anna's Archive 疑似关停](https://annas-archive.gl/) ⭐️ 8.0/10

聚合 Sci-Hub、Z-Library 与 Library Genesis 记录的大型影子图书馆搜索引擎 Anna's Archive 疑似关停，其网站目前仅剩一段告别信息，感谢多年来的支持，并警告任何未用其公钥签名却自称 Anna's Archive 的人都是骗子。该消息在社区获得约 2569 分、630 条评论，成为同期讨论度最高的数字保存话题之一。 Anna's Archive 被广泛称为人类历史上最大的开放图书与论文集合，它的消失使大量无法通过机构订阅获取付费文献的研究者、学生和普通读者失去了一个核心入口。这一事件也再次引发争论：当正式机构和版权制度留下空白时，究竟该由谁来承担保存人类文献遗产的责任。 该档案馆声称收录约 7160 万册图书和 2.395 亿篇论文，运营方呼吁志愿者继续以自己名义托管并做种保存数据副本。社区成员指出，去中心化的种子做种一直很薄弱——有评论者称其种子分类不足，难以有选择地镜像——而 Z-Library、LibGen 以及较新的站点 WeLib 仍能覆盖其中相当一部分内容。

hackernews · jarboot · Dec 16, 18:58 · [社区讨论](https://news.ycombinator.com/item?id=50924202)

**背景**: 影子图书馆是指那些免费提供数以百万计图书和学术论文下载的大型在线资源库，其内容绕过了出版商付费墙和版权限制。Library Genesis（LibGen）主要收录图书，Sci-Hub 则提供研究论文的免费获取；2022 年由一位化名运营者创办的 Anna's Archive 充当搜索层，索引两者的记录以及 Z-Library 的内容，并引导用户前往第三方来源。由于这类网站游走在合法分发渠道之外，随时面临下架和域名查封，其长期存续依赖镜像站点和志愿者维护的种子。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna's_Archive">Anna's Archive - Wikipedia</a></li>
<li><a href="https://annas-archive.gd/">annas-archive.gd</a></li>
<li><a href="https://en.wikipedia.org/wiki/Sci-Hub">Sci-Hub - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍表达了惋惜之情，称赞该档案馆对研究者和公众都是极其宝贵的资源；也有人分享了具体的保存行动——一位读者称自己花费约 1.1 万欧元购置了一台配有 18 块 22TB 硬盘的 Dell R740xd2，用于下载并为 Sci-Hub、Z-Library 和 LibGen 的内容做种。还有人引用 David Graeber 关于非正式、有时非法系统的论述，指出当正式机构无法服务普通人时这类系统便会自然出现，并向其他人推荐 Z-Library、LibGen、open-slum.org 和 WeLib 等尚存的替代站点。

**标签**: `#digital-preservation`, `#copyright`, `#open-access`, `#shadow-libraries`, `#decentralization`

---

<a id="item-3"></a>
## [DirtyWrap 内核 TLS 漏洞波及 v4.20 以来全部 Linux 内核，可本地提权至 root](https://seclists.org/oss-sec/2026/q4/1214) ⭐️ 8.0/10

安全研究员 Juan Agustin Niccolini 公开了 Linux 内核 kTLS 子系统漏洞“DirtyWrap”（CVE-2026-145930）的利用代码，该漏洞允许普通本地用户修改页缓存中的只读文件并提权至 root。该漏洞影响从 v4.20 到 v7.4-rc6 的未修复内核及部分向后移植版本（如 RHEL 8.10），研究员称已用它从默认配置的 Docker 容器逃逸到宿主机 root，并在 Ubuntu 22.04 与 24.04 上验证成功。 由于缺陷代码自 v4.20 起就存在于主线内核，RHEL/AlmaLinux/Rocky/Oracle/CloudLinux 8–10、Debian 12/13 及 Ubuntu 24.04 等大量在网系统均处于风险之中，而已验证的容器逃逸意味着多租户宿主机和 CI 环境可能从容器内部被攻破。这也延续了近年由内核网络栈代码引发提权漏洞的趋势，重新引发将复杂解析逻辑移出内核空间的呼声。 该漏洞无法远程利用，需要本机代码执行权限且系统已加载 tls 模块；RHEL/CentOS 6、7 不受影响，Ubuntu 26.04 因默认限制加载 tls 模块而通常难以利用。官方建议的缓解方式是在 /etc/modprobe.d 中写入 `install tls /bin/false` 并执行 `modprobe -r bonding tls` 卸载模块，但评论者指出 Azure 虚拟机上的 mlx5_core 依赖 tls 模块，禁用后可能导致网络异常。

hackernews · MarcScott · Dec 17, 00:04 · [社区讨论](https://news.ycombinator.com/item?id=50928210)

**背景**: kTLS（内核 TLS）是 Linux 内核的一项功能，它把通常由 OpenSSL 等用户态库处理的 TLS 记录层移入内核，从而实现零拷贝 HTTPS 以及在支持卸载的网卡上进行 TLS 加解密卸载。它作为 TCP 套接字上的上层协议暴露给用户，并以名为 tls 的可加载模块实现，因此缓解措施主要聚焦于禁止加载该模块。名称中的“Dirty”沿用了 Dirty COW、Dirty Pipe 等历史 Linux 页缓存写入漏洞的命名习惯，这类漏洞的核心都是让攻击者获得对只读文件页的写权限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html">New Linux 'Dirty Wrap' Exploit Lets Unprivileged Users Gain ...</a></li>
<li><a href="https://threatdefence.com/article/dirty-wrap-cve-2026-145930-linux-kernel-tls-patching-hunting">Dirty Wrap CVE-2026-145930: Linux Kernel Patching and Hunting</a></li>
<li><a href="https://www.kernel.org/doc/html/latest/networking/tls.html">Kernel TLS — The Linux Kernel documentation</a></li>

</ul>
</details>

**社区讨论**: 评论者质疑为何内核网络栈代码被允许修改只读页缓存的写权限，并指出 Azure 上 mlx5_core 依赖 tls 模块，使得基于 modprobe 的缓解方案难以落地。还有人追问 OpenAI 此前披露的大批 Linux 本地提权漏洞的细节，亦有读者对容器逃逸的说法表示怀疑，认为默认配置、无挂载且无额外权限的 Docker 容器无法触及宿主机的 SUID 二进制文件。

**标签**: `#linux`, `#security`, `#privilege-escalation`, `#kernel`, `#containers`

---

<a id="item-4"></a>
## [iOS 相机权限绕过：点「不允许」后应用仍能调用摄像头](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 8.0/10

一名安全研究员于 2026 年 12 月 15 日发布文章，披露了编号为 CVE-2026-86990 的 iOS 漏洞：用户在相机权限弹窗上点击「不允许」后，应用依然能够获取摄像头画面。苹果已于 2026 年 10 月 26 日在 iOS/iPadOS 27.2、26.7.2 和 18.7.11，以及 macOS 27.2、26.7.2 和 visionOS 27.2 中修复了该问题。 iOS 隐私弹窗的核心承诺在于用户的明确拒绝会被严格执行，因此这类绕过会动摇数以百万计用户所依赖的整套权限模型的信任基础，而这些权限正是用来保护摄像头等敏感传感器数据的。它同时也让人质疑绿色摄像头指示点能否可靠反映真实的摄像头访问，因为在绝大多数设备上该指示点由软件控制。 相关补丁于 2026 年 10 月 26 日随 iOS/iPadOS、macOS 和 visionOS 一同推送，也就是说已更新的用户在 12 月 15 日技术细节公开之前就已获得数周保护。值得注意的是，绿色录制指示点在大多数设备上并非由硬件强制实现：有评论者引用苹果官方安全博客指出，只有 iPhone 18 和「Duo」通过硬件层面强制该指示。

hackernews · MrFinch · Dec 16, 19:19 · [社区讨论](https://news.ycombinator.com/item?id=50924548)

**背景**: iOS 会把摄像头、麦克风和位置等敏感硬件的访问权限置于系统权限弹窗之后，只有用户明确同意后应用才会获得授权。CVE 是公开登记漏洞的编号，而苹果通常会在研究细节公开之前先在点版本更新中推送修复，这正是本次补丁早于文章发布的原因。状态栏中的绿色圆点是 iOS 长期沿用的「传感器正在被使用」的视觉提示，而讨论指出在大多数硬件上它只是软件层面的通知，而非硬件强制的指示。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://adigitalboom.com/news/iphone-camera-permission-bug/">iPhone Bug Let an App Use the Camera After ‘Don’t Allow’</a></li>
<li><a href="https://support.apple.com/en-us/149230">About the security content of iOS 27.2 and iPadOS 27.2</a></li>
<li><a href="https://9to5mac.com/2026/10/30/security-bite-this-ios-27-2-camera-bug-still-isnt-enough-to-make-me-buy-a-camera-cover/">Security Bite: This iOS 27.2 camera bug still isn’t enough to ...</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍感到担忧。一位曾在苹果 FaceTime 团队工作的前员工表示，显示绿色圆点所需的权限由正在使用摄像头的应用自行掌控，因此处于该访问级别的进程可以无视指示点随意使用摄像头。还有人对大多数设备的指示点并非硬件驱动表示「震惊」，另有多人描述了遇到的类似绕过现象——应用在未获授权的情况下似乎仍知道用户所在国家，以及在广告跳转提示中点击「不允许」后应用依然被打开——这暗示 iOS 权限执行机制可能存在更广泛的系统性问题。

**标签**: `#security`, `#iOS`, `#privacy`, `#vulnerability`, `#permissions`

---

<a id="item-5"></a>
## [谷歌发布 Gemini Live 1 与实验性 Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 8.0/10

谷歌发布了 Gemini Live 1，一个已在 AI Studio 和 Gemini API 中提供的生产级语音智能体模型；同时推出实验性的 Gemini Live Duplex 1，可同时处理连续的音频和视频流，支持自然的重叠对话、随时打断和主动倾听提示。两者都可通过新的 Live Interactions API 访问，该 API 支持 WebRTC 和 WebSocket 连接，并具备异步工具调用和 Google 搜索接地能力。 全双工交互是实时语音 AI 的一次质变，它不再依赖一问一答式的轮次管线，而是转向可随时打断、更自然的对话体验，这是客服、助手和实时屏幕共享等生产级语音智能体场景的关键要求。内置的 WebRTC 支持和异步工具调用也降低了开发者构建低延迟语音应用的集成门槛。 Gemini Live Duplex 1 被明确标注为实验性模型，它并非按轮次处理，而是同时处理输入的音频与视频流，生成低延迟语音回复并支持无缝打断与实时视觉理解；而 Gemini Live 1（gemini-live-1）则定位于面向全球发布的生产级模型。开发者可以在 Google AI Studio 中对双工模型进行压力测试，或通过 Live Interactions API 以 WebRTC/WebSocket 方式接入，官方同时发布了模型对比指南和定价信息。

hackernews · acossta · Dec 16, 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50925298)

**背景**: Gemini 的 Live API 是一个有状态的接口，通过 WebSocket 在客户端与服务器之间维持会话，使应用能够实时输入文本、音频和视频并接收原生音频输出。当前大多数语音助手采用半双工的轮次式模式——模型说话时就停止监听——这会造成尴尬的沉默，让打断变得很不自然。全双工模型则能同时聆听与说话，更接近人类交谈方式，但需要更复杂地处理回声、重叠发言和话轮转换。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1 - The Keyword</a></li>
<li><a href="https://deepmind.google/models/model-cards/gemini-live-duplex-1/">Gemini Live Duplex 1 - Model Card — Google DeepMind</a></li>
<li><a href="https://ai.google.dev/api/live">Live API - WebSockets API reference | Gemini API | Google AI ...</a></li>

</ul>
</details>

**社区讨论**: 评论区给出了褒贬不一的实测反馈：有用户发现使用几分钟后 AI Studio 的文字转录会比音频快一两句，疑似存在不同步问题；也有人表示 Gemini Live 1 在短会话中表现良好。此外还有人复现了一个回声问题：使用外放扬声器和开放麦克风时，Gemini 听到自己的声音却无法将其隔离出来——这说明回声处理仍是全双工落地的一大实际障碍。

**标签**: `#AI/ML`, `#voice-agents`, `#Google Gemini`, `#API-release`, `#real-time-speech`

---

<a id="item-6"></a>
## [fast.ai：AI 直奔答案的做法，忽视了数十年的“问题发现”研究](https://www.fast.ai/posts/2026-12-09-problem-finding/) ⭐️ 8.0/10

fast.ai 发表了一篇文章，指出当前 AI 工具在构建和使用方式上倾向于直接给出解决方案，从而低估了数十年来关于“问题发现”与探索性迭代的设计与创造力研究成果。文章进一步探讨如何利用这些尚未被充分挖掘的研究洞见来更好地塑造 AI 工具与交互模式，在 Hacker News 上获得 407 分和 182 条评论。 AI 助手内置的交互模式——一次提问、直接给答案——可能让用户习惯于跳过经验研究表明决定成果优劣的探索阶段。随着 AI 编程与设计工具迅速成为技术工作的默认界面，这一批评直接指向这些产品的设计方式，以及教育与专业实践可能发生的变化。 文章援引经典设计研究：在从 27 个物件中选择并绘制草图的实验中，学生分成两类——一类迅速挑选物件并开始作画，另一类则花费多达 50 分钟反复更换物件、调整排列与材料、擦除并重来。文章还区分了“自动化”（人把任务交给机器）与“协作”（人与模型共同迭代），并将问题定位为对交互设计的批评，而非对模型能力的评测。

hackernews · eigenBasis · Dec 16, 16:23 · [社区讨论](https://news.ycombinator.com/item?id=50921804)

**背景**: “问题发现”（problem finding）是创造力与设计研究中的概念（相关研究可追溯至 20 世纪 70 至 90 年代），它把界定和重新框定问题视为与解决问题相互独立、需要投入精力的活动，并与更具原创性的成果相关联。设计思维与人机交互研究长期关注工具和工作流程如何促进或抑制这一探索阶段。fast.ai 是由 Jeremy Howard 创办的教育与研究机构，以实用的深度学习课程及其对 AI 应如何开发与使用的评论而闻名。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.researchgate.net/publication/247528320_Problem_finding_and_problem_solving_Problem_finding_creativity_and_giftedness">(PDF) Problem finding and problem solving ... - ResearchGate</a></li>
<li><a href="https://www.researchgate.net/publication/302873384_Exploring_the_problem-finding_and_problem-solving_approach">Exploring the problem-finding and problem-solving approach.</a></li>

</ul>
</details>

**社区讨论**: 评论者大多顺着文章观点展开而非反驳：gavmor 认为标题写反了，文章实际是批评 AI 忽视了这些研究，而非“削弱”了它们；iainmerrick 进一步指出，只要人仍然承担识别正确问题的工作，AI 就是极佳的协作式假设检验工具。raincole 引用 27 物件绘图研究为讨论提供依据，mvkel 抛出“有 AI 加持的普通人胜过不用 AI 的专业律师”这一争议性说法，dogscatstrees 则把自动化与协作的区分类比为特斯拉与 Rivian 在自动驾驶路线上的差异。

**标签**: `#AI`, `#problem-solving`, `#design-research`, `#human-AI-collaboration`, `#HCI`

---

<a id="item-7"></a>
## [Oracle24Shell：潜伏 24 年的 Oracle XML DB 漏洞可无认证远程执行命令](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 8.0/10

Oracle 在 12 月关键补丁更新中修复了编号为 CVE-2026-127507、代号 Oracle24Shell 的漏洞，它潜伏在 Oracle XML DB 组件中约 24 年，CVSS 评分高达 9.8。攻击者无需任何账号，在解析 HTTP 认证头时触发整数下溢与越界写，即可经由网络执行系统命令，包括通过默认的 1521 数据库监听器触发。 一个可经默认 TNS 监听器触达、无需认证即可远程执行代码的漏洞，影响的 Oracle 数据库装机量极其庞大——涵盖 19c、21c、23ai 以及免费版，任何暴露在互联网上或网络分段薄弱的数据库都会立刻成为高价值目标。由于触发路径绕过了正常认证，它也不会留下常规的登录失败审计记录，从而压缩了被发现的时间窗口。 受影响版本被列为 19.3 至 19.32、21.3 至 21.24 以及 23.4.0 至 23.26.3（含 Free 版），19c 与 23ai 需分别升级到 19.33 和 23.26.4 及以上版本，21c 需安装 12 月补丁；目前尚无确认的在野利用，但技术分析与第三方利用代码已经流出。分析还指出，9.2、10.2 等已停止支持的老版本存在同源底层缺陷且没有官方补丁，同时需注意该消息的元数据（'/2026/12/' 的网址路径与格式异常的 CVE 编号）尚未得到独立证实。

telegram · zaihuapd · Dec 16, 16:25

**背景**: Oracle XML DB（XDB）是 Oracle 数据库的内置核心特性，自 9i/10g 时代起就随数据库一同提供原生 XML 存储能力，并通过其协议服务器以 HTTP、FTP、WebDAV 等标准互联网协议对外暴露数据仓库。Oracle Net Listener 默认监听 TCP 1521 端口，负责接收客户端连接请求并转交给数据库服务进程，因此监听器的可达性长期被视为安全边界。当某个漏洞可以在认证之前直接通过该监听器触发时，防守方往往只能立即打补丁或在防火墙上收紧 1521 端口的访问范围。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.oracle.com/en/database/oracle/oracle-database/19/adxdb/intro-to-XML-DB.html">Introduction to Oracle XML DB</a></li>
<li><a href="https://docs.oracle.com/en/database/oracle/oracle-database/19/netag/configuring-and-administering-oracle-net-listener.html">Configuring and Administering Oracle Net ListenerPort 1521 (Oracle TNS Listener): Uses and Security Risks防火墙未启用OracleTNS欺骗Oracle远程连接配置全攻略 - CSDN博客Oracle数据库 TNS配置解读(tnsnames.ora & listener.ora )1521端口是哪个数据库？Oracle监听端口用途与连接配置全解析</a></li>
<li><a href="https://www.immunitysec.com/ports/1521/">Port 1521 (Oracle TNS Listener): Uses and Security Risks</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerability`, `#Oracle Database`, `#remote code execution`, `#CVE`

---

<a id="item-8"></a>
## [吉林大学两团队实现 270K 超导转变，刷新世界纪录](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 8.0/10

吉林大学物理学院刘广韬与黄晓丽领衔的两个团队各自独立观测到 270K 及以上的超导转变，两篇论文同期发表于《自然》。刘广韬团队在十余组笼型三元富氢化合物 LaSc₂H₂₄样品中重复观测到 270K 以上超导转变，黄晓丽团队则在立方结构 La–Sc–H 体系中证实了同样的转变温度。 这一结果打破了此前由 LaH₁₀保持的约 250K 纪录，使氢基超导真正越过室温这一具有象征意义的门槛（距离约 295–300K 的常规定义室温已相当接近），三元笼状氢化物也因此成为寻找近常压室温超导体的头号候选体系。两项工作同期发表、相互独立验证，在一个长期受制于可重复性争议的领域里显著增强了可信度。 根据吉林大学此前披露的信息，LaSc₂H₂₄的超导转变是在约 195–266 GPa 的高压条件下测得的，因此这仍然是一个远离常压条件的高压现象；黄晓丽团队还进行了氢氘同位素替换，使转变温度下降约 72K，证实氢晶格振动（声子）是驱动电子配对的关键。材料体系源自马琰铭院士的设计思路与刘寒雨教授的理论计算，后者此前已预言 LaSc₂H₂₄中存在“热超导”。

telegram · zaihuapd · Dec 17, 00:46

**背景**: 富氢化合物之所以被视为理想的超导体，是因为轻质氢原子的振动频率极高，而在常规的声子媒介（BCS 型）超导机制中，振动频率越高通常意味着临界温度越高。难点在于必须把氢压缩到数百吉帕的极端压力下（接近行星内部的条件），才能形成致密、具有金属性的笼状（包合物）结构并实现导电。此前的里程碑包括约 203K 的 H₃S 和约 250K 的 LaH₁₀，此后理论研究者不断转向 La–Sc–H 等三元氢化物，因为它们比二元化合物具有更可调的化学组成。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.pnas.org/doi/10.1073/pnas.2401840121">Predicted hot superconductivity in LaSc2H24 under pressure | PNAS</a></li>
<li><a href="https://news.jlu.edu.cn/info/1306/62448.htm">吉林大学刘广韬教授团队在高温超导研究领域取得重大突破 制备理论预言...</a></li>
<li><a href="https://phy.jlu.edu.cn/info/1017/7118.htm">JACS | 刘寒雨、钟鑫、刘广韬在高压强下La-Sc-H三元氢基超导体研究取...</a></li>

</ul>
</details>

**标签**: `#superconductivity`, `#condensed matter physics`, `#materials science`, `#Nature`, `#research breakthrough`

---

<a id="item-9"></a>
## [“Own Your Phone”运动呼吁保障用户购机后的代码控制权](https://www.ownyourphone.org/) ⭐️ 7.0/10

名为“Own Your Phone”的新倡议运动提出，购买手机的用户在购机后对代码执行的控制权应等于或高于厂商，并且用户在行使这一权利时不应遭到应用和服务的歧视。该网站将这一诉求定义为“真正的数字所有权”，把开放 bootloader 的要求与以软件为核心的对“维修权”运动的延伸结合起来。 该运动把设备锁定问题重新定义为产权问题而非安全权衡问题，这可能影响监管机构和平台在 bootloader、应用商店把关以及侧载政策上的讨论。对于在手机上尝试定制 ROM 或基于大模型工具的开发者和爱好者而言，非歧视原则尤为重要，因为它针对的是私营应用与服务封锁被修改设备的能力。 该倡议围绕两项核心原则展开：权力对称，即终端用户对购机后代码执行的控制权永远不应低于厂商；以及非歧视，即用户选择行使这一权力时不应遭到应用或服务的惩罚。网站还公开了一个自托管的 Rybbit 统计仪表盘，而且该运动明确属于政策倡导而非技术发布。

hackernews · todsacerdoti · Dec 16, 19:58 · [社区讨论](https://news.ycombinator.com/item?id=50925154)

**背景**: 在大多数智能手机上，bootloader 是锁定的，这使用户无法安装 LineageOS、GrapheneOS 等替代操作系统，也无法修改系统级软件。近年来，硬件层面的“维修权”运动已取得进展，但软件锁定受到的关注要少得多，尽管它恰恰决定了设备实际能运行什么。该运动提出的“权力对称”理念源于这样一种观点：购买硬件应当带来真正的所有权，而不是与厂商之间的租赁关系。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ownyourphone.org/">They take your phone. We fight back. | Own Your Phone</a></li>

</ul>
</details>

**社区讨论**: 评论者几乎一致表示支持，称赞“权力对称”与“非歧视”的表述，并认为封锁设备修改会抑制人们在大模型和其他新工具上的试验。也有人提出了现实层面的反驳：许多手机由运营商分期付款，买家并未真正拥有硬件；而如今已是生活必需的应用（汽车智能钥匙、网约车、停车）也没有动力去支持定制 Android 系统或其他 Linux 系统。

**标签**: `#digital rights`, `#device ownership`, `#open platforms`, `#app stores`, `#tech policy`

---

<a id="item-10"></a>
## [Redis 确认遭入侵：26 个客户数据库共 8.4 MB 备份被窃取](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 7.0/10

Redis 发布安全事件披露公告，确认攻击者从其开发系统中窃取了 26 个客户数据库的备份数据，总计 8.4 MB，并详细说明了被取走的内容以及公司的处置过程。此次披露在影响范围和数据量上异常具体，明确指出了受影响的数据类型与受波及数据库的确切数量。 Redis 作为缓存、数据库和消息中间件，深入嵌入了无数生产系统的关键路径，因此托管服务厂商一旦被入侵，就会对下游客户形成类似供应链的连带风险。这起事件还被业界视为清晰、详尽的事故沟通范例，并重新引发了关于现有访问令牌模型能否限制单个凭据可拉取数据量的讨论。 按数据泄露事件的标准来看，这次外泄规模很小——26 个客户数据库备份合计约 8.4 MB——这限制了影响范围，但并未消除其中的敏感密钥或缓存数据被暴露的风险。公司围绕具体数字和影响边界进行说明，而非给出含糊的保证，评论者特别指出这一点堪称典范。

hackernews · wondersky · Dec 16, 18:45 · [社区讨论](https://news.ycombinator.com/item?id=50923985)

**背景**: Redis 是一种内存数据存储，被广泛用作缓存、主数据库和消息中间件；Redis Cloud 和 Redis Enterprise 等托管服务支持定时自动备份，可将数据库的完整内容快照写入 Amazon S3、Azure Blob Storage 或 Google Cloud Storage 等对象存储。由于备份快照包含整个数据集，即便单份备份体积不大，备份存储的访问权限仍然是高价值目标。现代 API 安全通常依托 scope（以空格分隔的声明，将令牌限制为对特定资源的特定操作）来落实最小权限原则，但这些 scope 传统上限定的是令牌“能做什么”，而不是它“能读取多少数据”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://auth0.com/blog/oauth2-access-tokens-and-principle-of-least-privilege/">OAuth 2.0 Access Tokens and the Principle of Least Privilege</a></li>
<li><a href="https://redis.io/docs/latest/operate/rc/databases/back-up-data/">Back up and export a database | Docs - Redis</a></li>
<li><a href="https://www.eon.io/blog/redis-backup">Redis Backup Guide: How to Back Up & Restore Redis Data</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍赞赏这次披露的清晰度与透明度，其中一人以 HashiCorp（现属 IBM）作为反面例子，说明事故沟通不该怎么做。一个被广泛讨论的建议是给访问密钥增加“数量”这一新维度——类似读写分离或短时效令牌——使意图获取少量数据的临时令牌无法下载全部历史数据，不过该评论者也承认实现起来较为复杂；还有人打趣说“MB”肯定是笔误，也有人反问为什么不干脆自己托管 Redis。

**标签**: `#security`, `#redis`, `#data-breach`, `#incident-response`, `#access-control`

---

<a id="item-11"></a>
## [Allstate 承认其系统遭近乎持续的 AI 攻击](https://www.allstate.com/serviceupdate) ⭐️ 7.0/10

Allstate 发布服务更新，承认其系统遭到 AI 工具的近乎持续攻击，并表示已撤销滞纳金、恢复已失效的保单，以免客户遭受经济损失或失去保障。该公告在 Hacker News 上引发大规模讨论（446 分、343 条评论），焦点是此类自动化攻击如今已多么普遍。 一家大型保险公司如此坦率地承认 AI 驱动的持续性机器人攻击已成为企业的常态而非例外事件，这在业内并不常见。它同时引出一个问题：当攻击影响到客户时，针对基础服务的消费者保护义务（类似航空业的赔付规则）是否应当适用。 讨论中的从业者表示，机器人流量在许多情况下已能突破 Cloudflare 等企业边缘防火墙，漏洞正被动态发现并利用，还有评论者预测到 2027 年运行时动态 AI 防御将成为所有公司的标配。也有人指出，暴露在公网上的机器几十年来一直遭到持续扫描，真正的变化在于攻击的自动化与自适应能力，而非攻击本身是否存在。

hackernews · deroe · Dec 16, 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50921788)

**背景**: AI 驱动的网络攻击利用机器学习来自动化、加速或增强攻击的各个阶段——生成逼真的钓鱼内容、产出可自适应的恶意软件并规避检测系统——使其比人工攻击更快、更易规模化且更难被发现。据报道，原本用于模拟攻击以帮助企业测试自身防御的工具 Artex 已被攻击者反过来用于实施真实的自动化攻击。任何拥有公网 IP 的机器都会遭到持续探测，这是系统管理员圈子里流传已久的说法，传统上依靠 fail2ban 一类工具来应对。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://theconversation.com/ai-cyberattacks-have-quickly-become-the-norm-how-they-work-and-what-can-be-done-about-them-297585">AI cyberattacks have quickly become the norm – how they work ...</a></li>
<li><a href="https://www.crowdstrike.com/en-us/cybersecurity-101/cyberattacks/ai-powered-cyberattacks/">Most Common AI-Powered Cyberattacks | CrowdStrike</a></li>

</ul>
</details>

**社区讨论**: 整体情绪倾向于务实而非愤怒：评论者称赞 Allstate 的透明，同时强调每家大公司都面临同样局面，一位从业者描述了机器人突破企业边缘防火墙并动态利用漏洞的情况。一个值得注意的反驳观点认为，持续性的机器人攻击并非新鲜事——公网服务器几十年来一直被猛烈扫描——因此以 AI 为框架的叙事未必像标题暗示的那样新颖；此外还有更悲观的猜测，认为 AI 将侵蚀开放互联网。

**标签**: `#ai-security`, `#cybersecurity`, `#bot-attacks`, `#enterprise-infrastructure`, `#hackernews`

---

<a id="item-12"></a>
## [谷歌推出面向受审查防御者的 Gemini Titanium 网络安全模型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 7.0/10

谷歌宣布推出 Gemini Titanium，这是一款面向恶意软件分析、漏洞发现等网络防御工作的前沿 Gemini 模型。该模型并非开放获取，而是通过受限且经过审查的方式，提供给特定的网络安全合作伙伴以及大型或关键基础设施组织。 此次发布强化了一种日益明显的模式：网络能力最强的前沿模型会优先提供给预先获批的防御方，这可能使受限访问成为安全领域人工智能的默认做法。这可能重塑安全团队、初创企业和关键基础设施运营方获取先进人工智能工具的方式，并影响谁能获得最强的防御能力。 访问权限仅限于获批的网络安全合作伙伴和关键基础设施客户，谷歌将该模型定位为用于发现、验证并帮助修复复杂软件缺陷。社区讨论还指出，宣传材料中的风险框架有些奇怪，似乎把逆向工程看得比渗透测试更危险。

hackernews · acossta · Dec 16, 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50921547)

**背景**: Gemini Titanium 是谷歌 Gemini 模型家族的一部分，而“前沿”标签表示这是处于人工智能发展最前沿的高能力模型。网络安全模型具有双重用途：帮助防御者分析恶意软件或发现漏洞的能力也可能被攻击者利用，因此厂商越来越多地采用受限访问和客户审查机制。其他主要人工智能实验室也为网络能力推出了类似的基于信任的访问框架，例如 OpenAI 的 Trusted Access for Cyber。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.unite.ai/google-restricts-gemini-titanium-access-to-vetted-cyber-defenders/">Google Restricts Gemini Titanium Access to Vetted Cyber ...</a></li>
<li><a href="https://www.innovaiden.com/insights/gated-cyber-models-vetted-defender-access-becomes-the-norm">Gated Is Now the Default for Cyber Models. The Gap Is Not.</a></li>
<li><a href="https://openai.com/index/trusted-access-for-cyber/">Introducing Trusted Access for Cyber - OpenAI</a></li>

</ul>
</details>

**社区讨论**: 评论者质疑把逆向工程看得比渗透测试更危险的风险框架，认为快速解码恶意软件对防御者至关重要。其他人则担心受限和审查式访问正在成为常态，使小型初创企业和非企业开发者无法获得安全专用模型，并追问究竟谁才算“可信客户”。

**标签**: `#AI/ML`, `#cybersecurity`, `#Google Gemini`, `#model access policy`, `#product announcement`

---

<a id="item-13"></a>
## [字节跳动豆包日活跃用户破亿，推广成本创公司破亿产品新低](https://t.me/zaihuapd/45810) ⭐️ 7.0/10

据 36kr 援引内部人士消息，字节跳动旗下 AI 助手应用豆包的日均活跃用户数（DAU）已突破 1 亿大关。该人士还透露，豆包是字节跳动历史上推广费用最低的破亿 DAU 产品。 日活跃用户突破 1 亿使豆包成为中国规模最大的消费级 AI 应用之一，也标志着 AI 助手正从尝鲜用户走向大众日常使用。其推广费用异常之低，说明增长主要依靠字节跳动既有的流量分发和免费策略，而非大规模付费投放，这为国内同类 AI 助手树立了更高的竞争门槛。 这一 1 亿用户的数据来自匿名内部人士，而非字节跳动的官方披露，报道中也没有给出统计区间或商业化收入拆解。豆包长期以免费基础版为主，同时也在探索付费专业版，并通过火山引擎以极低价格对外提供模型 API。

telegram · zaihuapd · Dec 16, 10:47

**背景**: 豆包是字节跳动于 2023 年 8 月推出的多功能 AI 智能助手应用，基于其自研的豆包大模型构建，支持网页、iOS 和安卓平台，可用手机号、抖音或 Apple ID 登录。在 2024 年火山引擎 Force 原动力大会上，字节跳动曾表示豆包总下载量达到 1 亿次，并公布了每千 Token 0.0008 元的超低模型调用定价。DAU（日均活跃用户数）是互联网行业的标准指标，统计当天打开产品的用户数，相比下载量或月活，它更能反映用户的高频、习惯性使用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zh.wikipedia.org/wiki/豆包_(聊天机器人)">豆包 (聊天机器人) - 维基百科，自由的百科全书</a></li>
<li><a href="https://baike.baidu.com/item/豆包/63344333">豆包（字节跳动开发推出的AI助手）_百度百科全面透视豆包：功能、版本、价格、优势、应用 - 今日头条豆包完整指南：字节跳动AI助手2026年最全使用攻略（合规可用）豆包是什么应用？一文看懂字节跳动这款AI助手的定位、功能与使用场景_...豆包是什么？字节跳动AI助手详细解析：功能、收费、使用人群全知道</a></li>
<li><a href="https://zhuanlan.zhihu.com/p/388432671">日活（DAU）的原理、方法论和应用 - 知乎</a></li>

</ul>
</details>

**标签**: `#AI applications`, `#ByteDance`, `#Doubao`, `#user growth`, `#China tech`

---

<a id="item-14"></a>
## [苹果与美光签署 85 亿美元协议，在美国生产未来调制解调器内存](https://www.macrumors.com/2026/12/16/apple-strikes-us-memory-deal/) ⭐️ 7.0/10

苹果与美光宣布达成 85 亿美元协议，美光将从 2028 年起在弗吉尼亚州马纳萨斯工厂为苹果未来自研的 5G 调制解调器生产 LPDDR5X 内存，生产预计持续至下个十年。这些内存将专门针对苹果自研蜂窝调制解调器进行设计，该工厂也将成为美国首家采用 1-alpha 工艺节点生产 LPDDR5X 的设施。 这笔交易是把先进 DRAM 制造迁回美国的具体一步，同时为苹果逐步替代高通部件的自研调制解调器路线锁定本土供应。它也表明，在半导体供应链与关税压力持续存在的背景下，苹果愿意提前投入数十亿美元来确保美国本土制造的内存产能。 美光将追加至少 10 亿美元扩建该弗吉尼亚工厂，使其在该州的投资总额超过 35 亿美元，项目预计支持逾 3100 个岗位。需要注意，1-alpha 内存要到 2028 年才开始供应，因此苹果当前的调制解调器在此期间仍将依赖现有供应来源。

telegram · zaihuapd · Dec 16, 15:15

**背景**: LPDDR5X 是用于智能手机等移动设备的低功耗 DRAM 标准，而 1-alpha（D1α）是美光第四代 10 纳米级 DRAM 工艺节点，于 2021 年初首次批量出货，其引入时的一大特点是在不依赖极紫外光刻（EUV）的情况下提升密度与能效。苹果自 2025 年初推出 C1 以来一直在自研蜂窝调制解调器，目的是减少其在 5G 连接方面对高通的长期依赖。把自研调制解调器与配套的自研 DRAM 结合，是苹果在调制解调器与内存接口之间优化功耗与性能的一种方式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.micron.com/products/memory/1alpha-dram-technology">Micron 1α (1-alpha) DRAM technology</a></li>
<li><a href="https://applescoop.org/story/apples-c1-modem-explained-what-is-it-why-does-it-matter-and-whats-next">Apple’s C1 modem explained: what is it, why does it matter</a></li>
<li><a href="https://www.macworld.com/article/2618003/apple-iphone-c1-5g-modem-faq.html">Apple’s iPhone C1 5G modem is here: What does it mean and ...</a></li>

</ul>
</details>

**标签**: `#semiconductors`, `#Apple`, `#Micron`, `#supply-chain`, `#LPDDR5X`, `#US-manufacturing`

---

<a id="item-15"></a>
## [美科技巨头游说参议院，推动十年内禁止各州自定 AI 立法](https://t.me/zaihuapd/45818) ⭐️ 7.0/10

亚马逊、谷歌、微软和 Meta 的游说者正在推动美国参议院通过一项为期十年的禁令，禁止各州对人工智能模型进行监管。该提案已作为特朗普总统预算案的一部分在众议院获得通过，参议院预计本周公布其版本，目标是在 7 月 4 日前完成立法。 若该禁令落地，各州在深度伪造、算法偏见、未成年人保护和招聘透明度等方面的立法将在十年内被冻结，而这些正是联邦缺位期间州层面着力推进的领域。AI 治理的决策权也将被集中到华盛顿，业界巨头偏好的单一联邦标准可能进一步固化其市场主导地位。 该条款被挂载在预算协调法案上，因此可以凭借参议院简单多数通过而不受阻挠议事规则限制，但也在共和党内部引发分歧。反对者认为冻结州监管可能造成社会和经济动荡，支持者则表示这能避免 50 个州各自为政形成规则碎片化；目前条文尚未定稿，参议院版本可能调整禁令的期限或适用范围。

telegram · zaihuapd · Dec 16, 15:33

**背景**: 美国的 AI 监管长期处于割裂状态：联邦机构主要发布指引和行政命令，而对模型开发与部署具有约束力的规则大多来自加利福尼亚、科罗拉多等州。此次禁令被挂载到预算协调法案上，这是一种不能在参议院被无限期阻挠、只需简单多数即可通过的快速通道立法工具。科技公司长期主张各州各自立法成本高且标准不一，而消费者权益组织和州议员则警告，如果在没有联邦替代方案的情况下先行排斥州权，重大风险将处于无人监管的空白状态。

**标签**: `#AI regulation`, `#AI policy`, `#tech lobbying`, `#US politics`, `#AI governance`

---