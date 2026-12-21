# Phase 1: Core Deployment Engine (30 Issue + PR Pairs)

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

### 1. Initialize Go Module & Control Plane Layout
- **Issue Title:** `Initialize go.mod, cmd/autodeploy, and internal/ package skeleton`
- **Labels:** `type:feature`, `phase:1-engine`, `module:core`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Initialize Go module, `cmd/autodeploy/main.go`, graceful SIGINT/SIGTERM shutdown, and `internal/` module packages per `MODULES.md`.

  ## Acceptance Criteria
  - [ ] `go build ./cmd/autodeploy` succeeds cleanly.
  - [ ] CI workflow runs `go vet` and `go test ./...`.
  ```
- **Paired PR:** Branch `feat/go-control-plane-init` | Title `feat(core): initialize Go module and control-plane skeleton` | `Closes #<issue>`

### 2. Implement Typed Configuration Loader
- **Issue Title:** `Add typed config loader with YAML/env overrides and validation`
- **Labels:** `type:feature`, `phase:1-engine`, `module:core`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Load control-plane config (listen addr, DB engine/DSN, workdir, log level) with strict validation and safe defaults.

  ## Acceptance Criteria
  - [ ] Invalid config fails fast with clear error messages and unit tests.
  ```
- **Paired PR:** Branch `feat/config-loader` | Title `feat(core): add typed configuration loader and validation` | `Closes #<issue>`

### 3. Implement Structured JSON Logger & Secret Redactor
- **Issue Title:** `Implement slog JSON logger with automatic secret redaction`
- **Labels:** `type:feature`, `phase:1-engine`, `module:core`, `module:security`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Build a `slog`-based structured JSON logger with a redaction middleware that masks tokens, SSH keys, and env secrets.

  ## Acceptance Criteria
  - [ ] Unit tests verify registered secrets never appear in serialized logs.
  ```
- **Paired PR:** Branch `feat/json-logger-redaction` | Title `feat(core): add structured JSON logger with secret redaction` | `Closes #<issue>`

### 4. Implement Encrypted Secret & Credential Vault
- **Issue Title:** `Implement envelope-encrypted secret storage for SSH keys and app secrets`
- **Labels:** `type:security`, `phase:1-engine`, `module:security`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Encrypt SSH private keys and sensitive credentials at rest using AES-256-GCM before persisting to DB.

  ## Acceptance Criteria
  - [ ] Plaintext keys are never written to disk or logs; key rotation hook documented.
  ```
- **Paired PR:** Branch `security/encrypted-secret-vault` | Title `feat(security): add AES-256-GCM secret encryption at rest` | `Closes #<issue>`

### 5. Implement SQLite Persistence & Migration Runner
- **Issue Title:** `Implement SQLite store (WAL mode) and embedded SQL migration runner`
- **Labels:** `type:feature`, `phase:1-engine`, `module:db`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Set up embedded versioned SQL migrations and SQLite connection pool with WAL mode and foreign keys enabled.

  ## Acceptance Criteria
  - [ ] Migrations run idempotently on startup with rollback/version tracking.
  ```
- **Paired PR:** Branch `feat/sqlite-migration-runner` | Title `feat(db): implement SQLite WAL store and migration runner` | `Closes #<issue>`

### 6. Define Core Schema (Servers, Apps, Deployments, Releases, Audit)
- **Issue Title:** `Add initial SQLite/PostgreSQL schema migrations for core entities`
- **Labels:** `type:feature`, `phase:1-engine`, `module:db`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Create `0001_initial_schema` migration for `servers`, `applications`, `deployments`, `releases`, `deployment_logs`, and `audit_events`.

  ## Acceptance Criteria
  - [ ] Schema applies cleanly to both SQLite and PostgreSQL.
  ```
- **Paired PR:** Branch `feat/core-db-schema` | Title `feat(db): add initial core schema migrations` | `Closes #<issue>`

### 7. Implement PostgreSQL Repository Parity & Dual-DB CI
- **Issue Title:** `Add PostgreSQL driver support and dual-engine CI integration matrix`
- **Labels:** `type:feature`, `phase:1-engine`, `module:db`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Run all repository integration tests against both SQLite and PostgreSQL in GitHub Actions.

  ## Acceptance Criteria
  - [ ] CI matrix passes repository test suite on both engines.
  ```
- **Paired PR:** Branch `feat/postgres-ci-parity` | Title `feat(db): add PostgreSQL support and dual-DB CI matrix` | `Closes #<issue>`

### 8. Implement Server Repository CRUD
- **Issue Title:** `Implement server registration and inventory repository`
- **Labels:** `type:feature`, `phase:1-engine`, `module:infra`, `module:db`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Implement create, get, list, update status, and delete operations for registered servers.

  ## Acceptance Criteria
  - [ ] Unit and dual-DB integration tests pass.
  ```
- **Paired PR:** Branch `feat/server-repository` | Title `feat(infra): implement server inventory repository` | `Closes #<issue>`

### 9. Implement Application Registration & Config Validation
- **Issue Title:** `Implement application CRUD and configuration validator`
- **Labels:** `type:feature`, `phase:1-engine`, `module:core`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Support registering applications (git URL, branch, Dockerfile path, exposed port, readiness probe config) with strict validation.

  ## Acceptance Criteria
  - [ ] Rejects invalid ports, empty repo URLs, or path traversal in Dockerfile paths.
  ```
- **Paired PR:** Branch `feat/app-crud-validation` | Title `feat(core): implement application CRUD and config validation` | `Closes #<issue>`

### 10. Implement SSH ServerConnector & Host-Key Verification
- **Issue Title:** `Implement SSH ServerConnector with strict host-key verification`
- **Labels:** `type:feature`, `phase:1-engine`, `module:infra`, `module:security`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Implement `ServerConnector` over SSH with key auth, host-key fingerprint pinning, and command execution timeouts.

  ## Acceptance Criteria
  - [ ] Rejects unknown host keys unless explicitly trusted during onboarding.
  ```
- **Paired PR:** Branch `feat/ssh-server-connector` | Title `feat(infra): implement SSH ServerConnector with host-key checks` | `Closes #<issue>`

### 11. Implement Server Onboarding Capability Probe
- **Issue Title:** `Add SSH server capability probe (OS, arch, Docker, BuildKit, disk)`
- **Labels:** `type:feature`, `phase:1-engine`, `module:infra`, `priority:high`, `homelab`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Probe target Linux servers over SSH to verify architecture (`amd64`/`arm64`), Docker daemon, BuildKit, and available disk/RAM.

  ## Acceptance Criteria
  - [ ] Returns structured diagnostics if prerequisites are missing.
  ```
- **Paired PR:** Branch `feat/server-capability-probe` | Title `feat(infra): add SSH server capability probe` | `Closes #<issue>`

### 12. Implement Git Source Checkout & Commit Pinning
- **Issue Title:** `Implement Git clone/checkout and exact commit SHA pinning`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Clone target repositories into ephemeral build workspaces and resolve/pin the exact commit SHA for each release.

  ## Acceptance Criteria
  - [ ] Prevents command injection via sanitized git URLs and ref names.
  ```
- **Paired PR:** Branch `feat/git-checkout-pinning` | Title `feat(deployer): implement Git checkout and commit SHA pinning` | `Closes #<issue>`

### 13. Implement Initial Dockerfile Project Detector
- **Issue Title:** `Add Dockerfile project detector and build context validator`
- **Labels:** `type:feature`, `phase:1-engine`, `module:runtime`, `priority:medium`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Detect `Dockerfile` presence, validate `.dockerignore` / context paths, and reject symlink escapes outside the workspace.

  ## Acceptance Criteria
  - [ ] Unit tests cover missing Dockerfile, custom path, and path-escape rejection.
  ```
- **Paired PR:** Branch `feat/dockerfile-detector` | Title `feat(runtime): add Dockerfile detector and context validator` | `Closes #<issue>`

### 14. Implement Docker BuildKit Image Builder
- **Issue Title:** `Implement Dockerfile image building via Docker BuildKit`
- **Labels:** `type:feature`, `phase:1-engine`, `module:runtime`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Build OCI images with BuildKit, tagging images deterministically with `autodeploy/<app>:<release-id>` and streaming output.

  ## Acceptance Criteria
  - [ ] Supports build args, target stage, and cancellable context.
  ```
- **Paired PR:** Branch `feat/buildkit-builder` | Title `feat(runtime): implement Docker BuildKit image builder` | `Closes #<issue>`

### 15. Enforce Build Isolation, Resource Limits & Cleanup
- **Issue Title:** `Enforce ephemeral build sandboxing, CPU/RAM/disk quotas, and cleanup`
- **Labels:** `type:security`, `phase:1-engine`, `module:runtime`, `module:security`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Run builds with CPU/memory bounds, execution timeouts, no control-plane secret mounts, and guaranteed workspace cleanup.

  ## Acceptance Criteria
  - [ ] Cleanup runs on success, build failure, cancellation, and timeout.
  ```
- **Paired PR:** Branch `security/build-isolation` | Title `feat(runtime): enforce build isolation, quotas, and cleanup` | `Closes #<issue>`

### 16. Implement Docker Container Lifecycle Manager
- **Issue Title:** `Implement Docker container create, start, stop, restart, and remove`
- **Labels:** `type:feature`, `phase:1-engine`, `module:runtime`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Manage container lifecycle, port bindings, restart policies, and CPU/RAM limits on target nodes.

  ## Acceptance Criteria
  - [ ] Integration tests verify container lifecycle and resource limit flags.
  ```
- **Paired PR:** Branch `feat/container-lifecycle` | Title `feat(runtime): implement Docker container lifecycle manager` | `Closes #<issue>`

### 17. Implement Per-App Concurrency Locking & Deployment Queue
- **Issue Title:** `Implement per-application deployment lock and FIFO queue`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Prevent concurrent deployments to the same application from racing by queueing or rejecting overlapping runs cleanly.

  ## Acceptance Criteria
  - [ ] Concurrency tests verify no two builds/activations mutate the same app simultaneously.
  ```
- **Paired PR:** Branch `feat/deployment-lock-queue` | Title `feat(deployer): add per-app deployment locking and queue` | `Closes #<issue>`

### 18. Implement Durable Deployment State Machine
- **Issue Title:** `Implement durable deployment state machine in SQLite/PostgreSQL`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Persist every state transition (`queued -> building -> staging -> verifying -> active | failed | rolled_back`) with timestamps.

  ## Acceptance Criteria
  - [ ] Invalid state transitions are rejected with typed errors.
  ```
- **Paired PR:** Branch `feat/deployment-state-machine` | Title `feat(deployer): implement durable deployment state machine` | `Closes #<issue>`

### 19. Implement Server-Side Durable Runner
- **Issue Title:** `Implement server-side durable deployment runner independent of SSH session`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Execute deployment steps via a detached server-side runner/state file so temporary SSH drops do not abort in-flight deployments.

  ## Acceptance Criteria
  - [ ] Runner writes checkpoint state to disk on the target node.
  ```
- **Paired PR:** Branch `feat/server-durable-runner` | Title `feat(deployer): add detached server-side durable runner` | `Closes #<issue>`

### 20. Implement SSH-Disconnect State Reconciliation
- **Issue Title:** `Implement control-plane reconnect reconciliation for in-flight deploys`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  On control-plane restart or SSH reconnect, query the target node's runner state and reconcile DB state without leaving orphan containers.

  ## Acceptance Criteria
  - [ ] Fault-injection test simulates SSH drop mid-deploy and verifies clean recovery.
  ```
- **Paired PR:** Branch `feat/reconnect-reconciliation` | Title `feat(deployer): implement SSH-disconnect state reconciliation` | `Closes #<issue>`

### 21. Implement HTTP Readiness Probes
- **Issue Title:** `Implement HTTP readiness probe with grace period and retry threshold`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Poll staged container HTTP health endpoints (status 2xx/3xx, timeout, interval, consecutive successes) before activation.

  ## Acceptance Criteria
  - [ ] Unhealthy or timing-out containers fail verification.
  ```
- **Paired PR:** Branch `feat/http-readiness-probe` | Title `feat(deployer): implement HTTP readiness probe` | `Closes #<issue>`

### 22. Implement TCP & Command Readiness Probes
- **Issue Title:** `Add TCP port and custom exec command readiness probes`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:high`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Support TCP dial checks and custom container-exec health commands alongside HTTP probes.

  ## Acceptance Criteria
  - [ ] Unit and integration tests cover all three probe types.
  ```
- **Paired PR:** Branch `feat/tcp-cmd-readiness-probes` | Title `feat(deployer): add TCP and command readiness probes` | `Closes #<issue>`

### 23. Implement Release Preservation & Readiness-Gated Activation
- **Issue Title:** `Preserve previous healthy release and switch traffic only after readiness`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Stage new containers alongside the active release, verify readiness, switch routing/ports, and retain N previous releases.

  ## Acceptance Criteria
  - [ ] Healthy production traffic is never routed to an unverified container.
  ```
- **Paired PR:** Branch `feat/release-preservation-switch` | Title `feat(deployer): preserve previous release and gate traffic switch` | `Closes #<issue>`

### 24. Implement Automatic Rollback on Readiness Failure
- **Issue Title:** `Implement automatic rollback to previous healthy release on failure`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:critical`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Automatically restore the previous healthy release if readiness probes fail, recording failure diagnostics and audit events.

  ## Acceptance Criteria
  - [ ] E2E test deploys a broken v2 over healthy v1 and verifies v1 remains live.
  ```
- **Paired PR:** Branch `feat/auto-rollback` | Title `feat(deployer): implement automatic rollback on readiness failure` | `Closes #<issue>`

### 25. Implement Fast Manual Rollback Without Rebuild
- **Issue Title:** `Implement manual rollback to any preserved release without rebuilding`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow operators to roll back to a preserved release image/config instantly without re-running Git clone or BuildKit.

  ## Acceptance Criteria
  - [ ] Rollback re-runs readiness verification before completing.
  ```
- **Paired PR:** Branch `feat/manual-rollback` | Title `feat(deployer): implement instant manual rollback` | `Closes #<issue>`

### 26. Implement Deployment Log Persistence & History Queries
- **Issue Title:** `Persist build/deploy logs and paginated deployment history`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Store secret-redacted build and deployment logs linked to `deployment_id` and expose paginated history queries.

  ## Acceptance Criteria
  - [ ] Logs survive restarts and pass secret-redaction tests.
  ```
- **Paired PR:** Branch `feat/deployment-logs-history` | Title `feat(deployer): persist deployment logs and release history` | `Closes #<issue>`

### 27. Implement Stale Image & Orphan Container Cleanup
- **Issue Title:** `Add release retention pruning and orphan container cleanup`
- **Labels:** `type:chore`, `phase:1-engine`, `module:runtime`, `priority:medium`, `homelab`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Prune old unused release images beyond the configured retention count while protecting active and rollback-candidate releases.

  ## Acceptance Criteria
  - [ ] Active and latest rollback images are never pruned.
  ```
- **Paired PR:** Branch `feat/release-pruning-cleanup` | Title `feat(runtime): add release image pruning and cleanup` | `Closes #<issue>`

### 28. Add Phase 1 End-to-End Integration Test Suite
- **Issue Title:** `Add E2E test suite covering register, build, deploy, readiness, and rollback`
- **Labels:** `type:chore`, `phase:1-engine`, `module:deployer`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Build automated E2E tests exercising the full Phase 1 lifecycle against a local Docker daemon.

  ## Acceptance Criteria
  - [ ] Tests happy-path deploy, readiness-failure auto-rollback, and manual rollback.
  ```
- **Paired PR:** Branch `test/phase1-e2e-suite` | Title `test(deployer): add Phase 1 end-to-end deployment test suite` | `Closes #<issue>`

### 29. Create Minimal Linux Installer & Systemd Profile
- **Issue Title:** `Create minimal single-node Linux installer and systemd unit`
- **Labels:** `type:chore`, `phase:1-engine`, `module:core`, `priority:high`, `homelab`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Package a minimal installation script and hardened `autodeploy.service` systemd unit for VPS and homelab Linux hosts.

  ## Acceptance Criteria
  - [ ] Tested on Ubuntu/Debian minimal installs with SQLite default.
  ```
- **Paired PR:** Branch `chore/minimal-linux-installer` | Title `chore(ops): add minimal Linux installer and systemd unit` | `Closes #<issue>`

### 30. Run & Publish Idle Resource Footprint Benchmark
- **Issue Title:** `Benchmark idle CPU/RAM/disk footprint on constrained hardware`
- **Labels:** `type:chore`, `phase:1-engine`, `module:core`, `priority:high`, `homelab`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Measure actual idle RAM, CPU, and disk usage of the Phase 1 minimal profile against the sub-512 MB to 1 GB engineering target.

  ## Acceptance Criteria
  - [ ] Reproducible benchmark script and results published in `docs/deployment/INSTALLATION.md`.
  ```
- **Paired PR:** Branch `perf/phase1-idle-benchmark` | Title `perf(core): benchmark minimal profile idle resource footprint` | `Closes #<issue>`
