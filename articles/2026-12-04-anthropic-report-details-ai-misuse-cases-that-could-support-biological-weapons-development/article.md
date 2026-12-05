# Anthropic Report Details AI Misuse Cases That Could Support Biological Weapons Development

## Anthropic 报告：AI 生物武器滥用案例

**来源**：Communications of the ACM（News）　|　**发布**：2026-12-04 14:09（美东）　|　**北京时间**：2026-12-05 02:09　|　**作者**：David Geer

[原文链接](https://cacm.acm.org/news/anthropic-report-details-ai-misuse-cases-that-could-support-biological-weapons-development/)　·　生成于 2026-12-05 16:33

![思维导图](mindmap.png)

---

## 一、摘要

> Anthropic 披露多起可能支持生物武器开发的 AI 滥用事件，凸显双重用途困境。

前沿 AI 模型可能被滥用于危险生物研究，如何区分恶意意图与学术探索成为工程难题。Anthropic 于 2025 年 9 月发布威胁情报报告，披露 2025 年 12 月至 2026 年 8 月间在七个危害领域调查的威胁活动，并阻断五起生物滥用案例，包括阻止协助起草基孔肯雅病毒功能获得实验资助申请，以及与哺乳动物适应性禽流感相关的活动，但证据未证明用户意图构建生物武器计划。文章指出，双重用途提示与合法生物医学查询难以区分，关键词过滤失效，需依赖账户级遥测（如匿名基础设施、支付来源、凭证轮换）识别意图。专家建议采用分层防御的“瑞士奶酪模型”，结合实时分类器、多轮提示工程、身份验证与可信用户模型。评估风险应测量“能力提升”，即模型是否减少湿实验室步骤所需时间、专业知识或变通方法，而非仅看单次拒绝。结论强调，需建立从提供商到组织到具名用户的归因链，对高能力生物访问实施身份验证，同时避免误伤合法科研。

## 二、核心要点

1. Anthropic 在 2025 年 12 月至 2026 年 8 月间阻断五起生物滥用案例，包括基孔肯雅病毒功能获得实验资助申请和禽流感相关活动。
2. 双重用途提示与合法生物医学查询共享词汇，关键词过滤失效，需分析多会话遥测（如匿名基础设施、支付来源、凭证轮换）判断意图。
3. 专家建议采用“瑞士奶酪模型”分层防御，结合提示过滤、身份检查、输出筛查，避免单一护栏失效导致安全 breach。
4. 评估生物风险应测量“能力提升”，即模型是否减少湿实验室步骤所需时间、专业知识或变通方法，而非仅看单次提示拒绝。
5. 对高能力生物访问应实施身份验证，建立从提供商到组织到具名用户的归因链，使可疑使用可追溯、可调查。
6. 安全控制可与“受认证允许列表”结合，匿名用户面临严格拒绝，而认证实验室研究人员可获得校准访问。

## 三、关键词对照

| English | 中文 |
| --- | --- |
| dual-use | 双重用途 |
| gain-of-function | 功能获得 |
| account telemetry | 账户遥测 |
| Swiss cheese model | 瑞士奶酪模型 |
| capability uplift | 能力提升 |
| red teaming | 红队测试 |
| attribution chain | 归因链 |
| trusted user model | 可信用户模型 |

## 四、中英对照全文

Preventing AI models from advancing hazardous biological research poses an urgent engineering challenge for frontier developers.

> 防止AI模型推动危险生物研究，是前沿开发者面临的一项紧迫工程挑战。

Frontier AI developer Anthropic identified and disrupted multiple user operations that could have supported biological-weapons development, according to a threat intelligence report it published in September.

> 前沿AI开发商Anthropic根据其9月发布的威胁情报报告，识别并阻止了多个可能支持生物武器开发的用户操作。

The report details threat investigations from December 2025 through August 2026 across seven harm domains. Anthropic disrupted five biological-misuse case studies, including a blocked request for help drafting a grant application for chikungunya virus gain-of-function experiments and activity related to mammalian-adapted avian influenza. However, evidence did not prove users intended to build bioweapon programs.

> 该报告详细介绍了2025年12月至2026年8月期间在七个危害领域开展的威胁调查。Anthropic阻止了五个生物误用案例研究，包括拦截了一项为基孔肯雅病毒功能获得性实验起草资助申请的请求，以及与哺乳动物适应性禽流感相关的活动。然而，证据并未证明用户意图建立生物武器计划。

The findings highlight the operational dilemma AI creators face when separating valid scientific inquiry from enabling hazardous operations.

> 这些发现凸显了AI创造者在区分合法科学探究与助长危险操作时面临的运营困境。

### Account-Level Telemetry and Misuse Indicators
*账户级遥测与误用指标*

Separating malicious intent from academic inquiry remains a persistent hurdle for automated defenses. Dual-use prompts mimic benign biomedical inquiry, forcing safety systems to evaluate multi-session operational context rather than single-query syntax.

> 将恶意意图与学术探究区分开来，仍是自动化防御持续面临的障碍。两用提示模仿良性生物医学探究，迫使安全系统评估多会话操作上下文，而非单次查询语法。

“At a query level, distinguishing potentially harmful dual-use biological requests from legitimate academic research is difficult,” said Uri Klempner, an AI analyst at threat research company Alice. Klempner emphasized a focus on account telemetry, such as “randomly generated personas using anonymized infrastructure” to determine user intent.

> “在查询层面，区分潜在有害的两用生物请求与合法学术研究很困难，”威胁研究公司Alice的AI分析师Uri Klempner表示。Klempner强调应关注账户遥测，例如“使用匿名基础设施随机生成的人设”，以判断用户意图。

Keyword filters can fail because legitimate biomedical literature shares vocabulary with dual-use requests. Where platform policy permits, security teams analyze multi-session telemetry to spot suspicious infrastructure patterns. Evaluating network routing, payment origin, and credential rotation helps security analysts uncover automated proxy networks that prompt-level filters can miss.

> 关键词过滤可能失效，因为合法生物医学文献与两用请求共享词汇。在平台政策允许的情况下，安全团队分析多会话遥测以发现可疑基础设施模式。评估网络路由、支付来源和凭证轮换有助于安全分析师发现提示级过滤器可能遗漏的自动化代理网络。

Jacob Krell, senior director of Secure AI Solutions and Cybersecurity at Suzu Labs, an enterprise AI security solutions provider, said platforms should monitor “query progression toward execution,” “repeated attempts after refusals,” “model switching,” and other behavioral tactics. “The purpose of these signals is to identify accounts for monitoring and referral, not for the provider to decide guilt,” Krell said.

> 企业AI安全解决方案提供商Suzu Labs的安全AI解决方案与网络安全高级总监Jacob Krell表示，平台应监控“查询向执行的推进”、“拒绝后的重复尝试”、“模型切换”及其他行为策略。“这些信号的目的是识别需要监控和转介的账户，而不是让提供商判定有罪，”Krell说。

Separating threat detection from account enforcement allows platforms to route flagged API traffic to analysts without turning classifiers into unilateral policy enforcers. Such a division maintains operational speed for standard API traffic and reserves manual review for high-consequence edge cases. Decoupling automated flagging from account revocation also protects legitimate researchers from instant, unappealable bans.

> 将威胁检测与账户执法分离，使平台能够将标记的API流量转给分析师，而不必将分类器变成单方面政策执行者。这种分工保持了标准API流量的运营速度，并将人工审查保留给高后果边缘案例。将自动标记与账户撤销解耦，也保护了合法研究人员免受即时、不可申诉的封禁。

### Real-Time Classifiers and Multi-Turn Prompt Engineering
*实时分类器与多轮提示工程*

Adversaries that attempt to bypass safeguards by using multi-turn prompt sequences can tax input/output classifiers and affect performance. Broad blocking thresholds catch subtle bypasses, but they often stop legitimate scientific workloads as well.

> 试图通过多轮提示序列绕过保障措施的对手可能给输入/输出分类器带来压力并影响性能。宽泛的阻断阈值能捕捉细微绕过，但往往也会阻止合法的科学工作负载。

Klempner said real-time safety filters have to deal with steep false-positive trade-offs when applying “broad blocking thresholds to any inputs or outputs tangentially related to biological topics.” While effective against multi-turn bypasses, this approach “inadvertently restricts legitimate scientific research,” he said.

> Klempner表示，实时安全过滤器在将“宽泛阻断阈值应用于任何与生物主题略有相关的输入或输出”时，必须应对陡峭的误报权衡。他说，这种方法虽然对多轮绕过有效，但“无意中限制了合法科学研究”。

### Layered Governance and the ‘Swiss Cheese Model‘
*分层治理与“瑞士奶酪模型”*

Vikram Venkatram, research analyst for emerging issues in biotechnology at Georgetown University’s Center for Security and Emerging Technology, advocates for a “Swiss cheese model” in which safeguards are layered so “each one’s strengths compensate for the holes in another ‘slice’.” Stacking security gates across compute tiers allows platforms to isolate dangerous capabilities without locking out accredited labs.

> 乔治城大学安全与新兴技术中心生物技术新兴问题研究分析师Vikram Venkatram倡导“瑞士奶酪模型”，即分层设置保障措施，使“每一层的优势弥补另一‘片’的漏洞”。跨计算层级堆叠安全门，使平台能够隔离危险能力，而不将认证实验室拒之门外。

This defense-in-depth approach mirrors classic network security, reducing the likelihood that a single guardrail failure results in a safety breach. Merging prompt filters, identity checks, and output screening creates redundant barriers so downstream controls intercept actionable outputs if a prompt slips past front-end filters. Intercepting unsafe model completions before final rendering protects physical laboratory environments.

> 这种纵深防御方法模仿了经典网络安全，降低了单一护栏故障导致安全漏洞的可能性。合并提示过滤器、身份检查和输出筛查可创建冗余屏障，以便在提示绕过前端过滤器时，下游控制能拦截可操作的输出。在最终渲染前拦截不安全的模型补全，可保护物理实验室环境。

To operationalize this oversight, George Mason University Biodefense Graduate Program Director Gregory Koblentz suggests a “trusted user model” paired with independent pre-release testing and authority reporting to grant access to accredited scientists while mitigating the risks of abuse.

> 为落实这一监督，乔治梅森大学生物防御研究生项目主任Gregory Koblentz建议采用“可信用户模型”，辅以独立的发布前测试和权威报告，以便在降低滥用风险的同时，向认证科学家授予访问权限。

### Measuring Actionable Capability Uplift
*衡量可操作能力提升*

Determining whether a system presents biological risks requires moving beyond simple prompt refusals. Assessing risk involves testing whether model output reduces the hours, expertise, or workarounds required during intricate wet-lab steps.

> 确定系统是否构成生物风险，需要超越简单的提示拒绝。评估风险涉及测试模型输出是否减少了复杂湿实验室步骤所需的时间、专业知识或变通方法。

“Red teams should measure capability uplift, not just whether a model refuses an isolated prompt,” said Krell. “Evaluators should compare realistic tasks with and without model access across novices, trained scientists, and experts, then measure accuracy, speed, critical errors, feasibility, and how much scarce expertise the model replaces.”

> “红队应衡量能力提升，而不仅仅是模型是否拒绝孤立提示，”Krell说。“评估者应比较新手、训练有素的科学家和专家在有和没有模型访问权限的情况下完成现实任务的表现，然后衡量准确性、速度、关键错误、可行性，以及模型替代了多少稀缺专业知识。”

Measuring capability uplift creates an empirical human-in-the-loop benchmark, testing if a system acts as an operational force multiplier rather than a basic search tool. Evaluators gauge whether models flatten skill barriers by supplying step-by-step fixes that typically demand years of wet-lab experience. Logging these speedups offers concrete evidence of threat escalation.

> 衡量能力提升创建了实证的人在环基准，测试系统是作为操作力量倍增器，还是基本搜索工具。评估者判断模型是否通过提供通常需要多年湿实验室经验的逐步修复方案来消除技能障碍。记录这些加速效果为威胁升级提供了具体证据。

According to Klempner, when red-teaming uncharacterized pathogens, safety evaluations hit a fundamental verification boundary. “If the attack pertains to novel syntheses or gain-of-function protocols, there is no way to absolutely verify veracity unless the experts perform the model’s guidance themselves; therefore, their evaluation is an approximation.” Red-teaming, he said, must instead focus on whether a model “can meaningfully reduce the expertise, time, or difficulty required for someone to make progress toward a harmful objective, novel or not.”

> 根据Klempner的说法，在对未表征病原体进行红队测试时，安全评估会遇到根本性的验证边界。“如果攻击涉及新型合成或功能获得性方案，除非专家亲自执行模型的指导，否则无法绝对验证真实性；因此，他们的评估是一种近似。”他说，红队测试必须转而关注模型是否“能有意义地减少某人朝着有害目标取得进展所需的专业知识、时间或难度，无论是否新型。”

Because validating novel pathogen protocols requires physical lab work, red teams prioritize tracking reductions in execution time and technical difficulty over verifying theoretical accuracy. Evaluators analyze how well a model streamlines experimental planning and reagent procurement for complex synthesis, anchoring safety assessments in operational risk rather than raw conversational fluency.

> 由于验证新型病原体方案需要物理实验室工作，红队优先跟踪执行时间和技术难度的降低，而非验证理论准确性。评估者分析模型在复杂合成中如何简化实验规划和试剂采购，将安全评估锚定在操作风险而非原始对话流畅度上。

### Attribution Chains and Identity-Based Access
*归因链与基于身份的访问*

Lacking identity checks, unverified operators can exploit unmonitored endpoints to refine dual-use protocol detection.

> 缺乏身份检查时，未经验证的操作者可能利用未监控的端点来完善两用方案检测。

“Verified institutional identity should be the baseline for the highest-capability biological access, creating an attribution chain from provider to organization to named user,” said Krell. “The purpose is to make suspicious use attributable and investigable, not to treat identity verification as proof of legitimate intent.”

> “经过验证的机构身份应成为最高能力生物访问的基线，创建从提供商到组织再到具名用户的归因链，”Krell说。“目的是使可疑使用可归因、可调查，而不是将身份验证视为合法意图的证明。”

This framework applies zero-trust concepts to API connections. Validated credentials still undergo continuous behavioral tracking and outlier detection. Mandatory identity binding establishes operational accountability across enterprise API subscriptions.

> 该框架将零信任概念应用于API连接。经过验证的凭证仍需接受持续行为跟踪和异常检测。强制身份绑定在企业API订阅中建立操作问责制。

Translating biosafety principles to software access, Klempner said safety controls can be paired with “a credentialed allowlist inspired by Biosafety Level frameworks.” Under this approach, safety thresholds are calibrated against user verification so that “standard or anonymous API users should face strict refusals on dual-use biological topics, while verified researchers with accredited lab affiliations can receive calibrated access for legitimate computational biology and virology.”

> Klempner表示，将生物安全原则转化为软件访问，安全控制可与“受生物安全水平框架启发的凭证化允许列表”配对。在这种方法下，安全阈值根据用户验证进行校准，因此“标准或匿名API用户应在两用生物主题上受到严格拒绝，而具有认证实验室隶属关系的已验证研究人员可获得校准访问权限，用于合法的计算生物学和病毒学研究。”

David Geer is a journalist who focuses on issues related to cybersecurity. He writes from Cleveland, OH, USA.

> David Geer是一名专注于网络安全问题的记者。他在美国俄亥俄州克利夫兰写作。

---
*英文原文版权归 Communications of the ACM 及作者所有；中文译文由 AI 辅助生成，仅供学习参考。*