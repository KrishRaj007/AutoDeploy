# Phase 2: Dashboard, Domains & Community (54 Atomic Issue + PR Pairs)

**Milestone:** `Phase 2: Dashboard, Domains & Community`  
**Target Window:** Jul 2027 - Sep 2027  
**Goal:** Embedded React UI, auth/RBAC, encrypted secrets, GitHub webhooks, reverse proxy, auto SSL, optional Cloudflare Tunnel, native structured logs, initial templates, and expanded public website.

```mermaid
flowchart LR
    UI["1-16: Embedded React UI + Auth/RBAC + Secrets"] --> Git["17-22: GitHub OAuth & Signed Webhooks"]
    Git --> Net["23-32: Domains, Reverse Proxy, SSL & Tunnel"]
    Net --> Obs["33-40: Structured Logs, Health & Rollback UI"]
    Obs --> Tpl["41-46: Service Templates & Admin UI"]
    Tpl --> Web["47-54: Public Review, Feedback & Enquiry Website"]
```

---

### 1. Scaffold React + Vite Frontend

**Roadmap Reference:** `Phase 2 - Item 1` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(dx): initialize web/ React + Vite + TypeScript project`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Initialize `web/` with React, Vite, TypeScript, and ESLint/Vitest setup. Without a dedicated, well-bounded implementation in `internal/api/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/api/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] `npm run build` and `npm test` pass in CI.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/react-vite-scaffold` -> `main`
- **PR Title:** `feat(dx): initialize React + Vite frontend`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): initialize web/ React + Vite + TypeScript project` under `internal/api/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 2. Embed Frontend Assets into Go Binary

**Roadmap Reference:** `Phase 2 - Item 2` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(dx): serve embedded web/dist assets via Go embed.FS`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Serve production SPA assets directly from the Go binary with SPA fallback routing and cache headers. Without a dedicated, well-bounded implementation in `internal/api/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/api/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Single binary runs UI and API on one port.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/go-embed-frontend` -> `main`
- **PR Title:** `feat(dx): embed React build assets in Go binary`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): serve embedded web/dist assets via Go embed.FS` under `internal/api/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 3. Implement Users Schema & Argon2id Hashing

**Roadmap Reference:** `Phase 2 - Item 3` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(security): add users/sessions DB migration and Argon2id password hashing`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:security`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Add `users` and `sessions` tables (SQLite + Postgres) and Argon2id password hashing utilities. Without a dedicated, well-bounded implementation in `internal/security/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/security/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Dual-DB migration tests pass.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/users-argon2-migration` -> `main`
- **PR Title:** `feat(security): add users schema and Argon2id hashing`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(security): add users/sessions DB migration and Argon2id password hashing` under `internal/security/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 4. Implement First-Run Admin Setup & Login API

**Roadmap Reference:** `Phase 2 - Item 4` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(security): implement first-run admin bootstrap and login/logout endpoints`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:security`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Allow creating the initial admin account on first run and authenticating via `/auth/login` with rate limiting. Without a dedicated, well-bounded implementation in `internal/security/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/security/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] First-run endpoint locks permanently once an admin exists.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/first-run-login-api` -> `main`
- **PR Title:** `feat(security): implement first-run setup and login API`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(security): implement first-run admin bootstrap and login/logout endpoints` under `internal/security/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 5. Implement HTTP-Only Cookie Sessions & CSRF Protection

**Roadmap Reference:** `Phase 2 - Item 5` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(security): implement HTTP-only sessions and CSRF middleware`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:security`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Implement secure HTTP-only cookie sessions with expiration, revocation, and CSRF token checks. Without a dedicated, well-bounded implementation in `internal/security/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/security/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Mutating browser requests without valid CSRF token return `403`.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/cookie-sessions-csrf` -> `main`
- **PR Title:** `feat(security): add HTTP-only sessions and CSRF protection`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(security): implement HTTP-only sessions and CSRF middleware` under `internal/security/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 6. Implement Scoped API Tokens

**Roadmap Reference:** `Phase 2 - Item 6` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(security): implement hashed bearer API tokens with expiration`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:security`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Allow users to create, list, and revoke scoped API tokens; store only SHA-256 hashes at rest. Without a dedicated, well-bounded implementation in `internal/security/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/security/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Plaintext token shown once upon creation.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/scoped-api-tokens` -> `main`
- **PR Title:** `feat(security): add scoped bearer API tokens`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(security): implement hashed bearer API tokens with expiration` under `internal/security/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 7. Implement RBAC Middleware & Audit Events

**Roadmap Reference:** `Phase 2 - Item 7` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(security): enforce RBAC roles (Admin, Operator, Viewer) and audit logs`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:security`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Enforce role permissions across all endpoints and log auth/admin/deploy mutations to `audit_events`. Without a dedicated, well-bounded implementation in `internal/security/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/security/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Integration tests verify Viewer cannot deploy or read secrets.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/rbac-audit-middleware` -> `main`
- **PR Title:** `feat(security): enforce RBAC middleware and audit logging`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(security): enforce RBAC roles (Admin, Operator, Viewer) and audit logs` under `internal/security/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 8. Build Login & First-Run Setup UI

**Roadmap Reference:** `Phase 2 - Item 8` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(dx): build login and first-run admin setup pages`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:high`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Create clean, accessible login and initial admin setup screens in `web/`. Without a dedicated, well-bounded implementation in `internal/api/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/api/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Redirects unauthenticated users cleanly.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/login-setup-ui` -> `main`
- **PR Title:** `feat(dx): build login and first-run setup UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): build login and first-run admin setup pages` under `internal/api/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 9. Build Dashboard Shell & Server Overview UI

**Roadmap Reference:** `Phase 2 - Item 9` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(dx): build responsive dashboard shell and server status overview`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:high`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Create navigation sidebar, theme/layout shell, and connected server status cards. Without a dedicated, well-bounded implementation in `web/src/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `web/src/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Responsive on desktop and mobile viewports.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/dashboard-shell-ui` -> `main`
- **PR Title:** `feat(dx): build dashboard shell and server overview UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): build responsive dashboard shell and server status overview` under `web/src/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 10. Build Application List & Registration Wizard UI

**Roadmap Reference:** `Phase 2 - Item 10` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(dx): build application list and registration wizard UI`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Allow registering new apps (repo, branch, Dockerfile, port, readiness probe) from the dashboard. Without a dedicated, well-bounded implementation in `web/src/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `web/src/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Client-side and server-side validation errors rendered clearly.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/app-register-ui` -> `main`
- **PR Title:** `feat(dx): add application list and registration UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): build application list and registration wizard UI` under `web/src/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 11. Build Application Lifecycle Controls UI

**Roadmap Reference:** `Phase 2 - Item 11` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(dx): add start, stop, restart, redeploy, and delete controls in UI`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Add lifecycle action buttons and confirmation dialogs for destructive actions. Without a dedicated, well-bounded implementation in `web/src/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `web/src/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Role-aware UI hides restricted actions for Viewer role.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/app-lifecycle-controls-ui` -> `main`
- **PR Title:** `feat(dx): add application lifecycle controls UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): add start, stop, restart, redeploy, and delete controls in UI` under `web/src/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 12. Implement Environment Separation Backend

**Roadmap Reference:** `Phase 2 - Item 12` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(core): add development, staging, and production environment model`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:core`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Support multiple environments per application with isolated env vars, domains, and deployment history. Without a dedicated, well-bounded implementation in `internal/core/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/core/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Schema migration and CRUD tests pass.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/app-environments-model` -> `main`
- **PR Title:** `feat(core): add per-app environment separation`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(core): add development, staging, and production environment model` under `internal/core/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 13. Implement Encrypted Env Vars & Secrets API

**Roadmap Reference:** `Phase 2 - Item 13` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(security): implement encrypted environment variables and secrets API`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:security`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Store per-environment variables and encrypted secrets, injecting them into containers at runtime only. Without a dedicated, well-bounded implementation in `internal/security/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/security/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Secret values masked in API responses by default.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/env-secrets-api` -> `main`
- **PR Title:** `feat(security): add encrypted env vars and secrets API`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(security): implement encrypted environment variables and secrets API` under `internal/security/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 14. Build Environment Variables & `.env` Bulk Editor UI

**Roadmap Reference:** `Phase 2 - Item 14` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(dx): build env vars editor with masked secrets and .env import`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:high`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Add UI editor for environment variables, masked secrets, and `.env` paste/import. Without a dedicated, well-bounded implementation in `internal/api/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/api/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Supports switching between dev/staging/prod tabs.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/env-editor-ui` -> `main`
- **PR Title:** `feat(dx): build env vars and .env editor UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): build env vars editor with masked secrets and .env import` under `internal/api/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 15. Implement App Config Import/Export API & UI

**Roadmap Reference:** `Phase 2 - Item 15` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(core): add application configuration JSON/YAML import and export`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:core`, `priority:low`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
- **Estimate:** `2 Story Points`
- **Component:** `internal/core/`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["internal/core/"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Export portable application configs (excluding plaintext secrets) and import them into new projects. Without a dedicated, well-bounded implementation in `internal/core/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/core/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Never exports plaintext secrets.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/app-config-import-export` -> `main`
- **PR Title:** `feat(core): add app config import and export`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(core): add application configuration JSON/YAML import and export` under `internal/core/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 16. Build API Token Management UI

**Roadmap Reference:** `Phase 2 - Item 16` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(dx): build user API token creation and revocation UI`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:medium`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Allow users to generate scoped API tokens (copied once) and revoke active tokens. Without a dedicated, well-bounded implementation in `web/src/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `web/src/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Displays token expiration and last-used timestamp.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/api-token-ui` -> `main`
- **PR Title:** `feat(dx): build API token management UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): build user API token creation and revocation UI` under `web/src/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 17. Implement GitHub OAuth / App Connection

**Roadmap Reference:** `Phase 2 - Item 17` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(dx): implement GitHub OAuth / App installation and repo listing`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Connect GitHub accounts/orgs, encrypt OAuth tokens at rest, and list authorized repos/branches. Without a dedicated, well-bounded implementation in `internal/api/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/api/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Handles token refresh and revocation cleanly.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/github-oauth-connect` -> `main`
- **PR Title:** `feat(dx): implement GitHub OAuth and repo listing`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): implement GitHub OAuth / App installation and repo listing` under `internal/api/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 18. Implement Signed GitHub Webhook Receiver

**Roadmap Reference:** `Phase 2 - Item 18` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(deployer): verify X-Hub-Signature-256 on GitHub push webhooks`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:deployer`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Verify HMAC-SHA256 webhook signatures, deduplicate delivery IDs, and match configured branches. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Invalid signatures return `401` and emit a security audit event.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/github-webhook-verify` -> `main`
- **PR Title:** `feat(deployer): verify signed GitHub push webhooks`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): verify X-Hub-Signature-256 on GitHub push webhooks` under `internal/deployer/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 19. Trigger Commit-Pinned Auto-Redeploy on Webhook

**Roadmap Reference:** `Phase 2 - Item 19` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(deployer): trigger commit-pinned deployment on valid push webhook`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:deployer`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Enqueue an automated deployment pinned to the exact webhook commit SHA. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Integration test verifies push event triggers build and readiness-gated rollout.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/github-auto-redeploy` -> `main`
- **PR Title:** `feat(deployer): trigger auto-redeploy on GitHub webhooks`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): trigger commit-pinned deployment on valid push webhook` under `internal/deployer/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 20. Build GitHub Repo Picker & Webhook Status UI

**Roadmap Reference:** `Phase 2 - Item 20` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(dx): add GitHub repo picker and webhook delivery status UI`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:medium`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Provide a UI to select connected GitHub repos/branches and inspect recent webhook deliveries. Without a dedicated, well-bounded implementation in `web/src/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `web/src/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Displays clear status when webhook signature or permissions fail.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/github-picker-ui` -> `main`
- **PR Title:** `feat(dx): add GitHub repo picker and webhook status UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): add GitHub repo picker and webhook delivery status UI` under `web/src/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 21. Implement Custom Domain Association & Validation

**Roadmap Reference:** `Phase 2 - Item 21` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(infra): implement custom domain and subdomain CRUD per environment`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:infra`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Bind hostnames/subdomains to app environments with hostname format and uniqueness validation. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Rejects conflicting domain bindings across apps.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/domain-crud` -> `main`
- **PR Title:** `feat(infra): add custom domain and subdomain CRUD`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): implement custom domain and subdomain CRUD per environment` under `internal/infra/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 22. Define `ProxyAdapter` Interface & Caddy/Traefik Driver

**Roadmap Reference:** `Phase 2 - Item 22` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(infra): implement reverse proxy adapter for atomic HTTP/HTTPS routing`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:infra`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Manage reverse proxy routes dynamically behind `ProxyAdapter` so traffic switches atomically after readiness passes. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Zero dropped connections during route reload in integration tests.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/reverse-proxy-adapter` -> `main`
- **PR Title:** `feat(infra): implement reverse proxy routing adapter`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): implement reverse proxy adapter for atomic HTTP/HTTPS routing` under `internal/infra/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 23. Implement Automatic SSL/TLS Provisioning & Renewal

**Roadmap Reference:** `Phase 2 - Item 23` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(infra): automate ACME / Let's Encrypt SSL provisioning and renewal`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:infra`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Provision TLS certificates automatically for custom domains and track expiry/renewal status. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Surfaces clear diagnostics on DNS mismatch or rate limits.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/auto-ssl-acme` -> `main`
- **PR Title:** `feat(infra): add automated SSL provisioning and renewal`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): automate ACME / Let's Encrypt SSL provisioning and renewal` under `internal/infra/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 24. Define `TunnelProvider` Interface

**Roadmap Reference:** `Phase 2 - Item 24` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(infra): define optional TunnelProvider interface for NAT ingress`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:infra`, `priority:high`, `homelab`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Abstract zero-config tunnel ingress behind `TunnelProvider` so multiple tunnel backends can be plugged in. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Core platform operates normally with zero tunnel providers configured.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/tunnel-provider-interface` -> `main`
- **PR Title:** `feat(infra): define optional TunnelProvider interface`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): define optional TunnelProvider interface for NAT ingress` under `internal/infra/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 25. Implement Optional Cloudflare Tunnel Adapter

**Roadmap Reference:** `Phase 2 - Item 25` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(infra): implement optional Cloudflare Tunnel adapter`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:infra`, `priority:high`, `homelab`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Route apps behind home/private NAT via `cloudflared` when explicitly configured by the user. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Tunnel health status monitored and reported in UI.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/cloudflare-tunnel-adapter` -> `main`
- **PR Title:** `feat(infra): add optional Cloudflare Tunnel adapter`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): implement optional Cloudflare Tunnel adapter` under `internal/infra/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 26. Build Domains, SSL & Tunnel UI

**Roadmap Reference:** `Phase 2 - Item 26` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(dx): build domains, SSL cert status, and tunnel mapping UI`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Allow attaching custom domains, checking TLS cert expiry, and toggling optional tunnel routes in UI. Without a dedicated, well-bounded implementation in `web/src/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `web/src/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Shows live ingress health indicator.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/domains-ssl-ui` -> `main`
- **PR Title:** `feat(dx): build domains, SSL, and tunnel UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): build domains, SSL cert status, and tunnel mapping UI` under `web/src/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 27. Implement Native Structured JSON Log Collector

**Roadmap Reference:** `Phase 2 - Item 27` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(core): implement persistent structured JSON runtime log ingestion`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:core`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Ingest container stdout/stderr as structured JSON with `app_id`, `env_id`, `deployment_id`, and timestamp. Without a dedicated, well-bounded implementation in `internal/core/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/core/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Secret redaction applied before persistence.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/structured-log-ingestion` -> `main`
- **PR Title:** `feat(core): add structured JSON runtime log collector`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(core): implement persistent structured JSON runtime log ingestion` under `internal/core/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 28. Implement Log Retention & Size Rotation

**Roadmap Reference:** `Phase 2 - Item 28` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(core): add configurable log retention and disk rotation`
- **Labels:** `type:chore`, `phase:2-hosting`, `module:core`, `priority:high`, `homelab`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Enforce max age and max disk size bounds on stored application logs. Without a dedicated, well-bounded implementation in `internal/core/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/core/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Prevents disk exhaustion on small homelab drives.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/log-retention-rotation` -> `main`
- **PR Title:** `feat(core): add log retention and disk rotation`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(core): add configurable log retention and disk rotation` under `internal/core/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 29. Implement Log Search, Filter & Export API

**Roadmap Reference:** `Phase 2 - Item 29` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(core): implement log search, time/level filtering, and export API`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:core`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Add indexed log queries (keyword, level, time window, deployment ID) and plain/JSON export. Without a dedicated, well-bounded implementation in `internal/core/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/core/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Respects RBAC permissions per application.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/log-search-export-api` -> `main`
- **PR Title:** `feat(core): add log search, filtering, and export API`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(core): implement log search, time/level filtering, and export API` under `internal/core/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 30. Build Searchable Log Viewer UI

**Roadmap Reference:** `Phase 2 - Item 30` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(dx): build searchable log viewer with level and time filters`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Build a virtualized log viewer supporting search, level filters, and download export. Without a dedicated, well-bounded implementation in `internal/api/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/api/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Smoothly renders 10k+ log lines without UI lag.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/log-viewer-ui` -> `main`
- **PR Title:** `feat(dx): build searchable virtualized log viewer UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): build searchable log viewer with level and time filters` under `internal/api/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 31. Implement Continuous App Health & Uptime Poller

**Roadmap Reference:** `Phase 2 - Item 31` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(core): implement periodic app health monitor and uptime history`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:core`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Periodically check running app endpoints/containers and record uptime/health status transitions. Without a dedicated, well-bounded implementation in `internal/core/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/core/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Configurable polling interval to keep idle overhead low.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/app-health-poller` -> `main`
- **PR Title:** `feat(core): add periodic app health and uptime monitor`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(core): implement periodic app health monitor and uptime history` under `internal/core/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 32. Build App Health & Uptime Status UI

**Roadmap Reference:** `Phase 2 - Item 32` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(dx): add application health and uptime status panel in UI`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:medium`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Display current health state, last check time, and recent uptime timeline per app. Without a dedicated, well-bounded implementation in `web/src/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `web/src/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Highlights unhealthy or restarting containers clearly.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/app-health-ui` -> `main`
- **PR Title:** `feat(dx): add application health and uptime UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): add application health and uptime status panel in UI` under `web/src/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 33. Build Deployment History Timeline UI

**Roadmap Reference:** `Phase 2 - Item 33` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(dx): build deployment history timeline with commit and duration`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Show chronological deployments with commit SHA, trigger source, readiness result, and build logs link. Without a dedicated, well-bounded implementation in `internal/api/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/api/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Clearly marks the currently active release.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/deploy-history-ui` -> `main`
- **PR Title:** `feat(dx): build deployment history timeline UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): build deployment history timeline with commit and duration` under `internal/api/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 34. Build One-Click Rollback UI

**Roadmap Reference:** `Phase 2 - Item 34` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(dx): add one-click rollback action to preserved releases in UI`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Allow Admin/Operator users to trigger instant rollback to any preserved release from the UI. Without a dedicated, well-bounded implementation in `web/src/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `web/src/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Displays confirmation modal with target release SHA/version.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/one-click-rollback-ui` -> `main`
- **PR Title:** `feat(dx): add one-click rollback UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): add one-click rollback action to preserved releases in UI` under `web/src/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 35. Implement Service Template Schema & Loader

**Roadmap Reference:** `Phase 2 - Item 35` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(dx): implement declarative service template schema and validator`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Define YAML template schema (image, env defaults, volumes, ports, health check, min CPU/RAM) and security validator. Without a dedicated, well-bounded implementation in `internal/api/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/api/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Rejects unsafe privileged flags or arbitrary host-root mounts.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/service-template-schema` -> `main`
- **PR Title:** `feat(dx): implement service template schema and validator`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): implement declarative service template schema and validator` under `internal/api/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 36. Add One-Click Template: PostgreSQL

**Roadmap Reference:** `Phase 2 - Item 36` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(dx): add one-click service template for PostgreSQL`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:medium`, `good first issue`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Bundle a validated PostgreSQL template with persistent volume, generated password, and `pg_isready` health check. Without a dedicated, well-bounded implementation in `cmd/autodeploy-cli/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `cmd/autodeploy-cli/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Deploys cleanly on a minimal Phase 2 node.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/template-postgresql` -> `main`
- **PR Title:** `feat(dx): add PostgreSQL one-click template`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): add one-click service template for PostgreSQL` under `cmd/autodeploy-cli/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 37. Add One-Click Template: Redis

**Roadmap Reference:** `Phase 2 - Item 37` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(dx): add one-click service template for Redis`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:medium`, `good first issue`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Bundle a Redis template with password auth, persistent volume, and `redis-cli ping` health check. Without a dedicated, well-bounded implementation in `cmd/autodeploy-cli/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `cmd/autodeploy-cli/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Deploys cleanly with bounded memory defaults.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/template-redis` -> `main`
- **PR Title:** `feat(dx): add Redis one-click template`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): add one-click service template for Redis` under `cmd/autodeploy-cli/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 38. Add One-Click Template: Nginx

**Roadmap Reference:** `Phase 2 - Item 38` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(dx): add one-click service template for Nginx static server`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:low`, `good first issue`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Bundle a lightweight Nginx template for quick static/reverse-proxy hosting. Without a dedicated, well-bounded implementation in `cmd/autodeploy-cli/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `cmd/autodeploy-cli/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Includes HTTP readiness check.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/template-nginx` -> `main`
- **PR Title:** `feat(dx): add Nginx one-click template`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): add one-click service template for Nginx static server` under `cmd/autodeploy-cli/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 39. Add One-Click Template: MinIO

**Roadmap Reference:** `Phase 2 - Item 39` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(dx): add one-click service template for MinIO object storage`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:medium`, `good first issue`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Bundle a MinIO S3-compatible storage template with persistent data volume and console port mapping. Without a dedicated, well-bounded implementation in `cmd/autodeploy-cli/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `cmd/autodeploy-cli/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Includes `/minio/health/live` readiness probe.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/template-minio` -> `main`
- **PR Title:** `feat(dx): add MinIO one-click template`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): add one-click service template for MinIO object storage` under `cmd/autodeploy-cli/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 40. Build Service Template Catalog UI

**Roadmap Reference:** `Phase 2 - Item 40` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(dx): build one-click service template catalog and deploy UI`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Display available templates with resource requirements and one-click env configuration form. Without a dedicated, well-bounded implementation in `web/src/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `web/src/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Clearly surfaces persistent volume paths before deploy.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/template-catalog-ui` -> `main`
- **PR Title:** `feat(dx): build service template catalog UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): build one-click service template catalog and deploy UI` under `web/src/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 41. Build User & Role Administration UI

**Roadmap Reference:** `Phase 2 - Item 41` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(core): build admin user management and role assignment UI`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:security`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Allow Admins to invite/create users, assign roles, and deactivate accounts. Without a dedicated, well-bounded implementation in `internal/security/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/security/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Prevents removing the last active Admin.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/admin-users-ui` -> `main`
- **PR Title:** `feat(core): build admin user management UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(core): build admin user management and role assignment UI` under `internal/security/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 42. Build Audit Log & System Health Admin UI

**Roadmap Reference:** `Phase 2 - Item 42` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(core): build platform audit log viewer and system health UI`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:core`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Expose searchable `audit_events`, background job queue status, and control-plane version/health in Admin settings. Without a dedicated, well-bounded implementation in `internal/core/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/core/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Restricted strictly to Admin role.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/admin-audit-health-ui` -> `main`
- **PR Title:** `feat(core): build audit log and system health UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(core): build platform audit log viewer and system health UI` under `internal/core/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 43. Build Public Website: Reviews & Ratings Submission

**Roadmap Reference:** `Phase 2 - Item 43` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(website): add user review and star-rating submission flow`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:website`, `priority:medium`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Allow users to submit reviews, ratings, deployment env tags, and optional attribution per `REVIEW_POLICY.md`. Without a dedicated, well-bounded implementation in `website/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `website/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Includes spam protection and explicit publication consent checkbox.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/website-review-submit` -> `main`
- **PR Title:** `feat(website): add user review and rating submission`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(website): add user review and star-rating submission flow` under `website/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 44. Build Public Website: Moderated Testimonials & Use-Case Showcase

**Roadmap Reference:** `Phase 2 - Item 44` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(website): display moderated reviews and real-world use cases`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:website`, `priority:medium`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
- **Estimate:** `2 Story Points`
- **Component:** `website/`

**Architecture Flow:**
```mermaid
flowchart LR
    Visitor["Public User / Reviewer"] --> Target["website/"]
    Target --> Policy["Moderation & Privacy Checks"]
    Policy -->|"Static / Pages"| Site["GitHub Pages Output"]
```

- **Problem Statement:**
  Showcase approved user testimonials and use cases (homelab, VPS, agency, startup) on the public site. Without a dedicated, well-bounded implementation in `website/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `website/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Zero unmoderated or non-consented personal info displayed.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/website-showcase` -> `main`
- **PR Title:** `feat(website): display moderated reviews and use cases`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(website): display moderated reviews and real-world use cases` under `website/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 45. Build Public Website: Structured Feedback & Suggestions Form

**Roadmap Reference:** `Phase 2 - Item 45` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(website): add categorized feedback and suggestion portal`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:website`, `priority:medium`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
- **Estimate:** `2 Story Points`
- **Component:** `website/`

**Architecture Flow:**
```mermaid
flowchart LR
    Visitor["Public User / Reviewer"] --> Target["website/"]
    Target --> Policy["Moderation & Privacy Checks"]
    Policy -->|"Static / Pages"| Site["GitHub Pages Output"]
```

- **Problem Statement:**
  Collect structured feedback (usability, homelab, compatibility, docs) per `FEEDBACK_POLICY.md`. Without a dedicated, well-bounded implementation in `website/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `website/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Input validation and privacy notice verified.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/website-feedback-portal` -> `main`
- **PR Title:** `feat(website): add structured feedback portal`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(website): add categorized feedback and suggestion portal` under `website/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 46. Build Public Website: Optional Service Enquiry Page

**Roadmap Reference:** `Phase 2 - Item 46` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(website): add secondary optional related-service enquiry page`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:website`, `priority:low`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
- **Estimate:** `2 Story Points`
- **Component:** `website/`

**Architecture Flow:**
```mermaid
flowchart LR
    Visitor["Public User / Reviewer"] --> Target["website/"]
    Target --> Policy["Moderation & Privacy Checks"]
    Policy -->|"Static / Pages"| Site["GitHub Pages Output"]
```

- **Problem Statement:**
  Add an optional enquiry form for setup, migration, or support services, clearly separated from OSS core docs. Without a dedicated, well-bounded implementation in `website/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `website/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] States explicitly that self-hosted AutoDeploy is 100% free and complete.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/website-service-enquiry` -> `main`
- **PR Title:** `feat(website): add optional service enquiry page`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(website): add secondary optional related-service enquiry page` under `website/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 47. Add Website Moderation & Privacy Removal Workflow Docs

**Roadmap Reference:** `Phase 2 - Item 47` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `docs(website): document review moderation and removal request workflow`
- **Labels:** `type:docs`, `phase:2-hosting`, `module:website`, `priority:medium`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
- **Estimate:** `2 Story Points`
- **Component:** `website/`

**Architecture Flow:**
```mermaid
flowchart LR
    Visitor["Public User / Reviewer"] --> Target["website/"]
    Target --> Policy["Moderation & Privacy Checks"]
    Policy -->|"Static / Pages"| Site["GitHub Pages Output"]
```

- **Problem Statement:**
  Document how maintainers moderate reviews, handle spam, and process user removal requests. Without a dedicated, well-bounded implementation in `website/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `website/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Aligns with `PRIVACY.md` and `REVIEW_POLICY.md`.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/website-moderation-runbook` -> `main`
- **PR Title:** `docs(website): document review moderation and removal workflow`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(website): document review moderation and removal request workflow` under `website/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 48. Implement Webhook Delivery History API

**Roadmap Reference:** `Phase 2 - Item 48` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `feat(deployer): persist webhook delivery attempts and signature status`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:deployer`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Record incoming webhook delivery IDs, event types, verification status, and linked deployment IDs. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Bounded retention prevents unbounded table growth.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/webhook-delivery-history` -> `main`
- **PR Title:** `feat(deployer): persist webhook delivery history`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): persist webhook delivery attempts and signature status` under `internal/deployer/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 49. Implement Environment Variable Injection Security Tests

**Roadmap Reference:** `Phase 2 - Item 49` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `test(security): verify secrets are masked in logs, UI, and build output`
- **Labels:** `type:security`, `phase:2-hosting`, `module:security`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Add regression tests ensuring runtime secrets do not leak into build logs, API responses, or audit logs. Without a dedicated, well-bounded implementation in `internal/security/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/security/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] All secret-leakage assertions pass in CI.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `test/secret-leak-regression` -> `main`
- **PR Title:** `test(security): add secret-masking regression tests`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `test(security): verify secrets are masked in logs, UI, and build output` under `internal/security/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 50. Add Reverse Proxy & SSL Integration Tests

**Roadmap Reference:** `Phase 2 - Item 50` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `test(infra): add integration tests for proxy reload and domain routing`
- **Labels:** `type:chore`, `phase:2-hosting`, `module:infra`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Test domain binding, atomic proxy route reload, and TLS config generation in CI. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Zero dropped HTTP requests during simulated release switch.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `test/proxy-routing-integration` -> `main`
- **PR Title:** `test(infra): add reverse proxy reload integration tests`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `test(infra): add integration tests for proxy reload and domain routing` under `internal/infra/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 51. Add Phase 2 UI Playwright/Browser Smoke Tests

**Roadmap Reference:** `Phase 2 - Item 51` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `test(dx): add browser E2E smoke tests for auth, app setup, and logs`
- **Labels:** `type:chore`, `phase:2-hosting`, `module:dx`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Run headless browser smoke tests covering first-run setup, login, app registration, and log viewer. Without a dedicated, well-bounded implementation in `internal/api/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/api/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Runs cleanly in GitHub Actions CI.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `test/phase2-ui-smoke` -> `main`
- **PR Title:** `test(dx): add Phase 2 browser smoke tests`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `test(dx): add browser E2E smoke tests for auth, app setup, and logs` under `internal/api/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 52. Update `INSTALLATION.md` for Full Self-Hosted Setup

**Roadmap Reference:** `Phase 2 - Item 52` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `docs(ops): update INSTALLATION.md with domain, SSL, and tunnel guide`
- **Labels:** `type:docs`, `phase:2-hosting`, `priority:high`, `homelab`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
- **Estimate:** `3 Story Points`
- **Component:** `INSTALLATION.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["INSTALLATION.md"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Document complete Phase 2 self-hosting setup for both public VPS (ACME SSL) and home NAT (Cloudflare Tunnel). Without a dedicated, well-bounded implementation in `INSTALLATION.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `INSTALLATION.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Walkthrough verified end-to-end on a fresh Linux node.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/phase2-installation-guide` -> `main`
- **PR Title:** `docs(ops): update INSTALLATION.md for self-hosting`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(ops): update INSTALLATION.md with domain, SSL, and tunnel guide` under `INSTALLATION.md` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 53. Update `HOMELAB.md` with Tunnel & Local DNS Recipes

**Roadmap Reference:** `Phase 2 - Item 53` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `docs(ops): add Cloudflare Tunnel and local DNS recipes to HOMELAB.md`
- **Labels:** `type:docs`, `phase:2-hosting`, `homelab`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Provide practical home-network recipes for exposing or keeping apps local-only on LAN. Without a dedicated, well-bounded implementation in `HOMELAB.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `HOMELAB.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Covers both LAN-only and optional tunnel ingress.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/homelab-dns-tunnel-recipes` -> `main`
- **PR Title:** `docs(ops): add homelab DNS and tunnel recipes`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(ops): add Cloudflare Tunnel and local DNS recipes to HOMELAB.md` under `HOMELAB.md` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 54. Publish Phase 2 (`v0.3.0-beta`) Release Notes & Changelog

**Roadmap Reference:** `Phase 2 - Item 54` (`docs/product/issues/phase-2.md`)

#### Issue Specification
- **Title:** `chore(release): prepare v0.3.0-beta changelog and milestone verification`
- **Labels:** `type:chore`, `phase:2-hosting`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 2: Dashboard, Domains & Community`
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
  Update `CHANGELOG.md` and verify all Phase 2 milestone exit criteria before tagging `v0.3.0-beta`. Without a dedicated, well-bounded implementation in `internal/core/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/core/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] All Phase 2 E2E and security tests pass.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `chore/release-v0-3-0-beta` -> `main`
- **PR Title:** `chore(release): prepare v0.3.0-beta changelog`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `chore(release): prepare v0.3.0-beta changelog and milestone verification` under `internal/core/` to satisfy Phase 2 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).
