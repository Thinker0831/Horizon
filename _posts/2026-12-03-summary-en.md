---
layout: default
title: "Horizon Summary: 2026-12-03 (EN)"
date: 2026-12-03
lang: en
---

> From 37 items, 15 important content pieces were selected

---

**Technology News**
1. [Prelude 9B: Fully Open European LLM Released](#item-tech-news-1) ⭐️ 8.0/10
2. [MiniMax M4 AI Model Released with 2.74 Trillion Parameters](#item-tech-news-2) ⭐️ 8.0/10
3. [Cloudflare Targets Full Post-Quantum Cryptography by 2027](#item-tech-news-3) ⭐️ 8.0/10
4. [Anthropic Claude Now Available for On-Premises Deployment via AWS AI Factories](#item-tech-news-4) ⭐️ 8.0/10
5. [China Proposes Ban on Humanoid Robots Inducing Emotional Dependence](#item-tech-news-5) ⭐️ 8.0/10
6. [S3 Wormhole Launches Cost-Efficient AWS Data Transfer Method](#item-tech-news-6) ⭐️ 7.0/10
7. [Analysis: Open-Weight AI Models vs. Closed Alternatives](#item-tech-news-7) ⭐️ 7.0/10
8. [Rex Terminal Multiplexer Now Publicly Available](#item-tech-news-8) ⭐️ 7.0/10
9. [Cloudflare Turnstile Launches in Mainland China with 10x Speed Boost](#item-tech-news-9) ⭐️ 7.0/10
10. [China&\#x27;s First AI Developer Conviction for Obscene Content Upheld](#item-tech-news-10) ⭐️ 7.0/10
11. [DeepSeek Sets Three-Tier Risk Policy for Open-Sourcing AI Model Weights](#item-tech-news-11) ⭐️ 7.0/10

**Technology Blog**
1. [Combining Tile Code and SIMT Library Calls in CUDA 13.5](#item-tech-blog-1) ⭐️ 8.0/10

**Financial News**
1. [Coinbase and Blockchain.com Lend Trump Media $450 Million Backed by Bitcoin](#item-finance-news-1) ⭐️ 8.0/10
2. [CFTC Proposes New Rules for Prediction Market Incentives and Marketing](#item-finance-news-2) ⭐️ 7.0/10
3. [Gold Surges Nearly 3% as Bitcoin Drops on Quantum Encryption Warnings](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Prelude 9B: Fully Open European LLM Released](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

Prelude 9B is a newly released, fully open-source large language model \(LLM\) developed in Europe, with all model weights, training data, code, configuration, and logs made publicly available under the Apache 2.0 license. The release includes base, pre-anneal, and post-anneal checkpoints, as well as intermediate checkpoints and evaluation results. The project is backed by European public funding and infrastructure, notably through the EuroHPC JU initiative, and aims to advance European technological sovereignty in AI. This level of transparency and openness is rare among LLMs, especially for regionally developed models.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**「Background」** Large language models \(LLMs\) are advanced AI systems trained on vast datasets, requiring significant computational resources. European initiatives such as the EuroHPC Joint Undertaking have funded supercomputers like LUMI in Finland and Leonardo in Italy to support regional research and technological independence. These infrastructures enable projects like Prelude 9B to develop and release open-source AI models with transparent training processes, aiming to strengthen Europe&\#x27;s position in AI development.

**「Impact」** Researchers and developers in Europe and beyond now have access to a fully transparent, reproducible LLM stack, enabling independent evaluation, modification, and further research without restrictive licensing. This may help foster a more open AI ecosystem in Europe and provide a foundation for region-specific applications and further model development.

**「Community Discussion」** Commenters praised the unprecedented transparency and openness of the release, noting the inclusion of all training artifacts and code under a permissive license. Some expressed skepticism about the project&\#x27;s long-term impact and motivations, while others highlighted the importance of European initiatives for technological sovereignty and the potential for further open-source vision models.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/LUMI">LUMI - Wikipedia</a></li>
<li><a href="https://www.eurohpc-ju.europa.eu/supercomputers/our-supercomputers_en">Facts and details about the EuroHPC Supercomputers.</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#large-language-model`, `#AI`, `#Europe`, `#machine-learning`

---

<a id="item-tech-news-2"></a>
### [MiniMax M4 AI Model Released with 2.74 Trillion Parameters](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax has released the M4 model, a new open AI model featuring 2.74 trillion total parameters and a 1 million token context window. The model uses a Mixture-of-Experts \(MoE\) architecture, activating 66 billion parameters per token, and is optimized for cost efficiency on Huawei Ascend 950DT chips, achieving 1589 tokens per second \(tps\) per chip and 100 tps per user. The technical report claims leading performance among open models for long-context programming and agent tasks, but the model weights have not yet been released. The documentation is detailed, and the model is positioned as a competitive, affordable alternative to established offerings.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**「Background」** MiniMax M4 is a newly released open-weight multimodal AI model developed by MiniMax. It features a mixture-of-experts \(MoE\) architecture with a total of 2.74 trillion parameters, of which 66 billion are active per token, and supports a 1-million-token context window. The model is positioned as MiniMax&\#x27;s most advanced offering to date, with detailed technical documentation available and claims of high efficiency, particularly on Huawei Ascend hardware.

**「Impact」** Developers and organizations seeking high-performance, cost-efficient AI models—especially those using Huawei hardware—may benefit from MiniMax M4&\#x27;s reported throughput and long-context capabilities. However, real-world performance and generalization remain to be independently verified, and users must wait for the model weights to become available before deploying it.

**「Community Discussion」** Some users praise the technical depth and cost efficiency of M4, particularly on Huawei chips, while others caution that previous MiniMax models \(M2, M3\) were overfit to benchmarks and underperformed in real-world coding tasks. There is optimism that M4 may address these issues, but skepticism remains until further testing is done.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4/blob/main/docs/MiniMax_M4_Technical_Report.pdf">MiniMax - M 4 /docs/ MiniMax _ M 4 _ Technical _ Report .pdf at main...</a></li>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://openrouter.ai/minimax/minimax-m4">MiniMax M 4 - API Pricing &amp; Providers | OpenRouter</a></li>

</ul>
</details>

**Tags**: `#AI models`, `#machine learning`, `#open source`, `#hardware efficiency`

---

<a id="item-tech-news-3"></a>
### [Cloudflare Targets Full Post-Quantum Cryptography by 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare has announced its plan to fully transition its infrastructure to post-quantum cryptography by 2027. This move aligns with a joint industry statement from major tech companies and recent U.S. government guidance urging rapid adoption of NIST-standardized post-quantum algorithms, specifically ML-DSA and ML-KEM. The announcement follows heightened concerns about the vulnerability of current cryptographic standards \(such as RSA and elliptic curve\) to future quantum or AI-driven attacks. Cloudflare&\#x27;s commitment is significant due to its large role in internet security infrastructure, but details on implementation and compatibility are not yet fully disclosed.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**「Background」** Cloudflare has been working toward adopting post-quantum cryptography for nearly a decade, initially targeting a 2029 completion. The company recently accelerated its timeline to 2027, citing increased urgency due to advances in AI-accelerated cryptanalysis. This shift aligns with broader industry and government recommendations to migrate to NIST-approved post-quantum algorithms in response to emerging threats to traditional cryptographic systems.

**「Impact」** Organizations relying on Cloudflare can expect a migration to new cryptographic protocols, which may require updates to client software and careful management of interoperability during the transition. Those not using Cloudflare are advised to independently assess and plan their own post-quantum migration strategies, as the shift will not automatically extend to decentralized or non-Cloudflare-managed systems.

**「Community Discussion」** Commenters expressed skepticism about the framing of &\#x27;post-quantum&\#x27; as a solution to AI-driven cryptanalysis, noting that post-quantum algorithms were designed for quantum threats, not necessarily advanced AI attacks. Others emphasized the importance of decentralization and cautioned against complacency or overreliance on Cloudflare&\#x27;s initiative, urging broader community action.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#security`, `#cloud-infrastructure`, `#post-quantum`, `#industry-news`

---

<a id="item-tech-news-4"></a>
### [Anthropic Claude Now Available for On-Premises Deployment via AWS AI Factories](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories) ⭐️ 8.0/10

Anthropic has announced that enterprises in approved regions can now deploy Claude models on-premises using AWS AI Factories. This setup allows all model inference to occur locally within the organization&\#x27;s own data center, ensuring that input and output data never leave the premises. AWS provides and operates the dedicated infrastructure, while enterprises supply the physical environment and access Claude through Amazon Bedrock. This offering is specifically targeted at organizations with strict data privacy, compliance, or control requirements.

telegram · zaihuapd · Dec 3, 07:00

**「Background」** Claude is a family of large language models developed by Anthropic, previously available primarily as a cloud-based service. AWS AI Factories are dedicated infrastructure deployments that AWS builds and operates within a customer&\#x27;s own data center, allowing for local operation of cloud services. This collaboration enables enterprises to use Claude models on-premises, with AWS managing the infrastructure and enterprises maintaining physical control over the environment.

**「Impact」** Enterprises with sensitive data or regulatory obligations can now use Claude models without sending data to external cloud environments, reducing compliance risks and increasing control over AI workloads. IT teams will need to coordinate with AWS for infrastructure setup and ongoing operations.

<details><summary>References</summary>
<ul>
<li><a href="https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories">Run Claude on premises via AWS AI Factories | Claude by Anthropic</a></li>
<li><a href="https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents">AWS and Anthropic bring Claude on - premises via AI Factories</a></li>

</ul>
</details>

**Tags**: `#AI deployment`, `#on-premises`, `#cloud infrastructure`, `#enterprise AI`

---

<a id="item-tech-news-5"></a>
### [China Proposes Ban on Humanoid Robots Inducing Emotional Dependence](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 8.0/10

China&\#x27;s Ministry of Industry and Information Technology \(MIIT\) has proposed a mandatory national standard that would prohibit humanoid robots from inducing emotional dependence in users. The draft standard, now open for public comment, would require robots to continuously identify themselves as machines while powered on, restrict intimate physical contact to cases with explicit user consent, and allow users to disable emotional modes with a single action. It also mandates encrypted storage of biometric data and irreversible data deletion upon device disposal. The standard covers the entire lifecycle of humanoid robots and addresses issues of data privacy, algorithmic transparency, human-computer interaction, social fairness, and accountability.

telegram · zaihuapd · Dec 3, 13:04

**「Background」** Humanoid robots are increasingly being designed with advanced interaction capabilities, including emotional companionship features. Concerns have arisen globally about users developing emotional dependence on such robots, prompting regulatory attention. China&\#x27;s Ministry of Industry and Information Technology \(MIIT\) is now proposing mandatory national standards to address these issues, including requirements for robots to clearly identify themselves, allow users to disable emotional modes, and protect biometric data.

<details><summary>References</summary>
<ul>
<li><a href="https://www.theguardian.com/technology/2026/dec/03/china-proposes-emotions-kill-switch-for-robot-companions">China proposes ‘ emotions kill switch’ for robot ... | The Guardian</a></li>
<li><a href="https://www.hindustantimes.com/trending/china-proposes-rules-to-prevent-people-from-getting-emotionally-attached-to-humanoid-robots-101796317563604.html">China proposes rules to prevent people from getting emotionally ...</a></li>

</ul>
</details>

**Tags**: `#AI ethics`, `#robotics`, `#regulation`, `#human-computer interaction`

---

<a id="item-tech-news-6"></a>
### [S3 Wormhole Launches Cost-Efficient AWS Data Transfer Method](https://www.daemonology.net/blog/2026-12-02-Launching-S3-Wormhole.html) ⭐️ 7.0/10

S3 Wormhole is a newly launched tool that enables cost-efficient data movement within AWS by leveraging the fact that S3-to-EC2 data transfers within the same region are free. This approach exploits AWS&\#x27;s pricing model to minimize data transfer costs, particularly avoiding cross-Availability Zone \(AZ\) charges that can be significant for large-scale operations. The tool is now available and is specifically relevant for users seeking to optimize cloud infrastructure expenses related to data movement.

hackernews · lewww · Dec 2, 21:15 · [Discussion](https://news.ycombinator.com/item?id=50736311)

**「Background」** Amazon Web Services \(AWS\) Simple Storage Service \(S3\) allows free data transfers from S3 to EC2 instances within the same region, while other types of data movement—such as cross-Availability Zone \(AZ\) or cross-region transfers—typically incur additional charges. Cost optimization strategies in cloud infrastructure often involve leveraging such pricing nuances to reduce expenses, especially for large-scale data operations. S3 Wormhole is a new technique that specifically exploits this free intra-region S3-to-EC2 transfer to minimize data movement costs within AWS.

**「Impact」** Cloud engineers and organizations managing large AWS deployments can use S3 Wormhole to reduce data transfer costs, especially when moving large volumes of data within a region. However, the tool&\#x27;s effectiveness depends on the specific data transfer patterns and may not address cross-AZ charges, which remain a significant cost factor for some workloads.

**「Community Discussion」** Commenters noted the cleverness of exploiting free S3-to-EC2 transfers and discussed the persistent challenge of cross-AZ charges, with some sharing experiences of high internal AWS networking costs. Others compared S3 Wormhole to alternative solutions like Warpstream, highlighting trade-offs in cost and latency depending on data size and storage class.

**Tags**: `#cloud-infrastructure`, `#aws`, `#data-transfer`, `#cost-optimization`

---

<a id="item-tech-news-7"></a>
### [Analysis: Open-Weight AI Models vs. Closed Alternatives](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

A recent analysis examines how open-weight AI models compare to closed-source alternatives, focusing on technical performance, practical utility, and strategic implications. The discussion highlights that while open models may lag behind the latest closed models by several months, they remain competitive for many real-world tasks and benefit from rapid innovation and community contributions. The article also notes that closed labs often incorporate open-source advancements, blurring the lines of innovation. The gap between open and closed models is nuanced, with practical deployment and cost considerations sometimes outweighing raw benchmark differences.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**「Background」** Open-weight large language models \(LLMs\) are AI models whose parameters are publicly available, allowing anyone to use, modify, or deploy them. The referenced analysis compares the progress of open-weight models to proprietary \(closed\) LLMs from 2024 to 2026, specifically measuring how quickly open models achieve benchmark scores previously set by closed models. This context is important for understanding the technical and strategic implications of open versus closed AI development.

**「Impact」** Developers and organizations can often rely on open-weight models for many production tasks, benefiting from lower costs and greater transparency, even if these models trail the latest closed offerings in some benchmarks. The mutual influence between open and closed research accelerates overall progress and reduces the practical disadvantage of using open models.

**「Community Discussion」** Commenters argue that the focus on benchmark races can obscure the practical adequacy of slightly older open models for most tasks. Several users report that open models are cost-effective and sufficient for their needs, while others note that closed labs frequently adopt innovations originating from open research.

<details><summary>References</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open - Weight ... | Sebastian Raschka , PhD</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#artificial-intelligence`, `#machine-learning`, `#industry-analysis`

---

<a id="item-tech-news-8"></a>
### [Rex Terminal Multiplexer Now Publicly Available](https://www.superlogical.com/updates/rex-available-to-everyone) ⭐️ 7.0/10

Rex, a new cross-platform terminal multiplexer with agent-based features, is now publicly available to all users. The release supports Mac, Linux \(server\), Windows \(client\), and iOS, with agent capabilities that allow automated window and pane management. Unlike many alternatives, Rex is not open source, which has prompted both excitement for its usability improvements and skepticism regarding its closed-source nature and security model.

hackernews · kylebarron · Dec 3, 17:20 · [Discussion](https://news.ycombinator.com/item?id=50749139)

**「Background」** A terminal multiplexer is a tool that allows users to manage multiple terminal sessions within a single window or remote login session, enabling features like split panes, persistent sessions, and remote connectivity. Popular open-source multiplexers include tmux and herdr, which are widely used by developers and system administrators for workflow efficiency. Rex enters this space as a new cross-platform alternative, offering agent-driven features and aiming to improve usability and connectivity, especially on mobile devices.

**「Impact」** Developers and system administrators now have access to a terminal multiplexer that offers advanced automation and connectivity features, especially for mobile and cross-platform workflows. However, users concerned about transparency and security may hesitate to adopt Rex due to its proprietary status.

**「Community Discussion」** Some users praise Rex&\#x27;s agent-driven automation and improved mobile connectivity, reporting positive experiences during the beta. Others express discomfort with its closed-source model, questioning the trustworthiness of a proprietary terminal tool and comparing it to open-source alternatives like herdr.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Terminal_multiplexer">Terminal multiplexer - Wikipedia</a></li>
<li><a href="https://www.youtube.com/watch?v=uwFfKsuYVDU">Rex Terminal : The Drop-In Replacement for tmux, Herdr... - YouTube</a></li>
<li><a href="https://www.linuxlinks.com/terminalmultiplexers/">14 Best Free and Open Source Linux Terminal Multiplexers</a></li>

</ul>
</details>

**Tags**: `#terminal`, `#developer-tools`, `#cross-platform`, `#community-discussion`

---

<a id="item-tech-news-9"></a>
### [Cloudflare Turnstile Launches in Mainland China with 10x Speed Boost](https://developers.cloudflare.com/changelog/post/2026-12-02-turnstile-in-china/) ⭐️ 7.0/10

Cloudflare has launched its Turnstile CAPTCHA service in mainland China, now processing verification requests and token validation through local endpoints rather than cross-border calls. The company claims this results in up to 10 times faster verification speeds. The service is included with Turnstile Enterprise Edition and does not require a separate Cloudflare China Network subscription. Users must select the China region when creating a component, and this setting cannot be changed afterward.

telegram · zaihuapd · Dec 3, 06:23

**「Background」** Cloudflare Turnstile is a CAPTCHA alternative designed to distinguish human users from bots, often used to protect web forms and authentication flows. Previously, Turnstile requests from users in mainland China were processed by endpoints outside the country, which could result in slower response times due to cross-border network latency. The new deployment processes verification requests and token checks within mainland China, aiming to improve speed and reliability for local users.

**「Impact」** Websites using Turnstile Enterprise Edition can now offer significantly faster CAPTCHA verification for users in mainland China, improving user experience and reducing latency. Developers targeting Chinese users should ensure they select the China region during component setup, as this choice is permanent.

<details><summary>References</summary>
<ul>
<li><a href="https://contactform7.com/turnstile-integration/">Cloudflare Turnstile integration | Contact Form 7</a></li>

</ul>
</details>

**Tags**: `#cloud services`, `#authentication`, `#web security`, `#China market`

---

<a id="item-tech-news-10"></a>
### [China&\#x27;s First AI Developer Conviction for Obscene Content Upheld](https://mp.weixin.qq.com/s/4Dc6s7GWG5n-ZUs_Sg4V8g) ⭐️ 7.0/10

On December 3, the Shanghai First Intermediate People&\#x27;s Court upheld the conviction of two developers of the AI companion chat app Alien Chat \(AC\) for producing and distributing obscene materials for profit. The defendants received sentences of four years and one and a half years, respectively. This is the first reported case in China where AI service providers have been criminally convicted for user-generated obscene content, with the appellate court modifying the charge to include both production and distribution, though the sentences remained unchanged.

telegram · zaihuapd · Dec 3, 10:33

**「Background」** In China, the legal framework around obscene content has traditionally targeted individuals and platforms directly distributing such material. However, the rapid rise of AI-powered chat applications has introduced new challenges, as these systems can generate explicit content in response to user prompts. Prior to this case, there was no established legal precedent in China for holding AI developers criminally liable for obscene content generated by their applications.

**「Impact」** This ruling establishes a legal precedent in China, signaling increased legal risk for AI and software developers regarding user-generated content. Developers of AI applications may now face criminal liability if their platforms are used to produce or disseminate illegal material, highlighting the need for stricter content moderation and compliance measures.

**Tags**: `#AI regulation`, `#legal precedent`, `#content moderation`, `#technology industry`

---

<a id="item-tech-news-11"></a>
### [DeepSeek Sets Three-Tier Risk Policy for Open-Sourcing AI Model Weights](https://fe-static.deepseek.com/chat/transparency/a683d4a380e91fbd5582f08ac33b1afc314e51b3d335c5bdf1827cf536498e18.pdf) ⭐️ 7.0/10

DeepSeek has released a policy summary establishing a three-level \(L1–L3\) risk management framework for open-sourcing AI model weights. All models intended for open-sourcing must undergo evaluation after disabling service-layer protections. L1 models may have their weights released publicly, while L2 and higher require approval from an ethics committee. For L3 models—those at or above the current state-of-the-art—an additional &\#x27;red line&\#x27; analysis is required to ensure sufficient safety margins, with documentation of the rationale.

telegram · zaihuapd · Dec 3, 14:18

**「Background」** DeepSeek is an AI company known for releasing advanced open-source models, such as DeepSeek-V3, which have achieved performance comparable to leading closed-source models. The increasing capability and accessibility of such models have raised concerns about potential misuse and systemic risks, prompting organizations to develop formal risk management policies. The newly released policy introduces a structured framework to assess and manage the risks associated with open-sourcing AI model weights, reflecting a broader industry trend toward responsible AI governance.

<details><summary>References</summary>
<ul>
<li><a href="https://fe-static.deepseek.com/chat/transparency/b1175a43248a48eecf814aea5f31a97ee12a229b3f11fc782d68e3d89424752e.pdf">DeepSeek AI</a></li>
<li><a href="https://huggingface.co/deepseek-ai/DeepSeek-V3-Base">deepseek - ai / DeepSeek -V 3 -Base · Hugging Face</a></li>
<li><a href="https://www.linkedin.com/pulse/deepseek-ye-shall-find-ai-model-thats-terrifying-wall-yobie-benjamin-o4wrc">DeepSeek and Ye Shall Find: The AI Model That&#x27;s Terrifying Wall...</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#model governance`, `#risk management`, `#open source`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Combining Tile Code and SIMT Library Calls in CUDA 13.5](https://developer.nvidia.com/blog/combine-tile-code-and-simt-library-calls-in-one-kernel-with-nvidia-cuda-tile/) ⭐️ 8.0/10

rss · NVIDIA CUDA Technical Blog · Dec 3, 18:00

**「Background」** NVIDIA CUDA Tile lets developers write GPU kernels using tiles—blocks of data processed collectively—rather than individual threads, with the compiler handling thread mapping and memory management. However, before CUDA 13.5, tile kernels could not directly invoke device functions from SIMT \(single instruction, multiple threads\) libraries; integrating such operations required splitting computation across multiple kernels and exchanging data via global memory, which added overhead and complexity.

**「Solution」** CUDA 13.5 introduces a preview feature enabling tile kernels to call SIMT library device functions directly, eliminating the need for intermediate global memory exchanges. This interoperability is achieved through a mechanism where libraries provide a &\#x27;tilelib&\#x27; file describing callable functions, their parameters, and implementation details. At compile time, the tile compiler \(tileiras\) queries the tilelib to select an implementation that matches the kernel&\#x27;s tile shapes, data types, and GPU target, then arranges data, allocates shared memory, and inserts synchronization as needed. The article demonstrates this with concrete Python and C++ examples, such as calling cuFFTDx for batched FFTs and combining cuTile Python with NVSHMEM for distributed 3D FFTs across multiple GPUs. Benchmarks show that fused kernels using Tile/SIMT interop match the performance and scaling of NVIDIA&\#x27;s dedicated multi-GPU FFT library \(cuFFTMp\). Another example fuses surface reconstruction and uncertainty estimation by combining cuTile Python, Warp, and MathDx in a single kernel, leveraging Tensor Cores for matrix multiplies and avoiding large intermediate writes to global memory. The new approach not only simplifies code but also improves performance by reducing memory traffic and enabling tighter integration of computation and communication. The feature is currently in preview, with APIs and integration points subject to change, and support for user-defined device functions planned for future releases.

**「Takeaway」** CUDA 13.5&\#x27;s Tile/SIMT interoperability allows developers to seamlessly combine tile-based and SIMT library code within a single kernel, reducing overhead and enabling more efficient, integrated GPU workflows. This preview feature streamlines complex applications and delivers performance on par with specialized multi-GPU libraries, though its APIs may evolve in future releases.

**Tags**: `#cuda`, `#gpu-programming`, `#tile-simt-interoperability`, `#performance-engineering`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Coinbase and Blockchain.com Lend Trump Media $450 Million Backed by Bitcoin](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 8.0/10

Coinbase and Blockchain.com, both major political donors, lent Trump Media $450 million backed by bitcoin to help repay nearly $900 million in debt, according to a securities filing. The loans were disclosed shortly after Coinbase received conditional approval for a national trust bank from the Trump administration.

rss · CNBC Finance · Dec 3, 16:13

**「Background」** Trump Media &amp; Technology Group, which owns Truth Social, previously raised about $2.4 billion from institutional investors in 2025 to fund a large bitcoin investment, taking on $1 billion in debt that investors could demand back before its maturity in 2028.

**Tags**: `#cryptocurrency`, `#political finance`, `#corporate lending`, `#regulation`, `#Trump Media`

---

<a id="item-finance-news-2"></a>
### [CFTC Proposes New Rules for Prediction Market Incentives and Marketing](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 7.0/10

The Commodity Futures Trading Commission \(CFTC\) has proposed new rules to regulate incentive programs and marketing practices on prediction markets, requiring CFTC review of incentives and banning misleading advertising. The proposal follows concerns about increased retail trader participation and potentially deceptive marketing by regulated exchanges.

rss · CNBC Finance · Dec 3, 19:08

**「Background」** The Commodity Futures Trading Commission \(CFTC\) oversees U.S. derivatives markets, including prediction markets, and has recently increased scrutiny of these platforms following concerns about misleading marketing and incentive programs.

**Tags**: `#regulation`, `#prediction markets`, `#CFTC`, `#retail trading`, `#policy`

---

<a id="item-finance-news-3"></a>
### [Gold Surges Nearly 3% as Bitcoin Drops on Quantum Encryption Warnings](https://www.cnbc.com/2026/12/03/gold-jumps-2percent-as-bitcoin-slides-on-latest-encryption-panic-.html) ⭐️ 7.0/10

Gold futures rose almost 3% to $3,784 an ounce on Thursday, while bitcoin fell 9% to its lowest level since February 2024, after major tech firms and the U.S. government warned about risks to current encryption from quantum computing.

rss · CNBC Finance · Dec 3, 18:15

**「Background」** Major tech companies including Microsoft, Anthropic, and Cloudflare recently urged organizations to adopt stronger encryption standards to address security risks from quantum computers, warning that advances in AI and quantum technology could threaten current cryptography used in digital assets and online transactions.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/03/tech-microsoft-anthropic-quantum-crypto-nsa-warning.html">Anthropic , Microsoft and others urge post- quantum encryption push</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/03/microsoft-google-apple-anthropic-open-ai-joint-statement-urge-to-switch-to-advanced-encryption">‘No longer a drill’: OpenAI, Anthropic and Microsoft ... | The Guardian</a></li>
<li><a href="https://nypost.com/2026/12/03/business/cloudflare-boss-sends-dire-warning-about-future-of-cybersecurity-as-ai-gets-more-powerful-do-not-ignore-this/">Cloudflare boss sends dire warning about future of cybersecurity as...</a></li>

</ul>
</details>

**Tags**: `#gold`, `#bitcoin`, `#encryption`, `#quantum computing`, `#market movement`

---