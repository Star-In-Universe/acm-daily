# Could Small Language Models be the Future of AI?

## 小语言模型能否成为AI的未来？

**来源**：Communications of the ACM（News）　|　**发布**：2026-12-11 16:56（美东）　|　**北京时间**：2026-12-12 04:56　|　**作者**：Sandrine Ceurstemont

[原文链接](https://cacm.acm.org/news/could-small-language-models-be-the-future-of-ai/)　·　生成于 2026-12-12 23:08

![思维导图](mindmap.png)

---

## 一、摘要

> 小领域模型可本地或离线运行，比大模型更私密节能。

大语言模型（LLM）的训练与运行依赖先进芯片和并行计算，数据中心消耗大量能源与土地，如何更可扩展地将AI交到用户手中成为紧迫问题。研究者因此探索小语言模型（SLM）——通常指参数少于100亿、可在笔记本或手机本地运行而无需数据中心的模型——能否胜任LLM的任务。斯坦福大学的Jon Saad-Falcon团队评估了来自不同硬件家族的20个小模型（如Google Gemma3、IBM Granite4）在百万级查询上的表现，并提出“每瓦智能”指标（准确率除以查询耗电）。结果显示，小模型能胜任超过88%的提示与推理查询，成本、能耗等节省达60%至80%，但复杂数学与编码问题仍需大模型。本地运行还便于实施护栏、观察推理过程，且小模型更易用少量高质量数据微调。世界银行鼓励在发展中国家使用可在手机本地运行的小AI以促进经济发展。佐治亚理工学院的Celine Lin等人在立场论文中主张SLM是智能体AI的未来：智能体多执行重复任务，无需大量聊天，本地运行无按token计费成本；多个专用小模型并行协作可匹配甚至超越大模型，并加速任务、善用算力。按查询难度路由到不同规模模型已成为策略，未来将出现更多领域专用小模型。Lin团队正研究不改变模型规模即可提升性能的新架构，以及降低智能体成本的方法。若这些进展实现，AI的未来或许不必绑定于越来越多的数据中心。

## 二、核心要点

1. SLM通常指参数少于100亿、可在本地设备运行而无需数据中心的模型，可节省资源。
2. 斯坦福团队评估20个小模型在百万级查询上的表现，发现其能胜任超88%的提示与推理查询。
3. 该团队提出“每瓦智能”指标，发现小模型在成本、能耗等方面节省60%至80%，但复杂数学与编码仍需大模型。
4. 本地运行便于实施护栏和监控推理过程，且小模型可用少量高质量数据微调，适配企业或人群。
5. 世界银行鼓励在发展中国家使用手机本地运行的小AI，以支持小企业、提升生产力。
6. 佐治亚理工学院Lin等人主张SLM是智能体AI的未来，多个专用小模型协作可匹配或超越大模型，并按任务难度路由模型。

## 三、关键词对照

| English | 中文 |
| --- | --- |
| Small Language Models (SLMs) | 小语言模型 |
| Large Language Models (LLMs) | 大语言模型 |
| AI agents | AI智能体 |
| parameters | 参数 |
| intelligence per watt | 每瓦智能 |
| fine-tuning | 微调 |
| guardrails | 护栏 |
| distilling | 蒸馏 |
| position paper | 立场论文 |
| token | 词元 |

## 四、中英对照全文

The adoption of AI and of AI agents has been striking and may still be in the early stages. And while it makes work and other pursuits easier, there are also concerns. Training and running LLMs that power frontier AI systems depends on advanced chips and parallel computing. The infrastructure is hosted in datacenters that use up a huge amount of energy and land.

> AI 和 AI 智能体的采用令人瞩目，且可能仍处于早期阶段。尽管它让工作和其他事务变得更轻松，但也引发了担忧。训练和运行驱动前沿 AI 系统的大语言模型（LLM）依赖于先进芯片和并行计算。这些基础设施托管在消耗大量能源和土地的数据中心里。

“Creating more scalable ways to actually put these technologies in people’s hands is becoming an imperative,” says Jon Saad-Falcon, a joint computer science Ph.D. and MBA student at Stanford University in California.

> “创造更可扩展的方式，真正把这些技术交到人们手中，正成为一种迫切需求，”加州斯坦福大学计算机科学博士与 MBA 联合项目学生 Jon Saad-Falcon 说。

Researchers have therefore been investigating whether small language models (SLMs) could be better suited to handling the same tasks as LLMs. Although the definition of an SLM can vary, it is widely considered to be a model with less than 10 billion parameters that can be run locally on devices such as laptops or smartphones, without requiring the use of datacenters. LLMs have often been used by default, but SLMs could save on resources if they can do a job just as well.

> 因此，研究人员一直在探究小语言模型（SLM）是否更适合处理与大语言模型相同的任务。尽管 SLM 的定义可能有所不同，但人们普遍认为它是参数少于 100 亿、可在笔记本电脑或智能手机等设备上本地运行而无需使用数据中心的模型。大语言模型往往被默认使用，但如果小语言模型能把工作做得同样好，就能节省资源。

Since 2023, big tech companies have been distilling their LLMs into more compact versions. In a study published last year, Saad-Falcon and his colleagues looked at how 20 smaller, local models from different hardware families, such as Google’s Gemma3 and IBM’s Granite4, performed on one million different types of queries such as chats, general reasoning tasks, and coding compared to state-of-the-art LLMs. The team also developed a metric called intelligence per watt, which is accuracy divided by the power used while answering a query, to quantify the skill of a model versus its efficiency.

> 自 2023 年以来，大型科技公司一直在将其大语言模型蒸馏为更紧凑的版本。在去年发表的一项研究中，Saad-Falcon 及其同事考察了来自不同硬件家族的 20 个更小的本地模型（如 Google 的 Gemma3 和 IBM 的 Granite4）在 100 万种不同类型的查询（如聊天、通用推理任务和编码）上与最先进的大语言模型相比的表现。该团队还开发了一项名为“每瓦智能”的指标，即准确率除以回答查询时消耗的功率，以量化模型的技能与效率之比。

The researchers found the smaller models could competently answer over 88% of prompts and reasoning queries while consuming far fewer resources than LLMs. Saad-Falcon said he was surprised by the scale of the margin when these queries were routed to SLMs. Larger models handled items the smaller models couldn’t, such as complex math and coding problems.

> 研究人员发现，这些较小的模型能够胜任地回答超过 88% 的提示和推理查询，同时消耗的资源远少于大语言模型。Saad-Falcon 表示，当这些查询被路由到小语言模型时，节省幅度之大令他惊讶。较大的模型则处理较小模型无法处理的项目，如复杂的数学和编码问题。

“I didn’t expect to see 60% to 80% savings when it came to dollar cost, energy, power, these kinds of things,” Saad-Falcon said.

> “我没想到在美元成本、能源、电力这类方面能看到 60% 到 80% 的节省，”Saad-Falcon 说。

Saad-Falcon said these findings could motivate companies to deploy SLMs more widely. There are other advantages too: running them locally is better for safety, because it is easier to implement guardrails, observe reasoning processes, and monitor their steps on a task. Smaller models also are better suited for fine-tuning since broad datasets are not needed, allowing them to be tailored to an enterprise or demographic by using a much smaller amount of high-quality, targeted data, he said.

> Saad-Falcon 表示，这些发现可能促使企业更广泛地部署小语言模型。还有其他优势：本地运行更有利于安全，因为更容易实施护栏、观察推理过程并监控模型在任务中的步骤。他说，较小的模型也更适合微调，因为不需要广泛的数据集，从而能够使用少得多的高质量、有针对性的数据，为企业或人群量身定制。

SLMs also could allow people in developing countries to access AI, which often is not possible due to poor Internet connections and apps not being available in the local language. The World Bank is encouraging the use of small AI that can run locally on mobile phones in these regions to accelerate economic development, in ways including supporting small businesses and boosting productivity.

> 小语言模型还可以让发展中国家的人们使用 AI，而由于互联网连接不佳以及应用没有本地语言版本，这往往无法实现。世界银行正在鼓励在这些地区使用可在手机上本地运行的小型 AI，以加速经济发展，方式包括支持小企业和提高生产力。

SLMs also can take on some of the tasks given to AI agents, which are typically more complex than those handled by chatbots. In a recent position paper, Celine Lin, an associate professor in the School of Computer Science at the Georgia Institute of Technology, Atlanta, and colleagues argue that SLMs are the future of agentic AI. They are often powerful enough and a more economical option than LLMs since there is no cost per token if a model is run locally. And although LLMs are better at general conversation, AI agents typically perform repetitive tasks that don’t require extensive chatting.

> 小语言模型还可以承担交给 AI 智能体的一些任务，这些任务通常比聊天机器人处理的任务更复杂。在最近的一篇立场文件中，亚特兰大佐治亚理工学院计算机科学学院副教授 Celine Lin 及其同事认为，小语言模型是智能体 AI 的未来。它们往往足够强大，而且比大语言模型更经济，因为如果模型在本地运行，就没有按 token 计费的成本。尽管大语言模型更擅长一般对话，但 AI 智能体通常执行的是不需要大量聊天的重复性任务。

“In many personal assistant tasks, most of us would just ask for daily help, let’s say to buy something online, plan a trip, or reply to an email,” said Lin. “For such real-world queries, small language models will do.”

> “在许多个人助理任务中，我们大多数人只是寻求日常帮助，比如在网上买东西、规划旅行或回复电子邮件，”Lin 说。“对于这类现实世界的查询，小语言模型就足够了。”

Making use of different-sized models on a case-by-case basis is already a strategy. Since last year, many queries sent to widely-used chatbots and AI agents are now being routed to the most appropriate model depending on their level of difficulty and whether specialized knowledge is required, such as a legal question that would be best handled by a smaller model dedicated to law.

> 根据具体情况使用不同规模的模型已经是一种策略。自去年以来，发送给广泛使用的聊天机器人和 AI 智能体的许多查询，现在会根据其难度以及是否需要专业知识（例如法律问题最好由专门处理法律的小型模型来处理）被路由到最合适的模型。

“There will be more and more specialized small language models for different domains and different tasks,” said Lin. “Even within one domain, you can specialize [a model] to handle patent applications or some accident or lawsuit issues.”

> “将会有越来越多针对不同领域和不同任务的专用小语言模型，”Lin 说。“即使在一个领域内，你也可以专门化[一个模型]来处理专利申请或某些事故或诉讼问题。”

More difficult AI agent tasks could be handled by a team of SLMs instead of an LLM. Developing larger models with more parameters that are trained using more data and compute has been a go-to strategy. But recent work by Lin and her colleagues suggests that figuring out how to best coordinate several smaller, specialized models could be a more efficient approach that has been shown to match, or even exceed, the expertise of a bigger model. Lin said many AI agents with specific roles, such as reasoning or tool calling, could work in parallel.

> 更困难的 AI 智能体任务可以由一个小语言模型团队而不是一个大语言模型来处理。开发参数更多、使用更多数据和算力训练的大型模型一直是一种首选策略。但 Lin 及其同事最近的工作表明，弄清楚如何最好地协调几个更小的专用模型可能是一种更高效的方法，已被证明能够匹配甚至超越更大模型的专长。Lin 说，许多具有特定角色（如推理或工具调用）的 AI 智能体可以并行工作。

“If we have multiple agents solving independent sub-tasks, it can also help speed up [a task] and make good use of the compute resource,” she said.

> “如果我们有多个智能体解决独立的子任务，这也有助于加速[任务]并充分利用计算资源，”她说。

Lin and her colleagues now are focusing on making SLMs even more capable and efficient. In one of their projects, they are trying to come up with novel architecture for SLMs that could improve their performance without changing their size. They also are looking at ways of reducing the cost of AI agents while maintaining the same capabilities. With such advancements, the future of AI may not be tied to more and more datacenters.

> Lin 及其同事现在正专注于让小语言模型更强大、更高效。在他们的一个项目中，他们试图为小语言模型设计新颖的架构，以在不改变其规模的情况下提高性能。他们还在研究在保持相同能力的同时降低 AI 智能体成本的方法。有了这些进步，AI 的未来可能不再与越来越多的数据中心绑定。

“I think SLMs will get better in many different ways,” said Lin. They “will be even more pervasive and [there will be] more smart ways to use them.”

> “我认为小语言模型会在许多不同方面变得更好，”Lin 说。它们“将更加普及，并且[会有]更多巧妙的使用方式。”

Sandrine Ceurstemont is a freelance science writer based in London, U.K.

> Sandrine Ceurstemont 是英国伦敦的自由科学作家。

---
*英文原文版权归 Communications of the ACM 及作者所有；中文译文由 AI 辅助生成，仅供学习参考。*