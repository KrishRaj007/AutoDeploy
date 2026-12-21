# Phase 7: Observability, Ecosystem & Maturity (50 Atomic Issue + PR Pairs)

**Milestone:** `Phase 7: Observability, Ecosystem & Maturity`  
**Target Window:** Jan 2029 - Mar 2029  
**Goal:** Production-grade observability, security maturity, Plugin SDK, performance optimization, and full organizational readiness for GSoC 2029 and `v1.0.0`.

```mermaid
flowchart LR
    Obs["1-13: Errors, Request Inspection, OTel & Alerts"] --> Sec["14-24: SSO, Vuln Scanning, Audit & Backup Verify"]
    Sec --> Perf["25-29: Upgrades & Resource Optimization"]
    Perf --> SDK["30-37: Plugin SDK, Sandbox & UI"]
    SDK --> GSoC["38-50: Onboarding, GSoC 2029 & v1.0.0 Release"]
```

---

### 1. Implement Error Event Schema & Ingestion API
- **Issue Title:** `feat(core): add error_events schema and exception ingestion endpoint`
- **Labels:** `type:feature`, `phase:7-ecosystem`, `module:core`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Store application exception events correlated with `app_id`, `env_id`, and `deployment_id`.
  ## Acceptance Criteria
  - [ ] Dual-DB migrations and retention bounds enforced.
  ```
- **Paired PR:** Branch `feat/error-event-ingestion` | Title `feat(core): add error event schema and ingestion API` | `Closes #<issue>`

### 2. Implement Error Fingerprinting & Deduplication
- **Issue Title:** `feat(core): group and deduplicate repeated errors by stack fingerprint`
- **Labels:** `type:feature`, `phase:7-ecosystem`, `module:core`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Normalize stack frames to group duplicate exceptions, tracking occurrence counts and first/last seen.
  ## Acceptance Criteria
  - [ ] Unit tests cover grouping accuracy across line shifts.
  ```
- **Paired PR:** Branch `feat/error-grouping-dedup` | Title `feat(core): implement error fingerprinting and deduplication` | `Closes #<issue>`

### 3. Implement HTTP Request & Latency Telemetry Collector
- **Issue Title:** `feat(core): capture HTTP status codes and latency percentiles at proxy`
- **Labels:** `type:feature`, `phase:7-ecosystem`, `module:core`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Record HTTP 2xx/4xx/5xx counts and p50/p95/p99 latency per app and deployment.
  ## Acceptance Criteria
  - [ ] Low-overhead ring buffer / batched flush.
  ```
- **Paired PR:** Branch `feat/http-latency-telemetry` | Title `feat(core): capture HTTP status and latency telemetry` | `Closes #<issue>`

### 4. Implement PII & Secret Redaction for Request Inspection
- **Issue Title:** `feat(security): enforce strict PII/header redaction in request inspection`
- **Labels:** `type:security`, `phase:7-ecosystem`, `module:security`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Strip `Authorization`, `Cookie`, tokens, passwords, and configurable body keys before persisting inspected requests.
  ## Acceptance Criteria
  - [ ] Regression tests verify zero credential/PII storage.
  ```
- **Paired PR:** Branch `security/request-pii-redaction` | Title `feat(security): enforce PII redaction in request inspection` | `Closes #<issue>`

### 5. Implement OpenTelemetry Span Instrumentation
- **Issue Title:** `feat(core): instrument deploy engine, API, and agent with OTel spans`
- **Labels:** `type:feature`, `phase:7-ecosystem`, `module:core`, `priority:medium`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add OpenTelemetry trace context propagation across HTTP API, deployment jobs, and agent RPCs.
  ## Acceptance Criteria
  - [ ] Zero allocation overhead when tracing is disabled.
  ```
- **Paired PR:** Branch `feat/otel-span-instrumentation` | Title `feat(core): instrument core workflows with OTel spans` | `Closes #<issue>`

### 6. Implement OTLP Trace Exporter
- **Issue Title:** `feat(core): add configurable OTLP gRPC/HTTP trace exporter`
- **Labels:** `type:feature`, `phase:7-ecosystem`, `module:core`, `priority:medium`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Export traces to external OTLP collectors (Jaeger, Tempo, Grafana) with configurable sampling.
  ## Acceptance Criteria
  - [ ] Tested against local OTel collector in CI.
  ```
- **Paired PR:** Branch `feat/otel-otlp-exporter` | Title `feat(core): add configurable OTLP trace exporter` | `Closes #<issue>`

### 7. Implement Alert Rules Engine & Incident State
- **Issue Title:** `feat(core): implement alert rules, cooldowns, and incident tracking`
- **Labels:** `type:feature`, `phase:7-ecosystem`, `module:core`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Evaluate threshold/event alert rules (downtime, failed deploy, disk/RAM, backup fail) and open/resolve incidents.
  ## Acceptance Criteria
  - [ ] Cooldowns prevent alert storms.
  ```
- **Paired PR:** Branch `feat/alert-rules-incidents` | Title `feat(core): implement alert rules and incident tracking` | `Closes #<issue>`

### 8. Add Notification Adapter: Generic Signed Webhook
- **Issue Title:** `feat(core): add signed outgoing webhook notification adapter`
- **Labels:** `type:feature`, `phase:7-ecosystem`, `module:core`, `priority:high`, `good first issue`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Send HMAC-signed JSON alert/deploy payloads to custom webhook endpoints with retries.
  ## Acceptance Criteria
  - [ ] Unit tests verify signature header and retry backoff.
  ```
- **Paired PR:** Branch `feat/notify-webhook` | Title `feat(core): add signed webhook notification adapter` | `Closes #<issue>`

### 9. Add Notification Adapter: Email (SMTP)
- **Issue Title:** `feat(core): add SMTP email notification adapter`
- **Labels:** `type:feature`, `phase:7-ecosystem`, `module:core`, `priority:medium`, `good first issue`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Send TLS-secured SMTP alert emails with encrypted SMTP credentials.
  ## Acceptance Criteria
  - [ ] Tested against MailHog/Mailpit in CI.
  ```
- **Paired PR:** Branch `feat/notify-smtp-email` | Title `feat(core): add SMTP email notification adapter` | `Closes #<issue>`

### 10. Add Notification Adapter: Slack
- **Issue Title:** `feat(core): add Slack notification adapter`
- **Labels:** `type:feature`, `phase:7-ecosystem`, `module:core`, `priority:medium`, `good first issue`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Send formatted deployment and incident alerts to Slack channels.
  ## Acceptance Criteria
  - [ ] Mocked HTTP tests pass.
  ```
- **Paired PR:** Branch `feat/notify-slack` | Title `feat(core): add Slack notification adapter` | `Closes #<issue>`

### 11. Add Notification Adapter: Discord
- **Issue Title:** `feat(core): add Discord webhook notification adapter`
- **Labels:** `type:feature`, `phase:7-ecosystem`, `module:core`, `priority:medium`, `good first issue`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Send formatted deployment and incident embeds to Discord webhooks.
  ## Acceptance Criteria
  - [ ] Mocked HTTP tests pass.
  ```
- **Paired PR:** Branch `feat/notify-discord` | Title `feat(core): add Discord notification adapter` | `Closes #<issue>`

### 12. Build Error Tracking & Request Latency UI
- **Issue Title:** `feat(dx): build grouped error viewer and HTTP latency charts UI`
- **Labels:** `type:feature`, `phase:7-ecosystem`, `module:dx`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Display grouped errors, stack traces, deployment correlation, and p50/p95 latency charts.
  ## Acceptance Criteria
  - [ ] Allows marking error groups resolved/ignored.
  ```
- **Paired PR:** Branch `feat/error-latency-ui` | Title `feat(dx): build error tracking and latency UI` | `Closes #<issue>`

### 13. Build Alerts & Incident Management UI
- **Issue Title:** `feat(dx): build alert rules, notification channels, and incidents UI`
- **Labels:** `type:feature`, `phase:7-ecosystem`, `module:dx`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Configure alert thresholds, test notification channels, and acknowledge/resolve incidents.
  ## Acceptance Criteria
  - [ ] Includes "Send Test Notification" button.
  ```
- **Paired PR:** Branch `feat/alerts-incidents-ui` | Title `feat(dx): build alerts and incident management UI` | `Closes #<issue>`

### 14. Implement OIDC Single Sign-On (SSO)
- **Issue Title:** `feat(security): implement OIDC SSO authentication and role mapping`
- **Labels:** `type:feature`, `phase:7-ecosystem`, `module:security`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Support OpenID Connect login (Authentik, Keycloak, Google, GitHub Enterprise) with group-to-RBAC mapping.
  ## Acceptance Criteria
  - [ ] Local break-glass admin login remains recoverable.
  ```
- **Paired PR:** Branch `feat/sso-oidc` | Title `feat(security): implement OIDC SSO authentication` | `Closes #<issue>`

### 15. Implement SAML 2.0 SSO Foundations
- **Issue Title:** `feat(security): add SAML 2.0 SSO authentication foundations`
- **Labels:** `type:feature`, `phase:7-ecosystem`, `module:security`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Support SAML 2.0 SP metadata, signed assertions, and role claim mapping.
  ## Acceptance Criteria
  - [ ] Rejects unsigned or expired SAML assertions.
  ```
- **Paired PR:** Branch `feat/sso-saml` | Title `feat(security): add SAML 2.0 SSO foundations` | `Closes #<issue>`

### 16. Build SSO Configuration UI
- **Issue Title:** `feat(dx): build OIDC/SAML SSO configuration screen in Admin UI`
- **Labels:** `type:feature`, `phase:7-ecosystem`, `module:dx`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow Admins to configure SSO providers, redirect URIs, and role mappings.
  ## Acceptance Criteria
  - [ ] Restricted to Admin role.
  ```
- **Paired PR:** Branch `feat/sso-admin-ui` | Title `feat(dx): build SSO configuration Admin UI` | `Closes #<issue>`

### 17. Implement Container Image Vulnerability Scanning
- **Issue Title:** `feat(security): integrate Trivy container image CVE scanning`
- **Labels:** `type:security`, `phase:7-ecosystem`, `module:security`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Scan built OCI images for CVEs prior to activation and store scan summaries per release.
  ## Acceptance Criteria
  - [ ] Optional policy blocks activation on critical CVEs.
  ```
- **Paired PR:** Branch `security/image-cve-scanning` | Title `feat(security): integrate container image CVE scanning` | `Closes #<issue>`

### 18. Implement Dependency & SBOM Scanning
- **Issue Title:** `feat(security): generate SBOM and scan repo dependencies during build`
- **Labels:** `type:security`, `phase:7-ecosystem`, `module:security`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Generate CycloneDX/SPDX SBOMs and flag known vulnerable dependencies in build reports.
  ## Acceptance Criteria
  - [ ] SBOM stored as build artifact.
  ```
- **Paired PR:** Branch `security/sbom-dependency-scan` | Title `feat(security): add SBOM and dependency scanning` | `Closes #<issue>`

### 19. Build Vulnerability Report & Policy Gate UI
- **Issue Title:** `feat(dx): build CVE scan summary and security policy settings UI`
- **Labels:** `type:feature`, `phase:7-ecosystem`, `module:dx`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Display severity breakdowns per release and configure warn vs block CVE policies.
  ## Acceptance Criteria
  - [ ] Links CVE IDs to advisory details.
  ```
- **Paired PR:** Branch `feat/vuln-report-ui` | Title `feat(dx): build CVE scan report and policy UI` | `Closes #<issue>`

### 20. Implement Compliance Audit Log Export
- **Issue Title:** `feat(security): add tamper-evident JSON/CSV audit log export`
- **Labels:** `type:security`, `phase:7-ecosystem`, `module:security`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Export filtered `audit_events` with SHA-256 manifest checksums for compliance reviews.
  ## Acceptance Criteria
  - [ ] Covers auth, RBAC, secrets, deploys, backups, and MCP writes.
  ```
- **Paired PR:** Branch `security/audit-log-export` | Title `feat(security): add compliance audit log export` | `Closes #<issue>`

### 21. Implement Security Policy Engine
- **Issue Title:** `feat(security): enforce configurable org-wide deployment security policies`
- **Labels:** `type:security`, `phase:7-ecosystem`, `module:security`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Enforce rules like "require readiness probes", "require prod approvals", and "block privileged containers".
  ## Acceptance Criteria
  - [ ] Violations block deployment with clear policy explanations.
  ```
- **Paired PR:** Branch `security/policy-enforcement` | Title `feat(security): add deployment security policy engine` | `Closes #<issue>`

### 22. Implement Automated Backup Restore Verification
- **Issue Title:** `feat(db): periodically verify backup archives via isolated test restore`
- **Labels:** `type:feature`, `phase:7-ecosystem`, `module:db`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Restore scheduled backups into a temporary isolated container on schedule and verify health/checksums.
  ## Acceptance Criteria
  - [ ] Alerts immediately if any backup fails verification.
  ```
- **Paired PR:** Branch `feat/backup-restore-verify` | Title `feat(db): add automated backup restore verification` | `Closes #<issue>`

### 23. Implement Pre-Upgrade Control-Plane Backup & Migration Dry-Run
- **Issue Title:** `feat(core): add pre-upgrade control-plane backup and migration check`
- **Labels:** `type:feature`, `phase:7-ecosystem`, `module:core`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Snapshot control-plane DB/config and dry-run pending migrations before applying platform upgrades.
  ## Acceptance Criteria
  - [ ] Prevents partial-upgrade corruption on SQLite and Postgres.
  ```
- **Paired PR:** Branch `feat/upgrade-precheck-backup` | Title `feat(core): add pre-upgrade backup and migration check` | `Closes #<issue>`

### 24. Implement Predictable Platform Self-Upgrade Command
- **Issue Title:** `feat(core): add autodeploy upgrade command with rollback instructions`
- **Labels:** `type:feature`, `phase:7-ecosystem`, `module:core`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Verify release checksums, run pre-upgrade backup, swap binary cleanly, and restart service.
  ## Acceptance Criteria
  - [ ] Documented in `INSTALLATION.md`.
  ```
- **Paired PR:** Branch `feat/platform-self-upgrade` | Title `feat(core): add checksum-verified platform upgrade` | `Closes #<issue>`

### 25. Profile & Optimize Control-Plane Memory Footprint
- **Issue Title:** `perf(core): run pprof heap profiling and reduce idle/peak memory`
- **Labels:** `type:chore`, `phase:7-ecosystem`, `module:core`, `priority:high`, `homelab`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Optimize hot allocations in log collectors, proxy reloads, and DB pools using `pprof`.
  ## Acceptance Criteria
  - [ ] Updated benchmarks confirm minimal footprint targets.
  ```
- **Paired PR:** Branch `perf/heap-memory-optimization` | Title `perf(core): optimize control-plane memory footprint` | `Closes #<issue>`

### 26. Profile & Optimize Agent & Dashboard Bundle Size
- **Issue Title:** `perf(dx): reduce React bundle size and autodeploy-agent CPU usage`
- **Labels:** `type:chore`, `phase:7-ecosystem`, `module:dx`, `priority:medium`, `homelab`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Code-split heavy UI views and optimize agent metric sampling allocations.
  ## Acceptance Criteria
  - [ ] Measurable reduction in embedded binary size and idle CPU.
  ```
- **Paired PR:** Branch `perf/ui-bundle-agent-cpu` | Title `perf(dx): optimize UI bundle and agent CPU usage` | `Closes #<issue>`

### 27. Implement Plugin Manifest Schema & Version Compatibility
- **Issue Title:** `feat(dx): define plugin manifest schema and semver compatibility checks`
- **Labels:** `type:feature`, `phase:7-ecosystem`, `module:dx`, `priority:critical`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Define `plugin.yaml` manifest (ID, version, API compatibility range, requested permissions).
  ## Acceptance Criteria
  - [ ] Rejects incompatible or malformed manifests cleanly.
  ```
- **Paired PR:** Branch `feat/plugin-manifest-schema` | Title `feat(dx): define plugin manifest and semver checks` | `Closes #<issue>`

### 28. Implement Plugin Permission Sandbox
- **Issue Title:** `feat(security): enforce capability-based permission sandbox for plugins`
- **Labels:** `type:security`, `phase:7-ecosystem`, `module:security`, `priority:critical`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Restrict plugins to explicitly granted capabilities; prevent unauthorized secret, DB, or RBAC bypasses.
  ## Acceptance Criteria
  - [ ] Security tests verify ungranted capability calls are denied.
  ```
- **Paired PR:** Branch `security/plugin-permission-sandbox` | Title `feat(security): enforce plugin permission sandbox` | `Closes #<issue>`

### 29. Implement Plugin Lifecycle Manager (Install, Enable, Disable, Remove)
- **Issue Title:** `feat(dx): implement plugin install, enable, disable, and uninstall lifecycle`
- **Labels:** `type:feature`, `phase:7-ecosystem`, `module:dx`, `priority:high`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Manage plugin state in DB, run startup/shutdown hooks, and isolate panics/failures.
  ## Acceptance Criteria
  - [ ] Crashing plugin does not crash the AutoDeploy control plane.
  ```
- **Paired PR:** Branch `feat/plugin-lifecycle-manager` | Title `feat(dx): implement plugin lifecycle manager` | `Closes #<issue>`

### 30. Publish Go Plugin SDK Package (`pkg/pluginsdk`)
- **Issue Title:** `feat(dx): publish stable pkg/pluginsdk interfaces and test helpers`
- **Labels:** `type:feature`, `phase:7-ecosystem`, `module:dx`, `priority:high`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Expose versioned `pkg/pluginsdk` Go package with mock harness for community plugin authors.
  ## Acceptance Criteria
  - [ ] Backward compatibility policy documented.
  ```
- **Paired PR:** Branch `feat/pkg-pluginsdk` | Title `feat(dx): publish stable pkg/pluginsdk package` | `Closes #<issue>`

### 31. Build Plugin Configuration & Permissions UI
- **Issue Title:** `feat(dx): build plugin install, permissions review, and config UI`
- **Labels:** `type:feature`, `phase:7-ecosystem`, `module:dx`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Show requested plugin permissions clearly before activation, plus per-plugin config forms.
  ## Acceptance Criteria
  - [ ] Restricted to Admin role.
  ```
- **Paired PR:** Branch `feat/plugin-management-ui` | Title `feat(dx): build plugin configuration and permissions UI` | `Closes #<issue>`

### 32. Add Reference Community Plugin Example
- **Issue Title:** `feat(dx): add working reference example plugin using pkg/pluginsdk`
- **Labels:** `type:feature`, `phase:7-ecosystem`, `module:dx`, `priority:medium`, `good first issue`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Ship a clean example plugin under `examples/plugins/` demonstrating hooks, config, and tests.
  ## Acceptance Criteria
  - [ ] Built and tested in CI.
  ```
- **Paired PR:** Branch `feat/reference-example-plugin` | Title `feat(dx): add reference example plugin` | `Closes #<issue>`

### 33. Publish Plugin SDK Developer Guide
- **Issue Title:** `docs(integrations): write step-by-step Plugin SDK developer guide`
- **Labels:** `type:docs`, `phase:7-ecosystem`, `module:dx`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Document creating, testing, sandboxing, and distributing AutoDeploy plugins.
  ## Acceptance Criteria
  - [ ] Verified against `examples/plugins/`.
  ```
- **Paired PR:** Branch `docs/plugin-sdk-guide` | Title `docs(integrations): publish Plugin SDK developer guide` | `Closes #<issue>`

### 34. Publish Provider Adapter Developer Guide
- **Issue Title:** `docs(integrations): publish unified Provider SDK developer guide`
- **Labels:** `type:docs`, `phase:7-ecosystem`, `module:infra`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Consolidate tutorials for Cloud, DNS, Tunnel, and ObjectStorage provider adapters.
  ## Acceptance Criteria
  - [ ] Includes conformance test instructions.
  ```
- **Paired PR:** Branch `docs/provider-adapter-guide` | Title `docs(integrations): publish Provider SDK developer guide` | `Closes #<issue>`

### 35. Expand Contributor Onboarding Walkthrough
- **Issue Title:** `docs(community): refine 15-minute contributor onboarding walkthrough`
- **Labels:** `type:docs`, `phase:7-ecosystem`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Streamline local setup, DCO signing, test running, and PR submission guide for new external contributors.
  ## Acceptance Criteria
  - [ ] Tested end-to-end by a first-time contributor.
  ```
- **Paired PR:** Branch `docs/contributor-onboarding-v1` | Title `docs(community): refine contributor onboarding guide` | `Closes #<issue>`

### 36. Publish Maintainer Review & Triage Handbook
- **Issue Title:** `docs(community): add maintainer review, triage, and release handbook`
- **Labels:** `type:docs`, `phase:7-ecosystem`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Document PR review standards, security escalation, issue triage SLAs, and release signing for maintainers.
  ## Acceptance Criteria
  - [ ] Aligns with `GOVERNANCE.md`.
  ```
- **Paired PR:** Branch `docs/maintainer-handbook` | Title `docs(community): add maintainer review and triage handbook` | `Closes #<issue>`

### 37. Curate Good First Issues Across All Modules
- **Issue Title:** `chore(community): curate and label 20+ scoped beginner-friendly issues`
- **Labels:** `type:chore`, `phase:7-ecosystem`, `priority:medium`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Ensure every major module has well-documented, self-contained `good first issue` tasks with clear acceptance criteria.
  ## Acceptance Criteria
  - [ ] Each issue links to relevant `MODULES.md` and `TESTING.md` sections.
  ```
- **Paired PR:** Branch `chore/curate-good-first-issues` | Title `chore(community): document beginner issue guidelines` | `Closes #<issue>`

### 38. Author GSoC Project Ideas Catalogue (Core & Infra)
- **Issue Title:** `docs(community): publish GSoC project ideas for core, scheduler, and infra`
- **Labels:** `type:docs`, `phase:7-ecosystem`, `priority:medium`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Publish scoped 12-week GSoC proposals (Distributed Scheduler, Provider SDK, Container Lifecycle, Monitoring Agent, NAT/Homelab Discovery).
  ## Acceptance Criteria
  - [ ] Includes problem statement, scope, deliverables, prerequisites, project size, and mentors.
  ```
- **Paired PR:** Branch `docs/gsoc-ideas-core-infra` | Title `docs(community): add GSoC core and infra project ideas` | `Closes #<issue>`

### 39. Author GSoC Project Ideas Catalogue (DX, Plugins & Observability)
- **Issue Title:** `docs(community): publish GSoC project ideas for CLI, MCP, plugins, and logs`
- **Labels:** `type:docs`, `phase:7-ecosystem`, `priority:medium`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Publish scoped GSoC proposals (Build Cache, Plugin Runtime, Workflow Engine, DNS Automation, Backup/Restore, CLI, MCP, Structured Logs).
  ## Acceptance Criteria
  - [ ] Every proposal includes testing and documentation expectations.
  ```
- **Paired PR:** Branch `docs/gsoc-ideas-dx-plugins` | Title `docs(community): add GSoC DX, plugin, and observability ideas` | `Closes #<issue>`

### 40. Assemble eOzka GSoC Mentor & Org Readiness Package
- **Issue Title:** `docs(community): complete GSoC mentor guide, AI policy check, and org checklist`
- **Labels:** `type:docs`, `phase:7-ecosystem`, `priority:medium`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Verify 2+ qualified mentors, community activity history, OSI license, and AI contribution policy against official GSoC rules.
  ## Acceptance Criteria
  - [ ] Ready for GSoC 2029 application review without coupling product deadlines.
  ```
- **Paired PR:** Branch `docs/gsoc-org-readiness` | Title `docs(community): complete GSoC mentor and org readiness package` | `Closes #<issue>`

### 41. Audit All Documentation Links & Diagrams
- **Issue Title:** `docs(repo): audit all docs/, README, and website links for v1.0.0`
- **Labels:** `type:docs`, `phase:7-ecosystem`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Verify zero broken links, zero stale screenshots, and consistent terminology across all docs.
  ## Acceptance Criteria
  - [ ] CI link checker passes 100%.
  ```
- **Paired PR:** Branch `docs/v1-link-audit` | Title `docs(repo): audit all links and diagrams for v1.0.0` | `Closes #<issue>`

### 42. Conduct Pre-v1.0.0 Security Audit & Threat Model Review
- **Issue Title:** `security(repo): review THREAT_MODEL.md and run pre-v1.0.0 security checks`
- **Labels:** `type:security`, `phase:7-ecosystem`, `module:security`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Audit auth, RBAC, build isolation, secret redaction, MCP writes, and plugin sandbox before v1.0.0.
  ## Acceptance Criteria
  - [ ] All critical/high findings resolved and regression-tested.
  ```
- **Paired PR:** Branch `security/v1-audit-review` | Title `security(repo): complete pre-v1.0.0 security audit review` | `Closes #<issue>`

### 43. Add Full-Stack Chaos & Failure Recovery Test Suite
- **Issue Title:** `test(core): add chaos tests for DB lock, proxy reload, and agent drop`
- **Labels:** `type:chore`, `phase:7-ecosystem`, `module:core`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Simulate mid-deploy failures, disk full, and agent disconnects under load.
  ## Acceptance Criteria
  - [ ] Platform recovers cleanly without corrupted state.
  ```
- **Paired PR:** Branch `test/chaos-recovery-suite` | Title `test(core): add chaos and failure recovery test suite` | `Closes #<issue>`

### 44. Add Observability & Alerting E2E Tests
- **Issue Title:** `test(core): add E2E tests for error grouping, PII redaction, and alerts`
- **Labels:** `type:chore`, `phase:7-ecosystem`, `module:core`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Verify exception ingestion, request PII stripping, and webhook alert delivery end-to-end.
  ## Acceptance Criteria
  - [ ] Passes reliably in CI.
  ```
- **Paired PR:** Branch `test/observability-alerts-e2e` | Title `test(core): add observability and alerting E2E tests` | `Closes #<issue>`

### 45. Add Plugin SDK & Sandbox E2E Tests
- **Issue Title:** `test(dx): add E2E tests for plugin lifecycle and sandbox isolation`
- **Labels:** `type:chore`, `phase:7-ecosystem`, `module:dx`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Test installing, enabling, panicking, and denying unauthorized calls on a sample plugin.
  ## Acceptance Criteria
  - [ ] Control plane remains unaffected by plugin panic.
  ```
- **Paired PR:** Branch `test/plugin-sandbox-e2e` | Title `test(dx): add plugin lifecycle and sandbox E2E tests` | `Closes #<issue>`

### 46. Update Public Website for v1.0.0 Launch
- **Issue Title:** `feat(website): update website/ with v1.0.0 features and verified showcase`
- **Labels:** `type:feature`, `phase:7-ecosystem`, `module:website`, `priority:medium`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Update public website screenshots, supported platforms, and community testimonials for v1.0.0.
  ## Acceptance Criteria
  - [ ] All privacy/consent checks verified.
  ```
- **Paired PR:** Branch `feat/website-v1-launch` | Title `feat(website): update public website for v1.0.0` | `Closes #<issue>`

### 47. Update Supported Environment Matrix (`INSTALLATION.md`)
- **Issue Title:** `docs(ops): publish verified v1.0.0 OS, arch, Docker, and DB matrix`
- **Labels:** `type:docs`, `phase:7-ecosystem`, `homelab`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Document tested Linux distros, amd64/arm64 support, Docker/BuildKit versions, and SQLite/Postgres versions.
  ## Acceptance Criteria
  - [ ] Matches actual CI test matrix.
  ```
- **Paired PR:** Branch `docs/supported-env-matrix` | Title `docs(ops): publish v1.0.0 supported environment matrix` | `Closes #<issue>`

### 48. Verify Reproducible Release Artifacts & Checksums
- **Issue Title:** `chore(release): verify reproducible v1.0.0 binaries and SBOMs`
- **Labels:** `type:chore`, `phase:7-ecosystem`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Validate cross-platform Go/agent/CLI builds, SHA-256 checksums, and release SBOMs.
  ## Acceptance Criteria
  - [ ] Release dry-run passes cleanly.
  ```
- **Paired PR:** Branch `chore/verify-v1-artifacts` | Title `chore(release): verify v1.0.0 release artifacts` | `Closes #<issue>`

### 49. Finalize `CHANGELOG.md` & Upgrade Notes for `v1.0.0`
- **Issue Title:** `docs(release): finalize CHANGELOG.md and v1.0.0 upgrade notes`
- **Labels:** `type:docs`, `phase:7-ecosystem`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Compile full `v1.0.0` changelog, contributor acknowledgments, and upgrade instructions.
  ## Acceptance Criteria
  - [ ] Reviewed by Core Maintainers.
  ```
- **Paired PR:** Branch `docs/v1-0-0-changelog` | Title `docs(release): finalize v1.0.0 changelog and upgrade notes` | `Closes #<issue>`

### 50. Tag & Publish `v1.0.0` GA Release
- **Issue Title:** `chore(release): execute v1.0.0 GA milestone sign-off and release`
- **Labels:** `type:chore`, `phase:7-ecosystem`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Complete final owner sign-off, close Phase 7 milestone, and publish `v1.0.0` GA.
  ## Acceptance Criteria
  - [ ] All Phase 0-7 exit criteria and security/E2E gates green.
  ```
- **Paired PR:** Branch `chore/release-v1-0-0-ga` | Title `chore(release): publish v1.0.0 GA release` | `Closes #<issue>`
