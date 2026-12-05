# From AI Policies to Runtime Enforcement: Why Consent Must Become Verifiable

## 从AI政策到运行时执行：同意必须可验证

**来源**：Communications of the ACM（Blog@CACM）　|　**发布**：2026-12-04 17:04（美东）　|　**北京时间**：2026-12-05 05:04　|　**作者**：Bogdan Dutescu

[原文链接](https://cacm.acm.org/blogcacm/from-ai-policies-to-runtime-enforcement-why-consent-must-become-verifiable/)　·　生成于 2026-12-05 16:33

![思维导图](mindmap.png)

---

## 一、摘要

> AI政策需嵌入执行路径，同意应成为可验证对象。

许多组织为AI系统制定了数据访问和操作审批政策，但这些政策往往停留在文档层面，未融入软件执行流程。随着AI系统从回答问题转向执行操作，合规性通常在事后通过日志和审计来检查，难以及时阻止不当行为。作者基于其开源项目QODIQA，提出将同意（consent）作为可独立验证的数字签名对象，并在运行时进行确定性执行。系统采用Ed25519签名、确定性决策、故障关闭和哈希链审计日志等机制，确保授权可验证且不可篡改。作者在构建过程中发现测试权限隔离不足、度量标准不统一、证据引用缺失等问题，并强调语义层概率性评估与确定性核心的分离。文章认为，运行时执行和可验证记录有助于满足欧盟AI法案对可追溯性和问责的要求，但并非万能；何时将政策转化为可执行协议仍需权衡。

## 二、核心要点

1. 政策文档与软件执行脱节，导致AI系统操作合规性依赖事后审计，无法实时阻止违规。
2. QODIQA将同意设计为Ed25519签名的可移植对象，第三方无需信任操作者即可验证。
3. 执行决策完全确定性，不依赖AI模型判断授权有效性，系统故障时默认关闭。
4. 所有决策记录在哈希链审计日志中，确保历史不可篡改，便于独立审查。
5. 语义层用嵌入相似度处理自然语言同意与请求的匹配，但保持概率性，不替代确定性保证。
6. 欧盟AI法案强调可追溯性和问责，运行时执行与可验证证据可提供技术支撑，但需明确自动化边界。

## 三、关键词对照

| English | 中文 |
| --- | --- |
| Runtime Enforcement | 运行时执行 |
| Verifiable Consent | 可验证同意 |
| Ed25519 | Ed25519签名算法 |
| Deterministic Decision | 确定性决策 |
| Hash-Chained Audit Log | 哈希链审计日志 |
| Transparency Ledger | 透明度账本 |
| Fail Closed | 故障关闭 |
| Semantic Layer | 语义层 |
| Embedding Similarity | 嵌入相似度 |
| EU AI Act | 欧盟人工智能法案 |

## 四、中英对照全文

Most organizations building AI systems have policies on which data those systems may access, which actions need approval, and what an agent is allowed to do. Legal has read them, security has signed off, and they’ve been through a few rounds of internal approval. Then the software goes to production and the documents stay behind. This matters more now that AI systems do things instead of only answering questions. An application that calls a model may pull customer records, call external services, change business data or set off actions in several other systems. What the request carries is credentials, prompts, and whatever data the developer attached. The policy usually isn’t in there. So whether the rules were followed gets answered later, from logs, internal reviews, and audits. Sometimes that’s enough. Sometimes the consequences are already out in the world and all that’s left is reconstructing what happened.

> 大多数构建AI系统的组织都有政策，规定这些系统可以访问哪些数据、哪些操作需要审批，以及一个代理（agent）被允许做什么。法务部门读过这些政策，安全部门已经签字批准，它们也经过了多轮内部审批。然后软件进入生产环境，而那些文档却被留在了后面。如今AI系统不只是回答问题，还会执行操作，这一点就更加重要了。一个调用模型的应用程序可能会拉取客户记录、调用外部服务、更改业务数据，或者在多个其他系统中触发操作。请求所携带的是凭证、提示词以及开发者附加的任何数据。政策通常并不在其中。因此，规则是否被遵守，只能在事后通过日志、内部审查和审计来回答。有时这已经足够了。有时后果已经发生在现实世界中，剩下的就只有重建当时发生了什么。

I’ve spent the last year on QODIQA, an open-source project that tries to deal with this. I’m the founder, so I have an obvious interest, and I’d ask you to judge the arguments apart from the product. Policies are written for people. The systems they govern are software, and software doesn’t read. A developer with a deadline overlooks a requirement. Someone who never opened the documentation adds an integration. An agent combines several tools in a way nobody anticipated. In most cases nobody is breaking a rule on purpose; the rule just never became part of the workflow. The usual fix is more training, more reviews, stricter audits. They have value and we need them. They also mostly look at what already happened, and they do little to stop an application from running an action that should never have been allowed. If you ask people to comply, you depend on them remembering the rule and reading it the way its author meant it. If compliance is part of execution, the software checks before the action happens.

> 过去一年我一直在做QODIQA，这是一个试图解决这个问题的开源项目。我是创始人，所以有明显的利益关联，我请大家把论点与产品分开来评判。政策是为人写的。而它们所治理的系统是软件，软件不会阅读。一个面临截止日期的开发者会忽略某项要求。一个从未打开过文档的人添加了一个集成。一个代理以没人预料到的方式组合了多个工具。在大多数情况下，没有人故意违反规则；只是规则从未成为工作流的一部分。通常的解决办法是更多的培训、更多的审查、更严格的审计。它们有价值，我们也需要它们。但它们大多着眼于已经发生的事情，对于阻止应用程序执行一个本就不该被允许的操作几乎无能为力。如果你要求人们合规，你就依赖于他们记住规则并按照作者的本意去理解它。如果合规成为执行的一部分，软件会在操作发生之前进行检查。

None of this is a new idea. Open Policy Agent lets organizations define authorization rules and evaluate them where decisions are made. Guardrails filter inputs and outputs, and cloud providers tie AI services to access controls and activity logging. What I find underdeveloped, for consent in particular, is permission as a portable object that a third party can verify independently, without trusting the operator or the model, and that leaves evidence somebody can examine afterwards. QODIQA is a gateway between applications, enterprise systems, and the AI providers, agents, or models behind them. Rather than storing consent as a database value or leaving it as text inside a prompt, it treats authorization as something that can be checked and enforced while the request runs. A few engineering decisions define it.

> 这些都不是新想法。Open Policy Agent让组织能够定义授权规则，并在做出决策的地方对其进行评估。护栏（Guardrails）过滤输入和输出，云提供商将AI服务与访问控制和活动日志绑定。我认为发展不足的，特别是对于同意（consent）而言，是权限作为一种可移植的对象，第三方可以独立验证，而无需信任操作者或模型，并且留下可供他人事后检查的证据。QODIQA是应用程序、企业系统与它们背后的AI提供商、代理或模型之间的网关。它不将同意存储为数据库值或将其作为文本留在提示词中，而是将授权视为在请求运行期间可以检查和强制执行的东西。几个工程决策定义了它。

Consent is a digitally signed artifact, using Ed25519. Anyone with the public key can verify it without relying on the database that stores it. A record marked “permitted” can be edited by anyone with enough write access; with a signature, any change to the signed content can be detected.

> 同意是一个数字签名的工件，使用Ed25519。任何拥有公钥的人都可以验证它，而不依赖于存储它的数据库。一个标记为“允许”的记录可以被任何拥有足够写权限的人编辑；有了签名，对签名内容的任何更改都可以被检测到。

The enforcement decision is deterministic. The same request under the same consent conditions gets the same decision, and no AI model takes part in deciding whether authorization exists. A model can interpret language, classify information, or surface relevant context, but I don’t want it to be the final authority on whether a permission is valid. The system fails closed. If the component that holds anti-replay state becomes unavailable, execution stops. That costs some availability. Letting requests through when the system can’t tell whether they’re valid would defeat the purpose of having it. Last, every decision goes into a hash-chained audit log, backed by a transparency ledger designed so that attempts to rewrite history can be detected. I care less about collecting more logs than about someone who never operated the system being able to make use of the evidence.

> 强制执行决策是确定性的。在相同的同意条件下，相同的请求得到相同的决策，并且没有AI模型参与决定授权是否存在。模型可以解释语言、分类信息或呈现相关上下文，但我不希望它成为权限是否有效的最终权威。系统是故障关闭的。如果持有防重放状态的组件变得不可用，执行就会停止。这会损失一些可用性。当系统无法判断请求是否有效时就让它们通过，会违背拥有这个系统的目的。最后，每个决策都进入一个哈希链式审计日志，由一个透明度账本支持，其设计使得试图重写历史的行为可以被检测到。我更关心的不是收集更多日志，而是让从未操作过该系统的人能够利用这些证据。

Building all this taught me a few things I hadn’t planned on learning.

> 构建这一切教会了我一些我未曾计划要学的东西。

An audit found a permissive row-level security rule that had undermined tenant isolation. Each rule looked correct on its own. The problem only showed when we looked at how they interacted. The application seemed to work and the tests passed, and the explanation is a bit embarrassing: the tests ran under the application’s own database role, which could only see the data it was allowed to access. We were checking isolation from inside the component whose isolation we needed to establish. A test with the same privileges as the thing it tests can confirm what that component believes about its own access, and no more than that. We fixed the rule and moved the tests to an independent database role with broader visibility. Then there were the numbers. At one point my notes held three different denominators for the same detection rate, and a headline figure from an earlier version had gone stale after the reference dataset changed. I had calculated everything by hand, on different days, under different assumptions. We now have a single canonical measurement script that produces every reported figure from the same reference dataset with the same method. If a result can’t be reproduced independently, we treat it as unreliable until someone explains the discrepancy.

> 一次审计发现了一条宽松的行级安全规则，它破坏了租户隔离。每条规则单独看都是正确的。只有当我们查看它们如何交互时，问题才显现出来。应用程序似乎能工作，测试也通过了，而解释有点尴尬：测试是在应用程序自己的数据库角色下运行的，该角色只能看到它被允许访问的数据。我们是在需要建立隔离的组件内部检查隔离。一个与其测试对象具有相同权限的测试，只能确认该组件对自己访问权限的认知，仅此而已。我们修复了规则，并将测试移到一个具有更广泛可见性的独立数据库角色。然后是数字。有一段时间，我的笔记中同一个检测率有三个不同的分母，而早期版本的一个标题数字在参考数据集改变后已经过时。我是在不同的日子、不同的假设下手工计算的一切。我们现在有一个单一的规范测量脚本，用相同的方法从相同的参考数据集生成每一个报告的数字。如果一个结果不能被独立复现，我们就认为它不可靠，直到有人解释差异为止。

The one that bothered me most came later. A draft report generated by our own tooling cited an evidence reference that had never been produced. A human reviewer caught it before it went out. Since then, evidence has to exist before a claim is made, and a person reads every report before it counts as final. It adds a step. I’d still rather publish less. There’s a real limit to all of this, and it’s language. Consent agreements are usually written in natural language, which is flexible and imprecise. An agreement may prohibit moving customer data outside a region, while an application request describes the same data with different words, and a strict text comparison can miss the connection. We handle it with a semantic layer: reference expressions and embedding similarity against defined thresholds.

> 最让我不安的一个出现在后来。我们自己的工具生成的一份报告草稿引用了一个从未产生的证据引用。一位人工审查者在它发出之前发现了它。从那以后，证据必须在提出声明之前存在，并且每个人工阅读每份报告后才能算作最终版。这增加了一个步骤。我仍然宁愿少发表一些。所有这一切都有一个真正的限制，那就是语言。同意协议通常用自然语言书写，灵活但不精确。一项协议可能禁止将客户数据移出某个区域，而一个应用程序请求用不同的词语描述相同的数据，严格的文本比较可能会错过这种联系。我们用一个语义层来处理它：参考表达式和针对定义阈值的嵌入相似度。

That layer is probabilistic. It runs next to the deterministic core and doesn’t replace its guarantees. Similarity isn’t proof, and a confidence score isn’t authorization. Putting a probabilistic assessment inside a larger system doesn’t make it deterministic, and anyone building AI infrastructure should keep the different levels of assurance visible in the architecture, the documentation and the evidence.

> 那个层是概率性的。它运行在确定性核心旁边，并不取代其保证。相似性不是证明，置信度分数不是授权。将概率性评估放入更大的系统中并不会使其具有确定性，任何构建AI基础设施的人都应该在架构、文档和证据中保持不同保证级别的可见性。

Determinism has a cost, too. A system can only enforce what it can define precisely, and some situations will always need someone to interpret context, resolve ambiguity, or make a human call. We drew that line explicitly instead of claiming every case can be automated. On that last point, the EU AI Act puts growing weight on traceability, documentation, risk management, and accountability. Runtime enforcement and independently verifiable records can help show how a particular decision was handled. They don’t make a system compliant by themselves, but they give the technical side something firmer to stand on.

> 确定性也有代价。一个系统只能强制执行它能精确定义的东西，而有些情况总是需要有人来解释上下文、解决歧义或做出人工判断。我们明确地划定了这条线，而不是声称每个案例都可以自动化。关于最后一点，欧盟《人工智能法案》越来越重视可追溯性、文档、风险管理和问责制。运行时强制执行和可独立验证的记录可以帮助展示某个特定决策是如何处理的。它们本身并不能使系统合规，但它们为技术方面提供了更坚实的立足点。

If you’re building AI infrastructure, my advice is fairly plain. Put real controls in the execution path rather than relying on documents and after-the-fact reviews. Keep deterministic guarantees apart from probabilistic assessments. Make evidence checkable by others, so an organization doesn’t have to rely wholly on the word of whoever runs the system. And have your system tested with methods you didn’t design. Internal tests are necessary, but assumptions become invisible to the people who built the thing, and some of our most useful improvements came from outside scrutiny.

> 如果你正在构建AI基础设施，我的建议相当简单。将真正的控制放在执行路径中，而不是依赖文档和事后审查。将确定性保证与概率性评估分开。让证据可供他人检查，这样组织就不必完全依赖运行系统的人的说法。并且用不是你设计的方法来测试你的系统。内部测试是必要的，但假设对构建它的人来说是看不见的，而我们一些最有用的改进来自外部审查。

I don’t think every AI interaction needs another layer of authorization, or that every policy should turn into an executable protocol. Badly designed enforcement adds friction, blocks legitimate work, and can give a false sense of security. What I haven’t settled is where enforcement at the execution layer stops being worth the cost. When should a policy become a protocol, and when does enforcing it at runtime turn unnecessary or even counterproductive? If you work on AI infrastructure, security, or runtime enforcement, I’d like to hear where you draw that line.

> 我不认为每一次AI交互都需要另一层授权，也不认为每一项政策都应该变成可执行的协议。设计糟糕的强制执行会增加摩擦、阻碍合法工作，并可能给人一种虚假的安全感。我还没有解决的是，执行层的强制执行在什么时候不再值得付出成本。政策何时应该成为协议，何时在运行时强制执行它变得不必要甚至适得其反？如果你从事AI基础设施、安全或运行时强制执行方面的工作，我想听听你在哪里划这条线。

Romanian entrepreneur Bogdan Dutescu spent the last nineteen years involved in international business. About two years ago, his attention shifted to AI infrastructure and software architecture, and to how AI systems are governed and secured while they run. He founded QODIQA, an open-source project on deterministic runtime enforcement, verifiable consent, and cryptographic evidence for AI systems.

> 罗马尼亚企业家Bogdan Dutescu在过去十九年中一直参与国际业务。大约两年前，他的注意力转向了AI基础设施和软件架构，以及AI系统在运行过程中如何被治理和保护。他创立了QODIQA，这是一个关于确定性运行时强制执行、可验证同意和AI系统加密证据的开源项目。

---
*英文原文版权归 Communications of the ACM 及作者所有；中文译文由 AI 辅助生成，仅供学习参考。*