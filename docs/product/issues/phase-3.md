# Phase 3: Developer Tooling & CI/CD (46 Atomic Issue + PR Pairs)

**Milestone:** `Phase 3: Developer Tooling & CI/CD`  
**Target Window:** Oct 2027 - Dec 2027  
**Goal:** Versioned REST API + OpenAPI, `autodeploy` CLI, GitLab/Bitbucket, multi-stage pipelines, build caching, PR previews, built-in MCP server, and pluggable build adapters.

```mermaid
flowchart LR
    CLI["autodeploy CLI"] --> API["/api/v1 REST API"]
    MCP["Built-in MCP Server"] --> API
    Git["GitHub / GitLab / Bitbucket"] --> Pipe["Multi-Stage Pipeline DAG"]
    Pipe --> Cache["BuildKit Cache + Artifacts"]
    Pipe --> Preview["PR Preview Envs"]
    Pipe --> Adapter["Pluggable BuildAdapters"]
```

---

### 1. Standardize `/api/v1` Router & Error Envelope
- **Issue Title:** `feat(dx): standardize /api/v1 versioned REST router and error schema`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Consolidate endpoints under `/api/v1` with consistent JSON error codes, request IDs, and cursor/page pagination.
  ## Acceptance Criteria
  - [ ] Dashboard and CLI use the exact same `/api/v1` contract.
  ```
- **Paired PR:** Branch `feat/rest-api-v1-router` | Title `feat(dx): standardize /api/v1 REST router and error envelope` | `Closes #<issue>`

### 2. Generate OpenAPI 3.1 Specification
- **Issue Title:** `docs(dx): generate machine-readable OpenAPI 3.1 spec`
- **Labels:** `type:docs`, `phase:3-cicd-dx`, `module:dx`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Author/generate `docs/api/openapi.yaml` covering all `/api/v1` routes and validate it in CI.
  ## Acceptance Criteria
  - [ ] OpenAPI schema lints cleanly in GitHub Actions.
  ```
- **Paired PR:** Branch `docs/openapi-3-1-spec` | Title `docs(dx): add validated OpenAPI 3.1 specification` | `Closes #<issue>`

### 3. Serve Interactive API Reference UI
- **Issue Title:** `feat(dx): serve interactive OpenAPI docs at /api/docs`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:medium`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Embed lightweight API reference viewer served from `/api/docs`.
  ## Acceptance Criteria
  - [ ] Works offline without external CDN dependencies.
  ```
- **Paired PR:** Branch `feat/interactive-api-docs` | Title `feat(dx): serve offline-friendly OpenAPI docs` | `Closes #<issue>`

### 4. Bootstrap `autodeploy` CLI Binary
- **Issue Title:** `feat(dx): initialize cmd/autodeploy-cli with Cobra/flags and --json output`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:critical`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Create the developer CLI binary with global `--json`, `--quiet`, and `--context` flags.
  ## Acceptance Criteria
  - [ ] Cross-compiles for Linux, macOS, and Windows.
  ```
- **Paired PR:** Branch `feat/cli-bootstrap` | Title `feat(dx): bootstrap autodeploy CLI binary` | `Closes #<issue>`

### 5. Implement CLI `login`, `logout` & `context` Commands
- **Issue Title:** `feat(dx): add CLI login, logout, and multi-server context switching`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Store API tokens securely in `~/.config/autodeploy/config.yaml` (`0600`) and support multiple AutoDeploy instances.
  ## Acceptance Criteria
  - [ ] Unit tests verify `0600` file permissions and context switching.
  ```
- **Paired PR:** Branch `feat/cli-auth-contexts` | Title `feat(dx): add CLI login and context management` | `Closes #<issue>`

### 6. Implement CLI `apps` & `deploy` Commands
- **Issue Title:** `feat(dx): add CLI apps list/inspect and deploy trigger with live status`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:high`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Trigger deployments from terminal/CI, wait for readiness completion, and return non-zero exit codes on failure.
  ## Acceptance Criteria
  - [ ] `--wait` polls/streams until active or rolled back.
  ```
- **Paired PR:** Branch `feat/cli-apps-deploy` | Title `feat(dx): add CLI apps and deploy commands` | `Closes #<issue>`

### 7. Implement CLI `logs`, `status` & `rollback` Commands
- **Issue Title:** `feat(dx): add CLI logs, status, and rollback commands`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:high`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Query app health, inspect logs with filters, and execute instant rollbacks from the CLI.
  ## Acceptance Criteria
  - [ ] Supports `--json` for CI scripting.
  ```
- **Paired PR:** Branch `feat/cli-logs-rollback` | Title `feat(dx): add CLI logs, status, and rollback commands` | `Closes #<issue>`

### 8. Implement CLI Shell Completions (Bash, Zsh, Fish, PowerShell)
- **Issue Title:** `feat(dx): add CLI shell completion generation`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:low`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add `autodeploy completion <shell>` for Bash, Zsh, Fish, and PowerShell.
  ## Acceptance Criteria
  - [ ] Documented in CLI reference guide.
  ```
- **Paired PR:** Branch `feat/cli-completions` | Title `feat(dx): add CLI shell completions` | `Closes #<issue>`

### 9. Implement `autodeploy.yaml` Schema & Validator
- **Issue Title:** `feat(dx): support declarative autodeploy.yaml repo config and validation`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow repositories to version-control build, readiness probe, and pipeline settings in `autodeploy.yaml`.
  ## Acceptance Criteria
  - [ ] `autodeploy validate` reports exact field errors.
  ```
- **Paired PR:** Branch `feat/autodeploy-yaml-schema` | Title `feat(dx): add autodeploy.yaml schema and validator` | `Closes #<issue>`

### 10. Implement GitLab OAuth/PAT Connection
- **Issue Title:** `feat(dx): add GitLab.com and self-hosted GitLab repository connection`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Connect GitLab accounts/self-hosted instances and list repos/branches via GitLab API.
  ## Acceptance Criteria
  - [ ] Tokens encrypted at rest in secret vault.
  ```
- **Paired PR:** Branch `feat/gitlab-connect` | Title `feat(dx): add GitLab repository connection` | `Closes #<issue>`

### 11. Implement GitLab Webhook Receiver
- **Issue Title:** `feat(deployer): verify X-Gitlab-Token webhooks for push and MR events`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:deployer`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Verify GitLab webhook secrets and trigger commit-pinned deploys or MR previews.
  ## Acceptance Criteria
  - [ ] Unit tests cover push and merge-request payloads.
  ```
- **Paired PR:** Branch `feat/gitlab-webhooks` | Title `feat(deployer): add GitLab webhook receiver` | `Closes #<issue>`

### 12. Implement Bitbucket Cloud Connection
- **Issue Title:** `feat(dx): add Bitbucket Cloud repository authorization and listing`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:medium`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Support Bitbucket OAuth/app passwords and repository listing.
  ## Acceptance Criteria
  - [ ] Mocked Bitbucket API tests pass in CI.
  ```
- **Paired PR:** Branch `feat/bitbucket-connect` | Title `feat(dx): add Bitbucket repository connection` | `Closes #<issue>`

### 13. Implement Bitbucket Webhook Receiver
- **Issue Title:** `feat(deployer): add Bitbucket signed webhook verification and triggers`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:deployer`, `priority:medium`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Verify Bitbucket webhook signatures and enqueue commit-pinned deployments.
  ## Acceptance Criteria
  - [ ] Unit tests cover push and PR events.
  ```
- **Paired PR:** Branch `feat/bitbucket-webhooks` | Title `feat(deployer): add Bitbucket webhook receiver` | `Closes #<issue>`

### 14. Implement Pipeline Configuration & DAG Parser
- **Issue Title:** `feat(deployer): parse and validate multi-stage pipeline DAGs`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:deployer`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Parse pipeline stages (`needs`, `when`, timeouts) and reject cyclic dependencies.
  ## Acceptance Criteria
  - [ ] Cycle-detection unit tests pass.
  ```
- **Paired PR:** Branch `feat/pipeline-dag-parser` | Title `feat(deployer): add multi-stage pipeline DAG parser` | `Closes #<issue>`

### 15. Implement Pipeline Execution Engine
- **Issue Title:** `feat(deployer): execute multi-stage pipelines with stage status tracking`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:deployer`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Run pipeline stages in dependency order, persisting per-stage logs, exit codes, and durations.
  ## Acceptance Criteria
  - [ ] Failed upstream stage halts downstream stages cleanly.
  ```
- **Paired PR:** Branch `feat/pipeline-execution-engine` | Title `feat(deployer): implement multi-stage pipeline runner` | `Closes #<issue>`

### 16. Implement Isolated Pre-Deploy Test Stage
- **Issue Title:** `feat(deployer): run automated test commands in isolated ephemeral containers`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:deployer`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Execute repo test suites before image promotion with resource limits and cleanup.
  ## Acceptance Criteria
  - [ ] Test failure prevents deployment activation.
  ```
- **Paired PR:** Branch `feat/pipeline-test-stage` | Title `feat(deployer): add isolated pre-deploy test stage` | `Closes #<issue>`

### 17. Implement Manual Deployment Approvals
- **Issue Title:** `feat(deployer): add approval gates for protected environments`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:deployer`, `module:security`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Pause pipelines before production activation until an authorized Admin/Operator approves or rejects.
  ## Acceptance Criteria
  - [ ] Approval identity and timestamp logged in `audit_events`.
  ```
- **Paired PR:** Branch `feat/deployment-approval-gates` | Title `feat(deployer): add manual deployment approval gates` | `Closes #<issue>`

### 18. Implement BuildKit Persistent Layer Caching
- **Issue Title:** `feat(runtime): implement bounded BuildKit layer and mount caching`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:runtime`, `priority:high`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Enable BuildKit cache mounts and local/registry cache import/export with LRU disk bounds.
  ## Acceptance Criteria
  - [ ] Cache stays within configured max-GB limit.
  ```
- **Paired PR:** Branch `feat/buildkit-layer-cache` | Title `feat(runtime): implement bounded BuildKit caching` | `Closes #<issue>`

### 19. Implement Build Artifact Storage & Checksums
- **Issue Title:** `feat(runtime): store build artifacts with SHA-256 checksums and retention`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:runtime`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Archive build manifests/artifacts with SHA-256 verification and automatic retention pruning.
  ## Acceptance Criteria
  - [ ] Download endpoint enforces RBAC.
  ```
- **Paired PR:** Branch `feat/build-artifact-store` | Title `feat(runtime): implement build artifact storage and pruning` | `Closes #<issue>`

### 20. Implement PR/MR Preview Environments
- **Issue Title:** `feat(deployer): spin up isolated PR preview environments and subdomains`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:deployer`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Deploy isolated preview containers (`pr-<id>.preview.domain`) on pull request open/update.
  ## Acceptance Criteria
  - [ ] Previews never share production env vars or volumes.
  ```
- **Paired PR:** Branch `feat/pr-preview-envs` | Title `feat(deployer): implement PR preview environments` | `Closes #<issue>`

### 21. Implement PR Preview Auto-Teardown
- **Issue Title:** `feat(deployer): tear down PR preview containers and routes on close/merge`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:deployer`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Clean up preview containers, proxy routes, and temp images automatically when a PR closes or merges.
  ## Acceptance Criteria
  - [ ] Zero orphan containers or stale proxy routes left behind.
  ```
- **Paired PR:** Branch `feat/pr-preview-teardown` | Title `feat(deployer): add automatic PR preview teardown` | `Closes #<issue>`

### 22. Build Pipeline Stage & Approval UI
- **Issue Title:** `feat(dx): build pipeline stage DAG viewer and approval UI`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Display pipeline stages, per-stage logs, and approve/reject buttons in the dashboard.
  ## Acceptance Criteria
  - [ ] Hides approval buttons for non-authorized roles.
  ```
- **Paired PR:** Branch `feat/pipeline-stage-ui` | Title `feat(dx): build pipeline stage and approval UI` | `Closes #<issue>`

### 23. Build PR Previews List UI
- **Issue Title:** `feat(dx): build active PR preview environments panel in UI`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:low`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  List active PR previews with preview URL, commit SHA, and manual teardown button.
  ## Acceptance Criteria
  - [ ] Links directly to source PR.
  ```
- **Paired PR:** Branch `feat/pr-previews-ui` | Title `feat(dx): build active PR previews UI` | `Closes #<issue>`

### 24. Implement Built-In MCP Server Transport & Auth
- **Issue Title:** `feat(dx): implement MCP server transport with token auth and RBAC`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `module:security`, `priority:critical`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Implement the Model Context Protocol server reusing AutoDeploy's auth, RBAC, and audit middleware.
  ## Acceptance Criteria
  - [ ] Default mode is read-only; write tools disabled unless explicitly granted.
  ```
- **Paired PR:** Branch `feat/mcp-transport-auth` | Title `feat(dx): implement MCP server transport and auth` | `Closes #<issue>`

### 25. Add MCP Read Tools: Apps & Servers
- **Issue Title:** `feat(dx): add read-only MCP tools list_apps, get_app, list_servers`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:high`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Expose structured JSON inspection tools for applications and servers over MCP.
  ## Acceptance Criteria
  - [ ] Enforces per-app RBAC permissions.
  ```
- **Paired PR:** Branch `feat/mcp-tools-apps-servers` | Title `feat(dx): add MCP read tools for apps and servers` | `Closes #<issue>`

### 26. Add MCP Read Tools: Health, History & Redacted Logs
- **Issue Title:** `feat(dx): add read-only MCP tools get_health, get_history, search_logs`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:high`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow AI tools to inspect health status, deployment history, and secret-redacted logs safely.
  ## Acceptance Criteria
  - [ ] Secret redaction verified in MCP integration tests.
  ```
- **Paired PR:** Branch `feat/mcp-tools-logs-health` | Title `feat(dx): add MCP read tools for health, history, logs` | `Closes #<issue>`

### 27. Add Scoped MCP Write Tools with Audit Trail
- **Issue Title:** `feat(security): add scoped MCP write tools (deploy, restart, rollback)`
- **Labels:** `type:security`, `phase:3-cicd-dx`, `module:security`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add explicit opt-in MCP write tools gated by scoped token permissions and confirmation metadata.
  ## Acceptance Criteria
  - [ ] Every MCP write records actor, token ID, and args in `audit_events`.
  ```
- **Paired PR:** Branch `security/mcp-scoped-writes` | Title `feat(security): add scoped MCP write tools with audit trail` | `Closes #<issue>`

### 28. Define `BuildAdapter` Interface
- **Issue Title:** `feat(runtime): extract pluggable BuildAdapter interface`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:runtime`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Define `BuildAdapter` (`Detect`, `Validate`, `Build`) and refactor the Dockerfile builder onto it.
  ## Acceptance Criteria
  - [ ] All existing Phase 1 build tests pass via `BuildAdapter`.
  ```
- **Paired PR:** Branch `feat/build-adapter-interface` | Title `feat(runtime): extract pluggable BuildAdapter interface` | `Closes #<issue>`

### 29. Add Runtime Detector: Static Website
- **Issue Title:** `feat(runtime): add project detector for static HTML/CSS/JS sites`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:runtime`, `priority:medium`, `good first issue`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Detect static site roots (`index.html`, `dist/`, `public/`) and generate default Nginx runtime config.
  ## Acceptance Criteria
  - [ ] Unit tests cover SPA vs static HTML projects.
  ```
- **Paired PR:** Branch `feat/detector-static-site` | Title `feat(runtime): add static website project detector` | `Closes #<issue>`

### 30. Add Runtime Detector: Node.js / React / Vite
- **Issue Title:** `feat(runtime): add project detector for Node.js, React, and Vite`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:runtime`, `priority:medium`, `good first issue`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Inspect `package.json` and lockfiles (`npm`, `pnpm`, `yarn`, `bun`) to infer build/start commands.
  ## Acceptance Criteria
  - [ ] Unit tests cover Vite, Next.js, and Express layouts.
  ```
- **Paired PR:** Branch `feat/detector-nodejs` | Title `feat(runtime): add Node.js and React/Vite detector` | `Closes #<issue>`

### 31. Add Runtime Detector: Go
- **Issue Title:** `feat(runtime): add project detector for Go modules`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:runtime`, `priority:medium`, `good first issue`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Detect `go.mod` and `cmd/` entrypoints and infer multi-stage Alpine/distroless build defaults.
  ## Acceptance Criteria
  - [ ] Unit tests cover single-package and `cmd/` layouts.
  ```
- **Paired PR:** Branch `feat/detector-golang` | Title `feat(runtime): add Go project detector` | `Closes #<issue>`

### 32. Add Runtime Detector: Python
- **Issue Title:** `feat(runtime): add project detector for Python (pip, uv, Poetry)`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:runtime`, `priority:medium`, `good first issue`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Detect `pyproject.toml` and `requirements.txt` for FastAPI, Flask, and Django apps.
  ## Acceptance Criteria
  - [ ] Unit tests cover `uv`, `poetry`, and `pip`.
  ```
- **Paired PR:** Branch `feat/detector-python` | Title `feat(runtime): add Python project detector` | `Closes #<issue>`

### 33. Add Runtime Detector: PHP / Laravel
- **Issue Title:** `feat(runtime): add project detector for PHP and Laravel`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:runtime`, `priority:low`, `good first issue`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Detect `composer.json` and `artisan` to infer PHP-FPM/Nginx build defaults.
  ## Acceptance Criteria
  - [ ] Unit tests cover standard PHP and Laravel repos.
  ```
- **Paired PR:** Branch `feat/detector-php-laravel` | Title `feat(runtime): add PHP and Laravel detector` | `Closes #<issue>`

### 34. Evaluate Railpack vs Nixpacks (ADR)
- **Issue Title:** `docs(adr): benchmark Railpack vs Nixpacks and record buildpack ADR`
- **Labels:** `type:adr`, `phase:3-cicd-dx`, `module:runtime`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Benchmark Railpack and Nixpacks on build speed, image size, and homelab RAM usage before committing.
  ## Acceptance Criteria
  - [ ] ADR documents security isolation and offline cache behavior.
  ```
- **Paired PR:** Branch `docs/adr-railpack-nixpacks` | Title `docs(adr): evaluate Railpack vs Nixpacks` | `Closes #<issue>`

### 35. Prototype Selected Zero-Dockerfile Build Adapter
- **Issue Title:** `feat(runtime): implement prototype zero-Dockerfile BuildAdapter`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:runtime`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Implement the selected buildpack adapter from the ADR under the same build isolation quotas.
  ## Acceptance Criteria
  - [ ] Enforces identical CPU/RAM/timeout bounds as Dockerfile builds.
  ```
- **Paired PR:** Branch `feat/buildpack-adapter-proto` | Title `feat(runtime): implement zero-Dockerfile BuildAdapter` | `Closes #<issue>`

### 36. Add Docker Compose Deployment Adapter
- **Issue Title:** `feat(runtime): support Docker Compose multi-container deployments`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:runtime`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Deploy `docker-compose.yml` stacks with readiness verification and env injection.
  ## Acceptance Criteria
  - [ ] Rejects unsafe privileged or host-network overrides unless explicitly permitted.
  ```
- **Paired PR:** Branch `feat/docker-compose-adapter` | Title `feat(runtime): add Docker Compose deployment adapter` | `Closes #<issue>`

### 37. Add Reusable CI/CD Pipeline Templates
- **Issue Title:** `feat(dx): bundle starter CI/CD pipeline templates (Node, Go, Python)`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:low`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Provide copy-ready `autodeploy.yaml` pipeline templates for common stacks.
  ## Acceptance Criteria
  - [ ] Validated with `autodeploy validate` in CI.
  ```
- **Paired PR:** Branch `feat/cicd-starter-templates` | Title `feat(dx): add starter CI/CD pipeline templates` | `Closes #<issue>`

### 38. Generate Typed Go API Client SDK Foundation
- **Issue Title:** `feat(dx): generate typed Go SDK client from OpenAPI 3.1 spec`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:low`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Generate `pkg/client` Go SDK deterministically from `openapi.yaml`.
  ## Acceptance Criteria
  - [ ] CI verifies generated code is up-to-date with `openapi.yaml`.
  ```
- **Paired PR:** Branch `feat/go-sdk-foundation` | Title `feat(dx): add generated Go API client SDK` | `Closes #<issue>`

### 39. Generate Typed TypeScript API Client SDK Foundation
- **Issue Title:** `feat(dx): generate typed TypeScript SDK client from OpenAPI 3.1 spec`
- **Labels:** `type:feature`, `phase:3-cicd-dx`, `module:dx`, `priority:low`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Generate TypeScript client types/methods from `openapi.yaml` for dashboard and external tools.
  ## Acceptance Criteria
  - [ ] Type-checks cleanly with `tsc --noEmit`.
  ```
- **Paired PR:** Branch `feat/ts-sdk-foundation` | Title `feat(dx): add generated TypeScript API client SDK` | `Closes #<issue>`

### 40. Add CLI Documentation & Quickstart Guide
- **Issue Title:** `docs(dx): write autodeploy CLI reference and automation guide`
- **Labels:** `type:docs`, `phase:3-cicd-dx`, `module:dx`, `priority:medium`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Document every CLI subcommand, exit codes, and GitHub Actions / GitLab CI usage examples.
  ## Acceptance Criteria
  - [ ] Examples verified against actual CLI flags.
  ```
- **Paired PR:** Branch `docs/cli-reference` | Title `docs(dx): add CLI reference and CI automation guide` | `Closes #<issue>`

### 41. Add MCP Integration Setup Guide (Claude, Cursor, Antigravity)
- **Issue Title:** `docs(integrations): write MCP client setup guide for AI coding tools`
- **Labels:** `type:docs`, `phase:3-cicd-dx`, `module:dx`, `priority:medium`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Document configuring read-only vs scoped-write MCP tokens in compatible AI coding tools.
  ## Acceptance Criteria
  - [ ] Highlights read-only default and audit logging.
  ```
- **Paired PR:** Branch `docs/mcp-setup-guide` | Title `docs(integrations): add MCP client setup guide` | `Closes #<issue>`

### 42. Add CLI E2E Integration Tests
- **Issue Title:** `test(dx): add CLI E2E tests against live test control plane`
- **Labels:** `type:chore`, `phase:3-cicd-dx`, `module:dx`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Test `login`, `apps`, `deploy --wait`, `logs`, `rollback`, and `--json` output end-to-end.
  ## Acceptance Criteria
  - [ ] Runs in GitHub Actions CI.
  ```
- **Paired PR:** Branch `test/cli-e2e` | Title `test(dx): add CLI E2E integration tests` | `Closes #<issue>`

### 43. Add MCP Security & Authorization Tests
- **Issue Title:** `test(security): verify MCP read-only enforcement and audit logging`
- **Labels:** `type:security`, `phase:3-cicd-dx`, `module:security`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Verify read-only MCP tokens cannot invoke write tools and secret values remain redacted.
  ## Acceptance Criteria
  - [ ] Negative authorization tests pass in CI.
  ```
- **Paired PR:** Branch `test/mcp-security` | Title `test(security): add MCP authorization and redaction tests` | `Closes #<issue>`

### 44. Add Pipeline & PR Preview E2E Tests
- **Issue Title:** `test(deployer): add E2E tests for multi-stage pipelines and PR previews`
- **Labels:** `type:chore`, `phase:3-cicd-dx`, `module:deployer`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Verify test stage failure blocks deploy, and PR close cleans up preview containers/routes.
  ## Acceptance Criteria
  - [ ] Passes reliably in CI.
  ```
- **Paired PR:** Branch `test/pipelines-previews-e2e` | Title `test(deployer): add pipeline and PR preview E2E tests` | `Closes #<issue>`

### 45. Publish CLI Binary Release Workflow (GoReleaser)
- **Issue Title:** `chore(release): configure cross-platform CLI & server builds`
- **Labels:** `type:chore`, `phase:3-cicd-dx`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Build reproducible Linux/macOS/Windows binaries with SHA-256 checksums on release tags.
  ## Acceptance Criteria
  - [ ] Dry-run release build passes in CI.
  ```
- **Paired PR:** Branch `chore/goreleaser-builds` | Title `chore(release): configure cross-platform release builds` | `Closes #<issue>`

### 46. Publish Phase 3 (`v0.4.0-beta`) Release Notes
- **Issue Title:** `chore(release): prepare v0.4.0-beta changelog and milestone sign-off`
- **Labels:** `type:chore`, `phase:3-cicd-dx`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Update `CHANGELOG.md` and verify Phase 3 exit criteria before tagging `v0.4.0-beta`.
  ## Acceptance Criteria
  - [ ] All Phase 3 tests and OpenAPI checks pass.
  ```
- **Paired PR:** Branch `chore/release-v0-4-0-beta` | Title `chore(release): prepare v0.4.0-beta changelog` | `Closes #<issue>`
