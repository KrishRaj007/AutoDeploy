# Phase 4: Multi-Server & Infrastructure Management (36 Atomic Issue + PR Pairs)

**Milestone:** `Phase 4: Multi-Server Infrastructure`  
**Target Window:** Jan 2028 - Apr 2028  
**Goal:** Centralized multi-server management, resource monitoring, optional lightweight Go agent, live log streaming, NAT traversal, and Infrastructure Provider SDK.

```mermaid
flowchart TB
    CP["AutoDeploy Control Plane"] --> SSH["SSH Connector (Default)"]
    CP <--> Hub["mTLS Agent Enrollment & Heartbeat Hub"]
    Hub <--> Agent["autodeploy-agent (Outbound / NAT)"]
    CP --> SDK["Infrastructure Provider SDK"]
```

---

### 1. Add Server Groups & Tags DB Schema

**Roadmap Reference:** `Phase 4 - Item 1` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `feat(db): add server_groups and server_tags migrations`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:db`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Add SQLite/PostgreSQL migrations for grouping servers and attaching environment/region tags (`homelab`, `prod-eu`). Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Dual-DB migration tests pass.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/server-groups-schema` -> `main`
- **PR Title:** `feat(db): add server groups and tags migrations`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(db): add server_groups and server_tags migrations` under `internal/store/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 2. Implement Server Grouping & Filtering API

**Roadmap Reference:** `Phase 4 - Item 2` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `feat(infra): implement server grouping and tag filtering endpoints`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Add `/api/v1/servers` filter by group/tag/status and group assignment endpoints. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] OpenAPI spec and unit tests updated.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/server-grouping-api` -> `main`
- **PR Title:** `feat(infra): implement server grouping and tag filtering`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): implement server grouping and tag filtering endpoints` under `internal/infra/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 3. Implement Application-to-Server Placement Mapping

**Roadmap Reference:** `Phase 4 - Item 3` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `feat(deployer): implement app-to-server placement and routing`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:deployer`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Bind application environments to specific target servers and dispatch builds/deploys accordingly. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Rejects deploying to offline or unverified servers.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/app-server-placement` -> `main`
- **PR Title:** `feat(deployer): implement app-to-server placement`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): implement app-to-server placement and routing` under `internal/deployer/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 4. Implement Server Maintenance Mode & Drain Flag

**Roadmap Reference:** `Phase 4 - Item 4` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `feat(infra): add server maintenance mode to pause new deploys`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:medium`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
- **Estimate:** `2 Story Points`
- **Component:** `internal/infra/`

**Architecture Flow:**
```mermaid
flowchart LR
    Control["Control Plane"] --> Target["internal/infra/"]
    Target --> Channel["SSH / mTLS Agent / Provider API"]
    Channel -->|"Health & Routing"| Host["Target Infrastructure"]
```

- **Problem Statement:**
  Allow marking servers as `maintenance` to block new deployments while keeping existing apps visible. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] State changes recorded in `audit_events`.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/server-maintenance-mode` -> `main`
- **PR Title:** `feat(infra): add server maintenance mode`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): add server maintenance mode to pause new deploys` under `internal/infra/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 5. Implement Server Metrics Schema & Retention

**Roadmap Reference:** `Phase 4 - Item 5` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `feat(db): add server_metrics time-series table and pruning`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:db`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Store periodic server metrics with configurable retention pruning so DB size stays bounded. Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Pruning job tested on both SQLite and PostgreSQL.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/server-metrics-schema` -> `main`
- **PR Title:** `feat(db): add server metrics table and retention pruning`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(db): add server_metrics time-series table and pruning` under `internal/store/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 6. Implement CPU & RAM Metrics Collector

**Roadmap Reference:** `Phase 4 - Item 6` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `feat(infra): collect host CPU and memory metrics over SSH/agent`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:high`, `gsoc-candidate`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Collect CPU load, total/used RAM, and swap usage with configurable polling frequency. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Low overhead verified on constrained homelab nodes.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/metrics-cpu-ram` -> `main`
- **PR Title:** `feat(infra): collect host CPU and memory metrics`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): collect host CPU and memory metrics over SSH/agent` under `internal/infra/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 7. Implement Disk & Network Metrics Collector

**Roadmap Reference:** `Phase 4 - Item 7` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `feat(infra): collect host disk usage and network I/O metrics`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:high`, `gsoc-candidate`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Collect filesystem usage/inodes and network RX/TX rates per server. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Surfaces low-disk warnings before BuildKit runs out of space.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/metrics-disk-net` -> `main`
- **PR Title:** `feat(infra): collect host disk and network metrics`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): collect host disk usage and network I/O metrics` under `internal/infra/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 8. Expose Server Metrics Query API

**Roadmap Reference:** `Phase 4 - Item 8` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `feat(infra): add /api/v1/servers/{id}/metrics time-range endpoint`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:medium`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
- **Estimate:** `2 Story Points`
- **Component:** `internal/infra/`

**Architecture Flow:**
```mermaid
flowchart LR
    Control["Control Plane"] --> Target["internal/infra/"]
    Target --> Channel["SSH / mTLS Agent / Provider API"]
    Channel -->|"Health & Routing"| Host["Target Infrastructure"]
```

- **Problem Statement:**
  Expose time-windowed server metrics (`1h`, `24h`, `7d`) with downsampling for dashboard charts. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Respects RBAC permissions.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/server-metrics-api` -> `main`
- **PR Title:** `feat(infra): add server metrics query API`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): add /api/v1/servers/{id}/metrics time-range endpoint` under `internal/infra/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 9. Build Multi-Server Inventory & Tag Filter UI

**Roadmap Reference:** `Phase 4 - Item 9` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `feat(dx): build multi-server inventory and group/tag filter UI`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:dx`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Show all registered servers, group/tag filters, connectivity badges, and mapped app counts. Without a dedicated, well-bounded implementation in `web/src/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `web/src/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Highlights offline or maintenance-mode servers clearly.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/multi-server-inventory-ui` -> `main`
- **PR Title:** `feat(dx): build multi-server inventory UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): build multi-server inventory and group/tag filter UI` under `web/src/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 10. Build Server Detail & Resource Charts UI

**Roadmap Reference:** `Phase 4 - Item 10` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `feat(dx): build server detail page with CPU, RAM, disk, and net charts`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:dx`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Render lightweight SVG/canvas resource charts and hosted apps list on the server detail page. Without a dedicated, well-bounded implementation in `internal/api/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/api/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Accessible and responsive on mobile viewports.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/server-metrics-charts-ui` -> `main`
- **PR Title:** `feat(dx): build server resource charts UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): build server detail page with CPU, RAM, disk, and net charts` under `internal/api/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 11. Build Server Onboarding Wizard UI

**Roadmap Reference:** `Phase 4 - Item 11` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `feat(dx): build SSH and agent server onboarding wizard UI`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:dx`, `priority:medium`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Guide users through SSH key setup, host-key verification, capability probe results, or agent enrollment. Without a dedicated, well-bounded implementation in `web/src/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `web/src/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Displays clear diagnostics if Docker/BuildKit is missing.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/server-onboarding-ui` -> `main`
- **PR Title:** `feat(dx): build server onboarding wizard UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): build SSH and agent server onboarding wizard UI` under `web/src/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 12. Author Lightweight Go Agent Protocol ADR

**Roadmap Reference:** `Phase 4 - Item 12` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `docs(adr): specify optional Go agent mTLS and RPC protocol`
- **Labels:** `type:adr`, `phase:4-multiserver`, `module:infra`, `module:security`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Record the outbound-first mTLS protocol, enrollment tokens, and framing for the optional `autodeploy-agent`. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] SSH-only mode remains fully supported without the agent.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/adr-go-agent-protocol` -> `main`
- **PR Title:** `docs(adr): specify Go agent mTLS protocol`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(adr): specify optional Go agent mTLS and RPC protocol` under `internal/infra/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 13. Implement Agent Enrollment Token & CA Issuing

**Roadmap Reference:** `Phase 4 - Item 13` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `feat(security): implement short-lived agent enrollment tokens and mTLS CA`
- **Labels:** `type:security`, `phase:4-multiserver`, `module:security`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Generate single-use enrollment tokens and sign short-lived client certs for verified nodes. Without a dedicated, well-bounded implementation in `internal/security/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/security/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Supports cert revocation and rotation.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `security/agent-mtls-ca` -> `main`
- **PR Title:** `feat(security): add agent enrollment tokens and mTLS CA`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(security): implement short-lived agent enrollment tokens and mTLS CA` under `internal/security/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 14. Implement Control-Plane Agent Heartbeat Hub

**Roadmap Reference:** `Phase 4 - Item 14` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `feat(infra): implement persistent agent connection and heartbeat hub`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Accept outbound mTLS connections from agents, track live heartbeats, and mark stale agents offline. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Handles reconnect storms cleanly with bounded goroutines.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/agent-heartbeat-hub` -> `main`
- **PR Title:** `feat(infra): implement agent connection and heartbeat hub`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): implement persistent agent connection and heartbeat hub` under `internal/infra/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 15. Bootstrap `autodeploy-agent` Binary

**Roadmap Reference:** `Phase 4 - Item 15` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `feat(infra): initialize cmd/autodeploy-agent binary for Linux`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:critical`, `gsoc-candidate`, `homelab`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Create `cmd/autodeploy-agent` with enrollment command, mTLS dialer, and systemd unit. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Cross-compiles for `linux/amd64` and `linux/arm64`.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/autodeploy-agent-init` -> `main`
- **PR Title:** `feat(infra): initialize autodeploy-agent binary`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): initialize cmd/autodeploy-agent binary for Linux` under `internal/infra/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 16. Implement Agent Command & File RPCs

**Roadmap Reference:** `Phase 4 - Item 16` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `feat(infra): implement bounded command execution and file transfer in agent`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Execute allowlisted deployment/Docker operations and stream output back over the mTLS channel. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Enforces command timeouts and cancellation.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/agent-command-rpc` -> `main`
- **PR Title:** `feat(infra): add command execution RPCs to agent`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): implement bounded command execution and file transfer in agent` under `internal/infra/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 17. Implement Agent Local Metrics Reporter

**Roadmap Reference:** `Phase 4 - Item 17` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `feat(infra): push host CPU/RAM/disk/net metrics from agent to hub`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:medium`, `homelab`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Sample host metrics locally on the agent and push batched updates to the control plane. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Zero polling overhead when idle.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/agent-metrics-reporter` -> `main`
- **PR Title:** `feat(infra): push host metrics from agent`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): push host CPU/RAM/disk/net metrics from agent to hub` under `internal/infra/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 18. Implement `AgentConnector` (`ServerConnector`)

**Roadmap Reference:** `Phase 4 - Item 18` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `feat(deployer): implement AgentConnector matching ServerConnector contract`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:deployer`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Implement `ServerConnector` over the persistent agent channel so deploys work identically to SSH. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Passes the shared `ServerConnector` conformance test suite.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/agent-server-connector` -> `main`
- **PR Title:** `feat(deployer): implement AgentConnector`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): implement AgentConnector matching ServerConnector contract` under `internal/deployer/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 19. Implement Live Build & Container Log Streaming Backend

**Roadmap Reference:** `Phase 4 - Item 19` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `feat(core): stream live build and container logs over WebSocket/SSE`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:core`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Multiplex live log chunks from agent/SSH to authorized WebSocket/SSE subscribers with in-flight secret redaction. Without a dedicated, well-bounded implementation in `internal/core/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/core/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Cleans up slow/disconnected subscribers without leaking goroutines.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/live-log-streaming-api` -> `main`
- **PR Title:** `feat(core): implement WebSocket/SSE live log streaming`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(core): stream live build and container logs over WebSocket/SSE` under `internal/core/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 20. Connect Live Log Streaming to Dashboard & CLI

**Roadmap Reference:** `Phase 4 - Item 20` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `feat(dx): add live log tailing in dashboard viewer and CLI logs -f`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:dx`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Subscribe to live log streams in the React log viewer and `autodeploy logs -f`. Without a dedicated, well-bounded implementation in `web/src/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `web/src/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Handles reconnect and backpressure cleanly.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/live-log-ui-cli` -> `main`
- **PR Title:** `feat(dx): add live log streaming to UI and CLI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): add live log tailing in dashboard viewer and CLI logs -f` under `web/src/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 21. Implement Outbound NAT Traversal & Auto-Reconnect

**Roadmap Reference:** `Phase 4 - Item 21` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `feat(infra): support NAT/CGNAT nodes via outbound agent reconnect backoff`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:high`, `homelab`, `gsoc-candidate`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Ensure homelab nodes behind CGNAT/firewalls (zero open inbound ports) stay reachable via outbound mTLS with jittered backoff. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Tested behind simulated NAT with inbound traffic blocked.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/agent-nat-traversal` -> `main`
- **PR Title:** `feat(infra): add outbound NAT traversal and reconnect backoff`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): support NAT/CGNAT nodes via outbound agent reconnect backoff` under `internal/infra/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 22. Implement Homelab Node Discovery Helper

**Roadmap Reference:** `Phase 4 - Item 22` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `feat(infra): add optional LAN mDNS discovery helper for local homelab nodes`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:low`, `homelab`, `good first issue`, `gsoc-candidate`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
- **Estimate:** `2 Story Points`
- **Component:** `internal/infra/`

**Architecture Flow:**
```mermaid
flowchart LR
    Control["Control Plane"] --> Target["internal/infra/"]
    Target --> Channel["SSH / mTLS Agent / Provider API"]
    Channel -->|"Health & Routing"| Host["Target Infrastructure"]
```

- **Problem Statement:**
  Optionally discover local Linux/AutoDeploy nodes on the same LAN during homelab onboarding. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Strictly opt-in; zero broadcast traffic when disabled.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/homelab-mdns-discovery` -> `main`
- **PR Title:** `feat(infra): add optional LAN discovery helper`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): add optional LAN mDNS discovery helper for local homelab nodes` under `internal/infra/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 23. Implement Server Resource Allocation & Capacity Checks

**Roadmap Reference:** `Phase 4 - Item 23` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `feat(deployer): track reserved CPU/RAM per server and check pre-deploy capacity`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:deployer`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Track allocated CPU/RAM across apps on each node and warn/block when overcommitted. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Unit tests cover overcommit warnings and explicit overrides.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/server-capacity-checks` -> `main`
- **PR Title:** `feat(deployer): add server capacity allocation checks`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): track reserved CPU/RAM per server and check pre-deploy capacity` under `internal/deployer/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 24. Implement Multi-Server Coordinated Rolling Deployment

**Roadmap Reference:** `Phase 4 - Item 24` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `feat(deployer): support rolling deployment across multiple target servers`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:deployer`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Deploy an environment mapped to multiple servers sequentially with per-node readiness verification. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Failure on node N halts rollout and preserves healthy releases on remaining nodes.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/multi-server-rolling-deploy` -> `main`
- **PR Title:** `feat(deployer): support multi-server rolling deployments`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): support rolling deployment across multiple target servers` under `internal/deployer/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 25. Implement Multi-Server Rollback Coordination

**Roadmap Reference:** `Phase 4 - Item 25` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `feat(deployer): coordinate rollback across all servers in a multi-node deploy`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:deployer`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Roll back already-updated nodes if a later node fails readiness during a multi-server rollout. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Leaves cluster in a consistent release version.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/multi-server-rollback` -> `main`
- **PR Title:** `feat(deployer): add multi-server coordinated rollback`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(deployer): coordinate rollback across all servers in a multi-node deploy` under `internal/deployer/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 26. Implement CLI Server Management Commands

**Roadmap Reference:** `Phase 4 - Item 26` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `feat(dx): add CLI servers list, probe, and maintenance commands`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:dx`, `priority:medium`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Manage servers, inspect capability probes, and toggle maintenance mode from `autodeploy servers`. Without a dedicated, well-bounded implementation in `cmd/autodeploy-cli/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `cmd/autodeploy-cli/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Supports `--json` output.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/cli-servers-cmds` -> `main`
- **PR Title:** `feat(dx): add CLI server management commands`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): add CLI servers list, probe, and maintenance commands` under `cmd/autodeploy-cli/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 27. Define Infrastructure Provider SDK Interfaces

**Roadmap Reference:** `Phase 4 - Item 27` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `feat(infra): implement CloudProvider SDK interfaces and conformance suite`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:high`, `gsoc-candidate`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Define standardized Go interfaces (`ProvisionServer`, `DestroyServer`, `ListRegions`, `GetStatus`) and conformance tests. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Decouples AutoDeploy core from any cloud vendor.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/infra-provider-sdk` -> `main`
- **PR Title:** `feat(infra): implement Infrastructure Provider SDK`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): implement CloudProvider SDK interfaces and conformance suite` under `internal/infra/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 28. Implement Provider Credential Management API & UI

**Roadmap Reference:** `Phase 4 - Item 28` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `feat(infra): add encrypted cloud provider credential store and UI`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:security`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Store cloud provider API keys in the encrypted secret vault and allow managing them in Settings. Without a dedicated, well-bounded implementation in `internal/security/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/security/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Keys masked after save; audit-logged on create/delete.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/provider-credentials-ui` -> `main`
- **PR Title:** `feat(infra): add encrypted provider credentials store`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): add encrypted cloud provider credential store and UI` under `internal/security/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 29. Implement Reference VPS Provider Adapter (Hetzner / DigitalOcean)

**Roadmap Reference:** `Phase 4 - Item 29` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `feat(infra): add first reference VPS provider adapter using Provider SDK`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:medium`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Implement a reference VPS provider adapter passing the Provider SDK conformance suite. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Mocked HTTP integration tests pass in CI.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/reference-vps-provider` -> `main`
- **PR Title:** `feat(infra): add reference VPS provider adapter`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): add first reference VPS provider adapter using Provider SDK` under `internal/infra/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 30. Implement Automated Server Provisioning & SSH Bootstrap

**Roadmap Reference:** `Phase 4 - Item 30` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `feat(infra): auto-onboard newly provisioned VPS nodes via cloud-init`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Provision a VPS via Provider SDK with cloud-init installing Docker/BuildKit and registering SSH/agent access. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Tested with mocked provider and local VM/container.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/cloud-init-auto-onboard` -> `main`
- **PR Title:** `feat(infra): auto-onboard provisioned VPS via cloud-init`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): auto-onboard newly provisioned VPS nodes via cloud-init` under `internal/infra/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 31. Benchmark `autodeploy-agent` Memory & CPU on ARM64

**Roadmap Reference:** `Phase 4 - Item 31` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `perf(infra): benchmark autodeploy-agent footprint on ARM64 and mini PC`
- **Labels:** `type:chore`, `phase:4-multiserver`, `module:infra`, `priority:medium`, `homelab`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Measure idle and streaming RAM/CPU of `autodeploy-agent` on constrained ARM64/x86 hardware. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Results documented in `HOMELAB.md`.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `perf/agent-arm64-benchmark` -> `main`
- **PR Title:** `perf(infra): benchmark autodeploy-agent footprint`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `perf(infra): benchmark autodeploy-agent footprint on ARM64 and mini PC` under `internal/infra/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 32. Add Agent Security & Revocation Tests

**Roadmap Reference:** `Phase 4 - Item 32` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `test(security): verify mTLS cert revocation and unauthorized agent rejection`
- **Labels:** `type:security`, `phase:4-multiserver`, `module:security`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Test expired enrollment tokens, revoked client certs, and mismatched host identities. Without a dedicated, well-bounded implementation in `internal/security/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/security/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] All negative security tests pass in CI.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `test/agent-mtls-security` -> `main`
- **PR Title:** `test(security): add agent mTLS revocation tests`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `test(security): verify mTLS cert revocation and unauthorized agent rejection` under `internal/security/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 33. Add Multi-Server & NAT Simulation E2E Tests

**Roadmap Reference:** `Phase 4 - Item 33` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `test(deployer): add multi-server rolling deploy and agent reconnect E2E tests`
- **Labels:** `type:chore`, `phase:4-multiserver`, `module:deployer`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Simulate a 2-node deployment with node 2 readiness failure and agent network drop/reconnect. Without a dedicated, well-bounded implementation in `internal/deployer/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/deployer/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Runs reliably in CI.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `test/multi-server-e2e` -> `main`
- **PR Title:** `test(deployer): add multi-server and agent reconnect E2E tests`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `test(deployer): add multi-server rolling deploy and agent reconnect E2E tests` under `internal/deployer/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 34. Document Multi-Server & Agent Setup

**Roadmap Reference:** `Phase 4 - Item 34` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `docs(ops): update SERVER_SETUP.md for multi-server and Go agent`
- **Labels:** `type:docs`, `phase:4-multiserver`, `homelab`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
- **Estimate:** `2 Story Points`
- **Component:** `SERVER_SETUP.md`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["SERVER_SETUP.md"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Document SSH vs agent trade-offs, enrollment steps, and firewall/NAT tips. Without a dedicated, well-bounded implementation in `SERVER_SETUP.md`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `SERVER_SETUP.md` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Clear diagrams for outbound-only homelab nodes.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/multi-server-agent-guide` -> `main`
- **PR Title:** `docs(ops): document multi-server and Go agent setup`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(ops): update SERVER_SETUP.md for multi-server and Go agent` under `SERVER_SETUP.md` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 35. Document Provider SDK for Contributors

**Roadmap Reference:** `Phase 4 - Item 35` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `docs(integrations): add CloudProvider SDK implementation guide`
- **Labels:** `type:docs`, `phase:4-multiserver`, `module:infra`, `good first issue`, `gsoc-candidate`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
- **Estimate:** `2 Story Points`
- **Component:** `internal/infra/`

**Architecture Flow:**
```mermaid
flowchart LR
    Control["Control Plane"] --> Target["internal/infra/"]
    Target --> Channel["SSH / mTLS Agent / Provider API"]
    Channel -->|"Health & Routing"| Host["Target Infrastructure"]
```

- **Problem Statement:**
  Publish a contributor guide for writing new cloud/VPS provider adapters. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Includes conformance test checklist.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/provider-sdk-guide` -> `main`
- **PR Title:** `docs(integrations): add CloudProvider SDK guide`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(integrations): add CloudProvider SDK implementation guide` under `internal/infra/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 36. Publish Phase 4 (`v0.5.0-beta`) Release Notes

**Roadmap Reference:** `Phase 4 - Item 36` (`docs/product/issues/phase-4.md`)

#### Issue Specification
- **Title:** `chore(release): prepare v0.5.0-beta changelog and milestone sign-off`
- **Labels:** `type:chore`, `phase:4-multiserver`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 4: Multi-Server Infrastructure`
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
  Update `CHANGELOG.md` and verify all Phase 4 multi-server exit criteria. Without a dedicated, well-bounded implementation in `internal/core/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/core/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] All Phase 4 E2E and security tests pass.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `chore/release-v0-5-0-beta` -> `main`
- **PR Title:** `chore(release): prepare v0.5.0-beta changelog`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `chore(release): prepare v0.5.0-beta changelog and milestone sign-off` under `internal/core/` to satisfy Phase 4 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).
