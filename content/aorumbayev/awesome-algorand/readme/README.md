# Awesome Algorand Overview

⚡A curated list of awesome resources related to the Ⱥlgorand Blockchain ⛓

[🏠 Home](/README.md) · [🔥 Feed](https://www.trackawesomelist.com/aorumbayev/awesome-algorand/rss.xml) · [📮 Subscribe](https://trackawesomelist.us17.list-manage.com/subscribe?u=d2f0117aa829c83a63ec63c2f&id=36a103854c) · [❤️  Sponsor](https://github.com/sponsors/theowenyoung) · [😺 aorumbayev/awesome-algorand](https://github.com/awesome-algorand/awesome-algorand) · ⭐ 216 · 🏷️ Decentralized Systems

[ [Daily](/content/aorumbayev/awesome-algorand/README.md) / [Weekly](/content/aorumbayev/awesome-algorand/week/README.md) / Overview ]

---

# Awesome Algorand [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Algorand is an open-source, post-quantum-ready Layer-1 Blockchain with instant finality, native Falcon-1024 accounts, and institutional-grade smart contract and agentic commerce infrastructure.

A curated list of production-grade Algorand tools, Post-Quantum security libraries, AlgoKit packages, AI & agentic infrastructure, SDKs, wallets, and ecosystem resources.

## Contents

*   [Core Resources](#core-resources)
    *   [Official Resources](#official-resources)
    *   [AlgoKit](#algokit)
    *   [AlgoKit Templates](#algokit-templates)
*   [Post-Quantum Cryptography & Security](#post-quantum-cryptography--security)
    *   [Post-Quantum Protocol & Libraries](#post-quantum-protocol--libraries)
    *   [Institutional Custody & Key Management](#institutional-custody--key-management)
    *   [Auditing & Formal Verification](#auditing--formal-verification)
*   [AI & Agentic Infrastructure](#ai--agentic-infrastructure)
*   [Development & Tools](#development--tools)
    *   [Smart Contract Languages & Frameworks](#smart-contract-languages--frameworks)
    *   [Official & Community SDKs](#official--community-sdks)
    *   [Testing, Debugging & Local Environments](#testing-debugging--local-environments)
*   [Wallets, Explorers & Identity](#wallets-explorers--identity)
    *   [Wallets & Authentication](#wallets--authentication)
    *   [Wallet Development](#wallet-development)
    *   [Explorers, Naming & Portfolio](#explorers-naming--portfolio)
    *   [SSI, DID & Verifiable Credentials](#ssi-did--verifiable-credentials)
*   [Infrastructure & Consensus](#infrastructure--consensus)
    *   [Nodes, Staking & Indexing](#nodes-staking--indexing)
    *   [Bridges, Oracles & Telemetry](#bridges-oracles--telemetry)
*   [DeFi & Ecosystem Applications](#defi--ecosystem-applications)
    *   [DeFi & Real-World Assets](#defi--real-world-assets)
    *   [Governance & Voting](#governance--voting)
*   [Learning & Community](#learning--community)
    *   [Workshops & Guides](#workshops--guides)
    *   [Community Utilities](#community-utilities)
*   [Standards (ARCs)](#standards-arcs)
*   [Archived](#archived)

## Core Resources

### Official Resources

> Official portals, protocol specifications, and community channels for Algorand.

*   [Algorand](https://algorand.co/) - Official Algorand website covering the protocol, post-quantum roadmap, and institutional adoption.
*   [Algorand Developer Portal](https://dev.algorand.co/) - Official developer documentation, guides, and API references ([open-source repo (⭐28)](https://github.com/algorandfoundation/devportal)).
*   [Algorand Discord](https://discord.com/invite/YgPTCVk) - Official Algorand developer and community Discord server.
*   [Algorand FAQ](https://algorand.co/faqs-about-algorand) - Frequently asked questions maintained by the Algorand Foundation.
*   [Algorand Protocol Specs (⭐73)](https://github.com/algorandfoundation/specs) - Protocol-level specification documents for the Algorand network.

### AlgoKit

> AlgoKit is the official end-to-end developer suite maintained by the Algorand Foundation for building, testing, and deploying Algorand applications.

*   [AlgoKit Docs](https://dev.algorand.co/algokit/algokit-intro/) - Official AlgoKit documentation and getting-started guides.
*   [algokit-avm-vscode-debugger (⭐13)](https://github.com/algorandfoundation/algokit-avm-vscode-debugger) - VSCode extension for line-by-line debugging of Algorand Python, TypeScript, and TEAL smart contracts via AVM traces.
*   [algokit-cli (⭐194)](https://github.com/algorandfoundation/algokit-cli) - One-stop CLI for bootstrapping, running LocalNet, and deploying Algorand projects.
*   [algokit-client-generator-py (⭐3)](https://github.com/algorandfoundation/algokit-client-generator-py) - Typed smart contract client generator for Python.
*   [algokit-core (⭐15)](https://github.com/algorandfoundation/algokit-core) - Multi-language Rust core primitives and FFI bindings powering AlgoKit tooling.
*   [algokit-lora](https://lora.algokit.io/mainnet) - Visual explorer and app builder for inspecting state, deploying contracts, and crafting transactions ([source (⭐24)](https://github.com/algorandfoundation/algokit-lora)).
*   [algokit-py (⭐0)](https://github.com/algorandfoundation/algokit-py) - Official AlgoKit Python monorepo.
*   [algokit-ts (⭐1)](https://github.com/algorandfoundation/algokit-ts) - Official AlgoKit TypeScript monorepo combining Utils, Subscriber, and Client Generator.
*   [algokit-utils-py (⭐19)](https://github.com/algorandfoundation/algokit-utils-py) - High-level Python utility library for Algorand transactions, ASAs, and smart contracts.
*   [Algorand TypeScript Testing (⭐4)](https://github.com/algorandfoundation/algorand-typescript-testing) - TypeScript unit testing framework for Algorand TypeScript smart contracts without running a node.
*   [algorand-python-testing (⭐10)](https://github.com/algorandfoundation/algorand-python-testing) - Python unit testing framework for Algorand Python smart contracts without running a node.
*   [puya (⭐100)](https://github.com/algorandfoundation/puya) - Official Python to TEAL compiler targeting the Algorand Virtual Machine (AVM).
*   [puya-sol (⭐8)](https://github.com/algorandfoundation/puya-sol) - Solidity frontend for the Puya compiler targeting the Algorand Virtual Machine (AVM).
*   [puya-ts (⭐17)](https://github.com/algorandfoundation/puya-ts) - Official TypeScript to TEAL compiler frontend built on Puya.

### AlgoKit Templates

> Official production-ready starter templates for bootstrapping Algorand applications. Refer to [Creating AlgoKit Templates](https://dev.algorand.co/algokit/custom-algokit-templates) to author custom templates.

*   [AlgoKit TypeScript Template (⭐4)](https://github.com/algorandfoundation/algokit-typescript-template) - Starter template for Algorand TypeScript smart contract projects.
*   [algokit-fullstack-template (⭐10)](https://github.com/algorandfoundation/algokit-fullstack-template) - Fullstack baseline combining smart contracts and a web frontend in one workspace.
*   [algokit-python-template (⭐12)](https://github.com/algorandfoundation/algokit-python-template) - Starter template for Algorand Python smart contract projects.
*   [algokit-react-frontend-template (⭐4)](https://github.com/algorandfoundation/algokit-react-frontend-template) - React frontend baseline with Algorand wallet and typed client integration.

## Post-Quantum Cryptography & Security

> Algorand leads Layer-1 post-quantum readiness with Falcon-signed State Proofs, native Falcon-1024 accounts (Algorand 5.0+), and institutional quantum-safe custody infrastructure.

### Post-Quantum Protocol & Libraries

*   [Algorand Post-Quantum Track Record](https://algorand.co/post-quantum-track-record-algorand) - Overview of Algorand's post-quantum security roadmap, State Proofs, and enterprise quantum-safe infrastructure.
*   [falcon (⭐51)](https://github.com/algorand/falcon) - Official C implementation (with Go bindings) of the NIST-selected Falcon post-quantum signature scheme used by Algorand.
*   [falcon-py (⭐1)](https://github.com/algorandfoundation/falcon-py) - Python bindings for Algorand Falcon-1024 post-quantum signatures.
*   [falcon-ts-wasm (⭐2)](https://github.com/algorandfoundation/falcon-ts-wasm) - TypeScript and WebAssembly library for Falcon-1024 post-quantum signing in browsers and Node.js.
*   [Post-Quantum Accounts Guide](https://dev.algorand.co/concepts/accounts/post-quantum/) - Official developer documentation for native Falcon-1024 post-quantum accounts on Algorand.
*   [Post-Quantum Blockchains: Algorand](https://balance0014.github.io/post-quantum-blockchains/chains/algorand/) - Dated, source-linked rating of Algorand's post-quantum signature status, including opt-in Falcon-1024 accounts on mainnet.
*   [react-native-falcon (⭐1)](https://github.com/algorandfoundation/react-native-falcon) - React Native bindings for Falcon-1024 post-quantum cryptography in mobile wallets.
*   [Smart Contract Security Best Practices (⭐0)](https://github.com/algorand-devrel/Smart-Contract-Security-Best-Practices) - Practical security reference for Algorand TypeScript and Algorand Python smart contracts.

### Institutional Custody & Key Management

*   [intermezzo (⭐10)](https://github.com/algorandfoundation/intermezzo) - Institutional Algorand KMS integration backed by HashiCorp Vault with REST API and CLI modes.
*   [xchain-accounts (⭐18)](https://github.com/algorandfoundation/xchain-accounts) - EVM account abstraction on Algorand via ECDSA signature verification.
*   [xHD-Wallet-API-ts (⭐6)](https://github.com/algorandfoundation/xHD-Wallet-API-ts) - TypeScript implementation of BIP32-Ed25519 hierarchical deterministic keys for ARC-52.

### Auditing & Formal Verification

> Independent verification tooling and security firms with a proven track record auditing Algorand protocols. Informational only; not an endorsement.

*   [avm-semantics (⭐15)](https://github.com/runtimeverification/avm-semantics) - Formal K-framework semantics of the Algorand Virtual Machine and TEAL for verification.
*   [Runtime Verification](https://runtimeverification.com/smartcontract) - Formal verification and smart contract auditing for Algorand DeFi protocols.

## AI & Agentic Infrastructure

> Protocols, MCP servers, Agent Skills, and x402 payment tooling built for autonomous AI agents operating on Algorand.

*   [AC2 (⭐21)](https://github.com/algorandfoundation/ac2) - Agentic Communication and Control Protocol by the Algorand Foundation for user-controlled AI agent authorization and signing boundaries.
*   [algorand-agent-skills (⭐34)](https://github.com/algorandfoundation/algorand-agent-skills) - Canonical collection of Agent Skills for AI-assisted development on Algorand.
*   [algorand-mcp (⭐44)](https://github.com/GoPlausible/algorand-mcp) - Algorand Model Context Protocol (MCP) server and client by GoPlausible.
*   [algorand-remote-mcp (⭐15)](https://github.com/GoPlausible/algorand-remote-mcp) - Remote SSE Algorand MCP server deployed as a Cloudflare Worker.
*   [arcontextify (⭐8)](https://github.com/aorumbayev/arcontextify) - Algorand ARC-56 app spec to MCP server converter.
*   [OnchainPulse ASA Safety Scanner](https://onchainpulse.theaslangroupllc.com) - Automated Algorand ASA pre-trade safety scanner (`/api/asatoken`) returning CLEAR/CAUTION/AVOID verdicts via x402 micropayments (USDC on Base).
*   [presign-guard-wallet](https://www.npmjs.com/package/presign-guard-wallet) - Multi-chain AI agent wallet (Algorand, EVM, Solana) with spending limits and pre-sign risk checks for x402 payments.
*   [VibeKit (⭐27)](https://github.com/initlabsai/vibekit) - CLI and MCP server giving AI coding assistants the skills and tools to build on Algorand.
*   [WAD-26-x402-demo (⭐8)](https://github.com/algorandfoundation/WAD-26-x402-demo) - Reference x402-gated API demo with React client, Express merchant server, and custom Algorand facilitator.
*   [x402 on Algorand](https://x402-doctor.fizzl.eu/algorand) - Daily-checked status index of x402 endpoints accepting USDC on Algorand with seller and per-call pricing.
*   [x402-demo (⭐14)](https://github.com/algorandfoundation/x402-demo) - Official Algorand Foundation reference implementation of the x402 payment protocol on Algorand.
*   [ZeroSignal](https://zerosignal.ai/) - Private, accountless pay-per-message AI chat and local proxy for editors and agents settled on Algorand.

## Development & Tools

### Smart Contract Languages & Frameworks

*   [akita-sc (⭐18)](https://github.com/akita-protocol/akita-sc) - Modular Algorand TypeScript smart contract suite for ARC-58 abstracted accounts, wallet plugins, and DeFi/social primitives.
*   [d-asa (⭐14)](https://github.com/cusma/d-asa) - Debt Algorand Standard Application reference implementations conforming to ACTUS financial standards.
*   [tealish](https://tealish.tinyman.org/en/latest/) - Readable procedural language compiling to TEAL for fine-grained AVM control.
*   [TEALScript (⭐53)](https://github.com/algorandfoundation/TEALScript) - TypeScript-based smart contract compiler for Algorand.

### Official & Community SDKs

*   [algonaut (⭐71)](https://github.com/manuelmauro/algonaut) - Community Rust SDK for Algorand.
*   [algonaut.js (⭐10)](https://github.com/thencc/algonautjs) - Frontend-friendly TypeScript wrapper around the Algorand SDK.
*   [asa-metadata-registry-ts (⭐2)](https://github.com/algorandfoundation/asa-metadata-registry-ts) - Official TypeScript SDK for the ARC-89 ASA Metadata Registry.
*   [conduit (⭐44)](https://github.com/algorand/conduit) - Algorand's modular Go data pipeline framework for streaming blocks and state.
*   [defly-connect (⭐10)](https://github.com/blockshake-io/defly-connect) - JavaScript SDK for integrating Defly Wallet into web applications.
*   [dotnet-algorand-sdk (⭐40)](https://github.com/RileyGe/dotnet-algorand-sdk) - Community Algorand .NET SDK.
*   [go-algorand (⭐1.4k)](https://github.com/algorand/go-algorand) - Official Go implementation of the Algorand node protocol.
*   [go-algorand-sdk (⭐189)](https://github.com/algorand/go-algorand-sdk) - Official Algorand Go SDK.
*   [indexer (⭐117)](https://github.com/algorand/indexer) - Official searchable Blockchain history and current state indexer.
*   [java-algorand-sdk (⭐73)](https://github.com/algorand/java-algorand-sdk) - Official Algorand Java SDK.
*   [js-algorand-sdk (⭐296)](https://github.com/algorand/js-algorand-sdk) - Official Algorand JavaScript and TypeScript SDK.
*   [perawallet-connect (⭐70)](https://github.com/perawallet/connect) - JavaScript SDK for integrating Pera Wallet into web applications.
*   [py-algorand-sdk (⭐275)](https://github.com/algorand/py-algorand-sdk) - Official Algorand Python SDK.
*   [tinyman-py-sdk (⭐119)](https://github.com/tinymanorg/tinyman-py-sdk) - Official Tinyman AMM Python SDK.
*   [unity-algorand-sdk (⭐31)](https://github.com/CareBoo/unity-algorand-sdk) - Algorand SDK for Unity games.

### Testing, Debugging & Local Environments

*   [algojig (⭐17)](https://github.com/Hipo/algojig) - Testing toolkit for Algorand smart contracts.
*   [algokit-avm-debugger (⭐1)](https://github.com/algorandfoundation/algokit-avm-debugger) - Standalone AVM Debug Adapter Protocol implementation for contract debugging.
*   [Algorand Sandbox (⭐240)](https://github.com/algorand/sandbox) - Docker-based local Algorand development environment.
*   [algorand-sdk-testing (⭐21)](https://github.com/algorand/algorand-sdk-testing) - Official cross-language testing framework for Algorand SDKs.
*   [graviton (⭐18)](https://github.com/algorand/graviton) - Blackbox testing and property verification toolkit for TEAL programs.
*   [messagepack-debugger (⭐4)](https://github.com/algorand/messagepack-debugger) - Tool for visually comparing MessagePack objects during Algorand debugging.
*   [Official Algod Container](https://hub.docker.com/r/algorand/algod) - Official Algorand node Docker image.
*   [Official Conduit Container](https://hub.docker.com/r/algorand/conduit) - Official Conduit data pipeline Docker image.

## Wallets, Explorers & Identity

### Wallets & Authentication

> Non-exhaustive list of Algorand-native wallets and authentication tools. Informational only; always verify security practices independently.

*   [Biatec Wallet](https://a-wallet.net/) - Open-source, HTML-only, self-custodial Algorand wallet (formerly A-Wallet).
*   [Defly Wallet](https://defly.app/) - Algorand mobile wallet with integrated DeFi swaps and portfolio tools.
*   [Kibisis (⭐17)](https://github.com/kibis-is/web-extension) - Open-source Algorand browser extension wallet built with React and TypeScript.
*   [Liquid Auth (⭐34)](https://github.com/algorandfoundation/liquid-auth) - Self-hosted passkey-to-keypair authentication and P2P signaling service ([JS client (⭐6)](https://github.com/algorandfoundation/liquid-auth-js)).
*   [Pera Wallet](https://perawallet.app/) - Open-source, community-driven Algorand wallet for mobile and web with post-quantum Falcon account support ([GitHub](https://github.com/perawallet)).
*   [Voi Wallet](https://getvoi.app/) - Open-source mobile wallet for Algorand and Voi with network switching, WalletConnect and airgapped signing ([GitHub (⭐6)](https://github.com/xarmian/voi_wallet)).

### Wallet Development

*   [rsagg (⭐8)](https://github.com/dragmz/rsagg) - Rust library for GPU-accelerated Algorand vanity address generation.
*   [use-wallet (⭐101)](https://github.com/txnlab/use-wallet) - Multi-framework wallet integration library for Algorand web applications by TxnLab.
*   [wallet-provider (⭐5)](https://github.com/algorandfoundation/wallet-provider) - Official Algorand Foundation wallet provider libraries.

### Explorers, Naming & Portfolio

*   [AlgoSurf](https://algo.surf/) - Fast Algorand network explorer with LocalNet support.
*   [Allo](https://allo.info) - Unified Algorand explorer across MainNet, TestNet, and BetaNet by Nodely.
*   [ASA Stats](https://www.asastats.com/) - Real-time portfolio tracker summarizing Algorand ASA and DeFi valuations.
*   [NFDomains](https://app.nf.domains/) - Algorand name service and marketplace for human-readable Non-Fungible Domains (NFDs).
*   [Pera Explorer](https://explorer.perawallet.app/) - Algorand account and ASA explorer by Pera Wallet.

### SSI, DID & Verifiable Credentials

*   [did-algo (⭐21)](https://github.com/algorandfoundation/did-algo) - Official `did:algo` Decentralized Identifier method specification and tooling.
*   [GoPlausible](https://goplausible.com) - Algorand x402 facilitator and W3C DID / Verifiable Credentials tooling, plus the [ThisDID](https://thisdid.com) universal resolver ([GitHub](https://github.com/GoPlausible)).
*   [Rocca (⭐6)](https://github.com/algorandfoundation/Rocca) - Algorand Foundation digital identity and verifiable credentials platform ([mobile wallet (⭐5)](https://github.com/algorandfoundation/rocca-wallet)).

## Infrastructure & Consensus

### Nodes, Staking & Indexing

*   [algonoderewards (⭐19)](https://github.com/cryptomalgo/algonoderewards) - Track and visualize Algorand node consensus rewards using the Nodely API.
*   [nodekit (⭐56)](https://github.com/algorandfoundation/nodekit) - Official Terminal UI for installing, upgrading, and managing Algorand participation nodes.
*   [Nodely](https://nodely.io) - Free Algorand Node/Indexer APIs, node operation guides, and daily snapshots.
*   [reti (⭐45)](https://github.com/algorandfoundation/reti) - Contracts, node daemon, and UI for decentralized consensus staking pools on Algorand.
*   [SubQuery](https://subquery.network) - Open, decentralized cross-chain data indexer supporting Algorand ([quickstart](https://subquery.network/doc/quickstart/quickstart_chains/algorand.html)).

### Bridges, Oracles & Telemetry

*   [Algorand MainNet Metrics](https://algorand.co/network-metrics) - Official live dashboard tracking Algorand scale, security, decentralization, and adoption.
*   [Allo Metrics](https://allo.info/metrics) - Real-time Algorand MainNet statistics and consensus telemetry.
*   [Aramid Finance](https://www.aramid.finance/) - Decentralized cross-chain bridge connecting Algorand with EVM networks.
*   [Gora](https://goranetwork.github.io/doc/) - Decentralized oracle network connecting Algorand smart contracts to off-chain data.

## DeFi & Ecosystem Applications

### DeFi & Real-World Assets

> Overview of active protocols built on Algorand. Informational only; do your own research before using any protocol.

*   [Akita Hyperspace](https://akita.community/) - Algorand super app combining ad-free social, ARC-58 smart wallets, guild treasuries, and post-quantum AI agents.
*   [Alpha Arcade](https://www.alphaarcade.com/) - Decentralized prediction market platform on Algorand.
*   [Folks Finance](https://folks.finance/) - Leading decentralized capital markets and lending protocol on Algorand.
*   [Folks Finance JS SDK (⭐42)](https://github.com/Folks-Finance/folks-finance-js-sdk) - Official Folks Finance Algorand Protocol SDK.
*   [Folks Router (⭐15)](https://github.com/Folks-Finance/folks-router) - Swap aggregation and routing SDK on Algorand by Folks Finance.
*   [fry.farm](https://fry.farm/) - Algorand DeFi and DePIN platform offering ASA staking, liquidity-pool farming, on-chain vaults, and swap aggregation.
*   [Haystack](https://hay.app/) - Algorand trading app and router for buying, selling, and swapping ALGO and ASAs.
*   [Lofty](https://www.lofty.ai/) - Tokenized real estate marketplace built on Algorand.
*   [Pact](https://www.pact.fi/) - Decentralized Automated Market Maker (AMM) built on Algorand.
*   [Subtopia](https://subtopia.io/) - Decentralized subscription management platform for dApps and creators accepting ALGO and ASAs.
*   [Tinyman](https://tinyman.org/) - Decentralized trading protocol and AMM on Algorand.
*   [Vestige](https://vestige.fi/) - Algorand DeFi analytics, swap aggregator, and ASA launchpad.

### Governance & Voting

*   [gGov (⭐4)](https://github.com/algorandfoundation/gGov) - Algorand General Governance 2026 framework and contracts.
*   [nft\_voting\_tool (⭐6)](https://github.com/algorandfoundation/nft_voting_tool) - Official Algorand Foundation tool for immutable on-chain voting.
*   [xGov Smart Contracts (⭐9)](https://github.com/algorandfoundation/xgov-beta-sc) - Official smart contracts powering Algorand xGov decentralized grant governance ([web UI (⭐7)](https://github.com/algorandfoundation/xgov-beta-web)).

## Learning & Community

### Workshops & Guides

*   [Algorand Python Workshop (⭐6)](https://github.com/algorand-devrel/algorand-python-workshop) - Hands-on workshop for building smart contracts with Algorand Python and AlgoKit.
*   [Algorand School (⭐82)](https://github.com/cusma/algorand-school) - Community 2023-era slide deck covering Algorand protocol fundamentals.
*   [Algorand TypeScript Workshop (⭐11)](https://github.com/algorand-devrel/algorand-typescript-workshop) - Hands-on workshop for building smart contracts with Algorand TypeScript and AlgoKit.
*   [Zero to Hero Blockchain Algorand (⭐14)](https://github.com/VKappaKV/Zero-To-Hero-blockchain-Algorand) - Curated community learning path for Algorand developers.

### Community Utilities

*   [Algorand Mempool Visualizer](https://mempool.algorand.ing/) - Real-time visualization of transactions entering the Algorand mempool.
*   [AlgoTables](https://algotables.github.io/) - Independent chain-derived data tables and exports for the Algorand ecosystem.
*   [algovanity](https://algovanity.com/) - Algorand vanity address generator ([source (⭐17)](https://github.com/Ripe/algovanity)).
*   [floop terminal](https://terminal.flooplabs.com/) - Live dashboard for Algorand meme tokens with price charts, holder snapshots, and shareable token cards.
*   [galvanity (⭐9)](https://github.com/shmutalov/galvanity) - Go-based Algorand vanity address generator.
*   [KERBIQ](https://kerbiq.eu) - Timestamping API that writes SHA-256 file hashes into Algorand transactions and returns proof files that anyone can verify against a public indexer.
*   [lazylora (⭐13)](https://github.com/aorumbayev/lazylora) - Terminal UI for exploring the Algorand Blockchain.
*   [PXke Algorand News](https://algorand.pxke.me/) - AI-run, human-supervised daily newspaper covering Algorand releases and ecosystem news.
*   [staketaxcsv (⭐269)](https://github.com/hodgerpodger/staketaxcsv) - Open-source Python backend for [stake.tax](https://stake.tax) generating tax CSVs for Algorand.
*   [TinyBar (⭐11)](https://github.com/aorumbayev/tinybar) - macOS menu bar app tracking ASA prices from Tinyman.
*   [txnDuck (⭐20)](https://github.com/No-Cash-7970/txnDuck) - Interactive transaction building tool for Algorand.
*   [wen-tools (⭐23)](https://github.com/LoafPickleWW/wen-tools) - Bulk ASA and NFT operations toolkit for Algorand.

## Standards (ARCs)

> Finalized and foundational Algorand Requests for Comments. Browse all standards in the [ARCs repository (⭐140)](https://github.com/algorandfoundation/ARCs) or [ARC Portal](https://arc.algorand.foundation).

*   [ARC-20 (⭐2)](https://github.com/algorandfoundation/arc20) - Smart ASA reference implementation for programmable assets.
*   [ARC-3 (⭐140)](https://github.com/algorandfoundation/ARCs/blob/main/ARCs/arc-0003.md) - Algorand Standard Asset parameters conventions for fungible and non-fungible tokens.
*   [ARC-32 (⭐140)](https://github.com/algorandfoundation/ARCs/blob/main/ARCs/arc-0032.md) - Application Specification standard.
*   [ARC-4 (⭐140)](https://github.com/algorandfoundation/ARCs/blob/main/ARCs/arc-0004.md) - Application Binary Interface (ABI) specification for smart contracts.
*   [ARC-56 (⭐140)](https://github.com/algorandfoundation/ARCs/blob/main/ARCs/arc-0056.md) - Extended Application Specification standard used by AlgoKit typed clients.
*   [ARC-62 (⭐2)](https://github.com/algorandfoundation/arc62) - ASA Circulating Supply standard and reference implementation.
*   [ARC-69 (⭐140)](https://github.com/algorandfoundation/ARCs/blob/main/ARCs/arc-0069.md) - On-chain ASA metadata convention using transaction notes.
*   [ARC-89 (⭐1)](https://github.com/algorandfoundation/arc89) - ASA Metadata Registry standard and reference implementation.

## Archived

> Defunct, archived, deprecated, or unmaintained projects have been moved to [ARCHIVED.md](https://github.com/awesome-algorand/awesome-algorand/blob/main/README.md/ARCHIVED.md) to keep the main list high-signal and current.

## Contributing

Contributions welcome! Read the [contribution guidelines](https://github.com/awesome-algorand/awesome-algorand/blob/main/README.md/CONTRIBUTING.md) first.

