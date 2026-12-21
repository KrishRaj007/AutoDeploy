# Phase 0: Project Foundation & Architecture (38 Atomic Issue + PR Pairs)

**Milestone:** `Phase 0: Project Foundation & Architecture`  
**Target Window:** Dec 2026 - Mar 2027  
**Note:** GitHub assigns issue/PR numbers (`#1`, `#2`, ...). Each issue maps 1:1 to 1 focused PR (`Closes #<issue>`).

```mermaid
flowchart LR
    Repo["1-10: Repo, Legal, DCO & GitHub Templates"] --> Gov["11-13: Governance, Community & GSoC"]
    Repo --> Arch["14-22: Architecture, Flows, 5 ADRs & DB"]
    Arch --> Sec["23-26: Security Policy, Model, STRIDE & RBAC"]
    Arch --> Dev["27-33: Dev Standards, CI & Integration Contracts"]
    Repo --> Ops["34-38: Release, Ops Guides & Website"]
```

---

### 1. Publish Master PDD v3.1
- **Issue Title:** `docs(product): publish Master PDD v3.1 under docs/product/PDD.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Commit the approved Master Product Definition Document (v3.1) as the canonical product scope baseline.

  ## Acceptance Criteria
  - [ ] `docs/product/PDD.md` matches the approved v3.1 Master PDD.
  - [ ] Markdown lint and relative links pass.
  ```
- **Paired PR:** Branch `docs/master-pdd-v3-1` | Title `docs(product): publish Master PDD v3.1` | `Closes #<issue>`

### 2. Publish Product Vision Summary
- **Issue Title:** `docs(product): add docs/product/PRODUCT_VISION.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Extract a concise product vision and 10 core principles summary from PDD v3.1 for contributor onboarding.

  ## Acceptance Criteria
  - [ ] `docs/product/PRODUCT_VISION.md` created and linked from `README.md`.
  ```
- **Paired PR:** Branch `docs/product-vision` | Title `docs(product): add PRODUCT_VISION.md` | `Closes #<issue>`

### 3. Publish Public Roadmap Document
- **Issue Title:** `docs(product): add docs/product/ROADMAP.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Publish the capability-based Phase 0-7 roadmap with milestone outcomes and dependency graph.

  ## Acceptance Criteria
  - [ ] Aligns with PDD v3.1 Section 14 and avoids rigid calendar guarantees.
  ```
- **Paired PR:** Branch `docs/roadmap` | Title `docs(product): add Phase 0-7 ROADMAP.md` | `Closes #<issue>`

### 4. Publish Non-Goals & Product Boundaries
- **Issue Title:** `docs(product): add docs/product/NON_GOALS.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Document explicit non-goals (no hyperscale cloud, no mandatory K8s, no crippled OSS core) to prevent scope creep.

  ## Acceptance Criteria
  - [ ] `docs/product/NON_GOALS.md` aligns with PDD v3.1 Section 16.
  ```
- **Paired PR:** Branch `docs/non-goals` | Title `docs(product): add NON_GOALS.md` | `Closes #<issue>`

### 5. Apply Apache License 2.0
- **Issue Title:** `chore(legal): add Apache License 2.0 LICENSE file`
- **Labels:** `type:chore`, `phase:0-foundation`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add the unmodified Apache License 2.0 text at the repository root.

  ## Acceptance Criteria
  - [ ] `LICENSE` detected as Apache-2.0 by GitHub.
  ```
- **Paired PR:** Branch `chore/apache-license` | Title `chore(legal): add Apache License 2.0` | `Closes #<issue>`

### 6. Add CONTRIBUTING.md and DCO Guide
- **Issue Title:** `docs(community): add CONTRIBUTING.md with DCO and AI policy`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Document fork/branch workflow, Conventional Commits, `git commit -s` (DCO), and AI-assisted contribution disclosure rules.

  ## Acceptance Criteria
  - [ ] Clearly separates Apache 2.0 licensing from DCO certification.
  ```
- **Paired PR:** Branch `docs/contributing-dco` | Title `docs(community): add CONTRIBUTING.md with DCO and AI policy` | `Closes #<issue>`

### 7. Add CODE_OF_CONDUCT.md
- **Issue Title:** `docs(community): add CODE_OF_CONDUCT.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add Contributor Covenant `CODE_OF_CONDUCT.md` with eOzka maintainer reporting contact.

  ## Acceptance Criteria
  - [ ] Contact email/channel verified and active.
  ```
- **Paired PR:** Branch `docs/code-of-conduct` | Title `docs(community): add CODE_OF_CONDUCT.md` | `Closes #<issue>`

### 8. Initialize CHANGELOG.md
- **Issue Title:** `chore(repo): initialize CHANGELOG.md`
- **Labels:** `type:chore`, `phase:0-foundation`, `priority:medium`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Initialize `CHANGELOG.md` following Keep a Changelog format with `[Unreleased]`.

  ## Acceptance Criteria
  - [ ] Links to SemVer and GitHub compare tags.
  ```
- **Paired PR:** Branch `chore/changelog` | Title `chore(repo): initialize CHANGELOG.md` | `Closes #<issue>`

### 9. Create GitHub YAML Issue Forms
- **Issue Title:** `chore(github): add YAML issue forms and config.yml`
- **Labels:** `type:chore`, `phase:0-foundation`, `priority:high`, `good first issue`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add `bug_report.yml`, `feature_proposal.yml`, `documentation.yml`, and `config.yml` under `.github/ISSUE_TEMPLATE/`.

  ## Acceptance Criteria
  - [ ] Blank issues disabled; security reports redirected to `SECURITY.md`.
  ```
- **Paired PR:** Branch `chore/issue-templates` | Title `chore(github): add YAML issue forms and config` | `Closes #<issue>`

### 10. Create PR Template & CODEOWNERS
- **Issue Title:** `chore(github): add PULL_REQUEST_TEMPLATE.md and CODEOWNERS`
- **Labels:** `type:chore`, `phase:0-foundation`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add `.github/PULL_REQUEST_TEMPLATE.md` (DCO, tests, docs checklists) and `.github/CODEOWNERS`.

  ## Acceptance Criteria
  - [ ] Global maintainers mapped in `CODEOWNERS`.
  ```
- **Paired PR:** Branch `chore/pr-template-codeowners` | Title `chore(github): add PR template and CODEOWNERS` | `Closes #<issue>`

### 11. Publish Governance Policy
- **Issue Title:** `docs(community): add docs/community/GOVERNANCE.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Define eOzka company-led governance (Project Owner, Core Maintainers, Extension Maintainers, Contributors).

  ## Acceptance Criteria
  - [ ] Merge authority and maintainer promotion criteria clearly documented.
  ```
- **Paired PR:** Branch `docs/governance` | Title `docs(community): add GOVERNANCE.md` | `Closes #<issue>`

### 12. Publish Community Onboarding Guide
- **Issue Title:** `docs(community): add docs/community/COMMUNITY.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:medium`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Document communication channels, `good first issue` workflow, and contributor recognition.

  ## Acceptance Criteria
  - [ ] Linked from `README.md` and `CONTRIBUTING.md`.
  ```
- **Paired PR:** Branch `docs/community-guide` | Title `docs(community): add COMMUNITY.md` | `Closes #<issue>`

### 13. Publish GSoC Readiness Strategy
- **Issue Title:** `docs(community): add docs/community/GSoC.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:medium`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Document the 2027-2029 GSoC preparation track, mentor requirements, and independence from core engineering deadlines.

  ## Acceptance Criteria
  - [ ] Aligns with PDD v3.1 Section 13.
  ```
- **Paired PR:** Branch `docs/gsoc-strategy` | Title `docs(community): add GSoC 2027-2029 readiness strategy` | `Closes #<issue>`

### 14. Author System Architecture Overview
- **Issue Title:** `docs(architecture): define 5-layer modular monolith in ARCHITECTURE.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `module:core`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Design the 5 architectural layers (Foundation, Core, Infra, DX, Extension) and explain why AutoDeploy starts as a modular monolith.

  ```mermaid
  flowchart TB
      DX["Developer Interface: Web UI, CLI, REST API, MCP"] --> Core["Core App: Lifecycle, Deployer, Build, Runner"]
      Core --> Infra["Infrastructure: SSH, Agent, Proxy, SSL, Tunnels"]
      Core --> Found["Platform Foundation: Auth, RBAC, DB, Config, Audit"]
      Ext["Extension Layer: Providers, Plugins, Templates"] --> Core
  ```

  ## Acceptance Criteria
  - [ ] `docs/architecture/ARCHITECTURE.md` published with Mermaid diagrams.
  ```
- **Paired PR:** Branch `docs/system-architecture` | Title `docs(architecture): define 5-layer modular monolith` | `Closes #<issue>`

### 15. Author Module Boundaries & Contracts
- **Issue Title:** `docs(architecture): define internal package boundaries in MODULES.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `module:core`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Specify package ownership, allowed import directions, and interface boundaries in `docs/architecture/MODULES.md`.

  ## Acceptance Criteria
  - [ ] Zero circular import paths permitted between `internal/` packages.
  ```
- **Paired PR:** Branch `docs/module-boundaries` | Title `docs(architecture): define module boundaries in MODULES.md` | `Closes #<issue>`

### 16. Author Deployment & Durable Runner Data Flows
- **Issue Title:** `docs(architecture): add deployment and recovery diagrams in DATA_FLOW.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `module:deployer`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Document end-to-end flows for Git-to-Deploy, readiness gating, traffic switch, SSH disconnect reconciliation, and rollback.

  ## Acceptance Criteria
  - [ ] Includes Mermaid sequence diagrams for happy path and failure/disconnect paths.
  ```
- **Paired PR:** Branch `docs/data-flows` | Title `docs(architecture): add deployment and recovery data flows` | `Closes #<issue>`

### 17. Create ADR Index & Template
- **Issue Title:** `docs(adr): create DECISIONS.md ADR index and template`
- **Labels:** `type:adr`, `phase:0-foundation`, `module:core`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Create `docs/architecture/DECISIONS.md` and `docs/architecture/adr/0000-template.md`.

  ## Acceptance Criteria
  - [ ] Template includes Context, Decision, Alternatives, and Consequences.
  ```
- **Paired PR:** Branch `docs/adr-index-template` | Title `docs(adr): add ADR index and template` | `Closes #<issue>`

### 18. Record ADR-0001: Go Modular Monolith
- **Issue Title:** `docs(adr): record ADR-0001 Go modular monolith decision`
- **Labels:** `type:adr`, `phase:0-foundation`, `module:core`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Formally record choosing Go as the control-plane language and modular monolith architecture.

  ## Acceptance Criteria
  - [ ] Evaluates binary footprint, concurrency, and alternatives (Rust, Node, Python).
  ```
- **Paired PR:** Branch `docs/adr-0001-go-monolith` | Title `docs(adr): record ADR-0001 Go modular monolith` | `Closes #<issue>`

### 19. Record ADR-0002: Embedded React + Vite UI
- **Issue Title:** `docs(adr): record ADR-0002 embedded React + Vite dashboard`
- **Labels:** `type:adr`, `phase:0-foundation`, `module:dx`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Record choosing React + Vite embedded into the Go binary via `embed.FS`.

  ## Acceptance Criteria
  - [ ] Explains single-binary distribution benefits for homelab and VPS users.
  ```
- **Paired PR:** Branch `docs/adr-0002-react-embed` | Title `docs(adr): record ADR-0002 embedded React + Vite UI` | `Closes #<issue>`

### 20. Record ADR-0003: SQLite Default + PostgreSQL Scale-Out
- **Issue Title:** `docs(adr): record ADR-0003 dual-engine persistence (SQLite + Postgres)`
- **Labels:** `type:adr`, `phase:0-foundation`, `module:db`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Record choosing SQLite as default single-node DB and PostgreSQL for larger installations.

  ## Acceptance Criteria
  - [ ] Documents WAL mode, migration parity, and dual-engine CI requirements.
  ```
- **Paired PR:** Branch `docs/adr-0003-sqlite-postgres` | Title `docs(adr): record ADR-0003 SQLite and PostgreSQL` | `Closes #<issue>`

### 21. Record ADR-0004 & ADR-0005: SSH-First & Docker BuildKit
- **Issue Title:** `docs(adr): record ADR-0004 (SSH-first) and ADR-0005 (Docker BuildKit)`
- **Labels:** `type:adr`, `phase:0-foundation`, `module:infra`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Record SSH-first onboarding (with optional future Go agent) and Docker + BuildKit image building.

  ## Acceptance Criteria
  - [ ] Both ADRs include security and homelab trade-offs.
  ```
- **Paired PR:** Branch `docs/adr-0004-0005-ssh-buildkit` | Title `docs(adr): record SSH-first and BuildKit ADRs` | `Closes #<issue>`

### 22. Define Database Architecture & Migration Strategy
- **Issue Title:** `docs(db): document dual-engine schema and migration rules in DATABASE.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `module:db`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Specify versioned migration tooling, SQLite WAL settings, and backup/restore guarantees in `docs/architecture/DATABASE.md`.

  ## Acceptance Criteria
  - [ ] Covers transaction discipline and dual-engine CI parity.
  ```
- **Paired PR:** Branch `docs/database-architecture` | Title `docs(db): add DATABASE.md architecture and migration spec` | `Closes #<issue>`

### 23. Publish SECURITY.md
- **Issue Title:** `docs(security): add SECURITY.md vulnerability disclosure policy`
- **Labels:** `type:security`, `phase:0-foundation`, `module:security`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Publish private vulnerability reporting instructions, response SLAs, and supported version policy.

  ## Acceptance Criteria
  - [ ] Linked from `.github/ISSUE_TEMPLATE/config.yml` and `README.md`.
  ```
- **Paired PR:** Branch `security/security-policy` | Title `docs(security): add SECURITY.md` | `Closes #<issue>`

### 24. Author Security Model
- **Issue Title:** `docs(security): add docs/security/SECURITY_MODEL.md`
- **Labels:** `type:security`, `phase:0-foundation`, `module:security`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Document build isolation, secret encryption at rest, log redaction, and least-privilege remote execution.

  ## Acceptance Criteria
  - [ ] Explicitly prohibits unrestricted host filesystem or control-plane secret access during builds.
  ```
- **Paired PR:** Branch `security/security-model` | Title `docs(security): add SECURITY_MODEL.md` | `Closes #<issue>`

### 25. Author STRIDE Threat Model
- **Issue Title:** `docs(security): add docs/security/THREAT_MODEL.md`
- **Labels:** `type:security`, `phase:0-foundation`, `module:security`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Complete STRIDE threat analysis covering SSH keys, BuildKit runners, webhooks, MCP server, and homelab NAT tunnels.

  ## Acceptance Criteria
  - [ ] Every threat maps to concrete mitigations and test cases.
  ```
- **Paired PR:** Branch `security/threat-model` | Title `docs(security): add STRIDE THREAT_MODEL.md` | `Closes #<issue>`

### 26. Author Access Control & MCP Permission Spec
- **Issue Title:** `docs(security): add docs/security/ACCESS_CONTROL.md`
- **Labels:** `type:security`, `phase:0-foundation`, `module:security`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Define RBAC roles, API token scoping, audit events, and MCP authorization (read-only default, scoped writes).

  ## Acceptance Criteria
  - [ ] Permission matrix covers Dashboard, CLI, REST API, and MCP.
  ```
- **Paired PR:** Branch `security/access-control` | Title `docs(security): add RBAC and MCP ACCESS_CONTROL.md` | `Closes #<issue>`

### 27. Define Developer Setup Guide
- **Issue Title:** `docs(dev): add docs/development/SETUP.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Document local toolchain setup (Go, Node.js, Docker, SQLite, PostgreSQL) across Linux, macOS, and Windows WSL2.

  ## Acceptance Criteria
  - [ ] Verified on a clean developer environment.
  ```
- **Paired PR:** Branch `docs/dev-setup` | Title `docs(dev): add local development SETUP.md` | `Closes #<issue>`

### 28. Define Coding Standards
- **Issue Title:** `docs(dev): add docs/development/CODING_STANDARDS.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:medium`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Document Go/TypeScript style rules, error wrapping, linting, and commit/PR conventions.

  ## Acceptance Criteria
  - [ ] Includes linter configs (`golangci-lint`, `eslint`) references.
  ```
- **Paired PR:** Branch `docs/coding-standards` | Title `docs(dev): add CODING_STANDARDS.md` | `Closes #<issue>`

### 29. Define Testing Strategy & Resource Budgets
- **Issue Title:** `docs(dev): add docs/development/TESTING.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:high`, `homelab`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Define unit, dual-DB integration, Docker E2E tests, and idle-memory benchmark methodology (sub-512 MB to 1 GB target).

  ## Acceptance Criteria
  - [ ] Clearly frames idle memory target as a benchmarked engineering goal.
  ```
- **Paired PR:** Branch `docs/testing-strategy` | Title `docs(dev): add TESTING.md and resource budget plan` | `Closes #<issue>`

### 30. Configure GitHub Actions DCO & Docs Lint CI
- **Issue Title:** `ci(github): add .github/workflows/dco.yml and docs-lint.yml`
- **Labels:** `type:chore`, `phase:0-foundation`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Enforce DCO `Signed-off-by` on all PR commits and run Markdown/link checks on docs changes.

  ## Acceptance Criteria
  - [ ] Unsigned commits fail the DCO check with clear remediation instructions.
  ```
- **Paired PR:** Branch `ci/dco-docs-lint` | Title `ci(github): add DCO and docs lint workflows` | `Closes #<issue>`

### 31. Document Infrastructure Provider Contracts
- **Issue Title:** `docs(integrations): add docs/integrations/PROVIDERS.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `module:infra`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Define Go interfaces for Server, DNS, Tunnel (Cloudflare optional), and Storage providers.

  ## Acceptance Criteria
  - [ ] Ensures Cloudflare remains strictly optional.
  ```
- **Paired PR:** Branch `docs/providers-contract` | Title `docs(integrations): add PROVIDERS.md contract spec` | `Closes #<issue>`

### 32. Document Plugin Architecture Contract
- **Issue Title:** `docs(integrations): add docs/integrations/PLUGINS.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `module:dx`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Define plugin lifecycle, permission boundaries, and compatibility versioning rules.

  ## Acceptance Criteria
  - [ ] Forbids plugins from bypassing platform RBAC or secret isolation.
  ```
- **Paired PR:** Branch `docs/plugins-contract` | Title `docs(integrations): add PLUGINS.md contract spec` | `Closes #<issue>`

### 33. Document MCP Server Contract
- **Issue Title:** `docs(integrations): add docs/integrations/MCP.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `module:dx`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Specify the built-in MCP server tool surface, read-only default, scoped write rules, and audit logging.

  ## Acceptance Criteria
  - [ ] Aligns with `ACCESS_CONTROL.md` and PDD v3.1 Section 7.1.
  ```
- **Paired PR:** Branch `docs/mcp-contract` | Title `docs(integrations): add MCP.md specification` | `Closes #<issue>`

### 34. Define Release Process
- **Issue Title:** `docs(dev): add docs/development/RELEASE_PROCESS.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Document SemVer tagging, changelog updates, checksums, and milestone release gates.

  ## Acceptance Criteria
  - [ ] Includes reproducible binary build checklist.
  ```
- **Paired PR:** Branch `docs/release-process` | Title `docs(dev): add RELEASE_PROCESS.md` | `Closes #<issue>`

### 35. Add Installation & Server Setup Guides
- **Issue Title:** `docs(ops): add INSTALLATION.md and SERVER_SETUP.md stubs`
- **Labels:** `type:docs`, `phase:0-foundation`, `homelab`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Create `docs/deployment/INSTALLATION.md` and `SERVER_SETUP.md` covering Linux prerequisites and SSH setup.

  ## Acceptance Criteria
  - [ ] Clear supported OS/arch matrix included.
  ```
- **Paired PR:** Branch `docs/install-server-guides` | Title `docs(ops): add INSTALLATION.md and SERVER_SETUP.md` | `Closes #<issue>`

### 36. Add Homelab & Troubleshooting Guides
- **Issue Title:** `docs(ops): add HOMELAB.md and TROUBLESHOOTING.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `homelab`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Document local-first homelab setups (mini PCs, NAT traversal, local DNS) and common troubleshooting steps.

  ## Acceptance Criteria
  - [ ] Covers NAT-restricted environments without public IPs.
  ```
- **Paired PR:** Branch `docs/homelab-troubleshooting` | Title `docs(ops): add HOMELAB.md and TROUBLESHOOTING.md` | `Closes #<issue>`

### 37. Document Public Website Policies
- **Issue Title:** `docs(website): add WEBSITE_SCOPE, REVIEW_POLICY, FEEDBACK_POLICY, and PRIVACY`
- **Labels:** `type:docs`, `phase:0-foundation`, `module:website`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Publish governance and moderation policies under `docs/website/` per PDD v3.1 Section 12.

  ## Acceptance Criteria
  - [ ] Prohibits publishing private info without consent and prohibits fake ratings.
  ```
- **Paired PR:** Branch `docs/website-policies` | Title `docs(website): add website scope, review, feedback, and privacy policies` | `Closes #<issue>`

### 38. Launch Initial Public GitHub Pages Website
- **Issue Title:** `feat(website): create initial website/ static site and GitHub Pages workflow`
- **Labels:** `type:feature`, `phase:0-foundation`, `module:website`, `priority:medium`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Build the initial static GitHub Pages site under `website/` linking to canonical docs and initial feedback/enquiry links.

  ## Acceptance Criteria
  - [ ] Deploys cleanly via `.github/workflows/pages.yml` with zero backend dependency.
  ```
- **Paired PR:** Branch `feat/github-pages-site` | Title `feat(website): launch initial public GitHub Pages site` | `Closes #<issue>`
