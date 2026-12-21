# AutoDeploy - Master Issue & Pull Request Register

**Organization:** eOzka  
**Product:** AutoDeploy  
**Source Baseline:** Master PDD v3.1  
**License:** Apache License 2.0  
**Contribution Model:** Developer Certificate of Origin (DCO)  

> **GitHub-Native Numbering:** Issues and PRs do not use manual IDs. GitHub assigns `#1`, `#2`, `#3`, etc. automatically. Every PR links to its issue via `Closes #<issue>`.

---

## 1. Phase Files & Issue Counts

| Phase | Milestone | Issue + PR Pairs | File |
| :--- | :--- | :---: | :--- |
| **Phase 0** | Project Foundation & Architecture | 38 | [phase-0.md](issues/phase-0.md) |
| **Phase 1** | Core Deployment Engine | 42 | [phase-1.md](issues/phase-1.md) |
| **Phase 2** | Dashboard, Domains & Community | 54 | [phase-2.md](issues/phase-2.md) |
| **Phase 3** | Developer Tooling & CI/CD | 46 | [phase-3.md](issues/phase-3.md) |
| **Phase 4** | Multi-Server Infrastructure | 36 | [phase-4.md](issues/phase-4.md) |
| **Phase 5** | Database, Storage & Backups | 48 | [phase-5.md](issues/phase-5.md) |
| **Phase 6** | Automation & Orchestration | 36 | [phase-6.md](issues/phase-6.md) |
| **Phase 7** | Observability, Ecosystem & Maturity | 50 | [phase-7.md](issues/phase-7.md) |
| **Total** | **All 8 Phases** | **350** | **All files under `docs/product/issues/`** |

---

## 2. GitHub Labels & Tags Creation (`gh` CLI)

```bash
# Type
gh label create "type:feature" --color "0E8A16" --description "New capability or product feature" --force
gh label create "type:docs" --color "0075CA" --description "Documentation, architecture, or PDD updates" --force
gh label create "type:chore" --color "CFD3D7" --description "Repository setup, tooling, CI, or maintenance" --force
gh label create "type:security" --color "D93F0B" --description "Security policy, threat model, hardening, or fixes" --force
gh label create "type:bug" --color "D73A4A" --description "Something isn't working as expected" --force
gh label create "type:adr" --color "5319E7" --description "Architecture Decision Record" --force

# Phase
gh label create "phase:0-foundation" --color "1D76DB" --description "Phase 0: Project Foundation & Architecture" --force
gh label create "phase:1-engine" --color "006B75" --description "Phase 1: Core Deployment Engine" --force
gh label create "phase:2-hosting" --color "0052CC" --description "Phase 2: Dashboard, Domains & Community" --force
gh label create "phase:3-cicd-dx" --color "5319E7" --description "Phase 3: Developer Tooling & CI/CD" --force
gh label create "phase:4-multiserver" --color "B60205" --description "Phase 4: Multi-Server & Infrastructure" --force
gh label create "phase:5-databases" --color "D93F0B" --description "Phase 5: Database, Storage & Backups" --force
gh label create "phase:6-orchestration" --color "FBCA04" --description "Phase 6: Automation & Advanced Orchestration" --force
gh label create "phase:7-ecosystem" --color "0E8A16" --description "Phase 7: Observability, Ecosystem & Maturity" --force

# Module
gh label create "module:core" --color "BFD4F2" --description "Core Go control plane & shared foundation" --force
gh label create "module:deployer" --color "BFD4F2" --description "Deployment engine, runner, readiness, rollback" --force
gh label create "module:runtime" --color "BFD4F2" --description "Docker, BuildKit, containers, images" --force
gh label create "module:infra" --color "BFD4F2" --description "SSH onboarding, servers, remote agents" --force
gh label create "module:db" --color "BFD4F2" --description "SQLite/PostgreSQL persistence & DB services" --force
gh label create "module:security" --color "F9D0C4" --description "Auth, RBAC, secrets, isolation, audit" --force
gh label create "module:dx" --color "D4C5F9" --description "CLI, REST API, MCP server, dashboard, templates" --force
gh label create "module:website" --color "C2E0C6" --description "Public GitHub Pages site, reviews & feedback" --force

# Priority
gh label create "priority:critical" --color "B60205" --description "Blocking milestone or release" --force
gh label create "priority:high" --color "D93F0B" --description "High-priority milestone deliverable" --force
gh label create "priority:medium" --color "FBCA04" --description "Standard planned work" --force
gh label create "priority:low" --color "C5DEF5" --description "Nice-to-have or deferred improvement" --force

# Open-Source Maintainability
gh label create "good first issue" --color "7057FF" --description "Scoped, well-documented task for new contributors" --force
gh label create "help wanted" --color "008672" --description "Open for community contributions" --force
gh label create "dco-required" --color "EDEDED" --description "PR commits must include DCO Signed-off-by" --force
gh label create "gsoc-candidate" --color "F9D0C4" --description "Potential future GSoC project area" --force
gh label create "homelab" --color "C2E0C6" --description "Relevant to homelab / constrained hardware" --force
```

---

## 3. Open-Source Maintainability & AgentScan-Safe Workflow Rules

1. **1 Atomic Issue = 1 Focused PR:** Every PR closes one issue (`Closes #<issue>`).
2. **DCO Sign-Off:** Every commit requires `Signed-off-by: Name <email>` (`git commit -s`).
3. **Clean Branch Prefixes:** Use `feat/`, `docs/`, `chore/`, `ci/`, `security/`, `perf/`, `test/`. Never use AI-flagged prefixes (`claude/`, `codex/`, `aider/`, `copilot/`, `devin/`, `swe-agent/`, `swe-bench/`).
4. **GitHub Pacing & CLI Hygiene:** Wait >= 3 min between push and PR open, >= 3 min between consecutive PRs, never comment within 5 min before opening a PR, and pass Markdown/JSON to `gh` via UTF-8 files without BOM.
