---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

{% raw %}
> From 38 items, 11 important content pieces were selected

---

**Technology News**
1. [OpenAI Preprints Report Proof of the Strong Birch and Swinnerton-Dyer Conjecture](#item-tech-news-1) ⭐️ 9.0/10
2. [JSON Huang: A New Algorithm for Parsing JSON on GPUs](#item-tech-news-2) ⭐️ 8.0/10
3. [Asahi Linux Details Apple Silicon Hardware Progress and Reverse Engineering](#item-tech-news-3) ⭐️ 8.0/10
4. [SK Hynix Starts Early Mass Production of HBM4E Memory](#item-tech-news-4) ⭐️ 8.0/10
5. [US Export Control Modernization Act Enacted Without President's Signature](#item-tech-news-5) ⭐️ 8.0/10
6. [New Research Details Collision Attacks on Reduced-Round SHA-512](#item-tech-news-6) ⭐️ 7.0/10
7. [Dav1d 1.6.0 'Concorde' Released with Threading and Performance Updates](#item-tech-news-7) ⭐️ 7.0/10
8. [Nvidia's share of global EUV lithography capacity reaches 6-9%](#item-tech-news-8) ⭐️ 7.0/10
9. [Google DeepMind Deploys Cryptanalysis Safeguards for Gemini](#item-tech-news-9) ⭐️ 7.0/10
10. [Google Antigravity Opens Cloud Deployment for All Users](#item-tech-news-10) ⭐️ 7.0/10

**Financial News**
1. [China's Industrial Profits Up 14.8% in First 11 Months](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI Preprints Report Proof of the Strong Birch and Swinnerton-Dyer Conjecture](https://github.com/openai/math/tree/main/preprints/The-strong-Birch-and-Swinnerton-Dyer-conjecture-for-elliptic-curves-over-Q-December-25-2026) ⭐️ 9.0/10

OpenAI announced that its internal AI has proved the stronger form of the Birch and Swinnerton-Dyer \(BSD\) conjecture for elliptic curves over Q, one of the seven Millennium Prize problems. The preprints were published on GitHub just six days after a weaker form was presented on December 19, 2026. The proofs require independent academic review and verification, and the model reportedly formulated two new mathematical theories during the process.

hackernews · bananaflag · Dec 27, 10:10 · [Discussion](https://news.ycombinator.com/item?id=51072320)

**「Background」** The Birch and Swinnerton-Dyer conjecture relates the arithmetic of elliptic curves to the behavior of their associated L-functions at specific points. It is one of the Clay Mathematics Institute's Millennium Prize Problems, remaining unsolved for decades prior to these automated preprints.

**「Community Discussion」** Commenters expressed astonishment at the rapid pace at which AI models are tackling millennium prize problems. Some users also noted that prior predictions had successfully anticipated the trajectory from low-corank BSD results to the full conjecture.

**Tags**: `#artificial intelligence`, `#mathematics`, `#research`, `#elliptic curves`, `#millennium problems`

---

<a id="item-tech-news-2"></a>
### [JSON Huang: A New Algorithm for Parsing JSON on GPUs](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 8.0/10

A developer has introduced "JSON Huang," an algorithm and technical overview for parsing JSON data on GPUs using parallel computation techniques. The author implemented the approach in a repository named \`pleasant\` with the local goal of outperforming CPU-based parsers like simdjson in raw throughput and energy efficiency. The write-up details underlying mechanics such as prefix sums applied to state machines, while community feedback notes that performance viability likely depends on batch size and avoiding costly data transfers.

hackernews · matthewmatthew · Dec 27, 16:51 · [Discussion](https://news.ycombinator.com/item?id=51075712)

**「Background」** Parsing JSON efficiently is traditionally a CPU-bound task dominated by vectorized SIMD instructions, as unstructured text formats present branching and dependency challenges that complicate parallelization. GPUs excel at data-parallel tasks, but mapping irregular text formats like JSON onto hardware threads typically requires specialized primitives such as parallel prefix sums \(scans\) to handle tokenization and structural validation.

**「Community Discussion」** Commenters debated the practical performance threshold of GPU JSON parsing, noting that overhead costs for small documents and host-to-device data transfers may negate parallel gains. Other participants shared relevant implementations, such as multi-backend string processing in StringZilla and experiments comparing GPU-accelerated pattern matching against tools like ripgrep.

**Tags**: `#GPU`, `#JSON`, `#Algorithms`, `#Performance`, `#Data Processing`

---

<a id="item-tech-news-3"></a>
### [Asahi Linux Details Apple Silicon Hardware Progress and Reverse Engineering](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

The Asahi Linux project published its 7.4 progress report, detailing recent technical deep-dives and engineering updates for hardware enablement on Apple Silicon. The report documents complex reverse-engineering efforts, including an in-depth analysis of unique hardware components such as the trackpad's Taptic Engine.

hackernews · hjun1052 · Dec 27, 10:13 · [Discussion](https://news.ycombinator.com/item?id=51072336)

**「Background」** Asahi Linux is an ongoing open-source project dedicated to porting Linux to Apple Silicon machines, requiring extensive reverse engineering of undocumented custom Apple hardware to achieve native driver support.

**「Community Discussion」** Commenters praised the exceptional technical depth of the progress report, specifically highlighting the detailed breakdown of the Apple trackpad mechanism. Some users noted that while they admire the project's rigorous engineering, they are waiting for specific features like Touch ID support before daily driving it.

**Tags**: `#Asahi Linux`, `#Apple Silicon`, `#Hardware Reverse Engineering`, `#Linux Kernel`, `#Open Source`

---

<a id="item-tech-news-4"></a>
### [SK Hynix Starts Early Mass Production of HBM4E Memory](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

SK Hynix has announced the completion of its next-generation HBM4E AI DRAM and started mass production ahead of schedule, beginning with an 8-layer, 32 GB version composed of eight stacked 32 Gb DRAM dies. The memory uses a sixth-generation 10nm-class DRAM process, a 12nm base chip, and Advanced MR-MUF packaging to deliver pin speeds exceeding 16 Gbps and a 20% improvement in energy efficiency compared to the previous HBM4 generation. Bloomberg reported that the early rollout comes amid intensifying competition with Samsung Electronics, following SK Hynix's earlier sample shipments of a 12-layer, 48 GB variant in June.

telegram · zaihuapd · Dec 27, 06:06

**「Background」** High Bandwidth Memory \(HBM\) stacks multiple DRAM dies vertically alongside processor logic to achieve high data transfer rates with a small footprint, serving as a critical hardware component for high-performance AI accelerators.

**「Impact」** AI hardware manufacturers gain access to faster and more energy-efficient memory options for upcoming high-performance computing systems, accelerating the commercial availability of advanced AI accelerators.

**Tags**: `#Hardware`, `#Artificial Intelligence`, `#Semiconductors`, `#Memory`

---

<a id="item-tech-news-5"></a>
### [US Export Control Modernization Act Enacted Without President's Signature](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 8.0/10

President Donald Trump declined to sign the Export Control Modernization Act but allowed it to become law without a veto, with automatic enactment scheduled for January 1, 2027. The legislation codifies previous administrative semiconductor restrictions into federal law, explicitly blocking the export of advanced AI accelerators like Nvidia's Blackwell series to China and Macau. It introduces comprehensive supply chain controls, including mandatory location tracking for chips, licensing requirements for remote cloud access to US-regulated AI hardware, restrictions on foundry capacity allocation, and prohibitions against unauthorized model distillation for AI systems. Additionally, the law targets critical manufacturing equipment and maintenance services, enforces strict export control alignment among allies within 150 days, increases civil penalties for violations up to $1.2 million or four times the transaction amount, and requires the Department of Commerce to submit export license applications to Congress 15 days prior to approval.

telegram · zaihuapd · Dec 28, 01:01

**「Background」** Prior to this legislation, US semiconductor export controls on China relied primarily on administrative rules issued by the Department of Commerce, which granted the executive branch significant discretion to set and adjust performance thresholds such as total processing performance and DRAM bandwidth.

**「Impact」** Semiconductor manufacturers, cloud service providers, and allied toolmakers face stricter compliance burdens, as the law removes administrative flexibility, requires 15-day congressional reviews for license approvals, and extends long-arm jurisdiction over foreign maintenance services and equipment.

**Tags**: `#artificial intelligence`, `#hardware`, `#semiconductors`, `#public policy`

---

<a id="item-tech-news-6"></a>
### [New Research Details Collision Attacks on Reduced-Round SHA-512](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

New cryptographic research details advancing collision attacks on reduced-round variants of SHA-512, lowering the computational complexity for 38-step collisions. The full 80-step SHA-512 algorithm remains unbroken by these findings.

hackernews · quantumauditlab · Dec 27, 11:10 · [Discussion](https://news.ycombinator.com/item?id=51072633)

**「Background」** SHA-512 is a cryptographic hash function belonging to the SHA-2 family, utilizing a Merkle–Damgård structure and operating across 80 rounds or steps. Cryptanalytic research historically targets reduced-round versions of hash functions to identify structural weaknesses and evaluate the overall security margin.

**「Community Discussion」** Commenters noted that while 38-step collisions are now practical with significantly reduced complexity compared to previous years, the attack remains far from threatening the full 80-step variant of SHA-512. Participants debated the broader implications for security margins, with some emphasizing that SHA-2 has maintained resilience over its 25-year history.

**Tags**: `#cryptography`, `#security`, `#sha-512`, `#vulnerabilities`, `#research`

---

<a id="item-tech-news-7"></a>
### [Dav1d 1.6.0 'Concorde' Released with Threading and Performance Updates](https://jbkempf.com/blog/2026/dav1d-1.6.0/) ⭐️ 7.0/10

The VideoLAN project has released Dav1d 1.6.0, codenamed "Concorde," bringing important threading and performance improvements to the open-source AV1 video decoder. This version refines concurrency handling to optimize decoding speed across multi-core processors. Dav1d serves as the primary AV1 decoder utilized by software such as FFmpeg.

hackernews · ksec · Dec 27, 06:48 · [Discussion](https://news.ycombinator.com/item?id=51071146)

**「Background」** Dav1d is an open-source, highly optimized cross-platform AV1 decoder developed by the VideoLAN and VLC communities with backing from sponsors like Netflix. It was created to provide fast and accurate AV1 video decoding capabilities ahead of hardware adoption.

**「Community Discussion」** Commenters noted that version 1.6.0 addresses thread synchronization overhead by reducing redundant thread wake-ups and unnecessary context switching when tasks are scarce. Users also discussed the decoder's critical role in FFmpeg and debated the potential performance gains of shifting further toward assembly-based implementations.

**Tags**: `#av1`, `#video codecs`, `#performance`, `#open source`, `#software engineering`

---

<a id="item-tech-news-8"></a>
### [Nvidia's share of global EUV lithography capacity reaches 6-9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

An analysis published by Epoch AI reveals that Nvidia's consumption of global extreme ultraviolet \(EUV\) lithography capacity grew from 1% in 2023 to between 6% and 9%. This significant increase highlights the extreme hardware and manufacturing concentration driving the current artificial intelligence infrastructure boom.

hackernews · acossta · Dec 27, 13:29 · [Discussion](https://news.ycombinator.com/item?id=51073598)

**「Background」** Extreme ultraviolet \(EUV\) lithography is a crucial manufacturing technology required to print the finest features on advanced semiconductor wafers used in modern high-performance processors.

**「Community Discussion」** Commenters noted that high-bandwidth memory production consumes a substantial portion of EUV capacity exclusively for AI data centers, bypassing consumer hardware. Participants also expressed concern over the extreme supply chain vulnerability stemming from reliance on a single lithography equipment supplier.

**Tags**: `#Hardware`, `#Artificial Intelligence`, `#Semiconductors`, `#Supply Chain`

---

<a id="item-tech-news-9"></a>
### [Google DeepMind Deploys Cryptanalysis Safeguards for Gemini](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/) ⭐️ 7.0/10

Google DeepMind has begun deploying dedicated cryptanalysis safeguards for its latest Gemini models, Carbon and Neon. Alongside this deployment, the company is updating its Generative AI Prohibited Use Policy to explicitly ban using the models to undermine widely used cryptographic schemes or reduce the gap between computational complexity classes that impact cryptography. DeepMind expects the restrictions to affect very few specific requests, allowing developers to continue migrating code to post-quantum cryptography, conducting security reviews, and generating mathematical proofs, though the company acknowledges potential false positives.

hackernews · rbinv · Dec 27, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51074534)

**「Background」** Frontier artificial intelligence models have raised growing policy and security concerns regarding their potential application in automated vulnerability discovery and algorithmic optimization for hard mathematical problems. This action follows recent government calls to accelerate the transition to post-quantum cryptography in response to advancing computational capabilities.

**「Community Discussion」** Commenters debated the ambiguity of restricting work on computational complexity classes, with one user noting it acts as a de facto ban on using AI to find faster algorithms for general hard problems. Others questioned where the policy draws the line between strengthening and weakening cryptographic schemes, while discussing the practical impact of false positive rates on security workflows.

**Tags**: `#artificial intelligence`, `#cryptography`, `#security`, `#policy`, `#machine learning`

---

<a id="item-tech-news-10"></a>
### [Google Antigravity Opens Cloud Deployment for All Users](https://x.com/_mohansolo/status/2136898716070227969) ⭐️ 7.0/10

Google DeepMind has opened cloud deployment capabilities to all Antigravity users, enabling them to publish applications directly to Google Cloud from chat prompts without local tool configurations. Eligible Google AI Pro or Ultra personal accounts can deploy up to 10 online applications for free without binding a credit card. When users describe an application in chat, the system automatically sets up Cloud Run, Firestore, and Google Sign-In, then generates a shareable HTTPS link.

telegram · zaihuapd · Dec 27, 03:00

**「Background」** Traditionally, deploying AI-generated applications required developers to manually configure cloud infrastructure, set up backend services, and manage local command-line tools. AI-assisted development tools have increasingly sought to bridge the gap between prototyping and production by automating these deployment steps.

**「Impact」** Developers and individual users with qualifying Google AI accounts can now rapidly prototype, test, and share cloud-hosted applications directly from their chat interface without incurring upfront infrastructure costs or managing complex cloud configurations.

**Tags**: `#cloud computing`, `#artificial intelligence`, `#developer tools`, `#google cloud`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China's Industrial Profits Up 14.8% in First 11 Months](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 8.0/10

Official data from the National Bureau of Statistics show that China's industrial enterprise profits grew by 14.8% year-on-year to 7.45 trillion yuan \(about 1.12 trillion US dollars\) in the first 11 months of 2026, with electronic equipment manufacturing profits surging 103.1%.

telegram · zaihuapd · Dec 27, 04:27

**「Background」** The National Bureau of Statistics attributed the broader industrial profit growth to sustained demand for artificial intelligence-related equipment.

**Tags**: `#Industrial Profits`, `#Macroeconomics`, `#Electronics Manufacturing`, `#Artificial Intelligence`

---
{% endraw %}
