---
layout: default
title: "Horizon Summary: 2026-12-08 (EN)"
date: 2026-12-08
lang: en
---

> From 38 items, 17 important content pieces were selected

---

**Technology News**
1. [21-Year-Old Linux Kernel Flaw Allows IPv6 Firewall Bypass](#item-tech-news-1) ⭐️ 9.0/10
2. [NVIDIA, Microsoft, OpenAI, and Notion Form AI Agent Alliance](#item-tech-news-2) ⭐️ 9.0/10
3. [Zero-Day RCE Found in Zoom&\#x27;s Custom Video Codec](#item-tech-news-3) ⭐️ 8.0/10
4. [TeamViewer Patches Critical Remote Code Execution Vulnerability](#item-tech-news-4) ⭐️ 8.0/10
5. [Linux Kernel TCP Port Hijack Vulnerability Since 4.11](#item-tech-news-5) ⭐️ 8.0/10
6. [Telegram Patched RCE Vulnerability in Audio Message Playback](#item-tech-news-6) ⭐️ 8.0/10
7. [Cohere Transcribe 2 Releases Open-Weight Speech Recognition Model](#item-tech-news-7) ⭐️ 7.0/10
8. [HN Debate: Is Learning Software Engineering Still Worthwhile Amid AI Progress?](#item-tech-news-8) ⭐️ 7.0/10
9. [Debate: Is &\#x27;AI Skill&\#x27; Becoming Irrelevant as Models Advance?](#item-tech-news-9) ⭐️ 7.0/10
10. [Web App Showcases Cohere Transcribe 2 Live Speech-to-Text](#item-tech-news-10) ⭐️ 7.0/10
11. [Harvard Study: Only 2.9% of US Consumers Pay for Generative AI](#item-tech-news-11) ⭐️ 7.0/10
12. [GitHub Copilot Fusion Adds Model Routing, Claims Top Performance at Lower Cost](#item-tech-news-12) ⭐️ 7.0/10
13. [Alibaba Releases HappyWan Video Generation Model with 45-Second Output](#item-tech-news-13) ⭐️ 7.0/10
14. [Microsoft Releases Sico-GUI AI Model for Android Automation](#item-tech-news-14) ⭐️ 7.0/10

**Financial News**
1. [Federal Reserve Expected to Raise Interest Rates Amid Mixed Economic Signals](#item-finance-news-1) ⭐️ 8.0/10
2. [Kalshi Asks Supreme Court to Delay Sports Prediction Market Case](#item-finance-news-2) ⭐️ 7.0/10
3. [Tesla Ends Merger Talks with SpaceX](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [21-Year-Old Linux Kernel Flaw Allows IPv6 Firewall Bypass](https://orca.security/resources/blog/21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets/) ⭐️ 9.0/10

A vulnerability present in the Linux kernel for 21 years allows attackers to bypass firewalls by sending specially crafted IPv6 packets. The flaw affects the kernel&\#x27;s handling of fragmented IPv6 packets, specifically within Netfilter&\#x27;s connection tracking code, and could expose routers, servers, and other Linux-based devices to unauthorized access. This issue impacts systems running unpatched or outdated kernels, making a wide range of devices potentially vulnerable. The flaw has only recently been discovered and publicized, highlighting a significant and longstanding security risk.

hackernews · talboren · Dec 7, 21:20 · [Discussion](https://news.ycombinator.com/item?id=50800830)

**「Background」** The Linux kernel is the core component of most Linux-based operating systems, responsible for managing system resources and hardware communication. Netfilter is a framework within the Linux kernel that provides firewall and packet filtering capabilities, widely used to secure network traffic. IPv6, the successor to IPv4, introduces new networking features and packet handling mechanisms, including fragmentation at the sending host, which has historically been a complex area prone to security vulnerabilities.

**「Impact」** System administrators and organizations running Linux-based devices with unpatched kernels are at risk of firewall bypass and potential compromise, especially if IPv6 is enabled. Immediate patching or mitigation is necessary to protect affected systems from exploitation.

**「Community Discussion」** Commenters note that many routers and devices may be exposed if running outdated kernels, and express concern that fragmentation in IP protocols continues to be a recurring source of security bugs. Some suggest that IP fragmentation should be eliminated entirely due to its history of enabling such vulnerabilities.

**Tags**: `#linux`, `#security`, `#networking`, `#kernel`, `#vulnerability`

---

<a id="item-tech-news-2"></a>
### [NVIDIA, Microsoft, OpenAI, and Notion Form AI Agent Alliance](https://www.bloomberg.com/news/articles/2026-12-07/nvidia-openai-microsoft-unite-to-make-ai-agents-more-useful) ⭐️ 9.0/10

NVIDIA, Microsoft, OpenAI, and Notion have formed an industry alliance to promote interoperability and standardization for AI agents across platforms. Initiated by Notion, the alliance aims to address the fragmentation of enterprise AI agent tools, where users often need to re-upload documents and instructions when switching platforms. The group will build on existing standards such as MCP, AGENTS.md, Agent Skills, and Agent Plugins, and plans to expand these standards while inviting other vendors to join or support compatibility via standard APIs. Importantly, user-specific data like conversation history and preferences will remain on the original platform and will not be forcibly shared.

telegram · zaihuapd · Dec 8, 02:11

**「Background」** AI agents are software entities designed to perform tasks autonomously or assist users by interacting with data and applications. As enterprise adoption of AI agents has grown, a lack of interoperability and standardization has led to fragmented workflows, requiring users to repeatedly transfer context and data between platforms. Existing efforts such as MCP, AGENTS.md, Agent Skills, and Agent Plugins have begun to address these issues by proposing shared specifications for agent capabilities and integration.

**「Impact」** For enterprise users and developers, this alliance could reduce integration friction and enable smoother workflows between different AI agent platforms, though some user data will remain siloed due to privacy and platform boundaries.

**Tags**: `#AI agents`, `#interoperability`, `#industry alliance`, `#standards`, `#enterprise AI`

---

<a id="item-tech-news-3"></a>
### [Zero-Day RCE Found in Zoom&\#x27;s Custom Video Codec](https://mrbruh.com/zoom/) ⭐️ 8.0/10

A security researcher has discovered a zero-day remote code execution \(RCE\) vulnerability in Zoom&\#x27;s proprietary video codec. This flaw allows attackers to potentially execute arbitrary code on a victim&\#x27;s machine simply by exploiting the way Zoom processes video streams. The vulnerability affects users of Zoom&\#x27;s desktop client, though the exact versions and patch status are not specified in the available information. The issue raises significant concerns due to Zoom&\#x27;s widespread use in both business and personal communications.

hackernews · mtlynch · Dec 8, 01:32 · [Discussion](https://news.ycombinator.com/item?id=50803168)

**「Background」** A zero-day remote code execution \(RCE\) vulnerability refers to a security flaw that is unknown to the software vendor and can be exploited by attackers to execute arbitrary code on affected systems. Zoom is a widely used video conferencing platform that employs custom video codecs to handle audio and video streams. Vulnerabilities in such codecs can be particularly dangerous, as they may be triggered simply by joining a meeting or receiving a specially crafted media stream, potentially compromising user devices without further interaction.

**「Impact」** Users of Zoom&\#x27;s desktop client are at risk of remote compromise until a patch is released and applied. Organizations relying on Zoom for sensitive communications should consider additional security measures, such as running Zoom in isolated environments, until the vulnerability is addressed.

**「Community Discussion」** Commenters expressed frustration with Zoom&\#x27;s security track record and discussed workarounds like running Zoom in virtual machines or restricted browsers. Some highlighted that vulnerabilities in audio/video software are often overlooked, and called for more proactive security research in similar tools.

**Tags**: `#security`, `#remote-code-execution`, `#video-codecs`, `#software-vulnerabilities`

---

<a id="item-tech-news-4"></a>
### [TeamViewer Patches Critical Remote Code Execution Vulnerability](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/) ⭐️ 8.0/10

TeamViewer has disclosed and patched a critical remote code execution vulnerability chain \(CVSS 10.0\) affecting its desktop clients, with the fix available in version 15.84.7. The company reports no evidence of exploitation and has not released technical details. As an interim server-side mitigation, devices running unpatched versions now only accept connections from previously connected partners. Users unable to update immediately are advised to stop using affected applications and services.

hackernews · gaybees · Dec 7, 11:35 · [Discussion](https://news.ycombinator.com/item?id=50793983)

**「Background」** TeamViewer is a widely used remote access and support software. The disclosed vulnerability chain, tracked as CVE-2026-125690, received a maximum CVSS score of 10.0, indicating critical severity. The flaw could allow attackers to execute code remotely on affected clients, but as of the disclosure, there was no evidence of exploitation in the wild.

**「Impact」** All TeamViewer users running desktop clients prior to version 15.84.7 are at risk of remote code execution and should update immediately. Organizations relying on TeamViewer for remote access must ensure prompt patching to prevent potential compromise, and those unable to update should temporarily disable the software.

**「Community Discussion」** Commenters note the severity of the vulnerability and praise the server-side mitigation, but emphasize that it does not replace the need for client updates. Some users express a preference for browser-based remote access tools or request client-only modes to reduce attack surfaces.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/teamviewer-warns-of-critical-cvss-100.html">TeamViewer Warns of Critical CVSS 10 . 0 Flaw That Could Allow...</a></li>
<li><a href="https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/">TV- 2026 -1017</a></li>

</ul>
</details>

**Tags**: `#security`, `#vulnerability`, `#remote-access`, `#software-updates`

---

<a id="item-tech-news-5"></a>
### [Linux Kernel TCP Port Hijack Vulnerability Since 4.11](https://www.openwall.com/lists/oss-security/2026/12/07/3) ⭐️ 8.0/10

A vulnerability in the Linux kernel, present since version 4.11, allows unprivileged users to hijack TCP ports under certain conditions. This flaw poses a security risk for multi-user or shared systems, as it could let a non-root user interfere with or impersonate legitimate network services. The issue is mitigated if the legitimate service supports IPv6 or if additional privilege checks \(such as for ports below 1024\) are in place. The vulnerability has been addressed in recent kernel updates, but systems running affected versions remain at risk until patched.

hackernews · acossta · Dec 7, 21:06 · [Discussion](https://news.ycombinator.com/item?id=50800677)

**「Linux kernel and TCP port management」** The Linux kernel is the core component of Linux-based operating systems, responsible for managing system resources, including networking and TCP port allocation. Since version 4.11, changes in the kernel&\#x27;s handling of TCP ports have introduced a vulnerability that allows unprivileged users to hijack ports, which can be particularly problematic in multi-user or shared environments. Understanding how the kernel manages network sockets and enforces privilege checks is essential to grasp the significance of this security issue.

**「Impact」** System administrators running Linux kernels from 4.11 up to the patched release should update their systems to prevent unprivileged users from hijacking TCP ports, especially on shared or multi-user environments. Additional mitigations, such as using SELinux to enforce network port policies or monitoring with auditd, may help detect or limit exploitation.

**「Community Discussion」** Commenters note that the vulnerability is most concerning for shared systems like bastion hosts, but less likely to be an initial attack vector for most users. Some suggest that SELinux or auditd could help mitigate or detect exploitation, while others point out that services supporting IPv6 or using privileged ports are less affected.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Linux">Linux - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#linux`, `#security`, `#vulnerability`, `#systems`

---

<a id="item-tech-news-6"></a>
### [Telegram Patched RCE Vulnerability in Audio Message Playback](https://x.com/k_firsov/status/2129867812432732298) ⭐️ 8.0/10

A critical remote code execution \(RCE\) vulnerability in Telegram allowed attackers to execute arbitrary code on a user&\#x27;s device by sending a specially crafted audio message. The issue affected Telegram clients on iOS, Android, and desktop platforms, and was traced to the FFmpeg multimedia library. Telegram&\#x27;s security team has released patches, with the vulnerability reportedly fixed in version 8.1.2 and later. Users are advised to update to the latest version, as technical details and the CVE identifier have not yet been disclosed.

telegram · zaihuapd · Dec 7, 11:11

**「Background」** Remote code execution \(RCE\) vulnerabilities allow attackers to run arbitrary code on a victim&\#x27;s device, often leading to full system compromise. Telegram, a widely used messaging app, processes audio messages using multimedia libraries such as FFmpeg. According to Telegram&\#x27;s founder Pavel Durov, the recently disclosed flaw originated in FFmpeg and was patched in version 8.1.2, with iOS and Android clients updated several months prior to this disclosure. As of now, no CVE identifier or detailed technical breakdown has been published, and the full list of affected versions remains undisclosed.

**「Impact」** Users running outdated versions of Telegram are at risk of device compromise if they play malicious audio messages. Immediate updating to the latest Telegram release is necessary to mitigate this vulnerability.

<details><summary>References</summary>
<ul>
<li>Telegram&#x27;s Pavel Durov says voice message flaw has been patched</li>

</ul>
</details>

**Tags**: `#security`, `#remote-code-execution`, `#messaging`, `#vulnerability`, `#software-update`

---

<a id="item-tech-news-7"></a>
### [Cohere Transcribe 2 Releases Open-Weight Speech Recognition Model](https://cohere.com/blog/transcribe-2) ⭐️ 7.0/10

Cohere has released Transcribe 2, an open-weight automated speech recognition \(ASR\) model available for community use. The model is positioned as a high-accuracy alternative to proprietary solutions, with users reporting strong real-world performance, especially in handling technical jargon and fast speech. However, some community benchmarks indicate that its word error rate \(WER\) is roughly double that of OpenAI&\#x27;s Whisper large v3 on certain datasets, suggesting it may not outperform leading closed models in all scenarios. The model is accessible for local deployment across various platforms, supporting integration into custom workflows.

hackernews · handfuloflight · Dec 7, 19:49 · [Discussion](https://news.ycombinator.com/item?id=50799662)

**「Background」** Cohere is a company specializing in large language models and AI products, with a focus on regulated industries such as finance, healthcare, manufacturing, and the public sector. Founded in 2019, Cohere has developed various AI solutions aimed at automating processes and extracting insights from data. The release of Transcribe 2 builds on their expertise in AI and machine learning, extending their offerings into open-weight speech recognition.

**「Impact」** Developers and practitioners now have access to a new open-weight ASR model that can be run locally and integrated into diverse applications, offering an alternative to closed-source models like Whisper. However, users seeking the highest transcription accuracy, especially for challenging audio types, may still prefer established models such as Whisper v3.

**「Community Discussion」** Some users praise Transcribe 2&\#x27;s accuracy and versatility in daily use, including technical and rapid speech scenarios. Others report that, while impressive, its accuracy lags behind Whisper v3 in benchmark tests, particularly for specialized audio like radio recordings, and express a desire for broader training data coverage.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Cohere">Cohere - Wikipedia</a></li>
<li><a href="https://cohere.com/">Enterprise AI: Private, Secure, Customizable | Cohere</a></li>

</ul>
</details>

**Tags**: `#speech-recognition`, `#open-source`, `#machine-learning`, `#AI-tools`

---

<a id="item-tech-news-8"></a>
### [HN Debate: Is Learning Software Engineering Still Worthwhile Amid AI Progress?](https://news.ycombinator.com/item?id=50797973) ⭐️ 7.0/10

A widely discussed Hacker News post questions whether investing time in learning software engineering skills remains valuable as AI tools increasingly automate software development. The original poster describes spending years building a time tracker app, only to see someone quickly generate a rough clone using AI, prompting concerns about the future marketability of technical skills. The discussion centers on whether foundational learning and problem-solving will retain value as AI capabilities advance, and what skills will remain relevant for future careers.

hackernews · dylanhouli · Dec 7, 17:37

**「Background」** Artificial intelligence \(AI\) refers to technology that enables computers and machines to simulate human learning, problem solving, and creativity. Unlike traditional software, which operates strictly according to programmed instructions, AI systems can analyze data, learn from patterns, and adapt to new tasks, including generating code and assisting with software development. Recent advances in AI have led to concerns about the future relevance of certain technical skills as AI becomes increasingly capable of automating complex tasks.

**「Community Discussion」** Commenters offer differing perspectives: some argue that learning for its own sake and developing foundational understanding will always be valuable, even if not directly marketable, while others suggest that adaptability and problem-solving with AI will become more important than memorizing technical details. There is also debate about the role of personal stories versus product quality in software success, and whether traditional skill-building strategies need to change in an AI-driven world.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ibm.com/think/topics/artificial-intelligence">What is artificial intelligence ( AI )? - IBM</a></li>
<li><a href="https://www.snhu.edu/about-us/newsroom/stem/what-is-ai">What is AI ? | SNHU</a></li>

</ul>
</details>

**Tags**: `#AI impact`, `#software engineering`, `#career development`, `#community discussion`

---

<a id="item-tech-news-9"></a>
### [Debate: Is &\#x27;AI Skill&\#x27; Becoming Irrelevant as Models Advance?](https://news.ycombinator.com/item?id=50796504) ⭐️ 7.0/10

A widely discussed Hacker News post questions whether &\#x27;AI skill&\#x27; remains relevant as AI models become more capable, suggesting that domain knowledge and model ability now largely determine output quality. The author argues that while basic competence with AI tools is necessary, specialized workflows and tool-specific expertise have diminishing impact compared to understanding the problem domain. The discussion highlights a shift in perceived value from technical proficiency with AI tools to subject matter expertise as models improve.

hackernews · nonethewiser · Dec 7, 15:39

**「Background」** The concept of &\#x27;AI skill&\#x27; has traditionally referred to the ability to effectively interact with and prompt AI models, a practice sometimes called &\#x27;prompt engineering.&\#x27; As generative AI systems like GPT and DALL·E have advanced, some experts argue that the importance of such skills may diminish, since newer models require less specialized prompting and are more capable out-of-the-box. This shift raises questions about whether domain expertise and human judgment will become more valuable than technical proficiency with specific AI tools.

**「Community Discussion」** Commenters offer diverse perspectives: some agree that domain knowledge is increasingly important, while others argue that familiarity with AI capabilities and workflows still provides a competitive edge, especially as new model generations expand what is possible. Several note that skills developed to optimize current models may quickly become obsolete as AI advances, echoing the &\#x27;bitter lesson&\#x27; that general progress in AI often renders specialized techniques temporary.

<details><summary>References</summary>
<ul>
<li><a href="https://medium.com/@notsokarda/paper-weekly-as-ai-models-get-better-will-prompting-still-matter-3e41208cee3d">This Week In AI Research| As AI models get better, will... | Medium</a></li>

</ul>
</details>

**Tags**: `#AI workflows`, `#skills`, `#software engineering`, `#industry trends`

---

<a id="item-tech-news-10"></a>
### [Web App Showcases Cohere Transcribe 2 Live Speech-to-Text](https://simonwillison.net/2026/Dec/7/transcribe-2/) ⭐️ 7.0/10

A new web app demonstrates live transcription using Cohere&\#x27;s recently released Transcribe 2 speech-to-text models, available in both full \(4.32GB\) and &\#x27;nano&\#x27; \(933MB\) variants under the Apache 2.0 license. The app allows users to upload audio files or record directly from a microphone, supporting both models and offering live transcription by processing audio in segments up to 20 seconds. Cohere&\#x27;s models have strong performance on the Hugging Face OpenASR leaderboard, and the live transcription feature was implemented by detecting pauses and reprocessing audio as it grows. The app&\#x27;s code is open source and available on GitHub.

rss · Simon Willison · Dec 7, 21:46

**「Background」** Cohere Transcribe 2 is an open-weight automatic speech recognition \(ASR\) model released under the Apache 2.0 license. It comes in two variants: a 2-billion-parameter main model and a 450-million-parameter &\#x27;Nano&\#x27; model, both supporting 14 languages. The models are successors to Cohere&\#x27;s earlier transcribe-03-2026 release and introduce features such as word-level timestamps, language detection, and options for verbatim or cleaned transcripts.

<details><summary>References</summary>
<ul>
<li><a href="https://cohere.com/blog/transcribe-2">Cohere Transcribe 2 : Open -Weight Speech Recognition | Cohere</a></li>
<li><a href="https://audiotale.net/articles/cohere-transcribe-2-open-apache-2-0-speech-model-4-39-english-wer-runs-on-vllm">Cohere Transcribe 2 : open Apache 2.0 speech model , 4.39...</a></li>
<li><a href="https://huggingface.co/CohereLabs/cohere-transcribe-2.0">CohereLabs/ cohere - transcribe - 2 .0 · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#speech-to-text`, `#open source`, `#AI models`, `#web applications`

---

<a id="item-tech-news-11"></a>
### [Harvard Study: Only 2.9% of US Consumers Pay for Generative AI](https://fortune.com/2026/12/06/ai-subscription-retention-harvard-study/) ⭐️ 7.0/10

A Harvard working paper led by Professor Mark Egan reports that as of April 2026, only 2.9% of US consumers pay for at least one major generative AI service. The study, based on analysis of 174 million consumers and 114 billion card transactions, found annual retention rates for OpenAI, Anthropic, Google, and xAI range from 20% to 45%. Nearly all paying users opt for basic plans costing $30 or less per month, and a 10% price increase is estimated to reduce demand by 46%. These findings highlight both the limited paid adoption and high price sensitivity in the US consumer AI market.

telegram · zaihuapd · Dec 7, 09:28

**「Background」** Generative AI services, such as those offered by OpenAI, Anthropic, Google, and xAI, have become widely available to consumers in recent years, often through subscription models. However, there has been limited large-scale quantitative research on actual consumer payment rates and retention for these services. This Harvard working paper analyzes anonymized transaction data to provide empirical insight into how many US consumers pay for generative AI and how long they remain subscribers.

**Tags**: `#AI adoption`, `#market analysis`, `#user retention`, `#industry trends`

---

<a id="item-tech-news-12"></a>
### [GitHub Copilot Fusion Adds Model Routing, Claims Top Performance at Lower Cost](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/) ⭐️ 7.0/10

GitHub has launched Copilot Fusion, now available to all Copilot subscription tiers, which introduces automatic model routing for code generation tasks. The system selects among three performance levels per task, with the highest tier, Fusion Max, reportedly ranking first in the Artificial Analysis coding agent index. GitHub claims that the per-task cost of Fusion Max is about one-third that of using Claude Code with Opus 5.5. Pricing is based on standard model rates, and all paid Copilot plans are discounted by 30% until the end of 2026.

telegram · zaihuapd · Dec 8, 00:23

**「Background」** GitHub Copilot Fusion builds on earlier multi-model orchestration efforts, such as Project HydraFusion, by introducing automatic model selection for code generation tasks. The Fusion system offers three performance tiers—Standard, High, and Max—and is now generally available across all Copilot plans, including in VS Code, the Copilot app, Copilot CLI, and JetBrains IDEs. Independent benchmarks, such as those by Artificial Analysis, have evaluated Fusion Max&\#x27;s performance and cost relative to other leading coding AI models.

<details><summary>References</summary>
<ul>
<li><a href="https://dataist.ai/news/github-copilot-fusion-nears-opus-5-5-at-half-the-benchmark-cost/">GitHub Copilot Fusion nears Opus 5.5 at half the benchmark cost</a></li>
<li><a href="https://hello.doclang.workers.dev/pwd9000/project-hydrafusion-github-copilot-stops-picking-a-model-and-starts-building-a-workflow-4lh5">From Project HydraFusion to GitHub Copilot Fusion : Model ...</a></li>
<li><a href="https://artificialanalysis.ai/">AI Model &amp; API Providers Analysis | Artificial Analysis</a></li>

</ul>
</details>

**Tags**: `#AI coding assistants`, `#software engineering tools`, `#product announcement`, `#cost optimization`

---

<a id="item-tech-news-13"></a>
### [Alibaba Releases HappyWan Video Generation Model with 45-Second Output](https://www.happywan.cn/) ⭐️ 7.0/10

Alibaba has launched HappyWan, a new video generation model capable of producing continuous videos up to 45 seconds long in a single run. The model accepts up to 70 reference inputs, including combinations such as 50 images, 10 video clips, and 10 audio segments. Output resolutions supported are 480P, 720P, and 1080P. The announcement highlights multi-modal input support but does not provide further technical details or availability information.

telegram · zaihuapd · Dec 8, 01:11

**「Background」** Video generation models use artificial intelligence to create video content from various types of input, such as images, video clips, or audio. Recent advances in generative AI have enabled models to produce longer and higher-quality videos, often supporting multi-modal input to enhance creative flexibility. Alibaba, a major Chinese technology company, has previously invested in AI research and multimedia technologies, positioning it to develop and release advanced generative video tools like HappyWan.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Alibaba_Group">Alibaba Group - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#video generation`, `#AI models`, `#machine learning`, `#multimodal AI`

---

<a id="item-tech-news-14"></a>
### [Microsoft Releases Sico-GUI AI Model for Android Automation](https://www.ithome.com/1/038/385.htm) ⭐️ 7.0/10

Microsoft has released Sico-GUI, a locally runnable AI model based on Alibaba&\#x27;s Qwen 3.5, designed to automate Android app operations by recognizing UI elements and performing actions such as clicks, swipes, and text input. The model is available in four sizes ranging from 800 million to 9 billion parameters and is distributed under the MIT license for free download on Hugging Face. Sico-GUI is not based on Microsoft&\#x27;s own Phi series but instead leverages Alibaba&\#x27;s technology. In testing on AndroidWorld&\#x27;s 116-task benchmark, the largest model achieved a 61.5% completion rate, while the smallest managed 29%, and additional configuration is required for deployment on real devices.

telegram · zaihuapd · Dec 8, 06:05

**「Background」** Sico-GUI is a family of four multimodal AI models developed by Microsoft, based on Alibaba&\#x27;s Qwen 3.5 open model series rather than Microsoft&\#x27;s own Phi or MAI models. These models are designed to automate Android app interactions by recognizing UI elements from screenshots and performing actions such as clicks, swipes, or text input. The models are available under the MIT license and require additional configuration to run on real Android devices.

<details><summary>References</summary>
<ul>
<li>Microsoft Releases Sico-GUI AI Models for Android Automation: ADB Setup and Benchmark Results</li>
<li>Microsoft releases Sico-GUI, which Android agent fits your PC</li>
<li>Sico-GUI-9B: Microsoft Android Agent, 61.5% AndroidWorld | explainx.ai Blog</li>

</ul>
</details>

**Tags**: `#AI models`, `#open source`, `#Android automation`, `#Microsoft`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Federal Reserve Expected to Raise Interest Rates Amid Mixed Economic Signals](https://www.cnbc.com/2026/12/07/fed-rate-hike-december-2026-outlook.html) ⭐️ 8.0/10

The Federal Reserve is expected to raise its benchmark interest rate by 0.25 percentage points to a range of 4% to 4.25% this week, according to market expectations. Despite inflation remaining above the Fed&\#x27;s 2% target, future rate decisions may be complicated by recent signs of a weakening labor market.

rss · CNBC Finance · Dec 7, 20:42

**「Background」** The Fed last raised rates in response to persistent inflation, but recent economic data show slowing job growth and mixed signals about the strength of the U.S. economy.

**Tags**: `#Federal Reserve`, `#interest rates`, `#monetary policy`, `#US economy`, `#inflation`

---

<a id="item-finance-news-2"></a>
### [Kalshi Asks Supreme Court to Delay Sports Prediction Market Case](https://www.cnbc.com/2026/12/07/kalshi-wants-scotus-to-punt-on-sports-prediction-markets-case.html) ⭐️ 7.0/10

Prediction market platform Kalshi has asked the Supreme Court to delay hearing a case on whether states or the federal government should regulate sports-related event contracts, citing recent changes in Commodity Futures Trading Commission \(CFTC\) rules and unresolved lower court decisions.

rss · CNBC Finance · Dec 7, 20:14

**「Background」** A split between federal appeals courts has emerged over whether states or the federal government should regulate sports-related prediction markets, after New Jersey asked the Supreme Court to review a ruling that only the federal government has this authority while other courts have sided with state regulation.

<details><summary>References</summary>
<ul>
<li><a href="https://arstechnica.com/tech-policy/2026/09/nj-urges-scotus-to-rule-that-kalshi-sports-bets-are-gambling-not-swaps/">Supreme Court urged to let states regulate sports bets on prediction ...</a></li>
<li><a href="https://ipredicta.co/learn/new-jersey-s-supreme-court-petition-in-the-kalshi-case/">New Jersey Kalshi Supreme Court Petition Explained</a></li>

</ul>
</details>

**Tags**: `#regulation`, `#prediction markets`, `#Supreme Court`, `#derivatives`, `#gambling law`

---

<a id="item-finance-news-3"></a>
### [Tesla Ends Merger Talks with SpaceX](https://api3.cls.cn/share/article/2555265?os=ios&amp;amp;sv=8.8.5&amp;amp;app=cailianpress&amp;amp;selected=) ⭐️ 7.0/10

Tesla has officially ended merger negotiations with SpaceX after failing to agree on key terms such as valuation, according to a December 7 SEC filing. Both companies have dissolved the special committees formed for the talks.

telegram · zaihuapd · Dec 7, 12:22

**「Background」** Tesla is an American electric vehicle and clean energy company that occasionally explores strategic partnerships or mergers to expand its business.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tesla.com/">Electric Cars, Solar &amp; Clean Energy | Tesla</a></li>

</ul>
</details>

**Tags**: `#Tesla`, `#SpaceX`, `#mergers and acquisitions`, `#corporate governance`, `#SEC filings`

---