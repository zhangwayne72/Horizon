---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

> 从 50 条内容中筛选出 6 条重要资讯。

---

1. [Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6，定价保持不变](#item-1) ⭐️ 8.0/10
2. [Anthropic 试行 AI 自我改进限速机制](#item-2) ⭐️ 7.0/10
3. [OpenAI 发布网络安全专用模型 GPT-6.2 Cyber 并扩大 Daybreak 计划](#item-3) ⭐️ 6.0/10
4. [SpaceX“星舰”第 16 次试飞：再尝试同时捕获助推器与飞船](#item-4) ⭐️ 6.0/10
5. [中信证券：具身智能模型能力提升将加速机器人商业化](#item-5) ⭐️ 5.0/10
6. [美国众议院通过芯片出口管制法案并送交特朗普](#item-6) ⭐️ 5.0/10

---

<a id="item-1"></a>
## [Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6，定价保持不变](https://www.yicai.com/brief/103500381.html) ⭐️ 8.0/10

Anthropic 发布了 Claude Opus 5.6 和 Claude Sonnet 5.6，其中 Opus 5.6 定价为每百万输入 Token 4 美元、每百万输出 Token 20 美元，Sonnet 5.6 为每百万输入 Token 2 美元、每百万输出 Token 10 美元，与上一代价格持平。据介绍，Opus 5.6 相较 Opus 5.5 有实质性提升，行为更审慎，会深入阅读资料并对自己的成果做更多核查，在视觉与空间感知方面进步尤为明显。 在两档模型均升级的情况下保持每 Token 价格不变，意味着 Anthropic 是在以“单位美元的智能水平”而非降价来竞争，这会给其他前沿实验室的后续发布带来压力。对空间推理和 3D 输出的强调也表明，多模态生成能力（而不仅是文本）正在成为通用助手的主战场。 Anthropic 表示，Opus 5.6 在构建模拟与可视化、前端网页开发、阅读密集图表与文档、制作 3D 模型以及自行生成图像和视频方面都远胜 Opus 5.5；Sonnet 5.6 则定位于在大批量工作中更可靠。两款模型正在 Anthropic 的日常主动式智能体 Claude Duet 中逐步上线，其提升的空间能力也助力了 Claude 3D Builds——这是一种可直接根据用户指令创建并完善 3D 模型的新型 artifact。

rss · 第一财经 - 快讯 · 12月21日 21:14

**背景**: Claude 是 Anthropic 的大语言模型系列，分为更便宜更快的 Sonnet 档和更大更强的 Opus 档，两者主要在能力与每 Token 价格上形成区分。Claude Duet 是 Anthropic 的主动式智能体产品，包含在 Pro、Max、Ultra 与 Team 订阅中，并会沿用既有 Claude 账户中的记忆、技能和已连接的应用。Claude 3D Builds 则是新近推出的 artifact 类型，用于设计实体物品：用户描述需求，Claude 生成 3D 模型，并可继续修改、测试并导出用于 3D 打印，全程无需 CAD 经验。所谓“智能体式（agentic）”工作，是指 AI 自主规划、调用工具、执行多步任务并核查自身结果的模式，这也是 Sonnet 这类模型在高批量场景下可靠性备受关注的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://claude.com/product/claude-duet">Claude Duet | Proactive AI agent for work</a></li>
<li><a href="https://claude.com/resources/articles/claude-3d-builds">Turn ideas into physical objects with Claude 3D Builds</a></li>
<li><a href="https://www.ibm.com/think/topics/agentic-workflows">What are agentic workflows? - IBM</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude`, `#LLM release`, `#AI pricing`, `#multimodal AI`, `#3D generation`

---

<a id="item-2"></a>
## [Anthropic 试行 AI 自我改进限速机制](https://www.yicai.com/brief/103500512.html) ⭐️ 7.0/10

Anthropic 发布公告称，其近期进行了一项为期 14 天的试点，期间一款新型内部前沿模型可以用于安全研究和其他工作，但被明确禁止用于开发能力更强的模型。公司表示将分享此次试点的经验与成果，供其他人工智能实验室和政策制定者参考，同时还将公布更新后的数据，展示 AI 正在如何改变 Anthropic 自身的研究工作。 这是来自头部实验室的具体示范：前沿开发者可以自愿限制把最强模型用于加速能力提升的研究，这种自我约束被 Anthropic 视为「递归自我改进限速」在操作上可行的证据。如果其他实验室跟进类似的节奏控制实践，可能会影响围绕「让人类保持在 AI 开发回路中」的新兴治理规范与监管提案。 该试点持续 14 天，采取的是一份书面、明确界定的使用限制，而非技术层面的能力限制，仅针对一款内部前沿模型；Anthropic 强调在此期间安全与安保相关工作并未受到影响。公告还承诺通过公布 AI 对 Anthropic 研究影响的量化数据来保持透明，并将此次试验定位为概念验证而非永久性政策。

rss · 第一财经 - 快讯 · 12月22日 00:15

**背景**: 递归自我改进（RSI）指的是一种假设性的反馈回路：AI 系统帮助设计能力更强的后继者，后者又加速下一轮开发。前沿模型是指在特定时点最先进的通用模型，训练这类模型的实验室担心，由 AI 驱动的 AI 研究可能把开发周期压缩得比人类理解、监控或保护这些系统的速度更快。Anthropic 给出的思路是一种有节奏、可量化的自我克制，而非技术上的强制停止，并通过公开报告让外界能够验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/piloting-a-speed-limit">Piloting a speed limit on AI self-improvement \ Anthropic</a></li>
<li><a href="https://en.wikipedia.org/wiki/Recursive_self-improvement">Recursive self - improvement - Wikipedia</a></li>
<li><a href="https://www.anthropic.com/institute/recursive-self-improvement">Our progress toward recursive self - improvement , and its implications.</a></li>

</ul>
</details>

**标签**: `#AI Safety`, `#AI Governance`, `#Anthropic`, `#Frontier Models`, `#Recursive Self-Improvement`

---

<a id="item-3"></a>
## [OpenAI 发布网络安全专用模型 GPT-6.2 Cyber 并扩大 Daybreak 计划](https://www.yicai.com/brief/103500437.html) ⭐️ 6.0/10

OpenAI 正式发布网络安全专用模型 GPT-6.2 Cyber，并称其为迄今在发现可利用漏洞、修复相关缺陷以及检验自身补丁可靠性方面能力最强的模型。同时，OpenAI 宣布进一步扩大其网络安全计划 Daybreak 的开放范围，新模型将首先通过 Daybreak Red 层级提供早期访问。 由 AI 驱动的漏洞发现与自动化修补正逐渐成为防御性安全的核心手段，而像 OpenAI 这样体量的厂商推出专用网络安全模型并纳入受控访问计划，将直接影响企业获取这类能力的方式。同时，发现漏洞的能力天然具有两用属性，如果访问控制失效，同样的模型也可能被攻击者滥用，这使得相关争议更加突出。 根据 OpenAI 公布的资料，GPT-6.2 Cyber 是 GPT-6.2 Astra 的网络安全专用变体，经过专门的后续训练，用于漏洞发现、漏洞利用开发、二进制逆向工程和 Web 渗透测试等授权安全任务，同时降低了模型在网络安全话题上的拒答率。访问采取分级管控，相关层级可通过 Codex 应用、CLI 和 API 获取，而能力最强的网络安全模型仅面向符合资格的机构在 Daybreak Red 通道中开放。

rss · 第一财经 - 快讯 · 12月21日 23:11

**背景**: GPT-6.2 Cyber 面向授权安全测试而非通用场景，因此 OpenAI 将其限制在获批机构范围内使用。Daybreak 是 OpenAI 于 2026 年早些时候推出的网络安全计划，整合了专用网络安全模型、安全工具、基于 Codex 的工作流、可信访问控制，以及安全合作伙伴和开源维护者等多方资源。该计划按层级组织，其中 Daybreak Red 层级允许符合条件的机构在授权范围内使用能力最强的网络安全模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-6-2-cyber/">Introducing GPT‑6.2 Cyber and cyber-critical models in ...</a></li>
<li><a href="https://deploymentsafety.openai.com/gpt-6-2-cyber">GPT-6.2 Cyber System Card - OpenAI Deployment Safety Hub</a></li>
<li><a href="https://openai.com/daybreak/">Daybreak: Frontier Intelligence for Cyber Defense | OpenAI</a></li>

</ul>
</details>

**标签**: `#AI security`, `#OpenAI`, `#vulnerability discovery`, `#model release`, `#cybersecurity`

---

<a id="item-4"></a>
## [SpaceX“星舰”第 16 次试飞：再尝试同时捕获助推器与飞船](https://www.yicai.com/brief/103500384.html) ⭐️ 6.0/10

美国中部时间 21 日下午，SpaceX 从得克萨斯州发射“星舰”重型运载火箭，实施第 16 次试飞。此次任务再次尝试让超重型助推器和“星舰”飞船在同一趟飞行中双双返回发射场，由发射塔机械臂分别实施捕获回收。 在同一次任务中把助推器和飞船都接回发射塔，将是“星舰”完全可快速重复使用能力迄今最有力的证明，而可重复使用正是这一超重型运载系统最核心的经济前提。若成功，该项目将更接近常态化复用，这对 NASA 登月着陆器计划、“星链”部署以及未来高频次发射市场都意义重大。 该报道仅为一条简讯，并未说明本次飞行的结果、载荷或捕获尝试的时间节点。捕获飞船的难度远高于助推器，因为飞船从轨道再入后速度更快、气动加热更剧烈，而飞船直到第 15 次试飞才首次被机械臂成功接住。

rss · 第一财经 - 快讯 · 12月21日 21:30

**背景**: “星舰”由超重型一级助推器和“星舰”二级飞船组成，SpaceX 在设计上让两级都不使用着陆腿。取而代之的是，助推器飞回发射塔旁悬停，由 SpaceX 称为“Mechazilla”的发射塔上两根约 36 米长、被昵称为“筷子”的机械臂夹住。助推器于 2024 年 10 月的第 5 次试飞中首次被捕获，此后多次成功；飞船本体则在第 15 次试飞中首次被接住，为本次同一任务中两级同时回收创造了条件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/SpaceX_Super_Heavy">SpaceX Super Heavy - Wikipedia</a></li>
<li><a href="https://thespaceroad.com/articles/how-does-starship-catch-work/">How does the Starship catch work? | The Space Road</a></li>
<li><a href="https://news.qq.com/rain/a/20241014A08H2Y00">首试即成功，SpaceX星舰的“筷子”式回收强在哪？_腾讯新闻</a></li>

</ul>
</details>

**标签**: `#SpaceX`, `#Starship`, `#spaceflight`, `#reusable-rockets`, `#aerospace`

---

<a id="item-5"></a>
## [中信证券：具身智能模型能力提升将加速机器人商业化](https://www.yicai.com/brief/103500517.html) ⭐️ 5.0/10

中信证券研报指出，12 月 16 日 Physical Intelligence（PI）发布新一代具身智能基座模型 π1，机器人可处理的任务时长较上一代提升至约 10.6 倍。研报强调，π1 最大的技术创新在于将机器人动作作为独立模态引入多模态预训练，使机器人在学习理解物理世界的同时也学习如何与物理世界交互。 研报认为，通用大模型与具身智能两条技术路线正在加速融合，机器人动作有望成为继文字、图像、音频、视频之后大模型预训练的重要数据模态。这一融合支撑了机器人商业化进程加速的判断，其中具身数据采集与基座模型环节尤为受益。 该文为券商二次解读而非一手技术披露，10.6 倍的时长提升未给出基准测试方法与评测条件。研报同时援引 OpenAI 的 GPT-6.3 Astra 在机器人操控方面的进展作为技术路线融合的旁证，并建议重点关注具身数据采集、基座模型等方向。

rss · 第一财经 - 快讯 · 12月22日 00:20

**背景**: Physical Intelligence 是一家致力于开发通用学习算法的创业公司，目标是让单一模型控制任意机器人完成任意任务。据公开报道，π1 是 PI 首个从零设计训练的模型，基于 80 亿参数的多模态骨干网络，在图像、视频和语言之外还加入了机器人动作数据参与预训练，而非在现有视觉语言模型上外接控制头。如何把连续的机器人动作表示成离散 token 长期是个难题，PI 此前发布过动作分词器 FAST，用于让通用策略的训练速度提升数倍。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.pi.website/">Physical Intelligence ( π )</a></li>
<li><a href="https://topfold.fyi/ai-engineer/en/s/6039/physical-intelligence-reportedly-unveils-1-robot-model-and-raises-over-1-5b">Physical Intelligence reportedly unveils π 1 robot model and raises...</a></li>
<li><a href="https://www.pi.website/research/fast">FAST: Efficient Robot Action Tokenization</a></li>

</ul>
</details>

**标签**: `#embodied-ai`, `#robotics`, `#foundation-models`, `#multimodal-pretraining`, `#industry-analysis`

---

<a id="item-6"></a>
## [美国众议院通过芯片出口管制法案并送交特朗普](https://www.yicai.com/brief/103500397.html) ⭐️ 5.0/10

美国众议院通过了一项旨在阻止外国敌对势力获取美国企业最先进计算机芯片的法案，该法案目前已送交总统特朗普。此次表决发生在围绕英伟达（Nvidia）的争议之后，外界对先进 AI 芯片流向的关注显著升温。 该法案可能进一步收紧先进 AI 加速器和半导体技术的出口规则，直接影响英伟达等芯片厂商、其中国客户以及全球 AI 硬件供应链。若最终签署成法，这将是美国多年来为延缓中国发展具有竞争力的先进计算能力而采取的又一步骤。 该简讯并未披露法案的具体适用范围、许可要求或处罚措施，因此其实际影响要等法案文本和实施细则公布后才会明朗。在实践中，此类管制由美国商务部工业与安全局（BIS）通过《出口管理条例》（EAR）和实体清单来执行。

rss · 第一财经 - 快讯 · 12月21日 22:54

**背景**: 自 2018 年以来，美国一直利用出口管制限制中国获取先进半导体技术，其中 2022 年 10 月出台了一轮针对先进计算芯片和芯片制造设备的重大限制措施。这些规则由美国商务部工业与安全局依据《出口管理条例》负责维护，其中包括对特定对象施加特殊许可要求的实体清单。此外，2022 年的《芯片与科学法案》授权约 2800 亿美元（其中拨款 527 亿美元）用于推动美国本土半导体研究与制造。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://apnews.com/article/chips-china-nvidia-export-controls-c9e2cf6aa5d50855eb8328f43faa74f7">House passes bill to tighten AI export controls after Nvidia ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/United_States_New_Export_Controls_on_Advanced_Computing_and_Semiconductors_to_China">United States New Export Controls on Advanced Computing and ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/CHIPS_and_Science_Act">CHIPS and Science Act - Wikipedia</a></li>

</ul>
</details>

**标签**: `#export controls`, `#semiconductors`, `#US-China tech policy`, `#AI hardware`, `#regulation`

---