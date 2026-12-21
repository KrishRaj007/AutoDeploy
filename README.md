# AutoDeploy

<p align="center">
  <strong>Open-Source Application Deployment & Infrastructure Management Platform</strong><br />
  <em>Deploy, host, monitor, and manage Dockerized applications, databases, domains, SSL, and multi-server homelab or cloud infrastructure from one lightweight Go control plane.</em>
</p>

<p align="center">
  <a href="https://opensource.org/licenses/Apache-2.0"><img src="https://img.shields.io/badge/License-Apache%202.0-blue.svg?style=flat-square" alt="License: Apache 2.0" /></a>
  <a href="https://go.dev/"><img src="https://img.shields.io/badge/Go-1.23+-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go 1.23+" /></a>
  <a href="https://react.dev/"><img src="https://img.shields.io/badge/React-Vite%20Embedded-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React + Vite" /></a>
  <a href="https://www.sqlite.org/"><img src="https://img.shields.io/badge/Persistence-SQLite%20%7C%20PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white" alt="SQLite and PostgreSQL" /></a>
  <a href="https://www.docker.com/"><img src="https://img.shields.io/badge/Runtime-Docker%20%2B%20BuildKit-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker + BuildKit" /></a>
  <a href="https://github.com/eOzkahq/AutoDeploy/blob/main/.github/PULL_REQUEST_TEMPLATE.md"><img src="https://img.shields.io/badge/DCO-Required-lightgrey.svg?style=flat-square" alt="DCO Required" /></a>
  <a href="https://github.com/eOzkahq/AutoDeploy/issues"><img src="https://img.shields.io/badge/PRs-Welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
</p>

<p align="center">
  <a href="#why-autodeploy">Why AutoDeploy</a> |
  <a href="#architecture-overview">Architecture</a> |
  <a href="#8-phase-engineering-roadmap-350-specifications">Roadmap (350 Issues)</a> |
  <a href="docs/product/FEATURE_ROADMAP_MAP.md">Feature Matrix</a> |
  <a href="docs/product/MILESTONES_AND_RELEASES.md">Milestones & Releases</a> |
  <a href="docs/product/ISSUES_AND_PRS.md">Issue & PR Backlog</a>
</p>

---

## GitHub Discoverability & Topics

`autodeploy` | `self-hosted` | `paas` | `deployment` | `devops` | `docker` | `buildkit` | `golang` | `react` | `homelab` | `infrastructure` | `cicd` | `zero-downtime` | `rollback` | `sqlite` | `postgresql` | `cloudflare-tunnel` | `mcp-server` | `open-source` | `eozka`

---

## Why AutoDeploy?

Deploying and operating applications still forces developers to stitch together separate tools for Git webhooks, Docker builds, reverse proxies, SSL certificates, database backups, logs, and server monitoring. AutoDeploy unifies these workflows into a single **Go modular monolith** with an embedded **React + Vite** dashboard - built for VPS hosts, cloud VMs, mini PCs, and home servers alike.

```
+--------------+   Git Webhook   +--------------------+   BuildKit    +-------------------+
|  GitHub /    | --------------> |  Control Plane     | ------------> |  Isolated Build   |
|  GitLab / BB |                 |  (Go Monolith)     |               |  Workspace        |
+--------------+                 +---------+----------+               +---------+---------+
                                           |                                    |
                                  SQLite / |                                    v
                                PostgreSQL |                          +-------------------+
                                           v                          |  Staged Container |
+--------------+   HTTPS / Tunnel +--------------------+  Readiness   +---------+---------+
|  Users /     | <-------------- |  Reverse Proxy /   | <----------------------+
|  AI (MCP)    |                 |  CF Tunnel + SSL   |   Pass -> Activate | Fail -> Auto-Rollback
+--------------+                 +--------------------+
```

### Core Differentiators

- **Readiness-Gated Zero-Downtime Deploys:** Traffic never switches to a new release until HTTP, TCP, or command readiness probes pass. Healthy previous releases stay preserved for instant automatic or manual rollback.
- **Minimal Footprint Architecture:** Single Go binary with embedded React + Vite static assets and SQLite (WAL mode) by default, scaling out to PostgreSQL when needed. Engineered for constrained homelab and small VPS hardware.
- **SSH-First, Agent-Optional:** Onboard Linux servers over SSH with strict host-key pinning and detached server-side execution that survives disconnects. Add the optional Go agent later for live streaming and NAT traversal.
- **Homelab & NAT Ready:** Optional Cloudflare Tunnel adapter for zero-config ingress behind home NAT, plus one-click templates for PostgreSQL, Redis, MinIO, Ollama, Qdrant, n8n, Jellyfin, and Home Assistant.
- **Native Structured Logging & Observability:** Built-in JSON log ingestion with secret redaction, search, retention/rotation, health checks, and native error tracking.
- **AI-Native via Built-In MCP Server:** Inspect apps, servers, health, and redacted logs from compatible AI tools using the same RBAC model (read-only by default, scoped writes with audit trails).

---

## Architecture Overview

AutoDeploy uses a **5-layer modular monolith** with strict internal package boundaries so external contributors can understand, test, and extend individual modules cleanly.

```mermaid
flowchart TB
    DX["Developer Interface: Embedded React UI | CLI | /api/v1 REST | MCP Server"] --> Core["Core App: Lifecycle | Deployer | Pipeline | Workflow"]
    Core --> Infra["Infrastructure: SSH | Go Agent | Proxy | SSL | Tunnels | DNS"]
    Core --> Found["Platform Foundation: Auth | RBAC | Vault | SQLite/Postgres | Audit"]
    Ext["Extension Layer: Provider SDK | Plugin SDK | Service Templates"] --> Core
    Ext --> Infra
```

| Layer | Responsibilities | Proposed Stack |
| :--- | :--- | :--- |
| **Platform Foundation** | Auth, RBAC, config, AES-256-GCM vault, dual-DB migrations, audit logs | Go, SQLite / PostgreSQL |
| **Core Application** | App lifecycle, BuildKit builds, durable runner, readiness, rollback | Go, Docker, BuildKit |
| **Infrastructure** | SSH onboarding, multi-server inventory, proxy, SSL, tunnels, DNS | Go SSH, optional Go agent |
| **Developer Interface** | Embedded dashboard, CLI, versioned REST API, OpenAPI, MCP server | React + Vite (`embed.FS`) |
| **Extension Layer** | Provider SDK, Plugin SDK, notification/storage adapters, templates | Versioned Go interfaces |

---

## 8-Phase Engineering Roadmap (350 Specifications)

```mermaid
flowchart LR
    P0["P0: Foundation (38)"] --> P1["P1: Core Engine (42)"]
    P1 --> P2["P2: Hosting & UI (54)"]
    P2 --> P3["P3: CI/CD, CLI & MCP (46)"]
    P3 --> P4["P4: Multi-Server (36)"]
    P4 --> P5["P5: DBs & Backups (48)"]
    P5 --> P6["P6: Orchestration (36)"]
    P6 --> P7["P7: Maturity & GSoC (50)"]
```

| Phase | Milestone | Focus | Pairs |
| :--- | :--- | :--- | :---: |
| **Phase 0** | Project Foundation & Architecture | PDD v3.1, architecture, 5 ADRs, STRIDE threat model, CI, governance, GitHub Pages | [38](docs/product/issues/phase-0.md) |
| **Phase 1** | Core Deployment Engine | Go monolith, SQLite/Postgres, SSH, BuildKit isolation, durable runner, readiness, rollback | [42](docs/product/issues/phase-1.md) |
| **Phase 2** | Dashboard, Domains & Community | Embedded UI, Argon2id auth/RBAC, GitHub webhooks, proxy, SSL, Tunnel, logs, review site | [54](docs/product/issues/phase-2.md) |
| **Phase 3** | Developer Tooling & CI/CD | `/api/v1` + OpenAPI, CLI, GitLab/Bitbucket, pipelines, cache, PR previews, MCP, detectors | [46](docs/product/issues/phase-3.md) |
| **Phase 4** | Multi-Server Infrastructure | Server groups/tags, metrics, optional Go agent (mTLS), live log stream, NAT, Provider SDK | [36](docs/product/issues/phase-4.md) |
| **Phase 5** | Database, Storage & Backups | Postgres/MySQL/Redis, volumes, S3 backups, snapshots, sleep/wake, preview DBs, homelab | [48](docs/product/issues/phase-5.md) |
| **Phase 6** | Automation & Orchestration | Event bus, workflows, blue-green, canary, auto-recovery, scheduler, scaling, clusters, K8s | [36](docs/product/issues/phase-6.md) |
| **Phase 7** | Observability, Ecosystem & Maturity | Error tracking, PII-redacted inspection, OTel, SSO, CVE scan, Plugin SDK, GSoC 2029, v1.0.0 | [50](docs/product/issues/phase-7.md) |

---

## Documentation & Governance

- **Product & Planning:** [Feature-to-Roadmap Matrix](docs/product/FEATURE_ROADMAP_MAP.md) | [Milestones & Release Notes](docs/product/MILESTONES_AND_RELEASES.md) | [350 Issue & PR Pairs](docs/product/ISSUES_AND_PRS.md)
- **License:** Apache License 2.0 (free self-hosting, no artificial feature gates)
- **Contributions:** Developer Certificate of Origin (`git commit -s`) required on all commits
- **Code Owners:** `@anveshna25`, `@Inkesk-Dozing`, `@Kush05Bhardwaj` (`.github/CODEOWNERS`)
