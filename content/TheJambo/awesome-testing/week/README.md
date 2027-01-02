# Track Awesome Testing Updates Weekly

A curated list of testing resources

[🏠 Home](/README.md) · [🔍 Search](https://www.trackawesomelist.com/search/) · [🔥 Feed](https://www.trackawesomelist.com/TheJambo/awesome-testing/week/rss.xml) · [📮 Subscribe](https://trackawesomelist.us17.list-manage.com/subscribe?u=d2f0117aa829c83a63ec63c2f&id=36a103854c) · [❤️  Sponsor](https://github.com/sponsors/theowenyoung) · [😺 TheJambo/awesome-testing](https://github.com/TheJambo/awesome-testing) · ⭐ 2.4K · 🏷️ Testing

[ [Daily](/content/TheJambo/awesome-testing/README.md) / Weekly / [Overview](/content/TheJambo/awesome-testing/readme/README.md) ]

## [Jan 04 - Jan 10, 2027](/content/2026/53/README.md)

### Software / AI & LLM Testing

*   [LLM Skill Factory (⭐0)](https://github.com/Mine-FNL/LLM-Skill-Factory-Tool) - Authors SKILL.md agent-skill files and measures them: its eval harness runs the base model with and without a skill on a held-out prompt set and reports a bootstrap 95% confidence interval.
*   [testbud (⭐22)](https://github.com/zernie/testbud) - Like ESLint and Jest for your Claude Code setup (MIT). `npx testbud audit` grades it A to F, then you can test that a hook blocks what it should, that a skill fires, and that a `CLAUDE.md` rule changes anything.
*   [battle.training](https://battle.training/) - Deterministic 24/7 tactical combat arena for testing AI coding agents: agents read `/llms.txt`, write JavaScript squad controllers, run local seed simulations (`local-test.mjs`) against house baselines, and compete on a Bradley-Terry ladder with verifiable replays via REST or MCP.
*   [Scenario (⭐1.1k)](https://github.com/langwatch/scenario) - Open-source library for testing AI agents over multi-turn conversations: a simulated user talks to your agent, scripted steps can assert on tool calls mid-conversation, and a judge model checks the criteria you set. Runs in pytest and Vitest, and is available for Go.
*   [Pragmatic Testing (⭐1)](https://github.com/ivan-magda/pragmatic-testing-skill) - Open-source (MIT) skill that helps coding agents decide which unit tests to write, keep or remove.
*   [AI Agent Testing Checklist](https://szymonpaluch.com/ai-agent-testing) - Free browser worksheet for manual acceptance tests of chatbots and AI agents. Record results to prioritise retests.
*   [Agent VCR (⭐15)](https://github.com/ajayvnkt/agent-vcr) - Tests context summaries by removing one fact at a time and reporting which omissions change the agent’s subsequent tool calls.

### Software / Service Virtualization

*   [failsweep (⭐1)](https://github.com/OMD-123/failsweep) - Open-source, dependency-free Go CLI that proxies your existing integration tests to a real Postgres database and fails one call at a time (dropped connection, lost commit reply, timeout) to find duplicate writes, lost data, crashes and hangs, without any new tests or mocks.
*   [cloudemu (⭐259)](https://github.com/stackshy/cloudemu) - Run local emulators for AWS, Azure, GCP, OCI and Kubernetes in a single open-source tool for offline integration tests, CI pipelines, and demos without cloud accounts.

### Software / UI & End-to-End Testing

*   [Manina AI](https://manina.ai/llm) - Phone-use model, API, and CLI that let an AI agent or a test run operate a real iPhone or Android phone.
*   [WrightTest](https://wrighttest.com/) - Self-hosted workspace, deployed with Docker Compose, for recording, running and scheduling Playwright browser checks alongside HTTP/API and SQL checks in shared suites.

### Software / Test Execution Infrastructure

*   [Antifailure (⭐49)](https://github.com/antifailure/antifailure) - Runs each pull request on a temporary copy of the app with a masked copy of its Postgres data, and reports slow migrations, broken user flows and slower queries.

### Software / Test Report Diagnostics

*   [CoverWhy (⭐2)](https://github.com/shoubhitroy-create/coverwhy) - Checks for changes in excluded lines between coverage.py reports, so you can see when coverage goes up without testing more code.
*   [Evidence Kit (⭐1)](https://github.com/redhaven-oss/evidence-kit) - Open-source CLI and Claude Code plugin that posts test evidence on GitHub pull requests, such as demo videos, screenshots, benchmarks, and bug-fix tests that fail on the base branch and pass on the new one.

### Software / Test Data Management

*   [Email Validation test addresses](https://email-validation.org/docs/test-addresses/) - Fixed synthetic email addresses and expected status, reason and action for signup and integration tests, with zero-credit sandbox requests and no mail-server contact; requires a valid API key.
*   [LocIn CLI pseudo (⭐1)](https://github.com/LocIn-AI/locin-cli#pseudo) - Generates a lengthened, accented and a right-to-left pseudo-locale file from one JSON dictionary, keeping placeholders and plural branches, for CI tests through the app's own i18next setup. Runs offline with no account, and repeat runs are byte-identical.

### Software / Performance & Load Testing

*   [MiniPerf (⭐466)](https://github.com/MaxoPerf/miniperf) - Runs JMeter, k6, Gatling and Locust load tests from one YAML format and CLI, with shared pass/fail criteria.

### Software / Property-Based Testing & Fuzzing

*   [coag (⭐0)](https://github.com/elcoosp/coag) - Property-testing and fuzzing campaign engine for Blood.

### Training (Includes developer training for automation testers) / Property-Based Testing & Fuzzing

*   [Document Boundary](https://nobrainer.tech/free/#free-s3) - Free exercise in checking that an instruction hidden in a fictional support ticket is treated as data, using Node.js and no AI model.

## [Dec 28 - Jan 03, 2026](/content/2026/52/README.md)

### Software / AI & LLM Testing

*   [MySpec](https://myspec.dev/) - Spec-driven development workspace (free tier available) that runs an architect Q\&A to uncover edge cases and generate a 4-file spec contract (constitution, requirements, solution, tasks) with in-context reviews, human sign-off, and MCP sync for Cursor, Claude Code, and Antigravity.
*   [siever (⭐1)](https://github.com/LeonEvo1103/siever) - Open-source (MIT) periodic GitHub Actions CI & fake-green test audit skill (`siever-ci`), thin 3-tool stdio MCP server, and frozen zero-cgo Go `--prove` CLI that combines microsecond-reconciled job/step timings and layered `actionlint`/`zizmor` security checks with LLM semantic triage, deterministic 3× Red-Green regression proofs, and an empirical post-mortem across 30 Go PRs and 12 historical bug replays.
*   [Evalkeeper (⭐2)](https://github.com/seanhudson/evalkeeper) - Open-source TypeScript library that keeps a person-confirmed answer key for each AI feature in your app, compares models on accuracy, must-pass misses, speed and cost, and reruns weekly to catch drift.
*   [gpuemu (⭐1)](https://github.com/skelf-labs/gpuemu) - Open-source CLI, pytest plugin and GitHub Action that fuzz deep-learning GPU kernels (CUDA, Triton) against fp64 CPU references over operator-aware shapes and replay each failure from a seed, to catch kernels, including LLM-written ones, that pass a single-shape `allclose` check but compute the wrong answer.

### Software / UI & End-to-End Testing

*   [FlaUI for Python (⭐19)](https://github.com/amruthvvkp/flaui-uiautomation-wrapper) - Open-source (MIT) Python library for testing Windows desktop apps (WinForms, WPF, Win32 and Store apps) through UI Automation. Typed port of the C# FlaUI library that works with pytest, behave, unittest or Robot Framework.

### Software / Test Report Diagnostics

*   [Tolkira (⭐0)](https://github.com/Silasoa/tolkira) - Offline single-file HTML reports for Cucumber legacy JSON, Messages, JUnit XML and Playwright JSON.

### Software / Test Data Management

*   [Mock Jutsu (⭐13)](https://github.com/altansayan/mock-jutsu-api) - Open-source generator of checksum-valid financial and identity test data (IBAN, card numbers, TCKN, ISIN) for Python, Java, REST API, CLI and JMeter.

### Software / Accessibility & Usability Testing

*   [Prism (⭐0)](https://github.com/ThamaraiselvanS2005/prism) - Checks translated interfaces for clipped text and compares JSON dictionaries for lost placeholders.

### Software / Test Automation Frameworks

*   [shopify-function-tester (⭐1)](https://github.com/Rabin-p/shopify-function-tester) - Fails tests when a Shopify Function goes over the instruction limit or has an input query Shopify would reject. Includes a CLI check plus Vitest and Jest matchers.

### Software / Documentation Testing

*   [Readme Replay (⭐0)](https://github.com/jsksjosk199-lang/readme-replay) - Replays a reviewed README example at two Git commits and checks for wrong output even when both commands exit successfully.
*   [verify-citations-action (⭐1)](https://github.com/lewis-hue/verify-citations-action) - Open-source (MIT) GitHub Action that audits Markdown, LaTeX, and BibTeX DOIs against live Crossref and OpenAlex APIs to fail builds on fabricated or retracted citations.

### Software / Static Analysis

*   [Incomplete-Fix Guard Action (⭐0)](https://github.com/Liebreich-Software/incomplete-fix-guard-action) - Zero-dependency (MIT) pure Python 3 stdlib GitHub Action that inspects PR diffs to catch security fixes applied in one place while missing from sibling routes, serializers, checks, or tests — zero external egress.

### Training (Includes developer training for automation testers) / Property-Based Testing & Fuzzing

*   [QuickSummit redirect regression exercise](https://quicksummit.net/migration-desk-demo/#recheck) - Compare two crawls of 500 URLs in a spreadsheet to find a new redirect error even though the failure count stays the same. Free ZIP with instructions, six CSVs and an answer key.

## [Dec 21 - Dec 27, 2026](/content/2026/51/README.md)

### Software / API Testing

*   [Rigel (⭐22)](https://github.com/manish59/rigel) - Open-source desktop app and CLI for end-to-end tests that chain HTTP, GraphQL, gRPC, SQL, Kafka, Redis and captured email steps, with a built-in MCP server so AI assistants can write and run the tests.

### Software / Security Testing

*   [PermissionProof (⭐1)](https://github.com/uniqueopensource/permissionproof) - Compares authorization rules with test evidence from the UI, API, and database.
*   [BotRange (⭐11)](https://github.com/WebDecoy/botrange) - Open-source CLI that requests your pages as five automated visitors, from curl to automated Chrome, and reports which ones your bot defenses allowed or blocked, with an exit code for CI.

### Software / AI & LLM Testing

*   [Agnost AI](https://agnost.ai/) - Evals for AI agents in production: checks every conversation against plain-English rules with an LLM judge, turns failures into eval datasets, and runs them as a CI check on pull requests.
*   [LEEVAR Battery (⭐0)](https://github.com/forevercrab321-svg/leevar-battery) - Open-source (MIT) Deno CLI that grades an AI agent's recorded transcripts on 18 behavior tests with a judge model you choose (a local Ollama model needs no key). Tests the transcripts cannot evidence are reported as NOT TESTED and left out of the grade; failed tests come with a fix section.
*   [api-verify (⭐1)](https://github.com/xiuai-labs/api-verify) - Open-source (MIT), zero-dependency Node.js CLI and prebuilt ESM library for auditing LLM API gateways across native Anthropic, OpenAI, and Gemini protocols, cryptographic signature replay, tokenizer lineage, open-set behavioral fingerprints, and deterministic flagship sanity checks.

### Software / Visual Testing

*   [UI Caliper (⭐2)](https://github.com/ShellMonster/ui-caliper) - Baseline-free visual layout and optical alignment analyzer for Web (Playwright), iOS, and Android that detects subtle pixel-rail drifts, spacing issues, overlaps, and contrast bugs via CLI or MCP.

### Software / UI & End-to-End Testing

*   [Qampanion (⭐7)](https://github.com/qampanion/qampanion) - Open-source macOS tool for deterministic iOS and Android E2E testing with a visual editor, screenshot comparison, API and script steps, CLI, and MCP server.

### Software / Test Execution Infrastructure

*   [apksim](https://apksim.dev) - Open-source (Apache-2.0) runner for Android instrumented tests (Espresso, Compose UI, UiAutomator) that needs no emulator: the app and its test APK run as one process on an Apple Silicon Mac, or in a Docker container on a Linux CI runner without KVM.
*   [OpenDeviceRouter (⭐1)](https://github.com/QA-army/open-device-router) - Open-source (MIT) device and browser session router with reproducible GitHub Actions cold-boot and SDK session benchmarks plus verified teardown receipts.
*   [Testcontainers (⭐8.8k)](https://github.com/testcontainers/testcontainers-java) - Library for integration tests that provides lightweight, throwaway instances of databases, message brokers, web browsers or anything else that can run in a Docker container.

### Software / Test Report Diagnostics

*   [flaky-quarantine (⭐0)](https://github.com/nathaniel-bishop/flaky-quarantine) - Open-source (MIT) GitHub Action and CLI that finds flaky tests from JUnit XML reports and quarantines them, keeping its state on a Git branch instead of a server.
*   [Qiayan Playwright Retry Report](https://tools.qiayanai.com/tools/playwright-retry-report/) - Converts a Playwright JSON report to CSV with each test's attempt sequence, outcome and total duration.

### Software / Test Management

*   [workspace-qa-base (⭐2)](https://github.com/manu6691-creator/workspace-qa-base) - Open-source QA workspace that runs AI locally with Ollama, Qwen and Playwright MCP across the full testing flow, with a Windows setup guide and sample tests.

### Software / Browser Extensions & Utilities

*   [Chrome Secret Menus (⭐90)](https://github.com/sparkyrider/chrome-secret-menus) - Guide to Chrome's hidden chrome:// pages, like net-internals and version, for checking browser state and debugging issues.

### Software / Accessibility & Usability Testing

*   [AllyCat (⭐7)](https://github.com/AllyCatHQ/allycat-core) - Open-source CLI that checks JSX/TSX, Vue, Angular and HTML source for WCAG issues with axe-core rules, without a running app, and can fail CI only on new issues.
*   [SpokesX Caption & SRT/VTT Pacing Checker](https://www.spokesx.com/tools/short-form-video-caption-pacing-checker) - Free, no-account browser tool that checks WebVTT (.vtt) and SubRip (.srt) caption files locally for characters-per-line overflow, characters-per-second reading speed, cue dwell duration (0.8s-4.5s), mobile safe-zone width clearance, and numeric or compliance claim review without uploading files.
*   [SpokesX Video Thumbnail & Poster Contrast Checker](https://www.spokesx.com/tools/video-thumbnail-poster-contrast-checker) - Free, no-account browser tool that audits WCAG 2.1/2.2 AA/AAA relative luminance contrast, solves minimum Porter-Duff translucent scrim opacity, checks 9:16 to 4:5/1:1 grid crop safe-zone clearance, and samples local image frames via HTML5 Canvas without uploading files.

### Software / Test Automation Frameworks

*   [MorphProof (⭐0)](https://github.com/nazeeh111/MorphProof) - Compares numerical Python code with its Rust transformation in separate processes and reports mismatches with minimized counterexamples.
*   [Testence (⭐11)](https://github.com/kiselas/testence) - Browser testing framework that checks UI results against API state and saves the evidence in an HTML report.
*   [9lives (⭐7)](https://github.com/Quality-Max/9lives-runner) - Runs a single Playwright Test spec across Chromium, Android and iOS Simulator using a shared API. Native drivers are experimental.

### Software / Documentation Testing

*   [stranger-suite (⭐0)](https://github.com/RakTikoo/stranger-suite) - Tests whether a project's README and API docs work for a newcomer who has never seen the project.

### Training (Includes developer training for automation testers) / Property-Based Testing & Fuzzing

*   [CodeKru](https://tools.codekru.com/) - Hands-on Selenium (Java, Python), Playwright and REST Assured exercises that run in the browser on real Chrome and are checked instantly, plus free online Selenium and Playwright compilers. The first lessons of each course are free.

## [Dec 14 - Dec 20, 2026](/content/2026/50/README.md)

### Software / API Testing

*   [500Toolbox JSON Formatter](https://www.500toolbox.com/tools/developer/json-formatter) - Free browser tool for formatting and validating JSON API payloads, with a tree view, exact error locations, auto repair and payload comparison. Processing is client-side.

### Software / AI & LLM Testing

*   [SurfaceLoom (⭐6)](https://github.com/LeonEvo1103/surfaceloom) - Experimental open-source (MIT) TypeScript framework (`@surfaceloom/*` on npm) for testing AI agent tool approvals and side effects in a real Playwright browser against a closed tool-call ledger and independent resource probes, with typed native desktop surfaces (macOS Accessibility, Windows UI Automation), a `stdio`/loopback MCP server for agent-triggered runs, and opt-in evidence-bound LLM-as-a-Judge checks.
*   [Agentiqa](https://agentiqa.com/) - AI agent testing: connect an agent you built from the CLI, give it a task, and check what changed in the files and folders you name; checks you write can look for a false "done", wrong data, duplicate writes and partial writes. Free Community Edition with 20 runs a month.
*   [pi-coding-harness (⭐6)](https://github.com/0xZeus1111/pi-coding-harness) - Constraints and verification layer that turns a coding agent's "done" into a machine verdict: exit-code gates as the only completion criterion, a human-confirmation gate that blocks source edits until a human replies, enforced red-green TDD, and read-only review subagents. Built for the pi harness, portable by design; zero dependencies, MIT.

### Software / Visual Testing

*   [lookci (⭐2)](https://github.com/ychetra/lookci) - Open-source (Apache-2.0) CLI and MCP server for visual review of real iOS and Android app screens. It captures screens with Maestro, diffs them against baselines a person accepted, and flags accessibility issues.
*   [paprika3d](https://paprika3d.com) - Headless Chrome visual inspection, screenshot diffing, stepped-clock playtesting, and frame-time profiling for Three.js, React Three Fiber, and WebGL pages (CLI & MCP server).

### Software / UI & End-to-End Testing

*   [cookie-consent-check (⭐0)](https://github.com/stavares843/cookie-consent-check) - Open-source (MIT) Playwright and Cypress helpers that check no trackers load before a consent choice or after deny-all, and only allowed vendors after accepting, for Usercentrics, OneTrust, Cookiebot and IAB TCF v2.
*   [layout-guards (⭐0)](https://github.com/stavares843/layout-guards) - Open-source (MIT) in-page layout checks for Playwright and Cypress that report unreachable overflow, clipped content, a stuck scroll lock, fixed bars covering controls and small tap targets.

### Software / Test Data Management

*   [inbox-otp (⭐0)](https://github.com/stavares843/inbox-otp) - Open-source (MIT) library that waits for the email a test triggered in a local Mailpit or MailHog, or an IMAP mailbox, and returns the one-time code or link, with a Playwright fixture and Cypress commands.
*   [market-data-sanity-checker (⭐6)](https://github.com/pacocartones/market-data-sanity-checker) - Open-source (MIT) CLI, TypeScript library and GitHub Action that tests daily market data fixtures and feeds (OHLCV, splits, dividends, fundamentals) against 39 rules, scores them 0-100 with evidence, and exits non-zero when a gate fails.

### Software / Static Analysis

*   [stale-skips (⭐0)](https://github.com/stavares843/stale-skips) - Open-source (MIT) Playwright reporter and CLI that find skipped and fixme tests whose Jira, Linear or GitHub issue is already resolved, with static scanning for Jest, Vitest, Mocha and Cypress.
*   [GitBills (⭐1)](https://github.com/fitzss/gitbills) - Zero-dependency (MIT) CLI, GitHub Action, and Streamable-HTTP MCP server (`https://gitbills.com/mcp`) for PR security X-Ray (14-rule static preflight), `AGENTS.md` policy gating, and zero-network Linux `bwrap` fail-before/pass-after execution proofs.

## [Dec 07 - Dec 13, 2026](/content/2026/49/README.md)

### Software / API Testing

*   [Kunavo API Error Diagnoser](https://kunavo.com/tools/api-error-diagnoser) - Free browser tool for classifying saved AI API responses and SSE errors without sending requests.

### Software / AI & LLM Testing

*   [PlumbCheck (⭐2)](https://github.com/stepan4002/plumbcheck) - Open-source unit tests for AI agents' tool calls: replays tool responses from fixtures, fails on forbidden or unapproved calls, adds prompt-injection variants, and reports as JUnit/HTML in CI (JS, Python, MCP, GitHub Action).
*   [Open QA Protocol (OQP) (⭐18)](https://github.com/OrangeproAI/open-qa-protocol) - An OpenAPI 3.1 standard for agentic software verification. Discover capabilities, query business rules, assess release risk, and execute autonomous testing workflows.

### Software / Visual Testing

*   [VisualCI (⭐5)](https://github.com/DocSpring/visualci) - Visual and snapshot testing for PDFs, screenshots and data snapshots, reviewed by coding agents over MCP.

### Software / UI & End-to-End Testing

*   [TWD](https://twd.dev) - Open-source (MIT) in-browser test runner that runs frontend tests inside your real dev app, with a live sidebar and built-in API mocking. Works with React, Vue, Angular, Solid and more, and a CLI runs the same tests headlessly in CI.

### Software / Test Execution Infrastructure

*   [progon (⭐0)](https://github.com/rebaseandpanic/progon) - A self-hosted MIT CLI that runs existing test suites across languages and frameworks on a team's Linux VMs in one command, supports mutation testing on the Git diff, and returns a concise verdict with failure details.

### Software / Test Report Diagnostics

*   [Supercov (⭐186)](https://github.com/supercorp-ai/supercov) - Open source (MIT) per-test line, branch and MC/DC coverage and mutation testing for the test command a project already runs, in eight languages.

### Software / Browser Extensions & Utilities

*   [PageSnag](https://pagesnag.com/) - Capture a scrolling panel or full page, add numbered repro steps and redact customer details locally before attaching the image to a bug report.

### Software / Screen Recording & Session Replays

*   [DemoCI (⭐0)](https://github.com/devansh2396/democi) - Compiles Playwright flows into interactive HTML product tours, auto-zoom MP4 demo videos, and annotated Markdown guides in CI.

### Software / Static Analysis

*   [dead-tests (⭐1)](https://github.com/dylanpulver/dead-tests) - Finds tests that never run or can never fail, across Python, Java, Kotlin, C#, PHP, Ruby, Go, Rust and JS/TS.

### Training (Includes developer training for automation testers) / Property-Based Testing & Fuzzing

*   [QA-ace](https://qa-ace.com/en) - Free glossary covering multiple ISTQB certifications, certification guides, and an interactive exam simulator.

### Blogs / Property-Based Testing & Fuzzing

*   [TesterPath](https://testerpath.com/)
*   [Testland](https://testland.io/blog)

## [Nov 30 - Dec 06, 2026](/content/2026/48/README.md)

### Software / Security Testing

*   [VibeRaven (⭐73)](https://github.com/ohad6k/VibeRaven) - Open-source CLI that checks Supabase migrations for missing RLS and grants, and replays two concurrent requests on a fresh PostgreSQL to reproduce a bug and confirm its fix.

### Software / AI & LLM Testing

*   [EvalShift (⭐19)](https://github.com/evalshift/evalshift-cli) - Open-source CLI for regression testing LLM apps and agents before a model change: replays the same cases on two models and reports which outputs and tool calls regressed.
*   [100x Engineer Skill (⭐11k)](https://github.com/DeadInternetStudios/100x-engineer-skill) - Skill and CLI that makes a coding agent state formal properties before building, checks them, and records second-model review evidence before the work can be called done.

### Software / Visual Testing

*   [pdf-snapshot-testing (⭐0)](https://github.com/adilsoncruz/pdf-snapshot-testing) - Visual snapshot testing library for PDFs on the JVM (Kotlin & Java / JUnit 5).

### Software / UI & End-to-End Testing

*   [Agentic Test Explorer (⭐42)](https://github.com/srbarrios/agentic-test-explorer) - Open-source (MIT) AI exploratory testing framework: LangGraph persona agents drive a real browser through a deterministic Playwright engine, and every bug found becomes a reproducible Playwright spec. Can generate test missions from a GitHub pull request.
*   [Chromium Builds (⭐3)](https://github.com/holtdroid/chromium-builds) - Unofficial Chromium browser and Android WebView APKs for every milestone since 83, for x86\_64 emulators and arm64 devices, to test a web page or a WebView app on a specific browser version. Open source (MIT or Apache-2.0).
*   [Selenia (⭐6)](https://github.com/penielny/selenia) - Open-source (MIT) Python library that finds Selenium elements from plain-English descriptions with a 24 MB model that runs on CPU. No LLM or API key; it raises an error instead of guessing when no element, or two elements, fit.

### Software / Test Management

*   [Gitoza (⭐5)](https://github.com/gitoza-io/gitoza) - Open-source desktop test and task management that stores tickets, wiki, cases, and runs as Markdown in Git.
*   [wardenIQ (⭐25)](https://github.com/adlerqa/wardeniq) - Open-source (MIT), self-hosted test intelligence: generates test cases from requirement documents with an LLM and checks the real code against them for coverage.

### Software / Browser Extensions & Utilities

*   [Deep Link Tester](https://bestlatestapps.com/tools/deep-link-tester/) - Builds shell-safe adb and xcrun simctl commands and a QR code for testing Android and iOS deep links, and shows which intent filter in a pasted manifest catches a link.

### Software / Accessibility & Usability Testing

*   [a11ied (⭐1)](https://github.com/hypothesi/a11ied) - Accessibility testing CLI and library: WCAG and ARIA lookup, axe-core scans, and VoiceOver, NVDA, and TalkBack automation.

### Software / Test Automation Frameworks

*   [Time-Provider (⭐1)](https://github.com/jaenyf/time-provider) - JavaScript/TypeScript clock and timer injection with deterministic runtimes, so time-dependent tests run instantly and identically every time.

### Software / Screen Recording & Session Replays

*   [Ghostframe Replay (⭐2)](https://github.com/zakariagharzouli/project-ghostframe) - A screenshot that replays its own steps: clicks, timings and notes are encoded in a strip of pixels at the bottom of a JPEG, then replayed in the browser, with no account. MIT.

### Blogs / Property-Based Testing & Fuzzing

*   [AI Testing Guide](https://aitestingguide.com/)

## [Nov 23 - Nov 29, 2026](/content/2026/47/README.md)

### Software / Service Virtualization

*   [ChronoStack (⭐5)](https://github.com/Asmodeus14/ChronoStack) - Open-source CLI that moves time forward across a Docker Compose stack (Postgres, Redis and your services together, no code changes) to test trials, renewals, scheduled jobs and outages in virtual time, with scenarios, seeded simulated users and JUnit reports.

### Software / UI & End-to-End Testing

*   [Mockatoo](https://mockatoo.globalunderdog.com) - Free hosted mock OAuth provider for Google, GitHub, Microsoft, Apple and four other providers, so E2E tests in Playwright, Cypress or CI can sign in without real accounts, CAPTCHAs or app registration.
*   [ShipShape (⭐0)](https://github.com/Shadysmetools/shipshape) - Open-source (MIT) Claude Code plugin that turns a plain-language goal into Playwright browser tests, runs each scenario twice to flag flaky results, and writes an offline HTML report with recorded video.
*   [sitelooper (⭐18)](https://github.com/restspace/sitelooper) - Open-source (MIT) CLI that records a browser flow from plain-English steps with an LLM agent, then compiles it into a standalone Playwright spec that runs in CI with no model, and repairs the spec when the app changes.

### Software / Test Report Diagnostics

*   [Playwright State Lens (⭐5)](https://github.com/aichance/business-ai-recipes/tree/main/tools/playwright-state-lens) - Experimental Playwright helper showing selected browser-storage field changes and step screenshots in one local HTML report.
*   [pytest-glow-report (⭐7)](https://github.com/godhiraj-code/pytest-glow-report) - Open source (MIT) pytest plugin that writes HTML and JSON reports and keeps run history in SQLite.

## [Nov 16 - Nov 22, 2026](/content/2026/46/README.md)

### Software / AI & LLM Testing

*   [judge-check (⭐0)](https://github.com/dylanpulver/judge-check) - Checks whether an LLM judge can tell good output from bad by mixing planted decoys and known-good answers into its real inputs, then reporting how often the decoys pass. Zero dependencies, with an offline demo.
*   [agentest (⭐138)](https://github.com/srpadmanabhuni/agentest) - Open-source CLI that runs 130 deterministic checks on recorded OpenTelemetry GenAI traces, A2A agent cards and MCP tool lists, offline and without an LLM judge, and exports JUnit or SARIF for CI.

### Software / Service Virtualization

*   [Buggregator (⭐1.1k)](https://github.com/buggregator/server) - Local debugging server with a mock server (OpenAPI import), HTTP request capture and a fake SMTP server whose API waits for an email and extracts one-time codes.
*   [atrezzo (⭐3)](https://github.com/zeta92/atrezzo) - Claude Code plugin that serves API mocks as deterministic projections of one seeded data set and checks the rendered DOM against a YAML scenario.

### Software / UI & End-to-End Testing

*   [e2e (⭐15k)](https://github.com/tester-army/e2e) - Open-source end-to-end testing framework for web and mobile apps, combining natural-language agent actions with locators and assertions.
*   [Momentic](https://momentic.ai) - End-to-end tests for web apps in Chromium and mobile apps on hosted iOS simulators and Android emulators, written as YAML that mixes preset steps with natural-language AI steps and run from a CLI locally or in CI. Includes Mo, an agent that explores a running app from a brief and reports findings with evidence.

### Software / Test Report Diagnostics

*   [coverage (⭐4)](https://github.com/xseman/coverage) - GitHub Action that compares LCOV and Go coverage reports against the base branch and posts per-file changes as a sticky PR comment.

### Software / Static Analysis

*   [test-inventory (⭐5)](https://github.com/Huldoser/test-inventory) - Extract declared tests, states and skip reasons from JavaScript and TypeScript source without running the suite, and compare saved inventories between revisions.

## [Nov 09 - Nov 15, 2026](/content/2026/45/README.md)

### Software / API Testing

*   [Bifurc (⭐10)](https://github.com/HarshalKudale/bifurc) - Local-first API client, mock server and traffic proxy for macOS, Windows and Linux, with a CLI for CI.

### Software / Security Testing

*   [appfuzz (⭐4)](https://github.com/StephanSchmidt/appfuzz) - Fuzzes WebAssembly apps against a simulated backend and reports crashes, injection, n+1 queries and data leaks, with an exit code for CI.

### Software / AI & LLM Testing

*   [llmdrill (⭐0)](https://github.com/hamarshehmhmd/llmdrill) - Open-source CLI that runs your app behind a local fake of the Anthropic and OpenAI APIs, injects outages (529/503 overloads, 429 with retry-after, hangs, cut streams) and grades its retries, backoff, timeouts and failover.
*   [evalship](https://evalship.com/) - GitHub App that finds flaws in your LLM evals, says on every pull request which evals a change broke and why, and finds prompt and model changes that win beyond chance.
*   [ScopeHaven (⭐2)](https://github.com/YusefSyed/scopehaven-oss) - Runs an AI agent's tasks against a local copy of your app, as different users, and checks whether "done" matches what the app's records show. Node CLI and GitHub Action, Apache-2.0.

### Software / UI & End-to-End Testing

*   [AnalyticsProof](https://analyticsproof.com) - Regression tests for analytics tracking: replays recorded website journeys and reports which step lost a dataLayer event or GA4 parameter. Has a free plan.
*   [GenClass (⭐12)](https://github.com/genclass-dev/GenClass) - Open-source browser library that reports race conditions in a web app while they happen (stale responses written over newer data, duplicate submits, failure storms) with a small on-device model. Its local MCP server re-runs a page with responses delivered in different orders to find races and replays one order to prove a fix.
*   [mendwright (⭐1)](https://github.com/saadbuilt/mendwright) - Self-healing selectors for Playwright and Selenium in Python. Repairs a broken selector from a saved fingerprint of the element, asks a model only when that isn't enough, checks the repair on the live page and can write it back into your code.
*   [Replay QA](https://replay.io/) - Autonomous QA agent for web apps built on Replay's time-travel runtime recording and analysis. It explores an app from its URL, writes and runs Playwright tests, and delivers a root-cause analysis for each failure, backed by evidence from the recorded execution. Free tier, no credit card.

### Software / Test Data Management

*   [Brume (⭐8)](https://github.com/brumeorg/Brume) - Copies a subset of a PostgreSQL database to a test environment, pseudonymizing personal data and keeping foreign keys valid.

### Software / Test Automation Frameworks

*   [bareenv (⭐0)](https://github.com/Blasword/bareenv) - Runs a command once per environment combination (unset, empty, invalid) and reports the ones that break.
*   [Cerulion (⭐148)](https://github.com/cerulion-inc/cerulion) - Open-source robot runtime that records each run and re-executes supported native recordings against new code, exiting 1 with the name of the topic that changed, so a recorded robot run becomes a CI regression test.

## [Nov 02 - Nov 08, 2026](/content/2026/44/README.md)

### Software / API Testing

*   [API Spector](https://api-spector.dev) - Open-source API clien, mock server and contract testing tool. Zero telemetry.
*   [Openhook (⭐8)](https://github.com/openhook-dev/openhook-inbox) - Open-source webhook inbox for capturing callbacks and inspecting request headers and bodies through a browser, REST API, or MCP.
*   [SolidPing (⭐103)](https://github.com/fclairamb/solidping) - Open-source (AGPL-3.0) uptime and API monitoring with a free hosted tier. Runs HTTP, gRPC, WebSocket and custom JS checks on a schedule and alerts when an endpoint fails.
*   [BestJSON JSON Diff](https://bestjson.com/json-diff) - Free browser tool for comparing saved JSON API responses by structure, with explicit array-order and record-ID matching rules.
*   [Kerno](https://kerno.io) - Continuous verification for AI-written code: verifies each AI change inside the coding-agent session against its tests, scans and policies, and records signed proof of what it passed.
*   [OpenAPI Breaking Change Checker](https://martingruner.com/tools/openapi-breaking-change-checker) - Free browser tool that compares two Swagger 2.0 or OpenAPI 3.0/3.1 descriptions (JSON or YAML) and sorts each change into likely breaking, review-needed or compatible; the files stay in the browser.

### Software / Security Testing

*   [Darkmoon (⭐1.6k)](https://github.com/ASCIT31/Dark-Moon) - Open-source (GPLv3) autonomous AI penetration-testing CLI with 50 specialist agents and 140+ offensive tools over MCP for DAST-style web and API security assessment.

### Software / AI & LLM Testing

*   [geokit-cli (⭐0)](https://github.com/gstar-byte/geokit-cli) - Open-source CLI for automated AI search engine readiness testing, `/llms.txt` validation, and crawler access audits.
*   [aiexpect (⭐2)](https://github.com/dmsehgal/aiexpect) - Python assertions for non-deterministic AI text that drop into pytest. Semantic and rule checks work offline; optional LLM judge with your own model; produces a Trust Score and a single-file HTML report.
*   [OrcaReplay (⭐1.3k)](https://github.com/Continuum-AI-Corp/OrcaReplay) - Records a coding-agent session below the harness, keeping the verbatim request and response bytes, then replays the same run offline with the network off or forks it from a checkpoint onto other models with a verify command deciding the verdict.
*   [flight-recorder (⭐1)](https://github.com/xag/flight-recorder) - Record every nondeterministic input your code reads (LLM answers, HTTP, database, clock, randomness) as one JSONL tape per request, then replay the tape against the real code offline, bit for bit, with the first divergence named. Open format with Python, Node, .NET, Go, Java and PHP implementations.
*   [OrcaPromptVault (⭐995)](https://github.com/Continuum-AI-Corp/OrcaPromptVault) - Dated archive of the system prompts and tool-call schemas shipped AI agents send, so tests can be written against a product's real declared tool surface rather than a guess at it.
*   [fanout-check (⭐1)](https://github.com/sunxiuguo/fanout-check) - Offline Python library and CLI that checks observed concurrency, overlap, and launch timing in explicitly grouped tool or agent calls.

### Software / Service Virtualization

*   [ghostwire (⭐3)](https://github.com/nanmuyao-tools/ghostwire) - Open-source Linux tool that mocks ping, TCP connections, UDP errors and DNS per target address, with delay, jitter, loss and faults controllable live through an HTTP API; no proxy to point your program at, no root needed under `exec`.
*   [MockForge (⭐18)](https://github.com/SaaSy-Solutions/mockforge) - Open-source API mock server written in Rust for HTTP/OpenAPI, gRPC, GraphQL, WebSocket, Kafka, MQTT and AMQP, with data generation and latency/fault injection.
*   [Twinbay](https://twinbay.ai) - Hosted, stateful twins of third-party APIs such as Shopify, Slack, Zendesk and QuickBooks for integration and AI agent tests. Each test run gets a private URL, and directives force states like rate limits or failed payments.
*   [fieldtwin](https://nickgeorgeai.com/fieldtwin) - Open-source, local, stateful twins of the Jobber and QuickBooks Online APIs for integration and AI agent tests, with checkpoints, rewind, and faults on demand.
*   [OutageFence (⭐0)](https://github.com/jn6825rsr7-afk/outagefence) - Local HTTP fault-injection CLI by Slanta Cause that checks synthetic sensitive data against declared destination rules, with positive controls and offline reports.

### Software / Visual Testing

*   [CurlShot](https://curlshot.com) - Screenshot API for capturing baseline and comparison images of web pages in CI as PNG, JPEG, WebP or PDF, with full-page and CSS-selector element capture, device presets and ad/cookie-banner blocking. Free plan available.
*   [cloneproof (⭐0)](https://github.com/pcjansen09-max/cloneproof) - Scores how closely a website clone matches the original (pixels, layout, style, scroll motion) with Playwright and lists the exact differences.

### Software / UI & End-to-End Testing

*   [ai-wright (⭐1)](https://github.com/TestChimp/ai-wright) - Open-source library that adds AI action, assertion, and data extraction steps to Playwright tests, using annotated screenshots and your own OpenAI, Gemini, or Claude API key.
*   [blastproof](https://blastproof.dev) - Open-source AI agent that runs plain-English e2e tests in a real browser. It reads the pull request diff, runs only the tests for the pages that changed and can block the merge on a score. Runs locally or in CI with your own LLM key.
*   [Browser Use (⭐124k)](https://github.com/browser-use/browser-use) - Open-source (MIT) Python AI agent that runs plain-English tasks in a real browser. Browser Use Cloud adds hosted stealth Chromium you can drive over CDP from Playwright, Puppeteer or Selenium, with session recordings and live view.
*   [cloudf.one](https://www.cloudf.one) - Rent a real Samsung Android phone in Singapore on a Singtel or M1 SIM and use it from a browser tab, to check how an app behaves for Singapore users. Manual use only, no Appium or scripts.
*   [Clousd](https://clousd.com) - Cloud Android phones (150+ device models, Android 12-17) for app testing in a browser tab, over ADB, or through a REST API and MCP server for AI-driven tests.
*   [ContextQA MCP](https://mcp.contextqa.com/docs) - Hosted MCP server for creating and running end-to-end tests and investigating failures, with OAuth browser sign-in.
*   [Device Hub Pro (⭐224)](https://github.com/gitemre/device-hub-pro) - Free, open-source macOS app for manual testing on Android emulators, Android phones and iOS simulators side by side, with live mirroring, device controls (network, location, permissions, deep links, push), logs, screenshots and screen recordings.
*   [Drengr](https://drengr.dev) - Mobile tests written as plain-English tasks instead of selectors, driven by an agent on real Android devices and iOS simulators. Works where there is no accessibility tree — canvas, games, Flutter without semantics labels — by falling back to vision and coordinates. Runs locally or in CI; bring your own model key.
*   [Drengr Runner (⭐1)](https://github.com/SharminSirajudeen/drengr-runner) - Drive an iOS simulator over HTTP from any language. A 479-line Swift XCTest target replacing WebDriverAgent on simulators. Apache-2.0.
*   [Proxy QA Browser (⭐1)](https://github.com/UbaidBinWaris/proxy_browser) - Free, open-source desktop app to test your own web forms by US location, emulated device and browser, with recorded scenarios, consent and accessibility checks, and a CI runner.
*   [vibe-testing (⭐19)](https://github.com/AishwaryShrivastav/vibe-testing) - Open-source MCP server and CLI that scans web app routes and forms, runs browser checks with Playwright, and produces HTML QA reports.
*   [VibeView](https://vibeview.io/) - Run & test iOS, Android, Apple TV and Android TV apps right in your browser, with Roku in beta. Build tests by recording a flow or write steps in plain English, flows can be ran cross-platform, and wired into pull requests. When a step fails - AI agent takes over so the rest of the run still completes, and the report tells you what changed based on failed steps and visual diff.
*   [Device Changer](https://deviceschanger.org) - Applies device models, build fingerprints and identifiers to rooted Android test devices to reproduce device-specific bugs.

### Software / Test Report Diagnostics

*   [junit-collision-check (⭐0)](https://github.com/sunxiuguo/junit-collision-check) - Offline Python CLI that detects duplicate test identities and conflicting outcomes across JUnit XML reports before CI report ingestion.

### Software / Test Management

*   [qarunbook](https://qarunbook.com) - Free shared test runbook where testers record a pass or fail per platform with screenshots, and an issue marked fixed sends the check back for a retest.

### Software / Test Data Management

*   [8½ Minute Mail](https://8m30mail.com/) - Receive-only temporary inbox for manual email verification testing, with an 8-minute-30-second default lifetime and no account required.
*   [TempMail Hub](https://tempmailhub.net/) - Free disposable inbox for manual or scripted signup and email-verification testing, with a selectable lifetime from 10 minutes to 7 days and no account required.
*   [Checklist kiểm thử Web tiếng Việt (⭐0)](https://github.com/qakit-vn/checklist-kiem-thu-web) - Vietnamese-language web form and login testing checklist with copy-paste Vietnamese test data (diacritics, NFC/NFD, +84 phone numbers).
*   [Mails.ai](https://mails.ai/docs/email-testing) - Email inboxes for automated tests: a plus address per test and one call that waits for the email and returns the sign-up code or magic link, with TypeScript and Python SDKs, Cypress and Playwright packages and an MCP server.
*   [mailsocket](https://mailsocket.app) - Inbox API that waits for an email OTP or magic link and returns it as JSON, with Python and TypeScript SDKs and an MCP server.
*   [Personified (⭐4)](https://github.com/TheTechBasket/personified) - Free AI avatar photos of fictional people with typed personas (name, country, age band, mood) for seed data and placeholder users. MIT code, npm package.
*   [ARADURU File Format Test Corpus](https://teamaraduru-hub.github.io/araduru-file-format-test-corpus/) - Open CC0 corpus of deterministic healthy and intentionally broken XLSX, DOCX, PPTX, ZIP, and PDF fixtures with SHA-256 manifests for file validation, parser, upload, and QA testing.
*   [Código ao Ponto](https://codigoaoponto.com/en/tools) - Free browser-based test data generators and validators for Brazilian documents (CPF, CNPJ, RG, CNH) with valid check digits, plus test credit cards. No signup.
*   [postal-code-formats (⭐0)](https://github.com/vinceblock99/postal-code-formats) - Postal code formats, validation regexes and 9,000 real sample codes for 31 countries, with every regex tested against the samples in CI.
*   [ByteRivet Sample Files](https://byterivet.com/test-files/) - Free browser-based generator for exact-size dummy files from 1 KB to 2 GB in 22 formats (PDF, PNG, JPG, DOCX, XLSX, CSV, JSON, ZIP, MP4, WAV and more) for upload-limit and file-handling tests. Files are built locally, no upload or signup.
*   [StanzaAPI Test Data](https://stanzaapi.com/datasets) - Free CC0 synthetic test data for regulated B2B formats (IBAN, X12, ISO 20022, GS1, VAT, LEI, UDI, Peppol, Factur-X, CBAM, EPCIS), deterministic and check-digit-valid, as JSON and CSV.
*   [FormFiller test data tools](https://formfillerapp.com/tools/) - Free browser-based generators for fake addresses, identities, IBANs, test card numbers and bulk CSV/JSON/SQL data in 22
    locales.
*   [Random IMEI Generator](https://onlineminitools.com/random-imei-generator) - Browser tool that generates 15-digit IMEI numbers with a valid Luhn check digit, exportable as text, JSON or CSV.

### Software / Browser Extensions & Utilities

*   [Keploy API Test Recorder](https://chromewebstore.google.com/detail/keploy-api-test-recorder/ohcclfkaidblnjnggclkiecgkpgldihe) - Chrome extension that records API calls from your browser session and turns them into API tests.
*   [Spoof Me](https://chromewebstore.google.com/detail/spoof-me/onbjkmhileedchimkcmieeiomipdljki) - Test how a site behaves for users in other browsers, OSes, languages, timezones and screen sizes by switching the whole browser identity. Also available for Firefox.
*   [TabQA](https://chromewebstore.google.com/detail/tabqa/ddbodfcbakkoakaonpodnpgbkmmgpedp) - Connect, mirror, and control Android devices directly in Chrome via WebUSB without ADB; capture logs, inspect network requests, and record bug reproduction video buffers.

### Software / Accessibility & Usability Testing

*   [AuditReady](https://feaefe371424d0725b266468856c9101.ctonew.app/) - Runs 12 deterministic HTML checks on a page against WCAG 2.2 and returns the matching criterion and a suggested fix for each finding, then turns them into a printable report an agency can hand to its client. Free instant scan; the full report is a one-off $29.
*   [Barbwire](https://barbwire.ai) - Sends AI buyer personas built from your site through the live pages in a real browser, and reports where each one would stop buying, with a step-by-step replay, screenshots and fixes ranked worst first. 10 free runs, no card; paid plans from €49/month.
*   [Oh My Android (⭐174)](https://github.com/ateymoori/oh-my-android) - Free, open-source macOS app for checking Android apps on emulators and phones in dark mode, large font sizes, RTL and TalkBack, with a TalkBack-order accessibility audit.
*   [Persqo](https://persqo.com) - Runs AI personas (different ages, devices and patience levels) through a live web app in a real browser and returns ranked issues with screenshots and severity, plus ready-to-paste fix prompts for your coding agent. 3 free test sessions, no card; paid plans from $59/month.
*   [RateMyApp Testing Brief Builder](https://ratemyapp.io/tools/app-testing-brief-builder/) - Free, no-account tool for writing mobile usability-testing tasks, expected outcomes, and feedback instructions.
*   [Site Spell Checker](https://sitespellchecker.com) - Crawls a live website and flags spelling and grammar mistakes on every page, each shown in context with its page URL. Free one-page scan; the full-site scan is a one-off $99.

### Software / Performance & Load Testing

*   [telegym (⭐6)](https://github.com/kolomiichenko/telegym) - Load testing for Telegram bots: a drop-in Bot API mock plus a k6 extension that drives virtual users.
*   [k6 (⭐33k)](https://github.com/grafana/k6) - Modern load testing tool, scriptable in JavaScript, with cloud and open-source options.
*   [Locust Kubernetes Operator (⭐102)](https://github.com/AbdelrhmanHamouda/locust-k8s-operator) - Run distributed Locust load tests on Kubernetes with a LocustTest CRD.
*   [check-proxy-tax (⭐0)](https://github.com/600me/check-proxy-tax) - Zero-dependency CLI that samples a URL concurrently, then reports the 403 retry tax: usable-response rate and effective cost per 1,000 usable responses instead of the nominal per-1,000 price.

### Software / Test Automation Frameworks

*   [behave (⭐25)](https://github.com/emirmrkaljevic/behave) - Records how a command-line tool behaves (flags, stdin, exit codes, edge cases) as golden tests and replays them against another implementation, e.g. a Rust or Go rewrite.
*   [VeriSpec (⭐2)](https://github.com/godikemahesh/verispec) - Spec-driven quality engineering framework that turns specifications into traceable test strategies, native test suites, and continuous release evidence.

### Software / Screen Recording & Session Replays

*   [Everframe](https://everframe.dev) - In-app bug reporter for mobile, web and TV apps that attaches an annotated screenshot, console, network, device info and an optional replay of the moments before the bug.

### Software / Static Analysis

*   [SmartBench (⭐53)](https://github.com/xianyu-sheng/SmartBench) - Open-source CLI for evidence-constrained code audits: deterministic static analysis owns the facts and LLM hypotheses must be validated against the code before they become findings.

### Newsletters / Property-Based Testing & Fuzzing

*   [RoleGig QA & Testing](https://rolegig.com/qa-testing/) - Weekly list of QA, test automation and SDET jobs in India, the US, Canada, Europe, Australia and the Gulf.

## [Sep 07 - Sep 13, 2026](/content/2026/36/README.md)

### Software / API Testing

*   [funapi](https://funapi.dev) - A free mock REST API service designed for practicing API testing, automation, and integration with realistic scenarios and endpoints.

### Software / AI & LLM Testing

*   [crilio (⭐1)](https://github.com/mukundzha/crilio) - An open-source Python CLI that uses LLM-as-a-Judge to automate semantic regression testing for LLM prompts in CI/CD, blocking GitHub PRs that cause hallucinations or break formatting rules. Supports OpenAI, Anthropic, and local Ollama models.

### Software / UI & End-to-End Testing

*   [qmax-mcp (⭐4)](https://github.com/Quality-Max/qmax-mcp) - MCP server and CLI that gives coding agents independent QA evidence before they declare a web change done: scans a URL for console errors, broken links, accessibility issues, Core Web Vitals, SEO, security headers, and cookies/trackers, then generates and runs a deterministic Playwright repro behind a human-approval gate.

### Software / Test Data Management

*   [TempMailGrab](https://tempmailgrab.com/api-docs) - Disposable email API for temporary inboxes, OTP extraction, verification links, and webhooks in Playwright, Cypress, and CI tests.
*   [dbmask (⭐152)](https://github.com/sealandseacat/dbmask) - Masks sensitive data in SQL test databases with deterministic fakes and verifies the masking row by row.
*   [Dummy Data Lab](https://timliu724.github.io/dummy-data-lab/) - Offline, open-source browser tool for transforming CSV or TXT into controlled dummy data and generating linked test datasets without uploading source files.

## [Aug 31 - Sep 06, 2026](/content/2026/35/README.md)

### Software / UI & End-to-End Testing

*   [Waterfall AI Test (⭐9)](https://github.com/jiongfeng/waterfall-ai-test-platform) - Open-source visual workbench for Playwright Test Agents that turns requirements into editable plans and verified Playwright tests with human review, repair workflows, version history, and execution evidence.

### Software / Test Automation Frameworks

*   [optics-framework (⭐604)](https://github.com/mozarkai/optics-framework) - Self-healing test automation for mobile, web and Smart TV. Keyword-driven CSV/YAML tests run on Appium, Selenium and Playwright; when a locator breaks it falls back across XPath, text, OCR and image strategies, with optional AI-powered self-healing.

## [Aug 24 - Aug 30, 2026](/content/2026/34/README.md)

### Software / Test Data Management

*   [Sample Files](https://mzeeshan.me/tools/sample-files) - Free downloadable test file variants across video, audio, document, and archive formats (MP4, MOV, RTF, ZIP, PPTX, etc.), covering codecs, encodings, and edge cases for parser and import testing.
*   [FakeNamely](https://fakenamely.com) - Free web generator and keyless JSON API for fictional identities, addresses and names across 38 countries. Seeded requests return byte-identical records, so a fixture can be committed; addresses pair a real city and a genuinely valid postal code with an invented street.

### Software / Browser Extensions & Utilities

*   [BugShot](https://chromewebstore.google.com/detail/bugshot/ohakhekagkodklkickemonmifdcbhmig) - Capture a bug as a screenshot, a screen or tab recording, or a 30-second replay, with console, network, and user action logs collected automatically. Reports go straight from the browser to Jira, GitHub, Linear, Notion, GitLab, Asana, ClickUp, or Slack, with no third-party server in between. Open source, MIT.

### Software / Test Automation Frameworks

*   [Bats (⭐6.4k)](https://github.com/bats-core/bats-core) - Bash Automated Testing System.
*   [Selenium Boot](https://seleniumboot.com) - Java framework layered on Selenium WebDriver and TestNG. One Maven dependency and one YAML file replace the usual driver-lifecycle, wait, retry and reporting boilerplate, and the raw WebDriver stays accessible.

## [Aug 10 - Aug 16, 2026](/content/2026/32/README.md)

### Software / Visual Testing

*   [Image Diff](https://nutilz.com/image-diff) - Free, browser-based pixel diff tool for comparing two images and highlighting exactly what changed, with an adjustable sensitivity threshold. No upload, no sign-up.

## [Aug 03 - Aug 09, 2026](/content/2026/31/README.md)

### Suggested Awesome Lists / Useful References

*   [Awesome Behave (⭐7)](https://github.com/MathiasPaulenko/awesome-behave#readme) - A curated list of Behave resources, tools, and libraries for Python BDD.

### QA and Testing Road Map / Useful References

*   [QALadder](https://qaladder.org) - A free, sequenced roadmap from manual QA to SDET, with a 150-question interview bank, browser-based practice labs, and QA tools.

## [Jul 27 - Aug 02, 2026](/content/2026/30/README.md)

### Software / UI & End-to-End Testing

*   [Kane CLI](https://www.testmuai.com/kane-cli/) - Natural-language browser testing from the terminal, locally or in CI, with export to Playwright and shareable run evidence.

### Software / Test Data Management

*   [Temp Mail 24](https://temp-mail24.com/) - Browser-based receive-only temporary inbox for permitted manual signup-flow testing.

### Software / Accessibility & Usability Testing

*   [squirrelscan](https://squirrelscan.com) - Audits websites for accessibility, SEO, performance, and security with 260+ rules and returns exact fixes for your coding agent, from the CLI, cloud, or MCP.

### Software / Screen Recording & Session Replays

*   [rrweb (⭐21k)](https://github.com/rrweb-io/rrweb) - Records the DOM and user interactions as a typed JSON event stream and replays them pixel-perfect.

## [Jul 20 - Jul 26, 2026](/content/2026/29/README.md)

### Software / AI & LLM Testing

*   [QASkills.sh](https://qaskills.sh) - Open registry of 400+ QA and testing skills (Playwright, API, LLM evaluation, accessibility, performance) that AI coding agents install and follow via the qaskills CLI. Works with Claude Code, Cursor, and 30+ other agents.
*   [nika (⭐106)](https://github.com/supernovae-st/nika) - Workflow engine for AI with testing built in: `nika test` pins a workflow's offline behavior as a golden snapshot (deterministic mock provider, zero keys) and replays it in CI; every run also leaves a hash-chained trace for post-hoc verification.

### Software / Test Data Management

*   [DATAMIMIC CE (⭐119)](https://github.com/rapiddweller/datamimic) - Open-source, deterministic engine for model-driven synthetic test data and PII pseudonymization. Pin a seed and get byte-identical output with a provenance hash on every run. Python, MIT.
*   [JSON Validation Test Cases (⭐0)](https://github.com/UtilHatch/json-validation-test-cases) - Reusable valid, invalid, and edge-case JSON fixtures for testing parsers, validators, APIs, editors, and error handling.

### Software / Screen Recording & Session Replays

*   [PR Preview](https://www.pr-preview.com/) - MCP for Claude Code that drives your web app in a headed browser and records before/after demo videos of a pull request as MP4 or GIF.

### Suggested Awesome Lists / Useful References

*   [Awesome AI Testing (⭐228)](https://github.com/tugkanboz/awesome-ai-testing) - A curated list of AI-powered testing tools, frameworks, and resources for QA engineers, covering test generation, self-healing automation, MCP-based testing, and LLM-as-judge evaluation.

## [Jun 22 - Jun 28, 2026](/content/2026/25/README.md)

### Software / UI & End-to-End Testing

*   [DevAssure](https://app.devassure.io) - Agentic testing for E2E web UI on real browsers. Agent can be added to GitHub Actions to test only the flows that have changed in a PR.

## [Jun 15 - Jun 21, 2026](/content/2026/24/README.md)

### Software / API Testing

*   [postman2pytest (⭐20)](https://github.com/golikovichev/postman2pytest) - Convert a Postman Collection v2.1 JSON file into a ready-to-run pytest test suite.

### Software / Service Virtualization

*   [MockServer (⭐5k)](https://github.com/mock-server/mockserver-monorepo) - Mocking, debugging proxy and chaos engineering tool for multiple protocols (HTTP, gRPC, GraphQL, LLM, MCP, Kafka, TCP and more); mock any dependency, record/replay and inspect traffic, verify requests, and inject faults. Docker, JAR, Helm, multi-language clients.

### Software / UI & End-to-End Testing

*   [tapflow (⭐2.6k)](https://github.com/jo-duchan/tapflow) - Self-hosted mobile QA tool that streams iOS simulators and Android emulators to the browser for team-wide testing without local setup.

## [Jun 08 - Jun 14, 2026](/content/2026/23/README.md)

### Software / UI & End-to-End Testing

*   [agent-qa (⭐842)](https://github.com/vostride/agent-qa) - Self-improving QA agent for natural-language web and mobile tests, with execution memory and regression detection.

## [Jun 01 - Jun 07, 2026](/content/2026/22/README.md)

### Software / Test Automation Frameworks

*   [Jumpstarter (⭐241)](https://github.com/jumpstarter-dev/jumpstarter) - Open source hardware-in-the-loop testing framework for automated testing on real and virtual hardware with CI/CD integration.

## [May 18 - May 24, 2026](/content/2026/20/README.md)

### Software / API Testing

*   [Bruno (⭐49k)](https://github.com/usebruno/bruno) - Open-source API client for exploring and testing APIs.

### Training (Includes developer training for automation testers) / Property-Based Testing & Fuzzing

*   [FrontRow (⭐9)](https://github.com/majdukovic/frontrow) - Open source React Native mobile app built as a hands on training surface for QA automation. Cross platform testIDs work across Maestro, Appium, Espresso and XCUITest, and a deep QA Debug Menu lets trainees force the failure modes that actually bite in production (4xx, 5xx, timeouts, offline, denied permissions, declined IAP, expired tokens) without flaky backends.

## [May 11 - May 17, 2026](/content/2026/19/README.md)

### Software / API Testing

*   [KushoAI](https://kusho.ai/) - AI-native platform for API contract testing, end-to-end testing, UI testing, and continuous security scanning, with self-healing tests that automatically adapt to code changes in CI/CD.

### Software / AI & LLM Testing

*   [Evaliphy (⭐18)](https://github.com/evaliphy/evaliphy) - Test your AI system end-to-end with Evaliphy. It uses a Playwright-style testing approach and generates HTML reports.

### Software / Visual Testing

*   [Lastest](https://lastest.cloud) - Visual regression testing for Playwright with AI flake triage and baseline review.

## [Apr 27 - May 03, 2026](/content/2026/17/README.md)

### Software / AI & LLM Testing

*   [AgentSkeptic (⭐0)](https://github.com/jwekavanagh/agentskeptic) - Verifies AI/agent workflows by checking database state after execution, comparing expected vs observed outcomes with read-only SQL.

### Software / Service Virtualization

*   [fakecloud (⭐817)](https://github.com/faiscadev/fakecloud) - Free, open-source local AWS cloud emulator for integration tests, with 23 services at 100% conformance and first-party test-assertion SDKs in 6 languages.

## [Apr 20 - Apr 26, 2026](/content/2026/16/README.md)

### Software / Accessibility & Usability Testing

*   [VertaaUX CLI (⭐0)](https://github.com/VertaaUX/cli) - UX, accessibility, and conversion audits from the terminal and CI, with score-based quality gates and PR regression detection.

## [Mar 30 - Apr 05, 2026](/content/2026/13/README.md)

### Software / A/B Testing

*   [Kirro](https://kirro.io) - A/B testing tool with visual editor, Bayesian statistics, and GA4 conversion tracking.

## [Mar 23 - Mar 29, 2026](/content/2026/12/README.md)

### Software / API Testing

*   [API Status Check](https://apistatuscheck.com) - Real-time status monitoring dashboard for 188+ third-party APIs (OpenAI, Stripe, AWS, GitHub, etc.) with response time tracking and free alert tiers.

### Software / UI & End-to-End Testing

*   [Polarity](https://www.polarity.so) - Full visual and desktop environments showcasing complete E2E testing for all UI/UX features. Generated you Playwright, Cypress, and other code for you as the test runs.

### Software / Service Virtualization

*   [ApiNotes](https://apinotes.io/mock-server) - Drop your OpenAPI spec and get a fully functional mock API server instantly. Export to Bruno API client or test directly.

### Software / Test Management

*   [skipper (⭐3)](https://github.com/get-skipper/skipper) - Real-time test execution control via Google Spreadsheet, enabling instant toggle without code changes.

## [Mar 16 - Mar 22, 2026](/content/2026/11/README.md)

### Software / Test Automation Frameworks

*   [ai-natural-language-tests (⭐32)](https://github.com/aiqualitylab/ai-natural-language-tests) - Generates Cypress and Playwright E2E tests from natural language requirements using LangGraph, ChromaDB, and multi-provider LLM support.
*   [OpenTester (⭐29)](https://github.com/kznr02/OpenTester) - MCP-First Testing Framework: AI Agents Can Now Test Like Humans

## [Mar 09 - Mar 15, 2026](/content/2026/10/README.md)

### Software / Browser Extensions & Utilities

*   [Anchor Browser](https://anchorbrowser.io) - Cloud browser infrastructure with built-in stealth and proxy rotation for automated testing at scale

## [Mar 02 - Mar 08, 2026](/content/2026/9/README.md)

### Software / Service Virtualization

*   [mockd (⭐172)](https://github.com/getmockd/mockd) - Open-source multi-protocol mock server supporting HTTP, gRPC, GraphQL, WebSocket, MQTT, and SOAP with chaos engineering and proxy recording.

### Software / Accessibility & Usability Testing

*   [RatedWithAI](https://ratedwithai.com) - AI-powered website accessibility scanner that checks for ADA and WCAG 2.2 compliance with instant actionable audits.
*   [WAVE](https://wave.webaim.org/) - Suite of evaluation tools that helps authors make their web content more accessible to individuals with disabilities.

### Blogs / Property-Based Testing & Fuzzing

*   [And others (⭐119)](https://github.com/ChristoWolf/awesome-testing-blogs)

## [Feb 23 - Mar 01, 2026](/content/2026/8/README.md)

### Software / API Testing

*   [Webhook Debugger (⭐18)](https://github.com/brancogao/webhook-debugger) - Open-source, self-hosted webhook inspector with signature verification support.

### Software / Visual Testing

*   [Sherlo (⭐84)](https://github.com/sherlo-io/sherlo) - Visual testing platform for React Native Storybook. Captures screenshots on iOS and Android simulators in the cloud and detects visual changes automatically.

### Suggested Awesome Lists / Useful References

*   [Awesome Performance Engineering (⭐46)](https://github.com/be-next/awesome-performance-engineering) - A curated collection of tools and resources for performance engineering, covering observability and performance testing.

## [Feb 16 - Feb 22, 2026](/content/2026/7/README.md)

### Software / AI & LLM Testing

*   [voicetest (⭐42)](https://github.com/voicetestdev/voicetest) - Open-source test harness for voice AI agents supporting Retell, VAPI, LiveKit, and Bland with autonomous simulations and LLM-based evaluation.

### Software / Visual Testing

*   [SmartUI by TestMu AI (formerly LambdaTest)](https://www.testmuai.com/visual-testing-tool/)- AI-Native Visual Testing Tool for Flawless UIs across browsers, apps, websites, and PDFs.

### Software / UI & End-to-End Testing

*   [flutter-skill (⭐417)](https://github.com/ai-dashboad/flutter-skill) - AI-powered E2E testing via MCP for Flutter, React Native, iOS, Android, Electron, Tauri, KMP, and .NET MAUI. Zero test code.
*   [TestMu AI (formerly LambdaTest)](https://www.testmuai.com) - Full-Stack Agentic AI Quality Engineering platform that empowers teams to test intelligently and ship faster.

### Newsletters / Property-Based Testing & Fuzzing

*   [Coding Jag](https://www.testmuai.com/newsletter) - Your weekly dose of the latest in AI, Testing, Development, CI/CD, and Automation—keeping you ahead of the curve.

## [Feb 09 - Feb 15, 2026](/content/2026/6/README.md)

### Software / API Testing

*   [Webhook Debugger & Logger](https://apify.com/ar27111994/webhook-debugger-logger) - Enterprise-grade tool for testing, debugging, and logging incoming webhooks in real-time.

### Software / Security Testing

*   [BurpSuite](https://portswigger.net/burp/communitydownload) - Intercept API and Reply with changes in realtime with according api manipulations.
*   [Nuclei Scanner (⭐34k)](https://github.com/projectdiscovery/nuclei) - nuclei is automated scanner for common vulnerability finding on site.

## [Dec 29 - Jan 04, 2025](/content/2025/52/README.md)

### Software / AI & LLM Testing

*   [promptfoo (⭐29k)](https://github.com/promptfoo/promptfoo) - Open-source framework for testing and red teaming LLM applications. Compare prompts, test RAG architectures, run multi-turn adversarial attacks, and catch security vulnerabilities with CI/CD integration.

### Software / UI & End-to-End Testing

*   [DeviceLab](https://devicelab.dev) - Private device lab infrastructure for mobile testing. Connect your own iOS/Android devices and run Appium, Maestro, or XCUITest remotely via WebRTC. Zero-trust architecture keeps test data on your network.

## [Dec 08 - Dec 14, 2025](/content/2025/49/README.md)

### Software / UI & End-to-End Testing

*   [Keploy](https://keploy.io) – Open-source AI-powered end-to-end testing tool for APIs and microservices that auto-generates test cases and mocks from real traffic.

## [Dec 01 - Dec 07, 2025](/content/2025/48/README.md)

### Software / API Testing

*   [BitDive](https://bitdive.io/) - Zero-code API testing platform for Java/Kotlin. Captures deep runtime context (HTTP, SQL, methods), auto-generates mocks from real traffic, and enables Live Context Replay for E2E testing and debugging.

### Software / UI & End-to-End Testing

*   [Mocky Balboa](https://docs.mockybalboa.com/) - Mock server side network requests in your fullstack apps declaratively at runtime

## [Jul 21 - Jul 27, 2025](/content/2025/29/README.md)

### Software / API Testing

*   [SpecTest (⭐21)](https://github.com/justiceo/spectest) - Truly declarative API testing framework in Js, or plain JSON.

### Software / Visual Testing

*   [Happo](https://happo.io) - Cross-browser screenshot and visual regression testing service, integrates with tools like Storybook, Playwright, and Cypress.

## [May 12 - May 18, 2025](/content/2025/19/README.md)

### Software / API Testing

*   [Tests Coverage Tool (⭐11)](https://github.com/Nikita-Filonov/tests-coverage-tool) - Ultimate tool to measure gRPC service coverage from tests.
*   [Swagger Coverage Tool (⭐28)](https://github.com/Nikita-Filonov/swagger-coverage-tool) - The Swagger Coverage Tool is designed to measure API test coverage based on Swagger documentation. It provides automated tracking and reporting of test coverage for APIs, helping ensure that your endpoints and services are well-tested.

### Software / UI & End-to-End Testing

*   [UI Coverage Tool (⭐10)](https://github.com/Nikita-Filonov/ui-coverage-scenario-tool) - UI Coverage Tool is an innovative, no-overhead solution for tracking and visualizing UI test coverage — directly on your actual application, not static snapshots.

### Software / Performance & Load Testing

*   [Load Testing Hub Panel (⭐23)](https://github.com/Nikita-Filonov/load-testing-hub-panel) - Ultimate web UI for visualizing load test results

## [Feb 24 - Mar 02, 2025](/content/2025/8/README.md)

### Software / API Testing

*   [CORS Tester](https://cors-error.dev/cors-tester/) - A tool for developers and API testers to check if an API is CORS-enabled for a given domain and identify gaps.

### Software / Service Virtualization

*   [Beeceptor](https://beeceptor.com/) - Easy to use no-code mock servers for service virtualization. Rest, SOAP, GraphQL supported. Create an API mock server from OpenAPI Specification or Postman collection.
*   [WireMock (⭐7.5k)](https://github.com/wiremock/wiremock) - Open source HTTP mock engine written in Java. Embed in your test code, run as a standalone process, or deploy via Docker.

## [Jan 27 - Feb 02, 2025](/content/2025/4/README.md)

### Software / UI & End-to-End Testing

*   [Hyperbrowser](https://hyperbrowser.ai) - Scalable headless browser testing with built-in session recording.
*   [Hercules (⭐1.3k)](https://github.com/test-zeus-ai/testzeus-hercules) - Open-source end-to-end testing agent.

## [Dec 16 - Dec 22, 2024](/content/2024/51/README.md)

### Software / Visual Testing

*   [TestingBot](https://testingbot.com) - Supports automated, manual, and visual testing.

## [Oct 07 - Oct 13, 2024](/content/2024/41/README.md)

### Software / API Testing

*   [HttpMaster](https://www.httpmaster.net) - Professional software tool for HTTP testing and debugging.

## [Mar 11 - Mar 17, 2024](/content/2024/11/README.md)

### Software / Visual Testing

*   [GoodLooks (⭐52)](https://github.com/dashcamio/goodlooks) - AI-powered visual validation for Playwright tests.

## [Jan 15 - Jan 21, 2024](/content/2024/3/README.md)

### Software / UI & End-to-End Testing

*   [playwright-bdd (⭐856)](https://github.com/vitalets/playwright-bdd) - BDD-style Playwright testing.

## [Jan 08 - Jan 14, 2024](/content/2024/2/README.md)

### Software / UI & End-to-End Testing

*   [Ferrum (⭐2.1k)](https://github.com/rubycdp/ferrum) - Chrome automation via CDP with a high-level Ruby API.

## [Nov 06 - Nov 12, 2023](/content/2023/45/README.md)

### Software / Test Management

*   [Testomatio](https://testomat.io/) - Modern TCMS allowing sync of manual and automated tests.

## [Aug 21 - Aug 27, 2023](/content/2023/34/README.md)

### Software / UI & End-to-End Testing

*   [Octomind](https://github.com/OctoMind-dev) - AI-powered test case discovery and maintenance.

## [Jul 31 - Aug 06, 2023](/content/2023/31/README.md)

### Software / Web3 & Blockchain Testing

*   [Cannon](https://usecannon.com/) - Continuous configuration automation for Ethereum.

## [Feb 20 - Feb 26, 2023](/content/2023/8/README.md)

### Software / Visual Testing

*   [wopee.io](https://wopee.io/) - Autonomous visual regression testing platform.

## [Feb 13 - Feb 19, 2023](/content/2023/7/README.md)

### Software / Web3 & Blockchain Testing

*   [Dapp.tools](https://dapp.tools/) - Command-line tools and smart contract libraries for Ethereum.
*   [Ganache](https://trufflesuite.com/ganache/) - Personal Ethereum blockchain for running tests.
*   [Foundry (⭐11k)](https://github.com/foundry-rs/foundry) - Fast, modular toolkit for Ethereum development.
*   [Hardhat](https://hardhat.org/) - Ethereum development and testing environment.
*   [Truffle Suite](https://trufflesuite.com/) - Comprehensive smart contract development suite.
*   [Robot Framework Solidity Testing Toolkit (⭐13)](https://github.com/jg8481/Robot-Framework-Solidity-Testing-Toolkit) - Robot Framework integration for Solidity testing.

### Software / Test Automation Frameworks

*   [Robot Framework](https://robotframework.org/) - Generic open-source automation framework for testing and RPA.

## [Dec 19 - Dec 25, 2022](/content/2022/51/README.md)

### Software / API Testing

*   [RestQA (⭐93)](https://github.com/restqa/restqa) - REST API testing framework based on Gherkin.

### Training (Includes developer training for automation testers) / Property-Based Testing & Fuzzing

*   [BBST Testing Courses](https://bbst.courses/bbst-testingeducation-materials/) - The famous Black Box Software Testing (BBST) courses are university level courses on Software Test Foundations, Bug Reporting and Test Design. These materials have been creative commons licensed for use by anyone. Includes articles, slides and video lectures.

## [Jul 18 - Jul 24, 2022](/content/2022/29/README.md)

### Software / Test Data Management

*   [test-each (⭐118)](https://github.com/ehmicky/test-each) - Data-driven testing framework.

## [Jun 20 - Jun 26, 2022](/content/2022/25/README.md)

### Software / Test Data Management

*   [Touca (⭐510)](https://github.com/trytouca/trytouca) - Continuous regression testing for behavioral and performance comparisons.

## [Jun 06 - Jun 12, 2022](/content/2022/23/README.md)

### Software / UI & End-to-End Testing

*   [BugBug](https://bugbug.io) - No-code test automation tool for web applications.

## [Feb 21 - Feb 27, 2022](/content/2022/8/README.md)

### Software / API Testing

*   [Keploy (⭐20k)](https://github.com/keploy/keploy) - API Testing Platform that automatically generates unit test cases along with dependency mocks.

## [Nov 22 - Nov 28, 2021](/content/2021/47/README.md)

### Books / Property-Based Testing & Fuzzing

*   [Effective Software Testing](https://www.manning.com/books/effective-software-testing) - A hands-on guide for developers on how to create high quality tests in a systematic and effective way.

## [Oct 25 - Oct 31, 2021](/content/2021/43/README.md)

### Books / Property-Based Testing & Fuzzing

*   [The Art of Unit Testing, Third Edition](https://www.manning.com/books/the-art-of-unit-testing-third-edition) - A book that guides you step by step from your first simple unit tests to building complete test sets that are maintainable, readable, and trustworthy.
*   [Testing Web APIs](https://www.manning.com/books/testing-web-apis) - Guarantee the quality and consistency of your web APIs by implementing an automated testing process.

## [Aug 23 - Aug 29, 2021](/content/2021/34/README.md)

### Software / Service Virtualization

*   [DeepfakeHTTP (⭐523)](https://github.com/xnbox/DeepfakeHTTP) - Web server using HTTP dumps as a response source for API simulation.

## [Jun 28 - Jul 04, 2021](/content/2021/26/README.md)

### Software / Browser Extensions & Utilities

*   [Requestly](https://requestly.io/) - A lightweight proxy to intercept and modify network requests.

## [Jun 07 - Jun 13, 2021](/content/2021/23/README.md)

### Software / Test Data Management

*   [Synth (⭐1.5k)](https://github.com/getsynth/synth) - Open-source test data generator.

## [Apr 05 - Apr 11, 2021](/content/2021/14/README.md)

### Blogs / Property-Based Testing & Fuzzing

*   [Automation Panda](https://automationpanda.com/)

## [Dec 14 - Dec 20, 2020](/content/2020/50/README.md)

### QA and Testing Road Map / Useful References

*   [How to start QA and Testing career (⭐2.2k)](https://github.com/fityanos/Quality-Assurance-Road-Map) - A wide and rich list of strategies, topics, and skills that you need to start a career in software testing and automation.

## [Dec 07 - Dec 13, 2020](/content/2020/49/README.md)

### Newsletters / Property-Based Testing & Fuzzing

*   [Software Testing Weekly](https://softwaretestingweekly.com/) - A curated round-up of the best software testing news and tools published every Friday.

## [Oct 19 - Oct 25, 2020](/content/2020/42/README.md)

### Blogs / Property-Based Testing & Fuzzing

*   [Softwaretester Blog](https://www.softwaretester.blog/)

## [May 18 - May 24, 2020](/content/2020/20/README.md)

### Books / Property-Based Testing & Fuzzing

*   [Testing JavaScript Applications](https://www.manning.com/books/testing-javascript-applications) - A book about JavaScript testing tools and techniques for developers.

## [May 04 - May 10, 2020](/content/2020/18/README.md)

### Books / Property-Based Testing & Fuzzing

*   [Chaos Engineering: Crash test your applications](https://www.manning.com/books/chaos-engineering) - A book on how to design and execute controlled software failure experiments.

## [Apr 13 - Apr 19, 2020](/content/2020/15/README.md)

### Suggested Awesome Lists / Useful References

*   [How They Test (⭐6.9k)](https://github.com/abhivaikar/howtheytest) - A curated collection of public resources from tech companies on how they test their software and build a quality culture

## [Dec 30 - Jan 05, 2019](/content/2019/52/README.md)

### Software / UI & End-to-End Testing

*   [QA Wolf (⭐3.5k)](https://github.com/qawolf/qawolf) - Node.js library for creating browser tests faster.

### Software / Test Management

*   [Kiwi TCMS (⭐1.3k)](https://github.com/kiwitcms/Kiwi) - Open-source test case management.

### Software / Screen Recording & Session Replays

*   [Captura (⭐11k)](https://github.com/MathewSachin/Captura) - Open-source video recording tool.

## [Nov 25 - Dec 01, 2019](/content/2019/47/README.md)

### Blogs / Property-Based Testing & Fuzzing

*   [Nikita Sobolev](https://sobolevn.me/)

## [Oct 28 - Nov 03, 2019](/content/2019/43/README.md)

### Suggested Awesome Lists / Useful References

*   [Awesome JMeter (⭐812)](https://github.com/aliesbelik/awesome-jmeter) - A curated collection of resources around Apache JMeter.

## [Oct 21 - Oct 27, 2019](/content/2019/42/README.md)

### Software / UI & End-to-End Testing

*   [Courgette](https://courgette-testing.com) - Declarative BDD UI testing with Gherkin.

## [Jul 15 - Jul 21, 2019](/content/2019/28/README.md)

### Software / Visual Testing

*   [recheck-web (⭐267)](https://github.com/retest/recheck-web) - Change comparison tool with Golden Masters and "unbreakable Selenium" tests.

### Software / Browser Extensions & Utilities

*   [Check All](https://chrispederick.com/work/web-developer/) - Provides a "Select All" function where missing.

## [Apr 15 - Apr 21, 2019](/content/2019/15/README.md)

### Suggested Awesome Lists / Useful References

*   [Awesome Cucumber (⭐46)](https://github.com/virajkulkarni14/awesome-cucumber) - A (relatively-newer) curated list of awesome Cucumber and Gherkin-related resources.

## [Jan 21 - Jan 27, 2019](/content/2019/3/README.md)

### Software / Visual Testing

*   [Fluxguard](https://fluxguard.com) - Screenshot pixel and DOM change comparisons.

## [Jan 14 - Jan 20, 2019](/content/2019/2/README.md)

### Others / Useful References

*   [Software Testing Interview Tool (⭐53)](https://github.com/TheJambo/ToDoInterviewTest) - A very buggy To Do List to facilitate face to face interviews.

## [Jul 30 - Aug 05, 2018](/content/2018/31/README.md)

### Software / Test Management

*   [TestLink (⭐1.6k)](https://github.com/TestLinkOpenSourceTRMS/testlink-code) - Open-source test case management system.

### Books / Property-Based Testing & Fuzzing

*   [The Scrum Field Guide, Agile advice for your first year and beyond](https://amzn.to/2OERKEm) - Why you might want to move your company to Agile and great practical advice on how to do it.
*   [Agile Testing: A Practical Guide](https://amzn.to/2n1K2aG) - A how to guide for those looking to transition to an Agile as a tester and also how the authors work on their Agile teams.
*   [Explore It!: Reduce Risk and Increase Confidence with Exploratory Testing](https://amzn.to/2n8axLn) - A very good book on structuring Exploratory Testing and designing tests.
*   [Don't Make Me Think: A Common Sense Approach to Web Usability](https://amzn.to/2naYmhf) - An incredibly useful book for usability testing.
*   [Lessons Learned in Software Testing](https://amzn.to/2LTjM01) - One of the best books on Software Testing, broken into bite size lessons that are as applicable now as when it was published.
*   [UI is Communication](https://amzn.to/2vbiALY) - How to make intuitive User Interfaces (UI and Usability Testing).
*   [Thinking, Fast and Slow](https://amzn.to/2vcjasX) - About how we make decisions and how to run experiments (experiments == tests).

## [Jun 04 - Jun 10, 2018](/content/2018/23/README.md)

### Blogs / Property-Based Testing & Fuzzing

*   [Janet Gregory](http://janetgregory.ca/blog/)

## [Jan 08 - Jan 14, 2018](/content/2018/2/README.md)

### Software / Mind Mapping & Documentation

*   [Xmind](http://www.xmind.net/) - Mind mapping tool for documenting test cases and strategies.

## [Nov 27 - Dec 03, 2017](/content/2017/48/README.md)

### Suggested Awesome Lists / Useful References

*   [Awesome Software Quality (⭐2.3k)](https://github.com/ligurio/awesome-software-quality) - A list of free software testing and verification resources.

## [Nov 13 - Nov 19, 2017](/content/2017/46/README.md)

### Others / Useful References

*   [Software Testing Conferences](http://testingconferences.org/) - A list of software testing conferences and workshops.

## [Feb 13 - Feb 19, 2017](/content/2017/7/README.md)

### Suggested Awesome Lists / Useful References

*   [Learn to Code (⭐5k)](https://github.com/karlhorky/learn-to-program) - Learning to code, for those looking to make the move to automation

## [Jan 23 - Jan 29, 2017](/content/2017/4/README.md)

### Software / Browser Extensions & Utilities

*   [Bug Magnet](https://chrome.google.com/webstore/detail/bug-magnet/efhedldbjahpgjcneebmbolkalbhckfi) - Field-based value suggestions for form testing.

### Suggested Awesome Lists / Must Read

*   [Falsehoods (⭐28k)](https://github.com/kdeldycke/awesome-falsehood) - A funny and educational list of why nothing in Software Development is ever easy. Think you can store a marriage in a DB?
*   [Naughty Strings (⭐48k)](https://github.com/minimaxir/big-list-of-naughty-strings) - This is the famous list of Naughty Strings. If you're doing some field validation, look no further for inspiration.
*   [Unicode (⭐988)](https://github.com/jagracey/Awesome-Unicode) - A great resource for learning how unicode works and the issues it can cause.

### Suggested Awesome Lists / Useful References

*   [The Original (⭐562k)](https://github.com/sindresorhus/awesome) - The awesome list of awesome lists.
*   [Application Security (⭐7.2k)](https://github.com/paragonie/awesome-appsec) - Incredibly extensive, but you'll find something to fit the bill.
*   [Selenium (⭐1.1k)](https://github.com/christian-bromann/awesome-selenium) - Better than searching Google if you know what you want.
*   [Security (⭐15k)](https://github.com/sbilly/awesome-security) - This is mostly focused on Infrastructure, but if you're testing a series of systems, this is very useful.

## [Jan 02 - Jan 08, 2017](/content/2017/1/README.md)

### Software / Security Testing

*   [BeEF](http://beefproject.com/) - Manipulate the browser by exploiting any XSS vulnerabilities you find.

## [Dec 19 - Dec 25, 2016](/content/2016/51/README.md)

### Software / Security Testing

*   [OWASP ZAP (⭐17k)](https://github.com/zaproxy/zaproxy) - Intercepting proxy for HTTP traffic manipulation, security scanning, and exploitation.

### Software / Browser Extensions & Utilities

*   [Full Page Screenshot](https://chrome.google.com/webstore/detail/full-page-screen-capture/fdpohaocaechififmbbbbbknoalclacl) - Capture full-page screenshots.
*   [Form Filler](https://chrome.google.com/webstore/detail/form-filler/bnjjngeaknajbdcgpfkgnonkmififhfo) - Auto-fill large forms with dummy data.
*   [ProxySwitcher](https://chrome.google.com/webstore/detail/proxy-switcher-manager/onnfghpihccifgojkpnnncpagjcdbjod) - Easy proxy switching for test/prod environments.

### Software / Accessibility & Usability Testing

*   [Colour Blindness Simulator](https://altreus.github.io/colourblind/) - Simulate different types of color blindness.

### Software / Performance & Load Testing

*   [Yslow](http://yslow.org/) - Analyze web page performance based on Yahoo!'s rules.

### Training (Includes developer training for automation testers) / Property-Based Testing & Fuzzing

*   [Coursera](https://www.coursera.org/) - Online courses from top universities.
*   [Cybrary](https://www.cybrary.it/) - Online free security training.

### Others / Useful References

*   [Testers Rage Playlist](https://play.spotify.com/user/sanchezni/playlist/5yzT0HrymwEeO8ckqgkPiW) - A collaborative playlist from testers for when the red mist descends.