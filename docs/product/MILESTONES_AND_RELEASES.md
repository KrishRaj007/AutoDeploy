# AutoDeploy - Milestones & Release Plan

**Organization:** eOzka  
**Product:** AutoDeploy  
**Versioning:** Semantic Versioning (`vMAJOR.MINOR.PATCH`)  
**Changelog Standard:** Keep a Changelog  

This document defines the 8 GitHub Milestones, their exit criteria, `gh` CLI creation commands, and planned release notes from `v0.1.0-alpha` through `v1.0.0`.

---

## 1. GitHub Milestones

| Milestone | Title | Target Window | Exit Criteria |
| :--- | :--- | :--- | :--- |
| **M0** | `Phase 0: Project Foundation & Architecture` | Dec 2026 - Mar 2027 | PDD v3.1, architecture, ADRs, security model, CI, governance, and initial GitHub Pages site merged. |
| **M1** | `Phase 1: Core Deployment Engine` | Apr 2027 - Jun 2027 | Repeatable local/SSH deployment with isolated BuildKit builds, readiness gating, durable runner, and verified rollback. |
| **M2** | `Phase 2: Dashboard, Domains & Community` | Jul 2027 - Sep 2027 | Embedded React UI, auth/RBAC, GitHub webhooks, reverse proxy, auto SSL, Cloudflare Tunnel, structured logs, public review site. |
| **M3** | `Phase 3: Developer Tooling & CI/CD` | Oct 2027 - Dec 2027 | Versioned REST API + OpenAPI, `autodeploy` CLI, GitLab/Bitbucket, pipelines, PR previews, MCP server, build adapters. |
| **M4** | `Phase 4: Multi-Server Infrastructure` | Jan 2028 - Apr 2028 | Multi-server inventory, remote deploys, resource metrics, optional Go agent, NAT traversal, Provider SDK. |
| **M5** | `Phase 5: Database, Storage & Backups` | May 2028 - Aug 2028 | Postgres/MySQL/Redis provisioning, volumes, S3 backups, snapshots, sleep/wake, preview DBs, DNS automation, homelab templates. |
| **M6** | `Phase 6: Automation & Orchestration` | Sep 2028 - Dec 2028 | Workflow engine, blue-green & canary rollouts, auto-recovery, resource scheduling, cluster foundations, optional K8s adapter. |
| **M7** | `Phase 7: Observability, Ecosystem & Maturity` | Jan 2029 - Mar 2029 | Error tracking, request inspection, OpenTelemetry, SSO/SAML, vuln scanning, Plugin SDK, GSoC 2029 readiness package. |

### Automated Milestone Creation (`gh` CLI)

```bash
gh api repos/{owner}/{repo}/milestones -f title="Phase 0: Project Foundation & Architecture" -f state="open" -f due_on="2027-03-31T23:59:59Z" -f description="Establish PDD v3.1, system architecture, ADRs, security threat model, CI workflows, Apache 2.0 + DCO governance, and initial GitHub Pages site."
gh api repos/{owner}/{repo}/milestones -f title="Phase 1: Core Deployment Engine" -f state="open" -f due_on="2027-06-30T23:59:59Z" -f description="Core Go control plane, SQLite/PostgreSQL persistence, SSH onboarding, isolated BuildKit builds, durable runner, readiness probes, and automatic rollback."
gh api repos/{owner}/{repo}/milestones -f title="Phase 2: Dashboard, Domains & Community" -f state="open" -f due_on="2027-09-30T23:59:59Z" -f description="Embedded React + Vite dashboard, auth/RBAC, GitHub webhooks, reverse proxy, auto SSL, Cloudflare Tunnel, structured logs, and public review website."
gh api repos/{owner}/{repo}/milestones -f title="Phase 3: Developer Tooling & CI/CD" -f state="open" -f due_on="2027-12-31T23:59:59Z" -f description="Versioned REST API, autodeploy CLI, GitLab/Bitbucket, multi-stage pipelines, build cache, PR previews, MCP server, and build adapters."
gh api repos/{owner}/{repo}/milestones -f title="Phase 4: Multi-Server Infrastructure" -f state="open" -f due_on="2028-04-30T23:59:59Z" -f description="Multi-server inventory, remote deploys, server metrics, optional lightweight Go agent, NAT traversal, and Infrastructure Provider SDK."
gh api repos/{owner}/{repo}/milestones -f title="Phase 5: Database, Storage & Backups" -f state="open" -f due_on="2028-08-31T23:59:59Z" -f description="PostgreSQL/MySQL/Redis provisioning, persistent volumes, scheduled/S3 backups, snapshots, DB sleep/wake, preview DBs, DNS automation, and homelab templates."
gh api repos/{owner}/{repo}/milestones -f title="Phase 6: Automation & Orchestration" -f state="open" -f due_on="2028-12-31T23:59:59Z" -f description="Event-driven workflows, blue-green & canary rollouts, auto-recovery, resource scheduling, cluster foundations, and optional Kubernetes adapter."
gh api repos/{owner}/{repo}/milestones -f title="Phase 7: Observability, Ecosystem & Maturity" -f state="open" -f due_on="2029-03-31T23:59:59Z" -f description="Error tracking, request inspection, OpenTelemetry, SSO/SAML, image/dependency scanning, Plugin SDK, and GSoC 2029 readiness."
```

---

## 2. Planned Release Notes

### Release `v0.1.0-foundation` (Phase 0 Complete)
**Summary:** Engineering, governance, and architecture baseline for AutoDeploy.

#### Highlights
- Published Master PDD v3.1, product vision, non-goals, and complete feature-to-roadmap map.
- Established Apache License 2.0, DCO sign-off (`git commit -s`), `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, and `SECURITY.md`.
- Recorded core Architecture Decision Records (Go modular monolith, embedded React + Vite, SQLite + PostgreSQL, SSH-first, Docker BuildKit).
- Configured GitHub Actions CI for DCO verification and documentation linting.
- Launched initial public GitHub Pages site.

---

### Release `v0.2.0-alpha` (Phase 1 Complete - Core Deployment Engine)
**Summary:** First working AutoDeploy engine capable of building and deploying Dockerized apps to Linux servers over SSH with readiness-gated rollback.

#### Added
- Go modular monolith control plane (`autodeploy`) with typed configuration and secret-redacting JSON logger.
- Dual-engine persistence supporting SQLite (WAL mode) and PostgreSQL with versioned migrations.
- SSH server onboarding with strict host-key verification and capability probing (OS, arch, Docker, BuildKit, disk).
- Isolated Docker BuildKit image builder with CPU/RAM/disk limits, timeouts, and cleanup.
- Durable server-side deployment runner with state reconciliation across SSH disconnects.
- HTTP, TCP, and command readiness probes with automatic and manual rollback to preserved releases.
- Minimal Linux installer and published idle resource benchmark report.

#### Upgrade / Compatibility Notes
- Requires Linux target nodes with Docker and BuildKit enabled.

---

### Release `v0.3.0-beta` (Phase 2 Complete - Self-Hosted Hosting Platform)
**Summary:** Usable self-hosted application platform with embedded web UI, domains, SSL, GitHub auto-deploy, and public community review site.

#### Added
- Embedded React + Vite web dashboard served directly from the Go binary.
- Local user authentication, sessions, RBAC (Admin, Operator, Viewer), and encrypted environment/secret management.
- GitHub App/OAuth integration and signed webhook auto-redeployments.
- Automated reverse proxy routing, TLS certificate provisioning/renewal, and optional Cloudflare Tunnel ingress.
- Native persistent structured JSON logging with search, filtering, retention, and rotation.
- Initial one-click service templates and expanded public review/feedback website.

---

### Release `v0.4.0-beta` (Phase 3 Complete - CI/CD, CLI & MCP)
**Summary:** Programmatic automation via REST API, CLI, multi-provider CI/CD, PR previews, and AI-native MCP integration.

#### Added
- Versioned `/api/v1` REST API with OpenAPI 3.1 docs.
- `autodeploy` CLI with `login`, `deploy`, `logs`, `status`, and `rollback`.
- GitLab and Bitbucket integrations, multi-stage pipelines, build caching, artifacts, and PR preview environments.
- Built-in MCP server (read-only by default, scoped write tools with audit logging).
- Runtime auto-detection and pluggable build adapter foundation.

---

### Release `v0.5.0-beta` (Phase 4 Complete - Multi-Server Infrastructure)
**Summary:** Centralized management across multiple cloud, VPS, and homelab servers.

#### Added
- Multi-server inventory, grouping, and application-to-server mapping.
- Optional lightweight Go agent with persistent live log streaming and outbound NAT traversal.
- Server CPU, RAM, disk, and network resource monitoring.
- Standardized Infrastructure Provider SDK and first reference provider adapter.

---

### Release `v0.6.0-rc1` (Phase 5 Complete - Databases, Storage & Homelab)
**Summary:** Integrated database lifecycle, backups, DNS automation, and homelab templates.

#### Added
- Provisioning and credential management for PostgreSQL, MySQL, and Redis.
- Persistent volumes, scheduled backups, retention policies, and S3-compatible off-site storage.
- Database snapshots, cloning, sleep/wake schedules, and PR preview databases.
- Automated DNS record adapters and homelab templates (Ollama, n8n, Jellyfin, Home Assistant, Qdrant).

---

### Release `v0.7.0-rc2` (Phase 6 Complete - Advanced Orchestration)
**Summary:** Progressive delivery, workflow automation, and cluster foundations.

#### Added
- Event-driven and scheduled workflow automation engine.
- Blue-green and canary deployment strategies with progressive traffic switching.
- Automated recovery policies, resource-aware scheduling, and scaling foundations.
- Database branching (where supported), cluster foundations, and optional Kubernetes adapter.

---

### Release `v1.0.0` (Phase 7 Complete - Production Maturity & Ecosystem)
**Summary:** Production-ready open-source release with full observability, security scanning, Plugin SDK, and GSoC 2029 readiness.

#### Added
- Native error tracking, request inspection (with PII redaction), OpenTelemetry tracing, and alerting.
- SSO/SAML foundations, container/dependency vulnerability scanning, compliance audit export, and backup validation.
- Public Plugin SDK, permission sandbox, and extension developer documentation.
- Published GSoC Project Ideas catalogue and maintainer onboarding package.
