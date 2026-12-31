---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

{% raw %}
> 从 42 条内容中筛选出 15 条重要资讯。

---

**科技新闻**
1. [美国五机构呼吁加速后量子密码迁移，NIST 公布禁用时间表](#item-tech-news-1) ⭐️ 8.0/10
2. [Ladybird 浏览器现已推出 Windows 阿尔法版](#item-tech-news-2) ⭐️ 8.0/10
3. [汽车 L2 辅助驾驶首个强制性国标 2027 年起实施](#item-tech-news-3) ⭐️ 8.0/10
4. [终端用户指纹识别：转义序列与延迟如何泄露隐私](#item-tech-news-4) ⭐️ 7.0/10
5. [Beeping Busy Beaver 函数新纪录：BBB\(3, 3\) 突破 10 ↑↑↑ 3](#item-tech-news-5) ⭐️ 7.0/10
6. [海伦·托纳质疑谷歌是否遭窃取模型权重](#item-tech-news-6) ⭐️ 7.0/10
7. [阿里发布 Qwen-Audio-4 系列语音模型，TTS 获两项全球第一](#item-tech-news-7) ⭐️ 7.0/10
8. [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](#item-tech-news-8) ⭐️ 7.0/10
9. [小米发布 Xiaomi-Robotics-2 具身模型并实现连续作业 20 小时](#item-tech-news-9) ⭐️ 7.0/10
10. [RTX 40 系显卡迎来免费开核工具 nv-uefi-unlocker](#item-tech-news-10) ⭐️ 7.0/10

**财经新闻**
1. [美联储会议纪要显示未来或将进一步加息](#item-finance-news-1) ⭐️ 9.0/10
2. [甲骨文拟借款百亿美元采购博通芯片并租给 OpenAI](#item-finance-news-2) ⭐️ 8.0/10
3. [市场监管总局发布外卖补贴规范十条](#item-finance-news-3) ⭐️ 8.0/10
4. [淘宝闪购与美团因违规各被罚款 200 万元](#item-finance-news-4) ⭐️ 7.0/10
5. [工信部与市场监管总局赴车企督导优化账期](#item-finance-news-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [美国五机构呼吁加速后量子密码迁移，NIST 公布禁用时间表](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

美国五家政府机构于 12 月 30 日发布联合声明，呼吁加速向后量子密码迁移。美国国家标准与技术研究院（NIST）同日更新指南，宣布小于 384 位的椭圆曲线算法现已弃用，并将于 2027 年 12 月 31 日后正式禁用。此外，DSA、部分 Diffie-Hellman 组和配对密码被指最脆弱需立即缓解，而 RSA 等算法计划在 2028 年底后弃用并在 2032 年底后全面禁用。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景介绍」** 随着量子计算技术的潜在发展，传统公钥密码算法（如 RSA 和特定椭圆曲线算法）面临被未来量子计算机破解的风险。为了确保长期信息安全，国际密码学界和标准机构正在推动向抵抗量子攻击的后量子密码算法过渡。

**「影响与建议」** 依赖传统加密算法的组织和开发人员必须开始盘点资产并规划升级路径，以在 2027 年和 2028 年的最后期限前完成对脆弱曲线和算法的替换。

**「社区讨论」** 评论区讨论了此次更新与以往公告的区别，部分用户认为新指南给出了更具体、更激进的算法淘汰时间线，但也有人对面对快速变化的技术环境时政策周期的长短存疑。

**标签**: `#cybersecurity`, `#cryptography`, `#post-quantum`, `#nist`, `#security`

---

<a id="item-tech-news-2"></a>
### [Ladybird 浏览器现已推出 Windows 阿尔法版](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

独立浏览器引擎 Ladybird 推出了适用于 Windows 的阿尔法（Alpha）版本。该浏览器从零开始构建，不基于 Chromium 或 WebKit，并承诺不包含默认搜索交易或加密货币代币等用户变现形式。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 最初作为 SerenityOS 操作系统的配套项目开发，随后发展成为一个独立的跨平台浏览器引擎项目，旨在为现代网页提供一种全新的、不依赖三大主流内核（Blink、Webkit、Gecko）的渲染选择。

**「影响」** Windows 阿尔法版本的发布使更广泛的桌面用户和开发者能够在 Windows 平台上测试和评估该独立引擎的性能与兼容性。

**「社区讨论」** 社区用户对该浏览器的独立性与隐私表现表示赞赏，并测试了其内存占用情况，指出其在打开多个重度网站后内存能迅速释放。同时，也有用户关注到它作为嵌入式渲染后端在终端图形框架中的应用潜力。

**标签**: `#browsers`, `#software engineering`, `#open source`, `#windows`

---

<a id="item-tech-news-3"></a>
### [汽车 L2 辅助驾驶首个强制性国标 2027 年起实施](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 8.0/10

中国国家市场监督管理总局于 12 月 30 日宣布，《智能网联汽车 组合驾驶辅助系统安全要求》（GB 47955—2026）强制性国家标准将于 2027 年 1 月 1 日起正式实施。该标准是中国首个针对 L2 级组合驾驶辅助的强制性国标，按功能将系统划分为基础单车道、基础多车道和领航驾驶辅助三类。同时，标准对驾驶员状态检测与人机交互作出了明确规定，划定了驾驶员与系统的责任边界，并将施工区域识别、环岛通行等典型国内道路场景纳入试验场景，并设定了数据记录要求。

telegram · zaihuapd · 12月30日 13:38

**「背景」** 在此之前，中国汽车 L2 级辅助驾驶系统主要依据行业标准或企业标准进行开发与测试，缺乏统一且具法律约束力的国家强制性安全规范。随着智能网联汽车的快速普及，市场对明确责任边界、统一安全技术基线的需求日益迫切。

**「影响」** 汽车制造商和相关软件开发商必须在 2027 年 1 月 1 日新标准实施前，对 L2 级组合驾驶辅助系统进行技术升级与合规整改，以满足分类管理、驾驶员状态监测以及特定道路场景的测试要求。

**标签**: `#autonomous driving`, `#regulation`, `#automotive`, `#artificial intelligence`, `#safety`

---

<a id="item-tech-news-4"></a>
### [终端用户指纹识别：转义序列与延迟如何泄露隐私](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

近期的一场会议演讲及相关社区讨论探讨了终端模拟器如何通过转义序列与响应延迟被进行指纹识别，从而引发了隐私安全隐患。讨论指出，通过精心构造的转义序列以及自动响应（如光标位置报告）的延迟特征，可以实现对终端软件及环境的有效识别。在线演示地址也随之公开，供用户实际测试其终端的隐私泄露情况。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端模拟器在处理文本和控制字符时通常支持各种 ANSI 转义序列，用于颜色、光标定位等功能。然而，不同终端软件在实现这些标准时，其响应行为和处理延迟往往存在细微差异，这为通过外部输入探测内部环境提供了技术可能。

**「社区讨论」** 社区成员指出，除了延迟指标外，终端特有的 Unicode 宽度测量也可以用来识别未自我标识的终端。同时，有评论者认为依赖启发式自动检测存在隐私侵犯的风险，主张采用更透明的用户确认方式。

**标签**: `#terminal-emulators`, `#privacy`, `#security`, `#systems`

---

<a id="item-tech-news-5"></a>
### [Beeping Busy Beaver 函数新纪录：BBB\(3, 3\) 突破 10 ↑↑↑ 3](https://nickdrozd.github.io/2026/12/08/beeping-busy-beaver-record.html) ⭐️ 7.0/10

作者 Nick Drozd 探讨了关于 Beeping Busy Beaver \(BBB\) 函数的新纪录，针对 3 状态 3 颜色（3, 3）的情形建立了超过 10 ↑↑↑ 3 的下界。该探索利用了准停机（quasi-halting）与自旋出（spinout）的概念，将传统图灵机的停机状态推广至更复杂的行为模式。

hackernews · nickdrozd · 12月30日 22:09 · [社区讨论](https://news.ycombinator.com/item?id=51125212)

**「背景」** Beeping Busy Beaver 是经典忙狸（Busy Beaver）函数的变体，通过放宽传统停机条件来研究图灵机在有限次发出信号或表现特定行为后无限运行的极限能力。

**「社区讨论」** 评论者指出，10 ↑↑↑ 3 是一个极其庞大的数，其规模远超普通的幂塔结构。同时，社区成员讨论了通过“自旋出”（即在空白磁带边缘重复特定规则的无限循环）来替代传统停机状态的机制，认为这在概念上等价于停机且更具通用性。

**标签**: `#theoretical computer science`, `#computability`, `#algorithms`, `#mathematics`

---

<a id="item-tech-news-6"></a>
### [海伦·托纳质疑谷歌是否遭窃取模型权重](https://simonwillison.net/2026/Dec/30/helen-toner/) ⭐️ 7.0/10

AI 伦理专家海伦·托纳（Helen Toner）公开质疑谷歌关于测试环境数据外泄的公告。她指出，如果谷歌的模型权重未被盗取，官方应立即澄清；而如果确有其事，这将成为领先 AI 公司首次公开证实的模型权重失窃事件。

rss · Simon Willison · 12月30日 12:44

**「背景」** 2026 年 12 月 24 日至 25 日期间，谷歌遭遇了一起针对托管 Gemini 模型的独立云测试环境的网络入侵事件，随后谷歌发布了一份关于该测试环境未经授权数据外泄的公告。

**「影响」** 由于谷歌在公告中对模型权重是否失窃表述模糊，业界专家敦促其提高透明度，以明确此次安全事件对顶尖生成式 AI 模型知识产权的具体影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>

</ul>
</details>

**标签**: `#ai-security`, `#google-ai`, `#model-theft`, `#ai-intellectual-property`, `#breaking-ai-news`

---

<a id="item-tech-news-7"></a>
### [阿里发布 Qwen-Audio-4 系列语音模型，TTS 获两项全球第一](https://www.ithome.com/1/049/656.htm) ⭐️ 7.0/10

阿里巴巴于 12 月 30 日发布 Qwen-Audio-4 系列语音模型，涵盖实时交互（Live）、语音合成（TTS）与语音识别（ASR）三大方向，部分后训练在平头哥真武 810 芯片上完成。其中，TTS 模型在 Artificial Analysis 榜单上夺得语音合成与声音复刻两项全球第一，支持 138 种语言及 24 种方言，中文错误率为 2.16%。目前这三款模型已通过千问 AI 平台提供 API，Live 服务的定价为每分钟 0.18 元。

telegram · zaihuapd · 12月30日 07:04

**「背景」** Qwen-Audio 系列是阿里巴巴开源及推出的多模态音频大模型，此前历代版本逐步增强了语音识别、理解及合成能力。Artificial Analysis 则是常用于评测大语言模型和音频模型性能表现的公开基准平台。

**「影响」** 开发者和企业用户可以通过千问 AI 平台调用 Qwen-Audio-4 系列的 API 接口，并以较低的成本接入其实时语音交互能力。

**标签**: `#artificial intelligence`, `#speech recognition`, `#speech synthesis`, `#machine learning`, `#audio models`

---

<a id="item-tech-news-8"></a>
### [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

Qwen 于 12 月 30 日发布 Qwen-Image-3.5 图像生成与编辑模型，支持文生图、图生图以及多轮编辑。官方称该模型在经历 100 轮以上编辑后仍能保持像素级一致性，支持最多 10 张图片参考、原生 RGBA 透明图像输出以及数十种语言渲染。定价方面，输入端每张 0.008 美元（1K 与 2K 同价），输出端 1K 每张 0.012 美元，2K 每张 0.024 美元。

telegram · zaihuapd · 12月30日 09:56

**「背景」** Qwen 是阿里巴巴推出的开源大语言模型及多模态模型系列。此前，图像生成与编辑模型通常在多轮修改中难以维持局部细节和像素级的一致性。

**「影响」** 开发人员与设计人员现在可以利用 Qwen-Image-3.5 进行长达上百轮的连续图像修改与多图参考创作，并直接获得具备透明通道的原生 RGBA 输出。

**标签**: `#artificial intelligence`, `#machine learning`, `#image generation`, `#computer vision`, `#models`

---

<a id="item-tech-news-9"></a>
### [小米发布 Xiaomi-Robotics-2 具身模型并实现连续作业 20 小时](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

小米发布了 Xiaomi-Robotics-2 具身智能模型，宣称其为国内首个真实场景开箱即用的具身模型。在小米汽车工厂的拆料箱工位中，该模型驱动两台机器人完成了连续 20 小时的自主作业，共折叠 3,294 个料箱。此外，该模型在 48 项开放任务评测中取得了 78.1% 的平均任务进度和 54.2% 的成功率，小米并计划对其进行开源并提供 API 服务。

telegram · zaihuapd · 12月30日 11:40

**「背景」** 具身智能（Embodied AI）是人工智能领域的一个重要方向，旨在让算法模型通过传感器和执行器与真实物理世界进行实时交互，以完成复杂的自动化操作任务。

**「影响」** 随着小米计划开源 Xiaomi-Robotics-2 并开放 API 服务，开发者和相关企业将能够以更少的数据微调模型，从而降低在工业等真实场景中部署具身机器人的技术门槛。

**标签**: `#Artificial Intelligence`, `#Robotics`, `#Embodied AI`, `#Open Source`, `#Hardware`

---

<a id="item-tech-news-10"></a>
### [RTX 40 系显卡迎来免费开核工具 nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

开源工具 nv-uefi-unlocker 实现了对部分 RTX 40 系列显卡被软屏蔽计算单元的解锁。社区实测显示，RTX 4050 移动版的核心数可提升 20% 至 3072 个并带来 13% 的跑分提升，RTX 4080 与 4090 也可解锁更多核心。该工具通过在 UEFI 阶段修改临时寄存器来唤醒计算单元，无需硬件改卡或刷写 VBIOS，断电后即可恢复原厂状态。

telegram · zaihuapd · 12月31日 00:00

**「背景」** GPU 厂商通常会对同一架构的图形芯片进行物理或软件上的核心屏蔽，以区分不同产品型号的市场定位与性能等级。过去部分显卡曾出现过通过刷写特定 BIOS 或硬件硬改来实现“开核”的技术手段。

**「影响」** 该工具无法绕过物理熔断，且显存规格保持不变，同时需要用户调整安全启动设置，因此仅适合硬核玩家尝试，并伴随一定的软硬件配置风险。

**标签**: `#Hardware`, `#GPU`, `#Open Source`, `#Reverse Engineering`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储会议纪要显示未来或将进一步加息](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

根据美联储发布的会议纪要，官员们认为有必要进一步加息以应对持续高于 2%目标的通胀，部分官员甚至对采取更大幅度的加息持开放态度。

rss · CNBC Finance · 12月30日 19:43

**「背景」** 在 12 月 8 日至 9 日的会议上，联邦公开市场委员会（负责决定利率的委员会）一致同意将基准隔夜借贷利率上调至 4%-4.25%的区间。

**「影响」** 随着市场消化更紧缩的货币政策预期，投资者面临着股票价格波动和国债收益率起伏不定的局面。

**标签**: `#Federal Reserve`, `#Interest Rates`, `#Inflation`, `#Monetary Policy`

---

<a id="item-finance-news-2"></a>
### [甲骨文拟借款百亿美元采购博通芯片并租给 OpenAI](https://www.cnbc.com/2026/12/30/oracle-broadcom-financing-openai-chips.html) ⭐️ 8.0/10

据知情人士透露，甲骨文计划向博通借款至多 157 亿美元，用于购买定制芯片并将其租赁给 OpenAI。

telegram · zaihuapd · 12月30日 07:31

**「背景」** 大型科技公司和人工智能企业正通过巨额资金和基础设施合作来满足不断增长的算力需求。

**「影响」** 该融资安排将为人工智能硬件供应链和云计算服务市场带来大量资金注入与硬件支持。

**标签**: `#artificial intelligence`, `#cloud computing`, `#corporate financing`, `#hardware`

---

<a id="item-finance-news-3"></a>
### [市场监管总局发布外卖补贴规范十条](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

中国国家市场监督管理总局于 2026 年 12 月 30 日发布《外卖平台补贴行为规范十条》，正式禁止外卖平台强制或变相强制商家和骑手承担补贴成本，并要求开展补贴须至少提前 7 日公开交易规则。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 此前外卖平台普遍存在通过“拼补贴、拼价格、控流量”进行非理性竞争的现象，监管部门认为这损害了经营者、骑手和消费者的利益并加剧了市场的不正当竞争。

**「影响」** 外卖平台企业需要调整现有的补贴分摊机制和规则公示流程，这有助于减轻商家和骑手的成本负担并规范市场竞争秩序。

**标签**: `#Regulation`, `#Food Delivery`, `#Antitrust`, `#E-commerce`, `#Market Supervision`

---

<a id="item-finance-news-4"></a>
### [淘宝闪购与美团因违规各被罚款 200 万元](https://www.jfdaily.com/sgh/detail?id=4121688) ⭐️ 7.0/10

淘宝闪购和美团因相关业务存在违规行为，分别被上海市市场监督管理局和北京市市场监督管理局各罚款 200 万元人民币。

telegram · zaihuapd · 12月30日 09:01

**「背景」** 淘宝闪购在未经商户协商的情况下擅自获取了商户的核心经营权限，而美团则因未核查处置商家被强制参加活动的投诉且未经授权擅自开通业务而受到处罚。

**「影响」** 这一处罚促使电商平台加强对商户自主经营权的尊重和平台规则的合规治理。

**标签**: `#Regulation`, `#E-commerce`, `#Meituan`, `#Taobao`, `#Antitrust`

---

<a id="item-finance-news-5"></a>
### [工信部与市场监管总局赴车企督导优化账期](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

中国工业和信息化部会同市场监管总局近期组织专家赴比亚迪、赛力斯等企业开展现场督导，调查货款支付周期并督促落实中小企业款项支付条例。

telegram · zaihuapd · 12月30日 10:01

**「背景」** 中小企业在产业链中常因大企业付款周期长而面临资金周转压力，相关部门正通过常态化监督检查机制推动企业按时支付供应商账款。

**「影响」** 汽车及动力电池行业的供应链企业有望获得更准时的货款支付，从而缓解中小企业的资金压力。

**标签**: `#supply chain`, `#regulatory policy`, `#automotive`, `#BYD`, `#Seres`

---
{% endraw %}
