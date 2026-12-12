# Predicting Who Will Quit Is the Easy Part

## 预测离职容易，管理难

**来源**：Communications of the ACM（Blog@CACM）　|　**发布**：2026-12-11 15:53（美东）　|　**北京时间**：2026-12-12 03:53　|　**作者**：Madhavan Babu

[原文链接](https://cacm.acm.org/blogcacm/predicting-who-will-quit-is-the-easy-part/)　·　生成于 2026-12-12 23:08

![思维导图](mindmap.png)

---

## 一、摘要

> 小企业员工保留模型面临独特挑战。

小型企业员工流失预测模型面临独特挑战。在25人公司中，高风险名单直接指向具体个人，而非匿名统计。作者基于在印度小企业进行的研究，指出此类模型的设计需关注：谁可见个人分数、员工是否知情、预测的行动如何改变结果（表演性预测）、调查数据因知晓被用于评分而失真、推荐行动成为管理决策且可能引发公平问题。欧盟AI法案将影响工作条款的AI系统列为高风险。作者建议记录行动、明确政策、定期评估保留率，而非仅追求预测准确率。

## 二、核心要点

1. 小企业中，个人风险分数难以匿名化，可能直接暴露特定员工。
2. 基于预测采取行动会改变结果，导致模型自我实现，需记录干预措施。
3. 员工知晓调查用于风险评分后，回答可能失真，影响模型输入质量。
4. 推荐行动常成为实际决策，可能奖励‘看起来要离职’的员工，引发公平问题。
5. 欧盟AI法案将影响工作条款的AI系统列为高风险，需政策透明和可审查。
6. 评估系统应关注员工保留率变化，而非模型预测准确率。

## 三、关键词对照

| English | 中文 |
| --- | --- |
| employee attrition | 员工流失 |
| ensemble models | 集成模型 |
| performative predictions | 表演性预测 |
| retention dashboard | 保留仪表板 |
| EU AI Act | 欧盟人工智能法案 |

## 四、中英对照全文

In a company of 25 people, a list of employees at high risk of leaving is not a statistic. It is three or four names, and the manager reading it will see those people at work the next morning. That one fact changes most of what matters about a machine learning model for employee retention, and very little of it shows up in the accuracy table.

> 在一家25人的公司里，一份高风险离职员工名单不是统计数据。它是三四个名字，而读到这份名单的经理第二天早上就会在工作中看到这些人。这一事实改变了员工留任机器学习模型的大部分关键之处，而其中很少体现在准确率表格中。

Earlier this year, I co-authored a conference paper with commerce and computer science researchers in India on predicting employee attrition in small-scale enterprises. The study combined HR records with commerce data such as sales contribution and workload, trained ensemble models to give each employee a risk score, and attached suggested actions to the score: mentoring, an incentive adjustment, flexible hours. Small firms rarely have an HR analytics function, so the appeal is easy to see. What I want to look at here is the part a paper like that does not reach, which is what happens once the score is in the hands of the owner of a small manufacturing unit.

> 今年早些时候，我与印度的商业和计算机科学研究人员合著了一篇关于预测小企业员工流失的会议论文。该研究将人力资源记录与销售贡献和工作量等商业数据相结合，训练集成模型为每位员工给出风险评分，并在评分后附上建议行动：辅导、激励调整、弹性工作时间。小公司很少设有人力资源分析职能，因此其吸引力显而易见。我在这里想探讨的是这类论文未触及的部分，即当评分落到一家小型制造单位所有者手中时会发生什么。

### Small Data Means Named People
*小数据意味着具体的人*

In a large enterprise, attrition analytics tend to reach managers as aggregates: turnover by department, by tenure band, by site. Individual scores, where they exist at all, sit behind access controls, and a people-analytics team. A small firm has none of that distance. The person who reads the score also decides the bonus, assigns the shifts, and works at the next bench. Anonymization is weaker than it looks, too. In a team of eight, “Second-year sales staff with low satisfaction scores” may describe exactly one person.

> 在大型企业中，流失分析通常以汇总形式到达管理者手中：按部门、按任期段、按地点统计的离职率。个人评分即使存在，也处于访问控制之后，由人员分析团队管理。小公司没有这种距离。阅读评分的人同时也决定奖金、分配班次，并在隔壁工作台工作。匿名化也比看起来更弱。在一个八人团队中，“满意度评分低的第二年销售员工”可能恰好只描述了一个人。

So the first design questions are not about the model. Who can see an individual score? Is it displayed at all, or only used to suggest where the owner should spend time? Does the employee know the score exists? A system that answers these badly can do harm even when every prediction it makes is correct.

> 因此，首要的设计问题不在于模型。谁能看到个人评分？评分是否显示，还是仅用于建议所有者应在何处投入时间？员工是否知道评分的存在？一个在这些问题上回答不当的系统，即使其做出的每个预测都正确，也可能造成伤害。

### Acting on the Prediction Changes What It Predicts
*对预测采取行动会改变预测的内容*

A retention model exists to be acted on. If it flags someone as high-risk and the manager responds with a conversation, a raise, or a new role, the person may well stay. Was the prediction wrong, or did it work? The data alone cannot say. Perdomo and colleagues call predictions that influence the outcome they are meant to predict performative, and they show why routine retraining in that setting keeps chasing a moving target.

> 留任模型的存在是为了被采取行动。如果它将某人标记为高风险，而经理以谈话、加薪或新角色回应，此人很可能留下。预测是错了，还是起作用了？仅凭数据无法说明。Perdomo及其同事将影响其旨在预测的结果的预测称为表演性预测，并展示了为何在这种情境下常规再训练会不断追逐一个移动的目标。

This bites any design that retrains on its own history, as ours did, adding records in each cycle. After a few rounds, the labels describe what happened under the interventions, not what would have happened without them, and the model can learn that high-risk employees tend to stay because the firm kept stepping in. The fixes are practical rather than clever. Record every action taken because of a score as data, next to the outcome. Model that action explicitly instead of letting it leak into the labels. Judge the system by retention over time, not by how well it predicts its own past.

> 这会影响任何基于自身历史进行再训练的设计，正如我们的设计一样，在每个周期添加记录。几轮之后，标签描述的是干预下发生的情况，而非没有干预时会发生的情况，模型可能学到高风险员工倾向于留下，因为公司不断介入。修复方法是实用的而非巧妙的。将因评分而采取的每个行动作为数据记录在结果旁边。显式地对行动建模，而不是让它泄漏到标签中。通过随时间变化的留任率来评判系统，而不是通过它预测自身过去的准确程度。

The inputs move as well. Some of the strongest features in models like this come from employee surveys, job satisfaction above all. Once people learn that the survey feeds a flight-risk score, some of them will answer it differently. From then on the model is measuring how employees want to be seen, which is a different thing.

> 输入也会变化。此类模型中最强的一些特征来自员工调查，尤其是工作满意度。一旦人们得知调查会用于生成离职风险评分，一些人就会以不同方式回答。从那时起，模型测量的是员工希望被如何看待，这是另一回事。

### The Recommendation is the Decision
*建议就是决策*

The part of the pipeline that looks most like a convenience is the part I would treat most carefully. “High risk, low satisfaction: introduce recognition” reads like decision support. In a small firm it tends to become the decision. It also carries a fairness problem the model cannot see. If incentives follow predicted flight risk, the steady employees who never look like leaving learn that looking like leaving is how you get a raise.

> 流水线中最像便利的部分，是我会最谨慎对待的部分。“高风险、低满意度：引入认可”读起来像决策支持。在小公司里，它往往成为决策。它还带有模型无法看到的公平问题。如果激励跟随预测的离职风险，那些从不看起来要离开的稳定员工就会学到，看起来要离开才是获得加薪的方式。

Regulators have reached a similar view. The EU AI Act classifies AI systems used to make decisions affecting the terms of work relationships, or to monitor and evaluate workers’ performance and behavior, as high-risk. Few small firms with a retention dashboard would describe themselves as deploying a high-risk AI system. Whether or not the law reaches a particular firm, the point stands. A person owns that recommendation, and the logic that turns a score into an action is a policy. It should be written down, reviewed, and open to challenge, not buried as a lookup table in the software.

> 监管机构也得出了类似观点。欧盟《人工智能法案》将用于做出影响工作关系条款的决策，或用于监控和评估员工绩效与行为的人工智能系统归类为高风险。很少有部署留任仪表板的小公司会自称部署了高风险人工智能系统。无论法律是否触及特定公司，这一点都成立。一个人拥有该建议，而将评分转化为行动的逻辑是一项政策。它应该被写下来、被审查、可被质疑，而不是作为查找表埋在软件里。

### Questions I Would Ask Before Switching One On
*在启用之前我会问的问题*

- Who will see individual scores, and could anyone with access pick out a person from the aggregates?

  > 谁将看到个人评分，任何有访问权限的人能否从汇总数据中识别出某个人？

- Will employees be told the system exists and what data it uses?

  > 员工是否会被告知系统的存在及其使用的数据？

- Is every action taken because of a score recorded, so the next model can be evaluated honestly?

  > 因评分而采取的每个行动是否都被记录，以便下一个模型能被诚实评估？

- Who decides what follows a score, and how can an employee question it?

  > 谁决定评分后的行动，员工如何对此提出质疑？

- A year from now, how will you know whether retention improved, rather than whether the model agreed with itself?

  > 一年后，你将如何知道留任率是否提高，而不是模型是否与自己一致？

None of this is an argument against the technology. Small firms lose a great deal when a skilled person leaves, and a model that surfaces early signals can help an owner pay attention in time. But the accuracy table is the easy part. The prediction is about someone the owner knows, acting on it changes it, and the suggested action is a management decision. Those are design problems, and they deserve as much care as the model.

> 这一切都不是反对该技术的论据。小公司在熟练人员离开时会损失巨大，而一个能揭示早期信号的模型可以帮助所有者及时关注。但准确率表格是容易的部分。预测关乎所有者认识的人，采取行动会改变它，而建议行动是一项管理决策。这些是设计问题，值得与模型一样多的关注。

Disclosure: The author used an AI writing tool in drafting this post, has reviewed the text, and agrees with its conclusions.

> 披露：作者在起草本文时使用了人工智能写作工具，已审阅文本，并同意其结论。

## 附录：参考与脚注（原文）

References

1. Brindha Devi, E., Sanjeevan, B., Shalini, C., Babu, M. et al. Artificial intelligence with human resource management and commerce methods in small-scale industrial sectors. In Proceedings of the 2026 International Conference on Green Technologies and Sustainable Solutions (GTSS). IEEE (2026), 1068–1074; https://doi.org/10.1109/GTSS68743.2026.11679637

2. Perdomo, J.C., Zrnic, T., Mendler-Dünner, C., and Hardt, M. Performative prediction. In Proceedings of the 37th International Conference on Machine Learning. PMLR 119 (2020), 7599–7609; https://proceedings.mlr.press/v119/perdomo20a.html

3. Regulation (EU) 2024/1689 of the European Parliament and of the Council (Artificial Intelligence Act), Annex III, point 4(b). Official Journal of the European Union (2024); https://eur-lex.europa.eu/eli/reg/2024/1689/oj

Madhavan Babu is a senior cloud and data engineering practitioner with more than 24 years of experience designing and modernizing enterprise cloud, data, and AI platforms across regulated industries. He is an IEEE Senior Member, an ACM Professional Member, and a peer reviewer for ACM Transactions on Internet Technology.

---
*英文原文版权归 Communications of the ACM 及作者所有；中文译文由 AI 辅助生成，仅供学习参考。*