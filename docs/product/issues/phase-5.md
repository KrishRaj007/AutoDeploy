# Phase 5: Database, Storage & Backup Management (48 Atomic Issue + PR Pairs)

**Milestone:** `Phase 5: Database, Storage & Backups`  
**Target Window:** May 2028 - Aug 2028  
**Goal:** Managed PostgreSQL, MySQL, and Redis, persistent volumes, scheduled/S3 backups, verified restore, snapshots, cloning, sleep/wake schedules, preview DBs, DNS automation, and homelab templates.

```mermaid
flowchart LR
    DB["Postgres / MySQL / Redis"] --> Vol["Persistent Volumes"]
    DB --> Snap["Snapshots & Cloning"]
    DB --> Sleep["Idle Sleep / Wake"]
    DB --> Backup["Scheduled Backups"] --> S3["S3 Off-Site Storage"]
    Backup --> Restore["Checksum-Verified Restore"]
    DNS["DNSProvider Adapters"] --> Apps["Apps & Homelab Templates"]
```

---

### 1. Define `DatabaseEngine` Interface & Inventory Schema
- **Issue Title:** `feat(db): add managed_databases schema and DatabaseEngine interface`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Define DB inventory tables and uniform `DatabaseEngine` contract (`Provision`, `Start`, `Stop`, `Backup`, `Restore`, `Health`).
  ## Acceptance Criteria
  - [ ] Dual-DB migrations pass on SQLite and PostgreSQL.
  ```
- **Paired PR:** Branch `feat/managed-db-interface` | Title `feat(db): define DatabaseEngine interface and schema` | `Closes #<issue>`

### 2. Implement PostgreSQL Container Provisioner
- **Issue Title:** `feat(db): implement PostgreSQL provisioning, credentials, and health checks`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Provision PostgreSQL instances with persistent volumes, generated credentials in secret vault, and `pg_isready` checks.
  ## Acceptance Criteria
  - [ ] Integration tests verify provisioning and connection.
  ```
- **Paired PR:** Branch `feat/postgres-provisioner` | Title `feat(db): implement PostgreSQL provisioner` | `Closes #<issue>`

### 3. Implement MySQL Container Provisioner
- **Issue Title:** `feat(db): implement MySQL provisioning, credentials, and health checks`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:high`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Provision MySQL instances with persistent storage, generated credentials, and `mysqladmin ping` health checks.
  ## Acceptance Criteria
  - [ ] Integration tests pass against Docker.
  ```
- **Paired PR:** Branch `feat/mysql-provisioner` | Title `feat(db): implement MySQL provisioner` | `Closes #<issue>`

### 4. Implement Redis Container Provisioner
- **Issue Title:** `feat(db): implement Redis provisioning with auth and memory bounds`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Provision Redis instances with `requirepass`, AOF/RDB persistence options, and `maxmemory` limits.
  ## Acceptance Criteria
  - [ ] Integration tests verify auth enforcement.
  ```
- **Paired PR:** Branch `feat/redis-provisioner` | Title `feat(db): implement Redis provisioner` | `Closes #<issue>`

### 5. Implement DB-to-App Connection String Linking
- **Issue Title:** `feat(db): link managed database credentials to app environments`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Inject `DATABASE_URL` / `REDIS_URL` into linked application environments securely via the secret vault.
  ## Acceptance Criteria
  - [ ] Connection strings remain masked in logs and API responses.
  ```
- **Paired PR:** Branch `feat/db-app-linking` | Title `feat(db): link managed DB credentials to apps` | `Closes #<issue>`

### 6. Implement Persistent Volume CRUD
- **Issue Title:** `feat(db): implement persistent volume creation, attach, and safe delete`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Manage Docker/host persistent volumes with active-workload deletion protection.
  ## Acceptance Criteria
  - [ ] Refuses deleting volumes attached to running apps or DBs.
  ```
- **Paired PR:** Branch `feat/persistent-volume-crud` | Title `feat(db): implement persistent volume CRUD` | `Closes #<issue>`

### 7. Implement Volume & Storage Usage Monitoring
- **Issue Title:** `feat(db): monitor persistent volume disk usage and capacity alerts`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:medium`, `homelab`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Report per-volume disk consumption and warn when storage nears host capacity.
  ## Acceptance Criteria
  - [ ] Exposed in `/api/v1/volumes` and dashboard.
  ```
- **Paired PR:** Branch `feat/volume-storage-monitoring` | Title `feat(db): add volume storage usage monitoring` | `Closes #<issue>`

### 8. Build Managed Databases List & Provisioning UI
- **Issue Title:** `feat(dx): build database provisioning and inventory UI`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow users to provision PostgreSQL, MySQL, or Redis, pick versions/limits, and view status.
  ## Acceptance Criteria
  - [ ] Shows clear resource footprint defaults.
  ```
- **Paired PR:** Branch `feat/database-provision-ui` | Title `feat(dx): build database provisioning UI` | `Closes #<issue>`

### 9. Build Database Connection Details & App Linking UI
- **Issue Title:** `feat(dx): build masked DB credentials viewer and app-link UI`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:medium`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Display masked connection strings, copy-to-clipboard actions, and one-click app linking.
  ## Acceptance Criteria
  - [ ] Passwords remain hidden unless explicitly revealed by Admin/Operator.
  ```
- **Paired PR:** Branch `feat/database-connect-ui` | Title `feat(dx): build DB connection details and linking UI` | `Closes #<issue>`

### 10. Build Persistent Volumes Management UI
- **Issue Title:** `feat(dx): build persistent volumes and storage usage UI`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:medium`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Show attached workloads, mount paths, and disk usage bars for all volumes.
  ## Acceptance Criteria
  - [ ] Prevents accidental deletion with attachment warnings.
  ```
- **Paired PR:** Branch `feat/volumes-ui` | Title `feat(dx): build persistent volumes UI` | `Closes #<issue>`

### 11. Implement Backup Metadata Schema & Local Store
- **Issue Title:** `feat(db): add database_backups schema and local archive storage`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Track backup archives, SHA-256 checksums, byte size, status, and retention metadata.
  ## Acceptance Criteria
  - [ ] Dual-DB migrations pass.
  ```
- **Paired PR:** Branch `feat/backup-metadata-schema` | Title `feat(db): add backup metadata schema and local store` | `Closes #<issue>`

### 12. Implement PostgreSQL Backup (`pg_dump`) & Restore
- **Issue Title:** `feat(db): implement PostgreSQL compressed backup and verified restore`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:critical`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Run `pg_dump` with zstd/gzip compression, SHA-256 verification, and `pg_restore` / `psql` restoration.
  ## Acceptance Criteria
  - [ ] Round-trip test inserts rows, backs up, wipes, restores, and verifies rows match.
  ```
- **Paired PR:** Branch `feat/postgres-backup-restore` | Title `feat(db): implement PostgreSQL backup and restore` | `Closes #<issue>`

### 13. Implement MySQL Backup (`mysqldump`) & Restore
- **Issue Title:** `feat(db): implement MySQL backup and checksum-verified restore`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:high`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Run single-transaction `mysqldump` backups with compression and verified restore.
  ## Acceptance Criteria
  - [ ] Round-trip data integrity test passes.
  ```
- **Paired PR:** Branch `feat/mysql-backup-restore` | Title `feat(db): implement MySQL backup and restore` | `Closes #<issue>`

### 14. Implement Redis RDB/AOF Snapshot Backup & Restore
- **Issue Title:** `feat(db): implement Redis snapshot backup and restore`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Trigger `BGSAVE`, archive RDB/AOF files with checksums, and restore cleanly.
  ## Acceptance Criteria
  - [ ] Integration test verifies key persistence after restore.
  ```
- **Paired PR:** Branch `feat/redis-backup-restore` | Title `feat(db): implement Redis backup and restore` | `Closes #<issue>`

### 15. Implement Cron Backup Scheduler & Retention Pruning
- **Issue Title:** `feat(db): add cron-based backup scheduler and retention policy pruning`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Schedule recurring backups per database and prune expired archives by count/age.
  ## Acceptance Criteria
  - [ ] Failed backups log audit events and surface status warnings.
  ```
- **Paired PR:** Branch `feat/backup-scheduler-pruning` | Title `feat(db): add scheduled backups and retention pruning` | `Closes #<issue>`

### 16. Define `ObjectStorageProvider` Interface
- **Issue Title:** `feat(db): define ObjectStorageProvider interface for off-site backups`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Define `Put`, `Get`, `Delete`, and `List` interfaces for off-site backup targets.
  ## Acceptance Criteria
  - [ ] Includes mock test double.
  ```
- **Paired PR:** Branch `feat/object-storage-interface` | Title `feat(db): define ObjectStorageProvider interface` | `Closes #<issue>`

### 17. Implement S3-Compatible Off-Site Backup Adapter
- **Issue Title:** `feat(db): implement S3-compatible off-site backup upload and download`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:high`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Support AWS S3, Cloudflare R2, MinIO, and Backblaze B2 with optional client-side encryption.
  ## Acceptance Criteria
  - [ ] Integration tests run against MinIO in CI.
  ```
- **Paired PR:** Branch `feat/s3-offsite-adapter` | Title `feat(db): implement S3-compatible off-site backup adapter` | `Closes #<issue>`

### 18. Build Backup Schedule & Off-Site Storage UI
- **Issue Title:** `feat(dx): build backup schedules and S3 off-site target settings UI`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Configure backup cron schedules, retention counts, and encrypted S3 credentials in UI.
  ## Acceptance Criteria
  - [ ] Includes "Test Connection" button for S3 targets.
  ```
- **Paired PR:** Branch `feat/backup-schedule-ui` | Title `feat(dx): build backup schedule and S3 settings UI` | `Closes #<issue>`

### 19. Build Backup History & One-Click Restore UI
- **Issue Title:** `feat(dx): build backup archive browser and confirmed restore UI`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  List local and off-site backups with checksum status, size, and restore confirmation modal.
  ## Acceptance Criteria
  - [ ] Requires explicit typed confirmation before overwriting an active database.
  ```
- **Paired PR:** Branch `feat/backup-restore-ui` | Title `feat(dx): build backup archive browser and restore UI` | `Closes #<issue>`

### 20. Implement Database Snapshots
- **Issue Title:** `feat(db): implement fast on-demand database snapshots`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Create point-in-time volume/dump snapshots before risky migrations or upgrades.
  ## Acceptance Criteria
  - [ ] Snapshots tracked with parent DB and timestamp.
  ```
- **Paired PR:** Branch `feat/db-snapshots` | Title `feat(db): implement database snapshots` | `Closes #<issue>`

### 21. Implement Safe Database Cloning
- **Issue Title:** `feat(db): implement cloning a database into a new isolated instance`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Provision a new DB instance seeded from a snapshot/backup with fresh credentials.
  ## Acceptance Criteria
  - [ ] Cloned DB never mutates the source database.
  ```
- **Paired PR:** Branch `feat/db-cloning` | Title `feat(db): implement safe database cloning` | `Closes #<issue>`

### 22. Implement Scheduled Database Sleep & Wake
- **Issue Title:** `feat(db): implement scheduled database sleep and wake`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:medium`, `homelab`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Stop non-production databases during off-hours and wake them on schedule or API trigger while preserving volumes.
  ## Acceptance Criteria
  - [ ] Persistent volume data survives sleep/wake cycles intact.
  ```
- **Paired PR:** Branch `feat/db-sleep-wake-schedule` | Title `feat(db): implement scheduled database sleep and wake` | `Closes #<issue>`

### 23. Implement Idle Database Detection & Auto-Sleep
- **Issue Title:** `feat(db): detect idle dev/preview databases and auto-sleep`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:low`, `homelab`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Monitor active connection counts on non-prod DBs and put idle instances to sleep after configurable inactivity.
  ## Acceptance Criteria
  - [ ] Production databases are exempt unless explicitly opted in.
  ```
- **Paired PR:** Branch `feat/db-idle-auto-sleep` | Title `feat(db): add idle database detection and auto-sleep` | `Closes #<issue>`

### 24. Build Database Sleep/Wake & Snapshot UI
- **Issue Title:** `feat(dx): build database snapshots, clone, and sleep/wake UI`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:low`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add UI controls for snapshots, cloning, and sleep/wake schedules on database detail pages.
  ## Acceptance Criteria
  - [ ] Shows sleeping vs running state clearly.
  ```
- **Paired PR:** Branch `feat/db-lifecycle-ui` | Title `feat(dx): build DB snapshots, clone, and sleep/wake UI` | `Closes #<issue>`

### 25. Implement Ephemeral Preview Databases for PRs
- **Issue Title:** `feat(db): provision ephemeral preview databases for PR environments`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Automatically spin up isolated preview DBs (optionally seeded from a dev snapshot) when PR previews deploy.
  ## Acceptance Criteria
  - [ ] Injects isolated preview DB credentials into the preview app.
  ```
- **Paired PR:** Branch `feat/pr-preview-databases` | Title `feat(db): provision ephemeral preview databases` | `Closes #<issue>`

### 26. Implement Preview Database Auto-Cleanup
- **Issue Title:** `feat(db): destroy expired preview databases and volumes on PR close`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:medium`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Clean up preview DB containers, volumes, and credentials when the linked PR closes or TTL expires.
  ## Acceptance Criteria
  - [ ] Zero orphan preview volumes left behind.
  ```
- **Paired PR:** Branch `feat/preview-db-cleanup` | Title `feat(db): auto-clean expired preview databases` | `Closes #<issue>`

### 27. Define `DNSProvider` Interface
- **Issue Title:** `feat(infra): define DNSProvider interface for automated record sync`
- **Labels:** `type:feature`, `phase:5-databases`, `module:infra`, `priority:high`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Define `DNSProvider` (`UpsertRecord`, `DeleteRecord`, `ListRecords`) with dry-run support.
  ## Acceptance Criteria
  - [ ] Manual DNS continues to work with zero DNS providers configured.
  ```
- **Paired PR:** Branch `feat/dns-provider-interface` | Title `feat(infra): define DNSProvider interface` | `Closes #<issue>`

### 28. Implement Cloudflare DNS Provider Adapter
- **Issue Title:** `feat(infra): implement optional Cloudflare DNS record adapter`
- **Labels:** `type:feature`, `phase:5-databases`, `module:infra`, `priority:medium`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Automatically create/update A, AAAA, and CNAME records when domains are attached to apps.
  ## Acceptance Criteria
  - [ ] Mocked API tests pass in CI; respects existing unrelated records.
  ```
- **Paired PR:** Branch `feat/cloudflare-dns-adapter` | Title `feat(infra): add Cloudflare DNS provider adapter` | `Closes #<issue>`

### 29. Implement Generic Webhook / RFC2136 DNS Adapter
- **Issue Title:** `feat(infra): add RFC2136 / PowerDNS adapter for self-hosted DNS`
- **Labels:** `type:feature`, `phase:5-databases`, `module:infra`, `priority:low`, `homelab`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Support self-hosted/homelab DNS servers (PowerDNS, BIND/RFC2136) for local and private domains.
  ## Acceptance Criteria
  - [ ] Tested against local PowerDNS/BIND container in CI.
  ```
- **Paired PR:** Branch `feat/selfhosted-dns-adapter` | Title `feat(infra): add PowerDNS / RFC2136 DNS adapter` | `Closes #<issue>`

### 30. Add CLI Database & Backup Commands
- **Issue Title:** `feat(dx): add CLI db list, backup, restore, and snapshot commands`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:medium`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Expose managed DB lifecycle, on-demand backup, and restore operations via `autodeploy db`.
  ## Acceptance Criteria
  - [ ] Supports `--json` and confirmation prompts.
  ```
- **Paired PR:** Branch `feat/cli-db-commands` | Title `feat(dx): add CLI database and backup commands` | `Closes #<issue>`

### 31. Add Homelab Template: Ollama
- **Issue Title:** `feat(dx): add one-click homelab template for Ollama`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:medium`, `homelab`, `good first issue`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add Ollama template with persistent model volume, optional GPU passthrough flag, and `/api/tags` readiness check.
  ## Acceptance Criteria
  - [ ] Documents CPU-only vs GPU memory requirements.
  ```
- **Paired PR:** Branch `feat/template-ollama` | Title `feat(dx): add Ollama one-click template` | `Closes #<issue>`

### 32. Add Homelab Template: Qdrant
- **Issue Title:** `feat(dx): add one-click homelab template for Qdrant vector DB`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:medium`, `homelab`, `good first issue`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add Qdrant template with persistent storage volume and `/healthz` readiness probe.
  ## Acceptance Criteria
  - [ ] Deploys cleanly on amd64 and arm64.
  ```
- **Paired PR:** Branch `feat/template-qdrant` | Title `feat(dx): add Qdrant one-click template` | `Closes #<issue>`

### 33. Add Homelab Template: n8n
- **Issue Title:** `feat(dx): add one-click homelab template for n8n automation`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:medium`, `homelab`, `good first issue`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add n8n workflow automation template with persistent `.n8n` volume, encryption key generation, and `/healthz` probe.
  ## Acceptance Criteria
  - [ ] Encryption key auto-generated and stored in secret vault.
  ```
- **Paired PR:** Branch `feat/template-n8n` | Title `feat(dx): add n8n one-click template` | `Closes #<issue>`

### 34. Add Homelab Template: Jellyfin
- **Issue Title:** `feat(dx): add one-click homelab template for Jellyfin`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:low`, `homelab`, `good first issue`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add Jellyfin media server template with config/cache/media volumes and HTTP health probe.
  ## Acceptance Criteria
  - [ ] Documents optional hardware transcoding device mapping.
  ```
- **Paired PR:** Branch `feat/template-jellyfin` | Title `feat(dx): add Jellyfin one-click template` | `Closes #<issue>`

### 35. Add Homelab Template: Home Assistant
- **Issue Title:** `feat(dx): add one-click homelab template for Home Assistant`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:medium`, `homelab`, `good first issue`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add Home Assistant template with persistent `/config` volume and local network setup notes.
  ## Acceptance Criteria
  - [ ] Includes upgrade and backup notes.
  ```
- **Paired PR:** Branch `feat/template-home-assistant` | Title `feat(dx): add Home Assistant one-click template` | `Closes #<issue>`

### 36. Add Service Template: MongoDB
- **Issue Title:** `feat(dx): add one-click service template for MongoDB`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:low`, `good first issue`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add MongoDB template with root auth enabled, persistent volume, and `mongosh` ping health check.
  ## Acceptance Criteria
  - [ ] Tested on local Docker.
  ```
- **Paired PR:** Branch `feat/template-mongodb` | Title `feat(dx): add MongoDB one-click template` | `Closes #<issue>`

### 37. Add Service Template: RabbitMQ
- **Issue Title:** `feat(dx): add one-click service template for RabbitMQ`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:low`, `good first issue`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add RabbitMQ message broker template with generated auth credentials and management UI port option.
  ## Acceptance Criteria
  - [ ] Includes `rabbitmq-diagnostics ping` readiness probe.
  ```
- **Paired PR:** Branch `feat/template-rabbitmq` | Title `feat(dx): add RabbitMQ one-click template` | `Closes #<issue>`

### 38. Add Backup Encryption at Rest Option
- **Issue Title:** `feat(security): add optional age/AES encryption for off-site DB backups`
- **Labels:** `type:security`, `phase:5-databases`, `module:security`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Encrypt database backup archives before uploading to off-site object storage.
  ## Acceptance Criteria
  - [ ] Round-trip encrypted backup + restore test passes.
  ```
- **Paired PR:** Branch `security/encrypted-backups` | Title `feat(security): encrypt off-site database backups` | `Closes #<issue>`

### 39. Add Phase 5 Backup/Restore & S3 E2E Tests
- **Issue Title:** `test(db): add E2E tests for Postgres/MySQL/Redis backup and S3 restore`
- **Labels:** `type:chore`, `phase:5-databases`, `module:db`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Verify provisioning, backup, S3 upload to MinIO, wipe, and checksum-verified restore end-to-end.
  ## Acceptance Criteria
  - [ ] Passes reliably in CI.
  ```
- **Paired PR:** Branch `test/phase5-db-backup-e2e` | Title `test(db): add database backup and S3 restore E2E tests` | `Closes #<issue>`

### 40. Document Database Management & Backup Recovery Runbook
- **Issue Title:** `docs(ops): add database backup, restore, and disaster recovery guide`
- **Labels:** `type:docs`, `phase:5-databases`, `module:db`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Write clear operator runbooks for manual restore, S3 recovery, and sleep/wake troubleshooting.
  ## Acceptance Criteria
  - [ ] Verified against actual CLI and UI steps.
  ```
- **Paired PR:** Branch `docs/db-backup-runbook` | Title `docs(ops): add database backup and recovery runbook` | `Closes #<issue>`

### 41. Add MCP Read Tools for Managed Databases
- **Issue Title:** `feat(dx): add read-only MCP tools for database status and backup history`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:low`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Expose `list_databases` and `get_backup_status` over MCP without ever exposing DB credentials.
  ## Acceptance Criteria
  - [ ] Credentials and connection strings stripped from MCP responses.
  ```
- **Paired PR:** Branch `feat/mcp-db-readonly` | Title `feat(dx): add read-only MCP tools for databases` | `Closes #<issue>`

### 42. Implement Volume Backup & Restore Helper
- **Issue Title:** `feat(db): add tar/zstd backup and restore for arbitrary app volumes`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:medium`, `homelab`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow backing up and restoring persistent app volumes (e.g., n8n, Home Assistant, MinIO data).
  ## Acceptance Criteria
  - [ ] Supports optional container pause during snapshot for consistency.
  ```
- **Paired PR:** Branch `feat/volume-backup-restore` | Title `feat(db): add persistent volume backup and restore` | `Closes #<issue>`

### 43. Implement Storage Quota Warnings & Cleanup Prompts
- **Issue Title:** `feat(db): emit storage threshold alerts and prune suggestions`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:low`, `homelab`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Alert operators when host disk exceeds 85% and highlight reclaimable build cache or old backups.
  ## Acceptance Criteria
  - [ ] Unit tests cover threshold evaluation.
  ```
- **Paired PR:** Branch `feat/storage-quota-warnings` | Title `feat(db): add storage threshold alerts` | `Closes #<issue>`

### 44. Implement DB Credential Rotation
- **Issue Title:** `feat(security): add managed database password rotation and app env sync`
- **Labels:** `type:security`, `phase:5-databases`, `module:security`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Rotate DB passwords safely, update the secret vault, and re-sync linked application environments.
  ## Acceptance Criteria
  - [ ] Audit-logged with zero plaintext leaks.
  ```
- **Paired PR:** Branch `security/db-credential-rotation` | Title `feat(security): add DB credential rotation` | `Closes #<issue>`

### 45. Add Template Validator CI Check for Community Templates
- **Issue Title:** `ci(dx): validate all bundled service templates in GitHub Actions`
- **Labels:** `type:chore`, `phase:5-databases`, `module:dx`, `priority:medium`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Run schema and security validation across every template in `templates/` on every PR.
  ## Acceptance Criteria
  - [ ] Catches invalid YAML or unsafe mount paths before merge.
  ```
- **Paired PR:** Branch `ci/validate-service-templates` | Title `ci(dx): validate bundled service templates in CI` | `Closes #<issue>`

### 46. Add Homelab Template Contribution Guide
- **Issue Title:** `docs(community): document how to submit and test new service templates`
- **Labels:** `type:docs`, `phase:5-databases`, `module:dx`, `priority:low`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Provide a simple checklist for external contributors adding one-click templates.
  ## Acceptance Criteria
  - [ ] Linked from `CONTRIBUTING.md`.
  ```
- **Paired PR:** Branch `docs/template-contribution-guide` | Title `docs(community): add service template contribution guide` | `Closes #<issue>`

### 47. Add DB Sleep/Wake & Preview DB E2E Tests
- **Issue Title:** `test(db): add E2E tests for DB sleep/wake and PR preview DB lifecycle`
- **Labels:** `type:chore`, `phase:5-databases`, `module:db`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Verify data persists across sleep/wake and preview DBs clean up completely on PR close.
  ## Acceptance Criteria
  - [ ] Passes reliably in CI.
  ```
- **Paired PR:** Branch `test/db-sleep-preview-e2e` | Title `test(db): add sleep/wake and preview DB E2E tests` | `Closes #<issue>`

### 48. Publish Phase 5 (`v0.6.0-rc1`) Release Notes
- **Issue Title:** `chore(release): prepare v0.6.0-rc1 changelog and milestone verification`
- **Labels:** `type:chore`, `phase:5-databases`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Update `CHANGELOG.md` and verify all Phase 5 database, backup, DNS, and template criteria.
  ## Acceptance Criteria
  - [ ] All Phase 5 E2E tests pass.
  ```
- **Paired PR:** Branch `chore/release-v0-6-0-rc1` | Title `chore(release): prepare v0.6.0-rc1 changelog` | `Closes #<issue>`
