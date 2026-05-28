# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: School Information System · Created: 2026-05-19

## Philosophy

This model follows the traditional normalized relational approach where every concept in the K-12 domain has its own dedicated table with strict foreign key relationships, constraints, and referential integrity enforced at the database level. The schema is heavily aligned with the Ed-Fi Unifying Data Model (UDM) v6.0 and CEDS element definitions, so data flowing to and from state longitudinal data systems (SLDS) maps cleanly without translation layers.

Every entity is fully decomposed: a student's demographic data, enrollment history, attendance events, grades, IEP records, and health information each live in separate, purpose-built tables. Junction tables handle many-to-many relationships (student-to-section enrollments, staff-to-school assignments, IEP team membership). Reference data tables (grade levels, attendance event categories, disability types) are maintained as controlled vocabularies aligned with CEDS and Ed-Fi descriptors.

This approach prioritises data integrity, query predictability, and standards compliance above all else. It is the most natural fit for a system that must pass state compliance audits, generate Ed-Fi/OneRoster API responses directly from the database, and support complex cross-entity reporting (e.g., "show me all grade 8 students in IEP who have chronic absenteeism risk scores above 0.7").

**Best for:** Districts and state agencies that prioritise compliance, data integrity, and standards alignment over development speed.

**Trade-offs:**
- (+) Strongest referential integrity — the database itself prevents orphaned records, invalid enrollments, and inconsistent state
- (+) Natural alignment with Ed-Fi and CEDS — API layers can query tables directly with minimal transformation
- (+) Complex cross-entity queries (joins across student, enrollment, attendance, grades, IEP) are straightforward SQL
- (+) Well-understood by DBAs and state reporting teams
- (-) High table count increases schema complexity and migration overhead
- (-) Adding jurisdiction-specific fields requires schema migrations (new columns or extension tables)
- (-) Multi-tenant isolation requires careful foreign key design; every table needs district/school scoping
- (-) Performance under high write loads (bulk attendance import for 100K students) requires careful indexing and partitioning

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| Ed-Fi Data Standard v6.0 | Core entity names and relationships mirror Ed-Fi UDM: Student, School, Section, StudentSchoolAssociation, StudentSectionAssociation, AttendanceEvent, Grade, Staff, etc. |
| CEDS v12 | Field-level naming and data types follow CEDS element definitions (1,710+ elements); controlled vocabularies use CEDS option sets |
| IMS OneRoster 1.2 | Rostering entities (Org, AcademicSession, Course, Class, User, Enrollment) map directly to corresponding tables |
| SIF 3.5 | SIF Data Objects (StudentPersonal, SchoolInfo, TeachingGroup, StudentAttendanceTimeList) have 1:1 table correspondences |
| ISO 3166-1/2 | Country and subdivision codes for jurisdiction and data residency tracking |
| FERPA | Audit columns (created_by, updated_by, accessed_at) on all PII tables; consent_records table tracks disclosure authorisations |
| IDEA | Dedicated IEP entity group with service_log, goal, accommodation, and team_member tables |
| COPPA | Parental consent workflow tracked in consent_records with verification method and timestamp |

---

## Core Identity & Organisation Tables

```sql
-- ============================================================
-- ORGANISATION HIERARCHY
-- ============================================================

CREATE TABLE district (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name              VARCHAR(255) NOT NULL,
    nces_district_id  VARCHAR(12) UNIQUE,          -- NCES LEA ID
    state_code        CHAR(2) NOT NULL,             -- ISO 3166-2:US
    country_code      CHAR(2) NOT NULL DEFAULT 'US', -- ISO 3166-1 alpha-2
    timezone          VARCHAR(40) NOT NULL DEFAULT 'America/New_York',
    is_active         BOOLEAN NOT NULL DEFAULT TRUE,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE school (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    district_id       UUID NOT NULL REFERENCES district(id),
    name              VARCHAR(255) NOT NULL,
    nces_school_id    VARCHAR(12) UNIQUE,           -- NCES School ID
    school_type       VARCHAR(30) NOT NULL,          -- 'elementary','middle','high','k12','alternative'
    grade_span_low    VARCHAR(5),                    -- e.g. 'PK', 'KG', '01'
    grade_span_high   VARCHAR(5),                    -- e.g. '05', '08', '12'
    address_line1     VARCHAR(255),
    address_line2     VARCHAR(255),
    city              VARCHAR(100),
    state_code        CHAR(2),
    postal_code       VARCHAR(10),
    phone             VARCHAR(20),
    is_active         BOOLEAN NOT NULL DEFAULT TRUE,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_school_district ON school(district_id);
CREATE INDEX idx_school_type ON school(school_type);
```

## Student & Person Tables

```sql
-- ============================================================
-- PERSON & STUDENT
-- ============================================================

CREATE TABLE person (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    district_id       UUID NOT NULL REFERENCES district(id),
    person_type       VARCHAR(20) NOT NULL,          -- 'student','staff','parent','contact'
    first_name        VARCHAR(100) NOT NULL,
    middle_name       VARCHAR(100),
    last_name         VARCHAR(100) NOT NULL,
    suffix            VARCHAR(20),
    date_of_birth     DATE,
    gender            VARCHAR(20),                   -- CEDS element 000255
    email             VARCHAR(255),
    phone_primary     VARCHAR(20),
    preferred_language VARCHAR(10),                   -- ISO 639-1
    is_active         BOOLEAN NOT NULL DEFAULT TRUE,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_person_district ON person(district_id);
CREATE INDEX idx_person_type ON person(district_id, person_type);
CREATE INDEX idx_person_name ON person(last_name, first_name);

CREATE TABLE student (
    id                UUID PRIMARY KEY REFERENCES person(id),
    district_id       UUID NOT NULL REFERENCES district(id),
    state_student_id  VARCHAR(30),                   -- State-assigned student ID
    local_student_id  VARCHAR(30),                   -- District-assigned student ID
    birth_country     CHAR(2),                       -- ISO 3166-1
    ethnicity         VARCHAR(50),                   -- CEDS element 000837
    is_hispanic       BOOLEAN,                       -- CEDS element 000144
    ell_status        VARCHAR(30),                   -- English learner status
    free_reduced_lunch VARCHAR(20),                  -- CEDS element 000830
    immigration_status VARCHAR(30),
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX idx_student_state_id ON student(district_id, state_student_id)
    WHERE state_student_id IS NOT NULL;
CREATE UNIQUE INDEX idx_student_local_id ON student(district_id, local_student_id)
    WHERE local_student_id IS NOT NULL;

-- Student races (many-to-many — a student may report multiple races)
CREATE TABLE student_race (
    student_id        UUID NOT NULL REFERENCES student(id),
    race_code         VARCHAR(30) NOT NULL,          -- CEDS element 000317
    PRIMARY KEY (student_id, race_code)
);

-- Student addresses (a student may have home, mailing, temporary addresses)
CREATE TABLE student_address (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id        UUID NOT NULL REFERENCES student(id),
    address_type      VARCHAR(20) NOT NULL,          -- 'home','mailing','temporary'
    address_line1     VARCHAR(255) NOT NULL,
    address_line2     VARCHAR(255),
    city              VARCHAR(100) NOT NULL,
    state_code        CHAR(2),
    postal_code       VARCHAR(10),
    country_code      CHAR(2) DEFAULT 'US',
    is_primary        BOOLEAN NOT NULL DEFAULT FALSE,
    effective_date    DATE NOT NULL,
    end_date          DATE,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_student_address ON student_address(student_id);

-- Staff member extension of person
CREATE TABLE staff (
    id                UUID PRIMARY KEY REFERENCES person(id),
    district_id       UUID NOT NULL REFERENCES district(id),
    state_staff_id    VARCHAR(30),
    employee_number   VARCHAR(30),
    hire_date         DATE,
    highest_degree    VARCHAR(30),                   -- CEDS element 000048
    years_experience  SMALLINT,
    is_highly_qualified BOOLEAN,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_staff_district ON staff(district_id);
```

## Contact & Guardian Relationships

```sql
-- ============================================================
-- CONTACTS & GUARDIANS
-- ============================================================

CREATE TABLE student_contact (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id        UUID NOT NULL REFERENCES student(id),
    contact_person_id UUID NOT NULL REFERENCES person(id),
    relationship_type VARCHAR(30) NOT NULL,          -- 'mother','father','guardian','emergency'
    is_primary        BOOLEAN NOT NULL DEFAULT FALSE,
    is_emergency      BOOLEAN NOT NULL DEFAULT FALSE,
    has_custody        BOOLEAN,
    can_pickup        BOOLEAN NOT NULL DEFAULT FALSE,
    receives_mail     BOOLEAN NOT NULL DEFAULT TRUE,
    contact_priority  SMALLINT NOT NULL DEFAULT 1,   -- 1 = first contact
    lives_with_student BOOLEAN,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_student_contact_student ON student_contact(student_id);
CREATE INDEX idx_student_contact_person ON student_contact(contact_person_id);
```

## Academic Structure Tables

```sql
-- ============================================================
-- ACADEMIC CALENDAR & SESSIONS
-- ============================================================

CREATE TABLE academic_year (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    district_id       UUID NOT NULL REFERENCES district(id),
    name              VARCHAR(50) NOT NULL,          -- e.g. '2026-2027'
    start_date        DATE NOT NULL,
    end_date          DATE NOT NULL,
    is_current        BOOLEAN NOT NULL DEFAULT FALSE,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX idx_academic_year_current ON academic_year(district_id)
    WHERE is_current = TRUE;

CREATE TABLE grading_period (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    academic_year_id  UUID NOT NULL REFERENCES academic_year(id),
    school_id         UUID NOT NULL REFERENCES school(id),
    name              VARCHAR(50) NOT NULL,          -- 'Quarter 1', 'Semester 1', 'Trimester 2'
    period_type       VARCHAR(20) NOT NULL,          -- 'quarter','semester','trimester','year'
    sequence_number   SMALLINT NOT NULL,
    start_date        DATE NOT NULL,
    end_date          DATE NOT NULL,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_grading_period_school ON grading_period(school_id, academic_year_id);

CREATE TABLE calendar_day (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    school_id         UUID NOT NULL REFERENCES school(id),
    academic_year_id  UUID NOT NULL REFERENCES academic_year(id),
    calendar_date     DATE NOT NULL,
    day_type          VARCHAR(20) NOT NULL,          -- 'instructional','holiday','inservice','weekend'
    description       VARCHAR(100),
    UNIQUE (school_id, calendar_date)
);

CREATE INDEX idx_calendar_day_date ON calendar_day(school_id, calendar_date);

-- ============================================================
-- COURSES & SECTIONS
-- ============================================================

CREATE TABLE course (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    district_id       UUID NOT NULL REFERENCES district(id),
    course_code       VARCHAR(30) NOT NULL,
    course_title      VARCHAR(255) NOT NULL,
    subject_area      VARCHAR(50),                   -- CEDS element 000066
    grade_level       VARCHAR(5),                    -- target grade level
    credit_value      NUMERIC(4,2),
    is_honors         BOOLEAN NOT NULL DEFAULT FALSE,
    is_ap             BOOLEAN NOT NULL DEFAULT FALSE,
    description       TEXT,
    state_course_code VARCHAR(30),                   -- State-assigned course code
    is_active         BOOLEAN NOT NULL DEFAULT TRUE,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX idx_course_code ON course(district_id, course_code);

CREATE TABLE section (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    course_id         UUID NOT NULL REFERENCES course(id),
    school_id         UUID NOT NULL REFERENCES school(id),
    academic_year_id  UUID NOT NULL REFERENCES academic_year(id),
    section_code      VARCHAR(30) NOT NULL,          -- e.g. 'MATH101-A'
    room_number       VARCHAR(20),
    period_begin      SMALLINT,                      -- starting class period
    period_end        SMALLINT,                      -- ending class period
    max_enrollment    SMALLINT,
    is_active         BOOLEAN NOT NULL DEFAULT TRUE,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_section_school ON section(school_id, academic_year_id);
CREATE INDEX idx_section_course ON section(course_id);

-- Staff assignment to sections (a section can have multiple teachers)
CREATE TABLE section_staff (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    section_id        UUID NOT NULL REFERENCES section(id),
    staff_id          UUID NOT NULL REFERENCES staff(id),
    role              VARCHAR(30) NOT NULL DEFAULT 'teacher', -- 'teacher','aide','substitute'
    is_primary        BOOLEAN NOT NULL DEFAULT TRUE,
    start_date        DATE NOT NULL,
    end_date          DATE,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (section_id, staff_id, role)
);

CREATE INDEX idx_section_staff_section ON section_staff(section_id);
CREATE INDEX idx_section_staff_staff ON section_staff(staff_id);
```

## Enrollment Tables

```sql
-- ============================================================
-- ENROLLMENT (Ed-Fi: StudentSchoolAssociation + StudentSectionAssociation)
-- ============================================================

-- School-level enrollment
CREATE TABLE student_school_enrollment (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id        UUID NOT NULL REFERENCES student(id),
    school_id         UUID NOT NULL REFERENCES school(id),
    academic_year_id  UUID NOT NULL REFERENCES academic_year(id),
    entry_date        DATE NOT NULL,
    exit_date         DATE,
    grade_level       VARCHAR(5) NOT NULL,           -- CEDS: 'PK','KG','01'..'12'
    entry_type        VARCHAR(30),                   -- 'original','transfer','re-entry'
    exit_type         VARCHAR(30),                   -- 'graduated','transferred','withdrawn','expelled'
    enrollment_status VARCHAR(20) NOT NULL DEFAULT 'active', -- 'active','withdrawn','graduated','transferred'
    is_primary_school BOOLEAN NOT NULL DEFAULT TRUE,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_enrollment_student ON student_school_enrollment(student_id);
CREATE INDEX idx_enrollment_school ON student_school_enrollment(school_id, academic_year_id);
CREATE INDEX idx_enrollment_status ON student_school_enrollment(enrollment_status)
    WHERE enrollment_status = 'active';

-- Section-level enrollment (course registration)
CREATE TABLE student_section_enrollment (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id        UUID NOT NULL REFERENCES student(id),
    section_id        UUID NOT NULL REFERENCES section(id),
    enrollment_date   DATE NOT NULL,
    withdrawal_date   DATE,
    enrollment_status VARCHAR(20) NOT NULL DEFAULT 'active',
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (student_id, section_id)
);

CREATE INDEX idx_section_enrollment_section ON student_section_enrollment(section_id);
CREATE INDEX idx_section_enrollment_student ON student_section_enrollment(student_id);
```

## Attendance Tables

```sql
-- ============================================================
-- ATTENDANCE (Ed-Fi: AttendanceEvent model — event-based)
-- ============================================================

CREATE TABLE attendance_event (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id        UUID NOT NULL REFERENCES student(id),
    school_id         UUID NOT NULL REFERENCES school(id),
    attendance_date   DATE NOT NULL,
    event_type        VARCHAR(20) NOT NULL,          -- 'daily','period'
    section_id        UUID REFERENCES section(id),   -- NULL for daily attendance
    category          VARCHAR(30) NOT NULL,          -- 'present','absent_excused','absent_unexcused','tardy','early_departure'
    reason_code       VARCHAR(30),                   -- 'illness','family','suspension','field_trip'
    minutes_absent    SMALLINT,
    recorded_by       UUID REFERENCES staff(id),
    notes             TEXT,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_attendance_student_date ON attendance_event(student_id, attendance_date);
CREATE INDEX idx_attendance_school_date ON attendance_event(school_id, attendance_date);
CREATE INDEX idx_attendance_section ON attendance_event(section_id, attendance_date)
    WHERE section_id IS NOT NULL;

-- Attendance summary (materialised for performance — chronic absenteeism calculations)
CREATE TABLE attendance_summary (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id        UUID NOT NULL REFERENCES student(id),
    school_id         UUID NOT NULL REFERENCES school(id),
    academic_year_id  UUID NOT NULL REFERENCES academic_year(id),
    total_days_enrolled SMALLINT NOT NULL DEFAULT 0,
    days_present      SMALLINT NOT NULL DEFAULT 0,
    days_absent_excused SMALLINT NOT NULL DEFAULT 0,
    days_absent_unexcused SMALLINT NOT NULL DEFAULT 0,
    days_tardy        SMALLINT NOT NULL DEFAULT 0,
    attendance_rate   NUMERIC(5,2),                  -- calculated: present / enrolled * 100
    is_chronic_absent BOOLEAN NOT NULL DEFAULT FALSE, -- >= 10% absence rate
    last_calculated   TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (student_id, school_id, academic_year_id)
);

CREATE INDEX idx_attendance_summary_chronic ON attendance_summary(school_id, academic_year_id)
    WHERE is_chronic_absent = TRUE;
```

## Gradebook & Assessment Tables

```sql
-- ============================================================
-- GRADEBOOK (aligned with OneRoster 1.2 Gradebook Service)
-- ============================================================

CREATE TABLE grading_scale (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    district_id       UUID NOT NULL REFERENCES district(id),
    name              VARCHAR(100) NOT NULL,         -- 'Standard Letter Grade', 'Standards-Based 1-4'
    scale_type        VARCHAR(20) NOT NULL,          -- 'letter','numeric','standards_based','pass_fail'
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE grading_scale_level (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    grading_scale_id  UUID NOT NULL REFERENCES grading_scale(id),
    level_code        VARCHAR(5) NOT NULL,           -- 'A','B','C','D','F' or '4','3','2','1'
    level_name        VARCHAR(50) NOT NULL,
    numeric_min       NUMERIC(5,2),
    numeric_max       NUMERIC(5,2),
    gpa_value         NUMERIC(3,2),
    sort_order        SMALLINT NOT NULL,
    is_passing        BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE INDEX idx_scale_level ON grading_scale_level(grading_scale_id);

-- Assignment categories (OneRoster: lineItemCategory)
CREATE TABLE assignment_category (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    section_id        UUID NOT NULL REFERENCES section(id),
    name              VARCHAR(100) NOT NULL,         -- 'Homework','Test','Quiz','Project'
    weight            NUMERIC(5,2),                  -- percentage weight in final grade
    drop_lowest       SMALLINT DEFAULT 0,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_assignment_cat_section ON assignment_category(section_id);

-- Assignments (OneRoster: lineItem)
CREATE TABLE assignment (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    section_id        UUID NOT NULL REFERENCES section(id),
    category_id       UUID REFERENCES assignment_category(id),
    grading_period_id UUID REFERENCES grading_period(id),
    title             VARCHAR(255) NOT NULL,
    description       TEXT,
    due_date          DATE,
    assign_date       DATE,
    points_possible   NUMERIC(7,2) NOT NULL,
    is_extra_credit   BOOLEAN NOT NULL DEFAULT FALSE,
    is_published      BOOLEAN NOT NULL DEFAULT FALSE,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_assignment_section ON assignment(section_id);
CREATE INDEX idx_assignment_due ON assignment(section_id, due_date);

-- Student scores (OneRoster: result)
CREATE TABLE student_score (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    assignment_id     UUID NOT NULL REFERENCES assignment(id),
    student_id        UUID NOT NULL REFERENCES student(id),
    score             NUMERIC(7,2),
    letter_grade      VARCHAR(5),
    status            VARCHAR(20) NOT NULL DEFAULT 'pending', -- 'pending','graded','exempt','missing','incomplete'
    submitted_at      TIMESTAMPTZ,
    graded_by         UUID REFERENCES staff(id),
    graded_at         TIMESTAMPTZ,
    comment           TEXT,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (assignment_id, student_id)
);

CREATE INDEX idx_score_student ON student_score(student_id);
CREATE INDEX idx_score_assignment ON student_score(assignment_id);

-- Final grades per grading period (report card grades)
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
    teacher_comment   TEXT,
    calculated_at     TIMESTAMPTZ,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (student_id, section_id, grading_period_id)
);

CREATE INDEX idx_final_grade_student ON final_grade(student_id, grading_period_id);
CREATE INDEX idx_final_grade_section ON final_grade(section_id, grading_period_id);
```

## Special Education (IEP) Tables

```sql
-- ============================================================
-- SPECIAL EDUCATION / IEP (IDEA compliance)
-- ============================================================

CREATE TABLE iep (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id        UUID NOT NULL REFERENCES student(id),
    school_id         UUID NOT NULL REFERENCES school(id),
    iep_status        VARCHAR(20) NOT NULL,          -- 'draft','active','amended','expired','exited'
    eligibility_date  DATE,
    initial_iep_date  DATE,
    current_iep_date  DATE NOT NULL,
    next_annual_review DATE NOT NULL,
    triennial_review_date DATE,
    exit_date         DATE,
    exit_reason       VARCHAR(50),
    primary_disability VARCHAR(50) NOT NULL,         -- IDEA disability category
    secondary_disability VARCHAR(50),
    placement_type    VARCHAR(50),                   -- 'general_ed','resource','self_contained','separate_school'
    lre_percentage    NUMERIC(5,2),                  -- Least Restrictive Environment %
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_iep_student ON iep(student_id);
CREATE INDEX idx_iep_review ON iep(next_annual_review) WHERE iep_status = 'active';

CREATE TABLE iep_goal (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    iep_id            UUID NOT NULL REFERENCES iep(id),
    goal_area         VARCHAR(50) NOT NULL,          -- 'reading','math','behaviour','speech','motor'
    goal_description  TEXT NOT NULL,
    baseline          TEXT,
    measurable_target TEXT NOT NULL,
    measurement_method VARCHAR(50),                  -- 'observation','test','work_sample','data_collection'
    target_date       DATE NOT NULL,
    status            VARCHAR(20) NOT NULL DEFAULT 'active', -- 'active','met','not_met','discontinued'
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_iep_goal ON iep_goal(iep_id);

CREATE TABLE iep_service (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    iep_id            UUID NOT NULL REFERENCES iep(id),
    service_type      VARCHAR(50) NOT NULL,          -- 'speech_therapy','occupational_therapy','counseling','resource_room'
    provider_id       UUID REFERENCES staff(id),
    frequency         VARCHAR(50) NOT NULL,          -- e.g. '2x/week', '30 min/day'
    minutes_per_session SMALLINT,
    sessions_per_week NUMERIC(3,1),
    location          VARCHAR(50),                   -- 'general_ed','pull_out','therapy_room'
    start_date        DATE NOT NULL,
    end_date          DATE,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_iep_service ON iep_service(iep_id);

CREATE TABLE iep_service_log (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    iep_service_id    UUID NOT NULL REFERENCES iep_service(id),
    student_id        UUID NOT NULL REFERENCES student(id),
    service_date      DATE NOT NULL,
    duration_minutes  SMALLINT NOT NULL,
    provider_id       UUID NOT NULL REFERENCES staff(id),
    status            VARCHAR(20) NOT NULL,          -- 'delivered','student_absent','provider_absent','cancelled'
    notes             TEXT,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_service_log_service ON iep_service_log(iep_service_id, service_date);
CREATE INDEX idx_service_log_student ON iep_service_log(student_id, service_date);

CREATE TABLE iep_accommodation (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    iep_id            UUID NOT NULL REFERENCES iep(id),
    category          VARCHAR(50) NOT NULL,          -- 'presentation','response','setting','timing'
    description       TEXT NOT NULL,
    applies_to        VARCHAR(50),                   -- 'classroom','testing','both'
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE iep_team_member (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    iep_id            UUID NOT NULL REFERENCES iep(id),
    person_id         UUID NOT NULL REFERENCES person(id),
    role              VARCHAR(50) NOT NULL,          -- 'parent','general_ed_teacher','special_ed_teacher','psychologist','slp','administrator'
    UNIQUE (iep_id, person_id, role)
);
```

## Health Records Tables

```sql
-- ============================================================
-- HEALTH RECORDS (HIPAA-applicable)
-- ============================================================

CREATE TABLE student_health_record (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id        UUID NOT NULL REFERENCES student(id),
    blood_type        VARCHAR(5),
    has_health_plan   BOOLEAN NOT NULL DEFAULT FALSE,
    health_notes      TEXT,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (student_id)
);

CREATE TABLE immunisation (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id        UUID NOT NULL REFERENCES student(id),
    vaccine_type      VARCHAR(50) NOT NULL,          -- 'DTaP','MMR','Polio','Hepatitis_B','Varicella'
    dose_number       SMALLINT NOT NULL,
    date_administered DATE NOT NULL,
    exemption_type    VARCHAR(30),                   -- 'medical','religious','philosophical'
    exemption_date    DATE,
    provider_name     VARCHAR(100),
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_immunisation_student ON immunisation(student_id);

CREATE TABLE student_allergy (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id        UUID NOT NULL REFERENCES student(id),
    allergen          VARCHAR(100) NOT NULL,
    severity          VARCHAR(20) NOT NULL,          -- 'mild','moderate','severe','life_threatening'
    reaction_description TEXT,
    action_plan       TEXT,
    has_epipen        BOOLEAN NOT NULL DEFAULT FALSE,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_allergy_student ON student_allergy(student_id);

CREATE TABLE nurse_visit (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id        UUID NOT NULL REFERENCES student(id),
    school_id         UUID NOT NULL REFERENCES school(id),
    visit_date        DATE NOT NULL,
    visit_time        TIME NOT NULL,
    reason            VARCHAR(100) NOT NULL,
    treatment         TEXT,
    disposition       VARCHAR(30) NOT NULL,          -- 'returned_to_class','sent_home','emergency','parent_called'
    recorded_by       UUID REFERENCES staff(id),
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_nurse_visit_student ON nurse_visit(student_id, visit_date);
```

## Behaviour & Discipline Tables

```sql
-- ============================================================
-- BEHAVIOUR & DISCIPLINE
-- ============================================================

CREATE TABLE discipline_incident (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    school_id         UUID NOT NULL REFERENCES school(id),
    incident_date     DATE NOT NULL,
    incident_time     TIME,
    location          VARCHAR(100),                  -- 'classroom','cafeteria','playground','bus'
    description       TEXT NOT NULL,
    reported_by       UUID REFERENCES staff(id),
    severity          VARCHAR(20),                   -- 'minor','moderate','major'
    is_weapon_involved BOOLEAN NOT NULL DEFAULT FALSE,
    is_drug_involved  BOOLEAN NOT NULL DEFAULT FALSE,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_incident_school ON discipline_incident(school_id, incident_date);

CREATE TABLE discipline_incident_student (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    incident_id       UUID NOT NULL REFERENCES discipline_incident(id),
    student_id        UUID NOT NULL REFERENCES student(id),
    role              VARCHAR(20) NOT NULL,          -- 'offender','victim','witness'
    infraction_code   VARCHAR(30),
    action_taken      VARCHAR(50),                   -- 'warning','detention','suspension_in','suspension_out','expulsion'
    action_start_date DATE,
    action_end_date   DATE,
    days_suspended    NUMERIC(4,1),
    notes             TEXT
);

CREATE INDEX idx_incident_student ON discipline_incident_student(student_id);
CREATE INDEX idx_incident_ref ON discipline_incident_student(incident_id);
```

## Communication & Notification Tables

```sql
-- ============================================================
-- COMMUNICATION
-- ============================================================

CREATE TABLE message (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    school_id         UUID NOT NULL REFERENCES school(id),
    sender_id         UUID NOT NULL REFERENCES person(id),
    subject           VARCHAR(255),
    body              TEXT NOT NULL,
    message_type      VARCHAR(20) NOT NULL,          -- 'direct','announcement','notification'
    priority          VARCHAR(10) DEFAULT 'normal',  -- 'low','normal','high','urgent'
    sent_at           TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE message_recipient (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    message_id        UUID NOT NULL REFERENCES message(id),
    recipient_id      UUID NOT NULL REFERENCES person(id),
    read_at           TIMESTAMPTZ,
    channel           VARCHAR(20) NOT NULL DEFAULT 'portal', -- 'portal','email','sms','push'
    delivery_status   VARCHAR(20) NOT NULL DEFAULT 'pending'
);

CREATE INDEX idx_msg_recipient ON message_recipient(recipient_id, read_at);
```

## Consent & Audit Tables

```sql
-- ============================================================
-- FERPA CONSENT & AUDIT TRAIL
-- ============================================================

CREATE TABLE consent_record (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id        UUID NOT NULL REFERENCES student(id),
    consent_type      VARCHAR(50) NOT NULL,          -- 'ferpa_directory','ferpa_disclosure','coppa_parental','photo_release'
    granted_by        UUID NOT NULL REFERENCES person(id), -- parent/guardian
    granted_at        TIMESTAMPTZ NOT NULL,
    revoked_at        TIMESTAMPTZ,
    verification_method VARCHAR(30),                 -- 'electronic_signature','paper_form','email_confirmation'
    third_party_name  VARCHAR(255),                  -- who the disclosure is to
    purpose           TEXT,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_consent_student ON consent_record(student_id);

CREATE TABLE audit_log (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    table_name        VARCHAR(100) NOT NULL,
    record_id         UUID NOT NULL,
    action            VARCHAR(10) NOT NULL,          -- 'INSERT','UPDATE','DELETE','SELECT'
    actor_id          UUID,                          -- person who performed the action
    actor_ip          INET,
    old_values        JSONB,
    new_values        JSONB,
    occurred_at       TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (occurred_at);

-- Partition audit logs by month for performance
CREATE TABLE audit_log_2026_09 PARTITION OF audit_log
    FOR VALUES FROM ('2026-09-01') TO ('2026-10-01');

CREATE INDEX idx_audit_record ON audit_log(table_name, record_id);
CREATE INDEX idx_audit_actor ON audit_log(actor_id, occurred_at);
```

## AI / Analytics Tables

```sql
-- ============================================================
-- AI EARLY WARNING & ANALYTICS
-- ============================================================

CREATE TABLE risk_score (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id        UUID NOT NULL REFERENCES student(id),
    school_id         UUID NOT NULL REFERENCES school(id),
    academic_year_id  UUID NOT NULL REFERENCES academic_year(id),
    risk_type         VARCHAR(30) NOT NULL,          -- 'dropout','chronic_absence','academic_failure'
    score             NUMERIC(5,4) NOT NULL,         -- 0.0000 to 1.0000
    confidence        NUMERIC(5,4),
    risk_level        VARCHAR(10) NOT NULL,          -- 'low','moderate','high','critical'
    contributing_factors JSONB,
    -- Example contributing_factors:
    -- {"attendance_rate": 0.82, "gpa_trend": "declining", "discipline_count": 3,
    --  "grade_failures": 2, "recent_transfer": true}
    model_version     VARCHAR(30) NOT NULL,
    calculated_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_risk_student ON risk_score(student_id, academic_year_id);
CREATE INDEX idx_risk_level ON risk_score(school_id, risk_level)
    WHERE risk_level IN ('high','critical');
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organisation | 2 | district, school |
| Person & Identity | 5 | person, student, student_race, student_address, staff |
| Contacts | 1 | student_contact |
| Academic Structure | 4 | academic_year, grading_period, calendar_day, course |
| Sections & Staff | 2 | section, section_staff |
| Enrollment | 2 | student_school_enrollment, student_section_enrollment |
| Attendance | 2 | attendance_event, attendance_summary |
| Gradebook | 5 | grading_scale, grading_scale_level, assignment_category, assignment, student_score |
| Report Card | 1 | final_grade |
| Special Education | 5 | iep, iep_goal, iep_service, iep_service_log, iep_accommodation, iep_team_member |
| Health | 4 | student_health_record, immunisation, student_allergy, nurse_visit |
| Behaviour | 2 | discipline_incident, discipline_incident_student |
| Communication | 2 | message, message_recipient |
| Consent & Audit | 2 | consent_record, audit_log |
| AI / Analytics | 1 | risk_score |
| **Total** | **~40** | |

---

## Key Design Decisions

1. **Ed-Fi entity alignment** — Table names and relationships mirror Ed-Fi UDM v6.0 (StudentSchoolAssociation becomes student_school_enrollment, AttendanceEvent becomes attendance_event) so the Ed-Fi API layer can query tables with minimal transformation.

2. **Person supertype pattern** — A single `person` table holds shared demographic fields for students, staff, parents, and contacts. The `student` and `staff` tables extend it via shared primary key (1:1). This avoids duplicating name/contact columns across entity types and simplifies contact relationships.

3. **Event-based attendance** — Following Ed-Fi, attendance is recorded as events (absences, tardies) rather than daily present/absent rows for every student. This is storage-efficient for schools where most students are present most days.

4. **Materialised attendance summaries** — The `attendance_summary` table is denormalised for performance. Chronic absenteeism calculations and early-warning dashboards query this table rather than aggregating millions of attendance events in real time.

5. **OneRoster-aligned gradebook** — Assignment categories, assignments (line items), and scores (results) follow the OneRoster 1.2 Gradebook Service information model, enabling direct OneRoster API responses from the database.

6. **IDEA-compliant IEP structure** — IEP tracking decomposes into goals, services, service logs, accommodations, and team members as separate tables, enabling compliance reporting on service delivery rates and deadline adherence.

7. **Partitioned audit logs** — The audit_log table is partitioned by month to handle high write volumes without degrading query performance on recent audit data.

8. **UUID primary keys throughout** — Supports distributed deployments, API exposure without sequential ID enumeration, and future multi-district federation.

9. **Multi-tenant via district_id** — Every top-level entity includes district_id for row-level scoping. PostgreSQL Row Level Security policies can enforce tenant isolation at the database level.

10. **JSONB for AI model outputs** — Risk scores use a JSONB column for contributing factors, allowing the AI model to evolve its feature set without schema migrations while keeping the core risk score and level in typed columns.
