# Phase 1: Core Deployment Engine (42 Atomic Issue + PR Pairs)

**Milestone:** `Phase 1: Core Deployment Engine`  
**Target Window:** Apr 2027 - Jun 2027  
**Goal:** Repeatable application deployment over SSH with isolated BuildKit builds, durable execution, readiness gating, and automatic rollback.

```mermaid
stateDiagram-v2
    [*] --> Queued
    Queued --> Building: Acquire App Lock
    Building --> Staging: BuildKit Image Ready
    Building --> Failed: Build Error / Timeout
    Staging --> Verifying: Container Started
    Verifying --> Active: Readiness Probes Pass
    Verifying --> RollingBack: Probes Fail
    RollingBack --> RolledBack: Previous Release Restored
```

---

### 1. Initialize Go Module & Entrypoint

**Roadmap Reference:** `Phase 1 - Item 1` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(core): initialize go.mod and cmd/autodeploy entrypoint`
- **Labels:** `type:feature`, `phase:1-engine`, `module:core`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
- **Estimate:** `5 Story Points`
- **Component:** `internal/core/`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["internal/core/"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Initialize `go.mod`, `cmd/autodeploy/main.go`, and graceful SIGINT/SIGTERM shutdown. Without a dedicated, well-bounded implementation in `internal/core/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/core/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] `go build ./cmd/autodeploy` succeeds cleanly.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/go-module-entrypoint` -> `main`
- **PR Title:** `feat(core): initialize Go module and entrypoint`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(core): initialize go.mod and cmd/autodeploy entrypoint` under `internal/core/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 2. Scaffold `internal/` Package Layout & Go CI

**Roadmap Reference:** `Phase 1 - Item 2` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `chore(ci): scaffold internal/ module packages and Go test/vet CI`
- **Labels:** `type:chore`, `phase:1-engine`, `module:core`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
- **Estimate:** `5 Story Points`
- **Component:** `internal/core/`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["internal/core/"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Create `internal/` package directories per `MODULES.md` and configure `.github/workflows/ci.yml` for `go vet` and `go test`. Without a dedicated, well-bounded implementation in `internal/core/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/core/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] CI runs on every PR targeting `main`.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `ci/go-package-scaffold` -> `main`
- **PR Title:** `chore(ci): scaffold internal packages and Go CI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `chore(ci): scaffold internal/ module packages and Go test/vet CI` under `internal/core/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 3. Implement Typed Configuration Loader

**Roadmap Reference:** `Phase 1 - Item 3` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(core): implement typed config loader with YAML/env overrides`
- **Labels:** `type:feature`, `phase:1-engine`, `module:core`, `priority:high`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Load and validate control-plane settings (DB driver/DSN, listen address, workdir, log level). Without a dedicated, well-bounded implementation in `internal/core/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/core/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Invalid config fails fast with clear errors and unit tests.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/config-loader` -> `main`
- **PR Title:** `feat(core): add typed configuration loader`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(core): implement typed config loader with YAML/env overrides` under `internal/core/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 4. Implement Structured JSON Logger

**Roadmap Reference:** `Phase 1 - Item 4` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(core): implement slog-based structured JSON logger`
- **Labels:** `type:feature`, `phase:1-engine`, `module:core`, `priority:high`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Configure structured JSON logging with request/deployment correlation IDs. Without a dedicated, well-bounded implementation in `internal/core/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/core/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Configurable log levels (`debug`, `info`, `warn`, `error`).
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/structured-logger` -> `main`
- **PR Title:** `feat(core): add slog JSON logger`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(core): implement slog-based structured JSON logger` under `internal/core/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 5. Implement Secret Redaction Middleware

**Roadmap Reference:** `Phase 1 - Item 5` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(security): add automatic secret redaction filter for logs`
- **Labels:** `type:security`, `phase:1-engine`, `module:security`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Strip registered secret values, tokens, and SSH private keys before any log line is written. Without a dedicated, well-bounded implementation in `internal/security/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/security/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Unit tests verify secrets never leak into log output.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `security/log-secret-redaction` -> `main`
- **PR Title:** `feat(security): add log secret redaction filter`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(security): add automatic secret redaction filter for logs` under `internal/security/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 6. Implement AES-256-GCM Secret Vault

**Roadmap Reference:** `Phase 1 - Item 6` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(security): implement AES-256-GCM secret encryption at rest`
- **Labels:** `type:security`, `phase:1-engine`, `module:security`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Encrypt SSH keys and sensitive credentials at rest before database persistence. Without a dedicated, well-bounded implementation in `internal/security/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/security/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Plaintext keys are never persisted or logged.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `security/aes-secret-vault` -> `main`
- **PR Title:** `feat(security): implement AES-256-GCM secret vault`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(security): implement AES-256-GCM secret encryption at rest` under `internal/security/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 7. Implement SQLite WAL Store

**Roadmap Reference:** `Phase 1 - Item 7` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(db): implement SQLite connection pool with WAL mode`
- **Labels:** `type:feature`, `phase:1-engine`, `module:db`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Configure SQLite driver with WAL mode, foreign keys, and busy timeout for single-node reliability. Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Concurrent read/write tests pass without `SQLITE_BUSY` failures.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/sqlite-wal-store` -> `main`
- **PR Title:** `feat(db): implement SQLite WAL store`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(db): implement SQLite connection pool with WAL mode` under `internal/store/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 8. Implement Embedded Versioned Migration Runner

**Roadmap Reference:** `Phase 1 - Item 8` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(db): implement embedded SQL migration runner`
- **Labels:** `type:feature`, `phase:1-engine`, `module:db`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Execute embedded SQL migrations idempotently on startup with schema version tracking. Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Supports status inspection and safe forward migrations.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/sql-migration-runner` -> `main`
- **PR Title:** `feat(db): add embedded SQL migration runner`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(db): implement embedded SQL migration runner` under `internal/store/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 9. Add Core Entity Schema Migrations

**Roadmap Reference:** `Phase 1 - Item 9` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(db): add 0001_initial_schema for servers, apps, deployments, releases`
- **Labels:** `type:feature`, `phase:1-engine`, `module:db`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Define tables for `servers`, `applications`, `deployments`, `releases`, `deployment_logs`, and `audit_events`. Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Applies cleanly to both SQLite and PostgreSQL.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/core-entity-schema` -> `main`
- **PR Title:** `feat(db): add initial core schema migration`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(db): add 0001_initial_schema for servers, apps, deployments, releases` under `internal/store/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 10. Implement PostgreSQL Driver Parity & Dual-DB CI

**Roadmap Reference:** `Phase 1 - Item 10` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(db): add PostgreSQL repository parity and dual-DB CI matrix`
- **Labels:** `type:feature`, `phase:1-engine`, `module:db`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
- **Estimate:** `3 Story Points`
- **Component:** `internal/store/`

**Architecture Flow:**
```mermaid
flowchart LR
    Service["Domain Service"] --> Target["internal/store/"]
    Target --> Engine["SQLite WAL / PostgreSQL / Backup"]
    Engine -->|"Verified State"| Store["Persistent Volume / S3"]
```

- **Problem Statement:**
  Run repository integration tests against both SQLite and PostgreSQL in GitHub Actions. Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] CI matrix passes 100% of repository tests on both engines.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/postgres-dual-db-ci` -> `main`
- **PR Title:** `feat(db): add PostgreSQL parity and dual-DB CI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(db): add PostgreSQL repository parity and dual-DB CI matrix` under `internal/store/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 11. Implement Server Repository CRUD

**Roadmap Reference:** `Phase 1 - Item 11` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(infra): implement server registration repository CRUD`
- **Labels:** `type:feature`, `phase:1-engine`, `module:infra`, `module:db`, `priority:high`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
- **Estimate:** `3 Story Points`
- **Component:** `internal/infra/`

**Architecture Flow:**
```mermaid
flowchart LR
    Control["Control Plane"] --> Target["internal/infra/"]
    Target --> Channel["SSH / mTLS Agent / Provider API"]
    Channel -->|"Health & Routing"| Host["Target Infrastructure"]
```

- **Problem Statement:**
  Implement create, get, list, update, and delete for server records. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Dual-DB integration tests pass.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/server-repo-crud` -> `main`
- **PR Title:** `feat(infra): implement server repository CRUD`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): implement server registration repository CRUD` under `internal/infra/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 12. Implement Application Repository CRUD

**Roadmap Reference:** `Phase 1 - Item 12` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(core): implement application repository CRUD`
- **Labels:** `type:feature`, `phase:1-engine`, `module:core`, `module:db`, `priority:high`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
- **Estimate:** `3 Story Points`
- **Component:** `internal/store/`

**Architecture Flow:**
```mermaid
flowchart LR
    Service["Domain Service"] --> Target["internal/store/"]
    Target --> Engine["SQLite WAL / PostgreSQL / Backup"]
    Engine -->|"Verified State"| Store["Persistent Volume / S3"]
```

- **Problem Statement:**
  Implement persistence for applications (repo URL, branch, Dockerfile path, port, probe config). Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Dual-DB integration tests pass.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/app-repo-crud` -> `main`
- **PR Title:** `feat(core): implement application repository CRUD`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(core): implement application repository CRUD` under `internal/store/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 13. Implement Application Config Validator

**Roadmap Reference:** `Phase 1 - Item 13` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(core): add application registration config validator`
- **Labels:** `type:feature`, `phase:1-engine`, `module:core`, `priority:high`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Validate repo URLs, port ranges, branch names, and prevent path traversal in Dockerfile paths. Without a dedicated, well-bounded implementation in `internal/core/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/core/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Comprehensive table-driven unit tests included.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/app-config-validator` -> `main`
- **PR Title:** `feat(core): add application config validator`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(core): add application registration config validator` under `internal/core/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 14. Define `ServerConnector` Interface & Mock

**Roadmap Reference:** `Phase 1 - Item 14` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(infra): define ServerConnector interface and in-memory test double`
- **Labels:** `type:feature`, `phase:1-engine`, `module:infra`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Define the remote execution interface so SSH and future Go agent share one contract. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Includes mock/fake implementation for fast unit testing.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/server-connector-interface` -> `main`
- **PR Title:** `feat(infra): define ServerConnector interface`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): define ServerConnector interface and in-memory test double` under `internal/infra/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 15. Implement SSH `ServerConnector`

**Roadmap Reference:** `Phase 1 - Item 15` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(infra): implement SSH ServerConnector with timeouts and retries`
- **Labels:** `type:feature`, `phase:1-engine`, `module:infra`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Implement SSH command execution, file upload, and key-based auth via `golang.org/x/crypto/ssh`. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Enforces connection and command timeouts.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/ssh-connector` -> `main`
- **PR Title:** `feat(infra): implement SSH ServerConnector`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): implement SSH ServerConnector with timeouts and retries` under `internal/infra/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 16. Implement Strict SSH Host-Key Pinning

**Roadmap Reference:** `Phase 1 - Item 16` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(security): enforce SSH host-key fingerprint pinning`
- **Labels:** `type:security`, `phase:1-engine`, `module:security`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Verify and pin server host keys during onboarding; reject unknown/changed host keys. Without a dedicated, well-bounded implementation in `internal/security/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/security/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Zero usage of `ssh.InsecureIgnoreHostKey()`.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `security/ssh-host-key-pinning` -> `main`
- **PR Title:** `feat(security): enforce SSH host-key pinning`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(security): enforce SSH host-key fingerprint pinning` under `internal/security/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 17. Implement Server Capability Probe

**Roadmap Reference:** `Phase 1 - Item 17` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(infra): add SSH server probe for OS, arch, Docker, BuildKit, disk`
- **Labels:** `type:feature`, `phase:1-engine`, `module:infra`, `priority:high`, `homelab`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
- **Estimate:** `3 Story Points`
- **Component:** `internal/infra/`

**Architecture Flow:**
```mermaid
flowchart LR
    Control["Control Plane"] --> Target["internal/infra/"]
    Target --> Channel["SSH / mTLS Agent / Provider API"]
    Channel -->|"Health & Routing"| Host["Target Infrastructure"]
```

- **Problem Statement:**
  Verify Linux distro, `amd64`/`arm64` arch, Docker daemon, BuildKit, and free disk/RAM on onboarding. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Returns actionable diagnostics when prerequisites are missing.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/server-capability-probe` -> `main`
- **PR Title:** `feat(infra): add SSH server capability probe`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): add SSH server probe for OS, arch, Docker, BuildKit, disk` under `internal/infra/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 18. Implement Git Source Checkout & SHA Pinning

**Roadmap Reference:** `Phase 1 - Item 18` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(deployer): implement Git clone and exact commit SHA pinning`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Clone target repos into ephemeral build workspaces and resolve/pin the exact commit SHA per release. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Sanitizes Git URLs and ref names to prevent argument injection.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/git-sha-pinning` -> `main`
- **PR Title:** `feat(deployer): implement Git checkout and SHA pinning`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): implement Git clone and exact commit SHA pinning` under `internal/deployer/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 19. Implement Dockerfile Detector & Context Validator

**Roadmap Reference:** `Phase 1 - Item 19` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(runtime): add Dockerfile detector and context path validator`
- **Labels:** `type:feature`, `phase:1-engine`, `module:runtime`, `priority:medium`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Locate `Dockerfile`, validate `.dockerignore`, and reject symlinks escaping the build context. Without a dedicated, well-bounded implementation in `internal/runtime/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/runtime/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Unit tests cover symlink escape attempts and missing Dockerfiles.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/dockerfile-validator` -> `main`
- **PR Title:** `feat(runtime): add Dockerfile detector and validator`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(runtime): add Dockerfile detector and context path validator` under `internal/runtime/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 20. Implement Docker BuildKit Image Builder

**Roadmap Reference:** `Phase 1 - Item 20` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(runtime): implement Dockerfile image builder via BuildKit`
- **Labels:** `type:feature`, `phase:1-engine`, `module:runtime`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
- **Estimate:** `5 Story Points`
- **Component:** `internal/runtime/`

**Architecture Flow:**
```mermaid
flowchart LR
    Deployer["Deployer Orchestrator"] --> Target["internal/runtime/"]
    Target --> Docker["Docker / BuildKit Engine"]
    Docker -->|"Isolated Image / Container"| Node["Target Linux Host"]
```

- **Problem Statement:**
  Build OCI images with BuildKit, tagging deterministically as `autodeploy/<app>:<release-id>`. Without a dedicated, well-bounded implementation in `internal/runtime/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/runtime/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Supports build args, target stage, and context cancellation.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/buildkit-builder` -> `main`
- **PR Title:** `feat(runtime): implement Docker BuildKit builder`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(runtime): implement Dockerfile image builder via BuildKit` under `internal/runtime/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 21. Enforce Build Isolation & Resource Quotas

**Roadmap Reference:** `Phase 1 - Item 21` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(security): enforce build CPU/RAM/disk limits and timeouts`
- **Labels:** `type:security`, `phase:1-engine`, `module:runtime`, `module:security`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
- **Estimate:** `5 Story Points`
- **Component:** `internal/runtime/`

**Architecture Flow:**
```mermaid
flowchart LR
    Deployer["Deployer Orchestrator"] --> Target["internal/runtime/"]
    Target --> Docker["Docker / BuildKit Engine"]
    Docker -->|"Isolated Image / Container"| Node["Target Linux Host"]
```

- **Problem Statement:**
  Bound BuildKit execution with CPU/memory limits, timeouts, and zero access to control-plane secrets. Without a dedicated, well-bounded implementation in `internal/runtime/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/runtime/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Timed-out builds abort cleanly and return clear diagnostics.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `security/build-resource-quotas` -> `main`
- **PR Title:** `feat(security): enforce build limits and isolation`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(security): enforce build CPU/RAM/disk limits and timeouts` under `internal/runtime/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 22. Implement Mandatory Build Workspace Cleanup

**Roadmap Reference:** `Phase 1 - Item 22` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(runtime): guarantee ephemeral build workspace and container cleanup`
- **Labels:** `type:chore`, `phase:1-engine`, `module:runtime`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Ensure temp build dirs and dangling build containers are removed on success, failure, and timeout. Without a dedicated, well-bounded implementation in `internal/runtime/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/runtime/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Integration test verifies zero leftover temp dirs after failed builds.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/build-workspace-cleanup` -> `main`
- **PR Title:** `feat(runtime): guarantee ephemeral build cleanup`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(runtime): guarantee ephemeral build workspace and container cleanup` under `internal/runtime/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 23. Implement Docker Container Create & Start

**Roadmap Reference:** `Phase 1 - Item 23` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(runtime): implement Docker container create and start with limits`
- **Labels:** `type:feature`, `phase:1-engine`, `module:runtime`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
- **Estimate:** `5 Story Points`
- **Component:** `internal/runtime/`

**Architecture Flow:**
```mermaid
flowchart LR
    Deployer["Deployer Orchestrator"] --> Target["internal/runtime/"]
    Target --> Docker["Docker / BuildKit Engine"]
    Docker -->|"Isolated Image / Container"| Node["Target Linux Host"]
```

- **Problem Statement:**
  Create and start application containers with port mappings, restart policies, and CPU/memory caps. Without a dedicated, well-bounded implementation in `internal/runtime/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/runtime/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Integration tests verify container startup and resource flags.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/container-create-start` -> `main`
- **PR Title:** `feat(runtime): implement Docker container create and start`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(runtime): implement Docker container create and start with limits` under `internal/runtime/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 24. Implement Container Stop, Restart, Inspect & Remove

**Roadmap Reference:** `Phase 1 - Item 24` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(runtime): implement container stop, restart, inspect, and remove`
- **Labels:** `type:feature`, `phase:1-engine`, `module:runtime`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Complete container lifecycle operations with graceful stop timeouts. Without a dedicated, well-bounded implementation in `internal/runtime/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/runtime/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Integration tests cover graceful stop and force-remove fallback.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/container-lifecycle-ops` -> `main`
- **PR Title:** `feat(runtime): add container stop, restart, inspect, remove`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(runtime): implement container stop, restart, inspect, and remove` under `internal/runtime/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 25. Implement Per-App Concurrency Locking

**Roadmap Reference:** `Phase 1 - Item 25` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(deployer): implement per-application deployment lock`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Prevent overlapping builds/activations for the same application from racing. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Race-detector tests (`go test -race`) pass.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/per-app-deploy-lock` -> `main`
- **PR Title:** `feat(deployer): add per-app deployment lock`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): implement per-application deployment lock` under `internal/deployer/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 26. Implement FIFO Deployment Queue

**Roadmap Reference:** `Phase 1 - Item 26` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(deployer): implement persistent FIFO deployment queue`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Queue incoming deployment requests per app and support cancellation of queued jobs. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Queued jobs survive control-plane restarts.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/deployment-fifo-queue` -> `main`
- **PR Title:** `feat(deployer): implement persistent FIFO deployment queue`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): implement persistent FIFO deployment queue` under `internal/deployer/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 27. Implement Durable Deployment State Machine

**Roadmap Reference:** `Phase 1 - Item 27` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(deployer): implement deployment state machine with audit transitions`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Persist every state transition (`queued -> building -> staging -> verifying -> active | failed | rolled_back`). Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Invalid transitions return typed errors; transitions emit audit events.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/deployment-state-machine` -> `main`
- **PR Title:** `feat(deployer): implement durable deployment state machine`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): implement deployment state machine with audit transitions` under `internal/deployer/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 28. Implement Detached Server-Side Durable Runner

**Roadmap Reference:** `Phase 1 - Item 28` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(deployer): implement detached server-side deployment runner`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Execute deploy steps via a detached runner on the target server with checkpoint state on disk so SSH drops do not abort deploys. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Runner checkpoints every phase to local state JSON.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/detached-durable-runner` -> `main`
- **PR Title:** `feat(deployer): add detached server-side durable runner`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): implement detached server-side deployment runner` under `internal/deployer/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 29. Implement SSH-Disconnect State Reconciliation

**Roadmap Reference:** `Phase 1 - Item 29` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(deployer): reconcile in-flight deployments after SSH/control-plane drop`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  On reconnect or restart, query target node runner checkpoints and reconcile DB state cleanly. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Fault-injection test verifies clean recovery after simulated SSH drop.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/reconnect-reconciliation` -> `main`
- **PR Title:** `feat(deployer): add SSH-disconnect state reconciliation`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): reconcile in-flight deployments after SSH/control-plane drop` under `internal/deployer/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 30. Implement HTTP Readiness Probes

**Roadmap Reference:** `Phase 1 - Item 30` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(deployer): implement HTTP readiness probe with grace period`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Poll staged container HTTP endpoints (2xx/3xx, timeout, interval, consecutive successes) before activation. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Unhealthy containers fail verification and never receive traffic.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/http-readiness-probe` -> `main`
- **PR Title:** `feat(deployer): implement HTTP readiness probe`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): implement HTTP readiness probe with grace period` under `internal/deployer/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 31. Implement TCP Readiness Probes

**Roadmap Reference:** `Phase 1 - Item 31` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(deployer): add TCP port readiness probe`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:high`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Support TCP dial readiness checks for non-HTTP worker/database containers. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Unit and integration tests pass.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/tcp-readiness-probe` -> `main`
- **PR Title:** `feat(deployer): add TCP readiness probe`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): add TCP port readiness probe` under `internal/deployer/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 32. Implement Custom Command Readiness Probes

**Roadmap Reference:** `Phase 1 - Item 32` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(deployer): add custom container exec command readiness probe`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:high`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Execute custom health-check commands inside the staged container with timeout enforcement. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Non-zero exit codes count as probe failures.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/cmd-readiness-probe` -> `main`
- **PR Title:** `feat(deployer): add custom command readiness probe`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): add custom container exec command readiness probe` under `internal/deployer/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 33. Implement Previous-Release Preservation

**Roadmap Reference:** `Phase 1 - Item 33` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(deployer): preserve previous healthy release images and configs`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Keep the active release running and its image/config preserved while staging and verifying a new release. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Failed new deployments leave the previous healthy release untouched.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/release-preservation` -> `main`
- **PR Title:** `feat(deployer): preserve previous healthy releases`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): preserve previous healthy release images and configs` under `internal/deployer/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 34. Implement Readiness-Gated Traffic Activation

**Roadmap Reference:** `Phase 1 - Item 34` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(deployer): gate traffic switch strictly on readiness pass`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Switch port/routing bindings to the staged container only after all readiness probes pass. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] E2E test verifies zero requests hit an unready container.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/readiness-gated-activation` -> `main`
- **PR Title:** `feat(deployer): gate traffic activation on readiness`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): gate traffic switch strictly on readiness pass` under `internal/deployer/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 35. Implement Automatic Rollback Controller

**Roadmap Reference:** `Phase 1 - Item 35` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(deployer): implement automatic rollback on readiness failure`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:critical`, `gsoc-candidate`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Restore the previous healthy release automatically when readiness fails and record failure diagnostics. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] E2E test deploys broken v2 over healthy v1 and verifies v1 stays live.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/auto-rollback` -> `main`
- **PR Title:** `feat(deployer): implement automatic rollback on failure`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): implement automatic rollback on readiness failure` under `internal/deployer/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 36. Implement Fast Manual Rollback

**Roadmap Reference:** `Phase 1 - Item 36` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(deployer): implement manual rollback to preserved release without rebuild`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Allow operators to roll back to a preserved release instantly without re-running Git clone or BuildKit. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Re-runs readiness checks and records audit event.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/manual-rollback` -> `main`
- **PR Title:** `feat(deployer): implement instant manual rollback`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): implement manual rollback to preserved release without rebuild` under `internal/deployer/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 37. Implement Deployment Logs & History Persistence

**Roadmap Reference:** `Phase 1 - Item 37` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(deployer): persist redacted build/deploy logs and release history`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:high`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Store redacted build/deploy logs linked to `deployment_id` and expose paginated history queries. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Logs survive restarts and redact secrets.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/deploy-logs-history` -> `main`
- **PR Title:** `feat(deployer): persist deployment logs and history`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): persist redacted build/deploy logs and release history` under `internal/deployer/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 38. Implement Release Retention Pruning

**Roadmap Reference:** `Phase 1 - Item 38` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `feat(runtime): prune stale release images while protecting rollback targets`
- **Labels:** `type:chore`, `phase:1-engine`, `module:runtime`, `priority:medium`, `homelab`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Remove old unused release images beyond configured retention count while protecting active and rollback images. Without a dedicated, well-bounded implementation in `internal/runtime/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/runtime/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Active and rollback-eligible images are never pruned.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/release-image-pruning` -> `main`
- **PR Title:** `feat(runtime): add safe release image pruning`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(runtime): prune stale release images while protecting rollback targets` under `internal/runtime/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 39. Add Phase 1 Happy-Path E2E Test

**Roadmap Reference:** `Phase 1 - Item 39` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `test(deployer): add E2E test for register, build, deploy, and readiness`
- **Labels:** `type:chore`, `phase:1-engine`, `module:deployer`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Add automated E2E test exercising full Phase 1 happy-path deployment against local Docker. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Runs reliably in GitHub Actions CI.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `test/phase1-e2e-happy` -> `main`
- **PR Title:** `test(deployer): add Phase 1 happy-path E2E test`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `test(deployer): add E2E test for register, build, deploy, and readiness` under `internal/deployer/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 40. Add Phase 1 Rollback & Disconnect E2E Tests

**Roadmap Reference:** `Phase 1 - Item 40` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `test(deployer): add E2E tests for auto-rollback and SSH-drop recovery`
- **Labels:** `type:chore`, `phase:1-engine`, `module:deployer`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Verify readiness-failure auto-rollback, manual rollback, and SSH-drop reconciliation end-to-end. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Zero orphan containers left after tests.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `test/phase1-e2e-recovery` -> `main`
- **PR Title:** `test(deployer): add Phase 1 rollback and recovery E2E tests`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `test(deployer): add E2E tests for auto-rollback and SSH-drop recovery` under `internal/deployer/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 41. Create Minimal Linux Installer & Systemd Unit

**Roadmap Reference:** `Phase 1 - Item 41` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `chore(ops): add minimal Linux install script and hardened systemd unit`
- **Labels:** `type:chore`, `phase:1-engine`, `module:core`, `priority:high`, `homelab`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Provide a minimal single-node Linux installer and `autodeploy.service` systemd unit. Without a dedicated, well-bounded implementation in `internal/core/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/core/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Tested on minimal Ubuntu/Debian with SQLite default.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `chore/minimal-linux-installer` -> `main`
- **PR Title:** `chore(ops): add minimal Linux installer and systemd unit`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `chore(ops): add minimal Linux install script and hardened systemd unit` under `internal/core/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 42. Run & Publish Idle Resource Footprint Benchmark

**Roadmap Reference:** `Phase 1 - Item 42` (`docs/product/issues/phase-1.md`)

#### Issue Specification
- **Title:** `perf(core): benchmark idle CPU/RAM/disk on constrained hardware`
- **Labels:** `type:chore`, `phase:1-engine`, `module:core`, `priority:high`, `homelab`, `dco-required`, `status:ready`
- **Milestone:** `Phase 1: Core Deployment Engine`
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
  Measure idle RAM, CPU, and disk of the Phase 1 minimal profile against the sub-512 MB to 1 GB target. Without a dedicated, well-bounded implementation in `internal/core/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/core/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Benchmark script and results published in `docs/deployment/INSTALLATION.md`.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `perf/phase1-idle-benchmark` -> `main`
- **PR Title:** `perf(core): benchmark minimal profile idle footprint`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `perf(core): benchmark idle CPU/RAM/disk on constrained hardware` under `internal/core/` to satisfy Phase 1 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).
