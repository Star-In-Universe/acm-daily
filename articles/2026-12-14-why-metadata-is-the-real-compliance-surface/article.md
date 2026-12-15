# Why Metadata Is the Real Compliance Surface

## 元数据才是真正的合规面

**来源**：Communications of the ACM（Blog@CACM）　|　**发布**：2026-12-14 11:47（美东）　|　**北京时间**：2026-12-14 23:47　|　**作者**：Abhinav Jaiswal

[原文链接](https://cacm.acm.org/blogcacm/why-metadata-is-the-real-compliance-surface/)　·　生成于 2026-12-16 03:54

![思维导图](mindmap.png)

---

## 一、摘要

> 隐私控制失效的根因常是元数据地图不完整、不及时。

隐私与留存控制在生产环境中失效，根因往往不是删除接口缺失或策略引擎太慢，而是系统缺少一份完整、实时的个人数据分布图。作者在跨数十个存储系统回答“某用户数据在哪里”的实践中发现：早期管道看似稳固——摄入时附加归属与目的属性、删除任务从目录扇出、审计报告干净——但边缘情况不断出现：未注册冷存储或二级索引中残留副本；源记录清除后派生数据集仍保留属性；某次删除权请求被标记完成，合作方系统却因映射从未完整捕获而继续持有同一份个人信息。日志干净、任务成功，失败的却是元数据。文章据此提出，数据平台正从“记录系统”演变为“控制系统”，其运行时对个人数据“知道什么”构成真正的合规面。目录完整性是系统问题而非策略问题：一个运行在持续校验的完整清单上的简单删除引擎，常优于运行在残缺或过期地图上的复杂引擎。Meta 的统一血缘系统与隐私感知基础设施、OpenLineage、Microsoft Purview、Data Guard 等实践均指向同一结论。元数据漂移是隐性生产风险：新后端、分析副本、第三方集成、留存策略更新都会让目录落后，导致删除报告漏掉残留副本、访问决策依据过期清单、审计无法完整重建。版本化湖仓格式更添一层：逻辑删除在快照过期、压缩与孤儿清理前并不移除数据。自动化合规系统会主动生成删除键、调用擦除、执行留存，残缺目录会触发错误动作。因此元数据质量不再只是准确性问题，而是控制问题，数据基础设施与合规行为的边界随之消失。

## 二、核心要点

1. 删除权请求被标记完成，但合作方系统因映射从未完整捕获而继续持有同一份个人信息，日志与任务均显示成功。
2. 未注册冷存储、二级索引与派生数据集是残留副本的主要来源，源记录清除后派生属性仍可能保留。
3. 目录完整性常比擦除框架的复杂度更决定成败：简单引擎配持续校验的完整清单，优于复杂引擎配残缺或过期地图。
4. Meta 的统一血缘系统与隐私感知基础设施用数十亿条边的血缘图发现数据流并支撑异构系统隐私控制；OpenLineage 推动血缘元数据互操作。
5. 版本化湖仓中逻辑删除不等于物理移除，需等快照过期、压缩与孤儿清理，目录须跟踪这些位置。
6. 自动化合规系统会主动执行删除与留存，残缺目录将触发错误动作，元数据质量由此从准确性问题升级为控制问题。

## 三、关键词对照

| English | 中文 |
| --- | --- |
| compliance surface | 合规面 |
| metadata drift | 元数据漂移 |
| lineage | 数据血缘 |
| metadata catalog | 元数据目录 |
| right to erasure | 删除权 |
| retention policy | 留存策略 |
| data minimization | 数据最小化 |
| NIST Privacy Framework | NIST 隐私框架 |
| OpenLineage | OpenLineage（开放血缘标准） |
| lakehouse | 湖仓 |
| orphan cleanup | 孤儿文件清理 |
| provenance | 溯源信息 |

## 四、中英对照全文

When privacy and retention controls fail in production, the root cause is often the absence of a complete, current view of where personal data lives.

> 当隐私与留存控制措施在生产环境中失效时，根本原因往往是缺乏对个人数据所在位置的完整、最新视图。

Building systems that answer “where does this user’s data live?” across dozens of storage systems revealed a persistent pattern. Early pipelines looked solid: ownership and purpose attributes were attached at ingestion, deletion jobs fanned out from the catalog, and audit reports came back clean. Edge cases then appeared. Residual copies remained in unregistered cold storage or secondary indexes. Derived datasets retained attributes after source records were scrubbed. In one instance, a right-to-erasure request was marked complete while a partner system continued holding the same personal information because its mapping had never been fully captured. Nothing obvious was broken. The deletion jobs ran and the logs looked clean. What failed was the metadata.

> 在构建能够跨数十个存储系统回答“该用户的数据在哪里？”的系统时，我们发现了一种反复出现的模式。早期管道看起来是可靠的：所有权和用途属性在数据摄取时被附加，删除任务从目录向外分发，审计报告也显示一切正常。随后边缘情况出现了。残留副本留在了未注册的冷存储或二级索引中。派生数据集在源记录被清除后仍保留着属性。在一个案例中，一项被遗忘权请求被标记为已完成，而合作方系统仍持有相同的个人信息，因为其映射从未被完整捕获。没有任何明显的东西坏掉。删除任务运行了，日志看起来也很干净。失效的是元数据。

### When Good Controls Fail Quietly
*当良好的控制措施悄然失效*

This pattern can appear across large platforms handling high volumes of sensitive personal information. Teams invest in deletion APIs, access-control layers, retention engines, and audit pipelines, yet the failure rarely stems from a missing deletion endpoint or a slow policy engine. It stems from the system lacking a complete, current map of personal data when a request arrives.

> 这种模式可能出现在处理大量敏感个人信息的大型平台上。团队在删除 API、访问控制层、留存引擎和审计管道上投入了大量资源，但故障很少源于缺少删除端点或策略引擎运行缓慢。它源于系统在请求到达时缺乏对个人数据的完整、最新映射。

Traditional enterprise systems were never designed for this. Databases record what was written. Historical data lands in warehouses and lakes; pipelines create datasets for queries and reports. Ownership, purpose, and lifecycle interpretation still sit with people or application logic written at a point in time. Privacy and retention requirements change that dynamic. The system is now expected to answer which records belong to a person, under what purpose they were collected, and when they must be deleted or minimized—without a human reconstructing the inventory each time. That shifts the role of the data platform.

> 传统企业系统从未为此而设计。数据库记录写入的内容。历史数据落入数据仓库和数据湖；管道为查询和报告创建数据集。所有权、用途和生命周期的解释仍掌握在人员手中，或存在于某个时间点编写的应用逻辑里。隐私与留存要求改变了这一格局。现在，系统被期望能够回答哪些记录属于某个人、这些记录是在什么用途下收集的、以及何时必须删除或最小化——而无需每次都由人工重建清单。这改变了数据平台的角色。

### From Systems of Record to Systems of Control
*从记录系统到控制系统*

Once platforms must continuously answer “where does this user’s data live and under what constraints?” the data platform becomes part of the compliance process rather than just the storage layer underneath it. Simply storing data reliably is no longer enough. Something has to determine the full set of places personal data may exist. Metadata catalogs, lineage systems, feature stores, object stores, and document repositories converge on an implicit layer that determines what the system “knows” about personal data at runtime.

> 一旦平台必须持续回答“该用户的数据在哪里，受什么约束？”，数据平台就成为合规流程的一部分，而不仅仅是其下方的存储层。仅仅可靠地存储数据已不再足够。必须有某种机制来确定个人数据可能存在的全部位置。元数据目录、血缘系统、特征存储、对象存储和文档存储库汇聚到一个隐式层，该层决定了系统在运行时对个人数据“知道”什么。

This is the compliance surface. Traditional storage answers: What was written? This layer answers: What personal data exists right now, who owns it, under what purpose, and where must action be taken? The distinction becomes critical when systems must enforce deletion, access, and minimization rather than simply display data. The NIST Privacy Framework formalizes this via Inventory and Mapping (ID.IM-P). Continuous inventory approaches such as Teiresias show the need for scalable discovery of personal data at rest in cloud-native systems.

> 这就是合规面。传统存储回答的是：写入了什么？这一层回答的是：现在存在哪些个人数据、谁拥有它、在什么用途下、以及必须在何处采取行动？当系统必须执行删除、访问和最小化，而不仅仅是展示数据时，这一区别变得至关重要。NIST 隐私框架通过清单与映射（ID.IM-P）将其形式化。Teiresias 等持续清单方法表明，在云原生系统中需要对静态个人数据进行可扩展的发现。

### Why Catalog Completeness Is a Systems Problem
*为什么目录完整性是一个系统问题*

Techniques like unified retention and general-purpose scrubbing bring the issue into focus. The platform no longer depends entirely on application-level knowledge of where data lives; it consults a catalog at runtime to decide what must be found and erased. Reliable deletion exposes deeper challenges: which systems and derived datasets to register; how to attach and keep ownership and purpose consistent as data moves; which lineage captures all copies; how to include third-party and partner stores; and what happens when sources conflict or new backends appear.

> 统一留存和通用清除等技术使这一问题更加凸显。平台不再完全依赖应用层对数据所在位置的了解；它在运行时查询目录来决定必须找到并擦除什么。可靠的删除暴露了更深层的挑战：要注册哪些系统和派生数据集；如何在数据移动时附加并保持所有权和用途的一致性；哪种血缘能够捕获所有副本；如何纳入第三方和合作方存储；以及当来源冲突或出现新的后端时会发生什么。

These are not policy questions. They are systems questions. In practice, catalog completeness often dominates the sophistication of the scrubbing framework. A simpler deletion engine operating against a well-maintained, continuously verified inventory of personal data frequently outperforms a more elaborate engine operating on a partial or stale map. Large-scale implementations, such as Meta’s Unified Lineage System and Privacy Aware Infrastructure, illustrate the same point: lineage graphs with billions of edges are used to discover data flows and support privacy controls across heterogeneous systems. Practical frameworks for right-to-erasure at scale similarly rely on registries that map data types, purposes, systems, and deletion methods. Open standards such as OpenLineage further enable interoperable collection of lineage metadata across jobs, datasets, and runs.

> 这些不是策略问题。它们是系统问题。在实践中，目录完整性往往比清除框架的精细程度更具决定性。一个运行在维护良好、持续验证的个人数据清单之上的较简单删除引擎，往往优于一个运行在部分或过时映射之上的更复杂引擎。大规模实现，如 Meta 的统一血缘系统和隐私感知基础设施，说明了同样的道理：拥有数十亿条边的血缘图被用于发现数据流并支持跨异构系统的隐私控制。大规模被遗忘权的实用框架同样依赖于将数据类型、用途、系统和删除方法映射起来的注册表。OpenLineage 等开放标准进一步实现了跨作业、数据集和运行的血缘元数据的互操作收集。

### Metadata Drift as a Production Risk
*元数据漂移作为生产风险*

Metadata drift is less discussed. Unlike a static schema, places personal data lives change constantly. New storage backends are added. Datasets are copied for analytics. Third-party integrations are onboarded. Retention policies are updated. If the catalog does not keep pace, the system degrades without obvious signals. The result is not catastrophic failure, but plausible yet incomplete outcomes: deletion reports that miss residual copies, access decisions made against outdated inventories, and audits that cannot be fully reconstructed.

> 元数据漂移较少被讨论。与静态模式不同，个人数据所在的位置在不断变化。新的存储后端被添加。数据集被复制用于分析。第三方集成被接入。留存策略被更新。如果目录跟不上节奏，系统会在没有明显信号的情况下退化。结果不是灾难性故障，而是看似合理却不完整的结果：遗漏残留副本的删除报告、基于过时清单做出的访问决策，以及无法完全重建的审计。

Most monitoring focuses on job success, latency, and primary pipeline freshness. Compliance systems require visibility into metadata completeness and currency. The operated system becomes the entire path from ingestion-time metadata to runtime decisions. Versioned lakehouse formats add another dimension: a logical delete does not remove data from prior snapshots, delete files, or replicas until snapshot expiry, compaction, and orphan cleanup occur. Without a catalog that tracks these locations, residual data remains accessible.

> 大多数监控关注作业成功、延迟和主管道新鲜度。合规系统需要对元数据完整性和时效性的可见性。被运营的系统变成了从摄取时元数据到运行时决策的整条路径。版本化的湖仓格式增加了另一个维度：逻辑删除不会从先前的快照、删除文件或副本中移除数据，直到快照过期、压缩和孤儿清理发生。如果没有跟踪这些位置的目录，残留数据仍然可被访问。

### The Role of Metadata in Automated Compliance Systems
*元数据在自动化合规系统中的作用*

The shift toward more automated and continuously operating compliance processes makes the problem sharper. These systems do not simply report on data; they act. They generate deletion keys, invoke scrubbing across backends, enforce retention, and coordinate workflows across internal and third-party systems. An incomplete catalog view can trigger incorrect actions—an incomplete deletion leaving residual personal data, outdated constraints, or an undefendable audit trail.

> 向更自动化和持续运行的合规流程转变使问题更加尖锐。这些系统不只是报告数据；它们会采取行动。它们生成删除键、跨后端调用清除、执行留存，并协调内部和第三方系统之间的工作流。不完整的目录视图可能触发错误的操作——不完整的删除留下残留的个人数据、过时的约束，或无法辩护的审计轨迹。

This raises the bar. Metadata quality is no longer just about accuracy; it becomes a matter of control. To support such systems, data platforms must provide clear lineage from original personal information to every derived copy, strong consistency around ownership, purpose, and retention attributes, reliable provenance for how those attributes were assigned, and auditability of the catalog’s own completeness over time. Once those properties are required, the boundary between data infrastructure and compliance behavior effectively disappears. Microsoft Purview demonstrates central governance via a metadata catalog (Data Map) supporting automated discovery, classification, and policy enforcement. Purpose-based approaches such as Data Guard show how catalogs store semantic labels that drive fine-grained masking at access time.

> 这提高了门槛。元数据质量不再仅仅关乎准确性；它成为控制的问题。为支持此类系统，数据平台必须提供从原始个人信息到每个派生副本的清晰血缘、围绕所有权、用途和留存属性的强一致性、这些属性如何被分配的可信来源，以及目录自身完整性随时间变化的可审计性。一旦要求这些属性，数据基础设施与合规行为之间的边界实际上就消失了。Microsoft Purview 通过支持自动发现、分类和策略执行的元数据目录（Data Map）展示了集中治理。Data Guard 等基于用途的方法展示了目录如何存储语义标签，从而在访问时驱动细粒度掩码。

### A Shift That’s Easy to Miss
*一个容易被忽视的转变*

Most attention remains on acting mechanisms. From a systems perspective, the more consequential shift may be happening elsewhere. Data platforms are evolving from systems designed to store information into systems that actively determine what personal data exists and where action must be taken. They are becoming environments where personal data is registered across heterogeneous backends; ownership, purpose, and retention are attached and maintained; and the inventory used by every control is constructed and verified. Increasingly, these decisions are made automatically, at runtime, by software.

> 大多数注意力仍集中在执行机制上。从系统角度看，更具深远影响的转变可能正在别处发生。数据平台正在从旨在存储信息的系统演变为主动确定存在哪些个人数据以及必须在何处采取行动的系统。它们正在成为这样的环境：个人数据在异构后端之间被注册；所有权、用途和留存被附加并维护；每个控制措施所使用的清单被构建和验证。越来越多的这些决策是由软件在运行时自动做出的。

### A Question for the Computing Community
*向计算界提出的一个问题*

If privacy and retention controls depend so heavily on the quality of the metadata they consult, then the problem we are facing is not just about building better scrubbers or policy engines. It is about building better systems to maintain a complete, current view of personal data. In practice, it is not clear that we are investing enough effort in engineering the catalog layer these controls depend on.

> 如果隐私与留存控制如此严重地依赖于它们所查询的元数据的质量，那么我们面临的问题就不仅仅是构建更好的清除器或策略引擎。而是要构建更好的系统来维护个人数据的完整、最新视图。在实践中，我们并不清楚是否在这些控制措施所依赖的目录层的工程化上投入了足够的努力。

Disclosure: AI tools were used to help organize and shape this draft; the ideas, technical analysis, and operational observations are the author’s own.

> 披露：本文使用了 AI 工具来帮助组织和塑造草稿；其中的观点、技术分析和运营观察均为作者本人所有。

## 附录：参考与脚注（原文）

References

1. NIST. Privacy Framework, Version 1.0. 2020. (Inventory and Mapping, ID.IM-P.); https://www.nist.gov/system/files/documents/2021/05/05/NIST-Privacy-Framework-V1.0-Core-PDF.pdf

2. Jacques-Silva, G. et al. Unified Lineage System: Tracking Data Provenance at Scale. SIGMOD-Companion ’25. 2025.

3. Meta Engineering. How Meta discovers data flows via lineage at scale. 2025.

4. Sun, C., Guggenberger, N., and Shastri, S. Faults and Pitfalls in Implementing the Right to be Forgotten, Communications 69, 6. (2026).

5. Goldsteen, A. et al. Forgotten @ Scale, arXiv:1910.13784 (2019).

6. GDPR, Article 17 (Right to erasure), https://gdpr-info.eu/art-17-gdpr/

7. Grünewald, E., and Schurbert, L. Scalable Discovery and Continuous Inventory of Personal Data at Rest in Cloud Native Systems, ICSOC 2022; https://link.springer.com/chapter/10.1007/978-3-031-20984-0_36

8. OpenLineage Specification. https://openlineage.io/

9. Ahmad, S. et al. Microsoft Purview: A System for Central Governance of Data, VLDB 16, 12 (2023).

10. Tran, K. et al. Data Guard, arXiv:2502.01998 (2025).

Abhinav Jaiswal is a software engineer specializing in large-scale data processing, privacy engineering, and distributed systems.

---
*英文原文版权归 Communications of the ACM 及作者所有；中文译文由 AI 辅助生成，仅供学习参考。*