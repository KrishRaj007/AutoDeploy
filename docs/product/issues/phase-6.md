# Phase 6: Automation & Advanced Orchestration (36 Atomic Issue + PR Pairs)

**Milestone:** `Phase 6: Automation & Orchestration`  
**Target Window:** Sep 2028 - Dec 2028  
**Goal:** Event-driven workflows, blue-green & canary rollouts, automated recovery, resource-aware scheduling, horizontal scaling, cluster foundations, and optional Kubernetes integration.

```mermaid
flowchart LR
    Event["Events / Cron"] --> WF["Workflow Engine"]
    Deploy["Deployer"] --> BG["Blue-Green Switch"]
    Deploy --> Canary["Canary Weighted Split"]
    BG --> Rec["Auto Recovery + Crash-Loop Backoff"]
    Canary --> Rec
    Sched["Resource Scheduler"] --> Cluster["Clusters / Optional K8s"]
```

---

### 1. Implement Internal Lifecycle Event Bus

**Roadmap Reference:** `Phase 6 - Item 1` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `feat(core): implement typed internal event bus for platform events`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:core`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Emit structured internal events (`deploy.succeeded`, `deploy.failed`, `server.offline`, `backup.failed`, `health.degraded`). Without a dedicated, well-bounded implementation in `internal/core/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/core/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Non-blocking dispatch prevents slow subscribers from stalling deployments.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/internal-event-bus` -> `main`
- **PR Title:** `feat(core): implement internal lifecycle event bus`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(core): implement typed internal event bus for platform events` under `internal/core/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 2. Implement Workflow Definition Schema & Validator

**Roadmap Reference:** `Phase 6 - Item 2` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `feat(core): define workflow DAG schema with triggers and conditions`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:core`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Validate declarative workflow definitions (event/cron triggers, step conditions, retry policies) and reject cyclic loops. Without a dedicated, well-bounded implementation in `internal/core/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/core/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Unit tests cover cycle detection and invalid conditions.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/workflow-schema-validator` -> `main`
- **PR Title:** `feat(core): add workflow schema and cycle validator`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(core): define workflow DAG schema with triggers and conditions` under `internal/core/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 3. Implement Event-Driven Workflow Execution Engine

**Roadmap Reference:** `Phase 6 - Item 3` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `feat(core): implement workflow runner with step retries and history`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:core`, `priority:critical`, `gsoc-candidate`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Execute multi-step workflows on event triggers with persistent step state, retries, and cancellation. Without a dedicated, well-bounded implementation in `internal/core/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/core/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Enforces loop-depth guard against self-triggering event storms.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/workflow-execution-engine` -> `main`
- **PR Title:** `feat(core): implement event-driven workflow engine`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(core): implement workflow runner with step retries and history` under `internal/core/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 4. Implement Cron-Scheduled Workflow Triggers

**Roadmap Reference:** `Phase 6 - Item 4` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `feat(core): add cron schedule trigger support to workflow engine`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:core`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Support standard 5-field cron triggers for maintenance, backup, and scheduled rollout workflows. Without a dedicated, well-bounded implementation in `internal/core/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/core/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Persists next/last run timestamps across restarts.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/workflow-cron-triggers` -> `main`
- **PR Title:** `feat(core): add cron triggers to workflow engine`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(core): add cron schedule trigger support to workflow engine` under `internal/core/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 5. Add Reusable Workflow Automation Templates

**Roadmap Reference:** `Phase 6 - Item 5` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `feat(dx): add starter workflow templates (auto-backup-before-deploy, slack-alert)`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:dx`, `priority:low`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Bundle common automation templates validated in CI. Without a dedicated, well-bounded implementation in `internal/api/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/api/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Templates import cleanly in UI and CLI.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/workflow-starter-templates` -> `main`
- **PR Title:** `feat(dx): add starter workflow automation templates`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): add starter workflow templates (auto-backup-before-deploy, slack-alert)` under `internal/api/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 6. Build Workflow Builder & Execution History UI

**Roadmap Reference:** `Phase 6 - Item 6` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `feat(dx): build workflow editor, trigger config, and run history UI`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:dx`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Allow creating workflows, viewing step execution logs, and manually triggering/cancelling runs. Without a dedicated, well-bounded implementation in `web/src/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `web/src/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Displays clear error diagnostics on failed steps.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/workflow-builder-ui` -> `main`
- **PR Title:** `feat(dx): build workflow builder and run history UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): build workflow editor, trigger config, and run history UI` under `web/src/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 7. Implement Blue-Green Deployment Orchestrator

**Roadmap Reference:** `Phase 6 - Item 7` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `feat(deployer): implement blue-green side-by-side deployment orchestration`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:deployer`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Deploy idle color environment, run full readiness checks, and keep active color untouched until switch. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Zero downtime verified under continuous HTTP load.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/blue-green-orchestrator` -> `main`
- **PR Title:** `feat(deployer): implement blue-green deployment orchestrator`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): implement blue-green side-by-side deployment orchestration` under `internal/deployer/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 8. Implement Atomic Blue-Green Proxy Switch & Instant Revert

**Roadmap Reference:** `Phase 6 - Item 8` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `feat(infra): add atomic blue-green proxy switch and instant color revert`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:infra`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Switch `ProxyAdapter` upstream atomically between blue and green, retaining idle color for instant revert. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Revert completes in sub-second without container restart.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/blue-green-proxy-switch` -> `main`
- **PR Title:** `feat(infra): add atomic blue-green proxy switch`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): add atomic blue-green proxy switch and instant color revert` under `internal/infra/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 9. Implement Canary Weighted Traffic Splitting

**Roadmap Reference:** `Phase 6 - Item 9` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `feat(infra): support weighted traffic splitting in ProxyAdapter`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:infra`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Configure weighted upstreams (e.g., 90/10, 50/50, 0/100) in reverse proxy routing. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Integration tests verify weighted distribution.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/canary-weighted-proxy` -> `main`
- **PR Title:** `feat(infra): add weighted traffic splitting to ProxyAdapter`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): support weighted traffic splitting in ProxyAdapter` under `internal/infra/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 10. Implement Progressive Canary Rollout Controller

**Roadmap Reference:** `Phase 6 - Item 10` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `feat(deployer): implement stepped canary promotion and health-gated auto-abort`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:deployer`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Advance canary weight steps automatically while health/error thresholds pass, or abort to 0% on degradation. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] E2E test verifies automatic canary abort on simulated 5xx spike.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/canary-rollout-controller` -> `main`
- **PR Title:** `feat(deployer): implement progressive canary rollout controller`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): implement stepped canary promotion and health-gated auto-abort` under `internal/deployer/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 11. Build Blue-Green & Canary Rollout UI

**Roadmap Reference:** `Phase 6 - Item 11` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `feat(dx): build rollout strategy selector and canary promote/abort UI`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:dx`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Display live blue/green active color or canary traffic split slider with manual promote/abort buttons. Without a dedicated, well-bounded implementation in `web/src/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `web/src/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Restricted to Admin/Operator roles.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/rollout-strategy-ui` -> `main`
- **PR Title:** `feat(dx): build blue-green and canary rollout UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): build rollout strategy selector and canary promote/abort UI` under `web/src/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 12. Implement Automated Workload Failure Recovery Policies

**Roadmap Reference:** `Phase 6 - Item 12` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `feat(deployer): implement automated recovery policies with crash-loop backoff`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:deployer`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Configure bounded restart attempts, fallback to previous release, and exponential crash-loop backoff. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Prevents infinite restart storms and emits incident events.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/auto-recovery-policies` -> `main`
- **PR Title:** `feat(deployer): add automated failure recovery policies`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): implement automated recovery policies with crash-loop backoff` under `internal/deployer/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 13. Implement Resource-Aware Multi-Server Scheduler

**Roadmap Reference:** `Phase 6 - Item 13` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `feat(deployer): implement resource-aware placement scheduler`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:deployer`, `priority:high`, `gsoc-candidate`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Score candidate servers by available CPU/RAM, tags, and anti-affinity rules for automated placement. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Unit tests cover tie-breaking, overcommit rejection, and tag constraints.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/resource-aware-scheduler` -> `main`
- **PR Title:** `feat(deployer): implement resource-aware scheduler`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): implement resource-aware placement scheduler` under `internal/deployer/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 14. Implement Multi-Replica Horizontal Scaling Backend

**Roadmap Reference:** `Phase 6 - Item 14` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `feat(runtime): support N-replica container scaling per app environment`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:runtime`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Scale stateless applications to N replicas across one or more servers with unique instance IDs. Without a dedicated, well-bounded implementation in `internal/runtime/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/runtime/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Scaling down drains connections gracefully before container stop.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/horizontal-replica-scaling` -> `main`
- **PR Title:** `feat(runtime): implement multi-replica scaling`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(runtime): support N-replica container scaling per app environment` under `internal/runtime/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 15. Implement Reverse Proxy Upstream Load Balancing

**Roadmap Reference:** `Phase 6 - Item 15` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `feat(infra): load-balance proxy upstreams across healthy app replicas`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:infra`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Register all healthy replica endpoints in `ProxyAdapter` and remove unhealthy replicas automatically. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Integration test verifies unhealthy replica removal.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/proxy-upstream-lb` -> `main`
- **PR Title:** `feat(infra): add replica load balancing to ProxyAdapter`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): load-balance proxy upstreams across healthy app replicas` under `internal/infra/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 16. Build Scaling & Replica Status UI

**Roadmap Reference:** `Phase 6 - Item 16` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `feat(dx): build replica count controls and per-replica health UI`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:dx`, `priority:medium`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Allow setting desired replica counts and viewing per-replica node placement and health. Without a dedicated, well-bounded implementation in `web/src/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `web/src/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Warns when scaling stateful single-volume apps.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/scaling-replica-ui` -> `main`
- **PR Title:** `feat(dx): build scaling and replica status UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): build replica count controls and per-replica health UI` under `web/src/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 17. Author Cross-Server Private Networking ADR

**Roadmap Reference:** `Phase 6 - Item 17` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `docs(adr): design encrypted cross-server private networking (WireGuard/overlay)`
- **Labels:** `type:adr`, `phase:6-orchestration`, `module:infra`, `module:security`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Evaluate WireGuard/overlay mesh options for private service-to-service traffic across multi-server clusters. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Documents NAT traversal and key rotation trade-offs.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/adr-private-networking` -> `main`
- **PR Title:** `docs(adr): design cross-server private networking`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(adr): design encrypted cross-server private networking (WireGuard/overlay)` under `internal/infra/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 18. Implement Private Service-to-Service Networking

**Roadmap Reference:** `Phase 6 - Item 18` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `feat(infra): implement encrypted private overlay networking between nodes`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:infra`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Enable private encrypted inter-node app/DB communication without exposing internal ports publicly. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Verified in multi-node integration tests.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/private-overlay-network` -> `main`
- **PR Title:** `feat(infra): implement encrypted private node networking`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): implement encrypted private overlay networking between nodes` under `internal/infra/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 19. Implement Network Access Policies

**Roadmap Reference:** `Phase 6 - Item 19` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `feat(security): add app-to-app private network allowlist policies`
- **Labels:** `type:security`, `phase:6-orchestration`, `module:security`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Restrict which apps can reach internal databases or backend services over private networks. Without a dedicated, well-bounded implementation in `internal/security/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/security/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Default-deny between unrelated projects.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `security/private-network-policies` -> `main`
- **PR Title:** `feat(security): add private network allowlist policies`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(security): add app-to-app private network allowlist policies` under `internal/security/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 20. Implement Database Branching (Compatible Engines)

**Roadmap Reference:** `Phase 6 - Item 20` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `feat(db): implement database branching for supported CoW/logical engines`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:db`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Support fast database branching where supported by the underlying storage/DB driver. Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Gracefully reports unsupported engines without risking data integrity.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/database-branching` -> `main`
- **PR Title:** `feat(db): implement database branching for supported engines`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(db): implement database branching for supported CoW/logical engines` under `internal/store/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 21. Implement Cluster Grouping & Quorum Health

**Roadmap Reference:** `Phase 6 - Item 21` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `feat(infra): implement logical server clusters and aggregate health`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:infra`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Group nodes into logical clusters with aggregate capacity and health reporting. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Cluster CRUD and health API tests pass.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/cluster-grouping-health` -> `main`
- **PR Title:** `feat(infra): implement cluster grouping and health`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): implement logical server clusters and aggregate health` under `internal/infra/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 22. Implement Coordinated Cluster Node Draining

**Roadmap Reference:** `Phase 6 - Item 22` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `feat(infra): implement cluster node drain and workload rescheduling`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:infra`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Drain apps off a node prior to OS maintenance by rescheduling onto healthy cluster peers. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Readiness-gated migration prevents downtime during drain.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/cluster-node-drain` -> `main`
- **PR Title:** `feat(infra): implement coordinated cluster node drain`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): implement cluster node drain and workload rescheduling` under `internal/infra/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 23. Build Cluster Management UI

**Roadmap Reference:** `Phase 6 - Item 23` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `feat(dx): build cluster overview, capacity, and node drain UI`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:dx`, `priority:low`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Display cluster aggregate CPU/RAM, member nodes, and one-click drain controls. Without a dedicated, well-bounded implementation in `web/src/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `web/src/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Confirmation dialog warns if cluster lacks spare capacity.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/cluster-management-ui` -> `main`
- **PR Title:** `feat(dx): build cluster management UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): build cluster overview, capacity, and node drain UI` under `web/src/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 24. Author Optional Kubernetes Adapter ADR

**Roadmap Reference:** `Phase 6 - Item 24` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `docs(adr): define optional Kubernetes RuntimeAdapter architecture`
- **Labels:** `type:adr`, `phase:6-orchestration`, `module:runtime`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Document how AutoDeploy targets existing K8s clusters as an optional runtime without making K8s mandatory. Without a dedicated, well-bounded implementation in `internal/runtime/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/runtime/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Preserves PDD non-goal: Docker/SSH remain primary default.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/adr-k8s-runtime-adapter` -> `main`
- **PR Title:** `docs(adr): define optional Kubernetes RuntimeAdapter`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(adr): define optional Kubernetes RuntimeAdapter architecture` under `internal/runtime/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 25. Implement Kubernetes `Deployment` & `Service` Mapper

**Roadmap Reference:** `Phase 6 - Item 25` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `feat(runtime): implement K8s Deployment and Service manifest generation`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:runtime`, `priority:medium`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Translate AutoDeploy app specs (image, env secrets, readiness probes, limits) into Kubernetes manifests. Without a dedicated, well-bounded implementation in `internal/runtime/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/runtime/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Unit tests verify generated YAML/client-go objects.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/k8s-manifest-mapper` -> `main`
- **PR Title:** `feat(runtime): implement K8s Deployment/Service mapper`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(runtime): implement K8s Deployment and Service manifest generation` under `internal/runtime/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 26. Implement Kubernetes `RuntimeAdapter` Rollout & Status Sync

**Roadmap Reference:** `Phase 6 - Item 26` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `feat(runtime): implement optional Kubernetes RuntimeAdapter`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:runtime`, `priority:medium`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Apply manifests via `client-go`, watch pod readiness, and surface rollout status in AutoDeploy. Without a dedicated, well-bounded implementation in `internal/runtime/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/runtime/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Zero dependency/overhead when K8s adapter is not configured.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/k8s-runtime-adapter` -> `main`
- **PR Title:** `feat(runtime): implement optional Kubernetes RuntimeAdapter`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(runtime): implement optional Kubernetes RuntimeAdapter` under `internal/runtime/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 27. Add Kubernetes Adapter `kind` / `k3s` CI Tests

**Roadmap Reference:** `Phase 6 - Item 27` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `test(runtime): test Kubernetes RuntimeAdapter against kind/k3s in CI`
- **Labels:** `type:chore`, `phase:6-orchestration`, `module:runtime`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Run deploy, readiness, and rollback tests against an ephemeral `kind`/`k3s` cluster in CI. Without a dedicated, well-bounded implementation in `internal/runtime/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/runtime/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Passes reliably in GitHub Actions.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `test/k8s-adapter-e2e` -> `main`
- **PR Title:** `test(runtime): add Kubernetes adapter E2E tests`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `test(runtime): test Kubernetes RuntimeAdapter against kind/k3s in CI` under `internal/runtime/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 28. Add CLI Workflow & Scaling Commands

**Roadmap Reference:** `Phase 6 - Item 28` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `feat(dx): add CLI workflow trigger and app scale commands`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:dx`, `priority:medium`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Add `autodeploy workflows` and `autodeploy scale <app> --replicas N` commands. Without a dedicated, well-bounded implementation in `cmd/autodeploy-cli/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `cmd/autodeploy-cli/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Supports `--json` output.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/cli-workflow-scale` -> `main`
- **PR Title:** `feat(dx): add CLI workflow and scaling commands`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): add CLI workflow trigger and app scale commands` under `cmd/autodeploy-cli/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 29. Add CLI Rollout Strategy & Canary Promotion Commands

**Roadmap Reference:** `Phase 6 - Item 29` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `feat(dx): add CLI canary promote and abort commands`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:dx`, `priority:low`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Allow promoting or aborting active canary/blue-green rollouts from the terminal. Without a dedicated, well-bounded implementation in `cmd/autodeploy-cli/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `cmd/autodeploy-cli/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Returns clear status and exit codes.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/cli-canary-commands` -> `main`
- **PR Title:** `feat(dx): add CLI canary promote and abort commands`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): add CLI canary promote and abort commands` under `cmd/autodeploy-cli/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 30. Implement Scheduled Auto-Scaling Policy Foundations

**Roadmap Reference:** `Phase 6 - Item 30` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `feat(core): add schedule-based and metric-threshold scaling rules`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:core`, `priority:low`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Allow min/max replica bounds with cooldown windows triggered by schedule or CPU/RAM thresholds. Without a dedicated, well-bounded implementation in `internal/core/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/core/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Cooldown prevents scaling oscillation.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/auto-scaling-rules` -> `main`
- **PR Title:** `feat(core): add bounded auto-scaling policies`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(core): add schedule-based and metric-threshold scaling rules` under `internal/core/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 31. Add Cross-Server Workflow Actions

**Roadmap Reference:** `Phase 6 - Item 31` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `feat(core): support cross-server orchestration actions in workflow engine`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:core`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Allow workflows to coordinate actions across multiple servers (e.g., snapshot DB on server A, deploy preview on server B). Without a dedicated, well-bounded implementation in `internal/core/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/core/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Partial failures handled per workflow retry policy.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/cross-server-workflows` -> `main`
- **PR Title:** `feat(core): add cross-server workflow actions`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(core): support cross-server orchestration actions in workflow engine` under `internal/core/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 32. Add Blue-Green & Canary E2E Tests

**Roadmap Reference:** `Phase 6 - Item 32` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `test(deployer): add E2E tests for blue-green switch and canary auto-abort`
- **Labels:** `type:chore`, `phase:6-orchestration`, `module:deployer`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Verify zero dropped requests during blue-green switch and automatic canary rollback on error spike. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Runs reliably in CI.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `test/blue-green-canary-e2e` -> `main`
- **PR Title:** `test(deployer): add blue-green and canary E2E tests`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `test(deployer): add E2E tests for blue-green switch and canary auto-abort` under `internal/deployer/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 33. Add Workflow & Recovery Policy E2E Tests

**Roadmap Reference:** `Phase 6 - Item 33` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `test(core): add E2E tests for event workflows and crash-loop recovery`
- **Labels:** `type:chore`, `phase:6-orchestration`, `module:core`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Test event-triggered workflow chains and bounded crash-loop backoff recovery. Without a dedicated, well-bounded implementation in `internal/core/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/core/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Passes in CI.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `test/workflows-recovery-e2e` -> `main`
- **PR Title:** `test(core): add workflow and crash-loop recovery E2E tests`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `test(core): add E2E tests for event workflows and crash-loop recovery` under `internal/core/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 34. Document Blue-Green, Canary & Scaling Strategies

**Roadmap Reference:** `Phase 6 - Item 34` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `docs(ops): document blue-green, canary, and multi-replica guides`
- **Labels:** `type:docs`, `phase:6-orchestration`, `priority:medium`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Write operator guides explaining rollout strategy selection and stateful app caveats. Without a dedicated, well-bounded implementation in `internal/core/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/core/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Includes Mermaid diagrams for each strategy.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/rollout-strategies-guide` -> `main`
- **PR Title:** `docs(ops): document blue-green, canary, and scaling guides`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(ops): document blue-green, canary, and multi-replica guides` under `internal/core/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 35. Document Workflow Automation & Recovery Policies

**Roadmap Reference:** `Phase 6 - Item 35` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `docs(ops): document workflow triggers, retries, and crash-loop recovery`
- **Labels:** `type:docs`, `phase:6-orchestration`, `priority:medium`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Document supported workflow events, cron syntax, and recovery policy tuning. Without a dedicated, well-bounded implementation in `internal/core/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/core/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Includes copy-ready workflow YAML examples.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/workflows-recovery-guide` -> `main`
- **PR Title:** `docs(ops): document workflow automation and recovery`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(ops): document workflow triggers, retries, and crash-loop recovery` under `internal/core/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 36. Publish Phase 6 (`v0.7.0-rc2`) Release Notes

**Roadmap Reference:** `Phase 6 - Item 36` (`docs/product/issues/phase-6.md`)

#### Issue Specification
- **Title:** `chore(release): prepare v0.7.0-rc2 changelog and milestone verification`
- **Labels:** `type:chore`, `phase:6-orchestration`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 6: Automation & Orchestration`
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
  Update `CHANGELOG.md` and verify all Phase 6 orchestration exit criteria. Without a dedicated, well-bounded implementation in `internal/core/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/core/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] All Phase 6 E2E tests pass.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `chore/release-v0-7-0-rc2` -> `main`
- **PR Title:** `chore(release): prepare v0.7.0-rc2 changelog`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `chore(release): prepare v0.7.0-rc2 changelog and milestone verification` under `internal/core/` to satisfy Phase 6 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).
