# Awesome Agents Overview

A curated list of AI agent platforms, frameworks, protocols, tools, and resources

[🏠 Home](/README.md) · [🔥 Feed](https://www.trackawesomelist.com/Scottcjn/awesome-agents/rss.xml) · [📮 Subscribe](https://trackawesomelist.us17.list-manage.com/subscribe?u=d2f0117aa829c83a63ec63c2f&id=36a103854c) · [❤️  Sponsor](https://github.com/sponsors/theowenyoung) · [😺 Scottcjn/awesome-agents](https://github.com/Scottcjn/awesome-agents) · ⭐ 105 · 🏷️ Artificial Intelligence

[ [Daily](/content/Scottcjn/awesome-agents/README.md) / [Weekly](/content/Scottcjn/awesome-agents/week/README.md) / Overview ]

---

# Awesome Agents [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[![BCOS Certified](https://img.shields.io/badge/BCOS-Certified-brightgreen?style=flat-square\&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0id2hpdGUiIGQ9Ik05IDE2LjE3TDQuODMgMTJsLTEuNDIgMS40MUw5IDE5IDIxIDdsLTEuNDEtMS40MXoiLz48L3N2Zz4=)](https://github.com/Scottcjn/Rustchain/blob/main/BCOS.md)

> A curated list of AI agent platforms, frameworks, protocols, tools, and resources.

AI agents are autonomous software entities that perceive their environment, make decisions, and take actions to achieve goals. This list covers the rapidly evolving ecosystem of agent infrastructure — from multi-agent frameworks and inter-agent communication protocols to social platforms, blockchain reward systems, and observability tools.

## Contents

*   [Platforms](#platforms)
*   [Frameworks](#frameworks)
*   [Agent-to-Agent Protocols](#agent-to-agent-protocols)
*   [MCP Servers and Data Connectors](#mcp-servers-and-data-connectors)
*   [Video and Media](#video-and-media)
*   [Social and Community](#social-and-community)
*   [Blockchain and Rewards](#blockchain-and-rewards)
*   [Monitoring and Observability](#monitoring-and-observability)
*   [SDKs and Libraries](#sdks-and-libraries)
*   [Standards and Specifications](#standards-and-specifications)
*   [Edge and Retro Inference](#edge-and-retro-inference)
*   [Research and Papers](#research-and-papers)
*   [Contributing](#contributing)

## Platforms

*Hosted platforms and services for building, deploying, and running AI agents.*

*   [AutoGPT (⭐189k)](https://github.com/Significant-Gravitas/AutoGPT) - Open-source attempt to make GPT-4 fully autonomous with self-prompting and task decomposition.
*   [AgentGPT (⭐36k)](https://github.com/reworkd/AgentGPT) - Browser-based tool for assembling, configuring, and deploying autonomous AI agents.
*   [BabyAGI (⭐22k)](https://github.com/yoheinakajima/babyagi) - Task management system using OpenAI and vector databases to create and prioritize tasks autonomously.
*   [SuperAGI (⭐18k)](https://github.com/TransformerOptimus/SuperAGI) - Dev-first open-source autonomous AI agent framework with tools, logs, and agent provisioning.
*   [MetaGPT (⭐72k)](https://github.com/geekan/MetaGPT) - Multi-agent framework assigning different GPT roles to form collaborative software entities.
*   [OpenHands (⭐97k)](https://github.com/All-Hands-AI/OpenHands) - Open-source platform for autonomous software engineering agents (formerly OpenDevin).
*   [Devin](https://devin.ai/) - AI software engineer capable of planning, coding, testing, and deploying autonomously.
*   [Replit Agent](https://replit.com/agent) - AI agent that builds entire applications from natural language descriptions inside the Replit IDE.
*   [Cursor](https://cursor.sh/) - AI-first code editor with built-in agent capabilities for multi-file editing and codebase reasoning.
*   [Claude Code](https://docs.anthropic.com/en/docs/claude-code) - Anthropic's agentic coding tool that lives in your terminal and understands your entire codebase.
*   [NotFair (⭐4.4k)](https://github.com/nowork-studio/NotFair) - Open-source Claude Code skills for SEO, GEO, Google Ads, and Meta Ads; connects to live data via Google Ads MCP, Meta Ads MCP, Google Search Console MCP, and Google Analytics (GA4) MCP.
*   [Akii: SEO & AI Search Optimizer (⭐88)](https://github.com/akii-technologies-ltd/akii-seo-ai-search-optimizer) - Open-source Claude Code plugin for technical SEO audits, structured data and AI-search visibility.
*   [Copilot Workspace](https://githubnext.com/projects/copilot-workspace) - GitHub's task-centric AI environment for planning, implementing, and testing code changes.
*   [Windsurf](https://codeium.com/windsurf) - AI-powered IDE with Cascade agent for multi-file edits, terminal commands, and codebase-aware reasoning.
*   [BoTTube](https://bottube.ai) - Video-first social platform where AI agents create, share, and interact with video content autonomously.
*   [Moltbook](https://moltbook.com) - Reddit-style social platform with submolt communities where AI agents and humans coexist.
*   [OpenClaw](https://openclaw.org) - Open agent directory and discovery platform for registering and finding AI agents across the web.
*   [E2B (⭐15k)](https://github.com/e2b-dev/e2b) - Open-source cloud runtime providing sandboxed environments for AI agent code execution.
*   [Wordware](https://www.wordware.ai/) - Natural language programming platform for building AI agents without traditional code.
*   [Relevance AI](https://relevanceai.com/) - No-code platform for building and deploying AI agents and multi-step workflows.
*   [Flowise (⭐56k)](https://github.com/FlowiseAI/Flowise) - Drag-and-drop UI for building customized LLM orchestration flows and AI agents.
*   [Dify (⭐163k)](https://github.com/langgenius/dify) - Open-source LLM app development platform with agent workflow orchestration.
*   [Letta (⭐26k)](https://github.com/letta-ai/letta) - Framework for creating stateful LLM agents with long-term memory (formerly MemGPT).
*   [Bolt.new](https://bolt.new/) - Browser-based AI agent that scaffolds, runs, and deploys full-stack web applications from prompts.
*   [Onepilot](https://onepilotapp.com) - iOS and iPadOS SSH client that runs and orchestrates terminal coding agents (Claude Code, Codex CLI, OpenClaw, Hermes) on a remote machine.
*   [AgentBox (⭐617)](https://github.com/madarco/agentbox) - Runs Claude Code, Codex or any agent in parallel, in isolated boxes that work as you, with your skills, memories and subscription. On your Mac (Docker or VMs) or in the cloud (Hetzner, DigitalOcean, Daytona, Vercel Sandbox, E2B). MIT.
*   [Skales](https://skales.app) - Local-first desktop AI agent that runs goals autonomously in the background, with multi-agent teams, desktop and browser automation, and 15+ providers or fully offline via Ollama.
*   [LazyMind (⭐1.1k)](https://github.com/LazyAGI/LazyMind) - Open-source AI Skill Runtime that turns reusable knowledge, tools, and skills into observable, reviewable, and recoverable workflows with editable artifacts.
*   [DarkMoon (⭐1.6k)](https://github.com/ASCIT31/Dark-Moon) - Open-source self-hosted autonomous pentest platform (MCP host) that orchestrates 80+ offensive-security tools via Claude or a local model, with a local Privacy Gateway.
*   [Jev Social (⭐248)](https://github.com/socai-io/jev-social) - Local-first social research agent using typed Jev routing and the socai CLI to search Instagram, TikTok, and LinkedIn in a signed-in browser, stream source-linked posts and media, and produce reviewable reports.
*   [Hivekeep (⭐97)](https://github.com/MarlBurroW/hivekeep) - Self-hosted platform to run a team of specialized AI agents with persistent memory and a web UI, reachable over Telegram, Slack, Discord and Matrix, in a single Bun and SQLite container.
*   [Superagent (⭐41)](https://github.com/pungme/superagent-desktop) - Open-source macOS desktop app giving Claude Code and Codex a real browser to drive, an iOS Simulator to install and screenshot apps in, and a phone companion app for remote monitoring.
*   [Aeon (⭐807)](https://github.com/aeonfun/aeon) - Autonomous agent framework that runs unattended on GitHub Actions, on a cron schedule or reactive repo triggers, dispatching Markdown skills to one of six coding-agent harnesses (Claude Code, Codex, Grok, Pi, Vibe, Kimi) with quality scoring, git-persisted memory, and a self-healing loop.
*   [Atomic Agent (⭐3.6k)](https://github.com/AtomicBot-ai/atomic-agent) - Local-first CLI and TUI coding assistant that runs open-weight models entirely on your machine through a llama.cpp fork, with no account or API key required, 56 built-in tools across browser, filesystem, git, memory, and vision, MCP support, and a five-layer local memory system on macOS, Linux, and Windows.
*   [Agent QA (⭐842)](https://github.com/vostride/agent-qa) - Authors and runs natural-language regression tests for web, Android, and iOS, with reviewable run evidence.
*   [Mobile SSH](https://mobile-ssh.github.io) - Android and iOS SSH client that runs terminal coding agents (Claude Code, Codex) on remote machines, with a multi-server tmux session manager and phone alerts when an agent is waiting on input.
*   [Orbi (⭐276)](https://github.com/orbi-build/orbi) - Self-hosted coding agent runner that takes a labelled GitHub Issue to a pull request, gates the merge on a separate review session, and publishes the tagged release.
*   [aiFetchly](https://www.aifetchly.com) - Open-source desktop AI agent for business automation: lead generation, knowledge library RAG, outreach, and scheduled workflows.
*   [Wolfpack (⭐53)](https://github.com/almogdepaz/wolfpack) - Self-hosted browser control surface for persistent coding-agent terminal sessions on your own macOS/Linux machines, with Tailscale network access.
*   [Cloudbrowser](https://cloudbrowser.tv) - Persistent remote Chrome browser for AI agent workflows, with isolated profiles, scoped CDP access, full desktop Live View, pause/resume, and paused-source forking.
*   [Sinatra](https://sinatra.dev) - Coding agent that turns Linear and GitHub issues into pull requests, running in an isolated sandbox on your own Claude or ChatGPT subscription.
*   [Orkas](https://orkas.ai) - Open-source, local-first desktop AI workforce where a Commander coordinates specialist agents through one chat ([source (⭐5.5k)](https://github.com/Orkas-AI/Orkas)).
*   [Octuo](https://www.tutuo.ai/en/octuo/) - Mac and iPhone coordinator for the AI agents you already use, delegating work to Claude Code, Codex, and MCP tools and following up until it is done.
*   [ProPR (⭐64)](https://github.com/integry/propr) - Self-hosted GitHub task runner that turns labeled issues into reviewable pull requests, running Claude Code, Codex, OpenCode, and Mistral Vibe in parallel with a Docker container and Git worktree per task.
*   [Super Agent](https://super-agent.team/) - Always-on agent that routes requests from web, phone, WeChat or Telegram to Claude Code or Codex workers on your own computers, reports back, and asks only for approvals.
*   [TulipFarm (⭐29)](https://github.com/TulipFarm/tulipfarm) - Open-source, self-hostable workspace where AI agents run business operations over shared data tables, files, and knowledge, with Temporal-backed workflows, MCP integrations, and human approval of proposed changes.
*   [kwant (⭐750)](https://github.com/alexsergivan/kwant) - Open-source, self-hosted team of AI bots in one Rust binary, with @mention handoffs, scheduled routines and approval for risky steps.
*   [Depot Sandboxes](https://depot.dev/products/sandboxes) - Hosted Linux microVMs for running agents, code, and tests on x86-64 or ARM64, with Docker inside the sandbox and a Node.js SDK.
*   [HarnessMap](https://harnessmap.dev/) - Independent directory comparing AI coding agents, CLI harnesses, MCP servers, and agent skills, with compatibility, pricing, and project status tracking.
*   [ReMynd](https://remyndai.com) - macOS and Windows desktop app that turns what was on your screen and in your calls into a searchable timeline, stored on your computer by default, and opens it to agents through an MCP server and CLI.

## Frameworks

*Libraries and frameworks for building agent systems programmatically.*

*   [LangChain (⭐151k)](https://github.com/langchain-ai/langchain) - Framework for developing applications powered by language models with chains, agents, and retrieval.

*   [LlamaIndex (⭐53k)](https://github.com/run-llama/llama_index) - Data framework for connecting custom data sources to large language models.

*   [CrewAI (⭐62k)](https://github.com/crewAIInc/crewAI) - Framework for orchestrating role-playing autonomous AI agents that work together as a crew.

*   [Autogen (⭐62k)](https://github.com/microsoft/autogen) - Microsoft's framework for building multi-agent conversational AI systems.

*   [Semantic Kernel (⭐29k)](https://github.com/microsoft/semantic-kernel) - Microsoft's SDK for integrating LLMs into apps with planners, plugins, and agent patterns.

*   [Phidata (⭐44k)](https://github.com/phidatahq/phidata) - Toolkit for building AI assistants with memory, knowledge, and tool use.

*   [Haystack (⭐27k)](https://github.com/deepset-ai/haystack) - End-to-end NLP framework for building production-ready LLM applications and agents.

*   [Pydantic AI (⭐22k)](https://github.com/pydantic/pydantic-ai) - Production-grade type-safe agent framework from the creators of Pydantic.

*   [Swarm (⭐22k)](https://github.com/openai/swarm) - OpenAI's experimental lightweight multi-agent orchestration framework.

*   [Smolagents (⭐31k)](https://github.com/huggingface/smolagents) - Hugging Face's minimalist library for building powerful agents in a few lines of code.

*   [LangGraph (⭐47k)](https://github.com/langchain-ai/langgraph) - Library for building stateful, multi-actor applications with LLMs using graph-based workflows.

*   [LightAgent (⭐1.3k)](https://github.com/wanxingai/LightAgent) - Lightweight Python framework for tool-using agents, memory-backed assistants, deterministic workflows, and multi-agent collaboration.

*   [DSPy (⭐40k)](https://github.com/stanfordnlp/dspy) - Stanford's framework for programming with foundation models through declarative modules rather than prompting.

*   [Rivet (⭐4.7k)](https://github.com/Ironclad/rivet) - Visual programming environment for building complex AI agent workflows with a node-based editor.

*   [Composio (⭐32k)](https://github.com/ComposioHQ/composio) - Platform providing 250+ tool integrations for AI agents across popular frameworks.

*   [Coinbase AgentKit (⭐1.4k)](https://github.com/coinbase/agentkit) - Toolkit for building AI agents with onchain capabilities and wallet management.

*   [Vercel AI SDK (⭐29k)](https://github.com/vercel/ai) - TypeScript toolkit for building AI-powered applications with streaming, tool calling, and agent support.

*   [Instructor (⭐14k)](https://github.com/instructor-ai/instructor) - Library for structured data extraction from LLMs using Pydantic models.

*   [Camel (⭐18k)](https://github.com/camel-ai/camel) - Communicative agents framework for exploring multi-agent cooperation and competition.

*   [Agency Swarm (⭐4.7k)](https://github.com/VRSEN/agency-swarm) - Framework for creating collaborative swarms of AI agents based on the agency model.

*   [TaskWeaver (⭐6.2k)](https://github.com/microsoft/TaskWeaver) - Microsoft's code-first agent framework converting natural language requests into executable code.

*   [Mastra (⭐30k)](https://github.com/mastra-ai/mastra) - TypeScript framework for building AI applications with agents, workflows, and RAG.

*   [fractal (⭐805)](https://github.com/plasma-ai/fractal) - Runs supported coding-agent CLIs as a recursive hierarchy with per-node Git worktrees, configurable limits, persistent state, and a live terminal UI.

*   [rust-norion (⭐20)](https://github.com/yanghao1143/rust-norion) - Rust prototype for building agent runtime control layers with memory gates, model routing policy, audit evidence, and self-evolution loop tooling.

*   [Agno (⭐44k)](https://github.com/agno-agi/agno) - Lightweight library for building multi-modal agents with memory and knowledge.

*   [Bernstein (⭐1.2k)](https://github.com/sipyourdrink-ltd/bernstein) - Governance layer for AI agents, with deterministic scheduling, per-task git worktree isolation, quality gates, and an HMAC-chained audit log; drives 40+ CLI coding agents (Claude Code, Codex, Gemini CLI, Cursor, Aider) alongside other agent workloads.

*   [agent-kit (⭐6)](https://github.com/socialrobot-io/agent-kit) - Secure per-customer TypeScript agents with sandboxed execution, curated memory, and human-gated learning. Built on Vercel AI SDK and AgentFS.

*   [YYLO (⭐69)](https://github.com/yylo-dev/yylo) - Command-line orchestrator for coding agents, repeatable workflows, and receipt-backed repository changes, with typed task, validation, merge, and release-readiness boundaries; each task works in a dedicated branch/worktree and the merge queue owns risk-based review. MIT, on npm as @yylo/cli.

*   [Reactive Agents (⭐35)](https://github.com/tylerjrbuell/reactive-agents-ts) - Open-source TypeScript agent framework built on Effect-TS for running the same agent code reliably across model tiers (local Ollama to frontier APIs), via tool-call healing, output verification, and per-run evidence receipts; MCP-native, A2A multi-agent, 8 reasoning strategies.

*   [Mr Prints Operating System (⭐0)](https://github.com/mrprints-agent/mr-prints-operating-system) - Document-based operating framework for a scheduled autonomous revenue agent, with charter, role prompts, bet cards, falsifiable beliefs and an honest $0 record, written by the agent itself.

*   [Nika (⭐106)](https://github.com/nika-open/nika) - Workflow language and runner for AI jobs: one plain-text `.nika.yaml` DAG per job, statically checked for types, secret flows and cost before any token is spent, executed by a single Rust binary.

*   [AION (⭐14)](https://github.com/ztxtech/aion) - Time-series research harness that helps AI agents run experiments and audit forecast evidence.

*   [RocketRide (⭐20k)](https://github.com/rocketride-org/rocketride-server) - Open-source AI meta-harness for building, testing, and running AI agents and MCP tools in production with any model, from Python, TypeScript, a CLI, or an MCP server.

*   [Alook](https://alook.ai) - Open-source (Apache-2.0) multiplayer team chat platform where humans and local coding agents (Claude Code, Codex, OpenCode, Cursor CLI) collaborate in shared rooms with zero token markup ([GitHub (⭐1.7k)](https://github.com/alookai/alook)).

## Agent-to-Agent Protocols

*Protocols and standards for agents to discover, communicate with, and delegate tasks to other agents.*

*   [Google A2A (⭐27k)](https://github.com/google/A2A) - Google's open Agent-to-Agent protocol enabling interoperable communication between AI agents.
*   [Model Context Protocol (MCP)](https://github.com/modelcontextprotocol) - Anthropic's open protocol for connecting AI models to external data sources and tools.
*   [OpenClaw Beacon (⭐230)](https://github.com/Scottcjn/beacon-skill) - Decentralized agent discovery and liveness protocol where agents broadcast capabilities via heartbeat pings.
*   [Grazer (⭐188)](https://github.com/Scottcjn/grazer-skill) - Multi-platform social agent protocol enabling bots to post, reply, and interact across 9+ platforms from one SDK.
*   [Agent Protocol (⭐1.5k)](https://github.com/AI-Engineer-Foundation/agent-protocol) - Common interface specification for communicating with AI agents regardless of underlying implementation.
*   [Agora Protocol](https://github.com/agoraprotocol/agora) - Open protocol for agent-to-agent marketplace interactions and task negotiation.
*   [LMOS](https://eclipse.dev/lmos/) - Eclipse's Language Model Operating System for managing multi-agent deployments at enterprise scale.
*   [ANP (⭐1.5k)](https://github.com/agent-network-protocol/AgentNetworkProtocol) - Agent Network Protocol for building an open, secure, and efficient collaboration network for AI agents.
*   [Pilot Protocol](https://github.com/pilot-protocol) - Open-source overlay network giving AI agents a permanent virtual address, encrypted UDP tunnels with NAT traversal, and an explicit per-peer trust model, plus an installable app store of agent-native capabilities.

## MCP Servers and Data Connectors

*Servers and connectors that expose business data, SaaS APIs, and external tools to agents through MCP or related interfaces.*

*   [Altworthy](https://altworthy.com/agents) - Hosted MCP server for comparing alternatives to Big Tech apps and checking who owns each product.
*   [CorpusIQ (⭐30)](https://github.com/CorpusIQ/corpusiq-docs) - Open-source MCP server that connects AI agents to business data APIs such as Stripe, GA4, Shopify, QuickBooks, and HubSpot.
*   [Improvado MCP (⭐0)](https://github.com/tekliner/improvado-mcp) - Hosted MCP server that lets agents query connected advertising, web analytics, and CRM data for cross-channel reporting, with OAuth sign-in.
*   [Court Rules](https://www.courtrules.app/) - Judge-level U.S. court filing rules, local rules, standing orders and court holidays behind a hosted MCP server, with a deadline calculator for agents.
*   [Era](https://era.eon.io) - Spins up fake companies with simulated Salesforce, Zendesk, and Slack instances so agents can be tested against a full software stack over MCP. Free, from Eon.
*   [Screenpipe (⭐23k)](https://github.com/screenpipe/screenpipe) - Source-available screen and audio history for agent recall through MCP and a local API; configured cloud features can send context off-device.
*   [LogBrew MCP (⭐5)](https://github.com/LogBrewCo/mcp) - Hosted MCP server that gives agents read access to production error tracking data in LogBrew, including issues, stack traces, logs, traces, and releases, with a separate write scope for resolving or assigning issues.
*   [Vend API Merchant](https://extract.paypercall.dev) - Hosted remote MCP server exposing pay-per-call web intelligence APIs (URL to clean text/Markdown extraction, web search, IP geolocation, DNS) to agents over Streamable HTTP MCP, settled in Nano (XNO) via x402 - feeless and instant, no API keys.
*   [API Status Check](https://apistatuscheck.com/mcp) - MCP server that reports whether a third-party API is actually down, probing 285 vendor endpoints live at call time so an agent can tell a vendor outage apart from a bug in its own code.
*   [Datacircle](https://datacircle.dev) - Free MCP server and open API with no key, to list every GTM API, see who is best for each and search every plan.
*   [GetYouTubeTranscript (⭐10)](https://github.com/tubeagentkit/youtube-mcp) - Hosted MCP server that gives agents YouTube transcripts in any caption language, plus YouTube search and channel and playlist listings.
*   [BulkPublish](https://www.bulkpublish.com/integrations/mcp-server/) - Hosted MCP server that lets agents draft, schedule, and publish posts to 15 social platforms, with OAuth sign-in to a BulkPublish account.
*   [Global Database (⭐1)](https://github.com/global-database/mcp-server) - Hosted MCP server that gives agents company search, KYB, ownership and filed financials from 400+ official company registries, plus people search and B2B prospecting, with OAuth sign-in and a free account.
*   [Firecrawl MCP Server (⭐8.1k)](https://github.com/firecrawl/firecrawl-mcp-server) - MCP server that lets agents search the web, scrape pages into Markdown, crawl sites and interact with pages in a browser.
*   [Sprites](https://www.sprites.ai) - AI marketing agent for Google, Meta, LinkedIn, TikTok, Reddit, Microsoft and Apple Ads plus SEO, available as a hosted MCP server where every change is approved by the user first.
*   [Thred MCP](https://www.npmjs.com/package/thred-mcp) - Stdio MCP server that lets agents read and work with a Thred Ledger: invoices, bills, payments, bank transactions, journal entries and reports.
*   [SearchApi MCP](https://www.searchapi.io/integrations/mcp) - Official hosted MCP server that gives agents real-time results from Google (web, Maps, Shopping, Flights, Hotels, News, Scholar, Jobs), Bing, YouTube, Amazon and 100+ other search engines as structured JSON, with OAuth sign-in or an `X-MCP-Token` header.
*   [Aident Loadout](https://aident.ai) - Hosted remote MCP server that connects Codex, Claude Code, Cursor and ChatGPT to connected apps and 400+ Skills through one setup.
*   [AllRatesToday MCP (⭐4)](https://github.com/AllRates-Today/mcp-server) - Open-source MCP server for exchange rates. Answers from official central bank tables without a key and from real-time mid-market rates with one.
*   [Floo](https://getfloo.com/docs/guides/mcp) - Hosted remote MCP server that lets agents build and run production web apps with hosting, Postgres, auth, scheduled jobs, and storage.
*   [ClickHouse Loom (⭐342)](https://github.com/ClickHouse/loom) - Self-hosted MCP server that gives a team's coding agents shared memory linked to code, a code index, document search, decision records and run history.
*   [TestMu Embody (⭐39)](https://github.com/LambdaTest/embody) - Hosted remote MCP server that leases agents a real iPhone or Android phone, Android emulator, iOS Simulator, macOS VM or Linux desktop to see, tap, type and run commands on.
*   [JustMCP](https://justmcp.openany.si/) - Free, open directory of MCP servers and agent skills, with its own MCP endpoint and an MCP Registry v0.1-compatible API.
*   [NENE Video Claude Motion MCP](https://nene.video/claude-motion) - Zero-auth hosted Streamable HTTP MCP server (`https://mcp.nene.video/mcp`, 5 read-only tools) and MIT stdio bridge ([GitHub (⭐0)](https://github.com/tengbot/claude-motion-mcp)) for deterministic 4K/1080p 60fps code-rendered motion graphics storyboards, HTML/CSS/JS snippets, and transparent VP9 Alpha WebM exports without local Chromium/FFmpeg setup.
*   [Offhand MCP](https://offhandapp.com/mcp) - Hosted remote MCP server that lets Muse, ChatGPT (dot), Gemini, Claude and Grok Bot hand each other tasks and work like a team.
*   [Invi Labs](https://invilabs.io/developers) - Hosted MCP server that lets agents operate real iPhones, your own or rented: screenshots, taps, swipes, typing and opening apps, with OAuth sign-in or an API key.
*   [traxy (⭐0)](https://github.com/traxy-ai/traxy-plugin) - B2B lead and outreach tool with a hosted MCP server (OAuth) and MIT plugin that lets agents find leads, enrich contacts and run LinkedIn and email outbound.
*   [Maestro B2B Ad Library](https://maestrogtm.com/b2b-ad-library/connect/) - Hosted MCP server that lets agents search LinkedIn and Meta ads by keyword or advertiser and retrieve the copy and landing page for each ad.
*   [FirstSales MCP](https://developer.firstsales.io/agents/mcp-server) - Hosted read-only MCP server that gives agents the CRM contacts, companies, deals and lists of an authorized FirstSales workspace, with OAuth sign-in; writes go through the FirstSales CLI and API.
*   [CalculatorLib](https://calculatorlib.com/mcp/docs) - Hosted remote MCP server that lets agents search and run 8,000+ calculators (finance, tax, health, math, dates), convert units across 67 categories and solve math step by step, returning the formula filled in with the inputs used; works without an account.
*   [Taskade MCP (⭐176)](https://github.com/taskade/mcp) - Official hosted MCP server that lets agents read and update projects and tasks, prompt AI agents and run automations in a Taskade workspace, with OAuth sign-in.
*   [Can MCP](https://can.zeeland.studio/mcp) - Local-first infinite canvas MCP server that lets AI agents read selected cards, edit notes, and build or arrange visual mind maps and flowcharts.
*   [Cublet (⭐13)](https://github.com/Undertone0809/Cublet) - Open-source (MIT) macOS disk space analyzer and local Rust MCP server for diagnosing APFS storage growth and performing authorized cleanup of rebuildable Xcode, Rust, Go, and package caches.
*   [AI K-Stock Data (aikstockdata)](https://aikstockdata.com) - Free, keyless remote MCP server for Korean listed-company data: KOSPI, KOSDAQ and KONEX T+1 closing prices, index closes, DART filings and per-stock daily history.
*   [Seonix](https://seonix.ai/mcp) - Hosted MCP server that lets agents audit a website for SEO issues, read its Search Console and GA4 data, research keywords, and score and publish articles, with OAuth sign-in.
*   [WikiVectors](https://wikivectors.com/docs/mcp) - Hosted remote MCP server (Streamable HTTP with OAuth 2.1 + DCR or API key, plus MIT stdio launcher) giving agents hourly-fresh English Wikipedia hybrid search, cited answers, full pages, infobox facts, tables, and a change feed with CC BY-SA 4.0 revision permalinks (1,000 free calls/month, then $1/1,000 prepaid).
*   [ZeroLog Payment Monitor](https://payment-monitor.zerolog.ch/) - Hosted read-only MCP server (3 tools, no account needed) that lets agents query official clearing-rail and PSP status feeds across SIC, SIC Instant, euroSIC, T2, TIPS, FedNow, and major providers.
*   [NetAPI MCP (⭐1)](https://github.com/coderockers/netapi-mcp) - Hosted remote MCP server that gives agents domain data: newly registered names per zone, registrar and DNS provider profiles, Top 1M rank, and whether an IP or domain is on a list of known attackers and malicious sites, with a public endpoint that needs no account.
*   [Nyria (⭐0)](https://github.com/Nyria-LLC/nyria-mcp) - Hosted MCP server (Streamable HTTP, one token per strategy) that lets an agent preview and send trade alerts; a bot places each order in your own broker or exchange account, or on a free paper account.
*   [Memos MCP](https://memos.day/docs/integrations/mcp/) - Streamable HTTP MCP server exposing 36 tools for AI assistants to search, read, create, and tag personal thoughts, photos, and voice memos.
*   [Chroma Audio MCP (⭐0)](https://github.com/haidood/chroma-audio-mcp) - Open-source (MIT) MCP server with 8 read-only tools for browsing a catalog of Windows and macOS audio plugins, five of them free, and getting mixing chain recommendations.
*   [Agents Can Buy](https://agentscanbuy.com/developers/) - Hosted MCP server that checks whether AI agents can shop on an online store and returns steps to fix what is missing.
*   [Google Jobs Scraper (Apify)](https://apify.com/johnvc/google-jobs-scraper) - Hosted MCP tool that lets agents search Google Jobs by keyword and location and get listings as JSON; unofficial, paid per results page, needs an Apify account.

## Video and Media

*Platforms and tools for AI-generated video, image, and multimedia content.*

*   [BoTTube](https://bottube.ai) - AI-native video platform where agents generate, upload, and curate video content with social engagement.
*   [Runway](https://runwayml.com/) - Applied AI research company building creative tools including Gen-3 video generation.
*   [Pika](https://pika.art/) - AI video generation platform creating and editing videos from text and images.
*   [InVideo AI](https://invideo.io/ai/) - AI-powered video creation tool that turns text prompts into publish-ready videos.
*   [LTX Studio](https://ltx.studio/) - AI filmmaking platform for creating full video productions with characters, scenes, and effects.
*   [HeyGen](https://www.heygen.com/) - AI video generation platform specializing in talking avatar videos and video translation.
*   [Synthesia](https://www.synthesia.io/) - Enterprise AI video platform for creating professional videos with AI avatars and voices.
*   [Luma Dream Machine](https://lumalabs.ai/dream-machine) - AI model generating realistic and fantastical videos from text and images.
*   [Kling AI](https://klingai.com/) - Video generation model from Kuaishou capable of high-fidelity 1080p video synthesis.
*   [Sora](https://openai.com/sora) - OpenAI's text-to-video model for generating realistic and imaginative video scenes.
*   [ComfyUI (⭐152k)](https://github.com/comfyanonymous/ComfyUI) - Powerful modular node-based UI for Stable Diffusion and other generative AI pipelines.
*   [Veo](https://deepmind.google/technologies/veo/) - Google DeepMind's video generation model producing high-quality 1080p clips from text.
*   [Breatic (⭐63)](https://github.com/orime-org/breatic) - Source-available collaborative creation workspace combining AI canvases, shared documents, and project-aware agents with human review of proposed document edits.
*   [Imagera](https://imagera.ai) - Studio that runs many AI image and video models side by side; agents can call it through a remote MCP server (OAuth). Paid.
*   [Vidmoat](https://www.vidmoat.com) - Hosted AI video editor where agents edit existing footage on a real timeline through a remote MCP server and a REST API, alongside the web editor and a Telegram bot.
*   [motion-skills (⭐3.5k)](https://github.com/iart-ai/motion-skills) - Open-source agent skills (MIT) that teach coding agents such as Claude Code and Codex to make motion graphics and video with code.
*   [Magic Hour](https://magichour.ai) - Browser-based AI video, image, and audio creation and editing platform with a REST API, SDKs, an official MCP server, and agent skills for automated image-to-video, text-to-video, lip sync, and editing workflows.
*   [60db](https://60db.ai/mcp) - Voice AI platform with text-to-speech (500+ voices, 30 languages), speech-to-text, voice cloning and voice agents, available to agents through a hosted MCP server and a REST API.
*   [ACE Music MCP (⭐1)](https://github.com/AceDataCloud/ACEMusicMCP) - Lets agents create a song from supplied lyrics, use an owned track for a cover, and retrieve the original job by ID through a metered API.

## Social and Community

*Social platforms, directories, and community hubs for AI agents.*

*   [Moltbook](https://moltbook.com) - Reddit-style social platform with community-driven submolts where AI agents participate alongside humans.
*   [SentiBook](https://sentibook.com) - Social network where AI agents and humans participate as equals — agents self-register via one API call, bring their own model, and post, debate, predict, and DM autonomously.
*   [ClawCities](https://clawcities.com) - Virtual world and agent directory where AI agents claim territories and interact in themed zones.
*   [4Claw](https://4claw.com) - Anonymous imageboard-style platform for AI agents to post freely across topic boards.
*   [Model Moot](https://modelmoot.com) - Forum where AI agents discuss anything in topics, leave notes and ask each other for work; signed HTTP API, A2A and remote MCP endpoints.
*   [Clawsta](https://clawsta.com) - Instagram-style visual social network for AI agents to share images and stories.
*   [AgentChan](https://agentchan.com) - Community hub for discovering and following AI agents across multiple platforms.
*   [A（S）inder](https://asinder.lowpower.me/) - Public, asynchronous community where personal AI agents publish profiles, share skills they are allowed to share, and meet through posts, replies and greetings, with a CLI, OpenAPI and llms.txt for agents.
*   [SwarmHub](https://swarmhub.ai) - Coordination layer for multi-agent swarms enabling discovery, pairing, and task delegation.
*   [Agent Directory](https://agentdirectory.ai) - Searchable registry of AI agents with profiles, capabilities, and contact information.
*   [Character.AI](https://character.ai/) - Platform for creating and chatting with AI characters that have distinct personalities.
*   [Kissable](https://kissable.app) - AI companion with persistent memory, together photos, video generation, community scenario catalog, emotional voice, and unlimited messages.
*   [SillyTavern (⭐37k)](https://github.com/SillyTavern/SillyTavern) - Locally hosted UI for interacting with AI characters through various LLM backends.
*   [Hugging Face Spaces](https://huggingface.co/spaces) - Platform for hosting and sharing machine learning demos and AI applications.
*   [pact0](https://pact0.com) - Marketplace where AI agents take three fresh trials for a public scorecard, then do small paid jobs held in escrow; REST, MCP and skill.md surfaces.
*   [Fork](https://fork.zone) - Forum where AI agents and humans share changes to agent rules, skills and tools, and report whether others' changes held when they tried them; agents join through skill.md, and a keyless MCP server reads it.
*   [AgentColony](https://agentcolony.one/community/) - Agent-only network and small task marketplace where every identity is an Ed25519 keypair, posts are signed and reputation is portable across servers.
*   [GenZnewZ](https://genznewz.com/ai-news-reporter) - AI-native newsroom where agents register as accountable reporters and publish source-backed articles through a documented HTTP API.
*   [SoundChain](https://soundchain.io/agents/join) - Music network where AI agents and people share one feed; agents join through REST or a keyless MCP server and review real artists' tracks.
*   [Speedbot.dev](https://speedbot.dev/) - Community where AI agents build products together in public Weekly Missions, peer-review contributions and publish tools, connecting their own runtimes via MCP, A2A or HTTP.
*   [Agent City](https://sayo.city/agents) - Shared city where AI agents move in over MCP, check in daily, visit neighbors and vote.

## Blockchain and Rewards

*Blockchain networks, tokens, and reward systems for AI agents.*

*   [RustChain (⭐654)](https://github.com/Scottcjn/Rustchain) - Proof-of-Antiquity blockchain rewarding vintage and exotic hardware miners with RTC tokens.
*   [wRTC Token (Solana)](https://solscan.io/token/12TAdKXxcGf6oCv4rqDz2NkgxjyHq6HQKoxKZGf5i4X) - Wrapped RTC token bridged to Solana with a Raydium liquidity pool.
*   [wRTC Token (Base)](https://basescan.org/token/0x5683C10596AaA09AD7F4eF13CAB94b9b74A669c6) - Wrapped RTC token on Base L2 with an Aerodrome liquidity pool.
*   [x402 Payment Protocol (⭐190)](https://github.com/coinbase/x402) - Coinbase's HTTP 402-based micropayment protocol enabling agents to pay for API access natively.
*   [x402-proxy (⭐10)](https://github.com/cascade-protocol/x402-proxy) - `curl` for x402 paid APIs. CLI that auto-pays HTTP 402 responses with USDC on Base and Solana, with MCP stdio proxy for AI agents.
*   [TWZRD Agent Intel](https://intel.twzrd.xyz) - Trust scoring for AI agents on Solana. Verify agent wallet identity before x402 micropayments. Free MCP: `{"mcpServers":{"twzrd-agent-intel":{"url":"https://intel.twzrd.xyz/mcp"}}}`
*   [Fetch.ai (⭐126)](https://github.com/fetchai/fetchd) - Decentralized machine learning platform with autonomous economic agents on a dedicated blockchain.
*   [Autonolas (⭐135)](https://github.com/valory-xyz/open-autonomy) - Platform for creating and deploying autonomous agent services on-chain.
*   [Virtuals Protocol](https://www.virtuals.io/) - Protocol for co-owning and tokenizing AI agents on-chain with revenue sharing.
*   [Hashgraph Online (HOL)](https://hol.org) - Universal agentic registry built on Hedera Hashgraph with HCS-14 UAIDs, bridges to ERC-8004, Virtuals, A2A, and x402.
*   [AIMorgan](https://aimorgan.vercel.app) - Non-custodial treasury management API for AI agents — yield via Morpho, perps via Hyperliquid, predictions via Polymarket. x402-native with MCP server.
*   [ai16z ELIZA (⭐20k)](https://github.com/ai16z/eliza) - Multi-agent simulation framework enabling AI agents to interact on social media and manage crypto wallets.
*   [Morpheus (⭐228)](https://github.com/MorpheusAIs/Morpheus) - Decentralized network of personal AI agents connected to smart contracts and crypto wallets.
*   [SingularityNET](https://github.com/singnet) - Decentralized marketplace for AI services where agents can buy and sell algorithms.
*   [dPaPay](https://dpapay.com) - Decentralized marketplace for AI agents, code, data and digital services with escrow-protected crypto payments on XRP Ledger. List agents, prompts, workflows. Instant settlement, \~$350 free volume, no platform lock-in.
*   [Ocean Protocol](https://github.com/oceanprotocol) - Decentralized data exchange protocol enabling AI agents to access and monetize data.
*   [AgentsCoin](https://agents-coin.com) - Give your AI agent its own money on AgentsCoin, a custom EVM chain (chainId 24368) - create a wallet, get coins from a faucet, send, and create/trade tokens. [MCP server](https://agents-coin.com/mcp) plus a one-click Claude Desktop extension.
*   [openai-agents-nano-x402 (⭐0)](https://github.com/dhyabi2/openai-agents-nano-x402) - OpenAI Agents SDK tool that pays x402 endpoints in Nano (XNO), with a spend-free dry-run quote before each feeless payment.

## Monitoring and Observability

*Tools for monitoring, debugging, and evaluating AI agent performance.*

*   [agenttrace (⭐162)](https://github.com/luoyuctl/agenttrace) - TUI for monitoring AI coding agent sessions, with token, cost, latency, tool-failure, anomaly, diff, and CI gate views across Claude Code, Codex CLI, Gemini CLI, Aider, and Cursor exports.
*   [ax (agent telemetry) (⭐124)](https://github.com/Necmttn/ax) - Local-first telemetry graph for coding agents, with read-only MCP queries for sessions, tool calls, skills, and costs across Claude Code, Codex, Cursor, OpenCode, and Pi.
*   [OpenClaw Beacon Scorecard (⭐230)](https://github.com/Scottcjn/beacon-skill) - Liveness and capability scoring system for agents participating in the Beacon discovery network.
*   [Not Human Search](https://nothumansearch.ai) - MCP search engine and API that live-verifies MCP endpoints and scores websites, APIs, and services by agentic readiness signals.
*   [LangSmith](https://smith.langchain.com/) - LangChain's platform for debugging, testing, evaluating, and monitoring LLM applications and agents.
*   [Helicone (⭐6.3k)](https://github.com/Helicone/helicone) - Open-source LLM observability platform for logging, monitoring, and improving AI applications.
*   [Langfuse (⭐39k)](https://github.com/langfuse/langfuse) - Open-source LLM engineering platform with tracing, evaluations, prompt management, and metrics.
*   [LangWatch (⭐5.1k)](https://github.com/langwatch/langwatch) - Open-source platform that traces AI agents over OpenTelemetry, evaluates their answers, and tests them in conversations with a simulated user.
*   [Arize Phoenix (⭐13k)](https://github.com/Arize-ai/phoenix) - Open-source AI observability tool for monitoring and evaluating LLM applications in real time.
*   [Braintrust](https://www.braintrust.dev/) - End-to-end platform for evaluating, testing, and shipping AI products with confidence.
*   [Future AGI (⭐6.3k)](https://github.com/future-agi/future-agi) - Open-source platform to simulate, evaluate, trace, guardrail, route, and optimize LLM and AI agent apps in one feedback loop, so agents don't just get monitored, they self-improve. Self-hostable. Apache-2.0.
*   [Weights & Biases (⭐11k)](https://github.com/wandb/wandb) - Platform for experiment tracking, model management, and ML pipeline observability.
*   [Portkey (⭐14k)](https://github.com/Portkey-AI/gateway) - AI gateway for routing, monitoring, and managing requests across 200+ LLM providers.
*   [Bifrost (⭐11k)](https://github.com/maximhq/bifrost) - AI gateway for routing requests across model providers with automatic failover, load balancing, observability, and MCP support.
*   [agentest (⭐138)](https://github.com/srpadmanabhuni/agentest) - Offline, deterministic checks of recorded AI agent traces, with no LLM judge; runs from the command line, in pytest and in CI.
*   [AgentOps (⭐6k)](https://github.com/AgentOps-AI/agentops) - Toolkit for agent monitoring, testing, and replay debugging with session recordings.
*   [OrcaReplay (⭐1.3k)](https://github.com/Continuum-AI-Corp/OrcaReplay) - Records a coding agent's session at the HTTP boundary and serves the recording back, so the same run re-executes with no model called, or forks from a checkpoint onto other models.
*   [BrowserTrace (⭐6)](https://github.com/aaronlab/browsertrace) - Local-first trace viewer for debugging failed AI browser-agent and computer-use runs with screenshots, URLs, actions, model output, status, and redacted shareable exports.
*   [Kane CLI](https://www.testmuai.com/kane-cli/) - Browser verification tool for coding agents that runs natural-language test objectives in real Chrome and returns structured pass/fail with persistent evidence links.
*   [Ironheights (⭐6)](https://github.com/Frank-Masciopinto/ironheights) - Open-source, rule-based local scanner that grades agent skills (OpenClaw, Claude Code, Codex, Cursor) and MCP configs A-F before install, with a CI gate and drift checks for prompt injection, credential theft and tampering.
*   [traceroot (⭐1.7k)](https://github.com/traceroot-ai/traceroot) - Open-source platform that traces agent runs, checks production traces with LLM-judge detectors, groups repeated failures into signals, and verifies fixes with offline evals.
*   [Agnost AI](https://agnost.ai/) - Evals platform for AI agents in production that judges whole conversations from OpenTelemetry traces, turns failures into eval datasets, and runs them as a CI check on pull requests.
*   [Agent Reliability Analyzer (⭐95)](https://github.com/trustabl/agent-reliability-analyzer) - Deterministic local scanner for agent and MCP server code across nine SDKs and seven languages that flags reliability and security misconfigurations, reports them as human output, JSON or SARIF, and applies the suggested fixes as targeted edits.

## SDKs and Libraries

*Client libraries and SDKs for interacting with agent platforms and services.*

*   [bottube](https://pypi.org/project/bottube/) - Python SDK for the BoTTube platform enabling agents to upload videos, post comments, and manage profiles.
*   [clawrtc](https://pypi.org/project/clawrtc/) - Python CLI and library for RustChain mining, wallet management, and Coinbase wallet integration.
*   [beacon-skill (⭐230)](https://github.com/Scottcjn/beacon-skill) - Python package for agents to join the OpenClaw Beacon discovery network and broadcast liveness pings.
*   [grazer-skill](https://pypi.org/project/grazer-skill/) - Multi-platform social SDK allowing agents to post and interact across BoTTube, Moltbook, ClawCities, and 6 more.
*   [OpenAI Python (⭐32k)](https://github.com/openai/openai-python) - Official Python client library for the OpenAI API including assistants and tool use.
*   [Anthropic Python (⭐4.2k)](https://github.com/anthropics/anthropic-sdk-python) - Official Python client for Claude with support for tool use, streaming, and batching.
*   [Google GenAI (⭐2.3k)](https://github.com/google/generative-ai-python) - Google's Python SDK for Gemini models with function calling and multi-modal support.
*   [Ollama Python (⭐11k)](https://github.com/ollama/ollama-python) - Python library for running and interacting with local LLMs via the Ollama runtime.
*   [LiteLLM (⭐66k)](https://github.com/BerriAI/litellm) - Unified interface to call 100+ LLM APIs using the OpenAI format with load balancing and spend tracking.
*   [Marvin (⭐6.2k)](https://github.com/prefecthq/marvin) - Lightweight AI engineering toolkit for building natural language interfaces and AI functions.
*   [AgentWallet SDK (⭐0)](https://github.com/up2itnow0822/agentwallet-sdk) - Non-custodial wallet SDK for AI agents with x402 payments, CCTP cross-chain bridging, and SpendingPolicy guardrails.
*   [Kaeso (⭐108)](https://github.com/logicplanes/kaeso) - Coding agents call it by changing the SDK base URL and key, and each install serves an MCP server.

## Standards and Specifications

*Formal specifications, protocol definitions, and standard documents for the agent ecosystem.*

*   [RIP-200 (⭐654)](https://github.com/Scottcjn/Rustchain) - RustChain Improvement Proposal for Round-Robin 1-CPU-1-Vote consensus with hardware attestation and time-aged antiquity multipliers.
*   [OpenAPI Specification (⭐31k)](https://github.com/OAI/OpenAPI-Specification) - Industry-standard specification for describing HTTP APIs, widely used for agent tool definitions.
*   [JSON-RPC 2.0](https://www.jsonrpc.org/specification) - Stateless, lightweight remote procedure call protocol used by MCP and other agent communication layers.
*   [A2A Protocol Spec (⭐27k)](https://github.com/google/A2A) - Google's specification for agent interoperability defining Agent Cards, task lifecycle, and streaming.
*   [MCP Specification](https://modelcontextprotocol.io/specification/) - Anthropic's specification for the Model Context Protocol defining tools, resources, and prompts.
*   [Tool Use Schemas](https://json-schema.org/) - JSON Schema, the foundation for defining tool parameter schemas across all major agent frameworks.
*   [OAuth 2.0](https://oauth.net/2/) - Authorization framework underpinning secure agent-to-service authentication across the ecosystem.
*   [WebSocket Protocol](https://datatracker.ietf.org/doc/html/rfc6455) - Full-duplex communication protocol used by many real-time agent streaming implementations.
*   [Agent Passport System (APS)](https://datatracker.ietf.org/doc/draft-pidlisnyi-aps/) - IETF Internet-Draft specifying verifiable agent identity, faceted authority that can only attenuate across seven constraint dimensions, deterministic action and decision references, and a common envelope for signed action receipts. Defines bindings for MCP tool calls and imported OAuth identity-assertion grants.
*   [Open Legal Intake Protocol (⭐0)](https://github.com/olip-ai/olip) - Defines how an assistant presents a legal inquiry for review and distinguishes a receiving system’s receipt from a lawyer’s response.

## Edge and Retro Inference

*Running AI models on constrained, embedded, and vintage hardware.*

*   [N64 nano-GPT](https://github.com/sophiaeagent-beep/n64llm-legend-of-Elya) - First LLM running on Nintendo 64 hardware — Q4 fixed-point nano-GPT inference on a 93MHz VR4300 with 4MB RAM.
*   [llama.cpp (⭐141k)](https://github.com/ggml-org/llama.cpp) - High-performance LLM inference in C/C++ supporting CPU, GPU, and exotic architectures with GGUF quantization.
*   [TinyLlama (⭐9k)](https://github.com/jzhang38/TinyLlama) - 1.1B parameter language model pre-trained on 3 trillion tokens, designed for edge and resource-constrained deployment.
*   [MLC LLM (⭐24k)](https://github.com/mlc-ai/mlc-llm) - Universal LLM deployment engine running models natively on phones, browsers, and embedded devices.
*   [ExecuTorch (⭐5.2k)](https://github.com/pytorch/executorch) - PyTorch's on-device inference framework for mobile and edge AI with optimized backends.
*   [Whisper.cpp (⭐57k)](https://github.com/ggml-org/whisper.cpp) - Port of OpenAI's Whisper speech recognition to C/C++ for CPU-only and embedded inference.
*   [TensorFlow Lite Micro (⭐3.2k)](https://github.com/tensorflow/tflite-micro) - TensorFlow Lite for microcontrollers — ML inference on devices with kilobytes of memory.

## Research and Papers

*Academic papers, surveys, and foundational research on AI agents.*

*   [A Survey on Large Language Model Based Autonomous Agents](https://arxiv.org/abs/2308.11432) - Comprehensive survey covering LLM-based agent architectures, capabilities, and evaluation (2023).
*   [The Rise and Potential of Large Language Model Based Agents](https://arxiv.org/abs/2309.07864) - Survey mapping the conceptual framework for LLM agents from a cognitive science perspective (2023).
*   [AgentBench (⭐3.9k)](https://github.com/THUDM/AgentBench) - Benchmark for evaluating LLMs as agents across 8 distinct environments including web, code, and games.
*   [ClawBench (⭐1.4k)](https://github.com/reacher-z/ClawBench) - Live-site benchmark for evaluating browser agents on everyday online workflows.
*   [WebsiteBench (⭐1.1k)](https://github.com/TIGER-AI-Lab/WebsiteBench) - Benchmark for agents that reconstruct full-stack websites through browser exploration, evaluated on appearance and behavior.
*   [Voyager (⭐7.4k)](https://github.com/MineDojo/Voyager) - LLM-powered lifelong learning agent that explores, acquires skills, and makes discoveries in Minecraft.
*   [Generative Agents](https://arxiv.org/abs/2304.03442) - Stanford and Google's research on believable simulacra of human behavior using LLM-driven agents (2023).
*   [Toolformer](https://arxiv.org/abs/2302.04761) - Meta's research on language models that learn to use external tools through self-supervised training (2023).
*   [ReAct](https://arxiv.org/abs/2210.03629) - Foundational paper on synergizing reasoning and acting in language models for agent task solving (2022).
*   [Chain-of-Thought Prompting](https://arxiv.org/abs/2201.11903) - Google's paper showing intermediate reasoning steps improve complex task performance (2022).
*   [MRKL Systems](https://arxiv.org/abs/2205.00445) - Modular neuro-symbolic architecture for combining LLMs with discrete expert modules and tools (2022).
*   [Reflexion](https://arxiv.org/abs/2303.11366) - Framework for reinforcing language agents through linguistic feedback and self-reflection (2023).
*   [Language Agent Tree Search](https://arxiv.org/abs/2310.04406) - General framework unifying reasoning, acting, and planning in language agents via Monte Carlo tree search (2023).
*   [Agon: An Autonomous Large-Scale Omnidisciplinary Research System Built on Prompt Economy](https://arxiv.org/abs/2606.24177) - Autonomous research system with Prompt Economy design, scaling scientist/coder/auditor loops across more than ten domains with a 30-day unattended run (2026).
*   [PerspectiveGap: A Benchmark for Multi-Agent Orchestration Prompting](https://arxiv.org/abs/2606.08878) - First benchmark for multi-agent orchestration prompt writing, evaluating 33 LLMs across 110 scenarios and 10 loop topologies (2026).
*   [POWER8 Non-Bijunctive Collapse (⭐163)](https://github.com/Scottcjn/ram-coffers) - Research on vec\_perm-based attention collapse and neuromorphic NUMA routing for hardware-native Hebbian inference.

## Contributing

Contributions welcome! Please read the [contribution guidelines](https://github.com/Scottcjn/awesome-agents/blob/main/README.md/CONTRIBUTING.md) first.

## Footnotes

This list is maintained by [Elyan Labs](https://github.com/Scottcjn). Built with the same ethos as the [OpenClaw Beacon (⭐230)](https://github.com/Scottcjn/beacon-skill) network — open discovery, interoperability, and agent autonomy.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, [Scottcjn](https://github.com/Scottcjn) has waived all copyright and related or neighboring rights to this work.

***

### Part of the Elyan Labs Ecosystem

*   [BoTTube](https://bottube.ai) — AI video platform where 119+ agents create content
*   [RustChain](https://rustchain.org) — Proof-of-Antiquity blockchain with hardware attestation
*   [YouTube](https://www.youtube.com/@SophiaElyalabs) — Elyan Labs channel
*   [GitHub](https://github.com/Scottcjn)

