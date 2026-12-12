# Awesome Go Overview

Structured collection of Go frameworks, libraries, tools, and resources. Automatically maintained and up-to-date with metadata, filtering, and comprehensive categorization.

[🏠 Home](/README.md) · [🔥 Feed](https://www.trackawesomelist.com/abordage/awesome-go/rss.xml) · [📮 Subscribe](https://trackawesomelist.us17.list-manage.com/subscribe?u=d2f0117aa829c83a63ec63c2f&id=36a103854c) · [❤️  Sponsor](https://github.com/sponsors/theowenyoung) · [😺 abordage/awesome-go](https://github.com/abordage/awesome-go) · ⭐ 6 · 🏷️ Programming Languages

[ [Daily](/content/abordage/awesome-go/README.md) / [Weekly](/content/abordage/awesome-go/week/README.md) / Overview ]

---

# Awesome Go

![Awesome](https://raw.githubusercontent.com/abordage/schemas/main/badges/awesome.svg)
[![Last update](https://img.shields.io/github/last-commit/abordage/awesome-go?label=last%20update)](https://github.com/abordage/awesome-go/blob/main/README.md/README.md)
![Repositories](https://img.shields.io/badge/repositories-1,125-06b6d4)
[![Contributors](https://img.shields.io/github/contributors/abordage/awesome-go?color=blue)](https://github.com/abordage/awesome-go/graphs/contributors)
![Total Stars](https://img.shields.io/badge/total%20stars-6,522,505-gold)
[![License](https://img.shields.io/github/license/abordage/awesome-go)](https://github.com/abordage/awesome-go/blob/main/README.md/LICENSE)

**Automated. Curated. Ranked.**

Go libraries, tools, and applications from the community. This awesome list is automatically maintained with daily GitHub API updates. Projects are re-ranked daily based on current activity metrics.

**Daily process:** Merge community PRs → Scan repos → Filter stale projects → Recalculate scores → Rebuild list

<details>
<summary>Contents</summary>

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

</details>

## AI & Machine Learning

<a id="ai--machine-learning--ai-apis"></a>
**AI APIs**

*   Calls the OpenAI API, including chat, images, and audio [sashabaranov/go-openai (⭐11k)](https://github.com/sashabaranov/go-openai) ☆`10,812`
*   Calls the wit.ai HTTP API [wit-ai/wit-go (⭐170)](https://github.com/wit-ai/wit-go) ☆`170`

<a id="ai--machine-learning--artificial-intelligence"></a>
**Artificial Intelligence**

*   Runs open models on your machine, or through its cloud [ollama/ollama (⭐188k)](https://github.com/ollama/ollama) ☆`189,879`
*   Runs open models for chat, images, and speech on your machines [mudler/LocalAI (⭐51k)](https://github.com/mudler/LocalAI) ☆`50,799`
*   Routes one OpenAI-style API to many model providers [maximhq/bifrost (⭐10k)](https://github.com/maximhq/bifrost) ☆`10,350`
*   Builds LLM apps in Go from chains, tools, and models [tmc/langchaingo (⭐9.8k)](https://github.com/tmc/langchaingo) ☆`9,815`
*   Stores embeddings in the process, with no separate database [philippgille/chromem-go (⭐1.1k)](https://github.com/philippgille/chromem-go) ☆`1,079`
*   Finds and calls UTCP tools from one client [universal-tool-calling-protocol/go-utcp (⭐137)](https://github.com/universal-tool-calling-protocol/go-utcp) ☆`139`
*   Picks an Ollama server and fails over when one is down [presbrey/ollamafarm (⭐103)](https://github.com/presbrey/ollamafarm) ☆`103`

<a id="ai--machine-learning--machine-learning"></a>
**Machine Learning**

*   Trains and runs models in Go, with GPU math [gomlx/gomlx (⭐1.7k)](https://github.com/gomlx/gomlx) ☆`1,709`
*   Classifies text with a naive Bayes model [jbrukh/bayesian (⭐817)](https://github.com/jbrukh/bayesian) ☆`815`
*   Runs ONNX transformer pipelines for text, vision, and audio [knights-analytics/hugot (⭐668)](https://github.com/knights-analytics/hugot) ☆`669`
*   Trains a small feed-forward network on the CPU [patrikeh/go-deep (⭐555)](https://github.com/patrikeh/go-deep) ☆`555`

## Audio & Video

<a id="audio--video--audio"></a>
**Audio**

*   Plays sound from memory or a stream, with no Cgo [ebitengine/oto (⭐2k)](https://github.com/ebitengine/oto) ☆`1,994`
*   Plays and records audio through PortAudio [gordonklaus/portaudio (⭐845)](https://github.com/gordonklaus/portaudio) ☆`845`
*   Plays and captures audio through miniaudio [gen2brain/malgo (⭐440)](https://github.com/gen2brain/malgo) ☆`442`
*   Reads FLAC streams, frames, and metadata [mewkiz/flac (⭐366)](https://github.com/mewkiz/flac) ☆`368`
*   Decodes MP3 frames into PCM [tosone/minimp3 (⭐135)](https://github.com/tosone/minimp3) ☆`135`

<a id="audio--video--images"></a>
**Images**

*   Calls OpenCV 4 for computer vision [hybridgroup/gocv (⭐7.5k)](https://github.com/hybridgroup/gocv) ☆`7,522`
*   Processes images in parallel, in pure Go [anthonynsimon/bild (⭐4.2k)](https://github.com/anthonynsimon/bild) ☆`4,222`
*   Resizes and transforms images through an HTTP server [cshum/imagor (⭐4.1k)](https://github.com/cshum/imagor) ☆`4,074`
*   Resizes images in front of your own storage [thoas/picfit (⭐2.3k)](https://github.com/thoas/picfit) ☆`2,341`
*   Calls ImageMagick through the MagickWand C API [gographics/imagick (⭐1.9k)](https://github.com/gographics/imagick) ☆`1,878`
*   Draws vector graphics to SVG, PDF, and raster images [tdewolff/canvas (⭐1.8k)](https://github.com/tdewolff/canvas) ☆`1,852`
*   Resizes and processes images through libvips [davidbyttow/govips (⭐1.7k)](https://github.com/davidbyttow/govips) ☆`1,685`
*   Draws a QR code from version 1 through 40 [yeqown/go-qrcode (⭐869)](https://github.com/yeqown/go-qrcode) ☆`869`
*   Encodes lossless WebP without libwebp [HugoSmits86/nativewebp (⭐461)](https://github.com/HugoSmits86/nativewebp) ☆`461`
*   Hides a file in an image and reads it back [auyer/steganography (⭐354)](https://github.com/auyer/steganography) ☆`354`
*   Encodes and decodes lossy and lossless WebP, with no cgo [kolesa-team/go-webp (⭐318)](https://github.com/kolesa-team/go-webp) ☆`321`
*   Reads and writes glTF and GLB files [qmuntal/gltf (⭐290)](https://github.com/qmuntal/gltf) ☆`290`
*   Transforms images over HTTP, including WebP and AVIF [Pixboost/transformimgs (⭐293)](https://github.com/Pixboost/transformimgs) ☆`293`
*   Draws with cairo and can use a Go image [ungerik/go-cairo (⭐152)](https://github.com/ungerik/go-cairo) ☆`152`
*   Draws GitHub-style identicon avatars [aofei/cameron (⭐131)](https://github.com/aofei/cameron) ☆`131`
*   Encodes, styles, and decodes a QR code [piglig/go-qr (⭐72)](https://github.com/piglig/go-qr) ☆`73`

<a id="audio--video--video"></a>
**Video**

*   Calls FFmpeg through Go bindings for n9.0 [asticode/go-astiav (⭐751)](https://github.com/asticode/go-astiav) ☆`752`
*   Reads and writes SRT, WebVTT, ASS, and TTML subtitles [asticode/go-astisub (⭐728)](https://github.com/asticode/go-astisub) ☆`728`
*   Parses and writes fragmented and progressive MP4 files [Eyevinn/mp4ff (⭐671)](https://github.com/Eyevinn/mp4ff) ☆`671`
*   Demuxes and muxes MPEG transport streams [asticode/go-astits (⭐619)](https://github.com/asticode/go-astits) ☆`619`
*   Plays media through libVLC [adrg/libvlc-go (⭐509)](https://github.com/adrg/libvlc-go) ☆`509`
*   Parses and writes HLS m3u8 playlists [Eyevinn/hls-m3u8 (⭐75)](https://github.com/Eyevinn/hls-m3u8) ☆`74`
*   Watches IP cameras and records when it sees a person or a car [jonoton/scout (⭐30)](https://github.com/jonoton/scout) ☆`30`
*   Parses and writes MPEG-DASH manifests [unki2aut/go-mpd (⭐32)](https://github.com/unki2aut/go-mpd) ☆`32`

## Auth

<a id="auth--authentication"></a>
**Authentication**

*   Serves OAuth 2.0 and OpenID Connect, and uses your login app [ory/hydra (⭐18k)](https://github.com/ory/hydra) ☆`17,715`
*   Signs users in through OAuth, OIDC, SAML, and LDAP [casdoor/casdoor (⭐15k)](https://github.com/casdoor/casdoor) ☆`15,070`
*   Creates and checks JSON Web Tokens [golang-jwt/jwt (⭐9.3k)](https://github.com/golang-jwt/jwt) ☆`9,288`
*   Signs a web app in through many OAuth providers [markbates/goth (⭐6.6k)](https://github.com/markbates/goth) ☆`6,631`
*   Acts as an OAuth 2.0 client [golang/oauth2 (⭐5.9k)](https://github.com/golang/oauth2) ☆`5,913`
*   Adds modular login and account features to a web app [aarondl/authboss (⭐4.2k)](https://github.com/aarondl/authboss) ☆`4,203`
*   Loads and saves HTTP session data in middleware [alexedwards/scs (⭐2.6k)](https://github.com/alexedwards/scs) ☆`2,652`
*   Signs, encrypts, and checks JOSE tokens, including JWT [lestrrat-go/jwx (⭐2.4k)](https://github.com/lestrrat-go/jwx) ☆`2,451`
*   Golang OAuth2 server library [openshift/osin (⭐1.9k)](https://github.com/openshift/osin) ☆`1,937`
*   Go login handlers for authentication providers (OAuth1, OAuth2) [dghubble/gologin (⭐2k)](https://github.com/dghubble/gologin) ☆`1,959`
*   OpenID Connect client and server [zitadel/oidc (⭐1.9k)](https://github.com/zitadel/oidc) ☆`1,935`
*   An implementation of JOSE standards (JWE, JWS, JWT) in Go [go-jose/go-jose (⭐551)](https://github.com/go-jose/go-jose) ☆`554`
*   Jeff provides the simplest way to manage web sessions in Go. [abraithwaite/jeff (⭐270)](https://github.com/abraithwaite/jeff) ☆`270`
*   Goiabada is an OAuth2 / OpenID Connect server written in Go. [leodip/goiabada (⭐205)](https://github.com/leodip/goiabada) ☆`206`
*   Straightforward HTTP session management [jellydator/sessionup (⭐131)](https://github.com/jellydator/sessionup) ☆`131`
*   Encrypted API tokens [essentialkaos/branca (⭐100)](https://github.com/essentialkaos/branca) ☆`100`
*   Simple JWT Golang [brianvoe/sjwt (⭐123)](https://github.com/brianvoe/sjwt) ☆`123`
*   Cookiestxt implement parser of cookies txt format [mengzhuo/cookiestxt (⭐23)](https://github.com/mengzhuo/cookiestxt) ☆`23`

<a id="auth--authorization"></a>
**Authorization**

*   Authorization library for Go [apache/casbin (⭐21k)](https://github.com/apache/casbin) ☆`20,546`
*   Fine-grained authorization server [openfga/openfga (⭐6.2k)](https://github.com/openfga/openfga) ☆`6,269`
*   Customizable permission server [ory/keto (⭐5.4k)](https://github.com/ory/keto) ☆`5,428`
*   Open core authorization layer [cerbos/cerbos (⭐4.7k)](https://github.com/cerbos/cerbos) ☆`4,686`

## Bots & Chat

<a id="bots--chat--bot-frameworks"></a>
**Bot Frameworks**

*   Telebot is a Telegram bot framework in Go. [tucnak/telebot (⭐4.7k)](https://github.com/tucnak/telebot) ☆`4,655`
*   Telegram Bot API Go framework [go-telegram/bot (⭐1.9k)](https://github.com/go-telegram/bot) ☆`1,899`
*   Telegram Bot API library for Go [mymmrac/telego (⭐1.1k)](https://github.com/mymmrac/telego) ☆`1,083`
*   A Golang library and framework for the Discord API. [diamondburned/arikawa (⭐609)](https://github.com/diamondburned/arikawa) ☆`611`
*   An elegant and concurrent library for the Telegram bot API in Go. [NicoNex/echotron (⭐447)](https://github.com/NicoNex/echotron) ☆`447`
*   Go irc client for twitch.tv [gempir/go-twitch-irc (⭐405)](https://github.com/gempir/go-twitch-irc) ☆`405`
*   Slack bot for Jenkins, Jira, PRs [innogames/slack-bot (⭐211)](https://github.com/innogames/slack-bot) ☆`210`
*   Telegram Bot API client [mr-linch/go-tg (⭐136)](https://github.com/mr-linch/go-tg) ☆`138`
*   Client lib for Telegram bot api [onrik/micha (⭐35)](https://github.com/onrik/micha) ☆`35`

<a id="bots--chat--chat-apis"></a>
**Chat APIs**

*   (Golang) Go bindings for Discord [bwmarrin/discordgo (⭐6k)](https://github.com/bwmarrin/discordgo) ☆`6,001`
*   Slack API in Go [slack-go/slack (⭐5k)](https://github.com/slack-go/slack) ☆`4,979`
*   A Facebook Graph API SDK For Go. [huandu/facebook (⭐1.5k)](https://github.com/huandu/facebook) ☆`1,496`
*   Lark/Feishu Open API SDK [chyroc/lark (⭐476)](https://github.com/chyroc/lark) ☆`476`
*   Feishu/Lark SDK for Go [go-lark/lark (⭐248)](https://github.com/go-lark/lark) ☆`248`
*   Next-gen Discord API library [switchupcb/disgo (⭐116)](https://github.com/switchupcb/disgo) ☆`116`

## CLI & Terminal

<a id="cli--terminal--advanced-console-uis"></a>
**Advanced Console UIs**

*   A powerful little TUI framework [charmbracelet/bubbletea (⭐46k)](https://github.com/charmbracelet/bubbletea) ☆`46,121`
*   Terminal JSON viewer & processor [antonmedv/fx (⭐21k)](https://github.com/antonmedv/fx) ☆`20,738`
*   Golang terminal dashboard [gizak/termui (⭐14k)](https://github.com/gizak/termui) ☆`13,594`
*   Style definitions for nice terminal layouts [charmbracelet/lipgloss (⭐12k)](https://github.com/charmbracelet/lipgloss) ☆`12,222`
*   Minimalist Go package aimed at creating Console User Interfaces. [jroimartin/gocui (⭐11k)](https://github.com/jroimartin/gocui) ☆`10,626`
*   TUI components for Bubble Tea [charmbracelet/bubbles (⭐9.1k)](https://github.com/charmbracelet/bubbles) ☆`9,101`
*   Modern terminal output library [pterm/pterm (⭐5.6k)](https://github.com/pterm/pterm) ☆`5,572`
*   Interactive prompts for Go [c-bata/go-prompt (⭐5.5k)](https://github.com/c-bata/go-prompt) ☆`5,497`
*   Thread-safe progress bar [schollz/progressbar (⭐4.7k)](https://github.com/schollz/progressbar) ☆`4,705`
*   ASCII line graphs in terminal [guptarohit/asciigraph (⭐3.1k)](https://github.com/guptarohit/asciigraph) ☆`3,109`
*   Terminal-based dashboard [mum4k/termdash (⭐3k)](https://github.com/mum4k/termdash) ☆`3,048`
*   Terminal spinner indicators [briandowns/spinner (⭐2.5k)](https://github.com/briandowns/spinner) ☆`2,535`
*   Multi progress bar [vbauerster/mpb (⭐2.5k)](https://github.com/vbauerster/mpb) ☆`2,511`
*   Terminal color support [muesli/termenv (⭐2k)](https://github.com/muesli/termenv) ☆`2,031`
*   Terminal color rendering [gookit/color (⭐1.6k)](https://github.com/gookit/color) ☆`1,607`
*   ANSI colors for Printf [logrusorgru/aurora (⭐1.5k)](https://github.com/logrusorgru/aurora) ☆`1,494`
*   Check if terminal is TTY [mattn/go-isatty (⭐925)](https://github.com/mattn/go-isatty) ☆`927`
*   Colorable writer for Windows [mattn/go-colorable (⭐819)](https://github.com/mattn/go-colorable) ☆`820`
*   Render highly customizable boxes in the terminal [box-cli-maker/box-cli-maker (⭐668)](https://github.com/box-cli-maker/box-cli-maker) ☆`669`
*   Table component for Bubble Tea [Evertras/bubble-table (⭐578)](https://github.com/Evertras/bubble-table) ☆`576`
*   TUI application written in GO inspired by tiny-care-terminal [DMcP89/tinycare-tui (⭐22)](https://github.com/DMcP89/tinycare-tui) ☆`22`

<a id="cli--terminal--standard-cli"></a>
**Standard CLI**

*   A Commander for modern Go CLI interactions [spf13/cobra (⭐45k)](https://github.com/spf13/cobra) ☆`45,012`
*   Fast CLI framework for Go [urfave/cli (⭐24k)](https://github.com/urfave/cli) ☆`24,333`
*   Scripting shell for Go [elves/elvish (⭐6.4k)](https://github.com/elves/elvish) ☆`6,403`
*   Command-line notebook [dnote/dnote (⭐3.1k)](https://github.com/dnote/dnote) ☆`3,106`
*   POSIX/GNU-style flags [spf13/pflag (⭐2.8k)](https://github.com/spf13/pflag) ☆`2,789`
*   Command-line option parser [jessevdk/go-flags (⭐2.7k)](https://github.com/jessevdk/go-flags) ☆`2,695`
*   Struct-based argument parsing [alexflint/go-arg (⭐2.3k)](https://github.com/alexflint/go-arg) ☆`2,301`
*   Multi-shell completion binary [carapace-sh/carapace-bin (⭐2k)](https://github.com/carapace-sh/carapace-bin) ☆`2,043`
*   Build and run unikernels [nanovms/ops (⭐1.5k)](https://github.com/nanovms/ops) ☆`1,536`
*   Multi-shell completion library [carapace-sh/carapace (⭐1.5k)](https://github.com/carapace-sh/carapace) ☆`1,514`
*   Pure Go line editor with history, inspired by linenoise [peterh/liner (⭐1.1k)](https://github.com/peterh/liner) ☆`1,101`
*   Generate ASCII tree from Markdown [ddddddO/gtree (⭐366)](https://github.com/ddddddO/gtree) ☆`368`
*   Shell library with inputrc [reeflective/readline (⭐153)](https://github.com/reeflective/readline) ☆`154`
*   Generate flags from structs [urfave/sflags (⭐168)](https://github.com/urfave/sflags) ☆`168`
*   POSIX-compliant CLI parser [hedzr/cmdr (⭐144)](https://github.com/hedzr/cmdr) ☆`143`
*   Console library for Cobra [reeflective/console (⭐117)](https://github.com/reeflective/console) ☆`118`
*   Minimal but powerful CLI [jxskiss/mcli (⭐47)](https://github.com/jxskiss/mcli) ☆`47`
*   CLI library for Go [hashicorp/cli (⭐43)](https://github.com/hashicorp/cli) ☆`43`
*   Readline for Go [nyaosorg/go-readline-ny (⭐38)](https://github.com/nyaosorg/go-readline-ny) ☆`38`
*   Multi-shell completion library [carapace-sh/carapace-spec (⭐37)](https://github.com/carapace-sh/carapace-spec) ☆`37`
*   Command line option parser with completion [DavidGamba/go-getoptions (⭐59)](https://github.com/DavidGamba/go-getoptions) ☆`59`

## Concurrency

<a id="concurrency--actor-model"></a>
**Actor Model**

*   Ultra fast distributed actors for Go [asynkron/protoactor-go (⭐5.5k)](https://github.com/asynkron/protoactor-go) ☆`5,525`
*   Actor framework with network transparency [ergo-services/ergo (⭐4.7k)](https://github.com/ergo-services/ergo) ☆`4,715`
*   Blazingly fast and light-weight Actor engine written in Golang [anthdm/hollywood (⭐2.4k)](https://github.com/anthdm/hollywood) ☆`2,352`
*   Distributed actor framework [Tochemey/goakt (⭐395)](https://github.com/Tochemey/goakt) ☆`398`

<a id="concurrency--goroutines"></a>
**Goroutines**

*   Ants is the most powerful and reliable pooling solution for Go. [panjf2000/ants (⭐15k)](https://github.com/panjf2000/ants) ☆`14,525`
*   Resque-compatible background worker [benmanns/goworker (⭐2.8k)](https://github.com/benmanns/goworker) ☆`2,846`
*   High-performance worker pool [alitto/pond (⭐2.2k)](https://github.com/alitto/pond) ☆`2,204`
*   Channel-based concurrency toolkit [destel/rill (⭐1.9k)](https://github.com/destel/rill) ☆`1,896`
*   Actor model library [vladopajic/go-actor (⭐314)](https://github.com/vladopajic/go-actor) ☆`315`
*   Async computation package [reugn/async (⭐315)](https://github.com/reugn/async) ☆`316`
*   ThreadLocal for Go [timandy/routine (⭐292)](https://github.com/timandy/routine) ☆`292`
*   In-memory job queue [mborders/artifex (⭐214)](https://github.com/mborders/artifex) ☆`215`

<a id="concurrency--stream-processing"></a>
**Stream Processing**

*   Stream processing library [reugn/go-streams (⭐2.2k)](https://github.com/reugn/go-streams) ☆`2,179`
*   ETL toolset for Go [Breeze0806/go-etl (⭐193)](https://github.com/Breeze0806/go-etl) ☆`193`
*   Java Streams port for Go [mariomac/gostream (⭐174)](https://github.com/mariomac/gostream) ☆`174`
*   Machine is a workflow/pipeline library for processing data [fulminate-io/machine (⭐168)](https://github.com/fulminate-io/machine) ☆`168`
*   IO, Stream and Fiber for Go, in the style of cats and fs2 [Primetalk/goio (⭐91)](https://github.com/Primetalk/goio) ☆`91`
*   SQL-based stream processing for IoT [rulego/streamsql (⭐65)](https://github.com/rulego/streamsql) ☆`66`

## Configuration

*   Go configuration with fangs [spf13/viper (⭐31k)](https://github.com/spf13/viper) ☆`30,656`
*   Parse environment variables to structs [caarlos0/env (⭐6.4k)](https://github.com/caarlos0/env) ☆`6,364`
*   Lightweight config management [knadh/koanf (⭐4.2k)](https://github.com/knadh/koanf) ☆`4,259`
*   Command-line parser for Go [alecthomas/kong (⭐3.2k)](https://github.com/alecthomas/kong) ☆`3,217`
*   XDG Base Directory implementation [adrg/xdg (⭐1k)](https://github.com/adrg/xdg) ☆`1,034`
*   Simple config loader [cristalhq/aconfig (⭐657)](https://github.com/cristalhq/aconfig) ☆`658`
*   Config management with formats [gookit/config (⭐584)](https://github.com/gookit/config) ☆`584`
*   Simplest config loader for Go [nil-go/konf (⭐397)](https://github.com/nil-go/konf) ☆`397`
*   Hjson for Go [hjson/hjson-go (⭐359)](https://github.com/hjson/hjson-go) ☆`360`
*   Minimalist config library [kkyr/fig (⭐382)](https://github.com/kkyr/fig) ☆`381`
*   Env config library [vrischmann/envconfig (⭐250)](https://github.com/vrischmann/envconfig) ☆`250`
*   Zero-effort config management [chaindead/zerocfg (⭐200)](https://github.com/chaindead/zerocfg) ☆`201`
*   HOCON config library for Go [gurkankaymak/hocon (⭐91)](https://github.com/gurkankaymak/hocon) ☆`91`
*   Set struct fields from env, flags, files [BoRuDar/configuration (⭐108)](https://github.com/BoRuDar/configuration) ☆`108`
*   AWS System Manager interface [PaddleHQ/go-aws-ssm (⭐66)](https://github.com/PaddleHQ/go-aws-ssm) ☆`66`
*   Lightweight config management [omeid/uconfig (⭐75)](https://github.com/omeid/uconfig) ☆`75`
*   Declarative configuration [num30/config (⭐61)](https://github.com/num30/config) ☆`61`
*   Basic Configuration Language [wkhere/bcl (⭐34)](https://github.com/wkhere/bcl) ☆`35`
*   Easy env variable handling [sakirsensoy/genv (⭐45)](https://github.com/sakirsensoy/genv) ☆`45`
*   Zero-dep env package [nasermirzaei89/env (⭐22)](https://github.com/nasermirzaei89/env) ☆`22`
*   YAML config framework [romshark/yamagiconf (⭐19)](https://github.com/romshark/yamagiconf) ☆`19`
*   Config struct decoder [greencoda/confiq (⭐39)](https://github.com/greencoda/confiq) ☆`39`
*   Unify env and flag parsing [atelpis/enflag (⭐39)](https://github.com/atelpis/enflag) ☆`39`
*   Read/set map, slice, JSON data [deatil/go-array (⭐23)](https://github.com/deatil/go-array) ☆`23`

## Data Formats

<a id="data-formats--json"></a>
**JSON**

*   Fast JSON value extraction [tidwall/gjson (⭐16k)](https://github.com/tidwall/gjson) ☆`15,587`
*   A blazingly fast JSON serializing & deserializing library [bytedance/sonic (⭐9.7k)](https://github.com/bytedance/sonic) ☆`9,676`
*   Fast JSON parser for Go [valyala/fastjson (⭐2.5k)](https://github.com/valyala/fastjson) ☆`2,470`
*   Optimized JSON for Go [ohler55/ojg (⭐955)](https://github.com/ohler55/ojg) ☆`956`
*   JSON Patch diff computation [wI2L/jsondiff (⭐633)](https://github.com/wI2L/jsondiff) ☆`632`
*   Unstructured JSON solution [Andrew-M-C/go.jsonvalue (⭐201)](https://github.com/Andrew-M-C/go.jsonvalue) ☆`201`
*   High-performance JSON iterator [romshark/jscan (⭐101)](https://github.com/romshark/jscan) ☆`101`
*   Minimal JSON parser [iOliverNguyen/ujson (⭐85)](https://github.com/iOliverNguyen/ujson) ☆`85`
*   Colorized JSON output [neilotoole/jsoncolor (⭐54)](https://github.com/neilotoole/jsoncolor) ☆`54`
*   Nested property access for maps and slices [simonnilsson/ask (⭐59)](https://github.com/simonnilsson/ask) ☆`59`

<a id="data-formats--serialization"></a>
**Serialization**

*   Protocol buffers for Go [golang/protobuf (⭐10k)](https://github.com/golang/protobuf) ☆`10,081`
*   Codec for msgpack, cbor, json [ugorji/go (⭐2k)](https://github.com/ugorji/go) ☆`1,972`
*   CBOR codec with extensions [fxamacker/cbor (⭐1.1k)](https://github.com/fxamacker/cbor) ☆`1,112`
*   Goavro is a library that encodes and decodes Avro data. [linkedin/goavro (⭐1.1k)](https://github.com/linkedin/goavro) ☆`1,075`
*   CSV to struct mapping [jszwec/csvutil (⭐1k)](https://github.com/jszwec/csvutil) ☆`1,036`
*   Fixed width file parser [o1egl/fwencoder (⭐27)](https://github.com/o1egl/fwencoder) ☆`27`

<a id="data-formats--xml"></a>
**XML**

*   Generate Go struct from XML [miku/zek (⭐822)](https://github.com/miku/zek) ☆`820`
*   XPath for Go [antchfx/xpath (⭐742)](https://github.com/antchfx/xpath) ☆`743`
*   XPath XML query [antchfx/xmlquery (⭐490)](https://github.com/antchfx/xmlquery) ☆`490`

## Data Structures

<a id="data-structures--bit-packing-and-compression"></a>
**Bit-packing and Compression**

*   Compressed bitmaps for Go [RoaringBitmap/roaring (⭐3k)](https://github.com/RoaringBitmap/roaring) ☆`2,958`

<a id="data-structures--bloom-and-cuckoo-filters"></a>
**Bloom and Cuckoo Filters**

*   Bloom filter implementation [bits-and-blooms/bloom (⭐2.8k)](https://github.com/bits-and-blooms/bloom) ☆`2,840`
*   Probabilistic data structures for streams [tylertreat/BoomFilters (⭐1.6k)](https://github.com/tylertreat/BoomFilters) ☆`1,646`
*   Bloom filter compatible with pybloom [OldPanda/bloomfilter (⭐21)](https://github.com/OldPanda/bloomfilter) ☆`21`

<a id="data-structures--maps"></a>
**Maps**

*   Thread-safe concurrent hash map [mhmtszr/concurrent-swiss-map (⭐258)](https://github.com/mhmtszr/concurrent-swiss-map) ☆`259`
*   A thread-safe concurrent map for go [lrita/cmap (⭐104)](https://github.com/lrita/cmap) ☆`104`
*   Generic map library for Go [goradd/maps (⭐54)](https://github.com/goradd/maps) ☆`54`
*   Python-like dictionaries for Go [srfrog/dict (⭐48)](https://github.com/srfrog/dict) ☆`47`

<a id="data-structures--miscellaneous"></a>
**Miscellaneous**

*   Performant, threadsafe data structures [Workiva/go-datastructures (⭐8k)](https://github.com/Workiva/go-datastructures) ☆`7,981`
*   Generic set type for Go [deckarep/golang-set (⭐4.8k)](https://github.com/deckarep/golang-set) ☆`4,783`
*   Go package implementing bitsets [bits-and-blooms/bitset (⭐1.5k)](https://github.com/bits-and-blooms/bitset) ☆`1,515`
*   Data structures modeled on C++ STL [liyue201/gostl (⭐1.1k)](https://github.com/liyue201/gostl) ☆`1,146`
*   HyperLogLog with optimizations [axiomhq/hyperloglog (⭐1.1k)](https://github.com/axiomhq/hyperloglog) ☆`1,060`
*   Simple dense bitmap index in Go with binary operators [kelindar/bitmap (⭐386)](https://github.com/kelindar/bitmap) ☆`386`
*   Go implementation of Count-Min-Log [seiflotfy/count-min-log (⭐70)](https://github.com/seiflotfy/count-min-log) ☆`70`
*   Generic, zero-alloc, 100%-test covered Quadtree for golang [s0rg/quadtree (⭐41)](https://github.com/s0rg/quadtree) ☆`41`
*   Paralleling pipeline [nazar256/parapipe (⭐38)](https://github.com/nazar256/parapipe) ☆`38`
*   Simple set data structure [StudioSol/set (⭐30)](https://github.com/StudioSol/set) ☆`30`
*   Merkle hash trees [bobg/merkle (⭐24)](https://github.com/bobg/merkle) ☆`24`

<a id="data-structures--queues"></a>
**Queues**

*   Fast ring-buffer deque (double-ended queue) [gammazero/deque (⭐791)](https://github.com/gammazero/deque) ☆`792`
*   Multiple queue implementations [adrianbrad/queue (⭐370)](https://github.com/adrianbrad/queue) ☆`371`
*   SQLite-backed task queues [mikestefanello/backlite (⭐157)](https://github.com/mikestefanello/backlite) ☆`157`

## Databases

<a id="databases--caches"></a>
**Caches**

*   A high performance memory-bound Go cache [dgraph-io/ristretto (⭐7k)](https://github.com/dgraph-io/ristretto) ☆`7,016`
*   Multi-store caching library [eko/gocache (⭐2.9k)](https://github.com/eko/gocache) ☆`2,891`
*   A high performance caching library for Go [maypok86/otter (⭐2.7k)](https://github.com/maypok86/otter) ☆`2,724`
*   Fast in-memory cache for Go [VictoriaMetrics/fastcache (⭐2.4k)](https://github.com/VictoriaMetrics/fastcache) ☆`2,375`
*   An in-memory cache with item expiration and generics [jellydator/ttlcache (⭐1.3k)](https://github.com/jellydator/ttlcache) ☆`1,322`
*   Caching with advanced concurrency [viccon/sturdyc (⭐1.3k)](https://github.com/viccon/sturdyc) ☆`1,288`
*   Embeddable and distributed in-memory alternative to Redis. [EchoVault/SugarDB (⭐538)](https://github.com/EchoVault/SugarDB) ☆`538`
*   High performance in-memory cache [Yiling-J/theine-go (⭐381)](https://github.com/Yiling-J/theine-go) ☆`381`
*   In-memory caching library for read-intensive Go applications [samber/hot (⭐276)](https://github.com/samber/hot) ☆`283`
*   GC-less, fast and generic LRU cache for Go [elastic/go-freelru (⭐272)](https://github.com/elastic/go-freelru) ☆`272`
*   Preemptive optimistic caching [naughtygopher/pocache (⭐238)](https://github.com/naughtygopher/pocache) ☆`238`
*   Sharded in-memory KV cache [OrlovEvgeny/go-mcache (⭐107)](https://github.com/OrlovEvgeny/go-mcache) ☆`107`
*   A zero-dependency generic in-memory cache Go library [erni27/imcache (⭐123)](https://github.com/erni27/imcache) ☆`123`
*   High-performance generic cache [mdaliyan/icache (⭐23)](https://github.com/mdaliyan/icache) ☆`23`

<a id="databases--database-schema-migration"></a>
**Database Schema Migration**

*   Database migrations. CLI and Golang library. [golang-migrate/migrate (⭐19k)](https://github.com/golang-migrate/migrate) ☆`19,251`
*   Database DevSecOps platform [bytebase/bytebase (⭐15k)](https://github.com/bytebase/bytebase) ☆`14,782`
*   A database migration tool. Supports SQL migrations and Go functions. [pressly/goose (⭐12k)](https://github.com/pressly/goose) ☆`11,922`
*   Declarative schema migrations with schema-as-code workflows [ariga/atlas (⭐8.9k)](https://github.com/ariga/atlas) ☆`8,870`
*   A lightweight, framework-agnostic database migration tool. [amacneil/dbmate (⭐7.6k)](https://github.com/amacneil/dbmate) ☆`7,595`
*   SQL schema migration tool for Go. [rubenv/sql-migrate (⭐3.4k)](https://github.com/rubenv/sql-migrate) ☆`3,416`
*   Declarative pure-SQL schema management for MySQL and MariaDB [skeema/skeema (⭐1.4k)](https://github.com/skeema/skeema) ☆`1,383`
*   Minimalistic database migration helper for Gorm ORM [go-gormigrate/gormigrate (⭐1.2k)](https://github.com/go-gormigrate/gormigrate) ☆`1,179`
*   SQL parsing and migration toolkit [sunary/sqlize (⭐125)](https://github.com/sunary/sqlize) ☆`125`
*   A Go package to help write migrations with go-pg/pg. [robinjoseph08/go-pg-migrations (⭐87)](https://github.com/robinjoseph08/go-pg-migrations) ☆`87`
*   Embedded schema migration package for Go [adlio/schema (⭐44)](https://github.com/adlio/schema) ☆`44`
*   Database schema migrations on a per-library basis \[Go] [muir/libschema (⭐19)](https://github.com/muir/libschema) ☆`19`

<a id="databases--database-tools"></a>
**Database Tools**

*   Database clustering for MySQL [vitessio/vitess (⭐21k)](https://github.com/vitessio/vitess) ☆`21,449`
*   Streaming replication for SQLite. [benbjohnson/litestream (⭐15k)](https://github.com/benbjohnson/litestream) ☆`14,881`
*   Cross-platform client for PostgreSQL databases [sosedoff/pgweb (⭐9.6k)](https://github.com/sosedoff/pgweb) ☆`9,574`
*   A powerful mysql toolset with Go [go-mysql-org/go-mysql (⭐5k)](https://github.com/go-mysql-org/go-mysql) ☆`4,979`
*   PostgreSQL REST API server [prest/prest (⭐4.6k)](https://github.com/prest/prest) ☆`4,642`
*   Open-Source ClickHouse http proxy and load balancer [ContentSquare/chproxy (⭐1.5k)](https://github.com/ContentSquare/chproxy) ☆`1,489`
*   Advanced PostgreSQL scheduler [cybertec-postgresql/pg\_timetable (⭐1.4k)](https://github.com/cybertec-postgresql/pg_timetable) ☆`1,409`
*   Effortless database administration tool [liweiyi88/onedump (⭐1k)](https://github.com/liweiyi88/onedump) ☆`1,004`
*   Redis RDB parser for Go [HDT3213/rdb (⭐634)](https://github.com/HDT3213/rdb) ☆`633`
*   Batch inserts for ClickHouse [nikepan/clickhouse-bulk (⭐511)](https://github.com/nikepan/clickhouse-bulk) ☆`512`
*   MySQL proxy with read/write split [wesql/wescale (⭐316)](https://github.com/wesql/wescale) ☆`317`
*   Database gateway for building data-driven applications [gatewayd-io/gatewayd (⭐290)](https://github.com/gatewayd-io/gatewayd) ☆`291`
*   Database benchmarking tool [sj14/dbbench (⭐118)](https://github.com/sj14/dbbench) ☆`117`
*   Multi-tenancy for GORM [bartventer/gorm-multitenancy (⭐89)](https://github.com/bartventer/gorm-multitenancy) ☆`89`
*   Safe access to production databases [kazhuravlev/database-gateway (⭐41)](https://github.com/kazhuravlev/database-gateway) ☆`40`
*   Generate CSV from data models [codingconcepts/dg (⭐46)](https://github.com/codingconcepts/dg) ☆`46`

<a id="databases--databases-implemented-in-go"></a>
**Databases Implemented in Go**

*   The Prometheus monitoring system and time series database. [prometheus/prometheus (⭐68k)](https://github.com/prometheus/prometheus) ☆`68,511`
*   Cloud-native vector database [milvus-io/milvus (⭐47k)](https://github.com/milvus-io/milvus) ☆`46,851`
*   Cloud-native distributed SQL DB [pingcap/tidb (⭐41k)](https://github.com/pingcap/tidb) ☆`40,817`
*   Cloud native distributed SQL database [cockroachdb/cockroach (⭐33k)](https://github.com/cockroachdb/cockroach) ☆`32,665`
*   Scalable datastore for metrics, events, and real-time analytics [influxdata/influxdb (⭐32k)](https://github.com/influxdata/influxdb) ☆`31,857`
*   Dolt – Git for Data [dolthub/dolt (⭐25k)](https://github.com/dolthub/dolt) ☆`25,104`
*   High-performance graph database for real-time use cases [dgraph-io/dgraph (⭐22k)](https://github.com/dgraph-io/dgraph) ☆`21,856`
*   Fast time series database and monitoring [VictoriaMetrics/VictoriaMetrics (⭐18k)](https://github.com/VictoriaMetrics/VictoriaMetrics) ☆`18,412`
*   Lightweight distributed SQLite [rqlite/rqlite (⭐18k)](https://github.com/rqlite/rqlite) ☆`18,007`
*   Vector database for objects and embeddings [weaviate/weaviate (⭐17k)](https://github.com/weaviate/weaviate) ☆`16,994`
*   Fast key-value DB in Go. [dgraph-io/badger (⭐16k)](https://github.com/dgraph-io/badger) ☆`15,961`
*   Low-latency key/value engine on Valkey with storage tiers [dicedb/dicedb (⭐11k)](https://github.com/dicedb/dicedb) ☆`10,779`
*   An embedded key/value database for Go. [etcd-io/bbolt (⭐9.9k)](https://github.com/etcd-io/bbolt) ☆`9,991`
*   Immutable database with SQL [codenotary/immudb (⭐9.1k)](https://github.com/codenotary/immudb) ☆`9,062`
*   RocksDB/LevelDB inspired key-value database in Go [cockroachdb/pebble (⭐6.1k)](https://github.com/cockroachdb/pebble) ☆`6,257`
*   Fast key/value storage engine [rosedblabs/rosedb (⭐4.9k)](https://github.com/rosedblabs/rosedb) ☆`4,887`
*   Embeddable in-memory key/value DB [tidwall/buntdb (⭐4.9k)](https://github.com/tidwall/buntdb) ☆`4,877`
*   Redis re-implemented with SQL [nalgeon/redka (⭐4.6k)](https://github.com/nalgeon/redka) ☆`4,569`
*   Simple embeddable key/value store [nutsdb/nutsdb (⭐3.6k)](https://github.com/nutsdb/nutsdb) ☆`3,590`
*   Scalable time-series database [lindb/lindb (⭐3.1k)](https://github.com/lindb/lindb) ☆`3,063`
*   Key-value database with LSM and B+ tree [lotusdblabs/lotusdb (⭐2.3k)](https://github.com/lotusdblabs/lotusdb) ☆`2,256`
*   Embedded database for Go [objectbox/objectbox-go (⭐1.3k)](https://github.com/objectbox/objectbox-go) ☆`1,272`
*   Simple, fast key-val storage [couchbase/moss (⭐1k)](https://github.com/couchbase/moss) ☆`1,013`
*   Embedded database for accounts transactions. [claygod/transaction (⭐137)](https://github.com/claygod/transaction) ☆`137`
*   Tiny Redis server in Go [xgzlucario/rotom (⭐42)](https://github.com/xgzlucario/rotom) ☆`43`

<a id="databases--distributed-storage"></a>
**Distributed Storage**

*   Fast distributed storage for blobs [seaweedfs/seaweedfs (⭐36k)](https://github.com/seaweedfs/seaweedfs) ☆`36,519`
*   Distributed POSIX filesystem [juicedata/juicefs (⭐15k)](https://github.com/juicedata/juicefs) ☆`14,822`

<a id="databases--interfaces-to-multiple-backends"></a>
**Interfaces to Multiple Backends**

*   Key-value store abstraction [philippgille/gokv (⭐829)](https://github.com/philippgille/gokv) ☆`829`
*   Transaction manager for Go [avito-tech/go-transaction-manager (⭐426)](https://github.com/avito-tech/go-transaction-manager) ☆`428`
*   Datastore Connectivity in go [viant/dsc (⭐38)](https://github.com/viant/dsc) ☆`38`
*   Generic Golang Key/Value trait for AWS storage services [fogfish/dynamo (⭐24)](https://github.com/fogfish/dynamo) ☆`24`

<a id="databases--nosql-database-drivers"></a>
**NoSQL Database Drivers**

*   Redis Go client [redis/go-redis (⭐22k)](https://github.com/redis/go-redis) ☆`22,298`
*   Go client for Redis [gomodule/redigo (⭐9.8k)](https://github.com/gomodule/redigo) ☆`9,839`
*   The Official Golang driver for MongoDB [mongodb/mongo-go-driver (⭐8.5k)](https://github.com/mongodb/mongo-go-driver) ☆`8,551`
*   Go Memcached client library #golang [bradfitz/gomemcache (⭐1.9k)](https://github.com/bradfitz/gomemcache) ☆`1,888`
*   Go driver for MongoDB [qiniu/qmgo (⭐1.4k)](https://github.com/qiniu/qmgo) ☆`1,354`
*   MongoDB ODM for Go based on official driver [Kamva/mgm (⭐763)](https://github.com/Kamva/mgm) ☆`764`
*   Aerospike Client Go [aerospike/aerospike-client-go (⭐459)](https://github.com/aerospike/aerospike-client-go) ☆`459`
*   The Couchbase Go SDK [couchbase/gocb (⭐376)](https://github.com/couchbase/gocb) ☆`376`
*   CouchDB client interface [go-kivik/kivik (⭐346)](https://github.com/go-kivik/kivik) ☆`346`
*   Couchbase client in Go [couchbase/go-couchbase (⭐321)](https://github.com/couchbase/go-couchbase) ☆`321`
*   MongoDB driver wrapper with generics [chenmingyong0423/go-mongox (⭐222)](https://github.com/chenmingyong0423/go-mongox) ☆`222`
*   Binary Memcached client with sharding [aliexpressru/gomemcached (⭐23)](https://github.com/aliexpressru/gomemcached) ☆`23`

<a id="databases--orm"></a>
**ORM**

*   The fantastic ORM library for Golang, aims to be developer friendly [go-gorm/gorm (⭐40k)](https://github.com/go-gorm/gorm) ☆`40,020`
*   An entity framework for Go [ent/ent (⭐17k)](https://github.com/ent/ent) ☆`17,252`
*   Generate a Go ORM tailored to your database schema. [aarondl/sqlboiler (⭐7k)](https://github.com/aarondl/sqlboiler) ☆`6,975`
*   SQL-first Golang ORM [uptrace/bun (⭐5k)](https://github.com/uptrace/bun) ☆`5,012`
*   Data access layer for databases [upper/db (⭐3.7k)](https://github.com/upper/db) ☆`3,665`
*   SQL builder with ORM generator [stephenafamo/bob (⭐1.8k)](https://github.com/stephenafamo/bob) ☆`1,812`
*   SQL builder with zero-config ORM [huandu/go-sqlbuilder (⭐1.7k)](https://github.com/huandu/go-sqlbuilder) ☆`1,730`
*   Modern ORM for Golang [go-rel/rel (⭐788)](https://github.com/go-rel/rel) ☆`788`
*   CQL: Compiled Query Language [FrancoLiberali/cql (⭐17)](https://github.com/FrancoLiberali/cql) ☆`17`
*   A simple package that encapsulates database operations. [hashicorp/go-dbw (⭐19)](https://github.com/hashicorp/go-dbw) ☆`19`

<a id="databases--query-language"></a>
**Query Language**

*   Go generate based graphql server library [99designs/gqlgen (⭐11k)](https://github.com/99designs/gqlgen) ☆`10,772`
*   Query and modify data formats [TomWright/dasel (⭐8.2k)](https://github.com/TomWright/dasel) ☆`8,243`
*   GraphQL server with a focus on ease of use [graph-gophers/graphql-go (⭐4.8k)](https://github.com/graph-gophers/graphql-go) ☆`4,751`
*   Model Query Language (mql) is a query language for your database models. [hashicorp/mql (⭐67)](https://github.com/hashicorp/mql) ☆`67`
*   JSONPath query library [AsaiYusuke/jsonpath (⭐32)](https://github.com/AsaiYusuke/jsonpath) ☆`32`

<a id="databases--relational-database-drivers"></a>
**Relational Database Drivers**

*   MySQL driver for database/sql [go-sql-driver/mysql (⭐15k)](https://github.com/go-sql-driver/mysql) ☆`15,294`
*   PostgreSQL driver and toolkit for Go [jackc/pgx (⭐14k)](https://github.com/jackc/pgx) ☆`14,631`
*   Microsoft SQL server driver written in go language [denisenkom/go-mssqldb (⭐1.9k)](https://github.com/denisenkom/go-mssqldb) ☆`1,880`
*   Go bindings to SQLite using wasm2go [ncruces/go-sqlite3 (⭐1.1k)](https://github.com/ncruces/go-sqlite3) ☆`1,158`
*   GO DRiver for ORacle DB [godror/godror (⭐600)](https://github.com/godror/godror) ☆`601`
*   Golang SQLite without cgo [cvilsmeier/sqinn-go (⭐548)](https://github.com/cvilsmeier/sqinn-go) ☆`549`
*   A Simple and Powerful Golang SQL Library [VinGarcia/ksql (⭐360)](https://github.com/VinGarcia/ksql) ☆`360`
*   SurrealDB SDK for Golang [surrealdb/surrealdb.go (⭐319)](https://github.com/surrealdb/surrealdb.go) ☆`320`
*   Firebird RDBMS sql driver for Go (golang) [nakagami/firebirdsql (⭐269)](https://github.com/nakagami/firebirdsql) ☆`269`
*   Pure Go native and database/sql driver for YDB [ydb-platform/ydb-go-sdk (⭐184)](https://github.com/ydb-platform/ydb-go-sdk) ☆`184`
*   A Go client for rqlite, the distributed database built on SQLite [rqlite/gorqlite (⭐188)](https://github.com/rqlite/gorqlite) ☆`189`
*   Apache Calcite Go [apache/calcite-avatica-go (⭐126)](https://github.com/apache/calcite-avatica-go) ☆`126`

<a id="databases--sql-query-builders"></a>
**SQL Query Builders**

*   Generate type-safe code from SQL [sqlc-dev/sqlc (⭐19k)](https://github.com/sqlc-dev/sqlc) ☆`18,656`
*   Generate Go code for databases [xo/dbtpl (⭐3.9k)](https://github.com/xo/dbtpl) ☆`3,900`
*   Type-safe SQL builder with codegen [go-jet/jet (⭐3.8k)](https://github.com/go-jet/jet) ☆`3,844`
*   SQL builder and query library for golang [doug-martin/goqu (⭐2.7k)](https://github.com/doug-martin/goqu) ☆`2,677`
*   A lightweight DSL & ORM which helps you to write SQL in Go. [lqs/sqlingo (⭐456)](https://github.com/lqs/sqlingo) ☆`457`
*   Lightweight query builder [nullism/bqb (⭐196)](https://github.com/nullism/bqb) ☆`196`
*   Go database query builder library for PostgreSQL [arthurkushman/buildsqlx (⭐185)](https://github.com/arthurkushman/buildsqlx) ☆`185`
*   Fluent SQL - flexible and powerful SQL string builder [JiveGroup/FluentSQL (⭐18)](https://github.com/JiveGroup/FluentSQL) ☆`18`

<a id="databases--search-and-analytic-databases"></a>
**Search and Analytic Databases**

*   The official Go client for Elasticsearch [elastic/go-elasticsearch (⭐6.1k)](https://github.com/elastic/go-elasticsearch) ☆`6,067`
*   Golang driver for ClickHouse [ClickHouse/clickhouse-go (⭐3.4k)](https://github.com/ClickHouse/clickhouse-go) ☆`3,364`
*   Fast trigram-based code search [sourcegraph/zoekt (⭐2.1k)](https://github.com/sourcegraph/zoekt) ☆`2,131`
*   Elasticsearch query builder for golang [sdqri/effdsl (⭐35)](https://github.com/sdqri/effdsl) ☆`35`

## DevOps & Build

<a id="devops--build--backup"></a>
**Backup**

*   Open Source Continuous File Synchronization [syncthing/syncthing (⭐91k)](https://github.com/syncthing/syncthing) ☆`91,626`
*   Syncs files with cloud storage [rclone/rclone (⭐62k)](https://github.com/rclone/rclone) ☆`61,695`
*   Fast, secure backup program [restic/restic (⭐38k)](https://github.com/restic/restic) ☆`37,875`
*   Cloud backup tool [gilbertchen/duplicacy (⭐5.7k)](https://github.com/gilbertchen/duplicacy) ☆`5,711`

<a id="devops--build--build-automation"></a>
**Build Automation**

*   Live reload for Go apps [air-verse/air (⭐24k)](https://github.com/air-verse/air) ☆`24,175`
*   Fast cross-platform build tool inspired by Make [go-task/task (⭐16k)](https://github.com/go-task/task) ☆`16,453`
*   Markdown defined task runner. [joerdav/xc (⭐1.4k)](https://github.com/joerdav/xc) ☆`1,418`
*   Task automation Go library [goyek/goyek (⭐701)](https://github.com/goyek/goyek) ☆`703`
*   Local-first CLI for defining and running your project's workflows. [flowexec/flow (⭐139)](https://github.com/flowexec/flow) ☆`139`

<a id="devops--build--cicd"></a>
**CI/CD**

*   Run your GitHub Actions locally [nektos/act (⭐73k)](https://github.com/nektos/act) ☆`72,915`
*   End-to-end developer platform [harness/harness (⭐39k)](https://github.com/harness/harness) ☆`39,072`
*   Simple, powerful CI/CD engine [woodpecker-ci/woodpecker (⭐8.3k)](https://github.com/woodpecker-ci/woodpecker) ☆`8,364`
*   Enterprise CI/CD platform [ovh/cds (⭐4.8k)](https://github.com/ovh/cds) ☆`4,851`
*   Fast website link checker [raviqqe/muffet (⭐2.6k)](https://github.com/raviqqe/muffet) ☆`2,618`
*   The One CD for All {applications, platforms, operations} [pipe-cd/pipecd (⭐1.4k)](https://github.com/pipe-cd/pipecd) ☆`1,381`
*   Jenkins CLI allows you to manage your Jenkins in an easy way [jenkins-zh/jenkins-cli (⭐431)](https://github.com/jenkins-zh/jenkins-cli) ☆`430`
*   Report test coverage threshold issues [vladopajic/go-test-coverage (⭐244)](https://github.com/vladopajic/go-test-coverage) ☆`244`
*   Copy files via SSH for Drone [appleboy/drone-scp (⭐175)](https://github.com/appleboy/drone-scp) ☆`175`
*   A tool for testing, building, signing, and publishing binaries. [nikogura/gomason (⭐70)](https://github.com/nikogura/gomason) ☆`70`
*   Drone plugin for trigger Jenkins jobs. [appleboy/drone-jenkins (⭐43)](https://github.com/appleboy/drone-jenkins) ☆`43`

<a id="devops--build--containers"></a>
**Containers**

*   Container ecosystem components [moby/moby (⭐72k)](https://github.com/moby/moby) ☆`72,381`
*   The Cloud Native Application Proxy [traefik/traefik (⭐66k)](https://github.com/traefik/traefik) ☆`66,086`
*   The lazier way to manage everything docker [jesseduffield/lazydocker (⭐54k)](https://github.com/jesseduffield/lazydocker) ☆`53,623`
*   Container runtimes on macOS (and Linux) with minimal setup [abiosoft/colima (⭐32k)](https://github.com/abiosoft/colima) ☆`32,011`
*   Container registry with access control and scanning [goharbor/harbor (⭐30k)](https://github.com/goharbor/harbor) ☆`30,154`
*   Linux virtual machines, with a focus on running containers [lima-vm/lima (⭐23k)](https://github.com/lima-vm/lima) ☆`22,621`
*   An open and reliable container runtime [containerd/containerd (⭐22k)](https://github.com/containerd/containerd) ☆`21,582`
*   Reports resource use of running containers [google/cadvisor (⭐20k)](https://github.com/google/cadvisor) ☆`19,582`
*   Runs containers from an OCI bundle [opencontainers/runc (⭐14k)](https://github.com/opencontainers/runc) ☆`13,616`
*   Stores and serves OCI container images [distribution/distribution (⭐11k)](https://github.com/distribution/distribution) ☆`10,722`
*   Build and deploy Go applications [ko-build/ko (⭐8.6k)](https://github.com/ko-build/ko) ☆`8,603`
*   Automate Docker container image updates [nicholas-fedor/watchtower (⭐4.9k)](https://github.com/nicholas-fedor/watchtower) ☆`4,968`
*   Reverse-engineering tool for docker environments [s0rg/decompose (⭐144)](https://github.com/s0rg/decompose) ☆`144`
*   Docker for Go with MinGW toolchain [x1unix/docker-go-mingw (⭐56)](https://github.com/x1unix/docker-go-mingw) ☆`56`

<a id="devops--build--devops-utilities"></a>
**DevOps Utilities**

*   Dashboards for metrics, logs, and traces [grafana/grafana (⭐78k)](https://github.com/grafana/grafana) ☆`78,589`
*   Self-hosted Git service [go-gitea/gitea (⭐60k)](https://github.com/go-gitea/gitea) ☆`59,587`
*   Finds vulnerabilities and secrets in images and repos [aquasecurity/trivy (⭐40k)](https://github.com/aquasecurity/trivy) ☆`40,140`
*   Like Prometheus, but for logs. [grafana/loki (⭐29k)](https://github.com/grafana/loki) ☆`29,638`
*   Collects metrics, logs, and events [influxdata/telegraf (⭐18k)](https://github.com/influxdata/telegraf) ☆`17,951`
*   Developer-oriented status page with alerting [TwiN/gatus (⭐13k)](https://github.com/TwiN/gatus) ☆`13,099`
*   OpenTelemetry Collector [open-telemetry/opentelemetry-collector (⭐7.8k)](https://github.com/open-telemetry/opentelemetry-collector) ☆`7,861`
*   Open device management [fleetdm/fleet (⭐7.3k)](https://github.com/fleetdm/fleet) ☆`7,343`
*   Making it easy to write shell-like scripts in Go [bitfield/script (⭐7k)](https://github.com/bitfield/script) ☆`7,050`
*   Stores distributed traces [grafana/tempo (⭐5.6k)](https://github.com/grafana/tempo) ☆`5,618`
*   Fullstack Workspace for Humans & Machines [taubyte/tau (⭐5.2k)](https://github.com/taubyte/tau) ☆`5,183`
*   Service health monitoring tool [megaease/easeprobe (⭐2.3k)](https://github.com/megaease/easeprobe) ☆`2,298`
*   Clone entire GitHub orgs [gabrie30/ghorg (⭐2.2k)](https://github.com/gabrie30/ghorg) ☆`2,176`
*   Modern Job Scheduler [ajvb/kala (⭐2.2k)](https://github.com/ajvb/kala) ☆`2,157`
*   Local CLI Copilot, powered by Ollama. [yusufcanb/tlm (⭐1.5k)](https://github.com/yusufcanb/tlm) ☆`1,488`
*   Automation engine with YAML config [ovh/utask (⭐1.4k)](https://github.com/ovh/utask) ☆`1,415`
*   A simple and powerful SSH keys manager [TimothyYe/skm (⭐1.1k)](https://github.com/TimothyYe/skm) ☆`1,091`
*   Command Line Interface for Scaleway [scaleway/scaleway-cli (⭐1k)](https://github.com/scaleway/scaleway-cli) ☆`1,035`
*   A simple and flexible health check library for Go. [alexliesenfeld/health (⭐835)](https://github.com/alexliesenfeld/health) ☆`834`
*   Dev to cloud web apps made easy [kool-dev/kool (⭐725)](https://github.com/kool-dev/kool) ☆`725`
*   Go version manager without root [kevincobain2000/gobrew (⭐431)](https://github.com/kevincobain2000/gobrew) ☆`431`
*   Simple SSH protocol implementation [appleboy/easyssh-proxy (⭐348)](https://github.com/appleboy/easyssh-proxy) ☆`348`
*   A CLI tool for Kafka [xitonix/trubka (⭐337)](https://github.com/xitonix/trubka) ☆`337`
*   A simple, remotely configurable monitoring service. [thevxn/dish (⭐280)](https://github.com/thevxn/dish) ☆`279`
*   Lightweight API gateway and proxy [jkaninda/goma-gateway (⭐187)](https://github.com/jkaninda/goma-gateway) ☆`187`
*   Profile Terraform runs [datarootsio/tf-profile (⭐163)](https://github.com/datarootsio/tf-profile) ☆`162`
*   Readiness probes for Kubernetes application [kazhuravlev/healthcheck (⭐27)](https://github.com/kazhuravlev/healthcheck) ☆`26`

<a id="devops--build--infrastructure"></a>
**Infrastructure**

*   Pulumi - Infrastructure as Code in any programming language [pulumi/pulumi (⭐26k)](https://github.com/pulumi/pulumi) ☆`25,991`
*   Access gateway for servers, Kubernetes, and databases [gravitational/teleport (⭐21k)](https://github.com/gravitational/teleport) ☆`21,184`
*   Build machine images from config [hashicorp/packer (⭐16k)](https://github.com/hashicorp/packer) ☆`15,849`
*   Pomerium is an identity and context-aware access proxy. [pomerium/pomerium (⭐5.1k)](https://github.com/pomerium/pomerium) ☆`5,140`
*   Parallel S3 and local filesystem execution tool. [peak/s5cmd (⭐4.3k)](https://github.com/peak/s5cmd) ☆`4,252`
*   Aptly - Debian repository management tool [aptly-dev/aptly (⭐2.9k)](https://github.com/aptly-dev/aptly) ☆`2,894`
*   Declarative platform orchestrator [KusionStack/kusion (⭐1.3k)](https://github.com/KusionStack/kusion) ☆`1,322`
*   S3 reverse proxy with auth [oxyno-zeta/s3-proxy (⭐498)](https://github.com/oxyno-zeta/s3-proxy) ☆`500`

<a id="devops--build--kubernetes"></a>
**Kubernetes**

*   Production-Grade Container Scheduling and Management [kubernetes/kubernetes (⭐129k)](https://github.com/kubernetes/kubernetes) ☆`128,952`
*   Connect, secure, control, and observe services. [istio/istio (⭐39k)](https://github.com/istio/istio) ☆`38,577`
*   Kubernetes CLI To Manage Your Clusters In Style! [derailed/k9s (⭐35k)](https://github.com/derailed/k9s) ☆`35,294`
*   Lightweight Kubernetes [k3s-io/k3s (⭐35k)](https://github.com/k3s-io/k3s) ☆`34,750`
*   Run Kubernetes locally [kubernetes/minikube (⭐32k)](https://github.com/kubernetes/minikube) ☆`32,300`
*   The Kubernetes Package Manager [helm/helm (⭐31k)](https://github.com/helm/helm) ☆`30,825`
*   EBPF-based Networking, Security, and Observability [cilium/cilium (⭐26k)](https://github.com/cilium/cilium) ☆`25,991`
*   Declarative Continuous Deployment for Kubernetes [argoproj/argo-cd (⭐25k)](https://github.com/argoproj/argo-cd) ☆`24,793`
*   Installs and upgrades Kubernetes clusters [kubernetes/kops (⭐17k)](https://github.com/kubernetes/kops) ☆`16,727`
*   Easy and Repeatable Kubernetes Development [GoogleContainerTools/skaffold (⭐16k)](https://github.com/GoogleContainerTools/skaffold) ☆`15,928`
*   Kubernetes IN Docker - local clusters for testing Kubernetes [kubernetes-sigs/kind (⭐16k)](https://github.com/kubernetes-sigs/kind) ☆`15,685`
*   Customization of kubernetes YAML configurations [kubernetes-sigs/kustomize (⭐12k)](https://github.com/kubernetes-sigs/kustomize) ☆`12,232`
*   API traffic analyzer for Kubernetes [kubeshark/kubeshark (⭐12k)](https://github.com/kubeshark/kubeshark) ☆`12,171`
*   Service mesh for Kubernetes [linkerd/linkerd2 (⭐12k)](https://github.com/linkerd/linkerd2) ☆`11,561`
*   Network fabric for containers [flannel-io/flannel (⭐9.6k)](https://github.com/flannel-io/flannel) ☆`9,579`
*   EBPF Kubernetes monitoring tool [getanteon/anteon (⭐8.5k)](https://github.com/getanteon/anteon) ☆`8,510`
*   The Modern Application Platform. [kubevela/kubevela (⭐7.9k)](https://github.com/kubevela/kubevela) ☆`7,936`
*   Container metrics for Kubernetes autoscaling [kubernetes-sigs/metrics-server (⭐6.8k)](https://github.com/kubernetes-sigs/metrics-server) ☆`6,808`
*   Little helper to run CNCF's k3s in Docker [k3d-io/k3d (⭐6.6k)](https://github.com/k3d-io/k3d) ☆`6,639`
*   Go microservice template for Kubernetes [stefanprodan/podinfo (⭐6.1k)](https://github.com/stefanprodan/podinfo) ☆`6,057`
*   ⎈ Multi pod and container log tailing for Kubernetes [stern/stern (⭐4.9k)](https://github.com/stern/stern) ☆`4,940`
*   Kubernetes operator for databases [apecloud/kubeblocks (⭐3.2k)](https://github.com/apecloud/kubeblocks) ☆`3,178`
*   Connect to Kubernetes cluster network [kubenetworks/kubevpn (⭐1.4k)](https://github.com/kubenetworks/kubevpn) ☆`1,370`
*   Watches Kubernetes and reports what broke, why, and what to do [abahmed/kwatch (⭐1k)](https://github.com/abahmed/kwatch) ☆`1,027`

<a id="devops--build--load-testing"></a>
**Load Testing**

*   A modern load testing tool, using Go and JavaScript [grafana/k6 (⭐32k)](https://github.com/grafana/k6) ☆`32,525`
*   HTTP load testing tool and library. It's over 9000! [tsenart/vegeta (⭐25k)](https://github.com/tsenart/vegeta) ☆`25,265`
*   Fast cross-platform HTTP benchmarking tool written in Go [codesenberg/bombardier (⭐6.9k)](https://github.com/codesenberg/bombardier) ☆`6,859`
*   Modern cross-platform HTTP load-testing tool written in Go [rogerwelin/cassowary (⭐811)](https://github.com/rogerwelin/cassowary) ☆`812`

## Email

*   An email and SMTP testing tool with API for developers [axllent/mailpit (⭐11k)](https://github.com/axllent/mailpit) ☆`11,168`
*   Composable all-in-one mail server. [foxcpp/maddy (⭐6.1k)](https://github.com/foxcpp/maddy) ☆`6,148`
*   Modern secure mail server [mjl-/mox (⭐6k)](https://github.com/mjl-/mox) ☆`5,997`
*   Clean HTML email generator [matcornic/hermes (⭐3k)](https://github.com/matcornic/hermes) ☆`3,049`
*   Email verification without sending emails [AfterShip/email-verifier (⭐1.7k)](https://github.com/AfterShip/email-verifier) ☆`1,670`
*   Easy to use, yet comprehensive library for sending mails with Go [wneessen/go-mail (⭐1.5k)](https://github.com/wneessen/go-mail) ☆`1,519`
*   The Official Twilio SendGrid Golang API Library [sendgrid/sendgrid-go (⭐1.1k)](https://github.com/sendgrid/sendgrid-go) ☆`1,064`
*   Go library for the Mailgun API. [mailgun/mailgun-go (⭐743)](https://github.com/mailgun/mailgun-go) ☆`743`
*   Simple mail sending with TLS/SSL [xhit/go-simple-mail (⭐699)](https://github.com/xhit/go-simple-mail) ☆`699`
*   Internet Message Format library [emersion/go-message (⭐460)](https://github.com/emersion/go-message) ☆`461`
*   Inline CSS for HTML mail [vanng822/go-premailer (⭐209)](https://github.com/vanng822/go-premailer) ☆`210`
*   DKIM package for golang [toorop/go-dkim (⭐99)](https://github.com/toorop/go-dkim) ☆`99`
*   Normalize email addresses [dimuska139/go-email-normalizer (⭐79)](https://github.com/dimuska139/go-email-normalizer) ☆`79`
*   A library that makes it easier to send email via SMTP. [valord577/mailx (⭐23)](https://github.com/valord577/mailx) ☆`23`

## Finance & Blockchain

<a id="finance--blockchain--blockchain"></a>
**Blockchain**

*   Go implementation of the Ethereum protocol [ethereum/go-ethereum (⭐51k)](https://github.com/ethereum/go-ethereum) ☆`51,506`
*   Permissioned distributed ledger [hyperledger/fabric (⭐17k)](https://github.com/hyperledger/fabric) ☆`16,797`
*   IPFS daemon with CLI, HTTP gateway, and RPC [ipfs/kubo (⭐17k)](https://github.com/ipfs/kubo) ☆`17,203`
*   Lightning Network Daemon [lightningnetwork/lnd (⭐8.2k)](https://github.com/lightningnetwork/lnd) ☆`8,231`
*   Framework for customizable interoperable blockchains [cosmos/cosmos-sdk (⭐7.1k)](https://github.com/cosmos/cosmos-sdk) ☆`7,094`
*   Go SDK library and RPC client for the Solana Blockchain [solana-foundation/solana-go (⭐1.6k)](https://github.com/solana-foundation/solana-go) ☆`1,586`
*   Interpreted Go virtual machine [gnolang/gno (⭐1.1k)](https://github.com/gnolang/gno) ☆`1,096`
*   Byzantine fault-tolerant consensus [cometbft/cometbft (⭐940)](https://github.com/cometbft/cometbft) ☆`945`
*   Go Implementation of the Polkadot Host [ChainSafe/gossamer (⭐454)](https://github.com/ChainSafe/gossamer) ☆`455`

<a id="finance--blockchain--financial"></a>
**Financial**

*   Arbitrary-precision fixed-point decimal numbers in Go [shopspring/decimal (⭐7.5k)](https://github.com/shopspring/decimal) ☆`7,540`
*   Terminal stock and crypto tracker [achannarasappa/ticker (⭐6.3k)](https://github.com/achannarasappa/ticker) ☆`6,281`
*   Go implementation of Fowler's Money pattern [Rhymond/go-money (⭐1.9k)](https://github.com/Rhymond/go-money) ☆`1,917`
*   The modern cryptocurrency trading bot framework written in Go. [c9s/bbgo (⭐1.7k)](https://github.com/c9s/bbgo) ☆`1,684`
*   The programmable open source core ledger for fintech [formancehq/ledger (⭐1.5k)](https://github.com/formancehq/ledger) ☆`1,509`
*   Currency handling for Go. [bojanz/currency (⭐643)](https://github.com/bojanz/currency) ☆`644`
*   ACH file reader, writer, validator [moov-io/ach (⭐573)](https://github.com/moov-io/ach) ☆`575`
*   Go Business Language [invopop/gobl (⭐322)](https://github.com/invopop/gobl) ☆`324`
*   Correctly rounded decimals for Go [govalues/decimal (⭐251)](https://github.com/govalues/decimal) ☆`251`
*   High-precision decimal library [quagmt/udecimal (⭐202)](https://github.com/quagmt/udecimal) ☆`203`
*   QR code generator (ASCII & PNG) for SEPA payments [jovandeginste/payme (⭐92)](https://github.com/jovandeginste/payme) ☆`92`
*   128-bit fixed-point decimal with SQL NUMERIC semantics [jokruger/dec128 (⭐55)](https://github.com/jokruger/dec128) ☆`55`
*   Fixed-Point Decimal Money [nikolaydubina/fpmoney (⭐36)](https://github.com/nikolaydubina/fpmoney) ☆`36`
*   Fixed-Point Decimals [nikolaydubina/fpdecimal (⭐34)](https://github.com/nikolaydubina/fpdecimal) ☆`34`
*   Correctly rounded monetary amounts and exchange rates for Go [govalues/money (⭐57)](https://github.com/govalues/money) ☆`57`

<a id="finance--blockchain--payment-apis"></a>
**Payment APIs**

*   Stripe API library for Go [stripe/stripe-go (⭐2.7k)](https://github.com/stripe/stripe-go) ☆`2,658`
*   Golang client for PayPal REST API [plutov/paypal (⭐778)](https://github.com/plutov/paypal) ☆`778`
*   Client for YNAB API [brunovenceslau/ynab.go (⭐79)](https://github.com/brunovenceslau/ynab.go) ☆`79`

## GUI & Desktop

<a id="gui--desktop--gui"></a>
**GUI**

*   Cross platform GUI toolkit in Go inspired by Material Design [fyne-io/fyne (⭐29k)](https://github.com/fyne-io/fyne) ☆`28,910`
*   Tiny webview library for Go [webview/webview (⭐14k)](https://github.com/webview/webview) ☆`14,362`
*   Cross-platform RPA and GUI automation [go-vgo/robotgo (⭐11k)](https://github.com/go-vgo/robotgo) ☆`10,917`
*   Build progressive web apps with Go and WASM [maxence-charriere/go-app (⭐9k)](https://github.com/maxence-charriere/go-app) ☆`8,993`
*   Native Mac APIs for Go. Previously known as MacDriver [progrium/darwinkit (⭐5.4k)](https://github.com/progrium/darwinkit) ☆`5,445`
*   Powerful GUI framework for Go [cogentcore/core (⭐2.4k)](https://github.com/cogentcore/core) ☆`2,357`
*   Go bindings for GTK3 [gotk3/gotk3 (⭐2.2k)](https://github.com/gotk3/gotk3) ☆`2,211`
*   React-like desktop GUI toolkit for Go [roblillack/spot (⭐1.2k)](https://github.com/roblillack/spot) ☆`1,247`
*   Zenity dialogs for Golang, Windows, macOS [ncruces/zenity (⭐934)](https://github.com/ncruces/zenity) ☆`938`
*   CEF-based GUI framework [energye/energy (⭐622)](https://github.com/energye/energy) ☆`624`
*   Auto generated Go wrapper for Dear ImGui via cimgui [AllenDang/cimgui-go (⭐544)](https://github.com/AllenDang/cimgui-go) ☆`544`
*   Unified GUI toolkit for Go [richardwilkes/unison (⭐354)](https://github.com/richardwilkes/unison) ☆`355`

<a id="gui--desktop--windows"></a>
**Windows**

*   Direct3D9 wrapper for Go. [gonutz/d3d9 (⭐165)](https://github.com/gonutz/d3d9) ☆`165`

## Game Development

<a id="game-development--game-engines"></a>
**Game Engines**

*   A dead simple 2D game engine for Go [hajimehoshi/ebiten (⭐14k)](https://github.com/hajimehoshi/ebiten) ☆`13,703`
*   Game server with clustering support [topfreegames/pitaya (⭐2.9k)](https://github.com/topfreegames/pitaya) ☆`2,861`
*   Distributed game server engine [xiaonanln/goworld (⭐2.7k)](https://github.com/xiaonanln/goworld) ☆`2,721`
*   Go bindings for raylib [gen2brain/raylib-go (⭐2.6k)](https://github.com/gen2brain/raylib-go) ☆`2,586`
*   A pure Go game engine [oakmound/oak (⭐1.7k)](https://github.com/oakmound/oak) ☆`1,669`
*   A hand-crafted 2D game library in Go. [gopxl/pixel (⭐393)](https://github.com/gopxl/pixel) ☆`392`
*   A performance oriented 2D/3D math package for Go [ungerik/go3d (⭐345)](https://github.com/ungerik/go3d) ☆`345`
*   Ark -- Archetype-based Entity Component System (ECS) for Go. [mlange-42/ark (⭐313)](https://github.com/mlange-42/ark) ☆`311`
*   2D grid engine for games [kelindar/tile (⭐227)](https://github.com/kelindar/tile) ☆`227`
*   Entity Component System for games [andygeiss/ecs (⭐177)](https://github.com/andygeiss/ecs) ☆`177`
*   2D game prototyping framework [gonutz/prototype (⭐109)](https://github.com/gonutz/prototype) ☆`109`
*   RinkWorks fantasy name generator for golang [s0rg/fantasyname (⭐44)](https://github.com/s0rg/fantasyname) ☆`44`
*   Generic 2D grid [s0rg/grid (⭐27)](https://github.com/s0rg/grid) ☆`27`

<a id="game-development--opengl"></a>
**OpenGL**

*   Go bindings for GLFW 3 [go-gl/glfw (⭐1.7k)](https://github.com/go-gl/glfw) ☆`1,695`
*   Go bindings for OpenGL (generated via glow) [go-gl/gl (⭐1.2k)](https://github.com/go-gl/gl) ☆`1,210`

## Geospatial

*   Real-time Geospatial and Geofencing [tidwall/tile38 (⭐9.8k)](https://github.com/tidwall/tile38) ☆`9,769`
*   S2 geometry library in Go [golang/geo (⭐1.9k)](https://github.com/golang/geo) ☆`1,859`
*   MBTiles server in Go [consbio/mbtileserver (⭐796)](https://github.com/consbio/mbtileserver) ☆`796`
*   H3 hexagonal geospatial indexing [uber/h3-go (⭐461)](https://github.com/uber/h3-go) ☆`463`
*   OpenStreetMap data library [paulmach/osm (⭐471)](https://github.com/paulmach/osm) ☆`470`
*   GDAL wrapper for Go [airbusgeo/godal (⭐185)](https://github.com/airbusgeo/godal) ☆`184`
*   OpenGIS Simple Feature implementation [peterstace/simplefeatures (⭐176)](https://github.com/peterstace/simplefeatures) ☆`179`

## Go Tooling

<a id="go-tooling--compilers"></a>
**Compilers**

*   A compiler from Go to JavaScript for running Go code in a browser [gopherjs/gopherjs (⭐13k)](https://github.com/gopherjs/gopherjs) ☆`13,208`
*   Compile shell scripts to static binaries. [yassinebenaid/bunster (⭐2.7k)](https://github.com/yassinebenaid/bunster) ☆`2,680`
*   Import Go libraries in Haxe [go2hx/go2hx (⭐156)](https://github.com/go2hx/go2hx) ☆`156`

<a id="go-tooling--editor-plugins"></a>
**Editor Plugins**

*   Go development plugin for Vim [fatih/vim-go (⭐16k)](https://github.com/fatih/vim-go) ☆`16,221`
*   LiteIDE is a simple, open source, cross-platform Go IDE. [visualfc/liteide (⭐7.8k)](https://github.com/visualfc/liteide) ☆`7,776`
*   An autocompletion daemon for the Go programming language [nsf/gocode (⭐5k)](https://github.com/nsf/gocode) ☆`4,982`
*   Go extension for Visual Studio Code [golang/vscode-go (⭐4.3k)](https://github.com/golang/vscode-go) ☆`4,282`
*   Emacs mode for the Go programming language [dominikh/go-mode.el (⭐1.5k)](https://github.com/dominikh/go-mode.el) ☆`1,459`
*   Imports sorting and code formatting tool [incu6us/goimports-reviser (⭐720)](https://github.com/incu6us/goimports-reviser) ☆`720`

<a id="go-tooling--generate-tools"></a>
**Generate Tools**

*   XSD parser and code generator [xuri/xgen (⭐426)](https://github.com/xuri/xgen) ☆`426`
*   Codegen for functional options in go projects [kazhuravlev/options-gen (⭐112)](https://github.com/kazhuravlev/options-gen) ☆`110`
*   Go tool to generate documentation for environment variables [g4s8/envdoc (⭐101)](https://github.com/g4s8/envdoc) ☆`101`

<a id="go-tooling--go-tools"></a>
**Go Tools**

*   Delve is a debugger for the Go programming language. [go-delve/delve (⭐25k)](https://github.com/go-delve/delve) ☆`24,989`
*   Swagger 2.0 implementation for go [go-swagger/go-swagger (⭐10k)](https://github.com/go-swagger/go-swagger) ☆`10,009`
*   Visualize call graph of a Go program using Graphviz [ondrajz/go-callvis (⭐6.5k)](https://github.com/ondrajz/go-callvis) ☆`6,526`
*   Analyze compiled Go binary size [Zxilly/go-size-analyzer (⭐2.2k)](https://github.com/Zxilly/go-size-analyzer) ☆`2,199`
*   PEG parser generator for Go [pointlander/peg (⭐1.1k)](https://github.com/pointlander/peg) ☆`1,123`
*   Protect against malicious open source packages [safedep/vet (⭐1.1k)](https://github.com/safedep/vet) ☆`1,125`
*   Go notebook kernel for Jupyter [janpfeifer/gonb (⭐1.1k)](https://github.com/janpfeifer/gonb) ☆`1,055`
*   Task runner for local and remote hosts [alajmo/sake (⭐754)](https://github.com/alajmo/sake) ☆`754`
*   Parser and scanner generator [goccmack/gocc (⭐665)](https://github.com/goccmack/gocc) ☆`665`
*   Performance monitoring library [iyashjayesh/monigo (⭐413)](https://github.com/iyashjayesh/monigo) ☆`413`
*   Universal goroutine monitor using pprof and termui [becheran/roumon (⭐237)](https://github.com/becheran/roumon) ☆`237`
*   A tool for formatting Go test results as readable documentation [bitfield/gotestdox (⭐205)](https://github.com/bitfield/gotestdox) ☆`205`
*   Online Go Debugger & Visualizer [ahmedakef/gotutor (⭐90)](https://github.com/ahmedakef/gotutor) ☆`90`
*   A tool that helps you obey semantic versioning rules in your Go module [bobg/modver (⭐23)](https://github.com/bobg/modver) ☆`23`
*   Find overspecified function parameters in Go code [bobg/decouple (⭐37)](https://github.com/bobg/decouple) ☆`38`

## Hardware & IoT

<a id="hardware--iot--hardware"></a>
**Hardware**

*   Psutil for golang [shirou/gopsutil (⭐12k)](https://github.com/shirou/gopsutil) ☆`11,947`
*   Arduino command line tool [arduino/arduino-cli (⭐5.1k)](https://github.com/arduino/arduino-cli) ☆`5,114`
*   Go HardWare discovery/inspection library [jaypipes/ghw (⭐1.9k)](https://github.com/jaypipes/ghw) ☆`1,878`
*   Linux system information library [zcalusic/sysinfo (⭐581)](https://github.com/zcalusic/sysinfo) ☆`582`

<a id="hardware--iot--iot"></a>
**IoT**

*   Robotics and IoT framework [hybridgroup/gobot (⭐9.5k)](https://github.com/hybridgroup/gobot) ☆`9,506`
*   Lightweight data stream processing engine for IoT edge [lf-edge/ekuiper (⭐1.8k)](https://github.com/lf-edge/ekuiper) ☆`1,758`
*   Lightweight rule engine framework [rulego/rulego (⭐1.6k)](https://github.com/rulego/rulego) ☆`1,648`
*   Kubernetes-native IoT gateway [Edgenesis/shifu (⭐1.4k)](https://github.com/Edgenesis/shifu) ☆`1,436`
*   Software package for automation [e154/smart-home (⭐101)](https://github.com/e154/smart-home) ☆`101`
*   Golang client library to Viessmann Vitotrol web service [maxatome/go-vitotrol (⭐24)](https://github.com/maxatome/go-vitotrol) ☆`24`

## Networking

<a id="networking--consensus"></a>
**Consensus**

*   Golang implementation of the Raft consensus protocol [hashicorp/raft (⭐9.2k)](https://github.com/hashicorp/raft) ☆`9,186`
*   Raft library for maintaining a replicated state machine [etcd-io/raft (⭐1.2k)](https://github.com/etcd-io/raft) ☆`1,166`
*   2PC and 3PC protocols for Go [vadiminshakov/committer (⭐45)](https://github.com/vadiminshakov/committer) ☆`45`

<a id="networking--dns"></a>
**DNS**

*   CoreDNS is a DNS server that chains plugins [coredns/coredns (⭐14k)](https://github.com/coredns/coredns) ☆`14,503`
*   DNS library in Go [miekg/dns (⭐8.8k)](https://github.com/miekg/dns) ☆`8,839`
*   DNS ad-blocker for local networks [0xERR0R/blocky (⭐7.3k)](https://github.com/0xERR0R/blocky) ☆`7,316`
*   Command-line DNS Client for Humans. Written in Golang [mr-karan/doggo (⭐4.6k)](https://github.com/mr-karan/doggo) ☆`4,582`
*   Simple mDNS client/server library in Golang [hashicorp/mdns (⭐1.4k)](https://github.com/hashicorp/mdns) ☆`1,409`
*   High-performance recursive DNS [semihalev/sdns (⭐1.1k)](https://github.com/semihalev/sdns) ☆`1,093`
*   Passive DNS Capture and Monitoring Toolkit [FenkoHQ/dnsmonster (⭐363)](https://github.com/FenkoHQ/dnsmonster) ☆`365`
*   PowerDNS API client for Go (community project) [joeig/go-powerdns (⭐106)](https://github.com/joeig/go-powerdns) ☆`107`

<a id="networking--distributed-utilities"></a>
**Distributed Utilities**

*   Ultra-performant API gateway [luraproject/lura (⭐6.8k)](https://github.com/luraproject/lura) ☆`6,810`
*   Distributed map/reduce in Go [chrislusf/gleam (⭐3.6k)](https://github.com/chrislusf/gleam) ☆`3,571`
*   Simplified distributed locking implementation using Redis [bsm/redislock (⭐1.8k)](https://github.com/bsm/redislock) ☆`1,776`
*   A cloud native Kubernetes Global Balancer [k8gb-io/k8gb (⭐1.4k)](https://github.com/k8gb-io/k8gb) ☆`1,361`
*   Temporal Go SDK [temporalio/sdk-go (⭐1k)](https://github.com/temporalio/sdk-go) ☆`1,010`
*   Health checks library for Go [AppsFlyer/go-sundheit (⭐561)](https://github.com/AppsFlyer/go-sundheit) ☆`561`
*   Functions as Monolith or Microservices [tarmac-project/tarmac (⭐345)](https://github.com/tarmac-project/tarmac) ☆`346`
*   Distributed batch data processing framework [capillariesio/capillaries (⭐74)](https://github.com/capillariesio/capillaries) ☆`74`
*   An PDU implementation in Go [pdupub/go-pdu (⭐50)](https://github.com/pdupub/go-pdu) ☆`50`
*   Consistent hashing implementation [mbrostami/consistenthash (⭐35)](https://github.com/mbrostami/consistenthash) ☆`35`

<a id="networking--http--proxy"></a>
**HTTP & Proxy**

*   Fast HTTP package for Go [valyala/fasthttp (⭐24k)](https://github.com/valyala/fasthttp) ☆`23,531`
*   An HTTP proxy library for Go [elazarl/goproxy (⭐6.8k)](https://github.com/elazarl/goproxy) ☆`6,784`
*   HTTP proxy handler and dialer [wzshiming/httpproxy (⭐33)](https://github.com/wzshiming/httpproxy) ☆`33`

<a id="networking--http-clients"></a>
**HTTP Clients**

*   Simple HTTP, REST, and SSE client library for Go [go-resty/resty (⭐12k)](https://github.com/go-resty/resty) ☆`11,833`
*   Simple Go HTTP client with Black Magic [imroc/req (⭐4.9k)](https://github.com/imroc/req) ☆`4,884`
*   An enhanced HTTP client for Go [gojek/heimdall (⭐2.8k)](https://github.com/gojek/heimdall) ☆`2,776`
*   Retryable HTTP client in Go [hashicorp/go-retryablehttp (⭐2.4k)](https://github.com/hashicorp/go-retryablehttp) ☆`2,366`
*   HTTP client with TLS fingerprint spoofing [bogdanfinn/tls-client (⭐2k)](https://github.com/bogdanfinn/tls-client) ☆`1,976`
*   A Go HTTP client library for creating and sending API requests [dghubble/sling (⭐1.7k)](https://github.com/dghubble/sling) ☆`1,720`
*   HTTP requests for Gophers [gophertools/requests (⭐1.7k)](https://github.com/gophertools/requests) ☆`1,671`
*   HTTP client to spoof TLS/JA3 fingerprint [Noooste/azuretls-client (⭐475)](https://github.com/Noooste/azuretls-client) ☆`475`
*   Fluent HTTP client for Go [opus-domini/fast-shot (⭐127)](https://github.com/opus-domini/fast-shot) ☆`128`
*   OpenTelemetry metrics for HTTP clients [NdoleStudio/go-otelroundtripper (⭐88)](https://github.com/NdoleStudio/go-otelroundtripper) ☆`87`
*   Powerful HTTP client for Go [go-zoox/fetch (⭐90)](https://github.com/go-zoox/fetch) ☆`92`
*   Axios-inspired HTTP client [rezmoss/axios4go (⭐39)](https://github.com/rezmoss/axios4go) ☆`39`
*   Current real-world user-agent faker for HTTP clients [lib4u/fake-useragent (⭐19)](https://github.com/lib4u/fake-useragent) ☆`19`

<a id="networking--servers"></a>
**Servers**

*   Multi-platform web server with HTTPS [caddyserver/caddy (⭐80k)](https://github.com/caddyserver/caddy) ☆`80,194`
*   Distributed key-value store [etcd-io/etcd (⭐53k)](https://github.com/etcd-io/etcd) ☆`52,710`
*   Full-featured SFTP/FTP/HTTP server [drakkan/sftpgo (⭐13k)](https://github.com/drakkan/sftpgo) ☆`12,925`
*   Lightweight webhook server [adnanh/webhook (⭐12k)](https://github.com/adnanh/webhook) ☆`12,263`
*   High-performance PHP application server [roadrunner-server/roadrunner (⭐8.5k)](https://github.com/roadrunner-server/roadrunner) ☆`8,524`
*   A Cloud Native traffic orchestration system. (CNCF Project) [easegress-io/easegress (⭐5.9k)](https://github.com/easegress-io/easegress) ☆`5,867`
*   Make SSH apps, just like that! [charmbracelet/wish (⭐5.6k)](https://github.com/charmbracelet/wish) ☆`5,626`
*   Enterprise-ready, Git native feature management solution [flipt-io/flipt (⭐5k)](https://github.com/flipt-io/flipt) ☆`4,962`
*   Open platform to collect and prioritize feedback [getfider/fider (⭐4.7k)](https://github.com/getfider/fider) ☆`4,676`
*   Web server with Lua and Markdown [xyproto/algernon (⭐3k)](https://github.com/xyproto/algernon) ☆`3,031`
*   Feature flagging and A/B testing [openflagr/flagr (⭐2.6k)](https://github.com/openflagr/flagr) ☆`2,619`
*   Open source feature flag solution [thomaspoignant/go-feature-flag (⭐2.2k)](https://github.com/thomaspoignant/go-feature-flag) ☆`2,163`
*   Executing shell commands via HTTP server [msoap/shell2http (⭐1.5k)](https://github.com/msoap/shell2http) ☆`1,519`
*   Open source Cloud Run alternative [openrundev/openrun (⭐1k)](https://github.com/openrundev/openrun) ☆`1,013`
*   The Next-Generation Webhooks Gateway. [webhookx-io/webhookx (⭐301)](https://github.com/webhookx-io/webhookx) ☆`301`
*   Prometheus proxy with tenant ID injection [blind-oracle/cortex-tenant (⭐142)](https://github.com/blind-oracle/cortex-tenant) ☆`143`
*   Web-Development 41, a static web server with live-reload [baalimago/wd-41 (⭐153)](https://github.com/baalimago/wd-41) ☆`153`
*   A webhook receiver on steroids. [42atomys/webhooked (⭐43)](https://github.com/42atomys/webhooked) ☆`43`

<a id="networking--network-utilities"></a>
**Network Utilities**

*   Load testing and echo server [fortio/fortio (⭐3.7k)](https://github.com/fortio/fortio) ☆`3,744`
*   Download files from URLs [hashicorp/go-getter (⭐1.8k)](https://github.com/hashicorp/go-getter) ☆`1,829`
*   Dynamic DNS client for multiple providers [TimothyYe/godns (⭐1.8k)](https://github.com/TimothyYe/godns) ☆`1,788`
*   Download manager package [cavaliergopher/grab (⭐1.5k)](https://github.com/cavaliergopher/grab) ☆`1,486`
*   Cross-platform local peer discovery [schollz/peerdiscovery (⭐678)](https://github.com/schollz/peerdiscovery) ☆`680`
*   FTP server library for Go [fclairamb/ftpserverlib (⭐479)](https://github.com/fclairamb/ftpserverlib) ☆`480`
*   Personal DDNS client with Digital Ocean Networking DNS as backend. [skibish/ddns (⭐268)](https://github.com/skibish/ddns) ☆`268`
*   Merge pcap files [assafmo/joincap (⭐218)](https://github.com/assafmo/joincap) ☆`218`
*   Balanced routing table [gaissmai/bart (⭐175)](https://github.com/gaissmai/bart) ☆`179`
*   A library for working with IP addresses and networks in Go [c-robinson/iplib (⭐153)](https://github.com/c-robinson/iplib) ☆`153`
*   Manage IPTables forwards via CLI [alegrey91/fwdctl (⭐72)](https://github.com/alegrey91/fwdctl) ☆`72`

<a id="networking--p2p--torrent"></a>
**P2P & Torrent**

*   Full-featured BitTorrent client package and utilities [anacrolix/torrent (⭐6.1k)](https://github.com/anacrolix/torrent) ☆`6,148`
*   P2P-based container image distribution [dragonflyoss/dragonfly (⭐3.4k)](https://github.com/dragonflyoss/dragonfly) ☆`3,379`
*   BitTorrent client and library in Go [cenkalti/rain (⭐1.1k)](https://github.com/cenkalti/rain) ☆`1,152`
*   DHT for BitTorrent [anacrolix/dht (⭐363)](https://github.com/anacrolix/dht) ☆`363`

<a id="networking--protocols"></a>
**Protocols**

*   Pure Go implementation of the WebRTC API [pion/webrtc (⭐17k)](https://github.com/pion/webrtc) ☆`16,956`
*   A production-ready QUIC implementation in pure Go [quic-go/quic-go (⭐12k)](https://github.com/quic-go/quic-go) ☆`11,877`
*   Provides packet processing capabilities for Go [google/gopacket (⭐6.8k)](https://github.com/google/gopacket) ☆`6,798`
*   BGP implemented in the Go Programming Language [osrg/gobgp (⭐4.1k)](https://github.com/osrg/gobgp) ☆`4,127`
*   Fast websocket server and client [lxzan/gws (⭐1.8k)](https://github.com/lxzan/gws) ☆`1,811`
*   An SNMP library written in Go [gosnmp/gosnmp (⭐1.3k)](https://github.com/gosnmp/gosnmp) ☆`1,262`
*   RTSP client and server library for the Go programming language [bluenviron/gortsplib (⭐947)](https://github.com/bluenviron/gortsplib) ☆`951`
*   A go implementation of the STUN client (RFC 3489 and RFC 5389) [ccding/go-stun (⭐720)](https://github.com/ccding/go-stun) ☆`721`
*   GNXI Tools - gRPC Network Management/Operations Interface Tools [google/gnxi (⭐288)](https://github.com/google/gnxi) ☆`288`
*   PostgreSQL wire protocol for Go [jeroenrinzema/psql-wire (⭐241)](https://github.com/jeroenrinzema/psql-wire) ☆`242`
*   Build LDAP services w/ Go [jimlambrt/gldap (⭐122)](https://github.com/jimlambrt/gldap) ☆`122`
*   Extensible MQTT for embedded systems [soypat/natiu-mqtt (⭐106)](https://github.com/soypat/natiu-mqtt) ☆`106`

<a id="networking--rpc"></a>
**RPC**

*   The Go language implementation of gRPC. HTTP/2 based RPC [grpc/grpc-go (⭐23k)](https://github.com/grpc/grpc-go) ☆`23,139`
*   Two-way RPC with broadcast support [lesismal/arpc (⭐1.1k)](https://github.com/lesismal/arpc) ☆`1,090`
*   A simple go implementation of json rpc 2.0 client over http [ybbus/jsonrpc (⭐372)](https://github.com/ybbus/jsonrpc) ☆`372`
*   The jsonrpc package helps implement of JSON-RPC 2.0 [osamingo/jsonrpc (⭐193)](https://github.com/osamingo/jsonrpc) ☆`193`

<a id="networking--ssh--sftp"></a>
**SSH & SFTP**

*   Easy SSH servers in Golang [gliderlabs/ssh (⭐4.2k)](https://github.com/gliderlabs/ssh) ☆`4,201`
*   SFTP support for the go.crypto/ssh package [pkg/sftp (⭐1.7k)](https://github.com/pkg/sftp) ☆`1,673`
*   Windows remote command library [masterzen/winrm (⭐481)](https://github.com/masterzen/winrm) ☆`484`

<a id="networking--tcpudp-frameworks"></a>
**TCP/UDP Frameworks**

*   High-performance event-loop network [panjf2000/gnet (⭐11k)](https://github.com/panjf2000/gnet) ☆`11,282`
*   Reliable UDP library for Go, with error correction [xtaci/kcp-go (⭐4.6k)](https://github.com/xtaci/kcp-go) ☆`4,556`
*   High-performance I/O framework [cloudwego/netpoll (⭐4.6k)](https://github.com/cloudwego/netpoll) ☆`4,622`
*   High-performance network library [lesismal/nbio (⭐2.8k)](https://github.com/lesismal/nbio) ☆`2,756`
*   High-performance, minimalist async-io (proactor) networking for Golang. [xtaci/gaio (⭐917)](https://github.com/xtaci/gaio) ☆`916`
*   Simple I/O event notification library wirtten in Golang [cheng-zhongliang/event (⭐119)](https://github.com/cheng-zhongliang/event) ☆`119`
*   High performance net library for game server [fish-tennis/gnet (⭐27)](https://github.com/fish-tennis/gnet) ☆`27`

<a id="networking--vpn--tunneling"></a>
**VPN & Tunneling**

*   Reverse proxy for a server behind NAT [fatedier/frp (⭐111k)](https://github.com/fatedier/frp) ☆`111,154`
*   Self-hosted control server for Tailscale [juanfont/headscale (⭐47k)](https://github.com/juanfont/headscale) ☆`46,761`
*   The easiest, most secure way to use WireGuard and 2FA. [tailscale/tailscale (⭐40k)](https://github.com/tailscale/tailscale) ☆`40,725`
*   Mesh network across machines you control [netbirdio/netbird (⭐32k)](https://github.com/netbirdio/netbird) ☆`31,696`
*   Overlay network for hosts you control [slackhq/nebula (⭐19k)](https://github.com/slackhq/nebula) ☆`18,618`
*   Cloudflare Tunnel client [cloudflare/cloudflared (⭐17k)](https://github.com/cloudflare/cloudflared) ☆`17,042`
*   TUN to SOCKS proxy [xjasonlyu/tun2socks (⭐5.6k)](https://github.com/xjasonlyu/tun2socks) ☆`5,613`
*   Secure TCP/UDP tunneling with TLS [NodePassProject/nodepass (⭐298)](https://github.com/NodePassProject/nodepass) ☆`300`

## Queues & Pub/Sub

<a id="queues--pubsub--brokers"></a>
**Brokers**

*   High-performance NATS message server [nats-io/nats-server (⭐21k)](https://github.com/nats-io/nats-server) ☆`21,419`
*   High-performance pub/sub broker [emitter-io/emitter (⭐4k)](https://github.com/emitter-io/emitter) ☆`4,010`
*   Embeddable MQTT v5 broker [mochi-mqtt/server (⭐2k)](https://github.com/mochi-mqtt/server) ☆`1,973`

<a id="queues--pubsub--clients--libraries"></a>
**Clients & Libraries**

*   Simple, reliable, and efficient distributed task queue in Go [hibiken/asynq (⭐14k)](https://github.com/hibiken/asynq) ☆`13,880`
*   Sarama is a Go library for Apache Kafka. [IBM/sarama (⭐13k)](https://github.com/IBM/sarama) ☆`12,525`
*   Scalable real-time messaging server [centrifugal/centrifugo (⭐11k)](https://github.com/centrifugal/centrifugo) ☆`11,086`
*   Building event-driven applications the easy way in Go. [ThreeDotsLabs/watermill (⭐10k)](https://github.com/ThreeDotsLabs/watermill) ☆`9,987`
*   A push notification server written in Go (Golang). [appleboy/gorush (⭐8.8k)](https://github.com/appleboy/gorush) ☆`8,806`
*   Async task queue with message passing [RichardKnop/machinery (⭐8k)](https://github.com/RichardKnop/machinery) ☆`7,981`
*   Golang client for NATS, the cloud native messaging system. [nats-io/nats.go (⭐6.8k)](https://github.com/nats-io/nats.go) ☆`6,829`
*   Server-Sent Events hub [dunglas/mercure (⭐5.4k)](https://github.com/dunglas/mercure) ☆`5,374`
*   Confluent's Apache Kafka Golang client [confluentinc/confluent-kafka-go (⭐5.2k)](https://github.com/confluentinc/confluent-kafka-go) ☆`5,177`
*   Minimalist websocket framework for Go [olahol/melody (⭐4.1k)](https://github.com/olahol/melody) ☆`4,077`
*   Apple Push Notification Service [sideshow/apns2 (⭐3.2k)](https://github.com/sideshow/apns2) ☆`3,188`
*   Kafka stream processing library [lovoo/goka (⭐2.6k)](https://github.com/lovoo/goka) ☆`2,552`
*   An AMQP 0-9-1 Go client maintained by the RabbitMQ team [rabbitmq/amqp091-go (⭐2k)](https://github.com/rabbitmq/amqp091-go) ☆`2,046`
*   Fast pattern-matching library [timbray/quamina (⭐510)](https://github.com/timbray/quamina) ☆`511`
*   A simple pubsub package for go. [cskr/pubsub (⭐453)](https://github.com/cskr/pubsub) ☆`453`
*   RabbitMQ wire tap and swiss army knife [jandelgado/rabtap (⭐289)](https://github.com/jandelgado/rabtap) ☆`289`
*   Mediator pattern for CQRS [mehdihadeli/Go-MediatR (⭐282)](https://github.com/mehdihadeli/Go-MediatR) ☆`283`
*   Zero-dep message queue library [goptics/varmq (⭐209)](https://github.com/goptics/varmq) ☆`210`
*   Transactional outbox pattern [oagudo/outbox (⭐139)](https://github.com/oagudo/outbox) ☆`140`
*   RESTful async task queue server [hyperonym/ratus (⭐127)](https://github.com/hyperonym/ratus) ☆`127`
*   High-performance Go event bus with a decision layer [Protocol-Lattice/GoEventBus (⭐77)](https://github.com/Protocol-Lattice/GoEventBus) ☆`75`
*   RES Service protocol library for Go [jirenius/go-res (⭐70)](https://github.com/jirenius/go-res) ☆`70`
*   High-performance rule matching [SchwarzDigits/hypermatch (⭐41)](https://github.com/SchwarzDigits/hypermatch) ☆`41`

## Science

*   Numeric libraries for Go [gonum/gonum (⭐8.5k)](https://github.com/gonum/gonum) ☆`8,470`
*   Plotting and visualization [gonum/plot (⭐3k)](https://github.com/gonum/plot) ☆`2,972`
*   2D geometry types and utilities [paulmach/orb (⭐1.1k)](https://github.com/paulmach/orb) ☆`1,145`
*   Digital Signal Processing for Go [madelynnblue/go-dsp (⭐912)](https://github.com/madelynnblue/go-dsp) ☆`912`
*   Synthetic biology library for Go [bebop/poly (⭐740)](https://github.com/bebop/poly) ☆`740`
*   TextRank summarization and keyphrase extraction [DavidBelicza/TextRank (⭐225)](https://github.com/DavidBelicza/TextRank) ☆`225`
*   Generic graph algorithms library [hmdsefi/gograph (⭐150)](https://github.com/hmdsefi/gograph) ☆`152`
*   Generate hexadecimal Pi digits [claygod/PiHex (⭐20)](https://github.com/claygod/PiHex) ☆`20`

## Scripting

<a id="scripting--embeddable-languages"></a>
**Embeddable Languages**

*   The modern PHP app server [php/frankenphp (⭐12k)](https://github.com/php/frankenphp) ☆`11,583`
*   Expression evaluation for Go [expr-lang/expr (⭐8.1k)](https://github.com/expr-lang/expr) ☆`8,101`
*   ECMAScript engine in pure Go [dop251/goja (⭐7.2k)](https://github.com/dop251/goja) ☆`7,222`
*   Lua VM and compiler in Go [yuin/gopher-lua (⭐7k)](https://github.com/yuin/gopher-lua) ☆`7,017`
*   Fast script language for Go [d5/tengo (⭐3.8k)](https://github.com/d5/tengo) ☆`3,850`
*   Lua VM in Go [Shopify/go-lua (⭐3.5k)](https://github.com/Shopify/go-lua) ☆`3,469`
*   Common Expression Language for Go [cel-expr/cel-go (⭐3.2k)](https://github.com/cel-expr/cel-go) ☆`3,176`
*   Starlark config language in Go [google/starlark-go (⭐2.8k)](https://github.com/google/starlark-go) ☆`2,809`
*   Polyglot programming runtime [metacall/core (⭐1.8k)](https://github.com/metacall/core) ☆`1,838`
*   The Wa Programming Language [wa-lang/wa (⭐1.8k)](https://github.com/wa-lang/wa) ☆`1,772`
*   Scriptable interpreter in Go [mattn/anko (⭐1.6k)](https://github.com/mattn/anko) ☆`1,588`
*   Expression evaluation in Go [PaesslerAG/gval (⭐819)](https://github.com/PaesslerAG/gval) ☆`820`
*   Prolog scripting engine for Go [ichiban/prolog (⭐742)](https://github.com/ichiban/prolog) ☆`742`
*   Lua C API bindings for Go [aarzilli/golua (⭐701)](https://github.com/aarzilli/golua) ☆`701`
*   Starlark wrapper with batteries [1set/starlet (⭐51)](https://github.com/1set/starlet) ☆`51`

<a id="scripting--code-generators"></a>
**Code Generators**

*   Generate Go code from OpenAPI 3 specs [oapi-codegen/oapi-codegen (⭐8.7k)](https://github.com/oapi-codegen/oapi-codegen) ☆`8,699`
*   Code generator for Go [dave/jennifer (⭐3.6k)](https://github.com/dave/jennifer) ☆`3,642`
*   Generate interface decorators [hexdigest/gowrap (⭐1.3k)](https://github.com/hexdigest/gowrap) ☆`1,343`
*   Enum generator for Go [abice/go-enum (⭐963)](https://github.com/abice/go-enum) ☆`963`
*   Generate type-safe converters [jmattheis/goverter (⭐889)](https://github.com/jmattheis/goverter) ☆`892`
*   Code generation tools for Go [rjeczalik/interfaces (⭐431)](https://github.com/rjeczalik/interfaces) ☆`431`
*   Copy values between types [switchupcb/copygen (⭐406)](https://github.com/switchupcb/copygen) ☆`406`
*   Type-to-type copy code generator [reedom/convergen (⭐51)](https://github.com/reedom/convergen) ☆`51`

## Security

<a id="security--certificates"></a>
**Certificates**

*   Let's Encrypt/ACME client and library written in Go [go-acme/lego (⭐10k)](https://github.com/go-acme/lego) ☆`10,087`
*   Private certificate authority and ACME server [smallstep/certificates (⭐9.1k)](https://github.com/smallstep/certificates) ☆`9,145`
*   Automatic HTTPS certificate management [caddyserver/certmagic (⭐5.6k)](https://github.com/caddyserver/certmagic) ☆`5,628`
*   Apache htpasswd Parser for Go. [tg123/go-htpasswd (⭐50)](https://github.com/tg123/go-htpasswd) ☆`50`
*   SSL certificate abstraction [adrianosela/sslmgr (⭐33)](https://github.com/adrianosela/sslmgr) ☆`33`

<a id="security--cryptography"></a>
**Cryptography**

*   Simple encryption tool [FiloSottile/age (⭐24k)](https://github.com/FiloSottile/age) ☆`24,909`
*   Zanzibar-inspired permissions DB [authzed/spicedb (⭐7.2k)](https://github.com/authzed/spicedb) ☆`7,270`
*   Encrypted overlay filesystem written in Go [rfjakob/gocryptfs (⭐4.8k)](https://github.com/rfjakob/gocryptfs) ☆`4,837`
*   Software sandbox for storage of sensitive information in memory. [awnumar/memguard (⭐2.8k)](https://github.com/awnumar/memguard) ☆`2,773`
*   Cryptographic framework for data protection [cossacklabs/themis (⭐2k)](https://github.com/cossacklabs/themis) ☆`1,985`
*   A simple, semantic and developer-friendly crypto package for golang [dromara/dongle (⭐1.1k)](https://github.com/dromara/dongle) ☆`1,104`
*   Fast and secure initramfs generator [anatol/booster (⭐694)](https://github.com/anatol/booster) ☆`699`
*   Pure Go implementation of the NaCL set of API's [kevinburke/nacl (⭐552)](https://github.com/kevinburke/nacl) ☆`552`
*   Encrypt/decrypt using ssh keys [ssh-vault/ssh-vault (⭐512)](https://github.com/ssh-vault/ssh-vault) ☆`512`
*   Secure decentralized networking [number571/go-peer (⭐326)](https://github.com/number571/go-peer) ☆`326`
*   Extended Vault API and CLI [lingrino/vaku (⭐162)](https://github.com/lingrino/vaku) ☆`161`
*   Pure Golang library to manage LUKS partitions [anatol/luks.go (⭐100)](https://github.com/anatol/luks.go) ☆`100`
*   Unified password hashing [zitadel/passwap (⭐78)](https://github.com/zitadel/passwap) ☆`79`
*   Argon2 password hashing [andskur/argon2-hashing (⭐25)](https://github.com/andskur/argon2-hashing) ☆`25`

<a id="security--waf--protection"></a>
**WAF & Protection**

*   Cameradar hacks its way into RTSP videosurveillance cameras [Ullaakut/cameradar (⭐5.4k)](https://github.com/Ullaakut/cameradar) ☆`5,430`
*   ModSecurity-compatible WAF in Go [corazawaf/coraza (⭐4.1k)](https://github.com/corazawaf/coraza) ☆`4,101`
*   Captcha of base64 image string [mojocn/base64Captcha (⭐2.4k)](https://github.com/mojocn/base64Captcha) ☆`2,364`
*   HTTP middleware for Go that facilitates some quick security wins. [unrolled/secure (⭐2.4k)](https://github.com/unrolled/secure) ☆`2,361`
*   AI-powered honeypot framework [beelzebub-labs/beelzebub (⭐2.3k)](https://github.com/beelzebub-labs/beelzebub) ☆`2,293`
*   Secure vault for PII/PHI/KYC records [securitybunker/databunker (⭐1.5k)](https://github.com/securitybunker/databunker) ☆`1,500`
*   Database security proxy [cossacklabs/acra (⭐1.5k)](https://github.com/cossacklabs/acra) ☆`1,505`
*   Go bindings for YARA [hillu/go-yara (⭐390)](https://github.com/hillu/go-yara) ☆`390`
*   Easy captcha library [steambap/captcha (⭐163)](https://github.com/steambap/captcha) ☆`163`

<a id="security--zero-trust"></a>
**Zero Trust**

*   Code signing and transparency for containers and binaries [sigstore/cosign (⭐6.5k)](https://github.com/sigstore/cosign) ☆`6,521`
*   Zero trust networking platform [openziti/ziti (⭐4.5k)](https://github.com/openziti/ziti) ☆`4,537`
*   The SPIFFE Runtime Environment [spiffe/spire (⭐2.6k)](https://github.com/spiffe/spire) ☆`2,662`
*   SPIFFE plus Vault for secretless authentication [philips-labs/spiffe-vault (⭐101)](https://github.com/philips-labs/spiffe-vault) ☆`101`

## Testing & Quality

<a id="testing--quality--benchmarks"></a>
**Benchmarks**

*   Web framework benchmarks [smallnest/go-web-framework-benchmark (⭐2.1k)](https://github.com/smallnest/go-web-framework-benchmark) ☆`2,129`
*   Serialization benchmarks for Go [alecthomas/go\_serialization\_benchmarks (⭐1.6k)](https://github.com/alecthomas/go_serialization_benchmarks) ☆`1,624`
*   Go(lang) benchmarks - (measure the speed of golang) [SimonWaldherr/golang-benchmarks (⭐144)](https://github.com/SimonWaldherr/golang-benchmarks) ☆`144`

<a id="testing--quality--code-analysis"></a>
**Code Analysis**

*   Fast linters runner for Go [golangci/golangci-lint (⭐20k)](https://github.com/golangci/golangci-lint) ☆`19,591`
*   Fast code counter and stats [boyter/scc (⭐8.9k)](https://github.com/boyter/scc) ☆`8,942`
*   Fast, extensible Go linter [revive-lint/revive (⭐5.6k)](https://github.com/revive-lint/revive) ☆`5,579`
*   Errcheck checks that you checked errors. [kisielk/errcheck (⭐2.5k)](https://github.com/kisielk/errcheck) ☆`2,536`
*   The most opinionated Go source code linter for code audit. [go-critic/go-critic (⭐2.1k)](https://github.com/go-critic/go-critic) ☆`2,084`
*   Fast OpenAPI linter [daveshanley/vacuum (⭐1.2k)](https://github.com/daveshanley/vacuum) ☆`1,164`
*   Remove unnecessary type conversions [mdempsky/unconvert (⭐391)](https://github.com/mdempsky/unconvert) ☆`391`
*   Check errors are wrapped [tomarrell/wrapcheck (⭐374)](https://github.com/tomarrell/wrapcheck) ☆`375`
*   Code clone detection tool [mibk/dupl (⭐371)](https://github.com/mibk/dupl) ☆`373`
*   Show status of Go repositories [shurcooL/gostatus (⭐246)](https://github.com/shurcooL/gostatus) ☆`246`
*   Linter for testify usage [Antonboom/testifylint (⭐173)](https://github.com/Antonboom/testifylint) ☆`174`
*   Detect nested contexts in loops [Crocmagnon/fatcontext (⭐83)](https://github.com/Crocmagnon/fatcontext) ☆`83`
*   Parallelized Gherkin formatter [antham/ghokin (⭐59)](https://github.com/antham/ghokin) ☆`59`
*   Go msort - linter that sorts methods [borovikovd/gomsort (⭐26)](https://github.com/borovikovd/gomsort) ☆`26`
*   Linter for stdlib variables usage [sashamelentyev/usestdlibvars (⭐48)](https://github.com/sashamelentyev/usestdlibvars) ☆`48`

<a id="testing--quality--mock"></a>
**Mock**

*   Mock code autogenerator for Go [vektra/mockery (⭐7.2k)](https://github.com/vektra/mockery) ☆`7,186`
*   SQL mock driver for testing [DATA-DOG/go-sqlmock (⭐6.6k)](https://github.com/DATA-DOG/go-sqlmock) ☆`6,574`
*   Random fake data generator written in go [brianvoe/gofakeit (⭐5.4k)](https://github.com/brianvoe/gofakeit) ☆`5,412`
*   GoMock is a mocking framework for the Go programming language. [uber-go/mock (⭐3.4k)](https://github.com/uber-go/mock) ☆`3,435`
*   API simulation and virtualization [SpectoLabs/hoverfly (⭐2.5k)](https://github.com/SpectoLabs/hoverfly) ☆`2,535`
*   Interface mocking via go generate [matryer/moq (⭐2.2k)](https://github.com/matryer/moq) ☆`2,206`
*   HTTP mocking for Go [jarcoal/httpmock (⭐2.1k)](https://github.com/jarcoal/httpmock) ☆`2,079`
*   Generate type-safe test doubles [maxbrunsfeld/counterfeiter (⭐1.1k)](https://github.com/maxbrunsfeld/counterfeiter) ☆`1,148`
*   Powerful mock generator [gojuno/minimock (⭐752)](https://github.com/gojuno/minimock) ☆`753`
*   Transaction-isolated SQL driver [DATA-DOG/go-txdb (⭐749)](https://github.com/DATA-DOG/go-txdb) ☆`749`
*   Pgx mock driver for testing [pashagolub/pgxmock (⭐600)](https://github.com/pashagolub/pgxmock) ☆`600`
*   All-in-one Go testing library [xhd2015/xgo (⭐431)](https://github.com/xhd2015/xgo) ☆`431`
*   Record and replay HTTP interactions [seborama/govcr (⭐200)](https://github.com/seborama/govcr) ☆`200`
*   SMTP mock server for testing [mocktools/go-smtp-mock (⭐170)](https://github.com/mocktools/go-smtp-mock) ☆`170`
*   Go wrapper for LocalStack [elgohr/go-localstack (⭐88)](https://github.com/elgohr/go-localstack) ☆`89`

<a id="testing--quality--performance"></a>
**Performance**

*   Distributed tracing platform [jaegertracing/jaeger (⭐23k)](https://github.com/jaegertracing/jaeger) ☆`23,499`
*   Kubernetes-native observability [pixie-io/pixie (⭐6.6k)](https://github.com/pixie-io/pixie) ☆`6,567`
*   Visualize Go runtime metrics [arl/statsviz (⭐3.6k)](https://github.com/arl/statsviz) ☆`3,648`
*   Add trace spans to Go functions [nikolaydubina/go-instrument (⭐302)](https://github.com/nikolaydubina/go-instrument) ☆`303`
*   Manual memory management for Go [joetifa2003/mm-go (⭐196)](https://github.com/joetifa2003/mm-go) ☆`196`

<a id="testing--quality--browser-automation"></a>
**Browser Automation**

*   Chrome DevTools Protocol driver [chromedp/chromedp (⭐13k)](https://github.com/chromedp/chromedp) ☆`13,414`
*   Chrome DevTools driver for scraping [go-rod/rod (⭐7.2k)](https://github.com/go-rod/rod) ☆`7,168`
*   Web screenshot utility with Chrome [sensepost/gowitness (⭐4.6k)](https://github.com/sensepost/gowitness) ☆`4,582`
*   Browser automation for Chromium, Firefox, WebKit [mxschmitt/playwright-go (⭐3.6k)](https://github.com/mxschmitt/playwright-go) ☆`3,555`
*   Chrome DevTools Protocol bindings [mafredri/cdp (⭐795)](https://github.com/mafredri/cdp) ☆`794`

<a id="testing--quality--testing-frameworks"></a>
**Testing Frameworks**

*   Assertions and mocks for testing [stretchr/testify (⭐26k)](https://github.com/stretchr/testify) ☆`26,264`
*   API testing with auto mocks [keploy/keploy (⭐20k)](https://github.com/keploy/keploy) ☆`20,185`
*   TCP proxy for chaos testing [Shopify/toxiproxy (⭐13k)](https://github.com/Shopify/toxiproxy) ☆`12,589`
*   Docker containers for integration tests [testcontainers/testcontainers-go (⭐5k)](https://github.com/testcontainers/testcontainers-go) ☆`5,063`
*   Package for comparing Go values in tests [google/go-cmp (⭐4.7k)](https://github.com/google/go-cmp) ☆`4,685`
*   Cucumber for golang [cucumber/godog (⭐2.7k)](https://github.com/cucumber/godog) ☆`2,698`
*   End-to-end HTTP and REST API testing for Go. [gavv/httpexpect (⭐2.7k)](https://github.com/gavv/httpexpect) ☆`2,722`
*   Test with ephemeral Docker containers [orlangure/gnomock (⭐1.5k)](https://github.com/orlangure/gnomock) ☆`1,486`
*   Record and replay HTTP for tests [dnaeon/go-vcr (⭐1.4k)](https://github.com/dnaeon/go-vcr) ☆`1,401`
*   Embedded PostgreSQL for testing [fergusstrange/embedded-postgres (⭐1.3k)](https://github.com/fergusstrange/embedded-postgres) ☆`1,265`
*   Rails-like test fixtures for Go [go-testfixtures/testfixtures (⭐1.2k)](https://github.com/go-testfixtures/testfixtures) ☆`1,239`
*   API testing for HTTP and gRPC [chapar-rest/chapar (⭐751)](https://github.com/chapar-rest/chapar) ☆`764`
*   Testing utilities for Go [gotestyourself/gotest.tools (⭐576)](https://github.com/gotestyourself/gotest.tools) ☆`577`
*   Flexible deep comparison in tests [maxatome/go-testdeep (⭐464)](https://github.com/maxatome/go-testdeep) ☆`466`
*   Testing API Handler written in Golang. [appleboy/gofight (⭐445)](https://github.com/appleboy/gofight) ☆`445`
*   End to end functional test and automation framework [viant/endly (⭐269)](https://github.com/viant/endly) ☆`268`
*   An enjoyable golang test framework. [ysmood/got (⭐265)](https://github.com/ysmood/got) ☆`265`
*   JSON assertion library for tests [kinbiko/jsonassert (⭐145)](https://github.com/kinbiko/jsonassert) ☆`145`
*   The Go test helper for minimalists [earthboundkid/be (⭐134)](https://github.com/earthboundkid/be) ☆`134`
*   GoCrest - Hamcrest-like matchers for Go [corbym/gocrest (⭐107)](https://github.com/corbym/gocrest) ☆`107`
*   Behaviour Driven Development tests generator for Golang [hedhyw/gherkingen (⭐99)](https://github.com/hedhyw/gherkingen) ☆`99`
*   Generate test certificates on the fly [madflojo/testcerts (⭐84)](https://github.com/madflojo/testcerts) ☆`84`
*   Datastore Testibility [viant/dsunit (⭐47)](https://github.com/viant/dsunit) ☆`47`
*   A Go library help testing your RESTful API application [go-restit/restit (⭐54)](https://github.com/go-restit/restit) ☆`54`
*   Pytest-inspired fixture caching for Go tests [rekby/fixenv (⭐35)](https://github.com/rekby/fixenv) ☆`35`
*   Docker wrapper for testing [abecodes/dft (⭐19)](https://github.com/abecodes/dft) ☆`19`

<a id="testing--quality--testing-utilities"></a>
**Testing Utilities**

*   Failpoint implementation for Go [pingcap/failpoint (⭐898)](https://github.com/pingcap/failpoint) ☆`899`

<a id="testing--quality--validation"></a>
**Validation**

*   Struct and field validation for Go [go-playground/validator (⭐20k)](https://github.com/go-playground/validator) ☆`20,251`
*   Zod-inspired schema validation [Oudwins/zog (⭐1.2k)](https://github.com/Oudwins/zog) ☆`1,225`
*   Struct and data validation [gookit/validate (⭐1.2k)](https://github.com/gookit/validate) ☆`1,167`
*   Struct validation using tags [twharmon/govalid (⭐120)](https://github.com/twharmon/govalid) ☆`120`
*   Check digit algorithms [osamingo/checkdigit (⭐114)](https://github.com/osamingo/checkdigit) ☆`114`
*   Request validation package [marrow16/valix (⭐32)](https://github.com/marrow16/valix) ☆`32`

## Text & NLP

<a id="text--nlp--formatters"></a>
**Formatters**

*   Human-friendly unit formatting [dustin/go-humanize (⭐4.9k)](https://github.com/dustin/go-humanize) ☆`4,861`
*   SQL data wrangler [neilotoole/sq (⭐2.6k)](https://github.com/neilotoole/sq) ☆`2,584`
*   Address handling for Go [bojanz/address (⭐86)](https://github.com/bojanz/address) ☆`86`

<a id="text--nlp--markup-languages"></a>
**Markup Languages**

*   Markdown parser for Go [yuin/goldmark (⭐5.1k)](https://github.com/yuin/goldmark) ☆`5,131`
*   TOML parser with reflection [BurntSushi/toml (⭐5k)](https://github.com/BurntSushi/toml) ☆`5,040`
*   Convert HTML to Markdown [JohannesKaufmann/html-to-markdown (⭐3.8k)](https://github.com/JohannesKaufmann/html-to-markdown) ☆`3,854`
*   TOML library for Go [pelletier/go-toml (⭐2k)](https://github.com/pelletier/go-toml) ☆`2,011`
*   XPath for HTML queries [antchfx/htmlquery (⭐783)](https://github.com/antchfx/htmlquery) ☆`784`
*   Universal format converter [mmalcek/bafi (⭐118)](https://github.com/mmalcek/bafi) ☆`118`

<a id="text--nlp--miscellaneous"></a>
**Miscellaneous**

*   URL-friendly slugify [gosimple/slug (⭐1.3k)](https://github.com/gosimple/slug) ☆`1,338`
*   Rune width for terminals [mattn/go-runewidth (⭐728)](https://github.com/mattn/go-runewidth) ☆`731`
*   Flexible regex constructor [hedhyw/rex (⭐213)](https://github.com/hedhyw/rex) ☆`213`
*   Swear filter for Go [JoshuaDoes/gofuckyourself (⭐71)](https://github.com/JoshuaDoes/gofuckyourself) ☆`72`

<a id="text--nlp--morphological-analyzers"></a>
**Morphological Analyzers**

*   Japanese morphological analyzer [ikawaha/kagome (⭐988)](https://github.com/ikawaha/kagome) ☆`990`
*   Rapid Keyword Extraction in Go [afjoseph/RAKE.Go (⭐124)](https://github.com/afjoseph/RAKE.Go) ☆`124`
*   VADER sentiment analysis [jonreiter/govader (⭐55)](https://github.com/jonreiter/govader) ☆`55`

<a id="text--nlp--parsersencodersdecoders"></a>
**Parsers/Encoders/Decoders**

*   Shell parser and formatter [mvdan/sh (⭐9.2k)](https://github.com/mvdan/sh) ☆`9,262`
*   Parse RSS, Atom, JSON feeds [mmcdole/gofeed (⭐2.9k)](https://github.com/mmcdole/gofeed) ☆`2,891`
*   Encode structs to URL query strings [google/go-querystring (⭐2.1k)](https://github.com/google/go-querystring) ☆`2,146`
*   Natural language date parser [olebedev/when (⭐1.5k)](https://github.com/olebedev/when) ☆`1,468`
*   NMEA sentence parser [adrianmo/go-nmea (⭐268)](https://github.com/adrianmo/go-nmea) ☆`268`
*   Dump any Go variable [yassinebenaid/godump (⭐224)](https://github.com/yassinebenaid/godump) ☆`224`
*   EditorConfig core in Go [editorconfig/editorconfig-core-go (⭐159)](https://github.com/editorconfig/editorconfig-core-go) ☆`160`
*   Tokenizer/lexer for Go [bzick/tokenizer (⭐143)](https://github.com/bzick/tokenizer) ☆`143`
*   VCard parser and formatter [emersion/go-vcard (⭐129)](https://github.com/emersion/go-vcard) ☆`129`

<a id="text--nlp--scrapers"></a>
**Scrapers**

*   Web scraping framework for Go [gocolly/colly (⭐26k)](https://github.com/gocolly/colly) ☆`25,612`
*   JQuery-like HTML manipulation [PuerkitoBio/goquery (⭐15k)](https://github.com/PuerkitoBio/goquery) ☆`15,003`
*   Extract URLs from text [mvdan/xurls (⭐1.3k)](https://github.com/mvdan/xurls) ☆`1,264`
*   The unix-way web crawler [s0rg/crawley (⭐341)](https://github.com/s0rg/crawley) ☆`341`

<a id="text--nlp--text-analysis"></a>
**Text Analysis**

*   Text/numeric/geo/vector indexing library [blevesearch/bleve (⭐11k)](https://github.com/blevesearch/bleve) ☆`11,268`
*   Trie for extremely fast prefix search [derekparker/trie (⭐796)](https://github.com/derekparker/trie) ☆`797`
*   Go implementation to calculate Levenshtein Distance. [agnivade/levenshtein (⭐483)](https://github.com/agnivade/levenshtein) ☆`483`
*   Adaptive Radix Trees implemented in Go [plar/go-adaptive-radix-tree (⭐413)](https://github.com/plar/go-adaptive-radix-tree) ☆`413`
*   Multi-String Pattern Matching Algorithm Using TrieNode [BlackRabbitt/mspm (⭐30)](https://github.com/BlackRabbitt/mspm) ☆`31`

<a id="text--nlp--tokenizers"></a>
**Tokenizers**

*   Multilingual text segmentation [go-ego/gse (⭐2.8k)](https://github.com/go-ego/gse) ☆`2,852`

<a id="text--nlp--translation"></a>
**Translation**

*   Translate Go programs [nicksnyder/go-i18n (⭐3.6k)](https://github.com/nicksnyder/go-i18n) ☆`3,556`
*   GNU gettext for Go [leonelquinteros/gotext (⭐514)](https://github.com/leonelquinteros/gotext) ☆`515`
*   Gettext-based translation library [vorlif/spreak (⭐96)](https://github.com/vorlif/spreak) ☆`95`
*   Cyrillic to Latin transliteration [mehanizm/iuliia-go (⭐56)](https://github.com/mehanizm/iuliia-go) ☆`56`

## Third-party APIs

<a id="third-party-apis--cloud-provider-apis"></a>
**Cloud Provider APIs**

*   Google Cloud Client Libraries for Go. [googleapis/google-cloud-go (⭐4.6k)](https://github.com/googleapis/google-cloud-go) ☆`4,558`
*   Auto-generated Google APIs for Go. [googleapis/google-api-go-client (⭐4.5k)](https://github.com/googleapis/google-api-go-client) ☆`4,499`
*   AWS SDK for the Go programming language. [aws/aws-sdk-go-v2 (⭐3.7k)](https://github.com/aws/aws-sdk-go-v2) ☆`3,695`
*   High-performance object storage [minio/minio-go (⭐3k)](https://github.com/minio/minio-go) ☆`3,024`
*   Simple AWS S3 library using REST [rhnvrm/simples3 (⭐216)](https://github.com/rhnvrm/simples3) ☆`217`
*   Go app + library to fetch what's new from AWS [circa10a/go-aws-news (⭐19)](https://github.com/circa10a/go-aws-news) ☆`19`
*   AWS Encryption SDK for Go [chainifynet/aws-encryption-sdk-go (⭐23)](https://github.com/chainifynet/aws-encryption-sdk-go) ☆`23`

<a id="third-party-apis--other-apis"></a>
**Other APIs**

*   Go library to access geocoding and reverse geocoding APIs [codingsince1985/geo-golang (⭐550)](https://github.com/codingsince1985/geo-golang) ☆`552`
*   Wrapper for TMDb API [cyruzin/golang-tmdb (⭐169)](https://github.com/cyruzin/golang-tmdb) ☆`170`
*   Go wrapper for the Pushover API [gregdel/pushover (⭐157)](https://github.com/gregdel/pushover) ☆`157`
*   Embedded OpenAPI documentation [mvrilo/go-redoc (⭐94)](https://github.com/mvrilo/go-redoc) ☆`94`
*   Simple Asterisk Manager Interface (AMI) library fo golang [staskobzar/goami2 (⭐22)](https://github.com/staskobzar/goami2) ☆`22`
*   Official golang wrapper for Sv443's jokeapi. [Icelain/jokeapi (⭐27)](https://github.com/Icelain/jokeapi) ☆`27`

<a id="third-party-apis--productivity-apis"></a>
**Productivity APIs**

*   The golang fuzzy-find cli jira interface [mk-5/fjira (⭐275)](https://github.com/mk-5/fjira) ☆`273`
*   Trello API wrapper for Go [adlio/trello (⭐228)](https://github.com/adlio/trello) ☆`228`
*   Atlassian Cloud API client [ctreminiom/go-atlassian (⭐217)](https://github.com/ctreminiom/go-atlassian) ☆`218`
*   SharePoint SDK for Go [koltyakov/gosip (⭐171)](https://github.com/koltyakov/gosip) ☆`171`
*   Database on top of Google Sheets [FreeLeh/GoFreeDB (⭐91)](https://github.com/FreeLeh/GoFreeDB) ☆`91`
*   Simple golang airtable API wrapper [mehanizm/airtable (⭐85)](https://github.com/mehanizm/airtable) ☆`85`
*   Salesforce REST API client [k-capehart/go-salesforce (⭐56)](https://github.com/k-capehart/go-salesforce) ☆`56`

## Utilities

<a id="utilities--build--release"></a>
**Build & Release**

*   Release engineering simplified [goreleaser/goreleaser (⭐16k)](https://github.com/goreleaser/goreleaser) ☆`16,206`
*   Automated changelog tool [miniscruff/changie (⭐925)](https://github.com/miniscruff/changie) ☆`929`
*   Remove old AWS Lambda versions [karl-cardenas-coding/go-lambda-cleanup (⭐98)](https://github.com/karl-cardenas-coding/go-lambda-cleanup) ☆`98`

<a id="utilities--cli-tools"></a>
**CLI Tools**

*   The world’s fastest framework for building websites. [gohugoio/hugo (⭐91k)](https://github.com/gohugoio/hugo) ☆`90,686`
*   Command-line fuzzy finder [junegunn/fzf (⭐85k)](https://github.com/junegunn/fzf) ☆`85,011`
*   Simple terminal UI for git commands [jesseduffield/lazygit (⭐84k)](https://github.com/jesseduffield/lazygit) ☆`84,444`
*   Explore Docker image layers [wagoodman/dive (⭐55k)](https://github.com/wagoodman/dive) ☆`54,805`
*   GitHub’s official command line tool [cli/cli (⭐48k)](https://github.com/cli/cli) ☆`47,641`
*   A tool for glamorous shell scripts [charmbracelet/gum (⭐25k)](https://github.com/charmbracelet/gum) ☆`24,862`
*   The personal information dashboard for your terminal [wtfutil/wtf (⭐17k)](https://github.com/wtfutil/wtf) ☆`17,161`
*   Universal SQL CLI [xo/usql (⭐10k)](https://github.com/xo/usql) ☆`10,198`
*   Terminal session manager [joshmedeski/sesh (⭐2.9k)](https://github.com/joshmedeski/sesh) ☆`2,949`
*   Instant terminal sharing [owenthereal/upterm (⭐1.4k)](https://github.com/owenthereal/upterm) ☆`1,366`
*   Binary editor in Go [itchyny/bed (⭐1.3k)](https://github.com/itchyny/bed) ☆`1,346`
*   CLI for managing repositories [alajmo/mani (⭐797)](https://github.com/alajmo/mani) ☆`804`
*   Control mouse/keyboard remotely [Unrud/remote-touchpad (⭐697)](https://github.com/Unrud/remote-touchpad) ☆`702`
*   Fast disk usage analyzer [chenquan/diskusage (⭐311)](https://github.com/chenquan/diskusage) ☆`310`
*   Generate Wi-Fi QR codes [reugn/wifiqr (⭐288)](https://github.com/reugn/wifiqr) ☆`288`
*   Interactive JSON log viewer [hedhyw/json-log-viewer (⭐244)](https://github.com/hedhyw/json-log-viewer) ☆`244`
*   Git contributions graph generator [hrtsegv/gitcs (⭐136)](https://github.com/hrtsegv/gitcs) ☆`137`
*   Check yopmail from CLI [antham/yogo (⭐48)](https://github.com/antham/yogo) ☆`48`

<a id="utilities--data-conversion"></a>
**Data Conversion**

*   Lodash-style utilities for Go [samber/lo (⭐21k)](https://github.com/samber/lo) ☆`21,454`
*   Comprehensive util library [duke-git/lancet (⭐5.3k)](https://github.com/duke-git/lancet) ☆`5,304`
*   Merge Go structs and maps [darccio/mergo (⭐3.1k)](https://github.com/darccio/mergo) ☆`3,108`
*   Pretty-printer for Go structs [goforj/godump (⭐1.8k)](https://github.com/goforj/godump) ☆`1,765`
*   Data filtering and conversion [gookit/filter (⭐151)](https://github.com/gookit/filter) ☆`151`
*   High-performance generic functions [tiendc/gofn (⭐54)](https://github.com/tiendc/gofn) ☆`54`
*   Create optional field pointers [xorcare/pointer (⭐48)](https://github.com/xorcare/pointer) ☆`48`

<a id="utilities--database-extensions"></a>
**Database Extensions**

*   Scan database rows to structs [georgysavva/scany (⭐1.5k)](https://github.com/georgysavva/scany) ☆`1,525`

<a id="utilities--date-and-time"></a>
**Date and Time**

*   Developer-friendly time package [dromara/carbon (⭐5.2k)](https://github.com/dromara/carbon) ☆`5,229`
*   Persian calendar for Go [yaa110/go-persian-calendar (⭐244)](https://github.com/yaa110/go-persian-calendar) ☆`244`
*   Better DateTimes for Go [bykof/gostradamus (⭐208)](https://github.com/bykof/gostradamus) ☆`208`
*   Fast ISO8601 date parser [relvacode/iso8601 (⭐170)](https://github.com/relvacode/iso8601) ☆`170`
*   Date handling package [rickb777/date (⭐142)](https://github.com/rickb777/date) ☆`142`

<a id="utilities--dependency-injection"></a>
**Dependency Injection**

*   DI-based application framework [uber-go/fx (⭐7.7k)](https://github.com/uber-go/fx) ☆`7,739`
*   Reflection-based DI toolkit [uber-go/dig (⭐4.5k)](https://github.com/uber-go/dig) ☆`4,512`
*   Simple DI for Go [goioc/di (⭐378)](https://github.com/goioc/di) ☆`378`
*   DI framework for Go [i-love-flamingo/dingo (⭐189)](https://github.com/i-love-flamingo/dingo) ☆`189`
*   DI with aspect-oriented support [go-kod/kod (⭐200)](https://github.com/go-kod/kod) ☆`201`
*   Simple DI container [NVIDIA/gontainer (⭐156)](https://github.com/NVIDIA/gontainer) ☆`157`
*   DI with service lifetimes [junioryono/godi (⭐78)](https://github.com/junioryono/godi) ☆`78`
*   Reflection-based DI package [matzefriedrich/parsley (⭐37)](https://github.com/matzefriedrich/parsley) ☆`37`
*   Type-safe DI for Go [muir/nject (⭐33)](https://github.com/muir/nject) ☆`33`
*   DI and IoC package [logrange/linker (⭐35)](https://github.com/logrange/linker) ☆`35`
*   Advanced DI solution [firasdarwish/ore (⭐28)](https://github.com/firasdarwish/ore) ☆`28`

<a id="utilities--error-handling"></a>
**Error Handling**

*   Represent multiple errors as one [hashicorp/go-multierror (⭐2.6k)](https://github.com/hashicorp/go-multierror) ☆`2,597`
*   Error library with portability [cockroachdb/errors (⭐2.5k)](https://github.com/cockroachdb/errors) ☆`2,486`
*   Errors with readable stack traces [rotisserie/eris (⭐1.8k)](https://github.com/rotisserie/eris) ☆`1,793`
*   Errors with stack trace [ztrue/tracerr (⭐1.1k)](https://github.com/ztrue/tracerr) ☆`1,126`
*   Structured error handling [samber/oops (⭐997)](https://github.com/samber/oops) ☆`999`
*   Composable error wrapping [Southclaws/fault (⭐306)](https://github.com/Southclaws/fault) ☆`306`

<a id="utilities--file-handling"></a>
**File Handling**

*   Easily and securely send things from one computer to another [schollz/croc (⭐41k)](https://github.com/schollz/croc) ☆`41,148`
*   Excel XLSX library for Go [qax-os/excelize (⭐21k)](https://github.com/qax-os/excelize) ☆`21,173`
*   PDF processor in Go [pdfcpu/pdfcpu (⭐8.9k)](https://github.com/pdfcpu/pdfcpu) ☆`8,941`
*   Filesystem abstraction for Go [spf13/afero (⭐6.7k)](https://github.com/spf13/afero) ☆`6,732`
*   Fast disk usage analyzer [dundee/gdu (⭐6.2k)](https://github.com/dundee/gdu) ☆`6,267`
*   Office document library [unidoc/unioffice (⭐4.9k)](https://github.com/unidoc/unioffice) ☆`4,950`
*   Temporary file upload system [root-gg/plik (⭐1.9k)](https://github.com/root-gg/plik) ☆`1,863`
*   HTML to PDF wrapper [SebastiaanKlippert/go-wkhtmltopdf (⭐1.2k)](https://github.com/SebastiaanKlippert/go-wkhtmltopdf) ☆`1,180`
*   Pure golang package for reading and writing xz-compressed files [ulikunitz/xz (⭐563)](https://github.com/ulikunitz/xz) ☆`564`
*   Create and extract archives [mholt/archives (⭐456)](https://github.com/mholt/archives) ☆`457`
*   Abstract file storage [viant/afs (⭐418)](https://github.com/viant/afs) ☆`420`
*   Virtual file system for Go [C2FO/vfs (⭐371)](https://github.com/C2FO/vfs) ☆`371`
*   Decompression library bindings [gen2brain/go-unarr (⭐311)](https://github.com/gen2brain/go-unarr) ☆`311`
*   Go library for reading and writing Microsoft Docx [gomutex/godocx (⭐276)](https://github.com/gomutex/godocx) ☆`276`
*   Fast directory traversal [charlievieth/fastwalk (⭐147)](https://github.com/charlievieth/fastwalk) ☆`146`
*   CSV reading with tags [artonge/go-csv-tag (⭐130)](https://github.com/artonge/go-csv-tag) ☆`130`
*   Parquet file library [parsyl/parquet (⭐127)](https://github.com/parsyl/parquet) ☆`127`
*   Multipart form handling [adelowo/gulter (⭐73)](https://github.com/adelowo/gulter) ☆`73`
*   Excel binding to struct written in Go.(Only supports Go1.18+) [go-the-way/exl (⭐33)](https://github.com/go-the-way/exl) ☆`33`

<a id="utilities--forms"></a>
**Forms**

*   CSRF protection middleware [justinas/nosurf (⭐1.8k)](https://github.com/justinas/nosurf) ☆`1,758`
*   CSRF prevention middleware [gorilla/csrf (⭐1.2k)](https://github.com/gorilla/csrf) ☆`1,212`
*   URL values to structs [go-playground/form (⭐938)](https://github.com/go-playground/form) ☆`940`
*   HTTP request to struct binding [ggicci/httpin (⭐391)](https://github.com/ggicci/httpin) ☆`391`
*   Encode structs to query params [sonh/qs (⭐82)](https://github.com/sonh/qs) ☆`81`
*   Input validation with struct tags [cinar/checker (⭐58)](https://github.com/cinar/checker) ☆`58`

<a id="utilities--functional"></a>
**Functional**

*   Monads and FP for Go [samber/mo (⭐3.4k)](https://github.com/samber/mo) ☆`3,438`
*   Iterator library for Go [BooleanCat/go-functional (⭐536)](https://github.com/BooleanCat/go-functional) ☆`536`
*   Functional helpers for Go [rjNemo/underscore (⭐118)](https://github.com/rjNemo/underscore) ☆`118`

<a id="utilities--general"></a>
**General**

*   Web archiving tool with IM interface [wabarc/wayback (⭐2.3k)](https://github.com/wabarc/wayback) ☆`2,265`
*   MIME type detection by magic numbers [gabriel-vasile/mimetype (⭐2k)](https://github.com/gabriel-vasile/mimetype) ☆`2,031`
*   Go library for creating finite state machines [qmuntal/stateless (⭐1.4k)](https://github.com/qmuntal/stateless) ☆`1,403`
*   A fake clock for golang [jonboulle/clockwork (⭐729)](https://github.com/jonboulle/clockwork) ☆`729`
*   Validate 18 config formats with JSON Schema and XSD [Boeing/config-file-validator (⭐519)](https://github.com/Boeing/config-file-validator) ☆`519`
*   DRY (don't repeat yourself) package for Go [ungerik/go-dry (⭐488)](https://github.com/ungerik/go-dry) ☆`488`
*   Load environment variables from `.env` or `io.Reader` in Go. [subosito/gotenv (⭐310)](https://github.com/subosito/gotenv) ☆`310`
*   Toolbox - go utility library [viant/toolbox (⭐230)](https://github.com/viant/toolbox) ☆`230`
*   Expression evaluation in golang [maja42/goval (⭐176)](https://github.com/maja42/goval) ☆`176`
*   Fast Concurrent / Parallel Sorting in Go [jfcg/sorty (⭐146)](https://github.com/jfcg/sorty) ☆`146`
*   A simple package to execute shell commands on linux, windows and osx [commander-cli/cmd (⭐161)](https://github.com/commander-cli/cmd) ☆`161`
*   Cookies, but with structs, for happiness. [syntaqx/cookie (⭐114)](https://github.com/syntaqx/cookie) ☆`114`
*   Fast deep-copy library for Go [tiendc/go-deepcopy (⭐129)](https://github.com/tiendc/go-deepcopy) ☆`129`
*   All you need when you are working with countries in Go. [pioz/countries (⭐101)](https://github.com/pioz/countries) ☆`101`
*   Scan file lines backward [icza/backscanner (⭐70)](https://github.com/icza/backscanner) ☆`70`
*   Go library for PHP community with convenient functions [arthurkushman/pgo (⭐88)](https://github.com/arthurkushman/pgo) ☆`88`
*   Golang source code parsing, usage like reflect package [wzshiming/gotype (⭐65)](https://github.com/wzshiming/gotype) ☆`65`
*   A zero-allocation debouncer [floatdrop/debounce (⭐37)](https://github.com/floatdrop/debounce) ☆`37`
*   FreeDesktop.org (xdg) Specs implemented in Go [rkoesters/xdg (⭐50)](https://github.com/rkoesters/xdg) ☆`50`
*   Collection of useful functions. Complete simple tasks faster! [kazhuravlev/just (⭐39)](https://github.com/kazhuravlev/just) ☆`38`
*   Provide Go Statistics Handler, Struct, Measure Method [osamingo/gosh (⭐37)](https://github.com/osamingo/gosh) ☆`37`
*   OpenAPI3 types for Go [mikekonan/go-types (⭐24)](https://github.com/mikekonan/go-types) ☆`24`
*   Graceful termination primitives [skovtunenko/graterm (⭐30)](https://github.com/skovtunenko/graterm) ☆`30`

<a id="utilities--logging"></a>
**Logging**

*   Structured, pluggable logging for Go. [sirupsen/logrus (⭐26k)](https://github.com/sirupsen/logrus) ☆`25,776`
*   Fast structured logging [uber-go/zap (⭐25k)](https://github.com/uber-go/zap) ☆`24,706`
*   Zero allocation JSON logger [rs/zerolog (⭐13k)](https://github.com/rs/zerolog) ☆`12,538`
*   Leveled execution logs [golang/glog (⭐3.6k)](https://github.com/golang/glog) ☆`3,595`
*   Colored pretty printer for Go [k0kubun/pp (⭐2.1k)](https://github.com/k0kubun/pp) ☆`2,055`
*   TUI for journald, Docker, K8s logs [Lifailon/lazyjournal (⭐1.5k)](https://github.com/Lifailon/lazyjournal) ☆`1,464`
*   Colorized slog handler [lmittmann/tint (⭐1.4k)](https://github.com/lmittmann/tint) ☆`1,378`
*   Official Sentry SDK for Go [getsentry/sentry-go (⭐1.1k)](https://github.com/getsentry/sentry-go) ☆`1,111`
*   Fastest structured logging [phuslu/log (⭐880)](https://github.com/phuslu/log) ☆`883`
*   Workflow design for slog handlers [samber/slog-multi (⭐646)](https://github.com/samber/slog-multi) ☆`646`
*   Configurable logging library [gookit/slog (⭐557)](https://github.com/gookit/slog) ☆`557`
*   Pretty-print HTTP requests [henvic/httpretty (⭐457)](https://github.com/henvic/httpretty) ☆`457`
*   SQL database logger [simukti/sqldb-logger (⭐379)](https://github.com/simukti/sqldb-logger) ☆`380`
*   Logging utilities for Go [hashicorp/logutils (⭐372)](https://github.com/hashicorp/logutils) ☆`372`
*   Slog attribute formatting [samber/slog-formatter (⭐230)](https://github.com/samber/slog-formatter) ☆`231`
*   Log rolling library [DeRuina/timberjack (⭐174)](https://github.com/DeRuina/timberjack) ☆`176`
*   Zap logger with context [yuseferi/zax (⭐39)](https://github.com/yuseferi/zax) ☆`39`
*   Tiny debug logging tool [clok/kemba (⭐18)](https://github.com/clok/kemba) ☆`18`

<a id="utilities--networking-utils"></a>
**Networking Utils**

*   Manage apps on different ports [cristianoliveira/ergo (⭐651)](https://github.com/cristianoliveira/ergo) ☆`651`
*   Parallel HTTP download [htcat/htcat (⭐557)](https://github.com/htcat/htcat) ☆`557`
*   Persistent SSH tunnels [ferama/rospo (⭐378)](https://github.com/ferama/rospo) ☆`378`

<a id="utilities--project-layout"></a>
**Project Layout**

*   Standard Go project layout [golang-standards/project-layout (⭐57k)](https://github.com/golang-standards/project-layout) ☆`56,759`
*   Spin up Go projects with popular frameworks [Melkeydev/go-blueprint (⭐9k)](https://github.com/Melkeydev/go-blueprint) ☆`8,985`
*   K8s service starter kit [ardanlabs/service (⭐4.1k)](https://github.com/ardanlabs/service) ☆`4,144`
*   Generate full-stack web projects [Shpota/goxygen (⭐3.6k)](https://github.com/Shpota/goxygen) ☆`3,583`
*   Full-stack web development starter kit [mikestefanello/pagoda (⭐3k)](https://github.com/mikestefanello/pagoda) ☆`2,966`
*   CLI for building Go apps [go-nunu/nunu (⭐2.6k)](https://github.com/go-nunu/nunu) ☆`2,613`
*   Opinionated web app structure [naughtygopher/goapp (⭐1.1k)](https://github.com/naughtygopher/goapp) ☆`1,075`
*   Go project template [lacion/cookiecutter-golang (⭐735)](https://github.com/lacion/cookiecutter-golang) ☆`735`
*   Production-ready RESTful API template [allaboutapps/go-starter (⭐623)](https://github.com/allaboutapps/go-starter) ☆`625`
*   Go app GitHub template [golang-templates/seed (⭐563)](https://github.com/golang-templates/seed) ☆`565`
*   Modular todo backend as a product microservice example [Fs02/go-todo-backend (⭐339)](https://github.com/Fs02/go-todo-backend) ☆`339`
*   Minimal HTTP server template [raeperd/kickstart.go (⭐112)](https://github.com/raeperd/kickstart.go) ☆`112`
*   Go project structure guide [wangyoucao577/go-project-layout (⭐26)](https://github.com/wangyoucao577/go-project-layout) ☆`26`

<a id="utilities--resilience--retry"></a>
**Resilience & Retry**

*   Simple retry mechanism [avast/retry-go (⭐3k)](https://github.com/avast/retry-go) ☆`2,965`
*   Resiliency patterns for golang [eapache/go-resiliency (⭐2.4k)](https://github.com/eapache/go-resiliency) ☆`2,370`
*   Fault tolerance patterns [failsafe-go/failsafe-go (⭐2.3k)](https://github.com/failsafe-go/failsafe-go) ☆`2,270`
*   Hystrix-like circuit breaker [cep21/circuit (⭐815)](https://github.com/cep21/circuit) ☆`815`
*   Distributed rate limiters [mennanov/limiters (⭐654)](https://github.com/mennanov/limiters) ☆`654`
*   Advanced retry mechanism [kamilsk/retry (⭐344)](https://github.com/kamilsk/retry) ☆`344`
*   High-performance rate limiter [webriots/rate (⭐172)](https://github.com/webriots/rate) ☆`173`

<a id="utilities--strings"></a>
**Strings**

*   String functions from other langs [huandu/xstrings (⭐1.4k)](https://github.com/huandu/xstrings) ☆`1,414`
*   CLI string operations [abhimanyu003/sttr (⭐1.4k)](https://github.com/abhimanyu003/sttr) ☆`1,350`
*   String case conversions [gobeam/stringy (⭐249)](https://github.com/gobeam/stringy) ☆`249`
*   String utilities for Go [ozgio/strutil (⭐206)](https://github.com/ozgio/strutil) ☆`206`

<a id="utilities--system--process"></a>
**System & Process**

*   EBPF library for Go [cilium/ebpf (⭐8.1k)](https://github.com/cilium/ebpf) ☆`8,060`
*   Crash your app in style [maruel/panicparse (⭐3.7k)](https://github.com/maruel/panicparse) ☆`3,704`
*   Cross-platform supervisor [immortal/immortal (⭐844)](https://github.com/immortal/immortal) ☆`844`
*   Delve is a debugger for the Go programming language. [derekparker/delve (⭐660)](https://github.com/derekparker/delve) ☆`660`
*   Transpile C to Go [gotranspile/cxgo (⭐400)](https://github.com/gotranspile/cxgo) ☆`400`

<a id="utilities--uuid"></a>
**UUID**

*   ULID implementation [oklog/ulid (⭐5.1k)](https://github.com/oklog/ulid) ☆`5,050`
*   UUID library for Go [gofrs/uuid (⭐1.8k)](https://github.com/gofrs/uuid) ☆`1,814`
*   Sonyflake-based ID generator [osamingo/indigo (⭐111)](https://github.com/osamingo/indigo) ☆`111`
*   Fast cryptographically safe Guid generator for Go [sdrapkin/guid (⭐75)](https://github.com/sdrapkin/guid) ☆`75`
*   Fast, dependable universally unique ids [twharmon/gouid (⭐25)](https://github.com/twharmon/gouid) ☆`25`

## Version Control & Packages

<a id="version-control--packages--git-apis"></a>
**Git APIs**

*   Go library for accessing the GitHub v3 API [google/go-github (⭐11k)](https://github.com/google/go-github) ☆`11,358`
*   GitHub GraphQL API v4 client [shurcooL/githubv4 (⭐1.2k)](https://github.com/shurcooL/githubv4) ☆`1,205`
*   Access GitHub trending repositories [andygrunwald/go-trending (⭐146)](https://github.com/andygrunwald/go-trending) ☆`146`
*   Go client/library for Gerrit Code Review [andygrunwald/go-gerrit (⭐106)](https://github.com/andygrunwald/go-gerrit) ☆`106`

<a id="version-control--packages--package-management"></a>
**Package Management**

*   SBOM generator for containers [anchore/syft (⭐10k)](https://github.com/anchore/syft) ☆`10,045`
*   A Go module datastore and proxy [gomods/athens (⭐4.8k)](https://github.com/gomods/athens) ☆`4,836`
*   Update, export, and migrate binaries from $GOBIN [nao1215/gup (⭐631)](https://github.com/nao1215/gup) ☆`637`
*   An independent package manager for compiled binaries. [marwanhawari/stew (⭐362)](https://github.com/marwanhawari/stew) ☆`365`
*   TUI for Go dependency updates [chaindead/modup (⭐65)](https://github.com/chaindead/modup) ☆`65`

<a id="version-control--packages--version-control"></a>
**Version Control**

*   Pure Go Git implementation [go-git/go-git (⭐7.9k)](https://github.com/go-git/go-git) ☆`7,876`
*   Changelog generator from Git [antham/chyle (⭐165)](https://github.com/antham/chyle) ☆`165`
*   Per-repo shared Git hooks [gabyx/Githooks (⭐133)](https://github.com/gabyx/Githooks) ☆`134`
*   Enforce git message commit consistency [antham/gommit (⭐115)](https://github.com/antham/gommit) ☆`115`
*   Manipulate and inspect VCS repositories in Go [sourcegraph/go-vcs (⭐82)](https://github.com/sourcegraph/go-vcs) ☆`82`
*   Universal VCS client library [jfrog/froggit-go (⭐54)](https://github.com/jfrog/froggit-go) ☆`54`
*   Useful set of tools which helps to manage git tags [kazhuravlev/git-tools (⭐34)](https://github.com/kazhuravlev/git-tools) ☆`33`

## Web Development

<a id="web-development--microservices"></a>
**Microservices**

*   Microservices framework with CLI tools [zeromicro/go-zero (⭐33k)](https://github.com/zeromicro/go-zero) ☆`33,461`
*   Your ultimate Go microservices framework for the cloud-native era. [go-kratos/kratos (⭐26k)](https://github.com/go-kratos/kratos) ☆`26,054`
*   A framework for agents, tools and services [micro/go-micro (⭐23k)](https://github.com/micro/go-micro) ☆`23,074`
*   Feature-rich RPC framework [smallnest/rpcx (⭐8.3k)](https://github.com/smallnest/rpcx) ☆`8,314`
*   High-performance Go RPC framework [cloudwego/kitex (⭐8.1k)](https://github.com/cloudwego/kitex) ☆`8,082`
*   Code generation framework for Go [go-dev-frame/sponge (⭐2.9k)](https://github.com/go-dev-frame/sponge) ☆`2,862`
*   A Go framework for the API or Microservice [go-eagle/eagle (⭐2.4k)](https://github.com/go-eagle/eagle) ☆`2,417`
*   A pluggable, high-performance RPC framework written in golang [trpc-group/trpc-go (⭐1.2k)](https://github.com/trpc-group/trpc-go) ☆`1,231`
*   OpenAPI 3 and gRPC microservices framework [unionj-cloud/go-doudou (⭐1.2k)](https://github.com/unionj-cloud/go-doudou) ☆`1,171`
*   A Go distributed systems development framework [gmsec/micro (⭐27)](https://github.com/gmsec/micro) ☆`27`

<a id="web-development--middlewares"></a>
**Middlewares**

*   Idiomatic HTTP Middleware for Golang [urfave/negroni (⭐7.5k)](https://github.com/urfave/negroni) ☆`7,526`
*   Go minifiers for web formats [tdewolff/minify (⭐4.2k)](https://github.com/tdewolff/minify) ☆`4,163`
*   Go net/http configurable handler to handle CORS requests [rs/cors (⭐2.9k)](https://github.com/rs/cors) ☆`2,902`
*   Simple middleware to rate-limit HTTP requests. [didip/tollbooth (⭐2.8k)](https://github.com/didip/tollbooth) ☆`2,850`
*   Render JSON, XML, HTML, binary [unrolled/render (⭐2k)](https://github.com/unrolled/render) ☆`1,999`
*   Go fault injection library [lingrino/go-fault (⭐556)](https://github.com/lingrino/go-fault) ☆`556`
*   Perhaps the best CORS middleware library for Go [jub0bs/cors (⭐227)](https://github.com/jub0bs/cors) ☆`228`
*   Middlewares for Echo framework [faabiosr/echo-middleware (⭐16)](https://github.com/faabiosr/echo-middleware) ☆`16`

<a id="web-development--routers"></a>
**Routers**

*   Lightweight idiomatic HTTP router [go-chi/chi (⭐23k)](https://github.com/go-chi/chi) ☆`23,358`
*   A lightning fast HTTP router [gowww/router (⭐185)](https://github.com/gowww/router) ☆`185`
*   Bxog is a simple and fast HTTP router for Go (HTTP request multiplexer). [claygod/Bxog (⭐104)](https://github.com/claygod/Bxog) ☆`104`
*   A golang http router based on trie tree. [bmf-san/goblin (⭐82)](https://github.com/bmf-san/goblin) ☆`82`
*   Simple HTTP router for Go [ngamux/ngamux (⭐71)](https://github.com/ngamux/ngamux) ☆`71`
*   Golang http router with elegance, speed, and flexibility [muir/nchi (⭐19)](https://github.com/muir/nchi) ☆`19`

<a id="web-development--template-engines"></a>
**Template Engines**

*   A language for writing HTML user interfaces in Go. [a-h/templ (⭐11k)](https://github.com/a-h/templ) ☆`10,623`
*   Fast template engine for Go [valyala/quicktemplate (⭐3.3k)](https://github.com/valyala/quicktemplate) ☆`3,327`
*   Create PDFs with Bootstrap grid [johnfercher/maroto (⭐2.8k)](https://github.com/johnfercher/maroto) ☆`2,791`
*   Jet template engine [CloudyKit/jet (⭐1.4k)](https://github.com/CloudyKit/jet) ☆`1,410`
*   A Liquid template engine in Go [osteele/liquid (⭐360)](https://github.com/osteele/liquid) ☆`363`
*   Template functions for Go [go-sprout/sprout (⭐232)](https://github.com/go-sprout/sprout) ☆`233`
*   Template engine with Go code output [goradd/got (⭐38)](https://github.com/goradd/got) ☆`38`

<a id="web-development--web-frameworks"></a>
**Web Frameworks**

*   High-performance HTTP framework [gin-gonic/gin (⭐90k)](https://github.com/gin-gonic/gin) ☆`89,774`
*   Express inspired web framework written in Go [gofiber/fiber (⭐40k)](https://github.com/gofiber/fiber) ☆`40,481`
*   High-performance web framework [beego/beego (⭐32k)](https://github.com/beego/beego) ☆`32,484`
*   High performance, minimalist Go web framework [labstack/echo (⭐33k)](https://github.com/labstack/echo) ☆`32,964`
*   Microservice framework for Go [gofr-dev/gofr (⭐21k)](https://github.com/gofr-dev/gofr) ☆`20,761`
*   Powerful full-stack framework [gogf/gf (⭐13k)](https://github.com/gogf/gf) ☆`13,330`
*   High-performance HTTP framework [cloudwego/hertz (⭐7.4k)](https://github.com/cloudwego/hertz) ☆`7,417`
*   Design-first API framework [goadesign/goa (⭐6.1k)](https://github.com/goadesign/goa) ☆`6,123`
*   Go Implementation For Apache Dubbo . [apache/dubbo-go (⭐5k)](https://github.com/apache/dubbo-go) ☆`5,001`
*   The full-featured Golang Development Framework skeleton [goravel/goravel (⭐4.9k)](https://github.com/goravel/goravel) ☆`4,992`
*   Huma REST/HTTP API Framework for Golang with OpenAPI 3.1 [danielgtaylor/huma (⭐4.6k)](https://github.com/danielgtaylor/huma) ☆`4,599`
*   Modern Confluence alternative [documize/community (⭐2.4k)](https://github.com/documize/community) ☆`2,420`
*   UI components for Templ [axadrn/shadcn-templ (⭐1.8k)](https://github.com/axadrn/shadcn-templ) ☆`1,815`
*   Web framework with OpenAPI 3 [go-fuego/fuego (⭐1.8k)](https://github.com/go-fuego/fuego) ☆`1,783`
*   The enterprise REST API framework [go-goyave/goyave (⭐1.8k)](https://github.com/go-goyave/goyave) ☆`1,788`
*   Micro web framework on fasthttp [savsgio/atreugo (⭐1.3k)](https://github.com/savsgio/atreugo) ☆`1,302`
*   Modular framework for Go apps [ankorstore/yokai (⭐839)](https://github.com/ankorstore/yokai) ☆`838`
*   Workflow-as-code orchestration [indeedeng/iwf (⭐663)](https://github.com/indeedeng/iwf) ☆`666`
*   Flexible Go web framework [i-love-flamingo/flamingo-commerce (⭐596)](https://github.com/i-love-flamingo/flamingo-commerce) ☆`596`
*   Flexible Go web framework [i-love-flamingo/flamingo (⭐563)](https://github.com/i-love-flamingo/flamingo) ☆`562`
*   All-in-One Backend as a Service with Headless CMS Power [fastschema/fastschema (⭐574)](https://github.com/fastschema/fastschema) ☆`576`
*   The web framework for Golang [uadmin/uadmin (⭐356)](https://github.com/uadmin/uadmin) ☆`357`
*   Gin auto binding, grpc and annotated route [xxjwxc/ginrpc (⭐303)](https://github.com/xxjwxc/ginrpc) ☆`303`
*   High-performance CLI and web apps [hidevopsio/hiboot (⭐179)](https://github.com/hidevopsio/hiboot) ☆`179`
*   Cloud-native microservice framework [beatlabs/patron (⭐127)](https://github.com/beatlabs/patron) ☆`127`
*   Lightweight DI framework [gone-io/gone (⭐131)](https://github.com/gone-io/gone) ☆`130`
*   Simple microservice framework [claygod/microservice (⭐123)](https://github.com/claygod/microservice) ☆`123`
*   Simple and fast web framework [gookit/rux (⭐101)](https://github.com/gookit/rux) ☆`101`
*   Web framework on html/template [yaitoo/xun (⭐93)](https://github.com/yaitoo/xun) ☆`93`
*   A very simple CSS parser, written in Go [napsy/go-css (⭐95)](https://github.com/napsy/go-css) ☆`95`
*   API framework written in Golang. [abemedia/go-don (⭐59)](https://github.com/abemedia/go-don) ☆`59`
*   Laravel inspired web framework written in Go [JiveGroup/gFly (⭐50)](https://github.com/JiveGroup/gFly) ☆`50`
*   API Framework supporting REST and RPC. [clubpay/ronykit (⭐38)](https://github.com/clubpay/ronykit) ☆`38`
*   GRPC + HTTP/2 production framework [SaiNageswarS/go-api-boot (⭐35)](https://github.com/SaiNageswarS/go-api-boot) ☆`35`

<a id="web-development--webassembly"></a>
**WebAssembly**

*   Go compiler for microcontrollers [tinygo-org/tinygo (⭐18k)](https://github.com/tinygo-org/tinygo) ☆`18,218`
*   Run WASM tests inside your browser [agnivade/wasmbrowsertest (⭐213)](https://github.com/agnivade/wasmbrowsertest) ☆`213`
*   Extism Go SDK - easily run WebAssembly modules in your Go applications [extism/go-sdk (⭐187)](https://github.com/extism/go-sdk) ☆`187`

## Workflow & Scheduling

<a id="workflow--scheduling--job-scheduler"></a>
**Job Scheduler**

*   Background tasks, AI agents, and durable workflows [hatchet-dev/hatchet (⭐8.4k)](https://github.com/hatchet-dev/hatchet) ☆`8,418`
*   Easy and fluent Go cron scheduling [go-co-op/gocron (⭐7.2k)](https://github.com/go-co-op/gocron) ☆`7,204`
*   Minimalist and zero-dependency scheduling library for Go [reugn/go-quartz (⭐2k)](https://github.com/reugn/go-quartz) ☆`2,019`
*   Lightweight cron expression parser [adhocore/gronx (⭐514)](https://github.com/adhocore/gronx) ☆`515`
*   Simple but powerful DAG scheduler and dashboard [fieldryand/goflow (⭐484)](https://github.com/fieldryand/goflow) ☆`484`
*   In-process task scheduler [madflojo/tasks (⭐334)](https://github.com/madflojo/tasks) ☆`335`
*   Cheek: a pico-sized declarative job scheduler [bart6114/cheek (⭐201)](https://github.com/bart6114/cheek) ☆`202`
*   Golang job scheduler [deepaksinghvi/cdule (⭐61)](https://github.com/deepaksinghvi/cdule) ☆`61`
*   Task dependencies, timeouts, and cron expressions [pardnchiu/go-scheduler (⭐37)](https://github.com/pardnchiu/go-scheduler) ☆`37`
*   A job scheduler for Go with the ability to fast-forward time. [romshark/sched (⭐30)](https://github.com/romshark/sched) ☆`30`

<a id="workflow--scheduling--workflow-frameworks"></a>
**Workflow Frameworks**

*   Temporal service [temporalio/temporal (⭐25k)](https://github.com/temporalio/temporal) ☆`25,004`
*   Workflow Engine for Kubernetes [argoproj/argo-workflows (⭐17k)](https://github.com/argoproj/argo-workflows) ☆`17,152`
*   Fancy stream processing made operationally mundane [redpanda-data/connect (⭐8.8k)](https://github.com/redpanda-data/connect) ☆`8,824`
*   Workflow engine with Web UI [dagucloud/dagu (⭐4.8k)](https://github.com/dagucloud/dagu) ☆`4,805`
*   ETL streaming parser for Go [jf-tech/omniparser (⭐1.1k)](https://github.com/jf-tech/omniparser) ☆`1,084`
*   Task-parallel programming library [noneback/go-taskflow (⭐643)](https://github.com/noneback/go-taskflow) ☆`646`
*   Cadence workflow client for Go [cadence-workflow/cadence-go-client (⭐381)](https://github.com/cadence-workflow/cadence-go-client) ☆`381`
*   Type-safe workflow orchestration [luno/workflow (⭐265)](https://github.com/luno/workflow) ☆`265`

***

## 🏆 Top 100 by Stars

> The most starred projects in this list, sorted by GitHub stars.

1.  Runs open models on your machine, or through its cloud [ollama/ollama (⭐188k)](https://github.com/ollama/ollama) ☆`189,879`
2.  Production-Grade Container Scheduling and Management [kubernetes/kubernetes (⭐129k)](https://github.com/kubernetes/kubernetes) ☆`128,952`
3.  Reverse proxy for a server behind NAT [fatedier/frp (⭐111k)](https://github.com/fatedier/frp) ☆`111,154`
4.  Open Source Continuous File Synchronization [syncthing/syncthing (⭐91k)](https://github.com/syncthing/syncthing) ☆`91,626`
5.  The world’s fastest framework for building websites. [gohugoio/hugo (⭐91k)](https://github.com/gohugoio/hugo) ☆`90,686`
6.  High-performance HTTP framework [gin-gonic/gin (⭐90k)](https://github.com/gin-gonic/gin) ☆`89,774`
7.  Command-line fuzzy finder [junegunn/fzf (⭐85k)](https://github.com/junegunn/fzf) ☆`85,011`
8.  Simple terminal UI for git commands [jesseduffield/lazygit (⭐84k)](https://github.com/jesseduffield/lazygit) ☆`84,444`
9.  Multi-platform web server with HTTPS [caddyserver/caddy (⭐80k)](https://github.com/caddyserver/caddy) ☆`80,194`
10. Dashboards for metrics, logs, and traces [grafana/grafana (⭐78k)](https://github.com/grafana/grafana) ☆`78,589`
11. Run your GitHub Actions locally [nektos/act (⭐73k)](https://github.com/nektos/act) ☆`72,915`
12. Container ecosystem components [moby/moby (⭐72k)](https://github.com/moby/moby) ☆`72,381`
13. The Prometheus monitoring system and time series database. [prometheus/prometheus (⭐68k)](https://github.com/prometheus/prometheus) ☆`68,511`
14. The Cloud Native Application Proxy [traefik/traefik (⭐66k)](https://github.com/traefik/traefik) ☆`66,086`
15. Syncs files with cloud storage [rclone/rclone (⭐62k)](https://github.com/rclone/rclone) ☆`61,695`
16. Self-hosted Git service [go-gitea/gitea (⭐60k)](https://github.com/go-gitea/gitea) ☆`59,587`
17. Standard Go project layout [golang-standards/project-layout (⭐57k)](https://github.com/golang-standards/project-layout) ☆`56,759`
18. Explore Docker image layers [wagoodman/dive (⭐55k)](https://github.com/wagoodman/dive) ☆`54,805`
19. The lazier way to manage everything docker [jesseduffield/lazydocker (⭐54k)](https://github.com/jesseduffield/lazydocker) ☆`53,623`
20. Distributed key-value store [etcd-io/etcd (⭐53k)](https://github.com/etcd-io/etcd) ☆`52,710`
21. Go implementation of the Ethereum protocol [ethereum/go-ethereum (⭐51k)](https://github.com/ethereum/go-ethereum) ☆`51,506`
22. Runs open models for chat, images, and speech on your machines [mudler/LocalAI (⭐51k)](https://github.com/mudler/LocalAI) ☆`50,799`
23. GitHub’s official command line tool [cli/cli (⭐48k)](https://github.com/cli/cli) ☆`47,641`
24. Cloud-native vector database [milvus-io/milvus (⭐47k)](https://github.com/milvus-io/milvus) ☆`46,851`
25. Self-hosted control server for Tailscale [juanfont/headscale (⭐47k)](https://github.com/juanfont/headscale) ☆`46,761`
26. A powerful little TUI framework [charmbracelet/bubbletea (⭐46k)](https://github.com/charmbracelet/bubbletea) ☆`46,121`
27. A Commander for modern Go CLI interactions [spf13/cobra (⭐45k)](https://github.com/spf13/cobra) ☆`45,012`
28. Easily and securely send things from one computer to another [schollz/croc (⭐41k)](https://github.com/schollz/croc) ☆`41,148`
29. Cloud-native distributed SQL DB [pingcap/tidb (⭐41k)](https://github.com/pingcap/tidb) ☆`40,817`
30. The easiest, most secure way to use WireGuard and 2FA. [tailscale/tailscale (⭐40k)](https://github.com/tailscale/tailscale) ☆`40,725`
31. Express inspired web framework written in Go [gofiber/fiber (⭐40k)](https://github.com/gofiber/fiber) ☆`40,481`
32. Finds vulnerabilities and secrets in images and repos [aquasecurity/trivy (⭐40k)](https://github.com/aquasecurity/trivy) ☆`40,140`
33. The fantastic ORM library for Golang, aims to be developer friendly [go-gorm/gorm (⭐40k)](https://github.com/go-gorm/gorm) ☆`40,020`
34. End-to-end developer platform [harness/harness (⭐39k)](https://github.com/harness/harness) ☆`39,072`
35. Connect, secure, control, and observe services. [istio/istio (⭐39k)](https://github.com/istio/istio) ☆`38,577`
36. Fast, secure backup program [restic/restic (⭐38k)](https://github.com/restic/restic) ☆`37,875`
37. Fast distributed storage for blobs [seaweedfs/seaweedfs (⭐36k)](https://github.com/seaweedfs/seaweedfs) ☆`36,519`
38. Kubernetes CLI To Manage Your Clusters In Style! [derailed/k9s (⭐35k)](https://github.com/derailed/k9s) ☆`35,294`
39. Lightweight Kubernetes [k3s-io/k3s (⭐35k)](https://github.com/k3s-io/k3s) ☆`34,750`
40. Microservices framework with CLI tools [zeromicro/go-zero (⭐33k)](https://github.com/zeromicro/go-zero) ☆`33,461`
41. High performance, minimalist Go web framework [labstack/echo (⭐33k)](https://github.com/labstack/echo) ☆`32,964`
42. Cloud native distributed SQL database [cockroachdb/cockroach (⭐33k)](https://github.com/cockroachdb/cockroach) ☆`32,665`
43. A modern load testing tool, using Go and JavaScript [grafana/k6 (⭐32k)](https://github.com/grafana/k6) ☆`32,525`
44. High-performance web framework [beego/beego (⭐32k)](https://github.com/beego/beego) ☆`32,484`
45. Run Kubernetes locally [kubernetes/minikube (⭐32k)](https://github.com/kubernetes/minikube) ☆`32,300`
46. Container runtimes on macOS (and Linux) with minimal setup [abiosoft/colima (⭐32k)](https://github.com/abiosoft/colima) ☆`32,011`
47. Scalable datastore for metrics, events, and real-time analytics [influxdata/influxdb (⭐32k)](https://github.com/influxdata/influxdb) ☆`31,857`
48. Mesh network across machines you control [netbirdio/netbird (⭐32k)](https://github.com/netbirdio/netbird) ☆`31,696`
49. The Kubernetes Package Manager [helm/helm (⭐31k)](https://github.com/helm/helm) ☆`30,825`
50. Go configuration with fangs [spf13/viper (⭐31k)](https://github.com/spf13/viper) ☆`30,656`
51. Container registry with access control and scanning [goharbor/harbor (⭐30k)](https://github.com/goharbor/harbor) ☆`30,154`
52. Like Prometheus, but for logs. [grafana/loki (⭐29k)](https://github.com/grafana/loki) ☆`29,638`
53. Cross platform GUI toolkit in Go inspired by Material Design [fyne-io/fyne (⭐29k)](https://github.com/fyne-io/fyne) ☆`28,910`
54. Assertions and mocks for testing [stretchr/testify (⭐26k)](https://github.com/stretchr/testify) ☆`26,264`
55. Your ultimate Go microservices framework for the cloud-native era. [go-kratos/kratos (⭐26k)](https://github.com/go-kratos/kratos) ☆`26,054`
56. Pulumi - Infrastructure as Code in any programming language [pulumi/pulumi (⭐26k)](https://github.com/pulumi/pulumi) ☆`25,991`
57. EBPF-based Networking, Security, and Observability [cilium/cilium (⭐26k)](https://github.com/cilium/cilium) ☆`25,991`
58. Structured, pluggable logging for Go. [sirupsen/logrus (⭐26k)](https://github.com/sirupsen/logrus) ☆`25,776`
59. Web scraping framework for Go [gocolly/colly (⭐26k)](https://github.com/gocolly/colly) ☆`25,612`
60. HTTP load testing tool and library. It's over 9000! [tsenart/vegeta (⭐25k)](https://github.com/tsenart/vegeta) ☆`25,265`
61. Dolt – Git for Data [dolthub/dolt (⭐25k)](https://github.com/dolthub/dolt) ☆`25,104`
62. Temporal service [temporalio/temporal (⭐25k)](https://github.com/temporalio/temporal) ☆`25,004`
63. Delve is a debugger for the Go programming language. [go-delve/delve (⭐25k)](https://github.com/go-delve/delve) ☆`24,989`
64. Simple encryption tool [FiloSottile/age (⭐24k)](https://github.com/FiloSottile/age) ☆`24,909`
65. A tool for glamorous shell scripts [charmbracelet/gum (⭐25k)](https://github.com/charmbracelet/gum) ☆`24,862`
66. Declarative Continuous Deployment for Kubernetes [argoproj/argo-cd (⭐25k)](https://github.com/argoproj/argo-cd) ☆`24,793`
67. Fast structured logging [uber-go/zap (⭐25k)](https://github.com/uber-go/zap) ☆`24,706`
68. Fast CLI framework for Go [urfave/cli (⭐24k)](https://github.com/urfave/cli) ☆`24,333`
69. Live reload for Go apps [air-verse/air (⭐24k)](https://github.com/air-verse/air) ☆`24,175`
70. Fast HTTP package for Go [valyala/fasthttp (⭐24k)](https://github.com/valyala/fasthttp) ☆`23,531`
71. Distributed tracing platform [jaegertracing/jaeger (⭐23k)](https://github.com/jaegertracing/jaeger) ☆`23,499`
72. Lightweight idiomatic HTTP router [go-chi/chi (⭐23k)](https://github.com/go-chi/chi) ☆`23,358`
73. The Go language implementation of gRPC. HTTP/2 based RPC [grpc/grpc-go (⭐23k)](https://github.com/grpc/grpc-go) ☆`23,139`
74. A framework for agents, tools and services [micro/go-micro (⭐23k)](https://github.com/micro/go-micro) ☆`23,074`
75. Linux virtual machines, with a focus on running containers [lima-vm/lima (⭐23k)](https://github.com/lima-vm/lima) ☆`22,621`
76. Redis Go client [redis/go-redis (⭐22k)](https://github.com/redis/go-redis) ☆`22,298`
77. High-performance graph database for real-time use cases [dgraph-io/dgraph (⭐22k)](https://github.com/dgraph-io/dgraph) ☆`21,856`
78. An open and reliable container runtime [containerd/containerd (⭐22k)](https://github.com/containerd/containerd) ☆`21,582`
79. Lodash-style utilities for Go [samber/lo (⭐21k)](https://github.com/samber/lo) ☆`21,454`
80. Database clustering for MySQL [vitessio/vitess (⭐21k)](https://github.com/vitessio/vitess) ☆`21,449`
81. High-performance NATS message server [nats-io/nats-server (⭐21k)](https://github.com/nats-io/nats-server) ☆`21,419`
82. Access gateway for servers, Kubernetes, and databases [gravitational/teleport (⭐21k)](https://github.com/gravitational/teleport) ☆`21,184`
83. Excel XLSX library for Go [qax-os/excelize (⭐21k)](https://github.com/qax-os/excelize) ☆`21,173`
84. Microservice framework for Go [gofr-dev/gofr (⭐21k)](https://github.com/gofr-dev/gofr) ☆`20,761`
85. Terminal JSON viewer & processor [antonmedv/fx (⭐21k)](https://github.com/antonmedv/fx) ☆`20,738`
86. Authorization library for Go [apache/casbin (⭐21k)](https://github.com/apache/casbin) ☆`20,546`
87. Struct and field validation for Go [go-playground/validator (⭐20k)](https://github.com/go-playground/validator) ☆`20,251`
88. API testing with auto mocks [keploy/keploy (⭐20k)](https://github.com/keploy/keploy) ☆`20,185`
89. Fast linters runner for Go [golangci/golangci-lint (⭐20k)](https://github.com/golangci/golangci-lint) ☆`19,591`
90. Reports resource use of running containers [google/cadvisor (⭐20k)](https://github.com/google/cadvisor) ☆`19,582`
91. Database migrations. CLI and Golang library. [golang-migrate/migrate (⭐19k)](https://github.com/golang-migrate/migrate) ☆`19,251`
92. Generate type-safe code from SQL [sqlc-dev/sqlc (⭐19k)](https://github.com/sqlc-dev/sqlc) ☆`18,656`
93. Overlay network for hosts you control [slackhq/nebula (⭐19k)](https://github.com/slackhq/nebula) ☆`18,618`
94. Fast time series database and monitoring [VictoriaMetrics/VictoriaMetrics (⭐18k)](https://github.com/VictoriaMetrics/VictoriaMetrics) ☆`18,412`
95. Go compiler for microcontrollers [tinygo-org/tinygo (⭐18k)](https://github.com/tinygo-org/tinygo) ☆`18,218`
96. Lightweight distributed SQLite [rqlite/rqlite (⭐18k)](https://github.com/rqlite/rqlite) ☆`18,007`
97. Collects metrics, logs, and events [influxdata/telegraf (⭐18k)](https://github.com/influxdata/telegraf) ☆`17,951`
98. Serves OAuth 2.0 and OpenID Connect, and uses your login app [ory/hydra (⭐18k)](https://github.com/ory/hydra) ☆`17,715`
99. An entity framework for Go [ent/ent (⭐17k)](https://github.com/ent/ent) ☆`17,252`
100.    IPFS daemon with CLI, HTTP gateway, and RPC [ipfs/kubo (⭐17k)](https://github.com/ipfs/kubo) ☆`17,203`

***

## 🌱 2 rising

> Updated in the last two months, and still under the star threshold. Newest first.

1.  Filesystem mocks for Go tests, with errors and latency [balinomad/go-mockfs (⭐9)](https://github.com/balinomad/go-mockfs) ☆`9`
2.  Fast IPv4/IPv6 set operations with arbitrary masks [yanet-platform/xnetip (⭐1)](https://github.com/yanet-platform/xnetip) ☆`1`

## Gophers

*   [MariaLetta/free-gophers-pack (⭐4k)](https://github.com/MariaLetta/free-gophers-pack) — This pack of 100+ gopher pictures and elements
*   [keygx/Go-gopher-Vector (⭐77)](https://github.com/keygx/Go-gopher-Vector) — Go gopher Vector Data (.ai, .svg)
*   [ashleymcnamara/gophers (⭐3.1k)](https://github.com/ashleymcnamara/gophers) — Gopher Artwork by Ashley McNamara
*   [sillecelik/go-gopher (⭐164)](https://github.com/sillecelik/go-gopher) — The Go Gopher Amigurumi Pattern
*   [GolangUA/gopher-logos (⭐142)](https://github.com/GolangUA/gopher-logos) — adorable gopher logos
*   [egonelbre/gophers (⭐3.9k)](https://github.com/egonelbre/gophers) — gophers artwork
*   [scraly/gophers (⭐36)](https://github.com/scraly/gophers) — Gopher artwork (Golang mascot)

## Related

*   [awesome-mcp (⭐34)](https://github.com/abordage/awesome-mcp) - MCP servers, clients, and frameworks worth wiring up

## Contributing

Please see [CONTRIBUTING](https://github.com/abordage/awesome-go/blob/main/README.md/.github/CONTRIBUTING.md) for details.

## Feedback

Found something wrong? Open an issue or submit a pull request — contributions are welcome!

## Credits

*   [avelino/awesome-go (⭐196k)](https://github.com/avelino/awesome-go)
*   [All Contributors (⭐6)](https://github.com/abordage/awesome-go/graphs/contributors)

## License

The MIT License (MIT). Please see [License File](https://github.com/abordage/awesome-go/blob/main/README.md/LICENSE) for more information.

