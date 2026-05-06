# Standards & API Reference

> Project: School Information System · Generated: 2026-05-06

## Industry Standards & Specifications

### ISO Standards

**ISO 21001:2025 — Educational Organizations Management Systems (EOMS)**
- URL: https://www.iso.org/standard/21001
- The international standard for managing educational institutions. The 2025 revision extends the 2018 edition by embedding digital learning metrics, AI-ethics requirements, and measurable performance indicators tied directly to learner outcomes. Any SIS serving institutions seeking ISO 21001 certification must support the data collection and reporting this standard requires.

**ISO 8000-1:2022 — Data Quality: Overview**
- URL: https://www.iso.org/standard/81745.html
- Defines the framework for data quality across all sectors. Directly relevant to SIS master data (student demographics, enrolment records, assessment results) that must be portable, accurate, and interoperable across systems and jurisdictions.

**ISO 8000-61:2016 — Data Quality Management: Process Reference Model**
- URL: https://www.iso.org/standard/63086.html
- Provides the process model for managing data quality over a data lifecycle — creation, validation, exchange, and retirement. Applicable to SIS record management and data migration between platforms.

---

### W3C & IETF Standards

**RFC 6749 — OAuth 2.0 Authorization Framework**
- URL: https://datatracker.ietf.org/doc/html/rfc6749
- The de-facto protocol for delegated API access. All major SIS and edtech APIs (Ed-Fi, OneRoster, Canvas, Clever, Wonde, Google Classroom, Microsoft SDS) use OAuth 2.0 for authentication. A SIS must implement OAuth 2.0 as both a client (consuming third-party APIs) and a server (exposing its own API).

**RFC 7519 — JSON Web Tokens (JWT)**
- URL: https://datatracker.ietf.org/doc/html/rfc7519
- The token format used in OAuth 2.0 / OpenID Connect flows across the education ecosystem. LTI 1.3 mandates JWTs for tool launch messages.

**RFC 7231 — HTTP/1.1 Semantics and Content**
- URL: https://datatracker.ietf.org/doc/html/rfc7231
- Foundational HTTP specification governing all REST API interactions between SIS platforms and third-party tools.

**OpenID Connect Core 1.0**
- URL: https://openid.net/specs/openid-connect-core-1_0.html
- Identity layer built on OAuth 2.0 widely adopted for Single Sign-On in education. Used by Clever, ClassLink, and district identity providers (Google, Microsoft) to authenticate students and staff into SIS portals and connected edtech tools.

**W3C CSV on the Web (CSVW)**
- URL: https://www.w3.org/TR/tabular-data-primer/
- W3C standard for adding machine-readable metadata to CSV files, enabling structured export/import of SIS data. Relevant for SIS bulk data exchange in CSV format with LMSs and government reporting portals.

**Schema.org — EducationalOrganization**
- URL: https://schema.org/EducationalOrganization
- Provides structured vocabulary for marking up school, course, and educational event data. Relevant for SIS public-facing pages and APIs that expose course catalogues or institution directories.

---

### Data Model & API Specifications

**Ed-Fi Data Standard v6.0 (ODS/API v7.3.x)**
- URL: https://docs.ed-fi.org/reference/data-exchange/data-standard/
- The most widely adopted open K-12 data interchange standard in the US, maintained by the Ed-Fi Alliance. The Unifying Data Model (UDM) covers students, staff, courses, sections, enrolments, assessments, and attendance. Ed-Fi ODS/API v7.3.1 is targeted for the 2026-27 school year. REST-based, JSON messages. State education agencies and large districts commonly mandate Ed-Fi compatibility for SIS vendors.
- ODS/API platform docs: https://docs.ed-fi.org/reference/ods-api-platform/

**IMS OneRoster v1.2**
- URL: https://www.imsglobal.org/spec/oneroster/v1p2
- The dominant standard for exchanging class rosters, enrollments, and gradebook data between SIS and LMS/edtech tools. OneRoster 1.2 reorganises the 1.1 specification into three discrete service models: Rostering, Gradebook, and Resources. Supports both CSV bulk transfer and REST API. Mandates OAuth 2.0 (client credentials grant) for all REST implementations. 1EdTech Consortium certifies product compliance.
- Implementation guide: https://www.imsglobal.org/spec/oneroster/v1p2/impl

**SIF (Schools Interoperability Framework) / A4L**
- URL: https://data.a4l.org/sif-specifications/
- XML and REST/JSON-based open specification for K-12 data interoperability, maintained by the Access 4 Learning (A4L) Community. Widely used in the US, UK, Australia, New Zealand, and Canada. Covers a broader data model than OneRoster (HR, finance, timetabling, special needs) in addition to student records. SIF Infrastructure Specification v3.5 governs messaging and transport.
- Infrastructure spec: http://specification.sifassociation.org/Implementation/Infrastructure/3.5/

**CEDS — Common Education Data Standards**
- URL: https://ceds.ed.gov/
- NCES-maintained voluntary US national vocabulary of education data elements, now covering 1,710+ elements across early learning, K-12, postsecondary, and workforce. The Ed-Fi UDM is CEDS-aligned. CEDS provides the canonical element definitions that underpin state and federal reporting, making it the authoritative reference for SIS data dictionary design.

**IMS LTI (Learning Tools Interoperability) 1.3 / LTI Advantage**
- URL: https://www.1edtech.org/standards/lti
- Governs how external learning tools (assignments, assessments, content players) launch from and exchange data with an LMS or SIS. LTI 1.3 uses OAuth 2.0 + OpenID Connect + JWTs for security. LTI Advantage adds three services: Names and Role Provisioning Services (NRPS 2.0), Deep Linking 2.0, and Assignment and Grade Services. Any SIS with an embedded LMS or content library should support LTI 1.3.

**xAPI (Experience API) v1.0 / Tin Can API**
- URL: https://xapi.com/overview/
- ADL-maintained specification for recording learning activity data (statements in subject-verb-object format) to a Learning Record Store (LRS). Enables SIS systems to consume learning analytics from diverse sources. Less universal than SCORM but increasingly important for AI-driven personalisation and competency-based tracking.

**SCORM (Sharable Content Object Reference Model) 1.2 / 2004**
- URL: https://www.adlnet.gov/scorm/
- ADL/DoD-origin specification for eLearning content packaging and LMS communication. SCORM 1.2 remains the most widely deployed version. If a SIS includes an LMS component or content library, SCORM compliance is effectively a table-stakes requirement.

**OpenAPI 3.x**
- URL: https://spec.openapis.org/oas/v3.1.0
- The machine-readable REST API description format. Canvas, Ed-Fi ODS/API, and Edlink all publish OpenAPI specifications. A SIS exposing a REST API should provide an OpenAPI 3.x document for interoperability, SDK generation, and developer tooling.

---

### Security & Authentication Standards

**FERPA — Family Educational Rights and Privacy Act (20 U.S.C. § 1232g)**
- URL: https://studentprivacy.ed.gov/ferpa
- US federal law mandating protection of student education records. Applies to all institutions receiving federal funding. Controls what data a SIS may expose via API, to whom, and under what consent conditions. Non-compliance can result in loss of federal funding.

**COPPA — Children's Online Privacy Protection Act**
- URL: https://www.ftc.gov/legal-library/browse/rules/childrens-online-privacy-protection-rule-coppa
- Applies to any online service collecting personal data from children under 13. SIS systems and any connected edtech tools must obtain verifiable parental consent before collecting or sharing such data. 2025 amendments (effective mid-2025) strengthened opt-in requirements and mandated stricter data retention controls.

**UK GDPR / Data Protection Act 2018**
- URL: https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/
- Governs personal data processing by schools in the United Kingdom. Schools are the data controller for student records. Penalties up to £17.5 million or 4% of global turnover. SIS vendors supplying UK schools must support data minimisation, right-to-erasure workflows, and regional data residency.

**GDPR (EU) 2016/679**
- URL: https://gdpr.eu/
- The EU regulation governing personal data processing. Applicable to any SIS used by European schools. Requires explicit consent, data portability, and breach notification within 72 hours. Article 8 provides additional protections for children's data.

**IDEA — Individuals with Disabilities Education Act**
- URL: https://sites.ed.gov/idea/
- US federal law requiring tracking of Individualised Education Programmes (IEPs) for students with disabilities. Drives specific SIS data model and workflow requirements for special education case management. Compliance reporting to state agencies is mandatory.

**SAML 2.0 — Security Assertion Markup Language**
- URL: https://docs.oasis-open.org/security/saml/Post2.0/sstc-saml-tech-overview-2.0.html
- Used extensively in district identity federation (Shibboleth, Active Directory Federation Services) for SSO into SIS portals and connected applications. Most enterprise SIS deployments must support SAML 2.0 alongside OIDC.

---

### MCP Server Specifications

Model Context Protocol (MCP) does not yet have domain-specific profiles for K-12 school data. A SIS MCP server would expose tools aligned to the Ed-Fi and OneRoster data models (e.g., `get_student`, `list_classes`, `post_attendance`) over MCP transport. No published MCP specification for education data was found at time of research; this is an emerging opportunity.

---

## Similar Products — Developer Documentation & APIs

### Ed-Fi ODS/API
- **Description:** Open-source reference implementation of the Ed-Fi Data Standard; the backbone data exchange API for US state education agencies and districts.
- **API Documentation:** https://docs.ed-fi.org/reference/ods-api-platform/
- **SDKs/Libraries:** C# (official), Java community SDK; OpenAPI 3.x spec published
- **Developer Guide:** https://docs.ed-fi.org/getting-started/provider-playbook/
- **Standards:** Ed-Fi Data Standard v6.0, REST/JSON, OpenAPI 3.0
- **Authentication:** OAuth 2.0 (client credentials)

### PowerSchool SIS
- **Description:** Market-leading K-12 SIS in North America; manages student records, attendance, scheduling, grade reporting, and analytics.
- **API Documentation:** Requires PowerSource account login; portal at https://help.powerschool.com
- **SDKs/Libraries:** Community PHP package (github.com/grantholle/powerschool-api); no official SDK
- **Developer Guide:** https://sites.google.com/view/powerschool-api-developer-gui
- **Standards:** REST/JSON, OAuth 2.0 plugin-based, endpoints follow `/ws/v1/` pattern
- **Authentication:** OAuth 2.0 (plugin client ID + client secret)

### Infinite Campus
- **Description:** Second-ranked US K-12 SIS; covers enrollment, grades, attendance, scheduling, and parent portal; strong in large districts.
- **API Documentation:** https://content.infinitecampus.com/sis/latest/documentation/rest-documentation-client/
- **SDKs/Libraries:** None official; unofficial Java client on GitHub
- **Developer Guide:** https://ed.link/community/what-data-can-the-infinite-campus-api-access/
- **Standards:** OneRoster 1.1 and 1.2 (certified v2507), REST/JSON
- **Authentication:** OAuth 2.0; direct API access requires partnership agreement; OneRoster is the recommended open path

### Skyward Qmlativ
- **Description:** Next-generation cloud SIS/ERP for K-12 with real-time REST API and OneRoster support.
- **API Documentation:** https://partners.skyward.com/support/api-definition (Partner Portal, requires registration)
- **SDKs/Libraries:** SDK available via Partner Portal download
- **Developer Guide:** https://www.skyward.com/apioffer
- **Standards:** REST/JSON, OneRoster 1.1/1.2
- **Authentication:** OAuth 2.0 via Partner Portal credentials

### Clever (Rostering & SSO Platform)
- **Description:** Unified edtech integration platform connecting SIS data to thousands of learning applications via a single API; covers rostering, SSO, and LMS connections.
- **API Documentation:** https://dev.clever.com/docs/api-overview
- **SDKs/Libraries:** Official JavaScript, Python, Ruby, Java, and PHP SDKs listed on dev.clever.com
- **Developer Guide:** https://dev.clever.com/docs/getting-started
- **Standards:** REST/JSON, OAuth 2.0, OpenID Connect
- **Authentication:** OAuth 2.0 (Bearer Token); OpenID Connect for SSO

### ClassLink
- **Description:** Identity and rostering platform implementing OneRoster; widely deployed in US districts for SSO and data provisioning.
- **API Documentation:** https://developer.classlink.com/
- **SDKs/Libraries:** OAuth 1.0 and OAuth 2.0 proxy libraries documented on developer portal
- **Developer Guide:** https://developer.classlink.com/reference/accessing-data
- **Standards:** OneRoster 1.1/1.2, REST/JSON
- **Authentication:** OAuth 1.0 (direct) or OAuth 2.0 Proxy

### Wonde (UK/Global MIS Aggregator)
- **Description:** Aggregator API covering 35+ UK MIS platforms (SIMS, Arbor, Bromcom, iSAMS) via a single integration; also expanding internationally.
- **API Documentation:** https://docs.wonde.com/
- **SDKs/Libraries:** PHP, Python, Ruby, Node.js SDKs; links available from docs.wonde.com
- **Developer Guide:** https://www.wonde.com/developers/
- **Standards:** REST/JSON, regional data residency for UK GDPR compliance
- **Authentication:** API token (per school, approved by school admin)

### iSAMS (UK Independent Schools MIS)
- **Description:** MIS for UK independent and international schools; provides both a real-time REST API and a batch extraction API.
- **API Documentation:** https://www.isams.com/platform/integrations/ (Developer Portal)
- **SDKs/Libraries:** None published; REST and Batch API documented on portal
- **Developer Guide:** https://www.isams.com/company/press/new-developer-portal/
- **Standards:** REST/JSON (REST API), XML batch format (Batch API)
- **Authentication:** API key

### Canvas LMS (Instructure)
- **Description:** Leading cloud LMS used by K-12 and higher education; provides a comprehensive REST API and supports SIS ID linking and OneRoster.
- **API Documentation:** https://developerdocs.instructure.com/services/canvas
- **SDKs/Libraries:** OpenAPI 3.0 spec published; community SDKs for Python, Ruby, JavaScript
- **Developer Guide:** https://canvas.instructure.com/doc/api/
- **Standards:** REST/JSON, OpenAPI 3.0, OAuth 2.0, OneRoster 1.2 (as consumer), LTI 1.3
- **Authentication:** OAuth 2.0 (developer key)

### Google Classroom API
- **Description:** Google's classroom management layer within Google Workspace for Education; supports roster sync from SIS via OneRoster 1.2.
- **API Documentation:** https://developers.google.com/workspace/classroom/reference/rest
- **SDKs/Libraries:** Official Google client libraries for Python, Java, Node.js, Go, .NET, PHP, Ruby
- **Developer Guide:** https://developers.google.com/classroom
- **Standards:** REST/JSON, OpenAPI 3.0, OAuth 2.0, OneRoster 1.2 (as consumer)
- **Authentication:** OAuth 2.0 (Google Identity)

### Microsoft School Data Sync (SDS)
- **Description:** Free Microsoft 365 service that reads school and roster data from SIS and provisions Microsoft Teams classes, user accounts, and Intune devices.
- **API Documentation:** https://learn.microsoft.com/en-us/schooldatasync/
- **SDKs/Libraries:** Microsoft Graph SDK (all major languages); industryData Graph API
- **Developer Guide:** https://learn.microsoft.com/en-us/schooldatasync/connect-data
- **Standards:** REST/JSON, OneRoster 1.1 (API import), Microsoft Graph / industryData schema, CSV formats
- **Authentication:** OAuth 2.0 (Microsoft Entra ID / Azure AD)

### Edlink (Unified Education API)
- **Description:** Middleware platform that normalises data from 50+ LMS, SIS, and identity systems into a single unified API for edtech developers.
- **API Documentation:** https://ed.link/docs/api/v2.0/overview
- **SDKs/Libraries:** JavaScript/TypeScript SDK; REST/JSON with OpenAPI spec
- **Developer Guide:** https://ed.link/docs/guides/v2.0/overview
- **Standards:** REST/JSON, OAuth 2.0, normalised Edlink data model mapped from OneRoster/Ed-Fi/SIF sources
- **Authentication:** OAuth 2.0 (integration token or user token)

---

## Notes

**Fragmentation by Region**: The US market centres on Ed-Fi, OneRoster, and CEDS as the interoperability layer. The UK market relies on SIF (via A4L) and MIS-specific APIs (SIMS, Arbor, Bromcom, iSAMS) with aggregators like Wonde bridging the gap. Australia and New Zealand follow SIF AU/NZ profiles. Any SIS targeting an international audience must handle multiple regional standards.

**API Maturity Varies Widely**: Mature platforms (Canvas, PowerSchool) publish OpenAPI specs and have official SDKs. Legacy SIS vendors (Infinite Campus, Skyward) often gate direct API access behind partnership agreements and recommend OneRoster as the open integration path. This creates an opportunity for aggregators (Clever, ClassLink, Edlink, Wonde) to abstract the complexity.

**Emerging MCP Opportunity**: No MCP server specification currently exists for K-12 education data. An AI-native SIS could pioneer an MCP server exposing Ed-Fi / OneRoster-aligned tools, enabling LLM-powered administrative assistants to query attendance, grades, and schedules via natural language — a meaningful differentiator in the current landscape.

**Privacy Compliance Complexity**: A SIS must simultaneously comply with FERPA (US), COPPA (US, under-13), GDPR (EU), UK GDPR, IDEA (US special education), state-level laws (e.g., California Student Privacy laws), and potentially PIPEDA (Canada). This multi-jurisdictional compliance surface is a significant barrier to entry and an area where AI-assisted compliance monitoring could provide value.
