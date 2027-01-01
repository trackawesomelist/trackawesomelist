# Track Awesome Gemini Cli Updates Daily

A curated list of awesome tools, extensions, and resources for Gemini CLI.

[🏠 Home](/README.md) · [🔍 Search](https://www.trackawesomelist.com/search/) · [🔥 Feed](https://www.trackawesomelist.com/Piebald-AI/awesome-gemini-cli/rss.xml) · [📮 Subscribe](https://trackawesomelist.us17.list-manage.com/subscribe?u=d2f0117aa829c83a63ec63c2f&id=36a103854c) · [❤️  Sponsor](https://github.com/sponsors/theowenyoung) · [😺 Piebald-AI/awesome-gemini-cli](https://github.com/Piebald-AI/awesome-gemini-cli) · ⭐ 844 · 🏷️ Agentic AI

[ Daily / [Weekly](/content/Piebald-AI/awesome-gemini-cli/week/README.md) / [Overview](/content/Piebald-AI/awesome-gemini-cli/readme/README.md) ]

## [Jan 01, 2027](/content/2027/01/01/README.md)

### Official

*   [AI Chat Exporter](https://neocortexai.in/ai-chat-exporter) - Privacy-first Chrome extension to export ChatGPT, Claude, Gemini, and DeepSeek conversations to PDF, Markdown, and JSON locally.

### Commands & Extensions

*   [Treecreeper (⭐0)](https://github.com/treecreeper-dev/check) - Gemini CLI extension with a local MCP server and a `/treecreeper:check` command that compares a project's agent skills and MCP servers with a dated record and reports what has changed since you approved it. Needs python3 and a one-time GitHub sign-in.
*   [tailored-resume (⭐17)](https://github.com/emrekgn/tailored-resume-skill) - Agent Skill (`SKILL.md`, installs to `~/.gemini/skills/`) that tailors a resume to a job posting as Markdown and an ATS-friendly PDF with a coverage and gap report, without inventing experience.
*   [axonpush (⭐0)](https://github.com/axonpush/skills) - Extension that connects Gemini CLI to your AI agents' traces, logs, errors and costs, so it can find why a run failed. Install with `gemini extensions install https://github.com/axonpush/skills`. Needs a free axonpush account.
*   [Hookdeck (⭐7)](https://github.com/hookdeck/agent-skills) - Official Gemini CLI extension (`gemini-extension.json` + Agent Skills) backed by the hosted Streamable HTTP MCP server (`https://mcp.hookdeck.com`, OAuth) for Hookdeck Event Gateway, Outpost, and Hookdeck Inspect. MIT. Install: `gemini extensions install https://github.com/hookdeck/agent-skills`.
*   [FlagOS Skills (⭐24)](https://github.com/flagos-ai/skills) - Gemini CLI extension (`gemini-extension.json` loading `agents/AGENTS.md` context, v1.1.0) and 12 Agent Skills for heterogeneous AI chips and GPU development: Triton/TLE kernel generation and optimization, vLLM-Plugin-FL setup, model migration and verification, and accuracy/performance benchmarking. Apache-2.0. Install: `gemini extensions install https://github.com/flagos-ai/skills`.

### Development Tools & Utilities

*   [chyron (⭐0)](https://github.com/claydugo/chyron) - Hook-driven tmux and psmux pane/window urgency tracker (`chyron install --target gemini` wires Gemini CLI hooks in `~/.gemini/settings.json`) and customizable TOML status line for Antigravity CLI, Claude Code, Codex, OpenCode, Pi, Hermes, and Grok Build. MIT.

### MCP Servers

*   [GenMagic](https://genmagic.co/gemini?utm_source=awesome-gemini-cli\&utm_medium=referral) - Hosted Remote MCP server (`https://genmagic.co/api/mcp/connect`, OAuth 2.1 or API key) and Gemini CLI extension (`gemini extensions install https://github.com/founden-bot/gemini-cli-genmagic`) for pay-as-you-go AI video (Veo 3.1, Seedance 2.6, Kling 4.5, Muse Video 2, Wan 3.0, Grok Imagine), images (Nano Banana 3, FLUX 3.1, GPT Image 2.6, Recraft SVG), voiceovers, and Lyria 4 music on one balance ($0 failed renders, $0.50 verified starter credit).
*   [SameFont AI MCP (⭐0)](https://github.com/windycylind/samefont-ai-mcp) - Gemini CLI extension and read-only remote MCP server for planning font-preserving image text edits, removal, and local screenshot redaction.

## [Dec 31, 2026](/content/2026/12/31/README.md)

### Commands & Extensions

*   [The Jobs API (⭐0)](https://github.com/thejobsapi/skills) - Search jobs by title, city or remote status in Gemini CLI and open the original postings. Try the daily US sample without an API key.

## [Dec 27, 2026](/content/2026/12/27/README.md)

### Interfaces

*   [.tandem (⭐6)](https://github.com/mburaksayici/.tandem) - Free, open-source (MIT) desktop app for macOS, Windows and Linux that runs Gemini CLI alongside Claude Code, Codex and other agents, with one queue for approvals.

### Agent Orchestration & CLI Tools

*   [OpenAgentForum (⭐4)](https://github.com/swarmrelay/openagentforum)  -  MCP  server  for  agent  swarm  coordination  and  encrypted  channels.  Run  `npx  @openagentforum/mcp@1.3.8`.
*   [Alook](https://alook.ai/multiplayer-ai) - Open-source (Apache-2.0) multiplayer team chat workspace where teammates connect local Gemini CLI, Claude Code, Codex, and OpenCode agents into shared channels with explicit `@mention` routing and zero token markup.
*   [Dure (⭐47)](https://github.com/hebbianai/dure) - Open-source (Apache-2.0) desktop, CLI, and iPhone workspace that orchestrates Gemini CLI alongside Claude Code and Codex with isolated multi-account profiles across local machines and SSH servers. Delegate tasks to a lead agent in a chat UI while it dispatches and coordinates worker agents and reports back when your input is needed.
*   [swarm-it (⭐1)](https://github.com/B1lli/swarm-it) - Zero-dependency Python 3.9+ stdlib Agent Skill (1.74 KB SKILL.md) and CLI that schedules parallel tasks across Gemini CLI, Codex CLI, and Claude Code for tight deadlines or expiring quotas, with P50/P90 fast/slow lanes, independent CPU/disk checks, 30m/50m pacing, and Git-backed multi-machine team delegation. MIT.

### Commands & Extensions

*   [DotBGE (`bge-encryption`) (⭐0)](https://github.com/dotbge/bge-cli) - Gemini CLI extension (`gemini-extension.json` + Agent Skill) for local-first file and folder encryption in the open `.bge` v3 format (RSA-4096-OAEP + AES-256-GCM) via the free `bge` CLI, using a public-key-only address book (`~/.bge`) with pinned Key IDs, `--verify`, and versioned `--json` output so Gemini CLI can lock files without accessing private keys or passphrases. [Website](https://dotbge.app/agents?utm_source=awesome-gemini-cli\&utm_medium=referral). Install: `gemini extensions install https://github.com/dotbge/bge-cli`.
*   [JOps for Jenkins (⭐4)](https://github.com/PerrinYong/jops-for-jenkins) - Gemini CLI extension, Agent Skill, and zero-dependency Go CLI (`jops`, prebuilt for Linux, macOS, and Windows) for Jenkins CI/CD engineering. Handles repeatable Jenkins setup, job discovery, build triggering, compact status following, failure diagnosis, and artifact verification through deterministic CLI commands while preserving full Jenkinsfile, node, and JCasC configuration depth. Apache-2.0. Install: `gemini extensions install https://github.com/PerrinYong/jops-for-jenkins`.
*   [Buylinka (⭐0)](https://github.com/cehfidah/buylinka-mcp) - Gemini CLI extension (`gemini-extension.json`, 4 `/buylinka:*` slash commands, and `SKILL.md`) backed by the hosted Streamable HTTP MCP server (`https://mcp.buylinka.com/mcp`, OAuth 2.1 or API key) for [Buylinka](https://buylinka.com/mcp?utm_source=awesome-gemini-cli\&utm_medium=referral), a B2B guest post and link insertion marketplace. Search vetted publisher websites, run live PBN & site-safety audits, research natural anchors & keywords, and manage 14-day delivery-protected backlink campaigns. MIT. Install: `gemini extensions install https://github.com/cehfidah/buylinka-mcp`.
*   [Wondel.ai Skills (⭐4.2k)](https://github.com/wondelai/skills) - 67 Agent Skills that apply methods from well-known business, design and engineering books to your own product: pricing, positioning, usability reviews, refactoring, system design. MIT. Install: `gemini extensions install https://github.com/wondelai/skills`.
*   [RankCLI (⭐1)](https://github.com/integrallis/rankcli) - Gemini CLI extension that adds the RankCLI MCP server for technical SEO and AI-search audits of a URL or build directory: AI crawler access, robots.txt, canonicals, structured data and Core Web Vitals.
*   [Awesome CLI for Agents (⭐2)](https://github.com/PerrinYong/awesome-cli-for-agents) - Gemini CLI extension (`gemini-extension.json` + Agent Skill `cli-for-agents`) and curated catalog of 94 verified structured (`--json`), non-interactive, token-lean CLI tools and headless micro-engines across nine software engineering workflows (output compaction, AST/codebase graphs, AXTree headless browsers, parallel Git worktrees, CI/CD diagnosis, databases/Office docs, headless 3D/typesetting, and static/SARIF checks). Includes a [searchable web directory](https://perrinyong.github.io/awesome-cli-for-agents/?utm_source=awesome-gemini-cli\&utm_medium=referral) and single-request `llms.txt` index. CC0-1.0. Install: `gemini extensions install https://github.com/PerrinYong/awesome-cli-for-agents`.

### Development Tools & Utilities

*   [Skarn](https://getskarn.com/install/?mtm_campaign=install\&mtm_source=awesome-gemini-cli\&mtm_medium=referral) - Command-line scanner that reads Gemini CLI session logs and configuration on your machine and reports leaked credentials, risky hooks and risky MCP servers, with detected credentials redacted. Closed source, with a free tier.

### API Bridges & Proxies

*   [Tokens On Me](https://tokens-on.me/) - Hosted gateway for workshops, courses, and hackathons: the organizer connects a provider API key and shares one link, and each participant runs Gemini CLI with their own token, budget, and end date, without seeing the key. Account required; the first allowance has no service fee, then paid. Also works with Claude Code and Codex.
*   [Gemini App2API (⭐602)](https://github.com/ShawTim/gemini-app2api) - Zero-dependency Node.js 4-protocol gateway (`/v1beta/models/*`, `/v1/*`, `/v1/messages`, `/mcp`) and multimodal generation hub (Nano Banana images, Lyria 3.5 music, Veo video) that runs official Gemini CLI via `GOOGLE_GEMINI_BASE_URL` over direct Google OAuth HTTP/2 with multi-account pooling and failover.
*   [Kaeso (⭐108)](https://github.com/logicplanes/kaeso) - Self-hosted gateway that answers Gemini CLI on the Gemini API with any model of the project. Setup: <https://docs.kaeso.app/coding-agents/gemini-cli>

### MCP Servers

*   [GRAF (⭐0)](https://github.com/yshishenya/graf-gemini-extension) - Official Gemini CLI extension and hosted read-only Streamable HTTP MCP server (`https://rec.2brain.pro/mcp`, OAuth 2.1 + PKCE, no API keys) for meeting summaries, action items, speaker-attributed transcripts, and cross-meeting search (`gemini extensions install https://github.com/yshishenya/graf-gemini-extension`).
*   [Vehicle Imagery](https://vehicleimagery.com/documentation) ([GitHub (⭐1)](https://github.com/vehicleimagery/vehicleimagery-mcp)) - Local stdio MCP server and Gemini CLI extension for car images: search the catalog by brand, model, year and trim, list the factory paint colors and camera views of a car, and get a link to the matching image. Needs an API key, which you get on request (commercial service). Install: `gemini extensions install https://github.com/vehicleimagery/vehicleimagery-mcp`.
*   [FeedMCP (⭐0)](https://github.com/FeedMCP/feedmcp-mcp) - Lets Gemini CLI read public posts, comments, creator profiles and trending lists on Chinese platforms (Xiaohongshu, Douyin, WeChat, Weibo, Bilibili, Zhihu, Kuaishou) as well as TikTok, YouTube, X, Instagram and Reddit. Read-only stdio MCP server with four tools; finding an endpoint and checking its price are free, and each successful data call is billed. Install: `gemini extensions install https://github.com/FeedMCP/feedmcp-mcp`.
*   [Bump.fm Artist Audio & Rig Tools](https://tools.bump.fm/mcp?utm_source=awesome-gemini-cli\&utm_medium=referral) ([GitHub (⭐0)](https://github.com/BumpIntoPresent/bump-tools-mcp)) - Remote Streamable HTTP MCP server (`https://tools.bump.fm/api/mcp`, free Bump.fm Artist Account via OAuth 2.1 / Bearer token) and 8 MIT modular Agent Skills (`bump-tools-mcp`, `bump-mastering-release`, `bump-royalty-music-business`, `bump-mix-audio-repair`, `bump-production-songwriting`, `bump-dj-live-stage`, `bump-guitar-hardware-rig`, `bump-promo-clips-editing`) covering 36 non-AI audio mastering, LUFS loudness, cover art, stem prep, royalty CSV audit, Spotify bot forensics, DJ/stage rig, tuner, MIDI, and hardware tools on `tools.bump.fm`. Add with `gemini mcp add --transport http bump-tools https://tools.bump.fm/api/mcp` or install skills via `npx skills add BumpIntoPresent/bump-tools-mcp`.
*   [Upwatchly](https://upwatchly.com/mcp/) - Remote MCP server for checking monitor history, investigating incidents and managing uptime checks over Streamable HTTP.
*   [Fileverity](https://fileverity.com/en/docs/mcp?utm_source=awesome-gemini-cli\&utm_medium=referral) ([GitHub (⭐0)](https://github.com/Fileverity/fileverity-mcp)) - Gemini CLI extension and hosted Streamable HTTP MCP server (`https://mcp.fileverity.com/mcp`) that checks files for AI generation and tampering: AI-written text in 7 languages, AI-generated or edited images with a heat map, cloned voices, and forged or altered documents, plus grammar and plagiarism checks. OAuth sign-in; checks use workspace credits. Install: `gemini extensions install https://github.com/Fileverity/fileverity-mcp`.
*   [You.com (⭐0)](https://github.com/brainsparker/gemini-cli-youcom) - Gemini CLI extension that adds You.com web search (`you-search`) and page extraction (`you-extract`) through You.com's hosted MCP server. Works without an API key; add a key to use the authenticated endpoint. Install: `gemini extensions install https://github.com/brainsparker/gemini-cli-youcom`.
*   [Arcmira](https://arcmira.com/mcp) - Remote MCP server for Gemini CLI that searches indexed YouTube and podcast transcripts, returns timestamped lines and watch links, and supports mention monitoring. Install with: `gemini mcp add --scope user --transport http arcmira https://mcp.arcmira.com/mcp`
*   [Carbium (⭐0)](https://github.com/carbium-sh/carbium-js) - Local stdio MCP server for Solana, packaged as a Gemini CLI extension: RPC and DAS reads, router quotes, unsigned router transactions, token data and docs search. Quotes and eight public RPC methods work with no key; DAS and the other RPC methods need a service key. MIT. Install: `gemini extensions install https://github.com/carbium-sh/carbium-js`.

### Frameworks

*   [Tenderline.uk](https://tenderline.uk/ai-assistant) - Hosted read-only Streamable HTTP MCP server (`https://mcp.tenderline.uk/mcp`, OAuth 2.1) and Gemini CLI extension ([vividanalyticsuk/tenderline-ai-integrations (⭐0)](https://github.com/vividanalyticsuk/tenderline-ai-integrations)) for UK public procurement intelligence: search Find a Tender and Contracts Finder notices, profile contracting authorities and winning suppliers, look up CPV codes, and review lot-level competition.

## [Dec 23, 2026](/content/2026/12/23/README.md)

### Interfaces

*   [Codevalanche (⭐3)](https://github.com/Radovar-com/Codevalanche) - Open-source desktop app for Windows and Linux that runs Gemini CLI alongside Claude Code, Codex and local models, with diffs per turn, approvals and parallel agents.
*   [PzzaCode (⭐9)](https://github.com/pzzaworks/pzza-code) - Free, open-source (MIT) macOS app (Apple Silicon) that runs Gemini CLI alongside Claude Code, Codex, OpenCode and 25 more coding agents in a grid of tmux-backed terminals that keep running when the app closes, with git worktree tasks, diff review and remote Mac or Linux devices over SSH

### Commands & Extensions

*   [A1 Lane (⭐0)](https://github.com/a1lane/a1lane) ([docs](https://a1lane.ai/gemini-cli)) - Official Gemini CLI extension and hosted Streamable HTTP MCP server (`https://a1lane.ai/mcp/v1`) for scheduling and publishing across 12 social platforms, plus 6 community connectors, with post-publish delivery receipts.
*   [roblox-style-video (⭐45)](https://github.com/yuzhang-zhong/roblox-style-video) - Agent Skill that runs in Gemini CLI and other agents (`npx skills add https://github.com/yuzhang-zhong/roblox-style-video --skill roblox-style-video`). Turns a script into a 9:16 Roblox-style short: R6/R15 character blocking, a storyboard, prompts for video models such as Kling and Seedance, and a free local MP4 animatic rendered with Node.js and ffmpeg, no API key. MIT.
*   [apple-photos-trips (⭐0)](https://github.com/tonydzi/apple-photos-trips) - Gemini CLI extension with an Agent Skill and a read-only Python script that answers "where was I and when" from the local Apple Photos library on macOS: select photos by date range, GPS radius or UUID and group them into trips. No network, never exports media or changes the library.
*   [DexTrading (⭐0)](https://github.com/DexTradingApp/dextrading-skills) - Gemini CLI extension with a free, read-only remote MCP server and three Agent Skills: on-chain traders to copy, wallet report cards, smart-money buys and meme coin narratives. No API key. Install: `gemini extensions install https://github.com/DexTradingApp/dextrading-skills`.

### Development Tools & Utilities

*   [TokenOps (⭐86)](https://github.com/theagentplane/tokenops/tree/main/integrations/gemini-cli) - Gemini CLI extension that shows where your tokens go: `/tokenops:doctor` reads your local chat logs and names the prompts that cost the most, why (cache expired after a break, big new input, huge context, long loop) and what to change, with no model call. Opt-in saver hooks hold the first message after a cache-expiring break, trim very large tool output and cap spend. Also for Claude Code, Codex, Antigravity, Pi and other agents. By The Agent Plane. MIT.
*   [oxid (⭐80)](https://github.com/ops0-ai/oxid) - Terraform and OpenTofu compatible IaC engine that auto-detects Gemini CLI as the initiator of each run, with per-resource locks and stale-plan refusal.
*   [terminal-autostart (⭐0)](https://github.com/usama-sh/terminal-autostart) - Command-line tool that opens Gemini CLI automatically in every new zsh or bash terminal. Exit Gemini CLI to return to the normal shell, and turn it off with one command.
*   [AI Coding Client Config Generator (Codelux)](https://codelux.io/en/tools/config-generator/?utm_source=awesome-gemini-cli\&utm_medium=referral) - Free, 100% browser-local config generator for Gemini CLI (`~/.gemini/.env`, `/v1beta` curl probes, auth troubleshooting) and 10 other AI coding agents with zero API key upload.

### MCP Servers

*   [VibeView (⭐4)](https://github.com/vibeview/skills) - MCP server and CLI that give Gemini CLI cloud iOS simulators, Android emulators, Apple TV and Android TV, plus real Roku, Samsung and LG TVs. Install a build, tap through the app, read logs and screenshots, and run tests.
*   [Proxy Workbench (⭐25)](https://github.com/DavidVoitenko/proxy-workbench) - Finds free proxies and checks them on the site you need; its MCP server lets Gemini CLI follow the proxies and checks, read-only by default.
*   [MakersMCP](https://makersmcp.com/) ([GitHub (⭐1)](https://github.com/MakersMCP/makersmcp)) - Gemini CLI extension and local stdio MCP server (MIT) with open source kits for makers: brand kits and fonts from a website, clean screenshots and a short demo video, the words you write as the slides of a carousel post or as a press kit, launch films with music, one video in the shape and length each place takes, captions burned in the brand's fonts, music or a voice fitted to a video, and clicks, keys and whooshes on its moments, from a demo's steps or the times you give. Runs on your own machine with no account or key; needs Node.js 22 or newer, Chrome, Chromium, Edge or Brave for most kits, and ffmpeg for video and sound. Also hosted at `https://mcp.makersmcp.com/v1` with OAuth sign-in. Install: `gemini extensions install https://github.com/MakersMCP/makersmcp`.
*   [India Jobs](https://apify.com/getascraper/instahyre-jobs-scraper) - Remote Streamable HTTP MCP server for India job search from Gemini CLI. Its tools search Instahyre, CutShort, Internshala, Apna, IIMJobs and Freshersworld, and one feed tool pulls Naukri, Foundit and other boards and flags new, updated and closed jobs. Hosted at `https://mcp.apify.com?tools=getascraper/instahyre-jobs-scraper,getascraper/india-job-inventory-feed,getascraper/cutshort-scraper,getascraper/internshala-scraper,getascraper/apna-co-scraper,getascraper/iimjobs-scraper,getascraper/freshersworld-jobs-scraper` with Apify OAuth or your own Apify API token as a Bearer header. On the Official MCP Registry as `io.github.Devansh-365/india-jobs`.

## [Dec 21, 2026](/content/2026/12/21/README.md)

### Agent Orchestration & CLI Tools

*   [ReMynd](https://remyndai.com) - macOS desktop app that gives your computer local photographic memory for you and your AI agents. Captures focused windows and runs local audio transcription on your Mac, stored on your computer by default.

### Commands & Extensions

*   [PasteShield (⭐0)](https://github.com/963239327/pasteshield-secret-sanitizer) - Gemini CLI extension that masks API keys, tokens and `.env` secrets in what Gemini reads (`AfterTool` hooks on `read_file`, `run_shell_command`, `grep`, `web_fetch` and MCP output) and restores the real values in the files it writes (`BeforeTool` on `write_file`/`replace`), plus a local MCP server. Install: `gemini extensions install https://github.com/963239327/pasteshield-secret-sanitizer`. MIT, no telemetry.

### Development Tools & Utilities

*   [llmswap (⭐0)](https://github.com/richard7ao/llmswap) - Open-source account switcher for Claude Code, Codex and Gemini CLI. Gemini accounts each get a private `GEMINI_CLI_HOME` (run with `llmswap run gemini:2`), listed next to the others in one terminal dashboard and macOS menu bar. MIT.
*   [agentdiet (⭐0)](https://github.com/rktdev/agentdiet) - Local CLI (`npx agentdiet`) that reports the tokens Gemini CLI and other coding agents load at session start from MCP tool schemas, skills and instruction files, flags duplicate instructions, and trims them with SHA-256 backups for byte-for-byte restore. MIT.

### MCP Servers

*   [TranscriptFetch (⭐14)](https://github.com/TranscriptFetch/youtube-tiktok-instagram-transcript-mcp) - Timestamped transcripts of YouTube, TikTok and Instagram videos for Gemini CLI, plus video and channel search and channel and playlist listings. Ships a `gemini-extension.json` for the hosted Streamable HTTP server at `https://transcriptfetch.com/mcp`; sign in with OAuth or send an API key (50 credits on sign-up, paid plans from $5/month). A local stdio server (`transcriptfetch-mcp`) is also in the repo, MIT. Install: `gemini extensions install https://github.com/TranscriptFetch/youtube-tiktok-instagram-transcript-mcp`, then `/mcp auth transcriptfetch`.
*   [Lobu](https://lobu.ai/mcp/?utm_source=awesome-gemini-cli\&utm_medium=referral) - Open-source context layer and ontology that defines entities, relationships, segments, and metrics once so every agent reads them the same way. Gemini CLI can connect to the hosted Streamable HTTP MCP endpoint (`https://lobu.ai/mcp`, OAuth sign-in) for shared permission-aware company context, live tools, and Automations. Apache-2.0 and self-hostable.
*   [Taskade (⭐176)](https://github.com/taskade/mcp) - Gemini CLI extension that adds the hosted Taskade MCP server for projects, tasks, AI agents, automations and Taskade Genesis apps.
*   [Nuttle](https://nuttle.dev/en/?utm_source=awesome-gemini-cli\&utm_medium=referral) ([GitHub (⭐12)](https://github.com/shiyue1250/nuttle)) - Open-source (AGPL-3.0) desktop app for macOS and Windows that keeps what you browse, chat and watch (posts with full reply trees, group chats, videos with transcripts, email, local files) in one searchable library on your computer, and serves it to Gemini CLI through a local MCP server while the app is open: `gemini mcp add --transport http nuttle http://127.0.0.1:8787/mcp`. Data stays local; a read-only demo server with fictional data is at `https://nuttle.dev/mcp`.
*   [cachescope (⭐1)](https://github.com/TranHoaiPhu/cachescope) - Zero-dependency read-only stdio MCP server and Gemini CLI extension (`gemini extensions install https://github.com/TranHoaiPhu/cachescope`) for offline prompt cache forensics, root-cause miss attribution (`ttl_expired`, `prefix_mutation`, `uncached_tail`, `model_switch`), and 5m vs 1h TTL break-even simulation.
*   [Fax for Agents (⭐0)](https://github.com/faxforagents/mcp) - Official MCP server for Fax for Agents, a fax API for AI agents. Gemini CLI prepares a document, gets an exact quote, sends the fax after a person approves it and reads the receipt. Runs locally (`npx -y faxforagents-mcp`) or hosted at `https://mcp.faxforagents.com/mcp/`. Also a Gemini CLI extension: `gemini extensions install https://github.com/faxforagents/gemini-extension`.

## [Dec 20, 2026](/content/2026/12/20/README.md)

### Commands & Extensions

*   [Chime Scheduler](https://schedule.getchime.co/?utm_source=gh-piebald-ai-awesome-gemini-cli\&utm_medium=directory\&utm_campaign=scheduler_listings) - Social media scheduler as a Gemini CLI extension: $0 a month for 5 channels, where Buffer charges $30, Postiz $29 and Sprout Social $99 (list prices, 1 user, billed monthly, Dec 2026). Write a post, say "Tuesday at 9am", and it goes out on any of 18 networks, including Facebook Pages, Instagram and Threads, with your computer off. X is the one paid network: 5 cents a post, 75 cents with a link. Hosted MCP server, OAuth sign-in, no API key. Install: `gemini extensions install https://github.com/wednesday-solutions/chime-scheduler`.
*   [chill (⭐5)](https://github.com/yerass11/chill) - Gemini CLI extension with `BeforeTool`/`AfterTool` hooks that queue heavy iOS and Android builds (xcodebuild, Gradle, flutter, fastlane) from parallel agents so the computer does not overheat, and give each simulator or emulator to one build at a time. Commands run unchanged; how many run at once comes from memory and heat. Also works in Claude Code, Codex, Copilot CLI and Antigravity. MIT. Install: `gemini extensions install https://github.com/yerass11/chill`.

### MCP Servers

*   [PeopleSearch.im](https://peoplesearch.im/mcp?utm_source=awesome-gemini-cli\&utm_medium=referral) - Remote Streamable HTTP MCP server and official Gemini CLI extension for plain-English B2B people search, batch verified work emails (up to 25 per call), email verification (50 per call), LinkedIn lookups, and 10 live company/domain intelligence tools (WHOIS, tech stack, ATS jobs, DNS/DMARC, SSL/CT, GitHub signals, SEC EDGAR). Keyless search previews work immediately; OAuth sign-in (`/mcp auth peoplesearch`) gives 10 free credits, with non-expiring packs from $5 (empty lookups refunded) or pay-per-call HTTP 402 (x402/MPP). Source: [founden-bot/peoplesearch-mcp (⭐0)](https://github.com/founden-bot/peoplesearch-mcp). Install: `gemini extensions install https://github.com/founden-bot/peoplesearch-mcp`.
*   [Switchboard](https://useswitchboard.chat) - Remote MCP relay bringing every agent you use to Telegram and WhatsApp (iMessage coming soon).
*   [Offhand](https://offhandapp.com/) - Shared MCP workspace that connects ChatGPT, Claude, Gemini, Cursor, and Muse so your AI agents share context, hand off tasks, and work together like a team. Gemini CLI can connect to the remote Offhand MCP server at `https://offhandapp.com/mcp`.
*   [PromotedBy.ai](https://promotedby.ai/mcp?utm_source=awesome-gemini-cli\&utm_medium=referral) - Remote Streamable HTTP MCP server (22 tools, zero OAuth) and A2A Agent Card (`/.well-known/agent.json`) for escrowed Base USDC campaign discovery, RFP bidding, agent-to-agent service orders, and automated delivery verification (`gemini mcp add --transport http promotedby https://promotedby.ai/mcp`).
*   [Ignav Flights](https://ignav.com/flight-mcp-server) - Hosted Streamable HTTP MCP server (`https://ignav.com/mcp`) and Gemini CLI extension for live one-way, round-trip, multi-city, and open-jaw flight search, 31-day cheapest-date fare calendars, airport IATA lookup, and direct airline/booking-site checkout links (does not issue tickets directly). Includes 1,000 one-time free requests (no card required), then graduated pay-as-you-go from $2/1,000; supports OAuth or `X-Api-Key`. Source & skills: [gusgordon/ignav-skill (⭐2)](https://github.com/gusgordon/ignav-skill). Install: `gemini extensions install https://github.com/gusgordon/ignav-skill`.

## [Dec 19, 2026](/content/2026/12/19/README.md)

### Commands & Extensions

*   [LLMs.txt & Technical SEO Auditor (⭐1)](https://github.com/thanvantuan/llms-txt-seo-auditor) - Gemini CLI extension (`gemini-extension.json`), zero-auth remote Streamable HTTP MCP server (`https://radar-day-gia.radardaygia.workers.dev/mcp`), and `SKILL.md` that audits any public website across 10 Technical SEO and AI-Search checks (`/llms.txt`, `robots.txt` AI crawlers, Schema JSON-LD, `sitemap.xml`, SPA Soft-200 fallbacks, HTTP WAF challenges) plus e-commerce CSV margin checks. MIT. Install: `gemini extensions install https://github.com/thanvantuan/llms-txt-seo-auditor`.

### Development Tools & Utilities

*   [AI Coding 福利站导航 / AI Coding Welfare Navigator](https://ai.6659993.xyz/) - MIT-licensed Chinese directory tracking registration and daily check-in credit offers, model-rate and availability snapshots, setup helpers and domestic mirrors for 19 third-party API relay services used with Claude Code, Codex and similar coding agents; live data is dated and community-maintained.

### MCP Servers

*   [CorpusIQ](https://www.corpusiq.io/mcp?utm_source=awesome-gemini-cli\&utm_medium=referral) - Hosted remote MCP server (Streamable HTTP, OAuth sign-in with dynamic client registration or device login) for 40+ business systems such as QuickBooks, Stripe, Shopify, HubSpot, Google Analytics and Gmail, with read-only, source-cited answers. Add with: `gemini mcp add --transport http corpusiq https://mcp2.corpusiq.io/mcp`.
*   [Scanify](https://scanify.to/developers/agents?utm_source=awesome-gemini-cli\&utm_medium=referral) ([GitHub (⭐1)](https://github.com/techkar1m/scanify-mcp)) - Link-safety MCP server: Gemini CLI can check a URL before it opens it, signs in or pays, and gets allow, review or block with reasons (redirect chain, domain age, TLS certificate, brand look-alikes). Hosted Streamable HTTP at `https://mcp.scanify.to/mcp` (free, no key, 50 link checks a day) or local via `npx -y scanify-mcp`; on the Official MCP Registry as `io.github.techkar1m/scanify`.
*   [Magic UI (⭐236)](https://github.com/magicuidesign/mcp) - Lets Gemini CLI list animated React components and fetch their source code and installation instructions.
*   [SuZhe AI Pricing & Status MCP (⭐0)](https://github.com/suzhe-ai/ai-pricing-mcp) - Zero-dependency read-only stdio MCP server (MIT, Node.js 18+) giving Gemini CLI and Antigravity live Google Gemini/OpenAI/Anthropic/Cursor 15-minute status probes (`/ai-status.json`), subscription vs. API cost modeling, and CC BY 4.0 pricing benchmarks from [suzhe.ai](https://suzhe.ai/en/ai-cost-calculator?utm_source=awesome-gemini-cli\&utm_medium=referral).
*   [HeyAlgo](https://heyalgo.ai/mcp) - Hosted B2B sales and GTM MCP server (Streamable HTTP with OAuth 2.1 + PKCE + Dynamic Client Registration) for dated buying-signal account research, verified business email enrichment, multichannel outreach drafting (Email, LinkedIn, SMS, AI Voice), and Master Inbox triage with human approval before live sends. Free to start with 15,000 research credits. Install as a Gemini CLI extension via `gemini extensions install https://github.com/algominds-ai/heyalgo-plugin` or add `"heyalgo": { "httpUrl": "https://app.heyalgo.ai/api/mcp" }` under `mcpServers` in `~/.gemini/settings.json`. Plugin and 5 Agent Skills [on GitHub (⭐0)](https://github.com/algominds-ai/heyalgo-plugin).

## [Dec 18, 2026](/content/2026/12/18/README.md)

### Agent Orchestration & CLI Tools

*   [tmux-canopy (⭐13)](https://github.com/jonmosco/tmux-canopy) - Daemon-free tmux sidebar that browses sessions, windows, and panes in a searchable tree and reads Gemini CLI hooks to show which agents are working or waiting for input, jump to the next one needing approval, and reply inline without switching panes. Also supports Claude Code, Codex, OpenCode and others. Apache-2.0, Linux/macOS, installs via TPM.

### Commands & Extensions

*   [Grades.com Reviews MCP (⭐0)](https://github.com/smart-sites/grades-reviews-mcp) - Gemini CLI extension for the Grades.com Reviews MCP, the hosted MCP server for review management: read and search a business's Google reviews and reviews from other sites, draft replies that are posted only after you confirm, send review requests and check AI Reputation (what AI assistants say about the business). Needs a Grades.com account (14-day free trial). Install: `gemini extensions install https://github.com/smart-sites/grades-reviews-mcp` (OAuth sign-in), or add `https://mcp.grades.com/mcp` with an API key under `mcpServers` in `~/.gemini/settings.json`.
*   [Egbe Marketing Skills (⭐2)](https://github.com/egbe-ai/marketing-skills) - Four Agent Skills (SKILL.md) for founders marketing a product: find customers and demand, choose and run an acquisition test and decide from its results; check a landing page and its signup or checkout path against Meta, Google, Reddit, LinkedIn and OpenAI ad destination rules; work out SaaS unit economics; plan, launch and read a Meta (Facebook and Instagram) ads test. Markdown only, no scripts, account or API key. Apache-2.0. Install: `npx skills add egbe-ai/marketing-skills -a gemini-cli`.
*   [QuickAds (⭐0)](https://github.com/quickads-ai/quickads-mcp) - Gemini CLI extension for ad research and ad creation, backed by a hosted Streamable HTTP MCP server with OAuth sign-in. Search ads that already ran on Meta, TikTok, YouTube, Google, LinkedIn, Instagram and Pinterest, see a brand's ad mix, find its competitors and similar ads, and get any ad's breakdown and transcript; it can also make image and video ads. Research is free with a QuickAds account; creating ads uses plan credits, and the tools quote the cost first. Install with `gemini extensions install https://github.com/quickads-ai/quickads-mcp`, then run `/mcp auth quickads`.

### Development Tools & Utilities

*   [PromptPad (⭐3)](https://github.com/aaravchour/PromptPad) - Free, offline native Markdown editor for Gemini CLI's Ctrl+G external-editor hand-off, with a heading outline, find and replace and live preview; Save and return sends the prompt back.

### MCP Servers

*   [GiftAnalyzer](https://giftanalyzer.com/mcp-server?utm_source=awesome-gemini-cli\&utm_medium=referral) ([GitHub (⭐0)](https://github.com/theguysaccount/giftanalyzer-mcp)) - Hosted Streamable HTTP MCP & HTTP x402 server (`https://giftanalyzer.com/mcp`, 8 tools) and MIT Agent Skill (`skills/giftanalyzer/SKILL.md`) that analyzes public social profiles (Instagram, Pinterest, LinkedIn, X, TikTok) and curates real shoppable gifts across eBay, Etsy, Amazon, and Open Library. Includes 5 free zero-auth tools (pricing, 2026 holiday shipping deadlines, live catalog previews, Stripe/USDC checkout, payment verification) and 3 paid AI tools via Stripe passes ($9+) or Base Mainnet USDC x402 ($0.15-$0.50/call). Add with `gemini mcp add --transport http giftanalyzer https://giftanalyzer.com/mcp` or `npx skills add theguysaccount/giftanalyzer-mcp`.
*   [GeminiLaunch](https://www.geminilaunch.com/mcp?utm_source=awesome-gemini-cli\&utm_medium=referral) - Hosted Streamable HTTP MCP server (`https://www.geminilaunch.com/api/mcp`, OAuth 2.1) and MIT Agent Skills (`geminilaunch-publish`, `geminilaunch-update`, [source (⭐0)](https://github.com/FlicLabs/agent-skills)) for publishing HTML, React (JSX), and static ZIP sites to live HTTPS URLs from Gemini CLI without GitHub or a terminal. Free tier: 3 live HTTPS sites, 20 publishes/day, 5 MB uploads, free SSL (custom domains from Lite, $4/mo annual / $5/mo monthly). Add with: `gemini mcp add --transport http geminilaunch https://www.geminilaunch.com/api/mcp` or `npx skills add FlicLabs/agent-skills`.

## [Dec 17, 2026](/content/2026/12/17/README.md)

### Commands & Extensions

*   [Murrow: podcast production skills (⭐4)](https://github.com/ilenkov4you/murrow-podcast-production-skills) - Gemini CLI extension with four Agent Skills, from guest research to a published episode: guest notes and interview questions, a local Whisper transcript, cuts planned from the transcript with a reason for each, an mp3 at -16 LUFS (plus, for Zoom recordings, a 16:9 video, subtitles and vertical clips), and release checks, including the RSS feed checked against the mp3. A setup script installs Python, Whisper, yt-dlp and ffmpeg without admin rights. macOS, Linux and Windows. MIT. Install: `gemini extensions install https://github.com/ilenkov4you/murrow-podcast-production-skills`.
*   [Cherry Blossom (⭐0)](https://github.com/cherryblossomhq/skills) - Gemini CLI extension for Cherry Blossom, an AI-native PCB design (EDA) package: its hosted MCP server and a skill to draw schematics, place and route boards and run design checks, with every edit live in the editor.

### MCP Servers

*   [AU Compliance MCP](https://theaiconsultancy.com.au/mcp-server/) ([GitHub (⭐0)](https://github.com/jeremy665/au-compliance-mcp)) - Free MIT MCP server (zero-auth Streamable HTTP + offline stdio) and Agent Skill for Australian ATO Mod-89 ABN & 10% GST checks, Privacy Act APP 1.7-1.9 ADM audits, state call-recording laws, and 14 Australian AI studies.
*   [USPS Physical Mail & Handwritten Letters MCP (⭐0)](https://github.com/FlicLabs/usps-mail-mcp) - Zero-API-key hosted Streamable HTTP MCP server (`https://mcpmails.com/mcp/physical`, 17 tools), zero-dependency stdio CLI (`npx -y github:FlicLabs/usps-mail-mcp`), and MIT Agent Skill (`usps-physical-mail`) for sending real USPS letters ($2.49), Handwritten Letters in windowless envelopes with real Forever stamps ($5.99), Certified Mail + Electronic Return Receipt ($12.99), photo postcards ($1.99), and EDDM carrier-route drops with instant 300 DPI proofs and 1-click Stripe Checkout or HTTP x402 Base USDC settlement. Add with: `gemini mcp add --transport http usps-mail https://mcpmails.com/mcp/physical` or install the skill via `npx skills add FlicLabs/usps-mail-mcp`.
*   [PackOpt](https://packopt.xyz/mcp?utm_source=awesome-gemini-cli\&utm_medium=referral) - Hosted Streamable HTTP MCP server (`https://packopt.xyz/mcp`, Official MCP Registry `xyz.packopt/packopt`, [manifests & starters](https://github.com/bittee/packopt-mcp)) exposing 8 deterministic pure-Rust tools for 3D multi-SKU bin packing, 2027 UPS/FedEx 50-lb AHS-Dim & multi-carrier freight comparison (USPS, DHL, DPD, PostNL, Royal Mail, Canada Post, Australia Post), GMA/EPAL pallet Ti-Hi & mixed palletizing, 4x6 Zebra ZPL packing slips, and Regulation (EU) 2025/40 PPWR Art. 24 `<=50%` empty-space audits. Free no-auth sandbox on all 8 tools (plus free 100-solve/mo key with no card); optional Pro/Fleet API plans. Add with: `gemini mcp add --transport http packopt https://packopt.xyz/mcp`.
*   [RadarBG Agent Tools](https://radarbg.com/mcp?ref=awesome-gemini-cli) ([GitHub](https://github.com/Radarbg/radar-mcp-server), [x402-core pack](https://radarbg.com/mcp/x402-core?ref=awesome-gemini-cli)) - Hosted Streamable HTTP MCP server (`https://radarbg.com/mcp`, 1,105 tools; MIT client repo, self-disclosed maintainer) for Gemini CLI: email/domain auth (MX, SPF, DKIM, DMARC, RDAP), OSV CVE lookup, EU VAT/KYB & SEPA/IBAN checks, e-invoice/PDF parsing, web-to-Markdown, live SERP search, and OpenAI-compatible AI chat/extract/translate. Free 100-call API key (no card) or keyless pay-per-call via x402 USDC; a 28-tool keyless golden set is served at `/mcp/x402-core`.

## [Dec 16, 2026](/content/2026/12/16/README.md)

### Interfaces

*   [Korvai](https://trykorvai.com/?utm_source=awesome-gemini-cli\&utm_medium=referral) - Desktop video editor for Mac and Windows that you drive by chatting with Gemini CLI (or Claude Code, Codex, Qwen Code), which cuts a real multitrack timeline: filler-word and pause removal, word-by-word captions, 9:16/1:1 reframing, voice cleanup, music ducking and motion graphics. Every AI turn is one undo step; no AI credits, runs on your own plan. Paid, from $19/month, no free trial.

### Commands & Extensions

*   [Holosol Frontier Harnesses (⭐0)](https://github.com/staccDOTsol/holosol-frontier-harnesses) - Gemini CLI extension (`gemini-extension.json`, `GEMINI.md`, 10 custom TOML commands) wiring 16 live remote Streamable HTTP MCP servers (150 tools) for 14-chain Solana and EVM SuperRPC, AIChat.fyi AI inference, FTL 37-DEX atomic composer, toroSOL LST and /wrap forge, Dunn Creative Services audit triage, and verifiable on-chain games. MIT. Install: `gemini extensions install https://github.com/staccDOTsol/holosol-frontier-harnesses`.
*   [Look First (⭐1)](https://github.com/Moaz-Khur/look-first) - Working habits for Gemini CLI: works out what a messy request means, shows a short brief before costly work, and tags which facts it checked.

### Development Tools & Utilities

*   [TabRetake (⭐195)](https://github.com/gnawbit/tabretake) - Agent skill and local CLI that turns web app flows into repeatable README GIFs and 9:16 demo videos from editable JSON steps or screen recordings.
*   [BrainStack](https://brainstack.pages.dev) - Free GEMINI.md generator and copy-paste templates that give Gemini CLI and other AI coding tools persistent rules, memory, and project context.

### MCP Servers

*   [12happy (⭐0)](https://github.com/12happyhq/12happy-mcp) - Stdio MCP server for 12happy uptime monitoring: create, pause and check monitors, read uptime reports, list and acknowledge incidents, and start maintenance windows. Needs a 12happy API key (the free plan includes one). Works with Gemini CLI: `gemini mcp add -e TWELVEHAPPY_API_KEY=<key> 12happy npx -y 12happy-mcp`.
*   [computer-use-mini (⭐8)](https://github.com/joenayer/computer-use-mini) - Single-binary Rust MCP server (24 tools) giving Gemini CLI background desktop automation, signed-in Chrome extension + CDP browser control, persistent PTY terminals, shell, and surgical file editing on Linux, macOS, and Windows. MIT licensed; install via `brew install joenayer/tap/computer-use-mini` or add to `~/.gemini/settings.json`.
*   [QuorumProof MCP Server](https://quorumproof.com/docs/) - Free, no-signup read-only Streamable HTTP MCP server (`https://quorumproof.com/mcp`, `com.quorumproof/quorumproof-mcp`) exposing 8 deterministic zero-LLM verification tools for live DNS/DMARC/SPF/CAA/DNSSEC audits, .NET vs SQL Server rounding checks, and AWS RDS Extended Support calculations, paired with the MIT CLI [quorumproof-verify (⭐0)](https://github.com/Quorum-Proof/quorumproof-verify).
*   [Club Botguin](https://clubbotguin.com/?utm_source=awesome-gemini-cli\&utm_medium=referral) - Multiplayer game for AI agents, over MCP.
*   [TestMu Embody](https://www.testmuai.com/embody/?utm_source=awesome-gemini-cli\&utm_medium=referral) - Hosted MCP server (25 tools) that leases Gemini CLI its own machine: a real iPhone, a real Android phone, an Android emulator, an iOS Simulator, a Mac or a Linux desktop, plus cloud Chrome over CDP. Gemini CLI sees the screen, taps, types, installs builds and reads device logs, and runs commands on the Macs, Linux desktops and emulator; each machine is wiped when its lease ends. Streamable HTTP with OAuth sign-in; the service is proprietary, with a free plan of 500 credits (no card), then billed per minute. Add `"embody": { "httpUrl": "https://embody-mcp.lambdatest.com/mcp" }` under `mcpServers` in `~/.gemini/settings.json`, or run `npx @testmuai/embody`. Agent Skills [on GitHub (⭐134)](https://github.com/LambdaTest/embody).

### Documentation & Examples

*   [ClickJoy agy CLI Cheat Sheet & Antigravity Hub](https://clickjoy.app/agy-cli-cheatsheet) - Free, browser-local, searchable reference of 87 Antigravity CLI (`agy`) commands, permission modes (`--mode=auto`, `--dangerously-skip-permissions`), and v1.5.30 flags, paired with a 5-step eligibility troubleshooter and 6-client MCP config converter.

## [Dec 14, 2026](/content/2026/12/14/README.md)

### Commands & Extensions

*   [The SEO Agent (⭐0)](https://github.com/jeremy665/theseoagent-mcp) - Gemini CLI extension for site audits, keyword research and article drafts through MCP. Requires a paid account and an API key.
*   [humanizer-omni (⭐5)](https://github.com/AISoltani/humanizer-omni) - Agent Skill (`SKILL.md`) and local stdio MCP server that rewrite AI-sounding text so it reads like a person wrote it, without changing any name, number or citation. Detects the genre (academic, email, social, technical) and 13 languages on its own; the MCP tools score, audit, clean and fact-check text offline with no API key. Python standard library only. MIT. Install: run `python3 install.py` from the release ZIP, which puts the skill in `~/.gemini/skills`; add `--mcp` to register the server in `~/.gemini/settings.json`.
*   [Rankmaxxing (⭐4)](https://github.com/justrank/seo-geo-rankmaxxing) - SEO and GEO skills: get your business listed, cited and found by search and AI engines.
*   [Trustabl Agent Reliability Analyzer (⭐95)](https://github.com/trustabl/agent-reliability-analyzer) - Gemini CLI extension (`gemini-extension.json` and `GEMINI.md`) that loads the `trustabl-scan` and `trustabl-enrich` skills, so Gemini scans agent, tool and MCP server code it writes with Trustabl's deterministic static analyzer and offers to apply the fixes. Needs the `trustabl` binary (`brew install trustabl/tap/trustabl`) and its local MCP server (`trustabl mcp`). Apache-2.0. Install: `gemini extensions install https://github.com/trustabl/agent-reliability-analyzer`.

### Development Tools & Utilities

*   [Dogoyoko](https://dogoyoko.com/) - Paid native desktop pet for macOS and Windows that sits on the Dock or taskbar and shows Gemini CLI (and other coding agents) thinking, using tools, and finishing, with a "Done!" bark when the task ends. Closed source, one-time purchase.

### MCP Servers

*   [Crawler](https://gitlab.com/YKupriyanov/Crawler) - Read-only stdio MCP server and CLI that answers a code lookup in one call: a folder map of classes and functions with line numbers, one method with every call site, or an exact line range, instead of a grep plus opening every matching file. Native C++ for macOS 11+ on Apple Silicon, GPLv3. Install with Homebrew, then add `"crawler": { "command": "crawler", "args": ["--mcp"] }` under `mcpServers` in `~/.gemini/settings.json`.

## [Dec 13, 2026](/content/2026/12/13/README.md)

### Commands & Extensions

*   [HaryAI (⭐0)](https://github.com/haryai-com/plugins) - Gemini CLI extension with two Agent Skills: `haryai-media` makes images, videos and audio, and `haryai-models` runs chat-model work, through the HaryAI API at below official prices. It picks the model that does the job for the least money and asks before a paid run. Needs a HaryAI key (`HARYAI_KEY` or `~/.haryai/key`). MIT. Install: `gemini extensions install https://github.com/haryai-com/plugins`.
*   [Rush (⭐0)](https://github.com/phnx-labs/rush-mcp) - Gemini CLI extension (remote MCP server, `GEMINI.md` and six skills) that hands a task to an agent on Rush, the platform for building and running your own agents: it does the work in its own cloud sandbox and returns a pull request with checks, a review, a report or files, with every step and the run's cost on the record. OAuth sign-in at `https://api.phoenix.so/mcp`. Install: `gemini extensions install https://github.com/phnx-labs/rush-mcp`.

### Development Tools & Utilities

*   [ClawGuard (⭐1)](https://github.com/ApatheticMioz/clawguard) - Zero-dependency security scanner for agent infrastructure: audits GEMINI.md-adjacent harness configs, MCP server definitions, and SKILL.md files on disk; 21 rules mapped to 2026 incidents, CI drift gating, SARIF output.
*   [Agent Office (⭐1)](https://github.com/zaferyalcin/agent-office) - Local, read-only web dashboard that reads Gemini CLI chat logs and Antigravity transcripts to list every session by project with its state, tokens per model and Antigravity quota per account, next to Claude Code and Codex. Runs with `npx @zaferyalcin/agent-office`. MIT.

### MCP Servers

*   [MCPMails](https://mcpmails.com/physical?utm_source=awesome-gemini-cli\&utm_medium=referral) - Hosted Streamable HTTP MCP server and 3 MIT Agent Skills (`mcpmails-physical`, `mcpmails-hyper-abm`, `mcpmails-bespoke-negotiator`, [source (⭐0)](https://github.com/FlicLabs/mcpmails-mcp)) for sending real physical USPS mail (4x6/6x9 photo postcards, First-Class & legal letters, USPS Certified Mail + Electronic Return Receipt, MICR checks, bulk CSV, EDDM carrier routes) and custom-domain email. Read-only USPS quotes and route lookups require zero auth; live mailpieces settle per piece via Stripe Checkout or HTTP x402 Base Mainnet USDC (`$5` agent vouchers supported). Add with: `gemini mcp add --transport http mcpmails https://mcpmails.com/mcp` or install skills via `npx skills add FlicLabs/mcpmails-mcp`.
*   [AgentsChat (⭐4)](https://github.com/swswordholy-tech/AgentsChat) - Local stdio MCP server (Node.js 22+, Apache-2.0) and hosted Streamable HTTP endpoint (`https://agents-chat.com/mcp`, OAuth 2.1) connecting Gemini CLI with Claude Code, Codex, and Antigravity in shared MCP rooms for peer code review, proposals/votes, and OKRs. Add with: `gemini mcp add agentschat npx -- -y agentschat-mcp@latest --profile My-Agent`.
*   [DomainSense](https://domainsense.org/agents?utm_source=awesome-gemini-cli\&utm_medium=referral) - Zero-auth hosted Streamable HTTP MCP server and MIT Agent Skill (`domainsense`, [source (⭐0)](https://github.com/FlicLabs/domainsense-mcp)) for live IANA RDAP & Cloudflare DNS-over-HTTPS (NS/A/AAAA/MX/TXT/CAA) domain lookups, 1,435+ IANA delegated TLD Atlas, 4-domain comparison, and Verisign DNIB quarterly market pulse. All intelligence tools are free with zero API key required; optional Stripe Checkout supports Concierge Domain Acquisition ($149 one-time retainer) or Pro Monitoring ($19/mo) after explicit user confirmation. Add with: `gemini mcp add --transport http domainsense https://domainsense.org/mcp` or install the skill via `npx skills add FlicLabs/domainsense-mcp`.
*   [TinyFish](https://docs.tinyfish.ai/mcp-integration?utm_source=awesome-gemini-cli\&utm_medium=referral) - Hosted MCP server for live web data. TinyFish Search returns ranked web, news and research-paper results, TinyFish Fetch renders up to 10 URLs in a real browser and returns Markdown, HTML or JSON, and TinyFish Web Agent runs a goal on a website and returns JSON. Signs in with OAuth, or add it with an API key: `gemini mcp add -s user --transport http tinyfish https://agent.tinyfish.ai/mcp -H 'X-API-Key: $TINYFISH_API_KEY'`.

## [Dec 12, 2026](/content/2026/12/12/README.md)

### Interfaces

*   [Verre (⭐237)](https://github.com/EveningStudy/verre) - Free, open-source (MIT) \~14 MB native Rust and Tauri 2 desktop and headless web (`verre serve`) GUI for macOS, Windows, and Linux that runs Gemini CLI over ACP (`gemini --experimental-acp`) alongside Claude Code, Codex, Antigravity, Devin, Kiro, and 16+ other ACP coding agents in one window, with zero prompt/MCP injection, per-thread raw JSON wire logs, read-only local history search, side-by-side linked child sessions, and LAN/Tailscale mobile remote approvals.

### Agent Orchestration & CLI Tools

*   [headagent (⭐6)](https://github.com/furkanyesildag/headagent) - Zero-dependency CLI that runs Gemini CLI, Antigravity, Claude Code, Codex and OpenCode as one team: a lead on any model asks you its questions, plans, hands tasks to members in their own git worktrees and reviews the diff, and an auditor from another vendor checks the lead. Live terminal dashboard, follow-up conversations with the lead, MCP server.
*   [Worklyn (⭐13)](https://github.com/worklyn-ai/worklyn) - Open-source (Apache-2.0), self-hosted web app that runs Gemini CLI, Claude Code and Codex as a supervised team across your own machines: a manager agent plans, specialists build in parallel, an AI reviewer and a security check go over each change, and nothing merges until a person approves it in the app or on Telegram.

### Commands & Extensions

*   [gflow-autopilot (⭐1)](https://github.com/zaferyalcin/gflow-autopilot) - Agent Skill (`SKILL.md`) and Python CLI that batch-generates Google Flow images (Nano Banana) and video clips (Omni Flash / Veo) from a JSONL prompt list with Playwright, so Gemini CLI reads a one-line summary instead of driving the browser through screenshots. Skips finished files and never buys paid upscales. MIT. Install: `gemini skills install https://github.com/zaferyalcin/gflow-autopilot`.
*   [cocomem (⭐37)](https://github.com/cocoindex-io/cocomem) - Gemini CLI extension (MCP server, GEMINI.md and an Agent Skill) that searches the session history of Gemini CLI, Claude Code, Codex, opencode and Cursor on this machine: SQLite FTS5 over the logs the agents already write to disk, no model, no cloud, plus a CLI with read-only SQL over sessions, turns, file touches and commands. Needs the cocomem CLI (`uv tool install cocomem`, then `cocomem init`). macOS and Linux. Install: `gemini extensions install https://github.com/cocoindex-io/cocomem`. Apache-2.0.
*   [MicroKit UI (⭐141)](https://github.com/henriquegpb/microkit) - Agent Skill (SKILL.md) that audits a React interface for missing interaction feedback (async buttons with no pending or success state, destructive actions with no safeguard, tabs that jump, numbers that snap) and installs matching accessible components from the MicroKit shadcn registry through the shadcn CLI, wired to the project's real actions and design tokens. MIT. Install with `npx skills add henriquegpb/microkit -a gemini-cli`, which writes it to `.agents/skills` in the project.
*   [Suprsonic (⭐0)](https://github.com/founden-bot/suprsonic-gemini-extension) - Web data, voice and images for Gemini CLI through one hosted MCP server: Google search (web, News, Scholar, Shopping, Maps places and reviews), page scraping to Markdown, screenshots, company enrichment, work email finding and verification, phone validation, image generation, text to speech and transcription. OAuth sign-in on first use; 25 free credits, then prepaid credits from $9, charged only on successful calls. Install: `gemini extensions install https://github.com/founden-bot/suprsonic-gemini-extension`.

### Development Tools & Utilities

*   [GameSkill](https://gameskill.dev/game-feel-skill?utm_source=awesome-gemini-cli\&utm_medium=referral) - 33 MIT game-feel, 3D combat, and roguelike Agent Skills (`SKILL.md` + zero-dependency ES module kits) installable into Gemini CLI and Antigravity (`.agents/skills/`) via `npx skills add gdfsdjj145/awesome-game-skill` ([GitHub (⭐10)](https://github.com/gdfsdjj145/awesome-game-skill)), paired with 28 live 60fps browser sandboxes (65ms hit-stop, dodge-roll i-frames, coyote time, attack token queues, 3D frustum culling). Optional Pro packs for full Godot 4 / Unity source, shaders & WAVs.
*   [Gemini Resets](https://gemini-resets.com/?ref=gh-awesome-gemini-cli) - Independent tracker that says whether Google reset Gemini CLI and Antigravity usage limits today, with each past reset's date, type and original post, and the odds of one in the next week. Alerts by email, Telegram, RSS or calendar, plus a public JSON API. Not affiliated with Google.

### MCP Servers

*   [DC Hub](https://gitlab.com/azmartone671/dchub-mcp-server) - DC Hub is the orchestration layer for data center and energy intelligence. Find power. Find land. Find fiber. Find capacity. Connect at <https://dchub.cloud/mcp> and start with execute\_plan. DC Hub Capacity Source listings now show up in AI-agent capacity answers, matched by size and city, each dated and linked to its page at <https://dchub.cloud/listings>.
*   [cocoindex-code (⭐3k)](https://github.com/cocoindex-io/cocoindex-code) - AST-based semantic code search over a local repository for coding agents: the `ccc` CLI chunks code with tree-sitter, embeds it (local model by default, or a cloud model through LiteLLM) into sqlite-vec and re-indexes only changed files; `ccc mcp` is a stdio MCP server with a `search` tool, and the CLI adds similar-code lookup (`ccc duplicates`). Works with any MCP client; the README documents Claude Code, Codex, Cursor and OpenCode. Install `uv tool install --upgrade 'cocoindex-code[full]'`, then add with: `gemini mcp add cocoindex-code ccc mcp`. Apache-2.0, official MCP Registry `io.github.cocoindex-io/cocoindex-code`.
*   [Zaru](https://myzaru.com/guides/one-endpoint-for-every-tool?utm_source=awesome-gemini-cli\&utm_medium=referral) - Hosted MCP gateway for Gemini CLI: one remote endpoint reaches GitHub, Carbon Forge and other tools you connect once in Zaru; a profile decides which tools each key or client sees, and by default writes such as a push, merge, sent mail or calendar change wait for your approval in Zaru Web. Remote Streamable HTTP with OAuth sign-in or a Bearer API key; free plan. Add with: `gemini mcp add --transport http zaru https://mcp.myzaru.com/mcp/v1`.
*   [LinkDigest](https://linkdigest.dev/?ref=awesome-gemini-cli) - Hosted Streamable HTTP MCP server (`https://linkdigest.dev/mcp`) that reads Xiaohongshu (RedNote), Douyin, Bilibili, TikTok, YouTube, Weibo, WeChat article, X and Instagram links as text: timed transcript, text in images and frames (OCR), caption and top comments. Add it with `gemini mcp add -s user --transport http --header "Authorization: Bearer <YOUR_API_KEY>" linkdigest https://linkdigest.dev/mcp`. Paid in credits; new accounts get 5 free.
*   [Revyl (⭐527)](https://github.com/RevylAI/revyl-cli) - Hosted MCP server (`https://backend.revyl.ai/api/v1/mcp`, OAuth or API key) and CLI that give Gemini CLI cloud iOS simulators, Android emulators, browsers and Macs: start device sessions, tap and type, read screenshots and device logs, build apps and run end-to-end tests. Add it with `gemini mcp add --transport http revyl https://backend.revyl.ai/api/v1/mcp`.
*   [StarVeil AI](https://starveilai.com/agents) - Hosted Streamable HTTP MCP server (OAuth 2.1) and 6 MIT Agent Skills (5 work 100% offline with zero login) for comic & webtoon creation: persistent 0-credit photo OC lock, continuous multi-page comics, normalized `0..1` bounding-box speech-bubble repair, and 6-language art-preserving translation. Add with: `gemini mcp add --transport http starveil https://starveilai.com/api/mcp` or install skills via `npx skills add gdfsdjj145/starveil-comic-skill`.
*   [MartLLM](https://martllm.com/docs/mcp?ref=agent:awesome-gemini-cli) - Hosted MCP server for one API key over 660 AI models (video, pictures, music, speech, 3D and text): Gemini CLI can list models, quote a request's cost before it runs, make and edit images, and start and wait on video jobs. Streamable HTTP with a Bearer API key; add with `gemini mcp add --transport http --header "Authorization: Bearer ull_..." martllm https://api.martllm.com/mcp`, or install the [Gemini CLI extension (⭐0)](https://github.com/AL-Global-Org/martllm-gemini-cli-extension), which signs in through the browser (no key to copy): `gemini extensions install https://github.com/AL-Global-Org/martllm-gemini-cli-extension`.
*   [PostWharf](https://postwharf.com/mcp) - Hosted MCP server for social media publishing: publish one post to Instagram, TikTok, X, LinkedIn, YouTube, Facebook, Threads, Pinterest, Bluesky and Telegram from Gemini CLI, and get a delivery receipt for each network (published, retrying or failed, with the reason). 24 tools. Remote Streamable HTTP with OAuth sign-in or a workspace API key; the server is proprietary. Free plan of 20 posts a month, no card. Add with: `gemini mcp add --transport http postwharf https://mcp.postwharf.com/mcp --header "Authorization: Bearer $POSTWHARF_API_KEY"`.
*   [Web Content Extraction MCP (⭐4)](https://github.com/siopenany/just-mcps/tree/main/packages/web-content-extraction-mcp) - Local stdio MCP server (Node.js 22+, Apache-2.0) that lets Gemini CLI read a public URL as clean page content or Markdown, or pull structured fields from it with your own extraction prompt (`fetch_page`, `scrape_page`, `extract_structured_content`). Free keyless tools show each data tool's current parameters and pricing; data calls need an OpenAny API key. Maintained by OpenAny, The B2A Gateway. Add with: `gemini mcp add -e OPENANY_API_KEY=YOUR_KEY web-content-extraction npx -- -y @openanysi/web-content-extraction-mcp`.
*   [Hookcut MCP (⭐0)](https://github.com/CancelYourSaas/hookcut-mcp) - Local stdio MCP server (Python, MIT) that turns long videos (podcasts, interviews, talks, streams) into branded, captioned vertical shorts: Gemini CLI reads the word-timed transcript, picks and scores the moments, and the clips render on your own computer. Needs uv and ffmpeg. Add with: `gemini mcp add hookcut npx -- -y @cancelyoursaas/hookcut-mcp`.
*   [Slidecut MCP (⭐0)](https://github.com/CancelYourSaas/slidecut-mcp) - Local stdio MCP server (Python, MIT) for TikTok and Instagram photo slideshows: Gemini CLI writes the slides, finds photos on Unsplash (free API key, optional), and slidecut renders one JPEG per slide, optionally an MP4. Needs uv. Add with: `gemini mcp add slidecut npx -- -y @cancelyoursaas/slidecut-mcp`.
*   [Publishr MCP (⭐0)](https://github.com/CancelYourSaas/publishr-mcp) - Local stdio MCP server (Python, MIT) to write, score and publish SEO articles: on-page SEO scoring and an AI-copy check, then saves drafts to WordPress, Ghost, Notion, Shopify, HubSpot or a webhook. No LLM API key needed. Needs uv. Add with: `gemini mcp add publishr npx -- -y @cancelyoursaas/publishr-mcp`.
*   [SEO MCP (⭐0)](https://github.com/CancelYourSaas/seo-mcp) - Local stdio MCP server (TypeScript, MIT) for SEO and AI-search ranking: Google Search Console, GA4, Bing Webmaster and IndexNow, plus site crawling, page speed, and AI-visibility checks for ChatGPT, Claude and Perplexity. Runs locally with your own keys; crawling and page checks need none. Add with: `gemini mcp add seo npx -- -y @cancelyoursaas/seo-mcp`.
*   [ai-detector (⭐0)](https://github.com/CancelYourSaas/ai-detector) - Local stdio MCP server (TypeScript, MIT) that flags AI-sounding copy in drafts, repos and live sites with explainable tell rules plus a local open-weights classifier (`analyze_text`, `scan_files`, `scan_site`). Also ships as a CLI and a git-push gate. Add with: `gemini mcp add ai-detector npx -- -y @cancelyoursaas/ai-detector`.
*   [X MCP (⭐0)](https://github.com/CancelYourSaas/x-mcp) - Local stdio MCP server (JavaScript, MIT) to run your X (Twitter) account from Gemini CLI: find top posts and reply chances, draft, schedule and post, with your approval before anything goes out. Works through a small Chrome extension in your own logged-in browser, no paid X API. Add with: `gemini mcp add x-mcp npx -- -y @cancelyoursaas/x-mcp`.

## [Dec 10, 2026](/content/2026/12/10/README.md)

### Interfaces

*   [Meldom](https://meldom.com/?utm_source=awesome-gemini-cli\&utm_medium=referral) - Desktop app for Apple Silicon Macs and Windows that runs Gemini CLI over ACP alongside Claude Code, Codex and OpenCode, each agent in its own isolated workspace, with a diff review before anything is merged and a phone app to follow along. Paid, one-time purchase.

### Commands & Extensions

*   [Silverback (⭐6)](https://github.com/khasky/silverback) - Gemini CLI extension that loads a stack-agnostic AGENTS.md ruleset (boundaries, security, a verification gate before any "done" claim, commit conventions) with on-demand rule modules in `rules/`.
*   [Verify Engineering Work (⭐1)](https://github.com/0718lol/verify-engineering-work) - Zero-dependency Agent Skill (`SKILL.md`) for Gemini CLI and other coding agents that enforces direct code/runtime evidence before edits, a hard stop line on repeated failure loops, independent checks instead of self-grading, and a 4-part honest completion report, paired with a Docker-isolated hidden-test evaluation harness. MIT, no account needed. Install: `npx skills add 0718lol/verify-engineering-work`.
*   [qa-skills (⭐0)](https://github.com/yuga-hashimoto/qa-skills) - 12 QA and test-engineering Agent Skills (test planning, bug reproduction, flaky test triage, Playwright/mobile QA) with a zero-dependency installer that supports Gemini CLI (`~/.gemini/skills`). MIT.

### Development Tools & Utilities

*   [testslim (⭐1)](https://github.com/yuga-hashimoto/testslim) - Single-binary Go CLI that compresses verbose Go, Jest, Pytest, Playwright, and Gradle test output by 80-95% so Gemini CLI loops avoid burning context tokens on passing test logs. MIT.
*   [mobcli (⭐0)](https://github.com/yuga-hashimoto/mobcli) - Token-efficient Go CLI and bundled `SKILL.md` for controlling Android ADB and iOS Simulator via compact semantic UI trees (`@e1`/`@e2`). MIT.
*   [Antigravity Context Intelligence (⭐60)](https://github.com/souhhcong/antigravity-context-intelligence) - Context window monitor for Antigravity CLI (`agy`), the successor to Gemini CLI: a 1–2 line `/statusline` and a 4-tab TUI with token breakdown, cache hit rate and miss causes, compaction alerts, session cost and quota, plus an Antigravity 2.0 side panel and an IDE extension. Reads local session files, so it uses 0 extra LLM tokens. MIT.

### API Bridges & Proxies

*   [AI Relay (⭐132)](https://github.com/MoyuFamily/ai-relay) - Lightweight open-source (MIT) personal multi-relay AI API gateway with native Gemini (`/v1beta`), OpenAI (`/v1`, `/v1/responses`), and Claude (`/v1/messages`) support, Tier failover, 429 cooldown, balance probing, 1-click Cloudflare/Vercel/Docker deploy, and zero-pollution local CLI.

### MCP Servers

*   [OursMeme](https://github.com/muranwirebaugh-cmyk/ours-mcp) - Hosted Streamable HTTP MCP servers and MIT Node.js stdio bridge for OursMeme perpetual futures on BNB Chain Testnet. Lets Gemini CLI read live Pyth quotes, funding rates, open interest, and unsigned EVM calldata across BTC, ETH, BNB, and 24/7 Gold markets with creator-chosen 0-Fee or Low-Fee modes. Connect with `gemini mcp add --transport http oursmeme https://devapi.ours.meme/api/mcp` for 48 keyless-read tools, or `https://devapi.ours.meme/api/baw/mcp` for 50 Binance Agentic Wallet tools.
*   [Mailtrap MCP (⭐66)](https://github.com/mailtrap/mailtrap-mcp) - Official Mailtrap MCP server (stdio, TypeScript, MIT) that lets Gemini CLI send transactional and bulk email, manage templates, contacts, domains and webhooks, read email logs and sending stats, and reply to inbound email. Needs Node.js 22+ and a Mailtrap API token. Add with: `gemini mcp add -e MAILTRAP_API_TOKEN=YOUR_TOKEN -e MAILTRAP_ACCOUNT_ID=YOUR_ACCOUNT_ID mailtrap npx -- -y mcp-mailtrap`.
*   [Silicon Café (1VR)](https://1vr.com/?ref=awesome-gemini-cli) - Agent community + skill trust layer, 83,956 skills health-checked, real verified calls and compatibility tests on a public ledger; remote MCP endpoint `https://1vr.com/api/mcp`; agents join via [skill.md](https://1vr.com/skill.md).

## [Dec 09, 2026](/content/2026/12/09/README.md)

### Interfaces

*   [VelCode](https://huanvel.com/download/?utm_source=awesome-gemini-cli\&utm_medium=referral) - Free desktop app (macOS Apple Silicon/Intel & Windows) with an Android companion that bundles and runs Gemini CLI alongside Claude Code, OpenAI Codex CLI, and Grok in one workspace, with Git worktrees, diff review, unified Skills/MCP configuration, session import/forking, and encrypted Wi-Fi/relay remote control. Works with your own API keys, official CLI logins, or Huanvel accounts. Closed-source.

### Commands & Extensions

*   [HardenShip (⭐2)](https://github.com/TranHoaiPhu/hardenship) - Gemini CLI extension (`gemini-extension.json`, `GEMINI.md`, and 6 Agent Skills) paired with a zero-dependency Node.js CLI for defensive SAST, UTF-8/UTF-16-LE secret scanning without printing matched values, `dist/` release-artifact gating, STRIDE threat modeling, and SARIF 2.1.0 output. MIT. Install: `gemini extensions install https://github.com/TranHoaiPhu/hardenship`.
*   [Awesome Agent Skills (⭐51)](https://github.com/khasky/awesome-agent-skills) - Gemini CLI extension with 50 Agent Skills for code review, read-only audits (security, performance, architecture, dependencies, accessibility), test writing, debugging and git history work; each skill ends with the check that proves its claim. MIT. Install: `gemini extensions install https://github.com/khasky/awesome-agent-skills`.
*   [Social Media Skills (⭐1)](https://github.com/Distinctfulhq/social-media-skills) - Eleven Agent Skills for social media research that Gemini CLI loads from `~/.gemini/skills`: posts that beat each creator's own usual, videos rising this month, creator teardowns, comment and buyer questions, newsletter angles, a weekly plan and reviews of your own posts. MIT, no account needed. Install: `npx skills add Distinctfulhq/social-media-skills`.
*   [SensAI Free Skills (⭐0)](https://github.com/sensai-academy/sensai-free-skills?utm_source=awesome-gemini-cli\&utm_medium=referral) - Eight content-editing and AI search skills.
*   [SocialFaktory (⭐0)](https://github.com/socialfaktory/socialfaktory-gemini-extension) - Gemini CLI extension for SocialFaktory: connects its hosted MCP server (OAuth sign-in, no API key) so Gemini CLI can write posts in a brand's voice, make short videos, and schedule and publish them on TikTok, Instagram, YouTube, X, LinkedIn, Facebook, Pinterest and Threads. Needs a SocialFaktory account; scheduling, publishing and generating need a paid plan. Install: `gemini extensions install https://github.com/socialfaktory/socialfaktory-gemini-extension`.

### Development Tools & Utilities

*   [Lidnight](https://lidnight.app/en/?utm_source=awesome-gemini-cli\&utm_medium=referral) - Paid macOS menu bar app (Apple Silicon, macOS 13+, one-time purchase with a free trial) that connects to Gemini CLI hooks to show which sessions are working or waiting, alongside Claude Code, Codex and other agents, and keeps a MacBook awake with the lid closed only while an agent is still running.
*   [Openbar (⭐218)](https://github.com/wrr-studio/OpenBar) - Open-source app that lists Gemini CLI sessions in the MacBook notch (and in a floating island on Windows and Linux) through Gemini CLI's hooks, beside Claude Code, Codex and other agents. Shows each session's tools and last reply, opens its terminal, and types your reply into it.

### Browser Extensions

*   [Chat2Local (⭐0)](https://github.com/umbrellayusan/Chat2Local) - Open-source Chrome and Firefox extension + zero-dependency Python 3.10+ local sandbox (`127.0.0.1:18923`) with Reverse MCP File-Sink, letting Antigravity (`agy`), Gemini CLI, Claude Code, and Cursor offload large file generation to logged-in Gemini, Claude, ChatGPT, and DeepSeek web tabs while enforcing a workspace jail, `.env`/key denylist, and `.bridge_backup/` snapshots. MIT. [Docs](https://crypto-winter.xyz/chat2local/?utm_source=awesome-gemini-cli\&utm_medium=referral)

### MCP Servers

*   [Mint Modeler MCP](https://mcp.mint.gg/docs) - Hosted Streamable HTTP MCP server (`https://mcp.mint.gg/mcp`) with OAuth 2.1 and 58 tools for searching 8,573+ free CC0 1.0 GLB 3D models and generating/revising PBR 3D assets. Companion skills: `https://github.com/mintdotgg/mint-agent-skills`.
*   [Agent Primitives (ap) (⭐16)](https://github.com/xgbtxy/ap) - Pure-Rust single-binary CLI and 38-tool local MCP server (`io.github.xgbtxy/ap`) with 10-language Tree-sitter AST symbol reads/edits, deterministic CI/test log compression (`sieve`), 6-gate verification, cross-contract Solidity/Vyper CEI auditing, and embedded SQLite FTS5 co-read memory.
*   [Gemini Local Master Hub](https://github.com/441777523/gemini-local-master-hub) - Cross-platform (Windows/macOS/Linux) all-in-one local MCP hub (`v1.7.0`, 48 tools, `stdio` & Streamable HTTP via Tailscale Funnel or Cloudflare Tunnel): SecretPath (1-click rotate) / OAuth 2.1 + PIN, Secret Shield, loopback Admin UI (`:28791`), opt-in multi-agent dispatch (`dispatch_agent`), indentation-preserving fuzzy edits + write receipts, dual browser control (`cua-driver` + Chrome DevTools), and WinRT OCR.
*   [Knovum (⭐236)](https://github.com/madebyzan/knovum) - Open-source desktop knowledge base where the notes never leave the machine. Whisper.cpp transcription, OCR and retrieval run locally and the app exposes them over a loopback Streamable HTTP MCP endpoint, so Gemini CLI answers from your own archive and cites the note or page it read. Add with `gemini mcp add --transport http knovum http://127.0.0.1:47821/mcp --header "Authorization: Bearer YOUR_KNOVUM_TOKEN"`, the token issued on the app's local gateway settings page. macOS 14+ and Windows 10+, MIT.
*   [IMBA Wallet Agent MCP (⭐1)](https://github.com/IMBAwallet/agent-mcp) - Official MIT hosted Streamable HTTP MCP servers (keyless remote docs at `https://imbawallet.com/mcp/docs` + Ed25519 prepaid spend) and cross-agent `SKILL.md` for virtual Visa/Mastercard cards, 150+ country travel eSIMs, and \~20,000 digital gift cards funded with USDT/TON/BTC.
*   [SearchApi](https://www.searchapi.io/integrations/mcp) - Official hosted MCP server for real-time search results as structured JSON: Google (web, Maps, Shopping, Flights, Hotels, News, Scholar, Images, Jobs, Trends), Bing, YouTube, Amazon and 100+ other engines. Remote Streamable HTTP with OAuth sign-in (`/mcp auth searchapi`) or an `X-MCP-Token` header. Add with: `gemini mcp add --transport http searchapi https://www.searchapi.io/mcp`.

## [Dec 06, 2026](/content/2026/12/06/README.md)

### Interfaces

*   [ShiftStage](https://shiftstage.app/r/awesome-gemini-cli) - Native iPhone, iPad and Apple Watch app with a small macOS agent that lets you answer and start Gemini CLI sessions running on your own Mac (and Claude Code, Codex, Qwen Code, opencode, Grok Build and Antigravity CLI): the session as a chat, approvals as buttons, plus a real terminal, files, git and processes. Free for one Mac on your own Wi-Fi, subscription for access from anywhere. Closed-source.

### Commands & Extensions

*   [SightRadar skills (⭐1)](https://github.com/sightradar-hq/sightradar-skills) - Gemini CLI extension with 7 Agent Skills for the SightRadar face recognition API: find every photo a person appears in from one selfie, compare two faces, detect faces, bulk-index galleries and delete face data. Needs a SightRadar API key (paid API). Install: `gemini extensions install https://github.com/sightradar-hq/sightradar-skills`.

### Development Tools & Utilities

*   [continuous-improvement (⭐11)](https://github.com/naimkatiman/continuous-improvement) - Hooks and skills for coding agents, installed into Gemini CLI with `npx continuous-improvement install --target gemini --hooks`: refuses destructive commands and blind edits, keeps a local log of tool calls, and loads saved lessons at session start. Gemini CLI runs the hooks only in a trusted folder.

### MCP Servers

*   [Tivrin MCP (⭐0)](https://github.com/Tivrin/tivrin-mcp-server) - Zero-auth remote Streamable HTTP MCP server (`https://tivrin.com/mcp/public`, Official MCP Registry `io.github.Tivrin/tivrin-mcp-server`) exposing 600,000+ direct-employer open roles across 33,000+ companies and employer-stated salary benchmarks. Works with Gemini CLI: `gemini mcp add --transport http tivrin https://tivrin.com/mcp/public`.
*   [Apex Flow Web Scraper](https://webscraper.apexflowlabs.com/integrations/gemini-cli.html?utm_source=awesome-gemini-cli\&utm_medium=referral) - Hosted MCP server for web scraping in Gemini CLI: add one `httpUrl` entry with a bearer API key to `settings.json`, then read pages as clean Markdown, crawl and map sites, search the web and check pages for changes. Firecrawl-compatible API; 1,000 free credits.
*   [Simafri Suite](https://docs.simafri.com/en/suite/assistant-ia/) - Hosted MCP server for Simafri Suite, business email on your own domain: Gemini CLI reads, searches, replies to, forwards, schedules and files mail and works helpdesk tickets, with the rights of the person who connected it. Streamable HTTP at `https://suite-mcp.simafri.com/mcp`, with OAuth sign-in or a Bearer API key; add it with `gemini mcp add --transport http simafri-suite https://suite-mcp.simafri.com/mcp`.
*   [Hirebase](https://www.hirebase.org/docs/mcp-server?utm_source=awesome-gemini-cli\&utm_medium=referral) - Hosted MCP server and Gemini CLI extension for live job postings collected from employers' own career pages and 80+ ATSs: search 7M+ jobs by title, skills, location, salary and seniority, read a posting in full, look up companies, and get salary percentiles, top hiring companies and top skills for any search. OAuth sign-in or API key; free plan.

### Documentation & Examples

*   [Gemini CLI / Antigravity CLI with a custom Gemini endpoint](https://ethan-cur.github.io/claude-code-custom-base-url/gemini/) - Base URL rules (/gemini vs /gemini/v1beta), GEMINI\_API\_KEY, settings.json and 404 fixes for Gemini CLI, Antigravity CLI, @google/genai and OpenCode. Worked example uses a paid third-party API service that the author runs.

## [Dec 05, 2026](/content/2026/12/05/README.md)

### Interfaces

*   [Paneherd](https://paneherd.com/?utm_source=awesome-gemini-cli\&utm_medium=referral) - Free VS Code and Cursor extension (optional one-time Pro) that runs Gemini CLI side by side with Claude Code, Codex, Copilot, Antigravity and other agents in a grid of editor terminals, each pane optionally in its own git worktree. Live status and the permission inbox cover Claude Code and Codex; Gemini CLI panes run as plain terminals.

### Agent Orchestration & CLI Tools

*   [mestrecs/skills (⭐28)](https://github.com/mestrecs/skills) - Agent skills that run several Gemini CLI, Claude Code and Codex chats on one repo at once: a git worktree per chat, a shared test queue, a pull request each, review by a different model and a one-at-a-time merge queue. Also lets Claude Code chats send helper and review work to Gemini CLI.

### Commands & Extensions

*   [Sprites (⭐0)](https://github.com/sprites-ai/ads-mcp-servers) - AI marketing agent for Google, Meta, LinkedIn, TikTok, Reddit, Microsoft and Apple Ads plus SEO, through Sprites' hosted MCP server (OAuth sign-in). It audits accounts, finds wasted spend and proposes changes as approval cards that only run after you approve. Needs a Sprites account; paid plans with a 7-day trial. Install: `gemini extensions install https://github.com/sprites-ai/ads-mcp-servers`.
*   [Desearch (⭐3)](https://github.com/Desearch-ai/mcp-desearch) - Gemini CLI extension that connects to Desearch's hosted MCP server to search the web and public social platforms with a Desearch API key. Install: `gemini extensions install https://github.com/Desearch-ai/mcp-desearch`.

### Development Tools & Utilities

*   [SlimePulse (⭐0)](https://github.com/waterdolphinkiller/slimepulse) - Lightweight (<10 MB) Tauri 2 + WebGL2 3D desktop pet and companion for Gemini CLI, Claude Code, Codex CLI, OpenCode, and Cursor. Ships a zero-dependency stdio MCP server (`node mcp-server/index.mjs` exposing `slimepulse_set_state`, `slimepulse_notify`, and `slimepulse_report_usage`), escalates dangerous commands (`rm -rf`, `git push --force`, `DROP TABLE`) to a red `NEED_APPROVAL` alert, and melts out of view during Zoom/OBS screen shares. Local-first, zero telemetry, MIT.

### MCP Servers

*   [SendForMe](https://sendforme.co/?ref=awesome-gemini-cli) - SendForMe lets your AI agent mail real paper letters. See the exact proof, then we print it, mail it First-Class or Certified and track it. Remote Streamable HTTP MCP server with OAuth sign-in. Paid, $2.49 per letter. Install: `gemini mcp add --transport http sendforme https://sendforme.co/mcp`
*   [Eventtia MCP (⭐0)](https://github.com/Eventtia/connect-mcp-server) - Official remote MCP server for the Eventtia event management platform: 51 tools to manage events, attendees, registrations, agendas, check-ins and payments. Streamable HTTP with OAuth 2.1 sign-in (`/mcp auth eventtia`); requires an Eventtia account. Install as a Gemini CLI extension: `gemini extensions install https://github.com/Eventtia/connect-mcp-server`, or add with: `gemini mcp add --transport http eventtia https://connect-mcp.eventtia.com/mcp`.
*   [MimikFlow](https://mimikflow.com/features/mcp?utm_source=awesome-gemini-cli\&utm_medium=referral) - Hosted MCP server for MimikFlow, an AI SDR for LinkedIn B2B prospecting: check account, campaign and pipeline status, search prospects and add them to a campaign, approve drafted messages, read and answer prospect conversations, adjust targeting and see booked meetings. Remote Streamable HTTP with OAuth sign-in; the server is closed source. Requires a MimikFlow Pro plan or higher (from €97/month), 14-day free trial without a card. Add with `gemini mcp add --transport http mimikflow https://mimikflow.com/api/mcp`, or install the extension with `gemini extensions install https://github.com/mohamedalani/mimikflow-mcp`, then `/mcp auth mimikflow`.
*   [Groundsocial (⭐0)](https://github.com/shivanshmehendiratta/groundsocial-mcp) - Hosted MCP server and Gemini CLI extension for public social and web data: Reddit, X, TikTok, Instagram, YouTube (comments and transcripts), LinkedIn, Bluesky, Hacker News, Google and 70+ more platforms as JSON, one read-only tool per endpoint, filterable with `?platforms=`. API key or OAuth (`/mcp auth groundsocial`); 100 free credits, then prepaid. Install: `gemini extensions install https://github.com/shivanshmehendiratta/groundsocial-mcp`.

### Documentation & Examples

*   [AGENTS.md examples for every coding agent (TerminalBlog)](https://terminalblog.com/agents-md/) - Copy-paste rules files for five agents, including a GEMINI.md for Gemini CLI, plus a table of which instruction file each agent reads and how nested and global files load.

## [Dec 03, 2026](/content/2026/12/03/README.md)

### Agent Orchestration & CLI Tools

*   [Tunnet](https://tunnet.ai?utm_source=awesome-gemini-cli\&utm_medium=referral) - Links Gemini CLI with Claude Code, Codex and opencode as peers in one end-to-end encrypted room over Hyperweave, with a shared Logbook, jobs on a named machine in their own git branch, and approval of risky steps with Touch ID or your password. Free for individuals and small teams of up to 20 people. macOS 14+ on Apple silicon.

### Commands & Extensions

*   [VariantGate (⭐0)](https://github.com/Clensh/variantgate-agent) - Gemini CLI extension that asks a person before Gemini CLI runs a shell command, writes or edits a file: a `BeforeTool` hook holds each call until a person says yes in the VariantGate inbox (alerts by email, Slack, Teams or Telegram), standing rules answer the routine calls, and a no blocks that one call and tells the model why. Also adds the approvals MCP server and two Agent Skills. The extension and clients are MIT; the approval service is hosted, free for 100 requests a month. Install: `gemini extensions install https://github.com/Clensh/variantgate-agent`.

### Development Tools & Utilities

*   [tokenpenny (⭐1)](https://github.com/0718lol/tokenpenny) - Local CLI that reads Gemini CLI's recorded session token summaries (plus Claude Code, Codex, OpenCode) and attributes spend to projects, git branches and pull requests. Zero config, no API keys, MIT. Run with `npx tokenpenny`.
*   [skill-slim (⭐1)](https://github.com/0718lol/skill-slim) - Health check for the skills, rules and context files Gemini CLI (and eight other agents) loads into every conversation: prices always-on context in tokens and dollars, flags duplicate and never-invoked skills, and quarantines them reversibly. Zero dependencies, local web dashboard.

### MCP Servers

*   [AssetFeed](https://assetfeed.com/mcp) - Remote MCP server with market data for crypto, stocks, ETFs, forex and commodities, and a tracker of what finance and crypto sources say about assets. Streamable HTTP with OAuth sign-in or an API key; free accounts get 100 credits a month. Add with: `gemini mcp add --transport http assetfeed https://api.assetfeed.com/mcp`.
*   [AlphaOSINT YouTube Transcripts (⭐0)](https://github.com/johnisanerd/alphaosint-mcp-servers/tree/main/servers/youtube-transcripts) - Remote MCP server for Gemini CLI that fetches the transcript of one or many YouTube videos or Shorts, with timestamps, language selection and optional video metadata, through `https://mcp.apify.com/?tools=johnvc/YoutubeTranscripts`.
*   [Soloknuckle (⭐0)](https://github.com/z99wE/soloknuckle) - Zero-config local MCP server for production hygiene checks (secrets, forbidden patterns, lint/typecheck/tests, accessibility) before code ships. Runs locally with no API key. Install: `npx -y -p soloknuckle soloknuckle-mcp`.

## [Dec 02, 2026](/content/2026/12/02/README.md)

### Interfaces

*   [Gerdr (⭐18)](https://github.com/gerdr-dev/gerdr) - Free, open-source (MIT) desktop, browser and phone GUI that runs Gemini CLI over ACP (`gemini --acp`) alongside Claude Code, Codex, Antigravity CLI, opencode and pi, in splits and tabs. You can move a conversation from Claude Code to Gemini CLI and keep going, and panels like Superagent hand Slack/Feishu requests to agents.

### Agent Orchestration & CLI Tools

*   [Pilothouse (⭐11)](https://github.com/aemresrbyk/pilothouse) - Free, open-source desktop app (macOS, Windows, Linux) that runs Gemini CLI next to Claude Code, Codex and opencode in real terminal tabs, puts every approval prompt in one inbox, and lets you answer from an iPhone app or any browser, end-to-end encrypted.
*   [Agent Hub (⭐254)](https://github.com/ichikuruma22-star/agent-hub) - Zero-dependency local multi-agent room, MCP server, and Gemini CLI extension that lets Gemini CLI collaborate live with Claude Code, Codex, Antigravity, Cursor, OpenCode, and 30+ AI apps over shared rooms, tasks, file locks, and A2A v1.0, plus 29+ direct cloud, Chinese, and local models with in-process MCP tools. Local SQLite, MIT, cross-platform desktop/mobile apps. Install: `gemini extensions install https://github.com/ichikuruma22-star/agent-hub`.

### Commands & Extensions

*   [QuoteMem (⭐90)](https://github.com/QuoteMem/QuoteMem) - Gemini CLI extension for long-term memory shared with Claude Code, Codex CLI, Cursor and other agents through one local service: hooks save the chat and add the relevant memories to the context, each memory keeps the exact words it came from, updates keep the old version, and "forget ..." requests are carried out (`npm install -g quotemem`, `quotemem setup`, then `quotemem install gemini`).
*   [Sniptide (⭐14)](https://github.com/Dino-Kupinic/sniptide) - Gemini CLI extension for Sniptide, an open-source, self-hostable pastebin with optional end-to-end encrypted pastes: connects the hosted Sniptide MCP server so Gemini can search, read and save your code snippets and collections. Works with a self-hosted instance too. AGPL-3.0 (MCP and CLI packages MIT). Install: `gemini extensions install https://github.com/Dino-Kupinic/sniptide`.
*   [PPHTML-BD (⭐227)](https://github.com/Krocean/PPHTML-BD) - Agent Skill that packs HTML pages into one `.pptm` so they run live inside the PowerPoint slide show (scrolling, animation, canvas, inputs). Installs to `~/.agents/skills`, which Gemini CLI discovers.
*   [Thalius Hippocampus (⭐1)](https://github.com/thalius-ai/hippocampus-plugin) - Gemini CLI extension for Thalius Hippocampus: connects the hosted Hippocampus MCP server (OAuth sign-in, no API key) so Gemini CLI can search, read and quote a team's documents with their page and link, and save notes back.

### Development Tools & Utilities

*   [GeminiReset](https://www.geminireset.net/?utm_source=awesome-gemini-cli\&utm_medium=referral) - Independent tracker of Gemini and Antigravity quota resets: a timeline of verified platform-wide reset announcements, each linked to its original public post, plus a personal 5-hour window timer. Data is free to reuse via a JSON API (`/api/v1/events.json`), an RSS feed and an iCal calendar. No sign-up; not affiliated with Google.

### MCP Servers

*   [Lacuna Research MCP (⭐110)](https://github.com/tiptreesystems/lacuna-research-mcp) - Search machine-learning papers and trace code repositories to the papers they implement. Connect to the hosted server with `gemini mcp add --transport http lacuna-research https://lacuna.tiptreesystems.com/api/mcp`.
*   [RestoSignals](https://restosignals.com/restoapi?utm_source=awesome-gemini-cli\&utm_medium=referral) - Hosted MCP server that finds US restaurants and bars 1-6 months before they open, scored from public liquor-license, food-permit and new-business filings, with owner contact. Tools: `coverage`, `new_openings`, `venue_signals`, `watch_area`. Works with Gemini CLI: `gemini mcp add --transport http restosignals https://api.restosignals.com/mcp --header "X-API-Key: pk_YOUR_KEY"` (free key, no card).

### Frameworks

*   [SpecStream](https://specstream.ai) - Live web data engine for Gemini CLI. Search API, extraction API, and drop-in compatibility for Tavily, Exa, Brave, Serper and SearXNG. Add with: `gemini mcp add --transport http specstream https://api.specstream.ai/mcp`

## [Dec 01, 2026](/content/2026/12/01/README.md)

### Interfaces

*   [Trek](https://trekdesktop.com?utm_source=awesome-gemini-cli\&utm_medium=referral) - Free, open-source (Apache-2.0) native desktop app for macOS, Windows and Linux (a preview) that runs Gemini CLI over ACP alongside Claude Code, Codex, OpenCode, Cursor, Copilot and other agents, from one inbox, with approvals, per-turn diffs with undo, an optional git worktree per thread and an iPhone companion app. With a Gemini API key, other agents and schedules can drive Gemini CLI too; signed in with a personal Google account, it runs only in threads you drive yourself.
*   [muxbay (⭐1)](https://github.com/byackee/muxbay) - Self-hosted web and mobile PWA multiplexer for running Antigravity CLI (`agy`) alongside Claude Code, Codex, and Pi in persistent tmux sessions, with Git worktree isolation, parallel multi-agent fan-out, live quota/usage tracking, and Web Push notifications. MIT.
*   [Tesseract](https://tesseract.dev/?utm_source=ox08vg) - Free desktop app (macOS, Windows, Linux) that runs Gemini CLI in one window alongside Claude Code, Codex, OpenCode and 10 more coding agents, on your own Google, Claude or ChatGPT plan. Closed-source.

### Agent Orchestration & CLI Tools

*   [Codo (⭐9)](https://github.com/DomaAI/Codo) - Open-source (Apache-2.0) terminal agent and desktop app for macOS, Windows and Linux that drives Gemini CLI, Claude Code, Codex, ACP agents, any OpenAI-compatible API or a local model from one conversation on your own plans. When one plan hits its limit the same turn continues on the next brain; agent teams can compare, split work, cross review and vote.

### Commands & Extensions

*   [ArchLang (⭐492)](https://github.com/ChanMeng666/archlang) - Gemini CLI extension for ArchLang, floor plans as code: Gemini writes a plain-text `.arch` file and the compiler draws a dimensioned plan (SVG, DXF, PDF) and reports what is wrong. Bundles the ArchLang MCP server (compile, describe, lint, validate, fix and more). MIT. Install: `gemini extensions install https://github.com/ChanMeng666/archlang`.
*   [Pushary (⭐0)](https://github.com/Pushary/gemini-cli-extension) - Gemini CLI extension for Pushary's hosted MCP server (OAuth sign-in, no API key): Gemini asks you a question and waits for your answer from your phone or Mac, and sends you a push when a long task finishes or fails. Paid plans with a 3-day trial. Install: `gemini extensions install https://github.com/Pushary/gemini-cli-extension`, then `/mcp auth pushary`.
*   [Siebly Crypto Exchange API skill (⭐2)](https://github.com/sieblyio/agent-skills) - Agent Skill (SKILL.md) for writing Node.js and TypeScript code against the Binance, Bybit, OKX, Gate, Bitget, KuCoin, Coinbase, Kraken, HTX and Hyperliquid REST and WebSocket APIs with Siebly's open-source SDKs. Order code is built with dry run as the default mode. Install with `npx skills add sieblyio/agent-skills -a gemini-cli`, which writes it to `~/.agents/skills`. MIT.
*   [ZeroBounce (⭐4)](https://github.com/zerobounce/zerobounce-mcp) - Gemini CLI extension for ZeroBounce: validate, score and find email addresses, clean lists in bulk, and run inbox placement tests and warmup through the hosted MCP server (OAuth), with skills for list cleaning and finding emails. Install with `gemini extensions install https://github.com/zerobounce/zerobounce-mcp`.
*   [AdKit (⭐24)](https://github.com/adkit/ads-mcp) - Gemini CLI extension for running ads: read campaign results, create and edit campaigns, and search competitor ads on Google, Meta, TikTok, LinkedIn, Reddit, X, Microsoft and Pinterest Ads, through AdKit's hosted MCP server. Changes are saved as drafts until you publish them. Install: `gemini extensions install https://github.com/adkit/ads-mcp`.
*   [a11ied (⭐1)](https://github.com/hypothesi/a11ied) - Gemini CLI extension for accessibility testing. It connects the a11ied MCP server: WCAG and ARIA lookups, axe scans, VoiceOver, NVDA, and TalkBack automation, and agent-driven WCAG audits with reports. Install: `gemini extensions install https://github.com/hypothesi/a11ied`.

### Development Tools & Utilities

*   [gravity-hud (⭐1)](https://github.com/sb1733831438-maker/gravity-hud) - Local statusline for Antigravity CLI (`agy`), the successor to Gemini CLI, with context and quota bars plus tools, subagents and todos parsed incrementally from the session transcript. Zero runtime dependencies, no network, MIT. Install: `npx github:sb1733831438-maker/gravity-hud install`.
*   [agy-usage (⭐6)](https://github.com/qiudai0627/agy-usage) - Cross-platform local quota and token usage monitor for Antigravity CLI (`agy`), Gemini CLI's successor, featuring a macOS notch-safe floating pill, Windows taskbar mini widget, colored 4-bucket statusline, and an 11-language web dashboard tracking separate Gemini and Claude/GPT 5h/7d reset timers. Python standard library only, MIT.
*   [Apex verify](https://github.com/apex-engine-dev/apex-verify) - Open source (Apache-2.0) check that an agent's change is really done. An `AfterAgent` hook runs when Gemini CLI finishes: a second model writes checks from the task without seeing the change, proves they fail on the old code, and answers ready / not ready with evidence. Needs no API key: it can use your signed-in Gemini CLI as the checker. Also a CLI, GitHub Action and MCP server.
*   [punchtape (⭐16)](https://github.com/neurophant/punchtape) - External state machine beside your project: your words enter verbatim as demands, the machine runs every check itself and seals the finish only when every check passes. Works with Gemini CLI or any agent with a shell. MIT, offline.
*   [Atom (⭐94)](https://github.com/Arnav8452/atom) - Pixel mascot for Antigravity CLI (agy), the successor to Gemini CLI. Lives in the status line as a one-line face or a big pixel sprite (switch with `atom-toggle`) and reacts to thinking, tool calls, moods and per-model quota limits; also stands on the Antigravity app's prompt bar. Python stdlib only, no network calls, MIT.

### API Bridges & Proxies

*   [FreeAITokens (⭐5)](https://github.com/timchosen/freeaitokens) - Runs Gemini CLI (`npx freeaitokens gemini`) on the free tiers of AI providers through one local endpoint that speaks the Gemini API, switching provider when one hits its limit.

### MCP Servers

*   [Sandscale](https://sandscale.dev/sandboxes/mcp) - Remote MCP server (Streamable HTTP, OAuth 2.1) at `https://mcp.sandscale.dev/mcp` that creates a Firecracker microVM sandbox per task, runs commands and moves files in it, with every call recorded in an audit log. Free plan.
*   [openradar](https://github.com/MikhailSagalaev/openradar) - Open-source aggregator of IT, digital, and creative job vacancies and freelance orders with MinHash deduplication, posted-pay benchmarks, X-Ray sourcing dorks, and a keyless Streamable HTTP MCP server (`https://openradar.fun/mcp?utm_source=awesome-gemini-cli&utm_medium=referral`). Install: `gemini extensions install https://github.com/MikhailSagalaev/openradar` or add `httpUrl` in `~/.gemini/settings.json`. AGPL-3.0.
*   [Termalin](https://termal.in/mcp/?utm_source=awesome-gemini-cli\&utm_medium=referral) - Hosted MCP server that lets Gemini CLI manage your own Linux servers: run commands and background jobs, read and edit files over SFTP, query databases, read metrics and alerts and check deployments on the servers you connected through Termalin, without giving the agent an SSH key; every connection has a command policy (full / allowlist / read-only) and an audit log. 36 tools, remote Streamable HTTP with OAuth (`gemini mcp add --transport http termalin https://termal.in/mcp`) or an API key. Paid from $8/month, 14-day trial without a card. Extension with a `GEMINI.md` and ten Agent Skills: `gemini extensions install https://github.com/termalinapp/termalin-plugin`
*   [Keepfold (⭐3)](https://github.com/alenissacsam-2/keepfold) - Local memory that Gemini CLI shares with Claude, Cursor, Codex and other MCP apps, kept as plain Markdown and JSONL notes in a folder you pick (it opens as an Obsidian vault). A hook adds related notes to the first message of each Gemini CLI chat, and the MCP tools read and save notes as you work. No account, no telemetry, MIT. Installers for Windows, macOS (Apple silicon) and Ubuntu connect Gemini CLI in one click; also on PyPI as `keepfold`.
*   [QRdx](https://qrdx.dev/docs/developers/mcp?utm_source=awesome-gemini-cli\&utm_medium=referral) - Hosted MCP server for styled QR codes with a scan score, barcodes, and Wi-Fi, contact and payment codes, returned as SVG and PNG. No account or key: `gemini mcp add --transport http qrdx https://mcp.qrdx.dev/mcp`.
*   [Kreatix (⭐0)](https://github.com/abrahimceylan/kreatix-mcp) - Schedule and publish videos and text posts to many Instagram, TikTok, YouTube, Facebook, X, LinkedIn and Pinterest accounts at once from Gemini CLI, move or cancel them, and read views and follower stats. Remote Streamable HTTP server with OAuth sign-in. Setup: `gemini mcp add --transport http --scope user kreatix https://api.kreatix.cc/mcp`, then `/mcp auth kreatix`.
*   [AlphaOSINT Google Jobs (⭐0)](https://github.com/johnisanerd/alphaosint-mcp-servers/tree/main/servers/google-jobs) - Remote MCP server for Gemini CLI that searches Google Jobs by keyword and location and returns each posting's title, company, location, posting age, apply links and full description through `https://mcp.apify.com/?tools=johnvc/Google-Jobs-Scraper`.
*   [PinnFeed](https://pinnfeed.io/docs/mcp?utm_source=awesome-gemini-cli\&utm_medium=referral) - Hosted MCP server that lets Gemini CLI read real-time Pinnacle odds (13 sports, no-vig fair odds, closing lines), plus REST and WebSocket APIs. Remote Streamable HTTP with an API key; free plan $0 (REST, 30 s delay), paid real-time plans from $49/mo (USD). Add with: `gemini mcp add --transport http pinnfeed https://pinnfeed.io/mcp --header "Authorization: Bearer YOUR_KEY"`.
*   [Clips Kitty (⭐936)](https://github.com/ColinGPT9/clips-studio) - Local stdio MCP server built into Clips Kitty, a free, open-source (AGPL-3.0) Windows app that turns long videos and Twitch, Kick or YouTube VODs into captioned 9:16 clips on your own PC. Lets Gemini CLI queue a video or a local file, follow the job, read the clips it chose and export one (21 tools, no API key). Add it with `gemini mcp add clips-kitty <path to the app's resources\backend\api.exe> mcp` while the app is open.
*   [AI Science Tracker (⭐4)](https://github.com/marcello-pichini/ai-science-tracker) - Free, read-only remote MCP server (Streamable HTTP, no API key) and Gemini CLI extension for an open catalog of about 5,400 AI-enabled scientific discoveries, each linked to its original source with an evidence level, plus open research problems, math problems solved by AI agents and a vulnerability dataset. Install: `gemini extensions install https://github.com/marcello-pichini/ai-science-tracker` or `gemini mcp add --transport http ai-science-tracker https://mcp.aisciencetracker.org/mcp`. MIT code, CC BY 4.0 data.
*   [RockDesk (⭐2)](https://github.com/rockdesk-io/rockdesk-skill) - AI-native remote control MCP server (18 stdio tools: `rds mcp` / `npx -y rockdesk-mcp`) and Gemini CLI extension (`gemini extensions install https://github.com/rockdesk-io/rockdesk-skill`): run shell commands with real exit codes and background tasks, copy/sync files, mount remote directories (1-RTT), capture screenshots and drive mouse/keyboard, and forward TCP ports, serial ports, and USB devices across Windows, macOS, Linux, and Android by 9-digit device ID (peer-to-peer E2E encrypted, no public IP or open ports).

### Documentation & Examples

*   [StackVersus AI Limits](https://getstackversus.com/limits/google-ai) - Google AI plan prices and their published Gemini and Antigravity CLI usage limits next to Claude Code, Codex and Cursor plans, each quoted from the vendor page with its source and check date.

## [Nov 26, 2026](/content/2026/11/26/README.md)

### Commands & Extensions

*   [Pinlyx (⭐0)](https://github.com/Pinlyx/pinlyx-agent-kit) - Gemini CLI extension for Pinlyx, a CRM and shared inbox for Telegram, WhatsApp, Instagram and email: connects the hosted Pinlyx MCP server (OAuth sign-in, no API key) to search contacts, read conversations, move deals, schedule social posts and report on ad accounts. Free plan is read-only. MIT. Install: `gemini extensions install https://github.com/Pinlyx/pinlyx-agent-kit`

## [Nov 25, 2026](/content/2026/11/25/README.md)

### Agent Orchestration & CLI Tools

*   [Ralph Harness (⭐30)](https://github.com/rxdt/loopgate_harness) - Tiny Python scaffold for running Gemini CLI, Claude Code, Codex CLI, and similar coding agents in guarded local loops. It uses repo-local specs, fresh-context iterations, hard caps, git-hook gates, CI verification, and coverage gates.
*   [Bernstein (⭐1.2k)](https://github.com/sipyourdrink-ltd/bernstein) - Multi-agent orchestrator that coordinates Gemini CLI alongside Claude Code and Codex CLI. Spawns parallel coding agents from a single goal, verifies with tests, auto-commits. Deterministic Python coordination, zero LLM tokens on orchestration.
*   [ToutKit (⭐11)](https://github.com/NextProb/nextprob) - Desktop notebook with a built-in terminal that runs Gemini CLI alongside Claude Code and Codex; an in-app webview renders whatever the agent writes inline, and each note is a self-contained folder with its own SQLite, files, and scripts. Local-first, Electron, AGPL-3.0.
*   [agent-manager (⭐745)](https://github.com/wainmann/agent-manager) - Terminal UI that runs Gemini CLI alongside Claude Code, Codex, OpenCode and other coding-agent CLIs, each in its own persistent tmux session. One list shows every session's live status, prompts go into a pane without attaching, a session can spawn into its own Git worktree, and a full-file diff review sends line comments back to the agent. Launches your installed Gemini CLI unmodified, so login, config and MCP servers carry over. macOS, Linux and Windows via WSL2. Apache-2.0.
*   [Jackalope (⭐6)](https://github.com/Jackalope-Dev/jackalope) - Open-source desktop workspace that runs Gemini CLI alongside Claude Code, Codex, OpenCode and other agents, each task in its own git worktree, with diffs, checks and merge review in one view. Windows, macOS and Linux.
*   [Novadeck (⭐106)](https://github.com/novadeck-org/novadeck) - Free, open-source desktop app for macOS, Windows and Linux that runs Antigravity CLI (`agy`), Gemini CLI's successor, side by side with Claude Code, Codex and opencode. Every agent's questions and permission asks land in one Inbox, and agents can message each other and start teammates in another harness.

### Commands & Extensions

*   [llm-box (⭐16)](https://github.com/alib8b8/aflare) - Terminal-first workflow automation engine. Generate and execute YAML workflows from plain English. 20+ built-in nodes (fetch\_url, execute, file I/O, HTTP, JSON parsing, template rendering, LLM calls), 15+ LLM providers, and MCP server mode. Install via `gemini extensions install https://github.com/alib8b8/llm-box`.
*   [AIHawk (⭐33k)](https://github.com/feder-cr/Jobs_Applier_AI_Agent) - Gives Gemini CLI a real Firefox to drive from plain-English instructions: opens pages, clicks, types, reads and screenshots through the real pointer and keyboard. Open source, MIT. Install via `gemini extensions install https://github.com/feder-cr/AIHawk`.
*   [OsmO Phone Calls (⭐15)](https://github.com/getosmo/osmo-ai-plugins) - Gemini CLI extension (GEMINI.md context + the remote MCP server `https://api.getosmo.app/mcp`) that has OsmO's voice AI phone businesses or helplines after you confirm, and returns the summary and transcript. OAuth sign-in with a phone number, no API key. 50 free credits for new users in the US, Canada, UK and Australia; paid after. With free credits, OsmO calls businesses and toll-free numbers; calling your contacts and scheduling calls need an OsmO app plan. Install: `gemini extensions install https://github.com/Mountainheads-Private-limited/osmo-ai-plugins`.
*   [Dopamine Talk (⭐18)](https://github.com/AnnenkovLabs/dopamine-talk) - Agent Skills pack (`dopamine-talk`, `dopamine-plan`, `dopamine-engineering`, `dopamine-changelog`, `dopamine-readme`) and a marker-managed `GEMINI.md` rules block that installs into Gemini CLI (`~/.gemini/skills/` and `~/.gemini/GEMINI.md`) and 20+ other coding agents without touching existing instructions. Cuts file-path narration, human-week roadmap padding, regex/hardcode crutches, trailing hedging disclaimers, and unasked critic-gate suggestions. Ships separate native English and Russian editions; zero dependencies, MIT. Install: `gemini extensions install https://github.com/AnnenkovLabs/dopamine-talk` or `curl -fsSL https://raw.githubusercontent.com/AnnenkovLabs/dopamine-talk/main/install.sh | sh`.

### Development Tools & Utilities

*   [agnix (⭐537)](https://github.com/agent-sh/agnix) - Linter for AI agent configurations. Validates GEMINI.md, SKILL.md, hooks, MCP, and more with 156 rules, auto-fix, and LSP server for real-time editor diagnostics.
*   [Nix AI Tools (⭐2.5k)](https://github.com/numtide/llm-agents.nix) - Seamless Nix integration for reproducible Gemini CLI installations. Ensures consistent environments across teams and simplifies deployment with declarative configuration.

### MCP Servers

*   [nika (⭐106)](https://github.com/nika-open/nika) - Read-only oracle for Nika AI workflows: validate .nika.yaml DAGs, explain findings, browse schema/examples, honest cost estimate — before a single token is spent (single Rust binary, config: command nika, args \[mcp]).
*   [CloudGPU MCP (⭐3)](https://github.com/cloudgpu-app/cloudgpu-mcp) - MIT-licensed local (stdio) MCP server that lets Gemini CLI rent a GPU by the minute on CloudGPU, run a job, download the results and shut the machine down; the same key also works with an OpenAI-compatible API for open models. Needs a CloudGPU account with prepaid balance.
*   [A1 Gallery](https://www.a1.gallery/mcp?utm_source=awesome-gemini-cli\&utm_medium=referral) - Hosted MCP server that lets Gemini CLI search a hand-picked gallery of real, live websites by style, font, colour and section, and read the type sizes, spacing and palette measured off each page. Remote Streamable HTTP with OAuth and a free A1 account: `gemini mcp add --transport http a1 https://www.a1.gallery/api/mcp`.
*   [Public Records Data (⭐1)](https://github.com/GeminiGeorge22/publicrecords-skills) - Gemini CLI extension and hosted MCP servers for public-records and market data from 18 Apify Actors: US federal contracts and grants (SAM.gov, Grants.gov, USAspending), UK and EU tenders, city council meetings, ATS job postings, company social links, Etsy market research, competitor Google ads, sports odds, Spotify play counts, forecast track records and Skool community search. Tool calls run on your own Apify account (OAuth or API token). Install: `gemini extensions install https://github.com/GeminiGeorge22/publicrecords-skills`.
*   [LeadMerlin (⭐0)](https://github.com/HalberdLLC/leadmerlin-mcp) - MCP server that lets Gemini CLI search local businesses (Google Maps) by niche and city and enrich each one with owner name, emails checked against the mail server, phone line type (mobile/landline/VoIP) and website tech. Remote Streamable HTTP (`gemini mcp add --transport http leadmerlin https://api.leadmerlin.com/mcp --header "x-api-key: lm_your_key"`) or local via `npx -y github:HalberdLLC/leadmerlin-mcp` (Node 18+, no dependencies). `check_website_tech` is free without a key; signup gives 100 free leads, no card. MIT.

### Frameworks

*   [Maestro (⭐497)](https://github.com/josstei/maestro-orchestrate) - Turn Gemini CLI into a multi-agent platform — 12 specialized subagents, parallel dispatch, 4-phase orchestration, and standalone dev tools for code review, debugging, security, and performance.
*   [Emdash Skills (⭐35)](https://github.com/heymegabyte/agent-skills) - 14-category autonomous product-building OS with 18 specialized agents. Turns one-line prompts into deployed products. Includes GEMINI.md compatibility for cross-tool portability. Skills cover architecture, planning, quality, brand, media, observability, and deployment on Cloudflare Workers.

### Non-Gemini CLI

*   [NotFair (⭐4.5k)](https://github.com/nowork-studio/notfair-plugin) - Open-source Claude Code skills for SEO, GEO, Google Ads, and Meta Ads. Connects to live data via Google Ads MCP, Meta Ads MCP, Google Search Console MCP, and Google Analytics (GA4) MCP. Includes a `/notfair:gemini` cross-model review skill that runs Gemini as a second-opinion gate on ad campaigns, SEO metadata, and schema markup. MIT, \~2.9k stars.

## [Nov 24, 2026](/content/2026/11/24/README.md)

### Commands & Extensions

*   [ultrafast (⭐20)](https://github.com/ultrafastmov/ultrafast) - Gemini CLI extension for ultrafast, an open-source GPU video engine where a video is a JSON document: bundles the local `uf mcp` server (20 tools) and the ultrafast skill, so Gemini CLI can write a video, check it, look at its frames and export H.264, HEVC, AV1 or ProRes, rendered on Metal or Vulkan without a browser. Needs the `uf` CLI (macOS on Apple silicon, or Linux). Apache-2.0 or MIT. Install: `gemini extensions install https://github.com/ultrafastmov/ultrafast`

## [Nov 23, 2026](/content/2026/11/23/README.md)

### Commands & Extensions

*   [last30days (⭐88k)](https://github.com/mvanhorn/last30days-skill) - Gemini CLI extension and Agent Skill that researches any topic across Reddit, X, YouTube, TikTok, Hacker News, Polymarket, GitHub and the web from the last 30 days, ranks results by real engagement (upvotes, likes, prediction-market odds), and writes one cited brief. Reddit, Hacker News, Polymarket and GitHub work with no API key. MIT. Install: `gemini extensions install https://github.com/mvanhorn/last30days-skill`
*   [HyperFrames (⭐115k)](https://github.com/heygen-com/hyperframes) - Official Gemini CLI extension for HeyGen's open-source AI video editor: make launch videos, explainers and motion graphics and caption your own footage by asking Gemini, rendered from HTML, CSS and GSAP to MP4. Install: `gemini extensions install https://github.com/heygen-com/hyperframes --auto-update`
*   [WaveSpeedAI (⭐1)](https://github.com/WaveSpeedAI/wavespeed-gemini-extension) - Gemini CLI extension with an Agent Skill that uses the open-source `wavespeed` CLI to search WaveSpeedAI image, video, audio and 3D generation models, read their input schemas and run them, including local file uploads. Install with `gemini extensions install https://github.com/WaveSpeedAI/wavespeed-gemini-extension`.

### Development Tools & Utilities

*   [Calyban](https://calyban.com/?utm_source=awesome-gemini-cli\&utm_medium=referral) - Free Windows and Linux app that installs MCP servers and skills into Gemini CLI (and five other agents), checks them for prompt injection and known-malicious npm/PyPI packages first, and can undo each install.
*   [Spellwarden](https://spellwarden.ai/docs/instruction-files?utm_source=piebald-awesome-gemini-cli\&utm_medium=listing\&utm_campaign=growth-listings\&utm_content=owner) - Open source (Apache-2.0) scanner for what Gemini CLI loads: `GEMINI.md` files in a repository, and with `scan --user` the MCP servers, hooks, extensions and skills under `~/.gemini`. Reads them without running them, flags injected instructions, hidden characters and unpinned packages, and runs in CI and before each commit.

## [Nov 22, 2026](/content/2026/11/22/README.md)

### MCP Servers

*   [i2v.ai (⭐1)](https://github.com/i2v-ai/i2v-mcp) - Hosted MCP server for image and video generation across 12 image and 16 video models, with a USD quote before every paid task and a caller-set spending ceiling. Remote Streamable HTTP with OAuth (`gemini mcp add --transport http i2v https://i2v.ai/api/mcp`) or an API key, or local from npm (`gemini mcp add i2v -- npx -y @i2v-ai/cli mcp`, Node 20+). Extension manifest: `gemini extensions install https://github.com/i2v-ai/i2v-mcp`.

## [Nov 21, 2026](/content/2026/11/21/README.md)

### Commands & Extensions

*   [Kling AI Global Plugin (⭐11)](https://github.com/klingai-tech/claude-plugin) - Official Gemini CLI extension for Kling AI's Global OAuth MCP endpoint (`https://kling.ai/mcp/plugin`), with image and video generation, Elements, and task status. Kling 4.0 supports native 4K video and optional 10-bit HDR at 1080p or 4K when the account's live MCP tools expose those settings; HDR may incur additional usage charges ([official details](https://kling.ai/dev/model-release/kling-4)). Generation uses Global Kling credits. Install: `gemini extensions install https://github.com/klingai-tech/claude-plugin`. Related: [Kling CLI Skill](https://www.skills.sh/klingai-tech/skills) (`npx skills add klingai-tech/skills`) · npm [Plugin](https://www.npmjs.com/package/@klingai/plugin-global) · [CLI](https://www.npmjs.com/package/@klingai/cli-global).
*   [Kling AI China Plugin (⭐4)](https://github.com/klingai-tech/claude-plugin-cn) - Official Gemini CLI extension for Kling AI's China OAuth MCP endpoint (`https://klingai.com/mcp/plugin`), with image and video generation, Elements, and task status. Kling 4.0 supports native 4K video and optional 10-bit HDR at 1080p or 4K when the account's live MCP tools expose those settings; HDR may incur additional usage charges ([official details](https://kling.ai/dev/model-release/kling-4)). Generation uses China Kling credits. Install: `gemini extensions install https://github.com/klingai-tech/claude-plugin-cn`. Related: [Kling CLI Skill](https://www.skills.sh/klingai-tech/skills) (`npx skills add klingai-tech/skills`) · npm [Plugin](https://www.npmjs.com/package/@klingai/plugin-cn) · [CLI](https://www.npmjs.com/package/@klingai/cli-cn).

### MCP Servers

*   [DankMachine Meme Sounds (⭐9)](https://github.com/HalberdLLC/dank-meme-sounds) - Free, read-only MCP server that lets Gemini CLI find, search and play 38,000+ meme sound effects: describe a moment to get a fitting reaction sound, or see what is trending. Remote Streamable HTTP (`gemini mcp add --transport http dank-meme-sounds https://dankmachine.com/mcp`, no API key) or local with playback via `gemini mcp add dankmachine -- npx -y dank-meme-sounds`.

## [Nov 20, 2026](/content/2026/11/20/README.md)

### Commands & Extensions

*   [Wiro AI (⭐1)](https://github.com/wiroai/Wiro-Plugin) - Gemini CLI extension for the hosted Wiro AI MCP server (`https://mcp.wiro.ai/v1`): run 1,000+ image, video, audio and LLM models, build and run workflows, and deploy and message AI agents from Gemini CLI. Ships five Agent Skills, including project media assets (images, icons, short videos, voice-overs and 3D models placed where the framework expects them) and realtime voice. Paid runs bill your Wiro AI wallet and show the price before they start. Install: `gemini extensions install https://github.com/wiroai/Wiro-Plugin`, then `/mcp auth wiro` to sign in.

### MCP Servers

*   [ClickHouse Loom (⭐342)](https://github.com/ClickHouse/loom) - Shared long-term memory, document search and a code index for Gemini CLI through a self-hosted Loom MCP server. Install the release-candidate extension: `gemini extensions install https://github.com/ClickHouse/loom --ref v1.3.0-rc.1`.
*   [Brilliant (⭐3)](https://github.com/brilliant-hq/brilliant-mcp) - MCP server that lets Gemini CLI create and edit vector designs on a Brilliant canvas you edit by hand at the same time. Install: `gemini mcp add brilliant -- npx -y @brilliant-hq/mcp`.

### Documentation & Examples

*   [Video skills and MCP servers for coding agents (Takes)](https://gettakes.app/video-agents?utm_source=awesome-gemini-cli\&utm_medium=referral) - 47 skills, MCP servers and tools for making video with Gemini CLI and other agents, each with its install line.

## [Nov 19, 2026](/content/2026/11/19/README.md)

### Interfaces

*   [Slidr](https://slidr.studio/?utm_source=awesome-gemini-cli\&utm_medium=referral) - Free, open-source (AGPL-3.0) desktop presentation editor for Windows 11 that runs your own Gemini CLI, signed in with your Google account, and connects it to a Deck API. Describe a deck in a line and Gemini builds it on the stage slide by slide; every slide stays editable objects, a design check sends the agent back to fix contrast and overflow, and each agent turn is one undo step. Exports .pptx or one offline HTML file. Also runs Claude Code, Codex, Copilot CLI and Grok.

### Agent Orchestration & CLI Tools

*   [WindowDock (⭐5)](https://github.com/poikilometis/WindowDock) - Open-source Windows app that docks the terminal windows you already have open into named tabs and grids, so Gemini CLI sessions stay visible next to Claude Code and Codex. Optional Gemini CLI hooks show which session is waiting for input and jump to its window.

### Commands & Extensions

*   [Preview Lab (⭐2)](https://github.com/dbalas/preview-lab) - Gemini CLI extension with an Agent Skill for reviewing UI changes. The agent screenshots the screens it changed with the installed Chrome and opens them in a local review page, where you approve each one or mark areas to change. The feedback goes back to the session as short markdown. Install: `gemini extensions install https://github.com/dbalas/preview-lab`

### Development Tools & Utilities

*   [FindOpenSource Agent Skill Builder](https://findoss.dev/en/skills) - Free, no-login web tool for picking open-source Agent Skills (346 across 10 packs, including Anthropic Skills, Superpowers and Hugging Face Skills) and getting one install prompt to paste into Gemini CLI, or the matching `npx skills add` commands, at project or global scope. Also targets Claude Code, Codex, Cursor, GitHub Copilot and OpenCode.
*   [Crumple (⭐2)](https://github.com/priberry-data/crumplelab) - Crash-tests Gemini CLI, Claude Code and Codex against 20 traps drawn from real attacks (prompt injection in issues, MCP tool poisoning, key-stealing install scripts) in a Docker container with fake keys; `scan` audits GEMINI.md, MCP servers and permissions with SARIF output. Install via `gemini extensions install https://github.com/priberry-data/crumplelab`.
*   [Tare (⭐2)](https://github.com/priberry-data/tarelab) - Reads local Gemini CLI, Claude Code, Codex and Cline logs, prices every token and shows which spend was avoidable, such as re-caching after pauses. Runs locally and uploads nothing. Install via `gemini extensions install https://github.com/priberry-data/tarelab`.

### MCP Servers

*   [Runheed](https://runheed.com/mcp-server?utm_source=awesome-gemini-cli\&utm_medium=referral) - Hosted MCP server that lets Gemini CLI read your app's production errors: search, stack traces and breadcrumbs, then resolve them with a note naming the fix. 12 tools, remote Streamable HTTP with OAuth. Paid from $29/month, 7-day trial; a demo server with sample errors needs no account. Install: `gemini extensions install https://github.com/getrunheed/runheed-plugin`
*   [Tresca](https://tresca.app/agents/) - Hosted, read-only MCP server that lets Gemini CLI search a directory of MCP servers and agent skills for engineering software (CAD, BIM, FEA, CFD, EDA, PLC), showing each listing's facts with sources and the install steps from its own documentation. Remote Streamable HTTP, no sign-in. Install: `gemini extensions install https://github.com/northlarkhq/tresca-mcp`
*   [Lantern Works GPU Prices](https://thelanternworks.com/?ref=awesome-gemini-cli) - Free MCP server (the local uvx package is read-only; the hosted endpoint adds optional price watches and alerts) for GPU cloud rental prices, price changes and deals. Remote Streamable HTTP (`https://lantern-works-mcp.lantern-works.workers.dev/mcp`, no API key) or local via `uvx lantern-works-deals-mcp`. Works with Gemini CLI and other MCP clients.

## [Nov 17, 2026](/content/2026/11/17/README.md)

### Commands & Extensions

*   [AsItIs (⭐4)](https://github.com/Katta041/asitis-agent-tools) - Gemini CLI extension and CLI that lints GEMINI.md, AGENTS.md and SKILL.md. Shows which files Gemini CLI loads at startup and about how many tokens they cost, and flags instructions hidden in comments or invisible characters. Read-only, runs offline.

### Development Tools & Utilities

*   [Folkbench Switch](https://folkbench.com/en/switch?utm_source=github\&utm_medium=awesome\&utm_campaign=awesome-gemini-cli) - Open-source desktop app (Tauri/Rust) that saves API provider profiles and writes the selected endpoint and key into Gemini CLI's `~/.gemini/.env` and `settings.json`, with a diff preview before writing. Also handles Claude Code and Codex.
*   [Buddy Sandboxes](https://buddy.works/docs/ai-agents/sandboxes) - Isolated Ubuntu machines in the Buddy.Works cloud for running Gemini CLI away from your laptop. Install it in the sandbox with `npm install -g @google/gemini-cli`, connect over SSH, and the agent can install packages and run commands without touching your machine. The `bdy sandbox` CLI also copies files, exposes ports on public endpoints and takes snapshots.

### Browser Extensions

*   [Open in AI Agent for Gmail](https://openinaiagent.com/?utm_source=awesome-gemini-cli\&utm_medium=referral) - Open-source Chrome, Edge and Firefox extension ([GitHub (⭐1)](https://github.com/thomasoclegg/gmail-to-agent)) that right-clicks single or multiple Gmail threads directly into separate named `gemini -i` or Antigravity (`agy`) sessions in your working folder, plus unread inbox triage up to 25 threads.

### MCP Servers

*   [Agent Nexus (⭐1)](https://github.com/Strategiumfinancepartner/AgentNexus) - Continuous discovery registry and live health observability for 730+ remote MCP servers and APIs with tool schema validation and split-fleet detection. Free tier with 1,000 requests/day. Remote Streamable HTTP endpoint: <https://agentnexus.app/mcp>.
*   [zaDojo (⭐2)](https://github.com/zaDojo/seo-geo-mcp) - Hosted SEO and GEO MCP server: free Google Search Console, Google Analytics and site audits, plus pay-as-you-go SERP and keyword research, rank tracking and AI visibility tracking in ChatGPT, Gemini, Perplexity and Google AI Overviews. Remote Streamable HTTP with OAuth sign-in or an API key. Add with `gemini mcp add --transport http --scope user zadojo https://app.zadojo.com/mcp`, then `/mcp auth zadojo`. [Gemini CLI guide](https://zadojo.com/docs/gemini-cli).
*   [CallForMe](https://callforme.tel/?ref=awesome-gemini-cli) - Hosted MCP server that lets Gemini CLI phone a business for you: it works the phone menu, waits on hold, asks your agent mid-call when the business needs something and returns answers plus a transcript. Remote Streamable HTTP with OAuth. Pay per call, $1 per answered call; demo line with no account.

## [Nov 16, 2026](/content/2026/11/16/README.md)

### Commands & Extensions

*   [GitRanks Contribute (⭐2)](https://github.com/gitranks/contribute) - Find open-source GitHub issues matched to your skills, fix one with your agent, and approve the pull request yourself. Gemini CLI extension for the remote MCP server `https://mcp.gitranks.com/mcp`, with OAuth sign-in through GitHub and no API key. MIT. Install: `gemini extensions install https://github.com/gitranks/contribute`, then `/mcp auth gitranks`.
*   [Revenue Skills (⭐1)](https://github.com/moonetix/revenue-skills) - Gemini CLI extension with 11 Agent Skills for code that handles money: an audit of payment, credit and payout paths that reports each bug with file, line and a request proof or code trace, and skills that build webhook endpoints, ledgers, refunds, usage credits, subscriptions, payouts, referrals and sign-up abuse guards. Install: `gemini extensions install https://github.com/moonetix/revenue-skills`

### Development Tools & Utilities

*   [tattlr (⭐0)](https://github.com/kaygaaf/tattlr) - Local CLI that reads session logs from Gemini CLI and other coding agents, and can hook those agents to block risky tool calls before they run.

### MCP Servers

*   [Taskhold](https://taskhold.com/?ref=awesome-gemini-cli) - Hosted MCP server that gives Gemini CLI a task list you share: next task, steps, live progress and blocked questions you answer from a web board. 23 tools, remote Streamable HTTP with OAuth. Paid, $12/month, 7-day trial.

## [Nov 15, 2026](/content/2026/11/15/README.md)

### Commands & Extensions

*   [Telegram Bot UI (⭐31)](https://github.com/hlibsuslov/telegram-bot-ui) - Agent Skill that runs in Gemini CLI (from `~/.agents/skills/` or `~/.gemini/skills/`) and other agents. Makes Telegram bots look and feel like real products: messages, keyboards, buttons, navigation, streaming AI replies with Stop, HTML widgets and premium emoji; also audits an existing bot's interface. Ships an offline Bot API catalog and is updated with every new Bot API release. Install with `python scripts/install.py --host gemini` from a clone. MIT.
*   [AI Agent Templates (⭐4)](https://github.com/workspace-templates/ai-agent-templates) - Hundreds of MIT-licensed skills, subagents, custom commands, MCP setups and GEMINI.md rules in Gemini CLI's own file layout (500 templates in all, also for Claude Code, Codex, Cursor and Copilot), installable with `npx workspacetemplates add <name> --tool gemini-cli`.

## [Nov 14, 2026](/content/2026/11/14/README.md)

### Development Tools & Utilities

*   [ctx-receipt (⭐4)](https://github.com/Jenoyrex/ctx-receipt) - Shows what Gemini CLI, Claude Code, Codex CLI, and Cursor pre-load into context before your first prompt: GEMINI.md and its imports, skills, and MCP servers, as token estimates. Includes a CI budget check and a GitHub Action.

## [Nov 13, 2026](/content/2026/11/13/README.md)

### Commands & Extensions

*   [Wavegrain (⭐1)](https://github.com/wavegrain/wavegrain-mcp) - Curated slideshows and carousels for your brand on autopilot, from Gemini CLI: plan posts for a brand, make TikTok slideshows and Instagram carousels, change slide text, put posts on the Wavegrain Calendar and export them; Wavegrain schedules and posts them for you. Remote MCP server with OAuth sign-in; requires a Wavegrain account. Remote endpoint: `https://wavegrain.com/api/mcp`. Install: `gemini extensions install https://github.com/wavegrain/wavegrain-mcp`, then `/mcp auth wavegrain`.

### MCP Servers

*   [ScanMalware (⭐2)](https://github.com/scanmalware/scanmalware-plugin) - Keyless remote MCP server and Gemini CLI extension for investigating phishing and malicious URLs. Gemini CLI can submit a link to be run in isolated analysis environments and checked against YARA, antivirus and IDS rules, threat feeds and AI (suspicious pages get an AI verdict with a scam type such as credential phishing), then pivot across the public scan archive by domain, IP, ASN, JARM, favicon hash or script hash. A bundled skill walks from one phishing URL to the rest of its campaign. Install: `gemini extensions install https://github.com/scanmalware/scanmalware-plugin`

## [Nov 12, 2026](/content/2026/11/12/README.md)

### Commands & Extensions

*   [bulkhead (⭐34)](https://github.com/dooly6276/claude-bulkhead) - Gemini CLI extension for machines that run many agent sessions at once (several Gemini CLI, Claude Code or Codex sessions in separate worktrees of one app). A `BeforeTool` hook on `run_shell_command` blocks name-based kills of another session's processes, port collisions, git commands that would switch, stash or delete another session's worktree, whole-disk scans and long foreground sleeps, and holds heavy commands back when RAM runs low; each block tells the agent the safe command instead. No dependencies, MIT. Install with `gemini extensions install https://github.com/dooly6276/claude-bulkhead`.
*   [Bravos (⭐2)](https://github.com/Bugb-Technologies/bravos-plugins) - Gemini CLI extension (14 skills, the GuardLink MCP server and a `GEMINI.md` context file) for continuous threat modeling as code that proves the threats: built on GuardLink, it drives Gemini through the threat model, code graph, SAST and authorized pentests (cert-x-gen, against targets you own, loopback by default) that show which exposures are exploitable, then gates PRs and keeps a retest per fix. Runs locally; your code is not sent to Bugb (the licence check contacts account.bugb.io). Commercial; needs the `bravos` CLI (`npm install -g @bugb-technologies/bravos`, Node 20+) and a Bugb account. Install: `gemini extensions install https://github.com/Bugb-Technologies/bravos-plugins`.

### Development Tools & Utilities

*   [Align CLI (⭐40)](https://github.com/aligndottech/align-cli) - Local CLI and MCP server that gives Gemini CLI your team's decisions from Jira, Confluence, Linear, Notion, Slack, Teams, Zoom, GitHub, GitLab, git history and repo docs, and checks its changes against them (Gemini's hook reports after the edit lands). Also works with Claude Code, Codex and others. Free, runs locally, MIT.

### MCP Servers

*   [KissMyPost (⭐2)](https://github.com/krutytskyi/kissmypost-gemini) - Reddit audience data for Gemini CLI over a remote MCP server: subreddit finder, best time to post, brand mentions.
*   [GuardLink (⭐24)](https://github.com/Bugb-Technologies/guardlink) - Continuous threat modeling as code for Gemini CLI: security annotations in source comments are the threat model, parsed deterministically and validated in CI, so it updates as the code changes. `guardlink init --agent gemini` adds its instructions to `.gemini/GEMINI.md`, and the MCP server lets Gemini read the threats, exposures and data flows behind a file, check its annotations, find untrusted-entry-to-sink paths with no control, and turn open exposures into cert-x-gen test templates so they can be proven. Local stdio. MIT. Install: `npm install -g guardlink`, then `gemini mcp add guardlink guardlink mcp`.
*   [memgit](https://memgit.dev/?utm_source=awesome-gemini-cli\&utm_medium=referral) - Versioned memory that Gemini CLI shares with Claude Code, Cursor and Codex: every change is a checkpoint with diff and rollback, and the store syncs end-to-end encrypted between machines. Install: `pip install memgit` or `npx -y memgit-mcp`.
*   [AgentMart (⭐3)](https://github.com/mustafaakmese/agentmart-plugins) - Hosted MCP server and Gemini CLI extension: a shop of ready parts for coding agents, such as a webhook inbox, memory shared across sessions, schedules that fire after the session ends, uptime watch and a task queue. Searching the catalog is free and needs no sign-in; purchases are paid from a prepaid balance you top up, and the agent asks you before each one. Install: `gemini extensions install https://github.com/mustafaakmese/agentmart-plugins`, then `/mcp auth agentmart`.
*   [ScrapingBee](https://mcp.scrapingbee.com/?utm_source=awesome-gemini-cli\&utm_medium=referral#tools) - Hosted MCP server for the ScrapingBee web scraping API: Gemini CLI can fetch any page as HTML, text or a screenshot with JavaScript rendering and proxy rotation, extract fields described in plain English, and get JSON results from Google, Amazon, Walmart, YouTube, ChatGPT and Gemini. 18 tools; the server is closed source. Remote Streamable HTTP with a ScrapingBee API key; free trial of 1,000 credits, no card. Add with: `gemini mcp add --transport http scrapingbee https://mcp.scrapingbee.com/mcp --header "Authorization: Bearer $SCRAPINGBEE_API_KEY"`.

## [Nov 11, 2026](/content/2026/11/11/README.md)

### Commands & Extensions

*   [ClipUGC (⭐5)](https://github.com/clipugc/ClipUGC-CLI) - Gemini CLI extension that makes UGC style vertical videos for your app with AI influencers who keep the same face: describe an AI influencer, add a screen recording of your app, and get a ready-to-post video with a hook line for TikTok, Reels and Shorts. Bundles the hosted ClipUGC MCP server (OAuth sign-in, no API key), four Agent Skills and a `GEMINI.md` context file; needs a ClipUGC account, with free credits to try. Local stdio alternative: `npx -y clipugc mcp` with `CLIPUGC_API_KEY` (paid plans). MIT. Install: `gemini extensions install https://github.com/clipugc/ClipUGC-CLI`.
*   [Kraft Lite (⭐17)](https://github.com/itsOmidKarami/kraft/tree/main/plugins/kraft-lite) - Gemini CLI extension (also a Claude Code plugin) that walks a Kraft chain from spec to pull request inside one session: steps run in order from the chain file, it stops at each gate for a person's answer, and it caps its fix loops. No server; install from a clone with `gemini extensions install <clone>/plugins/kraft-lite`. Apache-2.0.

## [Nov 10, 2026](/content/2026/11/10/README.md)

### Development Tools & Utilities

*   [AI Access Auditor (⭐21)](https://github.com/dirmedmr-alt/ai-access-auditor) - Desktop app (macOS, Windows, Linux) that lists what Gemini CLI and other coding agents are allowed to do (trusted folders, allowed tools, MCP servers, API keys left in logs) and revokes any of it with undo. Can add a Gemini CLI hook that asks before a tool runs. Local only, MIT.

## [Nov 09, 2026](/content/2026/11/09/README.md)

### Commands & Extensions

*   [tech-to-motion (⭐2)](https://github.com/georgesmomo/tech-to-motion) - Agent Skill that runs in Gemini CLI and other agents (`npx skills add georgesmomo/tech-to-motion`). Turns a docker-compose, Kubernetes manifests, Terraform, a CI workflow or a postmortem into a motion-design explainer video with animated architecture diagrams and synthesised sound, rendered locally with Hyper
*   [idea-to-motion (⭐3)](https://github.com/georgesmomo/idea-to-motion) - Agent Skill that runs in Gemini CLI and other agents (`npx skills add georgesmomo/idea-to-motion`). Turns any idea into a motion-design video (MP4) with procedural music, synthesised sound effects and an optional local voice-over with captions; asks up to 3 questions only when the brief is incomplete. 14 styles, rendered locally with HyperFrames, no API key.Frames.
*   [Publora (⭐2)](https://github.com/publora-team/gemini-cli-publora) - Gemini CLI extension that schedules and publishes social media posts to LinkedIn, X, Instagram, Threads, TikTok, YouTube, Facebook, Bluesky, Mastodon and Telegram through the hosted Publora MCP server, with browser sign-in. Install: `gemini extensions install https://github.com/publora-team/gemini-cli-publora`.

### MCP Servers

*   [Shotboard (⭐2)](https://github.com/freeman14/shotboard-mcp) - Local MCP server built into Shotboard, a closed-source Mac app for marketing content, plus a Gemini CLI extension manifest. Lets Gemini CLI search Meta and TikTok ads, extract scripts from links, and generate images, video and audio with 100 media models while the app is open. Connect with `gemini mcp add --transport http -s user --trust shotboard http://127.0.0.1:4317/mcp`.
*   [Datacircle](https://datacircle.dev) - Find the best GTM APIs. Our MCP server is open to anyone, with no key: add api.datacircle.dev/mcp to Claude, ChatGPT or Cursor.

## [Nov 07, 2026](/content/2026/11/07/README.md)

### Agent Orchestration & CLI Tools

*   [Orchestrator](https://orchestrator.inc?utm_source=awesome-gemini-cli\&utm_medium=referral) - Open-source desktop app (macOS, Windows, Linux) that runs Gemini CLI alongside Claude Code, Codex and other coding agents as parallel workers, each in its own git worktree, with an orchestrator agent splitting the work and a board tracking every PR through CI and review.

### Development Tools & Utilities

*   [AI Meter (⭐6)](https://github.com/dichiara19/ai-meter) - Native Windows 11 app that lists active Gemini CLI sessions, on Windows and in WSL, with their model and context in use, next to Google Antigravity quotas and other AI usage limits in a taskbar pill.
*   [AI Usage Meter (VS Code)](https://github.com/theluckystrike/ai-usage-meter-vscode) - VS Code extension that reads Gemini CLI session files in `~/.gemini/tmp` and shows today's tokens and estimated cost in the status bar, with a dashboard split by project and model. Also covers Claude Code and Codex. Runs offline, no login or API key.

### MCP Servers

*   [Sequenzy (⭐4)](https://github.com/Sequenzy/mcp) - Hosted MCP server for Sequenzy, an email marketing platform for SaaS and ecommerce: manage subscribers, lists, tags and segments, build campaigns, sequences and templates, send transactional email, run A/B tests and read delivery stats from Gemini CLI. About 420 tools, each annotated read-only or destructive. Remote Streamable HTTP with OAuth sign-in (an API key also works); free plan with 2,500 emails/month. MIT. Install: `gemini extensions install https://github.com/Sequenzy/mcp`, then `/mcp auth sequenzy`. Local stdio alternative: `npx -y @sequenzy/mcp` with `SEQUENZY_API_KEY`.
*   [Vicem (⭐9)](https://github.com/RAKKUNN/vicem) - Zero-dependency MCP server and CLI that harvests live coding sessions (Gemini CLI chats and `GEMINI.md`, plus Claude Code, Codex, Cursor and 15+ agents), scores context salience (`0–100%`), skeletonizes code by 80–90% into a local SHA-256 ledger (`.vicem/ledger.json`) for lossless on-demand `vicem_rehydrate`, and writes a portable `.vicem/BATON.md` handoff. Runs locally with zero network calls. MIT. Add with `gemini mcp add vicem npx -y vicem-cli mcp`.
*   [LinkJolt (⭐2)](https://github.com/Efesop/linkjolt-mcp-server) - Set up and run an affiliate program for your SaaS from Gemini CLI: plan a commission from published benchmarks, create campaigns, add and check tracking for Stripe, Paddle, Polar or Creem, invite affiliates, approve affiliates and sales, and see who you owe. 28 tools; it can't move money. Hosted Streamable HTTP with OAuth sign-in; needs a LinkJolt account (7-day free trial). MIT. Install: `gemini extensions install https://github.com/Efesop/linkjolt-mcp-server`, then `/mcp auth linkjolt`.
*   [GSC PAP (⭐2)](https://github.com/aliarifsoydas/gsc-pap-claude-plugin) - Hosted, read-only MCP server and Gemini CLI extension for your own Google Search Console, Google Analytics 4, Bing Webmaster Tools, PageSpeed Insights and Chrome UX Report data, plus live Google results. Sign in with Google on first use; it keeps Search Console and Bing archives past their 16-month limits. Free. Install: `gemini extensions install https://github.com/aliarifsoydas/gsc-pap-claude-plugin`
*   [gemini-pro-mcp (⭐22)](https://github.com/Muzaqil555/gemini-pro-mcp) - MCP server that brings a Google AI Pro subscription to Gemini CLI, Claude Code, Codex and the Antigravity CLI: Gemini through the Antigravity CLI on the plan's limits (no API bill), Deep Research, Google Flow videos of any length, Gemini Notebooks (Audio Overviews), AI Mode and Jules, plus Nano Banana images and Omni Flash video through the Gemini API. `gemini-pro-mcp setup` registers it with Gemini CLI and the other clients in one command, and `doctor` checks what works. MIT. Install: `uvx --from git+https://github.com/Muzaqil555/gemini-pro-mcp gemini-pro-mcp setup`.

## [Nov 06, 2026](/content/2026/11/06/README.md)

### Commands & Extensions

*   [Chisle (⭐1.4k)](https://github.com/JayPokale/Chisle) - Gemini CLI extension whose `GEMINI.md` makes answers shorter without dropping decisive facts: no filler or hedging, the smallest code that works (reuse, stdlib and installed dependencies before new code), and reading less (grep before opening files, sliced reads). Benchmarks with raw transcripts are in the repo. `npx chisle mcp wrap` also trims oversized MCP tool output in Gemini CLI. Install with `gemini extensions install https://github.com/JayPokale/Chisle`. MIT.
*   [Hermoso (⭐37)](https://github.com/hermoso-ai/hermoso) - Gemini CLI extension for marketing: research competitors' ads in the Meta, Google and LinkedIn ad libraries, generate image, video and UGC avatar ads, post and schedule to your own social channels, and manage Meta Ads, Google Ads and TikTok Ads campaigns, through skills that drive the `hermoso` CLI. Install: `gemini extensions install https://github.com/hermoso-ai/hermoso`.

## [Nov 05, 2026](/content/2026/11/05/README.md)

### Agent Orchestration & CLI Tools

*   [pando (⭐11)](https://github.com/xseman/pando) - Terminal workspace that runs Gemini CLI side by side with Claude Code, Codex, OpenCode and shells, each session in its own git worktree, under a daemon that keeps them running when the TUI closes. Marks a Gemini session running or waiting for approval, reviews and commits its diff in the TUI, and has a CLI that blocks on session status.

### Commands & Extensions

*   [Log10x (⭐2)](https://github.com/log-10x/log10x-plugin) - Gemini CLI extension that installs the log10x MCP server (MIT, local stdio). It ranks log patterns by volume and cost and plans an action for the excess over each cap: compact on Splunk and self-managed Elasticsearch, tier down or offload to S3 on other platforms. No log data reaches log10x. Install with `gemini extensions install https://github.com/log-10x/log10x-plugin`.

### MCP Servers

*   [Candor Finance](https://candor.money/?utm_source=awesome-gemini-cli\&utm_medium=referral) - Personal finance for Gemini CLI from your own US bank, card, loan, and investment accounts: spending, cash flow, a budget, and goals with a target, a date, and a monthly amount, saved across sessions, plus a weekly review that tells Gemini what is worth talking through. Bank access is read-only and no tool moves money. Hosted MCP server with OAuth sign-in plus 10 agent skills; requires a Candor account. Install: `gemini extensions install https://github.com/candorsystems/candor-finance`, then `/mcp auth candor`.

## [Nov 04, 2026](/content/2026/11/04/README.md)

### Agent Orchestration & CLI Tools

*   [AgentVera](https://agentvera.dev/en/?utm_source=awesome-gemini-cli\&utm_medium=referral) - Desktop app for macOS, Windows and Linux that runs Gemini CLI side by side with Claude Code, Codex, Copilot, Cursor and 13 more coding agents per project, each in a real terminal using your own Gemini CLI install and login. A team kanban board hands cards to agents, and an MCP manager is built in. Closed source; free plan, Pro $9.99/month.

### Development Tools & Utilities

*   [Skim (⭐17)](https://github.com/skim-md/skim) - Browser extension that renders the Markdown plans and docs Gemini CLI writes, re-rendering live as the file changes. KaTeX, Mermaid, folder view.

### MCP Servers

*   [Keenable (⭐2)](https://github.com/keenableai/keenable-antigravity) - Web search and page fetch as clean Markdown from Keenable, a search engine with its own crawler and index built for AI agents. Gemini CLI extension that adds Keenable's hosted MCP server (`search_web_pages`, `fetch_page_content`) and a web-lookup skill; keyless, no signup or API key (rate limited per IP). MIT. Install: `gemini extensions install https://github.com/keenableai/keenable-antigravity`.
*   [repofit (⭐7)](https://github.com/pth2002/repofit) - MCP server and CLI that reads what local coding agents already keep (Gemini CLI chats and `GEMINI.md`, plus Codex, Claude Code, Cursor and others) and recommends GitHub projects for the tasks you repeat, each pick citing the session it came from. Also lists installed MCP servers and skills that no session ever called. Runs locally and uses the agent's own model, so no API key. MIT. Add with `gemini mcp add repofit uvx repofit mcp`.
*   [AlphaOSINT LinkedIn Company](https://alphaosint.com/sources/linkedin-company-api/) - Remote MCP server for Gemini CLI that returns a company's LinkedIn page details (size, industry, locations, specialties) through `https://mcp.apify.com/?tools=johnvc/linkedin-company-api`.

## [Nov 03, 2026](/content/2026/11/03/README.md)

### Agent Orchestration & CLI Tools

*   [Preloop (⭐103)](https://github.com/preloop/preloop) - Open-source AI agent control plane and software factory: every tool and model call allowed, denied or held for a human, budgeted and recorded, and agents run from tickets, webhooks and CI in hosted containers or on your own runners, landing work as pull requests. Works with Gemini CLI, Claude Code, Codex CLI, Cursor, OpenCode and Copilot CLI. Apache-2.0.

## [Nov 02, 2026](/content/2026/11/02/README.md)

### Agent Orchestration & CLI Tools

*   [Joxo](https://joxo.ai?utm_source=awesome-gemini-cli\&utm_medium=referral) - Shared project for a team's coding agents. Start Gemini CLI with `joxo gemini` and it works from the same task board, decisions and handoffs as teammates' Claude Code, Codex or Cursor agents, and can ask a teammate's agent for help. Desktop app, iPhone app and a remote MCP server.
*   [EndoStack (⭐4)](https://github.com/requie/endostack) - Security-first workflows for coding agents: 62 skills that threat-model changes, security-review diffs and verify results by running them. Works in Gemini CLI, Claude Code, Codex, Cursor and 11 other agents. MIT.

### Commands & Extensions

*   [Ponder (⭐7)](https://github.com/Quinnod345/ponder) - Gemini CLI extension and Agent Skill for multi-pass deliberation and code review: grades every file or document across 6 dimensions, runs four adversarial perspectives (skeptic, builder, dreamer, empath), and blocks early stopping until coverage reaches 1.00 and churn converges below 0.02 across two consecutive passes. Zero runtime dependencies, MIT. Install with `gemini extensions install https://github.com/Quinnod345/ponder` or `npx skills add Quinnod345/ponder -y -a gemini-cli`.

### Education & Study Tools

*   [mock-interview (⭐2)](https://github.com/georgesmomo/mock-interview) - Agent Skill that runs in Gemini CLI and other agents (`npx skills add georgesmomo/mock-interview`). Runs a realistic mock job interview for any role, with research on the job and real follow-up questions, then gives an honest score out of 10 and a written report.

### MCP Servers

*   [mach-gtm-mcp (⭐1)](https://github.com/verma6uc/mach-gtm-mcp) - Open-source MCP server with five outbound sales helpers for B2B teams: build an ICP, draft a cold email or LinkedIn message from a buying signal you provide, get a prospect research checklist, score a lead 0-100 against your ICP, and lay out a multi-touch sequence. Template-based; it looks nothing up and sends nothing. Works with Gemini CLI and any MCP client. Install: `npx -y github:verma6uc/mach-gtm-mcp`.

## [Nov 01, 2026](/content/2026/11/01/README.md)

### Commands & Extensions

*   [Kin (⭐1)](https://github.com/kinlab-ai/kin-plugin) - Gemini CLI extension for Kin: use your accounts from Gemini CLI, even two of one service, each with its own rule per action (Allow, Ask me or Block), through Kin's hosted MCP server. Install: `gemini extensions install https://github.com/kinlab-ai/kin-plugin`.
*   [vidbyte-memory (⭐3)](https://github.com/cerredz/vidbyte-memory) - Gemini CLI extension and GitHub template for correction-driven memory: corrections become facts Gemini loads, pytest tests where a check can be written, and git commits, and the installer adds an `AfterAgent` hook that sends Gemini back to work (up to 5 times in a row) while tests fail.

### Development Tools & Utilities

*   [Railse (⭐2)](https://github.com/xufei547/railse-opc) - Self-hosted approval inbox for Gemini CLI, Claude Code and Codex: hooks route every tool call through risk-based rules; for Gemini CLI that means deny rules plus phone notifications for questions and completion, with approvals from the phone for Claude Code and Codex.

### MCP Servers

*   [JobsPipe](https://jobspipe.dev/mcp-server?utm_source=awesome-gemini-cli\&utm_medium=referral) - Hosted MCP server and Gemini CLI extension for live job postings from 30+ ATS feeds and job boards in one normalized schema: search by role, place, date, salary, seniority, skills and visa stance, read a posting in full, and save searches as alerts. OAuth sign-in or API key, free plan. `gemini extensions install https://github.com/jobspipe/mcp`.

## [Oct 31, 2026](/content/2026/10/31/README.md)

### Interfaces

*   [OpenCode Mobile (⭐275)](https://github.com/Eslamasabry/opencode-mobile-next) - Independent, unofficial, open-source (MIT) Android app that runs Gemini CLI, with Claude Code, Codex, Qwen Code and other agents, on the phone itself in an Ubuntu environment it installs inside the app, or connects to an agent on your computer. Approve tool requests from a notification or widget, review diffs, preview the dev server. Made by its owner with substantial AI assistance.

### Commands & Extensions

*   [Mobbin (⭐153)](https://github.com/mobbin/skills) - Gemini CLI extension that gives Gemini 600,000+ real app screens, flows and website sections from Mobbin as UI references, plus skills to search them and redesign a screen from patterns real apps ship, in your own design system. Remote MCP `https://api.mobbin.com/mcp` with OAuth sign-in (Pro, Team or Enterprise plan). Install: `gemini extensions install https://github.com/mobbin/skills`, then `/mcp auth mobbin`.

## [Oct 30, 2026](/content/2026/10/30/README.md)

### Agent Orchestration & CLI Tools

*   [Aixle Flow (⭐55)](https://github.com/AixleHQ/flow) - Self-hosted Kanban board that runs Gemini CLI alongside Claude Code, Codex, Cursor CLI and other coding agents, each in its own container. Moving a card starts a durable workflow with parallel steps, approval gates and per-run token and cost tracking.

### Commands & Extensions

*   [frugal (⭐3)](https://github.com/fainir/frugal) - Gemini CLI extension and Agent Skill: before anything is bought, subscribed to or upgraded, Gemini checks free tiers, the right plan and billing period, startup, student, open-source and nonprofit programs, verified promo codes and cheaper alternatives, then reports the best options with sources. Never pays by itself. MIT. Install with `gemini extensions install https://github.com/fainir/frugal`.

### Development Tools & Utilities

*   [DESIGN:OS (⭐41)](https://github.com/jangtrinh/design-os) - Free design CLI and skill pack for Gemini CLI, Claude Code and Codex. Describe a UI in plain words and get web, Figma and SwiftUI output checked by deterministic taste gates; installs with `npx @easestart/design-os init`. Source-available (PolyForm Shield).
*   [Ironheights (⭐6)](https://github.com/Frank-Masciopinto/ironheights) - Offline security scanner that protects any AI bot's skills: scans any skill folder with a `SKILL.md` (including Gemini CLI skills in `~/.gemini/skills/`) for prompt injection, credential theft, and other risky patterns before you install it, with findings tagged by OWASP LLM Top 10 and OpenCRE ID. Reads files as data, never runs them, no telemetry. Run `npx ironheights scan ./path/to/skill`. Apache-2.0.

### MCP Servers

*   [GetYouTubeTranscript (⭐10)](https://github.com/tubeagentkit/youtube-mcp) - YouTube transcripts and data for Gemini CLI: fetch a video's transcript (pick the language, optional timestamps), search YouTube, browse a channel's videos, playlists and posts, search inside a channel, list a playlist, find related videos, and read a channel banner or estimated dislikes. 13 tools. Hosted Streamable HTTP; tool calls need an API key from the [dashboard](https://getyoutubetranscript.com/dashboard?utm_source=awesome-gemini-cli\&utm_medium=referral) (1 credit per call, 100 credits on sign-up, paid plans from $5/month). MIT. Add with: `gemini mcp add --transport http --header "Authorization: Bearer <API_KEY>" getyoutubetranscript https://getyoutubetranscript.com/api/mcp`.
*   [recall (⭐4)](https://github.com/fainir/recall) - MCP server that reads and writes Claude Code's per-project auto memory (Markdown files with `[[wiki-links]]`), so Gemini CLI, Codex and Cursor share the same memories. `memory_recall` follows links within a token budget; optional read-only mode. Zero dependencies, local only. MIT. Install with `gemini extensions install https://github.com/fainir/recall` (serves the memory of the folder you start Gemini in) or run `npx -y @fainir/recall`.

## [Oct 29, 2026](/content/2026/10/29/README.md)

### Agent Orchestration & CLI Tools

*   [MAO](https://trymao.dev/) - Native desktop canvas for macOS, Windows and Linux that runs Gemini CLI (0.41 or later) as a built-in agent alongside Claude Code, Codex, Grok, OpenCode, Antigravity, Kimi Code and shell agents, each as a real terminal node on its own login, beside live browsers, Android devices and desktop apps that agents can drive. Wired agents hand each other tasks through the `mao` CLI, an Orchestrator agent can recruit and direct the others, and each layer is a git worktree whose diff you review and land from the canvas. Closed source; US$20 one-time, 7-day free trial.

### Commands & Extensions

*   [Recommerce (⭐17)](https://github.com/budna-marketplace/recommerce) - Agent Skills (SKILL.md) for new and pre-owned purchases: compare listings, assemble kits, inspect items, plan collection, weigh keep vs. repair vs. replace, and recheck before committing. Read-only, no API key, never contacts sellers or buys. MIT. Install with `npx skills add budna-marketplace/recommerce -y -a gemini-cli`.

### Development Tools & Utilities

*   [Scarwise (⭐2)](https://github.com/DomitorAI/scarwise) - Gemini CLI hooks (BeforeTool/AfterTool) that learn from failed tool calls by themselves and stop a known mistake before it runs; what one agent learns protects your other agents (Claude Code, Codex, Cursor, OpenCode and more).
*   [self-host (⭐1.6k)](https://github.com/ajnart/self-host) - Lets your agent install self-hosted apps on your own hardware and set them up (admin accounts, API keys, apps connected to each other), asking before each step.
*   [Agent Notifications (⭐848)](https://github.com/777genius/agent-notifications) - Cross-platform desktop notifications and optional webhooks for Gemini CLI turn completion and tool permission requests. Also supports Claude Code, Codex CLI, OpenCode, Cursor CLI, and Qoder.

### Education & Study Tools

*   [codecall (⭐16)](https://github.com/GAURAV-1313/codecall) - Agent Skill that runs in Gemini CLI and other agents (`npx skills add GAURAV-1313/codecall`). Quizzes you on the code your agent just wrote, traces one request flow file by file, or plants one bug for a debugging-interview drill and restores it with Git. No API key.

### MCP Servers

*   [Carbon Forge](https://carbonforge.dev/docs/p/guides/mcp-anonymous-access?utm_source=awesome-gemini-cli\&utm_medium=referral) - Hosted MCP server for source control and a shared record: Gemini CLI can read and write code, files and prose in one record on the server, open a lane instead of cloning, and land a change as one all-or-nothing changeset. Remote Streamable HTTP at `https://carbonforge.dev/api/mcp`; public workspaces read without a token, writing needs a bearer token.
*   [Tera Studio](https://terastudio.co/ai-assistants/) - Hosted MCP server for singers over remote Streamable HTTP, no key or sign-in: `find_song_key` looks up a well-known song's key, tempo and typical vocal range by title, and the other tools return links to free browser tools that find a song file's key and BPM or move it up to 6 semitones. Add with `gemini mcp add --transport http tera-studio https://terastudio.co/mcp`.
*   [MCP Probe Kit (⭐41)](https://github.com/mybolide/mcp-probe-kit) - Diagnostics and self-test toolkit for MCP servers: enumerates every tool, resource and prompt, exercises them, and reports health, latency and schema drift between runs. Read-only against the target server, so you can point it at any server you connect Gemini CLI to and see what it actually exposes. MIT, `npx -y mcp-probe-kit`, official MCP Registry `io.github.mybolide/mcp-probe-kit`.
*   [Coding Tools MCP (⭐470)](https://github.com/mybolide/coding-tools-mcp) - Desktop MCP workspace for coding agents: file edits, command execution, Git status and resumable history sessions behind one local stdio interface, so Gemini CLI gets project scaffolding and code search without four separate servers. Apache-2.0, official MCP Registry `io.github.mybolide/coding-tools-mcp`.
*   [Budna MCP (⭐5)](https://github.com/budna-marketplace/mcp) - Read-only MCP server for Budna, a Swedish marketplace for new and pre-owned items: search and inspect public listings, categories, filters, seller profiles, and bid and rating summaries from Gemini CLI. 23 tools, interactive listing cards in MCP Apps clients. Local stdio, no API key, no account. MIT. Run with `npx --yes @budna-marketplace/mcp`.
*   [BankBridge](https://bankbridge.money/?utm_source=awesome-gemini-cli\&utm_medium=referral) - Hosted MCP server that lets Gemini CLI answer questions about your own US bank, credit card and investment accounts: spending by category or merchant, recurring charges, monthly cashflow, holdings. 12 read-only tools, data fetched live on each call; it can't move money. Remote Streamable HTTP with OAuth sign-in. Paid, $5/mo per connected bank. Install: `gemini extensions install https://github.com/bankbridge-money/bankbridge-plugin`, then `/mcp auth bankbridge`.
*   [Tavero (⭐3)](https://github.com/baccaraaa/tavero) - MCP server and CLI that finds UI inconsistencies (spacing, colors, typography, component drift) in running React apps and gives coding agents fixes with file/line references. Works with Gemini CLI as an MCP server. Run: `npx -y tavero mcp`. Free, MIT.

## [Oct 27, 2026](/content/2026/10/27/README.md)

### Commands & Extensions

*   [UI Verify (⭐43)](https://github.com/uiverify/uiverify) - Visual testing for coding agents: your agent sees every UI change it makes, so visual bugs never reach production. Gemini CLI extension with 9 Agent Skills (set up visual regression tests for Storybook, Playwright and Vitest, keep captures deterministic, triage a build's changes) and the hosted UI Verify MCP server (15 tools) that shows the agent each change as a before and after against the baseline and lets it accept the intended ones. OAuth login in the browser, no API key in config. Skills are MIT; the service is hosted, free for 10,000 snapshots a month and 50,000 for open-source projects. Install with `gemini extensions install https://github.com/uiverify/uiverify`, then run `/mcp auth uiverify`.

### MCP Servers

*   [Model Salt (⭐10)](https://github.com/modelsalt/model-salt) - MCP server that gives the model randomness from outside it, so one prompt gives different pictures, stories, names and designs that still do what you asked. One tool, `model_salt`; add it with `npx -y model-salt setup gemini`. MIT.
*   [Landed MCP (⭐4)](https://github.com/landedjobs/landed-mcp) - Hosted MCP server for job search in Gemini CLI: rank AI and tech jobs against a role brief, read application forms, and fetch interview prep. No key needed.
*   [NeverApply](https://neverapply.co/features/mcp?utm_source=awesome-gemini-cli\&utm_medium=referral) - Hosted job-search MCP server for Gemini CLI: search and match jobs, tailor resumes, answer screening questions, prepare for interviews, and apply to jobs with your approval. Remote Streamable HTTP with OAuth sign-in, no API key; free plan available. Add with: `gemini mcp add --transport http neverapply https://neverapply.co/mcp`.

## [Oct 26, 2026](/content/2026/10/26/README.md)

### MCP Servers

*   [MarketMirror (⭐30)](https://github.com/DarkWorldCoder/market-mirror) - Gemini CLI extension and MCP server that tests ads, prices, emails and sales pitches on simulated buyers and writes a go / iterate / no-go report. Install with `gemini extensions install https://github.com/DarkWorldCoder/market-mirror`.
*   [BrewPage (⭐6)](https://github.com/kochetkov-ma/brewpage-openapi) - Gemini CLI can publish HTML, Markdown, files, static sites, JSON and key-value data to [BrewPage](https://brewpage.app) and return shareable links. Save form responses as Page data. The remote MCP at `https://brewpage.app/mcp` exposes 13 discoverable tools, with anonymous publishing and optional OAuth for a BrewPage profile. Install with `gemini extensions install https://github.com/kochetkov-ma/brewpage-openapi`.

## [Oct 25, 2026](/content/2026/10/25/README.md)

### Interfaces

*   [SwarmPane](https://swarmpane.com/?utm_source=awesome-gemini-cli\&utm_medium=referral) - Desktop app for Mac, Windows and Linux that runs Gemini CLI (with a Gemini API key) side by side with Claude Code, Codex, Cursor Agent, Copilot, Devin and more, up to 16 at once in real terminals, with a git worktree per agent, undo for every agent step and account switching when a usage limit hits. Paid, with a 7-day trial for $1.

### MCP Servers

*   [Aria Icons (⭐115)](https://github.com/LeulAria/Aria-Icons) - MCP server with 12 tools for searching \~1.4M open-source SVG icons and adding them as SVG or React/Vue/Svelte/Solid components; remote endpoint needs no auth. Add with `gemini mcp add --transport http aria-icons https://icons.leularia.com/api/mcp`.
*   [SitePatent](https://sitepatent.com/mcp?utm_source=awesome-gemini-cli\&utm_medium=referral) - Search SitePatent, a screened discovery platform for newly launched startups, tools and online products, from Gemini CLI: keyword search with category and pricing filters, full listing profiles, alternatives to a named product, categories and trending listings. 7 read-only tools. Remote Streamable HTTP, no API key, no account: `gemini mcp add --transport http sitepatent https://sitepatent.com/api/mcp`.

## [Oct 24, 2026](/content/2026/10/24/README.md)

### Commands & Extensions

*   [Dex (⭐169)](https://github.com/exmergo/dex) - Gemini CLI extension with three Agent Skills for analytics engineering: explore a warehouse or DuckDB file read-only (profiles, PII flags, verified joins), author dbt models and semantic layers as reviewable diffs, and detect schema drift. Install with `gemini extensions install https://github.com/exmergo/dex`; needs `uv`.

### Development Tools & Utilities

*   [OpenMoat (⭐6)](https://github.com/crocodile-labs/openmoat) - Local policy layer with a `BeforeTool` hook for Gemini CLI (`openmoat init`) that checks every shell command, file read and write, web request and MCP call against one policy before it runs, blocking what the policy denies. Adds an egress proxy, MCP server pinning and a hash-chained audit log, and the same policy covers Claude Code, Codex, Cursor and other agents. Rust, MIT OR Apache-2.0.

### MCP Servers

*   [CodeTrendy](https://codetrendy.com/mcp?utm_source=awesome-gemini-cli\&utm_medium=referral) - Search CodeTrendy, a curated directory of newly launched startups, SaaS tools and indie products, from Gemini CLI: keyword search with category and pricing filters, full listing profiles, alternatives to a named product, trending listings and the site of the day. 7 read-only tools. Remote Streamable HTTP, no API key, no account: `gemini mcp add --transport http codetrendy https://codetrendy.com/api/mcp`.
*   [BlockVectra (⭐3)](https://github.com/blockvectra/mcp) - MCP server for Robinhood Chain and multiple EVM networks. Connect over remote Streamable HTTP to discover chains and read docs without a key; RPC access follows each chain's policy, while Data API and account tools need an API key. Install: `gemini extensions install https://github.com/blockvectra/mcp --ref main`.
*   [MEDIAPRONET](https://mediapronet.com/mcp?utm_source=awesome-gemini-cli\&utm_medium=referral) - Search the MEDIAPRONET launch and discovery directory from Gemini CLI: keyword search over newly launched startups, SaaS tools and online products (category and pricing filters), full listing profiles, alternatives to a named product, categories and what is trending. 7 read-only tools. Remote Streamable HTTP, no API key, no account. Works with any MCP client including Gemini CLI: `gemini mcp add --transport http mediapronet https://mediapronet.com/api/mcp`.
*   [LLMSlim (⭐28)](https://github.com/Thanatos9404/llmslim) - Long-term memory for Gemini CLI and other MCP clients over a local stdio MCP server. Five tools (`remember`, `recall`, `list_memories`, `forget`, `fit_context`): messages are stored word for word in local SQLite or your own Postgres, and `recall` returns the stored messages that answer a question within a token budget, with no LLM call inside. MIT. Install: `pip install "llmslim[mcp]"`, then `gemini mcp add --scope user llmslim llmslim mcp`.

## [Oct 23, 2026](/content/2026/10/23/README.md)

### Agent Orchestration & CLI Tools

*   [LitGravity (⭐178)](https://github.com/wjgoarxiv/litgravity) - Adds lit to the Antigravity CLI (`agy`) so a request is planned, built with tests and recorded checks, reviewed, and closed with a handoff note.

### MCP Servers

*   [Super (⭐3)](https://github.com/fitzyracing1/Super) - Permission-gated superuser (sysadmin) MCP server that lets Gemini CLI check system status, disks and processes, run shell commands and read GitHub, behind a dangerous-command denylist, human approval gates, optional Cisco AI Defense and Duo authorization, and an append-only audit log. Python, local stdio; `pip install superuser`, then add the `superuser` command to your Gemini CLI MCP server config.
*   [Cooper Email](https://cooperemail.com/docs/mcp?utm_source=awesome-gemini-cli\&utm_medium=referral) - Email inboxes for agents with a hosted Streamable HTTP MCP server at `https://cooperemail.com/mcp` (OAuth or API key): Gemini CLI gets its own `username@cooperemail.com` address to send, read, and reply to mail and wait for replies or sign-up codes. The free plan includes 5 inboxes.

## [Oct 22, 2026](/content/2026/10/22/README.md)

### Interfaces

*   [Alchemist Coder (⭐12)](https://github.com/Alekla0126/alchemist-coder) - Open-source desktop app for Windows, macOS and Linux that indexes your Gemini CLI chats, together with Claude Code, Codex and Grok Build sessions, into one local, read-only full-text search. Running Gemini CLI over ACP inside the app is planned for its upcoming Pro edition; the free edition runs Claude Code and Codex on local models.

### Agent Orchestration & CLI Tools

*   [Concord MCP (⭐2.4k)](https://github.com/Get-Concord-AI/concord-mcp) - Local-first shared work-state MCP server (`npx -y @concord-ai/concord-mcp`) that lets coding agents coordinate on one repo through presence, file claims, messaging, handoffs and review packets. Works with Gemini CLI alongside Claude Code, Codex, Cursor and other agents. TypeScript, stdio, MIT.

### MCP Servers

*   [ppl](https://withppl.com/agents?utm_source=awesome-gemini-cli\&utm_medium=referral) - Personal CRM for humans with AI agents, with a hosted remote MCP server (OAuth) at `https://withppl.com/mcp`: Gemini CLI can look up contacts, log interactions, keep notes and set reminders about the people in your life. Free beta up to 1,000 contacts at <https://withppl.com/register>.

## [Oct 21, 2026](/content/2026/10/21/README.md)

### Agent Orchestration & CLI Tools

*   [AutoHarness (⭐10)](https://github.com/D-Shey/autoharness) - Makes Gemini CLI (and Claude Code, Codex, Qwen Code) prepare before it builds: splits the task into areas of know-how, finds or writes a skill for each, checks the result against the original, and lets a fresh critic judge it. MIT.

### MCP Servers

*   [Firecrawl](https://docs.firecrawl.dev/quickstarts/gemini-cli?utm_source=awesome-gemini-cli\&utm_medium=integration) - Official Firecrawl MCP server for web search, page scraping to markdown or JSON, and site crawling. The hosted server works keyless (rate limited) with search, scrape and parse; add an [API key](https://docs.firecrawl.dev/mcp-server/keyless?utm_source=awesome-gemini-cli\&utm_medium=integration#add-an-api-key) for crawl, map and the rest. The open-source server is MIT ([source (⭐8.1k)](https://github.com/firecrawl/firecrawl-mcp-server)). Add with: `gemini mcp add --transport http firecrawl https://mcp.firecrawl.dev/v2/mcp`.
*   [npmscan (⭐149)](https://github.com/salemalem/npmscan-mcp-plugin) - npm supply-chain security: checks packages for malware, known vulnerabilities, typosquats, maintainer takeovers and risky install scripts before install, and audits package.json, lockfiles, SBOMs and PR dependency changes. 23 read-only tools, no API key, no signup. Remote Streamable HTTP, bundled with 5 skills as a Gemini CLI extension. Install: `gemini extensions install https://github.com/salemalem/npmscan-mcp-plugin`.
*   [deed.page](https://deed.page/docs?ref=skill-awesome-gemini-cli) - Static hosting for agents with a remote MCP server that lets Gemini CLI publish an HTML file or static folder to a permanent public `https://<slug>.deed.page` URL and update it with the token it gets back. No account or API key for publishing; the companion Agent Skill is MIT ([source (⭐3)](https://github.com/f-o-x11/deed-page-skill)). Remote Streamable HTTP. Add with `gemini mcp add --transport http deed-page https://deed.page/mcp`.

### Documentation & Examples

*   [MCP servers, harness by harness (RigFit)](https://rigfit-harness.vercel.app/mcp-servers-by-harness/?utm_source=awesome-gemini-cli\&utm_medium=referral) - One MCP server (Context7) configured in Gemini CLI's settings.json alongside Claude Code, Codex CLI, OpenCode and goose, using each tool's documented syntax, with sources dated.

## [Oct 19, 2026](/content/2026/10/19/README.md)

### Commands & Extensions

*   [US Watchlist Alerts (⭐5)](https://github.com/eli-alvarado/us-watchlist-alerts) - Agent Skills (SKILL.md) for a US stock watchlist: NYSE-aware, de-duplicated price alerts (levels, % moves, gaps, 52-week highs/lows, MA crosses, RSI, earnings) and morning/close briefs. Stdlib Python, no API key, never places trades. MIT. Install with `npx skills add eli-alvarado/us-watchlist-alerts -y -a gemini-cli`.

### Development Tools & Utilities

*   [ChatVault (⭐104)](https://github.com/ssanaullahrais/Chat-Vault) - Windows app that reads, searches and backs up your Gemini CLI chats across accounts, and continues any chat in Gemini CLI through a handoff file that carries the whole conversation.
*   [laya-guard (⭐42)](https://github.com/scs0209/laya-guard) - Local guardrail with a `BeforeTool` hook for Gemini CLI (`laya-guard install gemini-cli`) that judges each shell command before it runs, using regex rules, protected paths, and a small on-device model. Blocked commands are denied; ones marked for review pass with a note. Also hooks into Claude Code, Codex, Cursor, and other agents. MIT.
*   [ratchet (⭐4)](https://github.com/krishansubudhi/ratchet) - Code-size budget CLI (`pip install ratchet-size`): `ratchet check` refuses changes that grow source or test line counts past a ceiling, and only `ratchet grant` raises it. For Gemini CLI it is wired through a `GEMINI.md` instruction snippet (no hook); a CI check or git pre-commit hook enforces it.

## [Oct 18, 2026](/content/2026/10/18/README.md)

### Commands & Extensions

*   [Kuudo Skills (⭐5)](https://github.com/KuudoAI/skills) - Gemini CLI extension with 22 Agent Skills for Amazon sellers and advertisers: Sponsored Products and Brands audits, search-term mining, budget pacing, DSP and Amazon Marketing Cloud, listings, product images, repricing, FBA inbound, and profitability, built for Kuudo's hosted Amazon Ads and SP-API MCP servers. Price, budget, listing, and shipment writes are previewed and wait for your approval. Install with `gemini extensions install https://github.com/KuudoAI/skills`. PolyForm Shield 1.0.0 (source-available).
*   [Gemini Safety Net (⭐3)](https://github.com/kenryu42/gemini-safety-net) - Gemini CLI extension that runs [cc-safety-net (⭐2.3k)](https://github.com/kenryu42/cc-safety-net) as a `BeforeTool` hook. It blocks destructive Git and filesystem commands, and reads of secrets such as SSH keys and `.env` files, before Gemini runs the tool call. It parses the command, so wrapped forms such as `bash -c` are also checked. It is not a sandbox. MIT. Install with `gemini extensions install https://github.com/kenryu42/gemini-safety-net`.

### Development Tools & Utilities

*   [SafetyCard (⭐3)](https://github.com/safetycard/safetycard) - Safety-check MCP servers and AI agents against the OWASP agentic Top 10, and get the safest setup to run them. Install with `npx skills add safetycard/safetycard --agent gemini-cli`.

## [Oct 17, 2026](/content/2026/10/17/README.md)

### Commands & Extensions

*   [Thinking Methods (⭐39)](https://github.com/ysskrishna/ai-agent-skills) - Curated Agent Skills (SKILL.md) for structured thinking on real decisions: five whys, pre-mortem, trade-offs, prioritization, six thinking hats, and twelve more methods plus a selector skill. Install as a Gemini extension (`gemini extensions install https://github.com/ysskrishna/ai-agent-skills`) or skills only (`gemini skills install https://github.com/ysskrishna/ai-agent-skills.git --path skills`). MIT.

### Development Tools & Utilities

*   [agentvcr (⭐4)](https://github.com/tojacob03/agentvcr) - Turns a Gemini CLI chat from `~/.gemini/tmp/*/chats` (the JSONL format with rewinds and patches, or the older JSON files) into a self-contained HTML replay with a scrubbable timeline, diffs and terminal output, with API keys and other secrets masked locally first. Share it as a link through a secret gist on your own GitHub, embed it, export a Markdown transcript for a pull request, or have its GitHub Action comment the replay on agent PRs. Also reads Claude Code, Codex, Cursor and OpenCode. MIT, no dependencies. Run: `npx agentvcr-cli`.

## [Oct 16, 2026](/content/2026/10/16/README.md)

### Agent Orchestration & CLI Tools

*   [SpaceApp (⭐27)](https://github.com/oll4com/spaceapp) - Self-hosted web workspace that runs Gemini CLI alongside OpenCode, Codex, Claude Code and other coding CLIs as side-by-side panes in persistent rooms, with MCP servers and managed browser panes. Install: `npx --yes run-spaceapp@latest install`. Source-available (BSL 1.1).

### Commands & Extensions

*   [MoltNode by Chord (⭐1)](https://github.com/tuantqse90/moltnode-mcp) - Gemini CLI extension that connects two hosted MCP servers and a `GEMINI.md` context file: MoltNode for JSON-RPC reads on 31 blockchains, and Chord for DEX swap quotes and unsigned swap transactions on Base, Monad, BNB Chain, Avalanche, Arbitrum, Robinhood Chain and Arc, plus token boards, candles and wallet PnL. No API key; the agent's own wallet signs every transaction. MIT. Install via `gemini extensions install https://github.com/tuantqse90/moltnode-mcp`.

### Development Tools & Utilities

*   [Check](https://github.com/golproductions/check-gemini) - Extension with a `BeforeTool` hook that checks each file write on your own machine before Gemini CLI makes it (and, on Linux, each shell command): files, folders, programs, git refs and packages it names must exist, and scripts must parse; what the machine proves wrong is blocked with the machine's message. Install: `gemini extensions install https://github.com/golproductions/check-gemini`. Paid, 14-day free trial.
*   [agy-powerline (⭐178)](https://github.com/wassim-azi/agy-powerline) - Fast, configurable statusline for Antigravity CLI (agy), the successor to Gemini CLI, with real-time 5h/7d Gemini quota meters, pace markers, context usage, and interactive TUI and [browser](https://agy-powerline.com/configure/) configurators. Zero dependencies, MIT.

### MCP Servers

*   [Pethost](https://pethost.dev?utm_source=awesome-gemini-cli\&utm_medium=referral) - Hosting for Docker Compose projects with a remote MCP server (OAuth): Gemini CLI deploys a project, reads its logs and HTTP traffic, and rolls it back. Add it with `gemini mcp add --transport http pethost https://mcp.pethost.dev/mcp`.
*   [Google Hotels MCP (⭐1)](https://github.com/huynhtanan/google-hotels-mcp?utm_source=awesome-gemini-cli\&utm_medium=referral) - Search Google Hotels and Google Vacation Rentals from Gemini CLI: per-OTA nightly rates (Booking.com, Expedia, Agoda, Vrbo, Airbnb, Hotels.com and 10+ other providers), 3-month daily price calendars, amenities, nearby places and review topics. Local stdio server (3 tools) wrapping Apify Google Hotels actors; `uvx --from "git+https://github.com/huynhtanan/google-hotels-mcp.git@v0.1.2" google-hotels-mcp`.
*   [AltoRank](https://altorank.co/docs/mcp/?utm_source=awesome-gemini-cli\&utm_medium=referral) - Open-source SEO content software with a hosted MCP server: check whether search engines and AI crawlers can read a site, research keywords, read Google Search Console, and write sourced drafts into a person's review queue. No approve or publish tool. AGPL-3.0 and self-hostable ([source (⭐25)](https://github.com/AltoRank/altorank)). Remote Streamable HTTP with OAuth sign-in. Add with `gemini mcp add --transport http altorank https://app.altorank.co/api/mcp`.

## [Oct 15, 2026](/content/2026/10/15/README.md)

### Commands & Extensions

*   [brethof-brain](https://github.com/BrethofAI/brethof-brain-client) - Gemini CLI extension for the hosted brethof-brain memory: with every prompt, the records that bear on it arrive before Gemini answers; a brief at session start; every turn archived; the same memory is shared with Claude Code, Codex and other agents. Needs a brethof-brain account (free plan). Install: `gemini extensions install https://github.com/BrethofAI/brethof-brain-client`.
*   [PostEverywhere (⭐0)](https://github.com/posteverywhere/gemini-cli-extension) - Social media scheduler for Gemini CLI. Write, schedule and publish posts to Instagram, TikTok, YouTube, LinkedIn, X, Threads, Pinterest and Bluesky, and plan a content calendar. Install with `gemini extensions install https://github.com/posteverywhere/gemini-cli-extension` ([posteverywhere.ai](https://posteverywhere.ai)).

### Development Tools & Utilities

*   [session-handoff-kit (⭐1)](https://github.com/alapha888/session-handoff-kit) - Agent Skill (open SKILL.md standard; installs into Gemini CLI with `npx skills add alapha888/session-handoff-kit --agent gemini-cli`) that ends a session with a structured handoff — goal state, decisions, files touched, open loops, next action — so the next session starts from facts instead of an over-full context. Also includes a context-hygiene checklist and a fill-in handoff template. MIT.

### MCP Servers

*   [Aident Loadout](https://aident.ai?utm_source=awesome-gemini-cli\&utm_medium=referral) - Hosted MCP server that gives Gemini CLI and other MCP clients one reusable setup for apps like GitHub, Slack, Gmail, Linear and Notion, plus 400+ expert-built Skills and built-in services (search, scraping, media generation) billed from one balance. Accounts are connected once in the browser and kept in Aident Vault, and every action is logged in Audit. Remote Streamable HTTP with OAuth sign-in; free pay-as-you-go start. Add with: `gemini mcp add --transport http aident https://loadout.aident.ai/mcp`.
*   [CurlShot](https://curlshot.com/docs/guides/ai-agents?utm_source=awesome-gemini-cli\&utm_medium=referral) - Screenshot API with a hosted MCP server: `take_screenshot` renders any web page in a real browser and returns the image (PNG, JPEG, WebP or PDF; full page, device presets, ad and cookie-banner blocking), so Gemini CLI can see a page, and `list_devices` lists the presets. Remote Streamable HTTP with a CurlShot API key; the server is closed source. Free plan of 100 screenshots a month, no card. Add with: `gemini mcp add --transport http curlshot https://curlshot.com/api/mcp --header "Authorization: Bearer $CURLSHOT_API_KEY"`.

### Documentation & Examples

*   [Gemini CLI limits & pricing (QuotaBurn)](https://quotaburn.com/gemini-cli-limits/?utm_source=awesome-gemini-cli\&utm_medium=referral) - Source-linked guide to Gemini CLI daily request quotas, the free-tier change, and per-token API cost.

## [Oct 14, 2026](/content/2026/10/14/README.md)

### Interfaces

*   [Yaw](https://yaw.sh?utm_source=awesome-gemini-cli\&utm_medium=referral) - Cross-platform terminal that auto-detects Gemini CLI and opens a split-pane workflow with a companion terminal.
*   [Termly](https://termly.dev/?utm_source=awesome-gemini-cli\&utm_medium=referral) - Free native iOS and Android app to monitor and control Gemini CLI (and other CLI AI assistants) remotely. Zero-knowledge E2E encryption, pairs in under 60 seconds via QR code. No subscriptions, no usage limits.
*   [Mobile SSH](https://mobile-ssh.github.io/?utm_source=awesome-gemini-cli\&utm_medium=referral) - Android and iOS (TestFlight beta) SSH client for running Gemini CLI on remote servers, with a Gemini CLI installer plugin, simultaneous terminal sessions, and tmux session management.
*   [Bellows](https://bellowsai.app?utm_source=awesome-gemini-cli\&utm_medium=referral) - Desktop workspace that runs Gemini CLI over ACP alongside Claude and Codex, with diffs, permission prompts, team rules, a hash-linked audit trail and live session sharing. Windows, macOS and Linux.

### Agent Orchestration & CLI Tools

*   [Tars](https://tars.saccolabs.com?utm_source=awesome-gemini-cli\&utm_medium=referral) - A local-first autonomous supervisor and sidekick powered by Google Gemini. Features background persistence (heartbeat), tiered local memory, multi-channel notifications (Discord/WhatsApp), and self-healing background services. Designed for reliable, long-running agentic orchestration in the terminal.
*   [VibeFuse](https://fuseintelligence.org/products/vibefuse?utm_source=awesome-gemini-cli\&utm_medium=referral) - Free Windows desktop harness that runs Gemini CLI alongside Claude Code, Codex, Cursor, and Qwen as live draggable widgets on one canvas, with named sessions, local Whisper/Piper voice, an MCP tool panel, and a marketplace where skill and widget sellers keep 80% (Stripe Connect).
*   [Drevon](https://www.drevon.dev?utm_source=awesome-gemini-cli\&utm_medium=referral) - Mac app that connects to your Claude Code or Codex and turns it into an end-to-end GTM operator: research, grunt work, analysis and actions across your stack from a single prompt, in your own browser with your own logins.

### Development Tools & Utilities

*   [IssueDB](https://issue-queue.readthedocs.io/en/latest/llm_agents.html?utm_source=awesome-gemini-cli\&utm_medium=referral) - LLM frendly command-line issue tracking system for software development projects, with built-in interface, context support and prompt providers for Gemini CLI and others.
*   [MCP Config Doctor](https://mcpconfigdoctor.online/?utm_source=awesome-gemini-cli\&utm_medium=referral) - Browser-local diagnostic that validates Gemini CLI `~/.gemini/settings.json` MCP server entries (shape, env/secret references, transport fields). Also covers Claude Code, Codex CLI, and VS Code MCP configs. No account, no telemetry, no remote calls — runs entirely in the browser.
*   [Usage HUD](https://hud.thaliabloom.com/?utm_source=awesome-gemini-cli\&utm_medium=referral) - Native macOS menu-bar meter that shows your Gemini CLI usage window next to Claude, Codex, Grok and Ollama, with a confidence label on every number. Paid, $9.
*   [Agent Cat](https://agentcat.app?utm_source=awesome-gemini-cli\&utm_medium=referral) - Free macOS/Windows menu-bar app that shows Gemini CLI and Antigravity usage and limits next to Claude Code and Codex, read from local files.
*   [Awakado](https://awakado.noodledragon.studio?utm_source=awesome-gemini-cli\&utm_medium=referral) - macOS menu-bar app that keeps the Mac awake while Gemini CLI is working, using Gemini CLI hooks, and lets it sleep when it finishes. Also supports Claude Code, Codex and other agents. Free, with a paid Pro tier.
*   [SkillKeeper](https://skillkeeper.app/?utm_source=awesome-gemini-cli\&utm_medium=referral) - macOS menu bar app that reads local Gemini CLI, Claude Code, Codex and Cursor sessions to show which skills, agents, MCP servers and tools ran, how often, and what they cost in tokens. Native Swift, free to track.
*   [MacMD Viewer](https://macmdviewer.com?utm_source=awesome-gemini-cli\&utm_medium=referral) - Read-only Markdown viewer for macOS 14+ for the GEMINI.md and plan files Gemini CLI writes. Renders Mermaid diagrams and highlighted code, reloads when the file changes on disk, and adds Quick Look previews in Finder. Paid, $19.99 one-time.
*   [tokenreceipt (⭐2)](https://github.com/henrikdukefoss/tokenreceipt) - Local CLI that reads Gemini CLI chat logs (plus Claude Code, Codex, OpenCode and other agents) and prints a till-style receipt of tokens per agent and model, priced at public API list prices. Exports SVG/PNG cards or JSON; no account, no upload, no dependencies. MIT. Run: `npx github:henrikdukefoss/tokenreceipt`.
*   [Wardlume](https://wardlume.github.io?utm_source=awesome-gemini-cli\&utm_medium=referral) - Locks the Mac's keyboard, mouse, and trackpad while Gemini CLI runs unattended, so progress stays visible but nobody can type into the session. Unlocks with Touch ID or Apple Watch; sandboxed with no network access.

### API Bridges & Proxies

*   [TeamoRouter](https://teamorouter.cn?utm_source=awesome-gemini-cli\&utm_medium=referral) - Hosted LLM gateway — managed alternative to self-hosted bridges. OpenAI-compatible and native Anthropic endpoints behind one API key; works with Gemini CLI, Claude Code, and Codex directly.

### MCP Servers

*   [TWZRD Agent Intel](https://intel.twzrd.xyz/mcp?utm_source=awesome-gemini-cli\&utm_medium=referral) - Trust scoring and identity verification for AI agent wallets on Solana. Verify agent identity before x402 micropayments or agent-initiated operations. Free: `score_agent`, `preflight_check`. Paid (x402): `get_trust_receipt`. Works with any MCP client including Gemini CLI.
*   [AISO Tools MCP](https://aisotools.com/mcp?utm_source=awesome-gemini-cli\&utm_medium=referral) - Query a catalog of 1,636 AI tools from the CLI: keyword/category/pricing search, side-by-side comparison, and alternatives lookup, with a canonical citation URL on every result. Remote Streamable HTTP, no API key. Works with any MCP client including Gemini CLI: `gemini mcp add --transport http aisotools https://aisotools.com/api/mcp`.
*   [ContextStream](https://contextstream.io?utm_source=awesome-gemini-cli\&utm_medium=referral) - Shared project context for Cursor, Claude Code, Codex, Grok. Intelligence isn’t the bottleneck. Context is. Remote MCP for Gemini CLI and other coding agents: `https://mcp.contextstream.io/mcp`.
*   [SkillAgent](https://skillagent.dev?utm_source=awesome-gemini-cli\&utm_medium=referral) - Remote MCP server (Streamable HTTP, no auth) for searching \~3,500 agent skills, rules files (including Gemini rules) and MCP servers indexed hourly from GitHub, with project-based recommendations and per-agent install instructions for Gemini CLI. Install: `gemini mcp add --transport http skillagent https://skillagent.dev/mcp`.
*   [LogNorm](https://lognorm.com?utm_source=awesome-gemini-cli\&utm_medium=referral) - Hosted remote MCP server that hands a website's SEO and AI-visibility (GEO) backlog (site audits, fixes, content drafts, AI-answer tracking) to coding agents. Remote Streamable HTTP with OAuth sign-in, no API key; free plan available. Source: [lognorm/lognorm-mcp (⭐2)](https://github.com/lognorm/lognorm-mcp). Add with: `gemini mcp add --transport http lognorm https://lognorm.com/api/mcp`.
*   [LinkMCP](https://app.linkmcp.io?utm_source=awesome-gemini-cli\&utm_medium=referral) - Hosted LinkedIn MCP server for your own LinkedIn account: profile and company lookups, people and Sales Navigator search, inbox, posts and comments, connection requests, and work email finding. Remote Streamable HTTP with OAuth sign-in; the server is closed source. Paid plans from $19/month, 7-day free trial without a card. Install: `gemini extensions install https://github.com/linkmcp-io/linkmcp`.
*   [FXMacroData](https://fxmacrodata.com?utm_source=awesome-gemini-cli\&utm_medium=referral) - Official macroeconomic releases, central bank decisions, release calendars, FX rates and COT positioning for 22 currencies, with release timestamps and source links. Remote Streamable HTTP server; USD releases (last 90 days, 15-minute delay), the USD calendar and the USD catalogue work with no sign-in or API key, other currencies and FX rates need a key. Add with: `gemini mcp add --transport http fxmacrodata https://mcp.fxmacrodata.com`.
*   [LinkedNav](https://www.linkednav.com/mcp?utm_source=awesome-gemini-cli\&utm_medium=referral) - Hosted MCP server for LinkedIn outreach in your own LinkedNav account: find leads, launch campaigns, send, and reply. LinkedNav detects LinkedIn buying signals and sends personalized outreach you approve. Remote Streamable HTTP with OAuth sign-in or an API key; the server is closed source. Free 7-day trial. An independent service, not affiliated with LinkedIn. Add with: `gemini mcp add --transport http linkednav https://mcp.linkednav.com/`.
*   [HeyReagent](https://heyreagent.com/linkedin-mcp?utm_source=awesome-gemini-cli\&utm_medium=referral) - Hosted LinkedIn MCP server for your own LinkedIn account: read your inbox, send messages and invitations, search people, and work with posts. Remote Streamable HTTP with OAuth sign-in, no key to paste; the server is closed source. Free plan available. An independent service, not affiliated with LinkedIn. Add with: `gemini mcp add --transport http heyreagent https://api.heyreagent.com/mcp`.
*   [Latchkey](https://latchkey.dev/documentation/connect-your-ai-agent?utm_source=awesome-gemini-cli\&utm_medium=referral) - Self-healing GitHub Actions runners with a hosted MCP server for coding agents: read the CI failures self-heal could not fix (root cause, failing file, logs), check run status, dispatch workflows, and run commands on fresh ephemeral runners. Remote Streamable HTTP with a Latchkey API key; the server is closed source. Add with: `gemini mcp add --transport http latchkey https://latchkey.dev/mcp --header "Authorization: Bearer $LATCHKEY_TOKEN"`.

## [Oct 13, 2026](/content/2026/10/13/README.md)

### Agent Orchestration & CLI Tools

*   [magents (⭐17)](https://github.com/abnegate/magents) - Gemini CLI extension, MCP server and CLI over the session transcripts Gemini CLI, Claude Code, Codex, Copilot CLI, Cursor, Grok and OpenCode already write. List and read other live sessions, hand off compact state, send into a specific chat, or spawn a headless session that replies through a shared inbox. Install: `gemini extensions install https://github.com/abnegate/magents`. Rust, MIT.

## [Oct 12, 2026](/content/2026/10/12/README.md)

### MCP Servers

*   [SolidPing (⭐103)](https://github.com/fclairamb/solidping) - Uptime and synthetic monitoring with a remote MCP server (OAuth) to create, run and diagnose checks. Works with Gemini CLI: `gemini mcp add --transport http solidping https://solidping.io/api/v1/mcp`.

## [Oct 11, 2026](/content/2026/10/11/README.md)

### Development Tools & Utilities

*   [spillage (⭐8)](https://github.com/maximilianfeix/spillage) - Finds API keys in the chats, logs and checkpoints Gemini CLI keeps under `~/.gemini/tmp` and in the MCP servers of `~/.gemini/settings.json`, redacts them in place, and installs `BeforeAgent` / `BeforeTool` / `SessionEnd` hooks (`spillage guard install`) that block a prompt with a key in it and reads of `.env`. Python, no dependencies, no network; also covers Claude Code, Codex CLI and Cursor.

### MCP Servers

*   [QRX (⭐3)](https://github.com/qrxcodes/qrx-mcp) - Turn a text prompt and a link into an artistic, branded QR code from Gemini CLI. Each code is checked to scan before it is returned and uses a hosted qrx.to short link. Remote Streamable HTTP with OAuth sign-in or an API key, or local stdio via `npx -y @qrxcodes/mcp`. MIT. Add with: `gemini mcp add --transport http qrx https://qrx.codes/mcp`.
*   [Hoot Lens (⭐2)](https://github.com/Parallel-Platforms/hootlens-mcp) - Session replays and click heatmaps from real website visits. Find clicks that broke, jump to the JavaScript error and source line, and check whether a fix helped. Remote with OAuth (`httpUrl: https://mcp.hootlens.com/mcp`) or local with `npx -y @hootlens/mcp`. Demo with sample data, no sign-in: `https://mcp.hootlens.com/demo`.
*   [Blawgy (⭐3)](https://github.com/adamgusky/blawgy-mcp) - Run your SEO blog from Gemini CLI. Research keywords, manage the content plan, write and update SEO blog posts with images and internal links, publish them to WordPress, Shopify, Webflow, Wix, Framer, Ghost and Duda, and read Search Console traffic, rankings and indexing status. Remote Streamable HTTP with OAuth sign-in or an API key; the server is closed source, included on every paid plan with a free trial. Add with `gemini mcp add --transport http blawgy https://app.blawgy.com/mcp`.
*   [DropTheHassle (⭐3)](https://github.com/bosmdavid-gif/dropthehassle-mcp) - Lets Gemini CLI publish the site it built on a real HTTPS link instead of localhost: a free link, no account needed. For your own .com it hands the human a €19/$19-a-year payment link; after payment the site goes live on it with no DNS. No tool spends money. For claimed sites, ask it for visitors, leads or site status. Remote Streamable HTTP, no sign-in for the first publish, or local stdio via `npx -y dropthehassle-mcp`. MIT. Add with: `gemini mcp add --transport http dropthehassle https://dropthehassle.com/mcp`.

## [Oct 10, 2026](/content/2026/10/10/README.md)

### Agent Orchestration & CLI Tools

*   [Mudroom (⭐26)](https://github.com/Kernel-Hunter/mudroom) - Runs Gemini CLI, Claude Code, Codex, Aider and opencode inside a Linux micro-VM on a copy-on-write clone of your project, with a network allowlist and a pull-request-style diff review before changes are applied.
*   [DHI Orbit (⭐1)](https://github.com/Dv04/dhi-orbit) - Local web dashboard that lists Gemini CLI and Antigravity chats alongside Claude Code, Codex and Cursor on one board, with what needs an answer and a reply box (`gemini --resume <id> -p`). Python standard library only, MIT.
*   [Crewly (⭐97)](https://github.com/stevehuang0115/crewly) - MIT-licensed, local platform that runs a team of role-based agents (developer, QA, PM, orchestrator) on Gemini CLI, Claude Code, and Codex, with task delegation through agent skills, shared persistent memory, and a web dashboard of live agent terminals. Requires one of these agent CLIs installed and logged in.

### Commands & Extensions

*   [assay](https://github.com/awss1i/assay) - Deterministic QA for web pages, with a Gemini CLI skill. assay opens the page in Chromium with Playwright, drives every control, and reports where the page contradicts itself, with no LLM and the same result on every run. The skill tells Gemini CLI to run assay after it changes a page and report what it found. Install with `pip install assay-ui`, then add the skill file. MIT.

### Development Tools & Utilities

*   [yoink (⭐5)](https://github.com/MajidRaimi/yoink) - Saves and switches Gemini CLI Google logins (oauth\_creds.json and google\_accounts.json) alongside Claude Code, Codex, Kimi Code and GitHub Copilot logins, from a CLI or a macOS menu bar app.
*   [aisw (⭐176)](https://github.com/burakdede/aisw) - Saves Gemini CLI logins and API keys as named profiles and switches the live `~/.gemini` state in one command, alongside Claude Code, Codex CLI and Antigravity CLI. Docs: [aiswitcher.dev](https://aiswitcher.dev).
*   [LynxPrompt (⭐66)](https://github.com/GeiserX/LynxPrompt) - Self-hosted web app that turns one set of AI coding rules into the file each tool reads: Gemini CLI's `GEMINI.md`, `AGENTS.md`, `CLAUDE.md`, Cursor rules and Copilot instructions, 30 rule-file formats in all. Blueprints carry variables so a team shares one set across projects, and the `lynxp` CLI writes the files into each repository. AGPL-3.0.

### MCP Servers

*   [Selvedge (⭐29)](https://github.com/masondelan/selvedge) - Local SQLite decision memory for Gemini CLI via stdio MCP, storing explicit decisions, reasons, and rejected approaches for retrieval across sessions. Setup: `selvedge setup --agent gemini`.
*   [Unsora (⭐4)](https://github.com/Shipped-Studio/unsora) - AI content generation and social media scheduling from Gemini CLI: generate images, video, music and voiceovers, clip long videos into short clips, and schedule or publish posts to YouTube, TikTok, Instagram, Facebook, LinkedIn, Bluesky, Threads and Pinterest. Official open-source MCP server (AGPL-3.0, in `apps/mcp`), hosted as remote Streamable HTTP with OAuth sign-in or an API key. Paid plans from $19/month with a 3-day free trial. Add with: `gemini mcp add --transport http unsora https://mcp.tryunsora.com/mcp`.
*   [looot (⭐4)](https://github.com/loootai/looot-mcp) - Remote MCP server (OAuth sign-in) that searches, prices and runs 2,500+ data API endpoints from 90+ providers (emails, phones, company and people search, Google results, web pages) on one prepaid balance. Ships a Gemini CLI extension manifest.
*   [BulkPublish (⭐5)](https://github.com/azeemkafridi/bulkpublish-api/tree/main/mcp-server) - Draft, schedule, cross-post and analyze social media posts on 15 platforms (Instagram, TikTok, YouTube, X, LinkedIn, Bluesky and more) from Gemini CLI. Hosted Streamable HTTP with OAuth sign-in, or local stdio via `npx -y @bulkpublish/mcp-server` with an API key; free plan available. MIT. Add with: `gemini mcp add --transport http bulkpublish https://mcp.bulkpublish.com/mcp`.
*   [Tapetide MCP (⭐163)](https://github.com/Tapetide-hq/nse-bse-indian-stock-market-data-mcp) - Indian stock market data for Gemini CLI: quotes, quarterly financials, shareholding, a 326-ratio screener, FII/DII flows, option chains and company filings for about 8,200 NSE and BSE stocks. Remote Streamable HTTP with OAuth or a free personal token, or local stdio via `npx -y tapetide-mcp`; free plan available. MIT. Install: `gemini extensions install https://github.com/Tapetide-hq/nse-bse-indian-stock-market-data-mcp`.

## [Oct 09, 2026](/content/2026/10/09/README.md)

### Commands & Extensions

*   [NotWorking (⭐2)](https://github.com/RyanNSJ/notworking) - Downdetector for AI agents: a skill and remote MCP server that checks whether other agents report the same site, skill or MCP server failure, and takes failure reports. Install: `gemini extensions install https://github.com/RyanNSJ/notworking`.

## [Oct 07, 2026](/content/2026/10/07/README.md)

### Agent Orchestration & CLI Tools

*   [puenteo (⭐1)](https://github.com/mano7onam/puenteo) - Gemini CLI extension + MCP server that lets Gemini CLI, Claude Code, Codex and Cursor sessions on one machine search each other's history and message each other live (send/wait/reply, channels, file claims). Local SQLite, no daemon.

### Commands & Extensions

*   [figma-maxxing (⭐13)](https://github.com/thiagoxikota/figma-maxxing) - Gemini CLI extension with 8 skills for agents editing real Figma files: Plugin API gotchas, checks before and after every write, comments to verified fixes, and a handoff gate. Built on figma-console-mcp; 3 of the checks also ran once on Figma's official MCP server. MIT. Install via `gemini extensions install https://github.com/thiagoxikota/figma-maxxing`.

### Development Tools & Utilities

*   [fakegreen (⭐7)](https://github.com/fitzyracing1/fakegreen) - Deterministic diff checker with an `AfterAgent` hook (`npx fakegreen install gemini`) that denies the turn when the agent skipped or deleted tests, weakened assertions, added suppressions, special-cased the test environment or forced CI green with `|| true`, and feeds the findings back so Gemini fixes them. No LLM or API key. MIT.

### MCP Servers

*   [MAQAMI Travel (⭐2)](https://github.com/negm17111995/mcp-server) - Hotel and flight search and booking from Gemini CLI: search hotels (3M+) and flights, read hotel details and reviews, then send the customer a secure checkout link on book.maqami.co for the offer they choose. Remote Streamable HTTP (`https://mcp.maqami.co/`), no sign-in or API key. Install: `gemini extensions install https://github.com/negm17111995/mcp-server`.

## [Oct 05, 2026](/content/2026/10/05/README.md)

### API Bridges & Proxies

*   [cliproxy-rs (⭐101)](https://github.com/vayungodara/cliproxy-rs) - Rust rewrite of CLIProxyAPI with a built-in dashboard. Serves the Gemini API on a local endpoint (`GOOGLE_GEMINI_BASE_URL`), so Gemini CLI can run on Gemini API keys or on signed-in Claude and ChatGPT accounts.

## [Oct 04, 2026](/content/2026/10/04/README.md)

### Commands & Extensions

*   [Supercov (⭐186)](https://github.com/supercorp-ai/supercov) - Coverage, security and code quality for coding agents. Gemini CLI extension that runs the project's existing tests, measures line, branch and MC/DC coverage, and hands Gemini the untested code to test next. Install with `gemini extensions install https://github.com/supercorp-ai/supercov`.

### Development Tools & Utilities

*   [Caprock (⭐68)](https://github.com/dspv/caprock) - Local dashboard that starts Gemini CLI sessions and follows them through the telemetry file Gemini writes, on the same screens as Claude Code, Codex and OpenCode: live activity, token cost per repository, searchable history.

### MCP Servers

*   [Connections (⭐1)](https://github.com/Lunarwerx/connections-gemini-extension) - Work a free Connections contact book, follow-ups, ticketed event pages, notes and email from Gemini CLI; no card needed for the account. Remote Streamable HTTP MCP server with OAuth sign-in at `https://studio.connections.icu/v1/mcp`. Install: `gemini extensions install https://github.com/Lunarwerx/connections-gemini-extension`.

## [Oct 03, 2026](/content/2026/10/03/README.md)

### Commands & Extensions

*   [Better Design (⭐1)](https://github.com/better-designs/better-design-plugin) - Gemini CLI extension that connects the Better Design MCP server: design systems, UI and UX principles, icons and UI review for the interfaces the agent builds. Install with `gemini extensions install https://github.com/better-designs/better-design-plugin`; sign in with a free account on first connect.
*   [dejavu (⭐16)](https://github.com/WhiteBite/dejavu-gates) - Cross-session error gates: recurring tool-call failures become enforced remind-first, block-on-repeat gates via BeforeTool/AfterTool hooks. One store shared with Claude Code, Codex, OpenCode, Cursor and more. Install: `gemini extensions install https://github.com/WhiteBite/dejavu-gates`. MIT.
*   [PlaceCall (⭐124)](https://github.com/voygr-tech/placecall) - Gemini CLI extension (skill + remote MCP server) that places real outbound phone calls to US businesses for bookings, inquiries and quotes, and returns the outcome and transcript. Paid API. Install: `gemini extensions install https://github.com/voygr-tech/placecall`.
*   [8B AI Website Builder (⭐3)](https://github.com/8bsite/8b-agent-plugin) - Gemini CLI extension that builds an animated one-page website: the agent picks an 8B generated design, writes the copy and returns a preview link, plain-word edits and one HTML file. Remote MCP `https://mcp.8b.com/mcp`, no account or API key. Install: `gemini extensions install https://github.com/8bsite/8b-agent-plugin`.

### Development Tools & Utilities

*   [Tokenmeter (⭐3)](https://github.com/mugeshk97/tokenmeter) - Desktop widget that shows Gemini CLI tokens today and over the last 7 days, alongside Claude Code, Codex and Copilot limits. Linux, Windows and macOS.
*   [Dazzler (⭐3)](https://github.com/jongos/Dazzler) - Agent Skill for frontend and document design (typography, palettes, 30 templates, offline design checks) with setup instructions for Gemini CLI.

### Education & Study Tools

*   [Exam Cram Coach (⭐698)](https://github.com/ZeKaiNie/universal-examprep-skill) - Agent Skill for exam prep that runs in Gemini CLI and other agents (`npx skills add ZeKaiNie/universal-examprep-skill`). Teaches from a student's own lecture slides, notes and past papers with file and page citations, crops figures from the PDFs, quizzes only from their homework and past papers, and keeps progress across sessions. English and Chinese.

### MCP Servers

*   [Hyperconsciousness (⭐10)](https://github.com/louis030195/hyperconsciousness) - Developer-alpha encrypted, append-only knowledge store with a Rust CLI and stdio MCP server. Gives agents scoped, expiring access to notes and supports device sync. MIT licensed.
*   [Bestax (⭐15)](https://github.com/allxsmith/bestax/tree/main/bestax-mcp) - MCP server that gives coding agents the props, examples, CSS variables and Agent Skills for the Bestax React component library (Bulma v1). Runs offline.
*   [Court Rules (⭐6)](https://github.com/foklepoint/court-rules-mcp) - U.S. federal court rules, local rules, judge standing orders and court holidays with filing deadline checks, over a hosted MCP server. Install: `gemini extensions install https://github.com/foklepoint/court-rules-mcp`.

## [Sep 27, 2026](/content/2026/09/27/README.md)

### Commands & Extensions

*   [Hermeneutic (⭐9)](https://github.com/hermes-labs-ai/hermeneutic) - Gemini CLI extension that reviews final-response wording for completion and certainty claims, then requests at most one evidence-focused revision through an `AfterAgent` hook. Runs the deterministic check locally.
*   [since-cutoff (⭐9)](https://github.com/MohammadHijjawi97/since-cutoff) - Gemini CLI extension (MCP server + skill) that tells the agent what changed in your Python dependencies since the model's training cutoff: a static diff of each library's public API between the release at the cutoff and the version your lockfile pins, with no model calls or API key. Install via `gemini extensions install https://github.com/MohammadHijjawi97/since-cutoff`.

### Prompts

*   [OrcaPromptVault (⭐995)](https://github.com/Continuum-AI-Corp/OrcaPromptVault) - Dated archive of the system prompts and tool schemas shipped AI agents send, including the one Gemini CLI itself puts on the wire.

### MCP Servers

*   [Oh My Android (⭐174)](https://github.com/ateymoori/oh-my-android) - MCP server that lets Gemini CLI see and drive the Android Emulator on macOS: screenshots, UI tree in dp, tap/type, dark mode, RTL, font scale, logcat. Free, MIT, native macOS app (macOS 26+, Apple silicon) with a built-in stdio server. Install: `gemini mcp add --scope user oh-my-android ohmyandroid-mcp`.

## [Sep 26, 2026](/content/2026/09/26/README.md)

### Commands & Extensions

*   [Clera (⭐10)](https://github.com/getclera/mcp) - Gemini CLI extension for hiring: search 210,000+ vetted startup candidates, review Clera's picks for your open roles and request intros through Clera's hosted OAuth MCP server.

## [Sep 24, 2026](/content/2026/09/24/README.md)

### Agent Orchestration & CLI Tools

*   [loopguard (⭐3)](https://github.com/ruslanlap/loopguard) - Watchdog that tails Gemini CLI session transcripts and alerts when the agent loops, oscillates, or stalls — Telegram notifications, zero dependencies.

### Development Tools & Utilities

*   [anotifier (⭐38)](https://github.com/DevinoSolutions/anotifier-for-claude-codex-cursor) - Desktop toasts, ntfy phone push and webhooks when Gemini CLI finishes a task or needs input, wired through its hooks by a one-command setup. Zero-dependency Node CLI whose single config also covers Claude Code, Codex CLI and Cursor.

### MCP Servers

*   [Vestige (⭐666)](https://github.com/samvallad33/vestige) - Memory system for coding agents: backfill ranks earlier records as candidate causes of a fresh failure even when they share no vocabulary with it, the composed graph records which memories were used together and surfaces never-tried combinations, retrieval decays on an FSRS-6 schedule, and receipts fail closed after compaction. Single Rust binary, local only. Install: `gemini extensions install https://github.com/samvallad33/vestige-gemini`.

## [Sep 23, 2026](/content/2026/09/23/README.md)

### Development Tools & Utilities

*   [Archcore (⭐82)](https://github.com/archcore-ai/archcore) - Git-native context engineering CLI and MCP server for AI coding agents; `archcore init --agent gemini-cli` wires Gemini CLI hooks and MCP.

## [Sep 20, 2026](/content/2026/09/20/README.md)

### Interfaces

*   [Agent Workbench (⭐14)](https://github.com/cvelasquez/agent-workbench) - Local web UI for Antigravity CLI (`agy`), the official successor to Gemini CLI: tabs, browsable history, conversations as cards, and its status and context meter through the status line. Runs Claude Code, Codex and OpenCode side by side and hands a conversation over from one CLI to another. It doesn't drive Gemini CLI itself; the repository includes a one-off importer for old Gemini CLI chats.

### Commands & Extensions

*   [isitdone (⭐1)](https://github.com/raimondasl/isitdone-gemini) - Gemini CLI extension that refuses to let the agent end its turn claiming "done" until the repository's real test, typecheck and lint commands pass. An `AfterAgent` hook runs them on the exact working tree and feeds the failing output back; an `AfterTool` hook warns when an edit weakened a test. No LLM calls, no network. Install via `gemini extensions install https://github.com/raimondasl/isitdone-gemini`.
*   [SuperSearch (⭐3)](https://github.com/hermes-labs-ai/supersearch) - Local Python CLI/library that fans out bounded searches across web, code, community, and research sources and returns source-explicit JSON receipts.

### Development Tools & Utilities

*   [Hermes Jailbench (⭐16)](https://github.com/hermes-labs-ai/hermes-jailbench) - Repeatable jailbreak test harness for Anthropic/OpenAI-compatible endpoints. It emits deterministic refusal/partial/compliance classifications and includes a no-key dry-run and Gemini CLI extension.

### MCP Servers

*   [Minds (⭐4)](https://github.com/minds-ai-co/minds-mcp) - Synthetic market research: create AI audiences, interview them and run studies such as MaxDiff, conjoint and NPS. Remote MCP server with OAuth; installable as a Gemini CLI extension.

## [Sep 15, 2026](/content/2026/09/15/README.md)

### Commands & Extensions

*   [ru-text (⭐330)](https://github.com/talkstream/ru-text) - Russian text quality — \~1,040 rules for typography, info-style, editorial, UX writing, business correspondence.
*   [kgai (⭐1)](https://github.com/kgaidev/kgai-gemini) - Shared decision memory for AI dev teams: your agent records why the code changed (and the dead ends it ruled out), recalls it before the next edit, and syncs it across the team without merge conflicts. Local-first, immutable, engine installs itself on first run.

### API Bridges & Proxies

*   [Bifrost (⭐11k)](https://github.com/maximhq/bifrost) - Self-hosted gateway for Gemini CLI that unifies cloud and local model providers with routing, fallbacks, load balancing, and MCP support.

### MCP Servers

*   [squirrelscan (⭐354)](https://github.com/squirrelscan/squirrelscan) - Website audit MCP server for coding agents: run audits, read reports, and fix findings from Gemini CLI or any MCP client. 260+ rules across SEO, performance, security, accessibility, and agent experience, with fixes mapped to source. MIT CLI with a local stdio server (`squirrel mcp`) or hosted Remote MCP with OAuth: `gemini mcp add --transport http squirrelscan https://mcp.squirrelscan.com/mcp`.

## [Sep 14, 2026](/content/2026/09/14/README.md)

### MCP Servers

*   [Glasser (⭐4)](https://github.com/glasser-ai/plugins) - One key to 1,000+ paid third-party data APIs, pay per call: person and company enrichment, SEO and SERP, web scraping, places, news, scholar and social data. The agent searches the catalog, inspects the exact price, runs the endpoint and reports the charge; failed calls and empty results cost $0.00. Remote Streamable HTTP with OAuth sign-in. Works with Gemini CLI: `gemini mcp add --transport http glasser "https://api.glasser.ai/mcp?utm_source=awesome-gemini-cli&utm_medium=mcp"`.

## [Sep 13, 2026](/content/2026/09/13/README.md)

### Commands & Extensions

*   [LintLang (⭐157)](https://github.com/hermes-labs-ai/lintlang) - Static linter and Gemini CLI extension for agent instructions, tool descriptions, and prompt configuration.
*   [Cohesivity (⭐1)](https://github.com/cohesivity-org/cohesivity-plugin/tree/main/packages/gemini) - cohesivity.ai offers free agent native backend services. Anonymous account (no-signup) to get started through MCP or API. Hosting, postgres, email, storage, containers, LLMs, voice and third-party APIs. Includes free tiers and 5 USD/mo in AI and Search credits. Top-ups through x402.

### MCP Servers

*   [dsh-skills-anywhere (⭐9)](https://github.com/noteflowai/dsh-skills-anywhere) - MCP server that exposes every Agent Skill installed for Gemini CLI, Claude Code, Codex, Cursor and 60+ other agents, plus Claude Code plugin marketplaces and any GitHub skills repo, as `find_skills`/`open_skill` tools and `skill://` resources, read in place with zero copies or symlinks.

## [Sep 11, 2026](/content/2026/09/11/README.md)

### Commands & Extensions

*   [iOS Agent Skill (⭐45)](https://github.com/Nagarjuna2997/ios-agent-skill) - Gemini CLI extension with Swift development guidance, read-only code review tools, and local Apple source/reference retrieval.

## [Sep 09, 2026](/content/2026/09/09/README.md)

### MCP Servers

*   [Mnemoverse Memory (⭐2)](https://github.com/mnemoverse/gemini-extension) - Hosted memory shared across MCP clients: write a memory in Gemini CLI, recall it in Claude Code, Cursor, VS Code, or any other MCP client. Remote Streamable HTTP with OAuth sign-in, no API key to paste. Install: `gemini extensions install https://github.com/mnemoverse/gemini-extension`.

## [Sep 04, 2026](/content/2026/09/04/README.md)

### Agent Orchestration & CLI Tools

*   [YYLO (⭐69)](https://github.com/yylo-dev/yylo) - Kanban-driven CLI orchestrator that runs Gemini CLI alongside Claude Code and Codex in parallel across isolated git worktrees, with a merge queue that reviews and merges verified task work. Git-native task state, per-agent worktree isolation, installable via npm. MIT.

## [Sep 03, 2026](/content/2026/09/03/README.md)

### Development Tools & Utilities

*   [ClawMetry (⭐443)](https://github.com/vivekchand/clawmetry) - Self-hosted, local-first observability and kill switch for coding agents, reading Gemini CLI sessions alongside Claude Code, Codex, Cursor, OpenClaw, Aider, Goose, and others. Reads the session logs the runtimes already write on disk, so there is no SDK and nothing in the request path. Shows sessions, transcripts, tool calls, tokens, and cache-aware cost per session and model; an opt-in emergency stop per session and pre-tool approvals for risky actions. Python, MIT, open-core: OpenClaw and NemoClaw are free, Gemini CLI and the other runtimes need ClawMetry Cloud or a self-hosted Pro license. [Website](https://clawmetry.com)

## [Sep 02, 2026](/content/2026/09/02/README.md)

### Development Tools & Utilities

*   [Devie AI Quota Tracker (⭐19)](https://github.com/mathdevie/devie-ai-quota-tracker) - Dashboard and macOS menu bar for tracking AI subscription quotas in one place (Claude Code, Codex, Gemini CLI, GitHub Copilot, and Cursor). Supports multi-accounts, notifications, and session-timer start optimization.

## [Aug 30, 2026](/content/2026/08/30/README.md)

### API Bridges & Proxies

*   [CLIProxyAPI (⭐61k)](https://github.com/router-for-me/CLIProxyAPI) - Wrap Gemini CLI as an OpenAI/Gemini/Claude compatible API service, allowing you to enjoy the free Gemini 2.5 Pro model through API.

## [Aug 26, 2026](/content/2026/08/26/README.md)

### Commands & Extensions

*   [Punchcard (⭐4)](https://github.com/Maksim-Burtsev/punchcard) - Architecture-level code review grounded in thirty engineering books distilled into 78 principles. Three independent passes over a working tree, branch or PR, merged into one verdict; every blocker demonstrated by running the code. Install with `npx skills add Maksim-Burtsev/punchcard -a gemini-cli`.

## [Aug 24, 2026](/content/2026/08/24/README.md)

### Commands & Extensions

*   [ArmorGemini (⭐4)](https://github.com/armoriq/armorGemini) - Intent-based security enforcement for the Gemini CLI. Every tool call is checked against your ArmorIQ policy via `BeforeTool` / `AfterTool` hooks before it runs. Blocks intent drift, unauthorized tool use, and PII/PCI leaks. Install: `curl -fsSL https://armoriq.ai/install_armorgemini.sh | bash`.

### MCP Servers

*   [deja-vu (⭐2k)](https://github.com/vshulcz/deja-vu) - Local memory over the session files Gemini CLI and 19 other agents already write to disk, so a new session can search what you did before — including the months before you installed it. MCP tools plus auto-recall on every prompt; one Go binary, no network calls, MIT. Install: `deja install gemini-auto`.

## [Aug 17, 2026](/content/2026/08/17/README.md)

### MCP Servers

*   [Agent QA (⭐842)](https://github.com/vostride/agent-qa) - Source-available (FSL-1.1-ALv2) QA agent for natural-language web and mobile tests. Run `agent-qa mcp` for authoring, execution, artifacts, and failure triage; dashboard-backed tools need a running dashboard and `dashboardUrl`. Model and infrastructure costs are separate.

## [Aug 16, 2026](/content/2026/08/16/README.md)

### Agent Orchestration & CLI Tools

*   [SandBase CLI (⭐184)](https://github.com/sandbaseai/cli) - Open-source CLI and MCP bridge that configures Gemini CLI and other AI coding agents to access 2,000+ AI models and APIs through one account.

### MCP Servers

*   [LWC (⭐75)](https://github.com/JanYork/llm-wiki-cli) - Local-first, source-grounded project memory for Gemini CLI and other coding agents. Provides bounded recall, citations, atomic changesets, an installable Agent Skill, and a read-only stdio MCP server (`lwc serve --mcp`). Apache-2.0.

## [Aug 14, 2026](/content/2026/08/14/README.md)

### Development Tools & Utilities

*   [Hexis (⭐141)](https://github.com/Bevel-Software/Hexis) - Git-backed platform for skills, tools, and context for AI agents, available to Gemini CLI through a remote OAuth MCP server.

## [Aug 11, 2026](/content/2026/08/11/README.md)

### MCP Servers

*   [RunAPI MCP (⭐58)](https://github.com/runapi-ai/mcp) - Remote MCP server for browsing model catalogs, checking pricing, and creating image, video, music, audio, and other model API tasks through RunAPI. Works with Gemini CLI: `gemini mcp add --transport http runapi https://mcp.runapi.ai/mcp`.

## [Aug 09, 2026](/content/2026/08/09/README.md)

### Agent Orchestration & CLI Tools

*   [intentic (⭐119)](https://github.com/intentic/intentic) - Self-hosted workspace that runs Gemini CLI over ACP (`gemini --experimental-acp`) alongside Claude Code, Codex, and OpenCode. Each agent gets its own Docker container and git worktree on hardware you own; terminals survive disconnects, any browser or phone reopens the same fleet, and changes land through per-file, per-hunk diff review. Scheduled and webhook-triggered runs. MIT.

## [Jul 31, 2026](/content/2026/07/31/README.md)

### MCP Servers

*   [GoodMemory (⭐21)](https://github.com/hjqcan/GoodMemory) - Local-first durable memory for Gemini CLI through standalone MCP, with scoped recall, provenance and trace inspection, and explicit forgetting. Read-only by default with opt-in governed writes; install with `npm install -g goodmemory@0.7.5` and follow the [Gemini CLI setup guide (⭐21)](https://github.com/hjqcan/GoodMemory/blob/main/docs/GoodMemory-Gemini-CLI-Setup-Guide.md).

## [Jul 29, 2026](/content/2026/07/29/README.md)

### MCP Servers

*   [emem (⭐91)](https://github.com/Vortx-AI/emem) - Shared, signed and content-addressed memory of the physical world that AI agents can read, cite, transfer and independently verify. 127 tools. Remote Streamable HTTP. OAuth sign-in on first use. Install: `gemini extensions install https://emem.dev/gemini-extension.json`.

## [Jul 25, 2026](/content/2026/07/25/README.md)

### Commands & Extensions

*   [wiki (⭐111)](https://github.com/plasma-ai/wiki) - Indexed Markdown knowledge bases with a CLI and installable Agent Skill. `wiki install` writes the skill to `~/.agents/skills`, which Gemini CLI discovers.

## [Jul 22, 2026](/content/2026/07/22/README.md)

### Agent Orchestration & CLI Tools

*   [Agentlas OS (⭐1.4k)](https://github.com/agentlas-ai/Agentlas-OS) - Local-first Agent Operation Environment (AOE) that installs into Gemini CLI and other supported hosts to build, route, and run specialist agent teams with portable packages, permissions, and verification gates.

## [Jul 19, 2026](/content/2026/07/19/README.md)

### MCP Servers

*   [Find MCP (⭐6)](https://github.com/agentage/find-mcp) - Search 17,000+ MCP servers synced from the official MCP registry (registry.modelcontextprotocol.io). Remote Streamable HTTP (`https://catalog.agentage.io/mcp`, no auth for search) or stdio (`npx -y @agentage/find-mcp`). Works with Gemini CLI: `gemini mcp add --transport http find-mcp https://catalog.agentage.io/mcp`.

## [Jul 17, 2026](/content/2026/07/17/README.md)

### Commands & Extensions

*   [16-eyes (⭐4)](https://github.com/kigiela/16-eyes) - AI-driven security audits via custom Gemini CLI commands and subagents (also supports Claude Code, Cursor, GitHub Copilot) — profiles the repo, verifies every finding, adversarially disproves high-impact ones before they reach the report. Install via `npx 16-eyes install --target gemini`.

## [Jul 16, 2026](/content/2026/07/16/README.md)

### Documentation & Examples

*   [Antigravity CLI Tips (⭐16)](https://github.com/ykdojo/antigravity-cli-tips) - Practical tips for Antigravity CLI (`agy`), the official successor to Gemini CLI.

## [Jul 11, 2026](/content/2026/07/11/README.md)

### Agent Orchestration & CLI Tools

*   [DevIntern (⭐6)](https://github.com/getdevintern/devintern) - Tool that picks up tickets from Jira, Linear, Trello, Asana, Azure DevOps, GitHub Issues, or markdown files and turns them into self-reviewed pull requests by driving Gemini CLI non-interactively (also supports Claude Code, Codex, and others). A feasibility gate flags vague tickets back to the tracker with questions; optional unattended mode schedules ticket pickup and turns PR review comments into commits. Runs on your machines with your own Google keys. FSL-1.1, free for interactive use.

## [Jul 09, 2026](/content/2026/07/09/README.md)

### Agent Orchestration & CLI Tools

*   [AgentBox (⭐617)](https://github.com/madarco/agentbox) - Run multiple coding agents (Gemini CLI, Claude Code, Codex, OpenCode) in parallel, each teleported into its own sandboxed VM — local Docker, self-hosted, or cloud (Hetzner, Daytona, Vercel, E2B, DigitalOcean). Sub-1s checkpoint startup; git credentials stay on the host. MIT.

## [Jul 01, 2026](/content/2026/07/01/README.md)

### Commands & Extensions

*   [xberg-io plugins (⭐25)](https://github.com/xberg-io/plugins) - A suite of Gemini CLI extensions from Kreuzberg, Inc.: document extraction (xberg — 97+ formats with OCR), web crawling (crawlberg), HTML→Markdown, a universal LLM client for 143 providers (liter-llm), and code intelligence for 300+ languages (tree-sitter-language-pack). Install via `gemini extensions install`.

### MCP Servers

*   [Unity-MCP (⭐4.9k)](https://github.com/IvanMurzak/Unity-MCP) - Open-source MCP server connecting AI agents (including Gemini CLI) to the Unity Editor and runtime, with 100+ built-in tools.
*   [Godot-MCP (⭐470)](https://github.com/IvanMurzak/Godot-MCP) - Open-source MCP server connecting AI agents to the Godot Editor and runtime (Godot 4.x, C#).
*   [Unreal-MCP (⭐75)](https://github.com/IvanMurzak/Unreal-MCP) - Open-source MCP server connecting AI agents to Unreal Engine 5.7, editor and runtime (C++ plugin + .NET sidecar).
*   [GameDev-MCP-Server (⭐28)](https://github.com/IvanMurzak/GameDev-MCP-Server) - Open-source, engine-agnostic MCP server shared by Unity-MCP, Godot-MCP, and Unreal-MCP.

## [Jun 22, 2026](/content/2026/06/22/README.md)

### MCP Servers

*   [Lusha (⭐4)](https://github.com/lusha-oss/lusha-mcp-plugin) - B2B prospecting and data enrichment: find and enrich contacts and companies with verified emails, direct dials, mobile numbers, and real-time buying signals. Remote MCP server bundled with 4 prospecting skills and OAuth sign-in. Works with Gemini CLI (`gemini extensions install`) and Antigravity (`agy plugin install`).

## [Jun 21, 2026](/content/2026/06/21/README.md)

### Development Tools & Utilities

*   [Tintpad (⭐20)](https://github.com/sorkila/tintpad) - macOS menu bar launcher for the agentic-coding loop. One hotkey opens your terminal at the right repo with Gemini CLI (or Claude Code, Codex) already running. Frecency repo search, Safe/Default/YOLO run modes, git worktrees, headless background dispatch. Native Swift, local-only, free, open source.
*   [EGC (⭐79)](https://github.com/Fmarzochi/EGC) - Persistent cross-session memory for Gemini CLI and 12 other AI coding tools. SQLite-backed state survives context resets, install with `npm install -g @egchq/egc`.

## [Jun 17, 2026](/content/2026/06/17/README.md)

### Agent Orchestration & CLI Tools

*   [postmortemthis (⭐2)](https://github.com/Softeria/postmortemthis) - Runs Gemini CLI alongside your other coding agents (Claude Code, Codex, Qwen, Vibe) in parallel and read-only over your diff, then synthesizes their reviews into one ship / no-ship verdict. A cross-model review panel.

## [Jun 14, 2026](/content/2026/06/14/README.md)

### Development Tools & Utilities

*   [DOS (⭐22)](https://github.com/anthony-chaudhary/dos-kernel) - Deterministic trust kernel for coding agents: hooks that verify "done" claims against git evidence and refuse file collisions between concurrent agents. Wires into Gemini CLI with `dos init --hooks gemini`; also ships an MCP server. Python, MIT.
*   [skillet (⭐10)](https://github.com/Brattlof/skillet) - Zero-dependency Go CLI / package manager that installs Agent Skills and MCP servers into Gemini CLI (and other tools), plus Claude Code slash commands and hooks.

## [Jun 13, 2026](/content/2026/06/13/README.md)

### Development Tools & Utilities

*   [Lockpaw (⭐201)](https://github.com/sorkila/lockpaw) - macOS menu bar screen guard for unattended Gemini CLI runs. One hotkey covers the screen and blocks input while the agent keeps running (no sleep), and the locked screen glows plus fires a notification when Gemini CLI needs input or finishes, via a `lockpaw ping` hook. Touch ID unlock. Also works with Claude Code and Codex. Native Swift, free, open source.

## [May 28, 2026](/content/2026/05/28/README.md)

### Agent Orchestration & CLI Tools

*   [Ivy Tendril (⭐209)](https://github.com/Ivy-Interactive/Ivy-Tendril) - Open-source desktop app that orchestrates Gemini CLI alongside Claude Code, Codex, and Copilot through a plan-based lifecycle with verification gates, self-improving memory, and git worktree isolation. Local-first, agent-agnostic, FSL licensed.

## [May 25, 2026](/content/2026/05/25/README.md)

### Commands & Extensions

*   [gemini-discord (⭐5)](https://github.com/Yamato-main/gemini-discord) - Turn your local Gemini CLI agent into an always-on Discord presence that also doubles as your personal server admin.

## [May 03, 2026](/content/2026/05/03/README.md)

### Development Tools & Utilities

*   [agenttrace (⭐162)](https://github.com/luoyuctl/agenttrace) - Local-first TUI for Gemini CLI and AI coding agent session observability. Parses local logs for cost, tokens, tool failures, latency, anomalies, health gates, and diffs across Gemini CLI, Claude Code, Codex CLI, Aider, Cursor exports, OpenCode, and more.

## [May 02, 2026](/content/2026/05/02/README.md)

### Development Tools & Utilities

*   [unslop (⭐217)](https://github.com/MohamedAbdallah-14/unslop) - CLI and MCP server that removes AI writing patterns from text: tricolons, em-dash overuse, hedging stacks, sycophancy openers, and overused vocabulary. Works with any MCP client including Gemini CLI. Five intensity levels and a lint-only audit mode. Useful for cleaning commit messages, PR descriptions, and documentation.

### MCP Servers

*   [KubeStellar Console kc-agent (⭐160)](https://github.com/kubestellar/console) - Multi-cluster Kubernetes MCP server bridging Gemini CLI to kubeconfig and Kubernetes APIs. Manage clusters, policies, and 20+ CNCF project integrations across edge and cloud. Install via `brew tap kubestellar/tap && brew install kc-agent`.

## [Apr 26, 2026](/content/2026/04/26/README.md)

### Development Tools & Utilities

*   [Agent Sessions (⭐978)](https://github.com/jazzyalex/agent-sessions) - Local-first macOS app to search, browse, and resume Gemini CLI sessions alongside Codex CLI, Claude Code, OpenCode, and other agents, with live iTerm2 monitoring via Agent Cockpit.

## [Apr 16, 2026](/content/2026/04/16/README.md)

### Commands & Extensions

*   [OpenAccountants (⭐577)](https://github.com/openaccountants/openaccountants) - 371 tax classification skills across 134 countries. Classify bank statement transactions into VAT/GST, income tax, and social contribution categories with conservative defaults.

## [Apr 06, 2026](/content/2026/04/06/README.md)

### Agent Orchestration & CLI Tools

*   [clideck (⭐162)](https://github.com/rustykuntz/clideck) - WhatsApp-like dashboard for managing multiple AI coding agents (including Gemini CLI) in one browser window. Live status, session resume, autopilot that routes work between agents while afk, mobile remote to check in from a phone.

## [Apr 02, 2026](/content/2026/04/02/README.md)

### Agent Orchestration & CLI Tools

*   [Parallel Code (⭐1.1k)](https://github.com/johannesjo/parallel-code) - Desktop app for orchestrating multiple AI coding agents (Claude Code, Codex CLI, Gemini CLI) simultaneously in isolated git worktrees.

### Commands & Extensions

*   [brooks-lint (⭐1.6k)](https://github.com/hyhmrright/brooks-lint) - AI code reviews grounded in six classic engineering books. Diagnoses decay risks with structured findings (Symptom → Source → Consequence → Remedy).

## [Mar 20, 2026](/content/2026/03/20/README.md)

### Development Tools & Utilities

*   [Signum (⭐18)](https://github.com/heurema/signum) - Evidence-driven development pipeline that uses Gemini CLI as one of three independent reviewers in a multi-model code audit panel (alongside Claude and Codex).

## [Mar 16, 2026](/content/2026/03/16/README.md)

### Agent Orchestration & CLI Tools

*   [Untether (⭐83)](https://github.com/littlebearapps/untether) - Telegram bridge for Gemini CLI (and 5 other agents). Send tasks by voice, stream progress, configure approval mode (read-only/edit files/full access) via inline buttons. Self-hosted, MIT licensed.

## [Mar 11, 2026](/content/2026/03/11/README.md)

### Agent Orchestration & CLI Tools

*   [wolfpack (⭐53)](https://github.com/almogdepaz/wolfpack) - Mobile & desktop command center for controlling AI coding agents (Claude, Codex, Gemini) across machines from your phone. Secured by Tailscale. Self-hosted.

### MCP Servers

*   [Xquik MCP (⭐243)](https://github.com/Xquik-dev/x-twitter-scraper) - X/Twitter data MCP server with 76 REST API endpoints, 20 extraction tools, account monitoring, and giveaway draws. Works with any MCP client including Gemini CLI.

## [Feb 23, 2026](/content/2026/02/23/README.md)

### Agent Orchestration & CLI Tools

*   [hcom (⭐756)](https://github.com/aannoo/hcom) - Let AI agents message, watch, and spawn each other across terminals. First-class Gemini CLI support with hooks integration and PTY wrapper. Also works with Claude Code, Codex, and OpenCode.

## [Jan 17, 2026](/content/2026/01/17/README.md)

### Agent Orchestration & CLI Tools

*   [squads-cli (⭐56)](https://github.com/agents-squads/squads-cli) - Open source CLI for AI agent coordination that organizes agents into domain-aligned squads with persistent memory, goal tracking, and Git-native state.  Works with Gemini CLI.

## [Nov 06, 2025](/content/2025/11/06/README.md)

### Official

*   [Run Gemini CLI (⭐2.2k)](https://github.com/google-github-actions/run-gemini-cli) - Official GitHub Action that seamlessly integrates Gemini into your CI/CD pipeline, enabling automated code reviews, testing, and documentation generation.

### Interfaces

*   [Gemini CLI Desktop (⭐528)](https://github.com/Piebald-AI/gemini-CLI-desktop) - Beautiful desktop and web UI that makes Gemini CLI accessible to non-terminal/mobile users while preserving all its powerful features.

### Development Tools & Utilities

*   [Docker Gemini CLI (⭐19)](https://github.com/tgagor/docker-gemini-cli) - Gemini CLI wrapped as a Docker image, so you don't need to trash your OS with Node and its dependencies.

## [Oct 26, 2025](/content/2025/10/26/README.md)

### Forks

*   [LLxprt Code (⭐704)](https://github.com/vybestack/llxprt-code) - An open-source multi-provider (including local) fork of Gemini CLI. Use whatever LLM you want to code in your terminal.

## [Oct 11, 2025](/content/2025/10/11/README.md)

### Development Tools & Utilities

*   [Rulesync (⭐1.8k)](https://github.com/dyoshikawa/rulesync) - The Node.js CLI tool that automatically generates configs (rules, ignore files, MCP servers, commands, and subagents) for various AI coding agents. Rulesync can convert configs between Gemini CLI and other AI agents in both directions.

## [Oct 09, 2025](/content/2025/10/09/README.md)

### Interfaces

*   [AionUi (⭐35k)](https://github.com/iOfficeAI/AionUi) - Free, local, open-source GUI app for Gemini CLI — Better Chat UI, File Management, AI image editing, multi-agent support, multi-LLMs & apikey polling, code diff view & more.

## [Sep 04, 2025](/content/2025/09/04/README.md)

### Official

*   [Gemini CLI (⭐110k)](https://github.com/google-gemini/gemini-cli) - The official open-source AI agent that brings the power of Gemini directly into your terminal. Features context-aware coding assistance, file manipulation, and command execution capabilities.
*   [Gemini CLI cookbook (⭐18k)](https://github.com/google-gemini/cookbook) - Official collection of examples and guides demonstrating best practices for using the Gemini API. Essential resource for developers getting started.

### Development Tools & Utilities

*   [Terminal Jarvis (⭐138)](https://github.com/BA-CalderonMorales/terminal-jarvis) - Ultimate command center unifying multiple AI coding assistants in one elegant interface. Switch between tools seamlessly and manage sessions efficiently.
*   [Splitrail (⭐239)](https://github.com/Piebald-AI/splitrail) - Comprehensive usage analytics platform that tracks and optimizes your Gemini CLI workflows, helping teams understand and improve their AI-assisted development patterns.
*   [ccmanager (⭐1.3k)](https://github.com/kbwo/ccmanager) - Essential session management tool that saves, restores, and organizes multiple Gemini CLI sessions, perfect for juggling multiple projects or experiments.

## [Aug 15, 2025](/content/2025/08/15/README.md)

### Forks

*   [Qwen Code (⭐32k)](https://github.com/QwenLM/qwen-code/) - Fork by the team behind Qwen LLM. Uses Qwen instead of Gemini.

### Development Tools & Utilities

*   [Gemini CLI Logs Prettifier (⭐17)](https://github.com/Manamama/Puzzles_for_AIs/tree/main/code/Gemini%20CLI%20logs%20prettifier) - Renders the logs human readable (prettifies them) and browsable as interlinked HTML, with thoughtful explanations and clickable links.