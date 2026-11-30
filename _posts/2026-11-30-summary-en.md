---
layout: default
title: "Horizon Summary: 2026-11-30 (EN)"
date: 2026-11-30
lang: en
---

> From 33 items, 15 important content pieces were selected

---

**Technology News**
1. [Nvdriver: Rust Open-Source Nvidia GPU Driver](#item-tech-news-1) ⭐️ 8.0/10
2. [Cryptanalytic result from Anthropic: paper title leaked](#item-tech-news-2) ⭐️ 8.0/10
3. [Coding Agents Transform Software Engineering: Willison on Future of Developers](#item-tech-news-3) ⭐️ 8.0/10
4. [Amazon Plans to Sell Self-Developed AI Chips](#item-tech-news-4) ⭐️ 8.0/10
5. [ASML, TSMC to Expand EUV Photomask Sizes](#item-tech-news-5) ⭐️ 8.0/10
6. [Volcano Engine Launches Seed Audio 1.5 with Video Reference Support](#item-tech-news-6) ⭐️ 8.0/10
7. [Linux Kernel TCP Throttling in Cgroups](#item-tech-news-7) ⭐️ 7.0/10
8. [LLM with Gemini 4-Generated Code-Based Weights](#item-tech-news-8) ⭐️ 7.0/10
9. [AlexNot Paper Proposes Pure-Symbolic ARC-AGI Solution](#item-tech-news-9) ⭐️ 7.0/10
10. [Roc version 0.1.0, eight years in the making](#item-tech-news-10) ⭐️ 7.0/10
11. [DeepSeek Model Usage Surpasses 100 Trillion Tokens Weekly](#item-tech-news-11) ⭐️ 7.0/10
12. [微步在线永久下架开源 AI 渗透测试平台 CyberStrikeAI](#item-tech-news-12) ⭐️ 7.0/10
13. [Anthropic Limits AI Self-Improvement, Delays Model Training](#item-tech-news-13) ⭐️ 7.0/10
14. [Apple Partners with News Outlets for Siri AI](#item-tech-news-14) ⭐️ 7.0/10

**Financial News**
1. [我国对部分腿式机器人相关物项实施出口管制](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Nvdriver: Rust Open-Source Nvidia GPU Driver](https://github.com/QuixiAI/nvdriver) ⭐️ 8.0/10

Nvdriver is a clean-room, open-source Rust implementation of a Linux kernel driver for Nvidia GPUs, developed without access to proprietary source code. This project aims to provide an alternative to Nvidia&\#x27;s closed-source drivers, addressing long-standing limitations in open-source GPU support for Linux users. The implementation represents a significant technical achievement in reverse engineering complex GPU hardware interfaces without direct documentation. The project is available on GitHub for community review and contribution.

hackernews · rreyes1979 · Nov 30, 12:24 · [Discussion](https://news.ycombinator.com/item?id=50698903)

**「Background」** Clean-room design is a method of copying a design by reverse engineering and then recreating it without infringing copyrights associated with the original design. Free and open-source graphics drivers for Linux have primarily been developed by kernel developers, third-party enthusiasts, and employees of companies like AMD, with each driver typically consisting of multiple components. The development of a Rust-based kernel driver for Nvidia GPUs represents a significant technical achievement as Rust offers memory safety guarantees that are particularly valuable for kernel-level code where bugs can lead to system instability.

**「Potential Impact」** The development of Nvdriver could potentially improve Linux compatibility for Nvidia GPUs, reducing dependency on proprietary drivers and offering users more control over their hardware. This may lead to better performance, stability, and feature parity for Linux users who have historically faced challenges with Nvidia GPU support.

**「Community Perspectives」** Community members have raised questions about the legality and technical feasibility of clean-room implementations, with one commenter noting the complexity of GPU driver development involving undocumented hardware controls. Others have questioned how this differs from Nvidia&\#x27;s existing open-gpu-kernel-modules project, suggesting confusion about the proprietary components of Nvidia&\#x27;s driver stack.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Free_and_open-source_graphics_device_driver">Free and open - source graphics device driver - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Clean-room_design">Clean-room design - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#gpu-drivers`, `#rust`, `#linux-kernel`, `#nvidia`

---

<a id="item-tech-news-2"></a>
### [Cryptanalytic result from Anthropic: paper title leaked](https://twitter.com/justalexoki/status/2127397764250456277) ⭐️ 8.0/10

Anthropic appears to have achieved a significant cryptanalytic breakthrough against quantum-resistant encryption, with the paper title being leaked through what seems to be a cryptographic hash.

hackernews · aklein · Nov 30, 15:41 · [Discussion](https://news.ycombinator.com/item?id=50701252)

**Tags**: `#cryptography`, `#quantum-computing`, `#cybersecurity`, `#anthropic`, `#post-quantum`

---

<a id="item-tech-news-3"></a>
### [Coding Agents Transform Software Engineering: Willison on Future of Developers](https://simonwillison.net/2026/Nov/29/lennys-podcast/) ⭐️ 8.0/10

In a follow-up podcast appearance on November 16, 2026, Simon Willison discussed how widespread adoption of coding agents has transformed software engineering over the past year. Willison argued that while the ability to manually write code is becoming less critical, experienced engineers remain essential for understanding system design, trade-offs, performance, and security concerns. He also addressed AI takeover concerns by noting that agents lack &\#x27;agency&\#x27; - the uniquely human capacity to identify problems in the world and take action to solve them.

rss · Simon Willison · Nov 29, 23:58

**「Background」** Coding agents, AI-powered tools that assist with writing and debugging code, have rapidly evolved over the past year, significantly changing how software is developed. This follows Willison&\#x27;s earlier discussion on the same podcast in April 2026, when these tools were likely less mature and widespread.

**「Impact」** The shift toward coding agents is changing the nature of software engineering work, potentially making junior developers more productive while requiring experienced engineers to focus more on system architecture, product design, and oversight rather than manual coding. Willison noted that as of late 2026, he observed about 50% of engineers already writing 95% of their code with AI assistance.

**Tags**: `#AI`, `#software-engineering`, `#coding-agents`, `#future-of-work`, `#technology-trends`

---

<a id="item-tech-news-4"></a>
### [Amazon Plans to Sell Self-Developed AI Chips](https://www.ithome.com/1/034/264.htm) ⭐️ 8.0/10

Amazon plans to transition from renting to directly selling its self-developed AI chips to other companies, potentially creating a $50-100 billion business that could become the company&\#x27;s fourth major revenue pillar after Prime, online marketplace, and AWS. The chip division, which previously focused on renting chip usage rights, is growing at over 100% year-over-year and could reach $100 billion in annual revenue by the end of 2027. Amazon&\#x27;s leadership, including CEO Andy Jassy and founder Jeff Bezos, believes their self-developed chips have the capability to compete with established players like Nvidia, AMD, and Google in the competitive AI hardware market.

telegram · zaihuapd · Nov 30, 05:55

**「Background」** Amazon has previously focused on renting access to its self-developed AI chips rather than selling them directly to other companies. This strategic shift to direct sales positions Amazon to challenge established AI chip manufacturers like Nvidia and AMD in the competitive hardware market. The company&\#x27;s chip division has already shown strong growth with over 100% year-over-year expansion, indicating significant demand for their proprietary AI processing capabilities.

**「Impact」** This strategic shift could significantly impact the AI chip market by introducing a new major competitor, potentially driving innovation and price competition while giving enterprises more options for AI hardware beyond the current dominant suppliers.

**Tags**: `#AI chips`, `#Amazon`, `#Hardware`, `#Business strategy`, `#Tech industry`

---

<a id="item-tech-news-5"></a>
### [ASML, TSMC to Expand EUV Photomask Sizes](https://cn.nikkei.com/industry/itelectric-appliance/64910-2026-11-30-11-13-41.html) ⭐️ 8.0/10

ASML and TSMC are planning to expand EUV photomask sizes from 6-inch square to 6-inch × 12-inch, potentially doubling exposure efficiency for advanced chip manufacturing. This marks the first update to photomask size specifications in over 30 years, with the new specification expected for processes below 2nm. The companies aim to establish a large photomask pilot line by 2031 and commercialize new exposure equipment by 2033.

telegram · zaihuapd · Nov 30, 06:42

**「EUV Lithography Context」** Extreme ultraviolet lithography \(EUVL\) is a semiconductor manufacturing technology that uses 13.5nm wavelength light to create intricate patterns on silicon wafers. Current EUV systems use 6-inch square photomasks, which have been the standard for over 30 years. The proposed expansion to 6×12 inch photomasks represents a significant technical advancement that could potentially double exposure efficiency for advanced chip manufacturing processes.

**「Impact on Semiconductor Manufacturing」** The expansion of EUV photomask sizes would enable more efficient use of high-NA EUV lithography systems, which are critical for post-2nm chip manufacturing. This development would directly impact semiconductor manufacturers like Intel, who have already invested in ASML&\#x27;s high-NA EUV systems, by potentially doubling exposure efficiency and reducing production costs for advanced nodes.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/EUV_lithography">EUV lithography - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/EUV_lithography">EUV lithography - Wikipedia</a></li>
<li><a href="https://www.linkedin.com/posts/mark-lapedus-80b4907_intel-pushes-for-new-mask-size-intel-is-activity-7152530037659914240-kPxP">Intel pushes for new mask size Intel is leading the charge to get the...</a></li>

</ul>
</details>

**Tags**: `#semiconductor-manufacturing`, `#EUV-lithography`, `#chip-technology`, `#ASML`, `#TSMC`

---

<a id="item-tech-news-6"></a>
### [Volcano Engine Launches Seed Audio 1.5 with Video Reference Support](https://mp.weixin.qq.com/s/uwwYZN_zCVQyOt0Y9pEZwA?) ⭐️ 8.0/10

Volcano Engine released Seed Audio 1.5, adding multimodal capabilities with video reference support and professional audio track separation. The model now understands visual content to better align audio with narrative, extends generation time from 2 to 6 minutes, and supports up to 6 sound references. It can output separate tracks for vocals, music, and sound effects, integrating with professional mixing workflows.

telegram · zaihuapd · Nov 30, 13:01

**「Background」** Seed Audio is Volcano Engine&\#x27;s AI-powered audio creation model that enables automated generation of sound content. Previous versions of the platform focused primarily on text-to-audio generation with limited duration and single-track output. The 1.5 release represents a significant evolution by introducing multimodal capabilities through video reference integration and professional audio track separation, addressing key limitations in earlier iterations for content creators requiring synchronized audio-visual production.

**「Impact」** Content creators can now generate more contextually appropriate audio that matches visual elements, while audio professionals gain granular control over individual sound elements for post-production workflows.

**Tags**: `#AI-audio`, `#multimodal-AI`, `#content-creation`, `#audio-engineering`, `#ByteDance`

---

<a id="item-tech-news-7"></a>
### [Linux Kernel TCP Throttling in Cgroups](https://www.cdn77.com/blog/debugging-nginx-linux-contribution) ⭐️ 7.0/10

The Linux kernel implements TCP throttling in cgroups when memory reclaim scans approximately two megabytes of pages and frees less than 40% of them, triggering memory pressure. This condition causes all sockets in the affected cgroup to be throttled for one second, regardless of the system&\#x27;s actual free memory. The behavior affects services running in cgroups, particularly those managed by systemd which places each service in its own cgroup with default controllers.

hackernews · josefinaspidlen · Nov 30, 13:15 · [Discussion](https://news.ycombinator.com/item?id=50699391)

**「Memory Cgroups and TCP Throttling」** Memory cgroups \(memcg\) in Linux allow limiting and tracking memory usage for groups of processes, forming the foundation of container memory limits in Docker, Kubernetes, and systemd. The kernel&\#x27;s TCP memory pressure mechanism checks the socket&\#x27;s cgroup, and when memory reclaim frees less than approximately 40% of pages in a 2MB scan window, it flags socket pressure for one second, throttling all sockets in that cgroup regardless of available system memory.

**「Performance Consequences」** Network performance can be significantly impacted when services experience periodic throttling due to memory pressure, potentially causing unexpected latency and throughput issues for applications running in affected cgroups.

**「Community Insights」** Users have identified a workaround using the boot parameter &\#x27;cgroup.memory=nosocket&\#x27; to prevent socket memory from counting towards cgroup limits, though this may not be suitable for all environments as socket memory is typically negligible.

<details><summary>References</summary>
<ul>
<li><a href="https://zeli.app/story/50699391">Linux Kernel&#x27;s Hidden TCP Throttling Bug · Hacker News | Zeli</a></li>
<li><a href="https://kernel-internals.org/mm/memcg/">Memory Cgroups - Linux Kernel Internals</a></li>
<li><a href="https://daily.dev/posts/uncovering-hidden-tcp-throttling-in-the-linux-kernel-ppabkwjje">Uncovering Hidden TCP Throttling in the Linux Kernel</a></li>

</ul>
</details>

**Tags**: `#linux-kernel`, `#networking`, `#system-administration`, `#performance`, `#debugging`

---

<a id="item-tech-news-8"></a>
### [LLM with Gemini 4-Generated Code-Based Weights](https://weights-as-code.pages.dev/) ⭐️ 7.0/10

A developer created an LLM where Gemini 4 generated the initial weights as code, rather than traditional numerical values. This approach allows for more efficient storage and potentially faster initialization of large language models. The method represents a novel approach to neural network initialization that could address some traditional limitations in model training and deployment.

hackernews · umjunsik132 · Nov 30, 13:00 · [Discussion](https://news.ycombinator.com/item?id=50699217)

**「Background」** In traditional machine learning, neural network weights are typically initialized randomly and then refined through gradient descent during training, which iteratively adjusts parameters to minimize loss functions. This new approach represents a significant departure by having a large language model \(Gemini 4\) generate the initial weights as executable code, potentially bypassing the need for extensive gradient-based training for most parameters.

**「Impact on LLM Training」** This approach to initializing LLMs with code-based weights generated by Gemini 4 could potentially address some traditional limitations in neural network initialization, though community feedback indicates challenges with using such networks as starting points for further traditional training through gradient descent. The method shows promise for continual knowledge updates without training, but currently struggles with handling aliases, reverse questions, and multi-hop queries.

**「Community Perspectives」** Commenters noted similarities to earlier concepts like Gödel Machines and Hypernetworks from 2017, suggesting this approach has theoretical foundations. Some expressed skepticism about the practical benefits, with one commenter noting the performance gains might disappear at larger model sizes, while another pointed out limitations in handling aliases and reverse queries.

<details><summary>References</summary>
<ul>
<li><a href="https://www.promptzone.com/ishaan_jung/weights-as-code-an-llm-with-97-gemini-generated-initial-weights-fej">Weights as Code: An LLM with 97% Gemini-Generated Initial Weights</a></li>
<li><a href="https://explorineer.com/en/trends/i-built-an-llm-where-gemini-4-wrote-the-initial-weights-as--349563">I built an LLM where Gemini 4 wrote the initial weights as ...</a></li>
<li><a href="https://explainx.ai/blog/wtable-lm-weights-as-code-gemini-compiler-97-percent-bytes-2026">wtable-lm: Gemini Writes 97% of Initial LLM Weights as Code</a></li>

</ul>
</details>

**Tags**: `#large-language-models`, `#neural-networks`, `#ai-research`, `#model-initialization`, `#gemini`

---

<a id="item-tech-news-9"></a>
### [AlexNot Paper Proposes Pure-Symbolic ARC-AGI Solution](https://ncase.me/alexnot-paper/AlexNot2026.pdf) ⭐️ 7.0/10

The AlexNot paper presents a pure-symbolic approach to solving ARC-AGI problems, achieving a score of 13.33% on the ARC-AGI-2 Public Eval that matches the Top 3 Private Eval scores from 2025. The authors position this as an alternative to neural AI methods, arguing that symbolic approaches offer logical rigor, human understandability, and democratized hardware requirements. The paper specifically addresses ARC-AGI-1/2 benchmarks, representing a significant contribution to the neuro-symbolic AI paradigm.

hackernews · Eamarvac · Nov 30, 12:41 · [Discussion](https://news.ycombinator.com/item?id=50699057)

**「Background」** The ARC-AGI benchmark evaluates fluid intelligence and abstraction in AI through grid-based transformation tasks that require compositional, few-shot reasoning. Unlike traditional AI benchmarks, ARC-AGI specifically measures a system&\#x27;s ability to adapt to new problems it has not seen before, making it a key indicator of progress toward general intelligence. The benchmark has been active for five years and has recently evolved to ARC-AGI v2 to evaluate higher levels of cognitive complexity as AI capabilities advance.

**「Impact」** The development of AlexNot provides concrete evidence that symbolic AI can achieve competitive results on complex reasoning benchmarks, potentially shifting research focus toward more interpretable and hardware-efficient AI solutions that don&\#x27;t require specialized computing resources.

**「Community Discussion」** The community debate centers on the validity of using ARC-AGI as a benchmark for AGI progress, with critics arguing it measures &\#x27;AI performance on tasks that were initially failing for AI&\#x27; and gets saturated quickly as new questions are dropped when AI masters them, creating a &\#x27;human-supremacy-of-the-gaps scenario.&\#x27;

<details><summary>References</summary>
<ul>
<li><a href="https://arcprize.org/arc-agi">ARC Prize - The only AI benchmark that measures AGI progress.</a></li>
<li><a href="https://www.emergentmind.com/topics/arc-agi-benchmark">ARC - AGI Benchmark : Fluid AI Evaluation</a></li>
<li><a href="https://llm-stats.com/benchmarks/arc-agi-v2">ARC - AGI v2 Leaderboard | LLM Stats</a></li>

</ul>
</details>

**Tags**: `#AI research`, `#symbolic AI`, `#neuro-symbolic`, `#ARC-AGI benchmark`, `#reasoning systems`

---

<a id="item-tech-news-10"></a>
### [Roc version 0.1.0, eight years in the making](https://rtfeldman.com/roc-0.1.0) ⭐️ 7.0/10

Roc 0.1.0, a programming language eight years in development, reaches a usable milestone with features focused on developer experience and performance.

hackernews · DrDeadCrash · Nov 30, 12:15 · [Discussion](https://news.ycombinator.com/item?id=50698834)

**Tags**: `#programming-languages`, `#web-development`, `#software-engineering`, `#developer-tools`, `#language-design`

---

<a id="item-tech-news-11"></a>
### [DeepSeek Model Usage Surpasses 100 Trillion Tokens Weekly](https://www.yicai.com/news/103459685.html) ⭐️ 7.0/10

DeepSeek&\#x27;s V4.1-Flash-1017 model achieved a record 100 trillion tokens in weekly usage on OpenRouter \(November 23-29\), marking a 54% week-over-week increase. Chinese models collectively accounted for approximately 9 times the usage of US models on the platform, with Chinese models holding 7 of the top 10 spots by usage volume. This dominance has been consistent for 31 consecutive weeks, with Chinese models totaling 165.94 trillion tokens compared to 18.27 trillion tokens from US models during the same period.

telegram · zaihuapd · Nov 30, 09:31

**「Platform Context」** OpenRouter is an AI model platform that provides access to various large language models from different providers. The platform has become a significant channel for comparing model adoption rates, with Chinese AI models including DeepSeek, Qwen, Kimi, GLM and MiniMax gaining substantial traction among international users. This growing adoption has positioned Chinese models as dominant players on the platform, with DeepSeek&\#x27;s V4.1-Flash-1017 model specifically demonstrating exceptional usage patterns.

**「Market Implications」** The significant usage disparity suggests stronger adoption of Chinese AI models in the OpenRouter ecosystem, potentially indicating different market preferences or deployment strategies between regions. Developers and organizations using OpenRouter may need to consider this usage pattern when selecting models for their applications, as the dominance of Chinese models could influence platform development priorities.

<details><summary>References</summary>
<ul>
<li><a href="https://www.secondtalent.com/resources/chinese-ai-models-us-adoption/">Top 5 Chinese AI Models US Companies Use Most in 2026</a></li>

</ul>
</details>

**Tags**: `#AI adoption`, `#model performance`, `#China tech`, `#LLM usage`, `#competitive analysis`

---

<a id="item-tech-news-12"></a>
### [微步在线永久下架开源 AI 渗透测试平台 CyberStrikeAI](https://thehackernews.com/2026/11/threatbook-kills-open-source-version-of.html) ⭐️ 7.0/10

Major open-source AI penetration testing platform CyberStrikeAI with significant adoption was permanently removed due to misuse concerns.

telegram · zaihuapd · Nov 30, 13:44

**Tags**: `#cybersecurity`, `#AI`, `#open-source`, `#penetration-testing`, `#security-tools`

---

<a id="item-tech-news-13"></a>
### [Anthropic Limits AI Self-Improvement, Delays Model Training](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐️ 7.0/10

Anthropic CEO Dario Amodei announced that the company will not use its new frontier models to develop subsequent models for the first 14 days after training, implementing a &quot;speed limit&quot; on recursive self-improvement. Additionally, Anthropic has postponed the pre-training of its next model from November to January, a delay of at least six weeks, to enhance safety measures. The company stated this delay is not due to a safety incident but represents an active effort to raise safety standards, with further possible delays if progress remains unsatisfactory by January. Anthropic has also delayed full internal deployment of a frontier model and paused public releases of new frontier models.

telegram · zaihuapd · Nov 30, 15:15

**「Recursive Self-Improvement in AI」** Recursive self-improvement refers to the process where an AI system enhances its own capabilities and then uses these improved abilities to further develop itself, potentially creating an accelerating cycle of improvement. This concept has raised safety concerns in the AI community as it could lead to systems that rapidly evolve beyond human control or understanding, forming the basis for Anthropic&\#x27;s decision to implement a &\#x27;speed limit&\#x27; on this process.

**「Impact」** This policy change may set an important precedent for responsible AI development in the industry, potentially encouraging other AI companies to adopt similar safety measures that deliberately slow down model development to ensure proper safety protocols are in place.

**Tags**: `#AI safety`, `#Anthropic`, `#Responsible AI`, `#Model development`, `#Industry policy`

---

<a id="item-tech-news-14"></a>
### [Apple Partners with News Outlets for Siri AI](https://www.macrumors.com/2026/11/30/news-deals-to-improve-siri-ai/) ⭐️ 7.0/10

Apple announced on November 30, 2026 that it has reached commercial agreements with major news outlets including AP, BBC, CNN, The Guardian, Australian Broadcasting Corporation, Chosun Ilbo, and The Globe and Mail. Siri AI will now reference these media&\#x27;s past reports and breaking news to answer current affairs questions, with answers including links to original articles. The company plans to expand partnerships to include regional news organizations as Siri AI rolls out to more users.

telegram · zaihuapd · Nov 30, 16:15

**「Background」** Siri, Apple&\#x27;s virtual assistant, has historically struggled with providing current affairs information with proper attribution. Previous versions often lacked the ability to cite sources for news-related queries, raising concerns about information credibility. The recent partnerships with major news organizations represent Apple&\#x27;s effort to enhance Siri&\#x27;s news capabilities while addressing the growing need for transparency in AI-generated responses.

**「Impact on Information Credibility」** This partnership will enhance Siri&\#x27;s ability to provide credible, well-sourced answers to current affairs questions by directly citing established news organizations, potentially reducing misinformation through verifiable attribution.

<details><summary>References</summary>
<ul>
<li><a href="https://www.apple.com/newsroom/2026/11/apple-partnerships-expand-access-to-news-content-in-siri-ai-responses/">Apple partnerships expand access to news content in Siri AI ... - Apple</a></li>
<li><a href="https://www.researchgate.net/publication/341730939_Man_vs_Machine_The_Impact_of_Algorithm_Authorship_on_News_Credibility">Man vs. Machine? The Impact of Algorithm Authorship on News ...</a></li>
<li><a href="https://www.academia.edu/95432999/Source_Credibility_Matters_Does_Automated_Journalism_Inspire_Selective_Exposure">(PDF) Source Credibility Matters: Does Automated Journalism ...</a></li>

</ul>
</details>

**Tags**: `#AI assistants`, `#Information attribution`, `#News industry partnerships`, `#Siri enhancement`, `#Content credibility`

---

## Financial News

<a id="item-finance-news-1"></a>
### [我国对部分腿式机器人相关物项实施出口管制](https://www.news.cn/fortune/20261130/b5e6ada4ad54476bb917581e872cefb8/c.html) ⭐️ 7.0/10

China implements export controls on advanced legged robots and related technologies requiring licenses for overseas sales

telegram · zaihuapd · Nov 30, 15:45

**Tags**: `#trade\_policy`, `#national\_security`, `#robotics`, `#export\_controls`, `#china\_regulation`

---