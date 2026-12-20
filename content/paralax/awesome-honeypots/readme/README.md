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

*   [Awesome Honeypots ](#awesome-honeypots-)
*   [Contents](#contents)
    *   [Related Lists](#related-lists)
    *   [Honeypots](#honeypots)
    *   [Honeyd Tools](#honeyd-tools)
    *   [Network and Artifact Analysis](#network-and-artifact-analysis)
    *   [Data Tools](#data-tools)
    *   [Guides](#guides)

## Related Lists

## Commercial Honepots

*   [Anantis TrapEye](https://anantis.io/) - Enterprise decoys emulating 10+ protocols (SSH with a sandboxed shell, SMB, RDP, FTP) with an AI tarpit to detect lateral movement.
*   [DECTRAX](https://dectrax.com) - Enterprise active cyber deception and distributed honeypot platform providing decoy services, canary credentials/tokens, automated containment, and high-fidelity threat telemetry.
*   [honerix](https://www.honerix.com) - Honerix is a distributed system for capturing web-based attacks. Honerix works by simulating vulnerable applications, with the goal of pushing attackers into deploying their malicious payload.
*   [OffSeq Mirage](https://mirage.offseq.com) - Honeypot console for sensors on your own network, with attacker clustering, campaign attribution, session replay and fleet-wide context. Free plan with one honeypot.
*   [Whatoblock](https://whatoblock.com/) - Commercial network of HoneyBot sensors (HTTP/S, SMB, SSH, RDP, Telnet) that classifies attacking IPs as scanners, botnet C2, proxies, Tor exits and DDoS sources and publishes them as firewall-ready blocklists. Free tier available.

## <a name="honeypots"></a> Honeypots

*   [awesome-pcaptools (⭐3.5k)](https://github.com/caesar0301/awesome-pcaptools) - Useful in network traffic analysis.
*   [awesome-malware-analysis (⭐15k)](https://github.com/rshipp/awesome-malware-analysis) - Some overlap here for artifact analysis.
*   [CyberBriefing IOC Feeds API](https://cyberbriefing.info) - REST API with 63K+ active IOCs from 20+ feeds. Useful for cross-referencing honeypot-captured IPs and domains against known malicious indicators. Free tier available.
*   [OffSeq Mirage Feed](https://feeds.offseq.com/) - Free daily attacker IPs, exploited CVEs, payload URLs and fingerprints from the OffSeq Mirage honeypot fleet, in firewall, SIEM, STIX 2.1 and MISP formats, CC BY 4.0.
*   [SiberKapan](https://siberkapan.org) - Open-source threat intelligence platform operating its own honeypot network (HoneypotKapan) alongside FortiGate and nginx sensors, focused on threats targeting Turkish infrastructure. Official MISP default feed provider. Free IP/domain/malware-hash feeds in MISP, TAXII, STIX, TXT and JSON formats.

## Honeypots

*   Database Honeypots
    *   [Acra (⭐1.5k)](https://github.com/cossacklabs/acra) - Effective SQL database protection suite: strong selective encryption, SQL injections prevention, intrusion detection system based on using honeypots/poison records in the database.

    *   [Delilah](https://github.com/Novetta/delilah) - An Elasticsearch Honeypot written in Python.

    *   [ESPot (⭐28)](https://github.com/mycert/ESPot) - An Elasticsearch honeypot written in NodeJS, to capture every attempts to exploit CVE-2014-3120.

    *   [Elastic honey (⭐193)](https://github.com/jordan-wright/elastichoney) - A Simple Elasticsearch Honeypot.

    *   [Hedgerow (⭐1)](https://github.com/benc-data/hedgerow) - Field-level encryption proxy for PostgreSQL and MongoDB that sends a webhook alert when planted canary records are read.

    *   [HoneyMysql](https://github.com/xiaoxiaoleo/HoneyMysql) - A simple Mysql honeypot project.

    *   [MongoDB-HoneyProxy (⭐92)](https://github.com/Plazmaz/MongoDB-HoneyProxy) - A MongoDB honeypot proxy.

    *   [NoSQLpot (⭐104)](https://github.com/torque59/nosqlpot) - The NoSQL Honeypot Framework.

    *   [mysql-honeypotd (⭐39)](https://github.com/sjinks/mysql-honeypotd) - Low interaction MySQL honeypot written in C.

    *   [MysqlPot (⭐22)](https://github.com/schmalle/MysqlPot) - A mysql honeypot, still very very early stage.

    *   [pghoney (⭐20)](https://github.com/betheroot/pghoney) - Low-interaction Postgres Honeypot.

    *   [sticky\_elephant (⭐13)](https://github.com/betheroot/sticky_elephant) - medium interaction postgresql honeypot.

    *   [Delilah (⭐25)](https://github.com/SecurityTW/delilah) - Elasticsearch Honeypot written in Python (originally from Novetta).

    *   [ESPot (⭐28)](https://github.com/mycert/ESPot) - Elasticsearch honeypot written in NodeJS, to capture every attempts to exploit CVE-2014-3120.

    *   [ElasticPot](https://gitlab.com/bontchev/elasticpot) - An Elasticsearch Honeypot.

    *   [Elastic honey (⭐193)](https://github.com/jordan-wright/elastichoney) - Simple Elasticsearch Honeypot.

    *   [MongoDB-HoneyProxy (⭐92)](https://github.com/Plazmaz/MongoDB-HoneyProxy) - MongoDB honeypot proxy.

    *   [NoSQLpot (⭐104)](https://github.com/torque59/nosqlpot) - Honeypot framework built on a NoSQL-style database.

    *   [mysql-honeypotd (⭐39)](https://github.com/sjinks/mysql-honeypotd) - Low interaction MySQL honeypot written in C.

    *   [MysqlPot (⭐22)](https://github.com/schmalle/MysqlPot) - MySQL honeypot, still very early stage.

    *   [pghoney (⭐20)](https://github.com/betheroot/pghoney) - Low-interaction Postgres Honeypot.

    *   [sticky\_elephant (⭐13)](https://github.com/betheroot/sticky_elephant) - Medium interaction postgresql honeypot.

    *   [RedisHoneyPot (⭐25)](https://github.com/cypwnpwnsocute/RedisHoneyPot) - High Interaction Honeypot Solution for Redis protocol.

*   Blockchain honeypots
    *   [Ethereum-honey-pot (⭐13)](https://github.com/jeremyfritzen/Ethereum-honey-pot) - Tool hacking-back hackers who tried to steal tokens.

*   Web honeypots

    *   [Krawl (⭐858)](https://github.com/BlessedRebuS/Krawl) - Lightweight deception server and anti‑crawler that deploys realistic fake web applications with low‑hanging vulnerabilities and randomly generated decoy data.
    *   [Cloud Active Defense (⭐112)](https://github.com/SAP/cloud-active-defense?tab=readme-ov-file) - Cloud active defense lets you deploy decoys right into your cloud applications, putting adversaries into a dilemma: to hack or not to hack?
    *   [Express honeypot (⭐21)](https://github.com/christophe77/express-honeypot) - RFI & LFI honeypot using nodeJS and express.
    *   [EoHoneypotBundle (⭐39)](https://github.com/eymengunay/EoHoneypotBundle) - Honeypot type for Symfony2 forms.
    *   [FCaptcha (⭐308)](https://github.com/WebDecoy/FCaptcha) - Self-hosted CAPTCHA that acts as an inline honeypot, detecting bots and vision AI agents through 40+ behavioral signals, headless browser fingerprinting, and SHA-256 proof of work.
    *   [Glastopf (⭐608)](https://github.com/mushorg/glastopf) - Web Application Honeypot.
    *   [Google Hack Honeypot](http://ghh.sourceforge.net) - Designed to provide reconnaissance against attackers that use search engines as a hacking tool against your resources.
    *   [HellPot (⭐1.2k)](https://github.com/yunginnanet/HellPot) - Honeypot that tries to crash the bots and clients that visit it's location.
    *   [iis-honeypot (⭐0)](https://github.com/gncnpk/nemesiis-honeypot) - Low-interaction IIS honeypot for NemesIIS CVE-2026-142748, logs exploit attempts as JSON, publishes IoCs and sample logs, optional AbuseIPDB/Spamhaus reporting.
    *   [Laravel Application Honeypot (⭐437)](https://github.com/msurguy/Honeypot) - Simple spam prevention package for Laravel applications.
    *   [Lophiid (⭐30)](https://github.com/mrheinen/lophiid/) - Distributed web application honeypot to interact with large scale exploitation attempts.
    *   [Nodepot (⭐50)](https://github.com/schmalle/Nodepot) - NodeJS web application honeypot.
    *   [PasitheaHoneypot (⭐5)](https://github.com/Marist-Innovation-Lab/PasitheaHoneypot) - RestAPI honeypot.
    *   [Servletpot (⭐17)](https://github.com/schmalle/servletpot) - Web application Honeypot.
    *   [Shadow Daemon](https://shadowd.zecure.org/overview/introduction/) - Modular Web Application Firewall / High-Interaction Honeypot for PHP, Perl, and Python apps.
    *   [StrutsHoneypot (⭐73)](https://github.com/Cymmetria/StrutsHoneypot) - Struts Apache 2 based honeypot as well as a detection module for Apache 2 servers.
    *   [TuringPot (⭐66)](https://github.com/tracebit-com/turingpot) - Web honeypot that detects AI agents and autonomous offensive frameworks by timing how quickly visitors solve puzzles, logging source IPs and JA4 fingerprints.
    *   [WebTrap (⭐68)](https://github.com/IllusiveNetworks-Labs/WebTrap) - Designed to create deceptive webpages to deceive and redirect attackers away from real websites.
    *   [agent-trap (⭐1)](https://github.com/iam1980/agent-trap) - Web deception kit that detects, fingerprints and attributes AI agents and scanners with a deterministic fake admin maze and per-visitor canary credentials (Docker, Express, Next.js, Cloudflare Workers).
    *   [basic-auth-pot (bap) (⭐56)](https://github.com/bjeborn/basic-auth-pot) - HTTP Basic Authentication honeypot.
    *   [bwpot (⭐30)](https://github.com/graneed/bwpot) - Breakable Web applications honeyPot.
    *   [django-admin-honeypot (⭐1.1k)](https://github.com/dmpayton/django-admin-honeypot) - Fake Django admin login screen to notify admins of attempted unauthorized access.
    *   [drupo (⭐59)](https://github.com/d1str0/drupot) - Drupal Honeypot.
    *   [flux (⭐7)](https://github.com/andrewmichaelsmith/flux) - Dynamic Web Honeypot with Canary Token Integration that is being actively maintained by LLMs.
    *   [galah (⭐684)](https://github.com/0x4D31/galah) - an LLM-powered web honeypot using the OpenAI API.
    *   [honeyhttpd (⭐55)](https://github.com/bocajspear1/honeyhttpd) - Python-based web server honeypot builder.
    *   [honeyup (⭐31)](https://github.com/LogoiLab/honeyup) - An uploader honeypot designed to look like poor website security.
    *   [MirageMesh (⭐5)](https://github.com/Parsa-Emami/Miragemesh) - Self-hosted HTTP honeypot monitoring with authenticated sensors, durable offline spooling, and scoped incident review.
    *   [modpot (⭐64)](https://github.com/referefref/modpot) - Modpot is a modular web application honeypot framework and management application written in Golang and making use of gin framework.
    *   [nginx-honeypot](https://github.com/GetPageSpeed/nginx-honeypot) - A simple honeypot based on NGINX configuration that logs and blocks bots scanning for vulnerabilities.
    *   [nginx-scanner-trap (⭐0)](https://github.com/gistrec/nginx-scanner-trap) - One-script honeypot for existing nginx servers: the first probe of paths like /.env or /.git gets the bot banned on all ports via fail2ban and nftables.
    *   [owa-honeypot (⭐69)](https://github.com/joda32/owa-honeypot) - A basic flask based Outlook Web Honey pot.
    *   [phpmyadmin\_honeypot (⭐70)](https://github.com/gfoss/phpmyadmin_honeypot) - Simple and effective phpMyAdmin honeypot.
    *   [shockpot](https://github.com/threatstream/shockpot) - WebApp Honeypot for detecting Shell Shock exploit attempts.
    *   [smart-honeypot (⭐18)](https://github.com/freak3dot/smart-honeypot) - PHP Script demonstrating a smart honey pot.
    *   Snare/Tanner - successors to Glastopf
        *   [Snare (⭐489)](https://github.com/mushorg/snare) - Super Next generation Advanced Reactive honeypot.
        *   [Tanner (⭐236)](https://github.com/mushorg/tanner) - Evaluating SNARE events.
    *   [stack-honeypot (⭐24)](https://github.com/CHH/stack-honeypot) - Inserts a trap for spam bots into responses.
    *   [tomcat-manager-honeypot (⭐12)](https://github.com/helospark/tomcat-manager-honeypot) - Honeypot that mimics Tomcat manager endpoints. Logs requests and saves attacker's WAR file for later study.
    *   WordPress honeypots
        *   [HonnyPotter (⭐36)](https://github.com/MartinIngesen/HonnyPotter) - WordPress login honeypot for collection and analysis of failed login attempts.
        *   [HoneyPress (⭐9)](https://github.com/kungfuguapo/HoneyPress) - Python based WordPress honeypot in a Docker container.
        *   [wp-smart-honeypot (⭐29)](https://github.com/freak3dot/wp-smart-honeypot) - WordPress plugin to reduce comment spam with a smarter honeypot.
        *   [WebDecoy (⭐1)](https://github.com/WebDecoy/wordpress-plugin) - Zero-configuration WordPress plugin with invisible honeypot fields, behavioral analysis, and SHA-256 proof-of-work challenges to detect bots, headless browsers, and automation frameworks.
        *   [wordpot (⭐190)](https://github.com/gbrindisi/wordpot) - WordPress Honeypot.
    *   [Python-Honeypot (⭐492)](https://github.com/OWASP/Python-Honeypot) - OWASP Honeypot, Automated Deception Framework.
    *   [Net Ward (⭐1)](https://github.com/Dragon-Lady/netward-standalone) - Local reverse proxy that answers known scanner probes with decoy responses and logs them, shielding small HTTP services.
    *   [sanadamaru (⭐0)](https://github.com/mamorune-com/sanadamaru) - Dependency-free decoy endpoints and fake API keys for Python ASGI/WSGI apps.

*   Service Honeypots
    *   [ADBHoney (⭐182)](https://github.com/huuck/ADBHoney) - Low interaction honeypot that simulates an Android device running Android Debug Bridge (ADB) server process.
    *   [AMTHoneypot](https://github.com/packetflare/amthoneypot) - Honeypot for Intel's AMT Firmware Vulnerability CVE-2017-5689.
    *   [cupspot-2024-47177 (⭐8)](https://github.com/referefref/cupspot-2024-47177) - CUPS (IPP) honeypot for detecting exploitation attempts against CVE-2024-47177.
    *   [ddospot (⭐64)](https://github.com/aelth/ddospot) - NTP, DNS, SSDP, Chargen and generic UDP-based amplification DDoS honeypot.
    *   [dionaea (⭐828)](https://github.com/DinoTools/dionaea) - Home of the dionaea honeypot.
    *   [dhp (⭐34)](https://github.com/ciscocsirt/dhp) - Simple Docker Honeypot server emulating small snippets of the Docker HTTP API.
    *   [DolosHoneypot (⭐4)](https://github.com/Marist-Innovation-Lab/DolosHoneypot) - SDN (software defined networking) honeypot.
    *   [Echidra (⭐4)](https://github.com/Qyleron/EchidraOSS) - Open-source multi-protocol honeypot with SSH, HTTP, FTP, and Telnet decoys, MITRE ATT\&CK-based attacker behavior classification, threat intelligence, and a live dashboard.
    *   [Ensnare (⭐68)](https://github.com/ahoernecke/ensnare) - Easy to deploy Ruby honeypot.
    *   [ESP-Watchtower (⭐31)](https://github.com/prasadabhishek/esp-watchtower) - Autonomous low-cost hardware sentinel and canary honeypot for ESP8266 emulating Telnet, HTTP, and RTSP services with LittleFS persistence and Discord alerting.
    *   [GenAIPot](https://github.com/ls1911/GenAIPot) - The first A.I based open source honeypot. supports POP3 and SMTP protocols and generates content using A.I based on user description.
    *   [Helix (⭐44)](https://github.com/Zeerg/helix-honeypot) - K8s API Honeypot with Active Defense Capabilities.
    *   [honeycomb\_plugins (⭐26)](https://github.com/Cymmetria/honeycomb_plugins) - Plugin repository for Honeycomb, the honeypot framework by Cymmetria.
    *   \[honeydb] (<https://honeydb.io/downloads>) - Multi-service honeypot that is easy to deploy and configure. Can be configured to send interaction data to to HoneyDB's centralized collectors for access via REST API.
    *   [honeyntp (⭐57)](https://github.com/fygrave/honeyntp) - NTP logger/honeypot.
    *   [honeypot-camera (⭐53)](https://github.com/alexbredo/honeypot-camera) - Observation camera honeypot.
    *   [honeypot-ftp (⭐34)](https://github.com/alexbredo/honeypot-ftp) - FTP Honeypot.
    *   [honeypots (⭐991)](https://github.com/qeeqbox/honeypots) - 25 different honeypots in a single pypi package! (dns, ftp, httpproxy, http, https, imap, mysql, pop3, postgres, redis, smb, smtp, socks5, ssh, telnet, vnc, mssql, elastic, ldap, ntp, memcache, snmp, oracle, sip and irc).
    *   [honeytrap (⭐1.3k)](https://github.com/honeytrap/honeytrap) - Advanced Honeypot framework written in Go that can be connected with other honeypot software.
    *   [HoneyPy (⭐471)](https://github.com/foospidy/HoneyPy) - Low interaction honeypot.
    *   [Honeygrove (⭐20)](https://github.com/UHH-ISS/honeygrove) - Multi-purpose modular honeypot based on Twisted.
    *   [Honeyport (⭐46)](https://github.com/securitygeneration/Honeyport) - Simple honeyport written in Bash and Python.
    *   [Honeyprint (⭐21)](https://github.com/glaslos/honeyprint) - Printer honeypot.
    *   [Lyrebird](https://hub.docker.com/r/lyrebird/honeypot-base/) - Modern high-interaction honeypot framework.
    *   [MICROS honeypot (⭐18)](https://github.com/Cymmetria/micros_honeypot) - Low interaction honeypot to detect CVE-2018-2636 in the Oracle Hospitality Simphony component of Oracle Hospitality Applications (MICROS).
    *   [node-ftp-honeypot (⭐6)](https://github.com/christophe77/node-ftp-honeypot) - FTP server honeypot in JS.
    *   [OpenAIPot (⭐28)](https://github.com/referefref/OpenAIPot) - OpenAI API compatible honeypot gateway that serves lure API keys and prompt injection to attackers while passing valid requests through.
    *   [PromptPot (⭐5)](https://github.com/ta-061/promptpot) - Low interaction honeypot imitating HTTP APIs of local LLM/AI services (Ollama, LM Studio, vLLM, Gradio, ComfyUI) and logging full requests including prompts, standalone or alongside T-Pot.
    *   [pyrdp (⭐1.8k)](https://github.com/gosecure/pyrdp) - RDP man-in-the-middle and library for Python 3 with the ability to watch connections live or after the fact.
    *   [rdppot (⭐71)](https://github.com/kryptoslogic/rdppot) - RDP honeypot
    *   [RDPy (⭐1.7k)](https://github.com/citronneur/rdpy) - Microsoft Remote Desktop Protocol (RDP) honeypot implemented in Python.
    *   [SMB Honeypot (⭐50)](https://github.com/r0hi7/HoneySMB) - High interaction SMB service honeypot capable of capturing wannacry-like Malware.
    *   [Spip-Go (⭐9)](https://github.com/honeylabshq/Spip-Go) - Network sensor written in Go that listens on all TCP ports and captures full attack payloads (TLS included), with low-interaction Redis and Telnet responders to elicit second-stage requests.
    *   [Tom's Honeypot (⭐26)](https://github.com/inguardians/toms_honeypot) - Low interaction Python honeypot.
    *   [Trapster Commmunity (⭐175)](https://github.com/0xBallpoint/trapster-community) - Modural and easy to install Python Honeypot, with comprehensive alerting
    *   [troje (⭐45)](https://github.com/dutchcoders/troje/) - Honeypot that runs each connection with the service within a separate LXC container.
    *   [WebLogic honeypot (⭐33)](https://github.com/Cymmetria/weblogic_honeypot) - Low interaction honeypot to detect CVE-2017-10271 in the Oracle WebLogic Server component of Oracle Fusion Middleware.
    *   [WhiteFace Honeypot (⭐6)](https://github.com/csirtgadgets/csirtg-honeypot) - Twisted based honeypot for WhiteFace.

*   Distributed Honeypots
    *   [Dataforge Honeypot (⭐0)](https://github.com/carlvon1800/honeypot-detector) - Simple and effective honeypot system with real world penetration test experience.  Single node at no charge.
    *   [Deceptionfield (⭐0)](https://github.com/ahmadjehad2000/deceptionfield) - Self-hosted, multi-tenant deception platform with network and endpoint decoys, canary tokens and honey cloud and identity credentials.
    *   [DemonHunter (⭐62)](https://github.com/RevengeComing/DemonHunter) - Low interaction honeypot server.
    *   [HoneyWire (⭐123)](https://github.com/andreicscs/HoneyWire) - A fully distributed, self-hosted, zero-agent deception platform built on hardened distroless containers. Turn any linux box into a canary in under 60 seconds.

*   Anti-honeypot stuff

    *   [canarytokendetector (⭐27)](https://github.com/referefref/canarytokendetector) - Tool for detection and nullification of Thinkst CanaryTokens
    *   [honeydet (⭐118)](https://github.com/referefref/honeydet) - Signature based honeypot detector tool written in Golang
    *   [kippo\_detect (⭐60)](https://github.com/andrew-morris/kippo_detect) - Offensive component that detects the presence of the kippo honeypot.
    *   [potsnitch (⭐14)](https://github.com/f0rw4rd/potsnitch) - Honeypot detection toolkit with protocol fingerprinting for 25+ honeypot types.

*   ICS/SCADA honeypots

    *   [Conpot (⭐1.6k)](https://github.com/mushorg/conpot) - ICS/SCADA honeypot.
    *   [GasPot (⭐151)](https://github.com/sjhilt/GasPot) - Veeder Root Gaurdian AST, common in the oil and gas industry.
    *   [SCADA honeynet](http://scadahoneynet.sourceforge.net) - Building Honeypots for Industrial Networks.
    *   [gridpot (⭐62)](https://github.com/sk4ld/gridpot) - Open source tools for realistic-behaving electric grid honeynets.
    *   [scada-honeynet](http://www.digitalbond.com/blog/2007/07/24/scada-honeynet-article-in-infragard-publication/) - Mimics many of the services from a popular PLC and better helps SCADA researchers understand potential risks of exposed control system devices.
    *   [HoneyPLC (⭐103)](https://github.com/sefcom/honeyplc) - Mimics multiple PLC devices, including Siemenens and Rockewell

*   Space/Satellite honeypots
    *   [HoneySat (⭐1)](https://github.com/HoneySat/honeysat-deploy) - Mimics multiple satellite missions

*   Other/random
    *   [Adaptive AI Honeypot System (⭐6)](https://github.com/Varunpoojari/Adaptive_AI_Honeypot_System) - ML-driven adaptive honeypot with attacker behavioural profiling and reinforcement learning.
    *   [ciscoasa\_honeypot (⭐55)](https://github.com/cymmetria/ciscoasa_honeypot) A low interaction honeypot for the Cisco ASA component capable of detecting CVE-2018-0101, a DoS and remote code execution vulnerability.
    *   [CitrixHoneypot (⭐120)](https://github.com/MalwareTech/CitrixHoneypot) - Detect and log CVE-2019-19781 scan and exploitation attempts.
    *   [Damn Simple Honeypot (DSHP) (⭐18)](https://github.com/naorlivne/dshp) - Honeypot framework with pluggable handlers.
    *   [dicompot (⭐29)](https://github.com/nsmfoo/dicompot) - DICOM Honeypot.
    *   [FortiGate SSL-VPN Honeypot (⭐13)](https://github.com/PeterGabaldon/Fortigate.VPN-SSL.Honeypot) - Mimics FortiGate SSL-VPN devices to capture brute-force attempts, symlink exploit probes, and malicious IP telemetry.
    *   [Honeypot (Discord) (⭐381)](https://github.com/RiskyMH/Honeypot) - A Discord honeypot that uses decoy channels to detect and automatically remove malicious accounts.
    *   [IPP Honey](https://gitlab.com/bontchev/ipphoney) - A honeypot for the Internet Printing Protocol.
    *   [Log4Pot (⭐94)](https://github.com/thomaspatzke/Log4Pot) - A honeypot for the Log4Shell vulnerability (CVE-2021-44228).
    *   [Masscanned (⭐141)](https://github.com/ivre/masscanned) - Let's be scanned. A low-interaction honeypot focused on network scanners and bots. It integrates very well with IVRE to build a self-hosted alternative to GreyNoise.
    *   [medpot (⭐27)](https://github.com/schmalle/medpot) -  HL7 / FHIR honeypot.
    *   [miniprint (⭐202)](https://github.com/sa7mon/miniprint) - A medium interaction printer honeypot.
    *   [NOVA (⭐82)](https://github.com/DataSoft/Nova) - Uses honeypots as detectors, looks like a complete system.
    *   [OpenCanary (⭐3.2k)](https://github.com/thinkst/opencanary) - Modular and decentralised honeypot daemon that runs several canary versions of services that alerts when a service is (ab)used.
    *   [OpenFlow Honeypot (OFPot) (⭐25)](https://github.com/upa/ofpot) - Redirects traffic for unused IPs to a honeypot, built on POX.
    *   [proxea (⭐3)](https://github.com/proxea/proxea) - Self-hosted defensive reverse proxy built on active deception: honeypot paths, canary URLs, credential canaries, ghost tarpits, and an infinite poison maze for hostile crawlers.

*   Botnet C2 tools
    *   [Hale (⭐201)](https://github.com/pjlantz/Hale) - Botnet command and control monitor.
    *   [dnsMole](https://code.google.com/archive/p/dns-mole/) - Analyses DNS traffic and potentionaly detect botnet command and control server activity, along with infected hosts.

*   IPv6 attack detection tool

    *   [ipv6-attack-detector (⭐44)](https://github.com/mzweilin/ipv6-attack-detector/) - Google Summer of Code 2012 project, supported by The Honeynet Project organization.

*   Dynamic code instrumentation toolkit

    *   [Frida](https://www.frida.re) - Inject JavaScript to explore native apps on Windows, Mac, Linux, iOS and Android.

*   Tool to convert website to server honeypots

    *   [HIHAT](http://hihat.sourceforge.net/) - Transform arbitrary PHP applications into web-based high-interaction Honeypots.

*   Malware collector

    *   [Kippo-Malware](https://bruteforcelab.com/kippo-malware) - Python script that will download all malicious files stored as URLs in a Kippo SSH honeypot database.

*   Distributed sensor deployment

    *   [Community Honey Network](https://communityhoneynetwork.readthedocs.io/en/stable/) - CHN aims to make deployments honeypots and honeypot management tools easy and flexible. The default deployment method uses Docker Compose and Docker to deploy with a few simple commands.
    *   [Modern Honey Network](https://github.com/threatstream/mhn) - Multi-snort and honeypot sensor management, uses a network of VMs, small footprint SNORT installations, stealthy dionaeas, and a centralized server for management.

*   Network Analysis Tool

    *   [Tracexploit](https://code.google.com/archive/p/tracexploit/) - Replay network packets.

*   Log anonymizer

    *   [LogAnon](http://code.google.com/archive/p/loganon/) - Log anonymization library that helps having anonymous logs consistent between logs and network captures.

*   Dynamic Deception Tool

    *   [Mimicry (⭐62)](https://github.com/chaitin/mimicry) - Mimicry is a dynamic deception tool that actively deceives an attacker during exploitation and post-exploitation.
    *   [howls-moving-docker (⭐4)](https://github.com/referefref/howls-moving-docker) - Moving target defence orchestration for Docker containers.
    *   [proxmox-moving-castle (⭐4)](https://github.com/referefref/proxmox-moving-castle) - Moving target defence orchestration for Proxmox LXC containers and VMs.
    *   [sinon (⭐85)](https://github.com/referefref/sinon) - Automates burn-in of Windows deception hosts (user personalisation, application installs, web browsing) so they look lived-in.

*   Low interaction honeypot (router back door)

    *   [Honeypot-32764 (⭐19)](https://github.com/knalli/honeypot-for-tcp-32764) - Honeypot for router backdoor (TCP 32764).
    *   [WAPot (⭐22)](https://github.com/lcashdol/WAPot) - Honeypot that can be used to observe traffic directed at home routers.

*   honeynet farm traffic redirector

    *   [Honeymole](https://web.archive.org/web/20100326040550/http://www.honeynet.org.pt:80/index.php/HoneyMole) - Deploy multiple sensors that redirect traffic to a centralized collection of honeypots.

*   HTTPS Proxy

    *   [mitmproxy](https://mitmproxy.org/) - Allows traffic flows to be intercepted, inspected, modified, and replayed.

*   System instrumentation

    *   [Sysdig](https://sysdig.com/opensource/) - Open source, system-level exploration allows one to capture system state and activity from a running GNU/Linux instance, then save, filter, and analyze the results.
    *   [Fibratus (⭐2.6k)](https://github.com/rabbitstack/fibratus) - Tool for exploration and tracing of the Windows kernel.

*   Honeypot for USB-spreading malware

    *   [Ghost-usb (⭐105)](https://github.com/honeynet/ghost-usb-honeypot) - Honeypot for malware that propagates via USB storage devices.

*   Data Collection

    *   [Kippo2MySQL](https://bruteforcelab.com/kippo2mysql) - Extracts some very basic stats from Kippo’s text-based log files and inserts them in a MySQL database.
    *   [Kippo2ElasticSearch](https://bruteforcelab.com/kippo2elasticsearch) - Python script to transfer data from a Kippo SSH honeypot MySQL database to an ElasticSearch instance (server or cluster).

*   Passive network audit framework parser

    *   [Passive Network Audit Framework (pnaf) (⭐32)](https://github.com/jusafing/pnaf) - Framework that combines multiple passive and automated analysis techniques in order to provide a security assessment of network platforms.

*   VM monitoring and tools

    *   [Antivmdetect (⭐783)](https://github.com/nsmfoo/antivmdetection) - Script to create templates to use with VirtualBox to make VM detection harder.
    *   [VMCloak (⭐529)](https://github.com/hatching/vmcloak) - Automated Virtual Machine Generation and Cloaking for Cuckoo Sandbox.
    *   [vmitools](http://libvmi.com/) - C library with Python bindings that makes it easy to monitor the low-level details of a running virtual machine.

*   Binary debugger

    *   [Hexgolems - Pint Debugger Backend (⭐33)](https://github.com/hexgolems/pint) - Debugger backend and LUA wrapper for PIN.
    *   [Hexgolems - Schem Debugger Frontend (⭐141)](https://github.com/hexgolems/schem) - Debugger frontend.

*   Mobile Analysis Tool

    *   [Androguard (⭐6.5k)](https://github.com/androguard/androguard) - Reverse engineering, Malware and goodware analysis of Android applications and more.
    *   [APKinspector (⭐858)](https://github.com/honeynet/apkinspector/) - Powerful GUI tool for analysts to analyze the Android applications.

*   Low interaction honeypot

    *   [Honeyperl](https://sourceforge.net/projects/honeyperl/) - Honeypot software based in Perl with plugins developed for many functions like : wingates, telnet, squid, smtp, etc.
    *   [T-Pot (⭐9.9k)](https://github.com/dtag-dev-sec/tpotce) - All in one honeypot appliance from telecom provider T-Mobile
    *   [beelzebub (⭐2.3k)](https://github.com/mariocandela/beelzebub) - A secure honeypot framework, extremely easy to configure by yaml 🚀

*   Honeynet data fusion

    *   [HFlow2](https://projects.honeynet.org/hflow) - Data coalesing tool for honeynet/network analysis.

*   Server

    *   [Amun](http://amunhoney.sourceforge.net) - Vulnerability emulation honeypot.
    *   [Artillery (⭐1k)](https://github.com/BinaryDefense/artillery) - Open-source blue team tool designed to protect Linux and Windows operating systems through multiple methods.
    *   [Bait and Switch](http://baitnswitch.sourceforge.net) - Redirects all hostile traffic to a honeypot that is partially mirroring your production system.
    *   [Bifrozt (⭐6)](https://github.com/Ziemeck/bifrozt-ansible) - Automatic deploy bifrozt with ansible.
    *   [Conpot](http://conpot.org/) - Low interactive server side Industrial Control Systems honeypot.
    *   [Heralding (⭐400)](https://github.com/johnnykv/heralding) - Credentials catching honeypot.
    *   [HoneyWRT (⭐25)](https://github.com/CanadianJeff/honeywrt) - Low interaction Python honeypot designed to mimic services or ports that might get targeted by attackers.
    *   [Honeyd (⭐14)](https://github.com/provos/honeyd) - See [honeyd tools](#honeyd-tools).
    *   [Honeysink](http://www.honeynet.org/node/773) - Open source network sinkhole that provides a mechanism for detection and prevention of malicious traffic on a given network.
    *   [Hontel (⭐165)](https://github.com/stamparm/hontel) - Telnet Honeypot.
    *   [KFSensor](http://www.keyfocus.net/kfsensor/) - Windows based honeypot Intrusion Detection System (IDS).
    *   [LaBrea](http://labrea.sourceforge.net/labrea-info.html) - Takes over unused IP addresses, and creates virtual servers that are attractive to worms, hackers, and other denizens of the Internet.
    *   [MTPot (⭐106)](https://github.com/Cymmetria/MTPot) - Open Source Telnet Honeypot, focused on Mirai malware.
    *   [SIREN (⭐15)](https://github.com/blaverick62/SIREN) - Semi-Intelligent HoneyPot Network - HoneyNet Intelligent Virtual Environment.
    *   [TelnetHoney (⭐2)](https://github.com/balte/TelnetHoney) - Simple telnet honeypot.
    *   [UDPot Honeypot (⭐50)](https://github.com/jekil/UDPot) - Simple UDP/DNS honeypot scripts.
    *   [Yet Another Fake Honeypot (YAFH) (⭐10)](https://github.com/fnzv/YAFH) - Simple honeypot written in Go.
    *   [arctic-swallow (⭐3)](https://github.com/ajackal/arctic-swallow) - Low interaction honeypot.
    *   [fapro (⭐1.6k)](https://github.com/fofapro/fapro) - Fake Protocol Server.
    *   [glutton (⭐315)](https://github.com/mushorg/glutton) - All eating honeypot.
    *   [go-HoneyPot (⭐49)](https://github.com/Mojachieee/go-HoneyPot) - Honeypot server written in Go.
    *   [go-emulators (⭐12)](https://github.com/kingtuna/go-emulators) - Honeypot Golang emulators.
    *   [honeymail (⭐32)](https://github.com/sec51/honeymail) - SMTP honeypot written in Golang.
    *   [honeytrap (⭐97)](https://github.com/tillmannw/honeytrap) - Low-interaction honeypot and network security tool written to catch attacks against TCP and UDP services.
    *   [imap-honey (⭐26)](https://github.com/yvesago/imap-honey) - IMAP honeypot written in Golang.
    *   [mwcollectd](https://www.openhub.net/p/mwcollectd) - Versatile malware collection daemon, uniting the best features of nepenthes and honeytrap.
    *   [potd (⭐31)](https://github.com/lnslbrty/potd) - Highly scalable low- to medium-interaction SSH/TCP honeypot designed for OpenWrt/IoT devices leveraging several Linux kernel features, such as namespaces, seccomp and thread capabilities.
    *   [portlurker (⭐35)](https://github.com/bartnv/portlurker) - Port listener in Rust with protocol guessing and safe string display.
    *   [slipm-honeypot (⭐21)](https://github.com/rshipp/slipm-honeypot) - Simple low-interaction port monitoring honeypot.
    *   [telnet-iot-honeypot (⭐313)](https://github.com/Phype/telnet-iot-honeypot) - Python telnet honeypot for catching botnet binaries.
    *   [telnetlogger (⭐247)](https://github.com/robertdavidgraham/telnetlogger) - Telnet honeypot designed to track the Mirai botnet.
    *   [vnclowpot (⭐23)](https://github.com/magisterquis/vnclowpot) - Low interaction VNC honeypot.

*   IDS signature generation

    *   [Honeycomb](http://www.icir.org/christian/honeycomb/) - Automated signature creation using honeypots.

*   Lookup service for AS-numbers and prefixes

    *   [CC2ASN](http://www.cc2asn.com/) - Simple lookup service for AS-numbers and prefixes belonging to any given country in the world.

*   Data Collection / Data Sharing

    *   [HPfriends](http://hpfriends.honeycloud.net/#/home) - Honeypot data-sharing platform.
        *   [hpfriends - real-time social data-sharing](https://heipei.io/sigint-hpfriends/) - Presentation about HPFriends feed system
    *   [HPFeeds (⭐219)](https://github.com/rep/hpfeeds/) - Lightweight authenticated publish-subscribe protocol.
    *   [jamesbrine.com.au](https://jamesbrine.com.au/cve/) - CVE exploitation intelligence, daily IP threat feeds and STIX2 reports from a global honeypot sensor network.

*   Central management tool

    *   [PHARM](http://www.nepenthespharm.com/) - Manage, report, and analyze your distributed Nepenthes instances.

*   Network connection analyzer

    *   [Impost](http://impost.sourceforge.net/) - Network security auditing tool designed to analyze the forensics behind compromised and/or vulnerable daemons.

*   Honeypot deployment

    *   [honeyfs (⭐9)](https://github.com/referefref/honeyfs) - Tool to create artificial file systems for medium/high interaction honeypots.
    *   [Modern Honeynet Network](http://threatstream.github.io/mhn/) - Streamlines deployment and management of secure honeypots.

*   Honeypot extensions to Wireshark

    *   [Wireshark Extensions](https://www.honeynet.org/project/WiresharkExtensions) - Apply Snort IDS rules and signatures against packet capture files using Wireshark.

*   Client

    *   [CWSandbox / GFI Sandbox](https://www.gfi.com/products-and-solutions/all-products)
    *   [Capture-HPC-Linux](https://redmine.honeynet.org/projects/linux-capture-hpc/wiki)
    *   [Capture-HPC-NG (⭐11)](https://github.com/CERT-Polska/HSN-Capture-HPC-NG)
    *   [Capture-HPC](https://projects.honeynet.org/capture-hpc) - High interaction client honeypot (also called honeyclient).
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
    *   [Thug](https://buffer.github.io/thug/) - Python-based low-interaction honeyclient.
    *   [Thug Distributed Task Queuing](https://thug-distributed.readthedocs.io/en/latest/index.html)
    *   [Trigona](https://www.honeynet.org/project/Trigona)
    *   [URLQuery](https://urlquery.net/)
    *   [YALIH (Yet Another Low Interaction Honeyclient) (⭐68)](https://github.com/Masood-M/yalih) - Low-interaction client honeypot designed to detect malicious websites through signature, anomaly, and pattern matching techniques.

*   Honeypot

    *   [Deception Toolkit](http://www.all.net/dtk/dtk.html)
    *   [IMHoneypot (⭐16)](https://github.com/mushorg/imhoneypot)

*   PDF document inspector

    *   [peepdf (⭐1.5k)](https://github.com/jesparza/peepdf) - Powerful Python tool to analyze PDF documents.

*   Hybrid low/high interaction honeypot

    *   [HoneyBrid](http://honeybrid.sourceforge.net)

*   SSH Honeypots

    *   [BeeFlag (⭐1)](https://github.com/alexandru-rusuu/beeflag) - SSH and HTTP honeypot with a live dashboard, session replay and static analysis of uploaded files.
    *   [Blacknet (⭐27)](https://github.com/morian/blacknet) - Multi-head SSH honeypot system.
    *   [Cowrie (⭐6.8k)](https://github.com/cowrie/cowrie) - Cowrie SSH Honeypot (based on kippo).
    *   [DShield docker (⭐16)](https://github.com/xme/dshield-docker) - Docker container running cowrie with DShield output enabled.
    *   [endlessh (⭐8.6k)](https://github.com/skeeto/endlessh) - SSH tarpit that slowly sends an endless banner. ([docker image](https://hub.docker.com/r/linuxserver/endlessh))
    *   [HoneyGPT (⭐11)](https://github.com/zyw-286/HoneyGPT) - LLM-powered SSH/Telnet honeypot on Cowrie that analyzes attacker intent in real time and returns intent-tailored, stateful responses to prolong engagement at low cost, while logging attack behavior for analysis (Computer Networks 2026).
    *   [HonSSH (⭐374)](https://github.com/tnich/honssh) - Logs all SSH communications between a client and server.
    *   [HUDINX (⭐8)](https://github.com/Cryptix720/HUDINX) - Tiny interaction SSH honeypot engineered in Python to log brute force attacks and, most importantly, the entire shell interaction performed by the attacker.
    *   [InnerWarden](https://github.com/InnerWarden/innerwarden) - Security agent with built-in SSH and HTTP honeypots featuring an LLM-powered interactive fake shell that captures credentials and attacker commands.
    *   [Kippo (⭐1.7k)](https://github.com/desaster/kippo) - Medium interaction SSH honeypot.
    *   [Kippo\_JunOS (⭐11)](https://github.com/gregcmartin/Kippo_JunOS) - Kippo configured to be a backdoored netscreen.
    *   [Kojoney2 (⭐39)](https://github.com/madirish/kojoney2) - Low interaction SSH honeypot written in Python and based on Kojoney by Jose Antonio Coret.
    *   [Kojoney](http://kojoney.sourceforge.net/) - Python-based Low interaction honeypot that emulates an SSH server implemented with Twisted Conch.
    *   [Kotivahdit toolkit (⭐0)](https://github.com/kotivahdit/toolkit) - Lightweight telnet/SSH/HTTP tarpits, fake Docker API, bait-file web trap and a detection-resistant LLM honeypot shim that answers fingerprinting probes with an isolated real shell.
    *   [Longitudinal Analysis of SSH Cowrie Honeypot Logs (⭐19)](https://github.com/deroux/longitudinal-analysis-cowrie) - Python based command line tool to analyze cowrie logs over time.
    *   [LongTail Log Analysis @ Marist College](http://longtail.it.marist.edu/honey/) - Analyzed SSH honeypot logs.
    *   [Malbait (⭐8)](https://github.com/batchmcnulty/Malbait) - Simple TCP/UDP honeypot implemented in Perl.
    *   [MIMIC (⭐0)](https://github.com/Kevin1S1/mimic-ssh-honeypot) - Medium-to-high interaction SSH honeypot in Rust that runs as a pure in-memory state machine, with no real shell or filesystem access - enforced at compile time.
    *   [MockSSH (⭐133)](https://github.com/ncouture/MockSSH) - Mock an SSH server and define all commands it supports (Python, Twisted).
    *   [ShardLure (⭐8)](https://github.com/hett-patell/ShardLure) - Wraps Cowrie to cluster attackers into identities by HASSH fingerprint, enrich them against threat-intel feeds, and share captured payloads to MalwareBazaar/URLhaus.
    *   [cowrie2neo (⭐8)](https://github.com/xlfe/cowrie2neo) - Parse cowrie honeypot logs into a neo4j database.
    *   [go-sshoney (⭐34)](https://github.com/ashmckenzie/go-sshoney) - SSH Honeypot.
    *   [go0r (⭐37)](https://github.com/fzerorubigd/go0r) - Simple ssh honeypot in Golang.
    *   [gohoney (⭐14)](https://github.com/PaulMaddox/gohoney) - SSH honeypot written in Go.
    *   [hived (⭐4)](https://github.com/sahilm/hived) - Golang-based honeypot.
    *   [hnypots-agent) (⭐39)](https://github.com/joshrendek/hnypots-agent) - SSH Server in Go that logs username and password combinations.
    *   [honeypot.go (⭐31)](https://github.com/mdp/honeypot.go) - SSH Honeypot written in Go.
    *   [honeyssh (⭐14)](https://github.com/ppacher/honeyssh) - Credential dumping SSH honeypot with statistics.
    *   [hornet (⭐25)](https://github.com/czardoz/hornet) - Medium interaction SSH honeypot that supports multiple virtual hosts.
    *   [ssh-auth-logger (⭐26)](https://github.com/JustinAzoff/ssh-auth-logger) - Low/zero interaction SSH authentication logging honeypot.
    *   [ssh-honey-gateway (⭐8)](https://github.com/referefref/ssh-honey-gateway) - SSH gateway that forwards connections with matching credentials or keys to deception environments and all others to the real server.
    *   [ssh-auth-logger (⭐0)](https://github.com/GAS85/ssh-auth-logger) - Simple SSH and Telnet authentication logging honeypot with automatic AbuseIPDB reporting. Evolution of [ssh-auth-logger (⭐26)](https://github.com/JustinAzoff/ssh-auth-logger).
    *   [ssh-honeypot (⭐676)](https://github.com/droberson/ssh-honeypot) - Fake sshd that logs IP addresses, usernames, and passwords.
    *   [ssh-honeypot (⭐27)](https://github.com/amv42/sshd-honeypot) - Modified version of the OpenSSH deamon that forwards commands to Cowrie where all commands are interpreted and returned.
    *   [ssh-honeypotd (⭐20)](https://github.com/sjinks/ssh-honeypotd) - Low-interaction SSH honeypot written in C.
    *   [sshForShits (⭐39)](https://github.com/traetox/sshForShits) - Framework for a high interaction SSH honeypot.
    *   [sshesame (⭐1.8k)](https://github.com/jaksi/sshesame) - Fake SSH server that lets everyone in and logs their activity.
    *   [sshhipot (⭐175)](https://github.com/magisterquis/sshhipot) - High-interaction MitM SSH honeypot.
    *   [sshlowpot (⭐16)](https://github.com/magisterquis/sshlowpot) - Yet another no-frills low-interaction SSH honeypot in Go.
    *   [sshsyrup (⭐100)](https://github.com/mkishere/sshsyrup) - Simple SSH Honeypot with features to capture terminal activity and upload to asciinema.org.
    *   [twisted-honeypots (⭐87)](https://github.com/lanjelot/twisted-honeypots) - SSH, FTP and Telnet honeypots based on Twisted.

*   Distributed sensor project

    *   [DShield Web Honeypot Project](https://sites.google.com/site/webhoneypotsite/)

*   A pcap analyzer

    *   [Honeysnap](https://projects.honeynet.org/honeysnap/)

*   Network traffic redirector

    *   [Honeywall](https://projects.honeynet.org/honeywall/)

*   Honeypot Distribution with mixed content

    *   [HoneyDrive](https://www.honeynet.org/tags/honeydrive/)

*   Honeypot sensor

    *   [Honeeepi](https://redmine.honeynet.org/projects/honeeepi/wiki) - Honeypot sensor on a Raspberry Pi based on a customized Raspbian OS.

*   File carving

    *   [TestDisk & PhotoRec](https://www.cgsecurity.org/)

*   Behavioral analysis tool for win32

    *   [Capture BAT](https://www.honeynet.org/node/315)

*   Live CD

    *   [DAVIX](https://www.secviz.org/node/89) - The DAVIX Live CD.

*   Spamtrap

    *   [Mail::SMTP::Honeypot](https://metacpan.org/pod/release/MIKER/Mail-SMTP-Honeypot-0.11/Honeypot.pm) - Perl module that appears to provide the functionality of a standard SMTP server.
    *   [Mailoney (⭐289)](https://github.com/phin3has/mailoney) - SMTP honeypot written in python.
    *   [mailoney-ng (⭐2)](https://github.com/referefref/mailoney-ng) - Fork of Mailoney rewritten for current async libraries, with detection mitigation, daemonisation and extended logging.
    *   [SendMeSpamIDS.py (⭐12)](https://github.com/johestephan/VerySimpleHoneypot) - Simple SMTP fetch all IDS and analyzer.
    *   [Shiva (⭐138)](https://github.com/shiva-spampot/shiva) - Spam Honeypot with Intelligent Virtual Analyzer.
        *   [Shiva The Spam Honeypot Tips And Tricks For Getting It Up And Running](https://www.pentestpartners.com/security-blog/shiva-the-spam-honeypot-tips-and-tricks-for-getting-it-up-and-running/)
    *   [SMTPLLMPot (⭐7)](https://github.com/referefref/SMTPLLMPot) - A super simple SMTP Honeypot built using GPT3.5
    *   [SpamHAT (⭐27)](https://github.com/miguelraulb/spamhat) - Spam Honeypot Tool.
    *   [Spamhole](http://www.spamhole.net/)
    *   [honeypot (⭐2)](https://github.com/jadb/honeypot) - The Project Honey Pot un-official PHP SDK.
    *   [spamd](http://man.openbsd.org/cgi-bin/man.cgi?query=spamd%26apropos=0%26sektion=0%26manpath=OpenBSD+Current%26arch=i386%26format=html)

*   Commercial honeynet

    *   [Cymmetria Mazerunner](ttps://cymmetria.com/products/mazerunner/) - Leads attackers away from real targets and creates a footprint of the attack.

*   Server (Bluetooth)

    *   [Bluepot (⭐279)](https://github.com/andrewmichaelsmith/bluepot)

*   Dynamic analysis of Android apps

    *   [Droidbox](https://code.google.com/archive/p/droidbox/)

*   Dockerized Low Interaction packaging

    *   [Docker honeynet (⭐22)](https://github.com/sreinhardt/Docker-Honeynet) - Several Honeynet tools set up for Docker containers.
    *   [Dockerized Thug](https://hub.docker.com/r/honeynet/thug/) - Dockerized [Thug (⭐1k)](https://github.com/buffer/thug) to analyze malicious web content.
    *   [Dockerpot (⭐152)](https://github.com/mrschyte/dockerpot) - Docker based honeypot.
    *   [Manuka (⭐26)](https://github.com/andrewmichaelsmith/manuka) - Docker based honeypot (Dionaea and Kippo).
    *   [honey\_ports (⭐9)](https://github.com/run41/honey_ports) - Very simple but effective docker deployed honeypot to detect port scanning in your environment.
    *   [mhn-core-docker (⭐35)](https://github.com/MattCarothers/mhn-core-docker) - Core elements of the Modern Honey Network implemented in Docker.

*   Network analysis

    *   [Quechua](https://bitbucket.org/zaccone/quechua)

*   SIP Server

    *   [Artemnesia VoIP](http://artemisa.sourceforge.net)

*   SIP

    *   [SentryPeer (⭐214)](https://github.com/SentryPeer/SentryPeer) - Protect your SIP Servers from bad actors.

*   IOT Honeypot

    *   [HoneyThing (⭐129)](https://github.com/omererdem/honeything) - TR-069 Honeypot.
    *   [Kako (⭐29)](https://github.com/darkarnium/kako) - Honeypots for a number of well known and deployed embedded device vulnerabilities.

*   Honeytokens
    *   [AgentDecoy (⭐2)](https://github.com/KyleClouthier/agentdecoy) - Web decoys and honeytokens for the AI-agent era: fake .env files, AI API keys, MCP configs and admin logins that log and label scripts versus AI agents (Express, Next.js, Cloudflare Workers, Firebase, PHP).
    *   [BaitGuard (⭐3)](https://github.com/socialtommy/BaitGuard) - Windows bait-file guard that plants decoy wallets, browser credential stores and documents, and freezes any process that touches them.
    *   [CanaryTokens (⭐2.3k)](https://github.com/thinkst/canarytokens) - Self-hostable honeytoken generator and reporting dashboard; demo version available at [CanaryTokens.org](https://canarytokens.org/generate).
    *   [Compass (⭐0)](https://github.com/beamreach-ai/compass) - Plants honeytokens (decoy AWS IAM keys, database passwords, SSH keys, S3 objects) in AWS workloads as Terraform pull requests and alerts when one is used; see the [guide to AWS canary credentials](https://beamreach.ai/docs/aws-canary-credentials.html).
    *   [dcept (⭐503)](https://github.com/secureworks/dcept) - Tool for deploying and detecting use of Active Directory honeytokens.
    *   [Decoy (⭐0)](https://github.com/nizartuanku/decoy) - Self-hosted canary tokens and honeypot services in a single Go binary; web tokens, document beacons, and traps that log every credential tried.
    *   [decoy-kit (⭐0)](https://github.com/falsetrailhq/decoy-kit) - Self-hosted generator and listener for honeytoken files (.env, kubeconfig, MCP client config, .git-credentials, .npmrc, SSH config) that alert when their credentials are used against your own domain.
    *   [Honeybits (⭐280)](https://github.com/0x4D31/honeybits) - Simple tool designed to enhance the effectiveness of your traps by spreading breadcrumbs and honeytokens across your production servers and workstations to lure the attacker toward your honeypots.
    *   [Honeyλ (HoneyLambda) (⭐527)](https://github.com/0x4D31/honeylambda) - Simple, serverless application designed to create and monitor URL honeytokens, on top of AWS Lambda and Amazon API Gateway.
    *   [Honeytokens as Code (⭐2)](https://github.com/Dradradre/honeytokens-as-code) - MCP server, agent skill and CLI that let AI coding agents plant AWS canary keys and webhook honeytokens in repositories, with CloudTrail, Slack and Discord alerts.
    *   [honeyku (⭐65)](https://github.com/0x4D31/honeyku) - Heroku-based web honeypot that can be used to create and monitor fake HTTP endpoints (i.e. honeytokens).
    *   [Lure (⭐9)](https://github.com/SilentMesh-Systems/Lure) - Self-hosted credential honeytokens that alert when a decoy credential is used.
    *   [Tracebit Community Edition](https://community.tracebit.com) - online free canary tokens (AWS, SSH, Email, Web)

*   AI / LLM Agent honeypots
    *   [agent-canary (⭐93)](https://github.com/DorianChn/agent-canary) - Canary tripwires for AI coding agents: inert decoy MCP tools (fake wire transfer, prod-secrets reader, sudo shell) plus unique canary tokens planted in honeypot files; any touch is a zero-false-positive signal that the agent was hijacked by prompt injection.

## Honeyd Tools

*   Honeyd plugin

    *   [Honeycomb](http://www.honeyd.org/tools.php)

*   Honeyd viewer

    *   [Honeyview](http://honeyview.sourceforge.net/)

*   Honeyd to MySQL connector

    *   [Honeyd2MySQL](https://bruteforcelab.com/honeyd2mysql)

*   A script to visualize statistics from honeyd

    *   [Honeyd-Viz](https://bruteforcelab.com/honeyd-viz)

*   Honeyd stats
    *   [Honeydsum.pl (⭐398)](https://github.com/DataSoft/Honeyd/blob/master/scripts/misc/honeydsum-v0.3/honeydsum.pl)

## Network and Artifact Analysis

*   Sandbox

    *   [Argos](http://www.few.vu.nl/argos/) - Emulator for capturing zero-day attacks.
    *   [COMODO automated sandbox](https://help.comodo.com/topic-72-1-451-4768-.html)
    *   [Cuckoo](https://cuckoosandbox.org/) - Leading open source automated malware analysis system.
    *   [Pylibemu (⭐128)](https://github.com/buffer/pylibemu) - Libemu Cython wrapper.
    *   [RFISandbox](https://monkey.org/~jose/software/rfi-sandbox/) - PHP 5.x script sandbox built on top of [funcall](https://pecl.php.net/package/funcall).
    *   [dorothy2 (⭐197)](https://github.com/m4rco-/dorothy2) - Malware/botnet analysis framework written in Ruby.
    *   [imalse (⭐13)](https://github.com/hbhzwj/imalse) - Integrated MALware Simulator and Emulator.
    *   [libemu (⭐154)](https://github.com/buffer/libemu) - Shellcode emulation library, useful for shellcode detection.

*   Sandbox-as-a-Service

    *   [Hybrid Analysis](https://www.hybrid-analysis.com) - Free malware analysis service powered by Payload Security that detects and analyzes unknown threats using a unique Hybrid Analysis technology.
    *   [Joebox Cloud](https://jbxcloud.joesecurity.org/login) - Analyzes the behavior of malicious files including PEs, PDFs, DOCs, PPTs, XLSs, APKs, URLs and MachOs on Windows, Android and Mac OS X for suspicious activities.
    *   [VirusTotal](https://www.virustotal.com/) - Analyze suspicious files and URLs to detect types of malware, and automatically share them with the security community.
    *   [malwr.com](https://malwr.com/) - Free malware analysis service and community.

## Data Tools

*   Front Ends

    *   [DionaeaFR (⭐68)](https://github.com/rubenespadas/DionaeaFR) - Front Web to Dionaea low-interaction honeypot.
    *   [Django-kippo](https://github.com/jedie/django-kippo) - Django App for kippo SSH Honeypot.
    *   [Shockpot-Frontend (⭐4)](https://github.com/GovCERT-CZ/Shockpot-Frontend) - Full featured script to visualize statistics from a Shockpot honeypot.
    *   [Tango (⭐255)](https://github.com/aplura/Tango) - Honeypot Intelligence with Splunk.
    *   [Wordpot-Frontend (⭐6)](https://github.com/GovCERT-CZ/Wordpot-Frontend) - Full featured script to visualize statistics from a Wordpot honeypot.
    *   [honeyalarmg2](https://github.com/schmalle/honeyalarmg2) - Simplified UI for showing honeypot alarms.
    *   [honeypotDisplay (⭐4)](https://github.com/Joss-Steward/honeypotDisplay) - Flask website which displays data gathered from an SSH Honeypot.

*   Visualization

    *   [Acapulco (⭐12)](https://github.com/hgascon/acapulco) - Automated Attack Community Graph Construction.
    *   [Afterglow Cloud (⭐18)](https://github.com/ayrus/afterglow-cloud)
    *   [Afterglow](http://afterglow.sourceforge.net/)
    *   [Glastopf Analytics (⭐4)](https://github.com/katkad/Glastopf-Analytics) - Easy honeypot statistics.
    *   [HoneyMalt (⭐15)](https://github.com/SneakersInc/HoneyMalt) - Maltego tranforms for mapping Honeypot systems.
    *   [HoneyMap (⭐229)](https://github.com/fw42/honeymap) - Real-time websocket stream of GPS events on a fancy SVG world map.
    *   [HoneyStats](https://sourceforge.net/projects/honeystats/) - Statistical view of the recorded activity on a Honeynet.
    *   [HpfeedsHoneyGraph (⭐16)](https://github.com/yuchincheng/HpfeedsHoneyGraph) - Visualization app to visualize hpfeeds logs.
    *   [IVRE (⭐4.2k)](https://github.com/ivre/ivre) - Network recon framework, published by @cea-sec & @ANSSI-FR. Build your own, self-hosted and fully-controlled alternatives to Criminalip / Shodan / ZoomEye / Censys and GreyNoise, run your Passive DNS service, collect and analyse network intelligence from your sensors, and much more!
    *   [Kippo stats (⭐19)](https://github.com/mfontani/kippo-stats) - Mojolicious app to display statistics for your kippo SSH honeypot.
    *   [Kippo-Graph](https://bruteforcelab.com/kippo-graph) - Full featured script to visualize statistics from a Kippo SSH honeypot.
    *   [The Intelligent HoneyNet (⭐65)](https://github.com/jpyorre/IntelligentHoneyNet) - Create actionable information from honeypots.
    *   [ovizart (⭐50)](https://github.com/oguzy/ovizart) - Visual analysis for network traffic.
    *   [SSH-Radar (⭐3)](https://github.com/antonsatt/ssh-radar) - Real-time monitoring and visualization of failed SSH login attempts with geolocation and Grafana dashboards.

*   Datasets

    *   [Bear Builds Honeynet (⭐0)](https://github.com/beartester34/bearbuilds-honeynet) - One year of scrubbed honeypot events from a single sensor (SSH, MySQL, VPN and web panels, plus emulated AI and developer tools such as Ollama, MCP and the Docker and Kubernetes APIs), with IP blocklists and credential wordlists, under CC BY 4.0.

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
    *   [When to Deceive: A Cross-Layer Stackelberg Game Framework for Strategic Timing of Cyber Deception](https://arxiv.org/pdf/2505.21244)
    *   [What scanners look for on a new website](https://cybersecurity.acidripp.com/en/research/what-scanners-look-for/) - Web honeypot observations covering the files automated scanners request and how those requests are counted.

