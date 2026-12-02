# What AI Job Postings Ask For

## AI职位需求揭示新角色

**来源**：Communications of the ACM（Blog@CACM）　|　**发布**：2026-12-02 10:37（美东）　|　**北京时间**：2026-12-02 22:37　|　**作者**：Ana Riabova

[原文链接](https://cacm.acm.org/blogcacm/what-ai-job-postings-ask-for/)　·　生成于 2026-12-03 06:10

![思维导图](mindmap.png)

---

## 一、摘要

> 招聘数据表明，企业需要能监督AI的业务专家，而非仅会提示词的用户。

随着AI深入业务，AI赋能专员、AI业务分析师等角色涌现，但计算教育仍侧重培养AI系统构建者或仅教提示词。为厘清雇主期望，TripleTen分析了2026年7-8月美国LinkedIn上1,907条AI业务岗位招聘，覆盖AI实施、AI分析师和客户-facing AI三类。结果显示，81%的实施岗、75%的分析岗和62%的客户-facing岗要求至少一项AI技能，但提示词写作仅占15-24%。最受重视的是跨部门协调、数据分析和解释建议等软技能。将技能映射到O*NET任务和Anthropic经济指数发现，AI独立完成报告任务的比例从61%升至77%，入门级分析任务正被自动化。技术技能以API和代码为核心，集成素养成为计算基础。调查还显示，79%的员工被要求学习新技能，78%自学AI工具，平均自费1,367美元。文章建议为这一中间层设计课程，涵盖验证、集成、治理和证据四方面，并呼吁计算教育将这类专业人士视为新型计算实践者，而非单纯AI用户。

## 二、核心要点

1. TripleTen分析1,907条美国LinkedIn AI业务岗位招聘，发现81%的AI实施岗要求至少一项AI技能，但提示词写作仅占15-24%。
2. 最受雇主重视的是跨部门协调（实施岗60%）、数据分析（分析岗69%）和解释建议（客户-facing岗61%）等人际与分析技能。
3. AI独立完成报告任务的比例从2025年11月的61%升至2026年5月的77%，入门级分析任务正被自动化，可能使新毕业生更难入行。
4. 技术技能以API（26-43%）和代码（25-53%）为主，集成素养（读API、移数据、测试自动化）成为这些岗位的计算核心。
5. 调查显示79%美国全职员工被要求学习新技能，78%自学AI工具，平均自费1,367美元；87%管理者愿资助再培训。
6. 建议为AI业务中间层设计课程，涵盖验证、集成、治理和证据四方面，将职业转换者视为新型计算实践者而非零基础用户。

## 三、关键词对照

| English | 中文 |
| --- | --- |
| AI enablement specialist | AI赋能专员 |
| AI transformation lead | AI转型负责人 |
| prompting | 提示词写作 |
| AI literacy | AI素养 |
| governance | 治理 |
| verification | 验证 |
| integration literacy | 集成素养 |
| O*NET | O*NET职业数据库 |
| Anthropic Economic Index | Anthropic经济指数 |
| augmentation | 增强 |
| automation | 自动化 |

## 四、中英对照全文

AI enablement specialists, AI business analysts, AI transformation leads—these roles are opening up for people with experience in operations, finance, HR, and customer-facing work. But what should computing education offer them?

> AI赋能专员、AI业务分析师、AI转型负责人——这些职位正面向在运营、财务、人力资源和面向客户的工作中拥有经验的人开放。但计算教育应该为他们提供什么？

Most programs still focus on training engineers to build AI systems, while offering everyone else a crash course in prompting and chatbots. I wanted to understand what employers expect from the people working between those two groups, and what expertise they need to bring. At TripleTen, we read 1,907 U.S. LinkedIn job postings for AI roles in business functions, published between July 20 and August 19, 2026. At least one AI skill appears in 81% of AI implementation postings, 75% of AI analyst postings, and 62% of client-facing AI postings. Writing prompts appears in only 15% to 24% of them. The postings describe a different worker: a domain expert who supervises AI inside a business process. Computing education rarely names that role, and few training programs are built around it.

> 大多数项目仍然专注于培养工程师构建AI系统，同时为其他人提供提示工程和聊天机器人的速成课程。我想了解雇主对在这两个群体之间工作的人有什么期望，以及他们需要带来哪些专业知识。在TripleTen，我们阅读了2026年7月20日至8月19日期间发布的1,907条美国LinkedIn上业务职能中AI职位的招聘信息。至少一项AI技能出现在81%的AI实施职位、75%的AI分析师职位和62%的面向客户的AI职位中。撰写提示仅出现在其中的15%到24%。这些招聘信息描述的是另一种工作者：在业务流程内部监督AI的领域专家。计算教育很少提及这一角色，也很少有培训项目围绕它构建。

### How We Read the Postings
*我们如何解读招聘信息*

The sample covered three role families. AI implementation (616 postings) includes AI enablement, adoption, transformation, and AI operations roles. AI analyst (278) covers business and data analysts who work with AI. Client-facing AI (1,085) covers solutions engineers, AI consultants, and customer-side implementation roles. Seventy-two postings fit two families and count in both.

> 样本涵盖三个职位族。AI实施（616条招聘信息）包括AI赋能、采用、转型和AI运营职位。AI分析师（278条）涵盖与AI合作开展工作的业务和数据分析师。面向客户的AI（1,085条）涵盖解决方案工程师、AI顾问和客户侧实施职位。有72条招聘信息同时属于两个职位族，并在两者中均被计入。

We used an AI agent for evidence-based skill extraction: it read each posting in full, classified every skill as required, preferred, or mentioned only as a job duty, and attached a verbatim quote supporting each label. A script then checked all 24,671 quotes against the source postings. This validated the textual evidence, rather than the classification itself. We counted a skill as an employer demand only when it was explicitly required or preferred, keeping hiring criteria separate from descriptions of day-to-day responsibilities.

> 我们使用AI代理进行基于证据的技能提取：它完整阅读每条招聘信息，将每项技能分类为要求、优先或仅作为工作职责提及，并附上支持每个标签的逐字引用。然后，一个脚本对照源招聘信息检查了所有24,671条引用。这验证了文本证据，而非分类本身。仅当技能被明确要求或优先时，我们才将其计为雇主需求，从而将招聘标准与日常职责描述区分开来。

We then moved from skills to tasks to examine where AI is already changing the work. We mapped the skills to occupational tasks in O*NET, the U.S. Department of Labor’s occupation database, and linked those tasks to usage patterns in the Anthropic Economic Index. This let us distinguish between automation, where Claude completes a task independently, and augmentation, where it supports a person doing the work. For computing education, that distinction matters: the same skill may involve tasks professionals can delegate and others they still need to perform or supervise. These are observed usage patterns, not a measure of AI’s full capabilities or a forecast of job replacement. The analysis covers one month, one job board, and usage data from one AI provider.

> 然后，我们从技能转向任务，以考察AI已经在哪些方面改变了工作。我们将技能映射到O*NET（美国劳工部的职业数据库）中的职业任务，并将这些任务与Anthropic经济指数中的使用模式相关联。这使我们能够区分自动化（Claude独立完成任务）和增强（它支持人完成工作）。对于计算教育而言，这种区分很重要：同一项技能可能涉及专业人员可以委托的任务，以及其他他们仍需执行或监督的任务。这些是观察到的使用模式，并非对AI全部能力的衡量，也不是对工作替代的预测。分析涵盖一个月、一个招聘网站以及来自一个AI提供商的使用数据。

### Prompting Ranks Low
*提示工程排名靠后*

Prompting appears in 15–24% of postings, below AI literacy (36–48%) and using AI tools (26–47%). The term can also obscure what the work requires: framing a problem, providing context, and judging the answer demand more than a well-written prompt.

> 提示工程出现在15%至24%的招聘信息中，低于AI素养（36%至48%）和使用AI工具（26%至47%）。该术语还可能掩盖工作所需的内容：界定问题、提供上下文和判断答案，这些要求比写好提示更多。

Governance is most prominent in implementation roles (26%), compared with analyst (10%) and client-facing roles (8%). Yet verifying AI output appears in only 10–16%. Is that judgment assumed to come with domain expertise, or simply missing from how employers define these roles?

> 治理在实施职位中最为突出（26%），相比之下分析师（10%）和面向客户的职位（8%）。然而，验证AI输出仅出现在10%至16%中。这种判断是假定随领域专业知识而来，还是仅仅在雇主定义这些角色时缺失了？

Table 1. Share of postings that ask for each skill, by role family. Source: TripleTen research, 1,907 US LinkedIn postings, July 20–August 19, 2026.

> 表1. 按职位族划分，要求每项技能的招聘信息占比。来源：TripleTen研究，1,907条美国LinkedIn招聘信息，2026年7月20日至8月19日。

### The Skills AI Leaves to People
*AI留给人类的技能*

The leading requirements are coordinating departments and leadership in AI implementation roles (60%), analyzing data and drawing conclusions in analyst roles (69%), and explaining and advising in client-facing roles (61%). In every role family, interpersonal and analytical skills top the list.

> 主要要求是：在AI实施职位中协调部门和领导力（60%），在分析师职位中分析数据并得出结论（69%），在面向客户的职位中解释和提供建议（61%）。在每个职位族中，人际和分析技能都位居榜首。

Mapping these skills to O*NET tasks and Anthropic Economic Index data adds context. AI usage covers 28% of tasks associated with organizational alignment. For explaining and advising, coverage reaches 76%, but AI completes the work independently in only 47% of observed cases.

> 将这些技能映射到O*NET任务和Anthropic经济指数数据增加了背景信息。AI使用覆盖了与组织对齐相关的28%的任务。对于解释和提供建议，覆盖率达到了76%，但AI仅在47%的观察案例中独立完成工作。

### Reporting Is Leaving the Job Description
*报告正从职位描述中消失*

Preparing reports and keeping records is asked for in 3% to 23% of postings (23% for analysts), even though many postings still list it as a duty. In the Anthropic Economic Index, AI completes these tasks on its own in 73% of cases. On the reporting tasks tracked across every release of the index, that share grew from 61% to 77% between November 2025 and May 2026.

> 准备报告和保存记录在3%至23%的招聘信息中被要求（分析师为23%），尽管许多招聘信息仍将其列为职责。在Anthropic经济指数中，AI在73%的案例中自行完成这些任务。在指数每个版本中跟踪的报告任务上，这一比例在2025年11月至2026年5月期间从61%增长到77%。

Recurring reports have long been an entry-level task in analytics. As AI takes over more of them, the route into AI analyst work may run through domain experience instead: the analysis, recommendations, and process changes that come out of those reports. That favors mid-career professionals, and it could make the first job harder to land for new graduates.

> 定期报告长期以来一直是分析领域的入门级任务。随着AI接管更多此类任务，进入AI分析师工作的途径可能转而通过领域经验：从这些报告中得出的分析、建议和流程变更。这有利于职业中期专业人士，并可能使应届毕业生更难找到第一份工作。

### Technical Skills Come in Role-Shaped Bundles
*技术技能以角色形态的捆绑形式出现*

Each role family carries its own technical stack. Client-facing roles are the most technical, with code in 53% of postings and APIs in 43%. Analyst roles ask for SQL (43%) and BI tools such as Power BI and Tableau (38%). In AI implementation roles, automating processes (36%) ranks above writing code (25%).

> 每个职位族都有自己的技术栈。面向客户的职位技术性最强，53%的招聘信息要求编码，43%要求API。分析师职位要求SQL（43%）和BI工具如Power BI和Tableau（38%）。在AI实施职位中，流程自动化（36%）排名高于编写代码（25%）。

APIs (26% to 43%) and code (25% to 53%) are the only technical skills asked for in at least a quarter of postings in every family. Integration literacy (reading an API, moving data between two systems, testing an automation before it runs unattended) looks like the computing core of these jobs.

> API（26%至43%）和代码（25%至53%）是唯一在每个职位族中至少四分之一招聘信息都要求的技术技能。集成素养（阅读API、在两个系统之间移动数据、在自动化无人值守运行之前进行测试）看起来是这些工作的计算核心。

### The Missing Middle in AI Education
*AI教育中缺失的中间层*

AI training today splits into two groups: degree and engineering programs for engineers who build models, and short introductory courses on chat assistants. The postings describe a worker in between, and workers are already trying to fill that gap on their own time. In a TripleTen survey of 2,000 U.S. full-time workers, 79% said they’d been asked to learn skills for their current job, and 78% have started learning AI tools without their employer asking. They spent an average of $1,367 of their own money on work skills over the past 12 months.

> 当今的AI培训分为两组：为构建模型的工程师提供的学位和工程项目，以及关于聊天助手的短期入门课程。招聘信息描述的是介于两者之间的工作者，而工作者们已经在尝试利用自己的时间填补这一空白。在TripleTen对2,000名美国全职员工的调查中，79%表示曾被要求学习当前工作所需的技能，78%已在雇主未要求的情况下开始学习AI工具。在过去12个月中，他们平均自费1,367美元用于工作技能。

Verification is a good example of what this education needs to cover. Only 30% of managers and executives in the survey called judging whether AI output is correct an absolute must, ranking it sixth among seven skills. That is domain expertise doing technical work.

> 验证是这种教育需要涵盖内容的一个很好的例子。在调查中，只有30%的管理者和高管将判断AI输出是否正确称为绝对必须，在七项技能中排名第六。这是领域专业知识在做技术工作。

Based on the postings, a curriculum for this middle tier would cover four things:

> 基于这些招聘信息，针对这一中间层的课程将涵盖四个方面：

- Verification. Checking AI output against a control calculation or a known-good case before anyone acts on it.

  > 验证。在任何人根据AI输出采取行动之前，对照控制计算或已知良好案例进行检查。

- Integration. APIs, data movement between systems, tests for automations, and a human handoff when an agent fails.

  > 集成。API、系统间的数据移动、自动化测试，以及代理失败时的人工交接。

- Governance. Which model may touch which data, and how a solution clears security, legal, IT, and procurement.

  > 治理。哪个模型可以接触哪些数据，以及解决方案如何通过安全、法律、IT和采购的审批。

- Evidence. Projects that end with a before-and-after number on a working process, which a certificate of completion can’t show.

  > 证据。以工作流程的前后数字结束的项目，这是完成证书无法展示的。

We used this brief to shape two of TripleTen’s programs, Data Analytics and AI Automation. Both teach the AI and integration skills employers ask for, and both let students bring the business experience they already have into their projects. Other routes will look different. The design choice I’d defend is building on that experience instead of treating career switchers as if they’re starting from zero.

> 我们使用这份简报来塑造TripleTen的两个项目：数据分析和AI自动化。两者都教授雇主所需的AI和集成技能，并且都让学生将他们已有的业务经验带入项目。其他途径会有所不同。我会辩护的设计选择是建立在那种经验之上，而不是将转行者视为从零开始。

### What Computing Educators Can Take From This
*计算教育者可以从中获得什么*

Employers appear to be hiring for AI judgment inside business functions faster than computing education produces it. Engineering curricula can go deeper on systems and models, and introductory courses can keep teaching tools, but neither prepares the finance analyst who has to sign off on an AI agent’s answer or the operations lead who has to get four departments to use it.

> 雇主似乎在业务职能内部招聘AI判断力的速度，快于计算教育培养这种判断力的速度。工程课程可以在系统和模型方面更深入，入门课程可以继续教授工具，但两者都无法为必须对AI代理的答案签字批准的财务分析师，或必须让四个部门使用它的运营负责人做好准备。

Employers seem ready to share the cost. In our survey, 87% of managers and executives said their company would help pay for an employee to retrain, and 52% said it would fund the full cost. The open question for our field is whether we treat these professionals as users of AI or as a new kind of computing practitioner. Read closely, the postings point to the second.

> 雇主似乎愿意分担成本。在我们的调查中，87%的管理者和高管表示他们的公司会帮助支付员工再培训的费用，52%表示会承担全部费用。我们领域的未解问题是，我们是将这些专业人士视为AI的用户，还是视为一种新型的计算从业者。仔细阅读，招聘信息指向后者。

Ana Riabova is AI Strategy & Enablement Lead at TripleTen, a professional education platform with AI-focused programs for career growth and for tech professionals. She develops AI adoption strategies and translates research on emerging roles and employer demand into professional education.

> Ana Riabova是TripleTen的AI战略与赋能负责人，TripleTen是一个专业教育平台，提供面向职业成长和技术专业人士的AI重点课程。她制定AI采用策略，并将关于新兴角色和雇主需求的研究转化为专业教育。

---
*英文原文版权归 Communications of the ACM 及作者所有；中文译文由 AI 辅助生成，仅供学习参考。*