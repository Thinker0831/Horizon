---
layout: default
title: "Horizon Summary: 2026-12-08 (ZH)"
date: 2026-12-08
lang: zh
---

> 从 38 条内容中筛选出 17 条重要资讯。

---

**科技新闻**
1. [21 年 Linux 内核漏洞允许通过 IPv6 绕过防火墙](#item-tech-news-1) ⭐️ 9.0/10
2. [英伟达、微软、OpenAI 与 Notion 组建智能体联盟](#item-tech-news-2) ⭐️ 9.0/10
3. [Zoom 自定义视频编解码器发现零日 RCE 漏洞](#item-tech-news-3) ⭐️ 8.0/10
4. [TeamViewer 修复 CVSS 10.0 级远程代码执行漏洞链](#item-tech-news-4) ⭐️ 8.0/10
5. [Linux 4.11 及以上内核曝出 TCP 端口劫持漏洞](#item-tech-news-5) ⭐️ 8.0/10
6. [Telegram 修复音频消息远程代码执行漏洞](#item-tech-news-6) ⭐️ 8.0/10
7. [Cohere Transcribe 2 发布开放权重语音识别模型](#item-tech-news-7) ⭐️ 7.0/10
8. [AI 时代学习软件开发是否还有意义？](#item-tech-news-8) ⭐️ 7.0/10
9. [AI 技能是否已变得无关紧要？](#item-tech-news-9) ⭐️ 7.0/10
10. [Cohere Transcribe 2 模型及其实时转录 Web 应用发布](#item-tech-news-10) ⭐️ 7.0/10
11. [哈佛研究：仅 2.9%美消费者为 AI 付费，主流厂商留存率低](#item-tech-news-11) ⭐️ 7.0/10
12. [GitHub Copilot Fusion 推出自动模型路由并降本](#item-tech-news-12) ⭐️ 7.0/10
13. [阿里巴巴发布 HappyWan 视频生成模型，最长生成 45 秒视频](#item-tech-news-13) ⭐️ 7.0/10
14. [微软发布基于千问 3.5 的本地 AI 自动化模型 Sico-GUI](#item-tech-news-14) ⭐️ 7.0/10

**财经新闻**
1. [美联储预计将加息至 4%-4.25%，未来政策面临更大挑战](#item-finance-news-1) ⭐️ 8.0/10
2. [Kalshi 请求最高法院暂缓审理体育预测市场监管案](#item-finance-news-2) ⭐️ 7.0/10
3. [特斯拉终止与 SpaceX 合并谈判](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [21 年 Linux 内核漏洞允许通过 IPv6 绕过防火墙](https://orca.security/resources/blog/21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets/) ⭐️ 9.0/10

研究人员披露了一个存在长达 21 年的 Linux 内核漏洞，攻击者可利用特制的 IPv6 数据包绕过防火墙规则。该漏洞影响 Linux 内核的网络堆栈，尤其涉及 Netfilter 的连接跟踪和分片重组代码，可能影响大量运行旧内核的服务器、路由器及其他设备。该问题目前已被公开，修复情况需关注各发行版的补丁发布。漏洞利用条件为攻击者能够向目标设备发送特制 IPv6 分片数据包。

hackernews · talboren · 12月7日 21:20 · [社区讨论](https://news.ycombinator.com/item?id=50800830)

**「背景」** Linux 内核是许多服务器、路由器和嵌入式设备的核心操作系统组件，负责处理网络流量和安全策略。IPv6 是互联网协议的最新版本，支持更大的地址空间和改进的网络功能，但其分片（fragmentation）机制一直被认为是网络安全的薄弱环节。Netfilter 是 Linux 内核中的一个关键子系统，用于实现防火墙和连接跟踪等网络安全功能，历史上曾因分片处理不当导致多次安全漏洞。

**「影响」** 受影响的系统如果未及时更新内核补丁，可能导致防火墙规则被绕过，管理接口等敏感服务暴露在公网，增加被攻击和入侵的风险。系统管理员需尽快评估自身环境内核版本并部署相关安全更新。

**「社区讨论」** 有用户指出，许多运行旧内核的路由器和设备可能都已受到影响，认为应假定设备已被攻破。多位评论者讨论了 IP 分片机制带来的安全隐患，认为分片相关代码长期是网络安全漏洞的根源之一。

**标签**: `#linux`, `#security`, `#networking`, `#kernel`, `#vulnerability`

---

<a id="item-tech-news-2"></a>
### [英伟达、微软、OpenAI 与 Notion 组建智能体联盟](https://www.bloomberg.com/news/articles/2026-12-07/nvidia-openai-microsoft-unite-to-make-ai-agents-more-useful) ⭐️ 9.0/10

英伟达、微软、OpenAI 和 Notion 宣布成立“智能体联盟”，旨在推动 AI 智能体在不同平台间的数据与上下文共享。该联盟以 MCP、AGENTS.md、Agent Skills 和 Agent Plugins 等现有规范为基础，计划扩展并完善相关标准，同时鼓励其他厂商加入或通过标准 API 实现兼容。联盟明确，用户的对话历史、长期记忆和偏好等内部状态将保留在原平台，不会被强制共享。此举主要解决企业在多智能体工具间切换时需重复上传文档和指令的问题。

telegram · zaihuapd · 12月8日 02:11

**「背景介绍」** AI 智能体（Agent）是指能够自主执行任务、与用户或其他系统交互的人工智能软件。近年来，随着企业对自动化和智能化需求的提升，市面上出现了多种智能体平台，但它们之间的数据和上下文难以互通，导致用户在不同平台间切换时体验割裂。为解决这一问题，业界逐步推动智能体标准化和互操作性，相关规范如 MCP、AGENTS.md、Agent Skills 和 Agent Plugins 已初步提出。

**「影响」** 企业和开发者有望通过联盟推动的标准，实现不同 AI 智能体平台间更顺畅的数据和上下文流转，减少重复操作，提高多智能体协作效率。但用户的敏感数据仍受限于原平台，需关注各平台间的实际兼容性和隐私保护措施。

**标签**: `#AI agents`, `#interoperability`, `#industry alliance`, `#standards`, `#enterprise AI`

---

<a id="item-tech-news-3"></a>
### [Zoom 自定义视频编解码器发现零日 RCE 漏洞](https://mrbruh.com/zoom/) ⭐️ 8.0/10

一位安全研究员发现了 Zoom 自定义视频编解码器中的零日远程代码执行（RCE）漏洞。这一漏洞影响 Zoom 这一主流通信平台，攻击者可通过特制视频流在受害者设备上执行任意代码。目前尚无证据表明该漏洞已被修复或公开披露补丁，Zoom 用户面临潜在安全风险。

hackernews · mtlynch · 12月8日 01:32 · [社区讨论](https://news.ycombinator.com/item?id=50803168)

**「背景信息」** Zoom 是全球广泛使用的视频会议和协作平台，支持视频会议、聊天、网络研讨会等多种功能。其核心依赖于自定义的视频编解码器，用于高效传输和处理音视频数据。编解码器层面的安全漏洞，尤其是零日远程代码执行（RCE）漏洞，可能允许攻击者在用户设备上执行任意代码，带来严重的安全风险。

**「影响」** 受影响的 Zoom 用户在未修复前可能遭受远程攻击，尤其是企业和高价值目标。建议用户在漏洞修复前采取隔离运行、限制权限等防护措施，减少潜在风险。

**「社区讨论」** 部分用户表示，因客户或供应商要求仍不得不使用 Zoom，但会通过虚拟机或受限浏览器隔离风险。也有评论指出，A/V 软件普遍存在安全隐患，呼吁对类似 FFmpeg 等常用组件加强安全审查。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.zoom.com/">One platform to connect | Zoom</a></li>

</ul>
</details>

**标签**: `#security`, `#remote-code-execution`, `#video-codecs`, `#software-vulnerabilities`

---

<a id="item-tech-news-4"></a>
### [TeamViewer 修复 CVSS 10.0 级远程代码执行漏洞链](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/) ⭐️ 8.0/10

TeamViewer 官方于 12 月 7 日披露并修复了影响客户端的严重远程代码执行漏洞链，CVSS 3.1 评分高达 10.0。桌面版已在 15.84.7 版本中修复，所有受支持平台均已发布补丁。官方称目前无漏洞被利用的迹象，并已在服务器端增加防护措施：未更新设备仅允许此前成功连接过的伙伴访问。建议所有用户尽快升级，无法立即更新的用户应暂停相关应用和服务。

hackernews · gaybees · 12月7日 11:35 · [社区讨论](https://news.ycombinator.com/item?id=50793983)

**「背景信息」** TeamViewer 是一款广泛用于远程桌面访问和支持的软件。此次披露的漏洞链被分配了 CVE-2026-125690，CVSS 评分为 10.0，属于最高级别的安全威胁。此前并无公开报道显示该漏洞已被利用，且官方已为所有受支持平台发布了修复版本。

**「影响」** 受影响的 TeamViewer 用户若未及时更新，设备将无法接受新的远程连接，只有已建立过连接的伙伴可继续访问，这可能影响远程支持和运维流程。企业和个人用户需尽快升级以恢复正常使用并消除安全隐患。

**「社区讨论」** 有用户建议优先使用浏览器版本以降低本地客户端风险，但也承认这并非绝对安全。另有观点呼吁 TeamViewer 提供仅支持端功能，类似 SSH 的 client/server 模式，以减少被控端暴露面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/teamviewer-warns-of-critical-cvss-100.html">TeamViewer Warns of Critical CVSS 10 . 0 Flaw That Could Allow...</a></li>
<li><a href="https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/">TV- 2026 -1017</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerability`, `#remote-access`, `#software-updates`

---

<a id="item-tech-news-5"></a>
### [Linux 4.11 及以上内核曝出 TCP 端口劫持漏洞](https://www.openwall.com/lists/oss-security/2026/12/07/3) ⭐️ 8.0/10

自 Linux 内核 4.11 版本起，存在一个安全漏洞，允许非特权用户劫持 TCP 端口。这一漏洞影响多用户系统和共享环境，攻击者可在获得 shell 权限后利用该漏洞劫持本应由其他服务占用的端口。漏洞影响范围广泛，涉及大量仍在使用受影响内核版本的部署。部分缓解措施包括使用 SELinux 端口策略和审计工具（如 auditd）监控异常端口操作。

hackernews · acossta · 12月7日 21:06 · [社区讨论](https://news.ycombinator.com/item?id=50800677)

**「背景信息」** Linux 是一种基于 Linux 内核的类 Unix 操作系统，广泛应用于服务器、桌面和嵌入式系统。Linux 内核自 1991 年首次发布以来，经历了多次版本迭代，不同发行版通常会集成不同版本的内核。内核的安全性对于多用户和共享环境尤为重要，因为内核漏洞可能允许非特权用户获得本不应有的访问权限或干扰系统服务。

**「影响」** 受影响系统的管理员需尽快升级内核或采取额外安全措施，否则攻击者可能在获得低权限访问后进一步控制关键服务端口，威胁系统安全。

**「社区讨论」** 有用户指出该漏洞主要威胁多用户共享主机，且若服务支持 IPv6 或端口绑定有额外权限限制则不受影响。另有建议通过 SELinux 端口标签和 auditd 规则进行监控和缓解。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Linux">Linux - Wikipedia</a></li>

</ul>
</details>

**标签**: `#linux`, `#security`, `#vulnerability`, `#systems`

---

<a id="item-tech-news-6"></a>
### [Telegram 修复音频消息远程代码执行漏洞](https://x.com/k_firsov/status/2129867812432732298) ⭐️ 8.0/10

安全研究员披露，Telegram 存在一个高危远程代码执行（RCE）漏洞，攻击者可通过发送特制音频消息，在用户播放后执行恶意代码，影响 iOS、Android 及桌面端。Telegram 官方已确认漏洞源自 FFmpeg，并在 8.1.2 版中修复，iOS 和 Android 版数月前已采用该安全版本。具体漏洞细节、受影响版本及 CVE 编号尚未公开，建议用户尽快升级至最新版以防风险。该问题同样可能影响其他使用 FFmpeg 的音视频应用。

telegram · zaihuapd · 12月7日 11:11

**「背景信息」** Telegram 是一款跨平台即时通讯应用，支持发送文本、语音、视频等多媒体消息。此次披露的漏洞涉及远程代码执行（RCE），即攻击者可通过特制音频消息诱使用户播放，从而在设备上执行恶意代码。该漏洞被认为与开源多媒体处理库 FFmpeg 有关，目前尚未分配 CVE 编号，受影响版本范围和技术细节尚未公开，但 Telegram 官方已确认发布了修复补丁。

<details><summary>参考链接</summary>
<ul>
<li>Telegram&#x27;s Pavel Durov says voice message flaw has been patched</li>
<li>Telegram Voice Message RCE: One Tap on Play Runs Code - Cyber Kendra</li>
<li>Telegram Voice Message Bug Triggers One-Tap Code Execution | Mallory</li>

</ul>
</details>

**标签**: `#security`, `#remote-code-execution`, `#messaging`, `#vulnerability`, `#software-update`

---

<a id="item-tech-news-7"></a>
### [Cohere Transcribe 2 发布开放权重语音识别模型](https://cohere.com/blog/transcribe-2) ⭐️ 7.0/10

Cohere 发布了 Transcribe 2，这是一个开放权重的自动语音识别（ASR）模型，面向开发者和社区免费开放。该模型主打高准确率，支持本地部署，适用于多种硬件和应用场景。社区用户反馈其在日常使用和专业术语识别方面表现出色，但也有用户指出其在某些基准测试和特定场景下准确率仍不及 Whisper v3 等成熟模型。

hackernews · handfuloflight · 12月7日 19:49 · [社区讨论](https://news.ycombinator.com/item?id=50799662)

**「背景信息」** Cohere 是一家专注于大型语言模型和 AI 产品的公司，服务对象涵盖金融、医疗、制造、能源等受监管行业。该公司成立于 2019 年，致力于为企业提供自动化和数据洞察相关的 AI 解决方案。Transcribe 2 的发布属于其在自动语音识别（ASR）领域的最新进展。

**「影响」** 开发者和企业可以免费获得并本地部署 Cohere Transcribe 2，无需依赖云端服务或闭源模型，从而提升数据隐私和定制能力。对于需要高准确率语音转写的实际应用，用户需根据自身场景评估其与现有模型（如 Whisper v3）的表现差异。

**「社区讨论」** 部分用户高度评价 Transcribe 2 在日常和专业语音识别中的准确性，尤其是在快速、含有技术术语的语音输入下表现稳定。但也有用户通过实际基准测试指出，其在某些场景下的词错误率（WER）约为 Whisper v3 的两倍，提示在特定应用中仍有提升空间。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Cohere">Cohere - Wikipedia</a></li>
<li><a href="https://cohere.com/">Enterprise AI: Private, Secure, Customizable | Cohere</a></li>

</ul>
</details>

**标签**: `#speech-recognition`, `#open-source`, `#machine-learning`, `#AI-tools`

---

<a id="item-tech-news-8"></a>
### [AI 时代学习软件开发是否还有意义？](https://news.ycombinator.com/item?id=50797973) ⭐️ 7.0/10

一篇在 Hacker News 上广泛讨论的帖子提出，随着 AI 加速软件开发，学习软件工程技能是否仍然值得。发帖者分享了自己花费三年时间开发时间追踪应用的经历，并表达了对 AI 未来可能快速生成类似应用的担忧，引发了社区关于技术技能价值和职业规划的深入讨论。讨论涉及 AI 可能使部分技能过时、学习本身的意义，以及未来应关注哪些能力。该话题对软件工程师和 AI 从业者具有现实意义。

hackernews · dylanhouli · 12月7日 17:37

**「背景信息」** 人工智能（AI）是一种使计算机和机器能够模拟人类学习、理解、解决问题、决策和创造力的技术。与传统软件只能按照预设指令执行不同，AI 能通过分析数据、识别模式进行自我学习和适应，能够协助完成诸如回答问题、生成文本、编写代码等任务。近年来，AI 在软件开发等领域的能力提升，引发了关于技术技能学习价值的广泛讨论。

**「社区讨论」** 部分评论者认为，学习本身的过程和对基础原理的理解依然有价值，即使这些技能未必直接带来市场回报。也有观点建议，未来应注重与 AI 协作、提升问题解决能力，而不是单纯积累知识点。讨论中还提到，产品的市场成功更多取决于用户体验和实际功能，而非开发者的个人经历。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ibm.com/think/topics/artificial-intelligence">What is artificial intelligence ( AI )? - IBM</a></li>
<li><a href="https://www.snhu.edu/about-us/newsroom/stem/what-is-ai">What is AI ? | SNHU</a></li>

</ul>
</details>

**标签**: `#AI impact`, `#software engineering`, `#career development`, `#community discussion`

---

<a id="item-tech-news-9"></a>
### [AI 技能是否已变得无关紧要？](https://news.ycombinator.com/item?id=50796504) ⭐️ 7.0/10

一篇在 Hacker News 上广泛讨论的帖子质疑“AI 技能”在当前模型能力提升下是否仍然重要，认为用户的领域知识和模型本身的能力几乎决定了最终产出质量。作者指出，虽然完全不会用 AI 工具会影响结果，但具体的 AI 工具使用技巧、工作流或项目管理框架等对最终成果的影响有限。讨论强调，随着 AI 模型不断进步，工具层面的专门技能可能会被模型能力所取代，领域知识的重要性则愈发突出。

hackernews · nonethewiser · 12月7日 15:39

**「背景信息」** 随着生成式 AI 模型（如 GPT 和 DALL·E）的能力不断提升，用户与 AI 的交互方式也在发生变化。过去，提示工程（prompt engineering）被认为是一项重要技能，但有观点认为，随着模型智能的增强，这类技能的重要性正在减弱，用户的领域知识和模型本身的能力变得更加关键。这一讨论反映了业界对 AI 技能与领域知识相对价值的持续关注。

**「社区讨论」** 多位评论者认为，AI 技能的价值正在发生变化：有用户指出，AI 技能更多体现在了解 AI 能做什么、如何高效利用 AI 完成跨领域任务，而不是具体操作技巧。也有观点认为，随着 AI 模型进步，许多原本依赖技巧获得的优势会被新模型吸收或淘汰，真正持久的能力是领域知识和问题解决能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://medium.com/@notsokarda/paper-weekly-as-ai-models-get-better-will-prompting-still-matter-3e41208cee3d">This Week In AI Research| As AI models get better, will... | Medium</a></li>

</ul>
</details>

**标签**: `#AI workflows`, `#skills`, `#software engineering`, `#industry trends`

---

<a id="item-tech-news-10"></a>
### [Cohere Transcribe 2 模型及其实时转录 Web 应用发布](https://simonwillison.net/2026/Dec/7/transcribe-2/) ⭐️ 7.0/10

Cohere 发布了开源的 Transcribe 2 语音转文本模型，包括一个完整版本（4.32GB）和一个轻量级 Nano 版本（933MB），均采用 Apache 2.0 许可证。开发者基于该模型构建了一个 Web 应用，支持上传音频、麦克风录音及实时转录功能，并可在本地运行。该模型在 Hugging Face OpenASR 榜单上表现良好，且支持多种使用场景。实时转录功能通过检测音频中的短暂停顿并分段处理实现，尽管模型本身并未直接支持实时流式转录。

rss · Simon Willison · 12月7日 21:46

**「背景信息」** Cohere Transcribe 2 是 Cohere 推出的开源自动语音识别（ASR）模型，包含一个 20 亿参数的主模型和一个 4.5 亿参数的 Nano 版本，均以 Apache 2.0 许可证发布。该模型支持 14 种语言，具备词级时间戳、自动语言检测和可选的逐字或清洁转录模式，是 2026 年 3 月发布的 cohere-transcribe-03-2026 的继任者。Transcribe 2 在英文识别任务上据称达到了开源模型中的最低词错误率。

**「影响」** 开发者和研究人员现在可以免费使用 Cohere Transcribe 2 模型进行本地语音转文本实验，并可通过该 Web 应用快速集成实时转录功能，降低了部署和测试门槛。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cohere.com/blog/transcribe-2">Cohere Transcribe 2 : Open -Weight Speech Recognition | Cohere</a></li>
<li><a href="https://audiotale.net/articles/cohere-transcribe-2-open-apache-2-0-speech-model-4-39-english-wer-runs-on-vllm">Cohere Transcribe 2 : open Apache 2.0 speech model , 4.39...</a></li>
<li><a href="https://huggingface.co/CohereLabs/cohere-transcribe-2.0">CohereLabs/ cohere - transcribe - 2 .0 · Hugging Face</a></li>

</ul>
</details>

**标签**: `#speech-to-text`, `#open source`, `#AI models`, `#web applications`

---

<a id="item-tech-news-11"></a>
### [哈佛研究：仅 2.9%美消费者为 AI 付费，主流厂商留存率低](https://fortune.com/2026/12/06/ai-subscription-retention-harvard-study/) ⭐️ 7.0/10

哈佛商学院一项工作论文基于 1.74 亿美国消费者和 1140 亿笔银行卡交易数据，发现截至 2026 年 4 月，仅有 2.9%的美国消费者为主流生成式 AI 服务（包括 OpenAI、Anthropic、谷歌和 xAI）付费。这些厂商的年留存率仅为 20%至 45%。研究还显示，用户对价格极为敏感，价格上涨 10%会导致需求下降 46%，绝大多数付费用户选择月费不超过 30 美元的基础套餐。

telegram · zaihuapd · 12月7日 09:28

**「背景信息」** 生成式 AI 服务近年来在全球范围内快速发展，主流厂商如 OpenAI、Anthropic、谷歌和 xAI 均已推出面向消费者的付费产品。此前，关于消费者实际付费率和用户留存的公开数据较为稀缺，因此该哈佛商学院团队通过大规模银行卡交易数据分析，为行业提供了更为量化的用户行为洞察。

**标签**: `#AI adoption`, `#market analysis`, `#user retention`, `#industry trends`

---

<a id="item-tech-news-12"></a>
### [GitHub Copilot Fusion 推出自动模型路由并降本](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/) ⭐️ 7.0/10

GitHub 宣布 Copilot Fusion 正式向所有 Copilot 套餐用户开放，支持自动按任务选择最合适的代码生成模型，并提供三档性能强度。官方称 Fusion Max 档在 Artificial Analysis 编程智能体指数中排名第一，且单任务成本约为 Claude Code 搭配 Opus 5.5 的三分之一。费用按所用模型的标准费率计价，所有付费套餐在 2026 年底前享受七折优惠。

telegram · zaihuapd · 12月8日 00:23

**「背景信息」** GitHub Copilot Fusion 基于此前 HydraFusion 项目的多模型编排能力，现已正式向所有 Copilot 用户开放。该功能支持自动模型选择，并提供 Standard、High 和 Max 三档强度，适用于 VS Code、Copilot 应用、Copilot CLI 及 JetBrains IDEs。Fusion Max 在独立的 Artificial Analysis 编程智能体基准测试（Index v2.0）中表现突出，成为同类产品中的佼佼者。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dataist.ai/news/github-copilot-fusion-nears-opus-5-5-at-half-the-benchmark-cost/">GitHub Copilot Fusion nears Opus 5.5 at half the benchmark cost</a></li>
<li><a href="https://hello.doclang.workers.dev/pwd9000/project-hydrafusion-github-copilot-stops-picking-a-model-and-starts-building-a-workflow-4lh5">From Project HydraFusion to GitHub Copilot Fusion : Model ...</a></li>

</ul>
</details>

**标签**: `#AI coding assistants`, `#software engineering tools`, `#product announcement`, `#cost optimization`

---

<a id="item-tech-news-13"></a>
### [阿里巴巴发布 HappyWan 视频生成模型，最长生成 45 秒视频](https://www.happywan.cn/) ⭐️ 7.0/10

阿里巴巴推出了新一代视频生成模型 HappyWan，单次最长可生成 45 秒连续视频。该模型支持多模态输入，最多可接收 70 个参考输入，包括 50 张图片、10 段视频和 10 段音频。输出视频分辨率支持 480P、720P 和 1080P。当前公告未披露具体技术细节或开放使用方式。

telegram · zaihuapd · 12月8日 01:11

**「背景信息」** 近年来，生成式人工智能（AIGC）领域快速发展，多个科技公司陆续推出了基于文本、图片等多模态输入的视频生成模型。此前，主流视频生成模型多以较短时长和单一输入类型为主，难以实现高分辨率和长时长的视频输出。阿里巴巴作为中国领先的科技企业，近年来在人工智能和多媒体内容生成领域持续投入研发。

**标签**: `#video generation`, `#AI models`, `#machine learning`, `#multimodal AI`

---

<a id="item-tech-news-14"></a>
### [微软发布基于千问 3.5 的本地 AI 自动化模型 Sico-GUI](https://www.ithome.com/1/038/385.htm) ⭐️ 7.0/10

微软于 12 月 5 日发布了本地 AI 模型 Sico-GUI，该模型基于阿里巴巴千问 3.5 开发，支持在本地识别安卓应用界面并根据指令执行点击、滑动或输入等操作。Sico-GUI 提供 8 亿至 90 亿参数的四种规格，最大模型在 AndroidWorld 的 116 项任务测试中完成率为 61.5%，最小模型为 29%。该模型以 MIT 协议在 Hugging Face 免费开放下载，但在安卓真机上运行需额外配置。值得注意的是，微软此次未采用自家 Phi 系列模型。

telegram · zaihuapd · 12月8日 06:05

**「背景信息」** Sico-GUI 是微软基于阿里巴巴开源大模型 Qwen 3.5（千问 3.5）开发的本地 AI 模型系列，具备多模态能力，能够通过截屏识别安卓应用界面并自动执行操作。Qwen 3.5 是阿里巴巴推出的开源大语言模型系列，支持多种参数规模，允许第三方在其基础上进行定制开发。微软此次选择 Qwen 3.5 而非自家 Phi 或 MAI 系列模型，体现了对外部开源模型的采纳和二次创新能力。

<details><summary>参考链接</summary>
<ul>
<li>Microsoft Releases Sico-GUI AI Models for Android Automation: ADB Setup and Benchmark Results</li>
<li>Microsoft releases Sico-GUI, which Android agent fits your PC</li>
<li>Sico-GUI-9B: Microsoft Android Agent, 61.5% AndroidWorld | explainx.ai Blog</li>

</ul>
</details>

**标签**: `#AI models`, `#open source`, `#Android automation`, `#Microsoft`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储预计将加息至 4%-4.25%，未来政策面临更大挑战](https://www.cnbc.com/2026/12/07/fed-rate-hike-december-2026-outlook.html) ⭐️ 8.0/10

市场普遍预计美联储本周将把基准利率上调 0.25 个百分点至 4%-4.25%区间，这是实际结果。尽管通胀仍高于 2%的目标，但未来加息决策将因就业市场走弱和经济信号不一而变得更加复杂。

rss · CNBC Finance · 12月7日 20:42

**「背景」** 此前美联储为应对高通胀持续加息，但近期美国就业增长放缓和经济数据出现分歧，令货币政策前景不确定。

**标签**: `#Federal Reserve`, `#interest rates`, `#monetary policy`, `#US economy`, `#inflation`

---

<a id="item-finance-news-2"></a>
### [Kalshi 请求最高法院暂缓审理体育预测市场监管案](https://www.cnbc.com/2026/12/07/kalshi-wants-scotus-to-punt-on-sports-prediction-markets-case.html) ⭐️ 7.0/10

预测市场平台 Kalshi 要求美国最高法院暂缓审理关于体育相关事件合约由联邦还是州政府监管的案件，理由是商品期货交易委员会（CFTC）近期出台的新规尚未被下级法院审理。此前联邦上诉法院对此监管权归属出现分歧，最高法院尚未决定是否受理该案。

rss · CNBC Finance · 12月7日 20:14

**「背景」** 此前，美国联邦第三巡回上诉法院裁定，只有联邦政府有权监管与体育相关的预测市场，而新泽西州则请求最高法院审理此案，以争取州政府对这类市场的监管权。该案涉及州与联邦政府在体育预测市场监管权上的分歧，且已有多个州和相关行业团体呼吁最高法院明确监管归属。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arstechnica.com/tech-policy/2026/09/nj-urges-scotus-to-rule-that-kalshi-sports-bets-are-gambling-not-swaps/">Supreme Court urged to let states regulate sports bets on prediction ...</a></li>
<li><a href="https://news.bloomberglaw.com/us-law-week/bets-on-alito-show-supreme-court-tangled-in-prediction-markets">Bets on Alito Show Supreme Court Tangled in Prediction Markets</a></li>
<li><a href="https://ipredicta.co/learn/new-jersey-s-supreme-court-petition-in-the-kalshi-case/">New Jersey Kalshi Supreme Court Petition Explained</a></li>

</ul>
</details>

**标签**: `#regulation`, `#prediction markets`, `#Supreme Court`, `#derivatives`, `#gambling law`

---

<a id="item-finance-news-3"></a>
### [特斯拉终止与 SpaceX 合并谈判](https://api3.cls.cn/share/article/2555265?os=ios&amp;amp;sv=8.8.5&amp;amp;app=cailianpress&amp;amp;selected=) ⭐️ 7.0/10

特斯拉于 12 月 7 日向美国证券交易委员会（SEC）提交文件，宣布因未能就估值等关键条款达成一致，正式终止与 SpaceX 的潜在业务合并谈判。此前双方均已成立特别委员会专门负责相关谈判。

telegram · zaihuapd · 12月7日 12:22

**「背景」** 特斯拉是一家美国电动汽车和清洁能源公司，主要生产电动汽车、太阳能产品和储能系统。SpaceX 则是一家专注于航天运输的美国公司，两者均由埃隆·马斯克领导。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Tesla,_Inc.">Tesla , Inc. - Wikipedia</a></li>

</ul>
</details>

**标签**: `#Tesla`, `#SpaceX`, `#mergers and acquisitions`, `#corporate governance`, `#SEC filings`

---