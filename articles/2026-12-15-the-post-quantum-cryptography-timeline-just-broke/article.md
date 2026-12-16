# The Post-Quantum Cryptography Timeline Just Broke

## 后量子密码迁移时间线提前

**来源**：Communications of the ACM（News）　|　**发布**：2026-12-15 16:54（美东）　|　**北京时间**：2026-12-16 04:54　|　**作者**：Logan Kugler

[原文链接](https://cacm.acm.org/news/the-post-quantum-cryptography-timeline-just-broke/)　·　生成于 2026-12-16 19:57

![思维导图](mindmap.png)

---

## 一、摘要

> AI数学突破促使科技巨头呼吁尽快迁移至后量子密码标准。

支撑现代经济的加密标准正面临新威胁。2025年11月，Anthropic发布由AI模型Claude生成的四篇理论数学论文，提出针对NIST后量子标准所依赖的结构化格的新量子攻击思路；随后联邦机构披露前沿AI实验室的密码分析发现影响了广泛使用密码学的部分假设。此前，Anthropic数学家Levent Alpöge用未发布的Claude模型形式化证明了167年未解的黎曼假设。八家科技巨头（亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI、甲骨文）联合呼吁尽快迁移至NIST后量子密码标准，NSA也发布指令要求国家系统运营商立即行动。Cloudflare将全面后量子目标从2029年提前至2027年底。专家指出，AI加速了时间线，但迁移面临资产清点、遗留软硬件、嵌入式设备固件和数字证书等障碍。结论是组织需立即清点加密资产、将后量子准备视为董事会风险，并避免削弱加密或设置后门。

## 二、核心要点

1. 八家科技巨头联合呼吁尽快迁移至NIST后量子密码标准，NSA发布指令要求国家系统运营商立即行动。
2. Anthropic的Claude模型生成四篇论文，提出针对结构化格的新量子攻击思路，而结构化格是NIST后量子标准的基础。
3. Anthropic数学家Levent Alpöge用未发布Claude模型形式化证明了167年未解的黎曼假设。
4. Cloudflare将全面后量子目标从2029年提前至2027年底，提前两年。
5. 专家指出AI在攻击上优于防御，因为证明破解只需一个见证，而证明安全需覆盖所有可行执行。
6. 迁移障碍包括加密资产清点困难、遗留软硬件硬编码、嵌入式设备固件不可更改及数字证书更新滞后。

## 三、关键词对照

| English | 中文 |
| --- | --- |
| Post-Quantum Cryptography (PQC) | 后量子密码 |
| National Institute of Standards and Technology (NIST) | 美国国家标准与技术研究院 |
| National Security Agency (NSA) | 美国国家安全局 |
| Structured Lattices | 结构化格 |
| Riemann Hypothesis | 黎曼假设 |
| Cryptographic Bill of Materials | 密码物料清单 |
| Agentic AI | 智能体AI |
| Firmware Signing | 固件签名 |

## 四、中英对照全文

The encryption standards underpinning the modern economy are in danger, according to a joint statement issued earlier this month by eight of the world’s largest technology companies.

> 根据本月早些时候全球八家最大科技公司发布的联合声明，支撑现代经济的加密标准正面临危险。

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle urged organizations and governments to migrate “as soon as possible” to the National Institute of Standards and Technology (NIST) post-quantum cryptography (PQC) standards.

> Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI 和 Oracle 敦促各组织和政府“尽快”迁移到美国国家标准与技术研究院（NIST）的后量子密码学（PQC）标准。

The statement followed a December 2 advisory from the U.S. National Security Agency (NSA) directing National Security Systems operators to take immediate steps toward post-quantum readiness across their digital systems.

> 该声明发布之前，美国国家安全局（NSA）于 12 月 2 日发布了一份建议，指示国家安全系统运营方立即采取措施，使其数字系统具备后量子就绪能力。

The reason for the alarm was recent AI-assisted discoveries in math.

> 引发警觉的原因是近期 AI 辅助的数学发现。

A month earlier, in November, Anthropic published four theoretical mathematics papers produced with its AI model, Claude, showing a new theoretical quantum approach targeting structured lattices, which is the math underlying NIST’s post-quantum standards. Days later, federal agencies revealed that frontier AI labs had disclosed separate cryptanalytic findings from their work that affected some of the assumptions behind widely used cryptography.

> 一个月前，也就是 11 月，Anthropic 发表了四篇由其 AI 模型 Claude 生成的理论数学论文，展示了一种针对结构化格的新理论量子方法，而结构化格正是 NIST 后量子标准所依赖的数学基础。几天后，联邦机构披露，前沿 AI 实验室已公开了其工作中各自独立的密码分析发现，这些发现影响了广泛使用的密码学背后的一些假设。

This comes on the back of Anthropic mathematician Levent Alpöge using an unreleased Claude model in November to produce a formal proof of the Riemann hypothesis, a 167-year-old unsolved problem in number theory.

> 此前，Anthropic 数学家 Levent Alpöge 在 11 月使用一个未发布的 Claude 模型，给出了黎曼猜想的正式证明，这是数论中一个悬而未决 167 年的问题。

In short, AI is getting really, really good at math. Perhaps better than humans. And because of that, it is threatening the mathematical cryptographic methods that secure everything from your bank account to government secrets.

> 简而言之，AI 在数学方面正变得非常非常强，或许比人类更强。正因如此，它正在威胁那些保护着从你的银行账户到政府机密的数学密码学方法。

Government agencies and independent cryptographers stress that deployed public-key encryption does not face an immediate collapse. Still, the episode prompted Cloudflare to pull forward by two years its target to become fully post-quantum, from 2029 to the end of 2027. It also caused major jitters among companies and individuals worried that AI could break encryption as we know it.

> 政府机构和独立密码学家强调，已部署的公钥加密并不会立即崩溃。尽管如此，这一事件促使 Cloudflare 将其全面实现后量子的目标提前了两年，从 2029 年提前到 2027 年底。它也让许多担心 AI 可能破解我们所熟知的加密技术的公司和个人感到不安。

AI Speeds Up the Clock

> AI 加快了时钟

For years, security leaders treated post-quantum migration as a distant concern. After all, “post-quantum” implies that powerful quantum computers are needed to break today’s encryption, and quantum computers are a long way from being able to do that.

> 多年来，安全负责人一直将后量子迁移视为遥远的担忧。毕竟，“后量子”意味着需要强大的量子计算机才能破解当今的加密，而量子计算机距离做到这一点还很遥远。

But frontier AI is accelerating the timeline.

> 但前沿 AI 正在加速这一时间表。

“AI, and in particular generative AI, has massively accelerated the time scale,” said Mathias Payer, a professor of computer science at France’s École Polytechnique Fédérale de Lausanne (EPFL). “Agentic AI can reuse the latest tricks and recombine them efficiently to search for new flaws in software as well as cryptographic schemes.”

> “AI，尤其是生成式 AI，极大地加速了时间尺度，”法国洛桑联邦理工学院（EPFL）计算机科学教授 Mathias Payer 说。“智能体 AI 可以复用最新的技巧并高效地重新组合它们，以搜索软件和密码方案中的新缺陷。”

Payer explained, “The reason why AI systems are better at offense than defense (i.e., better at breaking software or cryptography than fixing it) is that to demonstrate a break you need one witness, whereas to defend you need to show that your property holds for all viable executions.”

> Payer 解释说：“AI 系统在攻击方面比防御方面更强（即更擅长破解软件或密码学，而非修复它们），原因在于要证明一次破解，你只需要一个见证，而要防御，你需要证明你的性质对所有可行的执行都成立。”

While no newly discovered attack or AI-assisted mathematical breakthrough has broken the Internet encryption deployed today, they show that the timeline for cracking classical encryption can shrink faster than security teams had planned—even without a game-changing technological development like quantum.

> 虽然新发现的攻击或 AI 辅助的数学突破尚未破解当今部署的互联网加密，但它们表明，即使没有像量子这样改变游戏规则的技术发展，破解经典加密的时间表也可能比安全团队计划的缩短得更快。

“With the announcement that ‘weaknesses’ have been discovered in the legacy encryption standards, we all ought to heed this call to action and light the afterburners on post-quantum cryptography migration to protect our most critical data and assets,” said Gregory Touhill, director of the CERT Division at the Carnegie Mellon University Software Engineering Institute, and the first Chief Information Security Officer (CISO) of the U.S. government.

> “随着‘遗留加密标准’中已被发现‘弱点’的公告，我们都应当响应这一行动号召，为后量子密码学迁移加足马力，以保护我们最关键的数据和资产，”卡内基梅隆大学软件工程研究所 CERT 部门主任、美国政府首任首席信息安全官（CISO）Gregory Touhill 说。

Sarah T. Hamid, director of strategic campaigns at the Electronic Frontier Foundation (EFF), said the shift also puts everyday private communications at risk sooner than expected. “National security agencies can, and do, capture Internet data en masse to decrypt it when quantum computers later become available. What may have changed now is how long those conversations will stay private, even without advances in quantum computing. The urgency of the announcements implies that the timeline has significantly moved up,” Hamid said.

> 电子前沿基金会（EFF）战略活动主任 Sarah T. Hamid 表示，这一转变也使日常私人通信比预期更早面临风险。“国家安全机构可以、也确实在大量捕获互联网数据，以便在量子计算机日后可用时进行解密。现在可能改变的是，即使量子计算没有进展，这些对话还能保持私密多久。这些公告的紧迫性意味着时间表已大幅提前，”Hamid 说。

Why Migration Takes Time

> 为什么迁移需要时间

Companies’ migrations to safer systems could take time. A lot of time. Even though NIST finalized its core post-quantum standards in August 2024, very few enterprises have yet to fully adopt them. There are a number of reasons why.

> 企业向更安全系统的迁移可能需要时间。很多时间。尽管 NIST 已于 2024 年 8 月最终确定其核心后量子标准，但很少有企业已完全采用这些标准。原因有很多。

First, it takes a long time for companies to update all the places where encryption lives in their systems. “Our research indicates the most difficult challenge for those making the transition to post-quantum cryptography is the complex and time-consuming process of discovering, assessing, and prioritizing your data as organizations create their cryptographic bill of materials,” Touhill said.

> 首先，企业需要很长时间来更新其系统中加密所在的所有位置。“我们的研究表明，对于向 后量子密码学 过渡的人来说，最困难的挑战是发现、评估和确定数据优先级的复杂且耗时的过程，因为组织要创建其密码材料清单，”Touhill 说。

Legacy software and hardware do not help. “Applications were not built to switch the underlying crypto schemes. They are hard baked into the applications and protocols,” Payer explained. “Migration takes time and requires rewriting large chunks of software (or hardware). Hardware has lifetimes of decades, software of years, requiring quite some planning.”

> 遗留软件和硬件也无济于事。“应用程序并非为切换底层加密方案而构建。它们被硬编码进应用程序和协议中，”Payer 解释说。“迁移需要时间，并且需要重写大量软件（或硬件）。硬件的寿命长达数十年，软件则为数年，这需要相当多的规划。”

Lora Vaughn, founder of Vaughn Cyber Group and a former NSA specialist, said embedded hardware is often the hardest part of the transition. “In a lot of devices, firmware signing and hardware trust are set when the device is built and can’t be changed after you buy it. Those devices have to be replaced, not just patched.”

> Vaughn Cyber Group 创始人、前 NSA 专家 Lora Vaughn 表示，嵌入式硬件通常是过渡中最困难的部分。“在许多设备中，固件签名和硬件信任在设备制造时设定，购买后无法更改。这些设备必须更换，而不仅仅是打补丁。”

Even on the Web, Hamid noted, updating servers to protect traffic moves faster than upgrading the digital certificates browsers use to verify a site’s identity. “An older certificate can leave the site working normally, with no obvious sign that not all of its protection has been upgraded,” she said.

> Hamid 指出，即使在 Web 上，更新服务器以保护流量也比升级浏览器用于验证网站身份的数字证书更快。“较旧的证书可能让网站正常运行，却没有明显迹象表明其保护并未全部升级，”她说。

What Needs to Happen Next

> 接下来需要做什么

So, what do companies and organizations need to be doing about this?

> 那么，企业和组织需要为此做些什么？

Experts say the first step is simply mapping where encryption lives in today’s systems.

> 专家表示，第一步就是简单地梳理当今系统中加密所在的位置。

“I’m going to get on my soapbox here: inventory,” Vaughn said. “We’ve been screaming about asset inventory for decades, and almost nobody does it well. You can’t migrate what you can’t find.”

> “我要在这里发表一番高论：清点资产，”Vaughn 说。“几十年来我们一直在呼吁资产清点，但几乎没有人做得好。你无法迁移你找不到的东西。”

Touhill said executive teams need to treat post-quantum readiness as a boardroom risk issue, protecting their most sensitive data first and checking whether third-party partners still hold critical records under vulnerable encryption.

> Touhill 表示，高管团队需要将后量子就绪视为董事会层面的风险问题，首先保护其最敏感的数据，并检查第三方合作伙伴是否仍以易受攻击的加密方式持有关键记录。

Hamid said service providers should tell users plainly what is protected and what is not, rather than rushing upgrades that leave gaps. “None of this is a reason to weaken encryption or build a backdoor. The point of the transition is to better protect people’s private communications, not to give anyone a new way to read them,” she said.

> Hamid 表示，服务提供商应明确告知用户哪些受到保护、哪些没有，而不是仓促升级留下缺口。“这些都不是削弱加密或设置后门的理由。过渡的目的是更好地保护人们的私人通信，而不是给任何人提供读取它们的新途径，”她说。

For Payer, the broader lesson is that organizations can no longer leave security behind new features on engineering roadmaps.

> 对 Payer 而言，更广泛的教训是，组织不能再把安全置于工程路线图上的新功能之后。

Whether the first real break comes from a quantum computer or an AI system probing classical math, companies that wait for that day before they start moving will already be too late.

> 无论第一次真正的破解来自量子计算机，还是来自探测经典数学的 AI 系统，那些等到那一天才开始行动的公司都将为时已晚。

Logan Kugler is a technology writer specializing in artificial intelligence based in Tampa, Florida. He has been a regular contributor to CACM for fifteen years and has written for nearly 100 major publications.

> Logan Kugler 是一位常驻佛罗里达州坦帕、专攻人工智能的技术作家。他十五年来一直是 CACM 的定期撰稿人，并为近 100 家主要出版物撰稿。

---
*英文原文版权归 Communications of the ACM 及作者所有；中文译文由 AI 辅助生成，仅供学习参考。*