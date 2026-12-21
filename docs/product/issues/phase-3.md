# Phase 3: Developer Tooling & CI/CD (46 Atomic Issue + PR Pairs)

**Milestone:** `Phase 3: Developer Tooling & CI/CD`  
**Target Window:** Oct 2027 - Dec 2027  
**Goal:** Versioned REST API + OpenAPI, `autodeploy` CLI, GitLab/Bitbucket, multi-stage pipelines, build caching, PR previews, built-in MCP server, and pluggable build adapters.

```mermaid
flowchart LR
    CLI["autodeploy CLI"] --> API["/api/v1 REST API"]
    MCP["Built-in MCP Server"] --> API
    Git["GitHub / GitLab / Bitbucket"] --> Pipe["Multi-Stage Pipeline DAG"]
    Pipe --> Cache["BuildKit Cache + Artifacts"]
    Pipe --> Preview["PR Preview Envs"]
    Pipe --> Adapter["Pluggable BuildAdapters"]
```

---

### 1. Standardize `/api/v1` Router & Error Envelope

**Roadmap Reference:** `Phase 3 - Item 1` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(dx): standardize /api/v1 versioned REST router and error schema`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `5 Story Points`
- **Component:** `internal/api/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["internal/api/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Consolidate endpoints under `/api/v1` with consistent JSON error codes, request IDs, and cursor/page pagination. Without a dedicated, well-bounded implementation in `internal/api/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/api/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Dashboard and CLI use the exact same `/api/v1` contract.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/rest-api-v1-router` -> `main`
- **PR Title:** `feat(dx): standardize /api/v1 REST router and error envelope`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): standardize /api/v1 versioned REST router and error schema` under `internal/api/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 2. Generate OpenAPI 3.1 Specification

**Roadmap Reference:** `Phase 3 - Item 2` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `docs(dx): generate machine-readable OpenAPI 3.1 spec`
- **Labels:** `type:docs`, `phase:3-cicd-dx`, `module:dx`, `priority:high`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `3 Story Points`
- **Component:** `internal/api/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["internal/api/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Author/generate `docs/api/openapi.yaml` covering all `/api/v1` routes and validate it in CI. Without a dedicated, well-bounded implementation in `internal/api/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/api/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] OpenAPI schema lints cleanly in GitHub Actions.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/openapi-3-1-spec` -> `main`
- **PR Title:** `docs(dx): add validated OpenAPI 3.1 specification`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(dx): generate machine-readable OpenAPI 3.1 spec` under `internal/api/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 3. Serve Interactive API Reference UI

**Roadmap Reference:** `Phase 3 - Item 3` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(dx): serve interactive OpenAPI docs at /api/docs`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:medium`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `2 Story Points`
- **Component:** `internal/api/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["internal/api/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Embed lightweight API reference viewer served from `/api/docs`. Without a dedicated, well-bounded implementation in `internal/api/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/api/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Works offline without external CDN dependencies.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/interactive-api-docs` -> `main`
- **PR Title:** `feat(dx): serve offline-friendly OpenAPI docs`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): serve interactive OpenAPI docs at /api/docs` under `internal/api/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 4. Bootstrap `autodeploy` CLI Binary

**Roadmap Reference:** `Phase 3 - Item 4` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(dx): initialize cmd/autodeploy-cli with Cobra/flags and --json output`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:critical`, `gsoc-candidate`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `5 Story Points`
- **Component:** `cmd/autodeploy-cli/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["cmd/autodeploy-cli/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Create the developer CLI binary with global `--json`, `--quiet`, and `--context` flags. Without a dedicated, well-bounded implementation in `cmd/autodeploy-cli/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `cmd/autodeploy-cli/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Cross-compiles for Linux, macOS, and Windows.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/cli-bootstrap` -> `main`
- **PR Title:** `feat(dx): bootstrap autodeploy CLI binary`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): initialize cmd/autodeploy-cli with Cobra/flags and --json output` under `cmd/autodeploy-cli/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 5. Implement CLI `login`, `logout` & `context` Commands

**Roadmap Reference:** `Phase 3 - Item 5` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(dx): add CLI login, logout, and multi-server context switching`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `3 Story Points`
- **Component:** `cmd/autodeploy-cli/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["cmd/autodeploy-cli/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Store API tokens securely in `~/.config/autodeploy/config.yaml` (`0600`) and support multiple AutoDeploy instances. Without a dedicated, well-bounded implementation in `cmd/autodeploy-cli/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `cmd/autodeploy-cli/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Unit tests verify `0600` file permissions and context switching.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/cli-auth-contexts` -> `main`
- **PR Title:** `feat(dx): add CLI login and context management`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): add CLI login, logout, and multi-server context switching` under `cmd/autodeploy-cli/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 6. Implement CLI `apps` & `deploy` Commands

**Roadmap Reference:** `Phase 3 - Item 6` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(dx): add CLI apps list/inspect and deploy trigger with live status`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:high`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `3 Story Points`
- **Component:** `cmd/autodeploy-cli/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["cmd/autodeploy-cli/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Trigger deployments from terminal/CI, wait for readiness completion, and return non-zero exit codes on failure. Without a dedicated, well-bounded implementation in `cmd/autodeploy-cli/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `cmd/autodeploy-cli/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] `--wait` polls/streams until active or rolled back.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/cli-apps-deploy` -> `main`
- **PR Title:** `feat(dx): add CLI apps and deploy commands`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): add CLI apps list/inspect and deploy trigger with live status` under `cmd/autodeploy-cli/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 7. Implement CLI `logs`, `status` & `rollback` Commands

**Roadmap Reference:** `Phase 3 - Item 7` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(dx): add CLI logs, status, and rollback commands`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:high`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `3 Story Points`
- **Component:** `cmd/autodeploy-cli/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["cmd/autodeploy-cli/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Query app health, inspect logs with filters, and execute instant rollbacks from the CLI. Without a dedicated, well-bounded implementation in `cmd/autodeploy-cli/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `cmd/autodeploy-cli/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Supports `--json` for CI scripting.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/cli-logs-rollback` -> `main`
- **PR Title:** `feat(dx): add CLI logs, status, and rollback commands`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): add CLI logs, status, and rollback commands` under `cmd/autodeploy-cli/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 8. Implement CLI Shell Completions (Bash, Zsh, Fish, PowerShell)

**Roadmap Reference:** `Phase 3 - Item 8` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(dx): add CLI shell completion generation`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:low`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `2 Story Points`
- **Component:** `cmd/autodeploy-cli/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["cmd/autodeploy-cli/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Add `autodeploy completion <shell>` for Bash, Zsh, Fish, and PowerShell. Without a dedicated, well-bounded implementation in `cmd/autodeploy-cli/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `cmd/autodeploy-cli/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Documented in CLI reference guide.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/cli-completions` -> `main`
- **PR Title:** `feat(dx): add CLI shell completions`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): add CLI shell completion generation` under `cmd/autodeploy-cli/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 9. Implement `autodeploy.yaml` Schema & Validator

**Roadmap Reference:** `Phase 3 - Item 9` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(dx): support declarative autodeploy.yaml repo config and validation`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `3 Story Points`
- **Component:** `autodeploy.yaml`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["autodeploy.yaml"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Allow repositories to version-control build, readiness probe, and pipeline settings in `autodeploy.yaml`. Without a dedicated, well-bounded implementation in `autodeploy.yaml`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `autodeploy.yaml` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] `autodeploy validate` reports exact field errors.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/autodeploy-yaml-schema` -> `main`
- **PR Title:** `feat(dx): add autodeploy.yaml schema and validator`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): support declarative autodeploy.yaml repo config and validation` under `autodeploy.yaml` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 10. Implement GitLab OAuth/PAT Connection

**Roadmap Reference:** `Phase 3 - Item 10` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(dx): add GitLab.com and self-hosted GitLab repository connection`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `3 Story Points`
- **Component:** `internal/api/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["internal/api/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Connect GitLab accounts/self-hosted instances and list repos/branches via GitLab API. Without a dedicated, well-bounded implementation in `internal/api/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/api/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Tokens encrypted at rest in secret vault.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/gitlab-connect` -> `main`
- **PR Title:** `feat(dx): add GitLab repository connection`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): add GitLab.com and self-hosted GitLab repository connection` under `internal/api/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 11. Implement GitLab Webhook Receiver

**Roadmap Reference:** `Phase 3 - Item 11` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(deployer): verify X-Gitlab-Token webhooks for push and MR events`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:deployer`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `3 Story Points`
- **Component:** `internal/deployer/`

**Architecture Flow:**
```mermaid
flowchart LR
    Trigger["Git / API / CLI Trigger"] --> Target["internal/deployer/"]
    Target --> Runner["Deployment Runner & Probes"]
    Runner -->|"State & Audit"| Store["SQLite / PostgreSQL"]
```

- **Problem Statement:**
  Verify GitLab webhook secrets and trigger commit-pinned deploys or MR previews. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Unit tests cover push and merge-request payloads.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/gitlab-webhooks` -> `main`
- **PR Title:** `feat(deployer): add GitLab webhook receiver`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): verify X-Gitlab-Token webhooks for push and MR events` under `internal/deployer/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 12. Implement Bitbucket Cloud Connection

**Roadmap Reference:** `Phase 3 - Item 12` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(dx): add Bitbucket Cloud repository authorization and listing`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:medium`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `3 Story Points`
- **Component:** `internal/api/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["internal/api/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Support Bitbucket OAuth/app passwords and repository listing. Without a dedicated, well-bounded implementation in `internal/api/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/api/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Mocked Bitbucket API tests pass in CI.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/bitbucket-connect` -> `main`
- **PR Title:** `feat(dx): add Bitbucket repository connection`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): add Bitbucket Cloud repository authorization and listing` under `internal/api/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 13. Implement Bitbucket Webhook Receiver

**Roadmap Reference:** `Phase 3 - Item 13` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(deployer): add Bitbucket signed webhook verification and triggers`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:deployer`, `priority:medium`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `3 Story Points`
- **Component:** `internal/deployer/`

**Architecture Flow:**
```mermaid
flowchart LR
    Trigger["Git / API / CLI Trigger"] --> Target["internal/deployer/"]
    Target --> Runner["Deployment Runner & Probes"]
    Runner -->|"State & Audit"| Store["SQLite / PostgreSQL"]
```

- **Problem Statement:**
  Verify Bitbucket webhook signatures and enqueue commit-pinned deployments. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Unit tests cover push and PR events.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/bitbucket-webhooks` -> `main`
- **PR Title:** `feat(deployer): add Bitbucket webhook receiver`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): add Bitbucket signed webhook verification and triggers` under `internal/deployer/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 14. Implement Pipeline Configuration & DAG Parser

**Roadmap Reference:** `Phase 3 - Item 14` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(deployer): parse and validate multi-stage pipeline DAGs`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:deployer`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `5 Story Points`
- **Component:** `internal/deployer/`

**Architecture Flow:**
```mermaid
flowchart LR
    Trigger["Git / API / CLI Trigger"] --> Target["internal/deployer/"]
    Target --> Runner["Deployment Runner & Probes"]
    Runner -->|"State & Audit"| Store["SQLite / PostgreSQL"]
```

- **Problem Statement:**
  Parse pipeline stages (`needs`, `when`, timeouts) and reject cyclic dependencies. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Cycle-detection unit tests pass.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/pipeline-dag-parser` -> `main`
- **PR Title:** `feat(deployer): add multi-stage pipeline DAG parser`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): parse and validate multi-stage pipeline DAGs` under `internal/deployer/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 15. Implement Pipeline Execution Engine

**Roadmap Reference:** `Phase 3 - Item 15` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(deployer): execute multi-stage pipelines with stage status tracking`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:deployer`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `5 Story Points`
- **Component:** `internal/deployer/`

**Architecture Flow:**
```mermaid
flowchart LR
    Trigger["Git / API / CLI Trigger"] --> Target["internal/deployer/"]
    Target --> Runner["Deployment Runner & Probes"]
    Runner -->|"State & Audit"| Store["SQLite / PostgreSQL"]
```

- **Problem Statement:**
  Run pipeline stages in dependency order, persisting per-stage logs, exit codes, and durations. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Failed upstream stage halts downstream stages cleanly.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/pipeline-execution-engine` -> `main`
- **PR Title:** `feat(deployer): implement multi-stage pipeline runner`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): execute multi-stage pipelines with stage status tracking` under `internal/deployer/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 16. Implement Isolated Pre-Deploy Test Stage

**Roadmap Reference:** `Phase 3 - Item 16` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(deployer): run automated test commands in isolated ephemeral containers`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:deployer`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `3 Story Points`
- **Component:** `internal/deployer/`

**Architecture Flow:**
```mermaid
flowchart LR
    Trigger["Git / API / CLI Trigger"] --> Target["internal/deployer/"]
    Target --> Runner["Deployment Runner & Probes"]
    Runner -->|"State & Audit"| Store["SQLite / PostgreSQL"]
```

- **Problem Statement:**
  Execute repo test suites before image promotion with resource limits and cleanup. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Test failure prevents deployment activation.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/pipeline-test-stage` -> `main`
- **PR Title:** `feat(deployer): add isolated pre-deploy test stage`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): run automated test commands in isolated ephemeral containers` under `internal/deployer/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 17. Implement Manual Deployment Approvals

**Roadmap Reference:** `Phase 3 - Item 17` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(deployer): add approval gates for protected environments`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:deployer`, `module:security`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `3 Story Points`
- **Component:** `internal/deployer/`

**Architecture Flow:**
```mermaid
flowchart LR
    Trigger["Git / API / CLI Trigger"] --> Target["internal/deployer/"]
    Target --> Runner["Deployment Runner & Probes"]
    Runner -->|"State & Audit"| Store["SQLite / PostgreSQL"]
```

- **Problem Statement:**
  Pause pipelines before production activation until an authorized Admin/Operator approves or rejects. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Approval identity and timestamp logged in `audit_events`.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/deployment-approval-gates` -> `main`
- **PR Title:** `feat(deployer): add manual deployment approval gates`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): add approval gates for protected environments` under `internal/deployer/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 18. Implement BuildKit Persistent Layer Caching

**Roadmap Reference:** `Phase 3 - Item 18` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(runtime): implement bounded BuildKit layer and mount caching`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:runtime`, `priority:high`, `gsoc-candidate`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `3 Story Points`
- **Component:** `internal/runtime/`

**Architecture Flow:**
```mermaid
flowchart LR
    Deployer["Deployer Orchestrator"] --> Target["internal/runtime/"]
    Target --> Docker["Docker / BuildKit Engine"]
    Docker -->|"Isolated Image / Container"| Node["Target Linux Host"]
```

- **Problem Statement:**
  Enable BuildKit cache mounts and local/registry cache import/export with LRU disk bounds. Without a dedicated, well-bounded implementation in `internal/runtime/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/runtime/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Cache stays within configured max-GB limit.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/buildkit-layer-cache` -> `main`
- **PR Title:** `feat(runtime): implement bounded BuildKit caching`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(runtime): implement bounded BuildKit layer and mount caching` under `internal/runtime/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 19. Implement Build Artifact Storage & Checksums

**Roadmap Reference:** `Phase 3 - Item 19` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(runtime): store build artifacts with SHA-256 checksums and retention`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:runtime`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `3 Story Points`
- **Component:** `internal/runtime/`

**Architecture Flow:**
```mermaid
flowchart LR
    Deployer["Deployer Orchestrator"] --> Target["internal/runtime/"]
    Target --> Docker["Docker / BuildKit Engine"]
    Docker -->|"Isolated Image / Container"| Node["Target Linux Host"]
```

- **Problem Statement:**
  Archive build manifests/artifacts with SHA-256 verification and automatic retention pruning. Without a dedicated, well-bounded implementation in `internal/runtime/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/runtime/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Download endpoint enforces RBAC.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/build-artifact-store` -> `main`
- **PR Title:** `feat(runtime): implement build artifact storage and pruning`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(runtime): store build artifacts with SHA-256 checksums and retention` under `internal/runtime/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 20. Implement PR/MR Preview Environments

**Roadmap Reference:** `Phase 3 - Item 20` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(deployer): spin up isolated PR preview environments and subdomains`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:deployer`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `3 Story Points`
- **Component:** `internal/deployer/`

**Architecture Flow:**
```mermaid
flowchart LR
    Trigger["Git / API / CLI Trigger"] --> Target["internal/deployer/"]
    Target --> Runner["Deployment Runner & Probes"]
    Runner -->|"State & Audit"| Store["SQLite / PostgreSQL"]
```

- **Problem Statement:**
  Deploy isolated preview containers (`pr-<id>.preview.domain`) on pull request open/update. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Previews never share production env vars or volumes.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/pr-preview-envs` -> `main`
- **PR Title:** `feat(deployer): implement PR preview environments`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): spin up isolated PR preview environments and subdomains` under `internal/deployer/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 21. Implement PR Preview Auto-Teardown

**Roadmap Reference:** `Phase 3 - Item 21` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(deployer): tear down PR preview containers and routes on close/merge`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:deployer`, `priority:high`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `3 Story Points`
- **Component:** `internal/deployer/`

**Architecture Flow:**
```mermaid
flowchart LR
    Trigger["Git / API / CLI Trigger"] --> Target["internal/deployer/"]
    Target --> Runner["Deployment Runner & Probes"]
    Runner -->|"State & Audit"| Store["SQLite / PostgreSQL"]
```

- **Problem Statement:**
  Clean up preview containers, proxy routes, and temp images automatically when a PR closes or merges. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Zero orphan containers or stale proxy routes left behind.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/pr-preview-teardown` -> `main`
- **PR Title:** `feat(deployer): add automatic PR preview teardown`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): tear down PR preview containers and routes on close/merge` under `internal/deployer/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 22. Build Pipeline Stage & Approval UI

**Roadmap Reference:** `Phase 3 - Item 22` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(dx): build pipeline stage DAG viewer and approval UI`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `3 Story Points`
- **Component:** `web/src/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["web/src/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Display pipeline stages, per-stage logs, and approve/reject buttons in the dashboard. Without a dedicated, well-bounded implementation in `web/src/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `web/src/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Hides approval buttons for non-authorized roles.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/pipeline-stage-ui` -> `main`
- **PR Title:** `feat(dx): build pipeline stage and approval UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): build pipeline stage DAG viewer and approval UI` under `web/src/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 23. Build PR Previews List UI

**Roadmap Reference:** `Phase 3 - Item 23` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(dx): build active PR preview environments panel in UI`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:low`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `2 Story Points`
- **Component:** `web/src/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["web/src/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  List active PR previews with preview URL, commit SHA, and manual teardown button. Without a dedicated, well-bounded implementation in `web/src/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `web/src/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Links directly to source PR.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/pr-previews-ui` -> `main`
- **PR Title:** `feat(dx): build active PR previews UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): build active PR preview environments panel in UI` under `web/src/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 24. Implement Built-In MCP Server Transport & Auth

**Roadmap Reference:** `Phase 3 - Item 24` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(dx): implement MCP server transport with token auth and RBAC`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `module:security`, `priority:critical`, `gsoc-candidate`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `5 Story Points`
- **Component:** `internal/security/`

**Architecture Flow:**
```mermaid
flowchart LR
    Actor["User / Agent / Token"] --> Target["internal/security/"]
    Target --> Guard["RBAC / Vault / Redaction"]
    Guard -->|"Authorized & Audited"| Audit["audit_events"]
```

- **Problem Statement:**
  Implement the Model Context Protocol server reusing AutoDeploy's auth, RBAC, and audit middleware. Without a dedicated, well-bounded implementation in `internal/security/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/security/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Default mode is read-only; write tools disabled unless explicitly granted.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/mcp-transport-auth` -> `main`
- **PR Title:** `feat(dx): implement MCP server transport and auth`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): implement MCP server transport with token auth and RBAC` under `internal/security/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 25. Add MCP Read Tools: Apps & Servers

**Roadmap Reference:** `Phase 3 - Item 25` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(dx): add read-only MCP tools list_apps, get_app, list_servers`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:high`, `gsoc-candidate`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `3 Story Points`
- **Component:** `internal/mcp/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["internal/mcp/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Expose structured JSON inspection tools for applications and servers over MCP. Without a dedicated, well-bounded implementation in `internal/mcp/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/mcp/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Enforces per-app RBAC permissions.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/mcp-tools-apps-servers` -> `main`
- **PR Title:** `feat(dx): add MCP read tools for apps and servers`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): add read-only MCP tools list_apps, get_app, list_servers` under `internal/mcp/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 26. Add MCP Read Tools: Health, History & Redacted Logs

**Roadmap Reference:** `Phase 3 - Item 26` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(dx): add read-only MCP tools get_health, get_history, search_logs`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:high`, `gsoc-candidate`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `3 Story Points`
- **Component:** `internal/mcp/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["internal/mcp/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Allow AI tools to inspect health status, deployment history, and secret-redacted logs safely. Without a dedicated, well-bounded implementation in `internal/mcp/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/mcp/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Secret redaction verified in MCP integration tests.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/mcp-tools-logs-health` -> `main`
- **PR Title:** `feat(dx): add MCP read tools for health, history, logs`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): add read-only MCP tools get_health, get_history, search_logs` under `internal/mcp/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 27. Add Scoped MCP Write Tools with Audit Trail

**Roadmap Reference:** `Phase 3 - Item 27` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(security): add scoped MCP write tools (deploy, restart, rollback)`
- **Labels:** `type:security`, `phase:3-cicd-dx`, `module:security`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `3 Story Points`
- **Component:** `internal/security/`

**Architecture Flow:**
```mermaid
flowchart LR
    Actor["User / Agent / Token"] --> Target["internal/security/"]
    Target --> Guard["RBAC / Vault / Redaction"]
    Guard -->|"Authorized & Audited"| Audit["audit_events"]
```

- **Problem Statement:**
  Add explicit opt-in MCP write tools gated by scoped token permissions and confirmation metadata. Without a dedicated, well-bounded implementation in `internal/security/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/security/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Every MCP write records actor, token ID, and args in `audit_events`.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `security/mcp-scoped-writes` -> `main`
- **PR Title:** `feat(security): add scoped MCP write tools with audit trail`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(security): add scoped MCP write tools (deploy, restart, rollback)` under `internal/security/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 28. Define `BuildAdapter` Interface

**Roadmap Reference:** `Phase 3 - Item 28` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(runtime): extract pluggable BuildAdapter interface`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:runtime`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `3 Story Points`
- **Component:** `internal/runtime/`

**Architecture Flow:**
```mermaid
flowchart LR
    Deployer["Deployer Orchestrator"] --> Target["internal/runtime/"]
    Target --> Docker["Docker / BuildKit Engine"]
    Docker -->|"Isolated Image / Container"| Node["Target Linux Host"]
```

- **Problem Statement:**
  Define `BuildAdapter` (`Detect`, `Validate`, `Build`) and refactor the Dockerfile builder onto it. Without a dedicated, well-bounded implementation in `internal/runtime/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/runtime/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] All existing Phase 1 build tests pass via `BuildAdapter`.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/build-adapter-interface` -> `main`
- **PR Title:** `feat(runtime): extract pluggable BuildAdapter interface`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(runtime): extract pluggable BuildAdapter interface` under `internal/runtime/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 29. Add Runtime Detector: Static Website

**Roadmap Reference:** `Phase 3 - Item 29` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(runtime): add project detector for static HTML/CSS/JS sites`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:runtime`, `priority:medium`, `good first issue`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `2 Story Points`
- **Component:** `internal/runtime/`

**Architecture Flow:**
```mermaid
flowchart LR
    Deployer["Deployer Orchestrator"] --> Target["internal/runtime/"]
    Target --> Docker["Docker / BuildKit Engine"]
    Docker -->|"Isolated Image / Container"| Node["Target Linux Host"]
```

- **Problem Statement:**
  Detect static site roots (`index.html`, `dist/`, `public/`) and generate default Nginx runtime config. Without a dedicated, well-bounded implementation in `internal/runtime/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/runtime/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Unit tests cover SPA vs static HTML projects.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/detector-static-site` -> `main`
- **PR Title:** `feat(runtime): add static website project detector`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(runtime): add project detector for static HTML/CSS/JS sites` under `internal/runtime/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 30. Add Runtime Detector: Node.js / React / Vite

**Roadmap Reference:** `Phase 3 - Item 30` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(runtime): add project detector for Node.js, React, and Vite`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:runtime`, `priority:medium`, `good first issue`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `2 Story Points`
- **Component:** `internal/runtime/`

**Architecture Flow:**
```mermaid
flowchart LR
    Deployer["Deployer Orchestrator"] --> Target["internal/runtime/"]
    Target --> Docker["Docker / BuildKit Engine"]
    Docker -->|"Isolated Image / Container"| Node["Target Linux Host"]
```

- **Problem Statement:**
  Inspect `package.json` and lockfiles (`npm`, `pnpm`, `yarn`, `bun`) to infer build/start commands. Without a dedicated, well-bounded implementation in `internal/runtime/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/runtime/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Unit tests cover Vite, Next.js, and Express layouts.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/detector-nodejs` -> `main`
- **PR Title:** `feat(runtime): add Node.js and React/Vite detector`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(runtime): add project detector for Node.js, React, and Vite` under `internal/runtime/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 31. Add Runtime Detector: Go

**Roadmap Reference:** `Phase 3 - Item 31` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(runtime): add project detector for Go modules`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:runtime`, `priority:medium`, `good first issue`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `2 Story Points`
- **Component:** `internal/runtime/`

**Architecture Flow:**
```mermaid
flowchart LR
    Deployer["Deployer Orchestrator"] --> Target["internal/runtime/"]
    Target --> Docker["Docker / BuildKit Engine"]
    Docker -->|"Isolated Image / Container"| Node["Target Linux Host"]
```

- **Problem Statement:**
  Detect `go.mod` and `cmd/` entrypoints and infer multi-stage Alpine/distroless build defaults. Without a dedicated, well-bounded implementation in `internal/runtime/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/runtime/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Unit tests cover single-package and `cmd/` layouts.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/detector-golang` -> `main`
- **PR Title:** `feat(runtime): add Go project detector`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(runtime): add project detector for Go modules` under `internal/runtime/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 32. Add Runtime Detector: Python

**Roadmap Reference:** `Phase 3 - Item 32` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(runtime): add project detector for Python (pip, uv, Poetry)`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:runtime`, `priority:medium`, `good first issue`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `2 Story Points`
- **Component:** `internal/runtime/`

**Architecture Flow:**
```mermaid
flowchart LR
    Deployer["Deployer Orchestrator"] --> Target["internal/runtime/"]
    Target --> Docker["Docker / BuildKit Engine"]
    Docker -->|"Isolated Image / Container"| Node["Target Linux Host"]
```

- **Problem Statement:**
  Detect `pyproject.toml` and `requirements.txt` for FastAPI, Flask, and Django apps. Without a dedicated, well-bounded implementation in `internal/runtime/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/runtime/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Unit tests cover `uv`, `poetry`, and `pip`.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/detector-python` -> `main`
- **PR Title:** `feat(runtime): add Python project detector`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(runtime): add project detector for Python (pip, uv, Poetry)` under `internal/runtime/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 33. Add Runtime Detector: PHP / Laravel

**Roadmap Reference:** `Phase 3 - Item 33` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(runtime): add project detector for PHP and Laravel`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:runtime`, `priority:low`, `good first issue`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `2 Story Points`
- **Component:** `internal/runtime/`

**Architecture Flow:**
```mermaid
flowchart LR
    Deployer["Deployer Orchestrator"] --> Target["internal/runtime/"]
    Target --> Docker["Docker / BuildKit Engine"]
    Docker -->|"Isolated Image / Container"| Node["Target Linux Host"]
```

- **Problem Statement:**
  Detect `composer.json` and `artisan` to infer PHP-FPM/Nginx build defaults. Without a dedicated, well-bounded implementation in `internal/runtime/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/runtime/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Unit tests cover standard PHP and Laravel repos.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/detector-php-laravel` -> `main`
- **PR Title:** `feat(runtime): add PHP and Laravel detector`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(runtime): add project detector for PHP and Laravel` under `internal/runtime/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 34. Evaluate Railpack vs Nixpacks (ADR)

**Roadmap Reference:** `Phase 3 - Item 34` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `docs(adr): benchmark Railpack vs Nixpacks and record buildpack ADR`
- **Labels:** `type:adr`, `phase:3-cicd-dx`, `module:runtime`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `3 Story Points`
- **Component:** `internal/runtime/`

**Architecture Flow:**
```mermaid
flowchart LR
    Deployer["Deployer Orchestrator"] --> Target["internal/runtime/"]
    Target --> Docker["Docker / BuildKit Engine"]
    Docker -->|"Isolated Image / Container"| Node["Target Linux Host"]
```

- **Problem Statement:**
  Benchmark Railpack and Nixpacks on build speed, image size, and homelab RAM usage before committing. Without a dedicated, well-bounded implementation in `internal/runtime/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/runtime/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] ADR documents security isolation and offline cache behavior.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/adr-railpack-nixpacks` -> `main`
- **PR Title:** `docs(adr): evaluate Railpack vs Nixpacks`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(adr): benchmark Railpack vs Nixpacks and record buildpack ADR` under `internal/runtime/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 35. Prototype Selected Zero-Dockerfile Build Adapter

**Roadmap Reference:** `Phase 3 - Item 35` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(runtime): implement prototype zero-Dockerfile BuildAdapter`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:runtime`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `3 Story Points`
- **Component:** `internal/runtime/`

**Architecture Flow:**
```mermaid
flowchart LR
    Deployer["Deployer Orchestrator"] --> Target["internal/runtime/"]
    Target --> Docker["Docker / BuildKit Engine"]
    Docker -->|"Isolated Image / Container"| Node["Target Linux Host"]
```

- **Problem Statement:**
  Implement the selected buildpack adapter from the ADR under the same build isolation quotas. Without a dedicated, well-bounded implementation in `internal/runtime/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/runtime/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Enforces identical CPU/RAM/timeout bounds as Dockerfile builds.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/buildpack-adapter-proto` -> `main`
- **PR Title:** `feat(runtime): implement zero-Dockerfile BuildAdapter`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(runtime): implement prototype zero-Dockerfile BuildAdapter` under `internal/runtime/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 36. Add Docker Compose Deployment Adapter

**Roadmap Reference:** `Phase 3 - Item 36` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(runtime): support Docker Compose multi-container deployments`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:runtime`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `3 Story Points`
- **Component:** `internal/runtime/`

**Architecture Flow:**
```mermaid
flowchart LR
    Deployer["Deployer Orchestrator"] --> Target["internal/runtime/"]
    Target --> Docker["Docker / BuildKit Engine"]
    Docker -->|"Isolated Image / Container"| Node["Target Linux Host"]
```

- **Problem Statement:**
  Deploy `docker-compose.yml` stacks with readiness verification and env injection. Without a dedicated, well-bounded implementation in `internal/runtime/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/runtime/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Rejects unsafe privileged or host-network overrides unless explicitly permitted.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/docker-compose-adapter` -> `main`
- **PR Title:** `feat(runtime): add Docker Compose deployment adapter`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(runtime): support Docker Compose multi-container deployments` under `internal/runtime/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 37. Add Reusable CI/CD Pipeline Templates

**Roadmap Reference:** `Phase 3 - Item 37` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(dx): bundle starter CI/CD pipeline templates (Node, Go, Python)`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:low`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `2 Story Points`
- **Component:** `internal/api/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["internal/api/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Provide copy-ready `autodeploy.yaml` pipeline templates for common stacks. Without a dedicated, well-bounded implementation in `internal/api/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/api/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Validated with `autodeploy validate` in CI.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/cicd-starter-templates` -> `main`
- **PR Title:** `feat(dx): add starter CI/CD pipeline templates`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): bundle starter CI/CD pipeline templates (Node, Go, Python)` under `internal/api/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 38. Generate Typed Go API Client SDK Foundation

**Roadmap Reference:** `Phase 3 - Item 38` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(dx): generate typed Go SDK client from OpenAPI 3.1 spec`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:low`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `2 Story Points`
- **Component:** `cmd/autodeploy-cli/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["cmd/autodeploy-cli/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Generate `pkg/client` Go SDK deterministically from `openapi.yaml`. Without a dedicated, well-bounded implementation in `cmd/autodeploy-cli/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `cmd/autodeploy-cli/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] CI verifies generated code is up-to-date with `openapi.yaml`.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/go-sdk-foundation` -> `main`
- **PR Title:** `feat(dx): add generated Go API client SDK`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): generate typed Go SDK client from OpenAPI 3.1 spec` under `cmd/autodeploy-cli/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 39. Generate Typed TypeScript API Client SDK Foundation

**Roadmap Reference:** `Phase 3 - Item 39` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `feat(dx): generate typed TypeScript SDK client from OpenAPI 3.1 spec`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:low`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `2 Story Points`
- **Component:** `cmd/autodeploy-cli/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["cmd/autodeploy-cli/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Generate TypeScript client types/methods from `openapi.yaml` for dashboard and external tools. Without a dedicated, well-bounded implementation in `cmd/autodeploy-cli/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `cmd/autodeploy-cli/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Type-checks cleanly with `tsc --noEmit`.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/ts-sdk-foundation` -> `main`
- **PR Title:** `feat(dx): add generated TypeScript API client SDK`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): generate typed TypeScript SDK client from OpenAPI 3.1 spec` under `cmd/autodeploy-cli/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 40. Add CLI Documentation & Quickstart Guide

**Roadmap Reference:** `Phase 3 - Item 40` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `docs(dx): write autodeploy CLI reference and automation guide`
- **Labels:** `type:docs`, `phase:3-cicd-dx`, `module:dx`, `priority:medium`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `2 Story Points`
- **Component:** `cmd/autodeploy-cli/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["cmd/autodeploy-cli/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Document every CLI subcommand, exit codes, and GitHub Actions / GitLab CI usage examples. Without a dedicated, well-bounded implementation in `cmd/autodeploy-cli/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `cmd/autodeploy-cli/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Examples verified against actual CLI flags.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/cli-reference` -> `main`
- **PR Title:** `docs(dx): add CLI reference and CI automation guide`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(dx): write autodeploy CLI reference and automation guide` under `cmd/autodeploy-cli/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 41. Add MCP Integration Setup Guide (Claude, Cursor, Antigravity)

**Roadmap Reference:** `Phase 3 - Item 41` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `docs(integrations): write MCP client setup guide for AI coding tools`
- **Labels:** `type:docs`, `phase:3-cicd-dx`, `module:dx`, `priority:medium`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `2 Story Points`
- **Component:** `cmd/autodeploy-cli/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["cmd/autodeploy-cli/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Document configuring read-only vs scoped-write MCP tokens in compatible AI coding tools. Without a dedicated, well-bounded implementation in `cmd/autodeploy-cli/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `cmd/autodeploy-cli/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Highlights read-only default and audit logging.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/mcp-setup-guide` -> `main`
- **PR Title:** `docs(integrations): add MCP client setup guide`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(integrations): write MCP client setup guide for AI coding tools` under `cmd/autodeploy-cli/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 42. Add CLI E2E Integration Tests

**Roadmap Reference:** `Phase 3 - Item 42` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `test(dx): add CLI E2E tests against live test control plane`
- **Labels:** `type:chore`, `phase:3-cicd-dx`, `module:dx`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `3 Story Points`
- **Component:** `cmd/autodeploy-cli/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["cmd/autodeploy-cli/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Test `login`, `apps`, `deploy --wait`, `logs`, `rollback`, and `--json` output end-to-end. Without a dedicated, well-bounded implementation in `cmd/autodeploy-cli/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `cmd/autodeploy-cli/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Runs in GitHub Actions CI.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `test/cli-e2e` -> `main`
- **PR Title:** `test(dx): add CLI E2E integration tests`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `test(dx): add CLI E2E tests against live test control plane` under `cmd/autodeploy-cli/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 43. Add MCP Security & Authorization Tests

**Roadmap Reference:** `Phase 3 - Item 43` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `test(security): verify MCP read-only enforcement and audit logging`
- **Labels:** `type:security`, `phase:3-cicd-dx`, `module:security`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `3 Story Points`
- **Component:** `internal/security/`

**Architecture Flow:**
```mermaid
flowchart LR
    Actor["User / Agent / Token"] --> Target["internal/security/"]
    Target --> Guard["RBAC / Vault / Redaction"]
    Guard -->|"Authorized & Audited"| Audit["audit_events"]
```

- **Problem Statement:**
  Verify read-only MCP tokens cannot invoke write tools and secret values remain redacted. Without a dedicated, well-bounded implementation in `internal/security/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/security/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Negative authorization tests pass in CI.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `test/mcp-security` -> `main`
- **PR Title:** `test(security): add MCP authorization and redaction tests`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `test(security): verify MCP read-only enforcement and audit logging` under `internal/security/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 44. Add Pipeline & PR Preview E2E Tests

**Roadmap Reference:** `Phase 3 - Item 44` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `test(deployer): add E2E tests for multi-stage pipelines and PR previews`
- **Labels:** `type:chore`, `phase:3-cicd-dx`, `module:deployer`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `3 Story Points`
- **Component:** `internal/deployer/`

**Architecture Flow:**
```mermaid
flowchart LR
    Trigger["Git / API / CLI Trigger"] --> Target["internal/deployer/"]
    Target --> Runner["Deployment Runner & Probes"]
    Runner -->|"State & Audit"| Store["SQLite / PostgreSQL"]
```

- **Problem Statement:**
  Verify test stage failure blocks deploy, and PR close cleans up preview containers/routes. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Passes reliably in CI.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `test/pipelines-previews-e2e` -> `main`
- **PR Title:** `test(deployer): add pipeline and PR preview E2E tests`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `test(deployer): add E2E tests for multi-stage pipelines and PR previews` under `internal/deployer/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 45. Publish CLI Binary Release Workflow (GoReleaser)

**Roadmap Reference:** `Phase 3 - Item 45` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `chore(release): configure cross-platform CLI & server builds`
- **Labels:** `type:chore`, `phase:3-cicd-dx`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `3 Story Points`
- **Component:** `internal/core/`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["internal/core/"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Build reproducible Linux/macOS/Windows binaries with SHA-256 checksums on release tags. Without a dedicated, well-bounded implementation in `internal/core/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/core/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Dry-run release build passes in CI.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `chore/goreleaser-builds` -> `main`
- **PR Title:** `chore(release): configure cross-platform release builds`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `chore(release): configure cross-platform CLI & server builds` under `internal/core/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 46. Publish Phase 3 (`v0.4.0-beta`) Release Notes

**Roadmap Reference:** `Phase 3 - Item 46` (`docs/product/issues/phase-3.md`)

#### Issue Specification
- **Title:** `chore(release): prepare v0.4.0-beta changelog and milestone sign-off`
- **Labels:** `type:chore`, `phase:3-cicd-dx`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 3: Developer Tooling & CI/CD`
- **Estimate:** `3 Story Points`
- **Component:** `internal/core/`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["internal/core/"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Update `CHANGELOG.md` and verify Phase 3 exit criteria before tagging `v0.4.0-beta`. Without a dedicated, well-bounded implementation in `internal/core/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/core/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] All Phase 3 tests and OpenAPI checks pass.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `chore/release-v0-4-0-beta` -> `main`
- **PR Title:** `chore(release): prepare v0.4.0-beta changelog`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `chore(release): prepare v0.4.0-beta changelog and milestone sign-off` under `internal/core/` to satisfy Phase 3 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).
