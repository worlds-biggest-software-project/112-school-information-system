# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: School Information System · Created: 2026-05-19

## Philosophy

This model uses a pragmatic hybrid approach: core structural relationships (student-school-section-enrollment) are fully relational with foreign keys and constraints, while variable, jurisdiction-specific, and rapidly-evolving fields are stored in typed JSONB columns. This balances the data integrity of a normalised schema with the flexibility needed to serve diverse school types (US public districts, private/faith-based schools, international networks) without constant schema migrations.

The key insight is that a K-12 SIS must serve radically different contexts. A California public district needs CALPADS fields that are meaningless in Texas (PEIMS) or the UK. A faith-based school needs tuition management fields that a public school does not. An international school needs multi-currency and GDPR data residency fields. Rather than creating hundreds of nullable columns or dozens of extension tables for each jurisdiction, the hybrid model places jurisdiction-variant data in well-structured JSONB columns with JSON Schema validation at the application layer.

This approach is inspired by how Classe365 handles multi-country deployments and how PostgreSQL's JSONB with GIN indexes enables performant queries on semi-structured data. The relational core provides the entity graph that Ed-Fi and OneRoster APIs need, while JSONB columns absorb the long tail of jurisdiction-specific, school-type-specific, and feature-flag-gated fields that would otherwise bloat the schema.

**Best for:** Teams building an MVP that must serve multiple school types and jurisdictions quickly, or organisations that expect frequent field-level customisation without DBA involvement.

**Trade-offs:**
- (+) Fastest time-to-market — core schema is lean; new fields are JSONB additions, not migrations
- (+) Multi-jurisdiction flexibility — state-specific fields (CALPADS, PEIMS) live in JSONB without schema changes
- (+) School-type adaptability — private school tuition fields, international school multi-currency, faith-based calendar variations all fit in JSONB
- (+) PostgreSQL JSONB with GIN indexes supports performant queries on semi-structured data
- (+) Custom fields per district are a configuration concern, not a schema migration
- (-) JSONB fields lack database-enforced constraints — validation must happen in application code or JSON Schema
- (-) Complex queries across JSONB fields are slower than equivalent relational joins
- (-) Reporting tools (BI, state reporting) may struggle with JSONB data without a denormalisation layer
- (-) Risk of "JSONB everything" — without discipline, the schema degrades into a document store with relational overhead
- (-) JSONB field discovery requires documentation discipline — new developers cannot infer structure from the schema alone

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| Ed-Fi Data Standard v6.0 | Core relational tables map to Ed-Fi entities; JSONB `edfi_extensions` column carries Ed-Fi extension fields |
| CEDS v12 | Relational columns use CEDS element names; JSONB `state_fields` carries state-specific CEDS elements |
| IMS OneRoster 1.2 | Rostering and Gradebook entities are fully relational; OneRoster `metadata` maps to JSONB |
| SIF 3.5 | SIF-specific fields stored in `sif_extensions` JSONB column on relevant entities |
| ISO 3166-1/2 | Jurisdiction codes in relational columns; jurisdiction-specific validation rules in `jurisdiction_config` |
| FERPA | Audit trail in relational audit_log table; PII fields marked in JSONB schema definitions |
| IDEA | IEP core structure is relational; jurisdiction-variant IEP fields (state forms, local procedures) in JSONB |
| GDPR | Data residency and consent metadata in JSONB `privacy_config`; erasure targets identified by JSONB field tags |

---

## Organisation & Configuration Tables

```sql
-- ============================================================
-- ORGANISATION HIERARCHY + CONFIGURATION
-- ============================================================

CREATE TABLE district (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name              VARCHAR(255) NOT NULL,
    nces_district_id  VARCHAR(12) UNIQUE,
    state_code        CHAR(2) NOT NULL,
    country_code      CHAR(2) NOT NULL DEFAULT 'US',
    timezone          VARCHAR(40) NOT NULL DEFAULT 'America/New_York',
    is_active         BOOLEAN NOT NULL DEFAULT TRUE,

    -- JSONB: District-level configuration and jurisdiction-specific settings
    config            JSONB NOT NULL DEFAULT '{}',
    -- config example:
    -- {
    --   "grading_policy": {"scale": "letter", "gpa_weighted": true},
    --   "attendance_policy": {"chronic_absence_threshold": 0.10, "tardy_counts_as_absence_after": 3},
    --   "state_reporting": {
    --     "system": "calpads",
    --     "district_code": "01611190000000",
    --     "submission_calendar": [{"name": "Fall 1", "due": "2026-12-15"}, ...]
    --   },
    --   "privacy": {
    --     "gdpr_applicable": false,
    --     "data_residency_region": "us-west-2",
    --     "retention_years": 7
    --   },
    --   "features": {
    --     "tuition_management": false,
    --     "health_records": true,
    --     "iep_module": true,
    --     "ai_early_warning": true
    --   }
    -- }

    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE school (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    district_id       UUID NOT NULL REFERENCES district(id),
    name              VARCHAR(255) NOT NULL,
    nces_school_id    VARCHAR(12) UNIQUE,
    school_type       VARCHAR(30) NOT NULL,
    grade_span_low    VARCHAR(5),
    grade_span_high   VARCHAR(5),
    address_line1     VARCHAR(255),
    city              VARCHAR(100),
    state_code        CHAR(2),
    postal_code       VARCHAR(10),
    phone             VARCHAR(20),
    is_active         BOOLEAN NOT NULL DEFAULT TRUE,

    -- JSONB: School-level overrides and metadata
    config            JSONB NOT NULL DEFAULT '{}',
    -- config example:
    -- {
    --   "bell_schedule": {"periods": 8, "start_time": "08:00", "end_time": "15:00"},
    --   "school_specific_fields": {"uniform_policy": true, "campus_code": "NW-3"},
    --   "faith_based": {"denomination": "Catholic", "diocese": "Archdiocese of Los Angeles"}
    -- }

    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_school_district ON school(district_id);
```

## Student Tables

```sql
-- ============================================================
-- STUDENT — relational core + JSONB extensions
-- ============================================================

CREATE TABLE student (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    district_id       UUID NOT NULL REFERENCES district(id),
    first_name        VARCHAR(100) NOT NULL,
    middle_name       VARCHAR(100),
    last_name         VARCHAR(100) NOT NULL,
    suffix            VARCHAR(20),
    date_of_birth     DATE NOT NULL,
    gender            VARCHAR(20),
    email             VARCHAR(255),
    preferred_language VARCHAR(10),
    state_student_id  VARCHAR(30),
    local_student_id  VARCHAR(30),

    -- Core demographics (relational for reporting)
    ethnicity         VARCHAR(50),
    is_hispanic       BOOLEAN,
    ell_status        VARCHAR(30),
    free_reduced_lunch VARCHAR(20),
    has_iep           BOOLEAN NOT NULL DEFAULT FALSE,
    has_504_plan      BOOLEAN NOT NULL DEFAULT FALSE,

    -- JSONB: Variable demographics and jurisdiction-specific fields
    demographics      JSONB NOT NULL DEFAULT '{}',
    -- demographics example:
    -- {
    --   "races": ["White", "Asian"],
    --   "birth_country": "MX",
    --   "immigration_status": "citizen",
    --   "home_language_survey": {
    --     "language_spoken_at_home": "es",
    --     "language_spoken_most_often": "en",
    --     "first_language_learned": "es"
    --   },
    --   "tribal_affiliation": null
    -- }

    -- JSONB: Addresses (multiple, typed)
    addresses         JSONB NOT NULL DEFAULT '[]',
    -- addresses example:
    -- [
    --   {"type": "home", "line1": "123 Main St", "city": "Austin", "state": "TX",
    --    "postal": "78701", "is_primary": true},
    --   {"type": "mailing", "line1": "PO Box 456", "city": "Austin", "state": "TX",
    --    "postal": "78702", "is_primary": false}
    -- ]

    -- JSONB: State-specific fields
    state_fields      JSONB NOT NULL DEFAULT '{}',
    -- state_fields example (California):
    -- {
    --   "calpads": {
    --     "ssid": "1234567890",
    --     "enrollment_status_code": "10",
    --     "title_i_status": "targeted",
    --     "migrant_status": false
    --   }
    -- }
    -- state_fields example (Texas):
    -- {
    --   "peims": {
    --     "peims_id": "TX1234567",
    --     "at_risk_indicator": true,
    --     "career_tech_code": "13"
    --   }
    -- }

    -- JSONB: Custom fields defined by the district
    custom_fields     JSONB NOT NULL DEFAULT '{}',
    -- custom_fields example:
    -- {
    --   "locker_number": "A-142",
    --   "bus_route": "Route 7",
    --   "t_shirt_size": "YL",
    --   "instrument": "clarinet"
    -- }

    enrollment_status VARCHAR(20) NOT NULL DEFAULT 'active',
    is_active         BOOLEAN NOT NULL DEFAULT TRUE,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX idx_student_state_id ON student(district_id, state_student_id)
    WHERE state_student_id IS NOT NULL;
CREATE UNIQUE INDEX idx_student_local_id ON student(district_id, local_student_id)
    WHERE local_student_id IS NOT NULL;
CREATE INDEX idx_student_district ON student(district_id, enrollment_status);
CREATE INDEX idx_student_name ON student(last_name, first_name);

-- GIN index on JSONB columns for containment queries
CREATE INDEX idx_student_demographics ON student USING GIN (demographics);
CREATE INDEX idx_student_state_fields ON student USING GIN (state_fields);
CREATE INDEX idx_student_custom ON student USING GIN (custom_fields);
```

## Staff & Contact Tables

```sql
-- ============================================================
-- STAFF
-- ============================================================

CREATE TABLE staff (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    district_id       UUID NOT NULL REFERENCES district(id),
    first_name        VARCHAR(100) NOT NULL,
    last_name         VARCHAR(100) NOT NULL,
    email             VARCHAR(255),
    phone             VARCHAR(20),
    state_staff_id    VARCHAR(30),
    employee_number   VARCHAR(30),
    hire_date         DATE,
    role_type         VARCHAR(30) NOT NULL,          -- 'teacher','admin','counselor','nurse','aide'

    -- JSONB: Certifications, qualifications, state-specific HR fields
    profile           JSONB NOT NULL DEFAULT '{}',
    -- profile example:
    -- {
    --   "certifications": [
    --     {"type": "teaching", "subject": "Mathematics", "grade_levels": ["06","07","08"],
    --      "state": "CA", "expiry": "2028-06-30"}
    --   ],
    --   "highest_degree": "masters",
    --   "years_experience": 12,
    --   "highly_qualified_subjects": ["math","science"]
    -- }

    is_active         BOOLEAN NOT NULL DEFAULT TRUE,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_staff_district ON staff(district_id);

-- ============================================================
-- STUDENT CONTACTS / GUARDIANS
-- ============================================================

CREATE TABLE student_contact (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id        UUID NOT NULL REFERENCES student(id),
    first_name        VARCHAR(100) NOT NULL,
    last_name         VARCHAR(100) NOT NULL,
    relationship      VARCHAR(30) NOT NULL,
    email             VARCHAR(255),
    phone_primary     VARCHAR(20),
    phone_secondary   VARCHAR(20),
    is_primary        BOOLEAN NOT NULL DEFAULT FALSE,
    is_emergency      BOOLEAN NOT NULL DEFAULT FALSE,
    has_custody        BOOLEAN,
    can_pickup        BOOLEAN NOT NULL DEFAULT FALSE,
    receives_reports  BOOLEAN NOT NULL DEFAULT TRUE,
    contact_priority  SMALLINT NOT NULL DEFAULT 1,
    preferred_language VARCHAR(10),

    -- JSONB: Address and additional contact details
    details           JSONB NOT NULL DEFAULT '{}',
    -- details example:
    -- {
    --   "address": {"line1": "123 Main St", "city": "Austin", "state": "TX", "postal": "78701"},
    --   "employer": "Austin ISD",
    --   "ferpa_access_level": "full",
    --   "portal_account_id": "uuid"
    -- }

    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_contact_student ON student_contact(student_id);
```

## Academic Structure Tables

```sql
-- ============================================================
-- ACADEMIC STRUCTURE (fully relational — structural integrity matters)
-- ============================================================

CREATE TABLE academic_year (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    district_id       UUID NOT NULL REFERENCES district(id),
    name              VARCHAR(50) NOT NULL,
    start_date        DATE NOT NULL,
    end_date          DATE NOT NULL,
    is_current        BOOLEAN NOT NULL DEFAULT FALSE,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE grading_period (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    academic_year_id  UUID NOT NULL REFERENCES academic_year(id),
    school_id         UUID NOT NULL REFERENCES school(id),
    name              VARCHAR(50) NOT NULL,
    period_type       VARCHAR(20) NOT NULL,
    sequence_number   SMALLINT NOT NULL,
    start_date        DATE NOT NULL,
    end_date          DATE NOT NULL,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_grading_period ON grading_period(school_id, academic_year_id);

CREATE TABLE course (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    district_id       UUID NOT NULL REFERENCES district(id),
    course_code       VARCHAR(30) NOT NULL,
    course_title      VARCHAR(255) NOT NULL,
    subject_area      VARCHAR(50),
    credit_value      NUMERIC(4,2),
    is_active         BOOLEAN NOT NULL DEFAULT TRUE,

    -- JSONB: State course codes, prerequisites, standards alignment
    metadata          JSONB NOT NULL DEFAULT '{}',
    -- metadata example:
    -- {
    --   "state_course_code": "02052",
    --   "sced_code": "02052",
    --   "grade_levels": ["09","10","11","12"],
    --   "prerequisites": ["ALG1"],
    --   "standards_aligned": ["CCSS.Math.Content.HSA"],
    --   "is_honors": false,
    --   "is_ap": true,
    --   "ap_exam_code": "APCALCAB"
    -- }

    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX idx_course_code ON course(district_id, course_code);

CREATE TABLE section (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    course_id         UUID NOT NULL REFERENCES course(id),
    school_id         UUID NOT NULL REFERENCES school(id),
    academic_year_id  UUID NOT NULL REFERENCES academic_year(id),
    section_code      VARCHAR(30) NOT NULL,
    primary_teacher_id UUID REFERENCES staff(id),
    room_number       VARCHAR(20),
    max_enrollment    SMALLINT,

    -- JSONB: Schedule details, additional teachers, room info
    schedule          JSONB NOT NULL DEFAULT '{}',
    -- schedule example:
    -- {
    --   "period": 3,
    --   "days": ["M","T","W","Th","F"],
    --   "start_time": "10:15",
    --   "end_time": "11:05",
    --   "additional_staff": [
    --     {"staff_id": "uuid", "role": "aide", "days": ["M","W","F"]}
    --   ]
    -- }

    is_active         BOOLEAN NOT NULL DEFAULT TRUE,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_section_school ON section(school_id, academic_year_id);
CREATE INDEX idx_section_course ON section(course_id);
CREATE INDEX idx_section_teacher ON section(primary_teacher_id);
```

## Enrollment Tables

```sql
-- ============================================================
-- ENROLLMENT (relational — structural integrity is critical)
-- ============================================================

CREATE TABLE enrollment (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id        UUID NOT NULL REFERENCES student(id),
    school_id         UUID NOT NULL REFERENCES school(id),
    academic_year_id  UUID NOT NULL REFERENCES academic_year(id),
    grade_level       VARCHAR(5) NOT NULL,
    entry_date        DATE NOT NULL,
    exit_date         DATE,
    entry_type        VARCHAR(30),
    exit_type         VARCHAR(30),
    enrollment_status VARCHAR(20) NOT NULL DEFAULT 'active',
    is_primary_school BOOLEAN NOT NULL DEFAULT TRUE,

    -- JSONB: State-specific enrollment fields
    state_fields      JSONB NOT NULL DEFAULT '{}',
    -- state_fields example (California):
    -- {
    --   "enrollment_status_code": "10",
    --   "school_completion_status": null,
    --   "expected_graduation_year": 2030
    -- }

    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_enrollment_student ON enrollment(student_id);
CREATE INDEX idx_enrollment_school ON enrollment(school_id, academic_year_id);
CREATE INDEX idx_enrollment_active ON enrollment(enrollment_status)
    WHERE enrollment_status = 'active';

CREATE TABLE section_enrollment (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id        UUID NOT NULL REFERENCES student(id),
    section_id        UUID NOT NULL REFERENCES section(id),
    enrollment_date   DATE NOT NULL,
    withdrawal_date   DATE,
    status            VARCHAR(20) NOT NULL DEFAULT 'active',
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (student_id, section_id)
);

CREATE INDEX idx_section_enroll_section ON section_enrollment(section_id);
```

## Attendance Tables

```sql
-- ============================================================
-- ATTENDANCE (relational core + JSONB for period-level detail)
-- ============================================================

CREATE TABLE attendance (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id        UUID NOT NULL REFERENCES student(id),
    school_id         UUID NOT NULL REFERENCES school(id),
    attendance_date   DATE NOT NULL,
    daily_status      VARCHAR(30) NOT NULL,          -- 'present','absent_excused','absent_unexcused','tardy'
    reason_code       VARCHAR(30),
    recorded_by       UUID REFERENCES staff(id),
    notes             TEXT,

    -- JSONB: Period-level attendance (when tracking per-period)
    period_detail     JSONB,
    -- period_detail example:
    -- [
    --   {"period": 1, "status": "present", "section_id": "uuid"},
    --   {"period": 2, "status": "present", "section_id": "uuid"},
    --   {"period": 3, "status": "tardy", "section_id": "uuid", "minutes_late": 12},
    --   {"period": 4, "status": "absent_unexcused", "section_id": "uuid"}
    -- ]

    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (student_id, attendance_date)
);

CREATE INDEX idx_attendance_school_date ON attendance(school_id, attendance_date);
CREATE INDEX idx_attendance_student ON attendance(student_id, attendance_date);
CREATE INDEX idx_attendance_status ON attendance(daily_status, attendance_date);
```

## Gradebook Tables

```sql
-- ============================================================
-- GRADEBOOK (relational structure, JSONB for rubrics/standards)
-- ============================================================

CREATE TABLE assignment (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    section_id        UUID NOT NULL REFERENCES section(id),
    grading_period_id UUID REFERENCES grading_period(id),
    title             VARCHAR(255) NOT NULL,
    category          VARCHAR(50),                   -- 'homework','test','quiz','project'
    due_date          DATE,
    points_possible   NUMERIC(7,2) NOT NULL,
    is_extra_credit   BOOLEAN NOT NULL DEFAULT FALSE,
    is_published      BOOLEAN NOT NULL DEFAULT FALSE,

    -- JSONB: Rubric details, standards alignment, submission settings
    details           JSONB NOT NULL DEFAULT '{}',
    -- details example:
    -- {
    --   "rubric": [
    --     {"criterion": "Content Knowledge", "max_points": 25, "descriptions": {...}},
    --     {"criterion": "Communication", "max_points": 25, "descriptions": {...}}
    --   ],
    --   "standards": ["CCSS.ELA-LITERACY.W.8.1", "CCSS.ELA-LITERACY.W.8.2"],
    --   "submission_type": "online",
    --   "allow_late": true,
    --   "late_penalty_per_day": 0.10
    -- }

    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_assignment_section ON assignment(section_id);

CREATE TABLE student_score (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    assignment_id     UUID NOT NULL REFERENCES assignment(id),
    student_id        UUID NOT NULL REFERENCES student(id),
    score             NUMERIC(7,2),
    letter_grade      VARCHAR(5),
    status            VARCHAR(20) NOT NULL DEFAULT 'pending',
    graded_by         UUID REFERENCES staff(id),
    graded_at         TIMESTAMPTZ,
    comment           TEXT,

    -- JSONB: Rubric scores, standards proficiency levels
    score_detail      JSONB,
    -- score_detail example:
    -- {
    --   "rubric_scores": [
    --     {"criterion": "Content Knowledge", "score": 22, "level": "proficient"},
    --     {"criterion": "Communication", "score": 18, "level": "developing"}
    --   ],
    --   "standards_scores": [
    --     {"standard": "CCSS.ELA-LITERACY.W.8.1", "level": 3, "label": "meets"}
    --   ]
    -- }

    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (assignment_id, student_id)
);

CREATE INDEX idx_score_student ON student_score(student_id);

CREATE TABLE final_grade (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id        UUID NOT NULL REFERENCES student(id),
    section_id        UUID NOT NULL REFERENCES section(id),
    grading_period_id UUID NOT NULL REFERENCES grading_period(id),
    letter_grade      VARCHAR(5),
    numeric_grade     NUMERIC(5,2),
    gpa_points        NUMERIC(3,2),
    credits_earned    NUMERIC(4,2),
    is_final          BOOLEAN NOT NULL DEFAULT FALSE,
    comment           TEXT,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (student_id, section_id, grading_period_id)
);

CREATE INDEX idx_final_grade ON final_grade(student_id, grading_period_id);
```

## Special Education (IEP) Tables

```sql
-- ============================================================
-- SPECIAL EDUCATION / IEP (relational core + JSONB for state-specific forms)
-- ============================================================

CREATE TABLE iep (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id        UUID NOT NULL REFERENCES student(id),
    school_id         UUID NOT NULL REFERENCES school(id),
    status            VARCHAR(20) NOT NULL,
    primary_disability VARCHAR(50) NOT NULL,
    current_iep_date  DATE NOT NULL,
    next_annual_review DATE NOT NULL,
    triennial_review   DATE,
    exit_date         DATE,
    placement_type    VARCHAR(50),
    lre_percentage    NUMERIC(5,2),

    -- JSONB: Goals, services, accommodations, team members, state-specific IEP form data
    goals             JSONB NOT NULL DEFAULT '[]',
    -- goals example:
    -- [
    --   {
    --     "id": "uuid", "area": "reading", "description": "Student will read grade-level text...",
    --     "baseline": "Currently reads at 3rd grade level",
    --     "target": "Read at 5th grade level by May 2027",
    --     "measurement": "curriculum-based measurement",
    --     "target_date": "2027-05-30",
    --     "status": "active",
    --     "progress_notes": [
    --       {"date": "2026-11-15", "note": "Reading at 3.5 grade level", "by": "uuid"}
    --     ]
    --   }
    -- ]

    services          JSONB NOT NULL DEFAULT '[]',
    -- services example:
    -- [
    --   {
    --     "id": "uuid", "type": "speech_therapy", "provider_id": "uuid",
    --     "frequency": "2x/week", "minutes_per_session": 30,
    --     "location": "therapy_room", "start_date": "2026-08-15"
    --   }
    -- ]

    accommodations    JSONB NOT NULL DEFAULT '[]',
    -- accommodations example:
    -- [
    --   {"category": "timing", "description": "Extended time (1.5x) on all tests", "applies_to": "testing"},
    --   {"category": "setting", "description": "Preferential seating near instruction", "applies_to": "classroom"}
    -- ]

    team_members      JSONB NOT NULL DEFAULT '[]',
    -- team_members example:
    -- [
    --   {"person_id": "uuid", "role": "parent", "name": "Jane Garcia"},
    --   {"person_id": "uuid", "role": "special_ed_teacher", "name": "John Smith"},
    --   {"person_id": "uuid", "role": "slp", "name": "Sarah Johnson"}
    -- ]

    -- JSONB: State-specific IEP form fields
    state_form_data   JSONB NOT NULL DEFAULT '{}',
    -- state_form_data example (California):
    -- {
    --   "selpa": "El Dorado County SELPA",
    --   "prior_written_notice_date": "2026-07-15",
    --   "assessment_plan_date": "2026-06-01",
    --   "parent_consent_date": "2026-06-05",
    --   "esy_eligible": false
    -- }

    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_iep_student ON iep(student_id);
CREATE INDEX idx_iep_review ON iep(next_annual_review) WHERE status = 'active';
CREATE INDEX idx_iep_goals ON iep USING GIN (goals);

-- IEP service delivery log (relational — needs aggregation for compliance)
CREATE TABLE iep_service_log (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    iep_id            UUID NOT NULL REFERENCES iep(id),
    student_id        UUID NOT NULL REFERENCES student(id),
    service_type      VARCHAR(50) NOT NULL,
    provider_id       UUID NOT NULL REFERENCES staff(id),
    service_date      DATE NOT NULL,
    duration_minutes  SMALLINT NOT NULL,
    status            VARCHAR(20) NOT NULL,
    notes             TEXT,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_service_log ON iep_service_log(iep_id, service_date);
CREATE INDEX idx_service_log_student ON iep_service_log(student_id, service_date);
```

## Health, Behaviour, Communication

```sql
-- ============================================================
-- HEALTH RECORDS (JSONB-heavy — highly variable by jurisdiction)
-- ============================================================

CREATE TABLE student_health (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id        UUID NOT NULL REFERENCES student(id) UNIQUE,

    -- JSONB: All health data in structured JSON
    immunisations     JSONB NOT NULL DEFAULT '[]',
    -- [{"vaccine": "MMR", "dose": 2, "date": "2020-04-15", "provider": "Dr. Smith"}]

    allergies         JSONB NOT NULL DEFAULT '[]',
    -- [{"allergen": "peanuts", "severity": "life_threatening", "has_epipen": true,
    --   "action_plan": "Administer EpiPen and call 911"}]

    medications       JSONB NOT NULL DEFAULT '[]',
    -- [{"name": "Albuterol", "dosage": "2 puffs", "frequency": "as needed",
    --   "prescribed_by": "Dr. Jones", "self_carry": true}]

    conditions        JSONB NOT NULL DEFAULT '[]',
    -- [{"condition": "asthma", "severity": "moderate", "management_plan": "..."}]

    health_screenings JSONB NOT NULL DEFAULT '[]',
    -- [{"type": "vision", "date": "2026-09-01", "result": "pass", "screened_by": "uuid"}]

    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_health_student ON student_health(student_id);

-- ============================================================
-- BEHAVIOUR & DISCIPLINE
-- ============================================================

CREATE TABLE discipline_incident (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    school_id         UUID NOT NULL REFERENCES school(id),
    incident_date     DATE NOT NULL,
    incident_time     TIME,
    location          VARCHAR(100),
    description       TEXT NOT NULL,
    severity          VARCHAR(20),
    reported_by       UUID REFERENCES staff(id),

    -- JSONB: Students involved, actions taken
    participants      JSONB NOT NULL DEFAULT '[]',
    -- participants example:
    -- [
    --   {"student_id": "uuid", "role": "offender", "infraction": "fighting",
    --    "action": "suspension_out", "days": 3, "start": "2026-10-01", "end": "2026-10-03"},
    --   {"student_id": "uuid", "role": "victim"}
    -- ]

    -- JSONB: State-specific discipline reporting fields
    state_fields      JSONB NOT NULL DEFAULT '{}',

    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_incident_school ON discipline_incident(school_id, incident_date);
CREATE INDEX idx_incident_participants ON discipline_incident USING GIN (participants);

-- ============================================================
-- COMMUNICATION
-- ============================================================

CREATE TABLE message (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    school_id         UUID NOT NULL REFERENCES school(id),
    sender_id         UUID NOT NULL,
    subject           VARCHAR(255),
    body              TEXT NOT NULL,
    message_type      VARCHAR(20) NOT NULL,
    priority          VARCHAR(10) DEFAULT 'normal',
    recipients        JSONB NOT NULL DEFAULT '[]',
    -- recipients example:
    -- [
    --   {"person_id": "uuid", "channel": "email", "status": "delivered", "read_at": null},
    --   {"person_id": "uuid", "channel": "sms", "status": "sent", "read_at": "2026-10-01T14:30:00Z"}
    -- ]
    sent_at           TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_message_school ON message(school_id, sent_at);
CREATE INDEX idx_message_recipients ON message USING GIN (recipients);
```

## Tuition & Fees (Optional Module)

```sql
-- ============================================================
-- TUITION & FEE MANAGEMENT (private/faith-based schools)
-- ============================================================

CREATE TABLE fee_structure (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    school_id         UUID NOT NULL REFERENCES school(id),
    academic_year_id  UUID NOT NULL REFERENCES academic_year(id),
    name              VARCHAR(100) NOT NULL,         -- 'Annual Tuition', 'Registration Fee'
    amount            NUMERIC(10,2) NOT NULL,
    currency          CHAR(3) NOT NULL DEFAULT 'USD', -- ISO 4217
    frequency         VARCHAR(20) NOT NULL,          -- 'annual','monthly','one_time'
    is_active         BOOLEAN NOT NULL DEFAULT TRUE,

    -- JSONB: Discount rules, instalment schedules
    payment_config    JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "instalments": [
    --     {"due_date": "2026-08-01", "percentage": 25},
    --     {"due_date": "2026-11-01", "percentage": 25},
    --     {"due_date": "2027-02-01", "percentage": 25},
    --     {"due_date": "2027-05-01", "percentage": 25}
    --   ],
    --   "sibling_discount": {"second_child": 0.10, "third_child": 0.20},
    --   "financial_aid_eligible": true
    -- }

    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE student_fee (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id        UUID NOT NULL REFERENCES student(id),
    fee_structure_id  UUID NOT NULL REFERENCES fee_structure(id),
    amount_due        NUMERIC(10,2) NOT NULL,
    amount_paid       NUMERIC(10,2) NOT NULL DEFAULT 0,
    currency          CHAR(3) NOT NULL DEFAULT 'USD',
    status            VARCHAR(20) NOT NULL DEFAULT 'pending', -- 'pending','partial','paid','overdue','waived'

    -- JSONB: Payment history
    payments          JSONB NOT NULL DEFAULT '[]',
    -- [
    --   {"date": "2026-08-01", "amount": 2500.00, "method": "credit_card",
    --    "reference": "ch_1234567890", "gateway": "stripe"}
    -- ]

    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_student_fee ON student_fee(student_id);
```

## Audit & AI Tables

```sql
-- ============================================================
-- AUDIT LOG & CONSENT
-- ============================================================

CREATE TABLE audit_log (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    district_id       UUID NOT NULL,
    table_name        VARCHAR(100) NOT NULL,
    record_id         UUID NOT NULL,
    action            VARCHAR(10) NOT NULL,
    actor_id          UUID,
    actor_ip          INET,
    changes           JSONB,                         -- {"field": {"old": x, "new": y}}
    occurred_at       TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (occurred_at);

CREATE INDEX idx_audit_record ON audit_log(table_name, record_id);
CREATE INDEX idx_audit_actor ON audit_log(actor_id, occurred_at);

CREATE TABLE consent_record (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id        UUID NOT NULL REFERENCES student(id),
    consent_type      VARCHAR(50) NOT NULL,
    granted_by_name   VARCHAR(200) NOT NULL,
    granted_at        TIMESTAMPTZ NOT NULL,
    revoked_at        TIMESTAMPTZ,
    verification      VARCHAR(30),
    details           JSONB NOT NULL DEFAULT '{}',
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_consent_student ON consent_record(student_id);

-- ============================================================
-- AI RISK SCORING
-- ============================================================

CREATE TABLE risk_score (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id        UUID NOT NULL REFERENCES student(id),
    school_id         UUID NOT NULL REFERENCES school(id),
    academic_year_id  UUID NOT NULL REFERENCES academic_year(id),
    risk_type         VARCHAR(30) NOT NULL,
    score             NUMERIC(5,4) NOT NULL,
    risk_level        VARCHAR(10) NOT NULL,
    factors           JSONB NOT NULL DEFAULT '{}',
    model_version     VARCHAR(30) NOT NULL,
    calculated_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_risk_student ON risk_score(student_id);
CREATE INDEX idx_risk_level ON risk_score(school_id, risk_level)
    WHERE risk_level IN ('high','critical');
```

## JSONB Query Examples

```sql
-- ============================================================
-- EXAMPLE QUERIES USING JSONB
-- ============================================================

-- Find all students with a specific state field (California SSID)
SELECT id, first_name, last_name, state_fields->'calpads'->>'ssid' AS calpads_ssid
FROM student
WHERE state_fields @> '{"calpads": {}}' -- has calpads fields
  AND district_id = 'uuid';

-- Find all students with peanut allergy
SELECT s.id, s.first_name, s.last_name, a.value->>'severity' AS severity
FROM student s
JOIN student_health h ON h.student_id = s.id,
     jsonb_array_elements(h.allergies) AS a(value)
WHERE a.value->>'allergen' = 'peanuts';

-- Find all students with custom field "bus_route" = "Route 7"
SELECT id, first_name, last_name
FROM student
WHERE custom_fields @> '{"bus_route": "Route 7"}';

-- Aggregate IEP service delivery from JSONB goals
SELECT
    i.student_id,
    g.value->>'area' AS goal_area,
    g.value->>'status' AS goal_status,
    jsonb_array_length(g.value->'progress_notes') AS note_count
FROM iep i,
     jsonb_array_elements(i.goals) AS g(value)
WHERE i.status = 'active';

-- Discipline incidents involving a specific student
SELECT d.incident_date, d.description,
       p.value->>'role' AS student_role,
       p.value->>'action' AS action_taken
FROM discipline_incident d,
     jsonb_array_elements(d.participants) AS p(value)
WHERE p.value->>'student_id' = 'target-student-uuid';
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organisation | 2 | district, school |
| Student & Contacts | 2 | student, student_contact |
| Staff | 1 | staff |
| Academic Structure | 4 | academic_year, grading_period, course, section |
| Enrollment | 2 | enrollment, section_enrollment |
| Attendance | 1 | attendance (with JSONB period detail) |
| Gradebook | 3 | assignment, student_score, final_grade |
| Special Education | 2 | iep (JSONB goals/services/accommodations), iep_service_log |
| Health | 1 | student_health (all-JSONB) |
| Behaviour | 1 | discipline_incident (JSONB participants) |
| Communication | 1 | message (JSONB recipients) |
| Tuition/Fees | 2 | fee_structure, student_fee |
| Consent & Audit | 2 | consent_record, audit_log |
| AI/Analytics | 1 | risk_score |
| **Total** | **~25** | Significantly fewer tables than normalized model |

---

## Key Design Decisions

1. **JSONB boundary rule** — Structural relationships (student belongs to school, enrolled in section) are always relational. Variable attributes (state-specific fields, custom fields, health details, rubric scores) are JSONB. The rule: "if you JOIN on it, it's relational; if you filter or display it, JSONB is acceptable."

2. **GIN indexes on all JSONB columns** — Every JSONB column used for filtering gets a GIN index. This enables PostgreSQL's `@>` containment operator for fast lookups without full table scans.

3. **Per-entity state_fields JSONB** — Students, enrollments, and discipline incidents each have a `state_fields` JSONB column that carries jurisdiction-specific data. When deploying for California, the application validates against a California JSON Schema; for Texas, a different schema. No schema migration needed.

4. **IEP as a rich document** — Goals, services, accommodations, and team members are stored as JSONB arrays within the IEP record rather than separate tables. This matches how IEPs are authored (as a single document) and simplifies read operations. The separate `iep_service_log` table exists because service delivery must be aggregated for compliance reporting.

5. **Health records as pure JSONB** — Health data varies enormously by jurisdiction (immunisation requirements differ by state, medication policies vary by district). A single `student_health` record with JSONB arrays for immunisations, allergies, medications, conditions, and screenings absorbs this variance without additional tables.

6. **Attendance with optional period detail** — Daily attendance status is a relational column for fast queries and reporting. Period-by-period detail is JSONB because not all schools track it, and the number of periods varies by school and schedule type.

7. **District config drives feature flags** — The `district.config` JSONB column includes a `features` object that controls which modules are active. This replaces compile-time feature flags with runtime configuration.

8. **Multi-currency via ISO 4217** — Fee tables use a `currency` column (ISO 4217 code) for international school networks. Currency conversion is an application concern, not a database concern.

9. **Consent as relational** — Despite JSONB use elsewhere, consent records are fully relational because they are legally significant and must be auditable with strong integrity guarantees.

10. **~25 tables vs ~40 in normalized model** — The JSONB approach reduces table count by ~38%, which means fewer migrations, fewer JOIN operations, and simpler ORM mappings at the cost of weaker database-level validation.
