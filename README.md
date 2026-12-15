<div align="center">
<h1>Awesome Nanobot</h1>
<p><strong>A curated collection of resources, tools, skills, and projects for nanobot - the ultra-lightweight AI assistant framework.</strong></p>
<p>
<a href="https://github.com/HKUDS/nanobot">Official Repo</a> •
<a href="#official-resources">Resources</a> •
<a href="#skills--plugins">Skills</a> •
<a href="#community">Community</a>
</p>
<p>
<a href="README_CN.md">简体中文</a> | English
</p>
<p>
<a href="https://github.com/billLiao/awesome-nanobot/stargazers"><img src="https://img.shields.io/github/stars/billLiao/awesome-nanobot?style=flat" alt="Stars"></a>
<a href="https://github.com/billLiao/awesome-nanobot/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-CC0_1.0-blue" alt="License: CC0 1.0"></a>
<a href="https://github.com/billLiao/awesome-nanobot/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen" alt="PRs welcome"></a>
</p>
</div>

---

> **Note**: This list focuses on [HKUDS/nanobot](https://github.com/HKUDS/nanobot) (Python). There's another project with a similar name on GitHub - please make sure you're using the correct repository.
>
> **Status legend**: ✅ Active · 🪦 Unmaintained (no push in 6+ months) · 🗄️ Archived

## Contents

- [Official Resources](#official-resources)
- [Quick Start](#quick-start)
- [LLM Providers](#llm-providers)
- [Chat Channels](#chat-channels)
- [MCP Support](#mcp-support)
- [Deployment](#deployment)
- [Skills & Plugins](#skills--plugins)
- [Ecosystem Projects](#ecosystem-projects)
- [Desktop & GUI](#desktop--gui)
- [Language Ports](#language-ports)
- [Integrations](#integrations)
- [Tutorials](#tutorials)
- [Security](#security)
- [Community](#community)
- [Contributing](#contributing)

---

## Official Resources

| Resource | Description |
|----------|-------------|
| [GitHub Repository](https://github.com/HKUDS/nanobot) | Official nanobot repository |
| [Releases](https://github.com/HKUDS/nanobot/releases) | Changelog and version history |
| [Security Policy](https://github.com/HKUDS/nanobot/blob/main/SECURITY.md) | Security guidelines for production |
| [User Profile Template](https://github.com/HKUDS/nanobot/blob/main/workspace/USER.md) | Personalization configuration |
| [nanobot.wiki](https://nanobot.wiki) | Official website (Multi-language docs) |
| [nanobot.club](http://nanobot.club/) | Community website |

## Quick Start

| Method | Command |
|--------|---------|
| **uv (Recommended)** | `uv tool install nanobot-ai` |
| **PyPI** | `pip install nanobot-ai` |
| **From Source** | `git clone https://github.com/HKUDS/nanobot.git && cd nanobot && pip install -e .` |

**Basic Commands:**
```bash
nanobot onboard    # Initialize configuration
nanobot agent      # Start CLI conversation
nanobot gateway    # Start gateway for chat channels
```

📁 **Detailed Tutorial**: [docs/TUTORIAL.md](docs/TUTORIAL.md) | [中文教程](docs/TUTORIAL_CN.md)

## LLM Providers

nanobot supports multiple LLM providers:

| Provider | Type | Notes |
|----------|------|-------|
| OpenRouter | API | Multiple models via single API |
| Anthropic | API | Claude models |
| OpenAI | API | GPT models |
| DeepSeek | API | DeepSeek models |
| Gemini | API | Google Gemini |
| Qwen / DashScope | API | Alibaba models |
| Moonshot | API | Kimi models |
| Groq | API | Fast inference |
| Custom Endpoint | API | OpenAI-compatible APIs |
| GitHub Copilot | OAuth | Via OAuth |
| OpenAI Codex | OAuth | Via OAuth |

📖 **Provider Configuration**: [Official README - Providers](https://github.com/HKUDS/nanobot#providers)

## Chat Channels

| Channel | Status | Notes |
|---------|--------|-------|
| Telegram | ✅ Stable | Recommended for beginners |
| Discord | ✅ Stable | Full support |
| Feishu (飞书) | ✅ Stable | Chinese enterprise IM |
| DingTalk (钉钉) | ✅ Stable | Chinese enterprise IM |
| WhatsApp | ✅ Stable | Requires Node.js bridge |
| Slack | ✅ Stable | Enterprise chat |
| Email | ✅ Stable | IMAP/SMTP |
| QQ | ✅ Stable | Via go-cqhttp |
| MoChat | ✅ Stable | Claw IM |

📖 **Channel Setup**: [Official README - Chat Apps](https://github.com/HKUDS/nanobot#-chat-apps)

## MCP Support

nanobot supports Model Context Protocol (MCP) for extending capabilities:

| Transport | Description |
|-----------|-------------|
| stdio | Local MCP servers via standard I/O |
| HTTP | Remote MCP servers via HTTP |
| SSE | Server-Sent Events for real-time streaming |

📖 **MCP Configuration**: [Official README - MCP](https://github.com/HKUDS/nanobot#mcp-model-context-protocol)

## Deployment

| Method | Description |
|--------|-------------|
| [Docker](https://github.com/HKUDS/nanobot#-docker) | Official Docker support |
| [Docker Compose](https://github.com/HKUDS/nanobot#-docker) | One-click deployment |
| [Zeabur Template](https://zeabur.com/templates/5XVJX8) | One-click cloud deployment |
| [Render Template](https://github.com/render-examples/nanobot-render) | One-click Render deploy template |
| [nanobot-docker (maruf009sultan)](https://github.com/maruf009sultan/nanobot-docker) | ⭐ 17 — Easy non-interactive Docker deployment for nanobot (unofficial) |
| [Free-Cloud-AI-Agent](https://github.com/Ahmadkhaled11/Free-Cloud-AI-Agent) | ⭐ 19 — Self-hosted Nanobot workspace with multi-provider AI gateway, shared key pools, and browser UI (Docker Compose) |
| [HostYourBot](https://hostyourbot.com/agents/nanobot/) | Paid managed hosting (closed source): installs nanobot on a private server of your own, with Telegram, Discord and WhatsApp; bring your own model key; from $8.99/month |

## Skills & Plugins

| Project | Stars | Status | Description |
|---------|-------|--------|-------------|
| [nanobot-llm-wiki](https://github.com/yu-xin-c/nanobot-llm-wiki) | ⭐ 13 | ✅ Active | LLM Wiki long-term memory plugin for NanoBot |
| [nanobot-hindsight-memory](https://github.com/bmtrnavsky/nanobot-hindsight-memory-and-skill-review) | ⭐ 1 | ✅ Active | Hindsight memory plugin (governed Recall/Retain) + nightly self-improving skill review |

### Official Skills

| Skill | Description | Status |
|-------|-------------|--------|
| [memory](https://github.com/HKUDS/nanobot/tree/main/nanobot/skills/memory) | Long-term memory system | Built-in |
| [cron](https://github.com/HKUDS/nanobot/tree/main/nanobot/skills/cron) | Scheduled tasks | Built-in |
| [weather](https://github.com/HKUDS/nanobot/tree/main/nanobot/skills/weather) | Weather forecasts | Built-in |
| [clawhub](https://github.com/HKUDS/nanobot/tree/main/nanobot/skills/clawhub) | Skill registry search | Built-in |
| [skill-creator](https://github.com/HKUDS/nanobot/tree/main/nanobot/skills/skill-creator) | Create custom skills | Built-in |

### Community Skills

| Skill | Author | Status | Description |
|-------|--------|--------|-------------|
| [jina-search-skill](https://github.com/billLiao/jina-search-skill) | billLiao | 🪦 Unmaintained | Jina.ai web search and page reading |
| [bark-push-skills](https://github.com/billLiao/bark-push-skills) | billLiao | ✅ Active | iOS push notifications |
| [nanobot-skills](https://github.com/ruslanstarikov/nanobot-skills) | ruslanstarikov | 🪦 Unmaintained | Custom skills collection |
| [nanobot-skills](https://github.com/LogicIncZo/nanobot-skills) | LogicIncZo | ✅ Active | github-watcher, youtube-recommender |
| [nanobot-channel-weixin](https://github.com/0xlucac/nanobot-channel-weixin) | 0xlucac | 🪦 Unmaintained | Personal WeChat channel plugin (via iLink Bot API) |
| [imba-agent](https://github.com/IMBAwallet/agent-mcp) | IMBAwallet | ✅ Active | MIT Agent Skill and hosted MCP servers (keyless docs + Ed25519 prepaid spend, zero crypto-withdrawal endpoints) for virtual Visa/Mastercard cards, 150+ country travel eSIMs, and 20,000+ gift cards |

### Skill Registry

| Platform | Description |
|----------|-------------|
| [ClawHub](https://clawhub.ai/) | Official skill registry for discovering and installing skills |

## Ecosystem Projects

| Project | Stars | Status | Description |
|---------|-------|--------|-------------|
| [nanobot](https://github.com/obot-platform/nanobot) | ⭐ 1.4k | 🗄️ Archived | Build MCP Agents — same-name project (MCP agent framework), unrelated to HKUDS/nanobot |
| [NanoResearch](https://github.com/OpenRaiser/NanoResearch) | ⭐ 1.3k | ✅ Active | 🦞+🔬 Autonomous AI Research Assistant powered by nanobot |
| [TinyClaw (warengonzaga)](https://github.com/warengonzaga/tinyclaw) | ⭐ 302 | ✅ Active | The original Tiny Claw as your personal autonomous AI companion |
| [OpenLegion](https://github.com/openlegion-ai/openlegion) | ⭐ 132 | ✅ Active | Secure autonomous AI agent fleet platform — Docker-isolated, multi-provider |
| [MultiUserClaw](https://github.com/johnson7788/MultiUserClaw) | ⭐ 328 | ✅ Active | Multi-user support for OpenClaw/NanoBot |
| [NanoBot](https://github.com/fumiama/NanoBot) | ⭐ 59 | 🪦 Unmaintained | ZeroBot-style QQ channel/group bot framework |
| [FastSkills](https://github.com/matthewlee0102/FastSkills) | ⭐ 16 | 🪦 Unmaintained | MCP server that brings Agent Skills to any MCP-compatible agent |
| [nanobot-custom](https://github.com/deeeeeeeeap/nanobot-custom) | ⭐ 65 | 🪦 Unmaintained | Personal AI assistant based on nanobot — supports MiniMax, Gemini multi-model switching |
| [MoChat](https://github.com/HKUDS/MoChat) | ⭐ 231 | 🪦 Unmaintained | Claw IM client, nanobot channel support |
| [ClawWork](https://github.com/HKUDS/ClawWork) | ⭐ 8.6k | 🪦 Unmaintained | OpenClaw/Nanobot integration |
| [ClawTeam](https://github.com/HKUDS/ClawTeam) | ⭐ 5.6k | 🪦 Unmaintained | Agent swarm intelligence — orchestrates Claude Code/Codex/OpenClaw/nanobot CLI agents as teams |
| [ClawTeam-OpenClaw](https://github.com/win4r/ClawTeam-OpenClaw) | ⭐ 1.5k | ✅ Active | ClawTeam fork fully adapted for OpenClaw — multi-agent swarm coordination with OpenClaw as the default agent (supports nanobot) |
| [SwarmClaw](https://github.com/swarmclawai/swarmclaw) | ⭐ 727 | ✅ Active | Multi-agent swarm coordination |
| [Ferrum Bot](https://github.com/lispking/ferrum-bot) | ⭐ 25 | 🪦 Unmaintained | Rust-based AI agent framework |
| [GeneClaw](https://github.com/Clawland-AI/Geneclaw) | ⭐ 48 | 🪦 Unmaintained | Self-evolving AI agent framework with 5-layer safety gateway |
| [TinyClaw (D-Sketon)](https://github.com/D-Sketon/tinyclaw) | ⭐ 3 | 🪦 Unmaintained | Lightweight agent framework based on nanobot |
| [nanobot-web-console](https://github.com/tankyhsu/nanobot-web-console) | ⭐ 13 | 🪦 Unmaintained | Single-file Web console with real-time streaming chat |
| [nanobot-setup](https://github.com/volkergrabbe/nanobot-setup) | ⭐ 2 | 🪦 Unmaintained | Automated installation script (Docker + Redis + Qdrant) |
| [NanoBot-Android](https://github.com/AbuZar-Ansarii/NanoBot-Android) | ⭐ 43 | 🪦 Unmaintained | Personal AI assistant for Android — nanobot-inspired |
| [OSA](https://github.com/Miosa-osa/OSA) | ⭐ 82 | ✅ Active | Optimal System Agent — maximizes signal extraction |
| [ByeByeClaw](https://github.com/wanikua/byebyeclaw) | ⭐ 74 | 🪦 Unmaintained | One command to uninstall ALL Claw-family AI agents. Zero residual files |
| [NanoClaw](https://github.com/nanocoai/nanoclaw) | ⭐ 31.3k | ✅ Active | Lightweight alternative to OpenClaw — runs in containers, connects to WhatsApp, Telegram, Slack, Discord, Gmail |
| [nanobot-study](https://github.com/WangyiNTU/nanobot-study) | ⭐ 18 | 🪦 Unmaintained | Master AI Agent Assistant in 3 Days — guided study plan |
| [nanobot-viking](https://github.com/tankyhsu/nanobot-viking) | ⭐ 10 | 🪦 Unmaintained | OpenViking knowledge base integration — RAG, semantic search, vector embeddings |
| [nanobot-teams](https://github.com/hyokyunAn/nanobot_teams) | ⭐ 0 | 🪦 Unmaintained | Manage multiple AI agent teams collaborating in isolated workspaces |
| [nanobot-feishu-specialized](https://github.com/Wuuu-uu/nanobot-feishu-specilized) | ⭐ 71 | 🪦 Unmaintained | Feishu-specific version with enhanced features |
| [LemonClaw](https://github.com/hedging8563/lemonclaw) | ⭐ 1 | 🪦 Unmaintained | AI Agent Platform (MIT, fork of nanobot) |
| [nanobot-docker (ciri)](https://github.com/ciri/nanobot-docker) | ⭐ 6 | 🪦 Unmaintained | Dockerized setup for nanobot |
| [nanobot-webui (Good0007)](https://github.com/Good0007/nanobot-webui) | ⭐ 146 | ✅ Active | A self-hosted web management panel for nanobot-ai |
| [nanobot-task-pipeline](https://github.com/Minggnim-jpg/nanobot-task-pipeline) | ⭐ 14 | ✅ Active | Automated task pipeline powered by nanobot & Claude Code — multi-stage workflow with heartbeat scheduler |
| [nanobot-searxng-search](https://github.com/SJK-py/nanobot-searxng-search) | ⭐ 4 | 🪦 Unmaintained | SearXNG search skill for Nanobot — self-hosted search integration |
| [nanobot-a2a-proxy](https://github.com/450home/nanobot-a2a-proxy) | ⭐ 1 | 🪦 Unmaintained | A2A Proxy for nanobot agent communication |
| [nanobot-ts](https://github.com/rzx007/nanobot-ts) | ⭐ 14 | 🪦 Unmaintained | TypeScript version of nanobot — ultra-lightweight personal AI assistant framework |
| [nanobot-hass](https://github.com/licheng5625/nanobot-hass) | ⭐ 2 | 🪦 Unmaintained | Home Assistant custom component for nanobot conversation agent |
| [nanobot-on-rpi](https://github.com/msaltnet/nanobot-on-rpi) | ⭐ 0 | 🪦 Unmaintained | Recipe for running nanobot on Raspberry Pi |
| [NanoMate](https://github.com/shenmintao/NanoMate) | ⭐ 87 | ✅ Active | nanobot × SillyTavern, with Companion Mode |
| [ShibaClaw](https://github.com/RikyZ90/ShibaClaw) | ⭐ 85 | ✅ Active | Self-hosted AI assistant framework — Multi-channel (Telegram, Discord, Slack), parallel agents, MCP support, WebUI with OAuth |
| [clawos](https://github.com/mrytsr/clawos) | ⭐ 18 | 🪦 Unmaintained | Linux Panel supporting openclaw, nanobot, picoclaw, nullclaw |
| [Finclaw](https://github.com/martinpmm/Finclaw) | ⭐ 12 | 🪦 Unmaintained | Proactive Finance assistant built on nanobot |
| [smith](https://github.com/vseplet/smith) | ⭐ 9 | 🪦 Unmaintained | Hackable skinny Clawdbot for Telegram |
| [Claude-Zeroclaw](https://github.com/vaskesvo5321/Claude-Zeroclaw) | ⭐ 7 | ✅ Active | Lightweight daemon — turns Claude Code into a task scheduler & Telegram assistant |
| [KnowAct](https://github.com/HITsz-TMG/KnowAct) | ⭐ 482 | ✅ Active | Recursive Self-Improvement Personal Assistant built on nanobot |
| [Syll](https://github.com/THU-SAGE/syll) | ⭐ 384 | 🪦 Unmaintained | Self-hosted companion runtime (nanobot fork) — web UI, chat channels, proactive rituals, markdown skills |
| [weavbot](https://github.com/yankeguo-deprecated/weavbot) | ⭐ 9 | ✅ Active | Hard fork of nanobot with significant optimizations — interactive onboarding, WeChat channel support |
| [Galyarder Agent](https://github.com/galyarderlabs/galyarder-agent) | ⭐ 10 | ✅ Active | Experimental agent runtime derived from nanobot — persistent memory, multi-channel presence (WhatsApp/Telegram/Discord/Email/CLI) |
| [job-hunting-workbench](https://github.com/Egcoo/job-hunting-workbench) | ⭐ 22 | ✅ Active | AI job-hunting prep workbench built on nanobot — resume management, job screenshot recognition, resource-grounded chat, prep task tracking |
| [Saba](https://github.com/mikilezen/saba) | ⭐ 12 | ✅ Active | Self-hosted AI assistant built on the nanobot runtime — WebUI/TUI, Telegram/WhatsApp channels, approval-gated tools, local memory |

## Desktop & GUI

| Project | Stars | Status | Description |
|---------|-------|--------|-------------|
| [nanobot-desktop](https://github.com/EvannZhongg/nanobot-desktop) | ⭐ 53 | 🪦 Unmaintained | Tauri + React desktop client |
| [nanobot-webui (codemo1991)](https://github.com/codemo1991/nanobot-webui) | ⭐ 30 | 🪦 Unmaintained | Web UI with visual configuration & knowledge management |
| [nanoBot-ui](https://github.com/qq695500710-ui/nanoBot-ui) | ⭐ 164 | 🪦 Unmaintained | Plug-and-play nanobot UI — ready to use on Windows 10+ |
| [huanzhen-secretary](https://github.com/kuhua7902-debug/huanzhen-secretary) | ⭐ 19 | ✅ Active | Windows desktop AI secretary based on nanobot |
| [Collie](https://github.com/FoxRick/Collie) | ⭐ 11 | ✅ Active | Local-first, chat-first AI assistant for Windows — built on nanobot |

## Language Ports

| Project | Stars | Status | Description |
|---------|-------|--------|-------------|
| [NanoBot.net](https://github.com/lepollo/NanoBot.net) | ⭐ 13 | 🪦 Unmaintained | .NET 10 port |
| [nanobot-rs (open-vibe)](https://github.com/open-vibe/nanobot-rs) | ⭐ 10 | 🪦 Unmaintained | Rust port |
| [sharpclaw](https://github.com/imxcstar/sharpclaw) | ⭐ 24 | 🪦 Unmaintained | AI agent with long-term memory (.NET 10) |
| [maxclaw](https://github.com/Lichas/maxclaw) | ⭐ 230 | 🪦 Unmaintained | Ultra-Lightweight AI Assistant in Go |
| [agent-diva](https://github.com/ProjectViVy/agent-diva) | ⭐ 68 | ✅ Active | Next Gen AI Agent (nanobot-rs-pro, Rust) |
| [MetalClaw](https://github.com/JunSuzuki1973/MetalClaw) | ⭐ 2 | 🪦 Unmaintained | Personalized AI assistant fork |
| [nano-claw](https://github.com/hustcc/nano-claw) | ⭐ 69 | 🪦 Unmaintained | 🦞 Claw is a personal AI assistant you run on your own devices, but nano (TypeScript) |
| [nanobot-golang](https://github.com/ajiany/nanobot-golang) | ⭐ 0 | 🪦 Unmaintained | Lightweight, data-driven AI assistant framework in Go. 18+ LLM providers, 9 chat channels, MCP tools |
| [nanobot-go](https://github.com/cuichuankai/nanobot-go) | ⭐ 8 | 🪦 Unmaintained | Go implementation of nanobot |
| [mini_nanobot](https://github.com/mu-xi-mu-xi/mini_nanobot) | ⭐ 12 | 🪦 Unmaintained | Lightweight LLM Agent framework for learning |
| [PP-Claw](https://github.com/yangkun19921001/PP-Claw) | ⭐ 39 | 🪦 Unmaintained | Go version of nanobot |
| [nanobot-eino](https://github.com/iamclancyliang/nanobot-eino) | ⭐ 44 | 🪦 Unmaintained | AI Agent in Go based on Cloudwego Eino framework |
| [Krill.jl](https://github.com/whanyu1212/Krill.jl) | ⭐ 29 | 🪦 Unmaintained | Lightweight nanobot/OpenClaw variant in pure Julia |
| [nanobot-rs (yjhmelody)](https://github.com/yjhmelody/nanobot-rs) | ⭐ 16 | ✅ Active | Minimal openclaw-like AI agent in Rust |

## Integrations

| Project | Stars | Status | Description |
|---------|-------|--------|-------------|
| [NanoBot-Plugin](https://github.com/FloatTech/NanoBot-Plugin) | ⭐ 104 | 🪦 Unmaintained | QQ bot plugin collection |
| [agentclub](https://github.com/dantezhu/agentclub) | ⭐ 6 | 🪦 Unmaintained | Open-source chat server for humans & AI agents — with Nanobot channels |
| [Nanobot-Feishu](https://github.com/auenger/Nanobot-Feishu) | ⭐ 13 | 🪦 Unmaintained | Nanobot + GLM + Feishu integration |
| [Codex-Listener](https://github.com/TalexCK/Codex-Listener) | ⭐ 15 | 🪦 Unmaintained | Codex Listener that helps agents like nanobot use Codex |

## Tutorials

| Resource | Language | Type |
|----------|----------|------|
| [Tutorial (EN)](docs/TUTORIAL.md) | English | Complete guide |
| [教程 (中文)](docs/TUTORIAL_CN.md) | 中文 | 完整教程 |
| [DataCamp Tutorial](https://www.datacamp.com/tutorial/nanobot-tutorial) | English | Third-party tutorial |
| [YouTube Demo](https://www.youtube.com/watch?v=AKxiKb42Cqk) | English | Ollama + Telegram setup |
| [Medium Architecture](https://jinlow.medium.com/nanobot-architecture-teardown-4-000-lines-achieving-openclaw-capability-3f242113ccbc) | English | Architecture deep-dive |
| [nanobot-learn](https://github.com/WOWCharlotte/nanobot-learn) | 中文 | Learn Nanobot Design Principles in 7 Days |
| [byte-of-nanobot](https://github.com/sine-io/byte-of-nanobot) | 中文 | 面向零基础用户的 nanobot 教程，从"能跑"到"懂原理" |
| [agent-tutor](https://github.com/ywz456/agent-tutor) | 中文 | 从 0 到 1 搭建生产级 AI Agent 实战教程 |
| [how-ai-agents-remember](https://github.com/breath57/how-ai-agents-remember) | 中/EN | 源码级逆向工程 nanobot 等 Agent 记忆系统 — 架构图、数据模型、检索管线 |
| [learn-nanobot](https://github.com/bcefghj/learn-nanobot) | 中文 | nanobot 面试学习指南 — 17章深度教程、134道八股文、哆啦A梦漫画图解 |
| [agent-unpacked](https://github.com/yu-xin-c/agent-unpacked) | 中文 | Agent 源码拆解教程：DSH、PI Agent 与 nanobot |

## Security

> ⚠️ **Important**: Read the [Security Policy](https://github.com/HKUDS/nanobot/blob/main/SECURITY.md) before production deployment.

**Key Security Practices:**

| Practice | Description |
|----------|-------------|
| API Key Management | Never commit to repo; set `chmod 600 ~/.nanobot/config.json` |
| Channel Access Control | Configure `allowFrom` whitelist in production |
| Workspace Restriction | Set `tools.restrictToWorkspace=true` |
| Command Execution | Run with restricted user; enable audit logs |
| Dependency Security | Run `pip-audit` / `npm audit` regularly |

## Community

| Platform | Link |
|----------|------|
| GitHub Discussions | [github.com/HKUDS/nanobot/discussions](https://github.com/HKUDS/nanobot/discussions) |
| Discord | [discord.gg/MnCvHqpUGB](https://discord.gg/MnCvHqpUGB) |
| WeChat / Feishu | See [COMMUNICATION.md](https://github.com/HKUDS/nanobot/blob/main/COMMUNICATION.md) |

## Contributing

Contributions are welcome! Please read the [Contributing Guidelines](CONTRIBUTING.md) before submitting a PR.

**Guidelines:**
- Only add verifiable links
- Include a brief description for each resource
- Mark third-party content clearly
- Check link availability regularly

---

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work.
