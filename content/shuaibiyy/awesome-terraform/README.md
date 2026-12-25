# Track Awesome Terraform Updates Daily

Curated list of resources on HashiCorp's Terraform and OpenTofu

[🏠 Home](/README.md) · [🔍 Search](https://www.trackawesomelist.com/search/) · [🔥 Feed](https://www.trackawesomelist.com/shuaibiyy/awesome-terraform/rss.xml) · [📮 Subscribe](https://trackawesomelist.us17.list-manage.com/subscribe?u=d2f0117aa829c83a63ec63c2f&id=36a103854c) · [❤️  Sponsor](https://github.com/sponsors/theowenyoung) · [😺 shuaibiyy/awesome-terraform](https://github.com/shuaibiyy/awesome-tf) · ⭐ 6.7K · 🏷️ Back-End Development

[ Daily / [Weekly](/content/shuaibiyy/awesome-terraform/week/README.md) / [Overview](/content/shuaibiyy/awesome-terraform/readme/README.md) ]

## [Dec 25, 2026](/content/2026/12/25/README.md)

### Learning and Studying

*   [BytePatterns: Terraform Associate (004) practice exam](https://bytepatterns.com/certifications/terraform-associate) - Free timed 57-question practice exam for the HashiCorp Terraform Associate (004) exam, no signup, with every answer option explained. Further exams are paid. :heavy\_dollar\_sign:
*   [IT Playbook: Terraform on AWS](https://itplaybook.org/courses/terraform-aws-deep-dive/index.html) - Text course in 13 chapters with audio narration covering state, modules, providers, testing, CI and production operations, with AWS as the example provider. A [Google Cloud edition](https://itplaybook.org/courses/terraform-gcp-deep-dive/index.html) covers the same ground on GCP. Chapter 1 of each is free without an account. :heavy\_dollar\_sign:

### Tutorials and Blog Posts / Beginner Guides

*   [Terraform Security Guide](https://www.sysdig.com/blog/terraform-security-best-practices) - Blog post describing security best practices when working with Terraform

### Tutorials and Blog Posts / How-To

*   [Terraform for Indie Hackers: Just Enough Infrastructure as Code](https://hboon.com/terraform-for-indie-hackers-just-enough-infrastructure-as-code/) - Four-file setup for one Hetzner Cloud server with cloud-init, a cloud firewall and Cloudflare DNS records, with Kamal handling app deploys.
*   [Terraform moved blocks: refactor into a module and switch count to for\_each without a destroy](https://runbook-lab.pages.dev/posts/terraform-moved-block-module-count-to-for-each/) - Plan output with and without moved blocks, run on Terraform 1.17.2 with the local provider.

### Tutorials and Blog Posts / Multi-Environment Configuration

*   [Terraform, VPC, and why you want a tfstate file per env](https://charity.wtf/p/terraform-vpc-and-why-you-want-a-tfstate-file-per-env) - Some gotchas surrounding using Terraform in large projects with multiple environments and how to avoid them.

### Tutorials and Blog Posts / Miscellaneous

*   [Two Weeks with Terraform](https://charity.wtf/p/two-weeks-with-terraform) - Some hard-earned experience from using Terraform in the wild, and some operational wisdom.

### Community Modules / Miscellaneous

*   [azure-integration-platform (⭐9)](https://github.com/rozekszymon/azure-integration-platform) - Layered azurerm modules for Azure integration platforms (Service Bus, Function Apps, Key Vault, API Management, Logic Apps), with mocked `terraform test` examples and OIDC pipelines for GitHub Actions and Azure DevOps.
*   [terraform-azurerm-firewall-forced-tunneling (⭐0)](https://github.com/dwoitzik/terraform-azurerm-firewall-forced-tunneling) - Azure Firewall with forced tunneling, KMS and Entra ID bypass routes, IP Groups and baseline FQDN policies, structured to avoid the route table / firewall dependency cycle.
*   [terraform-azurerm-hub-spoke (⭐0)](https://github.com/dwoitzik/terraform-azurerm-hub-spoke) - Azure hub and spoke network with NSGs, centralized Private DNS zones linked to every VNet, and lifecycle handling for DeployIfNotExists policy changes.

### Managed Registries / Miscellaneous

*   [Depot Packages](https://depot.dev/docs/packages/terraform) - Managed private registry for Terraform and OpenTofu modules and providers, with caching for public provider downloads. :heavy\_dollar\_sign:

### Providers / Vendor supported providers

*   [terraform-provider-autotouch (⭐0)](https://github.com/Autotouch-AI/terraform-provider-autotouch) - Provider for [Autotouch AI](https://www.autotouch.ai) to manage B2B leads, companies, and API authentication checks.
*   [terraform-provider-ffxf (⭐0)](https://github.com/ffxfnet/terraform-provider-ffxf) - Provider for [FFxF](https://ffxf.net): VMs, private networks, firewalls and load balancers in Montréal, Canada. Terraform + OpenTofu.
*   [terraform-provider-levelrail (⭐2)](https://github.com/glincker/terraform-provider-levelrail) - Terraform and OpenTofu provider for Levelrail, a self-hosted deployment platform.
*   [terraform-provider-linode (⭐219)](https://github.com/linode/terraform-provider-linode) - Provider for Linode.
*   [terraform-provider-noderings (⭐0)](https://github.com/noderings/terraform-provider-noderings) - Provider for the [NodeRings](https://noderings.com) infrastructure marketplace.
*   [terraform-provider-odinex (⭐0)](https://github.com/odinex-cloud/terraform-provider-odinex) - Provider for [Odinex Cloud](https://odinex.cloud) servers, volumes, networks, firewalls and load balancers. :heavy\_dollar\_sign:
*   [terraform-provider-phase (⭐5)](https://github.com/phasehq/terraform-provider-phase) - Provider for [Phase](https://phase.dev/), an open-source secrets manager.
*   [terraform-provider-probectl (⭐0)](https://github.com/ctlplne/probectl/tree/main/cmd/terraform-provider-probectl) - Manage synthetic tests and SNMP trap alert routes in [probectl (⭐0)](https://github.com/ctlplne/probectl/blob/main/deploy/terraform/README.md#native-probectl-provider).
*   [terraform-provider-runcrate (⭐0)](https://github.com/runcrateai/terraform-provider-runcrate) - Provider for [Runcrate](https://www.runcrate.ai/): manage on-demand GPU instances, SSH keys, firewall rules, storage volumes, and managed HTTPS links on Terraform and OpenTofu.
*   [terraform-provider-statusdrift (⭐0)](https://github.com/apptlysoft/terraform-provider-statusdrift) - Provider for [StatusDrift](https://statusdrift.com) uptime monitoring: monitors, incidents, status pages and on-call schedules.
*   [terraform-provider-systeam (⭐0)](https://github.com/systeampl/terraform-provider-systeam) - Provider for [SysChecks](https://syschecks.com) uptime monitoring: checks, on-call schedules, escalation policies and status pages as code. Works with Terraform and OpenTofu. :heavy\_dollar\_sign:
*   [terraform-provider-trstctl (⭐25)](https://github.com/ctlplne/trstctl/tree/main/clients/terraform) - Manage certificate profiles and application secrets in [trstctl (⭐25)](https://github.com/ctlplne/trstctl/blob/main/docs/terraform-provider.md).
*   [terraform-provider-twelvehappy (⭐0)](https://github.com/12happyhq/terraform-provider-twelvehappy) - Provider for [12happy](https://www.12hpy.com) uptime monitoring: monitors, alert channels, status pages and maintenance windows as code.
*   [terraform-provider-underpass (⭐0)](https://github.com/GetUnderpass/terraform-provider-underpass) - Provider for the [Underpass](https://getunderpass.com/) mesh VPN: auth keys, access rules, settings, DNS and machines.

### Providers / Community providers

*   [terraform-provider-s3-orchestrator (⭐95)](https://github.com/afreidah/s3-orchestrator/tree/main/terraform/terraform-provider-s3-orchestrator) - Terraform provider for s3-orchestrator, managing virtual buckets and their compression and encryption, users, credentials and grants on a deployment that orchestrates data across S3-compatible providers.
*   [terraform-provider-nemo (⭐1)](https://github.com/sntns/terraform-provider-nemo) - Deploys applications made of containers on Docker hosts, with Compose or Swarm, as versioned bundles built from compose files. Terraform + OpenTofu.
*   [terraform-provider-netcup (⭐4)](https://github.com/hornc-greedy/terraform-provider-netcup) - Terraform provider for netcup: DNS on CCP and CloudDNS, and existing servers via the SCP REST API.
*   [terraform-provider-swarm (⭐2)](https://github.com/sntns/terraform-provider-swarm) - Inits or adopts a Docker Swarm cluster and keeps its nodes' roles, labels and availability. Terraform + OpenTofu.

### Testing / Community providers

*   [cloudemu (⭐259)](https://github.com/stackshy/cloudemu) - Local emulator for AWS, Azure, GCP, OCI and Kubernetes APIs; point the Terraform providers at it to plan and apply without a cloud account.
*   [HomeCloud (⭐11)](https://github.com/solinode/homecloud) - Self-hosted, AWS-compatible cloud in a single binary. Point the `hashicorp/aws` provider at it to apply, test and destroy AWS configurations against local containers and VMs.

### Tools / Community providers

*   [applygate (⭐9)](https://github.com/Flurit/applygate) - Hook for AI coding agents (Claude Code, Codex) that blocks or asks before Terraform and cloud commands run, and a plan check that judges saved plans in CI for destroyed databases, lost protection and IAM wildcards. Also available as a [GitHub Action (⭐9)](https://github.com/Flurit/applygate/blob/main/docs/ci.md). Pre-1.0, and not a sandbox.
*   [balcony](https://balcony.og-y.com/) - CLI tool for easy AWS API reads. Also generates Terraform import-blocks, and actual Terraform Resource code.
*   [c3x (⭐38)](https://github.com/c3xdev/c3x) - Open source cost estimation for Terraform, OpenTofu, Terragrunt and CloudFormation, in the CLI and as a pull request comment. No account or API key; works offline.
*   [cloud-drift-report (⭐5)](https://github.com/orchesterra/cloud-drift-report) - Read-only CLI that compares a live AWS account with Terraform/OpenTofu state or CloudFormation stacks, ranks drift by risk, lists resources no IaC manages with generated `import` blocks, and flags idle resources. Outputs Markdown, HTML, JSON and SARIF; also runs as a GitHub Action.
*   [CloudForge Terraform Validator](https://cloud4ge.com/tools/terraform-validator) - Browser-based HCL syntax and static checks with SARIF export, without initializing providers.
*   [Compass (⭐0)](https://github.com/beamreach-ai/compass) - Maps an AWS account to the Terraform state and module that manages each resource, and opens pull requests with generated configuration and import blocks for unmanaged or drifted resources. [Install guide](https://beamreach.ai/compass/install.html).
*   [Hozo (⭐0)](https://github.com/unz47/hozo) - Browser-based AWS diagram editor that writes Terraform (awscc and aws providers), CloudFormation and CDK from the diagram. Generated code is checked with `terraform validate` in CI.
*   [InfraForge Terraform plan check](https://infraforge.agency/tools/terraform-plan-check/) - Free browser-based check of a terraform plan or its JSON that lists the changes to read before applying: data-holding resources replaced or destroyed, resources destroyed because they left the code, and access opened to the internet.
*   [Infraglass (⭐0)](https://github.com/ityashag/infraglass) - Reads a Terraform plan and ranks the changes to review: stateful resources replaced or deleted, failed checks, drift, broad IAM statements and the blast radius of each change. Local, read-only, with a CI gate and GitHub Action.
*   [Ironlined AWS egress analyzer (⭐0)](https://github.com/Ironlined/aws-readiness-tools/blob/main/guides/egress-plan.md) - Checks Terraform plan JSON locally for broad outbound rules, gateway endpoints and potential NAT processing savings.
*   [kadet-hub](https://kadet-hub.org) - Catalog of Kapitan generators, including Terraform generators for AWS, AzureRM, Google Cloud and Open Telekom Cloud, published as OCI artifacts with SBOMs.
*   [Loom (⭐342)](https://github.com/ClickHouse/loom) - Self-hosted memory and code index for coding agents. Resolves Terraform and Terragrunt references and local module sources, among other languages.
*   [oxid (⭐80)](https://github.com/ops0-ai/oxid) - Pre-1.0 open-source engine written in Rust that runs Terraform and OpenTofu configurations with the same providers, without the terraform binary. State is kept in SQLite or PostgreSQL with a lock per resource, and state and run history can be queried with read-only SQL.
*   [provlift (⭐2)](https://github.com/provlift/provlift) - Upgrade provider version constraints across every module in a repository, respecting ceilings declared by shared modules, and regenerate lock files for each target platform. Supports OpenTofu.
*   [rds-pg14-audit (⭐0)](https://github.com/stephanet88/rds-pg14-audit) - Scans Terraform, CDK, and CloudFormation for AWS RDS PostgreSQL 11 to 14 instances and estimates their Extended Support surcharges.
*   [Terradart (⭐54)](https://github.com/nozomi-koborinai/terradart) - Define infrastructure in Dart, synthesize standard Terraform JSON, and plan or apply with OpenTofu or Terraform.
*   [Terraform Plan Viewer](https://freetools.nife.io/terraform-plan-viewer/) - Browser-based viewer for Terraform plan and state JSON that processes files locally.
*   [terraform-ui (⭐6)](https://github.com/lmarqs/terraform-ui) - Terminal UI for reviewing Terraform and OpenTofu plans as a tree, with risk levels and targeted apply.
*   [terragrunt-atlantis-config (⭐6)](https://github.com/dbccompany/terragrunt-atlantis-config) - Generate Atlantis config for Terragrunt projects.
*   [VPC Subnet Planner](https://jhooq.com/tools/vpc-subnet-planner/) - Browser-based planner that lays out VPC subnets per availability zone, checks the CIDR against ranges already in use, and exports the AWS plan as Terraform that derives each subnet with `cidrsubnet()`.

### Tools / CI

*   [neptune (⭐6)](https://github.com/devopsfactory-io/neptune) - Runs Terraform and OpenTofu plan and apply on pull requests in GitHub Actions, with stack locks in GCS or S3.
*   [terragrunt-plan-summary (⭐1)](https://github.com/leohori/terragrunt-plan-summary) - GitHub Action that summarizes a `terragrunt run --all plan` in one pull request comment from the JSON plans: per-unit changes, the reason for each replacement or destroy, security-sensitive AWS changes, protected resources and units whose plan failed. Also on the [GitHub Marketplace](https://github.com/marketplace/actions/terragrunt-plan-summary).

### Tools / VS Code Extensions

*   [TerraformGuard (⭐0)](https://github.com/loaitayem/terraformguard-hcl-audit) - VS Code extension that flags risky Terraform and cloud IAM settings offline as you edit.

### Boilerplates / VS Code Extensions

*   [Cloud Reference Architectures (⭐1)](https://github.com/antoniopaya22/cloud-reference-architectures) - The same architecture problems solved on AWS, Azure, Google Cloud and on-premises. Ten of the 32 cases include Terraform for the three clouds, tested offline with `terraform test` and mock providers.

### Self-hosted Terraform Platforms / VS Code Extensions

*   [OpenTaco (⭐5.1k)](https://github.com/diggerhq/digger) (formerly Digger) - Open Source Alternative to Terraform Cloud - Run Terraform plan & apply jobs in your CI.
*   [Stack Lifecycle Deployment (⭐259)](https://github.com/D10S0VSkY-OSS/Stack-Lifecycle-Deployment) - Open source, self-hosted portal to plan, approve, deploy, detect drift and destroy Terraform, OpenTofu, Pulumi, CloudFormation, CDK, Ansible, Helm and Kustomize stacks, with workflows, schedules, cost estimates and an MCP server.
*   [Stategraph Orchestration](https://stategraph.com/product/orchestration) (formerly Terrateam) - Plans, approves and applies Terraform and OpenTofu changes from pull requests, on your own GitHub Actions or GitLab CI runners. [Open source (⭐1.4k)](https://github.com/stategraph/stategraph).
*   [Nojam](https://nojam.io) - Self-hosted orchestrator that plans and applies Terraform and OpenTofu changes to HashiCorp Vault and OpenBao from pull requests. Applies only the approved plan, with a short-lived Vault credential for each job, holds destructive Vault changes for a person, and keeps a hash-chained audit log. Closed source; free Community edition. :heavy\_dollar\_sign:
*   [Stackorder (⭐2)](https://github.com/stackorder/stackorder) - Open-source Terraform and OpenTofu orchestrator on GitHub Actions that plans affected stacks on pull requests and applies them in dependency waves without storing state or cloud credentials on the server.

### Managed Terraform Platforms :heavy_dollar_sign: / VS Code Extensions

*   [Stategraph Infrastructure as a Database](https://stategraph.com/product/infrastructure-as-a-database) - Keeps Terraform and OpenTofu state in PostgreSQL as a graph instead of a file, so that teams can run plans and applies in parallel and query the state. :heavy\_dollar\_sign:
*   [ops0](https://ops0.com/) - Cloud operations platform that discovers existing AWS, Azure, Google Cloud and Kubernetes resources, generates Terraform or OpenTofu code for unmanaged ones, detects drift, and runs plans through policy checks and approvals. :heavy\_dollar\_sign:

## [Dec 24, 2026](/content/2026/12/24/README.md)

### Managed Terraform Platforms :heavy_dollar_sign: / VS Code Extensions

*   [Scalr](https://scalr.com) - Scalr is a drop-in upgrade to Terraform Cloud. :heavy\_dollar\_sign:

## [Nov 24, 2026](/content/2026/11/24/README.md)

### Community

*   [Terraform and OpenTofu Skill for AI Agents (⭐2.5k)](https://github.com/antonbabenko/terraform-skill) - Agent skill with Terraform and OpenTofu best practices for testing, module design, CI/CD workflows and production patterns. Works with Claude Code, Codex, Cursor, Copilot, Gemini CLI, OpenCode, Kiro and other Agent Skills-compatible tools.

### Tutorials and Blog Posts / Multi-Environment Configuration

*   [Terraform Design Patterns: the Terrafile](https://web.archive.org/web/20260213070554/https://bensnape.com/2016/01/14/terraform-design-patterns-the-terrafile/) - Managing Terraform modules and their versions within Terraform projects with Terrafile.

### Providers / Vendor supported providers

*   [terraform-provider-aws (compliance.tf) (⭐11)](https://github.com/compliancetf/terraform-provider-aws) - AWS provider for Terraform and OpenTofu by compliance.tf. Runs the unmodified `hashicorp/aws` provider and checks `aws_*` resources against compliance controls before apply. Warns by default; can fail the run in CI.

### Tools / Community providers

*   [ctfkit (⭐4)](https://github.com/compliancetf/ctfkit) - Offline analyzer for Terraform and OpenTofu configuration, plans and module manifests. Writes SARIF findings. Needs no cloud credentials. Also available as a [GitHub Action (⭐2)](https://github.com/compliancetf/ctfkit-action).
*   [modulestf (⭐394)](https://github.com/modulestf/modulestf) - Agent skills for Claude Code and Codex that review, fix and maintain reusable Terraform modules by the rules of terraform-aws-modules. Rules: [modules.tf/rules](https://modules.tf/rules/).
*   [mtf-facts (⭐28)](https://github.com/modulestf/facts) - Offline Go CLI that parses Terraform module trees and reports rule results, findings with evidence, and interface and provider schema diffs. Works as a standalone module linter.
*   [repro-lambda (⭐15)](https://github.com/antonbabenko/repro-lambda) - Builds byte-identical AWS Lambda packages on macOS and Linux, uploads them to S3 by content hash, and passes them to terraform-aws-lambda as `s3_existing_package`, so `terraform plan` builds nothing.

## [Oct 31, 2026](/content/2026/10/31/README.md)

### Tools / Community providers

*   [tf-exclude (⭐6)](https://github.com/eurafaeldecarvalho/tf-exclude) - Runs `terraform plan`/`apply`/`destroy` on every resource except the ones you name, plus their dependents, by computing the `-target` list from the plan and dependency graph.

## [Oct 03, 2026](/content/2026/10/03/README.md)

### Tools / Community providers

*   [CloudBurn (⭐1.8k)](https://github.com/towardsthecloud/cloudburn) - AWS cost policy checks for Terraform and CloudFormation in CI and live AWS accounts.

## [Sep 21, 2026](/content/2026/09/21/README.md)

### Tutorials and Blog Posts / Miscellaneous

*   [The terraform-docs GitHub Action: A Complete CI Setup Guide](https://devtoolhub.com/terraform-docs-github-action/) - Generating and auto-committing module docs on every PR with terraform-docs, including the OIDC/permissions gotchas that break it in CI.

### Community Modules / Miscellaneous

*   [terraform-helm-cloud-carbon-footprint (⭐0)](https://github.com/fabiocicerchia/terraform-helm-cloud-carbon-footprint) - Terraform/Helm module to deploy Cloud Carbon Footprint on Kubernetes.

### Providers / Vendor supported providers

*   [terraform-provider-featureflip (⭐0)](https://github.com/canopy-labs/terraform-provider-featureflip) - Provider for [Featureflip](https://featureflip.io/) feature flags: projects, environments, flags, targeting rules, segments and SDK keys.

### Tools / Community providers

*   [TerraDrift (⭐0)](https://github.com/niravraychura/terradrift) - Self-hosted Terraform/OpenTofu drift CLI for CI and cron (plan-based; not unmanaged-resource inventory).

## [Sep 09, 2026](/content/2026/09/09/README.md)

### Tutorials and Blog Posts / Beginner Guides

*   [Complete Terraform Course in French (Free)](https://blog.stephane-robert.info/docs/infra-as-code/provisionnement/terraform/) – A comprehensive and free course in French to master Terraform, from beginner to advanced usage, with hands-on examples and best practices.

### Tools / Community providers

*   [tfmodcache (⭐3)](https://github.com/Rezarys/tfmodcache) - Local, shared module cache for Terraform and OpenTofu; `terraform init` stops re-downloading modules it already has. I am the author.

## [Sep 07, 2026](/content/2026/09/07/README.md)

### Learning and Studying

*   [DevOpsLesson Terraform Playground](https://devopslesson.com/playground/terraform) - Free browser-based Terraform simulator with guided HCL exercises and practice commands.

### Tutorials and Blog Posts / Beginner Guides

*   [Introduction to Terraform](https://devopslesson.com/tutorials/terraform/introduction-to-terraform) - Beginner-friendly guide to Terraform fundamentals — providers, resources, state, and your first apply with hands-on examples.

### Tutorials and Blog Posts / Azure

*   [azure-az104 (⭐1)](https://github.com/victorlane/azure-az104) - AZ-104 Azure Administrator study notes and hands-on Terraform examples, including a landing-zone reference architecture.

### Community Modules / Miscellaneous

*   [terraform-helm-carbon-intensity-exporter (⭐0)](https://github.com/fabiocicerchia/terraform-helm-carbon-intensity-exporter) - Terraform/Helm module to deploy the Kubernetes Carbon Intensity Exporter.

### Providers / Vendor supported providers

*   [terraform-provider-nxip (⭐0)](https://github.com/uk-sw/terraform-provider-nxip) - Provider for [nxip](https://nx-ip.com), IPAM with pool-based CIDR allocation across cloud and on-premise. :heavy\_dollar\_sign:

### Providers / Community providers

*   [terraform-provider-seekrit (⭐0)](https://github.com/seekritdev/terraform-provider-seekrit) - Manage seekrit apps, environments, groups, service tokens, key grants and secrets. Write-only arguments and ephemeral resources keep secret values out of state.

### Tools / Community providers

*   [Cynative (⭐236)](https://github.com/cynative/cynative) - Open-source security agent framework for reviewing Terraform configurations and investigating live infrastructure through read-only cloud APIs.
*   [Datadef](https://datadef.io/repo-to-diagram) - Generates architecture diagrams and docs from a Terraform repo: parses `.tf` files without running `terraform init` or reading state, draws modules as zones with per-environment counts, re-syncs daily. :heavy\_dollar\_sign:
*   [SyncVey (⭐0)](https://github.com/MR-TABATA/SyncVey) - Self-hosted AWS asset ledger with attribute-level drift detection between tfstate and live AWS state, scheduled scans, and middleware EOL alerts.

## [Sep 05, 2026](/content/2026/09/05/README.md)

### Learning and Studying

*   [Terraform Terminal Simulator](https://devops-daily.com/games/terraform-terminal-simulator) - Practice init, plan, and apply in a simulated terminal in the browser. Free and open source, no signup.

### Community Modules / Miscellaneous

*   [terraform-helm-kepler (⭐0)](https://github.com/fabiocicerchia/terraform-helm-kepler) - Terraform module to deploy Kepler (Kubernetes power profiling) via Helm.

### Providers / Community providers

*   [terraform-provider-seerr (⭐5)](https://github.com/Josh-Archer/terraform-provider-seerr) - Terraform provider for Seerr (Overseerr/Jellyseerr).
*   [terraform-provider-paddle (⭐1)](https://github.com/vivantel/terraform-provider-paddle) - Terraform provider for Paddle Billing catalog resources, lifecycle actions, and lookup data sources.

### Tools / CI

*   [opentofu-updater-action (⭐1)](https://github.com/drumandbytes/opentofu-updater-action) - GitHub Action that keeps OpenTofu/Terraform providers, modules, Helm charts and container images up to date by opening pull requests.

## [Aug 25, 2026](/content/2026/08/25/README.md)

### Providers / Community providers

*   [terraform-provider-appstore (⭐2)](https://github.com/elevenode/terraform-provider-appstore) - Terraform provider for Apple App Store Connect.
*   [terraform-provider-expo (⭐1)](https://github.com/elevenode/terraform-provider-expo) - Terraform provider for Expo Application Services (EAS).

### Tools / Community providers

*   [AzureNamer](https://azurenamingconventions.com/) - Generates CAF compliant names for 200+ Azure resource types and exports them as Terraform locals, with live length and character validation.
*   [bare-devcontainer/templates (⭐3)](https://github.com/bare-devcontainer/templates/tree/main/src/terraform) - Security-focused Terraform dev container with terraform-ls and rebuild-friendly caching. The base image is available at [bare-devcontainer/images (⭐3)](https://github.com/bare-devcontainer/images/tree/main/src/terraform).
*   [demonolith (⭐21)](https://github.com/schrieksoft/demonolith) - Splits up monolithic Terraform projects with `demonolith refactor` (to move the code) and `demonolith migrate` (to migrate into smaller .tfstate files).
*   [tfvault (⭐16)](https://github.com/tedilabs/tfvault) - Universal Terraform credentials helper with pluggable secret backends (OS keyring, pass/gopass, environment variables) and per-profile account isolation.

### Self-hosted Terraform Platforms / VS Code Extensions

*   [Snap CD (⭐196)](https://github.com/schrieksoft/snapcd) - Fully-featured continuous deployment platform that facilitates modular deployments with isolated runners, dependency-aware automation, and fine-grained access control.

## [Jul 14, 2026](/content/2026/07/14/README.md)

### Community

*   [The Ultimate Terraform Cheatsheet for DevOps Engineers](https://atulcodes.hashnode.dev/ultimate-terraform-cheatsheet-devops)

### Self-Hosted Registries / Miscellaneous

*   [terramantle.dev](https://terramantle.dev) - A registry that focuses on module & state insights, tackling dependency management

### Managed Registries / Miscellaneous

*   [Terramantle](https://terramantle.dev) - A private Terraform/OpenTofu registry with deep module insights, dependency mapping, and state visibility.

### Tools / Community providers

*   [Shieldly (⭐1)](https://github.com/shieldly-io/cli) - AI-powered security analysis for Terraform-generated IAM policies and CloudFormation, explaining why a permission is risky and how to fix it. Free tier, CLI and GitHub Action.

## [Jun 26, 2026](/content/2026/06/26/README.md)

### Providers / Community providers

*   [terraform-provider-coolify (⭐41)](https://github.com/coolify-terraform/terraform-provider-coolify) - Terraform provider for Coolify.

## [Jun 20, 2026](/content/2026/06/20/README.md)

### Tools / Community providers

*   [Kapitan (⭐1.9k)](https://github.com/kapicorp/kapitan) - Generates Terraform/OpenTofu JSON and other infrastructure configuration from inventory-driven templates.

## [Jun 14, 2026](/content/2026/06/14/README.md)

### Providers / Community providers

*   [terraform-provider-openrouter (⭐7)](https://github.com/cloudopsworks/terraform-provider-openrouter) - Manage OpenRouter as code: workspaces, guardrails, spend-limited API keys, and org members. Terraform + OpenTofu.

### Tools / Community providers

*   [platform-skills (⭐78)](https://github.com/nitinjain999/platform-skills) - AI-assisted field handbook for Terraform: IAM least privilege review, blast radius analysis, state impact, provider constraints, and rollback planning. Works as a Claude, Codex, Cursor, and Copilot plugin.

### Tools / VS Code Extensions

*   [HashiCorp Terraform](https://marketplace.visualstudio.com/items?itemName=hashicorp.terraform)

## [May 25, 2026](/content/2026/05/25/README.md)

### Tutorials and Blog Posts / Google Cloud

*   [Self-host n8n on Google Cloud Run (⭐621)](https://github.com/datawranglerai/self-host-n8n-on-gcr) - Terraform configuration and guide for deploying n8n workflow automation on Cloud Run with Cloud SQL, Secret Manager, and optional Queue Mode via Redis.

## [May 13, 2026](/content/2026/05/13/README.md)

### Managed Registries / Miscellaneous

*   [Azure Verified Modules](https://azure.github.io/Azure-Verified-Modules/) - Official Microsoft initiative providing verified, standards-compliant Terraform (and Bicep) modules for Azure resources and architectural patterns, aligned with the Well-Architected Framework.

### Providers / Vendor supported providers

*   [terraform-provider-devhelm (⭐0)](https://github.com/devhelmhq/terraform-provider-devhelm) - Provider for [DevHelm](https://devhelm.io) uptime monitoring — manage monitors, alert channels, and status pages as code.

### Tools / Community providers

*   [tfimport (⭐50)](https://github.com/coolapso/tfimport) - CLI tool to automate importing existing infrastructure innto tfstate.

## [May 12, 2026](/content/2026/05/12/README.md)

### Books

*   [Infrastructure as Code](https://www.oreilly.com/library/view/infrastructure-as-code/9781491924334/)

### Learning and Studying

*   [Terraform Academy](https://www.terraformacademy.app) - Interactive Terraform / IaC learning platform with hands-on labs, certification prep (HashiCorp, AWS, GCP, Azure, Docker, Kubernetes, GitOps), AI coaching, and progress tracking. See also the [SRE Pro Tips blog](https://www.terraformacademy.app/protips/?cat=sre-pro-tips) and the mobile apps below. It also installs as a web app that works offline.

### Apps

*   [Terraform Academy — iOS](https://apps.apple.com/us/app/terraform-academy/id6745738634) - Native iOS app for the Terraform Academy interactive learning platform. Hands-on labs, certification prep (HashiCorp, AWS, GCP, Azure, Docker, Kubernetes, GitOps), AI coaching, and progress sync across devices.
*   [Terraform Academy — Android](https://play.google.com/store/apps/details?id=com.terraformacade1.app) - Native Android app for the Terraform Academy learning platform with the same labs, cert prep, and AI coaching as the iOS and web versions.

### Tutorials and Blog Posts / Beginner Guides

*   [A Comprehensive Guide to Terraform](https://www.gruntwork.io/blog/a-comprehensive-guide-to-terraform) - Series of blog posts from the author of "Terraform: Up & Running" that guide the reader from beginning with Terraform to using it in the real world.
*   [Building a SaaS API? Don't Forget Your Terraform Provider](https://www.speakeasy.com/blog/build-terraform-providers) - Why you should write a terraform provider

### Tutorials and Blog Posts / Writing Custom Providers

*   [Terraform Provider Code generation](https://www.speakeasy.com/docs/terraform/create-terraform) - Guide to generating a terraform provider from an OpenAPI specification (Vendor Supported)

### Tutorials and Blog Posts / How-To

*   [How To Write OPA for Terraform](https://scalr.com/learning-center/opa-series-part-1-open-policy-agent-and-terraform) - How to use Open Policy Agent to evaluate and enforce policy on your Terraform plans
*   [Terraforming 1Password](https://1password.com/blog/terraforming-1password) - How 1Password migrated from CloudFormation to Terraform.
*   [How To Wrap Your Terraform Provider for Pulumi](https://www.speakeasy.com/blog/pulumi-terraform-provider) - Making your terraform provider pulumi-ready

### Tutorials and Blog Posts / Google Cloud

*   [Managing infrastructure as code with Terraform, Cloud Build, and GitOps](https://docs.cloud.google.com/docs/terraform/resource-management/managing-infrastructure-as-code) - Setup and manage infrastructure as code with Terraform, Cloud Build, and GitOps.
*   [Getting started with Terraform on Google Cloud](https://docs.cloud.google.com/docs/terraform/create-vm-instance) - Using Terraform to create a VM in Google Cloud and Starting a basic Python Flask server.
*   [Managing Cloud Infrastructure with Terraform](https://www.skills.google/course_templates/746) - Deploy Kubernetes Load Balancer Service with Terraform, HTTPS Content-Based Load Balancer with Terraform, Modular Load Balancing with Terraform - Regional Load Balancer, Custom Providers with Terraform, Cloud SQL with Terraform, Building a VPN Between Google Cloud and AWS with Terraform.

### Community Modules / Miscellaneous

*   [terraform-gce-atlantis (⭐38)](https://github.com/runatlantis/terraform-gce-atlantis) - Creates Terraform configurations for running [Atlantis](https://runatlantis.io) on Google Compute Engine.
*   [terraform-static-website-s3-cloudfront (⭐40)](https://github.com/sergej-brazdeikis/terraform-static-website-s3-cloudfront) - Creates static websites on AWS S3 & Cloudfront based on variables.

### Managed Registries / Miscellaneous

*   [cloudsmith](https://docs.cloudsmith.com/formats/terraform-modules-repository) - Managed package hoster for internal and external clients. :heavy\_dollar\_sign:

### Providers / Hashicorp supported providers

*   [terraform-provider-vsphere (⭐677)](https://github.com/vmware/terraform-provider-vsphere) - Provider for VMware vSphere.

### Providers / Vendor supported providers

*   [terraform-provider-keycloak (⭐967)](https://github.com/keycloak/terraform-provider-keycloak) - Provider to manage the settings of your [Keycloak](https://www.keycloak.org/) identity provider server.
*   [terraform-provider-snowflake (⭐704)](https://github.com/snowflakedb/terraform-provider-snowflake) - Provider for Snowflake data warehouse.

### Tools / Community providers

*   [drifthound (⭐85)](https://github.com/drifthoundhq/drifthound) - Continuous infrastructure drift detection with historical tracking and notifications.
*   [hcledit (mercari) (⭐62)](https://github.com/mercari/hcledit) - Go package to edit HCL configuration
*   [hcledit (minamijoyo) (⭐562)](https://github.com/minamijoyo/hcledit) - A command line editor for HCL.
*   [Speakeasy](https://www.speakeasy.com/) - Generate a terraform provider from an OpenAPI specification.
*   [tfgen (⭐89)](https://github.com/0xDones/tfgen) - Terraform code generator for consistent codebase and DRY.

### Libraries / VS Code Extensions

*   [hcl4j (⭐75)](https://github.com/wondrify/hcl4j) - HCL parser in Java

### Terraform Enterprise Tooling / VS Code Extensions

*   [terraform-enterprise-migrator (⭐12)](https://github.com/sil-org/tfc-ops) - Script for migrating Terraform Enterprise environments from Legacy to new version of Terraform Enterprise.

### Videos / VS Code Extensions

*   [Your Weekly Dose of Terraform](https://www.youtube.com/channel/UCGH0yYPvlCN1VjSFMGVmFgQ) - YouTube channel with weekly live streams covering Terraform news, reviews, interviews, Q\&A, live coding, and some hacking with Terraform.

## [May 05, 2026](/content/2026/05/05/README.md)

### Boilerplates / VS Code Extensions

*   [Solo-Engineer Stack (⭐1)](https://github.com/sarmakska/terraform-stack) - Single Terraform repo wiring up Vercel + Supabase + Cloudflare + DigitalOcean as the indie-SaaS platform. One `terraform apply` provisions a Next.js project, a Supabase project with env vars piped to Vercel, a Cloudflare zone with R2 and Workers KV, and a DigitalOcean droplet with monitoring.

## [May 04, 2026](/content/2026/05/04/README.md)

### Community

*   [Terraform Cheatsheet](https://vivid-badger-c30.notion.site/Terraform-Cheatsheet-352d7b505fb980618d5de73aa086d1d4)

### Tutorials and Blog Posts / How-To

*   [How to Build an AWS Account Vending Machine](https://medium.com/@StackGuardian/how-to-build-an-aws-account-vending-machine-by-stackguardian-f2895e35a27b) - Automated, self-service AWS account lifecycle management using Terraform stacks orchestrated by StackGuardian, with SSM-based allocation, EventBridge cleanup triggers, and Tirith policy enforcement.

### Tools / Community providers

*   [tf-why (⭐32)](https://github.com/Raj-glitch-max/tf.why) - CLI tool that attributes Terraform drift to the AWS actor who caused it, via CloudTrail lookup.

### Tools / CI

*   [terraform-risk-assessor (⭐6)](https://github.com/Liam-Johnston/terraform-risk-assessor) - GitHub Action that analyses Terraform plan changes with AI and comments a risk assessment on pull requests.

## [Apr 28, 2026](/content/2026/04/28/README.md)

### Tools / Community providers

*   [terraformer (⭐8)](https://github.com/chenrui333/terraformer) - CLI tool to generate terraform files from existing infrastructure. Infrastructure to Code. Supported many providers.

## [Apr 27, 2026](/content/2026/04/27/README.md)

### Managed Terraform Platforms :heavy_dollar_sign: / VS Code Extensions

*   [StackGuardian](https://stackguardian.io/) - Infrastructure codification and orchestration platform that converts existing cloud resources into IaC, featuring policy-driven workflows with Tirith, OPA, and Checkov, with support for private runtimes and no-code templates. :heavy\_dollar\_sign:

## [Apr 20, 2026](/content/2026/04/20/README.md)

### Providers / Vendor supported providers

*   [terraform-provider-qovery (⭐18)](https://github.com/Qovery/terraform-provider-qovery) - Provider for [Qovery](https://www.qovery.com/): manage Kubernetes clusters, environments, applications, databases, Helm charts and Terraform services on AWS, GCP, Azure and Scaleway. Also published in the [OpenTofu registry](https://search.opentofu.org/provider/qovery/qovery).

### Tools / Community providers

*   [InfraSketch](https://infrasketch.cloud) - Free browser-based tool to visualize Terraform HCL and Docker Compose as architecture diagrams. Supports AWS & Azure. No signup, no credentials needed.

## [Apr 15, 2026](/content/2026/04/15/README.md)

### Providers / Vendor supported providers

*   [terraform-provider-planetscale (⭐34)](https://github.com/planetscale/terraform-provider-planetscale) -  Terraform provider for [PlanetScale](https://planetscale.com) (Vitess & Postgres).

## [Apr 14, 2026](/content/2026/04/14/README.md)

### Tools / Community providers

*   [Riftmap](https://riftmap.dev) - Cross-repo dependency and change impact engine that scans multi-repo infrastructure across Terraform, Docker, Helm, and more to visualize what depends on what and what breaks when something changes.

## [Apr 13, 2026](/content/2026/04/13/README.md)

### Community

*   [awesome-terraform-compliance (⭐150)](https://github.com/antonbabenko/awesome-terraform-compliance) - Curated list of tools, frameworks, and resources for Terraform compliance and security.

### Learning and Studying

*   [compliance.tf docs](https://compliance.tf/docs/) - Free reference that maps SOC 2, PCI DSS, HIPAA, NIST 800-53, CIS AWS and other framework controls to Terraform resource settings. Includes a [cookbook](https://compliance.tf/docs/cookbook/) of recipes for terraform-aws-modules users.

### Managed Terraform Platforms :heavy_dollar_sign: / VS Code Extensions

*   [compliance.tf](https://compliance.tf) - Terraform module registry that serves terraform-aws-modules with framework controls built in (SOC 2, PCI DSS, HIPAA, NIST 800-53, CIS AWS and more). Non-compliant configurations fail at `terraform plan`. CIS AWS is free. :heavy\_dollar\_sign:

## [Mar 30, 2026](/content/2026/03/30/README.md)

### Tools / Community providers

*   [terravision (⭐1.7k)](https://github.com/patrickchugh/terravision) - Generates professional cloud architecture diagrams from Terraform code using official AWS/Azure/GCP icons and design standards. Runs 100% client-side with CI/CD integration.

## [Mar 18, 2026](/content/2026/03/18/README.md)

### Tools / Community providers

*   [redc (⭐206)](https://github.com/wgpsec/redc) - Next-generation red team infrastructure automation tool built on Terraform, supporting multi-cloud deployment (Alibaba Cloud, Tencent Cloud, AWS, etc.) with one-command deployment for creating, configuring, and destroying red team environments.

## [Mar 08, 2026](/content/2026/03/08/README.md)

### Tools / Community providers

*   [cloud-audit (⭐74)](https://github.com/gebalamariusz/cloud-audit) - AWS security auditing CLI with remediation engine that generates Terraform code for fixing misconfigurations.

## [Mar 03, 2026](/content/2026/03/03/README.md)

### Tools / Community providers

*   [terraform-ai-skills (⭐3)](https://github.com/anmolnagpal/terraform-ai-skills) - AI-powered skill for GitHub Copilot, Claude, and ChatGPT that automates bulk Terraform module management — provider upgrades, workflow standardization, and releases across 10–200+ repositories on AWS, GCP, Azure, and DigitalOcean.

## [Feb 27, 2026](/content/2026/02/27/README.md)

### Providers / Vendor supported providers

*   [terraform-provider-phare (⭐4)](https://github.com/phare/terraform-provider-phare) -  Terraform provider for [Phare](https://phare.io).

### Tools / Community providers

*   [terradozer (⭐2)](https://github.com/chenrui333/terradozer) - Terraform destroy without configuration files.

## [Feb 20, 2026](/content/2026/02/20/README.md)

### Tools / Community providers

*   [InfraScan](https://infrascan.soldevelo.com) - Advanced Infrastructure Auditor for cost and security analysis of Terraform, AWS, and Kubernetes.

## [Feb 07, 2026](/content/2026/02/07/README.md)

### Tools / Community providers

*   [trupositive (⭐29)](https://github.com/trupositive-ai/trupositive) - Zero-config wrapper that automatically injects Git metadata (commit SHA, branch, repo) into all Terraform-managed resources.

## [Feb 05, 2026](/content/2026/02/05/README.md)

### Tutorials and Blog Posts / How-To

*   [Infracost + Terraform + GitHub Actions = Automate Cloud Cost Management](https://medium.com/better-programming/infracost-terraform-github-actions-automate-cloud-cost-management-a62b329f2834) - How to use Infracost as the guardrail to manage cloud cost during Terraform development.

## [Jan 25, 2026](/content/2026/01/25/README.md)

### Providers / Community providers

*   [terraform-provider-plancost (⭐5)](https://github.com/plancost/terraform-provider-plancost) - Terraform provider for Azure cost estimation and cost guardrails.

## [Jan 07, 2026](/content/2026/01/07/README.md)

### Community Modules / Miscellaneous

*   [nis2shield/infrastructure (⭐2)](https://github.com/nis2shield/infrastructure) - Terraform modules for automated NIS2 compliance and secure infrastructure deployment.

### Providers / Community providers

*   [terraform-provider-multipass (⭐11)](https://github.com/todoroff/terraform-provider-multipass) - Terraform provider for Multipass.

## [Dec 22, 2025](/content/2025/12/22/README.md)

### Official Resources

*   [Introduction to Terraform](https://developer.hashicorp.com/terraform/intro)
*   [Terraform Documentation](https://developer.hashicorp.com/terraform/docs)

### Tutorials and Blog Posts / Google Cloud

*   [IAC - Terraform and Terragrunt on Google Cloud](https://www.academeez.com/courses/terraform) - Open source MIT Licensed course about creating infrastructure on Google Cloud using Terraform/OpenTofu and Terragrunt

### Providers / Vendor supported providers

*   [terraform-provider-scp (⭐24)](https://github.com/splunk/terraform-provider-scp) - Provider for Splunk Cloud Platform.

## [Nov 03, 2025](/content/2025/11/03/README.md)

### Official Resources

*   [Hashicorp Terraform Blog](https://www.hashicorp.com/en/blog/products/terraform)

### Tutorials and Blog Posts / How-To

*   [Deploying Discourse with Terraform](https://www.hashicorp.com/en/blog/deploying-discourse-with-terraform) - Shows how Terraform can create a running instance of Discourse on DigitalOcean in one command.
*   [Zero Downtime Updates with HashiCorp Terraform](https://www.hashicorp.com/en/blog/zero-downtime-updates-with-terraform) - Ensuring zero downtime of your infrastructure.

## [Oct 28, 2025](/content/2025/10/28/README.md)

### Tutorials and Blog Posts / How-To

*   [Easily Deploy A Seneca Microservice to ECS with Wercker and Terraform: Part I](https://chiefy.github.io/easily-deploy-a-seneca-microservice-to-ecs-with-wercker-and-terraform-part-i/), [II](https://chiefy.github.io/easily-deploy-a-seneca-microservice-to-ecs-with-wercker-and-terraform-part-ii/) & [III](https://chiefy.github.io/easily-deploy-a-seneca-microservice-to-ecs-with-wercker-and-terraform-part-iii/) - Illustrates how Terraform can be incorporated into a microservice deployment pipeline.

## [Oct 15, 2025](/content/2025/10/15/README.md)

### Tools / Community providers

*   [zephy (⭐4)](https://github.com/henrybravo/zephy) - Compare Azure resources deployed in a subscription against resources managed by Terraform Enterprise (HCP & Selfhosted) workspaces *when your cloud's resource tagging strategy is insufficient*.

### Tools / VS Code Extensions

*   [tf-nav](https://marketplace.visualstudio.com/items?itemName=owenrumney.tf-nav) - Terraform Navigation Extension to created an index of resources by type of file with an easy to navigate treeview.

## [Aug 25, 2025](/content/2025/08/25/README.md)

### Tutorials and Blog Posts / Miscellaneous

*   [The Segment AWS Stack](https://web.archive.org/web/20250322120753/https://segment.com/blog/the-segment-aws-stack/) - Shows the behind the scenes of the infrastructure powered by Terraform that solved [The Million Dollar Engineering Problem](https://web.archive.org/web/20221207170844/https://segment.com/blog/the-million-dollar-eng-problem/) at [Segment](https://segment.com/).

## [Mar 11, 2025](/content/2025/03/11/README.md)

### Tools / Community providers

*   [tfmcp (⭐372)](https://github.com/nwiizo/tfmcp) - A CLI tool that helps you interact with Terraform via the Model Context Protocol (MCP), allowing AI assistants like Claude to manage and operate Terraform environments.

## [Feb 10, 2025](/content/2025/02/10/README.md)

### Providers / Community providers

*   [terraform-provider-minio (⭐346)](https://github.com/aminueza/terraform-provider-minio) - Terraform provider for managing MinIO S3 buckets and IAM Users.

### Tools / Community providers

*   [hcl2json (⭐480)](https://github.com/tmccombs/hcl2json) - Convert hcl2 to json.
*   [hq (⭐9)](https://github.com/miller-time/hq) - command-line HCL processor
*   [pipeform (⭐357)](https://github.com/magodo/pipeform) - Terraform runtime TUI
*   [tfk8s (⭐1.1k)](https://github.com/jrhouston/tfk8s) - A tool for converting Kubernetes YAML manifests to Terraform HCL
*   [threatcl (⭐470)](https://github.com/threatcl/threatcl) - Documenting your Threat Models with HCL
*   [yj (⭐1.1k)](https://github.com/sclevine/yj) - CLI - Convert between YAML, TOML, JSON, and HCL. Preserves map order.

### Libraries / VS Code Extensions

*   [hcl-rs (⭐191)](https://github.com/martinohmann/hcl-rs) - HCL parsing and encoding libraries for rust with serde support
*   [tree-sitter-hcl (⭐147)](https://github.com/tree-sitter-grammars/tree-sitter-hcl) - HCL grammar for tree-sitter

### Editor Plugins / VS Code Extensions

*   [vim-hcl (⭐144)](https://github.com/jvirtanen/vim-hcl) - Syntax highlighting for HCL

## [Jan 08, 2025](/content/2025/01/08/README.md)

### Books

*   [Bootstrapping Microservices with Docker, Kubernetes, and Terraform, Second Edition](https://www.manning.com/books/bootstrapping-microservices-second-edition)

## [Dec 31, 2024](/content/2024/12/31/README.md)

### Tools / Community providers

*   [tfmv (⭐162)](https://github.com/suzuki-shunsuke/tfmv) - Rename Terraform resources and generate moved blocks

## [Nov 27, 2024](/content/2024/11/27/README.md)

### Tools / Community providers

*   [tfocus (⭐68)](https://github.com/nwiizo/tfocus) - tfocus is a super interactive tool for selecting and executing Terraform plan/apply on specific resources. Think of it as an "emergency tool" - not for everyday use.

## [Nov 06, 2024](/content/2024/11/06/README.md)

### Self-hosted Terraform Platforms / VS Code Extensions

*   [Burrito (⭐777)](https://github.com/padok-team/burrito) - TACoS Kubernetes Operator - "ArgoCD for Terraform"

## [Sep 19, 2024](/content/2024/09/19/README.md)

### Managed Terraform Platforms :heavy_dollar_sign: / VS Code Extensions

*   [ControlMonkey](https://www.controlmonkey.io/) - Alternative to Terraform Cloud with Terraform/OpenTofu code generation, cloud inventory and IaC coverage. Includes out-of-the-box policies, drift remediation, and a ClickOps activity scanner. :heavy\_dollar\_sign:

## [Aug 31, 2024](/content/2024/08/31/README.md)

### Tools / Community providers

*   [tfreveal (⭐47)](https://github.com/breml/tfreveal) - A Terraform utility to show Terraform plans with all the secret (sensitive) values revealed.

## [Aug 28, 2024](/content/2024/08/28/README.md)

### Providers / Community providers

*   [terraform-provider-proxmox (⭐3k)](https://github.com/Telmate/terraform-provider-proxmox) - Terraform Proxmox provider.

## [Aug 23, 2024](/content/2024/08/23/README.md)

### Tools / Community providers

*   [prettyplan for TF 0.12+ (⭐32)](https://github.com/cloudandthings/terraform-pretty-plan) - Prettyplan for TF 0.12+ ([available online here](https://cloudandthings.github.io/terraform-pretty-plan/)) is a small tool to help you view large Terraform plans with ease.

## [Jul 17, 2024](/content/2024/07/17/README.md)

### Tools / Community providers

*   [pug (⭐705)](https://github.com/leg100/pug) - The terminal user interface for terraform power users.

## [Jul 09, 2024](/content/2024/07/09/README.md)

### Community

*   [Terraform Roadmap](https://roadmap.sh/terraform)

## [May 15, 2024](/content/2024/05/15/README.md)

### Providers / Community providers

*   [terraform-provider-uname (⭐11)](https://github.com/julienlevasseur/terraform-provider-uname) - Uname Provider for Terraform.

### Tools / Community providers

*   [library.tf](https://library.tf) - Library.tf is built and designed to not just provide you with all of the registry information for Terraform and OpenTofu but to provide all of the insights you need to make decisions. Quickly find modules or providers that are supported and maintained and not full of bugs.

## [May 13, 2024](/content/2024/05/13/README.md)

### Self-Hosted Registries / Miscellaneous

*   [terralist (⭐528)](https://github.com/terralist/terralist) - Terraform Private Registry for modules and providers manageable from a REST API.

## [May 09, 2024](/content/2024/05/09/README.md)

### Managed Terraform Platforms :heavy_dollar_sign: / VS Code Extensions

*   [Firefly](https://www.firefly.ai/) - Alternative to Terraform Cloud by leveraging your CI tool. Firefly platform also scans your cloud to asses the IaC coverage & drift detection. :heavy\_dollar\_sign:

## [Apr 03, 2024](/content/2024/04/03/README.md)

### Self-hosted Terraform Platforms / VS Code Extensions

*   [Lynx (⭐368)](https://github.com/clivern/lynx) - Fast, Secure and Reliable Terraform Backend. It has a user-friendly dashboard, project and environment management, state versioning, locking and snapshots support.

## [Apr 01, 2024](/content/2024/04/01/README.md)

### Tools / Community providers

*   [tenv (⭐1.5k)](https://github.com/tofuutils/tenv) - OpenTofu/Terraform/Terragrunt version manager.

## [Mar 26, 2024](/content/2024/03/26/README.md)

### Tools / Community providers

*   [cf-terraforming (⭐1.4k)](https://github.com/cloudflare/cf-terraforming) - A command line utility to facilitate terraforming your existing Cloudflare resources.

## [Mar 20, 2024](/content/2024/03/20/README.md)

### Providers / Vendor supported providers

*   [terraform-provider-coder (⭐64)](https://github.com/coder/terraform-provider-coder) - Provider for [Coder](https://coder.com)

## [Mar 19, 2024](/content/2024/03/19/README.md)

### Tools / Community providers

*   [asdf (⭐266)](https://github.com/asdf-community/asdf-hashicorp) - HashiCorp plugin for the [asdf (⭐26k)](https://github.com/asdf-vm/asdf) version manager

## [Mar 05, 2024](/content/2024/03/05/README.md)

### Books

*   [IaC starting with Terraform (Korean)](https://product.kyobobook.co.kr/detail/S000202478097)

### Tutorials and Blog Posts / Miscellaneous

*   [Sharing data between Terraform configurations](https://web.archive.org/web/20230927082422/https://jamesmckay.net/2016/09/sharing-data-between-terraform-configurations/) - Illustrates how to use remote state to share data between Terraform configurations.

## [Feb 02, 2024](/content/2024/02/02/README.md)

### Books

*   [Terraform in Depth](https://www.manning.com/books/terraform-in-depth)

## [Jan 12, 2024](/content/2024/01/12/README.md)

### Official Resources

*   [Terraform learn](https://developer.hashicorp.com/terraform/tutorials)

### Community

*   [weekly.tf - Terraform Weekly Newsletter](https://www.weekly.tf/) - Weekly newsletter covering Terraform news, open-source projects, announcements, and discussions.

### Books

*   [Patterns and Practices for Infrastructure as Code: With examples in Python and Terraform](https://www.manning.com/books/infrastructure-as-code-patterns-and-practices)

### Tutorials and Blog Posts / Writing Custom Providers

*   [Creating custom terraform providers](https://blog.pelo.tech/creating-custom-terraform-providers-341311823fa2) - Guide for creating custom providers.
*   [Writing Custom Providers](https://developer.hashicorp.com/terraform/plugin/sdkv2) - Official documentation for creating custom providers.

### Tutorials and Blog Posts / Google Cloud

*   [Hashicorp Terraform Tutorials for Google Cloud](https://developer.hashicorp.com/terraform/tutorials/gcp-get-started) - Get started with Terraform on Google Cloud.

### Community Modules / Miscellaneous

*   [terraform-aws-appconfig (⭐29)](https://github.com/terraform-aws-modules/terraform-aws-appconfig) - Creates AWS AppConfig resources on AWS.
*   [terraform-aws-datadog-forwarders (⭐67)](https://github.com/terraform-aws-modules/terraform-aws-datadog-forwarders) - Creates resources on AWS to forward logs/metrics to Datadog.
*   [terraform-aws-dms (⭐74)](https://github.com/terraform-aws-modules/terraform-aws-dms) - Creates AWS DMS (Database Migration Service) resources on AWS.
*   [terraform-aws-jenkins (⭐252)](https://github.com/cloudposse-archives/terraform-aws-jenkins) - Build a Docker image with Jenkins, saves it to an ECR repo, and deploys it to Elastic Beanstalk running a Docker stack. :skull:
*   [terraform-aws-managed-service-prometheus (⭐35)](https://github.com/terraform-aws-modules/terraform-aws-managed-service-prometheus) - Creates AWS Managed Service for Prometheus (AMP) resources on AWS.
*   [terraform-aws-msk-kafka-cluster (⭐61)](https://github.com/terraform-aws-modules/terraform-aws-msk-kafka-cluster) - Creates AWS MSK (Managed Streaming for Kafka) resources on AWS.
*   [terraform-aws-rds-proxy (⭐59)](https://github.com/terraform-aws-modules/terraform-aws-rds-proxy) - Creates AWS RDS Proxy resources on AWS.
*   [terraform-digitalocean-droplet](https://registry.terraform.io/modules/terraform-digitalocean-modules/droplet/digitalocean/latest) - Terraform module for managing DigitalOcean Droplets and related resources.
*   [terraform-linode-k8s](https://registry.terraform.io/modules/linode/k8s/linode/latest) - Installs Kubernetes on Linode Instances.

### Self-Hosted Registries / Miscellaneous

*   [boring-registry (⭐305)](https://github.com/boring-registry/boring-registry) - Private Terraform Module/Provider Registry with API key authentication and blob storage support

### Providers / Vendor supported providers

*   [terraform-provider-dominos (⭐1.2k)](https://github.com/nat-henderson/terraform-provider-dominos) - Provider for Dominos Pizza.

### Tools / Community providers

*   [layerform (⭐1.2k)](https://github.com/briefercloud/layerform) - Layerform helps engineers create reusable environment stacks using plain .tf files. Ideal for multiple "staging" environments. :skull:
*   [terraform-bundle (⭐50k)](https://github.com/hashicorp/terraform/tree/main/tools/terraform-bundle) - Easily builds bundles containing a Terraform binary as well as provider binaries. Useful for CI and air-gapped Terraform Enterprise. :skull:
*   [terraform-operator (⭐378)](https://github.com/GalleyBytes/terraform-operator) - A Kubernetes CRD to handle Terraform operations.
*   [terraform.py (⭐451)](https://github.com/mantl/terraform.py) - Ansible dynamic inventory script for parsing Terraform state files. :skull:
*   [terrahub (⭐225)](https://github.com/tfxor/terrahub) - TerraHub is terraform automation and orchestration tool. Seamlessly integrated into console.terrahub.io, enterprise friendly GUI to show realtime terraform executions, as well as auditing and reporting capabilities for historical terraform runs. :heavy\_dollar\_sign:
*   [terramate (⭐3.7k)](https://github.com/terramate-io/terramate) - Tool for managing multiple Terraform stacks that comes with support for change detection and code generation
*   [terrascan (⭐5.2k)](https://github.com/tenable/terrascan) - Collection of security and best practice test for static code analysis of terraform templates :skull:
*   [tfautomv (⭐898)](https://github.com/busser/tfautomv) - Generate Terraform `moved` blocks automatically for painless refactoring
*   [tfmask (⭐202)](https://github.com/cloudposse-archives/tfmask) - Terraform utility to mask select output from `terraform plan` and `terraform apply` :skull:
*   [tgf (⭐107)](https://github.com/coveooss/tgf) - Terragrunt frontend for executing Terragrunt/Terraform through Docker. :skull:

### Managed Terraform Platforms :heavy_dollar_sign: / VS Code Extensions

*   [env0](https://www.env0.com/) - Alternative to Terraform Cloud/Enterprise with OPA integration, custom flows and Terragrunt support :heavy\_dollar\_sign:

### Videos / VS Code Extensions

*   [Orchestrating Containers with Terraform and Consul](https://www.infoq.com/presentations/terraform-consul/) - Mitchell Hashimoto shows how Terraform can be used to deploy and scale containerized workloads.

### Editor Plugins / VS Code Extensions

*   [Emacs terraform-mode (⭐245)](https://github.com/hcl-emacs/terraform-mode)
*   [Intellij](https://plugins.jetbrains.com/plugin/7808-terraform-and-hcl)

## [Jan 11, 2024](/content/2024/01/11/README.md)

### Community Modules / Miscellaneous

*   [terraform-aws-account-lookup (⭐4)](https://github.com/be-bold/terraform-aws-account-lookup) - This Terraform module allows querying AWS accounts and outputs the accounts in various mappings or as a complete list, with the ability to apply a search filter to the account list and group the accounts by existing tags using a submodule.

## [Jan 05, 2024](/content/2024/01/05/README.md)

### Tools / Community providers

*   [tofuenv (⭐239)](https://github.com/tofuutils/tofuenv) - OpenTofu version manager inspired by tfenv

## [Jan 01, 2024](/content/2024/01/01/README.md)

### Books

*   [Terraform for Ops e-book](https://www.terraformforops.com)

## [Dec 07, 2023](/content/2023/12/07/README.md)

### Providers / Vendor supported providers

*   [terraform-provider-elasticstack (⭐210)](https://github.com/elastic/terraform-provider-elasticstack) - Provider for Elasticsearch and Kibana.

## [Nov 06, 2023](/content/2023/11/06/README.md)

### Tools / Community providers

*   [tfprovidercheck (⭐90)](https://github.com/suzuki-shunsuke/tfprovidercheck) - CLI to prevent malicious Terraform Providers from being executed

## [Aug 31, 2023](/content/2023/08/31/README.md)

### Self-Hosted Registries / Miscellaneous

*   [nrkno/terraform-registry (⭐120)](https://github.com/nrkno/terraform-registry) - A private Terraform registry with modular store backends.
*   [petra (⭐44)](https://github.com/devoteamgcloud/petra) - Private Terraform Registry Manager
*   [philips-labs/terraform-registry (⭐106)](https://github.com/philips-labs/terraform-registry) - Terraform registry to serve arbitrary Terraform provider releases hosted on Github

### Providers / Community providers

*   [terraform-provider-docker (⭐833)](https://github.com/kreuzwerker/terraform-provider-docker) - Terraform Docker provider.
*   [terraform-provider-value (⭐16)](https://github.com/pseudo-dynamic/terraform-provider-value) - Value Provider for Terraform.

### Tools / Community providers

*   [cfnctl (⭐135)](https://github.com/rogerwelin/cfnctl) - Cfnctl brings the Terraform cli experience to AWS Cloudformation.
*   [coretech/terrafile (⭐137)](https://github.com/coretech/terrafile) - Systematically manage external modules from Github for use in Terraform (written in Go). :skull:
*   [dxw/terrafile (⭐2)](https://github.com/dxw/terrafile) - Systematically manage external modules from Github for use in Terraform (written in Ruby).
*   [pytest-terraform (⭐58)](https://github.com/cloud-custodian/pytest-terraform) - pytest terraform plugin with fixtures and offline replay support.
*   [renovate-config (⭐55)](https://github.com/SpotOnInc/renovate-config) - Sharable Config Presets for Renovatebot, especially useful for DevOps folks.
*   [stacks (⭐191)](https://github.com/cisco-open/stacks) - Stacks, the Terraform code pre-processor
*   [terracove](https://elementtech.github.io/terracove/) - Recursively test a directory tree for Terraform diffs and coverage.
*   [terraeasy (⭐33)](https://github.com/jaceq/terraeasy) - Easy Terraform wrapper
*   [terraform-cleaner (⭐179)](https://github.com/sylwit/terraform-cleaner) - Tiny utility which detects unused variables in your terraform modules.
*   [terramagic (⭐48)](https://github.com/miltlima/terramagic) - Wizard tool for create folders and terraform files automated, written in Python !
*   [terrap-cli (⭐65)](https://github.com/sirrend/terrap-cli) - Terrap - a powerful CLI tool that scans your infrastructure and identifies any required changes.
*   [terrars (⭐114)](https://github.com/andrewbaxter/terrars) - Terrars is a tool for building Terraform stacks in Rust. This is an alternative to the CDK.
*   [terrascope (⭐25)](https://github.com/spilliams/terrascope) - Build orchestrator for terraform monorepos.
*   [terrashine](https://isawan.github.io/terrashine/) - Terrashine is a terraform provider mirror1 implementation that works by automatically caching dependencies as providers are requested.
*   [tfrepl (⭐30)](https://github.com/ysoftwareab/tfrepl) - A Terraform REPL, giving you a full shell experience. Readline based. No dependencies. Save config changes. History.
*   [tfsort (⭐240)](https://github.com/AlexNabokikh/tfsort) - CLI utility to sort Terraform variables and outputs.
*   [travelgrunt (⭐68)](https://github.com/ivanilves/travelgrunt) - cd inside \[mono]repos without fatigue!

### Tools / CI

*   [setup-terraform (⭐1.6k)](https://github.com/hashicorp/setup-terraform) - Sets up Terraform CLI in your GitHub Actions workflow.
*   [terraform-plan (⭐64)](https://github.com/cds-snc/terraform-plan) - GitHub Action to run Terraform plan and add a comment with the changes.

### Tools / VS Code Extensions

*   [vscode-terraform-live-graph (⭐237)](https://github.com/adamiBs/vscode-terraform-live-graph) - Terraform Live Graph Extension for Visual Studio Code is a plugin that allows you to generate a live Terraform graph as you code.

## [Aug 02, 2023](/content/2023/08/02/README.md)

### Community Modules / Miscellaneous

*   [terraform-kubestack (⭐713)](https://github.com/kbst/terraform-kubestack) - Kubestack is a framework for Kubernetes platform engineering teams to define the entire cloud native stack in one Terraform code base and continuously evolve the platform safely through GitOps.
*   [terraform-nixos (⭐422)](https://github.com/nix-community/terraform-nixos) - A set of Terraform modules that are designed to deploy NixOS.
*   [typhoon (⭐2.1k)](https://github.com/poseidon/typhoon) - Minimal and free Kubernetes distribution with Terraform.

### Tools / Community providers

*   [terraform-aws-clickops-notifier (⭐335)](https://github.com/cloudandthings/terraform-aws-clickops-notifier) - Get notified when actions are taken in the AWS Console.

## [Jul 28, 2023](/content/2023/07/28/README.md)

### Tools / Community providers

*   [tfmake (⭐26)](https://github.com/tfmake/tfmake) - Automating Terraform with the power of make.

## [Jul 24, 2023](/content/2023/07/24/README.md)

### Tools / Community providers

*   [tftui (⭐1.3k)](https://github.com/idoavrah/terraform-tui) - A textual user interface for Terraform state.

## [Jul 21, 2023](/content/2023/07/21/README.md)

### Self-hosted Terraform Platforms / VS Code Extensions

*   [cloud-concierge (⭐248)](https://github.com/dragondrop-cloud/cloud-concierge) - Open Source, codify unmanaged resources as Terraform, detect drift, and cloud cost and security analysis, delivered as a Pull Request.

## [Jul 08, 2023](/content/2023/07/08/README.md)

### Tools / Community providers

*   [tfgpt (⭐71)](https://github.com/flavius-dinu/tfgpt) - A CLI tool that integrates Terraform with OpenAI's GPT-3.5 Turbo to provide explanations for Terraform commands and concepts.
*   [tfvar (⭐231)](https://github.com/shihanng/tfvar) - tfvar scans your Terraform configurations or modules and extracts the variables into formats of your choice (tfvar, environment variables, etc.) for editing.

## [Jun 21, 2023](/content/2023/06/21/README.md)

### Self-hosted Terraform Platforms / VS Code Extensions

*   [Terrakube](https://docs.terrakube.io) - Open Source alternative to Terraform Enterprise with private registry, remote state, custom flows, scheduled workspaces, and visual states.

## [Jun 17, 2023](/content/2023/06/17/README.md)

### Libraries / VS Code Extensions

*   [nu\_plugin\_hcl (⭐13)](https://github.com/Yethal/nu_plugin_hcl) - HCL parser plugin for [Nushell (⭐41k)](https://github.com/nushell/nushell)

## [Jun 16, 2023](/content/2023/06/16/README.md)

### Providers / Vendor supported providers

*   [terraform-provider-artifactory (⭐293)](https://github.com/jfrog/terraform-provider-artifactory) - Provider for [JFrog Artifactory](https://jfrog.com/artifactory/).

## [Jun 15, 2023](/content/2023/06/15/README.md)

### Self-Hosted Registries / Miscellaneous

*   [Terrareg (⭐349)](https://github.com/matthewjohn/terrareg) - Terraform module registry.

## [May 24, 2023](/content/2023/05/24/README.md)

### Tools / Community providers

*   [tf-profile (⭐162)](https://github.com/datarootsio/tf-profile/) - Profiler for Terraform runs. Generate global stats, resource-level stats or visualizations. :skull:

## [May 21, 2023](/content/2023/05/21/README.md)

### Tools / Community providers

*   [fuzzy-terraform-rm (⭐36)](https://github.com/paololazzari/fuzzy-terraform-rm) - A fuzzy-finder command-line tool for removing resources from terraform state.

## [May 02, 2023](/content/2023/05/02/README.md)

### Tools / Community providers

*   [tpm (⭐84)](https://github.com/Madh93/tpm) - A package manager for Terraform providers.

## [Apr 20, 2023](/content/2023/04/20/README.md)

### Tools / Community providers

*   [terraform-repl (⭐137)](https://github.com/paololazzari/terraform-repl) - A terraform console wrapper for a better interactive console experience.

## [Apr 02, 2023](/content/2023/04/02/README.md)

### Tools / Community providers

*   [terraformsh (⭐68)](https://github.com/pwillis-els/terraformsh) - A wrapper in Bash for easier CLI UX and DRY hierarchical configs

## [Mar 30, 2023](/content/2023/03/30/README.md)

### Tools / Community providers

*   [tftarget (⭐275)](https://github.com/future-architect/tftarget) - CLI Tool to do `terraform xxx -target={...}` interactively.

## [Mar 11, 2023](/content/2023/03/11/README.md)

### Providers / Vendor supported providers

*   [terraform-provider-azapi (⭐247)](https://github.com/Azure/terraform-provider-azapi) - Provider for Azure Resource Manager Rest API
*   [terraform-provider-azuredevops (⭐431)](https://github.com/microsoft/terraform-provider-azuredevops) - Provider for Azure DevOps (VSTS).

### Providers / Community providers

*   [terraform-provider-terracurl (⭐166)](https://github.com/devops-rob/terraform-provider-terracurl) - Provider to make managed and unmanaged API calls to your target endpoint.

### Tools / Community providers

*   [aztfexport (⭐1.9k)](https://github.com/Azure/aztfexport) - A tool to bring existing Azure resources under Terraform's management.

## [Feb 17, 2023](/content/2023/02/17/README.md)

### Self-Hosted Registries / Miscellaneous

*   [tapir (⭐239)](https://github.com/PacoVK/tapir) - Private Terraform Registry.

## [Dec 13, 2022](/content/2022/12/13/README.md)

### Tools / Community providers

*   [AIaC (⭐3.8k)](https://github.com/gofireflyio/aiac) - Artificial Intelligence Infrastructure-as-Code Generator

## [Nov 24, 2022](/content/2022/11/24/README.md)

### Tools / Community providers

*   [terraform-iam-policy-validator (⭐357)](https://github.com/awslabs/terraform-iam-policy-validator) - CLI validates AWS IAM Policies in a Terraform template against AWS IAM best practices.
*   [tfproviderlint (⭐138)](https://github.com/bflad/tfproviderlint) - Terraform Provider Lint Tool.
*   [tftree (⭐157)](https://github.com/busser/tftree) - Display your Terraform module call stack in your terminal.

## [Nov 18, 2022](/content/2022/11/18/README.md)

### Self-hosted Terraform Platforms / VS Code Extensions

*   [OTF (⭐725)](https://github.com/leg100/otf) - Open Terraforming Framework, an open source alternative to Terraform Enterprise with full Terraform CLI integration.

## [Nov 10, 2022](/content/2022/11/10/README.md)

### Tools / Community providers

*   [terraform-diff (⭐69)](https://github.com/contentful-labs/terraform-diff) - Always know where you need to run Terraform plan & apply!

## [Nov 07, 2022](/content/2022/11/07/README.md)

### Tools / Community providers

*   [sato (⭐108)](https://github.com/JamesWoolfenden/sato) - Sato helps you convert your legacy Cloudformation into Terraform.

## [Oct 19, 2022](/content/2022/10/19/README.md)

### Tools / Community providers

*   [Coder](https://coder.com/) - Coder provisions software development environments on your infrastructure via Terraform.

## [Oct 08, 2022](/content/2022/10/08/README.md)

### Books

*   [Terraform Cookbook](https://www.amazon.com/Terraform-Cookbook-Efficiently-Infrastructure-platforms/dp/1800207557)
*   [Terraform: Up & Running, 3rd ed.](https://www.terraformupandrunning.com/)

## [Sep 29, 2022](/content/2022/09/29/README.md)

### Providers / Vendor supported providers

*   [terraform-provider-panos (⭐117)](https://github.com/PaloAltoNetworks/terraform-provider-panos) - Provider for [Palo Alto Networks next-generation firewalls](https://www.paloaltonetworks.com/network-security).

## [Sep 21, 2022](/content/2022/09/21/README.md)

### Tools / Community providers

*   [pluralith](https://www.pluralith.com/) - Terraform state visualization and automated generation of infrastructure documentation. :heavy\_dollar\_sign:

### Managed Terraform Platforms :heavy_dollar_sign: / VS Code Extensions

*   [Brainboard](https://www.brainboard.co) - Visually Design, Deploy & Manage modern cloud infrastructures starting from any Cloud Provider - AWS, GCP, Azure :heavy\_dollar\_sign:

## [Sep 19, 2022](/content/2022/09/19/README.md)

### Tools / Community providers

*   [tf-init-booster (⭐8)](https://github.com/hayorov/terraform-init-booster) - A Pre-terraform routine that speedups terraform modules download for bulky blueprints.
*   [tf-summarize (⭐748)](https://github.com/dineshba/tf-summarize) - A command-line utility to print the summary of the terraform plan

## [Sep 01, 2022](/content/2022/09/01/README.md)

### Tools / Community providers

*   [aws2tf (⭐773)](https://github.com/aws-samples/aws2tf) - automates the importing of existing AWS resources into Terraform and outputs the Terraform HCL code.

## [Aug 30, 2022](/content/2022/08/30/README.md)

### Tools / Community providers

*   [pike (⭐941)](https://github.com/jamesWoolfenden/pike) - Pike calculates the permissions or IAM policy required to build your Terraform.

## [Aug 22, 2022](/content/2022/08/22/README.md)

### Providers / Vendor supported providers

*   [terraform-provider-iterative (⭐297)](https://github.com/iterative/terraform-provider-iterative) - Terraform plugin built with machine learning in mind.

## [Aug 18, 2022](/content/2022/08/18/README.md)

### Providers / Vendor supported providers

*   [terraform-provider-sigsci (⭐26)](https://github.com/signalsciences/terraform-provider-sigsci) - Provider for Signal Sciences.

## [Aug 12, 2022](/content/2022/08/12/README.md)

### Providers / Vendor supported providers

*   [terraform-provider-confluent (⭐63)](https://github.com/confluentinc/terraform-provider-confluent) - Provider for Confluent.

## [Jun 26, 2022](/content/2022/06/26/README.md)

### Community

*   [Terraform Twitter Community](https://twitter.com/i/communities/1501688565884928007) <!-- markdown-link-check-disable-line -->

### Tutorials and Blog Posts / Writing Custom Providers

*   [Writing a Terraform provider](https://web.archive.org/web/20220516140659/http://blog.jfabre.net/2017/01/22/writing-terraform-provider/) - Guide for creating custom providers.

### Tools / Community providers

*   [tfedit (⭐100)](https://github.com/minamijoyo/tfedit) - A refactoring tool for Terraform.

### Managed Terraform Platforms :heavy_dollar_sign: / VS Code Extensions

*   [Spacelift](https://spacelift.io/) - Alternative to Terraform Cloud/Enterprise. Collaborative Infrastructure Delivery Platform for Terraform :heavy\_dollar\_sign:

### Editor Plugins / VS Code Extensions

*   [Terraform-ls (⭐1.2k)](https://github.com/hashicorp/terraform-ls) (Terraform Language Server)

## [May 18, 2022](/content/2022/05/18/README.md)

### Providers / Hashicorp supported providers

*   [terraform-provider-aws (⭐11k)](https://github.com/hashicorp/terraform-provider-aws) - Provider for Amazon Web Services.
*   [terraform-provider-azurerm (⭐5k)](https://github.com/hashicorp/terraform-provider-azurerm) - Provider for Azure.
*   [terraform-provider-docker (⭐131)](https://github.com/hashicorp/terraform-provider-docker) - Provider for Docker. :skull:
*   [terraform-provider-google (⭐2.7k)](https://github.com/hashicorp/terraform-provider-google) - Provider for Google Cloud Platform.
*   [terraform-provider-helm (⭐1.1k)](https://github.com/hashicorp/terraform-provider-helm) - Provider for Helm.
*   [terraform-provider-kubernetes (⭐1.7k)](https://github.com/hashicorp/terraform-provider-kubernetes) - Provider for Kubernetes.

### Providers / Vendor supported providers

*   [terraform-provider-alicloud (⭐670)](https://github.com/aliyun/terraform-provider-alicloud) - Provider for Alibaba Cloud.
*   [terraform-provider-atlas (⭐66)](https://github.com/ariga/terraform-provider-atlas) - Provider for [Atlas](https://atlasgo.io/).
*   [terraform-provider-buildkite (⭐57)](https://github.com/buildkite/terraform-provider-buildkite) - Provider for Buildkite.
*   [terraform-provider-datadog (⭐467)](https://github.com/DataDog/terraform-provider-datadog) - Provider for Datadog.
*   [terraform-provider-digitalocean (⭐570)](https://github.com/digitalocean/terraform-provider-digitalocean) - Provider for DigitalOcean.
*   [terraform-provider-github](https://github.com/integrations/terraform-provider-github) - Provider for GitHub.
*   [terraform-provider-gitlab (⭐439)](https://github.com/gitlabhq/terraform-provider-gitlab) - Provider for GitLab.
*   [terraform-provider-graphql (⭐59)](https://github.com/sullivtr/terraform-provider-graphql) - Provider for GraphQL queries and mutations.
*   [terraform-provider-hcloud (⭐754)](https://github.com/hetznercloud/terraform-provider-hcloud) - Provider for Hetzner Cloud.
*   [terraform-provider-heroku (⭐101)](https://github.com/heroku/terraform-provider-heroku) - Provider for Heroku.
*   [terraform-provider-ibm (⭐360)](https://github.com/IBM-Cloud/terraform-provider-ibm) - Provider for IBM Cloud.
*   [terraform-provider-spinnaker (⭐141)](https://github.com/armory-io/terraform-provider-spinnaker) - Provider for [Spinnaker](https://spinnaker.io/).
*   [terraform-provider-spotinst (⭐65)](https://github.com/spotinst/terraform-provider-spotinst) - Provider for spotinst.

## [May 17, 2022](/content/2022/05/17/README.md)

### Providers / Vendor supported providers

*   [terraform-provider-env0 (⭐38)](https://github.com/env0/terraform-provider-env0) - Provider for [env0](https://www.env0.com/)
*   [terraform-provider-scalr (⭐20)](https://github.com/Scalr/terraform-provider-scalr) - Provider for [Scalr](https://www.scalr.com/)

## [Apr 28, 2022](/content/2022/04/28/README.md)

### Tools / Community providers

*   [terraform-docs (⭐4.8k)](https://github.com/terraform-docs/terraform-docs) - Quick utility to generate docs from terraform modules.
*   [tfaction (⭐412)](https://github.com/suzuki-shunsuke/tfaction) - GitHub Actions collection for Opinionated Terraform Workflow
*   [tflint (⭐5.9k)](https://github.com/terraform-linters/tflint) - Terraform linter for detecting errors that can not be detected by `terraform plan`
*   [tfsec (⭐7.1k)](https://github.com/aquasecurity/tfsec) - Terraform static analysis tool that supports terraform <0.12 & >=0.12 & directly integrates with HCL parser for better results.
*   [validIaC (⭐236)](https://github.com/gofireflyio/validiac) - ValidIaC combines the best open-source tools to help ensure Terraform best practices, hygiene & security.

## [Apr 23, 2022](/content/2022/04/23/README.md)

### Tutorials and Blog Posts / How-To

*   [Tutorial: How to Use Terraform to Deploy OpenStack Workloads](https://web.archive.org/web/20170611135511/http://www.stratoscale.com/blog/openstack/tutorial-how-to-use-terraform-to-deploy-openstack-workloads/) - Illustrates how easy it is to use the OpenStack Terraform provider to deploy a web server.

## [Mar 14, 2022](/content/2022/03/14/README.md)

### Tutorials and Blog Posts / How-To

*   [Terraform for a Highly Available VPN between AWS and Azure](https://web.archive.org/web/20210616132857/https://deployeveryday.com/2020/04/13/vpn-aws-azure-terraform.html) - Terraform code to deploy a highly available VPN between AWS and Azure.

### Tutorials and Blog Posts / Azure

*   [Learning HashiCorp Terraform](https://web.archive.org/web/20201108000713/https://www.g10s.io/hashicorp-terraform/) - Guide for Azure.

### Testing / Community providers

*   [terraform-compliance (⭐1.5k)](https://github.com/terraform-compliance/cli) - BDD Testing for Terraform Files.

## [Mar 11, 2022](/content/2022/03/11/README.md)

### Tools / Community providers

*   [atmos (⭐1.4k)](https://github.com/cloudposse/atmos) - A universal tool that converts deep merged YAML to module inputs.

## [Feb 22, 2022](/content/2022/02/22/README.md)

### Videos / VS Code Extensions

*   [Complete Terraform Course - From BEGINNER to PRO! (Learn Infrastructure as Code)](https://www.youtube.com/watch?v=7xngnjfIlK4) - Complete course from beginner to pro, with no cloud provider focus, with a general approach

## [Feb 16, 2022](/content/2022/02/16/README.md)

### Tutorials and Blog Posts / How-To

*   [Google Cloud Platform for 10$ a month using terraform (⭐50)](https://github.com/nufailtd/terraform-budget-gcp) - Shows how to use terraform to create a secure Google Kubernetes Cluster, Google Cloud Run Services and other infrastructure elements for less than [10$](https://nufailtd.github.io/budget-gcp/) a month.

### Self-Hosted Registries / Miscellaneous

*   [terustry (⭐72)](https://github.com/veepee-oss/terustry) - Open Source terraform provider registry acting as a proxy for gitlab or github releases.

### Providers / Vendor supported providers

*   [terraform-provider-openstack (⭐482)](https://github.com/terraform-provider-openstack/terraform-provider-openstack) - Plugin for OpenStack.

### Boilerplates / VS Code Extensions

*   [Terraform GitOps Framework](https://www.kubestack.com) - Everything you need to build reliable automation for AKS, EKS, and GKE Kubernetes clusters in one free and open-source framework.

## [Jan 27, 2022](/content/2022/01/27/README.md)

### Tutorials and Blog Posts / AWS

*   [Managing AWS Lambda Functions with Terraform](https://spacelift.io/blog/terraform-aws-lambda) - What is AWS Lambda used for and how to use Terraform to manage AWS Lambda functions?

### Tutorials and Blog Posts / Miscellaneous

*   [How to Debug Terraform Projects: Tutorial](https://spacelift.io/blog/terraform-debug)

## [Jan 08, 2022](/content/2022/01/08/README.md)

### Tools / Community providers

*   [hcldump (⭐8)](https://github.com/magodo/hcldump) - Dump the HCL (v2) abstract syntax tree.
*   [hclgrep (⭐95)](https://github.com/magodo/hclgrep) - Syntax based grep for HCL(v2).

## [Jan 01, 2022](/content/2022/01/01/README.md)

### Tools / Community providers

*   [prettyplan (⭐188)](https://github.com/chrislewisdev/prettyplan) - Prettyplan ([available online here](https://chrislewisdev.github.io/prettyplan/)) is a small tool to help you view large Terraform plans with ease. :ghost:

## [Dec 28, 2021](/content/2021/12/28/README.md)

### Community Modules / Miscellaneous

*   [terraform-aws-alb (⭐468)](https://github.com/terraform-aws-modules/terraform-aws-alb) - Creates Application load-balancer on AWS (verified module).
*   [terraform-aws-customer-gateway (⭐19)](https://github.com/terraform-aws-modules/terraform-aws-customer-gateway) - Creates Customer Gateway on AWS.
*   [terraform-aws-dynamodb-table (⭐119)](https://github.com/terraform-aws-modules/terraform-aws-dynamodb-table) - Creates DynamoDB table on AWS.
*   [terraform-aws-ec2-instance (⭐810)](https://github.com/terraform-aws-modules/terraform-aws-ec2-instance) - Creates EC2 instances on AWS.
*   [terraform-aws-ecs (⭐679)](https://github.com/terraform-aws-modules/terraform-aws-ecs) - Creates AWS ECS resources on AWS.
*   [terraform-aws-elb (⭐147)](https://github.com/terraform-aws-modules/terraform-aws-elb) - Creates Elastic load-balancer on AWS (verified module).
*   [terraform-aws-eventbridge (⭐155)](https://github.com/terraform-aws-modules/terraform-aws-eventbridge) - Creates EventBridge resources on AWS.
*   [terraform-aws-lambda (⭐1k)](https://github.com/terraform-aws-modules/terraform-aws-lambda) - Terraform module, which builds dependencies and packages, and also creates AWS Lambda resources in countless combinations.
*   [terraform-aws-notify-slack (⭐499)](https://github.com/terraform-aws-modules/terraform-aws-notify-slack) - Creates SNS topic and Lambda function, which sends notifications to Slack.
*   [terraform-aws-rds-aurora (⭐419)](https://github.com/terraform-aws-modules/terraform-aws-rds-aurora) - Creates RDS Aurora cluster resources on AWS (verified module).
*   [terraform-aws-redshift (⭐88)](https://github.com/terraform-aws-modules/terraform-aws-redshift) - Creates Redshift resources on AWS.
*   [terraform-aws-route53 (⭐156)](https://github.com/terraform-aws-modules/terraform-aws-route53) - Creates Route53 resources on AWS.
*   [terraform-aws-s3-bucket (⭐591)](https://github.com/terraform-aws-modules/terraform-aws-s3-bucket) - Creates S3 bucket resources on AWS.
*   [terraform-aws-transit-gateway (⭐162)](https://github.com/terraform-aws-modules/terraform-aws-transit-gateway) - Creates Transit Gateway resources on AWS.
*   [terraform-aws-vpn-gateway (⭐116)](https://github.com/terraform-aws-modules/terraform-aws-vpn-gateway) - Creates VPN gateway resources on AWS.

### Videos / VS Code Extensions

*   [Test and verify a Google Compute Instance with Kitchen-Terraform](https://www.youtube.com/watch?v=kiH3-LEveek) - Example of using Kitchen-Terraform to test our Terraform code that creates a Google Compute.

## [Dec 15, 2021](/content/2021/12/15/README.md)

### Tools / Community providers

*   [driftctl (⭐2.7k)](https://github.com/snyk/driftctl) - Detect, track, and alert on infrastructure drift :skull:

## [Dec 14, 2021](/content/2021/12/14/README.md)

### Community

*   [Terraform Provider/Module Registry](https://registry.terraform.io/)

### Books

*   [Big Little Book On Terraform](https://www.amazon.com/Big-Little-Book-Terraform-Omos-ebook/dp/B07PWYPNX8/)
*   [Deep-Dive Terraform on Azure](https://link.springer.com/book/10.1007/978-1-4842-7328-9)
*   [HashiCorp Infrastructure Automation Certification Guide](https://www.amazon.com/HashiCorp-Infrastructure-Automation-Certification-Guide-ebook/dp/B092KM7LXC/)

## [Dec 13, 2021](/content/2021/12/13/README.md)

### Tools / Community providers

*   [terraform-credentials-vault (⭐5)](https://github.com/oulman/terraform-credentials-vault) - A Terraform "credentials helper" plugin that allows providing credentials for Terraform-native services (private module registries, Terraform Cloud, etc) via environment variables.
*   [terrastate (⭐77)](https://github.com/rohinivsenthil/terrastate) - Visual Studio Code extension to monitor/deploy/destroy Terraform resources in your workspace
*   [tfvaultenv (⭐46)](https://github.com/oulman/tfvaultenv) - tfvaultenv reads secrets from HashiCorp Vault and outputs environment variables for various Terraform providers with those secrets.

## [Nov 21, 2021](/content/2021/11/21/README.md)

### Tools / Community providers

*   [inframap (⭐2.1k)](https://github.com/cycloidio/inframap) - Read your tfstate or HCL to generate a graph specific for each provider, showing only the resources that are most important/relevant.
*   [terracognita (⭐2.4k)](https://github.com/cycloidio/terracognita) - Reads from existing Cloud Providers (reverse Terraform) and generates your infrastructure as code on Terraform configuration.
*   [terracost (⭐360)](https://github.com/cycloidio/terracost) - Cloud cost estimation for Terraform in your CLI.
*   [tfcmt (⭐559)](https://github.com/suzuki-shunsuke/tfcmt) - CLI to notify the result of plan and apply as Pull Request comment.

## [Nov 14, 2021](/content/2021/11/14/README.md)

### Tools / Community providers

*   [rover (⭐3.4k)](https://github.com/im2nguyen/rover) - Interactive Terraform state and configuration explorer.

## [Nov 06, 2021](/content/2021/11/06/README.md)

### Community

*   [Terraform Discuss](https://discuss.hashicorp.com/c/terraform-core/27)

## [Oct 20, 2021](/content/2021/10/20/README.md)

### Tools / Community providers

*   [tfmigrator (⭐34)](https://github.com/tfmigrator/cli) - Go library and CLI to migrate Terraform Configuration and State :skull:

## [Sep 08, 2021](/content/2021/09/08/README.md)

### Tools / Community providers

*   [Shisho (⭐383)](https://github.com/flatt-security/shisho) - Lightweight static analyzer for Terraform. :skull:

## [Aug 16, 2021](/content/2021/08/16/README.md)

### Tools / Community providers

*   [terraformize (⭐155)](https://github.com/naorlivne/terraformize) - Apply\Destroy Terraform modules via a simple REST API endpoint. :skull:

## [Jul 22, 2021](/content/2021/07/22/README.md)

### Providers / Vendor supported providers

*   [terraform-provider-ucloud (⭐75)](https://github.com/ucloud/terraform-provider-ucloud) - Provider to manage UCloud resources.

## [Jun 24, 2021](/content/2021/06/24/README.md)

### Tools / Community providers

*   [gaia (⭐1.1k)](https://github.com/gaia-app/gaia) - Gaia is a Terraform 🌍 UI for your modules, and self-service infrastructure 👨‍💻. :skull:

## [Jun 09, 2021](/content/2021/06/09/README.md)

### Providers / Vendor supported providers

*   [terraform-provider-rancher2 (⭐297)](https://github.com/rancher/terraform-provider-rancher2) - Provider for Rancher v2.

## [May 27, 2021](/content/2021/05/27/README.md)

### Tools / Community providers

*   [yor (⭐930)](https://github.com/bridgecrewio/yor) - Automatically tag and trace infrastructure as code frameworks (Terraform, Cloudformation, and Serverless).

## [May 19, 2021](/content/2021/05/19/README.md)

### Tutorials and Blog Posts / AWS

*   [AWS Lambda the Terraform Way (⭐1.3k)](https://github.com/nsriram/lambda-the-terraform-way) - Understand AWS Lambda in-depth, beyond executing functions, using Terraform. Also includes guides for integration with S3, API Gateway, DynamoDB, Kinesis, SQS.

### Tools / Community providers

*   [terraform-cdk (⭐5k)](https://github.com/hashicorp/terraform-cdk) - CDK (Cloud Development Kit) for Terraform allows developers to use familiar programming languages to define cloud infrastructure and provision it through HashiCorp Terraform. :skull:

### Videos / VS Code Extensions

*   [Terraform explained in 15 mins](https://www.youtube.com/watch?v=l5k1ai_GBDE) - Terraform explained in 15 mins.
*   [Terraform Course](https://www.youtube.com/watch?v=SLB_c_ayRMo) - Automate your AWS cloud infrastructure.
*   [How to Build Reusable, Composable, Battle tested Terraform Modules](https://www.youtube.com/watch?v=LVgP63BkhKQ) - Yevgeniy Brikman talks about how to write Terraform code so that it is reusable, composable and testable. The presentation focuses on Terraform modules but also provides a brief and clear explanation of what problem Terraform was created to solve and a short demo of Terraform basics (\~39 min, October 2017).

## [Apr 09, 2021](/content/2021/04/09/README.md)

### Providers / Vendor supported providers

*   [terraform-provider-k8s (⭐133)](https://github.com/banzaicloud/terraform-provider-k8s) - Simple Kubernetes Provider, works with any manifest.

### Tools / Community providers

*   [Infracost (⭐13k)](https://github.com/infracost/infracost) - Cloud cost estimates for Terraform in your CLI and pull requests.
*   [terraform-graph-beautifier (⭐387)](https://github.com/pcasteran/terraform-graph-beautifier) - Command line tool allowing to convert the barely usable output of the terraform graph command to something more meaningful and explanatory.

## [Mar 19, 2021](/content/2021/03/19/README.md)

### Tools / Community providers

*   [KICS (⭐2.8k)](https://github.com/Checkmarx/kics) - Scans IaC projects for security vulnerabilities, compliance issues, and infrastructure misconfiguration. Currently working with Terraform projects, Kubernetes manifests, Dockerfiles, AWS CloudFormation Templates, and Ansible playbooks.

## [Mar 01, 2021](/content/2021/03/01/README.md)

### Tools / Community providers

*   [regula (⭐961)](https://github.com/fugue/regula) - Evaluates Terraform infrastructure-as-code for potential AWS, Azure, and Google Cloud security misconfigurations and compliance violations prior to deployment.

## [Feb 24, 2021](/content/2021/02/24/README.md)

### Tutorials and Blog Posts / Beginner Guides

*   [Hello, world: The Fargate/Terraform tutorial I wish I had](https://section411.com/2019/07/hello-world/) - Blog post describing setting up an ECS Fargate cluster from scratch

## [Feb 15, 2021](/content/2021/02/15/README.md)

### Providers / Vendor supported providers

*   [terraform-provider-checkly (⭐44)](https://github.com/checkly/terraform-provider-checkly) - Manage [Checkly](https://www.checklyhq.com) resources for API & E2E monitoring.

## [Dec 11, 2020](/content/2020/12/11/README.md)

### Testing / Community providers

*   [clarity (⭐139)](https://github.com/xchapter7x/clarity) - A declarative test framework for Terraform for unit testing. :skull:

## [Dec 07, 2020](/content/2020/12/07/README.md)

### Legend

*   Not compatible with *terraform >= 0.12* :ghost:
*   Abandoned :skull:
*   Monetized :heavy\_dollar\_sign:

### Community

*   [Terraform PDF Doc (⭐68)](https://github.com/dohsimpson/terraform-doc-pdf) :skull:

### Tools / Community providers

*   [astro (⭐436)](https://github.com/uber/astro/) - Astro is a tool for managing multiple Terraform executions as a single command. :ghost:
*   [blast radius (⭐2.2k)](https://github.com/28mm/blast-radius) - Interactive visualizations of Terraform dependency graphs. :skull:
*   [json2hcl (⭐518)](https://github.com/kvz/json2hcl) - Convert JSON to HCL and vice versa. :ghost: :skull:
*   [para (⭐57)](https://github.com/paraterraform/para) - The missing 3rd-party plugin manager and a "Swiss army knife" for Terraform/Terragrunt - just 1 tool to facilitate all workflows. :skull:
*   [scenery (⭐360)](https://github.com/dmlittle/scenery) - Another Terraform plan output prettifier. :ghost: :skull:
*   [terraform-plan-parser (⭐155)](https://github.com/lifeomic/terraform-plan-parser) - Command line utility and JavaScript API for parsing stdout from `terraform plan` and converting it to JSON. :ghost:
*   [tfjson (⭐180)](https://github.com/palantir/tfjson) - Utility to read in a Terraform plan file and dump it out in JSON. :skull:

## [Nov 28, 2020](/content/2020/11/28/README.md)

### Community

*   [Complete Terraform documentation as PDF files (Updated nightly) (⭐209)](https://github.com/antonbabenko/terraform-docs-as-pdf) :skull:
*   [Terraform AWS Modules](https://github.com/terraform-aws-modules) + [meta-configurations repository (⭐80)](https://github.com/terraform-aws-modules/meta)

### Tutorials and Blog Posts / How-To

*   [Deploying Django to AWS ECS with Terraform](https://testdriven.io/blog/deploying-django-to-ecs-with-terraform/) - Looks at how to use Terraform to spin up the required AWS infrastructure for running a Django app on ECS.

### Tools / Community providers

*   [Checkov (⭐9.2k)](https://github.com/bridgecrewio/checkov/) - Terraform static analysis tool for terraform>=0.12
*   [TerraDepot (⭐65)](https://github.com/derBroBro/TerraDepot) - Terraform state repository, based on the default http remote backend. Allows the central administration of tfstates on AWS S3.
*   [Terraform-Visual (⭐679)](https://github.com/hieven/terraform-visual) - A simple but powerful tool to visualize Terraform plan.
*   [terratag (⭐1.1k)](https://github.com/env0/terratag) - Terratag is a CLI tool that enables users of Terraform to automatically create and maintain tags across their entire set of AWS, Azure, and GCP resources.

### Libraries / VS Code Extensions

*   [python-hcl2 (⭐320)](https://github.com/amplify-education/python-hcl2/) - HCL2 parser in Python

## [Sep 25, 2020](/content/2020/09/25/README.md)

### Books

*   [Terraform Best Practices](https://www.terraform-best-practices.com/) - [open-source ebook (⭐2.6k)](https://github.com/antonbabenko/terraform-best-practices)
*   [The Terraform Book](https://terraformbook.com/) :skull:

### Community Modules / Miscellaneous

*   [terraform-aws-lambda-auto-package (⭐27)](https://github.com/nozaq/terraform-aws-lambda-auto-package) - A terraform module to define a lambda function which source files are automatically built and packaged for lambda deployment.

### Tools / Community providers

*   [flora (⭐26)](https://github.com/ketchoop/flora) - Terraform version manager.
*   [serverless.tf - Doing serverless with Terraform](https://serverless.tf/) - serverless.tf is an opinionated open-source framework for developing, building, deploying, and securing serverless applications and infrastructures on AWS using Terraform. [Read more (⭐871)](https://github.com/antonbabenko/serverless.tf).
*   [terraspace](https://terraspace.cloud) - The Terraform Framework

## [Sep 17, 2020](/content/2020/09/17/README.md)

### Tools / Community providers

*   [tfmigrate (⭐1.3k)](https://github.com/minamijoyo/tfmigrate) - A Terraform state migration tool for GitOps.

## [Aug 04, 2020](/content/2020/08/04/README.md)

### Boilerplates / VS Code Extensions

*   [Terraform Generator (⭐270)](https://github.com/sudokar/generator-tf-module) - Scaffolding for a new terraform module or project with support of test frameworks (terratest and kitchen-terraform)

## [Jul 26, 2020](/content/2020/07/26/README.md)

### Tools / Community providers

*   [terraform-landscape (⭐1.6k)](https://github.com/coinbase/terraform-landscape) - *(only 0.11 and earlier)* Improve Terraform's plan output to be easier to read and understand.

## [Jul 15, 2020](/content/2020/07/15/README.md)

### Community Modules / Miscellaneous

*   [terraform-cloudflare-maintenance (⭐128)](https://github.com/adinhodovic/terraform-cloudflare-maintenance) - Module to create a Maintenance Page using Cloudflare Workers.

## [Jul 07, 2020](/content/2020/07/07/README.md)

### Community

*   [Terraform Bug Tracker (⭐50k)](https://github.com/hashicorp/terraform/issues)
*   [Terraform Community Modules](https://github.com/terraform-community-modules)
*   [Terragrunt Reference Architecture (⭐378)](https://github.com/antonbabenko/terragrunt-reference-architecture) :skull:

### Books

*   [Getting Started with Terraform, 2nd ed.](https://www.amazon.com/Getting-Started-Terraform-production-infrastructure/dp/1788623533/)
*   [Terraform in Action](https://www.manning.com/books/terraform-in-action)

### Tutorials and Blog Posts / Beginner Guides

*   [Using Terraform for Cloud Deployments - Part 1](https://dev.to/koenighotze/using-terraform-for-cloud-deployments---part-1) - Provisioning an EC2 instance.

### Tutorials and Blog Posts / Multi-Environment Configuration

*   [Using Pipelines to Manage Environments with Infrastructure as Code](https://medium.com/@kief/https-medium-com-kief-using-pipelines-to-manage-environments-with-infrastructure-as-code-b37285a1cbf5) - Explains different approaches for building a pipeline to handle infrastructure changes moving from one environment to the next.

### Tutorials and Blog Posts / Azure

*   [New Terraform Azure Automation Resources](https://bgelens.nl/terraform-automation-resources/) - Azure Automation.
*   [Terraforming Azure PaaS](https://devkimchi.com/2019/01/21/terraforming-azure-paas/) - Deploy PaaS Resources on Azure.

### Tutorials and Blog Posts / Miscellaneous

*   [Top 3 Terraform Testing Strategies for Ultra-Reliable Infrastructure-as-Code](https://www.contino.io/insights/top-3-terraform-testing-strategies-for-ultra-reliable-infrastructure-as-code)
*   [Terraform: Beyond the Basics with AWS](https://aws.amazon.com/blogs/apn/terraform-beyond-the-basics-with-aws/) - Explanation of a demo using Terraform to provision a sample AWS architecture.
*   [Terraform cost estimation (⭐730)](https://github.com/antonbabenko/terraform-cost-estimation) - Anonymized, free cost estimation from a Terraform plan (0.12+) or state file. Also available in the browser at [terraform-cost-estimation.com](https://terraform-cost-estimation.com).

### Community Modules / Miscellaneous

*   [rancher-terraform-digitalocean (⭐24)](https://github.com/lunagt/rancher-terraform-digitalocean) - Rancher server on digitalocean.
*   [segmentio/stack (⭐2.1k)](https://github.com/segmentio/stack) - Configures production infrastructure with AWS, Docker, and ECS. :skull:
*   [terraform-aws-atlantis (⭐556)](https://github.com/terraform-aws-modules/terraform-aws-atlantis) - Creates Terraform configurations for running [Atlantis](https://runatlantis.io) on AWS Fargate. Github, Gitlab, and BitBucket are supported.
*   [terraform-aws-autoscaling (⭐311)](https://github.com/terraform-aws-modules/terraform-aws-autoscaling) - Creates Auto-Scaling Groups and Launch Configurations (verified module).
*   [terraform-aws-ecr (⭐188)](https://github.com/cloudposse/terraform-aws-ecr) - Manages Docker container registries on AWS ECR.
*   [terraform-aws-efs (⭐95)](https://github.com/cloudposse/terraform-aws-efs) - Defines an EFS Filesystem.
*   [terraform-aws-eks (⭐5k)](https://github.com/terraform-aws-modules/terraform-aws-eks) - Creates Elastic Kubernetes Service on AWS (very popular module).
*   [terraform-aws-jenkins-ha-agents (⭐8)](https://github.com/neiman-marcus/terraform-aws-jenkins-ha-agents) - EC2 Based Jenkins deployment with HA (spot) agents. Runs on EFS for immutability. Fully customizable, with sensible defaults.
*   [terraform-aws-key-pair (⭐153)](https://github.com/cloudposse/terraform-aws-key-pair) - Automatically Generate SSH Key Pairs (Public/Private Keys).
*   [terraform-aws-modules](https://github.com/terraform-aws-modules) - Collection of Terraform AWS modules supported by the community (includes official AWS modules).
*   [terraform-aws-postgresql-rds (⭐86)](https://github.com/azavea/terraform-aws-postgresql-rds) - Creates PostgreSQL on RDS.
*   [terraform-aws-rds (⭐962)](https://github.com/terraform-aws-modules/terraform-aws-rds) - Creates RDS resources on AWS (verified module).
*   [terraform-aws-secure-baseline (⭐1.2k)](https://github.com/nozaq/terraform-aws-secure-baseline) - Set up your AWS account with the secure baseline configuration based on CIS Amazon Web Services Foundations.
*   [terraform-aws-security-group (⭐593)](https://github.com/terraform-aws-modules/terraform-aws-security-group) - Creates EC2-VPC security groups on AWS (verified module).
*   [terraform-aws-ssh-bastion-service (⭐211)](https://github.com/joshuamkite/terraform-aws-ssh-bastion-service) - Terraform plan to deploy ssh bastion as a stateless service on AWS.
*   [terraform-aws-vpc (⭐3.3k)](https://github.com/terraform-aws-modules/terraform-aws-vpc) - Creates VPC resources on AWS (verified and very popular module).
*   [terraform-azurerm-iis (⭐6)](https://github.com/ghostinthewires/terraform-azurerm-iis-install) - Install IIS Server on Azure VM instance.
*   [terraform-azurerm-mysql (⭐2)](https://github.com/foreverXZC/terraform-azurerm-mysql) - Create MySql Database on Azure.
*   [terraform-azurerm-redis (⭐2)](https://github.com/rahulkhengare/terraform-azurerm-redis) - Create Redis on Azure.
*   [terraform-azurerm-sqlserver (⭐9)](https://github.com/metadevpro/terraform-azurerm-sqlserver-seed) - Create SQl Server Database on Azure.
*   [terraform-ecs-jenkins (⭐107)](https://github.com/shuaibiyy/terraform-ecs-jenkins) - Provisions Jenkins on AWS ECS using Terraform.
*   [terraform-google-project-factory (⭐970)](https://github.com/terraform-google-modules/terraform-google-project-factory) - Opinionated Google Cloud Platform project creation and configuration with Shared VPC, IAM, APIs, etc.
*   [tf\_aws\_bastion\_s3\_keys (⭐188)](https://github.com/terraform-community-modules/tf_aws_bastion_s3_keys) - Creates bastion hosts on AWS EC2.

### Self-Hosted Registries / Miscellaneous

*   [anthology (⭐140)](https://github.com/erikvanbrakel/anthology) - Private Terraform registry implementation as an alternative to the official registry.
*   [citizen (⭐650)](https://github.com/outsideris/citizen) - Private Terraform Module/Provider Registry
*   [terraform-simple-registry (⭐68)](https://github.com/apparentlymart/terraform-simple-registry) - Simple implementation of the Terraform registry protocols.

### Providers / Vendor supported providers

*   [terraform-provider-healthchecksio (⭐75)](https://github.com/kristofferahl/terraform-provider-healthchecksio) - Provider to manage healthchecks.io resources.
*   [terraform-provider-pingdom (⭐119)](https://github.com/russellcardullo/terraform-provider-pingdom) - Provider to manage Pingdom resources. :skull:
*   [terraform-provider-secrethub (⭐49)](https://github.com/secrethub/terraform-provider-secrethub) - Provider for SecretHub. :skull:
*   [terraform-provider-stripe (⭐245)](https://github.com/franckverrot/terraform-provider-stripe) - Provider for Stripe.
*   [terraform-provider-uptimerobot (⭐120)](https://github.com/louy/terraform-provider-uptimerobot) - Provider to manage uptimerobot resources. :skull:
*   [terraform-provider-vaulted (⭐40)](https://github.com/sumup-oss/terraform-provider-vaulted) - Encrypted HashiCorp Vault secrets via Terraform that can be stored in SCM such as Git.

### Testing / Community providers

*   [kitchen-terraform (⭐1.1k)](https://github.com/newcontext-oss/kitchen-terraform) - Provides a set of Test Kitchen plugins which enable a system to use Test Kitchen to converge a Terraform configuration and verify the resulting Terraform state with InSpec controls. :skull:
*   [rspec-terraform (⭐90)](https://github.com/bsnape/rspec-terraform) - RSpec tests for your Terraform modules. :skull:
*   [terraform\_validate (⭐254)](https://github.com/elmundio87/terraform_validate) - Assists in the enforcement of user-defined standards in Terraform. :skull:
*   [terratest (⭐8k)](https://github.com/gruntwork-io/terratest) - Terratest is a Go library that makes it easier to write automated tests for your infrastructure code.

### Tools / Community providers

*   [AirIAM (⭐824)](https://github.com/bridgecrewio/AirIAM) - AirIAM is a tool for AWS IAM to least privilege Terraform execution framework.
*   [atlantis (⭐9.4k)](https://github.com/runatlantis/atlantis) - Unified workflow for collaborating on Terraform through GitHub.
*   [fogg (⭐305)](https://github.com/chanzuckerberg/fogg) - A tool for eliminating toil in managing terraform repositories.
*   [former2 (⭐2.4k)](https://github.com/iann0036/former2) - Generate terraform configuration from your existing resources within your AWS account.
*   [iam-policy-json-to-terraform (⭐815)](https://github.com/flosell/iam-policy-json-to-terraform) - Small tool to convert an IAM Policy in JSON format into a Terraform aws\_iam\_policy\_document
*   [k2tf (⭐1.2k)](https://github.com/sl1pm4t/k2tf) - Kubernetes YAML to Terraform HCL converter.
*   [pre-commit-terraform (⭐3.8k)](https://github.com/antonbabenko/pre-commit-terraform) - pre-commit git hooks for Terraform and Terragrunt: auto-format, validate, update docs, run security checks, estimate costs, and more.
*   [pretf (⭐105)](https://github.com/raymondbutcher/pretf) - drop-in Terraform wrapper that generates Terraform configuration with Python. See [pretf documentation](https://pretf.readthedocs.io/en/latest/) :skull:
*   [python-terrafile (⭐38)](https://github.com/claranet/python-terrafile) - Systematically manage external modules from Github for use in Terraform.
*   [ruby-terraform (⭐112)](https://github.com/infrablocks/ruby_terraform) - Simple Ruby wrapper for invoking terraform commands.
*   [scratchrelaxtv (⭐34)](https://github.com/YakDriver/scratchrelaxtv) - Simple Python tool to help with module development - extract vars from `main.tf` to generate `variables.tf` and make module usage stub from `variables.tf`.
*   [tads-boilerplate (⭐779)](https://github.com/Thomvaill/tads-boilerplate) - The power of Ansible and Terraform + the simplicity of Docker Swarm = Infrastructure as Code and DevOps best practices. :skull:
*   [tau (⭐73)](https://github.com/avinor/tau) - Tau is a thin wrapper on top of terraform to manage multiple deployments, dependencies, and secrets. :skull:
*   [terraboard (⭐2k)](https://github.com/camptocamp/terraboard) - Web dashboard to inspect Terraform States.
*   [terraboot (⭐38)](https://github.com/MastodonC/terraboot) - DSL to generate a terraform configuration and run it.
*   [terraform-provisioner (⭐12)](https://github.com/shuaibiyy/terraform-provisioner) - Tool for managing multiple provisions of the same Terraform scripts.
*   [terraform-rake-tasks (⭐4)](https://github.com/gina-alaska/terraform-rake-tasks) - Shared Rake tasks for managing terraform plans.
*   [terraforming (⭐4.2k)](https://github.com/dtan4/terraforming) - Export existing AWS resources to Terraform style (tf, tfstate). Similar to `terraformer`. :skull:
*   [terragrunt (⭐10k)](https://github.com/gruntwork-io/terragrunt) - Terragrunt is a thin wrapper for Terraform that provides extra tools for keeping your Terraform configurations DRY, working with multiple Terraform modules, and managing remote state.
*   [terrahelp (⭐375)](https://github.com/opencredo/terrahelp) - Command line utility aimed at providing supplementary functionality which can sometimes prove useful when working with Terraform.
*   [tfenv (⭐5k)](https://github.com/tfutils/tfenv) - Terraform version manager inspired by rbenv.
*   [tfscaffold (⭐280)](https://github.com/tfutils/tfscaffold) - Framework for controlling multi-environment multi-component terraform-managed AWS infrastructure.
*   [tfschema (⭐315)](https://github.com/minamijoyo/tfschema) - Schema inspector for Terraform providers.
*   [tfupdate (⭐659)](https://github.com/minamijoyo/tfupdate) - Update version constraints in your Terraform configurations.
*   [tfwrapper (⭐8)](https://github.com/manheim/tfwrapper) - Rubygem providing rake tasks for running Hashicorp Terraform sanely. :skull:
*   [xterrafile (⭐66)](https://github.com/devopsmakers/xterrafile) - Systematically manage external modules from the module registry, git, or local directories for use in Terraform (written in Go). :skull:

### Libraries / VS Code Extensions

*   [pyhcl (⭐340)](https://github.com/virtuald/pyhcl) - HCL parser in Python
*   [rhcl (⭐15)](https://github.com/winebarrel/rhcl) - Pure Ruby HCL parser :skull:

### Terraform Enterprise Tooling / VS Code Extensions

*   [terraform-enterprise-cli (⭐12)](https://github.com/skierkowski/terraform-enterprise-cli) - Terraform Enterprise Command Line Interface. :skull:
*   [terraform-enterprise-client (⭐8)](https://github.com/skierkowski/terraform-enterprise-client) - Terraform Enterprise API Ruby Client and Command Line tool. :skull:

### Videos / VS Code Extensions

*   [Building Scalable, Repeatable Infrastructure in the Cloud with Terraform](https://www.youtube.com/watch?v=cG7pcksTAnY) - Demonstrates how Terraform enables the practice of Infrastructure as Code by deploying TeamCity in AWS using a hosted PostgreSQL.
*   [Creating a Google Compute Instance with Terraform](https://www.youtube.com/watch?v=fo3VX33Zx0c) - Example of creating a Google Compute Instance with Terraform code.
*   [Creating a Terraform Provider for Just About Anything](https://www.hashicorp.com/resources/creating-terraform-provider-for-anything) - Learn how to contribute to a Terraform provider or create your own from this walkthrough.
*   [Evolving Your Infrastructure with Terraform](https://www.youtube.com/watch?v=wgzgVm7Sqlk) - CTO of OpenCredo provides an extensive look at using Terraform in the real-world with the help of some interesting use-cases.
*   [Going Multi-Cloud with Terraform and Nomad](https://www.youtube.com/watch?v=e42A4aBZUkQ).
*   [How to Extend the Terraform Provider List](https://www.youtube.com/watch?v=2BvpqmFpchI) - In this talk, Paul will walk through the creation of a terraform provider.
*   [Production ChaosMonkey with Terraform](https://www.youtube.com/watch?v=CPI6W3LK0-g) - How DigitalOcean uses Terraform to run production integration tests.
*   [Running a Terraform Environment at Scale](https://www.youtube.com/watch?v=3JVGSq7QIS0) - Running Terraform at scale with hundreds of AWS accounts.
*   [Setup Continuous Integration for a Terraform module](https://www.youtube.com/watch?v=vuJ6bjYKUcA) - Example of using CI with Kitchen-Terraform to test, tag and publish our Terraform module, which creates a Google Compute Instance.
*   [State of Terraform Providerland](https://www.youtube.com/watch?v=ar1PF5iDtbg) - How Terraform providers work and how to write one.
*   [Terraform At Scale](https://www.youtube.com/watch?v=RldRDryLiXs) - How Segment uses Terraform.
*   [Terraform w/ Lee Trout](https://www.youtube.com/watch?v=p2ESyuqPw1A) - Focuses on development patterns and how to effectively structure Terraform code.
*   [Terraforming the Composable World](https://www.youtube.com/watch?v=cHrOXPatFeg) - Integrating Terraform with an on-premise bare metal provisioning.
*   [Untangling Terraform Through Refactoring](https://www.youtube.com/watch?v=OH6iDKaXpZs) - How to refactor your Terraform code in a careful way with minimum risk.

### Editor Plugins / VS Code Extensions

*   [Terraform-lsp (⭐588)](https://github.com/juliosueiras/terraform-lsp) (Language Server Protocol for Terraform)
*   [Vim-Terraform-Completion (⭐338)](https://github.com/juliosueiras/vim-terraform-completion)
*   [Vim-Terraform (⭐1.1k)](https://github.com/hashivim/vim-terraform)