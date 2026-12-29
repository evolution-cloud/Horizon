---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

{% raw %}
> 从 45 条内容中筛选出 19 条重要资讯。

---

**科技新闻**
1. [Linux 手册页因缺乏资金支持而停止维护](#item-tech-news-1) ⭐️ 9.0/10
2. [莫里斯蠕虫原始源代码在 38 年后被成功恢复](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic 从 Claude 桌面端移除反欺诈测试](#item-tech-news-3) ⭐️ 8.0/10
4. [Ansible 官方注册表 Ansible Galaxy 遭严重安全入侵](#item-tech-news-4) ⭐️ 8.0/10
5. [OpenSSH 10.7 发布：安全更新与后量子密码支持](#item-tech-news-5) ⭐️ 8.0/10
6. [Starlink 用户终端黑客攻防技术解析](#item-tech-news-6) ⭐️ 8.0/10
7. [FastAPI 现已内置支持由 FastMCP 驱动的 MCP 协议](#item-tech-news-7) ⭐️ 8.0/10
8. [中国首部人工智能法草案提请全国人大常委会审议](#item-tech-news-8) ⭐️ 8.0/10
9. [Cacti 存在严重漏洞 特定 nginx 配置下可免登录创建管理员账户](#item-tech-news-9) ⭐️ 8.0/10
10. [OpenAI 推出在 iPhone 上直接构建并预览 iOS 应用功能](#item-tech-news-10) ⭐️ 8.0/10
11. [深入 DeepSeek 工程师的内心世界](#item-tech-news-11) ⭐️ 7.0/10
12. [AI 象棋系统性能与局限分析](#item-tech-news-12) ⭐️ 7.0/10
13. [杰弗里·辛顿主张禁止开源模型权重以防范 AI 灾难](#item-tech-news-13) ⭐️ 7.0/10
14. [宇树开源 Dex5-S 灵巧手转笔与视觉遥操作技能](#item-tech-news-14) ⭐️ 7.0/10

**科技博客**
1. [vime v0.4.0：跨硬件平台的高性能与可靠强化学习训练](#item-tech-blog-1) ⭐️ 9.0/10
2. [vLLM-Omni 实现 MAGI-2 开源最大 MoE 扩散模型首日支持](#item-tech-blog-2) ⭐️ 8.0/10

**财经新闻**
1. [2026 年金融市场盘点](#item-finance-news-1) ⭐️ 8.0/10
2. [特朗普称美联储为美国最大敌人并呼吁降息](#item-finance-news-2) ⭐️ 8.0/10
3. [美国国防部将长鑫存储移出黑名单](#item-finance-news-3) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Linux 手册页因缺乏资金支持而停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 9.0/10

Linux man-pages（手册页）项目因缺乏资金支持而已停止维护。这一核心文档资源的停更引发了技术社区的广泛关注与担忧。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Linux man-pages 项目为整个类 Unix 操作系统生态系统提供核心的命令行工具和系统调用参考文档，长期以来一直是开发者不可或缺的基础工具。

**「社区讨论」** 评论区对该项目的停更表示惋惜，并讨论了当前技术文档编写面临的行业压力及 AI 在文档生成中的局限性。有评论者指出，AI 工具生成的文档质量参差不齐且需要大量人工校准，无法完全替代人类编写的系统性技术文档。

**标签**: `#linux`, `#open source`, `#documentation`, `#operating systems`

---

<a id="item-tech-news-2"></a>
### [莫里斯蠕虫原始源代码在 38 年后被成功恢复](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 8.0/10

研究人员在时隔 38 年后成功恢复并公开了 1988 年莫里斯蠕虫（Morris Worm）的原始源代码。此前，研究人员只能依靠逆向工程、反编译或事后分析报告来研究该恶意软件，而此次发布使公众得以直接审视其原始代码。

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**「背景介绍」** 1988 年 11 月，由罗珀特·塔潘·莫里斯编写的莫里斯蠕虫在互联网上大规模爆发，感染了当时全球相当一部分基于 VAX 和 Sun 架构的 Unix 系统，成为计算机历史上首个引起广泛关注的网络蠕虫事件。

**「影响与意义」** 这一源代码的公开为计算机安全史和软件工程研究提供了珍贵的一手历史资料，使研究人员能够彻底厘清该传奇恶意软件的技术实现细节。

**「社区讨论」** 社区用户分享了原始代码的存档链接，并对其获取来源及作者是否与罗伯特·莫里斯本人进行了直接联系展开了讨论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://runtimewire.com/article/researcher-says-he-recovered-the-morris-worm-s-original-code-after-38-years">Researcher says he recovered the Morris Worm&#x27;s original code ...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#software history`, `#computer systems`, `#open source`

---

<a id="item-tech-news-3"></a>
### [Anthropic 从 Claude 桌面端移除反欺诈测试](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) ⭐️ 8.0/10

Anthropic 宣布从 Claude 桌面端中移除一项反欺诈测试。该测试曾在 12 月 15 日至 27 日期间在不到 10% 的免费版、Pro、Max 和 Ultra 账户上运行，Anthropic 表示正在删除测试期间收集的数据。

hackernews · matthieu\_bl · 12月29日 01:18 · [社区讨论](https://news.ycombinator.com/item?id=51097445)

**「背景」** 此前，Claude 桌面端被发现在用户不知情的情况下执行了隐藏设备检查，引发了社区关于数据收集隐私与安全实践的广泛关注和激烈讨论。

**「影响」** 受此事件影响，部分用户对桌面端软件的信任度降低，并开始考虑转向本地运行的大语言模型或其他替代方案。

**「社区讨论」** 评论区对 Anthropic 未能提前在隐私政策中说明该测试、且缺少公开道歉表示不满，同时也有声音将其与常规的软件遥测进行对比讨论。

**标签**: `#artificial intelligence`, `#security`, `#privacy`, `#software engineering`, `#industry news`

---

<a id="item-tech-news-4"></a>
### [Ansible 官方注册表 Ansible Galaxy 遭严重安全入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible 官方注册表 Ansible Galaxy 遭到严重安全入侵，攻击者利用零日漏洞攻陷了生产基础设施。自 12 月 7 日起通过直接下载、镜像或缓存获取过集合的用户，需要验证其下载内容完整性。社区领导层已启动应急响应程序，且相关服务已中断超过 24 小时。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是一个广泛使用的官方社区注册表，用于托管和分发自动化项目的集合与角色。此次入侵源于攻击者利用零日漏洞攻陷了该服务的生产基础设施，引发了对软件供应链安全的担忧。

**「影响」** 依赖 Ansible Galaxy 获取自动化集合的组织和开发者面临恶意代码注入的供应链风险，必须立即检查并验证自 12 月 7 日以来安装的所有集合与角色的完整性。

**「社区讨论」** 有评论者指出，软件包管理器仓库目前正处于极高风险之中，并分享了如何在 Ansible 论坛上检查系统上已安装集合、版本及来源的方法。另有讨论认为生成式 AI 正在改变攻击面，促使开发者重新评估自托管服务的安全性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://news.ycombinator.com/item?id=51079983">Ansible Galaxy down over 24 hours, no ETA for recovery | Hacker News</a></li>

</ul>
</details>

**标签**: `#security`, `#ansible`, `#devops`, `#supply-chain`, `#infrastructure`

---

<a id="item-tech-news-5"></a>
### [OpenSSH 10.7 发布：安全更新与后量子密码支持](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 于 2026 年 12 月 28 日发布，包含大量安全修复和错误更新，并首次应对量子密码学挑战。该版本将新生成密钥的默认类型从 Ed25519 更改为基于 NIST P-384 曲线的 ECDSA，并添加了结合 ECDSA P-384 签名和证书的后量子复合 ML-DSA-87 算法。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景信息」** OpenSSH 是广泛使用的安全远程登录和网络工具套件，自 1999 年以来一直是网络基础设施的关键组件。自 9.0 版本（2022 年 4 月）以来，OpenSSH 已默认提供后量子密钥交换算法，最初通过 sntrup761x25519-sha512 算法实现。

**「影响」** 此次更新解决了客户端、服务器和文件传输工具中的多个安全漏洞，提高了系统整体安全性，同时为未来量子计算时代的密码学挑战做好准备。

**「社区讨论」** 社区讨论中，OneManHorde 对移除压缩层表示支持，认为这符合关注点分离原则；而 yayachiken 则询问关于 ECDSA 和 nonce 重用的问题，以及是否需要特定的操作指导，如确保虚拟机使用 virtio-rng 等。

**标签**: `#OpenSSH`, `#Security`, `#Cryptography`, `#Networking`, `#Infrastructure`

---

<a id="item-tech-news-6"></a>
### [Starlink 用户终端黑客攻防技术解析](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

研究人员在第 40 届混沌通信大会（40C3）上展示了针对 SpaceX Starlink 用户终端（即 Dishy）的全链条漏洞利用技术，可通过本地网络访问获取未授权的根权限。根据相关报道与社区讨论，SpaceX 在漏洞报告当日便进行了修复，修补了 TFTP 守护进程中的漏洞，并向研究人员支付了 10 万美元赏金。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** 第 40 届混沌通信大会（40C3）于 2026 年 12 月 27 日至 30 日在汉堡举行，是欧洲规模最大的年度黑客大会，由混沌计算机俱乐部（CCC）及志愿者共同组织。

**「影响」** TU Wien 研究人员演示的 Starlink 终端完整漏洞利用链表明，通过本地网络即可实现对终端的攻陷，而 SpaceX 随后迅速发布了固件修复并推进了整体安全栈的加固。

**「社区讨论」** 评论者对 SpaceX 极高的响应速度表示赞赏，指出该公司在漏洞报告的同一天就完成了修复，并邀请研究人员协助加固后续的安全防御体系，这与许多物联网厂商的迟缓反应形成了鲜明对比。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/infos/">40th Chaos Communication Congress Infos</a></li>
<li><a href="https://cryptobriefing.com/spacex-patches-starlink-terminal-exploit/">SpaceX patched Starlink terminal exploit months before ...</a></li>
<li><a href="https://windowsforum.com/news/starlink-terminal-takeover-cve-2026-90478-fixed-in-firmware-2026-02-25-local-access-required.458891/">Starlink Terminal Takeover: CVE-2026-90478 Fixed in Firmware ...</a></li>

</ul>
</details>

**标签**: `#hardware hacking`, `#security vulnerability`, `#starlink`, `#embedded systems`, `#computer systems`

---

<a id="item-tech-news-7"></a>
### [FastAPI 现已内置支持由 FastMCP 驱动的 MCP 协议](https://fastapi.tiangolo.com/tutorial/mcp/) ⭐️ 8.0/10

FastAPI 现已正式支持模型上下文协议（MCP），通过集成 FastMCP 允许 AI 模型直接将 FastAPI 应用作为工具进行交互。该更新将 FastMCP 依赖项打包进 FastAPI 中，使已在使用该框架和 FastMCP 的开发者能够直接利用框架进行版本管理。不过用户需要注意，原有的 FastAPI 全局依赖项与身份验证机制并不会自动应用到 MCP 工具中。

hackernews · tiangolo · 12月28日 12:43 · [社区讨论](https://news.ycombinator.com/item?id=51086720)

**「背景」** Model Context Protocol（MCP）是一种旨在帮助 AI 模型与外部数据源和工具进行交互的客户端-服务器协议。FastAPI 是一个用于构建 API 的现代、高性能的 Python Web 框架。

**「影响」** 开发者在将 FastAPI 应用通过 MCP 暴露给 AI 客户端时，必须手动为 MCP 工具实现独立的身份验证和权限控制，以避免全局依赖失效带来的安全隐患。

**「社区讨论」** 评论者对这一集成表示欢迎，但普遍对其安全性表达了强烈担忧。多位用户指出，FastAPI 原有的依赖项注入和身份验证无法直接保护 MCP 工具，可能会给不了解这一机制的开发者带来严重的安全隐患。

**标签**: `#FastAPI`, `#MCP`, `#AI Integration`, `#Web Frameworks`, `#Security`

---

<a id="item-tech-news-8"></a>
### [中国首部人工智能法草案提请全国人大常委会审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

《中华人民共和国人工智能法（草案）》于 12 月 28 日提请十四届全国人大常委会第二十六次会议进行初次审议。该草案共 6 章 81 条，从人工智能的发展、治理、国际合作等方面作出规定，并为各行业的应用发展预留了制度空间。草案明确要求统筹发展与安全，建立人工智能协调机制、覆盖全生命周期的安全风险防治体系、分级分类治理机制以及动态适应的监管体系，同时对不履行安全义务等违法行为明确了法律责任。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 近年来，随着生成式人工智能和大语言模型等技术的快速普及，人工智能在给各行各业带来机遇的同时，也引发了数据安全、算法歧视、虚假信息及伦理治理等方面的挑战。此前，中国已出台《生成式人工智能服务管理暂行办法》及多项算法与深度合成管理规定，逐步推进针对特定技术环节的监管规则。

**「影响」** 随着人工智能法进入立法审议程序，国内从事人工智能研发、部署及应用的各类企业和机构未来将面临更加明确的合规要求，需要在技术全生命周期中落实分级分类安全风险防治与监管义务。

**标签**: `#artificial intelligence`, `#regulation`, `#ai policy`, `#governance`, `#china`

---

<a id="item-tech-news-9"></a>
### [Cacti 存在严重漏洞 特定 nginx 配置下可免登录创建管理员账户](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

网络监控工具 Cacti 被曝出一个评分高达 9.8 的严重安全漏洞（跟踪编号为 GHSA-qpc4-4j9q-wc9g），受影响版本涵盖 1.2.0 至 1.2.31。当 nginx 未先检查文件是否存在便直接将请求交由 PHP-FPM 处理时，攻击者可利用此漏洞在无需登录的情况下创建永久管理员账户。目前该漏洞尚无官方修复版本，但概念验证代码已被公开。

telegram · zaihuapd · 12月28日 13:57

**「背景信息」** Cacti 是一款广泛使用的开源网络监控和图表绘制工具，通常与 Web 服务器和 PHP 环境配合部署。当 Web 服务器对静态文件和动态脚本的路由配置不当时，常会引发路径解析或未授权访问等安全风险。

**「影响与建议」** 使用受影响版本的管理员应立即检查并加固服务器配置，建议限制网络访问、为 nginx 中的 PHP 处理块添加文件存在性检查，或者将 PHP 的 cgi.fix\_pathinfo 设置为 0，同时密切审查现有系统账户及 SNMP 字符串。

**标签**: `#security`, `#vulnerability`, `#cacti`, `#nginx`, `#sysadmin`

---

<a id="item-tech-news-10"></a>
### [OpenAI 推出在 iPhone 上直接构建并预览 iOS 应用功能](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 8.0/10

OpenAI Developers 于 12 月 28 日宣布，用户现可在 iPhone 上通过 Codex Cloud 直接构建并预览 iOS 应用，无需配置本地 Xcode 环境。用户只需在端侧通过对话描述需求，即可在界面旁实时查看预览效果并进行迭代。在官方演示中，输入修改指令后，模型自动更新了相关 Swift 代码并新增了应用内交互按钮。

telegram · zaihuapd · 12月29日 02:35

**「背景」** 传统的 iOS 应用开发通常需要开发者在 Mac 电脑上安装并配置庞大的 Xcode 集成开发环境，用于编写代码、编译以及模拟器预览。OpenAI 的此项功能利用云端基础设施承担了构建与运行负载，从而将应用开发流程延伸到了移动端设备上。

**「影响」** 移动端开发者和非专业用户无需依赖本地 Mac 设备与复杂的 Xcode 配置，即可直接在 iPhone 上通过自然语言交互快速原型化、构建和测试 iOS 应用。

**标签**: `#Artificial Intelligence`, `#Software Engineering`, `#iOS Development`, `#Developer Tools`

---

<a id="item-tech-news-11"></a>
### [深入 DeepSeek 工程师的内心世界](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) ⭐️ 7.0/10

一篇广受关注的深度文章从内部视角展现了一名 DeepSeek 工程师的心理状态，引发了关于其思想底色与行业影响的讨论。该文展现了身处当前地缘政治与技术竞争背景下的从业者视角。

hackernews · airhangerf15 · 12月28日 19:51 · [社区讨论](https://news.ycombinator.com/item?id=51093131)

**「背景」** 随着 DeepSeek 等机构在人工智能领域的快速崛起，中国 AI 工程师群体的日常工作状态与心态受到了全球技术社区的密切关注。

**「社区讨论」** 社区读者对文章的语调和翻译准确性展开了热烈讨论。部分评论指出，英文翻译中存在对原文色彩的淡化，例如将原意中带有幻觉性质的“人类黄金时代的错觉”译为了更积极的表达。

**标签**: `#artificial intelligence`, `#deepseek`, `#industry trends`, `#machine learning`

---

<a id="item-tech-news-12"></a>
### [AI 象棋系统性能与局限分析](https://alexandershov.github.io/playing-chess-with-astra-and-fable/) ⭐️ 7.0/10

AI 象棋系统在 2026 年取得显著进步，部分 LLM 的 ELO 评分已超过 2000，展现出更强的棋力。然而，这些系统仍存在局限性，如频繁出现非法移动，且知识提取效率明显低于人类棋手。GothamChess 组织的聊天机器人锦标赛显示，从 2025 年到 2026 年，AI 象棋能力有明显提升。

hackernews · NigelTufnel · 12月28日 08:31 · [社区讨论](https://news.ycombinator.com/item?id=51083908)

**「背景」** AI 象棋系统基于大型语言模型\(LLM\)技术，通过学习大量棋局和书籍来提高棋力。这些系统在 2025 年还相对较弱，但到 2026 年已有显著进步，部分模型已达到较高水平。

**「影响」** AI 象棋系统的改进展示了 LLM 在特定领域应用的能力提升，但仍存在知识提取效率低于人类的问题，这提示 AI 学习机制需要进一步优化以减少非法移动并提高学习效率。

**「社区讨论」** 社区讨论指出，AI 虽然学习了比人类棋手多 100 倍的棋局和书籍，但表现仍不如人类，且非法移动频率更高，这引发了关于 AI 学习效率与人类学习机制差异的深入讨论。

**标签**: `#AI`, `#Machine Learning`, `#LLM`, `#Chess`, `#AI Capabilities`

---

<a id="item-tech-news-13"></a>
### [杰弗里·辛顿主张禁止开源模型权重以防范 AI 灾难](https://thenextweb.com/news/geoffrey-hinton-ai-chernobyl-2027-open-weights-ban) ⭐️ 7.0/10

人工智能先驱杰弗里·辛顿在采访中表示，强大的 AI 模型可能在 2027 年引发类似切尔诺贝利的灾难，并主张禁止发布最新、最强前沿模型的开源权重。这一言论引发了科技界对 AI 安全、地缘政治以及开源技术监管的激烈讨论。

hackernews · baddash · 12月28日 16:47 · [社区讨论](https://news.ycombinator.com/item?id=51090253)

**「背景」** 杰弗里·辛顿在接受媒体采访时公开警告称，人工智能技术存在极端的生存与安全风险，并呼吁大型 AI 公司在模型发布前进行彻底测试，同时对更强大的新型模型实施开源权重禁令。

**「社区讨论」** 社区评论对该提议展开了争论。支持者担忧生物武器等极端风险，而反对者则认为禁止开源权重无法阻止非法使用，反而会限制合法用途，并使权力过度集中于中美等少数大国和巨头手中。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://opentools.ai/news/geoffrey-hinton-ai-chernobyl-2027-open-weights-ban">Hinton warns of an AI Chernobyl in 2027 | OpenTools</a></li>
<li><a href="https://thenextweb.com/news/geoffrey-hinton-ai-chernobyl-2027-open-weights-ban">Hinton fears an AI ‘Chernobyl’ in 2027 and wants open weights ...</a></li>
<li><a href="https://traictory.com/news/2026-12-29-hinton-abc-chernobyl-2027-open-weights">Hinton tells ABC an AI Chernobyl could arrive in 2027, and ...</a></li>

</ul>
</details>

**标签**: `#artificial intelligence`, `#open source`, `#ai safety`, `#geopolitics`, `#policy`

---

<a id="item-tech-news-14"></a>
### [宇树开源 Dex5-S 灵巧手转笔与视觉遥操作技能](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 7.0/10

12 月 28 日，宇树在 X 宣布完全开源 Dex5-S 灵巧手的转笔和视觉遥操作两项技能，相关代码已托管至 GitHub。演示显示，其视觉遥操作通过摄像头捕捉手部骨架实时映射至 22 自由度机器手，反馈延迟为 2 至 3 毫秒，并支持校准、暂停、录制及切换摄像头等功能。

telegram · zaihuapd · 12月28日 13:37

**「背景」** 灵巧手遥操作与精细操作控制长期以来是具身智能和机器人研究的难点，高自由度映射和低延迟交互对软硬件协同提出了较高要求。

**「影响」** 相关研究人员和开发者可以直接获取 Dex5-S 的转笔和遥操作代码资源，用于降低具身智能手部精细控制算法的开发与测试门槛。

**标签**: `#robotics`, `#open source`, `#hardware`, `#artificial intelligence`, `#computer vision`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vime v0.4.0：跨硬件平台的高性能与可靠强化学习训练](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 9.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 在大语言模型的强化学习训练中，随着模型与集群规模的不断扩大，传统的同步训练架构常常面临 rollout 调度瓶颈、高昂的权重同步开销以及训练与推理环境不一致等挑战，导致整体训练效率受限。

**「方案」** vime v0.4.0 引入了多项关键技术以优化端到端强化学习训练循环。在分布式 rollout 方面，通过基于 Ray 的完全异步 rollout 将任务调度与样本过滤分摊至多节点，并借助 PipelineRL 在权重同步期间暂停解码以保留 KV 缓存，使 rollout 耗时显著下降。在权重更新机制上，它利用稀疏增量同步（Sparse Delta Updates）对比分片并仅传输变更值，大幅缩减了同步负载与时间。此外，该版本支持 DSpark 与 EAGLE3 等草稿模型的在线训练，使其能随策略演进而动态调整，从而提升投机解码的接受率与生成吞吐量。为保障训练可靠性，vime 还提供了 Weight Checker 与 Trace Replay 等一致性诊断工具，并增强了异构硬件（如升腾 NPU 与 AMD ROCm）的统一工作流支持。

**「启示」** vime v0.4.0 的实践表明，通过解耦 rollout 与训练调度、精细化优化权重增量传输以及引入在线投机解码与一致性诊断，能够有效打破大规模强化学习训练的性能与可靠性瓶颈。

**标签**: `#distributed systems`, `#reinforcement learning`, `#inference optimization`, `#speculative decoding`, `#hardware acceleration`

---

<a id="item-tech-blog-2"></a>
### [vLLM-Omni 实现 MAGI-2 开源最大 MoE 扩散模型首日支持](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** vLLM-Omni 推出了对 Sand.ai 482B 参数多模态扩散模型 MAGI-2 的首日支持。该模型能够同时生成视频与立体声音频，但由于其庞大的参数规模和复杂的 mixture-of-experts \(MoE\) 架构，在硬件内存开销和分布式执行效率上面临严峻挑战。

**「方案」** 作者与 vLLM-Omni 团队通过多种系统级优化方案来应对大规模部署挑战。首先，利用 FlashInfer 路由优化将 MoE 专家权重从 BF16 切换至 NVFP4 量化，在 B300 集群上将峰值显存占用大幅降低，同时生成时间基本保持不变。其次，采用 8 路 Ulysses 序列并行与 all-to-all 通信拓扑，将激活值在专家选择前后进行高效传输，确保每个 worker 能够独立处理其分配的路由头和专家。此外，针对大序列注意力开销，引入了 Sol-Attn 块级近似机制，在长视频生成中显著提升了注意力运算速度，并通过分布式层级卸载（DLO）与计算流水线重叠来隐藏权重传输延迟。

**「启示」** 该实践证明了通过定制化量化、通信拓扑与注意力优化，可以在保持多模态生成质量的同时，大幅降低超大规模 MoE 扩散模型的服务显存门槛。

**标签**: `#vLLM`, `#MoE`, `#Diffusion Models`, `#Quantization`, `#Distributed Systems`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2026 年金融市场盘点](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 8.0/10

2026 年华尔街经历了动荡的一年，其中标普 500 指数在 10 月 6 日创下 7,818.93 点的收盘纪录，美联储则在 9 月重新恢复加息，将基准夜间借贷利率上调至 4.00%至 4.25%的区间。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 这一年里，人工智能投资热潮面临高额支出与估值考验，伊朗战争导致经由霍尔木兹海峡的航运交通骤降，通货膨胀率也持续高于美联储设定的 2%目标。

**「影响」** 能源供应受阻推高了原油与燃料价格，美国汽油价格在 3 月下旬跃升至每加仑 3.98 美元，加剧了市场的通胀担忧。

**标签**: `#stock market`, `#monetary policy`, `#oil and gas`, `#artificial intelligence`, `#economy`

---

<a id="item-finance-news-2"></a>
### [特朗普称美联储为美国最大敌人并呼吁降息](https://www.cnbc.com/2026/12/28/trump-fed-rates-inflation-warsh.html) ⭐️ 8.0/10

美国总统唐纳德·特朗普在社交媒体上将美联储称为美国“最危险的敌人”，并再次施压要求降低利率，此前美联储在 2026 年 12 月的会议上将基准利率上调至 4%至 4.25%的区间。

rss · CNBC Finance · 12月28日 14:33

**「背景」** 美联储作为美国的中央银行，负责通过制定货币政策来管理利率和控制通货膨胀，其决策独立于白宫以避免短期政治干扰。截至 2026 年 11 月，美国通货膨胀率为 3.7%，高于美联储设定的 2%的目标水平。

**「影响」** 总统与中央银行之间的公开冲突引发了市场对美联储政策独立性以及未来借贷成本走向的担忧。

**标签**: `#Federal Reserve`, `#Interest Rates`, `#Monetary Policy`, `#Economy`

---

<a id="item-finance-news-3"></a>
### [美国国防部将长鑫存储移出黑名单](https://public-inspection.federalregister.gov/2026-26493.pdf) ⭐️ 8.0/10

美国国防部决定将长鑫存储（CXMT）从“中国军事企业”名单中移除，相关通知于 2026 年 12 月 29 日刊登在《联邦公报》上。

telegram · zaihuapd · 12月29日 01:50

**「背景」** 国防部表示，此次移除是为遵循美国法院在另一起涉及中国企业诉讼案中的判决，但并不妨碍未来以其他理由重新列入。

**「影响」** 长鑫存储作为中国主要的半导体存储芯片企业之一，此次政策调整缓解了其面临的监管压力并影响相关技术贸易。

**标签**: `#semiconductors`, `#US-China relations`, `#regulatory policy`, `#CXMT`

---
{% endraw %}
