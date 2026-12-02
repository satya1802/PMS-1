# Product Requirements

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Summary

### TECH-STACK · approved · source: requirements:technology stack

Product owner approved an exact technology stack for PMS-1: FastAPI backend, AWS cloud, PostgreSQL 16 database, React 19 frontend. Design must use exactly these, no substitutions.

- Backend: FastAPI 0.115 -- chosen for clear, typed request handling and built-in validation, which makes role-based access rules and audit hooks easy to write correctly and review at the expected modest scale.
- Cloud: AWS -- chosen because staff span multiple regions under GDPR; AWS offers EU data-residency regions plus mature encryption, backup and access-logging controls, and runs managed PostgreSQL (RDS) and object storage so a small team can meet the compliance baseline without building that infrastructure by hand.
- Database: PostgreSQL 16 -- chosen because employee records, departments and the reporting hierarchy are naturally relational and the manager-sees-their-team rule is a hierarchy query Postgres handles well; also supports the GDPR baseline (encryption at rest, transactional integrity for the audit trail, reliable per-person export/delete). A few thousand records fits comfortably.
- Frontend: React 19 -- chosen because the product is a responsive, form-heavy, role-aware web app (HR admin forms, manager team browsing, employee self-service edits); React's ecosystem offers ready-made components for tables, org-chart views and accessible forms, with no hard deadline pressure.

### SERVICES · approved · source: requirements:services

Two runtime services were approved: an SMTP email service and Amazon S3 file storage, each with required environment variables.

- Email: SMTP server (SaaS, env vars SMTP_HOST, SMTP_PORT, SMTP_USER, SMTP_PASSWORD) -- used for account setup, password resets and change notifications; routed through the company's own mail server since this is an internal single-organisation tool.
- File storage: Amazon S3 (SaaS, env vars AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_REGION, S3_BUCKET) -- used for employee profile photos and GDPR data-export downloadable files; provides encrypted, durable storage and keeps large files out of the database.
- Required API keys/env vars overall: AWS_ACCESS_KEY_ID, AWS_REGION, AWS_SECRET_ACCESS_KEY, S3_BUCKET, SMTP_HOST, SMTP_PASSWORD, SMTP_PORT, SMTP_USER.

**Related:** FEAT-GDPR, FEAT-SIGNIN

### SCOPE · approved · source: requirements:scope

Scope for v1 is lightweight: employee record management, directory, org structure, HR admin login/dashboard and basic documentation. Leave/performance/onboarding management, SSO, bulk import and payroll sync are explicitly excluded.

In scope: Employee record creation and editing; Profile, role, department and contact detail fields; Company employee directory with search and browse; Org structure and reporting-line setup; Manual entry of new employees; HR admin login; HR admin dashboard overview; Basic product documentation; Email-and-password sign-in.

Out of scope (not designed or built in this version): Time off / leave management, performance management, and onboarding / offboarding; SSO login, CSV/spreadsheet bulk import, and payroll/HRIS synchronisation.

**Related:** FEAT-SIGNIN, FEAT-EMPLOYEE-RECORDS, FEAT-DIRECTORY, FEAT-HR-DASHBOARD, FEAT-HELP-DOCS

### FEAT-SIGNIN · approved · source: requirements:Sign-in & accounts

Covers how HR admins, managers and employees authenticate, end their sessions, and have their access scoped by role.

- Email-and-password sign-in: registered users sign in with email and password and are routed to the view matching their role; mismatched details are refused.
- Sign out and session expiry: a user can sign out to end their session; sessions also expire after a period of inactivity; in both cases re-authentication is required to reach protected pages.
- Role-based access control: HR admins have full access, managers see their own team, employees see the directory and their own profile; actions outside a user's role are hidden and refused.

**Related:** NFR-001, NFR-002, NFR-003, NFR-005

### FEAT-EMPLOYEE-RECORDS · approved · source: requirements:Employee records

Covers HR admin management of employee records: creation, editing, profile/role/department/contact fields, deactivation, reporting-line assignment, and viewing the org structure.

- Create an employee record: HR admin enters profile, role, department and contact details manually; required fields and valid email format must be satisfied before the record saves and appears in the directory.
- Edit an employee record: HR admin can change any field; updated values are stored and shown; values failing validation (e.g. malformed email) are rejected with guidance on what to fix.
- Profile, role, department and contact fields: each record holds profile, job role, department and contact details maintained by HR admin; assigning a role and department lists the employee under them in the directory.
- Deactivate an employee record: HR admin can deactivate a departing employee so they can no longer sign in, while the record is retained; inactive employees are shown distinctly from active staff in the directory.
- Assign reporting line: HR admin sets each employee's manager to build the hierarchy; assignments that would make someone their own manager or create a reporting loop are rejected with an explanation.
- View organisation structure: HR admin views employees arranged by reporting relationships; employees with no assigned manager appear as unassigned rather than being hidden.

**Related:** FEAT-DIRECTORY, NFR-007, NFR-009

### FEAT-DIRECTORY · approved · source: requirements:Employee directory

Covers the company-wide employee directory available to all signed-in users, including browsing, search and filter at scale.

- Browse the employee directory: any signed-in user browses a list of active employees showing name, role, department and directory-level contact details; the list is paginated or scrollable to stay usable at scale.
- Search and filter the directory: users search by name and filter by role or department to find a specific person or team; a clear empty-state message is shown when nothing matches.

**Related:** NFR-008, NFR-009, NFR-005

### FEAT-MY-PROFILE · approved · source: requirements:My profile

Covers the limited self-service editing an employee can perform on their own profile.

- Update own contact details: an employee edits a limited set of their own fields, such as phone number; the change is stored and shown on their profile and in the directory; role, department and reporting line remain read-only.

**Related:** FEAT-DIRECTORY, NFR-005

### FEAT-MANAGER-TEAM · approved · source: requirements:Manager team view

Covers the manager-facing view of their own reporting line, distinct from the general directory.

- View my team: a manager views full records of employees in their reporting line; employees outside that line appear only at directory level; the manager cannot change role, department or reporting line.

**Related:** FEAT-EMPLOYEE-RECORDS, NFR-005

### FEAT-HR-DASHBOARD · approved · source: requirements:HR dashboard

Covers the HR admin landing dashboard shown on sign-in, giving a workforce summary and quick links, restricted to HR admins only.

- HR admin dashboard overview: on sign-in an HR admin sees a workforce summary such as total active employees and counts by department, with quick links to create and manage records; the dashboard is not shown to managers or employees.

**Related:** FEAT-EMPLOYEE-RECORDS

### FEAT-GDPR · approved · source: requirements:Data & GDPR

Covers the audit trail of record changes and the GDPR data-subject rights of export and deletion, restricted to HR admins.

- Audit trail of record changes: every creation, edit or deletion of an employee record is recorded with who made the change, what changed and when; only HR admins can view a record's audit trail.
- Export an individual's data: an HR admin can export all personal data held about an individual as a downloadable file to satisfy a data-subject access request; unavailable to other roles.
- Delete an individual's data: an HR admin can delete an individual's personal data from the active system after explicit confirmation so it cannot happen by accident; the deletion itself is recorded in the audit trail with who performed it and when.

**Related:** NFR-006, NFR-007, NFR-004

### FEAT-HELP-DOCS · approved · source: requirements:Help & documentation

Covers the in-app basic documentation available to signed-in users for the features relevant to their role.

- Product documentation: signed-in users can open basic documentation covering sign-in, using the directory, and the record and self-service actions relevant to their role; it describes only features in this version and does not promise deferred features.

**Related:** FEAT-SIGNIN, FEAT-DIRECTORY

### NFR-001 · approved · source: requirements:NFR-001

Security requirement: user passwords must never be stored in plain text.

When a stored credential is inspected it is held only as a secure hash; passwords are never held in plain text. Category: security.

**Related:** FEAT-SIGNIN

### NFR-002 · approved · source: requirements:NFR-002

Security requirement: sign-in failures must show a generic error that does not reveal which part of the credentials was wrong.

When sign-in details do not match an active account, the user sees a generic error that does not reveal whether the email address or the password was wrong, preventing account probing. Category: security.

**Related:** FEAT-SIGNIN

### NFR-003 · approved · source: requirements:NFR-003

Security requirement: sessions must end on sign-out, inactivity timeout, or account deactivation, each requiring re-authentication.

A session ends when the user signs out, when it has been inactive beyond the configured lifetime, or when an HR admin deactivates the account; in each case the user must sign in again to reach any protected page. Category: security.

**Related:** FEAT-SIGNIN, FEAT-EMPLOYEE-RECORDS

### NFR-004 · approved · source: requirements:NFR-004

Security requirement: personal HR data must be encrypted both in transit and at rest.

Personal HR data is encrypted while travelling between the browser and the service and encrypted when written to persistent storage. Category: security.

**Related:** FEAT-GDPR

### NFR-005 · approved · source: requirements:NFR-005

Privacy requirement: data visibility must be strictly limited by role.

Each person sees only what their role permits: HR admins see all records, a manager sees full detail only for employees in their own reporting line, and an employee sees their own profile plus directory-level information about others. Category: privacy.

**Related:** FEAT-SIGNIN, FEAT-DIRECTORY, FEAT-MY-PROFILE, FEAT-MANAGER-TEAM

### NFR-006 · approved · source: requirements:NFR-006

Compliance requirement: personal HR data must be handled to a GDPR-level baseline and hosted in an EU data-residency region, with export/delete on request.

Because staff span multiple regions, all personal HR data is handled to a GDPR-level baseline and held in an EU data-residency region, with the ability to export and delete an individual's data on request. Category: compliance.

**Related:** FEAT-GDPR

### NFR-007 · approved · source: requirements:NFR-007

Compliance requirement: deactivated employee records must be retained, not deleted, until a deletion request is made.

When an employee leaves, their record is deactivated so they can no longer sign in but is retained rather than deleted, so the organisation keeps it for compliance until a deletion request is made. Category: compliance.

**Related:** FEAT-EMPLOYEE-RECORDS, FEAT-GDPR

### NFR-008 · approved · source: requirements:NFR-008

Scalability requirement: the directory must remain usable with up to a few thousand employee records.

The directory stays usable at the expected scale by paginating or scrolling results and supporting search and filter, even with up to a few thousand employee records. Target: up to a few thousand employee records. Category: scalability.

**Related:** FEAT-DIRECTORY

### NFR-009 · approved · source: requirements:NFR-009

Usability requirement: validation failures and empty search/filter results must give clear, actionable feedback.

When input fails validation the user is told which fields to correct and the change is not saved; when a search or filter matches no one the user sees a clear empty-state message rather than a blank screen. Category: usability.

**Related:** FEAT-EMPLOYEE-RECORDS, FEAT-DIRECTORY

### NFR-010 · approved · source: requirements:NFR-010

Compatibility requirement: the product must be delivered as a responsive web application usable across common screen sizes.

The product is delivered as a responsive web application so HR admins, managers and employees can use it across common screen sizes. Category: compatibility.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start summary -->
**Requirements version:** v1  
**Delivery scope:** lightweight  
**Approved:** 2026-12-02

**Capabilities in scope:** Employee record creation and editing, Profile, role, department and contact detail fields, Company employee directory with search and browse, Org structure and reporting-line setup, Manual entry of new employees, HR admin login, HR admin dashboard overview, Basic product documentation, Email-and-password sign-in

**Approved technology stack:**

| Layer | Choice | Rationale |
|---|---|---|
| backend | FastAPI | The core work here is enforcing who can see and change what (HR vs manager vs employee), recording an audit trail of every record change, and producing per-person data exports and deletions for GDPR. FastAPI gives you clear, typed request handling and built-in data validation, which makes those access rules and audit hooks easy to write correctly and to review, at the modest scale you expect. |
| cloud | AWS | Because staff span multiple regions under GDPR, you benefit from a provider with EU data-residency regions and mature encryption, backup and access-logging controls, which supports your at-rest encryption and audit commitments. AWS also runs PostgreSQL (RDS) and object storage as managed services, so a small team can meet the compliance baseline without hand-building that infrastructure. |
| database | PostgreSQL | Employee records, departments and a reporting hierarchy are naturally relational, and the manager-can-see-their-team rule is a hierarchy query PostgreSQL does well. It also supports your GDPR baseline directly: encryption at rest, strong transactional integrity for the audit trail, and reliable export/delete of a single person's rows. A few thousand records sits comfortably within it. |
| frontend | React | Your product is a responsive web app where HR admins fill in detailed employee forms, managers browse their team, and employees update a few of their own fields. React handles exactly this kind of form-heavy, role-aware interface well, and its large ecosystem means ready-made components for tables, org-chart views and accessible forms, which keeps the build predictable with no hard deadline pressure. |
<!-- sdlc:auto:end summary -->

<!-- sdlc:auto:start epics -->
## EPIC-001: Authentication and Role-Based Access Control

Email-and-password sign-in for HR admins, managers and employees, with role-based access control determining what each role can see and do. Sessions are secured as verifiable outcomes rather than prescribed mechanisms. Single-tenant: one organisation only.

### US-001: Email-and-password sign-in

**Priority:** critical

> As a registered user (HR admin, manager or employee), I want to sign in with my email address and password, so that I can access the HR application securely.

| ID | Given | When | Then |
|---|---|---|---|
| AC-001 | I am a registered user on the sign-in page | I enter my correct email address and password and submit | I am signed in and taken to the view appropriate to my role |
| AC-002 | I am on the sign-in page | I enter an email or password that does not match an active account | I am not signed in and I see a generic error that does not reveal whether the email or the password was wrong |
| AC-003 | a user password is stored by the system | the stored credential is inspected | the password is held only as a secure hash and never in plain text |

### US-002: Session expiry and sign-out

**Priority:** high

> As a signed-in user, I want my session to expire after inactivity and to be able to sign out, so that my access cannot be used by someone else on a shared or unattended device.

| ID | Given | When | Then |
|---|---|---|---|
| AC-004 | I am signed in | I choose to sign out | my session ends and I must sign in again to access any protected page |
| AC-005 | I am signed in and have been inactive beyond the configured session lifetime | I next make a request | my session has expired and I am required to sign in again |
| AC-006 | an HR admin deactivates my account | I next make a request on an existing session | my session no longer grants access and I am required to sign in again |

### US-003: Role-based access enforcement

**Priority:** critical

> As a HR admin, I want access to records and actions to be governed by each user's role, so that people can only see and change what their role permits.

| ID | Given | When | Then |
|---|---|---|---|
| AC-007 | I am signed in as an employee | I attempt to open an HR-only action such as editing another person's role or department | the action is not available to me and the request is refused |
| AC-008 | I am signed in as a manager | I attempt to view an employee who is not in my reporting line | I am limited to directory-level information and cannot see that person's manager-only details |
| AC-009 | I am signed in as an HR admin | I access employee records and administrative actions | I have full create, view and edit access across all employee records |

## EPIC-002: Employee Record Management

HR admins create and maintain employee records manually, including profile, role, department and contact detail fields. No bulk import, SSO provisioning or payroll/HRIS sync in this version.

### US-004: Create an employee record manually

**Priority:** critical

> As a HR admin, I want to create a new employee record by entering their details manually, so that new staff are represented in the system without external imports.

| ID | Given | When | Then |
|---|---|---|---|
| AC-010 | I am a signed-in HR admin on the create-employee form | I enter the required profile, role, department and contact details and save | a new employee record is created and appears in the directory |
| AC-011 | I am creating an employee record | I leave a required field blank or enter an invalid email format and try to save | the record is not saved and I see which fields need correcting |
| AC-012 | I am an HR admin | I view the create-employee form | there is no option for CSV/spreadsheet bulk import or payroll/HRIS sync, as these are out of scope for this version |

### US-005: Edit an employee record

**Priority:** critical

> As a HR admin, I want to edit any field on an existing employee record, so that employee information stays accurate as circumstances change.

| ID | Given | When | Then |
|---|---|---|---|
| AC-013 | I am a signed-in HR admin viewing an employee record | I change profile, role, department or contact fields and save | the updated values are stored and shown on the record |
| AC-014 | I edit an employee record | I enter a value that fails validation (for example an invalid email) | the change is rejected and I am told what to fix |

### US-006: Maintain profile, role, department and contact fields

**Priority:** high

> As a HR admin, I want employee records to hold profile, role, department and contact detail fields, so that the directory and reporting structure have the information they need.

| ID | Given | When | Then |
|---|---|---|---|
| AC-015 | I am viewing an employee record as an HR admin | the record is displayed | I can see and maintain the person's profile details, job role, department and contact details |
| AC-016 | I am an HR admin maintaining departments and roles | I assign a role and department to an employee | the employee is listed under that role and department in the directory |

### US-007: Deactivate an employee record

**Priority:** medium

> As a HR admin, I want to deactivate a departing employee's record, so that former staff no longer have access while their record is retained for compliance.

| ID | Given | When | Then |
|---|---|---|---|
| AC-017 | I am a signed-in HR admin viewing an active employee record | I deactivate the account | the employee can no longer sign in and is marked inactive in the directory |
| AC-018 | an employee record has been deactivated | I view the directory with default filters | inactive employees are distinguishable from active staff |

## EPIC-003: Organisation Structure and Reporting Line

HR admins define the organisation's reporting hierarchy. The reporting line determines which employees a given manager can view. Role, department and reporting line are HR-only (assumption surfaced).

### US-008: Set an employee's reporting line

**Priority:** high

> As a HR admin, I want to assign each employee a manager to build the reporting hierarchy, so that the org structure reflects who reports to whom.

| ID | Given | When | Then |
|---|---|---|---|
| AC-019 | I am a signed-in HR admin editing an employee record | I set another employee as that person's manager and save | the reporting relationship is stored and reflected in the org structure |
| AC-020 | I am assigning a manager | I try to set an assignment that would make an employee their own manager or create a direct reporting loop | the assignment is rejected and I am told why |
| AC-021 | I am a manager or an employee rather than an HR admin | I attempt to change a reporting line, role or department | the action is unavailable because these fields are HR-only (surfaced assumption: self-service editing is limited to contact details) |

### US-009: View the organisation structure

**Priority:** medium

> As a HR admin, I want to view the reporting hierarchy, so that I can understand and maintain the org structure.

| ID | Given | When | Then |
|---|---|---|---|
| AC-022 | reporting lines have been assigned | I open the org structure view as an HR admin | I see employees arranged by their reporting relationships |
| AC-023 | an employee has no assigned manager | I view the org structure | that employee appears as unassigned rather than being hidden |

## EPIC-004: Employee Directory

A company-wide employee directory that all signed-in users can browse and search, showing directory-level information appropriate to the viewer's role.

### US-010: Browse the employee directory

**Priority:** high

> As a signed-in user, I want to browse the company employee directory, so that I can find colleagues and their contact information.

| ID | Given | When | Then |
|---|---|---|---|
| AC-024 | I am a signed-in user | I open the directory | I see a list of active employees with their name, role, department and directory-level contact details |
| AC-025 | the organisation has up to a few thousand employee records | I browse the directory | results are paginated or scrollable so the list remains usable at that scale |

### US-011: Search and filter the directory

**Priority:** high

> As a signed-in user, I want to search and filter the directory by name, role or department, so that I can quickly locate a specific person or team.

| ID | Given | When | Then |
|---|---|---|---|
| AC-026 | I am viewing the directory | I enter a name in the search box | the directory shows only employees matching my search |
| AC-027 | I am viewing the directory | I filter by department or role | only employees in the selected department or role are shown |
| AC-028 | my search or filter matches no one | the results are returned | I see a clear empty-state message rather than a blank screen |

## EPIC-005: Employee Self-Service Profile

Employees sign in to view the directory and update a limited set of their own profile fields, primarily contact details. Role, department and reporting line remain HR-only (surfaced assumption).

### US-012: Employee updates own contact details

**Priority:** medium

> As a employee, I want to update my own limited profile fields such as contact details, so that my information stays current without needing HR for every change.

| ID | Given | When | Then |
|---|---|---|---|
| AC-029 | I am a signed-in employee on my own profile | I edit an allowed field such as my phone number and save | the change is stored and shown on my profile and in the directory |
| AC-030 | I am a signed-in employee viewing my own profile | I look for role, department or reporting-line fields | those fields are read-only because they are HR-only (surfaced assumption: employees edit only a limited set of their own fields) |
| AC-031 | I update an allowed field | I enter an invalid value such as a malformed email | the change is rejected and I am told what to correct |

## EPIC-006: Manager Team View

Managers can view the details of employees in their reporting line, as determined by the org hierarchy.

### US-013: Manager views their team

**Priority:** high

> As a manager, I want to view the details of the employees who report to me, so that I can access the information I need about my team.

| ID | Given | When | Then |
|---|---|---|---|
| AC-032 | I am a signed-in manager with direct reports | I open my team view | I see the employees in my reporting line with their records visible to me |
| AC-033 | I am a signed-in manager | I attempt to view an employee who is not in my reporting line | I only see the directory-level information available to any user, not manager-level detail |
| AC-034 | I am a manager viewing a team member's record | I try to change their role, department or reporting line | the action is unavailable because those fields are HR-only |

## EPIC-007: HR Admin Dashboard

An overview dashboard for HR admins summarising the workforce and giving quick access to core administrative actions.

### US-014: HR admin dashboard overview

**Priority:** medium

> As a HR admin, I want an overview dashboard when I sign in, so that I can see key workforce figures and jump to common tasks.

| ID | Given | When | Then |
|---|---|---|---|
| AC-035 | I am a signed-in HR admin | I open the dashboard | I see a summary such as total active employees and a count by department, plus links to create and manage records |
| AC-036 | I am on the dashboard | I select the action to add a new employee | I am taken to the create-employee form |
| AC-037 | I am a manager or employee rather than an HR admin | I sign in | the HR admin dashboard is not shown to me |

## EPIC-008: Data Protection and GDPR Baseline

GDPR-level data-handling baseline (surfaced assumption): role-based access control, an audit trail of record changes, the ability to export and delete an individual's data on request, and encryption of personal data at rest and in transit. Single-tenant internal tool with no payment or billing functionality.

### US-015: Audit trail of record changes

**Priority:** high

> As a HR admin, I want an audit trail recording changes to employee records, so that we can demonstrate accountability for personal-data changes.

| ID | Given | When | Then |
|---|---|---|---|
| AC-038 | an employee record field is created, edited or deleted | the change is saved | an audit entry is recorded capturing who made the change, what changed and when |
| AC-039 | I am a signed-in HR admin | I view the audit trail for an employee record | I can see the history of changes to that record |
| AC-040 | a user who is not an HR admin is signed in | they attempt to view the audit trail | access is refused |

### US-016: Export an individual's data on request

**Priority:** high

> As a HR admin, I want to export all personal data held about an individual, so that we can satisfy a data-subject access request.

| ID | Given | When | Then |
|---|---|---|---|
| AC-041 | I am a signed-in HR admin viewing an employee record | I request an export of that individual's data | the system produces a file containing the personal data held about that person |
| AC-042 | I am not an HR admin | I attempt to export another individual's data | the action is unavailable |

### US-017: Delete an individual's data on request

**Priority:** high

> As a HR admin, I want to delete an individual's personal data on request, so that we can honour a right-to-erasure request.

| ID | Given | When | Then |
|---|---|---|---|
| AC-043 | I am a signed-in HR admin viewing an employee record | I confirm deletion of that individual's data | the individual's personal data is removed from the active system |
| AC-044 | I initiate a data deletion | I am asked to confirm | the deletion only proceeds after explicit confirmation so it cannot happen accidentally |
| AC-045 | an individual's data has been deleted | the deletion completes | an audit entry records that the deletion occurred, who performed it and when |

### US-018: Encryption of personal data

**Priority:** high

> As a organisation handling staff data across regions, I want personal data encrypted in transit and at rest, so that HR data meets the GDPR-level baseline.

| ID | Given | When | Then |
|---|---|---|---|
| AC-046 | a user accesses the application over the network | data is transmitted between the browser and the service | the data is encrypted in transit |
| AC-047 | personal data is stored by the system | it is written to persistent storage | it is held encrypted at rest |

## EPIC-009: Product Documentation

Basic product documentation so HR admins, managers and employees can learn how to use the core capabilities of this version.

### US-019: Basic product documentation

**Priority:** low

> As a user of the HR application, I want basic documentation of the product's features, so that I can learn how to perform the tasks my role allows.

| ID | Given | When | Then |
|---|---|---|---|
| AC-048 | I am a signed-in user | I open the product documentation | I find guidance covering sign-in, using the directory, and the record and self-service actions relevant to my role |
| AC-049 | I am reading the documentation | I look for a capability | it describes only features in this version and does not promise deferred features such as leave, performance or onboarding |
<!-- sdlc:auto:end epics -->
