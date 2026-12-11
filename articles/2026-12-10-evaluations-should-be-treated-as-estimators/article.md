# Evaluations Should be Treated As Estimators

## 评估应视为估计量

**来源**：Communications of the ACM（Blog@CACM）　|　**发布**：2026-12-10 17:10（美东）　|　**北京时间**：2026-12-11 05:10　|　**作者**：Ankush Mishra

[原文链接](https://cacm.acm.org/blogcacm/evaluations-should-be-treated-as-estimators/)　·　生成于 2026-12-11 23:53

![思维导图](mindmap.png)

---

## 一、摘要

> 机器学习评估各环节皆有偏差，A/B测试并非绝对真理。

机器学习团队常依赖离线指标和在线A/B测试来评估模型，但两者结果时常矛盾。文章指出，所有评估层——离线损失、基准指标和在线实验——都是带有统计偏差、方差和盲点的估计量，而非绝对真理。证据显示：NeurIPS 2025综述发现47.8%的基准未明确定义所测现象，仅16%报告统计检验；KDD 2026论文表明在有限流量下，A/B测试因采样方差选错优胜者的概率达27.5%，高于离线IPS的9%。生产系统还面临异质处理效应、短期与长期结果背离等统计假设挑战。作者提出四项实践：为指标创建假设规范、默认报告不确定性边界、优化前测量基准效度、利用离线-在线分歧作为诊断工具。结论是应将评估视为估计量，明确假设，而非放弃基准或A/B测试。

## 二、核心要点

1. NeurIPS 2026将“数据集与基准”赛道更名为“评估与数据集”，标志评估本身成为科学研究对象。
2. Bean等2025年综述445个LLM基准，47.8%未明确定义所测抽象现象，仅16%报告统计检验或不确定性估计。
3. Konishi等KDD 2026实验显示，有限A/B流量下标准样本均值比较选错优胜者概率27.5%，离线IPS仅9%。
4. Larsen等2024年综述指出在线实验常见问题：异质处理效应、短期与长期结果背离、可选停止膨胀错误率、SUTVA违反。
5. 作者建议为每个指标创建假设规范，默认报告不确定性边界，优化前进行构造效度检查，并将离线-在线分歧作为诊断工具。

## 三、关键词对照

| English | 中文 |
| --- | --- |
| A/B testing | A/B测试 |
| estimator | 估计量 |
| construct validity | 构造效度 |
| inverse propensity scoring (IPS) | 逆倾向评分 |
| SUTVA | 稳定单元处理值假设 |
| guardrail metric | 护栏指标 |
| heterogeneous treatment effects | 异质处理效应 |

## 四、中英对照全文

Every machine learning team goes through the cycle of iterative model improvements. A candidate model is proposed, and the offline metrics look promising. The hold-out loss decreases, a benchmark metric goes up, and slice error rate holds steady. But only when the online A/B test results show the guardrail metric changing negatively does the model go back to the drawing board.

> 每个机器学习团队都会经历迭代模型改进的循环。提出一个候选模型，离线指标看起来很有希望。留出损失下降，基准指标上升，切片错误率保持稳定。但只有当在线A/B测试结果显示护栏指标出现负面变化时，模型才会被退回重做。

Working on machine learning measurement systems has made me question whether the A/B test is always ground truth. Multiple times, I have sat through launch reviews where the offline metrics and online experiments have disagreed, and the conversation runs in circles. Often neither offline metrics nor A/B online experiments are “broken;” rather, they are operating under a different set of hidden assumptions. In the end, the real issue is that all layers of the evaluation stack are estimators with their own statistical biases, variance, and blind spots.

> 从事机器学习测量系统的工作让我质疑A/B测试是否总是黄金标准。多次，我坐在发布评审中，离线指标和在线实验不一致，讨论陷入循环。通常，离线指标和A/B在线实验都没有“坏掉”；相反，它们是在一组不同的隐藏假设下运行。最终，真正的问题是评估栈的所有层都是估计器，具有各自的统计偏差、方差和盲点。

### Benchmarks as Noisy Proxies
*基准作为噪声代理*

A better approach is to treat all evaluations (offline loss, benchmark metric, and the online experiment) as estimators. Each one approximates real-world goals like helpfulness and long-term user value from noisy and biased proxies. This shift in how evaluation is viewed can be directly noted in the research community, where in March 2026, NeurIPS renamed the “Datasets and Benchmarks” track to “Evaluations & Datasets” to reflect the evolution that “evaluation itself becomes an object of scientific study.” The track chairs now ask the dataset authors to state “under what assumptions those claims are valid, and what limitations constrain them.”

> 更好的方法是将所有评估（离线损失、基准指标和在线实验）视为估计器。每一个都从噪声和偏差的代理中近似现实世界目标，如有用性和长期用户价值。这种评估视角的转变可以直接在研究界注意到，2026年3月，NeurIPS将“数据集与基准”轨道更名为“评估与数据集”，以反映“评估本身成为科学研究对象”的演变。轨道主席现在要求数据集作者陈述“这些主张在什么假设下有效，以及哪些限制约束它们。”

Benchmarks often carry the central risk of construct validity, i.e., a failure to measure what matters. This can be seen in NeurIPS 2025, Bean et al., a review of 445 large language model (LLM) benchmarks across leading venues of ML and NLP research. Among benchmarks with definitions, roughly half (47.8%) of them evaluate abstract phenomena such as “reasoning” or “harmlessness” without providing a clear or uncontested definition and only half justify whether the tasks really measure what they represent. Further, fewer than 10% utilize complete real-world tasks, and only 16% state the statistical tests or uncertainty estimates to compare results.

> 基准通常承载构念效度的核心风险，即未能测量重要内容。这可以在NeurIPS 2025，Bean等人的一项综述中看到，该综述回顾了机器学习和自然语言处理研究领先场所的445个大型语言模型（LLM）基准。在有定义的基准中，大约一半（47.8%）评估抽象现象如“推理”或“无害性”，而没有提供清晰或无争议的定义，只有一半证明任务是否真正测量它们所代表的内容。此外，不到10%使用完整的现实世界任务，只有16%陈述统计测试或不确定性估计以比较结果。

### Even A/B Tests Can Pick the Wrong Winner
*甚至A/B测试也可能选错赢家*

It is widely accepted that offline evaluations are noisy and biased, and online A/B testing provides a more reliable representation of real-world performance. Yet, a KDD 2026 paper by Konishi et al. shows that this intuition can break down when comparing two similar algorithms, under finite A/B traffic, where the sampling variance outweighs the offline bias. In their experiments, the standard A/B sample-mean comparison selected the wrong winner 27.5% of the time, compared to 9% for offline inverse propensity scoring (IPS). Each arm in the A/B test runs on an independent split of users, so sampling noise does not cancel out. Meanwhile, offline evaluation uses shared offline data inducing a positive correlation, cancelling out the sampling noise. It shows that an A/B test should be treated as a statistical estimator subject to bias and variance, instead of ground truth.

> 人们普遍认为离线评估有噪声和偏差，而在线A/B测试提供更可靠的真实世界性能表示。然而，Konishi等人在KDD 2026的论文表明，当比较两个相似算法时，在有限A/B流量下，这种直觉可能失效，因为采样方差超过离线偏差。在他们的实验中，标准A/B样本均值比较有27.5%的时间选错赢家，而离线逆倾向评分（IPS）为9%。A/B测试中的每个臂在独立的用户分割上运行，因此采样噪声不会抵消。同时，离线评估使用共享的离线数据，诱导正相关，抵消采样噪声。这表明A/B测试应被视为受偏差和方差影响的统计估计器，而不是黄金标准。

Production systems routinely strain statistical assumptions, as Larsen et al. survey in a 2024 review in The American Statistician. They mention multiple recurring fault lines in online controlled experiments: heterogeneous treatment effects, wherein subgroups respond differently from the overall treatment effect; short-term results that diverge from long-term outcomes; optional stopping that inflates error rates; and Stable Unit Treatment Value Assumption (SUTVA) violation through user leakage or interference. For example, if a ride-hailing app tests a new pricing change with treated riders booking more rides, fewer drivers are now available for the control group.

> 生产系统经常使统计假设紧张，正如Larsen等人在2024年《美国统计学家》综述中调查的那样。他们提到在线控制实验中多个反复出现的断层线：异质处理效应，其中子组反应与整体处理效应不同；短期结果与长期结果分歧；可选停止膨胀错误率；以及通过用户泄漏或干扰违反稳定单位处理价值假设（SUTVA）。例如，如果叫车应用测试新的定价变化，处理组乘客预订更多行程，对照组可用司机减少。

### Four Habits for More Trustworthy Evaluations
*四个习惯让评估更可信*

In launch reviews that I have been a part of, treating evaluations as estimators changes the conversation from “which metric is right?” to “which assumption broke?” Here are four practical guidelines I find useful:

> 在我参与的发布评审中，将评估视为估计器将对话从“哪个指标正确？”转变为“哪个假设破了？”以下是我觉得有用的四个实用指南：

- Create an assumption spec for all metrics: Before interpreting any benchmark, make a note of the target real-world quantity, observable proxy, assumptions linking them, and invalidations.

  > 为所有指标创建假设规范：在解释任何基准之前，记录目标现实世界量、可观察代理、连接它们的假设以及失效情况。

- Require uncertainty bounds and health checks by default: Report statistical tests and uncertainty bounds for offline benchmarks, and gate online experiments with health checks like A/A testing.

  > 默认要求不确定性边界和健康检查：报告离线基准的统计测试和不确定性边界，并用A/A测试等健康检查门控在线实验。

- Measure benchmark validity before optimization: Run a construct-validity check (using Bean et al.’s checklist) validating real usage that cannot be overfit.

  > 在优化前测量基准效度：运行构念效度检查（使用Bean等人的清单），验证无法过拟合的真实使用。

- Use offline-online disagreement as a diagnostic: If the offline evaluation diverges from online testing, validate and understand where the assumption was broken (offline proxy bias, interference, or other factors).

  > 将离线-在线分歧用作诊断：如果离线评估与在线测试分歧，验证并理解假设在哪里破了（离线代理偏差、干扰或其他因素）。

To make this concrete, consider a scenario: a ranking model update lowers the hold-out loss and lifts the click-through-rate over seven days in an online A/B experiment. But the guardrail metric of repeat visits is going down. Laying out the assumption spec for each estimator makes this disagreement legible:

> 具体来说，考虑一个场景：排序模型更新降低了留出损失，并在在线A/B实验中七天提高了点击率。但重复访问的护栏指标下降。为每个估计器列出假设规范使这种分歧可读：

With the assumptions outlined in the table, the team leaves with concrete next steps, such as increasing the experiment window, validating whether the repeat visits are noisy or has statistical significance, and testing whether the model is rewarding short-term behavior over long-term value.

> 根据表中概述的假设，团队带着具体的下一步离开，例如增加实验窗口，验证重复访问是否有噪声或具有统计显著性，并测试模型是否奖励短期行为而非长期价值。

Model evaluation is a leaky abstraction over the systems and people it serves. As machine learning models become more pervasive, their evaluative claims are as important as the model architecture. Benchmarks are imperfect, and A/B tests have blind spots, but neither flaw is a reason to abandon them. Rather, we should be treating evaluation as an estimator instead of ground truth and stating any assumptions made along the way.

> 模型评估是对其服务的系统和人员的泄漏抽象。随着机器学习模型变得更加普遍，它们的评估主张与模型架构一样重要。基准不完美，A/B测试有盲点，但这两个缺陷都不是放弃它们的理由。相反，我们应该将评估视为估计器而不是黄金标准，并陈述沿途所做的任何假设。

Disclosure: I used Grammarly and Gemini to fix grammatical errors and rephrasing only.

> 披露：我使用Grammarly和Gemini仅修复语法错误和重述。

## 附录：参考与脚注（原文）

## References

1. Bean, A.M. et al. Measuring what Matters: Construct Validity in Large Language Model Benchmarks. In Proceedings of the 39th Conference on Neural Information Processing Systems (NeurIPS 2025), Datasets and Benchmarks Track; https://arxiv.org/abs/2511.04703

2. Larsen, N., Stallrich, J., Sengupta, S., Deng, A. et al. Statistical Challenges in Online Controlled Experiments: A Review of A/B Testing Methodology. The American Statistician 78, 2 (2024), 135–149; https://arxiv.org/abs/2212.11366

3. Konishi, K., Ushiku, M., and Saito, Y. A More Accurate Algorithm Comparison through A/B Testing using Offline Evaluation Methods. In Proceedings of the 32nd ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD ’26); https://arxiv.org/abs/2607.01958

4. Palla, K., Schrouff, J., Drouin, A., Wu, L., et al. Introducing the Evaluations & Datasets Track at NeurIPS 2026. NeurIPS Blog (Mar. 23, 2026); https://blog.neurips.cc/2026/03/23/introducing-the-evaluations-datasets-track-at-neurips-2026/

Ankush Mishra is a Machine Learning Engineer at Google. The views expressed in this post are his own and do not represent those of his employer.

---
*英文原文版权归 Communications of the ACM 及作者所有；中文译文由 AI 辅助生成，仅供学习参考。*