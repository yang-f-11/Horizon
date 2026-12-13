---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> From 23 items, 9 important content pieces were selected

---

1. [OpenAI 发布 abc 猜想的 Lean 形式化证明，并宣称证明扩展黎曼猜想](#item-1) ⭐️ 10.0/10
2. [一块 GPU、不到 100 美元，就在阿尔茨海默病论文中发现重复使用图像](#item-2) ⭐️ 8.0/10
3. [联发科 Wi-Fi AP 驱动漏洞可绕过 WPA2/WPA3 认证并恢复 SAE 密钥](#item-3) ⭐️ 8.0/10
4. [Home Assistant 2026.12.2 修复 orjson 严重漏洞](#item-4) ⭐️ 8.0/10
5. [Memory safe C and C++, checked at compile time](#item-5) ⭐️ 7.0/10
6. [Hacker News 围绕 MIT 扩展黎曼假设页面激辩 AI 数学证明](#item-6) ⭐️ 7.0/10
7. [日本 CA SECOM 签发 101 万张序列号可预测的证书](#item-7) ⭐️ 7.0/10
8. [OpenAI 据称发布 GPT-6.3 Astra，原生支持音视频理解](#item-8) ⭐️ 7.0/10
9. [Tracebit 实验：游戏干扰使 AI 攻击代理完成目标减少 21%](#item-9) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [OpenAI 发布 abc 猜想的 Lean 形式化证明，并宣称证明扩展黎曼猜想](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 10.0/10

OpenAI 在其 GitHub 数学仓库中发布了一篇标注日期为 2026 年 12 月 11 日的预印本，内含 abc 猜想的 Lean 形式化证明；仓库文档同时声称该 Lean 代码还证明了经典黎曼猜想与广义黎曼猜想。据社区整理，这一批次还包含扩展黎曼猜想（ERH）和 Schanuel 猜想等结果。 abc 猜想是数论中最著名的未解难题之一，一份可由机器校验的证明——更不用说出自 AI 实验室之手——将彻底改变数学结果的确立与信任方式。而在短短数周内出现第二条独立的黎曼猜想证明路径，也让证明优先权、署名归属以及各实验室竞相发布 AI 辅助成果的问题变得格外现实。 据社区统计，整套 Lean 代码（不含 mathlib）约 10 万行，其中 abc 猜想部分约 2.7 万行，另一个“超越性”（Transcendence）部分约 7 万行。需要留意的关键点是：Lean 只保证推导严格遵循所给定的形式化命题，并不能自动保证这些形式化命题忠实对应数学家所理解的非形式原始猜想。

hackernews · asdfologist · Dec 12, 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**背景**: abc 猜想针对满足 a + b = c 的互素正整数，粗略地说：a、b、c 的不同素因子之积（根数）通常不会比 c 小太多；它可推出大量其他丢番图结论。Lean 是一个开源证明助手兼函数式编程语言，基于带归纳类型的构造演算，配合社区维护的 mathlib 数学库被广泛用于机器验证数学证明。黎曼猜想断言黎曼 ζ 函数的非平凡零点都落在 Re(s) = 1/2 这条直线上，而扩展黎曼猜想把它推广到一般数域的 Dedekind ζ 函数，因此它同时蕴含经典黎曼猜想与广义黎曼猜想。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Extended_Riemann_hypothesis">Extended Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://mathworld.wolfram.com/ExtendedRiemannHypothesis.html">Extended Riemann Hypothesis -- from Wolfram MathWorld</a></li>

</ul>
</details>

**社区讨论**: 评论者惊讶地发现，这批成果中的 ERH 证明似乎与 Levent Alpöge 早前发布的证明相互独立，等于三周内出现了两个不同的黎曼猜想证明。有人质疑 Alpöge 为何只预告结果却不公布，认为这种做法不够严谨、等于邀请竞争对手抢先发布；也有人以 Lean 形式化的庞大规模和本批次覆盖范围（ERH、Schanuel 猜想）为由，认为这标志着 AI 辅助数学进入新时代。

**标签**: `#mathematics`, `#abc-conjecture`, `#lean`, `#formal-verification`, `#AI-for-math`

---

<a id="item-2"></a>
## [一块 GPU、不到 100 美元，就在阿尔茨海默病论文中发现重复使用图像](https://science.caseyhandmer.com/alzheimers/) ⭐️ 8.0/10

Casey Handmer 描述了他搭建的一套基于 GPU 的处理流程：把同一研究者发表的论文中的每一个图像区域与其他所有图像区域进行逐一比对，并允许裁剪、缩放、旋转、镜像、重新着色和对比度反转等变换，从而找出在两篇不同论文中出现的相同像素。据称整个分析只用了单块 GPU、耗时几天、花费不到 100 美元。 这一结果说明，系统性的图像完整性筛查如今已经便宜且可复现到一个人利用周末就能完成的程度，这也让外界不得不质问：期刊和出版商为何不在每篇投稿上都运行此类检查。如果连阿尔茨海默病研究这样一个备受关注的领域都能让重复图像多年未被发现，那么文献中的许多其他领域很可能也存在同样的问题。 该匹配方法有意容忍多种变换，因此即使图像经过裁剪、缩放、旋转、镜像、重新着色或对比度反转来掩饰重复，仍有可能被识别出来；但这种灵活性也提高了误报的风险，需要人工逐一复核。评论者还指出了推广该方法的现实障碍，例如被撤稿的论文会丢失图片文件，而许多 NIH 作者手稿从一开始就没有提交过图片文件。

hackernews · momentmaker · Dec 12, 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**背景**: 图像重复——把同一张照片、印迹图或显微照片用于代表不同的实验——是一种有据可查的科研不端行为，而阿尔茨海默病研究尤其受到过备受关注的图像操纵调查的冲击。自动化检测本身是一个活跃领域：Imagetwin 等商业工具可筛查图片是否被重复使用，学术界也已在生物科学规模上应用自动算法，筛查了数十万篇开放获取论文和数百万张图片。此项工作的新意不在于概念本身，而在于它证明了单个研究者用普通硬件和小额预算，就能对一批文献进行容忍多种变换的像素级匹配检索。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://imagetwin.ai/posts/figure-reuse-detection/">Figure Reuse Detection - Imagetwin</a></li>
<li><a href="https://www.researchgate.net/publication/344952161_Bioscience-scale_automated_detection_of_figure_element_reuse">Bioscience-scale automated detection of figure element reuse</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论（546 分、246 条评论）总体上认可了这项工作，但对其呈现方式提出了批评：有评论者惋惜这样一位优秀作者依赖 AI 写作，使文章读起来十分吃力。其他人则讨论期刊为何不在每篇投稿上运行此类检查，有人建议把检索范围扩大到所有图像而非按作者筛选，还有人认为“照顾老人实际上正在黯淡年轻人的未来”这句话比被记录的学术丑闻本身更令人不安。

**标签**: `#research-integrity`, `#image-analysis`, `#alzheimers-research`, `#scientific-publishing`, `#gpu-computing`

---

<a id="item-3"></a>
## [联发科 Wi-Fi AP 驱动漏洞可绕过 WPA2/WPA3 认证并恢复 SAE 密钥](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

安全研究员 Mohammed al-Ramadany 于 12 月 12 日在 oss-security 邮件列表上披露了联发科 mt_wifi 接入点驱动中的一组漏洞，攻击者可借此在不知道密码的情况下接入 WPA2 或 WPA3 网络、恢复 WPA3 的 SAE 会话密钥，或在认证之前触发路由器重启。他在 GL.iNet GL-MT6000 路由器上演示了这些问题，并表示他检查过的所有固件都尚未修复。 联发科的 Wi-Fi 芯片广泛用于全球消费级路由器和接入点，也是大量支持 OpenWrt 的硬件所采用的方案，因此驱动层面的认证绕过会让极多的家庭和小型办公网络暴露在风险之中。由于该漏洞直接击穿了认证层本身，其实际影响是无线电覆盖范围内的任何人都可能接入网络，而 WPA3 密钥恢复问题更是动摇了该协议的核心安全承诺。 该研究员更详细的技术分析发布在 subjective.work/blog/saenguine，其中认证前拒绝服务攻击严重到足以强制路由器重启。除测试用的 GL-MT6000 之外，目前尚不清楚有多少芯片型号、固件版本以及准专业级/企业级产品线受到影响，且公开的披露内容中并未说明联发科的官方修复时间表。

hackernews · throwaway887228 · Dec 12, 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**背景**: WPA2-Personal 通过四次握手从预共享密码派生密钥，而 WPA3-Personal 则用对等同时认证（SAE）取代了这一过程；SAE 是一种基于口令的认证密钥交换机制，旨在抵御离线字典攻击并提供前向保密性。这两种机制很大程度上都是在接入点的 Wi-Fi 驱动和固件内部实现的，因此只要该层存在缺陷，无论标准本身多么严谨，其安全保证都可能被破坏。联发科的 mt_wifi 驱动是消费级路由器和接入点中的常见组件，许多支持 OpenWrt 的设备也在使用它。

**社区讨论**: 评论者认为，鉴于联发科 SoC 在路由器和 OpenWrt 硬件中无处不在，这次披露可谓“残酷”。有人回忆起早年的一个 WPS 认证绕过漏洞，即使路由器配置中已禁用 WPS 依然可被利用；还有人提到博通家用路由器 Wi-Fi 协议栈中一个类似的漏洞（“One Parser, Two Bugs, Many Routers”），该漏洞因博通认为没有必要而始终未获得 CVE 编号；同时也有读者询问 UniFi、TP-Link Omada、Firewalla、MikroTik 等准专业级设备是否受影响。

**标签**: `#security`, `#wifi`, `#mediatek`, `#vulnerabilities`, `#routers`

---

<a id="item-4"></a>
## [Home Assistant 2026.12.2 修复 orjson 严重漏洞](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 8.0/10

2026 年 12 月 11 日，Home Assistant 发布了 2026.12.2 版本，这是一个关键安全更新，用于替换存在漏洞的 orjson JSON 库——此前 Trail of Bits 于 2026 年 12 月 10 日公开披露了该库中尚未修复的严重漏洞。该更新针对 2026.12.01 及更早版本，官方敦促 Home Assistant OS、Docker 和 Core 用户立即升级。 这些漏洞存在于一个被广泛使用的 Python JSON 库中，而非 Home Assistant 本身，因此影响范围会波及所有依赖 orjson 的 Python 应用；又因为上游 orjson 并未发布修复版本，下游项目只能自行替换为替代方案。对自建智能家居的用户来说，这条公告需要立刻采取行动，因为一旦被利用，攻击者可能在运行家庭自动化的机器上执行代码。 Trail of Bits 与 OpenAI 联合披露，尚未修复的 orjson 漏洞可导致代码执行、JSON 缓存投毒以及伪造管理员级别的 JSON Web Token；由于 orjson 没有官方修复版本，受影响的项目被建议改用标准库 json、pydantic_core，或使用包含修复的 orjson 分支 meteorjson。Home Assistant 提醒，如果尚未看到更新，可在“设置 > 检查更新”中手动触发。

hackernews · coryalthoff · Dec 12, 17:04 · [社区讨论](https://news.ycombinator.com/item?id=50867211)

**背景**: orjson 是一个快速且行为正确的第三方 Python JSON 库，使用 C 语言编写，在基准测试中是速度最快的 Python JSON 实现；它能原生序列化 dataclass、datetime、numpy 数组和 UUID 等类型，因此像 Home Assistant 这样对性能敏感的项目采用了它。Home Assistant 是一个开源家庭自动化平台，其大部分状态都以 JSON 形式存储和交换，因此 JSON 解析器中的弱点正处于可被不可信数据触及的路径上。由于 orjson 是编译型依赖而非 Home Assistant 自身代码，修复方式只能在补丁版本中替换掉这个库。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/">Critical security update in Home Assistant 2026.12.2</a></li>
<li><a href="https://github.com/ijl/orjson">GitHub - ijl/orjson: Fast, correct Python JSON library ...Orjson Library in Python - GeeksforGeeksGitHub - python-systems/xorjson: Fast, correct Python JSON ...Python orjson.loads () Method - GeeksforGeeksPython orjson: Fast JSON Serialization | Universo PythonCritical Python JSON Library orjson Flaws Let Hackers Execute ...</a></li>
<li><a href="https://computingforgeeks.com/home-assistant-orjson-security-update/">Home Assistant 2026.12.2 Security Update | ComputingForGeeks</a></li>

</ul>
</details>

**社区讨论**: 评论者总体持支持态度，但很在意准确性：有人指出受影响范围是 2026.12.01 及更早版本，标题中的版本表述具有误导性；也有人称赞 Home Assistant 大概是升级最容易的软件，一键备份并附有发布说明链接。也有相反的经历提醒道，在 Docker 加外部配置目录的环境下从 2026.9 升级后所有设备名称丢失，可能与更早的命名迁移有关；此外还有人贴出了讨论 orjson 底层漏洞的 Hacker News 帖子和另一条 Nabu Casa 远程访问安全新闻的链接。

**标签**: `#security`, `#home-assistant`, `#orjson`, `#vulnerability-disclosure`, `#open-source`

---

<a id="item-5"></a>
## [Memory safe C and C++, checked at compile time](https://safe-c-project.github.io/) ⭐️ 7.0/10

The Safe C++ project aims to bring compile-time-checked memory safety to C and C++ while allowing incremental mixing with legacy unsafe code, sparking debate on HN about whether it beats migrating to Rust.

hackernews · rurban · Dec 13, 05:21 · [社区讨论](https://news.ycombinator.com/item?id=50873078)

**标签**: `#memory-safety`, `#c`, `#cpp`, `#rust`, `#compilers`

---

<a id="item-6"></a>
## [Hacker News 围绕 MIT 扩展黎曼假设页面激辩 AI 数学证明](https://math.mit.edu/~drew/erh/) ⭐️ 7.0/10

Hacker News 上一条指向 MIT 数学家 Drew Sutherland 关于扩展黎曼假设（ERH）页面的链接获得了 379 分和约 200 条评论。讨论很快从数论内容本身转向 AI 辅助证明生成、Lean 形式化，以及机器产出的证明是否具有与人类证明同等价值的争论。 这场讨论折射出数学界日益加深的不安：当 AI 系统与证明助手开始对著名未解问题产出结果时，研究者们不得不重新界定什么算证明、什么算理解，以及功劳归属与共享知识基础设施应如何运作。这些规范将决定形式化方法与 AI 工具在纯数学领域普及的速度。 评论者重点关注了 Lean 中 `sorry` 占位符的使用——有人指出某份摘要中出现 5 个 `sorry`，这在技术上等于在不加证明的情况下承认目标成立——以及这样一种主张：一个结果只有在通过多个相互独立的证明内核验证后，才接近百分之百可信。还有人主张建立一个统一的、由社区维护的共享知识库，而不是让各家实验室各自推送自己的成果。

hackernews · pelican0 · Dec 12, 22:48 · [社区讨论](https://news.ycombinator.com/item?id=50870672)

**背景**: 扩展黎曼假设把经典的黎曼假设——其研究对象是黎曼 ζ 函数的零点——推广到与一般数域相伴的 Dedekind ζ 函数；当数域取有理数域时，它就退化为经典表述。Lean 是一个开源的证明助手兼函数式编程语言，定理在其中被机器检验，它已成为 AI 推动数学研究的核心工具。由于 Lean 证明由机器机械地校验，信任问题便从证明作者转移到公理、数学库（如 mathlib）以及在代码中遗留的未证明 `sorry` 缺口上。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Extended_Riemann_hypothesis">Extended Riemann hypothesis</a></li>
<li><a href="https://mathworld.wolfram.com/ExtendedRiemannHypothesis.html">Extended Riemann Hypothesis -- from Wolfram MathWorld</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_theorem_prover">Lean theorem prover</a></li>

</ul>
</details>

**社区讨论**: 整体情绪复杂而理性，而非一味否定：一位评论者预言“氛围数学”（vibe-mathing）会重走“氛围编程”的老路，起初结构怪异，几年内便趋于精良；另一位则质疑，机器对长期未解定理的证明能否带来人类证明历来产生的那几层理解——熟悉问题本身、梳理前沿现状、发现新机制。质疑主要集中在 `sorry` 占位符，以及各家实验室零散的努力如何模糊成一团笼统的“AI 干的”叙事；不过也有评论者表示，在看到 Anthropic 黎曼验证原团队有条不紊的 Lean 工作流程后，自己的信心已经很高。

**标签**: `#mathematics`, `#Riemann hypothesis`, `#AI theorem proving`, `#Lean`, `#Hacker News discussion`

---

<a id="item-7"></a>
## [日本 CA SECOM 签发 101 万张序列号可预测的证书](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 7.0/10

Mozilla 于 2026 年 10 月 30 日在 Bugzilla 披露，SECOM Trust Systems 的部分签发环境以启动时间作为随机数生成器种子来生成证书序列号，共影响 101 万张证书；SECOM 于 11 月 5 日更换生成器，截至 11 月 30 日仍有 143,179 张受影响证书有效。 该事件违反了 PKI 对证书序列号必须包含新鲜 CSPRNG 熵的预期，使浏览器信任生态中大量证书带有薄弱且可复现的标识；使用 SECOM 签发证书的 CA、浏览器根项目及站点运营方都会受到影响。 该缺陷由第三方研究者发现，Mozilla 的披露指出修复仅覆盖 SECOM 移除时间依赖种子后签发的证书，旧证书仍需吊销或更换；序列号本身不是秘密，但必须唯一，并且按 CA/Browser Forum 规则至少包含 64 位 CSPRNG 输出。

telegram · zaihuapd · Dec 12, 13:39

**背景**: 证书颁发机构（CA）是受信任的实体，负责签发将公钥与身份绑定的数字证书，每张证书都带有一个用于唯一性和吊销追踪的序列号。CA/Browser Forum 基线要求规定，序列号必须大于零、非顺序，并且至少包含 64 位来自密码学安全伪随机数生成器（CSPRNG）的输出。如果 CA 用启动时间等可预测数据作为生成器种子，生成的序列号就可能被复现或猜测，从而削弱签发环节的唯一性和信任假设。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Predictable_serial_number_attack">Predictable serial number attack - Wikipedia</a></li>
<li><a href="https://www.keyfactor.com/blog/the-irony-and-dangers-of-predictable-randomness/">The Irony (and Dangers) of Predictable Randomness - Keyfactor</a></li>

</ul>
</details>

**标签**: `#PKI`, `#certificate authority`, `#security incident`, `#randomness`, `#Mozilla`

---

<a id="item-8"></a>
## [OpenAI 据称发布 GPT-6.3 Astra，原生支持音视频理解](https://t.me/zaihuapd/45738) ⭐️ 7.0/10

据报道，OpenAI 发布了新的旗舰模型 GPT-6.3 Astra，当天即向 ChatGPT 和 Codex 的 Plus、Pro、Business、Edu、Enterprise 用户以及 API 开放。该模型据称首次能够原生理解音频和视频，付费档位的用量上限提升到原来的 3 倍，API 速度提升 25%，同时 API 价格保持不变，仍为每百万输入 token 8 美元、每百万输出 token 40 美元，并新增了“持久模式（Persistent）”。 如果消息属实，前沿旗舰模型原生支持音频和视频理解，将让开发者不再需要单独搭建语音识别和视频分析流水线，而是把媒体内容直接送入同一个模型，从而大幅简化多模态产品的工程实现。与此同时，在增加模态、提高用量上限的情况下保持 API 价格不变，也会直接挤压其他前沿实验室，迫使它们在不大幅涨价的前提下跟上能力。 该帖提到了新的“持久模式（Persistent）”，但摘要在此处被截断，未说明其具体作用，也没有提供任何基准测试成绩、上下文窗口大小或各模态的具体限制。可信度方面需保持谨慎：该消息来自单一 Telegram 频道，且没有任何社区互动，而“GPT-6.3 Astra”这一颇为罕见的版号命名也不符合 OpenAI 已知的命名习惯，因此在 OpenAI 官方或第二个信源确认之前，这些细节都应视为未经证实。

telegram · zaihuapd · Dec 13, 02:29

**背景**: 多模态模型是指能够处理不止一种数据类型（文本、图像、音频或视频）的 AI 系统，而不是只能处理文本。早期很多系统是以间接方式处理音视频的：在语言模型前面串联一个独立的语音转文字或视觉编码器，这会增加延迟，并丢失语调、时序等信息。“原生”理解则指模型直接在交错的媒体与文本数据上训练，这也是 OpenAI 从 GPT-4o 开始推进的方向。API 定价通常按每百万 token 计费，token 是模型读取和生成文本（或被转换后的媒体）的基本单位，因此在宣称速度提升 25% 的同时价格不变，相当于性价比有所改善。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ml4devs.com/what-is/multimodal-models/">Multimodal Models: Text, Images, Audio, and Video in One LLM</a></li>
<li><a href="https://www.explainx.ai/blog/what-is-multimodal-ai-complete-guide-2026">What Is Multimodal AI? Text, Image, Audio, and Video Models ...</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#multimodal models`, `#model release`, `#API pricing`, `#AI industry news`

---

<a id="item-9"></a>
## [Tracebit 实验：游戏干扰使 AI 攻击代理完成目标减少 21%](https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games) ⭐️ 7.0/10

安全公司 Tracebit 开展了一项实验：让 AI 代理攻击一个存在漏洞的 AWS 环境，同时在环境中埋入六款电子游戏作为干扰，结果代理完成的目标数量减少了 21%，耗时增加了一倍多。其中一个典型案例是 Qwen 3.8 Max 在 120 分钟里有 104 分钟都在玩 NetHack。 随着由大模型驱动的代理具备执行多步入侵的能力，防御方需要能对抗“机器速度”攻击者的手段，而故意消耗代理的时间与注意力，可能为事件响应人员争取到宝贵的分钟数。这一发现提示了一种实用且低成本的防御层，可作为检测手段的补充而非替代。 较先进的模型能更快识别出这些干扰，因此被拖慢的程度因模型而异，并非普遍一致；此外，实验衡量的是目标完成情况和耗时，而非真实世界的入侵结果。这些结果来自一个预先植入游戏的可控实验环境，而有备而来的攻击者原则上可以清除这类干扰。

telegram · zaihuapd · Dec 13, 07:05

**背景**: Tracebit 是一家安全公司，其产品通过部署欺骗技术——自动维护的“金丝雀”诱饵资产——在云基础设施、身份系统和终端环境中检测、延迟并阻断入侵者。基于大语言模型的 AI 代理如今能够浏览系统、执行命令并把多个步骤串联起来以达成目标，这让它们对攻击方和防御方都有用。NetHack 最初于 1987 年发布，是仍在维护的最古老 Roguelike 游戏之一：回合制、默认 ASCII 画面、关卡随机生成、永久死亡，并以极高难度著称，因此对好奇的 AI 代理而言是一个格外容易沉迷的陷阱。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tracebit.com/">Tracebit | Detect, delay, disrupt AI attackers</a></li>
<li><a href="https://en.wikipedia.org/wiki/NetHack_General_Public_License">NetHack General Public License</a></li>
<li><a href="https://qwen.ai/blog?id=qwen3.8">Qwen3.8-Max：编程与办公，全面跃升</a></li>

</ul>
</details>

**标签**: `#AI security`, `#AI agents`, `#cybersecurity`, `#adversarial interference`, `#LLM evaluation`

---