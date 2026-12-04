---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> From 39 items, 17 important content pieces were selected

---

1. [Chrome 计划于 2027 年停止信任 ECDSA P-256 的 CA 密钥](#item-1) ⭐️ 8.0/10
2. [工程师离开大厂，独自用 AI 编码智能体打造物理引擎](#item-2) ⭐️ 8.0/10
3. [Sebastian Raschka 分析开源权重模型落后闭源前沿模型多远](#item-3) ⭐️ 8.0/10
4. [Noema 文章警告：生成式 AI 正在累积“智识债务”](#item-4) ⭐️ 8.0/10
5. [Cloudflare 承诺到 2027 年实现全面后量子加密](#item-5) ⭐️ 8.0/10
6. [Qwen 发布 Qwen4-35B-A3B：面向本地推理的稀疏 MoE 模型](#item-6) ⭐️ 8.0/10
7. [Tailscale v1.106 为其 WireGuard 网状 VPN 引入抗量子密钥交换](#item-7) ⭐️ 8.0/10
8. [MiniMax-M4：2.74 万亿参数的开源原生多模态 MoE 模型](#item-8) ⭐️ 8.0/10
9. [OpenEuroLLM 发布 Prelude 9B：完全开源的 Apache 2.0 模型](#item-9) ⭐️ 8.0/10
10. [亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 与 Oracle 联合支持美国后量子密码指导](#item-10) ⭐️ 8.0/10
11. [Superlogical 正式发布 Rex：跨平台终端，支持移动端与 AI 智能体](#item-11) ⭐️ 7.0/10
12. [748B DeepSeek-v4.1-Flash 在单张 RTX 4090 上原样运行](#item-12) ⭐️ 7.0/10
13. [以太坊应急预案：量子危机下通过硬分叉抢救用户资金](#item-13) ⭐️ 7.0/10
14. [OpenAI 被曝融资未达标，AI 泡沫争论升温](#item-14) ⭐️ 7.0/10
15. [英伟达 CEO 黄仁勋就中国业务在参议院接受质询](#item-15) ⭐️ 7.0/10
16. [谷歌发布 Gemini 4 Neon，主打编程智能体与科研工作流](#item-16) ⭐️ 7.0/10
17. [工信部拟制定强制性伦理国标，禁止人形机器人诱导用户情感依赖](#item-17) ⭐️ 7.0/10

---

<a id="item-1"></a>
## [Chrome 计划于 2027 年停止信任 ECDSA P-256 的 CA 密钥](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Google Chrome 宣布，自 2027 年 3 月 15 日起，将不再信任使用 ECDSA P-256（secp256r1）的证书颁发机构（CA）密钥。该政策被定位为保障 HTTPS 连接安全的一部分，并推动整个证书生态转向其他曲线以及具备抗量子能力的新算法。 CA 密钥几乎是所有 HTTPS 连接的信任根基，因此 Chrome 改变所接受的算法，将迫使证书颁发机构与站点运营方按固定时间表轮换或重新签发根证书和中间证书。由于 Chrome 在浏览器市场占据主导地位，其信任决策实际上会成为整个公共 PKI 的硬性要求，其他浏览器往往也会跟进。 官方公布的弃用日期为 2027 年 3 月 15 日，且针对的是 P-256 这一具体曲线，而非所有椭圆曲线密码学，因此更强的曲线和更新的混合方案成为迁移方向。围绕该变更的讨论与后量子迁移紧密相关，浏览器厂商正逐步收敛到 X25519MLKEM768 这类混合密钥交换方案。

hackernews · arwt · Dec 4, 05:16 · [社区讨论](https://news.ycombinator.com/item?id=50756729)

**背景**: 证书颁发机构（CA）是签发数字证书的实体，证书将公钥与某个身份绑定，对应的私钥由持有者保密保存，而浏览器内置可信 CA 根密钥库。ECDSA P-256（又称 secp256r1）是 NIST 标准化的椭圆曲线，长期是 TLS 终端证书和 CA 密钥中最广泛使用的签名算法之一。后量子迁移是整个行业从可能被足够强大的量子计算机攻破的经典算法，转向抗量子算法的过程，通常以混合模式部署，使攻击者必须同时攻破经典算法和后量子算法。Chrome 的这一决定意味着运营方必须在 2027 年截止日期前用不同算法重新签发证书，CA 也需生成新密钥。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Certificate_authority">Certificate authority - Wikipedia</a></li>
<li><a href="https://grokipedia.com/page/Post-Quantum_Cryptography_Migration">Post-Quantum Cryptography Migration</a></li>

</ul>
</details>

**社区讨论**: 评论整体质量较高，但在动机上存在分歧：一些人将此举视为 ECC 出现实质性削弱的证据，并引用 Bruce Schneier 博客的更新称有可靠消息源表示 P-256 已被“攻破”；另一些人则强调密码学家所说的“攻破”与实际的实用化破解不是一回事，具体细节至关重要。有人指出 Mozilla 也发布了 Firefox 相应的后量子迁移文章，并追问为何浏览器都收敛到混合方案 X25519MLKEM768，而不是 NSA 推荐的 P-384/MLKEM-1024 组合，认为数据包 MTU 等实际限制可能是原因之一；还有人好奇该限制是只针对 secp256r1，还是也涵盖 secp256k1 等曲线。

**标签**: `#HTTPS`, `#TLS`, `#cryptography`, `#Chrome`, `#post-quantum`

---

<a id="item-2"></a>
## [工程师离开大厂，独自用 AI 编码智能体打造物理引擎](https://drawsolve.com/blog/building-with-ai) ⭐️ 8.0/10

一位拥有 23 年硬件经验的机械工程师今年 4 月离开大厂，借助 LLM 编码智能体在 1000 多次会话中，以约 30 万行代码独立构建了一个第一性原理工程物理引擎，这也是他第一个真正的软件项目。他表示，更新的前沿模型（文中称为“Fable 5.2”和“Carbon 4”）让他耗时五个月、共 89 步的无状态流水线大部分过时，于是他将其压缩到 15 步，删除了约 10 万行代码，同时让引擎在新领域表现更强。 这是一个具体且少见的量化一手案例，说明快速进步的前沿模型如何让精心设计的智能体脚手架失效——这是每个使用编码智能体的团队都要面对的架构问题。它也折射出职业路径的变化：一位硬件工程师借助 AI，独自交付了规模可观的软件产品，而无需依赖团队。 其架构做了职责切分：LLM 只负责构造符号残差方程 R(x) = 0，所有数学计算和目标求解都由一个独立的确定性求解器完成，从而限制了智能体偏离的程度。项目配套的测试套件规模约为产品代码的 75%；作者也说明这只是单个轶事性构建，并非经过基准测试的结果。

hackernews · James_Stryker_D · Dec 4, 00:55 · [社区讨论](https://news.ycombinator.com/item?id=50754860)

**背景**: 编码智能体是由 LLM 驱动的系统，能够规划和执行多步骤软件任务，开发者常用“脚手架”（即约束与校验智能体工作的固定步骤流水线）来包裹它们。物理引擎是通过求解运动方程来模拟物理行为的软件；求解器是寻找满足这些方程的数值的程序，而确定性求解器对相同输入给出完全相同的结果，这对可复现的仿真很重要。作者的方法借鉴了工程实践：不让模型直接做算术，而是让模型写出方程，再由传统求解器来求解。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Residual_(numerical_analysis)">Residual (numerical analysis) - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Newton_Game_Dynamics">Newton Game Dynamics - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 这条 HN 讨论有 300 多条评论，基本认同作者关于“心智负担”的说法，多位实践者表示智能体开发并非更轻松，而是持续不断的艰难取舍。也有人反驳“白费功夫”的说法，认为原有脚手架正是后续智能体能够成功的上下文基础；还有一位资深开发者认为，测试臃肿、不必要的复杂度等问题更多源于作者缺乏软件经验，而非 AI 本身。

**标签**: `#ai-coding-agents`, `#llm-engineering`, `#software-architecture`, `#physics-engine`, `#career-transition`

---

<a id="item-3"></a>
## [Sebastian Raschka 分析开源权重模型落后闭源前沿模型多远](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

机器学习教育者 Sebastian Raschka 发表博客文章《How far behind are open-weight models?》，试图量化开放权重模型与闭源前沿模型之间的性能差距。该文登上 Hacker News 首页，获得约 690 分和 554 条评论。 开源与闭源之间的差距，是每一个要在「下载模型自部署」和「付费调用 API」之间做选择的团队最关心的问题，也影响着对开源 AI 生态的投入。一位口碑良好的教育者的解读加上大量一线从业者的讨论，为判断旧模型或开源模型是否「够用」提供了共同的参照系。 该分析主要基于基准测试分数，而评论者指出，模型为了刷榜而「针对基准优化」（benchmax）的现象越来越普遍。也有读者质疑文章给出的落后时长估计，认为真实差距更接近 6 至 7 个月，并指出西方实验室自身的性能提升速度最近也在加快。

hackernews · ModelForge · Dec 3, 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**背景**: 开放权重模型指训练好的参数可以下载、本地运行或微调的模型（例如 Llama 系列），而闭源模型只能通过 API 访问，如 GPT、Claude 等。由于开放发布的模型通常晚于最新的专有系统，社区会用「落后几个月」这样的时间差来描述差距，通常通过对比 MMLU 或编程、数学等标准化基准的得分来估算。这一时间差至多只是粗略的近似，因为基准衡量的是狭窄能力，而非真实场景下的实用程度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openk3.org/blog/open-weight-vs-closed-weight-models">Open Weight vs Closed-Weight Models: Key Differences</a></li>
<li><a href="https://plotly.com/blog/open-models-vs-closed-models-2026/">Open Models vs. Closed Models in 2026 - Plotly</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的讨论反驳了「竞赛」叙事：多位评论者认为，在配合适当防护措施的前提下，两年前的模型对许多任务已经足够，而基准排行榜基本没有意义，因为所有实验室都在针对它优化。也有人强调信息不对称的动态，指出闭源实验室其实受益于开放创新，例如 DeepSeek 提出的 GRPO；还有用户分享称，通过带缓存命中的第三方服务商调用开源模型，成本可以低得惊人。

**标签**: `#open-weight-models`, `#LLM`, `#AI-benchmarks`, `#open-source-AI`, `#model-comparison`

---

<a id="item-4"></a>
## [Noema 文章警告：生成式 AI 正在累积“智识债务”](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 8.0/10

Noema 杂志发表文章指出，生成式 AI 已让“智识债务”成为知识工作中的常态，即 AI 系统产出与人对其实际理解之间不断扩大的鸿沟。文章认为，这种债务已从医院、征信机构等高风险领域，蔓延到文化的消费乃至更重要的文化生产环节。 这篇文章发表于 AI 编程助手与智能体正成为标准工具之际，凸显出团队可能交付无人能完整解释、调试或维护的代码这一风险。它对软件工程师及其他知识工作者尤为 relevant，因为他们的价值取决于判断力，而在不理解的情况下接受产出会让这种判断力悄然流失。 围绕该文章的报道将其论点与有关“认知债务”的实证研究联系起来，包括 MIT 媒体实验室的“Your Brain on ChatGPT”研究，以及 METR 发现资深开源开发者在使用 AI 工具时反而慢约 19%的结论。这一类比带有明确的金融意味：与“技术债”一样，智识债务是用未来的理解力作抵押，换取眼前的效率。

hackernews · theanonymousone · Dec 4, 07:24 · [社区讨论](https://news.ycombinator.com/item?id=50757517)

**背景**: 技术债是软件工程中耳熟能详的概念：现在交付一个快速凑合的方案，会在未来带来维护与返工的代价。智识债务则是其在认知层面的对应物，这一说法由哈佛法学院教授 Jonathan Zittrain 推广，用来描述依赖那些无人能还原其推理过程的系统所付出的成本。生成式 AI 放大了这一问题，因为大语言模型会输出流畅而看似合理的答案，却不披露其如何得出，使人容易直接接受结论，而不去建立验证结论所需的理解。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.noemamag.com/intellectual-debt-after-generative-ai/">Intellectual Debt After Generative AI - noemamag.com</a></li>
<li><a href="https://explainx.ai/blog/intellectual-debt-generative-ai-noema-zittrain-december-2026">Intellectual Debt and AI: Cognitive Debt ChatGPT MIT Study ...</a></li>
<li><a href="https://machucavalley.tech/blog/generative-ai-intellectual-debt/">The Hidden Tax: Is Generative AI Creating 'Intellectual Debt'?</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论（205 分、181 条评论）大体认同文章的警告并进一步细化：把编码外包出去没问题，但把技术决策外包出去不行；多位评论者认为，把“大脑外包”给模型最终会让人变钝。一位开发者讲述自己第一次拒绝 AI 写的 PR，理由并非用了 AI，而是作者无法解释、因而无法维护这段代码；也有反对意见称经历恰恰相反，智能体带来了“技术红利”，加快了 CI/CD、监控与调试。

**标签**: `#generative AI`, `#intellectual debt`, `#software engineering`, `#AI-assisted coding`, `#knowledge work`

---

<a id="item-5"></a>
## [Cloudflare 承诺到 2027 年实现全面后量子加密](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 公布了名为“Project Quantum Leap（量子跃迁）”的计划，目标是在 2027 年前让其整个网络和全部产品线实现全面后量子化，从目前部署的混合密钥交换进一步升级为默认使用后量子密码学来处理流经其网络的流量。这一承诺覆盖其边缘网络以及建立在其上的各类服务，而不只是某一个产品或协议。 Cloudflare 处于大量网站的前端，因此默认开启的后量子部署意味着全球相当一部分 HTTPS 流量将自动具备抗量子能力，网站运营者无需自行改造。这也会给浏览器厂商、其他 CDN 以及企业级 TLS 栈带来压力，迫使其加快迁移时间表，同时让针对存档流量的“先收集、后解密”攻击对使用 Cloudflare 的站点不再那么有吸引力。 这次迁移实际上包含两个问题：一是后量子密钥协商（ML-KEM 风格的混合交换，Cloudflare 此前已开始默认启用），二是更困难的部分，即基于新签名算法和后量子证书体系的身份认证，并且必须与老旧客户端共存。Cloudflare 还需要保留“经典算法 + 后量子算法”的混合模式，因为新算法的安全性只是“被认为”而非“被证明”，在整个过渡期内与旧设备的互操作性仍然是硬性约束。

hackernews · jupenur · Dec 3, 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**背景**: 后量子密码学（PQC）指的是这样一类公钥算法：它们被设计为既能抵御经典计算机的攻击，也能抵御未来大规模量子计算机的攻击，因为后者可借助 Shor 算法攻破目前广泛使用的 RSA 和椭圆曲线密码。NIST 开展了为期多年的标准化进程，并于 2024 年发布了首批 PQC 标准（用于密钥封装的 ML-KEM，以及用于签名的 ML-DSA 和 SLH-DSA）。由于目前尚不存在能够攻破现有密码的量子计算机，今天的部署在很大程度上是一种保险措施，用来防范“先收集、后解密”——即对手先把加密流量录下来，指望若干年后再解密。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography - Wikipedia</a></li>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者总体上支持这一努力，但对宣传口径持怀疑态度：有人推荐阅读 Daniel J. Bernstein 关于 NSA 与 IETF 标准化影响力批评的文章，警告标准本身可能在设计上被削弱。也有人质疑，在尚不存在实用量子计算机、且 AI 辅助密码分析同样构成威胁的情况下，为什么“后量子”成了核心标签，并追问 AI 是否也能在新一代 PQC 算法中找到漏洞。另一个反复出现的主题是去中心化——评论者认为，不依赖 Cloudflare 的人应当自己主动行动，而不是让某一家厂商的部署变成营销卖点。

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#internet security`, `#cryptography`, `#Hacker News`

---

<a id="item-6"></a>
## [Qwen 发布 Qwen4-35B-A3B：面向本地推理的稀疏 MoE 模型](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

Qwen 在 Hugging Face 上发布了 Qwen4-35B-A3B，这是一个总参数 35B、但每个 token 仅激活约 3B 参数的稀疏混合专家（MoE）模型。第三方评测机构 Artificial Analysis 的测试显示，它在 Intelligence Index v5.0.2 上得分 25，接近 Mistral Large 4（26）和 Qwen3.8-Flash-Next（28）。 这次发布让接近前沿水平的基准成绩可以运行在个人和小型企业负担得起的硬件上，因此对本地大模型社区具有立即可用的价值。由于其规模和智能水平与 Qwen3.8-27B 相近，社区预计它会像后者一样催生出一个由微调版本和量化版本构成的生态。 社区实测显示，在配备 96GB 显存的 RTX 6000 MaxQ 上，使用 NVFP4 加 DFlash2 可达约 438 tokens/s，并支持 1M 上下文与视觉/视频输入；使用 FP8 时约为 359 tokens/s，而 NVFP4 带来的精度损失据说在测量误差范围内。Unsloth 已发布带量化分析图表的 GGUF 量化版本，但也有用户表示在 llama.cpp 中无论怎么调参都突破不了约 35 tokens/s。

hackernews · Philpax · Dec 4, 02:12 · [社区讨论](https://news.ycombinator.com/item?id=50755448)

**背景**: 稀疏混合专家模型把前馈层拆分成许多独立的“专家”子网络，并通过一个学习得到的路由器，让每个 token 只被送入其中一小部分专家。这区分了两个数字：总参数决定了加载模型所需的内存容量，而激活参数决定了生成每个 token 所需的计算量和内存带宽。正因如此，一个总参数 35B、激活参数约 3B 的模型可以在单张工作站显卡上高速运行，同时表现出远超其激活规模的能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Mixture_of_experts">Mixture of experts - Wikipedia</a></li>
<li><a href="https://inferensys.com/glossary/small-language-model-engineering/efficient-model-architectures/sparse-mixture-of-experts">Sparse Mixture of Experts (MoE) Explained | Inference Systems</a></li>
<li><a href="https://www.llms.blog/posts/what-is-a-mixture-of-experts-model-moe-explained-in-plain-english">Mixture of Experts (MoE) Explained: Total vs Active Params</a></li>

</ul>
</details>

**社区讨论**: 整体情绪偏向热情：用户分享了具体的硬件配置、吞吐量数据和量化结果，还有人做了图像转 HTML 的对比测试，称这是第一个能正确处理该任务的本地模型。也有质疑者指出，它在复杂任务的提示遵循能力上不如 Qwen3.8-Flash-Next，另一些人则报告 llama.cpp 速度令人失望，为热度降了降温。

**标签**: `#LLM`, `#Qwen`, `#open-weight models`, `#local inference`, `#model benchmarks`

---

<a id="item-7"></a>
## [Tailscale v1.106 为其 WireGuard 网状 VPN 引入抗量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale 发布 v1.106 版本，在其网状 VPN 所使用的 WireGuard 握手中加入了抗量子攻击的临时密钥交换，使隧道会话能够抵御未来的量子解密。该实现沿用了业界已相对成熟的混合模式，即把后量子密钥封装与经典椭圆曲线密钥协商组合使用，而非直接整体替换 WireGuard 的密码学套件。 这是一次在生产环境中落地的后量子密码学部署，且发生在被广泛使用的开发者向 VPN 中，意味着 PQC 正从研究演示和浏览器实验走进日常基础设施工具。对于今天流量要穿越不可信网络、但内容需在多年内保持机密的使用者来说，这一点尤为重要，而这正是“先收集、后解密”攻击所瞄准的场景。 量子抗性仅作用于握手过程中的临时密钥交换，而非 WireGuard Noise 握手的全部安全属性，因此该交换在理论上仍可能遭受中间人攻击——而中间人并不属于“先收集、后解密”威胁模型的范围。Tailscale 将该版本定位为缓解“今天被录下的流量未来被量子计算机解密”的风险，而静态存储的数据以及隧道之外的流量段落仍需另行防护。

hackernews · tatersolid · Dec 3, 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**背景**: WireGuard 是一种轻量、高性能的 VPN 协议，基于 Noise_IK 握手，使用 Curve25519 进行 ECDH 密钥协商、ChaCha20-Poly1305 进行认证加密，并且每隔几分钟重新协商密钥以提供前向保密。前向保密能在长期密钥泄露时保护历史会话，却无法抵御这样一种对手：现在把密文录下来，日后用量子计算机破解 Curve25519——这就是所谓的“先收集、后解密”（HNDL）攻击。标准防御手段是让密钥交换具备后量子安全性，通常采用混合方式，即把经典 ECDH 与 Kyber 这类后量子 KEM 结合（PQXDH 以及 Chrome、Cloudflare 的 TLS 部署均采用此思路）。OpenSSH 自 2022 年的 9.0 版本起已默认启用后量子密钥协商，因此 Tailscale 此举是把一套成熟的迁移范式延伸到了 VPN 层。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Harvest_now,_decrypt_later">Harvest now, decrypt later - Wikipedia</a></li>
<li><a href="https://www.wireguard.com/protocol/">Protocol & Cryptography - WireGuardWireGuard - WikipediaWhat Is WireGuard and Do You Need It for Your VPN? - PCMagWhat Is WireGuard? Fast, Secure VPN Protocol ExplainedWhat Is WireGuard? - Palo Alto NetworksWireGuard – A Modern-Day VPN Protocol - SonicWall</a></li>
<li><a href="https://www.openssh.org/pq.html">OpenSSH: Post-Quantum Cryptography</a></li>

</ul>
</details>

**社区讨论**: 评论整体偏正面，有人称赞相比原生 WireGuard，Tailscale 大幅简化了配置。排名第一的 Thomas Ptacek 评论厘清了威胁模型：此次改动带来的是抗量子的临时密钥交换，而非 Noise 握手全部属性的量子抗性，残余的中间人风险并不在 HNDL 范围内。其他评论者则把价值延伸到 Tailscale 之外，认为可以用它把尚未支持 PQC 的遗留应用经由同样未支持 PQC 的基础设施隧道传输，并在隧道内部获得针对 HNDL 的防护，同时提到了 OpenZiti、NetBird 等可自托管替代方案；另有讨论串在抱怨该网站的 Cookie 同意横幅。

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#VPN/networking`, `#security engineering`

---

<a id="item-8"></a>
## [MiniMax-M4：2.74 万亿参数的开源原生多模态 MoE 模型](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 于 12 月 3 日发布技术报告，推出原生多模态 MoE 模型 M4，总参数 2.74 万亿、每 token 激活 660 亿、上下文窗口达 100 万 token。官方称其在长周期编程与智能体任务上位居开源模型前列，但模型权重尚未公布。 M4 是迄今为止规模最大的多模态 MoE 发布之一，而其在华为昇腾 950DT 上宣称的推理效率，说明国产加速卡能够承载前沿规模的推理负载。若这些数据经得起检验，将在美国出口管制持续收紧 GPU 供应的当下，削弱 NVIDIA 对中国 AI 基础设施的掌控力。 MiniMax 称在每用户 100 TPS 的输出速度下，单颗华为 950DT 上的 M4 吞吐量是运行在 NVIDIA GB300 上的 Kimi K3.1 的 3 倍，尽管 950DT 的 HBM 容量只有 GB300 的 50%、算力仅为其 13%，单芯片解码吞吐达 1589 TPS。由于权重尚未公开，这些数字目前仍属厂商自述，需要独立复现验证。

hackernews · cmrdporcupine · Dec 3, 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**背景**: 混合专家（MoE）模型把计算分散到众多专门的子网络中，每个 token 只被路由到其中少数几个，因此模型可以拥有极大的总参数量，而每个 token 只激活一小部分，从而控制推理成本。“原生多模态”指模型从一开始就在文本、图像等多种模态数据上训练，而不是事后外挂视觉适配器。在中国芯片上部署这类模型之所以重要，是因为美国出口管制限制了中国获取高端 NVIDIA GPU，促使中国实验室转向华为昇腾等国产加速卡；GB300 是 NVIDIA 当前 Blackwell 世代的旗舰产品，因此自然成为对比基准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Mixture_of_experts">Mixture of experts - Wikipedia</a></li>
<li><a href="https://huggingface.co/blog/moe">Mixture of Experts Explained - Hugging Face</a></li>
<li><a href="https://www.scmp.com/tech/tech-trends/article/3376558/deepseek-open-sources-code-run-ai-models-huawei-chips-amid-us-nvidia-scrutiny">DeepSeek open-sources code to run AI models on Huawei chips ...</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者对华为芯片上的服务数据感到震惊，有人称其相对 GB300 的成本效率“简直离谱”，并猜测黄仁勋对中国芯片进展的担忧是否有道理。也有用户持谨慎态度：一位用户表示 M2 和 M3 严重过拟合基准测试，在实际编程任务中不如 Kimi K2.7 和 K3/K3.1；另有人称赞该技术报告在广度和深度上超出开源模型惯例，尤其是在强化学习部分着墨甚多。一位通过 OpenRouter 实测 M4 的用户则表示，从 low 到 max 各档推理级别的输出都“相当不错”。

**标签**: `#LLM`, `#Mixture-of-Experts`, `#Multimodal`, `#Open-Weight Models`, `#AI Infrastructure`

---

<a id="item-9"></a>
## [OpenEuroLLM 发布 Prelude 9B：完全开源的 Apache 2.0 模型](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

OpenEuroLLM 项目发布了 Prelude 9B，这是一个 90 亿参数的语言模型，以 Apache 2.0 许可证公开，并同时释出训练数据、训练代码与配置、退火前与退火后的检查点、中间检查点、W&B 训练日志以及评测结果。指令微调版本尚未发布，而 320 亿参数（32B）的模型已在训练中。 与通常只公开最终权重的“开放权重”发布相比，这次把数据准备与训练的完整流程连同训练过程的可观测性一并公开，开放程度明显更高。这也表明，依托欧洲高性能计算的团队有意在前沿人工智能开发中真正参与竞争，而不只是使用别人做出的模型。 按照官方说明，Prelude 9B 是一个基座模型，不具备拒答行为和对话能力，若未经进一步微调与安全对齐，不应直接作为聊天机器人部署。这一区别在社区中引发了一些困惑：有人直接对该基座模型做了 GGUF 量化，结果得到了令人费解的输出；此外，32B 模型的训练进展可以通过 Hugging Face 上的公开进度页面实时查看。

hackernews · magru · Dec 3, 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**背景**: 语言模型通常分阶段训练：先在大规模文本语料上进行长时间预训练，随后进入“退火”（annealing）阶段，把数据配比转向更高质量的来源，以在发布前进一步强化模型——这正是本次分别提供退火前与退火后检查点的原因。“基座”（base）模型是未经对话微调的原始预训练网络，而“指令”（instruct）模型则经过对话数据微调，能够遵循指令并拒绝有害请求。OpenEuroLLM 是一个在欧洲高性能计算联合 undertaking（EuroHPC JU）基础设施上训练模型的欧洲项目，使用的是 Leonardo 和 LUMI 两台超级计算机，其资金来自欧盟委员会推动的这项联合计划。

**社区讨论**: 评论者普遍欢迎又一个真正完全开源的大模型发布，有人指出真正值得注意的是训练与数据准备代码全部开源且训练过程完全公开可观测，而不仅仅是权重本身。也有人提出了实际问题，例如直接量化基座模型后出现了令人困惑的行为，并表示希望通过公开的进度页面跟踪即将到来的 32B 训练；还有较为怀疑的声音认为此类倡议的实际影响往往有限，部分动机可能只是争取欧洲的科研经费，但仍希望自己的判断是错的，并强调欧洲确实迫切需要“技术主权”。

**标签**: `#LLM`, `#open-source`, `#model-release`, `#AI-training`, `#Europe`

---

<a id="item-10"></a>
## [亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 与 Oracle 联合支持美国后量子密码指导](https://t.me/zaihuapd/45560) ⭐️ 8.0/10

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 联合发表声明，表示强烈支持美国政府发布的指导意见，敦促各组织机构采用美国国家标准与技术研究院（NIST）后量子密码学（PQC）标准中的算法并加快迁移进程，并承诺协助各组织机构和政府在互联网上实施这一变革。该声明与美国国家安全局 12 月 1 日发布的网络安全公告相呼应，后者建议国家安全系统运营方立即启动向后量子密码迁移，第一步是清点密码资产并将 TLS 升级至 1.3。 全球八家最大的云计算、浏览器、人工智能和数据库厂商与美国政府指导方向一致，标志着密码基础设施的转折点：后量子密码迁移正从学术建议转变为运行 TLS 等安全关键系统的机构必须落实的运维要求。由于几乎所有互联网流量和存储数据都依赖公钥密码，这一协同推动将影响每一个需要保护长期敏感数据、以防未来被量子计算解密的组织。 美国国家安全局的公告将迁移定位为紧迫且分阶段的任务，首先从密码资产清点和 TLS 1.3 升级开始；NIST 的标准工作以用于密钥封装的 ML-KEM 以及用于数字签名的 ML-DSA 和 SLH-DSA 为核心，并通过 NIST IR 8547 规划了淘汰易受量子攻击算法的路线。该联合声明是支持与意向层面的表态，而非技术规范，因此具体时间表和弃用日期仍由各厂商及 NIST 的迁移指南决定。

telegram · zaihuapd · Dec 4, 06:27

**背景**: 后量子密码是指能够抵御传统计算机和未来量子计算机攻击的密码算法。RSA 和椭圆曲线密码等广泛部署的公钥方案依赖的数学难题，在足够大的量子计算机运行 Shor 算法后可以被破解，从而危及保护大多数加密流量的密钥交换和数字签名。NIST 于 2016 年启动后量子密码标准化进程，2022 年公布首批入选算法，2025 年又新增遴选结果，目前正引导各组织完成这场持续数年的迁移。其紧迫性部分来自“先收集、后解密”攻击，即攻击者现在就记录加密数据，期望在量子硬件成熟后再行解密。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post-Quantum Cryptography | CSRC - NIST Computer Security ...</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post-Quantum Cryptography ...</a></li>
<li><a href="https://csrc.nist.gov/pubs/ir/8547/final">IR 8547, Transition to Post-Quantum Cryptography Standards | CSRC</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#security`, `#NIST`, `#TLS`, `#industry announcement`

---

<a id="item-11"></a>
## [Superlogical 正式发布 Rex：跨平台终端，支持移动端与 AI 智能体](https://www.superlogical.com/updates/rex-available-to-everyone) ⭐️ 7.0/10

Superlogical 正式向所有人开放 Rex，这款跨平台终端在结束内测后同时提供桌面端与移动端客户端（Mac、Linux、iOS，FAQ 中还提到 Android 与 Windows 客户端）。其最大卖点是 AI 智能体集成：所谓“agent skills”可以让智能体创建终端窗口、为其命名并排列布局，同时还优化了 SSH 与远程连接体验。 Rex 出自 HashiCorp 联合创始人、Ghostty 终端作者 Mitchell Hashimoto 之手，因此它的发布被视为终端工具演进方向的重要信号：会话可以跨设备持续跟随用户，终端也能被 AI 编程智能体直接驱动。这一转变对任何使用命令行智能体工作流的开发者都很关键，而 Hacker News 上 910 分、305 条评论的讨论也说明社区非常在意这一层由谁掌控。 内测用户提到的差异化特性包括：移动端连接体验优于此前的终端应用、在已连接 SSH 的窗口中新建标签页会自动建立连接，以及用于窗口管理的 agent skills。最大的隐忧在于 Rex 是闭源商业产品，这既引发了“把每一次按键都交给一个终端是否可信”的原则性质疑，也让不少人困惑它究竟比 tmux 加现有终端多做了什么。

hackernews · kylebarron · Dec 3, 17:20 · [社区讨论](https://news.ycombinator.com/item?id=50749139)

**背景**: 终端（terminal）是开发者执行命令、通过 SSH 连接服务器、如今还用来启动 Claude Code、Codex 等 AI 编程智能体的文本界面。传统终端是本地的：合上笔记本，会话就没了，这正是 tmux 和 SSH 多路复用等工具存在的原因。Rex 瞄准的是一种更新的模式——终端会话及其由智能体驱动的工作流可以跨机器、跨手机持续存在。终端内置 AI 的趋势并不止于一款产品：微软一直在试验 Windows Terminal 的“Intelligent Terminal”分支，终端原生的编程智能体也已形成拥挤的赛道。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/microsoft/intelligent-terminal">GitHub - microsoft/intelligent-terminal: A fork of Windows ...</a></li>
<li><a href="https://amux.io/blog/best-terminal-ai-coding-agents-2026/">Best Terminal AI Coding Agents in 2026 - amux.io</a></li>

</ul>
</details>

**社区讨论**: 社区情绪明显分裂。内测用户 oliverio 称赞 Rex 在 Mac、Linux 与 iOS 之间带来移动连接上的大幅升级，并对智能体驱动的窗口管理十分兴奋；而 hi_hi 与 wiradikusuma 则直言追问 Rex 到底解决了什么问题，它是否本质上就是“带移动 App 的 tmux”。naveensrini 提出了最尖锐的反对意见：他不愿意使用一个能看到自己所有输入内容的闭源终端；联合创始人 mitchellh 则在帖中汇总常见问题并作了回应。

**标签**: `#terminals`, `#developer-tools`, `#AI-agents`, `#product-launch`, `#open-source-concerns`

---

<a id="item-12"></a>
## [748B DeepSeek-v4.1-Flash 在单张 RTX 4090 上原样运行](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) ⭐️ 7.0/10

一篇研究文章展示了 748B 参数的 DeepSeek-v4.1-Flash 如何通过把权重卸载到约 500GB 系统内存，在单张 RTX 4090 上原样运行。该帖子在 Hacker News 上引发了实质性讨论，评论者分享了各种不同硬件配置下的本地推理基准。 这表明激进的内存卸载可以让前沿规模的开源权重 MoE 模型在消费级 GPU 上运行，从而为本地大模型爱好者和小团队降低门槛。但与此同时，对数百 GB 内存的需求也暴露出实际成本障碍，可能限制其现实采用。 该演示依赖约 500GB 系统内存，评论者估算仅内存成本就可能接近 2 万美元；卸载把瓶颈从显存容量转移到内存带宽，因此解码速度通常远低于纯 GPU 推理。文章声称模型是原样运行的，而社区中的一些基准则使用量化模型，并报告了差异很大的吞吐量。

hackernews · bobbitybobob · Dec 3, 20:30 · [社区讨论](https://news.ycombinator.com/item?id=50751970)

**背景**: DeepSeek 是一家以发布开放权重大语言模型著称的中国 AI 公司。DeepSeek-v4.1-Flash 被称为 748B 参数的混合专家（MoE）模型；这种架构对每个 token 只激活一小部分专家网络，因此在计算量上低于同等总参数量的稠密模型。内存卸载会把模型权重从 GPU 显存移到系统内存或 NVMe，再按需流式读回，使远超单卡显存的模型也能在消费级硬件上运行，但代价是带宽和延迟。RTX 4090 只有 24GB 显存。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/DeepSeek-V4.1-Flash">DeepSeek-V4.1-Flash</a></li>
<li><a href="https://huggingface.co/blog/moe">Mixture of Experts Explained - Hugging Face</a></li>
<li><a href="https://arxiv.org/html/2505.23254v1">MemAscend: System Memory Optimization for SSD-Offloaded LLM ...</a></li>

</ul>
</details>

**社区讨论**: Hacker News 讨论整体上既感兴趣又怀疑其实用性：一位评论者呼吁认真优化 NVMe 卸载，并称在更传统的配置上达到约 300 tok/s；另一位则在 6GB RTX 2060 和 64GB DDR4 上以 30 tok/s 运行了 28B MoE 模型。其他人报告了慢得多的结果，例如 AMD 9070 上约 9 tok/s，以及在双 3090/双 4090 的 Epyc 机器上使用量化 DeepSeek 4.1 时解码仅 40 tok/s。一个反复出现的反对意见是，该演示依赖约 2 万美元的内存，限制了其现实吸引力。

**标签**: `#local-llm-inference`, `#deepseek`, `#memory-offloading`, `#moe-models`, `#consumer-gpu`

---

<a id="item-13"></a>
## [以太坊应急预案：量子危机下通过硬分叉抢救用户资金](https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901) ⭐️ 7.0/10

一篇发布于 2024 年 3 月 9 日的 ethresear.ch 帖子提出了以太坊在量子危机中实施硬分叉的具体流程：回滚到首次出现大规模密钥被破解盗币的那个区块之后的所有区块，禁用传统的 ECDSA 签名交易，并新增一种交易类型，让用户可以用抗量子签名方案证明其账户所有权。作者认为，相关工具在原则上现在就可以开始构建，以便在真正出现可用量子计算机时让生态做好准备。 每一个曾经发起过交易的以太坊地址，其公钥都永久暴露在链上，因此未来运行 Shor 算法的量子计算机原则上可以推导出私钥并掏空生态中的大量资产。事先约定好的恢复分叉方案，将决定这类事件是可控事故还是不可挽回的灾难；同时，这场讨论迫使社区在任何紧急情况到来之前，就先直面治理层面的问题——先例、合法性与责任归属。 该方案的关键在于一个狭窄的时间窗口：只有公钥已经暴露的资金才会立即面临风险，因为处于静置状态的地址在签名之前仍受哈希保护，所以分叉的目标是保住“大部分”而非全部资金，并且必须在被盗代币跨链洗白之前触发。提案也指出，这种恢复会同时冻结或回滚所有构建在以太坊之上的应用与资产；该讨论帖后来还发展出一份以太坊改进提案（EIP）草案，试图在兼容现有 ECDSA 的前提下引入抗量子签名方案。

hackernews · olaird25 · Dec 3, 20:15 · [社区讨论](https://news.ycombinator.com/item?id=50751763)

**背景**: 以太坊钱包目前依赖 secp256k1 椭圆曲线上的 ECDSA 来证明所有权，而这种签名方案在足够强大的量子计算机（CRQC）面前会被 Shor 算法攻破。地址本身是公钥的哈希，因此在账户静置时公钥是隐藏的，但一旦广播交易，完整公钥就会上链，量子硬件成熟后任何持有该公钥的人理论上都能算出对应的私钥。以太坊在回滚历史上有一个重要先例：2016 年的 DAO 事件中，一次颇具争议的硬分叉把约 360 万枚 ETH 返还给投资者，并使链分裂为以太坊与以太坊经典。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901">How to hard-fork to save most users' funds in a quantum emergency</a></li>
<li><a href="https://en.wikipedia.org/wiki/The_DAO">The DAO - Wikipedia</a></li>
<li><a href="https://ethereum.org/roadmap/security/quantum-resistance/">Post-quantum cryptography on Ethereum | ethereum.org</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者总体抱有同情，但对可行性存疑：有人指出 2016 年 DAO 回滚时资金仍留在链上，而如今的恢复要追赶已经被转移到别处的资产，还可能波及依赖以太坊的其他链并招致诉讼。也有人强调公钥在交易时就已经暴露、并非只是静置时的哈希，并质疑为何在银行业同样依赖类似密码学的情况下，唯独加密货币被针对；另有回复认为，区块链公开且不可逆的账本特性使其风险独一无二。

**标签**: `#quantum-computing`, `#ethereum`, `#cryptography`, `#blockchain`, `#protocol-governance`

---

<a id="item-14"></a>
## [OpenAI 被曝融资未达标，AI 泡沫争论升温](https://futurism.com/artificial-intelligence/openai-financial-trouble) ⭐️ 7.0/10

Futurism 报道称，OpenAI 未能达到其融资目标，这引发了关于整个人工智能投资泡沫是否正在消退的争论。 这篇报道是一个重要的行业信号，因为 OpenAI 是 AI 资本支出的风向标；融资走弱可能收紧 AI 初创公司、云服务商和基础设施承建商的信贷环境与估值。 讨论中提到 OpenAI 上一轮融资未达目标，以及 AI 新型云厂商的债务利率已达两位数；同时指出，尽管 OpenAI 采取面向消费者的策略，其收入如今主要来自企业销售；该新闻条目未提供具体目标数字或日期。

hackernews · ryan_j_naughton · Dec 4, 04:14 · [社区讨论](https://news.ycombinator.com/item?id=50756365)

**背景**: OpenAI 是 ChatGPT 背后的公司，也是最具代表性的 AI 实验室之一，其融资情况被视为投资者对 AI 兴趣的风向标。构建和运行前沿 AI 模型需要在算力、数据中心和人才上投入巨额资本，因此 AI 公司往往依赖大规模私募融资和债务。所谓“AI 泡沫”争论，核心在于这些投资和估值是否已经超出该技术能够产生的收入。信贷窗口收紧意味着贷款方和投资者变得更加谨慎，使企业融资更难、成本更高。

**社区讨论**: 评论者总体上不认同“OpenAI 失利、Anthropic 获胜”的简单叙事，而是认为整个 AI 建设热潮的信贷窗口正在关闭，并提到融资未达标和垃圾级债务。其他人则批评 OpenAI 从消费者转向企业的策略，质疑 Futurism 的敌对立场所，分享了对 Anthropic 用于机器学习训练的好恶参半的体验，并猜测微软最终可能收购 OpenAI。

**标签**: `#AI industry`, `#OpenAI`, `#startup funding`, `#AI bubble`, `#business models`

---

<a id="item-15"></a>
## [英伟达 CEO 黄仁勋就中国业务在参议院接受质询](https://www.politico.com/news/2026/12/03/jensen-huang-senate-testimony-01192031) ⭐️ 7.0/10

2026 年 12 月 3 日，英伟达 CEO 黄仁勋出席美国参议院一个委员会的公开听证会，这是他首次在国会公开作证，参议员们围绕英伟达的中国业务、出口管制和芯片走私问题对他进行追问。Politico 将他的姿态描述为“挑衅/强硬”，路透社则称参议员们对他进行了“质询”，《纽约时报》还将他的证词与有关其安全许可的问题联系起来。 英伟达是 AI 加速芯片的主导供应商，因此华盛顿如何处理其对华销售，会直接影响全球 AI 算力的供给以及整个芯片行业的合规负担。公开的国会听证会提高了出台新立法或收紧芯片流向执法的可能性，也让黄仁勋的政治处境——进而影响英伟达在华盛顿的整体策略——受到罕见的直接审视。 《纽约时报》的报道将此次作证与黄仁勋的安全许可问题挂钩，使这场听证会除了出口管制政策辩论之外，还多了一层个人信誉层面的含义。讨论中一个被广泛提及的要点是：只要 Blackwell GPU 在物理上位于美国境内，中国企业仍可通过远程方式合法使用大量此类芯片，而出口管制支持者希望堵上这一漏洞。

hackernews · JumpCrisscross · Dec 3, 23:09 · [社区讨论](https://news.ycombinator.com/item?id=50753804)

**背景**: 美国的出口管制规定了英伟达可以向中国客户销售哪些先进 AI 芯片，迫使该公司为中国市场设计降级版本，而华盛顿则不断收紧规则。另一个并行的担忧是走私与远程访问：按规定不能出口到中国的芯片，仍可能被转运过去，或由中国企业通过网络远程使用境外（包括美国境内）数据中心里的算力。此类国会听证会通常是议员起草立法前的标准程序，且分量很重，因为英伟达是全球市值最高的公司之一，也是这轮 AI 基础设施建设中的核心角色。

**社区讨论**: 主流意见认为“挑衅”这一描述并不准确：多位自称看完整场听证会的评论者称黄仁勋表现得准备不足、在认真倾听，或处于“精心计算的克制”之中，面对嘲讽与赞扬都面无表情，还有人直言这个标题是“恶劣的编辑化处理”。另有评论转向实质问题，认为英伟达很大一部分业务近似于芯片走私操作，黄仁勋的职位在某种程度上得益于政治干预；也有人指出，位于美国境内的 Blackwell GPU 存在被远程使用的漏洞。

**标签**: `#Nvidia`, `#AI hardware`, `#export controls`, `#US Senate`, `#tech policy`

---

<a id="item-16"></a>
## [谷歌发布 Gemini 4 Neon，主打编程智能体与科研工作流](https://t.me/zaihuapd/45559) ⭐️ 7.0/10

谷歌正式发布 Gemini 4 Neon，这一新模型主打对复杂软件工程、知识工作与科研工作流的快速端到端执行，目前已向开发者、企业客户以及 Google AI Pro/Ultra 订阅用户开放。官方定价为每百万输入 token 3 美元（缓存输入 0.15 美元）、每百万输出 token 15 美元，并支持 100 万 token 的上下文窗口。 其在 Artificial Analysis 编程智能体指数上以 58.6 分登顶，说明谷歌已经推出了专门针对智能体编程而非通用对话调优的模型，这将对 Anthropic 和 OpenAI 的同类编程产品构成直接竞争压力。配合 3 美元/15 美元的定价与 100 万 token 上下文，它被定位为企业执行长链条、多步骤工程任务的生产级选择。 除了在编程智能体指数上排名第一之外，Gemini 4 Neon 在 Artificial Analysis 智能指数的 xhigh 推理档位以 61 分位列总榜第三，公告中还提到了 Terminal-Bench 的成绩。值得注意的是，谷歌将 Neon 定位为介于处理最困难长周期项目的 Carbon 与负责日常快速执行的 Hydrogen 之间的中间档，强调的是深度与效率的平衡，而非绝对旗舰。

telegram · zaihuapd · Dec 4, 05:52

**背景**: Gemini 是谷歌的旗舰大语言模型系列，谷歌已开始将其拆分为多个命名变体（如 Carbon、Hydrogen、Neon），以对应不同的延迟、成本与能力取舍。Artificial Analysis 编程智能体指数是一个独立的综合评分，它把宿主模型、智能体框架（harness）与执行设置结合起来，在一系列公开软件工程基准上评估整个编程智能体系统，因此结果反映的是整套智能体方案而非单纯的模型输出。100 万 token 的上下文窗口则允许模型一次性读取超大型代码库或文档集，是支撑智能体式软件工程的关键能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deepmind.google/models/model-cards/gemini-4-neon/">Gemini 4 Neon - Model Card — Google DeepMind</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/">Introducing Gemini 4 Neon - The Keyword</a></li>
<li><a href="https://artificialanalysis.ai/agents/coding-agents">AI Coding Agent Benchmarks & Leaderboard | Artificial Analysis</a></li>

</ul>
</details>

**标签**: `#AI`, `#Google Gemini`, `#LLM`, `#software engineering`, `#benchmarks`

---

<a id="item-17"></a>
## [工信部拟制定强制性伦理国标，禁止人形机器人诱导用户情感依赖](https://t.me/zaihuapd/45566) ⭐️ 7.0/10

工信部正就一项人形机器人强制性伦理国家标准草案公开征求意见，方案拟限制情感陪伴功能，并禁止机器人诱导用户产生情感依赖。该标准覆盖机器人全生命周期，涉及数据隐私、算法、人机交互、社会公平与问责等方面。 这是全球较早尝试将陪伴型机器人的伦理约束从自愿性倡议升级为具有法律约束力的要求，而由于该标准拟作为强制性国家标准（GB）实施，在中国销售的产品实际上必须合规。这释放出监管层希望以情感安全和隐私规则塑造人形机器人及陪伴型 AI 市场的信号，可能同时影响国内厂商与海外供应商。 按草案要求，机器人在开机期间须持续表明自己是机器人，亲密身体接触须经用户事先明确确认，用户可一键关闭情感模式。生物识别数据须加密存储，机器人报废时须不可逆地清除全部数据。该方案目前仍处于公开征求意见阶段，最终适用范围与执行时间尚未确定。

telegram · zaihuapd · Dec 4, 11:03

**背景**: 人形机器人与 AI 陪伴产品越来越多地借助对话式 AI 和对历史交互的记忆来与用户建立情感联系，批评者警告这可能让用户（尤其是孤独或脆弱人群）产生情感依赖。强制性国家标准（GB）是产品在中国合法销售必须满足的技术规则，因此这类伦理要求将具有真正的法律效力，而非仅停留在自愿性指南层面。生物识别数据指人脸、声纹、指纹等生理特征信息，社交机器人常通过摄像头和麦克风采集此类数据。

**标签**: `#AI regulation`, `#robotics`, `#China policy`, `#human-robot interaction`, `#data privacy`

---