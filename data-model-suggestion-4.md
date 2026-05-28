# Data Model Suggestion 4: Graph-Relational Hybrid

> Project: School Information System · Created: 2026-05-19

## Philosophy

This model combines traditional relational tables for operational CRUD (student records, attendance, grades) with a property graph layer for relationship-heavy queries. The graph layer models the dense network of connections between people, schools, courses, IEP teams, and family units that are central to a K-12 SIS but expensive to query in a purely relational model.

The motivation comes from the observation that many of the most important queries in a school information system are graph traversals: "which teachers share students with IEPs?", "trace a student's full educational pathway across schools and districts", "show all adults authorised to interact with this student (IEP team + guardians + emergency contacts + bus drivers)", "find students whose siblings attend different schools for coordination", "identify counsellors connected to students with the highest risk scores." These queries require multi-hop joins in a relational model but are natural graph traversals.

The architecture uses PostgreSQL for both layers: relational tables for core entities (optimised for CRUD, reporting, and standards-based API responses) and a generic `graph_node`/`graph_edge` table pair that forms a lightweight property graph within the same database. This avoids the operational complexity of running a separate graph database (Neo4j) while still enabling efficient relationship queries. For deployments that need heavier graph workloads, the graph layer can be migrated to Apache AGE (a PostgreSQL extension that adds Cypher query language support) or a dedicated graph database without changing the relational core.

**Best for:** Districts and organisations where relationship visibility is a priority — conflict-of-interest detection, IEP team coordination, family-unit management, student pathway analysis, and AI models that consume relationship features.

**Trade-offs:**
- (+) Relationship queries that require 4-5 JOINs in a relational model become single graph traversals
- (+) IEP team networks, family units, and student-teacher connections are first-class graph structures
- (+) AI/ML models can consume graph features (node degree, path length, clustering coefficient) directly
- (+) The graph layer is additive — the relational core still handles all standard CRUD and reporting
- (+) Same PostgreSQL instance — no separate graph database infrastructure
- (-) Dual-write complexity — changes to relational tables must be reflected in the graph layer
- (-) The generic graph schema (node/edge tables) sacrifices type safety for flexibility
- (-) Graph queries on a relational graph emulation are slower than native graph databases for very large traversals
- (-) Additional storage overhead for the graph layer (edges duplicate relationship information from relational FKs)
- (-) Developers need to understand both relational and graph query patterns

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| Ed-Fi Data Standard v6.0 | Relational tables align with Ed-Fi entities; graph edges model Ed-Fi associations (StudentSchoolAssociation, StudentSectionAssociation, StaffSectionAssociation) as first-class relationships |
| CEDS v12 | Relational column names follow CEDS element definitions |
| IMS OneRoster 1.2 | OneRoster Enrollment entity maps to graph edges between User and Class nodes; API responses served from relational tables |
| SIF 3.5 | SIF relationship objects (StudentSchoolEnrollment, TeachingGroup) map naturally to typed graph edges |
| FERPA | Graph traversal of "who can access this student's records" provides instant visibility into data access authorisation chains |
| IDEA | IEP team membership modeled as graph edges enables team coordination queries and conflict detection |
| ISO 3166-1/2 | Jurisdiction nodes in the graph enable geographic hierarchy traversals |

---

## Relational Core — Entity Tables

```sql
-- ============================================================
-- RELATIONAL CORE: ORGANISATION
-- ============================================================

CREATE TABLE district (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name              VARCHAR(255) NOT NULL,
    nces_district_id  VARCHAR(12) UNIQUE,
    state_code        CHAR(2) NOT NULL,
    country_code      CHAR(2) NOT NULL DEFAULT 'US',
    timezone          VARCHAR(40) NOT NULL DEFAULT 'America/New_York',
    is_active         BOOLEAN NOT NULL DEFAULT TRUE,
    config            JSONB NOT NULL DEFAULT '{}',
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
    is_active         BOOLEAN NOT NULL DEFAULT TRUE,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_school_district ON school(district_id);

-- ============================================================
-- RELATIONAL CORE: PEOPLE
-- ============================================================

CREATE TABLE person (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    district_id       UUID NOT NULL REFERENCES district(id),
    person_type       VARCHAR(20) NOT NULL,
    first_name        VARCHAR(100) NOT NULL,
    middle_name       VARCHAR(100),
    last_name         VARCHAR(100) NOT NULL,
    date_of_birth     DATE,
    gender            VARCHAR(20),
    email             VARCHAR(255),
    phone             VARCHAR(20),
    preferred_language VARCHAR(10),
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
    state_student_id  VARCHAR(30),
    local_student_id  VARCHAR(30),
    ethnicity         VARCHAR(50),
    is_hispanic       BOOLEAN,
    ell_status        VARCHAR(30),
    free_reduced_lunch VARCHAR(20),
    has_iep           BOOLEAN NOT NULL DEFAULT FALSE,
    enrollment_status VARCHAR(20) NOT NULL DEFAULT 'active',
    demographics      JSONB NOT NULL DEFAULT '{}',
    state_fields      JSONB NOT NULL DEFAULT '{}',
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_student_district ON student(district_id, enrollment_status);

CREATE TABLE staff (
    id                UUID PRIMARY KEY REFERENCES person(id),
    district_id       UUID NOT NULL REFERENCES district(id),
    state_staff_id    VARCHAR(30),
    employee_number   VARCHAR(30),
    role_type         VARCHAR(30) NOT NULL,
    hire_date         DATE,
    profile           JSONB NOT NULL DEFAULT '{}',
    is_active         BOOLEAN NOT NULL DEFAULT TRUE,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_staff_district ON staff(district_id);
```

## Relational Core — Academic & Operational Tables

```sql
-- ============================================================
-- RELATIONAL CORE: ACADEMIC STRUCTURE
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

CREATE TABLE course (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    district_id       UUID NOT NULL REFERENCES district(id),
    course_code       VARCHAR(30) NOT NULL,
    course_title      VARCHAR(255) NOT NULL,
    subject_area      VARCHAR(50),
    credit_value      NUMERIC(4,2),
    metadata          JSONB NOT NULL DEFAULT '{}',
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
    section_code      VARCHAR(30) NOT NULL,
    room_number       VARCHAR(20),
    max_enrollment    SMALLINT,
    schedule          JSONB NOT NULL DEFAULT '{}',
    is_active         BOOLEAN NOT NULL DEFAULT TRUE,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_section_school ON section(school_id, academic_year_id);

-- ============================================================
-- RELATIONAL CORE: ATTENDANCE
-- ============================================================

CREATE TABLE attendance (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id        UUID NOT NULL REFERENCES student(id),
    school_id         UUID NOT NULL REFERENCES school(id),
    attendance_date   DATE NOT NULL,
    daily_status      VARCHAR(30) NOT NULL,
    section_id        UUID REFERENCES section(id),
    reason_code       VARCHAR(30),
    recorded_by       UUID REFERENCES staff(id),
    period_detail     JSONB,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (student_id, attendance_date) -- for daily; period attendance uses section_id
);

CREATE INDEX idx_attendance_school ON attendance(school_id, attendance_date);
CREATE INDEX idx_attendance_student ON attendance(student_id, attendance_date);

-- ============================================================
-- RELATIONAL CORE: GRADEBOOK
-- ============================================================

CREATE TABLE assignment (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    section_id        UUID NOT NULL REFERENCES section(id),
    grading_period_id UUID REFERENCES grading_period(id),
    title             VARCHAR(255) NOT NULL,
    category          VARCHAR(50),
    due_date          DATE,
    points_possible   NUMERIC(7,2) NOT NULL,
    details           JSONB NOT NULL DEFAULT '{}',
    is_published      BOOLEAN NOT NULL DEFAULT FALSE,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_assignment_section ON assignment(section_id);

CREATE TABLE student_score (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    assignment_id     UUID NOT NULL REFERENCES assignment(id),
    student_id        UUID NOT NULL REFERENCES student(id),
    score             NUMERIC(7,2),
    status            VARCHAR(20) NOT NULL DEFAULT 'pending',
    graded_by         UUID REFERENCES staff(id),
    graded_at         TIMESTAMPTZ,
    score_detail      JSONB,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (assignment_id, student_id)
);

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
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (student_id, section_id, grading_period_id)
);

-- ============================================================
-- RELATIONAL CORE: IEP
-- ============================================================

CREATE TABLE iep (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id        UUID NOT NULL REFERENCES student(id),
    school_id         UUID NOT NULL REFERENCES school(id),
    status            VARCHAR(20) NOT NULL,
    primary_disability VARCHAR(50) NOT NULL,
    current_iep_date  DATE NOT NULL,
    next_annual_review DATE NOT NULL,
    triennial_review  DATE,
    placement_type    VARCHAR(50),
    lre_percentage    NUMERIC(5,2),
    goals             JSONB NOT NULL DEFAULT '[]',
    services          JSONB NOT NULL DEFAULT '[]',
    accommodations    JSONB NOT NULL DEFAULT '[]',
    state_form_data   JSONB NOT NULL DEFAULT '{}',
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_iep_student ON iep(student_id);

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
```

## Property Graph Layer

```sql
-- ============================================================
-- PROPERTY GRAPH LAYER
-- ============================================================
-- A lightweight property graph stored in PostgreSQL.
-- Nodes reference entities in relational tables via entity_id.
-- Edges represent typed, directed relationships with properties.

CREATE TABLE graph_node (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    district_id       UUID NOT NULL REFERENCES district(id),
    node_type         VARCHAR(30) NOT NULL,          -- 'student','staff','parent','school','section','course','iep','family_unit'
    entity_id         UUID NOT NULL,                 -- FK to the relational table (student.id, staff.id, school.id, etc.)
    label             VARCHAR(255),                  -- human-readable label: "Maria Garcia", "Math 101 - Section A"
    properties        JSONB NOT NULL DEFAULT '{}',   -- indexed node properties for graph queries
    -- properties example for student node:
    -- {"grade_level": "08", "enrollment_status": "active", "has_iep": true, "risk_level": "high"}
    -- properties example for staff node:
    -- {"role_type": "teacher", "subjects": ["math","science"]}
    is_active         BOOLEAN NOT NULL DEFAULT TRUE,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX idx_graph_node_entity ON graph_node(node_type, entity_id);
CREATE INDEX idx_graph_node_type ON graph_node(district_id, node_type);
CREATE INDEX idx_graph_node_props ON graph_node USING GIN (properties);

CREATE TABLE graph_edge (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    district_id       UUID NOT NULL REFERENCES district(id),
    source_node_id    UUID NOT NULL REFERENCES graph_node(id),
    target_node_id    UUID NOT NULL REFERENCES graph_node(id),
    edge_type         VARCHAR(50) NOT NULL,          -- relationship type (see catalogue below)
    properties        JSONB NOT NULL DEFAULT '{}',   -- edge-specific attributes
    weight            NUMERIC(5,2) DEFAULT 1.0,      -- for weighted graph algorithms
    effective_from    DATE,                          -- temporal: when this relationship started
    effective_to      DATE,                          -- temporal: when this relationship ended (NULL = current)
    is_active         BOOLEAN NOT NULL DEFAULT TRUE,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Core indexes for graph traversal
CREATE INDEX idx_graph_edge_source ON graph_edge(source_node_id, edge_type)
    WHERE is_active = TRUE;
CREATE INDEX idx_graph_edge_target ON graph_edge(target_node_id, edge_type)
    WHERE is_active = TRUE;
CREATE INDEX idx_graph_edge_type ON graph_edge(district_id, edge_type)
    WHERE is_active = TRUE;
CREATE INDEX idx_graph_edge_temporal ON graph_edge(effective_from, effective_to)
    WHERE is_active = TRUE;
CREATE INDEX idx_graph_edge_props ON graph_edge USING GIN (properties);

-- Prevent duplicate active edges of the same type between the same nodes
CREATE UNIQUE INDEX idx_graph_edge_unique ON graph_edge(source_node_id, target_node_id, edge_type)
    WHERE is_active = TRUE AND effective_to IS NULL;
```

## Edge Type Catalogue

```sql
-- ============================================================
-- EDGE TYPE CATALOGUE
-- ============================================================
-- Documents all relationship types in the graph.

-- ORGANISATIONAL HIERARCHY
-- school ──BELONGS_TO──> district
-- section ──OFFERED_AT──> school
-- section ──INSTANCE_OF──> course
-- course ──OFFERED_BY──> district

-- ENROLLMENT RELATIONSHIPS
-- student ──ENROLLED_IN──> school          (properties: {grade_level, entry_date, exit_date, status})
-- student ──REGISTERED_IN──> section       (properties: {enrollment_date, status})

-- TEACHING RELATIONSHIPS
-- staff ──TEACHES──> section               (properties: {role: "primary"|"aide", start_date})
-- staff ──ASSIGNED_TO──> school            (properties: {role: "teacher"|"admin"|"counselor"})

-- FAMILY RELATIONSHIPS
-- parent ──GUARDIAN_OF──> student           (properties: {relationship, is_primary, has_custody, can_pickup})
-- student ──SIBLING_OF──> student           (properties: {confirmed, same_household})
-- parent ──MEMBER_OF──> family_unit
-- student ──MEMBER_OF──> family_unit

-- IEP TEAM RELATIONSHIPS
-- person ──IEP_TEAM_MEMBER──> iep          (properties: {role: "parent"|"sped_teacher"|"gen_ed_teacher"|"slp"|"psych"})
-- staff ──PROVIDES_SERVICE──> student       (properties: {service_type, iep_id, frequency})

-- CONTACT & AUTHORISATION
-- parent ──EMERGENCY_CONTACT──> student    (properties: {priority, contact_phone})
-- person ──AUTHORISED_PICKUP──> student     (properties: {verified_at, photo_id_on_file})
-- person ──CAN_ACCESS_RECORDS──> student    (properties: {ferpa_access_level, consent_id})

-- ACADEMIC PREREQUISITES
-- course ──PREREQUISITE_FOR──> course       (properties: {required: true|false})

-- AI / RISK
-- student ──AT_RISK──> school              (properties: {risk_type, score, risk_level, calculated_at})
-- staff ──MONITORS──> student              (properties: {role: "counselor"|"teacher", since})
```

## Graph Query Examples

```sql
-- ============================================================
-- GRAPH QUERIES: Relationship traversals using recursive CTEs
-- ============================================================

-- 1. Find all adults authorised to interact with a specific student
--    (guardians + IEP team + emergency contacts + authorised pickup)

SELECT
    gn_person.entity_id AS person_id,
    gn_person.label AS person_name,
    ge.edge_type AS relationship,
    ge.properties AS relationship_details
FROM graph_node gn_student
JOIN graph_edge ge ON ge.target_node_id = gn_student.id
JOIN graph_node gn_person ON gn_person.id = ge.source_node_id
WHERE gn_student.node_type = 'student'
  AND gn_student.entity_id = '550e8400-e29b-41d4-a716-446655440000'
  AND ge.edge_type IN ('GUARDIAN_OF', 'IEP_TEAM_MEMBER', 'EMERGENCY_CONTACT',
                        'AUTHORISED_PICKUP', 'CAN_ACCESS_RECORDS')
  AND ge.is_active = TRUE;


-- 2. Find all teachers who share IEP students with a given teacher
--    (useful for collaboration and scheduling coordination)

WITH teacher_iep_students AS (
    -- Students with IEPs taught by the target teacher
    SELECT DISTINCT gn_student.entity_id AS student_id
    FROM graph_node gn_teacher
    JOIN graph_edge ge_teaches ON ge_teaches.source_node_id = gn_teacher.id
    JOIN graph_node gn_section ON gn_section.id = ge_teaches.target_node_id
    JOIN graph_edge ge_enrolled ON ge_enrolled.target_node_id = gn_section.id
    JOIN graph_node gn_student ON gn_student.id = ge_enrolled.source_node_id
    WHERE gn_teacher.entity_id = '880e8400-target-teacher-uuid'
      AND ge_teaches.edge_type = 'TEACHES'
      AND ge_enrolled.edge_type = 'REGISTERED_IN'
      AND gn_student.properties->>'has_iep' = 'true'
      AND ge_teaches.is_active = TRUE
      AND ge_enrolled.is_active = TRUE
)
SELECT DISTINCT
    gn_other_teacher.entity_id AS colleague_id,
    gn_other_teacher.label AS colleague_name,
    COUNT(DISTINCT tis.student_id) AS shared_iep_students
FROM teacher_iep_students tis
JOIN graph_node gn_student ON gn_student.entity_id = tis.student_id
                            AND gn_student.node_type = 'student'
JOIN graph_edge ge_enrolled ON ge_enrolled.source_node_id = gn_student.id
                             AND ge_enrolled.edge_type = 'REGISTERED_IN'
                             AND ge_enrolled.is_active = TRUE
JOIN graph_node gn_section ON gn_section.id = ge_enrolled.target_node_id
JOIN graph_edge ge_teaches ON ge_teaches.target_node_id = gn_section.id
                            AND ge_teaches.edge_type = 'TEACHES'
                            AND ge_teaches.is_active = TRUE
JOIN graph_node gn_other_teacher ON gn_other_teacher.id = ge_teaches.source_node_id
WHERE gn_other_teacher.entity_id != '880e8400-target-teacher-uuid'
GROUP BY gn_other_teacher.entity_id, gn_other_teacher.label
ORDER BY shared_iep_students DESC;


-- 3. Trace a student's full educational pathway across schools

SELECT
    gn_school.label AS school_name,
    ge.properties->>'grade_level' AS grade_level,
    ge.effective_from AS enrolled_from,
    ge.effective_to AS enrolled_until,
    ge.properties->>'status' AS status
FROM graph_node gn_student
JOIN graph_edge ge ON ge.source_node_id = gn_student.id
                    AND ge.edge_type = 'ENROLLED_IN'
JOIN graph_node gn_school ON gn_school.id = ge.target_node_id
WHERE gn_student.entity_id = '550e8400-student-uuid'
  AND gn_student.node_type = 'student'
ORDER BY ge.effective_from ASC;


-- 4. Find all siblings across all schools in a district
--    (for family coordination, bus routing, fee discounts)

SELECT
    gn_s1.label AS student_1,
    gn_s1.properties->>'grade_level' AS grade_1,
    gn_s2.label AS student_2,
    gn_s2.properties->>'grade_level' AS grade_2,
    ge.properties->>'same_household' AS same_household
FROM graph_edge ge
JOIN graph_node gn_s1 ON gn_s1.id = ge.source_node_id
JOIN graph_node gn_s2 ON gn_s2.id = ge.target_node_id
WHERE ge.edge_type = 'SIBLING_OF'
  AND ge.is_active = TRUE
  AND ge.district_id = 'district-uuid';


-- 5. Family unit graph: find the complete family network for a student

WITH RECURSIVE family_network AS (
    -- Start from the student
    SELECT
        gn.id AS node_id,
        gn.entity_id,
        gn.node_type,
        gn.label,
        0 AS depth
    FROM graph_node gn
    WHERE gn.entity_id = '550e8400-student-uuid'
      AND gn.node_type = 'student'

    UNION ALL

    -- Traverse family edges (GUARDIAN_OF, SIBLING_OF, MEMBER_OF family_unit)
    SELECT
        gn_next.id,
        gn_next.entity_id,
        gn_next.node_type,
        gn_next.label,
        fn.depth + 1
    FROM family_network fn
    JOIN graph_edge ge ON (ge.source_node_id = fn.node_id OR ge.target_node_id = fn.node_id)
                        AND ge.is_active = TRUE
                        AND ge.edge_type IN ('GUARDIAN_OF', 'SIBLING_OF', 'MEMBER_OF')
    JOIN graph_node gn_next ON gn_next.id = CASE
        WHEN ge.source_node_id = fn.node_id THEN ge.target_node_id
        ELSE ge.source_node_id
    END
    WHERE fn.depth < 3  -- limit traversal depth
      AND gn_next.id != fn.node_id
)
SELECT DISTINCT entity_id, node_type, label, depth
FROM family_network
ORDER BY depth, node_type;


-- 6. FERPA access chain: who has been granted access to a student's records?

SELECT
    gn_person.label AS person_name,
    gn_person.node_type AS person_type,
    ge.properties->>'ferpa_access_level' AS access_level,
    ge.properties->>'consent_id' AS consent_reference,
    ge.effective_from AS access_granted
FROM graph_node gn_student
JOIN graph_edge ge ON ge.target_node_id = gn_student.id
                    AND ge.edge_type = 'CAN_ACCESS_RECORDS'
                    AND ge.is_active = TRUE
JOIN graph_node gn_person ON gn_person.id = ge.source_node_id
WHERE gn_student.entity_id = '550e8400-student-uuid'
  AND gn_student.node_type = 'student';
```

## Synchronisation Between Relational and Graph Layers

```sql
-- ============================================================
-- SYNC MECHANISM: Relational -> Graph
-- ============================================================
-- Changes to relational tables trigger graph updates via
-- PostgreSQL triggers or application-layer event handlers.

-- Example: When a student enrollment is created, create corresponding graph edge
CREATE OR REPLACE FUNCTION sync_enrollment_to_graph()
RETURNS TRIGGER AS $$
DECLARE
    student_node_id UUID;
    school_node_id UUID;
BEGIN
    -- Find or create student node
    SELECT id INTO student_node_id
    FROM graph_node
    WHERE node_type = 'student' AND entity_id = NEW.student_id;

    -- Find or create school node
    SELECT id INTO school_node_id
    FROM graph_node
    WHERE node_type = 'school' AND entity_id = NEW.school_id;

    IF student_node_id IS NOT NULL AND school_node_id IS NOT NULL THEN
        INSERT INTO graph_edge (
            district_id, source_node_id, target_node_id, edge_type,
            properties, effective_from, effective_to
        ) VALUES (
            (SELECT district_id FROM school WHERE id = NEW.school_id),
            student_node_id,
            school_node_id,
            'ENROLLED_IN',
            jsonb_build_object(
                'grade_level', NEW.grade_level,
                'entry_type', NEW.entry_type,
                'status', NEW.enrollment_status
            ),
            NEW.entry_date,
            NEW.exit_date
        )
        ON CONFLICT (source_node_id, target_node_id, edge_type)
            WHERE is_active = TRUE AND effective_to IS NULL
        DO UPDATE SET
            properties = EXCLUDED.properties,
            effective_to = EXCLUDED.effective_to,
            updated_at = now();
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Graph sync tracking
CREATE TABLE graph_sync_log (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source_table      VARCHAR(100) NOT NULL,
    source_id         UUID NOT NULL,
    action            VARCHAR(10) NOT NULL,          -- 'INSERT','UPDATE','DELETE'
    graph_action      VARCHAR(20) NOT NULL,          -- 'node_created','edge_created','edge_deactivated'
    sync_status       VARCHAR(20) NOT NULL DEFAULT 'success',
    error_message     TEXT,
    synced_at         TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_graph_sync ON graph_sync_log(source_table, source_id);
```

## Audit & Consent Tables

```sql
-- ============================================================
-- AUDIT & CONSENT (relational — same as other models)
-- ============================================================

CREATE TABLE audit_log (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    district_id       UUID NOT NULL,
    table_name        VARCHAR(100) NOT NULL,
    record_id         UUID NOT NULL,
    action            VARCHAR(10) NOT NULL,
    actor_id          UUID,
    actor_ip          INET,
    changes           JSONB,
    occurred_at       TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (occurred_at);

CREATE INDEX idx_audit_record ON audit_log(table_name, record_id);

CREATE TABLE consent_record (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id        UUID NOT NULL REFERENCES student(id),
    consent_type      VARCHAR(50) NOT NULL,
    granted_by        UUID NOT NULL REFERENCES person(id),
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
    -- Graph-derived features can be included in factors:
    -- {
    --   "attendance_rate": 0.78,
    --   "gpa_trend": "declining",
    --   "graph_features": {
    --     "teacher_connections": 6,
    --     "iep_team_size": 5,
    --     "family_stability_score": 0.85,
    --     "peer_risk_proximity": 0.42
    --   }
    -- }
    model_version     VARCHAR(30) NOT NULL,
    calculated_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_risk_student ON risk_score(student_id);
CREATE INDEX idx_risk_level ON risk_score(school_id, risk_level)
    WHERE risk_level IN ('high','critical');
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organisation | 2 | district, school |
| Person & Identity | 3 | person, student, staff |
| Academic Structure | 4 | academic_year, grading_period, course, section |
| Attendance | 1 | attendance |
| Gradebook | 3 | assignment, student_score, final_grade |
| Special Education | 2 | iep, iep_service_log |
| **Graph Layer** | **2** | **graph_node, graph_edge** |
| Graph Sync | 1 | graph_sync_log |
| Consent & Audit | 2 | consent_record, audit_log |
| AI/Analytics | 1 | risk_score |
| **Total** | **~21** | Plus relational enrollment replaced by graph edges |

---

## Key Design Decisions

1. **Graph layer replaces junction tables** — Instead of `student_school_enrollment`, `student_section_enrollment`, `section_staff`, `student_contact`, and `iep_team_member` as separate relational junction tables, all these relationships become typed edges in the graph. This reduces table count and makes relationship queries uniform.

2. **Temporal edges** — Every graph edge has `effective_from` and `effective_to` dates. This enables historical relationship queries ("who was this student's teacher in Q1 2026?") without separate history tables.

3. **Property-rich edges** — Edge properties carry relationship-specific data (grade level on enrollment edges, role on IEP team edges, contact priority on guardian edges). This means the graph layer is self-contained for relationship queries without needing to JOIN back to relational tables.

4. **Relational tables remain for operational CRUD** — Students, courses, assignments, grades, and attendance are still relational tables because they need strong typing, constraints, and efficient bulk operations. The graph layer augments rather than replaces the relational core.

5. **Family unit as a virtual node** — Family units are modeled as graph nodes (type='family_unit') that connect parents and students via MEMBER_OF edges. This enables family-level queries (sibling discovery, family-wide communications, tuition discounts) that are awkward in a relational model.

6. **Dual-write via triggers** — PostgreSQL triggers synchronise relational changes to the graph layer. The `graph_sync_log` table provides observability into sync health. In production, this could be replaced with an event-driven approach using LISTEN/NOTIFY or a change data capture pipeline.

7. **Graph features feed AI models** — The `risk_score.factors` JSONB includes `graph_features` derived from the graph layer (teacher connection count, IEP team size, peer risk proximity). These structural features improve prediction accuracy beyond what tabular features alone can provide.

8. **Apache AGE upgrade path** — The generic `graph_node`/`graph_edge` schema is designed to be compatible with Apache AGE, which adds native Cypher query support to PostgreSQL. Migrating to AGE would replace recursive CTEs with more readable Cypher queries while keeping the same PostgreSQL instance.

9. **FERPA access visualisation** — The `CAN_ACCESS_RECORDS` edge type creates an explicit, queryable graph of data access authorisation. Administrators can visualise exactly who has access to any student's records, making FERPA compliance auditable at a glance.

10. **Enrollment through graph, not tables** — School and section enrollments are graph edges rather than relational tables. This is a deliberate trade-off: it simplifies relationship traversals at the cost of losing relational foreign key constraints on enrollments. The application layer must enforce enrollment business rules that the database would enforce in a fully relational model.
