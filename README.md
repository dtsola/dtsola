<!--
**dtsola/dtsola** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.
-->

<img src="images/avatar.jpg" width="120" alt="dtsola" style="border-radius: 50%;">

# 你好，我是 dtsola 👋

简体中文 | [English](README_EN.md)

[![个人网站](https://img.shields.io/badge/网站-dtsola.com-blue?logo=googlechrome)](https://www.dtsola.com/)
[![小遥AI社区](https://img.shields.io/badge/小遥AI社区-加入社区-purple?logo=wechat)](https://www.xiaoyaosai.com/community/)
[![B站](https://img.shields.io/badge/B站-736015-pink?logo=bilibili)](https://space.bilibili.com/736015)
[![小红书](https://img.shields.io/badge/小红书-个人主页-red?logo=xiaohongshu)](https://www.xiaohongshu.com/user/profile/5b4c0597e8ac2b06aa13346d)

**IT解决方案架构师 | 一人公司实践者 | 10+年开发经验**

> 💡 **用架构思维做商业，用商业思维做技术**

我目前经营**一人公司**，专注三件事：

- 💼 **商业产品**：打造面向知识工作者的 AI 产品
- 🚀 **开源项目**：用 AI 技术解决实际问题，累计 1,000+ Stars
- 🤝 **IT 咨询与软件开发**：服务一人公司、高端个人客户和中小企业

同时致力于将 **开发者 / 用户 / 创业者** 衔接起来，共建共赢的 AI 生态。

> **English** · IT Solutions Architect & solo founder with 10+ years in software. I build privacy-first AI products: [XiaoyaoClaw](https://www.xiaoyaosai.com/xiaoyaoclaw/) — a desktop-first local Personal Agent platform — and open-source tools like [XiaoyaoSearch](https://github.com/dtsola/xiaoyaosearch) (1,000+ stars). [Read more →](README_EN.md)

---

## 💼 商业项目

### 🦾 小遥Claw

<p align="center">
  <a href="https://www.xiaoyaosai.com/xiaoyaoclaw/">
    <img src="images/xiaoyaoclaw.png" width="120" alt="小遥Claw">
  </a>
</p>

**桌面优先的本地 Personal Agent 平台。** 一份安装包、一个图标、一次登录，你的电脑里就有一支 AI 团队——每个智能体有自己的人设、记忆和技能，专人专职；日常活交给内置引擎，硬仗交给 Claude Code 编码引擎。

<p align="center">
  <a href="https://www.xiaoyaosai.com/xiaoyaoclaw/">
    <img src="images/xiaoyaoclaw-overview.webp" width="720" alt="小遥Claw 桌面控制台">
  </a>
</p>

**核心能力**

- 🖥️ **本地优先**：配置、聊天记录、API 密钥只存在你的电脑里，模型走自己的 Key（BYOK）
- 👥 **多智能体团队**：独立人设 / 上下文 / 会话树，分组、置顶、批量管理，像管一支真正的团队
- 🔌 **接进所有渠道**：同时部署到飞书、微信、企业微信、钉钉、QQ、Slack、Discord、Telegram、WhatsApp 九大 IM，同平台可多实例并行
- 🧰 **完整工作台**：会话标签栏、文件树、Git 改动审查、内置终端、内置浏览器
- 🧩 **技能与 MCP**：技能中心一键装卸，从 GitHub 导入自定义技能，把飞书表格、日历、GitHub 接进对话
- 📱 **手机遥控 + 小遥互联**：扫码接管会话与审批；多台电脑互联，像操作本机一样切换
- 🖱️ **Computer Use**：给智能体开放「操作电脑」的能力，总开关 + 权限分档
- ⏰ **自动化**：定时任务到点自己干，完成 / 失败发系统通知
- 🪟 **跨平台**：Windows 10/11、macOS（Apple Silicon / Intel）

**免费开始，功能全开只锁数量。**

**🔗 [官网介绍](https://www.xiaoyaosai.com/xiaoyaoclaw/) · [下载安装](https://github.com/dtsola/xiaoyaoclaw-home/releases)**

<details>
<summary><b>🧩 能力模型（9 个开源技能）</b> — 安家 → 干活 → 记忆 → 体检 → 度量</summary>

围绕小遥Claw 的 agent 工作区构成完整闭环。全部 MIT 协议、零依赖、Windows / macOS 双平台，通过 ClawHub 一行安装。

| 能力模型 | 一句话说明 |
| --- | --- |
| [小遥Claw之家](https://github.com/dtsola/xiaoyaoclaw-workspace-initializer) | 给每个 agent 一个「家」：7 大标准目录 + WORKSPACE.md 规范，重启不失忆 |
| [小遥Claw之家质检员](https://github.com/dtsola/xiaoyaoclaw-workspace-auditor) | 工作区只读体检：目录、任务、记忆、知识库、垃圾文件五类检查，附修复建议 |
| [任务进度跟踪器](https://github.com/dtsola/xiaoyaoclaw-task-progress-tracker) | 目录即容器，PROGRESS.md 即进度，跨会话接得上、过程可回溯 |
| [多Agent协作编排器](https://github.com/dtsola/xiaoyaoclaw-agent-orchestrator) | 一句话派活、并行分发、进度透明、带来源汇总、失败自动重试 |
| [本地知识库检索器](https://github.com/dtsola/xiaoyaoclaw-kb-retriever) | 分层索引 + 渐进式检索 md / pdf / xlsx，不建向量、不调云端 |
| [用量报告工具](https://github.com/dtsola/xiaoyaoclaw-usage-report) | 直读本地 session JSONL，看任务耗时、工具瓶颈、token 账单 |
| [网页剪藏工具](https://github.com/dtsola/xiaoyaoclaw-web-clipper) | 发个链接，网页变成本地干净 Markdown，直通知识库 |
| [记忆整理工具](https://github.com/dtsola/xiaoyaoclaw-memory-distill) | 把长对话蒸馏成结构化记忆，增量去重防膨胀 |
| [跨工具指挥官](https://github.com/dtsola/xiaoyaoclaw-commander) | 用 Claude Code / Codex / OpenCode / Trae 等任意 Agent Skills 工具指挥小遥Claw |

> 更多说明：[小遥Claw 落地页 · 生态技能](https://www.xiaoyaosai.com/xiaoyaoclaw/#ecosystem)

</details>

---

## 🚀 开源项目

### 🌟 小遥搜索

<p align="center">
  <a href="https://github.com/dtsola/xiaoyaosearch">
    <img src="images/xiaoyaosearch.png" width="96" alt="小遥搜索">
  </a>
</p>

<p align="center">
  <a href="https://github.com/dtsola/xiaoyaosearch">
    <img src="https://img.shields.io/github/stars/dtsola/xiaoyaosearch?style=social" alt="GitHub Stars">
  </a>
</p>

**多模态 AI 智能搜索本地桌面应用** — 支持语音、文本、图像输入，为知识工作者、内容创作者和技术开发者提供智能文件检索能力。

- 🎤 **多模态输入**：语音录音、文本输入、图片上传
- 🔍 **深度检索**：视频、音频、文档的内容与文件名搜索
- 🧠 **AI 增强**：BGE-M3、FasterWhisper、CN-CLIP 本地模型，也可切换云端大模型与嵌入 API
- ⚡ **混合检索**：Faiss 向量搜索 + Whoosh 全文搜索，索引体积降低约 75%
- 🔒 **隐私可控**：本地运行默认不上传数据，性能与隐私由你权衡
- 🪟 **跨平台**：Windows / macOS / Linux

**🔗 [GitHub](https://github.com/dtsola/xiaoyaosearch) · [官网](https://www.xiaoyaosai.com/product/xiaoyaosearch)** · 双授权：AGPL-3.0 开源 + 商业授权

### 💰 小遥账单桌面版

<p align="center">
  <a href="https://github.com/dtsola/xiaoyaoprivatebill-desktop">
    <img src="images/xiaoyaobilldesktop.png" width="96" alt="小遥账单桌面版">
  </a>
</p>

**隐私优先的个人账单分析桌面应用** — 完全离线、数据本地持久化，内置 MCP 可交给小遥Claw 用自然语言分析账单。

- 🔒 **完全离线**：应用不发起任何出站请求，无遥测、无 CDN、无自动更新
- 📁 **多格式导入**：支付宝 CSV、微信 CSV / XLSX，自动识别账单来源
- 📊 **多维分析**：年度总览、月度分析、分类分析、时间分析、消费洞察
- 🤖 **Agent 可调用**：内置 14 个 MCP 工具，用自然语言查账、做分析
- 🖼️ **一键分享海报**：年度 / 月度海报、8 套模板
- 🗑️ **可恢复删除**：回收站、快照、审计日志，降低误操作风险
- 🪟 **跨平台**：Windows 10/11、macOS 11+

**🔗 [GitHub](https://github.com/dtsola/xiaoyaoprivatebill-desktop) · [官网](https://www.xiaoyaosai.com/xiaoyaoprivatebill-desktop/) · [下载](https://github.com/dtsola/xiaoyaoprivatebill-desktop/releases/latest)**

> 🌐 **网页版（Docker 部署）**：[小遥账单](https://github.com/dtsola/xiaoyaoprivatebill) — 与桌面版同源，Docker 一键启动；Web 版已冻结，新功能只进入桌面版。

### 📦 其他项目

| 项目 | 一句话说明 | GitHub |
| --- | --- | --- |
| 小遥配配 | AI 对话式电脑导购，24 小时在线接单、推荐合适配置 | [dtsola/xiaoyaopeipei](https://github.com/dtsola/xiaoyaopeipei) |
| 飞书导出工具 | 飞书文档一键导出 Markdown | [dtsola/xiaoyaosearch-feishu-export-md](https://github.com/dtsola/xiaoyaosearch-feishu-export-md) |
| 钉钉导出工具 | 导出钉钉文档，实现本地 AI 搜索 | [dtsola/xiaoyaosearch-dingding-export-md](https://github.com/dtsola/xiaoyaosearch-dingding-export-md) |

---

## 📮 联系方式

<table><tr>
<td width="50%" valign="middle">

**微信：dtsola**
<br>
**邮箱：[550182738@qq.com](mailto:550182738@qq.com)**

请备注你的来意：

**✅ 欢迎**
- 技术经验交流、创业经验交流、商务合作、IT咨询
- 有合理预算的商业项目

**❌ 暂不承接**
- 需求尚不清晰的项目（请先提供一份需求文档）
- 预算无法覆盖交付成本的项目

<a href="https://www.dtsola.com/">
<img src="images/wechat-qr.png" width="150" alt="微信二维码">
</a>

</td>
<td width="50%" valign="middle">

**用户群**
<br>
<img src="images/user-group.png" width="240" alt="小遥AI 用户交流群">

</td>
</tr>
</table>

---

<div align="center">

**🌟 如果我的项目对你有帮助，请给个 Star 支持一下！**

![访问量](https://visitor-badge.laobi.icu/badge?page_id=dtsola.dtsola)

</div>
