---
layout: default
title: "Horizon Summary: 2026-12-12 (ZH)"
date: 2026-12-12
lang: zh
---

> 从 35 条内容中筛选出 13 条重要资讯。

---

**科技新闻**
1. [OpenAI 发布 GPT-6.3 Astra：多模态与持久推理能力提升](#item-tech-news-1) ⭐️ 9.0/10
2. [TRACE 法案对开源 AI 模型托管平台的影响分析](#item-tech-news-2) ⭐️ 8.0/10
3. [Cosmopolitan v5.0 发布，提升跨平台 libc 能力](#item-tech-news-3) ⭐️ 8.0/10
4. [Jank 更名为 ClojureNative，成为官方原生 Clojure 方言](#item-tech-news-4) ⭐️ 8.0/10
5. [TensorFlow 进入维护模式引发关注](#item-tech-news-5) ⭐️ 8.0/10
6. [密码学研究者呼吁开放 AI 模型用于学术研究](#item-tech-news-6) ⭐️ 8.0/10
7. [iOS 沙箱逃逸漏洞 Hotd0g 公布，影响 15.0 至 17.3 RC](#item-tech-news-7) ⭐️ 8.0/10
8. [科学论文中未报告随机数生成的检测方法](#item-tech-news-8) ⭐️ 7.0/10
9. [Home Assistant 紧急安全更新并强制关闭旧版远程访问](#item-tech-news-9) ⭐️ 7.0/10
10. [密码学研究者呼吁开放 AI 模型用于漏洞研究](#item-tech-news-10) ⭐️ 7.0/10
11. [Kimi K3.1 Pro 大模型适配华为升腾超节点](#item-tech-news-11) ⭐️ 7.0/10

**财经新闻**
1. [Fed&\#x27;s Goolsbee worries that inflation is &\#x27;getting worse&\#x27;; Waller presses case for more hikes](#item-finance-news-1) ⭐️ 8.0/10
2. [内地与澳门将上线跨境支付通服务](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 发布 GPT-6.3 Astra：多模态与持久推理能力提升](https://openai.com/index/introducing-gpt-6-3-astra/) ⭐️ 9.0/10

OpenAI 正式发布旗舰大模型 GPT-6.3 Astra，并已向 ChatGPT Plus、Pro、Business、Edu、Enterprise 用户及 API 用户开放，API 价格保持不变（每百万输入 token 8 美元、输出 40 美元）。GPT-6.3 Astra 首次原生支持音频和视频理解，Plus、Pro、Business 用户的用量提升至上一代的 3 倍，API 推理速度提升 25%。新模型引入了“持久推理”模式，允许模型在单次请求中持续工作最长 24 小时，显著提升了复杂任务（如数学难题和 AI 硬件内核编写）的得分。官方自测显示，GPT-6.3 Astra 在 Terminal-Bench 4.1 上性能优于 Gemini 4 Neon 和 Claude Fable 5.2，且成本更低。

hackernews · sfkgtbor · 12月11日 18:57 · [社区讨论](https://news.ycombinator.com/item?id=50857431)

**「背景信息」** GPT-6.3 Astra 是 OpenAI 于 2026 年 12 月 11 日发布的旗舰大语言模型，作为 GPT-6.2 Astra 的直接继任者。该模型在 ChatGPT、Codex 以及 API（gpt-6.3-astra）中上线，API 定价与上一代保持一致。GPT-6.3 Astra 在团队协作、自动排查测试问题和遵循项目规范等方面进行了改进，并提升了模型的推理能力和多模态处理能力。

**「影响」** 现有 ChatGPT Plus、Pro、Business 及 API 用户可直接体验更高的用量上限和更快的响应速度，无需额外付费。开发者可利用音视频直接输入和持久推理能力，处理更复杂、多模态的任务，尤其适合需要长时间推理或多轮工具调用的场景。

**「社区讨论」** 多位用户认为 6.3 Astra 在写作清晰度、音视频生成和意图理解方面有显著提升，且“持久推理”模式为复杂任务带来新可能。但也有用户反馈，模型推理过程的可解释性仍有不足，难以追踪中间思路，影响问题定位和调优体验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-6-3-astra/">Introducing GPT ‑ 6 . 3 Astra | OpenAI</a></li>
<li><a href="https://llm-stats.com/models/gpt-6.3-astra">GPT - 6 . 3 Astra Benchmarks, Pricing &amp; Context Window</a></li>
<li><a href="https://flaviocopes.com/gpt-6-3-astra/">A deep dive into GPT - 6 . 3 Astra</a></li>

</ul>
</details>

**标签**: `#large-language-models`, `#AI-advancements`, `#multimodal`, `#OpenAI`, `#software-engineering`

---

<a id="item-tech-news-2"></a>
### [TRACE 法案对开源 AI 模型托管平台的影响分析](https://neilmacintyre.com/posts/trace-act/) ⭐️ 8.0/10

TRACE 法案是一项拟议中的美国立法，针对开源 AI 模型及其托管平台提出了新的合规和监管要求。分析指出，该法案可能要求模型托管方进行记录保存、用户身份核查（KYC）等操作，影响 Hugging Face 等平台及其用户。虽然法案声称不会直接禁止模型下载，但实际操作中，托管方可能因合规压力而限制模型获取。社区讨论认为，这将对开源 AI 生态、模型可访问性和行业竞争格局产生深远影响。

hackernews · neil\_macintyre · 12月12日 05:16 · [社区讨论](https://news.ycombinator.com/item?id=50862859)

**「背景信息」** TRACE 法案是一项美国两党提出的立法提案，要求像 Hugging Face 和 GitHub 这样的开源 AI 模型托管平台，对上传或下载强大 AI 模型和某些黑客工具的用户进行身份验证和登记。该法案的目标是追踪 AI 模型的使用，尤其关注由外国对手开发的工具。社区讨论认为，这一要求可能会影响开源模型的可访问性，并促使部分用户转向非美国托管平台。

**「影响」** 如果 TRACE 法案通过，开源模型托管平台和开发者将面临更高的合规成本和法律风险，可能导致部分模型下架或获取受限，影响中小开发者和研究者的可用性与创新空间。

**「社区讨论」** 有评论认为，虽然大型平台如 Hugging Face 可能因合规壁垒受益，但其创始团队公开反对该法案，担忧其对开源生态的负面影响。另有观点指出，法案虽未明令禁止下载，但实际合规压力可能导致模型获取受限，影响自由表达和生产力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50852005">Dario Amodei wants to destroy open LLMs through the TRACE Act ?</a></li>
<li><a href="https://www.semafor.com/article/12/09/2026/bipartisan-duo-wants-to-trace-ai-model-use">Bipartisan duo wants to trace AI model use | Semafor</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#open source`, `#regulation`, `#machine learning`

---

<a id="item-tech-news-3"></a>
### [Cosmopolitan v5.0 发布，提升跨平台 libc 能力](https://github.com/jart/cosmopolitan/releases/tag/5.0.0) ⭐️ 8.0/10

Cosmopolitan v5.0 是该跨平台 libc 的一次重要更新，带来了技术改进和更广泛的可移植性。此次发布修复了 errno 值的符号常量问题，简化了对 Rust 等语言的支持，并计划在下个版本移除相关的 C/C++ 语言变更。该库允许开发者构建可在多平台运行的单一二进制文件，适用于系统编程和工具开发领域。

hackernews · rowbin · 12月11日 23:10 · [社区讨论](https://news.ycombinator.com/item?id=50860580)

**「背景信息」** Cosmopolitan Libc 是一个旨在实现跨平台兼容性的 C 标准库，允许开发者构建可在多种操作系统（如 Linux、Windows、MacOS 等）上运行的单一二进制文件。此前的版本已被系统程序员和工具开发者用于提升软件的可移植性和部署便利性。该项目以其独特的“单文件可移植执行”理念受到关注，尤其适合需要在不同平台间无缝迁移的应用场景。

**「影响」** 对于需要跨平台部署的开发者，Cosmopolitan v5.0 的改进降低了与 Rust 等现代语言集成的难度，并为构建无需依赖本地 libc 的静态二进制提供了更好的基础。现有用户可期待更一致的行为和更少的兼容性障碍。

**「社区讨论」** 有开发者认为 errno 常量化的修复将极大改善 Rust 支持，解决了此前的主要障碍。另有用户分享了在老旧或受限硬件上部署 Cosmopolitan 的经验，强调其便携性和对历史/特殊环境的适用性。

**标签**: `#cross-platform`, `#libc`, `#software engineering`, `#open source`

---

<a id="item-tech-news-4"></a>
### [Jank 更名为 ClojureNative，成为官方原生 Clojure 方言](https://jank-lang.org/blog/2026-12-11-clojurenative/) ⭐️ 8.0/10

Jank 项目现已更名为 ClojureNative，并被正式认定为官方原生 Clojure 方言。这一变更意味着 ClojureNative 将作为 Clojure 生态系统中原生编译和性能优化方向的官方实现。此次更名是在 Clojure Conj 2026 会议上，由 Clojure 创始人 Rich Hickey 亲自提出并授权。该项目的定位和名称变化为关注原生性能的 Clojure 用户带来了更高的认可度和发展前景。

hackernews · sourdecor · 12月11日 18:53 · [社区讨论](https://news.ycombinator.com/item?id=50857365)

**「背景」** Jank 是一个受 Clojure 启发、面向原生编译的 Lisp 方言，旨在为 Clojure 生态带来更高的性能和原生平台兼容性。此前，Jank 作为独立项目存在，并未获得 Clojure 官方的命名或背书。Clojure 本身是一种基于 JVM 的函数式编程语言，原生编译一直是社区关注的方向。

**「影响」** ClojureNative 的官方地位有望吸引更多开发者和企业关注原生 Clojure 方案，促进相关生态工具和社区的发展。原 Jank 用户无需迁移代码，但应关注后续文档、包名等可能的命名调整。

**「社区讨论」** 多位社区成员表达了对更名的支持和对项目作者的认可，认为获得官方身份是对项目创新性的肯定。部分用户虽对原名有感情，但普遍认为加入 Clojure 官方体系利大于弊。

**标签**: `#programming languages`, `#Clojure`, `#native compilation`, `#open source`

---

<a id="item-tech-news-5"></a>
### [TensorFlow 进入维护模式引发关注](https://developers.googleblog.com/whats-new-in-tensorflow-222/) ⭐️ 8.0/10

社区讨论认为，TensorFlow 近期的更新及官方博客内容暗示该项目已进入维护模式，但官方并未明确使用“维护”一词。TensorFlow 作为机器学习领域的重要开源库，此举可能意味着其将不再进行重大功能开发，未来主要以修复和小幅更新为主。该变化对依赖 TensorFlow 的开发者和企业具有重要影响，尤其是在 PyTorch 和 JAX 等替代方案日益流行的背景下。由于缺乏官方明确声明，目前仍存在一定不确定性。

hackernews · bear\_with\_me · 12月11日 23:26 · [社区讨论](https://news.ycombinator.com/item?id=50860741)

**「背景信息」** TensorFlow 是由 Google 开发的开源机器学习框架，自 2015 年发布以来一直是深度学习领域的主流工具之一。根据多家媒体报道，随着 2.22 版本的发布，Google 宣布 TensorFlow 进入维护模式，即不再添加新功能，后续更新仅限于修复关键漏洞和依赖项更新。此前，Google 在 2026 年 3 月的 2.21 版本公告中已首次提出仅进行修复性维护，但“维护模式”这一表述主要来自媒体和社区总结，Google 官方公告未直接使用该词。相关硬件生态（如 Arm、Qualcomm、Intel 等）也已提前转向其他方案。

**「社区讨论」** 有用户指出，虽然社区普遍认为 TensorFlow 已进入维护模式，但官方文章并未直接提及此事。部分开发者分享了从 TensorFlow 转向 JAX 或继续使用 Keras 的经历，认为 Keras 维护良好且兼容性强。也有评论者调侃 TensorFlow 多年来实际上一直处于维护状态。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aiweekly.co/alerts/google-moves-tensorflow-into-maintenance-mode-at-222-release">Google Moves TensorFlow Into Maintenance Mode at 2.22 Release</a></li>
<li><a href="https://trustthebench.com/news/tensorflow-2-22-maintenance-mode">TensorFlow 2.22: Google keeps library on fixes-only path</a></li>
<li><a href="https://www.siliconreport.com/google-puts-tensorflow-into-maintenance-mode-with-version-2-22">Google puts TensorFlow into maintenance mode with version 2.22</a></li>

</ul>
</details>

**标签**: `#machine-learning`, `#tensorflow`, `#open-source`, `#industry-trends`

---

<a id="item-tech-news-6"></a>
### [密码学研究者呼吁开放 AI 模型用于学术研究](https://cryptography-letter.ai/) ⭐️ 8.0/10

一群密码学研究者发布公开声明，呼吁允许学术界访问先进的 AI 模型，以便进行密码学安全性研究。声明强调，开放访问对于发现和修复 AI 及密码学系统中的潜在漏洞至关重要，并对当前 AI 模型趋于封闭、受监管压力加大的趋势表示担忧。该声明未提出具体的访问机制，但明确反对过度限制学术研究者的使用权。此举引发了关于 AI 开放性、安全性与监管平衡的广泛讨论。

hackernews · johnwards · 12月11日 13:13 · [社区讨论](https://news.ycombinator.com/item?id=50852427)

**「背景」** 近期，Anthropic 和 OpenAI 等公司对其最先进的 AI 模型实施了更严格的访问限制，尤其是在涉及密码学研究的领域。这些公司出台的政策旨在防止模型被滥用，但也引发了学术界关于开放获取与安全监管之间平衡的讨论。此次公开信正是在这些公司宣布相关限制政策后，由密码学研究者发起，呼吁在防止滥用的前提下，为学术研究提供受控访问。

**「社区讨论」** 部分评论者认为，当前对 AI 模型的封闭趋势加剧，学术界获得访问权的呼吁正当且紧迫。也有观点质疑为何应优先赋予特定研究群体访问权，指出大型 AI 公司已在主动寻找安全漏洞，并认为顶尖专家有限访问也能推动前沿进展。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptography-letter.ai/">A Statement from Cryptography Researchers</a></li>
<li><a href="https://www.coingabbar.com/en/ai-cryptography-research-experts-urge-controlled-access">AI Cryptography Research : Why Experts Want AI Access</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#AI policy`, `#security`, `#open access`, `#research`

---

<a id="item-tech-news-7"></a>
### [iOS 沙箱逃逸漏洞 Hotd0g 公布，影响 15.0 至 17.3 RC](https://github.com/lostfnm/hotd0g) ⭐️ 8.0/10

安全研究人员 lostfnm 在 GitHub 公开了名为 Hotd0g 的 iOS 沙箱逃逸漏洞，影响范围涵盖 iOS 15.0 至 17.3 RC 版本。该漏洞允许应用越权读写其他应用的部分数据，突破了 iOS 沙箱的安全隔离机制。研究人员表示，早在 2026 年 7 月已向苹果报告该漏洞，但截至漏洞公开时仍未修复。漏洞的技术细节已在 GitHub 上发布，尚无官方补丁。

telegram · zaihuapd · 12月12日 01:13

**「漏洞背景」** iOS 沙箱机制旨在将每个应用的数据和执行环境隔离，防止应用间的越权访问。沙箱逃逸漏洞允许恶意应用突破这一隔离，访问或操作其他应用的数据，严重威胁用户隐私和系统安全。此前，类似的沙箱逃逸漏洞（如 CVE-2026-65354 和 CVE-2026-86961）已被披露，均涉及应用越权访问系统资源或其他应用数据的风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://app.opencve.io/cve/CVE-2026-65354">CVE-2026-65354 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://app.opencve.io/cve/CVE-2026-86961">CVE-2026-86961 - Vulnerability Details - OpenCVE</a></li>

</ul>
</details>

**标签**: `#security`, `#mobile`, `#vulnerability`, `#ios`

---

<a id="item-tech-news-8"></a>
### [科学论文中未报告随机数生成的检测方法](https://moreisdifferent.blog/p/detecting-random-number-generator) ⭐️ 7.0/10

一篇技术性文章介绍了检测科学论文中未报告的随机数生成的方法，关注于提升研究的可复现性和学术诚信。该方法旨在识别论文中可能存在的伪造或未披露的随机数据生成行为，尤其对软件工程、人工智能等领域具有现实意义。文章强调了相关工具和流程改进的必要性，并呼吁提升透明度和数据公开。虽然该方法尚未成为行业标准，但为学术界提供了新的技术思路。

hackernews · RachelF · 12月11日 21:40 · [社区讨论](https://news.ycombinator.com/item?id=50859662)

**「背景信息」** 近期，研究人员发现部分科学论文的数据中存在未报告的随机数生成器（RNG）输出。相关方法通过生成已知随机数生成器及种子的序列，并与论文表格、补充文件和矢量图中的数字进行比对，从而检测出这些未披露的随机数据。Blacklight 等研究诚信公司已利用该方法，在 Europe PMC 数据库中初步识别出约 500 篇疑似存在未报告 RNG 使用的论文。

**「影响」** 该方法为期刊、会议和研究人员提供了一种新的技术手段，有助于发现和纠正论文中的数据造假或不透明行为，从而提升学术成果的可信度和可复现性。若被广泛采用，可能推动更多研究数据和代码的公开，促进学术诚信建设。

**「社区讨论」** 部分评论者认为，论文若被发现使用伪造数据应自动撤稿，并建议开发自动检测工具以标记或撤回相关文献。也有观点强调，缺乏公开代码和数据的论文应被视为无效，呼吁学术出版物加强透明度和可复现性要求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://daily.dev/posts/detecting-unreported-random-number-generation-in-scientific-papers-92bx0b3qq">Detecting unreported random number generation in scientific ...</a></li>
<li><a href="https://moreisdifferent.blog/p/detecting-random-number-generator">Detecting random number generator usage in scientific datasets</a></li>

</ul>
</details>

**标签**: `#research integrity`, `#scientific reproducibility`, `#machine learning`, `#tools`

---

<a id="item-tech-news-9"></a>
### [Home Assistant 紧急安全更新并强制关闭旧版远程访问](https://ourl.co/155675) ⭐️ 7.0/10

Home Assistant 发布了 2026.12.2 版紧急安全更新，修复了其核心依赖 orjson 库的安全漏洞。此次更新将 orjson 替换为由安全公司维护的临时分支，要求用户同时升级 Core 和 Supervisor 至 2026.12.2。对于仍在运行 2026.12.1 及更早版本的用户，Home Assistant Link 云端远程访问功能将被强制关闭，用户需升级后方可恢复远程访问。用户可在 Nabu Casa 账号页面临时重新启用远程访问，或通过本地访问完成升级。

telegram · zaihuapd · 12月11日 11:27

**「背景信息」** 2026 年 12 月 10 日，安全公司 Trail of Bits 公开披露了 orjson（Home Assistant 用于处理 JSON 的 Python 库）中的严重安全漏洞。由于 orjson 官方维护者未及时修复漏洞，Home Assistant 团队在 2026.12.2 版本中将该库替换为由安全公司维护的临时分支，并紧急发布安全更新以应对风险。此前，orjson 的漏洞一直未获得上游修复，相关安全机构多次尝试联系维护者未果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/">Critical security update in Home Assistant 2026 .12.2</a></li>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of Bits Blog</a></li>

</ul>
</details>

**标签**: `#security`, `#open source`, `#software update`, `#smart home`

---

<a id="item-tech-news-10"></a>
### [密码学研究者呼吁开放 AI 模型用于漏洞研究](https://cryptography-letter.ai/) ⭐️ 7.0/10

2026 年 12 月 11 日，多位密码学研究者联合发表声明，呼吁 Anthropic 和 OpenAI 在防范滥用的前提下，向密码学界开放其前沿 AI 模型，以便用于查找密码算法的弱点。目前，这两家公司因担忧安全风险，限制了模型在相关安全研究中的使用。研究者指出，攻击者仍可利用其他模型寻找漏洞，限制防御方反而可能削弱整体安全防护。

telegram · zaihuapd · 12月12日 05:23

**「背景」** 近期，Anthropic 和 OpenAI 均承认其 AI 模型已能发现部分现有密码学算法的弱点，并因此对模型在安全研究领域的使用进行了限制。此前，研究人员和安全专家已多次讨论 AI 在密码分析和漏洞挖掘中的潜力，但主流 AI 公司出于滥用风险考虑，通常对模型访问权限进行严格管控。此次联名呼吁正是在此背景下提出，强调防御方研究受限可能导致安全劣势。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.scientificamerican.com/article/scientists-call-out-anthropic-openai-saying-preventing-ai-from-codebreaking-is-riskier-in-the-long-term/">Scientists call out Anthropic , OpenAI , saying... | Scientific American</a></li>
<li><a href="https://thehackernews.com/2026/12/openai-and-anthropic-confirm.html">OpenAI and Anthropic Confirm Internet Cryptography Weaknesses...</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#cryptography`, `#security research`, `#industry debate`

---

<a id="item-tech-news-11"></a>
### [Kimi K3.1 Pro 大模型适配华为升腾超节点](https://www.chinastarmarket.cn/detail/2560416) ⭐️ 7.0/10

Kimi 与华为升腾宣布已完成 K3.1 Pro 大模型在升腾超节点上的训练和推理适配，并进行了协同优化。此次适配包括在 128 卡的升腾 Atlas 950 SuperPOD 上完成 LoRA 微调验证，表明该大模型已能在国产 AI 硬件平台上高效运行。该成果是在 2026 升腾开源软件大会上公布的，具体技术细节和性能数据尚未披露。

telegram · zaihuapd · 12月12日 09:07

**「背景」** Kimi K3.1 Pro 是一款参数量高达 2.8 万亿的大型语言模型。华为升腾 Atlas 950 SuperPOD 是基于升腾 950 芯片的高性能 AI 计算集群，支持大规模模型的训练与推理。此次适配还涉及 LoRA 微调技术，并在 128 卡 Atlas 950 SuperPOD 上进行了验证，相关测试显示通过 Swap Core 缓存平均获得了 15% 的性能提升。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://pandaily.com/huawei-ascend-kimi-k3-1-pro-lora-fine-tuning-atlas-950-superpod">Huawei Ascend Adapts Kimi K 3 . 1 Pro for LoRA... - Pandaily</a></li>

</ul>
</details>

**标签**: `#AI hardware`, `#large language models`, `#model training`, `#China tech`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [Fed&\#x27;s Goolsbee worries that inflation is &\#x27;getting worse&\#x27;; Waller presses case for more hikes](https://www.cnbc.com/2026/12/11/chicago-fed-president-goolsbee-worries-that-inflation-is-getting-worse.html) ⭐️ 8.0/10

Senior Fed officials express concern over worsening inflation and signal further interest rate hikes, citing specific areas like services and electronics as key drivers.

rss · CNBC Finance · 12月11日 19:52

**标签**: `#Federal Reserve`, `#inflation`, `#interest rates`, `#monetary policy`, `#economic outlook`

---

<a id="item-finance-news-2"></a>
### [内地与澳门将上线跨境支付通服务](https://www.gov.mo/zh-hans/news/957139/) ⭐️ 7.0/10

中国人民银行与澳门金融管理局宣布，跨境支付通（内地-澳门）将于 2026 年 12 月 14 日上线，届时两地居民可享受实时跨境支付服务。

telegram · zaihuapd · 12月11日 14:32

**「背景」** 此前，内地与香港已推出类似的跨境支付通服务，实现两地居民和企业间的实时跨境支付和资金转账，提升了支付便利性和效率。

**「影响」** 该服务将提升内地与澳门居民及企业的跨境支付效率，便利经常项下人民币和澳门元的汇款。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.10100.com/article/65948892">跨 境 支 付 通 上线！！ - 大数 跨 境</a></li>

</ul>
</details>

**标签**: `#cross-border payments`, `#financial infrastructure`, `#China`, `#Macau`, `#banking`

---