---
layout: default
title: "Horizon Summary: 2026-12-17 (ZH)"
date: 2026-12-17
lang: zh
---

> 从 50 条内容中筛选出 5 条重要资讯。

---

1. [谷歌推出 Gemini Live 1 与首款全双工模型 Gemini Live Duplex 1](#item-1) ⭐️ 7.0/10
2. [SpaceX 携手博通开发自研 AI 芯片](#item-2) ⭐️ 7.0/10
3. [Anthropic 与 Arm 合作开发 MHS 标准，让 AI 智能体操控实体设备](#item-3) ⭐️ 7.0/10
4. [谷歌推出前沿网络安全模型 Gemini Titanium](#item-4) ⭐️ 6.0/10
5. [高盛、阿波罗、黑石洽商为 Anthropic 安排 170 亿美元芯片债务融资](#item-5) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [谷歌推出 Gemini Live 1 与首款全双工模型 Gemini Live Duplex 1](https://www.yicai.com/brief/103494125.html) ⭐️ 7.0/10

谷歌宣布推出两款实时音视频对话模型：Gemini Live 1 被定位为下一代生产级实时对话模型，支持 70 多种语言和 2000 多种语音；Gemini Live Duplex 1 则是谷歌首款全双工模型，可同时处理视觉、听觉和语音输出。 全双工能力是语音 AI 的关键前沿方向，它让模型在说话的同时持续聆听，而不必等用户说完再响应，从而让实时对话更接近自然交流。谷歌同时推出覆盖大量语言与音色的生产级模型和可“边看、边听、边说”的全双工模型，意味着实时多模态语音正从演示走向实际产品。 此次公布明确区分了两个层级：Gemini Live 1 是支持 70 多种语言、2000 多种语音的生产级实时模型，Gemini Live Duplex 1 则是可并行处理视觉与音频输入并同时生成语音的全双工模型。目前公开的仅是简短快讯，尚未披露定价、延迟数据、可用地区和基准测试结果。

rss · 第一财经 - 快讯 · 12月16日 23:40

**背景**: 目前大多数语音助手都是半双工模式：先听用户说完，再作出回应，这种轮流发言的节奏略显生硬，且常有 1 秒以上的延迟。全双工语音模型则能边说边听，像真人对话一样处理打断和语音重叠，通常做法是把音频编码为词元并直接生成语音，而不是串联语音识别、文本模型和语音合成三个环节。Duplex 1 把这一思路扩展到视觉，使模型可以在说话的同时“看”和“听”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fullduplex.ai/knowledge/full-duplex-vs-cascade">How full - duplex voice AI differs from conventional... — Fullduplex</a></li>
<li><a href="https://goremy.ai/blog/articles/full-duplex-speech-to-speech-vs-cascaded-voice-ai">Full - Duplex Speech -to- Speech Models vs Cascaded Voice AI</a></li>

</ul>
</details>

**标签**: `#Google Gemini`, `#real-time voice AI`, `#full-duplex models`, `#multimodal`, `#product announcement`

---

<a id="item-2"></a>
## [SpaceX 携手博通开发自研 AI 芯片](https://www.yicai.com/brief/103494085.html) ⭐️ 7.0/10

据报道，SpaceX 正与博通合作开发自研人工智能芯片，计划最早于 2028 年年中推出该芯片。双方可能要到 2029 年才能完成可交付制造的芯片设计。 此举将使 SpaceX 加入越来越多自研 AI 芯片以减少对英伟达 GPU 依赖的公司行列，而博通此前已为谷歌、Meta 和 OpenAI 设计定制加速器。若计划落地，马斯克的芯片野心将从特斯拉的 Terafab 晶圆厂计划延伸至航天与卫星业务。 这一时间表跨度较长：芯片最早可能于 2028 年年中推出，但设计或许要到 2029 年才能达到可制造状态，说明该项目仍处于早期阶段。博通的定制 ASIC/XPU 业务（包括谷歌 TPU 与 Meta MTIA）是此类协同设计加速器最接近的参照。

rss · 第一财经 - 快讯 · 12月16日 22:10

**背景**: 定制 AI 芯片（ASIC）是针对特定公司 AI 工作负载设计的加速器，而非像英伟达 GPU 那样的通用芯片，博通是此类芯片的主要设计合作伙伴。SpaceX 的芯片雄心与 Terafab 相关——这是由特斯拉和 SpaceX 共同开发、英特尔参与的规划中晶圆厂，马斯克曾称其最终有望造出全球最好的芯片。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Terafab">Terafab - Wikipedia</a></li>
<li><a href="https://jimmyresearch.com/entities/broadcom/">Broadcom (AVGO) — jimmy·research</a></li>
<li><a href="https://pacifictape.com/explainers/custom-ai-chips-asic-explained/">Custom AI Chips Explained: Google TPU and Amazon Trainium</a></li>

</ul>
</details>

**标签**: `#AI chips`, `#SpaceX`, `#Broadcom`, `#custom silicon`, `#semiconductors`

---

<a id="item-3"></a>
## [Anthropic 与 Arm 合作开发 MHS 标准，让 AI 智能体操控实体设备](https://www.yicai.com/brief/103494071.html) ⭐️ 7.0/10

Anthropic 与 Arm 周三宣布，双方一直在共同开发“模型硬件标准”（MHS）。该规范由 Anthropic 于今年早些时候推出，旨在让 Claude 等 AI 智能体远程操作制造设备、实验室仪器和机器人。Arm 的贡献包括 Device Connect，它提供了一套通用方式来描述设备能力、在网络上发现并协调设备，并通过安全控制让设备所有者限定智能体可以请求执行哪些操作。 把智能体与硬件的交互方式标准化，有望省去此前为每台设备单独做集成的工作，这正是智能体 AI 一直局限于软件领域的原因；而与 Arm 合作——其 IP 广泛存在于海量芯片之中——让该规范有望获得广泛的设备支持。如果被广泛采用，具身 AI 将不仅限于定制化场景，还能在工厂、科研实验室和更小型的联网设备上真正落地。 MHS 被描述为一组标准化驱动，通过刻意保持精简的动作词汇向智能体暴露设备能力；Arm 还协助构建了该标准的网络功能，并正与硬件及云合作伙伴推动采用。Anthropic 于 2026 年 8 月开放的研究预览最初只面向少数科研实验室和先进制造商，相关工作建立在与 HHMI Janelia Research Campus 长达一年的合作基础之上；不过此次公告本身并未公布规范细节或时间表。

rss · 第一财经 - 快讯 · 12月16日 16:58

**背景**: 目前的 AI 智能体可以编写代码、操作软件，但要控制一台实体仪器，通常得为每个品牌和型号单独编写定制化的“胶水”代码。MHS（模型硬件标准）正是 Anthropic 为解决这一问题而提出的方案，其思路与当年 USB 统一外设接口类似。Arm 设计的 CPU 等芯片 IP 被全球大量设备采用，因此它的加入对把研究原型变成硬件厂商可采用的通用标准至关重要。此外，Anthropic 还在建设由 AI 驱动的生物学研究实验室，模型可通过 MHS 操作仪器，甚至发现并纠正实验错误。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/model-hardware-standard-arm">Advancing the Model Hardware Standard with Arm \ Anthropic</a></li>
<li><a href="https://qz.com/anthropic-arm-model-hardware-standard-ai-agents-physical-devices-121626">Anthropic and Arm partner on a standard for AI to control devices</a></li>
<li><a href="https://arstechnica.com/ai/2026/08/anthropics-new-hardware-standard-lets-ai-agents-control-the-physical-world/">Anthropic&#x27;s new hardware standard lets AI agents control the ...</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#robotics`, `#Anthropic`, `#Arm`, `#software standards`, `#embodied AI`

---

<a id="item-4"></a>
## [谷歌推出前沿网络安全模型 Gemini Titanium](https://www.yicai.com/brief/103494066.html) ⭐️ 6.0/10

谷歌宣布推出 Gemini Titanium，这是一款专为网络防御打造的前沿级别 Gemini 模型，能力覆盖漏洞发现、补丁修复与红队测试。该模型仅通过 Fairwind Beacon 向经批准的合作伙伴开放，这是谷歌 Fairwind 网络防御计划中新增的、治理更为严格的层级，需要额外的背景审查并采用最高等级的安全管控。 针对攻防安全调优的前沿模型有望大幅缩短从漏洞发现到修复的时间，而这正是防御方面对自动化攻击时的关键瓶颈。谷歌选择通过审查层级而非公开发布来控制访问，表明高能力的安防类 AI 需要受控分发以防滥用，这可能成为其他实验室效仿的范例。 谷歌将 Titanium 的访问范围限制在少数合作伙伴之内，并会通过其以 320 亿美元收购的网络安全公司 Wiz 向客户交付相关能力。该模型还将在未来几周内接入 CodeMender，并为 Red Agent Penetration Testing 中面向首批合作伙伴开放的新“集群”（swarm）能力提供支持，同时用于 Scan for Good 项目。

rss · 第一财经 - 快讯 · 12月16日 16:45

**背景**: Gemini 是谷歌的大语言模型家族，而各家厂商越来越多地针对安全任务对这类模型进行调优，例如在代码中查找缺陷、模拟攻击者行为。Fairwind 计划是谷歌现有的项目，旨在让受信任的防御方——包括关键基础设施运营商、医疗机构和盟国政府——提前获得专用的 Gemini 网络模型。Wiz 是一家云安全平台公司，在被谷歌以 320 亿美元收购后成为其一部分。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>
<li><a href="https://www.cnbc.com/2026/12/16/google-gemini-titanium-cybersecurity-ai-wiz.html">Google unveils Gemini Titanium cybersecurity AI model</a></li>
<li><a href="https://deepmind.google/fairwind-program/">The Fairwind Program: Gemini Cyber Models for Defenders ...</a></li>

</ul>
</details>

**标签**: `#AI security`, `#Google Gemini`, `#cybersecurity`, `#model release`, `#industry news`

---

<a id="item-5"></a>
## [高盛、阿波罗、黑石洽商为 Anthropic 安排 170 亿美元芯片债务融资](https://www.yicai.com/brief/103494064.html) ⭐️ 6.0/10

据市场消息，Anthropic 正与放贷机构洽谈约 170 亿美元的债务融资，用于向英伟达采购芯片，高盛、阿波罗全球管理与黑石正在洽谈安排这笔交易。该交易将是英伟达首席执行官黄仁勋今年早些时候宣布的 5000 亿美元合作框架下的首单相关融资。 这表明前沿人工智能实验室正越来越多地转向私募信贷和债务市场，而非风险投资，来为庞大的算力建设提供资金，从而把行业的资本开支与资产支持的贷款结构绑定在一起。若交易完成，它将成为史上规模最大的芯片融资交易之一，也标志着华尔街正在为人工智能基础设施的风险定价。 报道称该融资仍处于早期阶段，谈判仍在进行中，交易规模与结构等细节仍可能变动。高盛、阿波罗与黑石将负责安排并可能向外部投资者分销这笔债务，这种结构已成为大型资产支持型人工智能基础设施交易的范本。

rss · 第一财经 - 快讯 · 12月16日 16:39

**背景**: 人工智能公司和数据中心运营商如今不再只依赖股权融资，而是开始以 GPU 及其所在的数据中心等实物资产作为抵押借款，在银行承接能力有限的情况下，阿波罗、黑石这类私募信贷基金填补了空缺。Claude 人工智能模型的开发商 Anthropic 一直在快速筹集资金——在 2026 年 2 月的一轮融资中估值约为 3800 亿美元——而其竞争对手 OpenAI 据报道正在以高得多的估值洽谈新融资。处于这轮算力支出热潮核心的英伟达，也在推动大型多年期合作框架，帮助客户为采购融资。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.banklesstimes.com/articles/2026/06/09/apollo-blackstone-close-35b-private-credit-deal-for-anthropics-alphabet-chips/">Apollo , Blackstone Arrange $35B Private Credit ... | BanklessTimes</a></li>
<li><a href="https://colitco.com/apollo-blackstone-ai-chip-deal-impact/">Inside the Biggest AI Chip Financing Deal Ever - Colitco</a></li>
<li><a href="https://www.linkedin.com/pulse/800-billion-bet-how-ai-data-centers-being-financed-where-joe-toppe-rfaoe">The $800 Billion Bet: How AI Data Centers Are Being Financed , and...</a></li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#Anthropic`, `#Nvidia`, `#debt financing`, `#compute`

---