---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> From 36 items, 14 important content pieces were selected

---

1. [存在 26 年的 glibc 漏洞可让本地用户免密获取 root 权限](#item-1) ⭐️ 9.0/10
2. [谷歌披露攻击者利用员工凭证窃取 Gemini 相关代码](#item-2) ⭐️ 9.0/10
3. [ConfusedTCP：默认配置下即可远程触发 Linux 内核内存破坏](#item-3) ⭐️ 9.0/10
4. [匿名 GitHub 仓库声称证明 GL_n 上的 Langlands 互反律与大黎曼猜想](#item-4) ⭐️ 9.0/10
5. [微信 Windows 端 wcprobe.dll 被指执行 113 项设备检查](#item-5) ⭐️ 8.0/10
6. [Telegram 开源 TinyASR：支持 75 种语言的端侧语音识别](#item-6) ⭐️ 8.0/10
7. [380kv.eu 上线欧洲电网实时交互式地图](#item-7) ⭐️ 7.0/10
8. [40C3 演讲：隐私是手段，而非目的](#item-8) ⭐️ 7.0/10
9. [40C3 演讲：用对话式 Flask 应用从零训练 1000 万参数语言模型](#item-9) ⭐️ 7.0/10
10. [EWM：在 Emacs 内运行 Wayland 合成器的 Emacs 窗口管理器](#item-10) ⭐️ 7.0/10
11. [纳德拉坦言：AI 尚未创造实际经济价值](#item-11) ⭐️ 7.0/10
12. [SpaceX 向 FCC 申请部署 605 颗“月链”卫星](#item-12) ⭐️ 7.0/10
13. [美国 NHTSA 将特斯拉门把手调查升级为工程分析，涉及约 370 万辆车](#item-13) ⭐️ 7.0/10
14. [索尼通知 PlayStation 玩家：个人数据或被用于训练 AI 模型](#item-14) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [存在 26 年的 glibc 漏洞可让本地用户免密获取 root 权限](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 9.0/10

安全公司 Wakefield 的研究人员公开了一个存在约 26 年的 glibc 漏洞细节，编号为 CVE-2026-136270，可让大多数 Linux 发行版上的任意本地用户无需密码即可提权至 root。该漏洞影响 glibc 2.2 至 2.44 版本，最早可追溯到 2000 年前后，已于 2026 年 12 月 8 日修复，Ubuntu 和 Debian 均已发布修补后的软件包。 由于 glibc 是几乎所有 Linux 发行版都依赖的核心 C 库，且该漏洞可通过 su 等常规 setuid 程序触发，因此影响范围极广，攻击者只需一个本地普通账户即可利用，无需用户交互或密码。这类漏洞的集中出现也再次引发了关于传统桌面 Linux 技术栈长期安全性的大讨论。 漏洞根源在于 glibc 在以安全执行模式（AT_SECURE）运行的程序中，未能对 OUTPUT_CHARSET 环境变量做净化处理，导致攻击者可以控制 setuid 程序翻译错误消息时所用的字符编码。另一个相关漏洞 CVE-2026-146837（评分 7.0）影响 catopen() 消息目录函数；虽然文章给出了最终拿到 root shell 的终端记录，但利用代码本身并未公开。

hackernews · MrFinch · Dec 29, 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**背景**: glibc（GNU C 库）在 Linux 上实现了标准 C 库函数，其中包括译文消息所需的区域设置与字符集处理，几乎所有发行版都依赖它。像 su 这样的 setuid 程序以提升后的权限运行，因此 glibc 在进程以“安全执行”模式启动时会刻意忽略 LD_PRELOAD 等危险环境变量，以防止的正是此类攻击。本次漏洞说明用黑名单方式管理特权环境变量十分脆弱：只要漏掉一个变量名（约 1999 年加入的 OUTPUT_CHARSET），就足以重新打开提权通道。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">A 26-year-old glibc bug gives you root without a password</a></li>
<li><a href="https://www.uptycs.com/resources/threat-bulletins/20261210/cve-2026-136270-glibc-privilege-escalation-via-unsanitized-output-charset-variable">CVE-2026-136270: glibc Privilege Escalation via Unsanitized ...</a></li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>

</ul>
</details>

**社区讨论**: 评论区主要聚焦 glibc 字符串处理中的一系列反模式：黑名单漏掉了 OUTPUT_CHARSET、字符集“名称”本身支持可编程的替换规则、未知选项被静默忽略、以及用 NUL 分隔的打包列表——有人指出 UTF-7 编码会把 NUL 变成 “+AA”，从而改变计算出的长度。也有人认为这一发现印证了 GrapheneOS 对桌面 Linux 技术栈的批评，并预测 AI 辅助审计将迫使 glibc、GCC、LLVM 和浏览器等代码库被重写；同时有读者抱怨文章没有附上实际的利用脚本，难以自行验证。

**标签**: `#glibc`, `#security`, `#local-privilege-escalation`, `#linux`, `#vulnerability-research`

---

<a id="item-2"></a>
## [谷歌披露攻击者利用员工凭证窃取 Gemini 相关代码](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 9.0/10

谷歌披露了一起针对测试环境的未授权数据外泄事件：攻击者利用一名员工的凭证，据称在圣诞假期期间获取了与两款广泛可用的 Gemini 模型相关的代码副本。谷歌表示，目前没有迹象表明用户数据受到影响，也没有证据显示攻击者访问了其他模型。 专有模型代码与推理服务代码是前沿 AI 实验室最核心的资产之一，而内部测试环境被凭证攻破，让人质疑 AI 公司在零信任（Zero Trust）管控与隔离措施上是否真的做到位。此事件也加剧了业界关于前沿实验室与开放权重模型开发者之间安全差距的讨论，以及公众应当对 AI 企业信息披露抱有何种期待。 该博客称被窃取的是“与两款广泛可用的 AI 模型版本相关的代码”，而非模型权重本身，这一措辞被许多读者认为含糊不清，并猜测被拿走的可能是推理或服务端代码。值得注意的是，入侵入口是测试环境而非生产环境，而且尽管没有报告用户数据泄露，谷歌仍主动公开了此事。

hackernews · acossta · Dec 29, 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**背景**: 数据外泄（data exfiltration）指攻击者未经授权、往往是隐蔽地将数据从系统中转移出去的行为。测试与 QA 环境是云安全中公认的薄弱环节：它们常常权限过大、监控力度远低于生产环境，并被当作“影子”基础设施对待，这正是许多入侵事件从测试环境开始的原因。零信任（Zero Trust）是一种安全模型，它不因网络位置而给予任何隐含信任，要求对每个身份和请求持续验证；沙箱（sandbox）则通过隔离运行环境，防止一处环境被攻破就波及全局。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Data_Exfiltration">Data exfiltration - Wikipedia</a></li>
<li><a href="https://blog.qualys.com/qualys-insights/2026/05/06/before-the-breach-there-was-a-test-environment-qa-cloud-security">Before the Breach: Why Test Environments Are a Major Cloud ...</a></li>
<li><a href="https://www.sentinelone.com/cybersecurity-101/endpoint-security/what-is-sandboxing/">What Is Sandboxing in Cybersecurity? Detecting Threats</a></li>

</ul>
</details>

**社区讨论**: Hacker News 讨论区的评论者对谷歌这样安全记录良好的公司竟会被员工凭证攻破表示惊讶，并将其视为对零信任假设的一次检验。不少人认为该博文难以解读，指出从“窃取代码”到“未访问其他模型”的表述跳跃，并猜测真正的目标是推理引擎。也有人质疑谷歌为何在无用户影响的情况下主动公开此事，并借此讨论前沿实验室“抽梯子”的做法与涉嫌提取前沿模型权重的开放权重实验室之间的对立。

**标签**: `#security`, `#AI`, `#Google`, `#Gemini`, `#data-breach`

---

<a id="item-3"></a>
## [ConfusedTCP：默认配置下即可远程触发 Linux 内核内存破坏](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 9.0/10

新披露的 Linux 内核漏洞 ConfusedTCP（CVE-2026-157840）允许远程攻击者在无需任何认证的情况下，对运行默认配置的系统造成内核内存破坏。相关细节及研究者的分析文章和临时缓解方案已发布在 oss-security 邮件列表中。 一个在默认配置下即可被远程触发的内存破坏漏洞，几乎影响到所有联网的 Linux 部署，因此各发行版必须尽快回移补丁推送内核更新，运维人员也需要临时缓解手段。该事件凸显出网络协议栈中单个缺陷即可造成近乎普遍的爆炸半径，这也是其获得异常高严重性评分的原因。 邮件列表中提出的临时缓解方案使用 iptables 的 u32 匹配规则丢弃 ICMP 目的不可达报文，但由于其中一部分内容被识别成了电子邮件地址，归档里的命令已被破坏，读者需要使用修正后的版本。需要注意的是，受影响范围并非真的“全部” —— 有评论者指出 7.4 版本被明确列为不受影响，而技术细节分析文章位于 agus.red/ConfusedTCP。

hackernews · agusnicco · Dec 29, 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**背景**: ConfusedTCP 位于 Linux 的 TCP/IP 协议栈中：防护建议里的 iptables 规则会过滤掉 ICMP 目的不可达报文，且这些报文中携带的原始数据包是发往本地回环地址的 TCP 段，这暗示缺陷出在内核如何将收到的 ICMP 差错报文与已有 TCP 套接字及其状态进行关联的环节。这类无需认证、可远程触发的网络协议栈内存破坏漏洞相对少见，通常按协同披露流程处理，即报告者会等到修复进入上游内核及各发行版分支后才公开细节。近期其他备受关注的高危远程漏洞也让 Linux 内核 TCP 协议栈受到更严格的审视，而在内核软件包重新构建并推送期间，使用 iptables 临时绕过是常见的应急做法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://coreupdate.com/en/cybersecurity/cve-2026-157840-confusedtcp/">CVE-2026-157840 (ConfusedTCP): Real-World Risks and Patches</a></li>
<li><a href="https://securityonline.info/confusedtcp-cve-2026-157840-linux/">ConfusedTCP (CVE-2026-157840): Linux Remote Crash Explained</a></li>
<li><a href="https://arabhardware.net/en/news/confusedtcp-linux-kernel-flaw">ConfusedTCP Linux flaw can crash servers | ArabHardware</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍怀疑规模庞大的代码库是否真能被彻底加固，并描述了这样一种循环：每次打补丁都会留下新的缺口，而修复该缺口所需的补丁反而更大。有人提到 OpenBSD 主动移除 IPv6 套接字使用 IPv4 的能力，认为这种设计取舍值得借鉴；也有人质疑为何漏洞总是在内核发布补丁之后才被披露；此外还有评论纠正了归档中被破坏的 iptables 命令，并指出所谓“影响所有版本”的说法夸大了范围，因为 7.4 并不受影响。

**标签**: `#linux-kernel`, `#security-vulnerability`, `#networking`, `#tcp-ip`, `#exploitation`

---

<a id="item-4"></a>
## [匿名 GitHub 仓库声称证明 GL_n 上的 Langlands 互反律与大黎曼猜想](https://github.com/constantterm/gln) ⭐️ 9.0/10

2026 年 12 月 29 日，一名匿名用户在 GitHub 上发布了仓库 github.com/constantterm/gln，其中声称证明了数域上一般线性群 GL_n 的 Langlands 互反律以及大黎曼猜想，并附带一份据称正由 Andrew Sutherland 验证的 Lean 形式化证明。该帖子在 Hacker News 上引发 306 分、209 条评论的热议，评论者通过将仓库内容与此前一份涂黑版发布进行比对，推断作者可能是 Alpoge 及其合作者。 如果该证明成立，它将一次性解决数学中若干最难的公开问题，包括 Langlands 互反律、数域上椭圆曲线的模性、Fontaine–Mazur 猜想、广义 Ramanujan 猜想以及权重-单项式（weight-monodromy）猜想。它同时也将成为基于 Lean 的形式化验证的一个里程碑案例，并且正如评论者所言，它还将检验自动化或 AI 辅助数学如何改变“提出问题”与“解决问题”之间的不对称格局。 该工作尚未经过验证，作者在形式上仍是匿名的，不过评论者通过比对仓库与此前涂黑版发布完全一致的 100 列换行格式，判断其很可能出自 Alpoge 及其合作者。评论者还提醒，目前尚不清楚所声称的 Fontaine–Mazur 结果是完整猜想还是某个特例，而随附的 Lean 形式化证明也仍在审查之中。

hackernews · eab- · Dec 29, 11:58 · [社区讨论](https://news.ycombinator.com/item?id=51102377)

**背景**: Langlands 纲领是由 Robert Langlands 命名的一整套猜想体系，它通过把 Galois 表示与自守形式联系起来，将数论与表示论联结在一起，而数域上 GL_n 的互反律正是其核心命题之一。大黎曼猜想把经典的黎曼猜想——即黎曼 ζ 函数的非平凡零点都位于临界线 Re(s) = 1/2 上——推广到所有自守 L 函数。Lean 是一种交互式定理证明器，可以由计算机机械地检查证明，因此对于这样一份匿名数学发布而言，附带形式化证明使该声明异常便于检验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Langlands_program">Langlands program - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Grand_Riemann_hypothesis">Grand Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Riemann_hypothesis">Riemann hypothesis - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 讨论整体充满兴趣但保持谨慎：评论者依据 100 列换行的“格式指纹”公开推测作者是 Alpoge 或其合作者，还有人逐一列出若证明通过审查将一并解决的 ProofAtlas 前 100 大数学难题（Langlands 互反律、椭圆曲线模性、Fontaine–Mazur、广义 Ramanujan、权重-单项式等）。更有评论者提出了更深层的结构性观点：如果形式化的问题如今通常能在一周内得到解答，那么建立在“提出问题”与“解决问题”巨大不对称之上的整套学术机制就需要重新思考。

**标签**: `#mathematics`, `#Langlands program`, `#Riemann Hypothesis`, `#number theory`, `#proof verification`

---

<a id="item-5"></a>
## [微信 Windows 端 wcprobe.dll 被指执行 113 项设备检查](https://x.com/sanyueqi879/status/2137759185391739310) ⭐️ 8.0/10

有 X 平台用户披露，微信 Windows 端内嵌的设备检查模块 wcprobe.dll 被指在多项交互与后台节点生成采集记录，涉及 113 项检查维度。披露内容显示，采集范围覆盖本机进程及部分命令行参数、Wi-Fi 与邻居表等网络信息、跨进程 TCP 连接记录、硬件序列号与外设信息、键鼠输入特征及空闲时长，以及远程桌面、远控软件、界面自动化和虚拟机、调试器、内存完整性校验。 若披露属实，如此广度的环境采集涉及数亿用户客户端的隐私边界与合规性（如个人信息保护相关法规），可能引发安全研究者与监管部门的双重关注。同时，这类广覆盖的环境指纹采集通常与风控、反作弊和机器人检测相关，对客户端加固与反调试设计也有参考价值。 触发场景据称包括登录、加好友、发朋友圈、拆红包前及发消息、截图、折叠聊天等操作，另有空闲与定时完整检查机制。该披露来自社交平台转述，尚无官方确认或独立核验，也未说明所采集的记录是仅在本地留存还是会上传至服务器。

telegram · zaihuapd · Dec 29, 09:06

**背景**: 设备指纹通常结合硬件标识、网络信息和行为特征来构建稳定的机器身份，用于风控、反欺诈或反作弊。Wi-Fi 邻居表会列出周边接入点的 BSSID（本质上是无线 AP 的 MAC 地址），这类信息可作为定位指纹，因而被视为敏感数据，基于 BSSID 的地理定位已是成熟技术。而反调试与虚拟机检测则是对抗逆向工程和自动化的常见手段，也正是闭源客户端隐私审计难以开展的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nodeseek.com/post-1166038-1">微信 Windows 端 wcprobe.dll 被指含 113 项设备检查，多场景触发</a></li>
<li><a href="https://www.goodresourcehub.com/zh-tw/article/wechat-windows-device-checks-11627">微信 Windows 版裝置檢查爭議：傳涉及 113 項檢查</a></li>
<li><a href="https://wenku.baidu.com/view/69ffba3d06768e9951e79b89680203d8cf2f6a10.html">BSSID定位技术全解析：室内定位如何靠Wi-Fi MAC地址实现？</a></li>

</ul>
</details>

**标签**: `#微信`, `#隐私合规`, `#客户端安全`, `#设备指纹`, `#反调试`

---

<a id="item-6"></a>
## [Telegram 开源 TinyASR：支持 75 种语言的端侧语音识别](https://github.com/dkaraush/tinyasr) ⭐️ 8.0/10

Telegram 已在 GitHub 和 Hugging Face 上发布开源语音识别库 TinyASR，内含覆盖 75 种语言的 INT4 量化 Zipformer 模型，单个模型体积仅约 30–38 MiB。Telegram 创始人 Pavel Durov 表示，这些模型可在手机、电脑以及浏览器（WebAssembly）中运行，任何人都可以免费用于自己的项目。 一家主流消息平台以宽松许可开源多语言端侧语音识别库，降低了开发者构建隐私友好型语音交互的门槛，无需将音频上传到云端；单个模型仅 30–38 MiB，使其不仅适用于服务器部署，也适合手机应用和浏览器端工具。这可能加速离线转写与语音输入在即时通讯和边缘 AI 场景中的普及。 这些模型基于 Zipformer 编码器架构，并量化为 4 位整数（INT4）以压缩体积，通常以少量精度损失换取显著的内存与带宽节省。但“TinyASR 在 Hugging Face 全类别排名第一”以及“75 种语言中最好的端侧语音转文字模型”等说法由 Durov 本人给出，缺少独立基准测试验证，本次内容中也没有社区讨论可供佐证。

telegram · zaihuapd · Dec 29, 16:11

**背景**: Zipformer 是一种语音识别编码器，作为流行的 Conformer 的演进版本发表于 ICLR 2024 论文，采用类 U-Net 的多帧率结构，让中间层在更低帧率下运行，从而实现更快、更省内存的推理。INT4 量化将模型权重以 4 位整数而非 32 位浮点数存储，在精度略有下降的前提下大幅缩小模型体积，是把 AI 模型塞进手机的常用手段。WebAssembly 则让这类模型可以直接在浏览器中本地运行，音频数据无需离开用户设备。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2310.11230">[2310.11230] Zipformer: A faster and better encoder for ...Zipformer: A faster and better encoder for automatic speech ...People also ask Yahoo ScoutZipformer, explained · Quran LabVideosStructure Reorganization of Zipformer for Automatic Speech ...Zipformer Architecture | k2-fsa/icefall | DeepWikiZipformer Architecture and Implementation | amd/LIRA | DeepWikiZipformer - Qualcomm AI Hub</a></li>
<li><a href="https://keras.io/guides/int4_quantization_in_keras/">INT4 Quantization in Keras</a></li>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/tinyasr: Lightweight speech recognition ...</a></li>
<li><a href="https://dkaraush.github.io/tinyasr/web/">tinyasr on device</a></li>

</ul>
</details>

**标签**: `#speech-recognition`, `#open-source-models`, `#on-device-ai`, `#quantization`, `#multilingual-asr`

---

<a id="item-7"></a>
## [380kv.eu 上线欧洲电网实时交互式地图](https://380kv.eu/) ⭐️ 7.0/10

380kv.eu 推出一个实时交互式可视化工具，展示欧洲电力系统中各国的实时发电结构、跨境互联线路潮流以及批发价格。该网站在 Hacker News 上获得 627 个赞和 253 条评论，引发广泛讨论。 它把分散在各国输电系统运营商和市场的数据整合成公开可读的统一视图，让任何人都能看到欧洲电网在物理层面互联的程度，以及电力和价格如何跨境流动。这种透明度对能源分析师、记者、交易员以及关注能源转型的普通公众都很有价值。 地图展现出各国能源结构的鲜明差异——法国约 65% 为核电，德国约 65% 为风电，挪威约 68% 为水电，意大利约 70% 为天然气——并显示价格差：法国以约 30.5 欧元/兆瓦时向瑞士送电，而瑞士以约 65.7 欧元/兆瓦时向意大利送电。评论者指出，该网站目前尚未细分进口电力的发电来源构成。

hackernews · plurby · Dec 29, 16:56 · [社区讨论](https://news.ycombinator.com/item?id=51106419)

**背景**: 欧洲电力系统依靠跨境互联线路运行——这些高压连接让各国电网能够与邻国进行电力交易，其中许多线路为 380 千伏，这也是该网站名称的由来。欧洲批发市场通常通过日前交易按小时出价，采用“边际成本排序”（merit order）模型定价，即满足需求所需的最后一台最贵机组决定价格，因此一国廉价电力可以有利可图地流向电价更高的邻国。类似的实时追踪工具（例如 Electricity Maps）汇总输电系统运营商和市场运营商的数据，近实时地展示发电结构、潮流和价格。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.gridx.ai/knowledge/wholesale-energy-markets-explained">Everything you need to know about wholesale energy markets ...</a></li>
<li><a href="https://www.eurelectric.org/in-detail/electricity_prices_explained/">How are EU electricity prices formed and why have they soared?Electricity Price Breakdown in Europe and the Merit OrderEuropean Wholesale Electricity Price Data - EmberWholesale Electricity Prices in Europe - euenergyprices.euElectricity prices - Energy - European Commission</a></li>
<li><a href="https://en.wikipedia.org/wiki/Electricity_generation">Electricity generation - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者对各国能源结构的巨大差异印象深刻，也对明摆着的套利机会议论纷纷——有人总结称瑞士以约 30 欧元/兆瓦时买入法国电力、再以约 66 欧元/兆瓦时转售给意大利，是一门相当不错的生意。讨论还延伸到政策层面：有评论者认为核电是法国历史上最安全、对气候和生物多样性最有利的能源，并同时批评绿党对核电的阻碍和法国右派对可再生能源的阻挠；也有人推荐 Electricity Maps 作为同类替代工具。

**标签**: `#energy`, `#data-visualization`, `#electricity-grid`, `#open-data`, `#europe`

---

<a id="item-8"></a>
## [40C3 演讲：隐私是手段，而非目的](https://media.ccc.de/v/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal) ⭐️ 7.0/10

在第 40 届混沌通信大会（40C3）上，一场题为《我们忘了隐私是手段而非目的》的演讲指出，隐私工程社区已经把隐私增强技术（PETs）与隐私本身混为一谈。演讲者主张把隐私视为服务于更宏大目标（如个人自主权、防范恶意使用）的工具，而不是终极目的本身。 这一框架挑战了隐私工程师、密码学家和倡导者衡量成功的方式，暗示开发出更好的隐私增强技术并不等同于真正实现了隐私。此番讨论恰逢网络实名身份要求趋严、限制 VPN 的提案不断出现、各类设备与应用普遍记录用户行为的背景之下，从业者必须决定究竟是优化工具，还是直接投入政治层面的抗争。 这场演讲属于概念性论证而非技术发布——没有推出任何新工具或新协议，多位评论者指出这正是其贡献的局限所在。视频托管于 media.ccc.de，有评论者贴出了大会用户内容服务器上的幻灯片链接；该条目在 Hacker News 上获得 174 分、88 条评论，综合评分为 7.0/10。

hackernews · layer8 · Dec 29, 19:14 · [社区讨论](https://news.ycombinator.com/item?id=51108394)

**背景**: 混沌通信大会是由混沌计算机俱乐部（Chaos Computer Club）每年年底举办、为期四天的黑客大会，自 1984 年起持续举行，与 DEF CON 并列为同类活动中规模最大者之一，议程涵盖安全、密码学、隐私与网络言论自由。隐私增强技术（PETs）指的是加密、Tor 这类匿名网络以及匿名凭证等工具，它们的作用是限制数据被暴露或被关联的程度。演讲的前提是：社区已经在不知不觉中从追求隐私结果转向构建和捍卫 PETs，以至于实践中两者不再被区分。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Chaos_Communication_Congress">Chaos Communication Congress</a></li>
<li><a href="https://events.ccc.de/congress/2026/infos/startpage.html">40th Chaos Communication Congress</a></li>

</ul>
</details>

**社区讨论**: 评论者大体认同其底层批评，但对措辞提出了异议：有人指出演讲把隐私增强技术与隐私混为一谈，正确的表述应是 PETs 不等于隐私，而隐私依然是目标；也有人把隐私与反对大科技公司的行动主义区分开来，认为从技术角度看 PETs 确实解决了它们所针对的特定问题。最主要的实际层面反驳集中在紧迫性上——在实名身份要求、VPN 禁令与无处不在的记录行为不断扩散之际，有评论者反问道：当普通人获得隐私的可能性正在被摧毁时，谁还在乎隐私是手段还是目的。

**标签**: `#privacy`, `#surveillance`, `#privacy-enhancing-technologies`, `#cryptography`, `#security-conference`

---

<a id="item-9"></a>
## [40C3 演讲：用对话式 Flask 应用从零训练 1000 万参数语言模型](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch) ⭐️ 7.0/10

在第四十届混沌通信大会（40C3）上，Aurelie Herbelot 进行了 38 分钟的演讲，介绍了其团队开发的 Flask 应用：任何人都可以通过与模型对话的方式来训练一个 1000 万参数的语言模型。他们用这个工具（或此前的类似工具）在约 30 万个词上训练出一个名为“Botchen”的聊天机器人，并引导其角色设定为对小动物和环保议题感兴趣。 该项目被定位为一项艺术与研究工作，旨在推动大语言模型训练的民主化，说明构建模型并非资金雄厚、拥有 GPU 集群的实验室的专利。它同时有意暴露微型模型的缺陷，因而成为探究小型语言模型能够表达什么、无法表达什么的实用探针。 该模型规模极小，仅约 1000 万参数，训练语料也只有约 3×10^5 个词；训练过程被设计为人机在环的对话，而非传统的批处理流水线。演讲中有一页幻灯片列出了模型所遗漏的语言现象，包括否定、量化、泛指性、可能世界、内涵、情态、溯因推理以及个人语体等；演讲视频长 38 分钟，托管于 media.ccc.de，与会者还提问这种训练能否在 8GB 显存内完成。

hackernews · freelaptops · Dec 29, 16:30 · [社区讨论](https://news.ycombinator.com/item?id=51106023)

**背景**: 现代大型语言模型通常包含数十亿参数、在数万亿词元上训练，因此一个 1000 万参数、仅用 30 万词训练的模型要小好几个数量级——在精神上更接近早期的神经语言模型，而非今天的对话系统。此语境下的“民主化”指的是让个人和小团队无需庞大算力预算也能训练模型，这一主题近年来与“小型语言模型已足够胜任且更经济”的相关研究一同升温。40C3 演讲发生在混沌通信大会上，这是由混沌计算机俱乐部主办的年度黑客与技术会议，以批判性和实验性的技术工作著称。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://saltmarch.com/insight/the-rise-of-small-large-language-models-democratizing-ai">The Rise of “Small” Large Language Models: Democratizing AI</a></li>
<li><a href="https://arxiv.org/pdf/2409.06857v4">What is the Role of Small Models in the LLM Era: A Survey</a></li>
<li><a href="https://arxiv.org/pdf/2506.02153">Small Language Models are the Future of Agentic AI - arXiv.org</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论褒贬不一：一位评论者给出了实用的“太长不看”摘要，另一位则指出关于“语言遗漏”的那页幻灯片，并希望演讲能深入探讨这些缺失（否定、情态、泛指性、可能世界等）定义得有多清晰、又由什么造成。还有人提出了实际性问题，例如这种训练能否装进 8GB 显存，以及至少有一条嘲讽式评论称需要得到 OpenAI 或 Anthropic 的许可。

**标签**: `#language models`, `#small-scale LLM training`, `#LLM democratization`, `#linguistics/capabilities`, `#conference talk`

---

<a id="item-10"></a>
## [EWM：在 Emacs 内运行 Wayland 合成器的 Emacs 窗口管理器](https://codeberg.org/ezemtsov/ewm) ⭐️ 7.0/10

EWM（Emacs Wayland Manager）作为一个 Wayland 合成器与桌面环境亮相，它以动态模块的形式运行在用户的 Emacs 会话内部：合成器核心基于 Smithay 用 Rust 编写，而桌面管理则由 Emacs Lisp 驱动。图形应用会以普通 Emacs 缓冲区（buffer）的形式呈现，因此可以用与 Emacs 其余配置相同的命令、按键绑定和工作流来管理。 它实现了 Emacs 社区长期讨论的一个愿望——一个完全可以用 Elisp 配置的 Wayland 合成器，并为 Emacs 用户提供了摆脱仅支持 X11 的窗口管理器的路径。其受众较窄（Linux 桌面上的 Emacs 用户），但对这一细分群体而言，它把窗口管理器变成了另一份可以直接编辑的配置。 由于合成器的实际工作由 Rust/Smithay 承担而非纯 Elisp，该项目与其说是用 Lisp 编写的显示服务器，不如说是一个通过动态模块暴露给 Emacs 的 Rust 合成器。项目仓库中的一则免责声明提到，从零编写 Wayland 合成器是极其庞大的工作量，最初的引导实现是借助 Claude 完成的，并且需要逆向分析 niri 的代码库来提取相关部分——对评估其成熟度的用户来说值得留意。

hackernews · long____cat · Dec 29, 05:16 · [社区讨论](https://news.ycombinator.com/item?id=51099258)

**背景**: Wayland 是一套取代 X Window System 的窗口系统协议与 C 库；Wayland 合成器既是显示服务器，又承担合成型窗口管理器的职责，并通过 EGL 自行渲染界面。Emacs 用户过去常用 EXWM 来管理桌面——这个 Emacs 包把 Emacs 变成 X11 窗口管理器，使 X 客户端成为 Emacs 缓冲区，但这种做法依赖 X11。EWM 把同样的“一切皆缓冲区”思路搬到了 Wayland 上，而 2022 年 12 月 Hacker News 上题为“Emacs 应该成为 Wayland 合成器”的讨论，被普遍视为它所实现的这一梦想的起点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://codeberg.org/ezemtsov/ewm">ezemtsov/ewm: ewm - Emacs Wayland Manager - Codeberg.org</a></li>
<li><a href="https://github.com/ezemtsov/ewm">GitHub - ezemtsov/ewm: ewm mirror · GitHub</a></li>
<li><a href="https://en.wikipedia.org/wiki/Wayland_(protocol)">Wayland (protocol) - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 社区情绪相当热烈：评论者称其为“一件艺术品”和“真正的游戏规则改变者”，有人表示用 Elisp 随意修改的完全定制桌面与 AI 智能体搭配起来效率极高。质疑主要针对平台而非项目本身——有人表示自己实在太讨厌 Wayland，所以仍坚持使用 X11——另有人希望出现 macOS 上的类似方案。

**标签**: `#emacs`, `#wayland`, `#window-manager`, `#linux`, `#elisp`

---

<a id="item-11"></a>
## [纳德拉坦言：AI 尚未创造实际经济价值](https://t.me/zaihuapd/46077) ⭐️ 7.0/10

2025 年 2 月，微软 CEO 萨提亚·纳德拉在播客节目中表示，尽管微软已向 OpenAI 投入巨资，AI 目前仍未带来可观的实际经济增长；他呼吁业界关注可衡量的生产力提升，而非沉迷于 AGI 等概念炒作。他还提出，只有当 AI 推动全球经济年增速达到约 10%——类似工业革命级别的跃升——才算真正实现突破。 这番表态之所以值得关注，是因为它出自与 OpenAI 绑定最深、投入最多的公司掌门人之口，为那些质疑 AI 巨额资本开支能否转化为宏观回报的怀疑论者增添了分量。在 AI 基础设施投资全球狂飙的背景下，顶级业内人士的此类言论可能影响投资者预期以及企业的 AI 落地策略。 纳德拉指出，当前 AI 系统仍需大量人工监督，并存在“幻觉”等技术短板，因而尚难以从根本上驱动经济。他还表示，“工业革命”式突破的衡量标准是 AI 将全球年增速推高至约 10%，远高于历史上通常的增长水平。

telegram · zaihuapd · Dec 29, 13:24

**背景**: 大语言模型会产生“幻觉”，即生成语法流畅、看似合理却缺乏事实依据的内容；研究者认为其成因包括训练数据的压缩以及数据不一致、过时或不可靠，即便最先进的系统也未能彻底解决这一问题。微软已向 OpenAI 投入数百亿美元，并以空前速度建设数据中心，因此纳德拉对短期经济回报的怀疑对整个 AI 投资讨论而言是重要信号。“工业革命”的类比，则指一种历史性观点：真正具有变革性的技术应当体现为总体生产力和经济增速的可测量跃升。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zhuanlan.zhihu.com/p/662550362">大模型的幻觉 (Hallucination) 因何而来？如何解决幻觉问题？迈向可信AI：LLM幻觉的分析与优化 - 腾讯网全网最详细解读 OpenAI 最新论文：为什么大模型会存在“幻觉”？为什么大模型会产生幻觉？OpenAI最新研究终于搞清楚了大模型幻觉现象深度解析：成因、影响与系统化解决方案-百度开发者中心</a></li>
<li><a href="https://news.qq.com/rain/a/20250814A065NG00">迈向可信AI：LLM幻觉的分析与优化 - 腾讯网</a></li>

</ul>
</details>

**标签**: `#AI`, `#economics`, `#Microsoft`, `#Satya Nadella`, `#AGI`

---

<a id="item-12"></a>
## [SpaceX 向 FCC 申请部署 605 颗“月链”卫星](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 7.0/10

SpaceX 已向美国联邦通信委员会（FCC）提交“Lunarlink”（月链）申请，计划部署 605 颗卫星：其中 288 颗位于环月轨道以覆盖月面，317 颗位于地月空间为星舰等航天器提供通信中继。环月部分设置最多 10 个轨道层，高度介于 300 至 1800 公里，并将在 300 公里以下增设高分辨率月面成像专用层。 若获批，该系统将为 SpaceX 提供覆盖月球与地月空间的自主通信、导航和遥操作基础设施；这一角色过去主要由 NASA 等政府机构通过自有中继资产承担，如今正向商业公司开放。这也表明商业月球基础设施建设正从单次任务转向长期、持续在线的网络化服务。 单颗卫星约重 2500 公斤，设计寿命 5 年，将由星舰发射部署，并主要通过光学星间链路回传数据、接入星链网络。相控阵天线拟用于支持月球车遥控、月面导航以及载人航天器的数据传输；不过该文件目前仅为申请，仍需获得 FCC 批准。

telegram · zaihuapd · Dec 29, 16:39

**背景**: 地月空间指地球与月球之间的区域，在该区域运行的航天器传统上依赖 NASA 的深空网和专用中继卫星进行测控、遥测与指令传输。随着“阿尔忒弥斯”时代的月球活动预期增长，NASA 一直在构建更完整的月球通信与导航架构，其中包括商业化的定位、导航与授时（PNT）服务。像 Lunarlink 计划采用的光学星间链路，可以让卫星彼此之间传输数据，而不必把所有通信都经由地球地面站中转。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://interestingengineering.com/space/spacex-lunarlink-satellite-network-moon-fcc-approval">SpaceX seeks FCC approval for 605-satellite Lunarlink network ...</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-29/spacex-asks-to-launch-satellite-network-for-moon-communications">SpaceX Seeks FCC Approval for Lunarlink Satellite Network ...</a></li>
<li><a href="https://www.nasa.gov/wp-content/uploads/2024/01/lunar-communications-and-navigation-architecture.pdf?emrc=6b33f76c222fa">NASA’s Lunar Communications and Navigation Architecture</a></li>

</ul>
</details>

**标签**: `#spacex`, `#satellite-communications`, `#lunar-infrastructure`, `#fcc-filing`, `#space-systems`

---

<a id="item-13"></a>
## [美国 NHTSA 将特斯拉门把手调查升级为工程分析，涉及约 370 万辆车](https://static.nhtsa.gov/odi/inv/2026/INOA-EA26008-95646.pdf) ⭐️ 7.0/10

美国国家公路交通安全管理局（NHTSA）于 12 月 28 日启动工程分析（编号 INOA-EA26008），将 2025 年 9 月针对特斯拉电子门把手的初步评估扩大至约 370 万辆车辆，涵盖 Model S、Model X、Model 3、Model Y 和 Cybertruck。该机构表示已收到 34 起电子门把手失效投诉，其中 29 起称乘员被困车内，另有 1 起报告受伤。 在 NHTSA 的缺陷调查流程中，从初步评估升级为工程分析通常是发出召回要求前的正式一步，因此特斯拉可能面临波及旗下多款主力车型、覆盖数百万辆车的整改。该案也让业界关注依赖 12V 电源的电子式车门解锁设计，监管机构可能对电子门锁架构进行更广泛的审视。 NHTSA 将问题归因于高压系统断电后车门把手和门锁仅由 12V 电池供电，电池耗尽时必须借助外接跨接启动电源才能开门。车内虽然配有机械释放杆，但该机构指出找不到或不会使用该装置的人仍有被困风险；NHTSA 表示工程分析阶段的目标完成期限为 18 个月。

telegram · zaihuapd · Dec 30, 00:05

**背景**: NHTSA 的正式缺陷调查通常分阶段推进：先进行初步评估，再升级为工程分析，部分案件还会进入召回查询阶段；工程分析是更深入、更依赖数据的阶段，往往以要求召回而告终。特斯拉车辆的车门采用电动门锁而非纯机械把手，而 12V 电池是低压电源，负责在高压电池包断开后（例如发生碰撞或断开电池隔离器时）继续为包括车门控制在内的电子系统供电。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://vehicleverdict.app/blog/nhtsa-investigations-explained-pe-ea-rq">NHTSA Investigations Explained: PE, EA, and RQ Stages</a></li>
<li><a href="https://www.nhtsa.gov/resources-investigations-recalls">Resources Related to Investigations and Recalls - NHTSA</a></li>

</ul>
</details>

**标签**: `#Tesla`, `#NHTSA`, `#vehicle safety`, `#recall/investigation`, `#automotive engineering`

---

<a id="item-14"></a>
## [索尼通知 PlayStation 玩家：个人数据或被用于训练 AI 模型](https://therecord.media/playstation-privacy-policy-ai) ⭐️ 7.0/10

索尼已向 PlayStation 用户发送邮件，通知其隐私政策更新：个人数据可能被用于开发和训练人工智能及机器学习模型。该政策修订于 9 月 29 日生效，但直到圣诞节之后才通过邮件告知用户，且新政策没有提供拒绝将数据用于模型训练的选项。 这是一个备受关注的案例：大型消费级平台在缺乏明确同意的情况下悄然扩大 AI 训练数据的权利，可能引发数据保护监管机构的审视，并促使其他平台澄清自身的 AI 数据做法。数以百万计的 PlayStation 账户持有人将受到影响，而缺少退出选项也让整个游戏与消费科技行业面临透明度与知情同意方面的质疑。 用户仍可限制数据收集范围、关闭个性化广告与购买推荐，并关闭用于聊天转录（Chat Transcription）功能的语音数据收集，但没有任何开关可以阻止数据被用于 AI/ML 训练。索尼称此次调整使政策“更一致、更易理解”，但并未说明具体哪些类别的数据会被用于训练，也未确认训练是否已经实际开始。

telegram · zaihuapd · Dec 30, 01:24

**背景**: PlayStation 账户中存储着大量个人数据，包括个人资料、购买与游玩记录、聊天与语音数据以及设备遥测信息，这些均由索尼互动娱乐的隐私政策管辖。AI 与机器学习模型通常需要海量此类真实数据来训练，因此平台越来越多地把训练相关的权利写入服务条款。多个司法辖区的隐私监管机构要求对个人数据的新用途取得知情同意，或至少提供明确的退出选项，因此未及时通知的追溯式政策更新往往会引发关注。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ithome.com/1/048/017.htm">索尼 PlayStation 更新隐私政策：可使用玩家个人信息训练 AI，未提供...</a></li>
<li><a href="https://news.qq.com/rain/a/20261228A06AI100">索尼更新《PlayStation隐私政策》：允许使用玩家个人数据训练AI</a></li>
<li><a href="https://www.playstation.com/zh-hans-hk/support/account/privacy-settings/">如何在PlayStation上管理隐私设定</a></li>

</ul>
</details>

**标签**: `#AI training data`, `#consumer privacy`, `#Sony PlayStation`, `#privacy policy`, `#data governance`

---