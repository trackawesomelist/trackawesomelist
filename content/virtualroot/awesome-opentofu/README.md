# Track Awesome Opentofu Updates Daily

A curated list of OpenTofu tools, resources, and related projects.

[🏠 Home](/README.md) · [🔍 Search](https://www.trackawesomelist.com/search/) · [🔥 Feed](https://www.trackawesomelist.com/virtualroot/awesome-opentofu/rss.xml) · [📮 Subscribe](https://trackawesomelist.us17.list-manage.com/subscribe?u=d2f0117aa829c83a63ec63c2f&id=36a103854c) · [❤️  Sponsor](https://github.com/sponsors/theowenyoung) · [😺 virtualroot/awesome-opentofu](https://github.com/virtualroot/awesome-opentofu) · ⭐ 218 · 🏷️ DevOps

[ Daily / [Weekly](/content/virtualroot/awesome-opentofu/week/README.md) / [Overview](/content/virtualroot/awesome-opentofu/readme/README.md) ]

## [Jan 01, 2027](/content/2027/01/01/README.md)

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
*   [OpsCrew (⭐18)](https://github.com/opscrew-hub/opscrew) - Generates OpenTofu configuration and deployment workflows from an application repository.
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

## [Dec 18, 2026](/content/2026/12/18/README.md)

### Tools / Registry

*   [Depot Packages](https://depot.dev/docs/packages/terraform) 💲 - Managed private registry for modules and providers, with a cache for OpenTofu Registry providers.

## [Dec 16, 2026](/content/2026/12/16/README.md)

### Tools / Platforms

*   [Stack Lifecycle Deployment (⭐259)](https://github.com/D10S0VSkY-OSS/Stack-Lifecycle-Deployment) - Open source, self-hosted portal to plan, approve, deploy, detect drift and destroy Terraform, OpenTofu, Pulumi, CloudFormation, CDK, Ansible, Helm and Kustomize stacks, with workflows, schedules, cost estimates and an MCP server.

## [Dec 12, 2026](/content/2026/12/12/README.md)

### Tools / Wrappers

*   [Terradart (⭐56)](https://github.com/nozomi-koborinai/terradart) - Define infrastructure in Dart, synthesize standard Terraform JSON, and plan or apply with OpenTofu or Terraform.

## [Nov 23, 2026](/content/2026/11/23/README.md)

### Tools / CI

*   [cloud-drift-report (⭐5)](https://github.com/orchesterra/cloud-drift-report) - Read-only drift report for OpenTofu and Terraform (`plan -refresh-only`), plus AWS resources that no state file covers.

## [Nov 08, 2026](/content/2026/11/08/README.md)

### Tools / CI

*   [tofu-garnish (⭐1)](https://github.com/lowlydba/tofu-garnish) - GitHub Action to publish OpenTofu outputs as a static GitHub Pages site.

### Tools / Platforms

*   [Kumoss (⭐164)](https://github.com/InditexTech/kumoss) - Open-source, self-hosted AI assistant that plugs into your existing Git, LLM and identity stack, turning plain-language day-2 requests into plan-validated OpenTofu pull requests with drift reconciled.

## [Nov 02, 2026](/content/2026/11/02/README.md)

### Tools / Platforms

*   [Buddy](https://buddy.works) 💲 - Hosted CI/CD platform with native OpenTofu and Terraform plan, apply, and drift-detection actions, approval gates, and locked state storage.

## [Oct 25, 2026](/content/2026/10/25/README.md)

### Tools / Wrappers

*   [tofunix](https://gitlab.com/TECHNOFAB/tofunix) - Nix flake library and CLI for defining and applying OpenTofu infrastructure as type-safe Nix expressions.

### Tools / Platforms

*   [Semaphore UI](https://semaphoreui.com/) - Self-hosted web UI and API for scheduling and running Ansible, Terraform/OpenTofu and other DevOps automation tasks.
*   [Stackorder (⭐2)](https://github.com/stackorder/stackorder) - Open-source OpenTofu and Terraform orchestrator on GitHub Actions that resolves cross-stack dependencies and applies changes in waves.

## [Oct 07, 2026](/content/2026/10/07/README.md)

### Tools / CI

*   [c3x (⭐38)](https://github.com/c3xdev/c3x) - Cost estimates for OpenTofu code, including `.tofu` files and provider `for_each`, posted as a pull request comment.
*   [pre-commit-terraform (⭐3.8k)](https://github.com/antonbabenko/pre-commit-terraform) - Collection of pre-commit Git hooks for validating, formatting, and documenting Terraform and OpenTofu code.

### Tools / Tests

*   [Checkov (⭐9.3k)](https://github.com/bridgecrewio/checkov) - Static analysis tool that scans Terraform and OpenTofu templates for security and compliance misconfigurations.
*   [KICS (⭐2.8k)](https://github.com/Checkmarx/kics) - Open-source static analysis tool that finds security vulnerabilities and misconfigurations in IaC, including OpenTofu.

### Tools / State

*   [terraform-tui (⭐1.3k)](https://github.com/idoavrah/terraform-tui) - Terminal UI for browsing, applying, and managing Terraform/OpenTofu state and plans interactively.
*   [tfautomv (⭐899)](https://github.com/busser/tfautomv) - CLI that automatically generates `moved` blocks and state-move commands for refactoring Terraform/OpenTofu configurations.

### Tools / Helpers

*   [TerraVision (⭐1.7k)](https://github.com/patrickchugh/terravision) - Generate cloud architecture diagrams with official AWS, Azure and GCP icons from OpenTofu or Terraform code.

## [Sep 21, 2026](/content/2026/09/21/README.md)

### Tools / Helpers

*   [bare-devcontainer/templates (⭐3)](https://github.com/bare-devcontainer/templates/tree/main/src/opentofu) - Security-focused OpenTofu dev container with tofu-ls and a plugin cache volume. The base image is available at [bare-devcontainer/images (⭐3)](https://github.com/bare-devcontainer/images/tree/main/src/opentofu).

## [Sep 08, 2026](/content/2026/09/08/README.md)

### Tools / CI

*   [opentofu-updater-action (⭐1)](https://github.com/drumandbytes/opentofu-updater-action) - Keeps OpenTofu and Terraform providers, modules, Helm charts and container images up to date by opening pull requests.

## [Jul 25, 2026](/content/2026/07/25/README.md)

### Tools / Platforms

*   [Terramantle](https://terramantle.dev) 💲 - Free hosted module, state backend and private registry that maps module and provider dependencies and surfaces security, drift, and usage insights across your workspaces.

## [May 13, 2026](/content/2026/05/13/README.md)

### Tools / State

*   [tfimport (⭐50)](https://github.com/coolapso/tfimport) - Tool to automate state imports.

## [May 11, 2026](/content/2026/05/11/README.md)

### Official

*   [Weekly updates (⭐31k)](https://github.com/opentofu/opentofu/discussions/categories/weekly-updates)

### Features

*   [1.10 - Enhanced moved and removed blocks](https://opentofu.org/docs/v1.10/intro/whats-new/#enhanced-moved-and-removed-blocks)
*   [1.10 - External key providers](https://opentofu.org/docs/v1.10/intro/whats-new/#external-key-providers)
*   [1.10 - S3 native state locking](https://opentofu.org/docs/v1.10/intro/whats-new/#native-s3-state-locking)
*   [1.10 - Target and exclude files](https://opentofu.org/docs/v1.10/intro/whats-new/#target-and-exclude-files)

### Learning / Helpers

*   [Terraform Academy OpenTofu Practitioner Path](https://www.terraformacademy.app/max/labs/opentofu-basics.html) 💲 - Interactive browser-based lab on OpenTofu basics, including state and plan encryption.

## [Nov 28, 2025](/content/2025/11/28/README.md)

### Media / Helpers

*   [CNCF - OpenTofu Day North America 2025](https://www.youtube.com/playlist?list=PLj6h78yzYM2MATqCH0Tux6phUq9o4-lnG)

## [Nov 24, 2025](/content/2025/11/24/README.md)

### Features

*   [1.9 - Provider iteration with for\_each](https://opentofu.org/docs/v1.9/intro/whats-new/#provider-iteration-for_each)
*   [1.9 - The -exclude flag](https://opentofu.org/docs/v1.9/intro/whats-new/#the--exclude-flag)
*   [1.8 - Early variable and locals evaluation](https://opentofu.org/docs/v1.8/intro/whats-new/#early-variablelocals-evaluation)
*   [1.8 - Override files for OpenTofu (.tofu)](https://opentofu.org/docs/v1.8/intro/whats-new/#override-files-for-opentofu-keeping-compatibility)

### Tools / CI

*   [Burrito](https://docs.burrito.tf/latest/overview/) - A TACoS (Terraform Automation and Collaboration Software) that works inside Kubernetes.
*   [tofUI (⭐7)](https://github.com/65156/tofUI) - Easily export OpenTofu and Terraform plans in HTML for better readability.

## [Jul 14, 2025](/content/2025/07/14/README.md)

### Official

*   [Registry (⭐419)](https://github.com/opentofu/registry)
*   [Registry MCP Server (⭐115)](https://github.com/opentofu/opentofu-mcp-server#opentofu-mcp-server)
*   [Technical Steering Committee updates (⭐4)](https://github.com/opentofu/org/tree/main/TSC)

### Features

*   [1.10 - OCI registry support](https://opentofu.org/docs/cli/oci_registries/)

### Tools / Registry

*   [tofuref (⭐30)](https://github.com/djetelina/tofuref) - TUI for OpenTofu provider registry.

### Tools / Helpers

*   [OpenTofu Language Server (⭐197)](https://github.com/opentofu/tofu-ls) - The OpenTofu Language Server.
*   [VS Code Extension](https://open-vsx.org/extension/OpenTofu/vscode-opentofu) - Extension for Visual Studio Code with the OpenTofu Language Server adds editing features for OpenTofu files such as syntax highlighting, IntelliSense, code navigation, code formatting, module explorer.
*   [zed Extension (⭐8)](https://github.com/ashpool37/zed-extension-opentofu) - Extension for the Zed Editor.

### Media / Helpers

*   [CNCF - OpenTofu Day Europe 2025](https://www.youtube.com/playlist?list=PLj6h78yzYM2P1WUOx9Ny6Q3JJxiAs1A3M)

## [May 08, 2025](/content/2025/05/08/README.md)

### Tools / Helpers

*   [tfupdate (⭐660)](https://github.com/minamijoyo/tfupdate) - Update version constraints in your Terraform / OpenTofu configurations.

## [Apr 23, 2025](/content/2025/04/23/README.md)

### Podcasts / Helpers

*   [SE Radio: Christian Mesh on OpenTofu](https://se-radio.net/2025/01/se-radio-652-christian-mesh-on-opentofu/)

## [Nov 30, 2024](/content/2024/11/30/README.md)

### Media / Helpers

*   [CNCF - OpenTofu Day Europe 2024](https://www.youtube.com/playlist?list=PLnVotLM2Qsyiw_6Pd_9WxRRLdrUAs3c1c)
*   [CNCF - OpenTofu Day North America 2024](https://www.youtube.com/playlist?list=PLnVotLM2QsyhhCO5TgEUsAip601j3NUlm)

## [Nov 12, 2024](/content/2024/11/12/README.md)

### Features

*   [CanI.TF - Feature parity between Terraform and OpenTofu](https://cani.tf/)

## [Oct 15, 2024](/content/2024/10/15/README.md)

### Tools / CI

*   [Atlantis](https://www.runatlantis.io/) - Automating workflows via pull requests.

## [Aug 26, 2024](/content/2024/08/26/README.md)

### Learning / Helpers

*   [Migrating From Terraform To OpenTofu](https://www.youtube.com/watch?v=v9rJgtHzxUk) - Introduction to OpenTofu history and how to migrate.

### Podcasts / Helpers

*   [Kubernetes Podcast - OpenTofu, with Ohad Maislish](https://kubernetespodcast.com/episode/232-opentofu/)

## [Aug 03, 2024](/content/2024/08/03/README.md)

### Features

*   [1.7 - End-to-end encryption for state files](https://opentofu.org/docs/v1.7/intro/whats-new/#state-encryption)
*   [1.7 - Loopable import blocks](https://opentofu.org/docs/v1.7/intro/whats-new/#loopable-import-blocks)
*   [1.7 - Provider-defined functions](https://opentofu.org/docs/v1.7/intro/whats-new/#provider-defined-functions)
*   [1.7 - Removed block](https://opentofu.org/docs/v1.7/intro/whats-new/#removed-block)

### Tools / Wrappers

*   [pug (⭐706)](https://github.com/leg100/pug) - A terminal user interface for power users.

## [Jul 07, 2024](/content/2024/07/07/README.md)

### Tools / Registry

*   [library.tf](https://library.tf/) - An indexer of registries for providers and modules with insights and documentation.

## [Apr 10, 2024](/content/2024/04/10/README.md)

### Tools / Environment managers

*   [arkade (⭐4.6k)](https://github.com/alexellis/arkade) - CLI and Kubernetes app installer.

### Tools / CI

*   [tofu-controller (⭐1.8k)](https://github.com/flux-iac/tofu-controller) - GitOps OpenTofu and Terraform controller for Flux.

## [Apr 06, 2024](/content/2024/04/06/README.md)

### Official

*   [Office hours](https://www.youtube.com/watch?v=aEoMzUza6Ok\&list=PLnVotLM2QsyhCc1_8PA7fbVF-ixt4_XAY)

## [Apr 04, 2024](/content/2024/04/04/README.md)

### Media / Helpers

*   [OSS EU 2023 - Project Overview](https://www.youtube.com/watch?v=-8sOE9-icmY\&t=15116s)

### Podcasts / Helpers

*   [Contributor - Community-Driven IaC](https://www.contributor.fyi/opentofu)

## [Mar 02, 2024](/content/2024/03/02/README.md)

### Tools / Wrappers

*   [tf (⭐86)](https://github.com/dex4er/tf) - Less verbose and more friendly command outputs.

### Tools / Registry

*   [citizen (⭐651)](https://github.com/outsideris/citizen) - Private registry for modules and providers with support for multiple databases and storages.
*   [petra (⭐45)](https://github.com/devoteamgcloud/petra) - Private registry manager using Google Cloud Storage.
*   [tapir (⭐239)](https://github.com/PacoVK/tapir) - Private registry for modules and providers with a UI.
*   [terraform-registry (⭐119)](https://github.com/nrkno/terraform-registry) - Modules registry with authentication and support for multiple backends.
*   [terralist (⭐533)](https://github.com/terralist/terralist) - Private registry for providers and modules.
*   [terrareg (⭐349)](https://github.com/MatthewJohn/terrareg) - Open-source modules registry with UI, optional Git integration and deep analysis.
*   [terustry (⭐72)](https://github.com/veepee-oss/terustry) - Proxy registry for providers.

## [Feb 28, 2024](/content/2024/02/28/README.md)

### Tools / Wrappers

*   [Terragrunt (⭐10k)](https://github.com/gruntwork-io/terragrunt) - Keep your configurations DRY, work with multiple modules, and manage remote state.

### Tools / Tests

*   [Terratest (⭐8k)](https://github.com/gruntwork-io/terratest) - Go library that makes writing automated tests for your infrastructure code easier.

### Tools / Registry

*   [hermitcrab (⭐51)](https://github.com/seal-io/hermitcrab) - Registry network mirroring service compatible with OpenTofu.
*   [terrac (⭐33)](https://github.com/haoliangyu/terrac) - Minimal private module registry compatible with OpenTofu.

## [Feb 22, 2024](/content/2024/02/22/README.md)

### Tools / Wrappers

*   [Atmos (⭐1.4k)](https://github.com/cloudposse/atmos) - Orchestration tool that keeps environment configuration DRY.

### Tools / Helpers

*   [tfschema (⭐315)](https://github.com/minamijoyo/tfschema) - Schema inspector for providers.

## [Feb 21, 2024](/content/2024/02/21/README.md)

### Official

*   [Fork announcement](https://opentofu.org/announcement)

### Tools / Wrappers

*   [easy\_infra (⭐78)](https://github.com/SeisoLLC/easy_infra) - Docker container to simplify and secure the use of infrastructure as code.
*   [Terramate (⭐3.7k)](https://github.com/terramate-io/terramate) - Automation, orchestration, and code generation for OpenTofu, Terraform, Kubernetes, and others.
*   [tfam (⭐24)](https://github.com/Ant0wan/tfam) - Rust-powered wrapper for concurrent Terraform/OpenTofu apply, enabling multi-deployment support.
*   [tfwrapper (⭐158)](https://github.com/claranet/tfwrapper) - Python wrapper that simplifies OpenTofu usage and enforces best practices.

### Tools / CI

*   [pre-commit-opentofu (⭐104)](https://github.com/tofuutils/pre-commit-opentofu) - Git pre-commit hooks plugin.

### Tools / State

*   [tfmigrate (⭐1.3k)](https://github.com/minamijoyo/tfmigrate) - State migration tool.

### Tools / Platforms

*   [digger (⭐5.1k)](https://github.com/diggerhq/digger) - Open-source IaC orchestration tool. Digger allows you to run IaC in your existing CI pipeline.

### Tools / Registry

*   [boring-registry (⭐310)](https://github.com/boring-registry/boring-registry) - An open-source module and provider registry compatible with OpenTofu.

### Tools / Helpers

*   [terratag (⭐1.1k)](https://github.com/env0/terratag) - CLI tool allowing for tags or labels to be applied across an entire set of OpenTofu/Terraform files.

### Learning / Helpers

*   [OpenTofu Course](https://killercoda.com/quincycheng/course/course_opentofu) - Interactive tutorials.
*   [Terraform in Depth](https://www.manning.com/books/terraform-in-depth) 💲 - Book with OpenTofu sections.

## [Feb 09, 2024](/content/2024/02/09/README.md)

### Media / Helpers

*   [Code To Cloud - Getting Started With OpenTofu](https://www.youtube.com/watch?v=HeUz6TMg82U)

## [Jan 31, 2024](/content/2024/01/31/README.md)

### Podcasts / Helpers

*   [TheIaCPodcast - Expert Panel on OpenTofu GA Release, Licensing, and OSS Future](https://www.theiacpodcast.com/episode/expert-panel-on-opentofu-ga-release-licensing-and-oss-future)

## [Jan 17, 2024](/content/2024/01/17/README.md)

### Community

*   [OpenTofu Slack](https://opentofu.org/slack)

### Tools / Environment managers

*   [tenv (⭐1.5k)](https://github.com/tofuutils/tenv) - Terraform and OpenTofu version manager written in Go.

## [Jan 04, 2024](/content/2024/01/04/README.md)

### Tools / Environment managers

*   [tofuenv (⭐240)](https://github.com/tofuutils/tofuenv) - OpenTofu version manager inspired by tfenv.

## [Dec 20, 2023](/content/2023/12/20/README.md)

### Tools / Environment managers

*   [tfswitcher (⭐4)](https://github.com/ASleepyCat/tfswitcher) - Terraform and OpenTofu version switcher written in Rust.

## [Nov 13, 2023](/content/2023/11/13/README.md)

### Tools / CI

*   [terraform-github-actions (⭐1k)](https://github.com/dflook/terraform-github-actions) - GitHub Actions for OpenTofu.

## [Oct 31, 2023](/content/2023/10/31/README.md)

### Tools / CI

*   [setup-opentofu (⭐183)](https://github.com/opentofu/setup-opentofu) - Set up OpenTofu CLI in your GitHub Actions workflow.

## [Oct 18, 2023](/content/2023/10/18/README.md)

### Tools / Environment managers

*   [asdf-opentofu (⭐33)](https://github.com/virtualroot/asdf-opentofu) - OpenTofu plugin for asdf version manager.

## [Oct 13, 2023](/content/2023/10/13/README.md)

### Official

*   [OpenTofu repository (⭐31k)](https://github.com/opentofu/opentofu) 🎉

### Community

*   [OpenTofu GitHub Discussion](https://github.com/orgs/opentofu/discussions)
*   [OpenTofu LinkedIn](https://www.linkedin.com/company/opentofuorg/)

### Media / Helpers

*   [OSS EU 2023 - Announcement](https://www.youtube.com/watch?v=Ha77rpusEDM\&t=1190s)

### Podcasts / Helpers

*   [Ned in the Cloud - IaC Live Stream](https://www.youtube.com/watch?v=p0vDydkUWB4)
*   [Arrested DevOps - What's Up With Open Terraform?](https://www.arresteddevops.com/open-tofu/)
*   [OpenObservability - Terraform is no longer open source. Is OpenTF the successor?](https://www.youtube.com/watch?v=5QdUs9VKq5g)
*   [Oxide and Friends - Fork in the road for Terraform?](https://www.youtube.com/watch?v=QaU94LY891M)