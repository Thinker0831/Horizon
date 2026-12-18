---
layout: default
title: "Horizon Summary: 2026-12-18 (EN)"
date: 2026-12-18
lang: en
---

> From 45 items, 21 important content pieces were selected

---

**Technology News**
1. [Critical Analysis of AI Benchmark Limitations](#item-tech-news-1) ⭐️ 8.0/10
2. [chonk.cpp Runs Mistral 5 Nano \(95B\) at 107.9 tok/s on RTX 3090](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenAI GPT-Live-1.2 Adds Full-Duplex Video for Real-Time AI Interaction](#item-tech-news-3) ⭐️ 8.0/10
4. [Google Releases Gemini Helium for High-Throughput AI Tasks](#item-tech-news-4) ⭐️ 8.0/10
5. [Anthropic Open-Sources Rattle, a Rust-Inspired Research Language](#item-tech-news-5) ⭐️ 8.0/10
6. [uv 0.14.0 Enables Content-Addressed Caching and Security Changes](#item-tech-news-6) ⭐️ 7.0/10
7. [Debate: Are Software Licenses Still Relevant in the AI Era?](#item-tech-news-7) ⭐️ 7.0/10
8. [Swarmholler: Offline Search for Book and Paper Catalogs](#item-tech-news-8) ⭐️ 7.0/10
9. [Google LiteRT Accelerators Boost Gemma 4 Desktop Performance](#item-tech-news-9) ⭐️ 7.0/10
10. [Anna&\#x27;s Archive Taken Down, Community Seeks Alternatives](#item-tech-news-10) ⭐️ 7.0/10
11. [British Tax Agency Breach Exposed 8.5M Without Notification](#item-tech-news-11) ⭐️ 7.0/10
12. [Libjpeg-Turbo Maintainer Raises Sustainability Concerns](#item-tech-news-12) ⭐️ 7.0/10
13. [Huawei Sets 2027 Target for 2 Million+ AI Chip Shipments Amid Memory Constraints](#item-tech-news-13) ⭐️ 7.0/10
14. [Tsinghua Postdoc Claims ECDLP Algorithm via GPT-6.3 Astra](#item-tech-news-14) ⭐️ 7.0/10
15. [Nvidia Requires Cloud Providers to Vet and Report Downstream Customers](#item-tech-news-15) ⭐️ 7.0/10
16. [Moonshot AI&\#x27;s Internal Model &\#x27;kimi-k3.2-flash&\#x27; Leaked with 1M Token Context](#item-tech-news-16) ⭐️ 7.0/10

**Technology Blog**
1. [How vLLM Ascend Prevents NPU Stalls in MoE Inference](#item-tech-blog-1) ⭐️ 9.0/10
2. [Nostalgia for the Old Internet Is Really About Aging](#item-tech-blog-2) ⭐️ 5.0/10

**Financial News**
1. [Federal Reserve Considers Ending or Replacing &\#x27;Dot Plot&\#x27; Interest Rate Tool](#item-finance-news-1) ⭐️ 9.0/10
2. [New York Fed President Williams says AI-driven inflation likely will require higher interest rates](#item-finance-news-2) ⭐️ 7.0/10
3. [Nvidia Proposes New Revenue-Sharing Model for Overseas Cloud Providers](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Critical Analysis of AI Benchmark Limitations](https://hamel.dev/blog/posts/benchmarks/) ⭐️ 8.0/10

A recent analysis highlights significant limitations and pitfalls in current AI benchmarking practices, emphasizing that many benchmarks fail to capture the practical utility or true capabilities of frontier models. The discussion points out that benchmarks can be misleading due to issues like overfitting, lack of experimental rigor, and the inability to account for the diverse strengths of different models. Technical challenges in designing meaningful coding benchmarks and the importance of signal-to-noise ratio \(SNR\) in evaluating benchmark quality are also addressed. The article and community debate suggest that practitioners should interpret benchmark results with caution and supplement them with real-world testing.

hackernews · matt\_d · Dec 18, 08:44 · [Discussion](https://news.ycombinator.com/item?id=50948647)

**「Background」** AI benchmarks are widely used to evaluate and compare the performance of machine learning models, influencing both research directions and business decisions. However, their design and use can introduce perverse incentives, as public benchmarks often shape perceptions of AI progress and leadership, sometimes at the expense of real-world utility or rigorous evaluation. This context is essential for understanding critiques of benchmark reliability and the potential for misleading conclusions when benchmarks are prioritized over thorough product evaluations.

**「Impact」** Developers and researchers relying solely on published AI benchmarks may misjudge model capabilities, leading to suboptimal model selection or deployment. The analysis encourages a shift toward more nuanced, context-specific evaluation methods and greater transparency in benchmark reporting.

**「Community Discussion」** Commenters debated the practical value of benchmarks, with some arguing that real-world use is the only reliable test for frontier models, while others highlighted technical flaws in benchmark design, such as overfitting and poor signal-to-noise ratios. There was consensus that current benchmarking practices lack the rigor of mature scientific disciplines and require more careful experimental controls.

<details><summary>References</summary>
<ul>
<li><a href="https://hamel.dev/blog/posts/benchmarks/">Lies , Damned Lies , and AI Benchmarks – Hamel ’s Blog</a></li>
<li><a href="https://news.ycombinator.com/item?id=50948647">Lies , Damned Lies , and AI Benchmarks | Hacker News</a></li>

</ul>
</details>

**Tags**: `#AI evaluation`, `#benchmarks`, `#machine learning`, `#software engineering`

---

<a id="item-tech-news-2"></a>
### [chonk.cpp Runs Mistral 5 Nano \(95B\) at 107.9 tok/s on RTX 3090](https://github.com/V3sr/chonk.cpp) ⭐️ 8.0/10

The open-source chonk.cpp project demonstrates running the Mistral 5 Nano large language model \(95 billion parameters\) at 107.9 tokens per second on a single NVIDIA RTX 3090 GPU. The author reports further improvements in version 1.1, with prefill speeds up to 1,625 tokens/sec and decode speeds up to 79.33 tokens/sec using Q8\_0 quantization and MTP-2. This showcases efficient local inference of a very large model on consumer hardware, with technical benchmarks and quantization details provided. The project is available on GitHub for community use and experimentation.

hackernews · V3sr · Dec 18, 19:57 · [Discussion](https://news.ycombinator.com/item?id=50956530)

**「Background」** Mistral 5 Nano is a large language model with 95 billion parameters, typically requiring significant hardware resources for efficient inference. The chonk.cpp project implements optimizations such as CUDA Mixture-of-Experts \(MoE\) hot-expert caching, asynchronous PCIe prefetching, and other techniques to enable high-speed local inference on consumer GPUs like the RTX 3090. Previous open-source projects, such as llama.cpp, have also focused on efficient local LLM inference, but running a model of this size at over 100 tokens per second on a single 24GB GPU is a notable technical achievement.

**「Impact」** Developers and researchers with access to high-end consumer GPUs can now experiment with running large-scale language models like Mistral 5 Nano locally, potentially reducing reliance on cloud APIs and associated costs. The reported speeds suggest practical viability for agentic workloads and high-throughput applications, provided sufficient VRAM and technical setup.

**「Community Discussion」** Commenters debated the real-world utility of high token generation speeds, with some noting that benchmarks can be gamed by compromising quality \(Goodhart’s law\). Others expressed excitement about running such large models locally and discussed the cost savings compared to API usage, while some questioned why similar tools have not been released by major vendors like NVIDIA.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/V3sr/chonk.cpp">GitHub - V3sr/chonk.cpp: Mistral 5 Nano (95B) at 107.9 tok/s ...</a></li>
<li><a href="https://devpick.it-araiguma.com/en/articles/68213">Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B ...</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#large-language-models`, `#hardware-acceleration`, `#machine-learning`

---

<a id="item-tech-news-3"></a>
### [OpenAI GPT-Live-1.2 Adds Full-Duplex Video for Real-Time AI Interaction](https://openai.com/index/introducing-gpt-live-1-2/) ⭐️ 8.0/10

OpenAI has released GPT-Live-1.2, introducing full-duplex video support that enables ChatGPT to simultaneously listen, speak, and see via real-time camera video and mobile screen sharing. This feature is available by default for Plus, Pro, Business, and Enterprise users on iOS and Android, while Free and Go users receive a limited version \(GPT-Live-1.2 Quip\). Developers can access the model and its video capabilities through the API. The update also adds 15 new voice options, bringing the total to 41.

hackernews · ilkkao · Dec 18, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50953208)

**「Background」** GPT-Live is OpenAI&\#x27;s line of voice models designed to enable more natural, real-time conversations with AI. Earlier versions introduced full-duplex audio, allowing the AI to listen and speak simultaneously. GPT-Live-1.2 builds on this by adding full-duplex video, so the AI can now see what users share via camera while engaging in real-time audio interaction, using technologies like WebRTC for synchronized audio and video streams.

**「Impact」** Users and developers can now build or use AI agents capable of real-time, two-way video interaction, expanding use cases such as gaming companions, live video analysis, and interactive assistance. Organizations using ChatGPT on supported plans can immediately leverage these features, while developers gain new integration possibilities via the API.

**「Community Discussion」** Some users report successful integration of GPT-Live-1.2 as a gaming companion, highlighting its ability to process live video streams and provide real-time assistance. Others express confusion about the product&\#x27;s target audience and skepticism about the model&\#x27;s ability to interpret complex visual tasks, questioning the underlying training data and capabilities.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-live-1-2/">Introducing GPT‑Live‑1.2 with full-duplex video - OpenAI</a></li>
<li><a href="https://developers.openai.com/api/docs/models/gpt-live-1.2">GPT-Live-1.2 Model | OpenAI API</a></li>
<li><a href="https://openai.com/index/introducing-gpt-live/">Introducing GPT-Live | OpenAI</a></li>

</ul>
</details>

**Tags**: `#AI systems`, `#real-time interaction`, `#video processing`, `#OpenAI`

---

<a id="item-tech-news-4"></a>
### [Google Releases Gemini Helium for High-Throughput AI Tasks](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) ⭐️ 8.0/10

Google has launched Gemini Helium, a new AI model designed for high-throughput workloads, parallel sub-agent operations, and complex multi-step tasks. Helium reportedly matches the intelligence of Gemini Hydrogen in default settings while reducing output tokens by over 40%, and internal tests suggest a 20–30% cost reduction in medium reasoning mode. The model is priced at $1.50 per million input tokens and $7.50 per million output tokens, supports a 1 million token context window, and is available immediately via Gemini API, Google AI Studio, Google Antigravity, enterprise Gemini, Gemini apps, and Google AI Pro and Ultra subscriptions. This release targets developers and enterprises seeking efficient, scalable AI solutions.

telegram · zaihuapd · Dec 18, 15:49

**「Background」** Gemini Helium is a new AI model in Google&\#x27;s Gemini family, designed specifically for high-throughput workloads, parallel subagent workflows, and complex multi-step tasks. It is positioned as a fast, cost-effective alternative to previous Gemini models, such as Gemini Hydrogen, while maintaining comparable intelligence levels but with over 40% fewer output tokens. The model is available across multiple Google platforms, including the Gemini API and Google AI Studio.

**「Impact」** Developers and enterprise users can now access a more cost-effective and efficient AI model for large-scale, complex tasks, potentially lowering operational costs and improving throughput for applications requiring long context windows and parallel processing.

**「Community Discussion」** Some users praise Gemini Helium&\#x27;s performance, especially for latency-sensitive and multi-agent tasks, but others express confusion over Google&\#x27;s model naming and branding, making it difficult to compare offerings. There is also a perception gap between Gemini&\#x27;s technical capabilities and its public reputation, with some users noting that the model&\#x27;s value is underappreciated due to broader skepticism about Google&\#x27;s AI products.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.cloud.google.com/gemini/platform/models/gemini/helium">Gemini Helium | Gemini platform | Google Cloud Documentation</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/">Gemini Helium : fast AI for high-volume workloads</a></li>
<li><a href="https://aistudio.google.com/docs/models/gemini-helium">Gemini Helium - Gemini API | Google AI Studio</a></li>

</ul>
</details>

**Tags**: `#AI models`, `#Google`, `#infrastructure`, `#machine learning`

---

<a id="item-tech-news-5"></a>
### [Anthropic Open-Sources Rattle, a Rust-Inspired Research Language](https://github.com/anthropics/rattle) ⭐️ 8.0/10

Anthropic has released Rattle, a Rust-style research programming language, as open source on GitHub under the Apache 2.0 license. Rattle is currently a research preview, not maintained or accepting contributions, and aims to provide end-to-end verification down to executable bytes on the target processor. The project sets ambitious goals, including debug builds up to 10 times faster than Rust and sub-100ms incremental builds. This release is intended to share ideas and gather feedback rather than provide a production-ready tool.

telegram · zaihuapd · Dec 18, 16:29

**「Background」** Rattle is a newly released, Rust-inspired programming language developed by Anthropic and published as a research preview on GitHub. It is a dependently typed language designed for low-level systems programming, with a focus on end-to-end formal verification—meaning its compiler can prove code contracts down to the executable binary. Rattle aims to address both performance \(notably, much faster debug and incremental builds than Rust\) and software correctness, leveraging Anthropic&\#x27;s proof assistant \(AnTT\) for contract verification.

**「Impact」** Researchers and language enthusiasts can now study and experiment with Rattle&\#x27;s approach to verification and build performance, but should not expect production support or active development. The open-source release may inspire further research or alternative language projects, but immediate adoption is limited by its preview status and lack of maintenance.

**「Community Discussion」** Some commenters noted the lack of detailed documentation on Rattle&\#x27;s verification assumptions, making it difficult to evaluate its applicability. Others highlighted the importance of human comprehensibility in new languages, especially in the context of AI-assisted development, and shared alternative projects with similar goals.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/anthropics/rattle">GitHub - anthropics/rattle</a></li>
<li><a href="https://cryptobriefing.com/anthropic-rattle-rust-like-language-ai-verification/">Anthropic releases Rattle programming language to formally ...</a></li>
<li><a href="https://xerj.org/science/rattle-language">Rattle language 2026: Anthropic&#x27;s verified Rust-like language</a></li>

</ul>
</details>

**Tags**: `#programming languages`, `#open source`, `#software engineering`, `#systems`

---

<a id="item-tech-news-6"></a>
### [uv 0.14.0 Enables Content-Addressed Caching and Security Changes](https://github.com/astral-sh/uv/releases/tag/0.14.0) ⭐️ 7.0/10

uv 0.14.0, a Python package manager, now uses content-addressed caching by default, deduplicating identical wheels across indexes and reducing disk usage, especially on filesystems supporting hardlinks. The release also switches to using system certificate stores by default on macOS and Windows, improving security and compatibility with corporate proxies. Additional breaking changes include stricter enforcement of download size limits from package indexes, honoring build policy environment variables in &\#x27;uv pip&\#x27;, and changes to how per-package build restrictions are combined. Most users can upgrade without changes, but some workflows or custom indexes may require adjustments.

github · astral-releases-bot\[bot\] · Dec 17, 22:59

**「Background」** uv is a Python package and project manager developed by Astral, designed for speed and efficiency. It is written in Rust and supports macOS, Linux, and Windows, offering features such as a global cache for dependency deduplication and compatibility with scalable, Cargo-style workspaces. uv can be installed via various methods, including pip, curl, and platform-specific package managers.

**「Impact」** Users will benefit from reduced disk usage and improved security, but maintainers of custom package indexes must ensure accurate file size reporting, and package publishers must avoid wheels with duplicate output paths. Organizations relying on custom certificate authorities or non-standard build policies may need to update their configurations to maintain compatibility.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/astral-sh/uv">astral - sh / uv : An extremely fast Python package and project manager ...</a></li>

</ul>
</details>

**Tags**: `#python`, `#package-management`, `#open-source`, `#tooling`

---

<a id="item-tech-news-7"></a>
### [Debate: Are Software Licenses Still Relevant in the AI Era?](https://news.ycombinator.com/item?id=50954030) ⭐️ 7.0/10

A widely discussed Hacker News post questions the continued relevance of software and content licenses in an era where AI models routinely ingest and learn from human-created works, often without regard to licensing terms. The discussion explores whether traditional copyright and licensing frameworks remain meaningful when AI can reimplement or generate similar outputs without directly copying original material. Community members debate the legal distinction between ingesting data and reproducing copyrighted expression, and whether current laws are adequate for AI-driven development.

hackernews · p-o · Dec 18, 16:59

**「Background」** Software and content licenses are legal agreements that specify how copyrighted works can be used, modified, or distributed. The rise of generative AI has raised new ethical and legal questions about whether training AI models on licensed or copyrighted material constitutes infringement, since AI models do not store or reproduce content in the same way as traditional copying. This has led to ongoing debates about whether existing copyright and licensing frameworks are adequate for the AI era, with some experts and institutions expressing concern about the need for updated policies and clearer guidelines.

**「Community Discussion」** Some commenters argue that copyright law is outdated and that AI models exploit loopholes, suggesting reforms such as requiring commercial AI models to be public domain. Others clarify that ingesting data is not itself a copyright violation, and that licensing still matters for direct copying, but AI&\#x27;s ability to reimplement logic may reduce the practical value of licenses.

<details><summary>References</summary>
<ul>
<li><a href="https://americanlibrariesmagazine.org/2024/03/01/the-world-of-ai/">The World of AI | American Libraries Magazine</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#copyright`, `#software licensing`, `#legal issues`

---

<a id="item-tech-news-8"></a>
### [Swarmholler: Offline Search for Book and Paper Catalogs](https://github.com/emberian/swarmholler) ⭐️ 7.0/10

Swarmholler is an open source tool that enables users to search large book and paper catalogs, such as Anna’s Archive, entirely offline by building local SQLite indexes from database dumps. Users can search these catalogs via a browser or terminal, and when selecting a file, Swarmholler can identify the relevant torrent, download only the necessary pieces, and verify the file against catalog hashes. For academic papers with a DOI, it can also attempt to locate an open-access PDF using OpenAlex. The tool is available for local use and does not require an internet connection for catalog searching.

hackernews · rendx · Dec 18, 18:04 · [Discussion](https://news.ycombinator.com/item?id=50954980)

**「Background」** Anna&\#x27;s Archive is a free, non-profit online metasearch engine that aggregates catalogs from major shadow libraries, including LibGen, Sci-Hub, and Z-Library. It provides downloadable access to millions of ebooks, academic papers, and textbooks, and offers public database dumps for offline use. Swarmholler leverages these database dumps to enable local, offline search and retrieval capabilities.

**「Impact」** Researchers and readers who need access to large academic or book catalogs without a persistent internet connection can now perform comprehensive searches and retrieve files locally. This may be particularly useful in environments with limited connectivity or for users concerned about privacy and decentralization.

**「Community Discussion」** Commenters raised questions about how Swarmholler handles duplicate entries when the same book appears in multiple collections, specifically whether results are merged by ISBN or kept separate to allow users to choose based on torrent availability. Others discussed the legality of hosting metadata and compared Swarmholler’s approach to similar indexing projects.

<details><summary>References</summary>
<ul>
<li><a href="https://annas-archive.is/">Anna &#x27; s Archive | Free Ebooks &amp; Textbooks Library</a></li>
<li><a href="https://shadowlibraries.github.io/DirectDownloads/AnnasArchive/">Anna &#x27; s archive | Shadow Libraries</a></li>

</ul>
</details>

**Tags**: `#offline search`, `#open source`, `#academic resources`, `#catalog indexing`, `#decentralized systems`

---

<a id="item-tech-news-9"></a>
### [Google LiteRT Accelerators Boost Gemma 4 Desktop Performance](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/) ⭐️ 7.0/10

Google has introduced LiteRT accelerators to improve the speed and efficiency of running the Gemma 4 model on desktop systems. The announcement highlights notable inference speedups and energy savings, particularly on Apple hardware, when using LiteRT compared to traditional GPU acceleration. The update is targeted at developers and AI practitioners seeking optimized local inference for Gemma 4, with practical benchmarks demonstrating the benefits. This is an incremental technical enhancement rather than a major shift in AI deployment.

hackernews · xnx · Dec 18, 14:57 · [Discussion](https://news.ycombinator.com/item?id=50952346)

**「Background」** Gemma 4 is a machine learning model from Google, designed for efficient on-device inference. LiteRT is Google&\#x27;s cross-platform runtime that enables running models like Gemma 4 on desktops and laptops across Windows, macOS, and Linux, using open-source backends such as XNNPACK for CPU and ML Drift for GPU. The recent update introduces hardware-specific accelerator backends for NVIDIA, Apple, and Intel, aiming to further improve inference speed and efficiency.

**「Impact」** Developers running Gemma 4 locally can expect faster inference and significantly reduced energy consumption, especially on Apple devices with Neural Engine support. This may encourage broader adoption of Gemma 4 for desktop AI tasks where efficiency and speed are critical.

**「Community Discussion」** Commenters noted that running Gemma 4 E2B on the Apple Neural Engine achieved 1.5x faster performance and 13.2x less energy use compared to LiteRT&\#x27;s GPU mode on a MacBook Pro with M4 Pro. There was also technical discussion about the strengths of NPUs for prefill operations and the potential for hybrid NPU/GPU workflows, as well as some impatience for the release of Gemma 5.

<details><summary>References</summary>
<ul>
<li><a href="https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/">Run Gemma 4 faster on desktop with new LiteRT accelerators</a></li>
<li><a href="https://debugged-pro.com/blog/litert-gemma-4-desktop-accelerators-nvidia-apple-intel-guide">LiteRT Gemma 4: Fast Local AI on NVIDIA, Apple &amp; Intel</a></li>
<li><a href="https://daily.dev/posts/run-gemma-4-faster-on-desktop-with-new-litert-accelerators-nsd5o99j2">Run Gemma 4 faster on desktop with new LiteRT accelerators</a></li>

</ul>
</details>

**Tags**: `#AI acceleration`, `#hardware`, `#machine learning`, `#model optimization`

---

<a id="item-tech-news-10"></a>
### [Anna&\#x27;s Archive Taken Down, Community Seeks Alternatives](https://murugappan.com/long-live-annas-archive/) ⭐️ 7.0/10

Anna&\#x27;s Archive, a prominent open-access repository for books and academic materials, has been taken offline due to loss of server access. The takedown has prompted technical discussions about digital preservation, with users exploring alternative sources such as WeLib and the use of torrents to maintain access. However, locating specific materials within the available torrents is currently challenging, and the community is considering strategies like increased seeding and splitting large torrents to improve accessibility.

hackernews · illo · Dec 18, 13:33 · [Discussion](https://news.ycombinator.com/item?id=50951237)

**「Background」** Anna&\#x27;s Archive was a prominent open-access repository that provided access to millions of books and academic materials. The site faced ongoing legal pressure and enforcement actions due to large-scale copyright infringement, leading to its shutdown on December 16, 2026, after the team lost access to its servers. This event has left a significant gap in digital preservation and open-access resources for users worldwide.

**「Impact」** Users who relied on Anna&\#x27;s Archive for access to books and academic resources now face difficulties in finding and retrieving specific materials, unless alternative repositories or improved torrent indexing solutions are adopted.

**「Community Discussion」** Commenters noted that WeLib remains active and contains Anna&\#x27;s Archive&\#x27;s collection, while others discussed the technical challenges of seeding and organizing torrents to preserve access. Some users expressed relief at having downloaded desired materials before the takedown, highlighting the urgency and value of digital preservation efforts.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna&#x27;s_Archive">Anna&#x27;s Archive - Wikipedia</a></li>
<li><a href="https://adigitalboom.com/news/annas-archive-shut-down/">Anna’s Archive Shut Down: What Happened, and No Refunds</a></li>
<li><a href="https://cybernews.com/privacy/annas-archive-shutdown/">Anna’s Archive shuts down after server lockout | Cybernews</a></li>

</ul>
</details>

**Tags**: `#digital preservation`, `#open access`, `#community infrastructure`, `#information retrieval`

---

<a id="item-tech-news-11"></a>
### [British Tax Agency Breach Exposed 8.5M Without Notification](https://therecord.media/british-tax-agency-hacked-and-never-told-victims) ⭐️ 7.0/10

A major data breach at the British tax agency \(HMRC\) resulted in the personal information of 8.5 million people being exposed. The agency did not notify the affected individuals, raising concerns about its security practices and compliance with disclosure policies. The exposed data reportedly included names, addresses, and contact metadata, which could be exploited for scams or targeted advertising. The incident has prompted scrutiny of the agency&\#x27;s decision not to inform victims and its rationale for assessing the data as low sensitivity.

hackernews · dp-hackernews · Dec 18, 18:20 · [Discussion](https://news.ycombinator.com/item?id=50955223)

**「Background」** HM Revenue and Customs \(HMRC\), the UK&\#x27;s tax authority, confirmed that an intruder accessed 8.5 million customer contact records in 2023, including names, addresses, and the dates and times people contacted the agency. The UK privacy regulator has since reprimanded HMRC for security failings related to this breach. Previous incidents of UK government data losses have raised ongoing concerns about public sector data protection and disclosure practices.

**「Impact」** Individuals whose data was exposed remain unaware of the breach, leaving them vulnerable to scams or misuse of their personal information. The agency&\#x27;s lack of notification may also undermine public trust and could prompt regulatory review or policy changes regarding breach disclosure.

**「Community Discussion」** Commenters criticized the agency&\#x27;s assessment of the data as low sensitivity, arguing that the exposed metadata could be valuable for scammers. Some compared the incident to other government agencies&\#x27; security practices, noting that stricter authentication measures elsewhere followed previous breaches.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/List_of_UK_government_data_losses">List of UK government data losses - Wikipedia</a></li>
<li><a href="https://ransomnews.com/hmrc-contact-records-breach-2026/">HMRC confirms breach of 8.5 million contact records</a></li>
<li><a href="https://www.mlex.com/mlex/articles/2569212/uk-tax-authority-reprimanded-over-cyberattack-exposing-data-of-8-5-million-people">UK tax authority reprimanded over cyberattack exposing data ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#data breach`, `#government`, `#privacy`

---

<a id="item-tech-news-12"></a>
### [Libjpeg-Turbo Maintainer Raises Sustainability Concerns](https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959) ⭐️ 7.0/10

A discussion on GitHub highlights the sustainability challenges facing libjpeg-turbo, a widely used open source JPEG codec library. The maintainer expresses concerns about long-term maintenance, funding, and the evolving contribution model, noting that current open source processes may no longer be viable. The conversation reflects broader issues in open source infrastructure, particularly regarding the lack of financial support from major corporate users and the potential need for more restrictive contribution policies.

hackernews · Y-bar · Dec 18, 14:18 · [Discussion](https://news.ycombinator.com/item?id=50951802)

**「Background」** Libjpeg-turbo is a widely used open source JPEG image codec library that implements both the traditional libjpeg API and the TurboJPEG API, offering performance improvements and additional features such as colorspace extensions. It originated as an MMX-accelerated derivative of libjpeg v6b and has become a critical component in many software projects. Recent discussions have focused on the sustainability and maintenance challenges faced by its developers, reflecting broader issues in open source software support.

**「Impact」** Organizations and developers relying on libjpeg-turbo may face increased uncertainty about the project&\#x27;s future maintenance and support. They may need to consider contributing financially, participating more actively in the project&\#x27;s governance, or preparing for possible forks or changes in contribution policies.

**「Community Discussion」** Commenters debated possible new models for open source sustainability, such as requiring vetting or fees for contributions, and restricting access to certain features. Some users shared personal experiences with burnout and lack of corporate support, while others questioned the transparency of security issue handling within the project.

<details><summary>References</summary>
<ul>
<li><a href="https://www.libjpeg-turbo.org/">libjpeg - turbo | Main / libjpeg - turbo</a></li>
<li><a href="https://github.com/libjpeg-turbo/libjpeg-turbo">GitHub - libjpeg - turbo / libjpeg - turbo : Main libjpeg - turbo repository</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#software-maintenance`, `#community`, `#software-engineering`

---

<a id="item-tech-news-13"></a>
### [Huawei Sets 2027 Target for 2 Million+ AI Chip Shipments Amid Memory Constraints](https://www.reuters.com/world/china/huawei-targets-over-2-million-ai-chips-2027-memory-shortage-threatens-goal-2026-12-18/) ⭐️ 7.0/10

Huawei has issued planning guidance to suppliers aiming to ship over 2 million AI chips by 2027, approximately double its 2026 shipments of over 1 million Ascend chips. This target is not a firm delivery forecast but a strategic goal. The company faces a significant risk from shortages of high bandwidth memory \(HBM\), which is critical for AI chip performance. Huawei has advised some customers to source their own HBM and warned that certain products may need to use older memory types such as HBM2, HBM2E, or LPDDR5.

telegram · zaihuapd · Dec 18, 10:37

**「Background」** High-bandwidth memory \(HBM\) is a critical component for AI chips, enabling the fast data transfer rates required for advanced AI workloads. China, including companies like Huawei, faces limited supplies of HBM, which constrains domestic AI chip production. To address this, Huawei has reportedly asked some customers to secure their own HBM supplies, reflecting ongoing supply chain challenges in the Chinese semiconductor industry.

**「Impact」** Customers planning to use Huawei&\#x27;s AI chips may need to secure their own high bandwidth memory or accept products with older, potentially less performant memory types, which could affect deployment timelines and system capabilities.

<details><summary>References</summary>
<ul>
<li><a href="https://www.investing.com/news/stock-market-news/huawei-targets-doubling-ai-chip-shipments-in-2027-reuters-reports-5094293">Huawei targets doubling AI chip shipments in 2027 , Reuters reports...</a></li>
<li><a href="https://www.ainchina.com/blog/hbm-memory-war-china-ai-chip-bottleneck-2026/">The $4,000 Memory Problem: How HBM Became the Real Battlefield...</a></li>

</ul>
</details>

**Tags**: `#AI hardware`, `#semiconductors`, `#supply chain`, `#industry strategy`

---

<a id="item-tech-news-14"></a>
### [Tsinghua Postdoc Claims ECDLP Algorithm via GPT-6.3 Astra](https://www.kaiyizhang.com/articles/discrete-logarithms.html) ⭐️ 7.0/10

Tsinghua University postdoctoral researcher Kaiyi Zhang has released a 37-page preprint claiming to have discovered a classical algorithm for the elliptic curve discrete logarithm problem \(ECDLP\) with the assistance of GPT-6.3 Astra. The paper, primarily generated by AI and not yet reviewed or understood by humans, estimates the algorithm requires about 2^151 operations on 256-bit curves—less efficient than the current best-known classical methods, which require about 2^128 operations. The formal proof in Lean 4 only covers the existence of the algorithm, not its computational complexity, and the results remain unverified by independent experts. The researcher&\#x27;s OpenAI account was reportedly banned following this work.

telegram · zaihuapd · Dec 18, 11:28

**「Background」** The elliptic curve discrete logarithm problem \(ECDLP\) is a foundational challenge in modern cryptography, underpinning the security of many public-key systems. Classical algorithms for ECDLP are known, but their best-known computational complexity is exponential, and no efficient \(polynomial-time\) classical solution has been found. The recent release of GPT-6.3 Astra enabled researchers to experiment with large-context, multi-agent AI-assisted mathematical exploration, as described by Zhang Kaiyi, who began this research immediately after the model&\#x27;s launch and used advanced features such as Codex&\#x27;s persistent mode and a 500,000-token context window.

<details><summary>References</summary>
<ul>
<li><a href="https://www.sohu.com/a/1116753065_122004016">清华博士后张凯羿借助GPT-6.3 Astra发布椭圆曲线离散对数新算法_研究_...</a></li>
<li><a href="https://finance.sina.com.cn/tech/digi/2026-12-18/doc-inkeqkac1178781.shtml">清华博士后张凯羿借助 GPT-6.3 Astra 找到椭圆曲线离散对数经典算法，...</a></li>
<li><a href="https://www.toutiao.com/article/7720613918980325914/">清华博士后张凯羿借助GPT-6.3 Astra找到椭圆曲线离散对数经典算法</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#artificial intelligence`, `#formal verification`, `#research`

---

<a id="item-tech-news-15"></a>
### [Nvidia Requires Cloud Providers to Vet and Report Downstream Customers](https://thenextweb.com/news/nvidia-neoclouds-export-controls-vet-downstream-customers-cnbc) ⭐️ 7.0/10

Nvidia now mandates that cloud providers renting its chips must vet and report downstream customers for suspected export control violations, and maintain records of these checks. This policy follows new US export rules, effective November 19, restricting Chinese entities from remotely accessing advanced AI chips. The requirement extends beyond direct customers to include all subsequent users of Nvidia-powered compute resources.

telegram · zaihuapd · Dec 18, 14:24

**「Background」** The U.S. government implemented new export control rules on November 19, restricting Chinese entities from remotely accessing advanced AI chips. In response, Nvidia is now requiring cloud providers that use its chips to vet and report not only their direct customers but also downstream users for potential export control violations. This compliance measure follows concerns expressed by Nvidia&\#x27;s CEO, Jensen Huang, about the difficulty of tracking chip usage several layers down the supply chain.

**「Impact」** Cloud providers using Nvidia chips will need to implement stricter customer due diligence and reporting processes, potentially increasing compliance costs and operational complexity, especially for those serving customers in or connected to China.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/18/nvidia-ai-cloud-compliance.html">Nvidia asks AI cloud firms to vet downstream customers</a></li>
<li><a href="https://www.rev.com/transcripts/huang-testifies-in-senate">Nvidia Jensen Huang Testifies Senate | Rev</a></li>

</ul>
</details>

**Tags**: `#AI hardware`, `#export controls`, `#cloud computing`, `#technology industry`

---

<a id="item-tech-news-16"></a>
### [Moonshot AI&\#x27;s Internal Model &\#x27;kimi-k3.2-flash&\#x27; Leaked with 1M Token Context](https://x.com/lyraxana/status/2133894221237191048) ⭐️ 7.0/10

An internal model from Moonshot AI, named &\#x27;kimi-k3.2-flash&\#x27;, has reportedly been discovered and is currently being tested by early users. According to leaked screenshots, the model features a context window of 1,048,576 tokens \(approximately 1 million\) and supports multimodal inputs, including vision, video, and reasoning tasks. This is described as Moonshot AI&\#x27;s first &\#x27;Flash&\#x27; level model. There has been no official statement or technical confirmation from Moonshot AI regarding this model.

telegram · zaihuapd · Dec 18, 15:25

**「Background」** Moonshot AI is known for developing large-scale language models, including the Kimi series, which feature multi-trillion parameter counts and extensive context windows. The Kimi K3 model, for example, is built on proprietary attention mechanisms and supports native vision capabilities with a 1-million-token context window. These models are designed for advanced tasks such as long-horizon coding, 3D creation, and complex reasoning, positioning Moonshot AI as a competitor in the field of high-capacity, multimodal AI systems.

<details><summary>References</summary>
<ul>
<li><a href="https://www.moonshot.ai/">Moonshot AI</a></li>
<li><a href="https://github.com/moonshotai">Moonshot AI - GitHub</a></li>

</ul>
</details>

**Tags**: `#AI models`, `#large context window`, `#multimodal`, `#leak`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [How vLLM Ascend Prevents NPU Stalls in MoE Inference](https://vllm.ai/blog/2026-12-18-vllm-ascend-eplb) ⭐️ 9.0/10

rss · vLLM Blog · Dec 18, 00:00

**「Background」** When deploying large Mixture-of-Experts \(MoE\) models across multiple Ascend NPUs, token routing often becomes skewed: a few popular experts overload their NPUs while others remain idle. Because MoE layers require synchronization, a single overloaded NPU can stall the entire cluster, increasing both initial and per-token latency. Existing approaches to load balancing, like simply duplicating hot experts, struggle to avoid inference stalls and inefficient resource use in production environments.

**「Solution」** The author details how vLLM Ascend&\#x27;s asynchronous Expert Parallelism Load Balancer \(EPLB\) addresses these challenges through a multi-faceted, hardware-aware design. The system separates planning, weight movement, and inference into fully asynchronous planes, allowing expert weights to be transferred and committed layer-by-layer without pausing active inference. The STAIR policy, vLLM Ascend&\#x27;s default, models not just average load but also temporal spikes and expert co-activation, using covariance-aware risk metrics and dual hysteresis gates to trigger rearrangements only when necessary and avoid oscillations. Expert weights are moved using HIXL one-sided transfers, which copy data directly between NPUs in their native FRACTAL\_NZ format, eliminating costly format conversions and host CPU involvement. Routing tables are updated in-place with fixed shapes to maintain compatibility with Ascend&\#x27;s static graph replay, and operator fusion further reduces latency by combining gating and expert mapping into a single kernel. The system supports a wide range of quantization formats and hardware generations, with fast failure for unsupported cases. Benchmarks on an 8×A5 node show a 7.5% throughput gain, reduced mean and tail latencies, and no visible inference stalls during live expert migrations, demonstrating that async EPLB can rebalance load dynamically without disrupting inference.

**「Takeaway」** vLLM Ascend&\#x27;s async EPLB demonstrates that careful, hardware-aware engineering—combining statistical load modeling, asynchronous weight movement, and graph-safe operator fusion—can eliminate NPU stalls and improve MoE inference efficiency without sacrificing latency or stability. This approach offers practical lessons for distributed inference and load balancing on specialized hardware.

**Tags**: `#mixture-of-experts`, `#distributed-inference`, `#hardware-optimization`, `#load-balancing`, `#machine-learning-engineering`

---

<a id="item-tech-blog-2"></a>
### [Nostalgia for the Old Internet Is Really About Aging](https://seangoedecke.com/the-internet-didnt-get-worse-you-just-got-old/) ⭐️ 5.0/10

rss · Sean Goedecke · Dec 18, 00:00

**「Background」** Many people today express nostalgia for the &\#x27;old internet&\#x27;—the era of forums, IRC, and early social platforms—claiming that online communities were once more vibrant, authentic, and exciting. This sentiment has been reignited by cultural touchstones like Randall Munroe’s xkcd comic, which evoke memories of formative online experiences. The author questions whether this perceived decline is due to changes in the internet itself or something more personal.

**「Solution」** Sean Goedecke argues that the sense of loss many feel about the internet is less about technological or cultural decline and more about the natural process of aging. He observes that the excitement, novelty, and deep immersion people recall from the early internet are typical of adolescence, when individuals have more free time and are eager to explore new communities and ideas. The author notes that each generation finds its own niche spaces—whether on forums, Reddit, Discord, or Twitch—and that the mechanisms for forming tight-knit online groups are as available as ever. He cautions against idealizing the past, pointing out that the &\#x27;old internet&\#x27; was rife with exclusion, misogyny, and toxic gatekeeping, aspects often glossed over in nostalgic recollections. While some unmoderated, insular communities still exist, most people have moved to better-moderated, more inclusive spaces. Ultimately, Goedecke suggests that what people truly miss is the feeling of discovery and belonging that comes with youth, not a lost technological golden age.

**「Takeaway」** The author contends that nostalgia for the &\#x27;old internet&\#x27; reflects a longing for youthful experiences rather than an actual decline in online community quality, and that cultivating a sense of wonder is a personal journey, not a technical problem to solve.

**Tags**: `#internet culture`, `#nostalgia`, `#online communities`, `#sociology`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Federal Reserve Considers Ending or Replacing &\#x27;Dot Plot&\#x27; Interest Rate Tool](https://www.cnbc.com/2026/12/18/fed-dot-plot-interest-rate-projections-2027.html) ⭐️ 9.0/10

The Federal Reserve is considering replacing or eliminating its &\#x27;dot plot&\#x27; tool, which shows policymakers&\#x27; interest rate forecasts, according to statements from Chairman Kevin Warsh and other officials. Any change would likely take effect in 2027 and could significantly alter how the Fed communicates its policy expectations to the public.

rss · CNBC Finance · Dec 18, 17:11

**「Background」** The Federal Reserve&\#x27;s &\#x27;dot plot&\#x27; was introduced in 2012 as part of its Summary of Economic Projections to show where individual policymakers expect interest rates to be in coming years, aiming to increase transparency about future monetary policy decisions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.federalreserve.gov/econres/feds/anchored-to-the-dot-plot-central-bank-projections-and-interest-rate-expectations.htm">Anchored to the Dot Plot: Central Bank Projections and ...</a></li>
<li><a href="https://www.britannica.com/money/what-is-the-fed-dot-plot">Fed Dot Plot | Interpreting the FOMC’s Summary of Economic ... The Evolution of Disagreement in the Dot Plot - SF Fed Anchored to the Dot Plot: Central Bank Projections and ... The Evolution of Disagreement in the Dot Plot December 2026 Fed Dot Plot Implications for Bonds ... - Bondsavvy</a></li>

</ul>
</details>

**Tags**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#market communication`, `#policy transparency`

---

<a id="item-finance-news-2"></a>
### [New York Fed President Williams says AI-driven inflation likely will require higher interest rates](https://www.cnbc.com/2026/12/18/fed-williams-ai-inflation-interest-rates.html) ⭐️ 7.0/10

New York Fed President Williams indicated that AI-driven demand is fueling inflation and may require higher interest rates, signaling a potentially tighter monetary policy stance.

rss · CNBC Finance · Dec 18, 19:54

**Tags**: `#Federal Reserve`, `#interest rates`, `#inflation`, `#artificial intelligence`, `#monetary policy`

---

<a id="item-finance-news-3"></a>
### [Nvidia Proposes New Revenue-Sharing Model for Overseas Cloud Providers](https://www.bloomberg.com/news/articles/2026-12-17/nvidia-proposes-new-revenue-sharing-terms-to-cloud-providers?srnd=phx-technology) ⭐️ 7.0/10

Nvidia has begun offering cloud service providers outside the US a new business model in which Nvidia retains ownership of data center servers and shares revenue based on GPU rental fees, according to Bloomberg. The revenue split will depend on the prices cloud providers charge their customers.

telegram · zaihuapd · Dec 18, 05:00

**「Background」** Nvidia previously sold its AI server hardware outright to cloud service providers, but is now proposing to keep ownership of its Vera Rubin 200 servers outside the US and share revenue from their use instead.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidia-will-charge-usd5-per-gpu-hour-to-rent-ai-servers-to-its-customers-instead-of-selling-them-to-curb-smuggling-to-china-cloud-providers-will-get-a-cut-of-usd3-per-hour-and-profit-sharing-above-usd8-but-nvidia-reportedly-retains-hardware-ownership">Nvidia will charge $5 per GPU-hour to rent AI servers to its ...</a></li>
<li><a href="https://shiftdelete.net/en/nvidia-vera-rubin-ownership-model-regional-cloud-providers">Nvidia Will Keep Ownership of Vera Rubin Systems for Regional ...</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#cloud computing`, `#semiconductors`, `#business model`

---