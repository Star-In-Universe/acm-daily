# Software Gardening in the AI Era

## AI时代的软件园艺

**来源**：Communications of the ACM（Blog@CACM）　|　**发布**：2026-12-01 12:49（美东）　|　**北京时间**：2026-12-02 00:49　|　**作者**：Gregory Weintraub

[原文链接](https://cacm.acm.org/blogcacm/software-gardening-in-the-ai-era/)　·　生成于 2026-12-04 09:33

![思维导图](mindmap.png)

---

## 一、摘要

> 软件园艺强调基于深入理解和长期责任的持续主动维护。

主流软件开发文化常追求快速交付，导致系统健康被忽视，而AI编码代理的普及将加剧代码质量与维护问题。文章提出“软件园艺”隐喻，基于四个原则：软件是活的系统、结果不可预测、需要持续维护、开发者对系统有情感依恋。软件园丁会投入清理无用代码、升级依赖、更新文档、增强测试、审计安全、重构架构等基础实践，这些工作虽不在产品路线图中，却是系统健康的关键。作者认为，AI虽能快速生成代码，但缺乏上下文、直觉和系统性关怀，无法替代园丁角色。随着AI生成代码的爆炸式增长，技术债务和架构退化将更严重，反而会激增对具备深度系统理解和长期责任感的软件园丁的需求。

## 二、核心要点

1. 软件园艺基于四个原则：软件是活系统、结果不可预测、需要持续维护、开发者有情感依恋。
2. 主流工程文化强调快速开发（如“快速行动，打破陈规”），学术和工业界都重功能正确性而轻长期维护。
3. 软件园丁投入清理无用代码、升级依赖、更新文档、增强测试、审计安全、重构架构等基础实践。
4. AI编码代理擅长将明确规格转化为代码，但缺乏上下文、直觉和系统性关怀，难以有效培育软件生态。
5. AI生成代码的爆炸式增长将导致技术债务、废弃组件和架构退化，反而激增对软件园丁的需求。

## 三、关键词对照

| English | 中文 |
| --- | --- |
| Software Gardening | 软件园艺 |
| Technical Debt | 技术债务 |
| Code Smells | 代码异味 |
| Refactoring | 重构 |
| CI/CD | 持续集成/持续交付 |
| AI Coding Agents | AI编码代理 |
| GDPR | 通用数据保护条例 |

## 四、中英对照全文

Software gardening is a metaphor that has existed for quite some time. Surprisingly, it remains relatively unknown despite its profound relevance to modern software development. I first encountered the term several years ago as an experienced software engineer, and it resonated with me immediately.

> 软件园艺（Software Gardening）是一个存在已久的比喻。令人惊讶的是，尽管它与现代软件开发有着深刻的关联，却仍然相对鲜为人知。几年前，作为一名经验丰富的软件工程师，我第一次接触到这个术语，它立刻引起了我的共鸣。

### What is Software Gardening?
*什么是软件园艺？*

While exact definitions may vary, the main idea is based on the following four principles:

> 虽然确切的定义可能有所不同，但其核心思想基于以下四个原则：

- Living Systems: Software systems grow, change, and adapt to their environments like living gardens, rather than static traditional engineering outcomes like buildings or bridges.

  > 生命系统：软件系统像活生生的花园一样，会生长、变化并适应环境，而不是像建筑或桥梁那样静态的传统工程产物。

- Unpredictability: Outcomes in software, much like in gardens, are impossible to predict over long horizons. Components get replaced, die out, get erased by bugs, or are rejected by users.

  > 不可预测性：软件中的结果，就像花园中的结果一样，在长期范围内是无法预测的。组件会被替换、消亡、被缺陷抹去，或被用户拒绝。

- Constant Maintenance: Both domains demand continuous care. Weeding, pruning, and watering mirror the daily practice of refactoring, cleaning code smells, and managing technical debt.

  > 持续维护：两个领域都需要持续的照料。除草、修剪和浇水，对应着日常的实践：重构、清理代码异味和管理技术债务。

- Emotional Attachment: Software gardeners care deeply about their systems, which drives continuous reflection and systemic improvement.

  > 情感依恋：软件园丁深切关心他们的系统，这驱动着持续的反思和系统性的改进。

### Reflections from the Field
*来自一线的反思*

The culture of mainstream software engineering tends to emphasize rapid development, which often comes at the cost of the overall health of software systems. A well-known example of this is the famous dictum “move fast and break things.” Similarly, academic programs often prioritize teaching problem-solving, focusing on functional correctness as the primary success criterion, while they rarely expect students to maintain long-term software artifacts. A comparable trend is evident in the industry, where product managers often prioritize short-term feature delivery over long-term maintenance. As a result, developers tend to focus on immediate outputs rather than carefully managing the entire software ecosystem.

> 主流软件工程文化倾向于强调快速开发，这往往以软件系统的整体健康为代价。一个著名的例子是那句名言“快速行动，打破常规”。同样，学术课程通常优先教授解决问题，将功能正确性作为主要成功标准，而很少期望学生长期维护软件制品。行业中也有类似的趋势，产品经理往往优先考虑短期功能交付而非长期维护。因此，开发者倾向于关注即时产出，而不是精心管理整个软件生态系统。

Software gardeners, however, consistently invest in vital underlying practices. Some real-world examples include:

> 然而，软件园丁会持续投资于至关重要的底层实践。一些现实世界的例子包括：

- Removing unused code, configuration files, and abandoned database tables.

  > 移除未使用的代码、配置文件和废弃的数据库表。

- Upgrading dependencies, from minor libraries to major frameworks.

  > 升级依赖项，从次要库到主要框架。

- Updating both internal and external documentation.

  > 更新内部和外部文档。

- Enhancing test suites across unit, integration, end-to-end, and performance levels.

  > 增强单元、集成、端到端和性能级别的测试套件。

- Auditing security vulnerabilities, managing compliance (e.g., GDPR), and implementing appropriate monitoring tools.

  > 审计安全漏洞，管理合规性（例如 GDPR），并实施适当的监控工具。

- Refactoring architecture and optimizing CI/CD workflows.

  > 重构架构并优化 CI/CD 工作流。

- Staying informed about recent advancements in your field and applying them when relevant.

  > 随时了解所在领域的最新进展，并在相关时加以应用。

In large-scale systems, any one of these tasks can occupy a developer for extended periods. Yet, they are rarely included in product roadmaps, despite being crucial for maintaining system health.

> 在大型系统中，这些任务中的任何一项都可能占用开发者很长时间。然而，尽管它们对维护系统健康至关重要，却很少被纳入产品路线图。

Software gardeners also tend to hold deeper domain knowledge, resembling Yuval Noah Harari’s observation in Sapiens that human language evolved around social interest, such as gossip, which helps us remember topics we care about more easily. Because gardeners care about their systems, they are more likely to remember edge cases, past failures, and the rationale behind their designs.”

> 软件园丁也往往拥有更深的领域知识，这类似于尤瓦尔·诺亚·赫拉利在《人类简史》中的观察：人类语言是围绕社会兴趣（如八卦）进化的，这有助于我们更容易记住自己关心的话题。因为园丁关心他们的系统，所以他们更可能记住边缘情况、过去的失败以及设计背后的理由。

### Software Gardening Meets AI
*软件园艺遇上 AI*

As AI coding agents advance rapidly, a key debate is whether developers will be replaced. There is a growing consensus that translating well-defined specifications into code is largely a solved problem. For engineers whose work skews toward transactional mode, such as taking a ticket, coding, and deploying, AI poses a significant disruption.

> 随着 AI 编码代理的快速发展，一个关键争论是开发者是否会被取代。越来越多的人达成共识：将明确定义的规范转化为代码在很大程度上已是一个已解决的问题。对于工作偏向事务性模式的工程师来说，例如接工单、编码和部署，AI 构成了重大颠覆。

Software gardening, on the other hand, emphasizes ongoing, proactive maintenance and support, which is rooted in a deep understanding of the system and long-term ownership. While AI can generate code quickly, it lacks the necessary context, intuition, and systemic care required to nurture a software ecosystem effectively.

> 另一方面，软件园艺强调持续的、主动的维护和支持，这植根于对系统的深刻理解和长期所有权。虽然 AI 可以快速生成代码，但它缺乏有效培育软件生态系统所需的必要上下文、直觉和系统性关怀。

### The Coming Demand for Software Gardeners
*对软件园丁的需求即将到来*

Looking closely at the trajectory of AI code generation, I believe we are approaching a significant turning point in the evolution of software ecosystems. The widespread adoption of AI agents will inevitably lead to an explosion of new code generated at unprecedented speeds. This influx will likely produce vast amounts of poorly maintained codebases filled with technical debt, abandoned components, outdated dependencies, and architectural degradation. In fact, recent studies indicate that this trend is already appearing.

> 仔细观察 AI 代码生成的轨迹，我相信我们正接近软件生态系统演进的一个重要转折点。AI 代理的广泛采用将不可避免地导致以空前速度生成的新代码爆炸式增长。这种涌入可能会产生大量维护不善的代码库，充斥着技术债务、废弃组件、过时的依赖项和架构退化。事实上，最近的研究表明这一趋势已经出现。

Far from eliminating the need for human software professionals, this flood of AI-generated code will actually spike demand for true software gardeners: engineers equipped with deep system intimacy, emotional attachment, and the holistic vision required to garden these expanding software landscapes.

> 这波 AI 生成的代码远不会消除对人类软件专业人员的需求，反而会激增对真正的软件园丁的需求：这些工程师具备深厚的系统亲密感、情感依恋以及培育这些不断扩展的软件景观所需的整体视野。

## 附录：参考与脚注（原文）

References

1. Venners, B. Programming is Gardening, not Engineering: A Conversation with Andy Hunt and Dave Thomas, Part VII, Artima (April 14, 2003); https://www.artima.com/articles/programming-is-gardening-not-engineering

2. Papapetrou, P. Software Gardening: Yet Another Crappy Analogy or a Reality? Methods and Tools 23, 1 (2015); https://www.methodsandtools.com/PDF/mt201502.pdf

3. Atwood, J. Tending Your Software Garden, Coding Horror (Nov. 30, 2008); https://blog.codinghorror.com/tending-your-software-garden/

4. Baer, D. Mark Zuckerberg Explains Why Facebook Doesn’t ‘Move Fast And Break Things’ Anymore, Business Insider (May 2, 2014); https://www.businessinsider.com/mark-zuckerberg-on-facebooks-new-motto-2014-5

5. Harari, Y.N. Sapiens: A Brief History of Humankind. Harper. (2015)

6. Kugler, L. The End of the Coder?, Communications 69, 10 (October 2026), pp. 13-15; https://cacm.acm.org/news/the-end-of-the-coder/

7. Farrag, S.E. The Productivity-Reliability Paradox: Speciﬁcation-Driven Governance for AI-Augmented Software Development. arXiv:2605.01160 (2026).

Disclosure: Generative AI tools were used to edit this post. The author has reviewed the ﬁnal version and takes full responsibility for its content.

Disclaimer: The views expressed in this post are the author’s own and do not necessarily reﬂect the position of their employer.

Gregory “Grisha” Weintraub is a Big Data Team Lead at IBM and a Computer Science Ph.D. with over 15 years of industry experience specializing in large-scale cloud data systems.

---
*英文原文版权归 Communications of the ACM 及作者所有；中文译文由 AI 辅助生成，仅供学习参考。*