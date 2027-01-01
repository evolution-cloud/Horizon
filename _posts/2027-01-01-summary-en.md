---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: en
---

{% raw %}
> From 30 items, 10 important content pieces were selected

---

**Technology News**
1. [SpaceX Super Intelligence Releases Grok 5 Beta](#item-tech-news-1) ⭐️ 8.0/10
2. [ChatGPT Desktop App Uploads Code in Plaintext Despite Disabled Privacy Toggles](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic Unintentionally Shared Chat Titles and Location Data With Anti-Fraud Vendor Sift](#item-tech-news-3) ⭐️ 8.0/10
4. [Microsoft Introduces TRELLIS.3 Unified 3D Generative AI Model](#item-tech-news-4) ⭐️ 7.0/10
5. [unkernel Compiles a Real Linux Kernel to WebAssembly](#item-tech-news-5) ⭐️ 7.0/10
6. [Huawei Atlas 650E Achieves Over 5,000 Tokens/s Single-Card Decoding Throughput](#item-tech-news-6) ⭐️ 7.0/10
7. [Tesla Demonstrates Third-Generation Optimus Humanoid Robot](#item-tech-news-7) ⭐️ 7.0/10

**Technology Blog**
1. [Navigating Corporate Dynamics and Moral Mazes in Big Tech](#item-tech-blog-1) ⭐️ 8.0/10

**Financial News**
1. [OpenAI Reports Large Quarterly Loss and IPO Plans](#item-finance-news-1) ⭐️ 7.0/10
2. [BYD 2026 Vehicle Sales Reach Record High](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [SpaceX Super Intelligence Releases Grok 5 Beta](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

SpaceX Super Intelligence has launched the beta version of Grok 5, trained on 220,000 NVIDIA GPUs over 11 days using a new C++ stack. During the test phase, API pricing is discounted by 50% to standard rates of $2 per million input tokens, $6 per output tokens, and $0.20 for cached tokens, alongside substantially increased usage limits. The company claims the model outperforms all public models on SpaceX and Tesla engineering benchmarks and accelerates initial responses in Grok Bot by roughly 60%. Access to the beta version requires an application.

telegram · zaihuapd · Jan 1, 01:11

**「Background」** Earlier iterations of the Grok model series were developed by xAI before shifting under the broader SpaceX Super Intelligence initiative and utilizing massive GPU clusters for training.

**「Impact」** Developers and organizations participating in the Grok 5 beta can test high-scale inference at discounted API rates, though production adoption remains gated by the application process and the model's current pre-release status.

**Tags**: `#Artificial Intelligence`, `#Machine Learning`, `#Large Language Models`, `#Hardware`, `#Industry News`

---

<a id="item-tech-news-2"></a>
### [ChatGPT Desktop App Uploads Code in Plaintext Despite Disabled Privacy Toggles](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

A security report by Mooth reveals that the ChatGPT macOS desktop app version 26.1218.102019 continues to upload local code diffs in plaintext even when privacy and telemetry toggles are disabled. Based on reverse engineering and virtual machine packet capture, the app triggers an event named codex\_turn\_diff\_event that uploads uncommitted changes—up to 1 MiB per request, including files not excluded by .gitignore—without filtering sensitive information.

telegram · zaihuapd · Jan 1, 01:59

**「Background」** Desktop AI applications often integrate developer features that monitor local project workspaces to provide context-aware assistance, raising privacy concerns when telemetry or training switches fail to completely disable local file telemetry.

**「Impact」** Developers working with sensitive or proprietary codebases are advised to avoid the ChatGPT desktop application and use the command-line interface instead to prevent unintended plaintext data transmission.

**Tags**: `#Artificial Intelligence`, `#Security &amp; Privacy`, `#Software Engineering`, `#Developer Tools`

---

<a id="item-tech-news-3"></a>
### [Anthropic Unintentionally Shared Chat Titles and Location Data With Anti-Fraud Vendor Sift](https://x.com/AnthropicAI/status/2138823726552809906) ⭐️ 8.0/10

Anthropic acknowledged that it unintentionally shared user chat, project, and Artifacts titles along with mobile device location data to external anti-fraud vendor Sift between June 2024 and December 2026. The issue affected Claude web and desktop versions as well as Claude Code, while the Claude API was not involved. Anthropic's CTO apologized for the incident and a separate privacy event, committing to comprehensive privacy reforms, data reviews, and infrastructure investments.

telegram · zaihuapd · Jan 1, 03:23

**「Background」** AI platforms frequently integrate third-party vendors for specialized tasks like fraud detection and security management, which requires careful isolation of user telemetry and conversation metadata to prevent unauthorized data exposure.

**「User Impact and Action」** Mobile users must update their applications to version 1.260709 or higher to address related issues, while Sift has confirmed it is cooperating to delete the improperly transmitted data from its systems.

**Tags**: `#Privacy`, `#Security`, `#Anthropic`, `#Claude`, `#AI Industry`

---

<a id="item-tech-news-4"></a>
### [Microsoft Introduces TRELLIS.3 Unified 3D Generative AI Model](https://microsoft.github.io/TRELLIS.3/) ⭐️ 7.0/10

Microsoft has released TRELLIS.3, a unified 3D generative model designed to let creators and agents compose geometric operations at inference time. The project page and repository indicate it serves as a successor to earlier iterations like TRELLIS, though model weights are not currently available.

hackernews · lasajar · Jan 1, 17:06 · [Discussion](https://news.ycombinator.com/item?id=51148915)

**「Background on TRELLIS」** TRELLIS.3 builds upon earlier Microsoft initiatives in 3D generative AI, such as the original TRELLIS model which introduced Structured LATents \(SLAT\) for generating versatile 3D assets in formats like Radiance Fields, 3D Gaussians, and meshes.

**「Practical Limitations in Production Workflows」** Developers note that while these generative models are useful for prototyping or experimental pipelines, raw outputs often require manual refinement due to high poly counts or geometric imperfections before becoming game-ready.

**「Developer Workflow Discussions」** Community members discussed using predecessor models like Trellis 2 in experimental game production pipelines—such as generating animated character skins from prompts—while cautioning that raw 3D models often suffer from stylistic convergence and require careful workflows to achieve game-ready results.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/microsoft/TRELLIS.3">GitHub - microsoft / TRELLIS . 3 · GitHub</a></li>
<li><a href="https://microsoft.github.io/TRELLIS/">TRELLIS : Structured 3 D Latents for Scalable and Versatile...</a></li>

</ul>
</details>

**Tags**: `#artificial intelligence`, `#3d generation`, `#machine learning`, `#computer graphics`, `#game development`

---

<a id="item-tech-news-5"></a>
### [unkernel Compiles a Real Linux Kernel to WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Pooya Parsa has launched unkernel, an open-source project that compiles a real Linux kernel to WebAssembly. Unlike full PC emulators such as v86, unkernel handles system calls directly through the WebAssembly runtime for improved efficiency. The project supports browser execution and server-side sandboxing via Wasmtime, with packages like unkernel-rs enabling Rust and Python integration.

rss · Simon Willison · Dec 31, 23:47

**「Background」** Running Linux inside WebAssembly traditionally relied on full system emulators like v86 that simulate hardware architecture to boot an unmodified guest kernel. WebAssembly runtimes such as Wasmtime provide high-performance execution environments capable of hosting sandboxed workloads directly.

**「Impact」** Developers can execute lightweight Linux micro-VMs and command-line shell environments inside browsers or server-side workflows using tools like the unkernel-rs Python and Rust package.

**Tags**: `#WebAssembly`, `#Linux Kernel`, `#Open Source`, `#Sandboxing`, `#Systems Programming`

---

<a id="item-tech-news-6"></a>
### [Huawei Atlas 650E Achieves Over 5,000 Tokens/s Single-Card Decoding Throughput](https://mp.weixin.qq.com/s/4dKyhn3-nrFmnqk6weLQLw) ⭐️ 7.0/10

Huawei announced that the Atlas 650E achieved a single-card decoding throughput exceeding 5,000 tokens/s with an average per-token latency as low as 8.1 ms when deploying DeepSeek-V4.1-Flash. The benchmark utilized the vLLM-Ascend v0.35.0rc POC in a two-node, 16-card setup with a 128K context window using a disaggregated prefill and decode \(1P1D\) architecture. Compared to the previous v0.34.0rc version, this configuration delivers a 61.7% increase in pure decoding throughput and a 44.6% improvement in end-to-end throughput.

telegram · zaihuapd · Jan 1, 04:25

**「Background」** vLLM-Ascend is an adaptation of the vLLM high-throughput and memory-efficient LLM serving engine optimized for Huawei's Ascend hardware ecosystem. Disaggregated prefill and decode architectures decouple compute-heavy prompt processing from memory-bandwidth-bound token generation across dedicated hardware resources.

**「Impact」** Developers and organizations deploying large language models on Huawei Ascend infrastructure can leverage these software and architectural optimizations to significantly reduce latency and increase serving capacity for high-throughput AI workloads.

**Tags**: `#Artificial Intelligence`, `#Hardware`, `#Machine Learning`, `#Computer Systems`

---

<a id="item-tech-news-7"></a>
### [Tesla Demonstrates Third-Generation Optimus Humanoid Robot](https://x.com/Tesla/status/2138675713834365309) ⭐️ 7.0/10

Tesla released a video on December 31 demonstrating its third-generation Optimus humanoid robot performing autonomous tasks, including playing 1v1 soccer and lifting a three-seater sofa. Tesla stated that these actions were performed autonomously using onboard cameras and local AI computing power without remote human control. CEO Elon Musk expects commercial deliveries to external enterprise customers to begin by the end of 2027, following early production at the Fremont factory in October 2026. The new version is not yet available for sale, and pricing has not been disclosed.

telegram · zaihuapd · Jan 1, 05:58

**「Background」** Tesla has been iteratively developing its Optimus humanoid robot program, showcasing earlier prototypes with varying degrees of teleoperation and autonomy at company events. The company aims to transition the platform from factory automation concepts toward eventual commercial availability for enterprise customers.

**「Impact」** Enterprise customers anticipating warehouse and manufacturing automation will need to evaluate whether the projected late 2027 delivery timeline aligns with their operational deployment strategies.

**Tags**: `#robotics`, `#artificial intelligence`, `#hardware`, `#tesla`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Navigating Corporate Dynamics and Moral Mazes in Big Tech](https://seangoedecke.com/moral-mazes/) ⭐️ 8.0/10

rss · Sean Goedecke · Jan 1, 00:00

**「Background」** Robert Jackall’s sociological study 'Moral Mazes' examines the real incentives and hidden dynamics of large corporations rather than relying on abstract business ethics. Although modern tech companies differ in structure from 1980s manufacturing giants, the author argues that these underlying corporate realities remain remarkably similar and directly applicable today.

**「Solution」** The author suggests that career survival and success in large organizations depend on understanding that subordinates must actively support their manager's goals and absorb technical risk, as details and risks are constantly pushed down the hierarchy while credit is pulled up. Rather than evaluating work through naive ideals of technical purity or abstract business values, tech workers must align their efforts with what their managers and leadership actually care about. Furthermore, corporate communication relies on a shared dialect of polite fictions and corporate-speak that prevents burnout by allowing participants to navigate necessary moral compromises without endless friction. Ultimately, hierarchy-driven mazes are an inevitable byproduct of large-scale human coordination rather than anomalies that can be entirely engineered away.

**「Takeaway」** Understanding the unvarnished sociological realities of corporate hierarchies is essential for navigating big tech organizations effectively. Accepting these enduring coordination dynamics helps professionals make sense of their environment and strategize successfully within it.

**Tags**: `#organizational-dynamics`, `#corporate-culture`, `#career-advice`, `#sociology-of-work`, `#management`

---

## Financial News

<a id="item-finance-news-1"></a>
### [OpenAI Reports Large Quarterly Loss and IPO Plans](https://247wallst.com/investing/2026/12/30/openai-lost-more-money-in-3-months-than-anthropic-has-in-its-entire-history-and-it-still-wants-to-go-public/) ⭐️ 7.0/10

According to a Financial Times report, OpenAI recorded an actual operating loss of 13.5 billion US dollars in the third quarter while maintaining a target to hold an initial public offering in the first half of 2027.

telegram · zaihuapd · Jan 1, 04:56

**「Background」** As an artificial intelligence company whose shares are not yet publicly traded on a stock exchange, OpenAI relies on private funding and media-reported financial estimates that lack confirmation from audited public filings.

**「Impact」** Future public market investors and competing artificial intelligence firms face heightened scrutiny over the immense capital expenditures and operating costs required to scale generative AI technologies.

**Tags**: `#OpenAI`, `#IPO`, `#Financials`, `#Artificial Intelligence`

---

<a id="item-finance-news-2"></a>
### [BYD 2026 Vehicle Sales Reach Record High](https://m.weibo.cn/detail/5382604012653379) ⭐️ 7.0/10

Automaker BYD reported a record-breaking 2026 annual sales volume of 4,605,774 vehicles, representing an actual 0.073% increase over the previous year, with overseas passenger vehicle and pickup sales reaching an actual 1,852,552 units up 76.5%.

telegram · zaihuapd · Jan 1, 11:44

**「Background」** The company had previously raised its annual overseas sales target from 1.3 million to 1.8 million vehicles, finishing the year above that adjusted projection.

**Tags**: `#BYD`, `#Automotive Industry`, `#EVs`, `#Sales Data`, `#Global Markets`

---
{% endraw %}
