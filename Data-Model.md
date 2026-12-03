# Data Model

The active, patient-owned tables. Every private row is reached through the patient profile.

```mermaid
erDiagram
    USERS ||--o| PATIENT_PROFILES : account_for
    USERS ||--o{ AUTH_TOKENS : issues
    PATIENT_PROFILES ||--o{ HEALTH_ENTRIES : owns
    PATIENT_PROFILES ||--o{ SYMPTOM_REPORTS : records
    PATIENT_PROFILES ||--o{ DOCUMENTS : owns
    PATIENT_PROFILES ||--o{ VISIT_PREPS : prepares
    PATIENT_PROFILES ||--o{ RECORD_SHARES : creates
    PATIENT_PROFILES ||--o{ AI_INTERACTIONS : logs_metadata
    PATIENT_PROFILES ||--o{ CONTENT_TRANSLATIONS : owns
    DOCUMENTS ||--o{ DOCUMENT_FACTS : has_suggestions
    DOCUMENTS ||--o{ DOCUMENT_LINKS : linked_by
    DOCUMENTS ||--o{ SHARE_DOCUMENTS : included
    VISIT_PREPS |o--o{ RECORD_SHARES : source_prep
    RECORD_SHARES ||--o{ SHARE_DOCUMENTS : grants
    RECORD_SHARES ||--o{ SHARE_ACCESS_EVENTS : records
```

| Migration | Adds |
|---|---|
| 001 | Initial schema (users, patient profiles, documents, audit, and the earlier clinic tables) |
| 002 - 004 | Longitudinal record, caregivers, AI review of documents, notifications |
| 005 | Patient-owned record: entries, visit summaries, QR shares, access events |
| 006 | Stored translations |
| 007 | Email confirmation and password reset |
| 008 | Limit on name changes |

Migrations 002-008 have rollbacks. Some tables from the earlier multi-center platform remain in the schema but are unused.

Full reference: [database-erd.md](https://github.com/haniyousrii18/MARJEA/blob/main/docs/reference/database-erd.md) · [SQL migrations](https://github.com/haniyousrii18/MARJEA/tree/main/database/migrations)
