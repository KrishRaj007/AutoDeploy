# Phase 5: Database, Storage & Backup Management (18 Issue + PR Pairs)

**Milestone:** `Phase 5: Database, Storage & Backups`  
**Target Window:** May 2028 - Aug 2028  
**Goal:** Provision and manage PostgreSQL, MySQL, and Redis alongside persistent volumes, scheduled/off-site backups, snapshots, sleep/wake schedules, preview DBs, DNS automation, and homelab templates.

```mermaid
flowchart LR
    DB["Managed DBs: Postgres / MySQL / Redis"] --> Vol["Persistent Volumes"]
    DB --> Snap["Snapshots & Cloning"]
    DB --> Sleep["Idle Sleep / Wake Scheduler"]
    DB --> Backup["Scheduled Backups"] --> S3["Off-Site S3 Object Storage"]
    Backup --> Restore["Verified Restore"]
```

---

### 1. Define Managed Database Service Abstraction
- **Issue Title:** `Define DatabaseEngine interface and database inventory schema`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Create database inventory tables and a uniform `DatabaseEngine` interface (provision, start, stop, backup, restore, health).

  ## Acceptance Criteria
  - [ ] Credentials generated securely and stored in the encrypted secret vault.
  ```
- **Paired PR:** Branch `feat/db-engine-abstraction` | Title `feat(db): define DatabaseEngine interface and inventory schema` | `Closes #<issue>`

### 2. Implement PostgreSQL Provisioning & Lifecycle
- **Issue Title:** `Implement PostgreSQL container provisioning, credentials, and health checks`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:critical`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Provision isolated PostgreSQL instances with persistent volumes, generated credentials, and connection string output.

  ## Acceptance Criteria
  - [ ] Supports linking DB connection env vars directly to registered apps.
  ```
- **Paired PR:** Branch `feat/postgres-provisioning` | Title `feat(db): implement PostgreSQL provisioning and lifecycle` | `Closes #<issue>`

### 3. Implement MySQL Provisioning & Lifecycle
- **Issue Title:** `Implement MySQL container provisioning, credentials, and health checks`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:high`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Provision managed MySQL instances with persistent storage, safe defaults, and health checks.

  ## Acceptance Criteria
  - [ ] Integration tests verify provisioning and credential injection.
  ```
- **Paired PR:** Branch `feat/mysql-provisioning` | Title `feat(db): implement MySQL provisioning and lifecycle` | `Closes #<issue>`

### 4. Implement Redis Provisioning & Lifecycle
- **Issue Title:** `Implement Redis container provisioning with auth and persistence`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:high`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Provision managed Redis instances with password auth, AOF/RDB persistence options, and health checks.

  ## Acceptance Criteria
  - [ ] Memory limits (`maxmemory`) configurable per instance.
  ```
- **Paired PR:** Branch `feat/redis-provisioning` | Title `feat(db): implement Redis provisioning and lifecycle` | `Closes #<issue>`

### 5. Implement Persistent Volume Management & Storage Monitoring
- **Issue Title:** `Implement persistent volume CRUD and disk usage monitoring`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Manage named Docker/host persistent volumes, attach them to apps/DBs, and monitor storage usage.

  ## Acceptance Criteria
  - [ ] Prevents accidental deletion of volumes attached to active workloads.
  ```
- **Paired PR:** Branch `feat/persistent-volumes` | Title `feat(db): implement persistent volume management and monitoring` | `Closes #<issue>`

### 6. Build Database & Volume Management UI
- **Issue Title:** `Build database provisioning, connection details, and volume UI`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add dashboard screens to provision Postgres/MySQL/Redis, copy masked connection strings, and manage volumes.

  ## Acceptance Criteria
  - [ ] Connection passwords masked by default with copy-to-clipboard action.
  ```
- **Paired PR:** Branch `feat/database-ui` | Title `feat(dx): build database and persistent volume management UI` | `Closes #<issue>`

### 7. Implement On-Demand Database Backup Engine
- **Issue Title:** `Implement consistent backup dump engine for Postgres, MySQL, and Redis`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:critical`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Create compressed, checksummed backups (`pg_dump`, `mysqldump`, RDB snapshot) with metadata tracking.

  ## Acceptance Criteria
  - [ ] Backups record size, SHA-256 checksum, and duration.
  ```
- **Paired PR:** Branch `feat/db-backup-engine` | Title `feat(db): implement database backup dump engine` | `Closes #<issue>`

### 8. Implement Database Restoration Engine
- **Issue Title:** `Implement database restoration from local or remote backup`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:critical`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Restore databases from verified backup archives into the target or a newly provisioned instance.

  ## Acceptance Criteria
  - [ ] Checksum verified before restoration; integration test verifies round-trip data integrity.
  ```
- **Paired PR:** Branch `feat/db-restore-engine` | Title `feat(db): implement checksum-verified database restoration` | `Closes #<issue>`

### 9. Implement Scheduled Backups & Retention Policies
- **Issue Title:** `Add cron-based backup scheduler and retention pruning`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Schedule automated backups per database with configurable daily/weekly/count retention pruning.

  ## Acceptance Criteria
  - [ ] Failed backups trigger status alerts and audit logs.
  ```
- **Paired PR:** Branch `feat/backup-scheduler-retention` | Title `feat(db): add scheduled backups and retention pruning` | `Closes #<issue>`

### 10. Implement S3-Compatible Off-Site Object Storage Backups
- **Issue Title:** `Add S3-compatible object storage adapter for off-site backups`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:high`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Upload and restore encrypted/compressed backups to S3-compatible storage (AWS S3, Cloudflare R2, MinIO, Backblaze B2).

  ## Acceptance Criteria
  - [ ] Credentials encrypted at rest; tested against MinIO in CI.
  ```
- **Paired PR:** Branch `feat/s3-offsite-backups` | Title `feat(db): add S3-compatible off-site backup storage` | `Closes #<issue>`

### 11. Build Backup & Restore Management UI
- **Issue Title:** `Build backup schedule, snapshot list, and one-click restore UI`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add UI to configure backup schedules, view backup status/sizes, trigger manual backups, and restore.

  ## Acceptance Criteria
  - [ ] Destructive overwrite restores require explicit confirmation.
  ```
- **Paired PR:** Branch `feat/backup-restore-ui` | Title `feat(dx): build backup schedule and restore UI` | `Closes #<issue>`

### 12. Implement Database Snapshots & Safe Cloning
- **Issue Title:** `Implement database snapshots and cloning into new instances`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Allow taking point-in-time snapshots and cloning an existing database into a new isolated instance for staging/testing.

  ## Acceptance Criteria
  - [ ] Cloned instance receives fresh credentials and never mutates the source DB.
  ```
- **Paired PR:** Branch `feat/db-snapshots-cloning` | Title `feat(db): implement database snapshots and cloning` | `Closes #<issue>`

### 13. Implement Automated Database Sleep & Wake Scheduling
- **Issue Title:** `Implement idle database detection and scheduled sleep/wake`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:medium`, `homelab`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Put non-production/dev databases to sleep on schedule or idle timeout to save RAM/CPU on homelab and small VPS nodes, waking on demand.

  ## Acceptance Criteria
  - [ ] Persistent volume data remains intact across sleep/wake cycles.
  ```
- **Paired PR:** Branch `feat/db-sleep-wake` | Title `feat(db): add automated database sleep and wake scheduling` | `Closes #<issue>`

### 14. Implement Preview Databases for PR Environments
- **Issue Title:** `Provision ephemeral preview databases for PR environments with auto-cleanup`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:medium`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Automatically provision isolated preview databases when PR preview environments spin up and destroy them when the PR closes.

  ## Acceptance Criteria
  - [ ] Preview DB teardown removes temporary volumes cleanly.
  ```
- **Paired PR:** Branch `feat/preview-databases` | Title `feat(db): add ephemeral preview databases with auto-cleanup` | `Closes #<issue>`

### 15. Define DNS Provider Adapter & Implement First DNS Integration
- **Issue Title:** `Implement DNSProvider interface and automated DNS record sync`
- **Labels:** `type:feature`, `phase:5-databases`, `module:infra`, `priority:high`, `gsoc-candidate`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add automated A/AAAA/CNAME record management behind a `DNSProvider` interface (e.g., Cloudflare DNS / PowerDNS).

  ## Acceptance Criteria
  - [ ] DNS provider remains optional; manual DNS continues to work without credentials.
  ```
- **Paired PR:** Branch `feat/dns-provider-automation` | Title `feat(infra): implement DNSProvider interface and record automation` | `Closes #<issue>`

### 16. Add Homelab AI & Automation Templates (Ollama, Qdrant, n8n)
- **Issue Title:** `Add one-click homelab templates for Ollama, Qdrant, and n8n`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:medium`, `homelab`, `good first issue`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add tested templates for `Ollama`, `Qdrant`, and `n8n` with persistent volumes, health checks, and GPU/memory notes.

  ## Acceptance Criteria
  - [ ] Documented min RAM/disk requirements per template.
  ```
- **Paired PR:** Branch `feat/homelab-ai-templates` | Title `feat(dx): add Ollama, Qdrant, and n8n homelab templates` | `Closes #<issue>`

### 17. Add Homelab Media & Smart Home Templates (Jellyfin, Home Assistant)
- **Issue Title:** `Add one-click homelab templates for Jellyfin and Home Assistant`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:medium`, `homelab`, `good first issue`, `help wanted`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add templates for `Jellyfin` and `Home Assistant` with volume mapping, local network notes, and safe defaults.

  ## Acceptance Criteria
  - [ ] Tested on local Linux / mini PC hardware.
  ```
- **Paired PR:** Branch `feat/homelab-media-home-templates` | Title `feat(dx): add Jellyfin and Home Assistant templates` | `Closes #<issue>`

### 18. Add Additional Data Service Templates (MongoDB, RabbitMQ)
- **Issue Title:** `Add one-click service templates for MongoDB and RabbitMQ`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:low`, `good first issue`, `dco-required`
- **Issue Body:**
  ```markdown
  ## Summary
  Add validated templates for MongoDB and RabbitMQ with auth enabled by default and persistent storage.

  ## Acceptance Criteria
  - [ ] Health checks and upgrade guidance included.
  ```
- **Paired PR:** Branch `feat/mongo-rabbitmq-templates` | Title `feat(dx): add MongoDB and RabbitMQ service templates` | `Closes #<issue>`
