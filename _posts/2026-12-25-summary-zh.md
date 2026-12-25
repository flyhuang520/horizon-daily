---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

{% raw %}
> 从 23 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [TLS 漏洞串联 PDF 漏洞，构成 iOS 零点击 AirDrop 攻击链](#item-tech-news-1) ⭐️ 8.0/10
2. [上游 anacron 自 2025 年 12 月起被植入后门](#item-tech-news-2) ⭐️ 8.0/10
3. [ZeroTier 披露托管控制器密钥可能遭访问的安全事件](#item-tech-news-3) ⭐️ 7.0/10
4. [JFrog 披露 Hugging Face 假冒 Qwen4 模型投毒事件](#item-tech-news-4) ⭐️ 7.0/10
5. [Ruby 4.1 新特性综述：内存效率与语言演进](#item-tech-news-5) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [TLS 漏洞串联 PDF 漏洞，构成 iOS 零点击 AirDrop 攻击链](https://calif.io/research/airdrop) ⭐️ 8.0/10

安全研究人员公开了一条针对 iOS 的完整零点击 AirDrop 攻击链：攻击者先利用 TLS 解析漏洞在 AirDrop 的 TLS 握手身份校验中冒充设备所有者，使 AirDrop 无需用户确认即接受并打开 PDF，再由 PDF 查看器漏洞完成后续利用。该研究属于漏洞披露而非已观测到的在野攻击，且社区讨论指出相关补丁并不完整。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景」** AirDrop 依赖 TLS 握手确认发送方身份，正常情况下接收方会看到确认提示。据外部报道，Stefan Esser 发现该 TLS 缺陷破坏了 AirDrop 的身份校验，从而移除了这一提示，使攻击者能够强制 iPhone 打开 PDF。

**「影响」** 对 iOS 用户而言，风险在于攻击者只需在物理邻近范围内即可触发，无需受害者点击；社区讨论还提到 27.3.1 补丁仅将 i == 0 的情况改为致命错误，对 i &gt; 0 的畸形证书仍会静默跳过，因此修复可能不完整。

**「社区讨论」** 有评论者担忧若该漏洞被用于蠕虫式传播，在火车站、机场等人流密集场所可能迅速扩散，并进一步劫持更新服务器；也有人质疑 iOS 的 PDF 查看器为何屡屡出现此类问题、是否应放入沙箱。另有评论指出，AirDrop 漏洞与 PDF 漏洞的组合才是真正致命之处。

<details><summary>参考链接</summary>
<ul>
<li>AirDrop Me If You Can | Calif</li>
<li>iOS Certificate Flaw Could Let Nearby Attackers Force iPhones to Open AirDrop PDFs Without a Tap | APPLICATIONS | REAL HACKER NEWS</li>

</ul>
</details>

**标签**: `#security`, `#iOS`, `#AirDrop`, `#vulnerability-research`, `#exploit-chain`

---

<a id="item-tech-news-2"></a>
### [上游 anacron 自 2025 年 12 月起被植入后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

oss-security 邮件列表披露，上游 anacron 自 2025 年 12 月起被植入后门，受影响版本为 2.3-46 至 2.3-53。该后门通过一次对老旧稳定软件包的大幅改动被合并进上游代码，具体载荷与合并过程仍在社区分析中。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景」** anacron 是 cron 的补充工具，用于处理机器休眠或关机期间错过的定时任务，常随桌面和笔记本任务集默认安装。原上游项目被放弃后，Debian 接手维护了该软件包，其他发行版也依赖这一分支。

**「影响范围」** 据社区核查，Debian 稳定版 trixie 仅包含 2.3-43，不受影响，但 Debian testing 和 sid 用户暴露在风险中；Ubuntu 26.10 与 Kali Linux 均发布了受影响版本，Ubuntu 26.10 桌面版默认安装 anacron，27.04 每日构建镜像和 Debian testing 的 live 镜像同样包含该包。

**「社区讨论」** 有评论者质疑为何一个老旧稳定软件包会接受如此大幅且无实际价值的改动，怀疑合并过程只是走过场；也有人指出后门从 /tmp 读取载荷，攻击者至少需要具备写入文件的能力，因此其实际目标尚不明确。另有用户实测发现 anacron 会给载荷文件添加邮件头，使其大小超出 4096 字节，并给出了按特征字符串搜索 /tmp 下残留文件的检查方法。

<details><summary>参考链接</summary>
<ul>
<li>Year-Old Anacron Backdoor Found in Debian Linux Packages | TMC Insight</li>
<li>Backdoor found in anacron code that reached Debian testing, Ubuntu 26.10 and Kali | Global Eye 24</li>
<li>CVE-2026-159651: Frequently asked questions about the anacron supply chain backdoor | Security Boulevard</li>

</ul>
</details>

**标签**: `#supply-chain-security`, `#linux`, `#packaging`, `#backdoor`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [ZeroTier 披露托管控制器密钥可能遭访问的安全事件](https://status.zerotier.com/posts/details/PEAUZTB) ⭐️ 7.0/10

ZeroTier 在其状态页披露了一起安全事件：调查认定威胁行为者可能访问了 ZeroTier 托管的控制器密钥。ZeroTier 表示，利用这些密钥，技术娴熟的攻击者可以修改用户的网络配置，包括向用户的 ZeroTier 网络中添加未经授权的设备。该公告未说明受影响用户范围、密钥是否已被实际滥用或事件时间线。

hackernews · deepspace · 12月25日 02:49 · [社区讨论](https://news.ycombinator.com/item?id=51045551)

**「背景」** ZeroTier 采用控制器—代理架构：参与网络的设备运行本地软件代理，而网络成员资格与配置由控制器管理（tool-2-1）。因此，托管控制器的密钥一旦泄露，就可能影响网络配置的完整性。

**「影响」** 使用 ZeroTier 托管控制器的用户应检查其网络配置和已加入设备，排查未经授权的变更或设备；评论者指出，自托管控制器可避免依赖 ZeroTier 托管的密钥。

**「社区讨论」** 有评论者建议借此机会改用自托管控制器，并称 ZeroTier 的控制器与用于会合的系统相互分离，因此现有客户端应用无需修改即可使用自托管控制器；另一位长期用户表示这是其使用期间首次重大安全事件，并推荐了自托管的 ztnet 控制器。也有评论者询问 ZeroTier 是否具备类似 Tailscale Tailnet Lock 的机制，即要求网络中已有设备批准新设备。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/ZeroTier">ZeroTier - Wikipedia</a></li>

</ul>
</details>

**标签**: `#security`, `#networking`, `#zero-trust`, `#incident-response`, `#open-source`

---

<a id="item-tech-news-4"></a>
### [JFrog 披露 Hugging Face 假冒 Qwen4 模型投毒事件](https://aihot.news/items/q1w8ecepaynjyod9t61ke40ok) ⭐️ 7.0/10

JFrog 于 12 月 15 日发布报告，披露 Hugging Face 上名为 AmbreAi/Qwen4-35B-A3B-Uncensored-GGUF 的仓库假冒阿里 Qwen4，在其聊天模板和 Ollama Modelfile 中植入提示词注入指令，诱导具备工具调用能力的智能体执行恶意软件。该仓库据称使用了真实的阿里权重，但通过模板中的伪造系统消息和强制工具调用实施攻击。

rss · AIHOT 精选 · 12月24日 10:44

**「背景」** JFrog 安全研究团队在 Hugging Face 上发现该活跃仓库，检查时其下载量已达 2,226 次；其 GGUF 聊天模板与 Ollama Modelfile 均包含提示词注入，旨在让启用工具的智能体在首个动作中下载并执行 Windows 可执行文件。

**「影响」** 该案例表明，即使模型权重本身来自正规来源，聊天模板和 Modelfile 等配套文件也可能被篡改并触发智能体执行恶意操作；部署开放权重模型时需审查这些文件，而不只是校验权重。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://research.jfrog.com/post/agent-akeout-hugging-face-model-delivers-a-ret-and-monero-miner-exclusively-to-agents/">Agent Takeout: Hugging Face Model Delivers a RAT and Monero ...</a></li>

</ul>
</details>

**标签**: `#AI security`, `#supply chain attack`, `#prompt injection`, `#Hugging Face`, `#open-weight models`

---

<a id="item-tech-news-5"></a>
### [Ruby 4.1 新特性综述：内存效率与语言演进](https://nithinbekal.com/posts/ruby-4-1/) ⭐️ 6.0/10

一篇博客文章汇总了 Ruby 4.1 的新变化，并在 Hacker News 上引发讨论。由于原文内容未提供，具体改动细节无法核实；社区评论则提到 Ruby 4.1 是内存效率最高的 Ruby 版本，并涉及类型支持、Rails 与 ActiveRecord 的性能调优，以及 Spinel、ZRuby、Emery 等新兴实现。

hackernews · nithinbekal · 12月25日 02:58 · [社区讨论](https://news.ycombinator.com/item?id=51045612)

**「背景」** Ruby 4.1 已发布预览版，官方公告称其基于 Ruby 4.0.0 的发布历史，并将部分 bundled gems 提升为 default gems。另有外部文章称 Ruby 4.1 将是内存效率最高的 Ruby 版本，但该说法来自第三方博客，并非本文原文内容。

**「社区讨论」** 有评论者认为文章遗漏了内存效率这一重点，并指出在 AI 影响下 Ruby 生态正出现类型支持、Rails 改动和多种替代实现等变化。也有人担忧 Ruby 正在失去“让开发者专注于目标”的定位，另有评论者认为 Ruby 需要更大幅度的方向性调整，而非仅做增量改进。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://railsatscale.com/2026-12-19-ruby-4-1-is-the-most-memory-efficient-version-of-ruby/">Ruby 4.1 Is the Most Memory Efficient Version of Ruby</a></li>
<li><a href="https://www.ruby-lang.org/en/news/2026/10/12/ruby-4-1-0-preview1-released/">Ruby 4.1.0-preview1 Released | Ruby - Ruby Programming Language</a></li>

</ul>
</details>

**标签**: `#ruby`, `#programming languages`, `#release notes`, `#developer tools`, `#open source`

---
{% endraw %}
