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
- **Issue Title:** `feat(core): initialize go.mod and cmd/autodeploy entrypoint`
- **Labels:** `type:feature`, `phase:1-engine`, `module:core`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Initialize `go.mod`, `cmd/autodeploy/main.go`, and graceful SIGINT/SIGTERM shutdown.
  ## Acceptance Criteria
  - [ ] `go build ./cmd/autodeploy` succeeds cleanly.
  ```
- **Paired PR:** Branch `feat/go-module-entrypoint` | Title `feat(core): initialize Go module and entrypoint` | `Closes #<issue>`

### 2. Scaffold `internal/` Package Layout & Go CI
- **Issue Title:** `chore(ci): scaffold internal/ module packages and Go test/vet CI`
- **Labels:** `type:chore`, `phase:1-engine`, `module:core`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Create `internal/` package directories per `MODULES.md` and configure `.github/workflows/ci.yml` for `go vet` and `go test`.
  ## Acceptance Criteria
  - [ ] CI runs on every PR targeting `main`.
  ```
- **Paired PR:** Branch `ci/go-package-scaffold` | Title `chore(ci): scaffold internal packages and Go CI` | `Closes #<issue>`

### 3. Implement Typed Configuration Loader
- **Issue Title:** `feat(core): implement typed config loader with YAML/env overrides`
- **Labels:** `type:feature`, `phase:1-engine`, `module:core`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Load and validate control-plane settings (DB driver/DSN, listen address, workdir, log level).
  ## Acceptance Criteria
  - [ ] Invalid config fails fast with clear errors and unit tests.
  ```
- **Paired PR:** Branch `feat/config-loader` | Title `feat(core): add typed configuration loader` | `Closes #<issue>`

### 4. Implement Structured JSON Logger
- **Issue Title:** `feat(core): implement slog-based structured JSON logger`
- **Labels:** `type:feature`, `phase:1-engine`, `module:core`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Configure structured JSON logging with request/deployment correlation IDs.
  ## Acceptance Criteria
  - [ ] Configurable log levels (`debug`, `info`, `warn`, `error`).
  ```
- **Paired PR:** Branch `feat/structured-logger` | Title `feat(core): add slog JSON logger` | `Closes #<issue>`

### 5. Implement Secret Redaction Middleware
- **Issue Title:** `feat(security): add automatic secret redaction filter for logs`
- **Labels:** `type:security`, `phase:1-engine`, `module:security`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Strip registered secret values, tokens, and SSH private keys before any log line is written.
  ## Acceptance Criteria
  - [ ] Unit tests verify secrets never leak into log output.
  ```
- **Paired PR:** Branch `security/log-secret-redaction` | Title `feat(security): add log secret redaction filter` | `Closes #<issue>`

### 6. Implement AES-256-GCM Secret Vault
- **Issue Title:** `feat(security): implement AES-256-GCM secret encryption at rest`
- **Labels:** `type:security`, `phase:1-engine`, `module:security`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Encrypt SSH keys and sensitive credentials at rest before database persistence.
  ## Acceptance Criteria
  - [ ] Plaintext keys are never persisted or logged.
  ```
- **Paired PR:** Branch `security/aes-secret-vault` | Title `feat(security): implement AES-256-GCM secret vault` | `Closes #<issue>`

### 7. Implement SQLite WAL Store
- **Issue Title:** `feat(db): implement SQLite connection pool with WAL mode`
- **Labels:** `type:feature`, `phase:1-engine`, `module:db`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Configure SQLite driver with WAL mode, foreign keys, and busy timeout for single-node reliability.
  ## Acceptance Criteria
  - [ ] Concurrent read/write tests pass without `SQLITE_BUSY` failures.
  ```
- **Paired PR:** Branch `feat/sqlite-wal-store` | Title `feat(db): implement SQLite WAL store` | `Closes #<issue>`

### 8. Implement Embedded Versioned Migration Runner
- **Issue Title:** `feat(db): implement embedded SQL migration runner`
- **Labels:** `type:feature`, `phase:1-engine`, `module:db`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Execute embedded SQL migrations idempotently on startup with schema version tracking.
  ## Acceptance Criteria
  - [ ] Supports status inspection and safe forward migrations.
  ```
- **Paired PR:** Branch `feat/sql-migration-runner` | Title `feat(db): add embedded SQL migration runner` | `Closes #<issue>`

### 9. Add Core Entity Schema Migrations
- **Issue Title:** `feat(db): add 0001_initial_schema for servers, apps, deployments, releases`
- **Labels:** `type:feature`, `phase:1-engine`, `module:db`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Define tables for `servers`, `applications`, `deployments`, `releases`, `deployment_logs`, and `audit_events`.
  ## Acceptance Criteria
  - [ ] Applies cleanly to both SQLite and PostgreSQL.
  ```
- **Paired PR:** Branch `feat/core-entity-schema` | Title `feat(db): add initial core schema migration` | `Closes #<issue>`

### 10. Implement PostgreSQL Driver Parity & Dual-DB CI
- **Issue Title:** `feat(db): add PostgreSQL repository parity and dual-DB CI matrix`
- **Labels:** `type:feature`, `phase:1-engine`, `module:db`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Run repository integration tests against both SQLite and PostgreSQL in GitHub Actions.
  ## Acceptance Criteria
  - [ ] CI matrix passes 100% of repository tests on both engines.
  ```
- **Paired PR:** Branch `feat/postgres-dual-db-ci` | Title `feat(db): add PostgreSQL parity and dual-DB CI` | `Closes #<issue>`

### 11. Implement Server Repository CRUD
- **Issue Title:** `feat(infra): implement server registration repository CRUD`
- **Labels:** `type:feature`, `phase:1-engine`, `module:infra`, `module:db`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Implement create, get, list, update, and delete for server records.
  ## Acceptance Criteria
  - [ ] Dual-DB integration tests pass.
  ```
- **Paired PR:** Branch `feat/server-repo-crud` | Title `feat(infra): implement server repository CRUD` | `Closes #<issue>`

### 12. Implement Application Repository CRUD
- **Issue Title:** `feat(core): implement application repository CRUD`
- **Labels:** `type:feature`, `phase:1-engine`, `module:core`, `module:db`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Implement persistence for applications (repo URL, branch, Dockerfile path, port, probe config).
  ## Acceptance Criteria
  - [ ] Dual-DB integration tests pass.
  ```
- **Paired PR:** Branch `feat/app-repo-crud` | Title `feat(core): implement application repository CRUD` | `Closes #<issue>`

### 13. Implement Application Config Validator
- **Issue Title:** `feat(core): add application registration config validator`
- **Labels:** `type:feature`, `phase:1-engine`, `module:core`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Validate repo URLs, port ranges, branch names, and prevent path traversal in Dockerfile paths.
  ## Acceptance Criteria
  - [ ] Comprehensive table-driven unit tests included.
  ```
- **Paired PR:** Branch `feat/app-config-validator` | Title `feat(core): add application config validator` | `Closes #<issue>`

### 14. Define `ServerConnector` Interface & Mock
- **Issue Title:** `feat(infra): define ServerConnector interface and in-memory test double`
- **Labels:** `type:feature`, `phase:1-engine`, `module:infra`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Define the remote execution interface so SSH and future Go agent share one contract.
  ## Acceptance Criteria
  - [ ] Includes mock/fake implementation for fast unit testing.
  ```
- **Paired PR:** Branch `feat/server-connector-interface` | Title `feat(infra): define ServerConnector interface` | `Closes #<issue>`

### 15. Implement SSH `ServerConnector`
- **Issue Title:** `feat(infra): implement SSH ServerConnector with timeouts and retries`
- **Labels:** `type:feature`, `phase:1-engine`, `module:infra`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Implement SSH command execution, file upload, and key-based auth via `golang.org/x/crypto/ssh`.
  ## Acceptance Criteria
  - [ ] Enforces connection and command timeouts.
  ```
- **Paired PR:** Branch `feat/ssh-connector` | Title `feat(infra): implement SSH ServerConnector` | `Closes #<issue>`

### 16. Implement Strict SSH Host-Key Pinning
- **Issue Title:** `feat(security): enforce SSH host-key fingerprint pinning`
- **Labels:** `type:security`, `phase:1-engine`, `module:security`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Verify and pin server host keys during onboarding; reject unknown/changed host keys.
  ## Acceptance Criteria
  - [ ] Zero usage of `ssh.InsecureIgnoreHostKey()`.
  ```
- **Paired PR:** Branch `security/ssh-host-key-pinning` | Title `feat(security): enforce SSH host-key pinning` | `Closes #<issue>`

### 17. Implement Server Capability Probe
- **Issue Title:** `feat(infra): add SSH server probe for OS, arch, Docker, BuildKit, disk`
- **Labels:** `type:feature`, `phase:1-engine`, `module:infra`, `priority:high`, `homelab`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Verify Linux distro, `amd64`/`arm64` arch, Docker daemon, BuildKit, and free disk/RAM on onboarding.
  ## Acceptance Criteria
  - [ ] Returns actionable diagnostics when prerequisites are missing.
  ```
- **Paired PR:** Branch `feat/server-capability-probe` | Title `feat(infra): add SSH server capability probe` | `Closes #<issue>`

### 18. Implement Git Source Checkout & SHA Pinning
- **Issue Title:** `feat(deployer): implement Git clone and exact commit SHA pinning`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Clone target repos into ephemeral build workspaces and resolve/pin the exact commit SHA per release.
  ## Acceptance Criteria
  - [ ] Sanitizes Git URLs and ref names to prevent argument injection.
  ```
- **Paired PR:** Branch `feat/git-sha-pinning` | Title `feat(deployer): implement Git checkout and SHA pinning` | `Closes #<issue>`

### 19. Implement Dockerfile Detector & Context Validator
- **Issue Title:** `feat(runtime): add Dockerfile detector and context path validator`
- **Labels:** `type:feature`, `phase:1-engine`, `module:runtime`, `priority:medium`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Locate `Dockerfile`, validate `.dockerignore`, and reject symlinks escaping the build context.
  ## Acceptance Criteria
  - [ ] Unit tests cover symlink escape attempts and missing Dockerfiles.
  ```
- **Paired PR:** Branch `feat/dockerfile-validator` | Title `feat(runtime): add Dockerfile detector and validator` | `Closes #<issue>`

### 20. Implement Docker BuildKit Image Builder
- **Issue Title:** `feat(runtime): implement Dockerfile image builder via BuildKit`
- **Labels:** `type:feature`, `phase:1-engine`, `module:runtime`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Build OCI images with BuildKit, tagging deterministically as `autodeploy/<app>:<release-id>`.
  ## Acceptance Criteria
  - [ ] Supports build args, target stage, and context cancellation.
  ```
- **Paired PR:** Branch `feat/buildkit-builder` | Title `feat(runtime): implement Docker BuildKit builder` | `Closes #<issue>`

### 21. Enforce Build Isolation & Resource Quotas
- **Issue Title:** `feat(security): enforce build CPU/RAM/disk limits and timeouts`
- **Labels:** `type:security`, `phase:1-engine`, `module:runtime`, `module:security`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Bound BuildKit execution with CPU/memory limits, timeouts, and zero access to control-plane secrets.
  ## Acceptance Criteria
  - [ ] Timed-out builds abort cleanly and return clear diagnostics.
  ```
- **Paired PR:** Branch `security/build-resource-quotas` | Title `feat(security): enforce build limits and isolation` | `Closes #<issue>`

### 22. Implement Mandatory Build Workspace Cleanup
- **Issue Title:** `feat(runtime): guarantee ephemeral build workspace and container cleanup`
- **Labels:** `type:chore`, `phase:1-engine`, `module:runtime`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Ensure temp build dirs and dangling build containers are removed on success, failure, and timeout.
  ## Acceptance Criteria
  - [ ] Integration test verifies zero leftover temp dirs after failed builds.
  ```
- **Paired PR:** Branch `feat/build-workspace-cleanup` | Title `feat(runtime): guarantee ephemeral build cleanup` | `Closes #<issue>`

### 23. Implement Docker Container Create & Start
- **Issue Title:** `feat(runtime): implement Docker container create and start with limits`
- **Labels:** `type:feature`, `phase:1-engine`, `module:runtime`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Create and start application containers with port mappings, restart policies, and CPU/memory caps.
  ## Acceptance Criteria
  - [ ] Integration tests verify container startup and resource flags.
  ```
- **Paired PR:** Branch `feat/container-create-start` | Title `feat(runtime): implement Docker container create and start` | `Closes #<issue>`

### 24. Implement Container Stop, Restart, Inspect & Remove
- **Issue Title:** `feat(runtime): implement container stop, restart, inspect, and remove`
- **Labels:** `type:feature`, `phase:1-engine`, `module:runtime`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Complete container lifecycle operations with graceful stop timeouts.
  ## Acceptance Criteria
  - [ ] Integration tests cover graceful stop and force-remove fallback.
  ```
- **Paired PR:** Branch `feat/container-lifecycle-ops` | Title `feat(runtime): add container stop, restart, inspect, remove` | `Closes #<issue>`

### 25. Implement Per-App Concurrency Locking
- **Issue Title:** `feat(deployer): implement per-application deployment lock`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Prevent overlapping builds/activations for the same application from racing.
  ## Acceptance Criteria
  - [ ] Race-detector tests (`go test -race`) pass.
  ```
- **Paired PR:** Branch `feat/per-app-deploy-lock` | Title `feat(deployer): add per-app deployment lock` | `Closes #<issue>`

### 26. Implement FIFO Deployment Queue
- **Issue Title:** `feat(deployer): implement persistent FIFO deployment queue`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Queue incoming deployment requests per app and support cancellation of queued jobs.
  ## Acceptance Criteria
  - [ ] Queued jobs survive control-plane restarts.
  ```
- **Paired PR:** Branch `feat/deployment-fifo-queue` | Title `feat(deployer): implement persistent FIFO deployment queue` | `Closes #<issue>`

### 27. Implement Durable Deployment State Machine
- **Issue Title:** `feat(deployer): implement deployment state machine with audit transitions`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Persist every state transition (`queued -> building -> staging -> verifying -> active | failed | rolled_back`).
  ## Acceptance Criteria
  - [ ] Invalid transitions return typed errors; transitions emit audit events.
  ```
- **Paired PR:** Branch `feat/deployment-state-machine` | Title `feat(deployer): implement durable deployment state machine` | `Closes #<issue>`

### 28. Implement Detached Server-Side Durable Runner
- **Issue Title:** `feat(deployer): implement detached server-side deployment runner`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Execute deploy steps via a detached runner on the target server with checkpoint state on disk so SSH drops do not abort deploys.
  ## Acceptance Criteria
  - [ ] Runner checkpoints every phase to local state JSON.
  ```
- **Paired PR:** Branch `feat/detached-durable-runner` | Title `feat(deployer): add detached server-side durable runner` | `Closes #<issue>`

### 29. Implement SSH-Disconnect State Reconciliation
- **Issue Title:** `feat(deployer): reconcile in-flight deployments after SSH/control-plane drop`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  On reconnect or restart, query target node runner checkpoints and reconcile DB state cleanly.
  ## Acceptance Criteria
  - [ ] Fault-injection test verifies clean recovery after simulated SSH drop.
  ```
- **Paired PR:** Branch `feat/reconnect-reconciliation` | Title `feat(deployer): add SSH-disconnect state reconciliation` | `Closes #<issue>`

### 30. Implement HTTP Readiness Probes
- **Issue Title:** `feat(deployer): implement HTTP readiness probe with grace period`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Poll staged container HTTP endpoints (2xx/3xx, timeout, interval, consecutive successes) before activation.
  ## Acceptance Criteria
  - [ ] Unhealthy containers fail verification and never receive traffic.
  ```
- **Paired PR:** Branch `feat/http-readiness-probe` | Title `feat(deployer): implement HTTP readiness probe` | `Closes #<issue>`

### 31. Implement TCP Readiness Probes
- **Issue Title:** `feat(deployer): add TCP port readiness probe`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Support TCP dial readiness checks for non-HTTP worker/database containers.
  ## Acceptance Criteria
  - [ ] Unit and integration tests pass.
  ```
- **Paired PR:** Branch `feat/tcp-readiness-probe` | Title `feat(deployer): add TCP readiness probe` | `Closes #<issue>`

### 32. Implement Custom Command Readiness Probes
- **Issue Title:** `feat(deployer): add custom container exec command readiness probe`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:high`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Execute custom health-check commands inside the staged container with timeout enforcement.
  ## Acceptance Criteria
  - [ ] Non-zero exit codes count as probe failures.
  ```
- **Paired PR:** Branch `feat/cmd-readiness-probe` | Title `feat(deployer): add custom command readiness probe` | `Closes #<issue>`

### 33. Implement Previous-Release Preservation
- **Issue Title:** `feat(deployer): preserve previous healthy release images and configs`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Keep the active release running and its image/config preserved while staging and verifying a new release.
  ## Acceptance Criteria
  - [ ] Failed new deployments leave the previous healthy release untouched.
  ```
- **Paired PR:** Branch `feat/release-preservation` | Title `feat(deployer): preserve previous healthy releases` | `Closes #<issue>`

### 34. Implement Readiness-Gated Traffic Activation
- **Issue Title:** `feat(deployer): gate traffic switch strictly on readiness pass`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Switch port/routing bindings to the staged container only after all readiness probes pass.
  ## Acceptance Criteria
  - [ ] E2E test verifies zero requests hit an unready container.
  ```
- **Paired PR:** Branch `feat/readiness-gated-activation` | Title `feat(deployer): gate traffic activation on readiness` | `Closes #<issue>`

### 35. Implement Automatic Rollback Controller
- **Issue Title:** `feat(deployer): implement automatic rollback on readiness failure`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:critical`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Restore the previous healthy release automatically when readiness fails and record failure diagnostics.
  ## Acceptance Criteria
  - [ ] E2E test deploys broken v2 over healthy v1 and verifies v1 stays live.
  ```
- **Paired PR:** Branch `feat/auto-rollback` | Title `feat(deployer): implement automatic rollback on failure` | `Closes #<issue>`

### 36. Implement Fast Manual Rollback
- **Issue Title:** `feat(deployer): implement manual rollback to preserved release without rebuild`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow operators to roll back to a preserved release instantly without re-running Git clone or BuildKit.
  ## Acceptance Criteria
  - [ ] Re-runs readiness checks and records audit event.
  ```
- **Paired PR:** Branch `feat/manual-rollback` | Title `feat(deployer): implement instant manual rollback` | `Closes #<issue>`

### 37. Implement Deployment Logs & History Persistence
- **Issue Title:** `feat(deployer): persist redacted build/deploy logs and release history`
- **Labels:** `type:feature`, `phase:1-engine`, `module:deployer`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Store redacted build/deploy logs linked to `deployment_id` and expose paginated history queries.
  ## Acceptance Criteria
  - [ ] Logs survive restarts and redact secrets.
  ```
- **Paired PR:** Branch `feat/deploy-logs-history` | Title `feat(deployer): persist deployment logs and history` | `Closes #<issue>`

### 38. Implement Release Retention Pruning
- **Issue Title:** `feat(runtime): prune stale release images while protecting rollback targets`
- **Labels:** `type:chore`, `phase:1-engine`, `module:runtime`, `priority:medium`, `homelab`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Remove old unused release images beyond configured retention count while protecting active and rollback images.
  ## Acceptance Criteria
  - [ ] Active and rollback-eligible images are never pruned.
  ```
- **Paired PR:** Branch `feat/release-image-pruning` | Title `feat(runtime): add safe release image pruning` | `Closes #<issue>`

### 39. Add Phase 1 Happy-Path E2E Test
- **Issue Title:** `test(deployer): add E2E test for register, build, deploy, and readiness`
- **Labels:** `type:chore`, `phase:1-engine`, `module:deployer`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add automated E2E test exercising full Phase 1 happy-path deployment against local Docker.
  ## Acceptance Criteria
  - [ ] Runs reliably in GitHub Actions CI.
  ```
- **Paired PR:** Branch `test/phase1-e2e-happy` | Title `test(deployer): add Phase 1 happy-path E2E test` | `Closes #<issue>`

### 40. Add Phase 1 Rollback & Disconnect E2E Tests
- **Issue Title:** `test(deployer): add E2E tests for auto-rollback and SSH-drop recovery`
- **Labels:** `type:chore`, `phase:1-engine`, `module:deployer`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Verify readiness-failure auto-rollback, manual rollback, and SSH-drop reconciliation end-to-end.
  ## Acceptance Criteria
  - [ ] Zero orphan containers left after tests.
  ```
- **Paired PR:** Branch `test/phase1-e2e-recovery` | Title `test(deployer): add Phase 1 rollback and recovery E2E tests` | `Closes #<issue>`

### 41. Create Minimal Linux Installer & Systemd Unit
- **Issue Title:** `chore(ops): add minimal Linux install script and hardened systemd unit`
- **Labels:** `type:chore`, `phase:1-engine`, `module:core`, `priority:high`, `homelab`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Provide a minimal single-node Linux installer and `autodeploy.service` systemd unit.
  ## Acceptance Criteria
  - [ ] Tested on minimal Ubuntu/Debian with SQLite default.
  ```
- **Paired PR:** Branch `chore/minimal-linux-installer` | Title `chore(ops): add minimal Linux installer and systemd unit` | `Closes #<issue>`

### 42. Run & Publish Idle Resource Footprint Benchmark
- **Issue Title:** `perf(core): benchmark idle CPU/RAM/disk on constrained hardware`
- **Labels:** `type:chore`, `phase:1-engine`, `module:core`, `priority:high`, `homelab`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Measure idle RAM, CPU, and disk of the Phase 1 minimal profile against the sub-512 MB to 1 GB target.
  ## Acceptance Criteria
  - [ ] Benchmark script and results published in `docs/deployment/INSTALLATION.md`.
  ```
- **Paired PR:** Branch `perf/phase1-idle-benchmark` | Title `perf(core): benchmark minimal profile idle footprint` | `Closes #<issue>`
