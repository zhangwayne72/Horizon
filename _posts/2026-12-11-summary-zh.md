---
layout: default
title: "Horizon Summary: 2026-12-11 (ZH)"
date: 2026-12-11
lang: zh
---

> 从 50 条内容中筛选出 2 条重要资讯。

---

1. [Meta 发布大脑感知解码器，可从 fMRI 扫描重建所见视频与声音](#item-1) ⭐️ 6.0/10
2. [Anthropic 将 AI 自动化研发风险评级由“低”上调至“不确定”](#item-2) ⭐️ 5.0/10

---

<a id="item-1"></a>
## [Meta 发布大脑感知解码器，可从 fMRI 扫描重建所见视频与声音](https://www.yicai.com/brief/103477545.html) ⭐️ 6.0/10

Meta 首席 AI 官 Alexandr Wang 宣布，Meta 超级智能实验室旗下大脑与人工智能研究团队推出了“大脑感知解码器”（Brain Perception Decoder），仅凭人在观看画面时的磁共振成像（fMRI）扫描数据即可重建其所看到的内容。按照 Meta 自己的描述，该模型以四名受试者观看电影时记录的、最长约 30 秒的全皮层 fMRI 数据为输入，输出一段连续的 30 秒视频，并同时生成音轨与语言（对白）内容。 如果这一结果经得起检验，脑解码将从静态图像重建迈向对多模态体验（画面、声音与语言同时）的还原，这对神经科学与脑机接口研究都是实质性的一步。这也表明 Meta 超级智能实验室有意把“AI for 神经科学”打造成旗舰研究方向，并会影响公众围绕 fMRI 数据使用与神经隐私的讨论。 其宣称的流程是：输入 30 秒的全皮层 fMRI 数据，输出一段连续的 30 秒视频以及音轨和文本；Meta 强调模型重建的是视觉、听觉和语言体验的“若干方面”，而非像素级完美回放。Meta 称该工作已在 GitHub 上发布，但代码尚未放出，而且这一发布是企业博客文章，而非带有量化评测指标的同行评审论文。

rss · 第一财经 - 快讯 · 12月10日 23:20

**背景**: 功能性磁共振成像（fMRI）并不直接读取思想，它测量的是大脑皮层各体素血氧水平的缓慢变化（即 BOLD 信号），以此作为神经活动的间接代理指标。“脑解码”指训练模型反向求解这一映射关系，即由脑活动预测受试者所接受的刺激；与之相对的是“编码模型”，由刺激预测脑响应。此前已有研究（例如使用 Stable Diffusion 等潜扩散模型的重建工作）证明，可以从人观看图片时的 fMRI 中恢复出可辨认的图像；Meta 此次的贡献是把重建目标从静态图像扩展到随时间变化的视频、音频与语言。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/html/2502.16861">A Survey of fMRI to Image Reconstruction</a></li>
<li><a href="https://www.biorxiv.org/content/10.1101/2022.11.18.517004v2.full.pdf">High-resolution image reconstruction with latent diffusion models...</a></li>
<li><a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC8869956/">fMRI Brain Decoding and Its Applications in Brain–Computer ...</a></li>

</ul>
</details>

**标签**: `#Brain-Computer Interface`, `#Neuroscience`, `#AI`, `#fMRI`, `#Meta`

---

<a id="item-2"></a>
## [Anthropic 将 AI 自动化研发风险评级由“低”上调至“不确定”](https://www.yicai.com/brief/103477642.html) ⭐️ 5.0/10

Anthropic 更新了其今年 8 月首次发布的《风险报告》，将 AI 自动化研发（AI-automated R&amp;D）风险评级从“低”上调至“不确定”，同时将对齐风险评级上调至“低”。这一修订意味着，公司不再把“AI 系统显著加速 AI 研究”这一前景视为风险较低、已被充分刻画的情形。 当一家头部实验室公开承认自己对“AI 自动化 AI 研发”的风险并不确定时，就为全行业引入外部评估与“节奏控制”机制增添了论据——因为这种能力恰恰可能把安全工作压缩到监管与审查跟不上的时间窗口内。这一评级变化很可能被政策制定者和其他实验室引用，作为“自我评估的安全评级需要独立审查”的证据。 此次修订附带了一个颇为坦诚的说明：据报道，Anthropic 承认部分评测已趋于饱和，且其对自动化研发评级的信心“低于此前的风险报告”。作为弥补，公司表示将引入多个机构的独立外部评估人员，并赋予他们与内部风险评估团队相当的系统和数据访问权限。

rss · 第一财经 - 快讯 · 12月11日 00:57

**背景**: Anthropic 会定期发布全公司层面的《风险报告》，对不同风险类别给出定性评级，因此评级的变动本身就是公司对外释放的信号——它对该威胁的判断已经改变。“自动化研发风险”指的是 AI 系统接管相当一部分 AI 研究本身的可能性，这会加快能力提升速度，并压缩用于安全工作和人工审查的时间。“对齐风险”则是指 AI 系统的行为偏离设计者意图与价值观的可能性，是 AI 安全领域的核心关切之一。评级为“不确定”与“低”有实质性差别：它意味着公司目前无法有把握地界定该风险，而不是说风险很小。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.winzheng.com/article/anthropic-aug-2026-risk-report-benchmark-saturation-model-2-">安全基准先于能力饱和： Anthropic 风 险 报 告 揭示 自 证守约的结构性裂缝</a></li>
<li><a href="https://zh.wikipedia.org/wiki/%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD%E5%AF%B9%E9%BD%90">人工智能对齐 - 维基百科，自由的百科全书</a></li>
<li><a href="https://rrtechpulse.com/stories/metr-anthropic-ai-rd-risk-report-review/">Anthropic risk report: AI R &amp; D speedup | RR Tech Pulse</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#Anthropic`, `#risk assessment`, `#AI governance`, `#automated R&amp;D`

---