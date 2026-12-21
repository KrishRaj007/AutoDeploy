# Phase 4: Multi-Server & Infrastructure Management (16 Issue + PR Pairs)

**Milestone:** `Phase 4: Multi-Server Infrastructure`  
**Target Window:** Jan 2028 - Apr 2028  
**Goal:** Scale from single-server SSH management to centralized multi-server operations with an optional lightweight Go agent, live log streaming, NAT traversal, and Infrastructure Provider SDK.

```mermaid
flowchart TB
    CP["AutoDeploy Control Plane"] --> SSH["SSH Connector (Default)"]
    CP <--> Agent["Optional Go Agent (mTLS / Outbound)"]
    Agent --> NAT["Homelab / Private NAT Node"]
    CP --> VPS["Cloud / VPS Nodes"]
    CP --> SDK["Infrastructure Provider SDK"]
```

---

### 1. Implement Multi-Server Registration, Tags & Grouping
- **Issue Title:** `Support multi-server grouping, environment tags, and inventory filtering`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Extend server inventory to support server groups, region/environment tags (`homelab`, `prod-eu`), and filtering.

  ## Acceptance Criteria
  - [ ] API and DB migrations support server tags and group assignments.
  ```
- **Paired PR:** Branch `feat/multi-server-grouping` | Title `feat(infra): add multi-server grouping and tag inventory` | `Closes #<issue>`

### 2. Implement Application-to-Server Placement Mapping
- **Issue Title:** `Implement explicit application-to-server placement and target selection`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:deployer`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow binding application environments to specific target servers and routing builds/deployments accordingly.

  ## Acceptance Criteria
  - [ ] Deployment engine dispatches jobs to the mapped target server cleanly.
  ```
- **Paired PR:** Branch `feat/app-server-placement` | Title `feat(deployer): implement application-to-server placement` | `Closes #<issue>`

### 3. Implement Server Maintenance Mode & Drain Controls
- **Issue Title:** `Add server maintenance mode to pause new deployments safely`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:medium`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow operators to mark a server as `maintenance` so new deployments are blocked/queued while existing workloads stay visible.

  ## Acceptance Criteria
  - [ ] Maintenance state changes recorded in `audit_events`.
  ```
- **Paired PR:** Branch `feat/server-maintenance-mode` | Title `feat(infra): add server maintenance mode` | `Closes #<issue>`

### 4. Implement Server Resource Metrics Collector (CPU, RAM, Disk, Net)
- **Issue Title:** `Collect and persist server CPU, memory, disk, and network metrics`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:high`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Gather periodic host metrics over SSH/agent with configurable polling intervals and bounded retention.

  ## Acceptance Criteria
  - [ ] Low overhead on constrained homelab devices; polling frequency configurable.
  ```
- **Paired PR:** Branch `feat/server-metrics-collector` | Title `feat(infra): implement server CPU, RAM, disk, and network metrics` | `Closes #<issue>`

### 5. Build Multi-Server Inventory & Metrics Dashboard UI
- **Issue Title:** `Build multi-server inventory, health, and resource charts UI`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:dx`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add server detail pages showing live connectivity status, mapped apps, and CPU/RAM/disk usage graphs.

  ## Acceptance Criteria
  - [ ] Highlights offline or degraded servers clearly.
  ```
- **Paired PR:** Branch `feat/multi-server-ui` | Title `feat(dx): build multi-server inventory and resource charts UI` | `Closes #<issue>`

### 6. Author Lightweight Go Agent Protocol & Security ADR
- **Issue Title:** `Specify optional Go agent mTLS protocol and enrollment flow (ADR)`
- **Labels:** `type:adr`, `phase:4-multiserver`, `module:infra`, `module:security`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Document the outbound-first, mTLS-authenticated Go agent communication protocol and short-lived enrollment token flow.

  ## Acceptance Criteria
  - [ ] Agent remains strictly optional; SSH-only nodes remain first-class.
  ```
- **Paired PR:** Branch `docs/adr-go-agent-protocol` | Title `docs(adr): specify lightweight Go agent mTLS protocol` | `Closes #<issue>`

### 7. Implement Control-Plane Agent Enrollment & Heartbeat Hub
- **Issue Title:** `Implement agent enrollment tokens, mTLS verification, and heartbeat hub`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add control-plane endpoints for agent registration, certificate issuance/rotation, and persistent connection tracking.

  ## Acceptance Criteria
  - [ ] Revoked or expired agent certs are rejected immediately.
  ```
- **Paired PR:** Branch `feat/agent-enrollment-hub` | Title `feat(infra): add agent enrollment and heartbeat hub` | `Closes #<issue>`

### 8. Implement Lightweight `autodeploy-agent` Binary
- **Issue Title:** `Build lightweight autodeploy-agent binary for Linux (amd64/arm64)`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:critical`, `gsoc-candidate`, `homelab`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Create `cmd/autodeploy-agent` implementing outbound control-plane connection, command execution, and local metrics reporting.

  ## Acceptance Criteria
  - [ ] Minimal memory footprint benchmarked on ARM64 / Raspberry Pi / mini PC hardware.
  ```
- **Paired PR:** Branch `feat/lightweight-go-agent` | Title `feat(infra): build lightweight autodeploy-agent binary` | `Closes #<issue>`

### 9. Implement Agent-Backed Remote Deployment Execution
- **Issue Title:** `Implement AgentConnector implementing ServerConnector interface`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:deployer`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Implement `ServerConnector` over the persistent agent channel so deployments execute seamlessly without inbound SSH.

  ## Acceptance Criteria
  - [ ] Passes the same deployment integration test suite as `SSHConnector`.
  ```
- **Paired PR:** Branch `feat/agent-server-connector` | Title `feat(deployer): implement AgentConnector for remote deploys` | `Closes #<issue>`

### 10. Implement Live Log & Build Output Streaming
- **Issue Title:** `Implement real-time build and container log streaming over WebSocket/SSE`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:core`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Stream live build and container logs from the agent/SSH runner through the control plane to the dashboard and CLI.

  ## Acceptance Criteria
  - [ ] Applies secret redaction in-flight before streaming to clients.
  ```
- **Paired PR:** Branch `feat/live-log-streaming` | Title `feat(core): add live build and container log streaming` | `Closes #<issue>`

### 11. Implement Outbound NAT Traversal & Homelab Discovery
- **Issue Title:** `Implement outbound NAT traversal and homelab node auto-reconnect`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:high`, `homelab`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Enable nodes behind home-network NAT or CGNAT (with no public IP) to maintain persistent outbound connectivity with exponential backoff.

  ## Acceptance Criteria
  - [ ] Tested behind simulated NAT with zero inbound ports opened on the node.
  ```
- **Paired PR:** Branch `feat/nat-traversal-reconnect` | Title `feat(infra): add outbound NAT traversal and auto-reconnect` | `Closes #<issue>`

### 12. Implement Server-Level Resource Quotas & Placement Checks
- **Issue Title:** `Add server CPU/RAM allocation tracking and pre-deploy capacity checks`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:deployer`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Track reserved CPU/RAM per app on each server and warn or block deployments when capacity limits are exceeded.

  ## Acceptance Criteria
  - [ ] Unit tests cover capacity calculation and override flags.
  ```
- **Paired PR:** Branch `feat/server-capacity-checks` | Title `feat(deployer): add server resource allocation and capacity checks` | `Closes #<issue>`

### 13. Implement Multi-Server Coordinated Deployment
- **Issue Title:** `Support deploying an application across multiple target servers`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:deployer`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow a single application environment to target multiple servers with rolling/sequential readiness verification.

  ## Acceptance Criteria
  - [ ] Failure on node N halts rollout and preserves healthy releases on remaining nodes.
  ```
- **Paired PR:** Branch `feat/multi-server-deploy` | Title `feat(deployer): support multi-server rolling deployments` | `Closes #<issue>`

### 14. Define Infrastructure Provider SDK Contracts
- **Issue Title:** `Implement Infrastructure Provider SDK interfaces and test harness`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:high`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Implement standardized Go interfaces (`CloudProvider`: provision, list, status, destroy) and a conformance test suite for adapters.

  ## Acceptance Criteria
  - [ ] Decouples core from any specific cloud vendor.
  ```
- **Paired PR:** Branch `feat/infra-provider-sdk` | Title `feat(infra): implement Infrastructure Provider SDK` | `Closes #<issue>`

### 15. Implement First Reference VPS Provider Adapter
- **Issue Title:** `Add first reference VPS provider adapter using Provider SDK`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:medium`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Build a reference VPS provider adapter (e.g., Hetzner/DigitalOcean-compatible API) passing the SDK conformance suite.

  ## Acceptance Criteria
  - [ ] API credentials stored in encrypted secret vault; mocked integration tests pass in CI.
  ```
- **Paired PR:** Branch `feat/reference-vps-provider` | Title `feat(infra): add reference VPS provider adapter` | `Closes #<issue>`

### 16. Update Multi-Server & Homelab Agent Documentation
- **Issue Title:** `Document multi-server onboarding, Go agent, and NAT setups`
- **Labels:** `type:docs`, `phase:4-multiserver`, `homelab`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Update `SERVER_SETUP.md` and `HOMELAB.md` with step-by-step multi-server and agent behind-NAT guides.

  ## Acceptance Criteria
  - [ ] Covers both SSH-only and agent-enabled topologies.
  ```
- **Paired PR:** Branch `docs/multi-server-homelab` | Title `docs(ops): document multi-server and agent behind-NAT setups` | `Closes #<issue>`
