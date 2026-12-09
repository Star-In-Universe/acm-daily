# The Pilot Is the Easy Part

## 试点容易，落地难

**来源**：Communications of the ACM（Blog@CACM）　|　**发布**：2026-12-08 09:24（美东）　|　**北京时间**：2026-12-08 21:24　|　**作者**：Venkata Krishna Sai Neelisetti

[原文链接](https://cacm.acm.org/blogcacm/the-pilot-is-the-easy-part/)　·　生成于 2026-12-09 20:05

![思维导图](mindmap.png)

---

## 一、摘要

> 试点数字并非故意造假，但测量环境在正式上线日将不复存在。

许多生成式AI工具在试点阶段表现优异，但正式上线后却陷入使用停滞、覆盖率高企的困境。Gartner预测到2025年底30%的GenAI项目会失败，MIT Project NANDA分析300多个企业AI项目后发现仅约5%投入生产。问题不在模型本身，而在于缺乏反馈闭环、上下文适应和持续改进。试点环境与生产环境存在本质差异：试点测试集由易于标注的案例组成，生产数据则包含手写笔记、多车损失、诉讼文件等复杂情况；试点调整员对工具抱有期待而容忍错误，生产用户则未必；试点工作流常独立于记录系统，生产则需嵌入核心流程并接受审计。生产环境带来四类挑战：非受迫性错误（如词汇漂移、下拉选项变更导致精度泄漏）、覆盖行为（专家修正未被系统学习）、缺乏反馈闭环（覆盖未用于构建错误分类和更新评估集）、以及审计要求（如NAIC示范公告要求模型清单、独立验证、漂移监控等）。作者建议上线后不要只报告单一准确率数字，而应提供由业务负责人每周阅读的3-4行记分卡，并将覆盖原因作为产品的一部分。

## 二、核心要点

1. Gartner预测到2025年底30%的GenAI项目将失败，MIT Project NANDA发现仅约5%的企业定制AI工具投入生产。
2. 试点准确率基于500个精选案例的92%仅反映该数据集，不能预测生产表现。
3. 生产环境带来非受迫性错误、覆盖行为、缺乏反馈闭环和审计要求四类挑战。
4. 覆盖率是衡量信任度的可靠指标：过高说明工具不匹配，过低则需检查用户是否停止阅读输出。
5. NAIC示范公告已被约25个州及华盛顿特区采纳，要求AI系统具备书面程序、模型清单、独立验证和漂移监控。
6. 建议上线后使用由业务负责人每周审阅的3-4行记分卡，并确保覆盖原因一键可得。

## 三、关键词对照

| English | 中文 |
| --- | --- |
| GenAI | 生成式人工智能 |
| Pilot | 试点 |
| Production | 生产环境 |
| Override | 覆盖 |
| Feedback Loop | 反馈闭环 |
| FNOL | 首次损失通知 |
| NAIC | 美国保险监督官协会 |
| Drift Monitoring | 漂移监控 |
| Error Taxonomy | 错误分类 |
| Regression Run | 回归测试 |

## 四、中英对照全文

A few months ago, I wrote in an earlier post that you should clean up the dropdown before you ship the model. I was making a simple point: an LLM can’t be smarter than the categories you give it. But that leads to the tougher natural question: suppose you did it right, and the pilot was a success? Why do so many of those tools still get stuck?

> 几个月前，我在之前的一篇文章中写道，在发布模型之前，你应该先清理下拉菜单。我提出了一个简单的观点：LLM 的智能程度不可能超过你给它的类别。但这引出了一个更棘手的自然问题：假设你做对了，试点也成功了，为什么这么多工具仍然会卡住？

This post is my answer.

> 这篇文章就是我的回答。

Visualize the pilot review. Accuracy passed, the adjusters in the room liked it, and the steering committee said yes. Half a year later usage is stagnant, the override rate is rising, and no one has a clue when it began to turn sour. Nothing broke; it just stopped being right.

> 想象一下试点评审的场景。准确率通过了，在场的理赔员喜欢它，指导委员会也同意了。半年后，使用率停滞不前，覆盖（override）率上升，没有人知道什么时候开始变糟。没有什么东西坏掉；它只是不再正确了。

If you think that sounds extreme, you are not alone. In 2024, research firm Gartner predicted a 30% failure rate for GenAI projects by the end of 2025 and cited data issues, weak risk controls, cost, and benefit challenges. By 2025, MIT’s Project NANDA went further, analyzing over 300 publicly available efforts and finding only about 5% of custom enterprise AI tools were rolled out in production. As with other research, the culprit was not poor models, but (lack of) feedback, contextual adaptation, and ongoing improvement.

> 如果你觉得这听起来很极端，你并不孤单。2024 年，研究公司 Gartner 预测，到 2025 年底，GenAI 项目的失败率将达到 30%，并列举了数据问题、风险控制薄弱、成本和收益挑战。到 2025 年，MIT 的 Project NANDA 更进一步，分析了 300 多个公开可用的项目，发现只有约 5% 的定制企业 AI 工具在生产环境中部署。与其他研究一样，罪魁祸首不是模型差，而是（缺乏）反馈、上下文适应和持续改进。

I’ve decided to think of it like this: The pilot is wondering if the model will do the job. But production is wondering if your business can keep doing the job, week after week, with everything else around it changing. That’s a different problem, and most teams staff for only the first one.

> 我决定这样思考：试点是在问模型能否胜任工作。但生产是在问你的业务能否在周围一切都在变化的情况下，一周又一周地持续胜任工作。这是一个不同的问题，而大多数团队只为第一个问题配备了人员。

### Why the Pilot Number Fools You
*为什么试点数字会欺骗你*

I don’t think pilot numbers are intentionally dishonest, but they are measured in a universe which will cease to exist on go-live day.

> 我不认为试点数字是故意不诚实的，但它们是在一个将在上线日不复存在的宇宙中测量的。

Begin with the test set. Pilot teams assemble it from claims they can label easily, typically when they are recent, clean, and well-organized. Next comes production. They bring the rest: hand-written adjuster notes, multi-vehicle losses, litigated files, subrogation, a first notice of loss in a language nobody else tested. A 92% on 500 hand-selected claims is a fact about those 500 claims; it is not a prediction.

> 从测试集开始。试点团队从他们可以轻松标记的理赔中组装它，通常是在它们最近、干净且组织良好时。接下来是生产。他们带来了其余部分：手写的理赔员笔记、多车损失、诉讼文件、代位求偿、以其他人未测试的语言提交的首次损失通知。在 500 个手工挑选的理赔上达到 92% 是关于那 500 个理赔的事实；这不是预测。

And then there are the people. Pilot adjusters are generally the ones who signaled the button to get the digital tool in the air. They hope it will work, so they overlook errors, patching while they quietly work around the holes in the aircraft. That patience is powering the product, and no one tallies it. It’s gone the day the product hits the adjuster who never wanted it.

> 然后还有人。试点理赔员通常是那些示意按钮让数字工具升空的人。他们希望它能工作，所以他们忽略错误，在悄悄绕过飞机上的漏洞时进行修补。这种耐心是产品的动力，没有人统计它。当产品落到从未想要它的理赔员手中时，这种耐心就消失了。

And there’s rarely any “workflow” of any real substance. Most pilots are sitting beside the system of record, not within it. The result ends up in a spreadsheet or a side panel and no one has to do something with it at 4:45 on a Friday. In production it must land in the claim file, put a diary on the calendar, report to a reserve, and survive an audit.

> 而且很少有真正实质性的“工作流”。大多数试点坐在记录系统旁边，而不是在其中。结果最终出现在电子表格或侧面板中，没有人必须在周五 4：45 对它做些什么。在生产中，它必须落入理赔文件，在日历上放置日记，报告给准备金，并通过审计。

### What Production Brings that the Pilot Never Saw
*生产带来了试点从未见过的东西*

Four things do most of the damage.

> 四件事造成了大部分损害。

Unforced errors. Claim words shift by season. One big claim week can shift FNOL (First Notice of Loss) volume and diction completely overnight. A new policy form, a new state regulation, a new model vendor releases an unexpected upgrade. And the quality hit from my previous post hits here—your team member adds a new option to a dropdown, and every prompt and retrieval filter you built on the previous set of options just became a smidgeon less accurate. No error, no warning. It just leaks.

> 非受迫性错误。理赔词汇随季节变化。一个大的理赔周可以在一夜之间完全改变 FNOL（首次损失通知）的数量和措辞。新的保单形式、新的州法规、新的模型供应商发布意外升级。而我上一篇文章中提到的质量打击在这里发生——你的团队成员向下拉菜单添加了一个新选项，你基于前一组选项构建的每个提示和检索过滤器都变得稍微不那么准确。没有错误，没有警告。它只是泄漏了。

The override. In a controlled decision, it isn’t the model that’s in control, it’s the adjuster. So every override is a free label from an expert, and most products throw them all out of the window. The screen captures the click that alters a prediction, but not the rationale behind that click. I would contend the override rate is the most trustworthy metric of trust there is: if it remains high, the tool is a poor fit for the work; if it drops to near zero, resist the impulse to celebrate; investigate whether your users have essentially stopped reading your outputs.

> 覆盖。在受控决策中，控制权不在模型，而在理赔员。所以每次覆盖都是来自专家的免费标签，而大多数产品把它们全都扔出了窗外。屏幕捕获了改变预测的点击，但没有捕获该点击背后的理由。我认为覆盖率是最值得信赖的信任指标：如果它保持高位，工具就不适合这项工作；如果它降到接近零，不要急于庆祝；调查你的用户是否基本上已经停止阅读你的输出。

No feedback loop. MIT calls this a “learning gap,” but it’s usually the one of which people are least aware. The pilots finish up with a slide presentation. Production requires a weekly feedback loop: overrides are used to build an error taxonomy, the taxonomy is used to refresh the eval set, and no prompt or retrieval change ships until it clears a regression run against that set. Skip the loop, and your production model will be the best it ever was.

> 没有反馈循环。MIT 称之为“学习差距”，但这通常是人们最不了解的一个。试点以幻灯片演示结束。生产需要每周反馈循环：覆盖用于构建错误分类法，分类法用于刷新评估集，并且在对该集进行回归运行通过之前，不会发布任何提示或检索更改。跳过循环，你的生产模型将永远是最好的。

Nobody audits a pilot. Production is another matter. Since the NAIC adopted its Model Bulletin on the use of AI systems by insurers on December 4, 2023, approximately twenty-five states along with Washington, DC, have adopted it. It requires a written AI system program, a model inventory, independent validation pre-deployment, comparison of performance pre- and post-go-live, drift monitoring, and vendor management. For a GenAI claims tool, a simple test of true production worthiness is to choose any one decision and reverse-engineer it: which model version, which prompt, what context was retrieved, and who signed off on the answer? If you can’t answer, then you’re not ready.

> 没有人审计试点。生产则是另一回事。自 NAIC 于 2023 年 12 月 4 日通过其关于保险公司使用 AI 系统的模型公告以来，大约 25 个州以及华盛顿特区已经采纳了它。它要求书面的 AI 系统计划、模型清单、部署前的独立验证、上线前后性能比较、漂移监控和供应商管理。对于 GenAI 理赔工具，真正生产就绪性的简单测试是选择任何一个决策并逆向工程它：哪个模型版本、哪个提示、检索了什么上下文，以及谁签署了答案？如果你无法回答，那么你还没有准备好。

### Measure This Instead
*改为衡量这个*

The one habit I wish I could change: Please don’t report a single number for accuracy after go-live. Give me a 3-4 line scorecard that someone named on the business team reads every week. For a claims tool, this is where I’d begin.

> 我希望我能改变的一个习惯：请不要在上线后报告单一的准确率数字。给我一个 3-4 行的记分卡，由业务团队中指定的人每周阅读。对于理赔工具，我会从这里开始。

Two things make it work. You have to involve the business owner, not just the data science owner, because most of the fixes end up being a workflow adjustment, not a model adjustment. And having the purpose of an override being part of the product. If it takes you more than one click to get the reason, then you get nothing but blanks.

> 有两件事使它发挥作用。你必须让业务所有者参与，而不仅仅是数据科学所有者，因为大多数修复最终是工作流调整，而不是模型调整。并且让覆盖的目的成为产品的一部分。如果你需要超过一次点击才能获得原因，那么你得到的只是空白。

Disclosure: The author works for a large property and casualty insurer based in the U.S. Examples have been anonymized to remove references to our insurer. The language has been assisted by AI tools that the author has reviewed.

> 披露：作者在一家总部位于美国的大型财产和意外保险公司工作。示例已匿名化，以删除对我们保险公司的引用。语言已由作者审阅过的 AI 工具协助。

Venkata Krishna Sai Neelisetti is a Generative AI Product Analyst at a large property and casualty insurer based in the U.S. The views expressed in this post are solely his own. Examples have been anonymized to remove references to the insurer.

> Venkata Krishna Sai Neelisetti 是一家总部位于美国的大型财产和意外保险公司的生成式 AI 产品分析师。本文中表达的观点仅代表他本人。示例已匿名化，以删除对保险公司的引用。

---
*英文原文版权归 Communications of the ACM 及作者所有；中文译文由 AI 辅助生成，仅供学习参考。*