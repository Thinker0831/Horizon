---
layout: default
title: "Horizon Summary: 2026-12-02 (EN)"
date: 2026-12-02
lang: en
---

> From 49 items, 22 important content pieces were selected

---

**Technology News**
1. [Amazon Releases Ergo: 1.1T Parameter Open-Weights Model](#item-tech-news-1) ⭐️ 9.0/10
2. [Debate Over AI Threats to Modern Cryptography](#item-tech-news-2) ⭐️ 8.0/10
3. [DeepMind Releases CellGemma for Predicting Cellular Drug Responses](#item-tech-news-3) ⭐️ 8.0/10
4. [Ty 1.0: Fast Rust-Based Python Type Checker Released](#item-tech-news-4) ⭐️ 8.0/10
5. [OpenAI Announces GPT-6.2 Cyber Model with Enhanced Security](#item-tech-news-5) ⭐️ 8.0/10
6. [Tencent, Alibaba, ByteDance Shift Nvidia Budgets to Domestic AI Chips](#item-tech-news-6) ⭐️ 8.0/10
7. [Chinese Team Achieves 1 Tbps Laser Wireless Communication Record](#item-tech-news-7) ⭐️ 8.0/10
8. [Critical Essay on AI Sparks Debate on Ethics and Societal Impact](#item-tech-news-8) ⭐️ 7.0/10
9. [ATProto Private Data Protocol Enters Beta](#item-tech-news-9) ⭐️ 7.0/10
10. [Code-Driven AI Illustrations vs. Image Model Outputs: Utility and Editability](#item-tech-news-10) ⭐️ 7.0/10
11. [AI Scaling Challenges Traditional Software Engineering Practices](#item-tech-news-11) ⭐️ 7.0/10
12. [AT Protocol Launches &\#x27;Spaces&\#x27; Public Beta for Private Data Sharing](#item-tech-news-12) ⭐️ 7.0/10
13. [Kling AI Adds Dolby Vision HDR to Video Generation Platform](#item-tech-news-13) ⭐️ 7.0/10
14. [US House Republicans Summarize Nvidia CEO Huang&\#x27;s Closed-Door Interview](#item-tech-news-14) ⭐️ 7.0/10
15. [Xiaomi Unveils Xiaomi-Robotics-U1 Embodied Multi-View AI Model](#item-tech-news-15) ⭐️ 7.0/10

**Technology Blog**
1. [NVIDIA Aerial Sense: Programmable Sensing for Cellular Networks](#item-tech-blog-1) ⭐️ 7.0/10
2. [NVIDIA Space Computing Platform for Orbital and Geospatial AI](#item-tech-blog-2) ⭐️ 6.0/10

**Financial News**
1. [Warren Buffett, Legendary Investor, Dies at 96](#item-finance-news-1) ⭐️ 9.0/10
2. [China Imposes Export Controls on Advanced Humanoid Robots](#item-finance-news-2) ⭐️ 7.0/10
3. [Jensen Huang&\#x27;s Nvidia return shows the U.S.-China AI race is about more than chips](#item-finance-news-3) ⭐️ 7.0/10
4. [Microsoft Estimates $500 Million Revenue Loss from November Outlook Outage](#item-finance-news-4) ⭐️ 7.0/10
5. [US Population May Decline for First Time in 2026](#item-finance-news-5) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Amazon Releases Ergo: 1.1T Parameter Open-Weights Model](https://pasqualepillitteri.it/en/news/38315/amazon-launches-ergo-open-weights-model-1-1-trillion-parameters) ⭐️ 9.0/10

Amazon has launched Ergo, a 1.1 trillion parameter AI model with open weights, using a Mixture-of-Experts \(MoE\) architecture. Ergo is now available on Amazon Bedrock, with pricing set at $1 per million input tokens and $3 per million output tokens. Amazon claims Ergo leads or is second among open-weight models in benchmark performance, trailing only proprietary models from OpenAI and Anthropic, and offers significantly lower inference costs compared to Claude Opus 5.5 and Kimi K3.1 Pro. The model is positioned as a US-based alternative to large Chinese models, especially amid ongoing export restrictions.

telegram · zaihuapd · Dec 2, 02:00

**「Background」** Open-weight models are large language models whose trained weights are made available for download and independent deployment, allowing users to run the model on their own infrastructure or through supported platforms. Amazon Ergo is a mixture-of-experts \(MoE\) transformer model, meaning each token processed by the model activates only a subset of its total parameters—in this case, 55 billion out of 1.1 trillion per token. The model&\#x27;s weights are distributed under the Amazon Ergo Open-Weights License, which governs how they can be used.

**「Impact」** Developers and organizations now have access to a high-performance, large-scale open-weight language model from a US provider, potentially reducing reliance on Chinese models and lowering operational costs for large language model applications. However, the license restricts modification of the model to disable safety features, which may limit some open-source use cases.

**「Community Discussion」** Some users argue that Ergo&\#x27;s license is not truly open due to prohibitions on modifying safety features, while others praise its strong benchmark results, low cost, and high throughput on AWS infrastructure. There is also discussion about the model&\#x27;s architecture being conventional but achieving impressive performance, likely due to effective pre-training and reinforcement learning.

<details><summary>References</summary>
<ul>
<li><a href="https://aws.amazon.com/products/ergo/">Open - Weight LLM - Amazon Ergo - AWS</a></li>
<li><a href="https://www.aboutamazon.com/amazon-ergo">Introducing Amazon Ergo : A fast, cost-effective open - weights model</a></li>
<li><a href="https://huggingface.co/Amazon-FMR/Ergo">Amazon -FMR/ Ergo · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#large language models`, `#open source`, `#AI infrastructure`, `#industry news`

---

<a id="item-tech-news-2"></a>
### [Debate Over AI Threats to Modern Cryptography](https://www.argmin.net/p/cryptopocalypse) ⭐️ 8.0/10

A recent blog post has sparked debate about whether advanced AI models could soon discover vulnerabilities in widely used cryptographic systems, potentially undermining digital security. The discussion is speculative, with no concrete evidence of such a breakthrough, but it highlights concerns about secrecy in the AI industry, possible government intervention, and the credibility of claims regarding AI&\#x27;s capabilities. The post and ensuing debate reflect heightened anxiety in the security and technology communities about the pace of AI progress and its implications for cryptography.

hackernews · \_delirium · Dec 1, 15:37 · [Discussion](https://news.ycombinator.com/item?id=50716305)

**「Background」** Artificial intelligence and cryptography have a long history of interaction, with early computers often used for cryptanalysis. Recent years have seen a surge in research at the intersection of AI and cryptography, including AI-aided cryptanalysis and the use of machine learning to analyze or potentially break cryptographic systems. As AI models become more powerful, concerns have grown about their ability to discover vulnerabilities in widely used cryptosystems, prompting both academic and industry attention to the security implications.

**「Community Discussion」** Commenters are divided: some suspect that rumors of AI-driven cryptographic breakthroughs are marketing tactics, while others argue that if such a discovery occurred, government agencies would likely suppress the news for national security reasons. There is also skepticism about the credibility of public claims, with some noting that rapid AI advances could plausibly lead to major cryptographic vulnerabilities in the near future.

<details><summary>References</summary>
<ul>
<li><a href="https://csrc.nist.gov/csrc/media/Presentations/2024/crclub-2024-01-10/images-media/20240110-crypto-club--luca-marriot--slides--synergies-ai-crypto.pdf">Synergies between AI and Cryptography</a></li>
<li><a href="https://eprint.iacr.org/2026/1006">Current trends in AI-Aided Cryptography</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#artificial-intelligence`, `#security`, `#industry-impact`

---

<a id="item-tech-news-3"></a>
### [DeepMind Releases CellGemma for Predicting Cellular Drug Responses](https://deepmind.google/models/gemma/cellgemma/) ⭐️ 8.0/10

Google DeepMind has released CellGemma, an open AI model based on Gemma 4, designed to predict human cellular responses to drugs. The model allows researchers to virtually screen thousands of candidate therapies before conducting laboratory experiments, integrating various input types such as chemical, genetic, and clinical data. According to DeepMind, CellGemma outperforms previous models in predicting average cellular response shifts, achieving a 49% accuracy compared to the previous best of 31%. The model is now available for use by the research community.

hackernews · estebandalelr · Dec 2, 08:41 · [Discussion](https://news.ycombinator.com/item?id=50726701)

**「Background」** CellGemma is an open AI model developed by Google DeepMind, based on the Gemma 4 E4B architecture, and is specifically fine-tuned to predict how human cells respond to various treatments. The model processes baseline gene expression data along with information about chemical or genetic perturbations, enabling researchers to virtually screen thousands of drug and gene candidates before conducting laboratory experiments. This approach aims to streamline and prioritize drug discovery efforts by providing early computational insights into cellular responses.

**「Impact」** Researchers in drug discovery and biomedical fields can use CellGemma to prioritize experimental candidates more efficiently, potentially reducing time and costs associated with early-stage cancer therapy development. The model&\#x27;s improved predictive accuracy over previous benchmarks may lead to more effective preclinical screening.

**「Community Discussion」** Some commenters express skepticism about the feasibility of predicting complex cellular responses from high-level inputs, questioning the model&\#x27;s underlying mechanisms. Others highlight the significance of CellGemma&\#x27;s performance improvement over existing models and see it as a promising direction for AI-driven biomedical research.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/">CellGemma: Predicting cell responses to help accelerate ...</a></li>
<li><a href="https://gemma.ai/models/cellgemma/model-card/">CellGemma model card - Gemma Docs</a></li>

</ul>
</details>

**Tags**: `#AI models`, `#biomedical research`, `#machine learning`, `#drug discovery`

---

<a id="item-tech-news-4"></a>
### [Ty 1.0: Fast Rust-Based Python Type Checker Released](https://astral.sh/blog/ty-1.0) ⭐️ 8.0/10

Ty 1.0, a fast Python type checker and language server written in Rust, has been released and is now recommended for production use. It is already the default type checker at OpenAI, where it delivered a median 24x speedup and 73% reduction in peak memory usage compared to previous tools. Ty 1.0 offers built-in support for Django projects \(with the django-types package\) and currently achieves a 97% pass rate on the Python typing conformance suite. This release positions Ty as a strong alternative to established tools like mypy and pyright.

hackernews · burntsushi · Dec 1, 16:55 · [Discussion](https://news.ycombinator.com/item?id=50717444)

**「Background」** Type checking in Python is typically performed by external tools such as mypy, Pyright, and Pyrefly, which analyze code for type errors without executing it. Ty is a new type checker and language server written in Rust, designed to offer faster performance and lower memory usage compared to these established tools. Its 1.0 release marks its recommendation for production use and adoption at large organizations like OpenAI.

**「Impact」** Python developers, especially those working on large codebases or using Django, can expect significantly faster type checking and lower memory usage by adopting Ty 1.0. However, projects may need to adjust their code to be more type-friendly, particularly when using frameworks like Django or SQLAlchemy.

**「Community Discussion」** Commenters note Ty&\#x27;s rapid improvement in conformance, now matching or exceeding other tools, and express interest in re-evaluating it for their projects. Some users highlight that effective type checking in Django and similar frameworks still requires code changes, and others critique the clarity of Ty&\#x27;s benchmark presentation in the announcement.

<details><summary>References</summary>
<ul>
<li><a href="https://astral.sh/blog/ty-1.0">ty 1.0: an extremely fast Python type checker and language server</a></li>
<li><a href="https://jamilxt.com/blog/ty-1-0-vs-mypy-pyright-pyrefly-migration-guide">ty 1.0 vs mypy, Pyright and Pyrefly: Read the Benchmarks ...</a></li>

</ul>
</details>

**Tags**: `#python`, `#type-checking`, `#language-server`, `#tooling`, `#open-source`

---

<a id="item-tech-news-5"></a>
### [OpenAI Announces GPT-6.2 Cyber Model with Enhanced Security](https://x.com/OpenAI/status/2127923202923860274) ⭐️ 8.0/10

OpenAI has announced GPT-6.2 Cyber, a new language model designed with enhanced cybersecurity capabilities and improved token efficiency. The model will be available for early access to eligible customers via the OpenAI API, Codex, and Amazon Bedrock. As part of an expanded partnership with AWS, OpenAI will also provide up to $25 million in AWS cloud credits for cybersecurity projects in critical service industries. Technical details about the model&\#x27;s architecture or independent validation of its security improvements have not been disclosed.

telegram · zaihuapd · Dec 2, 02:10

**「Background」** OpenAI has previously released several iterations of its GPT models, with each version introducing improvements in language understanding, efficiency, and specialized capabilities. The new GPT-6.2 Cyber model is part of an expanded partnership with AWS, and is designed to deliver stronger performance on cybersecurity tasks and more efficient token usage. Major organizations, such as JPMorgan Chase, are already piloting OpenAI&\#x27;s Cyber models on Amazon Bedrock for applications like red teaming and penetration testing.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/openai-aws-reinvent-2026/">OpenAI and AWS expand partnership at re:Invent | OpenAI</a></li>

</ul>
</details>

**Tags**: `#AI models`, `#cybersecurity`, `#OpenAI`, `#cloud services`

---

<a id="item-tech-news-6"></a>
### [Tencent, Alibaba, ByteDance Shift Nvidia Budgets to Domestic AI Chips](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/) ⭐️ 8.0/10

Tencent plans to cut up to half of its 2027 Nvidia chip and compute budget, redirecting funds to domestic AI chipmakers such as Huawei and Enflame Technology, in response to tightened US export restrictions on high-end data center hardware. Alibaba and ByteDance are making similar moves, with Alibaba increasing investment in its in-house chip unit Pingtouge and ByteDance boosting both self-developed and Huawei/Cambricon chip purchases. Despite this shift, domestic chip production capacity remains limited due to advanced manufacturing constraints, and Tencent&\#x27;s overall spending is expected to decline next year. Alibaba may also lower its long-term 20 GW data center target.

telegram · zaihuapd · Dec 2, 05:34

**「Background」** US export restrictions have recently limited Chinese companies&\#x27; access to Nvidia&\#x27;s advanced AI chips, significantly impacting their ability to source high-end hardware for data centers. Previously, Tencent, Alibaba, and ByteDance were major buyers of Nvidia chips, with planned purchases totaling tens of billions of dollars. These restrictions have prompted the companies to shift their budgets toward domestic chipmakers such as Huawei, Cambricon, and in-house solutions, as they seek alternatives to maintain AI infrastructure growth.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.yahoo.com/technology/ai/articles/tencent-alibaba-bytedance-shift-nvidia-052402523.html">Tencent , Alibaba , ByteDance shift Nvidia budgets to Chinese chips ...</a></li>
<li><a href="https://www.globalbankingandfinance.com/exclusive-bytedance-alibaba-tencent-place-over-35-billion/">ByteDance , Alibaba , Tencent Order $35B+ Nvidia Chips Amid US ...</a></li>

</ul>
</details>

**Tags**: `#AI hardware`, `#semiconductors`, `#technology industry`, `#China tech policy`

---

<a id="item-tech-news-7"></a>
### [Chinese Team Achieves 1 Tbps Laser Wireless Communication Record](https://www.ithome.com/1/035/627.htm) ⭐️ 8.0/10

The Chinese Academy of Sciences Aerospace Information Research Institute, in collaboration with several partners, has conducted a domestic record-setting laser wireless communication experiment, achieving a maximum downlink speed of 1 Tbps. The test was performed at the Miyun Remote Sensing Satellite Ground Station under strong atmospheric turbulence, maintaining stable, error-free communication for hours with over 95% transmission efficiency. This demonstration provides a technical foundation for Tbps-level high-speed communication in remote sensing satellites and future 6G satellite networks. The achievement is a national milestone, though not a global first.

telegram · zaihuapd · Dec 2, 10:40

**「Background」** Laser communication technology enables high-speed data transmission using light beams, offering much higher bandwidth than traditional radio frequency methods. The Chinese Academy of Sciences has previously developed and operated advanced laser communication systems for satellites, including quantum communication payloads and ground stations designed for challenging atmospheric conditions. These efforts have laid the groundwork for recent advances in high-throughput satellite and wireless network experiments.

<details><summary>References</summary>
<ul>
<li><a href="https://space.stackexchange.com/questions/17807/how-does-quess-chinas-quantum-communications-satellite-experiment-relay-entan">laser - How does QUESS, China &#x27;s quantum communications satellite...</a></li>
<li><a href="https://min.news/en/tech/31f09bc5523a03c97a5ec0644724efd4.html">Two-way laser communication between Earth and the Moon has...</a></li>

</ul>
</details>

**Tags**: `#laser-communication`, `#satellite-technology`, `#high-speed-networks`, `#hardware`

---

<a id="item-tech-news-8"></a>
### [Critical Essay on AI Sparks Debate on Ethics and Societal Impact](https://eugenrochko.com/robots) ⭐️ 7.0/10

A critical essay published by Eugen Rochko examines the societal and ethical implications of artificial intelligence, particularly large language models \(LLMs\). The essay raises concerns about misinformation, professional practice, energy use, and the concentration of power, prompting a substantive debate within the technology community. While some readers agree with the author&\#x27;s concerns, others argue that many issues are not unique to AI or are temporary challenges as society adapts to new tools. The discussion reflects ongoing uncertainty about the long-term consequences of widespread AI adoption.

hackernews · speckx · Dec 2, 14:34 · [Discussion](https://news.ycombinator.com/item?id=50729515)

**「Context on AI Criticism and Debate」** Artificial intelligence \(AI\), particularly large language models \(LLMs\), has become a central topic of societal and ethical debate as their capabilities and influence expand. Recent years have seen increased scrutiny of AI&\#x27;s impact on truth, professional practice, and the concentration of power, with critics raising concerns about misinformation, ethical risks, and the broader consequences of widespread AI adoption. These discussions often compare current AI challenges to those posed by earlier technologies, highlighting both new and persistent issues.

**「Community Discussion」** Commenters are divided: some echo the author&\#x27;s worries about AI&\#x27;s role in spreading misinformation and undermining professionalism, while others argue that these problems are not exclusive to AI or are due to user behavior rather than the technology itself. There is also debate over the risks of regulating AI, with some warning that excessive control could lead to a dystopian concentration of power.

**Tags**: `#AI ethics`, `#societal impact`, `#community debate`, `#technology criticism`

---

<a id="item-tech-news-9"></a>
### [ATProto Private Data Protocol Enters Beta](https://atproto.com/blog/the-spaces-public-beta-is-now-live) ⭐️ 7.0/10

ATProto has launched the public beta of its private data protocol, allowing developers to handle private data within decentralized applications built on the protocol. This beta release introduces new capabilities for privacy-preserving features and expands the types of applications that can be built on ATProto beyond public social networking. The protocol is now available for experimentation, but is not yet a finalized or production-ready standard.

hackernews · pfraze · Dec 1, 19:07 · [Discussion](https://news.ycombinator.com/item?id=50719485)

**「Background」** ATProto is a decentralized protocol designed to enable interoperable social applications, with a focus on user control and data portability. Previously, ATProto primarily supported public data and interactions, but lacked a standardized way to handle private data securely. The introduction of the private data protocol in beta allows developers to build applications that can manage private information, expanding the protocol&\#x27;s capabilities beyond public social networking.

**「Impact」** Developers can now build decentralized applications on ATProto that support private data, enabling use cases such as private messaging, private repositories, and more granular user data control. Early adopters should be aware that the protocol is still in beta and may undergo changes before reaching full production stability.

**「Community Discussion」** Commenters expressed enthusiasm about the protocol&\#x27;s potential, with some noting successful experiments in the alpha phase and anticipating innovative interoperable applications. Others discussed technical approaches to encryption and storage, and highlighted the importance of private repositories for broader adoption.

<details><summary>References</summary>
<ul>
<li><a href="https://atproto.com/blog/the-spaces-public-beta-is-now-live">The Spaces Public Beta is Now Live - AT Protocol</a></li>
<li><a href="https://news.ycombinator.com/item?id=50719485">ATProto &#x27;s private data protocol is now in beta | Hacker News</a></li>

</ul>
</details>

**Tags**: `#decentralized-protocols`, `#privacy`, `#beta-release`, `#software-engineering`

---

<a id="item-tech-news-10"></a>
### [Code-Driven AI Illustrations vs. Image Model Outputs: Utility and Editability](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 7.0/10

A recent discussion highlights that code-driven AI illustrations—such as those generated by large language models \(LLMs\) producing SVG or design code—offer greater editability and integration into business and design workflows compared to images generated by text-to-image models. The article notes that companies like Anthropic have chosen not to offer text-to-image models, instead relying on LLMs to generate visual assets from code, which reportedly meets the needs of many business customers. However, some practitioners argue that while code-driven outputs are easier to edit, the visual quality may not always match that of dedicated image models, especially for consumer-facing or high-fidelity use cases. The debate centers on the trade-off between editability and visual quality for different professional applications.

hackernews · gmays · Dec 2, 01:56 · [Discussion](https://news.ycombinator.com/item?id=50724017)

**「Background」** AI-generated images can be created either by code-driven approaches—where AI writes code \(such as SVG, HTML, or Python for graphics libraries\) to produce illustrations—or by using image models that generate raster images directly from text prompts. Code-driven illustrations are typically more editable and structured, making them suitable for business and design workflows that require precise adjustments. In contrast, image model outputs are often less editable but can produce more visually complex or artistic results with less technical intervention.

**「Community Discussion」** Commenters with experience in both code-driven and image model workflows note that code-generated illustrations are highly editable and suitable for technical or business diagrams, but may lack the polish or appeal needed for consumer products. Others highlight the growing capability of AI to directly manipulate design tools and generate code for complex assets, with some expressing satisfaction at the flexibility and parameterization this approach enables.

**Tags**: `#AI`, `#software engineering`, `#design tools`, `#image generation`, `#community debate`

---

<a id="item-tech-news-11"></a>
### [AI Scaling Challenges Traditional Software Engineering Practices](https://zmievsa.org/posts/the-bitter-lesson-ate-your-ai-factory/) ⭐️ 7.0/10

A recent analysis explores how the principle known as &\#x27;The Bitter Lesson&\#x27;—that general learning and scaling often outperform hand-crafted solutions—poses challenges to established software engineering workflows. The article questions the ongoing necessity of detailed specifications and human oversight in the age of advanced AI models, referencing current large language model \(LLM\) capabilities and industry practices. The discussion highlights both the potential for AI-driven development to streamline processes and the limitations of relying solely on models for complex, domain-specific tasks.

hackernews · adtovkat · Dec 2, 11:52 · [Discussion](https://news.ycombinator.com/item?id=50727922)

**「Background: The Bitter Lesson in AI」** The &\#x27;Bitter Lesson,&\#x27; articulated by AI researcher Rich Sutton in 2019, argues that the most significant advances in artificial intelligence have come from general methods that scale with increased computation, rather than from hand-crafted, domain-specific solutions. This principle has influenced the direction of AI research, favoring approaches like large-scale machine learning and deep learning over traditional software engineering techniques that rely heavily on human expertise and explicit specifications. The current discussion builds on this foundation, examining how these scaling advantages challenge established software engineering practices.

**「Community Discussion」** Commenters widely dispute the claim that AI makes specifications unnecessary, arguing that human context and clear requirements remain essential for complex problems. Others note that while AI models like Opus 5.5 have improved, prompt engineering and thoughtful initial input are still critical for effective results, and that the &\#x27;bitter lesson&\#x27; may not always hold in the long term.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cs.utexas.edu/~eunsol/courses/data/bitter_lesson.pdf">The Bitter Lesson</a></li>
<li><a href="https://agathon.ai/insights/richard-suttons-bitter-lesson-explains-why-your-ai-solution-feels-shallow">Richard Sutton &#x27;s Bitter Lesson , Explained (Why It Matters)</a></li>
<li><a href="https://wayintoai.com/ref/bitter-lesson">The Bitter Lesson | wayintoai</a></li>

</ul>
</details>

**Tags**: `#AI systems`, `#software engineering`, `#machine learning`, `#industry analysis`

---

<a id="item-tech-news-12"></a>
### [AT Protocol Launches &\#x27;Spaces&\#x27; Public Beta for Private Data Sharing](https://simonwillison.net/2026/Dec/1/at-protocol-spaces/) ⭐️ 7.0/10

The AT Protocol, which underpins the Bluesky social network, has launched a public beta of its new &\#x27;Spaces&\#x27; feature. This update allows users to create private or group-specific data spaces, in contrast to the protocol&\#x27;s previous public-only sharing model. Data for these spaces is still hosted on users&\#x27; Personal Data Servers \(PDS\), such as the popular bsky.social. The feature is primarily a platform capability for developers to build applications enabling selective data sharing, rather than a direct end-user tool.

rss · Simon Willison · Dec 1, 20:48

**「Background」** AT Protocol is an open social networking protocol that underpins platforms like Bluesky, previously supporting only public posts that were mirrored across the network. The introduction of &\#x27;Spaces&\#x27; follows an earlier alpha phase, during which developers tested private and group data sharing features and refined the specification. With the public beta now live, developers can build applications that enable private or group-specific data sharing, expanding the protocol&\#x27;s capabilities beyond public-only communication.

<details><summary>References</summary>
<ul>
<li><a href="https://atproto.com/blog/the-spaces-public-beta-is-now-live">The Spaces Public Beta is Now Live - AT Protocol</a></li>
<li><a href="https://atproto.com/blog/getting-ready-for-the-spaces-public-beta">Getting Ready for the Spaces Public Beta - AT Protocol</a></li>
<li><a href="https://simonwillison.net/2026/Dec/1/at-protocol-spaces/">AT Protocol: The Spaces Public Beta is Now Live</a></li>

</ul>
</details>

**Tags**: `#decentralized-social`, `#protocols`, `#privacy`, `#open-source`

---

<a id="item-tech-news-13"></a>
### [Kling AI Adds Dolby Vision HDR to Video Generation Platform](https://36kr.com/newsflashes/4094349732872706) ⭐️ 7.0/10

Kling AI has partnered with Dolby to integrate Dolby Vision HDR support into its AI video generation platform, making it the first such platform to offer this feature. As of now, overseas users can use Kling 4.0 to generate videos with Dolby Vision, which enables brighter highlights, deeper blacks, richer colors, and more detailed visuals. The announcement does not specify technical implementation details or availability for users in all regions.

telegram · zaihuapd · Dec 2, 02:48

**「Background」** Dolby Vision is a high dynamic range \(HDR\) video technology that enhances visual quality by providing brighter highlights, deeper blacks, and richer colors. Kling AI is an AI-powered video generation platform, and with the release of Kling 4.0, it now allows users to generate 4K videos with Dolby Vision HDR support. This integration brings advanced HDR capabilities, previously common in professional video production, to AI-generated content workflows.

<details><summary>References</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=Yr-UojtUttc">Kling AI Integrates Dolby Vision for AI Video Creation - YouTube</a></li>
<li><a href="https://vc.ru/id396556/3292842-dolby-vision-v-kling">Dolby Vision в Kling — Алексей Кучма на vc.ru</a></li>

</ul>
</details>

**Tags**: `#AI video generation`, `#Dolby Vision`, `#media technology`, `#industry partnership`

---

<a id="item-tech-news-14"></a>
### [US House Republicans Summarize Nvidia CEO Huang&\#x27;s Closed-Door Interview](https://foreignaffairs.house.gov/news/press-releases/top-five-takeaways-from-jensen-huang-s-transcribed-interview-with-the-house-foreign-affairs-committee) ⭐️ 7.0/10

The US House Foreign Affairs Committee Republicans released five key points from Nvidia CEO Jensen Huang&\#x27;s closed-door questioning. Huang stated he could not recall details about chip sales to Megaspeed or the reasons for halting supply, was unsure about reporting requirements related to personal matters, and deferred questions about military use of chips to the US government. He acknowledged awareness of AI chip smuggling reports but did not deny their existence, and clarified that export compliance and customer due diligence are handled by Nvidia&\#x27;s General Counsel, Teter, who is scheduled for further questioning on December 2. These disclosures focus on Nvidia&\#x27;s compliance with export controls and the company&\#x27;s internal responsibilities regarding sensitive chip sales.

telegram · zaihuapd · Dec 2, 06:00

**「Background」** Nvidia CEO Jensen Huang was questioned in closed-door sessions by U.S. congressional committees on December 1, 2026. The hearings focused on Nvidia&\#x27;s chip sales, export compliance, and potential national security concerns, particularly regarding AI chip exports and possible military applications. These sessions lasted approximately 11 to 12 hours and involved both the House Foreign Affairs and China Select Committees.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnn.com/2026/12/01/politics/live-news/jensen-huang-testimony-nvidia">Nvidia CEO Jensen Huang faces lawmakers | CNN Politics</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/01/jensen-huang-house-questioning-over-chinese-spy-affair">Jensen Huang tells lawmakers he doesn’t believe he... | The Guardian</a></li>
<li><a href="https://www.npr.org/2026/12/01/nx-s1-6059384/congress-nvidia-jensen-huang-hearings">Nvidia CEO tells Congress he didn&#x27;t compromise national security : NPR</a></li>

</ul>
</details>

**Tags**: `#AI hardware`, `#technology policy`, `#export controls`, `#industry regulation`

---

<a id="item-tech-news-15"></a>
### [Xiaomi Unveils Xiaomi-Robotics-U1 Embodied Multi-View AI Model](https://card.weibo.com/article/m/show/id/2309405371737000247323) ⭐️ 7.0/10

Xiaomi has announced the release of Xiaomi-Robotics-U1, an embodied AI model that unifies multi-view generation and editing tasks within a single system. The model supports five types of operations: transfer, replace, add, remove, and move. According to Xiaomi, Xiaomi-Robotics-U1 achieved the highest scores in overall performance, instruction following, and multi-view consistency on the company&\#x27;s internal evaluation set. The company also claims that, after training with only 1–8 hours of real-world demonstrations per task, the model&\#x27;s average success rate across five tasks in unseen environments increased from 11.1% to 82.2%, though these results are self-reported and not independently verified.

telegram · zaihuapd · Dec 2, 11:42

**「Background」** Embodied AI models are designed to enable robots to perceive and interact with their environment, often requiring the ability to process and generate information from multiple viewpoints. Xiaomi previously developed Robotics-1, a robot foundation model trained with large-scale pre-training and extensive real-robot demonstrations across diverse scenarios. The new Xiaomi-Robotics-U1 builds on this foundation by unifying multi-view generation and editing capabilities within a single model.

<details><summary>References</summary>
<ul>
<li><a href="https://theresanaiforthat.com/model/xiaomi-robotics-1/">Xiaomi - Robotics -1 | AI Model | There&#x27;s An AI For That</a></li>

</ul>
</details>

**Tags**: `#embodied AI`, `#robotics`, `#multi-view learning`, `#model release`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [NVIDIA Aerial Sense: Programmable Sensing for Cellular Networks](https://developer.nvidia.com/blog/nvidia-aerial-sense-unlocking-high-fidelity-sensing-in-cellular-networks/) ⭐️ 7.0/10

rss · NVIDIA CUDA Technical Blog · Dec 1, 19:00

**「Background」** Cellular networks constantly exchange radio signals, which not only enable communication but also reflect off objects in the environment. Integrated sensing and communication \(ISAC\) leverages these reflections to add sensing capabilities to wireless infrastructure, allowing 5G networks to detect and track objects. However, developing ISAC applications has been challenging due to limited access to radio measurements, programmable interfaces, and robust evaluation tools.

**「Solution」** NVIDIA Aerial Sense addresses these challenges by providing an open, programmable platform that integrates radio data access, GPU-accelerated signal processing, and AI-based sensing algorithms. The platform offers four levels of sensing integration: user equipment \(UE\) sensing, distributed unit \(DU\) sensing, multimodal sensing, and radio unit \(RU\) sensing. At the UE level, developers can use a CUDA-accelerated software UE and the uApp framework to process downlink signals for tasks like interference detection, demonstrated in robotics applications for maintaining reliable 5G connections. At the DU level, the dApp framework and ISAC SDK expose over 85 RAN data streams, enabling advanced processing such as range-Doppler mapping and AI-powered clutter suppression, with significant speedups and accuracy improvements over traditional methods. Multimodal sensing, though not yet available, aims to fuse RF data with camera and other sensor inputs for enhanced detection and classification, leveraging NVIDIA Holoscan and Cosmos Vision AI. The forthcoming RU-level tools will provide access to raw antenna data, supporting research into fine-grained localization and micro-Doppler analysis. To support development, Aerial Sense supplies measured datasets, synthetic data generation tools, and digital twin environments for simulation and evaluation, allowing developers to test algorithms before deploying on live networks.

**「Takeaway」** The author argues that NVIDIA Aerial Sense transforms cellular infrastructure into a flexible, high-fidelity sensing platform, enabling developers to build advanced ISAC applications by combining accessible radio data, GPU acceleration, and AI algorithms—though much of its utility currently depends on NVIDIA’s ecosystem and forthcoming tool releases.

**Tags**: `#cellular sensing`, `#AI signal processing`, `#programmable platforms`, `#5G/6G`, `#developer tools`

---

<a id="item-tech-blog-2"></a>
### [NVIDIA Space Computing Platform for Orbital and Geospatial AI](https://developer.nvidia.com/blog/nvidia-space-computing-platform-expands-computing-in-orbit-and-accelerates-geospatial-agents/) ⭐️ 6.0/10

rss · NVIDIA CUDA Technical Blog · Dec 1, 19:40

**「Background」** As satellite constellations proliferate, the volume of imagery and sensor data collected in orbit is rapidly outpacing the ability of traditional, Earth-based infrastructure to process it efficiently. This creates a bottleneck for applications like environmental monitoring, disaster response, and planetary-scale analytics, where timely insights are critical. Existing approaches struggle with the power, cooling, and latency constraints of moving massive datasets from space to ground for analysis.

**「Solution」** The author introduces NVIDIA&\#x27;s Space Computing Platform, a full-stack solution designed to bring accelerated AI computing directly into orbit. Central to this platform are Kyber Galaxy—a compact, space-qualified rack-scale system delivering up to 3.6 exaflops of inference performance per satellite—and GeoNeMo, an open toolkit that equips AI agents with geospatial expertise. Kyber Galaxy leverages innovations like a cableless NVLink midplane, radiation-tolerant components, and liquid radiative cooling to meet the harsh demands of space, while maintaining compatibility with NVIDIA&\#x27;s CUDA ecosystem for seamless deployment across terrestrial and orbital systems. GeoNeMo accelerates geospatial workflows by providing GPU-optimized libraries \(cuGeo for raster/vector data, cuRF for radar processing\), agent-first knowledge curation, and tools for developing sensor-specific foundation models. Early benchmarks show up to 17x speedups for raster processing and 32x for SAR backprojection compared to CPU pipelines. Real-world adoption by Planet Labs demonstrates the platform&\#x27;s impact: their satellites use NVIDIA Jetson modules for onboard AI, while ground systems leverage GeoNeMo to preprocess and search imagery archives, enabling faster, more actionable insights. The platform also supports simulation-ready 3D world generation for robotics and digital twin applications, integrating with NVIDIA Omniverse and Isaac Sim.

**「Takeaway」** NVIDIA&\#x27;s Space Computing Platform extends high-performance AI from Earth to orbit, enabling faster, more scalable geospatial intelligence by processing data where it&\#x27;s collected and empowering agents with domain-specific expertise. This approach promises to transform satellite data workflows, making real-time planetary insights and advanced simulation more accessible and efficient.

**Tags**: `#geospatial AI`, `#orbital computing`, `#GPU acceleration`, `#satellite data`, `#platform overview`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Warren Buffett, Legendary Investor, Dies at 96](https://www.cnbc.com/2026/12/01/warren-buffett-dies-at-age-96.html) ⭐️ 9.0/10

Warren Buffett, former CEO and chairman of Berkshire Hathaway, has died at age 96, with the company now valued at $1.2 trillion as of his passing. Buffett stepped down as CEO in 2025 and was succeeded by Greg Abel, while his son Howard Buffett became chairman in 2026.

rss · CNBC Finance · Dec 2, 01:10

**「Background」** Warren Buffett had already stepped down as CEO of Berkshire Hathaway at the end of 2025, with Greg Abel taking over as CEO and his son Howard Buffett becoming chairman as part of a long-planned succession process.

**「Impact」** Buffett&\#x27;s death marks a major leadership transition for Berkshire Hathaway and could affect investor confidence and decision-making across global financial markets.

<details><summary>References</summary>
<ul>
<li><a href="https://www.deccanchronicle.com/world/americas/warren-buffett-quits-as-berkshire-hathaway-chairman-1988665">Warren Buffett Quits as Berkshire Hathaway Chairman</a></li>
<li><a href="https://www.linkedin.com/news/story/buffett-succession-plan-moves-ahead-7093993/">Buffett succession plan moves ahead | LinkedIn</a></li>
<li><a href="https://www.inc.com/victoria-salves/warren-buffett-named-son-chairman-now-grandson-in-spotlight/91407717">Warren Buffett Just Named His Son Chairman. Now His Grandson Is...</a></li>

</ul>
</details>

**Tags**: `#leadership change`, `#Berkshire Hathaway`, `#capital markets`, `#systemic event`, `#investing`

---

<a id="item-finance-news-2"></a>
### [China Imposes Export Controls on Advanced Humanoid Robots](https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html) ⭐️ 7.0/10

China will require companies to obtain government licenses to export large and powerful humanoid robots and related technologies starting December 29, 2026, citing national security concerns. The new rules apply to robots meeting specific weight and performance thresholds, as well as certain software and technical know-how.

rss · CNBC Finance · Dec 2, 13:11

**「Background」** China has recently introduced several export controls targeting advanced technology, with the latest measures focusing on powerful humanoid robots and related software, citing national security concerns. These new rules follow earlier Chinese restrictions on technology exports and are part of a broader trend of tightening oversight on high-tech industries and cross-border technology flows.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html">China restricts exports of humanoid robots — and underlying tech</a></li>
<li><a href="https://interestingengineering.com/ai-robotics/china-to-restrict-humanoid-robots-exports">China to limit exports of advanced humanoid robots and their ...</a></li>

</ul>
</details>

**Tags**: `#export controls`, `#technology policy`, `#robotics`, `#China`, `#trade regulation`

---

<a id="item-finance-news-3"></a>
### [Jensen Huang&\#x27;s Nvidia return shows the U.S.-China AI race is about more than chips](https://www.cnbc.com/2026/11/25/jensen-huang-nvidia-ai-talent-race.html) ⭐️ 7.0/10

Jensen Huang&\#x27;s return as Nvidia CEO underscores the critical role of tech talent in the U.S.-China AI race, with implications for industry competition and policy scrutiny.

rss · CNBC Finance · Dec 2, 13:21

**Tags**: `#AI`, `#semiconductors`, `#executive leadership`, `#US-China relations`, `#talent mobility`

---

<a id="item-finance-news-4"></a>
### [Microsoft Estimates $500 Million Revenue Loss from November Outlook Outage](https://www.cnbc.com/2026/12/01/microsoft-outlook-outage-revenue-impact.html) ⭐️ 7.0/10

Microsoft reported that a nearly day-long Outlook outage in November may have caused an estimated revenue loss of close to $500 million, according to a company executive.

telegram · zaihuapd · Dec 2, 07:30

**「Background」** In November 2026, Microsoft experienced a widespread outage that disrupted Outlook and other Microsoft 365 services for nearly a full day, affecting users in Europe, Asia, and the United States and interrupting access for tens of thousands of customers.

**「Impact」** The outage mainly affected business clients in Europe and Asia, potentially slowing Microsoft 365 cloud business revenue growth and requiring Microsoft to compensate customers under service agreements.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/01/microsoft-outlook-outage-revenue-impact.html">Microsoft Outlook outage may cost nearly $500 million</a></li>
<li><a href="https://www.theguardian.com/technology/2026/nov/13/microsoft-outage-outlook-teams-word-excel-reports">Microsoft scrambles to fix global outage affecting Teams and Outlook</a></li>
<li><a href="https://www.usatoday.com/story/tech/2026/11/12/microsoft-down-outlook-365-outage-reports/92744582007/">Is Microsoft down? Users report Outlook , 365 issues Thursday</a></li>

</ul>
</details>

**Tags**: `#Microsoft`, `#earnings impact`, `#technology`, `#service outage`, `#cloud computing`

---

<a id="item-finance-news-5"></a>
### [US Population May Decline for First Time in 2026](https://finance.yahoo.com/economy/articles/us-population-poised-historic-decline-110000703.html) ⭐️ 7.0/10

Think tanks forecast that the US population could decline in 2026 for the first time since records began in 1790, with the American Enterprise Institute and Brookings Institution estimating a net outflow of 615,000 immigrants that year, exceeding natural population growth.

telegram · zaihuapd · Dec 2, 11:59

**「Background」** Since 1790, the US population has grown every year, but new research from the Brookings Institution and American Enterprise Institute now forecasts a decline in 2026, mainly due to stricter immigration policies under the Trump administration.

<details><summary>References</summary>
<ul>
<li><a href="https://www.apr.org/2026-12-02/the-u-s-faces-likely-population-loss-for-first-time-in-nations-history">The U.S. faces likely population loss for first time in ...</a></li>

</ul>
</details>

**Tags**: `#demographics`, `#immigration`, `#economic forecast`, `#policy impact`

---