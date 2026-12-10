---
layout: default
title: "Horizon Summary: 2026-12-10 (EN)"
date: 2026-12-10
lang: en
---

> From 39 items, 22 important content pieces were selected

---

**Technology News**
1. [Meta Releases Universal Brain Model for Five Devices](#item-tech-news-1) ⭐️ 8.0/10
2. [Critical Unauthenticated Root RCE in Cisco Secure Email Gateway Exploited](#item-tech-news-2) ⭐️ 8.0/10
3. [US Draft Law Proposes Restrictions on Open Weights AI Models](#item-tech-news-3) ⭐️ 8.0/10
4. [.NET Framework Flaw Enables Unauthenticated Remote Code Execution](#item-tech-news-4) ⭐️ 8.0/10
5. [OpenAI Introduces textGrain Watermarking for AI Text Detection](#item-tech-news-5) ⭐️ 8.0/10
6. [iOS 27 Boots as App on Android via iDroid Project](#item-tech-news-6) ⭐️ 7.0/10
7. [FortiManager Auth Bypass Vulnerability Actively Exploited](#item-tech-news-7) ⭐️ 7.0/10
8. [Debate Over NSA Influence on Future Internet Cryptography Standards](#item-tech-news-8) ⭐️ 7.0/10
9. [Theta: Variational Autoencoder for Neural Network Weights](#item-tech-news-9) ⭐️ 7.0/10
10. [Lawsuit Alleges Dario Amodei Approved Torrenting 5M Books from LibGen](#item-tech-news-10) ⭐️ 7.0/10
11. [Datasette Plugin Enables Local LLMs Like Qwen for Offline Data Analysis](#item-tech-news-11) ⭐️ 7.0/10
12. [Google Ultra Subscription Opens Gemini 4 to Third-Party Coding Tools](#item-tech-news-12) ⭐️ 7.0/10
13. [OpenAI Adds Violence Intervention to ChatGPT](#item-tech-news-13) ⭐️ 7.0/10
14. [China Academy Benchmark: Claude, GPT Lead; MiniMax M4 Only Chinese Model in Top 10](#item-tech-news-14) ⭐️ 7.0/10

**Financial News**
1. [Federal Reserve Raises Interest Rates by 25 Basis Points to 4%-4.25%](#item-finance-news-1) ⭐️ 9.0/10
2. [Evergrande Real Estate Bankruptcy Reveals Over 1 Trillion Yuan in Debt](#item-finance-news-2) ⭐️ 9.0/10
3. [Top CEOs Attend White House Meeting on AI and Infrastructure Security](#item-finance-news-3) ⭐️ 8.0/10
4. [Apple Appeals €1.84 Billion EU Antitrust Fine](#item-finance-news-4) ⭐️ 8.0/10
5. [U.S. AI Models Overtake Chinese Rivals in Global Rankings and Cost](#item-finance-news-5) ⭐️ 7.0/10
6. [DoubleLine’s Gundlach Warns of Credit Deterioration After Fed Rate Hike](#item-finance-news-6) ⭐️ 7.0/10
7. [Smartphone Memory Chip Prices Fall for First Time in Nearly Two Years](#item-finance-news-7) ⭐️ 7.0/10
8. [Nvidia Reveals Internal Control Weakness and Cuts CEO Salary to $1](#item-finance-news-8) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Meta Releases Universal Brain Model for Five Devices](https://github.com/facebookresearch/universal-brain) ⭐️ 8.0/10

Meta has open-sourced a universal encoder model capable of processing neural data from five different brain devices. The model was trained on 113,000 hours of data and is intended to advance research in brain-computer interfaces \(BCIs\) and neural data analysis. The project is available on GitHub and aims to provide a standardized approach for interpreting signals across multiple hardware platforms. This release is targeted at researchers and developers working in neuroscience, AI, and BCI fields.

hackernews · wondersky · Dec 10, 02:39 · [Discussion](https://news.ycombinator.com/item?id=50832741)

**「Background」** The Universal Brain Model is a foundation model developed by Meta that is trained to process neural data from five different types of brain recording devices: EEG, MEG, intracranial EEG \(iEEG\), fMRI, and fNIRS. It uses a single encoder architecture to read data from all these devices, learning by masking parts of the recordings and predicting the hidden segments. This approach enables cross-device compatibility and leverages a large-scale dataset of 113,000 hours of human brain activity recordings.

**「Impact」** Researchers and developers can now use a single model to analyze data from multiple brain devices, potentially accelerating cross-device studies and reducing the need for device-specific models. This could lower barriers for new BCI research and facilitate more reproducible experiments.

**「Community Discussion」** Commenters emphasized that the model interprets brain activity signals, not actual thoughts, clarifying a common misconception. Some expressed concerns about privacy and ethical implications, while others questioned the practicality of using consumer versus medical-grade hardware for data collection.

<details><summary>References</summary>
<ul>
<li>facebook/universal-brain-base - Hugging Face</li>
<li>Universal Brain Model | Meta FAIR - atmeta.com</li>
<li>Universal Brain Model: a single foundation model for EEG ... - GitHub</li>

</ul>
</details>

**Tags**: `#brain-computer-interface`, `#machine-learning`, `#open-source`, `#neuroscience`, `#hardware`

---

<a id="item-tech-news-2"></a>
### [Critical Unauthenticated Root RCE in Cisco Secure Email Gateway Exploited](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW) ⭐️ 8.0/10

A critical unauthenticated remote code execution \(RCE\) vulnerability affecting Cisco Secure Email Gateway is currently under active exploitation. The flaw allows attackers to execute code as root without authentication, posing a severe risk to organizations using this product. Cisco has issued a security advisory, but the specific CVE identifier and affected versions are not detailed in the source. This vulnerability is particularly concerning due to the widespread enterprise deployment of Cisco&\#x27;s email security solutions.

hackernews · wondersky · Dec 10, 00:10 · [Discussion](https://news.ycombinator.com/item?id=50831338)

**「Background」** Cisco Secure Email Gateway is an enterprise email security appliance widely used to filter and protect organizational email traffic. The product has recently been affected by multiple critical vulnerabilities, including unauthenticated remote code execution \(RCE\) flaws that allow attackers to execute arbitrary commands as root on the underlying operating system. Cisco has confirmed that at least one such vulnerability \(CVE-2026-76461\) is being actively exploited in the wild, prompting urgent security advisories and inclusion in the CISA Known Exploited Vulnerabilities catalog.

**「Impact」** Organizations using Cisco Secure Email Gateway are at immediate risk of compromise, as attackers can gain full control of affected systems without authentication. Urgent patching or mitigation is required to prevent potential breaches and data loss.

**「Community Discussion」** Commenters note that this is the fourth root-level vulnerability in Cisco&\#x27;s email products within a year, raising concerns about the security of Cisco&\#x27;s software development practices. Some users also question how such vulnerabilities are discovered, speculating about the use of automated tools or AI in vulnerability research.

<details><summary>References</summary>
<ul>
<li><a href="https://www.securityweek.com/root-rce-zero-day-in-cisco-secure-email-gateway-under-active-exploitation/">Root RCE Zero-Day in Cisco Secure Email Gateway Under Active ...</a></li>
<li><a href="https://www.linkedin.com/posts/nielshoekman_cisco-secure-email-gateway-no-authentication-activity-7505990078511452160-WbE8">Cisco &quot; Secure &quot; Email Gateway , no authentication required.</a></li>

</ul>
</details>

**Tags**: `#security`, `#vulnerability`, `#enterprise software`, `#incident response`

---

<a id="item-tech-news-3"></a>
### [US Draft Law Proposes Restrictions on Open Weights AI Models](https://sarajacobs.house.gov/imo/media/doc/safe_ai_act.pdf) ⭐️ 8.0/10

A draft US law, the Safe AI Act, proposes to restrict the publication of open weights AI models by introducing strict liability for developers of &\#x27;frontier models&\#x27; for reasonably foreseeable injuries caused by their models, regardless of the developer&\#x27;s intent or care. The draft defines &\#x27;artificial intelligence&\#x27; broadly, potentially covering a wide range of software beyond what is typically considered AI. The law is not yet enacted and remains in draft form, so its final provisions and impact are uncertain.

hackernews · freakynit · Dec 10, 04:24 · [Discussion](https://news.ycombinator.com/item?id=50833479)

**「Background」** The draft SAFE AI Act proposes to give the National Institute of Standards and Technology \(NIST\) new authority to regulate the release of &\#x27;frontier&\#x27; AI model weights in the United States. Under the draft, NIST&\#x27;s Center for Artificial Intelligence Standards and Innovation could prevent developers from publishing model weights if the models do not meet specified safety requirements. This follows growing policy interest in establishing federal oversight and safety frameworks for advanced AI systems, particularly those whose weights, once released, cannot be revoked.

**「Impact」** If enacted as drafted, the law could significantly limit the development and distribution of open weights AI models in the US, potentially discouraging open source AI research and shifting innovation to other countries with less restrictive regulations.

**「Community Discussion」** Commenters express concern that the law&\#x27;s broad definitions and strict liability could have a chilling effect on open source AI in the US, with some arguing it would effectively eliminate open models domestically and advantage foreign competitors. Others debate whether such sweeping restrictions are justified or if they overreach by encompassing non-AI software.

<details><summary>References</summary>
<ul>
<li><a href="https://insidedefense.com/ai-news/draft-safe-ai-act-would-empower-nist-center-prevent-irreversible-release-model-weights">Draft SAFE AI Act would empower NIST center to prevent the ...</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#open source`, `#regulation`, `#software engineering`

---

<a id="item-tech-news-4"></a>
### [.NET Framework Flaw Enables Unauthenticated Remote Code Execution](https://radar.cloudflare.com/zero-wire/dotnet-framework-aspnet-iis-rce) ⭐️ 8.0/10

A critical vulnerability in the legacy .NET Framework allows unauthenticated attackers to execute arbitrary code on affected systems, specifically impacting ASP.NET applications running on IIS. The flaw does not affect .NET Core, .NET 5, or later versions, but many organizations still operate legacy deployments, increasing the risk. Security advisories and community reports indicate that active exploitation has begun, prompting urgent attention for administrators managing older Microsoft stacks.

hackernews · testemailfordg2 · Dec 9, 21:03 · [Discussion](https://news.ycombinator.com/item?id=50828804)

**「Background」** The vulnerability, tracked as CVE-2026-142748 and nicknamed NemesIIS, is a critical unauthenticated remote code execution flaw in ASP.NET applications running on the legacy .NET Framework and hosted via Microsoft IIS. This issue does not affect .NET Core or later versions, and was addressed in a security update released on December 8, 2026. The flaw is significant due to the continued use of older .NET Framework deployments in many organizations.

**「Impact」** Organizations running legacy ASP.NET/IIS applications on the .NET Framework are at immediate risk of remote code execution attacks, even if they do not actively use the framework in their main applications but have it enabled on default IIS sites. Urgent patching, migration, or additional protective measures such as web application firewalls are recommended to mitigate exposure.

**「Community Discussion」** Commenters report real-world exploitation, with some organizations already affected due to default IIS configurations enabling the .NET Framework. There is active discussion about the challenges of migrating legacy ASP.NET applications to .NET Core, especially for projects using Razor pages or WCF, and a growing sentiment that managed services or web application firewalls are becoming essential for security.

<details><summary>References</summary>
<ul>
<li><a href="https://support.microsoft.com/en-us/servicing/dotnetframework/microsoft-server/2022/2026/12/december-8-2026-5137287">December 8, 2026 -KB5137287 Cumulative Update for . NET ...</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-142748-nemesiis-faq-remote-code-execution-in-microsoft-iis-asp-net-framework">NemesIIS (CVE- 2026 -142748) FAQ: IIS and ASP. NET RCE | Tenable</a></li>
<li><a href="https://watchtowr.com/intelligence/nemesiis-microsoft-iis-remote-code-execution-cve-2026-142748/">NemesIIS (CVE- 2026 -142748): Exploited RCE in Microsoft IIS</a></li>

</ul>
</details>

**Tags**: `#security`, `#.net`, `#vulnerability`, `#software-engineering`

---

<a id="item-tech-news-5"></a>
### [OpenAI Introduces textGrain Watermarking for AI Text Detection](https://cdn.openai.com/pdf/5355b4b4-9738-4fb1-9027-5c1cbbc4200c/textgrain-entropy-calibrated-watermarking-for-language-model-text-dec-2026.pdf) ⭐️ 8.0/10

OpenAI, in collaboration with researchers from the University of Pennsylvania and Yale, has published a paper introducing textGrain, a new text watermarking technique for detecting AI-generated text. In tests, textGrain achieved approximately 90% detection accuracy on unedited GPT-5.4 outputs, and 47.26% accuracy after randomly deleting 20% of words—outperforming SynthID-Text and TextSeal. The technology is already deployed in some EU-region ChatGPT and Codex outputs, with API customers able to opt in on supported models. These results are based on empirical evaluation reported in the paper.

telegram · zaihuapd · Dec 10, 06:30

**「Background」** Watermarking techniques for AI-generated text are designed to embed invisible signals into model outputs, enabling later detection of machine authorship. OpenAI began deploying its textGrain watermarking system in October 2026, primarily to comply with the EU AI Act&\#x27;s transparency requirements. The textGrain method works by subtly altering token probabilities to encode a mathematical signature, marking the first large-scale use of such provenance technology in commercial language models.

**「Impact」** Organizations and developers using ChatGPT or Codex in the EU can now benefit from improved detection of AI-generated text, potentially aiding compliance and transparency. API users have the option to enable this watermarking on supported models, but effectiveness may decrease if the text is heavily edited.

<details><summary>References</summary>
<ul>
<li><a href="https://proofreaderpro.ai/blog/ai-watermarking-explained-openai-google-claude">OpenAI Watermark , SynthID and Claude: Text ... | ProofreaderPro</a></li>
<li><a href="https://factlen.com/news/openai-deploys-textgrain-watermarking-to-comply-with-eu-ai-act-transparency-rule-35612-3fad6dd4">OpenAI Deploys &#x27; textGrain &#x27; Watermarking to Comply With EU AI</a></li>
<li><a href="https://www.alphaxiv.org/abs/2610.textgrain-entropy-calibrated-watermarking">textGrain : Entropy-Calibrated Watermarking for Language... | alphaXiv</a></li>

</ul>
</details>

**Tags**: `#AI-generated text`, `#watermarking`, `#OpenAI`, `#text detection`

---

<a id="item-tech-news-6"></a>
### [iOS 27 Boots as App on Android via iDroid Project](https://github.com/tiann/iDroid) ⭐️ 7.0/10

A new open-source project, iDroid, enables iOS 27 to boot and run as an application on Android devices. While the implementation is currently buggy—lacking functional swipe gestures, camera, and Wi-Fi—it demonstrates a significant technical achievement in cross-platform OS emulation. The project is available on GitHub, but is not yet suitable for daily use due to these limitations.

hackernews · jeswin · Dec 10, 04:39 · [Discussion](https://news.ycombinator.com/item?id=50833569)

**「Background」** iDroid is an open-source project that enables the user space of unmodified iOS firmware to run on Android devices as a standard app. It achieves this by running iOS natively on the device&\#x27;s arm64 CPU, without requiring root access, and can boot up to the iOS Home Screen. The project uses a customized QEMU virtual machine to emulate the iOS environment within Android, allowing launchd, system daemons, and the SpringBoard interface to operate inside the app.

**「Impact」** Developers and OS enthusiasts can experiment with running iOS 27 on Android hardware, but should expect limited functionality and stability at this stage. Users interested in practical use should wait for further development.

**「Community Discussion」** Commenters praised the technical accomplishment but noted major usability issues, especially with gesture controls and hardware support. Some compared iDroid to previous XNU-based cross-platform projects, highlighting ongoing interest in OS emulation and reverse engineering.

<details><summary>References</summary>
<ul>
<li><a href="https://idroid.run/">iDroid — Open an app. You&#x27;re in iOS.</a></li>
<li><a href="https://github.com/tiann/iDroid">GitHub - tiann/iDroid</a></li>
<li><a href="https://www.promptzone.com/aarav_nasrallah/idroid-run-ios-27-as-an-app-on-android-292m">iDroid: Run iOS 27 as an App on Android - PromptZone</a></li>

</ul>
</details>

**Tags**: `#operating-systems`, `#reverse-engineering`, `#mobile`, `#emulation`

---

<a id="item-tech-news-7"></a>
### [FortiManager Auth Bypass Vulnerability Actively Exploited](https://www.fortiguard.com/psirt/FG-IR-26-290) ⭐️ 7.0/10

Fortinet has confirmed that a critical authentication bypass vulnerability \(CVSS 9.6\) in FortiManager is being actively exploited in the wild. This vulnerability allows attackers to bypass authentication controls, posing significant risks to organizations using affected FortiManager systems. The company has issued a security advisory, but technical details and mitigation steps are not included in the supplied content. The exploitation in the wild and high CVSS score indicate an urgent need for affected users to review their exposure.

hackernews · wondersky · Dec 10, 01:10 · [Discussion](https://news.ycombinator.com/item?id=50831882)

**「Background」** FortiManager is a centralized management platform for Fortinet security devices. The reported vulnerability is an authentication bypass in the fgfmd daemon, which allows attackers to access the system without proper credentials. This flaw has been actively exploited and is rated as critical, with a CVSS score of 9.6 or higher, prompting urgent mitigation recommendations.

**「Impact」** Organizations using FortiManager are at immediate risk of unauthorized access if their systems are exposed, especially if not properly segregated from general network access. Security teams should prioritize reviewing their FortiManager deployments and apply any available patches or mitigations as soon as possible.

**「Community Discussion」** Some commenters argue that the real-world risk may be overstated if FortiManager is properly isolated behind bastion hosts, as recommended by cybersecurity standards. Others share negative experiences with Fortinet software quality, while one user reports stable performance in basic deployments and seeks advice for larger-scale use.

<details><summary>References</summary>
<ul>
<li><a href="https://provintell.com/2024/10/30/severe-authentication-bypass-vulnerability-in-fortinet-fortimanager-allows-remote-code-execution/">Severe Authentication Bypass Vulnerability in Fortinet ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#vulnerability`, `#networking`, `#industry`

---

<a id="item-tech-news-8"></a>
### [Debate Over NSA Influence on Future Internet Cryptography Standards](https://soghoian.net/blog/internet-needs-new-locks/) ⭐️ 7.0/10

A widely discussed analysis argues that as the internet transitions to new cryptographic standards, the National Security Agency \(NSA\) should not be the primary authority selecting these &\#x27;new locks.&\#x27; The article highlights historical concerns about NSA&\#x27;s influence on standards like DES and raises questions about trust, transparency, and the risk of hidden vulnerabilities. Community discussion references technical specifics such as the secp256k1 curve used in Bitcoin, the history of S-boxes in DES, and the need for independent cryptographic review. The analysis does not announce a new standard or technical breakthrough, but calls for greater scrutiny and independence in the standardization process.

hackernews · charlieok · Dec 9, 18:16 · [Discussion](https://news.ycombinator.com/item?id=50826306)

**「NSA&\#x27;s Role in Cryptographic Standards」** The National Security Agency \(NSA\) has historically played a significant role in shaping cryptographic standards, both through direct involvement in algorithm design and by influencing industry-wide security requirements. While the NSA&\#x27;s contributions have sometimes improved security, such as enhancing resistance to certain attacks, there have also been concerns about potential backdoors or weakened standards. This dual influence has led to ongoing debate within the cryptographic community about the appropriate level of government involvement in setting internet security protocols.

**「Community Discussion」** Commenters debate the extent of NSA&\#x27;s past influence, with some noting that certain NSA-designed components \(like DES S-boxes\) improved security, while others remain wary of potential sabotage. There is also discussion about the practical security of widely used algorithms such as secp256k1, and whether companies should trust NSA recommendations or seek independent cryptographic advice.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cybersecurity-insiders.com/the-secret-history-of-cryptographic-evolution-nsa-influence-algorithm-transitions-and-the-road-to-post-quantum-security/">The Secret History of Cryptographic Evolution: NSA Influence ...</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#security`, `#internet infrastructure`, `#policy`

---

<a id="item-tech-news-9"></a>
### [Theta: Variational Autoencoder for Neural Network Weights](https://weightspacelabs.ai/theta/) ⭐️ 7.0/10

Theta is a new model that applies a variational autoencoder \(VAE\) directly to the weights of neural networks, rather than to data or features, aiming to model the distribution of neural network parameters. This approach is presented as a foundation model, though some community members question this classification, noting that &\#x27;foundation model&\#x27; typically refers to large language models trained on extensive data corpora. The technique is notable for its potential applications in model compression, transfer, and possibly automating aspects of neural network training, but its scalability to large models remains unproven. The model and its API are available for experimentation, but technical skepticism persists regarding its practical impact and generalizability.

hackernews · goatley · Dec 9, 14:59 · [Discussion](https://news.ycombinator.com/item?id=50823377)

**「Background」** Traditional foundation models in machine learning are typically trained on large datasets of text, images, or code to learn general representations. Theta departs from this approach by using a variational autoencoder trained directly on the weights of neural networks themselves. According to the project&\#x27;s documentation, Theta was trained on 50,000 open-weight models curated from over 3.2 million models available on Hugging Face, with released checkpoints at 200M, 1B, and 3B parameters.

**「Impact」** Developers and researchers interested in model compression or neural architecture search may experiment with Theta to generate or analyze neural network weights, but should be cautious about its effectiveness on large-scale models, as current evidence is limited to smaller architectures.

**「Community Discussion」** Commenters debate whether Theta should be called a &\#x27;foundation model,&\#x27; with some arguing that its use of a VAE on weights does not fit the standard definition. Others express skepticism about its scalability, noting that similar techniques have not shown significant benefits on models larger than a few billion parameters.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/weightspacelabs/theta/tree/main">GitHub - weightspacelabs/theta: Theta - a foundation model of ...</a></li>
<li><a href="https://weightspacelabs.ai/theta/">Introducing Theta - weightspacelabs.ai</a></li>
<li><a href="https://weightspaceprogramming.tech/research/theta/">Theta: A Foundation Model of Neural Networks</a></li>

</ul>
</details>

**Tags**: `#machine learning`, `#foundation models`, `#model compression`, `#neural networks`

---

<a id="item-tech-news-10"></a>
### [Lawsuit Alleges Dario Amodei Approved Torrenting 5M Books from LibGen](https://twitter.com/i/trending/2130681329087906197) ⭐️ 7.0/10

Recent lawsuit filings allege that Dario Amodei, a prominent AI researcher, approved the downloading of 5 million books from the shadow library LibGen for AI research purposes. The filings claim this occurred while Amodei was at OpenAI, not Anthropic, and raise significant legal and ethical questions regarding the use of copyrighted material for training AI models. The case highlights ongoing debates about copyright, data sourcing, and responsibility in the AI industry.

hackernews · bigwheels · Dec 9, 18:43 · [Discussion](https://news.ycombinator.com/item?id=50826766)

**「Background」** LibGen \(Library Genesis\) is a well-known online repository that provides free access to millions of copyrighted books, often without authorization from rights holders. The lawsuit filings reference Dario Amodei, currently CEO of Anthropic and formerly a researcher at OpenAI, allegedly approving the downloading of books from LibGen for AI research purposes. According to recent reports, Amodei admitted to approving the use of LibGen via torrenting, though the specific claim of 5 million books comes from earlier allegations rather than his direct admission.

**「Impact」** If the allegations are substantiated, organizations and individuals involved in AI research may face increased legal scrutiny and potential liability for sourcing copyrighted data without permission. This could prompt stricter internal compliance measures and influence future data acquisition practices in the AI field.

**「Community Discussion」** Commenters debated the accuracy of attributing the incident to Amodei&\#x27;s current role at Anthropic, noting the events allegedly occurred during his tenure at OpenAI. Others questioned the legitimacy of copyright in the digital age and speculated about the legal consequences for individuals involved in large-scale data acquisition.

<details><summary>References</summary>
<ul>
<li>Anthropic CEO Admitted He Approved LibGen Torrenting, Music Publishers Say * TorrentFreak</li>
<li>Anthropic Music Publishers Lawsuit: Amodei Admitted Approving LibGen Torrenting</li>
<li>Amodei LibGen Torrenting Admission: Claimed vs Verified | explainx.ai Blog</li>

</ul>
</details>

**Tags**: `#AI ethics`, `#copyright`, `#legal`, `#data sourcing`, `#industry news`

---

<a id="item-tech-news-11"></a>
### [Datasette Plugin Enables Local LLMs Like Qwen for Offline Data Analysis](https://simonwillison.net/2026/Dec/9/running-local-llms/) ⭐️ 7.0/10

A new plugin, datasette-llama-server, allows Datasette users to run local large language models \(LLMs\) such as Qwen 3.5 4B and Qwen 4 35B-A3B for data analysis and custom app development. The plugin uses a llama-server subprocess \(from llama.cpp\) to serve models locally, which can then be accessed via Datasette Agent. This setup enables fully offline operation after the models are installed, supporting privacy and use in environments without internet access. The demonstration includes building dashboards and answering data questions within Datasette using these local models.

rss · Simon Willison · Dec 9, 23:56

**「Background」** Datasette is an open source tool for exploring and publishing data, and has recently gained support for integrating local large language models \(LLMs\) through plugins. The datasette-llm plugin, for example, allows Datasette to connect to local LLM endpoints compatible with the OpenAI API, such as those provided by llama.cpp, LM Studio, or Ollama. Llama.cpp is a project enabling efficient LLM inference on local hardware, and models like Qwen can be run using this infrastructure for offline AI-powered data analysis.

**「Impact」** Developers and analysts using Datasette can now leverage advanced LLM capabilities without relying on cloud services, improving privacy and enabling AI-powered data exploration in restricted or offline environments. Users must ensure they have sufficient local resources to run larger models, such as the 58.8 GB Qwen 4 35B-A3B.

<details><summary>References</summary>
<ul>
<li><a href="https://imasters.com/inteligencia-artificial/datasette-gains-support-for-local-models-via-datasette-llm-0-1a11-plugin">Datasette -llm 0.1a11: Local LLMs via OpenAI API | iMasters</a></li>
<li><a href="https://github.com/ggml-org/llama.cpp">GitHub - ggml-org/ llama .cpp: LLM inference in C/C++ · GitHub</a></li>

</ul>
</details>

**Tags**: `#local-llms`, `#datasette`, `#open-source`, `#ai-integration`, `#data-analysis`

---

<a id="item-tech-news-12"></a>
### [Google Ultra Subscription Opens Gemini 4 to Third-Party Coding Tools](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents) ⭐️ 7.0/10

Google DeepMind has launched a 30-day pilot allowing Ultra subscription users to access Gemini 4 models directly within select third-party coding agents, such as Amp, Vercel&\#x27;s fx, Hermes Agent, omp, OpenClaw, OpenCode, and Pi. Each third-party tool receives its own independent monthly quota, separate from existing quotas for Antigravity, Gemini apps, and AI Studio. The pilot runs until January 9, 2027, and supports Gemini 4 Neon, Carbon, Hydrogen, and Gemini 3.5 Flash-Lite models. Access is limited to individual Gmail accounts; AI Pro, Plus, Workspace, and enterprise accounts are not eligible.

telegram · zaihuapd · Dec 10, 04:36

**「Background」** Google AI Ultra is a paid subscription plan that provides access to advanced Gemini models, typically for use within Google&\#x27;s own applications and AI Studio. Previously, usage quotas for these models were shared across Google&\#x27;s official tools, limiting flexibility for developers who wanted to experiment with third-party coding agents. The new pilot allows Ultra subscribers to use Gemini 4 models in select external coding tools, with a separate monthly quota for these integrations.

**「Impact」** Developers using supported third-party coding tools can now experiment with advanced Gemini 4 models without affecting their quotas for other Google AI services, potentially enabling more flexible and extensive testing workflows during the pilot period.

<details><summary>References</summary>
<ul>
<li><a href="https://aistudio.google.com/docs/google-ai-plan-in-other-apps">Use your Google AI Ultra plan in eligible coding agents ...</a></li>
<li><a href="https://shattered.io/google-ai-ultra-gemini-4-seven-third-party-coding-agents-dec-10/">Gemini 4 Coding Agents: AI Ultra Opens to 7 Tools - shattered.io</a></li>

</ul>
</details>

**Tags**: `#AI models`, `#developer tools`, `#Google`, `#third-party integration`

---

<a id="item-tech-news-13"></a>
### [OpenAI Adds Violence Intervention to ChatGPT](https://openai.com/index/violence-interventions-in-chatgpt) ⭐️ 7.0/10

OpenAI has introduced new violence intervention features to ChatGPT. When users persistently engage in violent topics, the system will issue warnings, may terminate the conversation, and can temporarily suspend accounts for repeated concerning behavior across conversations. OpenAI clarified that discussing news-related violence will not trigger these interventions; the measures target sustained and worrisome violent interest. In pilot testing, accounts with these protections enabled sent 43% fewer potentially harmful messages.

telegram · zaihuapd · Dec 10, 05:13

**「Background」** OpenAI has faced scrutiny over ChatGPT&\#x27;s potential to facilitate harmful or violent content, especially following incidents where users engaged the model in extended discussions about violence. In response, OpenAI has partnered with Moonshot to implement earlier interventions, such as in-chat warnings and temporary account pauses, aiming to reduce the risk of violence-related harm on the platform.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/violence-interventions-in-chatgpt/">OpenAI and Moonshot partner to introduce earlier interventions to...</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/08/chatgpt-canada-school-shooting">ChatGPT exchanged nearly 29,000 messages with... | The Guardian</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#moderation`, `#ChatGPT`, `#OpenAI`, `#policy`

---

<a id="item-tech-news-14"></a>
### [China Academy Benchmark: Claude, GPT Lead; MiniMax M4 Only Chinese Model in Top 10](https://finance.sina.com.cn/tob/2026-12-10/doc-inkcrnar8892524.shtml) ⭐️ 7.0/10

The China Academy of Information and Communications Technology \(CAICT\) released its December 2026 &quot;Fangsheng&quot; large model benchmark results, ranking Anthropic&\#x27;s Claude Fable 5.2 first with a score of 70.95, followed by OpenAI&\#x27;s GPT-6.2 Astra and Google&\#x27;s Gemini 4 Carbon. MiniMax M4, scoring 61.5, was the only Chinese-developed model in the top ten. The evaluation covered over 30 domestic and international models or agents with 132 assessments. CAICT noted that models still face significant limitations, with complex scientific reasoning accuracy at 54.8% and frontier-level reasoning at just 3%.

telegram · zaihuapd · Dec 10, 07:45

**「Background」** The China Academy of Information and Communications Technology \(CAICT\) has been conducting the &quot;Fangsheng&quot; large model benchmark tests since 2024, with ongoing updates to its evaluation system. The Fangsheng benchmark assesses both domestic and international large language models on tasks such as reasoning, generation, and dynamic interaction, using real-world engineering scenarios and a graded difficulty system to ensure comprehensive and realistic evaluation. The latest results reflect CAICT&\#x27;s continued efforts to provide an authoritative comparison of model capabilities across a broad set of criteria.

**「Impact」** Chinese AI developers may face increased pressure to close the performance gap with leading international models, as only one domestic model made the top ten in CAICT&\#x27;s benchmark. Organizations relying on Chinese models for advanced reasoning tasks may need to account for current capability limitations.

<details><summary>References</summary>
<ul>
<li><a href="https://www.sohu.com/a/1086707528_121124361">中国信通院发布“方升-Code”V2.0基准测试体系及最新基准测试结果（2026...</a></li>
<li><a href="https://business.cctv.com/2026/05/07/ARTIZR1vq1smgzGPg5rjH2Ik260506.shtml">中国信通院“方升-全模态”大模型基准测试最新结果发布_产业+_央视网 (c...</a></li>

</ul>
</details>

**Tags**: `#AI benchmarks`, `#large language models`, `#China`, `#model evaluation`, `#industry ranking`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Federal Reserve Raises Interest Rates by 25 Basis Points to 4%-4.25%](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm?v=2) ⭐️ 9.0/10

The Federal Reserve unanimously raised its benchmark interest rate by 0.25 percentage points to a range of 4% to 4.25%, citing persistent high inflation as the reason for the increase.

telegram · zaihuapd · Dec 10, 00:21

**「Background」** The Federal Reserve sets the federal funds rate, which influences borrowing costs across the U.S. economy, and last raised rates in response to persistent inflation above its 2% target.

<details><summary>References</summary>
<ul>
<li><a href="https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a1.htm">Federal Reserve Board - Implementation Note issued December 9 ...</a></li>

</ul>
</details>

**Tags**: `#Federal Reserve`, `#interest rates`, `#monetary policy`, `#inflation`

---

<a id="item-finance-news-2"></a>
### [Evergrande Real Estate Bankruptcy Reveals Over 1 Trillion Yuan in Debt](https://www.caixin.com/2026-12-09/102513743.html) ⭐️ 9.0/10

Evergrande Real Estate&\#x27;s bankruptcy proceedings revealed a total debt of about 1.06 trillion yuan, with available cash covering only about 0.036% of creditor claims according to the court-appointed administrator.

telegram · zaihuapd · Dec 10, 07:00

**「Background」** Evergrande was once one of China&\#x27;s largest real estate developers, but collapsed under more than $300 billion of debt in 2021, shaking confidence in the country&\#x27;s property sector and broader economy.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/01/20/world/asia/china-ocean-flower-island-real-estate.html">The Chinese Island Where Dreams of Real Estate Glory Never Die</a></li>

</ul>
</details>

**Tags**: `#bankruptcy`, `#real estate`, `#China`, `#systemic risk`, `#debt`

---

<a id="item-finance-news-3"></a>
### [Top CEOs Attend White House Meeting on AI and Infrastructure Security](https://www.cnbc.com/2026/12/09/white-house-ai-security-meeting.html) ⭐️ 8.0/10

JPMorgan Chase CEO Jamie Dimon, Goldman Sachs CEO David Solomon, and other major industry leaders attended a White House roundtable to discuss risks from artificial intelligence to critical infrastructure, with no immediate policy changes announced. The meeting signals growing government and industry concern over AI-related cybersecurity threats and the potential for future regulatory or investment shifts.

rss · CNBC Finance · Dec 9, 14:35

**「Background」** U.S. officials and industry leaders have recently raised concerns that advances in artificial intelligence could increase cybersecurity risks for critical infrastructure such as banking, utilities, and logistics, prompting calls for stronger protections and updated encryption standards.

**Tags**: `#AI`, `#cybersecurity`, `#policy`, `#banking`, `#infrastructure`

---

<a id="item-finance-news-4"></a>
### [Apple Appeals €1.84 Billion EU Antitrust Fine](https://www.wsj.com/tech/apple-challenges-eus-2-billion-antitrust-fine-7fb20883?st=Yjzs9h&amp;amp;reflink=desktopwebshare_permalink) ⭐️ 8.0/10

Apple has appealed a €1.84 billion antitrust fine imposed by the European Union, challenging the evidence and process behind the penalty related to its App Store practices.

telegram · zaihuapd · Dec 9, 15:21

**「Background」** The European Commission fined Apple €1.84 billion in early 2024 for allegedly favoring its own music streaming service over competitors on the App Store, following a complaint from Spotify and a multi-year investigation.

<details><summary>References</summary>
<ul>
<li><a href="https://wjla.com/news/nation-world/apple-faces-2-billion-eu-european-union-antitrust-fine-over-music-streaming-obstruction-blocs-competition-laws-antitrust-enforcer">Apple faces $2 billion EU antitrust fine over music streaming ...</a></li>
<li><a href="https://www.theverge.com/2024/3/4/24005938/european-commission-antitrust-apple-investigation-anti-steering-rules-app-developers">Apple hit with a nearly $2 billion fine following Spotify... | The Verge</a></li>
<li><a href="https://www.tradingview.com/news/tradingview:bbc7a7c48094b:0-apple-hit-with-2b-eu-antitrust-fine/">Apple Hit with $2B EU Antitrust Fine — TradingView News</a></li>

</ul>
</details>

**Tags**: `#antitrust`, `#Apple`, `#EU regulation`, `#legal action`, `#technology sector`

---

<a id="item-finance-news-5"></a>
### [U.S. AI Models Overtake Chinese Rivals in Global Rankings and Cost](https://www.cnbc.com/2026/12/10/china-us-ai-race-costs.html) ⭐️ 7.0/10

U.S. artificial intelligence models now dominate global performance rankings, with none of the top 10 spots held by Chinese models as of December 2026, according to Artificial Analysis. OpenAI&\#x27;s GPT-6 models are now cheaper per task than leading Chinese competitors, reversing previous cost advantages.

rss · CNBC Finance · Dec 10, 07:24

**「Background」** Previously, some Chinese AI models had ranked among the top global performers, but recent U.S. export controls on advanced chips and rapid improvements by American companies have shifted the competitive landscape in favor of U.S. AI providers.

**Tags**: `#AI`, `#China`, `#US`, `#technology competition`, `#policy`

---

<a id="item-finance-news-6"></a>
### [DoubleLine’s Gundlach Warns of Credit Deterioration After Fed Rate Hike](https://www.cnbc.com/2026/12/09/gundlach-credit-deterioration-fed-rate-hike.html) ⭐️ 7.0/10

Jeffrey Gundlach, CEO of DoubleLine, warned of worsening credit conditions and refinancing risks after the Federal Reserve raised its benchmark interest rate by 0.25 percentage points at its final 2026 meeting and signaled two more hikes in 2027. Gundlach cited a widening spread on bank loans as evidence of increasing credit stress.

rss · CNBC Finance · Dec 9, 22:31

**「Background」** The Federal Reserve raised its benchmark interest rate by a quarter percentage point for the second time in 2026 and signaled plans for two more hikes next year, prompting concerns about rising borrowing costs and stress in credit markets.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/09/gundlach-credit-deterioration-fed-rate-hike.html">Gundlach warns of credit deterioration after Fed hike - CNBC</a></li>
<li><a href="https://finance.biggo.com/news/ae1e6eac-4286-4e08-adff-0ee0bfdde773">Gundlach Warns of Worsening Credit as Bank Loan Spreads Blow ...</a></li>
<li><a href="https://tradersunion.com/news/business-wealth/show/4638285-doubleline-credit-deterioration-fed-rate-hike/">DoubleLine warns of credit deterioration after Fed rate hike</a></li>

</ul>
</details>

**Tags**: `#Federal Reserve`, `#interest rates`, `#credit markets`, `#investment strategy`, `#economic outlook`

---

<a id="item-finance-news-7"></a>
### [Smartphone Memory Chip Prices Fall for First Time in Nearly Two Years](https://www.bloomberg.com/news/articles/2026-12-08/cracks-emerge-in-memory-supercycle-after-threats-to-ai-demand) ⭐️ 7.0/10

Contract prices for smartphone NAND memory chips fell in November for the first time in nearly two years, according to Bloomberg, raising concerns about the sustainability of the AI-driven memory chip market boom.

telegram · zaihuapd · Dec 9, 13:37

**「Background」** Over the past two years, strong demand from artificial intelligence \(AI\) data centers drove up prices for memory chips like NAND flash, leading to a surge in investment and stock prices for major memory manufacturers.

**「Impact」** Major memory chip makers such as Samsung, SK Hynix, and Micron have seen a combined market value loss of nearly $960 billion since October as a result of these price declines.

<details><summary>References</summary>
<ul>
<li><a href="https://octopart.com/pulse/p/how-ai-broke-memory-market">How AI Broke the Memory Market: Inside the 2024–2026 DRAM ...</a></li>

</ul>
</details>

**Tags**: `#semiconductors`, `#memory chips`, `#AI`, `#market trends`, `#earnings`

---

<a id="item-finance-news-8"></a>
### [Nvidia Reveals Internal Control Weakness and Cuts CEO Salary to $1](https://www.reuters.com/technology/nvidia-ceo-huangs-salary-cut-1-year-2026-12-09/) ⭐️ 7.0/10

Nvidia disclosed a major weakness in its financial reporting controls in a delayed quarterly filing and reduced CEO Jensen Huang&\#x27;s base salary to $1 per year through fiscal 2028, with no additional cash or equity compensation, according to company filings.

telegram · zaihuapd · Dec 10, 01:05

**「Background」** Nvidia filed its quarterly financial report late after internal investigations and board-level issues involving CEO Jensen Huang, who had resigned and then returned to his role in November 2026.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.yahoo.com/technology/article/nvidia-files-delayed-10-q-revealing-multiple-securities-lawsuits-related-to-megaspeed-jensen-huangs-salary-falls-to-1-221136843.html">Nvidia files delayed 10 - Q revealing &#x27;multiple securities lawsuits&#x27; rel...</a></li>
<li><a href="https://www.cnbc.com/2026/12/09/nvidia-files-delayed-10-q-after-jensen-huang-return.html">Nvidia files delayed 10 - Q after Jensen Huang return</a></li>

</ul>
</details>

**Tags**: `#corporate governance`, `#earnings disclosure`, `#executive compensation`, `#technology sector`

---