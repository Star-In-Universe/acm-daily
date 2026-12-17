# AI Factories: It’s Time to Rethink the Cloud-HPC Divide

## AI工厂：重构云与HPC的边界

**来源**：Communications of the ACM（）　|　**发布**：2026-12-16 13:34（美东）　|　**北京时间**：2026-12-17 01:34　|　**作者**：

[原文链接](https://cacm.acm.org/research/ai-factories-its-time-to-rethink-the-cloud-hpc-divide/)　·　生成于 2026-12-17 14:43

![思维导图](mindmap.png)

---

## 一、摘要

> 融合HPC性能与云弹性，构建统一AI基础设施。

AI已成为科学与产业的基础能力，其基础设施正从分散的HPC与云平台走向融合。文章指出，现代AI流水线同时包含长时、紧耦合的训练任务与弹性、交互式的推理服务，而传统上将HPC与云视为独立孤岛的做法会导致昂贵的加速器资源碎片化与利用率低下。作者提出“集成双栈架构”：在共享的计算、存储与网络资源池上，HPC栈承载性能关键型紧耦合负载，云栈暴露弹性服务，二者通过混合调度协调资源交换。文章以SLURM on Kubernetes、Flux等开源实践为例，说明调度器协同、共享记账与统一数据服务可实现跨栈资源调配，同时保留各自执行语义。对于主权AI工厂，这种架构既能满足大规模训练的性能隔离需求，又能提供云式的可访问性与服务体验，避免形成并行的资源孤岛，从而支撑从数据准备、训练到推理部署的完整AI生命周期。

## 二、核心要点

1. AI工厂需在单一基础设施内同时支持紧耦合模型训练与弹性用户服务，将HPC与云割裂会造成加速器资源碎片化。
2. 云与HPC在多租户粒度上存在根本差异：HPC以集群级独占分配保障性能隔离，云以节点或加速器级细粒度共享实现弹性。
3. GPU多租户适合短时、突发的推理与轻量微调，但大规模LLM训练因长时同步与吞吐优化需求，仍需独占GPU。
4. 集成双栈架构通过混合调度实现跨栈资源交换：云侧可临时借用HPC空闲节点，HPC侧可将短任务卸载至云编排。
5. SLURM on Kubernetes、Slinky SLURM operator与Flux等项目展示了调度器协同与双向资源委托的可行路径。
6. 统一数据基座需整合并行文件系统、对象接口与数据管理服务，以支撑吞吐密集型训练与延迟敏感型推理。

## 三、关键词对照

| English | 中文 |
| --- | --- |
| AI Factory | AI工厂 |
| High-Performance Computing (HPC) | 高性能计算 |
| Dual-Stack Architecture | 双栈架构 |
| Hybrid Scheduling | 混合调度 |
| Multitenancy | 多租户 |
| Serverless Computing | 无服务器计算 |
| Function-as-a-Service (FaaS) | 函数即服务 |
| Retrieval-Augmented Generation (RAG) | 检索增强生成 |
| Sovereign AI | 主权AI |
| Collective Communication | 集合通信 |
| Prefill/Decode | 预填充/解码阶段 |
| RDMA | 远程直接内存访问 |

## 四、中英对照全文

Artificial intelligence has become a foundational capability for science, industry, and public administration. Modern AI systems require sustained access to large-scale computation, high-throughput data pipelines, and specialized accelerators, elevating AI infrastructure itself to a strategic asset. In response, both industry and governments are investing in purpose-built systems—commonly referred to as AI factories—designed to industrialize the production of AI models and intelligent services.

> 人工智能已成为科学、产业和公共管理的基础能力。现代AI系统需要持续获取大规模算力、高吞吐数据管道和专用加速器，这使AI基础设施本身上升为一种战略资产。作为回应，产业界和政府都在投资专用系统——通常被称为AI工厂——旨在将AI模型和智能服务的生产工业化。

AI factories emerge at the convergence of high-performance computing (HPC) and cloud computing. Cloud platforms have enabled broad AI adoption through elastic resource provisioning, managed services, and high-level abstractions that support rapid experimentation and large-scale inference. As training workloads have grown in scale, these platforms increasingly incorporate technologies long associated with HPC, including low-latency interconnects, collective communication libraries, and tightly coupled accelerator clusters.

> AI工厂诞生于高性能计算（HPC）与云计算的交汇处。云平台通过弹性资源供给、托管服务以及支持快速实验和大规模推理的高层抽象，推动了AI的广泛采用。随着训练工作负载规模的增长，这些平台越来越多地引入长期与HPC相关的技术，包括低延迟互连、集合通信库以及紧耦合的加速器集群。

### Key Insights
*核心洞见*

AI factories must support both tightly coupled model training and elastic, user-facing AI services within one infrastructure.

> AI工厂必须在同一套基础设施内同时支持紧耦合的模型训练和弹性的、面向用户的AI服务。

Treating HPC and cloud as separate silos fragments expensive accelerator resources and limits accessibility.

> 将HPC与云视为彼此隔离的孤岛，会割裂昂贵的加速器资源并限制可访问性。

An integrated dual-stack architecture can combine HPC performance isolation with cloud-style usability, elasticity, and service interfaces.

> 集成的双栈架构可以将HPC的性能隔离与云风格的易用性、弹性和服务接口结合起来。

Hybrid scheduling and shared data services let workloads use the right execution model while improving utilization and supporting sovereign AI ecosystems.

> 混合调度和共享数据服务让工作负载能够采用合适的执行模型，同时提高利用率并支撑主权AI生态。

Conversely, HPC systems are evolving beyond their traditional role of supporting batch-oriented, tightly coupled scientific workloads. Modern supercomputers increasingly integrate cloud-inspired technologies such as containerized environments, Kubernetes-based orchestration, and interactive development interfaces to better support data-intensive and AI-driven workflows. This bidirectional convergence reflects the structure of contemporary AI pipelines, which span data preparation, experimentation, training, and deployment, and require both peak performance and flexible access models.

> 反过来，HPC系统也在超越其支持批处理式、紧耦合科学工作负载的传统角色。现代超级计算机越来越多地集成受云启发的技术，如容器化环境、基于Kubernetes的编排和交互式开发接口，以更好地支持数据密集型和AI驱动的工作流。这种双向趋同反映了当代AI流水线的结构：它横跨数据准备、实验、训练和部署，既需要峰值性能，也需要灵活的访问模型。

The convergence is particularly acute for sovereign AI factories. Driven by concerns over data sovereignty, regulatory compliance, and technological dependence, governments are building national or regional AI infrastructures. Often, these projects are anchored in existing supercomputing facilities. Although these systems provide the performance required for large-scale training, they must also deliver the accessibility and service-oriented experience expected by AI practitioners if they are to support a broad ecosystem of users.

> 这种趋同对主权AI工厂尤为突出。出于对数据主权、监管合规和技术依赖的担忧，各国政府正在建设国家或区域性的AI基础设施。这些项目往往依托现有的超级计算设施。尽管这些系统提供了大规模训练所需的性能，但若要支撑广泛的用户生态，它们还必须提供AI从业者所期望的可访问性和面向服务的体验。

This dual requirement poses a central architectural challenge. AI factories must support performance-critical, tightly coupled workloads alongside interactive, service-driven AI workflows within a single infrastructure. Treating HPC and cloud approaches as separate silos leads to fragmentation and underutilization. Instead, AI factories call for integrated designs that combine the strengths of both paradigms.

> 这种双重需求构成了核心的架构挑战。AI工厂必须在单一基础设施内同时支持性能关键的紧耦合工作负载和交互式的、服务驱动的AI工作流。将HPC与云方法视为彼此隔离的孤岛会导致碎片化和利用率不足。相反，AI工厂需要能够结合两种范式优势的集成设计。

In this article, we argue for a dual-stack architecture in which high-performance execution and cloud-style services are integrated rather than isolated, sharing compute, data, and AI software stacks. Such integration improves utilization, lowers barriers to entry, and enables AI factories to serve as sustainable foundations for next-generation AI ecosystems.

> 在本文中，我们主张采用双栈架构，将高性能执行与云风格服务集成而非隔离，共享计算、数据和AI软件栈。这种集成可提高利用率、降低准入门槛，并使AI工厂成为下一代AI生态的可持续基础。

### Comparing Cloud and HPC settings
*比较云与HPC环境*

Cloud and HPC technologies evolved for different objectives and workloads, leading to distinct usage patterns and performance characteristics (summarized in the table below). Here, we review their main trade-offs.

> 云与HPC技术是为不同目标和负载而演进的，因而形成了不同的使用模式和性能特征（汇总于下表）。在此我们回顾它们的主要权衡。

We use cloud primarily to denote an operational model rather than a specific public-cloud provider: API-driven provisioning, elastic resource management, service-oriented access, managed abstractions, and fine-grained multitenancy. Kubernetes, OpenStack, OpenNebula, and serverless/function-as-a-service (FaaS) platforms are examples of technologies that can implement parts of this model. Conversely, by cloud-inspired HPC we refer to the adoption of these operational features within supercomputing environments, without implying that the infrastructure is necessarily hosted by a commercial cloud provider.

> 我们主要用“云”来指代一种运营模式，而非特定的公有云提供商：API驱动的资源供给、弹性资源管理、面向服务的访问、托管抽象以及细粒度多租户。Kubernetes、OpenStack、OpenNebula以及无服务器/函数即服务（FaaS）平台，都是可实现该模式部分环节的技术示例。反过来，我们所说的“受云启发的HPC”是指在超级计算环境中采用这些运营特性，并不意味着基础设施必须由商业云提供商托管。

Cloud and HPC systems differ substantially in how they realize multitenancy, which in turn shapes their suitability for different AI workloads. Contemporary HPC systems are multitenant at the cluster level: Multiple users share the same supercomputer, while batch schedulers such as SLURM allocate exclusive sets of nodes to individual jobs. This model provides strong performance isolation and predictability and aligns well with long-running, tightly coupled workloads, including large-scale AI training. However, once resources are allocated, they remain statically assigned for the duration of the job, even if they are partially underutilized.

> 云与HPC系统在实现多租户的方式上差异显著，这进而影响它们对不同AI工作负载的适用性。当代HPC系统在集群层面实现多租户：多个用户共享同一台超级计算机，而SLURM等批处理调度器为单个作业分配独占的节点集合。这种模型提供强性能隔离和可预测性，与长时间运行、紧耦合的工作负载（包括大规模AI训练）高度契合。然而，资源一旦分配，就会在作业持续期间保持静态分配，即使部分资源未被充分利用。

Cloud-oriented platforms commonly emphasize finer-grained multitenancy, often at the node or accelerator level, although the degree of sharing is a deployment choice rather than an inherent property of Kubernetes or cloud software alone. Through virtualization and containerization, a single physical node can host workloads from multiple tenants with strong isolation. This fine-grained sharing enables elasticity and rapid scaling, which are essential for bursty, interactive, and user-facing applications, but it can introduce overheads from isolation, networking, credential management, scheduling, and resource accounting, even when containers themselves run close to bare metal.

> 面向云的平台通常强调更细粒度的多租户，往往在节点或加速器层面实现，尽管共享程度是部署选择，而非Kubernetes或云软件本身固有的属性。通过虚拟化和容器化，单个物理节点可以承载来自多个租户的工作负载并实现强隔离。这种细粒度共享带来弹性和快速扩缩容，这对突发性、交互式和面向用户的应用至关重要，但即使容器本身接近裸金属运行，也可能因隔离、网络、凭证管理、调度和资源计量而引入开销。

These differences become more apparent for GPU resources. GPU multitenancy is particularly effective for elastic inference and light fine-tuning workloads, where jobs are short-lived, bursty, and often underutilize a full GPU. In such cases—common in embedding generation pipelines for retrieval-augmented generation (RAG) and other inference-heavy services—sharing GPUs improves utilization and cost efficiency while maintaining acceptable isolation.

> 这些差异在GPU资源上更为明显。GPU多租户对弹性推理和轻量微调工作负载尤为有效，这类作业生命周期短、突发性强，且往往无法充分利用整块GPU。在此类场景中——常见于检索增强生成（RAG）的嵌入生成流水线以及其他推理密集型服务——共享GPU可在保持可接受隔离的同时提高利用率和成本效率。

By contrast, large-scale AI training, especially LLM training, is poorly suited to GPU multitenancy. Training workloads are long-running, tightly synchronized, and throughput optimized, saturating compute, memory, and interconnect resources and assuming exclusive GPU access. Sharing GPUs introduces contention and performance variability that increase wall-clock time and cost, which is why training clusters in both HPC and cloud environments typically favor dedicated GPUs.

> 相比之下，大规模AI训练，尤其是LLM训练，不适合GPU多租户。训练工作负载运行时间长、同步紧密、以吞吐量优化为目标，会饱和计算、内存和互连资源，并假定独占GPU访问。共享GPU会引入争用和性能波动，增加实际耗时和成本，这就是HPC和云环境中的训练集群通常都倾向于使用专用GPU的原因。

In general, HPC offers low-latency interconnects and fast parallel storage, but it lacks elasticity and burstability: Jobs receive static allocations, and queueing can delay provisioning from minutes to days. In contrast, public clouds prioritize usability, multitenant efficiency, and strong security. They achieve this agility through virtualization and higher-level, often HTTP-based interfaces, typically trading some performance for flexibility.

> 总体而言，HPC提供低延迟互连和快速并行存储，但缺乏弹性和突发能力：作业获得静态分配，排队可能使资源供给延迟数分钟到数天。相比之下，公有云优先考虑易用性、多租户效率和强安全性。它们通过虚拟化和更高层的、通常基于HTTP的接口实现这种敏捷性，通常以牺牲部分性能换取灵活性。

These differences can be attributed to the characteristics of workloads that have dominated each field since its inception. However, the ecosystems are converging and now both host interactive and batch jobs. Although clouds have historically been associated with resource dynamism, urgent HPC is introducing time-sensitive applications such as earthquake prediction and wildfire modeling that demand immediate response. AI further blurs boundaries: Training is long-running and statically scheduled, whereas inference is elastic and latency sensitive. The rise of high-performance serverless computing demonstrates the need to support interactive workloads efficiently in both cloud and HPC, a need that will grow with more heterogeneous agentic AI.

> 这些差异可归因于各自领域自诞生以来占主导地位的工作负载特征。然而，两个生态正在趋同，如今都承载交互式和批处理作业。尽管云历来与资源动态性相关联，紧急HPC正在引入地震预测和野火建模等需要即时响应的时间敏感型应用。AI进一步模糊了边界：训练是长时间运行且静态调度的，而推理是弹性的且对延迟敏感。高性能无服务器计算的兴起表明，云和HPC都需要高效支持交互式工作负载，而随着更多异构智能体AI的出现，这一需求还将增长。

For AI factories to mature into public digital infrastructures—supporting both interactive and batch workloads—they must bridge two traditions: cloud systems optimized for usability and elasticity, and HPC systems optimized for performance and predictability. Their historically divergent design choices have created a practical gap in tooling, scheduling, data access, and operational models. Building successful AI factories therefore requires the two ecosystems to cooperate and integrate, rather than evolve in isolation, so workloads can move seamlessly across a shared pool of resources without losing their expected semantics. This convergence surfaces several open challenges, which we outline next.

> AI工厂若要成熟为公共数字基础设施——同时支持交互式和批处理工作负载——就必须弥合两种传统：为易用性和弹性优化的云系统，以及为性能和可预测性优化的HPC系统。它们历史上分道扬镳的设计选择在工具、调度、数据访问和运营模型上造成了实际差距。因此，建设成功的AI工厂需要两个生态合作与集成，而非各自孤立演进，使工作负载能够在共享资源池中无缝迁移而不丢失其预期语义。这种趋同暴露出若干开放挑战，我们接下来将概述。

### Toward an Integrated Dual Stack
*走向集成的双栈*

AI factories are often built under two very different conditions. Greenfield deployments may adopt cloud-native platforms from the outset, while many national and regional initiatives must evolve existing HPC supercomputing infrastructure. These brownfield scenarios face a fundamental architectural challenge: how to integrate cloud-style elasticity and service abstractions with performance-oriented HPC systems without fragmenting resources. We identify three broad strategies: conservative extension, isolated dual stacks, and integrated dual stacks.

> AI工厂通常在两种截然不同的条件下建设。绿地部署可能从一开始就采用云原生平台，而许多国家和区域项目则必须演进现有的HPC超级计算基础设施。这些棕地场景面临一个根本性的架构挑战：如何在不割裂资源的前提下，将云风格的弹性和服务抽象与面向性能的HPC系统集成。我们识别出三种总体策略：保守扩展、隔离双栈和集成双栈。

The conservative approach preserves the traditional HPC software stack and exposes it through thin Web portals or lightweight cloud front ends that proxy requests to a batch scheduler. While minimally disruptive, this design leaves core execution semantics unchanged. Users must still reason about queues, static allocations, and low-level configuration details. Such environments remain poorly suited to elastic inference services or agent-based workloads that require rapid scaling and dynamic resource management.

> 保守方法保留传统HPC软件栈，并通过薄型Web门户或轻量云前端将其暴露出来，由前端将请求代理到批处理调度器。这种设计干扰最小，但核心执行语义保持不变。用户仍须考虑队列、静态分配和底层配置细节。此类环境仍难以适应需要快速扩缩容和动态资源管理的弹性推理服务或基于智能体的工作负载。

A second strategy deploys two isolated stacks: a cloud-native platform on new hardware for AI workloads, alongside the existing HPC system for traditional simulation and tightly coupled jobs. Although this separation simplifies operations in the short term, it creates hardware and software islands. Accelerators cannot be easily shared across stacks, leading to underutilization during demand imbalances. Operational complexity also increases, as different tools, policies, and expertise are required to manage each environment.

> 第二种策略部署两个隔离的栈：在新硬件上为AI工作负载部署云原生平台，同时保留现有HPC系统用于传统仿真和紧耦合作业。尽管这种分离在短期内简化了运维，但它造成了硬件和软件孤岛。加速器无法在栈间轻松共享，导致需求不均衡时利用率不足。运维复杂性也会增加，因为管理每个环境需要不同的工具、策略和专业知识。

We therefore advocate an integrated dual-stack architecture (see figure), in which HPC and cloud environments coexist over a shared pool of compute, storage, and networking resources. In this model, tightly coupled, performance-critical workloads execute primarily through the HPC stack, while elastic and service-oriented workloads are exposed through the cloud stack. Crucially, the two stacks are not isolated: Their schedulers are coordinated so resources can be shared under controlled policies.

> 因此，我们主张采用集成的双栈架构（见图），其中HPC与云环境共存于共享的计算、存储和网络资源池之上。在该模型中，紧耦合、性能关键的工作负载主要通过HPC栈执行，而弹性和面向服务的工作负载通过云栈暴露。关键在于，两个栈并非隔离：它们的调度器相互协调，使资源能够在受控策略下共享。

The core mechanism enabling this model is hybrid scheduling. Rather than merging execution environments into a single system, hybrid scheduling coordinates them through explicit resource exchange policies. When demand spikes occur on the cloud side—for example, due to inference traffic or interactive experimentation—the cloud scheduler can temporarily draw idle nodes from the HPC resource pool. Such idle capacity often arises from queue fragmentation or scheduling granularity. These nodes can be allocated to elastic workloads with preemption or checkpointing policies that preserve higher-priority batch jobs.

> 实现该模型的核心机制是混合调度。混合调度并不将执行环境合并为单一系统，而是通过显式的资源交换策略对其进行协调。当云侧出现需求峰值时——例如由于推理流量或交互式实验——云调度器可以临时从HPC资源池中借用空闲节点。此类空闲容量通常源于队列碎片化或调度粒度。这些节点可以分配给弹性工作负载，并采用抢占或检查点策略以保护更高优先级的批处理作业。

Conversely, the HPC scheduler can offload suitable workloads to cloud-managed resources. Short-running jobs, I/O-dominated tasks, parameter sweeps, or lightweight fine-tuning workloads may execute efficiently under cloud orchestration. Steering these jobs away from the main HPC queue reduces contention and improves turnaround time for tightly coupled applications. Importantly, while cloud workloads can often be migrated to dedicated HPC nodes with limited disruption, deeply synchronized HPC jobs are harder to relocate due to strict network and placement constraints. Hybrid policies must therefore account for asymmetry in workload mobility.

> 反过来，HPC调度器可以将合适的工作负载卸载到云管理的资源上。短时作业、I/O密集型任务、参数扫描或轻量微调工作负载可能在云编排下高效执行。将这些作业从主HPC队列中分流可减少争用，并改善紧耦合应用的周转时间。重要的是，云工作负载通常可以在干扰有限的情况下迁移到专用HPC节点，而深度同步的HPC作业由于严格的网络和放置约束更难迁移。因此，混合策略必须考虑工作负载可迁移性的不对称。

From a systems perspective, integration favors coordination rather than unification. Kubernetes increasingly serves as a substrate for elastic, containerized workloads, while HPC workload managers continue to provide strong guarantees for tightly coupled execution. Open source technologies are essential in this space, enabling transparent integration between schedulers, shared resource accounting, and cross-stack placement decisions without locking institutions into proprietary control planes.

> 从系统角度看，集成倾向于协调而非统一。Kubernetes日益成为弹性、容器化工作负载的底座，而HPC工作负载管理器继续为紧耦合执行提供强保证。开源技术在这一领域至关重要，它使调度器之间的透明集成、共享资源计量以及跨栈放置决策成为可能，而不会将机构锁定在专有控制平面中。

Several open and commercial initiatives illustrate different paths toward such coordination. Projects such as CoreWeave’s SUNK (SLURM on Kubernetes) and the Slinky SLURM operator integrate SLURM-managed resources into Kubernetes control planes. Conversely, open source workload managers such as Flux demonstrate how elasticity and nested scheduling can be introduced into HPC environments. Flux’s graph-based resource model and its ability to run within or alongside SLURM enable hierarchical and bidirectional resource delegation between batch and container orchestration systems. These approaches show that integration does not require abandoning established tools, but rather extending them with interoperable interfaces and shared accounting. Open source infrastructure software plays a critical role in this model. Platforms such as OpenStack and OpenNebula provide cloud abstractions that can federate with supercomputing resources, while open scheduler interfaces and APIs allow capacity exchange without vendor lock-in. This openness is particularly important for sovereign AI initiatives that seek transparency, interoperability, and long-term sustainability.

> 若干开源和商业举措展示了实现此类协调的不同路径。CoreWeave的SUNK（SLURM on Kubernetes）和Slinky SLURM operator等项目将SLURM管理的资源集成到Kubernetes控制平面中。反过来，Flux等开源工作负载管理器展示了如何将弹性和嵌套调度引入HPC环境。Flux基于图的资源模型及其在SLURM内部或与之并行运行的能力，使批处理与容器编排系统之间能够进行分层和双向的资源委托。这些方法表明，集成并不需要放弃既有工具，而是要用可互操作的接口和共享计量对其进行扩展。开源基础设施软件在这一模型中扮演关键角色。OpenStack和OpenNebula等平台提供可与超级计算资源联合的云抽象，而开放的调度器接口和API允许在不锁定供应商的情况下交换容量。这种开放性对于追求透明性、互操作性和长期可持续性的主权AI举措尤为重要。

Prior work on HPC-Kubernetes integration has explored several complementary directions, including running Kubernetes on HPC allocations, exposing SLURM-managed resources through Kubernetes, supporting hybrid AI/HPC workflows, and dynamically scaling inference services on supercomputing infrastructure. Our proposal is not intended to replace these mechanisms. Rather, we position the integrated dual stack as an architectural pattern for AI factories: a shared resource substrate governed by explicit cross-stack policies for two workload classes that have different execution semantics—long-running, accelerator-intensive training and fine-tuning jobs, and elastic, interactive, user-facing workloads such as inference, agents, and data processing. The key distinction is therefore not the use of Kubernetes or SLURM alone, but rather coordinated capacity exchange, shared accounting, and unified data/service access across both stacks.

> 此前关于HPC-Kubernetes集成的工作探索了若干互补方向，包括在HPC分配上运行Kubernetes、通过Kubernetes暴露SLURM管理的资源、支持混合AI/HPC工作流，以及在超级计算基础设施上动态扩缩容推理服务。我们的提议并非要取代这些机制。相反，我们将集成双栈定位为AI工厂的一种架构模式：一个共享资源底座，由显式的跨栈策略治理，服务于两类执行语义不同的工作负载——长时间运行、加速器密集的训练和微调作业，以及弹性、交互式、面向用户的工作负载（如推理、智能体和数据处理）。因此，关键区别不在于单独使用Kubernetes还是SLURM，而在于跨两个栈的协调容量交换、共享计量以及统一的数据/服务访问。

Finally, the integrated dual-stack architecture assumes shared access to data and AI services across both environments. As illustrated in the figure, datasets and storage services form a common substrate, and higher-level AI services can draw resources from either stack according to policy and workload characteristics. Inference services exposed through cloud interfaces may temporarily scale onto HPC nodes, while performance-critical training jobs retain predictable access to high-speed interconnects. This coordinated model avoids isolated accelerator islands and enables AI factories to function as unified, efficient digital infrastructures rather than parallel systems competing for resources.

> 最后，集成双栈架构假定两个环境共享对数据和AI服务的访问。如图所示，数据集和存储服务构成共同底座，更高层的AI服务可根据策略和工作负载特征从任一栈获取资源。通过云接口暴露的推理服务可以临时扩展到HPC节点上，而性能关键的训练作业则保留对高速互连的可预测访问。这种协调模型避免了孤立的加速器孤岛，使AI工厂能够作为统一、高效的数字基础设施运行，而非相互争夺资源的并行系统。

In the next sections, we examine how this integrated dual-stack model addresses the distinct requirements of AI training, inference, and end-to-end workflows.

> 在接下来的章节中，我们考察这种集成双栈模型如何满足AI训练、推理和端到端工作流的不同需求。

AI training requires scalable orchestration and performance isolation. Modern AI workloads increasingly rely on large-scale, GPU-accelerated clusters. Kubernetes has emerged as a dominant control plane for these environments, providing orchestration, scheduling, and ecosystem integration for frameworks such as Ray, Dask, and Spark. Production deployments span thousands of nodes; for example, OpenAI reported scaling Kubernetes beyond 7,000 nodes during GPT-3 training, and similar large-scale clusters are now common. Thus, AI factories should support Kubernetes and its surrounding software ecosystem as first-class infrastructure, while retaining the performance isolation, topology awareness, and predictable accelerator allocation traditionally associated with HPC operations.

> AI训练需要可扩展的编排和性能隔离。现代AI工作负载日益依赖大规模GPU加速集群。Kubernetes已成为这些环境的主导控制平面，为Ray、Dask和Spark等框架提供编排、调度和生态集成。生产部署规模可达数千节点；例如，OpenAI曾报告在GPT-3训练期间将Kubernetes扩展到7,000多个节点，类似的大规模集群如今已很常见。因此，AI工厂应将Kubernetes及其周边软件生态作为一等基础设施予以支持，同时保留传统上与HPC运维相关的性能隔离、拓扑感知和可预测的加速器分配。

In many HPC environments, Kubernetes is introduced indirectly through “Kubernetes on HPC” wrappers that translate pods into SLURM jobs using container runtimes such as Singularity or Apptainer. While these approaches simplify containerized job submission, they inherit key limitations of traditional batch scheduling: static resource allocation, limited elasticity, and coarse-grained control over heterogeneous GPU resources. As a result, workloads cannot dynamically adapt to cluster conditions, and advanced scheduling strategies such as bin-packing or topology-aware placement remain difficult.

> 在许多HPC环境中，Kubernetes是通过“Kubernetes on HPC”包装器间接引入的，这些包装器使用Singularity或Apptainer等容器运行时将pod转换为SLURM作业。尽管这些方法简化了容器化作业提交，但它们继承了传统批处理调度的关键局限：静态资源分配、有限的弹性，以及对异构GPU资源的粗粒度控制。因此，工作负载无法动态适应集群状况，而装箱或拓扑感知放置等高级调度策略仍然难以实现。

For large-scale AI training, the primary requirement is not aggressive multitenancy but rather predictable performance and efficient accelerator utilization. Training workloads are typically long-running, tightly synchronized, and optimized for throughput, assuming exclusive access to GPUs and high-performance interconnects. The architectural challenge is therefore to reconcile Kubernetes-native execution models with the performance guarantees traditionally provided by HPC systems.

> 对于大规模AI训练，首要需求不是激进的多租户，而是可预测的性能和高效的加速器利用。训练工作负载通常长时间运行、同步紧密、以吞吐量优化为目标，假定独占访问GPU和高性能互连。因此，架构挑战在于将Kubernetes原生执行模型与传统上由HPC系统提供的性能保证相协调。

On the cloud side, AI factories should provide GPU-backed Kubernetes clusters that can elastically access shared pools of accelerators across both cloud-managed and HPC-managed nodes. This does not imply fine-grained GPU sharing for tightly coupled training jobs, but rather coordinated resource pooling that reduces fragmentation and improves overall utilization. Hybrid scheduling policies can allow elastic or lower-priority workloads to opportunistically consume idle capacity, while preserving dedicated allocations for performance-critical training.

> 在云侧，AI工厂应提供GPU支持的Kubernetes集群，能够弹性访问跨云管理节点和HPC管理节点的共享加速器池。这并不意味着对紧耦合训练作业进行细粒度GPU共享，而是协调资源池化，以减少碎片化并提高整体利用率。混合调度策略可以允许弹性或较低优先级的工作负载机会性地使用空闲容量，同时为性能关键的训练保留专用分配。

On the HPC side, integrating Kubernetes requires adapting it to latency-sensitive, accelerator-intensive workloads. This includes fast pod startup, topology- and network-aware scheduling (e.g., RDMA- or InfiniBand-capable nodes), explicit GPU isolation, and quality-of-service mechanisms that preserve throughput for tightly coupled jobs. The goal is not to replace HPC schedulers outright, but rather to enable coordinated operation between batch-oriented and Kubernetes-native environments over a shared resource substrate.

> 在HPC侧，集成Kubernetes需要使其适应延迟敏感、加速器密集的工作负载。这包括快速pod启动、拓扑和网络感知调度（例如支持RDMA或InfiniBand的节点）、显式GPU隔离，以及为紧耦合作业保持吞吐量的服务质量机制。目标不是直接取代HPC调度器，而是在共享资源底座上实现面向批处理的环境与Kubernetes原生环境之间的协调运行。

AI inference and data processing require burstable execution models. AI inference and data processing workloads differ fundamentally from large-scale training. They are typically demand-driven, latency-sensitive, and highly elastic, making static resource allocation inefficient. In cloud environments, FaaS and related serverless models provide fine-grained scaling, rapid startup, and consumption-based execution. These properties have made serverless computing attractive for event-driven analytics and increasingly for AI inference and preprocessing pipelines.

> AI推理和数据处理需要可突发的执行模型。AI推理和数据处理工作负载与大规模训练有根本不同。它们通常由需求驱动、对延迟敏感且高度弹性，使静态资源分配效率低下。在云环境中，FaaS及相关无服务器模型提供细粒度扩缩容、快速启动和按用量计费的执行。这些特性使无服务器计算对事件驱动分析具有吸引力，并日益适用于AI推理和预处理流水线。

Traditional HPC systems are not designed for such bursty workloads. Although several projects have introduced FaaS-like capabilities into supercomputing environments—such as rFaaS, HPCWhisk, LithopsHPC, and funcX—these systems typically inherit the constraints of batch schedulers. Queue-based allocation introduces startup latencies ranging from minutes to hours, preventing rapid scaling and limiting responsiveness. Consequently, HPC platforms struggle to support workloads that require launching hundreds or thousands of short-lived tasks within milliseconds.

> 传统HPC系统并非为这类突发性工作负载而设计。尽管已有若干项目将类FaaS能力引入超级计算环境——如rFaaS、HPCWhisk、LithopsHPC和funcX——但这些系统通常继承批处理调度器的约束。基于队列的分配会带来从数分钟到数小时的启动延迟，阻碍快速扩缩容并限制响应能力。因此，HPC平台难以支持需要在毫秒内启动数百或数千个短生命周期任务的工作负载。

Bridging this gap requires rethinking elasticity in performance-oriented environments. Future AI factories must support rapid burst allocation while preserving access to low-latency interconnects such as RDMA and InfiniBand. Achieving this convergence demands coordination between cloud-style execution models and HPC communication stacks. Emerging approaches—such as burst computing, high-frequency data shuffling, and flexible resource abstractions—illustrate how fine-grained parallelism and performance networking can coexist.

> 弥合这一差距需要重新思考面向性能的环境中的弹性。未来的 AI 工厂必须支持快速突发分配，同时保留对 RDMA 和 InfiniBand 等低延迟互连的访问。实现这种融合需要云式执行模型与 HPC 通信栈之间的协调。新兴方法——如突发计算、高频数据混洗和灵活的资源抽象——展示了细粒度并行与高性能网络如何能够共存。

From a cloud perspective, AI factories should expose burstable execution services for inference and data processing that can transparently span cloud and HPC resources. Hybrid schedulers can place short-lived or latency-sensitive workloads on idle supercomputing nodes when available, while falling back to cloud-managed capacity during demand spikes. This coordinated pooling improves utilization without exposing users to infrastructure complexity.

> 从云的角度看，AI 工厂应提供可突发的推理和数据处理执行服务，这些服务能够透明地跨越云和 HPC 资源。混合调度器可以在有空闲超级计算节点时，将短时或延迟敏感的工作负载放置其上，而在需求高峰时回退到云管理的容量。这种协调式资源池化提高了利用率，同时不让用户面对基础设施的复杂性。

From an HPC perspective, supporting elastic inference requires reducing cold-start overheads, enabling fast I/O paths, and exposing accelerators and high-performance networks to short-lived tasks. Systems must support higher concurrency than traditional batch environments and interoperate with both containerized and parallel programming models. The goal is to enable responsiveness without sacrificing throughput for long-running jobs.

> 从 HPC 的角度看，支持弹性推理需要降低冷启动开销、启用快速 I/O 路径，并向短时任务开放加速器和高性能网络。系统必须支持比传统批处理环境更高的并发度，并与容器化和并行编程模型互操作。目标是在不牺牲长时作业吞吐量的前提下实现响应能力。

LLM inference further highlights the need for such flexibility. Inference commonly consists of a compute-intensive “prefill” phase followed by a memory-bound “decode” phase. Treating these phases uniformly can lead to interference between throughput-oriented and latency-sensitive tasks. Separating them into independently scheduled units allows hybrid schedulers to better match workload characteristics to available resources, improving both responsiveness and overall utilization within a shared infrastructure.

> LLM 推理进一步凸显了这种灵活性的必要性。推理通常由计算密集的“prefill”阶段和随后受内存带宽限制的“decode”阶段组成。将这两个阶段统一对待可能导致面向吞吐量的任务与延迟敏感任务之间相互干扰。将它们分离为独立调度的单元，可使混合调度器更好地将工作负载特征与可用资源匹配，从而在共享基础设施内同时改善响应能力和整体利用率。

Supporting end-to-end AI workflows. Modern AI workflows are data-driven and iterative. Progress in training, inference, and evaluation depends not only on computational performance, but also on the ability to efficiently discover, access, share, and reuse large and heterogeneous datasets. Empirical studies show that data ingestion, preprocessing, and validation often dominate the cost of production AI pipelines, frequently exceeding the cost of model training itself. These activities are exploratory and collaborative, involving practitioners with diverse backgrounds and evolving resource requirements.

> 支持端到端 AI 工作流。现代 AI 工作流是数据驱动且迭代式的。训练、推理和评估的进展不仅取决于计算性能，还取决于高效发现、访问、共享和复用大规模异构数据集的能力。实证研究表明，数据摄取、预处理和验证往往主导生产级 AI 流水线的成本，常常超过模型训练本身的成本。这些活动具有探索性和协作性，涉及背景多样、资源需求不断演变的从业者。

Cloud platforms address these needs by tightly integrating storage and execution. Data services are exposed through standardized APIs and coupled with elastic compute environments, enabling rapid iteration while enforcing access control and lifecycle management. This integration allows datasets to be shared across teams and workflows without manual data movement or infrastructure reconfiguration.

> 云平台通过紧密集成存储与执行来满足这些需求。数据服务通过标准化 API 暴露，并与弹性计算环境耦合，从而在实施访问控制和生命周期管理的同时实现快速迭代。这种集成使数据集能够跨团队和工作流共享，而无需手动移动数据或重新配置基础设施。

In contrast, traditional supercomputing environments have treated storage and execution as separate infrastructure layers. Parallel file systems provide high throughput for tightly coupled applications, but they are typically optimized for performance rather than controlled sharing, governance, or external access. Interactive environments and pipeline orchestration tools are often layered on top of batch schedulers, forcing users to overprovision resources to maintain responsiveness and limiting dynamic adaptation across workflow stages.

> 相比之下，传统超级计算环境将存储和执行视为分离的基础设施层。并行文件系统为紧耦合应用提供高吞吐量，但通常针对性能而非受控共享、治理或外部访问进行优化。交互式环境和流水线编排工具往往叠加在批处理调度器之上，迫使用户过度配置资源以维持响应能力，并限制了跨工作流阶段的动态适配。

AI factories must therefore provide unified, high-performance storage platforms that span both HPC and cloud execution models. Rather than privileging a single storage abstraction, the goal is to combine parallel file systems, object interfaces, and data management services into a coherent layer that ensures controlled, policy-aware, and optimized access to massive datasets. This unified data substrate should support both throughput-intensive training and latency-sensitive inference, while enabling secure sharing across projects and institutions.

> 因此，AI 工厂必须提供统一的高性能存储平台，同时覆盖 HPC 和云执行模型。目标不是偏向某一种存储抽象，而是将并行文件系统、对象接口和数据管理服务组合成一个连贯的层，确保对海量数据集的受控、策略感知且优化的访问。这一统一数据基座应同时支持吞吐量密集的训练和延迟敏感的推理，并支持跨项目和机构的安全共享。

From a cloud perspective, this implies integrating storage services with elastic compute and workflow orchestration so that data access, scaling, and cost controls are coordinated. From an HPC perspective, it requires exposing high-performance storage and accelerators through managed interfaces that support collaboration, governance, and dynamic resource allocation. Only by jointly aligning storage, data management, and execution can AI factories support the full AI lifecycle efficiently and at scale.

> 从云的角度看，这意味着将存储服务与弹性计算和工作流编排集成，使数据访问、扩缩容和成本控制得到协调。从 HPC 的角度看，这要求通过支持协作、治理和动态资源分配的受管接口开放高性能存储和加速器。只有将存储、数据管理和执行协同对齐，AI 工厂才能高效且大规模地支持完整的 AI 生命周期。

### Conclusion
*结论*

AI factories are emerging as critical infrastructures for the large-scale production of AI models and services. Their workloads span tightly coupled, performance-critical training and fine-tuning tasks as well as elastic, interactive workflows for data processing, experimentation, and inference. Addressing these divergent requirements within isolated cloud and HPC infrastructures leads to fragmentation, inefficiency, and limited accessibility.

> AI 工厂正成为大规模生产 AI 模型和服务的关键基础设施。其工作负载既包括紧耦合、性能关键的训练和微调任务，也包括用于数据处理、实验和推理的弹性交互式工作流。在彼此隔离的云和 HPC 基础设施中应对这些迥异的需求，会导致碎片化、低效率和可访问性受限。

In this article, we argue that AI factories must integrate, rather than separate, high-performance and cloud-style computing. We propose a dual-stack architecture in which HPC and cloud execution environments coexist over a shared pool of compute, network, and storage resources. Central to this model is hybrid scheduling that coordinates batch and elastic workloads, allowing controlled resource sharing while preserving performance guarantees. Shared data and AI software layers further enable end-to-end workflows to span experimentation, training, and deployment without duplication or manual coordination.

> 在本文中，我们主张 AI 工厂必须整合而非分离高性能计算与云式计算。我们提出一种双栈架构，其中 HPC 和云执行环境共存于共享的计算、网络和存储资源池之上。该模型的核心是协调批处理与弹性工作负载的混合调度，在保留性能保证的同时实现受控的资源共享。共享的数据和 AI 软件层进一步使端到端工作流能够跨越实验、训练和部署，而无需重复或手动协调。

The need for such integration is particularly acute in sovereign AI factories, many of which are built on existing supercomputing infrastructure but must also support cloud-like access for a broad community of users. Without coordinated resource management and service-oriented interfaces, these systems risk remaining underutilized or serving only a narrow expert audience.

> 这种整合需求在主权 AI 工厂中尤为迫切，其中许多建立在现有超级计算基础设施之上，但还必须为广泛的用户群体支持类云的访问方式。如果没有协调的资源管理和面向服务的接口，这些系统可能面临利用率不足或仅服务于少数专家用户的风险。

A practical implementation path is incremental. First, AI factories should expose a common identity, accounting, and data-access layer across HPC and cloud-facing services. Second, they should introduce policy-based capacity exchange between batch and elastic schedulers, initially for opportunistic or preemptible workloads such as inference, preprocessing, and parameter sweeps. Third, they should extend these policies to accelerator-aware placement, topology constraints, and quality-of-service guarantees for large-scale training. This staged approach allows existing supercomputing centers to adopt cloud-style services without abandoning proven HPC schedulers or fragmenting accelerator resources.

> 一条切实可行的实施路径是渐进式的。首先，AI 工厂应在 HPC 和面向云的服务之间暴露统一的身份、计费和数据访问层。其次，应在批处理调度器和弹性调度器之间引入基于容量的策略交换，初期针对推理、预处理和参数扫描等机会型或可抢占工作负载。第三，应将这些策略扩展到加速器感知的放置、拓扑约束以及大规模训练的服务质量保证。这种分阶段的方法使现有超级计算中心能够采用云式服务，而不必放弃经过验证的 HPC 调度器或使加速器资源碎片化。

By rethinking the cloud-HPC divide and embracing integrated dual-stack designs, AI factories can combine performance, efficiency, and accessibility within a single infrastructure. This convergence provides a practical foundation for sustainable, scalable, and sovereign AI ecosystems.

> 通过重新思考云与 HPC 的分界并采用集成的双栈设计，AI 工厂可以在单一基础设施内兼顾性能、效率和可访问性。这种融合为可持续、可扩展且自主可控的 AI 生态系统提供了切实的基础。

---
*英文原文版权归 Communications of the ACM 及作者所有；中文译文由 AI 辅助生成，仅供学习参考。*