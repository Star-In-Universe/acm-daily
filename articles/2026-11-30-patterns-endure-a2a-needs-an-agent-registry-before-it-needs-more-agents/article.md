# Patterns Endure: A2A Needs an Agent Registry Before It Needs More Agents

## A2A协议需要代理注册表

**来源**：Communications of the ACM（Blog@CACM）　|　**发布**：2026-11-30 12:45（美东）　|　**北京时间**：2026-12-01 00:45　|　**作者**：Kameshwar Singh

[原文链接](https://cacm.acm.org/blogcacm/patterns-endure-a2a-needs-an-agent-registry-before-it-needs-more-agents/)　·　生成于 2026-12-02 00:46

![思维导图](mindmap.png)

---

## 一、摘要

> 代理互操作的下一个突破在于发现层，而非更多代理。

在多代理平台部署A2A协议后，团队发现协议本身不解决“代理该调用谁”的问题。当代理数量从三个增长到数百个时，静态配置的发现方式迅速失效，端点漂移、技能变更和版本碎片化导致维护成本剧增。文章指出，A2A协议已提供代理卡（Agent Card）作为自描述单元，但规范未规定注册表的标准API。借鉴微服务领域的服务注册与发现模式（如Eureka、Consul）以及更早的DNS-SD、FIPA目录服务，作者提出代理注册表→代理发现→基于能力的路由三层架构。当前，A2A社区提案、Linux基金会路线图以及AWS的Agent Registry服务已朝此方向推进。然而，代理发现面临信任验证、能力语义匹配、排名策略、新鲜度、版本管理和治理联邦等六大独特挑战。结论是：应将A2A严格作为运行时通道，以代理卡为注册单元，从私有治理注册表起步，并尽早投资技能命名规范。

## 二、核心要点

1. A2A协议将M×N适配器问题简化为M+N，但未解决代理发现，静态配置在数百代理规模下失效。
2. 代理卡（Agent Card）是JSON自描述，包含身份、技能、接口和安全方案，v1.0增加接口列表和可选JWS签名，已具备目录索引所需信息。
3. A2A规范提供三种发现方式：well-known URI、 curated注册表、直接配置，但未规定注册表标准API，可扩展性依赖注册表。
4. 历史模式：微服务服务注册（Eureka、Consul）、DNS-SD（RFC 6763）、FIPA目录 Facilitator 和UDDI均证明注册表需注册、查询、健康检查和安全治理。
5. 代理发现面临六大挑战：信任（卡是声明非证明）、能力语义（自然语言描述歧义）、选择排名（策略隐含）、新鲜度（需租约/心跳）、版本管理、治理与联邦。
6. 实践建议：A2A仅作运行时通道，代理卡为注册单元，从私有治理注册表起步，尽早统一技能命名规范。

## 三、关键词对照

| English | 中文 |
| --- | --- |
| Agent-to-Agent (A2A) protocol | 代理间协议 |
| Agent Card | 代理卡 |
| Agent Registry | 代理注册表 |
| Agent Discovery | 代理发现 |
| Capability-based Routing | 基于能力的路由 |
| Model Context Protocol (MCP) | 模型上下文协议 |
| Service Registry pattern | 服务注册表模式 |
| Directory Facilitator | 目录 Facilitator |
| UDDI | 统一描述、发现和集成 |
| JSON Web Signature (JWS) | JSON Web签名 |
| RFC 8615 | RFC 8615（well-known URI） |
| RFC 6763 | RFC 6763（DNS-SD） |
| Eureka | Eureka（服务发现组件） |
| Consul | Consul（服务网格工具） |
| FIPA | 智能物理代理基金会 |

## 四、中英对照全文

When my team deployed the Agent-to-Agent (A2A) protocol inside a multi-agent platform, it did what it promised. What it did not do, and was never designed to do, is tell an agent whom to call. That gap is small with three agents and becomes the main engineering problem with three hundred. My thesis is simple: the next gains in agent interoperability will not come from richer message formats, they will come from a discovery layer; and we already know how to build one, because distributed computing has built it at least four times before.

> 当我的团队在多智能体平台内部署 Agent-to-Agent (A2A) 协议时，它做到了承诺的事情。它没有做、也从未被设计去做的事情，是告诉一个智能体该调用谁。这个问题在只有三个智能体时很小，但在有三百个智能体时就成了主要的工程问题。我的论点很简单：智能体互操作性的下一次飞跃不会来自更丰富的消息格式，而是来自发现层；而且我们已经知道如何构建它，因为分布式计算此前至少已经构建过四次。

### The M×N Problem, Revisited
*重新审视 M×N 问题*

Before shared protocols, connecting M agent clients to N agent services meant writing up to M×N custom adapters, each encoding one framework’s assumptions about another. Anthropic described the same arithmetic for tools when it introduced the Model Context Protocol (MCP) in November 2024. Google positioned A2A, announced in April 2025, as MCP’s complement for collaboration between agents. A shared protocol reduces M×N to M+N, because each party implements the contract once (Figure 1).

> 在共享协议出现之前，将 M 个智能体客户端连接到 N 个智能体服务意味着要编写多达 M×N 个自定义适配器，每个适配器都编码了一个框架对另一个框架的假设。Anthropic 在 2024 年 11 月推出模型上下文协议 (MCP) 时，对工具描述了同样的算术。Google 在 2025 年 4 月宣布的 A2A 被定位为 MCP 在智能体间协作方面的补充。共享协议将 M×N 减少到 M+N，因为每一方只需实现一次契约（图 1）。

Two production observations stand out. First, A2A behaves as a vendor-neutral layer in practice. Google donated it to the Linux Foundation in June 2025, and in August 2026 it joined the Agentic AI Foundation alongside MCP. On our platform, agents built with LangGraph, Google ADK and an in-house framework work together without knowing what the others are built on. They act as nodes, not silos.

> 有两个生产环境中的观察结果值得注意。首先，A2A 在实践中表现为一个供应商中立的层。Google 于 2025 年 6 月将其捐赠给 Linux 基金会，并于 2026 年 8 月与 MCP 一起加入 Agentic AI 基金会。在我们的平台上，用 LangGraph、Google ADK 和内部框架构建的智能体可以协同工作，而无需知道彼此是基于什么构建的。它们作为节点运行，而不是孤岛。

Second, the Agent Card matters more than it first appears. It is a JSON self-description, which the project’s own documentation calls a digital “business card.” It declares the agent’s identity, skills, supported interfaces, and security schemes. Version 1.0 of the specification, released on March 12, 2026, made the card carry a list of supported interfaces, each tying a URL to JSON-RPC, gRPC, or HTTP+JSON. It also added optional JSON Web Signatures (RFC 7515) computed over a card canonicalized per RFC 8785. In other words, the card already holds nearly everything a directory needs to index.

> 其次，Agent Card 的重要性比最初看起来要大。它是一个 JSON 自描述，项目自己的文档称之为数字“名片”。它声明了智能体的身份、技能、支持的接口和安全方案。该规范的 1.0 版本于 2026 年 3 月 12 日发布，使卡片携带一个支持的接口列表，每个接口将 URL 与 JSON-RPC、gRPC 或 HTTP+JSON 绑定。它还添加了可选的 JSON Web 签名（RFC 7515），该签名基于按 RFC 8785 规范化的卡片计算。换句话说，卡片已经包含了目录索引所需的几乎所有内容。

### Where Discovery Gets Brittle
*发现机制变得脆弱的地方*

The specification gives three ways to find a card: fetch it from a well-known URI (/.well-known/agent-card.json, following RFC 8615), query a curated registry, or configure it directly. The first and third assume the client already knows the target’s domain or URL. The second is the one that scales, and the documentation is frank about it: “the current A2A specification does not prescribe a standard API for curated registries.”

> 规范给出了三种查找卡片的方式：从众所周知的 URI（/.well-known/agent-card.json，遵循 RFC 8615）获取，查询精选注册表，或直接配置。第一种和第三种假设客户端已经知道目标的域或 URL。第二种是可扩展的方式，文档对此很坦率：“当前的 A2A 规范没有为精选注册表规定标准 API。”

With two agents, build-time binding works fine: an endpoint goes in a config file and gets reviewed in a pull request. With hundreds of agents, the static graph decays. Endpoints move, skills get added, versions drift apart, and every consumer keeps its own slowly rotting copy of the topology. An orchestrating agent should not be asking “which URL do I call?” It should be asking “which agent can solve this?” Answering that takes infrastructure the base protocol deliberately leaves to implementers.

> 对于两个智能体，构建时绑定工作正常：端点写入配置文件并在拉取请求中审查。对于数百个智能体，静态图会衰减。端点移动，技能增加，版本漂移，每个消费者都保留自己缓慢腐烂的拓扑副本。一个编排智能体不应该问“我该调用哪个 URL？”它应该问“哪个智能体能解决这个问题？”回答这个问题需要基础协议故意留给实现者的基础设施。

### We Have Solved This Before
*我们以前已经解决过这个问题*

Microservices hit exactly this wall. Chris Richardson’s Service Registry pattern describes “a database of services, their instances and their locations.” Services are added by self-registration or by a third-party registrar, found through client-side or server-side discovery, and kept accurate by health checks. Sam Newman’s Building Microservices treats discovery as a core concern of any fine-grained system. Netflix open-sourced Eureka in 2012 for this reason: AWS offered no middle-tier load balancer, so services had to find each other through a registry with client-side caching. Tools such as etcd and HashiCorp’s Consul later generalized the idea.

> 微服务正好撞上了这堵墙。Chris Richardson 的服务注册表模式描述了“一个服务、它们的实例和它们位置的数据库”。服务通过自注册或第三方注册器添加，通过客户端或服务器端发现找到，并通过健康检查保持准确。Sam Newman 的《构建微服务》将发现视为任何细粒度系统的核心关注点。Netflix 在 2012 年开源了 Eureka 正是因为这个原因：AWS 没有提供中间层负载均衡器，因此服务必须通过带有客户端缓存的注册表相互发现。etcd 和 HashiCorp 的 Consul 等工具后来推广了这个想法。

The history goes back further. In 2013, DNS-Based Service Discovery (RFC 6763) noted that discovery needs an aggregation server, a registration protocol, a query protocol, and security, and that DNS already provides all four. In multi-agent systems research, FIPA’s Agent Management Specification defined a Directory Facilitator that offered “yellow pages” search over agent service descriptions, with register, deregister, modify, and search operations. The web-services era gave us UDDI. When IBM, Microsoft, and SAP shut down the public UDDI Business Registry in January 2006, it had spent five years hosting tens of thousands of replicated entries with, as Microsoft’s own interoperability team conceded, no quality enforcement or governance: anyone could publish. It became a warning about public registries that nobody governs.

> 历史还可以追溯得更远。2013 年，基于 DNS 的服务发现（RFC 6763）指出，发现需要一个聚合服务器、一个注册协议、一个查询协议和安全，而 DNS 已经提供了所有这四项。在多智能体系统研究中，FIPA 的智能体管理规范定义了一个目录 Facilitator，它提供对智能体服务描述的“黄页”搜索，具有注册、注销、修改和搜索操作。Web 服务时代给了我们 UDDI。当 IBM、Microsoft 和 SAP 于 2006 年 1 月关闭公共 UDDI 商业注册表时，它已经花了五年时间托管数万个复制条目，而正如 Microsoft 自己的互操作性团队所承认的那样，没有质量执行或治理：任何人都可以发布。它成为了关于无人治理的公共注册表的警告。

For agents, the pattern becomes Agent Registry → Agent Discovery → Capability-based Routing (Figure 2). Agents publish their cards at startup, or a platform registrar publishes them on the agents’ behalf. The registry indexes skills, interfaces, and metadata. A client agent queries by capability, the registry returns ranked candidate cards, and the client talks to the chosen agent over A2A. The registry finds agents, the card describes them, and A2A carries the conversation.

> 对于智能体，模式变为智能体注册表 → 智能体发现 → 基于能力的路由（图 2）。智能体在启动时发布它们的卡片，或者平台注册器代表智能体发布它们。注册表索引技能、接口和元数据。客户端智能体按能力查询，注册表返回排名的候选卡片，客户端通过 A2A 与选定的智能体通信。注册表找到智能体，卡片描述它们，A2A 承载对话。

This is already happening. The A2A community’s Agent Registry proposal (Discussion #741) sketches public, entitled, and search-based discovery endpoints. The Linux Foundation’s April 2026 update, which counted more than 150 supporting organizations, lists consolidation of registry efforts on the project roadmap. AWS made its Agent Registry generally available on August 31, 2026; it accepts A2A agent cards as a record type and validates definitions against the MCP and A2A schemas. Academic surveys now compare centralized, enterprise, and distributed designs, including Microsoft Entra Agent ID, the NANDA Index, and AGNTCY’s DHT-based Agent Directory Service. Proposals such as the Agent Name Service and the Agent Network Protocol tie discovery to PKI or to decentralized identifiers. Figure 3 contrasts the two operating models.

> 这已经在发生。A2A 社区的智能体注册表提案（讨论 #741）勾勒了公共、授权和基于搜索的发现端点。Linux 基金会 2026 年 4 月的更新（统计了 150 多个支持组织）将注册表工作的整合列在项目路线图上。AWS 于 2026 年 8 月 31 日全面推出其智能体注册表；它接受 A2A 智能体卡片作为记录类型，并根据 MCP 和 A2A 模式验证定义。学术调查现在比较集中式、企业和分布式设计，包括 Microsoft Entra Agent ID、NANDA Index 和 AGNTCY 基于 DHT 的智能体目录服务。智能体名称服务和智能体网络协议等提案将发现与 PKI 或去中心化标识符联系起来。图 3 对比了两种操作模型。

### What the Analogy Hides
*类比所掩盖的东西*

It would be a mistake to treat agent discovery as Eureka with longer JSON. Six problems are harder for agents:

> 将智能体发现视为带有更长 JSON 的 Eureka 将是一个错误。有六个问题对智能体来说更难：

Trust. A card is a claim, not a proof. A signature shows who issued a card, not that the agent performs as advertised. A community proposal from March 2026 states the gap plainly: finding 200 agents that claim to translate does not tell you which one to trust, and the trust gap, not discovery itself, will become the primary bottleneck. Registries will need attestation, provenance, and probably reputation.

> 信任。卡片是一种声明，而不是证明。签名显示谁发行了卡片，而不是智能体按广告表现。2026 年 3 月的一个社区提案直白地指出了差距：找到 200 个声称能翻译的智能体并不能告诉你该信任哪一个，而信任差距，而不是发现本身，将成为主要瓶颈。注册表将需要证明、来源，可能还需要声誉。

Capability semantics. Microservice discovery matches on a service name. Agent discovery matches on natural-language skill descriptions, tags, and examples. Two agents can both claim “campaign optimization” and mean different things. FIPA paired its Directory Facilitator with ontology services for this reason, and UDDI’s richer taxonomies never caught on. Embedding-based semantic search helps, but it brings nondeterminism into routing decisions.

> 能力语义。微服务发现基于服务名称匹配。智能体发现基于自然语言技能描述、标签和示例匹配。两个智能体都可以声称“活动优化”但意思不同。FIPA 为此将其目录 Facilitator 与本体服务配对，而 UDDI 更丰富的分类法从未流行起来。基于嵌入的语义搜索有帮助，但它将不确定性引入路由决策。

Selection and ranking. When several agents match, someone has to choose: the registry (server-side discovery) or the client (client-side discovery). Cost, latency, data residency, and past success rates all matter. A registry that ranks results is quietly setting policy.

> 选择和排名。当多个智能体匹配时，必须有人选择：注册表（服务器端发现）或客户端（客户端发现）。成本、延迟、数据驻留和过去的成功率都很重要。对结果进行排名的注册表正在悄悄制定策略。

Freshness. Cards change rarely, and the documentation recommends HTTP caching with ETags Agent health changes constantly, though. A registry needs leases or heartbeats, as Eureka had, so that it does not route to stale endpoints.

> 新鲜度。卡片很少变化，文档建议使用 ETags 进行 HTTP 缓存。然而智能体健康状态不断变化。注册表需要租约或心跳，就像 Eureka 那样，以免路由到过时的端点。

Versioning. v1.0 itself moved fields and renamed methods. Registries must record protocol versions for each interface and skill versions for each agent. Otherwise capability routing will quietly pick incompatible peers.

> 版本控制。v1.0 本身移动了字段并重命名了方法。注册表必须记录每个接口的协议版本和每个智能体的技能版本。否则能力路由将悄悄选择不兼容的对等体。

Governance and federation. UDDI’s public registry failed because no one was checking quality, not for lack of technology. Enterprises will run private registries with approval workflows. Discovery across organizations will need federation, entitlements, and selective disclosure. The documentation already anticipates this by letting registries return different cards depending on the client’s identity.

> 治理和联邦。UDDI 的公共注册表失败是因为没有人在检查质量，而不是缺乏技术。企业将运行带有审批工作流的私有注册表。跨组织的发现将需要联邦、授权和选择性披露。文档已经通过允许注册表根据客户端身份返回不同的卡片来预见到这一点。

### Patterns are Timeless
*模式是永恒的*

Antonio Gulli’s Agentic Design Patterns catalogs twenty-one patterns and already covers A2A. I would argue that Agent Registry and Agent Discovery deserve a chapter of their own. They are not a feature of any one framework. They form a structural pattern with its own forces, trade-offs, and known failure modes.

> Antonio Gulli 的《智能体设计模式》编目了二十一种模式，并且已经涵盖了 A2A。我认为智能体注册表和智能体发现值得单独一章。它们不是任何一个框架的功能。它们形成了一种结构模式，具有自己的力、权衡和已知的失败模式。

My practical advice comes down to four points:

> 我的实用建议归结为四点：

- Keep A2A strictly as the runtime channel.

  > 严格将 A2A 保持为运行时通道。

- Treat the Agent Card as the unit of registration.

  > 将 Agent Card 视为注册单元。

- Start with a private, governed registry rather than a public one.

  > 从私有、受治理的注册表开始，而不是公共注册表。

- Invest early in skill naming conventions, because ranking can only be as good as the descriptions it ranks.

  > 尽早投资于技能命名约定，因为排名的质量只能与其排名的描述一样好。

Technology changes, but the patterns endure. The teams that succeed with agents at scale will remember what service-oriented computing already learned, and they will take the genuinely new parts seriously.

> 技术会变，但模式会持久。在智能体规模化方面取得成功的团队将记住面向服务的计算已经学到的东西，并且他们会认真对待真正新的部分。

Disclosure: The author used OpenAI’s ChatGPT to assist with drafting, organization, and language refinement. The author reviewed and revised the resulting text, verified the technical claims and references, and takes full responsibility for the final post. The practitioner experiences and opinions expressed are the author’s own.

> 披露：作者使用 OpenAI 的 ChatGPT 协助起草、组织和语言润色。作者审查并修订了生成的文本，验证了技术声明和参考文献，并对最终帖子承担全部责任。所表达的从业者经验和观点是作者自己的。

## 附录：参考与脚注（原文）

References

1. Surapaneni, R., Jha, M., Vakoc, M., and Segal, T. Announcing the Agent2Agent Protocol (A2A). Google Developers Blog (April 9, 2025); https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/

2. Google. Google Cloud donates A2A to Linux Foundation. Google Developers Blog (June 23, 2025); https://developers.googleblog.com/en/google-cloud-donates-a2a-to-linux-foundation/

3. A2A Protocol. Agent2Agent (A2A) Protocol Specification, v1.0.0. The Linux Foundation (March 12, 2026); https://a2a-protocol.org/latest/specification/

4. A2A Protocol. What’s New in v1.0; https://a2a-protocol.org/latest/whats-new-v1/

5. A2A Protocol. Agent Discovery in A2A; https://a2a-protocol.org/latest/topics/agent-discovery/

6. A2A Protocol. A New Chapter for A2A: Joining the Agentic AI Foundation. (August 27, 2026); https://a2a-protocol.org/latest/blog/2026/08/27/a-new-chapter-for-a2a-joining-the-agentic-ai-foundation/

7. Anthropic. Introducing the Model Context Protocol. (November 25, 2024); https://www.anthropic.com/news/model-context-protocol

8. Richardson, C. Pattern: Service registry. Microservices.io. See also Richardson, C. Microservices Patterns, Manning (2018). ISBN 9781617294549; https://microservices.io/patterns/service-registry.html

9. Newman, S. Building Microservices: Designing Fine-Grained Systems, 2nd ed. O’Reilly Media (2021). ISBN 9781492034025.

10. Netflix Technology Blog. Netflix Shares Cloud Load Balancing and Failover Tool: Eureka! (September 4, 2012); https://netflixtechblog.com/netflix-shares-cloud-load-balancing-and-failover-tool-eureka-c10647ef95e5

11. Cheshire S. and Krochmal, M. DNS-Based Service Discovery. RFC 6763, IETF (February 2013). DOI: 10.17487/RFC6763; https://www.rfc-editor.org/rfc/rfc6763.html

12. Foundation for Intelligent Physical Agents. FIPA Agent Management Specification, SC00023K (2004); http://www.fipa.org/specs/fipa00023/index.html

13. InfoWorld. “Microsoft, IBM, SAP discontinue UDDI registry effort,” December 2005; and Microsoft .NET Interop blog, “Shutdown of UDDI Public Registry,” December 16, 2005. https://blogs.msdn.microsoft.com/dotnetinterop/2005/12/16/shutdown-of-uddi-public-registry/

14. Gullí, A. Agentic Design Patterns: A Hands-On Guide to Building Intelligent Systems. Springer Nature (2025). DOI: 10.1007/978-3-032-01402-3; https://link.springer.com/book/10.1007/978-3-032-01402-3

15. a2aproject/A2A. Agent Registry – Proposal. GitHub Discussion #741 (June 2025); https://github.com/a2aproject/A2A/discussions/741

16. a2aproject/A2A. Proposal: Reputation-Aware Agent Discovery — A Trust Extension for A2A. GitHub Discussion #1631 (March 2026); https://github.com/a2aproject/A2A/discussions/1631

17. Singh, A. et al. Evolution of AI Agent Registry Solutions: Centralized, Enterprise, and Distributed Approaches. arXiv:2508.03095 (2025); https://arxiv.org/abs/2508.03095

18. AGNTCY. The AGNTCY Agent Directory Service: Architecture and Implementation. arXiv:2509.18787 (2025); https://arxiv.org/abs/2509.18787

19. Huang, K., Narajala, V.S., Habler, I. and Sheriff, A. Agent Name Service (ANS): A Universal Directory for Secure AI Agent Discovery and Interoperability. arXiv:2505.10609, (2025); https://arxiv.org/abs/2505.10609

20. Chang, G. et al. Agent Network Protocol Technical White Paper. arXiv:2508.00007 (2025); https://arxiv.org/abs/2508.00007

21. Amazon Web Services. AWS Agent Registry for centralized agent discovery and governance. Amazon Bedrock AgentCore release notes (August 31, 2026); https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html

22. Linux Foundation. A2A Protocol Surpasses 150 Organizations, Lands in Major Cloud Platforms, and Sees Enterprise Production Use in First Year. (April 9, 2026); https://www.linuxfoundation.org/press/a2a-protocol-surpasses-150-organizations-lands-in-major-cloud-platforms-and-sees-enterprise-production-use-in-first-year

Kameshwar Singh is Director of Engineering, Global Enterprise Systems, at Cohesity, with approximately 20 years of experience in enterprise technology. His work focuses on enterprise architecture, AI-driven automation, and the integration and governance of intelligent systems. He is an IEEE Senior Member, an ACM Professional Member, and a member of the Forbes Technology Co.

---
*英文原文版权归 Communications of the ACM 及作者所有；中文译文由 AI 辅助生成，仅供学习参考。*