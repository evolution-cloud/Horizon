---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

{% raw %}
> 从 38 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [OpenAI AI 证明强形式 BSD 猜想](#item-tech-news-1) ⭐️ 9.0/10
2. [JSON Huang：用于在 GPU 上解析 JSON 的算法](#item-tech-news-2) ⭐️ 8.0/10
3. [Asahi Linux 发布进展报告：Apple Silicon 硬件逆向与适配更新](#item-tech-news-3) ⭐️ 8.0/10
4. [SK 海力士提前量产 HBM4E 八层 32 GB 内存](#item-tech-news-4) ⭐️ 8.0/10
5. [特朗普不签署但选择不否决，美国《出口管制现代化法案》将于 1 月 1 日生效](#item-tech-news-5) ⭐️ 8.0/10
6. [研究人员在 SHA-512 简易轮数变体上取得新的碰撞攻击进展](#item-tech-news-6) ⭐️ 7.0/10
7. [Dav1d 1.6.0 “Concorde” 发布，带来线程与性能优化](#item-tech-news-7) ⭐️ 7.0/10
8. [英伟达 AI 芯片的 EUV 产能占比从 2023 年的 1%升至 6-9%](#item-tech-news-8) ⭐️ 7.0/10
9. [Google DeepMind 为 Gemini 部署专用密码分析防护与使用政策更新](#item-tech-news-9) ⭐️ 7.0/10
10. [Antigravity 开放云端部署功能，支持直接从对话发布应用](#item-tech-news-10) ⭐️ 7.0/10

**财经新闻**
1. [中国前 11 月工业企业利润增长 14.8%](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI AI 证明强形式 BSD 猜想](https://github.com/openai/math/tree/main/preprints/The-strong-Birch-and-Swinnerton-Dyer-conjecture-for-elliptic-curves-over-Q-December-25-2026) ⭐️ 9.0/10

OpenAI 宣布其 AI 系统已证明伯奇和斯温纳顿-戴尔猜想\(BSD 猜想\)的强形式，这是七大千禧年大奖难题之一。该证明已于 2026 年 12 月 25 日发布在 GitHub 上，距离其 12 月 19 日提出的弱形式证明仅 6 天。证明过程中 AI 提出了两个新的数学理论，其中一个理论单独就横跨 4 篇配套长文，但所有证明仍需独立审查和验证。

hackernews · bananaflag · 12月27日 10:10 · [社区讨论](https://news.ycombinator.com/item?id=51072320)

**「背景」** 伯奇和斯温纳顿-戴尔猜想是数论中关于椭圆曲线的重要猜想，它建立了椭圆曲线的有理点群与其 L 函数在 s=1 处的行为之间的联系。该猜想是七大千禧年大奖难题之一，解决它将带来 100 万美元奖金。

**「影响」** 这一突破可能彻底改变数学研究的方式，展示 AI 在解决复杂数学问题上的能力，并可能加速其他数学难题的解决。然而，数学界仍需对这些证明进行严格的独立验证，以确保其正确性。

**「社区讨论」** 社区成员对 AI 连续解决千禧年大奖问题表示惊讶，有人将其比作赫拉克勒斯的十二项任务，并好奇最后一个未被解决的千禧年问题\(P=NP?\)何时会被攻克。同时，也有人对为何在密码学领域看到较少的 AI 成果表示疑问。

**标签**: `#artificial intelligence`, `#mathematics`, `#research`, `#elliptic curves`, `#millennium problems`

---

<a id="item-tech-news-2"></a>
### [JSON Huang：用于在 GPU 上解析 JSON 的算法](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 8.0/10

作者推出了一款名为 JSON Huang 的 GPU JSON 解析算法，旨在实现高吞吐量的数据处理并提升能效。该项目通过底层的并行计算技术来优化解析流程，作者正致力于使其在原始吞吐量和能效上超越 simdjson。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** 在 GPU 上解析结构化文本（如 JSON）面临着分支分化和非连续内存访问等并行计算难题，通常需要复杂的并行扫描（如前缀和）与状态机设计来克服这些硬件限制。

**「影响」** 对于需要处理海量数据的开发者和分析系统而言，如果能有效解决数据传输开销与小文件性能惩罚的问题，基于 GPU 的解析方案将有望缩短分析型工作负载中的数据加载和转换时间。

**「社区讨论」** 评论者认为该算法对并行计算中前缀和及状态机的解释非常清晰，但也有人指出，对于小文档而言，GPU 传输和调度开销可能会吞噬并行带来的性能收益。

**标签**: `#GPU`, `#JSON`, `#Algorithms`, `#Performance`, `#Data Processing`

---

<a id="item-tech-news-3"></a>
### [Asahi Linux 发布进展报告：Apple Silicon 硬件逆向与适配更新](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux 项目发布了最新进展报告，详细介绍了针对 Apple Silicon 硬件 enablement 的技术深度分析与工程更新。报告记录了复杂的逆向工程成果，并深入剖析了触控板 Taptic Engine 等独特硬件组件的工作机制。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Asahi Linux 是一个旨在将 Linux 操作系统移植到搭载 Apple Silicon 芯片的 Mac 电脑上的开源项目。由于苹果未公开相关硬件驱动细节，该项目需要对各种独家定制芯片和外设进行逆向工程。

**「社区讨论」** 社区评论高度赞赏了该项目报告的技术深度，尤其是对触控板 Taptic Engine 电磁感应原理的详细拆解。不过，也有用户表示在 Touch ID 等功能完全支持之前，仍会继续观望或暂缓安装。

**标签**: `#Asahi Linux`, `#Apple Silicon`, `#Hardware Reverse Engineering`, `#Linux Kernel`, `#Open Source`

---

<a id="item-tech-news-4"></a>
### [SK 海力士提前量产 HBM4E 八层 32 GB 内存](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

SK 海力士于 12 月 27 日宣布完成下一代 AI 用 DRAM“HBM4E”的开发，并比原计划提前启动量产，先行投产由 8 颗 32 Gb 裸片垂直堆叠的八层 32 GB 版本。该产品采用第六代 10 纳米级工艺、12 纳米基底芯片及 Advanced MR-MUF 封装，每引脚速度超过 16 Gbps，能效较上一代 HBM4 提升逾 20%。此前该公司已于 6 月开始提供 12 层 48 GB 版本的送样。

telegram · zaihuapd · 12月27日 06:06

**「背景」** 高带宽内存（HBM）是面向人工智能和高性能计算的高性能垂直堆叠 DRAM 技术，各主要内存厂商在世代更迭和容量密度上竞争激烈。

**「影响」** 采用提前量产的 HBM4E 八层 32 GB 版本将为新一代人工智能硬件系统提供更高的数据传输速度和更低的能耗表现。

**标签**: `#Hardware`, `#Artificial Intelligence`, `#Semiconductors`, `#Memory`

---

<a id="item-tech-news-5"></a>
### [特朗普不签署但选择不否决，美国《出口管制现代化法案》将于 1 月 1 日生效](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 8.0/10

美国总统特朗普表示不会签署《2026 年出口管制现代化法案》，但决定不予否决，该法案将于 2027 年 1 月 1 日自动生效。新法案将原本依赖行政规章的对华芯片限制升级为联邦法律，明确禁止英伟达 Blackwell 级别等顶级 AI 芯片对华出口，并压缩了行政部门未来单方面放松管制的空间。法案同时从单点硬件限制转向全链条封锁，涵盖防转运芯片安全机制、远程算力租赁许可、代工产能与出货比例限制，以及将盟友设备维护和服务和“AI 模型蒸馏”纳入国家安全打击范围。

telegram · zaihuapd · 12月28日 01:01

**「背景」** 此前美国对华芯片及半导体设备的出口管制主要由商务部通过行政规则进行管理，总统及行政部门在设定性能门槛和发放通用许可方面拥有较大的自由裁量权。

**「影响」** 受此新法律影响，受控芯片的对华出口必须逐笔申请许可并接受国会 150 天内的提前 15 天审查，单次违规的民事罚款上限大幅提升至 120 万美元或交易金额的 4 倍，同时晶圆代工厂服务及韩国在华存储工厂的特定设备维护也将面临更为严格的合规限制与许可要求。

**标签**: `#artificial intelligence`, `#hardware`, `#semiconductors`, `#public policy`

---

<a id="item-tech-news-6"></a>
### [研究人员在 SHA-512 简易轮数变体上取得新的碰撞攻击进展](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

最新研究报告详细介绍了针对 SHA-512 的减轮变体（38 步）的碰撞攻击进展，将查找碰撞的计算复杂度大幅降低至 $2^\{53.58\}$。尽管完整的 80 步标准 SHA-512 算法目前仍未被破解，但这一进展展示了密码分析在减少算法步数方面的显著效率提升。

hackernews · quantumauditlab · 12月27日 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**「背景」** SHA-512 是属于 SHA-2 家族的密码散列函数，标准完整版本包含 80 个处理步骤。密码学研究通常通过攻击包含较少步数的简化版本来评估算法的理论安全边界。

**「影响」** 这项研究虽然尚未威胁到全轮数的 SHA-512 或生产环境中的实际应用，但表明针对散列函数的密码分析方法正在持续演进，提醒开发者在长期规划中应密切关注底层密码算法的安全余量。

**「社区讨论」** 社区评论指出，虽然 38 步碰撞攻击的代价在过去一年中大幅下降，但距离威胁完整的 80 步 SHA-512 仍有相当距离。部分评论者认为，由于 SHA-2 已经发布了较长时间且核心结构保持稳健，这次的研究更多体现了理论分析的进展，而非算法本身的彻底崩溃。

**标签**: `#cryptography`, `#security`, `#sha-512`, `#vulnerabilities`, `#research`

---

<a id="item-tech-news-7"></a>
### [Dav1d 1.6.0 “Concorde” 发布，带来线程与性能优化](https://jbkempf.com/blog/2026/dav1d-1.6.0/) ⭐️ 7.0/10

Dav1d 1.6.0 版本代号“Concorde”已正式发布，为这款广受欢迎的 AV1 视频解码器带来了显著的线程调度和性能提升。此次更新优化了多线程协作与任务处理机制，减少了不必要的线程唤醒开销，进一步提升了解码执行效率。该版本主要面向依赖开源 AV1 解码的开发者与视频工程应用。

hackernews · ksec · 12月27日 06:48 · [社区讨论](https://news.ycombinator.com/item?id=51071146)

**「背景」** Dav1d 是 VideoLAN、VLC 和 FFmpeg 联合开发的一款跨平台、专注于速度的开源 AV1 视频解码器。在早期版本中，多线程任务调度和锁竞争机制可能会导致部分线程被频繁唤醒却无事可做，从而产生一定的上下文切换开销。

**「社区讨论」** 社区讨论指出，1.5.5 版本中存在的线程频繁唤醒且无事可做的现象得到了改善，这种调度痛点在其他大型系统（如 PostgreSQL 的并发机制）中也曾出现过。同时，用户对该解码器的极致性能表示赞赏，并探讨了未来完全转向汇编实现的潜力。

**标签**: `#av1`, `#video codecs`, `#performance`, `#open source`, `#software engineering`

---

<a id="item-tech-news-8"></a>
### [英伟达 AI 芯片的 EUV 产能占比从 2023 年的 1%升至 6-9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

一项分析显示，英伟达占全球极紫外（EUV）光刻机产能的份额已从 2023 年的 1%增长至 6%到 9%之间。这一增长凸显了当前人工智能热潮背后极端的硬件集中度。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景」** 极紫外（EUV）光刻技术是制造最先进半导体芯片的核心工艺，目前全球主要的 EUV 光刻机设备供应商主要由少数几家企业垄断。

**「影响」** 高带宽内存（HBM）等 AI 数据中心专用组件消耗了大量 EUV 产能，这可能导致依赖常规消费级硬件的初创企业在获取创新资源时面临更高门槛与不对称的竞争压力。

**「社区讨论」** 评论者指出，全球尖端芯片制造高度依赖单一供应商及少数地区的供应链，这种集中度构成了潜在的行业脆弱点。同时，也有讨论关注到约半数 EUV 产能被用于 AI 专用的 HBM 制造，挤压了传统消费级硬件的发展空间。

**标签**: `#Hardware`, `#Artificial Intelligence`, `#Semiconductors`, `#Supply Chain`

---

<a id="item-tech-news-9"></a>
### [Google DeepMind 为 Gemini 部署专用密码分析防护与使用政策更新](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/) ⭐️ 7.0/10

Google DeepMind 宣布已开始为其最新的 Carbon 和 Neon Gemini 模型部署专用密码分析防护，旨在防止模型被用于削弱广泛使用的加密方案。同时，该公司更新了生成式 AI 禁止使用政策，明确限制减少计算复杂度类差距等行为。DeepMind 预计这些防护措施只会影响极少数特定请求，开发者仍可将代码迁移到后量子加密、进行安全审查，以及生成教学与数学证明。

hackernews · rbinv · 12月27日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51074534)

**「背景」** 随着大语言模型在代码生成和逻辑推理方面的能力提升，其在网络安全领域的双重用途引发了监管和安全担忧。此前美国相关机构于 12 月 2 日呼吁加快向后量子加密迁移，促使科技公司对密码学相关的模型输出实施更严格的政策和技术约束。

**「影响」** 使用 Gemini 进行高级算法复杂度和密码学研究的开发者可能会遇到误报或请求被拒的情况，尽管官方允许正常的后量子加密迁移和安全审查工作。

**「社区讨论」** 社区讨论集中在政策边界和误报率上，用户指出密码学研究本身就包含尝试破解现有方案以增强安全性的工作，并担忧禁止减少计算复杂度差距的规定可能演变成对寻找困难问题更优算法的普遍禁令。同时，也有评论认为 Gemini 在网络安全应用中的误报率相对较低。

**标签**: `#artificial intelligence`, `#cryptography`, `#security`, `#policy`, `#machine learning`

---

<a id="item-tech-news-10"></a>
### [Antigravity 开放云端部署功能，支持直接从对话发布应用](https://x.com/_mohansolo/status/2136898716070227969) ⭐️ 7.0/10

Google DeepMind 宣布所有 Antigravity 用户均可直接从聊天提示词远程部署应用至云端，无需在本地配置云端工具。符合条件的 Google AI Pro 或 Ultra 个人账号在免绑信用卡的情况下，最多可免费部署 10 个线上应用。用户在对话中描述需求后，系统会自动配置 Cloud Run、Firestore 与 Google 登录，并生成可分享的 HTTPS 链接。

telegram · zaihuapd · 12月27日 03:00

**「背景」** 在传统的云端应用部署流程中，开发者通常需要在本地手动安装并配置各种命令行工具、身份验证以及后端服务组件。AI 代理和聊天式编程界面的演进，使得从自然语言提示词直接生成并配置云端运行环境成为可能。

**「影响」** 使用符合条件的个人账号的开发者可以跳过复杂的本地环境搭建，直接将原型应用发布到线上并分享 HTTPS 链接。开发者在部署时需要注意免费额度上限以及自动生成的各项云服务配置。

**标签**: `#cloud computing`, `#artificial intelligence`, `#developer tools`, `#google cloud`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国前 11 月工业企业利润增长 14.8%](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 8.0/10

中国国家统计局 12 月 27 日公布的数据显示，2026 年前 11 个月全国规模以上工业企业利润同比增长 14.8%，利润总额达到 7.45 万亿元人民币，其中电子设备制造业利润同比激增 103.1%。

telegram · zaihuapd · 12月27日 04:27

**「背景」** 国家统计局表示，这一增长主要受人工智能相关设备持续需求的带动。

**「影响」** 电子设备制造等相关行业的企业因人工智能需求大增而实现了利润大幅增长。

**标签**: `#Industrial Profits`, `#Macroeconomics`, `#Electronics Manufacturing`, `#Artificial Intelligence`

---
{% endraw %}
