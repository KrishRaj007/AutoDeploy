# Phase 3: Developer Tooling & CI/CD (22 Issue + PR Pairs)

**Milestone:** `Phase 3: Developer Tooling & CI/CD`  
**Target Window:** Oct 2027 - Dec 2027  
**Goal:** Programmatic automation via versioned REST API, `autodeploy` CLI, GitLab/Bitbucket, multi-stage pipelines, build caching, PR previews, MCP server, and build adapters.

```mermaid
flowchart LR
    CLI["autodeploy CLI"] --> API["/api/v1 REST API"]
    UI["Web Dashboard"] --> API
    MCP["Built-in MCP Server"] --> API
    API --> Pipe["Multi-Stage Pipeline Engine"]
    Pipe --> Cache["Build Cache & Artifacts"]
    Pipe --> Preview["PR Preview Environments"]
```

---

### 1. Implement Versioned REST API (`/api/v1`) & Error Envelope
- **Issue Title:** `Standardize /api/v1 REST routes, pagination, and JSON error envelope`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Consolidate all platform endpoints under `/api/v1` with consistent error codes, pagination, and bearer token auth.

  ## Acceptance Criteria
  - [ ] Dashboard and CLI share the exact same `/api/v1` contract.
  ```
- **Paired PR:** Branch `feat/rest-api-v1` | Title `feat(dx): standardize versioned /api/v1 REST API` | `Closes #<issue>`

### 2. Generate OpenAPI 3.1 Specification & Interactive Docs
- **Issue Title:** `Generate OpenAPI 3.1 spec and serve API reference docs`
- **Labels:** `type:docs`, `phase:3-cicd-dx`, `module:dx`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Publish machine-readable `openapi.yaml` and serve interactive API docs in CI and the platform.

  ## Acceptance Criteria
  - [ ] OpenAPI spec validates in CI with zero schema errors.
  ```
- **Paired PR:** Branch `docs/openapi-v1-spec` | Title `docs(dx): generate OpenAPI 3.1 spec and API docs` | `Closes #<issue>`

### 3. Build `autodeploy` CLI Core & Context Auth
- **Issue Title:** `Implement autodeploy CLI core, login/token auth, and server contexts`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:critical`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Create the `autodeploy` CLI binary supporting `login`, `logout`, `context`, and JSON/table output modes.

  ## Acceptance Criteria
  - [ ] Credentials stored securely in user config with `0600` permissions.
  ```
- **Paired PR:** Branch `feat/cli-core-auth` | Title `feat(dx): implement autodeploy CLI core and context auth` | `Closes #<issue>`

### 4. Add CLI App, Deploy, Logs, Status & Rollback Commands
- **Issue Title:** `Add CLI commands: apps, deploy, logs, status, rollback`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:high`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Implement core operator commands in `autodeploy` CLI with live deployment progress and `--json` scripting support.

  ## Acceptance Criteria
  - [ ] Exit codes accurately reflect deployment/readiness success or failure for CI usage.
  ```
- **Paired PR:** Branch `feat/cli-deploy-commands` | Title `feat(dx): add CLI deploy, logs, status, and rollback commands` | `Closes #<issue>`

### 5. Implement `autodeploy.yaml` Repo Config Schema & Validator
- **Issue Title:** `Support declarative autodeploy.yaml config file in repositories`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow repos to define build, readiness probe, and pipeline settings in `autodeploy.yaml` with `autodeploy validate`.

  ## Acceptance Criteria
  - [ ] Clear schema errors with line/field context.
  ```
- **Paired PR:** Branch `feat/declarative-config-file` | Title `feat(dx): add autodeploy.yaml config schema and validator` | `Closes #<issue>`

### 6. Implement GitLab Repository & Webhook Integration
- **Issue Title:** `Add GitLab OAuth/PAT connection and webhook auto-deploy`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Support connecting GitLab.com and self-hosted GitLab repos with `X-Gitlab-Token` webhook verification.

  ## Acceptance Criteria
  - [ ] Integration tests verify push and MR webhook parsing.
  ```
- **Paired PR:** Branch `feat/gitlab-integration` | Title `feat(dx): add GitLab repository and webhook integration` | `Closes #<issue>`

### 7. Implement Bitbucket Repository & Webhook Integration
- **Issue Title:** `Add Bitbucket Cloud connection and webhook auto-deploy`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:medium`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Support Bitbucket repo authorization and signed webhook triggers.

  ## Acceptance Criteria
  - [ ] Unit tests cover Bitbucket payload parsing and signature checks.
  ```
- **Paired PR:** Branch `feat/bitbucket-integration` | Title `feat(dx): add Bitbucket repository and webhook integration` | `Closes #<issue>`

### 8. Implement Multi-Stage Pipeline Engine
- **Issue Title:** `Implement pipeline stage DAG execution (test, build, deploy)`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:deployer`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Execute ordered pipeline stages with dependency checks, per-stage logs, and fail-fast cancellation.

  ## Acceptance Criteria
  - [ ] Failed test stage blocks build and deploy stages.
  ```
- **Paired PR:** Branch `feat/pipeline-stage-engine` | Title `feat(deployer): implement multi-stage pipeline execution engine` | `Closes #<issue>`

### 9. Implement Pre-Deploy Automated Test Stage
- **Issue Title:** `Add isolated test-runner stage prior to image promotion`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:deployer`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Run repository-defined test commands inside isolated ephemeral containers before deployment.

  ## Acceptance Criteria
  - [ ] Test results and exit codes stored in pipeline execution history.
  ```
- **Paired PR:** Branch `feat/pipeline-test-stage` | Title `feat(deployer): add isolated pre-deploy test execution stage` | `Closes #<issue>`

### 10. Implement Manual Deployment Approvals
- **Issue Title:** `Add deployment approval gates for protected environments (prod)`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:deployer`, `module:security`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow marking environments (e.g., `production`) as requiring explicit Admin/Operator approval before activation.

  ## Acceptance Criteria
  - [ ] Approval/rejection recorded in `audit_events` with user identity.
  ```
- **Paired PR:** Branch `feat/deployment-approvals` | Title `feat(deployer): add manual deployment approval gates` | `Closes #<issue>`

### 11. Implement BuildKit Layer & Dependency Caching
- **Issue Title:** `Implement persistent BuildKit cache mounts and registry/local cache`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:runtime`, `priority:high`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Accelerate repeat builds using bounded BuildKit cache storage with LRU pruning.

  ## Acceptance Criteria
  - [ ] Cache size stays within configured disk quota.
  ```
- **Paired PR:** Branch `feat/build-caching` | Title `feat(runtime): implement bounded BuildKit build caching` | `Closes #<issue>`

### 12. Implement Build Artifact Management
- **Issue Title:** `Implement build artifact storage, checksums, and retention`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:runtime`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Store build metadata, SBOM/manifests, and downloadable build artifacts with SHA-256 verification and cleanup.

  ## Acceptance Criteria
  - [ ] Old artifacts pruned automatically according to retention policy.
  ```
- **Paired PR:** Branch `feat/artifact-management` | Title `feat(runtime): implement build artifact storage and retention` | `Closes #<issue>`

### 13. Implement Pull Request Preview Environments
- **Issue Title:** `Implement automatic PR/MR preview deployments and URL routing`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:deployer`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Spin up isolated preview environments (`pr-<num>.preview.domain`) on pull request open/sync.

  ## Acceptance Criteria
  - [ ] Previews use isolated env vars and never touch production state.
  ```
- **Paired PR:** Branch `feat/pr-preview-environments` | Title `feat(deployer): implement PR preview environments` | `Closes #<issue>`

### 14. Implement PR Preview Auto-Cleanup on Close/Merge
- **Issue Title:** `Automatically tear down PR preview containers and routes on close/merge`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:deployer`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Listen for PR closed/merged webhooks and schedule immediate cleanup of preview containers, routes, and temporary images.

  ## Acceptance Criteria
  - [ ] Zero orphan containers or stale proxy routes remain after PR close.
  ```
- **Paired PR:** Branch `feat/pr-preview-cleanup` | Title `feat(deployer): add automatic PR preview teardown on close` | `Closes #<issue>`

### 15. Build Pipeline History & Approvals UI
- **Issue Title:** `Build pipeline stage viewer and approval action UI`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Show multi-stage pipeline progress, stage logs, and approve/reject buttons in the dashboard.

  ## Acceptance Criteria
  - [ ] Real-time or polled status updates for running stages.
  ```
- **Paired PR:** Branch `feat/pipeline-ui` | Title `feat(dx): add pipeline stage viewer and approval UI` | `Closes #<issue>`

### 16. Implement Built-In MCP Server Transport & Auth
- **Issue Title:** `Implement built-in MCP server endpoint with token auth and RBAC`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `module:security`, `priority:critical`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add the Model Context Protocol server reusing AutoDeploy's auth, RBAC, and audit middleware.

  ## Acceptance Criteria
  - [ ] Default mode is strictly read-only; write tools disabled unless explicitly enabled per token.
  ```
- **Paired PR:** Branch `feat/mcp-server-core` | Title `feat(dx): implement built-in MCP server with RBAC` | `Closes #<issue>`

### 17. Add MCP Read-Only Tools (Apps, Servers, Health, Logs, History)
- **Issue Title:** `Add read-only MCP tools for inspecting apps, servers, health, and logs`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:high`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Expose structured read-only MCP tools (`list_apps`, `get_app_health`, `get_deploy_history`, `search_logs`, `list_servers`).

  ## Acceptance Criteria
  - [ ] All log outputs pass through secret redaction before returning to MCP clients.
  ```
- **Paired PR:** Branch `feat/mcp-readonly-tools` | Title `feat(dx): add read-only MCP inspection tools` | `Closes #<issue>`

### 18. Add Scoped MCP Write Tools with Confirmation & Audit
- **Issue Title:** `Add scoped MCP write tools (deploy, restart, rollback) with audit trail`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:security`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Implement explicit opt-in MCP write tools (`trigger_deploy`, `restart_app`, `rollback_app`) gated by scoped token permissions and audit logs.

  ## Acceptance Criteria
  - [ ] Every MCP write action records actor, token ID, and parameters in `audit_events`.
  ```
- **Paired PR:** Branch `feat/mcp-scoped-writes` | Title `feat(security): add scoped MCP write tools with audit logging` | `Closes #<issue>`

### 19. Implement Pluggable Build Adapter Interface
- **Issue Title:** `Define BuildAdapter interface and refactor Dockerfile builder onto it`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:runtime`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Extract a clean `BuildAdapter` interface so Dockerfile, Compose, and future buildpacks share one orchestration contract.

  ## Acceptance Criteria
  - [ ] Existing Dockerfile builds pass all tests via the new adapter.
  ```
- **Paired PR:** Branch `feat/build-adapter-interface` | Title `feat(runtime): introduce pluggable BuildAdapter interface` | `Closes #<issue>`

### 20. Implement Project Runtime Auto-Detection
- **Issue Title:** `Add runtime auto-detection for Static, Node.js, Go, Python, and PHP`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:runtime`, `priority:medium`, `good first issue`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Inspect repository files (`package.json`, `go.mod`, `requirements.txt`, `composer.json`, `index.html`) to suggest runtime/build defaults.

  ## Acceptance Criteria
  - [ ] Unit tests cover detection priority and monorepo subdirectory hints.
  ```
- **Paired PR:** Branch `feat/runtime-auto-detection` | Title `feat(runtime): add project runtime auto-detection` | `Closes #<issue>`

### 21. Evaluate & Prototype Railpack / Nixpacks Build Adapter
- **Issue Title:** `Evaluate Railpack/Nixpacks and prototype zero-Dockerfile build adapter`
- **Labels:** `type:adr`, `phase:3-cicd-dx`, `module:runtime`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Benchmark Railpack vs Nixpacks (build speed, image size, resource overhead on homelab nodes) and record an ADR with a prototype adapter.

  ## Acceptance Criteria
  - [ ] ADR published with benchmark numbers and security/isolation findings.
  ```
- **Paired PR:** Branch `docs/adr-railpack-nixpacks` | Title `docs(adr): evaluate Railpack and Nixpacks build adapters` | `Closes #<issue>`

### 22. Add Reusable CI/CD Pipeline Templates & Go/TS SDK Foundations
- **Issue Title:** `Add reusable CI/CD templates and typed Go/TypeScript API client foundations`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:low`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Generate typed Go and TypeScript API client packages from the OpenAPI spec and ship starter CI/CD pipeline templates.

  ## Acceptance Criteria
  - [ ] Client generation script runs deterministically from `openapi.yaml`.
  ```
- **Paired PR:** Branch `feat/sdk-and-cicd-templates` | Title `feat(dx): add API client foundations and CI/CD templates` | `Closes #<issue>`
