# Data Model Suggestion 2: Event-Sourced / Audit-First (CQRS)

> Project: School Information System · Created: 2026-05-19

## Philosophy

This model treats every change to student data as an immutable event appended to a write-optimised event store. The current state of any entity is derived by replaying its event stream. Read-optimised materialised views (projections) serve the application's query needs — dashboards, report cards, attendance summaries — while the event store serves as the single source of truth and a complete, tamper-evident audit trail.

The approach is motivated by FERPA's strict requirements around student record access and disclosure tracking, IDEA's mandate for comprehensive IEP service delivery documentation, and the PowerSchool data breach's demonstration that centralised mutable state creates concentrated risk. In an event-sourced system, the question "who changed what, when, and why?" is answered by design rather than bolted-on logging. Temporal queries ("what was this student's enrollment status on March 15?") are first-class operations, not expensive reconstructions.

The system uses CQRS (Command Query Responsibility Segregation) to separate the write model (event store) from read models (projections). Commands validate business rules and emit events. Projections consume events and build queryable state. Multiple projections can be built from the same event stream — a gradebook projection for teachers, an analytics projection for administrators, an Ed-Fi projection for state reporting — each optimised for its specific access pattern.

**Best for:** Organisations that require complete audit trails, temporal queries, and FERPA/IDEA compliance assurance as architectural guarantees rather than application-layer add-ons.

**Trade-offs:**
- (+) Complete, immutable audit trail by design — every change is a recorded event with actor, timestamp, and context
- (+) Temporal queries are trivial — replay events to a point in time to reconstruct any historical state
- (+) Multiple independent read models can be built from the same event stream without modifying the write path
- (+) Event replay enables self-healing — corrupted projections can be rebuilt from the event store
- (+) Natural fit for AI analytics — event streams feed ML pipelines directly
- (-) Higher architectural complexity — developers must understand event sourcing, projections, and eventual consistency
- (-) Eventual consistency between write and read models requires careful UX design (read-your-own-writes patterns)
- (-) Event schema evolution requires versioning discipline — events are immutable, so changing event shapes is non-trivial
- (-) Storage requirements are higher (every change is stored, not just current state)
- (-) Simple CRUD queries require materialised projections, adding infrastructure overhead

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| Ed-Fi Data Standard v6.0 | Read model projections mirror Ed-Fi entity shapes; Ed-Fi API responses are served from projections, not the event store |
| CEDS v12 | Event payload field names follow CEDS element definitions for interoperability |
| IMS OneRoster 1.2 | OneRoster Rostering and Gradebook projections built from enrollment and grading events |
| FERPA | The event store IS the audit trail — every access, modification, and disclosure is an immutable event |
| IDEA | IEP service delivery events form a complete, tamper-evident compliance record |
| COPPA | Consent events track parental authorisation lifecycle with immutable history |
| ISO 8000-61 | Event-sourced lifecycle aligns with the ISO data quality process reference model (creation, validation, exchange, retirement) |

---

## Event Store Core

```sql
-- ============================================================
-- EVENT STORE — the single source of truth
-- ============================================================

CREATE TABLE event_store (
    event_id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id         UUID NOT NULL,                 -- aggregate root ID (student, section, iep, etc.)
    stream_type       VARCHAR(50) NOT NULL,          -- 'Student','Section','IEP','Enrollment','Attendance'
    event_type        VARCHAR(100) NOT NULL,          -- 'StudentEnrolled','AttendanceRecorded','GradeAssigned'
    event_version     INTEGER NOT NULL,              -- sequence number within the stream
    payload           JSONB NOT NULL,                -- event data
    metadata          JSONB NOT NULL DEFAULT '{}',   -- actor, IP, correlation ID, causation ID
    -- metadata example:
    -- {"actor_id": "uuid", "actor_role": "teacher", "ip": "10.0.1.42",
    --  "correlation_id": "uuid", "causation_id": "uuid", "source": "web_app"}
    district_id       UUID NOT NULL,                 -- tenant scoping
    school_id         UUID,                          -- optional school context
    schema_version    SMALLINT NOT NULL DEFAULT 1,   -- for event schema evolution
    occurred_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    stored_at         TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (occurred_at);

-- Partitioned by quarter for manageability
CREATE TABLE event_store_2026_q3 PARTITION OF event_store
    FOR VALUES FROM ('2026-07-01') TO ('2026-10-01');
CREATE TABLE event_store_2026_q4 PARTITION OF event_store
    FOR VALUES FROM ('2026-10-01') TO ('2027-01-01');

-- Stream replay: load all events for an aggregate in order
CREATE UNIQUE INDEX idx_event_stream_version
    ON event_store(stream_id, event_version);

-- Event type queries: find all events of a type across streams
CREATE INDEX idx_event_type ON event_store(event_type, occurred_at);

-- Tenant isolation
CREATE INDEX idx_event_district ON event_store(district_id, occurred_at);

-- Correlation tracking (trace a user action across multiple aggregates)
CREATE INDEX idx_event_correlation ON event_store((metadata->>'correlation_id'), occurred_at);
```

## Event Type Catalogue

```sql
-- ============================================================
-- EVENT TYPE REGISTRY (documentation and schema validation)
-- ============================================================

CREATE TABLE event_type_registry (
    event_type        VARCHAR(100) PRIMARY KEY,
    stream_type       VARCHAR(50) NOT NULL,
    description       TEXT NOT NULL,
    payload_schema    JSONB NOT NULL,                -- JSON Schema for payload validation
    schema_version    SMALLINT NOT NULL DEFAULT 1,
    is_pii            BOOLEAN NOT NULL DEFAULT FALSE, -- marks events containing PII
    retention_days    INTEGER,                       -- NULL = forever; set for COPPA/GDPR
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Example event types:
-- 'StudentCreated'         - stream_type: 'Student'
-- 'StudentDemographicsUpdated' - stream_type: 'Student'
-- 'StudentEnrolledInSchool' - stream_type: 'Enrollment'
-- 'StudentWithdrawnFromSchool' - stream_type: 'Enrollment'
-- 'StudentEnrolledInSection' - stream_type: 'SectionEnrollment'
-- 'DailyAttendanceRecorded' - stream_type: 'Attendance'
-- 'PeriodAttendanceRecorded' - stream_type: 'Attendance'
-- 'AssignmentCreated'      - stream_type: 'Gradebook'
-- 'ScoreRecorded'          - stream_type: 'Gradebook'
-- 'FinalGradeCalculated'   - stream_type: 'Gradebook'
-- 'IEPCreated'             - stream_type: 'IEP'
-- 'IEPGoalAdded'           - stream_type: 'IEP'
-- 'IEPServiceDelivered'    - stream_type: 'IEP'
-- 'ConsentGranted'         - stream_type: 'Consent'
-- 'ConsentRevoked'         - stream_type: 'Consent'
-- 'StudentRecordAccessed'  - stream_type: 'Access'
-- 'StudentRecordDisclosed' - stream_type: 'Disclosure'
```

## Example Event Payloads

```sql
-- ============================================================
-- EXAMPLE EVENTS (what gets stored in event_store.payload)
-- ============================================================

-- StudentCreated event:
-- {
--   "student_id": "550e8400-e29b-41d4-a716-446655440000",
--   "first_name": "Maria",
--   "last_name": "Garcia",
--   "date_of_birth": "2014-03-15",
--   "gender": "Female",
--   "state_student_id": "TX12345678",
--   "local_student_id": "S-2026-0042",
--   "preferred_language": "es"
-- }

-- StudentEnrolledInSchool event:
-- {
--   "student_id": "550e8400-...",
--   "school_id": "770e8400-...",
--   "academic_year": "2026-2027",
--   "grade_level": "06",
--   "entry_date": "2026-08-15",
--   "entry_type": "original",
--   "is_primary_school": true
-- }

-- DailyAttendanceRecorded event:
-- {
--   "student_id": "550e8400-...",
--   "school_id": "770e8400-...",
--   "attendance_date": "2026-09-15",
--   "category": "absent_unexcused",
--   "reason_code": null,
--   "recorded_by_staff_id": "880e8400-..."
-- }

-- ScoreRecorded event:
-- {
--   "student_id": "550e8400-...",
--   "assignment_id": "990e8400-...",
--   "section_id": "660e8400-...",
--   "score": 87.5,
--   "points_possible": 100,
--   "status": "graded",
--   "graded_by_staff_id": "880e8400-..."
-- }

-- IEPServiceDelivered event:
-- {
--   "student_id": "550e8400-...",
--   "iep_id": "aa0e8400-...",
--   "service_type": "speech_therapy",
--   "provider_staff_id": "880e8400-...",
--   "service_date": "2026-09-15",
--   "duration_minutes": 30,
--   "status": "delivered",
--   "goal_ids": ["bb0e8400-..."],
--   "notes": "Worked on articulation of /r/ sounds. Student showed improvement."
-- }

-- StudentRecordAccessed event (FERPA audit):
-- {
--   "student_id": "550e8400-...",
--   "accessed_by_person_id": "cc0e8400-...",
--   "access_type": "view",
--   "records_accessed": ["demographics", "grades", "attendance"],
--   "purpose": "parent_conference_preparation"
-- }
```

## Snapshot Store (Performance Optimisation)

```sql
-- ============================================================
-- SNAPSHOT STORE — periodic state snapshots to avoid full replay
-- ============================================================

CREATE TABLE snapshot_store (
    snapshot_id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id         UUID NOT NULL,
    stream_type       VARCHAR(50) NOT NULL,
    snapshot_version  INTEGER NOT NULL,              -- event_version at time of snapshot
    state             JSONB NOT NULL,                -- full aggregate state at this point
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX idx_snapshot_stream ON snapshot_store(stream_id, snapshot_version DESC);

-- Snapshots are taken every N events (e.g., every 100 events per aggregate)
-- To rebuild state: load latest snapshot, then replay events after snapshot_version
```

## Read Model Projections

```sql
-- ============================================================
-- PROJECTION: Student Directory (read model)
-- ============================================================

CREATE TABLE proj_student (
    student_id        UUID PRIMARY KEY,
    district_id       UUID NOT NULL,
    first_name        VARCHAR(100) NOT NULL,
    middle_name       VARCHAR(100),
    last_name         VARCHAR(100) NOT NULL,
    date_of_birth     DATE,
    gender            VARCHAR(20),
    state_student_id  VARCHAR(30),
    local_student_id  VARCHAR(30),
    preferred_language VARCHAR(10),
    current_school_id UUID,
    current_grade     VARCHAR(5),
    enrollment_status VARCHAR(20),                   -- 'active','withdrawn','graduated'
    ell_status        VARCHAR(30),
    has_iep           BOOLEAN NOT NULL DEFAULT FALSE,
    has_504_plan      BOOLEAN NOT NULL DEFAULT FALSE,
    risk_level        VARCHAR(10),                   -- latest AI risk score
    last_event_version INTEGER NOT NULL DEFAULT 0,   -- tracks projection currency
    projected_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_student_district ON proj_student(district_id);
CREATE INDEX idx_proj_student_school ON proj_student(current_school_id, enrollment_status);
CREATE INDEX idx_proj_student_name ON proj_student(last_name, first_name);

-- ============================================================
-- PROJECTION: Current Enrollments (read model)
-- ============================================================

CREATE TABLE proj_enrollment (
    enrollment_id     UUID PRIMARY KEY,
    student_id        UUID NOT NULL,
    school_id         UUID NOT NULL,
    academic_year     VARCHAR(10) NOT NULL,
    grade_level       VARCHAR(5) NOT NULL,
    entry_date        DATE NOT NULL,
    exit_date         DATE,
    enrollment_status VARCHAR(20) NOT NULL,
    is_primary_school BOOLEAN NOT NULL DEFAULT TRUE,
    projected_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_enrollment_student ON proj_enrollment(student_id);
CREATE INDEX idx_proj_enrollment_school ON proj_enrollment(school_id, academic_year);

-- ============================================================
-- PROJECTION: Attendance Dashboard (read model)
-- ============================================================

CREATE TABLE proj_attendance_daily (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id        UUID NOT NULL,
    school_id         UUID NOT NULL,
    attendance_date   DATE NOT NULL,
    status            VARCHAR(30) NOT NULL,          -- 'present','absent_excused','absent_unexcused','tardy'
    reason_code       VARCHAR(30),
    projected_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (student_id, attendance_date)
);

CREATE INDEX idx_proj_att_school_date ON proj_attendance_daily(school_id, attendance_date);

CREATE TABLE proj_attendance_summary (
    student_id        UUID NOT NULL,
    school_id         UUID NOT NULL,
    academic_year     VARCHAR(10) NOT NULL,
    total_days        SMALLINT NOT NULL DEFAULT 0,
    days_present      SMALLINT NOT NULL DEFAULT 0,
    days_absent       SMALLINT NOT NULL DEFAULT 0,
    days_tardy        SMALLINT NOT NULL DEFAULT 0,
    attendance_rate   NUMERIC(5,2),
    is_chronic_absent BOOLEAN NOT NULL DEFAULT FALSE,
    projected_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (student_id, school_id, academic_year)
);

-- ============================================================
-- PROJECTION: Gradebook (read model, OneRoster-aligned)
-- ============================================================

CREATE TABLE proj_assignment (
    assignment_id     UUID PRIMARY KEY,
    section_id        UUID NOT NULL,
    category_name     VARCHAR(100),
    title             VARCHAR(255) NOT NULL,
    due_date          DATE,
    points_possible   NUMERIC(7,2) NOT NULL,
    is_published      BOOLEAN NOT NULL DEFAULT FALSE,
    projected_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_assignment_section ON proj_assignment(section_id);

CREATE TABLE proj_student_score (
    student_id        UUID NOT NULL,
    assignment_id     UUID NOT NULL,
    score             NUMERIC(7,2),
    status            VARCHAR(20) NOT NULL,
    graded_at         TIMESTAMPTZ,
    projected_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (student_id, assignment_id)
);

CREATE TABLE proj_final_grade (
    student_id        UUID NOT NULL,
    section_id        UUID NOT NULL,
    grading_period    VARCHAR(50) NOT NULL,
    letter_grade      VARCHAR(5),
    numeric_grade     NUMERIC(5,2),
    gpa_points        NUMERIC(3,2),
    is_final          BOOLEAN NOT NULL DEFAULT FALSE,
    projected_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (student_id, section_id, grading_period)
);

-- ============================================================
-- PROJECTION: IEP Compliance Dashboard (read model)
-- ============================================================

CREATE TABLE proj_iep_active (
    iep_id            UUID PRIMARY KEY,
    student_id        UUID NOT NULL,
    school_id         UUID NOT NULL,
    primary_disability VARCHAR(50),
    iep_status        VARCHAR(20) NOT NULL,
    current_iep_date  DATE NOT NULL,
    next_annual_review DATE NOT NULL,
    days_until_review  INTEGER,                      -- calculated
    triennial_review_date DATE,
    total_goals       SMALLINT NOT NULL DEFAULT 0,
    goals_met         SMALLINT NOT NULL DEFAULT 0,
    total_services    SMALLINT NOT NULL DEFAULT 0,
    services_this_month SMALLINT NOT NULL DEFAULT 0,
    compliance_status VARCHAR(20),                   -- 'compliant','at_risk','non_compliant'
    projected_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_iep_school ON proj_iep_active(school_id, compliance_status);
CREATE INDEX idx_proj_iep_review ON proj_iep_active(next_annual_review)
    WHERE iep_status = 'active';

-- ============================================================
-- PROJECTION: Ed-Fi API (read model for state reporting)
-- ============================================================

CREATE TABLE proj_edfi_student (
    student_unique_id VARCHAR(30) PRIMARY KEY,       -- Ed-Fi StudentUniqueId
    student_id        UUID NOT NULL,                 -- internal ID for cross-reference
    first_name        VARCHAR(100) NOT NULL,
    last_name         VARCHAR(100) NOT NULL,
    birth_date        DATE,
    birth_sex         VARCHAR(20),
    edfi_payload      JSONB NOT NULL,                -- complete Ed-Fi Student resource JSON
    projected_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE proj_edfi_enrollment (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_unique_id VARCHAR(30) NOT NULL,
    school_id_edfi    INTEGER NOT NULL,              -- Ed-Fi SchoolId (NCES)
    entry_date        DATE NOT NULL,
    exit_date         DATE,
    grade_level       VARCHAR(30) NOT NULL,          -- Ed-Fi GradeLevelDescriptor
    edfi_payload      JSONB NOT NULL,                -- complete Ed-Fi StudentSchoolAssociation resource JSON
    projected_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Projection Tracking

```sql
-- ============================================================
-- PROJECTION TRACKING — monitors which projections are current
-- ============================================================

CREATE TABLE projection_checkpoint (
    projection_name   VARCHAR(100) PRIMARY KEY,      -- 'student_directory','attendance_dashboard','edfi_api'
    last_event_id     UUID,                          -- last event processed
    last_event_at     TIMESTAMPTZ,
    events_processed  BIGINT NOT NULL DEFAULT 0,
    lag_events        INTEGER NOT NULL DEFAULT 0,    -- how many events behind
    status            VARCHAR(20) NOT NULL DEFAULT 'running', -- 'running','paused','rebuilding','error'
    error_message     TEXT,
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Temporal Query Examples

```sql
-- ============================================================
-- TEMPORAL QUERY: What was a student's enrollment status on a specific date?
-- ============================================================

-- Replay enrollment events up to a point in time
SELECT
    e.payload->>'school_id' AS school_id,
    e.payload->>'grade_level' AS grade_level,
    e.event_type,
    e.occurred_at
FROM event_store e
WHERE e.stream_id = '550e8400-e29b-41d4-a716-446655440000'  -- student aggregate
  AND e.stream_type = 'Enrollment'
  AND e.occurred_at <= '2026-03-15T23:59:59Z'
ORDER BY e.event_version ASC;

-- The application replays these events to derive the enrollment state at that date.
-- This is handled in application code, not pure SQL, for complex aggregates.

-- ============================================================
-- COMPLIANCE QUERY: Show all access to a student's records (FERPA log)
-- ============================================================

SELECT
    e.occurred_at,
    e.metadata->>'actor_id' AS accessed_by,
    e.metadata->>'actor_role' AS role,
    e.payload->>'access_type' AS access_type,
    e.payload->'records_accessed' AS records_viewed,
    e.payload->>'purpose' AS purpose
FROM event_store e
WHERE e.stream_type = 'Access'
  AND e.payload->>'student_id' = '550e8400-e29b-41d4-a716-446655440000'
ORDER BY e.occurred_at DESC;

-- ============================================================
-- IEP SERVICE DELIVERY AUDIT: All services for an IEP in a date range
-- ============================================================

SELECT
    e.occurred_at,
    e.payload->>'service_type' AS service,
    e.payload->>'duration_minutes' AS minutes,
    e.payload->>'status' AS status,
    e.payload->>'provider_staff_id' AS provider
FROM event_store e
WHERE e.stream_type = 'IEP'
  AND e.event_type = 'IEPServiceDelivered'
  AND e.payload->>'iep_id' = 'aa0e8400-e29b-41d4-a716-446655440000'
  AND e.occurred_at BETWEEN '2026-09-01' AND '2026-12-31'
ORDER BY e.occurred_at ASC;
```

## Command Validation Tables

```sql
-- ============================================================
-- COMMAND VALIDATION — reference data for business rule checks
-- ============================================================

-- These tables support command validation (write side).
-- They are NOT projections — they are maintained alongside the event store.

CREATE TABLE ref_district (
    id                UUID PRIMARY KEY,
    name              VARCHAR(255) NOT NULL,
    state_code        CHAR(2) NOT NULL,
    is_active         BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE TABLE ref_school (
    id                UUID PRIMARY KEY,
    district_id       UUID NOT NULL REFERENCES ref_district(id),
    name              VARCHAR(255) NOT NULL,
    grade_span_low    VARCHAR(5),
    grade_span_high   VARCHAR(5),
    is_active         BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE TABLE ref_academic_year (
    id                UUID PRIMARY KEY,
    district_id       UUID NOT NULL REFERENCES ref_district(id),
    name              VARCHAR(50) NOT NULL,
    start_date        DATE NOT NULL,
    end_date          DATE NOT NULL,
    is_current        BOOLEAN NOT NULL DEFAULT FALSE
);

CREATE TABLE ref_grade_level (
    code              VARCHAR(5) PRIMARY KEY,        -- 'PK','KG','01'..'12'
    description       VARCHAR(50) NOT NULL,
    sort_order        SMALLINT NOT NULL
);

CREATE TABLE ref_disability_category (
    code              VARCHAR(50) PRIMARY KEY,       -- IDEA disability categories
    description       VARCHAR(255) NOT NULL
);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store | 2 | event_store (partitioned), event_type_registry |
| Snapshots | 1 | snapshot_store |
| Projection: Student | 1 | proj_student |
| Projection: Enrollment | 1 | proj_enrollment |
| Projection: Attendance | 2 | proj_attendance_daily, proj_attendance_summary |
| Projection: Gradebook | 3 | proj_assignment, proj_student_score, proj_final_grade |
| Projection: IEP | 1 | proj_iep_active |
| Projection: Ed-Fi | 2 | proj_edfi_student, proj_edfi_enrollment |
| Projection Tracking | 1 | projection_checkpoint |
| Reference/Validation | 5 | ref_district, ref_school, ref_academic_year, ref_grade_level, ref_disability_category |
| **Total** | **~19** | Plus event store partitions; projections grow as new read models are added |

---

## Key Design Decisions

1. **Single event store table** — All domain events (enrollment, attendance, grades, IEP, access logs) go into one partitioned table. This simplifies the write path and enables cross-domain correlation queries. Partitioning by quarter keeps individual partitions manageable.

2. **Event metadata separates "what" from "who"** — The `payload` contains domain data; `metadata` contains actor identity, IP address, correlation/causation IDs. This separation makes FERPA audit queries straightforward without mixing compliance data into domain logic.

3. **Optimistic concurrency via event_version** — The unique index on `(stream_id, event_version)` prevents concurrent writes to the same aggregate. If two teachers try to record attendance for the same student simultaneously, one will fail and retry.

4. **Projections are disposable** — Every `proj_*` table can be dropped and rebuilt from the event store. This means schema changes to read models are non-breaking — rebuild the projection with the new schema. The `projection_checkpoint` table tracks rebuild progress.

5. **Snapshot store for performance** — Long-lived aggregates (a student with 6 years of events) would be expensive to replay from scratch. Periodic snapshots capture full aggregate state so replay starts from the latest snapshot.

6. **Ed-Fi as a projection** — Rather than transforming data at API request time, a dedicated Ed-Fi projection pre-computes complete Ed-Fi JSON resources. State reporting API calls serve pre-built JSON from the projection.

7. **PII tagging in event registry** — The `is_pii` flag on event types enables GDPR right-to-erasure by identifying which events contain personal data. Erasure can be implemented via crypto-shredding (encrypting PII events with a per-student key and deleting the key).

8. **Eventual consistency is explicit** — The `projection_checkpoint` table makes lag visible. The application can implement read-your-own-writes by checking whether the projection has processed the user's most recent command before serving a response.

9. **Events feed AI directly** — The event stream is a natural input for ML pipelines. Dropout risk models consume attendance, grade, and discipline events as training features without needing a separate ETL process.

10. **Schema versioning per event** — The `schema_version` field on each event allows event schema evolution. Upcasters in the application layer transform old event versions to current shapes during replay, maintaining backward compatibility without migrating historical data.
