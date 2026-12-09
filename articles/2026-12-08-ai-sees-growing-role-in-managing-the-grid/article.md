# AI Sees Growing Role in Managing the Grid

## AI在电网管理中的角色日益凸显

**来源**：Communications of the ACM（News）　|　**发布**：2026-12-08 17:07（美东）　|　**北京时间**：2026-12-09 05:07　|　**作者**：Samuel Greengard

[原文链接](https://cacm.acm.org/news/ai-sees-growing-role-in-managing-the-grid/)　·　生成于 2026-12-09 20:05

![思维导图](mindmap.png)

---

## 一、摘要

> 公用事业公司利用机器学习预测负荷与发电，AI助力资产管理和预测性维护。

美国电网面临老化设备、数据中心激增的电力需求和极端天气的多重压力，2024年平均停电时间达11小时，较过去十年均值近乎翻倍。在此背景下，AI被用于负荷与发电预测、资产管理和预测性维护，但当前主要停留在决策支持和预测阶段，尚未进入自主控制。电网运营商对黑箱AI心存疑虑，因为电力系统要求功率平衡绝对精确，且模型在历史数据之外泛化能力有限。为提升可信度，研究者探索学习增强算法和嵌入物理约束的混合AI模型，前者在AI建议准确时采取积极行动，否则回退到基线保证；后者将电网物理方程硬编码进神经网络，确保输出自动满足约束。此外，分布式数据中心可提供时空负荷灵活性，生成式AI能加速并网请求处理。尽管算法进步显著，但真实数据、测试平台和测量工具的缺乏仍是瓶颈，电网智能化需要从设计之初就融入智能。

## 二、核心要点

1. 2024年美国用户平均停电11小时，较过去十年均值近乎翻倍，电网可靠性下降。
2. 电力行业91%的组织尝试过生成式AI，但仅7%达到高级或专家级成熟度，近半仍处早期阶段。
3. AI目前主要用于决策支持和预测，而非自主控制，因为许多AI系统缺乏正式可靠性保证。
4. 学习增强算法结合黑箱预测与传统控制，可在AI准确时积极行动，遇未知条件时回退到基线保证。
5. 混合AI模型将电网物理约束嵌入神经网络，MIT团队正开发代表电网物理的定制网络层。
6. 分布式数据中心可提供时空负荷灵活性，生成式AI如Alphabet的Tapestry能加速并网请求筛选。

## 三、关键词对照

| English | 中文 |
| --- | --- |
| smart meters | 智能电表 |
| load forecasting | 负荷预测 |
| predictive maintenance | 预测性维护 |
| learning-augmented algorithms | 学习增强算法 |
| hybrid AI models | 混合AI模型 |
| physics-based constraints | 物理约束 |
| human-in-the-loop | 人在回路 |
| interconnection requests | 并网请求 |
| microgrids | 微电网 |
| reinforcement learning | 强化学习 |

## 四、中英对照全文

Few inventions rival the complexity of the electrical grid. Industrial control systems, software, sensors, and automated relays balance generation and demand for a vast network of power plants that push electricity across hundreds of thousands of miles of transmission lines to substations, and eventually to homes and businesses. At the edge of the network, nearly 120 million smart meters collect terabytes of data every day.

> 很少有发明能像电网那样复杂。工业控制系统、软件、传感器和自动继电器为庞大的发电厂网络平衡发电与需求，将电力通过数十万英里的输电线路输送到变电站，最终到达家庭和企业。在网络边缘，近1.2亿个智能电表每天收集数TB的数据。

Together, this infrastructure keeps everything from coffee pots to datacenters operating. Yet most of the data the meters generate disappears into a black hole. Meanwhile, aging equipment, volatile demand from datacenter buildouts, and intense weather are straining systems—and diminishing reliability. The average U.S. customer experienced 11 hours of outages in 2024, nearly double the annual average of the previous decade.

> 这些基础设施共同维持着从咖啡壶到数据中心的正常运行。然而，电表产生的大部分数据却消失在一个黑洞中。与此同时，老化的设备、数据中心建设带来的波动性需求以及极端天气正在给系统带来压力——并降低可靠性。2024年，美国客户平均经历了11小时的停电，几乎是过去十年年平均水平的两倍。

Experts agree that modernizing the grid is critical, but they are also tapping another tool: AI. The technology can “turn a high volume of information into actionable decisions that are secure, safe, reliable and economically viable,” said Hao Zhu, an associate professor of electrical and computer engineering at the University of Texas at Austin. Today, utilities use machine learning to forecast load and generation, and AI aids in asset management and predictive maintenance. Soon, LLMs and AI agents could automate complex engineering tasks.

> 专家一致认为，电网现代化至关重要，但他们也在利用另一种工具：AI。该技术可以“将大量信息转化为可操作的决策，这些决策安全、可靠且经济可行，”德克萨斯大学奥斯汀分校电气与计算机工程副教授Hao Zhu表示。如今，公用事业公司使用机器学习来预测负荷和发电量，AI辅助资产管理和预测性维护。不久之后，LLM和AI代理可能会自动化复杂的工程任务。

### Power Plays
*电力博弈*

Grid management is challenging because demand fluctuates by the minute, and extreme weather events can stress a grid past the point of safe operation. Add the unpredictability of renewable power sources and a slew of datacenters going online, and utilities find themselves rebalancing supply in real time. Any error can trigger cascading failures.

> 电网管理具有挑战性，因为需求每分钟都在波动，极端天气事件可能使电网承受压力超过安全运行点。再加上可再生能源的不可预测性和大量数据中心上线，公用事业公司发现自己需要实时重新平衡供需。任何错误都可能引发连锁故障。

“In some cases, such as forecasting, AI has been used for decades, while other use cases are more nascent,” said Jeremy Renshaw, executive director of AI and quantum at the Electric Power Research Institute (EPRI). Among more than fifty organizations in the power sector, 91% have experimented with generative AI but only 7% reported advanced or expert-level maturity—and nearly half remain in the early stages, he noted.

> “在某些情况下，例如预测，AI已经使用了数十年，而其他用例则更为新兴，”电力研究所（EPRI）AI和量子执行主任Jeremy Renshaw表示。他指出，在电力行业的50多个组织中，91%尝试过生成式AI，但只有7%报告达到高级或专家级成熟度——近一半仍处于早期阶段。

At present, AI’s role remains limited. “The traditional grid is built on classical control policies and architectural guarantees that prioritize reliability and stability above all else, keeping the system running safely for the last century. AI currently resides primarily in the decision-support and forecasting phase rather than in autonomous control,” said Adam Wierman, Carl F. Braun Professor of Computing and Mathematical Sciences at Caltech.

> 目前，AI的作用仍然有限。“传统电网建立在经典控制策略和架构保证之上，这些策略和保证将可靠性和稳定性置于首位，使系统在过去一个世纪安全运行。AI目前主要处于决策支持和预测阶段，而非自主控制，”加州理工学院计算与数学科学Carl F. Braun教授Adam Wierman表示。

Grid operators are hesitant to turn over control to black-box AI because many AI systems lack formal reliability guarantees and not every failure mode is easy to define. Machine learning models aren’t built for precision, said Priya Donti, an assistant professor of electrical engineering and computer science at the Massachusetts Institute of Technology. The power flowing into any node must equal the power flowing out, “not approximately, but literally exactly,” she said. “That’s a very small target for the output of your machine learning model to hit.”

> 电网运营商不愿将控制权交给黑盒AI，因为许多AI系统缺乏正式的可靠性保证，而且并非所有故障模式都容易定义。麻省理工学院电气工程与计算机科学助理教授Priya Donti表示，机器学习模型并非为精确性而构建。流入任何节点的功率必须等于流出的功率，“不是近似，而是完全精确，”她说。“这对于机器学习模型的输出来说是一个非常小的目标。”

The problem extends beyond trust. Models are rooted in historical data. “As grid conditions stray too far outside of the training data, the model has to do more extrapolation,” Renshaw said. EPRI found that reinforcement learning models would sometimes beat humans within a specific grid layout but lost ground as operators added or subtracted components. “The grid is in constant flux with new homes, businesses, generation, and equipment being connected or disconnected,” he said.

> 问题超出了信任范畴。模型植根于历史数据。“当电网条件偏离训练数据太远时，模型必须进行更多的外推，”Renshaw说。EPRI发现，强化学习模型有时在特定电网布局中能击败人类，但随着运营商增加或减少组件而失去优势。“电网不断变化，新的家庭、企业、发电和设备的连接或断开，”他说。

### AI Charges Ahead
*AI加速前进*

Even with these obstacles, AI’s future on the grid looks bright. A key is to make systems more trustworthy. One promising method involves learning-augmented algorithms. “This line of research provides a vital bridge,” Wierman said. By combining black-box predictions and traditional control algorithms, a system can take aggressive actions when the underlying AI advice is accurate. It can also revert to baseline guarantees when the AI encounters unfamiliar conditions.

> 即使存在这些障碍，AI在电网上的未来看起来是光明的。关键是要让系统更值得信赖。一种有前景的方法涉及学习增强算法。“这一研究方向提供了重要的桥梁，”Wierman说。通过结合黑盒预测和传统控制算法，系统可以在底层AI建议准确时采取积极行动。当AI遇到不熟悉的条件时，它也可以恢复到基线保证。

At present, these next-generation algorithms reside mostly in research labs—though the same concept helps optimize video streaming, cloud scheduling, and energy storage systems. Another strategy is to use hybrid AI models that include embedded physics-based constraints. This approach could also help operators overcome skepticism about purely data-driven AI. Hybrid methods “bring us much closer to a paradigm where learned models can be trusted with safety-critical infrastructure,” Wierman said.

> 目前，这些下一代算法主要存在于研究实验室中——尽管相同的概念有助于优化视频流、云调度和储能系统。另一种策略是使用包含嵌入式物理约束的混合AI模型。这种方法还可以帮助运营商克服对纯数据驱动AI的怀疑。混合方法“让我们更接近一种范式，即学习模型可以在安全关键基础设施中得到信任，”Wierman说。

In fact, Donti’s group is focused on this exact issue. It is developing “custom neural network layers that represent the physics of the power grid,” she said. The tactic has a distinct advantage: the physics of how power flows through the grid is well understood. As a result, it’s possible to hard-code those equations directly into the model so its outputs automatically obey them.

> 事实上，Donti的团队正专注于这个确切的问题。她表示，该团队正在开发“代表电网物理特性的自定义神经网络层”。这种策略有一个明显的优势：电力在电网中流动的物理特性是众所周知的。因此，可以将这些方程直接硬编码到模型中，使其输出自动遵守这些方程。

Ironically, the same datacenters that increasingly strain the grid could also help stabilize it. Unlike conventional industrial loads that only power down or turn off, distributed datacenters could offer “space-time load flexibility,” Wierman said. It’s possible to shift computing jobs to different grid nodes or delay non-urgent training workloads.

> 具有讽刺意味的是，那些日益给电网带来压力的数据中心也可能有助于稳定电网。与仅能断电或关闭的传统工业负载不同，分布式数据中心可以提供“时空负载灵活性”，Wierman说。可以将计算任务转移到不同的电网节点，或延迟非紧急的训练工作负载。

AI could play another critical role: speeding up grid connections. Utilities typically must sort through a tangle of interconnection requests—and most have minimal staff to optimize performance. Generative AI could supercharge the task. For instance, Alphabet’s Tapestry uses AI to screen interconnection requests from power developers. “The question is how can we run these interconnection studies in a shorter amount of time,” Zhu said.

> AI可以发挥另一个关键作用：加速电网连接。公用事业公司通常必须梳理错综复杂的互联请求——而且大多数公司只有最少的人员来优化性能。生成式AI可以增强这项任务。例如，Alphabet的Tapestry使用AI来筛选电力开发商的互联请求。“问题是如何在更短的时间内运行这些互联研究，”Zhu说。

Renshaw sees AI rewiring the grid over decades. Over the short term, he said, most of the value will come from automation and information retrieval. Further out, he expects more “human-in-the-loop” systems that allow AI agents to assume a more prominent role. Eventually, he predicts that self-healing grids and greater AI autonomy could emerge. This could lead to fully automated microgrids and power systems.

> Renshaw认为AI将在几十年内重塑电网。短期内，他表示，大部分价值将来自自动化和信息检索。进一步来看，他预计会有更多“人在回路”系统，允许AI代理承担更突出的角色。最终，他预测可能会出现自愈电网和更大的AI自主性。这可能导致完全自动化的微电网和电力系统。

### Gridding for Change
*为变革而电网*

Algorithms alone won’t flip the switch on the next-generation grid. Academic researchers currently rely on large volumes of synthetic data that can’t capture everything happening on a real grid, Donti said. The field needs better data, test beds, and measurement tools. Recently, grid operators have displayed a willingness to work with her research group to explore more advanced systems, something she doubts would have happened five years ago.

> 仅靠算法无法开启下一代电网的开关。Donti表示，学术研究人员目前依赖大量合成数据，这些数据无法捕捉真实电网中发生的一切。该领域需要更好的数据、测试平台和测量工具。最近，电网运营商表现出愿意与她的研究小组合作探索更先进的系统，她怀疑这在五年前是不可能的。

The bigger lesson, Donti said, is that an AI-powered grid requires more than general-purpose AI tools. Intelligence must be designed into the grid from the start. As the stakes rise and demand for electricity grows, she is optimistic that grid operators will adapt. “The whole power industry is under pressure,” she said.

> Donti表示，更大的教训是，AI驱动的电网需要的不仅仅是通用AI工具。智能必须从一开始就设计到电网中。随着风险上升和电力需求增长，她乐观地认为电网运营商将适应。“整个电力行业都面临压力，”她说。

Samuel Greengard is an author and journalist based in West Linn, OR, USA.

> Samuel Greengard是位于美国俄勒冈州West Linn的作者和记者。

---
*英文原文版权归 Communications of the ACM 及作者所有；中文译文由 AI 辅助生成，仅供学习参考。*