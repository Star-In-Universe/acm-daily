# How the Growing Adoption of Open-Weight LLM Models Impacts AI-Enabled Coding

## 开放权重模型如何影响AI编程

**来源**：Communications of the ACM（News）　|　**发布**：2026-12-09 14:04（美东）　|　**北京时间**：2026-12-10 02:04　|　**作者**：Amy Buttell

[原文链接](https://cacm.acm.org/news/how-the-growing-adoption-of-open-weight-llm-models-impacts-ai-enabled-coding/)　·　生成于 2026-12-10 22:54

![思维导图](mindmap.png)

---

## 一、摘要

> 开放权重模型降低AI编程成本，但带来安全与维护挑战。

随着AI编程工具如Claude Code和Codex的普及，其按token计费的模式导致企业成本激增，Uber和微软等公司已采取限制措施。开放权重LLM模型（如DeepSeek Harness、Kimi Code CLI）允许企业在自有系统上运行模型，避免意外账单，并支持混合使用开放与闭源模型。这些模型优势包括成本更低、控制力更强、可基于专有数据训练，但劣势是前期技术投入大、持续维护和安全责任重。文章指出，开放权重模型在代码补全、错误修复等任务上已足够好，但在复杂推理任务上闭源前沿模型仍领先。开发者采用混合策略：用前沿模型做规划，开放权重模型执行具体任务。成本是主要驱动因素，因为代理式AI编程消耗的token是普通代码聊天的1000倍，开放模型成本可低一半。然而，自托管也带来硬件和人力成本。总体而言，开放权重模型正成为AI编程的重要选项，但需权衡利弊。

## 二、核心要点

1. Uber在四个月内耗尽年度AI预算后限制开发者支出，微软取消Claude Code许可证转向GitHub Copilot。
2. 开放权重模型允许组织在自有系统上运行，避免按token计费的高成本，并支持混合使用开放与闭源模型。
3. 开放权重模型在代码补全、错误修复和测试生成等任务上已足够好，但复杂推理任务仍由闭源前沿模型领先。
4. 代理式AI编程消耗的token是普通代码聊天的1000倍，开放模型成本可低于前沿模型一半。
5. 自托管开放权重模型需承担硬件采购和工程维护成本，并负责安全与安全。
6. 开发者采用混合策略：用前沿模型做项目规划和任务分解，开放权重模型执行实际编码工作。

## 三、关键词对照

| English | 中文 |
| --- | --- |
| Open-weight LLM | 开放权重大语言模型 |
| Closed-weight model | 闭源权重模型 |
| Open source model | 开源模型 |
| Agentic AI-assisted coding | 代理式AI辅助编程 |
| Token-metered | 按token计费 |
| Frontier model | 前沿模型 |
| Self-hosting | 自托管 |
| Software development lifecycle | 软件开发生命周期 |

## 四、中英对照全文

As organizations double down on AI-enabled coding, frontier coding tools such as Claude Code and Codex CI tools from Anthropic and OpenAI are consuming a larger and larger portion of their software development budgets. In fact, Uber capped developer spending after exhausting its annual AI budget in four months, while Microsoft cancelled Claude Code licenses in favor of transitioning developers to GitHub Copilot.

> 随着各组织加倍投入AI赋能的编程，Anthropic和OpenAI推出的Claude Code和Codex CI工具等前沿编程工具正消耗着越来越大的软件开发预算份额。事实上，Uber在四个月内耗尽年度AI预算后便限制了开发者的支出，而微软则取消了Claude Code许可证，转而将开发者迁移至GitHub Copilot。

That’s where open-weight LLM models and tools come in. These models, which include DeepSeek Harness, Kimi Code CLI, and Muse Glimmer, allow organizations to run models and their corresponding tools on their own systems and avoid surprise bills. Frontier lab-coding tools and enterprise plans moved from bundled-usage seat plans towards token-metered between late 2025 and mid-2026, which increased costs for many organizations.

> 这正是开放权重LLM模型和工具发挥作用的地方。这些模型包括DeepSeek Harness、Kimi Code CLI和Muse Glimmer，允许组织在自己的系统上运行模型及其相应工具，避免意外账单。2025年底至2026年中，前沿实验室编程工具和企业计划从捆绑用量的席位计划转向按令牌计费，这增加了许多组织的成本。

Open-weight models offer organizations, teams, and developers many advantages, along with some drawbacks. The advantages include lower costs, the ability to mix and match both open-weight and closed models, greater control, and the ability to train models on proprietary internal data. The drawbacks include the up-front technical work of getting a model running, the ongoing maintenance involved in upkeep and troubleshooting, and the responsibility for security and safety.

> 开放权重模型为组织、团队和开发者提供了许多优势，也有一些缺点。优势包括更低的成本、能够混合搭配开放权重和闭源模型、更大的控制权，以及能够在专有内部数据上训练模型。缺点包括启动模型的前期技术工作、维护和故障排除所需的持续维护，以及安全与保障责任。

“The obvious difference between open-weight and closed-weight models is the cost. Closed-weight models typically are run by commercial companies like OpenAI and Anthropic, and they charge a pretty high price per token,” said Toby Li, assistant professor in the Department of Computer Science and Engineering at the University of Notre Dame. “Open-weight models take more effort to set up—you have to find the hardware, set it up, and configure everything, which poses a significant technical barrier as well as the amount of time involved.”

> “开放权重和闭源权重模型之间的明显区别在于成本。闭源权重模型通常由OpenAI和Anthropic等商业公司运营，它们按令牌收取相当高的价格，”圣母大学计算机科学与工程系助理教授Toby Li说。“开放权重模型需要更多精力来设置——你必须找到硬件、进行设置并配置一切，这构成了显著的技术障碍以及所需的时间投入。”

The ABCs of Closed Weight, Open Weight, Open Source Models

> 闭源权重、开放权重、开源模型的基础知识

In large language models, weights represent a model’s knowledge derived from training data, according to Stanford University Human-Centered Artificial Intelligence. In a closed LLM model, weights are proprietary and are not disclosed to the user. In open-weight LLMs, weights are published so users can download, run, study, and modify them for their own needs.

> 根据斯坦福大学以人为本人工智能研究院的说法，在大语言模型中，权重代表模型从训练数据中获得的知识。在闭源LLM模型中，权重是专有的，不向用户披露。在开放权重LLM中，权重被公开，因此用户可以下载、运行、研究并根据自身需求进行修改。

Open weight differs from open source, although the two terms are sometimes used interchangeably. Open source models disclose the training data behind the model, which is not the case for most open weight or closed frontier LLMs. Currently, there are few open source models.

> 开放权重与开源不同，尽管这两个术语有时互换使用。开源模型公开模型背后的训练数据，而大多数开放权重或闭源前沿LLM则不然。目前，开源模型很少。

An expansion of and access to open source models would catalyze innovation, said James Landay, Denning Director of the Stanford Institute for Human-Centered AI. “Any time you can see something and modify and understand something, that’s going to lead to more people with the skills to try new things,” he continued. “Right now, the number of people with the skills to build these models and understand them is in the hundreds or low thousands. Even with medium-sized models, open source is something that will lead to more knowledge spread across more people and therefore more new ideas and innovation.”

> 斯坦福以人为本人工智能研究院Denning主任James Landay表示，开源模型的扩展和获取将催化创新。“任何时候你能看到、修改和理解某样东西，都会让更多人具备尝试新事物的技能，”他继续说道。“目前，具备构建和理解这些模型技能的人数在数百或低数千人。即使是中型模型，开源也将使知识传播给更多人，从而带来更多新想法和创新。”

Mixing and Matching Frontier and Open-Weight Models

> 混合搭配前沿模型和开放权重模型

As the performance of open-weight models improves, more developers, teams, and organizations are mixing and matching open-weight and frontier models to optimize their software development lifecycle.

> 随着开放权重模型性能的提升，越来越多的开发者、团队和组织正在混合搭配开放权重和前沿模型，以优化其软件开发生命周期。

“The capability gap has narrowed dramatically on the coding tasks that matter most in practice: code completion, bug fixing, and test generation, where open-weight models are now good enough that the binding constraint is usually integration and tooling, not raw model quality,” said Karan Dhir, principal AI product manager at a large biotechnology company. “The gap persists at the frontier: the hardest reasoning-heavy coding tasks still favor the largest closed models.”

> “在实践中最关键的编程任务——代码补全、错误修复和测试生成——上，能力差距已显著缩小，开放权重模型现在足够好，通常制约因素在于集成和工具，而非原始模型质量，”一家大型生物技术公司的首席AI产品经理Karan Dhir说。“在前沿领域差距依然存在：最难的推理密集型编程任务仍然青睐最大的闭源模型。”

For Anas Bahraoui, founder of ReviewIQ, an AI code review platform, mixing and matching makes sense in terms of what actually works for a specific product. “Closed models like Claude or Gemini are convenient because you can get very strong performance without managing the infrastructure yourself,” he said. “But you are also accepting a dependency on someone else’s API, pricing, limits, and data policies.”

> 对于AI代码审查平台ReviewIQ的创始人Anas Bahraoui来说，混合搭配在特定产品的实际效果方面是合理的。“像Claude或Gemini这样的闭源模型很方便，因为你可以获得非常强大的性能，而无需自己管理基础设施，”他说。“但你也接受了对他人API、定价、限制和数据政策的依赖。”

“Open-weight models give you more control,” Bahraoui added. “You can decide where the model runs, keep sensitive code or data inside your own environment, and optimize around your own cost and latency requirements. The downside is obvious: now more of the infrastructure becomes your problem.”

> “开放权重模型给你更多控制权，”Bahraoui补充道。“你可以决定模型运行的位置，将敏感代码或数据保留在自己的环境中，并围绕自己的成本和延迟要求进行优化。缺点显而易见：现在更多的基础设施成了你的问题。”

As more developers, teams, and organizations turn to agentic AI-assisted coding, cost becomes a dominant factor in the decision between open-weight models and closed frontier models because agentic AI-assisted coding can use up to 1,000 times more tokens than code chats, according to a Microsoft and Stanford University-affiliated study. Open models can cost less than half the price of frontier coding models in agentic AI coding, according to a Faros study.

> 根据微软和斯坦福大学附属的一项研究，随着更多开发者、团队和组织转向代理式AI辅助编程，成本成为在开放权重模型和闭源前沿模型之间做决定的主导因素，因为代理式AI辅助编程使用的令牌可能比代码聊天多出1000倍。根据Faros的一项研究，在代理式AI编程中，开放模型的成本可能不到前沿编程模型的一半。

At the same time, self-hosting an open-weight model comes with costs such as the buying or leasing the sophisticated computer chips to run the model, as well as the cost of the engineers to set up, operate, and maintain the system internally.

> 同时，自托管开放权重模型也伴随着成本，例如购买或租赁运行模型所需的复杂计算机芯片，以及内部设置、操作和维护系统的工程师成本。

Leveraging Open-Weight and Frontier LLMs for Coding Success

> 利用开放权重和前沿LLM实现编程成功

As open-weight models gain sophistication and frontier models get more expensive, developers, teams, and organizations are leveraging both types of models to enhance their software development lifecycles.

> 随着开放权重模型日益精密而前沿模型变得更加昂贵，开发者、团队和组织正在利用这两种模型来增强其软件开发生命周期。

“One thing strategy developers are adopting is to use the most capable models, like Claude Fable, to do the planning around a project and break the task into smaller pieces,” said Li. “They come up with a plan of the steps they need to take to get a task done, then the open-weight models do the actual heavy lifting.”

> “策略开发者正在采用的一种方法是使用最强大的模型，如Claude Fable，来进行项目规划并将任务分解为更小的部分，”Li说。“他们制定完成任务的步骤计划，然后由开放权重模型完成实际的重头工作。”

“As the open-weight models get more and more capable, the bottleneck is less whether the model can write correct code that compiles because they can get it right nine of out ten or ninety-nine out of one-hundred times,” he added. “The problem turns more on interaction; how do you ensure what the code generated actually reflects what the developer actually wants and how do the interactions help developers to reflect on their interaction with the model to figure out what are the constraints that they want as a specification for the code. That part is where a more-capable model can be really useful.”

> “随着开放权重模型越来越强大，瓶颈不再是模型能否编写出可编译的正确代码，因为它们十次中有九次或百次中有九十九次能正确完成，”他补充道。“问题更多转向交互；你如何确保生成的代码真正反映开发者实际想要的东西，以及交互如何帮助开发者反思与模型的互动，以弄清楚他们想要作为代码规范的约束条件。这部分正是更强大的模型可以真正发挥作用的地方。”

Yermek Ibrayev, CEO at Nxivo, an AI phone receptionist for small businesses, prefers open-weight models for narrow, well-specified work such as retrieval, extraction, classification, and short tool calls. “For long-multi-file work, the frontier closed models are still clearly ahead, and that’s where we use them,” he said.

> Nxivo（面向小企业的AI电话接待员）CEO Yermek Ibrayev在检索、提取、分类和简短工具调用等狭窄、明确指定的工作上更倾向于开放权重模型。“对于长多文件工作，前沿闭源模型仍然明显领先，这就是我们使用它们的地方，”他说。

## 附录：参考与脚注（原文）

References

1. Bai, L., Huang, Z., Wang, X., Sun, J. et al. How Do AI Agents Spend Your Money? Analyzing and Predicting Token Consumption in Agentic Coding Tasks. Microsoft Research (April 2026); https://www.microsoft.com/en-us/research/publication/how-do-ai-agents-spend-your-money-analyzing-and-predicting-token-consumption-in-agentic-coding-tasks/

2. Chavez-Mattos, L. Open-Weight AI Models vs. Closed Frontier Models: How to Choose for Your Agent Stack, MindStudio.ai (July 2, 2026); https://www.mindstudio.ai/blog/open-weight-vs-closed-frontier-models-agent-stack

3. Dhaliwal, P. Open-Weight vs Closed Frontier AI Models: Which Should You Use? CodeConductor.ai (Sept. 11, 2026); https://codeconductor.ai/blog/open-weight-vs-closed-frontier-ai-models/

4. Meldiner, R. Open Source vs. Frontier Models: Which are Best for Coding? Faros (June 25, 2026); https://www.faros.ai/blog/open-models-vs-frontier-models

5. The State of Open Source AI. Mozilla.com (September 2026); https://stateofopensource.ai

6. Okemwa, K. Microsoft cancels Claude Code licenses, shifting developers to GitHub Copilot CLI—a move likely driven by financial motives. Windowscentral.com (May 15, 2026); https://www.windowscentral.com/microsoft/microsoft-cancels-claude-code-licenses-shifting-developers-to-github-copilot-cli-a-move-likely-driven-by-financial-motives

7. Uber Caps AI Coding Costs After Exhausting Annual Budget, Pymnts.com (June 26, 2026); https://www.pymnts.com/news/artificial-intelligence/2026/uber-caps-ai-coding-costs-after-using-up-annual-budget/

8. Saran, C. Gartner: AI Coding Agents Will Cost More Than Real Developers, ComputerWeekly.com (June 24, 2026); https://www.computerweekly.com/news/366645054/Gartner-AI-coding-agents-will-cost-more-than-real-developers

9. What are Weights? Stanford University Human-Centered intelligence; https://hai.stanford.edu/ai-definitions/what-are-weights

Amy Buttell is a Silver Spring, MD-based technology, legal, and business journalist, content creator, writer, and ghostwriter.

---
*英文原文版权归 Communications of the ACM 及作者所有；中文译文由 AI 辅助生成，仅供学习参考。*