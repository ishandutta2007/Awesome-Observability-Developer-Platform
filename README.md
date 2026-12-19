<p align="center">
  <img src="assets/banner.svg" alt="Awesome Observability Developer Platform Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔭 Awesome-Observability-Developer-Platform

## 🚀 Top Observability Developer Platform Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Internal Developer Portals, Live Telemetry Context & Self-Hosted IDP Platforms*  

**Last updated: March 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Observability Developer Platforms**. These tools combine software catalogs with live production telemetry—so developers and AI agents can see not just what services exist and who owns them, but how they are actually behaving right now—without switching between a portal, a dashboard, and a query editor.



**Examples** include Datadog Internal Developer Portal, Dynatrace Developer Platform, New Relic Ground Truth, Grafana Cloud (gcx), Honeycomb, Sentry, Backstage, Port, Cortex, OpsLevel, and their open-source equivalents (the category leaders and notable projects).



**Open-source emphasis**: This category has a **strong open-source presence at the IDP framework and dashboard layers**, though the commercial platforms differentiate on **live telemetry integration** and **AI-agent context**. **Backstage** is the established open-source developer portal framework with a software catalog and plugin ecosystem . **OpenChoreo** (CNCF Sandbox) is a modular Internal Developer Platform that treats observability as a core pillar—with an observability plane powered by OpenTelemetry Collector, a Backstage-based portal, and an MCP server for AI agents . **Perses** is a CNCF sandbox dashboard tool with an open specification and GitOps-friendly dashboard-as-code . **Port** and **Cortex** are commercial IDPs with open-source foundations and integration frameworks. The gap versus SaaS is **live telemetry context built into the catalog**—Datadog IDP automatically maps services to live APM data, New Relic Ground Truth exposes production context through MCP, and Grafana's gcx CLI brings observability into the terminal for agents .



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saas-hosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global observability and internal developer portal (IDP) ecosystem represents a **$20B+ combined market** growing rapidly as platform engineering and AI-assisted operations converge. While the **observability layer** is moderately consolidating around major suites (Datadog, Dynatrace, New Relic), the **developer portal & agent-context layer** remains **highly fragmented**, with open-source frameworks (Backstage, OpenChoreo) and specialized SaaS portals (Port, Cortex, OpsLevel) competing to become the primary control plane.

## ☁️ SaaS/Hosted Platforms

| Platform | Key Focus & Best For | Pricing (Starting Tier) | Free Tier / Trial Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Datadog Internal Developer Portal (IDP)](https://www.datadoghq.com/product/internal-developer-portal/)** | **First developer portal built on live observability data.** Software Catalog synced to live telemetry, Self-Service Actions, Scorecards, Engineering Reports, and incident Voice Interface. **Best for:** Datadog customers wanting a catalog reflecting actual production state. | Infrastructure starts at **$15/host/month** (billed annually); APM starts at **$31/host/month**. | **Free forever:** up to 5 hosts, core dashboards, 1-day metric retention. **Free trial:** 14-day full-suite trial. | **~$60B–$67B** market cap (~$4.3B TTM revenue) |
| **[Dynatrace Developer Platform](https://www.dynatrace.com/)** | **Code-level observability across the SDLC.** Live Debugger, always-on profiling, Dynatrace Intelligence for AI-assisted delivery, and Backstage plugins. **Best for:** Dynatrace customers wanting code-level debugging and profiling in developer workflows. | Dynatrace Platform Subscription (DPS): Infrastructure **~$0.04/host-hour (~$29/host/mo)**; Full-Stack **~$0.01/GiB-hour (~$58/mo for 8 GiB host)**; Logs **~$0.20/GiB**. | **15-day free trial** (no permanent free tier), capped at **200,000 Davis Data Units (DDUs)**, ~381 1-min metrics, and limited RUM/synthetic properties. | **~$13B–$15B** market cap (~$2.18B TTM revenue) |
| **[Grafana Cloud (gcx CLI)](https://github.com/grafana/gcx)** | **Observability as code & agent-aware terminal CLI.** Full observability lifecycle from terminal, pull/edit/push dashboards, alerts, SLOs, and checks as files. **Best for:** Teams wanting observability as code and agent-accessible Grafana Cloud primitives. | **Pro plan** starts at **$19/month** base + usage (Enterprise commitments start around $25,000/year). | **Free forever:** up to 3 active users, 10,000 active metric series, 50 GB logs, 50 GB traces, 50 GB profiles, 14-day retention, 500 k6 VUh, 100k API checks. | **$9B** valuation ($600M+ ARR) |
| **[New Relic Ground Truth](https://newrelic.com/)** | **Telemetry, logs, traces, deployments, and alerts exposed via MCP.** Natural language to NRQL, deployment health analysis, and observability gap analysis in IDE. **Best for:** New Relic customers wanting AI agents in their IDE to access production context. | Usage-based beyond free tier starting at **$0.40/GB** ingested (Data Plus ~$0.60/GB). | **Free forever:** **100 GB/month** data ingest, 1 Full Platform User, and unlimited Basic Users (no credit card required). | **$6.5B** valuation (2023 take-private; ~$1B revenue) |
| **[Sentry](https://docs.sentry.io/)** | **Error monitoring and performance platform.** Captures errors, logs, traces, replays, profiles, and metrics; Seer AI debugging, Autofix PRs, and MCP integration. **Best for:** Developers wanting error-first observability with AI-assisted debugging. | **Team plan** starts at **$26/month** (billed annually; $29/mo monthly) with 50k errors/mo; **Business plan** starts at **$80/month**. | **Free forever (Developer plan):** 1 user, 5,000 errors/mo, 5M spans/mo, 50 session replays/mo, 5 GB logs/metrics, 30-day retention (no overages). | **$3B** valuation ($128M+ est. ARR) |
| **[Port](https://www.port.io/)** | **Internal developer portal & Agentic SDLC platform.** Context Lake, Software Catalog, Actions, AI Agents, Workflow Orchestrator, Scorecards, and Ocean open-source integrations. **Best for:** Platform engineers wanting a customizable IDP with AI agent support. | **Team/Basic** starts around **$30–$48/user/month** (billed annually; Enterprise ~$30k–$80k+/yr for ~100 engineers). | **Free forever** tier for small teams/evaluation with core catalog, limited users/seats, and restricted catalog entities. | **$800M** valuation (Dec 2025 Series C) |
| **[Honeycomb](https://www.honeycomb.io/)** | **High-cardinality observability for engineers and AI agents.** Canvas AI copilot, Honeycomb MCP, Team Agents, and unified columnar store. **Best for:** Teams wanting high-cardinality investigation with AI-assisted workflows. | **Pro plan** starts at **$150/month** (scales up to 750M events/mo; ~$3.00 per additional million events). | **Free forever:** up to **20 million events/month**, 100M time-series data points, unlimited team seats/queries, and BubbleUp anomaly detection. | **$480M** valuation (~$27M–$44M est. ARR) |
| **[Cortex](https://www.cortex.io/)** | **Engineering Operations Platform.** Single source of truth service catalog, automated governance/compliance, scorecards, and workflows. **Best for:** Organizations automating governance and compliance across a software catalog. | Per-seat annual contract; median ACV is **~$90,500/year** (custom quote). | **Guided POC / Free trial** via live demo tailored to org tech stack (no self-serve free tier). | **$470M** valuation (Sep 2024 Series C) |
| **[OpsLevel](https://www.opslevel.com/)** | **Internal developer portal** with service catalog, scorecards, and ownership tracking. **Best for:** Teams wanting catalog and maturity tracking focused on service ownership. | Per-developer subscription starting around **$39/developer/month** (~$15k–$50k/yr for smaller teams; $100k–$300k+/yr enterprise). | **14- to 30-day guided POC / evaluation trial** via scheduled demo (no self-serve free tier). | **~$60M** est. valuation (Mar 2022 Series A) |



## 🔓 Open-Source GitHub Projects

- **[Backstage](https://github.com/backstage/backstage)** <a href="https://github.com/backstage/backstage/stargazers"><img src="https://img.shields.io/github/stars/backstage/backstage?style=social&color=white" alt="GitHub_Stars"/></a>  
  **Open-source developer portal framework** (Apache 2.0) with a **Software Catalog** modeling entities, kinds, relations, specs, types, and annotations. **Catalog graph**: nodes are entities, edges are relations—ownership, dependency mapping, API exposure. **Plugin architecture**: extensive auth and catalog backend modules; Plugin Marketplace for discovery. **Human-governed metadata**: `catalog-info.yaml` files managed by teams—GitOps approach recommended. **Best for**: platform teams wanting a modular, extensible developer portal with a large open-source plugin ecosystem.

- **[SigNoz](https://github.com/SigNoz/signoz)** <a href="https://github.com/SigNoz/signoz/stargazers"><img src="https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white" alt="GitHub_Stars"/></a>  
  **OpenTelemetry-native APM & observability platform** (Apache 2.0) unifying logs, metrics, and traces in a single ClickHouse-backed application. **Best for**: teams seeking an open-source, self-hosted Datadog/New Relic alternative with native OpenTelemetry support.

- **[OpenObserve](https://github.com/openobserve/openobserve)** <a href="https://github.com/openobserve/openobserve/stargazers"><img src="https://img.shields.io/github/stars/openobserve/openobserve?style=social&color=white" alt="GitHub_Stars"/></a>  
  **High-performance cloud-native observability platform** built in Rust for logs, metrics, traces, and RUM with low object-storage costs. **Best for**: teams wanting a lightweight, cost-efficient self-hosted observability backend.

- **[OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector)** <a href="https://github.com/open-telemetry/opentelemetry-collector/stargazers"><img src="https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white" alt="GitHub_Stars"/></a>  
  **Vendor-neutral telemetry pipeline** underlying OpenChoreo's observability plane and many commercial platforms. **Best for**: instrumentation and collection layer for any observability stack.

- **[HyperDX](https://github.com/hyperdxio/hyperdx)** <a href="https://github.com/hyperdxio/hyperdx/stargazers"><img src="https://img.shields.io/github/stars/hyperdxio/hyperdx?style=social&color=white" alt="GitHub_Stars"/></a>  
  **Open-source observability platform** unifying session replays, logs, traces, and metrics powered by ClickHouse. **Best for**: developer-first debugging with correlated frontend replays and backend traces.

- **[OpenChoreo](https://github.com/openchoreo/openchoreo)** <a href="https://github.com/openchoreo/openchoreo/stargazers"><img src="https://img.shields.io/github/stars/openchoreo/openchoreo?style=social&color=white" alt="GitHub_Stars"/></a>  
  **CNCF Sandbox project**—modular, open-source **Internal Developer Platform for Kubernetes**. **Observability as a core pillar**: observability plane collects logs, metrics, traces, and events; **Observer** follows hexagonal architecture with inbound APIs (portal, CLI, agents) and adapter APIs for storage backends (OpenSearch, OpenObserve, AWS X-Ray, Azure Application Insights, Google Cloud Trace). **Experience plane**: Backstage-based portal, CLI, IDE integrations, and **MCP servers** for AI agents. **Best for**: teams wanting an open-source IDP with observability built in and pluggable backends.

- **[SigLens](https://github.com/siglens/siglens)** <a href="https://github.com/siglens/siglens/stargazers"><img src="https://img.shields.io/github/stars/siglens/siglens?style=social&color=white" alt="GitHub_Stars"/></a>  
  **Ultra-efficient log management and observability database** designed as a low-cost alternative to Splunk. **Best for**: high-volume log ingestion with minimal storage overhead.

- **[Perses](https://github.com/perses/perses)** <a href="https://github.com/perses/perses/stargazers"><img src="https://img.shields.io/github/stars/perses/perses?style=social&color=white" alt="GitHub_Stars"/></a>  
  **CNCF sandbox dashboard tool** (Apache 2.0)—displays Prometheus metrics, Tempo traces, Loki logs, and Pyroscope profiling in one place. **Open specification for dashboards**: initiative to define standardized dashboard specification for interoperability. **GitOps-friendly**: SDKs (Golang, Cuelang), CI/CD libraries, static validation, native CLI—Dashboard-as-Code. **Best for**: teams wanting a GitOps-friendly, embeddable dashboard tool with an open specification.



**Frameworks for building custom systems**: For a **modular developer portal with a software catalog**, **Backstage** is the established open-source framework with extensive plugin modules . For an **IDP with observability built in as a core pillar**, **OpenChoreo** provides an observability plane with OpenTelemetry Collector, pluggable storage backends, and MCP servers for AI agents . For **GitOps-friendly dashboards with an open specification**, **Perses** supports Dashboard-as-Code with SDKs and Kubernetes-native CRDs . For **live telemetry context in a catalog**, **Datadog IDP** automatically syncs the software catalog to live APM data—a capability no open-source project replicates out of the box . For **AI-agent access to production context**, **New Relic Ground Truth** exposes telemetry through MCP , and **Grafana's gcx CLI** brings observability primitives to the terminal for agents .



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- **Developer portals vs. observability platforms are distinct**: Backstage, Port, and Cortex are **developer portals**—they organize services, ownership, and workflows . Datadog IDP and Dynatrace Developer Platform are **observability platforms with portal capabilities**—they add live telemetry context to the catalog . New Relic Ground Truth and Grafana gcx are **agent-access layers**—they expose production context to AI agents through MCP or CLI . These solve different problems and are often combined.

- **Datadog IDP's live catalog sync is a differentiator**: Unlike static portals relying on manual upkeep, Datadog IDP **automatically maps services and dependencies** and brings real-time performance, ownership, and engineering knowledge together . Open-source Backstage requires catalog-info YAML files managed by teams .

- **New Relic Ground Truth is MCP-based**: It exposes telemetry through the open Model Context Protocol—no custom integration work required for supported AI agents . The MCP server translates natural language into NRQL and executes queries .

- **Grafana gcx is in public preview**: The CLI is a public preview—evaluate maturity and feature stability before relying on it for production workflows . It auto-detects agent mode and drops human-friendly output .

- **OpenChoreo is a CNCF Sandbox project**: It is a modular IDP for Kubernetes with observability as a core pillar—but it is still a sandbox project, not a fully mature platform. Evaluate against your production requirements.



## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Observability-Developer-Platform&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Observability-Developer-Platform&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Observability-Developer-Platform&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Observability-Developer-Platform&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Observability Developer Platform**! 🙌 If you found this curated list helpful, please consider **starring ⭐**, **forking 🍴**, and **sharing 🔗** this repository with your team and community.

☕ **Buy me a coffee / Sponsor:** [GitHub Sponsors — @ishandutta2007](https://github.com/sponsors/ishandutta2007)

---

**Made for platform engineers, developers, and architects evaluating observability developer platforms and internal developer portal infrastructure.**  

Let's make developer platform choices more open, telemetry-aware, and honestly scoped.
