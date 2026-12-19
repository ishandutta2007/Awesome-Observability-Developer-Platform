# Awesome-Observability-Developer-Platform

# Top Observability Developer Platform Ecosystem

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

## SaaS/Hosted Platforms

- **[Datadog Internal Developer Portal (IDP)](https://www.datadoghq.com/product/internal-developer-portal/)**  
  **First developer portal built on live observability data**—launched June 2025 . **Software Catalog**: live system of record showing what software is running, who is responsible, and how it is performing—**automatically synced to live telemetry** collected in Datadog . **Self-Service Actions**: pre-built, pre-approved templates powered by App Builder and Workflow Automation for scaffolding services, provisioning infrastructure, or triggering remediation . **Scorecards**: out-of-the-box and custom pass/fail rules tracking reliability, security, observability, and cost standards . **Engineering Reports**: visibility into reliability, delivery performance, and compliance with personalized views for developers, team leads, and executives . **Incident response**: live engineering knowledge base brought into every incident—on-call engineers can query service owners, recent changes, and critical information hands-free via Voice Interface . **Best for**: Datadog customers wanting a catalog that reflects actual production state, not stale metadata.

- **[Dynatrace Developer Platform](https://www.dynatrace.com/)**  
  **Code-level observability across the SDLC**—from development through testing and into production . **Live Debugger**: capture full-stack debug data from any line of code directly from IDE or web interface; access real-time application state . **Always-on profiling**: granular memory allocations, continuous memory profiling, dynamic code execution time measurement, thread analysis . **AI-assisted delivery**: Dynatrace Intelligence delivers real-time code-level observability into developer tools and IDEs; equips AI agents with correlated runtime insight across environments . **Backstage integration**: Dynatrace plugins for Backstage display service-related problems, synthetic results, Kubernetes insights, and multi-environment support in software components . **Best for**: Dynatrace customers wanting code-level debugging and profiling integrated with their developer workflows.

- **[New Relic Ground Truth](https://newrelic.com/)**  
  **Telemetry, logs, traces, deployments, and alerts exposed through open Model Context Protocol (MCP)** so AI agents can reason about the running system the same way they reason about source code . **No custom integration work**—developers ask in plain language from their editor and context comes to them . **Natural language to NRQL**: Ground Truth automatically translates questions like "Did my last deployment cause a performance regression?" into NRQL and executes the appropriate query through MCP . **Deployment health analysis**: Claude Code can ask "How did my last deployment perform?" and receive a full report pulling metrics, logs, traces, error rates, and alert history . **Observability gap analysis**: GitHub Copilot can identify missing APM, browser monitoring, and change tracking . **Best for**: New Relic customers wanting AI agents in their IDE to access production context without manual dashboard navigation.

- **[Grafana Cloud (gcx CLI)](https://github.com/grafana/gcx)**  
  **Public preview**—brings Grafana Cloud and Grafana Assistant directly into the terminal and agentic coding environments . **Full observability lifecycle from terminal**: instrumentation (wire OpenTelemetry, validate metrics/logs/traces flowing), alerting/SLOs/synthetics (generate alert rules, define SLOs, stand up synthetic probes), frontend/application/Kubernetes onboarding . **Everything as code**: pull dashboards, alerts, SLOs, and checks as files; edit locally with agent; push back . **Agent-aware**: auto-detects when driven by Claude Code, Cursor, or similar—drops spinners, truncation, and human-friendly noise (`GCX_AGENT_MODE=true` to force) . **Best for**: teams wanting observability as code and agent-accessible Grafana Cloud primitives from the terminal.

- **[Honeycomb](https://www.honeycomb.io/)**  
  **Observability platform built for engineers and AI agents**—rich production context and fast feedback loops for high-cardinality telemetry . **Canvas**: AI-assisted copilot for automated investigations—query in natural language, explore data interactively, collaborate in shared workspace . **Honeycomb MCP**: access observability data directly from IDE . **Team Agents**: proactive SRE work beyond incident response . **Unified data model**: logs, metrics, traces stored once with high-value relationships retained; purpose-built columnar store delivers sub-second query times . **OpenTelemetry**: 40+ programming languages supported . **Best for**: teams wanting high-cardinality investigation with AI-assisted workflows and a shared Canvas workspace.

- **[Sentry](https://docs.sentry.io/)**  
  **Error monitoring and performance platform**—captures errors, logs, traces, replays, profiles, and metrics, connected through distributed tracing . **Source code repository connection** unlocks suspect commits, Seer AI debugging (root cause analysis and Autofix PR generation), stack trace links, and readable stack traces . **Features**: alerts, uptime monitors, cron monitors, tracing, session replay, profiling, application metrics, feedback widget . **MCP integration**: debugging with MCP + Cursor, creating dashboards with agents . **Best for**: developers wanting error-first observability with AI-assisted debugging and code context.

- **[Port](https://www.port.io/)**  
  **Internal developer portal** with **Context Lake** (unify data from entire engineering ecosystem), **Software Catalog** (model SDLC data), **Actions** (standardize operations), **AI Agents** (build agents with defined goals, access, and tools), **Workflow Orchestrator** (automate responses to catalog events), **Scorecards** (monitor quality, security, compliance), **Interface Designer** (custom stakeholder views), and granular **Access Controls** . **Open-source foundation**: Ocean framework for integrations; custom integration provides no-code interface for connecting any tool . **Best for**: platform engineers wanting a customizable IDP with AI agent support and no-code integration building.

- **[Cortex](https://www.cortex.io/)**  
  **Engineering Operations Platform**—evolved from internal developer portal to end-to-end platform orchestrating workflows, enforcing standards, and providing engineering leader data . **H&R Block case study**: removed manual reporting effort of seven Program Managers; centralized service data as single source of truth; codified governance and compliance in Cortex for continuous background enforcement; dramatically reduced MTTR—non-critical incidents resolved in hours instead of days . **Best for**: organizations wanting to automate governance and compliance workflows across a software catalog.

- **[OpsLevel](https://www.opslevel.com/)**  
  **Internal developer portal** with service catalog, scorecards, and ownership tracking. **Best for**: teams wanting catalog and maturity tracking with a focus on service ownership.

## Open-Source GitHub Projects

- **[Backstage](https://github.com/backstage/backstage)**  
  **Open-source developer portal framework** (Apache 2.0) with a **Software Catalog** modeling entities, kinds, relations, specs, types, and annotations . **Catalog graph**: nodes are entities, edges are relations—ownership, dependency mapping, API exposure . **Plugin architecture**: extensive auth and catalog backend modules; Plugin Marketplace for discovery . **Human-governed metadata**: catalog-info YAML files managed by teams—GitOps approach recommended . **Best for**: platform teams wanting a modular, extensible developer portal with a large open-source plugin ecosystem.

- **[OpenChoreo](https://github.com/openchoreo/openchoreo)**  
  **CNCF Sandbox project**—modular, open-source **Internal Developer Platform for Kubernetes** . **Observability as a core pillar**: observability plane collects logs, metrics, traces, and events; **Observer** follows hexagonal architecture with inbound APIs (portal, CLI, agents) and adapter APIs for storage backends (OpenSearch, OpenObserve, AWS X-Ray, Azure Application Insights, Google Cloud Trace) . **OpenTelemetry Collector** powers distributed tracing—tail sampling, label enrichment mapping spans back to project/component/environment . **Experience plane**: Backstage-based portal, CLI, IDE integrations, and **MCP servers** for AI agents . **Best for**: teams wanting an open-source IDP with observability built in and pluggable backends.

- **[Perses](https://github.com/perses/perses)**  
  **CNCF sandbox dashboard tool** (Apache 2.0)—displays Prometheus metrics, Tempo traces, Loki logs, and Pyroscope profiling in one place . **Open specification for dashboards**: initiative to define standardized dashboard specification for interoperability . **Integrability**: npm packages to embed panels and dashboards into your own UIs . **Extensibility**: multiple plugin kinds . **GitOps-friendly**: SDKs (Golang, Cuelang), CI/CD libraries, static validation, native CLI—Dashboard-as-Code . **Kubernetes-native**: dashboard definitions deployable into application namespaces via CRDs . **Best for**: teams wanting a GitOps-friendly, embeddable dashboard tool with an open specification.

### Additional Strong Open-Source Options

- **Backstage Dynatrace Plugin** — integrates Dynatrace observability and security data into Backstage software components with smart deep links . **Best for**: Backstage users wanting live Dynatrace data in their catalog.
- **OpenTelemetry Collector** — vendor-neutral telemetry pipeline underlying OpenChoreo's observability plane and many commercial platforms . **Best for**: instrumentation and collection layer for any observability stack.

**Frameworks for building custom systems**: For a **modular developer portal with a software catalog**, **Backstage** is the established open-source framework with extensive plugin modules . For an **IDP with observability built in as a core pillar**, **OpenChoreo** provides an observability plane with OpenTelemetry Collector, pluggable storage backends, and MCP servers for AI agents . For **GitOps-friendly dashboards with an open specification**, **Perses** supports Dashboard-as-Code with SDKs and Kubernetes-native CRDs . For **live telemetry context in a catalog**, **Datadog IDP** automatically syncs the software catalog to live APM data—a capability no open-source project replicates out of the box . For **AI-agent access to production context**, **New Relic Ground Truth** exposes telemetry through MCP , and **Grafana's gcx CLI** brings observability primitives to the terminal for agents .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Developer portals vs. observability platforms are distinct**: Backstage, Port, and Cortex are **developer portals**—they organize services, ownership, and workflows . Datadog IDP and Dynatrace Developer Platform are **observability platforms with portal capabilities**—they add live telemetry context to the catalog . New Relic Ground Truth and Grafana gcx are **agent-access layers**—they expose production context to AI agents through MCP or CLI . These solve different problems and are often combined.
- **Datadog IDP's live catalog sync is a differentiator**: Unlike static portals relying on manual upkeep, Datadog IDP **automatically maps services and dependencies** and brings real-time performance, ownership, and engineering knowledge together . Open-source Backstage requires catalog-info YAML files managed by teams .
- **New Relic Ground Truth is MCP-based**: It exposes telemetry through the open Model Context Protocol—no custom integration work required for supported AI agents . The MCP server translates natural language into NRQL and executes queries .
- **Grafana gcx is in public preview**: The CLI is a public preview—evaluate maturity and feature stability before relying on it for production workflows . It auto-detects agent mode and drops human-friendly output .
- **OpenChoreo is a CNCF Sandbox project**: It is a modular IDP for Kubernetes with observability as a core pillar—but it is still a sandbox project, not a fully mature platform. Evaluate against your production requirements.

---

**Made for platform engineers, developers, and architects evaluating observability developer platforms and internal developer portal infrastructure.**  
Let's make developer platform choices more open, telemetry-aware, and honestly scoped.
