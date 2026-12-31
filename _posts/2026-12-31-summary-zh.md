---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

{% raw %}
> 从 29 条内容中筛选出 5 条重要资讯。

---

**技术架构决策参考**
1. [NIST 密码算法过渡时间表更新：2028 年底弃用 RSA 与 P-384 及以上曲线](#item-tech-architect-1) ⭐️ 7.0/10
2. [LangChain 提出用“每完成任务成本”和“每合并 PR 成本”衡量编码 Agent 投入](#item-tech-architect-2) ⭐️ 7.0/10
3. [Commure 称其 AI Agent 已撰写并发送 70% 的保险申诉](#item-tech-architect-3) ⭐️ 6.0/10
4. [纽约时报报道：SpaceX 被指用 Claude 回复训练 Grok，Anthropic 封禁后双方仍保持算力合作](#item-tech-architect-4) ⭐️ 6.0/10
5. [速腾聚创发布全固态 RGB-D 空间相机 SC1，主打具身数据采集与真机同源感知](#item-tech-architect-5) ⭐️ 6.0/10

---

## 技术架构决策参考

<a id="item-tech-architect-1"></a>
### [NIST 密码算法过渡时间表更新：2028 年底弃用 RSA 与 P-384 及以上曲线](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 7.0/10

NIST 更新了密码算法过渡时间表，提出更激进的全面后量子迁移期限。据社区评论转述，2028 年 12 月 31 日之后，RSA 以及 P-384 及以上椭圆曲线将被弃用；该说法目前仅来自二手转述，缺少一手通知原文、具体版本与适用范围。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

证据 1/2 · 相关性 3/3 · 行动 2/2 · 影响 3/3 · 证据封顶 9 → 7

**「架构判断」** 这影响的是仍依赖 RSA 与 P-384/521 等量子易受攻击公钥算法的系统，在“继续沿用现有曲线”与“提前规划后量子迁移”之间的取舍。建议先核对 NIST 官方通知原文，确认弃用日期、例外情形（如仅用于验证既有签名）与适用标准范围，再据此评估现有密码资产清单的迁移窗口。若官方时间表确认，应优先识别长期保存数据与长生命周期证书的暴露面，并与现状对比迁移所需工作量。

**「背景」** NIST 官方页面显示，2027 年 12 月 31 日之后，相关椭圆曲线将被禁止使用，但验证签名和重算已受保护信息的密钥除外；2028 年 12 月 31 日之后，RSA 及 P-384 及以上椭圆曲线等量子易受攻击公钥算法被弃用。NIST 另于 2026 年 10 月发布报告，说明从量子易受攻击算法向后量子数字签名与密钥建立方案过渡的计划，并引用 2024 年发布的后量子算法标准。

**「社区讨论」** 个别评论认为，2028 年底的时间点对当前快速变化的威胁环境而言过于宽松，并推测 NIST 可能在 1 月中旬公布更具体内容；也有评论认为该时间表主要基于量子威胁，而非 AI 导致的 RSA/EC 破解。另有观点指出，ECC 迁移的关键在于具体曲线而非位数。以上均为个人观点，未经官方确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition">Cryptographic Algorithm Transition Timelines | CSRC</a></li>
<li><a href="https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf">Transition to Post-Quantum Cryptography Standards</a></li>
<li><a href="https://www.nist.gov/news-events/news/2026/10/nist-report-provides-guidelines-transition-post-quantum-cryptography">NIST Report Provides Guidelines for Transition to Post ...</a></li>

</ul>
</details>

**标签**: `#后量子密码`, `#密码迁移`, `#合规治理`, `#NIST`, `#供应链安全`

---

<a id="item-tech-architect-2"></a>
### [LangChain 提出用“每完成任务成本”和“每合并 PR 成本”衡量编码 Agent 投入](https://www.langchain.com/blog/engineering-leaders-roi) ⭐️ 7.0/10

LangChain 在博客中提出，用“每完成任务成本”和“每合并 PR 成本”两项指标衡量编码 Agent 的投入产出，并按任务类型、团队、仓库、用户和 Agent 拆分支出，以识别浪费和模型选型不当。LangChain 称其工程组织中约一半 Claude Code 支出从未进入 PR，其中大部分是调查类工作；该数据仅来自单一组织，材料未给出样本范围、统计口径或对照条件，不能直接外推。

rss · LangChain · 12月30日 18:09

证据 1/2 · 相关性 2/3 · 行动 2/2 · 影响 2/3

**「架构判断」** 对已规模化使用编码 Agent 的研发组织，这项方法影响的是成本归因与模型默认配置的取舍：先建立 Agent 会话与 PR 的关联，再按任务类型看单位成本，而不是只看总支出。建议先在一个团队或仓库做小范围试点，把无 PR 支出按调查、评审、离题等类别分类，并与现有总支出和 PR 产出对比，确认无 PR 支出中可优化部分的比例。关键待核实条件是会话与 PR 的关联覆盖率及分类准确度；若关联不完整，单位成本指标会失真。

**「背景与边界」** LangChain 将“浪费”定义为未产生可识别成果的支出，并把已合并 PR 视为已交付代码、已关闭 PR 视为接近纯浪费；其做法是用分类器区分调查类工作与无回报支出，再检查这些支出是否服务于公司路线图。文中还引用 Accenture 的分析称，超过 9,000 项任务中约 90% 不需要前沿模型、54% 的请求使用了超出任务需要的更贵模型，并称 Amazon 在 10 月 27 日的内部指引中承认因真实成果滞后且难以隔离，仍依赖 token、采用率和代码变更等指标，且这些指标作为目标存在缺陷。这些均为材料转述，未提供原始报告或指引。

**标签**: `#编码Agent`, `#研发效能`, `#成本治理`, `#ROI度量`, `#PR`

---

<a id="item-tech-architect-3"></a>
### [Commure 称其 AI Agent 已撰写并发送 70% 的保险申诉](https://latent.space/p/how-ai-agents-are-transforming-healthcare-dhruv-parthasarathy-commure/) ⭐️ 6.0/10

在 Latent Space 对 Commure 联合创始人兼 CTO Dhruv Parthasarathy 的访谈中，Commure 称其 AI Agent 目前撰写并发送 70% 的保险申诉，并称 Agent 致电保险公司时，接听方也可能是另一个 AI Agent。访谈同时提到，部分保险公司的合同明确禁止机器人来电，一旦发现可终止合作；材料未披露该 70% 的统计口径、系统架构、权限边界或失败率。

rss · Latent Space · 12月30日 22:45

证据 1/2 · 相关性 2/3 · 行动 1/2 · 影响 2/3

**「架构判断」** 对计划把保险申诉或外呼环节交给 Agent 的医疗运营系统，这一案例影响的是“自动化覆盖范围”与“人工复核及合规风险”之间的取舍：申诉撰写可自动化，但外呼受合同条款约束，且材料未给出失败率与对照数据。建议先以现有流程为基线，在受控范围内对比申诉一次通过率、拒付率、人工复核工时与错误申诉的返工成本，并核实目标保险公司的合同是否允许机器人来电。若无法确认合同条款或缺少可回滚的人工接管机制，宜将外呼保留在人工或半自动环节。

**「背景」** 访谈提到，即便运营良好的诊所，保险公司首次提交时也会拒付 15% 至 20% 的理赔；保险公司可能在书面同意支付 20 美元后只付 15 美元，差额需诊所自行发现。Parthasarathy 认为，把理赔一次做对比自动化后续催收更有价值。Commure 由 Athelas 于 2023 年 10 月合并而来，目标是构建覆盖从首次来电到最终保险付款的单一平台。

**标签**: `#AI Agent`, `#医疗流程自动化`, `#语音交互`, `#保险申诉`, `#人机协作`

---

<a id="item-tech-architect-4"></a>
### [纽约时报报道：SpaceX 被指用 Claude 回复训练 Grok，Anthropic 封禁后双方仍保持算力合作](https://aihot.news/items/dg6k2mbxim94urdp4dbep230k) ⭐️ 6.0/10

据纽约时报基于十余名现职及前 SpaceX 员工采访和内部备忘录的报道，SpaceX 团队用一年多时间对比 Grok 与 Anthropic 模型的回答，并有时直接将 Claude 的回复用作 Grok 训练数据，违反 Anthropic 服务条款。账号被封后，员工改用个人账号和第三方提供商继续访问；Anthropic 高管投诉后，SpaceX 切断访问并关停涉及数百人的训练项目。该报道为二手转述，未附条款原文，影响范围也未获独立核实。

rss · AIHOT 精选 · 12月30日 17:35

证据 1/2 · 相关性 2/3 · 行动 1/2 · 影响 2/3

**「架构判断」** 对依赖外部模型 API 做评测或蒸馏训练的系统，这一报道指向的是“供应商条款边界”与“访问管控”之间的取舍：若训练数据来源无法逐条追溯，封禁后员工可能通过个人账号或第三方转售渠道绕过限制，使合规风险从技术层扩散到组织层。建议先做一次低风险核查：抽取现有训练与评测数据流水线，确认每条外部模型输出是否记录了供应商、账号归属与条款许可范围，并检查是否存在个人账号或第三方中转的调用路径。关键待核实条件是 Anthropic 条款对“输出用于训练其他模型”的具体表述，以及报道所述绕行路径是否真实存在；若无法确认，应把结论限定为流程审计发现而非违规认定。

**「外部核实」** 纽约时报原文与 Forbes、Yahoo 的转述均称 SpaceX 工程师秘密使用 Anthropic 模型训练 Grok，Anthropic 发现后切断了访问；Yahoo 的报道还提到，Anthropic 预计每年向 SpaceX 支付 360 亿美元购买算力，即封禁与算力合作并存。上述内容均来自媒体转述，尚无 Anthropic 或 SpaceX 的公开声明予以确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html">How Elon Musk Copied Anthropic’s A.I. and Got Caught</a></li>
<li><a href="https://www.forbes.com/sites/maryroeloffs/2026/12/30/spacex-engineers-caught-secretly-training-grok-on-anthropics-claude-report-says/">SpaceX Engineers Caught Secretly Training Grok On Anthropic’s ...</a></li>
<li><a href="https://tech.yahoo.com/ai/claude/articles/spacex-got-caught-using-anthropic-184220681.html">SpaceX Got Caught Using Anthropic’s Claude to Train Its Grok AI</a></li>

</ul>
</details>

**标签**: `#模型训练数据合规`, `#服务条款治理`, `#API访问管控`, `#供应商依赖`, `#AI平台治理`

---

<a id="item-tech-architect-5"></a>
### [速腾聚创发布全固态 RGB-D 空间相机 SC1，主打具身数据采集与真机同源感知](https://www.qbitai.com/2026/12/520243.html) ⭐️ 6.0/10

据量子位报道，速腾聚创推出全固态原生 RGB-D 空间相机 SC1，以同步输出像素级对齐的彩色图像与实测深度图像、内置 IMU 记录运动信息，面向具身数据采集、空间重建与机器人真机部署。厂商披露的规格包括典型深度精度 5mm（1σ，受测量距离与目标反射率影响）、10%反射率下测距 30 米、120°×90°融合视场、30Hz 输出、机身 72.7×35.9×41.6mm、典型功耗不超过 5 瓦。报道同时提到其与 BitRobot 合作的第一视角数据集 RoboCap LiDAR-100（100 小时现场作业，首批公开 50 小时、3.4TB、196 种动作标签），以及“硅谷多家 AI 企业已下单”的说法；这些性能与供应链表述主要来自厂商披露，缺少独立对照测试、测试条件与量产验证，报道中部分规格段落亦被截断。

rss · 量子位 · 12月30日 13:32

证据 1/2 · 相关性 2/3 · 行动 1/2 · 影响 2/3

**「架构判断」** 对需要同时覆盖数据采集与真机部署的具身智能团队，SC1 的价值主张是用同一套感知硬件打通 Real2Sim 与真机观测，从而减少多传感器分别标定与感知域差异带来的工程成本；是否值得替换现有深度相机或动捕方案，取决于其精度、视场与功耗在目标工位条件下的实际表现。建议先做小规模对照验证：在典型作业距离与目标反射率下，与现有深度相机或动捕方案对比深度精度、遮挡场景下的点云完整度、帧间同步误差及标定复现成本，并核实 30 米测距与 5mm 精度是否在满帧、多机同步条件下仍成立。若验证结果不满足精细操作所需的几何一致性，或厂商无法提供量产一致性与长期供货信息，则宜将其限定在数据采集侧试用，而非直接进入真机感知链路。

**「背景与前提」** 报道将 SC1 置于具身智能“真实三维数据缺口”的背景下：文中引用英伟达披露 GR00T 2 预训练使用超过 40 万小时人类第一视角视频、京东计划两年采集超过 1000 万小时真实场景视频，并引用 LEAP 研究称训练阶段引入深度生成的三维点云可使平均成功率从 16.7%提升至 68.3%（即便部署时不输入深度）。这些数字均为报道转述，未提供独立核实。速腾聚创方面称将在 CES 2027 期间公布硅谷合作伙伴，相关合作与订单信息目前仅为厂商单方说法。

**标签**: `#RGB-D相机`, `#具身智能`, `#数据采集`, `#Sim2Real`, `#机器人感知`

---
{% endraw %}
