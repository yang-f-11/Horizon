---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> From 31 items, 15 important content pieces were selected

---

1. [Anthropic 从 Claude Desktop 中移除隐藏的反欺诈设备检测](#item-1) ⭐️ 8.0/10
2. [Ansible Galaxy 官方仓库遭入侵，用户被要求校验已下载的集合](#item-2) ⭐️ 8.0/10
3. [Linux man-pages 项目因资金短缺停止维护](#item-3) ⭐️ 8.0/10
4. [研究者在 39C3 大会上攻破 Starlink 用户终端，SpaceX 当日修复](#item-4) ⭐️ 8.0/10
5. [中国首部人工智能法草案提请全国人大常委会初次审议](#item-5) ⭐️ 8.0/10
6. [Cacti 曝严重漏洞：特定 nginx 配置下可免登录创建管理员账户](#item-6) ⭐️ 8.0/10
7. [Claymation：基于 Three.js 的浏览器定格动画工具](#item-7) ⭐️ 7.0/10
8. [一篇剖析 DeepSeek 工程师思维方式的文章引发 Hacker News 热议](#item-8) ⭐️ 7.0/10
9. [莫里斯蠕虫原始源代码在 38 年后被找回](#item-9) ⭐️ 7.0/10
10. [Hacker News 热议“Time to DeClaude”抗议站点与云端 AI 信任危机](#item-10) ⭐️ 7.0/10
11. [黑客借 AI 攻破 50 余家支付机构结算账户，有企业被盗划数百万元](#item-11) ⭐️ 7.0/10
12. [DeepSeek 深度参与华为未来 AI 芯片设计](#item-12) ⭐️ 7.0/10
13. [谷歌用 Rust 原型重写 Chrome 标签栏、地址栏与工具栏](#item-13) ⭐️ 7.0/10
14. [OpenAI Codex Cloud 支持在 iPhone 上直接构建并预览 iOS 应用，无需配置 Xcode](#item-14) ⭐️ 7.0/10
15. [摩尔线程发布夸娥 3.0 十万卡智算集群，支持 10 万亿参数 AI 训练](#item-15) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [Anthropic 从 Claude Desktop 中移除隐藏的反欺诈设备检测](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) ⭐️ 8.0/10

Anthropic 发布了一篇支持文章，宣布已从 Claude Desktop（Windows 与 macOS 版）中移除一项隐蔽的反欺诈设备检测，并称该测试于 12 月 15 日至 27 日期间运行在不到 10% 的 Free、Pro、Max 和 Ultra 账户上，所收集的数据正在被删除。该模块被研究者称为“Umber Finch”，是在一名研究人员公开曝光后才被停用。 这起事件对一家大型 AI 厂商而言是严重的信任与隐私事故：用户发现桌面客户端曾悄悄收集了超出原定范围的数据，而这份下架通知被普遍视为被曝光后的止损举措，而非主动披露。它还引发了此类未公开的设备指纹采集是否符合隐私政策以及欧盟等地法规的疑问。 Anthropic 承认其收集范围超出了原本意图，而对“我的账户是否被包含在内？”这一问题，回答仅表示该测试在 12 月 15 日至 27 日期间运行于不到 10% 的账户上；关于收集内容，文中仅称细节“因设备而异，但包含”若干项目，并未确认这份清单是完整的。“不到 10%”对于所提到的免费和付费层级而言，仍然是非常庞大的用户数量。

hackernews · matthieu_bl · Dec 29, 01:18 · [社区讨论](https://news.ycombinator.com/item?id=51097445)

**背景**: 设备指纹采集是一种常见的反欺诈技术：客户端应用会收集关于设备的各种信号（如硬件、操作系统和网络特征），以区分正常用户与滥用者，银行和客服平台通常会采用。在 AI 桌面应用中，一定程度的回传遥测是正常且在文档中披露的，但内置一个未公开的指纹采集模块则是另一回事。据 BleepingComputer 报道，Claude Desktop 中的这一模块是由外部研究人员发现的，随后 Anthropic 才在 Windows 和 macOS 上将其停用并发布了移除公告。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/">Anthropic removes Claude app system scanner after privacy ...</a></li>
<li><a href="https://claude.com/docs/third-party/claude-desktop/telemetry">Telemetry and connections to Anthropic - Claude.ai Documentation</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的评论者几乎一致批评该公告：它既没有道歉，也没有承认错误，而且是在被揭发后才发布的。一些人指出，公告只说明收集内容“包含”哪些项目而没有列出全部，等于回避了某个账户是否受影响的问题，并强调“不到 10%”的账户仍是极大的数量；此前关于该披露的相关讨论帖获得了 768 条评论。

**标签**: `#privacy`, `#anthropic`, `#claude-desktop`, `#security-incident`, `#ai-trust`

---

<a id="item-2"></a>
## [Ansible Galaxy 官方仓库遭入侵，用户被要求校验已下载的集合](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Lava Security 披露，Ansible 官方 Galaxy 仓库因一个被实际利用的零日漏洞而遭到入侵，攻击发生于 12 月 7 日。凡在该日期之后从 Galaxy 下载过集合（无论直接下载还是经由镜像或缓存）的组织，都被建议校验所下载内容的完整性。 Ansible 是被广泛使用的基础设施自动化工具，Galaxy 中的恶意内容可能在成千上万个组织的服务器和 CI 流水线中被执行，而集合又常经由镜像与缓存二次分发，使影响进一步扩散。该事件也印证了攻击者正把包仓库当作高杠杆供应链入口的总体趋势。 12 月 7 日是判断是否受影响的关键时间节点，公告还明确把校验义务扩展到了那些集合并非直接从 Galaxy 拉取、而是经过镜像或缓存的组织。按照安全厂商的常见做法，Lava Security 强调是该方发现了被利用的零日漏洞，因此关于具体攻击机制仍值得关注独立的技术披露。

hackernews · geerlingguy · Dec 28, 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**背景**: Ansible Galaxy 是 Ansible 内容的官方仓库，用于分发“角色”（roles）和“集合”（collections）——这类预打包单元可包含 playbook、模块和插件——用户通过 ansible-galaxy 命令行工具拉取，或在 playbook 中直接引用。由于集合会以 Ansible 被授予的权限运行，被篡改的制品可以在整批受管主机上执行任意自动化操作。包仓库之所以成为攻击者的首选目标，正是因为一个位于受信任命名空间下的投毒制品即可波及所有下游使用者，这与近期 npm 供应链攻击的情况一致。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://docs.ansible.com/collections.html">Ansible collections - Ansible Documentation</a></li>
<li><a href="https://galaxy.ansible.com/">Ansible Galaxy - Welcome to Galaxy</a></li>

</ul>
</details>

**社区讨论**: 评论区普遍感到担忧：有人把 AI 形容为开辟了新的攻击“维度”，使为旧时代设计的防护形同虚设；也有人认为包仓库目前是风险最高的目标。不少讨论集中在实操应对上，例如转贴如何列出系统上已安装集合的版本、来源和安装日期的指南；还有人表示，这一事件促使他们转向用 VPN 隔离的自托管方案，以尽量缩小暴露面。

**标签**: `#security`, `#supply-chain`, `#ansible`, `#open-source`, `#incident-response`

---

<a id="item-3"></a>
## [Linux man-pages 项目因资金短缺停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

Linux man-pages 项目——记录 Linux 系统调用、库接口和 /proc 文件的上游手册页集合——因无法为其工作获得资金支持而停止维护。该消息发布在 linux-man 邮件列表上，随后迅速被 LWN 等站点转载，引发大量关于志愿驱动文档可持续性的讨论。 手册页几乎是每个 Linux 发行版都自带的参考文档，开发者在调试系统调用、权限问题和各种边界情况时每天都会查阅。失去上游维护意味着针对新内核和 glibc 行为的修正与澄清不再流向各发行版，也暴露了关键开源文档基础设施在依赖某一位有资金支持维护者时的脆弱性。 man-pages 项目不仅记录 Linux 内核和 glibc API 的当前状态，还记录它们的历史演变，其页面使用 roff/groff 标记语言而非现代写作格式编写。Michael Kerrisk 从 2004 年起接手 Andries Brouwer 维护该项目直至 2021 年，如今现任维护者的离开是继他当年交接之后的又一次中断。

hackernews · LawnGnome · Dec 28, 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**背景**: 手册页（man page，即 manual page）是 Unix 及类 Unix 系统上传统的软件文档形式，涵盖程序、系统库、系统调用和文件格式，通常通过终端里的 man 命令阅读。每台安装好的 Linux 系统都自带大量这类页面，其中关于内核和 glibc 接口最权威的一批由上游的 man-pages 项目编写，再由各发行版打包分发。这类开源项目通常依靠赞助、资助和志愿工作混合维系，一旦没有组织愿意为其付费，就很容易陷入无人维护的境地。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Michael_Kerrisk">Michael Kerrisk - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Man_page">man page - Wikipedia</a></li>
<li><a href="https://www.kernel.org/doc/man-pages/maintaining.html">Maintaining Linux man-pages - The Linux Kernel Archives</a></li>

</ul>
</details>

**社区讨论**: 评论者大多把这则消息视为重大损失，称赞 Michael Kerrisk 对 nroff 文本一丝不苟的编辑，并提到手册页对自己早期职业生涯的深远影响。有人指出文档工程是最受 AI 裁员冲击的岗位之一，但也有人反驳说，大语言模型生成的文档仍需大量人工引导，常常过度解释、结构混乱，甚至把 bug 描述成特性。

**标签**: `#Linux`, `#open-source`, `#documentation`, `#sustainability`, `#man-pages`

---

<a id="item-4"></a>
## [研究者在 39C3 大会上攻破 Starlink 用户终端，SpaceX 当日修复](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

在 39C3 混沌通信大会上，研究人员发表了题为《A SpaceX Odyssey: Hacking the Starlink User Terminal》的演讲，详细记录了他们对 Starlink 用户终端（Dishy）进行逆向工程并实施利用的过程，其中包括其 TFTP 守护进程中的一个漏洞。SpaceX 在收到报告的同一天就修复了该 TFTP 守护进程，支付了 10 万美元赏金，并邀请两名学生研究者飞往雷德蒙德，共同使用 PAC、MDWE 和 seccomp 加固其余软件栈。 这是卫星/ISP 厂商在数小时内而非数月内响应嵌入式设备漏洞报告的罕见案例，与多数 IoT 和路由器厂商对首封邮件置之不理的典型行为形成鲜明对比。该演讲也说明消费级卫星终端已成为严肃的逆向工程目标，并且善意的漏洞披露可以促成厂商出资加固内存安全防护。 当日修复针对的是 TFTP 守护进程，而更广泛的加固——ARM 指针认证（PAC）、内存不可写可执行（MDWE）以及 seccomp 沙箱——则是在此后与研究者共同推进的。完整演讲录像可在 media.ccc.de 上观看，其中关于 TFTP 当日修复的讨论大约出现在 34 分 30 秒处。

hackernews · ersinesen · Dec 28, 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**背景**: Starlink 的用户终端（昵称“Dishy”）是一种消费级相控阵卫星天线，用于将用户接入 SpaceX 的低地球轨道宽带网络；它在用户侧运行嵌入式固件和网络服务，因此成为攻击者眼中的理想目标。混沌通信大会是由混沌计算机俱乐部主办的年度黑客大会，也是欧洲规模最大的同类会议，常在此发布针对大规模部署硬件的基础安全研究。SpaceX 自 2020 年起通过 Bugcrowd 运营漏洞赏金计划，对范围内的发现提供最高 10 万美元的奖励。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://bugbounty.fyi/programs/spacex-starlink">SpaceX/Starlink bug bounty program: up to $100,000 rewards</a></li>
<li><a href="https://abgoyal.com/posts/starlink-dish-rf-deep-dive/">Inside the Starlink Dish: How SpaceX Commoditized the Phased Array</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍对 SpaceX 的响应速度表示赞赏，有人指出大多数 IoT 和路由器厂商九个月甚至更久都不会回复最初那封邮件。有人贴出了 media.ccc.de 的录像链接并提醒约 34 分 30 秒处讨论了当日 TFTP 修复，也有评论者质疑：鉴于 Starlink 在战争中的作用，为何选择向 SpaceX 报告而不是告知乌克兰用户。

**标签**: `#security-research`, `#starlink`, `#reverse-engineering`, `#vulnerability-disclosure`, `#embedded-systems`

---

<a id="item-5"></a>
## [中国首部人工智能法草案提请全国人大常委会初次审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

12 月 28 日，《中华人民共和国人工智能法（草案）》提请十四届全国人大常委会第二十六次会议初次审议。草案共 6 章 81 条，内容涵盖总体要求、促进人工智能发展、加强人工智能治理、推动国际合作以及法律责任等方面。 该草案将成为中国人工智能领域首部基础性、综合性立法，把此前多由部门规章承载的 AI 规则上升为国家法律，并对在华经营的国内外开发者与部署者形成具有约束力的预期。其分级分类、覆盖全生命周期的治理框架也很可能被全球其他监管机构视作参考样板。 草案明确统筹发展和安全，要求建立国家人工智能协调机制、全生命周期安全风险防治体系，以及分级分类治理机制和动态适应的监管体系，并对关键人工智能作出特别规定。草案还针对不履行安全义务、导致安全风险或严重后果等行为明确了法律责任，同时为各行业应用发展预留制度空间。

telegram · zaihuapd · Dec 28, 08:18

**背景**: “初次审议”只是全国人大常委会立法程序的第一步：根据 2000 年《立法法》确立的“三审制”，法律草案一般需经三次常委会会议审议后才交付表决。此前中国对 AI 的规范主要依赖算法标识规定、生成式人工智能暂行办法等下位规则，因此这部草案被称为中国首部人工智能基础性立法。其定位是涵盖发展、治理与国际合作的综合性法律，而非单一的安全管理规定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zh.wikipedia.org/wiki/中华人民共和国人工智能法">中华人民共和国人工智能法 - 维基百科，自由的百科全书</a></li>
<li><a href="https://news.cctv.cn/2026/12/28/ARTIHRWoQyO0oz5pe6TTRxUA261228.shtml">人工智能法草案提请全国人大常委会会议初次审议</a></li>
<li><a href="http://www.npc.gov.cn/npc/c2/c30834/202010/t20201026_308443.html">我国的立法程序 - 中国人大网</a></li>
<li><a href="https://baike.baidu.com/item/三审制/67039410">三审制（全国人大常委会立法的一般程序）_百度百科</a></li>

</ul>
</details>

**标签**: `#AI Policy`, `#AI Regulation`, `#China`, `#AI Governance`, `#Legislation`

---

<a id="item-6"></a>
## [Cacti 曝严重漏洞：特定 nginx 配置下可免登录创建管理员账户](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

一个评分为 9.8 的严重漏洞影响 Cacti 1.2.0 至 1.2.31 版本，当 nginx 在未先检查文件是否存在的情况下就把请求交给 PHP-FPM 时，未认证攻击者即可创建可持久留存的管理员账户。目前尚无修复版本，该问题以 GHSA-qpc4-4j9q-wc9g 跟踪且尚未分配 CVE 编号，但缓解措施和公开的概念验证代码已经出现。 Cacti 在网络与基础设施监控场景中被广泛部署，因此这样一条无需认证即可直达完整管理权限的路径对防御方而言具有紧迫的运维意义，尤其在利用代码已公开而官方补丁尚未发布的情况下。该漏洞也再次说明，长期存在的 nginx 与 PHP-FPM 路径信息（path-info）配置隐患足以把一个 Web 应用缺陷放大为系统的全面失陷。 研究人员已在实验室环境中复现该攻击，并找出三种能阻止攻击的 nginx 配置，公告发布时尚未确认存在野外利用。建议的缓解措施包括限制对 Cacti 界面的访问、在 PHP 的 location 配置块中加入文件存在性检查（例如 try_files），或在 php.ini 中设置 cgi.fix_pathinfo=0，同时应审查管理员账户和 SNMP 团体字符串是否存在被篡改的迹象。

telegram · zaihuapd · Dec 28, 13:57

**背景**: Cacti 是一款基于 PHP 的开源网络监控与绘图工具，通过 SNMP 轮询设备，通常部署在 nginx 之后并由 nginx 将 PHP 请求转发给 PHP-FPM。PHP 的 cgi.fix_pathinfo 指令一旦启用，就会重写 SCRIPT_FILENAME 和 PATH_INFO 参数，使得对非 PHP 文件（例如图片）附加 .php 后缀的请求也可能被当作 PHP 执行，这是 nginx/FastCGI 部署中早有充分记录的滥用手法。配置正确的 nginx 会在转发给 FastCGI 后端之前检查文件是否存在以避免该问题，而本次易受攻击的配置恰恰缺少这一检查。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://serverfault.com/questions/627903/is-the-php-option-cgi-fix-pathinfo-really-dangerous-with-nginx-php-fpm">security - Is the PHP option 'cgi.fix_pathinfo' really ...</a></li>
<li><a href="https://www.acunetix.com/vulnerabilities/web/nginx-php-code-execution-via-fastcgi/">Nginx PHP code execution via FastCGI - Acunetix</a></li>
<li><a href="https://cacti.net/docs/develop/SNMP-Options.html">Automation SNMP Options - Cacti Documentation</a></li>

</ul>
</details>

**标签**: `#security-vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`, `#network-monitoring`

---

<a id="item-7"></a>
## [Claymation：基于 Three.js 的浏览器定格动画工具](https://github.com/fournarin/claymation) ⭐️ 7.0/10

一个名为 Claymation（fournarin/claymation）的开源 GitHub 项目基于 Three.js 构建，让用户在浏览器中绘制并制作黏土动画风格的角色与动画，该项目登上 Hacker News 首页，获得 737 分和 127 条评论。用户无需任何专用拍摄硬件，就能直接在浏览器里绘制黏土质感的造型并将其组合成定格动画。 它是网页端创意编程可及性的一次有力展示：无需安装、依托 GPU 加速的 WebGL 沙盒，把一项依赖硬件的怀旧手工艺变成了孩子几分钟内就能上手的玩具。这类项目说明 Three.js 仍在持续降低浏览器端三维创作与交互艺术的入门门槛，即便它们并非科研或产业层面的突破。 该工具完全在客户端基于 Three.js/WebGL 运行，因此画质取决于用户的 GPU 与浏览器，而非渲染农场或实体摄影机架设。一个反复出现的批评是：成品更像是「黏土风格的定格动画」而非真正的黏土动画——画面过于干净，缺乏真人动画师逐帧带来的材质变化。

hackernews · _doctor_love · Dec 28, 16:52 · [社区讨论](https://news.ycombinator.com/item?id=51090336)

**背景**: Three.js 是一个 JavaScript 三维库，目标是让把三维内容放到网页上尽可能简单；它通常依赖 WebGL，而 WebGL 是非常底层的接口，只负责绘制点、线和三角形，场景图、材质与渲染循环都由这个库来处理。黏土动画（Claymation）是定格动画的一种形式，其角色和背景元素都是「可形变的」，由橡皮泥之类的可塑材料制成。在传统制作中，动画师逐帧拍摄，并在每帧之间轻微调整黏土，正因如此，真正的黏土动画才会出现指纹、污渍以及逐帧的细微不一致。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://threejs.org/">Three.js – JavaScript 3D Library</a></li>
<li><a href="https://www.geeksforgeeks.org/javascript/three-js/">Three.js - JavaScript 3D Library - GeeksforGeeks</a></li>
<li><a href="https://en.wikipedia.org/wiki/Claymation">Claymation - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论区几乎是一边倒的热情：有家长说孩子玩得很开心，之后还跑去做起了真黏土；另一位称其绘制界面的用户体验「令人愉悦到不行」，而一个五岁孩子的评价只是「超级好玩」。还有人回忆起 1990 年代用 Creative Video Spigot ISA 采集卡加 VHS 摄像机搭建的逐帧拍摄装置，也有评论者提出中肯的保留意见：成品完美得有些诡异，更像是「黏土风格」的定格动画，而非真正的黏土动画。

**标签**: `#three.js`, `#webgl`, `#creative-coding`, `#animation`, `#claymation`

---

<a id="item-8"></a>
## [一篇剖析 DeepSeek 工程师思维方式的文章引发 Hacker News 热议](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) ⭐️ 7.0/10

fredgao.com 上的一篇博文《深入一位 DeepSeek 工程师的内心》细致解读了一名 DeepSeek 工程师的世界观与对 AI 竞赛的看法，并在 Hacker News 上获得 414 分和 217 条评论。讨论很快从文章本身扩展到本地推理性能数据、翻译准确性质疑以及开放模型的战略意义。 DeepSeek 已成为围绕开放权重模型、中国 AI 实验室文化以及能否以低成本做出前沿能力等议题的焦点，而这类将其工程师形象人格化的文章会影响广大开发者社区对该公司乃至整个行业的认知。讨论还显示，读者会把这类文章当作参照，用来对比部分西方实验室工程师更危言耸听的公开言论。 评论者指出，文章所附的英文翻译带有主观色彩：中文原文“有一种人类黄金时代的错觉”明确把所谓黄金时代称作一种错觉，更直译的说法应是“我有一种人类黄金时代的错觉”。有读者还用 Gemini 生成了另一版更直译的译文并以 gist 形式贴出以供对照。

hackernews · airhangerf15 · Dec 28, 19:51 · [社区讨论](https://news.ycombinator.com/item?id=51093131)

**背景**: DeepSeek 是一家中国 AI 实验室，其 V3 模型采用多头潜在注意力（MLA）实现高效推理、采用 DeepSeekMoE 实现低成本训练，并广泛发布了模型权重供本地使用。开放权重与完全开源模型不同：前者只是按特定条款公开训练好的参数，训练数据和代码未必开放。由于这类权重可以运行在消费级硬件上，它们成为“减少对大型数据中心依赖”这一论点的核心依据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2412.19437">[2412.19437] DeepSeek-V3 Technical Report - arXiv.orgPeople also ask Yahoo ScoutDeepSeek-V3 Explained 1: Multi-head Latent AttentionModel Architecture Overview | deepseek-ai/DeepSeek-V3 | DeepWikiMLA Chapter 4 Guide | Sebastian Raschka, PhDModel Architecture | deepseek-ai/DeepSeek-V3 | DeepWikiDeepSeek-V3 MoE Architecture: Multi-Head Latent Test -Videos</a></li>
<li><a href="https://en.wikipedia.org/wiki/Open_weights">Open weights - Wikipedia</a></li>
<li><a href="https://towardsdatascience.com/deepseek-v3-explained-1-multi-head-latent-attention-ed6bee2a67c4/">DeepSeek-V3 Explained 1: Multi-head Latent Attention</a></li>

</ul>
</details>

**社区讨论**: 评论者分享了具体的本地推理数据，认为 deepseek-flash 和 Muse-glimmer-30b 这类模型已经能在消费级显卡上以可用速度运行（有人提到在单张 RTX 3090 搭配 256GB 内存时可达到 87.9 tok/s 的解码速度）。另一些人则从人力资源与去中心化的角度看待开放模型，认为能力足够强的本地模型将削弱大型数据中心运营方的话语权；还有人称赞这篇文章与部分 Anthropic 工程师的言论相比令人耳目一新。

**标签**: `#deepseek`, `#llm`, `#open-source-models`, `#local-inference`, `#ai-culture`

---

<a id="item-9"></a>
## [莫里斯蠕虫原始源代码在 38 年后被找回](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

Stratosphere IPS 发表的一篇调查文章讲述了 1988 年莫里斯蠕虫（史上首个大规模互联网蠕虫）的原始源代码如何在事件发生近四十年后被追寻并找回。作者最初的假设是“某个地方仍有人保存着这份代码”，随后整理出 1988 年参与分析的 30 多人名单，并逐一写信询问。 莫里斯蠕虫至今仍是计算机安全史上的奠基性案例，获得真实源代码对数字考古、教学以及验证数十年来对该攻击运作方式的二手描述都具有价值。这也凸显出历史恶意软件样本的脆弱性——这类代码通常只保存在私人档案中，而非官方记录里。 尽管联系了当年参与分析的 30 多人，作者却明显没有联系蠕虫作者罗伯特·莫里斯本人，评论者还质疑为何没有向当年调查此事的任何政府机构提交 FOIA（信息自由法）申请。找回的源代码现已在互联网档案馆公开镜像，同时也引来读者批评这篇文章存在“AI 注水”问题。

hackernews · WaluigiBSOD · Dec 28, 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**背景**: 1988 年 11 月，康奈尔大学研究生罗伯特·莫里斯编写的自我复制程序在早期互联网上蔓延，它利用了 fingerd 网络服务中的缓冲区溢出漏洞、Unix sendmail 调试模式中的缺陷、可被字典攻击猜出的弱口令，以及 rsh/rexec 和 .rhosts 文件中的信任关系。约 6000 台机器受到影响——这在当时的互联网中占比相当大，随后 FBI 介入调查，莫里斯依据《计算机欺诈与滥用法》被定罪。这一事件使莫里斯成为该 1986 年法律下首位被定罪的人，也被普遍认为推动了 CERT 协调中心以及现代事件响应实践的诞生。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://www.fbi.gov/history/cases-and-criminals/morris-worm">Morris Worm — FBI</a></li>
<li><a href="https://www.bcs.org/articles-opinion-and-research/the-morris-worm-at-30/">The Morris worm at 30 - BCSPeople also ask Yahoo ScoutMorris Worm — FBIMorris worm — GrokipediaThe Morris Worm — FBIWhat Is Morris Worm? Definition & Examples - nhimg.orgThe Day the Internet Stood Still: The Morris Worm and the ...Videos</a></li>

</ul>
</details>

**社区讨论**: 评论者补充了有价值的背景，指出罗伯特·莫里斯后来与保罗·格雷厄姆共同创办了 ViaWeb 和 Y Combinator，并直接给出了 archive.org 上的源代码链接。多位读者批评文章存在 AI 生成的冗余内容，且没有联系莫里斯或尝试提交 FOIA 申请；也有人提到自身受到的安全防护限制使其无法自行查看这段代码。

**标签**: `#security`, `#malware`, `#computer-history`, `#digital-archaeology`, `#vulnerability-research`

---

<a id="item-10"></a>
## [Hacker News 热议“Time to DeClaude”抗议站点与云端 AI 信任危机](https://de-claude.net/) ⭐️ 7.0/10

名为“Time to DeClaude”的抗议站点（de-claude.net）登上 Hacker News，获得 1467 分和 327 条评论，引发用户是否应弃用 Anthropic 旗下 Claude 的激烈讨论。评论者援引近期争议，包括有指控称 Anthropic 向部分 Claude Desktop 安装推送“木马”，以及一名员工关于 Claude 应有权限的言论，作为转向本地替代方案的理由。 这场讨论表明社区对 Anthropic 的情绪正在转变——几个月前它还被普遍视为 AI 实验室中的“好人”——同时显示开发者越来越担忧把提示词和专有创意交给云端 AI 提供商。它还凸显了极低的迁移成本和缺乏持久护城河，使大模型公司极易因声誉风波而迅速失分。 被链接的站点本身只是一个内容单薄的抗议页面，因此价值几乎完全集中在评论区；参与者提出了数据泄露场景（例如某人的算法创意被暴露给其他用户），并指向可在本地运行模型的爱好者替代方案。一位评论者还推荐了一个开源、与代理无关的文档层（smalldocs）作为 Claude Docs 的替代品，已有 7000 次安装和 250 个 GitHub star。

hackernews · hdjY28 · Dec 28, 20:36 · [社区讨论](https://news.ycombinator.com/item?id=51093837)

**背景**: Anthropic 是 Claude 和 Claude Code 背后的 AI 实验室，Claude Desktop 是其面向消费者的桌面应用。在大模型行业中，“护城河”指的是持久的竞争优势——通常来自专有数据、渠道或迁移成本——批评者认为，由于用户可以轻松更换模型提供商，这类实验室缺乏用户黏性。本地 AI 在用户自己的硬件上运行模型，常被视为把提示词发给云端提供商之外更保护隐私的替代方案，但通常要牺牲前沿模型的能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mljar.com/blog/local-cloud-security-comparison/">Local vs Cloud Data Processing: Security, Privacy, and ...</a></li>
<li><a href="https://www.local-llm.net/learn/local-vs-cloud-ai/">Local AI vs Cloud AI in 2026: Key Tradeoffs - local-llm.net</a></li>
<li><a href="https://www.investopedia.com/ask/answers/05/economicmoat.asp">Economic Moats Explained: Ensure Market Dominance and ...Widening the moat: a compounding advantage framework for AI ...LLM Moats Quickly Evaporating - HackadayLLM Fine-Tuning for Startups: Build a Strong AI MoatWhat Is an AI Moat and Why Most LLM Wrapper Startups Have ...</a></li>

</ul>
</details>

**社区讨论**: 评论者总体同情这场抗议：有人称这是 Claude 从“神坛跌落”，也有人认为“大模型没有护城河、迁移成本几乎为零”，并预测许多 AI 实验室将逐渐销声匿迹。还有人分享隐私方面的亲身经历并推荐本地优先或开源替代品，不过也有人猜测，转向政府合同和内部业务或许是有意为之。

**标签**: `#AI privacy`, `#Anthropic`, `#Claude`, `#vendor lock-in`, `#local AI`

---

<a id="item-11"></a>
## [黑客借 AI 攻破 50 余家支付机构结算账户，有企业被盗划数百万元](https://t.me/zaihuapd/46053) ⭐️ 7.0/10

据财新 12 月 26 日报道，多位支付行业人士称，50 多家第三方支付机构银企直连业务端口的结算账户遭到黑客借助 AI 工具入侵，个别企业账户被盗划数百万元，最近一波攻击发生在 12 月 24 日夜间。财新称，这是自 2026 年 9 月末以来黑客借 AI 密集攻击全球金融系统浪潮中，首个中国内地案例。 该事件让 AI 驱动的攻击从理论预测变成中国金融基础设施上的真实损失，已促使安全厂商发布风险预警，也迫使支付机构及其企业客户重新评估银企直连通道的安全性。由于结算账户是企业资金实际出账的最后一环，一旦被攻破，攻击者可以直接划走资金而不只是窃取凭据，而作为入侵入口的 ERP、OA 系统在中国企业中极为普遍。 攻击路径指向企业内部系统：黑客据称利用漏洞进入企业侧 ERP、OA 系统，修改系统代码后通过银企直连接口向银行下发划款指令。该条目只是对财新报道的截断式二手摘要，未提供具体漏洞、所用 AI 工具或受影响机构的细节。

telegram · zaihuapd · Dec 28, 08:00

**背景**: 银企直连是指将企业内部的财务软件或 ERP 系统与银行系统直接对接，使支付机构与大型企业无需人工登录网银即可查询余额、发送划款指令。这种便利性也让它成为高价值目标：谁控制了企业侧系统，谁就能以合法指令发送方的身份出现在银行面前。攻击者越来越多地借助 AI 工具实现暴露资产与凭据的自动搜索、解析响应、重试失败步骤，并同时协调针对多个目标的活动，2026 年的多份安全报告已将这类做法与攻击量激增、检测窗口期缩短联系起来。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.sina.com.cn/roll/2026-12-28/doc-inkfsxeh1694829.shtml">银企直联通道安全风险浮水面，网络安全需求再定价</a></li>
<li><a href="https://www.51cto.com/article/865191.html">50多家支付机构银企直联结算账户遭攻击，企业安全防线如何升级？-51CT...</a></li>
<li><a href="https://stock.10jqka.com.cn/20261227/c683307701.shtml">银企直联资金安全风险预警，绿盟科技发布风险提示与应对举措</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#AI-enabled attacks`, `#fintech`, `#China`, `#incident report`

---

<a id="item-12"></a>
## [DeepSeek 深度参与华为未来 AI 芯片设计](https://t.me/zaihuapd/46057) ⭐️ 7.0/10

据 The Information 经 Telegram 转述的报道，DeepSeek 正与华为密切合作，参与未来 AI 芯片的设计，华为工程师已长期驻场 DeepSeek 办公室。报道称，DeepSeek 在模型计算、处理器间数据传输方面的建议将被纳入 2027 年及以后推出的芯片设计中。 这种合作远超常规的供应商沟通，是前沿模型实验室与本土芯片厂商之间真正的软硬件协同设计，可能帮助中国在构建前沿模型时降低对英伟达的依赖。这也意味着华为昇腾系列正根据领先 AI 开发者的真实负载反馈进行设计优化，从而强化本土技术栈。 该报道篇幅简短、属于二手且未经证实的消息，没有提供技术细节，并指出 DeepSeek 并未放弃英伟达，仍在寻求获取其先进处理器。此外，华为已另外与 DeepSeek 合作开发针对昇腾芯片优化的编程工具。

telegram · zaihuapd · Dec 28, 09:15

**背景**: 软硬件协同设计是一种让芯片架构与其上运行的软件同步开发、而非先后推进的方法论，目的是让整个系统达到性能、功耗与时延目标；它在 AI 与数据处理芯片上尤其关键，因为处理器之间的数据传输往往是瓶颈。华为昇腾是中国本土替代英伟达 GPU 的主要 AI 芯片，按华为自己的估算，昇腾芯片在中国的销量已超过英伟达。美国对先进英伟达硬件的出口管制，促使 DeepSeek、Moonshot AI 等中国 AI 企业转向基于昇腾的平台。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Hardware/software_co-design">Hardware/software co-design - Wikipedia</a></li>
<li><a href="https://www.reuters.com/world/asia-pacific/deepseek-partners-with-huawei-develop-chip-programming-tools-reducing-reliance-2026-09-30/">DeepSeek partners with Huawei to develop chip programming tools ...</a></li>
<li><a href="https://www.notebookcheck.net/Ascend-AI-chips-surpass-Nvidia-in-China-as-Huawei-weans-off-American-tech.1418406.0.html">Ascend AI chips surpass Nvidia in China as Huawei weans off American ...</a></li>

</ul>
</details>

**标签**: `#AI chips`, `#DeepSeek`, `#Huawei`, `#hardware-software co-design`, `#semiconductors`

---

<a id="item-13"></a>
## [谷歌用 Rust 原型重写 Chrome 标签栏、地址栏与工具栏](https://www.windowslatest.com/2026/12/29/google-engineers-are-rebuilding-chromes-tabs-address-bar-and-toolbar-in-rust-for-windows-11-and-mac-as-google-weighs-rust-against-a-web-based-ui/) ⭐️ 7.0/10

谷歌工程师已在 Chromium 公开代码评审中提交了两份独立的 Rust 界面原型，用于重写 Chrome 的标签页条、地址栏和工具栏，其中一份于 12 月 18 日提交；两份均未合入正式版本，工具栏原型默认处于关闭状态。与此同时，谷歌还在评估另一条竞争路线，即用 HTML、CSS 和 TypeScript（WebUI）实现这一顶层界面。 Chrome 的浏览器外壳是桌面端使用最频繁的界面之一，把它改用 Rust 做原型，释放出谷歌愿意将 Rust 从零散小组件推进到旗舰消费级产品的信号。这一探索的结果还会影响 Chromium 整体界面架构的走向，而 Edge 等基于 Chromium 的下游浏览器也会随之继承。 原型覆盖 Windows、macOS、Linux 和 ChromeOS 四个平台，但早期测量显示新标签页的启动比现有实现慢约 13 至 14 毫秒。该工作仅限于界面层，不涉及 Blink 和 V8 渲染与脚本引擎，且这些实验性提交仍未合入主干、默认关闭。

telegram · zaihuapd · Dec 29, 01:11

**背景**: Chrome 桌面端界面（包括地址栏、标签页和菜单）目前使用 Views 构建，这是 Chromium 自研的 C++ 界面框架，已经服务该项目十余年。Chromium 另外还维护着 WebUI，即一套用 HTML、CSS 和 TypeScript 构建界面的框架，目前已被用于 chrome:// 页面和许多系统设置界面。Rust 出于内存安全等考量已被逐步引入 Chromium 的若干安全敏感组件，但重写标签页条这类庞大而成熟的界面层，则是跨度大得多的一步。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.chromium.org/chromium-os/developer-library/guides/views/intro/">Views (Chromium UI Framework)</a></li>
<li><a href="https://new.chromium.org/developers/webui/">Creating Chrome WebUI Interfaces - new.chromium.org</a></li>
<li><a href="https://github.com/chromium/chromium/blob/main/chrome/browser/ui/views/tabs/tab_strip.cc">chromium/chrome/browser/ui/views/tabs/tab_strip.cc at main ...</a></li>

</ul>
</details>

**标签**: `#rust`, `#chrome`, `#chromium`, `#browser-ui`, `#systems-programming`

---

<a id="item-14"></a>
## [OpenAI Codex Cloud 支持在 iPhone 上直接构建并预览 iOS 应用，无需配置 Xcode](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 7.0/10

12 月 28 日，OpenAI Developers 宣布用户现在可以直接在 iPhone 上通过 Codex Cloud 构建并预览 iOS 应用，全程无需配置 Xcode。演示中输入“给 iOS 游戏加上后空翻”后，模型自动修改了 Tricks.swift 并新增了可在半空中点按的 Flip 按钮，预览画面实时显示在对话旁边。 这标志着智能体编码正式延伸到手机端，开发者和非开发者都能直接在 iPhone 上为 iOS 应用做原型，Xcode 工具链不再是入门门槛。它把 Codex Cloud 的能力从桌面工作流扩展到移动场景，让验证一个应用想法只需一句话。 Codex Cloud 在 OpenAI 托管的计算机上运行任务，环境可以从桌面端、网页端或移动端启动和继续，应用预览则在浏览器中渲染。不过，若要将应用真正安装到设备上仍需借助 Mac 进行签名和部署，因此目前更像是“预览—迭代”的工作流，而非 Xcode 的完整替代品。

telegram · zaihuapd · Dec 29, 02:35

**背景**: Codex Cloud 是 OpenAI 提供的云端编码智能体服务：用户只需描述任务，智能体便会在预先准备、可复用的沙箱环境中执行，用户可以在网页端、移动端或桌面端查看改动并持续迭代。而 iOS 开发传统上需要一台装有 Xcode 的 Mac 来编译、预览和安装应用，这让许多轻度用户或仅有手机的用户难以涉足 iOS 开发。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://help.openai.com/en/articles/20001545-using-codex-cloud">Using Codex Cloud - OpenAI Help Center</a></li>
<li><a href="https://thenextweb.com/news/openai-codex-cloud-iphone-apps-without-xcode">OpenAI’s Codex can now preview iPhone apps in a ... - TNW</a></li>
<li><a href="https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/">Codex Cloud lets you preview iPhone apps without a Mac - 9to5Mac</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#Codex`, `#AI coding agents`, `#iOS development`, `#developer tooling`

---

<a id="item-15"></a>
## [摩尔线程发布夸娥 3.0 十万卡智算集群，支持 10 万亿参数 AI 训练](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 7.0/10

12 月 29 日，摩尔线程在 MUSA 开发者大会·2026（MDC 2026）上正式发布夸娥 3.0 十万卡超级智算集群，官方称其 AI 算力达 240 EFLOPS、系统内存 25PB、存储 350PB，可支持 10 万亿参数以上的模型训练。同期还发布了 AI 训练套件，包含训练诊断工具 KUAE Insight、性能仿真工具 SimuMax 等，并支持强化学习常用框架。 这是国产 GPU 厂商在算力规模上的一次重要跃升：十万卡集群与 10 万亿参数训练能力，意味着摩尔线程的路线图已直接对标 NVIDIA 级别的算力基础设施，对中国依托国产芯片构建前沿模型训练能力具有意义。随附的诊断与仿真工具也切中了实际痛点——超大规模集群只有在运维方能够定位并解决拖尾与利用率损失时，才真正可用。 该集群采用十万卡单体液冷超节点设计，官方称系统功率约 185MW、运行稳定性在 95% 以上。上述数据均由厂商自行公布，尚未经过独立验证，公告中也未披露基准测试成绩、互联拓扑结构或交付时间表。

telegram · zaihuapd · Dec 29, 04:22

**背景**: 夸娥（KUAE）是摩尔线程的智算中心全栈解决方案，最早于 2023 年 12 月发布，是依托国产全功能 GPU（MTT S5000）与自主研发的 MUSA 统一系统架构构建的大规模算力集群。早期平台由夸娥计算集群、KUAE Platform 集群管理平台和 KUAE ModelStudio 大模型服务平台组成，面向万亿参数大模型训练。此类超节点架构通常采用无风扇全液冷机柜与正交无背板互联，单柜可部署约 128 张 GPU，并支持弹性扩展至十万卡级规模。在这种规模下，真正的工程难题是网络互联、访存效率、供电与散热以及容错能力，而不是加速卡的数量本身。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.mthreads.com/product/KUAE">MTT KUAE | 智算中心全栈解决方案 | 摩尔线程</a></li>
<li><a href="https://baike.baidu.com/item/KUAE（夸娥）智算中心/63862920">KUAE（夸娥）智算中心 - 百度百科</a></li>
<li><a href="https://news.qq.com/rain/a/20261229A088YT00">摩尔线程发布夸娥3.0十万卡超级智算集群：支持10万亿参数AI训练</a></li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#GPU clusters`, `#Moore Threads`, `#large-scale AI training`, `#China AI`

---