# AI Makes Mindful Progress on Thought-to-Text Output

## AI 读心术：思维转文本的审慎进展

**来源**：Communications of the ACM（News）　|　**发布**：2026-12-09 17:08（美东）　|　**北京时间**：2026-12-10 05:08　|　**作者**：Karen Emslie

[原文链接](https://cacm.acm.org/news/ai-makes-mindful-progress-on-thought-to-text-output/)　·　生成于 2026-12-10 22:54

![思维导图](mindmap.png)

---

## 一、摘要

> 大语言模型推动思维转文本技术，隐私安全引关注。

思维转文本技术正从科幻走向现实，大语言模型（LLM）的进步使研究人员能够通过非侵入式方法解码大脑活动并转化为文字。日本NTT的Horikawa开发了Mind Captioning方法，利用fMRI记录大脑活动，通过两阶段过程生成文本：先训练解码器将大脑活动映射到语义特征，再用掩码语言模型优化句子。该方法在日语母语者中测试，但能输出英语描述，展示了跨语言的语义解码能力。美国德克萨斯大学奥斯汀分校的Mishra团队则提出Thought2Text，结合指令微调的LLM与EEG信号生成文本，并推出隐私保护框架SENSE和减少语义漂移的SYNAPSE。此外，中国大连理工大学提出BCSR任务和SparkRetriever模型，Meta发布Brain2Qwerty v2，Anthropic推出自然语言自编码器。这些技术目前仍处于原理验证阶段，依赖大型设备和大量数据，但专家呼吁在开发早期就建立知情同意、隐私和用户控制等保障措施，以平衡临床应用的潜力与隐私风险。

## 二、核心要点

1. Horikawa的Mind Captioning利用fMRI和LLM，通过两阶段过程将大脑活动解码为文本，输出并非逐字转录而是语义解释。
2. Mishra的Thought2Text结合EEG信号与指令微调LLM，将脑电嵌入映射到文本空间，并推出隐私保护框架SENSE和减少语义漂移的SYNAPSE。
3. 中国大连理工大学提出BCSR任务和SparkRetriever模型，用于从碎片化EEG信号中解码意图；Meta发布Brain2Qwerty v2实时句子解码管道；Anthropic推出自然语言自编码器解释Claude的数值过程。
4. 当前技术依赖主动合作、大量数据收集和受控实验条件，尚不具备隐蔽读心能力，但专家呼吁在开发早期嵌入知情同意、隐私和用户控制等保护措施。
5. 潜在应用集中在临床领域，如帮助非语言患者沟通、诊断阿尔茨海默病或癫痫，以及支持临床心理学和神经科学研究。

## 三、关键词对照

| English | 中文 |
| --- | --- |
| large language models (LLMs) | 大语言模型 |
| functional magnetic resonance imaging (fMRI) | 功能性磁共振成像 |
| electroencephalogram (EEG) | 脑电图 |
| Mind Captioning | 思维字幕 |
| Thought2Text | 思维转文本 |
| agentic AI | 代理式人工智能 |
| masked language model | 掩码语言模型 |
| embeddings | 嵌入 |
| in-context learning | 上下文学习 |
| semantic drift | 语义漂移 |

## 四、中英对照全文

Mind-reading AI has traditionally been rooted in the realms of science fiction, yet technologies that can capture thoughts and convert them to text are increasingly a reality. Advances in large language models (LLMs) are helping researchers to decode human brain activity via non-invasive methods and transform it into words and sentences. Sending an email by thought alone remains fantastical for now, but as developments heat up, experts are calling for new safety and privacy guardrails to be put in place.

> 读心AI传统上植根于科幻领域，但能够捕捉思维并将其转化为文本的技术正日益成为现实。大语言模型（LLM）的进步正在帮助研究人员通过非侵入性方法解码人脑活动，并将其转化为文字和句子。仅凭思维发送电子邮件目前仍是幻想，但随着相关研究升温，专家们呼吁建立新的安全和隐私护栏。

### Decoding the Amazing Brain
*解码神奇大脑*

Tomoyasu Horikawa, a researcher at the NTT Communication Science Laboratories in Kyoto, Japan, is fascinated by how the human brain construes meaning from subjective experience using multifaceted neural and semantic processes. His Mind Captioning thought-to-text method combines an understanding of such phenomena with computational methods; it generates text by decoding the rich semantic representations a brain produces when a person looks at an image or object.

> 日本京都NTT通信科学实验室的研究员堀川友康（Tomoyasu Horikawa）对人类大脑如何利用多方面的神经和语义过程从主观经验中建构意义深感着迷。他的“思维字幕”（Mind Captioning）思维到文本方法将对此类现象的理解与计算方法相结合；它通过解码人观看图像或物体时大脑产生的丰富语义表征来生成文本。

Mind Captioning uses a two-stage process. First, a person’s brain activity is measured using functional magnetic resonance imaging, or fMRI, while they watch multiple short videos. A decoder is then trained by mapping captured brain activity onto crowdsourced textual descriptions of the videos’ content; the activity is pre-processed by an LLM to interpret meaning by extracting semantic features, such as high-dimensional internal representations.

> “思维字幕”采用两阶段过程。首先，当一个人观看多个短视频时，使用功能磁共振成像（fMRI）测量其大脑活动。然后，通过将捕获的大脑活动映射到视频内容的众包文本描述上来训练解码器；这些活动由LLM进行预处理，通过提取语义特征（如高维内部表征）来解释含义。

Said Horikawa, “Once trained, the decoder can estimate the semantic features represented in new brain activity, including activity recorded while the participant watches a previously unseen video or recalls one through mental imagery.”

> 堀川表示：“一旦训练完成，解码器就能估计新大脑活动中表征的语义特征，包括参与者在观看先前未见过的视频或通过心理意象回忆视频时记录的活动。”

In the second stage, decoded features are transformed into text. Said Horikawa, “Testing every possible sequence of words would be impossible. Instead, we begin from an uninformative sentence and gradually optimize it.”

> 在第二阶段，解码后的特征被转换为文本。堀川说：“测试所有可能的单词序列是不可能的。相反，我们从一个无信息的句子开始，逐步优化它。”

Under this approach, a masked language model hides and replaces words, suggests plausible substitutes, and keeps candidates whose semantic features best match those decoded from brain activity: it is a cycle of mask, unmask, compare, and select. As Horikawa explained, “The result is therefore not a verbatim transcript of a person’s thoughts, but a linguistic interpretation of semantic information decoded from their brain activity.”

> 在这种方法下，掩码语言模型隐藏并替换单词，提出合理的替代词，并保留语义特征与从大脑活动解码出的特征最匹配的候选词：这是一个掩码、去掩码、比较和选择的循环。正如堀川所解释的：“因此，结果不是一个人思想的逐字记录，而是对其大脑活动中解码出的语义信息的语言解释。”

Whatever language a person speaks, their brain responds to visual stimuli by generating multi-layered representations that are akin to a universal language. Horikawa has been working with native Japanese speakers; as English captions were used to train the decoder, the system generated English descriptions. Results could be output in any language, Horikawa said. “We were decoding visual and semantic information that was not inherently tied to a particular language and then translating it into English.”

> 无论一个人说什么语言，其大脑对视觉刺激的反应都会产生多层表征，类似于一种通用语言。堀川一直在与日语母语者合作；由于使用英语字幕训练解码器，系统生成了英语描述。堀川说，结果可以输出为任何语言。“我们解码的是本质上不绑定特定语言的视觉和语义信息，然后将其翻译成英语。”

Horikawa stressed that Mind Captioning is not ready for everyday use; it is a “proof of principle” for clinical applications that relies on large fMRI scanners and extensive data collection. Yet the work points to a future where a person’s intention could be translated into representations that AI could convert into an action. “This interaction may feel more like direct thought-to-action, even if language and AI remain intermediate layers behind the scenes,” Horikawa said.

> 堀川强调，“思维字幕”尚未准备好日常使用；它是临床应用的“原理验证”，依赖于大型fMRI扫描仪和大量数据收集。然而，这项工作指向了一个未来：一个人的意图可以被翻译成表征，AI可以将其转换为行动。堀川说：“这种交互可能感觉更像直接的思维到行动，即使语言和AI仍然是幕后的中间层。”

Aware of concerns that technologies could covertly read people’s minds, Horikawa stressed that current systems are far from having such an ability. “They require active cooperation, extensive data collection from each participant, and highly controlled experimental conditions,” he said. However, Horikawa called for safeguards around informed consent, privacy, and user control to be put in place now, while the technologies are in their early stages. “These protections should be built into the development of the technology, rather than added only after practical applications become possible,” he said.

> 意识到人们对技术可能暗中读取思想的担忧，堀川强调当前系统远不具备这种能力。“它们需要主动合作、从每位参与者收集大量数据以及高度受控的实验条件，”他说。然而，堀川呼吁在技术尚处于早期阶段时就建立围绕知情同意、隐私和用户控制的保障措施。“这些保护措施应纳入技术开发过程，而不是等到实际应用成为可能后才添加，”他说。

Researchers and technology companies alike are innovating in the thought-to-text space. A team from Dalian University of Technology in China has proposed Brain Concept-to-Sentence Retrieval (BCSR), a novel task for decoding intent from fragmented EEG signals, and a “structure-aware retrieval model” called SparkRetriever that matches EEG concepts with natural language sentences. Meanwhile, Meta has released Brain2Qwerty v2, an end-to-end pipeline for real-time sentence decoding based on non-invasive brain recordings, and Anthropic has introduced Natural Language Autoencoders, an unsupervised method for transforming Claude’s numerical processes into natural language, enabling users to understand its ‘thoughts’.

> 研究机构和技术公司都在思维到文本领域进行创新。来自中国大连理工大学的一个团队提出了脑概念到句子检索（BCSR），这是一项从碎片化EEG信号中解码意图的新任务，以及一个名为SparkRetriever的“结构感知检索模型”，可将EEG概念与自然语言句子匹配。与此同时，Meta发布了Brain2Qwerty v2，这是一个基于非侵入性脑记录的实时句子解码端到端流程，Anthropic推出了自然语言自编码器，这是一种无监督方法，可将Claude的数值过程转换为自然语言，使用户能够理解其“想法”。

### Real-World Applications and Future Dilemmas
*现实应用与未来困境*

Translating brain signals into other kinds of output is not a new challenge, but advances in LLMs have “opened up a lot of new avenues,” said Abhijit Mishra, an expert in conversational AI and NLP at the University of Texas at Austin. With colleagues, Mishra has introduced a method called Thought2Text that combines instruction-tuned LLMs with decoded EEG (electroencephalogram) signals for text generation.

> 将大脑信号转化为其他类型的输出并不是新挑战，但LLM的进步“开辟了许多新途径”，德克萨斯大学奥斯汀分校的对话AI和NLP专家阿比吉特·米什拉（Abhijit Mishra）说。米什拉与同事提出了一种名为Thought2Text的方法，将指令调优的LLM与解码的EEG（脑电图）信号相结合进行文本生成。

Like Horikawa, Mishra’s research focuses on generating text from visual stimuli that is “language agnostic.” When a person looks at an image or object, EEG (electroencephalogram) data can be recorded as micro-voltage, electrical signals. Mishra and his colleagues translated these into a form an LLM can understand and process by mapping them onto embeddings, or vector representations. Said Mishra, “The meaning representation of the vector is something that a human cannot decode. It’s still heavily numeric in nature.”

> 与堀川一样，米什拉的研究重点是从视觉刺激生成“语言无关”的文本。当一个人观看图像或物体时，EEG（脑电图）数据可以记录为微电压电信号。米什拉及其同事通过将这些信号映射到嵌入（向量表征）上，将其转换为LLM能够理解和处理的形式。米什拉说：“向量的含义表征是人类无法解码的。它在本质上仍然主要是数值的。”

The team trained an EEG encoder for visual feature extraction, then primed and fine-tuned an LLM with image and EEG embeddings to enable the generation of descriptions. “We projected the embeddings extracted from the brain signals to the same space as text,” Mishra said. “For an LLM, it’s nothing new. It has learned to process text embeddings.”

> 该团队训练了一个EEG编码器用于视觉特征提取，然后用图像和EEG嵌入对LLM进行预训练和微调，以生成描述。“我们将从大脑信号中提取的嵌入投影到与文本相同的空间，”米什拉说。“对于LLM来说，这并不新鲜。它已经学会了处理文本嵌入。”

Evolving agentic AI capabilities and in-context learning are noted advances for Mishra’s work. He said he is keen to “democratize” the field and build simpler systems where retrieved examples of existing EEG signals with text descriptions can be used as in-context learning. With his UT Austin colleagues, he has recently introduced SENSE (Semantic Neural Sparse Extraction), a privacy-preserving framework for translating EEG data into text without the need for LLM fine-tuning, and SYNAPSE (Symbolic Neural Alignment for Precise Semantic Extraction), a framework for reducing semantic drift and biological “noise” in EEG recordings.

> 不断发展的代理AI能力和上下文学习是米什拉工作中值得注意的进展。他说他热衷于“民主化”该领域，并构建更简单的系统，其中检索到的现有EEG信号及文本描述示例可用作上下文学习。最近，他与UT奥斯汀的同事推出了SENSE（语义神经稀疏提取），这是一个隐私保护框架，无需LLM微调即可将EEG数据转换为文本；以及SYNAPSE（精确语义提取的符号神经对齐），这是一个减少EEG记录中语义漂移和生物“噪声”的框架。

For now, Mishra and Horikawa envisage real-world applications of their work in the clinical domain such as helping non-verbal people to communicate; diagnosing conditions such as Alzheimer’s or epilepsy; and supporting clinical psychology and neuroscience. Mishra said he is aware that some people may find developments in the field “a little discomforting,” and emphasized the importance of privacy and ethics going forwards. “Even though we’re talking about translating brain signals into text to help solve clinical problems, it comes with responsible usage because we’re talking about personal data,” he said.

> 目前，米什拉和堀川设想他们的工作在临床领域的现实应用，例如帮助非语言人群沟通；诊断阿尔茨海默病或癫痫等疾病；以及支持临床心理学和神经科学。米什拉表示，他意识到有些人可能会觉得该领域的进展“有点令人不安”，并强调未来隐私和伦理的重要性。“尽管我们谈论的是将大脑信号转换为文本以帮助解决临床问题，但它伴随着负责任的使用，因为我们谈论的是个人数据，”他说。

Finding a balance between AI-enabled thought-capturing technologies and how they will be applied is a thought in process.

> 在AI赋能的思维捕捉技术及其应用方式之间找到平衡是一个正在思考中的问题。

Karen Emslie is a location-independent freelance journalist and essayist.

> 凯伦·埃姆斯利（Karen Emslie）是一位不受地点限制的自由记者和散文作家。

---
*英文原文版权归 Communications of the ACM 及作者所有；中文译文由 AI 辅助生成，仅供学习参考。*