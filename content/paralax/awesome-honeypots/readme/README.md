# Awesome Honeypots Overview

an awesome list of honeypot resources

[🏠 Home](/README.md) · [🔥 Feed](https://www.trackawesomelist.com/paralax/awesome-honeypots/rss.xml) · [📮 Subscribe](https://trackawesomelist.us17.list-manage.com/subscribe?u=d2f0117aa829c83a63ec63c2f&id=36a103854c) · [❤️  Sponsor](https://github.com/sponsors/theowenyoung) · [😺 paralax/awesome-honeypots](https://github.com/paralax/awesome-honeypots) · ⭐ 11K · 🏷️ Security

[ [Daily](/content/paralax/awesome-honeypots/README.md) / [Weekly](/content/paralax/awesome-honeypots/week/README.md) / Overview ]

---

# Awesome Honeypots [![Awesome Honeypots](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

A curated list of awesome honeypots, plus related components and much more, divided into categories such as Web, services, and others, with a focus on free and open source projects.

There is no pre-established order of items in each category, the order is for contribution. If you want to contribute, please read the [guide](https://github.com/paralax/awesome-honeypots/blob/master/README.md/CONTRIBUTING.md).

Discover more awesome lists at [sindresorhus/awesome (⭐554k)](https://github.com/sindresorhus/awesome).

# Contents

*   [Awesome Honeypots](#awesome-honeypots-)
*   [Contents](#contents)
    *   [Related Lists](#related-lists)
    *   [Commercial Honeypots](#commercial-honeypots)
    *   [Honeypots](#honeypots)
        *   [Database Honeypots](#database-honeypots)
        *   [Web Honeypots](#web-honeypots)
        *   [AI / LLM Honeypots](#ai--llm-honeypots)
        *   [Service Honeypots](#service-honeypots)
        *   [SSH Honeypots](#ssh-honeypots)
        *   [Spam Traps](#spam-traps)
        *   [ICS/SCADA Honeypots](#icsscada-honeypots)
        *   [IoT and Router Honeypots](#iot-and-router-honeypots)
        *   [Client Honeypots (Honeyclients)](#client-honeypots-honeyclients)
        *   [Honeytokens](#honeytokens)
        *   [Anti-Honeypot / Honeypot Detection](#anti-honeypot--honeypot-detection)
        *   [Dynamic Deception and Moving Target Defense](#dynamic-deception-and-moving-target-defense)
        *   [Other and Specialty Honeypots](#other-and-specialty-honeypots)
        *   [Botnet C2 Tools](#botnet-c2-tools)
    *   [Threat Intelligence Feeds](#threat-intelligence-feeds)
    *   [Deployment and Management Platforms](#deployment-and-management-platforms)
    *   [Data Collection and Sharing](#data-collection-and-sharing)
    *   [Honeyd Tools](#honeyd-tools)
    *   [Network and Artifact Analysis](#network-and-artifact-analysis)
    *   [Data Tools](#data-tools)
    *   [Historic / Unmaintained](#historic--unmaintained)
    *   [Guides](#guides)

## Related Lists

*   [awesome-pcaptools (⭐3.5k)](https://github.com/caesar0301/awesome-pcaptools) - Useful in network traffic analysis.
*   [awesome-malware-analysis (⭐15k)](https://github.com/rshipp/awesome-malware-analysis) - Some overlap here for artifact analysis.

## Commercial Honeypots

*   [Anantis TrapEye](https://anantis.io/) - Enterprise decoys emulating 10+ protocols (SSH with a sandboxed shell, SMB, RDP, FTP) with an AI tarpit to detect lateral movement.
*   [DECTRAX](https://dectrax.com) - Enterprise active cyber deception and distributed honeypot platform providing decoy services, canary credentials/tokens, automated containment, and high-fidelity threat telemetry.
*   [honerix](https://www.honerix.com) - Distributed system for capturing web-based attacks. Honerix works by simulating vulnerable applications, with the goal of pushing attackers into deploying their malicious payload.
*   [OffSeq Mirage](https://mirage.offseq.com) - Honeypot console for sensors on your own network, with attacker clustering, campaign attribution, session replay and fleet-wide context. Free plan with one honeypot.
*   [Whatoblock](https://whatoblock.com/) - Commercial network of HoneyBot sensors (HTTP/S, SMB, SSH, RDP, Telnet) that classifies attacking IPs as scanners, botnet C2, proxies, Tor exits and DDoS sources and publishes them as firewall-ready blocklists. Free tier available.
    *   [Cymmetria Mazerunner](ttps://cymmetria.com/products/mazerunner/) - Leads attackers away from real targets and creates a footprint of the attack.

## Honeypots

### Database Honeypots

*   [Acra (⭐1.5k)](https://github.com/cossacklabs/acra) - Effective SQL database protection suite: strong selective encryption, SQL injections prevention, intrusion detection system based on using honeypots/poison records in the database.
*   [Delilah (⭐25)](https://github.com/SecurityTW/delilah) - Elasticsearch Honeypot written in Python (originally from Novetta).
*   [Elastic honey (⭐193)](https://github.com/jordan-wright/elastichoney) - A simple Elasticsearch Honeypot.
*   [ElasticPot](https://gitlab.com/bontchev/elasticpot) - An Elasticsearch Honeypot.
*   [ESPot (⭐28)](https://github.com/mycert/ESPot) - An Elasticsearch honeypot written in NodeJS, to capture every attempt to exploit CVE-2014-3120.
*   [Hedgerow (⭐1)](https://github.com/benc-data/hedgerow) - Field-level encryption proxy for PostgreSQL and MongoDB that sends a webhook alert when planted canary records are read.
*   [HoneyMysql](https://github.com/xiaoxiaoleo/HoneyMysql) - A simple MySQL honeypot project.
*   [MongoDB-HoneyProxy (⭐92)](https://github.com/Plazmaz/MongoDB-HoneyProxy) - A MongoDB honeypot proxy.
*   [mysql-honeypotd (⭐39)](https://github.com/sjinks/mysql-honeypotd) - Low interaction MySQL honeypot written in C.
*   [MysqlPot (⭐22)](https://github.com/schmalle/MysqlPot) - A MySQL honeypot, still very early stage.
*   [NoSQLpot (⭐104)](https://github.com/torque59/nosqlpot) - The NoSQL Honeypot Framework.
*   [pghoney (⭐20)](https://github.com/betheroot/pghoney) - Low-interaction Postgres Honeypot.
*   [RedisHoneyPot (⭐25)](https://github.com/cypwnpwnsocute/RedisHoneyPot) - High Interaction Honeypot Solution for Redis protocol.
*   [sticky\_elephant (⭐13)](https://github.com/betheroot/sticky_elephant) - Medium interaction PostgreSQL honeypot.

### Web Honeypots

*   [basic-auth-pot (bap) (⭐56)](https://github.com/bjeborn/basic-auth-pot) - HTTP Basic Authentication honeypot.
*   [bwpot (⭐30)](https://github.com/graneed/bwpot) - Breakable Web applications honeyPot.
*   [Cloud Active Defense (⭐112)](https://github.com/SAP/cloud-active-defense) - Cloud active defense lets you deploy decoys right into your cloud applications, putting adversaries into a dilemma: to hack or not to hack?
*   [django-admin-honeypot (⭐1.1k)](https://github.com/dmpayton/django-admin-honeypot) - Fake Django admin login screen to notify admins of attempted unauthorized access.
*   [drupo (⭐59)](https://github.com/d1str0/drupot) - Drupal Honeypot.
*   [Express honeypot (⭐21)](https://github.com/christophe77/express-honeypot) - RFI & LFI honeypot using nodeJS and express.
*   [flux (⭐7)](https://github.com/andrewmichaelsmith/flux) - Dynamic Web Honeypot with Canary Token Integration.
*   [Glastopf (⭐608)](https://github.com/mushorg/glastopf) - Web Application Honeypot.
*   [Google Hack Honeypot](http://ghh.sourceforge.net) - Designed to provide reconnaissance against attackers that use search engines as a hacking tool against your resources. ⚠ site down
*   [HellPot (⭐1.2k)](https://github.com/yunginnanet/HellPot) - Honeypot that tries to crash the bots and clients that visit its location.
*   [honeyhttpd (⭐55)](https://github.com/bocajspear1/honeyhttpd) - Python-based web server honeypot builder.
*   [honeyup (⭐31)](https://github.com/LogoiLab/honeyup) - An uploader honeypot designed to look like poor website security.
*   [iis-honeypot (⭐0)](https://github.com/gncnpk/nemesiis-honeypot) - Low-interaction IIS honeypot for NemesIIS CVE-2026-142748, logs exploit attempts as JSON, publishes IoCs and sample logs, optional AbuseIPDB/Spamhaus reporting.
*   [Lophiid (⭐30)](https://github.com/mrheinen/lophiid/) - Distributed web application honeypot to interact with large scale exploitation attempts.
*   [mir4ge-nginx (⭐8)](https://github.com/b44x/mir4ge-nginx) - nginx module that sets honeypot traps for web scanners and AI pentest agents: believable decoy files, 404-burst detection, payload signatures and silent tarpit bans.
*   [MirageMesh (⭐5)](https://github.com/Parsa-Emami/Miragemesh) - Self-hosted HTTP honeypot monitoring with authenticated sensors, durable offline spooling, and scoped incident review.
*   [modpot (⭐64)](https://github.com/referefref/modpot) - Modular web application honeypot framework and management application written in Golang, making use of gin framework.
*   [Net Ward (⭐1)](https://github.com/Dragon-Lady/netward-standalone) - Local reverse proxy that answers known scanner probes with decoy responses and logs them, shielding small HTTP services.
*   [nginx-honeypot](https://github.com/GetPageSpeed/nginx-honeypot) - A simple honeypot based on NGINX configuration that logs and blocks bots scanning for vulnerabilities.
*   [nginx-scanner-trap (⭐0)](https://github.com/gistrec/nginx-scanner-trap) - One-script honeypot for existing nginx servers: the first probe of paths like /.env or /.git gets the bot banned on all ports via fail2ban and nftables.
*   [Nodepot (⭐50)](https://github.com/schmalle/Nodepot) - NodeJS web application honeypot.
*   [owa-honeypot (⭐69)](https://github.com/joda32/owa-honeypot) - A basic flask based Outlook Web Honeypot.
*   [PasitheaHoneypot (⭐5)](https://github.com/Marist-Innovation-Lab/PasitheaHoneypot) - RestAPI honeypot.
*   [phpmyadmin\_honeypot (⭐70)](https://github.com/gfoss/phpmyadmin_honeypot) - Simple and effective phpMyAdmin honeypot.
*   [Python-Honeypot (⭐492)](https://github.com/OWASP/Python-Honeypot) - OWASP Honeypot, Automated Deception Framework.
*   [sanadamaru (⭐0)](https://github.com/mamorune-com/sanadamaru) - Dependency-free decoy endpoints and fake API keys for Python ASGI/WSGI apps.
*   [Servletpot (⭐17)](https://github.com/schmalle/servletpot) - Web application Honeypot.
*   [Shadow Daemon](https://shadowd.zecure.org/overview/introduction/) - Modular Web Application Firewall / High-Interaction Honeypot for PHP, Perl, and Python apps.
*   [shockpot](https://github.com/threatstream/shockpot) - WebApp Honeypot for detecting Shell Shock exploit attempts.
*   [smart-honeypot (⭐18)](https://github.com/freak3dot/smart-honeypot) - PHP Script demonstrating a smart honey pot.
*   [StrutsHoneypot (⭐73)](https://github.com/Cymmetria/StrutsHoneypot) - Struts Apache 2 based honeypot as well as a detection module for Apache 2 servers.
*   [tomcat-manager-honeypot (⭐12)](https://github.com/helospark/tomcat-manager-honeypot) - Honeypot that mimics Tomcat manager endpoints. Logs requests and saves attacker's WAR file for later study.
*   [WebTrap (⭐68)](https://github.com/IllusiveNetworks-Labs/WebTrap) - Designed to create deceptive webpages to deceive and redirect attackers away from real websites.
*   Snare/Tanner - successors to Glastopf
    *   [Snare (⭐489)](https://github.com/mushorg/snare) - Super Next generation Advanced Reactive honeypot.
    *   [Tanner (⭐236)](https://github.com/mushorg/tanner) - Evaluating SNARE events.
*   WordPress honeypots
    *   [HonnyPotter (⭐36)](https://github.com/MartinIngesen/HonnyPotter) - WordPress login honeypot for collection and analysis of failed login attempts.
    *   [HoneyPress (⭐9)](https://github.com/kungfuguapo/HoneyPress) - Python based WordPress honeypot in a Docker container.
    *   [WebDecoy (⭐1)](https://github.com/WebDecoy/wordpress-plugin) - Zero-configuration WordPress plugin with invisible honeypot fields, behavioral analysis, and SHA-256 proof-of-work challenges to detect bots, headless browsers, and automation frameworks.
    *   [wordpot (⭐190)](https://github.com/gbrindisi/wordpot) - WordPress Honeypot.
*   Form / anti-spam honeypots (deception for bots, not attack engagement)
    *   [EoHoneypotBundle (⭐39)](https://github.com/eymengunay/EoHoneypotBundle) - Honeypot type for Symfony2 forms.
    *   [FCaptcha (⭐308)](https://github.com/WebDecoy/FCaptcha) - Self-hosted CAPTCHA that acts as an inline honeypot, detecting bots and vision AI agents through 40+ behavioral signals, headless browser fingerprinting, and SHA-256 proof of work.
    *   [Laravel Application Honeypot (⭐437)](https://github.com/msurguy/Honeypot) - Simple spam prevention package for Laravel applications.
    *   [stack-honeypot (⭐24)](https://github.com/CHH/stack-honeypot) - Inserts a trap for spam bots into responses.
    *   [wp-smart-honeypot (⭐29)](https://github.com/freak3dot/wp-smart-honeypot) - WordPress plugin to reduce comment spam with a smarter honeypot.

### AI / LLM Honeypots

*   [Adaptive AI Honeypot System (⭐6)](https://github.com/Varunpoojari/Adaptive_AI_Honeypot_System) - ML-driven adaptive honeypot with attacker behavioural profiling and reinforcement learning.
*   [agent-trap (⭐1)](https://github.com/iam1980/agent-trap) - Web deception kit that detects, fingerprints and attributes AI agents and scanners with a deterministic fake admin maze and per-visitor canary credentials (Docker, Express, Next.js, Cloudflare Workers).
*   [agent-canary (⭐93)](https://github.com/DorianChn/agent-canary) - Canary tripwires for AI coding agents: inert decoy MCP tools (fake wire transfer, prod-secrets reader, sudo shell) plus unique canary tokens planted in honeypot files; any touch is a zero-false-positive signal that the agent was hijacked by prompt injection.
*   [galah (⭐684)](https://github.com/0x4D31/galah) - An LLM-powered web honeypot using the OpenAI API.
*   [GenAIPot](https://github.com/ls1911/GenAIPot) - The first A.I based open source honeypot. Supports POP3 and SMTP protocols and generates content using A.I based on user description.
    *   [HoneyGPT (⭐11)](https://github.com/zyw-286/HoneyGPT) - LLM-powered SSH/Telnet honeypot on Cowrie that analyzes attacker intent in real time and returns intent-tailored, stateful responses to prolong engagement at low cost, while logging attack behavior for analysis (Computer Networks 2026).
*   [Krawl (⭐858)](https://github.com/BlessedRebuS/Krawl) - Lightweight deception server and anti-crawler that deploys realistic fake web applications with low-hanging vulnerabilities and randomly generated decoy data.
*   [MIRAGE Agent Testbed (⭐0)](https://github.com/olus85/mirage-agent-testbed) - Public, zero-egress live AI-agent and MCP honeypot testbed exposing MCP (2025-06-18), OpenAI/Anthropic/Ollama APIs, an llms.txt canary labyrinth, and a pure-Python emulated A100 SSH shell with probe scripts.
*   [OpenAIPot (⭐28)](https://github.com/referefref/OpenAIPot) - OpenAI API compatible honeypot gateway that serves lure API keys and prompt injection to attackers while passing valid requests through.
*   [PromptPot (⭐5)](https://github.com/ta-061/promptpot) - Low interaction honeypot imitating HTTP APIs of local LLM/AI services (Ollama, LM Studio, vLLM, Gradio, ComfyUI) and logging full requests including prompts, standalone or alongside T-Pot.
*   [TuringPot (⭐66)](https://github.com/tracebit-com/turingpot) - Web honeypot that detects AI agents and autonomous offensive frameworks by timing how quickly visitors solve puzzles, logging source IPs and JA4 fingerprints.

### Service Honeypots

*   [ADBHoney (⭐182)](https://github.com/huuck/ADBHoney) - Low interaction honeypot that simulates an Android device running Android Debug Bridge (ADB) server process.
*   [AMTHoneypot](https://github.com/packetflare/amthoneypot) - Honeypot for Intel's AMT Firmware Vulnerability CVE-2017-5689.
*   [Artillery (⭐1k)](https://github.com/BinaryDefense/artillery) - Open-source blue team tool designed to protect Linux and Windows operating systems through multiple methods.
*   [beelzebub (⭐2.3k)](https://github.com/mariocandela/beelzebub) - A secure honeypot framework, extremely easy to configure by yaml 🚀
*   [cupspot-2024-47177 (⭐8)](https://github.com/referefref/cupspot-2024-47177) - CUPS (IPP) honeypot for detecting exploitation attempts against CVE-2024-47177.
*   [ddospot (⭐64)](https://github.com/aelth/ddospot) - NTP, DNS, SSDP, Chargen and generic UDP-based amplification DDoS honeypot.
*   [dhp (⭐34)](https://github.com/ciscocsirt/dhp) - Simple Docker Honeypot server emulating small snippets of the Docker HTTP API.
*   [dionaea (⭐828)](https://github.com/DinoTools/dionaea) - Home of the dionaea honeypot.
*   [DolosHoneypot (⭐4)](https://github.com/Marist-Innovation-Lab/DolosHoneypot) - SDN (software defined networking) honeypot.
*   [Echidra (⭐4)](https://github.com/Qyleron/EchidraOSS) - Open-source multi-protocol honeypot with SSH, HTTP, FTP, and Telnet decoys, MITRE ATT\&CK-based attacker behavior classification, threat intelligence, and a live dashboard.
*   [Ensnare (⭐68)](https://github.com/ahoernecke/ensnare) - Easy to deploy Ruby honeypot.
*   [ESP-Watchtower (⭐31)](https://github.com/prasadabhishek/esp-watchtower) - Autonomous low-cost hardware sentinel and canary honeypot for ESP8266 emulating Telnet, HTTP, and RTSP services with LittleFS persistence and Discord alerting.
*   [honeycomb\_plugins (⭐26)](https://github.com/Cymmetria/honeycomb_plugins) - Plugin repository for Honeycomb, the honeypot framework by Cymmetria.
*   [honeydb](https://honeydb.io/downloads) - Multi-service honeypot that is easy to deploy and configure. Can be configured to send interaction data to HoneyDB's centralized collectors for access via REST API.
*   [honeyntp (⭐57)](https://github.com/fygrave/honeyntp) - NTP logger/honeypot.
*   [honeypot-camera (⭐53)](https://github.com/alexbredo/honeypot-camera) - Observation camera honeypot.
*   [honeypot-ftp (⭐34)](https://github.com/alexbredo/honeypot-ftp) - FTP Honeypot.
*   [honeypots (⭐991)](https://github.com/qeeqbox/honeypots) - 25 different honeypots in a single pypi package! (dns, ftp, httpproxy, http, https, imap, mysql, pop3, postgres, redis, smb, smtp, socks5, ssh, telnet, vnc, mssql, elastic, ldap, ntp, memcache, snmp, oracle, sip and irc).
*   [honeyport (⭐46)](https://github.com/securitygeneration/Honeyport) - Simple honeyport written in Bash and Python.
*   [Honeyprint (⭐21)](https://github.com/glaslos/honeyprint) - Printer honeypot.
*   [honeytrap (⭐1.3k)](https://github.com/honeytrap/honeytrap) - Advanced Honeypot framework written in Go that can be connected with other honeypot software. *(the older tillmannw/honeytrap is listed under Historic)*
*   [HoneyPy (⭐471)](https://github.com/foospidy/HoneyPy) - Low interaction honeypot.
*   [Honeygrove (⭐20)](https://github.com/UHH-ISS/honeygrove) - Multi-purpose modular honeypot based on Twisted.
*   [Helix (⭐44)](https://github.com/Zeerg/helix-honeypot) - K8s API Honeypot with Active Defense Capabilities.
*   [Lyrebird](https://hub.docker.com/r/lyrebird/honeypot-base/) - Modern high-interaction honeypot framework.
*   [MICROS honeypot (⭐18)](https://github.com/Cymmetria/micros_honeypot) - Low interaction honeypot to detect CVE-2018-2636 in the Oracle Hospitality Simphony component of Oracle Hospitality Applications (MICROS).
*   [node-ftp-honeypot (⭐6)](https://github.com/christophe77/node-ftp-honeypot) - FTP server honeypot in JS.
*   [pyrdp (⭐1.8k)](https://github.com/gosecure/pyrdp) - RDP man-in-the-middle and library for Python 3 with the ability to watch connections live or after the fact.
*   [rdppot (⭐71)](https://github.com/kryptoslogic/rdppot) - RDP honeypot.
*   [RDPy (⭐1.7k)](https://github.com/citronneur/rdpy) - Microsoft Remote Desktop Protocol (RDP) honeypot implemented in Python.
*   [SMB Honeypot (⭐50)](https://github.com/r0hi7/HoneySMB) - High interaction SMB service honeypot capable of capturing wannacry-like Malware.
*   [Spip-Go (⭐9)](https://github.com/honeylabshq/Spip-Go) - Network sensor written in Go that listens on all TCP ports and captures full attack payloads (TLS included), with low-interaction Redis and Telnet responders to elicit second-stage requests.
*   [Tom's Honeypot (⭐26)](https://github.com/inguardians/toms_honeypot) - Low interaction Python honeypot.
*   [troje (⭐45)](https://github.com/dutchcoders/troje/) - Honeypot that runs each connection with the service within a separate LXC container.
*   [WebLogic honeypot (⭐33)](https://github.com/Cymmetria/weblogic_honeypot) - Low interaction honeypot to detect CVE-2017-10271 in the Oracle WebLogic Server component of Oracle Fusion Middleware.

### SSH Honeypots

*   [BeeFlag (⭐1)](https://github.com/alexandru-rusuu/beeflag) - SSH and HTTP honeypot with a live dashboard, session replay and static analysis of uploaded files.
*   [Blacknet (⭐27)](https://github.com/morian/blacknet) - Multi-head SSH honeypot system.
*   [cowrie (⭐6.8k)](https://github.com/cowrie/cowrie) - Cowrie SSH Honeypot (based on kippo).
*   [cowrie2neo (⭐8)](https://github.com/xlfe/cowrie2neo) - Parse cowrie honeypot logs into a neo4j database.
*   [DShield docker (⭐16)](https://github.com/xme/dshield-docker) - Docker container running cowrie with DShield output enabled.
*   [endlessh (⭐8.6k)](https://github.com/skeeto/endlessh) - SSH tarpit that slowly sends an endless banner. (docker image)
*   [go-sshoney (⭐34)](https://github.com/ashmckenzie/go-sshoney) - SSH Honeypot.
*   [go0r (⭐37)](https://github.com/fzerorubigd/go0r) - Simple ssh honeypot in Golang.
*   [gohoney (⭐14)](https://github.com/PaulMaddox/gohoney) - SSH honeypot written in Go.
*   [hived (⭐4)](https://github.com/sahilm/hived) - Golang-based honeypot.
*   [hnypots-agent) (⭐39)](https://github.com/joshrendek/hnypots-agent) - SSH Server in Go that logs username and password combinations.
*   [honeypot.go (⭐31)](https://github.com/mdp/honeypot.go) - SSH Honeypot written in Go.
*   [honeyssh (⭐14)](https://github.com/ppacher/honeyssh) - Credential dumping SSH honeypot with statistics.
*   [HonSSH (⭐374)](https://github.com/tnich/honssh) - Logs all SSH communications between a client and server.
*   [HUDINX (⭐8)](https://github.com/Cryptix720/HUDINX) - Tiny interaction SSH honeypot engineered in Python to log brute force attacks and, most importantly, the entire shell interaction performed by the attacker.
*   [InnerWarden](https://github.com/InnerWarden/innerwarden) - Security agent with built-in SSH and HTTP honeypots featuring an LLM-powered interactive fake shell that captures credentials and attacker commands.
*   [Kippo (⭐1.7k)](https://github.com/desaster/kippo) - Medium interaction SSH honeypot.
*   [Kippo\_JunOS (⭐11)](https://github.com/gregcmartin/Kippo_JunOS) - Kippo configured to be a backdoored netscreen.
*   [Kojoney2 (⭐39)](https://github.com/madirish/kojoney2) - Low interaction SSH honeypot written in Python and based on Kojoney by Jose Antonio Coret.
*   [Kotivahdit toolkit (⭐0)](https://github.com/kotivahdit/toolkit) - Lightweight telnet/SSH/HTTP tarpits, fake Docker API, bait-file web trap and a detection-resistant LLM honeypot shim that answers fingerprinting probes with an isolated real shell.
*   [Longitudinal Analysis of SSH Cowrie Honeypot Logs (⭐19)](https://github.com/deroux/longitudinal-analysis-cowrie) - Python based command line tool to analyze cowrie logs over time.
*   [LongTail Log Analysis @ Marist College](http://longtail.it.marist.edu/honey/) - Analyzed SSH honeypot logs.
*   [Malbait (⭐8)](https://github.com/batchmcnulty/Malbait) - Simple TCP/UDP honeypot implemented in Perl.
*   [MIMIC (⭐0)](https://github.com/Kevin1S1/mimic-ssh-honeypot) - Medium-to-high interaction SSH honeypot in Rust that runs as a pure in-memory state machine, with no real shell or filesystem access - enforced at compile time.
*   [MockSSH (⭐133)](https://github.com/ncouture/MockSSH) - Mock an SSH server and define all commands it supports (Python, Twisted).
*   [ShardLure (⭐8)](https://github.com/hett-patell/ShardLure) - Wraps Cowrie to cluster attackers into identities by HASSH fingerprint, enrich them against threat-intel feeds, and share captured payloads to MalwareBazaar/URLhaus.
*   [ssh-auth-logger (⭐26)](https://github.com/JustinAzoff/ssh-auth-logger) - Low/zero interaction SSH authentication logging honeypot.
*   [ssh-auth-logger (⭐0)](https://github.com/GAS85/ssh-auth-logger) - Simple SSH and Telnet authentication logging honeypot with automatic AbuseIPDB reporting. Evolution of [ssh-auth-logger (⭐26)](https://github.com/JustinAzoff/ssh-auth-logger).
*   [ssh-honey-gateway (⭐8)](https://github.com/referefref/ssh-honey-gateway) - SSH gateway that forwards connections with matching credentials or keys to deception environments and all others to the real server.
*   [ssh-honeypot (⭐676)](https://github.com/droberson/ssh-honeypot) - Fake sshd that logs IP addresses, usernames, and passwords.
*   [ssh-honeypot (⭐27)](https://github.com/amv42/sshd-honeypot) - Modified version of the OpenSSH deamon that forwards commands to Cowrie where all commands are interpreted and returned.
*   [ssh-honeypotd (⭐20)](https://github.com/sjinks/ssh-honeypotd) - Low-interaction SSH honeypot written in C.
*   [sshForShits (⭐39)](https://github.com/traetox/sshForShits) - Framework for a high interaction SSH honeypot.
*   [sshesame (⭐1.8k)](https://github.com/jaksi/sshesame) - Fake SSH server that lets everyone in and logs their activity.
*   [sshhipot (⭐175)](https://github.com/magisterquis/sshhipot) - High-interaction MitM SSH honeypot.
*   [sshlowpot (⭐16)](https://github.com/magisterquis/sshlowpot) - Yet another no-frills low-interaction SSH honeypot in Go.
*   [sshsyrup (⭐100)](https://github.com/mkishere/sshsyrup) - Simple SSH Honeypot with features to capture terminal activity and upload to asciinema.org.
*   [twisted-honeypots (⭐87)](https://github.com/lanjelot/twisted-honeypots) - SSH, FTP and Telnet honeypots based on Twisted.

### Spam Traps

*   [honeypot (⭐2)](https://github.com/jadb/honeypot) - The Project Honey Pot un-official PHP SDK.
*   [Mail::SMTP::Honeypot](https://metacpan.org/pod/release/MIKER/Mail-SMTP-Honeypot-0.11/Honeypot.pm) - Perl module that appears to provide the functionality of a standard SMTP server.
*   [Mailoney (⭐289)](https://github.com/phin3has/mailoney) - SMTP honeypot written in python.
*   [mailoney-ng (⭐2)](https://github.com/referefref/mailoney-ng) - Fork of Mailoney rewritten for current async libraries, with detection mitigation, daemonisation and extended logging.
*   [SendMeSpamIDS.py (⭐12)](https://github.com/johestephan/VerySimpleHoneypot) - Simple SMTP fetch all IDS and analyzer.
*   [Shiva (⭐138)](https://github.com/shiva-spampot/shiva) - Spam Honeypot with Intelligent Virtual Analyzer.
*   [Shiva The Spam Honeypot Tips And Tricks For Getting It Up And Running](https://www.pentestpartners.com/security-blog/shiva-the-spam-honeypot-tips-and-tricks-for-getting-it-up-and-running/)
*   [SMTPLLMPot (⭐7)](https://github.com/referefref/SMTPLLMPot) - A super simple SMTP Honeypot built using GPT3.5
*   [SpamHAT (⭐27)](https://github.com/miguelraulb/spamhat) - Spam Honeypot Tool.
*   [Spamhole](http://www.spamhole.net/)
*   [spamd](http://man.openbsd.org/cgi-bin/man.cgi?query=spamd%26apropos=0%26sektion=0%26manpath=OpenBSD+Current%26arch=i386%26format=html)

### ICS/SCADA Honeypots

*   [Conpot (⭐1.6k)](https://github.com/mushorg/conpot) - ICS/SCADA honeypot. *(duplicate conpot.org entry removed)*
*   [GasPot (⭐151)](https://github.com/sjhilt/GasPot) - Veeder Root Gaurdian AST, common in the oil and gas industry.
*   [gridpot (⭐62)](https://github.com/sk4ld/gridpot) - Open source tools for realistic-behaving electric grid honeynets.
*   [HoneyPLC (⭐103)](https://github.com/sefcom/honeyplc) - Mimics multiple PLC devices, including Siemens and Rockwell.
*   [SCADA Honeynet](http://scadahoneynet.sourceforge.net) - Building Honeypots for Industrial Networks. ⚠ site down, see Historic
*   [scada-honeynet (Digital Bond)](http://www.digitalbond.com/blog/2007/07/24/scada-honeynet-article-in-infragard-publication/) - Mimics many of the services from a popular PLC and better helps SCADA researchers understand potential risks of exposed control system devices. ⚠ site down, see Historic

### IoT and Router Honeypots

*   [ESP-Watchtower](#) — see Service Honeypots (hardware, cross-listed).
*   [Honeypot-32764 (⭐19)](https://github.com/knalli/honeypot-for-tcp-32764) - Honeypot for router backdoor (TCP 32764).
*   [HoneyThing (⭐129)](https://github.com/omererdem/honeything) - TR-069 Honeypot.
*   [Kako (⭐29)](https://github.com/darkarnium/kako) - Honeypots for a number of well known and deployed embedded device vulnerabilities.
*   [potd (⭐31)](https://github.com/lnslbrty/potd) - Highly scalable low- to medium-interaction SSH/TCP honeypot designed for OpenWrt/IoT devices leveraging several Linux kernel features, such as namespaces, seccomp and thread capabilities.
*   [telnet-iot-honeypot (⭐313)](https://github.com/Phype/telnet-iot-honeypot) - Python telnet honeypot for catching botnet binaries.
*   [WAPot (⭐22)](https://github.com/lcashdol/WAPot) - Honeypot that can be used to observe traffic directed at home routers.

### Client Honeypots (Honeyclients)

*   [Capture-HPC-Linux](https://redmine.honeynet.org/projects/linux-capture-hpc/wiki)
*   [Capture-HPC-NG (⭐11)](https://github.com/CERT-Polska/HSN-Capture-HPC-NG)
*   [Capture-HPC](https://projects.honeynet.org/capture-hpc) - High interaction client honeypot (also called honeyclient).
*   [CWSandbox / GFI Sandbox](https://www.gfi.com/products-and-solutions/all-products)
*   [HoneyBOT](http://www.atomicsoftwaresolutions.com/)
*   [HoneyC](https://projects.honeynet.org/honeyc)
*   [HoneySpider Network (⭐29)](https://github.com/CERT-Polska/hsn2-bundle) - Highly-scalable system integrating multiple client honeypots to detect malicious websites.
*   [HoneyWeb](https://code.google.com/archive/p/gsoc-honeyweb/) - Web interface created to manage and remotely share Honeyclients resources.
*   [Jsunpack-n (⭐169)](https://github.com/urule99/jsunpack-n)
*   [MonkeySpider](http://monkeyspider.sourceforge.net)
*   [PhoneyC (⭐26)](https://github.com/honeynet/phoneyc) - Python honeyclient (later replaced by Thug).
*   [Pwnypot](https://github.com/shjalayeri/pwnypot) - High Interaction Client Honeypot.
*   [Rumal](https://github.com/thugs-rumal/) - Thug's Rumāl: a Thug's dress and weapon.
*   [Shelia](https://www.cs.vu.nl/~herbertb/misc/shelia/) - Client-side honeypot for attack detection.
*   [Thug Distributed Task Queuing](https://thug-distributed.readthedocs.io/en/latest/index.html)
*   [Thug](https://buffer.github.io/thug/) - Python-based low-interaction honeyclient.
*   [Trigona](https://www.honeynet.org/project/Trigona)
*   [URLQuery](https://urlquery.net/)
*   [YALIH (Yet Another Low Interaction Honeyclient) (⭐68)](https://github.com/Masood-M/yalih) - Low-interaction client honeypot designed to detect malicious websites through signature, anomaly, and pattern matching techniques.

### Honeytokens

*   [AgentDecoy (⭐2)](https://github.com/KyleClouthier/agentdecoy) - Web decoys and honeytokens for the AI-agent era: fake .env files, AI API keys, MCP configs and admin logins that log and label scripts versus AI agents (Express, Next.js, Cloudflare Workers, Firebase, PHP).
*   [BaitGuard (⭐3)](https://github.com/socialtommy/BaitGuard) - Windows bait-file guard that plants decoy wallets, browser credential stores and documents, and freezes any process that touches them.
*   [CanaryTokens (⭐2.3k)](https://github.com/thinkst/canarytokens) - Self-hostable honeytoken generator and reporting dashboard; demo version available at CanaryTokens.org.
*   [Compass (⭐0)](https://github.com/beamreach-ai/compass) - Plants honeytokens (decoy AWS IAM keys, database passwords, SSH keys, S3 objects) in AWS workloads as Terraform pull requests and alerts when one is used; see the [guide to AWS canary credentials](https://beamreach.ai/docs/aws-canary-credentials.html).
*   [dcept (⭐503)](https://github.com/secureworks/dcept) - Tool for deploying and detecting use of Active Directory honeytokens.
*   [Decoy (⭐0)](https://github.com/nizartuanku/decoy) - Self-hosted canary tokens and honeypot services in a single Go binary; web tokens, document beacons, and traps that log every credential tried.
*   [decoy-kit (⭐0)](https://github.com/falsetrailhq/decoy-kit) - Self-hosted generator and listener for honeytoken files (.env, kubeconfig, MCP client config, .git-credentials, .npmrc, SSH config) that alert when their credentials are used against your own domain.
*   [Honeybits (⭐280)](https://github.com/0x4D31/honeybits) - Simple tool designed to enhance the effectiveness of your traps by spreading breadcrumbs and honeytokens across your production servers and workstations to lure the attacker toward your honeypots.
*   [HoneyLambda (⭐527)](https://github.com/0x4D31/honeylambda) - Simple, serverless application designed to create and monitor URL honeytokens, on top of AWS Lambda and Amazon API Gateway.
*   [Honeytokens as Code (⭐2)](https://github.com/Dradradre/honeytokens-as-code) - MCP server, agent skill and CLI that let AI coding agents plant AWS canary keys and webhook honeytokens in repositories, with CloudTrail, Slack and Discord alerts.
*   [honeyku (⭐65)](https://github.com/0x4D31/honeyku) - Heroku-based web honeypot that can be used to create and monitor fake HTTP endpoints (i.e. honeytokens).
*   [Lure (⭐9)](https://github.com/SilentMesh-Systems/Lure) - Self-hosted credential honeytokens that alert when a decoy credential is used.
*   [Tracebit Community Edition](https://tracebit.com/) - Online free canary tokens (AWS, SSH, Email, Web).

### Anti-Honeypot / Honeypot Detection

*   [canarytokendetector (⭐27)](https://github.com/referefref/canarytokendetector) - Tool for detection and nullification of Thinkst CanaryTokens.
*   [honeydet (⭐118)](https://github.com/referefref/honeydet) - Signature based honeypot detector tool written in Golang.
*   [kippo\_detect (⭐60)](https://github.com/andrew-morris/kippo_detect) - Offensive component that detects the presence of the kippo honeypot.
*   [potsnitch (⭐14)](https://github.com/f0rw4rd/potsnitch) - Honeypot detection toolkit with protocol fingerprinting for 25+ honeypot types.

### Dynamic Deception and Moving Target Defense

*   [howls-moving-docker (⭐4)](https://github.com/referefref/howls-moving-docker) - Moving target defence orchestration for Docker containers.
*   [Mimicry (⭐62)](https://github.com/chaitin/mimicry) - Dynamic deception tool that actively deceives an attacker during exploitation and post-exploitation.
*   [proxmox-moving-castle (⭐4)](https://github.com/referefref/proxmox-moving-castle) - Moving target defence orchestration for Proxmox LXC containers and VMs.
*   [sinon (⭐85)](https://github.com/referefref/sinon) - Automates burn-in of Windows deception hosts (user personalisation, application installs, web browsing) so they look lived-in.

### Other and Specialty Honeypots

*   [arctic-swallow (⭐3)](https://github.com/ajackal/arctic-swallow) - Low interaction honeypot.
*   [Bluepot (⭐279)](https://github.com/andrewmichaelsmith/bluepot) - Bluetooth honeypot.
*   [ciscoasa\_honeypot (⭐55)](https://github.com/cymmetria/ciscoasa_honeypot) - A low interaction honeypot for the Cisco ASA component capable of detecting CVE-2018-0101, a DoS and remote code execution vulnerability.
*   [CitrixHoneypot (⭐120)](https://github.com/MalwareTech/CitrixHoneypot) - Detect and log CVE-2019-19781 scan and exploitation attempts.
*   [Damn Simple Honeypot (DSHP) (⭐18)](https://github.com/naorlivne/dshp) - Honeypot framework with pluggable handlers.
*   [dicompot (⭐29)](https://github.com/nsmfoo/dicompot) - DICOM Honeypot.
*   [Droidbox](https://github.com/pjlopez/droidbox) - Dynamic analysis of Android apps.
*   [FortiGate SSL-VPN Honeypot (⭐13)](https://github.com/PeterGabaldon/Fortigate.VPN-SSL.Honeypot) - Mimics FortiGate SSL-VPN devices to capture brute-force attempts, symlink exploit probes, and malicious IP telemetry.
*   [fapro (⭐1.6k)](https://github.com/fofapro/fapro) - Fake Protocol Server.
*   [glutton (⭐315)](https://github.com/mushorg/glutton) - All eating honeypot.
*   [go-HoneyPot (⭐49)](https://github.com/Mojachieee/go-HoneyPot) - Honeypot server written in Go.
*   [go-emulators (⭐12)](https://github.com/kingtuna/go-emulators) - Honeypot Golang emulators.
*   [Heralding (⭐400)](https://github.com/johnnykv/heralding) - Credentials catching honeypot.
*   [HoneyWRT (⭐25)](https://github.com/CanadianJeff/honeywrt) - Low interaction Python honeypot designed to mimic services or ports that might get targeted by attackers.
*   [HoneySat (⭐1)](https://github.com/HoneySat/honeysat-deploy) - Mimics multiple satellite missions.
*   [Honeypot (Discord) (⭐381)](https://github.com/RiskyMH/Honeypot) - A Discord honeypot that uses decoy channels to detect and automatically remove malicious accounts.
*   [Hontel (⭐165)](https://github.com/stamparm/hontel) - Telnet Honeypot.
*   [imap-honey (⭐26)](https://github.com/yvesago/imap-honey) - IMAP honeypot written in Golang.
*   [IPP Honey](https://gitlab.com/bontchev/ipphoney) - A honeypot for the Internet Printing Protocol.
*   [KFSensor](http://www.keyfocus.net/kfsensor/) - Windows based honeypot Intrusion Detection System (IDS).
*   [LaBrea](http://labrea.sourceforge.net/labrea-info.html) - Takes over unused IP addresses, and creates virtual servers that are attractive to worms, hackers, and other denizens of the Internet. ⚠ site down, see Historic
*   [Log4Pot (⭐94)](https://github.com/thomaspatzke/Log4Pot) - A honeypot for the Log4Shell vulnerability (CVE-2021-44228).
*   [Masscanned (⭐141)](https://github.com/ivre/masscanned) - Let's be scanned. A low-interaction honeypot focused on network scanners and bots. It integrates very well with IVRE to build a self-hosted alternative to GreyNoise.
*   [medpot (⭐27)](https://github.com/schmalle/medpot) - HL7 / FHIR honeypot.
*   [miniprint (⭐202)](https://github.com/sa7mon/miniprint) - A medium interaction printer honeypot.
*   [MTPot (⭐106)](https://github.com/Cymmetria/MTPot) - Open Source Telnet Honeypot, focused on Mirai malware.
*   [mwcollectd](https://www.openhub.net/p/mwcollectd) - Versatile malware collection daemon, uniting the best features of nepenthes and honeytrap.
*   [NOVA (⭐82)](https://github.com/DataSoft/Nova) - Uses honeypots as detectors, looks like a complete system.
*   [OpenCanary (⭐3.2k)](https://github.com/thinkst/opencanary) - Modular and decentralised honeypot daemon that runs several canary versions of services that alerts when a service is (ab)used.
*   [OpenFlow Honeypot (OFPot) (⭐25)](https://github.com/upa/ofpot) - Redirects traffic for unused IPs to a honeypot, built on POX.
*   [portlurker (⭐35)](https://github.com/bartnv/portlurker) - Port listener in Rust with protocol guessing and safe string display.
*   [proxea (⭐3)](https://github.com/proxea/proxea) - Self-hosted defensive reverse proxy built on active deception: honeypot paths, canary URLs, credential canaries, ghost tarpits, and an infinite poison maze for hostile crawlers.
*   [SIREN (⭐15)](https://github.com/blaverick62/SIREN) - Semi-Intelligent HoneyPot Network - HoneyNet Intelligent Virtual Environment.
*   [TelnetHoney (⭐2)](https://github.com/balte/TelnetHoney) - Simple telnet honeypot.
*   [UDPot Honeypot (⭐50)](https://github.com/jekil/UDPot) - Simple UDP/DNS honeypot scripts.
*   [Yet Another Fake Honeypot (YAFH) (⭐10)](https://github.com/fnzv/YAFH) - Simple honeypot written in Go.

### Botnet C2 Tools

*   [dnsMole](https://code.google.com/archive/p/dns-mole/) - Analyses DNS traffic and potentially detect botnet command and control server activity, along with infected hosts.
*   [Hale (⭐201)](https://github.com/pjlantz/Hale) - Botnet command and control monitor.

## Threat Intelligence Feeds

*   [BlackDome](https://blackdome.ai/products/threat-intel) - Attacker IP blocklist from BlackDome's own honeypots, as plain text or JSON. Free with an account, 72 hours behind live; live data is paid. The IP lookup and attack map need no account.
*   [CyberBriefing IOC Feeds API](https://cyberbriefing.info) - REST API with 63K+ active IOCs from 20+ feeds. Useful for cross-referencing honeypot-captured IPs and domains against known malicious indicators. Free tier available. ⚠ site unreachable when checked
*   [jamesbrine.com.au](https://www.jamesbrine.com.au) - CVE exploitation intelligence, daily IP threat feeds and STIX2 reports from a global honeypot sensor network.
*   [OffSeq Mirage Feed](https://feeds.offseq.com/) - Free daily attacker IPs, exploited CVEs, payload URLs and fingerprints from the OffSeq Mirage honeypot fleet, in firewall, SIEM, STIX 2.1 and MISP formats, CC BY 4.0.
*   [SiberKapan](https://siberkapan.org) - Open-source threat intelligence platform operating its own honeypot network (HoneypotKapan) alongside FortiGate and nginx sensors, focused on threats targeting Turkish infrastructure. Official MISP default feed provider. Free IP/domain/malware-hash feeds in MISP, TAXII, STIX, TXT and JSON formats.

## Deployment and Management Platforms

*   [Community Honey Network](https://communityhoneynetwork.readthedocs.io/en/stable/) - CHN aims to make deployments of honeypots and honeypot management tools easy and flexible. The default deployment method uses Docker Compose and Docker to deploy with a few simple commands.
*   [Dataforge Honeypot (⭐0)](https://github.com/carlvon1800/honeypot-detector) - Simple and effective honeypot system with real world penetration test experience. Single node at no charge.
*   [Deceptionfield (⭐0)](https://github.com/ahmadjehad2000/deceptionfield) - Self-hosted, multi-tenant deception platform with network and endpoint decoys, canary tokens and honey cloud and identity credentials.
*   [DemonHunter (⭐62)](https://github.com/RevengeComing/DemonHunter) - Low interaction honeypot server.
*   [Docker honeynet (⭐22)](https://github.com/sreinhardt/Docker-Honeynet) - Several Honeynet tools set up for Docker containers.
*   [Dockerpot (⭐152)](https://github.com/mrschyte/dockerpot) - Docker based honeypot.
*   [honey\_ports (⭐9)](https://github.com/run41/honey_ports) - Very simple but effective docker deployed honeypot to detect port scanning in your environment.
*   [honeyfs (⭐9)](https://github.com/referefref/honeyfs) - Tool to create artificial file systems for medium/high interaction honeypots.
*   [HoneyWire (⭐123)](https://github.com/andreicscs/HoneyWire) - A fully distributed, self-hosted, zero-agent deception platform built on hardened distroless containers. Turn any linux box into a canary in under 60 seconds.
*   [Manuka (⭐26)](https://github.com/andrewmichaelsmith/manuka) - Docker based honeypot (Dionaea and Kippo).
*   [Melissae (⭐14)](https://github.com/ilostmypassword/Melissae-Honeypot-Framework) - Self-hosted honeypot fleet with distributed sensors (SSH, Telnet, FTP, HTTP, Modbus, MQTT and CVE decoys) reporting over mTLS to a central manager with rule-based scoring, attacker campaign clustering, shell session replay and STIX 2.1 export.
*   [mhn-core-docker (⭐35)](https://github.com/MattCarothers/mhn-core-docker) - Core elements of the Modern Honey Network implemented in Docker.
*   [Modern Honey Network](https://github.com/threatstream/mhn) - Multi-snort and honeypot sensor management, uses a network of VMs, small footprint SNORT installations, stealthy dionaeas, and a centralized server for management.
*   [PHARM](http://www.nepenthespharm.com/) - Manage, report, and analyze your distributed Nepenthes instances.
*   [T-Pot (⭐9.9k)](https://github.com/dtag-dev-sec/tpotce) - All in one honeypot appliance from telecom provider Deutsche Telekom. *(moved out of "Low interaction honeypot")*
*   [Trapster Community (⭐175)](https://github.com/0xBallpoint/trapster-community) - Modular and easy to install Python Honeypot, with comprehensive alerting. *(fixed "Commmunity" typo)*

## Data Collection and Sharing

*   [cowrie2neo](#) - see SSH Honeypots (cross-listed).
*   [HPFeeds (⭐219)](https://github.com/rep/hpfeeds/) - Lightweight authenticated publish-subscribe protocol.
*   [HPfriends](http://hpfriends.honeycloud.net/#/home) - Honeypot data-sharing platform.
    *   [hpfriends - real-time social data-sharing](https://heipei.io/sigint-hpfriends/) - Presentation about HPFriends feed system
*   [Kippo-Malware](https://bruteforcelab.com/kippo-malware) - Python script that will download all malicious files stored as URLs in a Kippo SSH honeypot database.
    *   [Kippo2ElasticSearch](https://bruteforcelab.com/kippo2elasticsearch) - Python script to transfer data from a Kippo SSH honeypot MySQL database to an ElasticSearch instance (server or cluster).
*   [Kippo2MySQL](https://bruteforcelab.com/kippo2mysql) - Extracts some very basic stats from Kippo's text-based log files and inserts them in a MySQL database.
*   [LongTail Log Analysis @ Marist College](#) - see SSH Honeypots (cross-listed).

## Honeyd Tools

*   Honeyd plugin
    *   [Honeycomb](http://www.icir.org/christian/honeycomb/) - Automated signature creation using honeypots.
*   Honeyd stats
    *   [Honeydsum.pl (⭐398)](https://github.com/DataSoft/Honeyd/blob/master/scripts/misc/honeydsum-v0.3/honeydsum.pl)

*(plus [Honeyd (⭐14)](https://github.com/provos/honeyd) itself*

## Network and Artifact Analysis

*   Sandbox
    *   [Argos](http://www.few.vu.nl/argos/) - Emulator for capturing zero-day attacks.
    *   [COMODO automated sandbox](https://help.comodo.com/topic-72-1-451-4768-.html)
    *   [Cuckoo](https://cuckoosandbox.org/) - Leading open source automated malware analysis system.
    *   [dorothy2 (⭐197)](https://github.com/m4rco-/dorothy2) - Malware/botnet analysis framework written in Ruby.
    *   [imalse (⭐13)](https://github.com/hbhzwj/imalse) - Integrated MALware Simulator and Emulator.
    *   [libemu (⭐154)](https://github.com/buffer/libemu) - Shellcode emulation library, useful for shellcode detection.
    *   [Pylibemu (⭐128)](https://github.com/buffer/pylibemu) - Libemu Cython wrapper.
    *   [RFISandbox](https://monkey.org/~jose/software/rfi-sandbox/) - PHP 5.x script sandbox built on top of [funcall](https://pecl.php.net/package/funcall).
*   Sandbox-as-a-Service
    *   [Hybrid Analysis](https://www.hybrid-analysis.com) - Free malware analysis service powered by Payload Security that detects and analyzes unknown threats using a unique Hybrid Analysis technology.
    *   [Joebox Cloud](https://jbxcloud.joesecurity.org/login) - Analyzes the behavior of malicious files including PEs, PDFs, DOCs, PPTs, XLSs, APKs, URLs and MachOs on Windows, Android and Mac OS X for suspicious activities.
    *   [malwr.com](https://malwr.com/) - Free malware analysis service and community.
    *   [VirusTotal](https://www.virustotal.com/) - Analyze suspicious files and URLs to detect types of malware, and automatically share them with the security community.
*   System instrumentation
    *   [Fibratus (⭐2.6k)](https://github.com/rabbitstack/fibratus) - Tool for exploration and tracing of the Windows kernel.
    *   [Frida](https://www.frida.re) - Inject JavaScript to explore native apps on Windows, Mac, Linux, iOS and Android.
    *   [Sysdig](https://sysdig.com/opensource/) - Open source, system-level exploration allows one to capture system state and activity from a running GNU/Linux instance, then save, filter, and analyze the results.
*   Network and traffic analysis
    *   [mitmproxy](https://mitmproxy.org/) - Allows traffic flows to be intercepted, inspected, modified, and replayed.
    *   [Tracexploit](https://code.google.com/archive/p/tracexploit/) - Replay network packets.
*   Log anonymizer
    *   [LogAnon](https://code.google.com/archive/p/loganon/) - Log anonymization library that helps having anonymous logs consistent between logs and network captures.
*   VM monitoring and tools
    *   [Antivmdetect (⭐783)](https://github.com/nsmfoo/antivmdetection) - Script to create templates to use with VirtualBox to make VM detection harder.
    *   [VMCloak (⭐529)](https://github.com/hatching/vmcloak) - Automated Virtual Machine Generation and Cloaking for Cuckoo Sandbox.
    *   [vmitools](http://libvmi.com/) - C library with Python bindings that makes it easy to monitor the low-level details of a running virtual machine.
*   Passive network audit framework parser
    *   [Passive Network Audit Framework (pnaf) (⭐32)](https://github.com/jusafing/pnaf) - Framework that combines multiple passive and automated analysis techniques in order to provide a security assessment of network platforms.
*   Mobile analysis
    *   [Androguard (⭐6.5k)](https://github.com/androguard/androguard) - Reverse engineering, Malware and goodware analysis of Android applications and more.
    *   [APKinspector (⭐858)](https://github.com/honeynet/apkinspector/) - Powerful GUI tool for analysts to analyze the Android applications.
*   Binary debugger
    *   [Hexgolems - Pint Debugger Backend (⭐33)](https://github.com/hexgolems/pint) - Debugger backend and LUA wrapper for PIN.
    *   [Hexgolems - Schem Debugger Frontend (⭐141)](https://github.com/hexgolems/schem) - Debugger frontend.
*   File carving
    *   [TestDisk & PhotoRec](https://www.cgsecurity.org/wiki/TestDisk_Download)

## Data Tools

*   Front Ends
    *   [DionaeaFR (⭐68)](https://github.com/rubenespadas/DionaeaFR) - Front Web to Dionaea low-interaction honeypot.
    *   [Django-kippo](https://github.com/jedie/django-kippo) - Django App for kippo SSH Honeypot.
    *   [honeyalarmg2](https://github.com/schmalle/honeyalarmg2) - Simplified UI for showing honeypot alarms.
    *   [honeypotDisplay (⭐4)](https://github.com/Joss-Steward/honeypotDisplay) - Flask website which displays data gathered from an SSH Honeypot.
    *   [Shockpot-Frontend (⭐4)](https://github.com/GovCERT-CZ/Shockpot-Frontend) - Full featured script to visualize statistics from a Shockpot honeypot.
    *   [Tango (⭐255)](https://github.com/aplura/Tango) - Honeypot Intelligence with Splunk.
    *   [Wordpot-Frontend (⭐6)](https://github.com/GovCERT-CZ/Wordpot-Frontend) - Full featured script to visualize statistics from a Wordpot honeypot.
*   Visualization
    *   [Acapulco (⭐12)](https://github.com/hgascon/acapulco) - Automated Attack Community Graph Construction.
    *   [Afterglow](http://afterglow.sourceforge.net/)
    *   [Afterglow Cloud (⭐18)](https://github.com/ayrus/afterglow-cloud)
    *   [Glastopf Analytics (⭐4)](https://github.com/katkad/Glastopf-Analytics) - Easy honeypot statistics.
    *   [HpfeedsHoneyGraph (⭐16)](https://github.com/yuchincheng/HpfeedsHoneyGraph) - Visualization app to visualize hpfeeds logs.
    *   [HoneyMalt (⭐15)](https://github.com/SneakersInc/HoneyMalt) - Maltego tranforms for mapping Honeypot systems.
    *   [HoneyMap (⭐229)](https://github.com/fw42/honeymap) - Real-time websocket stream of GPS events on a fancy SVG world map.
    *   [HoneyStats](https://sourceforge.net/projects/honeystats/) - Statistical view of the recorded activity on a Honeynet.
    *   [IVRE (⭐4.2k)](https://github.com/ivre/ivre) - Network recon framework, published by @cea-sec & @ANSSI-FR. Build your own, self-hosted and fully-controlled alternatives to Criminalip / Shodan / ZoomEye / Censys and GreyNoise, run your Passive DNS service, collect and analyse network intelligence from your sensors, and much more!
    *   [Kippo-Graph](https://bruteforcelab.com/kippo-graph) - Full featured script to visualize statistics from a Kippo SSH honeypot.
    *   [Kippo stats (⭐19)](https://github.com/mfontani/kippo-stats) - Mojolicious app to display statistics for your kippo SSH honeypot.
    *   [ovizart (⭐50)](https://github.com/oguzy/ovizart) - Visual analysis for network traffic.
    *   [SSH-Radar (⭐3)](https://github.com/antonsatt/ssh-radar) - Real-time monitoring and visualization of failed SSH login attempts with geolocation and Grafana dashboards.
    *   [The Intelligent HoneyNet (⭐65)](https://github.com/jpyorre/IntelligentHoneyNet) - Create actionable information from honeypots.
*   Datasets
    *   [Bear Builds Honeynet (⭐0)](https://github.com/beartester34/bearbuilds-honeynet) - One year of scrubbed honeypot events from a single sensor (SSH, MySQL, VPN and web panels, plus emulated AI and developer tools such as Ollama, MCP and the Docker and Kubernetes APIs), with IP blocklists and credential wordlists, under CC BY 4.0.

## Historic / Unmaintained

*   [Amun](http://amunhoney.sourceforge.net) - Vulnerability emulation honeypot. ⚠ site down
*   [Bait and Switch](http://baitnswitch.sourceforge.net) - Redirects all hostile traffic to a honeypot that is partially mirroring your production system. ⚠ site down
*   [Bifrozt (⭐6)](https://github.com/Ziemeck/bifrozt-ansible) - Automatic deploy bifrozt with ansible.
*   [Ghost-usb (⭐105)](https://github.com/honeynet/ghost-usb-honeypot) - Honeypot for malware that propagates via USB storage devices.
*   [HFlow2](https://projects.honeynet.org/hflow) - Data coalescing tool for honeynet/network analysis. ⚠ site down
*   [HIHAT](http://hihat.sourceforge.net/) - Transform arbitrary PHP applications into web-based high-interaction Honeypots. ⚠ site down
*   [honeytrap (original) (⭐97)](https://github.com/tillmannw/honeytrap) - Low-interaction honeypot and network security tool written to catch attacks against TCP and UDP services. Superseded by honeytrap/honeytrap.
*   [Honeyperl](https://sourceforge.net/projects/honeyperl/) - Honeypot software based in Perl with plugins developed for many functions like: wingates, telnet, squid, smtp, etc.
*   [Honeymole](https://web.archive.org/web/20100326040550/http://www.honeynet.org.pt:80/index.php/HoneyMole) - Deploy multiple sensors that redirect traffic to a centralized collection of honeypots.
*   [HoneyDrive](https://www.honeynet.org/tags/honeydrive/)
*   [Honeywall](https://projects.honeynet.org/honeywall/)
*   [Google Hack Honeypot](http://ghh.sourceforge.net) - see Web Honeypots. ⚠ site down
*   \[KFSensor] - see Other and Specialty Honeypots (commercial, Windows).
*   [scada-honeynet](http://scadahoneynet.sourceforge.net) - Building Honeypots for Industrial Networks. ⚠ site down
*   [scada-honeynet (Digital Bond article)](http://www.digitalbond.com/blog/2007/07/24/scada-honeynet-article-in-infragard-publication/) - ⚠ site down
*   [Honeysink](http://www.honeynet.org/node/773) - Open source network sinkhole. ⚠ 404
*   [LaBrea](http://labrea.sourceforge.net/labrea-info.html) - ⚠ site down
*   [Conpot (old project site)](http://conpot.org/) - superseded by the GitHub repo in ICS/SCADA.
*   [Honeycomb](http://www.icir.org/christian/honeycomb/) - Automated signature creation using honeypots (site still up, project ancient).
*   [ipv6-attack-detector (⭐44)](https://github.com/mzweilin/ipv6-attack-detector/) - Google Summer of Code 2012 project, supported by The Honeynet Project organization.
*   [SentryPeer (⭐214)](https://github.com/sentrypeer/sentrypeer) - Protect your SIP Servers from bad actors. *(kept: actually active; move to Service Honeypots if preferred)*
*   [Artemnesia VoIP](https://github.com/) - SIP Server honeypot. 🔎 no link in source, please supply

## Guides

*   [T-Pot: A Multi-Honeypot Platform](https://dtag-dev-sec.github.io/mediator/feature/2015/03/17/concept.html)
*   [Honeypot (Dionaea and kippo) setup script (⭐83)](https://github.com/andrewmichaelsmith/honeypot-setup-script/)
*   [The Security Canary Maturity Model](https://tracebit.com/blog/the-security-canary-maturity-model)
*   [HoneypotFind (⭐5)](https://github.com/ryzetv7505/HoneypotFind) - Static analyses, YARA rules and IOC feeds from multi-protocol honeypot captures.
*   Deployment
    *   [Dionaea and EC2 in 20 Minutes](http://andrewmichaelsmith.com/2012/03/dionaea-honeypot-on-ec2-in-20-minutes/) - Tutorial on setting up Dionaea on an EC2 instance.
    *   [Using a Raspberry Pi honeypot to contribute data to DShield/ISC](https://isc.sans.edu/diary/22680) - The Raspberry Pi based system will allow us to maintain one code base that will make it easier to collect rich logs beyond firewall logs.
    *   [honeypotpi (⭐35)](https://github.com/free5ty1e/honeypotpi) - Script for turning a Raspberry Pi into a HoneyPot Pi.
    *   [Running a DNS Honeypot: 24 Hours of Data (⭐100)](https://github.com/tg12/dns-honeypot) - Unbound-based DNS honeypot with live public Prometheus/Loki/Grafana threat dashboards.
*   Research Papers
    *   [Honeypot research papers (⭐35)](https://github.com/shbhmsingh72/Honeypot-Research-Papers) - PDFs of research papers on honeypots.
    *   [vEYE](https://link.springer.com/article/10.1007%2Fs10115-008-0137-3) - Behavioral footprinting for self-propagating worm detection and profiling.
    *   [The Tularosa Study: An Experimental Design and Implementation to Quantify the Effectiveness of Cyber Deception](https://www.osti.gov/servlets/purl/1524844)
    *   ['It's Not Paranoia If They're Really After You': When Announcing Deception Technology Can Change Attacker Decisions](https://scholarspace.manoa.hawaii.edu/items/88cd00a5-914f-456e-a322-01c22fd5b7d7)
    *   [Warden Lab Notes (⭐0)](https://github.com/oumuamuawarden/warden-lab-notes) - High-interaction honeypot study with aggregate data and a redacted replay of AI agent activity.
    *   [When to Deceive: A Cross-Layer Stackelberg Game Framework for Strategic Timing of Cyber Deception](https://arxiv.org/pdf/2505.21244)
    *   [What scanners look for on a new website](https://cybersecurity.acidripp.com/en/research/what-scanners-look-for/) - Web honeypot observations covering the files automated scanners request and how those requests are counted.

