# Awesome List Updates on Jan 01, 2027

7 awesome lists updated today.

[🏠 Home](/README.md) · [🔍 Search](https://www.trackawesomelist.com/search/) · [🔥 Feed](https://www.trackawesomelist.com/rss.xml) · [📮 Subscribe](https://trackawesomelist.us17.list-manage.com/subscribe?u=d2f0117aa829c83a63ec63c2f&id=36a103854c) · [❤️  Sponsor](https://github.com/sponsors/theowenyoung)



## [1. Awesome Opentofu](/content/virtualroot/awesome-opentofu/README.md)

### Official

*   [Documentation](https://opentofu.org/docs/)
*   [Installation](https://opentofu.org/docs/intro/install/)
*   [Releases (⭐31k)](https://github.com/opentofu/opentofu/releases)
*   [Blog](https://opentofu.org/blog/)
*   [Registry search](https://search.opentofu.org/)
*   [Milestones (⭐31k)](https://github.com/opentofu/opentofu/milestones)
*   [RFCs (⭐31k)](https://github.com/opentofu/opentofu/tree/main/rfc)
*   [CNCF project page](https://www.cncf.io/projects/opentofu/)
*   [Security policy (⭐31k)](https://github.com/opentofu/opentofu/security/policy)

### Community

*   [OpenTofu X (Twitter)](https://x.com/opentofuorg)
*   [OpenTofu YouTube](https://www.youtube.com/channel/UCgIzfj9QuWL9HHXIXq2A0Ig)

### Features

*   [1.13 - Functions to reduce unknown values during planning](https://opentofu.org/blog/opentofu-1-13-0/)
*   [1.12 - The destroy lifecycle meta-argument](https://opentofu.org/docs/v1.12/intro/whats-new/)
*   [1.11 - Ephemeral resources and write-only attributes](https://opentofu.org/docs/v1.11/intro/whats-new/#ephemeral-resources--write-only-attributes)
*   [1.11 - The enabled meta-argument](https://opentofu.org/docs/v1.11/intro/whats-new/#enabled-meta-argument)

### Tools / Forks and engines

*   [Conn3x](https://conn3x.org) - Manages server configuration over SSH in the same plan and state as cloud resources.
*   [gh-tofu (⭐0)](https://github.com/vmvarela/gh-tofu) - Patched OpenTofu build with Git and OCI (GHCR) remote state backends, installable as a GitHub CLI extension.
*   [oxid (⭐80)](https://github.com/ops0-ai/oxid) - Engine that runs OpenTofu configurations with the same providers, keeping state in SQLite or PostgreSQL with a lock per resource.

### Tools / CI

*   [applygate (⭐9)](https://github.com/Flurit/applygate) - Checks saved OpenTofu and Terraform plans before apply and allows, asks about or blocks risky changes such as destroyed databases or IAM wildcards.
*   [Crossplane provider-opentofu (⭐66)](https://github.com/upbound/provider-opentofu) - Crossplane provider that runs OpenTofu modules as managed resources in Kubernetes.
*   [drifthound (⭐85)](https://github.com/drifthoundhq/drifthound) - Continuous infrastructure drift detection with historical tracking and notifications.
*   [Infracost (⭐13k)](https://github.com/infracost/infracost) - Cloud cost estimates for OpenTofu and Terraform in your CLI and pull requests.
*   [terraform-plan (⭐64)](https://github.com/cds-snc/terraform-plan) - GitHub Action that runs an OpenTofu or Terraform plan and comments the changes on the pull request.
*   [TF-via-PR (⭐348)](https://github.com/noise-rest/tf-via-pr) - GitHub Action to init, plan and apply Terraform/OpenTofu via PR automation.
*   [tfcmt (⭐559)](https://github.com/suzuki-shunsuke/tfcmt) - Posts the results of OpenTofu and Terraform plan and apply as pull request comments.

### Tools / Tests

*   [cloudemu (⭐259)](https://github.com/stackshy/cloudemu) - Local emulator for AWS, Azure, Google Cloud, OCI and Kubernetes APIs in one container, for applying OpenTofu configurations without a cloud account.
*   [HomeCloud (⭐11)](https://github.com/solinode/homecloud) - Self-hosted, AWS-compatible server for applying and destroying OpenTofu AWS configurations locally or in CI, without an AWS account.
*   [Trivy (⭐42k)](https://github.com/aquasecurity/trivy) - Security scanner that finds IaC misconfigurations, including in `.tofu` files and modules from the OpenTofu Registry.

### Tools / Platforms

*   [Diffplane (⭐1)](https://github.com/diffplane/diffplane) - Self-hosted approval gate that applies OpenTofu changes only after OPA policy checks and approvals in GitLab merge requests, with a signed audit trail.
*   [env0](https://www.env0.com/) 💲 - Hosted IaC automation platform with native OpenTofu support, governance, cost estimation and drift detection.
*   [Harness IaCM](https://www.harness.io/products/infrastructure-as-code-management) 💲 - Infrastructure as Code Management with native OpenTofu support, pipelines, policy enforcement and drift detection.
*   [Nojam](https://nojam.io) 💲 - Self-hosted orchestrator that plans OpenTofu and Terraform changes to HashiCorp Vault and OpenBao on pull requests and applies only the approved plan.
*   [OTF (⭐725)](https://github.com/leg100/otf) - Open-source, self-hosted alternative to Terraform Enterprise that runs OpenTofu or Terraform.
*   [Scalr](https://scalr.com) 💲 - Hosted alternative to Terraform Cloud with native OpenTofu support, OPA policies and a private module registry.
*   [Spacelift](https://spacelift.io/) 💲 - Hosted IaC orchestration platform with native OpenTofu support, policy as code, drift detection and private workers.
*   [Stategraph (⭐1.4k)](https://github.com/stategraph/stategraph) - Open-source pull request automation for OpenTofu and Terraform (formerly Terrateam), plus a state backend with resource-level locking and state queryable via SQL.
*   [terrakube (⭐1.1k)](https://github.com/terrakube-io/terrakube) - Open-source platform with a private registry, remote state, custom flows, scheduled workspaces, and visual states.
*   [terrapod (⭐301)](https://github.com/mattrobinsonsre/terrapod) - Open-source, self-hosted OpenTofu and Terraform automation platform compatible with the Terraform Enterprise API.

### Tools / Registry

*   [GitLab Module Registry](https://docs.gitlab.com/user/packages/terraform_module_registry/) - Use GitLab projects as a private registry for Terraform modules.

### Tools / Helpers

*   [Cloudwright (⭐34)](https://github.com/xmpuspus/cloudwright) - AI-assisted tool that turns natural-language or YAML architecture specs into OpenTofu/Terraform configuration, with cost estimates and compliance reports.
*   [Pike (⭐941)](https://github.com/JamesWoolfenden/pike) - Calculates the IAM permissions needed to run your OpenTofu or Terraform code.
*   [tfsort (⭐240)](https://github.com/AlexNabokikh/tfsort) - Sorts variables and outputs in OpenTofu and Terraform files, including `.tofu` files.

### Learning / Helpers

*   [Getting Started with OpenTofu (LFEL1009)](https://training.linuxfoundation.org/express-learning/getting-started-with-opentofu-lfel1009/) - Free, self-paced Linux Foundation course of about 90 minutes with hands-on exercises and a badge.
*   [Infrastructure automation with OpenTofu](https://www.udemy.com/course/infrastructure-automation-with-opentofu-hands-on-devops/) 💲 - Learn infrastructure provisioning with lectures, quizzes, hands-on demos and coding exercises.
*   [OpenTofu for Beginners](https://dometrain.com/course/opentofu-for-beginners/) 💲 - Course of 42 lessons, each a graded lab run in the browser against a real OpenTofu install.
*   [OpenTofu Getting Started](https://opentofu.org/docs/intro/) - Official introduction to installing OpenTofu and the core init, plan and apply workflow.
*   [OpenTofu migration guide](https://opentofu.org/docs/intro/migration/) - Official step-by-step guide to switching an existing Terraform project to OpenTofu.
*   [OpenTofu: A Beginners Guide to a Terraform Fork](https://kodekloud.com/courses/opentofu-a-beginners-guide-to-a-terraform-fork-including-migration-from-terraform) 💲 - Video course with browser-based labs, covering the basics through modules and migration from Terraform.

### Media / Helpers

*   [CNCF - OpenTofu Day Europe 2026](https://www.youtube.com/playlist?list=PLj6h78yzYM2MW9GCPuLLzryH96c1Ah_mM)
*   [CNCF - OpenTofu Day North America 2026](https://www.youtube.com/playlist?list=PLaErU6su-iDc)

### Podcasts / Helpers

*   [Changelog - OpenTF for an open Terraform](https://changelog.com/podcast/556)

## [2. Awesome Testing](/content/TheJambo/awesome-testing/README.md)

### Software / Test Execution Infrastructure

*   [Antifailure (⭐49)](https://github.com/antifailure/antifailure) - Runs each pull request on a temporary copy of the app with a masked copy of its Postgres data, and reports slow migrations, broken user flows and slower queries.

## [3. Awesome Go](/content/avelino/awesome-go/README.md)

### Artificial Intelligence

*   [agent-manager (⭐745)](https://github.com/wainmann/agent-manager) - Terminal app that runs AI coding agent CLIs side by side in persistent tmux sessions, with live status and diff review.

## [4. Awesome Mac](/content/jaywcjlove/awesome-mac/README.md)

### Developer Tools / Developer Utilities

*   [Clew (⭐4)](https://github.com/RutaTang/Clew) - Open-source Integrated Understanding Environment (IUE) for reading, exploring, and understanding AI-generated and human-written code. [![](https://jaywcjlove.github.io/sb/ico/min-oss.svg "Open Source Software")](https://github.com/RutaTang/Clew) ![](https://jaywcjlove.github.io/sb/ico/min-free.svg "Freeware")

### Utilities / Productivity

*   [Tymbloc](https://shahriarpshuvo.github.io/tymbloc/) - Menu bar time block planner with a Kanban board, a work timer, an AI assistant, and an MCP server for Claude and other AI tools. [![](https://jaywcjlove.github.io/sb/ico/min-oss.svg "Open Source Software")](https://github.com/shahriarpshuvo/tymbloc) ![](https://jaywcjlove.github.io/sb/ico/min-free.svg "Freeware")

## [5. Free for Dev](/content/ripienaar/free-for-dev/README.md)

### Monitoring

*   [Cronlark](https://cronlark.com) - Heartbeat monitoring for cron jobs and scheduled tasks. Alerts you when a job is late, missing or reports a failure, then again on return to success. Free for personal projects, up to 20 monitors.

## [6. Awesome Iot](/content/HQarroum/awesome-iot/README.md)

### Software / Frameworks

*   [ioBroker (⭐1.4k)](https://github.com/ioBroker/ioBroker) - ioBroker is an open source smart home and building automation platform running on Node.js. More than 900 adapters connect devices and services such as Matter, Zigbee, KNX, Modbus and MQTT, with visual programming, dashboards and local data storage.

## [7. Awesome Gbdev](/content/gbdev/awesome-gbdev/README.md)

### Emulator Development / Misc

*   [Building a Game Boy emulator in JavaScript](https://imrannazar.com/GameBoy-Emulation-in-JavaScript) - Step by step tutorial.

### Tools / Graphics utilities

*   [Pixelorama (⭐12k)](https://github.com/Orama-Interactive/Pixelorama) - Free and open-source pixel art editor with indexed palettes and tilemap support, useful for Game Boy graphics.

### Tools / Music drivers and trackers

*   [Blargg's Audio Libraries](http://www.slack.net/~ant/libs/audio.html) - Audio libraries written in C++, including some relevant to the Game Boy (Game\_Music\_Emu, Gb\_Snd\_Emu, and Blip\_Buffer).

### Demos / Syntax highlighting packages

*   [pouët.net](https://www.pouet.net/prodlist.php?platform\[]=Gameboy\&platform\[]=Gameboy+Color\&page=1) - An archive of software demos for many systems, including the Game Boy and Game Boy Color.

---

- Next: [Dec 31, 2026](/content/2026/12/31/README.md)