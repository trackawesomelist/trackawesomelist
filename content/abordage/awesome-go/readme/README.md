# Awesome Go Overview

Structured collection of Go frameworks, libraries, tools, and resources. Automatically maintained and up-to-date with metadata, filtering, and comprehensive categorization.

[🏠 Home](/README.md) · [🔥 Feed](https://www.trackawesomelist.com/abordage/awesome-go/rss.xml) · [📮 Subscribe](https://trackawesomelist.us17.list-manage.com/subscribe?u=d2f0117aa829c83a63ec63c2f&id=36a103854c) · [❤️  Sponsor](https://github.com/sponsors/theowenyoung) · [😺 abordage/awesome-go](https://github.com/abordage/awesome-go) · ⭐ 8 · 🏷️ Programming Languages

[ [Daily](/content/abordage/awesome-go/README.md) / [Weekly](/content/abordage/awesome-go/week/README.md) / Overview ]

---

# Awesome Go

![Awesome](https://raw.githubusercontent.com/abordage/schemas/main/badges/awesome.svg)
[![Last update](https://img.shields.io/github/last-commit/abordage/awesome-go?label=last%20update)](https://github.com/abordage/awesome-go/blob/main/README.md/README.md)
![Repositories](https://img.shields.io/badge/repositories-1,122-06b6d4)
[![Contributors](https://img.shields.io/github/contributors/abordage/awesome-go?color=blue)](https://github.com/abordage/awesome-go/graphs/contributors)
![Total Stars](https://img.shields.io/badge/total%20stars-6,557,898-gold)
[![License](https://img.shields.io/github/license/abordage/awesome-go)](https://github.com/abordage/awesome-go/blob/main/README.md/LICENSE)

**Automated. Curated. Ranked.**

Go libraries, tools, and applications from the community. This awesome list is automatically maintained with daily GitHub API updates. Projects are re-ranked daily based on current activity metrics.

The list selects live projects by topic and activity. Repository code, dependencies, and behavior are not checked for security or vulnerabilities. Evaluate a project yourself before installing or connecting it.

**Daily process:** Merge community PRs -> Scan repos -> Filter stale projects -> Recalculate scores -> Rebuild list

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

*   Calls the OpenAI API, including chat, images, and audio [sashabaranov/go-openai (⭐11k)](https://github.com/sashabaranov/go-openai) ☆`10,814`
*   Calls the wit.ai HTTP API [wit-ai/wit-go (⭐170)](https://github.com/wit-ai/wit-go) ☆`170`

<a id="ai--machine-learning--artificial-intelligence"></a>
**Artificial Intelligence**

*   Runs open models on your machine, or through its cloud [ollama/ollama (⭐192k)](https://github.com/ollama/ollama) ☆`192,072`
*   Runs open models for chat, images, and speech on your machines [mudler/LocalAI (⭐51k)](https://github.com/mudler/LocalAI) ☆`51,256`
*   Routes one OpenAI-style API to many model providers [maximhq/bifrost (⭐11k)](https://github.com/maximhq/bifrost) ☆`10,792`
*   Builds LLM apps in Go from chains, tools, and models [tmc/langchaingo (⭐9.8k)](https://github.com/tmc/langchaingo) ☆`9,837`
*   Stores embeddings in the process, with no separate database [philippgille/chromem-go (⭐1.1k)](https://github.com/philippgille/chromem-go) ☆`1,081`
*   Finds and calls UTCP tools from one client [universal-tool-calling-protocol/go-utcp (⭐140)](https://github.com/universal-tool-calling-protocol/go-utcp) ☆`140`
*   Picks an Ollama server and fails over when one is down [presbrey/ollamafarm (⭐104)](https://github.com/presbrey/ollamafarm) ☆`104`
*   Self-hosted gateway for OpenAI and Anthropic compatible APIs [ai-dashboad/ai-panel (⭐53)](https://github.com/ai-dashboad/ai-panel) ☆`69`

<a id="ai--machine-learning--machine-learning"></a>
**Machine Learning**

*   Trains and runs models in Go, with GPU math [gomlx/gomlx (⭐1.7k)](https://github.com/gomlx/gomlx) ☆`1,725`
*   Classifies text with a naive Bayes model [jbrukh/bayesian (⭐815)](https://github.com/jbrukh/bayesian) ☆`815`
*   Runs ONNX transformer pipelines for text, vision, and audio [knights-analytics/hugot (⭐673)](https://github.com/knights-analytics/hugot) ☆`673`
*   Trains a small feed-forward network on the CPU [patrikeh/go-deep (⭐558)](https://github.com/patrikeh/go-deep) ☆`558`

## Audio & Video

<a id="audio--video--audio"></a>
**Audio**

*   Plays sound from memory or a stream, with no Cgo [ebitengine/oto (⭐2k)](https://github.com/ebitengine/oto) ☆`1,994`
*   Plays and records audio through PortAudio [gordonklaus/portaudio (⭐845)](https://github.com/gordonklaus/portaudio) ☆`845`
*   Plays and captures audio through miniaudio [gen2brain/malgo (⭐444)](https://github.com/gen2brain/malgo) ☆`444`
*   Reads FLAC streams, frames, and metadata [mewkiz/flac (⭐368)](https://github.com/mewkiz/flac) ☆`368`
*   Decodes MP3 frames into PCM [tosone/minimp3 (⭐135)](https://github.com/tosone/minimp3) ☆`135`

<a id="audio--video--images"></a>
**Images**

*   Calls OpenCV 4 for computer vision [hybridgroup/gocv (⭐7.5k)](https://github.com/hybridgroup/gocv) ☆`7,525`
*   Processes images in parallel, in pure Go [anthonynsimon/bild (⭐4.2k)](https://github.com/anthonynsimon/bild) ☆`4,221`
*   Resizes and transforms images through an HTTP server [cshum/imagor (⭐4.1k)](https://github.com/cshum/imagor) ☆`4,094`
*   Resizes images in front of your own storage [thoas/picfit (⭐2.3k)](https://github.com/thoas/picfit) ☆`2,343`
*   Calls ImageMagick through the MagickWand C API [gographics/imagick (⭐1.9k)](https://github.com/gographics/imagick) ☆`1,877`
*   Draws vector graphics to SVG, PDF, and raster images [tdewolff/canvas (⭐1.9k)](https://github.com/tdewolff/canvas) ☆`1,855`
*   Resizes and processes images through libvips [davidbyttow/govips (⭐1.7k)](https://github.com/davidbyttow/govips) ☆`1,689`
*   Draws a QR code from version 1 through 40 [yeqown/go-qrcode (⭐869)](https://github.com/yeqown/go-qrcode) ☆`869`
*   Encodes lossless WebP without libwebp [HugoSmits86/nativewebp (⭐463)](https://github.com/HugoSmits86/nativewebp) ☆`463`
*   Hides a file in an image and reads it back [auyer/steganography (⭐355)](https://github.com/auyer/steganography) ☆`355`
*   Encodes and decodes lossy and lossless WebP, with no cgo [kolesa-team/go-webp (⭐335)](https://github.com/kolesa-team/go-webp) ☆`337`
*   Reads and writes glTF and GLB files [qmuntal/gltf (⭐290)](https://github.com/qmuntal/gltf) ☆`290`
*   Transforms images over HTTP, including WebP and AVIF [Pixboost/transformimgs (⭐293)](https://github.com/Pixboost/transformimgs) ☆`293`
*   Draws with cairo and can use a Go image [ungerik/go-cairo (⭐153)](https://github.com/ungerik/go-cairo) ☆`153`
*   Draws GitHub-style identicon avatars [aofei/cameron (⭐131)](https://github.com/aofei/cameron) ☆`131`
*   Encodes, styles, and decodes a QR code [piglig/go-qr (⭐77)](https://github.com/piglig/go-qr) ☆`77`

<a id="audio--video--video"></a>
**Video**

*   Calls FFmpeg through Go bindings for n9.0 [asticode/go-astiav (⭐753)](https://github.com/asticode/go-astiav) ☆`756`
*   Reads and writes SRT, WebVTT, ASS, and TTML subtitles [asticode/go-astisub (⭐734)](https://github.com/asticode/go-astisub) ☆`734`
*   Parses and writes fragmented and progressive MP4 files [Eyevinn/mp4ff (⭐670)](https://github.com/Eyevinn/mp4ff) ☆`673`
*   Demuxes and muxes MPEG transport streams [asticode/go-astits (⭐619)](https://github.com/asticode/go-astits) ☆`619`
*   Plays media through libVLC [adrg/libvlc-go (⭐509)](https://github.com/adrg/libvlc-go) ☆`509`
*   Parses and writes HLS m3u8 playlists [Eyevinn/hls-m3u8 (⭐75)](https://github.com/Eyevinn/hls-m3u8) ☆`75`
*   Watches IP cameras and records when it sees a person or a car [jonoton/scout (⭐30)](https://github.com/jonoton/scout) ☆`30`
*   Parses and writes MPEG-DASH manifests [unki2aut/go-mpd (⭐32)](https://github.com/unki2aut/go-mpd) ☆`32`

## Auth

<a id="auth--authentication"></a>
**Authentication**

*   Serves OAuth 2.0 and OpenID Connect, and uses your login app [ory/hydra (⭐18k)](https://github.com/ory/hydra) ☆`17,743`
*   Signs users in through OAuth, OIDC, SAML, and LDAP [casdoor/casdoor (⭐15k)](https://github.com/casdoor/casdoor) ☆`15,205`
*   Creates and checks JSON Web Tokens [golang-jwt/jwt (⭐9.3k)](https://github.com/golang-jwt/jwt) ☆`9,291`
*   Signs a web app in through many OAuth providers [markbates/goth (⭐6.6k)](https://github.com/markbates/goth) ☆`6,633`
*   Acts as an OAuth 2.0 client [golang/oauth2 (⭐5.9k)](https://github.com/golang/oauth2) ☆`5,907`
*   Adds modular login and account features to a web app [aarondl/authboss (⭐4.2k)](https://github.com/aarondl/authboss) ☆`4,206`
*   Loads and saves HTTP session data in middleware [alexedwards/scs (⭐2.6k)](https://github.com/alexedwards/scs) ☆`2,651`
*   Signs, encrypts, and checks JOSE tokens, including JWT [lestrrat-go/jwx (⭐2.5k)](https://github.com/lestrrat-go/jwx) ☆`2,455`
*   Golang OAuth2 server library [openshift/osin (⭐1.9k)](https://github.com/openshift/osin) ☆`1,937`
*   OpenID Connect client and server [zitadel/oidc (⭐1.9k)](https://github.com/zitadel/oidc) ☆`1,943`
*   Go login handlers for authentication providers (OAuth1, OAuth2) [dghubble/gologin (⭐2k)](https://github.com/dghubble/gologin) ☆`1,960`
*   An implementation of JOSE standards (JWE, JWS, JWT) in Go [go-jose/go-jose (⭐564)](https://github.com/go-jose/go-jose) ☆`565`
*   Jeff provides the simplest way to manage web sessions in Go. [abraithwaite/jeff (⭐270)](https://github.com/abraithwaite/jeff) ☆`270`
*   Goiabada is an OAuth2 / OpenID Connect server written in Go. [leodip/goiabada (⭐207)](https://github.com/leodip/goiabada) ☆`205`
*   Straightforward HTTP session management [jellydator/sessionup (⭐131)](https://github.com/jellydator/sessionup) ☆`131`
*   Encrypted API tokens [essentialkaos/branca (⭐100)](https://github.com/essentialkaos/branca) ☆`100`
*   Simple JWT Golang [brianvoe/sjwt (⭐123)](https://github.com/brianvoe/sjwt) ☆`123`
*   Cookiestxt implement parser of cookies txt format [mengzhuo/cookiestxt (⭐23)](https://github.com/mengzhuo/cookiestxt) ☆`23`

<a id="auth--authorization"></a>
**Authorization**

*   Authorization library for Go [apache/casbin (⭐21k)](https://github.com/apache/casbin) ☆`20,571`
*   Fine-grained authorization server [openfga/openfga (⭐6.3k)](https://github.com/openfga/openfga) ☆`6,356`
*   Customizable permission server [ory/keto (⭐5.4k)](https://github.com/ory/keto) ☆`5,430`
*   Open core authorization layer [cerbos/cerbos (⭐4.7k)](https://github.com/cerbos/cerbos) ☆`4,703`

## Bots & Chat

<a id="bots--chat--bot-frameworks"></a>
**Bot Frameworks**

*   Telebot is a Telegram bot framework in Go. [tucnak/telebot (⭐4.7k)](https://github.com/tucnak/telebot) ☆`4,654`
*   Telegram Bot API Go framework [go-telegram/bot (⭐1.9k)](https://github.com/go-telegram/bot) ☆`1,911`
*   Telegram Bot API library for Go [mymmrac/telego (⭐1.1k)](https://github.com/mymmrac/telego) ☆`1,087`
*   A Golang library and framework for the Discord API. [diamondburned/arikawa (⭐614)](https://github.com/diamondburned/arikawa) ☆`614`
*   An elegant and concurrent library for the Telegram bot API in Go. [NicoNex/echotron (⭐447)](https://github.com/NicoNex/echotron) ☆`447`
*   Go irc client for twitch.tv [gempir/go-twitch-irc (⭐404)](https://github.com/gempir/go-twitch-irc) ☆`404`
*   Slack bot for Jenkins, Jira, PRs [innogames/slack-bot (⭐210)](https://github.com/innogames/slack-bot) ☆`210`
*   Telegram Bot API client [mr-linch/go-tg (⭐138)](https://github.com/mr-linch/go-tg) ☆`138`
*   Client lib for Telegram bot api [onrik/micha (⭐35)](https://github.com/onrik/micha) ☆`35`

<a id="bots--chat--chat-apis"></a>
**Chat APIs**

*   (Golang) Go bindings for Discord [bwmarrin/discordgo (⭐6k)](https://github.com/bwmarrin/discordgo) ☆`6,002`
*   Slack API in Go [slack-go/slack (⭐5k)](https://github.com/slack-go/slack) ☆`4,981`
*   A Facebook Graph API SDK For Go. [huandu/facebook (⭐1.5k)](https://github.com/huandu/facebook) ☆`1,498`
*   Lark/Feishu Open API SDK [chyroc/lark (⭐477)](https://github.com/chyroc/lark) ☆`477`
*   Feishu/Lark SDK for Go [go-lark/lark (⭐248)](https://github.com/go-lark/lark) ☆`248`
*   Next-gen Discord API library [switchupcb/disgo (⭐116)](https://github.com/switchupcb/disgo) ☆`116`

## CLI & Terminal

<a id="cli--terminal--advanced-console-uis"></a>
**Advanced Console UIs**

*   A powerful little TUI framework [charmbracelet/bubbletea (⭐46k)](https://github.com/charmbracelet/bubbletea) ☆`46,382`
*   Terminal JSON viewer & processor [antonmedv/fx (⭐21k)](https://github.com/antonmedv/fx) ☆`20,759`
*   Golang terminal dashboard [gizak/termui (⭐14k)](https://github.com/gizak/termui) ☆`13,591`
*   Style definitions for nice terminal layouts [charmbracelet/lipgloss (⭐12k)](https://github.com/charmbracelet/lipgloss) ☆`12,190`
*   Minimalist Go package aimed at creating Console User Interfaces. [jroimartin/gocui (⭐11k)](https://github.com/jroimartin/gocui) ☆`10,626`
*   TUI components for Bubble Tea [charmbracelet/bubbles (⭐9.1k)](https://github.com/charmbracelet/bubbles) ☆`9,137`
*   Modern terminal output library [pterm/pterm (⭐5.6k)](https://github.com/pterm/pterm) ☆`5,579`
*   Interactive prompts for Go [c-bata/go-prompt (⭐5.5k)](https://github.com/c-bata/go-prompt) ☆`5,498`
*   Thread-safe progress bar [schollz/progressbar (⭐4.7k)](https://github.com/schollz/progressbar) ☆`4,708`
*   ASCII line graphs in terminal [guptarohit/asciigraph (⭐3.1k)](https://github.com/guptarohit/asciigraph) ☆`3,116`
*   Terminal-based dashboard [mum4k/termdash (⭐3k)](https://github.com/mum4k/termdash) ☆`3,047`
*   Terminal spinner indicators [briandowns/spinner (⭐2.5k)](https://github.com/briandowns/spinner) ☆`2,538`
*   Multi progress bar [vbauerster/mpb (⭐2.5k)](https://github.com/vbauerster/mpb) ☆`2,513`
*   Terminal color support [muesli/termenv (⭐2k)](https://github.com/muesli/termenv) ☆`2,033`
*   Terminal color rendering [gookit/color (⭐1.6k)](https://github.com/gookit/color) ☆`1,611`
*   ANSI colors for Printf [logrusorgru/aurora (⭐1.5k)](https://github.com/logrusorgru/aurora) ☆`1,493`
*   Check if terminal is TTY [mattn/go-isatty (⭐931)](https://github.com/mattn/go-isatty) ☆`931`
*   Colorable writer for Windows [mattn/go-colorable (⭐822)](https://github.com/mattn/go-colorable) ☆`822`
*   Render highly customizable boxes in the terminal [box-cli-maker/box-cli-maker (⭐672)](https://github.com/box-cli-maker/box-cli-maker) ☆`672`
*   Table component for Bubble Tea [Evertras/bubble-table (⭐575)](https://github.com/Evertras/bubble-table) ☆`575`
*   TUI application written in GO inspired by tiny-care-terminal [DMcP89/tinycare-tui (⭐22)](https://github.com/DMcP89/tinycare-tui) ☆`22`

<a id="cli--terminal--standard-cli"></a>
**Standard CLI**

*   A Commander for modern Go CLI interactions [spf13/cobra (⭐45k)](https://github.com/spf13/cobra) ☆`45,002`
*   Fast CLI framework for Go [urfave/cli (⭐24k)](https://github.com/urfave/cli) ☆`24,344`
*   Scripting shell for Go [elves/elvish (⭐6.4k)](https://github.com/elves/elvish) ☆`6,411`
*   Command-line notebook [dnote/dnote (⭐3.1k)](https://github.com/dnote/dnote) ☆`3,114`
*   POSIX/GNU-style flags [spf13/pflag (⭐2.8k)](https://github.com/spf13/pflag) ☆`2,795`
*   Command-line option parser [jessevdk/go-flags (⭐2.7k)](https://github.com/jessevdk/go-flags) ☆`2,693`
*   Struct-based argument parsing [alexflint/go-arg (⭐2.3k)](https://github.com/alexflint/go-arg) ☆`2,302`
*   Multi-shell completion binary [carapace-sh/carapace-bin (⭐2.1k)](https://github.com/carapace-sh/carapace-bin) ☆`2,057`
*   Build and run unikernels [nanovms/ops (⭐1.5k)](https://github.com/nanovms/ops) ☆`1,540`
*   Multi-shell completion library [carapace-sh/carapace (⭐1.5k)](https://github.com/carapace-sh/carapace) ☆`1,523`
*   Pure Go line editor with history, inspired by linenoise [peterh/liner (⭐1.1k)](https://github.com/peterh/liner) ☆`1,103`
*   Generate ASCII tree from Markdown [ddddddO/gtree (⭐365)](https://github.com/ddddddO/gtree) ☆`365`
*   Generate flags from structs [urfave/sflags (⭐168)](https://github.com/urfave/sflags) ☆`168`
*   Shell library with inputrc [reeflective/readline (⭐154)](https://github.com/reeflective/readline) ☆`155`
*   POSIX-compliant CLI parser [hedzr/cmdr (⭐143)](https://github.com/hedzr/cmdr) ☆`142`
*   Console library for Cobra [reeflective/console (⭐118)](https://github.com/reeflective/console) ☆`118`
*   Minimal but powerful CLI [jxskiss/mcli (⭐47)](https://github.com/jxskiss/mcli) ☆`47`
*   Readline for Go [nyaosorg/go-readline-ny (⭐38)](https://github.com/nyaosorg/go-readline-ny) ☆`38`
*   Multi-shell completion library [carapace-sh/carapace-spec (⭐37)](https://github.com/carapace-sh/carapace-spec) ☆`37`
*   Command line option parser with completion [DavidGamba/go-getoptions (⭐59)](https://github.com/DavidGamba/go-getoptions) ☆`59`
*   CLI library for Go [hashicorp/cli (⭐44)](https://github.com/hashicorp/cli) ☆`44`

## Concurrency

<a id="concurrency--actor-model"></a>
**Actor Model**

*   Ultra fast distributed actors for Go [asynkron/protoactor-go (⭐5.5k)](https://github.com/asynkron/protoactor-go) ☆`5,530`
*   Actor framework with network transparency [ergo-services/ergo (⭐4.7k)](https://github.com/ergo-services/ergo) ☆`4,717`
*   Blazingly fast and light-weight Actor engine written in Golang [anthdm/hollywood (⭐2.4k)](https://github.com/anthdm/hollywood) ☆`2,353`
*   Distributed actor framework [Tochemey/goakt (⭐398)](https://github.com/Tochemey/goakt) ☆`399`

<a id="concurrency--goroutines"></a>
**Goroutines**

*   Ants is the most powerful and reliable pooling solution for Go. [panjf2000/ants (⭐15k)](https://github.com/panjf2000/ants) ☆`14,522`
*   Resque-compatible background worker [benmanns/goworker (⭐2.8k)](https://github.com/benmanns/goworker) ☆`2,846`
*   High-performance worker pool [alitto/pond (⭐2.2k)](https://github.com/alitto/pond) ☆`2,204`
*   Channel-based concurrency toolkit [destel/rill (⭐1.9k)](https://github.com/destel/rill) ☆`1,899`
*   Actor model library [vladopajic/go-actor (⭐318)](https://github.com/vladopajic/go-actor) ☆`318`
*   Async computation package [reugn/async (⭐316)](https://github.com/reugn/async) ☆`316`
*   ThreadLocal for Go [timandy/routine (⭐292)](https://github.com/timandy/routine) ☆`292`
*   In-memory job queue [mborders/artifex (⭐215)](https://github.com/mborders/artifex) ☆`215`

<a id="concurrency--stream-processing"></a>
**Stream Processing**

*   Stream processing library [reugn/go-streams (⭐2.2k)](https://github.com/reugn/go-streams) ☆`2,177`
*   ETL toolset for Go [Breeze0806/go-etl (⭐193)](https://github.com/Breeze0806/go-etl) ☆`193`
*   Java Streams port for Go [mariomac/gostream (⭐174)](https://github.com/mariomac/gostream) ☆`174`
*   Machine is a workflow/pipeline library for processing data [fulminate-io/machine (⭐168)](https://github.com/fulminate-io/machine) ☆`168`
*   IO, Stream and Fiber for Go, in the style of cats and fs2 [Primetalk/goio (⭐91)](https://github.com/Primetalk/goio) ☆`91`
*   SQL-based stream processing for IoT [rulego/streamsql (⭐66)](https://github.com/rulego/streamsql) ☆`66`

## Configuration

*   Go configuration with fangs [spf13/viper (⭐31k)](https://github.com/spf13/viper) ☆`30,625`
*   Parse environment variables to structs [caarlos0/env (⭐6.4k)](https://github.com/caarlos0/env) ☆`6,378`
*   Lightweight config management [knadh/koanf (⭐4.3k)](https://github.com/knadh/koanf) ☆`4,265`
*   Command-line parser for Go [alecthomas/kong (⭐3.2k)](https://github.com/alecthomas/kong) ☆`3,225`
*   XDG Base Directory implementation [adrg/xdg (⭐1k)](https://github.com/adrg/xdg) ☆`1,038`
*   Simple config loader [cristalhq/aconfig (⭐657)](https://github.com/cristalhq/aconfig) ☆`657`
*   Config management with formats [gookit/config (⭐585)](https://github.com/gookit/config) ☆`585`
*   Simplest config loader for Go [nil-go/konf (⭐398)](https://github.com/nil-go/konf) ☆`398`
*   Hjson for Go [hjson/hjson-go (⭐360)](https://github.com/hjson/hjson-go) ☆`360`
*   Env config library [vrischmann/envconfig (⭐250)](https://github.com/vrischmann/envconfig) ☆`250`
*   Zero-effort config management [chaindead/zerocfg (⭐201)](https://github.com/chaindead/zerocfg) ☆`201`
*   HOCON config library for Go [gurkankaymak/hocon (⭐91)](https://github.com/gurkankaymak/hocon) ☆`91`
*   Set struct fields from env, flags, files [BoRuDar/configuration (⭐108)](https://github.com/BoRuDar/configuration) ☆`108`
*   Lightweight config management [omeid/uconfig (⭐75)](https://github.com/omeid/uconfig) ☆`75`
*   AWS System Manager interface [PaddleHQ/go-aws-ssm (⭐65)](https://github.com/PaddleHQ/go-aws-ssm) ☆`65`
*   Declarative configuration [num30/config (⭐62)](https://github.com/num30/config) ☆`62`
*   Basic Configuration Language [wkhere/bcl (⭐35)](https://github.com/wkhere/bcl) ☆`35`
*   Easy env variable handling [sakirsensoy/genv (⭐45)](https://github.com/sakirsensoy/genv) ☆`45`
*   Zero-dep env package [nasermirzaei89/env (⭐22)](https://github.com/nasermirzaei89/env) ☆`22`
*   YAML config framework [romshark/yamagiconf (⭐19)](https://github.com/romshark/yamagiconf) ☆`19`
*   Config struct decoder [greencoda/confiq (⭐39)](https://github.com/greencoda/confiq) ☆`39`
*   Unify env and flag parsing [atelpis/enflag (⭐39)](https://github.com/atelpis/enflag) ☆`39`
*   Read/set map, slice, JSON data [deatil/go-array (⭐23)](https://github.com/deatil/go-array) ☆`23`

## Data Formats

<a id="data-formats--json"></a>
**JSON**

*   Fast JSON value extraction [tidwall/gjson (⭐16k)](https://github.com/tidwall/gjson) ☆`15,568`
*   A blazingly fast JSON serializing & deserializing library [bytedance/sonic (⭐9.7k)](https://github.com/bytedance/sonic) ☆`9,690`
*   Fast JSON parser for Go [valyala/fastjson (⭐2.5k)](https://github.com/valyala/fastjson) ☆`2,469`
*   Optimized JSON for Go [ohler55/ojg (⭐959)](https://github.com/ohler55/ojg) ☆`959`
*   JSON Patch diff computation [wI2L/jsondiff (⭐633)](https://github.com/wI2L/jsondiff) ☆`633`
*   Unstructured JSON solution [Andrew-M-C/go.jsonvalue (⭐201)](https://github.com/Andrew-M-C/go.jsonvalue) ☆`200`
*   Minimal JSON parser [iOliverNguyen/ujson (⭐85)](https://github.com/iOliverNguyen/ujson) ☆`85`
*   Colorized JSON output [neilotoole/jsoncolor (⭐54)](https://github.com/neilotoole/jsoncolor) ☆`54`
*   Nested property access for maps and slices [simonnilsson/ask (⭐59)](https://github.com/simonnilsson/ask) ☆`59`

<a id="data-formats--serialization"></a>
**Serialization**

*   Protocol buffers for Go [golang/protobuf (⭐10k)](https://github.com/golang/protobuf) ☆`10,080`
*   Codec for msgpack, cbor, json [ugorji/go (⭐2k)](https://github.com/ugorji/go) ☆`1,975`
*   CBOR codec with extensions [fxamacker/cbor (⭐1.1k)](https://github.com/fxamacker/cbor) ☆`1,114`
*   Goavro is a library that encodes and decodes Avro data. [linkedin/goavro (⭐1.1k)](https://github.com/linkedin/goavro) ☆`1,077`
*   CSV to struct mapping [jszwec/csvutil (⭐1k)](https://github.com/jszwec/csvutil) ☆`1,037`
*   Fixed width file parser [o1egl/fwencoder (⭐27)](https://github.com/o1egl/fwencoder) ☆`27`

<a id="data-formats--xml"></a>
**XML**

*   Generate Go struct from XML [miku/zek (⭐821)](https://github.com/miku/zek) ☆`821`
*   XPath for Go [antchfx/xpath (⭐743)](https://github.com/antchfx/xpath) ☆`744`
*   XPath XML query [antchfx/xmlquery (⭐490)](https://github.com/antchfx/xmlquery) ☆`490`

## Data Structures

<a id="data-structures--bit-packing-and-compression"></a>
**Bit-packing and Compression**

*   Compressed bitmaps for Go [RoaringBitmap/roaring (⭐3k)](https://github.com/RoaringBitmap/roaring) ☆`2,960`

<a id="data-structures--bloom-and-cuckoo-filters"></a>
**Bloom and Cuckoo Filters**

*   Bloom filter implementation [bits-and-blooms/bloom (⭐2.8k)](https://github.com/bits-and-blooms/bloom) ☆`2,838`
*   Probabilistic data structures for streams [tylertreat/BoomFilters (⭐1.6k)](https://github.com/tylertreat/BoomFilters) ☆`1,646`
*   Bloom filter compatible with pybloom [OldPanda/bloomfilter (⭐21)](https://github.com/OldPanda/bloomfilter) ☆`21`

<a id="data-structures--maps"></a>
**Maps**

*   Thread-safe concurrent hash map [mhmtszr/concurrent-swiss-map (⭐259)](https://github.com/mhmtszr/concurrent-swiss-map) ☆`259`
*   A thread-safe concurrent map for go [lrita/cmap (⭐104)](https://github.com/lrita/cmap) ☆`104`
*   Generic map library for Go [goradd/maps (⭐53)](https://github.com/goradd/maps) ☆`53`
*   Python-like dictionaries for Go [srfrog/dict (⭐47)](https://github.com/srfrog/dict) ☆`47`

<a id="data-structures--miscellaneous"></a>
**Miscellaneous**

*   Performant, threadsafe data structures [Workiva/go-datastructures (⭐8k)](https://github.com/Workiva/go-datastructures) ☆`7,986`
*   Generic set type for Go [deckarep/golang-set (⭐4.8k)](https://github.com/deckarep/golang-set) ☆`4,781`
*   Go package implementing bitsets [bits-and-blooms/bitset (⭐1.5k)](https://github.com/bits-and-blooms/bitset) ☆`1,517`
*   Data structures modeled on C++ STL [liyue201/gostl (⭐1.1k)](https://github.com/liyue201/gostl) ☆`1,150`
*   HyperLogLog with optimizations [axiomhq/hyperloglog (⭐1.1k)](https://github.com/axiomhq/hyperloglog) ☆`1,063`
*   Simple dense bitmap index in Go with binary operators [kelindar/bitmap (⭐387)](https://github.com/kelindar/bitmap) ☆`387`
*   Go implementation of Count-Min-Log [seiflotfy/count-min-log (⭐70)](https://github.com/seiflotfy/count-min-log) ☆`70`
*   Generic, zero-alloc, 100%-test covered Quadtree for golang [s0rg/quadtree (⭐41)](https://github.com/s0rg/quadtree) ☆`41`
*   Simple set data structure [StudioSol/set (⭐30)](https://github.com/StudioSol/set) ☆`30`
*   Merkle hash trees [bobg/merkle (⭐24)](https://github.com/bobg/merkle) ☆`24`

<a id="data-structures--queues"></a>
**Queues**

*   Fast ring-buffer deque (double-ended queue) [gammazero/deque (⭐790)](https://github.com/gammazero/deque) ☆`790`
*   Multiple queue implementations [adrianbrad/queue (⭐373)](https://github.com/adrianbrad/queue) ☆`373`
*   SQLite-backed task queues [mikestefanello/backlite (⭐157)](https://github.com/mikestefanello/backlite) ☆`156`

## Databases

<a id="databases--caches"></a>
**Caches**

*   A high performance memory-bound Go cache [dgraph-io/ristretto (⭐7k)](https://github.com/dgraph-io/ristretto) ☆`7,021`
*   Multi-store caching library [eko/gocache (⭐2.9k)](https://github.com/eko/gocache) ☆`2,892`
*   A high performance caching library for Go [maypok86/otter (⭐2.7k)](https://github.com/maypok86/otter) ☆`2,739`
*   Fast in-memory cache for Go [VictoriaMetrics/fastcache (⭐2.4k)](https://github.com/VictoriaMetrics/fastcache) ☆`2,376`
*   An in-memory cache with item expiration and generics [jellydator/ttlcache (⭐1.3k)](https://github.com/jellydator/ttlcache) ☆`1,323`
*   Caching with advanced concurrency [viccon/sturdyc (⭐1.3k)](https://github.com/viccon/sturdyc) ☆`1,290`
*   Embeddable and distributed in-memory alternative to Redis. [EchoVault/SugarDB (⭐539)](https://github.com/EchoVault/SugarDB) ☆`539`
*   High performance in-memory cache [Yiling-J/theine-go (⭐381)](https://github.com/Yiling-J/theine-go) ☆`381`
*   In-memory caching library for read-intensive Go applications [samber/hot (⭐290)](https://github.com/samber/hot) ☆`290`
*   GC-less, fast and generic LRU cache for Go [elastic/go-freelru (⭐273)](https://github.com/elastic/go-freelru) ☆`273`
*   Preemptive optimistic caching [naughtygopher/pocache (⭐238)](https://github.com/naughtygopher/pocache) ☆`238`
*   Sharded in-memory KV cache [OrlovEvgeny/go-mcache (⭐107)](https://github.com/OrlovEvgeny/go-mcache) ☆`107`
*   High-performance generic cache [mdaliyan/icache (⭐24)](https://github.com/mdaliyan/icache) ☆`24`

<a id="databases--database-schema-migration"></a>
**Database Schema Migration**

*   Database migrations. CLI and Golang library. [golang-migrate/migrate (⭐19k)](https://github.com/golang-migrate/migrate) ☆`19,194`
*   Database DevSecOps platform [bytebase/bytebase (⭐15k)](https://github.com/bytebase/bytebase) ☆`14,824`
*   A database migration tool. Supports SQL migrations and Go functions. [pressly/goose (⭐12k)](https://github.com/pressly/goose) ☆`11,920`
*   Declarative schema migrations with schema-as-code workflows [ariga/atlas (⭐8.9k)](https://github.com/ariga/atlas) ☆`8,890`
*   A lightweight, framework-agnostic database migration tool. [amacneil/dbmate (⭐7.6k)](https://github.com/amacneil/dbmate) ☆`7,617`
*   SQL schema migration tool for Go. [rubenv/sql-migrate (⭐3.4k)](https://github.com/rubenv/sql-migrate) ☆`3,414`
*   Declarative pure-SQL schema management for MySQL and MariaDB [skeema/skeema (⭐1.4k)](https://github.com/skeema/skeema) ☆`1,384`
*   Minimalistic database migration helper for Gorm ORM [go-gormigrate/gormigrate (⭐1.2k)](https://github.com/go-gormigrate/gormigrate) ☆`1,179`
*   SQL parsing and migration toolkit [sunary/sqlize (⭐126)](https://github.com/sunary/sqlize) ☆`126`
*   A Go package to help write migrations with go-pg/pg. [robinjoseph08/go-pg-migrations (⭐87)](https://github.com/robinjoseph08/go-pg-migrations) ☆`87`
*   Embedded schema migration package for Go [adlio/schema (⭐44)](https://github.com/adlio/schema) ☆`44`
*   Database schema migrations on a per-library basis \[Go] [muir/libschema (⭐19)](https://github.com/muir/libschema) ☆`19`

<a id="databases--database-tools"></a>
**Database Tools**

*   Database clustering for MySQL [vitessio/vitess (⭐21k)](https://github.com/vitessio/vitess) ☆`21,475`
*   Streaming replication for SQLite. [benbjohnson/litestream (⭐15k)](https://github.com/benbjohnson/litestream) ☆`14,911`
*   Cross-platform client for PostgreSQL databases [sosedoff/pgweb (⭐9.6k)](https://github.com/sosedoff/pgweb) ☆`9,575`
*   A powerful mysql toolset with Go [go-mysql-org/go-mysql (⭐5k)](https://github.com/go-mysql-org/go-mysql) ☆`4,982`
*   PostgreSQL REST API server [prest/prest (⭐4.6k)](https://github.com/prest/prest) ☆`4,645`
*   Open-Source ClickHouse http proxy and load balancer [ContentSquare/chproxy (⭐1.5k)](https://github.com/ContentSquare/chproxy) ☆`1,489`
*   Advanced PostgreSQL scheduler [cybertec-postgresql/pg\_timetable (⭐1.4k)](https://github.com/cybertec-postgresql/pg_timetable) ☆`1,409`
*   Effortless database administration tool [liweiyi88/onedump (⭐1k)](https://github.com/liweiyi88/onedump) ☆`1,006`
*   Redis RDB parser for Go [HDT3213/rdb (⭐636)](https://github.com/HDT3213/rdb) ☆`638`
*   Batch inserts for ClickHouse [nikepan/clickhouse-bulk (⭐510)](https://github.com/nikepan/clickhouse-bulk) ☆`510`
*   MySQL proxy with read/write split [wesql/wescale (⭐316)](https://github.com/wesql/wescale) ☆`316`
*   Database gateway for building data-driven applications [gatewayd-io/gatewayd (⭐291)](https://github.com/gatewayd-io/gatewayd) ☆`292`
*   Database benchmarking tool [sj14/dbbench (⭐117)](https://github.com/sj14/dbbench) ☆`117`
*   Multi-tenancy for GORM [bartventer/gorm-multitenancy (⭐89)](https://github.com/bartventer/gorm-multitenancy) ☆`90`
*   Safe access to production databases [kazhuravlev/database-gateway (⭐40)](https://github.com/kazhuravlev/database-gateway) ☆`40`
*   Generate CSV from data models [codingconcepts/dg (⭐46)](https://github.com/codingconcepts/dg) ☆`46`

<a id="databases--databases-implemented-in-go"></a>
**Databases Implemented in Go**

*   The Prometheus monitoring system and time series database. [prometheus/prometheus (⭐68k)](https://github.com/prometheus/prometheus) ☆`68,619`
*   Cloud-native vector database [milvus-io/milvus (⭐47k)](https://github.com/milvus-io/milvus) ☆`46,973`
*   Cloud-native distributed SQL DB [pingcap/tidb (⭐41k)](https://github.com/pingcap/tidb) ☆`40,908`
*   Cloud native distributed SQL database [cockroachdb/cockroach (⭐33k)](https://github.com/cockroachdb/cockroach) ☆`32,753`
*   Scalable datastore for metrics, events, and real-time analytics [influxdata/influxdb (⭐32k)](https://github.com/influxdata/influxdb) ☆`31,928`
*   Dolt – Git for Data [dolthub/dolt (⭐25k)](https://github.com/dolthub/dolt) ☆`25,254`
*   High-performance graph database for real-time use cases [dgraph-io/dgraph (⭐22k)](https://github.com/dgraph-io/dgraph) ☆`21,870`
*   Fast time series database and monitoring [VictoriaMetrics/VictoriaMetrics (⭐18k)](https://github.com/VictoriaMetrics/VictoriaMetrics) ☆`18,459`
*   Lightweight distributed SQLite [rqlite/rqlite (⭐18k)](https://github.com/rqlite/rqlite) ☆`18,048`
*   Vector database for objects and embeddings [weaviate/weaviate (⭐17k)](https://github.com/weaviate/weaviate) ☆`17,023`
*   Fast key-value DB in Go. [dgraph-io/badger (⭐16k)](https://github.com/dgraph-io/badger) ☆`15,910`
*   Low-latency key/value engine on Valkey with storage tiers [dicedb/dicedb (⭐11k)](https://github.com/dicedb/dicedb) ☆`10,783`
*   An embedded key/value database for Go. [etcd-io/bbolt (⭐9.9k)](https://github.com/etcd-io/bbolt) ☆`9,955`
*   Immutable database with SQL [codenotary/immudb (⭐9.1k)](https://github.com/codenotary/immudb) ☆`9,071`
*   RocksDB/LevelDB inspired key-value database in Go [cockroachdb/pebble (⭐6.2k)](https://github.com/cockroachdb/pebble) ☆`6,217`
*   Fast key/value storage engine [rosedblabs/rosedb (⭐4.9k)](https://github.com/rosedblabs/rosedb) ☆`4,890`
*   Embeddable in-memory key/value DB [tidwall/buntdb (⭐4.9k)](https://github.com/tidwall/buntdb) ☆`4,880`
*   Redis re-implemented with SQL [nalgeon/redka (⭐4.6k)](https://github.com/nalgeon/redka) ☆`4,576`
*   Simple embeddable key/value store [nutsdb/nutsdb (⭐3.6k)](https://github.com/nutsdb/nutsdb) ☆`3,590`
*   Scalable time-series database [lindb/lindb (⭐3.1k)](https://github.com/lindb/lindb) ☆`3,061`
*   Key-value database with LSM and B+ tree [lotusdblabs/lotusdb (⭐2.3k)](https://github.com/lotusdblabs/lotusdb) ☆`2,253`
*   A decentralized, trusted, high performance, SQL database with blockchain features [CovenantSQL/CovenantSQL (⭐1.5k)](https://github.com/CovenantSQL/CovenantSQL) ☆`1,531`
*   Embedded key-value store for read-heavy workloads written in Go [akrylysov/pogreb (⭐1.4k)](https://github.com/akrylysov/pogreb) ☆`1,358`
*   Embedded database for Go [objectbox/objectbox-go (⭐1.3k)](https://github.com/objectbox/objectbox-go) ☆`1,272`
*   Simple, fast key-val storage [couchbase/moss (⭐1k)](https://github.com/couchbase/moss) ☆`1,013`
*   Embedded database for accounts transactions. [claygod/transaction (⭐137)](https://github.com/claygod/transaction) ☆`137`
*   Tiny Redis server in Go [xgzlucario/rotom (⭐42)](https://github.com/xgzlucario/rotom) ☆`42`

<a id="databases--distributed-storage"></a>
**Distributed Storage**

*   Fast distributed storage for blobs [seaweedfs/seaweedfs (⭐37k)](https://github.com/seaweedfs/seaweedfs) ☆`36,863`
*   Distributed POSIX filesystem [juicedata/juicefs (⭐15k)](https://github.com/juicedata/juicefs) ☆`14,901`

<a id="databases--interfaces-to-multiple-backends"></a>
**Interfaces to Multiple Backends**

*   Key-value store abstraction [philippgille/gokv (⭐829)](https://github.com/philippgille/gokv) ☆`828`
*   Transaction manager for Go [avito-tech/go-transaction-manager (⭐429)](https://github.com/avito-tech/go-transaction-manager) ☆`429`
*   Datastore Connectivity in go [viant/dsc (⭐38)](https://github.com/viant/dsc) ☆`38`
*   Generic Golang Key/Value trait for AWS storage services [fogfish/dynamo (⭐24)](https://github.com/fogfish/dynamo) ☆`24`

<a id="databases--nosql-database-drivers"></a>
**NoSQL Database Drivers**

*   Redis Go client [redis/go-redis (⭐22k)](https://github.com/redis/go-redis) ☆`22,297`
*   Go client for Redis [gomodule/redigo (⭐9.8k)](https://github.com/gomodule/redigo) ☆`9,831`
*   The Official Golang driver for MongoDB [mongodb/mongo-go-driver (⭐8.5k)](https://github.com/mongodb/mongo-go-driver) ☆`8,541`
*   Go Memcached client library #golang [bradfitz/gomemcache (⭐1.9k)](https://github.com/bradfitz/gomemcache) ☆`1,888`
*   Go driver for MongoDB [qiniu/qmgo (⭐1.4k)](https://github.com/qiniu/qmgo) ☆`1,355`
*   MongoDB ODM for Go based on official driver [Kamva/mgm (⭐764)](https://github.com/Kamva/mgm) ☆`764`
*   Aerospike Client Go [aerospike/aerospike-client-go (⭐459)](https://github.com/aerospike/aerospike-client-go) ☆`459`
*   The Couchbase Go SDK [couchbase/gocb (⭐375)](https://github.com/couchbase/gocb) ☆`375`
*   CouchDB client interface [go-kivik/kivik (⭐348)](https://github.com/go-kivik/kivik) ☆`348`
*   Couchbase client in Go [couchbase/go-couchbase (⭐321)](https://github.com/couchbase/go-couchbase) ☆`321`
*   MongoDB driver wrapper with generics [chenmingyong0423/go-mongox (⭐222)](https://github.com/chenmingyong0423/go-mongox) ☆`222`
*   Binary Memcached client with sharding [aliexpressru/gomemcached (⭐23)](https://github.com/aliexpressru/gomemcached) ☆`23`

<a id="databases--orm"></a>
**ORM**

*   The fantastic ORM library for Golang, aims to be developer friendly [go-gorm/gorm (⭐40k)](https://github.com/go-gorm/gorm) ☆`40,061`
*   An entity framework for Go [ent/ent (⭐17k)](https://github.com/ent/ent) ☆`17,256`
*   Generate a Go ORM tailored to your database schema. [aarondl/sqlboiler (⭐7k)](https://github.com/aarondl/sqlboiler) ☆`6,974`
*   SQL-first Golang ORM [uptrace/bun (⭐5k)](https://github.com/uptrace/bun) ☆`5,026`
*   Data access layer for databases [upper/db (⭐3.7k)](https://github.com/upper/db) ☆`3,667`
*   SQL builder with ORM generator [stephenafamo/bob (⭐1.8k)](https://github.com/stephenafamo/bob) ☆`1,819`
*   SQL builder with zero-config ORM [huandu/go-sqlbuilder (⭐1.7k)](https://github.com/huandu/go-sqlbuilder) ☆`1,734`
*   Modern ORM for Golang [go-rel/rel (⭐790)](https://github.com/go-rel/rel) ☆`789`
*   A simple package that encapsulates database operations. [hashicorp/go-dbw (⭐19)](https://github.com/hashicorp/go-dbw) ☆`19`
*   CQL: Compiled Query Language [FrancoLiberali/cql (⭐18)](https://github.com/FrancoLiberali/cql) ☆`18`

<a id="databases--query-language"></a>
**Query Language**

*   Go generate based graphql server library [99designs/gqlgen (⭐11k)](https://github.com/99designs/gqlgen) ☆`10,770`
*   Query and modify data formats [TomWright/dasel (⭐8.2k)](https://github.com/TomWright/dasel) ☆`8,200`
*   GraphQL server with a focus on ease of use [graph-gophers/graphql-go (⭐4.7k)](https://github.com/graph-gophers/graphql-go) ☆`4,749`
*   Model Query Language (mql) is a query language for your database models. [hashicorp/mql (⭐67)](https://github.com/hashicorp/mql) ☆`67`
*   JSONPath query library [AsaiYusuke/jsonpath (⭐32)](https://github.com/AsaiYusuke/jsonpath) ☆`32`

<a id="databases--relational-database-drivers"></a>
**Relational Database Drivers**

*   MySQL driver for database/sql [go-sql-driver/mysql (⭐15k)](https://github.com/go-sql-driver/mysql) ☆`15,297`
*   PostgreSQL driver and toolkit for Go [jackc/pgx (⭐15k)](https://github.com/jackc/pgx) ☆`14,597`
*   Microsoft SQL server driver written in go language [denisenkom/go-mssqldb (⭐1.9k)](https://github.com/denisenkom/go-mssqldb) ☆`1,878`
*   Go bindings to SQLite using wasm2go [ncruces/go-sqlite3 (⭐1.2k)](https://github.com/ncruces/go-sqlite3) ☆`1,161`
*   GO DRiver for ORacle DB [godror/godror (⭐602)](https://github.com/godror/godror) ☆`602`
*   Golang SQLite without cgo [cvilsmeier/sqinn-go (⭐549)](https://github.com/cvilsmeier/sqinn-go) ☆`549`
*   A Simple and Powerful Golang SQL Library [VinGarcia/ksql (⭐360)](https://github.com/VinGarcia/ksql) ☆`360`
*   SurrealDB SDK for Golang [surrealdb/surrealdb.go (⭐320)](https://github.com/surrealdb/surrealdb.go) ☆`320`
*   Firebird RDBMS sql driver for Go (golang) [nakagami/firebirdsql (⭐269)](https://github.com/nakagami/firebirdsql) ☆`269`
*   Pure Go native and database/sql driver for YDB [ydb-platform/ydb-go-sdk (⭐184)](https://github.com/ydb-platform/ydb-go-sdk) ☆`184`
*   A Go client for rqlite, the distributed database built on SQLite [rqlite/gorqlite (⭐189)](https://github.com/rqlite/gorqlite) ☆`189`
*   Apache Calcite Go [apache/calcite-avatica-go (⭐126)](https://github.com/apache/calcite-avatica-go) ☆`126`

<a id="databases--sql-query-builders"></a>
**SQL Query Builders**

*   Generate type-safe code from SQL [sqlc-dev/sqlc (⭐19k)](https://github.com/sqlc-dev/sqlc) ☆`18,720`
*   Generate Go code for databases [xo/dbtpl (⭐3.9k)](https://github.com/xo/dbtpl) ☆`3,899`
*   Type-safe SQL builder with codegen [go-jet/jet (⭐3.8k)](https://github.com/go-jet/jet) ☆`3,848`
*   SQL builder and query library for golang [doug-martin/goqu (⭐2.7k)](https://github.com/doug-martin/goqu) ☆`2,678`
*   A lightweight DSL & ORM which helps you to write SQL in Go. [lqs/sqlingo (⭐456)](https://github.com/lqs/sqlingo) ☆`456`
*   Go database query builder library for PostgreSQL [arthurkushman/buildsqlx (⭐186)](https://github.com/arthurkushman/buildsqlx) ☆`186`
*   Lightweight query builder [nullism/bqb (⭐195)](https://github.com/nullism/bqb) ☆`195`
*   Igor is an abstraction layer for PostgreSQL with a gorm like syntax. [galeone/igor (⭐129)](https://github.com/galeone/igor) ☆`129`
*   Fluent SQL - flexible and powerful SQL string builder [JiveGroup/FluentSQL (⭐18)](https://github.com/JiveGroup/FluentSQL) ☆`18`

<a id="databases--search-and-analytic-databases"></a>
**Search and Analytic Databases**

*   The official Go client for Elasticsearch [elastic/go-elasticsearch (⭐6.1k)](https://github.com/elastic/go-elasticsearch) ☆`6,061`
*   Golang driver for ClickHouse [ClickHouse/clickhouse-go (⭐3.4k)](https://github.com/ClickHouse/clickhouse-go) ☆`3,370`
*   Fast trigram-based code search [sourcegraph/zoekt (⭐2.2k)](https://github.com/sourcegraph/zoekt) ☆`2,184`
*   Elasticsearch query builder for golang [sdqri/effdsl (⭐35)](https://github.com/sdqri/effdsl) ☆`35`

## DevOps & Build

<a id="devops--build--backup"></a>
**Backup**

*   Open Source Continuous File Synchronization [syncthing/syncthing (⭐92k)](https://github.com/syncthing/syncthing) ☆`92,403`
*   Syncs files with cloud storage [rclone/rclone (⭐62k)](https://github.com/rclone/rclone) ☆`62,089`
*   Fast, secure backup program [restic/restic (⭐38k)](https://github.com/restic/restic) ☆`38,462`
*   Cloud backup tool [gilbertchen/duplicacy (⭐5.7k)](https://github.com/gilbertchen/duplicacy) ☆`5,715`

<a id="devops--build--build-automation"></a>
**Build Automation**

*   Live reload for Go apps [air-verse/air (⭐24k)](https://github.com/air-verse/air) ☆`24,215`
*   Fast cross-platform build tool inspired by Make [go-task/task (⭐17k)](https://github.com/go-task/task) ☆`16,525`
*   Markdown defined task runner. [joerdav/xc (⭐1.4k)](https://github.com/joerdav/xc) ☆`1,419`
*   Task automation Go library [goyek/goyek (⭐702)](https://github.com/goyek/goyek) ☆`702`
*   Local-first CLI for defining and running your project's workflows. [flowexec/flow (⭐139)](https://github.com/flowexec/flow) ☆`139`

<a id="devops--build--cicd"></a>
**CI/CD**

*   Run your GitHub Actions locally [nektos/act (⭐73k)](https://github.com/nektos/act) ☆`73,085`
*   End-to-end developer platform [harness/harness (⭐39k)](https://github.com/harness/harness) ☆`39,198`
*   Simple, powerful CI/CD engine [woodpecker-ci/woodpecker (⭐8.5k)](https://github.com/woodpecker-ci/woodpecker) ☆`8,480`
*   Enterprise CI/CD platform [ovh/cds (⭐4.9k)](https://github.com/ovh/cds) ☆`4,851`
*   Fast website link checker [raviqqe/muffet (⭐2.6k)](https://github.com/raviqqe/muffet) ☆`2,618`
*   The One CD for All {applications, platforms, operations} [pipe-cd/pipecd (⭐1.4k)](https://github.com/pipe-cd/pipecd) ☆`1,384`
*   Jenkins CLI allows you to manage your Jenkins in an easy way [jenkins-zh/jenkins-cli (⭐429)](https://github.com/jenkins-zh/jenkins-cli) ☆`429`
*   Report test coverage threshold issues [vladopajic/go-test-coverage (⭐247)](https://github.com/vladopajic/go-test-coverage) ☆`247`
*   Copy files via SSH for Drone [appleboy/drone-scp (⭐175)](https://github.com/appleboy/drone-scp) ☆`175`
*   A tool for testing, building, signing, and publishing binaries. [nikogura/gomason (⭐70)](https://github.com/nikogura/gomason) ☆`70`
*   Drone plugin for trigger Jenkins jobs. [appleboy/drone-jenkins (⭐43)](https://github.com/appleboy/drone-jenkins) ☆`43`

<a id="devops--build--containers"></a>
**Containers**

*   Container ecosystem components [moby/moby (⭐73k)](https://github.com/moby/moby) ☆`72,570`
*   The Cloud Native Application Proxy [traefik/traefik (⭐66k)](https://github.com/traefik/traefik) ☆`66,299`
*   The lazier way to manage everything docker [jesseduffield/lazydocker (⭐54k)](https://github.com/jesseduffield/lazydocker) ☆`53,695`
*   Container runtimes on macOS (and Linux) with minimal setup [abiosoft/colima (⭐32k)](https://github.com/abiosoft/colima) ☆`32,209`
*   Container registry with access control and scanning [goharbor/harbor (⭐30k)](https://github.com/goharbor/harbor) ☆`30,283`
*   Linux virtual machines, with a focus on running containers [lima-vm/lima (⭐23k)](https://github.com/lima-vm/lima) ☆`22,790`
*   An open and reliable container runtime [containerd/containerd (⭐22k)](https://github.com/containerd/containerd) ☆`21,655`
*   Reports resource use of running containers [google/cadvisor (⭐20k)](https://github.com/google/cadvisor) ☆`19,628`
*   Runs containers from an OCI bundle [opencontainers/runc (⭐14k)](https://github.com/opencontainers/runc) ☆`13,643`
*   Stores and serves OCI container images [distribution/distribution (⭐11k)](https://github.com/distribution/distribution) ☆`10,753`
*   Build and deploy Go applications [ko-build/ko (⭐8.6k)](https://github.com/ko-build/ko) ☆`8,616`
*   Automate Docker container updates [nicholas-fedor/watchtower (⭐5k)](https://github.com/nicholas-fedor/watchtower) ☆`5,058`
*   Reverse-engineering tool for docker environments [s0rg/decompose (⭐144)](https://github.com/s0rg/decompose) ☆`144`
*   Docker for Go with MinGW toolchain [x1unix/docker-go-mingw (⭐56)](https://github.com/x1unix/docker-go-mingw) ☆`56`

<a id="devops--build--devops-utilities"></a>
**DevOps Utilities**

*   Dashboards for metrics, logs, and traces [grafana/grafana (⭐79k)](https://github.com/grafana/grafana) ☆`78,699`
*   Self-hosted Git service [go-gitea/gitea (⭐60k)](https://github.com/go-gitea/gitea) ☆`59,949`
*   Finds vulnerabilities and secrets in images and repos [aquasecurity/trivy (⭐42k)](https://github.com/aquasecurity/trivy) ☆`41,534`
*   Like Prometheus, but for logs. [grafana/loki (⭐30k)](https://github.com/grafana/loki) ☆`29,696`
*   Collects metrics, logs, and events [influxdata/telegraf (⭐18k)](https://github.com/influxdata/telegraf) ☆`17,987`
*   Developer-oriented status page with alerting [TwiN/gatus (⭐13k)](https://github.com/TwiN/gatus) ☆`13,275`
*   OpenTelemetry Collector [open-telemetry/opentelemetry-collector (⭐7.9k)](https://github.com/open-telemetry/opentelemetry-collector) ☆`7,938`
*   AI-native device management for every OS [fleetdm/fleet (⭐7.5k)](https://github.com/fleetdm/fleet) ☆`7,473`
*   Making it easy to write shell-like scripts in Go [bitfield/script (⭐7.1k)](https://github.com/bitfield/script) ☆`7,052`
*   Stores distributed traces [grafana/tempo (⭐5.6k)](https://github.com/grafana/tempo) ☆`5,644`
*   Fullstack Workspace for Humans & Machines [taubyte/tau (⭐5.2k)](https://github.com/taubyte/tau) ☆`5,192`
*   Service health monitoring tool [megaease/easeprobe (⭐2.3k)](https://github.com/megaease/easeprobe) ☆`2,298`
*   Clone entire GitHub orgs [gabrie30/ghorg (⭐2.2k)](https://github.com/gabrie30/ghorg) ☆`2,185`
*   Modern Job Scheduler [ajvb/kala (⭐2.2k)](https://github.com/ajvb/kala) ☆`2,157`
*   Local CLI Copilot, powered by Ollama. [yusufcanb/tlm (⭐1.5k)](https://github.com/yusufcanb/tlm) ☆`1,489`
*   Automation engine with YAML config [ovh/utask (⭐1.4k)](https://github.com/ovh/utask) ☆`1,416`
*   A simple and powerful SSH keys manager [TimothyYe/skm (⭐1.1k)](https://github.com/TimothyYe/skm) ☆`1,094`
*   Command Line Interface for Scaleway [scaleway/scaleway-cli (⭐1k)](https://github.com/scaleway/scaleway-cli) ☆`1,040`
*   A simple and flexible health check library for Go. [alexliesenfeld/health (⭐833)](https://github.com/alexliesenfeld/health) ☆`833`
*   Dev to cloud web apps made easy [kool-dev/kool (⭐727)](https://github.com/kool-dev/kool) ☆`727`
*   Go version manager without root [kevincobain2000/gobrew (⭐431)](https://github.com/kevincobain2000/gobrew) ☆`432`
*   Simple SSH protocol implementation [appleboy/easyssh-proxy (⭐347)](https://github.com/appleboy/easyssh-proxy) ☆`348`
*   A CLI tool for Kafka [xitonix/trubka (⭐336)](https://github.com/xitonix/trubka) ☆`336`
*   A simple, remotely configurable monitoring service. [thevxn/dish (⭐279)](https://github.com/thevxn/dish) ☆`279`
*   Lightweight API gateway and proxy [jkaninda/goma-gateway (⭐188)](https://github.com/jkaninda/goma-gateway) ☆`188`
*   Profile Terraform runs [datarootsio/tf-profile (⭐162)](https://github.com/datarootsio/tf-profile) ☆`162`
*   Readiness probes for Kubernetes application [kazhuravlev/healthcheck (⭐26)](https://github.com/kazhuravlev/healthcheck) ☆`26`

<a id="devops--build--infrastructure"></a>
**Infrastructure**

*   Pulumi - Infrastructure as Code in any programming language [pulumi/pulumi (⭐26k)](https://github.com/pulumi/pulumi) ☆`26,053`
*   Access gateway for servers, Kubernetes, and databases [gravitational/teleport (⭐21k)](https://github.com/gravitational/teleport) ☆`21,242`
*   Build machine images from config [hashicorp/packer (⭐16k)](https://github.com/hashicorp/packer) ☆`15,862`
*   Pomerium is an identity and context-aware access proxy. [pomerium/pomerium (⭐5.2k)](https://github.com/pomerium/pomerium) ☆`5,157`
*   Parallel S3 and local filesystem execution tool. [peak/s5cmd (⭐4.3k)](https://github.com/peak/s5cmd) ☆`4,268`
*   Aptly - Debian repository management tool [aptly-dev/aptly (⭐2.9k)](https://github.com/aptly-dev/aptly) ☆`2,901`
*   Declarative platform orchestrator [KusionStack/kusion (⭐1.3k)](https://github.com/KusionStack/kusion) ☆`1,325`
*   S3 reverse proxy with auth [oxyno-zeta/s3-proxy (⭐501)](https://github.com/oxyno-zeta/s3-proxy) ☆`501`

<a id="devops--build--kubernetes"></a>
**Kubernetes**

*   Production-Grade Container Scheduling and Management [kubernetes/kubernetes (⭐128k)](https://github.com/kubernetes/kubernetes) ☆`128,102`
*   Connect, secure, control, and observe services. [istio/istio (⭐39k)](https://github.com/istio/istio) ☆`38,644`
*   Kubernetes CLI To Manage Your Clusters In Style! [derailed/k9s (⭐35k)](https://github.com/derailed/k9s) ☆`35,417`
*   Lightweight Kubernetes [k3s-io/k3s (⭐35k)](https://github.com/k3s-io/k3s) ☆`34,873`
*   Run Kubernetes locally [kubernetes/minikube (⭐32k)](https://github.com/kubernetes/minikube) ☆`32,321`
*   The Kubernetes Package Manager [helm/helm (⭐31k)](https://github.com/helm/helm) ☆`30,832`
*   EBPF-based Networking, Security, and Observability [cilium/cilium (⭐26k)](https://github.com/cilium/cilium) ☆`26,101`
*   Declarative Continuous Deployment for Kubernetes [argoproj/argo-cd (⭐25k)](https://github.com/argoproj/argo-cd) ☆`24,943`
*   Installs and upgrades Kubernetes clusters [kubernetes/kops (⭐17k)](https://github.com/kubernetes/kops) ☆`16,746`
*   Easy and Repeatable Kubernetes Development [GoogleContainerTools/skaffold (⭐16k)](https://github.com/GoogleContainerTools/skaffold) ☆`15,937`
*   Kubernetes IN Docker - local clusters for testing Kubernetes [kubernetes-sigs/kind (⭐16k)](https://github.com/kubernetes-sigs/kind) ☆`15,722`
*   Customization of kubernetes YAML configurations [kubernetes-sigs/kustomize (⭐12k)](https://github.com/kubernetes-sigs/kustomize) ☆`12,246`
*   API traffic analyzer for Kubernetes [kubeshark/kubeshark (⭐12k)](https://github.com/kubeshark/kubeshark) ☆`12,190`
*   Service mesh for Kubernetes [linkerd/linkerd2 (⭐12k)](https://github.com/linkerd/linkerd2) ☆`11,591`
*   Network fabric for containers [flannel-io/flannel (⭐9.6k)](https://github.com/flannel-io/flannel) ☆`9,592`
*   EBPF Kubernetes monitoring tool [getanteon/anteon (⭐8.5k)](https://github.com/getanteon/anteon) ☆`8,507`
*   The Modern Application Platform. [kubevela/kubevela (⭐8k)](https://github.com/kubevela/kubevela) ☆`7,949`
*   Container metrics for Kubernetes autoscaling [kubernetes-sigs/metrics-server (⭐6.8k)](https://github.com/kubernetes-sigs/metrics-server) ☆`6,822`
*   Little helper to run CNCF's k3s in Docker [k3d-io/k3d (⭐6.7k)](https://github.com/k3d-io/k3d) ☆`6,664`
*   Go microservice template for Kubernetes [stefanprodan/podinfo (⭐6.1k)](https://github.com/stefanprodan/podinfo) ☆`6,070`
*   ⎈ Multi pod and container log tailing for Kubernetes [stern/stern (⭐4.9k)](https://github.com/stern/stern) ☆`4,950`
*   Kubernetes operator for databases [apecloud/kubeblocks (⭐3.2k)](https://github.com/apecloud/kubeblocks) ☆`3,182`
*   Connect to Kubernetes cluster network [kubenetworks/kubevpn (⭐1.4k)](https://github.com/kubenetworks/kubevpn) ☆`1,370`
*   Watches Kubernetes and reports what broke, why, and what to do [abahmed/kwatch (⭐1k)](https://github.com/abahmed/kwatch) ☆`1,028`

<a id="devops--build--load-testing"></a>
**Load Testing**

*   A modern load testing tool, using Go and JavaScript [grafana/k6 (⭐33k)](https://github.com/grafana/k6) ☆`32,658`
*   HTTP load testing tool and library. It's over 9000! [tsenart/vegeta (⭐25k)](https://github.com/tsenart/vegeta) ☆`25,271`
*   Fast cross-platform HTTP benchmarking tool written in Go [codesenberg/bombardier (⭐6.9k)](https://github.com/codesenberg/bombardier) ☆`6,863`
*   Modern cross-platform HTTP load-testing tool written in Go [rogerwelin/cassowary (⭐812)](https://github.com/rogerwelin/cassowary) ☆`812`

## Email

*   An email and SMTP testing tool with API for developers [axllent/mailpit (⭐11k)](https://github.com/axllent/mailpit) ☆`11,326`
*   Composable all-in-one mail server. [foxcpp/maddy (⭐6.2k)](https://github.com/foxcpp/maddy) ☆`6,153`
*   Modern secure mail server [mjl-/mox (⭐6k)](https://github.com/mjl-/mox) ☆`6,024`
*   Clean HTML email generator [matcornic/hermes (⭐3k)](https://github.com/matcornic/hermes) ☆`3,047`
*   Email verification without sending emails [AfterShip/email-verifier (⭐1.7k)](https://github.com/AfterShip/email-verifier) ☆`1,679`
*   Easy to use, yet comprehensive library for sending mails with Go [wneessen/go-mail (⭐1.5k)](https://github.com/wneessen/go-mail) ☆`1,534`
*   The Official Twilio SendGrid Golang API Library [sendgrid/sendgrid-go (⭐1.1k)](https://github.com/sendgrid/sendgrid-go) ☆`1,064`
*   Go library for the Mailgun API. [mailgun/mailgun-go (⭐743)](https://github.com/mailgun/mailgun-go) ☆`743`
*   Simple mail sending with TLS/SSL [xhit/go-simple-mail (⭐700)](https://github.com/xhit/go-simple-mail) ☆`700`
*   Internet Message Format library [emersion/go-message (⭐464)](https://github.com/emersion/go-message) ☆`464`
*   Inline CSS for HTML mail [vanng822/go-premailer (⭐211)](https://github.com/vanng822/go-premailer) ☆`211`
*   DKIM package for golang [toorop/go-dkim (⭐100)](https://github.com/toorop/go-dkim) ☆`100`
*   Normalize email addresses [dimuska139/go-email-normalizer (⭐79)](https://github.com/dimuska139/go-email-normalizer) ☆`79`
*   A library that makes it easier to send email via SMTP. [valord577/mailx (⭐23)](https://github.com/valord577/mailx) ☆`23`

## Finance & Blockchain

<a id="finance--blockchain--blockchain"></a>
**Blockchain**

*   Go implementation of the Ethereum protocol [ethereum/go-ethereum (⭐52k)](https://github.com/ethereum/go-ethereum) ☆`51,528`
*   Permissioned distributed ledger [hyperledger/fabric (⭐17k)](https://github.com/hyperledger/fabric) ☆`16,798`
*   IPFS daemon with CLI, HTTP gateway, and RPC [ipfs/kubo (⭐17k)](https://github.com/ipfs/kubo) ☆`17,218`
*   Lightning Network Daemon [lightningnetwork/lnd (⭐8.2k)](https://github.com/lightningnetwork/lnd) ☆`8,237`
*   Framework for customizable interoperable blockchains [cosmos/cosmos-sdk (⭐7.1k)](https://github.com/cosmos/cosmos-sdk) ☆`7,095`
*   Go SDK library and RPC client for the Solana Blockchain [solana-foundation/solana-go (⭐1.6k)](https://github.com/solana-foundation/solana-go) ☆`1,587`
*   Interpreted Go virtual machine [gnolang/gno (⭐1.1k)](https://github.com/gnolang/gno) ☆`1,097`
*   Byzantine fault-tolerant consensus [cometbft/cometbft (⭐953)](https://github.com/cometbft/cometbft) ☆`955`
*   Go Implementation of the Polkadot Host [ChainSafe/gossamer (⭐454)](https://github.com/ChainSafe/gossamer) ☆`454`

<a id="finance--blockchain--financial"></a>
**Financial**

*   Arbitrary-precision fixed-point decimal numbers in Go [shopspring/decimal (⭐7.5k)](https://github.com/shopspring/decimal) ☆`7,543`
*   Terminal stock and crypto tracker [achannarasappa/ticker (⭐6.3k)](https://github.com/achannarasappa/ticker) ☆`6,291`
*   Go implementation of Fowler's Money pattern [Rhymond/go-money (⭐1.9k)](https://github.com/Rhymond/go-money) ☆`1,925`
*   The modern cryptocurrency trading bot framework written in Go. [c9s/bbgo (⭐1.7k)](https://github.com/c9s/bbgo) ☆`1,690`
*   The programmable open source core ledger for fintech [formancehq/ledger (⭐1.5k)](https://github.com/formancehq/ledger) ☆`1,539`
*   Currency handling for Go. [bojanz/currency (⭐644)](https://github.com/bojanz/currency) ☆`644`
*   ACH file reader, writer, validator [moov-io/ach (⭐579)](https://github.com/moov-io/ach) ☆`578`
*   Go Business Language [invopop/gobl (⭐327)](https://github.com/invopop/gobl) ☆`327`
*   Correctly rounded decimals for Go [govalues/decimal (⭐251)](https://github.com/govalues/decimal) ☆`251`
*   High-precision decimal library [quagmt/udecimal (⭐204)](https://github.com/quagmt/udecimal) ☆`204`
*   QR code generator (ASCII & PNG) for SEPA payments [jovandeginste/payme (⭐92)](https://github.com/jovandeginste/payme) ☆`92`
*   128-bit fixed-point decimal with SQL NUMERIC semantics [jokruger/dec128 (⭐56)](https://github.com/jokruger/dec128) ☆`56`
*   Fixed-Point Decimal Money [nikolaydubina/fpmoney (⭐36)](https://github.com/nikolaydubina/fpmoney) ☆`36`
*   Fixed-Point Decimals [nikolaydubina/fpdecimal (⭐34)](https://github.com/nikolaydubina/fpdecimal) ☆`34`
*   Correctly rounded monetary amounts and exchange rates for Go [govalues/money (⭐57)](https://github.com/govalues/money) ☆`57`

<a id="finance--blockchain--payment-apis"></a>
**Payment APIs**

*   Stripe API library for Go [stripe/stripe-go (⭐2.7k)](https://github.com/stripe/stripe-go) ☆`2,665`
*   Golang client for PayPal REST API [plutov/paypal (⭐778)](https://github.com/plutov/paypal) ☆`778`
*   Client for YNAB API [brunovenceslau/ynab.go (⭐79)](https://github.com/brunovenceslau/ynab.go) ☆`79`

## GUI & Desktop

<a id="gui--desktop--gui"></a>
**GUI**

*   Cross platform GUI toolkit in Go inspired by Material Design [fyne-io/fyne (⭐29k)](https://github.com/fyne-io/fyne) ☆`28,943`
*   Tiny webview library for Go [webview/webview (⭐14k)](https://github.com/webview/webview) ☆`14,375`
*   Cross-platform RPA and GUI automation [go-vgo/robotgo (⭐11k)](https://github.com/go-vgo/robotgo) ☆`10,918`
*   Build progressive web apps with Go and WASM [maxence-charriere/go-app (⭐9k)](https://github.com/maxence-charriere/go-app) ☆`8,985`
*   Native Mac APIs for Go. Previously known as MacDriver [progrium/darwinkit (⭐5.4k)](https://github.com/progrium/darwinkit) ☆`5,445`
*   Powerful GUI framework for Go [cogentcore/core (⭐2.4k)](https://github.com/cogentcore/core) ☆`2,359`
*   Go bindings for GTK3 [gotk3/gotk3 (⭐2.2k)](https://github.com/gotk3/gotk3) ☆`2,211`
*   Zenity dialogs for Golang, Windows, macOS [ncruces/zenity (⭐937)](https://github.com/ncruces/zenity) ☆`938`
*   CEF-based GUI framework [energye/energy (⭐628)](https://github.com/energye/energy) ☆`628`
*   Auto generated Go wrapper for Dear ImGui via cimgui [AllenDang/cimgui-go (⭐544)](https://github.com/AllenDang/cimgui-go) ☆`544`
*   Unified GUI toolkit for Go [richardwilkes/unison (⭐356)](https://github.com/richardwilkes/unison) ☆`356`

<a id="gui--desktop--windows"></a>
**Windows**

*   Direct3D9 wrapper for Go. [gonutz/d3d9 (⭐165)](https://github.com/gonutz/d3d9) ☆`165`

## Game Development

<a id="game-development--game-engines"></a>
**Game Engines**

*   A dead simple 2D game engine for Go [hajimehoshi/ebiten (⭐14k)](https://github.com/hajimehoshi/ebiten) ☆`13,742`
*   Game server with clustering support [topfreegames/pitaya (⭐2.9k)](https://github.com/topfreegames/pitaya) ☆`2,871`
*   Distributed game server engine [xiaonanln/goworld (⭐2.7k)](https://github.com/xiaonanln/goworld) ☆`2,724`
*   Go bindings for raylib [gen2brain/raylib-go (⭐2.6k)](https://github.com/gen2brain/raylib-go) ☆`2,595`
*   A pure Go game engine [oakmound/oak (⭐1.7k)](https://github.com/oakmound/oak) ☆`1,670`
*   A hand-crafted 2D game library in Go. [gopxl/pixel (⭐393)](https://github.com/gopxl/pixel) ☆`393`
*   A performance oriented 2D/3D math package for Go [ungerik/go3d (⭐345)](https://github.com/ungerik/go3d) ☆`345`
*   Ark -- Archetype-based Entity Component System (ECS) for Go. [mlange-42/ark (⭐315)](https://github.com/mlange-42/ark) ☆`317`
*   2D grid engine for games [kelindar/tile (⭐227)](https://github.com/kelindar/tile) ☆`227`
*   Entity Component System for games [andygeiss/ecs (⭐179)](https://github.com/andygeiss/ecs) ☆`179`
*   2D game prototyping framework [gonutz/prototype (⭐109)](https://github.com/gonutz/prototype) ☆`109`
*   RinkWorks fantasy name generator for golang [s0rg/fantasyname (⭐45)](https://github.com/s0rg/fantasyname) ☆`45`
*   Generic 2D grid [s0rg/grid (⭐27)](https://github.com/s0rg/grid) ☆`27`

<a id="game-development--opengl"></a>
**OpenGL**

*   Go bindings for GLFW 3 [go-gl/glfw (⭐1.7k)](https://github.com/go-gl/glfw) ☆`1,695`
*   Go bindings for OpenGL (generated via glow) [go-gl/gl (⭐1.2k)](https://github.com/go-gl/gl) ☆`1,212`

## Geospatial

*   Real-time Geospatial and Geofencing [tidwall/tile38 (⭐9.8k)](https://github.com/tidwall/tile38) ☆`9,771`
*   S2 geometry library in Go [golang/geo (⭐1.9k)](https://github.com/golang/geo) ☆`1,864`
*   MBTiles server in Go [consbio/mbtileserver (⭐796)](https://github.com/consbio/mbtileserver) ☆`796`
*   OpenStreetMap data library [paulmach/osm (⭐470)](https://github.com/paulmach/osm) ☆`470`
*   H3 hexagonal geospatial indexing [uber/h3-go (⭐464)](https://github.com/uber/h3-go) ☆`463`
*   GDAL wrapper for Go [airbusgeo/godal (⭐184)](https://github.com/airbusgeo/godal) ☆`184`
*   OpenGIS Simple Feature implementation [peterstace/simplefeatures (⭐179)](https://github.com/peterstace/simplefeatures) ☆`180`

## Go Tooling

<a id="go-tooling--compilers"></a>
**Compilers**

*   A compiler from Go to JavaScript for running Go code in a browser [gopherjs/gopherjs (⭐13k)](https://github.com/gopherjs/gopherjs) ☆`13,210`
*   Compile shell scripts to static binaries. [yassinebenaid/bunster (⭐2.7k)](https://github.com/yassinebenaid/bunster) ☆`2,681`
*   Import Go libraries in Haxe [go2hx/go2hx (⭐156)](https://github.com/go2hx/go2hx) ☆`156`

<a id="go-tooling--editor-plugins"></a>
**Editor Plugins**

*   Go development plugin for Vim [fatih/vim-go (⭐16k)](https://github.com/fatih/vim-go) ☆`16,225`
*   LiteIDE is a simple, open source, cross-platform Go IDE. [visualfc/liteide (⭐7.8k)](https://github.com/visualfc/liteide) ☆`7,772`
*   An autocompletion daemon for the Go programming language [nsf/gocode (⭐5k)](https://github.com/nsf/gocode) ☆`4,978`
*   Go extension for Visual Studio Code [golang/vscode-go (⭐4.3k)](https://github.com/golang/vscode-go) ☆`4,297`
*   Emacs mode for the Go programming language [dominikh/go-mode.el (⭐1.5k)](https://github.com/dominikh/go-mode.el) ☆`1,460`
*   Imports sorting and code formatting tool [incu6us/goimports-reviser (⭐721)](https://github.com/incu6us/goimports-reviser) ☆`721`

<a id="go-tooling--generate-tools"></a>
**Generate Tools**

*   XSD parser and code generator [xuri/xgen (⭐426)](https://github.com/xuri/xgen) ☆`426`
*   Codegen for functional options in go projects [kazhuravlev/options-gen (⭐110)](https://github.com/kazhuravlev/options-gen) ☆`110`
*   Go tool to generate documentation for environment variables [g4s8/envdoc (⭐101)](https://github.com/g4s8/envdoc) ☆`101`

<a id="go-tooling--go-tools"></a>
**Go Tools**

*   Delve is a debugger for the Go programming language. [go-delve/delve (⭐25k)](https://github.com/go-delve/delve) ☆`25,001`
*   Swagger 2.0 implementation for go [go-swagger/go-swagger (⭐10k)](https://github.com/go-swagger/go-swagger) ☆`10,002`
*   Visualize call graph of a Go program using Graphviz [ondrajz/go-callvis (⭐6.5k)](https://github.com/ondrajz/go-callvis) ☆`6,525`
*   Analyze compiled Go binary size [Zxilly/go-size-analyzer (⭐2.2k)](https://github.com/Zxilly/go-size-analyzer) ☆`2,197`
*   Protect against malicious open source packages [safedep/vet (⭐1.1k)](https://github.com/safedep/vet) ☆`1,140`
*   PEG parser generator for Go [pointlander/peg (⭐1.1k)](https://github.com/pointlander/peg) ☆`1,123`
*   Go notebook kernel for Jupyter [janpfeifer/gonb (⭐1.1k)](https://github.com/janpfeifer/gonb) ☆`1,057`
*   Task runner for local and remote hosts [alajmo/sake (⭐754)](https://github.com/alajmo/sake) ☆`755`
*   Parser and scanner generator [goccmack/gocc (⭐665)](https://github.com/goccmack/gocc) ☆`665`
*   Performance monitoring library [iyashjayesh/monigo (⭐413)](https://github.com/iyashjayesh/monigo) ☆`413`
*   Universal goroutine monitor using pprof and termui [becheran/roumon (⭐238)](https://github.com/becheran/roumon) ☆`238`
*   A tool for formatting Go test results as readable documentation [bitfield/gotestdox (⭐207)](https://github.com/bitfield/gotestdox) ☆`207`
*   Online Go Debugger & Visualizer [ahmedakef/gotutor (⭐91)](https://github.com/ahmedakef/gotutor) ☆`91`
*   A tool that helps you obey semantic versioning rules in your Go module [bobg/modver (⭐23)](https://github.com/bobg/modver) ☆`23`
*   Find overspecified function parameters in Go code [bobg/decouple (⭐38)](https://github.com/bobg/decouple) ☆`38`

## Hardware & IoT

<a id="hardware--iot--hardware"></a>
**Hardware**

*   Psutil for golang [shirou/gopsutil (⭐12k)](https://github.com/shirou/gopsutil) ☆`11,949`
*   Arduino command line tool [arduino/arduino-cli (⭐5.1k)](https://github.com/arduino/arduino-cli) ☆`5,126`
*   Go HardWare discovery/inspection library [jaypipes/ghw (⭐1.9k)](https://github.com/jaypipes/ghw) ☆`1,879`
*   Linux system information library [zcalusic/sysinfo (⭐583)](https://github.com/zcalusic/sysinfo) ☆`583`

<a id="hardware--iot--iot"></a>
**IoT**

*   Robotics and IoT framework [hybridgroup/gobot (⭐9.5k)](https://github.com/hybridgroup/gobot) ☆`9,519`
*   Lightweight data stream processing engine for IoT edge [lf-edge/ekuiper (⭐1.8k)](https://github.com/lf-edge/ekuiper) ☆`1,765`
*   Lightweight rule engine framework [rulego/rulego (⭐1.7k)](https://github.com/rulego/rulego) ☆`1,665`
*   Kubernetes-native IoT gateway [Edgenesis/shifu (⭐1.4k)](https://github.com/Edgenesis/shifu) ☆`1,439`
*   Software package for automation [e154/smart-home (⭐101)](https://github.com/e154/smart-home) ☆`101`
*   Golang client library to Viessmann Vitotrol web service [maxatome/go-vitotrol (⭐25)](https://github.com/maxatome/go-vitotrol) ☆`25`

## Networking

<a id="networking--consensus"></a>
**Consensus**

*   Golang implementation of the Raft consensus protocol [hashicorp/raft (⭐9.2k)](https://github.com/hashicorp/raft) ☆`9,195`
*   Raft library for maintaining a replicated state machine [etcd-io/raft (⭐1.2k)](https://github.com/etcd-io/raft) ☆`1,184`
*   2PC and 3PC protocols for Go [vadiminshakov/committer (⭐45)](https://github.com/vadiminshakov/committer) ☆`45`

<a id="networking--dns"></a>
**DNS**

*   CoreDNS is a DNS server that chains plugins [coredns/coredns (⭐15k)](https://github.com/coredns/coredns) ☆`14,548`
*   DNS library in Go [miekg/dns (⭐8.8k)](https://github.com/miekg/dns) ☆`8,844`
*   DNS ad-blocker for local networks [0xERR0R/blocky (⭐7.4k)](https://github.com/0xERR0R/blocky) ☆`7,377`
*   Command-line DNS Client for Humans. Written in Golang [mr-karan/doggo (⭐4.6k)](https://github.com/mr-karan/doggo) ☆`4,601`
*   Simple mDNS client/server library in Golang [hashicorp/mdns (⭐1.4k)](https://github.com/hashicorp/mdns) ☆`1,411`
*   High-performance recursive DNS [semihalev/sdns (⭐1.1k)](https://github.com/semihalev/sdns) ☆`1,098`
*   Passive DNS Capture and Monitoring Toolkit [FenkoHQ/dnsmonster (⭐365)](https://github.com/FenkoHQ/dnsmonster) ☆`365`
*   PowerDNS API client library for Go (community project) [joeig/go-powerdns (⭐107)](https://github.com/joeig/go-powerdns) ☆`107`

<a id="networking--distributed-utilities"></a>
**Distributed Utilities**

*   Ultra-performant API gateway [luraproject/lura (⭐6.8k)](https://github.com/luraproject/lura) ☆`6,806`
*   Distributed map/reduce in Go [chrislusf/gleam (⭐3.6k)](https://github.com/chrislusf/gleam) ☆`3,570`
*   Simplified distributed locking implementation using Redis [bsm/redislock (⭐1.8k)](https://github.com/bsm/redislock) ☆`1,773`
*   A cloud native Kubernetes Global Balancer [k8gb-io/k8gb (⭐1.4k)](https://github.com/k8gb-io/k8gb) ☆`1,368`
*   Temporal Go SDK [temporalio/sdk-go (⭐1k)](https://github.com/temporalio/sdk-go) ☆`1,023`
*   Health checks library for Go [AppsFlyer/go-sundheit (⭐561)](https://github.com/AppsFlyer/go-sundheit) ☆`561`
*   Distributed batch data processing framework [capillariesio/capillaries (⭐73)](https://github.com/capillariesio/capillaries) ☆`73`
*   An PDU implementation in Go [pdupub/go-pdu (⭐50)](https://github.com/pdupub/go-pdu) ☆`50`
*   Consistent hashing implementation [mbrostami/consistenthash (⭐35)](https://github.com/mbrostami/consistenthash) ☆`35`

<a id="networking--http--proxy"></a>
**HTTP & Proxy**

*   Fast HTTP package for Go [valyala/fasthttp (⭐24k)](https://github.com/valyala/fasthttp) ☆`23,535`
*   An HTTP proxy library for Go [elazarl/goproxy (⭐6.8k)](https://github.com/elazarl/goproxy) ☆`6,787`
*   HTTP proxy handler and dialer [wzshiming/httpproxy (⭐33)](https://github.com/wzshiming/httpproxy) ☆`33`

<a id="networking--http-clients"></a>
**HTTP Clients**

*   Simple HTTP, REST, and SSE client library for Go [go-resty/resty (⭐12k)](https://github.com/go-resty/resty) ☆`11,838`
*   Simple Go HTTP client with Black Magic [imroc/req (⭐4.9k)](https://github.com/imroc/req) ☆`4,886`
*   An enhanced HTTP client for Go [gojek/heimdall (⭐2.8k)](https://github.com/gojek/heimdall) ☆`2,773`
*   Retryable HTTP client in Go [hashicorp/go-retryablehttp (⭐2.4k)](https://github.com/hashicorp/go-retryablehttp) ☆`2,367`
*   HTTP client with TLS fingerprint spoofing [bogdanfinn/tls-client (⭐2k)](https://github.com/bogdanfinn/tls-client) ☆`2,005`
*   A Go HTTP client library for creating and sending API requests [dghubble/sling (⭐1.7k)](https://github.com/dghubble/sling) ☆`1,721`
*   HTTP requests for Gophers [gophertools/requests (⭐1.7k)](https://github.com/gophertools/requests) ☆`1,667`
*   HTTP client to spoof TLS/JA3 fingerprint [Noooste/azuretls-client (⭐474)](https://github.com/Noooste/azuretls-client) ☆`474`
*   Fluent HTTP client for Go [opus-domini/fast-shot (⭐128)](https://github.com/opus-domini/fast-shot) ☆`128`
*   OpenTelemetry metrics for HTTP clients [NdoleStudio/go-otelroundtripper (⭐87)](https://github.com/NdoleStudio/go-otelroundtripper) ☆`87`
*   Powerful HTTP client for Go [go-zoox/fetch (⭐92)](https://github.com/go-zoox/fetch) ☆`92`
*   Axios-inspired HTTP client [rezmoss/axios4go (⭐39)](https://github.com/rezmoss/axios4go) ☆`39`
*   Current real-world user-agent faker for HTTP clients [lib4u/fake-useragent (⭐19)](https://github.com/lib4u/fake-useragent) ☆`19`

<a id="networking--servers"></a>
**Servers**

*   Multi-platform web server with HTTPS [caddyserver/caddy (⭐81k)](https://github.com/caddyserver/caddy) ☆`80,642`
*   Distributed key-value store [etcd-io/etcd (⭐53k)](https://github.com/etcd-io/etcd) ☆`52,934`
*   Full-featured SFTP/FTP/HTTP server [drakkan/sftpgo (⭐13k)](https://github.com/drakkan/sftpgo) ☆`13,018`
*   Lightweight webhook server [adnanh/webhook (⭐12k)](https://github.com/adnanh/webhook) ☆`12,301`
*   High-performance PHP application server [roadrunner-server/roadrunner (⭐8.5k)](https://github.com/roadrunner-server/roadrunner) ☆`8,529`
*   A Cloud Native traffic orchestration system. (CNCF Project) [easegress-io/easegress (⭐5.9k)](https://github.com/easegress-io/easegress) ☆`5,866`
*   Make SSH apps, just like that! [charmbracelet/wish (⭐5.6k)](https://github.com/charmbracelet/wish) ☆`5,648`
*   Enterprise-ready, Git native feature management solution [flipt-io/flipt (⭐5k)](https://github.com/flipt-io/flipt) ☆`4,973`
*   Open platform to collect and prioritize feedback [getfider/fider (⭐4.7k)](https://github.com/getfider/fider) ☆`4,699`
*   Web server with Lua and Markdown [xyproto/algernon (⭐3k)](https://github.com/xyproto/algernon) ☆`3,035`
*   Feature flagging and A/B testing [openflagr/flagr (⭐2.6k)](https://github.com/openflagr/flagr) ☆`2,622`
*   Open source feature flag solution [thomaspoignant/go-feature-flag (⭐2.2k)](https://github.com/thomaspoignant/go-feature-flag) ☆`2,176`
*   Executing shell commands via HTTP server [msoap/shell2http (⭐1.5k)](https://github.com/msoap/shell2http) ☆`1,525`
*   Open source Cloud Run alternative [openrundev/openrun (⭐1k)](https://github.com/openrundev/openrun) ☆`1,023`
*   The Next-Generation Webhooks Gateway. [webhookx-io/webhookx (⭐302)](https://github.com/webhookx-io/webhookx) ☆`302`
*   Prometheus proxy with tenant ID injection [blind-oracle/cortex-tenant (⭐143)](https://github.com/blind-oracle/cortex-tenant) ☆`143`
*   Web-Development 41, a static web server with live-reload [baalimago/wd-41 (⭐153)](https://github.com/baalimago/wd-41) ☆`153`
*   Stores Health Auto Export uploads in files or InfluxDB [irvinlim/apple-health-ingester (⭐117)](https://github.com/irvinlim/apple-health-ingester) ☆`117`
*   Self-hosted aggregator for health platforms [soma-intelligence/open-health-sync (⭐94)](https://github.com/soma-intelligence/open-health-sync) ☆`105`
*   A webhook receiver on steroids. [42atomys/webhooked (⭐43)](https://github.com/42atomys/webhooked) ☆`43`

<a id="networking--network-utilities"></a>
**Network Utilities**

*   Load testing and echo server [fortio/fortio (⭐3.7k)](https://github.com/fortio/fortio) ☆`3,747`
*   Download files from URLs [hashicorp/go-getter (⭐1.8k)](https://github.com/hashicorp/go-getter) ☆`1,828`
*   Dynamic DNS client for multiple providers [TimothyYe/godns (⭐1.8k)](https://github.com/TimothyYe/godns) ☆`1,786`
*   Download manager package [cavaliergopher/grab (⭐1.5k)](https://github.com/cavaliergopher/grab) ☆`1,485`
*   Go Library to Execute Commands Over SSH at Scale [yahoo/vssh (⭐987)](https://github.com/yahoo/vssh) ☆`985`
*   Cross-platform local peer discovery [schollz/peerdiscovery (⭐680)](https://github.com/schollz/peerdiscovery) ☆`679`
*   FTP server library for Go [fclairamb/ftpserverlib (⭐482)](https://github.com/fclairamb/ftpserverlib) ☆`482`
*   Personal DDNS client with Digital Ocean Networking DNS as backend. [skibish/ddns (⭐268)](https://github.com/skibish/ddns) ☆`268`
*   Balanced routing table [gaissmai/bart (⭐192)](https://github.com/gaissmai/bart) ☆`197`
*   Merge pcap files [assafmo/joincap (⭐217)](https://github.com/assafmo/joincap) ☆`216`
*   A library for working with IP addresses and networks in Go [c-robinson/iplib (⭐154)](https://github.com/c-robinson/iplib) ☆`154`
*   Manage IPTables forwards via CLI [alegrey91/fwdctl (⭐72)](https://github.com/alegrey91/fwdctl) ☆`72`

<a id="networking--p2p--torrent"></a>
**P2P & Torrent**

*   Full-featured BitTorrent client package and utilities [anacrolix/torrent (⭐6.2k)](https://github.com/anacrolix/torrent) ☆`6,162`
*   P2P-based container image distribution [dragonflyoss/dragonfly (⭐3.4k)](https://github.com/dragonflyoss/dragonfly) ☆`3,401`
*   BitTorrent client and library in Go [cenkalti/rain (⭐1.2k)](https://github.com/cenkalti/rain) ☆`1,158`
*   DHT for BitTorrent [anacrolix/dht (⭐364)](https://github.com/anacrolix/dht) ☆`364`

<a id="networking--protocols"></a>
**Protocols**

*   Pure Go implementation of the WebRTC API [pion/webrtc (⭐17k)](https://github.com/pion/webrtc) ☆`17,009`
*   A production-ready QUIC implementation in pure Go [quic-go/quic-go (⭐12k)](https://github.com/quic-go/quic-go) ☆`11,887`
*   Provides packet processing capabilities for Go [google/gopacket (⭐6.8k)](https://github.com/google/gopacket) ☆`6,793`
*   BGP implemented in the Go Programming Language [osrg/gobgp (⭐4.1k)](https://github.com/osrg/gobgp) ☆`4,130`
*   Fast websocket server and client [lxzan/gws (⭐1.8k)](https://github.com/lxzan/gws) ☆`1,810`
*   An SNMP library written in Go [gosnmp/gosnmp (⭐1.3k)](https://github.com/gosnmp/gosnmp) ☆`1,261`
*   RTSP client and server library for the Go programming language [bluenviron/gortsplib (⭐955)](https://github.com/bluenviron/gortsplib) ☆`955`
*   A go implementation of the STUN client (RFC 3489 and RFC 5389) [ccding/go-stun (⭐722)](https://github.com/ccding/go-stun) ☆`722`
*   GNXI Tools - gRPC Network Management/Operations Interface Tools [google/gnxi (⭐288)](https://github.com/google/gnxi) ☆`288`
*   PostgreSQL wire protocol for Go [jeroenrinzema/psql-wire (⭐243)](https://github.com/jeroenrinzema/psql-wire) ☆`243`
*   Build LDAP services w/ Go [jimlambrt/gldap (⭐122)](https://github.com/jimlambrt/gldap) ☆`122`
*   Extensible MQTT for embedded systems [soypat/natiu-mqtt (⭐106)](https://github.com/soypat/natiu-mqtt) ☆`106`

<a id="networking--rpc"></a>
**RPC**

*   The Go language implementation of gRPC. HTTP/2 based RPC [grpc/grpc-go (⭐23k)](https://github.com/grpc/grpc-go) ☆`23,163`
*   Two-way RPC with broadcast support [lesismal/arpc (⭐1.1k)](https://github.com/lesismal/arpc) ☆`1,090`
*   A simple go implementation of json rpc 2.0 client over http [ybbus/jsonrpc (⭐372)](https://github.com/ybbus/jsonrpc) ☆`371`
*   The jsonrpc package helps implement of JSON-RPC 2.0 [osamingo/jsonrpc (⭐192)](https://github.com/osamingo/jsonrpc) ☆`192`

<a id="networking--ssh--sftp"></a>
**SSH & SFTP**

*   Easy SSH servers in Golang [gliderlabs/ssh (⭐4.2k)](https://github.com/gliderlabs/ssh) ☆`4,205`
*   SFTP support for the go.crypto/ssh package [pkg/sftp (⭐1.7k)](https://github.com/pkg/sftp) ☆`1,673`
*   Windows remote command library [masterzen/winrm (⭐485)](https://github.com/masterzen/winrm) ☆`485`

<a id="networking--tcpudp-frameworks"></a>
**TCP/UDP Frameworks**

*   High-performance event-loop network [panjf2000/gnet (⭐11k)](https://github.com/panjf2000/gnet) ☆`11,281`
*   Reliable UDP library for Go, with error correction [xtaci/kcp-go (⭐4.6k)](https://github.com/xtaci/kcp-go) ☆`4,565`
*   High-performance I/O framework [cloudwego/netpoll (⭐4.6k)](https://github.com/cloudwego/netpoll) ☆`4,622`
*   High-performance network library [lesismal/nbio (⭐2.8k)](https://github.com/lesismal/nbio) ☆`2,754`
*   High-performance, minimalist async-io (proactor) networking for Golang. [xtaci/gaio (⭐916)](https://github.com/xtaci/gaio) ☆`916`
*   High performance net library for game server [fish-tennis/gnet (⭐27)](https://github.com/fish-tennis/gnet) ☆`27`

<a id="networking--vpn--tunneling"></a>
**VPN & Tunneling**

*   Reverse proxy for a server behind NAT [fatedier/frp (⭐111k)](https://github.com/fatedier/frp) ☆`111,380`
*   Self-hosted control server for Tailscale [juanfont/headscale (⭐47k)](https://github.com/juanfont/headscale) ☆`47,603`
*   The easiest, most secure way to use WireGuard and 2FA. [tailscale/tailscale (⭐41k)](https://github.com/tailscale/tailscale) ☆`42,166`
*   Mesh network across machines you control [netbirdio/netbird (⭐32k)](https://github.com/netbirdio/netbird) ☆`32,471`
*   Overlay network for hosts you control [slackhq/nebula (⭐19k)](https://github.com/slackhq/nebula) ☆`18,700`
*   Cloudflare Tunnel client [cloudflare/cloudflared (⭐17k)](https://github.com/cloudflare/cloudflared) ☆`17,171`
*   TUN to SOCKS proxy [xjasonlyu/tun2socks (⭐5.6k)](https://github.com/xjasonlyu/tun2socks) ☆`5,629`
*   Secure TCP/UDP tunneling with TLS [NodePassProject/nodepass (⭐305)](https://github.com/NodePassProject/nodepass) ☆`304`

## Queues & Pub/Sub

<a id="queues--pubsub--brokers"></a>
**Brokers**

*   High-performance NATS message server [nats-io/nats-server (⭐21k)](https://github.com/nats-io/nats-server) ☆`21,470`
*   High-performance pub/sub broker [emitter-io/emitter (⭐4k)](https://github.com/emitter-io/emitter) ☆`4,008`
*   Embeddable MQTT v5 broker [mochi-mqtt/server (⭐2k)](https://github.com/mochi-mqtt/server) ☆`1,976`

<a id="queues--pubsub--clients--libraries"></a>
**Clients & Libraries**

*   Simple, reliable, and efficient distributed task queue in Go [hibiken/asynq (⭐14k)](https://github.com/hibiken/asynq) ☆`13,914`
*   Sarama is a Go library for Apache Kafka. [IBM/sarama (⭐13k)](https://github.com/IBM/sarama) ☆`12,523`
*   Scalable real-time messaging server [centrifugal/centrifugo (⭐11k)](https://github.com/centrifugal/centrifugo) ☆`11,163`
*   Building event-driven applications the easy way in Go. [ThreeDotsLabs/watermill (⭐10k)](https://github.com/ThreeDotsLabs/watermill) ☆`10,001`
*   A push notification server written in Go (Golang). [appleboy/gorush (⭐8.8k)](https://github.com/appleboy/gorush) ☆`8,812`
*   Async task queue with message passing [RichardKnop/machinery (⭐8k)](https://github.com/RichardKnop/machinery) ☆`7,976`
*   Golang client for NATS, the cloud native messaging system. [nats-io/nats.go (⭐6.8k)](https://github.com/nats-io/nats.go) ☆`6,837`
*   Server-Sent Events hub [dunglas/mercure (⭐5.4k)](https://github.com/dunglas/mercure) ☆`5,386`
*   Confluent's Apache Kafka Golang client [confluentinc/confluent-kafka-go (⭐5.2k)](https://github.com/confluentinc/confluent-kafka-go) ☆`5,176`
*   Minimalist websocket framework for Go [olahol/melody (⭐4.1k)](https://github.com/olahol/melody) ☆`4,075`
*   Apple Push Notification Service [sideshow/apns2 (⭐3.2k)](https://github.com/sideshow/apns2) ☆`3,186`
*   Kafka stream processing library [lovoo/goka (⭐2.6k)](https://github.com/lovoo/goka) ☆`2,553`
*   An AMQP 0-9-1 Go client maintained by the RabbitMQ team [rabbitmq/amqp091-go (⭐2k)](https://github.com/rabbitmq/amqp091-go) ☆`2,048`
*   Fast pattern-matching library [timbray/quamina (⭐513)](https://github.com/timbray/quamina) ☆`513`
*   A simple pubsub package for go. [cskr/pubsub (⭐453)](https://github.com/cskr/pubsub) ☆`453`
*   RabbitMQ wire tap and swiss army knife [jandelgado/rabtap (⭐289)](https://github.com/jandelgado/rabtap) ☆`289`
*   Mediator pattern for CQRS [mehdihadeli/Go-MediatR (⭐281)](https://github.com/mehdihadeli/Go-MediatR) ☆`281`
*   Zero-dep message queue library [goptics/varmq (⭐209)](https://github.com/goptics/varmq) ☆`210`
*   Transactional outbox pattern [oagudo/outbox (⭐140)](https://github.com/oagudo/outbox) ☆`140`
*   RESTful async task queue server [hyperonym/ratus (⭐127)](https://github.com/hyperonym/ratus) ☆`127`
*   High-performance Go event bus with a decision layer [Protocol-Lattice/GoEventBus (⭐77)](https://github.com/Protocol-Lattice/GoEventBus) ☆`77`
*   RES Service protocol library for Go [jirenius/go-res (⭐70)](https://github.com/jirenius/go-res) ☆`70`
*   High-performance rule matching [SchwarzDigits/hypermatch (⭐42)](https://github.com/SchwarzDigits/hypermatch) ☆`42`

## Science

*   Numeric libraries for Go [gonum/gonum (⭐8.5k)](https://github.com/gonum/gonum) ☆`8,465`
*   Plotting and visualization [gonum/plot (⭐3k)](https://github.com/gonum/plot) ☆`2,970`
*   2D geometry types and utilities [paulmach/orb (⭐1.1k)](https://github.com/paulmach/orb) ☆`1,147`
*   Digital Signal Processing for Go [madelynnblue/go-dsp (⭐913)](https://github.com/madelynnblue/go-dsp) ☆`913`
*   Synthetic biology library for Go [bebop/poly (⭐739)](https://github.com/bebop/poly) ☆`739`
*   TextRank summarization and keyphrase extraction [DavidBelicza/TextRank (⭐225)](https://github.com/DavidBelicza/TextRank) ☆`225`
*   Generic graph algorithms library [hmdsefi/gograph (⭐157)](https://github.com/hmdsefi/gograph) ☆`157`
*   Generate hexadecimal Pi digits [claygod/PiHex (⭐20)](https://github.com/claygod/PiHex) ☆`20`

## Scripting

<a id="scripting--embeddable-languages"></a>
**Embeddable Languages**

*   The modern PHP app server [php/frankenphp (⭐12k)](https://github.com/php/frankenphp) ☆`11,620`
*   Expression evaluation for Go [expr-lang/expr (⭐8.1k)](https://github.com/expr-lang/expr) ☆`8,122`
*   ECMAScript engine in pure Go [dop251/goja (⭐7.2k)](https://github.com/dop251/goja) ☆`7,248`
*   Lua VM and compiler in Go [yuin/gopher-lua (⭐7k)](https://github.com/yuin/gopher-lua) ☆`7,026`
*   Fast script language for Go [d5/tengo (⭐3.8k)](https://github.com/d5/tengo) ☆`3,850`
*   Lua VM in Go [Shopify/go-lua (⭐3.5k)](https://github.com/Shopify/go-lua) ☆`3,473`
*   Common Expression Language for Go [cel-expr/cel-go (⭐3.2k)](https://github.com/cel-expr/cel-go) ☆`3,188`
*   Starlark config language in Go [google/starlark-go (⭐2.8k)](https://github.com/google/starlark-go) ☆`2,821`
*   Polyglot programming runtime [metacall/core (⭐1.8k)](https://github.com/metacall/core) ☆`1,848`
*   The Wa Programming Language [wa-lang/wa (⭐1.8k)](https://github.com/wa-lang/wa) ☆`1,772`
*   Scriptable interpreter in Go [mattn/anko (⭐1.6k)](https://github.com/mattn/anko) ☆`1,590`
*   Expression evaluation in Go [PaesslerAG/gval (⭐822)](https://github.com/PaesslerAG/gval) ☆`822`
*   Prolog scripting engine for Go [ichiban/prolog (⭐742)](https://github.com/ichiban/prolog) ☆`743`
*   Lua C API bindings for Go [aarzilli/golua (⭐702)](https://github.com/aarzilli/golua) ☆`702`
*   Starlark wrapper with batteries [1set/starlet (⭐51)](https://github.com/1set/starlet) ☆`51`

<a id="scripting--code-generators"></a>
**Code Generators**

*   Generate Go code from OpenAPI 3 specs [oapi-codegen/oapi-codegen (⭐8.7k)](https://github.com/oapi-codegen/oapi-codegen) ☆`8,717`
*   Code generator for Go [dave/jennifer (⭐3.6k)](https://github.com/dave/jennifer) ☆`3,643`
*   Generate interface decorators [hexdigest/gowrap (⭐1.3k)](https://github.com/hexdigest/gowrap) ☆`1,344`
*   Enum generator for Go [abice/go-enum (⭐967)](https://github.com/abice/go-enum) ☆`968`
*   Generate type-safe converters [jmattheis/goverter (⭐890)](https://github.com/jmattheis/goverter) ☆`890`
*   Code generation tools for Go [rjeczalik/interfaces (⭐431)](https://github.com/rjeczalik/interfaces) ☆`431`
*   Copy values between types [switchupcb/copygen (⭐406)](https://github.com/switchupcb/copygen) ☆`406`
*   Type-to-type copy code generator [reedom/convergen (⭐51)](https://github.com/reedom/convergen) ☆`51`

## Security

<a id="security--certificates"></a>
**Certificates**

*   Let's Encrypt/ACME client and library written in Go [go-acme/lego (⭐10k)](https://github.com/go-acme/lego) ☆`10,145`
*   Private certificate authority and ACME server [smallstep/certificates (⭐9.2k)](https://github.com/smallstep/certificates) ☆`9,208`
*   Automatic HTTPS certificate management [caddyserver/certmagic (⭐5.6k)](https://github.com/caddyserver/certmagic) ☆`5,638`
*   Apache htpasswd Parser for Go. [tg123/go-htpasswd (⭐50)](https://github.com/tg123/go-htpasswd) ☆`50`
*   SSL certificate abstraction [adrianosela/sslmgr (⭐33)](https://github.com/adrianosela/sslmgr) ☆`33`

<a id="security--cryptography"></a>
**Cryptography**

*   Simple encryption tool [FiloSottile/age (⭐25k)](https://github.com/FiloSottile/age) ☆`25,201`
*   Zanzibar-inspired permissions DB [authzed/spicedb (⭐7.3k)](https://github.com/authzed/spicedb) ☆`7,311`
*   Encrypted overlay filesystem written in Go [rfjakob/gocryptfs (⭐4.8k)](https://github.com/rfjakob/gocryptfs) ☆`4,866`
*   Software sandbox for storage of sensitive information in memory. [awnumar/memguard (⭐2.8k)](https://github.com/awnumar/memguard) ☆`2,773`
*   Cryptographic framework for data protection [cossacklabs/themis (⭐2k)](https://github.com/cossacklabs/themis) ☆`1,987`
*   A simple, semantic and developer-friendly crypto package for golang [dromara/dongle (⭐1.1k)](https://github.com/dromara/dongle) ☆`1,104`
*   Fast and secure initramfs generator [anatol/booster (⭐698)](https://github.com/anatol/booster) ☆`697`
*   Pure Go implementation of the NaCL set of API's [kevinburke/nacl (⭐552)](https://github.com/kevinburke/nacl) ☆`552`
*   Encrypt/decrypt using ssh keys [ssh-vault/ssh-vault (⭐512)](https://github.com/ssh-vault/ssh-vault) ☆`512`
*   Secure decentralized networking [number571/go-peer (⭐327)](https://github.com/number571/go-peer) ☆`327`
*   Extended Vault API and CLI [lingrino/vaku (⭐161)](https://github.com/lingrino/vaku) ☆`161`
*   Pure Golang library to manage LUKS partitions [anatol/luks.go (⭐100)](https://github.com/anatol/luks.go) ☆`100`
*   Unified password hashing [zitadel/passwap (⭐79)](https://github.com/zitadel/passwap) ☆`79`
*   Argon2 password hashing [andskur/argon2-hashing (⭐25)](https://github.com/andskur/argon2-hashing) ☆`25`

<a id="security--waf--protection"></a>
**WAF & Protection**

*   Cameradar hacks its way into RTSP videosurveillance cameras [Ullaakut/cameradar (⭐5.5k)](https://github.com/Ullaakut/cameradar) ☆`5,455`
*   ModSecurity-compatible WAF in Go [corazawaf/coraza (⭐4.2k)](https://github.com/corazawaf/coraza) ☆`4,171`
*   AI-powered honeypot framework [beelzebub-labs/beelzebub (⭐2.3k)](https://github.com/beelzebub-labs/beelzebub) ☆`2,350`
*   Captcha of base64 image string [mojocn/base64Captcha (⭐2.4k)](https://github.com/mojocn/base64Captcha) ☆`2,359`
*   HTTP middleware for Go that facilitates some quick security wins. [unrolled/secure (⭐2.4k)](https://github.com/unrolled/secure) ☆`2,363`
*   Database security proxy [cossacklabs/acra (⭐1.5k)](https://github.com/cossacklabs/acra) ☆`1,512`
*   Secure vault for PII/PHI/KYC records [securitybunker/databunker (⭐1.5k)](https://github.com/securitybunker/databunker) ☆`1,505`
*   Go bindings for YARA [hillu/go-yara (⭐391)](https://github.com/hillu/go-yara) ☆`391`
*   Easy captcha library [steambap/captcha (⭐163)](https://github.com/steambap/captcha) ☆`163`

<a id="security--zero-trust"></a>
**Zero Trust**

*   Code signing and transparency for containers and binaries [sigstore/cosign (⭐6.6k)](https://github.com/sigstore/cosign) ☆`6,583`
*   Zero trust networking platform [openziti/ziti (⭐4.6k)](https://github.com/openziti/ziti) ☆`4,611`
*   The SPIFFE Runtime Environment [spiffe/spire (⭐2.7k)](https://github.com/spiffe/spire) ☆`2,697`
*   SPIFFE plus Vault for secretless authentication [philips-labs/spiffe-vault (⭐101)](https://github.com/philips-labs/spiffe-vault) ☆`101`

## Testing & Quality

<a id="testing--quality--benchmarks"></a>
**Benchmarks**

*   Web framework benchmarks [smallnest/go-web-framework-benchmark (⭐2.1k)](https://github.com/smallnest/go-web-framework-benchmark) ☆`2,126`
*   Serialization benchmarks for Go [alecthomas/go\_serialization\_benchmarks (⭐1.6k)](https://github.com/alecthomas/go_serialization_benchmarks) ☆`1,624`
*   Go(lang) benchmarks - (measure the speed of golang) [SimonWaldherr/golang-benchmarks (⭐144)](https://github.com/SimonWaldherr/golang-benchmarks) ☆`144`

<a id="testing--quality--code-analysis"></a>
**Code Analysis**

*   Fast linters runner for Go [golangci/golangci-lint (⭐20k)](https://github.com/golangci/golangci-lint) ☆`19,626`
*   Fast code counter and stats [boyter/scc (⭐9k)](https://github.com/boyter/scc) ☆`8,974`
*   Fast, extensible Go linter [revive-lint/revive (⭐5.6k)](https://github.com/revive-lint/revive) ☆`5,587`
*   Errcheck checks that you checked errors. [kisielk/errcheck (⭐2.5k)](https://github.com/kisielk/errcheck) ☆`2,535`
*   The most opinionated Go source code linter for code audit. [go-critic/go-critic (⭐2.1k)](https://github.com/go-critic/go-critic) ☆`2,085`
*   Fast OpenAPI linter [daveshanley/vacuum (⭐1.2k)](https://github.com/daveshanley/vacuum) ☆`1,174`
*   Remove unnecessary type conversions [mdempsky/unconvert (⭐390)](https://github.com/mdempsky/unconvert) ☆`389`
*   Check errors are wrapped [tomarrell/wrapcheck (⭐375)](https://github.com/tomarrell/wrapcheck) ☆`376`
*   Code clone detection tool [mibk/dupl (⭐374)](https://github.com/mibk/dupl) ☆`374`
*   Show status of Go repositories [shurcooL/gostatus (⭐246)](https://github.com/shurcooL/gostatus) ☆`246`
*   Linter for testify usage [Antonboom/testifylint (⭐173)](https://github.com/Antonboom/testifylint) ☆`173`
*   Detect nested contexts in loops [Crocmagnon/fatcontext (⭐83)](https://github.com/Crocmagnon/fatcontext) ☆`83`
*   Parallelized Gherkin formatter [antham/ghokin (⭐59)](https://github.com/antham/ghokin) ☆`59`
*   Go msort - linter that sorts methods [borovikovd/gomsort (⭐26)](https://github.com/borovikovd/gomsort) ☆`26`
*   Linter for stdlib variables usage [sashamelentyev/usestdlibvars (⭐48)](https://github.com/sashamelentyev/usestdlibvars) ☆`48`

<a id="testing--quality--mock"></a>
**Mock**

*   Mock code autogenerator for Go [vektra/mockery (⭐7.2k)](https://github.com/vektra/mockery) ☆`7,184`
*   SQL mock driver for testing [DATA-DOG/go-sqlmock (⭐6.6k)](https://github.com/DATA-DOG/go-sqlmock) ☆`6,569`
*   Random fake data generator written in go [brianvoe/gofakeit (⭐5.4k)](https://github.com/brianvoe/gofakeit) ☆`5,411`
*   GoMock is a mocking framework for the Go programming language. [uber-go/mock (⭐3.4k)](https://github.com/uber-go/mock) ☆`3,440`
*   API simulation and virtualization [SpectoLabs/hoverfly (⭐2.5k)](https://github.com/SpectoLabs/hoverfly) ☆`2,539`
*   Interface mocking via go generate [matryer/moq (⭐2.2k)](https://github.com/matryer/moq) ☆`2,204`
*   HTTP mocking for Go [jarcoal/httpmock (⭐2.1k)](https://github.com/jarcoal/httpmock) ☆`2,080`
*   Generate type-safe test doubles [maxbrunsfeld/counterfeiter (⭐1.2k)](https://github.com/maxbrunsfeld/counterfeiter) ☆`1,151`
*   Powerful mock generator [gojuno/minimock (⭐753)](https://github.com/gojuno/minimock) ☆`753`
*   Transaction-isolated SQL driver [DATA-DOG/go-txdb (⭐748)](https://github.com/DATA-DOG/go-txdb) ☆`748`
*   Pgx mock driver for testing [pashagolub/pgxmock (⭐601)](https://github.com/pashagolub/pgxmock) ☆`600`
*   All-in-one Go testing library [xhd2015/xgo (⭐431)](https://github.com/xhd2015/xgo) ☆`431`
*   Record and replay HTTP interactions [seborama/govcr (⭐200)](https://github.com/seborama/govcr) ☆`200`
*   SMTP mock server for testing [mocktools/go-smtp-mock (⭐170)](https://github.com/mocktools/go-smtp-mock) ☆`170`
*   Go wrapper for LocalStack [elgohr/go-localstack (⭐88)](https://github.com/elgohr/go-localstack) ☆`88`

<a id="testing--quality--performance"></a>
**Performance**

*   Distributed tracing platform [jaegertracing/jaeger (⭐24k)](https://github.com/jaegertracing/jaeger) ☆`23,585`
*   Kubernetes-native observability [pixie-io/pixie (⭐6.6k)](https://github.com/pixie-io/pixie) ☆`6,573`
*   Visualize Go runtime metrics [arl/statsviz (⭐3.6k)](https://github.com/arl/statsviz) ☆`3,644`
*   Add trace spans to Go functions [nikolaydubina/go-instrument (⭐303)](https://github.com/nikolaydubina/go-instrument) ☆`303`
*   Manual memory management for Go [joetifa2003/mm-go (⭐196)](https://github.com/joetifa2003/mm-go) ☆`196`

<a id="testing--quality--browser-automation"></a>
**Browser Automation**

*   Chrome DevTools Protocol driver [chromedp/chromedp (⭐13k)](https://github.com/chromedp/chromedp) ☆`13,435`
*   Chrome DevTools driver for scraping [go-rod/rod (⭐7.2k)](https://github.com/go-rod/rod) ☆`7,177`
*   Web screenshot utility with Chrome [sensepost/gowitness (⭐4.6k)](https://github.com/sensepost/gowitness) ☆`4,608`
*   Browser automation for Chromium, Firefox, WebKit [mxschmitt/playwright-go (⭐3.6k)](https://github.com/mxschmitt/playwright-go) ☆`3,558`
*   Chrome DevTools Protocol bindings [mafredri/cdp (⭐794)](https://github.com/mafredri/cdp) ☆`794`

<a id="testing--quality--testing-frameworks"></a>
**Testing Frameworks**

*   Assertions and mocks for testing [stretchr/testify (⭐26k)](https://github.com/stretchr/testify) ☆`26,267`
*   API testing with auto mocks [keploy/keploy (⭐20k)](https://github.com/keploy/keploy) ☆`20,511`
*   TCP proxy for chaos testing [Shopify/toxiproxy (⭐13k)](https://github.com/Shopify/toxiproxy) ☆`12,637`
*   Docker containers for integration tests [testcontainers/testcontainers-go (⭐5.1k)](https://github.com/testcontainers/testcontainers-go) ☆`5,075`
*   Package for comparing Go values in tests [google/go-cmp (⭐4.7k)](https://github.com/google/go-cmp) ☆`4,680`
*   Cucumber for golang [cucumber/godog (⭐2.7k)](https://github.com/cucumber/godog) ☆`2,702`
*   End-to-end HTTP and REST API testing for Go. [gavv/httpexpect (⭐2.7k)](https://github.com/gavv/httpexpect) ☆`2,722`
*   Test with ephemeral Docker containers [orlangure/gnomock (⭐1.5k)](https://github.com/orlangure/gnomock) ☆`1,484`
*   Record and replay HTTP for tests [dnaeon/go-vcr (⭐1.4k)](https://github.com/dnaeon/go-vcr) ☆`1,400`
*   Embedded PostgreSQL for testing [fergusstrange/embedded-postgres (⭐1.3k)](https://github.com/fergusstrange/embedded-postgres) ☆`1,270`
*   Rails-like test fixtures for Go [go-testfixtures/testfixtures (⭐1.2k)](https://github.com/go-testfixtures/testfixtures) ☆`1,241`
*   API testing for HTTP and gRPC [chapar-rest/chapar (⭐769)](https://github.com/chapar-rest/chapar) ☆`769`
*   Testing utilities for Go [gotestyourself/gotest.tools (⭐579)](https://github.com/gotestyourself/gotest.tools) ☆`579`
*   Flexible deep comparison in tests [maxatome/go-testdeep (⭐467)](https://github.com/maxatome/go-testdeep) ☆`466`
*   Testing API Handler written in Golang. [appleboy/gofight (⭐445)](https://github.com/appleboy/gofight) ☆`445`
*   End to end functional test and automation framework [viant/endly (⭐268)](https://github.com/viant/endly) ☆`268`
*   An enjoyable golang test framework. [ysmood/got (⭐266)](https://github.com/ysmood/got) ☆`266`
*   JSON assertion library for tests [kinbiko/jsonassert (⭐145)](https://github.com/kinbiko/jsonassert) ☆`145`
*   The Go test helper for minimalists [earthboundkid/be (⭐135)](https://github.com/earthboundkid/be) ☆`135`
*   Behaviour Driven Development tests generator for Golang [hedhyw/gherkingen (⭐99)](https://github.com/hedhyw/gherkingen) ☆`99`
*   GoCrest - Hamcrest-like matchers for Go [corbym/gocrest (⭐107)](https://github.com/corbym/gocrest) ☆`107`
*   Generate test certificates on the fly [madflojo/testcerts (⭐84)](https://github.com/madflojo/testcerts) ☆`84`
*   Datastore Testibility [viant/dsunit (⭐47)](https://github.com/viant/dsunit) ☆`47`
*   A Go library help testing your RESTful API application [go-restit/restit (⭐54)](https://github.com/go-restit/restit) ☆`54`
*   Pytest-inspired fixture caching for Go tests [rekby/fixenv (⭐35)](https://github.com/rekby/fixenv) ☆`35`
*   Docker wrapper for testing [abecodes/dft (⭐19)](https://github.com/abecodes/dft) ☆`19`

<a id="testing--quality--testing-utilities"></a>
**Testing Utilities**

*   Failpoint implementation for Go [pingcap/failpoint (⭐902)](https://github.com/pingcap/failpoint) ☆`903`

<a id="testing--quality--validation"></a>
**Validation**

*   Struct and field validation for Go [go-playground/validator (⭐20k)](https://github.com/go-playground/validator) ☆`20,256`
*   Zod-inspired schema validation [Oudwins/zog (⭐1.2k)](https://github.com/Oudwins/zog) ☆`1,226`
*   Struct and data validation [gookit/validate (⭐1.2k)](https://github.com/gookit/validate) ☆`1,167`
*   Struct validation using tags [twharmon/govalid (⭐120)](https://github.com/twharmon/govalid) ☆`120`
*   Check digit algorithms [osamingo/checkdigit (⭐114)](https://github.com/osamingo/checkdigit) ☆`114`
*   Request validation package [marrow16/valix (⭐32)](https://github.com/marrow16/valix) ☆`32`

## Text & NLP

<a id="text--nlp--formatters"></a>
**Formatters**

*   Human-friendly unit formatting [dustin/go-humanize (⭐4.9k)](https://github.com/dustin/go-humanize) ☆`4,863`
*   SQL data wrangler [neilotoole/sq (⭐2.6k)](https://github.com/neilotoole/sq) ☆`2,595`
*   Address handling for Go [bojanz/address (⭐86)](https://github.com/bojanz/address) ☆`86`

<a id="text--nlp--markup-languages"></a>
**Markup Languages**

*   Markdown parser for Go [yuin/goldmark (⭐5.2k)](https://github.com/yuin/goldmark) ☆`5,158`
*   TOML parser with reflection [BurntSushi/toml (⭐5k)](https://github.com/BurntSushi/toml) ☆`5,042`
*   Convert HTML to Markdown [JohannesKaufmann/html-to-markdown (⭐3.9k)](https://github.com/JohannesKaufmann/html-to-markdown) ☆`3,870`
*   TOML library for Go [pelletier/go-toml (⭐2k)](https://github.com/pelletier/go-toml) ☆`2,014`
*   XPath for HTML queries [antchfx/htmlquery (⭐785)](https://github.com/antchfx/htmlquery) ☆`785`
*   Universal format converter [mmalcek/bafi (⭐117)](https://github.com/mmalcek/bafi) ☆`117`

<a id="text--nlp--miscellaneous"></a>
**Miscellaneous**

*   Rune width for terminals [mattn/go-runewidth (⭐733)](https://github.com/mattn/go-runewidth) ☆`734`
*   Flexible regex constructor [hedhyw/rex (⭐212)](https://github.com/hedhyw/rex) ☆`212`
*   Swear filter for Go [JoshuaDoes/gofuckyourself (⭐72)](https://github.com/JoshuaDoes/gofuckyourself) ☆`72`

<a id="text--nlp--morphological-analyzers"></a>
**Morphological Analyzers**

*   Japanese morphological analyzer [ikawaha/kagome (⭐994)](https://github.com/ikawaha/kagome) ☆`997`
*   Rapid Keyword Extraction in Go [afjoseph/RAKE.Go (⭐124)](https://github.com/afjoseph/RAKE.Go) ☆`124`
*   VADER sentiment analysis [jonreiter/govader (⭐55)](https://github.com/jonreiter/govader) ☆`55`

<a id="text--nlp--parsersencodersdecoders"></a>
**Parsers/Encoders/Decoders**

*   Shell parser and formatter [mvdan/sh (⭐9.3k)](https://github.com/mvdan/sh) ☆`9,311`
*   Parse RSS, Atom, JSON feeds [mmcdole/gofeed (⭐2.9k)](https://github.com/mmcdole/gofeed) ☆`2,893`
*   Encode structs to URL query strings [google/go-querystring (⭐2.1k)](https://github.com/google/go-querystring) ☆`2,146`
*   Natural language date parser [olebedev/when (⭐1.5k)](https://github.com/olebedev/when) ☆`1,467`
*   NMEA sentence parser [adrianmo/go-nmea (⭐268)](https://github.com/adrianmo/go-nmea) ☆`269`
*   Dump any Go variable [yassinebenaid/godump (⭐223)](https://github.com/yassinebenaid/godump) ☆`223`
*   EditorConfig core in Go [editorconfig/editorconfig-core-go (⭐160)](https://github.com/editorconfig/editorconfig-core-go) ☆`160`
*   Tokenizer/lexer for Go [bzick/tokenizer (⭐144)](https://github.com/bzick/tokenizer) ☆`144`
*   VCard parser and formatter [emersion/go-vcard (⭐130)](https://github.com/emersion/go-vcard) ☆`129`

<a id="text--nlp--scrapers"></a>
**Scrapers**

*   Web scraping framework for Go [gocolly/colly (⭐26k)](https://github.com/gocolly/colly) ☆`25,616`
*   JQuery-like HTML manipulation [PuerkitoBio/goquery (⭐15k)](https://github.com/PuerkitoBio/goquery) ☆`15,000`
*   Extract URLs from text [mvdan/xurls (⭐1.3k)](https://github.com/mvdan/xurls) ☆`1,270`
*   The unix-way web crawler [s0rg/crawley (⭐342)](https://github.com/s0rg/crawley) ☆`342`

<a id="text--nlp--text-analysis"></a>
**Text Analysis**

*   Text/numeric/geo/vector indexing library [blevesearch/bleve (⭐11k)](https://github.com/blevesearch/bleve) ☆`11,280`
*   Trie for extremely fast prefix search [derekparker/trie (⭐797)](https://github.com/derekparker/trie) ☆`797`
*   Go implementation to calculate Levenshtein Distance. [agnivade/levenshtein (⭐483)](https://github.com/agnivade/levenshtein) ☆`483`
*   Adaptive Radix Trees implemented in Go [plar/go-adaptive-radix-tree (⭐413)](https://github.com/plar/go-adaptive-radix-tree) ☆`413`
*   Multi-String Pattern Matching Algorithm Using TrieNode [BlackRabbitt/mspm (⭐31)](https://github.com/BlackRabbitt/mspm) ☆`31`

<a id="text--nlp--tokenizers"></a>
**Tokenizers**

*   Multilingual text segmentation [go-ego/gse (⭐2.9k)](https://github.com/go-ego/gse) ☆`2,857`

<a id="text--nlp--translation"></a>
**Translation**

*   Translate Go programs [nicksnyder/go-i18n (⭐3.6k)](https://github.com/nicksnyder/go-i18n) ☆`3,554`
*   GNU gettext for Go [leonelquinteros/gotext (⭐517)](https://github.com/leonelquinteros/gotext) ☆`517`
*   Gettext-based translation library [vorlif/spreak (⭐94)](https://github.com/vorlif/spreak) ☆`94`
*   Cyrillic to Latin transliteration [mehanizm/iuliia-go (⭐56)](https://github.com/mehanizm/iuliia-go) ☆`56`

## Third-party APIs

<a id="third-party-apis--cloud-provider-apis"></a>
**Cloud Provider APIs**

*   Google Cloud Client Libraries for Go. [googleapis/google-cloud-go (⭐4.6k)](https://github.com/googleapis/google-cloud-go) ☆`4,559`
*   Auto-generated Google APIs for Go. [googleapis/google-api-go-client (⭐4.5k)](https://github.com/googleapis/google-api-go-client) ☆`4,503`
*   AWS SDK for the Go programming language. [aws/aws-sdk-go-v2 (⭐3.7k)](https://github.com/aws/aws-sdk-go-v2) ☆`3,704`
*   High-performance object storage [minio/minio-go (⭐3k)](https://github.com/minio/minio-go) ☆`3,028`
*   Simple AWS S3 library using REST [rhnvrm/simples3 (⭐217)](https://github.com/rhnvrm/simples3) ☆`217`
*   Go app + library to fetch what's new from AWS [circa10a/go-aws-news (⭐18)](https://github.com/circa10a/go-aws-news) ☆`18`
*   AWS Encryption SDK for Go [chainifynet/aws-encryption-sdk-go (⭐23)](https://github.com/chainifynet/aws-encryption-sdk-go) ☆`23`

<a id="third-party-apis--other-apis"></a>
**Other APIs**

*   Go library to access geocoding and reverse geocoding APIs [codingsince1985/geo-golang (⭐554)](https://github.com/codingsince1985/geo-golang) ☆`553`
*   Wrapper for TMDb API [cyruzin/golang-tmdb (⭐173)](https://github.com/cyruzin/golang-tmdb) ☆`173`
*   Go wrapper for the Pushover API [gregdel/pushover (⭐157)](https://github.com/gregdel/pushover) ☆`157`
*   Embedded OpenAPI documentation [mvrilo/go-redoc (⭐94)](https://github.com/mvrilo/go-redoc) ☆`94`
*   Simple Asterisk Manager Interface (AMI) library fo golang [staskobzar/goami2 (⭐22)](https://github.com/staskobzar/goami2) ☆`22`

<a id="third-party-apis--productivity-apis"></a>
**Productivity APIs**

*   The golang fuzzy-find cli jira interface [mk-5/fjira (⭐272)](https://github.com/mk-5/fjira) ☆`272`
*   Trello API wrapper for Go [adlio/trello (⭐228)](https://github.com/adlio/trello) ☆`228`
*   Atlassian Cloud API client [ctreminiom/go-atlassian (⭐218)](https://github.com/ctreminiom/go-atlassian) ☆`218`
*   SharePoint SDK for Go [koltyakov/gosip (⭐171)](https://github.com/koltyakov/gosip) ☆`171`
*   Database on top of Google Sheets [FreeLeh/GoFreeDB (⭐91)](https://github.com/FreeLeh/GoFreeDB) ☆`91`
*   Simple golang airtable API wrapper [mehanizm/airtable (⭐85)](https://github.com/mehanizm/airtable) ☆`85`
*   Salesforce REST API client [k-capehart/go-salesforce (⭐56)](https://github.com/k-capehart/go-salesforce) ☆`56`

## Utilities

<a id="utilities--build--release"></a>
**Build & Release**

*   Release engineering simplified [goreleaser/goreleaser (⭐16k)](https://github.com/goreleaser/goreleaser) ☆`16,230`
*   Automated changelog tool [miniscruff/changie (⭐933)](https://github.com/miniscruff/changie) ☆`935`
*   Remove old AWS Lambda versions [karl-cardenas-coding/go-lambda-cleanup (⭐98)](https://github.com/karl-cardenas-coding/go-lambda-cleanup) ☆`98`

<a id="utilities--cli-tools"></a>
**CLI Tools**

*   The world’s fastest framework for building websites. [gohugoio/hugo (⭐91k)](https://github.com/gohugoio/hugo) ☆`91,121`
*   Command-line fuzzy finder [junegunn/fzf (⭐85k)](https://github.com/junegunn/fzf) ☆`85,187`
*   Simple terminal UI for git commands [jesseduffield/lazygit (⭐85k)](https://github.com/jesseduffield/lazygit) ☆`84,905`
*   Explore Docker image layers [wagoodman/dive (⭐55k)](https://github.com/wagoodman/dive) ☆`54,861`
*   GitHub’s official command line tool [cli/cli (⭐48k)](https://github.com/cli/cli) ☆`47,956`
*   A tool for glamorous shell scripts [charmbracelet/gum (⭐25k)](https://github.com/charmbracelet/gum) ☆`24,844`
*   The personal information dashboard for your terminal [wtfutil/wtf (⭐17k)](https://github.com/wtfutil/wtf) ☆`17,185`
*   Universal SQL CLI [xo/usql (⭐10k)](https://github.com/xo/usql) ☆`10,225`
*   Terminal session manager [joshmedeski/sesh (⭐3k)](https://github.com/joshmedeski/sesh) ☆`2,970`
*   Instant terminal sharing [owenthereal/upterm (⭐1.4k)](https://github.com/owenthereal/upterm) ☆`1,372`
*   Binary editor in Go [itchyny/bed (⭐1.3k)](https://github.com/itchyny/bed) ☆`1,348`
*   CLI for managing repositories [alajmo/mani (⭐813)](https://github.com/alajmo/mani) ☆`817`
*   Control mouse/keyboard remotely [Unrud/remote-touchpad (⭐708)](https://github.com/Unrud/remote-touchpad) ☆`710`
*   Fast disk usage analyzer [chenquan/diskusage (⭐309)](https://github.com/chenquan/diskusage) ☆`309`
*   Generate Wi-Fi QR codes [reugn/wifiqr (⭐288)](https://github.com/reugn/wifiqr) ☆`288`
*   Interactive JSON log viewer [hedhyw/json-log-viewer (⭐243)](https://github.com/hedhyw/json-log-viewer) ☆`243`
*   Git contributions graph generator [hrtsegv/gitcs (⭐137)](https://github.com/hrtsegv/gitcs) ☆`137`
*   Parses Health exports into local SQLite [BRO3886/healthsync (⭐74)](https://github.com/BRO3886/healthsync) ☆`76`
*   Check yopmail from CLI [antham/yogo (⭐48)](https://github.com/antham/yogo) ☆`48`

<a id="utilities--data-conversion"></a>
**Data Conversion**

*   Lodash-style utilities for Go [samber/lo (⭐21k)](https://github.com/samber/lo) ☆`21,453`
*   Comprehensive util library [duke-git/lancet (⭐5.3k)](https://github.com/duke-git/lancet) ☆`5,305`
*   Merge Go structs and maps [darccio/mergo (⭐3.1k)](https://github.com/darccio/mergo) ☆`3,107`
*   Pretty-printer for Go structs [goforj/godump (⭐1.8k)](https://github.com/goforj/godump) ☆`1,768`
*   Data filtering and conversion [gookit/filter (⭐150)](https://github.com/gookit/filter) ☆`150`
*   High-performance generic functions [tiendc/gofn (⭐54)](https://github.com/tiendc/gofn) ☆`54`
*   Create optional field pointers [xorcare/pointer (⭐48)](https://github.com/xorcare/pointer) ☆`48`

<a id="utilities--database-extensions"></a>
**Database Extensions**

*   Extensions for database/sql [jmoiron/sqlx (⭐18k)](https://github.com/jmoiron/sqlx) ☆`17,743`
*   Scan database rows to structs [georgysavva/scany (⭐1.5k)](https://github.com/georgysavva/scany) ☆`1,526`

<a id="utilities--date-and-time"></a>
**Date and Time**

*   Developer-friendly time package [dromara/carbon (⭐5.2k)](https://github.com/dromara/carbon) ☆`5,224`
*   Persian calendar for Go [yaa110/go-persian-calendar (⭐244)](https://github.com/yaa110/go-persian-calendar) ☆`244`
*   Fast ISO8601 date parser [relvacode/iso8601 (⭐170)](https://github.com/relvacode/iso8601) ☆`170`
*   Date handling package [rickb777/date (⭐143)](https://github.com/rickb777/date) ☆`144`

<a id="utilities--dependency-injection"></a>
**Dependency Injection**

*   DI-based application framework [uber-go/fx (⭐7.7k)](https://github.com/uber-go/fx) ☆`7,740`
*   Reflection-based DI toolkit [uber-go/dig (⭐4.5k)](https://github.com/uber-go/dig) ☆`4,511`
*   Simple DI for Go [goioc/di (⭐377)](https://github.com/goioc/di) ☆`377`
*   DI framework for Go [i-love-flamingo/dingo (⭐189)](https://github.com/i-love-flamingo/dingo) ☆`189`
*   DI with aspect-oriented support [go-kod/kod (⭐201)](https://github.com/go-kod/kod) ☆`201`
*   Simple DI container [NVIDIA/gontainer (⭐157)](https://github.com/NVIDIA/gontainer) ☆`157`
*   DI with service lifetimes [junioryono/godi (⭐78)](https://github.com/junioryono/godi) ☆`78`
*   Reflection-based DI package [matzefriedrich/parsley (⭐37)](https://github.com/matzefriedrich/parsley) ☆`37`
*   Type-safe DI for Go [muir/nject (⭐33)](https://github.com/muir/nject) ☆`33`
*   DI and IoC package [logrange/linker (⭐35)](https://github.com/logrange/linker) ☆`35`
*   Advanced DI solution [firasdarwish/ore (⭐28)](https://github.com/firasdarwish/ore) ☆`28`

<a id="utilities--error-handling"></a>
**Error Handling**

*   Represent multiple errors as one [hashicorp/go-multierror (⭐2.6k)](https://github.com/hashicorp/go-multierror) ☆`2,596`
*   Error library with portability [cockroachdb/errors (⭐2.5k)](https://github.com/cockroachdb/errors) ☆`2,491`
*   Errors with readable stack traces [rotisserie/eris (⭐1.8k)](https://github.com/rotisserie/eris) ☆`1,790`
*   Errors with stack trace [ztrue/tracerr (⭐1.1k)](https://github.com/ztrue/tracerr) ☆`1,126`
*   Structured error handling [samber/oops (⭐998)](https://github.com/samber/oops) ☆`1,001`
*   Composable error wrapping [Southclaws/fault (⭐306)](https://github.com/Southclaws/fault) ☆`307`

<a id="utilities--file-handling"></a>
**File Handling**

*   Easily and securely send things from one computer to another [schollz/croc (⭐41k)](https://github.com/schollz/croc) ☆`41,310`
*   Excel XLSX library for Go [qax-os/excelize (⭐21k)](https://github.com/qax-os/excelize) ☆`21,199`
*   PDF processor in Go [pdfcpu/pdfcpu (⭐9k)](https://github.com/pdfcpu/pdfcpu) ☆`8,956`
*   Filesystem abstraction for Go [spf13/afero (⭐6.7k)](https://github.com/spf13/afero) ☆`6,734`
*   Fast disk usage analyzer [dundee/gdu (⭐6.3k)](https://github.com/dundee/gdu) ☆`6,315`
*   Office document library [unidoc/unioffice (⭐5k)](https://github.com/unidoc/unioffice) ☆`4,952`
*   Temporary file upload system [root-gg/plik (⭐1.9k)](https://github.com/root-gg/plik) ☆`1,873`
*   HTML to PDF wrapper [SebastiaanKlippert/go-wkhtmltopdf (⭐1.2k)](https://github.com/SebastiaanKlippert/go-wkhtmltopdf) ☆`1,181`
*   Pure golang package for reading and writing xz-compressed files [ulikunitz/xz (⭐565)](https://github.com/ulikunitz/xz) ☆`565`
*   Create and extract archives [mholt/archives (⭐459)](https://github.com/mholt/archives) ☆`459`
*   Abstract file storage [viant/afs (⭐423)](https://github.com/viant/afs) ☆`423`
*   Virtual file system for Go [C2FO/vfs (⭐372)](https://github.com/C2FO/vfs) ☆`372`
*   Decompression library bindings [gen2brain/go-unarr (⭐311)](https://github.com/gen2brain/go-unarr) ☆`311`
*   Go library for reading and writing Microsoft Docx [gomutex/godocx (⭐277)](https://github.com/gomutex/godocx) ☆`277`
*   Fast directory traversal [charlievieth/fastwalk (⭐146)](https://github.com/charlievieth/fastwalk) ☆`146`
*   CSV reading with tags [artonge/go-csv-tag (⭐130)](https://github.com/artonge/go-csv-tag) ☆`130`
*   Parquet file library [parsyl/parquet (⭐128)](https://github.com/parsyl/parquet) ☆`128`
*   Multipart form handling [adelowo/gulter (⭐73)](https://github.com/adelowo/gulter) ☆`73`
*   Excel binding to struct written in Go.(Only supports Go1.18+) [go-the-way/exl (⭐33)](https://github.com/go-the-way/exl) ☆`33`

<a id="utilities--forms"></a>
**Forms**

*   CSRF protection middleware [justinas/nosurf (⭐1.8k)](https://github.com/justinas/nosurf) ☆`1,758`
*   CSRF prevention middleware [gorilla/csrf (⭐1.2k)](https://github.com/gorilla/csrf) ☆`1,212`
*   URL values to structs [go-playground/form (⭐940)](https://github.com/go-playground/form) ☆`942`
*   HTTP request to struct binding [ggicci/httpin (⭐391)](https://github.com/ggicci/httpin) ☆`391`
*   Encode structs to query params [sonh/qs (⭐81)](https://github.com/sonh/qs) ☆`81`
*   Input validation with struct tags [cinar/checker (⭐58)](https://github.com/cinar/checker) ☆`58`

<a id="utilities--functional"></a>
**Functional**

*   Monads and FP for Go [samber/mo (⭐3.4k)](https://github.com/samber/mo) ☆`3,440`
*   Iterator library for Go [BooleanCat/go-functional (⭐539)](https://github.com/BooleanCat/go-functional) ☆`538`
*   Functional helpers for Go [rjNemo/underscore (⭐118)](https://github.com/rjNemo/underscore) ☆`118`

<a id="utilities--general"></a>
**General**

*   Web archiving tool with IM interface [wabarc/wayback (⭐2.3k)](https://github.com/wabarc/wayback) ☆`2,267`
*   MIME type detection by magic numbers [gabriel-vasile/mimetype (⭐2k)](https://github.com/gabriel-vasile/mimetype) ☆`2,033`
*   Go library for creating finite state machines [qmuntal/stateless (⭐1.4k)](https://github.com/qmuntal/stateless) ☆`1,408`
*   A fake clock for golang [jonboulle/clockwork (⭐729)](https://github.com/jonboulle/clockwork) ☆`729`
*   Validate 18 config formats with JSON Schema and XSD [Boeing/config-file-validator (⭐519)](https://github.com/Boeing/config-file-validator) ☆`518`
*   DRY (don't repeat yourself) package for Go [ungerik/go-dry (⭐488)](https://github.com/ungerik/go-dry) ☆`487`
*   Load environment variables from `.env` or `io.Reader` in Go. [subosito/gotenv (⭐310)](https://github.com/subosito/gotenv) ☆`310`
*   Toolbox - go utility library [viant/toolbox (⭐230)](https://github.com/viant/toolbox) ☆`230`
*   Expression evaluation in golang [maja42/goval (⭐176)](https://github.com/maja42/goval) ☆`176`
*   Fast Concurrent / Parallel Sorting in Go [jfcg/sorty (⭐146)](https://github.com/jfcg/sorty) ☆`146`
*   A simple package to execute shell commands on linux, windows and osx [commander-cli/cmd (⭐160)](https://github.com/commander-cli/cmd) ☆`160`
*   Cookies, but with structs, for happiness. [syntaqx/cookie (⭐114)](https://github.com/syntaqx/cookie) ☆`114`
*   Fast deep-copy library for Go [tiendc/go-deepcopy (⭐129)](https://github.com/tiendc/go-deepcopy) ☆`129`
*   All you need when you are working with countries in Go. [pioz/countries (⭐101)](https://github.com/pioz/countries) ☆`101`
*   Scan file lines backward [icza/backscanner (⭐70)](https://github.com/icza/backscanner) ☆`70`
*   Go library for PHP community with convenient functions [arthurkushman/pgo (⭐88)](https://github.com/arthurkushman/pgo) ☆`88`
*   Golang source code parsing, usage like reflect package [wzshiming/gotype (⭐65)](https://github.com/wzshiming/gotype) ☆`65`
*   Collection of useful functions. Complete simple tasks faster! [kazhuravlev/just (⭐38)](https://github.com/kazhuravlev/just) ☆`38`
*   A zero-allocation debouncer [floatdrop/debounce (⭐37)](https://github.com/floatdrop/debounce) ☆`37`
*   FreeDesktop.org (xdg) Specs implemented in Go [rkoesters/xdg (⭐50)](https://github.com/rkoesters/xdg) ☆`50`
*   Provide Go Statistics Handler, Struct, Measure Method [osamingo/gosh (⭐37)](https://github.com/osamingo/gosh) ☆`37`
*   OpenAPI3 types for Go [mikekonan/go-types (⭐24)](https://github.com/mikekonan/go-types) ☆`24`
*   Graceful termination primitives [skovtunenko/graterm (⭐30)](https://github.com/skovtunenko/graterm) ☆`30`

<a id="utilities--logging"></a>
**Logging**

*   Structured, pluggable logging for Go. [sirupsen/logrus (⭐26k)](https://github.com/sirupsen/logrus) ☆`25,791`
*   Fast structured logging [uber-go/zap (⭐25k)](https://github.com/uber-go/zap) ☆`24,731`
*   Zero allocation JSON logger [rs/zerolog (⭐13k)](https://github.com/rs/zerolog) ☆`12,550`
*   Leveled execution logs [golang/glog (⭐3.6k)](https://github.com/golang/glog) ☆`3,592`
*   Colored pretty printer for Go [k0kubun/pp (⭐2.1k)](https://github.com/k0kubun/pp) ☆`2,055`
*   TUI for journald, Docker, K8s logs [Lifailon/lazyjournal (⭐1.5k)](https://github.com/Lifailon/lazyjournal) ☆`1,473`
*   Colorized slog handler [lmittmann/tint (⭐1.4k)](https://github.com/lmittmann/tint) ☆`1,385`
*   Official Sentry SDK for Go [getsentry/sentry-go (⭐1.1k)](https://github.com/getsentry/sentry-go) ☆`1,110`
*   Fastest structured logging [phuslu/log (⭐882)](https://github.com/phuslu/log) ☆`883`
*   Workflow design for slog handlers [samber/slog-multi (⭐647)](https://github.com/samber/slog-multi) ☆`646`
*   Configurable logging library [gookit/slog (⭐559)](https://github.com/gookit/slog) ☆`560`
*   Pretty-print HTTP requests [henvic/httpretty (⭐457)](https://github.com/henvic/httpretty) ☆`457`
*   SQL database logger [simukti/sqldb-logger (⭐381)](https://github.com/simukti/sqldb-logger) ☆`381`
*   Logging utilities for Go [hashicorp/logutils (⭐372)](https://github.com/hashicorp/logutils) ☆`372`
*   Slog attribute formatting [samber/slog-formatter (⭐233)](https://github.com/samber/slog-formatter) ☆`233`
*   Log rolling library [DeRuina/timberjack (⭐177)](https://github.com/DeRuina/timberjack) ☆`177`
*   Zap logger with context [yuseferi/zax (⭐40)](https://github.com/yuseferi/zax) ☆`41`
*   Tiny debug logging tool [clok/kemba (⭐18)](https://github.com/clok/kemba) ☆`18`

<a id="utilities--networking-utils"></a>
**Networking Utils**

*   Manage apps on different ports [cristianoliveira/ergo (⭐650)](https://github.com/cristianoliveira/ergo) ☆`650`
*   Parallel HTTP download [htcat/htcat (⭐557)](https://github.com/htcat/htcat) ☆`557`
*   Persistent SSH tunnels [ferama/rospo (⭐379)](https://github.com/ferama/rospo) ☆`379`

<a id="utilities--project-layout"></a>
**Project Layout**

*   Standard Go project layout [golang-standards/project-layout (⭐57k)](https://github.com/golang-standards/project-layout) ☆`56,766`
*   Spin up Go projects with popular frameworks [Melkeydev/go-blueprint (⭐9k)](https://github.com/Melkeydev/go-blueprint) ☆`8,985`
*   K8s service starter kit [ardanlabs/service (⭐4.1k)](https://github.com/ardanlabs/service) ☆`4,144`
*   Full-stack web development starter kit [mikestefanello/pagoda (⭐3k)](https://github.com/mikestefanello/pagoda) ☆`2,967`
*   CLI for building Go apps [go-nunu/nunu (⭐2.6k)](https://github.com/go-nunu/nunu) ☆`2,608`
*   Opinionated web app structure [naughtygopher/goapp (⭐1.1k)](https://github.com/naughtygopher/goapp) ☆`1,076`
*   Go project template [lacion/cookiecutter-golang (⭐733)](https://github.com/lacion/cookiecutter-golang) ☆`733`
*   Production-ready RESTful API template [allaboutapps/go-starter (⭐626)](https://github.com/allaboutapps/go-starter) ☆`626`
*   Go app GitHub template [golang-templates/seed (⭐565)](https://github.com/golang-templates/seed) ☆`564`
*   Modular todo backend as a product microservice example [Fs02/go-todo-backend (⭐339)](https://github.com/Fs02/go-todo-backend) ☆`339`
*   Minimal HTTP server template [raeperd/kickstart.go (⭐112)](https://github.com/raeperd/kickstart.go) ☆`112`
*   Go project structure guide [wangyoucao577/go-project-layout (⭐27)](https://github.com/wangyoucao577/go-project-layout) ☆`27`

<a id="utilities--resilience--retry"></a>
**Resilience & Retry**

*   Simple retry mechanism [avast/retry-go (⭐3k)](https://github.com/avast/retry-go) ☆`2,968`
*   Resiliency patterns for golang [eapache/go-resiliency (⭐2.4k)](https://github.com/eapache/go-resiliency) ☆`2,370`
*   Fault tolerance patterns [failsafe-go/failsafe-go (⭐2.3k)](https://github.com/failsafe-go/failsafe-go) ☆`2,280`
*   Hystrix-like circuit breaker [cep21/circuit (⭐815)](https://github.com/cep21/circuit) ☆`814`
*   Distributed rate limiters [mennanov/limiters (⭐658)](https://github.com/mennanov/limiters) ☆`658`
*   Advanced retry mechanism [kamilsk/retry (⭐345)](https://github.com/kamilsk/retry) ☆`345`
*   High-performance rate limiter [webriots/rate (⭐174)](https://github.com/webriots/rate) ☆`174`

<a id="utilities--strings"></a>
**Strings**

*   String functions from other langs [huandu/xstrings (⭐1.4k)](https://github.com/huandu/xstrings) ☆`1,412`
*   CLI string operations [abhimanyu003/sttr (⭐1.4k)](https://github.com/abhimanyu003/sttr) ☆`1,350`
*   String case conversions [gobeam/stringy (⭐249)](https://github.com/gobeam/stringy) ☆`249`
*   String utilities for Go [ozgio/strutil (⭐206)](https://github.com/ozgio/strutil) ☆`206`

<a id="utilities--system--process"></a>
**System & Process**

*   EBPF library for Go [cilium/ebpf (⭐8.1k)](https://github.com/cilium/ebpf) ☆`8,077`
*   Crash your app in style [maruel/panicparse (⭐3.7k)](https://github.com/maruel/panicparse) ☆`3,703`
*   Cross-platform supervisor [immortal/immortal (⭐846)](https://github.com/immortal/immortal) ☆`846`
*   Delve is a debugger for the Go programming language. [derekparker/delve (⭐660)](https://github.com/derekparker/delve) ☆`660`
*   Transpile C to Go [gotranspile/cxgo (⭐400)](https://github.com/gotranspile/cxgo) ☆`399`

<a id="utilities--uuid"></a>
**UUID**

*   ULID implementation [oklog/ulid (⭐5k)](https://github.com/oklog/ulid) ☆`5,048`
*   UUID library for Go [gofrs/uuid (⭐1.8k)](https://github.com/gofrs/uuid) ☆`1,815`
*   Sonyflake-based ID generator [osamingo/indigo (⭐111)](https://github.com/osamingo/indigo) ☆`111`
*   Fast cryptographically safe Guid generator for Go [sdrapkin/guid (⭐75)](https://github.com/sdrapkin/guid) ☆`75`
*   Fast, dependable universally unique ids [twharmon/gouid (⭐25)](https://github.com/twharmon/gouid) ☆`25`

## Version Control & Packages

<a id="version-control--packages--git-apis"></a>
**Git APIs**

*   ARCHIVED: Go library for accessing the GitHub v3 API [google/go-github (⭐11k)](https://github.com/google/go-github) ☆`11,363`
*   GitHub GraphQL API v4 client [shurcooL/githubv4 (⭐1.2k)](https://github.com/shurcooL/githubv4) ☆`1,204`
*   Access GitHub trending repositories [andygrunwald/go-trending (⭐146)](https://github.com/andygrunwald/go-trending) ☆`146`
*   Go client/library for Gerrit Code Review [andygrunwald/go-gerrit (⭐106)](https://github.com/andygrunwald/go-gerrit) ☆`106`

<a id="version-control--packages--package-management"></a>
**Package Management**

*   SBOM generator for containers [anchore/syft (⭐10k)](https://github.com/anchore/syft) ☆`10,160`
*   A Go module datastore and proxy [gomods/athens (⭐4.8k)](https://github.com/gomods/athens) ☆`4,845`
*   Update, export, and migrate binaries from $GOBIN [nao1215/gup (⭐645)](https://github.com/nao1215/gup) ☆`649`
*   An independent package manager for compiled binaries. [marwanhawari/stew (⭐365)](https://github.com/marwanhawari/stew) ☆`365`
*   TUI for Go dependency updates [chaindead/modup (⭐65)](https://github.com/chaindead/modup) ☆`65`

<a id="version-control--packages--version-control"></a>
**Version Control**

*   Pure Go Git implementation [go-git/go-git (⭐7.9k)](https://github.com/go-git/go-git) ☆`7,888`
*   Changelog generator from Git [antham/chyle (⭐165)](https://github.com/antham/chyle) ☆`164`
*   Per-repo shared Git hooks [gabyx/Githooks (⭐134)](https://github.com/gabyx/Githooks) ☆`134`
*   Enforce git message commit consistency [antham/gommit (⭐115)](https://github.com/antham/gommit) ☆`115`
*   Manipulate and inspect VCS repositories in Go [sourcegraph/go-vcs (⭐82)](https://github.com/sourcegraph/go-vcs) ☆`82`
*   Universal VCS client library [jfrog/froggit-go (⭐54)](https://github.com/jfrog/froggit-go) ☆`54`
*   Useful set of tools which helps to manage git tags [kazhuravlev/git-tools (⭐33)](https://github.com/kazhuravlev/git-tools) ☆`33`

## Web Development

<a id="web-development--microservices"></a>
**Microservices**

*   Microservices framework with CLI tools [zeromicro/go-zero (⭐33k)](https://github.com/zeromicro/go-zero) ☆`33,489`
*   Your ultimate Go microservices framework for the cloud-native era. [go-kratos/kratos (⭐26k)](https://github.com/go-kratos/kratos) ☆`26,073`
*   An agent harness and service framework for Go. [micro/go-micro (⭐23k)](https://github.com/micro/go-micro) ☆`23,075`
*   Feature-rich RPC framework [smallnest/rpcx (⭐8.3k)](https://github.com/smallnest/rpcx) ☆`8,317`
*   High-performance Go RPC framework [cloudwego/kitex (⭐8.1k)](https://github.com/cloudwego/kitex) ☆`8,093`
*   Code generation framework for Go [go-dev-frame/sponge (⭐2.9k)](https://github.com/go-dev-frame/sponge) ☆`2,861`
*   A Go framework for the API or Microservice [go-eagle/eagle (⭐2.4k)](https://github.com/go-eagle/eagle) ☆`2,419`
*   A pluggable, high-performance RPC framework written in golang [trpc-group/trpc-go (⭐1.2k)](https://github.com/trpc-group/trpc-go) ☆`1,233`
*   OpenAPI 3 and gRPC microservices framework [unionj-cloud/go-doudou (⭐1.2k)](https://github.com/unionj-cloud/go-doudou) ☆`1,171`
*   A Go distributed systems development framework [gmsec/micro (⭐27)](https://github.com/gmsec/micro) ☆`27`

<a id="web-development--middlewares"></a>
**Middlewares**

*   Idiomatic HTTP Middleware for Golang [urfave/negroni (⭐7.5k)](https://github.com/urfave/negroni) ☆`7,523`
*   Go minifiers for web formats [tdewolff/minify (⭐4.2k)](https://github.com/tdewolff/minify) ☆`4,164`
*   Go net/http configurable handler to handle CORS requests [rs/cors (⭐2.9k)](https://github.com/rs/cors) ☆`2,903`
*   Simple middleware to rate-limit HTTP requests. [didip/tollbooth (⭐2.8k)](https://github.com/didip/tollbooth) ☆`2,850`
*   Render JSON, XML, HTML, binary [unrolled/render (⭐2k)](https://github.com/unrolled/render) ☆`2,004`
*   Go fault injection library [lingrino/go-fault (⭐557)](https://github.com/lingrino/go-fault) ☆`557`
*   Perhaps the best CORS middleware library for Go [jub0bs/cors (⭐228)](https://github.com/jub0bs/cors) ☆`228`

<a id="web-development--routers"></a>
**Routers**

*   Lightweight idiomatic HTTP router [go-chi/chi (⭐23k)](https://github.com/go-chi/chi) ☆`23,356`
*   A lightning fast HTTP router [gowww/router (⭐185)](https://github.com/gowww/router) ☆`185`
*   Bxog is a simple and fast HTTP router for Go (HTTP request multiplexer). [claygod/Bxog (⭐104)](https://github.com/claygod/Bxog) ☆`104`
*   A golang http router based on trie tree. [bmf-san/goblin (⭐82)](https://github.com/bmf-san/goblin) ☆`82`
*   Simple HTTP router for Go [ngamux/ngamux (⭐71)](https://github.com/ngamux/ngamux) ☆`71`
*   Golang http router with elegance, speed, and flexibility [muir/nchi (⭐19)](https://github.com/muir/nchi) ☆`19`

<a id="web-development--template-engines"></a>
**Template Engines**

*   A language for writing HTML user interfaces in Go. [a-h/templ (⭐11k)](https://github.com/a-h/templ) ☆`10,638`
*   Fast template engine for Go [valyala/quicktemplate (⭐3.3k)](https://github.com/valyala/quicktemplate) ☆`3,332`
*   Create PDFs with Bootstrap grid [johnfercher/maroto (⭐2.8k)](https://github.com/johnfercher/maroto) ☆`2,794`
*   Jet template engine [CloudyKit/jet (⭐1.4k)](https://github.com/CloudyKit/jet) ☆`1,408`
*   A Liquid template engine in Go [osteele/liquid (⭐366)](https://github.com/osteele/liquid) ☆`366`
*   Template functions for Go [go-sprout/sprout (⭐233)](https://github.com/go-sprout/sprout) ☆`233`
*   Go implementation for Soy templates (Google Closure templates) [robfig/soy (⭐176)](https://github.com/robfig/soy) ☆`176`
*   Template engine with Go code output [goradd/got (⭐38)](https://github.com/goradd/got) ☆`38`

<a id="web-development--web-frameworks"></a>
**Web Frameworks**

*   High-performance HTTP framework [gin-gonic/gin (⭐90k)](https://github.com/gin-gonic/gin) ☆`89,908`
*   Express inspired web framework written in Go [gofiber/fiber (⭐41k)](https://github.com/gofiber/fiber) ☆`41,263`
*   High-performance web framework [beego/beego (⭐32k)](https://github.com/beego/beego) ☆`32,479`
*   High performance, minimalist Go web framework [labstack/echo (⭐33k)](https://github.com/labstack/echo) ☆`32,933`
*   Microservice framework for Go [gofr-dev/gofr (⭐21k)](https://github.com/gofr-dev/gofr) ☆`20,727`
*   Powerful full-stack framework [gogf/gf (⭐13k)](https://github.com/gogf/gf) ☆`13,351`
*   High-performance HTTP framework [cloudwego/hertz (⭐7.4k)](https://github.com/cloudwego/hertz) ☆`7,422`
*   Design-first API framework [goadesign/goa (⭐6.1k)](https://github.com/goadesign/goa) ☆`6,123`
*   Go Implementation For Apache Dubbo . [apache/dubbo-go (⭐5k)](https://github.com/apache/dubbo-go) ☆`5,009`
*   The full-featured Golang Development Framework skeleton [goravel/goravel (⭐5k)](https://github.com/goravel/goravel) ☆`4,997`
*   Huma REST/HTTP API Framework for Golang with OpenAPI 3.1 [danielgtaylor/huma (⭐4.6k)](https://github.com/danielgtaylor/huma) ☆`4,650`
*   UI components for Templ [axadrn/shadcn-templ (⭐1.8k)](https://github.com/axadrn/shadcn-templ) ☆`1,835`
*   Web framework with OpenAPI 3 [go-fuego/fuego (⭐1.8k)](https://github.com/go-fuego/fuego) ☆`1,783`
*   The enterprise REST API framework [go-goyave/goyave (⭐1.8k)](https://github.com/go-goyave/goyave) ☆`1,785`
*   Micro web framework on fasthttp [savsgio/atreugo (⭐1.3k)](https://github.com/savsgio/atreugo) ☆`1,303`
*   Modular framework for Go apps [ankorstore/yokai (⭐839)](https://github.com/ankorstore/yokai) ☆`841`
*   Workflow-as-code orchestration [indeedeng/iwf (⭐666)](https://github.com/indeedeng/iwf) ☆`666`
*   Flexible Go web framework [i-love-flamingo/flamingo-commerce (⭐597)](https://github.com/i-love-flamingo/flamingo-commerce) ☆`598`
*   All-in-One Backend as a Service with Headless CMS Power [fastschema/fastschema (⭐574)](https://github.com/fastschema/fastschema) ☆`574`
*   Flexible Go web framework [i-love-flamingo/flamingo (⭐561)](https://github.com/i-love-flamingo/flamingo) ☆`562`
*   The web framework for Golang [uadmin/uadmin (⭐358)](https://github.com/uadmin/uadmin) ☆`358`
*   Gin auto binding, grpc and annotated route [xxjwxc/ginrpc (⭐303)](https://github.com/xxjwxc/ginrpc) ☆`303`
*   High-performance CLI and web apps [hidevopsio/hiboot (⭐179)](https://github.com/hidevopsio/hiboot) ☆`179`
*   Cloud-native microservice framework [beatlabs/patron (⭐127)](https://github.com/beatlabs/patron) ☆`127`
*   Simple microservice framework [claygod/microservice (⭐123)](https://github.com/claygod/microservice) ☆`123`
*   Lightweight DI framework [gone-io/gone (⭐130)](https://github.com/gone-io/gone) ☆`130`
*   Simple and fast web framework [gookit/rux (⭐101)](https://github.com/gookit/rux) ☆`101`
*   Web framework on html/template [yaitoo/xun (⭐93)](https://github.com/yaitoo/xun) ☆`93`
*   A very simple CSS parser, written in Go [napsy/go-css (⭐95)](https://github.com/napsy/go-css) ☆`95`
*   API framework written in Golang. [abemedia/go-don (⭐59)](https://github.com/abemedia/go-don) ☆`59`
*   API Framework supporting REST and RPC. [clubpay/ronykit (⭐38)](https://github.com/clubpay/ronykit) ☆`38`
*   GRPC + HTTP/2 production framework [SaiNageswarS/go-api-boot (⭐35)](https://github.com/SaiNageswarS/go-api-boot) ☆`35`
*   Laravel inspired web framework written in Go [JiveGroup/gFly (⭐50)](https://github.com/JiveGroup/gFly) ☆`50`

<a id="web-development--webassembly"></a>
**WebAssembly**

*   Go compiler for microcontrollers [tinygo-org/tinygo (⭐18k)](https://github.com/tinygo-org/tinygo) ☆`18,295`
*   Run WASM tests inside your browser [agnivade/wasmbrowsertest (⭐214)](https://github.com/agnivade/wasmbrowsertest) ☆`214`
*   Extism Go SDK - easily run WebAssembly modules in your Go applications [extism/go-sdk (⭐187)](https://github.com/extism/go-sdk) ☆`187`

## Workflow & Scheduling

<a id="workflow--scheduling--job-scheduler"></a>
**Job Scheduler**

*   Background tasks, AI agents, and durable workflows [hatchet-dev/hatchet (⭐8.5k)](https://github.com/hatchet-dev/hatchet) ☆`8,796`
*   Easy and fluent Go cron scheduling [go-co-op/gocron (⭐7.2k)](https://github.com/go-co-op/gocron) ☆`7,207`
*   Minimalist and zero-dependency scheduling library for Go [reugn/go-quartz (⭐2k)](https://github.com/reugn/go-quartz) ☆`2,018`
*   Lightweight cron expression parser [adhocore/gronx (⭐516)](https://github.com/adhocore/gronx) ☆`516`
*   Simple but powerful DAG scheduler and dashboard [fieldryand/goflow (⭐484)](https://github.com/fieldryand/goflow) ☆`484`
*   In-process task scheduler [madflojo/tasks (⭐335)](https://github.com/madflojo/tasks) ☆`335`
*   Cheek: a pico-sized declarative job scheduler [bart6114/cheek (⭐202)](https://github.com/bart6114/cheek) ☆`202`
*   Golang job scheduler [deepaksinghvi/cdule (⭐61)](https://github.com/deepaksinghvi/cdule) ☆`61`
*   Task dependencies, timeouts, and cron expressions [pardnchiu/go-scheduler (⭐37)](https://github.com/pardnchiu/go-scheduler) ☆`37`
*   A job scheduler for Go with the ability to fast-forward time. [romshark/sched (⭐30)](https://github.com/romshark/sched) ☆`30`

<a id="workflow--scheduling--workflow-frameworks"></a>
**Workflow Frameworks**

*   Temporal service [temporalio/temporal (⭐25k)](https://github.com/temporalio/temporal) ☆`25,367`
*   Workflow Engine for Kubernetes [argoproj/argo-workflows (⭐17k)](https://github.com/argoproj/argo-workflows) ☆`17,187`
*   Fancy stream processing made operationally mundane [redpanda-data/connect (⭐8.8k)](https://github.com/redpanda-data/connect) ☆`8,832`
*   Workflow engine with Web UI [dagucloud/dagu (⭐4.9k)](https://github.com/dagucloud/dagu) ☆`5,006`
*   ETL streaming parser for Go [jf-tech/omniparser (⭐1.1k)](https://github.com/jf-tech/omniparser) ☆`1,087`
*   Task-parallel programming library [noneback/go-taskflow (⭐646)](https://github.com/noneback/go-taskflow) ☆`646`
*   Cadence workflow client for Go [cadence-workflow/cadence-go-client (⭐381)](https://github.com/cadence-workflow/cadence-go-client) ☆`381`
*   Type-safe workflow orchestration [luno/workflow (⭐264)](https://github.com/luno/workflow) ☆`264`

***

## 🏆 Top 100 by Stars

> The most starred projects in this list, sorted by GitHub stars.

1.  Runs open models on your machine, or through its cloud [ollama/ollama (⭐192k)](https://github.com/ollama/ollama) ☆`192,072`
2.  Production-Grade Container Scheduling and Management [kubernetes/kubernetes (⭐128k)](https://github.com/kubernetes/kubernetes) ☆`128,102`
3.  Reverse proxy for a server behind NAT [fatedier/frp (⭐111k)](https://github.com/fatedier/frp) ☆`111,380`
4.  Open Source Continuous File Synchronization [syncthing/syncthing (⭐92k)](https://github.com/syncthing/syncthing) ☆`92,403`
5.  The world’s fastest framework for building websites. [gohugoio/hugo (⭐91k)](https://github.com/gohugoio/hugo) ☆`91,121`
6.  High-performance HTTP framework [gin-gonic/gin (⭐90k)](https://github.com/gin-gonic/gin) ☆`89,908`
7.  Command-line fuzzy finder [junegunn/fzf (⭐85k)](https://github.com/junegunn/fzf) ☆`85,187`
8.  Simple terminal UI for git commands [jesseduffield/lazygit (⭐85k)](https://github.com/jesseduffield/lazygit) ☆`84,905`
9.  Multi-platform web server with HTTPS [caddyserver/caddy (⭐81k)](https://github.com/caddyserver/caddy) ☆`80,642`
10. Dashboards for metrics, logs, and traces [grafana/grafana (⭐79k)](https://github.com/grafana/grafana) ☆`78,699`
11. Run your GitHub Actions locally [nektos/act (⭐73k)](https://github.com/nektos/act) ☆`73,085`
12. Container ecosystem components [moby/moby (⭐73k)](https://github.com/moby/moby) ☆`72,570`
13. The Prometheus monitoring system and time series database. [prometheus/prometheus (⭐68k)](https://github.com/prometheus/prometheus) ☆`68,619`
14. The Cloud Native Application Proxy [traefik/traefik (⭐66k)](https://github.com/traefik/traefik) ☆`66,299`
15. Syncs files with cloud storage [rclone/rclone (⭐62k)](https://github.com/rclone/rclone) ☆`62,089`
16. Self-hosted Git service [go-gitea/gitea (⭐60k)](https://github.com/go-gitea/gitea) ☆`59,949`
17. Standard Go project layout [golang-standards/project-layout (⭐57k)](https://github.com/golang-standards/project-layout) ☆`56,766`
18. Explore Docker image layers [wagoodman/dive (⭐55k)](https://github.com/wagoodman/dive) ☆`54,861`
19. The lazier way to manage everything docker [jesseduffield/lazydocker (⭐54k)](https://github.com/jesseduffield/lazydocker) ☆`53,695`
20. Distributed key-value store [etcd-io/etcd (⭐53k)](https://github.com/etcd-io/etcd) ☆`52,934`
21. Go implementation of the Ethereum protocol [ethereum/go-ethereum (⭐52k)](https://github.com/ethereum/go-ethereum) ☆`51,528`
22. Runs open models for chat, images, and speech on your machines [mudler/LocalAI (⭐51k)](https://github.com/mudler/LocalAI) ☆`51,256`
23. GitHub’s official command line tool [cli/cli (⭐48k)](https://github.com/cli/cli) ☆`47,956`
24. Self-hosted control server for Tailscale [juanfont/headscale (⭐47k)](https://github.com/juanfont/headscale) ☆`47,603`
25. Cloud-native vector database [milvus-io/milvus (⭐47k)](https://github.com/milvus-io/milvus) ☆`46,973`
26. A powerful little TUI framework [charmbracelet/bubbletea (⭐46k)](https://github.com/charmbracelet/bubbletea) ☆`46,382`
27. A Commander for modern Go CLI interactions [spf13/cobra (⭐45k)](https://github.com/spf13/cobra) ☆`45,002`
28. The easiest, most secure way to use WireGuard and 2FA. [tailscale/tailscale (⭐41k)](https://github.com/tailscale/tailscale) ☆`42,166`
29. Finds vulnerabilities and secrets in images and repos [aquasecurity/trivy (⭐42k)](https://github.com/aquasecurity/trivy) ☆`41,534`
30. Easily and securely send things from one computer to another [schollz/croc (⭐41k)](https://github.com/schollz/croc) ☆`41,310`
31. Express inspired web framework written in Go [gofiber/fiber (⭐41k)](https://github.com/gofiber/fiber) ☆`41,263`
32. Cloud-native distributed SQL DB [pingcap/tidb (⭐41k)](https://github.com/pingcap/tidb) ☆`40,908`
33. The fantastic ORM library for Golang, aims to be developer friendly [go-gorm/gorm (⭐40k)](https://github.com/go-gorm/gorm) ☆`40,061`
34. End-to-end developer platform [harness/harness (⭐39k)](https://github.com/harness/harness) ☆`39,198`
35. Connect, secure, control, and observe services. [istio/istio (⭐39k)](https://github.com/istio/istio) ☆`38,644`
36. Fast, secure backup program [restic/restic (⭐38k)](https://github.com/restic/restic) ☆`38,462`
37. Fast distributed storage for blobs [seaweedfs/seaweedfs (⭐37k)](https://github.com/seaweedfs/seaweedfs) ☆`36,863`
38. Kubernetes CLI To Manage Your Clusters In Style! [derailed/k9s (⭐35k)](https://github.com/derailed/k9s) ☆`35,417`
39. Lightweight Kubernetes [k3s-io/k3s (⭐35k)](https://github.com/k3s-io/k3s) ☆`34,873`
40. Microservices framework with CLI tools [zeromicro/go-zero (⭐33k)](https://github.com/zeromicro/go-zero) ☆`33,489`
41. High performance, minimalist Go web framework [labstack/echo (⭐33k)](https://github.com/labstack/echo) ☆`32,933`
42. Cloud native distributed SQL database [cockroachdb/cockroach (⭐33k)](https://github.com/cockroachdb/cockroach) ☆`32,753`
43. A modern load testing tool, using Go and JavaScript [grafana/k6 (⭐33k)](https://github.com/grafana/k6) ☆`32,658`
44. High-performance web framework [beego/beego (⭐32k)](https://github.com/beego/beego) ☆`32,479`
45. Mesh network across machines you control [netbirdio/netbird (⭐32k)](https://github.com/netbirdio/netbird) ☆`32,471`
46. Run Kubernetes locally [kubernetes/minikube (⭐32k)](https://github.com/kubernetes/minikube) ☆`32,321`
47. Container runtimes on macOS (and Linux) with minimal setup [abiosoft/colima (⭐32k)](https://github.com/abiosoft/colima) ☆`32,209`
48. Scalable datastore for metrics, events, and real-time analytics [influxdata/influxdb (⭐32k)](https://github.com/influxdata/influxdb) ☆`31,928`
49. The Kubernetes Package Manager [helm/helm (⭐31k)](https://github.com/helm/helm) ☆`30,832`
50. Go configuration with fangs [spf13/viper (⭐31k)](https://github.com/spf13/viper) ☆`30,625`
51. Container registry with access control and scanning [goharbor/harbor (⭐30k)](https://github.com/goharbor/harbor) ☆`30,283`
52. Like Prometheus, but for logs. [grafana/loki (⭐30k)](https://github.com/grafana/loki) ☆`29,696`
53. Cross platform GUI toolkit in Go inspired by Material Design [fyne-io/fyne (⭐29k)](https://github.com/fyne-io/fyne) ☆`28,943`
54. Assertions and mocks for testing [stretchr/testify (⭐26k)](https://github.com/stretchr/testify) ☆`26,267`
55. EBPF-based Networking, Security, and Observability [cilium/cilium (⭐26k)](https://github.com/cilium/cilium) ☆`26,101`
56. Your ultimate Go microservices framework for the cloud-native era. [go-kratos/kratos (⭐26k)](https://github.com/go-kratos/kratos) ☆`26,073`
57. Pulumi - Infrastructure as Code in any programming language [pulumi/pulumi (⭐26k)](https://github.com/pulumi/pulumi) ☆`26,053`
58. Structured, pluggable logging for Go. [sirupsen/logrus (⭐26k)](https://github.com/sirupsen/logrus) ☆`25,791`
59. Web scraping framework for Go [gocolly/colly (⭐26k)](https://github.com/gocolly/colly) ☆`25,616`
60. Temporal service [temporalio/temporal (⭐25k)](https://github.com/temporalio/temporal) ☆`25,367`
61. HTTP load testing tool and library. It's over 9000! [tsenart/vegeta (⭐25k)](https://github.com/tsenart/vegeta) ☆`25,271`
62. Dolt – Git for Data [dolthub/dolt (⭐25k)](https://github.com/dolthub/dolt) ☆`25,254`
63. Simple encryption tool [FiloSottile/age (⭐25k)](https://github.com/FiloSottile/age) ☆`25,201`
64. Delve is a debugger for the Go programming language. [go-delve/delve (⭐25k)](https://github.com/go-delve/delve) ☆`25,001`
65. Declarative Continuous Deployment for Kubernetes [argoproj/argo-cd (⭐25k)](https://github.com/argoproj/argo-cd) ☆`24,943`
66. A tool for glamorous shell scripts [charmbracelet/gum (⭐25k)](https://github.com/charmbracelet/gum) ☆`24,844`
67. Fast structured logging [uber-go/zap (⭐25k)](https://github.com/uber-go/zap) ☆`24,731`
68. Fast CLI framework for Go [urfave/cli (⭐24k)](https://github.com/urfave/cli) ☆`24,344`
69. Live reload for Go apps [air-verse/air (⭐24k)](https://github.com/air-verse/air) ☆`24,215`
70. Distributed tracing platform [jaegertracing/jaeger (⭐24k)](https://github.com/jaegertracing/jaeger) ☆`23,585`
71. Fast HTTP package for Go [valyala/fasthttp (⭐24k)](https://github.com/valyala/fasthttp) ☆`23,535`
72. Lightweight idiomatic HTTP router [go-chi/chi (⭐23k)](https://github.com/go-chi/chi) ☆`23,356`
73. The Go language implementation of gRPC. HTTP/2 based RPC [grpc/grpc-go (⭐23k)](https://github.com/grpc/grpc-go) ☆`23,163`
74. An agent harness and service framework for Go. [micro/go-micro (⭐23k)](https://github.com/micro/go-micro) ☆`23,075`
75. Linux virtual machines, with a focus on running containers [lima-vm/lima (⭐23k)](https://github.com/lima-vm/lima) ☆`22,790`
76. Redis Go client [redis/go-redis (⭐22k)](https://github.com/redis/go-redis) ☆`22,297`
77. High-performance graph database for real-time use cases [dgraph-io/dgraph (⭐22k)](https://github.com/dgraph-io/dgraph) ☆`21,870`
78. An open and reliable container runtime [containerd/containerd (⭐22k)](https://github.com/containerd/containerd) ☆`21,655`
79. Database clustering for MySQL [vitessio/vitess (⭐21k)](https://github.com/vitessio/vitess) ☆`21,475`
80. High-performance NATS message server [nats-io/nats-server (⭐21k)](https://github.com/nats-io/nats-server) ☆`21,470`
81. Lodash-style utilities for Go [samber/lo (⭐21k)](https://github.com/samber/lo) ☆`21,453`
82. Access gateway for servers, Kubernetes, and databases [gravitational/teleport (⭐21k)](https://github.com/gravitational/teleport) ☆`21,242`
83. Excel XLSX library for Go [qax-os/excelize (⭐21k)](https://github.com/qax-os/excelize) ☆`21,199`
84. Terminal JSON viewer & processor [antonmedv/fx (⭐21k)](https://github.com/antonmedv/fx) ☆`20,759`
85. Microservice framework for Go [gofr-dev/gofr (⭐21k)](https://github.com/gofr-dev/gofr) ☆`20,727`
86. Authorization library for Go [apache/casbin (⭐21k)](https://github.com/apache/casbin) ☆`20,571`
87. API testing with auto mocks [keploy/keploy (⭐20k)](https://github.com/keploy/keploy) ☆`20,511`
88. Struct and field validation for Go [go-playground/validator (⭐20k)](https://github.com/go-playground/validator) ☆`20,256`
89. Reports resource use of running containers [google/cadvisor (⭐20k)](https://github.com/google/cadvisor) ☆`19,628`
90. Fast linters runner for Go [golangci/golangci-lint (⭐20k)](https://github.com/golangci/golangci-lint) ☆`19,626`
91. Database migrations. CLI and Golang library. [golang-migrate/migrate (⭐19k)](https://github.com/golang-migrate/migrate) ☆`19,194`
92. Generate type-safe code from SQL [sqlc-dev/sqlc (⭐19k)](https://github.com/sqlc-dev/sqlc) ☆`18,720`
93. Overlay network for hosts you control [slackhq/nebula (⭐19k)](https://github.com/slackhq/nebula) ☆`18,700`
94. Fast time series database and monitoring [VictoriaMetrics/VictoriaMetrics (⭐18k)](https://github.com/VictoriaMetrics/VictoriaMetrics) ☆`18,459`
95. Go compiler for microcontrollers [tinygo-org/tinygo (⭐18k)](https://github.com/tinygo-org/tinygo) ☆`18,295`
96. Lightweight distributed SQLite [rqlite/rqlite (⭐18k)](https://github.com/rqlite/rqlite) ☆`18,048`
97. Collects metrics, logs, and events [influxdata/telegraf (⭐18k)](https://github.com/influxdata/telegraf) ☆`17,987`
98. Serves OAuth 2.0 and OpenID Connect, and uses your login app [ory/hydra (⭐18k)](https://github.com/ory/hydra) ☆`17,743`
99. Extensions for database/sql [jmoiron/sqlx (⭐18k)](https://github.com/jmoiron/sqlx) ☆`17,743`
100.    An entity framework for Go [ent/ent (⭐17k)](https://github.com/ent/ent) ☆`17,256`

***

## 🌱 3 rising

> Updated in the last two months, and still under the star threshold. Newest first.

1.  Calls the Magic Hour API for AI video, image, and audio [magichourhq/magic-hour-go (⭐13)](https://github.com/magichourhq/magic-hour-go) ☆`13`
2.  Filesystem mocks for Go tests, with errors and latency [balinomad/go-mockfs (⭐9)](https://github.com/balinomad/go-mockfs) ☆`9`
3.  Fast IPv4/IPv6 set operations with arbitrary masks [yanet-platform/xnetip (⭐1)](https://github.com/yanet-platform/xnetip) ☆`1`

## Gophers

*   [MariaLetta/free-gophers-pack (⭐4k)](https://github.com/MariaLetta/free-gophers-pack) - This pack of 100+ gopher pictures and elements
*   [keygx/Go-gopher-Vector (⭐77)](https://github.com/keygx/Go-gopher-Vector) - Go gopher Vector Data (.ai, .svg)
*   [ashleymcnamara/gophers (⭐3.1k)](https://github.com/ashleymcnamara/gophers) - Gopher Artwork by Ashley McNamara
*   [sillecelik/go-gopher (⭐164)](https://github.com/sillecelik/go-gopher) - The Go Gopher Amigurumi Pattern
*   [GolangUA/gopher-logos (⭐142)](https://github.com/GolangUA/gopher-logos) - adorable gopher logos
*   [egonelbre/gophers (⭐3.9k)](https://github.com/egonelbre/gophers) - gophers artwork
*   [scraly/gophers (⭐36)](https://github.com/scraly/gophers) - Gopher artwork (Golang mascot)

## Related

*   [awesome-mcp (⭐39)](https://github.com/abordage/awesome-mcp) - MCP servers, clients, and frameworks worth wiring up

## Contributing

Please see [CONTRIBUTING](https://github.com/abordage/awesome-go/blob/main/README.md/.github/CONTRIBUTING.md) for details.

## Feedback

Found something wrong? Open an issue or submit a pull request - contributions are welcome!

## Credits

*   [avelino/awesome-go (⭐202k)](https://github.com/avelino/awesome-go)
*   [All Contributors (⭐8)](https://github.com/abordage/awesome-go/graphs/contributors)

## License

The MIT License (MIT). Please see [License File](https://github.com/abordage/awesome-go/blob/main/README.md/LICENSE) for more information.

