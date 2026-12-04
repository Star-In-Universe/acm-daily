# Exposed Ollama Endpoints Rarely Get Patched in Place

## 暴露的Ollama端点鲜少原地修补

**来源**：Communications of the ACM（News）　|　**发布**：2026-12-03 17:22（美东）　|　**北京时间**：2026-12-04 05:22　|　**作者**：Thomas Joos

[原文链接](https://cacm.acm.org/news/exposed-ollama-endpoints-rarely-get-patched-in-place/)　·　生成于 2026-12-04 09:33

![思维导图](mindmap.png)

---

## 一、摘要

> 基于代理的认证有效，但“没人这么做”，一位研究者说。

南开大学团队在2025年2月至2026年2月间每日扫描全IPv4地址空间的11434端口，追踪暴露的Ollama服务。Ollama默认不启用认证，仅靠代理服务器提供保护，但实际部署中极少被正确配置。研究发现，在运行五个已知漏洞版本的地址中，仅0.43%至2.90%在一天内升级到修复版本，30%至65%的地址消失，同时每天有882至1796个新地址以易受攻击版本出现。暴露地址总数从约15万增长53.3%，超四分之一地址仅出现一天，云和托管网络占主导，阿里巴巴、Hetzner、腾讯和Contabo位列前茅。其他扫描机构（SentinelLABS、LeakIX、Cisco Talos）计数从约1100到17.5万不等，方法差异导致数量不同。研究结论认为，暴露Ollama的修复主要靠地址更替而非原地升级，上游安全默认值和提供商侧警报比逐主机修复更有效。

## 二、核心要点

1. 南开大学扫描发现，运行已知漏洞版本的Ollama地址中，仅0.43%-2.90%在一天内升级到修复版本，30%-65%的地址消失。
2. 2025年2月至2026年2月，暴露的Ollama地址数增长53.3%，超四分之一地址仅出现一天，日均775个加入、761个离开。
3. 按自治系统统计，阿里巴巴网络观测最多，其次为Hetzner、腾讯和Contabo，前十提供商占近半观测。
4. SentinelLABS与Censys合作统计17.5万台主机，家庭宽带占56%；LeakIX统计12,269个实例；Cisco Talos在Shodan中发现超1100台。
5. Ollama设计上不内置认证，依赖代理，但研究者指出“没人这么做”；升级版本也不添加认证。
6. 作者建议提供商提供安全默认模板和防火墙规则，并主动通知租户，而非依赖逐主机修复。

## 三、关键词对照

| English | 中文 |
| --- | --- |
| Ollama | Ollama（本地大语言模型运行工具） |
| REST API | REST API（表述性状态转移应用程序接口） |
| CVE | CVE（公共漏洞暴露编号） |
| IPv4 address space | IPv4地址空间 |
| autonomous system | 自治系统 |
| reverse DNS | 反向DNS |
| honeypot | 蜜罐 |
| CVSS | CVSS（通用漏洞评分系统） |
| loopback address | 回环地址 |
| Docker | Docker（容器化平台） |

## 四、中英对照全文

Researchers at Nankai University in Tianjin, China, scanned for exposed Ollama endpoints daily for a year and found they rarely get fixed at the same Internet address. Only 0.43-to-2.90% of the exposed addresses running a version with one of five known flaws reported a fixed version by day’s end. Other counts by SentinelLABS, LeakIX, and Cisco Talos range from about 1,100 to 175,000 exposed Ollama hosts, depending on method and time span.

> 中国天津南开大学的研究人员每天扫描暴露的 Ollama 端点，持续一年，发现它们很少在同一互联网地址上被修复。在运行带有五个已知漏洞之一的版本的暴露地址中，只有 0.43% 到 2.90% 在当天结束时报告了修复版本。SentinelLABS、LeakIX 和 Cisco Talos 的其他统计显示，根据方法和时间跨度的不同，暴露的 Ollama 主机数量大约在 1,100 到 175,000 之间。

The Nankai team probed port 11434 across the full IPv4 address space from February 14, 2025, to February 13, 2026. They presented their paper at the 2026 ACM Internet Measurement Conference (IMC), held October 12-16 in Karlsruhe, Germany.

> 南开团队从 2025 年 2 月 14 日到 2026 年 2 月 13 日探测了整个 IPv4 地址空间的 11434 端口。他们在 2026 年 10 月 12 日至 16 日于德国卡尔斯鲁厄举行的 2026 ACM 互联网测量会议（IMC）上展示了他们的论文。

Ollama is open source software that downloads large language models and runs them on a user’s own hardware. Other programs reach it through a REST API on port 11434. The model’s documentation states, “The local API at http://localhost:11434 does not require authentication.” API keys apply only to Ollama’s own cloud service. Anyone who reaches an exposed endpoint can therefore generate text on the host’s hardware and pull or delete models.

> Ollama 是一款开源软件，可下载大型语言模型并在用户自己的硬件上运行。其他程序通过端口 11434 上的 REST API 访问它。该模型的文档指出：“http://localhost:11434 上的本地 API 不需要身份验证。”API 密钥仅适用于 Ollama 自己的云服务。因此，任何访问到暴露端点的人都可以在主机的硬件上生成文本，并拉取或删除模型。

Ollama keeps authentication out of the software by design. Ollama co-founder Jeffrey Morgan explained the choice in a GitHub discussion about adding a login. “Given the different auth configurations, we try to keep Ollama focused on serving an http API that can be fronted by a number of proxy servers such as nginx, caddy and more,” he wrote. Valentin Lobstein, a security researcher at the scanning service LeakIX, answered that position in a February 2026 analysis. “The problem isn’t that proxy-based auth doesn’t work. It does. The problem is that nobody does it,” he wrote. Ollama did not respond to requests for comment before publication.

> Ollama 在设计上就将身份验证排除在软件之外。Ollama 联合创始人 Jeffrey Morgan 在 GitHub 上关于添加登录功能的讨论中解释了这一选择。“鉴于不同的身份验证配置，我们试图让 Ollama 专注于提供一个 HTTP API，该 API 可以由 nginx、caddy 等多个代理服务器作为前端，”他写道。扫描服务 LeakIX 的安全研究员 Valentin Lobstein 在 2026 年 2 月的一篇分析中回应了这一立场。“问题不在于基于代理的身份验证不起作用。它确实起作用。问题在于没有人这样做，”他写道。Ollama 在发布前未回应置评请求。

### Vulnerable Addresses Rarely Change Version
*易受攻击的地址很少更改版本*

The paper catalogs twenty-one Ollama CVEs, the public identifiers given to disclosed vulnerabilities, and the authors picked five of them, each with the version that fixed it. They left out flaws that affected less than 5% of observed versions, lacked a known fixed version, or were disclosed too late in the measurement year. Among the five are Probllama, a remote code execution flaw fixed in version 0.1.34, and CVE-2025-51471, which leaks authentication tokens to another domain and was fixed in 0.6.8.

> 该论文编录了 21 个 Ollama CVE（公开披露漏洞的公共标识符），作者从中选取了五个，每个都有修复它的版本。他们排除了影响不到 5% 的观测版本、缺乏已知修复版本或在测量年份太晚披露的漏洞。这五个中包括 Probllama（一个在 0.1.34 版本中修复的远程代码执行漏洞）和 CVE-2025-51471（将身份验证令牌泄露到另一个域，在 0.6.8 中修复）。

For each of the five, the team took the addresses that ran an older version at a starting date and checked what they reported on the last day of the study. Between 30% and 65% of them had disappeared, and only 0.43% to 2.90% had moved to a fixed version. Meanwhile, 882 to 1,796 new addresses showed up with versions that were already vulnerable. The share of vulnerable versions fell mainly because old addresses dropped out and newer ones arrived. “Exposed-Ollama remediation is driven mainly by population turnover,” the authors conclude.

> 对于这五个漏洞中的每一个，团队选取了在起始日期运行较旧版本的地址，并检查了它们在研究最后一天报告的内容。其中 30% 到 65% 已经消失，只有 0.43% 到 2.90% 迁移到了修复版本。与此同时，有 882 到 1,796 个新地址出现，其版本已经存在漏洞。易受攻击版本的比例下降主要是因为旧地址退出和新地址出现。“暴露的 Ollama 修复主要由群体更替驱动，”作者总结道。

The single most common version across the year was 0.1.33, a 2024 release that predates the Probllama fix. By October 2026, Ollama’s own releases had reached the 0.40 series.

> 全年最常见的单一版本是 0.1.33，这是 2024 年发布的版本，早于 Probllama 修复。到 2026 年 10 月，Ollama 自己的发布版本已达到 0.40 系列。

“We cannot trace individual physical hosts through network scanning, so we report data at IP granularity,” said first author Zuyao Xu. “If a physical host changes its IP address, it appears in our data as a separate sample.”

> “我们无法通过网络扫描追踪单个物理主机，因此我们以 IP 粒度报告数据，”第一作者 Zuyao Xu 说。“如果物理主机更改了其 IP 地址，它会在我们的数据中显示为单独的样本。”

### Most Addresses Appear Only Briefly
*大多数地址仅短暂出现*

More than a quarter of all addresses showed up on a single day. On average, 775 addresses joined the exposed set each day while 761 left it, and about one in 10 stayed visible for 90 days or more.

> 超过四分之一的地址仅在单日出现。平均每天有 775 个地址加入暴露集合，同时有 761 个离开，约十分之一的地址保持可见 90 天或更长时间。

According to Xu, reverse DNS records, which map an address back to a host name, place 27.3% of the one-day addresses with hyperscale cloud providers. “So temporary cloud deployments would be a plausible explanation, though I would not claim this is confirmed,” Xu said. The data cannot separate those deployments from dynamic addressing, in which an Internet provider reassigns a customer’s address, he noted.

> 据 Xu 称，反向 DNS 记录（将地址映射回主机名）将 27.3% 的单日地址归属于超大规模云提供商。“因此临时云部署是一个合理的解释，尽管我不会声称这已得到证实，”Xu 说。他指出，数据无法将这些部署与动态寻址区分开来，后者是互联网提供商重新分配客户的地址。

### How the Team Measured
*团队如何测量*

Each day, the team used XMap, an open-source scanner built to probe the entire Internet, to find addresses that returned a valid Ollama response. It then sent at most two HTTP requests to each address, one to /api/tags, which lists the installed models, and one to /api/version. The study sent no prompts and downloaded no model weights. Over 362 usable days, it recorded 152,137 distinct addresses, and the number reachable on a given day grew by 53.3%. The authors caution that a version below a fix does not show whether a flaw can be exploited under that endpoint’s runtime configuration.

> 每天，团队使用 XMap（一个为探测整个互联网而构建的开源扫描器）来查找返回有效 Ollama 响应的地址。然后，它向每个地址发送最多两个 HTTP 请求，一个发送到 /api/tags（列出已安装的模型），另一个发送到 /api/version。该研究没有发送提示，也没有下载模型权重。在 362 个可用天数中，它记录了 152,137 个不同地址，某一天可访问的数量增长了 53.3%。作者警告说，低于修复版本的版本并不能表明在该端点的运行时配置下漏洞是否可被利用。

### Cloud and Hosting Networks Dominate
*云和托管网络占主导*

Counting each address once for every day it was seen, China accounted for almost three in 10 observations, the U.S. for just over a fifth, and Germany for about 9%.

> 按每个地址每天被看到一次计算，中国占近十分之三的观测，美国占略高于五分之一，德国约占 9%。

The paper also sorts addresses by autonomous system, the block of Internet addresses a single network operator announces. The largest was Alibaba’s network in Hangzhou, followed by Hetzner, Tencent, and Contabo. The ten largest providers accounted for close to half of all observations. “Upstream-safe defaults and provider-side alerts are likely to be more effective than host-by-host remediation,” the authors say.

> 该论文还按自治系统（单个网络运营商宣布的互联网地址块）对地址进行分类。最大的是阿里巴巴在杭州的网络，其次是 Hetzner、腾讯和 Contabo。十大提供商占所有观测的近一半。“上游安全默认值和提供商侧警报可能比逐主机修复更有效，”作者说。

“Providers could identify publicly accessible Ollama APIs within their infrastructure using our methodology and notify affected tenants,” Xu said.

> “提供商可以使用我们的方法识别其基础设施内可公开访问的 Ollama API，并通知受影响的租户，”Xu 说。

Hetzner Online, a German hosting company, forwards reports about vulnerable servers and open ports from Germany’s Federal Office for Information Security (BSI), the country’s federal cybersecurity agency, to the customers concerned. “Ultimately, the customer is responsible,” said Christian Fitz of Hetzner Online’s support team, in statements translated from German. Hetzner blocks an address only when the server poses an active threat, such as an attack or spam, and the customer ignores a report, Fitz explained.

> 德国托管公司 Hetzner Online 将来自德国联邦信息安全办公室（BSI，该国联邦网络安全机构）关于易受攻击服务器和开放端口的报告转发给相关客户。“最终，客户负责，”Hetzner Online 支持团队的 Christian Fitz 在从德语翻译的声明中说。Fitz 解释说，Hetzner 仅在服务器构成主动威胁（如攻击或垃圾邮件）且客户无视报告时才封锁地址。

The Nankai team did not notify operators or providers. “This exposure risk was already publicly known and documented,” Xu said, pointing to a June 2024 report by Wiz Research on the Probllama flaw. Neither CERT-Bund, the BSI’s computer emergency response team, nor the Shadowserver Foundation, which sends free daily scan reports to network operators, responded to requests for comment.

> 南开团队没有通知运营商或提供商。“这种暴露风险已经公开已知并有记录，”Xu 说，并指出 Wiz Research 2024 年 6 月关于 Probllama 漏洞的报告。BSI 的计算机应急响应团队 CERT-Bund 和向网络运营商发送免费每日扫描报告的 Shadowserver 基金会均未回应置评请求。

### Other Scans Show a Similar Surface
*其他扫描显示类似的表面*

Working with Censys, a company that maps Internet-facing hosts, SentinelLABS researchers Gabriel Bernadett-Shapiro and Silas Cutler counted 175,000 Ollama hosts across 130 countries over 293 days of scanning. Their data give home connections more weight than the Nankai study does. By network type, fixed-line telecom networks, including consumer Internet providers, held 56% of hosts. “The residential nature of much of the infrastructure complicates traditional governance and requires new approaches that distinguish between managed cloud deployments and distributed edge infrastructure,” Bernadett-Shapiro and Cutler wrote in their report.

> SentinelLABS 的研究人员 Gabriel Bernadett-Shapiro 和 Silas Cutler 与绘制互联网面向主机的公司 Censys 合作，在 293 天的扫描中统计了 130 个国家的 175,000 个 Ollama 主机。他们的数据比南开研究更重视家庭连接。按网络类型划分，固定线路电信网络（包括消费者互联网提供商）拥有 56% 的主机。“大部分基础设施的住宅性质使传统治理复杂化，需要新的方法来区分托管云部署和分布式边缘基础设施，”Bernadett-Shapiro 和 Cutler 在报告中写道。

LeakIX counted 12,269 exposed Ollama instances in February 2026, including 1,004 at Hetzner and roughly 1,000 running vulnerable versions.

> LeakIX 在 2026 年 2 月统计了 12,269 个暴露的 Ollama 实例，其中 1,004 个在 Hetzner，约 1,000 个运行易受攻击的版本。

Giannis Tziakouris and Elio Biasiotto of Cisco Talos, Cisco’s threat intelligence group, reported in September 2025 on a search of the Shodan database of Internet-connected devices. They found more than 1,100 exposed Ollama servers, about a fifth of them with models loaded that anyone could use. The counts differ in part by method. Talos queried the Shodan index, LeakIX ran its own scans, and SentinelLABS added up hosts seen over 293 days.

> Cisco 威胁情报团队 Cisco Talos 的 Giannis Tziakouris 和 Elio Biasiotto 在 2025 年 9 月报告了对 Shodan 互联网连接设备数据库的搜索。他们发现了 1,100 多个暴露的 Ollama 服务器，其中约五分之一加载了任何人都可以使用的模型。计数差异部分源于方法。Talos 查询了 Shodan 索引，LeakIX 运行了自己的扫描，SentinelLABS 汇总了 293 天内看到的主机。

The Nankai scan covers only IPv4 addresses on port 11434, so the counts are not directly comparable. In a September 2025 snapshot, Censys found more than a quarter of Ollama instances on other ports.

> 南开扫描仅覆盖端口 11434 上的 IPv4 地址，因此计数不能直接比较。在 2025 年 9 月的快照中，Censys 发现超过四分之一的 Ollama 实例在其他端口上。

GreyNoise, which runs honeypots, decoy servers that record incoming attacks, logged 91,403 attack sessions against its Ollama decoys between October 2025 and January 2026. One campaign abused the model download function by pointing it at model registries the attackers controlled. GreyNoise said it was probably the work of security researchers or bug bounty hunters.

> 运行蜜罐（记录传入攻击的诱饵服务器）的 GreyNoise 在 2025 年 10 月至 2026 年 1 月期间记录了针对其 Ollama 诱饵的 91,403 次攻击会话。其中一次活动滥用了模型下载功能，将其指向攻击者控制的模型注册表。GreyNoise 表示这可能是安全研究人员或漏洞赏金猎人的工作。

### Upgrades Don’t Add Authentication
*升级不添加身份验证*

In the versions the team examined, upgrading does not add authentication. “The Ollama versions we examined do not enforce authentication on the local API, which is designed for local use,” Xu said. “So newer releases alone would not remove unauthenticated exposure, and our data also suggest this.”

> 在团队检查的版本中，升级不会添加身份验证。“我们检查的 Ollama 版本没有在本地 API 上强制执行身份验证，该 API 是为本地使用而设计的，”Xu 说。“因此仅靠较新的版本不会消除未经验证的暴露，我们的数据也表明了这一点。”

Cyera Research rated CVE-2026-7482, a flaw it disclosed in May 2026 and calls Bleeding Llama, 9.1 on the 10-point CVSS severity scale. Three API calls without credentials let an attacker upload a manipulated model file, make Ollama read memory beyond it, and send the result to a server the attacker controls. Cyera put the number of Ollama servers exposed on the public Internet at about 300,000, more than any of the scans above.

> Cyera Research 将其在 2026 年 5 月披露的漏洞 CVE-2026-7482（称为 Bleeding Llama）评为 10 分制 CVSS 严重性量表上的 9.1 分。三次无需凭据的 API 调用让攻击者上传操纵的模型文件，使 Ollama 读取超出该文件的内存，并将结果发送到攻击者控制的服务器。Cyera 将公共互联网上暴露的 Ollama 服务器数量定为约 300,000 台，高于上述任何扫描。

Reachability depends on how Ollama is installed. The host installer binds the service to 127.0.0.1, the loopback address that only the machine itself can reach. The official Docker recipe, -p 11434:11434, publishes the port on 0.0.0.0, which means every network interface of the host. Tutorials tell users to set the environment variable OLLAMA_HOST to 0.0.0.0 for remote access. On Linux hosts protected by the ufw firewall, Docker’s documentation warns that traffic to published container ports is “routed before the firewall rules can be applied, effectively ignoring your firewall configuration.”

> 可达性取决于 Ollama 的安装方式。主机安装程序将服务绑定到 127.0.0.1，即只有机器本身可以访问的环回地址。官方 Docker 配方 -p 11434:11434 将端口发布到 0.0.0.0，这意味着主机的每个网络接口。教程告诉用户将环境变量 OLLAMA_HOST 设置为 0.0.0.0 以进行远程访问。在受 ufw 防火墙保护的 Linux 主机上，Docker 的文档警告说，到已发布容器端口的流量“在防火墙规则可以应用之前就被路由，实际上忽略了您的防火墙配置。”

The paper’s authors expect similar risks in vLLM, LocalAI, and Text Generation Inference, other tools that serve language models over HTTP and reach users through similar container images, quick-start commands, and cloud templates. Providers that ship Ollama templates “could offer templates and firewall defaults that restrict access to trusted users,” according to Xu.

> 论文作者预计 vLLM、LocalAI 和 Text Generation Inference 等其他通过 HTTP 提供语言模型并通过类似容器镜像、快速启动命令和云模板接触用户的工具也存在类似风险。提供 Ollama 模板的提供商“可以提供限制访问受信任用户的模板和防火墙默认值，”Xu 说。

Tencent Cloud warned customers in a notice dated February 27, 2025, that Ollama’s default configuration does not enforce authentication, and advised closing port 11434 to the public Internet.

> 腾讯云在 2025 年 2 月 27 日的通知中警告客户，Ollama 的默认配置不强制执行身份验证，并建议对公共互联网关闭端口 11434。

“A one-time notification campaign targeting the currently observed population would provide only limited coverage over time,” the authors wrote, given the rapid turnover of exposed instances and potential changes in the operators behind them.

> “针对当前观察到的群体的一次性通知活动随着时间的推移只能提供有限的覆盖，”作者写道，鉴于暴露实例的快速更替及其背后运营商的潜在变化。

Thomas Joos is a freelance technology writer based in Bad Wimpfen, Germany.

> Thomas Joos 是位于德国巴特温普芬的自由技术作家。

---
*英文原文版权归 Communications of the ACM 及作者所有；中文译文由 AI 辅助生成，仅供学习参考。*