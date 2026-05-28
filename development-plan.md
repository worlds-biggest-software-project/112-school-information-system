# School Information System — Phased Development Plan

> Project: School Information System (Candidate #112)
> Created: 2026-05-25
> Status: Planning

---

## Technology Decisions & Rationale

### Data Model: Hybrid Relational + JSONB (Data Model Suggestion 3) with Event-Sourced Audit Trail (from Suggestion 2)

**Decision:** Adopt Data Model Suggestion 3 (Hybrid Relational + JSONB) as the primary operational data model, augmented with an append-only event log derived from Data Model Suggestion 2 for FERPA/IDEA audit compliance.

**Rationale:**
- The hybrid approach delivers the fastest time-to-market (~25 tables vs ~40 in the fully normalized model) while preserving relational integrity for structural relationships (enrollment, section assignments, grading periods).
- JSONB columns absorb jurisdiction-specific variance (CALPADS, PEIMS, GDPR fields) without schema migrations, which is critical for serving US public districts, private schools, and international networks from a single codebase.
- The fully normalized model (Suggestion 1) is well-aligned with Ed-Fi/CEDS but imposes excessive migration overhead for an MVP targeting multiple jurisdictions. The hybrid model retains Ed-Fi-aligned relational structure for core entities while using JSONB for the long tail.
- The event-sourced model (Suggestion 2) is architecturally elegant for audit trails but imposes too much complexity for an MVP (eventual consistency, projection management, developer learning curve). However, its append-only audit log concept is adopted as a dedicated `audit_event` table alongside the relational core, giving FERPA-grade auditability without full CQRS.
- The graph-relational hybrid (Suggestion 4) offers compelling relationship queries but adds dual-write complexity and a novel query paradigm. This is deferred to a future phase; the generic `graph_node`/`graph_edge` schema can be introduced as an additive layer once the relational core is stable.

### Backend: Node.js (TypeScript) + Fastify + Prisma

**Rationale:**
- TypeScript provides type safety across the full stack, reducing PII-handling bugs that could create FERPA exposure.
- Fastify offers high request throughput for bulk attendance imports and API-heavy workloads (Ed-Fi, OneRoster).
- Prisma provides type-safe database access with migration management, and supports JSONB columns natively via PostgreSQL.
- The Node.js ecosystem has mature libraries for OAuth 2.0, JWT, SAML 2.0, and OpenID Connect — all required by education interoperability standards.

### Database: PostgreSQL 16+

**Rationale:**
- Native JSONB with GIN indexes supports the hybrid data model's semi-structured columns.
- Row-Level Security (RLS) enables multi-tenant isolation at the database level (district_id scoping).
- Table partitioning handles high-volume audit logs and attendance data.
- PostgreSQL is the database used by Ed-Fi ODS/API, ensuring alignment with the most important state reporting standard.
- Apache AGE extension provides an upgrade path to graph queries (Data Model Suggestion 4) without changing databases.

### Frontend: Next.js 15 (React, App Router)

**Rationale:**
- Server-side rendering enables fast initial page loads for administrators managing large student populations.
- React component model supports the role-based dashboard architecture (admin, teacher, counselor, parent, student views).
- Next.js API routes can serve as a BFF (backend-for-frontend) layer, simplifying authentication flows.
- Strong ecosystem of accessible component libraries (Radix, shadcn/ui) supports WCAG 2.2 compliance.

### Mobile: React Native (Expo)

**Rationale:**
- Code sharing with the React web frontend reduces duplication for parent and teacher mobile experiences.
- Expo provides push notification infrastructure needed for attendance alerts and grade notifications.
- Cross-platform (iOS + Android) from a single codebase matches the budget constraints of school districts.

### AI/ML: Python microservice (scikit-learn, then PyTorch)

**Rationale:**
- Python is the standard for ML model development; scikit-learn is sufficient for initial logistic regression dropout/absenteeism risk models.
- Isolated microservice architecture prevents ML workloads from affecting SIS transactional performance.
- Model outputs are written to the `risk_score` table and consumed by the Node.js API — clean separation of concerns.
- PyTorch upgrade path for more sophisticated models (transformer-based sequence prediction) as training data grows.

### Authentication: OpenID Connect + SAML 2.0

**Rationale:**
- Districts use Active Directory / Azure AD / Google Workspace. SAML 2.0 and OIDC cover the district SSO landscape.
- Clever and ClassLink integration (both OIDC-based) are required for edtech ecosystem connectivity.
- COPPA compliance requires verifiable parental consent workflows — the auth layer must distinguish between adult and minor accounts.

### Infrastructure: Docker Compose (dev) / Kubernetes (production)

**Rationale:**
- Docker Compose provides a single-command local development environment.
- Kubernetes supports both self-hosted district deployments and managed cloud offerings.
- Helm charts enable configurable deployments for different jurisdictions (US, EU, international) with appropriate data residency.

---

## Project Structure

```
school-information-system/
├── apps/
│   ├── api/                    # Fastify REST API (TypeScript)
│   │   ├── src/
│   │   │   ├── modules/        # Domain modules (student, attendance, gradebook, iep, ...)
│   │   │   ├── middleware/      # Auth, RBAC, audit logging, rate limiting
│   │   │   ├── integrations/   # Ed-Fi, OneRoster, SIF adapters
│   │   │   └── config/         # Environment, feature flags, jurisdiction config
│   │   ├── prisma/
│   │   │   ├── schema.prisma   # Prisma schema (hybrid relational + JSONB)
│   │   │   └── migrations/     # Database migrations
│   │   └── tests/
│   ├── web/                    # Next.js frontend
│   │   ├── src/
│   │   │   ├── app/            # App Router pages (role-based layouts)
│   │   │   ├── components/     # Shared UI components (shadcn/ui based)
│   │   │   └── lib/            # API client, auth helpers, i18n
│   │   └── tests/
│   ├── mobile/                 # React Native (Expo) parent/teacher app
│   │   ├── src/
│   │   └── tests/
│   └── ml/                     # Python ML microservice
│       ├── models/             # Trained model artifacts
│       ├── pipelines/          # Feature engineering, training, inference
│       └── tests/
├── packages/
│   ├── shared-types/           # TypeScript types shared between api and web
│   ├── edfi-client/            # Ed-Fi ODS/API client library
│   ├── oneroster-client/       # OneRoster 1.2 client library
│   └── ui-kit/                 # Shared React components (web + mobile)
├── infrastructure/
│   ├── docker/                 # Docker Compose for local dev
│   ├── k8s/                    # Kubernetes manifests / Helm charts
│   └── terraform/              # Cloud infrastructure (optional managed deployment)
├── docs/
│   ├── architecture/           # ADRs, system diagrams
│   ├── api/                    # OpenAPI 3.x specs
│   └── compliance/             # FERPA, COPPA, IDEA compliance documentation
└── scripts/                    # Dev tooling, seed data, migration helpers
```

---

## Phase Dependency Graph

```
Phase 1: Foundation
    │
    ├──> Phase 2: Student Records & Enrollment
    │        │
    │        ├──> Phase 3: Attendance
    │        │        │
    │        │        └──> Phase 6: AI Early Warning (depends on attendance + grades data)
    │        │
    │        ├──> Phase 4: Gradebook & Report Cards
    │        │        │
    │        │        └──> Phase 6: AI Early Warning
    │        │
    │        └──> Phase 5: Parent & Student Portal
    │
    ├──> Phase 7: Special Education / IEP (depends on Phase 2)
    │
    ├──> Phase 8: Interoperability — Ed-Fi & OneRoster (depends on Phases 2-4)
    │
    ├──> Phase 9: Scheduling (depends on Phases 2, 4)
    │
    ├──> Phase 10: Health, Behaviour & Communication (depends on Phase 2)
    │
    ├──> Phase 11: Tuition, Fees & International (depends on Phase 2)
    │
    └──> Phase 12: Advanced AI & Analytics (depends on Phases 6, 7, 8)
```

**Critical path:** Phases 1 -> 2 -> 3 -> 4 -> 5 (MVP delivery). Phases 3 and 4 can proceed in parallel after Phase 2.

---

## Phase 1: Foundation & Infrastructure

**Goal:** Establish project scaffolding, database schema, authentication, RBAC, audit logging, and CI/CD pipeline. No user-facing features — everything subsequent phases build on.

**Duration estimate:** 4-5 weeks

### Task 1.1: Repository & Monorepo Setup

**What:** Initialize monorepo with Turborepo, configure workspaces for `apps/api`, `apps/web`, `apps/mobile`, `apps/ml`, and `packages/*`. Set up linting, formatting, and shared TypeScript config.

**Design:**
```
// turbo.json
{
  "pipeline": {
    "build": { "dependsOn": ["^build"] },
    "test": { "dependsOn": ["build"] },
    "lint": {},
    "dev": { "cache": false, "persistent": true }
  }
}

// Root package.json workspaces
{
  "workspaces": ["apps/*", "packages/*"]
}
```

Shared TypeScript config in `packages/tsconfig/base.json` with `strict: true`, `noUncheckedIndexedAccess: true`. ESLint config extends `@typescript-eslint/recommended` with FERPA-relevant rules (no-console in production, no-any for PII types).

**Testing:**
- `turbo build` completes without errors across all workspaces
- `turbo lint` passes on initial scaffolding
- New developer can run `pnpm install && turbo dev` and see all apps start
- CI pipeline (GitHub Actions) runs build + lint + test on PR

### Task 1.2: Database Schema & Migrations

**What:** Implement the hybrid relational + JSONB schema (Data Model Suggestion 3) in Prisma. Create initial migration covering organisation, student, staff, academic structure, and audit tables. Enable PostgreSQL Row-Level Security for multi-tenant isolation.

**Design:**
```prisma
// prisma/schema.prisma (excerpt)
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model District {
  id             String   @id @default(uuid())
  name           String   @db.VarChar(255)
  ncesDistrictId String?  @unique @map("nces_district_id") @db.VarChar(12)
  stateCode      String   @map("state_code") @db.Char(2)
  countryCode    String   @default("US") @map("country_code") @db.Char(2)
  timezone       String   @default("America/New_York") @db.VarChar(40)
  isActive       Boolean  @default(true) @map("is_active")
  config         Json     @default("{}")
  createdAt      DateTime @default(now()) @map("created_at")
  updatedAt      DateTime @updatedAt @map("updated_at")

  schools        School[]
  students       Student[]
  staff          Staff[]
  academicYears  AcademicYear[]

  @@map("district")
}
```

RLS policy applied via raw SQL migration:
```sql
ALTER TABLE student ENABLE ROW LEVEL SECURITY;
CREATE POLICY student_district_isolation ON student
  USING (district_id = current_setting('app.current_district_id')::UUID);
```

Seed script creates a demo district, school, academic year, and grading periods.

**Testing:**
- `prisma migrate deploy` runs without errors on a fresh PostgreSQL 16 instance
- `prisma db seed` creates demo data and all foreign key constraints are satisfied
- RLS policy test: query with `SET app.current_district_id = '<district-A>'` returns only district A records; district B records are invisible
- Schema matches the ~25 table count from Data Model Suggestion 3
- JSONB columns accept valid JSON and reject invalid payloads via application-layer validation

### Task 1.3: Authentication & RBAC

**What:** Implement authentication middleware supporting local username/password (for dev/small schools), OpenID Connect (for Google/Microsoft SSO), and SAML 2.0 (for district AD federation). Build role-based access control with roles: `district_admin`, `school_admin`, `teacher`, `counselor`, `nurse`, `parent`, `student`.

**Design:**
```typescript
// apps/api/src/middleware/auth.ts
export const ROLES = [
  'district_admin',
  'school_admin', 
  'teacher',
  'counselor',
  'nurse',
  'parent',
  'student',
] as const;

export type Role = typeof ROLES[number];

// Permission matrix: resource x action x allowed roles
export const PERMISSIONS: Record<string, Record<string, Role[]>> = {
  'student:read':       { allowed: ['district_admin', 'school_admin', 'teacher', 'counselor', 'nurse'] },
  'student:read_own':   { allowed: ['parent', 'student'] },
  'student:write':      { allowed: ['district_admin', 'school_admin'] },
  'attendance:read':    { allowed: ['district_admin', 'school_admin', 'teacher', 'counselor', 'parent'] },
  'attendance:write':   { allowed: ['district_admin', 'school_admin', 'teacher'] },
  'grade:read':         { allowed: ['district_admin', 'school_admin', 'teacher', 'counselor', 'parent', 'student'] },
  'grade:write':        { allowed: ['teacher'] },
  'iep:read':           { allowed: ['district_admin', 'school_admin', 'counselor'] }, // IDEA: restricted access
  'iep:write':          { allowed: ['district_admin', 'school_admin', 'counselor'] },
};

// Fastify preHandler hook
export function requirePermission(resource: string, action: string) {
  return async (request: FastifyRequest, reply: FastifyReply) => {
    const userRole = request.user.role;
    const key = `${resource}:${action}`;
    if (!PERMISSIONS[key]?.allowed.includes(userRole)) {
      return reply.status(403).send({ error: 'Forbidden' });
    }
  };
}
```

JWT tokens carry `{ sub, districtId, schoolIds[], role, personId }`. Refresh token rotation with 15-minute access token TTL.

**Testing:**
- Unit test: each role can access only its permitted resources (parameterized test across all permission matrix entries)
- Integration test: OIDC login flow with mock Google identity provider returns valid JWT
- Integration test: SAML 2.0 assertion from mock IdP creates a session
- Test: expired JWT returns 401; invalid role returns 403
- Test: parent role can read own child's grades but not other students' grades
- Test: IEP endpoints are inaccessible to `teacher` role (IDEA compliance)

### Task 1.4: Audit Logging

**What:** Implement append-only audit logging that records all read and write operations on PII tables. Every audit entry captures actor, action, affected record, timestamp, IP address, and old/new values for writes. This satisfies FERPA's requirement to log all access to student education records.

**Design:**
```typescript
// apps/api/src/middleware/audit.ts
interface AuditEntry {
  districtId: string;
  tableName: string;
  recordId: string;
  action: 'CREATE' | 'READ' | 'UPDATE' | 'DELETE';
  actorId: string;
  actorRole: Role;
  actorIp: string;
  changes?: { field: string; old: unknown; new: unknown }[];
  occurredAt: Date;
}

// PostgreSQL trigger for write auditing (runs in-database for reliability)
// CREATE FUNCTION audit_trigger() RETURNS TRIGGER ...
// Application-layer middleware for read auditing (logged asynchronously)
export function auditRead(tableName: string) {
  return async (request: FastifyRequest) => {
    await auditQueue.push({
      districtId: request.user.districtId,
      tableName,
      recordId: request.params.id,
      action: 'READ',
      actorId: request.user.personId,
      actorRole: request.user.role,
      actorIp: request.ip,
      occurredAt: new Date(),
    });
  };
}
```

Audit log table is partitioned by month. Retention policy: 7 years (FERPA) or as configured per district.

**Testing:**
- Creating a student record produces an audit entry with action='CREATE', correct actor, and new_values containing all fields
- Updating a student's name produces an audit entry with old and new values for the changed field
- Reading a student record produces a READ audit entry with the actor and timestamp
- Audit log is append-only: UPDATE and DELETE on the audit_log table are denied by a PostgreSQL rule
- Query: "show all access to student X's records" returns complete chronological log
- Audit entries are created even when the API request fails after the database write (trigger-based)

### Task 1.5: CI/CD Pipeline

**What:** Configure GitHub Actions for continuous integration (build, lint, test, security scan) and continuous deployment to staging (Docker image build, push to registry, Kubernetes deploy).

**Design:**
```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]
jobs:
  build-and-test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_DB: sis_test
          POSTGRES_PASSWORD: test
        ports: ['5432:5432']
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - run: pnpm install --frozen-lockfile
      - run: pnpm turbo build
      - run: pnpm turbo lint
      - run: pnpm turbo test
      - run: npx prisma migrate deploy
        env:
          DATABASE_URL: postgresql://postgres:test@localhost:5432/sis_test
```

Docker multi-stage build for the API: build stage compiles TypeScript, production stage runs with Node.js 22 Alpine. Image size target: <200MB.

**Testing:**
- PR triggers CI; build, lint, and test steps all pass
- Docker image builds and starts, responding to health check on `/health`
- `prisma migrate deploy` succeeds inside the Docker container against a fresh database
- Security scan (npm audit, Snyk) runs and flags no critical vulnerabilities

### Definition of Done — Phase 1

- [ ] Monorepo builds, lints, and tests pass in CI
- [ ] PostgreSQL schema deployed with all ~25 tables from the hybrid model
- [ ] RLS policies enforce district-level tenant isolation
- [ ] Authentication works via local credentials and mock OIDC provider
- [ ] RBAC enforces the permission matrix across all 7 roles
- [ ] Audit log captures CREATE/READ/UPDATE/DELETE on all PII tables
- [ ] Docker Compose starts the full stack (API + DB + web) with one command
- [ ] Seed data creates a usable demo environment
- [ ] OpenAPI 3.x spec auto-generated from Fastify route schemas

---

## Phase 2: Student Records & Enrollment

**Goal:** Implement student demographic management, enrollment workflows, contact/guardian management, and data import. This is the core entity layer that all subsequent phases depend on.

**Duration estimate:** 4-5 weeks

### Task 2.1: Student CRUD API

**What:** Build REST endpoints for creating, reading, updating, and searching students. Support configurable custom fields via JSONB, state-specific fields, and demographic data. Implement search with pagination, filtering, and sorting.

**Design:**
```typescript
// apps/api/src/modules/student/student.routes.ts
// POST   /api/v1/students              — create student
// GET    /api/v1/students              — list/search students (paginated)
// GET    /api/v1/students/:id          — get student by ID
// PATCH  /api/v1/students/:id          — update student
// DELETE /api/v1/students/:id          — soft-delete (set is_active=false)

// Request schema for create/update
interface CreateStudentBody {
  firstName: string;
  middleName?: string;
  lastName: string;
  dateOfBirth: string;            // ISO 8601
  gender?: string;
  email?: string;
  preferredLanguage?: string;     // ISO 639-1
  stateStudentId?: string;
  localStudentId?: string;
  ethnicity?: string;
  isHispanic?: boolean;
  ellStatus?: string;
  freeReducedLunch?: string;
  demographics?: Record<string, unknown>;    // JSONB — races, home language survey, etc.
  addresses?: StudentAddress[];              // JSONB array
  stateFields?: Record<string, unknown>;     // JSONB — jurisdiction-specific
  customFields?: Record<string, unknown>;    // JSONB — district-defined
}

// Search supports: ?q=garcia&grade=08&status=active&hasIep=true&page=1&limit=25&sort=lastName
// JSONB field queries: ?customFields.busRoute=Route+7
```

JSON Schema validation for `stateFields` loaded from district configuration (e.g., California CALPADS schema, Texas PEIMS schema). Unknown state field keys are rejected.

**Testing:**
- Create student with all fields populated; GET returns identical data
- Create student with minimal required fields (firstName, lastName, dateOfBirth); defaults applied correctly
- Update student's lastName; audit log records old and new values
- Soft-delete student; GET returns 404; admin search with `includeInactive=true` finds them
- Search by name substring returns matching students, paginated
- Search by JSONB custom field (`busRoute=Route 7`) returns correct results
- Duplicate state_student_id within same district returns 409 Conflict
- State fields validation: California student with invalid CALPADS fields returns 422
- Parent role can only read their own children; teacher can read students in their sections
- FERPA audit: every read/write on student records produces an audit entry

### Task 2.2: Enrollment Workflows

**What:** Implement school-level enrollment (student-to-school association per academic year) and section-level enrollment (student-to-section for course registration). Support enrollment status transitions: active, withdrawn, transferred, graduated.

**Design:**
```typescript
// POST   /api/v1/enrollments                  — enroll student in school
// PATCH  /api/v1/enrollments/:id              — update enrollment (withdraw, transfer)
// GET    /api/v1/schools/:id/enrollments      — list enrollments for a school
// GET    /api/v1/students/:id/enrollments     — enrollment history for a student
// POST   /api/v1/section-enrollments          — register student in section
// DELETE /api/v1/section-enrollments/:id      — drop student from section

interface CreateEnrollmentBody {
  studentId: string;
  schoolId: string;
  academicYearId: string;
  gradeLevel: string;           // CEDS: 'PK','KG','01'..'12'
  entryDate: string;
  entryType?: string;           // 'original','transfer','re-entry'
  isPrimarySchool?: boolean;
  stateFields?: Record<string, unknown>;  // jurisdiction-specific enrollment fields
}

// State machine for enrollment status transitions:
// active -> withdrawn (student leaves)
// active -> transferred (student moves to another school)
// active -> graduated (student completes)
// withdrawn -> active (re-enrollment)
```

Business rules enforced:
- A student cannot be actively enrolled in two primary schools simultaneously
- Section enrollment requires active school enrollment at the same school
- Grade level must be within the school's grade span (grade_span_low to grade_span_high)
- Exit date must be >= entry date

**Testing:**
- Enroll student in school; enrollment status is 'active'; student appears in school roster
- Attempt to enroll in a second primary school returns 409 Conflict
- Withdraw student; enrollment status changes to 'withdrawn'; exit_date set
- Re-enroll withdrawn student; new enrollment record created with entry_type='re-entry'
- Enroll student in section; section enrollment linked to school enrollment
- Drop student from section; section enrollment marked inactive
- Attempt to enroll in section at a school where student is not enrolled returns 422
- Grade level outside school's span returns 422
- Enrollment history for a student shows all schools across academic years

### Task 2.3: Contact & Guardian Management

**What:** Build contact/guardian management for students. Support multiple contacts per student with relationship types, custody flags, emergency contact designation, and pickup authorization.

**Design:**
```typescript
// POST   /api/v1/students/:id/contacts        — add contact
// GET    /api/v1/students/:id/contacts        — list contacts for student
// PATCH  /api/v1/contacts/:id                 — update contact
// DELETE /api/v1/contacts/:id                 — remove contact

interface CreateContactBody {
  firstName: string;
  lastName: string;
  relationship: string;          // 'mother','father','guardian','grandparent','emergency'
  email?: string;
  phonePrimary?: string;
  phoneSecondary?: string;
  isPrimary?: boolean;
  isEmergency?: boolean;
  hasCustody?: boolean;
  canPickup?: boolean;
  receivesReports?: boolean;
  contactPriority?: number;
  preferredLanguage?: string;
  details?: Record<string, unknown>;  // JSONB — address, employer, portal account
}
```

At least one primary contact is required for active students. Emergency contact list is separately queryable for front-office use.

**Testing:**
- Add two contacts to a student; list returns both ordered by priority
- Mark contact as emergency; emergency-only query returns them
- Attempt to delete the only primary contact returns 422 (business rule)
- Parent portal: parent user can see their own contact record but not other contacts' details
- Contact with `canPickup=true` appears in the pickup authorization list
- FERPA: contact with `hasCustody=false` cannot access student records (enforced at auth layer)

### Task 2.4: Data Import & Migration

**What:** Build a CSV import pipeline for migrating student data from incumbent SIS platforms (PowerSchool, Infinite Campus, openSIS). Support column mapping, validation, error reporting, and dry-run mode.

**Design:**
```typescript
// POST   /api/v1/imports                      — upload CSV and start import job
// GET    /api/v1/imports/:id                  — check import job status
// GET    /api/v1/imports/:id/errors           — list validation errors

interface ImportJobConfig {
  importType: 'students' | 'enrollments' | 'contacts';
  sourceSystem?: 'powerschool' | 'infinite_campus' | 'opensis' | 'generic';
  columnMapping: Record<string, string>;  // CSV column -> SIS field
  dryRun: boolean;                         // validate without committing
  skipDuplicates: boolean;
}

// Pre-built column mappings for common source systems:
const POWERSCHOOL_STUDENT_MAP = {
  'Student_Number': 'localStudentId',
  'First_Name': 'firstName',
  'Last_Name': 'lastName',
  'DOB': 'dateOfBirth',
  'Grade_Level': 'gradeLevel',
  // ...
};
```

Import jobs are processed asynchronously via a job queue. Progress is reported via SSE (server-sent events) or polling. Errors include row number, field name, and human-readable message.

**Testing:**
- Import 100 students from a PowerSchool CSV; all records created with correct field mapping
- Dry-run mode reports 3 validation errors (missing DOB, invalid grade level, duplicate student ID) without creating any records
- Import with `skipDuplicates=true` skips existing students and imports only new ones
- Import 10,000 students; job completes within 60 seconds; all records accessible via API
- Error report includes row numbers and specific field validation failures
- Non-admin roles cannot trigger imports (403)

### Task 2.5: Student Records Admin UI

**What:** Build the web interface for student records management: student list view with search/filter, student detail view, enrollment management, and contact management. Role-based views (admin sees all; teacher sees own students).

**Design:**
```tsx
// apps/web/src/app/(protected)/students/page.tsx — Student list
// apps/web/src/app/(protected)/students/[id]/page.tsx — Student detail
// apps/web/src/app/(protected)/students/[id]/enrollment/page.tsx — Enrollment history
// apps/web/src/app/(protected)/students/[id]/contacts/page.tsx — Contacts

// Student list: server-rendered table with client-side search
// Columns: Name, Grade, School, Status, IEP flag, ELL flag
// Filters: grade level, enrollment status, school, has IEP, ELL status
// Bulk actions: export to CSV, bulk enrollment update

// Student detail: tabbed layout
// Tabs: Demographics | Enrollment | Contacts | Attendance | Grades | Health | IEP
// Each tab lazy-loads data on activation
```

Accessible (WCAG 2.2 AA): keyboard navigable, screen reader compatible, color-contrast compliant. Responsive down to tablet (schools use Chromebooks).

**Testing:**
- Admin user sees all students in the district; teacher sees only students in their sections
- Search for "Garcia" returns matching students within 200ms
- Click student row navigates to detail view; all demographic fields displayed correctly
- Edit student name; save; confirmation toast; audit log entry created
- Add new enrollment; enrollment form validates grade level against school's span
- Add emergency contact; contact appears in emergency list
- Keyboard: Tab through all interactive elements without getting stuck
- Screen reader: all form fields have accessible labels; data tables have proper headers

### Definition of Done — Phase 2

- [ ] Student CRUD API with search, pagination, and JSONB custom fields
- [ ] Enrollment workflows with state machine transitions and business rule enforcement
- [ ] Contact/guardian management with custody and pickup authorization
- [ ] CSV import pipeline with pre-built mappings for PowerSchool, Infinite Campus, openSIS
- [ ] Web UI for student list, detail, enrollment, and contacts
- [ ] All endpoints produce FERPA audit log entries
- [ ] RBAC enforced: parent sees own children only; teacher sees section students only
- [ ] API documented in OpenAPI 3.x spec

---

## Phase 3: Attendance

**Goal:** Implement daily and period-by-period attendance tracking, automated parent notifications, attendance reporting, and chronic absenteeism calculation.

**Duration estimate:** 3-4 weeks

### Task 3.1: Attendance Recording API

**What:** Build endpoints for recording daily and period-level attendance. Support bulk submission (entire class at once), individual overrides, and reason codes. Daily status is a relational column; period detail is JSONB.

**Design:**
```typescript
// POST   /api/v1/attendance/daily             — record daily attendance (bulk)
// POST   /api/v1/attendance/period            — record period attendance (bulk)
// PATCH  /api/v1/attendance/:id               — update attendance record
// GET    /api/v1/students/:id/attendance      — attendance history for student
// GET    /api/v1/sections/:id/attendance/:date — attendance for section on a date

interface BulkDailyAttendanceBody {
  schoolId: string;
  date: string;
  records: {
    studentId: string;
    status: 'present' | 'absent_excused' | 'absent_unexcused' | 'tardy';
    reasonCode?: string;
    notes?: string;
  }[];
}

interface BulkPeriodAttendanceBody {
  sectionId: string;
  date: string;
  records: {
    studentId: string;
    status: 'present' | 'absent_excused' | 'absent_unexcused' | 'tardy';
    minutesLate?: number;
  }[];
}
```

Attendance can only be recorded for instructional days (validated against `calendar_day` table). Only teachers assigned to a section can record period attendance for that section.

**Testing:**
- Record daily attendance for 30 students; all records created; query returns correct statuses
- Record period attendance for a section; `period_detail` JSONB populated correctly
- Update an absence from 'unexcused' to 'excused'; audit log captures the change
- Attempt to record attendance on a holiday returns 422
- Attempt to record period attendance by a teacher not assigned to the section returns 403
- Duplicate attendance for same student + date returns 409 (daily) or updates existing record
- Bulk submission with 500 students completes within 2 seconds

### Task 3.2: Attendance Summary & Chronic Absenteeism

**What:** Implement a background job that recalculates attendance summaries (days present, absent, tardy, attendance rate) and flags chronic absenteeism (>=10% absence rate). Summary data is stored in a materialized view or summary table for dashboard performance.

**Design:**
```sql
-- Materialized view for attendance summaries
CREATE MATERIALIZED VIEW mv_attendance_summary AS
SELECT
    a.student_id,
    a.school_id,
    e.academic_year_id,
    COUNT(*) FILTER (WHERE a.daily_status = 'present') AS days_present,
    COUNT(*) FILTER (WHERE a.daily_status IN ('absent_excused','absent_unexcused')) AS days_absent,
    COUNT(*) FILTER (WHERE a.daily_status = 'tardy') AS days_tardy,
    COUNT(*) AS total_days,
    ROUND(
        COUNT(*) FILTER (WHERE a.daily_status = 'present')::NUMERIC / NULLIF(COUNT(*), 0) * 100, 2
    ) AS attendance_rate,
    COUNT(*) FILTER (WHERE a.daily_status IN ('absent_excused','absent_unexcused'))::NUMERIC
        / NULLIF(COUNT(*), 0) >= 0.10 AS is_chronic_absent
FROM attendance a
JOIN enrollment e ON e.student_id = a.student_id AND e.school_id = a.school_id
    AND e.enrollment_status = 'active'
GROUP BY a.student_id, a.school_id, e.academic_year_id;
```

Materialized view refreshed every 15 minutes via `pg_cron` or application-level scheduler. Real-time attendance events trigger incremental updates for dashboards.

**Testing:**
- Student with 10 absences out of 100 days has `attendance_rate = 90.00` and `is_chronic_absent = false`
- Student with 11 absences out of 100 days has `is_chronic_absent = true`
- Changing an absence to present and refreshing the summary updates the rate correctly
- Summary query for a school returns all students with their attendance rates, sorted by rate ascending
- Chronic absenteeism dashboard endpoint returns only students where `is_chronic_absent = true`

### Task 3.3: Automated Parent Notifications

**What:** When a student is marked absent (excused or unexcused), automatically notify their primary contact via email and/or SMS. Notifications are configurable per district (channels, timing, message template).

**Design:**
```typescript
// Event-driven: AttendanceRecorded event -> notification handler
// District config (JSONB) controls notification behavior:
// {
//   "attendance_notifications": {
//     "enabled": true,
//     "channels": ["email", "sms"],
//     "trigger_statuses": ["absent_unexcused"],
//     "delay_minutes": 30,
//     "template": "absence_notification_v1"
//   }
// }

// Notification sent via message queue (BullMQ):
// 1. Attendance recorded -> event emitted
// 2. Notification handler checks district config
// 3. If enabled, finds primary contacts with valid email/phone
// 4. Renders message template with student name, date, school
// 5. Queues email/SMS for delivery
// 6. Records delivery status in message table
```

Messages support i18n: rendered in the contact's `preferred_language`. Template variables: `{studentName}`, `{date}`, `{schoolName}`, `{status}`.

**Testing:**
- Student marked absent_unexcused; primary contact receives email notification within 30 minutes
- Contact with preferred_language='es' receives notification in Spanish
- District with notifications disabled produces no messages
- Contact with no email but valid phone receives SMS only
- Notification delivery status recorded in message table (sent, delivered, failed)
- Rate limiting: max 1 notification per student per day (prevents spam on attendance corrections)

### Task 3.4: Attendance UI

**What:** Build teacher attendance entry interface (class roster with status toggles), admin attendance dashboard (school-wide summary, chronic absenteeism list), and student/parent attendance history view.

**Design:**
```tsx
// Teacher view: /attendance/take
// - Select section from dropdown (pre-populated with teacher's sections)
// - Date picker (defaults to today)
// - Student roster with radio buttons: Present / Absent Excused / Absent Unexcused / Tardy
// - "Submit All" button; confirmation dialog
// - Visual indicator for students with chronic absenteeism

// Admin dashboard: /attendance/dashboard
// - School-wide attendance rate (today, this week, this month, YTD)
// - Chronic absenteeism count and trend chart
// - List of students absent today with contact status
// - Grade-level breakdown bar chart

// Student/parent view: /my/attendance
// - Calendar view with color-coded attendance (green=present, red=absent, yellow=tardy)
// - Summary statistics (days present, absent, tardy, rate)
```

**Testing:**
- Teacher selects section; roster loads with all enrolled students; submit attendance for all 25 students; data persists
- Admin dashboard shows correct school-wide attendance rate matching raw data calculations
- Parent sees own child's attendance calendar with correct color coding
- Teacher cannot see attendance for sections they do not teach
- Attendance entry disabled for non-instructional days (grayed out)
- Mobile responsive: attendance entry works on tablet screen (common teacher use case)

### Definition of Done — Phase 3

- [ ] Daily and period attendance recording API with bulk submission
- [ ] Attendance summary materialized view with chronic absenteeism flag
- [ ] Automated parent notification on absence (email + SMS, multilingual)
- [ ] Teacher attendance entry UI (section-based roster)
- [ ] Admin attendance dashboard with chronic absenteeism tracking
- [ ] Parent/student attendance history view (calendar format)
- [ ] Attendance data validated against school calendar

---

## Phase 4: Gradebook & Report Cards

**Goal:** Implement gradebook (assignments, scores, categories with weighting), traditional and standards-based grading, final grade calculation, and report card/transcript generation.

**Duration estimate:** 4-5 weeks

### Task 4.1: Gradebook API

**What:** Build endpoints for managing assignment categories, assignments (line items), and student scores (results). Support weighted categories, extra credit, drop-lowest, and both traditional and standards-based grading. Align with OneRoster 1.2 Gradebook Service information model.

**Design:**
```typescript
// Assignment categories (OneRoster: lineItemCategory)
// POST   /api/v1/sections/:id/categories     — create category (e.g., Homework 30%, Tests 50%)
// GET    /api/v1/sections/:id/categories     — list categories for section

// Assignments (OneRoster: lineItem)
// POST   /api/v1/sections/:id/assignments    — create assignment
// GET    /api/v1/sections/:id/assignments    — list assignments for section
// PATCH  /api/v1/assignments/:id             — update assignment

// Scores (OneRoster: result)
// POST   /api/v1/assignments/:id/scores      — bulk score entry
// PATCH  /api/v1/scores/:id                  — update individual score
// GET    /api/v1/sections/:id/gradebook      — full gradebook view (students x assignments)

interface CreateAssignmentBody {
  sectionId: string;
  categoryId?: string;
  gradingPeriodId?: string;
  title: string;
  dueDate?: string;
  pointsPossible: number;
  isExtraCredit?: boolean;
  details?: {
    rubric?: RubricCriterion[];
    standards?: string[];
    submissionType?: string;
  };
}

interface BulkScoreBody {
  scores: {
    studentId: string;
    score?: number;
    status: 'pending' | 'graded' | 'exempt' | 'missing' | 'incomplete';
    comment?: string;
    scoreDetail?: {
      rubricScores?: { criterion: string; score: number; level: string }[];
      standardsScores?: { standard: string; level: number }[];
    };
  }[];
}
```

Grade calculation engine supports:
- Weighted category averaging (Homework 30% + Tests 40% + Projects 30%)
- Total points mode (all assignments weighted equally by points)
- Standards-based grading (most-recent or decaying average per standard)
- Drop-lowest-N per category

**Testing:**
- Create 3 categories with weights summing to 100%; create assignments in each; enter scores; calculated grade matches expected weighted average
- Assignment with `isExtraCredit=true` adds points but does not increase points_possible denominator
- Category with `dropLowest=1` excludes the lowest score from the average
- Standards-based scoring: student scores on standard "CCSS.Math.3.OA.1" aggregated by most-recent method
- Bulk score entry for 30 students completes within 1 second
- Score status 'exempt' excludes the assignment from grade calculation
- Score status 'missing' counts as zero in grade calculation
- Teacher can only score assignments in their own sections (403 for others)
- Parent/student can read scores but not write them

### Task 4.2: Final Grade Calculation & GPA

**What:** Implement final grade calculation per grading period and cumulative GPA calculation. Support configurable grading scales (A-F letter, 4.0 GPA, standards-based 1-4, pass/fail). Generate final grade records that lock at the end of each grading period.

**Design:**
```typescript
// POST   /api/v1/sections/:id/finalize-grades/:periodId  — calculate and lock final grades
// GET    /api/v1/students/:id/gpa                        — cumulative and per-year GPA
// GET    /api/v1/students/:id/transcript                 — full academic transcript

// Grading scale configuration (district-level):
interface GradingScale {
  id: string;
  name: string;              // 'Standard Letter Grade'
  scaleType: 'letter' | 'numeric' | 'standards_based' | 'pass_fail';
  levels: {
    code: string;            // 'A', 'B+', etc.
    name: string;            // 'Excellent'
    numericMin: number;      // 93
    numericMax: number;      // 100
    gpaValue: number;        // 4.0
    isPassing: boolean;
  }[];
}

// GPA calculation:
// Unweighted: sum(gpa_points * credit_value) / sum(credit_value)
// Weighted: honors courses get +0.5, AP courses get +1.0
```

Final grades are immutable once the grading period is closed. Grade changes after closing require an administrative override with audit trail and reason.

**Testing:**
- Calculate final grades for a section; each student's letter grade matches the grading scale thresholds
- GPA calculation: student with A (4.0) in 3-credit course and B (3.0) in 2-credit course has GPA = 3.6
- Weighted GPA: AP course with A earns 5.0 instead of 4.0
- Final grades locked after grading period close; attempt to modify returns 403
- Admin override: change a locked final grade; audit log records the change with reason
- Transcript endpoint returns all courses, grades, and credits across all academic years

### Task 4.3: Report Card & Transcript Generation

**What:** Generate PDF report cards and transcripts from final grade data. Support configurable templates per school/district. Templates include student demographics, course grades, attendance summary, teacher comments, and standards proficiency levels.

**Design:**
```typescript
// GET  /api/v1/students/:id/report-card/:periodId?format=pdf   — individual report card
// POST /api/v1/schools/:id/report-cards/:periodId              — bulk generate for school
// GET  /api/v1/students/:id/transcript?format=pdf              — cumulative transcript

// PDF generation using @react-pdf/renderer for template-based layout:
// Template structure:
// - Header: school logo, name, address, academic year, grading period
// - Student info: name, grade, student ID, homeroom teacher
// - Grades table: course, teacher, letter grade, numeric grade, credits, comment
// - Attendance summary: days present, absent, tardy, rate
// - Standards proficiency (if standards-based): standard, proficiency level, trend
// - Footer: grading scale legend, principal signature, date
```

Templates stored as configurable JSON definitions in district config. Schools can customize logo, layout order, and included sections.

**Testing:**
- Generate report card for a student; PDF contains correct grades, attendance, and teacher comments
- Bulk generate for a school of 500 students; all PDFs created within 30 seconds
- Transcript includes all courses across all years with cumulative GPA
- Standards-based report card shows proficiency levels per standard
- Report card respects district template configuration (different layout, logo)
- PDF is accessible (tagged PDF for screen readers)
- Parent can download their child's report card; cannot access other students' reports

### Task 4.4: Gradebook UI

**What:** Build the teacher gradebook interface (spreadsheet-like grid), student grade view, and parent grade view. The gradebook grid must handle 30+ students x 50+ assignments with smooth scrolling and inline editing.

**Design:**
```tsx
// Teacher gradebook: /gradebook/:sectionId
// - Spreadsheet grid: rows = students, columns = assignments grouped by category
// - Inline cell editing for scores (click to edit, Tab to advance)
// - Category headers show weight and current class average
// - Color coding: red for missing/failing, green for passing, yellow for incomplete
// - Sidebar: assignment details panel (edit, delete, view submission stats)
// - Action bar: add assignment, calculate final grades, export to CSV

// Student/parent view: /my/grades
// - Course cards showing current grade per section
// - Drill into course: list of assignments with score, due date, status
// - Grade trend chart per course (grade over time)
```

The gradebook grid uses virtualized rendering (e.g., TanStack Table with virtualization) to handle large data sets without performance degradation.

**Testing:**
- Teacher loads gradebook for a section with 35 students and 40 assignments; renders within 1 second
- Click cell, type score, press Tab; score saved and cell advances to next student
- Category average updates in real-time as scores are entered
- Color coding correctly reflects passing/failing thresholds
- Student sees only their own scores; cannot see classmates' grades
- Parent sees grades for their enrolled children only
- Export to CSV produces a valid file with all students and scores

### Definition of Done — Phase 4

- [ ] Gradebook API with categories, assignments, and scores (OneRoster 1.2 aligned)
- [ ] Grade calculation engine supports weighted, total-points, and standards-based modes
- [ ] Final grade calculation with grading scale mapping and GPA computation
- [ ] Report card and transcript PDF generation with configurable templates
- [ ] Teacher gradebook UI with inline editing and virtualized grid
- [ ] Student and parent grade views with per-course detail
- [ ] All grade data produces audit log entries

---

## Phase 5: Parent & Student Portal

**Goal:** Deliver a self-service web and mobile portal for parents and students to view grades, attendance, messages, and school information. This is the primary engagement channel for families.

**Duration estimate:** 3-4 weeks

### Task 5.1: Portal Authentication & Account Linking

**What:** Implement parent and student account creation, email verification, and account-to-student linking. Parents must be linked to their children via the student_contact records created in Phase 2. Support invitation workflows (school sends invite to parent email).

**Design:**
```typescript
// POST   /api/v1/portal/register          — parent self-registration
// POST   /api/v1/portal/verify-email      — email verification
// POST   /api/v1/portal/link-student      — link parent account to student via invite code
// GET    /api/v1/portal/my-students       — list linked students

// Invitation flow:
// 1. Admin generates invite code per student-contact pair
// 2. Email sent to contact with invite link
// 3. Parent registers, enters invite code
// 4. System validates: invite code matches contact email
// 5. Parent account linked to student via student_contact record
// 6. Parent can now view student's data based on contact's access level

// COPPA: students under 13 cannot self-register.
// Account creation for under-13 requires parent-initiated invitation.
```

**Testing:**
- Parent receives invitation email; registers account; enters invite code; sees linked student
- Invalid invite code returns 403
- Parent with two children uses two invite codes; sees both students
- Under-13 student cannot self-register (rejected with COPPA message)
- Parent with `hasCustody=false` contact record cannot access student data (per FERPA)
- Email verification required before portal access granted

### Task 5.2: Portal Dashboard & Data Views

**What:** Build the parent/student portal dashboard showing at-a-glance summary of grades, attendance, and recent messages. Each data section links to detailed views built in Phases 3-4.

**Design:**
```tsx
// Parent portal: /portal/dashboard
// - Child selector (for parents with multiple children)
// - Grade summary cards: one per course, showing current letter grade and trend arrow
// - Attendance summary: days present/absent/tardy and current rate
// - Upcoming assignments: due within next 7 days
// - Recent messages: last 5 messages from teachers/school
// - Quick links: report cards, transcript, school calendar, contact info

// Student portal: /portal/student
// - Same data views but for self (no child selector)
// - Assignment detail with score and teacher comments
```

All data fetched via the same API endpoints used by admin/teacher views, filtered by RBAC to show only the authenticated user's linked students.

**Testing:**
- Parent dashboard shows correct current grades matching teacher gradebook
- Attendance summary matches the attendance module calculations
- Upcoming assignments listed correctly (due within 7 days, not past due)
- Recent messages display with read/unread status
- Parent with two children can switch between them; data updates
- Student portal shows only the student's own data
- Dashboard loads within 2 seconds on 3G mobile connection

### Task 5.3: Mobile App (React Native)

**What:** Build the parent/student mobile app with push notifications for grades, attendance, and messages. Core screens: dashboard, grades by course, attendance calendar, messages, and school info.

**Design:**
```tsx
// React Native (Expo) screens:
// - LoginScreen: email/password + Google/Microsoft SSO
// - DashboardScreen: grade cards, attendance summary, recent messages
// - GradesScreen: course list -> course detail -> assignment scores
// - AttendanceScreen: calendar view with color-coded days
// - MessagesScreen: inbox with unread badge
// - SettingsScreen: notification preferences, language, logout

// Push notifications via Expo Notifications:
// - Absence recorded -> "Your child Maria was marked absent today"
// - New grade posted -> "Maria received 92/100 on Math Quiz 3"
// - New message from teacher -> "New message from Ms. Johnson"
// - Notification preferences stored in user profile (opt-in per category)
```

**Testing:**
- Login with valid credentials; dashboard displays with correct student data
- Push notification received within 60 seconds of attendance recording
- Notification tap opens the relevant detail screen (attendance or grades)
- App works offline: cached data displayed with "last updated" timestamp
- Language preference applied; Spanish-speaking parent sees UI in Spanish
- App passes accessibility audit (VoiceOver on iOS, TalkBack on Android)

### Definition of Done — Phase 5

- [ ] Parent/student portal with account registration and student linking
- [ ] Dashboard showing grades, attendance, assignments, and messages
- [ ] Mobile app (iOS + Android) with push notifications
- [ ] COPPA-compliant account creation (under-13 restrictions)
- [ ] Multilingual UI (English, Spanish minimum; extensible to additional languages)
- [ ] Portal accessible via mobile browser and native app
- [ ] Performance: dashboard loads within 2 seconds on 3G connection

---

## Phase 6: AI Early Warning System

**Goal:** Build a predictive risk scoring engine that identifies students at risk of dropout, chronic absenteeism, and academic failure. Surface risk scores on admin and counselor dashboards with actionable intervention recommendations.

**Duration estimate:** 4-5 weeks

### Task 6.1: Feature Engineering Pipeline

**What:** Build a Python pipeline that extracts features from the SIS database for ML model training. Features include attendance patterns, grade trends, discipline incidents, enrollment stability, demographic factors, and temporal patterns.

**Design:**
```python
# apps/ml/pipelines/features.py

FEATURE_DEFINITIONS = {
    # Attendance features
    'attendance_rate_30d': 'Attendance rate over last 30 days',
    'attendance_rate_90d': 'Attendance rate over last 90 days',
    'absence_trend': 'Slope of weekly absence rate (positive = worsening)',
    'consecutive_absences_max': 'Longest streak of consecutive absences',
    'monday_friday_absence_rate': 'Absence rate on Mondays and Fridays (behavioral indicator)',
    
    # Academic features
    'current_gpa': 'Current cumulative GPA',
    'gpa_change_semester': 'GPA change from previous semester',
    'courses_failing': 'Number of courses with grade below passing',
    'assignment_completion_rate': 'Percentage of assignments submitted',
    'missing_assignments_30d': 'Missing assignments in last 30 days',
    
    # Discipline features
    'discipline_incidents_ytd': 'Discipline incidents year-to-date',
    'suspensions_ytd': 'Suspension days year-to-date',
    
    # Enrollment features
    'schools_attended_3yr': 'Number of schools attended in last 3 years',
    'is_new_enrollment': 'Enrolled in current school within last 90 days',
    
    # Demographic features (used carefully to avoid bias)
    'grade_level': 'Current grade level',
    'is_ell': 'English Language Learner status',
    'has_iep': 'Has active IEP',
    'free_reduced_lunch': 'Free/reduced lunch eligibility',
}

# Feature extraction query pattern:
# SELECT student features FROM attendance, grades, enrollment, discipline
# JOIN and aggregate per student per academic year
# Output: feature matrix (students x features) as Parquet file
```

Bias mitigation: race and ethnicity features are excluded from model inputs. Model outputs are audited for disparate impact across demographic groups.

**Testing:**
- Feature extraction for a school of 500 students completes within 30 seconds
- All feature values are within expected ranges (no NaN, no infinities)
- Feature correlation matrix does not include excluded demographic features
- Feature extraction handles students with partial data (new enrollments, missing grades) gracefully
- Parquet output contains correct student IDs and all defined features

### Task 6.2: Risk Prediction Models

**What:** Train and validate dropout risk, chronic absenteeism risk, and academic failure risk models. Start with logistic regression (interpretable, explainable) and graduate to gradient-boosted trees if performance warrants.

**Design:**
```python
# apps/ml/models/risk_model.py

from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import StratifiedKFold
from sklearn.calibration import CalibratedClassifierCV

class RiskModel:
    def __init__(self, risk_type: str):
        self.risk_type = risk_type  # 'dropout', 'chronic_absence', 'academic_failure'
        self.model = CalibratedClassifierCV(
            LogisticRegression(max_iter=1000, class_weight='balanced'),
            cv=5, method='isotonic'
        )
    
    def train(self, X: pd.DataFrame, y: pd.Series):
        # Stratified 5-fold cross-validation
        cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
        scores = cross_val_score(self.model, X, y, cv=cv, scoring='roc_auc')
        logger.info(f'{self.risk_type} AUC: {scores.mean():.3f} +/- {scores.std():.3f}')
        self.model.fit(X, y)
    
    def predict(self, X: pd.DataFrame) -> pd.DataFrame:
        probabilities = self.model.predict_proba(X)[:, 1]
        return pd.DataFrame({
            'score': probabilities,
            'risk_level': pd.cut(probabilities,
                bins=[0, 0.25, 0.50, 0.75, 1.0],
                labels=['low', 'moderate', 'high', 'critical']
            ),
            'contributing_factors': self._explain(X, probabilities)
        })
    
    def _explain(self, X, probabilities):
        # Feature importance per prediction using model coefficients
        coefficients = self.model.estimator.coef_[0]
        # Return top 5 contributing factors per student
        ...
```

Risk levels: low (0-0.25), moderate (0.25-0.50), high (0.50-0.75), critical (0.75-1.00). Contributing factors stored in `risk_score.factors` JSONB column.

**Testing:**
- Model achieves AUC >= 0.75 on held-out test set (using historical data or synthetic data for initial validation)
- Calibration: predicted probabilities align with observed rates (reliability diagram)
- Disparate impact analysis: risk score distributions do not differ significantly across racial/ethnic groups after excluding demographic features
- Contributing factors for a high-risk student include interpretable factors (e.g., "attendance_rate_30d: 0.72", "courses_failing: 3")
- Model retraining with updated data produces improved or stable performance (no regression)

### Task 6.3: Risk Score API & Dashboard

**What:** Build an API endpoint that returns risk scores for students and a counselor/admin dashboard that visualizes risk levels with drill-down to contributing factors and recommended interventions.

**Design:**
```typescript
// GET    /api/v1/schools/:id/risk-scores         — risk scores for all students in school
// GET    /api/v1/students/:id/risk-scores        — risk score history for a student
// POST   /api/v1/risk-scores/calculate           — trigger recalculation (admin only)

// Dashboard: /dashboard/early-warning
// - Risk level distribution chart (pie/bar: low/moderate/high/critical counts)
// - Student risk list: sortable by risk score, filterable by risk type and grade
// - Student risk detail: risk score trend, contributing factors, recommended actions
// - Recommended interventions (rule-based):
//   - High chronic absence risk -> "Schedule parent conference", "Assign mentor"
//   - High academic failure risk -> "Recommend tutoring", "Review course load"
//   - High dropout risk -> "Counselor meeting", "Connect with community resources"
```

Risk scores recalculated nightly via scheduled job. On-demand recalculation available for administrators.

**Testing:**
- Dashboard shows correct risk distribution matching database risk_score records
- Drill into a high-risk student shows contributing factors and trend chart
- Risk score trend shows improvement after interventions (attendance improves -> risk decreases)
- Only counselor and admin roles can see risk scores (teacher sees a simplified "at risk" flag only)
- Parent/student portal does NOT display risk scores (sensitive data; counselor-mediated)
- Recalculation job completes within 10 minutes for a district of 10,000 students

### Definition of Done — Phase 6

- [ ] Feature engineering pipeline extracting 15+ features from SIS data
- [ ] Trained risk models for dropout, chronic absenteeism, and academic failure
- [ ] Risk scores stored in database with contributing factors and model version
- [ ] Counselor/admin early warning dashboard with risk level visualization
- [ ] Recommended interventions displayed per risk type
- [ ] Bias audit confirming no disparate impact across demographic groups
- [ ] Nightly recalculation job runs within acceptable time window
- [ ] Risk data accessible only to authorized roles (counselor, admin)

---

## Phase 7: Special Education / IEP

**Goal:** Implement IEP lifecycle management, goal tracking, service delivery logging, accommodation management, and IDEA compliance monitoring with proactive deadline alerts.

**Duration estimate:** 4-5 weeks

### Task 7.1: IEP Lifecycle API

**What:** Build endpoints for creating, updating, and managing IEPs through their lifecycle: draft, active, amended, expired, exited. IEP data uses the hybrid model: relational core fields (status, dates, disability) with JSONB for goals, services, accommodations, team members, and state-specific form data.

**Design:**
```typescript
// POST   /api/v1/students/:id/ieps            — create IEP
// GET    /api/v1/students/:id/ieps            — list IEPs for student (history)
// GET    /api/v1/ieps/:id                     — get IEP detail
// PATCH  /api/v1/ieps/:id                     — update IEP
// POST   /api/v1/ieps/:id/amend               — create amendment (new version)
// POST   /api/v1/ieps/:id/goals               — add goal
// PATCH  /api/v1/ieps/:id/goals/:goalId       — update goal status/progress
// POST   /api/v1/ieps/:id/services            — add service
// POST   /api/v1/ieps/:id/service-log         — log service delivery

// IEP status transitions:
// draft -> active (IEP meeting held, parents consented)
// active -> amended (substantive changes, new meeting)
// active -> expired (annual review date passed without renewal)
// active -> exited (student no longer eligible or exits district)

// IDEA compliance checks (automated):
// - Annual review due within 30 days: alert case manager
// - Triennial review due within 90 days: alert case manager
// - Service delivery below required frequency: alert provider
// - Goal progress note overdue (no note in 30 days): alert teacher
```

Access restricted to special education staff, counselors, and administrators (IDEA requires strict access control on IEP data).

**Testing:**
- Create IEP with goals, services, accommodations, and team members; all data persists correctly
- Transition IEP from draft to active; status updated; audit log records transition
- Amend active IEP; new version created; previous version preserved in history
- IEP with annual review in 25 days triggers alert to case manager
- Service logged; if cumulative service delivery falls below required frequency, alert triggered
- Teacher role cannot access IEP endpoints (returns 403; IDEA restriction)
- Parent of the student CAN read IEP data (IDEA parental rights)
- State-specific form data (JSONB) validated against jurisdiction schema

### Task 7.2: Service Delivery Tracking

**What:** Build a service delivery logging system for IEP-related services (speech therapy, occupational therapy, counseling, etc.). Track sessions, durations, provider, student attendance, and progress notes. Calculate compliance rates against required service frequencies.

**Design:**
```typescript
// POST   /api/v1/iep-service-logs             — log a service session
// GET    /api/v1/ieps/:id/service-logs        — service delivery history for IEP
// GET    /api/v1/ieps/:id/compliance          — compliance dashboard data

interface ServiceLogEntry {
  iepId: string;
  studentId: string;
  serviceType: string;
  providerId: string;
  serviceDate: string;
  durationMinutes: number;
  status: 'delivered' | 'student_absent' | 'provider_absent' | 'cancelled';
  goalIds?: string[];             // goals addressed in this session
  notes?: string;
}

// Compliance calculation:
// For each service in the IEP:
//   required = service.sessionsPerWeek * weeks_elapsed
//   delivered = COUNT(service_logs WHERE status = 'delivered')
//   compliance_rate = delivered / required
//   status: 'compliant' (>=90%), 'at_risk' (70-89%), 'non_compliant' (<70%)
```

**Testing:**
- Log 8 speech therapy sessions over 4 weeks (required: 2x/week); compliance rate = 100%
- Log 6 sessions over 4 weeks; compliance rate = 75%; status = 'at_risk'
- Session with status 'student_absent' does not count toward compliance but is recorded
- Provider dashboard shows all upcoming sessions and overdue logs
- Compliance report for a school lists all active IEPs with service delivery rates
- Missing service log for > 1 week triggers automated alert to provider

### Task 7.3: IEP Management UI

**What:** Build the IEP management interface for special education coordinators, including IEP creation wizard, goal tracking dashboard, service log entry, and compliance monitoring.

**Design:**
```tsx
// IEP List: /special-ed/ieps
// - Table: student name, disability, IEP status, next review date, compliance status
// - Filters: school, status, disability category, compliance status
// - Color-coded review urgency (green >60 days, yellow 30-60, red <30)

// IEP Detail: /special-ed/ieps/:id
// - Tabs: Overview | Goals | Services | Accommodations | Team | Service Log | Forms
// - Goals tab: goal cards with progress bar, trend indicator, and "add note" button
// - Services tab: required services with frequency, provider, and delivery rate meter
// - Service Log tab: chronological list with "log session" button
// - Forms tab: state-specific IEP form data (rendered from JSONB schema)

// IEP Creation Wizard: /special-ed/ieps/new
// - Step 1: Select student, disability category
// - Step 2: Add goals with baselines and targets
// - Step 3: Define services with providers and frequencies
// - Step 4: Add accommodations
// - Step 5: Identify team members
// - Step 6: Review and submit
```

**Testing:**
- Create IEP via wizard; all 6 steps complete; IEP saved with all data
- Goal progress note added; progress bar updates; note appears in chronological log
- Service log entry submitted; compliance meter updates in real-time
- IEPs approaching annual review date highlighted in red on list view
- Compliance dashboard correctly calculates rates across all services
- Only authorized roles (special_ed, counselor, admin) can access IEP screens

### Definition of Done — Phase 7

- [ ] IEP lifecycle API with status transitions, goals, services, accommodations, team
- [ ] Service delivery tracking with compliance calculation against required frequencies
- [ ] Automated alerts for upcoming reviews, overdue services, and missing progress notes
- [ ] IEP management UI with creation wizard and compliance dashboard
- [ ] IDEA-compliant access control (restricted to authorized personnel + parents)
- [ ] State-specific IEP form data supported via JSONB schemas
- [ ] Complete audit trail for all IEP data modifications

---

## Phase 8: Interoperability (Ed-Fi & OneRoster)

**Goal:** Implement Ed-Fi ODS/API compatibility for state longitudinal data system (SLDS) submission and OneRoster 1.2 API for rostering to LMS and edtech tools. This phase makes the SIS interoperable with the broader education technology ecosystem.

**Duration estimate:** 4-5 weeks

### Task 8.1: Ed-Fi API Provider

**What:** Implement an Ed-Fi-compatible REST API that exposes SIS data in Ed-Fi Data Standard v6.0 format. This enables state education agencies to pull student, enrollment, attendance, and grade data directly from the SIS without manual extracts.

**Design:**
```typescript
// Ed-Fi API endpoints (aligned with Ed-Fi ODS/API v7.x):
// GET    /edfi/v6/students                    — Ed-Fi Student resources
// GET    /edfi/v6/studentSchoolAssociations   — enrollments
// GET    /edfi/v6/staffs                      — staff records
// GET    /edfi/v6/sections                    — sections
// GET    /edfi/v6/studentSectionAssociations  — section enrollments
// GET    /edfi/v6/grades                      — final grades
// GET    /edfi/v6/studentAttendanceEvents     — attendance events

// Data transformation layer:
// Internal student model -> Ed-Fi Student resource JSON
// Maps: student.stateStudentId -> studentUniqueId
//        student.firstName -> name.firstName
//        student.demographics.races -> races[].raceDescriptor
//        enrollment.gradeLevel -> gradeLevelDescriptor

// Authentication: OAuth 2.0 (client credentials grant)
// following Ed-Fi's authentication pattern
```

Transformation layer handles the mapping between the hybrid relational + JSONB model and Ed-Fi's fully normalized JSON structure. State-specific descriptor values loaded from district configuration.

**Testing:**
- GET `/edfi/v6/students` returns valid Ed-Fi Student JSON for all active students
- Ed-Fi Student resource includes all required fields per Ed-Fi v6.0 specification
- Pagination works correctly with Ed-Fi's `offset` and `limit` parameters
- OAuth 2.0 client credentials authentication validated (invalid credentials return 401)
- Ed-Fi change queries (delta sync via `lastModifiedDate`) return only modified records
- Transformation correctly maps JSONB state_fields to Ed-Fi descriptors
- Response validates against the Ed-Fi JSON Schema

### Task 8.2: OneRoster 1.2 API

**What:** Implement OneRoster 1.2 Rostering and Gradebook APIs for syncing class rosters and grades to LMS platforms (Google Classroom, Canvas, Microsoft Teams) and edtech tools.

**Design:**
```typescript
// OneRoster 1.2 Rostering Service endpoints:
// GET    /ims/oneroster/v1p2/orgs             — schools/districts
// GET    /ims/oneroster/v1p2/academicSessions — academic years/terms
// GET    /ims/oneroster/v1p2/courses          — courses
// GET    /ims/oneroster/v1p2/classes          — sections (OneRoster calls them "classes")
// GET    /ims/oneroster/v1p2/users            — students and teachers
// GET    /ims/oneroster/v1p2/enrollments      — student-class and teacher-class enrollments

// OneRoster 1.2 Gradebook Service endpoints:
// GET    /ims/oneroster/v1p2/lineItems        — assignments
// GET    /ims/oneroster/v1p2/results          — scores
// PUT    /ims/oneroster/v1p2/results/:id      — update score (from LMS back to SIS)

// Authentication: OAuth 2.0 (client credentials grant per OneRoster 1.2 spec)
// Response format: application/json per OneRoster JSON binding
```

OneRoster entities map directly to the hybrid model's relational tables (course->courses, section->classes, enrollment->enrollments, assignment->lineItems, student_score->results).

**Testing:**
- GET `/ims/oneroster/v1p2/classes` returns valid OneRoster Class resources for all active sections
- Enrollment endpoint returns both student and teacher enrollments with correct roles
- Gradebook lineItems correspond to assignments; results correspond to student scores
- OneRoster filtering works: `?filter=role='student'` on users returns only students
- OAuth 2.0 authentication per OneRoster spec (client credentials)
- PUT result (score update from LMS) writes back to student_score table with audit trail
- Validate against 1EdTech OneRoster 1.2 conformance test suite

### Task 8.3: LMS Integration Connectors

**What:** Build pre-configured connectors for Google Classroom, Canvas LMS, and Microsoft Teams (via School Data Sync). These connectors use the OneRoster API internally but handle platform-specific authentication and setup.

**Design:**
```typescript
// Admin setup UI: /admin/integrations
// - Google Classroom: OAuth 2.0 with Google Workspace admin consent
// - Canvas LMS: developer key + API token configuration
// - Microsoft Teams: Azure AD app registration for School Data Sync

// Sync modes:
// - Manual: admin triggers sync from UI
// - Scheduled: automatic sync every N hours (configurable)
// - Real-time: webhook-based push on enrollment changes (where platform supports it)

// Sync operations:
// 1. Push roster (classes, students, teachers) from SIS to LMS
// 2. Pull grades from LMS back to SIS (Canvas -> OneRoster results -> student_score)
// 3. Conflict resolution: SIS is the system of record for roster; LMS is co-source for grades
```

**Testing:**
- Google Classroom sync: classes created in Google Classroom match SIS sections; students enrolled correctly
- Canvas LMS: roster sync via OneRoster; grades pulled from Canvas appear in SIS gradebook
- Microsoft Teams: School Data Sync receives roster data; Teams classes created for each section
- Sync conflict: student enrolled in SIS but removed in LMS -> SIS wins (student re-synced to LMS)
- Sync status dashboard shows last sync time, records synced, and any errors
- Integration credentials stored encrypted; accessible only to district admin

### Definition of Done — Phase 8

- [ ] Ed-Fi API provider serving Student, Enrollment, Attendance, and Grade resources in Ed-Fi v6.0 format
- [ ] OneRoster 1.2 Rostering and Gradebook APIs serving all required resources
- [ ] Google Classroom, Canvas LMS, and Microsoft Teams connectors functional
- [ ] OAuth 2.0 authentication on all interoperability endpoints
- [ ] Sync status dashboard for administrators
- [ ] Response payloads validate against Ed-Fi and OneRoster JSON schemas
- [ ] Bi-directional grade sync between LMS and SIS

---

## Phase 9: Master Schedule Builder

**Goal:** Implement the master schedule builder with conflict detection, course request collection, section creation, teacher assignment, and room allocation. Optionally include AI-assisted schedule optimization.

**Duration estimate:** 4-5 weeks

### Task 9.1: Course Catalog & Course Requests

**What:** Build the course catalog management system and student course request workflow. Students (or counselors on their behalf) submit course requests; administrators review and approve requests; the system tallies demand to inform section creation.

**Design:**
```typescript
// Course catalog:
// GET    /api/v1/courses                      — list courses in catalog
// POST   /api/v1/courses                      — create course
// PATCH  /api/v1/courses/:id                 — update course metadata (prerequisites, etc.)

// Course requests:
// POST   /api/v1/course-requests              — student submits course request
// GET    /api/v1/students/:id/course-requests — list student's requests
// GET    /api/v1/courses/:id/demand           — tally requests per course (admin view)
// PATCH  /api/v1/course-requests/:id          — approve/deny request

interface CourseRequest {
  studentId: string;
  courseId: string;
  academicYearId: string;
  priority: number;              // 1 = first choice, 2 = alternate, etc.
  isRequired: boolean;           // graduation requirement vs elective
  requestedBy: string;           // student, counselor, or parent
  status: 'pending' | 'approved' | 'denied' | 'scheduled';
  notes?: string;
}
```

Prerequisite checking: system validates that the student has completed (or is currently enrolled in) all prerequisite courses before accepting the request.

**Testing:**
- Student requests Calculus; prerequisite check confirms Algebra 2 completed; request accepted
- Student requests AP Chemistry without prerequisite; request rejected with explanation
- Course demand report shows request counts per course with section count recommendations
- Counselor can submit requests on behalf of students
- Student with IEP: accommodations noted on course requests for scheduling consideration

### Task 9.2: Schedule Builder Engine

**What:** Build the schedule construction engine that assigns students to sections, teachers to sections, and sections to rooms and time slots. Support constraint-based scheduling with conflict detection.

**Design:**
```typescript
// POST   /api/v1/schedules/build              — generate master schedule
// GET    /api/v1/schedules/:id                — get schedule status and results
// GET    /api/v1/schedules/:id/conflicts      — list unresolved conflicts
// POST   /api/v1/schedules/:id/publish        — publish schedule (creates enrollments)

// Constraints:
// Hard constraints (must satisfy):
//   - No student double-booked (two sections in same period)
//   - No teacher double-booked
//   - No room double-booked
//   - IEP-required courses must be scheduled
//   - Section enrollment <= max_enrollment
//
// Soft constraints (optimize):
//   - Minimize student free periods
//   - Teacher period preferences (don't want period 1, prefer consecutive periods)
//   - Balance section sizes (equitable distribution)
//   - Keep IEP students' schedules contiguous (minimize transitions)

// Algorithm: constraint satisfaction + greedy assignment
// 1. Sort courses by constraint severity (required > IEP > elective)
// 2. For each course, create sections based on demand / max_enrollment
// 3. Assign sections to time slots using constraint propagation
// 4. Assign students to sections (priority: required > first-choice > alternate)
// 5. Report conflicts (students who could not be fully scheduled)
```

**Testing:**
- Build schedule for a school with 500 students, 60 courses, 8 periods; no hard constraint violations
- All IEP-required courses scheduled for relevant students
- No student or teacher double-booked in any period
- Room capacity not exceeded
- Conflicts reported with specific details (which student, which courses conflict)
- Published schedule creates section_enrollment records for all assigned students

### Task 9.3: Schedule UI

**What:** Build the administrative schedule builder interface with visual grid, conflict highlighting, and manual adjustment capabilities. Build teacher and student schedule views.

**Design:**
```tsx
// Admin: /scheduling/builder
// - Visual grid: rows = periods, columns = rooms or teachers
// - Drag-and-drop sections to reassign rooms/periods
// - Conflict highlighting: red borders on cells with conflicts
// - Sidebar: unscheduled sections, unplaced students, conflict details
// - Action bar: auto-build, publish, export

// Teacher: /my/schedule
// - Weekly view: periods with section names, rooms, student counts
// - Daily view: period-by-period detail with roster links

// Student: /my/schedule
// - Weekly grid with course names, teachers, room numbers
```

**Testing:**
- Admin grid displays all sections correctly positioned by period and room
- Drag section to a new period; conflict detection runs; conflicts highlighted immediately
- Publish schedule; all students receive their schedules; section enrollments created
- Teacher schedule view shows correct sections per period
- Student schedule view matches published assignments

### Definition of Done — Phase 9

- [ ] Course catalog with prerequisite management
- [ ] Student course request workflow with demand reporting
- [ ] Schedule builder engine with constraint satisfaction and conflict detection
- [ ] All hard constraints satisfied (no double-booking of students, teachers, or rooms)
- [ ] Administrative schedule UI with visual grid and drag-and-drop
- [ ] Teacher and student schedule views
- [ ] Published schedule creates section enrollments

---

## Phase 10: Health, Behaviour & Communication

**Goal:** Implement health records (immunizations, allergies, medications, nurse visits), behaviour/discipline tracking, and school-wide communication tools.

**Duration estimate:** 3-4 weeks

### Task 10.1: Health Records Module

**What:** Build student health records management using the JSONB-based design from the hybrid model. Track immunizations, allergies, medications, health conditions, screenings, and nurse visits. Support HIPAA-compliant access control.

**Design:**
```typescript
// GET    /api/v1/students/:id/health          — get health record
// PATCH  /api/v1/students/:id/health          — update health record
// POST   /api/v1/students/:id/nurse-visits    — log nurse visit
// GET    /api/v1/schools/:id/immunization-compliance  — school-wide compliance report

// Health record (single JSONB-heavy record per student):
interface StudentHealth {
  immunisations: Immunisation[];
  allergies: Allergy[];
  medications: Medication[];
  conditions: HealthCondition[];
  healthScreenings: Screening[];
}

// Access control: health data accessible only to nurse, school_admin, and district_admin
// Teacher receives limited view: allergy alerts and medication flags only (need-to-know)
```

Immunization compliance calculated against jurisdiction-specific requirements (e.g., California requires DTaP, MMR, Polio, Varicella, Hepatitis B for school entry).

**Testing:**
- Create health record with immunizations; compliance check returns compliant/non-compliant status
- Add allergy with severity 'life_threatening'; teacher allergy alert view shows this student
- Log nurse visit with disposition 'sent_home'; parent notification triggered
- Health data not accessible to teacher role (403) except allergy alerts
- Immunization compliance report for school shows percentage of students meeting requirements
- Medication with `selfCarry=true` noted separately for classroom awareness

### Task 10.2: Behaviour & Discipline Tracking

**What:** Implement discipline incident recording, student involvement tracking, and action management (warning, detention, suspension, expulsion). Support MTSS (Multi-Tiered System of Supports) intervention workflow.

**Design:**
```typescript
// POST   /api/v1/discipline-incidents         — create incident
// GET    /api/v1/schools/:id/discipline       — list incidents for school
// GET    /api/v1/students/:id/discipline      — discipline history for student
// POST   /api/v1/students/:id/interventions   — create MTSS intervention plan

// Discipline incident with JSONB participants (from hybrid model):
interface DisciplineIncident {
  schoolId: string;
  incidentDate: string;
  incidentTime?: string;
  location: string;
  description: string;
  severity: 'minor' | 'moderate' | 'major';
  reportedBy: string;
  participants: {
    studentId: string;
    role: 'offender' | 'victim' | 'witness';
    infraction?: string;
    action?: string;
    startDate?: string;
    endDate?: string;
    daysSuspended?: number;
  }[];
  stateFields?: Record<string, unknown>;
}
```

**Testing:**
- Create incident with two participants (offender + victim); both students' discipline history updated
- Suspension creates attendance records for suspended days (absent_excused with reason 'suspension')
- Student with 3+ incidents in 30 days flagged for MTSS intervention review
- Discipline dashboard shows incident trends by type, location, and grade level
- State-specific fields (e.g., weapon/drug involvement flags) tracked for state reporting

### Task 10.3: Communication Platform

**What:** Build messaging between staff, parents, and students. Support direct messages, class-wide announcements, school-wide announcements, and automated notifications. Messages delivered via portal, email, SMS, and push notification.

**Design:**
```typescript
// POST   /api/v1/messages                     — send message
// GET    /api/v1/messages/inbox               — inbox for current user
// PATCH  /api/v1/messages/:id/read            — mark as read
// POST   /api/v1/messages/announcements       — school/class announcement

interface SendMessageBody {
  subject?: string;
  body: string;
  messageType: 'direct' | 'announcement' | 'notification';
  recipientIds?: string[];         // for direct messages
  recipientGroup?: string;         // 'section:uuid', 'school:uuid', 'grade:08'
  channels: ('portal' | 'email' | 'sms' | 'push')[];
  priority: 'normal' | 'high' | 'urgent';
  translateTo?: string[];          // auto-translate to these languages
}
```

AI-assisted translation: messages to parents can be auto-translated into the contact's preferred language using a translation API.

**Testing:**
- Teacher sends message to all parents in a section; all contacts receive via configured channels
- School-wide announcement delivered to all parents in the school
- Message marked as read; read timestamp recorded; unread badge updated
- Message translated to Spanish for Spanish-speaking parents
- Urgent message triggers push notification immediately (no delay)
- Message delivery status tracked (sent, delivered, failed, read)

### Definition of Done — Phase 10

- [ ] Health records module with immunizations, allergies, medications, and nurse visits
- [ ] Immunization compliance reporting per jurisdiction requirements
- [ ] Discipline incident tracking with participant management and MTSS integration
- [ ] Communication platform with direct messages, announcements, and multi-channel delivery
- [ ] Automated translation for parent communications
- [ ] HIPAA-compliant access control on health data
- [ ] Behaviour data feeds into Phase 6 AI risk models

---

## Phase 11: Tuition, Fees & International Deployment

**Goal:** Implement tuition and fee management for private/faith-based schools, multi-currency support for international deployments, and GDPR compliance tooling for European schools.

**Duration estimate:** 3-4 weeks

### Task 11.1: Fee & Tuition Management

**What:** Build fee structure configuration, student billing, payment tracking, and financial reporting for private and faith-based schools. Support installment plans, sibling discounts, financial aid, and payment gateway integration.

**Design:**
```typescript
// POST   /api/v1/fee-structures               — create fee structure
// GET    /api/v1/students/:id/fees            — student billing summary
// POST   /api/v1/students/:id/payments        — record payment
// GET    /api/v1/schools/:id/financial-report — revenue and outstanding balance report

// Payment gateway integration:
// - Stripe: credit card, ACH bank transfer
// - PayPal: alternative payment method
// - Configurable per school via district config JSONB

// Fee calculation:
// base_amount
//   - sibling_discount (e.g., 10% second child, 20% third)
//   - financial_aid_amount
//   - scholarship_amount
//   = amount_due
// Installment schedule generated from fee_structure.payment_config JSONB
```

**Testing:**
- Create annual tuition fee of $12,000 with quarterly installments; student billed $3,000 per quarter
- Sibling discount applied: second child receives 10% discount; billing reflects $2,700/quarter
- Payment recorded via Stripe webhook; student_fee.amount_paid updated; status changes to 'partial'
- Financial report shows total revenue collected, outstanding balances, and overdue accounts
- Overdue payment triggers automated reminder to parent

### Task 11.2: Multi-Currency & Internationalization

**What:** Extend the platform for international school networks. Add multi-currency fee management (ISO 4217), multi-language UI (beyond English/Spanish), and jurisdiction-specific configurations for non-US deployments.

**Design:**
```typescript
// Multi-currency:
// - Fee structures define currency per ISO 4217 (USD, EUR, GBP, AED, SGD)
// - Payment recording includes currency and exchange rate at time of payment
// - Financial reports generated in school's base currency

// Internationalization:
// - UI language packs: English, Spanish, French, Arabic, Mandarin (extensible)
// - Date formats, number formats, calendar systems configurable per locale
// - Academic calendar supports non-September start (e.g., April in Japan, January in Australia)

// Jurisdiction-specific:
// - UK: Key Stage grade levels instead of US K-12
// - UAE: MOE reporting requirements
// - India: CBSE/ICSE board alignment
// Each jurisdiction adds a config profile to district.config JSONB
```

**Testing:**
- School in UAE creates fees in AED; financial report displays in AED
- Parent portal in French displays all UI strings in French
- Academic year starting in January (Southern Hemisphere) creates correct grading periods
- UK school uses Key Stage grade levels (KS1, KS2, KS3, KS4, KS5) instead of US grades

### Task 11.3: GDPR Compliance Tooling

**What:** Implement GDPR-required features for European school deployments: data subject access requests (DSAR), right-to-erasure workflows, consent management, and data residency configuration.

**Design:**
```typescript
// POST   /api/v1/gdpr/access-request          — generate data export for a student (DSAR)
// POST   /api/v1/gdpr/erasure-request         — initiate data erasure workflow
// GET    /api/v1/students/:id/consents        — list all consents and their status
// POST   /api/v1/students/:id/consents        — record consent grant or revocation

// Data Subject Access Request (Article 15):
// - Export all student data as structured JSON within 30 days
// - Include: demographics, grades, attendance, health, IEP, communications
// - Exclude: AI model internals, staff-only notes marked as non-disclosable

// Right to Erasure (Article 17):
// - Anonymize student PII across all tables
// - Retain anonymized aggregate data for statistical reporting
// - Remove from search indexes and caches
// - Audit log: record erasure but not the erased data
// - Blocked if legal obligation to retain (e.g., active IEP under IDEA)

// Data Residency:
// - District config specifies data residency region (eu-west-1, eu-central-1)
// - API enforces that student data for EU districts does not leave the configured region
```

**Testing:**
- DSAR export for a student produces complete JSON with all stored data within 30 days
- Erasure request anonymizes student name, DOB, email, addresses; retains anonymous attendance/grade records
- Erasure blocked for student with active IEP (legal obligation to retain)
- Consent record tracks grant and revocation with timestamps
- EU district data queries do not route to non-EU database replicas

### Definition of Done — Phase 11

- [ ] Fee and tuition management with installment plans, sibling discounts, and payment gateway integration
- [ ] Multi-currency support for international school networks
- [ ] Multilingual UI with 5+ language packs
- [ ] GDPR DSAR export and right-to-erasure workflows
- [ ] Data residency configuration for EU deployments
- [ ] Consent management tracking per GDPR Article 7

---

## Phase 12: Advanced AI & Analytics

**Goal:** Build advanced AI capabilities that differentiate the platform: AI-assisted schedule optimization, automated IEP compliance monitoring, intelligent parent communication drafting, and real-time data quality anomaly detection.

**Duration estimate:** 5-6 weeks

### Task 12.1: AI-Assisted Schedule Optimization

**What:** Enhance the Phase 9 schedule builder with AI-powered optimization that generates conflict-free, equity-aware schedules accounting for teacher preferences, room constraints, IEP requirements, and class size equity simultaneously.

**Design:**
```python
# apps/ml/pipelines/schedule_optimizer.py
# Approach: constraint satisfaction problem (CSP) solved via
# genetic algorithm or simulated annealing

# Hard constraints (same as Phase 9):
# - No double-booking (students, teachers, rooms)
# - IEP-required sections scheduled
# - Room capacity respected

# Soft constraints (optimized by AI):
# - Teacher preference satisfaction score
# - Class size equity (minimize standard deviation of section sizes)
# - Student free period minimization
# - IEP schedule contiguity (minimize transitions for students with disabilities)
# - Equity: ensure AP/honors course access is equitable across demographics

# Optimization loop:
# 1. Generate initial feasible schedule (greedy assignment from Phase 9)
# 2. Evaluate fitness function (weighted sum of soft constraint satisfaction)
# 3. Apply mutations (swap sections between periods, reassign rooms)
# 4. Iterate until convergence or time limit (5 minutes)
# 5. Return best schedule with fitness score and constraint satisfaction report
```

**Testing:**
- AI-optimized schedule has higher fitness score than greedy baseline
- Equity constraint: AP course access does not differ by >5% across demographic groups
- Teacher preference satisfaction >= 80% (measured against submitted preferences)
- Class size standard deviation within 3 students across sections of the same course
- Optimization completes within 5 minutes for a school of 1,000 students
- Human scheduler can override AI suggestions via the drag-and-drop UI

### Task 12.2: Automated IEP Compliance Monitoring

**What:** Build a continuous monitoring system that compares IEP service delivery, goal progress, and review schedules against IDEA requirements. Generate proactive alerts before compliance gaps occur, not after.

**Design:**
```python
# apps/ml/pipelines/iep_compliance.py

# Monitoring rules:
# 1. Annual review approaching: alert 60, 30, 14, 7 days before due date
# 2. Triennial review approaching: alert 90, 60, 30 days before
# 3. Service delivery shortfall: if weekly delivery rate drops below 80%, alert
# 4. Goal progress stale: if no progress note in 30 days for active goal, alert
# 5. Consent expiration: if parental consent approaching expiry, alert
# 6. Team meeting overdue: if no meeting logged in 90 days, alert
# 7. Transition planning: for students turning 14/16, check transition plan exists

# Alert delivery:
# - In-app notification to case manager
# - Email to special education coordinator
# - Weekly compliance digest to school administrator
# - District-level compliance scorecard (aggregate view)
```

**Testing:**
- IEP with annual review in 25 days triggers alerts at 30-day and 14-day thresholds
- Service delivery drops to 60% of required frequency; alert sent to provider and coordinator
- Goal with no progress note in 35 days triggers stale progress alert
- Student turning 14 without transition plan triggers transition planning alert
- Weekly compliance digest email contains correct counts and student details
- District scorecard shows compliance rate by school

### Task 12.3: Data Quality Anomaly Detection

**What:** Build real-time anomaly detection that flags implausible data entries, duplicate records, and missing mandatory fields as data is entered, rather than during annual audits.

**Design:**
```python
# apps/ml/pipelines/data_quality.py

# Anomaly detection rules (statistical + rule-based):
# 1. Grade distribution: flag if a section's grade distribution deviates >2 SD from school average
# 2. Attendance pattern: flag if a student's absence pattern is implausible (e.g., absent every Monday only)
# 3. Duplicate detection: fuzzy match on name + DOB to identify potential duplicate enrollments
# 4. Missing fields: flag students missing mandatory fields for state reporting (varies by jurisdiction)
# 5. Age-grade mismatch: flag if student's age is >2 years from grade-level norm
# 6. Enrollment anomaly: flag if student is enrolled in more courses than the school's period count allows
# 7. Score anomaly: flag if a score is entered above points_possible

# Real-time checks (on data entry):
# - Rules 4, 6, 7 run synchronously and block invalid data
# - Rules 1, 2, 3, 5 run asynchronously and produce warnings (not blocks)
```

**Testing:**
- Grade distribution anomaly: section where 95% of students receive A flagged for review
- Duplicate detection: two students with same name and DOB at different schools flagged
- Missing mandatory field: student without state_student_id flagged before state reporting deadline
- Score entered as 110 on a 100-point assignment rejected in real-time (rule 7)
- Student enrolled in 10 sections when school has 8 periods flagged (rule 6)
- Data quality dashboard shows anomaly counts by type and school

### Task 12.4: Intelligent Parent Communication

**What:** Build an AI-powered communication assistant that drafts context-aware, personalized messages to parents in their preferred language. Messages are triggered by SIS events (attendance, grades, upcoming deadlines) and reviewed by staff before sending.

**Design:**
```typescript
// POST   /api/v1/communications/draft         — AI generates message draft
// POST   /api/v1/communications/send          — staff approves and sends

interface DraftCommunicationRequest {
  studentId: string;
  triggerEvent: string;           // 'chronic_absence', 'grade_drop', 'upcoming_iep_review'
  tone: 'supportive' | 'informational' | 'urgent';
  targetLanguage?: string;        // defaults to contact's preferred_language
}

// AI drafting process:
// 1. Gather context: student's attendance, grades, IEP status, recent communications
// 2. Generate draft in English using Claude API
// 3. Translate to target language if needed
// 4. Staff reviews and edits draft in the communication UI
// 5. Staff approves; message sent via configured channels
// 6. Message and AI involvement logged in audit trail

// Example generated draft for chronic absence:
// "Dear Mrs. Garcia,
//  We've noticed that Maria has been absent 8 days this month,
//  which puts her attendance rate at 78%. Regular attendance is
//  important for her success in 8th grade. We'd love to schedule
//  a brief phone call to discuss how we can support Maria's
//  attendance. Would Tuesday or Thursday after 3pm work for you?
//  Warmly, Ms. Johnson"
```

Staff always reviews and approves AI-generated messages before sending. No fully automated AI-to-parent communication without human review.

**Testing:**
- Draft for chronic absence includes correct absence count and attendance rate
- Draft tone matches requested tone (supportive vs urgent)
- Draft translated to Spanish for Spanish-speaking parent; translation is natural and accurate
- Staff can edit draft before sending; final sent message includes edits
- Audit trail records that message was AI-drafted, staff-reviewed, and approved
- Drafted message does not include any information the parent is not authorized to see (FERPA)

### Definition of Done — Phase 12

- [ ] AI schedule optimizer improves fitness score over baseline greedy algorithm
- [ ] Automated IEP compliance monitoring with proactive alerts at configurable thresholds
- [ ] Data quality anomaly detection with real-time blocking rules and async warnings
- [ ] Intelligent parent communication drafting with staff review workflow
- [ ] All AI outputs auditable (model version, inputs, outputs logged)
- [ ] Staff always in the loop for AI-generated parent communications

---

## Summary

| Phase | Name | Duration | Dependencies | Key Deliverables |
|-------|------|----------|--------------|------------------|
| 1 | Foundation & Infrastructure | 4-5 weeks | None | Monorepo, DB schema, auth, RBAC, audit, CI/CD |
| 2 | Student Records & Enrollment | 4-5 weeks | Phase 1 | Student CRUD, enrollment workflows, contacts, import, admin UI |
| 3 | Attendance | 3-4 weeks | Phase 2 | Daily/period attendance, chronic absenteeism, parent notifications, UI |
| 4 | Gradebook & Report Cards | 4-5 weeks | Phase 2 | Gradebook API, grade calculation, report cards, transcript PDF, gradebook UI |
| 5 | Parent & Student Portal | 3-4 weeks | Phases 3, 4 | Portal dashboard, mobile app, push notifications, COPPA compliance |
| 6 | AI Early Warning | 4-5 weeks | Phases 3, 4 | Risk models, feature pipeline, counselor dashboard, bias audit |
| 7 | Special Education / IEP | 4-5 weeks | Phase 2 | IEP lifecycle, service tracking, compliance monitoring, IEP UI |
| 8 | Interoperability | 4-5 weeks | Phases 2, 3, 4 | Ed-Fi API, OneRoster 1.2, LMS connectors |
| 9 | Scheduling | 4-5 weeks | Phases 2, 4 | Course requests, schedule builder, conflict detection, schedule UI |
| 10 | Health, Behaviour & Communication | 3-4 weeks | Phase 2 | Health records, discipline tracking, messaging platform |
| 11 | Tuition, Fees & International | 3-4 weeks | Phase 2 | Fee management, multi-currency, GDPR tooling |
| 12 | Advanced AI & Analytics | 5-6 weeks | Phases 6, 7, 8 | AI scheduling, IEP compliance AI, anomaly detection, AI communications |

**Total estimated duration:** 46-58 weeks (approximately 11-14 months)

**MVP (Phases 1-5):** 18-23 weeks (approximately 4.5-5.5 months) delivers a functional SIS with student records, attendance, grades, and parent portal.

**Competitive differentiation (Phases 6, 7, 12):** AI early warning, IEP compliance monitoring, and intelligent communication represent the platform's key differentiators from incumbents, where these capabilities are either absent or bolt-on.
