# Reconstructing Decisions Across Enterprise AI Systems

## 企业AI决策的跨系统重建

**来源**：Communications of the ACM（Blog@CACM）　|　**发布**：2026-12-02 16:34（美东）　|　**北京时间**：2026-12-03 04:34　|　**作者**：Sai Sandeep Koneti

[原文链接](https://cacm.acm.org/blogcacm/reconstructing-decisions-across-enterprise-ai-systems/)　·　生成于 2026-12-03 06:10

![思维导图](mindmap.png)

---

## 一、摘要

> 模型建议转化为行动时，各系统应记录什么

在企业环境中，一个业务决策往往涉及模型推荐、策略检查、人工审批和工作流执行等多个系统。当决策结果事后受到质疑时，仅靠模型输出难以还原全貌。文章提出，应为每个需解释的业务决策分配一个决策ID，并在每次系统交接处记录小型决策事件，包含事件ID、前驱事件、证据引用、授权方和确认结果等字段。通过一个发票处理示例，展示了如何区分推荐、人工审批和系统确认，并强调超时后应查询目标系统而非简单重试。文章建议选择一个有实际后果的工作流，让未参与构建的工程师根据记录重建决策，以测试记录是否充分。该方法能显示信息与权限的流转，但无法证明源数据正确或模型建议合理。

## 二、核心要点

1. 企业决策常跨多个系统，错误显示系统未必是问题根源，需追踪完整链路。
2. 现有工具如W3C PROV、Trace Context和事件溯源覆盖部分需求，但跨系统交接处的记录关联仍是难点。
3. 为每个业务决策引入决策ID，并在每次交接处记录决策事件，包含事件ID、前驱ID、证据引用、授权方和确认结果。
4. 发票案例显示，超时后应查询目标系统确认状态，而非假设失败并重试，避免重复处理。
5. 测试方法：选一个已完成决策，让未参与构建的工程师仅凭记录重建，并模拟策略变更、消息乱序等常见故障。
6. 该方法能揭示信息与权限流转，但无法证明源数据正确性或模型建议质量，且需平衡访问控制与保留策略。

## 三、关键词对照

| English | 中文 |
| --- | --- |
| Decision ID | 决策标识 |
| Event Sourcing | 事件溯源 |
| Provenance | 溯源 |
| Trace Context | 追踪上下文 |
| Idempotency Key | 幂等键 |
| System of Record | 记录系统 |
| Data Lineage | 数据血缘 |
| NIST AI Risk Management Framework | NIST AI风险管理框架 |

## 四、中英对照全文

In enterprise reporting, the system that shows the error is often not the one that caused it. I learned this the slow way.

> 在企业报表中，显示错误的系统往往不是造成错误的系统。我是通过惨痛教训才明白这一点的。

Users once started hitting an authentication failure in one of our reporting applications. The application itself wasn’t the problem. When we tested the service account outside the application and followed its dependencies, we found firewall rules on the network path blocking the traffic it needed to reach directory services. Once those rules were fixed, the error went away. Since then, I try not to stop at the first error message.

> 有一次，用户开始在我们的一个报表应用中遇到身份验证失败。应用本身没有问题。当我们在应用之外测试服务账户并追踪其依赖关系时，发现网络路径上的防火墙规则阻止了它访问目录服务所需的流量。修复这些规则后，错误就消失了。从那以后，我尽量不满足于第一个错误信息。

In an earlier HackerNoon article, I wrote about tracing a recommendation back through the data, definitions, and processing that produced it. That article focused on the trail leading to a recommendation. I want to look at the next problem: what happens when the recommendation leaves the analytics system and another application acts on it?

> 在早前的一篇 HackerNoon 文章中，我写过如何通过数据、定义和处理过程追溯一条建议的来源。那篇文章关注的是通向建议的路径。我想探讨下一个问题：当建议离开分析系统，另一个应用据此采取行动时，会发生什么？

A model recommends something, a policy service checks it, a person approves or overrides it, and a workflow writes the result into an accounting system. If someone questions the outcome a month later, the model output alone tells you very little. My question here is practical: what does each system need to record so that an engineer who didn’t build the workflow can reconstruct the decision?

> 模型推荐某件事，策略服务进行检查，人员批准或否决，工作流将结果写入会计系统。如果一个月后有人质疑结果，仅凭模型输出能告诉你的信息非常有限。我在这里的问题是实际的：每个系统需要记录什么，才能使没有构建该工作流的工程师重建决策过程？

### What Existing Tools Already Cover
*现有工具已覆盖的内容*

Quite a lot. W3C PROV gives us a vocabulary for provenance across entities, activities, and agents. W3C Trace Context standardizes how trace identifiers move between services. W3C Baggage defines a format for passing application-defined values with requests. Event sourcing and audit tables can record state changes in individual systems.

> 相当多。W3C PROV 为我们提供了跨实体、活动和代理的来源词汇表。W3C Trace Context 标准化了跟踪标识符在服务之间的传递方式。W3C Baggage 定义了随请求传递应用定义值的格式。事件溯源和审计表可以记录单个系统中的状态变化。

These tools cover useful parts of the problem. The harder part, in my experience, is joining the records when a recommendation becomes an approval and then a change in another system. Those handoffs are where I would start.

> 这些工具覆盖了问题的有用部分。根据我的经验，更难的部分是在建议变成批准、然后变成另一个系统中的变更时，如何连接这些记录。这些交接点是我会开始的地方。

### A Decision ID, and an Event at Each Handoff
*决策 ID，以及每次交接时的事件*

My first change would be a Decision ID for each business decision that needs to be explained later. In the earlier article, I described keeping a fingerprint of the evidence behind a recommendation. I would keep those version references, but a fingerprint and a Decision ID do different jobs. The fingerprint points to what was used; the Decision ID links what happened next. It needs to survive queues, retries, scheduled jobs, and a human review that might take days. It doesn’t replace trace IDs. One decision can span several traces, and a single trace may support more than one decision. The ID can travel in message headers or baggage, provided it contains no sensitive information. But those values can be lost at a boundary, so I would also store the ID with each durable decision event.

> 我的第一个改变是为每个需要日后解释的业务决策分配一个决策 ID。在早前的文章中，我描述了保留建议背后证据的指纹。我会保留那些版本引用，但指纹和决策 ID 的作用不同。指纹指向使用了什么；决策 ID 链接接下来发生了什么。它需要经受队列、重试、计划任务以及可能耗时数天的人工审核。它不替代跟踪 ID。一个决策可以跨越多个跟踪，一个跟踪也可能支持多个决策。该 ID 可以在消息头或 baggage 中传递，前提是不包含敏感信息。但这些值可能在边界处丢失，因此我还会将 ID 与每个持久决策事件一起存储。

The second change matters more. Each meaningful handoff should leave a small decision event behind. My earlier post suggested recording overrides separately; here I would do that at every boundary. An event should say what happened, which earlier event it followed, which evidence it used, which rule or person authorized it, and what the receiving system confirmed. This doesn’t require a new logging platform. It does require the teams involved to agree on what they record.

> 第二个改变更重要。每个有意义的交接都应留下一个小的决策事件。我早前的文章建议单独记录否决；在这里我会在每个边界都这样做。事件应说明发生了什么、它跟随哪个先前事件、使用了哪些证据、哪个规则或人员授权、以及接收系统确认了什么。这不需要新的日志平台。它需要相关团队就记录内容达成一致。

Figure 1. A proposed design, not a deployed system. Each component writes a linked event under one Decision ID. The target system’s confirmed state is recorded separately from the request that asked for it.

> 图 1. 一个提议的设计，而非已部署的系统。每个组件在一个决策 ID 下写入一个链接事件。目标系统确认的状态与请求它的请求分开记录。

### The Fields I’d Start With
*我会从这些字段开始*

For a first version I’d keep the event small:

> 对于第一个版本，我会保持事件小巧：

- Decision ID: the business-level identifier for the decision.

  > 决策 ID：决策的业务级标识符。

- Event ID and predecessor IDs: this event, and the event or events it followed. Clocks on different systems aren’t reliable enough to establish order from timestamps alone.

  > 事件 ID 和前驱 ID：此事件，以及它跟随的事件。不同系统上的时钟不够可靠，无法仅凭时间戳确定顺序。

- Event type, producer, and time: evidence captured, recommendation made, policy evaluated, approval recorded, action attempted, or action confirmed.

  > 事件类型、生产者和时间：捕获证据、提出建议、评估策略、记录批准、尝试行动或确认行动。

- Evidence and version references: pointers to the source records, retrieved documents, transformation definitions, policies, and model versions in effect at the time.

  > 证据和版本引用：指向当时生效的源记录、检索文档、转换定义、策略和模型版本的指针。

- Result and authority: what was proposed, who or what was allowed to approve it, and what was confirmed.

  > 结果和权限：提议了什么、谁或被什么允许批准、以及确认了什么。

- Technical correlations: trace IDs, message IDs, and transaction IDs from the target system, kept as links.

  > 技术关联：来自目标系统的跟踪 ID、消息 ID 和事务 ID，作为链接保留。

The event itself doesn’t need to contain customer data. A protected reference to a versioned record is usually safer than copying that record into a general log. How much evidence to retain should depend on the consequence of the decision and the organization’s access and retention rules.

> 事件本身不需要包含客户数据。对版本化记录的保护引用通常比将该记录复制到通用日志中更安全。保留多少证据应取决于决策的后果以及组织的访问和保留规则。

I would also leave out a language model’s hidden chain of thought. For an audit, I want the observable facts: references to the inputs, model or rule version, structured response, tool calls where relevant, validation results, and the decisions people made afterward.

> 我还会排除语言模型的隐藏思维链。对于审计，我想要可观察的事实：对输入的引用、模型或规则版本、结构化响应、相关工具调用、验证结果以及之后人们所做的决策。

### An Invoice Example
*发票示例*

The following invoice example is made up; it isn’t a customer incident or a system I have deployed. An accounts-payable service receives invoice INV-2047. The vendor ID extracted from the invoice doesn’t match the purchasing record. The recommendation service returns REVIEW rather than approval, and the current policy requires a person to resolve the mismatch.

> 以下发票示例是虚构的；它不是客户事件或我部署的系统。应付账款服务收到发票 INV-2047。从发票中提取的供应商 ID 与采购记录不匹配。推荐服务返回 REVIEW 而非批准，当前策略要求人员解决不匹配问题。

The reviewer checks the vendor master record, finds a clerical error, and corrects the reference before approving the invoice. A workflow sends the approval to the accounting system. That request times out, leaving the workflow unsure whether it went through. A later check of the accounting system confirms that the invoice is approved and shows one recorded approval transaction.

> 审核人检查供应商主记录，发现笔误，并在批准发票前更正引用。工作流将批准发送到会计系统。该请求超时，使工作流不确定是否已通过。稍后检查会计系统确认发票已批准，并显示一条记录的批准事务。

Here is roughly what I’d expect the record to show:

> 以下是我预期记录大致显示的内容：

E2, E4, and E6 come from different places. The recommendation service called for a review, a person approved the invoice after checking the record, and the accounting system confirmed the change. If the result is summarized as ‘the AI approved the invoice,’ it assigns responsibility to the wrong component.

> E2、E4 和 E6 来自不同地方。推荐服务要求审核，人员在检查记录后批准了发票，会计系统确认了变更。如果结果被总结为“AI 批准了发票”，则将责任归给了错误的组件。

Here is what the action-attempt event might look like. The values are illustrative:

> 以下是行动尝试事件可能的样子。数值是说明性的：

I used UNKNOWN deliberately. A timeout means the caller did not get a response. It doesn’t prove the update failed. Before retrying, I would check the target system for the original transaction. If that system supports idempotency keys and guarantees the same request won’t be processed twice within its documented limits, reusing the key may prevent a duplicate. I would still verify the behavior rather than assume every service handles retry the same way.

> 我故意使用了 UNKNOWN。超时意味着调用者没有收到响应。它不能证明更新失败。在重试之前，我会检查目标系统是否有原始事务。如果该系统支持幂等键并保证在文档限制内同一请求不会被处理两次，重用该键可能防止重复。我仍然会验证行为，而不是假设每个服务都以相同方式处理重试。

That’s also why I prefer linked events to a single status row that gets overwritten. A row that says APPROVED hides the earlier recommendation, the human review, the period when the result was unknown, and the confirmation that came afterward.

> 这也是为什么我更喜欢链接事件，而不是被覆盖的单一状态行。一行写着 APPROVED 隐藏了先前的建议、人工审核、结果未知的时期以及随后的确认。

### How I’d Test It
*我会如何测试*

I wouldn’t start by instrumenting every application. I’d pick one workflow where decisions have real consequences, take a decision that has already completed, and ask an engineer who didn’t build the workflow to reconstruct it from the stored records.

> 我不会从为每个应用添加检测开始。我会选择一个决策具有实际后果的工作流，取一个已经完成的决策，并让没有构建该工作流的工程师从存储的记录中重建它。

Then I’d try some ordinary failures. If a policy changed the day after the decision, can you still tell which version applied? If a reviewer rejected the recommendation, can you see who had the authority to do that? If two messages arrived out of order, or the target system committed a transaction and then timed out, can you tell an attempted action from a confirmed one?

> 然后我会尝试一些常见的失败。如果策略在决策后第二天改变，你还能分辨哪个版本适用吗？如果审核人拒绝了建议，你能看到谁有权这样做吗？如果两条消息乱序到达，或者目标系统提交了事务然后超时，你能区分尝试的行动和确认的行动吗？

If answering those questions means lining up timestamps by hand, the events are missing something. If it means copying sensitive records into a general-purpose log, the design needs another look. Important workflows may need tighter access controls, retention limits, and tamper-evident storage. Keeping everything forever isn’t a good default. The NIST AI Risk Management Framework Playbook is useful background on documentation and risk management, but it is voluntary guidance and doesn’t prescribe an event format.

> 如果回答这些问题意味着手动对齐时间戳，那么事件缺少了一些东西。如果意味着将敏感记录复制到通用日志中，设计需要重新考虑。重要的工作流可能需要更严格的访问控制、保留限制和防篡改存储。永远保留一切不是一个好的默认做法。NIST AI 风险管理框架 Playbook 是有关文档和风险管理的有用背景，但它是自愿性指南，并未规定事件格式。

This approach has limits. A trace can’t prove that the source data was correct, that a policy was fair, or that a model’s recommendation was any good. It can’t recover evidence nobody kept. What it can show is which information and which authority were involved, what changed at each boundary, and whether the target system backs up the outcome people claim.

> 这种方法有局限性。跟踪无法证明源数据正确、策略公平或模型的建议有多好。它无法恢复没人保留的证据。它能显示的是涉及了哪些信息和权限、每个边界处发生了什么变化，以及目标系统是否支持人们声称的结果。

### Back to the Firewall
*回到防火墙*

When I debug a reporting failure, I keep following the request until the evidence from each system explains the result. I think automated business decisions deserve the same treatment. You should be able to see what the system knew at the time, what it recommended, which rule or person changed that, and what the system of record stored. And you should be able to show that all those records belong to the same decision.

> 当我调试报表故障时，我会持续跟踪请求，直到每个系统的证据能解释结果。我认为自动化业务决策也应得到同样的对待。你应该能够看到系统当时知道什么、推荐了什么、哪个规则或人员改变了它，以及记录系统存储了什么。并且你应该能够证明所有这些记录都属于同一个决策。

Data lineage helps with the inputs. For the steps after that, I would use a Decision ID, linked events at each handoff, and a result checked against the system of record.

> 数据血缘有助于输入。对于之后的步骤，我会使用决策 ID、每次交接时的链接事件，以及对照记录系统检查的结果。

I’d be interested to hear how other teams handle this today. I suspect reviews by people and retries after timeouts are two places where gaps show up, but I’d like to know what you’ve seen.

> 我很想听听其他团队今天如何处理这个问题。我怀疑人工审核和超时后的重试是差距显现的两个地方，但我想知道你们看到了什么。

Disclosure: Anthropic’s Claude was used to edit and refine the language and structure of this work.

> 披露：Anthropic 的 Claude 被用于编辑和润色本作品的语言和结构。

## 附录：参考与脚注（原文）

## References

1. Koneti, S.S. Can You Trace an AI Decision Back to the Data That Created It? HackerNoon (September 7, 2026); https://hackernoon.com/can-you-trace-an-ai-decision-back-to-the-data-that-created-it

2. W3C Provenance Working Group. PROV Overview: An Overview of the PROV Family of Documents (2013); https://www.w3.org/TR/prov-overview/

3. W3C Distributed Tracing Working Group. Trace Context (2021); https://www.w3.org/TR/trace-contex

4. W3C Distributed Tracing Working Group. Propagation Format for Distributed Context: Baggage (May 30, 2024); https://www.w3.org/TR/baggage/

5. National Institute of Standards and Technology. AI Risk Management Framework Playbook (2023); https://airc.nist.gov/airmf-resources/playbook/

Sai Sandeep Koneti is a Senior Data and Business Intelligence Engineer with more than 10 years of experience designing, modernizing, and optimizing enterprise-scale analytics and reporting platforms that support mission-critical operations. He specializes in improving the reliability of data and reporting systems through platform observability, root-cause analysis, performance optimization, and operational resilience.

---
*英文原文版权归 Communications of the ACM 及作者所有；中文译文由 AI 辅助生成，仅供学习参考。*