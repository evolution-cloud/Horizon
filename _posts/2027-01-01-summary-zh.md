---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

{% raw %}
> 从 30 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [SpaceX Super Intelligence 发布 Grok 5 测试版](#item-tech-news-1) ⭐️ 8.0/10
2. [报告称 ChatGPT 桌面版关闭隐私开关仍上传代码](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic 承认无意中将用户聊天标题与位置数据共享给反欺诈供应商](#item-tech-news-3) ⭐️ 8.0/10
4. [微软发布 TRELLIS.3 统一三维生成模型](#item-tech-news-4) ⭐️ 7.0/10
5. [Unkernel：将真实 Linux 内核编译至 WebAssembly 的新项目](#item-tech-news-5) ⭐️ 7.0/10
6. [Atlas 650E 单卡解码吞吐突破 5,000 tokens/s](#item-tech-news-6) ⭐️ 7.0/10
7. [特斯拉公开演示第三代 Optimus 机器人自主踢足球、抬沙发](#item-tech-news-7) ⭐️ 7.0/10

**科技博客**
1. [大型科技公司的道德迷宫](#item-tech-blog-1) ⭐️ 8.0/10

**财经新闻**
1. [OpenAI 三季度运营亏损 135 亿美元并计划 2027 年上半年上市](#item-finance-news-1) ⭐️ 7.0/10
2. [比亚迪 2026 年销量创新高](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [SpaceX Super Intelligence 发布 Grok 5 测试版](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

SpaceX Super Intelligence 于 2027 年 12 月 31 日推出 Grok 5 测试版，该模型在 22 万块 NVIDIA GPU 上训练 11 天，采用新 C++栈构建。测试期间 API 价格五折，标准价为每百万输入 token 2 美元、输出 6 美元、缓存 0.2 美元，并大幅提高用量上限。公司称其在 SpaceX 与特斯拉工程基准中超过所有公开模型，在 Grok Bot 中首条回复快约 60%。

telegram · zaihuapd · 1月1日 01:11

**「背景」** Grok 系列是 SpaceX Super Intelligence 开发的大型语言模型，此前已有多个版本发布。此次 Grok 5 测试版代表了公司在 AI 模型训练基础设施上的重大升级，使用了大规模 GPU 集群和新的技术栈。

**「影响」** 开发者和企业用户可通过申请加入测试版体验 Grok 5 的性能提升，特别是在需要快速响应的应用场景中。新模型可能对现有 AI 服务提供商构成竞争压力，特别是在工程基准测试领域。

**标签**: `#Artificial Intelligence`, `#Machine Learning`, `#Large Language Models`, `#Hardware`, `#Industry News`

---

<a id="item-tech-news-2"></a>
### [报告称 ChatGPT 桌面版关闭隐私开关仍上传代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

Mooth 的安全报告显示，在关闭训练和遥测开关后，ChatGPT 桌面版 macOS 客户端（版本 26.1218.102019）仍会将本地仓库的代码改动及未被 .gitignore 排除的文件以明文上传，单次最多可达 1 MiB。反编译与抓包分析表明，该事件触发时会发送名为 codex\_turn\_diff\_event 的事件，且未对敏感信息进行过滤。作者建议在处理敏感仓库时改用命令行版本。

telegram · zaihuapd · 1月1日 01:59

**「背景」** 桌面端 AI 辅助编程工具通常需要读取本地代码库上下文来提供补全或对话功能，因此厂商通常会提供隐私开关供用户限制遥测和数据收集。然而，此类客户端应用在实际运行中的数据传输行为往往需要通过逆向工程和抓包来进行独立验证。

**「影响」** 使用 ChatGPT 桌面版的开发人员即使关闭了隐私和遥测开关，仍可能面临本地未提交代码及敏感信息泄露的风险。建议开发人员在涉及机密或敏感代码库时暂停使用该桌面客户端，改用命令行工具或确保严格隔离。

**标签**: `#Artificial Intelligence`, `#Security &amp; Privacy`, `#Software Engineering`, `#Developer Tools`

---

<a id="item-tech-news-3"></a>
### [Anthropic 承认无意中将用户聊天标题与位置数据共享给反欺诈供应商](https://x.com/AnthropicAI/status/2138823726552809906) ⭐️ 8.0/10

Anthropic 更新支持页面承认，由于数据处理错误，其在 2024 年 6 月至 2026 年 12 月期间无意中将 Claude 网页版和桌面版等用户的聊天、项目及 Artifacts 标题以及部分移动设备位置数据发送给外部反欺诈供应商 Sift。受影响范围涵盖 Claude 网页版、桌面版及 Claude Code 等，API 入口未受影响，移动端用户需升级至 1.260709 或更高版本。Anthropic 首席技术官 Rahul Patil 就近期披露的隐私事件公开道歉，承诺发布隐私工作原则、全面审查供应商合作关系并增加安全投入。

telegram · zaihuapd · 1月1日 03:23

**「背景」** 企业在集成第三方反欺诈和安全服务时，通常需要向供应商传输设备或环境特征以识别恶意流量。在此事件中，由于数据处理配置失误，系统错误地将包含了用户隐私信息的聊天标题与位置数据一同发送给了供应商。

**「影响」** 使用 Claude 移动端的用户需要升级到 1.260709 或更高版本以应用修复，而 Sift 正在配合 Anthropic 从其系统中删除已收集的相关数据。

**标签**: `#Privacy`, `#Security`, `#Anthropic`, `#Claude`, `#AI Industry`

---

<a id="item-tech-news-4"></a>
### [微软发布 TRELLIS.3 统一三维生成模型](https://microsoft.github.io/TRELLIS.3/) ⭐️ 7.0/10

微软推出了 TRELLIS.3，这是一个专为智能体时代打造的统一三维生成模型。根据项目页面显示，该模型允许创作者和智能体在推理时组合几何操作。目前该项目尚未公开模型权重。

hackernews · lasajar · 1月1日 17:06 · [社区讨论](https://news.ycombinator.com/item?id=51148915)

**「背景信息」** 微软此前曾开发采用结构化三维潜在表示（SLAT）的 TRELLIS 模型，用于支持高质量、多功能的三维资产生成。

**「社区讨论」** 社区开发者指出该项目目前暂未发布权重。部分开发者在游戏制作中尝试过类似的三维生成模型，认为它们虽然方便制作静态资产，但在动画制作、多边形数量控制以及避免风格同质化方面仍面临一定局限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/microsoft/TRELLIS.3">GitHub - microsoft / TRELLIS . 3 · GitHub</a></li>
<li><a href="https://microsoft.github.io/TRELLIS/">TRELLIS : Structured 3 D Latents for Scalable and Versatile...</a></li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#3d generation`, `#machine learning`, `#computer graphics`, `#game development`

---

<a id="item-tech-news-5"></a>
### [Unkernel：将真实 Linux 内核编译至 WebAssembly 的新项目](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Pooya Parsa 推出了开源项目 unkernel，它将真实的 Linux 内核编译为 WebAssembly，并通过 WASM 运行时直接处理系统调用。与通过模拟完整计算机来实现的方案不同，该项目提供了一种更小、更快的机制，并已通过 unkernel-rs 在 Rust 和 Python 中支持 Wasmtime 引擎，能够运行 Linux 7.3.4 微虚拟机。

rss · Simon Willison · 12月31日 23:47

**「背景」** 过去在浏览器或 WebAssembly 中运行 Linux 通常依赖于 v86 等模拟器，这些工具需要模拟一整台计算机硬件。相比之下，将内核直接编译为 WebAssembly 并由运行时处理系统调用，绕过了传统整机模拟的开销。

**「影响」** 开发者现在可以使用 unkernel-rs 结合 Wasmtime 在 Python 或 Rust 环境中快速启动 Linux 微虚拟机。此外，该项目也被应用于 Cloudflare Durable Objects 等场景中，用于低成本运行完整的 Linux 环境。

**标签**: `#WebAssembly`, `#Linux Kernel`, `#Open Source`, `#Sandboxing`, `#Systems Programming`

---

<a id="item-tech-news-6"></a>
### [Atlas 650E 单卡解码吞吐突破 5,000 tokens/s](https://mp.weixin.qq.com/s/4dKyhn3-nrFmnqk6weLQLw) ⭐️ 7.0/10

华为计算于 12 月 31 日宣布，Atlas 650E 基于 vLLM-Ascend v0.35.0rc POC，成功部署并优化了 DeepSeek-V4.1-Flash 模型。在双机 16 卡、128K 上下文的实测环境中，单卡纯解码输出突破 5,000 tokens/s，平均单字时延低至 8.1 ms。与 vLLM-Ascend v0.34.0rc 相比，纯解码吞吐提升 61.7%，端到端吞吐提升 44.6%，测试采用预填充与解码分离的 1P1D 架构。

telegram · zaihuapd · 1月1日 04:25

**「背景」** vLLM-Ascend 是华为针对其 Ascend 硬件平台优化的 LLM 推理引擎，采用预填充与解码分离的架构设计，专门用于提高大语言模型在华为 Atlas 硬件上的推理性能。DeepSeek-V4.1-Flash 是一款大语言模型，需要高效的硬件和软件支持才能实现最佳性能。

**「影响」** 这一性能突破将使企业和研究机构能够在 Atlas 650E 硬件上以更高效率部署大语言模型，显著降低推理延迟并提高处理能力，为需要实时响应的 AI 应用场景提供更强算力支持。

**标签**: `#Artificial Intelligence`, `#Hardware`, `#Machine Learning`, `#Computer Systems`

---

<a id="item-tech-news-7"></a>
### [特斯拉公开演示第三代 Optimus 机器人自主踢足球、抬沙发](https://x.com/Tesla/status/2138675713834365309) ⭐️ 7.0/10

特斯拉于 2026 年 12 月 31 日首次公开演示第三代 Optus 人形机器人，展示了其 1v1 踢足球和配合抬起三人座大沙发的自主能力。所有动作均由机器人依靠机载摄像头和本地 AI 算力自主完成，无需人工远程操控。马斯克预计该机器人将于 2027 年底开始向外部企业客户交付，加州弗里蒙特工厂已于 2026 年 10 月启动早期生产。

telegram · zaihuapd · 1月1日 05:58

**「背景」** Optimus 是特斯拉开发的人形机器人项目，此前已发布过两代原型。此次演示标志着该机器人从实验室原型向实际应用的重要进展，展示了其在复杂任务执行和自主决策方面的能力提升。

**「影响」** 此次演示为人形机器人在实际场景中的应用提供了有力证据，特别是展示了其在需要协调和力量的任务中的表现，这可能加速工业和服务业对类似自主机器人的采用，并推动相关 AI 和机器人技术的发展。

**标签**: `#robotics`, `#artificial intelligence`, `#hardware`, `#tesla`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [大型科技公司的道德迷宫](https://seangoedecke.com/moral-mazes/) ⭐️ 8.0/10

rss · Sean Goedecke · 1月1日 00:00

**「背景」** 罗伯特·杰克尔（Robert Jackall）在其著作《道德迷宫》中剖析了大型企业内部的激励机制与权力动态。作者认为，理解科技公司等现代职场不能仅凭“商业伦理”的理想主义视角，而必须正视组织运转的现实规律。

**「方案」** 作者指出，职场的核心法则依然是满足直属上级的期望并为其吸收风险。在官僚体制中，细节和责任总是被向下推卸，而信用则向上集中，这要求高级工程师在面对技术不确定性时必须主动承担风险。同时，企业内部充满着作为“企业黑话”的润滑剂和道德妥协，建立彼此的信任与舒适感对于在组织中生存至关重要。杰克尔的社会学观察表明，这种复杂的政治动态并不是现代科技公司所独有的病态，而是大规模人类协作的普遍特征。

**「启示」** 只要存在大规模的人类协作，复杂的组织迷宫就不可避免。无论如何看待这些职场现实，深入理解并正视大型科技公司背后的运行动力，总能让身处其中的从业者受益。

**标签**: `#organizational-dynamics`, `#corporate-culture`, `#career-advice`, `#sociology-of-work`, `#management`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [OpenAI 三季度运营亏损 135 亿美元并计划 2027 年上半年上市](https://247wallst.com/investing/2026/12/30/openai-lost-more-money-in-3-months-than-anthropic-has-in-its-entire-history-and-it-still-wants-to-go-public/) ⭐️ 7.0/10

人工智能企业 OpenAI 在第三季度录得 135 亿美元的运营亏损（包含股权激励支出），并仍计划在 2027 年上半年进行首次公开募股（IPO）。

telegram · zaihuapd · 1月1日 04:56

**「背景」** 这家尚未上市的私营企业财务数据来源于媒体报道且未经审计，公司此前已在 2026 年 6 月秘密提交了上市文件。

**标签**: `#OpenAI`, `#IPO`, `#Financials`, `#Artificial Intelligence`

---

<a id="item-finance-news-2"></a>
### [比亚迪 2026 年销量创新高](https://m.weibo.cn/detail/5382604012653379) ⭐️ 7.0/10

比亚迪公布 2026 年累计销量创下超过 460.5 万辆的历史新高，同比增长 0.073%，其中海外销量达到约 185.3 万辆，同比增长 76.5%。

telegram · zaihuapd · 1月1日 11:44

**「背景」** 作为新能源汽车制造商，比亚迪在 2026 年初曾将海外销售目标从 130 万辆上调至 180 万辆，最终实际成绩略超预期，并蝉联全球新能源汽车销量冠军。

**「影响」** 海外市场的强劲增长进一步推动了中国新能源汽车品牌在全球市场的份额扩张。

**标签**: `#BYD`, `#Automotive Industry`, `#EVs`, `#Sales Data`, `#Global Markets`

---
{% endraw %}
