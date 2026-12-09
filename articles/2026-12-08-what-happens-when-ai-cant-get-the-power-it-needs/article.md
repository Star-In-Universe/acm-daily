# What Happens When AI Can’t Get The Power It Needs?

## AI算力扩张遭遇电力瓶颈

**来源**：Communications of the ACM（Blog@CACM）　|　**发布**：2026-12-08 15:32（美东）　|　**北京时间**：2026-12-09 03:32　|　**作者**：Denis Alkhazov

[原文链接](https://cacm.acm.org/blogcacm/what-happens-when-ai-cant-get-the-power-it-needs/)　·　生成于 2026-12-09 20:05

![思维导图](mindmap.png)

---

## 一、摘要

> 新建数据中心电力基础设施滞后，AI发展面临240GW电力缺口。

随着AI数据中心规模快速扩张，电力供应成为关键瓶颈。新建电网基础设施需5至15年，而模块化数据中心不到一年即可交付，输电环节成为最薄弱链条。Gartner预测2026年数据中心耗电565TWh，其中31%用于AI优化服务器，对应20GW持续IT负载。按AI算力每年翻倍、2030年后年增45%的保守假设，到2036年AI需约410GW电力；而全球新增电力中数据中心最多占10%，仅能提供约170GW，缺口达240GW，相当于日本、德国、英国和法国用电总和。变压器交付需128至144周，价格自2019年上涨77%，全球超2500GW项目排队并网。AI将高价争夺现有电力，比特币矿场已转向AI负载。PJM容量价格从每兆瓦日28.92美元涨至269.92美元，居民电费上升。文章认为应优先利用现有供电站点，升级现有线路可释放1200至1600GW并网容量。

## 二、核心要点

1. 新建电网基础设施需5至15年，高压线路超7年，而模块化数据中心不到一年可交付，输电成为AI扩张最薄弱环节。
2. Gartner预测2026年数据中心耗电565TWh，AI优化服务器占31%，对应20GW持续IT负载，含冷却等总负载达24至26GW。
3. 按算力每年翻倍、2030年后年增45%的保守模型，2036年AI需约410GW电力；全球新增电力中数据中心最多占10%，仅约170GW，缺口240GW。
4. 大型变压器交付需128至144周，价格自2019年涨77%；某燃气轮机厂商积压122GW订单但年产能仅20GW；全球超2500GW项目排队并网。
5. AI每兆瓦时净利300至700美元，远超铝冶炼的35至60美元，将高价争夺现有电力；PJM容量价格从28.92美元涨至269.92美元每兆瓦日。
6. 升级现有输电线路并配合监管改革可释放1200至1600GW并网容量，优先利用现有供电站点比新建线路更可行。

## 三、关键词对照

| English | 中文 |
| --- | --- |
| neocloud | 新型云服务商 |
| grid interconnection | 电网互联 |
| transformer | 变压器 |
| substation | 变电站 |
| brownfield | 棕地（已开发场地） |
| IT load | IT负载 |
| inference stack | 推理栈 |
| capacity auction | 容量拍卖 |
| PJM | PJM电力市场 |
| utility-scale solar | 公用事业级太阳能 |

## 四、中英对照全文

When a neocloud or AI lab makes an agreement for a datacenter, they expect it to have usable AI capacity within six to twelve months. Yet there are quite a few impediments to such a plan. Planning new grid infrastructure can take around five to 15 years. Setting up a new high voltage line can take more than seven years. The acquisition of permits could end in a refusal at the very last moment. On the other hand, the capacity of modular datacenters can be delivered in under a year, and the completion of utility-scale solar plants, bringing renewables to the datacenter, range from one to five years. That is why the transmission of electricity to datacenters is the weakest link in the entire chain. It is also something developers cannot overcome on their own.

> 当一家新云（neocloud）或AI实验室达成数据中心协议时，他们期望在六到十二个月内获得可用的AI容量。然而，这样的计划面临不少障碍。规划新的电网基础设施可能需要大约五到十五年。架设一条新的高压线路可能需要七年以上。许可的获取可能在最后一刻被拒绝。另一方面，模块化数据中心的容量可以在一年内交付，而公用事业规模的太阳能电站（将可再生能源引入数据中心）的完工时间则在一到五年之间。这就是为什么向数据中心输电是整个链条中最薄弱的环节。这也是开发商无法独自克服的问题。

It is important to probe this further, as there is a misconception in the industry that an electricity shortage is the culprit of delayed outcomes. The real hurdle lies in building the interconnections, transformers, and substation capacity that can deliver electricity to a specific site at the specified date.

> 进一步探究这一点很重要，因为业内存在一种误解，认为电力短缺是结果延迟的罪魁祸首。真正的障碍在于建设互联线路、变压器和变电站容量，以便在指定日期将电力输送到特定站点。

As someone with boots on the ground in scouting and converting brownfield-powered assets into AI, I see electricity as a resource the industry will soon need to get in line for, and most are already in the queue whether they know it or not.

> 作为实地考察并将棕地供电资产转化为AI设施的人，我认为电力将成为业界很快需要排队获取的资源，而大多数人无论是否意识到，其实已经在队列中了。

### The Electricity Demand of Datacenters
*数据中心的电力需求*

Datacenter electricity consumption in 2026 is forecast to be 565 TWh, according to Gartner. Nearly a third (31%) of this goes to AI-optimized servers, translating to 20 GW of continuous IT load. Yet the servers are not the only consumers of electricity; they must be cooled, and other overhead consumption must also be factored in, which brings the total load to 24-to-26 GW.

> 根据Gartner的数据，2026年数据中心的电力消耗预计为565 TWh。其中近三分之一（31%）用于AI优化服务器，相当于20 GW的持续IT负载。然而，服务器并不是唯一的电力消耗者；它们需要冷却，其他开销消耗也必须计入，这使得总负载达到24至26 GW。

Let’s proceed with the conservative estimate of 20 GW to see how much power demand jumps (otherwise the math would show about 500 GW of AI by 2036). To predict electricity demand, one must look at the rate at which AI computing power is growing. According to Epoch AI’s estimate, it’s 2.5 times per year. That’s a drop from 3.4 times during its peak, but this can be explained by constraints in manufacturing.

> 让我们采用20 GW的保守估计来看看电力需求会如何跃升（否则数学计算将显示到2036年AI需要约500 GW）。要预测电力需求，必须观察AI算力的增长速度。根据Epoch AI的估计，这一速度是每年2.5倍。这比峰值时期的3.4倍有所下降，但这可以用制造业的约束来解释。

This guides us to a simple hypothesis. Let’s assume that AI compute doubles every year until 2030, and then grows 45% a year until 2036 as the industry matures and slows down. Let’s also consider the fact that today’s electricity consumption per unit of AI compute also doesn’t stay constant for ten years, so by 2036, the same amount of electricity can perform roughly 10× as much computation (this is still at the lower end of the given statistic of 40% a year). Even by our conservative estimates, AI could still need around 410 GW of constant power per year.

> 这引导我们得出一个简单的假设。假设AI算力在2030年前每年翻一番，然后随着行业成熟和放缓，到2036年每年增长45%。我们还要考虑一个事实：今天每单位AI算力的电力消耗也不会十年保持不变，因此到2036年，同样的电量可以执行大约10倍的计算（这仍低于每年40%的给定统计数据的下限）。即使按照我们的保守估计，AI每年仍可能需要约410 GW的恒定功率。

This is supported by published roadmaps like that of OpenAI, which expected computing power needs to go from 230 MW in 2024 to 2.4 GW at the end of 2025, leading to the company contracting its first Stargate sites, and working toward 250 GW by 2033. Demand for AI datacenters in the U.S. is also projected to increase from 4 GW in 2024 to 123 GW by 2035, according to Deloitte.

> 已发布的路线图也支持这一点，例如OpenAI的路线图预计计算需求将从2024年的230 MW增长到2025年底的2.4 GW，导致该公司签约其首批Stargate站点，并朝着2033年250 GW的目标努力。根据德勤的数据，美国AI数据中心的需求预计也将从2024年的4 GW增加到2035年的123 GW。

### New Power Generation Won’t Cover the Demand
*新增发电量无法满足需求*

Even with newly added electricity generation capacity, it is a mistake to assume that it is readily available to datacenters. Global electricity demand is already huge (about 31,779 TWh in 2025) and is predicted to grow by 40% by 2035. That’s another 1.4 to 1.5 TW of power which goes not only to AI, but is needed for factories, air conditioning, electric vehicles, heat pumps, and growing demand in Asia.

> 即使新增了发电容量，认为数据中心可以随时使用这些电力也是一个错误。全球电力需求已经非常巨大（2025年约为31,779 TWh），预计到2035年将增长40%。这相当于另外1.4至1.5 TW的电力，不仅用于AI，还需要用于工厂、空调、电动汽车、热泵以及亚洲不断增长的需求。

Datacenters are expected to account for 10% of the increase in global electricity demand through 2030. If we treat that as the maximum share available to AI, then AI could get around 145 to 150 GW of new power by 2036. Add the estimated 20 GW AI uses today, and that totals to 170 GW. But in our electricity demand model above, we estimated AI could need around 410 GW by then, which creates a gap of 240 GW. Under less conservative assumptions, the gap could be closer to 300 GW. To put these numbers into perspective, that’s comparable to the combined electricity demand of Japan, Germany, the U.K., and France.

> 预计到2030年，数据中心将占全球电力需求增长的10%。如果我们将其视为AI可用的最大份额，那么到2036年AI可以获得约145至150 GW的新电力。加上今天AI使用的估计20 GW，总计为170 GW。但在我们上面的电力需求模型中，我们估计到那时AI可能需要约410 GW，这造成了240 GW的缺口。在不太保守的假设下，缺口可能接近300 GW。为了更直观地理解这些数字，这相当于日本、德国、英国和法国的电力需求总和。

### Building Datacenters Is No Longer The Main Problem
*建设数据中心不再是主要问题*

The industry has learned how to build high-powered AI datacenters relatively quickly. Traditional datacenter racks used around 5 to 10 kW of power, while AI racks today can use 120 to 150 kW, with future designs reaching 600 kW. With enough funding and the right permits, these facilities can now be built in about 18 to 24 months.

> 业界已经学会了如何相对快速地建设高功率AI数据中心。传统数据中心机架使用约5至10 kW的电力，而今天的AI机架可以使用120至150 kW，未来设计将达到600 kW。有了足够的资金和正确的许可，这些设施现在可以在大约18至24个月内建成。

Getting the power infrastructure ready simultaneously is proving to be a challenge. For example, large transformers can take around 128 to 144 weeks to arrive, and their prices have risen 77% since 2019. Demand for other power equipment is also far ahead of supply. A major gas turbine manufacturer has 122 GW of equipment backlog and slot reservations but can produce only about 20 GW per year currently. The grid itself is even more constrained with globally more than 2,500 GW of projects currently waiting for grid connections.

> 同时准备好电力基础设施被证明是一项挑战。例如，大型变压器可能需要大约128至144周才能到货，其价格自2019年以来上涨了77%。对其他电力设备的需求也远远超过供应。一家大型燃气轮机制造商有122 GW的设备积压和槽位预订，但目前每年只能生产约20 GW。电网本身受到更大限制，全球目前有超过2,500 GW的项目等待并网。

The problem is that much of the power infrastructure needed for 2030 had to be planned and ordered around 2025. That was before grid operators fully understood how quickly AI electricity demand would grow. The 3.6% IEA projection of global electricity demand through 2030 is already up from the average of 2.7% a year over the previous decade.

> 问题在于，2030年所需的大部分电力基础设施必须在2025年左右规划和订购。那时电网运营商还没有完全理解AI电力需求增长的速度。IEA对到2030年全球电力需求3.6%的预测已经高于过去十年年均2.7%的平均水平。

### Where the Missing 240 GW Will Come From
*缺失的240 GW将从何而来*

If new power cannot be added fast enough, AI will simply outbid for power that is already in use.

> 如果新电力无法足够快地增加，AI将简单地出价高于现有电力使用。

Take aluminum, for instance. One megawatt-hour of electricity used by an aluminum smelter produces about $190 to $240 in revenue and about $35 to $60 in net profit. Put that same megawatt-hour into a heavily used AI inference stack, and it accrues $1,700 to $2,400 in revenue and $300 to $700 in net profit. That doesn’t mean that smelters will suddenly lose their power tomorrow, though. AI infrastructure is far more expensive to build and industrial users often have long-term electricity contracts. But when those contracts expire or when plants are sold, the transition will fall into place.

> 以铝为例。铝冶炼厂使用一兆瓦时电力产生约190至240美元的收入和约35至60美元的净利润。将同一兆瓦时投入重度使用的AI推理堆栈，可获得1,700至2,400美元的收入和300至700美元的净利润。但这并不意味着冶炼厂明天就会突然失去电力。AI基础设施的建设成本要高得多，而且工业用户通常有长期电力合同。但当这些合同到期或工厂被出售时，转变就会自然发生。

Bitcoin mining is a great example. Between 2024 and 2026, several major bitcoin miners turned some of their best sites for grid connectivity over to AI workloads. And while Bitcoin mining did not disappear, there’s now a more lucrative option in datacenters with great power connections.

> 比特币挖矿就是一个很好的例子。在2024年至2026年间，几家大型比特币矿工将他们一些并网条件最好的站点转用于AI工作负载。虽然比特币挖矿并未消失，但拥有良好电力连接的数据中心现在提供了更有利可图的选择。

### The Bill Lands on Tariffs and Policy
*账单落在电价和政策上*

Datacenters accounted for only 7% of the entire growth in global electricity demand in 2025. But even that modest growth was enough to move prices in the regions where datacenters are concentrated. There’s also wider economic activity related to AI that could drive another 1% to 4% of global electricity demand by 2035.

> 2025年，数据中心仅占全球电力需求增长的7%。但即使这一温和的增长也足以推动数据中心集中地区的电价。与AI相关的更广泛经济活动还可能到2035年推动全球电力需求再增加1%至4%。

In PJM, the largest power market in the U.S., the price paid to keep enough electricity capacity available rose from $28.92 to $269.92 per MW-day in a single auction year. Across the thirteen states that PJM serves, the annual cost of securing this capacity rose from $2.2 billion in 2024-25 to over $16 billion in 2025-26.

> 在美国最大的电力市场PJM，在一个拍卖年度内，为保持足够电力容量可用而支付的价格从每兆瓦日28.92美元上涨至269.92美元。在PJM服务的十三个州，确保这一容量的年度成本从2024-25年的22亿美元上升至2025-26年的超过160亿美元。

Households pay more, and factories wait longer to get connected. More industries will move to places with spare power, and older coal and gas plants will stay open for longer. This may lead to governments limiting how much grid capacity datacenters can take. Policymakers might have to choose between competing uses for scarce electricity in the foreseeable future. Protecting industrial jobs and household energy costs may take priority over another large AI datacenter.

> 家庭支付更多，工厂等待更长时间才能接入。更多行业将迁往有闲置电力的地方，老旧的燃煤和燃气电厂将保持更长时间的运营。这可能导致政府限制数据中心可以占用的电网容量。在可预见的未来，政策制定者可能不得不在稀缺电力的竞争性用途之间做出选择。保护工业就业和家庭能源成本可能优先于另一个大型AI数据中心。

### It All Boils Down To Site Selection
*归根结底在于选址*

AI infrastructure has a timing problem. Utilities are asked to make power investments that may last thirty years, but the AI hardware they serve becomes outdated in five. That builds the case for utilizing existing powered sites. The difficult infrastructure is already there, be it an old thermal plant, refinery, or even an underused industrial site. What matters is the substation, permits, and the existing grid connection with spare power. The site’s place in the grid connection queue is worth much more than the land on which it is based.

> AI基础设施存在时间错配问题。公用事业公司被要求进行可能持续三十年的电力投资，但他们服务的AI硬件五年后就过时了。这为利用现有供电站点提供了理由。困难的基础设施已经存在，无论是旧火电厂、炼油厂，还是未充分利用的工业场地。重要的是变电站、许可和具有闲置电力的现有电网连接。站点在并网队列中的位置远比其土地价值更高。

IEA’s numbers show that upgrades to existing power lines—combined with regulatory changes—could unlock 1,200 to 1,600 GW of projects already waiting for grid access, without building entirely new transmission lines. It must be noted that while this is great news, that capacity is scattered across many locations, making it hard to find in national-level data. Uncovering such data requires direct site-by-site screening, but that hard work needs to be done regardless. In fact, it determines exactly where you sit in the queue for securing power.

> IEA的数据显示，对现有电力线路的升级——结合监管改革——可以释放1,200至1,600 GW已经等待并网的项目，而无需建设全新的输电线路。必须指出，尽管这是好消息，但这些容量分散在许多地点，难以在国家层面的数据中找到。发掘此类数据需要逐站点直接筛选，但无论多么困难，这项工作都必须完成。事实上，它决定了你在确保电力队列中的确切位置。

Denis Alkhazov is founder and managing partner of Teravolt, an AI infrastructure company developing next-generation datacenter projects from concept to commissioning, where he leads strategy, key partnerships, and capital allocation. He has over two decades of experience structuring and operating technology and asset-heavy businesses in complex jurisdictions, alongside ultra-high-net-worth individuals and industrial partners.

> Denis Alkhazov是Teravolt的创始人兼管理合伙人，该公司是一家AI基础设施公司，致力于开发从概念到调试的下一代数据中心项目，他负责领导战略、关键合作伙伴关系和资本配置。他在复杂司法管辖区构建和运营技术与资产密集型业务方面拥有超过二十年的经验，并与超高净值个人和工业合作伙伴合作。

---
*英文原文版权归 Communications of the ACM 及作者所有；中文译文由 AI 辅助生成，仅供学习参考。*