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
- **Issue Title:** `feat(db): add server_groups and server_tags migrations`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:db`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add SQLite/PostgreSQL migrations for grouping servers and attaching environment/region tags (`homelab`, `prod-eu`).
  ## Acceptance Criteria
  - [ ] Dual-DB migration tests pass.
  ```
- **Paired PR:** Branch `feat/server-groups-schema` | Title `feat(db): add server groups and tags migrations` | `Closes #<issue>`

### 2. Implement Server Grouping & Filtering API
- **Issue Title:** `feat(infra): implement server grouping and tag filtering endpoints`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add `/api/v1/servers` filter by group/tag/status and group assignment endpoints.
  ## Acceptance Criteria
  - [ ] OpenAPI spec and unit tests updated.
  ```
- **Paired PR:** Branch `feat/server-grouping-api` | Title `feat(infra): implement server grouping and tag filtering` | `Closes #<issue>`

### 3. Implement Application-to-Server Placement Mapping
- **Issue Title:** `feat(deployer): implement app-to-server placement and routing`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:deployer`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Bind application environments to specific target servers and dispatch builds/deploys accordingly.
  ## Acceptance Criteria
  - [ ] Rejects deploying to offline or unverified servers.
  ```
- **Paired PR:** Branch `feat/app-server-placement` | Title `feat(deployer): implement app-to-server placement` | `Closes #<issue>`

### 4. Implement Server Maintenance Mode & Drain Flag
- **Issue Title:** `feat(infra): add server maintenance mode to pause new deploys`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:medium`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow marking servers as `maintenance` to block new deployments while keeping existing apps visible.
  ## Acceptance Criteria
  - [ ] State changes recorded in `audit_events`.
  ```
- **Paired PR:** Branch `feat/server-maintenance-mode` | Title `feat(infra): add server maintenance mode` | `Closes #<issue>`

### 5. Implement Server Metrics Schema & Retention
- **Issue Title:** `feat(db): add server_metrics time-series table and pruning`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:db`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Store periodic server metrics with configurable retention pruning so DB size stays bounded.
  ## Acceptance Criteria
  - [ ] Pruning job tested on both SQLite and PostgreSQL.
  ```
- **Paired PR:** Branch `feat/server-metrics-schema` | Title `feat(db): add server metrics table and retention pruning` | `Closes #<issue>`

### 6. Implement CPU & RAM Metrics Collector
- **Issue Title:** `feat(infra): collect host CPU and memory metrics over SSH/agent`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:high`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Collect CPU load, total/used RAM, and swap usage with configurable polling frequency.
  ## Acceptance Criteria
  - [ ] Low overhead verified on constrained homelab nodes.
  ```
- **Paired PR:** Branch `feat/metrics-cpu-ram` | Title `feat(infra): collect host CPU and memory metrics` | `Closes #<issue>`

### 7. Implement Disk & Network Metrics Collector
- **Issue Title:** `feat(infra): collect host disk usage and network I/O metrics`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:high`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Collect filesystem usage/inodes and network RX/TX rates per server.
  ## Acceptance Criteria
  - [ ] Surfaces low-disk warnings before BuildKit runs out of space.
  ```
- **Paired PR:** Branch `feat/metrics-disk-net` | Title `feat(infra): collect host disk and network metrics` | `Closes #<issue>`

### 8. Expose Server Metrics Query API
- **Issue Title:** `feat(infra): add /api/v1/servers/{id}/metrics time-range endpoint`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:medium`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Expose time-windowed server metrics (`1h`, `24h`, `7d`) with downsampling for dashboard charts.
  ## Acceptance Criteria
  - [ ] Respects RBAC permissions.
  ```
- **Paired PR:** Branch `feat/server-metrics-api` | Title `feat(infra): add server metrics query API` | `Closes #<issue>`

### 9. Build Multi-Server Inventory & Tag Filter UI
- **Issue Title:** `feat(dx): build multi-server inventory and group/tag filter UI`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:dx`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Show all registered servers, group/tag filters, connectivity badges, and mapped app counts.
  ## Acceptance Criteria
  - [ ] Highlights offline or maintenance-mode servers clearly.
  ```
- **Paired PR:** Branch `feat/multi-server-inventory-ui` | Title `feat(dx): build multi-server inventory UI` | `Closes #<issue>`

### 10. Build Server Detail & Resource Charts UI
- **Issue Title:** `feat(dx): build server detail page with CPU, RAM, disk, and net charts`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:dx`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Render lightweight SVG/canvas resource charts and hosted apps list on the server detail page.
  ## Acceptance Criteria
  - [ ] Accessible and responsive on mobile viewports.
  ```
- **Paired PR:** Branch `feat/server-metrics-charts-ui` | Title `feat(dx): build server resource charts UI` | `Closes #<issue>`

### 11. Build Server Onboarding Wizard UI
- **Issue Title:** `feat(dx): build SSH and agent server onboarding wizard UI`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:dx`, `priority:medium`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Guide users through SSH key setup, host-key verification, capability probe results, or agent enrollment.
  ## Acceptance Criteria
  - [ ] Displays clear diagnostics if Docker/BuildKit is missing.
  ```
- **Paired PR:** Branch `feat/server-onboarding-ui` | Title `feat(dx): build server onboarding wizard UI` | `Closes #<issue>`

### 12. Author Lightweight Go Agent Protocol ADR
- **Issue Title:** `docs(adr): specify optional Go agent mTLS and RPC protocol`
- **Labels:** `type:adr`, `phase:4-multiserver`, `module:infra`, `module:security`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Record the outbound-first mTLS protocol, enrollment tokens, and framing for the optional `autodeploy-agent`.
  ## Acceptance Criteria
  - [ ] SSH-only mode remains fully supported without the agent.
  ```
- **Paired PR:** Branch `docs/adr-go-agent-protocol` | Title `docs(adr): specify Go agent mTLS protocol` | `Closes #<issue>`

### 13. Implement Agent Enrollment Token & CA Issuing
- **Issue Title:** `feat(security): implement short-lived agent enrollment tokens and mTLS CA`
- **Labels:** `type:security`, `phase:4-multiserver`, `module:security`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Generate single-use enrollment tokens and sign short-lived client certs for verified nodes.
  ## Acceptance Criteria
  - [ ] Supports cert revocation and rotation.
  ```
- **Paired PR:** Branch `security/agent-mtls-ca` | Title `feat(security): add agent enrollment tokens and mTLS CA` | `Closes #<issue>`

### 14. Implement Control-Plane Agent Heartbeat Hub
- **Issue Title:** `feat(infra): implement persistent agent connection and heartbeat hub`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Accept outbound mTLS connections from agents, track live heartbeats, and mark stale agents offline.
  ## Acceptance Criteria
  - [ ] Handles reconnect storms cleanly with bounded goroutines.
  ```
- **Paired PR:** Branch `feat/agent-heartbeat-hub` | Title `feat(infra): implement agent connection and heartbeat hub` | `Closes #<issue>`

### 15. Bootstrap `autodeploy-agent` Binary
- **Issue Title:** `feat(infra): initialize cmd/autodeploy-agent binary for Linux`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:critical`, `gsoc-candidate`, `homelab`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Create `cmd/autodeploy-agent` with enrollment command, mTLS dialer, and systemd unit.
  ## Acceptance Criteria
  - [ ] Cross-compiles for `linux/amd64` and `linux/arm64`.
  ```
- **Paired PR:** Branch `feat/autodeploy-agent-init` | Title `feat(infra): initialize autodeploy-agent binary` | `Closes #<issue>`

### 16. Implement Agent Command & File RPCs
- **Issue Title:** `feat(infra): implement bounded command execution and file transfer in agent`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Execute allowlisted deployment/Docker operations and stream output back over the mTLS channel.
  ## Acceptance Criteria
  - [ ] Enforces command timeouts and cancellation.
  ```
- **Paired PR:** Branch `feat/agent-command-rpc` | Title `feat(infra): add command execution RPCs to agent` | `Closes #<issue>`

### 17. Implement Agent Local Metrics Reporter
- **Issue Title:** `feat(infra): push host CPU/RAM/disk/net metrics from agent to hub`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:medium`, `homelab`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Sample host metrics locally on the agent and push batched updates to the control plane.
  ## Acceptance Criteria
  - [ ] Zero polling overhead when idle.
  ```
- **Paired PR:** Branch `feat/agent-metrics-reporter` | Title `feat(infra): push host metrics from agent` | `Closes #<issue>`

### 18. Implement `AgentConnector` (`ServerConnector`)
- **Issue Title:** `feat(deployer): implement AgentConnector matching ServerConnector contract`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:deployer`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Implement `ServerConnector` over the persistent agent channel so deploys work identically to SSH.
  ## Acceptance Criteria
  - [ ] Passes the shared `ServerConnector` conformance test suite.
  ```
- **Paired PR:** Branch `feat/agent-server-connector` | Title `feat(deployer): implement AgentConnector` | `Closes #<issue>`

### 19. Implement Live Build & Container Log Streaming Backend
- **Issue Title:** `feat(core): stream live build and container logs over WebSocket/SSE`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:core`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Multiplex live log chunks from agent/SSH to authorized WebSocket/SSE subscribers with in-flight secret redaction.
  ## Acceptance Criteria
  - [ ] Cleans up slow/disconnected subscribers without leaking goroutines.
  ```
- **Paired PR:** Branch `feat/live-log-streaming-api` | Title `feat(core): implement WebSocket/SSE live log streaming` | `Closes #<issue>`

### 20. Connect Live Log Streaming to Dashboard & CLI
- **Issue Title:** `feat(dx): add live log tailing in dashboard viewer and CLI logs -f`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:dx`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Subscribe to live log streams in the React log viewer and `autodeploy logs -f`.
  ## Acceptance Criteria
  - [ ] Handles reconnect and backpressure cleanly.
  ```
- **Paired PR:** Branch `feat/live-log-ui-cli` | Title `feat(dx): add live log streaming to UI and CLI` | `Closes #<issue>`

### 21. Implement Outbound NAT Traversal & Auto-Reconnect
- **Issue Title:** `feat(infra): support NAT/CGNAT nodes via outbound agent reconnect backoff`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:high`, `homelab`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Ensure homelab nodes behind CGNAT/firewalls (zero open inbound ports) stay reachable via outbound mTLS with jittered backoff.
  ## Acceptance Criteria
  - [ ] Tested behind simulated NAT with inbound traffic blocked.
  ```
- **Paired PR:** Branch `feat/agent-nat-traversal` | Title `feat(infra): add outbound NAT traversal and reconnect backoff` | `Closes #<issue>`

### 22. Implement Homelab Node Discovery Helper
- **Issue Title:** `feat(infra): add optional LAN mDNS discovery helper for local homelab nodes`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:low`, `homelab`, `good first issue`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Optionally discover local Linux/AutoDeploy nodes on the same LAN during homelab onboarding.
  ## Acceptance Criteria
  - [ ] Strictly opt-in; zero broadcast traffic when disabled.
  ```
- **Paired PR:** Branch `feat/homelab-mdns-discovery` | Title `feat(infra): add optional LAN discovery helper` | `Closes #<issue>`

### 23. Implement Server Resource Allocation & Capacity Checks
- **Issue Title:** `feat(deployer): track reserved CPU/RAM per server and check pre-deploy capacity`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:deployer`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Track allocated CPU/RAM across apps on each node and warn/block when overcommitted.
  ## Acceptance Criteria
  - [ ] Unit tests cover overcommit warnings and explicit overrides.
  ```
- **Paired PR:** Branch `feat/server-capacity-checks` | Title `feat(deployer): add server capacity allocation checks` | `Closes #<issue>`

### 24. Implement Multi-Server Coordinated Rolling Deployment
- **Issue Title:** `feat(deployer): support rolling deployment across multiple target servers`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:deployer`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Deploy an environment mapped to multiple servers sequentially with per-node readiness verification.
  ## Acceptance Criteria
  - [ ] Failure on node N halts rollout and preserves healthy releases on remaining nodes.
  ```
- **Paired PR:** Branch `feat/multi-server-rolling-deploy` | Title `feat(deployer): support multi-server rolling deployments` | `Closes #<issue>`

### 25. Implement Multi-Server Rollback Coordination
- **Issue Title:** `feat(deployer): coordinate rollback across all servers in a multi-node deploy`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:deployer`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Roll back already-updated nodes if a later node fails readiness during a multi-server rollout.
  ## Acceptance Criteria
  - [ ] Leaves cluster in a consistent release version.
  ```
- **Paired PR:** Branch `feat/multi-server-rollback` | Title `feat(deployer): add multi-server coordinated rollback` | `Closes #<issue>`

### 26. Implement CLI Server Management Commands
- **Issue Title:** `feat(dx): add CLI servers list, probe, and maintenance commands`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:dx`, `priority:medium`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Manage servers, inspect capability probes, and toggle maintenance mode from `autodeploy servers`.
  ## Acceptance Criteria
  - [ ] Supports `--json` output.
  ```
- **Paired PR:** Branch `feat/cli-servers-cmds` | Title `feat(dx): add CLI server management commands` | `Closes #<issue>`

### 27. Define Infrastructure Provider SDK Interfaces
- **Issue Title:** `feat(infra): implement CloudProvider SDK interfaces and conformance suite`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:high`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Define standardized Go interfaces (`ProvisionServer`, `DestroyServer`, `ListRegions`, `GetStatus`) and conformance tests.
  ## Acceptance Criteria
  - [ ] Decouples AutoDeploy core from any cloud vendor.
  ```
- **Paired PR:** Branch `feat/infra-provider-sdk` | Title `feat(infra): implement Infrastructure Provider SDK` | `Closes #<issue>`

### 28. Implement Provider Credential Management API & UI
- **Issue Title:** `feat(infra): add encrypted cloud provider credential store and UI`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:security`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Store cloud provider API keys in the encrypted secret vault and allow managing them in Settings.
  ## Acceptance Criteria
  - [ ] Keys masked after save; audit-logged on create/delete.
  ```
- **Paired PR:** Branch `feat/provider-credentials-ui` | Title `feat(infra): add encrypted provider credentials store` | `Closes #<issue>`

### 29. Implement Reference VPS Provider Adapter (Hetzner / DigitalOcean)
- **Issue Title:** `feat(infra): add first reference VPS provider adapter using Provider SDK`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:medium`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Implement a reference VPS provider adapter passing the Provider SDK conformance suite.
  ## Acceptance Criteria
  - [ ] Mocked HTTP integration tests pass in CI.
  ```
- **Paired PR:** Branch `feat/reference-vps-provider` | Title `feat(infra): add reference VPS provider adapter` | `Closes #<issue>`

### 30. Implement Automated Server Provisioning & SSH Bootstrap
- **Issue Title:** `feat(infra): auto-onboard newly provisioned VPS nodes via cloud-init`
- **Labels:** `type:feature`, `phase:4-multiserver`, `module:infra`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Provision a VPS via Provider SDK with cloud-init installing Docker/BuildKit and registering SSH/agent access.
  ## Acceptance Criteria
  - [ ] Tested with mocked provider and local VM/container.
  ```
- **Paired PR:** Branch `feat/cloud-init-auto-onboard` | Title `feat(infra): auto-onboard provisioned VPS via cloud-init` | `Closes #<issue>`

### 31. Benchmark `autodeploy-agent` Memory & CPU on ARM64
- **Issue Title:** `perf(infra): benchmark autodeploy-agent footprint on ARM64 and mini PC`
- **Labels:** `type:chore`, `phase:4-multiserver`, `module:infra`, `priority:medium`, `homelab`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Measure idle and streaming RAM/CPU of `autodeploy-agent` on constrained ARM64/x86 hardware.
  ## Acceptance Criteria
  - [ ] Results documented in `HOMELAB.md`.
  ```
- **Paired PR:** Branch `perf/agent-arm64-benchmark` | Title `perf(infra): benchmark autodeploy-agent footprint` | `Closes #<issue>`

### 32. Add Agent Security & Revocation Tests
- **Issue Title:** `test(security): verify mTLS cert revocation and unauthorized agent rejection`
- **Labels:** `type:security`, `phase:4-multiserver`, `module:security`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Test expired enrollment tokens, revoked client certs, and mismatched host identities.
  ## Acceptance Criteria
  - [ ] All negative security tests pass in CI.
  ```
- **Paired PR:** Branch `test/agent-mtls-security` | Title `test(security): add agent mTLS revocation tests` | `Closes #<issue>`

### 33. Add Multi-Server & NAT Simulation E2E Tests
- **Issue Title:** `test(deployer): add multi-server rolling deploy and agent reconnect E2E tests`
- **Labels:** `type:chore`, `phase:4-multiserver`, `module:deployer`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Simulate a 2-node deployment with node 2 readiness failure and agent network drop/reconnect.
  ## Acceptance Criteria
  - [ ] Runs reliably in CI.
  ```
- **Paired PR:** Branch `test/multi-server-e2e` | Title `test(deployer): add multi-server and agent reconnect E2E tests` | `Closes #<issue>`

### 34. Document Multi-Server & Agent Setup
- **Issue Title:** `docs(ops): update SERVER_SETUP.md for multi-server and Go agent`
- **Labels:** `type:docs`, `phase:4-multiserver`, `homelab`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Document SSH vs agent trade-offs, enrollment steps, and firewall/NAT tips.
  ## Acceptance Criteria
  - [ ] Clear diagrams for outbound-only homelab nodes.
  ```
- **Paired PR:** Branch `docs/multi-server-agent-guide` | Title `docs(ops): document multi-server and Go agent setup` | `Closes #<issue>`

### 35. Document Provider SDK for Contributors
- **Issue Title:** `docs(integrations): add CloudProvider SDK implementation guide`
- **Labels:** `type:docs`, `phase:4-multiserver`, `module:infra`, `good first issue`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Publish a contributor guide for writing new cloud/VPS provider adapters.
  ## Acceptance Criteria
  - [ ] Includes conformance test checklist.
  ```
- **Paired PR:** Branch `docs/provider-sdk-guide` | Title `docs(integrations): add CloudProvider SDK guide` | `Closes #<issue>`

### 36. Publish Phase 4 (`v0.5.0-beta`) Release Notes
- **Issue Title:** `chore(release): prepare v0.5.0-beta changelog and milestone sign-off`
- **Labels:** `type:chore`, `phase:4-multiserver`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Update `CHANGELOG.md` and verify all Phase 4 multi-server exit criteria.
  ## Acceptance Criteria
  - [ ] All Phase 4 E2E and security tests pass.
  ```
- **Paired PR:** Branch `chore/release-v0-5-0-beta` | Title `chore(release): prepare v0.5.0-beta changelog` | `Closes #<issue>`
