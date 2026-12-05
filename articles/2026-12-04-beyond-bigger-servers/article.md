# Beyond Bigger Servers

## 超越大型服务器：基于Docker的水平扩展

**来源**：Communications of the ACM（Blog@CACM）　|　**发布**：2026-12-04 16:03（美东）　|　**北京时间**：2026-12-05 04:03　|　**作者**：Ashok Kumar Singamsetty

[原文链接](https://cacm.acm.org/blogcacm/beyond-bigger-servers/)　·　生成于 2026-12-05 16:33

![思维导图](mindmap.png)

---

## 一、摘要

> 企业应用如何通过Docker实现可靠的水平扩展。

企业应用面临不可预测的工作负载、增长的用户群体、持续交付期望和严格的可用性要求。传统垂直扩展受硬件限制、成本上升和可用性风险制约。水平扩展通过将工作负载分布到多个应用实例来提供替代方案，而Docker容器化通过将应用和依赖打包成一致、可移植的部署单元来支持这一方法。然而，容器化本身并不保证可扩展性。有效的水平扩展需要无状态应用设计、编排、弹性依赖、可观测性和安全治理。文章探讨了从垂直扩展到分布式容量的转变，Docker作为标准化部署基础，无状态架构如何支持应用复制，弹性扩展需要工作负载感知，高可用性不仅仅是多个容器，数据库瓶颈问题，可观测性成为架构要求，以及安全和运营治理。结论指出，基于Docker的水平扩展将企业基础设施管理从单个服务器转向可重复的应用实例和协调的工作负载操作，但其优势取决于状态管理、编排、下游容量、可观测性和安全等方面的架构决策。成功不是以部署的容器数量来衡量，而是以可预测地增加容量同时保持性能、可靠性和运营控制的能力来衡量。

## 二、核心要点

1. 垂直扩展通过增加单个服务器的CPU、内存等资源来应对需求，但面临硬件限制、成本增加和可用性风险。
2. Docker容器化通过打包应用和依赖实现一致、可移植的部署单元，但需要编排平台如Kubernetes来实现调度、服务发现和健康管理。
3. 无状态应用设计将共享状态外部化到数据库、缓存或对象存储，但引入了分布式一致性、幂等性和重试机制等新挑战。
4. Kubernetes水平Pod自动扩缩容可根据CPU、内存或自定义指标调整副本数，但需选择有意义的性能指标并考虑系统级瓶颈。
5. 水平扩展可能导致共享数据库成为瓶颈，需采用连接池、查询优化、缓存、读副本、分区和异步处理等技术，并权衡一致性、复杂性和成本。
6. 可观测性（指标、日志、分布式追踪）应纳入应用架构，OpenTelemetry提供标准化遥测数据生成和收集方法，帮助诊断分布式应用和指导扩缩容决策。

## 三、关键词对照

| English | 中文 |
| --- | --- |
| Vertical Scaling | 垂直扩展 |
| Horizontal Scaling | 水平扩展 |
| Docker | Docker容器 |
| Containerization | 容器化 |
| Orchestration | 编排 |
| Kubernetes | Kubernetes |
| Stateless Architecture | 无状态架构 |
| Twelve-Factor App | 十二要素应用 |
| Idempotency | 幂等性 |
| Horizontal Pod Autoscaling | 水平Pod自动扩缩容 |
| High Availability | 高可用性 |
| Observability | 可观测性 |
| OpenTelemetry | OpenTelemetry |
| Site Reliability Engineering | 站点可靠性工程 |
| National Institute of Standards and Technology | 美国国家标准与技术研究院 |

## 四、中英对照全文

Enterprise applications face unpredictable workloads, growing user populations, continuous delivery expectations, and stringent availability requirements. Traditional infrastructure strategies often address increasing demand through vertical scaling—adding CPU, memory, or computing capacity to existing servers. Although effective initially, vertical scaling encounters hardware limits, increasing costs, and availability risks.

> 企业应用面临不可预测的工作负载、不断增长的用户群体、持续交付的期望以及严格的可用性要求。传统基础设施策略通常通过垂直扩展来应对不断增长的需求——为现有服务器增加CPU、内存或计算能力。尽管最初有效，但垂直扩展会遇到硬件限制、成本增加和可用性风险。

Horizontal scaling offers an alternative by distributing workloads across multiple application instances. Docker-based containerization supports this approach by packaging applications and dependencies into consistent, portable deployment units.

> 水平扩展通过将工作负载分布到多个应用实例来提供另一种选择。基于Docker的容器化通过将应用和依赖项打包成一致、可移植的部署单元来支持这种方法。

However, containerization alone does not guarantee scalability. Effective horizontal scaling requires stateless application design, orchestration, resilient dependencies, observability, and security governance.

> 然而，仅靠容器化并不能保证可扩展性。有效的水平扩展需要无状态应用设计、编排、弹性依赖、可观测性和安全治理。

The central question is how reliably enterprise software can accommodate additional capacity without introducing new bottlenecks or operational complexity.

> 核心问题在于，企业软件如何在不引入新瓶颈或操作复杂性的情况下可靠地容纳额外容量。

### From Vertical Scaling to Distributed Capacity
*从垂直扩展到分布式容量*

Vertical scaling increases resources assigned to an application instance. Horizontal scaling distributes workloads across multiple instances.

> 垂直扩展增加分配给应用实例的资源。水平扩展将工作负载分布到多个实例。

For example, an application running on a 16-core server might be upgraded to a 64-core machine. Alternatively, workloads could be distributed across smaller instances behind a load balancer.

> 例如，运行在16核服务器上的应用可能升级到64核机器。或者，工作负载可以分布到负载均衡器后面的较小实例上。

Horizontal scaling supports fault isolation, incremental capacity expansion, and workload distribution. However, it introduces challenges involving network communication, shared-state management, synchronization, and failure coordination. Scaling decisions should therefore consider workload characteristics, rather than assuming additional instances automatically improve performance.

> 水平扩展支持故障隔离、增量容量扩展和工作负载分布。然而，它引入了涉及网络通信、共享状态管理、同步和故障协调的挑战。因此，扩展决策应考虑工作负载特征，而不是假设增加实例会自动提高性能。

### Docker as a Standardized Deployment Foundation
*Docker作为标准化部署基础*

Traditional enterprise infrastructure often struggles to maintain consistent application environments across servers. Differences in runtime versions, dependencies, configurations, and deployment procedures can introduce unexpected behavior. Docker addresses this through container images that package applications with their runtime dependencies. These images can be deployed repeatedly across compatible infrastructure, reducing environment-specific variation while supporting standardized deployment pipelines and reproducible releases.

> 传统企业基础设施通常难以在服务器之间保持一致的应用程序环境。运行时版本、依赖项、配置和部署程序的差异可能引入意外行为。Docker通过容器镜像解决了这个问题，容器镜像将应用程序与其运行时依赖项打包在一起。这些镜像可以在兼容的基础设施上重复部署，减少环境特定的差异，同时支持标准化部署管道和可重现的发布。

However, Docker primarily provides application packaging and container execution. Container orchestration platforms such as Kubernetes extend this model through scheduling, service discovery, health management, and declarative deployment. Containerization enables repeatability, while orchestration enables coordinated operations at scale.

> 然而，Docker主要提供应用程序打包和容器执行。容器编排平台如Kubernetes通过调度、服务发现、健康管理和声明式部署扩展了这一模型。容器化实现了可重复性，而编排实现了规模化的协调操作。

### Stateless Architecture Enables Application Replication
*无状态架构支持应用复制*

Effective horizontal scaling requires minimizing dependencies on instance-specific state. Consider an application storing user sessions directly in server memory. If subsequent requests reach different instances, session information may become unavailable. Stateless application design addresses this by externalizing shared state into databases, distributed caches, object storage, or other services.

> 有效的水平扩展需要最小化对实例特定状态的依赖。考虑一个将用户会话直接存储在服务器内存中的应用程序。如果后续请求到达不同的实例，会话信息可能变得不可用。无状态应用设计通过将共享状态外部化到数据库、分布式缓存、对象存储或其他服务来解决这个问题。

The Twelve-Factor App methodology recommends stateless processes with persistent information maintained in backing services. However, externalizing state introduces additional considerations. Distributed caches require consistency strategies, databases must manage concurrent transactions, and asynchronous operations need appropriate retry mechanisms. Idempotency becomes particularly important because requests may be repeated following failures. Statelessness is therefore an architectural foundation rather than a complete solution to distributed consistency.

> 十二要素应用方法论推荐无状态进程，持久信息保存在后端服务中。然而，外部化状态引入了额外的考虑因素。分布式缓存需要一致性策略，数据库必须管理并发事务，异步操作需要适当的重试机制。幂等性变得尤为重要，因为请求可能在失败后重复。因此，无状态性是架构基础，而不是分布式一致性的完整解决方案。

### Elastic Scaling Requires Workload Awareness
*弹性扩展需要工作负载感知*

Enterprise traffic patterns vary significantly. Retail platforms experience seasonal demand, financial systems encounter periodic processing peaks, and internal applications may experience concentrated business-hour usage. Maintaining infrastructure sized for peak demand can waste resources.

> 企业流量模式差异显著。零售平台经历季节性需求，金融系统遇到周期性处理峰值，内部应用可能经历集中的工作时间使用。维护为峰值需求配置的基础设施可能会浪费资源。

Kubernetes Horizontal Pod Autoscaling adjusts application replica counts using CPU, memory, and supported custom or external metrics. However, CPU utilization is not always the most appropriate indicator. Queue depth may better represent demand for asynchronous workers, while request concurrency or throughput may be more relevant for APIs.

> Kubernetes水平Pod自动扩缩使用CPU、内存和支持的自定义或外部指标来调整应用副本数。然而，CPU利用率并不总是最合适的指标。队列深度可能更好地代表异步工作者的需求，而请求并发性或吞吐量可能对API更相关。

Autoscaling also depends on infrastructure capacity and instance startup times. Effective elasticity requires meaningful performance metrics, capacity planning, and an understanding of system-wide bottlenecks.

> 自动扩缩还取决于基础设施容量和实例启动时间。有效的弹性需要有意义的性能指标、容量规划以及对系统范围瓶颈的理解。

### High Availability Is More Than Multiple Containers
*高可用性不仅仅是多个容器*

Multiple application instances reduce dependence on individual processes or machines. If one instance fails, others may continue processing requests.

> 多个应用实例减少了对单个进程或机器的依赖。如果一个实例失败，其他实例可以继续处理请求。

Kubernetes supports recovery through controllers, readiness probes, liveness probes, and rolling deployments. Readiness checks determine whether instances should receive traffic, while liveness checks identify containers requiring restarts. Rolling deployments introduce application updates incrementally.

> Kubernetes通过控制器、就绪探针、存活探针和滚动部署支持恢复。就绪检查确定实例是否应接收流量，而存活检查识别需要重启的容器。滚动部署逐步引入应用更新。

However, replication does not guarantee availability when shared databases, external APIs, or network infrastructure remain single points of failure. Resilience requires redundancy across failure domains, graceful shutdown, dependency isolation, and recovery planning. Availability must be evaluated across the entire architecture.

> 然而，当共享数据库、外部API或网络基础设施仍然是单点故障时，复制并不能保证可用性。弹性需要跨故障域的冗余、优雅关闭、依赖隔离和恢复规划。必须在整个架构中评估可用性。

### The Database Bottleneck Problem
*数据库瓶颈问题*

A common consequence of horizontal scaling is increased pressure on shared infrastructure. Suppose an enterprise API expands from five instances to twenty, with all instances accessing the same database. If the database is near capacity, additional instances may increase connection contention, query latency, and resource consumption. Performance can decline despite increased application capacity.

> 水平扩展的一个常见后果是共享基础设施压力增加。假设一个企业API从五个实例扩展到二十个，所有实例访问同一个数据库。如果数据库接近容量，额外的实例可能会增加连接争用、查询延迟和资源消耗。尽管应用容量增加，性能仍可能下降。

Potential improvements include connection pooling, query optimization, caching, read replicas, partitioning, and asynchronous processing. These techniques introduce trade-offs involving consistency, complexity, and operational cost. Google’s Site Reliability Engineering guidance emphasizes controlling overload and preventing failure amplification through uncontrolled retries.

> 潜在的改进包括连接池、查询优化、缓存、读副本、分区和异步处理。这些技术引入了涉及一致性、复杂性和操作成本的权衡。Google的站点可靠性工程指南强调控制过载并通过不受控制的重试防止故障放大。

### Observability Becomes an Architectural Requirement
*可观测性成为架构要求*

Distributed applications are harder to diagnose than applications running on individual servers. A request may traverse an API gateway, multiple services, databases, and external providers. Enterprise systems therefore require coordinated observability through metrics, logs, and distributed traces.

> 分布式应用比在单个服务器上运行的应用更难诊断。一个请求可能穿越API网关、多个服务、数据库和外部提供商。因此，企业系统需要通过指标、日志和分布式追踪进行协调的可观测性。

OpenTelemetry provides standardized approaches for generating and collecting telemetry across distributed applications. Metrics identify changes in latency, errors, throughput, and resource saturation. Logs provide operational details, while traces reveal request behavior across service boundaries. These capabilities also inform scaling decisions.

> OpenTelemetry提供了在分布式应用中生成和收集遥测数据的标准化方法。指标识别延迟、错误、吞吐量和资源饱和度的变化。日志提供操作细节，而追踪揭示跨服务边界的请求行为。这些能力也为扩展决策提供信息。

Without reliable telemetry, teams risk adding capacity to the wrong component or overlooking downstream constraints. Observability should be incorporated into application architecture rather than introduced only after production incidents.

> 没有可靠的遥测，团队可能面临向错误组件添加容量或忽视下游约束的风险。可观测性应纳入应用架构，而不是仅在生产事件后引入。

### Security and Operational Governance
*安全与操作治理*

Containerization introduces distinct security considerations. Enterprises must manage image integrity, software dependencies, secrets, runtime privileges, network communication, and orchestration access. The National Institute of Standards and Technology identifies risks involving container images, registries, orchestrators, host systems, and runtime environments. Recommended controls include vulnerability scanning, trusted base images, least-privilege access, network segmentation, and secure secret management.

> 容器化引入了独特的安全考虑。企业必须管理镜像完整性、软件依赖项、机密、运行时权限、网络通信和编排访问。美国国家标准与技术研究院指出了涉及容器镜像、注册表、编排器、主机系统和运行时环境的风险。推荐的控件包括漏洞扫描、可信基础镜像、最小权限访问、网络分段和安全机密管理。

Operational governance is equally important. Organizations need clear ownership of deployment pipelines, resource policies, incident response, and infrastructure configurations. Without appropriate controls, automation can accelerate the propagation of configuration errors and security vulnerabilities.

> 操作治理同样重要。组织需要明确部署管道、资源策略、事件响应和基础设施配置的所有权。没有适当的控制，自动化可能会加速配置错误和安全漏洞的传播。

### Architectural Trade-offs and Enterprise Adoption
*架构权衡与企业采用*

Docker-based horizontal scaling offers advantages but is not universally appropriate. Small applications with predictable workloads may operate efficiently on virtual machines or managed platforms. Container orchestration introduces additional networking, monitoring, security, and operational requirements. Adoption should therefore reflect measurable business and engineering needs, including workload variability, availability objectives, deployment frequency, and operational maturity.

> 基于Docker的水平扩展提供了优势，但并非普遍适用。工作负载可预测的小型应用可能在虚拟机或托管平台上高效运行。容器编排引入了额外的网络、监控、安全和操作要求。因此，采用应反映可衡量的业务和工程需求，包括工作负载可变性、可用性目标、部署频率和操作成熟度。

Enterprises should also assess whether independent service scaling justifies additional complexity. Importantly, horizontal scaling does not require microservices. Stateless monolithic applications can also be replicated effectively. The objective is to select the simplest architecture capable of meeting performance, reliability, and growth requirements.

> 企业还应评估独立服务扩展是否值得额外的复杂性。重要的是，水平扩展不需要微服务。无状态单体应用也可以有效复制。目标是选择能够满足性能、可靠性和增长要求的最简单架构。

### Evolving with Demand
*随需求演进*

Docker-based horizontal scaling shifts enterprise infrastructure management from individual servers toward repeatable application instances and coordinated workload operations. Its benefits include deployment consistency, availability, and operational flexibility.

> 基于Docker的水平扩展将企业基础设施管理从单个服务器转向可重复的应用实例和协调的工作负载操作。其优势包括部署一致性、可用性和操作灵活性。

However, these advantages depend on architectural decisions involving state management, orchestration, downstream capacity, observability, and security. Containerization simplifies application packaging but does not eliminate distributed-system complexity.

> 然而，这些优势取决于涉及状态管理、编排、下游容量、可观测性和安全的架构决策。容器化简化了应用打包，但并未消除分布式系统的复杂性。

For enterprise engineering teams, success is not measured by the number of deployed containers. It is measured by the ability to increase capacity predictably while maintaining performance, reliability, and operational control.

> 对于企业工程团队来说，成功不是以部署的容器数量来衡量的。而是以可预测地增加容量同时保持性能、可靠性和操作控制的能力来衡量。

The future of enterprise scalability lies not in continuously building larger servers, but in designing systems whose capacity can evolve with business demand.

> 企业可扩展性的未来不在于不断构建更大的服务器，而在于设计其容量能够随业务需求演进的系统。

Disclosure: This blog post was authored by the author, with AI assistance from OpenAI’s ChatGPT, Google Gemini for content refinement, and editorial support. Technical concepts were informed by official documentation and established industry publications. The author retains ownership and responsibility for the post’s content, analysis, and final wording.

> 披露：本博客文章由作者撰写，并借助 OpenAI 的 ChatGPT、Google Gemini 进行内容润色以及编辑支持等 AI 辅助。技术概念参考了官方文档和业内成熟出版物。作者保留对本文内容、分析及最终措辞的所有权和责任。

## 附录：参考与脚注（原文）

References

1. Docker Inc. What Is a Container? https://www.docker.com/resources/what-container/

2. Microsoft. Azure Architecture Center; https://learn.microsoft.com/en-us/azure/architecture/

3. Kubernetes. Overview of Kubernetes; https://kubernetes.io/docs/concepts/overview/

4. Wiggins, A. The Twelve-Factor App: Processes; https://12factor.net/processes

5. Kubernetes. Horizontal Pod Autoscaling; https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/

6. Kubernetes. Liveness, Readiness, and Startup Probes; https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/

7. Beyer, B., Jones, C., Petoff, J., and Murphy, N. R. (Eds.). Site Reliability Engineering: How Google Runs Production Systems. O’Reilly Media (2016); https://sre.google/sre-book/handling-overload/

8. OpenTelemetry. Documentation. https://opentelemetry.io/docs/

9. Souppaya, M., Morello, J., and Scarfone, K. Application Container Security Guide. NIST Special Publication 800-190 (2017); https://doi.org/10.6028/NIST.SP.800-190

Ashok Kumar Singamsetty is a Staff Software Engineer at Walmart Labs and a Senior Member of IEEE, with over 20 years of experience in software engineering, scalable systems, and emerging technologies. His work focuses on Generative AI, large language models, AI-powered personalization, intelligent search, and explainable AI, with an emphasis on translating advances in AI into scalable, practical software systems.

---
*英文原文版权归 Communications of the ACM 及作者所有；中文译文由 AI 辅助生成，仅供学习参考。*