---
layout: default
title: "Horizon Summary: 2026-12-12 (EN)"
date: 2026-12-12
lang: en
---

> From 35 items, 13 important content pieces were selected

---

**Technology News**
1. [OpenAI Releases GPT-6.3 Astra with Multimodal and Persistent Reasoning Upgrades](#item-tech-news-1) ⭐️ 9.0/10
2. [TRACE Act Raises Concerns for Open-Source AI Platforms](#item-tech-news-2) ⭐️ 8.0/10
3. [Cosmopolitan v5.0 Adds Technical Improvements and Portability](#item-tech-news-3) ⭐️ 8.0/10
4. [Jank Renamed to ClojureNative, Now Official Native Clojure Dialect](#item-tech-news-4) ⭐️ 8.0/10
5. [TensorFlow Reportedly Moves to Maintenance Mode](#item-tech-news-5) ⭐️ 8.0/10
6. [Cryptography Researchers Call for AI Model Access](#item-tech-news-6) ⭐️ 8.0/10
7. [iOS Hotd0g Sandbox Escape Vulnerability Disclosed](#item-tech-news-7) ⭐️ 8.0/10
8. [Detecting Hidden Random Number Use in Scientific Papers](#item-tech-news-8) ⭐️ 7.0/10
9. [Home Assistant Forces Remote Access Shutdown for Unpatched Versions](#item-tech-news-9) ⭐️ 7.0/10
10. [Researchers Urge Anthropic, OpenAI to Open Models for Crypto Research](#item-tech-news-10) ⭐️ 7.0/10
11. [Kimi K3.1 Pro Model Adapted for Huawei Ascend Supernodes](#item-tech-news-11) ⭐️ 7.0/10

**Financial News**
1. [Fed&\#x27;s Goolsbee worries that inflation is &\#x27;getting worse&\#x27;; Waller presses case for more hikes](#item-finance-news-1) ⭐️ 8.0/10
2. [Mainland China and Macau to Launch Real-Time Cross-Border Payment System](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI Releases GPT-6.3 Astra with Multimodal and Persistent Reasoning Upgrades](https://openai.com/index/introducing-gpt-6-3-astra/) ⭐️ 9.0/10

OpenAI has launched GPT-6.3 Astra, its new flagship model, now available to ChatGPT Plus, Pro, Business, Edu, Enterprise users, and via API at unchanged pricing \($8 per million input tokens, $40 per million output tokens\). GPT-6.3 Astra introduces native audio and video understanding, a persistent reasoning mode allowing tasks to run for up to 24 hours, and a 3x usage increase for eligible ChatGPT users. API speeds are improved by 25%, making Astra the fastest OpenAI frontier model to date. Benchmark results show Astra outperforming Gemini 4 Neon and Claude Fable 5.2 on Terminal-Bench 4.1 at a fraction of the cost per task.

hackernews · sfkgtbor · Dec 11, 18:57 · [Discussion](https://news.ycombinator.com/item?id=50857431)

**「Background」** GPT-6.3 Astra is OpenAI&\#x27;s latest flagship large language model, released on December 11, 2026. It succeeds GPT-6.2 Astra and is available through ChatGPT, Codex, and the OpenAI API, with unchanged pricing from the previous version. The model introduces improvements in reasoning, multimodal capabilities, and usability, building on the technical foundation of its predecessor.

**「Impact」** Developers and enterprise users can now build applications that leverage direct audio and video input, persistent multi-step reasoning, and faster response times without increased API costs. The 3x usage boost for ChatGPT Plus, Pro, and Business users enables more extensive experimentation and integration into workflows, while the persistent mode supports complex, long-running tasks such as research or code generation.

**「Community Discussion」** Users report significant improvements in writing clarity, audiovisual generation, and intent understanding compared to previous versions. Some users highlight the model&\#x27;s ability to process sound as tokens as a major advance, while others request more transparency in reasoning traces for better debugging and control during persistent tasks.

<details><summary>References</summary>
<ul>
<li><a href="https://llm-stats.com/models/gpt-6.3-astra">GPT - 6 . 3 Astra Benchmarks, Pricing &amp; Context Window</a></li>
<li><a href="https://flaviocopes.com/gpt-6-3-astra/">A deep dive into GPT - 6 . 3 Astra</a></li>

</ul>
</details>

**Tags**: `#large-language-models`, `#AI-advancements`, `#multimodal`, `#OpenAI`, `#software-engineering`

---

<a id="item-tech-news-2"></a>
### [TRACE Act Raises Concerns for Open-Source AI Platforms](https://neilmacintyre.com/posts/trace-act/) ⭐️ 8.0/10

The TRACE Act is a proposed U.S. bill that introduces new regulatory requirements for AI model hosting platforms, with particular implications for open-source AI models. The legislation includes provisions for record retention and reporting, which could affect the ability of platforms to freely distribute AI model weights. Community analysis highlights that while the bill does not explicitly authorize blocking downloads, its compliance requirements may indirectly restrict access to open models, especially for smaller players and those with limited resources. The bill has sparked significant debate among AI researchers, open-source advocates, and industry stakeholders regarding its potential to limit competition and open access.

hackernews · neil\_macintyre · Dec 12, 05:16 · [Discussion](https://news.ycombinator.com/item?id=50862859)

**「Background」** The TRACE Act is a proposed U.S. law that would require open-source AI model hosting platforms, such as Hugging Face and GitHub, to verify the identities of users who upload or download certain powerful AI models or tools. According to reporting, the bill targets models and tools developed by foreign adversaries and aims to introduce registration and record-keeping requirements for both uploaders and downloaders. This legislative move follows growing concerns about the potential misuse of advanced AI models and the need for increased oversight of their distribution.

**「Impact」** If enacted, the TRACE Act could increase compliance burdens for AI model hosts, potentially discouraging the distribution of open-weight models and making it harder for smaller organizations or individuals to participate in AI research and deployment. This may consolidate market power among larger, well-resourced platforms and reduce the availability of affordable, open AI tools.

**「Community Discussion」** Commenters are divided: some argue the bill creates a legal moat for established hosts like Hugging Face, while others note that such companies publicly oppose the legislation. There is widespread concern that the TRACE Act could undermine free speech, privacy, and the affordability of AI by restricting open access and favoring closed, proprietary models.

<details><summary>References</summary>
<ul>
<li><a href="https://www.semafor.com/article/12/09/2026/bipartisan-duo-wants-to-trace-ai-model-use">Bipartisan duo wants to trace AI model use | Semafor</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#open source`, `#regulation`, `#machine learning`

---

<a id="item-tech-news-3"></a>
### [Cosmopolitan v5.0 Adds Technical Improvements and Portability](https://github.com/jart/cosmopolitan/releases/tag/5.0.0) ⭐️ 8.0/10

Cosmopolitan v5.0 is a major release of the cross-platform libc that enables building single-binary executables for multiple operating systems. This update introduces technical improvements, including better errno handling, which removes the need for symbolic errno values and enhances compatibility with languages like Rust. The release continues to expand portability and usability for systems programmers and tool builders interested in cross-platform C/C++ and language runtime support.

hackernews · rowbin · Dec 11, 23:10 · [Discussion](https://news.ycombinator.com/item?id=50860580)

**「Background」** Cosmopolitan Libc is an open-source C library designed to enable the creation of highly portable, single-binary executables that can run on multiple operating systems without modification. It is particularly notable among systems programmers and tool builders for its unique approach to cross-platform compatibility, allowing developers to target Windows, Linux, macOS, and other platforms from a single codebase. Previous versions have been used in projects like Redbean, which demonstrates the library&\#x27;s ability to package web servers and other tools as universal binaries.

**「Impact」** Developers targeting Rust and other languages that rely on standard errno constants will benefit from improved compatibility, reducing the need for workarounds and custom patches. The update also makes it easier to build and deploy portable binaries across diverse environments, including constrained or legacy hardware.

**「Community Discussion」** Commenters praised the improved errno handling as a significant step for Rust support and discussed real-world adoption challenges, such as integrating Cosmopolitan with existing projects that currently use patched versions of Musl. Some users expressed interest in further extending Cosmopolitan&\#x27;s portability, including the possibility of supporting Android and iOS binary formats.

**Tags**: `#cross-platform`, `#libc`, `#software engineering`, `#open source`

---

<a id="item-tech-news-4"></a>
### [Jank Renamed to ClojureNative, Now Official Native Clojure Dialect](https://jank-lang.org/blog/2026-12-11-clojurenative/) ⭐️ 8.0/10

The programming language Jank is being renamed to ClojureNative and is now recognized as the official native Clojure dialect. This change was announced following an offer from Rich Hickey, the creator of Clojure, at Clojure Conj 2026. The rebranding signals formal integration into the Clojure ecosystem and positions ClojureNative as the primary option for native compilation within the Clojure community. The announcement has been met with enthusiasm from both the project&\#x27;s contributors and the broader Clojure user base.

hackernews · sourdecor · Dec 11, 18:53 · [Discussion](https://news.ycombinator.com/item?id=50857365)

**「Background」** Jank was an independent project aiming to provide a native-compiled dialect of the Clojure programming language, which traditionally runs on the Java Virtual Machine \(JVM\). Clojure itself is a popular functional language that emphasizes immutability and concurrency, but its reliance on the JVM has sometimes limited its use in native or resource-constrained environments. The renaming of Jank to ClojureNative and its recognition as the official native Clojure dialect reflects a formal integration into the broader Clojure ecosystem.

**「Impact」** Developers interested in native compilation for Clojure now have an officially endorsed dialect, which may lead to increased adoption, more robust community support, and greater legitimacy for native Clojure projects.

**「Community Discussion」** Commenters expressed mixed feelings about losing the &\#x27;Jank&\#x27; name but overwhelmingly supported the project&\#x27;s new status as the official native Clojure dialect. Several highlighted the significance of Rich Hickey&\#x27;s endorsement and encouraged others to explore ClojureNative&\#x27;s capabilities.

**Tags**: `#programming languages`, `#Clojure`, `#native compilation`, `#open source`

---

<a id="item-tech-news-5"></a>
### [TensorFlow Reportedly Moves to Maintenance Mode](https://developers.googleblog.com/whats-new-in-tensorflow-222/) ⭐️ 8.0/10

Community discussion suggests that TensorFlow, Google&\#x27;s widely used open-source machine learning library, is entering maintenance mode following the release of version 2.22. While the official release notes do not explicitly state this change, several users interpret the lack of major new features and the tone of recent updates as an indication that active development is winding down. This shift could signal a major change for developers and organizations that have relied on TensorFlow for production and research workloads.

hackernews · bear\_with\_me · Dec 11, 23:26 · [Discussion](https://news.ycombinator.com/item?id=50860741)

**「TensorFlow&\#x27;s Role and Recent Developments」** TensorFlow is a widely used open-source machine learning framework developed by Google, which has been central to many AI research and production systems since its initial release. According to multiple reports, with the release of TensorFlow 2.22, Google has officially stopped adding new features to the library, shifting it to a maintenance mode where only critical bug fixes and dependency updates will be provided. This transition was not explicitly labeled as &\#x27;maintenance mode&\#x27; in Google&\#x27;s own blog post, but the fixes-only policy was confirmed in both the official release notes and external reporting.

**「Impact」** Developers and organizations may need to reconsider their long-term plans for machine learning projects that depend on TensorFlow, as future innovation and support may be limited. Migration to alternative frameworks such as PyTorch or JAX could become more common if TensorFlow&\#x27;s development slows further.

**「Community Discussion」** Some commenters note that TensorFlow has felt stagnant for years, while others highlight that Keras, once tightly coupled with TensorFlow, remains actively maintained and stable. There is also discussion about which frameworks are now preferred for embedded and mobile deployments, reflecting uncertainty about TensorFlow&\#x27;s future role.

<details><summary>References</summary>
<ul>
<li><a href="https://aiweekly.co/alerts/google-moves-tensorflow-into-maintenance-mode-at-222-release">Google Moves TensorFlow Into Maintenance Mode at 2.22 Release</a></li>
<li><a href="https://trustthebench.com/news/tensorflow-2-22-maintenance-mode">TensorFlow 2.22: Google keeps library on fixes-only path</a></li>
<li><a href="https://www.siliconreport.com/google-puts-tensorflow-into-maintenance-mode-with-version-2-22">Google puts TensorFlow into maintenance mode with version 2.22</a></li>

</ul>
</details>

**Tags**: `#machine-learning`, `#tensorflow`, `#open-source`, `#industry-trends`

---

<a id="item-tech-news-6"></a>
### [Cryptography Researchers Call for AI Model Access](https://cryptography-letter.ai/) ⭐️ 8.0/10

A group of cryptography researchers has issued a public statement advocating for access to advanced AI models for cryptographic research. Their letter highlights concerns about increasing regulatory and industry pressure to restrict access to powerful AI systems, arguing that open access is essential for academic scrutiny and the discovery of vulnerabilities. The statement references historical debates over cryptography openness and raises questions about the balance between security, regulation, and research freedom. The signatories reportedly include a majority of cirg.org members, indicating significant support within the cryptography research community.

hackernews · johnwards · Dec 11, 13:13 · [Discussion](https://news.ycombinator.com/item?id=50852427)

**「Background」** Anthropic and OpenAI have recently implemented policies restricting access to their most advanced AI models, citing concerns about misuse. In response, a group of cryptography researchers published a statement on December 11, 2026, urging these companies to provide the cryptography community with controlled access to state-of-the-art models under safeguards. The researchers argue that such access is necessary for academic scrutiny and the discovery of vulnerabilities, which are essential for advancing cryptographic security.

**「Impact」** If policymakers or AI companies respond to this advocacy, cryptography researchers could gain greater access to advanced AI models, potentially accelerating the discovery of vulnerabilities and improving cryptographic security. However, ongoing regulatory and industry trends toward restricting access may limit the practical effect of the statement.

**「Community Discussion」** Commenters draw parallels to the 1990s &\#x27;Crypto Wars,&\#x27; noting renewed tensions between openness and government control. Some argue that the researchers&\#x27; case for privileged access is weak, questioning why academic researchers should be prioritized over internal security teams at AI companies, while others emphasize the importance of open models for independent scrutiny.

<details><summary>References</summary>
<ul>
<li><a href="https://cryptography-letter.ai/">A Statement from Cryptography Researchers</a></li>
<li><a href="https://www.coingabbar.com/en/ai-cryptography-research-experts-urge-controlled-access">AI Cryptography Research : Why Experts Want AI Access</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#AI policy`, `#security`, `#open access`, `#research`

---

<a id="item-tech-news-7"></a>
### [iOS Hotd0g Sandbox Escape Vulnerability Disclosed](https://github.com/lostfnm/hotd0g) ⭐️ 8.0/10

Security researcher lostfnm has publicly disclosed a critical iOS sandbox escape vulnerability named Hotd0g, which allows applications to read and write certain data belonging to other apps. The vulnerability reportedly affects iOS versions from 15.0 up to the 27.3 Release Candidate. As of the disclosure, the issue remains unpatched despite being reported to Apple on July 24, 2026. Technical details and proof-of-concept code are available on GitHub.

telegram · zaihuapd · Dec 12, 01:13

**「iOS Sandbox and Escape Vulnerabilities」** iOS uses a sandboxing mechanism to isolate apps from each other and restrict their access to system resources, aiming to protect user data and device integrity. Sandbox escape vulnerabilities allow malicious or compromised apps to bypass these restrictions, potentially accessing or modifying data belonging to other apps or the system itself. Previous vulnerabilities of this type have led to significant security risks, including unauthorized data access and device compromise.

**「Impact」** Users of affected iOS versions are at risk of unauthorized data access between apps, potentially exposing sensitive information until Apple releases a fix. Developers and organizations should be aware of the vulnerability and monitor for updates or mitigations from Apple.

<details><summary>References</summary>
<ul>
<li><a href="https://app.opencve.io/cve/CVE-2026-65354">CVE-2026-65354 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://app.opencve.io/cve/CVE-2026-86961">CVE-2026-86961 - Vulnerability Details - OpenCVE</a></li>

</ul>
</details>

**Tags**: `#security`, `#mobile`, `#vulnerability`, `#ios`

---

<a id="item-tech-news-8"></a>
### [Detecting Hidden Random Number Use in Scientific Papers](https://moreisdifferent.blog/p/detecting-random-number-generator) ⭐️ 7.0/10

A recent article presents technical methods for detecting unreported or potentially fraudulent random number generation in scientific papers. The work highlights the challenges of ensuring reproducibility and research integrity, particularly in fields like machine learning and software engineering. The article discusses both the methodological approach and the broader implications for scientific transparency. While not a new standard, the techniques offer a timely tool for identifying questionable research practices.

hackernews · RachelF · Dec 11, 21:40 · [Discussion](https://news.ycombinator.com/item?id=50859662)

**「Background」** Recent scrutiny of scientific literature has revealed that some published papers contain data generated by random number generators \(RNGs\) without disclosure. Detection methods involve generating sequences from known RNGs and seeds, then matching these against numbers found in published tables, supplementary files, and graphics. Blacklight, a research integrity company, recently identified and published a list of 500 papers from Europe PMC suspected of unreported RNG usage, following an anonymous PubPeer comment that highlighted the issue.

**「Impact」** Researchers and reviewers may gain new tools to identify papers with undisclosed or suspicious random number usage, potentially leading to increased scrutiny, retractions, or demands for greater transparency in published research. This could encourage more open sharing of code and data to support reproducibility.

**「Community Discussion」** Commenters debated the need for stricter consequences for papers using fake data, such as automatic retraction and marking retracted works in bibliographies. Others emphasized the importance of open-source code and data for reproducibility, while some criticized the article&\#x27;s reliance on AI-generated opinions as insufficiently scholarly.

<details><summary>References</summary>
<ul>
<li><a href="https://daily.dev/posts/detecting-unreported-random-number-generation-in-scientific-papers-92bx0b3qq">Detecting unreported random number generation in scientific ...</a></li>
<li><a href="https://moreisdifferent.blog/p/detecting-random-number-generator">Detecting random number generator usage in scientific datasets</a></li>

</ul>
</details>

**Tags**: `#research integrity`, `#scientific reproducibility`, `#machine learning`, `#tools`

---

<a id="item-tech-news-9"></a>
### [Home Assistant Forces Remote Access Shutdown for Unpatched Versions](https://ourl.co/155675) ⭐️ 7.0/10

Home Assistant has released an urgent security update \(version 2026.12.2\) to address a vulnerability in its orjson dependency. The update replaces orjson with a temporary branch maintained by a security company. Users running version 2026.12.1 or earlier will have their Home Assistant Link cloud remote access forcibly disabled until they upgrade both Core and Supervisor to 2026.12.2. Affected users can temporarily re-enable remote access via their Nabu Casa account page or regain access after completing the upgrade.

telegram · zaihuapd · Dec 11, 11:27

**「Background」** Home Assistant is an open source smart home platform that relies on the orjson Python library for handling JSON data. On December 10, 2026, security researchers from Trail of Bits publicly disclosed critical vulnerabilities in orjson, and attempts to have the maintainer patch these issues were unsuccessful. As a result, Home Assistant released version 2026.12.2, replacing orjson with a secure, company-maintained fork to address the vulnerabilities.

<details><summary>References</summary>
<ul>
<li><a href="https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/">Critical security update in Home Assistant 2026 .12.2</a></li>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of Bits Blog</a></li>

</ul>
</details>

**Tags**: `#security`, `#open source`, `#software update`, `#smart home`

---

<a id="item-tech-news-10"></a>
### [Researchers Urge Anthropic, OpenAI to Open Models for Crypto Research](https://cryptography-letter.ai/) ⭐️ 7.0/10

A group of cryptography researchers has issued a joint public statement urging Anthropic and OpenAI to revise their policies and allow controlled access to their advanced AI models for cryptographic vulnerability research. The researchers argue that, while both companies have previously restricted such use due to concerns about exposing cryptographic weaknesses, these limitations may disadvantage defenders since attackers can still use alternative models. The statement calls for a balance between preventing misuse and enabling the security community to identify and address cryptographic flaws.

telegram · zaihuapd · Dec 12, 05:23

**「Background」** Anthropic and OpenAI have previously restricted access to their advanced AI models for cryptographic research, citing concerns about potential misuse. These companies have acknowledged that their models have revealed weaknesses in some commonly used cryptographic algorithms, but have limited researcher access to prevent abuse. Cryptography researchers argue that such restrictions hinder defenders more than attackers, as malicious actors may still find ways to exploit vulnerabilities using other models.

<details><summary>References</summary>
<ul>
<li><a href="https://cryptography-letter.ai/">A Statement from Cryptography Researchers</a></li>
<li><a href="https://www.scientificamerican.com/article/scientists-call-out-anthropic-openai-saying-preventing-ai-from-codebreaking-is-riskier-in-the-long-term/">Scientists call out Anthropic , OpenAI , saying... | Scientific American</a></li>
<li><a href="https://thehackernews.com/2026/12/openai-and-anthropic-confirm.html">OpenAI and Anthropic Confirm Internet Cryptography Weaknesses...</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#cryptography`, `#security research`, `#industry debate`

---

<a id="item-tech-news-11"></a>
### [Kimi K3.1 Pro Model Adapted for Huawei Ascend Supernodes](https://www.chinastarmarket.cn/detail/2560416) ⭐️ 7.0/10

Kimi and Huawei Ascend have completed the adaptation and optimization of the K3.1 Pro large model for both training and inference on Ascend supernodes. The adaptation includes successful LoRA fine-tuning validation on a 128-card Atlas 950 SuperPOD, and the model&\#x27;s inference was adapted on the first day. This demonstrates the K3.1 Pro model&\#x27;s compatibility with Huawei&\#x27;s domestic AI hardware ecosystem, specifically the Ascend platform.

telegram · zaihuapd · Dec 12, 09:07

**「Background」** Huawei&\#x27;s Ascend Atlas 950 SuperPOD is a high-performance AI hardware platform designed to support large-scale model training and inference, and has recently been showcased as a domestic alternative to NVIDIA GPUs in China. The Kimi K3.1 Pro is a large language model, reportedly with 2.8 trillion parameters, and LoRA \(Low-Rank Adaptation\) is a technique for efficient fine-tuning of large models. The adaptation and optimization of K3.1 Pro for Ascend supernodes, including validation of LoRA fine-tuning on a 128-card Atlas 950 SuperPOD, demonstrates the growing capability of domestic AI infrastructure to support advanced AI workloads.

**「Impact」** Organizations using Huawei Ascend hardware can now train and deploy the K3.1 Pro large model, including performing LoRA fine-tuning on large-scale Atlas 950 SuperPOD clusters. This may reduce reliance on foreign AI hardware for large model workloads in China.

<details><summary>References</summary>
<ul>
<li><a href="https://pandaily.com/huawei-ascend-kimi-k3-1-pro-lora-fine-tuning-atlas-950-superpod">Huawei Ascend Adapts Kimi K 3 . 1 Pro for LoRA... - Pandaily</a></li>
<li><a href="https://www.agentsflare.com/posts/waic--950-kimi-k3-28-29--gemini--mistral-openai--hugging-face-ai-">WAIC 2026, Kimi K3 and Gemini Cuts: AI Stacks Diverge | AgentsFlare</a></li>

</ul>
</details>

**Tags**: `#AI hardware`, `#large language models`, `#model training`, `#China tech`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed&\#x27;s Goolsbee worries that inflation is &\#x27;getting worse&\#x27;; Waller presses case for more hikes](https://www.cnbc.com/2026/12/11/chicago-fed-president-goolsbee-worries-that-inflation-is-getting-worse.html) ⭐️ 8.0/10

Senior Fed officials express concern over worsening inflation and signal further interest rate hikes, citing specific areas like services and electronics as key drivers.

rss · CNBC Finance · Dec 11, 19:52

**Tags**: `#Federal Reserve`, `#inflation`, `#interest rates`, `#monetary policy`, `#economic outlook`

---

<a id="item-finance-news-2"></a>
### [Mainland China and Macau to Launch Real-Time Cross-Border Payment System](https://www.gov.mo/zh-hans/news/957139/) ⭐️ 7.0/10

The People&\#x27;s Bank of China and the Macau Monetary Authority announced that a real-time cross-border payment system between mainland China and Macau will launch on December 14, 2026, enabling residents to make instant payments in renminbi and Macau pataca.

telegram · zaihuapd · Dec 11, 14:32

**「Background」** Mainland China and Hong Kong previously launched a similar real-time cross-border payment system, allowing residents to transfer funds instantly between the two regions&\#x27; banks.

**「Impact」** This new system will make cross-border transactions faster and more convenient for individuals and businesses operating between mainland China and Macau.

<details><summary>References</summary>
<ul>
<li><a href="https://www.10100.com/article/65948892">跨 境 支 付 通 上线！！ - 大数 跨 境</a></li>

</ul>
</details>

**Tags**: `#cross-border payments`, `#financial infrastructure`, `#China`, `#Macau`, `#banking`

---