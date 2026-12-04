<img src="images/avatar.jpg" width="120" alt="dtsola" style="border-radius: 50%;">

# Hi, I'm dtsola 👋

[简体中文](README.md) | English

[![Website](https://img.shields.io/badge/Website-dtsola.com-blue?logo=googlechrome)](https://www.dtsola.com/)
[![XiaoyaoAI Community](https://img.shields.io/badge/XiaoyaoAI_Community-Join_us-purple?logo=wechat)](https://www.xiaoyaosai.com/community/)
[![Bilibili](https://img.shields.io/badge/Bilibili-736015-pink?logo=bilibili)](https://space.bilibili.com/736015)
[![Xiaohongshu](https://img.shields.io/badge/Xiaohongshu-Profile-red?logo=xiaohongshu)](https://www.xiaohongshu.com/user/profile/5b4c0597e8ac2b06aa13346d)

**IT Solutions Architect | Solo Founder | 10+ Years in Software**

> 💡 **Architecture thinking for business, business thinking for technology.**

I run a one-person company focused on three things:

- 💼 **Commercial products**: AI products for knowledge workers
- 🚀 **Open source**: solving real problems with AI, 1,000+ stars
- 🤝 **IT consulting & software development**: for solo founders, high-end individuals, and SMBs

I also work to connect **developers / users / founders** into a win-win AI ecosystem.

---

## 💼 Commercial

### 🦾 XiaoyaoClaw

<p align="center">
  <a href="https://www.xiaoyaosai.com/xiaoyaoclaw/">
    <img src="images/xiaoyaoclaw.png" width="120" alt="XiaoyaoClaw">
  </a>
</p>

**A desktop-first, local Personal Agent platform.** One installer, one icon, one sign-in — and your computer has an AI team. Every agent has its own persona, memory, and skills, specialized for its job. Day-to-day tasks run on the built-in engine; hard engineering work runs on the Claude Code engine.

<p align="center">
  <a href="https://www.xiaoyaosai.com/xiaoyaoclaw/">
    <img src="images/xiaoyaoclaw-overview.webp" width="720" alt="XiaoyaoClaw desktop console">
  </a>
</p>

**Core capabilities**

- 🖥️ **Local-first**: configs, chat history, and API keys stay on your machine; bring your own model key (BYOK)
- 👥 **Multi-agent team**: independent personas / context / session trees; group, pin, and batch-manage agents like a real team
- 🔌 **Every channel**: deploy to Feishu, WeChat, WeCom, DingTalk, QQ, Slack, Discord, Telegram, and WhatsApp, with multiple instances per platform
- 🧰 **A real workspace**: session tabs, file tree, Git diff review, built-in terminal, built-in browser
- 🧩 **Skills & MCP**: install/uninstall skills from the Skill Center, import custom skills from GitHub, connect Feishu Sheets, calendars, and GitHub to conversations
- 📱 **Mobile control + Xiaoyao Link**: scan to take over sessions and approvals; connect multiple computers and operate them as if they were local
- 🖱️ **Computer Use**: let agents operate your computer, with a master switch and permission tiers
- ⏰ **Automation**: scheduled tasks run unattended; system notifications on completion/failure
- 🪟 **Cross-platform**: Windows 10/11, macOS (Apple Silicon / Intel)

**Start free. All features unlocked; only quantity is limited.**

**🔗 [Website](https://www.xiaoyaosai.com/xiaoyaoclaw/) · [Download](https://github.com/dtsola/xiaoyaoclaw-home/releases)**

<details>
<summary><b>🧩 Capability models (9 open-source skills)</b> — Home → Work → Memory → Audit → Measure</summary>

Together they form a complete loop around the XiaoyaoClaw agent workspace. All MIT-licensed, zero-dependency, Windows / macOS, installable with one ClawHub command.

| Capability model | What it does |
| --- | --- |
| [XiaoyaoClaw Home](https://github.com/dtsola/xiaoyaoclaw-workspace-initializer) | Gives every agent a "home": 7 standard directories + WORKSPACE.md conventions, so memory survives restarts |
| [Home Auditor](https://github.com/dtsola/xiaoyaoclaw-workspace-auditor) | Read-only workspace health check: directory compliance, tasks, memory, knowledge base, junk files — with fix suggestions |
| [Task Progress Tracker](https://github.com/dtsola/xiaoyaoclaw-task-progress-tracker) | Directories as containers, PROGRESS.md as the progress log: resume across sessions and trace the process |
| [Multi-Agent Orchestrator](https://github.com/dtsola/xiaoyaoclaw-agent-orchestrator) | One instruction → parallel dispatch → transparent progress → sourced summary → automatic retries |
| [Local Knowledge Base Retriever](https://github.com/dtsola/xiaoyaoclaw-kb-retriever) | Hierarchical index + progressive retrieval over md / pdf / xlsx, no vectors, no cloud |
| [Usage Report](https://github.com/dtsola/xiaoyaoclaw-usage-report) | Reads local session JSONL: task duration, tool bottlenecks, token usage |
| [Web Clipper](https://github.com/dtsola/xiaoyaoclaw-web-clipper) | Turn a link into clean local Markdown, ready for the knowledge base |
| [Memory Distill](https://github.com/dtsola/xiaoyaoclaw-memory-distill) | Distill long conversations into structured memory, with incremental dedup to prevent bloat |
| [Cross-Tool Commander](https://github.com/dtsola/xiaoyaoclaw-commander) | Command XiaoyaoClaw from Claude Code, Codex, OpenCode, Trae, or any Agent Skills tool |

> Learn more: [XiaoyaoClaw landing page · Ecosystem](https://www.xiaoyaosai.com/xiaoyaoclaw/#ecosystem)

</details>

---

## 🚀 Open Source

### 🌟 XiaoyaoSearch

<p align="center">
  <a href="https://github.com/dtsola/xiaoyaosearch">
    <img src="images/xiaoyaosearch.png" width="96" alt="XiaoyaoSearch">
  </a>
</p>

<p align="center">
  <a href="https://github.com/dtsola/xiaoyaosearch">
    <img src="https://img.shields.io/github/stars/dtsola/xiaoyaosearch?style=social" alt="GitHub Stars">
  </a>
</p>

**Multimodal AI search for your local desktop** — voice, text, and image input for knowledge workers, creators, and developers.

- 🎤 **Multimodal input**: voice recording, text, and image upload
- 🔍 **Deep search**: search video, audio, and documents by content and filename
- 🧠 **AI-enhanced**: BGE-M3, FasterWhisper, CN-CLIP local models, with optional cloud LLMs and embedding APIs
- ⚡ **Hybrid retrieval**: Faiss vector search + Whoosh full-text search; index size reduced by ~75%
- 🔒 **Privacy by choice**: local by default with nothing uploaded; switch to cloud APIs when you prefer performance
- 🪟 **Cross-platform**: Windows / macOS / Linux

**🔗 [GitHub](https://github.com/dtsola/xiaoyaosearch) · [Website](https://www.xiaoyaosai.com/product/xiaoyaosearch)** · Dual license: AGPL-3.0 open source + commercial license

### 💰 Xiaoyao Private Bill Analyzer — Desktop

<p align="center">
  <a href="https://github.com/dtsola/xiaoyaoprivatebill-desktop">
    <img src="images/xiaoyaobilldesktop.png" width="96" alt="Xiaoyao Private Bill Analyzer Desktop">
  </a>
</p>

**A privacy-first desktop app for personal bill analysis** — fully offline, data stored locally, with a built-in MCP server that lets XiaoyaoClaw analyze your bills in natural language.

- 🔒 **Fully offline**: no outbound requests, no telemetry, no CDN, no auto-update
- 📁 **Multi-format import**: Alipay CSV, WeChat CSV / XLSX, with automatic source detection
- 📊 **Multi-dimensional analysis**: annual overview, monthly, category, time, and spending insights
- 🤖 **Agent-callable**: 14 built-in MCP tools for natural-language queries and analysis
- 🖼️ **One-click share posters**: annual / monthly posters, 8 templates
- 🗑️ **Recoverable deletes**: recycle bin, snapshots, audit log
- 🪟 **Cross-platform**: Windows 10/11, macOS 11+

**🔗 [GitHub](https://github.com/dtsola/xiaoyaoprivatebill-desktop) · [Website](https://www.xiaoyaosai.com/xiaoyaoprivatebill-desktop/) · [Download](https://github.com/dtsola/xiaoyaoprivatebill-desktop/releases/latest)**

> 🌐 **Web version (Docker)**: [Xiaoyao Private Bill Analyzer](https://github.com/dtsola/xiaoyaoprivatebill) — shares the same design and calculations as the desktop app, with one-command Docker startup. The web version is frozen; new features go to the desktop app only.

### 📦 Other projects

| Project | What it does | GitHub |
| --- | --- | --- |
| XiaoyaoPeipei | AI conversational PC shopping assistant, taking orders 24/7 and recommending the right build | [dtsola/xiaoyaopeipei](https://github.com/dtsola/xiaoyaopeipei) |
| Feishu Export | Export Feishu docs to Markdown in one click | [dtsola/xiaoyaosearch-feishu-export-md](https://github.com/dtsola/xiaoyaosearch-feishu-export-md) |
| DingTalk Export | Export DingTalk docs for local AI search | [dtsola/xiaoyaosearch-dingding-export-md](https://github.com/dtsola/xiaoyaosearch-dingding-export-md) |

---

## 📮 Contact

<table><tr>
<td width="50%" valign="middle">

**WeChat: dtsola**
<br>
**Email: [550182738@qq.com](mailto:550182738@qq.com)**

Please mention what you're reaching out about:

**✅ Welcome**
- Technical / startup discussions, business cooperation, IT consulting
- Commercial projects with a reasonable budget

**❌ Not taking on**
- Projects without clear requirements (please provide a requirements document first)
- Projects whose budget cannot cover delivery costs

<a href="https://www.dtsola.com/">
<img src="images/wechat-qr.png" width="150" alt="WeChat QR code">
</a>

</td>
<td width="50%" valign="middle">

**User Group**
<br>
<img src="images/user-group.png" width="240" alt="XiaoyaoAI user group QR code">

</td>
</tr>
</table>

---

<div align="center">

**🌟 If my projects help you, please give them a Star!**

![Visitors](https://visitor-badge.laobi.icu/badge?page_id=dtsola.dtsola)

</div>
