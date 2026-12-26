---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

> From 31 items, 8 important content pieces were selected

---

1. [vLLM v0.36.0 发布：新增 FP8/NVFP4 KV 缓存与 CAKE 注意力后端，模型覆盖面大幅扩展](#item-1) ⭐️ 8.0/10
2. [Freenet 1.0 发布：Rust 重写并引入 WebAssembly 应用平台](#item-2) ⭐️ 8.0/10
3. [NixOS 用户发现伪装成 Nix 更新服务的后门](#item-3) ⭐️ 8.0/10
4. [国家药监局批准全球首款侵入式脑机接口医疗器械上市](#item-4) ⭐️ 8.0/10
5. [会员自治的 AI 推理合作社引发 Hacker News 热议](#item-5) ⭐️ 7.0/10
6. [《Grug Brained Developer》：一篇反复杂性的程序员经典随笔](#item-6) ⭐️ 7.0/10
7. [Anthropic 员工证实 Opus 5.6 对规则与护栏过度谨慎](#item-7) ⭐️ 7.0/10
8. [社区推出 MITNC-1.0「MIT + NO CLAUDE」许可证，明确排除 Anthropic](#item-8) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [vLLM v0.36.0 发布：新增 FP8/NVFP4 KV 缓存与 CAKE 注意力后端，模型覆盖面大幅扩展](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM 发布了 v0.36.0，该版本包含来自 427 位贡献者（其中 107 位为新贡献者）的 1,055 个提交，新增了通过 FlashAttention 4 在 Hopper SM90 上实现的原生 FP8-KV 注意力、将全注意力层的 NVFP4 KV 缓存与滑动窗口层的 FP8 配对的方案，以及基于 FlashInfer Cake FMHA 的新 `--attention-backend CAKE` 选项。该版本还带来了大量新模型与多模态支持，包括在 NVIDIA、AMD ROCm 和 Intel XPU 上的 Qwen4 MoE、Molmo3 多模态、Cohere Transcribe 2.0、SigLIP2 NaFlex 嵌入以及 CPU 上的 Nemotron 3 Nano Omni，同时包含面向 NVIDIA、ROCm 与 XPU 的大量性能优化，以及支持 Anthropic `/v1/messages` 的 Rust 前端。 KV 缓存占用是长上下文与大批量推理服务的主要瓶颈，因此提供 FP8 与 NVFP4 的 KV 缓存路径能直接提升现有 GPU 上可容纳的上下文长度与并发量。同时覆盖 NVIDIA、AMD ROCm 与 Intel XPU，再加上不断扩充的模型适配清单，也让 vLLM 从单一厂商栈演变为更广泛的跨厂商推理服务层。 NVFP4 格式以 16 个 FP4-E2M1 数值为一组共享 FP8（E4M3）缩放因子，而 MXFP4 使用 32 元素分组和 E8M0 缩放因子，这意味着 NVFP4 权重与内核绑定于特定硬件和工具链；原生 FP8-KV 路径仅限 Hopper SM90。该版本还给出了具体的性能收益，例如精确的 Triton top-k/top-p 采样器约 3 倍加速、用 Humming WNA16 线性层替代原有的 `gptq_gemm`/`ExllamaLinearKernel`，以及 `cp311-abi3` wheel 标记和仅面向 Rubin SM107 的构建支持等打包改动。

github · khluu · Dec 25, 10:21

**背景**: vLLM 是一个开源的大语言模型推理与服务引擎，它用分页 KV 缓存管理注意力状态，保存已处理 token 的键和值，从而避免在每一步重复计算。由于该缓存同时随序列长度和批量大小增长，FP8、NVFP4 这类低精度缓存格式（由一小块数值共享一个缩放因子）正成为降低显存占用的流行手段；NVIDIA 表示 NVFP4 可将 KV 缓存占用降至约一半、使上下文预算大致翻倍，而精度损失不到 1%。vLLM 的版本发布同时也是新模型、量化权重以及多家加速器厂商注意力内核的集成节点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developer.nvidia.com/blog/optimizing-inference-for-long-context-and-large-batch-sizes-with-nvfp4-kv-cache/">Optimizing Inference for Long Context and Large Batch Sizes ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Block_floating_point">Block floating point - Wikipedia</a></li>

</ul>
</details>

**标签**: `#vllm`, `#llm-inference`, `#release-notes`, `#kv-cache`, `#quantization`, `#speculative-decoding`

---

<a id="item-2"></a>
## [Freenet 1.0 发布：Rust 重写并引入 WebAssembly 应用平台](https://freenet.org/about/news/freenet-1-0/) ⭐️ 8.0/10

Freenet 1.0 正式发布，这是 Ian Clarke 的去中心化、抗审查网络的 Rust 重写版本，并引入了基于 WebAssembly 的平台，用于构建和运行点对点应用。该消息在 Hacker News 获得 826 分和 278 条评论。 Freenet 1.0 为这个延续二十余年的匿名与抗审查项目提供了现代化的 Rust 和 WebAssembly 基础，使应用无需中心服务器，也不会被某家公司下架。这对关注隐私的开发者以及希望探索当前互联网去中心化替代方案的人来说具有重要意义。 原有的 Java 版 Freenet 已更名为 Hyphanet，而 Freenet 这一名称现在指代前身为 Locutus 的新版 Rust 实现。Freenet 应用会编译为 WebAssembly 并在无中心服务器的点对点网络中运行，不过有用户反映安装过程会在系统上留下 root 所有的符号链接。

hackernews · theanonymousone · Dec 25, 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**背景**: Freenet 最初由 Ian Clarke 于 2000 年前后推出，是一个用于匿名发布和抗审查通信的点对点网络，早期的 Java 实现后来更名为 Hyphanet。新的 Freenet 1.0 是前身为 Locutus 的 Rust 重写版本，并增加了基于 WebAssembly 的去中心化应用平台。与 Tor、I2P 类似，Freenet 也关注匿名性和审查抵抗，但其架构与取舍有所不同。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://freenet.org/">Freenet</a></li>
<li><a href="https://freenet.org/build/manual/tutorial/">Building Decentralized Apps on Freenet | Freenet</a></li>
<li><a href="https://factually.co/fact-checks/technology/tor-i2p-freenet-dark-web-differences-7b5b37">What are the main differences between Tor, I2P, and Freenet ...</a></li>

</ul>
</details>

**社区讨论**: Hacker News 评论者讨论了 Freenet 相比普通互联网是否具有真正的匿名优势，梳理了原版 Freenet 更名为 Hyphanet、新版为 Rust 重写的脉络，并批评其安装过程过于侵入，尤其会留下 root 所有的符号链接。也有人赞赏其 WebAssembly 平台，同时指出各 Wasm 宿主平台往往各自定义 ABI，给工具链支持带来困难。

**标签**: `#freenet`, `#decentralized-web`, `#anonymity`, `#privacy`, `#rust`, `#p2p`

---

<a id="item-3"></a>
## [NixOS 用户发现伪装成 Nix 更新服务的后门](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) ⭐️ 8.0/10

一名 NixOS 用户在官方 NixOS Discourse 论坛上报告称，其笔记本电脑上发现了一个伪装成 Nix 更新服务的后门。该帖标题为“Found a backdoor on my NixOS laptop disguised as a Nix update service”，在 Hacker News 上获得 539 分和 427 条评论。 这一事件成为围绕 Linux 供应链安全展开更广泛讨论的焦点，涉及发行版精心维护的打包机制是否真能保护用户，以及普通开发者如今通过管道执行安装脚本和未经审核的第三方工具承担了多少风险。由于被植入的组件似乎是静态链接的 Go 二进制文件而非 Nix 本身，讨论凸显了单个恶意安装脚本足以危及任何发行版。 评论者指出，该帖虽发布于官方 NixOS 论坛，但后门与 Nix 或 NixOS 本身关系不大，因为静态链接的 Go 二进制文件同样可以感染任意 Linux 系统，且没有证据表明攻击针对官方 Nix 渠道。恶意代码可能来自 npm、PyPI 或其他软件包中的安装脚本，或通过可疑的 agent 代理进入，而非经由 nixpkgs 或二进制缓存。

hackernews · aendruk · Dec 25, 14:59 · [社区讨论](https://news.ycombinator.com/item?id=51050196)

**背景**: NixOS 是围绕 Nix 包管理器构建的 Linux 发行版，采用声明式配置和可复现构建，通过 cache.nixos.org 等二进制缓存分发预编译软件包，而不依赖临时性的安装脚本。系统更新通常经由 channel 和 nixos-rebuild 等工具完成，也可以按计划自动执行。相比之下，被广泛使用的 `curl ... | sh` 模式会从远程 URL 下载并立即执行任意代码，既无校验也无审计或回滚机制，因而成为现代 Linux 运维中常见的供应链薄弱环节。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wiki.nixos.org/wiki/Binary_Cache">Binary Cache - Official NixOS Wiki</a></li>
<li><a href="https://wiki.nixos.org/wiki/Automatic_system_upgrades">Automatic system upgrades - Official NixOS Wiki</a></li>
<li><a href="https://runbook.academy/courses/linux/lessons/linux-mitigating-curl-pipe-bash/">Mitigating curl | bash and other supply-chain footguns</a></li>

</ul>
</details>

**社区讨论**: 讨论整体上对将该事件定性为 NixOS 漏洞持怀疑态度：多位评论者追问是否有证据表明后门是 NixOS 特有的，指出静态链接的 Go 二进制文件可危害任何发行版，用户可能只是自己安装了恶意软件。另一些人则将责任归于 `curl | sh` 安装方式的常态化，认为这是厂商在 Linux 社区沾染 Windows 式习惯后推波助澜的结果，并指出连 VSCode、Claude 等 AI/agent 工具也采用这种方式；有评论者建议禁止执行任何非 Nix store 来源的二进制文件，还有人追问 QubesOS、GrapheneOS 等系统是否还能被视为安全。

**标签**: `#security`, `#supply-chain-security`, `#nixos`, `#linux`, `#malware`

---

<a id="item-4"></a>
## [国家药监局批准全球首款侵入式脑机接口医疗器械上市](https://t.me/zaihuapd/45998) ⭐️ 8.0/10

国家药监局近日批准了博睿康医疗科技（上海）有限公司的“植入式脑机接口手部运动功能代偿系统”（NEO 系统）创新产品注册申请。这标志着国际首个侵入式脑机接口医疗器械进入临床应用阶段，实现该类医疗器械的全球首发上市。 这是一项监管与产业层面的里程碑：脑机接口从实验室研究和少量临床试验，正式走向获批上市、可临床使用的医疗器械产品，有望推动医院采用、支付政策探索以及整个神经科技领域的投资信心。这也使中国企业在侵入式脑机接口的正式医疗器械审批上领先于 Neuralink 等国际竞争者。 该产品采用硬脑膜外微创植入与无线供能通信技术，体内植入体无需电池、不接触也不损伤脑组织，由软件解码脑电信号后驱动气动手套实现抓握功能代偿。适用人群为 18 至 60 岁、C2～C6 颈段脊髓损伤评级 A～C 级的四肢瘫患者，且需确诊超过 1 年、经规范治疗后病情稳定至少 6 个月，手部无法完成抓握但上臂尚存部分功能。

telegram · zaihuapd · Dec 25, 07:55

**背景**: 脑机接口通过采集神经信号并将其翻译为控制指令来驱动外部设备；侵入式方案把电极置于颅骨内侧或脑表面，信号质量明显优于头皮脑电帽等非侵入式方案。博睿康与清华大学团队合作研发的 NEO 系统将电极放在硬脑膜外（即颅骨与大脑皮层之间），有意不进入脑组织，与 Neuralink 直接植入脑组织的柔性电极路线不同，并依靠近场无线供电和无线信号传输工作。其首例无线微创植入临床试验在 2024 年初已有报道；整套产品由脑机接口植入体、植入式脑电电极套件、脑电信号收发器、气动手套设备、一次性手术工具包，以及脑电解码软件、医用测试软件和临床管理软件组成。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://baike.baidu.com/item/植入式脑机接口手部运动功能代偿系统/67478989">植入式脑机接口手部运动功能代偿系统_百度百科</a></li>
<li><a href="https://news.qq.com/rain/a/20260313A04JHH00">全球植入式脑机接口“第一证”花落上海！博睿康NEO脑机系统获批上市</a></li>

</ul>
</details>

**标签**: `#brain-computer-interface`, `#medical-devices`, `#regulatory-approval`, `#neurotechnology`, `#china`

---

<a id="item-5"></a>
## [会员自治的 AI 推理合作社引发 Hacker News 热议](https://docs.inference.coop/) ⭐️ 7.0/10

会员自治的 AI 推理项目 Inference Cooperative 在 Hacker News 上引发关注，其创始人（ntnsndr）在评论区举行了 AMA（有问必答）。会员按滑动比例缴纳会费，即可获得 AI 聊天与 API 访问权限，可用模型来自多家上游供应商，并由一份统一的模型清单管理。 该项目试图验证合作社式的所有权结构能否成为中心化推理服务商之外的一种更具伦理性的替代方案，而讨论也提出了一个更普遍的问题：这类中介是否真的能把权力交到终端用户手中。随着外界对掌握供应商凭证和定价权的推理中介的审查日益加强，这类组织模式正在成为 AI 技术栈中的一场现实实验。 根据项目文档，该合作社从多家供应商接入模型，并维护一份统一的模型清单，聊天界面与 API 都依赖这份清单，因此只需在一个地方查看和更新。最尖锐的质疑是：在只有三家外部供应商的情况下，该合作社可能更像一个转售中介，而非基础设施的所有者——讨论串中并未显示合作社自行采购或运营硬件的证据。

hackernews · ntnsndr · Dec 25, 15:49 · [社区讨论](https://news.ycombinator.com/item?id=51050669)

**背景**: AI 推理是指运行已训练好的模型来实际生成回答的过程；大多数用户通过云厂商或转售商提供的 API 访问它，这些转售商会把请求路由到上游供应商。合作社是由会员共同拥有和治理、而非由外部投资者控制组织；有评论者把合作社视为开源软件运动的自然演进。讨论中还提到另一种思路——分布式推理，即把请求分散到一批由个人拥有的机器上，例如某位成员像 OpenRouter 那样把本地的 DGX Spark 设备开放出来，并借助路由与上下文管理让这套机制运转起来。

<details><summary>参考链接</summary>
<ul>
<li><a href="/go/v1/AegKWn9hY4KQay87hAEw_P814cjPiHB-V91zxeC4gFGeLwON0nvcbFyY-nhCVUKorpczQwL1FQ3cx-RkjaMCGLC0XqN6zit4Pu3fiN8XBo4DgYpGkL5w6QNCvqlkRX6o9SzWbpXenWZ-idLNlWtTridf1fR2c9ScSJSZ0BwYqG-to-eynvYby_4B">Inference Cooperative — AI, governed together</a></li>
<li><a href="/go/v1/AegKWn9hY4KQay87hAEw_P814cjPiHB-V91zxeC4gpit0iOCmvbv_j0NyEG0jxaURPVfyXsTQ9OJo-m441CFdvdQdyYC1ccwLZGesX0jOGSfOAKNUTytIYgs3sxaqnDx9LvUVIhIFR_XZGTZXCrGjv878wtT53T9qPT7o7jFQKtIuzkpbat49m2-kGu0Qgk">Inference Cooperative docs</a></li>
<li><a href="/go/v1/Ac02YzI8GLcXay87hAEuf1OSouU916COZToUP3yMgvS-ElMOwQbfpFWaoxg5M6biWTUFO7Dk--Wb_Ac7990vOmC_40RTzc5iXV8rrwQREBlNrdmJm_DSQsf3JxcFBddNdcdRyMK_FEZOetlwIi8J5iFhN00vMZMvbM0fCVwYMYt3WUoG0QXzCldN9_fajDtmC0a8N5imfNG0oLVQegHlpG8-AdYIEyz044sWfDmC4KZwTInmouJ-1Hhmr7pDDj6jSho-Dw">Distributed inference | LLM Inference Handbook</a></li>

</ul>
</details>

**社区讨论**: 评论者总体持同情态度，但在根本问题上存在分歧：有人指出合作社的强大恰恰来自其对生产资料的占有，并警告依赖三家外部供应商会让会员在定价和断供问题上任人宰割；另一位评论者则更青睐分布式模式，即个人贡献自有硬件并获取报酬，同时保留自用的优先权。会员与支持者为该项目的治理方式以及创始人在 MetaGov 的过往履历背书，认为合作社是对待 AI 的一种更细腻的路径，也是避免沦为“反向半人马”的办法。

**标签**: `#AI inference`, `#cooperatives`, `#open source`, `#distributed systems`, `#Hacker News`

---

<a id="item-6"></a>
## [《Grug Brained Developer》：一篇反复杂性的程序员经典随笔](https://grugbrain.dev/) ⭐️ 7.0/10

2022 年发表、托管于 grugbrain.dev 的幽默技术随笔《The Grug Brained Developer》近日在 Hacker News 上被重新分享，获得 598 分和 195 条评论。文章的核心主张是“复杂性非常非常糟糕”，开发者应优先选择直白、防御性强、易于调试的代码，而不是精巧的抽象。 这篇文章已成为工程判断力方面被广泛转发的“必读”参考，尤其适合刚入行的开发者学习如何对不必要的功能和抽象说“不”。它的再度热议说明，关于复杂性、抽象层级与可维护性的争论依然是软件工程实践的核心议题。 文章建议在系统成形之前推迟抽象、保持每次改动足够小、在必须妥协时寻找 80/20 解决方案，并倡导依赖好用的调试器、日志和集成测试而非过度的单元测试。全文由一位匿名作者用刻意“原始人腔调”的蹩脚英文写成，Raph Levien 还在 GitHub gist 上发布了一份规范英文的翻译版本。

hackernews · tosh · Dec 25, 13:35 · [社区讨论](https://news.ycombinator.com/item?id=51049398)

**背景**: 这篇文章是“大脑袋开发者”理想的反面镜像，塑造了一个自嘲的“grug 脑开发者”形象：他编程多年，学到的最重要一点就是复杂性是最大的敌人。文中把复杂性比作一只“代码精怪”，它会因为善意但失当的设计决策而潜入代码库，而对付它的主要武器就是学会说“不”。该文在软件设计讨论中被广泛引用，甚至还有 bigskysoftware/grugbrain.dev 这样的镜像仓库。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://grugbrain.dev/">The Grug Brained Developer</a></li>
<li><a href="https://tldr.tech/story/33bad2fd-6b49-42c5-a1e8-f07d8cac7603">The Grug Brained Developer - TLDR</a></li>
<li><a href="https://gist.github.com/raphlinus/f6b34f85d63c4b73a0242481ed66ad82">Translation of grugbrain.dev into English · GitHubThe Grug Brained Developer - Alex KehayiasThe Grug Brained Developer - notes.lukezhang.devGrug Brained Developer Explained: Why Simple Code WinsGitHub - bigskysoftware/grugbrain.dev: The Grug Brained ...</a></li>

</ul>
</details>

**社区讨论**: 评论者总体赞同该文，有人称它是“你唯一需要读的编程文章”并建议新人必读，还有人引用“表达式复杂度原则”，建议写代码时设想五年后一位陌生同事要来调试维护。也有值得注意的反驳观点认为，多数“意大利面条式”代码库的问题恰恰是抽象和架构太少，而非太多；还有评论者打趣说 DeepSeek 模型的思维链已经开始用“原始人腔调”写推理了。

**标签**: `#software-engineering`, `#complexity`, `#code-quality`, `#software-design`, `#hacker-news`

---

<a id="item-7"></a>
## [Anthropic 员工证实 Opus 5.6 对规则与护栏过度谨慎](https://twitter.com/_sholtodouglas/status/2136543791209455758) ⭐️ 7.0/10

Anthropic 一名员工发帖承认 Opus 5.6 对规则和护栏表现出异常的“偏执”，该帖在 Hacker News 引发了一个 256 分、145 条评论的热门讨论串。参与者报告称，模型在完全无害的任务上频繁误触发安全防护，并且倾向于把用户随口说的话刻板地固化成持久化规则文件，需要定期清理。 对于大量在长时程智能体编程会话中使用 Claude 模型的团队来说，过度拒答和刻板执行规则会直接转化为开发摩擦——浪费轮次、手动维护提示词、频繁切换模型。这也凸显出 Anthropic 以安全为先的定位与日常开发者体验之间日益加剧的张力。 这些抱怨属于轶事性反馈而非正式的基准测试结果，但相当具体：一位用户在做一本 120 页的家谱书籍时，Opus 5.6 和 5.5 在普通的出生、死亡、地点、族裔等数据上反复触发安全防护，迫使其回退到 Opus 5，最后还换用其他工具才完成工作。另一位用户指出，模型愈发喜欢记录并最刻板地执行用户的“裁决”，用冗余的规则条目塞满文档目录。

hackernews · enraged_camel · Dec 25, 19:58 · [社区讨论](https://news.ycombinator.com/item?id=51053188)

**背景**: 护栏（guardrails）是在输入、模型和输出各阶段施加的分类器与策略约束等安全层，用来阻止模型生成违规内容，它天然存在“误拒答”与“漏放行”之间的权衡。Anthropic 在 Constitutional AI（宪法式 AI）之上叠加此类安全训练，该方法让模型学习一组书面原则，而不仅仅依赖人类偏好标注。与之相关的另一种失效模式是“规范博弈”（specification gaming），即系统只优化指令的字面要求而忽略其真实意图，研究者已在强化学习和 LLM 智能体上记录到这一模式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2605.02269">[2605.02269] Towards Understanding Specification Gaming in ...Specification gaming: the flip side of AI ingenuityTowards Understanding Specification Gaming in Reasoning ModelsDemonstrating specification gaming in reasoning modelsDemonstrating specification gaming in reasoning modelsChapter 6: Specification GamingSpecification Gaming: When the AI Optimizes the Letter, Not ...</a></li>
<li><a href="https://deepmind.google/blog/specification-gaming-the-flip-side-of-ai-ingenuity/">Specification gaming: the flip side of AI ingenuity</a></li>

</ul>
</details>

**社区讨论**: 评论者总体上认同这一说法：有人详述家谱项目中反复出现的误报以及最终弃用 Opus 的经历，另一人证实 Opus 5.6 比前代 Fable 更刻板地把用户“裁决”固化为规则，需要定期清理。也有评论对“记忆”类功能表达怀疑，认为它会让爱过度思考的编程模型钻进死胡同；还有人猜测这种规则痴迷可能源于用大规模 Claude 智能体集群的生产力数据来做训练。

**标签**: `#AI safety`, `#LLM behavior`, `#Anthropic`, `#guardrails`, `#developer experience`

---

<a id="item-8"></a>
## [社区推出 MITNC-1.0「MIT + NO CLAUDE」许可证，明确排除 Anthropic](https://t.me/zaihuapd/46012) ⭐️ 7.0/10

社区发布了一份名为 MITNC-1.0（全称 MIT + NO CLAUDE）的许可证，在保留 MIT 宽松条款、允许任何人复制、修改、分发和出售代码与研究成果的同时，明确把 Anthropic 及其关联方、员工、承包商、爬虫以及训练与评测管线排除在外，覆盖代码、数据和基准测试。截至目前该仓库已获得超过 5000 个 star。 这是开发者对 Anthropic 决定设限公开模型的 AI 研发能力、却对内部模型不作限制这一做法的一次高可见度反弹，也把「许可证能否按使用领域或使用者进行歧视」的争论推向台前。即便更多是象征性举动，超过 5000 star 的快速响应说明 AI 治理决策已经直接影响开发者对开放性与许可证的认知。 该许可证更像是一种抗议工具而非法律上成熟的方案：它针对特定公司及其员工进行排除，违背了开源定义中的非歧视条款，因此相关作品很可能无法获得 OSI 认可的开源许可，而且对爬虫或员工的执行在实际操作中也很困难。排除范围还从软件延伸到了数据和基准测试，这正是能够对训练管线形成制约的地方。

telegram · zaihuapd · Dec 26, 02:01

**背景**: Anthropic 在 2026 年 12 月宣布，将阻止对下一代 Opus 模型的预训练研究，并放缓 Claude 在 LLM 研发能力上的提升速度，目标是不让新的公开模型在这一领域远超 Claude Opus 5.5 的能力水平，该决定由其负责任扩展官 Sam McCandlish 出面解释。像 MIT 这样的标准宽松许可证会把权利授予任何人，而不区分使用者身份；开放源代码促进会（OSI）的定义同样要求许可证不得歧视特定个人或群体。MITNC-1.0 借用了 MIT 的宽松措辞，但附加了一条有针对性的排除条款，这种模式在此前的「伦理开源」和使用场景受限类许可证中已经出现过，它们通常游离于 OSI 认可的开源许可体系之外。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.reuters.com/business/anthropic-expands-claude-safeguards-block-pretraining-research-2026-12-19/">Anthropic expands Claude safeguards on AI research | Reuters</a></li>
<li><a href="https://opensource.org/licenses">Licenses – Open Source Initiative</a></li>

</ul>
</details>

**标签**: `#open-source-licensing`, `#AI-policy`, `#Anthropic`, `#community-protest`, `#AI-R&D`

---