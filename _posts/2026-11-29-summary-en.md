---
layout: default
title: "Horizon Summary: 2026-11-29 (EN)"
date: 2026-11-29
lang: en
---

> From 24 items, 12 important content pieces were selected

---

**Technology News**
1. [TrojanMaxxing: Exploiting VLM Backdoors Through Weight-Space Programming](#item-tech-news-1) ⭐️ 8.0/10
2. [Nvidia Seeded Pirated Books and Shared Them with Adobe, Authors Allege](#item-tech-news-2) ⭐️ 8.0/10
3. [FP64 Is All You Want, INT8 Is All You Need, FP4/6/8 Is All You Have](#item-tech-news-3) ⭐️ 8.0/10
4. [Google Mandates MCP Server Access for AI Agents to Workspace](#item-tech-news-4) ⭐️ 8.0/10
5. [MiniMax AI Replicates Decompilation Software](#item-tech-news-5) ⭐️ 8.0/10
6. [Regular Failover Testing Improves System Reliability](#item-tech-news-6) ⭐️ 7.0/10
7. [Google Antigravity ACP Custom-Agent Consumes 4x Quota](#item-tech-news-7) ⭐️ 7.0/10
8. [WordPress PHP Version Security Concern](#item-tech-news-8) ⭐️ 7.0/10
9. [Gates Urges U.S. Government to Regulate Open-Weight AI Models](#item-tech-news-9) ⭐️ 7.0/10
10. [Ant Group Open-Sources 6B Parameter Visual Design Model](#item-tech-news-10) ⭐️ 7.0/10

**Technology Blog**
1. [Prioritize Intelligence in AI Model Selection](#item-tech-blog-1) ⭐️ 5.0/10

**Financial News**
1. [UK Proposes BBC License Fee for Streaming Users](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [TrojanMaxxing: Exploiting VLM Backdoors Through Weight-Space Programming](https://arxiv.org/abs/2611.27425) ⭐️ 8.0/10

The research paper &\#x27;TrojanMaxxing&\#x27; introduces a novel technique for exploiting backdoors in Vision Language Models through weight-space programming, allowing attackers to manipulate model outputs by modifying specific weight values. The method enables one-shot exploitation of VLM vulnerabilities, potentially causing models to produce attacker-chosen results when processing specific inputs. This technique represents a significant advancement in AI security research, demonstrating how seemingly minor weight modifications can lead to substantial security compromises in sophisticated AI systems.

hackernews · hvp1621 · Nov 29, 17:12 · [Discussion](https://news.ycombinator.com/item?id=50689903)

**「Background」** Weight-space programming is a technique where large language models can directly inspect and rewrite another network&\#x27;s parameters without gradient-based training. This approach allows models to write target weights by hand, bypassing traditional training methods. The research builds on this concept to demonstrate how backdoors in Vision Language Models can be exploited through direct manipulation of model parameters, representing a significant security concern for AI systems.

**「Security Implications」** This research highlights a critical security concern for organizations deploying VLMs in production environments, as the demonstrated exploitation method could allow attackers to subtly manipulate model outputs in ways that might be difficult to detect, potentially leading to misinformation, security breaches, or incorrect decision-making in applications relying on VLMs.

**「Community Perspectives」** The community discussion reveals a debate about whether these vulnerabilities constitute traditional &\#x27;backdoors,&\#x27; with some arguing they represent a different class of security issue where attacker-controlled inputs can be manipulated to produce desired outputs. Additionally, there&\#x27;s concern about potential state-sponsored actors developing models with such &\#x27;trojan&\#x27; behavior, reminiscent of sophisticated cyber operations like Stuxnet.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2611.27920">[2611.27920] Autonomous Parameter Surgery: How LLMs Implant...</a></li>
<li><a href="https://huggingface.co/papers/2611.22055">Paper page - Weight - Space Programming Doesn&#x27;t Need Transformers</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#Vulnerabilities`, `#Backdoors`, `#Machine learning`, `#Research`

---

<a id="item-tech-news-2"></a>
### [Nvidia Seeded Pirated Books and Shared Them with Adobe, Authors Allege](https://torrentfreak.com/nvidia-seeded-pirated-books-and-shared-them-with-adobe-authors-allege/) ⭐️ 8.0/10

Major tech companies face legal allegations over using pirated content for AI training, potentially impacting the entire AI industry.

hackernews · DeepLogin · Nov 29, 16:24 · [Discussion](https://news.ycombinator.com/item?id=50689389)

**Tags**: `#AI ethics`, `#Copyright`, `#Legal issues`, `#Data sourcing`, `#Industry impact`

---

<a id="item-tech-news-3"></a>
### [FP64 Is All You Want, INT8 Is All You Need, FP4/6/8 Is All You Have](https://arxiv.org/abs/2609.37693) ⭐️ 8.0/10

A novel method to efficiently perform high-precision FP64 computations on modern low-precision optimized GPUs using mathematical decomposition techniques.

hackernews · peter\_d\_sherman · Nov 29, 06:58 · [Discussion](https://news.ycombinator.com/item?id=50685643)

**Tags**: `#precision\_formats`, `#gpu\_optimization`, `#scientific\_computing`, `#ai\_accelerators`, `#mathematical\_optimization`

---

<a id="item-tech-news-4"></a>
### [Google Mandates MCP Server Access for AI Agents to Workspace](https://www.theinformation.com/articles/google-triggers-backlash-changes-agent-access-gmail-apps) ⭐️ 8.0/10

Google is requiring developers to use MCP servers for AI agents to access Workspace applications starting February next year, replacing direct REST API calls. This policy change affects the entire Workspace suite, redirecting how AI agents access user emails and documents through Google&\#x27;s MCP servers instead of direct API access. The change has drawn significant opposition from developers who will need to adapt their integration approaches.

telegram · zaihuapd · Nov 29, 03:00

**「Background on MCP Protocol」** The Model Context Protocol \(MCP\) is an open standard that enables AI agents to interact with existing infrastructure without requiring custom integration code for each application. Google has recently developed specific MCP servers for Workspace applications like Gmail and Docs, which serve as intermediaries between AI agents and user data, replacing the previous direct REST API access method.

**「Developer Integration Challenges」** Developers will need to refactor existing AI agents to use Google&\#x27;s MCP servers instead of direct REST API calls, requiring significant code changes and potentially disrupting current Workspace integrations. The reported developer opposition indicates this transition will create friction in the development community.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.cloud.google.com/api-gateway/docs/mcp-overview">Model Context Protocol overview | API Gateway | Google Cloud ...</a></li>

</ul>
</details>

**Tags**: `#AI Integration`, `#Google Workspace`, `#API Policy`, `#Developer Impact`, `#MCP Protocol`

---

<a id="item-tech-news-5"></a>
### [MiniMax AI Replicates Decompilation Software](https://mp.weixin.qq.com/s/qUleB85D-VEQx4RO_Wfjsw) ⭐️ 8.0/10

MiniMax&\#x27;s internal model autonomously generated 2 million lines of Rust code, replicating most functions of a closed-source binary decompilation software with 94% success rate on protected binaries after multiple sampling attempts. The recompiled core shared library achieved binary-level interface compatibility with the original program, with restoration rates exceeding 90% for VMProtect 3.x and Themida protected samples.

telegram · zaihuapd · Nov 29, 05:11

**「Decompilation Software Context」** Decompilation software is a specialized tool used in reverse engineering to convert compiled binary code back into human-readable source code, typically in languages like C. These tools are essential for security researchers, malware analysts, and software engineers who need to understand how proprietary software works without access to the original source code. MiniMax&\#x27;s achievement in replicating decompilation functionality using AI represents a significant advancement in automated code analysis, potentially democratizing access to reverse engineering capabilities while raising ethical concerns about software protection and intellectual property.

**「Software Security Impact」** MiniMax&\#x27;s AI model&\#x27;s ability to replicate decompilation software with 94% success rate on protected binaries forces the software industry to urgently develop new protection technologies, potentially rendering existing obfuscation methods like VMProtect and Themida ineffective.

<details><summary>References</summary>
<ul>
<li><a href="https://binary.ninja/">Binary Ninja is a modern reverse engineering platform with a scriptable...</a></li>
<li><a href="https://gitnux.org/best/decompile-software/">Best Decompile Software (2026)</a></li>
<li><a href="https://wiki.exploitee.rs/index.php/Useful_Reverse_Engineering_Tools">Useful Reverse Engineering Tools - Exploitee.rs</a></li>

</ul>
</details>

**Tags**: `#AI software analysis`, `#reverse engineering`, `#software security`, `#code generation`, `#ethical AI`

---

<a id="item-tech-news-6"></a>
### [Regular Failover Testing Improves System Reliability](https://bencane.com/posts/2026-11-25-failover-often/) ⭐️ 7.0/10

Regular testing of failover systems is essential for ensuring they work properly when needed, with practical benefits including reduced downtime and improved operational efficiency. Organizations that frequently test their failover capabilities, such as weekly data center failovers, can significantly reduce recovery times from hours to minutes and decrease the number of engineers required for disaster recovery operations. The practice of intentionally injecting failures into systems, known as chaos engineering, has proven effective in identifying vulnerabilities before they cause real-world outages.

hackernews · madflojo · Nov 29, 17:02 · [Discussion](https://news.ycombinator.com/item?id=50689816)

**「Background on Failover Testing」** Failover systems are critical components of high-availability architectures that automatically redirect traffic or services when primary components fail. The practice of regularly testing these systems has evolved alongside chaos engineering, a methodology pioneered by Netflix&\#x27;s Chaos Monkey that deliberately introduces failures to verify system resilience. This approach has become increasingly important as modern cloud systems grow more complex, requiring organizations to validate their failover mechanisms through controlled testing in non-production environments before failures occur in production.

**「Reduced Downtime Through Regular Testing」** Organizations that regularly test failover systems can significantly reduce downtime during actual failures, as evidenced by one enterprise that improved their failover process from taking 8 hours to just 1-2 minutes through consistent testing and process refinement.

**「Community Insights」** Commenters shared practical approaches to failover testing, including rolling reboots in clusters, integrating failover into release processes, and implementing &\#x27;Failure Fridays&\#x27; where teams intentionally introduce various failure scenarios to validate system reliability. One enterprise reported reducing their failover process from 8 hours with 10-15 engineers to just 1-2 minutes with a single engineer through regular testing and process improvement.

<details><summary>References</summary>
<ul>
<li><a href="https://dev.to/zuplo/how-to-implement-seamless-api-failover-systems-4h0l">How to Implement Seamless API Failover Systems - DEV Community</a></li>
<li><a href="https://www.geeksforgeeks.org/system-design/what-is-chaos-engineering/">What is Chaos Engineering ? - GeeksforGeeks</a></li>
<li><a href="https://www.linkedin.com/posts/husain-sardhariya-72b2562a7_chaos-engineering-in-cloud-environments-activity-7459475938792329216-CQkE">Chaos Engineering for Cloud Systems Resilience | LinkedIn</a></li>

</ul>
</details>

**Tags**: `#system-reliability`, `#high-availability`, `#infrastructure`, `#best-practices`, `#chaos-engineering`

---

<a id="item-tech-news-7"></a>
### [Google Antigravity ACP Custom-Agent Consumes 4x Quota](https://github.com/google-antigravity/antigravity-cli/issues/1890) ⭐️ 7.0/10

Google&\#x27;s Antigravity ACP consumes 4x quota per token when using &\#x27;custom-agent,&\#x27; causing increased costs and service disruptions for developers. The issue affects developers using custom-named agents in the Antigravity CLI, with some reporting HTTP 429 errors when using certain system prompts. The bug has led some developers to switch to alternative providers like Anthropic, Openrouter, and Cerebras due to cost concerns and reliability issues.

hackernews · bloopernova · Nov 29, 10:46 · [Discussion](https://news.ycombinator.com/item?id=50686688)

**「Background」** Google Antigravity is a prototype platform that allows developers to create custom agents using the Agent Control Protocol \(ACP\), which leverages Google&\#x27;s Gemini AI technology. The ACP enables developers to build agentic applications that can automate software engineering tasks and run evaluations on top of Antigravity&\#x27;s agent harness. The current issue involves a bug where using the &\#x27;custom-agent&\#x27; option consumes 4x the normal quota per token compared to the default agent, significantly increasing costs for developers.

**「Developer Migration」** Developers are abandoning Google Antigravity for alternative providers like Anthropic, Openrouter, and Cerebras due to the 4x quota consumption issue with &\#x27;custom-agent&\#x27; and associated HTTP 429 errors, directly impacting Google&\#x27;s market share in the AI development space.

**「Developer Reactions」** Developers expressed frustration with Google&\#x27;s unpredictable service, with one noting they cannot afford potential service disruptions that might affect their entire Google account. Another developer clarified that the 4x quota applies to any named agent, not just OpenAI or Claude agents, questioning Google&\#x27;s intentions behind this pricing model.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/google-antigravity/antigravity-cli/issues/1890">[Bug]: agy acp --agent consumes 4 x Gemini quota ...</a></li>
<li><a href="https://antigravity.google/">Google Antigravity</a></li>

</ul>
</details>

**Tags**: `#API`, `#Google`, `#Cost`, `#AI/ML`, `#Developer-experience`

---

<a id="item-tech-news-8"></a>
### [WordPress PHP Version Security Concern](https://adamgreenough.net/blog/wordpress-php-versions/) ⭐️ 7.0/10

Over 50% of WordPress sites are running PHP versions that will be end-of-life by January, creating significant security vulnerabilities and maintenance challenges for web developers. This widespread issue affects a substantial portion of the WordPress ecosystem, leaving sites vulnerable to exploits and potentially incompatible with newer WordPress features and plugins.

hackernews · xadz · Nov 29, 01:14 · [Discussion](https://news.ycombinator.com/item?id=50683972)

**「PHP Version Support for WordPress」** PHP is a server-side scripting language that powers WordPress websites, with different versions having varying support lifecycles. WordPress recommends PHP 8.3 or newer for optimal security and performance, while PHP 8.2 reached end of life on December 31, 2026. According to WordPress.org statistics from October 2026, approximately 24% of sites were running PHP 8.2 and another 37% were already on unsupported versions, creating significant security risks for over half of WordPress installations.

**「Security and Compatibility Challenges」** WordPress sites running end-of-life PHP versions face increased security vulnerabilities as they no longer receive security updates. The challenge of upgrading is compounded by potential compatibility issues with existing plugins and themes, particularly with PHP 8.0+ deprecation features that may require code modifications.

**「Community Discussion」** Commenters debate whether hosting platforms mitigate the risks by maintaining PHP versions longer than the PHP project itself, with some arguing that running PHP 7.4 on Rocky 8.4 poses minimal security concerns. Others highlight the practical challenges of upgrading, noting that many users will only attempt minimal upgrades to avoid breaking existing code.

<details><summary>References</summary>
<ul>
<li><a href="https://nebula.design/security/php-8-2-end-of-life-wordpress/">PHP 8.2 End of Life (31 December 2026): What WordPress Sites ...</a></li>
<li><a href="https://safeguard.sh/resources/blog/which-php-version-should-a-wordpress-site-run-late-2026">Which PHP version should a WordPress site run in late 2026?</a></li>
<li><a href="https://news.ycombinator.com/item?id=50683972">Elephant in the Server Room: &gt;50% of WordPress Sites Run PHP ...</a></li>

</ul>
</details>

**Tags**: `#web-development`, `#wordpress`, `#php`, `#security`, `#maintenance`

---

<a id="item-tech-news-9"></a>
### [Gates Urges U.S. Government to Regulate Open-Weight AI Models](https://www.cnbeta.com.tw/articles/soft/1588354.htm) ⭐️ 7.0/10

Bill Gates has called on the U.S. government to decide whether to allow the release of open-weight AI models and whether to mandate safety testing for new models. He warned that open-weight AI could increase cyberattack risks, noting that critical infrastructure like hospitals, power grids, and banks take approximately 5 years to update their software. Gates emphasized that the current lack of mandatory review mechanisms in the U.S. makes industry self-regulation insufficient, even for secure closed-source models that require third-party audits.

telegram · zaihuapd · Nov 29, 06:32

**「Understanding Open-Weight AI」** Open-weight AI refers to artificial intelligence models where the model weights \(parameters\) are publicly available, allowing anyone to access, modify, and potentially deploy these models. This contrasts with closed-source AI models where the weights remain proprietary. The debate around open-weight AI centers on the balance between innovation accessibility and potential security risks, particularly as these models become increasingly powerful and could be misused for malicious purposes.

**「Impact」** The potential increase in cyberattack risks from unregulated open-weight AI models could significantly impact critical infrastructure systems that require years to update, potentially leaving vulnerable systems exposed during the transition period.

**Tags**: `#AI policy`, `#AI safety`, `#Government regulation`, `#Cybersecurity`, `#Open-source AI`

---

<a id="item-tech-news-10"></a>
### [Ant Group Open-Sources 6B Parameter Visual Design Model](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design) ⭐️ 7.0/10

Ant Group&\#x27;s inclusionAI has open-sourced Ming-Image-0.2-Design, a 6 billion parameter visual design model under MIT license. The model demonstrates improved capabilities in complex composition, lighting, and text rendering, and ranks first among open-weight models on the Artificial Analysis benchmark with a score of 1095 Elo. It can generate e-commerce main images, UI designs, and spatial effect diagrams.

telegram · zaihuapd · Nov 29, 13:08

**「Background」** Visual design AI models have become increasingly important for generating marketing materials, UI elements, and creative content in digital commerce. Open-weight models, which make their parameters publicly available, allow researchers and developers to build upon and customize foundational AI systems for specific applications. Ant Group, a major Chinese technology company, has been developing AI capabilities for its e-commerce platforms, and this release represents their contribution to the open-source AI ecosystem for visual design applications.

**「User Impact」** Developers and designers now have access to a high-performing visual design model that can enhance creative workflows for e-commerce and UI design projects, with the added benefit of an upcoming layered model that will allow decomposition of character images into independent layers.

**Tags**: `#generative AI`, `#visual design`, `#open source`, `#machine learning`, `#e-commerce`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Prioritize Intelligence in AI Model Selection](https://seangoedecke.com/just-pick-the-smarter-model/) ⭐️ 5.0/10

rss · Sean Goedecke · Nov 29, 00:00

**「Background」** The article challenges the common practice of selecting minimally capable AI models, arguing that organizations should instead prioritize using the most intelligent models they can afford.

**「Solution」** The author demonstrates that more expensive models can actually be more cost-efficient by solving problems in fewer tokens, making them cheaper despite higher per-token costs. Real-world problems are revealed to be more complex than they initially appear, often concealing multiple underlying issues that smarter models can identify and address. The author draws parallels to how successful tech companies hire the most intelligent humans rather than just &\#x27;good enough&\#x27; ones, creating a durable competitive advantage. The author personally experiences the tangible benefits of smarter models in daily work, noting how they provide better insights, identify important areas, and solve problems more effectively.

**「Takeaway」** Organizations should maximize intelligence applied to problems by both hiring the smartest humans and utilizing the most capable AI models they can afford, as smarter models prove more cost-effective and better navigate the complexity of real-world challenges.

**Tags**: `#AI model selection`, `#Cost efficiency`, `#Problem solving`, `#Technical strategy`, `#Intelligence vs adequacy`

---

## Financial News

<a id="item-finance-news-1"></a>
### [UK Proposes BBC License Fee for Streaming Users](https://www.thetimes.com/uk/media/article/netflix-viewers-pay-bbc-licence-fee-8jzj0ql68) ⭐️ 7.0/10

The UK plans to require streaming media users to pay an additional £180 annual BBC license fee starting as early as 2028, according to Culture Secretary Lisa Nandy.

telegram · zaihuapd · Nov 29, 09:06

**「Background」** The BBC license fee, established in 1927 to fund public broadcasting, is currently paid by about 80% of UK households but is projected to decline to 40% by 2038 as more people shift to streaming services, prompting the proposed reform to extend the fee requirement to streaming platforms.

**「Potential Consequences」** Streaming executives warn the policy could lead to user cancellations and reduced investment in the UK by platforms like Netflix and Amazon.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/History_of_television_licensing_in_the_United_Kingdom">History of television licensing in the United Kingdom - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Television_licensing_in_the_United_Kingdom">Television licensing in the United Kingdom - Wikipedia</a></li>
<li><a href="https://www.theguardian.com/media/2026/nov/23/bbc-tv-licence-fee-spiral-of-decline-report">Fewer than half in UK will pay TV licence fee within a decade ...</a></li>

</ul>
</details>

**Tags**: `#Media policy`, `#Streaming services`, `#UK regulation`, `#Consumer costs`, `#BBC funding`

---