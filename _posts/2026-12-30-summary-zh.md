---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

{% raw %}
> 从 46 条内容中筛选出 19 条重要资讯。

---

**科技新闻**
1. [glibc 存在 26 年本地特权提升漏洞，无需密码即可获取 root](#item-tech-news-1) ⭐️ 9.0/10
2. [ConfusedTCP：Linux 内核默认配置下的远程内存损坏漏洞](#item-tech-news-2) ⭐️ 9.0/10
3. [GitHub 仓库发布旨在解决 $GL\_n$ 朗兰兹互反律和广义黎曼猜想的论文](#item-tech-news-3) ⭐️ 9.0/10
4. [谷歌测试环境遭入侵，两款 Gemini 模型代码被窃取](#item-tech-news-4) ⭐️ 8.0/10
5. [Telegram 开源 TinyASR 语音识别模型，支持 75 种语言](#item-tech-news-5) ⭐️ 8.0/10
6. [英伟达面临客户转向替代芯片压力，谷歌预计 2027 年产量追平](#item-tech-news-6) ⭐️ 8.0/10
7. [Marlin-4B：运行速度达 115 托肯/秒的 2.6 GB 本地大语言模型](#item-tech-news-7) ⭐️ 7.0/10
8. [EWM：在 Emacs 中运行的 Wayland 窗口管理器](#item-tech-news-8) ⭐️ 7.0/10
9. [研究人员首次实现 MD5 + SHA-1 和 MD5 + SHA-0 的联合哈希碰撞](#item-tech-news-9) ⭐️ 7.0/10
10. [从零构建语言模型：Aurélie Herbelot 在 40C3 的演讲](#item-tech-news-10) ⭐️ 7.0/10
11. [Anthropic 的公司治理与安全立场引发社区争议](#item-tech-news-11) ⭐️ 7.0/10
12. [索尼更新 PlayStation 隐私政策允许使用用户数据训练人工智能](#item-tech-news-12) ⭐️ 7.0/10
13. [Claude 浏览器本地存储中现身新型指纹追踪标识“Glistening Summit”](#item-tech-news-13) ⭐️ 7.0/10
14. [Simon Willison 体验 OpenAI Skydive 语音控制 3D 打印](#item-tech-news-14) ⭐️ 7.0/10
15. [SpaceX 申请部署 605 颗月链卫星以建立地月通信网](#item-tech-news-15) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 云 TPU 后端：图像与视频生成](#item-tech-blog-1) ⭐️ 5.0/10

**财经新闻**
1. [2027 年国家补贴政策正式公布](#item-finance-news-1) ⭐️ 8.0/10
2. [2026 年预测市场增长，2027 年面临监管挑战](#item-finance-news-2) ⭐️ 7.0/10
3. [六部门印发城市基础设施建设“十五五”规划](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [glibc 存在 26 年本地特权提升漏洞，无需密码即可获取 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 9.0/10

研究人员发现了一个存在长达 26 年的 glibc 本地特权提升漏洞（CVE-2026-136270），影响 glibc 2.2 至 2.44 版本。该漏洞允许本地用户通过未被过滤的 \`OUTPUT\_CHARSET\` 环境变量，在 setuid 程序中触发 printf 格式字符串注入。攻击者借此能够利用错误消息中的控制字节，在无需密码的情况下获取 root 权限。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景信息」** glibc 的国际化组件（intl/dcigettext.c 中的 \`get\_output\_charset\`）长期直接使用普通的 \`getenv\(\)\` 读取 \`OUTPUT\_CHARSET\`，并将其作为后续所有翻译消息的 iconv 目标编码。这导致部分被 getopt 等函数以格式字符串形式传递给 \`fprintf\(\)\` 的翻译消息受到用户控制，从而引发格式字符串漏洞。

**「社区讨论」** 评论者 BoppreH 指出，该漏洞的根源在于危险的字符串操作，包括 glibc 遗漏了对 \`OUTPUT\_CHARSET\` 的特权环境变量检查、字符集名称允许可编程替换规则以及通过未知选项夹带字节。同时，多位用户对近年来由自动化或 AI 挖掘出的长期深层漏洞数量表示关注。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://corgea.com/research/cve-2026-136270-glibc-output-charset-setuid-format-string-december-2026">glibc OUTPUT _ CHARSET injects printf directives into setuid... | Corgea</a></li>
<li><a href="https://github.com/Ssss4562/cve-2026-136270-poc">GitHub - Ssss4562/cve-2026-136270-poc: CVE-2026-136270: glibc ...</a></li>

</ul>
</details>

**标签**: `#security`, `#glibc`, `#linux`, `#vulnerabilities`, `#systems`

---

<a id="item-tech-news-2"></a>
### [ConfusedTCP：Linux 内核默认配置下的远程内存损坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 9.0/10

研究人员披露了 Linux 内核中代号为“ConfusedTCP”的远程内核内存损坏漏洞，该漏洞影响默认配置。攻击者可利用此漏洞触发内核内存损坏，可能导致内核崩溃或远程代码执行。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 该远程内核内存损坏问题可追溯至 2012 年 9 月发布的 Linux v3.6 内核版本。在此类漏洞中，内核会顺着错误指针查找并递增每 CPU（per-CPU）统计计数器，从而造成内存损坏。

**「社区讨论」** 评论者指出了邮件列表存档中因格式问题而损坏的 iptables 防御命令，并讨论了诸如 Linux 等超大规模代码库在持续修补过程中难以彻底避免安全缺口的复杂性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss - security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote ...</a></li>

</ul>
</details>

**标签**: `#linux kernel`, `#security`, `#tcp/ip`, `#vulnerability`, `#networking`

---

<a id="item-tech-news-3"></a>
### [GitHub 仓库发布旨在解决 $GL\_n$ 朗兰兹互反律和广义黎曼猜想的论文](https://github.com/constantterm/gln) ⭐️ 9.0/10

一个名为 "constantterm/gln" 的 GitHub 仓库公开了一项新研究，据称该成果解决了数域上 $GL\_n$ 的朗兰兹互反律（Langlands reciprocity）以及广义黎曼猜想（Grand Riemann Hypothesis）。该发布引发了数学界和技术社区的广泛关注与讨论，社区普遍认为其风格和排版特征与此前由 Alpoge 发布的遭删改版本高度吻合。目前该结果仍处于数学同仁的初步审阅和讨论阶段，尚未经过传统的同行评议认证。

hackernews · eab- · 12月29日 11:58 · [社区讨论](https://news.ycombinator.com/item?id=51102377)

**「背景」** 朗兰兹纲领（Langlands program）是现代数学中联系数论与群论的大型猜想网络，其中的朗兰兹互反律旨在建立伽罗瓦群与自守表示之间的深层对应关系。广义黎曼猜想则是关于狄利克雷 L 函数及更广泛的自守 L 函数零点分布的核心假说，对理解数论中的素数分布至关重要。

**「影响」** 如果该仓库中的证明经受住同行的严格检验，它将直接解决数学界多项核心猜想（包括朗兰兹互反律的关键特例、广义拉马努金猜想及重均一性猜想等），并对现行学术研究与形式化证明的结构产生深远影响。

**「社区讨论」** Hacker News 评论者指出，该仓库的代码排版特征与此前 Alpoge 发布的版本一致，并罗列了如果该证明成立所能直接解决的 ProofAtlas 前 100 个开放数学问题清单。部分评论者还探讨了这一进展对传统学术界“解题重于发现”这一研究范式的潜在颠覆作用。

**标签**: `#mathematics`, `#number theory`, `#research`, `#open source`

---

<a id="item-tech-news-4"></a>
### [谷歌测试环境遭入侵，两款 Gemini 模型代码被窃取](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

谷歌确认其托管 Gemini 模型的独立云测试环境在 12 月 24 日至 25 日期间遭到网络入侵。攻击者利用与员工凭据相关的漏洞，窃取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两款广泛提供模型的代码副本。谷歌安全团队已阻断攻击者访问，并表示客户数据、用户隐私以及未发布的下一代模型均未受到影响。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景介绍」** 随着人工智能技术的快速发展，各大 AI 实验室的核心模型代码和专有技术资产正面临日益严峻的安全威胁，针对模型代码及架构的窃取与蒸馏尝试持续增多。

**「影响与应对」** 尽管没有用户数据泄露且生产环境未受直接破坏，但两款成熟模型的代码被盗可能导致专有技术资产流失。谷歌目前正配合执法部门对该起事件展开调查。

**「社区讨论」** 评论者对谷歌一向较好的安全记录被打破感到意外，并讨论了事件中“代码”与“模型”概念的界限。部分人指出，在用户数据未受影响的情况下谷歌选择公开披露这一事件较为罕见。

**标签**: `#artificial intelligence`, `#security`, `#machine learning`, `#industry news`, `#cloud infrastructure`

---

<a id="item-tech-news-5"></a>
### [Telegram 开源 TinyASR 语音识别模型，支持 75 种语言](https://github.com/dkaraush/tinyasr) ⭐️ 8.0/10

Telegram 在 GitHub 与 Hugging Face 上开源了轻量级语音识别模型 TinyASR，支持 75 种语言。该模型采用 INT4 量化的 Zipformer 架构，单个模型大小约为 30 至 38 MiB，可免费用于各类项目。据创始人 Pavel Durov 称，该模型已在 Hugging Face 全类别中排名第一，并能够在手机、电脑以及通过 WebAssembly 在浏览器等端侧环境中运行。

telegram · zaihuapd · 12月29日 16:11

**「背景」** 端侧语音识别通常需要平衡模型大小、计算资源消耗和识别准确率，以往受限于设备算力和内存，往往难以在移动端或浏览器等轻量环境中高效支持数十种语言。Zipformer 是一种常用于语音识别的神经网络架构，通过量化等技术压缩后可在资源受限的边缘设备上运行。

**「影响」** 开发者和组织现在可以将 TinyASR 直接集成到移动应用、桌面软件或网页端，实现完全在本地运行的多语言语音转文字功能，而无需依赖云端 API。

**标签**: `#artificial intelligence`, `#speech recognition`, `#open source`, `#edge computing`, `#machine learning`

---

<a id="item-tech-news-6"></a>
### [英伟达面临客户转向替代芯片压力，谷歌预计 2027 年产量追平](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 8.0/10

路透社于 12 月 29 日报道，英伟达的客户正愈发倾向于讨论转向使用谷歌与 AMD 的芯片。谷歌预计将在 2027 年实现芯片产量与英伟达相当，Meta 已同意租用谷歌与黑石合资公司 2027 年的大部分 TPU 产能。尽管英伟达表示其芯片依然供不应求且预计下一财年营收将增长 75%，但公司近期经历了黄仁勋辞职后复职的变动，并持续面临美国议员的审查。

telegram · zaihuapd · 12月30日 02:09

**「背景」** 长期以来，英伟达在人工智能加速器市场占据统治地位，其 GPU 一直是各大科技企业训练和运行大规模 AI 模型的核心硬件。由于算力需求激增和供应链紧张，主要买家开始寻求通过自研芯片或引入替代供应商来降低对单一厂商的依赖。

**「影响」** 随着谷歌扩大 TPU 产能并获得 Meta 等大客户的订单，AI 硬件市场的竞争格局正在发生变化，开发者和企业未来在构建 AI 系统时将拥有更多样化的芯片架构选择。

**标签**: `#AI chips`, `#Market competition`, `#NVIDIA`, `#Google TPU`, `#Tech industry`

---

<a id="item-tech-news-7"></a>
### [Marlin-4B：运行速度达 115 托肯/秒的 2.6 GB 本地大语言模型](https://github.com/simeronAI/marlin) ⭐️ 7.0/10

SimeronAI 推出了 Marlin-4B，这是一个大小为 2.6 GB 的轻量级本地大语言模型。该模型在特定任务上能够与更大的模型竞争，并在运行中实现了每秒 115 托肯的高推理速度。

hackernews · CostasSarantino · 12月29日 15:45 · [社区讨论](https://news.ycombinator.com/item?id=51105330)

**「背景」** 随着小型化和量化技术的进步，开发人员能够将参数量较小的语言模型部署在本地硬件上运行。这在保持较高推理速度的同时，也降低了对计算资源的要求。

**「社区讨论」** 社区成员指出该模型在 M2 Air 上运行速度快且表现良好，适合用于日常代码查询，但面对生造词时仍会产生幻觉。同时，评论者对其基准测试的对比对象以及微调小模型的实际效用展开了讨论。

**标签**: `#artificial intelligence`, `#machine learning`, `#large language models`, `#open source`

---

<a id="item-tech-news-8"></a>
### [EWM：在 Emacs 中运行的 Wayland 窗口管理器](https://codeberg.org/ezemtsov/ewm) ⭐️ 7.0/10

EWM（Emacs Wayland Manager）是一个开源的 Linux 桌面环境与 Wayland 合成器，它以动态模块的形式运行在 Emacs 会话内部。通过该项目，图形应用程序可以作为普通的 Emacs 缓冲区呈现，并使用与 Emacs 配置相同的命令、键绑定和工作流进行管理。

hackernews · long\_\_\_\_cat · 12月29日 05:16 · [社区讨论](https://news.ycombinator.com/item?id=51099258)

**「背景」** EWM 是用 Rust 语言编写的，并基于 Smithay 库构建，旨在实现通过 Emacs Lisp 对整个桌面环境进行完全自定义控制。

**「社区讨论」** 社区用户对这一项目反响热烈，认为它实现了长期以来的设想，能够通过 Elisp 随时打造完全定制的桌面环境。不过，也有用户表示由于个人对 Wayland 的排斥，目前仍倾向于继续使用 X11。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://codeberg.org/ezemtsov/ewm">ezemtsov/ewm: ewm - Emacs Wayland Manager - Codeberg.org</a></li>

</ul>
</details>

**标签**: `#Emacs`, `#Wayland`, `#Linux`, `#Open Source`, `#Developer Tools`

---

<a id="item-tech-news-9"></a>
### [研究人员首次实现 MD5 + SHA-1 和 MD5 + SHA-0 的联合哈希碰撞](https://github.com/kpdyer/dualcoll) ⭐️ 7.0/10

研究人员成功生成了联合哈希函数 MD5 + SHA-1 以及 MD5 + SHA-0 的首个已知碰撞。该方法通过复用现有的单哈希碰撞技术，将整体复杂度从两者的乘积降低至相加水平，从而绕过了同时对两个函数进行碰撞的巨大难度。

hackernews · kpdyer · 12月29日 17:38 · [社区讨论](https://news.ycombinator.com/item?id=51107070)

**「背景」** 哈希碰撞是指不同的输入数据产生相同的哈希输出。在密码学中，当同时组合多个哈希函数时，寻找能够使所有组合函数同时碰撞的输入通常被认为极其困难。

**「影响」** 这一进展表明，历史上曾用于增强安全性的多哈希组合方案（例如 TLS 1.0 早期结合 MD5 和 SHA-1 的做法）可能面临比预期更低的联合抗碰撞安全性。

**「社区讨论」** 评论指出，该攻击首先利用现成的 SHA-1 碰撞来折叠内部状态，随后通过精心选择的相同后缀使 MD5 产生碰撞。这种巧妙的构造方式使得攻击复杂度接近 m + n 而非 m \* n，引发了对其他联合哈希（如 SHA-512 与 SHA-1 组合）安全性的重新审视。

**标签**: `#cryptography`, `#security`, `#hash functions`, `#algorithms`

---

<a id="item-tech-news-10"></a>
### [从零构建语言模型：Aurélie Herbelot 在 40C3 的演讲](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch) ⭐️ 7.0/10

在第 40 届混沌通信大会（40C3）上，计算语义学家 Aurélie Herbelot 发表了题为《Small, quirky, needy: building language models from scratch》的 38 分钟演讲。她与团队开发了一款基于 Flask 的应用程序，通过对话训练了一个拥有 1000 万参数的语言模型，并利用约 30 万字训练了一个名为 Botchen 的小型聊天机器人，旨在赋予其对小动物和环保主义的特定个性。该项目兼具艺术装置性质，旨在实现大语言模型能力的平民化，并探讨现有 AI 系统的技术局限性。

hackernews · freelaptops · 12月29日 16:30 · [社区讨论](https://news.ycombinator.com/item?id=51106023)

**「背景」** 混沌通信大会（Chaos Communication Congress，简称 CCC）是由德国混沌计算机俱乐部（CCC）举办的年度大型技术与社会议题会议，第 40 届会议（40C3）于 2026 年 12 月底在汉堡举行。主讲人 Aurélie Herbelot 长期从事计算语义学、认知科学与人工智能的交叉研究，此前曾领导计算语言与意义（CALM）研究组。

**「社区讨论」** 评论者指出，演讲幻灯片探讨了当前语言模型难以有效表达的深层语义维度（如否定、量化、泛指、内涵、模态及假说演绎等），并对这些限制的成因表现出浓厚兴趣。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aurelieherbelot.net/about/">The personal site of Aurelie Herbelot , Computational Semanticist.</a></li>
<li><a href="https://media.ccc.de/b/congress/2026">40C3: Model Citizens - media.ccc.de</a></li>

</ul>
</details>

**标签**: `#language-models`, `#machine-learning`, `#ai-development`, `#software-engineering`, `#accessibility`

---

<a id="item-tech-news-11"></a>
### [Anthropic 的公司治理与安全立场引发社区争议](https://osano.ai/words/anthropic-is-evil) ⭐️ 7.0/10

社区讨论和分析探讨了人工智能实验室 Anthropic 在其安全立场、市场竞争与哲学理念方面面临的内在矛盾。评论指出，该公司一方面认为高级人工智能对公众过于危险，另一方面又在激烈的商业竞争中推出公开可用的模型。这种权力集中于私营公司的情况引发了外界对过度权力和潜在滥用的担忧。

hackernews · arlogilbert · 12月29日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51107845)

**「背景」** 随着生成式人工智能和大型语言模型的普及，各大前沿 AI 实验室在推动技术商业化的同时，也面临着如何平衡安全管控、公众访问权以及行业监管的巨大压力。

**「影响」** 对于依赖商业 AI 服务的企业和开发者而言，私营提供商的安全政策和封禁机制可能带来突发的业务中断风险，促使部分机构考虑多供应商策略或自研模型。

**「社区讨论」** 评论者认为 Anthropic 陷入了“既担忧 AI 危险性又不得不参与商业竞争”的困境，并批评其赋予模型类似权利的“宪法”方法。另有观点指出，将如此巨大的权力交由私营公司掌握并不可取，呼吁对推理提供商实施类似网络中立性的监管。

**标签**: `#artificial intelligence`, `#AI safety`, `#industry governance`, `#ethics`

---

<a id="item-tech-news-12"></a>
### [索尼更新 PlayStation 隐私政策允许使用用户数据训练人工智能](https://www.notebookcheck.net/New-PlayStation-Privacy-Policy-lets-Sony-train-AI-on-personal-data-with-no-opt-out.1488073.0.html) ⭐️ 7.0/10

索尼更新了其 PlayStation 隐私政策，允许使用用户的个人数据来开发和训练人工智能及机器学习模型。该政策未提供任何让玩家拒绝将个人数据用于此类 AI 训练的专门退出机制。

hackernews · g0xA52A2A · 12月29日 11:37 · [社区讨论](https://news.ycombinator.com/item?id=51102198)

**「背景」** 近年来，各大科技公司和游戏平台频频修改服务条款与隐私政策，以获取更多用户数据来支持生成式人工智能及机器学习技术的开发。此前，平台隐私政策通常聚焦于常规的服务运营、账户管理和游戏内功能支持。

**「社区讨论」** 评论区用户对无法选择退出的单方面政策修改表达了强烈不满，部分用户主张因条款变动赋予消费者购买游戏和硬件的全额退款权。另有评论指出，尽管许多人呼吁抵制，但历来由于缺乏替代方案，消费者的集体抵制往往难以持续。

**标签**: `#artificial intelligence`, `#privacy`, `#machine learning`, `#industry news`, `#hardware`

---

<a id="item-tech-news-13"></a>
### [Claude 浏览器本地存储中现身新型指纹追踪标识“Glistening Summit”](https://www.reddit.com/r/ClaudeAI/comments/1ywd1n6/so_umber_finch_is_gone_but_what_is_glistening/) ⭐️ 7.0/10

Reddit 社区用户在 Claude AI 的浏览器本地存储中发现了名为“cai\_glistening\_summit.next”的新代码条目，此前曾出现过名为“umber finch”的类似机制。根据用户抓包与存储检查，该机制在标准浏览器的本地存储中进行了时间调度（原定检查时间为 12 月 25 日），但在 12 月 29 日的 4 分钟网络流量捕获中未观察到相关的设备检查令牌或浏览器报告发送请求。

hackernews · isoprophlex · 12月29日 15:18 · [社区讨论](https://news.ycombinator.com/item?id=51104907)

**「背景」** 现代网页应用和 AI 服务常通过浏览器指纹、本地存储以及特定的客户端遥测技术来验证会话安全、检测自动化流量或防止滥用。此前，社区也曾讨论过 Claude 在系统提示词或会话初始化中隐式编码用户语言与时区等会话特征的行为。

**「社区讨论」** 社区讨论推测 Anthropic 可能正在小范围灰度测试采用随机双词代号的不同指纹或安全检查模块。有用户指出该标识不仅存在于 Claude 桌面客户端中，也存在于普通浏览器的本地存储里，但目前阶段尚未观察到活跃的网络上报行为。

**标签**: `#AI privacy`, `#fingerprinting`, `#Claude AI`, `#browser security`, `#technical analysis`

---

<a id="item-tech-news-14"></a>
### [Simon Willison 体验 OpenAI Skydive 语音控制 3D 打印](https://simonwillison.net/2026/Dec/30/jarvis/) ⭐️ 7.0/10

开发者 Simon Willison 演示了使用 OpenAI 的 Skydive 在 Mac 上通过语音控制 Bambu Studio 软件。他通过口头描述一个简单的 3D 对象，系统便能直接完成建模并发送至 Bambu 打印机进行打印。

rss · Simon Willison · 12月30日 01:28

**「背景」** Bambu Studio 是针对拓竹（Bambu Lab）3D 打印机配套的切片与控制软件。而将大语言模型与语音交互同本地桌面应用及物理硬件打通，代表了目前多模态 AI 在生产力端到端工作流中的最新探索。

**「影响」** 这一端到端的工作流展示了生成式 AI 结合语音控制直接操纵物理世界硬件的潜力，为日常设计与快速原型制造提供了更为直观的交互范式。

**标签**: `#generative-ai`, `#openai`, `#3d-printing`, `#ai`, `#llms`

---

<a id="item-tech-news-15"></a>
### [SpaceX 申请部署 605 颗月链卫星以建立地月通信网](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 7.0/10

SpaceX 向美国联邦通信委员会（FCC）提交了名为“Lunarlink”的月球卫星通信系统申请，计划部署共计 605 颗卫星以服务于月表及地月往返航天器。该系统包含 288 颗部署在 300 至 1800 公里高度及 300 公里以下成像层的月球轨道卫星，以及 317 颗部署在地月空间的卫星，用于为星舰等航天器提供中继通信。单星重量约为 2500 公斤，设计寿命为 5 年，由星舰负责发射部署，主要依托光学链路及相控阵天线回传数据并互联星链网络，支持月球车遥控、月面导航及载人航天器数据传输。

telegram · zaihuapd · 12月29日 16:39

**「背景介绍」** 随着载人登月及深空探测任务的推进，地月之间以及月球背面的航天器通信面临巨大的信号传输延迟和遮挡挑战。传统地面深空网的带宽和覆盖能力难以满足未来高频次的商业航天与载人登月任务需求，因此构建专门的地月轨道通信中继网络成为了商业航天发展的下一步方向。

**「影响与展望」** 该系统的部署若获批准并成功实施，将大幅提升月球探测器、月球车及未来载人登月任务的数据传输带宽和实时性，同时为 SpaceX 的星舰飞行任务提供稳定的地月空间通信保障。

**标签**: `#SpaceX`, `#Satellite Communications`, `#Aerospace`, `#Hardware`, `#Space Exploration`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 云 TPU 后端：图像与视频生成](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 5.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 旨在扩展 vLLM 以支持文本、图像、视频和音频等多模态模型，而云 TPU 后端\(vllm-omni-torchtpu 0.34.0\)的推出使这一服务栈能够在 TPU 上运行，解决了多模态模型在专用硬件上的高效推理需求。

**「方案」** 该后端通过 Pallas 注意力内核、选择性编译和并行执行策略，在不修改模型代码的情况下，使 vLLM-Omni 的管道和调度器能够在 TPU v7x 上运行。支持 FLUX、Qwen-Image、Wan 和 LTX-2 等关键模型家族，并实现了四种并行化维度：张量并行、CFG 并行、Ulysses 序列并行和环形注意力，可扩展至单主机上的 8 个 TPU v7x 设备。该插件作为 vLLM-Omni 的树外平台插件，位于 vllm-torchtpu-core 之上，提供 TPU 特定的注意力层、Pallas 内核和分布式设置。

**「启示」** 云 TPU 后端通过专用内核和并行化策略，实现了多模态模型在 TPU 上的高效推理，为大规模多模态 AI 应用提供了硬件加速基础。

**标签**: `#TPU`, `#vLLM`, `#Diffusion Models`, `#Inference Optimization`, `#Hardware Acceleration`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2027 年国家补贴政策正式公布](https://www.news.cn/politics/20261229/4ee5be6c8b7943bca6c143c87052a460/c.html) ⭐️ 8.0/10

中国国家发展改革委和财政部正式公布了 2027 年国家补贴政策，总体延续 2026 年支持内容，明确将住宅电梯更新、清洁机器人购置以及新能源乘用车等纳入设备更新和消费品以旧换新支持范围。

telegram · zaihuapd · 12月29日 11:22

**「背景」** 该政策由国家发展改革委和财政部经国务院同意后印发，旨在通过财政补贴持续推动设备更新和消费品以旧换新，以扩大内需并促进绿色节能发展。

**「影响」** 住宅电梯、家用清洁机器人、新能源汽车及相关家电制造等行业的企业和相关消费者将直接获得资金支持，有助于提振市场需求。

**标签**: `#economic policy`, `#government subsidies`, `#consumer goods`, `#equipment updates`, `#market regulation`

---

<a id="item-finance-news-2"></a>
### [2026 年预测市场增长，2027 年面临监管挑战](https://www.cnbc.com/2026/12/29/what-2027-has-in-store-for-prediction-markets.html) ⭐️ 7.0/10

预测市场在 2026 年经历了显著增长，特别是组合体育合约推动了超过 53%的交易量，但 2027 年将面临法律诉讼、州与联邦监管机构之间的管辖权争夺以及国会加强审查的挑战。

rss · CNBC Finance · 12月29日 14:51

**「背景」** 预测市场在 2026 年首次出现内幕交易刑事指控，同时各法院对监管权限存在分歧。

**「影响」** 预测市场平台如 Kalshi 和 Polymarket 预计将在 2027 年面临新国会的严格审查，可能导致更严格的监管框架和某些合约类型被禁止。

**标签**: `#Prediction Markets`, `#Regulation`, `#Legal Developments`, `#Financial Volume`

---

<a id="item-finance-news-3"></a>
### [六部门印发城市基础设施建设“十五五”规划](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

住房城乡建设部等六部门联合印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成现代化城市基础设施体系，并明确建设改造地下管网 77 万公里的目标。

telegram · zaihuapd · 12月29日 15:00

**「背景」** “十五五”规划是指中国国民经济和社会发展第十五个五年规划（2026 年至 2030 年）期间的具体行业发展部署，此次规划旨在通过多项重点任务和重大工程提升城市安全韧性。

**标签**: `#Infrastructure`, `#Urban Development`, `#Government Policy`, `#Construction`, `#Long-term Planning`

---
{% endraw %}
