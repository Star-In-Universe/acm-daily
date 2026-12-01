# Beyond Bits: Analog Computing for Real-Time Control

## 模拟计算赋能实时控制

**来源**：Communications of the ACM（）　|　**发布**：2026-12-01 09:30（美东）　|　**北京时间**：2026-12-01 21:30　|　**作者**：

[原文链接](https://cacm.acm.org/research/beyond-bits-analog-computing-for-real-time-control/)　·　生成于 2026-12-02 00:46

![思维导图](mindmap.png)

---

## 一、摘要

> 模拟计算以超低功耗和高速并行处理，为实时控制中的优化问题提供新思路。

数字计算在精度和可编程性上的优势使其取代了模拟计算，但随着计算需求激增，模拟计算因其在特定任务上的速度和能效优势重新受到关注。文章聚焦实时控制领域，特别是模型预测控制（MPC），该场景需要在毫秒级延迟内反复求解优化问题。作者提出一种混合数字-模拟架构：数字处理器负责感知、状态估计和线性化，模拟设备加速二次优化。基于微软的模拟光学计算机（AOC）模拟器，他们构建了模拟MPC框架，并在MuJoCo物理引擎中进行了仿真实验。初步结果表明，在非凸控制任务中，模拟MPC能够实现全局优化，避免传统局部搜索方法陷入局部最优，同时预计比数字求解器快几个数量级。文章还展望了该方向在鲁棒控制和多智能体控制等领域的扩展潜力，并呼吁控制理论、优化和硬件设计领域的研究者共同推进这一新兴交叉领域。

## 二、核心要点

1. 模拟计算通过连续物理量表示数据，在特定任务上可实现比数字计算低几个数量级的功耗和更高的速度。
2. 实时控制（如机器人、自动驾驶）需要在严格延迟约束下反复求解优化问题，是模拟计算的理想应用场景。
3. 作者提出混合数字-模拟MPC架构，利用模拟设备加速二次优化，数字部分处理感知和线性化等任务。
4. 基于微软AOC模拟器的实验显示，在非凸控制任务中，模拟MPC能找到全局最优解，而iLQG等局部搜索方法会陷入局部最优。
5. 在700多个MPC优化实例中，AOC数字孪生预计每个实例耗时约15微秒，而Gurobi数字求解器平均耗时4.46秒，速度提升多个数量级。
6. 模拟计算有望将MPC扩展到鲁棒控制和多智能体控制等更复杂的场景，并促进控制理论、优化和硬件设计的交叉研究。

## 三、关键词对照

| English | 中文 |
| --- | --- |
| Analog Computing | 模拟计算 |
| Model Predictive Control (MPC) | 模型预测控制 |
| Quadratic Optimization | 二次优化 |
| Analog Optical Computer (AOC) | 模拟光学计算机 |
| Digital Twin | 数字孪生 |
| Nonconvex Optimization | 非凸优化 |
| Gradient Descent | 梯度下降 |
| iLQG | 迭代线性二次高斯 |
| MuJoCo | MuJoCo物理引擎 |
| TOPS/W | 每瓦万亿次操作 |

## 四、中英对照全文

Long before the first transistor flickered to life, analog computers were solving complex equations using gears, levers, and oscilloscopes. Unlike digital computing, analog computing represents data through continuously varying physical quantities, such as voltage, current, or light intensity. Instead of binary arithmetic, analog computing encodes problems in physical systems whose dynamics yield the solution. Early examples include the Antikythera mechanism, a 2,000-year-old device for predicting celestial events, and wartime systems such as the Norden bombsight. Figure 1 shows a 1940s differential analyzer—a mechanical analog computer that performed calculus using interconnected gears, shafts, and rotating disks.

> 早在第一个晶体管问世之前，模拟计算机就已经在使用齿轮、杠杆和示波器来求解复杂方程。与数字计算不同，模拟计算通过连续变化的物理量（如电压、电流或光强）来表示数据。模拟计算不是采用二进制算术，而是将问题编码到物理系统中，通过系统的动力学演化来得到解。早期的例子包括安提基特拉机械——一台有2000年历史、用于预测天象的装置——以及战时系统如诺顿投弹瞄准器。图1展示了一台20世纪40年代的微分分析仪——一种机械模拟计算机，通过互连的齿轮、轴和旋转圆盘来执行微积分运算。

### Key Insights
*关键洞察*

Analog computing is experiencing a resurgence, driven by recent technological advances and growing investment from academia and industry. Analog systems are emerging as a promising path to dramatic speedups and energy-efficiency gains for selected computational workloads.

> 模拟计算正在复兴，这得益于近期的技术进步以及学术界和工业界不断增长的投资。模拟系统正成为一条有前景的路径，可为选定的计算工作负载带来显著的加速和能效提升。

Real-time control applications, such as robotics and industrial automation, are a natural fit for analog computing because they require repeated decision making under strict latency constraints.

> 实时控制应用（如机器人技术和工业自动化）天然适合模拟计算，因为它们需要在严格的延迟约束下反复做出决策。

Hybrid digital-analog architectures can accelerate optimization-intensive tasks at the heart of modern control systems while preserving existing control workflows.

> 数字-模拟混合架构可以加速现代控制系统核心的优化密集型任务，同时保留现有的控制工作流程。

Fast analog optimization can enable global optimization for control problems, overcoming limitations of common local-search-based approaches in challenging nonconvex environments.

> 快速模拟优化能够实现控制问题的全局优化，克服常见基于局部搜索的方法在具有挑战性的非凸环境中的局限性。

Analog computing opens new research opportunities at the intersection of control theory, optimization, robotics, and hardware design.

> 模拟计算在控制理论、优化、机器人技术和硬件设计的交叉领域开辟了新的研究机会。

Analog computing was largely supplanted by digital systems due to their superior precision, scalability, and programmability, alongside the rapid advances enabled by Moore’s Law. However, growing computational demands have renewed interest in analog computing, whose physical processes can perform certain operations extremely quickly and with orders-of-magnitude lower power consumption. Organizations from startups to large corporations are exploring next-generation analog computers, based on optics, electronics, or quantum annealing, for applications spanning healthcare, finance, and machine learning.

> 由于数字系统在精度、可扩展性和可编程性方面具有优势，加之摩尔定律带来的快速进步，模拟计算在很大程度上被数字系统所取代。然而，不断增长的计算需求重新点燃了人们对模拟计算的兴趣，其物理过程可以极快地执行某些操作，且功耗低几个数量级。从初创公司到大型企业，各类组织都在探索基于光学、电子或量子退火的下一代模拟计算机，应用领域涵盖医疗保健、金融和机器学习。

We argue that real-time control is a particularly compelling application domain for analog computing. Widely used in robotics, autonomous vehicles, and manufacturing, it demands repeated complex optimization under tight latency constraints—an excellent match for analog computing’s speed and energy efficiency. Moreover, many such problems involve only hundreds to thousands of decision variables, which fits within emerging analog hardware capabilities.

> 我们认为实时控制是模拟计算一个特别有吸引力的应用领域。它广泛应用于机器人、自动驾驶和制造业，需要在严格的延迟约束下反复进行复杂优化——这与模拟计算的速度和能效完美匹配。此外，许多此类问题仅涉及数百到数千个决策变量，这符合新兴模拟硬件的能力范围。

To explore this opportunity, we survey recent advances in analog computing and show how they apply to real-time control. Specifically, we build on recent work demonstrating the speed, energy efficiency, and robustness of analog hardware for quadratic optimization, and examine how such a computational primitive can be leveraged for model predictive control (MPC), widely used in robotics and industrial systems. We present an analog MPC framework and an end-to-end simulation pipeline built on the MuJoCo physics engine. Our simulation pipeline interfaces with Microsoft’s Analog Optical Computer (AOC) simulator, a hardware-aligned digital twin, enabling seamless integration with future AOC platforms. We experimentally explore the implications of embedding analog optimization into MPC and present encouraging preliminary results. To support further research, we released our analog MPC implementation and simulation pipeline.

> 为了探索这一机会，我们综述了模拟计算的最新进展，并展示它们如何应用于实时控制。具体而言，我们基于近期工作——这些工作展示了模拟硬件在二次优化中的速度、能效和鲁棒性——并研究如何利用这种计算原语来实现模型预测控制（MPC），后者广泛应用于机器人和工业系统。我们提出了一个模拟MPC框架和一个基于MuJoCo物理引擎的端到端仿真流水线。我们的仿真流水线与微软的模拟光学计算机（AOC）模拟器（一个与硬件对齐的数字孪生）对接，从而能够与未来的AOC平台无缝集成。我们通过实验探索了将模拟优化嵌入MPC的影响，并展示了令人鼓舞的初步结果。为支持进一步研究，我们发布了模拟MPC实现和仿真流水线。

We also outline a research agenda for extending our approach to additional core challenges in control. Pursuing this agenda could unlock strategies beyond the reach of digital hardware and inform the trajectory of next-generation analog systems. We view this as a fertile new research area at the intersection of algorithms, control theory, and hardware design, and invite researchers from all three communities to contribute to this emerging field.

> 我们还概述了一个研究议程，将我们的方法扩展到控制领域的其他核心挑战。推进这一议程可能解锁数字硬件无法企及的策略，并为下一代模拟系统的发展轨迹提供参考。我们认为这是算法、控制理论和硬件设计交叉领域一个富有成果的新研究方向，并邀请这三个领域的研究人员共同为这一新兴领域做出贡献。

### Recent Advances in Analog Computing
*模拟计算的最新进展*

Analog computing, long overshadowed by digital machines, has recently reemerged as a promising approach for certain computational tasks.

> 长期以来被数字机器所掩盖的模拟计算，最近重新崛起为某些计算任务的一种有前景的方法。

Researchers have explored a wide range of analog computing systems, including optical neural networks, laser-based and oscillator-based systems, and platforms based on spatial light modulators or exciton–polariton condensates. In parallel, advances in metasurfaces and photonic structures have enabled optical devices that implement mathematical operators such as differentiation and integration. Analog electronic systems, including memristor-based Hopfield networks, have also been explored for optimization.

> 研究人员探索了广泛的模拟计算系统，包括光学神经网络、基于激光和振荡器的系统，以及基于空间光调制器或激子-极化激元凝聚体的平台。与此同时，超表面和光子结构的进步使得实现数学算子（如微分和积分）的光学器件成为可能。模拟电子系统，包括基于忆阻器的Hopfield网络，也已被探索用于优化。

Industry investment in analog computing is also growing. Startups are developing photonic processors with large integrated optical circuits for AI inference and optimization workloads, and exploring coupled-laser systems for solving NP-hard problems. Large technology companies are pursuing related approaches, including optical Ising machines at NTT, annealing systems at Hitachi, and Microsoft’s recently introduced AOC.

> 工业界对模拟计算的投资也在增长。初创公司正在开发具有大型集成光路的光子处理器，用于AI推理和优化工作负载，并探索耦合激光系统以求解NP难问题。大型科技公司也在追求相关方法，包括NTT的光学伊辛机、日立的退火系统以及微软最近推出的AOC。

We henceforth use Microsoft’s AOC as a reference platform for illustrating analog computing.

> 下文我们使用微软的AOC作为参考平台来说明模拟计算。

### Analog Computing Meets Real-Time Control
*模拟计算遇上实时控制*

Real-time control is central to safety-critical and high-performance systems, where actions must be computed within strict time limits. A widely used approach is model predictive control (MPC), which repeatedly optimizes control actions over a finite time horizon using an explicit model of the system’s dynamics. MPC is a key technique in domains such as robotics, industrial automation, and energy systems, where traditional methods like PID control often struggle.

> 实时控制是安全关键和高性能系统的核心，其中动作必须在严格的时间限制内计算出来。一种广泛使用的方法是模型预测控制（MPC），它使用系统动力学的显式模型，在有限时间范围内反复优化控制动作。MPC是机器人、工业自动化和能源系统等领域的关键技术，在这些领域中，PID控制等传统方法往往难以应对。

An MPC controller operates in discrete time steps: At each control instant t, it observes the current system state s→t∈Rn and selects a control actiona→t∈Rm. The system then evolves according to system dynamics ϕ such that s→t+1=ϕ(s→t,a→t). For an autonomous vehicle, s→t might include position, velocity, and nearby objects, whereas a→t could encode throttle and steering commands. Both states and actions may comprise both continuous and discrete components.

> MPC控制器在离散时间步上运行：在每个控制时刻t，它观察当前系统状态s→t∈Rn并选择控制动作a→t∈Rm。然后系统根据动力学ϕ演化，使得s→t+1=ϕ(s→t,a→t)。对于自动驾驶车辆，s→t可能包括位置、速度和附近物体，而a→t可以编码油门和转向命令。状态和动作都可能包含连续和离散分量。

At each time step t, the controller solves an optimization problem over a finite horizon of length H. The decision variables are the H-long sequences of future control actions and induced states. A common formulation is the following quadratic optimization problem:

> 在每个时间步t，控制器在长度为H的有限范围内求解一个优化问题。决策变量是未来控制动作和诱导状态的H长序列。一种常见的表述是以下二次优化问题：

min a → , s → ∑ i = t t + H − 1 [ ( s → i + 1 − s → i + 1 ref ) T Q ( s → i + 1 − s → i + 1 ref ) + a → i T R a → i ]

> min a → , s → ∑ i = t t + H − 1 [ ( s → i + 1 − s → i + 1 ref ) T Q ( s → i + 1 − s → i + 1 ref ) + a → i T R a → i ]

subject to linearized system dynamics ∀i∈{t,...,t+H–1}:s→i+1=Ais→i+Bia→i+Ci.

> 受限于线性化系统动力学 ∀i∈{t,...,t+H–1}:s→i+1=Ais→i+Bia→i+Ci。

The objective function penalizes deviation from a target state and encourages smooth control by penalizing abrupt action changes. Additional constraints can enforce upper/lower limits on states or control actions.

> 目标函数惩罚与目标状态的偏差，并通过惩罚突然的动作变化来鼓励平滑控制。附加约束可以对状态或控制动作施加上下界。

After solving this optimization, MPC applies only the first control action, observes the new system state, and repeats the process at the next control instant.

> 求解此优化后，MPC仅应用第一个控制动作，观察新的系统状态，并在下一个控制时刻重复该过程。

Drawbacks of existing MPC solvers. Finding exact solutions to the above optimization problem is often too slow for time-sensitive control (e.g., drones, robots, cars). Consequently, common MPC solvers typically use local search around a nominal trajectory—often the time-shifted solution from the previous step. Approaches vary, from sampling-based methods and gradient-based methods to advanced techniques like Iterative Linear-Quadratic Gaussian (iLQG) that exploit second-order curvature. The effectiveness of these methods relies heavily on classical assumptions, such as continuous variables and convex costs.

> 现有MPC求解器的缺点。对于时间敏感的控制（如无人机、机器人、汽车），找到上述优化问题的精确解通常太慢。因此，常见的MPC求解器通常围绕标称轨迹（通常是上一步的时间平移解）进行局部搜索。方法各异，从基于采样的方法和基于梯度的方法，到利用二阶曲率的迭代线性二次高斯（iLQG）等先进技术。这些方法的有效性在很大程度上依赖于经典假设，如连续变量和凸成本。

Why analog MPC? Analog computing is a natural match for MPC for the following reasons:

> 为什么选择模拟MPC？模拟计算天然适合MPC，原因如下：

Structural alignment: MPC often reduces to quadratic optimization under linear constraints. Such problems map naturally to analog computing architectures like AOC.

> 结构对齐：MPC通常简化为线性约束下的二次优化。此类问题自然映射到AOC等模拟计算架构。

Speed and efficiency: MPC must often solve optimization problems under millisecond-scale latency constraints. Analog optoelectronic systems exploit massive optical parallelism, enabling projected efficiencies of hundreds of tera-operations per watt (TOPS/W) for quadratic optimization workloads.

> 速度和效率：MPC通常必须在毫秒级延迟约束下求解优化问题。模拟光电系统利用大规模光学并行性，对于二次优化工作负载，预计能效可达数百TOPS/W。

Improved exploration of nonconvex problems: Unlike traditional MPC solvers that rely on local search, fast analog optimization enables rapid exploration of multiple candidate solutions. As shown below, this can vastly improve performance on nonconvex control tasks.

> 改进非凸问题的探索：与依赖局部搜索的传统MPC求解器不同，快速模拟优化能够快速探索多个候选解。如下所示，这可以大幅提升非凸控制任务的性能。

Scale alignment: Even large MPC problems often involve thousands of variables, which is within the projected capacity of emerging analog platforms.

> 规模对齐：即使大型MPC问题通常也只涉及数千个变量，这在新兴模拟平台的预计能力范围内。

### Analog MPC
*模拟MPC*

Next, we present our analog MPC design. We envision a hybrid control architecture rather than an analog replacement for the full MPC stack: A conventional digital processor handles sensing, state estimation, and dynamics linearization, while an analog device accelerates the costly quadratic optimization step. We use the term analog MPC to refer to this architecture.

> 接下来，我们介绍我们的模拟MPC设计。我们设想一种混合控制架构，而不是用模拟替代整个MPC栈：传统数字处理器处理传感、状态估计和动力学线性化，而模拟设备加速昂贵的二次优化步骤。我们用术语模拟MPC来指代这种架构。

We begin by showing how analog computing can efficiently solve quadratic optimization problems. We then demonstrate how this capability can be leveraged for real-time control. While AOC grounds our discussion, the framework can be applied to any analog solver for quadratic optimization.

> 我们首先展示模拟计算如何高效求解二次优化问题。然后演示如何利用这种能力进行实时控制。虽然AOC为我们的讨论提供了基础，但该框架可以应用于任何用于二次优化的模拟求解器。

Analog quadratic optimization. AOC is a concrete instantiation of an optoelectronic analog computer designed for quadratic unconstrained mixed optimization (QUMO). AOC’s architecture and hardware properties, including speed, energy efficiency, and robustness to analog noise, are described in detail in Kalinin et al. Below, we briefly summarize the aspects most relevant for control optimization.

> 模拟二次优化。AOC是专为二次无约束混合优化（QUMO）设计的光电模拟计算机的具体实例。AOC的架构和硬件特性，包括速度、能效和对模拟噪声的鲁棒性，在Kalinin等人的文章中详细描述。下面我们简要总结与控制优化最相关的方面。

A QUMO objective is formulated as follows: minx→F(x→)=minx→12x→TQx→, where x→ is a vector with each entry xi in [–1,1], and Q is a real symmetric matrix.

> QUMO目标函数表述如下：minx→F(x→)=minx→12x→TQx→，其中x→是一个向量，每个元素xi在[–1,1]中，Q是实对称矩阵。

AOC executes an enhanced analog gradient descent loop that combines optical and electronic analog computing. The gradient descent update for a QUMO objective is: x→t+1=x→t–Δt·∇F(x→)=x→t–Δt·Qx→t, where Δt is the step size. The variables xi are represented in two physical analog domains: optics and electronics. AOC computation proceeds in iterations, each corresponding to a single gradient update step on F.

> AOC执行一个增强的模拟梯度下降循环，结合了光学和电子模拟计算。QUMO目标的梯度下降更新为：x→t+1=x→t–Δt·∇F(x→)=x→t–Δt·Qx→t，其中Δt是步长。变量xi在两个物理模拟域中表示：光学和电子。AOC计算按迭代进行，每次迭代对应F上的一个梯度更新步骤。

In the optical domain, each variable xi is represented as the brightness of a tiny light source, similar to the pixels in our phone displays. To compute Qx→, these light beams are projected onto a programmable projector that stores the entries of the matrix Q. Each position on this projector adjusts the amount of light passing through, so that the light intensity is scaled element-wise by the corresponding matrix value. The resulting beams are then collected by an imaging device, where the light from each column is combined. Thus, the system performs two steps, each involving massive parallelism (see Figure 2a):

> 在光学域中，每个变量xi表示为微小光源的亮度，类似于手机显示屏中的像素。为了计算Qx→，这些光束被投射到一个存储矩阵Q元素的可编程投影仪上。投影仪上的每个位置调整通过的光量，使得光强按对应的矩阵值逐元素缩放。然后，产生的光束由成像设备收集，其中来自每一列的光被合并。因此，系统执行两个步骤，每个步骤都涉及大规模并行性（见图2a）：

Fan-out: Each light beam is spread in parallel across a full row of the projector.

> 扇出：每个光束并行扩展到投影仪的整行。

Fan-in: Light from each column is summed together by the imaging system, producing the entries of Qx→.

> 扇入：来自每一列的光由成像系统求和，产生Qx→的元素。

The resulting optical representation of the variables is converted into voltages via cameras, similar to the ones present in our smartphones. Nonlinear functions can then be applied in analog electronics. For example, binary value assignments can be softly enforced by applying a smooth nonlinearity to each binary xi, e.g., f(xi)=tanh(cxi)+12 for some large constant c. This smoothly projects values toward {0,1}, and the gradient update becomes x→t+1=x→t–Δt∇F(f(x→t)).

> 变量的光学表示通过相机转换为电压，类似于智能手机中的相机。然后可以在模拟电子设备中应用非线性函数。例如，可以通过对每个二进制xi应用平滑非线性来软性强制二进制值分配，例如f(xi)=tanh(cxi)+12，其中c为某个大常数。这将值平滑地投影到{0,1}附近，梯度更新变为x→t+1=x→t–Δt∇F(f(x→t))。

Each pass through the optoelectronic loop corresponds to a gradient update. Unlike digital processors, the system operates without a global clock: Light propagation performs the matrix-vector multiplication, while analog electronics apply nonlinear updates. After each update, the new variable values are re-encoded by adjusting the brightness of the light sources, and the cycle repeats (see Figure 2b). In AOC, each such loop is projected to take ∼0.5ns, allowing thousands of gradient updates within a single microsecond and enabling rapid convergence. Additional techniques, such as momentum, annealing, and multi-start optimization, can also be implemented directly in the analog domain to accelerate convergence and reduce the risk of poor local minima.

> 每次经过光电循环对应一次梯度更新。与数字处理器不同，该系统没有全局时钟：光传播执行矩阵-向量乘法，而模拟电子器件应用非线性更新。每次更新后，通过调整光源亮度重新编码新的变量值，循环重复（见图2b）。在AOC中，每个这样的循环预计耗时约0.5纳秒，允许在单微秒内进行数千次梯度更新，从而实现快速收敛。其他技术，如动量、退火和多起点优化，也可以直接在模拟域中实现，以加速收敛并降低陷入不良局部极小值的风险。

As argued in Kalinin et al., this analog gradient descent approach could deliver substantial gains in speed and energy efficiency. Speed is attained by harnessing continuous-time, massively parallel physical processes. Energy use is minimized through passive components and by avoiding costly digital logic, memory access, and analog-digital conversions.

> 正如Kalinin等人所论述，这种模拟梯度下降方法可以在速度和能效方面带来显著收益。速度通过利用连续时间、大规模并行的物理过程来实现。能耗通过使用无源元件以及避免昂贵的数字逻辑、内存访问和模数转换来最小化。

Hardware experiments and projected evolution. In AOC hardware, micro-LED arrays encode optimization variables, a programmable spatial light modulator (SLM) implements matrix entries, and a photodetector array performs optical accumulation. A first-generation prototype built with commercially available components uses a 16-emitter micro-LED array and a spatial light modulator encoding a 16×16 matrix, with coordinatewise tanh nonlinearities applied by analog electronics between optical iterations. In this prototype, an optoelectronic gradient update takes ∼20ns (cf. projected ∼0.5ns), and configuring the light-modulator matrix requires 0 (milliseconds) instead of the nanosecond-microsecond regime targeted by emerging technologies. Figure 3 shows representative traces from experiments on the hardware while solving two QUMO instances where the 16 variables converge within 30μs. As with many analog systems, noise is present but can be mitigated. Increasing optical power or using multiple emitters per variable improves the signal-to-noise ratio. Moreover, because trajectories converge to a stable region, averaging the solution over a short convergence window (the shaded region in Figure 3) improves robustness with minimal energy overhead. Using this strategy, the value of the achieved solution in the experiments shown in Figure 3 is within 0.5% of the optimum.

> 硬件实验与预期演进。在AOC硬件中，micro-LED阵列编码优化变量，可编程空间光调制器（SLM）实现矩阵元素，光电探测器阵列执行光学累加。使用商用组件构建的第一代原型采用16发射器micro-LED阵列和编码16×16矩阵的空间光调制器，在光学迭代之间由模拟电子器件应用逐坐标的tanh非线性。在此原型中，一次光电梯度更新耗时约20纳秒（对比预期约0.5纳秒），配置光调制器矩阵需要0（毫秒）而非新兴技术所瞄准的纳秒-微秒量级。图3展示了在硬件上求解两个QUMO实例时的代表性实验轨迹，其中16个变量在30微秒内收敛。与许多模拟系统一样，噪声存在但可以缓解。增加光功率或为每个变量使用多个发射器可提高信噪比。此外，由于轨迹收敛到稳定区域，在短收敛窗口（图3中的阴影区域）内对解进行平均可以以最小的能量开销提高鲁棒性。使用此策略，图3所示实验中获得的解的值在最优值的0.5%以内。

These observations are consistent with the broader experimental study of the AOC hardware in Kalinin et al., which evaluates solution accuracy, noise robustness, and energy efficiency on the physical device. That work also introduces a digital twin of AOC that achieves more than 99% correspondence with the measured hardware behavior and has been used to study optimization instances with up to 100,000 variables. While these results are obtained in simulation rather than on the physical device, they provide evidence that the underlying approach can extend to substantially larger problem sizes. We incorporate this digital twin into our analog MPC simulation framework.

> 这些观察结果与Kalinin等人对AOC硬件的更广泛实验研究一致，该研究评估了物理设备上的解精度、噪声鲁棒性和能效。该工作还引入了AOC的数字孪生，其与实测硬件行为的对应度超过99%，并已用于研究多达100,000个变量的优化实例。虽然这些结果是在模拟而非物理设备上获得的，但它们提供了证据表明底层方法可以扩展到更大的问题规模。我们将此数字孪生纳入我们的模拟MPC仿真框架。

Although the AOC hardware prototype uses small arrays, the architecture scales naturally because each optimization variable corresponds to a single emitter-detector pair. The AOC study projects modules supporting thousands of variables, with systems composed of many modules scaling to tens of thousands of variables. Their analysis also suggests efficiencies around 500 TOPS/W at 8-bit precision, potentially 100x more energy efficient than state-of-the-art GPUs. This scale already matches large real-time control optimization problems.

> 尽管AOC硬件原型使用小阵列，但该架构自然可扩展，因为每个优化变量对应一个发射器-探测器对。AOC研究预计模块可支持数千个变量，由许多模块组成的系统可扩展到数万个变量。他们的分析还表明，在8位精度下效率约为500 TOPS/W，可能比最先进的GPU能效高100倍。这一规模已经匹配大型实时控制优化问题。

Analog MPC optimization. Recall that an MPC controller periodically solves the quadratic optimization problem:

> 模拟MPC优化。回顾一下，MPC控制器定期求解二次优化问题：

min a → , s → ∑ i = t t + H − 1 [ ( s → i + 1 − s → i + 1 ref ) T Q ( s → i + 1 − s → i + 1 ref ) + a → i T R a → i ]

> min a → , s → ∑ i = t t + H − 1 [ ( s → i + 1 − s → i + 1 ref ) T Q ( s → i + 1 − s → i + 1 ref ) + a → i T R a → i ]

subject to ∀i∈{t,...,t+H–1}:s→i+1=Ais→i+Bia→i+Ci.

> 约束条件 ∀i∈{t,...,t+H–1}:s→i+1=Ais→i+Bia→i+Ci。

This optimization problem is amenable to analog solutions. Specifically, the linear equality constraints can be incorporated into objective through quadratic penalty terms, which are directly supported by AOC. Alternatively, these equality constraints, together with the known current state s→t, allow all future state variables s→i to be expressed in terms of the control variables and thus eliminated from the optimization problem. Upper and lower bounds on decision variables can be enforced by normalizing them so that their limits align with the physical analog range [–1,1]. Mixed binary/continuous variables can be supported by applying suitable coordinate-wise nonlinear operators f, as described earlier.

> 该优化问题适合模拟求解。具体来说，线性等式约束可以通过二次惩罚项纳入目标函数，这直接由AOC支持。或者，这些等式约束连同已知的当前状态s→t，允许所有未来状态变量s→i用控制变量表示，从而从优化问题中消除。决策变量的上下界可以通过归一化使其极限与物理模拟范围[–1,1]对齐来强制执行。混合二进制/连续变量可以通过应用合适的逐坐标非线性算子f来支持，如前所述。

Thus, analog computing, whether using AOC or any other analog solver for quadratic optimization, can be harnessed to repeatedly and efficiently solve MPC optimization problems.

> 因此，无论是使用AOC还是任何其他用于二次优化的模拟求解器，模拟计算都可以被用来反复高效地求解MPC优化问题。

Algorithm 1 presents a high-level description of the full analog-powered MPC process.

> 算法1给出了完整的模拟驱动MPC过程的高层描述。

Deployment scenarios. For latency reasons, a practical deployment model for our hybrid digital-analog control architecture is to co-locate the analog module and digital controller, connected via a high-speed wired or low-latency wireless link. The analog device accelerates quadratic optimization, while the digital system handles sensing, state estimation, optimization problem formulation, and action enforcement. This model is well suited to real-time control tasks in industrial processes, robotics, and autonomous systems. Figure 4 illustrates one such deployment in the emerging datacenter robotics context, with AOC serving as the analog optimization engine.

> 部署场景。出于延迟原因，我们的混合数字-模拟控制架构的实用部署模型是将模拟模块和数字控制器放在同一位置，通过高速有线或低延迟无线链路连接。模拟设备加速二次优化，而数字系统处理传感、状态估计、优化问题构建和动作执行。该模型非常适合工业过程、机器人和自主系统中的实时控制任务。图4展示了在新兴的数据中心机器人背景下的一个此类部署，其中AOC作为模拟优化引擎。

Other deployments are also possible. For example, the analog optimization module could be embedded on the robot or placed at a nearby edge node, depending on latency, power, and bandwidth constraints. Recent work on robotic computation offloading highlights the associated latency-accuracy-power trade-offs, suggesting a broader design space for analog MPC deployments beyond tightly coupled architectures.

> 其他部署也是可能的。例如，模拟优化模块可以嵌入机器人上或放置在附近的边缘节点，取决于延迟、功率和带宽约束。最近关于机器人计算卸载的工作强调了相关的延迟-精度-功率权衡，表明模拟MPC部署的设计空间超越了紧耦合架构。

### Analog MPC Prototype, Simulation Platform, and Early Findings
*模拟MPC原型、仿真平台与初步发现*

Prototype and simulation pipeline. To evaluate our approach, we built on MuJoCo MPC, a simulation engine for real-time control. We extended it with an analog MPC planner that, at each control step, linearizes the system dynamics, formulates the resulting quadratic optimization problem, and solves it using Microsoft’s AOC digital twin via enhanced gradient descent. The resulting trajectory determines the next control input applied in simulation, and the process repeats at the next step. We released our implementation as open source.

> 原型与仿真流水线。为了评估我们的方法，我们基于MuJoCo MPC（一个用于实时控制的仿真引擎）进行了构建。我们扩展了它，加入了一个模拟MPC规划器，该规划器在每个控制步骤线性化系统动力学，构建所得的二次优化问题，并通过增强梯度下降使用微软的AOC数字孪生求解。所得轨迹确定在仿真中应用的下一个控制输入，过程在下一步重复。我们将实现作为开源发布。

Next, we discuss our preliminary results, suggesting that 1) replacing local search with global optimization in MPC can significantly improve decision making in nonconvex environments, and 2) analog computing enables timely global optimization where digital solvers are prohibitively slow.

> 接下来，我们讨论初步结果，表明1）在MPC中用全局优化替代局部搜索可以显著改善非凸环境中的决策，2）模拟计算使得数字求解器过于缓慢的及时全局优化成为可能。

On the value of global optimization in MPC. Analog MPC is especially promising in control settings where classical MPC assumptions—continuity or convexity—break down. We introduced a family of nonconvex control problems called Track and Avoid (TaA), where an agent is rewarded for approaching green targets and penalized for approaching red hazards. Both green and red points follow known, fixed trajectories. At each step, the agent’s state encodes its position and velocity, and its action specifies an acceleration to be applied.

> 关于MPC中全局优化的价值。模拟MPC在经典MPC假设——连续性或凸性——失效的控制设置中尤其有前景。我们引入了一类称为Track and Avoid（TaA）的非凸控制问题，其中智能体因接近绿色目标而获得奖励，因接近红色危险而受到惩罚。绿色和红色点都遵循已知的固定轨迹。在每个步骤，智能体的状态编码其位置和速度，其动作指定要应用的加速度。

In 1D TaA, the agent moves along a line with state s→i=(xi,x˙i) and control ai (acceleration). The dynamics are modeled as a linearization of the true dynamics ϕ, where s→i+1=Ais→i+Biai+Ci.

> 在1D TaA中，智能体沿直线移动，状态为s→i=(xi,x˙i)，控制为ai（加速度）。动力学建模为真实动力学ϕ的线性化，其中s→i+1=Ais→i+Biai+Ci。

Assume, for instance, a single static green target and a single static red hazard fixed at xgreen and xred, respectively. Over a horizon H, the control objective is:

> 例如，假设一个静态绿色目标和一个静态红色危险分别固定在xgreen和xred。在时间范围H内，控制目标为：

min { a i } ∑ i = t t + H − 1 [ α ( x i − x green ) 2 + β ( M − | x i − x red | ) 2 + γ a i 2 ]

> min { a i } ∑ i = t t + H − 1 [ α ( x i − x green ) 2 + β ( M − | x i − x red | ) 2 + γ a i 2 ]

subject to: ∀i∈{t,...,t+H–1}:s→i+1=Ais→i+Biai+Ci,xmin≤xi≤xmax,amin≤ai≤amax.

> 约束条件：∀i∈{t,...,t+H–1}:s→i+1=Ais→i+Biai+Ci,xmin≤xi≤xmax,amin≤ai≤amax。

Here, M is the maximum hazard distance, and α,β,γ control the trade-off between tracking, avoidance, and control effort. Figure 5 depicts the single-step cost (y-axis) as a function of the agent’s position, with the green target at x=3, the red hazard at x=0, and the position constrained to [–5,5]. The total cost (solid line) combines quadratic attraction to the target (α=1) and repulsion from the hazard (β=3), with no control cost (γ=0). Although the formulation includes a non-quadratic term (|xi–xred|), it can be recast as a quadratic program using auxiliary variables (details omitted), making it compatible with analog optimization.

> 这里，M是最大危险距离，α、β、γ控制跟踪、避障和控制努力之间的权衡。图5描绘了单步成本（y轴）作为智能体位置的函数，绿色目标在x=3，红色危险在x=0，位置约束在[–5,5]。总成本（实线）结合了对目标的二次吸引（α=1）和从危险处的排斥（β=3），没有控制成本（γ=0）。尽管公式包含非二次项（|xi–xred|），但可以使用辅助变量将其重新表述为二次规划（细节省略），使其与模拟优化兼容。

The TaA family extends naturally to higher dimensions, multiple moving targets and hazards, and additional obstacles such as walls or hoops. Figure 6 illustrates a 2D TaA task with a single target and hazard. As in the 1D example, the optimization landscape is nonconvex: Starting from the position in Figure 6a, the cost first increases as the agent (white ball) approaches the red hazard, but then decreases as it moves toward the bottom-left corner, which is the global optimum.

> TaA系列自然扩展到更高维度、多个移动目标和危险，以及额外的障碍物如墙壁或圆环。图6展示了具有单个目标和危险的2D TaA任务。如1D示例中一样，优化景观是非凸的：从图6a中的位置开始，成本首先随着智能体（白球）接近红色危险而增加，但随后随着它向全局最优的左下角移动而减少。

We implemented several flavors of TaA tasks in MuJoCo and evaluated our simulated analog MPC planner against three baselines: sampling, gradient descent, and iLQG. Preliminary results show that analog MPC’s ability to perform non-local optimization consistently yields lower-cost trajectories. For instance, Figure 6 compares analog MPC and iLQG on the above-discussed 2D TaA task with horizon H=50. Starting from the same position (Figure 6a), iLQG converges to a local minimum (Figure 6b), while analog MPC reaches the global optimum (Figure 6c). This reflects iLQG’s reliance on local search, which limits its ability to escape poor basins of attraction in this nonconvex optimization landscape.

> 我们在MuJoCo中实现了多种TaA任务，并针对三个基线评估了我们的模拟MPC规划器：采样、梯度下降和iLQG。初步结果表明，模拟MPC执行非局部优化的能力始终产生更低成本的轨迹。例如，图6比较了模拟MPC和iLQG在上述2D TaA任务（时间范围H=50）上的表现。从相同位置（图6a）开始，iLQG收敛到局部最小值（图6b），而模拟MPC达到全局最优（图6c）。这反映了iLQG对局部搜索的依赖，限制了其在此非凸优化景观中逃离不良吸引盆的能力。

On the value of analog computing for MPC. Our implementation is not optimized for efficiency and, more importantly, does not capture analog hardware runtimes. To illustrate the potential benefits of analog computing, we estimated projected end-to-end runtimes on a simple benchmark.

> 关于模拟计算对MPC的价值。我们的实现未针对效率进行优化，更重要的是，未捕捉模拟硬件运行时间。为了说明模拟计算的潜在好处，我们在一个简单基准上估计了预期的端到端运行时间。

We considered a 2D TaA task that tracks a single target without hazards (the Particle task in MuJoCo). To emphasize the impact of global optimization in nonconvex landscapes, we discretized each action a→i (accelerations along the x and y axes) to specify only the direction of a fixed-magnitude force along each axis. With horizon H=50 (the default for Particle), this yielded mixed MPC quadratic optimization with 300 variables (joint state-action dimensions across the horizon). Though simple, this control problem already exhibits a structure that renders global optimization challenging.

> 我们考虑了一个2D TaA任务，跟踪单个目标且无危险（MuJoCo中的Particle任务）。为了强调全局优化在非凸景观中的影响，我们将每个动作a→i（沿x和y轴的加速度）离散化，仅指定沿每个轴的固定大小力的方向。在时间范围H=50（Particle的默认值）下，这产生了具有300个变量的混合MPC二次优化（跨时间范围的联合状态-动作维度）。尽管简单，但该控制问题已经表现出使全局优化具有挑战性的结构。

We compared analog MPC with an all-digital baseline that executes the same pipeline (Algorithm 1) but delegates quadratic optimization (line 6 in Algorithm 1) to the state-of-the-art Gurobi digital solver instead of AOC. The remaining steps of the pipeline are comparatively lightweight, requiring only a few milliseconds in aggregate, so we focus our discussion on the optimization step.

> 我们将模拟MPC与全数字基线进行了比较，该基线执行相同的流水线（算法1），但将二次优化（算法1第6行）委托给最先进的Gurobi数字求解器而非AOC。流水线的其余步骤相对轻量，总共仅需几毫秒，因此我们将讨论集中在优化步骤上。

We evaluated more than 700 MPC optimization instances from MuJoCo rollouts. Gurobi optimization runtimes ranged from tens of milliseconds to more than 10 minutes per instance, with average and median runtimes of 4.46s and 0.71s, respectively. By contrast, the AOC digital twin produced high-quality solutions using 3,000 gradient updates from each of 10 random initializations (30,000 updates in total). Given the projected per-update time of ∼0.5ns, this corresponds to ∼15μs per instance, representing a many orders of magnitude speedup.

> 我们评估了来自MuJoCo滚动的700多个MPC优化实例。Gurobi优化运行时间从几十毫秒到每个实例超过10分钟不等，平均和中位运行时间分别为4.46秒和0.71秒。相比之下，AOC数字孪生使用10个随机初始化各3,000次梯度更新（总共30,000次更新）产生了高质量解。鉴于预计每次更新约0.5纳秒，这相当于每个实例约15微秒，代表了多个数量级的加速。

These results suggest that even for relatively simple nonconvex control tasks, analog MPC could enable rapid and accurate decision making in regimes where global digital optimization is prohibitively slow. This is consistent with findings from the AOC study, in which Gurobi often required hours to closely approximate the global optimum for large quadratic optimization problems (with up to tens of thousands of variables). By contrast, AOC hardware is projected to converge within milliseconds, even in regimes requiring millions of gradient updates.

> 这些结果表明，即使对于相对简单的非凸控制任务，模拟MPC也可以在全局数字优化过于缓慢的情况下实现快速准确的决策。这与AOC研究的发现一致，其中Gurobi通常需要数小时才能接近大型二次优化问题（多达数万个变量）的全局最优。相比之下，AOC硬件预计在毫秒内收敛，即使在需要数百万次梯度更新的情况下也是如此。

### Extensions to Robust Control and Multi-Agent Control
*扩展到鲁棒控制和多智能体控制*

Here, we discuss two important extensions to MPC: robust MPC and multi-agent MPC. We outline how our analog MPC framework could extend to these settings with modest hardware modifications, highlighting its adaptability and potential.

> 在这里，我们讨论MPC的两个重要扩展：鲁棒MPC和多智能体MPC。我们概述了我们的模拟MPC框架如何通过适度的硬件修改扩展到这些设置，突出其适应性和潜力。

MPC extensions.

> MPC扩展。

Robust (minimax) MPC. MPC relies on an explicit model of system dynamics. What if this model fails to faithfully capture the true dynamics? This can be due to the model being an approximation or to unpredictable external “disturbances,” for example, winds affecting a drone’s flight trajectory. Robust MPC (aka minimax MPC) extends standard MPC by optimizing control trajectories with respect to worst-case disturbances. The linearized dynamics are augmented as: s→t+1=Ats→t+Bta→t+Ct+Dtd→t, where d→t is a bounded disturbance.

> 鲁棒（极小极大）MPC。MPC依赖于系统动力学的显式模型。如果该模型未能忠实捕捉真实动力学怎么办？这可能是由于模型是近似值或不可预测的外部“干扰”，例如影响无人机飞行轨迹的风。鲁棒MPC（又称极小极大MPC）通过针对最坏情况干扰优化控制轨迹来扩展标准MPC。线性化动力学增广为：s→t+1=Ats→t+Bta→t+Ct+Dtd→t，其中d→t是有界干扰。

The control objective remains the same—minimize total cost over a horizon H—but under the worst-case disturbance sequence d→={d→t,…,d→t+H–1}, leading to the following minimax problem:

> 控制目标保持不变——在时间范围H内最小化总成本——但在最坏情况干扰序列d→={d→t,…,d→t+H–1}下，导致以下极小极大问题：

min a → , s → max d → ∑ i = t t + H − 1 [ ( s → i + 1 − s → i + 1 ref ) T Q ( s → i + 1 − s → i + 1 ref ) + a → i T R a → i ]

> min a → , s → max d → ∑ i = t t + H − 1 [ ( s → i + 1 − s → i + 1 ref ) T Q ( s → i + 1 − s → i + 1 ref ) + a → i T R a → i ]

subject to: ∀i∈{t,...,t+H–1}:s→i+1=Ais→i+Bia→i+Ci+Did→i,d→min≤d→i≤d→max.

> 约束条件：∀i∈{t,...,t+H–1}:s→i+1=Ais→i+Bia→i+Ci+Did→i,d→min≤d→i≤d→max。

This robust formulation greatly increases computational complexity, limiting its applicability.

> 这种鲁棒公式大大增加了计算复杂度，限制了其适用性。

Multi-agent MPC. Many control tasks involve multiple interacting agents, be these autonomous vehicles, robots, or distributed systems. In such settings, each agent’s optimal decision depends on the anticipated responses of others, motivating game-theoretic approaches.

> 多智能体MPC。许多控制任务涉及多个交互智能体，无论是自主车辆、机器人还是分布式系统。在此类设置中，每个智能体的最优决策取决于其他智能体的预期响应，推动了博弈论方法。

In this framework, an agent frames decision making as a dynamic, non-cooperative game with quadratic costs. At each time step, the agent seeks a joint plan of action for all agents for the upcoming H-long time horizon. The agent computes a (generalized) Nash equilibrium: a joint trajectory where no agent can improve its own outcome by unilaterally deviating. Formally, if a→i denotes the H-long control trajectory for agent i, and ci its quadratic cost, then an equilibrium a→*=(a→1*,…,a→n*) satisfies: a→i*∈argmina→ici(a→i,a→–i*)∀i∈{1,…,n}.

> 在此框架中，智能体将决策制定构建为具有二次成本的动态非合作博弈。在每个时间步骤，智能体为所有智能体寻求未来H长时间范围的联合行动计划。智能体计算（广义）纳什均衡：一个联合轨迹，其中没有智能体可以通过单方面偏离改善自己的结果。形式上，如果a→i表示智能体i的H长控制轨迹，ci是其二次成本，则均衡a→*=(a→1*,…,a→n*)满足：a→i*∈argmina→ici(a→i,a→–i*)∀i∈{1,…,n}。

Here, a→–i* denotes the control trajectories in a→* of all agents but i. As in our MPC formulation, optimization incorporates linear constraints on how the global system evolves. Once an equilibrium is computed, the agent executes only its own first action in a→*, then re-solves the game at the next step using the updated system state, mirroring the receding-horizon principle of standard MPC.

> 这里，a→–i*表示a→*中除i之外所有智能体的控制轨迹。如我们的MPC公式中一样，优化包含关于全局系统如何演化的线性约束。一旦计算出均衡，智能体仅执行a→*中自己的第一个动作，然后在下一步使用更新的系统状态重新求解博弈，模仿标准MPC的滚动时域原则。

The main challenge is computational: Finding equilibria becomes increasingly demanding as horizons grow longer, constraints become more tightly coupled, or the number of agents increases.

> 主要挑战在于计算：随着时域变长、约束耦合更紧密或智能体数量增加，寻找均衡点变得日益困难。

Analog computing to the rescue. The analog (enhanced) gradient descent framework described earlier enables fast, asynchronous quadratic optimization. We outline below how, with only modest modifications to existing analog hardware, the same principles can be extended to more complex tasks, including minimax quadratic optimization and equilibrium computation with quadratic costs. Such extensions are especially valuable in domains like robust or multi-agent control, where operating at analog hardware speed might make real-time implementation feasible for otherwise intractable problems.

> 模拟计算来救场。前面描述的模拟（增强）梯度下降框架能够实现快速、异步的二次优化。下面我们概述如何仅对现有模拟硬件做适度修改，就能将相同原理扩展到更复杂的任务，包括极小极大二次优化和具有二次代价的均衡计算。此类扩展在鲁棒控制或多智能体控制等领域尤其有价值，在这些领域，以模拟硬件速度运行可能使原本棘手的问题实现实时实施成为可能。

The core idea parallels that of the AOC quadratic optimization framework: Gradients of quadratic objectives reduce to matrix-vector products, which can be efficiently computed using analog optics. By combining these with analog electronics to perform nonlinear operations and enhanced update steps, the system can efficiently converge to desirable solutions.

> 核心思想与AOC二次优化框架类似：二次目标的梯度可简化为矩阵-向量乘积，可利用模拟光学高效计算。通过将这些与执行非线性操作和增强更新步骤的模拟电子设备相结合，系统能够高效收敛到理想的解。

Robust MPC via analog gradient descent-ascent. Minimax optimization problems can be addressed using gradient descent–ascent (GDA). In robust MPC, this means repeatedly updating the control and disturbance variables based on their respective gradients, but in opposite directions: The control follows the negative gradient to minimize the MPC cost, while the disturbance follows the positive gradient to capture the worst-case scenario. For quadratic objectives, this update rule maps naturally onto analog hardware with optical computation supplying the gradients. Convergence can be further enhanced with techniques from minimax optimization literature, such as average-iterate tracking, two-timescale updates, and optimistic gradients, all of which can be implemented in analog circuitry.

> 通过模拟梯度下降-上升实现鲁棒MPC。极小极大优化问题可使用梯度下降-上升（GDA）来解决。在鲁棒MPC中，这意味着根据控制变量和扰动变量各自的梯度反复更新它们，但方向相反：控制遵循负梯度以最小化MPC代价，而扰动遵循正梯度以捕捉最坏情况。对于二次目标，该更新规则自然映射到模拟硬件上，由光学计算提供梯度。收敛性可通过极小极大优化文献中的技术进一步增强，例如平均迭代跟踪、双时间尺度更新和乐观梯度，所有这些都可以在模拟电路中实现。

Multi-agent control via coupled gradient dynamics. A natural way to compute a joint control trajectory for multiple agents is simultaneous gradient descent on agents’ costs. Since cost functions are quadratic, this again aligns well with analog computing, with gradients over all agent actions computed optically, and analog circuits updating each agent’s trajectory in parallel. As in minimax settings, convergence-enhancing methods, such as average-iterate tracking, many-timescale updates, and optimistic gradients, can also be realized in analog hardware.

> 通过耦合梯度动力学实现多智能体控制。为多个智能体计算联合控制轨迹的一种自然方法是对智能体的代价同时进行梯度下降。由于代价函数是二次的，这再次与模拟计算很好地契合，所有智能体动作的梯度通过光学计算，模拟电路并行更新每个智能体的轨迹。与极小极大设置一样，收敛增强方法，例如平均迭代跟踪、多时间尺度更新和乐观梯度，也可以在模拟硬件中实现。

### Research Directions
*研究方向*

Significant opportunities remain to advance both algorithms and hardware. Below, we outline directions spanning near-term applications, richer modeling approaches, and extensions to robust and multi-agent settings, each requiring algorithmic innovation, experimentation, and, in some cases, hardware and simulation-platform extensions.

> 在算法和硬件方面仍有重大机会。下面我们概述涵盖近期应用、更丰富的建模方法以及扩展到鲁棒和多智能体设置的方向，每个方向都需要算法创新、实验，以及在某些情况下需要硬件和仿真平台的扩展。

Toward real-world application of analog MPC. A natural next step is to evaluate analog MPC on more complex and realistic tasks, both within MuJoCo and in physical domains. One promising area is datacenter robotics, where autonomous systems must navigate dense, structured environments under strict latency and reliability requirements.

> 走向模拟MPC的实际应用。一个自然的下一步是在MuJoCo内和物理域中评估模拟MPC在更复杂和现实任务上的表现。一个有前景的领域是数据中心机器人，其中自主系统必须在严格的延迟和可靠性要求下在密集的结构化环境中导航。

From linear to learned world models. Our analog MPC relies on linearized dynamics, which lose accuracy when trajectories deviate substantially from nominal paths. More expressive analog-compatible models—for example, piecewise-affine or learned world models—could capture richer dynamics while retaining tractability. This connects to recent work on analog neural equilibrium models, suggesting opportunities for approaches that integrate analog learning and optimization.

> 从线性到学习的世界模型。我们的模拟MPC依赖于线性化动力学，当轨迹显著偏离标称路径时会失去准确性。更具表现力的模拟兼容模型——例如分段仿射或学习的世界模型——可以在保持可处理性的同时捕捉更丰富的动力学。这与最近关于模拟神经均衡模型的工作相关联，表明整合模拟学习和优化的方法存在机会。

Robust and multi-agent control at analog speeds. As discussed earlier, extending analog MPC to incorporate robustness against disturbances and to enable coordination across multiple agents is both conceptually and practically significant. This will necessitate the design of new analog algorithms, specialized hardware architectures, and improved simulation tools to evaluate feasibility and performance trade-offs.

> 以模拟速度实现鲁棒和多智能体控制。如前所述，将模拟MPC扩展以纳入对扰动的鲁棒性并实现多个智能体之间的协调，在概念和实践上都具有重要意义。这将需要设计新的模拟算法、专用硬件架构和改进的仿真工具来评估可行性和性能权衡。

### Conclusion
*结论*

Analog computing is re-emerging as a promising approach to meet the growing demands of modern workloads. We identified real-time control optimization as a domain where analog’s speed and energy efficiency could provide substantial advantages. Our framework for analog-based control, implemented and evaluated in simulation, together with the accompanying open-source platform, lays the groundwork for future research at the intersection of analog computation and control, with opportunities for both near-term impact and long-term innovation.

> 模拟计算正重新成为一种有前景的方法，以满足现代工作负载不断增长的需求。我们将实时控制优化确定为一个模拟的速度和能效可提供实质性优势的领域。我们在仿真中实现和评估的基于模拟的控制框架，以及伴随的开源平台，为模拟计算与控制交叉领域的未来研究奠定了基础，既有近期影响的机会，也有长期创新的空间。

### Acknowledgments
*致谢*

We thank Jan Maciejowski, Tom Erez, Taylor Howell, Yuval Tassa, and Iason Sarantopoulos for insightful discussions on control theory and MPC.

> 我们感谢Jan Maciejowski、Tom Erez、Taylor Howell、Yuval Tassa和Iason Sarantopoulos就控制理论和MPC进行的富有洞见的讨论。

---
*英文原文版权归 Communications of the ACM 及作者所有；中文译文由 AI 辅助生成，仅供学习参考。*