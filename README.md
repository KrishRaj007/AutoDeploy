# AutoDeploy

**Open-source application deployment, self-hosted PaaS, and infrastructure management platform built in Go.**

Deploy, host, monitor, and manage Dockerized applications, databases, domains, and multi-server infrastructure from one lightweight control plane - whether your servers run in the cloud, on a VPS, or in a homelab at home.

> Built and maintained by **eOzka** under the **Apache License 2.0** (DCO required). No paid feature gates. No mandatory cloud lock-in.

---

## Why AutoDeploy?

Most teams and self-hosters glue together separate tools for Git webhooks, Docker builds, reverse proxies, SSL certificates, database backups, logs, and server monitoring. AutoDeploy brings these workflows into a single **modular monolith** written in Go with an embedded React + Vite dashboard.

```mermaid
flowchart LR
    Dev["Developer / Git Push"] --> CP["AutoDeploy Control Plane (Go)"]
    CP --> DB[("SQLite / PostgreSQL")]
    CP --> Build["BuildKit Isolated Runner"]
    Build --> Stage["Staged Container"]
    Stage --> Probe{"Readiness Probe"}
    Probe -- "Pass" --> Live["Active Release + SSL / Tunnel"]
    Probe -- "Fail" --> Rollback["Auto-Rollback to Previous Release"]
```

### Core Capabilities

- **Readiness-Gated Zero-Downtime Deploys:** New releases only receive traffic after HTTP, TCP, or command readiness probes pass. The previous healthy release stays preserved for instant automatic or manual rollback.
- **Lightweight by Design:** Single Go binary with embedded React + Vite UI and SQLite by default (PostgreSQL for scale-out). Targets a minimal idle footprint suitable for small VPS nodes, mini PCs, and home servers.
- **SSH-First, Agent-Optional:** Onboard Linux servers over SSH with strict host-key verification and durable server-side execution that survives disconnects. Add the optional Go agent later for live streaming and NAT traversal.
- **Homelab & NAT Ready:** Optional Cloudflare Tunnel integration for zero-config ingress behind home NAT, plus one-click templates for PostgreSQL, Redis, Ollama, n8n, Jellyfin, Home Assistant, and Qdrant.
- **Native Observability:** Built-in structured JSON logs with secret redaction, deployment history, health checks, and error tracking without requiring an external logging stack.
- **AI-Native via Built-In MCP Server:** Inspect app status, logs, and health from compatible AI coding tools using the same RBAC model (read-only by default, scoped writes with audit trails).

---

## Architecture Overview

AutoDeploy starts as a **modular monolith** with strict internal package boundaries so contributors can understand, test, and extend individual modules without distributed-system overhead.

| Layer | Responsibilities | Proposed Stack |
| :--- | :--- | :--- |
| **Platform Foundation** | Auth, RBAC, config, DB migrations, audit logs | Go, SQLite / PostgreSQL |
| **Core Application** | App lifecycle, BuildKit builds, durable runner, rollback | Go, Docker, BuildKit |
| **Infrastructure** | SSH onboarding, multi-server inventory, proxy, SSL, tunnels | Go SSH, optional Go agent |
| **Developer Interface** | Web dashboard, CLI, versioned REST API, MCP server | React + Vite (embedded), OpenAPI |
| **Extension Layer** | Provider SDK, DNS/storage adapters, plugins, templates | Standardized Go interfaces |

---

## Roadmap & Milestones

AutoDeploy is developed in 8 capability-based phases (2026 - 2029):

1. **Phase 0 - Project Foundation & Architecture:** PDD v3.1, system architecture, ADRs, security threat model, CI, governance, GitHub Pages site.
2. **Phase 1 - Core Deployment Engine:** Go control plane, SQLite/Postgres, SSH onboarding, isolated BuildKit builds, durable runner, readiness probes, auto-rollback.
3. **Phase 2 - Dashboard, Domains & Community:** Embedded React UI, auth/RBAC, GitHub webhooks, reverse proxy, auto SSL, Cloudflare Tunnel, structured logs, public review site.
4. **Phase 3 - Developer Tooling & CI/CD:** Versioned REST API, `autodeploy` CLI, GitLab/Bitbucket, multi-stage pipelines, PR previews, MCP server, build adapters.
5. **Phase 4 - Multi-Server Infrastructure:** Multi-server inventory, app-to-server mapping, resource metrics, optional Go agent, NAT traversal, Provider SDK.
6. **Phase 5 - Database, Storage & Backups:** PostgreSQL/MySQL/Redis provisioning, persistent volumes, S3 backups, snapshots, DB sleep/wake, preview DBs, DNS automation, homelab templates.
7. **Phase 6 - Automation & Orchestration:** Event-driven workflows, blue-green & canary deploys, auto-recovery, resource-aware scheduling, clusters, optional Kubernetes adapter.
8. **Phase 7 - Observability, Ecosystem & Maturity:** Native error tracking, request inspection, OpenTelemetry tracing, SSO/SAML, vuln scanning, Plugin SDK, GSoC 2029 readiness.

---

## Documentation

- **Product:** [Master PDD v3.1](docs/product/PDD.md) | [Feature-to-Roadmap Map](docs/product/FEATURE_ROADMAP_MAP.md) | [Milestones & Releases](docs/product/MILESTONES_AND_RELEASES.md) | [Issues & PRs](docs/product/ISSUES_AND_PRS.md)
- **Architecture:** `docs/architecture/` (System design, module contracts, data flows, ADRs)
- **Security:** `SECURITY.md` and `docs/security/` (STRIDE threat model, build isolation, RBAC)
- **Community:** `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, and `docs/community/GSoC.md`

---

## Contributing & Open-Source Governance

We welcome external contributors, homelabbers, and maintainers!

- **License:** [Apache License 2.0](LICENSE)
- **Contribution Sign-Off:** All commits must include a Developer Certificate of Origin (`git commit -s`).
- **Find an Issue:** Look for issues tagged `good first issue` or `help wanted` in [Issues & PRs](docs/product/ISSUES_AND_PRS.md).
- **Security Reports:** Please report vulnerabilities privately per `SECURITY.md`.

---

## GitHub Repository Metadata (About & SEO)

Use these settings in GitHub Repository Settings -> About to maximize discoverability:

- **Description:** `Open-source self-hosted PaaS and infrastructure platform in Go. Deploy Docker apps, databases, domains, SSL, and homelab servers with zero-downtime rollback and MCP.`
- **Website:** `https://eozka.github.io/autodeploy` (or custom domain)
- **Topics (20 max):**
  `autodeploy`, `self-hosted`, `paas`, `deployment`, `devops`, `docker`, `buildkit`, `golang`, `react`, `homelab`, `infrastructure`, `cicd`, `zero-downtime`, `rollback`, `sqlite`, `postgresql`, `cloudflare-tunnel`, `mcp-server`, `open-source`, `eozka`
