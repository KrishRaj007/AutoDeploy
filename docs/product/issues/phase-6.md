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
- **Issue Title:** `feat(core): implement typed internal event bus for platform events`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:core`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Emit structured internal events (`deploy.succeeded`, `deploy.failed`, `server.offline`, `backup.failed`, `health.degraded`).
  ## Acceptance Criteria
  - [ ] Non-blocking dispatch prevents slow subscribers from stalling deployments.
  ```
- **Paired PR:** Branch `feat/internal-event-bus` | Title `feat(core): implement internal lifecycle event bus` | `Closes #<issue>`

### 2. Implement Workflow Definition Schema & Validator
- **Issue Title:** `feat(core): define workflow DAG schema with triggers and conditions`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:core`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Validate declarative workflow definitions (event/cron triggers, step conditions, retry policies) and reject cyclic loops.
  ## Acceptance Criteria
  - [ ] Unit tests cover cycle detection and invalid conditions.
  ```
- **Paired PR:** Branch `feat/workflow-schema-validator` | Title `feat(core): add workflow schema and cycle validator` | `Closes #<issue>`

### 3. Implement Event-Driven Workflow Execution Engine
- **Issue Title:** `feat(core): implement workflow runner with step retries and history`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:core`, `priority:critical`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Execute multi-step workflows on event triggers with persistent step state, retries, and cancellation.
  ## Acceptance Criteria
  - [ ] Enforces loop-depth guard against self-triggering event storms.
  ```
- **Paired PR:** Branch `feat/workflow-execution-engine` | Title `feat(core): implement event-driven workflow engine` | `Closes #<issue>`

### 4. Implement Cron-Scheduled Workflow Triggers
- **Issue Title:** `feat(core): add cron schedule trigger support to workflow engine`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:core`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Support standard 5-field cron triggers for maintenance, backup, and scheduled rollout workflows.
  ## Acceptance Criteria
  - [ ] Persists next/last run timestamps across restarts.
  ```
- **Paired PR:** Branch `feat/workflow-cron-triggers` | Title `feat(core): add cron triggers to workflow engine` | `Closes #<issue>`

### 5. Add Reusable Workflow Automation Templates
- **Issue Title:** `feat(dx): add starter workflow templates (auto-backup-before-deploy, slack-alert)`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:dx`, `priority:low`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Bundle common automation templates validated in CI.
  ## Acceptance Criteria
  - [ ] Templates import cleanly in UI and CLI.
  ```
- **Paired PR:** Branch `feat/workflow-starter-templates` | Title `feat(dx): add starter workflow automation templates` | `Closes #<issue>`

### 6. Build Workflow Builder & Execution History UI
- **Issue Title:** `feat(dx): build workflow editor, trigger config, and run history UI`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:dx`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow creating workflows, viewing step execution logs, and manually triggering/cancelling runs.
  ## Acceptance Criteria
  - [ ] Displays clear error diagnostics on failed steps.
  ```
- **Paired PR:** Branch `feat/workflow-builder-ui` | Title `feat(dx): build workflow builder and run history UI` | `Closes #<issue>`

### 7. Implement Blue-Green Deployment Orchestrator
- **Issue Title:** `feat(deployer): implement blue-green side-by-side deployment orchestration`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:deployer`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Deploy idle color environment, run full readiness checks, and keep active color untouched until switch.
  ## Acceptance Criteria
  - [ ] Zero downtime verified under continuous HTTP load.
  ```
- **Paired PR:** Branch `feat/blue-green-orchestrator` | Title `feat(deployer): implement blue-green deployment orchestrator` | `Closes #<issue>`

### 8. Implement Atomic Blue-Green Proxy Switch & Instant Revert
- **Issue Title:** `feat(infra): add atomic blue-green proxy switch and instant color revert`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:infra`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Switch `ProxyAdapter` upstream atomically between blue and green, retaining idle color for instant revert.
  ## Acceptance Criteria
  - [ ] Revert completes in sub-second without container restart.
  ```
- **Paired PR:** Branch `feat/blue-green-proxy-switch` | Title `feat(infra): add atomic blue-green proxy switch` | `Closes #<issue>`

### 9. Implement Canary Weighted Traffic Splitting
- **Issue Title:** `feat(infra): support weighted traffic splitting in ProxyAdapter`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:infra`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Configure weighted upstreams (e.g., 90/10, 50/50, 0/100) in reverse proxy routing.
  ## Acceptance Criteria
  - [ ] Integration tests verify weighted distribution.
  ```
- **Paired PR:** Branch `feat/canary-weighted-proxy` | Title `feat(infra): add weighted traffic splitting to ProxyAdapter` | `Closes #<issue>`

### 10. Implement Progressive Canary Rollout Controller
- **Issue Title:** `feat(deployer): implement stepped canary promotion and health-gated auto-abort`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:deployer`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Advance canary weight steps automatically while health/error thresholds pass, or abort to 0% on degradation.
  ## Acceptance Criteria
  - [ ] E2E test verifies automatic canary abort on simulated 5xx spike.
  ```
- **Paired PR:** Branch `feat/canary-rollout-controller` | Title `feat(deployer): implement progressive canary rollout controller` | `Closes #<issue>`

### 11. Build Blue-Green & Canary Rollout UI
- **Issue Title:** `feat(dx): build rollout strategy selector and canary promote/abort UI`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:dx`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Display live blue/green active color or canary traffic split slider with manual promote/abort buttons.
  ## Acceptance Criteria
  - [ ] Restricted to Admin/Operator roles.
  ```
- **Paired PR:** Branch `feat/rollout-strategy-ui` | Title `feat(dx): build blue-green and canary rollout UI` | `Closes #<issue>`

### 12. Implement Automated Workload Failure Recovery Policies
- **Issue Title:** `feat(deployer): implement automated recovery policies with crash-loop backoff`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:deployer`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Configure bounded restart attempts, fallback to previous release, and exponential crash-loop backoff.
  ## Acceptance Criteria
  - [ ] Prevents infinite restart storms and emits incident events.
  ```
- **Paired PR:** Branch `feat/auto-recovery-policies` | Title `feat(deployer): add automated failure recovery policies` | `Closes #<issue>`

### 13. Implement Resource-Aware Multi-Server Scheduler
- **Issue Title:** `feat(deployer): implement resource-aware placement scheduler`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:deployer`, `priority:high`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Score candidate servers by available CPU/RAM, tags, and anti-affinity rules for automated placement.
  ## Acceptance Criteria
  - [ ] Unit tests cover tie-breaking, overcommit rejection, and tag constraints.
  ```
- **Paired PR:** Branch `feat/resource-aware-scheduler` | Title `feat(deployer): implement resource-aware scheduler` | `Closes #<issue>`

### 14. Implement Multi-Replica Horizontal Scaling Backend
- **Issue Title:** `feat(runtime): support N-replica container scaling per app environment`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:runtime`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Scale stateless applications to N replicas across one or more servers with unique instance IDs.
  ## Acceptance Criteria
  - [ ] Scaling down drains connections gracefully before container stop.
  ```
- **Paired PR:** Branch `feat/horizontal-replica-scaling` | Title `feat(runtime): implement multi-replica scaling` | `Closes #<issue>`

### 15. Implement Reverse Proxy Upstream Load Balancing
- **Issue Title:** `feat(infra): load-balance proxy upstreams across healthy app replicas`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:infra`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Register all healthy replica endpoints in `ProxyAdapter` and remove unhealthy replicas automatically.
  ## Acceptance Criteria
  - [ ] Integration test verifies unhealthy replica removal.
  ```
- **Paired PR:** Branch `feat/proxy-upstream-lb` | Title `feat(infra): add replica load balancing to ProxyAdapter` | `Closes #<issue>`

### 16. Build Scaling & Replica Status UI
- **Issue Title:** `feat(dx): build replica count controls and per-replica health UI`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:dx`, `priority:medium`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow setting desired replica counts and viewing per-replica node placement and health.
  ## Acceptance Criteria
  - [ ] Warns when scaling stateful single-volume apps.
  ```
- **Paired PR:** Branch `feat/scaling-replica-ui` | Title `feat(dx): build scaling and replica status UI` | `Closes #<issue>`

### 17. Author Cross-Server Private Networking ADR
- **Issue Title:** `docs(adr): design encrypted cross-server private networking (WireGuard/overlay)`
- **Labels:** `type:adr`, `phase:6-orchestration`, `module:infra`, `module:security`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Evaluate WireGuard/overlay mesh options for private service-to-service traffic across multi-server clusters.
  ## Acceptance Criteria
  - [ ] Documents NAT traversal and key rotation trade-offs.
  ```
- **Paired PR:** Branch `docs/adr-private-networking` | Title `docs(adr): design cross-server private networking` | `Closes #<issue>`

### 18. Implement Private Service-to-Service Networking
- **Issue Title:** `feat(infra): implement encrypted private overlay networking between nodes`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:infra`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Enable private encrypted inter-node app/DB communication without exposing internal ports publicly.
  ## Acceptance Criteria
  - [ ] Verified in multi-node integration tests.
  ```
- **Paired PR:** Branch `feat/private-overlay-network` | Title `feat(infra): implement encrypted private node networking` | `Closes #<issue>`

### 19. Implement Network Access Policies
- **Issue Title:** `feat(security): add app-to-app private network allowlist policies`
- **Labels:** `type:security`, `phase:6-orchestration`, `module:security`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Restrict which apps can reach internal databases or backend services over private networks.
  ## Acceptance Criteria
  - [ ] Default-deny between unrelated projects.
  ```
- **Paired PR:** Branch `security/private-network-policies` | Title `feat(security): add private network allowlist policies` | `Closes #<issue>`

### 20. Implement Database Branching (Compatible Engines)
- **Issue Title:** `feat(db): implement database branching for supported CoW/logical engines`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:db`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Support fast database branching where supported by the underlying storage/DB driver.
  ## Acceptance Criteria
  - [ ] Gracefully reports unsupported engines without risking data integrity.
  ```
- **Paired PR:** Branch `feat/database-branching` | Title `feat(db): implement database branching for supported engines` | `Closes #<issue>`

### 21. Implement Cluster Grouping & Quorum Health
- **Issue Title:** `feat(infra): implement logical server clusters and aggregate health`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:infra`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Group nodes into logical clusters with aggregate capacity and health reporting.
  ## Acceptance Criteria
  - [ ] Cluster CRUD and health API tests pass.
  ```
- **Paired PR:** Branch `feat/cluster-grouping-health` | Title `feat(infra): implement cluster grouping and health` | `Closes #<issue>`

### 22. Implement Coordinated Cluster Node Draining
- **Issue Title:** `feat(infra): implement cluster node drain and workload rescheduling`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:infra`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Drain apps off a node prior to OS maintenance by rescheduling onto healthy cluster peers.
  ## Acceptance Criteria
  - [ ] Readiness-gated migration prevents downtime during drain.
  ```
- **Paired PR:** Branch `feat/cluster-node-drain` | Title `feat(infra): implement coordinated cluster node drain` | `Closes #<issue>`

### 23. Build Cluster Management UI
- **Issue Title:** `feat(dx): build cluster overview, capacity, and node drain UI`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:dx`, `priority:low`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Display cluster aggregate CPU/RAM, member nodes, and one-click drain controls.
  ## Acceptance Criteria
  - [ ] Confirmation dialog warns if cluster lacks spare capacity.
  ```
- **Paired PR:** Branch `feat/cluster-management-ui` | Title `feat(dx): build cluster management UI` | `Closes #<issue>`

### 24. Author Optional Kubernetes Adapter ADR
- **Issue Title:** `docs(adr): define optional Kubernetes RuntimeAdapter architecture`
- **Labels:** `type:adr`, `phase:6-orchestration`, `module:runtime`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Document how AutoDeploy targets existing K8s clusters as an optional runtime without making K8s mandatory.
  ## Acceptance Criteria
  - [ ] Preserves PDD non-goal: Docker/SSH remain primary default.
  ```
- **Paired PR:** Branch `docs/adr-k8s-runtime-adapter` | Title `docs(adr): define optional Kubernetes RuntimeAdapter` | `Closes #<issue>`

### 25. Implement Kubernetes `Deployment` & `Service` Mapper
- **Issue Title:** `feat(runtime): implement K8s Deployment and Service manifest generation`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:runtime`, `priority:medium`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Translate AutoDeploy app specs (image, env secrets, readiness probes, limits) into Kubernetes manifests.
  ## Acceptance Criteria
  - [ ] Unit tests verify generated YAML/client-go objects.
  ```
- **Paired PR:** Branch `feat/k8s-manifest-mapper` | Title `feat(runtime): implement K8s Deployment/Service mapper` | `Closes #<issue>`

### 26. Implement Kubernetes `RuntimeAdapter` Rollout & Status Sync
- **Issue Title:** `feat(runtime): implement optional Kubernetes RuntimeAdapter`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:runtime`, `priority:medium`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Apply manifests via `client-go`, watch pod readiness, and surface rollout status in AutoDeploy.
  ## Acceptance Criteria
  - [ ] Zero dependency/overhead when K8s adapter is not configured.
  ```
- **Paired PR:** Branch `feat/k8s-runtime-adapter` | Title `feat(runtime): implement optional Kubernetes RuntimeAdapter` | `Closes #<issue>`

### 27. Add Kubernetes Adapter `kind` / `k3s` CI Tests
- **Issue Title:** `test(runtime): test Kubernetes RuntimeAdapter against kind/k3s in CI`
- **Labels:** `type:chore`, `phase:6-orchestration`, `module:runtime`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Run deploy, readiness, and rollback tests against an ephemeral `kind`/`k3s` cluster in CI.
  ## Acceptance Criteria
  - [ ] Passes reliably in GitHub Actions.
  ```
- **Paired PR:** Branch `test/k8s-adapter-e2e` | Title `test(runtime): add Kubernetes adapter E2E tests` | `Closes #<issue>`

### 28. Add CLI Workflow & Scaling Commands
- **Issue Title:** `feat(dx): add CLI workflow trigger and app scale commands`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:dx`, `priority:medium`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add `autodeploy workflows` and `autodeploy scale <app> --replicas N` commands.
  ## Acceptance Criteria
  - [ ] Supports `--json` output.
  ```
- **Paired PR:** Branch `feat/cli-workflow-scale` | Title `feat(dx): add CLI workflow and scaling commands` | `Closes #<issue>`

### 29. Add CLI Rollout Strategy & Canary Promotion Commands
- **Issue Title:** `feat(dx): add CLI canary promote and abort commands`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:dx`, `priority:low`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow promoting or aborting active canary/blue-green rollouts from the terminal.
  ## Acceptance Criteria
  - [ ] Returns clear status and exit codes.
  ```
- **Paired PR:** Branch `feat/cli-canary-commands` | Title `feat(dx): add CLI canary promote and abort commands` | `Closes #<issue>`

### 30. Implement Scheduled Auto-Scaling Policy Foundations
- **Issue Title:** `feat(core): add schedule-based and metric-threshold scaling rules`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:core`, `priority:low`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow min/max replica bounds with cooldown windows triggered by schedule or CPU/RAM thresholds.
  ## Acceptance Criteria
  - [ ] Cooldown prevents scaling oscillation.
  ```
- **Paired PR:** Branch `feat/auto-scaling-rules` | Title `feat(core): add bounded auto-scaling policies` | `Closes #<issue>`

### 31. Add Cross-Server Workflow Actions
- **Issue Title:** `feat(core): support cross-server orchestration actions in workflow engine`
- **Labels:** `type:feature`, `phase:6-orchestration`, `module:core`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow workflows to coordinate actions across multiple servers (e.g., snapshot DB on server A, deploy preview on server B).
  ## Acceptance Criteria
  - [ ] Partial failures handled per workflow retry policy.
  ```
- **Paired PR:** Branch `feat/cross-server-workflows` | Title `feat(core): add cross-server workflow actions` | `Closes #<issue>`

### 32. Add Blue-Green & Canary E2E Tests
- **Issue Title:** `test(deployer): add E2E tests for blue-green switch and canary auto-abort`
- **Labels:** `type:chore`, `phase:6-orchestration`, `module:deployer`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Verify zero dropped requests during blue-green switch and automatic canary rollback on error spike.
  ## Acceptance Criteria
  - [ ] Runs reliably in CI.
  ```
- **Paired PR:** Branch `test/blue-green-canary-e2e` | Title `test(deployer): add blue-green and canary E2E tests` | `Closes #<issue>`

### 33. Add Workflow & Recovery Policy E2E Tests
- **Issue Title:** `test(core): add E2E tests for event workflows and crash-loop recovery`
- **Labels:** `type:chore`, `phase:6-orchestration`, `module:core`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Test event-triggered workflow chains and bounded crash-loop backoff recovery.
  ## Acceptance Criteria
  - [ ] Passes in CI.
  ```
- **Paired PR:** Branch `test/workflows-recovery-e2e` | Title `test(core): add workflow and crash-loop recovery E2E tests` | `Closes #<issue>`

### 34. Document Blue-Green, Canary & Scaling Strategies
- **Issue Title:** `docs(ops): document blue-green, canary, and multi-replica guides`
- **Labels:** `type:docs`, `phase:6-orchestration`, `priority:medium`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Write operator guides explaining rollout strategy selection and stateful app caveats.
  ## Acceptance Criteria
  - [ ] Includes Mermaid diagrams for each strategy.
  ```
- **Paired PR:** Branch `docs/rollout-strategies-guide` | Title `docs(ops): document blue-green, canary, and scaling guides` | `Closes #<issue>`

### 35. Document Workflow Automation & Recovery Policies
- **Issue Title:** `docs(ops): document workflow triggers, retries, and crash-loop recovery`
- **Labels:** `type:docs`, `phase:6-orchestration`, `priority:medium`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Document supported workflow events, cron syntax, and recovery policy tuning.
  ## Acceptance Criteria
  - [ ] Includes copy-ready workflow YAML examples.
  ```
- **Paired PR:** Branch `docs/workflows-recovery-guide` | Title `docs(ops): document workflow automation and recovery` | `Closes #<issue>`

### 36. Publish Phase 6 (`v0.7.0-rc2`) Release Notes
- **Issue Title:** `chore(release): prepare v0.7.0-rc2 changelog and milestone verification`
- **Labels:** `type:chore`, `phase:6-orchestration`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Update `CHANGELOG.md` and verify all Phase 6 orchestration exit criteria.
  ## Acceptance Criteria
  - [ ] All Phase 6 E2E tests pass.
  ```
- **Paired PR:** Branch `chore/release-v0-7-0-rc2` | Title `chore(release): prepare v0.7.0-rc2 changelog` | `Closes #<issue>`
