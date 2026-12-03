---
layout: default
title: "Horizon Summary: 2026-12-03 (ZH)"
date: 2026-12-03
lang: zh
---

> 从 37 条内容中筛选出 15 条重要资讯。

---

**科技新闻**
1. [Prelude 9B：欧洲完全开源大语言模型发布](#item-tech-news-1) ⭐️ 8.0/10
2. [MiniMax M4 多模态大模型发布，参数达 2.74 万亿](#item-tech-news-2) ⭐️ 8.0/10
3. [Cloudflare 宣布 2027 年全面采用后量子加密](#item-tech-news-3) ⭐️ 8.0/10
4. [Anthropic 通过 AWS AI Factories 支持 Claude 本地部署](#item-tech-news-4) ⭐️ 8.0/10
5. [工信部拟禁人形机器人诱导情感依赖](#item-tech-news-5) ⭐️ 8.0/10
6. [S3 Wormhole 利用 AWS 免费 S3-EC2 传输优化数据迁移成本](#item-tech-news-6) ⭐️ 7.0/10
7. [开源权重模型与闭源模型差距分析](#item-tech-news-7) ⭐️ 7.0/10
8. [Rex 终端多路复用器正式向所有用户开放](#item-tech-news-8) ⭐️ 7.0/10
9. [Cloudflare Turnstile 在中国大陆本地上线，速度提升十倍](#item-tech-news-9) ⭐️ 7.0/10
10. [国内首起 AI 开发者涉黄案二审宣判，罪名调整](#item-tech-news-10) ⭐️ 7.0/10
11. [深度求索发布 AI 模型权重开源三档风险管理政策](#item-tech-news-11) ⭐️ 7.0/10

**科技博客**
1. [CUDA 13.5 中 Tile 与 SIMT 库融合的实现与应用](#item-tech-blog-1) ⭐️ 8.0/10

**财经新闻**
1. [Coinbase 与 Blockchain.com 向特朗普媒体公司提供 4.5 亿美元贷款](#item-finance-news-1) ⭐️ 8.0/10
2. [美国 CFTC 拟加强对预测市场激励和营销的监管](#item-finance-news-2) ⭐️ 7.0/10
3. [黄金大涨近 3%，比特币因加密担忧大跌](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Prelude 9B：欧洲完全开源大语言模型发布](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

Prelude 9B 是一款由欧洲团队发布的完全开源大语言模型（LLM），其模型权重、训练数据、训练配置、代码、训练日志和评测结果均以 Apache 2.0 许可证公开。该项目强调训练过程和数据的完全透明，旨在推动欧洲在人工智能领域的技术自主权。Prelude 9B 获得了欧盟高性能计算联合事业（EuroHPC JU）等公共资金和基础设施的支持，面向研究人员和开发者开放。当前发布包括基础模型及多个训练阶段的中间检查点，指令微调版本尚待推出。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「背景信息」** Prelude 9B 的发布依托于欧洲高性能计算联合体（EuroHPC JU）支持的超级计算基础设施，如 LUMI 和 Leonardo。LUMI 是位于芬兰的欧洲最快超级计算机之一，而 Leonardo 则位于意大利博洛尼亚，两者均为欧盟推动区域科技自主和高性能计算能力的重要组成部分。这些基础设施为欧洲本土开发和训练大型开源语言模型提供了算力保障。

**「影响」** 对于需要可复现、可审计 AI 模型的欧洲开发者和研究者，Prelude 9B 提供了一个本地、合规且完全开源的选择，有助于降低对国外闭源模型的依赖，并促进区域内的 AI 生态建设。

**「社区讨论」** 部分评论者认为该项目的真正影响力有限，担忧其背后动机主要是争取欧洲资金，但也有观点认为技术主权需求迫切，项目的完全开源和透明度值得肯定。另有用户关注训练资源规模，认为与全球领先实验室相比，1024 张 GPU 的训练规模仍有差距，但对欧洲能主动追赶表示认可。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/LUMI">LUMI - Wikipedia</a></li>
<li><a href="https://www.eurohpc-ju.europa.eu/supercomputers/our-supercomputers_en">Facts and details about the EuroHPC Supercomputers.</a></li>

</ul>
</details>

**标签**: `#open-source`, `#large-language-model`, `#AI`, `#Europe`, `#machine-learning`

---

<a id="item-tech-news-2"></a>
### [MiniMax M4 多模态大模型发布，参数达 2.74 万亿](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 于 12 月 3 日发布了 M4 原生多模态 MoE（专家混合）模型，拥有 2.74 万亿总参数，每 token 激活 660 亿参数，并支持 100 万 token 的超长上下文窗口。官方报告称，M4 在长周期编程和智能体任务上表现优异，且在华为升腾 950DT 芯片上实现了单芯片解码吞吐 1589 tps、每用户 100 tps，优于在 GB300 上运行的更小开源模型。模型权重尚未公开，但已发布详细技术报告。该模型以高性价比和硬件适配性为主要卖点，面向 AI、机器学习和软件工程领域的开发者。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「背景信息」** MiniMax M4 是 MiniMax 推出的新一代原生多模态 MoE（混合专家）大模型，总参数量达到 2.74 万亿，每 token 激活 660 亿参数，支持 100 万 token 的超长上下文窗口。根据官方技术报告，这是 MiniMax 迄今为止最强大的模型，主打在算力受限条件下的智能推理能力，并针对华为升腾等国产芯片进行了优化。此前的 MiniMax M2 和 M3 版本在开源社区中已获得一定关注，但也有用户反馈其在实际应用中存在过拟合等问题。

**「影响」** 对于需要大规模推理和长上下文处理的开发者和企业，MiniMax M4 提供了一个在国产硬件（如华为升腾 950DT）上高效运行的开源模型选择，有望降低部署成本并提升任务处理能力。由于模型权重尚未开放，实际应用和社区验证仍需等待后续发布。

**「社区讨论」** 有用户认为 M4 在华为芯片上的推理效率极高，甚至超过了 GB300 上的同类模型，但也有评论指出 MiniMax 早期模型（如 M2、M3）在真实场景下表现不佳，提醒用户对 M4 的实际能力保持谨慎。部分开发者期待其成为 Opus-5.5 等模型的低价替代方案，尤其适用于设计和编程任务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4/blob/main/docs/MiniMax_M4_Technical_Report.pdf">MiniMax - M 4 /docs/ MiniMax _ M 4 _ Technical _ Report .pdf at main...</a></li>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://openrouter.ai/minimax/minimax-m4">MiniMax M 4 - API Pricing &amp; Providers | OpenRouter</a></li>

</ul>
</details>

**标签**: `#AI models`, `#machine learning`, `#open source`, `#hardware efficiency`

---

<a id="item-tech-news-3"></a>
### [Cloudflare 宣布 2027 年全面采用后量子加密](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 宣布计划在 2027 年前全面采用后量子密码学（PQC）标准，成为首批承诺大规模迁移的全球互联网基础设施公司之一。该举措响应了美国国家标准与技术研究院（NIST）和国家安全局（NSA）近期关于加速采用 PQC 算法的指导意见。Cloudflare 将逐步淘汰现有的 RSA 和椭圆曲线加密（如 P-256、Ed25519），转向 NIST 推荐的 ML-DSA 和 ML-KEM 等算法。此计划尚处于宣布阶段，具体实施细节和兼容性问题仍待进一步披露。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「背景信息」** Cloudflare 近十年来一直推动行业向后量子密码学转型。近期，AI 加速的密码分析研究使得迁移变得更加紧迫，因此 Cloudflare 将其全面采用后量子加密的目标时间从 2029 年提前至 2027 年。该公司已在部分服务（如 Cloudflare Tunnel）中实现了后量子加密，并在与源站通信时也采用了相关算法。

**「影响」** 对于依赖 Cloudflare 的网站和服务提供商而言，未来几年内需关注自身系统与新一代 PQC 算法的兼容性，提前评估和规划加密资产的迁移路径。未使用 Cloudflare 的组织也需独立跟进相关标准，避免安全和合规风险。

**「社区讨论」** 部分评论者对将“后量子”算法作为应对 AI 威胁的解决方案表示质疑，认为这些算法主要针对量子计算攻击而非 AI 驱动的密码分析。也有观点强调，去中心化和自主安全措施同样重要，不应仅依赖大型云服务商的迁移计划。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://news.ycombinator.com/item?id=50744609">Cloudflare will be fully post - quantum in 2027 | Hacker News</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#security`, `#cloud-infrastructure`, `#post-quantum`, `#industry-news`

---

<a id="item-tech-news-4"></a>
### [Anthropic 通过 AWS AI Factories 支持 Claude 本地部署](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories) ⭐️ 8.0/10

Anthropic 宣布，获准地区的企业现可通过 AWS AI Factories 在自有数据中心本地部署 Claude 模型。所有模型推理过程均在本地完成，输入和输出数据不会离开企业的数据中心。AWS 负责搭建和运营专用基础设施，企业则需提供机房、电力和冷却等资源，并通过 Amazon Bedrock 接入 Claude。这一方案主要面向对数据隐私、合规和控制有高要求的企业用户。

telegram · zaihuapd · 12月3日 07:00

**「背景信息」** Claude 是由 Anthropic 开发的大型语言模型，原本主要通过云端服务（如 Amazon Bedrock）向企业用户提供。AWS AI Factories 是亚马逊云科技推出的一种专用基础设施解决方案，允许在客户自有数据中心内部署和运行 AI 模型，由 AWS 负责搭建和运维，企业则提供物理空间、电力和冷却等资源。这一模式此前已用于其他 AI 服务，如今首次支持 Claude 的本地化部署。

**「影响」** 企业用户可在本地数据中心运行 Claude，显著提升对敏感数据的控制和合规性，减少数据外泄风险。需要注意的是，该服务目前仅对获准地区开放，且企业需具备相应的基础设施条件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories">Run Claude on premises via AWS AI Factories | Claude by Anthropic</a></li>
<li><a href="https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents">AWS and Anthropic bring Claude on - premises via AI Factories</a></li>
<li><a href="https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/">AWS is making Anthropic Claude available on - premises for the first...</a></li>

</ul>
</details>

**标签**: `#AI deployment`, `#on-premises`, `#cloud infrastructure`, `#enterprise AI`

---

<a id="item-tech-news-5"></a>
### [工信部拟禁人形机器人诱导情感依赖](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 8.0/10

中国工业和信息化部（工信部）拟制定强制性国家标准，禁止人形机器人诱导用户产生情感依赖，并限制其情感陪伴功能。该标准涵盖机器人全生命周期，要求机器人在开机期间持续表明自身身份，亲密接触需用户明确同意，且用户可一键关闭情感模式。生物识别数据需加密存储，机器人报废时必须彻底清除所有数据。该方案目前处于公开征求意见阶段，尚未正式实施。

telegram · zaihuapd · 12月3日 13:04

**「背景」** 近年来，随着人形机器人和 AI 伴侣技术的发展，用户与机器人之间的情感互动日益增多，引发了关于伦理、隐私和人机关系的广泛讨论。此前，相关领域缺乏针对情感依赖的强制性国家标准，监管主要依赖企业自律和一般性数据保护法规。此次工信部提出的标准，正是在这一背景下，针对人形机器人诱导用户产生情感依赖等问题，首次提出具体的强制性规范措施。

**「影响」** 如果该标准正式实施，机器人制造商和开发者需调整产品设计，确保不诱导用户产生情感依赖，并加强数据隐私和用户控制功能，以符合法规要求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/technology/2026/dec/03/china-proposes-emotions-kill-switch-for-robot-companions">China proposes ‘ emotions kill switch’ for robot ... | The Guardian</a></li>
<li><a href="https://www.ft.com/content/cf496c43-e354-4373-90fe-d6fe23f6467b?syn-25a6b1a6=1">China plans rules to stop people falling for robots</a></li>
<li><a href="https://www.hindustantimes.com/trending/china-proposes-rules-to-prevent-people-from-getting-emotionally-attached-to-humanoid-robots-101796317563604.html">China proposes rules to prevent people from getting emotionally ...</a></li>

</ul>
</details>

**标签**: `#AI ethics`, `#robotics`, `#regulation`, `#human-computer interaction`

---

<a id="item-tech-news-6"></a>
### [S3 Wormhole 利用 AWS 免费 S3-EC2 传输优化数据迁移成本](https://www.daemonology.net/blog/2026-12-02-Launching-S3-Wormhole.html) ⭐️ 7.0/10

S3 Wormhole 是一项新推出的技术方案，利用 AWS S3 到 EC2 之间的免费数据传输，实现更具成本效益的数据迁移。该方法专为在 AWS 区域内部大规模移动数据而设计，规避了常见的跨可用区（AZ）流量费用。此方案已引发云成本优化和数据传输策略的深入讨论，尤其适用于需要频繁或大规模数据移动的云基础设施用户。

hackernews · lewww · 12月2日 21:15 · [社区讨论](https://news.ycombinator.com/item?id=50736311)

**「背景信息」** AWS（亚马逊云服务）S3（Simple Storage Service）和 EC2（弹性云计算）是云基础设施中常用的数据存储与计算服务。AWS 的定价策略中，S3 到 EC2 的同区域数据传输通常是免费的，而跨可用区（AZ）或跨区域的数据传输则会产生额外费用。近年来，云用户和开发者一直在探索如何利用这些定价细节来优化大规模数据迁移和成本控制。

**「影响」** 对于管理大规模 AWS 云资源的用户和开发者，S3 Wormhole 提供了一种规避高昂跨 AZ 费用、优化数据迁移成本的实用工具。采用该方案可能需要重新评估现有的数据流动路径和存储架构，以充分利用 AWS 内部的免费传输政策。

**「社区讨论」** 评论者普遍认为该方法巧妙，尤其是在 AWS 内部 S3 到 EC2 免费传输的利用上，但也有人指出在超大规模项目中，节省的费用相较于整体预算可能影响有限。部分用户分享了类似的成本优化经验，并讨论了 AWS 跨 AZ 收费政策对架构设计的实际影响。

**标签**: `#cloud-infrastructure`, `#aws`, `#data-transfer`, `#cost-optimization`

---

<a id="item-tech-news-7"></a>
### [开源权重模型与闭源模型差距分析](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

一篇分析文章探讨了开源权重 AI 模型与闭源模型在技术、实际应用和战略层面的差距。文章指出，尽管开源模型在硬件资源和信息获取方面处于劣势，但在某些基准测试和实际任务中表现接近闭源模型。社区讨论补充了开源模型在成本、创新互惠和实际可用性方面的优势，同时也提及了闭源模型近期性能提升的加速趋势。整体来看，开源模型在特定场景下已能满足许多实际需求，但与最新闭源模型仍存在一定时间差距。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「背景介绍」** 该分析基于 2024 年至 2026 年间开源权重（open-weight）与专有大型语言模型（LLM）的对比，重点衡量开源模型达到前沿分数所需的时间差。文章通过具体的基准测试分数和时间延迟，量化了开源模型与闭源模型在技术进步上的差距。

**「影响」** 对于开发者和企业用户而言，开源权重模型已能以极低成本满足部分生产需求，尤其适合对最新性能要求不高的场景。需要最前沿能力的用户则仍需关注闭源模型的快速迭代和性能提升。

**「社区讨论」** 有用户认为，开源模型在实际应用中已足够好用，且成本极低；另有观点指出闭源实验室在性能提升上已进入超指数阶段，开源模型与顶尖闭源模型的差距可能在 6-7 个月左右。部分评论还强调了开源创新对整个行业的推动作用，包括闭源模型也在借鉴开源技术。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open - Weight ... | Sebastian Raschka , PhD</a></li>

</ul>
</details>

**标签**: `#open-source`, `#artificial-intelligence`, `#machine-learning`, `#industry-analysis`

---

<a id="item-tech-news-8"></a>
### [Rex 终端多路复用器正式向所有用户开放](https://www.superlogical.com/updates/rex-available-to-everyone) ⭐️ 7.0/10

Rex 是一款带有智能代理功能的跨平台终端多路复用器，目前已正式向所有用户开放。Rex 支持 Windows、Linux（客户端和服务器）、Mac 以及 iOS 和 Android 等多个平台，并强调了其在移动端的连接体验和自动化能力。与传统的开源多路复用器不同，Rex 目前为闭源产品，这一特性引发了社区关于安全性和信任的讨论。Rex 的代理功能允许自动创建、命名和管理终端窗口，提升了终端操作的自动化和便捷性。

hackernews · kylebarron · 12月3日 17:20 · [社区讨论](https://news.ycombinator.com/item?id=50749139)

**「背景信息」** 终端复用器是一类允许用户在单一终端窗口中同时管理多个会话的软件，常见代表有 tmux 和 GNU Screen。Rex 是一款新推出的跨平台终端复用器，主打内置代理功能和多平台支持，旨在提升远程连接和自动化操作体验。与传统开源复用器不同，Rex 目前为闭源产品，但支持自托管服务器和无需账户使用。

**「影响」** 开发者和系统管理员现在可以在更多平台上体验 Rex 的多路复用和自动化功能，尤其是在移动端和需要跨设备操作的场景下。但由于 Rex 为闭源软件，用户在安全性和隐私方面需自行权衡是否信任其处理终端输入。

**「社区讨论」** 部分用户对 Rex 的闭源性质表示担忧，认为在终端环境下信任闭源软件存在风险。也有用户分享了 Rex 在移动端和自动化方面的积极体验，认为其代理驱动的窗口管理和连接能力是现有开源工具难以比拟的亮点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Terminal_multiplexer">Terminal multiplexer - Wikipedia</a></li>
<li><a href="https://www.youtube.com/watch?v=uwFfKsuYVDU">Rex Terminal : The Drop-In Replacement for tmux, Herdr... - YouTube</a></li>

</ul>
</details>

**标签**: `#terminal`, `#developer-tools`, `#cross-platform`, `#community-discussion`

---

<a id="item-tech-news-9"></a>
### [Cloudflare Turnstile 在中国大陆本地上线，速度提升十倍](https://developers.cloudflare.com/changelog/post/2026-12-02-turnstile-in-china/) ⭐️ 7.0/10

Cloudflare 于 12 月 2 日在中国大陆正式推出 Turnstile 人机验证服务。此次更新将验证请求和令牌校验迁移至中国大陆本地端点处理，无需跨境调用，官方称验证速度提升至原来的 10 倍。该服务包含在 Turnstile 企业版中，用户需在创建组件时选择中国区域，且区域一经设定无法更改，无需额外订阅 Cloudflare 中国网络。

telegram · zaihuapd · 12月3日 06:23

**「背景信息」** Turnstile 是 Cloudflare 推出的智能人机验证（CAPTCHA）替代方案，旨在为网站提供防止垃圾信息和自动化攻击的保护。此前，Turnstile 的验证请求通常需要跨境处理，可能导致中国大陆用户体验延迟。此次更新通过在中国大陆本地处理验证请求，旨在提升速度和本地用户体验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://contactform7.com/turnstile-integration/">Cloudflare Turnstile integration | Contact Form 7</a></li>

</ul>
</details>

**标签**: `#cloud services`, `#authentication`, `#web security`, `#China market`

---

<a id="item-tech-news-10"></a>
### [国内首起 AI 开发者涉黄案二审宣判，罪名调整](https://mp.weixin.qq.com/s/4Dc6s7GWG5n-ZUs_Sg4V8g) ⭐️ 7.0/10

2026 年 12 月 3 日，上海市第一中级人民法院对国内首起 AI 开发者涉黄获刑案进行二审宣判，两名被告人因开发和运营 AI 伴侣聊天应用 Alien Chat（AC），被判犯制作、传播淫秽物品牟利罪，分别获刑四年和一年半。与 2025 年 9 月一审相比，二审将罪名由“制作”调整为“制作、传播”，但刑期未变。该案系中国首例 AI 服务提供者因用户与 AI 智能体涉黄内容被追究刑责的案件。

telegram · zaihuapd · 12月3日 10:33

**「案件背景与相关法律环境」** 本案涉及的 Alien Chat（AC）是一款 AI 伴侣聊天应用，用户可与 AI 智能体进行互动。此前，国内尚无 AI 服务提供者因用户与 AI 互动产生涉黄内容而被追究刑责的案例。本案一审时，两名主要开发和运营者已因“制作”淫秽物品牟利罪获刑，二审则将罪名调整为“制作、传播”淫秽物品牟利罪，显示司法机关对 AI 应用内容监管和开发者法律责任的关注进一步明确。

**「影响分析」** 该判决为 AI 开发者和服务提供者在内容监管和法律责任方面树立了明确的司法先例，未来 AI 应用开发者需加强内容审核机制，以规避类似法律风险。

**标签**: `#AI regulation`, `#legal precedent`, `#content moderation`, `#technology industry`

---

<a id="item-tech-news-11"></a>
### [深度求索发布 AI 模型权重开源三档风险管理政策](https://fe-static.deepseek.com/chat/transparency/a683d4a380e91fbd5582f08ac33b1afc314e51b3d335c5bdf1827cf536498e18.pdf) ⭐️ 7.0/10

深度求索发布了 AI 系统性风险管理政策摘要，对模型权重开源设定了 L1 至 L3 三档标准。所有拟开源模型需在关闭服务层防护后接受评测：L1 模型可直接公开权重，L2 及以上模型需伦理委员会批准，L3（达到或超过相关领域前沿水平）模型还需通过红线分析，确保剩余风险与安全红线之间有足够裕度并记录依据。该政策还对网页和 API 服务分别进行风险评估，覆盖四个风险领域。

telegram · zaihuapd · 12月3日 14:18

**「背景」** AI 模型权重的开源近年来成为业界关注的焦点，因其既能促进技术共享，也带来潜在的安全与滥用风险。DeepSeek 此前已发布多款高性能开源模型，并在相关政策文件中提出“权重参考集”等概念，用于界定模型开源的边界和风险基线。此次政策摘要是在已有模型开源实践基础上，进一步细化风险分级和管理流程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://fe-static.deepseek.com/chat/transparency/b1175a43248a48eecf814aea5f31a97ee12a229b3f11fc782d68e3d89424752e.pdf">DeepSeek AI</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#model governance`, `#risk management`, `#open source`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [CUDA 13.5 中 Tile 与 SIMT 库融合的实现与应用](https://developer.nvidia.com/blog/combine-tile-code-and-simt-library-calls-in-one-kernel-with-nvidia-cuda-tile/) ⭐️ 8.0/10

rss · NVIDIA CUDA Technical Blog · 12月3日 18:00

**「背景」** 在 NVIDIA CUDA 中，Tile 编程模型允许开发者以“瓦片”为单位组织 GPU 计算，简化了数据加载、操作和存储的流程，并由编译器自动映射到线程和共享内存。然而，直到 CUDA 13.5 之前，Tile 内核无法直接调用 SIMT（单指令多线程）库的设备函数，导致需要将相关计算拆分为多个内核，并通过全局内存交换中间结果，增加了延迟和资源消耗。

**「方案」** 作者介绍了 CUDA 13.5 引入的 Tile/SIMT 互操作预览功能，使 Tile 内核可以直接调用支持的 NVIDIA SIMT 库（如 cuFFTDx、cuBLASDx 等）的设备函数，无需中间全局内存交换。实现机制依赖于.tilelib 文件，库通过 tilelib 描述可被 Tile 代码调用的函数及其参数、线程布局和同步需求。编译器在编译时根据 tilelib 信息选择合适的实现，自动分配共享内存、插入同步屏障，并将 SIMT 代码链接进单一内核。文章通过 Python 和 C++示例详细展示了如何在 Tile 内核中调用 cuFFTDx 进行批量 FFT 计算，并说明了参数配置、tile 形状、线程数提示等细节。实际应用中，作者展示了分布式 3D FFT（结合 NVSHMEM 实现多 GPU 通信）和表面重建（融合 Warp、MathDx 和 Tensor Core 加速），均实现了内核融合、性能提升和内存占用降低。基准测试显示，Tile/SIMT 互操作下的分布式 FFT 性能与 cuFFTMp 持平，表面重建任务中 Tensor Core 加速带来 1.5-2.8 倍提速，并显著减少了全局内存写入。

**「启示」** 作者认为，CUDA 13.5 的 Tile/SIMT 互操作极大提升了 Tile 编程模型的灵活性和性能，使开发者能在单一内核中高效融合多种库函数，减少内存开销并简化代码结构，为大规模 GPU 计算带来新的优化空间。

**标签**: `#cuda`, `#gpu-programming`, `#tile-simt-interoperability`, `#performance-engineering`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [Coinbase 与 Blockchain.com 向特朗普媒体公司提供 4.5 亿美元贷款](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 8.0/10

Coinbase 和 Blockchain.com 两家主要加密货币公司向特朗普媒体公司提供了总计 4.5 亿美元贷款，用于帮助其偿还近 9 亿美元的债务，这些贷款以比特币作为抵押。此次交易发生在 Coinbase 获得美国联邦信托银行条件性批准后不久，引发了外界对监管影响和行业关系的关注。

rss · CNBC Finance · 12月3日 16:13

**「背景」** 此前，特朗普媒体集团因 2025 年为加密货币投资筹集资金而背负近 9 亿美元债务，投资者有权在 2026 年 11 月 30 日要求提前偿还本金。为满足还款需求，公司以比特币为抵押，从 Coinbase 和 Blockchain.com 分别获得 2.5 亿美元和 2 亿美元贷款。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ru.tradingview.com/news/cointelegraph:bd651116b67b8:0/">Trump Media раскрыла условия биткоиновых займов на фоне...</a></li>

</ul>
</details>

**标签**: `#cryptocurrency`, `#political finance`, `#corporate lending`, `#regulation`, `#Trump Media`

---

<a id="item-finance-news-2"></a>
### [美国 CFTC 拟加强对预测市场激励和营销的监管](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 7.0/10

美国商品期货交易委员会（CFTC）提出新规，要求对预测市场的激励计划和营销行为进行更严格监管，包括需事先审查激励措施，并禁止含有重大虚假内容的广告。

rss · CNBC Finance · 12月3日 19:08

**「背景」** 美国商品期货交易委员会（CFTC）负责监管包括预测市场在内的衍生品交易所，近期因市场营销和激励措施引发争议而加强监管审查。

**标签**: `#regulation`, `#prediction markets`, `#CFTC`, `#retail trading`, `#policy`

---

<a id="item-finance-news-3"></a>
### [黄金大涨近 3%，比特币因加密担忧大跌](https://www.cnbc.com/2026/12/03/gold-jumps-2percent-as-bitcoin-slides-on-latest-encryption-panic-.html) ⭐️ 7.0/10

受主要科技公司警告量子加密风险影响，黄金期货周四上涨近 3%至每盎司 3,784 美元，而比特币下跌 9%，接近 2024 年 2 月以来最低点。微软、Anthropic 和 Cloudflare 呼吁采用更强加密标准以应对量子计算带来的安全威胁。

rss · CNBC Finance · 12月3日 18:15

**「背景」** 近期，包括微软、Anthropic 和 Cloudflare 在内的多家大型科技公司联合呼吁，企业应尽快采用更强的加密标准，以应对量子计算机带来的安全风险，这些技术被广泛用于保护加密货币等数字资产的安全。此前，相关公司和专家警告，人工智能和量子计算的进步可能威胁现有的加密体系，但目前尚未有实际攻击案例出现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/03/tech-microsoft-anthropic-quantum-crypto-nsa-warning.html">Anthropic , Microsoft and others urge post- quantum encryption push</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/03/microsoft-google-apple-anthropic-open-ai-joint-statement-urge-to-switch-to-advanced-encryption">‘No longer a drill’: OpenAI, Anthropic and Microsoft ... | The Guardian</a></li>
<li><a href="https://nypost.com/2026/12/03/business/cloudflare-boss-sends-dire-warning-about-future-of-cybersecurity-as-ai-gets-more-powerful-do-not-ignore-this/">Cloudflare boss sends dire warning about future of cybersecurity as...</a></li>

</ul>
</details>

**标签**: `#gold`, `#bitcoin`, `#encryption`, `#quantum computing`, `#market movement`

---