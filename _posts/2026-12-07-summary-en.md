---
layout: default
title: "Horizon Summary: 2026-12-07 (EN)"
date: 2026-12-07
lang: en
---

> From 25 items, 10 important content pieces were selected

---

**Technology News**
1. [Anthropic and OpenAI Accelerate Post-Quantum Crypto Migration](#item-tech-news-1) ⭐️ 9.0/10
2. [DeepMind Open-Sources Formal Papers for Large-Scale Formal Verification](#item-tech-news-2) ⭐️ 9.0/10
3. [Tencent Hy4 and HyProver Solve 65 Open Math Problems](#item-tech-news-3) ⭐️ 8.0/10
4. [Tianwen-2 Successfully Samples Asteroid 2016HO3](#item-tech-news-4) ⭐️ 8.0/10
5. [Elliptic Curve Cryptography Attack Demonstration Platform Launched](#item-tech-news-5) ⭐️ 7.0/10
6. [Common UI Pitfalls in LLM-Generated Interfaces Analyzed](#item-tech-news-6) ⭐️ 7.0/10
7. [China to Inspect Registered AI Large Model Services in 2026](#item-tech-news-7) ⭐️ 7.0/10
8. [MiniMax M4 Model Released with Hardware-Efficient Innovations](#item-tech-news-8) ⭐️ 7.0/10
9. [South Korea Funds Free Generative AI Subscriptions for University Students](#item-tech-news-9) ⭐️ 7.0/10

**Financial News**
1. [Mercedes-Benz Reaches Deal to Keep All German Factories Open](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Anthropic and OpenAI Accelerate Post-Quantum Crypto Migration](https://www.anthropic.com/news/joint-statement-cryptography) ⭐️ 9.0/10

Anthropic and OpenAI jointly announced that their researchers independently discovered mathematical weaknesses in some of the cryptography protecting the internet. While these vulnerabilities do not affect NIST post-quantum standards and are not considered an imminent public threat, both companies have reported the findings to the US government. As a result, they are accelerating their migration to post-quantum cryptography, aiming to complete the transition for their systems by the first half of 2027, with critical systems migrating even sooner. The specific methods and timeline of the discovery are not being disclosed.

telegram · zaihuapd · Dec 6, 01:12

**「Background」** Internet encryption relies on mathematical algorithms to secure data, with many current standards not yet resistant to attacks from quantum computers. Post-quantum cryptography refers to new cryptographic methods designed to withstand such quantum attacks. The recent joint statement from Anthropic and OpenAI follows growing concerns about the potential for advanced AI models to uncover vulnerabilities in existing cryptographic systems, prompting organizations to accelerate their adoption of post-quantum standards.

**「Impact」** Organizations relying on current internet cryptography may need to reassess their security posture and consider expediting their own adoption of post-quantum cryptographic standards, as leading AI companies are moving up their migration timelines in response to newly identified weaknesses.

<details><summary>References</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/">OpenAI and Anthropic say newfound cryptography ... | TechCrunch</a></li>
<li><a href="https://www.axios.com/2026/12/05/openai-anthropic-odni-ai-encryption-fears">Trump admin, OpenAI , Anthropic issue statements to quell...</a></li>
<li><a href="https://www.theguardian.com/us-news/2026/dec/05/anthropic-openai-encryption-safeguards">Anthropic and OpenAI say they are speeding up... | The Guardian</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#post-quantum`, `#security`, `#AI industry`, `#internet infrastructure`

---

<a id="item-tech-news-2"></a>
### [DeepMind Open-Sources Formal Papers for Large-Scale Formal Verification](https://github.com/google-deepmind/formal-papers) ⭐️ 9.0/10

Google DeepMind has open-sourced the Formal Papers project on GitHub, providing Lean 4-formalized versions of nearly 28,000 mathematical and computer science papers across 43 repositories. The project uses the Lean 4 proof assistant to formally verify the results, and has flagged 1,109 papers as having potentially invalidated key conclusions, suggesting possible errors or deviations from the original statements. This resource is now publicly available for researchers and developers interested in formal verification and research integrity.

telegram · zaihuapd · Dec 7, 00:19

**「Background」** Formal verification is the process of using mathematical proof assistants, such as Lean 4, to rigorously check the correctness of mathematical theorems and computer science results. Lean 4 is an open-source proof assistant and programming language designed for writing and verifying formal proofs. Prior to this release, formalization of research papers was typically done on a much smaller scale, often focusing on individual results or select landmark papers rather than large-scale, automated verification across tens of thousands of publications.

**「Impact」** Researchers and developers can now access a large, open repository of formally verified papers, enabling independent validation of results and potentially improving the reliability and reproducibility of mathematical and computer science research. Papers flagged as having invalidated results may prompt further review or corrections by the original authors or the broader community.

<details><summary>References</summary>
<ul>
<li>Lean Programming Language</li>

</ul>
</details>

**Tags**: `#formal verification`, `#open source`, `#machine learning`, `#research integrity`, `#Lean 4`

---

<a id="item-tech-news-3"></a>
### [Tencent Hy4 and HyProver Solve 65 Open Math Problems](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

Tencent&\#x27;s open-source Hy4 and HyProver models have collectively solved 65 out of 140 open mathematical problems, as reported in their latest research. The Hy4 model alone solved 52 problems, while pairing it with the HyProver multi-agent theorem-proving system enabled solutions to 13 additional problems. These models utilize Lean as a feedback mechanism, allowing iterative trial-and-error to reach solutions. The achievement is notable given Hy4&\#x27;s relatively modest size \(800 billion parameters, with 50 billion active\) compared to some larger proprietary models.

hackernews · iamjs · Dec 6, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50784883)

**「Background」** Tencent&\#x27;s Hy4 is a large language model with 770 billion total parameters \(49 billion active\) and a context window exceeding 1 million tokens. The company has open-sourced both Hy4 and HyProver, its multi-agent theorem-proving system, and published results on the HYM140 benchmark—a set of 140 open mathematical problems. This release includes proof traces for 52 directly solved problems and demonstrates the models&\#x27; capabilities in formal mathematics using the Lean proof assistant.

**「Impact」** Mathematicians and AI researchers now have access to open-source models that can reliably assist in solving complex mathematical problems, potentially accelerating research and formal verification tasks. The use of Lean as a feedback loop demonstrates a practical approach for integrating language models with formal proof systems, making advanced theorem proving more accessible.

**「Community Discussion」** Some commenters argue that the real innovation lies in leveraging Lean for feedback rather than the intelligence of the models themselves, suggesting that time and computational resources are key factors. Others highlight the impressive performance of Hy4 given its size and speculate that other local models, with proper integration, could achieve similar results.

<details><summary>References</summary>
<ul>
<li><a href="https://pandaily.com/">Pandaily - China Tech News, AI &amp; Electric Vehicle Insights</a></li>
<li><a href="https://www.tencent.com/tencent-releases-and-open-sources-tencent-hy4-preview/">Tencent Releases and Open - Sources Tencent Hy 4 preview - Tencent</a></li>

</ul>
</details>

**Tags**: `#AI`, `#machine learning`, `#mathematics`, `#open source`, `#theorem proving`

---

<a id="item-tech-news-4"></a>
### [Tianwen-2 Successfully Samples Asteroid 2016HO3](https://www.globaltimes.cn/page/202612/1375665.shtml) ⭐️ 8.0/10

China&\#x27;s Tianwen-2 probe has successfully completed its first sampling of the small asteroid 2016HO3, according to the China National Space Administration. The probe autonomously targeted a sampling area from 30 meters above the asteroid&\#x27;s surface, descended vertically, collected the sample at 11:59, and then ascended safely. 2016HO3 is the smallest celestial body ever sampled by a spacecraft. Tianwen-2 has been conducting scientific observations since its rendezvous with the asteroid in July 2026 and will continue its mission before returning to Earth in April 2027.

telegram · zaihuapd · Dec 6, 07:39

**「Background」** Tianwen-2 is China&\#x27;s second planetary exploration mission, launched in May 2025, with the primary goal of collecting samples from small celestial bodies such as asteroids and comets. The mission targets asteroid 2016HO3, which is notable for being one of the smallest bodies ever selected for a sample return mission. Tianwen-2&\#x27;s objectives include demonstrating advanced autonomous navigation, precision landing, and sampling technologies required for future deep-space exploration.

**「Impact」** This achievement demonstrates advanced autonomous navigation and sampling capabilities in deep space, setting a precedent for future missions targeting small and challenging celestial bodies. The collected samples and data are expected to provide valuable insights into the composition and history of near-Earth asteroids.

<details><summary>References</summary>
<ul>
<li>Tianwen-2 - Wikipedia</li>
<li>Tianwen-2 Mission of China&#x27;s Planetary Exploration Program</li>

</ul>
</details>

**Tags**: `#space technology`, `#robotics`, `#autonomous systems`, `#scientific missions`

---

<a id="item-tech-news-5"></a>
### [Elliptic Curve Cryptography Attack Demonstration Platform Launched](https://ecdlp.live/) ⭐️ 7.0/10

A new platform \(ecdlp.live\) has been launched to demonstrate and benchmark practical attacks on elliptic curve cryptography \(ECC\). The site allows users to observe or participate in breaking toy or model elliptic curves, providing a leaderboard and concrete data on the computational effort required. While attacks on production-grade curves like P-256 remain prohibitively expensive, the platform highlights the gradient of difficulty across different curve sizes and parameters. The discussion also references real-world concerns, such as the Ethereum Foundation&\#x27;s recent warning about the BN254 curve&\#x27;s security.

hackernews · grittygrease · Dec 6, 17:44 · [Discussion](https://news.ycombinator.com/item?id=50785772)

**「Elliptic Curve Cryptography and Security Challenges」** Elliptic curve cryptography \(ECC\) is a widely used public-key cryptographic system that relies on the mathematical difficulty of the elliptic curve discrete logarithm problem \(ECDLP\) for its security. The ecdlp.live platform provides a live leaderboard and daily speedrun challenges to demonstrate how quickly various elliptic curves, including those used in real-world protocols like TLS, Bitcoin, and Ethereum, can be broken in practice. This context is important as it highlights both the theoretical and practical aspects of ECC security, especially in light of recent concerns about the safety of certain curves such as BN254.

**「Impact」** Security researchers, cryptographers, and developers can use this platform to better understand the practical security margins of various elliptic curves and to visualize the feasibility of attacks, especially on weaker or deprecated curves. This may inform decisions about curve selection and prompt migration away from curves with insufficient security, such as BN254.

**「Community Discussion」** Commenters note the educational value of demonstrating attacks on model curves and discuss the real-world implications for production systems, particularly the recent Ethereum Foundation warning about BN254. Some highlight the potential for AI-assisted attacks to lower the cost of breaking weaker keys, while others express interest in hands-on or visual approaches to understanding ECC security.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic - curve cryptography - Wikipedia</a></li>
<li><a href="https://ecdlp.live/">ecdlp . live — Daily Elliptic Curve Speedrun Leaderboard &amp; Canary</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#security`, `#elliptic-curves`, `#AI`

---

<a id="item-tech-news-6"></a>
### [Common UI Pitfalls in LLM-Generated Interfaces Analyzed](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) ⭐️ 7.0/10

A technical gist critically examines recurring user interface \(UI\) problems—termed &\#x27;UI smells&\#x27;—that appear in software generated by large language models \(LLMs\), and offers strategies to avoid them. The analysis highlights how LLMs often produce generic, uninspired designs unless guided by human creativity and iteration. The original document was not intended as a formal article but has sparked significant discussion among practitioners about the risks of mediocrity in AI-generated UI/UX and the ongoing need for human oversight.

hackernews · supermatt · Dec 6, 13:36 · [Discussion](https://news.ycombinator.com/item?id=50783703)

**「Background」** Large language models \(LLMs\) are advanced machine learning models trained on extensive text datasets to perform natural language processing tasks, including text generation and analysis. These models underpin many modern AI systems that can generate user interfaces or assist in software development. As LLM-generated software becomes more prevalent, concerns about the quality and originality of user interfaces produced by such systems have grown.

**「Community Discussion」** Commenters debated whether AI is uniquely responsible for bland UI trends, with some arguing that human-driven design at major companies has similar issues. Others emphasized that while LLMs tend to generate average solutions, creative iteration by humans can push designs beyond mediocrity. The author clarified that the gist was meant as a quick reference for agents, not a polished public article.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Large_language_model">Large language model - Wikipedia</a></li>
<li><a href="https://theairankings.com/guides/what-is-an-llm/">LLM Meaning in AI: What Is a Large Language Model? (2026) | The...</a></li>

</ul>
</details>

**Tags**: `#UI/UX`, `#AI-generated software`, `#software engineering`, `#machine learning`

---

<a id="item-tech-news-7"></a>
### [China to Inspect Registered AI Large Model Services in 2026](https://mp.weixin.qq.com/s/fdZUBgsiKn0VWarOst-XnA) ⭐️ 7.0/10

China&\#x27;s Ministry of Public Security Cybersecurity Bureau announced that in 2026, it will conduct inspections of AI large model services that have completed regulatory registration. The agency found that over 60% of companies have compliance issues related to the sourcing, labeling, or use of training data. Additionally, more than 200 AI services were found not to have implemented required cybersecurity protection measures. The bureau clarified that completing foundational model registration does not exempt downstream service providers from independent registration and security assessments when offering AI services to the public.

telegram · zaihuapd · Dec 6, 08:43

**「Background」** China has implemented a regulatory framework requiring AI large model services to register and comply with cybersecurity and data governance standards. The Ministry of Public Security&\#x27;s Cybersecurity Bureau oversees these regulations, which include requirements for data source transparency, annotation, and usage, as well as adherence to network security protection measures. These rules are part of China&\#x27;s broader efforts to ensure responsible AI development and protect data security as AI technologies become more widely deployed.

**「Impact」** AI companies operating in China must ensure compliance not only at the foundational model level but also for each application or service provided to the public, including independent registration and security evaluation. Organizations with unresolved data compliance or cybersecurity issues risk regulatory penalties or service disruption.

**Tags**: `#AI regulation`, `#compliance`, `#large language models`, `#China`

---

<a id="item-tech-news-8"></a>
### [MiniMax M4 Model Released with Hardware-Efficient Innovations](https://www.chinastarmarket.cn/detail/2554088) ⭐️ 7.0/10

MiniMax has released its M4 large language model, which founder Yan Junjie described as potentially the best AI model in China, though he noted its internal evaluation score is only 50 out of 100. The M4 model introduces technical innovations such as a sparse attention mechanism \(MSA\) to reduce reliance on high-bandwidth memory \(HBM\) and offloads key-value \(KV\) computations to SSDs. It also supports heterogeneous compute, allowing different expert models to run on different hardware. These features are designed to address domestic hardware constraints and maximize model scale within limited compute resources.

telegram · zaihuapd · Dec 6, 12:31

**「Background」** MiniMax is a Shanghai-based artificial intelligence company known for developing multimodal AI models and consumer applications. The company has focused on building foundational AI infrastructure and models, including text and video generation services. Its recent efforts have addressed challenges posed by limited domestic hardware resources, prompting innovations in model architecture and compute efficiency.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/MiniMax_Group">MiniMax Group - Wikipedia</a></li>
<li><a href="https://www.minimax.io/">MiniMax</a></li>

</ul>
</details>

**Tags**: `#AI models`, `#hardware optimization`, `#Chinese technology`, `#machine learning`

---

<a id="item-tech-news-9"></a>
### [South Korea Funds Free Generative AI Subscriptions for University Students](https://www.newsis.com/view/NISX20261204_0003896331) ⭐️ 7.0/10

South Korea&\#x27;s Ministry of Education has allocated 19.96 billion KRW to provide free access to paid generative AI services for university students, starting from the March 2027 academic term. The program will cover undergraduate and graduate students \(excluding distance-learning universities\), with costs shared between the government and participating universities. A consortium of over 167 universities is expected to negotiate group contracts with AI service providers to secure lower prices. Applications from universities are due in December 2026, with contract negotiations scheduled for January to February 2027.

telegram · zaihuapd · Dec 6, 14:19

**「Background」** Generative AI services, such as large language models and image generators, often require paid subscriptions for full access. In recent years, educational institutions globally have explored subsidizing or providing access to such tools for students to enhance learning and research capabilities. South Korea&\#x27;s initiative follows this trend, aiming to make advanced AI tools more accessible to university students by negotiating collective agreements and sharing costs between the government and universities.

**Tags**: `#AI policy`, `#education`, `#government initiative`, `#technology adoption`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Mercedes-Benz Reaches Deal to Keep All German Factories Open](https://media.mercedes-benz.com/en/article/60bb540f-35c5-4ce1-9e84-b194aa1b812f) ⭐️ 8.0/10

Mercedes-Benz and labor representatives reached a preliminary agreement to keep all German factories open, with employees working 2.5 extra unpaid hours per week and the company committing over €7 billion in local investment. This deal averts potential factory closures and large-scale layoffs in Germany.

telegram · zaihuapd · Dec 6, 13:46

**「Background」** Mercedes-Benz had previously considered closing some German factories due to high labor costs and declining profits from its traditional business model, but reached a preliminary deal with labor leaders to keep all plants open in exchange for employees working longer hours without extra pay.

**「Impact」** The agreement directly affects Mercedes-Benz&\#x27;s German workforce, preserving jobs and local manufacturing while requiring longer working hours without additional pay.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-05/mercedes-reaches-deal-to-end-35-hour-week-keep-plants-open">Mercedes - Benz to End 35- Hour Week, Invest €7 Billion... - Bloomberg</a></li>
<li><a href="https://eadaily.com/en/news/2026/12/06/free-labor-and-premium-cuts-mercedes-factories-were-saved-in-germany">Free labor and premium cuts: Mercedes factories were saved in...</a></li>

</ul>
</details>

**Tags**: `#labor relations`, `#automotive industry`, `#Germany`, `#corporate investment`, `#manufacturing`

---