# ‘Optimization is Everywhere’

## 优化无处不在：涅斯捷罗夫谈AI

**来源**：Communications of the ACM（News）　|　**发布**：2026-12-15 12:45（美东）　|　**北京时间**：2026-12-16 00:45　|　**作者**：Allyn Jackson

[原文链接](https://cacm.acm.org/news/optimization-is-everywhere/)　·　生成于 2026-12-16 03:53

![思维导图](mindmap.png)

---

## 一、摘要

> 优化大师涅斯捷罗夫谈AI对数学与科学的冲击。

苏联时期成长起来的数学家尤里·涅斯捷罗夫在1984年博士论文中提出加速梯度法（NAG），证明其在仅用梯度信息的方法中理论最优，但直到2000年代初才因大幅加速神经网络训练而广为人知。他因此获得2024年国际数学联盟颁发的卡尔·弗里德里希·高斯奖。访谈中，涅斯捷罗夫认为AI对数学研究构成“灾难”而非革命：近期350多个重要数学问题被AI解决，传统研究范式与经费、奖项体系将难以为继。相比之下，实验科学正受益于AI，规划实验从数年缩短到数周。他指出神经网络至今没有凸模型，成功案例被发表而失败案例被隐藏，商业化又使成果成为商业秘密，导致科学运作失灵。他主张精确科学可预测未来，非精确科学只能解释过去，AI将推动历史、经济学等领域的数学化，而优化原理贯穿物理、经济乃至病毒传播，将取代以概念思辨为主的哲学。

## 二、核心要点

1. 涅斯捷罗夫1984年提出NAG方法，证明其在仅用梯度信息的方法中具有最优复杂度，但等待二十余年才被AI界采用。
2. 2024年国际数学联盟授予他卡尔·弗里德里希·高斯奖，表彰其对应用数学的贡献。
3. 他称AI已解决350多个重要数学开放问题，认为这是数学标准研究方式的终结，而非人类数学的终结。
4. 他指出神经网络至今没有凸模型，失败案例不被发表，商业化使成果成为秘密，科学运作因此失灵。
5. 他认为AI对实验科学有利，可将实验规划从数年缩短到数周，但对理论科学危险，数学首当其冲。
6. 他主张非精确科学（如经济学）缺乏统一模型，需借助AI提高数学化程度与预测能力，优化原理将取代哲学。

## 三、关键词对照

| English | 中文 |
| --- | --- |
| Nesterov Accelerated Gradient (NAG) | 涅斯捷罗夫加速梯度法 |
| gradient descent | 梯度下降 |
| convexity | 凸性 |
| convex model | 凸模型 |
| complexity theory | 复杂度理论 |
| exact sciences | 精确科学 |
| inexact sciences | 非精确科学 |
| Carl Friedrich Gauss Prize | 卡尔·弗里德里希·高斯奖 |
| optimization principles | 优化原理 |

## 四、中英对照全文

Yurii Nesterov began his studies in applied mathematics at Moscow State University in the early 1970s. At that time, restrictions imposed by the Soviet government severely limited contacts between Russian researchers and their counterparts abroad. Nevertheless, Moscow “was a very special place” for scientific research, Nesterov recalled. A magnet for many of the best brains in a nation of 250 million people, the city offered a wide variety of seminars on the latest advances. “You didn’t need to go to a conference or fly to another town,” said Nesterov. “You just took a bus.”

> Yurii Nesterov 于 20 世纪 70 年代初在莫斯科国立大学开始学习应用数学。当时，苏联政府施加的限制严重制约了俄罗斯研究人员与国外同行的交流。尽管如此，Nesterov 回忆说，莫斯科对于科学研究而言“是一个非常特殊的地方”。这座城市吸引着这个拥有 2.5 亿人口的国家的众多顶尖头脑，并提供了各种关于最新进展的研讨会。“你不需要去参加会议或飞到另一个城市，”Nesterov 说，“你只需坐一趟公交车。”

He began working with two researchers who would become major figures in the nascent field of optimization, Arkadi Nemirovski and Boris Polyak. “It was just the beginning of complexity theory, which opened many interesting questions that people hadn’t asked before,” Nesterov said.

> 他开始与两位后来成为新兴优化领域重要人物的研究人员合作：Arkadi Nemirovski 和 Boris Polyak。“那正是复杂性理论的开端，它提出了许多人们以前从未问过的有趣问题，”Nesterov 说。

One such question was whether the method of gradient descent could be improved. Developed more than a century earlier by Augustin-Louis Cauchy, gradient descent was the only known method with global complexity bounds for solving optimization problems. In his 1984 Ph.D. thesis, written under Polyak’s direction, Nesterov formulated what has come to be called the Nesterov Accelerated Gradient (NAG) method, which runs provably faster than gradient descent. Building on the complexity results of Nemirovski and David Yudin, Nesterov proved that, among methods that use only gradient information, his is the best possible.

> 其中一个问题是梯度下降法能否得到改进。梯度下降法由 Augustin-Louis Cauchy 在一个多世纪前提出，是当时唯一已知的、对求解优化问题具有全局复杂性界的方法。在 1984 年由 Polyak 指导完成的博士论文中，Nesterov 提出了后来被称为 Nesterov 加速梯度（NAG）的方法，其运行速度可证明快于梯度下降。基于 Nemirovski 和 David Yudin 的复杂性结果，Nesterov 证明了在仅使用梯度信息的方法中，他的方法是最优的。

Nesterov’s work initially had little impact because his method was not suited to the kinds of problems people were trying to solve in the 1980s and 1990s. So it remained something of a curiosity until the early 2000s, when researchers realized that NAG greatly sped up training of neural networks. Today, Nesterov’s name is a household word in artificial intelligence, where NAG and its variants are ubiquitous.

> Nesterov 的工作起初影响甚微，因为他的方法并不适合人们在 20 世纪 80 年代和 90 年代试图解决的那类问题。因此，它一直多少有些新奇，直到 21 世纪初，研究人员意识到 NAG 能大幅加速神经网络的训练。如今，Nesterov 的名字在人工智能领域家喻户晓，NAG 及其变体无处不在。

While NAG sat on the shelf awaiting application, Nesterov worked as a researcher at the Central Economic Mathematical Institute of the Russian Academy of Sciences and became a leader in optimization. On moving to Belgium in 1993, he found himself once again among economists when he joined the Center for Operations Research and Econometrics at the University of Louvain. He retired from that position in 2023. Currently he is a professor at the Chinese University of Hong Kong in Shenzhen and the Shenzhen Loop Area Institute.

> 在 NAG 被搁置等待应用期间，Nesterov 在俄罗斯科学院中央经济数学研究所担任研究员，并成为优化领域的领军人物。1993 年移居比利时后，他加入鲁汶大学的运筹学与计量经济学中心，再次置身于经济学家之中。他于 2023 年从该职位退休。目前，他是香港中文大学（深圳）和深圳河套学院的教授。

In addition to research inspired by practical applications, Nesterov’s oeuvre contains deep theoretical contributions to the mathematics of optimization, in which he has provided new frameworks for solutions and proved theorems about their power and limitations. Last summer, the International Mathematical Union awarded him the Carl Friedrich Gauss Prize, an international math award that honors contributions to applied mathematics.

> 除了受实际应用启发的研究之外，Nesterov 的著作还包含对优化数学的深刻理论贡献，他为此提供了新的求解框架，并证明了关于其能力与局限性的定理。去年夏天，国际数学联盟授予他 Carl Friedrich Gauss 奖，这是一项表彰对应用数学贡献的国际数学奖项。

Nesterov recently discussed some of his views on artificial intelligence. What follows is an edited transcript of the conversation.

> Nesterov 最近谈到了他对人工智能的一些看法。以下是经过编辑的对话记录。

The optimization method you developed in your 1984 Ph.D. thesis is today crucial in training neural networks. What was your reaction when you found out about this use of your work? Were you surprised?

> 你在 1984 年博士论文中提出的优化方法如今在训练神经网络中至关重要。当你得知你的工作被这样使用时，你的反应是什么？你感到惊讶吗？

I cannot say that I was surprised, because what is the alternative? Just gradient descent, just primitive methods. It was clear that there should be something better. I was just lucky that this happened in my lifetime. I waited over twenty years [for my method to be used], and it could have been forty! Now there are variants of this method that also work well.

> 我不能说我感到惊讶，因为还有什么替代方案呢？只有梯度下降，只有原始方法。显然应该有更好的东西。我只是幸运，这发生在我有生之年。我等了二十多年[才等到我的方法被使用]，本来可能是四十年！现在这个方法有一些变体也效果很好。

Mathematics has been hit by an AI tsunami, with many AI proofs of theorems that mathematicians have been interested in. How do you see this development? Is this the end of human mathematics?

> 数学界正遭受人工智能海啸的冲击，出现了许多数学家感兴趣的定理的人工智能证明。你如何看待这一发展？这是人类数学的终结吗？

No, it is not the end of human mathematics. To me, this is the end of the standard style of research in mathematics.

> 不，这不是人类数学的终结。对我来说，这是数学标准研究风格的终结。

Recently, more than 350 mathematics problems were solved by artificial intelligence. They were important open problems, a source of inspiration and a way to educate the new generation of mathematicians. It looks like there will be no more topics for research grants, no more topics for receiving the Fields Medal! Many things just evaporated. This happened very suddenly. Nobody was ready for that.

> 最近，超过 350 个数学问题被人工智能解决。它们是重要的开放问题，是灵感的来源，也是培养新一代数学家的途径。看起来，将不再有研究资助的课题，不再有获得 Fields 奖的课题了！许多东西就这样消失了。这发生得非常突然。没有人为此做好准备。

It seems the AI revolution is happening faster in mathematics than in exact sciences like physics and chemistry. Is that your impression, and if so why is that the case?

> 人工智能革命在数学领域似乎比在物理和化学等精确科学领域发生得更快。这是你的印象吗？如果是，为什么会这样？

I cannot say that there is an AI revolution in mathematics. What we have is a catastrophe.

> 我不能说数学领域发生了一场人工智能革命。我们所面对的是灾难。

In other sciences, this has not happened yet. Last week, I was at the WLF [World Laureates Forum] in Shanghai, where people from different domains exchanged their impressions about artificial intelligence. People from experimental sciences are very happy with AI. It helps them in planning experiments, so things that used to take them years, they can now do in weeks.

> 在其他科学领域，这还没有发生。上周，我在上海的 WLF[世界顶尖科学家论坛]上，来自不同领域的人们交流了对人工智能的印象。实验科学领域的人对人工智能非常满意。它帮助他们规划实验，所以过去需要数年的事情，现在几周就能完成。

Everything is changing very quickly, but at least at this moment, AI is very good for experimental sciences. It is dangerous for theoretical sciences, and mathematics is suffering first because it is the most theoretical science. Other theoretical fields, or theoretical parts of other fields, will also suffer but in less painful forms.

> 一切都在非常迅速地变化，但至少目前，人工智能对实验科学非常有利。它对理论科学是危险的，而数学首当其冲，因为它是最具理论性的科学。其他理论领域，或其他领域的理论部分，也会受到影响，但痛苦程度较轻。

You have said that the cost of the energy needed to train a human brain from age zero to twenty is measured in the thousands of dollars, not even in the tens of thousands. Yet training a neural network is far more expensive. Can you say something about where inefficiencies in this training might lie?

> 你曾说过，从零岁到二十岁训练人脑所需的能量成本以数千美元计，甚至不到数万美元。然而训练神经网络却昂贵得多。你能谈谈这种训练中的低效可能出在哪里吗？

The main problem is that, up to now, there are no convex variants of neural networks.

> 主要问题在于，到目前为止，神经网络还没有凸变体。

Nobody knows exactly why neural networks work and when they work. People try various things, but they publish only the successful stories. The stories of failures are not published. Therefore, we simply don’t know how many unsuccessful attempts of applying neural networks there are, and I suspect there are many of them. People repeat the same failures without knowing that they have been tried one-hundred times before.

> 没有人确切知道神经网络为什么有效以及何时有效。人们尝试各种东西，但只发表成功的故事。失败的故事不发表。因此，我们根本不知道有多少次应用神经网络的失败尝试，我怀疑有很多。人们在不知道之前已经尝试过一百次的情况下，重复同样的失败。

The situation is even worse. When people have success, they try to commercialize immediately, so their work becomes a commercial secret. This is really a problem. The science doesn’t work properly.

> 情况甚至更糟。当人们取得成功时，他们立即尝试商业化，因此他们的工作成为商业机密。这确实是个问题。科学无法正常运转。

You said there are no convex variants of neural networks. What does that mean?

> 你说神经网络没有凸变体。这是什么意思？

Convexity is a natural notion in modeling. If you have two possible actions, two possible solutions, then convexity means that all intermediate variants are also possible. It is not a yes-or-no question; it is not “to be or not to be.” With convexity, all compromise solutions are feasible. This is a comfortable situation for humans, and it is a comfortable situation for solution methods also. This is what convexity means; avoiding a discrete answer.

> 凸性是建模中的一个自然概念。如果你有两种可能的行动、两种可能的解决方案，那么凸性意味着所有中间变体也是可能的。这不是一个是或否的问题；不是“生存还是毁灭”。有了凸性，所有折中解决方案都是可行的。这对人类来说是一种舒适的状态，对求解方法来说也是一种舒适的状态。这就是凸性的含义：避免离散的答案。

From optimization theory, we know that only convex problems can be solved efficiently by numerical methods. For all other problems, it is a question of luck whether we can solve them or not. In many situations, people start with a non-convex model and only after some additional research manage to find the convex model. This is the endpoint of the modeling. After that we can apply numerical methods, think about the efficiency of the method, and so on. We can go forward. For neural networks, a convex model has not been found.

> 从优化理论中，我们知道只有凸问题才能用数值方法高效求解。对于所有其他问题，能否求解全凭运气。在许多情况下，人们从非凸模型开始，只有在进行一些额外研究后才设法找到凸模型。这是建模的终点。之后我们可以应用数值方法，考虑方法的效率等等。我们可以继续前进。对于神经网络，尚未找到凸模型。

In lectures you have spoken about how AI will lead to computational versions of the exact sciences, like physics and chemistry, and also computational versions of inexact sciences, like history and economics.

> 你在讲座中谈到人工智能将如何导致精确科学（如物理和化学）的计算版本，以及非精确科学（如历史学和经济学）的计算版本。

For the exact sciences, we can imagine what the computational versions would be. We need to develop the corresponding models. It is very surprising how few models we have in the inexact sciences—almost nothing, actually. Everything is defined by explanations in words. To use artificial intelligence, we need models, we need numbers, we need algorithms. Therefore, the level of mathematization of all these sciences should increase.

> 对于精确科学，我们可以想象计算版本会是什么样子。我们需要开发相应的模型。令人非常惊讶的是，我们在非精确科学中拥有的模型如此之少——实际上几乎没有。一切都由文字解释来定义。要使用人工智能，我们需要模型，需要数字，需要算法。因此，所有这些科学的数学化水平都应该提高。

In physics and chemistry, many models exist.

> 在物理和化学中，存在许多模型。

Yes. This is the reason we call them exact sciences. Exact sciences can predict the future; inexact sciences can only explain the past. We expect that, with the introduction of artificial intelligence, the predictive possibilities of the inexact sciences will be much higher. All of us would like to have economics be much more predictable than it is now.

> 是的。这就是我们称它们为精确科学的原因。精确科学可以预测未来；非精确科学只能解释过去。我们期望，随着人工智能的引入，非精确科学的预测能力将大大提高。我们所有人都希望经济学比现在更具可预测性。

But there are models in economics, like John Nash’s work in game theory.

> 但经济学中有模型，比如 John Nash 在博弈论中的工作。

Yes. The problem is that there are many models, and all of them give different results. All the economists are arguing about the future. It is still an inexact science. It is not like in physics, where you have the Newton model, Newton’s Laws. They are accepted by everybody. In economics we don’t have anything like this.

> 是的。问题在于模型很多，而且它们都给出不同的结果。所有经济学家都在争论未来。它仍然是一门非精确科学。这不像物理学，在那里你有 Newton 模型，即 Newton 定律。它们被所有人接受。在经济学中，我们没有这样的东西。

Actually, we shouldn’t call them Newton’s Laws or laws of physics. They are just the properties of the model that was proposed by Newton. I think nature knows nothing of our laws of nature. They are just properties of the models.

> 实际上，我们不应该称它们为 Newton 定律或物理定律。它们只是 Newton 提出的模型的属性。我认为大自然对我们的自然定律一无所知。它们只是模型的属性。

Philosophy is different from science in that it investigates the internal nature of things and of processes. It’s hard to imagine a computational version of philosophy, but you have proposed that it should be optimization. Can you explain what you mean by that?

> 哲学与科学的不同之处在于，它研究事物和过程的内部本质。很难想象哲学的计算版本，但你提出它应该是优化。你能解释一下你的意思吗？

I mean that optimization would replace philosophy. Philosophy would not work with artificial intelligence because AI understands only numbers, and philosophy works with ideas.

> 我的意思是优化将取代哲学。哲学无法与人工智能配合，因为人工智能只理解数字，而哲学处理的是观念。

All models are optimization models and use optimization methods. Behind our behavior, behind the nature of things, there are optimization principles. In economics, we say that people need to find optimal strategies. In physics, there are minimal energy and minimal distance principles, like the principle that light travels along the shortest distance. The propagation of viruses in society or on the Internet follow optimization principles, and so on. Optimization is everywhere.

> 所有模型都是优化模型，并使用优化方法。在我们的行为背后，在事物的本质背后，存在着优化原则。在经济学中，我们说人们需要找到最优策略。在物理学中，有最小能量和最小距离原则，比如光沿最短距离传播的原则。病毒在社会或互联网上的传播遵循优化原则，等等。优化无处不在。

Allyn Jackson is a journalist specializing in mathematics and science; she is based in Germany.

> Allyn Jackson 是一位专攻数学和科学的记者，常驻德国。

---
*英文原文版权归 Communications of the ACM 及作者所有；中文译文由 AI 辅助生成，仅供学习参考。*