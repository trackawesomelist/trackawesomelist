# Awesome Go Overview

Structured collection of Go frameworks, libraries, tools, and resources. Automatically maintained and up-to-date with metadata, filtering, and comprehensive categorization.

[🏠 Home](/README.md) · [🔥 Feed](https://www.trackawesomelist.com/abordage/awesome-go/rss.xml) · [📮 Subscribe](https://trackawesomelist.us17.list-manage.com/subscribe?u=d2f0117aa829c83a63ec63c2f&id=36a103854c) · [❤️  Sponsor](https://github.com/sponsors/theowenyoung) · [😺 abordage/awesome-go](https://github.com/abordage/awesome-go) · ⭐ 6 · 🏷️ Programming Languages

[ [Daily](/content/abordage/awesome-go/README.md) / [Weekly](/content/abordage/awesome-go/week/README.md) / Overview ]

---

# Awesome Go

![Awesome](https://raw.githubusercontent.com/abordage/schemas/main/badges/awesome.svg)
[![Last update](https://img.shields.io/github/last-commit/abordage/awesome-go?label=last%20update)](https://github.com/abordage/awesome-go/blob/main/README.md/README.md)
![Repositories](https://img.shields.io/badge/repositories-1,128-06b6d4)
[![Contributors](https://img.shields.io/github/contributors/abordage/awesome-go?color=blue)](https://github.com/abordage/awesome-go/graphs/contributors)
![Total Stars](https://img.shields.io/badge/total%20stars-6,515,555-gold)
[![License](https://img.shields.io/github/license/abordage/awesome-go)](https://github.com/abordage/awesome-go/blob/main/README.md/LICENSE)

**Automated. Curated. Ranked.**

Go libraries, tools, and applications from the community. This awesome list is automatically maintained with daily GitHub API updates. Projects are re-ranked daily based on current activity metrics.

**Daily process:** Merge community PRs → Scan repos → Filter stale projects → Recalculate scores → Rebuild list

*   [AI & Machine Learning](#ai--machine-learning)
    *   [AI APIs](#ai--machine-learning--ai-apis)
    *   [Artificial Intelligence](#ai--machine-learning--artificial-intelligence)
    *   [Machine Learning](#ai--machine-learning--machine-learning)
*   [Audio & Video](#audio--video)
    *   [Audio](#audio--video--audio)
    *   [Images](#audio--video--images)
    *   [Video](#audio--video--video)
*   [Auth](#auth)
    *   [Authentication](#auth--authentication)
    *   [Authorization](#auth--authorization)
*   [Bots & Chat](#bots--chat)
    *   [Bot Frameworks](#bots--chat--bot-frameworks)
    *   [Chat APIs](#bots--chat--chat-apis)
*   [CLI & Terminal](#cli--terminal)
    *   [Advanced Console UIs](#cli--terminal--advanced-console-uis)
    *   [Standard CLI](#cli--terminal--standard-cli)
*   [Concurrency](#concurrency)
    *   [Actor Model](#concurrency--actor-model)
    *   [Goroutines](#concurrency--goroutines)
    *   [Stream Processing](#concurrency--stream-processing)
*   [Configuration](#configuration)
*   [Data Formats](#data-formats)
    *   [JSON](#data-formats--json)
    *   [Serialization](#data-formats--serialization)
    *   [XML](#data-formats--xml)
*   [Data Structures](#data-structures)
    *   [Bit-packing and Compression](#data-structures--bit-packing-and-compression)
    *   [Bloom and Cuckoo Filters](#data-structures--bloom-and-cuckoo-filters)
    *   [Maps](#data-structures--maps)
    *   [Miscellaneous](#data-structures--miscellaneous)
    *   [Queues](#data-structures--queues)
*   [Databases](#databases)
    *   [Caches](#databases--caches)
    *   [Database Schema Migration](#databases--database-schema-migration)
    *   [Database Tools](#databases--database-tools)
    *   [Databases Implemented in Go](#databases--databases-implemented-in-go)
    *   [Distributed Storage](#databases--distributed-storage)
    *   [Interfaces to Multiple Backends](#databases--interfaces-to-multiple-backends)
    *   [NoSQL Database Drivers](#databases--nosql-database-drivers)
    *   [ORM](#databases--orm)
    *   [Query Language](#databases--query-language)
    *   [Relational Database Drivers](#databases--relational-database-drivers)
    *   [SQL Query Builders](#databases--sql-query-builders)
    *   [Search and Analytic Databases](#databases--search-and-analytic-databases)
*   [DevOps & Build](#devops--build)
    *   [Backup](#devops--build--backup)
    *   [Build Automation](#devops--build--build-automation)
    *   [CI/CD](#devops--build--cicd)
    *   [Containers](#devops--build--containers)
    *   [DevOps Utilities](#devops--build--devops-utilities)
    *   [Infrastructure](#devops--build--infrastructure)
    *   [Kubernetes](#devops--build--kubernetes)
    *   [Load Testing](#devops--build--load-testing)
*   [Email](#email)
*   [Finance & Blockchain](#finance--blockchain)
    *   [Blockchain](#finance--blockchain--blockchain)
    *   [Financial](#finance--blockchain--financial)
    *   [Payment APIs](#finance--blockchain--payment-apis)
*   [GUI & Desktop](#gui--desktop)
    *   [GUI](#gui--desktop--gui)
    *   [Windows](#gui--desktop--windows)
*   [Game Development](#game-development)
    *   [Game Engines](#game-development--game-engines)
    *   [OpenGL](#game-development--opengl)
*   [Geospatial](#geospatial)
*   [Go Tooling](#go-tooling)
    *   [Compilers](#go-tooling--compilers)
    *   [Editor Plugins](#go-tooling--editor-plugins)
    *   [Generate Tools](#go-tooling--generate-tools)
    *   [Go Tools](#go-tooling--go-tools)
*   [Hardware & IoT](#hardware--iot)
    *   [Hardware](#hardware--iot--hardware)
    *   [IoT](#hardware--iot--iot)
*   [Networking](#networking)
    *   [Consensus](#networking--consensus)
    *   [DNS](#networking--dns)
    *   [Distributed Utilities](#networking--distributed-utilities)
    *   [HTTP & Proxy](#networking--http--proxy)
    *   [HTTP Clients](#networking--http-clients)
    *   [Servers](#networking--servers)
    *   [Network Utilities](#networking--network-utilities)
    *   [P2P & Torrent](#networking--p2p--torrent)
    *   [Protocols](#networking--protocols)
    *   [RPC](#networking--rpc)
    *   [SSH & SFTP](#networking--ssh--sftp)
    *   [TCP/UDP Frameworks](#networking--tcpudp-frameworks)
    *   [VPN & Tunneling](#networking--vpn--tunneling)
*   [Queues & Pub/Sub](#queues--pubsub)
    *   [Brokers](#queues--pubsub--brokers)
    *   [Clients & Libraries](#queues--pubsub--clients--libraries)
*   [Science](#science)
*   [Scripting](#scripting)
    *   [Embeddable Languages](#scripting--embeddable-languages)
    *   [Code Generators](#scripting--code-generators)
*   [Security](#security)
    *   [Certificates](#security--certificates)
    *   [Cryptography](#security--cryptography)
    *   [WAF & Protection](#security--waf--protection)
    *   [Zero Trust](#security--zero-trust)
*   [Testing & Quality](#testing--quality)
    *   [Benchmarks](#testing--quality--benchmarks)
    *   [Code Analysis](#testing--quality--code-analysis)
    *   [Mock](#testing--quality--mock)
    *   [Performance](#testing--quality--performance)
    *   [Browser Automation](#testing--quality--browser-automation)
    *   [Testing Frameworks](#testing--quality--testing-frameworks)
    *   [Testing Utilities](#testing--quality--testing-utilities)
    *   [Validation](#testing--quality--validation)
*   [Text & NLP](#text--nlp)
    *   [Formatters](#text--nlp--formatters)
    *   [Markup Languages](#text--nlp--markup-languages)
    *   [Miscellaneous](#text--nlp--miscellaneous)
    *   [Morphological Analyzers](#text--nlp--morphological-analyzers)
    *   [Parsers/Encoders/Decoders](#text--nlp--parsersencodersdecoders)
    *   [Scrapers](#text--nlp--scrapers)
    *   [Text Analysis](#text--nlp--text-analysis)
    *   [Tokenizers](#text--nlp--tokenizers)
    *   [Translation](#text--nlp--translation)
*   [Third-party APIs](#third-party-apis)
    *   [Cloud Provider APIs](#third-party-apis--cloud-provider-apis)
    *   [Other APIs](#third-party-apis--other-apis)
    *   [Productivity APIs](#third-party-apis--productivity-apis)
*   [Utilities](#utilities)
    *   [Build & Release](#utilities--build--release)
    *   [CLI Tools](#utilities--cli-tools)
    *   [Data Conversion](#utilities--data-conversion)
    *   [Database Extensions](#utilities--database-extensions)
    *   [Date and Time](#utilities--date-and-time)
    *   [Dependency Injection](#utilities--dependency-injection)
    *   [Error Handling](#utilities--error-handling)
    *   [File Handling](#utilities--file-handling)
    *   [Forms](#utilities--forms)
    *   [Functional](#utilities--functional)
    *   [General](#utilities--general)
    *   [Logging](#utilities--logging)
    *   [Networking Utils](#utilities--networking-utils)
    *   [Project Layout](#utilities--project-layout)
    *   [Resilience & Retry](#utilities--resilience--retry)
    *   [Strings](#utilities--strings)
    *   [System & Process](#utilities--system--process)
    *   [UUID](#utilities--uuid)
*   [Version Control & Packages](#version-control--packages)
    *   [Git APIs](#version-control--packages--git-apis)
    *   [Package Management](#version-control--packages--package-management)
    *   [Version Control](#version-control--packages--version-control)
*   [Web Development](#web-development)
    *   [Microservices](#web-development--microservices)
    *   [Middlewares](#web-development--middlewares)
    *   [Routers](#web-development--routers)
    *   [Template Engines](#web-development--template-engines)
    *   [Web Frameworks](#web-development--web-frameworks)
    *   [WebAssembly](#web-development--webassembly)
*   [Workflow & Scheduling](#workflow--scheduling)
    *   [Job Scheduler](#workflow--scheduling--job-scheduler)
    *   [Workflow Frameworks](#workflow--scheduling--workflow-frameworks)

## AI & Machine Learning

<a id="ai--machine-learning--ai-apis"></a>
**AI APIs**

*   [sashabaranov/go-openai (⭐11k)](https://github.com/sashabaranov/go-openai) — OpenAI API client for Go ☆`10,814`
*   [wit-ai/wit-go (⭐170)](https://github.com/wit-ai/wit-go) — Go client for wit.ai HTTP API ☆`170`

<a id="ai--machine-learning--artificial-intelligence"></a>
**Artificial Intelligence**

*   [ollama/ollama (⭐188k)](https://github.com/ollama/ollama) — Run LLMs locally ☆`189,307`
*   [mudler/LocalAI (⭐51k)](https://github.com/mudler/LocalAI) — Local OpenAI alternative ☆`50,719`
*   [maximhq/bifrost (⭐10k)](https://github.com/maximhq/bifrost) — Fastest LLM gateway for Go ☆`10,226`
*   [tmc/langchaingo (⭐9.8k)](https://github.com/tmc/langchaingo) — LangChain for Go, the easiest way to write LLM-based programs in Go ☆`9,810`
*   [philippgille/chromem-go (⭐1.1k)](https://github.com/philippgille/chromem-go) — Embeddable vector database for Go ☆`1,077`
*   [universal-tool-calling-protocol/go-utcp (⭐137)](https://github.com/universal-tool-calling-protocol/go-utcp) — Official Go implementation of the UTCP ☆`139`
*   [presbrey/ollamafarm (⭐103)](https://github.com/presbrey/ollamafarm) — Manage multiple Ollama instances ☆`103`

<a id="ai--machine-learning--machine-learning"></a>
**Machine Learning**

*   [gomlx/gomlx (⭐1.7k)](https://github.com/gomlx/gomlx) — GoMLX: An Accelerated Machine Learning Framework For Go ☆`1,705`
*   [jbrukh/bayesian (⭐817)](https://github.com/jbrukh/bayesian) — Naive Bayesian Classification for Golang. ☆`816`
*   [knights-analytics/hugot (⭐668)](https://github.com/knights-analytics/hugot) — Onnx transformer pipelines in Golang ☆`668`
*   [patrikeh/go-deep (⭐555)](https://github.com/patrikeh/go-deep) — Artificial Neural Network ☆`555`

## Audio & Video

<a id="audio--video--audio"></a>
**Audio**

*   [ebitengine/oto (⭐2k)](https://github.com/ebitengine/oto) — A low-level library to play sound on multiple platforms ☆`1,991`
*   [gordonklaus/portaudio (⭐845)](https://github.com/gordonklaus/portaudio) — Go bindings for the PortAudio audio I/O library ☆`846`
*   [gen2brain/malgo (⭐440)](https://github.com/gen2brain/malgo) — Mini audio library ☆`441`
*   [mewkiz/flac (⭐366)](https://github.com/mewkiz/flac) — Package flac provides access to FLAC (Free Lossless Audio Codec) streams. ☆`368`
*   [tosone/minimp3 (⭐135)](https://github.com/tosone/minimp3) — Decode mp3 ☆`135`

<a id="audio--video--images"></a>
**Images**

*   [hybridgroup/gocv (⭐7.5k)](https://github.com/hybridgroup/gocv) — Computer vision with OpenCV 4 ☆`7,522`
*   [anthonynsimon/bild (⭐4.2k)](https://github.com/anthonynsimon/bild) — Image processing algorithms in pure Go ☆`4,223`
*   [cshum/imagor (⭐4.1k)](https://github.com/cshum/imagor) — Fast, secure image processing server and Go library, using libvips ☆`4,071`
*   [thoas/picfit (⭐2.3k)](https://github.com/thoas/picfit) — An image resizing server written in Go ☆`2,340`
*   [gographics/imagick (⭐1.9k)](https://github.com/gographics/imagick) — Go binding to ImageMagick's MagickWand C API ☆`1,878`
*   [tdewolff/canvas (⭐1.8k)](https://github.com/tdewolff/canvas) — Vector graphics in Go ☆`1,851`
*   [davidbyttow/govips (⭐1.7k)](https://github.com/davidbyttow/govips) — A lightning fast image processing and resizing library for Go ☆`1,684`
*   [yeqown/go-qrcode (⭐869)](https://github.com/yeqown/go-qrcode) — Customizable QR code generator ☆`869`
*   [HugoSmits86/nativewebp (⭐461)](https://github.com/HugoSmits86/nativewebp) — Native webp encoder for Go ☆`461`
*   [auyer/steganography (⭐354)](https://github.com/auyer/steganography) — LSB steganography in pure Go ☆`353`
*   [kolesa-team/go-webp (⭐318)](https://github.com/kolesa-team/go-webp) — Pure Go WebP encoder and decoder: lossy, lossless and alpha ☆`320`
*   [qmuntal/gltf (⭐290)](https://github.com/qmuntal/gltf) — Go library for encoding glTF 2.0 files ☆`290`
*   [Pixboost/transformimgs (⭐293)](https://github.com/Pixboost/transformimgs) — Open source image CDN. ☆`293`
*   [ungerik/go-cairo (⭐152)](https://github.com/ungerik/go-cairo) — Go binding for the cairo graphics library ☆`152`
*   [aofei/cameron (⭐131)](https://github.com/aofei/cameron) — An avatar generator for Go. ☆`131`
*   [piglig/go-qr (⭐72)](https://github.com/piglig/go-qr) — Zero-dependency QR Code generator and decoder for Go ☆`71`

<a id="audio--video--video"></a>
**Video**

*   [asticode/go-astiav (⭐751)](https://github.com/asticode/go-astiav) — Golang ffmpeg and libav C bindings ☆`752`
*   [asticode/go-astisub (⭐728)](https://github.com/asticode/go-astisub) — Manipulate subtitles in Go ☆`728`
*   [Eyevinn/mp4ff (⭐671)](https://github.com/Eyevinn/mp4ff) — MP4/ISOBMFF tools and library ☆`670`
*   [asticode/go-astits (⭐619)](https://github.com/asticode/go-astits) — Demux and mux MPEG Transport Streams (.ts) natively in GO ☆`619`
*   [adrg/libvlc-go (⭐509)](https://github.com/adrg/libvlc-go) — Go bindings for libVLC ☆`509`
*   [Eyevinn/hls-m3u8 (⭐75)](https://github.com/Eyevinn/hls-m3u8) — HLS m3u8 library in Go ☆`74`
*   [jonoton/scout (⭐30)](https://github.com/jonoton/scout) — Video surveillance with motion detection ☆`30`
*   [unki2aut/go-mpd (⭐32)](https://github.com/unki2aut/go-mpd) — MPEG-DASH manifest library ☆`32`

## Auth

<a id="auth--authentication"></a>
**Authentication**

*   [ory/hydra (⭐18k)](https://github.com/ory/hydra) — OAuth2 and OpenID Connect server ☆`17,703`
*   [casdoor/casdoor (⭐15k)](https://github.com/casdoor/casdoor) — Identity and access management server ☆`15,035`
*   [golang-jwt/jwt (⭐9.3k)](https://github.com/golang-jwt/jwt) — Go implementation of JSON Web Tokens (JWT). ☆`9,286`
*   [markbates/goth (⭐6.6k)](https://github.com/markbates/goth) — Multi-provider authentication ☆`6,629`
*   [golang/oauth2 (⭐5.9k)](https://github.com/golang/oauth2) — Go OAuth2 ☆`5,910`
*   [aarondl/authboss (⭐4.2k)](https://github.com/aarondl/authboss) — The boss of http auth. ☆`4,203`
*   [alexedwards/scs (⭐2.6k)](https://github.com/alexedwards/scs) — HTTP Session Management for Go ☆`2,648`
*   [lestrrat-go/jwx (⭐2.4k)](https://github.com/lestrrat-go/jwx) — Complete JWx implementation ☆`2,450`
*   [openshift/osin (⭐1.9k)](https://github.com/openshift/osin) — Golang OAuth2 server library ☆`1,935`
*   [dghubble/gologin (⭐2k)](https://github.com/dghubble/gologin) — Go login handlers for authentication providers (OAuth1, OAuth2) ☆`1,957`
*   [zitadel/oidc (⭐1.9k)](https://github.com/zitadel/oidc) — OpenID Connect client and server ☆`1,930`
*   [go-jose/go-jose (⭐551)](https://github.com/go-jose/go-jose) — An implementation of JOSE standards (JWE, JWS, JWT) in Go ☆`554`
*   [abraithwaite/jeff (⭐270)](https://github.com/abraithwaite/jeff) — Jeff provides the simplest way to manage web sessions in Go. ☆`270`
*   [leodip/goiabada (⭐205)](https://github.com/leodip/goiabada) — Goiabada is an OAuth2 / OpenID Connect server written in Go. ☆`205`
*   [jellydator/sessionup (⭐131)](https://github.com/jellydator/sessionup) — Straightforward HTTP session management ☆`131`
*   [essentialkaos/branca (⭐100)](https://github.com/essentialkaos/branca) — Encrypted API tokens ☆`100`
*   [brianvoe/sjwt (⭐123)](https://github.com/brianvoe/sjwt) — Simple JWT Golang ☆`123`
*   [mengzhuo/cookiestxt (⭐23)](https://github.com/mengzhuo/cookiestxt) — cookiestxt implement parser of cookies txt format ☆`23`

<a id="auth--authorization"></a>
**Authorization**

*   [apache/casbin (⭐21k)](https://github.com/apache/casbin) — Authorization library for Go ☆`20,530`
*   [openfga/openfga (⭐6.2k)](https://github.com/openfga/openfga) — Fine-grained authorization server ☆`6,248`
*   [ory/keto (⭐5.4k)](https://github.com/ory/keto) — Customizable permission server ☆`5,427`
*   [cerbos/cerbos (⭐4.7k)](https://github.com/cerbos/cerbos) — Open core authorization layer ☆`4,679`

## Bots & Chat

<a id="bots--chat--bot-frameworks"></a>
**Bot Frameworks**

*   [tucnak/telebot (⭐4.7k)](https://github.com/tucnak/telebot) — Telebot is a Telegram bot framework in Go. ☆`4,657`
*   [go-telegram/bot (⭐1.9k)](https://github.com/go-telegram/bot) — Telegram Bot API Go framework ☆`1,898`
*   [mymmrac/telego (⭐1.1k)](https://github.com/mymmrac/telego) — Telegram Bot API library for Go ☆`1,083`
*   [diamondburned/arikawa (⭐609)](https://github.com/diamondburned/arikawa) — A Golang library and framework for the Discord API. ☆`610`
*   [NicoNex/echotron (⭐447)](https://github.com/NicoNex/echotron) — An elegant and concurrent library for the Telegram bot API in Go. ☆`447`
*   [gempir/go-twitch-irc (⭐405)](https://github.com/gempir/go-twitch-irc) — go irc client for twitch.tv ☆`405`
*   [innogames/slack-bot (⭐211)](https://github.com/innogames/slack-bot) — Slack bot for Jenkins, Jira, PRs ☆`211`
*   [mr-linch/go-tg (⭐136)](https://github.com/mr-linch/go-tg) — Telegram Bot API client ☆`137`
*   [onrik/micha (⭐35)](https://github.com/onrik/micha) — Client lib for Telegram bot api ☆`35`

<a id="bots--chat--chat-apis"></a>
**Chat APIs**

*   [bwmarrin/discordgo (⭐6k)](https://github.com/bwmarrin/discordgo) — (Golang) Go bindings for Discord ☆`5,998`
*   [slack-go/slack (⭐5k)](https://github.com/slack-go/slack) — Slack API in Go ☆`4,978`
*   [huandu/facebook (⭐1.5k)](https://github.com/huandu/facebook) — A Facebook Graph API SDK For Go. ☆`1,494`
*   [chyroc/lark (⭐476)](https://github.com/chyroc/lark) — Lark/Feishu Open API SDK ☆`476`
*   [go-lark/lark (⭐248)](https://github.com/go-lark/lark) — Feishu/Lark SDK for Go ☆`248`
*   [switchupcb/disgo (⭐116)](https://github.com/switchupcb/disgo) — Next-gen Discord API library ☆`116`

## CLI & Terminal

<a id="cli--terminal--advanced-console-uis"></a>
**Advanced Console UIs**

*   [charmbracelet/bubbletea (⭐46k)](https://github.com/charmbracelet/bubbletea) — A powerful little TUI framework ☆`46,054`
*   [antonmedv/fx (⭐21k)](https://github.com/antonmedv/fx) — Terminal JSON viewer & processor ☆`20,730`
*   [gizak/termui (⭐14k)](https://github.com/gizak/termui) — Golang terminal dashboard ☆`13,592`
*   [charmbracelet/lipgloss (⭐12k)](https://github.com/charmbracelet/lipgloss) — Style definitions for nice terminal layouts ☆`12,173`
*   [jroimartin/gocui (⭐11k)](https://github.com/jroimartin/gocui) — Minimalist Go package aimed at creating Console User Interfaces. ☆`10,624`
*   [charmbracelet/bubbles (⭐9.1k)](https://github.com/charmbracelet/bubbles) — TUI components for Bubble Tea ☆`9,094`
*   [pterm/pterm (⭐5.6k)](https://github.com/pterm/pterm) — Modern terminal output library ☆`5,571`
*   [c-bata/go-prompt (⭐5.5k)](https://github.com/c-bata/go-prompt) — Interactive prompts for Go ☆`5,498`
*   [schollz/progressbar (⭐4.7k)](https://github.com/schollz/progressbar) — Thread-safe progress bar ☆`4,704`
*   [guptarohit/asciigraph (⭐3.1k)](https://github.com/guptarohit/asciigraph) — ASCII line graphs in terminal ☆`3,108`
*   [mum4k/termdash (⭐3k)](https://github.com/mum4k/termdash) — Terminal-based dashboard ☆`3,049`
*   [briandowns/spinner (⭐2.5k)](https://github.com/briandowns/spinner) — Terminal spinner indicators ☆`2,534`
*   [vbauerster/mpb (⭐2.5k)](https://github.com/vbauerster/mpb) — Multi progress bar ☆`2,513`
*   [muesli/termenv (⭐2k)](https://github.com/muesli/termenv) — Terminal color support ☆`2,033`
*   [gookit/color (⭐1.6k)](https://github.com/gookit/color) — Terminal color rendering ☆`1,607`
*   [logrusorgru/aurora (⭐1.5k)](https://github.com/logrusorgru/aurora) — ANSI colors for Printf ☆`1,494`
*   [mattn/go-isatty (⭐925)](https://github.com/mattn/go-isatty) — Check if terminal is TTY ☆`927`
*   [mattn/go-colorable (⭐819)](https://github.com/mattn/go-colorable) — Colorable writer for Windows ☆`820`
*   [box-cli-maker/box-cli-maker (⭐668)](https://github.com/box-cli-maker/box-cli-maker) — Render highly customizable boxes in the terminal ☆`667`
*   [Evertras/bubble-table (⭐578)](https://github.com/Evertras/bubble-table) — Table component for Bubble Tea ☆`577`
*   [DMcP89/tinycare-tui (⭐22)](https://github.com/DMcP89/tinycare-tui) — TUI application written in GO inspired by tiny-care-terminal ☆`22`

<a id="cli--terminal--standard-cli"></a>
**Standard CLI**

*   [spf13/cobra (⭐45k)](https://github.com/spf13/cobra) — A Commander for modern Go CLI interactions ☆`44,968`
*   [urfave/cli (⭐24k)](https://github.com/urfave/cli) — Fast CLI framework for Go ☆`24,332`
*   [elves/elvish (⭐6.4k)](https://github.com/elves/elvish) — Scripting shell for Go ☆`6,403`
*   [dnote/dnote (⭐3.1k)](https://github.com/dnote/dnote) — Command-line notebook ☆`3,106`
*   [spf13/pflag (⭐2.8k)](https://github.com/spf13/pflag) — POSIX/GNU-style flags ☆`2,789`
*   [jessevdk/go-flags (⭐2.7k)](https://github.com/jessevdk/go-flags) — Command-line option parser ☆`2,694`
*   [alexflint/go-arg (⭐2.3k)](https://github.com/alexflint/go-arg) — Struct-based argument parsing ☆`2,298`
*   [carapace-sh/carapace-bin (⭐2k)](https://github.com/carapace-sh/carapace-bin) — Multi-shell completion binary ☆`2,036`
*   [nanovms/ops (⭐1.5k)](https://github.com/nanovms/ops) — Build and run unikernels ☆`1,534`
*   [carapace-sh/carapace (⭐1.5k)](https://github.com/carapace-sh/carapace) — Multi-shell completion library ☆`1,502`
*   [peterh/liner (⭐1.1k)](https://github.com/peterh/liner) — Pure Go line editor with history, inspired by linenoise ☆`1,101`
*   [ddddddO/gtree (⭐365)](https://github.com/ddddddO/gtree) — Generate ASCII tree from Markdown ☆`366`
*   [reeflective/readline (⭐153)](https://github.com/reeflective/readline) — Shell library with inputrc ☆`154`
*   [urfave/sflags (⭐168)](https://github.com/urfave/sflags) — Generate flags from structs ☆`168`
*   [hedzr/cmdr (⭐144)](https://github.com/hedzr/cmdr) — POSIX-compliant CLI parser ☆`143`
*   [reeflective/console (⭐117)](https://github.com/reeflective/console) — Console library for Cobra ☆`117`
*   [jxskiss/mcli (⭐47)](https://github.com/jxskiss/mcli) — Minimal but powerful CLI ☆`47`
*   [hashicorp/cli (⭐43)](https://github.com/hashicorp/cli) — CLI library for Go ☆`42`
*   [nyaosorg/go-readline-ny (⭐38)](https://github.com/nyaosorg/go-readline-ny) — Readline for Go ☆`38`
*   [carapace-sh/carapace-spec (⭐37)](https://github.com/carapace-sh/carapace-spec) — Multi-shell completion library ☆`37`
*   [DavidGamba/go-getoptions (⭐59)](https://github.com/DavidGamba/go-getoptions) — Command line option parser with completion ☆`59`

## Concurrency

<a id="concurrency--actor-model"></a>
**Actor Model**

*   [asynkron/protoactor-go (⭐5.5k)](https://github.com/asynkron/protoactor-go) — Ultra fast distributed actors for Go ☆`5,524`
*   [ergo-services/ergo (⭐4.7k)](https://github.com/ergo-services/ergo) — Actor framework with network transparency ☆`4,709`
*   [anthdm/hollywood (⭐2.4k)](https://github.com/anthdm/hollywood) — Blazingly fast and light-weight Actor engine written in Golang ☆`2,350`
*   [Tochemey/goakt (⭐395)](https://github.com/Tochemey/goakt) — Distributed actor framework ☆`397`

<a id="concurrency--goroutines"></a>
**Goroutines**

*   [panjf2000/ants (⭐15k)](https://github.com/panjf2000/ants) — ants is the most powerful and reliable pooling solution for Go. ☆`14,523`
*   [benmanns/goworker (⭐2.8k)](https://github.com/benmanns/goworker) — Resque-compatible background worker ☆`2,846`
*   [alitto/pond (⭐2.2k)](https://github.com/alitto/pond) — High-performance worker pool ☆`2,203`
*   [destel/rill (⭐1.9k)](https://github.com/destel/rill) — Channel-based concurrency toolkit ☆`1,896`
*   [vladopajic/go-actor (⭐314)](https://github.com/vladopajic/go-actor) — Actor model library ☆`313`
*   [reugn/async (⭐315)](https://github.com/reugn/async) — Async computation package ☆`315`
*   [timandy/routine (⭐292)](https://github.com/timandy/routine) — ThreadLocal for Go ☆`292`
*   [mborders/artifex (⭐214)](https://github.com/mborders/artifex) — In-memory job queue ☆`215`

<a id="concurrency--stream-processing"></a>
**Stream Processing**

*   [reugn/go-streams (⭐2.2k)](https://github.com/reugn/go-streams) — Stream processing library ☆`2,179`
*   [Breeze0806/go-etl (⭐193)](https://github.com/Breeze0806/go-etl) — ETL toolset for Go ☆`193`
*   [mariomac/gostream (⭐174)](https://github.com/mariomac/gostream) — Java Streams port for Go ☆`174`
*   [fulminate-io/machine (⭐168)](https://github.com/fulminate-io/machine) — Machine is a workflow/pipeline library for processing data ☆`168`
*   [Primetalk/goio (⭐91)](https://github.com/Primetalk/goio) — IO, Stream and Fiber for Go, in the style of cats and fs2 ☆`91`
*   [rulego/streamsql (⭐65)](https://github.com/rulego/streamsql) — SQL-based stream processing for IoT ☆`66`

## Configuration

*   [spf13/viper (⭐31k)](https://github.com/spf13/viper) — Go configuration with fangs ☆`30,622`
*   [caarlos0/env (⭐6.4k)](https://github.com/caarlos0/env) — Parse environment variables to structs ☆`6,364`
*   [knadh/koanf (⭐4.2k)](https://github.com/knadh/koanf) — Lightweight config management ☆`4,256`
*   [alecthomas/kong (⭐3.2k)](https://github.com/alecthomas/kong) — Command-line parser for Go ☆`3,211`
*   [adrg/xdg (⭐1k)](https://github.com/adrg/xdg) — XDG Base Directory implementation ☆`1,033`
*   [cristalhq/aconfig (⭐657)](https://github.com/cristalhq/aconfig) — Simple config loader ☆`657`
*   [gookit/config (⭐584)](https://github.com/gookit/config) — Config management with formats ☆`584`
*   [nil-go/konf (⭐397)](https://github.com/nil-go/konf) — Simplest config loader for Go ☆`397`
*   [hjson/hjson-go (⭐359)](https://github.com/hjson/hjson-go) — Hjson for Go ☆`360`
*   [kkyr/fig (⭐382)](https://github.com/kkyr/fig) — Minimalist config library ☆`381`
*   [vrischmann/envconfig (⭐250)](https://github.com/vrischmann/envconfig) — Env config library ☆`250`
*   [chaindead/zerocfg (⭐200)](https://github.com/chaindead/zerocfg) — Zero-effort config management ☆`201`
*   [gurkankaymak/hocon (⭐91)](https://github.com/gurkankaymak/hocon) — HOCON config library for Go ☆`91`
*   [BoRuDar/configuration (⭐108)](https://github.com/BoRuDar/configuration) — Set struct fields from env, flags, files ☆`108`
*   [PaddleHQ/go-aws-ssm (⭐66)](https://github.com/PaddleHQ/go-aws-ssm) — AWS System Manager interface ☆`66`
*   [omeid/uconfig (⭐75)](https://github.com/omeid/uconfig) — Lightweight config management ☆`75`
*   [num30/config (⭐61)](https://github.com/num30/config) — Declarative configuration ☆`61`
*   [wkhere/bcl (⭐34)](https://github.com/wkhere/bcl) — Basic Configuration Language ☆`34`
*   [sakirsensoy/genv (⭐45)](https://github.com/sakirsensoy/genv) — Easy env variable handling ☆`45`
*   [romshark/yamagiconf (⭐19)](https://github.com/romshark/yamagiconf) — YAML config framework ☆`19`
*   [greencoda/confiq (⭐39)](https://github.com/greencoda/confiq) — Config struct decoder ☆`39`
*   [atelpis/enflag (⭐39)](https://github.com/atelpis/enflag) — Unify env and flag parsing ☆`39`
*   [deatil/go-array (⭐23)](https://github.com/deatil/go-array) — Read/set map, slice, JSON data ☆`23`
*   [nasermirzaei89/env (⭐22)](https://github.com/nasermirzaei89/env) — Zero-dep env package ☆`22`

## Data Formats

<a id="data-formats--json"></a>
**JSON**

*   [tidwall/gjson (⭐16k)](https://github.com/tidwall/gjson) — Fast JSON value extraction ☆`15,583`
*   [bytedance/sonic (⭐9.7k)](https://github.com/bytedance/sonic) — A blazingly fast JSON serializing & deserializing library ☆`9,674`
*   [valyala/fastjson (⭐2.5k)](https://github.com/valyala/fastjson) — Fast JSON parser for Go ☆`2,468`
*   [ohler55/ojg (⭐955)](https://github.com/ohler55/ojg) — Optimized JSON for Go ☆`955`
*   [wI2L/jsondiff (⭐633)](https://github.com/wI2L/jsondiff) — JSON Patch diff computation ☆`632`
*   [Andrew-M-C/go.jsonvalue (⭐201)](https://github.com/Andrew-M-C/go.jsonvalue) — Unstructured JSON solution ☆`201`
*   [romshark/jscan (⭐101)](https://github.com/romshark/jscan) — High-performance JSON iterator ☆`101`
*   [iOliverNguyen/ujson (⭐85)](https://github.com/iOliverNguyen/ujson) — Minimal JSON parser ☆`85`
*   [neilotoole/jsoncolor (⭐54)](https://github.com/neilotoole/jsoncolor) — Colorized JSON output ☆`54`
*   [simonnilsson/ask (⭐59)](https://github.com/simonnilsson/ask) — Nested property access for maps and slices ☆`59`

<a id="data-formats--serialization"></a>
**Serialization**

*   [golang/protobuf (⭐10k)](https://github.com/golang/protobuf) — Protocol buffers for Go ☆`10,080`
*   [ugorji/go (⭐2k)](https://github.com/ugorji/go) — Codec for msgpack, cbor, json ☆`1,970`
*   [fxamacker/cbor (⭐1.1k)](https://github.com/fxamacker/cbor) — CBOR codec with extensions ☆`1,112`
*   [linkedin/goavro (⭐1.1k)](https://github.com/linkedin/goavro) — Goavro is a library that encodes and decodes Avro data. ☆`1,075`
*   [jszwec/csvutil (⭐1k)](https://github.com/jszwec/csvutil) — CSV to struct mapping ☆`1,036`
*   [o1egl/fwencoder (⭐27)](https://github.com/o1egl/fwencoder) — Fixed width file parser ☆`27`

<a id="data-formats--xml"></a>
**XML**

*   [miku/zek (⭐822)](https://github.com/miku/zek) — Generate Go struct from XML ☆`820`
*   [antchfx/xpath (⭐742)](https://github.com/antchfx/xpath) — XPath for Go ☆`743`
*   [antchfx/xmlquery (⭐490)](https://github.com/antchfx/xmlquery) — XPath XML query ☆`490`

## Data Structures

<a id="data-structures--bit-packing-and-compression"></a>
**Bit-packing and Compression**

*   [RoaringBitmap/roaring (⭐3k)](https://github.com/RoaringBitmap/roaring) — Compressed bitmaps for Go ☆`2,958`
*   [iancmcc/bingo (⭐52)](https://github.com/iancmcc/bingo) — Zero-allocation binary encoding ☆`52`

<a id="data-structures--bloom-and-cuckoo-filters"></a>
**Bloom and Cuckoo Filters**

*   [bits-and-blooms/bloom (⭐2.8k)](https://github.com/bits-and-blooms/bloom) — Bloom filter implementation ☆`2,838`
*   [tylertreat/BoomFilters (⭐1.6k)](https://github.com/tylertreat/BoomFilters) — Probabilistic data structures for streams ☆`1,646`
*   [OldPanda/bloomfilter (⭐21)](https://github.com/OldPanda/bloomfilter) — Bloom filter compatible with pybloom ☆`21`

<a id="data-structures--maps"></a>
**Maps**

*   [mhmtszr/concurrent-swiss-map (⭐258)](https://github.com/mhmtszr/concurrent-swiss-map) — Thread-safe concurrent hash map ☆`258`
*   [lrita/cmap (⭐104)](https://github.com/lrita/cmap) — a thread-safe concurrent map for go ☆`104`
*   [goradd/maps (⭐54)](https://github.com/goradd/maps) — Generic map library for Go ☆`54`
*   [srfrog/dict (⭐48)](https://github.com/srfrog/dict) — Python-like dictionaries for Go ☆`48`

<a id="data-structures--miscellaneous"></a>
**Miscellaneous**

*   [Workiva/go-datastructures (⭐8k)](https://github.com/Workiva/go-datastructures) — Performant, threadsafe data structures ☆`7,977`
*   [deckarep/golang-set (⭐4.8k)](https://github.com/deckarep/golang-set) — Generic set type for Go ☆`4,784`
*   [bits-and-blooms/bitset (⭐1.5k)](https://github.com/bits-and-blooms/bitset) — Go package implementing bitsets ☆`1,514`
*   [liyue201/gostl (⭐1.1k)](https://github.com/liyue201/gostl) — Data structures modeled on C++ STL ☆`1,146`
*   [axiomhq/hyperloglog (⭐1.1k)](https://github.com/axiomhq/hyperloglog) — HyperLogLog with optimizations ☆`1,060`
*   [kelindar/bitmap (⭐386)](https://github.com/kelindar/bitmap) — Simple dense bitmap index in Go with binary operators ☆`386`
*   [seiflotfy/count-min-log (⭐70)](https://github.com/seiflotfy/count-min-log) — Go implementation of Count-Min-Log ☆`70`
*   [s0rg/quadtree (⭐41)](https://github.com/s0rg/quadtree) — Generic, zero-alloc, 100%-test covered Quadtree for golang ☆`41`
*   [nazar256/parapipe (⭐38)](https://github.com/nazar256/parapipe) — Paralleling pipeline ☆`38`
*   [StudioSol/set (⭐30)](https://github.com/StudioSol/set) — Simple set data structure ☆`30`
*   [bobg/merkle (⭐24)](https://github.com/bobg/merkle) — Merkle hash trees ☆`24`

<a id="data-structures--queues"></a>
**Queues**

*   [gammazero/deque (⭐791)](https://github.com/gammazero/deque) — Fast ring-buffer deque (double-ended queue) ☆`792`
*   [adrianbrad/queue (⭐370)](https://github.com/adrianbrad/queue) — Multiple queue implementations ☆`370`
*   [mikestefanello/backlite (⭐157)](https://github.com/mikestefanello/backlite) — SQLite-backed task queues ☆`157`

## Databases

<a id="databases--caches"></a>
**Caches**

*   [dgraph-io/ristretto (⭐7k)](https://github.com/dgraph-io/ristretto) — A high performance memory-bound Go cache ☆`7,017`
*   [eko/gocache (⭐2.9k)](https://github.com/eko/gocache) — Multi-store caching library ☆`2,893`
*   [maypok86/otter (⭐2.7k)](https://github.com/maypok86/otter) — A high performance caching library for Go ☆`2,717`
*   [VictoriaMetrics/fastcache (⭐2.4k)](https://github.com/VictoriaMetrics/fastcache) — Fast in-memory cache for Go ☆`2,374`
*   [jellydator/ttlcache (⭐1.3k)](https://github.com/jellydator/ttlcache) — An in-memory cache with item expiration and generics ☆`1,320`
*   [viccon/sturdyc (⭐1.3k)](https://github.com/viccon/sturdyc) — Caching with advanced concurrency ☆`1,288`
*   [EchoVault/SugarDB (⭐538)](https://github.com/EchoVault/SugarDB) — Embeddable and distributed in-memory alternative to Redis. ☆`538`
*   [Yiling-J/theine-go (⭐381)](https://github.com/Yiling-J/theine-go) — high performance in-memory cache ☆`381`
*   [samber/hot (⭐276)](https://github.com/samber/hot) — In-memory caching library for read-intensive Go applications ☆`282`
*   [elastic/go-freelru (⭐272)](https://github.com/elastic/go-freelru) — GC-less, fast and generic LRU cache for Go ☆`272`
*   [naughtygopher/pocache (⭐238)](https://github.com/naughtygopher/pocache) — Preemptive optimistic caching ☆`238`
*   [OrlovEvgeny/go-mcache (⭐107)](https://github.com/OrlovEvgeny/go-mcache) — Sharded in-memory KV cache ☆`107`
*   [erni27/imcache (⭐123)](https://github.com/erni27/imcache) — A zero-dependency generic in-memory cache Go library ☆`123`
*   [mdaliyan/icache (⭐23)](https://github.com/mdaliyan/icache) — High-performance generic cache ☆`23`

<a id="databases--database-schema-migration"></a>
**Database Schema Migration**

*   [golang-migrate/migrate (⭐19k)](https://github.com/golang-migrate/migrate) — Database migrations. CLI and Golang library. ☆`19,199`
*   [bytebase/bytebase (⭐15k)](https://github.com/bytebase/bytebase) — Database DevSecOps platform ☆`14,772`
*   [pressly/goose (⭐12k)](https://github.com/pressly/goose) — A database migration tool. Supports SQL migrations and Go functions. ☆`11,870`
*   [ariga/atlas (⭐8.9k)](https://github.com/ariga/atlas) — Declarative schema migrations with schema-as-code workflows ☆`8,866`
*   [amacneil/dbmate (⭐7.6k)](https://github.com/amacneil/dbmate) — A lightweight, framework-agnostic database migration tool. ☆`7,588`
*   [rubenv/sql-migrate (⭐3.4k)](https://github.com/rubenv/sql-migrate) — SQL schema migration tool for Go. ☆`3,416`
*   [skeema/skeema (⭐1.4k)](https://github.com/skeema/skeema) — Declarative pure-SQL schema management for MySQL and MariaDB ☆`1,383`
*   [go-gormigrate/gormigrate (⭐1.2k)](https://github.com/go-gormigrate/gormigrate) — Minimalistic database migration helper for Gorm ORM ☆`1,179`
*   [sunary/sqlize (⭐125)](https://github.com/sunary/sqlize) — SQL parsing and migration toolkit ☆`125`
*   [robinjoseph08/go-pg-migrations (⭐87)](https://github.com/robinjoseph08/go-pg-migrations) — A Go package to help write migrations with go-pg/pg. ☆`87`
*   [adlio/schema (⭐44)](https://github.com/adlio/schema) — Embedded schema migration package for Go ☆`44`
*   [muir/libschema (⭐19)](https://github.com/muir/libschema) — database schema migrations on a per-library basis \[Go] ☆`19`

<a id="databases--database-tools"></a>
**Database Tools**

*   [vitessio/vitess (⭐21k)](https://github.com/vitessio/vitess) — Database clustering for MySQL ☆`21,445`
*   [benbjohnson/litestream (⭐15k)](https://github.com/benbjohnson/litestream) — Streaming replication for SQLite. ☆`14,816`
*   [sosedoff/pgweb (⭐9.6k)](https://github.com/sosedoff/pgweb) — Cross-platform client for PostgreSQL databases ☆`9,568`
*   [go-mysql-org/go-mysql (⭐5k)](https://github.com/go-mysql-org/go-mysql) — a powerful mysql toolset with Go ☆`4,980`
*   [prest/prest (⭐4.6k)](https://github.com/prest/prest) — PostgreSQL REST API server ☆`4,640`
*   [ContentSquare/chproxy (⭐1.5k)](https://github.com/ContentSquare/chproxy) — Open-Source ClickHouse http proxy and load balancer ☆`1,488`
*   [cybertec-postgresql/pg\_timetable (⭐1.4k)](https://github.com/cybertec-postgresql/pg_timetable) — Advanced PostgreSQL scheduler ☆`1,409`
*   [liweiyi88/onedump (⭐1k)](https://github.com/liweiyi88/onedump) — Effortless database administration tool ☆`1,002`
*   [HDT3213/rdb (⭐634)](https://github.com/HDT3213/rdb) — Redis RDB parser for Go ☆`634`
*   [nikepan/clickhouse-bulk (⭐511)](https://github.com/nikepan/clickhouse-bulk) — Batch inserts for ClickHouse ☆`512`
*   [wesql/wescale (⭐316)](https://github.com/wesql/wescale) — MySQL proxy with read/write split ☆`316`
*   [gatewayd-io/gatewayd (⭐290)](https://github.com/gatewayd-io/gatewayd) — database gateway for building data-driven applications ☆`291`
*   [sj14/dbbench (⭐118)](https://github.com/sj14/dbbench) — Database benchmarking tool ☆`117`
*   [bartventer/gorm-multitenancy (⭐89)](https://github.com/bartventer/gorm-multitenancy) — Multi-tenancy for GORM ☆`89`
*   [kazhuravlev/database-gateway (⭐41)](https://github.com/kazhuravlev/database-gateway) — Safe access to production databases ☆`40`
*   [codingconcepts/dg (⭐46)](https://github.com/codingconcepts/dg) — Generate CSV from data models ☆`46`

<a id="databases--databases-implemented-in-go"></a>
**Databases Implemented in Go**

*   [prometheus/prometheus (⭐68k)](https://github.com/prometheus/prometheus) — The Prometheus monitoring system and time series database. ☆`68,202`
*   [milvus-io/milvus (⭐47k)](https://github.com/milvus-io/milvus) — Cloud-native vector database ☆`46,817`
*   [pingcap/tidb (⭐41k)](https://github.com/pingcap/tidb) — Cloud-native distributed SQL DB ☆`40,805`
*   [cockroachdb/cockroach (⭐33k)](https://github.com/cockroachdb/cockroach) — Cloud native distributed SQL database ☆`32,658`
*   [influxdata/influxdb (⭐32k)](https://github.com/influxdata/influxdb) — Scalable datastore for metrics, events, and real-time analytics ☆`31,849`
*   [dolthub/dolt (⭐25k)](https://github.com/dolthub/dolt) — Dolt – Git for Data ☆`25,057`
*   [dgraph-io/dgraph (⭐22k)](https://github.com/dgraph-io/dgraph) — high-performance graph database for real-time use cases ☆`21,854`
*   [VictoriaMetrics/VictoriaMetrics (⭐18k)](https://github.com/VictoriaMetrics/VictoriaMetrics) — Fast time series database and monitoring ☆`18,341`
*   [rqlite/rqlite (⭐18k)](https://github.com/rqlite/rqlite) — Lightweight distributed SQLite ☆`17,995`
*   [weaviate/weaviate (⭐17k)](https://github.com/weaviate/weaviate) — Vector database for objects and embeddings ☆`16,984`
*   [dgraph-io/badger (⭐16k)](https://github.com/dgraph-io/badger) — Fast key-value DB in Go. ☆`15,924`
*   [dicedb/dicedb (⭐11k)](https://github.com/dicedb/dicedb) — Low-latency key/value engine on Valkey with storage tiers ☆`10,777`
*   [etcd-io/bbolt (⭐9.9k)](https://github.com/etcd-io/bbolt) — An embedded key/value database for Go. ☆`9,945`
*   [codenotary/immudb (⭐9.1k)](https://github.com/codenotary/immudb) — Immutable database with SQL ☆`9,060`
*   [cockroachdb/pebble (⭐6.1k)](https://github.com/cockroachdb/pebble) — RocksDB/LevelDB inspired key-value database in Go ☆`6,215`
*   [rosedblabs/rosedb (⭐4.9k)](https://github.com/rosedblabs/rosedb) — Fast key/value storage engine ☆`4,887`
*   [tidwall/buntdb (⭐4.9k)](https://github.com/tidwall/buntdb) — Embeddable in-memory key/value DB ☆`4,876`
*   [nalgeon/redka (⭐4.6k)](https://github.com/nalgeon/redka) — Redis re-implemented with SQL ☆`4,569`
*   [nutsdb/nutsdb (⭐3.6k)](https://github.com/nutsdb/nutsdb) — Simple embeddable key/value store ☆`3,588`
*   [lindb/lindb (⭐3.1k)](https://github.com/lindb/lindb) — Scalable time-series database ☆`3,063`
*   [lotusdblabs/lotusdb (⭐2.3k)](https://github.com/lotusdblabs/lotusdb) — Key-value database with LSM and B+ tree ☆`2,256`
*   [akrylysov/pogreb (⭐1.4k)](https://github.com/akrylysov/pogreb) — Embedded key-value store for read-heavy workloads written in Go ☆`1,356`
*   [objectbox/objectbox-go (⭐1.3k)](https://github.com/objectbox/objectbox-go) — Embedded database for Go ☆`1,274`
*   [couchbase/moss (⭐1k)](https://github.com/couchbase/moss) — Simple, fast key-val storage ☆`1,013`
*   [claygod/transaction (⭐137)](https://github.com/claygod/transaction) — Embedded database for accounts transactions. ☆`137`
*   [xgzlucario/rotom (⭐42)](https://github.com/xgzlucario/rotom) — Tiny Redis server in Go ☆`43`

<a id="databases--distributed-storage"></a>
**Distributed Storage**

*   [seaweedfs/seaweedfs (⭐36k)](https://github.com/seaweedfs/seaweedfs) — Fast distributed storage for blobs ☆`36,434`
*   [juicedata/juicefs (⭐15k)](https://github.com/juicedata/juicefs) — Distributed POSIX filesystem ☆`14,804`

<a id="databases--interfaces-to-multiple-backends"></a>
**Interfaces to Multiple Backends**

*   [philippgille/gokv (⭐829)](https://github.com/philippgille/gokv) — Key-value store abstraction ☆`829`
*   [avito-tech/go-transaction-manager (⭐426)](https://github.com/avito-tech/go-transaction-manager) — Transaction manager for Go ☆`428`
*   [fogfish/dynamo (⭐24)](https://github.com/fogfish/dynamo) — Generic Golang Key/Value trait for AWS storage services ☆`24`
*   [viant/dsc (⭐38)](https://github.com/viant/dsc) — Datastore Connectivity in go ☆`38`

<a id="databases--nosql-database-drivers"></a>
**NoSQL Database Drivers**

*   [redis/go-redis (⭐22k)](https://github.com/redis/go-redis) — Redis Go client ☆`22,291`
*   [gomodule/redigo (⭐9.8k)](https://github.com/gomodule/redigo) — Go client for Redis ☆`9,842`
*   [mongodb/mongo-go-driver (⭐8.5k)](https://github.com/mongodb/mongo-go-driver) — The Official Golang driver for MongoDB ☆`8,549`
*   [bradfitz/gomemcache (⭐1.9k)](https://github.com/bradfitz/gomemcache) — Go Memcached client library #golang ☆`1,888`
*   [qiniu/qmgo (⭐1.4k)](https://github.com/qiniu/qmgo) — Go driver for MongoDB ☆`1,354`
*   [Kamva/mgm (⭐763)](https://github.com/Kamva/mgm) — MongoDB ODM for Go based on official driver ☆`763`
*   [aerospike/aerospike-client-go (⭐459)](https://github.com/aerospike/aerospike-client-go) — Aerospike Client Go ☆`459`
*   [couchbase/gocb (⭐376)](https://github.com/couchbase/gocb) — The Couchbase Go SDK ☆`376`
*   [go-kivik/kivik (⭐346)](https://github.com/go-kivik/kivik) — CouchDB client interface ☆`346`
*   [couchbase/go-couchbase (⭐321)](https://github.com/couchbase/go-couchbase) — Couchbase client in Go ☆`321`
*   [chenmingyong0423/go-mongox (⭐222)](https://github.com/chenmingyong0423/go-mongox) — MongoDB driver wrapper with generics ☆`222`
*   [aliexpressru/gomemcached (⭐23)](https://github.com/aliexpressru/gomemcached) — Binary Memcached client with sharding ☆`23`

<a id="databases--orm"></a>
**ORM**

*   [go-gorm/gorm (⭐40k)](https://github.com/go-gorm/gorm) — The fantastic ORM library for Golang, aims to be developer friendly ☆`40,013`
*   [ent/ent (⭐17k)](https://github.com/ent/ent) — An entity framework for Go ☆`17,245`
*   [aarondl/sqlboiler (⭐7k)](https://github.com/aarondl/sqlboiler) — Generate a Go ORM tailored to your database schema. ☆`6,977`
*   [uptrace/bun (⭐5k)](https://github.com/uptrace/bun) — SQL-first Golang ORM ☆`5,009`
*   [upper/db (⭐3.7k)](https://github.com/upper/db) — Data access layer for databases ☆`3,664`
*   [stephenafamo/bob (⭐1.8k)](https://github.com/stephenafamo/bob) — SQL builder with ORM generator ☆`1,811`
*   [huandu/go-sqlbuilder (⭐1.7k)](https://github.com/huandu/go-sqlbuilder) — SQL builder with zero-config ORM ☆`1,729`
*   [go-rel/rel (⭐788)](https://github.com/go-rel/rel) — Modern ORM for Golang ☆`788`
*   [FrancoLiberali/cql (⭐17)](https://github.com/FrancoLiberali/cql) — CQL: Compiled Query Language ☆`17`
*   [hashicorp/go-dbw (⭐19)](https://github.com/hashicorp/go-dbw) — A simple package that encapsulates database operations. ☆`19`

<a id="databases--query-language"></a>
**Query Language**

*   [99designs/gqlgen (⭐11k)](https://github.com/99designs/gqlgen) — go generate based graphql server library ☆`10,775`
*   [TomWright/dasel (⭐8.2k)](https://github.com/TomWright/dasel) — Query and modify data formats ☆`8,197`
*   [graph-gophers/graphql-go (⭐4.8k)](https://github.com/graph-gophers/graphql-go) — GraphQL server with a focus on ease of use ☆`4,751`
*   [hashicorp/mql (⭐67)](https://github.com/hashicorp/mql) — Model Query Language (mql) is a query language for your database models. ☆`67`
*   [AsaiYusuke/jsonpath (⭐32)](https://github.com/AsaiYusuke/jsonpath) — JSONPath query library ☆`32`

<a id="databases--relational-database-drivers"></a>
**Relational Database Drivers**

*   [go-sql-driver/mysql (⭐15k)](https://github.com/go-sql-driver/mysql) — MySQL driver for database/sql ☆`15,293`
*   [jackc/pgx (⭐14k)](https://github.com/jackc/pgx) — PostgreSQL driver and toolkit for Go ☆`14,565`
*   [denisenkom/go-mssqldb (⭐1.9k)](https://github.com/denisenkom/go-mssqldb) — Microsoft SQL server driver written in go language ☆`1,880`
*   [ncruces/go-sqlite3 (⭐1.1k)](https://github.com/ncruces/go-sqlite3) — Go bindings to SQLite using wasm2go ☆`1,155`
*   [godror/godror (⭐600)](https://github.com/godror/godror) — GO DRiver for ORacle DB ☆`600`
*   [cvilsmeier/sqinn-go (⭐548)](https://github.com/cvilsmeier/sqinn-go) — Golang SQLite without cgo ☆`549`
*   [VinGarcia/ksql (⭐360)](https://github.com/VinGarcia/ksql) — A Simple and Powerful Golang SQL Library ☆`360`
*   [surrealdb/surrealdb.go (⭐319)](https://github.com/surrealdb/surrealdb.go) — SurrealDB SDK for Golang ☆`319`
*   [nakagami/firebirdsql (⭐269)](https://github.com/nakagami/firebirdsql) — Firebird RDBMS sql driver for Go (golang) ☆`269`
*   [ydb-platform/ydb-go-sdk (⭐184)](https://github.com/ydb-platform/ydb-go-sdk) — Pure Go native and database/sql driver for YDB ☆`184`
*   [rqlite/gorqlite (⭐188)](https://github.com/rqlite/gorqlite) — A Go client for rqlite, the distributed database built on SQLite ☆`189`
*   [apache/calcite-avatica-go (⭐126)](https://github.com/apache/calcite-avatica-go) — Apache Calcite Go ☆`126`

<a id="databases--sql-query-builders"></a>
**SQL Query Builders**

*   [sqlc-dev/sqlc (⭐19k)](https://github.com/sqlc-dev/sqlc) — Generate type-safe code from SQL ☆`18,608`
*   [xo/dbtpl (⭐3.9k)](https://github.com/xo/dbtpl) — Generate Go code for databases ☆`3,899`
*   [go-jet/jet (⭐3.8k)](https://github.com/go-jet/jet) — Type-safe SQL builder with codegen ☆`3,842`
*   [doug-martin/goqu (⭐2.7k)](https://github.com/doug-martin/goqu) — SQL builder and query library for golang ☆`2,677`
*   [lqs/sqlingo (⭐456)](https://github.com/lqs/sqlingo) — A lightweight DSL & ORM which helps you to write SQL in Go. ☆`456`
*   [nullism/bqb (⭐196)](https://github.com/nullism/bqb) — Lightweight query builder ☆`196`
*   [arthurkushman/buildsqlx (⭐185)](https://github.com/arthurkushman/buildsqlx) — Go database query builder library for PostgreSQL ☆`185`
*   [JiveGroup/FluentSQL (⭐18)](https://github.com/JiveGroup/FluentSQL) — Fluent SQL - flexible and powerful SQL string builder ☆`18`

<a id="databases--search-and-analytic-databases"></a>
**Search and Analytic Databases**

*   [elastic/go-elasticsearch (⭐6.1k)](https://github.com/elastic/go-elasticsearch) — The official Go client for Elasticsearch ☆`6,070`
*   [ClickHouse/clickhouse-go (⭐3.4k)](https://github.com/ClickHouse/clickhouse-go) — Golang driver for ClickHouse ☆`3,360`
*   [sourcegraph/zoekt (⭐2.1k)](https://github.com/sourcegraph/zoekt) — Fast trigram-based code search ☆`2,116`
*   [sdqri/effdsl (⭐35)](https://github.com/sdqri/effdsl) — Elasticsearch query builder for golang ☆`35`

## DevOps & Build

<a id="devops--build--backup"></a>
**Backup**

*   [syncthing/syncthing (⭐91k)](https://github.com/syncthing/syncthing) — Open Source Continuous File Synchronization ☆`91,350`
*   [rclone/rclone (⭐62k)](https://github.com/rclone/rclone) — Syncs files with cloud storage ☆`61,574`
*   [restic/restic (⭐38k)](https://github.com/restic/restic) — Fast, secure backup program ☆`37,729`
*   [gilbertchen/duplicacy (⭐5.7k)](https://github.com/gilbertchen/duplicacy) — Cloud backup tool ☆`5,710`

<a id="devops--build--build-automation"></a>
**Build Automation**

*   [air-verse/air (⭐24k)](https://github.com/air-verse/air) — Live reload for Go apps ☆`24,164`
*   [go-task/task (⭐16k)](https://github.com/go-task/task) — Fast cross-platform build tool inspired by Make ☆`16,428`
*   [joerdav/xc (⭐1.4k)](https://github.com/joerdav/xc) — Markdown defined task runner. ☆`1,417`
*   [goyek/goyek (⭐701)](https://github.com/goyek/goyek) — Task automation Go library ☆`702`
*   [flowexec/flow (⭐139)](https://github.com/flowexec/flow) — Local-first CLI for defining and running your project's workflows. ☆`139`

<a id="devops--build--cicd"></a>
**CI/CD**

*   [nektos/act (⭐73k)](https://github.com/nektos/act) — Run your GitHub Actions locally ☆`72,886`
*   [harness/harness (⭐39k)](https://github.com/harness/harness) — End-to-end developer platform ☆`39,034`
*   [woodpecker-ci/woodpecker (⭐8.3k)](https://github.com/woodpecker-ci/woodpecker) — Simple, powerful CI/CD engine ☆`8,336`
*   [ovh/cds (⭐4.8k)](https://github.com/ovh/cds) — Enterprise CI/CD platform ☆`4,848`
*   [raviqqe/muffet (⭐2.6k)](https://github.com/raviqqe/muffet) — Fast website link checker ☆`2,620`
*   [pipe-cd/pipecd (⭐1.4k)](https://github.com/pipe-cd/pipecd) — The One CD for All {applications, platforms, operations} ☆`1,375`
*   [jenkins-zh/jenkins-cli (⭐431)](https://github.com/jenkins-zh/jenkins-cli) — Jenkins CLI allows you to manage your Jenkins in an easy way ☆`430`
*   [vladopajic/go-test-coverage (⭐244)](https://github.com/vladopajic/go-test-coverage) — Report test coverage threshold issues ☆`244`
*   [appleboy/drone-scp (⭐175)](https://github.com/appleboy/drone-scp) — Copy files via SSH for Drone ☆`175`
*   [nikogura/gomason (⭐70)](https://github.com/nikogura/gomason) — A tool for testing, building, signing, and publishing binaries. ☆`70`
*   [appleboy/drone-jenkins (⭐43)](https://github.com/appleboy/drone-jenkins) — Drone plugin for trigger Jenkins jobs. ☆`43`

<a id="devops--build--containers"></a>
**Containers**

*   [moby/moby (⭐72k)](https://github.com/moby/moby) — Container ecosystem components ☆`72,355`
*   [traefik/traefik (⭐66k)](https://github.com/traefik/traefik) — The Cloud Native Application Proxy ☆`65,997`
*   [jesseduffield/lazydocker (⭐54k)](https://github.com/jesseduffield/lazydocker) — The lazier way to manage everything docker ☆`53,574`
*   [abiosoft/colima (⭐32k)](https://github.com/abiosoft/colima) — Container runtimes on macOS (and Linux) with minimal setup ☆`31,953`
*   [goharbor/harbor (⭐30k)](https://github.com/goharbor/harbor) — Container registry with access control and scanning ☆`29,853`
*   [lima-vm/lima (⭐22k)](https://github.com/lima-vm/lima) — Linux virtual machines, with a focus on running containers ☆`22,570`
*   [containerd/containerd (⭐22k)](https://github.com/containerd/containerd) — An open and reliable container runtime ☆`21,562`
*   [google/cadvisor (⭐20k)](https://github.com/google/cadvisor) — Reports resource use of running containers ☆`19,566`
*   [opencontainers/runc (⭐14k)](https://github.com/opencontainers/runc) — Runs containers from an OCI bundle ☆`13,604`
*   [distribution/distribution (⭐11k)](https://github.com/distribution/distribution) — Stores and serves OCI container images ☆`10,714`
*   [ko-build/ko (⭐8.6k)](https://github.com/ko-build/ko) — Build and deploy Go applications ☆`8,598`
*   [nicholas-fedor/watchtower (⭐4.9k)](https://github.com/nicholas-fedor/watchtower) — Automate Docker container image updates ☆`4,948`
*   [s0rg/decompose (⭐145)](https://github.com/s0rg/decompose) — Reverse-engineering tool for docker environments ☆`144`
*   [x1unix/docker-go-mingw (⭐56)](https://github.com/x1unix/docker-go-mingw) — Docker for Go with MinGW toolchain ☆`56`

<a id="devops--build--devops-utilities"></a>
**DevOps Utilities**

*   [grafana/grafana (⭐78k)](https://github.com/grafana/grafana) — Dashboards for metrics, logs, and traces ☆`78,471`
*   [go-gitea/gitea (⭐59k)](https://github.com/go-gitea/gitea) — Self-hosted Git service ☆`59,494`
*   [aquasecurity/trivy (⭐40k)](https://github.com/aquasecurity/trivy) — Finds vulnerabilities and secrets in images and repos ☆`40,053`
*   [grafana/loki (⭐29k)](https://github.com/grafana/loki) — Like Prometheus, but for logs. ☆`29,364`
*   [influxdata/telegraf (⭐18k)](https://github.com/influxdata/telegraf) — Collects metrics, logs, and events ☆`17,938`
*   [TwiN/gatus (⭐13k)](https://github.com/TwiN/gatus) — Developer-oriented status page with alerting ☆`13,050`
*   [open-telemetry/opentelemetry-collector (⭐7.8k)](https://github.com/open-telemetry/opentelemetry-collector) — OpenTelemetry Collector ☆`7,834`
*   [fleetdm/fleet (⭐7.3k)](https://github.com/fleetdm/fleet) — Open device management ☆`7,313`
*   [bitfield/script (⭐7k)](https://github.com/bitfield/script) — Making it easy to write shell-like scripts in Go ☆`7,050`
*   [grafana/tempo (⭐5.6k)](https://github.com/grafana/tempo) — Stores distributed traces ☆`5,610`
*   [taubyte/tau (⭐5.2k)](https://github.com/taubyte/tau) — Fullstack Workspace for Humans & Machines ☆`5,178`
*   [megaease/easeprobe (⭐2.3k)](https://github.com/megaease/easeprobe) — Service health monitoring tool ☆`2,298`
*   [gabrie30/ghorg (⭐2.2k)](https://github.com/gabrie30/ghorg) — Clone entire GitHub orgs ☆`2,175`
*   [ajvb/kala (⭐2.2k)](https://github.com/ajvb/kala) — Modern Job Scheduler ☆`2,157`
*   [yusufcanb/tlm (⭐1.5k)](https://github.com/yusufcanb/tlm) — Local CLI Copilot, powered by Ollama. ☆`1,488`
*   [ovh/utask (⭐1.4k)](https://github.com/ovh/utask) — Automation engine with YAML config ☆`1,414`
*   [TimothyYe/skm (⭐1.1k)](https://github.com/TimothyYe/skm) — A simple and powerful SSH keys manager ☆`1,091`
*   [scaleway/scaleway-cli (⭐1k)](https://github.com/scaleway/scaleway-cli) — Command Line Interface for Scaleway ☆`1,033`
*   [alexliesenfeld/health (⭐835)](https://github.com/alexliesenfeld/health) — A simple and flexible health check library for Go. ☆`834`
*   [kool-dev/kool (⭐726)](https://github.com/kool-dev/kool) — Dev to cloud web apps made easy ☆`725`
*   [kevincobain2000/gobrew (⭐431)](https://github.com/kevincobain2000/gobrew) — Go version manager without root ☆`431`
*   [appleboy/easyssh-proxy (⭐348)](https://github.com/appleboy/easyssh-proxy) — Simple SSH protocol implementation ☆`348`
*   [xitonix/trubka (⭐337)](https://github.com/xitonix/trubka) — A CLI tool for Kafka ☆`337`
*   [thevxn/dish (⭐280)](https://github.com/thevxn/dish) — A simple, remotely configurable monitoring service. ☆`279`
*   [jkaninda/goma-gateway (⭐187)](https://github.com/jkaninda/goma-gateway) — Lightweight API gateway and proxy ☆`187`
*   [datarootsio/tf-profile (⭐163)](https://github.com/datarootsio/tf-profile) — Profile Terraform runs ☆`162`
*   [kazhuravlev/healthcheck (⭐27)](https://github.com/kazhuravlev/healthcheck) — Readiness probes for Kubernetes application ☆`26`

<a id="devops--build--infrastructure"></a>
**Infrastructure**

*   [pulumi/pulumi (⭐26k)](https://github.com/pulumi/pulumi) — Pulumi - Infrastructure as Code in any programming language ☆`25,980`
*   [gravitational/teleport (⭐21k)](https://github.com/gravitational/teleport) — Access gateway for servers, Kubernetes, and databases ☆`21,164`
*   [hashicorp/packer (⭐16k)](https://github.com/hashicorp/packer) — Build machine images from config ☆`15,843`
*   [pomerium/pomerium (⭐5.1k)](https://github.com/pomerium/pomerium) — Pomerium is an identity and context-aware access proxy. ☆`5,129`
*   [peak/s5cmd (⭐4.2k)](https://github.com/peak/s5cmd) — Parallel S3 and local filesystem execution tool. ☆`4,250`
*   [aptly-dev/aptly (⭐2.9k)](https://github.com/aptly-dev/aptly) — aptly - Debian repository management tool ☆`2,895`
*   [KusionStack/kusion (⭐1.3k)](https://github.com/KusionStack/kusion) — Declarative platform orchestrator ☆`1,321`
*   [oxyno-zeta/s3-proxy (⭐498)](https://github.com/oxyno-zeta/s3-proxy) — S3 reverse proxy with auth ☆`499`

<a id="devops--build--kubernetes"></a>
**Kubernetes**

*   [kubernetes/kubernetes (⭐129k)](https://github.com/kubernetes/kubernetes) — Production-Grade Container Scheduling and Management ☆`128,946`
*   [istio/istio (⭐39k)](https://github.com/istio/istio) — Connect, secure, control, and observe services. ☆`38,563`
*   [derailed/k9s (⭐35k)](https://github.com/derailed/k9s) — Kubernetes CLI To Manage Your Clusters In Style! ☆`35,215`
*   [k3s-io/k3s (⭐35k)](https://github.com/k3s-io/k3s) — Lightweight Kubernetes ☆`34,667`
*   [kubernetes/minikube (⭐32k)](https://github.com/kubernetes/minikube) — Run Kubernetes locally ☆`32,289`
*   [helm/helm (⭐30k)](https://github.com/helm/helm) — The Kubernetes Package Manager ☆`30,605`
*   [cilium/cilium (⭐26k)](https://github.com/cilium/cilium) — eBPF-based Networking, Security, and Observability ☆`25,960`
*   [argoproj/argo-cd (⭐25k)](https://github.com/argoproj/argo-cd) — Declarative Continuous Deployment for Kubernetes ☆`24,764`
*   [kubernetes/kops (⭐17k)](https://github.com/kubernetes/kops) — Installs and upgrades Kubernetes clusters ☆`16,720`
*   [GoogleContainerTools/skaffold (⭐16k)](https://github.com/GoogleContainerTools/skaffold) — Easy and Repeatable Kubernetes Development ☆`15,925`
*   [kubernetes-sigs/kind (⭐16k)](https://github.com/kubernetes-sigs/kind) — Kubernetes IN Docker - local clusters for testing Kubernetes ☆`15,671`
*   [kubernetes-sigs/kustomize (⭐12k)](https://github.com/kubernetes-sigs/kustomize) — Customization of kubernetes YAML configurations ☆`12,227`
*   [kubeshark/kubeshark (⭐12k)](https://github.com/kubeshark/kubeshark) — API traffic analyzer for Kubernetes ☆`12,158`
*   [linkerd/linkerd2 (⭐12k)](https://github.com/linkerd/linkerd2) — Service mesh for Kubernetes ☆`11,562`
*   [flannel-io/flannel (⭐9.6k)](https://github.com/flannel-io/flannel) — Network fabric for containers ☆`9,574`
*   [getanteon/anteon (⭐8.5k)](https://github.com/getanteon/anteon) — eBPF Kubernetes monitoring tool ☆`8,510`
*   [kubevela/kubevela (⭐7.9k)](https://github.com/kubevela/kubevela) — The Modern Application Platform. ☆`7,934`
*   [kubernetes-sigs/metrics-server (⭐6.8k)](https://github.com/kubernetes-sigs/metrics-server) — Container metrics for Kubernetes autoscaling ☆`6,801`
*   [k3d-io/k3d (⭐6.6k)](https://github.com/k3d-io/k3d) — Little helper to run CNCF's k3s in Docker ☆`6,636`
*   [stefanprodan/podinfo (⭐6.1k)](https://github.com/stefanprodan/podinfo) — Go microservice template for Kubernetes ☆`6,056`
*   [stern/stern (⭐4.9k)](https://github.com/stern/stern) — ⎈ Multi pod and container log tailing for Kubernetes ☆`4,935`
*   [apecloud/kubeblocks (⭐3.2k)](https://github.com/apecloud/kubeblocks) — Kubernetes operator for databases ☆`3,179`
*   [kubenetworks/kubevpn (⭐1.4k)](https://github.com/kubenetworks/kubevpn) — Connect to Kubernetes cluster network ☆`1,369`
*   [abahmed/kwatch (⭐1k)](https://github.com/abahmed/kwatch) — Watches Kubernetes and reports what broke, why, and what to do ☆`1,025`

<a id="devops--build--load-testing"></a>
**Load Testing**

*   [grafana/k6 (⭐32k)](https://github.com/grafana/k6) — A modern load testing tool, using Go and JavaScript ☆`32,479`
*   [tsenart/vegeta (⭐25k)](https://github.com/tsenart/vegeta) — HTTP load testing tool and library. It's over 9000! ☆`25,261`
*   [codesenberg/bombardier (⭐6.9k)](https://github.com/codesenberg/bombardier) — Fast cross-platform HTTP benchmarking tool written in Go ☆`6,860`
*   [rogerwelin/cassowary (⭐811)](https://github.com/rogerwelin/cassowary) — Modern cross-platform HTTP load-testing tool written in Go ☆`810`

## Email

*   [axllent/mailpit (⭐11k)](https://github.com/axllent/mailpit) — An email and SMTP testing tool with API for developers ☆`11,126`
*   [foxcpp/maddy (⭐6.1k)](https://github.com/foxcpp/maddy) — Composable all-in-one mail server. ☆`6,145`
*   [mjl-/mox (⭐6k)](https://github.com/mjl-/mox) — Modern secure mail server ☆`5,990`
*   [matcornic/hermes (⭐3k)](https://github.com/matcornic/hermes) — Clean HTML email generator ☆`3,049`
*   [AfterShip/email-verifier (⭐1.7k)](https://github.com/AfterShip/email-verifier) — Email verification without sending emails ☆`1,669`
*   [wneessen/go-mail (⭐1.5k)](https://github.com/wneessen/go-mail) — Easy to use, yet comprehensive library for sending mails with Go ☆`1,516`
*   [sendgrid/sendgrid-go (⭐1.1k)](https://github.com/sendgrid/sendgrid-go) — The Official Twilio SendGrid Golang API Library ☆`1,063`
*   [mailgun/mailgun-go (⭐743)](https://github.com/mailgun/mailgun-go) — Go library for the Mailgun API. ☆`743`
*   [xhit/go-simple-mail (⭐699)](https://github.com/xhit/go-simple-mail) — Simple mail sending with TLS/SSL ☆`699`
*   [emersion/go-message (⭐460)](https://github.com/emersion/go-message) — Internet Message Format library ☆`461`
*   [vanng822/go-premailer (⭐209)](https://github.com/vanng822/go-premailer) — Inline CSS for HTML mail ☆`209`
*   [toorop/go-dkim (⭐99)](https://github.com/toorop/go-dkim) — DKIM package for golang ☆`99`
*   [dimuska139/go-email-normalizer (⭐79)](https://github.com/dimuska139/go-email-normalizer) — Normalize email addresses ☆`79`
*   [valord577/mailx (⭐23)](https://github.com/valord577/mailx) — A library that makes it easier to send email via SMTP. ☆`23`

## Finance & Blockchain

<a id="finance--blockchain--blockchain"></a>
**Blockchain**

*   [ethereum/go-ethereum (⭐51k)](https://github.com/ethereum/go-ethereum) — Go implementation of the Ethereum protocol ☆`51,505`
*   [hyperledger/fabric (⭐17k)](https://github.com/hyperledger/fabric) — Permissioned distributed ledger ☆`16,793`
*   [ipfs/kubo (⭐17k)](https://github.com/ipfs/kubo) — IPFS daemon with CLI, HTTP gateway, and RPC ☆`17,196`
*   [lightningnetwork/lnd (⭐8.2k)](https://github.com/lightningnetwork/lnd) — Lightning Network Daemon ☆`8,221`
*   [cosmos/cosmos-sdk (⭐7.1k)](https://github.com/cosmos/cosmos-sdk) — Framework for customizable interoperable blockchains ☆`7,094`
*   [solana-foundation/solana-go (⭐1.6k)](https://github.com/solana-foundation/solana-go) — Go SDK library and RPC client for the Solana Blockchain ☆`1,586`
*   [gnolang/gno (⭐1.1k)](https://github.com/gnolang/gno) — Interpreted Go virtual machine ☆`1,096`
*   [cometbft/cometbft (⭐940)](https://github.com/cometbft/cometbft) — Byzantine fault-tolerant consensus ☆`944`
*   [ChainSafe/gossamer (⭐454)](https://github.com/ChainSafe/gossamer) — Go Implementation of the Polkadot Host ☆`455`

<a id="finance--blockchain--financial"></a>
**Financial**

*   [shopspring/decimal (⭐7.5k)](https://github.com/shopspring/decimal) — Arbitrary-precision fixed-point decimal numbers in Go ☆`7,537`
*   [achannarasappa/ticker (⭐6.3k)](https://github.com/achannarasappa/ticker) — Terminal stock and crypto tracker ☆`6,278`
*   [Rhymond/go-money (⭐1.9k)](https://github.com/Rhymond/go-money) — Go implementation of Fowler's Money pattern ☆`1,915`
*   [c9s/bbgo (⭐1.7k)](https://github.com/c9s/bbgo) — The modern cryptocurrency trading bot framework written in Go. ☆`1,682`
*   [formancehq/ledger (⭐1.5k)](https://github.com/formancehq/ledger) — The programmable open source core ledger for fintech ☆`1,502`
*   [bojanz/currency (⭐643)](https://github.com/bojanz/currency) — Currency handling for Go. ☆`643`
*   [moov-io/ach (⭐573)](https://github.com/moov-io/ach) — ACH file reader, writer, validator ☆`575`
*   [invopop/gobl (⭐322)](https://github.com/invopop/gobl) — Go Business Language ☆`324`
*   [govalues/decimal (⭐251)](https://github.com/govalues/decimal) — Correctly rounded decimals for Go ☆`251`
*   [quagmt/udecimal (⭐202)](https://github.com/quagmt/udecimal) — High-precision decimal library ☆`203`
*   [jovandeginste/payme (⭐92)](https://github.com/jovandeginste/payme) — QR code generator (ASCII & PNG) for SEPA payments ☆`92`
*   [jokruger/dec128 (⭐55)](https://github.com/jokruger/dec128) — 128-bit fixed-point decimal with SQL NUMERIC semantics ☆`55`
*   [nikolaydubina/fpmoney (⭐36)](https://github.com/nikolaydubina/fpmoney) — Fixed-Point Decimal Money ☆`36`
*   [nikolaydubina/fpdecimal (⭐34)](https://github.com/nikolaydubina/fpdecimal) — Fixed-Point Decimals ☆`34`
*   [govalues/money (⭐57)](https://github.com/govalues/money) — Correctly rounded monetary amounts and exchange rates for Go ☆`57`

<a id="finance--blockchain--payment-apis"></a>
**Payment APIs**

*   [stripe/stripe-go (⭐2.7k)](https://github.com/stripe/stripe-go) — Stripe API library for Go ☆`2,659`
*   [plutov/paypal (⭐778)](https://github.com/plutov/paypal) — Golang client for PayPal REST API ☆`778`
*   [brunovenceslau/ynab.go (⭐79)](https://github.com/brunovenceslau/ynab.go) — Client for YNAB API ☆`79`

## GUI & Desktop

<a id="gui--desktop--gui"></a>
**GUI**

*   [fyne-io/fyne (⭐29k)](https://github.com/fyne-io/fyne) — Cross platform GUI toolkit in Go inspired by Material Design ☆`28,874`
*   [webview/webview (⭐14k)](https://github.com/webview/webview) — Tiny webview library for Go ☆`14,352`
*   [go-vgo/robotgo (⭐11k)](https://github.com/go-vgo/robotgo) — Cross-platform RPA and GUI automation ☆`10,914`
*   [maxence-charriere/go-app (⭐9k)](https://github.com/maxence-charriere/go-app) — Build progressive web apps with Go and WASM ☆`8,989`
*   [progrium/darwinkit (⭐5.4k)](https://github.com/progrium/darwinkit) — Native Mac APIs for Go. Previously known as MacDriver ☆`5,443`
*   [cogentcore/core (⭐2.4k)](https://github.com/cogentcore/core) — Powerful GUI framework for Go ☆`2,357`
*   [gotk3/gotk3 (⭐2.2k)](https://github.com/gotk3/gotk3) — Go bindings for GTK3 ☆`2,212`
*   [roblillack/spot (⭐1.2k)](https://github.com/roblillack/spot) — React-like desktop GUI toolkit for Go ☆`1,248`
*   [ncruces/zenity (⭐934)](https://github.com/ncruces/zenity) — Zenity dialogs for Golang, Windows, macOS ☆`935`
*   [energye/energy (⭐622)](https://github.com/energye/energy) — CEF-based GUI framework ☆`622`
*   [AllenDang/cimgui-go (⭐544)](https://github.com/AllenDang/cimgui-go) — Auto generated Go wrapper for Dear ImGui via cimgui ☆`544`
*   [richardwilkes/unison (⭐354)](https://github.com/richardwilkes/unison) — Unified GUI toolkit for Go ☆`356`

<a id="gui--desktop--windows"></a>
**Windows**

*   [gonutz/d3d9 (⭐165)](https://github.com/gonutz/d3d9) — Direct3D9 wrapper for Go. ☆`165`

## Game Development

<a id="game-development--game-engines"></a>
**Game Engines**

*   [hajimehoshi/ebiten (⭐14k)](https://github.com/hajimehoshi/ebiten) — A dead simple 2D game engine for Go ☆`13,687`
*   [topfreegames/pitaya (⭐2.9k)](https://github.com/topfreegames/pitaya) — Game server with clustering support ☆`2,859`
*   [xiaonanln/goworld (⭐2.7k)](https://github.com/xiaonanln/goworld) — Distributed game server engine ☆`2,721`
*   [gen2brain/raylib-go (⭐2.6k)](https://github.com/gen2brain/raylib-go) — Go bindings for raylib ☆`2,587`
*   [oakmound/oak (⭐1.7k)](https://github.com/oakmound/oak) — A pure Go game engine ☆`1,668`
*   [gopxl/pixel (⭐393)](https://github.com/gopxl/pixel) — A hand-crafted 2D game library in Go. ☆`392`
*   [ungerik/go3d (⭐345)](https://github.com/ungerik/go3d) — A performance oriented 2D/3D math package for Go ☆`345`
*   [mlange-42/ark (⭐313)](https://github.com/mlange-42/ark) — Ark -- Archetype-based Entity Component System (ECS) for Go. ☆`313`
*   [kelindar/tile (⭐227)](https://github.com/kelindar/tile) — 2D grid engine for games ☆`227`
*   [andygeiss/ecs (⭐177)](https://github.com/andygeiss/ecs) — Entity Component System for games ☆`177`
*   [gonutz/prototype (⭐109)](https://github.com/gonutz/prototype) — 2D game prototyping framework ☆`109`
*   [s0rg/fantasyname (⭐44)](https://github.com/s0rg/fantasyname) — RinkWorks fantasy name generator for golang ☆`44`
*   [s0rg/grid (⭐27)](https://github.com/s0rg/grid) — Generic 2D grid ☆`27`

<a id="game-development--opengl"></a>
**OpenGL**

*   [go-gl/glfw (⭐1.7k)](https://github.com/go-gl/glfw) — Go bindings for GLFW 3 ☆`1,695`
*   [go-gl/gl (⭐1.2k)](https://github.com/go-gl/gl) — Go bindings for OpenGL (generated via glow) ☆`1,210`

## Geospatial

*   [tidwall/tile38 (⭐9.8k)](https://github.com/tidwall/tile38) — Real-time Geospatial and Geofencing ☆`9,763`
*   [golang/geo (⭐1.9k)](https://github.com/golang/geo) — S2 geometry library in Go ☆`1,856`
*   [consbio/mbtileserver (⭐796)](https://github.com/consbio/mbtileserver) — MBTiles server in Go ☆`796`
*   [paulmach/osm (⭐471)](https://github.com/paulmach/osm) — OpenStreetMap data library ☆`471`
*   [uber/h3-go (⭐461)](https://github.com/uber/h3-go) — H3 hexagonal geospatial indexing ☆`462`
*   [airbusgeo/godal (⭐185)](https://github.com/airbusgeo/godal) — GDAL wrapper for Go ☆`184`
*   [peterstace/simplefeatures (⭐176)](https://github.com/peterstace/simplefeatures) — OpenGIS Simple Feature implementation ☆`176`

## Go Tooling

<a id="go-tooling--compilers"></a>
**Compilers**

*   [gopherjs/gopherjs (⭐13k)](https://github.com/gopherjs/gopherjs) — A compiler from Go to JavaScript for running Go code in a browser ☆`13,207`
*   [yassinebenaid/bunster (⭐2.7k)](https://github.com/yassinebenaid/bunster) — Compile shell scripts to static binaries. ☆`2,680`
*   [go2hx/go2hx (⭐156)](https://github.com/go2hx/go2hx) — Import Go libraries in Haxe ☆`156`

<a id="go-tooling--editor-plugins"></a>
**Editor Plugins**

*   [fatih/vim-go (⭐16k)](https://github.com/fatih/vim-go) — Go development plugin for Vim ☆`16,220`
*   [visualfc/liteide (⭐7.8k)](https://github.com/visualfc/liteide) — LiteIDE is a simple, open source, cross-platform Go IDE. ☆`7,777`
*   [nsf/gocode (⭐5k)](https://github.com/nsf/gocode) — An autocompletion daemon for the Go programming language ☆`4,982`
*   [golang/vscode-go (⭐4.3k)](https://github.com/golang/vscode-go) — Go extension for Visual Studio Code ☆`4,283`
*   [dominikh/go-mode.el (⭐1.5k)](https://github.com/dominikh/go-mode.el) — Emacs mode for the Go programming language ☆`1,459`
*   [incu6us/goimports-reviser (⭐720)](https://github.com/incu6us/goimports-reviser) — Imports sorting and code formatting tool ☆`720`

<a id="go-tooling--generate-tools"></a>
**Generate Tools**

*   [xuri/xgen (⭐426)](https://github.com/xuri/xgen) — XSD parser and code generator ☆`426`
*   [kazhuravlev/options-gen (⭐112)](https://github.com/kazhuravlev/options-gen) — Codegen for functional options in go projects ☆`111`
*   [g4s8/envdoc (⭐101)](https://github.com/g4s8/envdoc) — Go tool to generate documentation for environment variables ☆`101`

<a id="go-tooling--go-tools"></a>
**Go Tools**

*   [go-delve/delve (⭐25k)](https://github.com/go-delve/delve) — Delve is a debugger for the Go programming language. ☆`24,986`
*   [go-swagger/go-swagger (⭐10k)](https://github.com/go-swagger/go-swagger) — Swagger 2.0 implementation for go ☆`10,006`
*   [ondrajz/go-callvis (⭐6.5k)](https://github.com/ondrajz/go-callvis) — Visualize call graph of a Go program using Graphviz ☆`6,525`
*   [Zxilly/go-size-analyzer (⭐2.2k)](https://github.com/Zxilly/go-size-analyzer) — Analyze compiled Go binary size ☆`2,198`
*   [safedep/vet (⭐1.1k)](https://github.com/safedep/vet) — Protect against malicious open source packages ☆`1,126`
*   [pointlander/peg (⭐1.1k)](https://github.com/pointlander/peg) — PEG parser generator for Go ☆`1,122`
*   [janpfeifer/gonb (⭐1.1k)](https://github.com/janpfeifer/gonb) — Go notebook kernel for Jupyter ☆`1,054`
*   [alajmo/sake (⭐754)](https://github.com/alajmo/sake) — Task runner for local and remote hosts ☆`754`
*   [goccmack/gocc (⭐665)](https://github.com/goccmack/gocc) — Parser and scanner generator ☆`665`
*   [iyashjayesh/monigo (⭐413)](https://github.com/iyashjayesh/monigo) — Performance monitoring library ☆`413`
*   [becheran/roumon (⭐237)](https://github.com/becheran/roumon) — Universal goroutine monitor using pprof and termui ☆`237`
*   [bitfield/gotestdox (⭐205)](https://github.com/bitfield/gotestdox) — A tool for formatting Go test results as readable documentation ☆`205`
*   [ahmedakef/gotutor (⭐90)](https://github.com/ahmedakef/gotutor) — Online Go Debugger & Visualizer ☆`90`
*   [bobg/modver (⭐23)](https://github.com/bobg/modver) — a tool that helps you obey semantic versioning rules in your Go module ☆`23`
*   [bobg/decouple (⭐37)](https://github.com/bobg/decouple) — find overspecified function parameters in Go code ☆`37`

## Hardware & IoT

<a id="hardware--iot--hardware"></a>
**Hardware**

*   [shirou/gopsutil (⭐12k)](https://github.com/shirou/gopsutil) — psutil for golang ☆`11,945`
*   [arduino/arduino-cli (⭐5.1k)](https://github.com/arduino/arduino-cli) — Arduino command line tool ☆`5,107`
*   [jaypipes/ghw (⭐1.9k)](https://github.com/jaypipes/ghw) — Go HardWare discovery/inspection library ☆`1,878`
*   [zcalusic/sysinfo (⭐581)](https://github.com/zcalusic/sysinfo) — Linux system information library ☆`582`

<a id="hardware--iot--iot"></a>
**IoT**

*   [hybridgroup/gobot (⭐9.5k)](https://github.com/hybridgroup/gobot) — Robotics and IoT framework ☆`9,503`
*   [lf-edge/ekuiper (⭐1.8k)](https://github.com/lf-edge/ekuiper) — Lightweight data stream processing engine for IoT edge ☆`1,756`
*   [rulego/rulego (⭐1.6k)](https://github.com/rulego/rulego) — Lightweight rule engine framework ☆`1,642`
*   [Edgenesis/shifu (⭐1.4k)](https://github.com/Edgenesis/shifu) — Kubernetes-native IoT gateway ☆`1,435`
*   [e154/smart-home (⭐101)](https://github.com/e154/smart-home) — software package for automation ☆`101`
*   [maxatome/go-vitotrol (⭐24)](https://github.com/maxatome/go-vitotrol) — golang client library to Viessmann Vitotrol web service ☆`24`

## Networking

<a id="networking--consensus"></a>
**Consensus**

*   [hashicorp/raft (⭐9.2k)](https://github.com/hashicorp/raft) — Golang implementation of the Raft consensus protocol ☆`9,184`
*   [etcd-io/raft (⭐1.2k)](https://github.com/etcd-io/raft) — Raft library for maintaining a replicated state machine ☆`1,164`
*   [vadiminshakov/committer (⭐45)](https://github.com/vadiminshakov/committer) — 2PC and 3PC protocols for Go ☆`45`

<a id="networking--dns"></a>
**DNS**

*   [coredns/coredns (⭐14k)](https://github.com/coredns/coredns) — CoreDNS is a DNS server that chains plugins ☆`14,488`
*   [miekg/dns (⭐8.8k)](https://github.com/miekg/dns) — DNS library in Go ☆`8,832`
*   [0xERR0R/blocky (⭐7.1k)](https://github.com/0xERR0R/blocky) — DNS ad-blocker for local networks ☆`7,293`
*   [mr-karan/doggo (⭐4.6k)](https://github.com/mr-karan/doggo) — Command-line DNS Client for Humans. Written in Golang ☆`4,575`
*   [hashicorp/mdns (⭐1.4k)](https://github.com/hashicorp/mdns) — Simple mDNS client/server library in Golang ☆`1,408`
*   [semihalev/sdns (⭐1.1k)](https://github.com/semihalev/sdns) — High-performance recursive DNS ☆`1,093`
*   [FenkoHQ/dnsmonster (⭐363)](https://github.com/FenkoHQ/dnsmonster) — Passive DNS Capture and Monitoring Toolkit ☆`364`
*   [joeig/go-powerdns (⭐106)](https://github.com/joeig/go-powerdns) — PowerDNS API client for Go (community project) ☆`106`

<a id="networking--distributed-utilities"></a>
**Distributed Utilities**

*   [luraproject/lura (⭐6.8k)](https://github.com/luraproject/lura) — Ultra-performant API gateway ☆`6,809`
*   [chrislusf/gleam (⭐3.6k)](https://github.com/chrislusf/gleam) — Distributed map/reduce in Go ☆`3,569`
*   [bsm/redislock (⭐1.8k)](https://github.com/bsm/redislock) — Simplified distributed locking implementation using Redis ☆`1,775`
*   [k8gb-io/k8gb (⭐1.4k)](https://github.com/k8gb-io/k8gb) — A cloud native Kubernetes Global Balancer ☆`1,361`
*   [temporalio/sdk-go (⭐1k)](https://github.com/temporalio/sdk-go) — Temporal Go SDK ☆`1,008`
*   [AppsFlyer/go-sundheit (⭐561)](https://github.com/AppsFlyer/go-sundheit) — Health checks library for Go ☆`561`
*   [tarmac-project/tarmac (⭐345)](https://github.com/tarmac-project/tarmac) — Functions as Monolith or Microservices ☆`345`
*   [capillariesio/capillaries (⭐74)](https://github.com/capillariesio/capillaries) — Distributed batch data processing framework ☆`74`
*   [pdupub/go-pdu (⭐50)](https://github.com/pdupub/go-pdu) — An PDU implementation in Go ☆`50`
*   [mbrostami/consistenthash (⭐35)](https://github.com/mbrostami/consistenthash) — Consistent hashing implementation ☆`35`

<a id="networking--http--proxy"></a>
**HTTP & Proxy**

*   [valyala/fasthttp (⭐24k)](https://github.com/valyala/fasthttp) — Fast HTTP package for Go ☆`23,522`
*   [elazarl/goproxy (⭐6.8k)](https://github.com/elazarl/goproxy) — An HTTP proxy library for Go ☆`6,782`
*   [wzshiming/httpproxy (⭐33)](https://github.com/wzshiming/httpproxy) — HTTP proxy handler and dialer ☆`33`

<a id="networking--http-clients"></a>
**HTTP Clients**

*   [go-resty/resty (⭐12k)](https://github.com/go-resty/resty) — Simple HTTP, REST, and SSE client library for Go ☆`11,832`
*   [imroc/req (⭐4.9k)](https://github.com/imroc/req) — Simple Go HTTP client with Black Magic ☆`4,879`
*   [gojek/heimdall (⭐2.8k)](https://github.com/gojek/heimdall) — An enhanced HTTP client for Go ☆`2,776`
*   [hashicorp/go-retryablehttp (⭐2.4k)](https://github.com/hashicorp/go-retryablehttp) — Retryable HTTP client in Go ☆`2,365`
*   [bogdanfinn/tls-client (⭐2k)](https://github.com/bogdanfinn/tls-client) — HTTP client with TLS fingerprint spoofing ☆`1,965`
*   [dghubble/sling (⭐1.7k)](https://github.com/dghubble/sling) — A Go HTTP client library for creating and sending API requests ☆`1,719`
*   [gophertools/requests (⭐1.7k)](https://github.com/gophertools/requests) — HTTP requests for Gophers ☆`1,672`
*   [Noooste/azuretls-client (⭐475)](https://github.com/Noooste/azuretls-client) — HTTP client to spoof TLS/JA3 fingerprint ☆`475`
*   [opus-domini/fast-shot (⭐127)](https://github.com/opus-domini/fast-shot) — Fluent HTTP client for Go ☆`128`
*   [NdoleStudio/go-otelroundtripper (⭐88)](https://github.com/NdoleStudio/go-otelroundtripper) — OpenTelemetry metrics for HTTP clients ☆`88`
*   [go-zoox/fetch (⭐90)](https://github.com/go-zoox/fetch) — Powerful HTTP client for Go ☆`91`
*   [rezmoss/axios4go (⭐39)](https://github.com/rezmoss/axios4go) — Axios-inspired HTTP client ☆`39`
*   [lib4u/fake-useragent (⭐19)](https://github.com/lib4u/fake-useragent) — Current real-world user-agent faker for HTTP clients ☆`19`

<a id="networking--servers"></a>
**Servers**

*   [caddyserver/caddy (⭐80k)](https://github.com/caddyserver/caddy) — Multi-platform web server with HTTPS ☆`80,020`
*   [etcd-io/etcd (⭐53k)](https://github.com/etcd-io/etcd) — Distributed key-value store ☆`52,700`
*   [drakkan/sftpgo (⭐13k)](https://github.com/drakkan/sftpgo) — Full-featured SFTP/FTP/HTTP server ☆`12,902`
*   [adnanh/webhook (⭐12k)](https://github.com/adnanh/webhook) — Lightweight webhook server ☆`12,250`
*   [roadrunner-server/roadrunner (⭐8.5k)](https://github.com/roadrunner-server/roadrunner) — High-performance PHP application server ☆`8,523`
*   [easegress-io/easegress (⭐5.9k)](https://github.com/easegress-io/easegress) — A Cloud Native traffic orchestration system. (CNCF Project) ☆`5,867`
*   [charmbracelet/wish (⭐5.6k)](https://github.com/charmbracelet/wish) — Make SSH apps, just like that! ☆`5,627`
*   [flipt-io/flipt (⭐5k)](https://github.com/flipt-io/flipt) — Enterprise-ready, Git native feature management solution ☆`4,959`
*   [getfider/fider (⭐4.6k)](https://github.com/getfider/fider) — Open platform to collect and prioritize feedback ☆`4,668`
*   [xyproto/algernon (⭐3k)](https://github.com/xyproto/algernon) — Web server with Lua and Markdown ☆`3,030`
*   [openflagr/flagr (⭐2.6k)](https://github.com/openflagr/flagr) — Feature flagging and A/B testing ☆`2,617`
*   [thomaspoignant/go-feature-flag (⭐2.1k)](https://github.com/thomaspoignant/go-feature-flag) — Open source feature flag solution ☆`2,156`
*   [msoap/shell2http (⭐1.5k)](https://github.com/msoap/shell2http) — Executing shell commands via HTTP server ☆`1,519`
*   [openrundev/openrun (⭐1k)](https://github.com/openrundev/openrun) — Open source Cloud Run alternative ☆`1,010`
*   [webhookx-io/webhookx (⭐301)](https://github.com/webhookx-io/webhookx) — The Next-Generation Webhooks Gateway. ☆`301`
*   [blind-oracle/cortex-tenant (⭐142)](https://github.com/blind-oracle/cortex-tenant) — Prometheus proxy with tenant ID injection ☆`143`
*   [baalimago/wd-41 (⭐153)](https://github.com/baalimago/wd-41) — Web-Development 41, a static web server with live-reload ☆`153`
*   [42atomys/webhooked (⭐43)](https://github.com/42atomys/webhooked) — A webhook receiver on steroids. ☆`43`

<a id="networking--network-utilities"></a>
**Network Utilities**

*   [fortio/fortio (⭐3.7k)](https://github.com/fortio/fortio) — Load testing and echo server ☆`3,741`
*   [hashicorp/go-getter (⭐1.8k)](https://github.com/hashicorp/go-getter) — Download files from URLs ☆`1,829`
*   [TimothyYe/godns (⭐1.8k)](https://github.com/TimothyYe/godns) — Dynamic DNS client for multiple providers ☆`1,788`
*   [cavaliergopher/grab (⭐1.5k)](https://github.com/cavaliergopher/grab) — Download manager package ☆`1,486`
*   [schollz/peerdiscovery (⭐678)](https://github.com/schollz/peerdiscovery) — Cross-platform local peer discovery ☆`678`
*   [fclairamb/ftpserverlib (⭐479)](https://github.com/fclairamb/ftpserverlib) — FTP server library for Go ☆`480`
*   [skibish/ddns (⭐268)](https://github.com/skibish/ddns) — Personal DDNS client with Digital Ocean Networking DNS as backend. ☆`268`
*   [assafmo/joincap (⭐218)](https://github.com/assafmo/joincap) — Merge pcap files ☆`218`
*   [gaissmai/bart (⭐175)](https://github.com/gaissmai/bart) — Balanced routing table ☆`178`
*   [c-robinson/iplib (⭐153)](https://github.com/c-robinson/iplib) — A library for working with IP addresses and networks in Go ☆`153`
*   [alegrey91/fwdctl (⭐72)](https://github.com/alegrey91/fwdctl) — Manage IPTables forwards via CLI ☆`72`

<a id="networking--p2p--torrent"></a>
**P2P & Torrent**

*   [anacrolix/torrent (⭐6.1k)](https://github.com/anacrolix/torrent) — Full-featured BitTorrent client package and utilities ☆`6,144`
*   [dragonflyoss/dragonfly (⭐3.4k)](https://github.com/dragonflyoss/dragonfly) — P2P-based container image distribution ☆`3,376`
*   [cenkalti/rain (⭐1.1k)](https://github.com/cenkalti/rain) — BitTorrent client and library in Go ☆`1,150`
*   [anacrolix/dht (⭐363)](https://github.com/anacrolix/dht) — DHT for BitTorrent ☆`363`

<a id="networking--protocols"></a>
**Protocols**

*   [pion/webrtc (⭐17k)](https://github.com/pion/webrtc) — Pure Go implementation of the WebRTC API ☆`16,944`
*   [quic-go/quic-go (⭐12k)](https://github.com/quic-go/quic-go) — A production-ready QUIC implementation in pure Go ☆`11,873`
*   [google/gopacket (⭐6.8k)](https://github.com/google/gopacket) — Provides packet processing capabilities for Go ☆`6,799`
*   [osrg/gobgp (⭐4.1k)](https://github.com/osrg/gobgp) — BGP implemented in the Go Programming Language ☆`4,126`
*   [lxzan/gws (⭐1.8k)](https://github.com/lxzan/gws) — Fast websocket server and client ☆`1,811`
*   [gosnmp/gosnmp (⭐1.3k)](https://github.com/gosnmp/gosnmp) — An SNMP library written in Go ☆`1,262`
*   [bluenviron/gortsplib (⭐947)](https://github.com/bluenviron/gortsplib) — RTSP client and server library for the Go programming language ☆`951`
*   [ccding/go-stun (⭐720)](https://github.com/ccding/go-stun) — A go implementation of the STUN client (RFC 3489 and RFC 5389) ☆`721`
*   [google/gnxi (⭐288)](https://github.com/google/gnxi) — gNXI Tools - gRPC Network Management/Operations Interface Tools ☆`288`
*   [jeroenrinzema/psql-wire (⭐241)](https://github.com/jeroenrinzema/psql-wire) — PostgreSQL wire protocol for Go ☆`242`
*   [jimlambrt/gldap (⭐122)](https://github.com/jimlambrt/gldap) — Build LDAP services w/ Go ☆`122`
*   [soypat/natiu-mqtt (⭐106)](https://github.com/soypat/natiu-mqtt) — Extensible MQTT for embedded systems ☆`106`

<a id="networking--rpc"></a>
**RPC**

*   [grpc/grpc-go (⭐23k)](https://github.com/grpc/grpc-go) — The Go language implementation of gRPC. HTTP/2 based RPC ☆`23,135`
*   [lesismal/arpc (⭐1.1k)](https://github.com/lesismal/arpc) — Two-way RPC with broadcast support ☆`1,090`
*   [ybbus/jsonrpc (⭐372)](https://github.com/ybbus/jsonrpc) — A simple go implementation of json rpc 2.0 client over http ☆`372`
*   [osamingo/jsonrpc (⭐193)](https://github.com/osamingo/jsonrpc) — The jsonrpc package helps implement of JSON-RPC 2.0 ☆`193`

<a id="networking--ssh--sftp"></a>
**SSH & SFTP**

*   [gliderlabs/ssh (⭐4.2k)](https://github.com/gliderlabs/ssh) — Easy SSH servers in Golang ☆`4,200`
*   [pkg/sftp (⭐1.7k)](https://github.com/pkg/sftp) — SFTP support for the go.crypto/ssh package ☆`1,672`
*   [masterzen/winrm (⭐481)](https://github.com/masterzen/winrm) — Windows remote command library ☆`482`

<a id="networking--tcpudp-frameworks"></a>
**TCP/UDP Frameworks**

*   [panjf2000/gnet (⭐11k)](https://github.com/panjf2000/gnet) — High-performance event-loop network ☆`11,280`
*   [xtaci/kcp-go (⭐4.6k)](https://github.com/xtaci/kcp-go) — Reliable UDP library for Go, with error correction ☆`4,555`
*   [cloudwego/netpoll (⭐4.6k)](https://github.com/cloudwego/netpoll) — High-performance I/O framework ☆`4,617`
*   [lesismal/nbio (⭐2.8k)](https://github.com/lesismal/nbio) — High-performance network library ☆`2,756`
*   [xtaci/gaio (⭐917)](https://github.com/xtaci/gaio) — High-performance, minimalist async-io (proactor) networking for Golang. ☆`916`
*   [cheng-zhongliang/event (⭐119)](https://github.com/cheng-zhongliang/event) — Simple I/O event notification library wirtten in Golang ☆`119`
*   [fish-tennis/gnet (⭐27)](https://github.com/fish-tennis/gnet) — high performance net library for game server ☆`27`

<a id="networking--vpn--tunneling"></a>
**VPN & Tunneling**

*   [fatedier/frp (⭐111k)](https://github.com/fatedier/frp) — Reverse proxy for a server behind NAT ☆`111,041`
*   [juanfont/headscale (⭐47k)](https://github.com/juanfont/headscale) — Self-hosted control server for Tailscale ☆`46,506`
*   [tailscale/tailscale (⭐40k)](https://github.com/tailscale/tailscale) — The easiest, most secure way to use WireGuard and 2FA. ☆`40,385`
*   [netbirdio/netbird (⭐32k)](https://github.com/netbirdio/netbird) — Mesh network across machines you control ☆`31,566`
*   [slackhq/nebula (⭐19k)](https://github.com/slackhq/nebula) — Overlay network for hosts you control ☆`18,603`
*   [cloudflare/cloudflared (⭐17k)](https://github.com/cloudflare/cloudflared) — Cloudflare Tunnel client ☆`16,937`
*   [xjasonlyu/tun2socks (⭐5.6k)](https://github.com/xjasonlyu/tun2socks) — TUN to SOCKS proxy ☆`5,607`
*   [NodePassProject/nodepass (⭐298)](https://github.com/NodePassProject/nodepass) — Secure TCP/UDP tunneling with TLS ☆`300`

## Queues & Pub/Sub

<a id="queues--pubsub--brokers"></a>
**Brokers**

*   [nats-io/nats-server (⭐21k)](https://github.com/nats-io/nats-server) — High-performance NATS message server ☆`21,342`
*   [emitter-io/emitter (⭐4k)](https://github.com/emitter-io/emitter) — High-performance pub/sub broker ☆`4,010`
*   [mochi-mqtt/server (⭐2k)](https://github.com/mochi-mqtt/server) — Embeddable MQTT v5 broker ☆`1,971`

<a id="queues--pubsub--clients--libraries"></a>
**Clients & Libraries**

*   [hibiken/asynq (⭐14k)](https://github.com/hibiken/asynq) — Simple, reliable, and efficient distributed task queue in Go ☆`13,864`
*   [IBM/sarama (⭐13k)](https://github.com/IBM/sarama) — Sarama is a Go library for Apache Kafka. ☆`12,524`
*   [centrifugal/centrifugo (⭐11k)](https://github.com/centrifugal/centrifugo) — Scalable real-time messaging server ☆`11,073`
*   [ThreeDotsLabs/watermill (⭐10k)](https://github.com/ThreeDotsLabs/watermill) — Building event-driven applications the easy way in Go. ☆`9,983`
*   [appleboy/gorush (⭐8.8k)](https://github.com/appleboy/gorush) — A push notification server written in Go (Golang). ☆`8,806`
*   [RichardKnop/machinery (⭐8k)](https://github.com/RichardKnop/machinery) — Async task queue with message passing ☆`7,979`
*   [nats-io/nats.go (⭐6.8k)](https://github.com/nats-io/nats.go) — Golang client for NATS, the cloud native messaging system. ☆`6,826`
*   [dunglas/mercure (⭐5.4k)](https://github.com/dunglas/mercure) — Server-Sent Events hub ☆`5,372`
*   [confluentinc/confluent-kafka-go (⭐5.2k)](https://github.com/confluentinc/confluent-kafka-go) — Confluent's Apache Kafka Golang client ☆`5,177`
*   [olahol/melody (⭐4.1k)](https://github.com/olahol/melody) — Minimalist websocket framework for Go ☆`4,076`
*   [sideshow/apns2 (⭐3.2k)](https://github.com/sideshow/apns2) — Apple Push Notification Service ☆`3,189`
*   [lovoo/goka (⭐2.6k)](https://github.com/lovoo/goka) — Kafka stream processing library ☆`2,552`
*   [rabbitmq/amqp091-go (⭐2k)](https://github.com/rabbitmq/amqp091-go) — An AMQP 0-9-1 Go client maintained by the RabbitMQ team ☆`2,046`
*   [timbray/quamina (⭐510)](https://github.com/timbray/quamina) — Fast pattern-matching library ☆`511`
*   [cskr/pubsub (⭐453)](https://github.com/cskr/pubsub) — A simple pubsub package for go. ☆`453`
*   [jandelgado/rabtap (⭐289)](https://github.com/jandelgado/rabtap) — RabbitMQ wire tap and swiss army knife ☆`289`
*   [mehdihadeli/Go-MediatR (⭐282)](https://github.com/mehdihadeli/Go-MediatR) — Mediator pattern for CQRS ☆`283`
*   [goptics/varmq (⭐209)](https://github.com/goptics/varmq) — Zero-dep message queue library ☆`210`
*   [oagudo/outbox (⭐139)](https://github.com/oagudo/outbox) — Transactional outbox pattern ☆`140`
*   [hyperonym/ratus (⭐127)](https://github.com/hyperonym/ratus) — RESTful async task queue server ☆`127`
*   [Protocol-Lattice/GoEventBus (⭐77)](https://github.com/Protocol-Lattice/GoEventBus) — High-performance Go event bus with a decision layer ☆`75`
*   [jirenius/go-res (⭐70)](https://github.com/jirenius/go-res) — RES Service protocol library for Go ☆`70`
*   [SchwarzDigits/hypermatch (⭐40)](https://github.com/SchwarzDigits/hypermatch) — High-performance rule matching ☆`41`

## Science

*   [gonum/gonum (⭐8.5k)](https://github.com/gonum/gonum) — Numeric libraries for Go ☆`8,466`
*   [gonum/plot (⭐3k)](https://github.com/gonum/plot) — Plotting and visualization ☆`2,972`
*   [paulmach/orb (⭐1.1k)](https://github.com/paulmach/orb) — 2D geometry types and utilities ☆`1,145`
*   [madelynnblue/go-dsp (⭐912)](https://github.com/madelynnblue/go-dsp) — Digital Signal Processing for Go ☆`912`
*   [bebop/poly (⭐740)](https://github.com/bebop/poly) — Synthetic biology library for Go ☆`740`
*   [DavidBelicza/TextRank (⭐224)](https://github.com/DavidBelicza/TextRank) — TextRank summarization and keyphrase extraction ☆`225`
*   [hmdsefi/gograph (⭐150)](https://github.com/hmdsefi/gograph) — Generic graph algorithms library ☆`151`
*   [claygod/PiHex (⭐20)](https://github.com/claygod/PiHex) — Generate hexadecimal Pi digits ☆`20`

## Scripting

<a id="scripting--embeddable-languages"></a>
**Embeddable Languages**

*   [php/frankenphp (⭐12k)](https://github.com/php/frankenphp) — The modern PHP app server ☆`11,578`
*   [expr-lang/expr (⭐8.1k)](https://github.com/expr-lang/expr) — Expression evaluation for Go ☆`8,098`
*   [dop251/goja (⭐7.2k)](https://github.com/dop251/goja) — ECMAScript engine in pure Go ☆`7,216`
*   [yuin/gopher-lua (⭐7k)](https://github.com/yuin/gopher-lua) — Lua VM and compiler in Go ☆`7,016`
*   [d5/tengo (⭐3.8k)](https://github.com/d5/tengo) — Fast script language for Go ☆`3,850`
*   [Shopify/go-lua (⭐3.5k)](https://github.com/Shopify/go-lua) — Lua VM in Go ☆`3,469`
*   [cel-expr/cel-go (⭐3.2k)](https://github.com/cel-expr/cel-go) — Common Expression Language for Go ☆`3,173`
*   [google/starlark-go (⭐2.8k)](https://github.com/google/starlark-go) — Starlark config language in Go ☆`2,807`
*   [metacall/core (⭐1.8k)](https://github.com/metacall/core) — Polyglot programming runtime ☆`1,835`
*   [wa-lang/wa (⭐1.8k)](https://github.com/wa-lang/wa) — The Wa Programming Language ☆`1,771`
*   [mattn/anko (⭐1.6k)](https://github.com/mattn/anko) — Scriptable interpreter in Go ☆`1,588`
*   [PaesslerAG/gval (⭐819)](https://github.com/PaesslerAG/gval) — Expression evaluation in Go ☆`820`
*   [ichiban/prolog (⭐742)](https://github.com/ichiban/prolog) — Prolog scripting engine for Go ☆`742`
*   [aarzilli/golua (⭐701)](https://github.com/aarzilli/golua) — Lua C API bindings for Go ☆`701`
*   [1set/starlet (⭐51)](https://github.com/1set/starlet) — Starlark wrapper with batteries ☆`51`

<a id="scripting--code-generators"></a>
**Code Generators**

*   [oapi-codegen/oapi-codegen (⭐8.7k)](https://github.com/oapi-codegen/oapi-codegen) — Generate Go code from OpenAPI 3 specs ☆`8,688`
*   [dave/jennifer (⭐3.6k)](https://github.com/dave/jennifer) — Code generator for Go ☆`3,642`
*   [hexdigest/gowrap (⭐1.3k)](https://github.com/hexdigest/gowrap) — Generate interface decorators ☆`1,342`
*   [abice/go-enum (⭐963)](https://github.com/abice/go-enum) — Enum generator for Go ☆`963`
*   [jmattheis/goverter (⭐889)](https://github.com/jmattheis/goverter) — Generate type-safe converters ☆`891`
*   [rjeczalik/interfaces (⭐431)](https://github.com/rjeczalik/interfaces) — Code generation tools for Go ☆`431`
*   [switchupcb/copygen (⭐406)](https://github.com/switchupcb/copygen) — Copy values between types ☆`406`
*   [reedom/convergen (⭐51)](https://github.com/reedom/convergen) — Type-to-type copy code generator ☆`51`

## Security

<a id="security--certificates"></a>
**Certificates**

*   [go-acme/lego (⭐10k)](https://github.com/go-acme/lego) — Let's Encrypt/ACME client and library written in Go ☆`10,074`
*   [smallstep/certificates (⭐9.1k)](https://github.com/smallstep/certificates) — Private certificate authority and ACME server ☆`9,136`
*   [caddyserver/certmagic (⭐5.6k)](https://github.com/caddyserver/certmagic) — Automatic HTTPS certificate management ☆`5,625`
*   [tg123/go-htpasswd (⭐50)](https://github.com/tg123/go-htpasswd) — Apache htpasswd Parser for Go. ☆`50`
*   [adrianosela/sslmgr (⭐33)](https://github.com/adrianosela/sslmgr) — SSL certificate abstraction ☆`33`

<a id="security--cryptography"></a>
**Cryptography**

*   [FiloSottile/age (⭐24k)](https://github.com/FiloSottile/age) — Simple encryption tool ☆`24,763`
*   [authzed/spicedb (⭐7.2k)](https://github.com/authzed/spicedb) — Zanzibar-inspired permissions DB ☆`7,265`
*   [rfjakob/gocryptfs (⭐4.8k)](https://github.com/rfjakob/gocryptfs) — Encrypted overlay filesystem written in Go ☆`4,823`
*   [awnumar/memguard (⭐2.8k)](https://github.com/awnumar/memguard) — Software sandbox for storage of sensitive information in memory. ☆`2,771`
*   [cossacklabs/themis (⭐2k)](https://github.com/cossacklabs/themis) — Cryptographic framework for data protection ☆`1,984`
*   [dromara/dongle (⭐1.1k)](https://github.com/dromara/dongle) — A simple, semantic and developer-friendly crypto package for golang ☆`1,104`
*   [anatol/booster (⭐694)](https://github.com/anatol/booster) — Fast and secure initramfs generator ☆`695`
*   [kevinburke/nacl (⭐552)](https://github.com/kevinburke/nacl) — Pure Go implementation of the NaCL set of API's ☆`552`
*   [ssh-vault/ssh-vault (⭐512)](https://github.com/ssh-vault/ssh-vault) — encrypt/decrypt using ssh keys ☆`512`
*   [number571/go-peer (⭐326)](https://github.com/number571/go-peer) — Secure decentralized networking ☆`326`
*   [lingrino/vaku (⭐162)](https://github.com/lingrino/vaku) — Extended Vault API and CLI ☆`161`
*   [anatol/luks.go (⭐100)](https://github.com/anatol/luks.go) — Pure Golang library to manage LUKS partitions ☆`100`
*   [zitadel/passwap (⭐78)](https://github.com/zitadel/passwap) — Unified password hashing ☆`79`
*   [andskur/argon2-hashing (⭐25)](https://github.com/andskur/argon2-hashing) — Argon2 password hashing ☆`25`

<a id="security--waf--protection"></a>
**WAF & Protection**

*   [Ullaakut/cameradar (⭐5.4k)](https://github.com/Ullaakut/cameradar) — Cameradar hacks its way into RTSP videosurveillance cameras ☆`5,418`
*   [corazawaf/coraza (⭐4.1k)](https://github.com/corazawaf/coraza) — ModSecurity-compatible WAF in Go ☆`4,083`
*   [mojocn/base64Captcha (⭐2.4k)](https://github.com/mojocn/base64Captcha) — captcha of base64 image string ☆`2,363`
*   [unrolled/secure (⭐2.4k)](https://github.com/unrolled/secure) — HTTP middleware for Go that facilitates some quick security wins. ☆`2,361`
*   [beelzebub-labs/beelzebub (⭐2.3k)](https://github.com/beelzebub-labs/beelzebub) — AI-powered honeypot framework ☆`2,284`
*   [securitybunker/databunker (⭐1.5k)](https://github.com/securitybunker/databunker) — Secure vault for PII/PHI/KYC records ☆`1,499`
*   [cossacklabs/acra (⭐1.5k)](https://github.com/cossacklabs/acra) — Database security proxy ☆`1,501`
*   [hillu/go-yara (⭐390)](https://github.com/hillu/go-yara) — Go bindings for YARA ☆`390`
*   [steambap/captcha (⭐163)](https://github.com/steambap/captcha) — Easy captcha library ☆`163`

<a id="security--zero-trust"></a>
**Zero Trust**

*   [sigstore/cosign (⭐6.5k)](https://github.com/sigstore/cosign) — Code signing and transparency for containers and binaries ☆`6,506`
*   [openziti/ziti (⭐4.5k)](https://github.com/openziti/ziti) — Zero trust networking platform ☆`4,526`
*   [spiffe/spire (⭐2.6k)](https://github.com/spiffe/spire) — The SPIFFE Runtime Environment ☆`2,651`
*   [philips-labs/spiffe-vault (⭐101)](https://github.com/philips-labs/spiffe-vault) — SPIFFE plus Vault for secretless authentication ☆`101`

## Testing & Quality

<a id="testing--quality--benchmarks"></a>
**Benchmarks**

*   [smallnest/go-web-framework-benchmark (⭐2.1k)](https://github.com/smallnest/go-web-framework-benchmark) — Web framework benchmarks ☆`2,129`
*   [alecthomas/go\_serialization\_benchmarks (⭐1.6k)](https://github.com/alecthomas/go_serialization_benchmarks) — Serialization benchmarks for Go ☆`1,624`
*   [SimonWaldherr/golang-benchmarks (⭐144)](https://github.com/SimonWaldherr/golang-benchmarks) — Go(lang) benchmarks - (measure the speed of golang) ☆`144`

<a id="testing--quality--code-analysis"></a>
**Code Analysis**

*   [golangci/golangci-lint (⭐20k)](https://github.com/golangci/golangci-lint) — Fast linters runner for Go ☆`19,570`
*   [boyter/scc (⭐8.9k)](https://github.com/boyter/scc) — Fast code counter and stats ☆`8,925`
*   [revive-lint/revive (⭐5.6k)](https://github.com/revive-lint/revive) — Fast, extensible Go linter ☆`5,575`
*   [kisielk/errcheck (⭐2.5k)](https://github.com/kisielk/errcheck) — errcheck checks that you checked errors. ☆`2,536`
*   [go-critic/go-critic (⭐2.1k)](https://github.com/go-critic/go-critic) — The most opinionated Go source code linter for code audit. ☆`2,084`
*   [daveshanley/vacuum (⭐1.2k)](https://github.com/daveshanley/vacuum) — Fast OpenAPI linter ☆`1,160`
*   [mdempsky/unconvert (⭐389)](https://github.com/mdempsky/unconvert) — Remove unnecessary type conversions ☆`391`
*   [tomarrell/wrapcheck (⭐374)](https://github.com/tomarrell/wrapcheck) — Check errors are wrapped ☆`375`
*   [mibk/dupl (⭐371)](https://github.com/mibk/dupl) — Code clone detection tool ☆`372`
*   [shurcooL/gostatus (⭐246)](https://github.com/shurcooL/gostatus) — Show status of Go repositories ☆`246`
*   [Antonboom/testifylint (⭐173)](https://github.com/Antonboom/testifylint) — Linter for testify usage ☆`174`
*   [Crocmagnon/fatcontext (⭐83)](https://github.com/Crocmagnon/fatcontext) — Detect nested contexts in loops ☆`83`
*   [antham/ghokin (⭐59)](https://github.com/antham/ghokin) — Parallelized Gherkin formatter ☆`59`
*   [borovikovd/gomsort (⭐26)](https://github.com/borovikovd/gomsort) — Go msort - linter that sorts methods ☆`26`
*   [sashamelentyev/usestdlibvars (⭐48)](https://github.com/sashamelentyev/usestdlibvars) — Linter for stdlib variables usage ☆`48`

<a id="testing--quality--mock"></a>
**Mock**

*   [vektra/mockery (⭐7.2k)](https://github.com/vektra/mockery) — Mock code autogenerator for Go ☆`7,186`
*   [DATA-DOG/go-sqlmock (⭐6.6k)](https://github.com/DATA-DOG/go-sqlmock) — SQL mock driver for testing ☆`6,575`
*   [brianvoe/gofakeit (⭐5.4k)](https://github.com/brianvoe/gofakeit) — Random fake data generator written in go ☆`5,411`
*   [uber-go/mock (⭐3.4k)](https://github.com/uber-go/mock) — GoMock is a mocking framework for the Go programming language. ☆`3,436`
*   [SpectoLabs/hoverfly (⭐2.5k)](https://github.com/SpectoLabs/hoverfly) — API simulation and virtualization ☆`2,533`
*   [matryer/moq (⭐2.2k)](https://github.com/matryer/moq) — Interface mocking via go generate ☆`2,208`
*   [jarcoal/httpmock (⭐2.1k)](https://github.com/jarcoal/httpmock) — HTTP mocking for Go ☆`2,078`
*   [maxbrunsfeld/counterfeiter (⭐1.1k)](https://github.com/maxbrunsfeld/counterfeiter) — Generate type-safe test doubles ☆`1,148`
*   [gojuno/minimock (⭐752)](https://github.com/gojuno/minimock) — Powerful mock generator ☆`753`
*   [DATA-DOG/go-txdb (⭐749)](https://github.com/DATA-DOG/go-txdb) — Transaction-isolated SQL driver ☆`749`
*   [pashagolub/pgxmock (⭐600)](https://github.com/pashagolub/pgxmock) — pgx mock driver for testing ☆`600`
*   [xhd2015/xgo (⭐431)](https://github.com/xhd2015/xgo) — All-in-one Go testing library ☆`431`
*   [seborama/govcr (⭐200)](https://github.com/seborama/govcr) — Record and replay HTTP interactions ☆`200`
*   [mocktools/go-smtp-mock (⭐170)](https://github.com/mocktools/go-smtp-mock) — SMTP mock server for testing ☆`170`
*   [elgohr/go-localstack (⭐88)](https://github.com/elgohr/go-localstack) — Go wrapper for LocalStack ☆`89`

<a id="testing--quality--performance"></a>
**Performance**

*   [jaegertracing/jaeger (⭐23k)](https://github.com/jaegertracing/jaeger) — Distributed tracing platform ☆`23,488`
*   [pixie-io/pixie (⭐6.6k)](https://github.com/pixie-io/pixie) — Kubernetes-native observability ☆`6,564`
*   [arl/statsviz (⭐3.6k)](https://github.com/arl/statsviz) — Visualize Go runtime metrics ☆`3,649`
*   [nikolaydubina/go-instrument (⭐302)](https://github.com/nikolaydubina/go-instrument) — Add trace spans to Go functions ☆`303`
*   [joetifa2003/mm-go (⭐196)](https://github.com/joetifa2003/mm-go) — Manual memory management for Go ☆`196`

<a id="testing--quality--browser-automation"></a>
**Browser Automation**

*   [chromedp/chromedp (⭐13k)](https://github.com/chromedp/chromedp) — Chrome DevTools Protocol driver ☆`13,395`
*   [go-rod/rod (⭐7.2k)](https://github.com/go-rod/rod) — Chrome DevTools driver for scraping ☆`7,164`
*   [sensepost/gowitness (⭐4.6k)](https://github.com/sensepost/gowitness) — Web screenshot utility with Chrome ☆`4,577`
*   [mxschmitt/playwright-go (⭐3.5k)](https://github.com/mxschmitt/playwright-go) — Browser automation for Chromium, Firefox, WebKit ☆`3,553`
*   [mafredri/cdp (⭐795)](https://github.com/mafredri/cdp) — Chrome DevTools Protocol bindings ☆`794`

<a id="testing--quality--testing-frameworks"></a>
**Testing Frameworks**

*   [stretchr/testify (⭐26k)](https://github.com/stretchr/testify) — Assertions and mocks for testing ☆`26,264`
*   [keploy/keploy (⭐20k)](https://github.com/keploy/keploy) — API testing with auto mocks ☆`20,113`
*   [Shopify/toxiproxy (⭐13k)](https://github.com/Shopify/toxiproxy) — TCP proxy for chaos testing ☆`12,575`
*   [testcontainers/testcontainers-go (⭐5k)](https://github.com/testcontainers/testcontainers-go) — Docker containers for integration tests ☆`5,056`
*   [google/go-cmp (⭐4.7k)](https://github.com/google/go-cmp) — Package for comparing Go values in tests ☆`4,686`
*   [cucumber/godog (⭐2.7k)](https://github.com/cucumber/godog) — Cucumber for golang ☆`2,694`
*   [gavv/httpexpect (⭐2.7k)](https://github.com/gavv/httpexpect) — End-to-end HTTP and REST API testing for Go. ☆`2,724`
*   [orlangure/gnomock (⭐1.5k)](https://github.com/orlangure/gnomock) — Test with ephemeral Docker containers ☆`1,486`
*   [dnaeon/go-vcr (⭐1.4k)](https://github.com/dnaeon/go-vcr) — Record and replay HTTP for tests ☆`1,401`
*   [fergusstrange/embedded-postgres (⭐1.3k)](https://github.com/fergusstrange/embedded-postgres) — Embedded PostgreSQL for testing ☆`1,264`
*   [go-testfixtures/testfixtures (⭐1.2k)](https://github.com/go-testfixtures/testfixtures) — Rails-like test fixtures for Go ☆`1,240`
*   [chapar-rest/chapar (⭐751)](https://github.com/chapar-rest/chapar) — API testing for HTTP and gRPC ☆`764`
*   [gotestyourself/gotest.tools (⭐576)](https://github.com/gotestyourself/gotest.tools) — Testing utilities for Go ☆`577`
*   [maxatome/go-testdeep (⭐464)](https://github.com/maxatome/go-testdeep) — Flexible deep comparison in tests ☆`465`
*   [appleboy/gofight (⭐445)](https://github.com/appleboy/gofight) — Testing API Handler written in Golang. ☆`445`
*   [viant/endly (⭐269)](https://github.com/viant/endly) — End to end functional test and automation framework ☆`268`
*   [ysmood/got (⭐265)](https://github.com/ysmood/got) — An enjoyable golang test framework. ☆`265`
*   [kinbiko/jsonassert (⭐145)](https://github.com/kinbiko/jsonassert) — JSON assertion library for tests ☆`145`
*   [earthboundkid/be (⭐134)](https://github.com/earthboundkid/be) — The Go test helper for minimalists ☆`134`
*   [corbym/gocrest (⭐107)](https://github.com/corbym/gocrest) — GoCrest - Hamcrest-like matchers for Go ☆`107`
*   [hedhyw/gherkingen (⭐99)](https://github.com/hedhyw/gherkingen) — Behaviour Driven Development tests generator for Golang ☆`99`
*   [madflojo/testcerts (⭐84)](https://github.com/madflojo/testcerts) — Generate test certificates on the fly ☆`84`
*   [viant/dsunit (⭐47)](https://github.com/viant/dsunit) — Datastore Testibility ☆`47`
*   [go-restit/restit (⭐54)](https://github.com/go-restit/restit) — A Go library help testing your RESTful API application ☆`54`
*   [rekby/fixenv (⭐35)](https://github.com/rekby/fixenv) — Pytest-inspired fixture caching for Go tests ☆`35`
*   [abecodes/dft (⭐19)](https://github.com/abecodes/dft) — Docker wrapper for testing ☆`19`

<a id="testing--quality--testing-utilities"></a>
**Testing Utilities**

*   [pingcap/failpoint (⭐898)](https://github.com/pingcap/failpoint) — Failpoint implementation for Go ☆`898`

<a id="testing--quality--validation"></a>
**Validation**

*   [go-playground/validator (⭐20k)](https://github.com/go-playground/validator) — Struct and field validation for Go ☆`20,245`
*   [Oudwins/zog (⭐1.2k)](https://github.com/Oudwins/zog) — Zod-inspired schema validation ☆`1,223`
*   [gookit/validate (⭐1.2k)](https://github.com/gookit/validate) — Struct and data validation ☆`1,167`
*   [twharmon/govalid (⭐120)](https://github.com/twharmon/govalid) — Struct validation using tags ☆`120`
*   [osamingo/checkdigit (⭐114)](https://github.com/osamingo/checkdigit) — Check digit algorithms ☆`114`
*   [marrow16/valix (⭐32)](https://github.com/marrow16/valix) — Request validation package ☆`32`

## Text & NLP

<a id="text--nlp--formatters"></a>
**Formatters**

*   [dustin/go-humanize (⭐4.9k)](https://github.com/dustin/go-humanize) — Human-friendly unit formatting ☆`4,862`
*   [neilotoole/sq (⭐2.6k)](https://github.com/neilotoole/sq) — SQL data wrangler ☆`2,579`
*   [bojanz/address (⭐86)](https://github.com/bojanz/address) — Address handling for Go ☆`86`

<a id="text--nlp--markup-languages"></a>
**Markup Languages**

*   [yuin/goldmark (⭐5.1k)](https://github.com/yuin/goldmark) — Markdown parser for Go ☆`5,125`
*   [BurntSushi/toml (⭐5k)](https://github.com/BurntSushi/toml) — TOML parser with reflection ☆`5,040`
*   [JohannesKaufmann/html-to-markdown (⭐3.8k)](https://github.com/JohannesKaufmann/html-to-markdown) — Convert HTML to Markdown ☆`3,854`
*   [pelletier/go-toml (⭐2k)](https://github.com/pelletier/go-toml) — TOML library for Go ☆`2,010`
*   [antchfx/htmlquery (⭐783)](https://github.com/antchfx/htmlquery) — XPath for HTML queries ☆`783`
*   [mmalcek/bafi (⭐118)](https://github.com/mmalcek/bafi) — Universal format converter ☆`118`

<a id="text--nlp--miscellaneous"></a>
**Miscellaneous**

*   [gosimple/slug (⭐1.3k)](https://github.com/gosimple/slug) — URL-friendly slugify ☆`1,337`
*   [mattn/go-runewidth (⭐728)](https://github.com/mattn/go-runewidth) — Rune width for terminals ☆`730`
*   [hedhyw/rex (⭐213)](https://github.com/hedhyw/rex) — Flexible regex constructor ☆`213`
*   [JoshuaDoes/gofuckyourself (⭐71)](https://github.com/JoshuaDoes/gofuckyourself) — Swear filter for Go ☆`71`

<a id="text--nlp--morphological-analyzers"></a>
**Morphological Analyzers**

*   [ikawaha/kagome (⭐988)](https://github.com/ikawaha/kagome) — Japanese morphological analyzer ☆`990`
*   [afjoseph/RAKE.Go (⭐124)](https://github.com/afjoseph/RAKE.Go) — Rapid Keyword Extraction in Go ☆`124`
*   [jonreiter/govader (⭐55)](https://github.com/jonreiter/govader) — VADER sentiment analysis ☆`55`

<a id="text--nlp--parsersencodersdecoders"></a>
**Parsers/Encoders/Decoders**

*   [mvdan/sh (⭐9.2k)](https://github.com/mvdan/sh) — Shell parser and formatter ☆`9,247`
*   [mmcdole/gofeed (⭐2.9k)](https://github.com/mmcdole/gofeed) — Parse RSS, Atom, JSON feeds ☆`2,890`
*   [google/go-querystring (⭐2.1k)](https://github.com/google/go-querystring) — Encode structs to URL query strings ☆`2,146`
*   [olebedev/when (⭐1.5k)](https://github.com/olebedev/when) — Natural language date parser ☆`1,468`
*   [adrianmo/go-nmea (⭐268)](https://github.com/adrianmo/go-nmea) — NMEA sentence parser ☆`268`
*   [yassinebenaid/godump (⭐224)](https://github.com/yassinebenaid/godump) — Dump any Go variable ☆`224`
*   [editorconfig/editorconfig-core-go (⭐159)](https://github.com/editorconfig/editorconfig-core-go) — EditorConfig core in Go ☆`160`
*   [bzick/tokenizer (⭐143)](https://github.com/bzick/tokenizer) — Tokenizer/lexer for Go ☆`143`
*   [emersion/go-vcard (⭐129)](https://github.com/emersion/go-vcard) — vCard parser and formatter ☆`129`

<a id="text--nlp--scrapers"></a>
**Scrapers**

*   [gocolly/colly (⭐26k)](https://github.com/gocolly/colly) — Web scraping framework for Go ☆`25,610`
*   [PuerkitoBio/goquery (⭐15k)](https://github.com/PuerkitoBio/goquery) — jQuery-like HTML manipulation ☆`14,999`
*   [mvdan/xurls (⭐1.3k)](https://github.com/mvdan/xurls) — Extract URLs from text ☆`1,265`
*   [s0rg/crawley (⭐340)](https://github.com/s0rg/crawley) — The unix-way web crawler ☆`340`

<a id="text--nlp--text-analysis"></a>
**Text Analysis**

*   [blevesearch/bleve (⭐11k)](https://github.com/blevesearch/bleve) — Text/numeric/geo/vector indexing library ☆`11,264`
*   [derekparker/trie (⭐796)](https://github.com/derekparker/trie) — Trie for extremely fast prefix search ☆`797`
*   [agnivade/levenshtein (⭐483)](https://github.com/agnivade/levenshtein) — Go implementation to calculate Levenshtein Distance. ☆`483`
*   [plar/go-adaptive-radix-tree (⭐413)](https://github.com/plar/go-adaptive-radix-tree) — Adaptive Radix Trees implemented in Go ☆`413`
*   [BlackRabbitt/mspm (⭐30)](https://github.com/BlackRabbitt/mspm) — Multi-String Pattern Matching Algorithm Using TrieNode ☆`31`

<a id="text--nlp--tokenizers"></a>
**Tokenizers**

*   [go-ego/gse (⭐2.8k)](https://github.com/go-ego/gse) — Multilingual text segmentation ☆`2,851`
*   [pebbe/textcat (⭐73)](https://github.com/pebbe/textcat) — N-gram text categorization ☆`73`

<a id="text--nlp--translation"></a>
**Translation**

*   [nicksnyder/go-i18n (⭐3.6k)](https://github.com/nicksnyder/go-i18n) — Translate Go programs ☆`3,556`
*   [leonelquinteros/gotext (⭐514)](https://github.com/leonelquinteros/gotext) — GNU gettext for Go ☆`515`
*   [vorlif/spreak (⭐96)](https://github.com/vorlif/spreak) — Gettext-based translation library ☆`95`
*   [mehanizm/iuliia-go (⭐56)](https://github.com/mehanizm/iuliia-go) — Cyrillic to Latin transliteration ☆`56`

## Third-party APIs

<a id="third-party-apis--cloud-provider-apis"></a>
**Cloud Provider APIs**

*   [googleapis/google-cloud-go (⭐4.6k)](https://github.com/googleapis/google-cloud-go) — Google Cloud Client Libraries for Go. ☆`4,557`
*   [googleapis/google-api-go-client (⭐4.5k)](https://github.com/googleapis/google-api-go-client) — Auto-generated Google APIs for Go. ☆`4,498`
*   [aws/aws-sdk-go-v2 (⭐3.7k)](https://github.com/aws/aws-sdk-go-v2) — AWS SDK for the Go programming language. ☆`3,695`
*   [minio/minio-go (⭐3k)](https://github.com/minio/minio-go) — High-performance object storage ☆`3,024`
*   [rhnvrm/simples3 (⭐216)](https://github.com/rhnvrm/simples3) — Simple AWS S3 library using REST ☆`216`
*   [circa10a/go-aws-news (⭐19)](https://github.com/circa10a/go-aws-news) — Go app + library to fetch what's new from AWS ☆`19`
*   [chainifynet/aws-encryption-sdk-go (⭐23)](https://github.com/chainifynet/aws-encryption-sdk-go) — AWS Encryption SDK for Go ☆`23`

<a id="third-party-apis--other-apis"></a>
**Other APIs**

*   [codingsince1985/geo-golang (⭐550)](https://github.com/codingsince1985/geo-golang) — Go library to access geocoding and reverse geocoding APIs ☆`551`
*   [cyruzin/golang-tmdb (⭐169)](https://github.com/cyruzin/golang-tmdb) — Wrapper for TMDb API ☆`170`
*   [gregdel/pushover (⭐157)](https://github.com/gregdel/pushover) — Go wrapper for the Pushover API ☆`157`
*   [mvrilo/go-redoc (⭐94)](https://github.com/mvrilo/go-redoc) — Embedded OpenAPI documentation ☆`94`
*   [staskobzar/goami2 (⭐22)](https://github.com/staskobzar/goami2) — Simple Asterisk Manager Interface (AMI) library fo golang ☆`22`
*   [Icelain/jokeapi (⭐27)](https://github.com/Icelain/jokeapi) — Official golang wrapper for Sv443's jokeapi. ☆`27`

<a id="third-party-apis--productivity-apis"></a>
**Productivity APIs**

*   [mk-5/fjira (⭐276)](https://github.com/mk-5/fjira) — The golang fuzzy-find cli jira interface ☆`275`
*   [adlio/trello (⭐228)](https://github.com/adlio/trello) — Trello API wrapper for Go ☆`228`
*   [ctreminiom/go-atlassian (⭐217)](https://github.com/ctreminiom/go-atlassian) — Atlassian Cloud API client ☆`218`
*   [koltyakov/gosip (⭐171)](https://github.com/koltyakov/gosip) — SharePoint SDK for Go ☆`171`
*   [FreeLeh/GoFreeDB (⭐91)](https://github.com/FreeLeh/GoFreeDB) — Database on top of Google Sheets ☆`91`
*   [mehanizm/airtable (⭐85)](https://github.com/mehanizm/airtable) — Simple golang airtable API wrapper ☆`85`
*   [k-capehart/go-salesforce (⭐56)](https://github.com/k-capehart/go-salesforce) — Salesforce REST API client ☆`56`

## Utilities

<a id="utilities--build--release"></a>
**Build & Release**

*   [goreleaser/goreleaser (⭐16k)](https://github.com/goreleaser/goreleaser) — Release engineering simplified ☆`16,192`
*   [miniscruff/changie (⭐925)](https://github.com/miniscruff/changie) — Automated changelog tool ☆`928`
*   [karl-cardenas-coding/go-lambda-cleanup (⭐98)](https://github.com/karl-cardenas-coding/go-lambda-cleanup) — Remove old AWS Lambda versions ☆`98`

<a id="utilities--cli-tools"></a>
**CLI Tools**

*   [gohugoio/hugo (⭐91k)](https://github.com/gohugoio/hugo) — The world’s fastest framework for building websites. ☆`90,653`
*   [junegunn/fzf (⭐85k)](https://github.com/junegunn/fzf) — Command-line fuzzy finder ☆`84,870`
*   [jesseduffield/lazygit (⭐84k)](https://github.com/jesseduffield/lazygit) — simple terminal UI for git commands ☆`84,360`
*   [wagoodman/dive (⭐55k)](https://github.com/wagoodman/dive) — Explore Docker image layers ☆`54,797`
*   [cli/cli (⭐48k)](https://github.com/cli/cli) — GitHub’s official command line tool ☆`47,546`
*   [charmbracelet/gum (⭐25k)](https://github.com/charmbracelet/gum) — A tool for glamorous shell scripts ☆`24,803`
*   [wtfutil/wtf (⭐17k)](https://github.com/wtfutil/wtf) — The personal information dashboard for your terminal ☆`17,160`
*   [xo/usql (⭐10k)](https://github.com/xo/usql) — Universal SQL CLI ☆`10,191`
*   [joshmedeski/sesh (⭐2.9k)](https://github.com/joshmedeski/sesh) — Terminal session manager ☆`2,947`
*   [owenthereal/upterm (⭐1.4k)](https://github.com/owenthereal/upterm) — Instant terminal sharing ☆`1,362`
*   [itchyny/bed (⭐1.3k)](https://github.com/itchyny/bed) — Binary editor in Go ☆`1,346`
*   [alajmo/mani (⭐797)](https://github.com/alajmo/mani) — CLI for managing repositories ☆`799`
*   [Unrud/remote-touchpad (⭐697)](https://github.com/Unrud/remote-touchpad) — Control mouse/keyboard remotely ☆`699`
*   [chenquan/diskusage (⭐311)](https://github.com/chenquan/diskusage) — Fast disk usage analyzer ☆`310`
*   [reugn/wifiqr (⭐288)](https://github.com/reugn/wifiqr) — Generate Wi-Fi QR codes ☆`288`
*   [hedhyw/json-log-viewer (⭐244)](https://github.com/hedhyw/json-log-viewer) — Interactive JSON log viewer ☆`244`
*   [hrtsegv/gitcs (⭐136)](https://github.com/hrtsegv/gitcs) — Git contributions graph generator ☆`137`
*   [antham/yogo (⭐48)](https://github.com/antham/yogo) — Check yopmail from CLI ☆`48`

<a id="utilities--data-conversion"></a>
**Data Conversion**

*   [samber/lo (⭐21k)](https://github.com/samber/lo) — Lodash-style utilities for Go ☆`21,454`
*   [duke-git/lancet (⭐5.3k)](https://github.com/duke-git/lancet) — Comprehensive util library ☆`5,303`
*   [darccio/mergo (⭐3.1k)](https://github.com/darccio/mergo) — Merge Go structs and maps ☆`3,109`
*   [goforj/godump (⭐1.8k)](https://github.com/goforj/godump) — Pretty-printer for Go structs ☆`1,764`
*   [gookit/filter (⭐151)](https://github.com/gookit/filter) — Data filtering and conversion ☆`151`
*   [tiendc/gofn (⭐54)](https://github.com/tiendc/gofn) — High-performance generic functions ☆`54`
*   [xorcare/pointer (⭐48)](https://github.com/xorcare/pointer) — Create optional field pointers ☆`48`

<a id="utilities--database-extensions"></a>
**Database Extensions**

*   [georgysavva/scany (⭐1.5k)](https://github.com/georgysavva/scany) — Scan database rows to structs ☆`1,525`

<a id="utilities--date-and-time"></a>
**Date and Time**

*   [dromara/carbon (⭐5.2k)](https://github.com/dromara/carbon) — Developer-friendly time package ☆`5,228`
*   [yaa110/go-persian-calendar (⭐244)](https://github.com/yaa110/go-persian-calendar) — Persian calendar for Go ☆`244`
*   [bykof/gostradamus (⭐208)](https://github.com/bykof/gostradamus) — Better DateTimes for Go ☆`208`
*   [relvacode/iso8601 (⭐170)](https://github.com/relvacode/iso8601) — Fast ISO8601 date parser ☆`170`
*   [rickb777/date (⭐142)](https://github.com/rickb777/date) — Date handling package ☆`142`

<a id="utilities--dependency-injection"></a>
**Dependency Injection**

*   [uber-go/fx (⭐7.7k)](https://github.com/uber-go/fx) — DI-based application framework ☆`7,736`
*   [uber-go/dig (⭐4.5k)](https://github.com/uber-go/dig) — Reflection-based DI toolkit ☆`4,513`
*   [goioc/di (⭐378)](https://github.com/goioc/di) — Simple DI for Go ☆`378`
*   [i-love-flamingo/dingo (⭐189)](https://github.com/i-love-flamingo/dingo) — DI framework for Go ☆`189`
*   [go-kod/kod (⭐200)](https://github.com/go-kod/kod) — DI with aspect-oriented support ☆`200`
*   [NVIDIA/gontainer (⭐156)](https://github.com/NVIDIA/gontainer) — Simple DI container ☆`157`
*   [junioryono/godi (⭐78)](https://github.com/junioryono/godi) — DI with service lifetimes ☆`78`
*   [matzefriedrich/parsley (⭐37)](https://github.com/matzefriedrich/parsley) — Reflection-based DI package ☆`37`
*   [muir/nject (⭐33)](https://github.com/muir/nject) — Type-safe DI for Go ☆`33`
*   [logrange/linker (⭐35)](https://github.com/logrange/linker) — DI and IoC package ☆`35`
*   [firasdarwish/ore (⭐28)](https://github.com/firasdarwish/ore) — Advanced DI solution ☆`28`

<a id="utilities--error-handling"></a>
**Error Handling**

*   [hashicorp/go-multierror (⭐2.6k)](https://github.com/hashicorp/go-multierror) — Represent multiple errors as one ☆`2,596`
*   [cockroachdb/errors (⭐2.5k)](https://github.com/cockroachdb/errors) — Error library with portability ☆`2,485`
*   [rotisserie/eris (⭐1.8k)](https://github.com/rotisserie/eris) — Errors with readable stack traces ☆`1,793`
*   [ztrue/tracerr (⭐1.1k)](https://github.com/ztrue/tracerr) — Errors with stack trace ☆`1,126`
*   [samber/oops (⭐997)](https://github.com/samber/oops) — Structured error handling ☆`999`
*   [Southclaws/fault (⭐306)](https://github.com/Southclaws/fault) — Composable error wrapping ☆`306`

<a id="utilities--file-handling"></a>
**File Handling**

*   [schollz/croc (⭐41k)](https://github.com/schollz/croc) — Easily and securely send things from one computer to another ☆`41,116`
*   [qax-os/excelize (⭐21k)](https://github.com/qax-os/excelize) — Excel XLSX library for Go ☆`21,166`
*   [pdfcpu/pdfcpu (⭐8.9k)](https://github.com/pdfcpu/pdfcpu) — PDF processor in Go ☆`8,933`
*   [spf13/afero (⭐6.7k)](https://github.com/spf13/afero) — Filesystem abstraction for Go ☆`6,730`
*   [dundee/gdu (⭐6.2k)](https://github.com/dundee/gdu) — Fast disk usage analyzer ☆`6,249`
*   [unidoc/unioffice (⭐4.9k)](https://github.com/unidoc/unioffice) — Office document library ☆`4,950`
*   [root-gg/plik (⭐1.9k)](https://github.com/root-gg/plik) — Temporary file upload system ☆`1,856`
*   [SebastiaanKlippert/go-wkhtmltopdf (⭐1.2k)](https://github.com/SebastiaanKlippert/go-wkhtmltopdf) — HTML to PDF wrapper ☆`1,180`
*   [ulikunitz/xz (⭐563)](https://github.com/ulikunitz/xz) — Pure golang package for reading and writing xz-compressed files ☆`564`
*   [mholt/archives (⭐456)](https://github.com/mholt/archives) — Create and extract archives ☆`456`
*   [viant/afs (⭐418)](https://github.com/viant/afs) — Abstract file storage ☆`418`
*   [C2FO/vfs (⭐371)](https://github.com/C2FO/vfs) — Virtual file system for Go ☆`371`
*   [gen2brain/go-unarr (⭐311)](https://github.com/gen2brain/go-unarr) — Decompression library bindings ☆`311`
*   [gomutex/godocx (⭐276)](https://github.com/gomutex/godocx) — Go library for reading and writing Microsoft Docx ☆`276`
*   [charlievieth/fastwalk (⭐147)](https://github.com/charlievieth/fastwalk) — Fast directory traversal ☆`147`
*   [artonge/go-csv-tag (⭐130)](https://github.com/artonge/go-csv-tag) — CSV reading with tags ☆`130`
*   [parsyl/parquet (⭐127)](https://github.com/parsyl/parquet) — Parquet file library ☆`127`
*   [adelowo/gulter (⭐73)](https://github.com/adelowo/gulter) — Multipart form handling ☆`73`
*   [go-the-way/exl (⭐33)](https://github.com/go-the-way/exl) — Excel binding to struct written in Go.(Only supports Go1.18+) ☆`33`

<a id="utilities--forms"></a>
**Forms**

*   [justinas/nosurf (⭐1.8k)](https://github.com/justinas/nosurf) — CSRF protection middleware ☆`1,759`
*   [gorilla/csrf (⭐1.2k)](https://github.com/gorilla/csrf) — CSRF prevention middleware ☆`1,212`
*   [go-playground/form (⭐938)](https://github.com/go-playground/form) — URL values to structs ☆`939`
*   [ggicci/httpin (⭐391)](https://github.com/ggicci/httpin) — HTTP request to struct binding ☆`391`
*   [sonh/qs (⭐82)](https://github.com/sonh/qs) — Encode structs to query params ☆`82`
*   [cinar/checker (⭐58)](https://github.com/cinar/checker) — Input validation with struct tags ☆`58`

<a id="utilities--functional"></a>
**Functional**

*   [samber/mo (⭐3.4k)](https://github.com/samber/mo) — Monads and FP for Go ☆`3,440`
*   [BooleanCat/go-functional (⭐536)](https://github.com/BooleanCat/go-functional) — Iterator library for Go ☆`536`
*   [rjNemo/underscore (⭐118)](https://github.com/rjNemo/underscore) — Functional helpers for Go ☆`118`

<a id="utilities--general"></a>
**General**

*   [wabarc/wayback (⭐2.3k)](https://github.com/wabarc/wayback) — Web archiving tool with IM interface ☆`2,264`
*   [gabriel-vasile/mimetype (⭐2k)](https://github.com/gabriel-vasile/mimetype) — MIME type detection by magic numbers ☆`2,030`
*   [qmuntal/stateless (⭐1.4k)](https://github.com/qmuntal/stateless) — Go library for creating finite state machines ☆`1,400`
*   [jonboulle/clockwork (⭐729)](https://github.com/jonboulle/clockwork) — a fake clock for golang ☆`729`
*   [Boeing/config-file-validator (⭐517)](https://github.com/Boeing/config-file-validator) — Validate 18 config formats with JSON Schema and XSD ☆`519`
*   [ungerik/go-dry (⭐488)](https://github.com/ungerik/go-dry) — DRY (don't repeat yourself) package for Go ☆`488`
*   [subosito/gotenv (⭐310)](https://github.com/subosito/gotenv) — Load environment variables from `.env` or `io.Reader` in Go. ☆`310`
*   [viant/toolbox (⭐230)](https://github.com/viant/toolbox) — Toolbox - go utility library ☆`230`
*   [maja42/goval (⭐176)](https://github.com/maja42/goval) — Expression evaluation in golang ☆`176`
*   [jfcg/sorty (⭐146)](https://github.com/jfcg/sorty) — Fast Concurrent / Parallel Sorting in Go ☆`146`
*   [commander-cli/cmd (⭐161)](https://github.com/commander-cli/cmd) — A simple package to execute shell commands on linux, windows and osx ☆`161`
*   [syntaqx/cookie (⭐114)](https://github.com/syntaqx/cookie) — Cookies, but with structs, for happiness. ☆`114`
*   [tiendc/go-deepcopy (⭐129)](https://github.com/tiendc/go-deepcopy) — Fast deep-copy library for Go ☆`129`
*   [pioz/countries (⭐101)](https://github.com/pioz/countries) — All you need when you are working with countries in Go. ☆`101`
*   [icza/backscanner (⭐70)](https://github.com/icza/backscanner) — Scan file lines backward ☆`70`
*   [arthurkushman/pgo (⭐88)](https://github.com/arthurkushman/pgo) — Go library for PHP community with convenient functions ☆`88`
*   [wzshiming/gotype (⭐65)](https://github.com/wzshiming/gotype) — Golang source code parsing, usage like reflect package ☆`65`
*   [floatdrop/debounce (⭐37)](https://github.com/floatdrop/debounce) — A zero-allocation debouncer ☆`37`
*   [rkoesters/xdg (⭐50)](https://github.com/rkoesters/xdg) — FreeDesktop.org (xdg) Specs implemented in Go ☆`50`
*   [kazhuravlev/just (⭐39)](https://github.com/kazhuravlev/just) — Collection of useful functions. Complete simple tasks faster! ☆`38`
*   [osamingo/gosh (⭐37)](https://github.com/osamingo/gosh) — Provide Go Statistics Handler, Struct, Measure Method ☆`37`
*   [mikekonan/go-types (⭐24)](https://github.com/mikekonan/go-types) — OpenAPI3 types for Go ☆`24`
*   [skovtunenko/graterm (⭐30)](https://github.com/skovtunenko/graterm) — Graceful termination primitives ☆`30`

<a id="utilities--logging"></a>
**Logging**

*   [sirupsen/logrus (⭐26k)](https://github.com/sirupsen/logrus) — Structured, pluggable logging for Go. ☆`25,776`
*   [uber-go/zap (⭐25k)](https://github.com/uber-go/zap) — Fast structured logging ☆`24,705`
*   [rs/zerolog (⭐13k)](https://github.com/rs/zerolog) — Zero allocation JSON logger ☆`12,535`
*   [golang/glog (⭐3.6k)](https://github.com/golang/glog) — Leveled execution logs ☆`3,595`
*   [k0kubun/pp (⭐2.1k)](https://github.com/k0kubun/pp) — Colored pretty printer for Go ☆`2,055`
*   [Lifailon/lazyjournal (⭐1.5k)](https://github.com/Lifailon/lazyjournal) — TUI for journald, Docker, K8s logs ☆`1,463`
*   [lmittmann/tint (⭐1.4k)](https://github.com/lmittmann/tint) — Colorized slog handler ☆`1,378`
*   [getsentry/sentry-go (⭐1.1k)](https://github.com/getsentry/sentry-go) — Official Sentry SDK for Go ☆`1,109`
*   [phuslu/log (⭐880)](https://github.com/phuslu/log) — Fastest structured logging ☆`881`
*   [samber/slog-multi (⭐646)](https://github.com/samber/slog-multi) — Workflow design for slog handlers ☆`646`
*   [gookit/slog (⭐557)](https://github.com/gookit/slog) — Configurable logging library ☆`556`
*   [henvic/httpretty (⭐457)](https://github.com/henvic/httpretty) — Pretty-print HTTP requests ☆`457`
*   [hashicorp/logutils (⭐372)](https://github.com/hashicorp/logutils) — Logging utilities for Go ☆`372`
*   [simukti/sqldb-logger (⭐379)](https://github.com/simukti/sqldb-logger) — SQL database logger ☆`379`
*   [samber/slog-formatter (⭐230)](https://github.com/samber/slog-formatter) — Slog attribute formatting ☆`230`
*   [DeRuina/timberjack (⭐174)](https://github.com/DeRuina/timberjack) — Log rolling library ☆`175`
*   [yuseferi/zax (⭐39)](https://github.com/yuseferi/zax) — Zap logger with context ☆`39`
*   [clok/kemba (⭐18)](https://github.com/clok/kemba) — Tiny debug logging tool ☆`18`

<a id="utilities--networking-utils"></a>
**Networking Utils**

*   [cristianoliveira/ergo (⭐651)](https://github.com/cristianoliveira/ergo) — Manage apps on different ports ☆`651`
*   [htcat/htcat (⭐557)](https://github.com/htcat/htcat) — Parallel HTTP download ☆`557`
*   [ferama/rospo (⭐378)](https://github.com/ferama/rospo) — Persistent SSH tunnels ☆`378`

<a id="utilities--project-layout"></a>
**Project Layout**

*   [golang-standards/project-layout (⭐57k)](https://github.com/golang-standards/project-layout) — Standard Go project layout ☆`56,758`
*   [Melkeydev/go-blueprint (⭐9k)](https://github.com/Melkeydev/go-blueprint) — Spin up Go projects with popular frameworks ☆`8,986`
*   [ardanlabs/service (⭐4.1k)](https://github.com/ardanlabs/service) — K8s service starter kit ☆`4,138`
*   [Shpota/goxygen (⭐3.6k)](https://github.com/Shpota/goxygen) — Generate full-stack web projects ☆`3,583`
*   [mikestefanello/pagoda (⭐3k)](https://github.com/mikestefanello/pagoda) — Full-stack web development starter kit ☆`2,965`
*   [go-nunu/nunu (⭐2.6k)](https://github.com/go-nunu/nunu) — CLI for building Go apps ☆`2,613`
*   [naughtygopher/goapp (⭐1.1k)](https://github.com/naughtygopher/goapp) — Opinionated web app structure ☆`1,075`
*   [lacion/cookiecutter-golang (⭐735)](https://github.com/lacion/cookiecutter-golang) — Go project template ☆`735`
*   [allaboutapps/go-starter (⭐623)](https://github.com/allaboutapps/go-starter) — Production-ready RESTful API template ☆`623`
*   [golang-templates/seed (⭐563)](https://github.com/golang-templates/seed) — Go app GitHub template ☆`564`
*   [Fs02/go-todo-backend (⭐339)](https://github.com/Fs02/go-todo-backend) — Modular todo backend as a product microservice example ☆`339`
*   [raeperd/kickstart.go (⭐112)](https://github.com/raeperd/kickstart.go) — Minimal HTTP server template ☆`112`
*   [wangyoucao577/go-project-layout (⭐26)](https://github.com/wangyoucao577/go-project-layout) — Go project structure guide ☆`26`

<a id="utilities--resilience--retry"></a>
**Resilience & Retry**

*   [avast/retry-go (⭐3k)](https://github.com/avast/retry-go) — Simple retry mechanism ☆`2,961`
*   [eapache/go-resiliency (⭐2.4k)](https://github.com/eapache/go-resiliency) — Resiliency patterns for golang ☆`2,369`
*   [failsafe-go/failsafe-go (⭐2.3k)](https://github.com/failsafe-go/failsafe-go) — Fault tolerance patterns ☆`2,269`
*   [cep21/circuit (⭐815)](https://github.com/cep21/circuit) — Hystrix-like circuit breaker ☆`815`
*   [mennanov/limiters (⭐654)](https://github.com/mennanov/limiters) — Distributed rate limiters ☆`654`
*   [kamilsk/retry (⭐344)](https://github.com/kamilsk/retry) — Advanced retry mechanism ☆`344`
*   [webriots/rate (⭐172)](https://github.com/webriots/rate) — High-performance rate limiter ☆`172`

<a id="utilities--strings"></a>
**Strings**

*   [huandu/xstrings (⭐1.4k)](https://github.com/huandu/xstrings) — String functions from other langs ☆`1,414`
*   [abhimanyu003/sttr (⭐1.4k)](https://github.com/abhimanyu003/sttr) — CLI string operations ☆`1,349`
*   [gobeam/stringy (⭐249)](https://github.com/gobeam/stringy) — String case conversions ☆`249`
*   [ozgio/strutil (⭐206)](https://github.com/ozgio/strutil) — String utilities for Go ☆`206`

<a id="utilities--system--process"></a>
**System & Process**

*   [cilium/ebpf (⭐8.1k)](https://github.com/cilium/ebpf) — eBPF library for Go ☆`8,054`
*   [maruel/panicparse (⭐3.7k)](https://github.com/maruel/panicparse) — Crash your app in style ☆`3,704`
*   [immortal/immortal (⭐844)](https://github.com/immortal/immortal) — Cross-platform supervisor ☆`844`
*   [derekparker/delve (⭐660)](https://github.com/derekparker/delve) — Delve is a debugger for the Go programming language. ☆`660`
*   [gotranspile/cxgo (⭐400)](https://github.com/gotranspile/cxgo) — Transpile C to Go ☆`400`

<a id="utilities--uuid"></a>
**UUID**

*   [oklog/ulid (⭐5.1k)](https://github.com/oklog/ulid) — ULID implementation ☆`5,050`
*   [gofrs/uuid (⭐1.8k)](https://github.com/gofrs/uuid) — UUID library for Go ☆`1,813`
*   [osamingo/indigo (⭐111)](https://github.com/osamingo/indigo) — Sonyflake-based ID generator ☆`111`
*   [sdrapkin/guid (⭐75)](https://github.com/sdrapkin/guid) — Fast cryptographically safe Guid generator for Go ☆`75`
*   [twharmon/gouid (⭐25)](https://github.com/twharmon/gouid) — Fast, dependable universally unique ids ☆`25`

## Version Control & Packages

<a id="version-control--packages--git-apis"></a>
**Git APIs**

*   [google/go-github (⭐11k)](https://github.com/google/go-github) — Go library for accessing the GitHub v3 API ☆`11,354`
*   [shurcooL/githubv4 (⭐1.2k)](https://github.com/shurcooL/githubv4) — GitHub GraphQL API v4 client ☆`1,205`
*   [andygrunwald/go-trending (⭐146)](https://github.com/andygrunwald/go-trending) — Access GitHub trending repositories ☆`146`
*   [andygrunwald/go-gerrit (⭐106)](https://github.com/andygrunwald/go-gerrit) — Go client/library for Gerrit Code Review ☆`106`

<a id="version-control--packages--package-management"></a>
**Package Management**

*   [anchore/syft (⭐10k)](https://github.com/anchore/syft) — SBOM generator for containers ☆`10,027`
*   [gomods/athens (⭐4.8k)](https://github.com/gomods/athens) — A Go module datastore and proxy ☆`4,835`
*   [nao1215/gup (⭐631)](https://github.com/nao1215/gup) — Update, export, and migrate binaries from $GOBIN ☆`634`
*   [marwanhawari/stew (⭐362)](https://github.com/marwanhawari/stew) — An independent package manager for compiled binaries. ☆`365`
*   [chaindead/modup (⭐65)](https://github.com/chaindead/modup) — TUI for Go dependency updates ☆`65`

<a id="version-control--packages--version-control"></a>
**Version Control**

*   [go-git/go-git (⭐7.9k)](https://github.com/go-git/go-git) — Pure Go Git implementation ☆`7,871`
*   [antham/chyle (⭐165)](https://github.com/antham/chyle) — Changelog generator from Git ☆`165`
*   [gabyx/Githooks (⭐133)](https://github.com/gabyx/Githooks) — Per-repo shared Git hooks ☆`133`
*   [antham/gommit (⭐115)](https://github.com/antham/gommit) — Enforce git message commit consistency ☆`115`
*   [sourcegraph/go-vcs (⭐82)](https://github.com/sourcegraph/go-vcs) — manipulate and inspect VCS repositories in Go ☆`82`
*   [jfrog/froggit-go (⭐54)](https://github.com/jfrog/froggit-go) — Universal VCS client library ☆`54`
*   [kazhuravlev/git-tools (⭐34)](https://github.com/kazhuravlev/git-tools) — Useful set of tools which helps to manage git tags ☆`33`

## Web Development

<a id="web-development--microservices"></a>
**Microservices**

*   [zeromicro/go-zero (⭐33k)](https://github.com/zeromicro/go-zero) — Microservices framework with CLI tools ☆`33,458`
*   [go-kratos/kratos (⭐26k)](https://github.com/go-kratos/kratos) — Your ultimate Go microservices framework for the cloud-native era. ☆`26,048`
*   [micro/go-micro (⭐23k)](https://github.com/micro/go-micro) — A framework for agents, tools and services ☆`23,076`
*   [smallnest/rpcx (⭐8.3k)](https://github.com/smallnest/rpcx) — Feature-rich RPC framework ☆`8,313`
*   [cloudwego/kitex (⭐8.1k)](https://github.com/cloudwego/kitex) — High-performance Go RPC framework ☆`8,077`
*   [go-dev-frame/sponge (⭐2.9k)](https://github.com/go-dev-frame/sponge) — Code generation framework for Go ☆`2,862`
*   [go-eagle/eagle (⭐2.4k)](https://github.com/go-eagle/eagle) — A Go framework for the API or Microservice ☆`2,420`
*   [trpc-group/trpc-go (⭐1.2k)](https://github.com/trpc-group/trpc-go) — A pluggable, high-performance RPC framework written in golang ☆`1,231`
*   [unionj-cloud/go-doudou (⭐1.2k)](https://github.com/unionj-cloud/go-doudou) — OpenAPI 3 and gRPC microservices framework ☆`1,171`
*   [gmsec/micro (⭐27)](https://github.com/gmsec/micro) — A Go distributed systems development framework ☆`27`

<a id="web-development--middlewares"></a>
**Middlewares**

*   [urfave/negroni (⭐7.5k)](https://github.com/urfave/negroni) — Idiomatic HTTP Middleware for Golang ☆`7,526`
*   [tdewolff/minify (⭐4.2k)](https://github.com/tdewolff/minify) — Go minifiers for web formats ☆`4,163`
*   [rs/cors (⭐2.9k)](https://github.com/rs/cors) — Go net/http configurable handler to handle CORS requests ☆`2,902`
*   [didip/tollbooth (⭐2.8k)](https://github.com/didip/tollbooth) — Simple middleware to rate-limit HTTP requests. ☆`2,848`
*   [unrolled/render (⭐2k)](https://github.com/unrolled/render) — Render JSON, XML, HTML, binary ☆`1,998`
*   [lingrino/go-fault (⭐556)](https://github.com/lingrino/go-fault) — go fault injection library ☆`556`
*   [jub0bs/cors (⭐227)](https://github.com/jub0bs/cors) — perhaps the best CORS middleware library for Go ☆`228`
*   [faabiosr/echo-middleware (⭐16)](https://github.com/faabiosr/echo-middleware) — Middlewares for Echo framework ☆`16`

<a id="web-development--routers"></a>
**Routers**

*   [go-chi/chi (⭐23k)](https://github.com/go-chi/chi) — Lightweight idiomatic HTTP router ☆`23,298`
*   [gowww/router (⭐185)](https://github.com/gowww/router) — A lightning fast HTTP router ☆`185`
*   [claygod/Bxog (⭐104)](https://github.com/claygod/Bxog) — Bxog is a simple and fast HTTP router for Go (HTTP request multiplexer). ☆`104`
*   [bmf-san/goblin (⭐82)](https://github.com/bmf-san/goblin) — A golang http router based on trie tree. ☆`82`
*   [ngamux/ngamux (⭐71)](https://github.com/ngamux/ngamux) — Simple HTTP router for Go ☆`71`
*   [muir/nchi (⭐19)](https://github.com/muir/nchi) — golang http router with elegance, speed, and flexibility ☆`19`

<a id="web-development--template-engines"></a>
**Template Engines**

*   [a-h/templ (⭐11k)](https://github.com/a-h/templ) — A language for writing HTML user interfaces in Go. ☆`10,625`
*   [valyala/quicktemplate (⭐3.3k)](https://github.com/valyala/quicktemplate) — Fast template engine for Go ☆`3,326`
*   [johnfercher/maroto (⭐2.8k)](https://github.com/johnfercher/maroto) — Create PDFs with Bootstrap grid ☆`2,789`
*   [CloudyKit/jet (⭐1.4k)](https://github.com/CloudyKit/jet) — Jet template engine ☆`1,410`
*   [osteele/liquid (⭐360)](https://github.com/osteele/liquid) — A Liquid template engine in Go ☆`362`
*   [go-sprout/sprout (⭐232)](https://github.com/go-sprout/sprout) — Template functions for Go ☆`232`
*   [goradd/got (⭐38)](https://github.com/goradd/got) — Template engine with Go code output ☆`38`

<a id="web-development--web-frameworks"></a>
**Web Frameworks**

*   [gin-gonic/gin (⭐90k)](https://github.com/gin-gonic/gin) — High-performance HTTP framework ☆`89,717`
*   [gofiber/fiber (⭐40k)](https://github.com/gofiber/fiber) — Express inspired web framework written in Go ☆`40,420`
*   [beego/beego (⭐32k)](https://github.com/beego/beego) — High-performance web framework ☆`32,472`
*   [labstack/echo (⭐33k)](https://github.com/labstack/echo) — High performance, minimalist Go web framework ☆`32,914`
*   [gofr-dev/gofr (⭐21k)](https://github.com/gofr-dev/gofr) — Microservice framework for Go ☆`20,766`
*   [gogf/gf (⭐13k)](https://github.com/gogf/gf) — Powerful full-stack framework ☆`13,324`
*   [cloudwego/hertz (⭐7.4k)](https://github.com/cloudwego/hertz) — High-performance HTTP framework ☆`7,413`
*   [goadesign/goa (⭐6.1k)](https://github.com/goadesign/goa) — Design-first API framework ☆`6,122`
*   [apache/dubbo-go (⭐5k)](https://github.com/apache/dubbo-go) — Go Implementation For Apache Dubbo . ☆`4,987`
*   [goravel/goravel (⭐4.9k)](https://github.com/goravel/goravel) — The full-featured Golang Development Framework skeleton ☆`4,978`
*   [danielgtaylor/huma (⭐4.6k)](https://github.com/danielgtaylor/huma) — Huma REST/HTTP API Framework for Golang with OpenAPI 3.1 ☆`4,588`
*   [documize/community (⭐2.4k)](https://github.com/documize/community) — Modern Confluence alternative ☆`2,421`
*   [axadrn/shadcn-templ (⭐1.8k)](https://github.com/axadrn/shadcn-templ) — UI components for Templ ☆`1,818`
*   [go-fuego/fuego (⭐1.8k)](https://github.com/go-fuego/fuego) — Web framework with OpenAPI 3 ☆`1,782`
*   [go-goyave/goyave (⭐1.8k)](https://github.com/go-goyave/goyave) — The enterprise REST API framework ☆`1,786`
*   [savsgio/atreugo (⭐1.3k)](https://github.com/savsgio/atreugo) — Micro web framework on fasthttp ☆`1,302`
*   [ankorstore/yokai (⭐839)](https://github.com/ankorstore/yokai) — Modular framework for Go apps ☆`838`
*   [indeedeng/iwf (⭐663)](https://github.com/indeedeng/iwf) — Workflow-as-code orchestration ☆`664`
*   [i-love-flamingo/flamingo-commerce (⭐596)](https://github.com/i-love-flamingo/flamingo-commerce) — Flexible Go web framework ☆`596`
*   [i-love-flamingo/flamingo (⭐563)](https://github.com/i-love-flamingo/flamingo) — Flexible Go web framework ☆`562`
*   [fastschema/fastschema (⭐574)](https://github.com/fastschema/fastschema) — All-in-One Backend as a Service with Headless CMS Power ☆`576`
*   [uadmin/uadmin (⭐356)](https://github.com/uadmin/uadmin) — The web framework for Golang ☆`356`
*   [xxjwxc/ginrpc (⭐303)](https://github.com/xxjwxc/ginrpc) — gin auto binding, grpc and annotated route ☆`303`
*   [hidevopsio/hiboot (⭐179)](https://github.com/hidevopsio/hiboot) — High-performance CLI and web apps ☆`179`
*   [beatlabs/patron (⭐127)](https://github.com/beatlabs/patron) — Cloud-native microservice framework ☆`127`
*   [gone-io/gone (⭐131)](https://github.com/gone-io/gone) — Lightweight DI framework ☆`130`
*   [claygod/microservice (⭐123)](https://github.com/claygod/microservice) — Simple microservice framework ☆`123`
*   [gookit/rux (⭐101)](https://github.com/gookit/rux) — Simple and fast web framework ☆`101`
*   [yaitoo/xun (⭐93)](https://github.com/yaitoo/xun) — Web framework on html/template ☆`93`
*   [napsy/go-css (⭐95)](https://github.com/napsy/go-css) — A very simple CSS parser, written in Go ☆`95`
*   [abemedia/go-don (⭐59)](https://github.com/abemedia/go-don) — API framework written in Golang. ☆`59`
*   [JiveGroup/gFly (⭐50)](https://github.com/JiveGroup/gFly) — Laravel inspired web framework written in Go ☆`50`
*   [clubpay/ronykit (⭐38)](https://github.com/clubpay/ronykit) — API Framework supporting REST and RPC. ☆`38`
*   [SaiNageswarS/go-api-boot (⭐35)](https://github.com/SaiNageswarS/go-api-boot) — gRPC + HTTP/2 production framework ☆`35`

<a id="web-development--webassembly"></a>
**WebAssembly**

*   [tinygo-org/tinygo (⭐18k)](https://github.com/tinygo-org/tinygo) — Go compiler for microcontrollers ☆`18,190`
*   [agnivade/wasmbrowsertest (⭐213)](https://github.com/agnivade/wasmbrowsertest) — Run WASM tests inside your browser ☆`213`
*   [extism/go-sdk (⭐187)](https://github.com/extism/go-sdk) — Extism Go SDK - easily run WebAssembly modules in your Go applications ☆`187`

## Workflow & Scheduling

<a id="workflow--scheduling--job-scheduler"></a>
**Job Scheduler**

*   [hatchet-dev/hatchet (⭐8.4k)](https://github.com/hatchet-dev/hatchet) — Background tasks, AI agents, and durable workflows ☆`8,396`
*   [go-co-op/gocron (⭐7.2k)](https://github.com/go-co-op/gocron) — Easy and fluent Go cron scheduling ☆`7,204`
*   [reugn/go-quartz (⭐2k)](https://github.com/reugn/go-quartz) — Minimalist and zero-dependency scheduling library for Go ☆`2,016`
*   [adhocore/gronx (⭐514)](https://github.com/adhocore/gronx) — Lightweight cron expression parser ☆`514`
*   [fieldryand/goflow (⭐484)](https://github.com/fieldryand/goflow) — Simple but powerful DAG scheduler and dashboard ☆`484`
*   [madflojo/tasks (⭐334)](https://github.com/madflojo/tasks) — In-process task scheduler ☆`335`
*   [bart6114/cheek (⭐201)](https://github.com/bart6114/cheek) — cheek: a pico-sized declarative job scheduler ☆`202`
*   [deepaksinghvi/cdule (⭐61)](https://github.com/deepaksinghvi/cdule) — Golang job scheduler ☆`61`
*   [pardnchiu/go-scheduler (⭐37)](https://github.com/pardnchiu/go-scheduler) — Task dependencies, timeouts, and cron expressions ☆`37`
*   [romshark/sched (⭐30)](https://github.com/romshark/sched) — A job scheduler for Go with the ability to fast-forward time. ☆`30`

<a id="workflow--scheduling--workflow-frameworks"></a>
**Workflow Frameworks**

*   [temporalio/temporal (⭐25k)](https://github.com/temporalio/temporal) — Temporal service ☆`24,900`
*   [argoproj/argo-workflows (⭐17k)](https://github.com/argoproj/argo-workflows) — Workflow Engine for Kubernetes ☆`17,140`
*   [redpanda-data/connect (⭐8.8k)](https://github.com/redpanda-data/connect) — Fancy stream processing made operationally mundane ☆`8,821`
*   [dagucloud/dagu (⭐4.6k)](https://github.com/dagucloud/dagu) — Workflow engine with Web UI ☆`4,765`
*   [jf-tech/omniparser (⭐1.1k)](https://github.com/jf-tech/omniparser) — ETL streaming parser for Go ☆`1,084`
*   [noneback/go-taskflow (⭐643)](https://github.com/noneback/go-taskflow) — Task-parallel programming library ☆`645`
*   [cadence-workflow/cadence-go-client (⭐381)](https://github.com/cadence-workflow/cadence-go-client) — Cadence workflow client for Go ☆`381`
*   [luno/workflow (⭐265)](https://github.com/luno/workflow) — Type-safe workflow orchestration ☆`265`

***

## 🏆 Top 100 by Stars

> The most starred projects in this list, sorted by GitHub stars.

1.  [ollama/ollama (⭐188k)](https://github.com/ollama/ollama) — Run LLMs locally ☆`189,307`
2.  [kubernetes/kubernetes (⭐129k)](https://github.com/kubernetes/kubernetes) — Production-Grade Container Scheduling and Management ☆`128,946`
3.  [fatedier/frp (⭐111k)](https://github.com/fatedier/frp) — Reverse proxy for a server behind NAT ☆`111,041`
4.  [syncthing/syncthing (⭐91k)](https://github.com/syncthing/syncthing) — Open Source Continuous File Synchronization ☆`91,350`
5.  [gohugoio/hugo (⭐91k)](https://github.com/gohugoio/hugo) — The world’s fastest framework for building websites. ☆`90,653`
6.  [gin-gonic/gin (⭐90k)](https://github.com/gin-gonic/gin) — High-performance HTTP framework ☆`89,717`
7.  [junegunn/fzf (⭐85k)](https://github.com/junegunn/fzf) — Command-line fuzzy finder ☆`84,870`
8.  [jesseduffield/lazygit (⭐84k)](https://github.com/jesseduffield/lazygit) — simple terminal UI for git commands ☆`84,360`
9.  [caddyserver/caddy (⭐80k)](https://github.com/caddyserver/caddy) — Multi-platform web server with HTTPS ☆`80,020`
10. [grafana/grafana (⭐78k)](https://github.com/grafana/grafana) — Dashboards for metrics, logs, and traces ☆`78,471`
11. [nektos/act (⭐73k)](https://github.com/nektos/act) — Run your GitHub Actions locally ☆`72,886`
12. [moby/moby (⭐72k)](https://github.com/moby/moby) — Container ecosystem components ☆`72,355`
13. [prometheus/prometheus (⭐68k)](https://github.com/prometheus/prometheus) — The Prometheus monitoring system and time series database. ☆`68,202`
14. [traefik/traefik (⭐66k)](https://github.com/traefik/traefik) — The Cloud Native Application Proxy ☆`65,997`
15. [rclone/rclone (⭐62k)](https://github.com/rclone/rclone) — Syncs files with cloud storage ☆`61,574`
16. [go-gitea/gitea (⭐59k)](https://github.com/go-gitea/gitea) — Self-hosted Git service ☆`59,494`
17. [golang-standards/project-layout (⭐57k)](https://github.com/golang-standards/project-layout) — Standard Go project layout ☆`56,758`
18. [wagoodman/dive (⭐55k)](https://github.com/wagoodman/dive) — Explore Docker image layers ☆`54,797`
19. [jesseduffield/lazydocker (⭐54k)](https://github.com/jesseduffield/lazydocker) — The lazier way to manage everything docker ☆`53,574`
20. [etcd-io/etcd (⭐53k)](https://github.com/etcd-io/etcd) — Distributed key-value store ☆`52,700`
21. [ethereum/go-ethereum (⭐51k)](https://github.com/ethereum/go-ethereum) — Go implementation of the Ethereum protocol ☆`51,505`
22. [mudler/LocalAI (⭐51k)](https://github.com/mudler/LocalAI) — Local OpenAI alternative ☆`50,719`
23. [cli/cli (⭐48k)](https://github.com/cli/cli) — GitHub’s official command line tool ☆`47,546`
24. [milvus-io/milvus (⭐47k)](https://github.com/milvus-io/milvus) — Cloud-native vector database ☆`46,817`
25. [juanfont/headscale (⭐47k)](https://github.com/juanfont/headscale) — Self-hosted control server for Tailscale ☆`46,506`
26. [charmbracelet/bubbletea (⭐46k)](https://github.com/charmbracelet/bubbletea) — A powerful little TUI framework ☆`46,054`
27. [spf13/cobra (⭐45k)](https://github.com/spf13/cobra) — A Commander for modern Go CLI interactions ☆`44,968`
28. [schollz/croc (⭐41k)](https://github.com/schollz/croc) — Easily and securely send things from one computer to another ☆`41,116`
29. [pingcap/tidb (⭐41k)](https://github.com/pingcap/tidb) — Cloud-native distributed SQL DB ☆`40,805`
30. [gofiber/fiber (⭐40k)](https://github.com/gofiber/fiber) — Express inspired web framework written in Go ☆`40,420`
31. [tailscale/tailscale (⭐40k)](https://github.com/tailscale/tailscale) — The easiest, most secure way to use WireGuard and 2FA. ☆`40,385`
32. [aquasecurity/trivy (⭐40k)](https://github.com/aquasecurity/trivy) — Finds vulnerabilities and secrets in images and repos ☆`40,053`
33. [go-gorm/gorm (⭐40k)](https://github.com/go-gorm/gorm) — The fantastic ORM library for Golang, aims to be developer friendly ☆`40,013`
34. [harness/harness (⭐39k)](https://github.com/harness/harness) — End-to-end developer platform ☆`39,034`
35. [istio/istio (⭐39k)](https://github.com/istio/istio) — Connect, secure, control, and observe services. ☆`38,563`
36. [restic/restic (⭐38k)](https://github.com/restic/restic) — Fast, secure backup program ☆`37,729`
37. [seaweedfs/seaweedfs (⭐36k)](https://github.com/seaweedfs/seaweedfs) — Fast distributed storage for blobs ☆`36,434`
38. [derailed/k9s (⭐35k)](https://github.com/derailed/k9s) — Kubernetes CLI To Manage Your Clusters In Style! ☆`35,215`
39. [k3s-io/k3s (⭐35k)](https://github.com/k3s-io/k3s) — Lightweight Kubernetes ☆`34,667`
40. [zeromicro/go-zero (⭐33k)](https://github.com/zeromicro/go-zero) — Microservices framework with CLI tools ☆`33,458`
41. [labstack/echo (⭐33k)](https://github.com/labstack/echo) — High performance, minimalist Go web framework ☆`32,914`
42. [cockroachdb/cockroach (⭐33k)](https://github.com/cockroachdb/cockroach) — Cloud native distributed SQL database ☆`32,658`
43. [grafana/k6 (⭐32k)](https://github.com/grafana/k6) — A modern load testing tool, using Go and JavaScript ☆`32,479`
44. [beego/beego (⭐32k)](https://github.com/beego/beego) — High-performance web framework ☆`32,472`
45. [kubernetes/minikube (⭐32k)](https://github.com/kubernetes/minikube) — Run Kubernetes locally ☆`32,289`
46. [abiosoft/colima (⭐32k)](https://github.com/abiosoft/colima) — Container runtimes on macOS (and Linux) with minimal setup ☆`31,953`
47. [influxdata/influxdb (⭐32k)](https://github.com/influxdata/influxdb) — Scalable datastore for metrics, events, and real-time analytics ☆`31,849`
48. [netbirdio/netbird (⭐32k)](https://github.com/netbirdio/netbird) — Mesh network across machines you control ☆`31,566`
49. [spf13/viper (⭐31k)](https://github.com/spf13/viper) — Go configuration with fangs ☆`30,622`
50. [helm/helm (⭐30k)](https://github.com/helm/helm) — The Kubernetes Package Manager ☆`30,605`
51. [goharbor/harbor (⭐30k)](https://github.com/goharbor/harbor) — Container registry with access control and scanning ☆`29,853`
52. [grafana/loki (⭐29k)](https://github.com/grafana/loki) — Like Prometheus, but for logs. ☆`29,364`
53. [fyne-io/fyne (⭐29k)](https://github.com/fyne-io/fyne) — Cross platform GUI toolkit in Go inspired by Material Design ☆`28,874`
54. [stretchr/testify (⭐26k)](https://github.com/stretchr/testify) — Assertions and mocks for testing ☆`26,264`
55. [go-kratos/kratos (⭐26k)](https://github.com/go-kratos/kratos) — Your ultimate Go microservices framework for the cloud-native era. ☆`26,048`
56. [pulumi/pulumi (⭐26k)](https://github.com/pulumi/pulumi) — Pulumi - Infrastructure as Code in any programming language ☆`25,980`
57. [cilium/cilium (⭐26k)](https://github.com/cilium/cilium) — eBPF-based Networking, Security, and Observability ☆`25,960`
58. [sirupsen/logrus (⭐26k)](https://github.com/sirupsen/logrus) — Structured, pluggable logging for Go. ☆`25,776`
59. [gocolly/colly (⭐26k)](https://github.com/gocolly/colly) — Web scraping framework for Go ☆`25,610`
60. [tsenart/vegeta (⭐25k)](https://github.com/tsenart/vegeta) — HTTP load testing tool and library. It's over 9000! ☆`25,261`
61. [dolthub/dolt (⭐25k)](https://github.com/dolthub/dolt) — Dolt – Git for Data ☆`25,057`
62. [go-delve/delve (⭐25k)](https://github.com/go-delve/delve) — Delve is a debugger for the Go programming language. ☆`24,986`
63. [temporalio/temporal (⭐25k)](https://github.com/temporalio/temporal) — Temporal service ☆`24,900`
64. [charmbracelet/gum (⭐25k)](https://github.com/charmbracelet/gum) — A tool for glamorous shell scripts ☆`24,803`
65. [argoproj/argo-cd (⭐25k)](https://github.com/argoproj/argo-cd) — Declarative Continuous Deployment for Kubernetes ☆`24,764`
66. [FiloSottile/age (⭐24k)](https://github.com/FiloSottile/age) — Simple encryption tool ☆`24,763`
67. [uber-go/zap (⭐25k)](https://github.com/uber-go/zap) — Fast structured logging ☆`24,705`
68. [urfave/cli (⭐24k)](https://github.com/urfave/cli) — Fast CLI framework for Go ☆`24,332`
69. [air-verse/air (⭐24k)](https://github.com/air-verse/air) — Live reload for Go apps ☆`24,164`
70. [valyala/fasthttp (⭐24k)](https://github.com/valyala/fasthttp) — Fast HTTP package for Go ☆`23,522`
71. [jaegertracing/jaeger (⭐23k)](https://github.com/jaegertracing/jaeger) — Distributed tracing platform ☆`23,488`
72. [go-chi/chi (⭐23k)](https://github.com/go-chi/chi) — Lightweight idiomatic HTTP router ☆`23,298`
73. [grpc/grpc-go (⭐23k)](https://github.com/grpc/grpc-go) — The Go language implementation of gRPC. HTTP/2 based RPC ☆`23,135`
74. [micro/go-micro (⭐23k)](https://github.com/micro/go-micro) — A framework for agents, tools and services ☆`23,076`
75. [lima-vm/lima (⭐22k)](https://github.com/lima-vm/lima) — Linux virtual machines, with a focus on running containers ☆`22,570`
76. [redis/go-redis (⭐22k)](https://github.com/redis/go-redis) — Redis Go client ☆`22,291`
77. [dgraph-io/dgraph (⭐22k)](https://github.com/dgraph-io/dgraph) — high-performance graph database for real-time use cases ☆`21,854`
78. [containerd/containerd (⭐22k)](https://github.com/containerd/containerd) — An open and reliable container runtime ☆`21,562`
79. [samber/lo (⭐21k)](https://github.com/samber/lo) — Lodash-style utilities for Go ☆`21,454`
80. [vitessio/vitess (⭐21k)](https://github.com/vitessio/vitess) — Database clustering for MySQL ☆`21,445`
81. [nats-io/nats-server (⭐21k)](https://github.com/nats-io/nats-server) — High-performance NATS message server ☆`21,342`
82. [qax-os/excelize (⭐21k)](https://github.com/qax-os/excelize) — Excel XLSX library for Go ☆`21,166`
83. [gravitational/teleport (⭐21k)](https://github.com/gravitational/teleport) — Access gateway for servers, Kubernetes, and databases ☆`21,164`
84. [gofr-dev/gofr (⭐21k)](https://github.com/gofr-dev/gofr) — Microservice framework for Go ☆`20,766`
85. [antonmedv/fx (⭐21k)](https://github.com/antonmedv/fx) — Terminal JSON viewer & processor ☆`20,730`
86. [apache/casbin (⭐21k)](https://github.com/apache/casbin) — Authorization library for Go ☆`20,530`
87. [go-playground/validator (⭐20k)](https://github.com/go-playground/validator) — Struct and field validation for Go ☆`20,245`
88. [keploy/keploy (⭐20k)](https://github.com/keploy/keploy) — API testing with auto mocks ☆`20,113`
89. [golangci/golangci-lint (⭐20k)](https://github.com/golangci/golangci-lint) — Fast linters runner for Go ☆`19,570`
90. [google/cadvisor (⭐20k)](https://github.com/google/cadvisor) — Reports resource use of running containers ☆`19,566`
91. [golang-migrate/migrate (⭐19k)](https://github.com/golang-migrate/migrate) — Database migrations. CLI and Golang library. ☆`19,199`
92. [sqlc-dev/sqlc (⭐19k)](https://github.com/sqlc-dev/sqlc) — Generate type-safe code from SQL ☆`18,608`
93. [slackhq/nebula (⭐19k)](https://github.com/slackhq/nebula) — Overlay network for hosts you control ☆`18,603`
94. [VictoriaMetrics/VictoriaMetrics (⭐18k)](https://github.com/VictoriaMetrics/VictoriaMetrics) — Fast time series database and monitoring ☆`18,341`
95. [tinygo-org/tinygo (⭐18k)](https://github.com/tinygo-org/tinygo) — Go compiler for microcontrollers ☆`18,190`
96. [rqlite/rqlite (⭐18k)](https://github.com/rqlite/rqlite) — Lightweight distributed SQLite ☆`17,995`
97. [influxdata/telegraf (⭐18k)](https://github.com/influxdata/telegraf) — Collects metrics, logs, and events ☆`17,938`
98. [ory/hydra (⭐18k)](https://github.com/ory/hydra) — OAuth2 and OpenID Connect server ☆`17,703`
99. [ent/ent (⭐17k)](https://github.com/ent/ent) — An entity framework for Go ☆`17,245`
100.    [ipfs/kubo (⭐17k)](https://github.com/ipfs/kubo) — IPFS daemon with CLI, HTTP gateway, and RPC ☆`17,196`

***

## 🌱 2 rising

> Updated in the last two months, and still under the star threshold. Newest first.

1.  [balinomad/go-mockfs (⭐9)](https://github.com/balinomad/go-mockfs) — Filesystem mocks for Go tests, with errors and latency ☆`9`
2.  [yanet-platform/xnetip (⭐1)](https://github.com/yanet-platform/xnetip) — Fast IPv4/IPv6 set operations with arbitrary masks ☆`1`

## Gophers

*   [MariaLetta/free-gophers-pack (⭐4k)](https://github.com/MariaLetta/free-gophers-pack) — This pack of 100+ gopher pictures and elements
*   [keygx/Go-gopher-Vector (⭐77)](https://github.com/keygx/Go-gopher-Vector) — Go gopher Vector Data (.ai, .svg)
*   [ashleymcnamara/gophers (⭐3.1k)](https://github.com/ashleymcnamara/gophers) — Gopher Artwork by Ashley McNamara
*   [sillecelik/go-gopher (⭐164)](https://github.com/sillecelik/go-gopher) — The Go Gopher Amigurumi Pattern
*   [GolangUA/gopher-logos (⭐142)](https://github.com/GolangUA/gopher-logos) — adorable gopher logos
*   [egonelbre/gophers (⭐3.9k)](https://github.com/egonelbre/gophers) — gophers artwork
*   [scraly/gophers (⭐36)](https://github.com/scraly/gophers) — Gopher artwork (Golang mascot)

## Contributing

Please see [CONTRIBUTING](https://github.com/abordage/awesome-go/blob/main/README.md/.github/CONTRIBUTING.md) for details.

## Feedback

Found something wrong? Open an issue or submit a pull request — contributions are welcome!

## Credits

*   [avelino/awesome-go (⭐196k)](https://github.com/avelino/awesome-go)
*   [All Contributors (⭐6)](https://github.com/abordage/awesome-go/graphs/contributors)

## License

The MIT License (MIT). Please see [License File](https://github.com/abordage/awesome-go/blob/main/README.md/LICENSE) for more information.

