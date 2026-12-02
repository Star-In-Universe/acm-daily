# The Conundrum of Repurposed Quantum Algorithms

## 量子算法复用难题

**来源**：Communications of the ACM（News）　|　**发布**：2026-12-02 12:26（美东）　|　**北京时间**：2026-12-03 00:26　|　**作者**：Mark Halper

[原文链接](https://cacm.acm.org/news/the-conundrum-of-repurposed-quantum-algorithms/)　·　生成于 2026-12-03 06:10

![思维导图](mindmap.png)

---

## 一、摘要

> 即插即用量子算法面临曲折路径。

量子计算应用常被认为需为每个场景重写算法，但美国能源部橡树岭国家实验室（ORNL）复用IBM等开发的TrimSQD算法，展示了即插即用的潜力。该算法最初由克利夫兰诊所用于模拟蛋白质与药物结合，模拟规模比此前大40倍；ORNL将其用于模拟聚变堆熔盐毯中锂、氟、铍受中子轰击后增殖氚的化学过程。两者都利用算法模拟分子与化学相互作用的能级，决定化学键能否形成。ORNL称这是概念验证，但未达到化学精度，因此2026年8月开始开发新算法以优化局部轨道。专家指出，算法移植常需大量调整，且计算机科学家与领域专家需克服语言障碍，量子直觉难以建立，使算法设计更棘手。

## 二、核心要点

1. ORNL复用TrimSQD算法模拟聚变堆熔盐FLiBe受中子轰击增殖氚的过程，证明复杂系统上概念可行。
2. 克利夫兰诊所此前用同一算法模拟两种蛋白质，规模比以往大40倍，用于药物结合研究。
3. TrimSQD基于采样量子对角化（SQD），可模拟原子与亚原子量子行为及能级，决定化学键形成。
4. ORNL承认算法未达到化学精度，2026年8月起开发新算法，以最大化纠缠和电子关联优化局部轨道。
5. 德尔夫特理工大学专家指出，算法移植常需大量调整，如QAOA用于优化需依目标重写。
6. 计算机科学家与物理、化学专家需互相学习语言，量子反直觉特性增加算法设计难度。

## 三、关键词对照

| English | 中文 |
| --- | --- |
| TrimSQD | TrimSQD算法 |
| sample-based quantum diagonalization (SQD) | 采样量子对角化 |
| variational quantum eigensolver (VQE) | 变分量子本征求解器 |
| quantum approximate optimization algorithm (QAOA) | 量子近似优化算法 |
| entanglement | 纠缠 |
| electron correlation | 电子关联 |
| chemical accuracy | 化学精度 |
| molten salt blanket | 熔盐毯 |
| tritium breeding | 氚增殖 |
| local orbitals | 局部轨道 |

## 四、中英对照全文

A common perception of the many hurdles to quantum computing is that each specific application requires some challenging reworking of an existing algorithm, if not an entirely new algorithm. But a recent repurposing by the U.S. Department of Energy’s Oak Ridge National Laboratory (ORNL) of an IBM quantum algorithm originally deployed by Cleveland Clinic for an altogether different objective demonstrated, up to a point, some promise for plug-and-play quantum algorithms.

> 对于量子计算面临的诸多障碍，一种普遍看法是，每个具体应用都需要对现有算法进行某种具有挑战性的改造，甚至需要全新的算法。但美国能源部橡树岭国家实验室（ORNL）最近重新利用IBM的一款量子算法——该算法最初由克利夫兰诊所用于完全不同的目标——在一定程度上展示了即插即用量子算法的前景。

The common usage came to light when Oak Ridge and IBM announced in July that they had used the TrimSQD quantum algorithm, jointly developed by IBM, Cleveland Clinic, and RIKEN, to simulate the chemistry of breeding tritium fuel for nuclear fusion. It was the same TrimSQD that Cleveland Clinic, two months earlier, said it had used to successfully model two different protein molecules—one that’s part of the human digestion system, and another that’s part of the human immune system—at scales never before accomplished.

> 这一常见用法在橡树岭和IBM于7月宣布时公之于众：他们使用由IBM、克利夫兰诊所和RIKEN共同开发的TrimSQD量子算法，模拟核聚变氚燃料增殖的化学过程。正是同一款TrimSQD，克利夫兰诊所两个月前表示已用它成功模拟了两种不同的蛋白质分子——一种属于人体消化系统，另一种属于人体免疫系统——规模前所未有。

Cleveland Clinic was in fact part of the ORNL/IBM project. The medical outfit’s Computational Life Sciences Department staff quantum molecular scientist Kenneth Merz and his team provided expertise on applying the algorithm to IBM and to ORNL. Both projects also used supercomputing in hybrid quantum and classical computing processes. The quantum computers in both cases were IBM superconducting models.

> 克利夫兰诊所实际上是ORNL/IBM项目的一部分。这家医疗机构的计算生命科学系员工、量子分子科学家Kenneth Merz及其团队向IBM和ORNL提供了应用该算法的专业知识。两个项目还在量子和经典混合计算过程中使用了超级计算。两次使用的量子计算机都是IBM的超导模型。

The common attribute for TrimSQD across Cleveland and ORNL was the algorithm’s ability to simulate the atomic and subatomic quantum behavior of molecular and chemical interactions. In both cases, the algorithm simulated the energy levels that can determine whether or not certain bonds can take place. One feature of quantum behavior is that on the subatomic level, orbiting electrons can variously occupy different orbital places that are associated with different energy levels.

> TrimSQD在克利夫兰和ORNL的共同特点是该算法能够模拟分子和化学相互作用的原子及亚原子量子行为。在两个案例中，该算法都模拟了能决定某些键能否形成的能级。量子行为的一个特征是，在亚原子层面，轨道电子可以占据与不同能级相关的不同轨道位置。

In ORNL’s case, the energy levels were crucial to understanding whether a molten salt blanket in a fusion reactor, when hit by neutrons, would breed tritium that would continue to fuel the fusion.

> 在ORNL的案例中，能级对于理解聚变反应堆中的熔盐包层在受到中子轰击时是否会增殖氚、从而持续为聚变提供燃料至关重要。

At Cleveland, the algorithm simulated the behavior of two biochemical proteins, with a view towards how the proteins could bind to drug candidates. The proteins it successfully modeled were roughly forty times larger than what Cleveland had previously been able to simulate.

> 在克利夫兰，该算法模拟了两种生化蛋白质的行为，着眼于这些蛋白质如何与候选药物结合。它成功模拟的蛋白质大约比克利夫兰此前能够模拟的规模大四十倍。

“The flexibility is really incredible,” said Cleveland Clinic’s Merz, referring to the broad applicability of TrimSQD.

> “这种灵活性确实令人难以置信，”克利夫兰诊所的Merz在谈到TrimSQD的广泛适用性时说。

### If At First You Don’t Succeed, Try SQD
*初次不成功，就试试SQD*

For Merz, TrimSQD marked progress over an established algorithm called VQE, which is commonly used for quantum simulations but wasn’t yielding desired results for Cleveland’s protein project.

> 对Merz来说，TrimSQD标志着相较于一种名为VQE的成熟算法的进步，后者常用于量子模拟，但在克利夫兰的蛋白质项目中未能产生理想结果。

“Then IBM and RIKEN developed this SQD, and we were off to the races,” he said. RIKEN is a Japanese government research institute.

> “后来IBM和RIKEN开发了这个SQD，我们就顺利推进了，”他说。RIKEN是日本政府的研究机构。

The SQD in TrimSQD stands for sample-based quantum diagonalization. It works by taking a small sample, or cluster, of atoms from a substance and then, using a quantum computer, running them through different possible states of energy.

> TrimSQD中的SQD代表基于采样的量子对角化。它的工作原理是从一种物质中取一小样本或原子簇，然后使用量子计算机让它们经历不同的可能能量状态。

In the case of ORNL, the algorithm reflected the energy states of a complex molten salt called FLiBe, which consists of lithium, fluoride, and beryllium. Deciphering the interactions between those when hit by a neutron, and the likelihood of them then yielding tritium, was not a task for just any algorithm. In particular, noted Tom Beck, section head for science engagement for ORNL’s National Center for Computational Sciences, fluoride’s electron behavior is very mobile across orbitals, and therefore hard to simulate.

> 在ORNL的案例中，该算法反映了名为FLiBe的复杂熔盐的能量状态，该熔盐由锂、氟化物和铍组成。解读这些物质在受到中子轰击时的相互作用，以及它们随后产生氚的可能性，并非任何算法都能胜任。ORNL国家计算科学中心科学合作部门负责人Tom Beck特别指出，氟化物的电子行为在不同轨道间非常活跃，因此难以模拟。

### From Proteins to Fusion Reactors
*从蛋白质到聚变反应堆*

“We did our analysis of the data by using the same basic algorithm that they [Cleveland Clinic] used on proteins,” said ORNL’s Beck. “There was some tweaking because of a different physical system, but the same concept applied. It was a direct translation.”

> “我们使用他们[克利夫兰诊所]用于蛋白质的相同基本算法来分析数据，”ORNL的Beck说。“由于物理系统不同，做了一些调整，但概念相同。这是一次直接移植。”

While pleased with the results, Beck acknowledged that the algorithm, in the end, was insufficiently accurate in its computation of energies involved in atomic bonding for tritium production.

> 尽管对结果感到满意，Beck承认该算法最终在计算氚生产所涉及的原子键合能量方面不够准确。

“It was a proof of concept that you can do this on a complex system,” said Beck. “We established several beachheads. But we didn’t really nail the energies, we didn’t prove that we can get chemical accuracy for proton binding.”

> “这是一个概念验证，证明你可以在复杂系统上做到这一点，”Beck说。“我们建立了几个滩头阵地。但我们并没有真正精确确定能量，我们没有证明能够达到质子键合的化学精度。”

To move beyond that beachhead and the work that transpired over the first half of 2026, ORNL in August 2026 began developing what Beck hopes will be a “brand new algorithm” intended to “optimize the construction of the local orbitals on each system based on maximizing entanglement (a quantum characteristic) and electron correlation.” Development is going well, Beck said.

> 为了超越那个滩头阵地以及2026年上半年所做的工作，ORNL于2026年8月开始开发Beck希望成为“全新算法”的东西，旨在“基于最大化纠缠（一种量子特性）和电子关联来优化每个系统上局部轨道的构建”。Beck说开发进展顺利。

### Making Adjustments
*进行调整*

Efforts to repurpose quantum algorithms is common across the industry. Sebastian Feld, associate professor in the Quantum Computing Architecture and Applications Department at Delft University of Technology in Delft, Netherlands, pointed out that considerable “adjustments” often are necessary to port an algorithm from one application to another. For example, the quantum algorithm QAOA (Quantum Approximate Optimization Algorithm), typically used for optimization applications, could require considerable reworking depending on what the user is trying to optimize.

> 重新利用量子算法的努力在整个行业很常见。荷兰代尔夫特理工大学量子计算架构与应用系副教授Sebastian Feld指出，将算法从一个应用移植到另一个应用通常需要大量“调整”。例如，通常用于优化应用的量子算法QAOA（量子近似优化算法），可能需要根据用户试图优化的内容进行大量改造。

Unlike quantum simulations that model physical systems, as at Cleveland Clinic and ORNL, optimization finds the best solution to a problem. It is applied across fields including investment portfolios, supply chain and energy logistics, and to optimize the make-up of materials for aerospace, for example.

> 与克利夫兰诊所和ORNL那样模拟物理系统的量子模拟不同，优化是寻找问题的最佳解决方案。它应用于投资组合、供应链和能源物流等领域，以及例如优化航空航天材料的组成。

“It can be hard,” said Feld, pointing out that corrosiveness, temperature, and other factors can vary tremendously in materials.

> “这可能很难，”Feld说，并指出材料中的腐蚀性、温度和其他因素可能差异巨大。

Lance Fortnow, an independent computer scientist in Chicago and former dean of Illinois Institute of Technology’s College of Computing, noted that the amount of fine tuning “depends on the application.”

> 芝加哥独立计算机科学家、伊利诺伊理工学院计算学院前院长Lance Fortnow指出，微调的量“取决于应用”。

Speak to Me

> 与我对话

Further complicating the matter is the meeting of minds that has to take place between the computer scientists and engineers developing the algorithms, and the physicists, chemists, and experts from other fields who are the end users.

> 进一步复杂化的是，开发算法的计算机科学家和工程师与作为最终用户的物理学家、化学家及其他领域专家之间必须达成共识。

“I’m a computer scientist by training,” said Feld. “Somehow I try to learn the physics language, and they try to learn the computer science language.”

> “我受的是计算机科学家训练，”Feld说。“我设法学习物理语言，而他们则设法学习计算机科学语言。”

Quantum technology and algorithms present a challenge. “It’s not like gravity, where you drop something, it falls, and you understand that,” said Fortnow. “When it comes to quantum, what happens is surprising, but surprising in certain ways and it’s very hard to get a good intuitive feeling as to what’s happening, which makes algorithm design trickier, because you have to put away some of the intuitions about how computing works.”

> 量子技术和算法带来了挑战。“这不像重力，你扔东西，它落下，你就能理解，”Fortnow说。“说到量子，发生的事情令人惊讶，但以某些方式令人惊讶，而且很难对正在发生的事情获得良好的直觉感受，这使得算法设计更加棘手，因为你必须放弃一些关于计算如何运作的直觉。”

Mark Halper is a freelance journalist based near Bristol, U.K. He covers everything from media moguls to subatomic particles.

> Mark Halper是英国布里斯托尔附近的自由记者。他报道从媒体大亨到亚原子粒子的各种话题。

---
*英文原文版权归 Communications of the ACM 及作者所有；中文译文由 AI 辅助生成，仅供学习参考。*