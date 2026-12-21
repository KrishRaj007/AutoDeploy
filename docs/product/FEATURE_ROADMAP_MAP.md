# AutoDeploy - Complete Feature-to-Roadmap Mapping

This matrix maps every functional domain, modern differentiator, homelab requirement, website capability, and governance objective from **Master PDD v3.1** to its target **Phase (0 - 7)** so you can verify 100% scope coverage.

```mermaid
flowchart TD
    P0["Phase 0: Foundation & Architecture"] --> P1["Phase 1: Core Deployment Engine"]
    P1 --> P2["Phase 2: Dashboard, Domains & Community"]
    P2 --> P3["Phase 3: Developer Tooling & CI/CD"]
    P3 --> P4["Phase 4: Multi-Server Infrastructure"]
    P4 --> P5["Phase 5: Databases, Storage & Backups"]
    P5 --> P6["Phase 6: Automation & Orchestration"]
    P6 --> P7["Phase 7: Observability, Ecosystem & Maturity"]
```

---

## 1. Core Functional Domains (PDD Section 6)

| PDD Section | Domain | Key Capabilities | Target Phase(s) | Issue File |
| :--- | :--- | :--- | :--- | :--- |
| **6.1** | **Application Management** | Registration, config validation, lifecycle (start/stop/restart/delete), env separation, resource allocation, dependency mapping, import/export | Phase 1 (core CRUD), Phase 2 (UI, envs), Phase 3 (API/CLI), Phase 6 (scaling) | `phase-1.md`, `phase-2.md`, `phase-3.md` |
| **6.2** | **Deployment Engine** | Git/Dockerfile builds, queue, durable runner, readiness probes (HTTP/TCP/cmd), release preservation, auto/manual rollback, blue-green, canary | Phase 1 (engine, readiness, rollback), Phase 2 (webhooks), Phase 6 (blue-green, canary) | `phase-1.md`, `phase-2.md`, `phase-6.md` |
| **6.3** | **Source Control & CI/CD** | GitHub, GitLab, Bitbucket, webhooks, branch/commit deploys, multi-stage pipelines, caching, artifacts, PR previews, test stage, approvals | Phase 2 (GitHub/webhooks), Phase 3 (GitLab, Bitbucket, pipelines, previews, cache) | `phase-2.md`, `phase-3.md` |
| **6.4** | **Runtime & Containers** | Docker, BuildKit, BuildKit isolation/limits, container lifecycle, image cleanup, volumes, port mapping, multi-container, K8s adapter | Phase 1 (BuildKit, lifecycle, isolation), Phase 3 (build adapters), Phase 6 (K8s) | `phase-1.md`, `phase-3.md`, `phase-6.md` |
| **6.5** | **Infrastructure & Servers** | SSH onboarding, capability probe, server inventory, CPU/RAM/disk/net metrics, multi-server mapping, optional Go agent, NAT traversal, Provider SDK | Phase 1 (SSH, probe), Phase 4 (multi-server, agent, metrics, NAT, Provider SDK) | `phase-1.md`, `phase-4.md` |
| **6.6** | **Domains, Networking & Ingress** | Custom domains, subdomains, reverse proxy, auto SSL/TLS, Cloudflare Tunnel, local DNS, private networking, load balancing, DNS automation | Phase 2 (proxy, SSL, Tunnel), Phase 5 (DNS automation), Phase 6 (advanced networking) | `phase-2.md`, `phase-5.md`, `phase-6.md` |
| **6.7** | **Database & Storage** | PostgreSQL, MySQL, Redis provisioning, credentials, persistent volumes, scheduled/S3 backups, restore, snapshots, cloning, sleep/wake, preview DBs, branching | Phase 5 (provisioning, volumes, backups, snapshots, sleep/wake, preview DBs), Phase 6 (branching) | `phase-5.md`, `phase-6.md` |
| **6.8** | **Monitoring & Observability** | Health checks, uptime, server/container metrics, native structured JSON logs, retention/rotation, alerts, native error tracking, request inspection, OTel tracing | Phase 1 (deploy logs), Phase 2 (JSON logs, health UI), Phase 4 (server metrics), Phase 7 (errors, tracing, alerts) | `phase-1.md`, `phase-2.md`, `phase-4.md`, `phase-7.md` |
| **6.9** | **Security & Access** | Auth, sessions, RBAC, team/org perms, encrypted secrets, SSH key security, build isolation, API tokens, audit logs, vuln scanning, SSO/SAML | Phase 0 (threat model), Phase 1 (SSH/build isolation), Phase 2 (auth, RBAC, secrets), Phase 3 (MCP auth), Phase 7 (SSO, scanning, audits) | `phase-0.md` .. `phase-7.md` |
| **6.10** | **Automation & Orchestration** | Scheduled jobs, event triggers, conditional workflows, retries, failure recovery, resource-aware scheduling, cross-server workflows | Phase 1 (durable runner), Phase 5 (scheduled backups), Phase 6 (workflow engine, auto-recovery, scheduler) | `phase-1.md`, `phase-5.md`, `phase-6.md` |
| **6.11** | **Developer Experience & MCP** | Web dashboard, CLI, versioned REST API, OpenAPI docs, config files, templates, built-in MCP server (read-only default, scoped writes) | Phase 2 (dashboard, templates), Phase 3 (REST API, CLI, MCP server) | `phase-2.md`, `phase-3.md` |
| **6.12** | **Plugin & Integration Ecosystem** | Standardized provider contracts, DNS/storage/notification adapters, Plugin SDK, permission sandbox, extension docs | Phase 0 (contracts), Phase 4 (Provider SDK), Phase 7 (Plugin SDK, docs) | `phase-0.md`, `phase-4.md`, `phase-7.md` |
| **6.13** | **Platform Administration** | Setup, user/project admin, system health, background jobs, platform backup/restore, migrations, upgrades, maintenance mode | Phase 1 (migrations, installer), Phase 2 (admin UI), Phase 4 (maintenance mode), Phase 7 (upgrade automation) | `phase-1.md`, `phase-2.md`, `phase-4.md`, `phase-7.md` |

---

## 2. Modern Differentiators, Homelab, Website & Governance

| PDD Section | Area | Target Phase(s) | Coverage Notes |
| :--- | :--- | :--- | :--- |
| **7.1** | **Built-in MCP Server** | Phase 0 (contract), Phase 3 (implementation) | Read-only tools first, then scoped write tools with RBAC and audit logging. |
| **7.2** | **Cloudflare Tunnel & Zero-Config Ingress** | Phase 2 | Implemented strictly as an optional provider adapter (never mandatory). |
| **7.3** | **Database Sleep/Wake & Previews** | Phase 5 | Sleep/wake schedules, snapshots, cloning, and PR preview DBs with auto-cleanup. |
| **7.4** | **Minimal Footprint & Benchmarks** | Phase 1, Phase 7 | Sub-512 MB to 1 GB idle target benchmarked in Phase 1 and optimized in Phase 7. |
| **7.5** | **Native Structured Logging** | Phase 1, Phase 2 | JSON logs, secret redaction, retention, rotation, search UI. |
| **7.6** | **Readiness-Gated Deploy & Rollback** | Phase 1 | Core foundational requirement: HTTP/TCP/cmd probes + release preservation. |
| **7.7** | **Native Error Tracking & Request Inspection** | Phase 7 | Error grouping, stack traces, and PII-redacted request inspection. |
| **7.8 & 8** | **Homelab & One-Click Templates** | Phase 1, Phase 2, Phase 4, Phase 5 | Initial infra templates in Phase 2; NAT traversal in Phase 4; Ollama/n8n/Jellyfin/Home Assistant/Qdrant in Phase 5. |
| **11 & 13** | **Open Source Governance & GSoC 2029** | Phase 0, Phase 7 | Apache 2.0, DCO, `CODEOWNERS`, `good first issue`s, GSoC project ideas & mentor prep. |
| **12** | **Public Website, Reviews & Enquiries** | Phase 0, Phase 2 | Policies + initial GitHub Pages site in Phase 0; reviews, ratings, feedback, and service enquiries in Phase 2. |
