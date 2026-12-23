---
layout: default
title: "Horizon Summary: 2026-12-23 (ZH)"
date: 2026-12-23
lang: zh
---

> 从 35 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [用常规 Rust 性能超越优化后的 CUDA](#item-tech-news-1) ⭐️ 8.0/10
2. [数学家王虹获 2027 年露丝·利特尔·萨特奖](#item-tech-news-2) ⭐️ 8.0/10
3. [Shellvetica：在字体文件中实现的响应式 Shell 环境](#item-tech-news-3) ⭐️ 7.0/10
4. [Anthropic 内部 AI 生成代码比例接近 100%](#item-tech-news-4) ⭐️ 7.0/10
5. [Using OpenTelemetry Traces in Datasette to fix slow SQL \(Datasette Advent Day 22\)](#item-tech-news-5) ⭐️ 7.0/10

**科技博客**
1. [vLLM Day-0 Serving and Optimization for GLM-5.4](#item-tech-blog-1) ⭐️ 9.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [用常规 Rust 性能超越优化后的 CUDA](https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/) ⭐️ 8.0/10

一篇技术文章探讨了如何利用普通的 Rust 语言与可移植 SIMD（portable SIMD），通过将 GPU 线程束（warp）视为 CPU 向量单元来匹配甚至超越优化后的 CUDA 性能。该方法采用与传统 CUDA“线程即 SIMT 通道”模型不同的思路，使编程模型更加直观。不过，Rust 版本目前仍依赖 nightly 编译器的 \#\!\[feature\(portable\_simd\)\] 特性。

hackernews · solaarphunk · 12月23日 16:29 · [社区讨论](https://news.ycombinator.com/item?id=51025260)

**「背景」** 此前，VectorWare 曾报道其使用常规 Rust 代码（运行在其 GPU 原生运行时上）在特定硬件上击败了手调优的 CUDA Smith-Waterman 算法。

**「社区讨论」** 评论者指出，该方法的关键在于认识到 GPU 线程束本质上就是 CPU 向量单元。有读者通过将代码移植到标准 C++26 的 std::simd 进行测试，发现 C++ 版本和 Rust 版本速度相当（约为 5.0 至 5.8 秒），但 C++ 在标准化方面更具优势，而 Rust 版本仍受限于 nightly 频道。

<details><summary>参考链接</summary>
<ul>
<li>VectorWare beats hand-tuned CUDA Smith-Waterman by 18% with ordinary Rust | LavX News</li>

</ul>
</details>

**标签**: `#Rust`, `#CUDA`, `#SIMD`, `#Hardware`, `#Performance`

---

<a id="item-tech-news-2"></a>
### [数学家王虹获 2027 年露丝·利特尔·萨特奖](https://www.ams.org/news?news_id=7731) ⭐️ 8.0/10

美国数学学会近日宣布，将 2027 年露丝·利特尔·萨特奖授予中国数学家王虹，以表彰她在调和分析和几何测度论领域的杰出贡献。此次获奖主要基于她与约书亚·扎尔共同解决了三维挂谷猜想并在 2025 年发表相关证明论文。王虹此前已于今年 7 月获得菲尔兹奖。

telegram · zaihuapd · 12月23日 03:01

**「背景」** 露丝·利特尔·萨特奖由美国数学学会设立，专门表彰在过去六年数学研究中做出杰出贡献的女性数学家。挂谷猜想自 1917 年提出以来，一直是数学界长期未解的重要问题。

**标签**: `#mathematics`, `#research`, `#awards`, `#harmonic analysis`

---

<a id="item-tech-news-3"></a>
### [Shellvetica：在字体文件中实现的响应式 Shell 环境](https://eieio.games/shellvetica/) ⭐️ 7.0/10

开发者 samwho 推出了 Shellvetica 项目，这是一个在字体文件中实现功能性且具备响应式数据模型的创意技术项目。用户可以在该环境中输入命令，并且在修改前文内容时，输出结果会立即实时更新。该项目展示了极高的技术创造力，无需依赖 HarfBuzz 或 WebAssembly 即可在字体层面运作。

hackernews · samwho · 12月23日 17:13 · [社区讨论](https://news.ycombinator.com/item?id=51025885)

**「背景」** TrueType 等现代字体文件格式本质上支持复杂的表结构与布局规则，能够通过排版引擎执行高级逻辑和条件处理。这种字体内部的可编程特性为实现非常规的文本渲染与交互实验提供了基础。

**「社区讨论」** 评论者对该项目的极高创造力表示赞叹，并讨论了其特殊的命令行用法与状态跟踪机制，指出在注意换行符等细节后单行命令可以正常运行。也有评论者将其与在字体中运行大语言模型的 llama.ttf 等项目进行了类比。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51025885">Shellvetica | Hacker News</a></li>
<li><a href="https://dzen.ru/b/aywPi3pg7k3v5cK9">Shellvetica превращает обычный шрифт в командную... | Дзен</a></li>

</ul>
</details>

**标签**: `#fonts`, `#shell`, `#creative coding`, `#reactivity`

---

<a id="item-tech-news-4"></a>
### [Anthropic 内部 AI 生成代码比例接近 100%](https://simonwillison.net/2026/Dec/23/boris-cherny/) ⭐️ 7.0/10

Anthropic 的 Boris Cherny 表示，自 2025 年 2 月 Claude Code 发布以来，Anthropic 内部合并代码中由 AI 生成的比例从最初的个位数迅速增长，目前已接近 100%。他本人已经超过一年没有亲手编写过代码。此外，由于开发迭代速度极快，团队已经放弃了传统的六个月长期产品路线图，转而专注于改进迭代流程。

rss · Simon Willison · 12月23日 10:29

**「背景」** Claude Code 是 Anthropic 推出的 AI 编码助手工具，旨在协助开发者自动化执行代码编写和合并等软件开发任务。

**标签**: `#artificial intelligence`, `#software engineering`, `#code generation`, `#industry trends`

---

<a id="item-tech-news-5"></a>
### [Using OpenTelemetry Traces in Datasette to fix slow SQL \(Datasette Advent Day 22\)](https://simonwillison.net/2026/Dec/22/opentelemetry-traces/) ⭐️ 7.0/10

Alex Garcia demonstrates how to use OpenTelemetry support in Datasette along with local and exporter plugins to debug and fix a slow SQL query on a large dataset.

rss · Simon Willison · 12月22日 23:58

**标签**: `#OpenTelemetry`, `#Datasette`, `#SQL Performance`, `#Observability`, `#Software Engineering`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM Day-0 Serving and Optimization for GLM-5.4](https://vllm.ai/blog/2026-12-23-glm54-day0) ⭐️ 9.0/10

rss · vLLM Blog · 12月23日 00:00

**「背景」** Z.ai 的 GLM-5.4 是一款包含 754B 总参数、约 32B 激活参数以及 1M 上下文窗口的多模态 MoE 模型，其核心挑战在于解码器中间 28 层需要运行两次，导致每处理一个 Token 实际需执行 106 层计算。传统的推理框架难以高效支撑这种复杂的循环解码结构以及高并发下的长文本需求。

**「方案」** vLLM 通过将 78 个存储层展开为 106 个执行槽位来实现 Day-0 支持，其中第二轮循环复用第一轮的权重和 Top-k 选择，同时引入双库稀疏注意力机制，使后序循环层仅需维护 128 个 Token 的滑动窗口 KV 缓存。在 NVIDIA Blackwell 硬件上，框架采用专门的 TP 解码内核、PCP×DCP 长文本预填充分配以及 DFlash2 投机解码来大幅降低延迟；而在 AMD Instinct MI350 与华为升腾平台上，则分别通过 AITER 后端和 HiSparse 等定制化方案适配了量化稀疏注意力、MoE 路径及 KV 缓存格式，实现了跨硬件的高效推理。

**「启示」** 通过对循环解码架构的精细化槽位调度与多硬件加速适配，vLLM 成功在复杂的大型 MoE 模型上实现了高性能、高并发的 Day-0 服务支持。

**标签**: `#vLLM`, `#Model Architecture`, `#Inference Optimization`, `#Hardware Acceleration`, `#Sparse Attention`

---