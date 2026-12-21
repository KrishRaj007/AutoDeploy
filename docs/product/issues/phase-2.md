# Phase 2: Dashboard, Domains & Community (54 Atomic Issue + PR Pairs)

**Milestone:** `Phase 2: Dashboard, Domains & Community`  
**Target Window:** Jul 2027 - Sep 2027  
**Goal:** Embedded React UI, auth/RBAC, encrypted secrets, GitHub webhooks, reverse proxy, auto SSL, optional Cloudflare Tunnel, native structured logs, initial templates, and expanded public website.

```mermaid
flowchart LR
    UI["1-16: Embedded React UI + Auth/RBAC + Secrets"] --> Git["17-22: GitHub OAuth & Signed Webhooks"]
    Git --> Net["23-32: Domains, Reverse Proxy, SSL & Tunnel"]
    Net --> Obs["33-40: Structured Logs, Health & Rollback UI"]
    Obs --> Tpl["41-46: Service Templates & Admin UI"]
    Tpl --> Web["47-54: Public Review, Feedback & Enquiry Website"]
```

---

### 1. Scaffold React + Vite Frontend
- **Issue Title:** `feat(dx): initialize web/ React + Vite + TypeScript project`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Initialize `web/` with React, Vite, TypeScript, and ESLint/Vitest setup.
  ## Acceptance Criteria
  - [ ] `npm run build` and `npm test` pass in CI.
  ```
- **Paired PR:** Branch `feat/react-vite-scaffold` | Title `feat(dx): initialize React + Vite frontend` | `Closes #<issue>`

### 2. Embed Frontend Assets into Go Binary
- **Issue Title:** `feat(dx): serve embedded web/dist assets via Go embed.FS`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Serve production SPA assets directly from the Go binary with SPA fallback routing and cache headers.
  ## Acceptance Criteria
  - [ ] Single binary runs UI and API on one port.
  ```
- **Paired PR:** Branch `feat/go-embed-frontend` | Title `feat(dx): embed React build assets in Go binary` | `Closes #<issue>`

### 3. Implement Users Schema & Argon2id Hashing
- **Issue Title:** `feat(security): add users/sessions DB migration and Argon2id password hashing`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:security`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add `users` and `sessions` tables (SQLite + Postgres) and Argon2id password hashing utilities.
  ## Acceptance Criteria
  - [ ] Dual-DB migration tests pass.
  ```
- **Paired PR:** Branch `feat/users-argon2-migration` | Title `feat(security): add users schema and Argon2id hashing` | `Closes #<issue>`

### 4. Implement First-Run Admin Setup & Login API
- **Issue Title:** `feat(security): implement first-run admin bootstrap and login/logout endpoints`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:security`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow creating the initial admin account on first run and authenticating via `/auth/login` with rate limiting.
  ## Acceptance Criteria
  - [ ] First-run endpoint locks permanently once an admin exists.
  ```
- **Paired PR:** Branch `feat/first-run-login-api` | Title `feat(security): implement first-run setup and login API` | `Closes #<issue>`

### 5. Implement HTTP-Only Cookie Sessions & CSRF Protection
- **Issue Title:** `feat(security): implement HTTP-only sessions and CSRF middleware`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:security`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Implement secure HTTP-only cookie sessions with expiration, revocation, and CSRF token checks.
  ## Acceptance Criteria
  - [ ] Mutating browser requests without valid CSRF token return `403`.
  ```
- **Paired PR:** Branch `feat/cookie-sessions-csrf` | Title `feat(security): add HTTP-only sessions and CSRF protection` | `Closes #<issue>`

### 6. Implement Scoped API Tokens
- **Issue Title:** `feat(security): implement hashed bearer API tokens with expiration`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:security`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow users to create, list, and revoke scoped API tokens; store only SHA-256 hashes at rest.
  ## Acceptance Criteria
  - [ ] Plaintext token shown once upon creation.
  ```
- **Paired PR:** Branch `feat/scoped-api-tokens` | Title `feat(security): add scoped bearer API tokens` | `Closes #<issue>`

### 7. Implement RBAC Middleware & Audit Events
- **Issue Title:** `feat(security): enforce RBAC roles (Admin, Operator, Viewer) and audit logs`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:security`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Enforce role permissions across all endpoints and log auth/admin/deploy mutations to `audit_events`.
  ## Acceptance Criteria
  - [ ] Integration tests verify Viewer cannot deploy or read secrets.
  ```
- **Paired PR:** Branch `feat/rbac-audit-middleware` | Title `feat(security): enforce RBAC middleware and audit logging` | `Closes #<issue>`

### 8. Build Login & First-Run Setup UI
- **Issue Title:** `feat(dx): build login and first-run admin setup pages`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Create clean, accessible login and initial admin setup screens in `web/`.
  ## Acceptance Criteria
  - [ ] Redirects unauthenticated users cleanly.
  ```
- **Paired PR:** Branch `feat/login-setup-ui` | Title `feat(dx): build login and first-run setup UI` | `Closes #<issue>`

### 9. Build Dashboard Shell & Server Overview UI
- **Issue Title:** `feat(dx): build responsive dashboard shell and server status overview`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Create navigation sidebar, theme/layout shell, and connected server status cards.
  ## Acceptance Criteria
  - [ ] Responsive on desktop and mobile viewports.
  ```
- **Paired PR:** Branch `feat/dashboard-shell-ui` | Title `feat(dx): build dashboard shell and server overview UI` | `Closes #<issue>`

### 10. Build Application List & Registration Wizard UI
- **Issue Title:** `feat(dx): build application list and registration wizard UI`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow registering new apps (repo, branch, Dockerfile, port, readiness probe) from the dashboard.
  ## Acceptance Criteria
  - [ ] Client-side and server-side validation errors rendered clearly.
  ```
- **Paired PR:** Branch `feat/app-register-ui` | Title `feat(dx): add application list and registration UI` | `Closes #<issue>`

### 11. Build Application Lifecycle Controls UI
- **Issue Title:** `feat(dx): add start, stop, restart, redeploy, and delete controls in UI`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add lifecycle action buttons and confirmation dialogs for destructive actions.
  ## Acceptance Criteria
  - [ ] Role-aware UI hides restricted actions for Viewer role.
  ```
- **Paired PR:** Branch `feat/app-lifecycle-controls-ui` | Title `feat(dx): add application lifecycle controls UI` | `Closes #<issue>`

### 12. Implement Environment Separation Backend
- **Issue Title:** `feat(core): add development, staging, and production environment model`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:core`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Support multiple environments per application with isolated env vars, domains, and deployment history.
  ## Acceptance Criteria
  - [ ] Schema migration and CRUD tests pass.
  ```
- **Paired PR:** Branch `feat/app-environments-model` | Title `feat(core): add per-app environment separation` | `Closes #<issue>`

### 13. Implement Encrypted Env Vars & Secrets API
- **Issue Title:** `feat(security): implement encrypted environment variables and secrets API`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:security`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Store per-environment variables and encrypted secrets, injecting them into containers at runtime only.
  ## Acceptance Criteria
  - [ ] Secret values masked in API responses by default.
  ```
- **Paired PR:** Branch `feat/env-secrets-api` | Title `feat(security): add encrypted env vars and secrets API` | `Closes #<issue>`

### 14. Build Environment Variables & `.env` Bulk Editor UI
- **Issue Title:** `feat(dx): build env vars editor with masked secrets and .env import`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add UI editor for environment variables, masked secrets, and `.env` paste/import.
  ## Acceptance Criteria
  - [ ] Supports switching between dev/staging/prod tabs.
  ```
- **Paired PR:** Branch `feat/env-editor-ui` | Title `feat(dx): build env vars and .env editor UI` | `Closes #<issue>`

### 15. Implement App Config Import/Export API & UI
- **Issue Title:** `feat(core): add application configuration JSON/YAML import and export`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:core`, `priority:low`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Export portable application configs (excluding plaintext secrets) and import them into new projects.
  ## Acceptance Criteria
  - [ ] Never exports plaintext secrets.
  ```
- **Paired PR:** Branch `feat/app-config-import-export` | Title `feat(core): add app config import and export` | `Closes #<issue>`

### 16. Build API Token Management UI
- **Issue Title:** `feat(dx): build user API token creation and revocation UI`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:medium`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow users to generate scoped API tokens (copied once) and revoke active tokens.
  ## Acceptance Criteria
  - [ ] Displays token expiration and last-used timestamp.
  ```
- **Paired PR:** Branch `feat/api-token-ui` | Title `feat(dx): build API token management UI` | `Closes #<issue>`

### 17. Implement GitHub OAuth / App Connection
- **Issue Title:** `feat(dx): implement GitHub OAuth / App installation and repo listing`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Connect GitHub accounts/orgs, encrypt OAuth tokens at rest, and list authorized repos/branches.
  ## Acceptance Criteria
  - [ ] Handles token refresh and revocation cleanly.
  ```
- **Paired PR:** Branch `feat/github-oauth-connect` | Title `feat(dx): implement GitHub OAuth and repo listing` | `Closes #<issue>`

### 18. Implement Signed GitHub Webhook Receiver
- **Issue Title:** `feat(deployer): verify X-Hub-Signature-256 on GitHub push webhooks`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:deployer`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Verify HMAC-SHA256 webhook signatures, deduplicate delivery IDs, and match configured branches.
  ## Acceptance Criteria
  - [ ] Invalid signatures return `401` and emit a security audit event.
  ```
- **Paired PR:** Branch `feat/github-webhook-verify` | Title `feat(deployer): verify signed GitHub push webhooks` | `Closes #<issue>`

### 19. Trigger Commit-Pinned Auto-Redeploy on Webhook
- **Issue Title:** `feat(deployer): trigger commit-pinned deployment on valid push webhook`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:deployer`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Enqueue an automated deployment pinned to the exact webhook commit SHA.
  ## Acceptance Criteria
  - [ ] Integration test verifies push event triggers build and readiness-gated rollout.
  ```
- **Paired PR:** Branch `feat/github-auto-redeploy` | Title `feat(deployer): trigger auto-redeploy on GitHub webhooks` | `Closes #<issue>`

### 20. Build GitHub Repo Picker & Webhook Status UI
- **Issue Title:** `feat(dx): add GitHub repo picker and webhook delivery status UI`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:medium`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Provide a UI to select connected GitHub repos/branches and inspect recent webhook deliveries.
  ## Acceptance Criteria
  - [ ] Displays clear status when webhook signature or permissions fail.
  ```
- **Paired PR:** Branch `feat/github-picker-ui` | Title `feat(dx): add GitHub repo picker and webhook status UI` | `Closes #<issue>`

### 21. Implement Custom Domain Association & Validation
- **Issue Title:** `feat(infra): implement custom domain and subdomain CRUD per environment`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:infra`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Bind hostnames/subdomains to app environments with hostname format and uniqueness validation.
  ## Acceptance Criteria
  - [ ] Rejects conflicting domain bindings across apps.
  ```
- **Paired PR:** Branch `feat/domain-crud` | Title `feat(infra): add custom domain and subdomain CRUD` | `Closes #<issue>`

### 22. Define `ProxyAdapter` Interface & Caddy/Traefik Driver
- **Issue Title:** `feat(infra): implement reverse proxy adapter for atomic HTTP/HTTPS routing`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:infra`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Manage reverse proxy routes dynamically behind `ProxyAdapter` so traffic switches atomically after readiness passes.
  ## Acceptance Criteria
  - [ ] Zero dropped connections during route reload in integration tests.
  ```
- **Paired PR:** Branch `feat/reverse-proxy-adapter` | Title `feat(infra): implement reverse proxy routing adapter` | `Closes #<issue>`

### 23. Implement Automatic SSL/TLS Provisioning & Renewal
- **Issue Title:** `feat(infra): automate ACME / Let's Encrypt SSL provisioning and renewal`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:infra`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Provision TLS certificates automatically for custom domains and track expiry/renewal status.
  ## Acceptance Criteria
  - [ ] Surfaces clear diagnostics on DNS mismatch or rate limits.
  ```
- **Paired PR:** Branch `feat/auto-ssl-acme` | Title `feat(infra): add automated SSL provisioning and renewal` | `Closes #<issue>`

### 24. Define `TunnelProvider` Interface
- **Issue Title:** `feat(infra): define optional TunnelProvider interface for NAT ingress`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:infra`, `priority:high`, `homelab`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Abstract zero-config tunnel ingress behind `TunnelProvider` so multiple tunnel backends can be plugged in.
  ## Acceptance Criteria
  - [ ] Core platform operates normally with zero tunnel providers configured.
  ```
- **Paired PR:** Branch `feat/tunnel-provider-interface` | Title `feat(infra): define optional TunnelProvider interface` | `Closes #<issue>`

### 25. Implement Optional Cloudflare Tunnel Adapter
- **Issue Title:** `feat(infra): implement optional Cloudflare Tunnel adapter`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:infra`, `priority:high`, `homelab`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Route apps behind home/private NAT via `cloudflared` when explicitly configured by the user.
  ## Acceptance Criteria
  - [ ] Tunnel health status monitored and reported in UI.
  ```
- **Paired PR:** Branch `feat/cloudflare-tunnel-adapter` | Title `feat(infra): add optional Cloudflare Tunnel adapter` | `Closes #<issue>`

### 26. Build Domains, SSL & Tunnel UI
- **Issue Title:** `feat(dx): build domains, SSL cert status, and tunnel mapping UI`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow attaching custom domains, checking TLS cert expiry, and toggling optional tunnel routes in UI.
  ## Acceptance Criteria
  - [ ] Shows live ingress health indicator.
  ```
- **Paired PR:** Branch `feat/domains-ssl-ui` | Title `feat(dx): build domains, SSL, and tunnel UI` | `Closes #<issue>`

### 27. Implement Native Structured JSON Log Collector
- **Issue Title:** `feat(core): implement persistent structured JSON runtime log ingestion`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:core`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Ingest container stdout/stderr as structured JSON with `app_id`, `env_id`, `deployment_id`, and timestamp.
  ## Acceptance Criteria
  - [ ] Secret redaction applied before persistence.
  ```
- **Paired PR:** Branch `feat/structured-log-ingestion` | Title `feat(core): add structured JSON runtime log collector` | `Closes #<issue>`

### 28. Implement Log Retention & Size Rotation
- **Issue Title:** `feat(core): add configurable log retention and disk rotation`
- **Labels:** `type:chore`, `phase:2-hosting`, `module:core`, `priority:high`, `homelab`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Enforce max age and max disk size bounds on stored application logs.
  ## Acceptance Criteria
  - [ ] Prevents disk exhaustion on small homelab drives.
  ```
- **Paired PR:** Branch `feat/log-retention-rotation` | Title `feat(core): add log retention and disk rotation` | `Closes #<issue>`

### 29. Implement Log Search, Filter & Export API
- **Issue Title:** `feat(core): implement log search, time/level filtering, and export API`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:core`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add indexed log queries (keyword, level, time window, deployment ID) and plain/JSON export.
  ## Acceptance Criteria
  - [ ] Respects RBAC permissions per application.
  ```
- **Paired PR:** Branch `feat/log-search-export-api` | Title `feat(core): add log search, filtering, and export API` | `Closes #<issue>`

### 30. Build Searchable Log Viewer UI
- **Issue Title:** `feat(dx): build searchable log viewer with level and time filters`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Build a virtualized log viewer supporting search, level filters, and download export.
  ## Acceptance Criteria
  - [ ] Smoothly renders 10k+ log lines without UI lag.
  ```
- **Paired PR:** Branch `feat/log-viewer-ui` | Title `feat(dx): build searchable virtualized log viewer UI` | `Closes #<issue>`

### 31. Implement Continuous App Health & Uptime Poller
- **Issue Title:** `feat(core): implement periodic app health monitor and uptime history`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:core`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Periodically check running app endpoints/containers and record uptime/health status transitions.
  ## Acceptance Criteria
  - [ ] Configurable polling interval to keep idle overhead low.
  ```
- **Paired PR:** Branch `feat/app-health-poller` | Title `feat(core): add periodic app health and uptime monitor` | `Closes #<issue>`

### 32. Build App Health & Uptime Status UI
- **Issue Title:** `feat(dx): add application health and uptime status panel in UI`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:medium`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Display current health state, last check time, and recent uptime timeline per app.
  ## Acceptance Criteria
  - [ ] Highlights unhealthy or restarting containers clearly.
  ```
- **Paired PR:** Branch `feat/app-health-ui` | Title `feat(dx): add application health and uptime UI` | `Closes #<issue>`

### 33. Build Deployment History Timeline UI
- **Issue Title:** `feat(dx): build deployment history timeline with commit and duration`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Show chronological deployments with commit SHA, trigger source, readiness result, and build logs link.
  ## Acceptance Criteria
  - [ ] Clearly marks the currently active release.
  ```
- **Paired PR:** Branch `feat/deploy-history-ui` | Title `feat(dx): build deployment history timeline UI` | `Closes #<issue>`

### 34. Build One-Click Rollback UI
- **Issue Title:** `feat(dx): add one-click rollback action to preserved releases in UI`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow Admin/Operator users to trigger instant rollback to any preserved release from the UI.
  ## Acceptance Criteria
  - [ ] Displays confirmation modal with target release SHA/version.
  ```
- **Paired PR:** Branch `feat/one-click-rollback-ui` | Title `feat(dx): add one-click rollback UI` | `Closes #<issue>`

### 35. Implement Service Template Schema & Loader
- **Issue Title:** `feat(dx): implement declarative service template schema and validator`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Define YAML template schema (image, env defaults, volumes, ports, health check, min CPU/RAM) and security validator.
  ## Acceptance Criteria
  - [ ] Rejects unsafe privileged flags or arbitrary host-root mounts.
  ```
- **Paired PR:** Branch `feat/service-template-schema` | Title `feat(dx): implement service template schema and validator` | `Closes #<issue>`

### 36. Add One-Click Template: PostgreSQL
- **Issue Title:** `feat(dx): add one-click service template for PostgreSQL`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:medium`, `good first issue`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Bundle a validated PostgreSQL template with persistent volume, generated password, and `pg_isready` health check.
  ## Acceptance Criteria
  - [ ] Deploys cleanly on a minimal Phase 2 node.
  ```
- **Paired PR:** Branch `feat/template-postgresql` | Title `feat(dx): add PostgreSQL one-click template` | `Closes #<issue>`

### 37. Add One-Click Template: Redis
- **Issue Title:** `feat(dx): add one-click service template for Redis`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:medium`, `good first issue`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Bundle a Redis template with password auth, persistent volume, and `redis-cli ping` health check.
  ## Acceptance Criteria
  - [ ] Deploys cleanly with bounded memory defaults.
  ```
- **Paired PR:** Branch `feat/template-redis` | Title `feat(dx): add Redis one-click template` | `Closes #<issue>`

### 38. Add One-Click Template: Nginx
- **Issue Title:** `feat(dx): add one-click service template for Nginx static server`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:low`, `good first issue`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Bundle a lightweight Nginx template for quick static/reverse-proxy hosting.
  ## Acceptance Criteria
  - [ ] Includes HTTP readiness check.
  ```
- **Paired PR:** Branch `feat/template-nginx` | Title `feat(dx): add Nginx one-click template` | `Closes #<issue>`

### 39. Add One-Click Template: MinIO
- **Issue Title:** `feat(dx): add one-click service template for MinIO object storage`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:medium`, `good first issue`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Bundle a MinIO S3-compatible storage template with persistent data volume and console port mapping.
  ## Acceptance Criteria
  - [ ] Includes `/minio/health/live` readiness probe.
  ```
- **Paired PR:** Branch `feat/template-minio` | Title `feat(dx): add MinIO one-click template` | `Closes #<issue>`

### 40. Build Service Template Catalog UI
- **Issue Title:** `feat(dx): build one-click service template catalog and deploy UI`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Display available templates with resource requirements and one-click env configuration form.
  ## Acceptance Criteria
  - [ ] Clearly surfaces persistent volume paths before deploy.
  ```
- **Paired PR:** Branch `feat/template-catalog-ui` | Title `feat(dx): build service template catalog UI` | `Closes #<issue>`

### 41. Build User & Role Administration UI
- **Issue Title:** `feat(core): build admin user management and role assignment UI`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:security`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow Admins to invite/create users, assign roles, and deactivate accounts.
  ## Acceptance Criteria
  - [ ] Prevents removing the last active Admin.
  ```
- **Paired PR:** Branch `feat/admin-users-ui` | Title `feat(core): build admin user management UI` | `Closes #<issue>`

### 42. Build Audit Log & System Health Admin UI
- **Issue Title:** `feat(core): build platform audit log viewer and system health UI`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:core`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Expose searchable `audit_events`, background job queue status, and control-plane version/health in Admin settings.
  ## Acceptance Criteria
  - [ ] Restricted strictly to Admin role.
  ```
- **Paired PR:** Branch `feat/admin-audit-health-ui` | Title `feat(core): build audit log and system health UI` | `Closes #<issue>`

### 43. Build Public Website: Reviews & Ratings Submission
- **Issue Title:** `feat(website): add user review and star-rating submission flow`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:website`, `priority:medium`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow users to submit reviews, ratings, deployment env tags, and optional attribution per `REVIEW_POLICY.md`.
  ## Acceptance Criteria
  - [ ] Includes spam protection and explicit publication consent checkbox.
  ```
- **Paired PR:** Branch `feat/website-review-submit` | Title `feat(website): add user review and rating submission` | `Closes #<issue>`

### 44. Build Public Website: Moderated Testimonials & Use-Case Showcase
- **Issue Title:** `feat(website): display moderated reviews and real-world use cases`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:website`, `priority:medium`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Showcase approved user testimonials and use cases (homelab, VPS, agency, startup) on the public site.
  ## Acceptance Criteria
  - [ ] Zero unmoderated or non-consented personal info displayed.
  ```
- **Paired PR:** Branch `feat/website-showcase` | Title `feat(website): display moderated reviews and use cases` | `Closes #<issue>`

### 45. Build Public Website: Structured Feedback & Suggestions Form
- **Issue Title:** `feat(website): add categorized feedback and suggestion portal`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:website`, `priority:medium`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Collect structured feedback (usability, homelab, compatibility, docs) per `FEEDBACK_POLICY.md`.
  ## Acceptance Criteria
  - [ ] Input validation and privacy notice verified.
  ```
- **Paired PR:** Branch `feat/website-feedback-portal` | Title `feat(website): add structured feedback portal` | `Closes #<issue>`

### 46. Build Public Website: Optional Service Enquiry Page
- **Issue Title:** `feat(website): add secondary optional related-service enquiry page`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:website`, `priority:low`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add an optional enquiry form for setup, migration, or support services, clearly separated from OSS core docs.
  ## Acceptance Criteria
  - [ ] States explicitly that self-hosted AutoDeploy is 100% free and complete.
  ```
- **Paired PR:** Branch `feat/website-service-enquiry` | Title `feat(website): add optional service enquiry page` | `Closes #<issue>`

### 47. Add Website Moderation & Privacy Removal Workflow Docs
- **Issue Title:** `docs(website): document review moderation and removal request workflow`
- **Labels:** `type:docs`, `phase:2-hosting`, `module:website`, `priority:medium`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Document how maintainers moderate reviews, handle spam, and process user removal requests.
  ## Acceptance Criteria
  - [ ] Aligns with `PRIVACY.md` and `REVIEW_POLICY.md`.
  ```
- **Paired PR:** Branch `docs/website-moderation-runbook` | Title `docs(website): document review moderation and removal workflow` | `Closes #<issue>`

### 48. Implement Webhook Delivery History API
- **Issue Title:** `feat(deployer): persist webhook delivery attempts and signature status`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:deployer`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Record incoming webhook delivery IDs, event types, verification status, and linked deployment IDs.
  ## Acceptance Criteria
  - [ ] Bounded retention prevents unbounded table growth.
  ```
- **Paired PR:** Branch `feat/webhook-delivery-history` | Title `feat(deployer): persist webhook delivery history` | `Closes #<issue>`

### 49. Implement Environment Variable Injection Security Tests
- **Issue Title:** `test(security): verify secrets are masked in logs, UI, and build output`
- **Labels:** `type:security`, `phase:2-hosting`, `module:security`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add regression tests ensuring runtime secrets do not leak into build logs, API responses, or audit logs.
  ## Acceptance Criteria
  - [ ] All secret-leakage assertions pass in CI.
  ```
- **Paired PR:** Branch `test/secret-leak-regression` | Title `test(security): add secret-masking regression tests` | `Closes #<issue>`

### 50. Add Reverse Proxy & SSL Integration Tests
- **Issue Title:** `test(infra): add integration tests for proxy reload and domain routing`
- **Labels:** `type:chore`, `phase:2-hosting`, `module:infra`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Test domain binding, atomic proxy route reload, and TLS config generation in CI.
  ## Acceptance Criteria
  - [ ] Zero dropped HTTP requests during simulated release switch.
  ```
- **Paired PR:** Branch `test/proxy-routing-integration` | Title `test(infra): add reverse proxy reload integration tests` | `Closes #<issue>`

### 51. Add Phase 2 UI Playwright/Browser Smoke Tests
- **Issue Title:** `test(dx): add browser E2E smoke tests for auth, app setup, and logs`
- **Labels:** `type:chore`, `phase:2-hosting`, `module:dx`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Run headless browser smoke tests covering first-run setup, login, app registration, and log viewer.
  ## Acceptance Criteria
  - [ ] Runs cleanly in GitHub Actions CI.
  ```
- **Paired PR:** Branch `test/phase2-ui-smoke` | Title `test(dx): add Phase 2 browser smoke tests` | `Closes #<issue>`

### 52. Update `INSTALLATION.md` for Full Self-Hosted Setup
- **Issue Title:** `docs(ops): update INSTALLATION.md with domain, SSL, and tunnel guide`
- **Labels:** `type:docs`, `phase:2-hosting`, `priority:high`, `homelab`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Document complete Phase 2 self-hosting setup for both public VPS (ACME SSL) and home NAT (Cloudflare Tunnel).
  ## Acceptance Criteria
  - [ ] Walkthrough verified end-to-end on a fresh Linux node.
  ```
- **Paired PR:** Branch `docs/phase2-installation-guide` | Title `docs(ops): update INSTALLATION.md for self-hosting` | `Closes #<issue>`

### 53. Update `HOMELAB.md` with Tunnel & Local DNS Recipes
- **Issue Title:** `docs(ops): add Cloudflare Tunnel and local DNS recipes to HOMELAB.md`
- **Labels:** `type:docs`, `phase:2-hosting`, `homelab`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Provide practical home-network recipes for exposing or keeping apps local-only on LAN.
  ## Acceptance Criteria
  - [ ] Covers both LAN-only and optional tunnel ingress.
  ```
- **Paired PR:** Branch `docs/homelab-dns-tunnel-recipes` | Title `docs(ops): add homelab DNS and tunnel recipes` | `Closes #<issue>`

### 54. Publish Phase 2 (`v0.3.0-beta`) Release Notes & Changelog
- **Issue Title:** `chore(release): prepare v0.3.0-beta changelog and milestone verification`
- **Labels:** `type:chore`, `phase:2-hosting`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Update `CHANGELOG.md` and verify all Phase 2 milestone exit criteria before tagging `v0.3.0-beta`.
  ## Acceptance Criteria
  - [ ] All Phase 2 E2E and security tests pass.
  ```
- **Paired PR:** Branch `chore/release-v0-3-0-beta` | Title `chore(release): prepare v0.3.0-beta changelog` | `Closes #<issue>`
