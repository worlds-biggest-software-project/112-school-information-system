# School Information System — Feature & Functionality Survey

> Candidate #112 · Researched: 2026-05-01

## Solutions Analysed

| Tool | Type | Licence / Model | URL |
|------|------|-----------------|-----|
| PowerSchool SIS | Commercial K-12 SIS (market leader) | Commercial SaaS | powerschool.com |
| Infinite Campus | Commercial K-12 SIS | Commercial SaaS | infinitecampus.com |
| Skyward SMS / Qmlativ | Commercial K-12 SIS + ERP | Commercial SaaS | skyward.com |
| FACTS SIS | Commercial SIS (private/faith-based) | Commercial SaaS | factsmgt.com |
| Alma | Commercial cloud SIS | Commercial SaaS | alma.com |
| Aeries SIS | Commercial K-12 SIS (California-focused) | Commercial SaaS | aeries.com |
| Frontline Education | Commercial K-12 admin suite (HR + SIS) | Commercial SaaS | frontlineeducation.com |
| Fedena | Open-source school management system | GPL-3.0 | fedena.com |
| openSIS (OS4Ed) | Open-source K-12 SIS | GPL-2.0 | opensis.com |
| Classe365 | Cloud SIS (international / multi-campus) | Commercial SaaS | classe365.com |

## Feature Analysis by Solution

### PowerSchool SIS

**Core features**
- Student records management: demographic data, enrollment history, and document storage
- Attendance tracking: daily, period-by-period, and parent notification workflows
- Gradebook and grade reporting: standards-based and traditional grading, report card generation
- Master schedule builder with conflict detection and teacher assignment
- Parent and student portal (unified web + mobile app) for real-time grade and attendance visibility
- Special education module: IEP tracking, service logging, and progress note management

**Differentiating features**
- Largest installed base in North America (23% of identified implementations) — widest third-party integration ecosystem
- PowerSchool Analytics: enterprise data warehouse with pre-built dashboards for district leadership
- Unified platform strategy: SIS, LMS (Schoology), assessment, and HR tools under one vendor contract
- State-compliance reporting for all 50 US states and Canadian provinces

**UX patterns**
- Role-based web dashboards for administrators, teachers, counsellors, parents, and students
- Mobile app (PowerSchool Mobile) for parent grade and attendance notifications
- Bulk data operations (mass enrollment, grade import) for district-level administration

**Integration points**
- Ed-Fi API for state longitudinal data system (SLDS) submission
- IMS OneRoster 1.2 for rostering to third-party edtech tools
- SIF (Schools Interoperability Framework) for legacy system interoperability
- Schoology LMS bidirectional grade sync

**Known gaps**
- January 2025 data breach exposed millions of student records — significant reputational and security concern
- Complex, aging UI for some modules (attendance configuration, scheduling) that has not been fully modernised
- Per-student pricing is among the highest in the market at scale
- Heavy professional services dependency for initial configuration and state-reporting setup

**Licence / IP notes**
- Proprietary commercial SaaS; acquired by Bain Capital ($5.6B, October 2024)

---

### Infinite Campus

**Core features**
- Enrollment and student records management with configurable custom fields
- Attendance: daily, period, and event attendance with automated parent notification
- Gradebook: standards-based and traditional grading with configurable grading scales
- Scheduling: master schedule, course catalog, and student course requests with conflict resolution
- Campus Portal: parent and student self-service for grades, attendance, and messaging
- State reporting: built-in extract and submission tools for major US state formats

**Differentiating features**
- Second-ranked US SIS with 10% market share; strong in large urban districts
- Campus Analytics: built-in cohort analysis and early-warning dashboard without separate BI tools
- Chronic absenteeism alerts and multi-tiered support (MTSS) tracking natively in the SIS

**UX patterns**
- Unified web application with consistent navigation across all modules
- Configurable home page widgets for each role (administrator, teacher, counsellor)
- Campus Mobile app for parents and students

**Integration points**
- Ed-Fi API compatibility for state data system integration
- IMS OneRoster for LMS/tool rostering
- API-first architecture with published REST APIs for custom integrations

**Known gaps**
- Scheduling module less powerful than PowerSchool's for very large high schools with complex course loads
- Third-party edtech ecosystem smaller than PowerSchool's
- International deployments limited; primarily US-centric state reporting coverage

**Licence / IP notes**
- Proprietary commercial SaaS; Minnesota-based and privately held

---

### Skyward SMS / Qmlativ

**Core features**
- Student management: enrollment, demographics, attendance, and grade reporting
- ERP integration: finance, HR, and payroll in the same platform (differentiating from SIS-only competitors)
- Qmlativ: next-generation cloud platform with modern UI replacing legacy SMS
- Family access portal: grades, attendance, fee payment, and course registration
- Special education: IEP management with IDEA-compliance workflows

**Differentiating features**
- Only major K-12 SIS vendor with integrated district ERP (finance + HR) in the same product suite
- Partnership with Panorama Education for MTSS, SEL, and AI-powered early-warning tools
- Qmlativ open API platform with published developer documentation for custom integrations

**UX patterns**
- Qmlativ features a modern card-based UI significantly improved over legacy SMS
- Centralised district-level dashboard for cross-school data views
- Configurable workflow automation for routine administrative tasks

**Integration points**
- Open API (REST) for third-party integrations
- IMS OneRoster for edtech rostering
- Panorama Education MTSS/SEL data exchange

**Known gaps**
- SMS legacy platform still widely deployed; Qmlativ migration is ongoing and resource-intensive
- Smaller market share (7%) limits network effects vs PowerSchool
- Less mature analytics capability than PowerSchool Analytics or Infinite Campus Analytics natively

**Licence / IP notes**
- Proprietary commercial SaaS; Skyward is employee-owned (ESOP)

---

### FACTS SIS

**Core features**
- Student records, attendance, and grade management for private and faith-based schools
- Tuition management and fee collection integrated with SIS data
- Behaviour management: incident tracking and discipline workflow
- Parent communication: portal, messaging, and automated notifications
- Admissions management: prospective student pipeline and enrollment workflow

**Differentiating features**
- Strongest tuition/fee management integration of any SIS — critical for tuition-dependent private schools
- Unified platform spanning admissions, enrollment, academics, and financial management in one system
- Pre-configured for faith-based reporting requirements and academic calendar flexibility

**UX patterns**
- School-administrator-centric dashboard with quick access to financial and academic data
- Parent portal with tuition payment, grade, and communication features
- Mobile-accessible interface for administrators and parents

**Integration points**
- Integration with FACTS financial management suite (sister product)
- Blackbaud and other donation/development system connectors for faith-based schools
- Third-party edtech via CSV/API export

**Known gaps**
- Limited state reporting capability — designed for private schools not subject to state SLDS requirements
- Smaller analytics capability compared to district-scale SIS platforms
- Less suitable for large public school districts with complex scheduling and compliance needs

**Licence / IP notes**
- Proprietary commercial SaaS; owned by Nelnet Education Technology

---

### Alma

**Core features**
- Cloud-native SIS for K-12 public and private schools
- Gradebook with standards-based and traditional grading, configurable rubrics
- Attendance tracking and parent notification
- Scheduling with drag-and-drop visual builder
- Communication tools: messaging, announcements, and progress reports
- Open API for third-party edtech integration

**Differentiating features**
- Modern, intuitive UI widely cited in user reviews as easier to use than PowerSchool or Infinite Campus
- Free parent app with real-time grade, attendance, and behaviour notifications
- Competitive pricing positioning against PowerSchool — targets districts looking to switch

**UX patterns**
- Clean, card-based modern UI with minimal visual complexity
- Mobile app for teachers (grade entry), parents, and students
- Streamlined onboarding with migration tools for PowerSchool data imports

**Integration points**
- IMS OneRoster for LMS rostering
- Open REST API with published developer documentation
- Google Classroom and Microsoft Teams integration

**Known gaps**
- Smaller market footprint than PowerSchool or Infinite Campus; fewer pre-built state reporting extracts
- Special education module less mature than PowerSchool's
- Limited district-level analytics and data warehouse capability

**Licence / IP notes**
- Proprietary commercial SaaS

---

### Aeries SIS

**Core features**
- Student records, enrollment, attendance, and grade management
- California-specific state reporting (CALPADS submission, CBEDS, CAASPP pre-ID) built in
- Health records: immunisations, medications, allergies, and nurse visit logs
- Special education: IEP management and IDEA compliance reporting
- Parent/student portal and mobile app

**Differentiating features**
- Deepest California compliance reporting of any SIS vendor — CALPADS submission is native, not bolt-on
- Health records module with HIPAA-compliant student health data management
- Strong presence in large California districts (8% market share in districts >10K students)

**UX patterns**
- Traditional form-based administrative interface; less modern than Alma or Infinite Campus
- California-specific workflow guidance for state-mandated processes (immunisation compliance, CALPADS reporting)
- District-level dashboard for multi-school data views

**Integration points**
- CALPADS data submission directly from SIS
- IMS OneRoster for LMS rostering
- Ed-Fi API for state data interoperability

**Known gaps**
- Strong California focus limits applicability in other states without customisation
- UI is less modern than competitors; teacher gradebook experience is dated
- Limited national market presence outside California

**Licence / IP notes**
- Proprietary commercial SaaS; acquired by Tyler Technologies

---

### Fedena

**Core features**
- Student information management: profiles, enrollment, and document storage
- Attendance management with teacher-facing entry and parent notifications
- Examination and grade management with configurable grading schemes
- Fee management: fee structure configuration, collection, and receipt generation
- HR and payroll module for staff management
- Plugin architecture for extending core functionality

**Differentiating features**
- GPL-3.0 open-source licence — fully auditable and self-hostable without licence fees
- Plugin marketplace with 50+ community and commercial extensions
- Multi-language support (30+ languages) and multi-currency for international deployments

**UX patterns**
- Web-based interface designed for school administrator workflows
- Role-based access for administrators, teachers, students, and parents
- Dashboard widgets configurable by role

**Integration points**
- REST API for custom integrations
- Plugin API for extending core modules
- CSV import/export for data migration and reporting

**Known gaps**
- US state reporting (CALPADS, PEIMS, SLDS) not supported — primarily international use cases
- FERPA and IDEA compliance requires additional customisation for US deployments
- Community edition has slower security update cycles than enterprise vendors
- Limited analytics capability compared to commercial SIS platforms

**Licence / IP notes**
- Core platform: GPL-3.0 — modifications that are distributed must be open-sourced under GPL-3.0
- Commercial "Pro" version with proprietary plugins available from Foradian Technologies

---

### openSIS (OS4Ed)

**Core features**
- Student information management: enrollment, demographics, and document management
- Attendance management with configurable absence types and notifications
- Grade reporting with traditional and standards-based grading options
- Behaviour management: incident recording and discipline tracking
- Staff and fee management modules

**Differentiating features**
- GPL-2.0 open-source with a completely self-hostable deployment option
- Community edition entirely free — lowest total cost of ownership for schools with IT resources
- Active international user community; widely deployed in developing-world school systems

**UX patterns**
- Browser-based admin interface; functional but not visually modern
- Simple role-based access with separate student, parent, and teacher views
- Wizard-based school setup for initial configuration

**Integration points**
- REST API for custom integrations
- CSV data export for reporting
- Plugin architecture for community extensions

**Known gaps**
- No native US state reporting extracts
- Limited IDEA / special education functionality
- UI modernisation lags significantly behind commercial competitors
- Community support only; paid support contracts available through OS4Ed

**Licence / IP notes**
- GPL-2.0 — derivative works distributed to third parties must be released under GPL-2.0

---

### Classe365

**Core features**
- Cloud SIS used by 6,000+ institutions in 130+ countries
- Student lifecycle management: admissions, enrollment, academics, and alumni
- Attendance, grade reporting, and assessment management
- Integrated LMS with course content delivery
- Multi-campus management with centralised administration and school-level autonomy
- Fee management with multi-currency support

**Differentiating features**
- Strongest international and multi-campus capability of reviewed SIS platforms
- Built-in LMS eliminates the need for a separate learning management system for basic course delivery
- Multi-language UI and multi-currency fee management for global school networks

**UX patterns**
- Modern responsive web UI accessible on all devices
- Centralised admin portal for multi-campus oversight
- Student self-service portal for course registration, fee payment, and record access

**Integration points**
- REST API for third-party integrations
- Zoom and Google Meet integration for virtual classes
- Payment gateway integrations (Stripe, PayPal, others) for fee collection

**Known gaps**
- US-specific compliance (FERPA, IDEA, state reporting) is less mature than US-native SIS vendors
- Analytics capability is basic compared to PowerSchool Analytics or Infinite Campus Analytics
- Less suited to large US public district deployments with complex scheduling requirements

**Licence / IP notes**
- Proprietary commercial SaaS; tiered per-student annual pricing

---

## Cross-Cutting Feature Themes

### Table-Stakes Features
- Student demographic records management with configurable custom fields
- Attendance tracking (daily and period) with automated parent notification
- Gradebook supporting both traditional (A-F) and standards-based grading
- Report card and transcript generation with configurable templates
- Parent and student self-service portal (web + mobile) for real-time visibility
- Role-based access control for administrators, teachers, counsellors, parents, and students
- FERPA-compliant data governance with audit logging and consent management
- Data import/export for migration and third-party integrations

### Differentiating Features
- State-specific compliance reporting (CALPADS, PEIMS, Ed-Fi SLDS) — Aeries leads for California; PowerSchool leads nationally
- Integrated district ERP (finance + HR + SIS in one platform) — only Skyward offers this natively
- Tuition and fee management integrated with academic records — FACTS leads for private schools
- AI-powered early-warning / MTSS tracking — Skyward-Panorama partnership and Infinite Campus lead
- IEP and special education workflow management with IDEA compliance — PowerSchool most mature
- Modern UI and ease-of-use — Alma and Classe365 lead; incumbents lag
- Probabilistic data integrity monitoring for duplicate enrollments and missing mandatory fields — underserved across all reviewed tools

### Underserved Areas / Opportunities
- AI-powered master schedule optimisation that accounts for teacher preferences, room constraints, IEP requirements, and equity goals simultaneously
- Automated IEP compliance monitoring with proactive deadline alerts for case managers
- Intelligent parent communication drafting in the family's preferred language triggered by attendance or grade events
- Predictive early-warning models that flag dropout risk months before traditional grade/attendance thresholds trigger
- Real-time data quality anomaly detection (duplicate enrollments, implausible grade distributions) across live SIS data
- Multi-language, GDPR-compliant SIS for international school networks — Classe365 addresses this but leaves analytics and compliance gaps

### AI-Augmentation Candidates
- Predictive multi-factor dropout and chronic absenteeism risk modelling well ahead of threshold-based alerts
- AI-assisted master schedule generation with equity constraints and conflict minimisation
- Automated IEP deadline and service delivery compliance monitoring
- Intelligent parent communications: context-aware, multilingual drafts triggered by SIS events
- Data quality anomaly detection: flagging implausible entries, duplicate records, and missing mandatory fields in real time

---

## Legal & IP Summary

- **GPL-3.0 (Fedena):** Any modifications distributed to third parties must be released under GPL-3.0; self-hosted internal deployments may keep modifications private; commercial plugins available under separate licence
- **GPL-2.0 (openSIS):** Stricter than GPL-3.0; no "GPL-2.0 or later" provision; modifications must be distributed under GPL-2.0; not compatible with Apache-2.0 code mixing
- **FERPA (20 U.S.C. § 1232g):** Any platform storing US K-12 student education records must operate under FERPA as either the school official or as a vendor with a signed data processing agreement; consent requirements must be strictly observed
- **COPPA (2025 amendments):** Strengthened opt-in consent, data minimisation, and retention limits for platforms collecting data from users under 13; SIS vendors must implement verifiable parental consent workflows
- **IDEA:** IEP data in an SIS is subject to both FERPA and IDEA; access must be strictly limited to authorised personnel involved in the child's education
- **GDPR:** European school deployments require data processing agreements, data residency in approved jurisdictions, and right-to-erasure workflows — US-native SIS platforms often lack adequate GDPR tooling
- **Data breach risk:** PowerSchool's January 2025 breach affecting millions of student records underscores the reputational and regulatory exposure of centralised SIS platforms; new platforms must invest in security architecture before launch

---

## Recommended Feature Scope

**Must-have (MVP)**:
- Student demographic records with configurable custom fields and document storage
- Attendance tracking (daily and period) with automated parent/guardian notification
- Traditional and standards-based gradebook with report card and transcript generation
- Parent and student self-service portal (web-responsive + mobile app)
- FERPA-compliant data governance: audit logging, role-based access, and data processing agreement workflow
- CSV and API-based data import for migration from incumbent SIS platforms

**Should-have (v1.1)**:
- Master schedule builder with conflict detection and teacher assignment
- IMS OneRoster 1.2 and Ed-Fi API for LMS rostering and state SLDS submission
- Special education module: IEP tracking, service logging, and IDEA-compliance deadline alerts
- AI-powered early-warning dashboard: multi-factor absenteeism and dropout risk scores with teacher alerts
- Multilingual parent portal with automated communication translation

**Nice-to-have (backlog)**:
- AI-assisted master schedule generation with equity constraints and room optimisation
- Real-time data quality anomaly detection across student records
- Integrated fee and tuition management for private school deployments
- GDPR-compliant data residency configuration for international school network deployments
- Behaviour and discipline incident tracking with MTSS intervention workflow
