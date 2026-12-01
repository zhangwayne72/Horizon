---
layout: default
title: "Horizon Summary: 2026-12-01 (ZH)"
date: 2026-12-01
lang: zh
---

> 从 50 条内容中筛选出 4 条重要资讯。

---

1. [Anthropic 将下一代 AI 模型的预训练推迟至明年 1 月](#item-1) ⭐️ 6.0/10
2. [Anthropic 发布格密码学论文，称由未公开的 Claude 模型协助完成](#item-2) ⭐️ 6.0/10
3. [英伟达 CEO 黄仁勋将接受美国众议院外交事务委员会质询](#item-3) ⭐️ 5.0/10
4. [CIRG 评估：Anthropic 新算法尚不构成对后量子密码标准的现实威胁](#item-4) ⭐️ 5.0/10

---

<a id="item-1"></a>
## [Anthropic 将下一代 AI 模型的预训练推迟至明年 1 月](https://www.yicai.com/brief/103461061.html) ⭐️ 6.0/10

Anthropic 首席执行官达里奥·阿马代伊（Dario Amodei）宣布，公司将把下一代 AI 模型的预训练推迟至明年 1 月，这一决定是在他新发表的一篇关于人工智能安全的文章中披露的。该简讯没有提及具体模型名称，除安全方面的考量外也未给出更详细的推迟原因。 预训练是构建前沿模型中最昂贵、最耗时的阶段，因此这类延期会改变 Anthropic 下一代旗舰系统的预期发布节奏，并影响其与 OpenAI、谷歌之间的竞争态势。把延期明确与人工智能安全论点挂钩，也进一步强化了 Anthropic 作为“认为有必要时就放慢脚步”的实验室的形象。 该消息是通过一篇安全主题的文章而非技术或产品公告发布的，并未披露任何新的能力、基准测试结果、参数规模或算力数据。目前仍不清楚延期的原因究竟是安全测试、数据或基础设施方面的限制，还是更为宏观的战略性放缓。

rss · 第一财经 - 快讯 · 11月30日 23:36

**背景**: 预训练是构建大语言模型的第一个阶段，也是资源消耗最大的阶段：模型在海量、大体上无标注的数据上进行训练，以学习语言的通用表征，之后才进入微调与对齐环节。Anthropic 由前 OpenAI 研究人员创立、由达里奥·阿马代伊领导，开发 Claude 系列模型，并以安全研究塑造其公众形象，包括自有的扩展（scaling）政策与负责任扩展政策。由于前沿模型的预训练需要耗费巨量算力，且可能持续数月，调整启动时间会直接影响模型的发布时间。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.geeksforgeeks.org/artificial-intelligence/what-is-pre-training-and-its-objective/">What is Pre Training and its Objective - GeeksforGeeks</a></li>
<li><a href="https://www.baeldung.com/cs/neural-network-pre-training">What Does Pre-training a Neural Network Mean? - Baeldung What Is A Pretrained Model? | IBM What Is a Pretrained AI Model? - NVIDIA Blog What is Pre-Training? — AI Glossary - Beginners in AI What Is Pretraining and Post Training AI?</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#AI safety`, `#large language models`, `#pretraining`, `#industry news`

---

<a id="item-2"></a>
## [Anthropic 发布格密码学论文，称由未公开的 Claude 模型协助完成](https://www.yicai.com/brief/103461044.html) ⭐️ 6.0/10

Anthropic 在社交平台发文宣布，已发布一系列关于格密码学（lattice-based cryptography）的理论研究论文，并表示相关成果由一个尚未公开发布的 Claude 模型协助完成。不过该公告仅是一条简短动态，并未附上论文链接、模型版本或具体研究方法。 格密码学构造是当前正在部署的后量子密码标准的核心基础，因此该领域的任何理论进展——尤其是“由前沿模型参与发现”这一说法——都会受到密码学界与标准制定机构的密切关注。若该说法得到证实，这将成为“AI 辅助数学发现”的一个重要例证，而这一用途正是各大实验室近来力推的大模型下一阶段方向。 该简讯没有说明研究针对的是哪些格上问题、成果是否经过同行评审，也没有说明模型在其中究竟承担了多少工作、人类研究者又做了多少。媒体报道的初步评估称，这些发现涉及结构化格与非结构化格两类格，并强调它们并不构成对 RSA、比特币或以太坊的威胁。

rss · 第一财经 - 快讯 · 11月30日 23:14

**背景**: 格密码学是把密码方案建立在“格”相关问题的计算困难性之上的：所谓格，是高维空间中规则排列的点阵，典型困难问题包括寻找最短向量等。RSA、Diffie-Hellman 和椭圆曲线等经典公钥方案原则上可被足够强大的量子计算机用 Shor 算法攻破，而主流的格密码构造被认为能同时抵御经典与量子攻击。正因如此，NIST 在 2024 年最终确定的后量子标准中选择了基于格的 ML-KEM（Kyber）和 ML-DSA（Dilithium）等方案，未来抗量子系统的安全性也依赖于这些格假设是否稳固成立。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lattice-based_cryptography">Lattice-based cryptography</a></li>
<li><a href="https://cirg.org/statements/1/">Initial Assessment of Anthropic’s Findings on Lattice Cryptography</a></li>
<li><a href="https://www.coindesk.com/tech/2026/11/30/anthropic-s-claude-discovers-major-cryptography-breakthrough-but-researchers-say-bitcoin-and-ethereum-are-safe">Anthropic&#x27;s Claude discovers cryptography breakthrough, but...</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#lattice-based-cryptography`, `#Anthropic`, `#AI-for-science`, `#Claude`

---

<a id="item-3"></a>
## [英伟达 CEO 黄仁勋将接受美国众议院外交事务委员会质询](https://www.yicai.com/brief/103461057.html) ⭐️ 5.0/10

据央视财经报道，美国众议院外交事务委员会发言人于当地时间 11 月 30 日表示，英伟达首席执行官黄仁勋将于 12 月 1 日接受国会一个小组委员会的质询。这意味着这位全球领先 AI 芯片公司的掌门人将直接面对议员提问，而非像往常那样出现在财报电话会或行业会议上。 国会对英伟达的质询表明，美国对华 AI 芯片出口政策仍是一场进行中的政治博弈而非既定结论，任何新的立法压力都可能改变英伟达被允许对外销售的产品种类和对象。由于英伟达在 AI 加速器市场占据主导地位，针对它的规则调整将波及云服务商、AI 初创公司以及其他遵循同一出口许可制度的芯片厂商。 该简讯未说明具体由哪个小组委员会主持、议员打算问哪些问题，以及质询是否公开，英伟达方面也未就此次出席公开细节。国会委员会的作证通常需宣誓进行，并可能直接影响该委员会所主管的、正在推进的出口管制立法。

rss · 第一财经 - 快讯 · 11月30日 23:34

**背景**: 自 2022 年以来，美国持续收紧对先进 AI 芯片及芯片制造设备的出口管制，由商务部工业与安全局（BIS）发布并多次修订相关规则。英伟达的应对是推出专供中国市场的加速器（如 H20），通过削减性能来满足允许的算力门槛，但其销售屡次因许可要求和政策反复而中断。美国众议院外交事务委员会对出口管制法律和军品转让规则拥有管辖权，因此成为围绕对华技术限制应走多远这一议题的核心辩论场。

**标签**: `#Nvidia`, `#Jensen Huang`, `#US Congress`, `#Semiconductors`, `#Export Controls`

---

<a id="item-4"></a>
## [CIRG 评估：Anthropic 新算法尚不构成对后量子密码标准的现实威胁](https://www.yicai.com/brief/103461046.html) ⭐️ 5.0/10

密码学事件审查小组（CIRG）发布首份评估报告称，Anthropic 近期发现了一种针对特定结构化格问题的量子准多项式时间攻击算法，涉及部分 Ring-LWE 和 Module-LWE 问题实例。CIRG 的结论是，该算法目前尚不足以威胁以这类问题为数学基础的 NIST 后量子密码标准 ML-KEM 与 ML-DSA。 ML-KEM 和 ML-DSA 是各国政府与产业界为在大型量子计算机到来前替换 RSA 和椭圆曲线密码而正在迁移的目标标准，因此任何针对其底层格问题的可信攻击都会直接影响这场持续多年的迁移进程。这份报告的意义与其说在于「被攻破」，不如说在于它是密码学界快速甄别 AI 辅助密码分析成果的一次早期检验。 该攻击针对的是结构化格，也就是支撑 NIST 标准的那类环与模（ring/module）变体，而非非结构化格；CIRG 的声明明确属于初步评估，而非经过同行评审的结论。因此其现实影响取决于具体哪些参数集受影响以及攻击复杂度如何随参数增长，这些细节目前尚无定论。

rss · 第一财经 - 快讯 · 11月30日 23:19

**背景**: 格密码把加密与签名建立在格上的困难问题之上，例如「带误差学习」（LWE）及其环变体和模变体；NIST 正是基于这些问题标准化了用于密钥封装的 ML-KEM 和用于签名的 ML-DSA，它们被普遍视为最有可能取代当今公钥密码方案的后量子候选。Anthropic 近期一直在用其 Claude 模型进行密码分析，而由 21 位密码学家组成、旨在快速评估「密码被攻破」类宣称的 CIRG，正是为了让这类说法能迅速获得一个可信的裁决而设立的。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cirg.org/statements/1/">Initial Assessment of Anthropic’s Findings on Lattice Cryptography</a></li>
<li><a href="https://www.wired.com/story/anthropic-lattice-post-quantum-encryption-research/">Relax, Anthropic Probably Didn’t Break Encryption. But It ...</a></li>
<li><a href="https://www.yicai.com/news/103461047.html">密码学专家小组CIRG：Anthropic新算法尚不足以威胁现行后量子密码标准</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#lattice cryptography`, `#Anthropic`, `#cryptographic standards`, `#CIRG`

---