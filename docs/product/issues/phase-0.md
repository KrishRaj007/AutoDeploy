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

**Roadmap Reference:** `Phase 0 - Item 1` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(product): publish Master PDD v3.1 under docs/product/PDD.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `5 Story Points`
- **Component:** `docs/product/PDD.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["docs/product/PDD.md"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Commit the approved Master Product Definition Document (v3.1) as the canonical product scope baseline. Without a dedicated, well-bounded implementation in `docs/product/PDD.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `docs/product/PDD.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] `docs/product/PDD.md` matches the approved v3.1 Master PDD.
  - [ ] Markdown lint and relative links pass.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.

#### Paired Pull Request
- **Branch:** `docs/master-pdd-v3-1` -> `main`
- **PR Title:** `docs(product): publish Master PDD v3.1`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(product): publish Master PDD v3.1 under docs/product/PDD.md` under `docs/product/PDD.md` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 2. Publish Product Vision Summary

**Roadmap Reference:** `Phase 0 - Item 2` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(product): add docs/product/PRODUCT_VISION.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:high`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `3 Story Points`
- **Component:** `docs/product/PRODUCT_VISION.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["docs/product/PRODUCT_VISION.md"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Extract a concise product vision and 10 core principles summary from PDD v3.1 for contributor onboarding. Without a dedicated, well-bounded implementation in `docs/product/PRODUCT_VISION.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `docs/product/PRODUCT_VISION.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] `docs/product/PRODUCT_VISION.md` created and linked from `README.md`.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/product-vision` -> `main`
- **PR Title:** `docs(product): add PRODUCT_VISION.md`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(product): add docs/product/PRODUCT_VISION.md` under `docs/product/PRODUCT_VISION.md` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 3. Publish Public Roadmap Document

**Roadmap Reference:** `Phase 0 - Item 3` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(product): add docs/product/ROADMAP.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:high`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `3 Story Points`
- **Component:** `docs/product/ROADMAP.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["docs/product/ROADMAP.md"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Publish the capability-based Phase 0-7 roadmap with milestone outcomes and dependency graph. Without a dedicated, well-bounded implementation in `docs/product/ROADMAP.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `docs/product/ROADMAP.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Aligns with PDD v3.1 Section 14 and avoids rigid calendar guarantees.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/roadmap` -> `main`
- **PR Title:** `docs(product): add Phase 0-7 ROADMAP.md`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(product): add docs/product/ROADMAP.md` under `docs/product/ROADMAP.md` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 4. Publish Non-Goals & Product Boundaries

**Roadmap Reference:** `Phase 0 - Item 4` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(product): add docs/product/NON_GOALS.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:high`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `3 Story Points`
- **Component:** `docs/product/NON_GOALS.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["docs/product/NON_GOALS.md"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Document explicit non-goals (no hyperscale cloud, no mandatory K8s, no crippled OSS core) to prevent scope creep. Without a dedicated, well-bounded implementation in `docs/product/NON_GOALS.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `docs/product/NON_GOALS.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] `docs/product/NON_GOALS.md` aligns with PDD v3.1 Section 16.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/non-goals` -> `main`
- **PR Title:** `docs(product): add NON_GOALS.md`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(product): add docs/product/NON_GOALS.md` under `docs/product/NON_GOALS.md` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 5. Apply Apache License 2.0

**Roadmap Reference:** `Phase 0 - Item 5` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `chore(legal): add Apache License 2.0 LICENSE file`
- **Labels:** `type:chore`, `phase:0-foundation`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `5 Story Points`
- **Component:** `docs/`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["docs/"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Add the unmodified Apache License 2.0 text at the repository root. Without a dedicated, well-bounded implementation in `docs/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `docs/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] `LICENSE` detected as Apache-2.0 by GitHub.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `chore/apache-license` -> `main`
- **PR Title:** `chore(legal): add Apache License 2.0`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `chore(legal): add Apache License 2.0 LICENSE file` under `docs/` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 6. Add CONTRIBUTING.md and DCO Guide

**Roadmap Reference:** `Phase 0 - Item 6` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(community): add CONTRIBUTING.md with DCO and AI policy`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `5 Story Points`
- **Component:** `CONTRIBUTING.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["CONTRIBUTING.md"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Document fork/branch workflow, Conventional Commits, `git commit -s` (DCO), and AI-assisted contribution disclosure rules. Without a dedicated, well-bounded implementation in `CONTRIBUTING.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `CONTRIBUTING.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Clearly separates Apache 2.0 licensing from DCO certification.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/contributing-dco` -> `main`
- **PR Title:** `docs(community): add CONTRIBUTING.md with DCO and AI policy`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(community): add CONTRIBUTING.md with DCO and AI policy` under `CONTRIBUTING.md` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 7. Add CODE_OF_CONDUCT.md

**Roadmap Reference:** `Phase 0 - Item 7` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(community): add CODE_OF_CONDUCT.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:high`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `3 Story Points`
- **Component:** `CODE_OF_CONDUCT.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["CODE_OF_CONDUCT.md"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Add Contributor Covenant `CODE_OF_CONDUCT.md` with eOzka maintainer reporting contact. Without a dedicated, well-bounded implementation in `CODE_OF_CONDUCT.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `CODE_OF_CONDUCT.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Contact email/channel verified and active.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/code-of-conduct` -> `main`
- **PR Title:** `docs(community): add CODE_OF_CONDUCT.md`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(community): add CODE_OF_CONDUCT.md` under `CODE_OF_CONDUCT.md` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 8. Initialize CHANGELOG.md

**Roadmap Reference:** `Phase 0 - Item 8` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `chore(repo): initialize CHANGELOG.md`
- **Labels:** `type:chore`, `phase:0-foundation`, `priority:medium`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `2 Story Points`
- **Component:** `CHANGELOG.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["CHANGELOG.md"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Initialize `CHANGELOG.md` following Keep a Changelog format with `[Unreleased]`. Without a dedicated, well-bounded implementation in `CHANGELOG.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `CHANGELOG.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Links to SemVer and GitHub compare tags.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `chore/changelog` -> `main`
- **PR Title:** `chore(repo): initialize CHANGELOG.md`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `chore(repo): initialize CHANGELOG.md` under `CHANGELOG.md` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 9. Create GitHub YAML Issue Forms

**Roadmap Reference:** `Phase 0 - Item 9` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `chore(github): add YAML issue forms and config.yml`
- **Labels:** `type:chore`, `phase:0-foundation`, `priority:high`, `good first issue`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `3 Story Points`
- **Component:** `config.yml`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["config.yml"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Add `bug_report.yml`, `feature_proposal.yml`, `documentation.yml`, and `config.yml` under `.github/ISSUE_TEMPLATE/`. Without a dedicated, well-bounded implementation in `config.yml`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `config.yml` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Blank issues disabled; security reports redirected to `SECURITY.md`.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `chore/issue-templates` -> `main`
- **PR Title:** `chore(github): add YAML issue forms and config`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `chore(github): add YAML issue forms and config.yml` under `config.yml` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 10. Create PR Template & CODEOWNERS

**Roadmap Reference:** `Phase 0 - Item 10` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `chore(github): add PULL_REQUEST_TEMPLATE.md and CODEOWNERS`
- **Labels:** `type:chore`, `phase:0-foundation`, `priority:high`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `3 Story Points`
- **Component:** `PULL_REQUEST_TEMPLATE.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["PULL_REQUEST_TEMPLATE.md"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Add `.github/PULL_REQUEST_TEMPLATE.md` (DCO, tests, docs checklists) and `.github/CODEOWNERS`. Without a dedicated, well-bounded implementation in `PULL_REQUEST_TEMPLATE.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `PULL_REQUEST_TEMPLATE.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Global maintainers mapped in `CODEOWNERS`.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `chore/pr-template-codeowners` -> `main`
- **PR Title:** `chore(github): add PR template and CODEOWNERS`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `chore(github): add PULL_REQUEST_TEMPLATE.md and CODEOWNERS` under `PULL_REQUEST_TEMPLATE.md` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 11. Publish Governance Policy

**Roadmap Reference:** `Phase 0 - Item 11` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(community): add docs/community/GOVERNANCE.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `3 Story Points`
- **Component:** `docs/community/GOVERNANCE.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["docs/community/GOVERNANCE.md"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Define eOzka company-led governance (Project Owner, Core Maintainers, Extension Maintainers, Contributors). Without a dedicated, well-bounded implementation in `docs/community/GOVERNANCE.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `docs/community/GOVERNANCE.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Merge authority and maintainer promotion criteria clearly documented.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/governance` -> `main`
- **PR Title:** `docs(community): add GOVERNANCE.md`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(community): add docs/community/GOVERNANCE.md` under `docs/community/GOVERNANCE.md` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 12. Publish Community Onboarding Guide

**Roadmap Reference:** `Phase 0 - Item 12` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(community): add docs/community/COMMUNITY.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:medium`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `2 Story Points`
- **Component:** `docs/community/COMMUNITY.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["docs/community/COMMUNITY.md"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Document communication channels, `good first issue` workflow, and contributor recognition. Without a dedicated, well-bounded implementation in `docs/community/COMMUNITY.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `docs/community/COMMUNITY.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Linked from `README.md` and `CONTRIBUTING.md`.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/community-guide` -> `main`
- **PR Title:** `docs(community): add COMMUNITY.md`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(community): add docs/community/COMMUNITY.md` under `docs/community/COMMUNITY.md` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 13. Publish GSoC Readiness Strategy

**Roadmap Reference:** `Phase 0 - Item 13` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(community): add docs/community/GSoC.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:medium`, `gsoc-candidate`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `3 Story Points`
- **Component:** `docs/community/GSoC.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["docs/community/GSoC.md"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Document the 2027-2029 GSoC preparation track, mentor requirements, and independence from core engineering deadlines. Without a dedicated, well-bounded implementation in `docs/community/GSoC.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `docs/community/GSoC.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Aligns with PDD v3.1 Section 13.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/gsoc-strategy` -> `main`
- **PR Title:** `docs(community): add GSoC 2027-2029 readiness strategy`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(community): add docs/community/GSoC.md` under `docs/community/GSoC.md` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 14. Author System Architecture Overview

**Roadmap Reference:** `Phase 0 - Item 14` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(architecture): define 5-layer modular monolith in ARCHITECTURE.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `module:core`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `5 Story Points`
- **Component:** `ARCHITECTURE.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["ARCHITECTURE.md"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Design the 5 architectural layers (Foundation, Core, Infra, DX, Extension) and explain why AutoDeploy starts as a modular monolith.

  ```mermaid
  flowchart TB
      DX["Developer Interface: Web UI, CLI, REST API, MCP"] --> Core["Core App: Lifecycle, Deployer, Build, Runner"]
      Core --> Infra["Infrastructure: SSH, Agent, Proxy, SSL, Tunnels"]
      Core --> Found["Platform Foundation: Auth, RBAC, DB, Config, Audit"]
      Ext["Extension Layer: Providers, Plugins, Templates"] --> Core
  ``` Without a dedicated, well-bounded implementation in `ARCHITECTURE.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `ARCHITECTURE.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] `docs/architecture/ARCHITECTURE.md` published with Mermaid diagrams.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/system-architecture` -> `main`
- **PR Title:** `docs(architecture): define 5-layer modular monolith`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(architecture): define 5-layer modular monolith in ARCHITECTURE.md` under `ARCHITECTURE.md` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 15. Author Module Boundaries & Contracts

**Roadmap Reference:** `Phase 0 - Item 15` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(architecture): define internal package boundaries in MODULES.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `module:core`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `5 Story Points`
- **Component:** `MODULES.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["MODULES.md"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Specify package ownership, allowed import directions, and interface boundaries in `docs/architecture/MODULES.md`. Without a dedicated, well-bounded implementation in `MODULES.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `MODULES.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Zero circular import paths permitted between `internal/` packages.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/module-boundaries` -> `main`
- **PR Title:** `docs(architecture): define module boundaries in MODULES.md`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(architecture): define internal package boundaries in MODULES.md` under `MODULES.md` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 16. Author Deployment & Durable Runner Data Flows

**Roadmap Reference:** `Phase 0 - Item 16` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(architecture): add deployment and recovery diagrams in DATA_FLOW.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `module:deployer`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `3 Story Points`
- **Component:** `DATA_FLOW.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Trigger["Git / API / CLI Trigger"] --> Target["DATA_FLOW.md"]
    Target --> Runner["Deployment Runner & Probes"]
    Runner -->|"State & Audit"| Store["SQLite / PostgreSQL"]
```

- **Problem Statement:**
  Document end-to-end flows for Git-to-Deploy, readiness gating, traffic switch, SSH disconnect reconciliation, and rollback. Without a dedicated, well-bounded implementation in `DATA_FLOW.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `DATA_FLOW.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Includes Mermaid sequence diagrams for happy path and failure/disconnect paths.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/data-flows` -> `main`
- **PR Title:** `docs(architecture): add deployment and recovery data flows`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(architecture): add deployment and recovery diagrams in DATA_FLOW.md` under `DATA_FLOW.md` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 17. Create ADR Index & Template

**Roadmap Reference:** `Phase 0 - Item 17` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(adr): create DECISIONS.md ADR index and template`
- **Labels:** `type:adr`, `phase:0-foundation`, `module:core`, `priority:high`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `3 Story Points`
- **Component:** `DECISIONS.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["DECISIONS.md"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Create `docs/architecture/DECISIONS.md` and `docs/architecture/adr/0000-template.md`. Without a dedicated, well-bounded implementation in `DECISIONS.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `DECISIONS.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Template includes Context, Decision, Alternatives, and Consequences.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/adr-index-template` -> `main`
- **PR Title:** `docs(adr): add ADR index and template`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(adr): create DECISIONS.md ADR index and template` under `DECISIONS.md` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 18. Record ADR-0001: Go Modular Monolith

**Roadmap Reference:** `Phase 0 - Item 18` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(adr): record ADR-0001 Go modular monolith decision`
- **Labels:** `type:adr`, `phase:0-foundation`, `module:core`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `5 Story Points`
- **Component:** `docs/`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["docs/"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Formally record choosing Go as the control-plane language and modular monolith architecture. Without a dedicated, well-bounded implementation in `docs/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `docs/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Evaluates binary footprint, concurrency, and alternatives (Rust, Node, Python).
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/adr-0001-go-monolith` -> `main`
- **PR Title:** `docs(adr): record ADR-0001 Go modular monolith`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(adr): record ADR-0001 Go modular monolith decision` under `docs/` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 19. Record ADR-0002: Embedded React + Vite UI

**Roadmap Reference:** `Phase 0 - Item 19` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(adr): record ADR-0002 embedded React + Vite dashboard`
- **Labels:** `type:adr`, `phase:0-foundation`, `module:dx`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `5 Story Points`
- **Component:** `web/src/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["web/src/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Record choosing React + Vite embedded into the Go binary via `embed.FS`. Without a dedicated, well-bounded implementation in `web/src/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `web/src/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Explains single-binary distribution benefits for homelab and VPS users.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/adr-0002-react-embed` -> `main`
- **PR Title:** `docs(adr): record ADR-0002 embedded React + Vite UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(adr): record ADR-0002 embedded React + Vite dashboard` under `web/src/` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 20. Record ADR-0003: SQLite Default + PostgreSQL Scale-Out

**Roadmap Reference:** `Phase 0 - Item 20` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(adr): record ADR-0003 dual-engine persistence (SQLite + Postgres)`
- **Labels:** `type:adr`, `phase:0-foundation`, `module:db`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `5 Story Points`
- **Component:** `internal/store/`

**Architecture Flow:**
```mermaid
flowchart LR
    Service["Domain Service"] --> Target["internal/store/"]
    Target --> Engine["SQLite WAL / PostgreSQL / Backup"]
    Engine -->|"Verified State"| Store["Persistent Volume / S3"]
```

- **Problem Statement:**
  Record choosing SQLite as default single-node DB and PostgreSQL for larger installations. Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Documents WAL mode, migration parity, and dual-engine CI requirements.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/adr-0003-sqlite-postgres` -> `main`
- **PR Title:** `docs(adr): record ADR-0003 SQLite and PostgreSQL`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(adr): record ADR-0003 dual-engine persistence (SQLite + Postgres)` under `internal/store/` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 21. Record ADR-0004 & ADR-0005: SSH-First & Docker BuildKit

**Roadmap Reference:** `Phase 0 - Item 21` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(adr): record ADR-0004 (SSH-first) and ADR-0005 (Docker BuildKit)`
- **Labels:** `type:adr`, `phase:0-foundation`, `module:infra`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `5 Story Points`
- **Component:** `internal/infra/`

**Architecture Flow:**
```mermaid
flowchart LR
    Control["Control Plane"] --> Target["internal/infra/"]
    Target --> Channel["SSH / mTLS Agent / Provider API"]
    Channel -->|"Health & Routing"| Host["Target Infrastructure"]
```

- **Problem Statement:**
  Record SSH-first onboarding (with optional future Go agent) and Docker + BuildKit image building. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Both ADRs include security and homelab trade-offs.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/adr-0004-0005-ssh-buildkit` -> `main`
- **PR Title:** `docs(adr): record SSH-first and BuildKit ADRs`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(adr): record ADR-0004 (SSH-first) and ADR-0005 (Docker BuildKit)` under `internal/infra/` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 22. Define Database Architecture & Migration Strategy

**Roadmap Reference:** `Phase 0 - Item 22` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(db): document dual-engine schema and migration rules in DATABASE.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `module:db`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `3 Story Points`
- **Component:** `DATABASE.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Service["Domain Service"] --> Target["DATABASE.md"]
    Target --> Engine["SQLite WAL / PostgreSQL / Backup"]
    Engine -->|"Verified State"| Store["Persistent Volume / S3"]
```

- **Problem Statement:**
  Specify versioned migration tooling, SQLite WAL settings, and backup/restore guarantees in `docs/architecture/DATABASE.md`. Without a dedicated, well-bounded implementation in `DATABASE.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `DATABASE.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Covers transaction discipline and dual-engine CI parity.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/database-architecture` -> `main`
- **PR Title:** `docs(db): add DATABASE.md architecture and migration spec`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(db): document dual-engine schema and migration rules in DATABASE.md` under `DATABASE.md` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 23. Publish SECURITY.md

**Roadmap Reference:** `Phase 0 - Item 23` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(security): add SECURITY.md vulnerability disclosure policy`
- **Labels:** `type:security`, `phase:0-foundation`, `module:security`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `5 Story Points`
- **Component:** `SECURITY.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Actor["User / Agent / Token"] --> Target["SECURITY.md"]
    Target --> Guard["RBAC / Vault / Redaction"]
    Guard -->|"Authorized & Audited"| Audit["audit_events"]
```

- **Problem Statement:**
  Publish private vulnerability reporting instructions, response SLAs, and supported version policy. Without a dedicated, well-bounded implementation in `SECURITY.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `SECURITY.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Linked from `.github/ISSUE_TEMPLATE/config.yml` and `README.md`.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `security/security-policy` -> `main`
- **PR Title:** `docs(security): add SECURITY.md`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(security): add SECURITY.md vulnerability disclosure policy` under `SECURITY.md` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 24. Author Security Model

**Roadmap Reference:** `Phase 0 - Item 24` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(security): add docs/security/SECURITY_MODEL.md`
- **Labels:** `type:security`, `phase:0-foundation`, `module:security`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `5 Story Points`
- **Component:** `docs/security/SECURITY_MODEL.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Actor["User / Agent / Token"] --> Target["docs/security/SECURITY_MODEL.md"]
    Target --> Guard["RBAC / Vault / Redaction"]
    Guard -->|"Authorized & Audited"| Audit["audit_events"]
```

- **Problem Statement:**
  Document build isolation, secret encryption at rest, log redaction, and least-privilege remote execution. Without a dedicated, well-bounded implementation in `docs/security/SECURITY_MODEL.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `docs/security/SECURITY_MODEL.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Explicitly prohibits unrestricted host filesystem or control-plane secret access during builds.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `security/security-model` -> `main`
- **PR Title:** `docs(security): add SECURITY_MODEL.md`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(security): add docs/security/SECURITY_MODEL.md` under `docs/security/SECURITY_MODEL.md` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 25. Author STRIDE Threat Model

**Roadmap Reference:** `Phase 0 - Item 25` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(security): add docs/security/THREAT_MODEL.md`
- **Labels:** `type:security`, `phase:0-foundation`, `module:security`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `3 Story Points`
- **Component:** `docs/security/THREAT_MODEL.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Actor["User / Agent / Token"] --> Target["docs/security/THREAT_MODEL.md"]
    Target --> Guard["RBAC / Vault / Redaction"]
    Guard -->|"Authorized & Audited"| Audit["audit_events"]
```

- **Problem Statement:**
  Complete STRIDE threat analysis covering SSH keys, BuildKit runners, webhooks, MCP server, and homelab NAT tunnels. Without a dedicated, well-bounded implementation in `docs/security/THREAT_MODEL.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `docs/security/THREAT_MODEL.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Every threat maps to concrete mitigations and test cases.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `security/threat-model` -> `main`
- **PR Title:** `docs(security): add STRIDE THREAT_MODEL.md`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(security): add docs/security/THREAT_MODEL.md` under `docs/security/THREAT_MODEL.md` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 26. Author Access Control & MCP Permission Spec

**Roadmap Reference:** `Phase 0 - Item 26` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(security): add docs/security/ACCESS_CONTROL.md`
- **Labels:** `type:security`, `phase:0-foundation`, `module:security`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `3 Story Points`
- **Component:** `docs/security/ACCESS_CONTROL.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Actor["User / Agent / Token"] --> Target["docs/security/ACCESS_CONTROL.md"]
    Target --> Guard["RBAC / Vault / Redaction"]
    Guard -->|"Authorized & Audited"| Audit["audit_events"]
```

- **Problem Statement:**
  Define RBAC roles, API token scoping, audit events, and MCP authorization (read-only default, scoped writes). Without a dedicated, well-bounded implementation in `docs/security/ACCESS_CONTROL.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `docs/security/ACCESS_CONTROL.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Permission matrix covers Dashboard, CLI, REST API, and MCP.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `security/access-control` -> `main`
- **PR Title:** `docs(security): add RBAC and MCP ACCESS_CONTROL.md`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(security): add docs/security/ACCESS_CONTROL.md` under `docs/security/ACCESS_CONTROL.md` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 27. Define Developer Setup Guide

**Roadmap Reference:** `Phase 0 - Item 27` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(dev): add docs/development/SETUP.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:high`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `3 Story Points`
- **Component:** `docs/development/SETUP.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["docs/development/SETUP.md"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Document local toolchain setup (Go, Node.js, Docker, SQLite, PostgreSQL) across Linux, macOS, and Windows WSL2. Without a dedicated, well-bounded implementation in `docs/development/SETUP.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `docs/development/SETUP.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Verified on a clean developer environment.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/dev-setup` -> `main`
- **PR Title:** `docs(dev): add local development SETUP.md`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(dev): add docs/development/SETUP.md` under `docs/development/SETUP.md` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 28. Define Coding Standards

**Roadmap Reference:** `Phase 0 - Item 28` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(dev): add docs/development/CODING_STANDARDS.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:medium`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `2 Story Points`
- **Component:** `docs/development/CODING_STANDARDS.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["docs/development/CODING_STANDARDS.md"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Document Go/TypeScript style rules, error wrapping, linting, and commit/PR conventions. Without a dedicated, well-bounded implementation in `docs/development/CODING_STANDARDS.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `docs/development/CODING_STANDARDS.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Includes linter configs (`golangci-lint`, `eslint`) references.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/coding-standards` -> `main`
- **PR Title:** `docs(dev): add CODING_STANDARDS.md`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(dev): add docs/development/CODING_STANDARDS.md` under `docs/development/CODING_STANDARDS.md` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 29. Define Testing Strategy & Resource Budgets

**Roadmap Reference:** `Phase 0 - Item 29` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(dev): add docs/development/TESTING.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:high`, `homelab`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `3 Story Points`
- **Component:** `docs/development/TESTING.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["docs/development/TESTING.md"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Define unit, dual-DB integration, Docker E2E tests, and idle-memory benchmark methodology (sub-512 MB to 1 GB target). Without a dedicated, well-bounded implementation in `docs/development/TESTING.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `docs/development/TESTING.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Clearly frames idle memory target as a benchmarked engineering goal.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/testing-strategy` -> `main`
- **PR Title:** `docs(dev): add TESTING.md and resource budget plan`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(dev): add docs/development/TESTING.md` under `docs/development/TESTING.md` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 30. Configure GitHub Actions DCO & Docs Lint CI

**Roadmap Reference:** `Phase 0 - Item 30` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `ci(github): add .github/workflows/dco.yml and docs-lint.yml`
- **Labels:** `type:chore`, `phase:0-foundation`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `3 Story Points`
- **Component:** `.github/workflows/dco.yml`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target[".github/workflows/dco.yml"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Enforce DCO `Signed-off-by` on all PR commits and run Markdown/link checks on docs changes. Without a dedicated, well-bounded implementation in `.github/workflows/dco.yml`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `.github/workflows/dco.yml` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Unsigned commits fail the DCO check with clear remediation instructions.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `ci/dco-docs-lint` -> `main`
- **PR Title:** `ci(github): add DCO and docs lint workflows`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `ci(github): add .github/workflows/dco.yml and docs-lint.yml` under `.github/workflows/dco.yml` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 31. Document Infrastructure Provider Contracts

**Roadmap Reference:** `Phase 0 - Item 31` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(integrations): add docs/integrations/PROVIDERS.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `module:infra`, `gsoc-candidate`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `3 Story Points`
- **Component:** `docs/integrations/PROVIDERS.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Control["Control Plane"] --> Target["docs/integrations/PROVIDERS.md"]
    Target --> Channel["SSH / mTLS Agent / Provider API"]
    Channel -->|"Health & Routing"| Host["Target Infrastructure"]
```

- **Problem Statement:**
  Define Go interfaces for Server, DNS, Tunnel (Cloudflare optional), and Storage providers. Without a dedicated, well-bounded implementation in `docs/integrations/PROVIDERS.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `docs/integrations/PROVIDERS.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Ensures Cloudflare remains strictly optional.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/providers-contract` -> `main`
- **PR Title:** `docs(integrations): add PROVIDERS.md contract spec`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(integrations): add docs/integrations/PROVIDERS.md` under `docs/integrations/PROVIDERS.md` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 32. Document Plugin Architecture Contract

**Roadmap Reference:** `Phase 0 - Item 32` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(integrations): add docs/integrations/PLUGINS.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `module:dx`, `gsoc-candidate`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `3 Story Points`
- **Component:** `docs/integrations/PLUGINS.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["docs/integrations/PLUGINS.md"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Define plugin lifecycle, permission boundaries, and compatibility versioning rules. Without a dedicated, well-bounded implementation in `docs/integrations/PLUGINS.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `docs/integrations/PLUGINS.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Forbids plugins from bypassing platform RBAC or secret isolation.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/plugins-contract` -> `main`
- **PR Title:** `docs(integrations): add PLUGINS.md contract spec`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(integrations): add docs/integrations/PLUGINS.md` under `docs/integrations/PLUGINS.md` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 33. Document MCP Server Contract

**Roadmap Reference:** `Phase 0 - Item 33` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(integrations): add docs/integrations/MCP.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `module:dx`, `gsoc-candidate`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `3 Story Points`
- **Component:** `docs/integrations/MCP.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["docs/integrations/MCP.md"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Specify the built-in MCP server tool surface, read-only default, scoped write rules, and audit logging. Without a dedicated, well-bounded implementation in `docs/integrations/MCP.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `docs/integrations/MCP.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Aligns with `ACCESS_CONTROL.md` and PDD v3.1 Section 7.1.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/mcp-contract` -> `main`
- **PR Title:** `docs(integrations): add MCP.md specification`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(integrations): add docs/integrations/MCP.md` under `docs/integrations/MCP.md` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 34. Define Release Process

**Roadmap Reference:** `Phase 0 - Item 34` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(dev): add docs/development/RELEASE_PROCESS.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `3 Story Points`
- **Component:** `docs/development/RELEASE_PROCESS.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["docs/development/RELEASE_PROCESS.md"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Document SemVer tagging, changelog updates, checksums, and milestone release gates. Without a dedicated, well-bounded implementation in `docs/development/RELEASE_PROCESS.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `docs/development/RELEASE_PROCESS.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Includes reproducible binary build checklist.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/release-process` -> `main`
- **PR Title:** `docs(dev): add RELEASE_PROCESS.md`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(dev): add docs/development/RELEASE_PROCESS.md` under `docs/development/RELEASE_PROCESS.md` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 35. Add Installation & Server Setup Guides

**Roadmap Reference:** `Phase 0 - Item 35` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(ops): add INSTALLATION.md and SERVER_SETUP.md stubs`
- **Labels:** `type:docs`, `phase:0-foundation`, `homelab`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `2 Story Points`
- **Component:** `INSTALLATION.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["INSTALLATION.md"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Create `docs/deployment/INSTALLATION.md` and `SERVER_SETUP.md` covering Linux prerequisites and SSH setup. Without a dedicated, well-bounded implementation in `INSTALLATION.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `INSTALLATION.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Clear supported OS/arch matrix included.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/install-server-guides` -> `main`
- **PR Title:** `docs(ops): add INSTALLATION.md and SERVER_SETUP.md`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(ops): add INSTALLATION.md and SERVER_SETUP.md stubs` under `INSTALLATION.md` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 36. Add Homelab & Troubleshooting Guides

**Roadmap Reference:** `Phase 0 - Item 36` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(ops): add HOMELAB.md and TROUBLESHOOTING.md`
- **Labels:** `type:docs`, `phase:0-foundation`, `homelab`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `2 Story Points`
- **Component:** `HOMELAB.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["HOMELAB.md"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Document local-first homelab setups (mini PCs, NAT traversal, local DNS) and common troubleshooting steps. Without a dedicated, well-bounded implementation in `HOMELAB.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `HOMELAB.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Covers NAT-restricted environments without public IPs.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/homelab-troubleshooting` -> `main`
- **PR Title:** `docs(ops): add HOMELAB.md and TROUBLESHOOTING.md`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(ops): add HOMELAB.md and TROUBLESHOOTING.md` under `HOMELAB.md` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 37. Document Public Website Policies

**Roadmap Reference:** `Phase 0 - Item 37` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `docs(website): add WEBSITE_SCOPE, REVIEW_POLICY, FEEDBACK_POLICY, and PRIVACY`
- **Labels:** `type:docs`, `phase:0-foundation`, `module:website`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `3 Story Points`
- **Component:** `website/`

**Architecture Flow:**
```mermaid
flowchart LR
    Visitor["Public User / Reviewer"] --> Target["website/"]
    Target --> Policy["Moderation & Privacy Checks"]
    Policy -->|"Static / Pages"| Site["GitHub Pages Output"]
```

- **Problem Statement:**
  Publish governance and moderation policies under `docs/website/` per PDD v3.1 Section 12. Without a dedicated, well-bounded implementation in `website/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `website/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Prohibits publishing private info without consent and prohibits fake ratings.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/website-policies` -> `main`
- **PR Title:** `docs(website): add website scope, review, feedback, and privacy policies`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(website): add WEBSITE_SCOPE, REVIEW_POLICY, FEEDBACK_POLICY, and PRIVACY` under `website/` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 38. Launch Initial Public GitHub Pages Website

**Roadmap Reference:** `Phase 0 - Item 38` (`docs/product/issues/phase-0.md`)

#### Issue Specification
- **Title:** `feat(website): create initial website/ static site and GitHub Pages workflow`
- **Labels:** `type:feature`, `phase:0-foundation`, `module:website`, `priority:medium`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 0: Project Foundation & Architecture`
- **Estimate:** `3 Story Points`
- **Component:** `website/`

**Architecture Flow:**
```mermaid
flowchart LR
    Visitor["Public User / Reviewer"] --> Target["website/"]
    Target --> Policy["Moderation & Privacy Checks"]
    Policy -->|"Static / Pages"| Site["GitHub Pages Output"]
```

- **Problem Statement:**
  Build the initial static GitHub Pages site under `website/` linking to canonical docs and initial feedback/enquiry links. Without a dedicated, well-bounded implementation in `website/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `website/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Deploys cleanly via `.github/workflows/pages.yml` with zero backend dependency.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/github-pages-site` -> `main`
- **PR Title:** `feat(website): launch initial public GitHub Pages site`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(website): create initial website/ static site and GitHub Pages workflow` under `website/` to satisfy Phase 0 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).
