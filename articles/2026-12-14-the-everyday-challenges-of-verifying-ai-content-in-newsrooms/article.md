# The Everyday Challenges of Verifying AI Content in Newsrooms

## 新闻编辑室核查AI内容的日常挑战

**来源**：Communications of the ACM（Blog@CACM）　|　**发布**：2026-12-14 13:49（美东）　|　**北京时间**：2026-12-15 01:49　|　**作者**：Abdullah Hasan Safir, Viktor Kewenig, Alan F. Blackwell, Ramit Debnath, and Abigail Sellen

[原文链接](https://cacm.acm.org/blogcacm/the-everyday-challenges-of-verifying-ai-content-in-newsrooms/)　·　生成于 2026-12-16 03:54

![思维导图](mindmap.png)

---

## 一、摘要

> AI核查正成为新闻编辑室日益沉重的认知劳动。

生成式AI内容泛滥使新闻编辑室难以判断图像与视频是否真实。研究团队于2026年8月在BBC Verify伦敦办公室进行20小时观察，访谈15名资深从业者，考察其日常数字内容核查实践。核查通常包括时间、地点与AI生成判断三步，依赖反向图像搜索、卫星影像、开源情报等工具，但工具结果常不确定，需结合多源证据与集体判断。C2PA来源元数据常因下载、压缩、截图而丢失，且即使存在也难区分轻微修图与完全伪造。AI检测器可能误报，缺乏元数据也不等于被操纵，导致核查更耗时、更依赖经验。文章认为技术方案应明确信号的不确定性、保留跨平台来源信息、区分编辑阶段，并记录核查过程，同时呼吁事实核查者、科技公司与政策制定者加强协作。

## 二、核心要点

1. 研究团队在BBC Verify伦敦办公室观察20小时，访谈15名资深记者、编辑与制片人，聚焦其日常AI内容核查实践。
2. 核查流程通常包括确认时效、定位地点与判断AI生成三步，但工具结果常不确定，需结合多源证据与集体判断。
3. C2PA来源元数据在下载、压缩、截图或跨平台分享时经常丢失，且即使保留也难区分轻微修图与完全伪造。
4. AI检测器可能产生误报，缺乏来源元数据也不必然意味着被操纵，核查因此更耗时且高度依赖从业者经验。
5. BBC Verify对冲突地区与政治动荡内容优先核查，但全球南方许多新闻编辑室缺乏相应资源、工具与专业能力。
6. 文章建议技术设计应明确信号的不确定性、保留跨平台来源信息、区分内容生产阶段，并记录核查过程以支持复核与问责。

## 三、关键词对照

| English | 中文 |
| --- | --- |
| epistemic labor | 认知劳动 |
| provenance metadata | 来源元数据 |
| C2PA | 内容来源与真实性联盟 |
| OSINT | 开源情报 |
| reverse image search | 反向图像搜索 |
| user-generated content (UGC) | 用户生成内容 |
| false positive | 误报 |
| content credentials | 内容凭证 |

## 四、中英对照全文

An image from the recent ‘Cockroach protest’ in India circulated widely on social media. Several AI detectors flagged it as AI-generated or digitally altered, yet independent video footage showed the same woman, in the same clothes, at the same place. The image had been embellished, but the event it depicted was real.

> 最近印度“蟑螂抗议”活动的一张图片在社交媒体上广泛传播。多个AI检测器将其标记为AI生成或经过数字篡改，但独立的视频素材显示，同一名女子、同样的衣着、同样的地点。这张图片经过了修饰，但它所描绘的事件是真实的。

As AI-generated content becomes pervasive on the Internet, it has become increasingly difficult to tell whether an image or a video is an authentic representation of a real event. How do journalists and fact-checkers navigate this uncertainty in newsrooms, where such decisions are high-stakes?

> 随着AI生成内容在互联网上日益普遍，判断一张图片或一段视频是否真实反映某个事件已变得越来越困难。在新闻编辑室中，这类判断事关重大，记者和事实核查人员如何应对这种不确定性？

To find out, over two weeks in August 2026, we spent 20 hours at BBC Verify’s London office, observing practitioners at work and interviewing them, to closely understand their everyday practice of digital and AI content verification.

> 为了解这一点，2026年8月的两周时间里，我们在BBC Verify的伦敦办公室度过了20个小时，观察从业者的工作并对其进行访谈，以深入了解他们日常的数字内容和AI内容核查实践。

The study was part of Project Provenance at Microsoft, where we are researching human-centered and trustworthy design solutions for making provenance information about digital content accessible to ordinary users. Both Microsoft and the BBC are founders and active members of the Coalition for Content Provenance and Authenticity (C2PA), an initiative that develops technical standards for documenting where content comes from and how it has been altered within the digital ecosystem.

> 这项研究是Microsoft“Project Provenance”项目的一部分，我们在该项目中研究以人为本、值得信赖的设计方案，使普通用户能够获取数字内容的来源信息。Microsoft和BBC都是内容来源与真实性联盟（C2PA）的创始成员和活跃成员，该倡议致力于制定技术标准，记录内容在数字生态系统中的来源及其被修改的方式。

However, verifying digital content is messier and more complex as a real-world practice than technical solutions often assume. We were therefore interested in how journalists calibrate trust in fact-checking when available tools can provide unreliable results and professional judgments vary among colleagues. We were also interested to explore how the rise of generative AI is changing this practice.

> 然而，作为现实世界中的实践，核查数字内容比技术方案通常设想的更加混乱和复杂。因此，我们感兴趣的是：当现有工具可能给出不可靠的结果、同事之间的专业判断也存在差异时，记者如何校准对事实核查的信任。我们还希望探讨生成式AI的兴起正在如何改变这一实践。

In total, we talked to 15 practitioners at BBC Verify including senior journalists, editors, and news producers and observed some of them at their workstations in different shifts. All these experts have considerable experience in OSINT (open-source intelligence) investigation—an established journalistic practice of using publicly available information to verify facts and report on important events worldwide.

> 我们总共与BBC Verify的15名从业者进行了交谈，包括资深记者、编辑和新闻制作人，并在不同班次观察了其中一些人在工作台上的工作。这些专家在OSINT（开源情报）调查方面都有丰富经验——这是一种成熟的新闻实践，即利用公开可获取的信息核实事实，并报道全球重要事件。

### Content Verification as Everyday Practice
*内容核查作为日常实践*

Each day, practitioners encounter large volumes of images and videos circulating on platforms such as Telegram, Instagram, Facebook, and X. They select what to investigate based on its news value. Verification usually begins by checking whether the content is recent, using reverse image search tools such as Google Lens or TinEye. For videos, tools like InVID help extract keyframes for closer inspection.

> 每天，从业者都会遇到在Telegram、Instagram、Facebook和X等平台上大量流传的图片和视频。他们根据新闻价值选择要调查的内容。核查通常从检查内容是否为近期发布开始，使用Google Lens或TinEye等反向图片搜索工具。对于视频，InVID等工具可帮助提取关键帧以便进一步检查。

Next, practitioners try to establish where an event may have occurred by examining visual clues such as landmarks, street signs, shadows, and weather conditions, using tools like Google Earth, satellite imagery, and OpenStreetMap. Some investigations require specialized tools, such as MarineTraffic to track ships or ADS-B Exchange to trace aircraft movements.

> 接下来，从业者尝试通过检查地标、路牌、阴影和天气状况等视觉线索，使用Google Earth、卫星图像和OpenStreetMap等工具，确定事件可能发生的地点。有些调查需要专用工具，例如用MarineTraffic追踪船只，或用ADS-B Exchange追踪飞机动向。

These steps, however, are not entirely dependent on tools and rarely provide definitive answers. To establish whether an incident had really occurred, investigators piece together multiple sources of evidence. They may examine who shared the content on social media, consult independent sources or eyewitnesses where possible, and compare different views of buildings or roads to verify locations, not necessarily in a fixed order.

> 然而，这些步骤并不完全依赖工具，也很少能给出确定答案。为了确定某起事件是否真的发生，调查人员会拼合多种证据来源。他们可能会查看是谁在社交媒体上分享了该内容，尽可能咨询独立信源或目击者，并比较建筑物或道路的不同视角以核实地点，这些步骤不一定按固定顺序进行。

For practitioners, content verification, therefore, is less about eliminating uncertainty than managing it on an everyday basis through an array of tools, individual and collective judgment, experience, and contextual knowledge. At BBC Verify, this work is supported by shared documentation, daily tracking grids on Dropbox, and multiple internal platforms for managing digital assets and verification status. Each investigation is independently replicated by a second reviewer, followed by editorial sign-off. While audiences see the verified stories published online or broadcast on television, much of the content investigated never reaches publication because the evidence remains insufficient.

> 因此，对从业者而言，内容核查与其说是消除不确定性，不如说是通过一系列工具、个人与集体判断、经验和情境知识，在日常工作中管理不确定性。在BBC Verify，这项工作由共享文档、Dropbox上的每日追踪表格，以及多个用于管理数字资产和核查状态的内部平台提供支持。每项调查都由第二名审核者独立复现，随后由编辑签字确认。虽然受众看到的是在线发布或在电视上播出的已核实报道，但被调查的内容中有很大一部分因证据不足而从未发表。

### Increasing the Epistemic Labor of AI Detection and Further Verification Checks
*增加AI检测与进一步核查的认知劳动*

As AI tools become more accessible, checking whether an image or video is AI-generated has emerged as a third key step in digital content verification alongside the more established checks of time and location.

> 随着AI工具变得越来越易用，检查图片或视频是否为AI生成，已成为数字内容核查中继时间和地点这两项更成熟的检查之后的第三个关键步骤。

AI detection tools can help journalists identify potentially synthetic content, but their results are not definitive and must be considered alongside other evidence.

> AI检测工具可以帮助记者识别潜在的合成内容，但其结果并非定论，必须与其他证据一并考量。

While watermark-based tools can provide stronger evidence of AI generation when supported watermarks are present, their effectiveness depends on platform adoption and whether those signals survive subsequent editing. Provenance metadata, based on the C2PA standard, could ideally help here. Usually, content credentials attach a signed manifest to a file describing how it was created and edited, so that subsequent alterations can be detected. However, practitioners told us that they find this information missing in most cases, since this metadata is often stripped as content is downloaded, compressed, screenshotted, or shared across platforms, and many cameras and editing tools do not yet sign their outputs. Moreover, even where a manifest survives, it records that an edit has taken place but often not the type of edits. For example, ‘edited with generative AI’ may describe a minor adjustment to lighting as much as a fabricated scene.

> 当存在受支持的水印时，基于水印的工具可以提供更强的AI生成证据，但其有效性取决于平台的采用情况，以及这些信号能否在后续编辑中留存。基于C2PA标准的来源元数据在理想情况下可以在此发挥作用。通常，内容凭证会为文件附加一份签名清单，描述其创建和编辑方式，从而可以检测后续的改动。然而，从业者告诉我们，在大多数情况下他们发现这类信息缺失，因为内容在下载、压缩、截图或跨平台分享时，这些元数据往往被剥离，而且许多相机和编辑工具尚未对其输出进行签名。此外，即使清单得以保留，它也只记录发生了编辑，而往往不记录编辑的类型。例如，“经生成式AI编辑”既可能描述对光线的细微调整，也可能描述一个凭空捏造的场景。

The problem that AI introduces within verification practices is epistemic in nature: it adds layers of uncertainty around what counts as evidence, and in this respect, it diverges from the earlier challenges of confirming recency and location. AI detectors can produce false positives, while the absence of provenance metadata is not necessarily evidence of manipulation. Bad actors may frame a genuine image as false to mislead people, just as an AI-generated illustration can accompany a truthful claim, like the Indian protest image.

> AI在核查实践中引入的问题本质上是认识论层面的：它围绕什么算作证据增加了多层不确定性，在这一点上，它不同于此前确认时效性和地点的挑战。AI检测器可能产生误报，而来源元数据的缺失并不必然是篡改的证据。恶意行为者可能把一张真实图片说成是假的以误导人们，正如AI生成的插图也可能配上一个真实的说法，就像那张印度抗议图片一样。

AI checks therefore are becoming an increasingly laborious and time-consuming step of digital content verification. Unable to rely entirely on available tools, journalists often look for visual inconsistencies, such as distorted hands, unusual reflections, mismatched shadows, unnatural movements, or objects disappearing between video frames. Experience plays an important role. As one expert, who spent over a decade in verification practice, told us, ‘I generate quite a lot of content for myself because I want to be able to detect patterns in each of these tools and I’ve also checked so many images and so many videos, I think my eyes are as well trained as they can be’. Yet, as AI technologies continue improving, even such well-trained judgment may struggle to keep pace, as he acknowledged: ‘I am really anxious about the future that awaits our profession’.

> 因此，AI检查正成为数字内容核查中越来越费力、越来越耗时的步骤。由于无法完全依赖现有工具，记者常常寻找视觉上的不一致之处，例如扭曲的手、异常的反射、不匹配的阴影、不自然的动作，或视频帧之间消失的物体。经验起着重要作用。一位从事核查实践十余年的专家告诉我们：“我自己生成了相当多的内容，因为我想能够识别这些工具各自的模式，而且我检查过太多图片和视频，我觉得我的眼睛已经训练到极致了。”然而，随着AI技术不断进步，即便是如此训练有素的判断也可能难以跟上，正如他所承认的：“我对我们这一职业的未来真的感到焦虑。”

### A Global Concern and Anticipation for New Sociotechnical Preparations
*全球性关切与对新社会技术准备的期待*

Information integrity is a key to a healthy global democratic future. Among the content reaching BBC Verify, we found practitioners carefully prioritize those coming from conflict zones and sites of political unrest, such as Gaza, Ukraine, Sudan, and protests around the world. Verifying these images and videos is particularly difficult when journalists cannot access the locations or speak directly to witnesses in real time. Yet, as conflicts and political unrest continue worldwide, user-generated content (UGC) mediated through social media is becoming vital for documenting violence, and other events that might otherwise go unseen. Newsrooms worldwide have a crucial role in verifying this evidence and bringing it to public attention. However, many lack the resources, tools, and expertise to do so effectively, particularly in the Global South, where these challenges can be especially acute.

> 信息完整性是健康的全球民主未来的关键。在到达BBC Verify的内容中，我们发现从业者会审慎地优先处理来自冲突地区和政治动荡地点的内容，例如加沙、乌克兰、苏丹以及世界各地的抗议活动。当记者无法进入这些地点或无法实时直接与目击者交谈时，核查这些图片和视频尤其困难。然而，随着冲突和政治动荡在世界范围内持续，通过社交媒体传播的用户生成内容（UGC）对于记录暴力以及其他可能本不为人所见的事件正变得至关重要。全球各地的新闻编辑室在核实这些证据并引起公众关注方面发挥着关键作用。然而，许多编辑室缺乏有效开展这项工作的资源、工具和专业知识，尤其是在全球南方，这些挑战可能尤为严峻。

Technical approaches to AI-generated content, including labeling, watermarking, and provenance standards, are important safeguards. However, they cannot on their own address the broader challenges journalists face in determining what evidence to trust. We argue it is critically important to recognize the increasing epistemic labor of AI verification in newsrooms: the situated expertise of fact-checking practitioners to judge which signals matter, when they can be trusted, and how different forms of evidence fit together.

> 针对AI生成内容的技术手段，包括标注、水印和来源标准，是重要的保障措施。然而，它们本身无法解决记者在判断该信任哪些证据时面临的更广泛挑战。我们认为，认识到新闻编辑室中AI核查日益增加的认知劳动至关重要：即事实核查从业者判断哪些信号重要、何时可以信任它们，以及不同形式的证据如何相互契合的情境化专业能力。

The goal for technical design solutions in AI verification, therefore, should be to address the mismatch between what technologies can establish and what journalists want to know. For example, AI detection tools should make clear that they provide signals with some uncertainty that prompts further investigation, not definitive verdicts, while provenance information should remain accessible even when content is altered or reshared across social media platforms. At the same time, such systems should distinguish between different stages of content production, from capture and minor edits such as lighting adjustments or cropping to compositing and full AI generation. Binary labels, like ‘AI or not AI’, obscure these important differences.

> 因此，AI核查中技术设计方案的目标应当是弥合技术能够确立的内容与记者想要了解的内容之间的错配。例如，AI检测工具应明确表明它们提供的是带有一定不确定性的信号，以提示进一步调查，而非定论；同时，即使内容被修改或在社交媒体平台上被重新分享，来源信息也应保持可获取。与此同时，此类系统应区分内容生产的不同阶段，从拍摄和光线调整或裁剪等细微编辑，到合成和完全由AI生成。诸如“是AI或不是AI”这样的二元标签掩盖了这些重要差异。

We also see opportunities to design tools that document the checks performed, tools used, results, reviewer confidence, and unresolved questions throughout the AI verification process. Such records could support independent replication, editorial judgment, and accountability. While large newsrooms like BBC Verify may already have systems in place, these could be better integrated into everyday investigative workflows. Solutions should also expand beyond technologies. We found that practitioners regularly update internal guidelines, consult external specialists, and train themselves to recognize emerging AI techniques. For them, AI verification is an ongoing process of learning and adaptation. We therefore conclude by calling for closer collaboration between fact-checkers, technology companies, and policymakers to develop governance approaches that recognize these layers of epistemic labor, are mutually beneficial, and can be adapted to different contexts and scales.

> 我们还看到了设计工具的机会，用以记录整个AI核查过程中所执行的检查、使用的工具、结果、审核者的信心以及尚未解决的问题。此类记录可以支持独立复现、编辑判断和问责。虽然像BBC Verify这样的大型新闻编辑室可能已经建立了相关系统，但这些系统可以更好地融入日常调查工作流程。解决方案还应超越技术层面。我们发现，从业者会定期更新内部指南、咨询外部专家，并训练自己识别新兴的AI技术。对他们而言，AI核查是一个持续学习和适应的过程。因此，我们最后呼吁事实核查人员、科技公司和政策制定者之间加强协作，制定能够认识到这些认知劳动层次、互利共赢，并能适应不同情境和规模的治理方法。

Abdullah Hasan Safir is a Ph.D. candidate at the U.K.’s University of Cambridge.

> Abdullah Hasan Safir是英国剑桥大学的博士候选人。

Alan F. Blackwell is a professor at the U.K.’s University of Cambridge.

> Alan F. Blackwell是英国剑桥大学的教授。

Ramit Debnath is an associate professor at the U.K.’s University of Cambridge.

> Ramit Debnath是英国剑桥大学的副教授。

Viktor Kewenig is a researcher at Microsoft Research.

> Viktor Kewenig是Microsoft Research的研究员。

Abigail Sellen is a distinguished scientist at Microsoft Research Cambridge.

> Abigail Sellen是Microsoft Research Cambridge的杰出科学家。

---
*英文原文版权归 Communications of the ACM 及作者所有；中文译文由 AI 辅助生成，仅供学习参考。*