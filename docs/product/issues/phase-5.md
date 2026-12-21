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

**Roadmap Reference:** `Phase 5 - Item 1` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(db): add managed_databases schema and DatabaseEngine interface`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `5 Story Points`
- **Component:** `internal/store/`

**Architecture Flow:**
```mermaid
flowchart LR
    Service["Domain Service"] --> Target["internal/store/"]
    Target --> Engine["SQLite WAL / PostgreSQL / Backup"]
    Engine -->|"Verified State"| Store["Persistent Volume / S3"]
```

- **Problem Statement:**
  Define DB inventory tables and uniform `DatabaseEngine` contract (`Provision`, `Start`, `Stop`, `Backup`, `Restore`, `Health`). Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Dual-DB migrations pass on SQLite and PostgreSQL.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/managed-db-interface` -> `main`
- **PR Title:** `feat(db): define DatabaseEngine interface and schema`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(db): add managed_databases schema and DatabaseEngine interface` under `internal/store/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 2. Implement PostgreSQL Container Provisioner

**Roadmap Reference:** `Phase 5 - Item 2` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(db): implement PostgreSQL provisioning, credentials, and health checks`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `5 Story Points`
- **Component:** `internal/store/`

**Architecture Flow:**
```mermaid
flowchart LR
    Service["Domain Service"] --> Target["internal/store/"]
    Target --> Engine["SQLite WAL / PostgreSQL / Backup"]
    Engine -->|"Verified State"| Store["Persistent Volume / S3"]
```

- **Problem Statement:**
  Provision PostgreSQL instances with persistent volumes, generated credentials in secret vault, and `pg_isready` checks. Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Integration tests verify provisioning and connection.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/postgres-provisioner` -> `main`
- **PR Title:** `feat(db): implement PostgreSQL provisioner`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(db): implement PostgreSQL provisioning, credentials, and health checks` under `internal/store/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 3. Implement MySQL Container Provisioner

**Roadmap Reference:** `Phase 5 - Item 3` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(db): implement MySQL provisioning, credentials, and health checks`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:high`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `3 Story Points`
- **Component:** `internal/store/`

**Architecture Flow:**
```mermaid
flowchart LR
    Service["Domain Service"] --> Target["internal/store/"]
    Target --> Engine["SQLite WAL / PostgreSQL / Backup"]
    Engine -->|"Verified State"| Store["Persistent Volume / S3"]
```

- **Problem Statement:**
  Provision MySQL instances with persistent storage, generated credentials, and `mysqladmin ping` health checks. Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Integration tests pass against Docker.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/mysql-provisioner` -> `main`
- **PR Title:** `feat(db): implement MySQL provisioner`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(db): implement MySQL provisioning, credentials, and health checks` under `internal/store/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 4. Implement Redis Container Provisioner

**Roadmap Reference:** `Phase 5 - Item 4` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(db): implement Redis provisioning with auth and memory bounds`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:high`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `3 Story Points`
- **Component:** `internal/store/`

**Architecture Flow:**
```mermaid
flowchart LR
    Service["Domain Service"] --> Target["internal/store/"]
    Target --> Engine["SQLite WAL / PostgreSQL / Backup"]
    Engine -->|"Verified State"| Store["Persistent Volume / S3"]
```

- **Problem Statement:**
  Provision Redis instances with `requirepass`, AOF/RDB persistence options, and `maxmemory` limits. Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Integration tests verify auth enforcement.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/redis-provisioner` -> `main`
- **PR Title:** `feat(db): implement Redis provisioner`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(db): implement Redis provisioning with auth and memory bounds` under `internal/store/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 5. Implement DB-to-App Connection String Linking

**Roadmap Reference:** `Phase 5 - Item 5` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(db): link managed database credentials to app environments`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `3 Story Points`
- **Component:** `internal/store/`

**Architecture Flow:**
```mermaid
flowchart LR
    Service["Domain Service"] --> Target["internal/store/"]
    Target --> Engine["SQLite WAL / PostgreSQL / Backup"]
    Engine -->|"Verified State"| Store["Persistent Volume / S3"]
```

- **Problem Statement:**
  Inject `DATABASE_URL` / `REDIS_URL` into linked application environments securely via the secret vault. Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Connection strings remain masked in logs and API responses.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/db-app-linking` -> `main`
- **PR Title:** `feat(db): link managed DB credentials to apps`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(db): link managed database credentials to app environments` under `internal/store/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 6. Implement Persistent Volume CRUD

**Roadmap Reference:** `Phase 5 - Item 6` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(db): implement persistent volume creation, attach, and safe delete`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `3 Story Points`
- **Component:** `internal/store/`

**Architecture Flow:**
```mermaid
flowchart LR
    Service["Domain Service"] --> Target["internal/store/"]
    Target --> Engine["SQLite WAL / PostgreSQL / Backup"]
    Engine -->|"Verified State"| Store["Persistent Volume / S3"]
```

- **Problem Statement:**
  Manage Docker/host persistent volumes with active-workload deletion protection. Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Refuses deleting volumes attached to running apps or DBs.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/persistent-volume-crud` -> `main`
- **PR Title:** `feat(db): implement persistent volume CRUD`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(db): implement persistent volume creation, attach, and safe delete` under `internal/store/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 7. Implement Volume & Storage Usage Monitoring

**Roadmap Reference:** `Phase 5 - Item 7` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(db): monitor persistent volume disk usage and capacity alerts`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:medium`, `homelab`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `3 Story Points`
- **Component:** `internal/store/`

**Architecture Flow:**
```mermaid
flowchart LR
    Service["Domain Service"] --> Target["internal/store/"]
    Target --> Engine["SQLite WAL / PostgreSQL / Backup"]
    Engine -->|"Verified State"| Store["Persistent Volume / S3"]
```

- **Problem Statement:**
  Report per-volume disk consumption and warn when storage nears host capacity. Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Exposed in `/api/v1/volumes` and dashboard.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/volume-storage-monitoring` -> `main`
- **PR Title:** `feat(db): add volume storage usage monitoring`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(db): monitor persistent volume disk usage and capacity alerts` under `internal/store/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 8. Build Managed Databases List & Provisioning UI

**Roadmap Reference:** `Phase 5 - Item 8` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(dx): build database provisioning and inventory UI`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `3 Story Points`
- **Component:** `web/src/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["web/src/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Allow users to provision PostgreSQL, MySQL, or Redis, pick versions/limits, and view status. Without a dedicated, well-bounded implementation in `web/src/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `web/src/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Shows clear resource footprint defaults.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/database-provision-ui` -> `main`
- **PR Title:** `feat(dx): build database provisioning UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): build database provisioning and inventory UI` under `web/src/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 9. Build Database Connection Details & App Linking UI

**Roadmap Reference:** `Phase 5 - Item 9` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(dx): build masked DB credentials viewer and app-link UI`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:medium`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `2 Story Points`
- **Component:** `web/src/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["web/src/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Display masked connection strings, copy-to-clipboard actions, and one-click app linking. Without a dedicated, well-bounded implementation in `web/src/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `web/src/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Passwords remain hidden unless explicitly revealed by Admin/Operator.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/database-connect-ui` -> `main`
- **PR Title:** `feat(dx): build DB connection details and linking UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): build masked DB credentials viewer and app-link UI` under `web/src/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 10. Build Persistent Volumes Management UI

**Roadmap Reference:** `Phase 5 - Item 10` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(dx): build persistent volumes and storage usage UI`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:medium`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `2 Story Points`
- **Component:** `web/src/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["web/src/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Show attached workloads, mount paths, and disk usage bars for all volumes. Without a dedicated, well-bounded implementation in `web/src/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `web/src/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Prevents accidental deletion with attachment warnings.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/volumes-ui` -> `main`
- **PR Title:** `feat(dx): build persistent volumes UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): build persistent volumes and storage usage UI` under `web/src/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 11. Implement Backup Metadata Schema & Local Store

**Roadmap Reference:** `Phase 5 - Item 11` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(db): add database_backups schema and local archive storage`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:critical`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `5 Story Points`
- **Component:** `internal/store/`

**Architecture Flow:**
```mermaid
flowchart LR
    Service["Domain Service"] --> Target["internal/store/"]
    Target --> Engine["SQLite WAL / PostgreSQL / Backup"]
    Engine -->|"Verified State"| Store["Persistent Volume / S3"]
```

- **Problem Statement:**
  Track backup archives, SHA-256 checksums, byte size, status, and retention metadata. Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Dual-DB migrations pass.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/backup-metadata-schema` -> `main`
- **PR Title:** `feat(db): add backup metadata schema and local store`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(db): add database_backups schema and local archive storage` under `internal/store/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 12. Implement PostgreSQL Backup (`pg_dump`) & Restore

**Roadmap Reference:** `Phase 5 - Item 12` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(db): implement PostgreSQL compressed backup and verified restore`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:critical`, `gsoc-candidate`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `5 Story Points`
- **Component:** `internal/store/`

**Architecture Flow:**
```mermaid
flowchart LR
    Service["Domain Service"] --> Target["internal/store/"]
    Target --> Engine["SQLite WAL / PostgreSQL / Backup"]
    Engine -->|"Verified State"| Store["Persistent Volume / S3"]
```

- **Problem Statement:**
  Run `pg_dump` with zstd/gzip compression, SHA-256 verification, and `pg_restore` / `psql` restoration. Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Round-trip test inserts rows, backs up, wipes, restores, and verifies rows match.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/postgres-backup-restore` -> `main`
- **PR Title:** `feat(db): implement PostgreSQL backup and restore`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(db): implement PostgreSQL compressed backup and verified restore` under `internal/store/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 13. Implement MySQL Backup (`mysqldump`) & Restore

**Roadmap Reference:** `Phase 5 - Item 13` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(db): implement MySQL backup and checksum-verified restore`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:high`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `3 Story Points`
- **Component:** `internal/store/`

**Architecture Flow:**
```mermaid
flowchart LR
    Service["Domain Service"] --> Target["internal/store/"]
    Target --> Engine["SQLite WAL / PostgreSQL / Backup"]
    Engine -->|"Verified State"| Store["Persistent Volume / S3"]
```

- **Problem Statement:**
  Run single-transaction `mysqldump` backups with compression and verified restore. Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Round-trip data integrity test passes.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/mysql-backup-restore` -> `main`
- **PR Title:** `feat(db): implement MySQL backup and restore`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(db): implement MySQL backup and checksum-verified restore` under `internal/store/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 14. Implement Redis RDB/AOF Snapshot Backup & Restore

**Roadmap Reference:** `Phase 5 - Item 14` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(db): implement Redis snapshot backup and restore`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `3 Story Points`
- **Component:** `internal/store/`

**Architecture Flow:**
```mermaid
flowchart LR
    Service["Domain Service"] --> Target["internal/store/"]
    Target --> Engine["SQLite WAL / PostgreSQL / Backup"]
    Engine -->|"Verified State"| Store["Persistent Volume / S3"]
```

- **Problem Statement:**
  Trigger `BGSAVE`, archive RDB/AOF files with checksums, and restore cleanly. Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Integration test verifies key persistence after restore.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/redis-backup-restore` -> `main`
- **PR Title:** `feat(db): implement Redis backup and restore`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(db): implement Redis snapshot backup and restore` under `internal/store/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 15. Implement Cron Backup Scheduler & Retention Pruning

**Roadmap Reference:** `Phase 5 - Item 15` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(db): add cron-based backup scheduler and retention policy pruning`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `3 Story Points`
- **Component:** `internal/store/`

**Architecture Flow:**
```mermaid
flowchart LR
    Service["Domain Service"] --> Target["internal/store/"]
    Target --> Engine["SQLite WAL / PostgreSQL / Backup"]
    Engine -->|"Verified State"| Store["Persistent Volume / S3"]
```

- **Problem Statement:**
  Schedule recurring backups per database and prune expired archives by count/age. Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Failed backups log audit events and surface status warnings.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/backup-scheduler-pruning` -> `main`
- **PR Title:** `feat(db): add scheduled backups and retention pruning`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(db): add cron-based backup scheduler and retention policy pruning` under `internal/store/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 16. Define `ObjectStorageProvider` Interface

**Roadmap Reference:** `Phase 5 - Item 16` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(db): define ObjectStorageProvider interface for off-site backups`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `3 Story Points`
- **Component:** `internal/store/`

**Architecture Flow:**
```mermaid
flowchart LR
    Service["Domain Service"] --> Target["internal/store/"]
    Target --> Engine["SQLite WAL / PostgreSQL / Backup"]
    Engine -->|"Verified State"| Store["Persistent Volume / S3"]
```

- **Problem Statement:**
  Define `Put`, `Get`, `Delete`, and `List` interfaces for off-site backup targets. Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Includes mock test double.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/object-storage-interface` -> `main`
- **PR Title:** `feat(db): define ObjectStorageProvider interface`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(db): define ObjectStorageProvider interface for off-site backups` under `internal/store/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 17. Implement S3-Compatible Off-Site Backup Adapter

**Roadmap Reference:** `Phase 5 - Item 17` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(db): implement S3-compatible off-site backup upload and download`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:high`, `gsoc-candidate`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `3 Story Points`
- **Component:** `internal/store/`

**Architecture Flow:**
```mermaid
flowchart LR
    Service["Domain Service"] --> Target["internal/store/"]
    Target --> Engine["SQLite WAL / PostgreSQL / Backup"]
    Engine -->|"Verified State"| Store["Persistent Volume / S3"]
```

- **Problem Statement:**
  Support AWS S3, Cloudflare R2, MinIO, and Backblaze B2 with optional client-side encryption. Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Integration tests run against MinIO in CI.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/s3-offsite-adapter` -> `main`
- **PR Title:** `feat(db): implement S3-compatible off-site backup adapter`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(db): implement S3-compatible off-site backup upload and download` under `internal/store/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 18. Build Backup Schedule & Off-Site Storage UI

**Roadmap Reference:** `Phase 5 - Item 18` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(dx): build backup schedules and S3 off-site target settings UI`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `3 Story Points`
- **Component:** `web/src/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["web/src/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Configure backup cron schedules, retention counts, and encrypted S3 credentials in UI. Without a dedicated, well-bounded implementation in `web/src/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `web/src/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Includes "Test Connection" button for S3 targets.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/backup-schedule-ui` -> `main`
- **PR Title:** `feat(dx): build backup schedule and S3 settings UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): build backup schedules and S3 off-site target settings UI` under `web/src/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 19. Build Backup History & One-Click Restore UI

**Roadmap Reference:** `Phase 5 - Item 19` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(dx): build backup archive browser and confirmed restore UI`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `3 Story Points`
- **Component:** `web/src/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["web/src/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  List local and off-site backups with checksum status, size, and restore confirmation modal. Without a dedicated, well-bounded implementation in `web/src/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `web/src/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Requires explicit typed confirmation before overwriting an active database.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/backup-restore-ui` -> `main`
- **PR Title:** `feat(dx): build backup archive browser and restore UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): build backup archive browser and confirmed restore UI` under `web/src/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 20. Implement Database Snapshots

**Roadmap Reference:** `Phase 5 - Item 20` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(db): implement fast on-demand database snapshots`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `3 Story Points`
- **Component:** `internal/store/`

**Architecture Flow:**
```mermaid
flowchart LR
    Service["Domain Service"] --> Target["internal/store/"]
    Target --> Engine["SQLite WAL / PostgreSQL / Backup"]
    Engine -->|"Verified State"| Store["Persistent Volume / S3"]
```

- **Problem Statement:**
  Create point-in-time volume/dump snapshots before risky migrations or upgrades. Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Snapshots tracked with parent DB and timestamp.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/db-snapshots` -> `main`
- **PR Title:** `feat(db): implement database snapshots`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(db): implement fast on-demand database snapshots` under `internal/store/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 21. Implement Safe Database Cloning

**Roadmap Reference:** `Phase 5 - Item 21` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(db): implement cloning a database into a new isolated instance`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `3 Story Points`
- **Component:** `internal/store/`

**Architecture Flow:**
```mermaid
flowchart LR
    Service["Domain Service"] --> Target["internal/store/"]
    Target --> Engine["SQLite WAL / PostgreSQL / Backup"]
    Engine -->|"Verified State"| Store["Persistent Volume / S3"]
```

- **Problem Statement:**
  Provision a new DB instance seeded from a snapshot/backup with fresh credentials. Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Cloned DB never mutates the source database.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/db-cloning` -> `main`
- **PR Title:** `feat(db): implement safe database cloning`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(db): implement cloning a database into a new isolated instance` under `internal/store/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 22. Implement Scheduled Database Sleep & Wake

**Roadmap Reference:** `Phase 5 - Item 22` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(db): implement scheduled database sleep and wake`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:medium`, `homelab`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `3 Story Points`
- **Component:** `internal/store/`

**Architecture Flow:**
```mermaid
flowchart LR
    Service["Domain Service"] --> Target["internal/store/"]
    Target --> Engine["SQLite WAL / PostgreSQL / Backup"]
    Engine -->|"Verified State"| Store["Persistent Volume / S3"]
```

- **Problem Statement:**
  Stop non-production databases during off-hours and wake them on schedule or API trigger while preserving volumes. Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Persistent volume data survives sleep/wake cycles intact.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/db-sleep-wake-schedule` -> `main`
- **PR Title:** `feat(db): implement scheduled database sleep and wake`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(db): implement scheduled database sleep and wake` under `internal/store/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 23. Implement Idle Database Detection & Auto-Sleep

**Roadmap Reference:** `Phase 5 - Item 23` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(db): detect idle dev/preview databases and auto-sleep`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:low`, `homelab`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `2 Story Points`
- **Component:** `internal/store/`

**Architecture Flow:**
```mermaid
flowchart LR
    Service["Domain Service"] --> Target["internal/store/"]
    Target --> Engine["SQLite WAL / PostgreSQL / Backup"]
    Engine -->|"Verified State"| Store["Persistent Volume / S3"]
```

- **Problem Statement:**
  Monitor active connection counts on non-prod DBs and put idle instances to sleep after configurable inactivity. Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Production databases are exempt unless explicitly opted in.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/db-idle-auto-sleep` -> `main`
- **PR Title:** `feat(db): add idle database detection and auto-sleep`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(db): detect idle dev/preview databases and auto-sleep` under `internal/store/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 24. Build Database Sleep/Wake & Snapshot UI

**Roadmap Reference:** `Phase 5 - Item 24` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(dx): build database snapshots, clone, and sleep/wake UI`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:low`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `2 Story Points`
- **Component:** `web/src/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["web/src/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Add UI controls for snapshots, cloning, and sleep/wake schedules on database detail pages. Without a dedicated, well-bounded implementation in `web/src/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `web/src/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Shows sleeping vs running state clearly.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/db-lifecycle-ui` -> `main`
- **PR Title:** `feat(dx): build DB snapshots, clone, and sleep/wake UI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): build database snapshots, clone, and sleep/wake UI` under `web/src/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 25. Implement Ephemeral Preview Databases for PRs

**Roadmap Reference:** `Phase 5 - Item 25` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(db): provision ephemeral preview databases for PR environments`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `3 Story Points`
- **Component:** `internal/store/`

**Architecture Flow:**
```mermaid
flowchart LR
    Service["Domain Service"] --> Target["internal/store/"]
    Target --> Engine["SQLite WAL / PostgreSQL / Backup"]
    Engine -->|"Verified State"| Store["Persistent Volume / S3"]
```

- **Problem Statement:**
  Automatically spin up isolated preview DBs (optionally seeded from a dev snapshot) when PR previews deploy. Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Injects isolated preview DB credentials into the preview app.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/pr-preview-databases` -> `main`
- **PR Title:** `feat(db): provision ephemeral preview databases`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(db): provision ephemeral preview databases for PR environments` under `internal/store/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 26. Implement Preview Database Auto-Cleanup

**Roadmap Reference:** `Phase 5 - Item 26` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(db): destroy expired preview databases and volumes on PR close`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:medium`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `2 Story Points`
- **Component:** `internal/store/`

**Architecture Flow:**
```mermaid
flowchart LR
    Service["Domain Service"] --> Target["internal/store/"]
    Target --> Engine["SQLite WAL / PostgreSQL / Backup"]
    Engine -->|"Verified State"| Store["Persistent Volume / S3"]
```

- **Problem Statement:**
  Clean up preview DB containers, volumes, and credentials when the linked PR closes or TTL expires. Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Zero orphan preview volumes left behind.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/preview-db-cleanup` -> `main`
- **PR Title:** `feat(db): auto-clean expired preview databases`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(db): destroy expired preview databases and volumes on PR close` under `internal/store/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 27. Define `DNSProvider` Interface

**Roadmap Reference:** `Phase 5 - Item 27` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(infra): define DNSProvider interface for automated record sync`
- **Labels:** `type:feature`, `phase:5-databases`, `module:infra`, `priority:high`, `gsoc-candidate`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `3 Story Points`
- **Component:** `internal/infra/`

**Architecture Flow:**
```mermaid
flowchart LR
    Control["Control Plane"] --> Target["internal/infra/"]
    Target --> Channel["SSH / mTLS Agent / Provider API"]
    Channel -->|"Health & Routing"| Host["Target Infrastructure"]
```

- **Problem Statement:**
  Define `DNSProvider` (`UpsertRecord`, `DeleteRecord`, `ListRecords`) with dry-run support. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Manual DNS continues to work with zero DNS providers configured.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/dns-provider-interface` -> `main`
- **PR Title:** `feat(infra): define DNSProvider interface`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): define DNSProvider interface for automated record sync` under `internal/infra/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 28. Implement Cloudflare DNS Provider Adapter

**Roadmap Reference:** `Phase 5 - Item 28` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(infra): implement optional Cloudflare DNS record adapter`
- **Labels:** `type:feature`, `phase:5-databases`, `module:infra`, `priority:medium`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `3 Story Points`
- **Component:** `internal/infra/`

**Architecture Flow:**
```mermaid
flowchart LR
    Control["Control Plane"] --> Target["internal/infra/"]
    Target --> Channel["SSH / mTLS Agent / Provider API"]
    Channel -->|"Health & Routing"| Host["Target Infrastructure"]
```

- **Problem Statement:**
  Automatically create/update A, AAAA, and CNAME records when domains are attached to apps. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Mocked API tests pass in CI; respects existing unrelated records.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/cloudflare-dns-adapter` -> `main`
- **PR Title:** `feat(infra): add Cloudflare DNS provider adapter`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): implement optional Cloudflare DNS record adapter` under `internal/infra/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 29. Implement Generic Webhook / RFC2136 DNS Adapter

**Roadmap Reference:** `Phase 5 - Item 29` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(infra): add RFC2136 / PowerDNS adapter for self-hosted DNS`
- **Labels:** `type:feature`, `phase:5-databases`, `module:infra`, `priority:low`, `homelab`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `2 Story Points`
- **Component:** `internal/infra/`

**Architecture Flow:**
```mermaid
flowchart LR
    Control["Control Plane"] --> Target["internal/infra/"]
    Target --> Channel["SSH / mTLS Agent / Provider API"]
    Channel -->|"Health & Routing"| Host["Target Infrastructure"]
```

- **Problem Statement:**
  Support self-hosted/homelab DNS servers (PowerDNS, BIND/RFC2136) for local and private domains. Without a dedicated, well-bounded implementation in `internal/infra/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/infra/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Tested against local PowerDNS/BIND container in CI.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/selfhosted-dns-adapter` -> `main`
- **PR Title:** `feat(infra): add PowerDNS / RFC2136 DNS adapter`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(infra): add RFC2136 / PowerDNS adapter for self-hosted DNS` under `internal/infra/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 30. Add CLI Database & Backup Commands

**Roadmap Reference:** `Phase 5 - Item 30` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(dx): add CLI db list, backup, restore, and snapshot commands`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:medium`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `3 Story Points`
- **Component:** `cmd/autodeploy-cli/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["cmd/autodeploy-cli/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Expose managed DB lifecycle, on-demand backup, and restore operations via `autodeploy db`. Without a dedicated, well-bounded implementation in `cmd/autodeploy-cli/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `cmd/autodeploy-cli/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Supports `--json` and confirmation prompts.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/cli-db-commands` -> `main`
- **PR Title:** `feat(dx): add CLI database and backup commands`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): add CLI db list, backup, restore, and snapshot commands` under `cmd/autodeploy-cli/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 31. Add Homelab Template: Ollama

**Roadmap Reference:** `Phase 5 - Item 31` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(dx): add one-click homelab template for Ollama`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:medium`, `homelab`, `good first issue`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `2 Story Points`
- **Component:** `cmd/autodeploy-cli/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["cmd/autodeploy-cli/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Add Ollama template with persistent model volume, optional GPU passthrough flag, and `/api/tags` readiness check. Without a dedicated, well-bounded implementation in `cmd/autodeploy-cli/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `cmd/autodeploy-cli/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Documents CPU-only vs GPU memory requirements.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/template-ollama` -> `main`
- **PR Title:** `feat(dx): add Ollama one-click template`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): add one-click homelab template for Ollama` under `cmd/autodeploy-cli/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 32. Add Homelab Template: Qdrant

**Roadmap Reference:** `Phase 5 - Item 32` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(dx): add one-click homelab template for Qdrant vector DB`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:medium`, `homelab`, `good first issue`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `2 Story Points`
- **Component:** `cmd/autodeploy-cli/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["cmd/autodeploy-cli/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Add Qdrant template with persistent storage volume and `/healthz` readiness probe. Without a dedicated, well-bounded implementation in `cmd/autodeploy-cli/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `cmd/autodeploy-cli/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Deploys cleanly on amd64 and arm64.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/template-qdrant` -> `main`
- **PR Title:** `feat(dx): add Qdrant one-click template`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): add one-click homelab template for Qdrant vector DB` under `cmd/autodeploy-cli/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 33. Add Homelab Template: n8n

**Roadmap Reference:** `Phase 5 - Item 33` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(dx): add one-click homelab template for n8n automation`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:medium`, `homelab`, `good first issue`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `2 Story Points`
- **Component:** `cmd/autodeploy-cli/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["cmd/autodeploy-cli/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Add n8n workflow automation template with persistent `.n8n` volume, encryption key generation, and `/healthz` probe. Without a dedicated, well-bounded implementation in `cmd/autodeploy-cli/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `cmd/autodeploy-cli/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Encryption key auto-generated and stored in secret vault.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/template-n8n` -> `main`
- **PR Title:** `feat(dx): add n8n one-click template`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): add one-click homelab template for n8n automation` under `cmd/autodeploy-cli/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 34. Add Homelab Template: Jellyfin

**Roadmap Reference:** `Phase 5 - Item 34` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(dx): add one-click homelab template for Jellyfin`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:low`, `homelab`, `good first issue`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `2 Story Points`
- **Component:** `cmd/autodeploy-cli/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["cmd/autodeploy-cli/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Add Jellyfin media server template with config/cache/media volumes and HTTP health probe. Without a dedicated, well-bounded implementation in `cmd/autodeploy-cli/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `cmd/autodeploy-cli/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Documents optional hardware transcoding device mapping.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/template-jellyfin` -> `main`
- **PR Title:** `feat(dx): add Jellyfin one-click template`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): add one-click homelab template for Jellyfin` under `cmd/autodeploy-cli/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 35. Add Homelab Template: Home Assistant

**Roadmap Reference:** `Phase 5 - Item 35` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(dx): add one-click homelab template for Home Assistant`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:medium`, `homelab`, `good first issue`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `2 Story Points`
- **Component:** `cmd/autodeploy-cli/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["cmd/autodeploy-cli/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Add Home Assistant template with persistent `/config` volume and local network setup notes. Without a dedicated, well-bounded implementation in `cmd/autodeploy-cli/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `cmd/autodeploy-cli/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Includes upgrade and backup notes.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/template-home-assistant` -> `main`
- **PR Title:** `feat(dx): add Home Assistant one-click template`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): add one-click homelab template for Home Assistant` under `cmd/autodeploy-cli/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 36. Add Service Template: MongoDB

**Roadmap Reference:** `Phase 5 - Item 36` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(dx): add one-click service template for MongoDB`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:low`, `good first issue`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `2 Story Points`
- **Component:** `cmd/autodeploy-cli/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["cmd/autodeploy-cli/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Add MongoDB template with root auth enabled, persistent volume, and `mongosh` ping health check. Without a dedicated, well-bounded implementation in `cmd/autodeploy-cli/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `cmd/autodeploy-cli/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Tested on local Docker.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/template-mongodb` -> `main`
- **PR Title:** `feat(dx): add MongoDB one-click template`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): add one-click service template for MongoDB` under `cmd/autodeploy-cli/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 37. Add Service Template: RabbitMQ

**Roadmap Reference:** `Phase 5 - Item 37` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(dx): add one-click service template for RabbitMQ`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:low`, `good first issue`, `help wanted`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `2 Story Points`
- **Component:** `cmd/autodeploy-cli/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["cmd/autodeploy-cli/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Add RabbitMQ message broker template with generated auth credentials and management UI port option. Without a dedicated, well-bounded implementation in `cmd/autodeploy-cli/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `cmd/autodeploy-cli/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Includes `rabbitmq-diagnostics ping` readiness probe.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/template-rabbitmq` -> `main`
- **PR Title:** `feat(dx): add RabbitMQ one-click template`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): add one-click service template for RabbitMQ` under `cmd/autodeploy-cli/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 38. Add Backup Encryption at Rest Option

**Roadmap Reference:** `Phase 5 - Item 38` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(security): add optional age/AES encryption for off-site DB backups`
- **Labels:** `type:security`, `phase:5-databases`, `module:security`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `3 Story Points`
- **Component:** `internal/security/`

**Architecture Flow:**
```mermaid
flowchart LR
    Actor["User / Agent / Token"] --> Target["internal/security/"]
    Target --> Guard["RBAC / Vault / Redaction"]
    Guard -->|"Authorized & Audited"| Audit["audit_events"]
```

- **Problem Statement:**
  Encrypt database backup archives before uploading to off-site object storage. Without a dedicated, well-bounded implementation in `internal/security/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/security/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Round-trip encrypted backup + restore test passes.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `security/encrypted-backups` -> `main`
- **PR Title:** `feat(security): encrypt off-site database backups`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(security): add optional age/AES encryption for off-site DB backups` under `internal/security/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 39. Add Phase 5 Backup/Restore & S3 E2E Tests

**Roadmap Reference:** `Phase 5 - Item 39` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `test(db): add E2E tests for Postgres/MySQL/Redis backup and S3 restore`
- **Labels:** `type:chore`, `phase:5-databases`, `module:db`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `3 Story Points`
- **Component:** `internal/store/`

**Architecture Flow:**
```mermaid
flowchart LR
    Service["Domain Service"] --> Target["internal/store/"]
    Target --> Engine["SQLite WAL / PostgreSQL / Backup"]
    Engine -->|"Verified State"| Store["Persistent Volume / S3"]
```

- **Problem Statement:**
  Verify provisioning, backup, S3 upload to MinIO, wipe, and checksum-verified restore end-to-end. Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Passes reliably in CI.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `test/phase5-db-backup-e2e` -> `main`
- **PR Title:** `test(db): add database backup and S3 restore E2E tests`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `test(db): add E2E tests for Postgres/MySQL/Redis backup and S3 restore` under `internal/store/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 40. Document Database Management & Backup Recovery Runbook

**Roadmap Reference:** `Phase 5 - Item 40` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `docs(ops): add database backup, restore, and disaster recovery guide`
- **Labels:** `type:docs`, `phase:5-databases`, `module:db`, `priority:high`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `3 Story Points`
- **Component:** `internal/store/`

**Architecture Flow:**
```mermaid
flowchart LR
    Service["Domain Service"] --> Target["internal/store/"]
    Target --> Engine["SQLite WAL / PostgreSQL / Backup"]
    Engine -->|"Verified State"| Store["Persistent Volume / S3"]
```

- **Problem Statement:**
  Write clear operator runbooks for manual restore, S3 recovery, and sleep/wake troubleshooting. Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Verified against actual CLI and UI steps.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/db-backup-runbook` -> `main`
- **PR Title:** `docs(ops): add database backup and recovery runbook`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(ops): add database backup, restore, and disaster recovery guide` under `internal/store/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 41. Add MCP Read Tools for Managed Databases

**Roadmap Reference:** `Phase 5 - Item 41` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(dx): add read-only MCP tools for database status and backup history`
- **Labels:** `type:feature`, `phase:5-databases`, `module:dx`, `priority:low`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `2 Story Points`
- **Component:** `internal/mcp/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["internal/mcp/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Expose `list_databases` and `get_backup_status` over MCP without ever exposing DB credentials. Without a dedicated, well-bounded implementation in `internal/mcp/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/mcp/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Credentials and connection strings stripped from MCP responses.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/mcp-db-readonly` -> `main`
- **PR Title:** `feat(dx): add read-only MCP tools for databases`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(dx): add read-only MCP tools for database status and backup history` under `internal/mcp/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 42. Implement Volume Backup & Restore Helper

**Roadmap Reference:** `Phase 5 - Item 42` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(db): add tar/zstd backup and restore for arbitrary app volumes`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:medium`, `homelab`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `3 Story Points`
- **Component:** `internal/store/`

**Architecture Flow:**
```mermaid
flowchart LR
    Service["Domain Service"] --> Target["internal/store/"]
    Target --> Engine["SQLite WAL / PostgreSQL / Backup"]
    Engine -->|"Verified State"| Store["Persistent Volume / S3"]
```

- **Problem Statement:**
  Allow backing up and restoring persistent app volumes (e.g., n8n, Home Assistant, MinIO data). Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Supports optional container pause during snapshot for consistency.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/volume-backup-restore` -> `main`
- **PR Title:** `feat(db): add persistent volume backup and restore`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(db): add tar/zstd backup and restore for arbitrary app volumes` under `internal/store/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 43. Implement Storage Quota Warnings & Cleanup Prompts

**Roadmap Reference:** `Phase 5 - Item 43` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(db): emit storage threshold alerts and prune suggestions`
- **Labels:** `type:feature`, `phase:5-databases`, `module:db`, `priority:low`, `homelab`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `2 Story Points`
- **Component:** `internal/store/`

**Architecture Flow:**
```mermaid
flowchart LR
    Service["Domain Service"] --> Target["internal/store/"]
    Target --> Engine["SQLite WAL / PostgreSQL / Backup"]
    Engine -->|"Verified State"| Store["Persistent Volume / S3"]
```

- **Problem Statement:**
  Alert operators when host disk exceeds 85% and highlight reclaimable build cache or old backups. Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Unit tests cover threshold evaluation.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `feat/storage-quota-warnings` -> `main`
- **PR Title:** `feat(db): add storage threshold alerts`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(db): emit storage threshold alerts and prune suggestions` under `internal/store/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 44. Implement DB Credential Rotation

**Roadmap Reference:** `Phase 5 - Item 44` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `feat(security): add managed database password rotation and app env sync`
- **Labels:** `type:security`, `phase:5-databases`, `module:security`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `3 Story Points`
- **Component:** `internal/security/`

**Architecture Flow:**
```mermaid
flowchart LR
    Actor["User / Agent / Token"] --> Target["internal/security/"]
    Target --> Guard["RBAC / Vault / Redaction"]
    Guard -->|"Authorized & Audited"| Audit["audit_events"]
```

- **Problem Statement:**
  Rotate DB passwords safely, update the secret vault, and re-sync linked application environments. Without a dedicated, well-bounded implementation in `internal/security/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/security/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Audit-logged with zero plaintext leaks.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `security/db-credential-rotation` -> `main`
- **PR Title:** `feat(security): add DB credential rotation`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `feat(security): add managed database password rotation and app env sync` under `internal/security/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 45. Add Template Validator CI Check for Community Templates

**Roadmap Reference:** `Phase 5 - Item 45` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `ci(dx): validate all bundled service templates in GitHub Actions`
- **Labels:** `type:chore`, `phase:5-databases`, `module:dx`, `priority:medium`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `2 Story Points`
- **Component:** `internal/api/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["internal/api/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Run schema and security validation across every template in `templates/` on every PR. Without a dedicated, well-bounded implementation in `internal/api/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/api/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Catches invalid YAML or unsafe mount paths before merge.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `ci/validate-service-templates` -> `main`
- **PR Title:** `ci(dx): validate bundled service templates in CI`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `ci(dx): validate all bundled service templates in GitHub Actions` under `internal/api/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 46. Add Homelab Template Contribution Guide

**Roadmap Reference:** `Phase 5 - Item 46` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `docs(community): document how to submit and test new service templates`
- **Labels:** `type:docs`, `phase:5-databases`, `module:dx`, `priority:low`, `good first issue`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `2 Story Points`
- **Component:** `internal/api/`

**Architecture Flow:**
```mermaid
flowchart LR
    Client["Dashboard / CLI / MCP"] --> Target["internal/api/"]
    Target --> API["/api/v1 Control Plane"]
    API -->|"Typed Response"| Client
```

- **Problem Statement:**
  Provide a simple checklist for external contributors adding one-click templates. Without a dedicated, well-bounded implementation in `internal/api/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/api/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Linked from `CONTRIBUTING.md`.
  - [ ] Relative links, Mermaid diagrams, and Markdown lint pass in CI.
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `docs/template-contribution-guide` -> `main`
- **PR Title:** `docs(community): add service template contribution guide`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `docs(community): document how to submit and test new service templates` under `internal/api/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 47. Add DB Sleep/Wake & Preview DB E2E Tests

**Roadmap Reference:** `Phase 5 - Item 47` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `test(db): add E2E tests for DB sleep/wake and PR preview DB lifecycle`
- **Labels:** `type:chore`, `phase:5-databases`, `module:db`, `priority:medium`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `3 Story Points`
- **Component:** `internal/store/`

**Architecture Flow:**
```mermaid
flowchart LR
    Service["Domain Service"] --> Target["internal/store/"]
    Target --> Engine["SQLite WAL / PostgreSQL / Backup"]
    Engine -->|"Verified State"| Store["Persistent Volume / S3"]
```

- **Problem Statement:**
  Verify data persists across sleep/wake and preview DBs clean up completely on PR close. Without a dedicated, well-bounded implementation in `internal/store/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/store/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] Passes reliably in CI.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `test/db-sleep-preview-e2e` -> `main`
- **PR Title:** `test(db): add sleep/wake and preview DB E2E tests`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `test(db): add E2E tests for DB sleep/wake and PR preview DB lifecycle` under `internal/store/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).

### 48. Publish Phase 5 (`v0.6.0-rc1`) Release Notes

**Roadmap Reference:** `Phase 5 - Item 48` (`docs/product/issues/phase-5.md`)

#### Issue Specification
- **Title:** `chore(release): prepare v0.6.0-rc1 changelog and milestone verification`
- **Labels:** `type:chore`, `phase:5-databases`, `priority:high`, `dco-required`, `status:ready`
- **Milestone:** `Phase 5: Database, Storage & Backups`
- **Estimate:** `3 Story Points`
- **Component:** `internal/core/`

**Architecture Flow:**
```mermaid
flowchart LR
    Maintainer["Maintainer / Contributor"] --> Target["internal/core/"]
    Target --> Review["CI Checks & DCO Review"]
    Review -->|"Merged"| Main["main Branch"]
```

- **Problem Statement:**
  Update `CHANGELOG.md` and verify all Phase 5 database, backup, DNS, and template criteria. Without a dedicated, well-bounded implementation in `internal/core/`, downstream modules risk tight coupling or inconsistent behavior.
- **Technical Specification:**
  - Implement scoped deliverable under `internal/core/` adhering to `docs/architecture/MODULES.md` boundaries.
  - Enforce input validation, structured error handling, and secret-safe logging where applicable.
  - Add automated verification (tests or CI lint/schema checks) matching `docs/development/TESTING.md`.
- **Acceptance Criteria:**
  - [ ] All Phase 5 E2E tests pass.
  - [ ] Unit and integration tests pass with DCO sign-off (`git commit -s`).
  - [ ] Documentation and `CHANGELOG.md` updated where applicable.

#### Paired Pull Request
- **Branch:** `chore/release-v0-6-0-rc1` -> `main`
- **PR Title:** `chore(release): prepare v0.6.0-rc1 changelog`
- **Linked Issue:** `Closes #<issue>`
- **PR Description:**
  - **Summary:** Implements `chore(release): prepare v0.6.0-rc1 changelog and milestone verification` under `internal/core/` to satisfy Phase 5 milestone requirements.
  - **Verification:** Tests/lint pass locally and in CI; commits signed off with DCO (`git commit -s`).
