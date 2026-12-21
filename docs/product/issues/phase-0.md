# Phase 0: Project Foundation & Architecture (25 Issue + PR Pairs)

**Milestone:** `Phase 0: Project Foundation & Architecture`  
**Target Window:** Dec 2026 - Mar 2027  
**Note:** GitHub assigns issue/PR numbers (`#1`, `#2`, ...). No manual IDs are used.

```mermaid
flowchart LR
    Repo["1-7: Repo, License, DCO & Templates"] --> Gov["8-9: Governance & GSoC"]
    Repo --> Arch["10-14: Architecture, Data Flows, ADRs & DB"]
    Arch --> Sec["15-16: Security & Threat Model"]
    Arch --> Dev["17-20: Dev Standards, CI, Contracts & Ops"]
    Repo --> Web["21-22: Website Policies & Pages"]
```

---

### 1. Publish Master PDD v3.1
- **Issue Title:** `Publish Master PDD v3.1 under docs/product/PDD.md`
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
  - **Checklist:** DCO signed off (`git commit -s`), no em dashes or mid dots, linked from `README.md`.

---

### 2. Publish Product Vision Summary
- **Issue Title:** `Add docs/product/PRODUCT_VISION.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Create a concise, contributor-friendly product vision and 10 core principles summary extracted from PDD v3.1.

  ## Acceptance Criteria
  - [ ] `docs/product/PRODUCT_VISION.md` created and linked to `PDD.md`.
  ```
- **Paired PR:** Branch `docs/product-vision` | Title `docs(product): add PRODUCT_VISION.md` | `Closes #<issue>`

---

### 3. Publish Roadmap & Non-Goals
- **Issue Title:** `Add docs/product/ROADMAP.md and NON_GOALS.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Publish the capability-based Phase 0-7 roadmap and explicit non-goals to prevent scope creep.

  ## Acceptance Criteria
  - [ ] `ROADMAP.md` and `NON_GOALS.md` align with PDD v3.1 Sections 14 and 16.
  ```
- **Paired PR:** Branch `docs/roadmap-non-goals` | Title `docs(product): add ROADMAP.md and NON_GOALS.md` | `Closes #<issue>`

---

### 4. Apply Apache License 2.0
- **Issue Title:** `Add Apache License 2.0 LICENSE file`
- **Labels:** `type:chore`, `phase:0-foundation`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add the unmodified Apache License 2.0 text at the repository root.

  ## Acceptance Criteria
  - [ ] `LICENSE` recognized by GitHub license detector as Apache-2.0.
  ```
- **Paired PR:** Branch `chore/apache-license` | Title `chore(legal): add Apache License 2.0` | `Closes #<issue>`

---

### 5. Publish SEO-Ready Root README.md
- **Issue Title:** `Add root README.md with architecture diagram and SEO metadata`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Create an approachable, SEO-friendly `README.md` with architecture diagram, roadmap summary, and contributor links.

  ## Acceptance Criteria
  - [ ] Links to `PDD.md`, `CONTRIBUTING.md`, `SECURITY.md`, and `FEATURE_ROADMAP_MAP.md`.
  ```
- **Paired PR:** Branch `docs/root-readme` | Title `docs(repo): add SEO-ready README with architecture overview` | `Closes #<issue>`

---

### 6. Add CONTRIBUTING.md and DCO Guide
- **Issue Title:** `Add CONTRIBUTING.md with DCO sign-off and AI contribution policy`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Document fork/branch workflow, Conventional Commits, `git commit -s` (DCO), and AI-assisted contribution disclosure rules.

  ## Acceptance Criteria
  - [ ] Separates Apache 2.0 licensing from DCO certification.
  ```
- **Paired PR:** Branch `docs/contributing-dco` | Title `docs(community): add CONTRIBUTING.md with DCO and AI policy` | `Closes #<issue>`

---

### 7. Add CODE_OF_CONDUCT.md and CHANGELOG.md
- **Issue Title:** `Add CODE_OF_CONDUCT.md and Keep a Changelog CHANGELOG.md`
- **Labels:** `type:chore`, `phase:0-foundation`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add Contributor Covenant `CODE_OF_CONDUCT.md` and initialize `CHANGELOG.md` with `[Unreleased]`.

  ## Acceptance Criteria
  - [ ] Maintainer reporting email/contact configured in `CODE_OF_CONDUCT.md`.
  ```
- **Paired PR:** Branch `chore/coc-changelog` | Title `chore(repo): add CODE_OF_CONDUCT.md and CHANGELOG.md` | `Closes #<issue>`

---

### 8. Create GitHub YAML Issue Forms
- **Issue Title:** `Add .github/ISSUE_TEMPLATE YAML forms and config.yml`
- **Labels:** `type:chore`, `phase:0-foundation`, `priority:high`, `good first issue`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Create structured YAML issue forms (`bug_report.yml`, `feature_proposal.yml`, `documentation.yml`) and `config.yml` linking `SECURITY.md`.

  ## Acceptance Criteria
  - [ ] All YAML files validate cleanly and disable blank issues.
  ```
- **Paired PR:** Branch `chore/issue-templates` | Title `chore(github): add YAML issue forms and config` | `Closes #<issue>`

---

### 9. Create PR Template and CODEOWNERS
- **Issue Title:** `Add .github/PULL_REQUEST_TEMPLATE.md and CODEOWNERS`
- **Labels:** `type:chore`, `phase:0-foundation`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Standardize PR descriptions (linked issue, DCO, tests, docs) and define module ownership in `CODEOWNERS`.

  ## Acceptance Criteria
  - [ ] PR template includes DCO sign-off and test/doc verification checkboxes.
  ```
- **Paired PR:** Branch `chore/pr-template-codeowners` | Title `chore(github): add PR template and CODEOWNERS` | `Closes #<issue>`

---

### 10. Publish Governance & Community Docs
- **Issue Title:** `Add docs/community/GOVERNANCE.md and COMMUNITY.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Define eOzka company-led governance (Project Owner, Core Maintainers, Extension Maintainers, Contributors) and onboarding practices.

  ## Acceptance Criteria
  - [ ] Merge authority and maintainer promotion criteria clearly documented.
  ```
- **Paired PR:** Branch `docs/governance-community` | Title `docs(community): publish governance and community guide` | `Closes #<issue>`

---

### 11. Publish GSoC Readiness Strategy
- **Issue Title:** `Add docs/community/GSoC.md for 2027-2029 readiness`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:medium`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Document the multi-year GSoC mentoring organization target (2027 foundation, 2028 community, 2029 application target).

  ## Acceptance Criteria
  - [ ] Explicitly decouples GSoC eligibility from core product engineering deadlines.
  ```
- **Paired PR:** Branch `docs/gsoc-readiness` | Title `docs(community): add GSoC 2027-2029 readiness roadmap` | `Closes #<issue>`

---

### 12. Author System Architecture & Module Boundaries
- **Issue Title:** `Define 5-layer modular monolith in ARCHITECTURE.md and MODULES.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `module:core`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Design the 5 architectural layers and internal Go package contracts so modules stay decoupled without premature microservices.

  ```mermaid
  flowchart TB
      DX["Developer Interface: Web UI, CLI, REST API, MCP"] --> Core["Core App: Lifecycle, Deployer, Build, Runner"]
      Core --> Infra["Infrastructure: SSH, Agent, Proxy, SSL, Tunnels"]
      Core --> Found["Platform Foundation: Auth, RBAC, DB, Config, Audit"]
      Ext["Extension Layer: Providers, Plugins, Templates"] --> Core
      Ext --> Infra
  ```

  ## Acceptance Criteria
  - [ ] Dependency direction rules forbid circular imports between modules.
  ```
- **Paired PR:** Branch `docs/system-architecture` | Title `docs(architecture): define modular monolith layers and modules` | `Closes #<issue>`

---

### 13. Author Deployment & Durable Runner Data Flows
- **Issue Title:** `Document deployment lifecycle and disconnect recovery in DATA_FLOW.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `module:deployer`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Create sequence and state diagrams for build, readiness gating, traffic switch, SSH disconnect reconciliation, and rollback.

  ## Acceptance Criteria
  - [ ] Covers normal rollout, readiness failure rollback, and control-plane disconnect recovery.
  ```
- **Paired PR:** Branch `docs/deployment-data-flows` | Title `docs(architecture): add deployment and durable runner data flows` | `Closes #<issue>`

---

### 14. Create ADR Index & Control Plane / UI ADRs
- **Issue Title:** `Add DECISIONS.md, ADR-0001 (Go monolith), and ADR-0002 (React+Vite embedded)`
- **Labels:** `type:adr`, `phase:0-foundation`, `module:core`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Create the ADR index/template and formally record the Go modular monolith and embedded React + Vite decisions.

  ## Acceptance Criteria
  - [ ] Includes alternatives considered, binary footprint impact, and trade-offs.
  ```
- **Paired PR:** Branch `docs/adr-go-react` | Title `docs(adr): record Go monolith and embedded React+Vite ADRs` | `Closes #<issue>`

---

### 15. Author Persistence, SSH & BuildKit ADRs
- **Issue Title:** `Add ADR-0003 (SQLite+Postgres), ADR-0004 (SSH-first), ADR-0005 (BuildKit)`
- **Labels:** `type:adr`, `phase:0-foundation`, `module:core`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Record ADRs for SQLite default / PostgreSQL scale-out, SSH-first server comms, and Docker BuildKit build execution.

  ## Acceptance Criteria
  - [ ] Documents homelab constraints, durability, and upgrade paths.
  ```
- **Paired PR:** Branch `docs/adr-db-ssh-buildkit` | Title `docs(adr): record persistence, SSH-first, and BuildKit ADRs` | `Closes #<issue>`

---

### 16. Define Database Architecture & Migration Strategy
- **Issue Title:** `Document dual-engine DB architecture in docs/architecture/DATABASE.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `module:db`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Define versioned migration tooling, SQLite WAL configuration, PostgreSQL parity, and dual-engine CI testing requirements.

  ## Acceptance Criteria
  - [ ] Covers transaction boundaries and safe SQLite backup/snapshot handling.
  ```
- **Paired PR:** Branch `docs/database-architecture` | Title `docs(db): document SQLite/PostgreSQL architecture and migrations` | `Closes #<issue>`

---

### 17. Publish SECURITY.md and Security Model
- **Issue Title:** `Add SECURITY.md and docs/security/SECURITY_MODEL.md`
- **Labels:** `type:security`, `phase:0-foundation`, `module:security`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Define private vulnerability disclosure (`SECURITY.md`) and baseline security controls (build isolation, secret encryption, log redaction).

  ## Acceptance Criteria
  - [ ] Explicitly bans unrestricted host filesystem or control-plane secret access during builds.
  ```
- **Paired PR:** Branch `security/policy-and-model` | Title `docs(security): add SECURITY.md and security model` | `Closes #<issue>`

---

### 18. Author STRIDE Threat Model
- **Issue Title:** `Add docs/security/THREAT_MODEL.md`
- **Labels:** `type:security`, `phase:0-foundation`, `module:security`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Perform STRIDE threat analysis across SSH keys, BuildKit runners, webhooks, MCP server, and homelab NAT tunnels.

  ## Acceptance Criteria
  - [ ] Every identified threat maps to a concrete mitigation and verification test.
  ```
- **Paired PR:** Branch `security/stride-threat-model` | Title `docs(security): add STRIDE threat model` | `Closes #<issue>`

---

### 19. Author Access Control & MCP Permission Spec
- **Issue Title:** `Add docs/security/ACCESS_CONTROL.md`
- **Labels:** `type:security`, `phase:0-foundation`, `module:security`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Specify RBAC roles, API token scoping, audit logging, and MCP authorization (read-only default, explicit scoped writes).

  ## Acceptance Criteria
  - [ ] Defines permission matrix across Dashboard, CLI, REST API, and MCP.
  ```
- **Paired PR:** Branch `security/access-control-spec` | Title `docs(security): add RBAC and MCP access control spec` | `Closes #<issue>`

---

### 20. Define Developer Setup & Coding Standards
- **Issue Title:** `Add docs/development/SETUP.md and CODING_STANDARDS.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Document local toolchain setup (Go, Node, Docker, SQLite) and Go/TypeScript coding conventions.

  ## Acceptance Criteria
  - [ ] Setup steps verified on Linux, macOS, and Windows (WSL2).
  ```
- **Paired PR:** Branch `docs/setup-coding-standards` | Title `docs(dev): add local setup and coding standards` | `Closes #<issue>`

---

### 21. Define Testing Strategy & Resource Budgets
- **Issue Title:** `Add docs/development/TESTING.md with idle footprint benchmark plan`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:high`, `homelab`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Define unit, dual-DB integration, Docker E2E tests, and the methodology for validating the sub-512 MB to 1 GB idle-memory goal.

  ## Acceptance Criteria
  - [ ] Clearly frames idle memory target as a benchmarked engineering goal, not an unverified guarantee.
  ```
- **Paired PR:** Branch `docs/testing-and-benchmarks` | Title `docs(dev): add testing strategy and resource benchmark plan` | `Closes #<issue>`

---

### 22. Configure GitHub Actions CI (DCO & Docs Lint)
- **Issue Title:** `Add .github/workflows/dco.yml and docs-lint.yml`
- **Labels:** `type:chore`, `phase:0-foundation`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Enforce DCO `Signed-off-by` on all PR commits and run Markdown/link checks in CI.

  ## Acceptance Criteria
  - [ ] Unsigned commits fail the DCO check with clear fix instructions.
  ```
- **Paired PR:** Branch `ci/dco-and-docs-lint` | Title `ci(github): enforce DCO sign-off and docs linting` | `Closes #<issue>`

---

### 23. Document Provider, Plugin & MCP Contracts
- **Issue Title:** `Add docs/integrations/{PROVIDERS,PLUGINS,MCP}.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `module:dx`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Specify standardized Go interfaces for infra/DNS/tunnel providers (Cloudflare optional), plugins, and MCP tools.

  ## Acceptance Criteria
  - [ ] Contracts enforce permission boundaries and compatibility versioning.
  ```
- **Paired PR:** Branch `docs/integration-contracts` | Title `docs(integrations): define provider, plugin, and MCP contracts` | `Closes #<issue>`

---

### 24. Define Release Process & Operational Docs Stubs
- **Issue Title:** `Add RELEASE_PROCESS.md and docs/deployment/ guides`
- **Labels:** `type:docs`, `phase:0-foundation`, `homelab`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Document SemVer release workflow and create `docs/deployment/{INSTALLATION,SERVER_SETUP,HOMELAB,TROUBLESHOOTING}.md`.

  ## Acceptance Criteria
  - [ ] `HOMELAB.md` covers local-first and NAT-restricted setups.
  ```
- **Paired PR:** Branch `docs/release-and-ops` | Title `docs(ops): add release process and deployment guides` | `Closes #<issue>`

---

### 25. Document Website Policies & Launch Initial GitHub Pages Site
- **Issue Title:** `Add docs/website/ policies and initial website/ GitHub Pages site`
- **Labels:** `type:feature`, `phase:0-foundation`, `module:website`, `priority:medium`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Publish `docs/website/{WEBSITE_SCOPE,REVIEW_POLICY,FEEDBACK_POLICY,PRIVACY}.md` and launch the initial static site under `website/` via GitHub Pages.

  ## Acceptance Criteria
  - [ ] Static site links to canonical repo docs and deploys via `.github/workflows/pages.yml`.
  ```
- **Paired PR:** Branch `feat/initial-website-pages` | Title `feat(website): add policies and launch initial GitHub Pages site` | `Closes #<issue>`
