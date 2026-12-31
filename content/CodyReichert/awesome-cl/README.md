# Track Awesome Cl Updates Daily

A curated list of awesome Common Lisp frameworks, libraries and other shiny stuff.

[🏠 Home](/README.md) · [🔍 Search](https://www.trackawesomelist.com/search/) · [🔥 Feed](https://www.trackawesomelist.com/CodyReichert/awesome-cl/rss.xml) · [📮 Subscribe](https://trackawesomelist.us17.list-manage.com/subscribe?u=d2f0117aa829c83a63ec63c2f&id=36a103854c) · [❤️  Sponsor](https://github.com/sponsors/theowenyoung) · [😺 CodyReichert/awesome-cl](https://github.com/CodyReichert/awesome-cl) · ⭐ 3K · 🏷️ Programming Languages

[ Daily / [Weekly](/content/CodyReichert/awesome-cl/week/README.md) / [Overview](/content/CodyReichert/awesome-cl/readme/README.md) ]

## [Dec 31, 2026](/content/2026/12/31/README.md)

### Interfaces to other package managers

*   [Common Lisp with Pixi](https://prefix.dev/blog/common-lisp-with-pixi) - simplifying Common Lisp packaging on prefix.dev using pixi and rattler-build. (2026)

### Other scripting utilities / Third-party APIs

*   [consutils (shellutils) (⭐8)](https://github.com/amno1/consutils) - A GNU coreutils port in Common Lisp that doesn't cons. (Well, mostly.) GPL3.0. *Built with LLMs*. *SBCL only*.
    *   "In general performance is OK, in some places even better than GNU coreutils, notably wc, cat and basenc if you have simd."
    *   `cat cut date env head stat tail tee wordcount whoami…`

### Notebooks / Third-party APIs

*   🔥 [live JupyterLite playground](https://wiki3-ai.github.io/jscl-kernel/) (Wasm powered Jupyter running in the browser). Project source: [jscl-kernel (⭐5)](https://github.com/wiki3-ai/jscl-kernel).

## [Dec 30, 2026](/content/2026/12/30/README.md)

### Targetting WASM

*   Evergreen Common Lisp
    *   a bare-bones REPL: <https://atgreen.github.io/evergreen/repl/> (10MB)
    *   ICL in the browser: <https://atgreen.github.io/evergreen/icl/> (30MB)
        *   "ICL normally needs a web server, a WebSocket, threads and a second Lisp reached through Slynk. A web page has none of those, so the port loads ICL's source unchanged on small stand-ins and evaluates in the same image. You get the editor, package browser, inspector, class graphs and notebooks, and with Lisp-Stat in the image you can drop a CSV file into a notebook and get a data frame with a table and a chart."
        *   "The profiler, coverage, ,sql, and a few more features don't work there."
        *   [Low Water First Person Shooter game](https://atgreen.github.io/low-water/) in the browser.

## [Dec 18, 2026](/content/2026/12/18/README.md)

### Targetting WASM

*   ECL
*   Miser
*   [Miricl (⭐13)](https://github.com/ak-coram/miricl) - a Common Lisp implementation for browsers, Node.js and Wasmtime, with an interactive interpreter, a self-hosted native Wasm compiler, and a whole-program optimizer. LGPL3.
    *   "supports CLOS, conditions and restarts, cooperative green threads, JavaScript interop, ASDF and Quicklisp. You can use SLIME or SLY with a local or browser REPL, bundle libraries and save self-contained application images."
    *   browser REPL: <https://ak-coram.github.io/miricl/>
    *   loads ACL2, Coalton, FriCAS, Lem, Maxima…
    *   Heavily *built with LLMs*. "Is it slop? Absolutely! I didn’t even read most of the source."
*   [Clysm (⭐20)](https://github.com/cxxxr/clysm) - Common Lisp implementation that compiles to WebAssembly GC. Runs on Node.js and in the browser at about the speed of SBCL. MIT.
    *   browser REPL: <https://cxxxr.github.io/clysm/>
    *   Lem in the browser: <https://cxxxr.github.io/lem/> (22MB)
    *   "CLOS with the metaobject protocol, the condition system, loop, format and the pretty printer are implemented, as are Gray streams and package-local nicknames. ASDF and Quicklisp work."
    *   "Threads (green threads) with Bordeaux Threads, sockets and subprocesses work on Node.js. SLIME connects to a SWANK server."
    *   [Clairn (⭐4)](https://github.com/cxxxr/clairn) - A web browser written from scratch in Common Lisp. MIT.
        *   programs "can be built into one executable drawn by Clairn, with no browser, Electron or Node.js at run time".
    *   Heavily *built with LLMs*.

## [Dec 15, 2026](/content/2026/12/15/README.md)

### Work in progress

*   NEW as December, 2026: [Miser (⭐134)](https://github.com/coalton-lang/miser) - An economical implementation of ANSI Common Lisp. MIT.
    *   stripped, small binaries: 1.5MB for "hello world".
    *   static binaries (musl)
    *   low memory usage
    *   [Announce](https://www.stylewarning.com/posts/miser/)
    *   *Built with LLMs*.

## [Dec 05, 2026](/content/2026/12/05/README.md)

### TOML

*   [tomlet (⭐8)](https://github.com/fukamachi/tomlet/) - A TOML v1.0.0 parser for Common Lisp.
    *   compared to clop: less dependencies (only cl-ppcre where clop depends on esrap, alexandria, parse-number, local-time, str, and cl-ppcre transitively); clop doesn't parse unicode codepoints beyond U+FFFF (as of 2026-11-30).

### XML

*   [cl-docx (⭐1)](https://github.com/kagetora66/cl-docx/) - Simple Reader and Writer for docx files written in Common Lisp. Gpl3.0, 2026.

### Other implementations

*   [AmiLisp (⭐42)](https://github.com/mdbergmann/amilisp) - a compact, portable Common Lisp with native binaries for **macOS, Linux and Windows** as well as the Amiga family: AmigaOS 3+ (68020+) and MorphOS (PPC). A bytecode VM written in portable C, with an optional native JIT (arm64, m68k). [Apache2](https://directory.fsf.org/wiki/License:Apache2.0).
    *   runs identically on all platforms: develop on macOS, Linux or Windows, run the same code (and the same compiled FASL files) on an Amiga.
    *   loads ASDF and Quicklisp, runs libraries such as Alexandria, FSet, Sento, Drakma and Hunchentoot. CLOS, threads, sockets, FFI, SLY support.
    *   native Amiga GUI and OS bindings (Intuition, ReAction, MUI, ARexx…), and ships with Clamacs, an Emacs-flavoured editor/IDE written in Common Lisp. Amiga and MorphOS binaries are [on Aminet](http://aminet.net/package/dev/lang/amilisp).
    *   built with LLMs.

### Lisp parsers

*   [cl-sourcery (⭐0)](https://github.com/hajovonta/cl-sourcery) - Intercepts all standard CL definition forms (defun, defmacro, defclass, defstruct, etc.) to capture and store the exact source as written — including whitespace, comments, and formatting. MIT. *Built with LLMs*.

### Iteration

*   [loop-continue (⭐3)](https://github.com/Gleefre/loop-continue) - the well known "continue" keyword for loop, as well as `tag` and `go`. Supports multiple implementations. Apache2.0.

### Web development utilities / User login and password management

*   [anansi (⭐1)](https://github.com/Jach/anansi/) - Rate-limited function calls with special support for mitigating potential denial of service on web login forms. Unlicence.

### Others / Third-party APIs

*   [cl-oauth2 (⭐0)](https://github.com/hajovonta/cl-oauth2/) - OAuth 2.0 and OpenID Connect client library for Common Lisp. Supports authorization code (with PKCE), client credentials, device authorization, token refresh, JWT verification (RS256/ES256/HS256), OIDC discovery, and token caching. MIT.
    *   *built with LLMs*

### Readline, ncurses and other graphical TUI helpers / Third-party APIs

*   [charmed (⭐3)](https://github.com/parenworks/charmed) - Pure-Lisp ANSI terminal control library - no ncurses dependency. MIT.
    *   colors, widgets (panel, scrollable list), boxes and rectangles, inputs and keys. Used for the [CLatter (⭐6)](https://github.com/glenneth1/CLatter) IRC client, the [gilt](https://github.com/glenneth1/gilt) Git TUI, and more.

### Online editors / Third-party APIs

*   [sunny-side (⭐3)](https://github.com/denzuko/sunny-side/) - A minimal pure-Lisp Gherkin engine -- parses .feature files and runs each Scenario as an ordinary FiveAM test. BSD\_3Clause.

### Developer utilities / Third-party APIs

*   [cl-codegraph (⭐0)](https://github.com/hajovonta/cl-codegraph) - Automatic Knowledge Graph of Common Lisp code via live image introspection.
    *   Given a package loaded in the SBCL image, builds and maintains a
        graph of its symbols, class hierarchies, method
        specializations, call relationships, and metadata — all without
        parsing source code. Includes a live Emacs integration that shows
        code intelligence as you navigate and a web-based graph viewer.

### Git / Third-party APIs

*   [ingot (⭐1)](https://github.com/genworks/ingot/) - Git in Common Lisp, repositories byte-for-byte the ones C Git makes, with no git binary and no subprocess. *Built with LLMs*. MIT.

## [Nov 24, 2026](/content/2026/11/24/README.md)

### Online editors / Third-party APIs

*   [OnlineCompiler.io](https://onlinecompiler.io/common-lisp-online-compiler) is an online editor which supports Common Lisp (SBCL 2.6), with standard input. Free, no sign-up.

## [Nov 05, 2026](/content/2026/11/05/README.md)

### Agents

*   [nodecode (⭐346)](https://github.com/nodecode-ai/nodecode) - a living agent organism in Lisp. It becomes yours and evolves over time. MIT.
    *   <https://nodecode.ai/>

### Graph databases

*   [Ariadne (⭐3)](https://github.com/hajovonta/ariadne) - A graph database in Common Lisp with full W3C SPARQL 1.1 and SHACL conformance, Gremlin-style traversal, RDF import/export, property graph support, inference rules, graph analytics, and Graphviz visualization.
    *   *Built with LLMs*.

## [Oct 27, 2026](/content/2026/10/27/README.md)

### Shells, shells interfaces / Third-party APIs

*   [cclsh (⭐27)](https://github.com/lambda-symbolics/cclsh) - A system shell running inside Common Lisp. Ordinary Unix commands and Common Lisp forms share one live image, so the boundary between shell use and Lisp is small and explicit. ISC license.
    *   for CCL on Linux x86-64, also SBCL on macOS and Linux.

## [Oct 06, 2026](/content/2026/10/06/README.md)

### Work in progress

*   [LCL - Lua Common Lisp](https://codeberg.org/gsou/LCL) -  Lua Common Lisp is an implementation of Common Lisp targeting the Lua language. The goal of this project is to provide an implementation of Common Lisp that can be used wherever an unmodified Lua VM is running.

## [Oct 05, 2026](/content/2026/10/05/README.md)

### Mobile

*   [Evergreen-Compose (⭐12)](https://github.com/atgreen/evergreen-compose) - Build native Android apps in Evergreen Common Lisp, using Jetpack Compose and Material 3. GPL-3.0-or-later WITH Classpath-exception-2.0.
    *   Evergreen Compose supplies a shared, precompiled Android runtime. Application builds require EGCL and egcl-target-android (runtime API 4), no JDK, Kotlin compiler, Gradle, Android SDK or NDK.
    *   Develop inside the running app. Connect Emacs with SLY or icl to the phone's Lisp image through an ADB-forwarded Slynk port. Evaluate Lisp, inspect application state, and update the running UI without rebuilding or reinstalling the APK

### Work in progress

*   (LLM) [Evergreen (⭐90)](https://github.com/atgreen/evergreen): Evergreen is Common Lisp with a HotSpot-inspired native runtime, built from scratch in Rust. It starts executing in bytecode, compiles hot code to native instructions, and specializes dynamically typed programs as they run.
    *   new as of Oct, 2026
    *   *warning: this is an experiment. The parts that do work may not behave the way you expect, or the way the standard says they should. It may never work.*
    *   Lightweight fibers with synchronous socket I/O
    *   Native interoperability (C, JVM, Python)
    *   Standalone applications and saved images.
    *   The default x86-64 Linux build is fully static
    *   Tree shaking of Lisp and Rust
    *   Native Android applications with Slime-style development: see [evergreen-compose (⭐12)](https://github.com/atgreen/evergreen-compose)
    *   *Core code, test suites, and documentation were almost entirely generated by AI assistants following high-level human prompts and specification. Conceptual architecture, prompt direction, and repository orchestration (minimal manual code review or line-by-line verification).*

## [Sep 29, 2026](/content/2026/09/29/README.md)

### Web development utilities / Testing HTTP requests

*   [the-great-rouclere (⭐1)](https://github.com/phoe/the-great-rouclere) - Programmable HTTP mocking library in Common Lisp. MIT.
    *   "allows the programmer to set "if-then" expectations for incoming HTTP requests, letting the programmer specify responses in a declarative way".

### Utils / Third-party APIs

*   [infix-math (⭐37)](https://github.com/ruricolist/infix-math) - An extensible infix syntax for math. MIT.
    *   can also turn the REPL into a calculator.

## [Sep 26, 2026](/content/2026/09/26/README.md)

### Emacs / Third-party APIs

*   [lisp-ts-mode](https://codeberg.org/zshaftel/lisp-ts-mode) - Tree-sitter powered Common Lisp major-mode with FORMAT string syntax highlighting and indentation. Compatible with Sly and Slime.
*   [gaudy-cl](https://codeberg.org/zshaftel/gaudy-cl) - Colorful semantic syntax highlighting, powered by lisp-ts-mode and Sly or Slime.

## [Sep 12, 2026](/content/2026/09/12/README.md)

### Others / Web project skeletons and generators

*   [trivial-download (⭐0)](https://github.com/sharplispers/trivial-download) - Download files.
    *   currently archived and unmaintained. [MIT](https://opensource.org/licenses/MIT).

### Compression / decompression / Third-party APIs

*   [chipz (⭐16)](https://github.com/sharplispers/chipz) - A decompression library. [3-clause BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).

### Date and time / Third-party APIs

*   ⭐ [local-time (⭐117)](https://github.com/sharplispers/local-time) - A development library for manipulating date and time information in a semi-standard manner. [3-clause BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).
    *   [local-time documentation](https://local-time.common-lisp.dev/), [github mirror (⭐117)](https://github.com/dlowe-net/local-time).

## [Sep 01, 2026](/content/2026/09/01/README.md)

### Web frameworks / Isomorphic web frameworks

*   🔥 [Fluxion (⭐28)](https://github.com/parenworks/Fluxion) - Live, server-rendered reactive web UI framework. MIT.
    *   NEW as of 2026
    *   blog post: ["Fluxion: Building a Propagator-Based Reactive Web UI Framework in Common Lisp"](https://glenneth.org/content/posts/2026-04-25-fluxion-reactive-web-ui-common-lisp.html)

## [Aug 31, 2026](/content/2026/08/31/README.md)

### Agents

*   [Autolith (⭐1.1k)](https://github.com/lambda-symbolics/autolith) - a live, self-modifying Common Lisp agent.
    *   <https://autolith.rocks/>

### Reference

*   NEW! [Metaspec](https://metaspec.dev/) - another rendition of the dpANS3R CL specification, but to an s-expression based document format, and then to HTML.  All divergences from the specification are documented, all revisions are versioned and dated.  Math is rendered via MathML.  Also includes an info render and an emacs integration package.  Free to copy, modify, and distribute.

### Notebooks / Third-party APIs

*   [icl](https://github.com/atgreeen/icl) - the enhanced REPL (see below) includes a very capable notebook feature with advanced charting capabilities.

## [Aug 18, 2026](/content/2026/08/18/README.md)

### Zed / Third-party APIs

*   [zed-dl (⭐24)](https://github.com/etyurkin/zed-cl) - Common Lisp language support for the Zed editor with integrated LSP server and Jupyter kernel support. Built with LLMs. NEW in 2026.

## [Aug 15, 2026](/content/2026/08/15/README.md)

### Key-value databases

*   [scalaxy (⭐21)](https://github.com/scalaxy/scalaxy) - Multi-purpose cloud ready distributed database. MIT.
    *   <https://scalaxy.org/>

### Others / Third-party APIs

*   [cl-torch](https://gitlab.common-lisp.net/sburson/cl-torch) - "Like
    PyTorch, CL-Torch is mostly an FFI wrapper around C++ LibTorch, which
    handles all the numerics." MIT.
    *   [introductory blog post](https://scottlburson2.blogspot.com/2026/08/teaser-cl-torch.html) "It's nowhere near done" as of August, 2026.

## [Jul 07, 2026](/content/2026/07/07/README.md)

### CLOS extensions

*   ⭐ [closer-mop](https://codeberg.org/pcostanza/closer-mop) - A compatibility layer that rectifies many absent or incorrect MOP features. [Expat](https://directory.fsf.org/wiki/License:Expat).

### Caching (serialization) / Third-party APIs

*   [cl-marshal (⭐66)](https://github.com/wlbr/cl-marshal) - Simple and fast serialization of all kinds of Common Lisp data structures. MIT.
    *   Only minimal changes required to make your CLOS objects serializable.

## [Jun 28, 2026](/content/2026/06/28/README.md)

### Iteration

*   [transducers (⭐163)](https://github.com/fosskers/transducers/) - Ergonomic, efficient data processing. [MPL-2.0](http://mozilla.org/MPL/2.0/).
    *   "Transducers are an ergonomic and extremely memory-efficient way to process a data source. Here “data source” means simple collections like Lists or Vectors, but also potentially large files or generators of infinite data."
    *   "It is, in general, the most complete implementation of the Transducer pattern."
    *   a "modern" API with `map`, `filter`, `take`, `repeat`, `cycle`, `fold`…

### HTML generators and templates / Isomorphic web frameworks

*   [html (⭐0)](https://github.com/fosskers/html) - Spinneret-style HTML generation but with no dependencies. Avoids advanced features for simplicity (Parenscript integration, pretty printing customization, etc.). [MPL-2.0](http://mozilla.org/MPL/2.0/).

## [Jun 22, 2026](/content/2026/06/22/README.md)

### MCP servers

*   [cl-tron-mcp (⭐9)](https://github.com/Alba-Intelligence/cl-tron-mcp) - MCP wrap around the Slime Swank library. Provides discoverable access to Swank commands, including control of the Swank debugging sessions and code hot-reload. Currently 90+ tools. Tested on SBCL and ECL.

## [Jun 13, 2026](/content/2026/06/13/README.md)

### Lisp parsers

*   [Eclector (⭐132)](https://github.com/s-expressionists/Eclector/) - A portable Common Lisp reader that is highly customizable, can recover from errors and can return concrete syntax trees.
    *   used in tools and libraries but still *under active development*

## [Jun 10, 2026](/content/2026/06/10/README.md)

### Tree-sitter grammars

*   [tree-sitter-commonlisp (⭐63)](https://github.com/tree-sitter-grammars/tree-sitter-commonlisp) -  Common Lisp grammar for tree-sitter. MIT.
    *   still Work In Progress.
*   [tree-sitter-cl-syntax](https://codeberg.org/zshaftel/tree-sitter-cl-syntax) - another WIP grammar, ocused specifically on the syntax of the language.
    *   with a grammar for `format` directives.

### Job processing / Third-party APIs

*   [cl-cron (⭐22)](https://github.com/lisp-maintainers/cl-cron) - A simple tool that provides cron like facilities. [GPL3](http://www.gnu.org/copyleft/gpl.html).

## [Jun 01, 2026](/content/2026/06/01/README.md)

### Persistent object databases

*   bknr.datastore - a CLOS-based lisp-only database in RAM with transaction logging persistence. [Manual](https://www.common-lisp.net/project/bknr/html/documentation.html). [licence](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html).
    *   active and significant fork: [tdrhk/bknr-datastore (⭐11)](https://github.com/tdrhq/bknr-datastore)
    *   [original repository (⭐127)](https://github.com/hanshuebner/bknr-datastore)
    *   see also this [good introductory blog post](https://ashok-khanna.medium.com/persistent-in-memory-data-storage-in-common-lisp-b-k-n-r-37f8ae76042f)
    *   an example web application using bknr.datastore: [screenshotbot-oss (⭐304)](https://github.com/screenshotbot/screenshotbot-oss).
    *   See also:
        *   [bknr.cluster (⭐32)](https://github.com/tdrhq/bknr.cluster), if you want a highly-available replicated version of bknr.datastore. [blog post](https://screenshotbot.io/blog/building-a-highly-available-web-service-without-a-database).
        *   [bknr.hashkv (⭐1)](https://github.com/denzuko/bknr.hashkv) - Extends bknr.datastore to provide a content-addressable key-value store and a disk-persisted job queue within a single Lisp image.
        *   [bknr.ttl (⭐1)](https://github.com/denzuko/bknr.ttl) - A declarative TTL mixin class for bknr.datastore instances that automates stale record eviction and session expiry.

## [May 30, 2026](/content/2026/05/30/README.md)

### Others / Web project skeletons and generators

*   [cl-web-push (⭐7)](https://github.com/ryukinix/cl-web-push) - Web Push Notifications for Common Lisp applications.

### REPLs / Third-party APIs

*   [cl-isocline](https://codeberg.org/digikar/cl-isocline/) - contains `isocline-repl`, a feature-rich Common Lisp REPL with support for: multiline editing, history, syntax highlighting, basic debugging.

### System administration / Third-party APIs

*   [cl-ssh (⭐19)](https://github.com/jmeissen/cl-ssh) -  SSH v2 client implementation. MIT.
    *   Core transport, authentication, and session execution work. Use at your own risk.
    *   see also: [trivial-ssh (⭐47)](https://github.com/eudoxia0/trivial-ssh) (*bitrot as of 2026?*)

### VSCode / Third-party APIs

*   NEW as of May, 2026 · [OLIVE (⭐38)](https://github.com/kchanqvq/olive/) - A Common Lisp extension for VSCode with REPL, debugger, go to definition, macro stepper. Based on Swank.
    *   [announce and difference from Alive](https://old.reddit.com/r/lisp/comments/1tn3zff/new_cl_vscode_extension_olive/)

## [May 27, 2026](/content/2026/05/27/README.md)

### Key-value databases

*   [lmdb (⭐3)](https://github.com/melisgl/lmdb) - Bindings to [LMDB](http://www.lmdb.tech/doc/), the Lightning Memory-mapped Database, an ACID key-value database with MultiVersion Concurrency Control.

### Portability layers

*   [DRef (⭐7)](https://github.com/melisgl/dref) - Another definition introspection library with extensive documentation, tests and an emphasis on extensibility. [MIT](https://opensource.org/licenses/MIT).

### Online editors / Third-party APIs

*   [Try (⭐45)](https://github.com/melisgl/try) - Try is an extensible test anti-framework with equal support for interactive and non-interactive workflows, as well as Emacs integration. [MIT](https://opensource.org/licenses/MIT).

## [May 19, 2026](/content/2026/05/19/README.md)

### Java

*   [FOIL (⭐0)](https://github.com/jasom/foil/blob/master/docs/foil.md) - Rich Hickey's Foreign Object Interface for Lisp to access the JVM and the CLI/CLR.

## [May 16, 2026](/content/2026/05/16/README.md)

### Educational

*   [microgpt (⭐25)](https://github.com/40ants/microgpt) - A Common Lisp port of @karpathy microgpt.py — the most atomicimplementation of a GPT with a hand-written scalar autograd engine.

### YAML

*   [fukamachi/dockerfiles (⭐55)](https://github.com/fukamachi/dockerfiles) - Dockerfiles for Common Lisp programming. Roswell, SBCL, CCL.

### Community

*   [Matrix-for-lispers](https://web.matrix-for-lispers.net/) - a space for chatting about different lisp topics with support for persistency, markdown, screenshots.
    *   NEW as of May, 2026.
    *   the registration token is `lisp-spelt-without-caps`. Click on "explore" to see all the available rooms.

### Emacs / Third-party APIs

*   [lisp-stat's Docker image](https://lisp-stat.dev/blog/2026/03/09/getting-started/) comes with a ready-to-use Emacs.

## [Apr 25, 2026](/content/2026/04/25/README.md)

### Mine - single-download beginner friendly IDE for Common Lisp and Coalton / Third-party APIs

*   [mine](https://coalton-lang.github.io/mine/) - an integrated development environment for Coalton and Common Lisp for Windows, macOS, and Linux.

## [Apr 17, 2026](/content/2026/04/17/README.md)

### Shells, shells interfaces / Third-party APIs

*   [Lish (⭐1)](https://github.com/lisp-mirror/yew) - `lish` may someday be a lisp shell. [GPL3](http://www.gnu.org/copyleft/gpl.html).
    *   supports tab-completion of executables in the path and Lisp symbols, allows to write and to mix shell commands and Lisp code, has a tiny REPL and an interactive debugger, and more.
    *   WARN: this is an old backup. The original repository is no more.

## [Apr 08, 2026](/content/2026/04/08/README.md)

### MCP servers

*   [mcp-lisp (⭐9)](https://github.com/jsulmont/mcp-lisp) - Common Lisp SDK for MCP (2025-11-25) with full conformance (44/44 checks) and limited A2A support. Supports stdio and SSE transports, tools, resources, prompts, structured errors, and access logging. [MIT](https://opensource.org/licenses/MIT).

## [Mar 11, 2026](/content/2026/03/11/README.md)

### Online editors / Third-party APIs

*   [CI-utils (⭐24)](https://github.com/neil-lindquist/CI-Utils) (low activity) - a set of utilities and examples for working on continuous integration platforms, including a run script for the Fiveam test library.
    *   helps run Fiveam tests with the right exit code.
    *   integrated with Roswell.

## [Mar 01, 2026](/content/2026/03/01/README.md)

### YAML

*   [yamson (⭐7)](https://github.com/bohonghuang/yamson) - Fast YAML and JSON parsers for Common Lisp (not yet emitters). Apache2.0.

## [Feb 17, 2026](/content/2026/02/17/README.md)

### Matrix libraries / Third-party APIs

*   [LLA (⭐19)](https://github.com/Lisp-Stat/lla) -  Lisp Linear Algebra. MS-PL.
    *   a high-level Common Lisp library built on on BLAS and LAPACK, but providing a more abstract interface with the purpose of freeing the user from low-level concerns and reducing the number of bugs in numerical code.

### Utils / Third-party APIs

*   [cl-cancel (⭐6)](https://github.com/atgreen/cl-cancel) -  Cancellation propagation library for Common Lisp with deadlines and timeouts. MIT. *With LLM*.

### Event processing / Third-party APIs

*   [cl-nats (⭐13)](https://github.com/atgreen/cl-nats) -  A full-featured NATS messaging client for Common Lisp. MIT. *With LLM*.
    *   Pub/Sub, request/reply, TLS 1.3, auto-reconnect, cluster discovery, Keep-Alive, cancellation.

## [Feb 14, 2026](/content/2026/02/14/README.md)

### Showcase

*   🔥 [lisp-screenshots.org](https://www.lisp-screenshots.org/)
*   [awesome-lisp-companies (⭐654)](https://github.com/azzamsa/awesome-lisp-companies/)
*   [cl-software (⭐401)](https://github.com/azzamsa/awesome-cl-software)

## [Feb 11, 2026](/content/2026/02/11/README.md)

### JSON

*   [cl-json-utils](https://git.sr.ht/~q3cpma/cl-json-utils) - querying JSON, inspired by JSONPath by lisp-ier.
    *   jsonpath: `$.store.book[*].author`, json-utils: `(query $ "store" "book" :wild "author")`

### XML

*   [cl-excel (⭐22)](https://github.com/gwangjinkim/cl-excel) - a modern and powerful Common Lisp library for reading and writing Microsoft Excel .xlsx and LibreOffice .ods files. MIT.
    *   "allow developers to handle complex spreadsheets with minimal code while maintaining memory efficiency for large datasets."
    *   full writing support.
    *   robust format detection.

### Emacs Lisp

*   [eon (⭐53)](https://github.com/bohonghuang/eon) -  An easy-to-use but flexible game framework based on Raylib for Common Lisp. Apache2.0.
*   [lisp-magick-wand (⭐21)](https://github.com/ruricolist/lisp-magick-wand) - ImageMagick bindings. [BSD](https://directory.fsf.org/wiki/License:BSD_3Clause). Not in Quicklisp.

### Javascript / Isomorphic web frameworks

*   [datastar-cl (⭐69)](https://github.com/fsmunoz/datastar-cl) - Datastar Common Lisp SDK.
    *   online demo: <https://dataspice.interlaye.red/>
    *   current dependency (not in Quicklisp, as of Sept. 2026): [lc-sse](https://codeberg.org/fsm/lc-sse)

### Job processing / Third-party APIs

*   [pregexp](http://ds26gte.github.io/pregexp/index.html) -  Portable Regular Expressions for Scheme and Common Lisp.

### Emacs / Third-party APIs

*   [IDEmacs](https://codeberg.org/IDEmacs/IDEmacs) is an attempt at making Emacs beginner friendly.
    *   it ships Sly for Common Lisp. With Emacs v29 or higher, you can try IDEmacs temporarily without messing with your .emacs configuration, thanks to the new `--init-directory` option.

### Documentation lookup / Third-party APIs

*   [cl-docsearch (⭐6)](https://github.com/digikar99/cl-docsearch) -  A tool to search documentation of lisp symbols in the current lisp image.
    *   indexes and searches the documentation string too.
    *   [docsearch-ollama (⭐6)](https://github.com/digikar99/cl-docsearch/blob/main/README-docsearch-ollama.md) provides Common Lisp documentation search functionality through Ollama. It computes and caches embeddings corresponding to symbol documentation, and looks up user queries by comparing the cosine similarity of the query embedding with symbol documentation embeddings.
        *   we can do something like: `(query "How do I remove whitespace from the ends of a string?")`

## [Feb 08, 2026](/content/2026/02/08/README.md)

### Educational

*   [PAIP-lisp (⭐7.5k)](https://github.com/norvig/paip-lisp) - Lisp code for the textbook ["Paradigms of Artificial Intelligence Programming"](https://norvig.github.io/paip-lisp/#/).
*   [AIMA-lisp (⭐444)](https://github.com/aimacode/aima-lisp) -  Common Lisp implementation of algorithms from Russell and Norvig's "Artificial Intelligence - A Modern Approach".
*   the book [Reinforcement Learning: An Introduction](http://www.incompleteideas.net/book/the-book.html), by Richard S. Sutton and Andrew G. Barto, with code in Lisp.
    *   the authors are the recipients of the [2024 ACM A.M. Turing Award](https://awards.acm.org/about/2024-turing) for developing the conceptual and algorithmic foundations of reinforcement learning.
*   [asdf-dependency-traverser](https://codeberg.org/johnlorentzson/asdf-dependency-traverser/) - a small utility for traversing the dependency tree of an ASDF system. Zlib.

### Lisp parsers

*   [rewrite-cl (⭐21)](https://github.com/atgreen/rewrite-cl) - Read, modify, and write Common Lisp source code while preserving whitespace and comments. MIT. *Built with LLMs*.
*   [breeze (⭐25)](https://github.com/fstamour/breeze/) - experiments on workflows for Common Lisp. WIP.

### Iteration

*   [gmap (⭐22)](https://github.com/slburson/misc-extensions) - A concise and extensible iteration facility that has the advantage of integrating well with FSet (see the Data Structures section), as it was written by the same author. In Quicklisp as part of `misc-extensions`. Public domain.

### Parsing html / Isomorphic web frameworks

*   [cl-sanitize-html (⭐10)](https://github.com/atgreen/cl-sanitize-html/) - OWASP-style HTML sanitization library for Common Lisp, designed for safely rendering untrusted HTML content (like HTML emails or user-generated content). MIT.
    *   partly LLM. [reddit announce](https://old.reddit.com/r/Common_Lisp/comments/1q30bqh/atgreenclsanitizehtml_a_common_lisp_library_for/).
    *   related: [trivial-sanitize](https://codeberg.org/cage/trivial-sanitize)

### HTTPS / Hosting platforms

*   [pure-tls (⭐52)](https://github.com/atgreen/pure-tls) -  Pure Common Lisp TLS 1.3 implementation, HTTPS server with automatic Let's Encrypt certificate. MIT
    *   warn: new code, partly done with LLMs.
    *   read:
        *   [Building a TLS 1.3 implementation in Common Lisp](https://atgreen.github.io/repl-yell/posts/pure-tls/)
        *   [Automatic TLS Certificates for Common Lisp with pure-tls/acme](https://atgreen.github.io/repl-yell/posts/pure-tls-acme/)

### Updating executables / Third-party APIs

*   [cl-selfupdate (⭐16)](https://github.com/atgreen/cl-selfupdate) -  Self-update functionality for Common Lisp executables via GitHub/GitLab Releases. MIT.

### Linting, code formatting / Third-party APIs

*   [ocicl (⭐324)](https://github.com/ocicl/ocicl/)'s built-in linter and auto-fix feature.
*   [lisp-format (⭐61)](https://github.com/eschulte/lisp-format) and [cl-indentify (⭐25)](https://github.com/yitzchak/cl-indentify).

## [Jan 02, 2026](/content/2026/01/02/README.md)

### Reactive programming

*   NEW (2025) · [live-cells (⭐6)](https://github.com/alex-gutev/live-cells-cl/) -  A reactive programming library for Lisp. BSD\_3Clause.

## [Dec 31, 2025](/content/2025/12/31/README.md)

### MCP servers

*   [cl-MCP (⭐98)](https://github.com/cl-ai-project/cl-mcp) - MCP for Common Lisp.
    *   provides a newline‑delimited JSON‑RPC 2.0 transport over stdio or TCP, a small protocol layer (initialize, ping, tools/list, tools/call), and a REPL tool that evaluates forms and returns the last value.

### Expert Systems

*   [WouldWork (⭐6)](https://github.com/davypough/wouldwork) - solve classical planning and constraint satisfaction problems without extensive programming experience. BSD\_3Clause.

### To third parties

*   [coalton-zmq (⭐1)](https://github.com/coalton-lang/coalton-zmq) - ZeroMQ interface for Coalton.
    *   "It's complete enough to be useful for building apps that use ZeroMQ". Many of the official [ZeroMQ examples (⭐1)](https://github.com/coalton-lang/coalton-zmq/tree/main/zmq-examples) are implemented.

### Changing the syntax

*   [Moonli](https://gitlab.com/digikar/moonli) - a Julia/Python-ish syntax layer that transpiles to Common Lisp.
    *   *experimental*.

### HTTP Servers / Hunchentoot plugins

*   [hunchentoot-recycling-taskmaster (⭐12)](https://github.com/y2q-actionman/hunchentoot-recycling-taskmaster) - a taskmaster implementation for Hunchentoot, aiming to improve connection establishment efficiency through thread-pooling and flexible thread count adjustment. BSD\_2Clause.

## [Dec 19, 2025](/content/2025/12/19/README.md)

### To third parties

*   [cl-remizmq](https://fossil.cyberia9.org/cl-remizmq/index) - ZeroMQ sockets, messages, timers, atomics, and proxies.
    *   low-level and high-level APIs. Tested with libzmq 5.2.5, any v4.x and v5.x should work, v3.x may as well.

## [Dec 18, 2025](/content/2025/12/18/README.md)

### Readline, ncurses and other graphical TUI helpers / Third-party APIs

*   [old-norse (⭐22)](https://github.com/nallen05/old-norse) - a low-latency, grid-based terminal graphics engine with an integrated event loop. MIT.
    *   mouse support, 60fps rendering, deploy anywhere via SSH or TTYD.
*   [uncursed (⭐45)](https://github.com/Plisp/uncursed) - cross-platform library for writing terminal interfaces with minimal dependencies. BSD\_3Clause.
    *   a higher-level buffered drawing abstraction and low-level utilities are provided.

## [Dec 15, 2025](/content/2025/12/15/README.md)

### REPLs / Third-party APIs

*   [icl (⭐209)](https://github.com/atgreen/icl) - an enhanced REPL for the terminal. MIT.
    *   based on Slynk: shares many features with Slime.
    *   interactive inspector
    *   experimental `,explain` command that fires up Gemini or Claude CLI.

## [Dec 11, 2025](/content/2025/12/11/README.md)

### JSON

*   [cl-jsonpath](https://git.sr.ht/~hajovonta/cl-jsonpath) - A JSONPath implementation for Common Lisp with 99% test compliance and complete real-world compatibility. MIT. With AI inside.

### Linting, code formatting / Third-party APIs

*   [mallet (⭐97)](https://github.com/fukamachi/mallet) -  A sensible Common Lisp linter that catches real mistakes, not style. MIT.

## [Nov 24, 2025](/content/2025/11/24/README.md)

### Expert Systems

*   [Lisa (⭐9)](https://github.com/youngde811/Lisa) - a production-quality, forward-chaining expert system shell featuring an optimized implementation of Charles Forgy's Rete algorithm, a highly efficient solution to the difficult many-to-many pattern matching problem. MIT.
    *   [Lisa 4.0.0 (⭐9)](https://github.com/youngde811/Lisa/releases/tag/v4.0.0): hybrid Symbolic/LLM Support that integrates Anthropic's Claude with Lisa's symbolic reasoning engine.

### Educational

*   [modularize](https://codeberg.org/shinmera/modularize) -  A modularization framework for Common Lisp. [zlib](https://directory.fsf.org/wiki/License:Zlib).
    *   provides a common interface to segregate major application components.
    *   for instance, by adding module definition options you can introduce mechanisms to tie modules together in functionality, hook into each other and so on.
    *   acts as a wrapper around `defpackage` and integrates into ASDF.
*   [asdf-linguist (⭐36)](https://github.com/eudoxia0/asdf-linguist) - Extensions for ASDF for compiling various languages and running various preprocessing tools on files in your project. [Expat](https://directory.fsf.org/wiki/License:Expat).
    *   Sass, LESS, Myth, C, C++, Fortran, CSS/JS minifiers, ParensScript, Make, CMake, org-mode, pandoc, dot, diita…
    *   currently archived and unmaintained.

### C, C++

*   [Cicili (⭐52)](https://github.com/saman-pasha/cicili/) - C generator macro-driven language. GPL3.0.
    *   "can use lisp libraries to produce compile time content like html, json, sql, ... for inside C generated code".
*   [crypto-shortcuts](https://codeberg.org/shinmera/crypto-shortcuts) - Collection of common crypto shortcuts. [zlib](https://directory.fsf.org/wiki/License:Zlib).

### Persistent object databases

*   [ubiquitous](https://codeberg.org/shinmera/ubiquitous) - A library providing easy-to-use persistent configuration storage. [zlib](https://directory.fsf.org/wiki/License:Zlib).

### Graph databases

*   [restagraph (⭐0)](https://github.com/JermellB/restagraph) - an app that dynamically generates REST APIs for a Neo4j database, using a schema defined within the database. [GPL3](http://www.gnu.org/copyleft/gpl.html).

### JSON

*   [pantry (⭐4)](https://github.com/dotemacs/pantry) - client library for the [Pantry JSON storage service](https://getpantry.cloud/). BSD.

### Parsing html / Isomorphic web frameworks

*   👍 [Plump](https://codeberg.org/shinmera/plump) - A lenient HTML/XML parser, tolerant on malformed markup. [zlib](https://directory.fsf.org/wiki/License:Zlib). Best used with [lquery](https://codeberg.org/shinmera/lquery) and [clss](https://codeberg.org/shinmera/CLSS).

### YAML

*   [trivial-extensible-sequences](https://codeberg.org/shinmera/trivial-extensible-sequences) - Portability library for the extensible sequences protocol ([SBCL documentation](http://www.sbcl.org/manual/#Extensible-Sequences)). [zlib](https://directory.fsf.org/wiki/License:Zlib).
*   also cl-containers, cl-data-structures, serapeum
*   also cl-containers, cl-data-structures
*   Serapeum's hash-table functions: `dict` etc.
*   [bst](https://codeberg.org/glv/bst) - Binary Search Tree. [GPL3](http://www.gnu.org/copyleft/gpl.html).
*   [cl-freelock (⭐28)](https://github.com/ItsMeForLua/cl-freelock) - thread-safe, lock-free queues optimized for different use cases and hardware. The library offers three queue types, each designed for specific concurrency patterns and performance requirements.
    *   On systems with many cores, cl-freelock demonstrates up to 3.2x performance improvements over competing libraries.
*   [cl-containers (⭐72)](https://github.com/hraban/cl-containers) - an extensive library of data structures and utilities - queues, trees, heaps, doubly-linked lists, sets, bags,... [MIT](https://opensource.org/licenses/MIT)
    *   and a "standard interface so that they are simpler to use and so that changing design decisions becomes significantly easier".

### Objective-C

*   [cl-nextstep (⭐48)](https://github.com/byulparan/cl-nextstep) -  Cocoa binding for Common Lisp on macOS.
*   [cocoas](https://codeberg.org/shinmera/cocoas) -  A toolkit library to help deal with CoreFoundation, Cocoa, and objc. zlib.

### Emacs Lisp

*   [Trial](https://codeberg.org/shirakumo/trial) - Trial is an OpenGL game engine with a heavy focus on modularity. It is supposed to provide a large toolkit of useful bits and pieces from which you can create a game. Custom: [zlib](https://directory.fsf.org/wiki/License:Zlib) with a political clause added.
    *   the [Kandria](https://kandria.com/) game is built with Trial.
*   [trivial-gamekit (⭐179)](https://github.com/borodust/trivial-gamekit) – With this small framework you would be able to make simple 2D games: draw basic geometric forms, images and text, play sounds and listen to mouse and keyboard input. [MIT](https://opensource.org/licenses/MIT).
*   [Queen.lisp (⭐61)](https://github.com/mishoo/queen.lisp) - Chess Utilities For Common Lisp. MIT.
    *   board generation (0x88 method), move generation, FEN/SAN/PGN parser and generator, basic evaluation engine.
*   [trivial-svg (⭐26)](https://github.com/calsys456/trivial-svg) - render SVG images to PNG using Vecto and zpb-ttf. 0BSD.
*   [Qtools](https://codeberg.org/shinmera/qtools/) - A Qt toolkit, based on CommonQt. [zlib](https://directory.fsf.org/wiki/License:Zlib) Also [Qtools-ui](https://codeberg.org/shinmera/qtools-ui) (premade UI components), with [videos](https://www.youtube.com/watch?v=KwASFOhYta4\&index=7\&list=PLkDl6Irujx9Mh3BWdBmt4JtIrwYgihTWp).
*   [file-select](https://codeberg.org/shinmera/file-select) -  A library to invoke the native system file dialog to select or create files. Zlib.

### Open-source

*   ⭐ [CCL](https://ccl.clozure.com/) - Clozure Common Lisp; compiler-only implementation, generates native code.  [LLGPL](http://opensource.franz.com/preamble.html).

### Other implementations

*   [CMUCL](http://www.cons.org/cmucl/) - An implementation from Carnegie Mellon University. Public domain. SBCL is a fork of CMUCL.

### Tools to work with different implementations

*   [cl-all](https://codeberg.org/shinmera/cl-all) - A script to run Lisp snippets in multiple implementations. This allows you to quickly compare implementation behaviour and differences. [zlib](https://directory.fsf.org/wiki/License:Zlib).

### Tree-sitter grammars

*   👍 [serapeum (⭐514)](https://github.com/ruricolist/serapeum/) - Another general-purpose utility library. [Expat](https://directory.fsf.org/wiki/License:Expat).

### Portability layers

*   [trivial-arguments](https://codeberg.org/shinmera/trivial-arguments) - A portable library to retrieve the arguments list and argument types of a function. [zlib](https://directory.fsf.org/wiki/License:Zlib).
*   [definitions](https://codeberg.org/shinmera/definitions) - a general definitions introspection library. It gives you the ability to retrieve definitions or bindings associated with designators such as symbols, packages, and names in general. [zlib](https://directory.fsf.org/wiki/License:Zlib).

### Iteration

*   [Khazern (⭐21)](https://github.com/s-expressionists/Khazern) - An implementation of CL:LOOP that can be used in any CL implementation without replacing the core CL:LOOP, is extensible and has a "batteries included" extension system with many useful iteration constructs.

### Other books

*   [Building Problem Solvers](https://www.qrg.northwestern.edu/BPS/readme.html) ([PDF](https://www.qrg.northwestern.edu/BPS/BPS-Searchable.pdf)) by Ken Forbus and Johan de Kleer, made available for free by MIT Press - a  unique book among standard artificial intelligence texts in combining science and engineering, theory and craft to describe the construction of AI reasoning systems, and including code illustrating the ideas.

### HTTP Servers

*   [portableaserve (⭐9)](https://github.com/sharplispers/portableaserve) - an attempt to provide the functionality of Franz.com's [AllegroServe web server (⭐203)](https://github.com/franzinc/aserve) (open-source but tied to AllegroCL) to other lisp implementations.
    *   the system named `aserve` on Quicklisp.
    *   AllegroServe is open-source: LGPL2.1.
    *   it provides:
        *   HTTP/1.1 compliant web server capable of serving static and dynamic pages.
        *   SSL for client an server, web proxy, CGI, chunking, compress and inflate files on the fly,
        *   A publish function that builds a page from static and dynamic data and handles caching of the result, with access rights.
    *   Allegro's [Aserve documentation (⭐203)](https://github.com/franzinc/aserve/blob/master/doc/aserve.md)
    *   ! not all AllegroServe tests pass on portableaserve.
    *   [zaserve (⭐8)](https://github.com/gendl/aserve) - a portable fork of AllegroServe [LLGPL](http://opensource.franz.com/preamble.html).

### Web frameworks / Clack plugins

*   [radiance](https://codeberg.org/shirakumo/radiance) - A web application environment and framework . [zlib](https://directory.fsf.org/wiki/License:Zlib).

### Querying HTML/DOM, web scraping / Isomorphic web frameworks

*   👍 [lquery](https://codeberg.org/shinmera/lquery) - A jQuery-like HTML/DOM manipulation library. [zlib](https://directory.fsf.org/wiki/License:Zlib).

### URI and IP handling / Isomorphic web frameworks

*   [cl-slug (⭐2)](https://github.com/lisp-maintainers/cl-slug) - a small library to make slugs, mainly for URIs, transform in CamelCase, remove accentuation and punctuation, for english and beyond. [LLGPL](http://opensource.franz.com/preamble.html).

### Javascript / Isomorphic web frameworks

*   [SLip](https://lisperator.net/slip/) - an aspiring Common Lisp environment in the browser.
    *   Self-hosting compiler, TCO, CLOS, structures, conditions, loop and format, JavaScript "FFI", green threads…
    *   in-browser development environment inspired by Emacs and Slime based on [Ymacs](https://lisperator.net/ymacs/).
    *   [Live demo](https://lisperator.net/s/slip/)!

### Deployment / Hosting platforms

*   [Nearly Free Speech](https://www.nearlyfreespeech.net/) - 25+ programming languages, pay for what you use.
    *   SBCL and GNU CLISP

### Others / Web project skeletons and generators

*   [LASS](https://codeberg.org/shinmera/LASS) -  Lisp Augmented Style Sheets. Largely inspired by SASS. Zlib.
*   [find-port (⭐0)](https://github.com/lisp-maintainers/find-port) -  Programmatically find open ports. [MIT](https://opensource.org/licenses/MIT).
*   [dns-client](https://codeberg.org/Shinmera/dns-client) - DNS record client. See [documentation](https://shinmera.github.io/dns-client/). [zlib](https://directory.fsf.org/wiki/License:Zlib).

### Others / Email

*   [parcom/email (⭐90)](https://github.com/fosskers/parcom/?tab=readme-ov-file#email-addresses) - types and parsers for RFC5322 email addresses. The implementation is RFC-compliant and particularly memory-efficient for well-behaved addresses.

### Others / Third-party APIs

*   [pirá (⭐30)](https://github.com/fukamachi/pira) - Unofficial AWS SDK for Common Lisp.
    *   "Pirá is a modern, unofficial AWS SDK for Common Lisp built on the Smithy protocol framework. It provides comprehensive coverage of AWS services through auto-generated client code from official AWS service models."
    *   Supports 400+ AWS services
    *   Multiple Protocols: REST-JSON, REST-XML, AWS Query, EC2 Query, and AWS JSON.
*   [tooter](https://codeberg.org/shinmera/tooter) - a client library implementing the full v1 REST API protocol for Mastodon. [zlib](https://directory.fsf.org/wiki/License:Zlib).
*   [humbler](https://codeberg.org/shinmera/humbler) - A Tumblr API interface. [zlib](https://directory.fsf.org/wiki/License:Zlib).
*   [multiposter](https://codeberg.org/shinmera/multiposter) - post to multiple services simultaneously. [zlib](https://directory.fsf.org/wiki/License:Zlib).

### Event processing / Third-party APIs

*   [simple-tasks](https://codeberg.org/shinmera/simple-tasks) - A very simple task scheduling framework. [zlib](https://directory.fsf.org/wiki/License:Zlib).
    *   saves the return values and the task environment in case of failure, so we can inspect it later.
*   [deeds](https://codeberg.org/shinmera/deeds) - Deeds is an Extensible Event Delivery System. It allows for efficient event delivery to multiple handlers with a complex event filtering system. [zlib](https://directory.fsf.org/wiki/License:Zlib).

### Readline, ncurses and other graphical TUI helpers / Third-party APIs

*   🔥 [cl-tuition (⭐158)](https://github.com/atgreen/cl-tuition) -  A Common Lisp library for building rich, responsive TUIs. MIT.
    *   model-view-update Elm architecture, reusable widgets (text input, spinner, progress bar…), mouse support, layout helpers…
*   [cl-termbox2 (⭐12)](https://github.com/garlic0x1/cl-termbox2) - [Termbox2 (⭐814)](https://github.com/termbox/termbox2) bindings.
    *   "termbox2 is a terminal I/O library for creating TUIs. It is a slim alternative to the ubiquitous ncurses library. Unlike ncurses, it has a tighter API, and comes with built-in support for popular terminals if a terminfo db is not present on the system."
*   [text-draw](https://codeberg.org/shinmera/text-draw) - Toolkit to draw graphics using pure Unicode text only: boxes, backgrounds, checkboxes and radio buttons, lines, arrows, tables, trees… zlib.

### Emacs / Third-party APIs

*   [sly-mrepl-db](https://gitlab.com/akashadutchie/sly-mrepl-db) - from the debugger, evaluate expressions in a REPL with frame context (and not only in the minibuffer).

### Lem / Third-party APIs

*   🚀 [Rooms: Lem on the cloud](https://www.youtube.com/watch?v=IMN7feOQOak) (video presentation)
    *   "Rooms is a product that runs Lem, a text editor created in Common Lisp, in the Cloud and can be used by multiple users."

### LispWorks / Third-party APIs

*   [lw-rich-text](https://codeberg.org/fourier/lw-rich-text/) - LispWorks panes with support for HTML-like markup.

### Online editors / Third-party APIs

*   [trivial-sanitize](https://codeberg.org/cage/trivial-sanitize) -  clean html strings: `"<a>foo</a>"` → `"foo"`. [LLGPL](http://opensource.franz.com/preamble.html).
*   [Parachute](https://codeberg.org/shinmera/parachute) - An extensible and cross-compatible testing framework. With test dependencies, conditions, fixtures and restarts. [zlib](https://directory.fsf.org/wiki/License:Zlib).
*   [CLUnit2](https://codeberg.org/cage/clunit2/) - A unit testing library. [MIT](https://opensource.org/licenses/MIT).
*   [testiere](https://cicadas.surf/cgit/colin/testiere.git/about/) - a testing utility where tests are included at the top of a `defun/t` form. They are run when you recompile your functions interactively. With mocking and stubbing support. [GPL3](http://www.gnu.org/copyleft/gpl.html).
    *   [testiere-mode (⭐3)](https://github.com/dotemacs/testiere-mode.el) for Emacs, to hide and show the `#+testiere` section.

### Caching (serialization) / Third-party APIs

*   [cl-naive-store](https://gitlab.com/naive-x/cl-naive-store) - a naive persisted, in memory (lazy loading), indexed, document store for Common Lisp. [MIT](https://opensource.org/licenses/MIT).
    *   see [the introductory blog post](https://zaries.wordpress.com/2022/05/31/cl-naive-store/)
    *   dare we add: used in production by the author's company (ASTN Group, see [awesome-lisp-companies (⭐654)](https://github.com/azzamsa/awesome-lisp-companies/))

### Compression / decompression / Third-party APIs

*   [zippy](https://codeberg.org/shinmera/zippy) -  A ZIP archive format library based on 3bz. [zlib](https://directory.fsf.org/wiki/License:Zlib).

### Date and time / Third-party APIs

*   [fuzzy-dates](https://codeberg.org/shinmera/fuzzy-dates) -  A library to fuzzily parse date and time strings. Zlib.

### Data validation / Third-party APIs

*   [ratify](https://codeberg.org/shinmera/ratify) - A collection of utilities to ratify, validate and parse inputs. [zlib](https://directory.fsf.org/wiki/License:Zlib).

### Developer utilities / Third-party APIs

*   [trivial-benchmark](https://codeberg.org/shinmera/trivial-benchmark) - Tiny benchmarking library. [zlib](https://directory.fsf.org/wiki/License:Zlib).
    *   a similar macro (`benchmark`) is part of [trivial-time (⭐6)](https://github.com/aartaka/trivial-time), providing support for more implementations (ABCL, Allegro, CCL, CLISP, ECL).
    *   Indeed, most trivial-benchmark's metrics are only implemented on SBCL. On other implementations, it measures real and user-space time (and not bytes allocated (it does for ECL), system run-time or GC run-time).

### Documentation builders / Third-party APIs

*   [Staple](https://codeberg.org/shinmera/staple) - a tool to generate documentation pages using an HTML template. Uses the existing README, adds docstrings, crossreferences and links to the CLHS. [zlib](https://directory.fsf.org/wiki/License:Zlib).
*   🟢 \[NEW in 2025] [HyperDoc](https://hyperdoc.khinsen.net/) - scientific publications that combine code, data, and computed results with explanatory text, and software documentation that is an integral part of a software system, rather than a pile of documents remaining outside of it.

### Files and directories / Third-party APIs

*   [pathname-utils](https://codeberg.org/shinmera/pathname-utils) - A collection of utilities to help with pathname operations. [zlib](https://directory.fsf.org/wiki/License:Zlib).
    *   [filesystem-utils](https://codeberg.org/shinmera/filesystem-utils) - deal with common problems with filesystems, such as listing files, probing file types, determining default directories, etc.
    *   no dependencies, doesn't access the filesystem.
    *   [file-attributes](https://codeberg.org/shinmera/file-attributes) -  access to common file attributes (uid, gid, permissions, ctime, mtime, atime).
*   [file-finder (⭐16)](https://github.com/lisp-maintainers/file-finder/) - File-object finder Common Lisp library. Enable rapid file search, inspection and manipulation. [GPL3](http://www.gnu.org/copyleft/gpl.html).
*   [mmap](https://codeberg.org/shinmera/mmap) - Portable mmap file memory mapping utility library. [zlib](https://directory.fsf.org/wiki/License:Zlib).
*   [trivial-glob (⭐16)](https://github.com/fukamachi/trivial-glob) -  Shell-style glob pattern matching and filesystem globbing for Common Lisp. MIT.
    *   `(glob "**/*.lisp")`
*   [file-notify](https://codeberg.org/shinmera/file-notify) - a cross-platform library for file change detection. [zlib](https://directory.fsf.org/wiki/License:Zlib).

### Git / Third-party APIs

*   [git-api](https://codeberg.org/fourier/git-api) - Common Lisp library to access a git repository. It doesn't need git or libgit installed. [BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).

### i18n / Third-party APIs

*   [cl-i18n](https://codeberg.org/cage/cl-i18n) - an i18n library. Load translations from GNU gettext text or binary files or from its native format. Localisation helpers of plural forms. [LLGPL](http://opensource.franz.com/preamble.html).
*   [fluent (⭐19)](https://github.com/fosskers/fluent) - implementation of [Fluent (⭐1.7k)](https://github.com/projectfluent/fluent/), a modern localisation system. MPL-2.0.
*   [oxenfurt](https://codeberg.org/shinmera/oxenfurt) - A  client library for the Oxford dictionary API. [zlib](https://directory.fsf.org/wiki/License:Zlib).

### PDF / Third-party APIs

*   [cl-pslib](https://codeberg.org/cage/cl-pslib) - a (thin) wrapper around the [pslib](http://pslib.sourceforge.net/) library for generating PostScript files. Also [cl-pslib-barcode](https://codeberg.org/cage/cl-pslib-barcode). [LLGPL](http://opensource.franz.com/preamble.html).

### System interface / Third-party APIs

*   [machine-state](https://codeberg.org/shinmera/machine-state/) -  Retrieve machine state information about CPU time, memory usage, thread processing time, etc.

## [Jul 14, 2025](/content/2025/07/14/README.md)

### MCP servers

*   [40ants-MCP (⭐57)](https://github.com/40ants/mcp) - a framework for building Model Context Protocol servers in Common Lisp.
*   [Lisply MCP (⭐54)](https://github.com/gornskew/lisply-mcp) - a generic Node.js wrapper meant to work with pretty much any language backend which can support "eval" and http .
    *   By default, it comes configured to work with an existing reference-implementation backend CL-based container image which it will pull and run on-demand.

### JSON

*   [parcom/json (⭐90)](https://github.com/fosskers/parcom) - An extension to `parcom` for simple, fast, no-dependency JSON parsing.

### TOML

*   [clop (⭐24)](https://github.com/sheepduke/clop) - A 1.0-compliant TOML parser.
*   [parcom/toml (⭐90)](https://github.com/fosskers/parcom) - An extension to `parcom` for simple, no-dependency TOML parsing.

### XML

*   [parcom/xml (⭐90)](https://github.com/fosskers/parcom) - An extension to `parcom` for simple, fast XML parsing.

### HTTP Servers / Clack plugins

*   [hismetic (⭐0)](https://github.com/dertuxmalwieder/cl-hismetic) - Security for Clack-based web applications. [Expat](https://directory.fsf.org/wiki/License:Expat).

## [May 16, 2025](/content/2025/05/16/README.md)

### Plotting / Third-party APIs

*   lisp-stat's [plot (vega-lite) (⭐40)](https://github.com/Lisp-Stat/plot) - a Vega-lite DSL. MS-PL.
    *   includes functions for text-based plotting that work in the REPL, and JavaScript visualisations that are rendered in a browser.
    *   [emacs-vega-view (⭐154)](https://github.com/applied-science/emacs-vega-view?tab=readme-ov-file#common-lisp) - an Emacs plugin that allows to display a Vega plot from a lisp-stat expression in a buffer.

## [May 07, 2025](/content/2025/05/07/README.md)

### Documentation builders / Third-party APIs

*   [adp (⭐4)](https://github.com/HectareaGalbis/adp) -  Common Lisp documentation generator using Scribble files. [MIT](https://opensource.org/licenses/MIT).

## [Apr 28, 2025](/content/2025/04/28/README.md)

### Package declarations / Third-party APIs

*   [cl-reexport (⭐13)](https://github.com/takagi/cl-reexport) - when you want to import and re-export many symbols at once and `:include` or `:exclude` some.

### Security / Third-party APIs

*   [safe-read (⭐46)](https://github.com/phoe/safe-read) - a variant of READ secure against internbombing, excessive input and macro characters. [BSD\_2Clause](https://directory.fsf.org/wiki/License:BSD_2Clause).

## [Apr 23, 2025](/content/2025/04/23/README.md)

### Online editors / Third-party APIs

*   [MaxPC (⭐50)](https://github.com/eugeneia/maxpc) - a simple and pragmatic library for writing parsers and lexers based on combinatory parsing.
    *   MaxPC is capable of parsing deterministic, context-free languages, provides powerful tools for parse tree transformation and error handling, and can operate on sequences and streams.
    *   excellent documentation.
*   [parcom (⭐90)](https://github.com/fosskers/parcom) - Simple parser combinators for Common Lisp, in the style of Haskell’s `parsec` and Rust’s `nom`. [MPL-2.0](http://mozilla.org/MPL/2.0/).

## [Apr 09, 2025](/content/2025/04/09/README.md)

### Emacs Lisp

*   🆕 [Barium](https://tomscii.sig7.se/barium/) - an X widget toolkit, directly accessing the X client library and other platform libraries (OpenGL, Cairo). [MIT](https://opensource.org/licenses/MIT).
    *   with menus, panes, tabs, dialogs, a file chooser, a flexible event loop…
    *   not a wrapper of another toolkit. Allows incremental GUI development.

### Web views

*   [ceramic](https://ceramic.github.io/) - a wrapper around simpler tools to create and build an Electron app for Common Lisp. It is currently broken and unmaintained, but some tools are workth having a look at.
*   NOTE: the main idea in embedding a lisp web app in Electron is to start the lisp webserver as an async process from Electron's `main.js` file, and to point the Electron window to the localhost URL. That's it.
*   [cl-webui (⭐43)](https://github.com/garlic0x1/cl-webui/) - bindings for [webui](https://webui.me/), that allows to use any web browser or WebView as GUI.
*   [clogframe (⭐1.8k)](https://github.com/rabbibotton/clog/tree/main/clogframe) - an executable wrapper for webview\.h, allowing to display any web application served by a Common Lisp server.
    *   clogframe does *not* induce the use of the whole CLOG framework.

## [Apr 08, 2025](/content/2025/04/08/README.md)

### Clojure

*   NEW! in 2025 [clj-coll (⭐85)](https://github.com/dtenny/clj-coll) -  Clojure collection and sequence APIs in Common Lisp, with optional Clojure collection syntax. [Eclipse](http://www.eclipse.org/legal/epl-v10.html).
    *   provides immutable Cons, Queue, PersistentList, capabilities as well as Vector, Set, and Map analogues built on FSet (but accessed entirely via Clojure APIs).
    *   optional read syntax so you can type `{:a 1 :b 2}`, `#{1 2 3}`, and `[1 2 3]`.

## [Mar 31, 2025](/content/2025/03/31/README.md)

### Emacs Lisp

*   [claw-raylib (⭐85)](https://github.com/bohonghuang/claw-raylib) - Fully auto-generated Common Lisp bindings to Raylib and Raygui using claw and cffi-object. Apache 2.0.
*   [raylib (⭐47)](https://github.com/fosskers/raylib/) (2025) - Hand-written bindings to Raylib for improved performance and smaller dependency footprint. [MPL-2.0](http://mozilla.org/MPL/2.0/).

## [Mar 08, 2025](/content/2025/03/08/README.md)

### Around the OpenAI API

*   [openai-openapi-client](https://codeberg.org/kilianmh/openai-openapi-client) - semi-automatically generated Openapi client updated frequently from the [official Openapi specification (⭐2.6k)](https://github.com/openai/openai-openapi/blob/master/openapi.yaml). AGPL-3.
    *   available on Ultralisp.
*   [cl-completions (⭐36)](https://github.com/atgreen/cl-completions) - LLM completions.
    *   makes it easy to create GPT functions in Common Lisp.
    *   Ollama support.
*   [cl-embeddings (⭐15)](https://github.com/atgreen/cl-embeddings) - LLM embeddings.
*   [cl-chroma (⭐12)](https://github.com/atgreen/cl-chroma) - the vector DB interface.
*   [Caten (⭐245)](https://github.com/hikettei/Caten) -  Deep Learning Compiler based on Polyhedral Compiler and Light-weight IRs, and Optimizing Pattern Matcher, written in Common Lisp

### Machine Learning

*   [llama.cl (⭐66)](https://github.com/snunez1/llama.cl) - implementation of Llama inference operations. MIT.
    *   "Enables researchers and developers to explore LLM techniques within the Common Lisp ecosystem, leveraging the language's capabilities for interactive development and integration with symbolic AI systems."

### Educational

*   [OpenMusic (⭐433)](https://github.com/openmusic-project/openmusic/) visual programming / computer-aided composition environment. [GPL3](http://www.gnu.org/copyleft/gpl.html). Developped at [IRCAM](https://www.stms-lab.fr/team/representations-musicales/), France.
*   [OM7 (⭐176)](https://github.com/openmusic-project/om7) - a new implementation of the OpenMusic visual programming and computer-aided composition environment including a number of improvements on graphical interface, computational mode, and connection to external software libraries. [GPL3](http://www.gnu.org/copyleft/gpl.html).
    *   an extension: [rq (⭐10)](https://github.com/openmusic-project/RQ) - a library for rhythm transcription in OpenMusic (version 6.10 and later). [demo video](https://www.youtube.com/watch?v=XVEllB0TtVs). [GPL3](http://www.gnu.org/copyleft/gpl.html).
*   [Incudine](http://incudine.sourceforge.net/) -  Music/DSP programming environment for Common Lisp. Useful to design software synthesizers or sound plugins from scratch. It is also a compositional tool that allows to produce high quality sounds controllable at the sample level, defining and redefining the digital signal processors and the musical structures on-the-fly.
*   [CLM](https://ccrma.stanford.edu/software/clm/) - Common Lisp Music is a music synthesis and signal processing package in the Music V family. It provides much the same functionality as Stk, Csound, SuperCollider, PD, CMix, cmusic, and Arctic — a collection of functions that create and manipulate sounds, aimed primarily at composers (in CLM's case anyway).
    *   [common-tones (⭐12)](https://github.com/theraphonics/common-tones) - a fork of CLM5 with modern Lisp (ASDF, cffi…). [BSD\_3Clause](https://directory.fsf.org/wiki/License:BSD_3Clause).
*   [Slippery Chicken (⭐84)](https://github.com/mdedwards/slippery-chicken/) - Algorithmic composition library which outputs Midi, Common Music Notation, pdf-score via Lilypond and sound via Common Lisp Music. [GPL3](http://www.gnu.org/copyleft/gpl.html).
    *   with documentation: <https://michael-edwards.org/sc/>
*   [Common Music (⭐26)](https://github.com/ormf/cm) - the repository of an
    ancient version of Common Music (version 2.12.0), the presumably
    last version which ran on Common Lisp dating from around 2007-09,
    before work on Common Music shifted to (scheme-based) cm3.
    *   note: old project but working.
    *   [cm-incudine (⭐9)](https://github.com/ormf/cm-incudine) - extends Common Music 2 with realtime capabilities. GPL2.
*   [cl-patterns (⭐89)](https://github.com/defaultxr/cl-patterns) - a system for composing music via Lisp code, heavily inspired by SuperCollider’s patterns system, with aims to implement much of it, but in a more robust, expressive, consistent, reflective, and lispy way. Audio output through SuperCollider, with preliminary support for Incudine, and MIDI through ALSA.
*   [Music (⭐41)](https://github.com/MegaLoler/Music) - A framework for musical expression in Lisp with a focus on music theory (built from scratch, unrelated to Common Music).
*   [Harmony](https://shirakumo.github.io/harmony) - A real-time sound processing and playback system. [zlib](https://directory.fsf.org/wiki/License:Zlib).
    *   "provides you with audio processing tools as well as an audio server to play back music, sfx, and so forth."
    *   using [cl-mixed (⭐30)](https://github.com/Shirakumo/cl-mixed) for the mixing and sound processing library.
*   [easy-audio (⭐24)](https://github.com/shamazmazum/easy-audio) - a collection of audio decoders and metadata readers.
*   [scheduler (⭐9)](https://github.com/byulparan/scheduler) - The time based musical event scheduler for Common Lisp. [Apache2.0](https://directory.fsf.org/wiki/License:Apache2.0).
*   [Common Music Notation](https://ccrma.stanford.edu/software/cmn/) - Common Music Notation (CMN) provides a package of functions to hierarchically describe a musical score. Public domain.
*   [osc (⭐38)](https://github.com/zzkt/osc) - an implementation of the Open Sound Protocol. [LGPL2.1](http://www.gnu.org/licenses/old-licenses/lgpl-2.1.html).
*   [cl-mpg123 (⭐5)](https://github.com/Shirakumo/cl-mpg123), [cl-opus (⭐8)](https://github.com/Shirakumo/cl-opus) (OGG/Opus), [cl-vorbis (⭐4)](https://github.com/Shirakumo/cl-vorbis) (OGG/Vorbis), [cl-SoLoud (⭐2)](https://github.com/Shirakumo/cl-soloud), [cl-out123 (⭐5)](https://github.com/Shirakumo/cl-out123) (libout123), [cl-flac (⭐2)](https://github.com/Shirakumo/cl-flac)
*   [csound (⭐1.5k)](https://github.com/csound/csound) - A sound and music computing system. Includes CFFI and FFI interfaces for Common Lisp.
*   [cl-collider (⭐265)](https://github.com/byulparan/cl-collider) - A [SuperCollider](http://supercollider.github.io/) client for CommonLisp. With a [tutorial (⭐21)](https://github.com/defaultxr/cl-collider-tutorial) and [live coding demos](https://www.youtube.com/watch?v=xzTH_ZqaFKI). Public domain.
*   [cl-openal (⭐37)](https://github.com/zkat/cl-openal) - bindings for the OpenAL audio library. Public domain.

## [Mar 01, 2025](/content/2025/03/01/README.md)

### Monitoring / Hosting platforms

*   [lisp-sentry](https://gitlab.com/lockie/lisp-sentry) - A full-featured Common Lisp client library for Sentry application monitoring software. MIT.
    *   light in dependencies, provides Sentry with source code in stack traces, supports  file attachments, event breadcrumbs, automatically populated execution contexts, threads and user reports, GPU information.
    *   supports only SBCL

## [Feb 16, 2025](/content/2025/02/16/README.md)

### JSON

*   [JOSE (⭐39)](https://github.com/fukamachi/jose) - A JSON Object Signing and Encryption (JOSE) implementation for Common Lisp. BSD\_2Clause.

### Java

*   [open-ldk (⭐312)](https://github.com/atgreen/openldk) - A Java JIT Compiler and Runtime in Common Lisp. [GPL3.0](https://directory.fsf.org/wiki/License:Apache2.0). (Work In Progress)
    *   "bridges the gap between Java and Common Lisp by incrementally translating Java bytecode into Lisp, which is then compiled into native machine code for execution. This unique approach allows Java classes to be seamlessly mapped to Common Lisp Object System (CLOS) classes, enabling effortless integration between Java and Common Lisp codebases."
    *   "provides a practical solution for integrating Java libraries into a Lisp-based workflow without the need for an out-of-process Java runtime environment."

## [Feb 05, 2025](/content/2025/02/05/README.md)

### YAML

*   [docker-lisp-gamedev](https://gitlab.com/lockie/docker-lisp-gamedev) - A Docker image containing tools necessary for Common Lisp game development and deployment. Comes in Linux and Windows variety. Thoroughly tested via CI.

## [Feb 04, 2025](/content/2025/02/04/README.md)

### YAML

*   [40ants/setup-lisp (⭐30)](https://github.com/40ants/setup-lisp) -  GitHub Action to Setup Common Lisp tools.
    *   updates ASDF, installs Qlot, installs Roswell
    *   for multiple implementations
    *   for Ubuntu, OSX and Windows.
    *   Example use: [Trial's CI (⭐1.1k)](https://github.com/Shirakumo/trial/blob/master/.github/workflows/examples.yml)

## [Feb 01, 2025](/content/2025/02/01/README.md)

### Plotting / Third-party APIs

*   [plotly-user (⭐9)](https://github.com/ajberkley/plotly-user) -  Use plotly in your browser to explore data from a Common Lisp REPL. [BSD\_3Clause](https://directory.fsf.org/wiki/License:BSD_3Clause).

## [Jan 31, 2025](/content/2025/01/31/README.md)

### LispWorks / Third-party APIs

*   [lw-plugins (⭐33)](https://github.com/apr3vau/lw-plugins) -  LispWorks Plugins by April & May. OBSD.
    *   terminal integration, code folding, side tree, markdown highlighting, Nerd Fonts, fuzzy-matching, enhanced directory mode, expand region, pair editing, SVG rendering…

## [Jan 22, 2025](/content/2025/01/22/README.md)

### Other DB wrappers

*   [cl-bunny (⭐15)](https://github.com/cl-rabbit/cl-bunny) -  Common Lisp RabbitMQ client based on IOLib. MIT.

### Web Development

*   NEW [Web Apps in Lisp: Know-how](https://web-apps-in-lisp.github.io/) - tutorial and reference material to build interactive web apps in Common Lisp. CC-BY.

### Showcase

*   [vend (⭐129)](https://github.com/fosskers/vend) - Just vendor your dependencies! [MPL-2.0](http://mozilla.org/MPL/2.0/).

### Caching (serialization) / Third-party APIs

*   [cl-store (⭐60)](https://github.com/skypher/cl-store) - a portable serialization package which gives you the ability to store all common-lisp data types into streams. MIT.
    *   Call `store object "file.bin")` to store a (possibly compound) lisp object to disk, and `restore` to get it back.
*   [conspack (⭐101)](https://github.com/conspack/cl-conspack) - binary serialization.
*   🚀 [cl-binary-store (⭐54)](https://github.com/ajberkley/cl-binary-store) -  A fast Common Lisp binary serializer/deserializer. BSD\_3Clause. See [reddit announce](https://www.reddit.com/r/Common_Lisp/comments/1hz5879/new_binary_serializationdeserialization_library/) (2025).
    *   "A super fast and customizable serializer/deserializer of Common Lisp objects to/from a very compact binary format. Equality of objects, circular references, and the full Common Lisp type system are supported. Specialized arrays (on SBCL) are stored/restore at lightning speed."

### Compression / decompression / Third-party APIs

*   [deoxybyte-gzip](https://github.com/keithj/deoxybyte-gzip) -  Common Lisp interface to zlib via CFFI. GPL3.
    *   This system provides gzip and gunzip functions and a Gray-streams implementation, both built on a set of lower-level zlib functions.

## [Dec 11, 2024](/content/2024/12/11/README.md)

### YAML

*   [rope (⭐21)](https://github.com/garlic0x1/rope) -  Immutable Ropes for Common Lisp. MIT.
    *   see also: ropes in Sycamore.

## [Dec 10, 2024](/content/2024/12/10/README.md)

### Others / Third-party APIs

*   [numericals (⭐56)](https://github.com/digikar99/numericals) -  SIMD powered simple-math numerical operations on arrays for Common Lisp through CFFI \[still experimental]. MIT.
    *   documentation: <https://digikar99.github.io/numericals/>
*   [dense-arrays (⭐27)](https://github.com/digikar99/dense-arrays) -  Numpy like array object for common lisp. MIT.

## [Dec 09, 2024](/content/2024/12/09/README.md)

### Community

*   [Lisp Jabber/XMPP channel](https://xmpp.link/#lisp@conference.a3.pm?join)

### Web frameworks / Isomorphic web frameworks

*   [mold-desktop](https://codeberg.org/mmontone/mold-desktop) - a programmable desktop.
*   \[WIP] [clog-moldable-inspector](https://codeberg.org/khinsen/clog-moldable-inspector) - A moldable Common Lisp object inspector based on CLOG. The inspector is thus shown in a Web browser.

## [Nov 13, 2024](/content/2024/11/13/README.md)

### HTTP Servers / Clack plugins

*   [clack-cors](https://40ants.com/clack-cors/) - A Clack middleware to set CORS related HTTP headers. — Unlicense.
*   [clack-promotheus](https://40ants.com/clack-prometheus/) - Clack middleware to serve stats in Prometheus format. Unlicense.

### HTML generators and templates / Isomorphic web frameworks

*   [hsx (⭐40)](https://github.com/skyizwhite/hsx/) - An easily composable HTML5 generation library with the most simplistic syntax. [MIT](https://opensource.org/licenses/MIT).

## [Nov 12, 2024](/content/2024/11/12/README.md)

### Mobile

*   [sbcl-termux-build (⭐53)](https://github.com/bohonghuang/sbcl-termux-build/) - Prebuilt SBCL binary for Android (Termux).

## [Oct 31, 2024](/content/2024/10/31/README.md)

### Others / Web project skeletons and generators

*   [mobiledetect (⭐4)](https://github.com/Junker/mobiledetect) - System for detecting mobile devices (including tablets) in User-Agent strings. MIT.
*   [random-ua (⭐3)](https://github.com/Junker/random-ua) - Random User-Agent generator for Common Lisp. BSD\_2Clause.

## [Oct 29, 2024](/content/2024/10/29/README.md)

### YAML

*   [Pretty printing tree data structures in Common Lisp](https://gist.github.com/WetHat/9682b8f70f0241c37cd5d732784d1577) (as a Jupyter notebook)

## [Oct 18, 2024](/content/2024/10/18/README.md)

### Advanced

*   [Norvig's Lisp style](https://www.cs.umd.edu/~nau/cmsc421/norvig-lisp-style.pdf)
    *   and [lisp-lang.org's style guide](https://lisp-lang.org/style-guide/)

## [Oct 16, 2024](/content/2024/10/16/README.md)

### HTTP Servers / Hunchentoot plugins

*   [hunchentoot-stuck-connection-monitor (⭐1)](https://github.com/avodonosov/hunchentoot-stuck-connection-monitor/) - Monitors hunchentoot connections and logs the connections stuck in the same state for a long time.
    *   offers an option to shutdown the stuck connections sockets manually or automatically, thus unblocking the connection threads and preventing thread and socket leakage. [BSD\_2Clause](https://directory.fsf.org/wiki/License:BSD_2Clause).

## [Oct 15, 2024](/content/2024/10/15/README.md)

### URI and IP handling / Isomorphic web frameworks

*   [netaddr (⭐7)](https://github.com/ynadji/netaddr) -  A network address manipulation library for Common Lisp. MIT.
    *   for manipulating IP addresses, subnets, ranges, and sets. It is inspired by its namesake library in Python, netaddr.

## [Oct 14, 2024](/content/2024/10/14/README.md)

### Non-deterministic, logic programming

*   [AP5](https://ap5.com/) - allows users to program in a model of first order logic or a relational database. 1989, updated 2024. Public domain.

## [Sep 28, 2024](/content/2024/09/28/README.md)

### CLOS extensions

*   [defclass-std (⭐15)](https://github.com/lisp-maintainers/defclass-std) - a shortcut macro to write DEFCLASS and PRINT-OBJECT forms quickly. [LLGPL](http://opensource.franz.com/preamble.html).

### Others / Third-party APIs

*   [stripe (⭐12)](https://github.com/boogsbunny/stripe) - a client for the Stripe payment system. [MIT](https://opensource.org/licenses/MIT).

## [Sep 26, 2024](/content/2024/09/26/README.md)

### HTTP Servers / Clack plugins

*   [lack-expression-cache (⭐4)](https://github.com/daninus14/lack-compression-cache) -  lack middleware for compressing and caching static resources. MIT.
*   [lack-rerouter (⭐2)](https://github.com/daninus14/lack-rerouter) -  lack middleware to reroute URIs of requests. MIT.

## [Sep 20, 2024](/content/2024/09/20/README.md)

### Developer utilities / Third-party APIs

*   [brake (⭐13)](https://github.com/varjagg/brake) -  An extended breakpoint facility for Common Lisp. [MIT](https://opensource.org/licenses/MIT).

## [Sep 15, 2024](/content/2024/09/15/README.md)

### Running scripts / Third-party APIs

*   [CIEL (⭐422)](https://github.com/ciel-lang/CIEL/) - CIEL Is an Extended Lisp is a collection of dozens of libraries useful for mundane tasks (HTTP, JSON, regexps…). \[unclear licence]
    *   It also comes as a binary that is able to run scripts from sources. Scripts that use the built-in libraries start fast without a compilation step.
    *   *in beta as of 2024*
*   [kiln (⭐82)](https://github.com/ruricolist/kiln) - an infrastructure (managing a hidden multicall binary) to make Lisp scripting efficient and ergonomic. [MIT](https://opensource.org/licenses/MIT).
    *   Kiln makes it practical to write very small scripts. Kiln scripts are fast and cheap to the point where it makes sense to expose even small pieces of Lisp functionality to the shell.

### Other scripting utilities / Third-party APIs

*   [lqn (⭐55)](https://github.com/inconvergent/lqn) -  query language and terminal utility for querying and transforming Lisp, JSON and other text files. written in Common Lisp. [MIT](https://opensource.org/licenses/MIT).

## [Aug 27, 2024](/content/2024/08/27/README.md)

### YAML

*   [cl-permutation (⭐55)](https://github.com/stylewarning/cl-permutation) -  Permutations and permutation groups in Common Lisp. [BSD\_3Clause](https://directory.fsf.org/wiki/License:BSD_3Clause).

### Emacs Lisp

*   [imago (⭐60)](https://github.com/tokenrove/imago) -  image manipulation library for Common Lisp.
    *   supports images in png, pcx, portable bitmap (.pnm), Truevision TGA (.tga) and jpeg formats
    *   allows for: resizing, rotation, emboss effect, inverting colors, adjusting contrast, manipulating color elements, composing pictures, drawing simple primitives…
    *   is integrated with common-lisp-jupyter.

### Date and time / Third-party APIs

*   [calendar-times (⭐12)](https://github.com/copyleft/calendar-times) - a calendar time library implemented on top of the LOCAL-TIME library. It features zoned calendar times and calculations.
    *   see also: [calendar-date (⭐8)](https://github.com/takagi/calendar-date) - a Gregorian calendar date library. [MIT](https://opensource.org/licenses/MIT).

### Security / Third-party APIs

*   [secret-values (⭐13)](https://github.com/rotatef/secret-values) -  A Common Lisp library to reduce the risk of accidentally revealing secret values such as passwords.
    *   [privacy-output-stream (⭐6)](https://github.com/atgreen/privacy-output-stream) - an output stream that masks secret strings with `****`, based on secret-values. MIT.

## [Aug 19, 2024](/content/2024/08/19/README.md)

### Parsing html / Isomorphic web frameworks

*   [cl-html5-parser (⭐56)](https://github.com/rotatef/cl-html5-parser) -  HTML5 parser for Common Lisp. GPL3.0.
    *   a port of the Python library html5lib.
    *   compared to Plump: Plump is a mix of an XML and an HTML parser and breaks on some HTML rules, while cl-html5-parser is a fully compliant HTML parser.

## [Jul 29, 2024](/content/2024/07/29/README.md)

### Emacs / Third-party APIs

*   [Quicksearch (⭐6)](https://github.com/lisp-maintainers/quicksearch) - search for projects on GitHub, Quicklisp, Cliki and Bitbucket. MIT.

## [Jul 12, 2024](/content/2024/07/12/README.md)

### Intermediate

*   A gentle introduction to Compile-Time Computing - [Part 1](https://medium.com/@MartinCracauer/a-gentle-introduction-to-compile-time-computing-part-1-d4d96099cea0), [Part 2](https://medium.com/@MartinCracauer/a-gentle-introduction-to-compile-time-computing-part-2-cb0a46f6cfe8), [Part 3 (Safely dealing with scientific units of variables at compile time)](https://medium.com/@MartinCracauer/a-gentle-introduction-to-compile-time-computing-part-3-scientific-units-8e41d8a727ca)
*   [Static type checking in the programmable programming language](https://medium.com/@MartinCracauer/static-type-checking-in-the-programmable-programming-language-lisp-79bb79eb068a)

## [Jul 07, 2024](/content/2024/07/07/README.md)

### YAML

*   [cl-hash-util (⭐32)](https://github.com/orthecreedence/cl-hash-util) - Hash-table creation, access, and manipulation utilities. [MIT](https://opensource.org/licenses/MIT).

### Clojure

*   [clj-arrows (⭐19)](https://github.com/dtenny/clj-arrows) -  Clojure-compatible threading/transformation/arrow macros for Common Lisp.
*   [with-redefs (⭐3)](https://github.com/dtenny/with-redefs) - enables rebinding of global functions, inspired by Clojure's with-redefs.

### Emacs Lisp

*   [pngload-fast (⭐2)](https://github.com/lisp-mirror/pngload) - A PNG (Portable Network Graphics) image format decoder in portable Common Lisp with an emphasis on speed. [MIT](https://opensource.org/licenses/MIT).

### Intermediate

*   [Loving Common Lisp, or the Savvy Programmer's Secret Weapon](https://leanpub.com/lovinglisp) - Quick introduction to Common Lisp with many examples. A particular focus is on how to use Large Language Models (LLMs).

### Others / Web project skeletons and generators

*   [cl-cookie (⭐20)](https://github.com/fukamachi/cl-cookie) HTTP Cookie (jar) manager: parse and write (set-)cookie headers, compare cookies, optional cookie attribute sanity check. [MIT](https://opensource.org/licenses/MIT)

### Job processing / Third-party APIs

*   [rexxparse (⭐13)](https://github.com/dtenny/rexxparse) -  A string parsing tool inspired by the REXX PARSE construct. MIT.

### Online editors / Third-party APIs

*   [cl-hamcrest (⭐19)](https://github.com/40ants/cl-hamcrest) -  a set of [Hamcrest](https://hamcrest.org/) matchers that can be combined to create flexible expressions of intent. Helps make your unittests more readable by using  assertions such as `has-plist-entries`, `has-slots`, `has-length`, `contains`, `contains-in-any-order`, `has-all`… [BSD\_3Clause](https://directory.fsf.org/wiki/License:BSD_3Clause).

## [Apr 25, 2024](/content/2024/04/25/README.md)

### Advanced

*   [SBCL internals](https://simonsafar.com/2020/sbcl/)
*   [sbcl-wiki (⭐57)](https://github.com/guicho271828/sbcl-wiki/wiki) - an open wiki to document SBCL's internals.

## [Apr 22, 2024](/content/2024/04/22/README.md)

### C, C++

*   [bitcoin-core-rpc](https://codeberg.org/kilianmh/bitcoin-core-rpc/) - a (hopefully) complete Bitcoin Core RPC client. [AGPL-3.0+](https://directory.fsf.org/wiki/License:AGPL-3.0)

## [Apr 15, 2024](/content/2024/04/15/README.md)

### Deployment / Isomorphic web frameworks

*   [make-common-lisp-program (⭐5)](https://github.com/melusina-org/make-common-lisp-program/) -  GitHub action to build an executable Common Lisp program on Ubuntu, MacOS and Windows. MIT.

## [Apr 06, 2024](/content/2024/04/06/README.md)

### YAML

*   [nonempty (⭐3)](https://github.com/fosskers/cl-nonempty) -  Non-empty collections for Common Lisp.  [LGPL3](https://www.gnu.org/licenses/lgpl-3.0.en.html).

### Emacs Lisp

*   [nodgui](https://codeberg.org/cage/nodgui) - Bindings for the Tk toolkit, based on Ltk, with syntax sugar and additional widgets. [LLGPL](http://opensource.franz.com/preamble.html).
    *   🎨 supports [tk custom themes](https://wiki.tcl-lang.org/page/List+of+ttk+Themes), such as [ttkthemes](https://ttkthemes.readthedocs.io/en/latest/themes.html) and [Forest-ttk-theme (⭐467)](https://github.com/rdbende/Forest-ttk-theme).
    *   supports an SDL frame as an alternative to the Tk canvas when fast rendering is needed. For 2D (pixel-based) and 3D rendering (using openGL).

### Typing

*   [algebraic-data-types (⭐146)](https://github.com/stylewarning/cl-algebraic-data-type) - defining algebraic data types in a similar spirit to Haskell or Standard ML, as well as for operating on them. [BSD\_3Clause](https://directory.fsf.org/wiki/License:BSD_3Clause).

### Showcase

*   [trivial-system-loader (⭐12)](https://github.com/atgreen/trivial-system-loader) -  A system installation/loading abstraction for Common Lisp.
    *   play nice with people using another library manager than Quicklisp: instead of hard-coding `(ql:quickload :mysystem)`, use `(tsl:load-system :mysystem)`. tsl:load-system will first try to use ocicl if available, then quicklisp, then plain asdf:load-system.

### Interfaces to other package managers

*   [cl-nix-lite (⭐59)](https://github.com/hraban/cl-nix-lite) -  Common Lisp module for Nix, without Quicklisp. [AGPL-3.0](https://directory.fsf.org/wiki/License:ArtisticLicense2.0)

### Querying HTML/DOM, web scraping / Isomorphic web frameworks

*   [scrapycl](https://40ants.com/scrapycl/) - web scraping framework for writing crawlers in Common Lisp. Unlicense.
    *   relying on lquery.

### Deployment / Isomorphic web frameworks

*   [40ants/ci (⭐20)](https://github.com/40ants/ci/) -  Highly opionated Github Actions workflow builder for Common Lisp projects.
    *   with: a linter, lisp critic, tests runner, test matrix, doc building, caching…

### Others / Third-party APIs

*   [shop3 (⭐172)](https://github.com/shop-planner/shop3) - a Hierarchical Task Network (HTN) AI planner. Mozilla Public License.

### Plotting / Third-party APIs

*   [cl-text-plot (⭐14)](https://github.com/moneylobster/cl-text-plot/) -  Plot with text in Common Lisp. No licence specified.

### Emacs / Third-party APIs

*   [plain-common-lisp (⭐31)](https://github.com/pascalcombier/plain-common-lisp/) -  A trivial way to get a native Common Lisp environment on Windows.
    *   ships SBCL, Quicklisp, Emacs and Slime.
    *   with example programs for a console program, accessing the Win32 API, displaying a GUI with IUP, running an OpenGL window.

### Online editors / Third-party APIs

*   [uclp (⭐24)](https://github.com/ravi-delia/uclp) -  An experimental implementation of parsing expression grammars (PEGs, a la Janet) in Common Lisp. MIT.
*   [alexa (⭐64)](https://github.com/quil-lang/alexa) -  A Lexical Analyzer Generator. [BSD\_3Clause](https://directory.fsf.org/wiki/License:BSD_3Clause).
    *   ALEXA is a tool similar to lex or flex for generating lexical analyzers. Unlike tools like lex, however, ALEXA defines a domain-specific language within your Lisp program, so you don't need to invoke a separate tool.
*   [CheckL (⭐47)](https://github.com/rpav/CheckL/) - Why write programs in Common Lisp but tests like Java? Meet CheckL!
    *   a testing library that checks the current test value against the previous one and offers restarts.

## [Feb 14, 2024](/content/2024/02/14/README.md)

### Literate programming / Third-party APIs

*   [papyrus (⭐62)](https://github.com/tani/papyrus) - Papyrus makes your markdown executable with the reader macro of Common Lisp.[MIT](https://opensource.org/licenses/MIT)

## [Feb 08, 2024](/content/2024/02/08/README.md)

### Web views

*   [Electron-lisp-boilerplate (⭐12)](https://github.com/mikelevins/electron-lisp-boilerplate) - a rudimentary boilerplate for building Electron apps that start a Lisp process.

### Files and directories / Third-party APIs

*   [filepaths (⭐35)](https://github.com/fosskers/filepaths) -  Modern and consistent filepath manipulation for Common Lisp. [LGPL3](https://www.gnu.org/licenses/lgpl-3.0.en.html).
    *   no dependencies, doesn't access the filesystem.
*   [ppath](https://codeberg.org/fourier/ppath) - Common Lisp's implementation of the Python's os.path module. [BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).

## [Jan 22, 2024](/content/2024/01/22/README.md)

### C, C++

*   [stacks-api (⭐1)](https://github.com/kilianmh/stacks-api) - a Stacks API client. [AGPL-3.0](https://directory.fsf.org/wiki/License:Apache2.0)

### Web frameworks / Isomorphic web frameworks

*   [Weblocks (Reblocks) (⭐103)](https://github.com/40ants/reblocks) - A widgets-based framework with a built-in ajax update mechanism that "solves the JavaScript problem". [LLGPL](http://opensource.franz.com/preamble.html).
    *   example code bases: [Ultralisp (⭐261)](https://github.com/ultralisp/ultralisp/), [krasnodar (⭐10)](https://github.com/lct23/krasnodar), a dashboard made for a hackaton (2024) ([demo video](https://diode.zone/videos/watch/9e379a86-c530-4e9d-b8be-7437b1f7200b)).

## [Jan 12, 2024](/content/2024/01/12/README.md)

### REPLs / Third-party APIs

*   [cl-repl (⭐38)](https://github.com/lisp-maintainers/cl-repl) - an ipython-like REPL. With completion, shell commands, magic commands, debugger, etc. [GPL3](http://www.gnu.org/copyleft/gpl.html).
    *   binary releases: simply download a binary (Ubuntu, OSX, Windows) and run it.
    *   [colorthemes (⭐12)](https://github.com/koji-kojiro/lem-pygments-colorthemes).
    *   compared to icl: has an interactive debugger, has a `!` shell shortcut, has an `%edit` command, has classic readline-based autocompletion (icl has a drop-down), not based on Slynk, can't connect to a running Lisp image.

## [Jan 04, 2024](/content/2024/01/04/README.md)

### Emacs / Third-party APIs

*   [sly-overlay](https://git.sr.ht/~fosskers/sly-overlay) - an extension for Sly that enables the overlay of Common Lisp evaluation results directly into the buffer in the spirit of CIDER (Clojure), Eros (Emacs Lisp) and the Lem editor.

## [Dec 27, 2023](/content/2023/12/27/README.md)

### Graph databases

*   [AllegroGraph](https://allegrograph.com/) - a high-performance, multi-model (document and graph), entity-event knowledge graph technology.
    *   Proprietary, with a free version of a limit of 5 million RDF triples.
    *   with a [hosted version](https://allegrograph.cloud/)
    *   AllegroGraph 8.0 - "incorporates Large Language Model (LLM) components directly into SPARQL along with vector generation and vector storage for a comprehensive AI Knowledge Graph solution."

### Typing

*   experimental: [PELTADOT](https://gitlab.com/digikar/peltadot/) - PELTADOT Extends Lisp’s Types And Dispatches Over Them.

### Theorem provers

*   NASA's [PVS](https://pvs.csl.sri.com/), the Prototype Verification System, and [NASAlib (⭐318)](https://github.com/nasa/pvslib), a collection of formal development libraries.
    *   its 63 top-level libraries span the fields of: real analysis, limits, continuity, derivatives, integrals; complex integration; directed graphs; exact real arithmetic including trig functions; interval arithmetic and numerical approximations; linear algebra; 2-D, 3-D, 4-D, and n-dimensional vectors… and more.

### Others / OpenAPI, OData, OpenRPC

*   [jsonrpc (⭐77)](https://github.com/cxxxr/jsonrpc) -  JSON-RPC 2.0 server/client for Common Lisp. [BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).

## [Nov 30, 2023](/content/2023/11/30/README.md)

### C, C++

*   [vacietis (⭐320)](https://github.com/vsedach/Vacietis) -  C to Common Lisp compiler. [LGPL3](https://www.gnu.org/licenses/lgpl-3.0.en.html).

## [Nov 16, 2023](/content/2023/11/16/README.md)

### Online editors / Third-party APIs

*   [lisp-binary (⭐103)](https://github.com/j3pic/lisp-binary) - A library to easily read and write complex binary formats. [GPL3](http://www.gnu.org/copyleft/gpl.html).

## [Nov 06, 2023](/content/2023/11/06/README.md)

### Graph databases

*   [neo4cl](https://codeberg.org/Equill/neo4cl) - a library for interacting with Neo4J. Sends Cypher queries to a Neo4J server, and decodes the responses into something useful for processing in CL. [Apache2](https://directory.fsf.org/wiki/License:Apache2.0).
    *   and maybe: [cl-neo4j (⭐28)](https://github.com/kraison/cl-neo4j) - a thin neo4j RESTFUL client interface.

## [Oct 29, 2023](/content/2023/10/29/README.md)

### Deployment / Isomorphic web frameworks

*   [Cloud Init file for SBCL](https://git.sr.ht/%7Emarcuskammer/cloudinit/tree/main/item/sbcl-nginx.yml) - an init file for providers supporting the cloudinit format (DigitalOcean etc).

## [Oct 17, 2023](/content/2023/10/17/README.md)

### Utils / Third-party APIs

*   ⭐ [lparallel (⭐47)](https://github.com/sharplispers/lparallel) - A library for parallel programming. [3-clause BSD](https://directory.fsf.org/wiki/License:BSD_3Clause). Originally on [lmj/lparallel (⭐258)](https://github.com/lmj/lparallel).
    *   with [good documentation](https://sharplispers.github.io/lparallel/)

## [Sep 18, 2023](/content/2023/09/18/README.md)

### Interfaces to other package managers

*   [asdf-sbcl (⭐25)](https://github.com/smashedtoatoms/asdf-sbcl), a plugin for the universal package manager.
*   📹 [this Youtube video](https://www.youtube.com/watch?v=lGS4sr6AzKw) (by 40ants, 2023) on how to use alien-works-delivery and linux-packaging.

## [Sep 12, 2023](/content/2023/09/12/README.md)

### Emacs Lisp

*   [glfw (⭐37)](https://github.com/shirakumo/glfw) - An up-to-date Common Lisp bindings library to the most recent GLFW OpenGL context management library.

## [Sep 05, 2023](/content/2023/09/05/README.md)

### JSON

*   [NJSON (⭐24)](https://github.com/atlas-engineer/njson) - Parser-agnostic JSON indexing (with JSON Pointer support), destructuring, and validation framework. [BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).

### CLOS extensions

*   [nclasses (⭐8)](https://github.com/atlas-engineer/nclasses) - Syntactic sugar for class and generic function declarations. Features type inference, automatic accessors, inline initform syntax, automatic exports, and other conveniences. [BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).

### Files and directories / Third-party APIs

*   [nfiles (⭐22)](https://github.com/atlas-engineer/nfiles) - File persistence, watching, data synchronization, (per user profile) path resolution, and structured data retrieval. Has pre-defined classes for configuration files, remote fetched files, data files, Lisp-readable files and many others. [BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).

## [Aug 30, 2023](/content/2023/08/30/README.md)

### C, C++

*   [endatabas (⭐281)](https://github.com/endatabas/endb) - Schemaless SQL document database with full history. [AGPL-3.0](https://directory.fsf.org/wiki/License:Apache2.0).
    *   built in Common Lisp and Rust, in development.

## [Jul 06, 2023](/content/2023/07/06/README.md)

### Reference

*   NEW! [CL CommunitySpec](https://cl-community-spec.github.io/pages/index.html) - a rendition of the Common Lisp ANSI Specification draft.
    *   with an interactive search, syntax highlighting! And open-source.
*   NEW! [novaspec](https://novaspec.org/) - a modern rendition of the CL ANSI draft.
    *   not open-source?

## [Jul 05, 2023](/content/2023/07/05/README.md)

### JSON

*   [cl-jwk (⭐17)](https://github.com/dnaeon/cl-jwk) -  Common Lisp system for decoding public JSON Web Keys (JWK). BSD License.

## [Jun 16, 2023](/content/2023/06/16/README.md)

### C, C++

*   [cl-frugal-uuid (⭐35)](https://github.com/ak-coram/cl-frugal-uuid/) -  Common Lisp UUID library with zero dependencies. [MIT](https://opensource.org/licenses/MIT).

### Other DB wrappers

*   [cl-duckdb (⭐58)](https://github.com/ak-coram/cl-duckdb) -  Common Lisp CFFI wrapper around the DuckDB C API. [MIT](https://opensource.org/licenses/MIT).

### YAML

*   [archlinux-cl (⭐7)](https://github.com/yitzchak/archlinux-cl) - Docker Arch Linux image with Common Lisp implementations (7 to this day). MIT.

### Emacs Lisp

*   [CEDAR](https://gitlab.com/sasanidas/cedar) - an advance interactive development environment aiming to be Emacs compatible with all the features that come with it. Stalled.

### Reactive programming

*   [lwcells (⭐20)](https://github.com/kchanqvq/lwcells) - Light Weight Cells.
    *   LWCELLS is a dataflow extension to Common Lisp. It maintains a consistent state of cells according to functions specifying their relation. LWCELLS is designed to be simple, clean, compositional and flexible.

### Shells, shells interfaces / Third-party APIs

*   [unix-in-lisp (⭐167)](https://github.com/PuellaeMagicae/unix-in-lisp) -  Mount Unix system into Common Lisp image.
    *   Unix concepts are directly/shallowly embedded into Lisp (Unix commands become Lisp macros, Unix file become Lisp variables, Unix streams become lazy Lisp sequences, etc).

## [May 27, 2023](/content/2023/05/27/README.md)

### Deployment / Isomorphic web frameworks

*   [common-lisp-heroku-example (⭐5)](https://github.com/fstamour/common-lisp-heroku-example) -  Example of Common Lisp server on Heroku using Docker.

## [May 26, 2023](/content/2023/05/26/README.md)

### C, C++

*   [gpgme](https://www.gnupg.org/download/index.en.html#gpgme) (GnuPG Made Easy) is the standard library to access GnuPG functions from programming languages. It provides an official Common Lisp system.
    *   [gpgme lisp sources](https://git.gnupg.org/cgi-bin/gitweb.cgi?p=gpgme.git;a=tree;f=lang/cl;h=05151bdf839e513f534a1b423d59332a2e46fd5d;hb=HEAD) (not in Quicklisp). GPL2.

### Showcase

*   [ocicl (⭐324)](https://github.com/ocicl/ocicl) - A modern dependency management tool with novel features. [MIT](https://opensource.org/licenses/MIT).
    *   project-local dependencies, code linting, project scaffolding, LLM-generated summaries of changes between package versions
    *   securely distributed packages over TLS, all software packaged as OCI-compliant artifacts, and more.

### HTTP clients

*   [http2 (⭐51)](https://github.com/zellerin/http2/) -  HTTP/2 implementation in Common Lisp. [MIT](https://opensource.org/licenses/MIT).

### Lem / Third-party APIs

*   [Lem (⭐3.1k)](https://github.com/lem-project/lem) - a general-purpose development environment extensible in Common Lisp.[MIT](https://opensource.org/licenses/MIT).
    *   ncurses and webview frontends.
    *   built-in LSP client.
    *   ready to use, Emacs-like, Slime-based editor tailored for Common Lisp out of the box.
    *   website and documentation: <https://lem-project.github.io/>

## [Apr 19, 2023](/content/2023/04/19/README.md)

### Theorem provers

*   [ACL2](https://www.cs.utexas.edu/users/moore/acl2/) - a logic and programming language in which you can model computer systems, together with a tool to help you prove properties of those models.
    *   used in the industry since the 1990s.
    *   it supports a subset of the ANSI standard Common Lisp programming language.
    *   "Companies that have used ACL2 regularly include AMD, Centaur Technology, IBM, Intel, Kestrel Institute, Motorola/Freescale, Oracle and Rockwell Collins." ([source](https://royalsocietypublishing.org/doi/10.1098/rsta.2015.0399))
    *   [Proofpad (⭐12)](https://github.com/calebegg/proof-pad/), an online IDE for ACL2.
    *   [ACL2-kernel (⭐8)](https://github.com/tani/acl2-kernel), a Jupyter Kernel for ACL2.
    *   [Proceedings of the 19th International Workshop on the ACL2 theorem prover and its applications, 2025 (PDF)](https://cgi.cse.unsw.edu.au/~eptcs/Published/ACL2in2025/Proceedings.pdf)

### Others / Third-party APIs

*   [cl-telegram-bot](https://40ants.com/cl-telegram-bot/) - Telegram bot API. [MIT](https://opensource.org/licenses/MIT).
    *   includes example bots such as a calculator, payment with invoices, an actor-based bot…
    *   automatic API spec parser
    *   [cl-telegram-bot-auto-api (⭐9)](https://github.com/aartaka/cl-telegram-bot-auto-api) - Alternative Telegram Bot API bindings, auto-generated from Telegram website. [3-clause BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).

## [Apr 12, 2023](/content/2023/04/12/README.md)

### Others / OpenAPI, OData, OpenRPC

*   NEW! [openapi-generator](https://codeberg.org/kilianmh/openapi-generator) - OpenAPI client code generator. [AGPL-3.0](https://directory.fsf.org/wiki/License:ArtisticLicense2.0).
    *   Generation of OpenAPI ASDF/Quicklisp-loadable projects within one command,
    *   Support for path, (arbitrary) query, (arbitrary) header, (json) content parameters,
    *   Conversion of an OpenAPI spec into CLOS object -> explore API within inspector,
    *   Conversion of OpenAPI-2.0 or YAML files to OpenAPI-3.0 JSON with swagger converter (network connection required),
    *   etc.

### Date and time / Third-party APIs

*   [stopclock (⭐12)](https://github.com/Gleefre/stopclock) - a library for measuring time using (stop)clocks. It allows you to create a clock, pause it, resume it and change its speed. [Apache2.0](https://directory.fsf.org/wiki/License:Apache2.0).

## [Mar 09, 2023](/content/2023/03/09/README.md)

### Utils / Third-party APIs

*   [Blackbird](https://orthecreedence.github.io/blackbird/) - a Promise implementation for Common Lisp [MIT](https://opensource.org/licenses/MIT).
    *   see also [promise](https://codeberg.org/Shinmera/promise) - a basic promise datastructure, with timeouts. ZLIB.

## [Feb 27, 2023](/content/2023/02/27/README.md)

### Showcase

*   [CLPM](https://www.clpm.dev) - A package manager for Common Lisp that strives to cleanly separate the package manager process itself from the client image that uses it. [BSD\_2Clause](https://directory.fsf.org/wiki/License:BSD_2Clause).
    *   CLPM comes as a pre-built binary, supports HTTPS by default, supports installing multiple package versions, supports versioned systems, and more.
*   [Quickutil (⭐88)](https://github.com/stylewarning/quickutil) - A utility manager, similar to Quicklisp, but for small utilities rather than whole libraries. [3-clause BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).
*   [redist (⭐16)](https://github.com/shirakumo/redist) - facilities to produce Quicklisp distributions.

## [Feb 21, 2023](/content/2023/02/21/README.md)

### CSV

*   [csv-validator (⭐5)](https://github.com/KoenvdBerg/csv-validator) - Validates tabular CSV data using predefined validations, inspired from its Python homologue "Great Expectations". [BSD\_3Clause](https://directory.fsf.org/wiki/License:BSD_3Clause).

### JSON

*   👍 [jzon (⭐202)](https://github.com/Zulu-Inuoe/jzon/) - a correct, safe and fast JSON parser. [MIT](https://opensource.org/licenses/MIT).
    *   jzon is the only CL JSON library which correctly declines all invalid inputs per the official JSON test suite and accepts all valid inputs per that suite.
    *   it doesn't crash on invalid input (jsown), doesn't choke on large datasets nor has issues with floats (Jonathan), and more.
    *   "I believe jzon to be the superior choice and hope for it to become the new, true de-facto library in the world of JSON-in-CL once and for all."

### Showcase

*   [asdf-dependency-graph (⭐9)](https://github.com/digikar99/asdf-dependency-graph/) - A minimal wrapper around `dot` to generate an image of the dependencies graph.

### Others / Third-party APIs

*   [aws-sdk-lisp (⭐98)](https://github.com/pokepay/aws-sdk-lisp/) - Provides interfaces for each AWS services as individual systems. [BSD\_2Clause](https://directory.fsf.org/wiki/License:BSD_2Clause).
    *   *intended to be replaced by Pirá*
    *   incluse dozens of services: dsn, appstream, athena, cloudfront, codedeploy, cognito-\*, directconnect, dynamodb, dms, elasticache, email, events, kinesis, machinelearning, monitoring, s3, sms, storagegateway, workspaces…

## [Feb 19, 2023](/content/2023/02/19/README.md)

### Data validation / Third-party APIs

*   [cl-semver (⭐15)](https://github.com/cldm/cl-semver) - Implementation of the [Semantic Versioning](https://semver.org) Specification. [MIT](https://opensource.org/licenses/MIT)

## [Feb 06, 2023](/content/2023/02/06/README.md)

### Emacs Lisp

*   [CLOCC's elisp.lisp](https://sourceforge.net/p/clocc/hg/ci/default/tree/src/cllib/elisp.lisp) - Emacs Lisp in Common Lisp.
    *   implementation of the Emacs Lisp language as a Common Lisp package. \[1999]
    *   does not attempt to reimplement the library of functions provided in Emacs to manipulate buffers and other related objects, so it focuses on the "pure" Emacs Lisp language; but it was able to run the non-UI parts of the Emacs Calendar. (S. Monnier, M. Sperber)

### System administration / Third-party APIs

*   [cl-unix-cybernetics (⭐185)](https://github.com/cl-unix-cybernetics/cl-unix-cybernetics) (previously Adams) - UNIX system administration in Common Lisp. [ISC](https://en.wikipedia.org/wiki/ISC_license).
    *   You describe your systems (hosts) using resources having properties. The properties are then probed and synchronized using only /bin/sh on the remote host, and /usr/bin/ssh on the control host.

## [Jan 23, 2023](/content/2023/01/23/README.md)

### Documentation builders / Third-party APIs

*   [sphinxcontrib-cldomain](https://sphinxcontrib-cldomain.russellsim.org/) -
    Extending Sphinx to cover Common Lisp. To build documentation with
    the same ease as sphinx would a Python project. [GPL3](http://www.gnu.org/copyleft/gpl.html)
    *   crossreferences, links to the CLHS, symbol index, search, and all Sphinx features.

### Git / Third-party APIs

*   [cl-git](https://cl-git.russellsim.org/) - a CFFI interface to the libgit2 library. [LGPL3](https://www.gnu.org/licenses/lgpl-3.0.en.html).

## [Jan 18, 2023](/content/2023/01/18/README.md)

### JetBrains / Third-party APIs

*   [SLT (⭐219)](https://github.com/Enerccio/SLT) -  an IDE Plugin for Intellij/Jetbrains IDE lineup implementing support for Common Lisp via SBCL and Slime/Swank.
    *   released in Jan, 2023. Experimental.
    *   see [this fork (⭐6)](https://github.com/ivanbulanov/SLT/releases) that is updated to work on Intellij 2025.3.2.

## [Jan 17, 2023](/content/2023/01/17/README.md)

### Tree-sitter grammars

*   [hu.dwim.walker (⭐10)](https://github.com/hu-dwim/hu.dwim.walker) - a code walker and unwalker (aka AST parser and unparser). [BSD](https://directory.fsf.org/wiki/License:BSD_3Clause). See also [this blog post](http://40ants.com/lisp-project-of-the-day/2020/04/0044-hu.dwim.walker.html).

## [Dec 31, 2022](/content/2022/12/31/README.md)

### Actors pattern / Third-party APIs

*   [lisp-actors (⭐114)](https://github.com/dbmcclain/Lisp-Actors), an "ongoing investigation into the use of the Actor model in Common Lisp, which has had the benefit of real-world application".
    *   it was part of the [Emotiq blockchain (⭐94)](https://github.com/emotiq/emotiq/blob/dev/src/test/blockchain-test.lisp) (a discontinued project)
    *   does remoting, includes a threading abstraction layer library similar to Bordeaux-Threads.
    *   ! it lacks unit tests.

### Online editors / Third-party APIs

*   [Riju](https://riju.codes/commonlisp), a "fast online playground for every programming language", supports Common Lisp (SBCL).

## [Dec 28, 2022](/content/2022/12/28/README.md)

### Interfaces to other package managers

*   [alien-works-delivery (⭐33)](https://github.com/borodust/alien-works-delivery) - WIP system for delivering Common Lisp applications as executable bundles. For now it only supports AppImage format for Linux and MSIX for Windows, but .APK for Android and later MacOSX and iOS bundle formats are planned too.

## [Dec 13, 2022](/content/2022/12/13/README.md)

### JSON

*   [shasht (⭐62)](https://github.com/yitzchak/shasht) -  Common Lisp JSON reading and writing for the Kzinti. [MIT](https://directory.fsf.org/wiki/License:Expat).
    *   "Shasht is one of the two new libraries that I particularly like and is already in quicklisp. It is fast, it handles null correctly, it encodes CLOS objects, structures and hash-tables. It can also do incremental encoding." Sabra Crolleton.

### YAML

*   [bit-smasher (⭐56)](https://github.com/thephoeron/bit-smasher) -  Common Lisp library for handling bit vectors, bit vector arithmetic, and type conversions. [MIT](https://opensource.org/licenses/MIT).

## [Nov 25, 2022](/content/2022/11/25/README.md)

### Others / Third-party APIs

*   [Ciao (⭐29)](https://github.com/kjinho/ciao) - an easy-to-use Common Lisp OAuth 2.0 client library. It is a port of the Racket OAuth 2.0 Client to Common Lisp. [LGPL3](https://www.gnu.org/licenses/lgpl-3.0.en.html).

## [Nov 23, 2022](/content/2022/11/23/README.md)

### Emacs Lisp

*   [Xelf](https://gitlab.com/dto/xelf/) - Extensible game library. Not available on Quicklisp. [GNU LGPL2.1](http://www.gnu.org/licenses/old-licenses/lgpl-2.1.html).

### Iteration

*   [series](https://series.sourceforge.net/) - Functional style without any runtime penalty at all. [MIT](https://opensource.org/licenses/MIT).
*   [gtwiwtg](https://cicadas.surf/cgit/colin/gtwiwtg.git/about/) - A lazy sequences library. Similar to 'series' but not as complete. However it has a 'modern' API with stuff like `take`, `filter`, `for`, `fold`, etc. that is easy to use.

### Javascript / Isomorphic web frameworks

*   [Valtan (⭐278)](https://github.com/cxxxr/valtan) -  Common Lisp to JavaScript compiler.
*   [JACL](https://tailrecursion.com/JACL/) - an experimental Lisp system for the Web browser platform to explore new techniques for developing large Single Page Applications with Lisp.

### Others / Email

*   [sendgrid (⭐14)](https://github.com/vindarel/cl-sendgrid) - send emails with Sendgrid's API. [MIT](https://opensource.org/licenses/MIT).

### Actors pattern / Third-party APIs

*   👍 [Sento (⭐260)](https://github.com/mdbergmann/cl-gserver) - Sento is a 'message passing' library/framework with actors similar to Erlang or Akka. It supports creating systems that should work reactive, require parallel computing and event based message handling. [Apache2](https://directory.fsf.org/wiki/License:Apache2.0).
    *   has remoting support since 2026-03.

### Caching (memoization) / Third-party APIs

*   [function-cache (⭐50)](https://github.com/AccelerationNet/function-cache) -  A Common Lisp function caching / memoization library. [BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).

## [Nov 17, 2022](/content/2022/11/17/README.md)

### Clojure

*   [Cloture (⭐404)](https://github.com/ruricolist/cloture) - Clojure in Common Lisp.
*   [clj-con (⭐46)](https://github.com/dtenny/clj-con) - Clojure-style concurrency operations in Common Lisp. [MIT](https://opensource.org/licenses/MIT).
*   [clj-re (⭐13)](https://github.com/dtenny/clj-re/) - Clojure-style regular expression functions.
*   [cl-oju (⭐21)](https://github.com/eigenhombre/cl-oju/) - a few idioms, mostly relating to sequences, that I miss when writing Common Lisp. [MIT](https://opensource.org/licenses/MIT).

### Typing

*   [typo (⭐46)](https://github.com/marcoheisig/Typo/) -  A portable type inference library for Common Lisp. [MIT](https://opensource.org/licenses/MIT).

### Others / OpenAPI, OData, OpenRPC

*   [OpenRPC (⭐34)](https://github.com/40ants/openrpc) - OpenRPC implementation for Common Lisp. [BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).
    *   Automatic OpenRPC spec generation
    *   Automatic JSON-RPC client building by OpenRPC spec. This includes creation of Common Lisp classes and methods for making RPC requests and returning native CL objects.
    *   all JSON marshalling is done under the hood.

### Macro helpers / Third-party APIs

*   [easy-macros (⭐26)](https://github.com/tdrhq/easy-macros/) -  an easy way to write 90% of your macros. [Apache2.0](https://directory.fsf.org/wiki/License:Apache2.0).

## [Nov 02, 2022](/content/2022/11/02/README.md)

### Key-value databases

*   [cl-ndbapi (⭐17)](https://github.com/datagraph/cl-ndbapi) - bindings to the C++ NDB API of [RonDB](https://www.rondb.com/), "the world's fastest key value store", by [Dydra](https://dydra.com/home). GPLv2.

## [Oct 24, 2022](/content/2022/10/24/README.md)

### Others / Third-party APIs

*   [lisp-pay (⭐26)](https://github.com/K1D77A/lisp-pay) - Wrappers around various payment processors: Paypal, Stripe, Coinpayments and BTCPayServer. [MIT](https://opensource.org/licenses/MIT).
*   [lunamech-matrix-api (⭐11)](https://github.com/K1D77A/lunamech-matrix-api) - A complete wrapper over the Client -> Server Matrix API. [MIT](https://opensource.org/licenses/MIT).

## [Oct 22, 2022](/content/2022/10/22/README.md)

### Notebooks / Third-party APIs

*   [common-lisp-jupyter (⭐242)](https://github.com/yitzchak/common-lisp-jupyter) - A Common Lisp kernel for Jupyter along with a library for building Jupyter kernels, based on Maxima-Jupyter by Robert Dodier which was based on cl-jupyter by Frederic Peschanski. [MIT](https://opensource.org/licenses/MIT).
    *   [Cytoscape widget (⭐3)](https://github.com/yitzchak/cytoscape-clj) -  Cytoscape.js widget for common-lisp-jupyter.
    *   [Kekule widget (⭐2)](https://github.com/yitzchak/kekule-clj) -  Kekule.js widget for common-lisp-jupyter.
    *   [ngl widget (⭐3)](https://github.com/yitzchak/ngl-clj) -  A ngl widget (protein viewer) for common-lisp-jupyter.
    *   [sheet widget (⭐2)](https://github.com/yitzchak/sheet-clj) -  Data grid widget for common-lisp-jupyter.
*   [cl-jupyter (⭐202)](https://github.com/fredokun/cl-jupyter) - A Common Lisp kernel for Jupyter notebooks [custom licence (⭐202)](https://github.com/fredokun/cl-jupyter/blob/master/LICENSE).

## [Oct 06, 2022](/content/2022/10/06/README.md)

### Other implementations

*   [GNU CLISP](http://www.clisp.org/) - A GNU implementation; contains a compiler and an interpreter. [Standard conformance](http://www.gnu.org/software/clisp/impnotes.html). [GNU GPL3](http://www.gnu.org/copyleft/gpl.html). They develop [on Gitlab](https://gitlab.com/gnu-clisp/clisp).
    *   compiles to bytecode, its default REPL is more user friendly than SBCL's (with symbol completion and readline integration).
    *   however, it is not actively developed, it doesn't comply entirely to the ANSI standard, it is less performant than SBCL and it is lacking compatibility features.

## [Sep 24, 2022](/content/2022/09/24/README.md)

### Others / OpenAPI, OData, OpenRPC

*   [apispec (⭐36)](https://github.com/cxxxr/apispec) -  A Common Lisp library for handling Web API requests and responses. [BSD\_3Clause](https://directory.fsf.org/wiki/License:BSD_3Clause).
    *   takes an OpenAPI3 yaml specification and allows to validate and parse HTTP request headers, parameters and bodies.

## [Sep 19, 2022](/content/2022/09/19/README.md)

### Emacs Lisp

*   🆕 [cl-gtk4 (⭐266)](https://github.com/bohonghuang/cl-gtk4) -  GTK4/Libadwaita/WebKit binding for Common Lisp. [LGPL3](https://www.gnu.org/licenses/lgpl-3.0.en.html).

## [Aug 22, 2022](/content/2022/08/22/README.md)

### Coding platforms

*   [Codewars](https://docs.codewars.com/languages/commonlisp/) - a code training platform, with Common Lisp support (SBCL).

### HTML generators and templates / Isomorphic web frameworks

*   ⭐ [Djula (⭐170)](https://github.com/mmontone/djula) - A port of Django's template engine to Common Lisp. [Expat](https://directory.fsf.org/wiki/License:Expat).
    *   [cl-djula-tailwind (⭐8)](https://github.com/rajasegar/cl-djula-tailwind) - use TailwindCSS classe in your Djula templates without any JavaScript or Node.js tooling.
    *   [djula-template-designer (⭐5)](https://github.com/mmontone/djula-template-designer) - a template designer tool.

### Online editors / Third-party APIs

*   [Resolve (⭐37)](https://github.com/GrammaTech/resolve) - A software for AST-based diff calculation, display, and automated resolution. Written in C++ and CL, you'll find Lisp utilities.

## [Aug 02, 2022](/content/2022/08/02/README.md)

### Others / Third-party APIs

*   ⭐ [maxima](http://maxima.sourceforge.net/) - Computer Algebra System. [GNU GPL3](http://www.gnu.org/copyleft/gpl.html).
    *   [wxMaxima](https://wxmaxima-developers.github.io/wxmaxima/): a graphical frontend.
    *   [Maxima on Jupyter (⭐208)](https://github.com/robert-dodier/maxima-jupyter)
    *   \[new, POC] [Maxima in the browser on WASM](https://maxima-on-wasm.pages.dev/), [sources](https://gitlab.com/spaghettisalat/maxima/-/tree/emscripten-port-deployed)
    *   it can be used via [SageMath](https://www.sagemath.org/) and [KDE Cantor](https://apps.kde.org/cantor/).
    *   it can be used within Emacs:
        *   [maxima-mode](https://gitlab.com/sasanidas/maxima) ([screenshot](https://community.linuxmint.com/img/screenshots/maxima-emacs.png))
        *   [maxima-interface (⭐19)](https://github.com/jmbr/maxima-interface) to ease the interface between Maxima and Common Lisp.
        *   [symbol-cruncher](https://git.sr.ht/~jmbr/symbol-cruncher) - Computer algebra system for computations in differential geometry. Built on top of maxima-interface.

### Documentation lookup / Third-party APIs

*   [cl-livedocs (⭐2)](https://github.com/mmontone/cl-livedocs) - similar and newer, based on Webinfo.
    *   full text search is enabled by default.

## [Jul 30, 2022](/content/2022/07/30/README.md)

### Websockets / Hosting platforms

*   [clws (⭐75)](https://github.com/3b/clws) -  websockets server in CL, built on IOlib and libfixposix. MIT.
*   [Hunchensocket (⭐122)](https://github.com/joaotavora/hunchensocket) -  RFC6455 compliant WebSockets for Common Lisp, as an extension to Hunchentoot. [MIT](https://opensource.org/licenses/MIT).
*   [websocket-driver (⭐115)](https://github.com/fukamachi/websocket-driver) - based on Clack.

## [Jul 18, 2022](/content/2022/07/18/README.md)

### Changing the syntax

*   [clamp (⭐76)](https://github.com/malisper/Clamp) - Arc language's brevity and conciseness to Common Lisp. [Artistic License 2.0](https://directory.fsf.org/wiki/License:ArtisticLicense2.0).
    *   also [arc-compat (⭐15)](https://github.com/g000001/arc-compat) -  Arc compatible package. Perl Foundation's Artistic Licence 2.0.

### Websockets / Hosting platforms

*   [Portal (⭐28)](https://github.com/charJe/portal) - Portable websockets for Common Lisp, using usocket. [LLGPL](http://opensource.franz.com/preamble.html).

## [Jul 17, 2022](/content/2022/07/17/README.md)

### Function extensions

*   [nhooks (⭐23)](https://github.com/atlas-engineer/nhooks) - an enhanced implementation of hooks (extension points) with crucial improvements.

## [Jul 15, 2022](/content/2022/07/15/README.md)

### ORMs

*   👍 [mito (⭐343)](https://github.com/fukamachi/mito) - An ORM for Common Lisp with migrations, relationships and PostgreSQL support [BSD\_3Clause](https://directory.fsf.org/wiki/License:BSD_3Clause).
    *   [mitho-auth (⭐21)](https://github.com/fukamachi/mito-auth), a mixin class for use authorization
    *   [mito-attachment (⭐15)](https://github.com/fukamachi/mito-attachment), a mixin class for file management outside of RDBMS.
    *   works best coupled with SxQL and its Query Composer.

### Websockets / Hosting platforms

*   👍 [usocket (⭐248)](https://github.com/usocket/usocket) - A portable TCP and UDP socket interface. [Expat](https://directory.fsf.org/wiki/License:Expat).

### Web development utilities / Browser tests

*   [cl-webdriver-client (⭐30)](https://github.com/copyleft/cl-webdriver-client/) - a binding library to WebDriver (supports Selenium 4.0).

### Web development utilities / Form handling

*   👍 [cl-forms (⭐48)](https://github.com/mmontone/cl-forms) -  Web forms handling library for Common lisp. [MIT](https://opensource.org/licenses/MIT).

### Web development utilities / User login and password management

*   [cl-authentic (⭐7)](https://github.com/charJe/cl-authentic) -  Password management for Common Lisp (web) applications. [LLGPL](http://opensource.franz.com/preamble.html).
    *   safe password storage: cleartext-free, using your choice of hash algorithm through ironclad, storage in an SQL database,
    *   password reset mechanism with one-time tokens (suitable for mailing to users for confirmation),
    *   user creation optionally with confirmation tokens (suitable for mailing to users),
*   [mito-email-auth (⭐5)](https://github.com/40ants/mito-email-auth) - Helper to authenticate a website's users by sending them unique code by email.

### Others / Email

*   [trivial-imap (⭐3)](https://github.com/40ants/trivial-imap) - tries to make easy some common cases of working with IMAP servers, like reading emails from the server. A thin wrapper over post-office library (which is a fork of Franz's cl-imap). [BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).
*   [cl-smtp](https://gitlab.common-lisp.net/cl-smtp/cl-smtp) - CL-SMTP is a simple lisp smtp client.
*   [mailgun (⭐12)](https://github.com/40ants/mailgun) - A thin wrapper to post HTML emails through mailgun.com. [unlicence](http://unlicense.org/).

### Others / Static site generators

*   [coleslaw (⭐582)](https://github.com/kingcons/coleslaw) and its
    [coleslaw-cli (⭐6)](https://github.com/40ants/coleslaw-cli) - Flexible
    Lisp Blogware similar to Frog, Jekyll, or Hakyll. [BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).

### Others / Third-party APIs

*   [Aws-sign4 (⭐19)](https://github.com/rotatef/aws-sign4) - Common Lisp library for Amazon Web Services signing version 4. [GNU GPL3](http://www.gnu.org/copyleft/gpl.html).
*   [zs3 (⭐45)](https://github.com/xach/zs3) - A library for working with Amazon's Simple Storage
    Service (S3) and CloudFront service. [BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).
*   [north](https://shinmera.github.io/north) - The successor to the South (Simple OaUTH) library, implementing the full oAuth 1.0a protocol, both client and server sides. Using North you can easily become an oAuth provider or consumer. [zlib](https://directory.fsf.org/wiki/License:Zlib).
*   [cl-irc](https://www.common-lisp.net/project/cl-irc/) - An IRC client library. [Expat](https://directory.fsf.org/wiki/License:Expat).
*   [cl-mediawiki (⭐19)](https://github.com/AccelerationNet/cl-mediawiki) - a wrapper around the MediaWiki api. [MIT](https://opensource.org/licenses/MIT).
*   [cl-openid (⭐4)](https://github.com/cl-openid/cl-openid) - An implementation of OpenID. [LLGPL](http://opensource.franz.com/preamble.html).
*   [cl-pushover (⭐2)](https://github.com/TeMPOraL/cl-pushover) -  Common Lisp bindings to Pushover. [MIT](https://opensource.org/licenses/MIT).

## [Jul 11, 2022](/content/2022/07/11/README.md)

### Open-source

*   ⭐ [SBCL](http://www.sbcl.org/index.html) - Steel Bank Common Lisp. A fork of CMUCL; compiles to efficient machine code. [Standard compliance](http://www.sbcl.org/manual/index.html#ANSI-Conformance). Public domain, with some parts under [Expat](https://directory.fsf.org/wiki/License:Expat) and [3-clause BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).
    *   see also: [sbcl-librarian (⭐129)](https://github.com/quil-lang/sbcl-librarian) -  Dynamic library delivery tools for SBCL. Create shared libraries that can be called from C or Python. MIT. [Blog post](https://mstmetent.blogspot.com/2022/04/using-lisp-libraries-from-other.html). [Tutorial](https://lispcookbook.github.io/cl-cookbook/dynamic-libraries.html).
    *   [SBCL-GOODIES (⭐52)](https://github.com/sionescu/sbcl-goodies) - Distributing binaries with Common Lisp and foreign libraries: libssl, libcrypto and libfixposix are statically baked in. [MIT](https://opensource.org/licenses/MIT).
    *   [Nightly Windows builds of SBCL (⭐1)](https://github.com/olnw/sbcl-builds) -  Nightly builds of SBCL using MSYS2 UCRT64. See also [Roswell's SBCL MSI builds (⭐10)](https://github.com/roswell/sbcl_bin/releases/).
    *   [SBCL on Chocolatey for Windows](https://community.chocolatey.org/packages/sbcl) (unofficial)
    *   \[WIP, 2021] [Static Executables with SBCL](https://www.timmons.dev/posts/static-executables-with-sbcl-v2.html).
    *   [SBCL Windows builds supporting Windows 7+ (⭐7)](https://github.com/lockie/sbcl-w7), packaged into NSIS installer and updated monthly (unofficial)
    *   *tip: to enhance the default terminal experience of SBCL, see also `icl` or `cl-repl` in the Editors section below.*

### Changing the syntax

*   ⭐ [cl-interpol (⭐71)](https://github.com/edicl/cl-interpol/) - A set of reader modifications to allow string interpolation. [BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).
    *   see also: [f-string](https://git.sr.ht/~dieggsy/f-string) for only string interpolation, with no dependencies. MIT.
*   [mstrings](https://git.sr.ht/~shunter/mstrings) -  a reader macro to provide visually appealing multiline blocks. An M-string trims leading whitespace, concatenates lines together, etc. [BSD\_3Clause](https://directory.fsf.org/wiki/License:BSD_3Clause).
*   [pythonic-string-reader (⭐22)](https://github.com/smithzvk/pythonic-string-reader) - A simple and unobtrusive read table modification inspired by Python's three quote strings. [BSD\_3Clause](https://directory.fsf.org/wiki/License:BSD_3Clause).
*   [cl-heredoc (⭐17)](https://github.com/outergod/cl-heredoc) - a ["heredocs" (⭐17)](https://github.com/outergod/cl-heredoc) dispatcher. [GPL3](http://www.gnu.org/copyleft/gpl.html). Allows to write: `#>eof>Write whatever (you) "want", no matter what characters, until the magic end sequence has been reached.eof`

### HTTP Servers / Hunchentoot plugins

*   [cl-tbnl-gserver-tmgr (⭐28)](https://github.com/mdbergmann/cl-tbnl-gserver-tmgr) -  Hunchentoot Gserver-based taskmanager. cl-gserver is an actor-like message-passing library (see below in "Actors pattern"). Experimental.

## [Jul 09, 2022](/content/2022/07/09/README.md)

### C, C++

*   [bp (⭐39)](https://github.com/rodentrabies/bp) - Bitcoin Protocol components in Common Lisp. [MIT](https://opensource.org/licenses/MIT).

## [Jun 18, 2022](/content/2022/06/18/README.md)

### HTTP Servers / Clack plugins

*   [tiny-routes (⭐19)](https://github.com/jeko2000/tiny-routes) -  A tiny routing library for Common Lisp targeting Clack. [BSD\_3Clause](https://directory.fsf.org/wiki/License:BSD_3Clause).

## [Jun 06, 2022](/content/2022/06/06/README.md)

### C, C++

*   ⭐ [Ironclad (⭐213)](https://github.com/sharplispers/ironclad) - A library of crypto functions for Common Lisp. Not considered secure, but is still useful for the message digest functions. [Expat](https://directory.fsf.org/wiki/License:Expat).
*   ⭐ [postmodern](http://marijnhaverbeke.nl/postmodern/) - A library for interacting with PostgreSQL. [zlib](https://directory.fsf.org/wiki/License:Zlib).

### ORMs

*   [clsql](http://www.cliki.net/CLSQL) - An SQL database with a Common Lisp interface. [LLGPL](http://opensource.franz.com/preamble.html).
    *   [dbd-oracle (⭐4)](https://github.com/sergadin/dbd-oracle) - an Oracle database driver for CL-DBI. [LLGPL](http://opensource.franz.com/preamble.html).

### CSV

*   ⭐ [cl-csv (⭐131)](https://github.com/AccelerationNet/cl-csv) - A library for parsing CSV files. [3-clause BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).
    *   [documentation (⭐131)](https://github.com/AccelerationNet/cl-csv/blob/master/DOCUMENTATION.md)
    *   [example blog post](https://dev.to/vindarel/read-csv-files-in-common-lisp-cl-csv-data-table-3c9n).

### C

*   ⭐ [CFFI (⭐493)](https://github.com/cffi/cffi) - Portable, easy-to-use C foreign function interface. [Expat](https://directory.fsf.org/wiki/License:Expat).
    *   [cffi-ops (⭐54)](https://github.com/bohonghuang/cffi-ops) - helps write concise CFFI-related code.
    *   [cffi-objects (⭐36)](https://github.com/bohonghuang/cffi-object) - enables fast and convenient interoperation with foreign objects.

### Emacs Lisp

*   ⭐ [Sketch (⭐1.5k)](https://github.com/vydd/sketch) - A CL framework for the creation of electronic art, graphics, and lots more. [MIT](https://opensource.org/licenses/MIT).
*   [CommonQt (⭐122)](https://github.com/commonqt/commonqt) - A Common Lisp binding for Qt4 via QtSmoke. [FreeBSD](https://directory.fsf.org/wiki?title=License:FreeBSD).
    *   [CommonQt5 (⭐36)](https://github.com/commonqt/commonqt5/) - bindings for Qt5.
        *   warn: currently difficult to install. Used in production© by SISCOG.

### Tree-sitter grammars

*   ⭐ [alexandria](https://common-lisp.net/project/alexandria/) - A general-purpose utility library. Public domain.

### Pattern matching

*   ⭐ [trivia (⭐360)](https://github.com/guicho271828/trivia/) - Optimized pattern-matching library. [LLGPL](http://opensource.franz.com/preamble.html).

### Iteration

*   ⭐ [iterate](https://common-lisp.net/project/iterate/) - An iteration construct for Common Lisp which is extensible and Lispier. [MIT](https://opensource.org/licenses/MIT).

### Showcase

*   ⭐ [Quicklisp](https://www.quicklisp.org/beta/) - A library manager containing many libraries, with easy depencency management. [Expat](https://directory.fsf.org/wiki/License:Expat).
    *   [ql-https (⭐39)](https://github.com/rudolfochrist/ql-https) - shell out to cURL and use HTTPS by default.
    *   [Quicklisp bundles](https://quicklisp.org/beta/bundles.html) -  self-contained sets of systems that are exported from Quicklisp and loadable without involving Quicklisp.

### HTTP Servers

*   ⭐ [Hunchentoot](http://weitz.de/hunchentoot/) - A web server. [2-clause BSD](https://opensource.org/licenses/bsd-license.php)

### HTML generators and templates / Isomorphic web frameworks

*   ⭐ [cl-who](http://weitz.de/cl-who/) - The venerable HTML generator. [FreeBSD](https://directory.fsf.org/wiki?title=License:FreeBSD).

### Utils / Third-party APIs

*   ⭐ [BordeauxThreads](https://common-lisp.net/project/bordeaux-threads/) - Portable, shared-state concurrency. [Expat](https://directory.fsf.org/wiki/License:Expat).

### Job processing / Third-party APIs

*   ⭐ [cl-ppcre](http://weitz.de/cl-ppcre/) - Portable, Perl-compatible regular expressions. [FreeBSD](https://directory.fsf.org/wiki?title=License:FreeBSD).

### Emacs / Third-party APIs

*   ⭐ [Slime (⭐2.1k)](https://github.com/slime/slime) - Superior Lisp Interaction Mode for Emacs; a full-blown environment for Common Lisp inside of Emacs. Public domain.

### Online editors / Third-party APIs

*   ⭐ [esrap (⭐94)](https://github.com/scymtym/esrap) - Parsing Grammar, Packrat parser, TDPL features and more. [Expat](https://directory.fsf.org/wiki/License:Expat).
*   ⭐ [FiveAM (⭐217)](https://github.com/sionescu/fiveam) - Simple regression testing framework. [FreeBSD](https://directory.fsf.org/wiki?title=License:FreeBSD).
    *   [FiveAM documentation](https://fiveam.common-lisp.dev/docs/index.html)
    *   [fiveam-matchers (⭐9)](https://github.com/tdrhq/fiveam-matchers/) -  an extensible, composable matchers library for fiveam. [Apache2.0](https://directory.fsf.org/wiki/License:Apache2.0).

### Caching (serialization) / Third-party APIs

*   [clache (⭐17)](https://github.com/html/clache) - General caching facility. Cache any Lisp object on disk or in memory.  [LLGPL](http://opensource.franz.com/preamble.html).
    *   built on cl-store
    *   a cache can be persistent or have an expiration time.
    *   exposes the store locations too.

### Documentation builders / Third-party APIs

*   [mgl-pax (⭐100)](https://github.com/melisgl/mgl-pax) - Exploratory
    programming environment and documentation generator. one may
    accomplish similar effects as with Literate Programming, but
    documentation is generated from code, not vice versa. Code is first,
    code must look pretty, documentation is code. [MIT](https://opensource.org/licenses/MIT).
    *   also PDF export
    *   see this [40ants/doc (⭐31)](https://github.com/40ants/doc) fork: a lighter core system, a JavaScript search index, multiple format output, HTML themes, RSS and Atom feed for the Changelog and more.
*   [Codex (⭐97)](https://github.com/CommonDoc/codex) - A beautiful documentation system for Common Lisp. [MIT](https://opensource.org/licenses/MIT).
*   [QBook (⭐7)](https://github.com/mmontone/qbook) - generates HTML (or LaTeX) formatted code listings of Common Lisp source files. [BSD\_3Clause](https://directory.fsf.org/wiki/License:BSD_3Clause).
    *   all comments started with 4 `;` (";;;;") are interpreted as documentation. Enhance the documentation with headings and directives.
    *   QBook acts as "a lightweight literate programming system, where Lisp code is not rendered inline, but in separate sections, and that makes the document more pleasant to navigate." @mmontone
*   [Declt (⭐43)](https://github.com/didierverna/declt) - Reference manual generator for Common Lisp libraries. Builds a texinfo document that can be further processed into various formats, such as HTML or PDF. BSD.
*   [cl-bibtex (⭐29)](https://github.com/mkoeppe/cl-bibtex) - A compatible re-implementation of the BibTeX program in Common Lisp, with a BST-to-CL compiler. [GNU LGPL2.1](http://www.gnu.org/licenses/old-licenses/lgpl-2.1.html).

### Documentation lookup / Third-party APIs

*   [docbrowser (⭐18)](https://github.com/lokedhs/docbrowser) - a server that generates documentation for the loaded systems on the fly.
    *   Its main page presents a list of all loaded systems in your Lisp image. Click on one system, and you get a page with three panes: functions, classes and variables. Click on a function to see its source, in context, with line numbers. Click on classes to see their slots and specializing functions.

### Literate programming / Third-party APIs

*   [literate-lisp (⭐70)](https://github.com/jingtaozf/literate-lisp) -  Load Common Lisp code blocks from Emacs' Org files. [MIT](https://opensource.org/licenses/MIT).
*   [erudite (⭐82)](https://github.com/mmontone/erudite) - Literate Programming System built with interactive development in mind. [MIT](https://opensource.org/licenses/MIT).

### Other / Third-party APIs

*   absolute de-facto libraries, like BordeauxThreads or Quicklisp,
    should be denoted with a ⭐ (Unicode code U+2B50).

## [Jun 02, 2022](/content/2022/06/02/README.md)

### Emacs Lisp

*   ⭐ [ltk](http://www.peter-herth.de/ltk/) - A binding for the Tk toolkit. [LLGPL](http://opensource.franz.com/preamble.html) or [GNU LGPL2.1](http://www.gnu.org/licenses/old-licenses/lgpl-2.1.html).
    *   [LTk Examples](https://peterlane.codeberg.page/ltk-examples/) - Provides LTk examples for the tkdocs tutorial.
    *   [LTk Plotchart](https://peterlane.codeberg.page/ltk-plotchart/) - A wrapper around the tklib/plotchart library to work with LTk. This includes over 20 different chart types (xy-plots, gantt charts, 3d-bar charts etc...).
*   [vk (⭐56)](https://github.com/JolifantoBambla/vk) -  Common Lisp/CFFI bindings for the Vulkan API. [MIT](https://opensource.org/licenses/MIT).
    *   see also [cl-vulkan (⭐58)](https://github.com/awolven/cl-vulkan) - supports Vulkan 1.0 and 1.2, including compute pipelines. Vulkan 1.1 and 1.3 are coming soon©. MIT.
        *   cl-vulkan currently supports SBCL and Clozure Common Lisp on Microsoft Windows, Linux and MacOS.

## [May 22, 2022](/content/2022/05/22/README.md)

### Matrix libraries / Third-party APIs

*   [magicl (⭐255)](https://github.com/quil-lang/magicl) - Matrix Algebra proGrams In Common Lisp based on BLAS/LAPACK and Expokit, by Rigetti Computing. [BSD\_3Clause](https://directory.fsf.org/wiki/License:BSD_3Clause).

## [May 18, 2022](/content/2022/05/18/README.md)

### XML

*   [CXML](https://common-lisp.net/project/cxml/) - XML parser and serializer, with a range of extension libraries. [LLGPL](http://opensource.franz.com/preamble.html).
    *   👍 has an incremental parser, allowing to parse big files.
    *   see the [FXML (⭐32)](https://github.com/ruricolist/FXML) fork, with fixes and new features. You should use it if your are parsing potentially ill-formed or malicious XML, or if you need to use Klacks with namespaces.

### Javascript / Isomorphic web frameworks

*   [sigil (⭐3)](https://github.com/BnMcGn/sigil) - A Parenscript to Javascript command line compiler and REPL. [MIT](https://opensource.org/licenses/MIT).
*   [cl-react (⭐75)](https://github.com/helmutkian/cl-react) -  Common Lisp (Parenscript) utilities for building web apps in ReactJs. MIT.
*   [Panic (⭐42)](https://github.com/michaeljforster/panic), a Parenscript library for React. Not in Quicklisp. [MIT](https://opensource.org/licenses/MIT). Its [TodoMVC example (⭐7)](https://github.com/40ants/todomvc/blob/common-lisp-example/examples/common-lisp-react/src/app.lisp).
*   [Parenscriptx (⭐26)](https://github.com/jasom/parenscriptx) -  Parenscript Macros to aid generating react code. [MIT](https://opensource.org/licenses/MIT).
*   [jscl-react (⭐20)](https://github.com/nilesr/jscl-react) -  A web framework for writing react components in common lisp using jscl. No license specified.

## [May 05, 2022](/content/2022/05/05/README.md)

### Other implementations

*   [Corman Lisp (⭐591)](https://github.com/sharplispers/cormanlisp) - a Common Lisp development environment for Microsoft Windows running on Intel platforms. [MIT](https://opensource.org/licenses/MIT).

## [Apr 19, 2022](/content/2022/04/19/README.md)

### XML

*   [xpath (⭐12)](https://github.com/sharplispers/xpath) ([homepage](https://common-lisp.net/project/plexippus-xpath/atdoc/index.html) - Implementation of the XML Path Language (XPath) Version 1.0. [BSD\_2Clause](https://directory.fsf.org/wiki/License:BSD_2Clause).
*   [s-xml](http://cliki.net/S-XML) - A basic parser. [LLGPL](http://opensource.franz.com/preamble.html).
*   [xmls (⭐23)](https://github.com/rpgoldman/xmls) - A small, simple, non-validating XML parser. [3-clause BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).
*   [cl-feedparser (⭐26)](https://github.com/TBRSS/cl-feedparser) - A Common Lisp (RSS, Atom) feed parser. [LLGPL](http://opensource.franz.com/preamble.html)
*   [Buildnode (⭐19)](https://github.com/AccelerationNet/buildnode) - A common lisp library to ease interaction with CXML-dom, such as building Excel spreadsheets. [BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).

### Emacs / Third-party APIs

*   👍 [slime-star (⭐63)](https://github.com/mmontone/slime-star) - a SLIME configuration with extensions pre-installed, with also some custom utilities and menus:
    *   the Lisp system browser
    *   [SLIME doc contrib (⭐27)](https://github.com/mmontone/slime-doc-contribs) - enhance the default help buffer.
    *   [Quicklisp systems (⭐31)](https://github.com/mmontone/quicklisp-systems) - Search, browse and load Quicklisp systems from Emacs.
    *   [Slime breakpoints (⭐23)](https://github.com/mmontone/slime-breakpoints)
    *   [Slite (⭐64)](https://github.com/tdrhq/slite/) - a test runner for FiveAM.
    *   [Quicklisp-apropos (⭐10)](https://github.com/mmontone/quicklisp-apropos) - Perform `apropos` queries across libraries in Quicklisp (full-text search on symbol names, classes, documentation…).
    *   [slime-critic (⭐10)](https://github.com/mmontone/slime-critic) - the lisp critic gently critiques your code for bad patterns.

## [Mar 23, 2022](/content/2022/03/23/README.md)

### i18n / Third-party APIs

*   [translate (⭐12)](https://github.com/dkochmanski/translate) - seamless language localization. LLGPL.

## [Mar 11, 2022](/content/2022/03/11/README.md)

### Emacs Lisp

*   [Allegro's Common Graphics](https://franz.com/products/allegro-common-lisp/acl_gui_tools.lhtml)- a library of functions for writing windowized GUIs for Windows, Mac and Linux. Proprietary with a free version.
    *   since Allegro 10.1 (March, 2022), the IDE and the Common Graphics toolkit [runs in the browser](https://franz.com/ftp/pri/acl/cgjs/doc.html).

## [Mar 02, 2022](/content/2022/03/02/README.md)

### Web frameworks / Clack plugins

*   👍 [Snooze (⭐226)](https://github.com/joaotavora/snooze) - A RESTful web framework. Web server agnostic. Currently has support for Hunchentoot and Clack. Routes are just functions and HTTP conditions are just Lisp conditions. [LLGPL](http://opensource.franz.com/preamble.html).

### Developer utilities / Third-party APIs

*   [journal (⭐44)](https://github.com/melisgl/journal) - a library for logging, tracing, record-and-replay testing and persistence. MIT.

## [Feb 13, 2022](/content/2022/02/13/README.md)

### Mobile

*   [LispWork's mobile runtime](http://www.lispworks.com/products/lw4mr.html) - Android and iOs.  Proprietary.
*   [LQML](https://gitlab.com/eql/lqml) - a lightweight ECL binding to QML (both Qt5 and Qt6) derived from EQL5. LGPL and public domain.

### Reference

*   [CDR](https://cdr.common-lisp.dev/) - Common Lisp Document Repository. a repository of documents that are of interest to the Common Lisp community. The most important property of a CDR document is that it will never change: if you refer to it, you can be sure that your reference will always refer to exactly the same document.
    *   the Common Lisp Document Repository is hosted at [Zenodo](https://zenodo.org/communities/cdr/).

## [Jan 27, 2022](/content/2022/01/27/README.md)

### Machine Learning

*   [MGL (⭐654)](https://github.com/melisgl/mgl) - a machine learning library for backpropagation neural networks, boltzmann machines, gaussian processes and more. [MIT](https://opensource.org/licenses/MIT).
    *   some parts originally contributed by Ravenpack International.
    *   used by its [author](https://github.com/melisgl) to [win (⭐128)](https://github.com/melisgl/higgsml) the Higgs Boson Machine Learning Challenge.
    *   more about the author: he also won the Google [AI Challenge](https://en.wikipedia.org/wiki/AI_Challenge) in 2010 using Common Lisp, but without MGL, as no machine learning was needed. A [related talk](https://www.youtube.com/watch?v=7sgERtZkycU) (59', 2013).

### Emacs Lisp

*   [cl-cffi-gtk (⭐148)](https://github.com/crategus/cl-cffi-gtk) - Binding for GTK+3. [GNU LGPL2.1](http://www.gnu.org/licenses/old-licenses/lgpl-2.1.html).
    *   a tutorial: [Learn Common Lisp by Example: GTK GUI with SBCL](https://dev.to/goober99/learn-common-lisp-by-example-gtk-gui-with-sbcl-5e5c)

## [Dec 18, 2021](/content/2021/12/18/README.md)

### Web development utilities / User login and password management

*   [cl-cas (⭐2)](https://github.com/fferrere/cl-cas) - A library to help [CAS authenticaton](https://en.wikipedia.org/wiki/Central_Authentication_Service) to Common Lisp web applications. Not in Quicklisp.
    *   [cas-middleware (⭐0)](https://github.com/fferrere/cas-middleware) - CAS authenticaton middleware for Caveman.
    *   [cas-demo (⭐2)](https://github.com/fferrere/cas-demo) - a demo project.

## [Nov 24, 2021](/content/2021/11/24/README.md)

### Beginner

*   📹 [Common Lisp Programming: from novice to effective developer](https://www.udemy.com/course/common-lisp-programming/?referralCode=2F3D698BBC4326F94358) - A learning video series on the Udemy platform (*full content under paid access*). By an active lisper and community contributor (@vindarel). [Github home (⭐74)](https://github.com/vindarel/common-lisp-course-in-videos/).
    > Thanks for supporting my work on Udemy. I can send a free link to students, just contact me.

## [Nov 01, 2021](/content/2021/11/01/README.md)

### Advanced

*   [Programming Algorithms in Lisp](https://link.springer.com/book/10.1007/978-1-4842-6428-7) - Updated version of "[Programming Algorithms](https://leanpub.com/progalgs)"; A comprehensive guide to writing efficient programs with data structures and algorithms in Lisp.

## [Oct 26, 2021](/content/2021/10/26/README.md)

### VSCode / Third-party APIs

*   [alive (⭐266)](https://github.com/nobody-famous/alive) -  Common Lisp Extension for VSCode. Public domain.
    *   not based on Slime/Swank.
    *   see the Cookbook: [using VSCode with Alive](https://lispcookbook.github.io/cl-cookbook/vscode-alive.html)

## [Sep 23, 2021](/content/2021/09/23/README.md)

### Compression / decompression / Third-party APIs

*   [archive (⭐34)](https://github.com/froydnj/archive) - a library for reading and creating archive (tar, cpio) files. [BSD\_3Clause](https://directory.fsf.org/wiki/License:BSD_3Clause). A pure Common Lisp replacement for the `tar` program.
    *   see its recent fork [cl-tar](https://common-lisp.net/project/cl-tar/) (2021). [Announce](https://www.timmons.dev/posts/new-project-cl-tar.html).

## [Sep 13, 2021](/content/2021/09/13/README.md)

### Typing

*   👍 [Coalton (⭐1.8k)](https://github.com/coalton-lang/coalton/) - an efficient, statically typed functional programming language that supercharges Common Lisp. [MIT](https://opensource.org/licenses/MIT).
    *   focuses on high-performance, built-in advanced mathematics, a numerical tower more powerful and extensible than Lisp's:
        *   arbitrary precision floats, exact computable real arithmetic, transfinite numbers, [dual numbers](https://coalton-lang.github.io/reference/#coalton-library/math/dual-package) and [hyperdual numbers](https://coalton-lang.github.io/reference/#coalton-library/math/hyperdual-package),
    *   [flime](https://github.com/fukamachi/flime) - Real-time, project-wide Coalton compilation with isolated processes for LSP integration. [MIT](https://opensource.org/licenses/MIT).
    *   [tokyo-tojo-json](https://github.com/tojoqk/tokyo.tojo.json) - a JSON parser implemented in Coalton.
    *   [coalton-threads (⭐17)](https://github.com/garlic0x1/coalton-threads) - primitive thread and concurrency operations for Coalton.
    *   [coalton-io (⭐22)](https://github.com/Jason94/coalton-io) - Functional IO interfaces. Includes terminal IO, file system IO, random variables, mutable variables, multithreading, and safely sharing state between threads.
    *   [mine editor](https://coalton-lang.github.io/mine/) - an integrated development environment for Coalton and Common Lisp for Windows, macOS, and Linux.
    *   [Lem editor mode for Coalton](https://lem-project.github.io/modes/coalton-lang/) - syntax highlighting, code completion, autodoc, interactive compilation commands (`coalton-compile-defun`, `C-c C-c`).
    *   [Slime contrib for Coalton (⭐2.1k)](https://github.com/slime/slime/pull/919) - shows type signatures. With a short demo video.
    *   [Coalton.app playground](https://coalton.app/) - a web-based REPL for Coalton. [blog post announce](https://abacusnoir.com/2025/08/12/coalton-playground-type-safe-lisp-in-your-browser/).
    *   [smelter](https://smelter.app/) - a zero setup Coalton (and CL) scripts runner, with some batteries (JSON, HTTP, filesystem, process utilities).

## [Aug 24, 2021](/content/2021/08/24/README.md)

### Utils / Third-party APIs

*   [cl-etcd (⭐21)](https://github.com/atgreen/cl-etcd) - Run etcd as an asynchronous inferior process.  [etcd](https://etcd.io/) is a strongly consistent, distributed key-value store. [AGPL-3.0](https://directory.fsf.org/wiki/License:AGPL-3.0).

### Command-line options parsers / Third-party APIs

*   👍 [Clingon (⭐164)](https://github.com/dnaeon/clingon) - a rich command-line options parser system.
    *   it may have the richest feature set: subcommands, generation of bash completion, support for various kinds of options (integers, booleans, counter, enums…), extensible…
    *   [clingon-scripter](https://git.sr.ht/~michal_atlas/clingon-scripter) - define flags as simple `defvar` declarations.

## [Aug 09, 2021](/content/2021/08/09/README.md)

### Showcase

*   [quick-patch (⭐21)](https://github.com/tdrhq/quick-patch/) -  easily override quicklisp projects without using git submodules. [MPL-2.0](http://mozilla.org/MPL/2.0/).

### Web development utilities / Web project skeletons and generators

*   [cl-cookieweb (⭐45)](https://github.com/vindarel/cl-cookieweb) - a  Cookiecutter template to start a web project. [BSD\_3Clause](https://directory.fsf.org/wiki/License:BSD_3Clause). Not in Quicklisp.
    *   Provides a working toy web app with the Hunchentoot web server, easy-routes, Djula templates, styled with Bulma, based on SQLite, with migrations, an example table definition and a test suite using FiveAM.
*   [make-like (⭐12)](https://github.com/container-lisp/make-like) - an application template builder for LIKE (Lisp In Kubernetes + Emacs) applications. [Apache2.0](https://directory.fsf.org/wiki/License:ArtisticLicense2.0).
    *   Makefile, podman support, GitHub Actions, Prometheus metrics support, TOML-style config.ini, easy-route preconfigured with health-check and more.
*   [cl-webapp-seed (⭐5)](https://github.com/rajasegar/cl-webapp-seed) - a simple web application boilerplate. Uses Hunchentoot, cl-who, deploys easily to Heroku. [MIT](https://opensource.org/licenses/MIT).

### Others / Web project skeletons and generators

*   [cl-wget](https://github.com/cl-wget/cl-wget) - Makes retrieving large files or mirroring entire websites easy. [AGPL-3.0](https://directory.fsf.org/wiki/License:ArtisticLicense2.0).

### Running scripts / Third-party APIs

*   [ScriptL (⭐77)](https://github.com/rpav/ScriptL) - Shell scripting made Lisp-like! Or, live-coding remote function calls for the shell. Write a command in the REPL, and run it instantly in the shell. [LLGPL](http://opensource.franz.com/preamble.html).
    *   similar and maybe simpler: [lserver](https://notabug.org/quasus/lserver/)

### Command-line options parsers / Third-party APIs

*   [Adopt (⭐34)](https://github.com/sjl/adopt/) - A Damn OPTion parsing library. [MIT](https://opensource.org/licenses/MIT).

## [Jul 23, 2021](/content/2021/07/23/README.md)

### System administration / Third-party APIs

*   [Consfigurator](https://spwhitton.name/tech/code/consfigurator/) - Lisp declarative configuration management system.  You can use it to configure hosts as root, deploy services as unprivileged users, build and deploy containers, produce disc images, operate on files and directories and more. [GPL3](http://www.gnu.org/copyleft/gpl.html).
    *   apache, apt, cmd, container, cron, disk, file, firewalld, git, hostname, lets-encrypt, locale, lxc, mount, network, os, package, periodic, postgres, reboot, service, ssh, sshd, systemd, timezone, user…

## [Jul 22, 2021](/content/2021/07/22/README.md)

### HTTP Servers / Clack plugins

*   [clath (⭐40)](https://github.com/BnMcGn/clath) - a single sign-on
    middleware for Clack. It allows basic login with OAuth1.0a, OAuth2
    and OpenID. At the time of writing, it supports authentication from
    Google, Twitter, LinkedIn, StackExchange, Reddit and Github. [Apache2.0](https://directory.fsf.org/wiki/License:Apache2.0).

### Shells, shells interfaces / Third-party APIs

*   [shcl](https://github.com/bradleyjensen/shcl) - a POSIX-like shell in Common Lisp. [Apache2.0](https://directory.fsf.org/wiki/License:Apache2.0).

### Online editors / Third-party APIs

*   [Slite (⭐64)](https://github.com/tdrhq/slite/) - a SLIme-based TEst runner for FiveAM Tests. [Apache2.0](https://directory.fsf.org/wiki/License:Apache2.0)
    *   Slite interactively runs your Common Lisp tests (at the time of writing only FiveAM is supported). It allows you to see the summary of test failures, jump to test definitions, rerun tests with the debugger, all from inside Emacs.

## [Jun 21, 2021](/content/2021/06/21/README.md)

### Community

*   [#commonlisp](https://irclog.tymoon.eu/libera/%23commonlisp) on Libera Chat - main Common Lisp IRC channel.
*   [#lisp](https://irclog.tymoon.eu/libera/%23lisp) on Libera Chat - IRC channel for all Lisp dialects.
*   \#clschool on Libera Chat - IRC channel for learning Common Lisp.
*   \#lispcafe on Libera Chat - IRC channel for off-topic discussions.

## [Jun 01, 2021](/content/2021/06/01/README.md)

### CLOS extensions

*   [polymorphic functions (⭐56)](https://github.com/digikar99/polymorphic-functions) - A function type to dispatch on types instead of classes with partial support for dispatching on optional and keyword argument types. Still experimental (May, 2021). [MIT](https://opensource.org/licenses/MIT).
    *   polymorphic-functions dispatch on the types of the arguments supplied to it. This helps dispatching on specialized arrays as well as user-defined types.
    *   for differences with specialization-store and fast-generic-functions, see its README.

## [Apr 25, 2021](/content/2021/04/25/README.md)

### CLOS extensions

*   [slot-extra-options (⭐9)](https://github.com/some-mthfka/slot-extra-options) - lets you build a metaclass which in turn lets you specify extra slot options in its classes. [LGPL3](https://www.gnu.org/licenses/lgpl-3.0.en.html).

### Showcase

*   [Qlot (⭐585)](https://github.com/fukamachi/qlot) - A project-local library installer, similar to Bundler or Virtualenv. [Expat](https://directory.fsf.org/wiki/License:Expat).
    *   how to [use it from the Lisp REPL (⭐10)](https://github.com/svetlyak40wt/qlot-without-roswell) without Roswell.
*   [Quicksys](https://lisp.com.br/quicksys/) - install systems from multiple Quicklisp distributions. [MIT](https://opensource.org/licenses/MIT).

### Online editors / Third-party APIs

*   [cl-coveralls (⭐31)](https://github.com/fukamachi/cl-coveralls) - a helper
    library to post test coverage to Coveralls. See [SBCL's code coverage tool](http://www.sbcl.org/manual/index.html#sb_002dcover). [FreeBSD](https://directory.fsf.org/wiki?title=License:FreeBSD).

### Date and time / Third-party APIs

*   [local-time-duration (⭐19)](https://github.com/enaeher/local-time-duration) -
    Duration processing library built on top of local-time. [MIT](https://opensource.org/licenses/MIT).
    *   see this fork: [humanize-duration (⭐9)](https://github.com/40ants/humanize-duration), that outputs only significant parts of a duration object. Has localization suport.

## [Apr 14, 2021](/content/2021/04/14/README.md)

### Portability layers

*   [dissect](https://shinmera.github.io/dissect) - when a lot of projects use the “trivial-backtrace” system that just gives them a string with a backtrace, Dissect allows you to capture, step, and completely inspect the stack trace on a variety of Lisp implementations. Also very useful for logging and other situations where execution is automatically continued, but the information of the current stack is still useful to store somewhere. [zlib](https://directory.fsf.org/wiki/License:Zlib).

### Iteration

*   [for](https://shinmera.github.io/for/) - A concise, lispy and extensible iteration macro. It is extensible and sensible, and unlike iterate it does not require code-walking and is easier to extend. [zlib](https://directory.fsf.org/wiki/License:Zlib).

### HTML generators and templates / Isomorphic web frameworks

*   [clip](https://shinmera.github.io/clip) - An HTML template processor where the templates are written in HTML. [zlib](https://directory.fsf.org/wiki/License:Zlib).

### Deployment / Isomorphic web frameworks

*   👍 [deploy](https://shinmera.github.io/deploy) - A toolkit for binary deployment of Lisp applications, with extra support for foreign shared libraries. [zlib](https://directory.fsf.org/wiki/License:Zlib).
    *   its companion [deploy-command-line](https://shinmera.com/docs/deploy-command-line/)a simple command line arguments handling system to quickly extend your program shipped with Deploy and provide a set of extra commands that users might find useful.

### Matrix libraries / Third-party APIs

*   [3d-matrices](https://shinmera.github.io/3d-matrices) - A library implementing common matrix calculations, with an emphasis on 2x2,3x3, and 4x4 matrices as commonly used in graphics. It provides some numerical functions as well, but those are not the focus. The library is heavily optimised, so it is not made of pretty code. [zlib](https://directory.fsf.org/wiki/License:Zlib).

### Git / Third-party APIs

*   [legit](https://shinmera.github.io/legit/) - an interface to the Git binary. [zlib](https://directory.fsf.org/wiki/License:Zlib).

### i18n / Third-party APIs

*   [language-codes](https://shinmera.github.io/language-codes) - A database library for ISO language codes. [zlib](https://directory.fsf.org/wiki/License:Zlib)
*   [system-locale](https://shinmera.github.io/system-locale) - A library to retrieve the user's preferred language, so that your application may choose a sensible default. [zlib](https://directory.fsf.org/wiki/License:Zlib).
*   [multilang-documentation](https://shinmera.github.io/multilang-documentation) - Allows writing docstrings in multiple languages, for truly internationally documented libraries. [zlib](https://directory.fsf.org/wiki/License:Zlib).

### Logging / Third-party APIs

*   [verbose](https://shinmera.github.io/verbose) - A fast and highly configurable logging framework. [zlib](https://directory.fsf.org/wiki/License:Zlib).

## [Apr 12, 2021](/content/2021/04/12/README.md)

### Emacs Lisp

*   [cl-gamepad](https://shirakumo.github.io/cl-gamepad) - Access to gamepads and joysticks on Windows, Mac OS, and Linux. [zlib](https://directory.fsf.org/wiki/License:Zlib).
*   [cl-mpg123](https://shirakumo.github.io/cl-mpg123) and [cl-out123](https://shirakumo.github.io/cl-out123), bindings libraries for libmpg123 and libout123 respectively, giving you fast and easy to use mp3 decoding and cross-platform audio output. [zlib](https://directory.fsf.org/wiki/License:Zlib).

## [Apr 10, 2021](/content/2021/04/10/README.md)

### C

*   [cl-cxx-jit (⭐73)](https://github.com/Islam0mar/CL-CXX-JIT) -  Common Lisp and C++ interoperation with JIT. [MIT](https://opensource.org/licenses/MIT).

## [Apr 04, 2021](/content/2021/04/04/README.md)

### JSON

*   [cl-json (⭐13)](https://github.com/sharplispers/cl-json) - A highly customizable JSON encoder and decoder. [MIT](https://directory.fsf.org/wiki/License:Expat).
    *   "cl-json and yason are still the work horses if you need fine control, but speed is not their forte." @sabracrolleton

## [Apr 03, 2021](/content/2021/04/03/README.md)

### Online editors / Third-party APIs

*   [cl-mock (⭐18)](https://github.com/Ferada/cl-mock) - Another mocking library. It has more features than Mockingbird, like pattern matching on the mocked call, etc.

## [Apr 01, 2021](/content/2021/04/01/README.md)

### Statistics / Third-party APIs

*   👍 [lisp-stat](https://github.com/lisp-stat) - an environment for statistical computing, conceptually similar to R, that is also suitable for front-line production deployments. "It grew out of a desire to have an environment for rapidly prototyping analytical and A.I. solutions, and move directly to production environments with minimal friction."
    *   <https://lisp-stat.dev/>
    *   inspired by Luke Tierney's [XLisp-Stat](https://homepage.stat.uiowa.edu/~luke/xls/xlsinfo/) (a predecessor of R), ships a compatibility library for it, otherwise builds on other and newer libraries.

## [Mar 22, 2021](/content/2021/03/22/README.md)

### Iteration

*   [doplus (⭐7)](https://github.com/alessiostalla/doplus) – another extensible iteration library, similar to :for.

## [Mar 15, 2021](/content/2021/03/15/README.md)

### Developer utilities / Third-party APIs

*   [printv (⭐69)](https://github.com/danlentz/printv) -  A batteries-included tracing and debug-logging macro. [Apache2](https://directory.fsf.org/wiki/License:Apache2.0).

## [Feb 27, 2021](/content/2021/02/27/README.md)

### Monitoring / Hosting platforms

*   [rollbar.lisp (⭐3)](https://github.com/adventuring/rollbar.lisp) - interface to [Rollbar.com](https://rollbar.com/), an error tracking software.

## [Feb 12, 2021](/content/2021/02/12/README.md)

### Web frameworks / Isomorphic web frameworks

*   [CLOG (⭐1.8k)](https://github.com/rabbibotton/clog) - The Common Lisp Omnificent GUI. Uses web technology to produce graphical user interfaces for applications locally or remotely. [BSD\_3Clause](https://directory.fsf.org/wiki/License:BSD_3Clause).
    *   CLOG is based on the ideas of GNOGA, a framework the author wrote for Ada and used in commercial production code since 2013.
*   [Interactive SSR (⭐46)](https://github.com/interactive-ssr/client/blob/master/main.org/) - ISSR allows you to make interactive web pages without writing client scripting. No knowledge about Javascript or DOM is necessary.
    *   it is not unlike Phoenix LiveView or Hotwire.

## [Feb 11, 2021](/content/2021/02/11/README.md)

### Emacs / Third-party APIs

*   [Emacs4CL (⭐394)](https://github.com/susam/emacs4cl) - A tiny Emacs initialization file to quickly set up vanilla Emacs for Common Lisp programming. Comes with a line-by-line explanation of every line of code in the initialization file.

## [Jan 25, 2021](/content/2021/01/25/README.md)

### YAML

*   [cl-docker-images](https://common-lisp.net/project/cl-docker-images/) - Docker images for ABCL, CCL, ECL, and SBCL on Windows (amd64) and Alpine and Debian (amd64, arm64, arm/v7) [BSD\_2Clause](https://directory.fsf.org/wiki/License:BSD_2Clause).

## [Jan 13, 2021](/content/2021/01/13/README.md)

### Shells, shells interfaces / Third-party APIs

*   [cmd (⭐70)](https://github.com/ruricolist/cmd) - utility for running external programs. Protects against shell interpolation, built with multi-threaded programs in mind, Windows support. [MIT](https://opensource.org/licenses/MIT).
    *   `uiop:run-program` (synchronous) and `uiop:launch-program` (async) are shipped with ASDF and available on all modern implementations. See the [CL Cookbook: running external programs](https://lispcookbook.github.io/cl-cookbook/os.html#running-external-programs).

## [Jan 06, 2021](/content/2021/01/06/README.md)

### Web Development

*   [Section on Web Development in The Common Lisp Cookbook](https://lispcookbook.github.io/cl-cookbook/web.html) - An introductory tutorial covering web server setup, routing, weblocks, templating, error handling, packaging, hot reloading, database connection, and deployment, amongst other topics in the current lisp web development ecosystem.

### Others / Third-party APIs

*   [Vellum (⭐85)](https://github.com/sirherrbatka/vellum) - Data Frames for Common Lisp. BSD\_2Clause.
*   [rtg-math (⭐59)](https://github.com/cbaggers/rtg-math/) - a selection of the math routines most commonly needed for making realtime graphics in lisp (2, 3 and 4 component vectors, 3x3 and 4x4 matrices, quaternions, spherical and polar coordinates). BSD\_2Clause.

### Matrix libraries / Third-party APIs

*   [lisp-matrix (⭐69)](https://github.com/blindglobe/lisp-matrix) - A matrix package. [FreeBSD](https://directory.fsf.org/wiki?title=License:FreeBSD).

### Utils / Third-party APIs

*   [cmu-infix (⭐39)](https://github.com/rigetti/cmu-infix) - A library for writing infix mathematical notation in Common Lisp.
    *   see also [polisher (⭐7)](https://github.com/mrcdr/polisher).

## [Dec 17, 2020](/content/2020/12/17/README.md)

### Interfaces to other package managers

*   [flatpack-common-lisp](https://gitlab.com/ralph-schleicher/flatpak-common-lisp) - A BuildStream project for building Flatpak based runtime environments for Common Lisp applications.

### Plotting / Third-party APIs

*   [ADW-Charting](https://common-lisp.net/project/adw-charting/) - A simple chart drawing library written completely in Common Lisp. Also includes a backend to Google's chart service. BSD-like.

### Utils / Third-party APIs

*   [calispel (⭐34)](https://github.com/hawkir/calispel) - [CSP](https://en.wikipedia.org/wiki/Communicating_sequential_processes)-like channels for common lisp. With blocking, optionally buffered channels and a "CSP select" statement. ISC-style.
    *   "It is complete, flexible and easy to use. I would recommend Calispel over Lparallel and ChanL." @Ambrevar. [discussion (⭐3k)](https://github.com/CodyReichert/awesome-cl/issues/290)

### Online editors / Third-party APIs

*   [cl-phonetic (⭐26)](https://github.com/bgutter/cl-phonetic) - Phonetic pattern matching library for Common Lisp (intended to replace the Sylvia library for Python). [MIT](https://opensource.org/licenses/MIT).
*   [cl-string-generator (⭐27)](https://github.com/pokepay/cl-string-generator) -  Generate string from regular expression. [MIT](https://opensource.org/licenses/MIT).

## [Dec 12, 2020](/content/2020/12/12/README.md)

### VSCode / Third-party APIs

*   [commonlisp-vscode](https://marketplace.visualstudio.com/items?itemName=ailisp.commonlisp-vscode) - an extension to support syntax highlight, auto completion, documentation on hover, go to definition, compile & load file, REPL. It is [On GitHub (⭐38)](https://github.com/ailisp/commonlisp-vscode/).
*   [strict-paredit-vscode](https://marketplace.visualstudio.com/items?itemName=ailisp.strict-paredit) - structural editing and navigation like Emacs.

## [Dec 01, 2020](/content/2020/12/01/README.md)

### Developer utilities / Third-party APIs

*   [Lisp REPL core dumper](https://gitlab.com/ambrevar/lisp-repl-core-dumper/) -
    A portable wrapper to generate Lisp cores on demand to start REPL blazing fast.
    It can preload provided systems to help build a collection of specialized
    Lisp cores.

## [Nov 11, 2020](/content/2020/11/11/README.md)

### YAML

*   [bitfield (⭐26)](https://github.com/marcoheisig/bitfield) - Efficiently represent several finite sets or small integers as a single non-negative integer. [MIT](https://opensource.org/licenses/MIT).

### Clojure

*   [ABCLJ (⭐94)](https://github.com/lsevero/abclj) - dead easy  Clojure to Common lisp interop. EPL-2.0.

## [Nov 06, 2020](/content/2020/11/06/README.md)

### Machine Learning

*   [clml (⭐268)](https://github.com/mmaul/clml) - originally developed by Mathematicl Systems Inc., a Japanese company. With a [tutorial](https://mmaul.github.io/clml.tutorials//2015/08/08/CLML-Time-Series-Part-1.html). [LLGPL](http://opensource.franz.com/preamble.html).

## [Oct 26, 2020](/content/2020/10/26/README.md)

### YAML

*   👍 [FSet](https://common-lisp.net/project/fset) - A functional, set-theoretic collections data structure library. [LLGPL](http://opensource.franz.com/preamble.html).
    *   defines four major types: seqs (sequences), maps (hash-tables), sets and bags (like sets, but they remember the number of times each member has been added to it).  Now includes JSON support in system FSet/Jzon.

### Lambda shorthands

*   [f-underscore](https://gitlab.common-lisp.net/bpm/f-underscore) - a tiny library of functional programming utils. `(f_ (+ _ _)) -> (lambda (_) (+ _ _))`. Public domain.

### HTTP clients

*   👍 [Dexador (⭐437)](https://github.com/fukamachi/dexador) - An HTTP client, that aims at replacing Drakma. [MIT](https://opensource.org/licenses/MIT).

### Units / Third-party APIs

*   [physical-quantities (⭐36)](https://github.com/mrossini-ethz/physical-quantities) - a library that provides a numeric type with optional unit and/or uncertainty for computations with automatic error propagation. GPL2

### Online editors / Third-party APIs

*   [parseq (⭐36)](https://github.com/mrossini-ethz/parseq) - a library for parsing sequences such as strings and lists using Parsing Expression Grammars (PEGs). Inspired by Esrap. GPL2.

## [Oct 22, 2020](/content/2020/10/22/README.md)

### Emacs Lisp

*   [cl-cuda (⭐306)](https://github.com/takagi/cl-cuda) - A library to use NVIDIA CUDA in Common Lisp programs. [LLGPL](http://opensource.franz.com/preamble.html).
*   [LispWork's CAPI](http://www.lispworks.com/products/capi.html) - A portable GUI toolkit, with mobile runtime. Proprietary, but comes with a free version.

### HTML generators and templates / Isomorphic web frameworks

*   [lsx (⭐85)](https://github.com/fukamachi/lsx/) and [markup (⭐85)](https://github.com/moderninterpreters/markup) - Two JSX-like templating engines, where HTML tags are Common Lisp code. `markup` comes with an Emacs package.

### Utils / Third-party APIs

*   [STMX (⭐260)](https://github.com/cosmos72/stmx) -  High performance Transactional Memory for Common Lisp. [LLGPL](http://opensource.franz.com/preamble.html).

### Online editors / Third-party APIs

*   [texp (⭐6)](https://github.com/eugeneia/texp/) - A DSL to generate TeX. [AGPL-3.0](https://directory.fsf.org/wiki/License:AGPL-3.0).

### Compression / decompression / Third-party APIs

*   [Salza2](http://www.xach.com/lisp/salza2/) - A library for creating compressed data. [FreeBSD](https://directory.fsf.org/wiki?title=License:FreeBSD).

### Developer utilities / Third-party APIs

*   [glyphs (⭐30)](https://github.com/ahungry/glyphs/) - A library for cutting down the verboseness of Common Lisp in places. [GNU GPL3](http://www.gnu.org/copyleft/gpl.html).

## [Oct 12, 2020](/content/2020/10/12/README.md)

### Emacs Lisp

*   [cl-liballegro (⭐63)](https://github.com/resttime/cl-liballegro) - Interface and bindings to the Allegro 5 game programming library. [zlib](https://directory.fsf.org/wiki/License:Zlib).

## [Oct 08, 2020](/content/2020/10/08/README.md)

### C, C++

*   [with-c-syntax (⭐156)](https://github.com/y2q-actionman/with-c-syntax) - a fun package which introduces the C language syntax into Common Lisp. (Yes, this package is not for practical coding, I think.) WTFPL Licence.

### Function extensions

*   [cl-advice (⭐1)](https://github.com/lisp-mirror/budden-tools/blob/213ab2b52a1b0c0b496efd30c3b5143f5c8e1ff2/cl-advice/README.md) - an attempt of portable layer advice library for SBCL, CCL, LispWorks and Allegro. Not in Quicklisp.

## [Oct 05, 2020](/content/2020/10/05/README.md)

### HTTP Servers

*   👍[Clack (⭐1.1k)](https://github.com/fukamachi/clack) - A web application environment inspired by Rack and WSGI. [LLGPL](http://opensource.franz.com/preamble.html).  Provides a unified interface to a webserver of choice (default is Hunchentoot). With more [getting started guide](https://jasom.github.io/clack-tutorial/posts/getting-started-with-clack/).

## [Oct 01, 2020](/content/2020/10/01/README.md)

### Iteration

*   [trivial-do (⭐23)](https://github.com/yitzchak/trivial-do/) -  Additional dolist style macros for Common Lisp. [MIT](https://opensource.org/licenses/MIT).
*   [picl (⭐17)](https://github.com/anlsh/picl) - An (almost) complete port of Python's itertools package, complete with laziness where applicable, and not relying on cl-cont. [MIT](https://opensource.org/licenses/MIT).

## [Sep 30, 2020](/content/2020/09/30/README.md)

### Other DB wrappers

*   [cl-mango (⭐1)](https://github.com/cmoore/cl-mango/) -  A minimalist CouchDB 2.x database client. BSD\_3Clause.
    *   See also [clouchdb](https://common-lisp.net/project/clouchdb/) - Library for interacting with CouchDB. [FreeBSD](https://directory.fsf.org/wiki?title=License:FreeBSD).

## [Sep 19, 2020](/content/2020/09/19/README.md)

### HTTP Servers / Hunchentoot plugins

*   👍 [easy-routes (⭐71)](https://github.com/mmontone/easy-routes) - a routes handling system on top of Hunchentoot. It supports dispatch based on HTTP method, arguments extraction from the url path, decorators, url generation from route name, etc. [MIT](https://opensource.org/licenses/MIT).

### Linting, code formatting / Third-party APIs

*   [sblint (⭐133)](https://github.com/fukamachi/sblint) - a linter for Common Lisp source code using SBCL, suited for Reviewdog ([slides](http://www.slideshare.net/fukamachi/sblint)). [BSD\_2Clause](https://directory.fsf.org/wiki/License:BSD_2Clause).
*   [trivial-formatter (⭐46)](https://github.com/hyotang666/trivial-formatter) - code formatter for Common Lisp. [MIT](https://opensource.org/licenses/MIT).

## [Sep 15, 2020](/content/2020/09/15/README.md)

### Non-deterministic, logic programming

*   [Temperance (⭐63)](https://github.com/sjl/temperance) - logic programming. [MIT](https://opensource.org/licenses/MIT). A focus on performance, with General Game Playing in mind.

## [Sep 14, 2020](/content/2020/09/14/README.md)

### Natural Language Processing

*   🚀 [sparser (⭐66)](https://github.com/ddmcdonald/sparser) - A natural language understanding system for English. [Eclipse](http://www.eclipse.org/legal/epl-v10.html).
    *   > a model-driven, rule-based language text analysis system for large volume, high-precision information extraction. At its heart, Sparser is a bottom-up, phrase-structure-based chart parser, optimized for semantic grammars and partial parsing.

### APL

*   [April (⭐673)](https://github.com/phantomics/april) - The APL programming language (a subset thereof) compiling to Common Lisp. Replace hundreds of lines of number-crunching code with a single line of APL. [Apache2](https://directory.fsf.org/wiki/License:Apache2.0).

### Iteration

*   [snakes (⭐46)](https://github.com/BnMcGn/snakes) - Python style generators for Common Lisp. Includes a port of itertools. [Apache2](https://directory.fsf.org/wiki/License:Apache2.0).

### Job processing / Third-party APIs

*   [one-more-re-nightmare (⭐170)](https://github.com/no-defun-allowed/one-more-re-nightmare) - a fast-ish regular expression compiler in Common Lisp. [BSD\_2Clause](https://directory.fsf.org/wiki/License:BSD_2Clause).

### Shells, shells interfaces / Third-party APIs

*   [Clesh (⭐75)](https://github.com/Neronus/Clesh) - extends Common Lisp to embed shell code in a manner similar to perl's backtick. [FreeBSD](https://directory.fsf.org/wiki?title=License:FreeBSD).

### Online editors / Third-party APIs

*   [cl-yacc (⭐57)](https://github.com/jech/cl-yacc) - a LALR(1) parser generator. [MIT](https://opensource.org/licenses/MIT).
*   [cl-shlex (⭐9)](https://github.com/ruricolist/cl-shlex/) - simple lexical analyzer for shell-like syntaxes. [MIT](https://opensource.org/licenses/MIT).
*   [smug (⭐110)](https://github.com/drewc/smug) - parser combinators for Common Lisp. SMUG makes it simple to create quick extensible recursive descent parsers without funky syntax or impenetrable macrology. [MIT](https://opensource.org/licenses/MIT).

### i18n / Third-party APIs

*   [gettext (⭐13)](https://github.com/rotatef/gettext) -  a port of the gettext runtime to Common Lisp. [GPL3](http://www.gnu.org/copyleft/gpl.html).

## [Sep 13, 2020](/content/2020/09/13/README.md)

### Data validation / Third-party APIs

*   [json-schema (⭐18)](https://github.com/fisxoj/json-schema) - A library for validating data against schemas of drafts 4, 6, 7, and 2019-09 of the [JSON Schema](https://json-schema.org/) standard. [LLGPL](http://opensource.franz.com/preamble.html).

## [Sep 08, 2020](/content/2020/09/08/README.md)

### C, C++

*   [ecrepl](https://gitlab.common-lisp.net/ecl/ecrepl) - an interactive REPL for the C language. [BSD\_2Clause](https://directory.fsf.org/wiki/License:BSD_2Clause).
*   [cl-ssh-keys (⭐23)](https://github.com/dnaeon/cl-ssh-keys) - Common Lisp system for generating and parsing of OpenSSH keys. [BSD\_3Clause](https://directory.fsf.org/wiki/License:BSD_3Clause).
*   [cl-bcrypt (⭐17)](https://github.com/dnaeon/cl-bcrypt) - Common Lisp system for parsing and generating bcrypt password hashes. [BSD\_3Clause](https://directory.fsf.org/wiki/License:BSD_3Clause).

### Python

*   [burgled-batteries (⭐121)](https://github.com/pinterface/burgled-batteries) - A bridge between Python and Common Lisp. The goal is that Lisp programs can use Python libraries. Not available on Quicklisp. [MIT](https://opensource.org/licenses/MIT).

### Deployment / Isomorphic web frameworks

*   [cube (⭐39)](https://github.com/xh4/cube) - Kubernetes client library for Common LISP generated from the Swagger specification. [MIT](https://opensource.org/licenses/MIT).

### Utils / Third-party APIs

*   [Moira (⭐30)](https://github.com/TBRSS/moira) -  Monitor and restart background threads. In-lisp process supervisor. [MIT](https://opensource.org/licenses/MIT).

## [Aug 20, 2020](/content/2020/08/20/README.md)

### JSON

*   [cl-json-pointer (⭐13)](https://github.com/y2q-actionman/cl-json-pointer) - A JSON Pointer implementation. [MIT](https://opensource.org/licenses/MIT).

## [Aug 17, 2020](/content/2020/08/17/README.md)

### Graph databases

*   [cl-agraph (⭐26)](https://github.com/vseloved/cl-agraph), a minimal client for AllegroGraph.

## [Aug 06, 2020](/content/2020/08/06/README.md)

### Sublime Text / Third-party APIs

*   [Sublime Text](http://www.sublimetext.com/3) (proprietary) has
    Common Lisp support with its SublimeREPL and
    [Slyblime (⭐47)](https://github.com/s-clerc/slyblime) packages. Slyblime
    is an implementation of SLY and it uses the same backend (SLYNK). It
    ships advanced features including a debugger with stack frame
    inspection.

## [Jul 31, 2020](/content/2020/07/31/README.md)

### Community

*   [/r/learnlisp](https://www.reddit.com/r/learnlisp/) - a subreddit to ask questions and get help about Lisp

## [Jul 18, 2020](/content/2020/07/18/README.md)

### HTTP Servers / Hunchentoot plugins

*   [hunchentoot-errors (⭐11)](https://github.com/mmontone/hunchentoot-errors) - Augments Hunchentoot error pages and logs with request and session information. [MIT](https://opensource.org/licenses/MIT).

## [Jul 17, 2020](/content/2020/07/17/README.md)

### Interfaces to other package managers

*   [linux-packaging](https://gitlab.com/ralt/linux-packaging) - build .deb, .rpm or .pkg packages for your application with a single ASDF declaration. Uses fpm under the hood. [MIT](https://opensource.org/licenses/MIT).
*   [cl-brewer (⭐21)](https://github.com/can3p/cl-brewer) - Homebrew formula builder for (command line) common lisp applications. Public domain.

## [Jul 14, 2020](/content/2020/07/14/README.md)

### Logging / Third-party APIs

*   ⭐ [log4cl (⭐97)](https://github.com/sharplispers/log4cl/) - Logging framework modelled after Log4J. [Apache2.0](https://directory.fsf.org/wiki/License:Apache2.0). Advanced integration with Slime.
    *   [log4cl-json (⭐3)](https://github.com/40ants/log4cl-json) - JSON appender extension. [BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).

## [Jul 10, 2020](/content/2020/07/10/README.md)

### Graph databases

*   [vivace-graph (⭐202)](https://github.com/kraison/vivace-graph-v3) - graph database & Prolog implementation. Takes design inspiration from CouchDB, neo4j and AllegroGraph. It implements an ACID-compliant object graph model with user-defined indexes and map-reduce views. It also implements a master / slave replication scheme for redundancy and horizontal read scaling. Querying the graph is accomplished via a number of Lisp methods or via a Prolog-like query language. [MIT](https://opensource.org/licenses/MIT).
    *   "I have used Vivace Graph as an online catalog for millions of products, as the back end for a complex, adaptable VoIP-based IVR, as well as data store for several complex big data analysis systems, and finally as the engine for two recommender systems." (issue #23)
    *   "Why is vivace graph so fast? I have been comparing it with SQL-based approach and Neo4j, and vivace graph is much, much faster."

### Plotting / Third-party APIs

*   [kai](https://github.com/komi1230/kai) - A high-level plotter library for Common Lisp. A wrapper around the [Plotly](https://plotly.com/javascript/) JS library. [MIT](https://opensource.org/licenses/MIT).
*   [cl-spark (⭐98)](https://github.com/tkych/cl-spark) - sparkline strings for the console: `(spark '(1 1 2 3 5 8))` => "▁▁▂▃▅▇". [MIT](https://opensource.org/licenses/MIT).

## [Jul 02, 2020](/content/2020/07/02/README.md)

### CLOS extensions

*   [dynamic-mixins (⭐32)](https://github.com/rpav/dynamic-mixins) - simple, dynamic class combination. [BSD\_2Clause](https://directory.fsf.org/wiki/License:BSD_2Clause).

## [Jun 30, 2020](/content/2020/06/30/README.md)

### Geany (experimental) / Third-party APIs

*   [Geany-lisp (⭐15)](https://github.com/jasom/geany-lisp) is an experimental lisp mode for the [Geany](https://geany.org/) editor.

## [Jun 24, 2020](/content/2020/06/24/README.md)

### Intermediate

*   [Lisp Tips (⭐139)](https://github.com/lisp-tips/lisp-tips/issues/) - A blog with useful tips and tricks.
*   [Lisp project of the day](http://40ants.com/lisp-project-of-the-day/) - A blog showcasing many Lisp libraries.

## [May 10, 2020](/content/2020/05/10/README.md)

### Beginner

*   [Lisp Koans (⭐3.2k)](https://github.com/google/lisp-koans) - The project guides the learner progressively through many Common Lisp language features.

## [May 06, 2020](/content/2020/05/06/README.md)

### C, C++

*   [cl-dbi (⭐233)](https://github.com/fukamachi/cl-dbi) - A database-independent interface for Common Lisp. [LLGPL](http://opensource.franz.com/preamble.html).

### CLOS extensions

*   [fast-generic-functions (⭐114)](https://github.com/marcoheisig/fast-generic-functions) - Seal your generic functions for an extra boost in performance. [MIT](https://opensource.org/licenses/MIT).

### Macro helpers / Third-party APIs

*   [trivial-with-current-source-from (⭐41)](https://github.com/scymtym/trivial-with-current-source-form/) - Helps macro writers produce better errors for macro users. [GPL3](http://www.gnu.org/copyleft/gpl.html).

## [Apr 30, 2020](/content/2020/04/30/README.md)

### Migration tools

*   [cl-migratum (⭐54)](https://github.com/dnaeon/cl-migratum) - a system which provides facilities for performing database schema migrations, designed to work with various databases. [BSD\_3Clause](https://directory.fsf.org/wiki/License:BSD_3Clause).
*   [postmodern-passenger-pigeon (⭐11)](https://github.com/fisxoj/postmodern-passenger-pigeon/) - a migration manager for postmodern. No licence specified.

### Web frameworks / Clack plugins

*   [cl-rest-server (⭐71)](https://github.com/mmontone/cl-rest-server) - a library for writing REST web APIs. Features validation with schemas, annotations for logging, caching, permissions or authentication, documentation via Swagger, etc. [MIT](https://opensource.org/licenses/MIT).

### Others / OpenAPI, OData, OpenRPC

*   [cl-odata-client (⭐6)](https://github.com/copyleft/cl-odata-client) - Common Lisp client library for accessing [OData services](https://www.odata.org). [MIT](https://opensource.org/licenses/MIT).

## [Apr 21, 2020](/content/2020/04/21/README.md)

### Job processing / Third-party APIs

*   [SBCL's timers](http://www.sbcl.org/manual/#Timers), system-wide event schedulers.

## [Apr 14, 2020](/content/2020/04/14/README.md)

### HTML generators and templates / Isomorphic web frameworks

*   [TEN (⭐39)](https://github.com/mmontone/ten) - the completness of Djula with the full usability of Common Lisp code in templates. [MIT](https://opensource.org/licenses/MIT).

### Readline, ncurses and other graphical TUI helpers / Third-party APIs

*   [replic (⭐39)](https://github.com/vindarel/replic/) - helpers to turn existing code into a readline application, with a focus on defining the completion of the commands' arguments. Also comes as a ready to use executable, that transforms a user's lispy init file into readline commands. [MIT](https://opensource.org/licenses/MIT).
*   [cl-ansi-term (⭐33)](https://github.com/vindarel/cl-ansi-term) - print
    colorized text, horizontal lines, progress bars, (un)ordered lists
    and tables on ANSI-compliant terminals. [GPL3](http://www.gnu.org/copyleft/gpl.html).

### Other scripting utilities / Third-party APIs

*   [clawk (⭐59)](https://github.com/sharplispers/clawk) - an AWK implementation embedded into Common Lisp, to search files for lines and perform specified actions on its fields. BSD-style.

### Date and time / Third-party APIs

*   [periods (⭐35)](https://github.com/jwiegley/periods) - manipulating date/time objects at a higher level. With series-compatible data structure. [BSD\_3Clause](https://directory.fsf.org/wiki/License:BSD_3Clause).
    *   with [some documentation](https://lisp-maintainers.github.io/periods/)

## [Mar 17, 2020](/content/2020/03/17/README.md)

### Erlang

*   [CLERIC (⭐35)](https://github.com/flambard/CLERIC) - a Common Lisp Erlang Interface. An implementation of the Erlang distribution protocol, comparable with erl\_interface and jinterface. [MIT](https://opensource.org/licenses/MIT).

### Developer utilities / Third-party APIs

*   [GTFL](http://www.martin-loetzsch.de/gtfl/) - A graphical terminal for Lisp, meant for Lisp programmers who want to debug or visualize their own algorithms. A graphical trace in the browser. BSD-style.

## [Mar 10, 2020](/content/2020/03/10/README.md)

### Vim & Neovim / Third-party APIs

*   [Vlime (⭐490)](https://github.com/vlime/vlime) - VLIME: Vim plus Lisp Is Mostly Evil. A Common Lisp dev environment for Vim (and Neovim). [MIT](https://opensource.org/licenses/MIT).

## [Mar 05, 2020](/content/2020/03/05/README.md)

### Deployment / Isomorphic web frameworks

*   [s2i-lisp (⭐30)](https://github.com/container-lisp/s2i-lisp) - Source-to-Image builder image based on CentOS or alternatively RHEL7 for building Common LISP images for OpenShift (and also Docker). It features an up-to-date SBCL with Quicklisp installation, SLIME or SLY integration and allows customization via environment variables. [Apache2](https://directory.fsf.org/wiki/License:Apache2.0)

### Others / Third-party APIs

*   [Petalisp (⭐519)](https://github.com/marcoheisig/Petalisp) - an attempt to
    generate high performance code for parallel computers by
    JIT-compiling array definitions. It works on a more
    fundamental level than NumPy, by providing even more powerful
    N-dimensional arrays, but just a few building blocks for working on
    them. [AGPL-3.0](https://directory.fsf.org/wiki/License:AGPL-3.0).

### Matrix libraries / Third-party APIs

*   [clem (⭐39)](https://github.com/slyrus/clem) - a matrix library. [BSD\_2Clause](https://directory.fsf.org/wiki/License:BSD_2Clause).

### REPLs / Third-party APIs

*   [magic-ed (⭐27)](https://github.com/sanel/magic-ed) - a tiny editing facility, where you can directly load, edit, manipulate and evaluate file or file content from the REPL, when going to a full IDE is too much. [MIT](https://opensource.org/licenses/MIT).

### Developer utilities / Third-party APIs

*   [supertrace (⭐33)](https://github.com/fukamachi/supertrace) - Superior Common Lisp `trace` functionality for debugging/profiling. Trace many functions at once, use before and after hooks. [BSD\_2Clause](https://directory.fsf.org/wiki/License:BSD_2Clause).

### Security / Third-party APIs

*   [cl-isolated (⭐46)](https://github.com/kanru/cl-isolated) - A restricted environment for Common Lisp code evaluation [AGPL-3.0](https://directory.fsf.org/wiki/License:AGPL-3.0).

## [Feb 19, 2020](/content/2020/02/19/README.md)

### Monitoring / Hosting platforms

*   [cl-sentry-client (⭐24)](https://github.com/mmontone/cl-sentry-client) - a Sentry client for Common Lisp, the cloud-based error monitoring system. [MIT](https://opensource.org/licenses/MIT).
    *   based on dexador for HTTP communication and swank for stack traces. It also features an async HTTP client via the simple-tasks library.

## [Feb 15, 2020](/content/2020/02/15/README.md)

### Emacs Lisp

*   [cl-jpeg (⭐25)](https://github.com/sharplispers/cl-jpeg) - Baseline JPEG encoder and decoder library. [3-clause BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).

### Developer utilities / Third-party APIs

*   [flight-recorder (⭐17)](https://github.com/vseloved/flight-recorder) - a robust REPL history facility.
*   [cl-flamegraph (⭐82)](https://github.com/40ants/cl-flamegraph) - A wrapper around SBCL's statistical profiler, to generate FlameGraph charts for Common Lisp programs. [BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).

## [Feb 11, 2020](/content/2020/02/11/README.md)

### C, C++

*   [Software-Evolution-Library (⭐205)](https://github.com/GrammaTech/sel) - The SEL enables the programmatic modification and evaluation of software (C/C++ support using Clang, compiled assembler, and linked ELF binaries). [GPL3](http://www.gnu.org/copyleft/gpl.html).

### C

*   [cl-bindgen (⭐40)](https://github.com/sdilts/cl-bindgen) - A command line tool and library for creating Common Lisp language bindings from C header files. [MIT](https://opensource.org/licenses/MIT).

## [Feb 05, 2020](/content/2020/02/05/README.md)

### YAML

*   [cl-competitive (⭐194)](https://github.com/privet-kitty/cl-competitive) - Common Lisp algorithms collection for competitive programming. Public domain, CCO or MIT.

### Readline, ncurses and other graphical TUI helpers / Third-party APIs

*   [Linedit](https://common-lisp.net/project/linedit) - Readline-style
    library that provides customizable line-editing
    features. [MIT-style](https://common-lisp.net/project/linedit/license.html).

### Developer utilities / Third-party APIs

*   [tracer (⭐56)](https://github.com/TeMPOraL/tracer) - tracing profiler for Common Lisp, with output suitable for display in Chrome’s/Chromium’s Tracing Viewer. [MIT](https://opensource.org/licenses/MIT).

## [Feb 03, 2020](/content/2020/02/03/README.md)

### Typing

*   [defstar](https://bitbucket.org/eeeickythump/defstar/src/master/) - a collection of macros for easy inclusion of type declarations for arguments in lambda lists. [GNU GPL3](http://www.gnu.org/copyleft/gpl.html)

### Others / Third-party APIs

*   [array-operations (⭐45)](https://github.com/bendudson/array-operations) - a collection of functions and macros for manipulating Common Lisp arrays and performing numerical calculations with them. [MIT](https://opensource.org/licenses/MIT).
*   [cl-geometry (⭐51)](https://github.com/Ramarren/cl-geometry/) - a system for two dimensional computational geometry for Common Lisp. [MIT](https://opensource.org/licenses/MIT).

## [Jan 24, 2020](/content/2020/01/24/README.md)

### C

*   [cl-gobject-introspection (⭐54)](https://github.com/andy128k/cl-gobject-introspection) - [Gobject Introspection](https://gi.readthedocs.io/en/latest/) FFI. Automatic bindings to call into the C library. [BSD](https://directory.fsf.org/wiki/License:BSD_3Clause). Generate a lisp interface with [gir2cl (⭐8)](https://github.com/kat-co/gir2cl). [LGPL3](https://www.gnu.org/licenses/lgpl-3.0.en.html).

## [Jan 06, 2020](/content/2020/01/06/README.md)

### YAML

*   [base-lisp-image (⭐42)](https://github.com/40ants/base-lisp-image) - base
    Docker image for Common Lisp projects with SBCL or CCL and the latest
    ASDF, Qlot and Roswell.

### Online editors / Third-party APIs

*   [Judge0 IDE](https://ide.judge0.com/?lUpj) is an online editor which supports Common Lisp (SBCL). [MIT](https://opensource.org/licenses/MIT).

## [Jan 02, 2020](/content/2020/01/02/README.md)

### YAML

*   [hash-set (⭐19)](https://github.com/samebchase/hash-set/) - a convenience library implementing hash sets on top of CL hash tables [The Unlicense](http://unlicense.org/)

## [Dec 14, 2019](/content/2019/12/14/README.md)

### Emacs Lisp

*   [IUP (⭐155)](https://github.com/lispnik/iup/) - CFFI bindings to the [IUP](https://www.tecgraf.puc-rio.br/iup/) Portable User Interface library (pre-ALPHA).
    *   IUP is cross-platform (Windows, macOS, GNU/Linux, with new Android, iOs, Cocoa and Web Assembly drivers), has many widgets, has a small api and is actively developed.
    *   has a web view.

## [Dec 13, 2019](/content/2019/12/13/README.md)

### Tree-sitter grammars

*   [rutils (⭐271)](https://github.com/vseloved/rutils) - radical yet reasonable syntactic utilities for Common Lisp. [MIT](https://opensource.org/licenses/MIT).

## [Nov 26, 2019](/content/2019/11/26/README.md)

### C, C++

*   [cl-yesql (⭐73)](https://github.com/ruricolist/cl-yesql) - SQL statements live in their own files, in SQL syntax, and are imported into Lisp as functions. You are not limited to the features a DSL supports. Based on Clojure's Yesql. [MIT](https://opensource.org/licenses/MIT).

## [Nov 19, 2019](/content/2019/11/19/README.md)

### YAML

*   👍 [str (⭐340)](https://github.com/vindarel/cl-str) - a modern, simple and consistent string manipulation library. [MIT](https://opensource.org/licenses/MIT).
*   [listopia (⭐34)](https://github.com/Dimercel/listopia) - a list manipulation library inspired by Haskell's Data.List. [LLGPL](http://opensource.franz.com/preamble.html).
*   [modf (⭐72)](https://github.com/smithzvk/modf) - a setf-like macro for functional programming.
*   👍 [access (⭐91)](https://github.com/AccelerationNet/access/) - Consistent and nested access to most common data structures. [BSD\_3Clause](https://directory.fsf.org/wiki/License:BSD_3Clause).

### Tree-sitter grammars

*   [generic-cl (⭐166)](https://github.com/alex-gutev/generic-cl/) - Generic function interface to standard Common Lisp functions (equality, comparison, arithmetic, objects, iterator, sequences,…). [MIT](https://opensource.org/licenses/MIT).
    *   see also the more lightweight [equals (⭐9)](https://github.com/karlosz/equals/) [MIT](https://opensource.org/licenses/MIT).

### Changing the syntax

*   [cl-annot (⭐131)](https://github.com/m2ym/cl-annot) - Python-like annotations for Common Lisp. [LLGPL](http://opensource.franz.com/preamble.html).
    *   [cl-annot-revisit (⭐8)](https://github.com/y2q-actionman/cl-annot-revisit/) -  re-implementation of cl-annot. WTFPL.
*   [cl-reader (⭐14)](https://github.com/digikar99/reader) - A utility library intended at providing reader macros for lambdas, mapping, accessors, hash-tables and hash-sets. [MIT](https://opensource.org/licenses/MIT).

## [Nov 12, 2019](/content/2019/11/12/README.md)

### Community

*   [Planet Lisp](http://planet.lisp.org/) - A meta blog that collects the contents of various Lisp-related blogs.

## [Nov 03, 2019](/content/2019/11/03/README.md)

### CLOS extensions

*   [filtered-functions](https://github.com/pcostanza/filtered-functions) - enable the use of arbitrary predicates for selecting and applying methods. [MIT](https://opensource.org/licenses/MIT).

## [Oct 18, 2019](/content/2019/10/18/README.md)

### Persistent object databases

*   [cl-prevalence](https://common-lisp.net/project/cl-prevalence/) - in-memory database system. Implementation of Object Prevalence, in which business objects are kept live in memory and transactions are journaled for system recovery. [github fork (⭐34)](https://github.com/40ants/cl-prevalence). [LLGPL](http://opensource.franz.com/preamble.html).
    *   See also [cl-prevalence-multimaster (⭐5)](https://github.com/40ants/cl-prevalence-multimaster), to syncronize multiple cl-prevalence systems state.

### HTTP clients

*   [fast-http (⭐363)](https://github.com/fukamachi/fast-http) - A fast HTTP request/response parser for Common Lisp. [MIT](https://opensource.org/licenses/MIT).

### HTTP Servers

*   [cl-http2-protocol (⭐106)](https://github.com/akamai/cl-http2-protocol) (*archived*) - a pure Common Lisp transport agnostic implementation of the HTTP/2 protocol at draft-14. [MIT](https://opensource.org/licenses/MIT).

### HTTP Servers / Hunchentoot plugins

*   [hunchentoot-cgi (⭐6)](https://github.com/slyrus/hunchentoot-cgi) - a library for executing CGI scripts from the hunchentoot webserver. [BSD](https://opensource.org/licenses/bsd-license.php).
*   [hunchentoot-multi-acceptor (⭐8)](https://github.com/moderninterpreters/hunchentoot-multi-acceptor/) - Route multiple domains (virtual hosts) on a single hunchentoot acceptor using a single port. [Apache2.0](https://directory.fsf.org/wiki/License:Apache2.0).

### Javascript / Isomorphic web frameworks

*   ⭐ [Parenscript](https://common-lisp.net/project/parenscript/) - A translator from Common Lisp to Javascript. [3-clause BSD](https://directory.fsf.org/wiki/License:BSD_3Clause). See [Trident-mode (⭐79)](https://github.com/johnmastro/trident-mode.el), an Emacs mode that provides live interaction with the browser.[unlicence](http://unlicense.org/).
    *   [paren6 (⭐34)](https://github.com/BnMcGn/paren6/) - a set of ES6 macros for Parenscript.
    *   [paren-async (⭐9)](https://github.com/Junker/paren-async) async/await for Parenscript.
    *   [paren-jquery (⭐5)](https://github.com/Junker/paren-jquery) - Jquery-style macros for Parenscript. MIT.
    *   example: [ParenScript + Mithril demo](https://mmontone.codeberg.page/lisp-pwa/#!/home) for Progressive Web Apps (PWA) \[2025].
    *   example: [Building a Freecell game with ParenScript and Preact](https://nickfa.ro/wiki/Building_with_Parenscript_and_Preact) \[2024].

### Others / Third-party APIs

*   [avm (⭐54)](https://github.com/takagi/avm) - Efficient and expressive arrayed vector math library with multi-threading and CUDA support. [MIT](https://opensource.org/licenses/MIT).

### Utils / Third-party APIs

*   [cl-coroutine (⭐70)](https://github.com/takagi/cl-coroutine) - a coroutine library. It uses the CL-CONT continuations library in its implementation. [MIT](https://opensource.org/licenses/MIT).

### Actors pattern / Third-party APIs

*   [Actors (⭐13)](https://github.com/aarvid/Actors) package for LispWorks ([announce](https://www.reddit.com/r/Common_Lisp/comments/77vsft/david_mcclains_actors_package_for_lispworks/)) [MIT](https://opensource.org/licenses/MIT).

## [Oct 11, 2019](/content/2019/10/11/README.md)

### Javascript / Isomorphic web frameworks

*   [remote-js (⭐35)](https://github.com/ceramic/remote-js) - send JavaScript from Common Lisp to a browser. [MIT](https://opensource.org/licenses/MIT).

## [Sep 29, 2019](/content/2019/09/29/README.md)

### Interfaces to other package managers

*   [dh-quicklisp-buildapp (⭐7)](https://github.com/ralt/dh-quicklisp-buildapp) - debhelper utility to let you compile your quicklisp-based Common Lisp code into a buildapp binary in a .deb with almost no effort. [MIT](https://opensource.org/licenses/MIT).

## [Sep 17, 2019](/content/2019/09/17/README.md)

### Function extensions

*   [cl-hooks (⭐18)](https://github.com/scymtym/architecture.hooks/) - Hooks extension point mechanism (as known, e.g., from GNU Emacs). LGPL.
*   [method-hooks](https://gitlab.com/Gnuxie/method-hooks) - When CLOS method combination allow only one hook per method, this library allows an arbitrary number of them. Mozilla Public Licence.

### Typing

*   👍 [trivial-types (⭐70)](https://github.com/m2ym/trivial-types) - provides missing but important type definitions such as `proper-list`, `association-list`, `property-list` and `tuple`. [LLGPL](http://opensource.franz.com/preamble.html).

## [Aug 25, 2019](/content/2019/08/25/README.md)

### CLOS extensions

*   [inlined-generic-function (⭐108)](https://github.com/guicho271828/inlined-generic-function) -
    Bringing the speed of Static Dispatch to CLOS. [LLGPL](http://opensource.franz.com/preamble.html).
*   [static-dispatch (⭐83)](https://github.com/alex-gutev/static-dispatch) - allows standard generic function dispatch to be performed statically (at compile time) rather than dynamically (runtime). This is similar to what is known as "overloading" in languages such as C++ and Java. [MIT](https://opensource.org/licenses/MIT).

### Configuration / Third-party APIs

*   [chameleon (⭐20)](https://github.com/sheepduke/chameleon/) - a configuration management library shipped with profile support. [MIT](https://opensource.org/licenses/MIT).

### Logging / Third-party APIs

*   [a-cl-logger (⭐15)](https://github.com/AccelerationNet/a-cl-logger) - Logging library providing context sensitive logging of more than just strings to more than just local files or output streams. Features logstash support, json support, logger hierarchies, context sensitive logging, objects printed as an inspectable presentation,…

## [Aug 23, 2019](/content/2019/08/23/README.md)

### Others / Third-party APIs

*   [linear-programming](https://neil-lindquist.github.io/linear-programming/) – a library for solving linear programming problems. [MIT](https://opensource.org/licenses/MIT).

## [Aug 22, 2019](/content/2019/08/22/README.md)

### Reference

*   [Common Lisp Standard Draft (pdf)](https://franz.com/support/documentation/cl-ansi-standard-draft-w-sidebar.pdf) - The standard draft of the Common Lisp specifications, in a well formatted PDF with a sidebar.
    *   also [dpans2texi (⭐8)](https://github.com/mmontone/dpans2texi/releases/) - the standard draft converted to Texinfo and published as a well formatted PDF.
    *   which can be read online: <https://mmontone.github.io/dpans2texi/>

### Other / Third-party APIs

*   [trivial-utf8](https://common-lisp.net/project/trivial-utf-8/) - A small library for doing UTF-8-based I/O. BSD.

## [Aug 10, 2019](/content/2019/08/10/README.md)

### Deployment / Hosting platforms

*   [Heliohost](https://www.heliohost.org/) for a free hosting solution.

## [Aug 06, 2019](/content/2019/08/06/README.md)

### Proprietary

*   [LispWorks](http://www.lispworks.com/) - an integrated cross-platform development tool for Common Lisp.
    *   reputed features include: the CAPI cross-platform and native GUI toolkit, the LispWorks IDE, the mobile platforme runtime (iOs, Android), its Java interface, the tree shaker to build lighter binaries, its KnowledgeWorks system for "rule-based, object-oriented, logical, functional and database programming", and more.
    *   has a free edition, with limitations (heap size limit, time limit).

## [Jul 30, 2019](/content/2019/07/30/README.md)

### Utils / Third-party APIs

*   [swank-crew (⭐52)](https://github.com/brown/swank-crew) - distributed computation framework implemented using Swank Client. [BSD\_3Clause](https://directory.fsf.org/wiki/License:BSD_3Clause).

## [Jul 20, 2019](/content/2019/07/20/README.md)

### Lambda shorthands

*   [cl-punch (⭐26)](https://github.com/windymelt/cl-punch/) - Scala-like anonymous lambda literals. `(mapcar ^(* 2 _) '(1 2 3 4 5))`. [MIT](https://opensource.org/licenses/MIT).

## [Jul 10, 2019](/content/2019/07/10/README.md)

### Data validation / Third-party APIs

*   [sanity-clause (⭐53)](https://github.com/fisxoj/sanity-clause) - a data serialization/contract library for Common Lisp. Schemas can be property lists or class-based, allowing to check slots' types during `make-instance`. [LLGPL](http://opensource.franz.com/preamble.html).

## [Jul 08, 2019](/content/2019/07/08/README.md)

### CLOS extensions

*   [specialization-store (⭐31)](https://github.com/markcox80/specialization-store/) - generic functions based on types. Simplified BSD License variant.

## [Jul 07, 2019](/content/2019/07/07/README.md)

### Community

*   [Lisp Discord Server](https://discord.gg/hhk46CE)

## [Jun 22, 2019](/content/2019/06/22/README.md)

### .Net Core

*   [Bike (⭐159)](https://github.com/Lovesan/bike) - a cross-platform .Net Core interface. [MIT](https://opensource.org/licenses/MIT).

## [Jun 21, 2019](/content/2019/06/21/README.md)

### Natural Language Processing

*   [babel2 (⭐7)](https://github.com/lucas8/Babel2/) - A Fluid Construction Grammar implementation, computational framework, and unification-based grammar formalism [Apache2.0](https://directory.fsf.org/wiki/License:Apache2.0).

### Other scripting utilities / Third-party APIs

*   [WCL (⭐84)](https://github.com/wadehennessey/wcl) \[stalled] - allow hundreds of Lisp
    applications to be realistically available at once, while allowing
    several of them to run concurrently.  WCL accomplishes this by
    providing Common Lisp as a Unix shared library that can be linked with
    Lisp and C code to produce efficient applications.  For example, the
    executable for a Lisp version of the canonical `Hello World!`
    program requires only 20k bytes on 32 bit x86 Linux.  WCL also
    supports a full development environment, including dynamic file
    loading and debugging.  A modified version of GDB is used to debug WCL
    programs, providing support for mixed language debugging.
    *   a [paper](https://dl.acm.org/doi/abs/10.1145/141478.141560): "Delivering efficient Common Lisp applications under Unix".

## [Jun 18, 2019](/content/2019/06/18/README.md)

### Developer utilities / Third-party APIs

*   [repl-utilities (⭐50)](https://github.com/m-n/repl-utilities) - Ease
    common tasks at the REPL (print documentation, print external symbols,
    call hooks when loading a package,…). [BSD\_2Clause](https://directory.fsf.org/wiki/License:BSD_2Clause).

## [May 23, 2019](/content/2019/05/23/README.md)

### Python

*   [cl4py (⭐108)](https://github.com/marcoheisig/cl4py) - The library cl4py (pronounce as clappy) allows Python programs to call Common Lisp libraries. [MIT](https://opensource.org/licenses/MIT).
*   [py4cl (⭐261)](https://github.com/bendudson/py4cl) - A library that allows Common Lisp code to access Python libraries. It is basically the inverse of cl4py. [MIT](https://opensource.org/licenses/MIT).
    *   its fork [py4cl2 (⭐57)](https://github.com/digikar99/py4cl2), at first less stable, now more developped and faster.
    *   [py4cl2-cffi (⭐58)](https://github.com/digikar99/py4cl2-cffi) - CFFI based alternative to py4cl2.
        *   "When capable, the CFFI approach can be a 50 times faster than py4cl2."
*   [cl-python (⭐393)](https://github.com/metawilm/cl-python) - an implementation of Python in Common Lisp. [LLGPL](http://opensource.franz.com/preamble.html), not under active development.

## [May 22, 2019](/content/2019/05/22/README.md)

### Utils / Third-party APIs

*   [cl-gearman (⭐22)](https://github.com/taksatou/cl-gearman) - a library for the [Gearman (⭐764)](https://github.com/gearman/gearmand/) distributed job system. [LLGPL](http://opensource.franz.com/preamble.html).

## [May 16, 2019](/content/2019/05/16/README.md)

### Emacs Lisp

*   [bodge-nuklear (⭐70)](https://github.com/borodust/bodge-nuklear) - Wrapper over the [Nuklear (⭐12k)](https://github.com/Immediate-Mode-UI/Nuklear) immediate mode GUI library. [MIT](https://opensource.org/licenses/MIT).

### Others / Third-party APIs

*   [cl-ana (⭐204)](https://github.com/ghollisjr/cl-ana) - Common Lisp data analysis library with emphasis on modularity and conceptual clarity. It aims to be a general purpose framework for analyzing small and large scale datasets, including binned data analysis and visualization. [GNU GPL3](http://www.gnu.org/copyleft/gpl.html).

## [May 15, 2019](/content/2019/05/15/README.md)

### Others / Third-party APIs

*   [numcl (⭐664)](https://github.com/numcl/numcl) - Numpy clone in Common Lisp. [LGPL3](https://www.gnu.org/licenses/lgpl-3.0.en.html).

## [Apr 17, 2019](/content/2019/04/17/README.md)

### CSV

*   [auto-text (⭐11)](https://github.com/defunkydrummer/auto-text) - automatic (encoding, end of line, column width, csv delimiter etc) detection for text files. [MIT](https://opensource.org/licenses/MIT). See also [inquisitor (⭐34)](https://github.com/t-sin/inquisitor) for detection of asian and far eastern languages.

## [Apr 08, 2019](/content/2019/04/08/README.md)

### Atom, Pulsar / Third-party APIs

*   [SLIMA (⭐64)](https://github.com/neil-lindquist/slima) allows you to
    interactively develop Common Lisp code, turning Atom (or now Pulsar) into a
    pretty good, and actively developped, Lisp IDE. [MIT](https://opensource.org/licenses/MIT).
    *   *notice: at the time of writing, SLIMA is a bit lagging behind Slime and Swank's latest changes. It works for us with [Slime 2.27 (⭐2.1k)](https://github.com/slime/slime/releases/tag/v2.27). Tested on SBCL 2.5.8 and SBCL 2.1.11.debian.*

## [Mar 13, 2019](/content/2019/03/13/README.md)

### Utils / Third-party APIs

*   [trivial-monitored-thread](https://gitlab.com/ediethelm/trivial-monitored-thread) -
    a Common Lisp library offering a way of spawning threads and being
    informed when one any of them crash and die. [MIT](https://opensource.org/licenses/MIT).

## [Mar 01, 2019](/content/2019/03/01/README.md)

### Showcase

*   [Ultralisp](http://ultralisp.org/) - A Quicklisp distribution which updates every 5 minutes and to which one can add his project in one click. [BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).

### Deployment / Isomorphic web frameworks

*   [cl-aws-runtime-test (⭐39)](https://github.com/y2q-actionman/cl-aws-custom-runtime-test) - An example of using Common Lisp (SBCL) as a custom runtime on AWS lambda. WTFPL.

## [Feb 26, 2019](/content/2019/02/26/README.md)

### Emacs Lisp

*   [eql, eql5, eql5-android](https://gitlab.com/eql) - Embedded Qt4 and Qt5 Lisp, embedded in ECL, embeddable in Qt. Port of EQL5 to the Android platform. [MIT](https://opensource.org/licenses/MIT).
    *   [EQL5 on the Android store](https://play.google.com/store/apps/details?id=org.eql5.android.repl\&pcampaignid=web_share)

## [Feb 20, 2019](/content/2019/02/20/README.md)

### YAML

*   [cl-data-structures (⭐51)](https://github.com/sirherrbatka/cl-data-structures) - a portable collection of data structures (mutable and immutable) and streaming algorithms (aggregations, group-by and so on, mainly dicts and sequences, with some statistical functions). [BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).
    *   sequences, sets, queues, dictionaries

## [Feb 16, 2019](/content/2019/02/16/README.md)

### PDF / Third-party APIs

*   [cl-typesetting (⭐78)](https://github.com/mbattyani/cl-typesetting) and [cl-pdf (⭐129)](https://github.com/mbattyani/cl-pdf) - cross-platform Common Lisp libraries for generating PDF files. [FreeBSD](https://directory.fsf.org/wiki?title=License:FreeBSD).

## [Jan 30, 2019](/content/2019/01/30/README.md)

### YAML

*   [cl-ctrie (⭐122)](https://github.com/danlentz/cl-ctrie) -
    lock-free, concurrent, key/value index with efficient memory-mapped persistence and fast transient storage models. [MIT](https://opensource.org/licenses/MIT).

### Javascript / Isomorphic web frameworks

*   [trident-mode (⭐79)](https://github.com/johnmastro/trident-mode.el), an Emacs minor mode for live Parenscript interaction.

### Monitoring / Hosting platforms

*   [prometheus.cl (⭐91)](https://github.com/deadtrickster/prometheus.cl) - Prometheus.io client. Grafana dashboard for SBCL and Hunchentoot metrics (memory, threads, requests per second,…). [MIT](https://opensource.org/licenses/MIT).
    *   [prometheus-g (⭐7)](https://github.com/40ants/prometheus-gc) - Extension for prometheus.cl which collects metrics about garbage collector state.

## [Jan 15, 2019](/content/2019/01/15/README.md)

### Date and time / Third-party APIs

*   [iso-8601-date](https://gitlab.com/DataLinkDroid/iso-8601-date) - Miscellaneous date routines in Common Lisp, based around the ISO 8601 string representation. [LLGPL](http://opensource.franz.com/preamble.html).

## [Dec 21, 2018](/content/2018/12/21/README.md)

### Vim & Neovim / Third-party APIs

*   [quicklisp.nvim](https://gitlab.com/HiPhish/quicklisp.nvim) - A Quicklisp frontend for Neovim.

## [Dec 20, 2018](/content/2018/12/20/README.md)

### Lambda shorthands

*   [fn (⭐27)](https://github.com/cbaggers/fn) - a couple of lambda shorthand macros. `(fn* (+ _ _))  -->  (lambda (_) (+ _ _))`. Public domain.

### HTTP clients

*   [Carrier (⭐44)](https://github.com/orthecreedence/carrier) - A lightweight, async HTTP client built on top of cl-async and fast-http. [MIT](https://opensource.org/licenses/MIT).

### Others / Third-party APIs

*   [Xecto (⭐47)](https://github.com/pkhuong/Xecto) - A library for regular array parallelism. [3-clause BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).

### Event processing / Third-party APIs

*   [event-glue (⭐22)](https://github.com/orthecreedence/event-glue) - simple eventing abstraction. No dependencies. It can be used anywhere you need a generic event handling system. [MIT](https://opensource.org/licenses/MIT).

## [Dec 18, 2018](/content/2018/12/18/README.md)

### Eclipse / Third-party APIs

*   [Dandelion (⭐37)](https://github.com/Ragnaroek/dandelion) - a Common Lisp plugin for the Eclipse IDE.

## [Dec 13, 2018](/content/2018/12/13/README.md)

### Vim & Neovim / Third-party APIs

*   [Slimv\_box (⭐15)](https://github.com/justin2004/slimv_box) - slimv in a Docker container.

## [Nov 14, 2018](/content/2018/11/14/README.md)

### Community

*   [/r/Common\_Lisp](https://www.reddit.com/r/Common_Lisp/) - subreddit about Common Lisp
*   [common-lisp.net](https://common-lisp.net)

### Showcase

*   [lisp-lang.org](https://lisp-lang.org/)

## [Nov 08, 2018](/content/2018/11/08/README.md)

### HTTP Servers / Clack plugins

*   [clack-static-asset-middleware (⭐1)](https://github.com/fisxoj/clack-static-asset-middleware) - a cache-busting static asset middleware for the clack. [MIT](https://opensource.org/licenses/MIT).

## [Oct 30, 2018](/content/2018/10/30/README.md)

### C, C++

*   [cl-sqlite (⭐84)](https://github.com/dmitryvk/cl-sqlite) - Bindings for SQLite. Public domain.
    *   see also: [inquisito (⭐9)](https://github.com/quasi/inquisitio) - a fork that supports the [sqlite-vec (⭐8.3k)](https://github.com/asg017/sqlite-vec) extension.

### Key-value databases

*   [cl-redis (⭐195)](https://github.com/vseloved/cl-redis) - Redis client. [Expat](https://directory.fsf.org/wiki/License:Expat).

### Other DB wrappers

*   [cl-memcached (⭐25)](https://github.com/quasi/cl-memcached) - Fast, thread-safe interface to the Memcached object caching system. [Expat](https://directory.fsf.org/wiki/License:Expat).
*   [cl-disque (⭐13)](https://github.com/CodyReichert/cl-disque) - Disque client. [3-clause BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).
*   [cl-rethinkdb (⭐48)](https://github.com/orthecreedence/cl-rethinkdb) - RethinkDB client. [Expat](https://directory.fsf.org/wiki/License:Expat).

### Tools

*   ⭐ [pgloader (⭐6.6k)](https://github.com/dimitri/pgloader) - a data loading tool for PostgreSQL. [PostgreSQL Licence](https://www.postgresql.org/about/licence/).
    *   obligatory blog post: [Why is pgloader so much faster?](https://tapoueh.org/blog/2014/05/why-is-pgloader-so-much-faster/) (hint: it was re-written from Python to Common Lisp)

### C

*   👍[cl-autowrap (⭐239)](https://github.com/rpav/cl-autowrap) - Automatically parses header files into CFFI definitions. [FreeBSD](https://directory.fsf.org/wiki?title=License:FreeBSD).

### Emacs Lisp

*   [ftw (⭐71)](https://github.com/fjames86/ftw) - A Win32 GUI library. [MIT](https://opensource.org/licenses/MIT).

### Open-source

*   [ECL](https://common-lisp.net/project/ecl/) - Embeddable Common Lisp; compiles to C. [GNU LGPL2.1](http://www.gnu.org/licenses/old-licenses/lgpl-2.1.html).
    *   [cross compilation](https://ecl.common-lisp.dev/static/files/manual/current-manual/System-building.html#Cross-compilation)
        *   [blog report: porting Maxima to iOS](https://li-yiyang.github.io/lisp/imaxima/).
    *   WASM support in development ([NLNET grant in 2025](https://nlnet.nl/project/ECL/))
    *   [eclweb (⭐20)](https://github.com/chee/eclweb) is [a proof-of-concept REPL inside a browser](https://repl.chee.party/) using Web Assembly (WASM).
*   [CLASP (⭐2.8k)](https://github.com/drmeister/clasp) - a new Common Lisp implementation that seamlessly interoperates with C++ libraries and programs using LLVM for compilation to native code. This allows Clasp to take advantage of a vast array of preexisting libraries and programs, such as out of the scientific computing ecosystem. [LGPL2.1](http://www.gnu.org/licenses/old-licenses/lgpl-2.1.html) (and others).

### Proprietary

*   [Allegro CL](https://franz.com/products/allegro-common-lisp/) - provides the full ANSI Common Lisp standard with many extensions.
    *   reputed features include: the AllegroCache object persistence database system, the KnowledgeGraph system, its concurrent garbage collector, its web-based IDE, and more.
    *   has a free edition. It includes AllegroCache, with a size limit.
    *   might be pricy. Licensed developers get access to much of the source code. Franz Inc. also publishes [open-source libraries](https://github.com/franzinc) (often tied to AllegroCL).

### Showcase

*   [Roswell (⭐1.9k)](https://github.com/roswell/roswell) - a Lisp implementation installer, script launcher and more. [MIT](https://opensource.org/licenses/MIT).

### HTML generators and templates / Isomorphic web frameworks

*   👍 [spinneret (⭐419)](https://github.com/ruricolist/spinneret) - Common Lisp HTML5 generator. [Expat](https://directory.fsf.org/wiki/License:Expat).

### Utils / Third-party APIs

*   [lfarm (⭐111)](https://github.com/lmj/lfarm) - distributing work across machines (on top of lparallel and usocket). [BSD\_3Clause](https://directory.fsf.org/wiki/License:BSD_3Clause)

### Emacs / Third-party APIs

*   [Sly (⭐1.5k)](https://github.com/joaotavora/sly) - SLY is a fork of SLIME and contains multiple changes and new features, such as Sly stickers.
    *   *no C-c C-y shortcut aka slime-call-defun equivalent!*
*   [Portacle](https://shinmera.github.io/portacle/) - A portable and multiplatform Common Lisp environment: SBCL, Quicklisp, Emacs, Slime, Git.
    *   *warm: Portacle is now un-maintained and ships an old Emacs.*

### Configuration / Third-party APIs

*   👍 [py-configparser](https://common-lisp.net/project/py-configparser/) - reads and writes Python's ConfigParser-like configuration files. [MIT](https://opensource.org/licenses/MIT).

### Other / Third-party APIs

*   as such, the libraries we like best are marked with a 👍 (`1F44D`
    unicode character). See also the signs' explanation in the
    introduction.

## [Oct 28, 2018](/content/2018/10/28/README.md)

### Data validation / Third-party APIs

*   [clavier (⭐28)](https://github.com/mmontone/clavier) - General purpose validation library for Common Lisp. [MIT](https://opensource.org/licenses/MIT).

## [Oct 24, 2018](/content/2018/10/24/README.md)

### Non-deterministic, logic programming

*   [Screamer (⭐259)](https://github.com/nikodemus/screamer) - augment Common
    Lisp with practically all of the functionality of both Prolog and
    constraint logic programming
    languages. [Blog post](https://chriskohlhepp.wordpress.com/reasoning-systems/specification-driven-programming-in-common-lisp/)
    solving Project Euler puzzles. [MIT](https://opensource.org/licenses/MIT).
*   [Screamer+ (⭐6)](https://github.com/yakovzaytsev/screamer-plus) - increasing the expressiveness of SCREAMER. [MIT](https://opensource.org/licenses/MIT).

## [Oct 13, 2018](/content/2018/10/13/README.md)

### CSV

*   [cl-decimals (⭐25)](https://github.com/tlikonen/cl-decimals) - Decimal number parser and formatter. Public domain.

## [Oct 11, 2018](/content/2018/10/11/README.md)

### Showcase

*   [print-licenses (⭐23)](https://github.com/vindarel/print-licenses) - print licenses used by a project and its dependencies. [MIT](https://opensource.org/licenses/MIT).

## [Oct 10, 2018](/content/2018/10/10/README.md)

### YAML

*   👍 [cl-yaml](https://github.com/eudoxia0/cl-yaml.git) - a YAML parser and emitter built on top of libyaml. [MIT](https://opensource.org/licenses/MIT).
    *   an active fork: [cl-RemiYaml](https://nanako.mooo.com/fossil/cl-remiyaml/index) with a few fixes. Not a drop-in replacement.

## [Sep 28, 2018](/content/2018/09/28/README.md)

### Readline, ncurses and other graphical TUI helpers / Third-party APIs

*   [cl-progress-bar (⭐19)](https://github.com/sirherrbatka/cl-progress-bar/) - progress bars, just like in Quicklisp ! [MIT](https://opensource.org/licenses/MIT).
    *   and [progressons (⭐14)](https://github.com/vindarel/progressons), a progress bar on one line, for real an dumb terminals. MIT.

### Other / Third-party APIs

*   by default, add a library to the end of its section.
*   two libraries very similar in scope should be side by side, or in a
    section of their own.
*   do some curation based on your experience and the state of the
    library's documentation. We do *not* aim at listing every existing
    CL library (see Cliki for that) nor to list every
    "popular" library (see Quicklisp stats).

## [Aug 22, 2018](/content/2018/08/22/README.md)

### Reactive programming

*   [Cells (⭐222)](https://github.com/kennytilton/cells) - an implementation of the dataflow programming paradigm, reactive spreadsheet-like expressiveness for CLOS. Used to build an [algebra learning system](http://tiltontec.com/). With [documentation (⭐22)](https://github.com/stefano/cells-doc/). Lisp LGPL.

### Job processing / Third-party APIs

*   [clerk (⭐19)](https://github.com/tsikov/clerk) - run regular or one-time jobs at given intervals. [MIT](https://opensource.org/licenses/MIT).
    *   maintained on [lisp-maintainers/clerk (⭐13)](https://github.com/lisp-maintainers/clerk)

## [Aug 21, 2018](/content/2018/08/21/README.md)

### Contract programming

*   [quid-pro-quo (⭐103)](https://github.com/sellout/quid-pro-quo) - a contract
    programming library in the style of Eiffel’s Design by Contract ™. Public domain.

### Beginner

*   [Learn X in Y minutes - Where X = Common Lisp](https://learnxinyminutes.com/docs/common-lisp/) - Small Common Lisp tutorial covering the essentials.
*   [Successful Lisp](http://successful-lisp.blogspot.com/) - A good book for beginners with some programming background.

## [Aug 12, 2018](/content/2018/08/12/README.md)

### Emacs Lisp

*   [okra](https://www.common-lisp.net/project/okra/manual.html) - CFFI bindings to Ogre. Not available on Quicklisp. [3-clause BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).

## [Aug 07, 2018](/content/2018/08/07/README.md)

### Emacs Lisp

*   [CocoaInterface (⭐32)](https://github.com/plkrueger/CocoaInterface/) -
    Cocoa interface for Clozure Common Lisp. Build Cocoa user interface
    windows dynamically using Lisp code and bypass the typical Xcode
    processes. It has
    [good documentation and a tutorial (⭐32)](https://github.com/plkrueger/CocoaInterface/blob/master/Documentation/UserInterfaceTutorial.pdf).

## [Jul 16, 2018](/content/2018/07/16/README.md)

### HTML generators and templates / Isomorphic web frameworks

*   [cl-closure-template (⭐71)](https://github.com/archimag/cl-closure-template) - Implementation of Google's Closure templates, where compiling a template creates a function that generates the result. [LLGPL](http://opensource.franz.com/preamble.html).

## [Jul 12, 2018](/content/2018/07/12/README.md)

### HTTP Servers / Clack plugins

*   [live-reload (⭐1)](https://github.com/knobo/live-reload) - Live reload prototype for clack. [LLGPL](http://opensource.franz.com/preamble.html).

### i18n / Third-party APIs

*   [enchant (⭐17)](https://github.com/tlikonen/cl-enchant) - bindings for the Enchant spell-checker library. Public domain.

## [Jun 08, 2018](/content/2018/06/08/README.md)

### JSON

*   [json-mop (⭐64)](https://github.com/gschjetne/json-mop) - A metaclass for bridging CLOS and JSON objects. [MIT](https://opensource.org/licenses/MIT).
    *   depends on YASON
    *   for JSON libraries that don't do it natively (jzon, shasht and cl-json are able to *encode* CLOS objects to JSON out of the box, and cl-json has the ability to *decode* JSON objects into a "fluid-class" CLOS object.)

### Tree-sitter grammars

*   [arrow-macros (⭐142)](https://github.com/hipeta/arrow-macros) - Clojure-like threading macros. [MIT](https://opensource.org/licenses/MIT).

## [Jun 06, 2018](/content/2018/06/06/README.md)

### Non-deterministic, logic programming

*   [cl-prolog2 (⭐39)](https://github.com/guicho271828/cl-prolog2) - Common Interface to ISO Prolog implementations from Common Lisp. [MIT](https://opensource.org/licenses/MIT).

## [May 24, 2018](/content/2018/05/24/README.md)

### Date and time / Third-party APIs

*   [cl-date-time-parser (⭐19)](https://github.com/tkych/cl-date-time-parser) - Parse date-time-string, liberally. Hides the difference between date-time formats, and enables to manage date and time as the one date-time format. [MIT](https://opensource.org/licenses/MIT).

## [May 02, 2018](/content/2018/05/02/README.md)

### Online editors / Third-party APIs

*   [wiki-lang-detect (⭐31)](https://github.com/vseloved/wiki-lang-detect) -
    Text language identification using Wikipedia data. No license specified.

## [Apr 07, 2018](/content/2018/04/07/README.md)

### Event processing / Third-party APIs

*   [cl-flow (⭐52)](https://github.com/borodust/cl-flow/) -  Data-flowish computation tree library for non-blocking concurrent Common Lisp. [MIT](https://opensource.org/licenses/MIT).

## [Feb 12, 2018](/content/2018/02/12/README.md)

### Emacs Lisp

*   [cl-svg (⭐53)](https://github.com/wmannis/cl-svg) - A basic library for producing SVG files. [Expat](https://directory.fsf.org/wiki/License:Expat).
*   [Varjo (⭐230)](https://github.com/cbaggers/varjo) - Lisp to GLSL translator. [BSD\_2Clause](https://directory.fsf.org/wiki/License:BSD_2Clause).

## [Feb 06, 2018](/content/2018/02/06/README.md)

### Emacs Lisp

*   [dufy (⭐46)](https://github.com/privet-kitty/dufy) - exact color manipulation and conversion in various color models. [MIT](https://opensource.org/licenses/MIT).

## [Jan 28, 2018](/content/2018/01/28/README.md)

### Reference

*   [Minispec](https://lamberta.github.io/minispec/) - A friendlier, but less-complete, version of CLHS. Also contains documentation for some commonly-used CL libraries (such as Alexandria).

## [Jan 26, 2018](/content/2018/01/26/README.md)

### Job processing / Third-party APIs

*   [psychiq (⭐57)](https://github.com/fukamachi/psychiq) - redis-based background job processing for Common Lisp applications. Inspired by Ruby's Sidekiq and compatible with its web UI. [LLGPL](http://opensource.franz.com/preamble.html).

### Logging / Third-party APIs

*   [cl-fluent-logger (⭐10)](https://github.com/fukamachi/cl-fluent-logger) - A Common Lisp structured logger for [Fluentd](https://www.fluentd.org/).

## [Jan 19, 2018](/content/2018/01/19/README.md)

### Emacs Lisp

*   [opticl (⭐193)](https://github.com/slyrus/opticl) - a library for representing and processing images. [BSD\_2Clause](https://directory.fsf.org/wiki/License:BSD_2Clause).

### Online editors / Third-party APIs

*   [lake (⭐98)](https://github.com/takagi/lake) - a GNU make like build utility. [MIT](https://opensource.org/licenses/MIT).

## [Jan 18, 2018](/content/2018/01/18/README.md)

### Readline, ncurses and other graphical TUI helpers / Third-party APIs

*   [cl-charms (⭐180)](https://github.com/HiTECNOLOGYs/cl-charms) - an
    interface to `libcurses` in Common Lisp. It provides both a raw,
    low-level interface to libcurses via CFFI, and a more higher-level
    lispier interface. [MIT](https://opensource.org/licenses/MIT).

## [Jan 17, 2018](/content/2018/01/17/README.md)

### To third parties

*   [cl-influxdb (⭐24)](https://github.com/mmaul/cl-influxdb/) - an interface to the Time Series Database InfluxDB. [MIT](https://opensource.org/licenses/MIT).

## [Jan 10, 2018](/content/2018/01/10/README.md)

### To third parties

*   [dyna (⭐24)](https://github.com/Rudolph-Miller/dyna) - an AWS DynamoDB ORM. [MIT](https://opensource.org/licenses/MIT).

### Objective-C

*   [objc-lisp-bridge (⭐46)](https://github.com/fiddlerwoaroof/objc-lisp-bridge) -  A portable reader and bridge for interacting with Objective-C and Cocoa. [MIT](https://opensource.org/licenses/MIT).

### Emacs Lisp

*   [cl-webkit (⭐54)](https://github.com/joachifm/cl-webkit) - A binding to WebKitGTK+. Also adds web browsing capabilities to an application, leveraging the full power of the WebKit browsing engine. [MIT](https://opensource.org/licenses/MIT).

## [Jan 09, 2018](/content/2018/01/09/README.md)

### Beginner

*   [Casting SPELs in LISP](http://www.lisperati.com/casting.html) - A fun way to learn LISP while reading a comic book.

### Reference

*   [Simplified Common Lisp reference](http://jtra.cz/stuff/lisp/sclr/index.html) - The simplified version of CLHS.

## [Jan 08, 2018](/content/2018/01/08/README.md)

### C, C++

*   [C-mera (⭐460)](https://github.com/kiselgra/c-mera) - a source-to-source compiler that utilizes Lisp's macro system for meta programming of C-like languages. [GPL3](http://www.gnu.org/copyleft/gpl.html).
*   [lispc (⭐549)](https://github.com/eratosthenesia/lispc) - a powerful "lispsy" macrolanguage for C. [MIT](https://opensource.org/licenses/MIT).

### YAML

*   [sycamore (⭐134)](https://github.com/ndantam/sycamore) -  a fast, purely functional data structure library. [BSD\_3Clause](https://directory.fsf.org/wiki/License:BSD_3Clause).
    *   comparison: [FSet vs. Sycamore](https://scottlburson2.blogspot.com/2024/10/comparison-fset-vs-sycamore.html)
*   [pileup](http://nikodemus.github.io/pileup/) - a portable, performant, and thread-safe binary heap for Common Lisp. [MIT](https://opensource.org/licenses/MIT).

### Emacs / Third-party APIs

*   [cl-devel2](https://hub.docker.com/r/eshamster/cl-devel2/) - a Docker container for Common Lisp development environment. Ships SBCL, CCL, Roswell and Emacs 26 with Slime.

## [Jan 06, 2018](/content/2018/01/06/README.md)

### C, C++

*   [peercoin-blockchain-parser (⭐5)](https://github.com/glv2/peercoin-blockchain-parser) - parse the blockchain contained in a file and export some of its data to a text file, a SQL script or a database. It can also create a database using the RPC of a Peercoin daemon as source of data instead of a blockchain file. LGPL3. Not in Quicklisp.
*   [peercoin-calculator (⭐2)](https://github.com/glv2/peercoin-calculator) - This program gives you the probability of generating a POS or POW block within 10 minutes, 24 hours, 31 days, 90 days and 1 year, as well as the reward that can be expected. GUI in Qt. [GPL3](http://www.gnu.org/copyleft/gpl.html). Not in Quicklisp.
*   [peercoin-vote (⭐5)](https://github.com/glv2/peercoin-vote) -  A voting system based on data from the blockchain (addresses and balances). [GPL3](http://www.gnu.org/copyleft/gpl.html). Not in Quicklisp.

## [Jan 05, 2018](/content/2018/01/05/README.md)

### Tree-sitter grammars

*   [anaphora](https://common-lisp.net/project/anaphora/) - A collection of anaphoric macros. Public domain.

## [Jan 04, 2018](/content/2018/01/04/README.md)

### Reference

*   [CLOS MOP specification](https://clos-mop.hexstreamsoft.com/) - A modern public domain online version of chapters 5 and 6 of The Art of the Metaobject Protocol
*   [Common Lisp the Language](http://www.cs.cmu.edu/Groups/AI/html/cltl/cltl2.html) - The original standard for Common Lisp before the ANSI spec.
    *   [CLtL2, in PDF format (⭐14)](https://github.com/mmontone/cltl2-doc)

### Date and time / Third-party APIs

*   [chronicity (⭐70)](https://github.com/chaitanyagupta/chronicity) - A natural language date and time parse, to parse strings like "3 days from now". [BSD\_3Clause](https://directory.fsf.org/wiki/License:BSD_3Clause).

### Files and directories / Third-party APIs

*   ⭐ [uiop](https://common-lisp.net/project/asdf/uiop.html) and its `pathname` package
    (replaces [cl-fad](http://weitz.de/cl-fad/)). uiop is part of ASDF3
    and as thus is shipped in many implementations. [MIT](https://opensource.org/licenses/MIT).
*   [osicat](https://common-lisp.net/project/osicat/) - A lightweight operating system interface on POSIX-like systems, including Windows (directory iteration and deletion, file permissions, file-type identification, etc) [Expat](https://directory.fsf.org/wiki/License:Expat).
    *   note: Osicat isn't a pure Lisp library, it relies on compiling C code and this might make your deployment harder.

## [Jan 03, 2018](/content/2018/01/03/README.md)

### Interfaces to other package managers

*   [qldeb (⭐5)](https://github.com/ralt/qldeb) -  Quicklisp systems to debian packages, along with [deb-packager (⭐4)](https://github.com/ralt/deb-packager) (simply create a debian package by defining an s-expression). Both [MIT](https://opensource.org/licenses/MIT).
*   [ql-to-deb (⭐24)](https://github.com/dimitri/ql-to-deb) -  Update cl-\* debian packages from Quicklisp releases. WTFPL.

## [Dec 15, 2017](/content/2017/12/15/README.md)

### Web frameworks / Clack plugins

*   [ningle (⭐301)](https://github.com/fukamachi/ningle) - A super-micro web framework. [LLGPL](http://opensource.franz.com/preamble.html).
    *   [jingle (⭐63)](https://github.com/dnaeon/cl-jingle) - based on ningle, adds  bells and whistles, such as middlewares.
        *   includes an OpenAPI and Swagger UI demo.

## [Dec 06, 2017](/content/2017/12/06/README.md)

### Machine Learning

*   [antik](https://www.common-lisp.net/project/antik/) -  a foundation for scientific and engineering computation in Common Lisp. GPL. Also [mgl-mat (⭐74)](https://github.com/melisgl/mgl-mat) and [LLA (⭐92)](https://github.com/tpapp/lla).

## [Nov 29, 2017](/content/2017/11/29/README.md)

### HTTP Servers / Clack plugins

*   [clack-errors (⭐27)](https://github.com/eudoxia0/clack-errors) - Error page middleware for Clack. Unmaintained. [LLGPL](http://opensource.franz.com/preamble.html).

## [Nov 25, 2017](/content/2017/11/25/README.md)

### Beginner

*   [Lisp Quickstart](https://cs.gmu.edu/~sean/lisp/LispTutorial.html) - A good tutorial to get up and code Common Lisp quickly.

## [Nov 24, 2017](/content/2017/11/24/README.md)

### Emacs Lisp

*   [McCLIM](https://common-lisp.net/project/mcclim/) - An implementation of the Common Lisp Interface Manager, version II. [GNU LGPL2.1](http://www.gnu.org/licenses/old-licenses/lgpl-2.1.html).
    *   example project: a Lem editor CLIM interface: [discussion (⭐3.1k)](https://github.com/lem-project/lem/discussions/1311#discussioncomment-10203860), [screenshot](https://framapiaf.org/@frescosecco@mastodon.social/112909105163460836).
    *   [Anathema](https://codeberg.org/contrapunctus/anathema), a theme library for McCLIM applications. Unlicense.
        *   *At time of reading (2026-05-18), it provides fonts and color changes. Doesn't change the rendering of widgets. Provides a Doom theme.*
    *   [clim-modern](https://git.sr.ht/~hajovonta/clim-modern) - A theming library for McCLIM that replaces stock '90s Motif-style widgets with flat, modern-looking equivalents. Fully customizable via themes and per-widget style overrides. MIT. *Built with LLMs*.

## [Nov 21, 2017](/content/2017/11/21/README.md)

### Online editors / Third-party APIs

*   [montezuma (⭐57)](https://github.com/sharplispers/montezuma/) -  Full-text indexing and search for Common Lisp. [Expat](https://directory.fsf.org/wiki/License:Expat).
*   [mk-string-metrics (⭐20)](https://github.com/cbaggers/mk-string-metrics) -
    Calculate various string metrics efficiently in Common Lisp
    (Damerau-Levenshtein, Hamming, Jaro, Jaro-Winkler, Levenshtein,
    etc). [MIT](https://opensource.org/licenses/MIT).

### Configuration / Third-party APIs

*   [envy (⭐61)](https://github.com/fukamachi/envy) - Configuration switcher. [FreeBSD](https://directory.fsf.org/wiki?title=License:FreeBSD).

## [Nov 08, 2017](/content/2017/11/08/README.md)

### URI and IP handling / Isomorphic web frameworks

*   [quri (⭐129)](https://github.com/fukamachi/quri) - Another URI library for
    Common Lisp. Supports userinfo, IPv6 hostname, encoding/decoding
    utilities,… [BSD\_3Clause](https://directory.fsf.org/wiki/License:BSD_3Clause).

## [Oct 30, 2017](/content/2017/10/30/README.md)

### Online editors / Third-party APIs

*   [Check-it (⭐58)](https://github.com/DalekBaldwin/check-it) - A QuickCheck-style randomized property-based testing. [LLGPL](http://opensource.franz.com/preamble.html).

## [Oct 24, 2017](/content/2017/10/24/README.md)

### HTTP Servers / Clack plugins

*   [clack-pretend (⭐12)](https://github.com/BnMcGn/clack-pretend) - a testing
    and debugging tool for clack. [Apache2.0](https://directory.fsf.org/wiki/License:Apache2.0).

## [Oct 08, 2017](/content/2017/10/08/README.md)

### Online editors / Third-party APIs

*   [Mockingbird](https://github.com/Chream/mockingbird) - A small
    stubbing and mocking library for Common Lisp. Can also check wether
    a stubbed function was called, how many times and with which
    arguments. [MIT](https://opensource.org/licenses/MIT).

## [Oct 02, 2017](/content/2017/10/02/README.md)

### Readline, ncurses and other graphical TUI helpers / Third-party APIs

*   [cl-readline (⭐46)](https://github.com/vindarel/cl-readline) - a set of
    functions to edit lines as they are typed in, to maintain a list of
    previously-entered command lines, to recall and reedit them and
    perform csh-like history expansion.  Emacs and vi editing
    modes. [GPL3](http://www.gnu.org/copyleft/gpl.html).

## [Sep 01, 2017](/content/2017/09/01/README.md)

### Plotting / Third-party APIs

*   [eazy-gnuplot (⭐64)](https://github.com/guicho271828/eazy-gnuplot) - a
    lispy, structure-less Gnuplot library. With its
    [cookbook](http://guicho271828.github.io/eazy-gnuplot/). [LLGPL](http://opensource.franz.com/preamble.html)

## [Jul 25, 2017](/content/2017/07/25/README.md)

### Markdown / Third-party APIs

*   [3bmd (⭐93)](https://github.com/3b/3bmd) - a markdown -> html converter. [MIT](https://opensource.org/licenses/MIT).

## [Jul 07, 2017](/content/2017/07/07/README.md)

### Plotting / Third-party APIs

*   [vgplot (⭐58)](https://github.com/volkers/vgplot) - an interface to the
    gnuplot plotting utility with the intention to resemble some of
    the plot commands of octave or matlab. [GPL3](http://www.gnu.org/copyleft/gpl.html).

## [Jun 28, 2017](/content/2017/06/28/README.md)

### Intermediate

*   [The Common Lisp Cookbook](https://lispcookbook.github.io/cl-cookbook/)

## [May 29, 2017](/content/2017/05/29/README.md)

### Open-source

*   [ABCL](https://common-lisp.net/project/armedbear/) - Armed Bear Common Lisp; targets the JVM, compiles to bytecode. [Standard conformance](https://common-lisp.net/project/armedbear/faq.shtml#qa). [GNU GPL3](http://www.gnu.org/copyleft/gpl.html) with [Classpath exception](http://www.gnu.org/software/classpath/license.html).
    *   [abcl-memory-compiler](https://gitlab.com/cl-projects/abcl-memory-compiler) - a way to compile Java source code to create Java classes at runtime with ABCL. [Apache2](https://directory.fsf.org/wiki/License:Apache2.0).
    *   [py4abcl](https://gitlab.com/cl-projects/py4abcl) - communicate with Python in ABCL.

### Intermediate

*   [Common Lisp Recipes](http://weitz.de/cl-recipes/) - **Common Lisp Recipes** is a collection of solutions to problems and answers to questions you are likely to encounter when writing real-world applications in Common Lisp. Published in 2015.

## [May 08, 2017](/content/2017/05/08/README.md)

### Beginner

*   [Practical Common Lisp](http://www.gigamonkeys.com/book/) - A good introductory text to Common Lisp, with practical examples.
*   [Land of Lisp](http://landoflisp.com/) - A fun, game-oriented introduction to Common Lisp.

### Advanced

*   [Let Over Lambda](http://letoverlambda.com/) - A book on advanced macro techniques. All eight chapters are available in the print copy.
*   [On Lisp](http://www.paulgraham.com/onlisp.html) - Paul Graham's amazing book on Lisp macros (and other interesting things).
*   [Object-Oriented Programming in Common Lisp: A Programmer's Guide to CLOS](http://www.goodreads.com/book/show/1175730.Object_Oriented_Programming_in_Common_LISP) - An old, but very thorough book on CLOS.
*   [Paradigms of Artificial Intelligence Programming: Case Studies in Common Lisp](http://norvig.com/paip.html) - A book on programming AI that covers some advanced Lisp.
    *   with a web version: [https://norvig.github.io/paip-lisp/](https://norvig.github.io/paip-lisp/#/)
    *   [PAIP-lisp (⭐7.5k)](https://github.com/norvig/paip-lisp) -  Lisp code for the textbook "Paradigms of Artificial Intelligence Programming".

### Reference

*   [Common Lisp Quick Reference](http://clqr.boundp.org/index.html) - A distilled, pocket-size version of the ANSI CL spec. Available for download as a PDF.
*   [CLHS](http://www.lispworks.com/documentation/lw50/CLHS/Front/index.htm) - The Common Lisp HyperSpec; the ANSI CL standard, in hypertext form.

### Intermediate

*   [ANSI Common Lisp](http://www.paulgraham.com/acl.html) - A thorough, practical covering of the entire language, with exercises. Not recommended as a starter text, due to [some caveats](http://www.cs.northwestern.edu/academics/courses/325/readings/graham/graham-notes.html).

## [Apr 26, 2017](/content/2017/04/26/README.md)

### Other scripting utilities / Third-party APIs

*   [Parinfer](https://shaunlebron.github.io/parinfer/) - Parinfer is a way to edit lisp code that helps to keep both the indentation and the parenthesis balanced. It is easy to start with and yet it offers advanced features à la Paredit. It is available on many editors (Emacs, Vim, Neovim, Atom, Sublime Text, Visual Studio Code, LightTable, CodeMirror,…).

## [Mar 07, 2017](/content/2017/03/07/README.md)

### Natural Language Processing

*   [cl-nlp (⭐237)](https://github.com/vseloved/cl-nlp) - Natural language processing toolset. [Apache2.0](https://directory.fsf.org/wiki/License:Apache2.0).

### C, C++

*   [sxql (⭐425)](https://github.com/fukamachi/sxql) - A DSL for generating SQL. [3-clause BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).
    *   NEW as of Oct, 2025: a [composable query builder (⭐425)](https://github.com/fukamachi/sxql/blob/master/COMPOSER.md). Queries become first-class values that can be derived, combined, and reused without side effects.

### ORMs

*   [datafly (⭐108)](https://github.com/fukamachi/datafly) - A lightweight database library. [3-clause BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).

### Emacs Lisp

*   [Vecto](http://www.xach.com/lisp/vecto/) - Simple vector drawing library. [FreeBSD](https://directory.fsf.org/wiki?title=License:FreeBSD).
*   [zpng](http://www.xach.com/lisp/zpng/) - A library for creating PNG files. [FreeBSD](https://directory.fsf.org/wiki?title=License:FreeBSD).
*   [cl-cairo2 (⭐69)](https://github.com/rpav/cl-cairo2) - Cairo bindings. [Boost 1.0](https://directory.fsf.org/wiki/License:Boost1.0)
*   [cl-gd](http://weitz.de/cl-gd/) - A library providing an interface to the GD graphics library. [FreeBSD](https://directory.fsf.org/wiki?title=License:FreeBSD).
*   [cl-horde3d (⭐15)](https://github.com/anwyn/cl-horde3d/) - FFI bindings to the Horde3D graphics library. Not available on Quicklisp. [EPL 1.0](https://directory.fsf.org/wiki/License:EPLv1.0)
*   [cl-opengl (⭐294)](https://github.com/3b/cl-opengl) - CFFI bindings to OpenGL, GLU and GLUT APIs. [3-clause BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).
*   [cl-sdl2 (⭐339)](https://github.com/lispgames/cl-sdl2) - Bindings for SDL2 using C2FFI. [Expat](https://directory.fsf.org/wiki/License:Expat).
*   [CLinch (⭐273)](https://github.com/BradWBeer/CLinch) - Common Lisp 2D/3D graphics engine for OpenGL. [FreeBSD](https://directory.fsf.org/wiki?title=License:FreeBSD).
*   [donuts (⭐26)](https://github.com/tkych/donuts) - Graphviz interface for Common Lisp. [Expat](https://directory.fsf.org/wiki/License:Expat).
*   [lispbuilder-sdl (⭐204)](https://github.com/lispbuilder/lispbuilder) - A set of bindings for SDL. [Expat](https://directory.fsf.org/wiki/License:Expat).

### Beginner

*   [Common LISP: A Gentle Introduction to Symbolic Computation](http://www.cs.cmu.edu/afs/cs.cmu.edu/user/dst/www/LispBook/index.html) - A nice introduction into the language.

### HTTP Servers

*   [wookie (⭐197)](https://github.com/orthecreedence/wookie) - Asynchronous HTTP server. [Expat](https://directory.fsf.org/wiki/License:Expat).

### Javascript / Isomorphic web frameworks

*   [CL-JavaScript](http://marijnhaverbeke.nl/cl-javascript/) - A translator from Javascript to Common Lisp. Not available on Quicklisp. [Expat](https://directory.fsf.org/wiki/License:Expat).
*   [parse-js](http://marijnhaverbeke.nl/parse-js/) - A package for parsing ECMAScript 3. [zlib](https://directory.fsf.org/wiki/License:Zlib).

### Websockets / Hosting platforms

*   [iolib (⭐153)](https://github.com/sionescu/iolib) - I/O library. [Expat](https://directory.fsf.org/wiki/License:Expat).
    *   "IOlib is to be a better and more modern I/O library than the standard Common Lisp library. It contains: a socket library, a DNS resolver, an I/O multiplexer, a pathname library and file-system utilities."

### Others / Web project skeletons and generators

*   [css-lite (⭐82)](https://github.com/paddymul/css-lite) - A CSS grammar. [Expat](https://directory.fsf.org/wiki/License:Expat).

### Others / Third-party APIs

*   [GSLL](https://common-lisp.net/project/gsll/) - GNU Scientific Library for Lisp; allows the use of the GSL from Common Lisp. [GNU LGPL2.1](http://www.gnu.org/licenses/old-licenses/lgpl-2.1.html).

### Utils / Third-party APIs

*   [chanl (⭐179)](https://github.com/zkat/chanl) - Portable, channel-based concurrency. [Expat](https://directory.fsf.org/wiki/License:Expat), with parts under [3-clause BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).
*   [cl-async (⭐296)](https://github.com/orthecreedence/cl-async) - A library for general-purpose, non-blocking programming. [Expat](https://directory.fsf.org/wiki/License:Expat).

### Vim & Neovim / Third-party APIs

*   [SLIMV (⭐479)](https://github.com/kovisoft/slimv) - Superior Lisp Interaction Mode for Vim; a full-blown environment for Common Lisp inside of Vim. No license specified.

### Online editors / Third-party APIs

*   [quicksearch (⭐54)](https://github.com/tkych/quicksearch) - Look up online libraries from the REPL. [Expat](https://directory.fsf.org/wiki/License:Expat).

### Other / Third-party APIs

*   [babel (⭐100)](https://github.com/cl-babel/babel) - A charset encoding/decoding library. [Expat](https://directory.fsf.org/wiki/License:Expat).
*   [fast-io (⭐153)](https://github.com/rpav/fast-io) - Fast octet-vector/stream I/O. [3-clause BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).
*   [named-readtables (⭐76)](https://github.com/melisgl/named-readtables) - Provides a readtable namespace, akin to package namespaces. [3-clause BSD](https://directory.fsf.org/wiki/License:BSD_3Clause).
*   [simple-currency (⭐8)](https://github.com/a0-prw/simple-currency) - A currency conversion library using daily information published by the ECB. [FreeBSD](https://directory.fsf.org/wiki?title=License:FreeBSD).
*   [trivial-garbage (⭐48)](https://github.com/trivial-garbage/trivial-garbage) - A portable finalizer, weak hash-table and weak pointer API. Public domain.

## [Dec 21, 2016](/content/2016/12/21/README.md)

### HTTP Servers

*   [woo (⭐1.4k)](https://github.com/fukamachi/woo) - A fast non-blocking HTTP server on top of libev. [MIT](https://opensource.org/licenses/MIT).

### Web frameworks / Clack plugins

*   [Caveman (⭐830)](https://github.com/fukamachi/caveman) - A powerful web framework. [LLGPL](http://opensource.franz.com/preamble.html).
    Example projects: [Quickdocs](https://github.com/quickdocs)

### Javascript / Isomorphic web frameworks

*   [JSCL (⭐969)](https://github.com/jscl-project/jscl) - A CL-to-JS compiler designed to be self-hosting from day one. GPL3.0.
    *   full support of `format`([pull request (⭐969)](https://github.com/jscl-project/jscl/pull/525))
    *   supports `loop`([tests (⭐969)](https://github.com/jscl-project/jscl/tree/master/tests/loop)) and `CLOS`([tests (⭐969)](https://github.com/jscl-project/jscl/blob/master/tests/clos.lisp))
    *   [live playground](https://jscl-project.github.io/)
    *   🔥 [live JupyterLite playground](https://wiki3-ai.github.io/jscl-kernel/) (Wasm powered Jupyter running in the browser). Project source: [jscl-kernel (⭐5)](https://github.com/wiki3-ai/jscl-kernel).