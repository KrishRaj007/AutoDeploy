# Phase 2: Dashboard, Domains & Community (28 Issue + PR Pairs)

**Milestone:** `Phase 2: Dashboard, Domains & Community`  
**Target Window:** Jul 2027 - Sep 2027  
**Goal:** Turn the deployment engine into a usable self-hosted hosting platform with embedded UI, auth/RBAC, GitHub webhooks, reverse proxy, SSL, Cloudflare Tunnel, structured logs, and expanded public website.

```mermaid
flowchart LR
    UI["Embedded React + Vite UI"] --> API["Go HTTP Handlers + Auth/RBAC"]
    GH["GitHub Webhook"] --> API
    API --> Proxy["Reverse Proxy + Auto SSL"]
    API --> Tunnel["Optional Cloudflare Tunnel"]
    API --> Logs["Structured JSON Log Store"]
```

---

### 1. Scaffold React + Vite Frontend & Go `embed.FS` Delivery
- **Issue Title:** `Scaffold React + Vite dashboard and embed static assets in Go binary`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Initialize `web/` with React, Vite, and TypeScript, and serve production build assets from the Go binary via `embed.FS`.

  ## Acceptance Criteria
  - [ ] Single binary serves both API and SPA with fallback routing and zero external web server needed.
  ```
- **Paired PR:** Branch `feat/react-vite-embed` | Title `feat(dx): scaffold React+Vite UI and embed in Go binary` | `Closes #<issue>`

### 2. Implement First-Run Admin Setup & Local Authentication
- **Issue Title:** `Implement first-run admin bootstrap, password hashing, and login`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:security`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add Argon2id password hashing, first-run admin setup flow, and secure login/logout endpoints.

  ## Acceptance Criteria
  - [ ] Rate limiting and constant-time password verification enforced.
  ```
- **Paired PR:** Branch `feat/local-auth-setup` | Title `feat(security): add first-run admin setup and Argon2id auth` | `Closes #<issue>`

### 3. Implement Session Management & API Tokens
- **Issue Title:** `Implement secure HTTP-only sessions and scoped API token auth`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:security`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Support browser cookie sessions (CSRF-protected) and hashed bearer API tokens with expiration.

  ## Acceptance Criteria
  - [ ] Tokens are hashed at rest and only shown once on creation.
  ```
- **Paired PR:** Branch `feat/sessions-api-tokens` | Title `feat(security): add cookie sessions and scoped API tokens` | `Closes #<issue>`

### 4. Implement Role-Based Access Control (RBAC) Middleware
- **Issue Title:** `Implement RBAC middleware (Admin, Operator, Viewer) and audit events`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:security`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Enforce role checks across all HTTP routes and record authorization/admin mutations in `audit_events`.

  ## Acceptance Criteria
  - [ ] Integration tests verify Viewer cannot trigger deploys or read secrets.
  ```
- **Paired PR:** Branch `feat/rbac-middleware` | Title `feat(security): enforce RBAC middleware and audit logging` | `Closes #<issue>`

### 5. Build Dashboard Layout, Navigation & Server Overview UI
- **Issue Title:** `Build dashboard shell, navigation, and server status overview UI`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Create the responsive dashboard layout, auth guard, and connected server inventory view.

  ## Acceptance Criteria
  - [ ] Accessible keyboard navigation and mobile-friendly layout.
  ```
- **Paired PR:** Branch `feat/dashboard-shell-ui` | Title `feat(dx): build dashboard layout and server overview UI` | `Closes #<issue>`

### 6. Build Application List, Registration & Lifecycle UI
- **Issue Title:** `Build application registration wizard and start/stop/restart/redeploy UI`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow users to register apps, trigger manual deploys, and start/stop/restart/delete applications from the UI.

  ## Acceptance Criteria
  - [ ] Destructive actions require confirmation.
  ```
- **Paired PR:** Branch `feat/app-lifecycle-ui` | Title `feat(dx): add application registration and lifecycle UI` | `Closes #<issue>`

### 7. Implement Environment Variables & Encrypted Secrets Backend
- **Issue Title:** `Implement environment-scoped variables and encrypted secrets API`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:security`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Store per-environment variables and encrypted secrets, injecting them safely into containers at runtime (never into build logs).

  ## Acceptance Criteria
  - [ ] Secret values are masked in API responses unless explicitly unmasked by Admin/Operator.
  ```
- **Paired PR:** Branch `feat/env-secrets-api` | Title `feat(security): add encrypted environment variables and secrets API` | `Closes #<issue>`

### 8. Build Environment Variables & Secrets Editor UI
- **Issue Title:** `Build environment variables and masked secrets editor UI`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add key-value and `.env` bulk import editor with masked secret inputs in the application settings page.

  ## Acceptance Criteria
  - [ ] Supports dev/staging/prod environment tabs.
  ```
- **Paired PR:** Branch `feat/env-secrets-ui` | Title `feat(dx): add environment variables and secrets editor UI` | `Closes #<issue>`

### 9. Implement GitHub Repository Connection (OAuth / GitHub App)
- **Issue Title:** `Implement GitHub OAuth / App installation and repo listing`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow users to connect GitHub accounts/orgs, list authorized repositories, and fetch branches for app setup.

  ## Acceptance Criteria
  - [ ] OAuth tokens encrypted at rest using the secret vault.
  ```
- **Paired PR:** Branch `feat/github-app-connect` | Title `feat(dx): implement GitHub repository connection` | `Closes #<issue>`

### 10. Implement Signed GitHub Webhook Receiver & Auto-Deploy
- **Issue Title:** `Implement HMAC-SHA256 GitHub webhook verification and auto-redeploy`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:deployer`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Verify `X-Hub-Signature-256` on incoming GitHub push webhooks, match configured branch, and enqueue a commit-pinned deployment.

  ## Acceptance Criteria
  - [ ] Invalid signatures return `401` and log a security audit event; duplicate deliveries are idempotent.
  ```
- **Paired PR:** Branch `feat/github-webhooks` | Title `feat(deployer): add signed GitHub webhook auto-redeploy` | `Closes #<issue>`

### 11. Build GitHub Integration Settings UI
- **Issue Title:** `Add GitHub repository picker and webhook status UI`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:medium`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Provide a UI to link GitHub repos, select target branch, and view recent webhook delivery status.

  ## Acceptance Criteria
  - [ ] Displays clear error states when webhook secret or token is invalid.
  ```
- **Paired PR:** Branch `feat/github-picker-ui` | Title `feat(dx): add GitHub repo picker and webhook status UI` | `Closes #<issue>`

### 12. Implement Domain Association & Validation
- **Issue Title:** `Implement custom domain and subdomain association per application`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:infra`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow binding one or more hostnames/subdomains to an application environment with DNS/format validation.

  ## Acceptance Criteria
  - [ ] Rejects duplicate hostname bindings across active apps.
  ```
- **Paired PR:** Branch `feat/domain-association` | Title `feat(infra): add custom domain and subdomain management` | `Closes #<issue>`

### 13. Implement Reverse Proxy Integration (Caddy / Traefik Adapter)
- **Issue Title:** `Implement reverse proxy adapter for HTTP/HTTPS routing`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:infra`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Manage reverse proxy routes dynamically behind a `ProxyAdapter` interface so healthy staged releases receive traffic atomically.

  ## Acceptance Criteria
  - [ ] Zero-downtime route reload verified in integration tests.
  ```
- **Paired PR:** Branch `feat/reverse-proxy-adapter` | Title `feat(infra): implement reverse proxy routing adapter` | `Closes #<issue>`

### 14. Implement Automatic SSL/TLS Provisioning & Renewal
- **Issue Title:** `Implement automated Let's Encrypt / ACME SSL provisioning and renewal`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:infra`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Provision TLS certificates automatically for custom domains and surface certificate expiry/renewal status.

  ## Acceptance Criteria
  - [ ] Supports HTTP-01 challenge and surfaces clear diagnostics on DNS mismatch.
  ```
- **Paired PR:** Branch `feat/auto-ssl-tls` | Title `feat(infra): add automated SSL provisioning and renewal` | `Closes #<issue>`

### 15. Implement Optional Cloudflare Tunnel Provider Adapter
- **Issue Title:** `Implement optional Cloudflare Tunnel adapter for zero-config ingress`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:infra`, `priority:high`, `homelab`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Implement Cloudflare Tunnel behind the `TunnelProvider` interface so homelab/NAT users can expose apps without port forwarding.

  ## Acceptance Criteria
  - [ ] Strictly optional: core AutoDeploy runs with zero Cloudflare dependency when disabled.
  ```
- **Paired PR:** Branch `feat/cloudflare-tunnel-adapter` | Title `feat(infra): add optional Cloudflare Tunnel ingress adapter` | `Closes #<issue>`

### 16. Build Domains, SSL & Tunnel Management UI
- **Issue Title:** `Build domains, TLS certificate status, and tunnel routing UI`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add UI views to attach custom domains, inspect SSL status, and map apps to optional tunnels.

  ## Acceptance Criteria
  - [ ] Shows live ingress health indicator per domain.
  ```
- **Paired PR:** Branch `feat/domains-ssl-ui` | Title `feat(dx): add domains, SSL, and tunnel management UI` | `Closes #<issue>`

### 17. Implement Native Structured JSON Log Ingestion & Storage
- **Issue Title:** `Implement persistent structured JSON log collector with rotation`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:core`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Ingest container stdout/stderr as structured JSON entries with timestamps, `app_id`, and `deployment_id`, bounded by retention/size rotation.

  ## Acceptance Criteria
  - [ ] Disk usage stays bounded by configurable retention and max-size limits.
  ```
- **Paired PR:** Branch `feat/structured-log-collector` | Title `feat(core): add native structured JSON log collector and rotation` | `Closes #<issue>`

### 18. Implement Log Search, Filtering & Export API
- **Issue Title:** `Add log search, timestamp/level filtering, and export API`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:core`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Expose query endpoints to search logs by text, time range, level, environment, and deployment ID, plus plain/JSON export.

  ## Acceptance Criteria
  - [ ] Queries use indexed timestamps and respect RBAC permissions.
  ```
- **Paired PR:** Branch `feat/log-search-export-api` | Title `feat(core): add log search, filtering, and export API` | `Closes #<issue>`

### 19. Build Log Viewer & Application Health UI
- **Issue Title:** `Build searchable log viewer and application health status UI`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Create a fast log viewer with search/filter controls and an application health/uptime status panel.

  ## Acceptance Criteria
  - [ ] Handles large log outputs smoothly without freezing the browser.
  ```
- **Paired PR:** Branch `feat/log-viewer-health-ui` | Title `feat(dx): build searchable log viewer and health status UI` | `Closes #<issue>`

### 20. Build Deployment History & One-Click Rollback UI
- **Issue Title:** `Build deployment history timeline and one-click rollback UI`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Display release history (commit SHA, status, readiness result, duration) and allow authorized users to trigger rollback from the UI.

  ## Acceptance Criteria
  - [ ] Shows clear indicator for active release vs preserved rollback candidates.
  ```
- **Paired PR:** Branch `feat/rollback-history-ui` | Title `feat(dx): add deployment history and one-click rollback UI` | `Closes #<issue>`

### 21. Implement Service Template Engine & Registry
- **Issue Title:** `Implement declarative service template schema and loader`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Define a validated YAML/JSON template format (image, env defaults, volumes, ports, health check, min RAM/CPU).

  ## Acceptance Criteria
  - [ ] Schema validates templates on load and rejects unsafe host mounts.
  ```
- **Paired PR:** Branch `feat/service-template-engine` | Title `feat(dx): implement declarative service template loader` | `Closes #<issue>`

### 22. Add Initial One-Click Service Templates
- **Issue Title:** `Add initial one-click templates (PostgreSQL, Redis, Nginx, MinIO)`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:medium`, `good first issue`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Bundle tested one-click templates for common starter services with safe defaults, persistent volumes, and health checks.

  ## Acceptance Criteria
  - [ ] Each template deploys cleanly on a minimal Phase 2 node.
  ```
- **Paired PR:** Branch `feat/initial-service-templates` | Title `feat(dx): add initial one-click service templates` | `Closes #<issue>`

### 23. Build One-Click Templates Catalog UI
- **Issue Title:** `Build service template catalog and one-click deploy UI`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:dx`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add a template catalog screen showing resource requirements, configurable env fields, and one-click deploy.

  ## Acceptance Criteria
  - [ ] Displays persistent volume and port warnings before deploy.
  ```
- **Paired PR:** Branch `feat/templates-catalog-ui` | Title `feat(dx): build one-click service template catalog UI` | `Closes #<issue>`

### 24. Build Platform Administration Settings UI
- **Issue Title:** `Build platform administration settings, user management, and system health UI`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:core`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add admin screens for managing users/roles, viewing background job status, audit logs, and platform version/health.

  ## Acceptance Criteria
  - [ ] Restricted strictly to Admin role.
  ```
- **Paired PR:** Branch `feat/platform-admin-ui` | Title `feat(core): add platform administration and audit log UI` | `Closes #<issue>`

### 25. Add Public Website User Reviews & Ratings Showcase
- **Issue Title:** `Expand website/ with moderated user reviews, ratings, and use-case showcase`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:website`, `priority:medium`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add review submission, star ratings, deployment environment tags, and moderated testimonial showcase per `REVIEW_POLICY.md`.

  ## Acceptance Criteria
  - [ ] No private info published without explicit consent; spam/validation controls active.
  ```
- **Paired PR:** Branch `feat/website-reviews-showcase` | Title `feat(website): add user reviews, ratings, and use-case showcase` | `Closes #<issue>`

### 26. Add Public Website Structured Feedback & Suggestion Portal
- **Issue Title:** `Add structured feedback and suggestion submission to website/`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:website`, `priority:medium`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow users to submit categorized feedback (usability, homelab, compatibility, docs) per `FEEDBACK_POLICY.md`.

  ## Acceptance Criteria
  - [ ] Submissions validate cleanly and include privacy notice.
  ```
- **Paired PR:** Branch `feat/website-feedback-form` | Title `feat(website): add structured feedback and suggestion form` | `Closes #<issue>`

### 27. Add Optional Related-Service Enquiry Form to Website
- **Issue Title:** `Add secondary optional related-service enquiry page to website/`
- **Labels:** `type:feature`, `phase:2-hosting`, `module:website`, `priority:low`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add an optional enquiry form for server setup, migration, or support services, kept visually separate from OSS core docs.

  ## Acceptance Criteria
  - [ ] Clearly states AutoDeploy core is 100% free and self-hostable.
  ```
- **Paired PR:** Branch `feat/website-service-enquiry` | Title `feat(website): add optional related-service enquiry page` | `Closes #<issue>`

### 28. Add Phase 2 Self-Hosting Docs & E2E Tests
- **Issue Title:** `Update INSTALLATION.md and add Phase 2 dashboard/proxy E2E tests`
- **Labels:** `type:docs`, `phase:2-hosting`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Document full self-hosted installation (domain, SSL, Cloudflare Tunnel) and add E2E tests for auth, webhooks, and proxy routing.

  ## Acceptance Criteria
  - [ ] Fresh self-hosted setup walkthrough verified end-to-end.
  ```
- **Paired PR:** Branch `docs/phase2-selfhost-e2e` | Title `docs(ops): update self-hosting guide and add Phase 2 E2E tests` | `Closes #<issue>`
