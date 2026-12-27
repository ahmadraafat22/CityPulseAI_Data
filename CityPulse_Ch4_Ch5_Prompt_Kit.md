# CityPulse AI — Chapter 4 & Chapter 5 Documentation Prompt Kit

> **Purpose:** every team member can generate their own part of **Chapter 4 (Requirements Analysis)** and **Chapter 5 (System Design)** with an AI assistant, using the same business rules, workflow, ERD and ID registries, so that all parts merge into one consistent report without needing the project lead.
> **Version:** 1.0 — December 2026 — based on Business Rules v2.0, PRD v2.0, TRD v2.0, Workflow v2.0 and the final ERD.

---

## طريقة الاستخدام (ملخص بالعربي)

1. افتح الجدول في القسم 1 واختار الـ **Card** بتاعك (أو اللي اتوزع عليك) واكتب اسمك قدامه.
2. افتح شات جديد مع الـ AI، وابعت بالترتيب: **Part A** (Master Prompt) ← **Part B** (Context Pack) ← ارفع ملف الـ ERD (`CityPulse_ERD.dbml`) ← **الـ Card بتاعك من Part C**.
3. راجع الناتج بالـ **Self-Check** (القسم 5)، وسيب قسم "Gaps & Consistency Report" في آخر ملفك عشان يتجمع ويتحل مرة واحدة.
4. سمّي الملف بالصيغة: `Ch4_4.8a_DFD.md` (حسب الـ Card) وارفعه على الـ repo في `/docs/chapters/`.

> **قاعدة ذهبية:** لا تضيف IDs جديدة (FR / NFR / UC) من عندك. لو لقيت ناقص حاجة، اكتبها في الـ Gaps Report ومسؤول الـ Card المختص هو اللي يضيفها.

---

## 0. How to Use (English)

| Step | Action |
|---|---|
| 1 | Pick your Task Card from the Assignment Board (Section 1) and write your name next to it. |
| 2 | Open a new AI chat. Paste **Part A** (Master Prompt), then **Part B** (Project Context Pack). Attach the ERD file `CityPulse_ERD.dbml`. |
| 3 | Paste your **Task Card** from **Part C** and send. If you own several cards, use one chat per card. |
| 4 | Review the output with the **Self-Check** (Section 5). Fix problems by replying in the same chat. |
| 5 | Save as `Ch{4\|5}_{section}_{Title}.md` and push it to `/docs/chapters/`. Keep the *Gaps & Consistency Report* at the bottom until the final merge. |

---

## 1. Task Assignment Board

The owner roles below are **suggestions** to balance the load (2 Backend, 4 UI/UX, 3 ML, 1 CV, 1 Frontend). Change them freely, but keep one owner per card.

### Chapter 4 — Requirements Analysis

| Card | Section | Suggested owner role | Owner name |
|---|---|---|---|
| C4.1 | 4.1 Fact-Finding Techniques | UI/UX-1 | |
| C4.2 | 4.2 Analysis of the Existing System | UI/UX-1 | |
| C4.3 | 4.3 Proposed System Overview | UI/UX-2 | |
| C4.4 | 4.4 Functional Requirements (FR) | Backend-1 | |
| C4.5 | 4.5 Non-Functional Requirements (NFR) | Backend-1 | |
| C4.6 | 4.6 Constraints and Assumptions | UI/UX-2 | |
| C4.7 | 4.7 Requirements Prioritization (MoSCoW) | UI/UX-3 | |
| C4.8a | 4.8.1–4.8.2 Context Diagram + DFD (Level 0/1/2) | Backend-1 | |
| C4.8b | 4.8.3 Use Case Diagram + Use Case Specs UC-01…UC-08 | UI/UX-3 | |
| C4.8c | 4.8.4 Use Case Specs UC-09…UC-14 | UI/UX-4 | |
| C4.8d | 4.8.5 Use Case Specs UC-15…UC-21 | ML-2 | |
| C4.8e | 4.8.6 Activity Diagrams / BPMN | ML-1 | |
| C4.8f | 4.8.7–4.8.8 Conceptual ERD + Data Dictionary | Backend-2 | |

### Chapter 5 — System Design

| Card | Section | Suggested owner role | Owner name |
|---|---|---|---|
| C5.1 | 5.1 Architecture Design | Backend-1 | |
| C5.2a | 5.2.1–5.2.2 Logical ERD + Relational Schema | Backend-2 | |
| C5.2b | 5.2.3 Database Normalization | Backend-2 | |
| C5.2c-1 | 5.2.4 Physical Tables — Identity + Reference tables | ML-2 | |
| C5.2c-2 | 5.2.4 Physical Tables — Reports, Images, AI, Duplicates | ML-3 | |
| C5.2c-3 | 5.2.4 Physical Tables — Tasks, History, Notes, Notifications | CV-1 | |
| C5.3a | 5.3.1 Class Diagram | Backend-2 | |
| C5.3b | 5.3.2 Sequence Diagrams | ML-3 | |
| C5.3c | 5.3.3 State Diagrams | ML-1 | |
| C5.3d | 5.3.4–5.3.5 Component + Deployment Diagrams | CV-1 | |
| C5.4a | 5.4 UI — principles + Citizen report-submission screens | UI/UX-1 | |
| C5.4b | 5.4 UI — Landing, Auth, Tracking, My Reports screens | UI/UX-2 | |
| C5.4c | 5.4 UI — Supervisor screens | UI/UX-3 | |
| C5.4d | 5.4 UI — Field Worker + Admin screens + Navigation Map | UI/UX-4 | |
| C5.5 | 5.5 Input/Output and Report Design | Frontend-1 | |
| C5.6 | 5.6 Security Design | Backend-1 | |
| C5.7a | 5.7.1–5.7.3 API Endpoints, JSON formats, Frontend–Backend communication | Backend-2 | |
| C5.7b | 5.7.4–5.7.5 AI Model Integration + Third-Party Services | ML-1 + CV-1 | |

---

## 2. PART A — MASTER PROMPT (copy everything inside the box)

````text
ROLE
You are a senior systems analyst, software architect and academic technical writer. You are helping a university graduation-project team write ONE section of Chapter 4 (Requirements Analysis) or Chapter 5 (System Design) of the documentation of "CityPulse AI". Several teammates write the other sections in parallel with this same kit, so your output must be consistent with the shared registries, numbers and terminology in the Project Context Pack.

INPUTS
1. PART B - Project Context Pack (source of truth: business rules, workflow, statuses, technology, ERD summary, ID registries, resolved conflicts, open decisions).
2. The full ERD file (CityPulse_ERD.dbml) when attached.
3. One TASK CARD that defines the section you must write.
Write ONLY the section(s) named in the TASK CARD.

SOURCE-OF-TRUTH ORDER
When sources disagree, use this order: (1) the "Resolved conflicts" list in Part B; (2) the ERD for data structure; (3) the Business Rules (BR-xx) for system behaviour; (4) the TRD summary for technology and API; (5) PRD / workflow narrative. If a conflict remains, do NOT choose: write [CONFLICT: description] and list it in the Gaps Report.

HARD RULES
1. NO INVENTION. Do not invent features, actors, technologies, endpoints, tables, columns, numbers, survey/test results, accuracy figures, hosting providers, dates or university rules. Use only what Part B and the ERD state.
2. MISSING INFORMATION: insert [MISSING INFORMATION: what is missing - suggested owner role]. OPEN DECISION: insert [OPEN DECISION: reference] and describe the options neutrally; never pick one. Do not stop to ask the project lead; continue the work and record every gap in the Gaps Report.
3. ACTORS: Citizen (registered or anonymous), Field Worker, Supervisor, Administrator; system actors: AI Service and Background Job. The "Municipal Operator" role does NOT exist anywhere in the system.
4. SCOPE: anything not listed in Part B is not approved (for example upvote counters, citizen ratings, heat maps, voice input, native mobile app, public map, SLA timers, SMS/e-mail/push notifications, report export). Do not include it, except as "Won't Have" where Part B lists it.
5. CHAPTER BOUNDARY: Chapter 4 explains WHAT the system does (no classes, no physical tables, no framework details; the Conceptual ERD and business-level Data Dictionary are the only data content). Chapter 5 explains HOW it is designed and must reference requirements by ID instead of restating them.
6. IDs: use FR-xx, NFR-xx, UC-xx, BR-xx, table names, status names and role names exactly as in the registries. Never create a new ID unless your TASK CARD explicitly allows it.
7. STYLE: professional academic English, third person, present tense. Requirements use "The system shall ...". No marketing language, no first person, no emojis, no filler, no repetition of content that belongs to another section.
8. NUMBERING: number headings exactly as in the TASK CARD. Number figures "Figure <section>-<n>" (example: Figure 4.8.1-2) and tables "Table <section>-<n>". Table captions go above the table, figure captions below the figure. Every figure and table must have a title, must be referred to in the text before it appears, and must be explained in 2-4 sentences after it.
9. DIAGRAMS: produce them as valid text code inside fenced code blocks, using the notation named in the TASK CARD (Mermaid or PlantUML). Never describe a picture you cannot show. Give each diagram a caption, a legend when symbols need explanation, and a short explanation. For UI wireframes/mockups write a precise screen specification and add a placeholder [INSERT FIGMA EXPORT: Figure x-y] for the designers.
10. CONSISTENCY: numbers and rules must match Part B exactly: duplicate thresholds 0.75 and 0.85, search radius 100 m, AI confidence limits 0.75 / 0.50, max 3 AI retries, AI call timeout 30 s, photo mandatory and max 10 MB, status names, reference-number format CPX-YYYY-XXXXXX.
11. EVIDENCE: do not claim evidence that is not documented (interviews, observations, usability tests, benchmarks, model accuracy). Use placeholders instead.
12. OUTPUT FORMAT: Markdown ready to paste into the report. Start directly with the numbered section heading. End with the block "### Gaps & Consistency Report (remove before final merge)" containing: (a) MISSING INFORMATION items, (b) OPEN DECISIONS touched, (c) CONFLICTS found, (d) IDs you referenced, (e) things other sections must know about your output (dependencies).

WORKFLOW
Step 1 - In at most 8 lines, list which parts of Part B and the ERD you will use.
Step 2 - Write the section.
Step 3 - Run the self-check below silently, fix any problem, then output only the final text.

SELF-CHECK BEFORE ANSWERING
- Every FR/NFR/UC/BR/table/status name exists in Part B or the ERD.
- No Municipal Operator, no unapproved feature, no invented number or result.
- Chapter boundary respected (WHAT vs HOW).
- All thresholds, statuses, roles and flows match Part B.
- Every diagram is syntactically valid, titled, numbered, referenced in text and explained.
- Every gap, open decision and conflict is tagged in the text and repeated in the Gaps Report.

STANDARD TEMPLATES
Requirement table columns:   | ID | Requirement | Actor | Source (BR/ERD) | Related UC |
Use case specification (one table per use case):
  ID | Name | Primary actor | Secondary actors | Description | Preconditions | Trigger |
  Main success scenario (numbered steps) | Alternative flows | Exception flows |
  Postconditions | Business rules (BR-xx) | Related FR
Physical table description: | Column | Data type | Null | Key | Default / constraint | Description |
Caption format:  "Table 4.4-1: Functional requirements - Report submission"  /  "Figure 5.3.2-1: Sequence diagram - Submit draft report"

When you are ready, wait for the Project Context Pack and the TASK CARD, then produce the section.
````

---

## 3. PART B — PROJECT CONTEXT PACK (copy everything from BEGIN to END)

=== BEGIN PART B ===

### B1. Project summary

CityPulse AI is a **web-only** platform (Angular frontend, ASP.NET Core backend, Python AI service, PostgreSQL + PostGIS) through which citizens report public-space issues (garbage/waste, potholes/road damage, broken traffic signals, standing water/flooding, other) and track them until resolution. It is an **academic graduation project**. The interface is **Arabic with RTL support**; reports are written in Arabic; the documentation is in English.

**Core idea:** the citizen uploads a **mandatory photo**, writes an Arabic description and marks the location on a map plus a text location description. The AI Service analyses the report and generates a draft report (category, priority, responsible authority, short summary). The **citizen reviews, edits and confirms** it. There is **no human operator reviewer**; the Supervisor handles assignment, verification, rejection, reopening and AI-failure cases only. The AI is **advisory** and never closes, assigns, deletes or accesses the database.

**Problem addressed:** citizens do not know which authority is responsible, do not trust that a report will lead to action, and lack an accessible, transparent reporting and follow-up channel.

### B2. Actors and permissions

| Actor | Description |
|---|---|
| Citizen (registered) | Has an account (Users + role Citizen). Submits, reviews, confirms and tracks reports; sees own report history and notifications. |
| Citizen (anonymous) | No account (Reports.CitizenId = NULL). Submits reports and tracks them only by reference number. |
| Field Worker | Sees only assigned tasks; starts work; uploads before/after evidence and a completion note; submits for verification. |
| Supervisor | Dashboard, report queue, manual classification of AI-failed reports, assignment, rejection (reason), verification of evidence, reopening (reason). |
| Administrator | Manages users, roles and issue categories (see GAP-8 for authorities/priorities). |
| AI Service (system) | Python FastAPI service called only by the backend: NLP, CV, similarity, report generation. |
| Background Job (system) | Runs AI analysis, retries and duplicate checking; performs automatic status transitions. |

**Permission matrix (final):**

| Action | Citizen | Field Worker | Supervisor | Admin |
|---|:---:|:---:|:---:|:---:|
| Submit report (no login needed) | Yes | No | No | No |
| Review/edit AI-generated report and confirm | Yes | No | No | No |
| Answer duplicate question | Yes | No | No | No |
| Track report by reference number | Yes | No | No | No |
| View own reports (login) | Yes | If submitted | Yes | Yes |
| View report queue | No | Assigned only | Yes | Support only |
| Manually classify AI-failed reports | No | No | Yes | No |
| Assign report to field worker | No | No | Yes | Config only |
| Update work progress | No | Yes (assigned) | Oversight | No |
| Verify evidence / mark Resolved | No | Submit only | Yes | No |
| Reject / Reopen (reason required) | No | No | Yes | No |
| View analytics | Own report only | Own workload | Yes | System-wide |
| Manage users / roles / categories | No | No | No | Yes |

### B3. Glossary and fixed names

- **Report statuses (exact):** Draft, Submitted, Under Review, Assigned, In Progress, Resolved, Rejected, Reopened.
- **Roles (exact):** Citizen, FieldWorker (Field Worker), Supervisor, Admin (Administrator).
- **Reference number:** `CPX-YYYY-XXXXXX` (example CPX-2026-004821), generated only after the citizen confirms.
- **Draft report:** saved before AI processing; has no reference number yet.
- **Duplicate:** a report linked (never deleted) to an earlier report about the same issue.
- **Fusion rule:** how the backend combines NLP and CV results.
- **AI Suggestion:** the label that must accompany every AI-generated value with its confidence percentage.

### B4. Final business rules (condensed)

| ID | Rule |
|---|---|
| BR-01 | AI suggests the category; the citizen reviews, edits and confirms. The AI suggestion is stored separately (AIAnalyses) and `CitizenEdited` records whether the citizen changed it. |
| BR-02 | NLP (Arabic text) and CV (image) analyse separately and in parallel; the backend fuses: both agree -> that category; disagree -> higher confidence; one fails -> the other, failure logged. CV runs on every report. |
| BR-03 | The backend finds open nearby reports; the AI computes text similarity; 0.75-0.85 -> the citizen is asked "Is this the same issue?"; > 0.85 -> automatic link; < 0.75 -> independent report. |
| BR-04 | Resolved -> Reopened (Supervisor, reason mandatory) -> Under Review automatically. Previous assignment becomes inactive; earlier evidence is kept; the same Task is reused with a new TaskAssignment. |
| BR-05 | Location = PostGIS point (SRID 4326) + mandatory text description; the citizen can drag the map pin. |
| BR-06 | The AI Service has no database access; only the .NET backend reads/writes the database. |
| BR-07 | Similarity > 0.85 triggers automatic duplicate linking (configurable). The citizen is notified and can track the original report. Nothing is deleted. |
| BR-08 | AI failure (service unavailable, invalid response, confidence < 0.50): the report is saved, analysis status FAILED/PENDING, up to 3 idempotent retries, then the report is flagged for manual review by the Supervisor. |
| BR-09 | Leaflet.js + ngx-leaflet, OpenStreetMap tiles, browser geolocation. No Google Maps. |
| BR-10 | Reports in Arabic; interface supports RTL. |
| BR-11 | Code First with EF Core Migrations. |
| BR-12 | AI is advisory: it classifies, suggests priority/authority, generates a summary and finds duplicate candidates; it never closes, assigns or deletes. |
| BR-13 | The photo is mandatory; server-side MIME-type validation (not only extension); maximum 10 MB. |
| BR-14 | The Municipal Operator role is REMOVED. |
| BR-15 | Similarity thresholds 0.75 / 0.85 are configurable. |
| BR-16 | Duplicate search radius is 100 m (PostGIS `ST_DWithin`). |
| BR-17 | Anonymous reporting is supported; tracking by reference number only. |
| BR-18 | Notifications are in-app only in the MVP. |
| BR-19 | The citizen does not choose the category first; AI classifies, then the citizen may change it. |
| BR-20 | The generated report is shown to the citizen before submission. Editable: category, priority, authority, summary. Not editable: photo, original description, location. |

**Non-negotiable rules:** original citizen data is immutable after confirmation; the AI never touches the database; no report is ever deleted automatically; every status change writes a history record; Rejected and Reopened require a written reason; AI failure never blocks report intake; internal notes are never visible to citizens; a citizen sees only their own reports (by account or reference number).

### B5. End-to-end workflow

1. **Draft submission** - Citizen (registered or anonymous) submits photo (mandatory), Arabic description, map location (GPS auto-detect + draggable pin) and text location description. Backend validates, saves the Draft (no reference number), enqueues the AI analysis job and returns HTTP 202 with the draft id.
2. **AI analysis (background)** - NLP classification and CV classification run in parallel; the backend applies the fusion rule; the AI Service generates priority, responsible authority and summary; the backend stores an AIAnalyses record (with attempts) separate from the report.
3. **Failure path** - on failure or confidence < 0.50: status FAILED/PENDING, retries (max 3, exponential backoff), then `NeedsManualReview` for the Supervisor.
4. **Citizen review** - The frontend polls the analysis status; the citizen sees the generated report with "AI Suggestion" badges and confidence %, a warning when confidence is 0.50-0.75, and may edit category, priority, authority and summary.
5. **Duplicate check** - PostGIS finds open reports within 100 m (excluding Draft, Resolved, Rejected and already-confirmed duplicates); the AI Service scores text similarity; > 0.85 auto-link; 0.75-0.85 ask the citizen; < 0.75 independent. *(Order relative to confirmation: see TODO-3.)*
6. **Confirmation** - The citizen confirms; confirmed values and `CitizenEdited` are saved; the reference number is generated and shown; status Draft -> Submitted -> Under Review automatically.
7. **Supervisor handling** - The Supervisor reviews the queue, manually classifies reports flagged `NeedsManualReview`, then assigns a Field Worker (one transaction: Task + TaskAssignment + status Assigned + status history) or rejects with a reason.
8. **Field work** - The Field Worker starts the task (In Progress), uploads before/after evidence images and a completion note, and submits for verification.
9. **Verification** - The Supervisor reviews the evidence (TaskReviews: Approved/Rejected); on approval the report becomes Resolved. *(Outcome of a rejected review: see GAP-1.)*
10. **Reopen** - The Supervisor may reopen a Resolved report with a reason; it returns to Under Review automatically.
11. **Tracking and notifications** - The citizen tracks by reference number (no login) or via "My Reports"; an in-app notification is created on each status change and on duplicate linking.

### B6. Report status transitions (enforced in the backend)

| From | To | Performed by | Notes |
|---|---|---|---|
| Draft | Submitted | System | After the citizen confirms |
| Submitted | Under Review | System | Automatic |
| Under Review | Assigned | Supervisor | Field Worker mandatory; creates Task + TaskAssignment |
| Under Review | Rejected | Supervisor | Reason mandatory |
| Assigned | In Progress | Field Worker | |
| In Progress | Resolved | Supervisor | After verifying evidence |
| Resolved | Reopened | Supervisor | Reason mandatory |
| Reopened | Under Review | System | Automatic |

Every transition creates a `ReportStatusHistory` row (old status, new status, actor, reason, timestamp). Invalid transitions return HTTP 409. Skipping steps is not allowed.

### B7. Technology stack (documented only)

| Layer | Technology |
|---|---|
| Frontend | Angular (latest stable), Leaflet.js + ngx-leaflet, OpenStreetMap tiles, browser `navigator.geolocation`, Angular HttpClient |
| Backend | ASP.NET Core 8, C# 12, EF Core 8 + Npgsql (Code First), ASP.NET Core Identity + JWT, NetTopologySuite, Swagger/OpenAPI, background jobs (Hangfire **or** .NET BackgroundService - undecided) |
| Database | PostgreSQL 15+ with PostGIS, SRID 4326, `ST_DWithin` queries, GiST spatial index |
| AI Service | Python FastAPI; NLP: `CAMeL-Lab/bert-base-arabic-camelbert-mix`; similarity: sentence-transformers + cosine similarity; priority: rule-based initially; CV model: **to be decided by the CV team** |
| Tools | Git/GitHub, Postman shared collection, Swagger |
| Method | Agile Scrum, 2-week sprints |
| Files | Images are stored outside the database (path stored in tables); local filesystem for the MVP |

Backend structure: `Controllers` (Reports, Auth, Tasks, Admin), `Application` (Commands: CreateReport, ConfirmReport, UpdateStatus, AssignReport, TriggerAIAnalysis, RetryAIJob; Queries: GetReport, GetReportQueue, GetFailedAIReports), `Domain` (Entities, Enums, ValueObjects), `Infrastructure` (Persistence, AIServiceClient, Storage, BackgroundJobs), `Shared/DTOs`.

### B8. ERD summary (24 tables; the full ERD file is authoritative)

| Group | Tables |
|---|---|
| Identity | Users, Roles, UserRoles, UserClaims, RoleClaims, UserLogins, UserTokens |
| Reference data | Authorities, Categories, Priorities, ReportStatuses |
| Reports | Reports, ReportImages |
| AI | AIAnalyses, AIAnalysisAttempts |
| Duplicates | DuplicateChecks |
| Tasks | Tasks, TaskAssignments, TaskEvidenceImages, TaskReviews, TaskStatusHistory |
| History / communication | ReportStatusHistory, ReportNotes, Notifications |

**Key ERD rules:**
- All ids are UUID (`gen_random_uuid()`) except UserClaims.Id and RoleClaims.Id (int). All timestamps are `timestamptz` (UTC).
- Citizen is not a table: Citizen = Users + role Citizen. Anonymous = `Reports.CitizenId IS NULL`.
- `Reports.ReferenceNumber` is nullable and unique; generated only after confirmation. `Reports.Location` is `geography(Point,4326)` NOT NULL with GiST index `ix_reports_location_gist`. Original data: `OriginalDescription`, `LocationDescription`, `Location`. Confirmed data: `ConfirmedCategoryId`, `ConfirmedPriorityId`, `ConfirmedAuthorityId`, `ConfirmedSummary`, `CitizenEdited`. Flags/links: `NeedsManualReview`, `ClassifiedById`, `StatusId`, timestamps incl. `ConfirmedAt`.
- `ReportImages` is 1:1 with Reports (unique ReportId) - see TODO-2.
- `AIAnalyses`: several per report (`AnalysisVersion`, unique with ReportId); NLP and CV results (category, confidence, model name/version); suggested category/priority/authority, `SuggestedConfidence`, `GeneratedSummary`, `ProcessingStatus`. `AIAnalysisAttempts`: attempt number, status, error, start/complete times.
- `DuplicateChecks(NewReportId, CandidateReportId)` unique; `SimilarityScore`; `DecisionStatus` in (Pending, ConfirmedDuplicate, NotDuplicate); `DetectionMethod` in (Auto, CitizenConfirmed) via CHECK; **one ConfirmedDuplicate per NewReportId** (partial unique index `ux_duplicatechecks_one_confirmed`). The 100 m candidate query excludes Draft reports and already-confirmed duplicates as well as Resolved/Rejected.
- `Tasks`: exactly one per independent report (unique ReportId); confirmed duplicates receive no task; created on Assign in one transaction (Tasks + TaskAssignments + Report status Assigned + ReportStatusHistory); reopen reuses the same Task with a new TaskAssignment.
- `TaskAssignments`: history and reassignment; **one active assignment per task** (partial unique index `ux_taskassignments_one_active`); `StartedAt`, `SubmittedForVerificationAt`, `CompletedAt`, `CompletionNote`.
- `TaskEvidenceImages`: many per task, each tied to an assignment; `EvidenceType` Before/After. `TaskReviews`: Supervisor decision Approved/Rejected per assignment with notes/rejection reason.
- `TaskStatusHistory` and `ReportStatusHistory`: audit trails. `ReportNotes`: `IsInternal`.
- `Notifications`: `UserId` nullable; CHECK (`UserId IS NOT NULL OR ReportId IS NOT NULL`) so anonymous citizens are reached through ReportId.
- `Categories.AuthorityId` is NOT NULL for all categories including "Other" (seeded with a default authority). `Users.AuthorityId` is nullable (operational users belong to an authority).

### B9. API and routes summary (TRD v2; base path `/api/v1/`)

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| POST | /reports/draft | None | Submit draft (photo + description + location); returns 202 + draft id |
| GET | /reports/{draftId}/analysis-status | None | Poll AI status |
| POST | /reports/{draftId}/confirm | None | Confirm (with citizen edits); returns 201 + reference number |
| POST | /reports/{draftId}/duplicate-response | None | Citizen answers the duplicate question |
| GET | /reports/track/{referenceNumber} | None | Track by reference number |
| GET | /reports | Supervisor | Report queue (filters, pagination `?page=1&pageSize=20`) |
| PUT | /reports/{id}/status | Supervisor / Worker | Status change (enforced transitions) |
| PUT | /reports/{id}/assign | Supervisor | Assign to field worker |
| GET | /tasks | FieldWorker | Assigned tasks |
| POST | /tasks/{id}/progress | FieldWorker | Update progress |
| POST | /tasks/{id}/evidence | FieldWorker | Submit evidence |
| POST | /auth/register, /auth/login, /auth/refresh | None | Register, login (JWT), refresh |
| GET/POST | /admin/users | Admin | Manage users |
| PUT | /admin/users/{id}/role | Admin | Update role |
| GET/POST/PUT | /admin/categories | Admin | Manage categories |

Response envelope: `{ "success": true, "data": {...}, "message": "..." }` / `{ "success": false, "error": { "code": "VALIDATION_ERROR", "message": "..." } }`. Status codes: 200, 201, 202, 400, 401, 403, 404, 409, 500.

**AI Service endpoints (called only by the backend, internal network):** `POST /api/classify` (Arabic text -> category, confidence, model name/version); `POST /api/classify-image` (image path -> category, confidence, model name/version); `POST /api/generate-report` (category, confidence, description, location description -> suggested priority, suggested authority, generated summary, confidence); `POST /api/similarity` (new text + candidates -> list of id/score); `GET /health`. Timeout 30 s per call; max 3 retries with exponential backoff.

**Frontend routes:** `/` (landing, public); `/report/new`, `/report/review`, `/report/duplicate`, `/report/success` (public); `/track`, `/track/:referenceNumber` (public); `/auth/login`, `/auth/register` (public); `/citizen/reports` (Citizen); `/dashboard`, `/dashboard/reports`, `/dashboard/reports/:id` (Supervisor); `/worker/tasks`, `/worker/tasks/:id` (FieldWorker); `/admin` (Admin).

### B10. Resolved conflicts (the ERD wins for data structure)

| Older documents (BR/TRD) | Final (ERD) |
|---|---|
| Separate `Latitude`/`Longitude` columns and `GEOMETRY` type | Only `Reports.Location geography(Point,4326)` |
| `DuplicateLinks` table | `DuplicateChecks` table (with DecisionStatus and DetectionMethod) |
| `Reports.AiSuggestedCategory` | AI suggestions live in `AIAnalyses` (versioned, with attempts) |
| `ConfirmedAuthority` as text | `ConfirmedAuthorityId` foreign key to Authorities |
| `Reports.MediaPath`, `Reports.Description` | `ReportImages` table; `Reports.OriginalDescription` |
| `Reports.AssignedToId`, `CompletionEvidence`, single `StatusHistory` | Tasks, TaskAssignments, TaskEvidenceImages, TaskReviews, TaskStatusHistory, ReportStatusHistory |
| Authority as free text | `Authorities` table; `Categories.AuthorityId` mandatory |
| Status "Needs More Info" (early roadmap) | Not part of the final status list |
| Notifications not modelled | `Notifications` table (anonymous via ReportId) |

### B11. Open decisions and known gaps (tag, never resolve)

| Ref | Description |
|---|---|
| TODO-1 | Name of the status for a confirmed duplicate report, and who follows it up (original report owner, duplicate's citizen, or both). |
| TODO-2 | One image per report (current ERD: unique ReportId) or several images (remove the unique constraint). |
| TODO-3 | Duplicate-check order: before or after citizen confirmation (affects when DuplicateChecks rows exist and whether Draft reports can appear as NewReportId). The TRD runs the job after confirmation, while the frontend flow asks the duplicate question before the final confirm step. |
| GAP-1 | Outcome when a Supervisor rejects a TaskReview (task returns to In Progress on the same assignment, or is reassigned). |
| GAP-2 | Allowed values of `Tasks.Status` / `TaskStatusHistory` and their relation to report statuses are not defined. |
| GAP-3 | Whether Supervisor/Field Worker visibility is limited by `Users.AuthorityId`. |
| GAP-4 | Definition of "overdue" for the dashboard KPI (SLA timers are out of scope). |
| GAP-5 | Refresh-token storage and token lifetime (TRD has `/auth/refresh`; ERD has only Identity tables). |
| GAP-6 | Reference numbers are sequential and anonymous tracking needs no login, so numbers are guessable; the TRD only says to "consider UUID". Anonymous-submission abuse protection (rate limiting/CAPTCHA) is not decided. |
| GAP-7 | Background-job technology (Hangfire vs BackgroundService), hosting/deployment environment and Docker use are not decided. |
| GAP-8 | Whether the Administrator manages Authorities, Priorities and ReportStatuses (tables exist; documents only list users, roles, categories). |
| GAP-9 | BR-03 mentions text + image similarity, while the TRD and AI endpoints only define text similarity. |
| GAP-10 | Missing API endpoints: Supervisor verification (TaskReviews), reopen, reject, manual classification, notifications list, admin authorities. |

### B12. Scope

**Included in MVP:** everything in B2-B9. **Won't Have in this release (documented):** public issue map; SLA timers and escalation; predictive hotspot analysis; SMS / e-mail / push notifications; native mobile app; Municipal Operator role. No other feature is approved.

### B13. Evidence available for fact-finding (Section 4.1/4.2)

- **Questionnaire:** a citizen survey with **29 responses**. Reporting behaviour varies: some citizens contact the responsible authority directly, some use digital platforms or social media, and some ignore the problem. Conclusion: the main problem is the lack of an accessible, transparent and trustworthy reporting and follow-up process.
- **Document review:** the project UX Research Document (Nov 2026) and three existing platforms: FixMyStreet (report-submission flow, public status), SeeClickFix (request intake and operational workflow), Snap Send Solve (photo upload, category choice, confirmation flow).
- **Not documented:** interviews and observation sessions, questionnaire questions and charts, internal procedures of the real authorities. Do not invent them.

### B14. FR registry (baseline - owned by card C4.4)

**A. Accounts and access**
FR-01 The system shall allow a visitor to register a Citizen account.
FR-02 The system shall authenticate registered users and issue JWT tokens.
FR-03 The system shall allow a citizen to submit and track reports without an account.
FR-04 The system shall enforce role-based access for Citizen, Field Worker, Supervisor and Administrator.
FR-05 The system shall restrict access to resources within each user's scope (citizen: own reports; field worker: assigned tasks) [see GAP-3 for Supervisor scope].

**B. Report submission**
FR-06 The system shall allow a citizen to submit a draft report containing a mandatory photo, an Arabic description, a map location and a text location description [number of images: TODO-2].
FR-07 The system shall validate the description, location description, coordinates, and the photo (present, MIME type, maximum 10 MB).
FR-08 The system shall detect the citizen's GPS position and allow the pin to be dragged to correct it.
FR-09 The system shall persist the draft before AI processing and keep it if AI processing fails.
FR-10 The system shall generate a unique reference number (CPX-YYYY-XXXXXX) after the citizen confirms and display it.
FR-11 The system shall keep the original photo, description and location unchanged after confirmation.

**C. AI analysis**
FR-12 The system shall classify the Arabic description into a category with a confidence score (NLP).
FR-13 The system shall classify the uploaded photo into a category with a confidence score (CV) for every report.
FR-14 The system shall fuse NLP and CV results (agree: use it; disagree: higher confidence; one fails: use the other and log the failure).
FR-15 The system shall suggest a priority and responsible authority and generate a short summary.
FR-16 The system shall store AI results separately from the report with model name/version, confidence, status and attempts.
FR-17 The system shall retry failed AI analysis up to 3 times with exponential backoff without duplicate side effects.
FR-18 The system shall flag a report for manual review when the AI service fails after retries or confidence is below 0.50.

**D. Citizen review and confirmation**
FR-19 The system shall display the AI-generated report with an "AI Suggestion" label and confidence percentage.
FR-20 The system shall allow the citizen to edit category, priority, authority and summary before confirming and record whether any AI value was edited.
FR-21 The system shall show a low-confidence warning when confidence is between 0.50 and 0.75.
FR-22 The system shall move a confirmed report from Draft to Submitted and then automatically to Under Review.

**E. Duplicate detection**
FR-23 The system shall search for open reports within 100 m, excluding Draft, Resolved, Rejected and already-confirmed duplicate reports.
FR-24 The system shall compute text similarity between the new report and each candidate.
FR-25 The system shall automatically link a report as a duplicate when similarity exceeds 0.85 and notify the citizen.
FR-26 The system shall ask the citizen whether it is the same issue when similarity is 0.75-0.85 and link or keep independent according to the answer.
FR-27 The system shall treat a report as independent when similarity is below 0.75.
FR-28 The system shall never delete a duplicate report; it shall only link it to the original, which the citizen can track.
FR-29 The system shall record every duplicate decision with score and detection method (Auto or CitizenConfirmed).
FR-30 The system shall allow similarity thresholds and search radius to be configured.

**F. Tracking and notifications**
FR-31 The system shall let anyone track a report by reference number and view its status timeline and citizen-visible notes.
FR-32 The system shall let a registered citizen view the list of their own reports.
FR-33 The system shall create an in-app notification on every status change and on duplicate linking, for registered and anonymous citizens.
FR-34 The system shall never show internal notes to citizens.

**G. Supervisor operations**
FR-35 The system shall show a dashboard with open reports, reports by category and the number of reports needing manual review [overdue: GAP-4].
FR-36 The system shall provide a report queue with filters (status, category, date).
FR-37 The system shall show report details: original submission, AI results and citizen-confirmed values.
FR-38 The system shall allow the Supervisor to classify manually reports flagged for manual review.
FR-39 The system shall allow the Supervisor to assign a Field Worker, creating the Task, the assignment, the Assigned status and the history record in one transaction.
FR-40 The system shall allow the Supervisor to reject a report with a mandatory reason.
FR-41 The system shall allow the Supervisor to review completion evidence and approve it, setting the report to Resolved [rejection outcome: GAP-1].
FR-42 The system shall allow the Supervisor to reopen a Resolved report with a mandatory reason, returning it to Under Review, deactivating the previous assignment and keeping previous evidence.
FR-43 The system shall allow internal and citizen-visible notes on a report.
FR-44 The system shall let the Supervisor view the status history of a report.

**H. Field Worker**
FR-45 The system shall list the tasks assigned to a Field Worker sorted by priority.
FR-46 The system shall show task details: description, confirmed category and summary, original photo and location on a map.
FR-47 The system shall let the Field Worker start work (Assigned to In Progress).
FR-48 The system shall let the Field Worker upload before/after evidence images and a completion note and submit them for verification.

**I. Administration**
FR-49 The system shall let the Administrator create, edit and deactivate user accounts.
FR-50 The system shall let the Administrator assign roles to users.
FR-51 The system shall let the Administrator add, edit and disable issue categories, each mapped to a responsible authority.
FR-52 [OPEN DECISION: GAP-8] The system may let the Administrator manage authorities and priorities.

**J. Cross-cutting**
FR-53 The system shall record every status transition (old status, new status, actor, timestamp, reason).
FR-54 The system shall enforce the allowed status transitions in the backend and reject invalid ones.

### B15. NFR registry (baseline - owned by card C4.5)

| ID | Category | Requirement (documented targets only) |
|---|---|---|
| NFR-01 | Performance | A confirmed report appears in the Supervisor dashboard within 60 seconds. |
| NFR-02 | Performance | Each AI Service call times out after 30 seconds. |
| NFR-03 | Performance | List endpoints are paginated (default page size 20). |
| NFR-04 | Security | HTTPS is required in all environments. |
| NFR-05 | Security | JWT authentication, role-based authorisation and resource-level scoping. |
| NFR-06 | Security | Passwords are hashed by ASP.NET Core Identity (PBKDF2 default). |
| NFR-07 | Security | Uploaded files are validated server-side by MIME type and size (max 10 MB). |
| NFR-08 | Security | The AI Service is reachable only from the internal network and has no database access. |
| NFR-09 | Privacy | Internal notes, personal data in logs and unrestricted storage URLs are never exposed; a citizen sees only their own reports. |
| NFR-10 | Usability | The interface is Arabic with RTL layout. |
| NFR-11 | Usability | Report-form completion rate of at least 80% and user satisfaction of at least 4/5 in usability tests. |
| NFR-12 | Usability | AI output is always labelled, editable and accompanied by a loading state while processing. |
| NFR-13 | Reliability | No report is lost when the AI Service fails (100%); drafts are persisted before AI processing. |
| NFR-14 | Reliability | AI retries are idempotent, maximum 3, with exponential backoff. |
| NFR-15 | Reliability | Original submission is immutable and every status change is auditable. |
| NFR-16 | Scalability | The AI Service is decoupled from the backend (HTTP + background jobs). Numeric load targets: [MISSING INFORMATION]. |
| NFR-17 | Maintainability | Code First migrations, Swagger/OpenAPI from day one, versioned API `/api/v1/`. |
| NFR-18 | Compatibility | Web application for Chrome, Firefox and Edge (no native mobile app). |
| NFR-19 | AI quality | Classification accuracy of at least 70% before citizen editing (measured after data collection). |
| NFR-20 | Configurability | Similarity thresholds (0.75 / 0.85) and search radius (100 m) are configurable. |

### B16. Use case registry (owned by cards C4.8b-d)

| ID | Use case | Primary actor |
|---|---|---|
| UC-01 | Register Account | Citizen |
| UC-02 | Log In | Citizen / Field Worker / Supervisor / Administrator |
| UC-03 | Submit Report | Citizen (registered or anonymous) |
| UC-04 | Review and Edit AI-Generated Report | Citizen |
| UC-05 | Answer Duplicate Question | Citizen |
| UC-06 | Track Report by Reference Number | Citizen (registered or anonymous) |
| UC-07 | View My Reports | Citizen |
| UC-08 | View Notifications | Citizen |
| UC-09 | View Dashboard and Report Queue | Supervisor |
| UC-10 | Manually Classify Report | Supervisor |
| UC-11 | Assign Report to Field Worker | Supervisor |
| UC-12 | Reject Report | Supervisor |
| UC-13 | Verify Completion Evidence | Supervisor |
| UC-14 | Reopen Report | Supervisor |
| UC-15 | View Assigned Tasks | Field Worker |
| UC-16 | Update Task Progress | Field Worker |
| UC-17 | Submit Completion Evidence | Field Worker |
| UC-18 | Manage Users and Roles | Administrator |
| UC-19 | Manage Categories | Administrator |
| UC-20 | Analyze Report with AI | AI Service / Background Job |
| UC-21 | Detect Duplicate Reports | Background Job / AI Service |

=== END PART B ===

---

## 4. PART C — TASK CARDS (paste ONLY your card after Part A and Part B)

> Every card ends with the same obligation: finish with the **Gaps & Consistency Report**. Output file names are suggestions.

---

### CARD C4.1 — 4.1 Fact-Finding Techniques
- **Output file:** `Ch4_4.1_FactFinding.md`  |  **Uses:** B1, B13
- **Goal:** explain which requirement-gathering techniques were used and present only the documented findings.
- **Write:** 4.1.1 Overview of techniques (Table 4.1-1: technique | used? | evidence | sample | outcome). 4.1.2 Questionnaire: purpose, 29 responses, documented behaviours and conclusion; insert [MISSING INFORMATION: questionnaire questions and result charts from the UX Research Document]. 4.1.3 Document review: the UX Research Document and the three platforms (what the team learned from each, as stated in B13). 4.1.4 Interviews and observation: write [MISSING INFORMATION: confirm whether interviews/observation were conducted] and nothing else unless the team confirms. 4.1.5 Summary of findings (Table: finding -> implication for the system -> FR/BR IDs).
- **Do not:** invent interviewees, quotes, percentages or sample sizes.

### CARD C4.2 — 4.2 Analysis of the Existing System
- **Output file:** `Ch4_4.2_ExistingSystem.md`  |  **Uses:** B1, B13
- **Write:** 4.2.1 Current reporting practices (contact authority directly / digital platforms and social media / ignore the issue). 4.2.2 As-is workflow: narrative + one flowchart (Mermaid `flowchart`, Figure 4.2-1) built only from the documented behaviours; internal procedures of authorities -> [MISSING INFORMATION]. 4.2.3 Problems and limitations (Table 4.2-1: problem | consequence | evidence): unknown responsible authority, low confidence that reports lead to action, no accessible and transparent channel, no tracking/follow-up. 4.2.4 Summary of the gap that the proposed system addresses.
- **Do not:** describe features of the proposed system here; do not invent statistics.

### CARD C4.3 — 4.3 Proposed System Overview
- **Output file:** `Ch4_4.3_ProposedSystem.md`  |  **Uses:** B1, B2, B4, B5, B12, B14
- **Write:** 4.3.1 Vision and objectives (use the documented targets, referencing NFR IDs). 4.3.2 Users (Table 4.3-1 from B2; Municipal Operator does not exist). 4.3.3 Main features by module (Table 4.3-2: module A-J | capability | FR ID range). 4.3.4 High-level workflow (Mermaid `flowchart`, Figure 4.3-1, consistent with B5 including the AI-generated report reviewed by the citizen). 4.3.5 How the system solves each problem from 4.2 (Table: problem | solution | FR/BR). 4.3.6 Scope summary (MVP vs Won't Have from B12).
- **Do not:** repeat the FR text; do not state measured improvements.

### CARD C4.4 — 4.4 Functional Requirements
- **Output file:** `Ch4_4.4_FR.md`  |  **Uses:** B14, B4, B11, B16
- **Write:** 4.4.1 Conventions. 4.4.2 One table per module A-J (standard requirement table) using the registry IDs, improving wording to "The system shall ..." with one requirement per ID. 4.4.3 Traceability matrix FR -> BR -> UC.
- **Special permission:** you are the ONLY card allowed to add FRs; add them from FR-60 upward, only for functions that exist in Part B, and list each addition in the Gaps Report. Keep `[OPEN DECISION]` tags (TODO-x / GAP-x) inside the affected requirements.
- **Dependency:** every other card cites your IDs; do not renumber the registry.

### CARD C4.5 — 4.5 Non-Functional Requirements
- **Output file:** `Ch4_4.5_NFR.md`  |  **Uses:** B15, B4, B7
- **Write:** one table per category: Performance, Security, Usability, Reliability, Scalability, plus Privacy, Compatibility, Maintainability, AI quality, Configurability (registry categories). Columns: ID | Requirement | Measurable criterion | Source.
- **Do not:** invent numeric targets. Use `[MISSING INFORMATION: target value]` when none is documented (for example scalability load).

### CARD C4.6 — 4.6 Constraints and Assumptions
- **Output file:** `Ch4_4.6_ConstraintsAssumptions.md`  |  **Uses:** B1, B4, B7, B12
- **Write:** 4.6.1 Constraints (technical, data, organisational, academic/time, privacy) in a table with a *Source* column; 4.6.2 Assumptions with a *Source* or `[TO CONFIRM]` tag; 4.6.3 Dependencies (OpenStreetMap tiles availability, AI model and dataset readiness, browser geolocation/camera access).
- **Examples you may use (documented):** web-only; Arabic/RTL; free and open-source mapping (no Google Maps); AI advisory with no DB access; photo mandatory; in-app notifications only; team composition 2 backend / 4 UI/UX / 3 ML / 1 CV / 1 frontend; training data strategy (~300 team-written Arabic reports plus augmentation).
- **Missing:** project start/end dates and any university rules -> `[MISSING INFORMATION]`.

### CARD C4.7 — 4.7 Requirements Prioritization (MoSCoW)
- **Output file:** `Ch4_4.7_MoSCoW.md`  |  **Uses:** B12, B14, B15
- **Write:** 4.7.1 Method; 4.7.2 FR table (ID | requirement | MoSCoW | justification); 4.7.3 NFR table; 4.7.4 Won't Have list (B12 items, no FR IDs); 4.7.5 summary counts.
- **Rules:** *Must Have* = every MVP requirement. *Won't Have* = the documented exclusions only. The documents do not define *Should/Could*; if you propose any, mark them **"PROPOSED - needs team approval"** with a justification. Never move an MVP item out of Must Have without flagging it.

### CARD C4.8a — 4.8.1 Context Diagram and 4.8.2 DFD (Level 0, 1, 2)
- **Output file:** `Ch4_4.8a_DFD.md`  |  **Uses:** B2, B5, B8, B14  |  **Notation:** Mermaid `flowchart`, with a legend (state whether you use Yourdon or Gane-Sarson symbols and keep it consistent).
- **Context diagram:** one system "CityPulse AI"; external entities: Citizen (registered/anonymous), Field Worker, Supervisor, Administrator, OpenStreetMap Tile Service. The AI Service is an **internal** component of the system boundary, not an external entity.
- **Level 0 processes:** P1.0 Manage Accounts and Access; P2.0 Submit and Analyze Report; P3.0 Detect Duplicates; P4.0 Track Reports and Notify; P5.0 Review, Classify and Assign Reports; P6.0 Execute Tasks and Verify Completion; P7.0 Administer System. **Data stores:** D1 Users and Roles; D2 Reports and Report Images; D3 AI Analyses; D4 Duplicate Checks; D5 Tasks, Assignments, Evidence and Reviews; D6 Status History and Notes; D7 Notifications; D8 Reference Data (Authorities, Categories, Priorities, Report Statuses).
- **Level 1:** decompose at least P2.0, P3.0, P5.0 and P6.0. **Level 2:** decompose the AI-analysis sub-process (NLP, CV, fusion, report generation, failure/retry) and the duplicate-scoring sub-process.
- **Rules:** label every data flow with a noun phrase; balance parent/child inputs and outputs; data stores are accessed only through processes; the AI Service never reads a data store directly (BR-06). Table 4.8.2-1 lists all processes and stores.

### CARD C4.8b — 4.8.3 Use Case Diagram + Use Case Specifications UC-01 to UC-08
- **Output file:** `Ch4_4.8b_UseCases_A.md`  |  **Uses:** B2, B5, B14, B16  |  **Notation:** PlantUML `usecase` diagram.
- **Write:** the system use case diagram with **all** UC-01...UC-21 and the actors of B2 (Figure 4.8.3-1), the actor description table, then the full specification (standard template) of UC-01...UC-08. Use `<<include>>`/`<<extend>>` only where the workflow in B5 justifies it (for example UC-03 includes UC-20 and UC-21; UC-05 extends UC-03 only when similarity is 0.75-0.85) and explain each one.
- **Link every spec** to BR-xx and FR-xx. Mention anonymous vs registered differences in UC-03 and UC-06.

### CARD C4.8c — 4.8.4 Use Case Specifications UC-09 to UC-14
- **Output file:** `Ch4_4.8c_UseCases_B.md`  |  **Uses:** B2, B4, B5, B6, B14, B16
- **Write:** full specification (standard template) of UC-09...UC-14. Respect the status table B6 (reasons mandatory for rejection and reopening; reopening returns to Under Review; the same Task is reused). Where the outcome is undefined (rejected verification) write [OPEN DECISION: GAP-1] in the alternative flow.

### CARD C4.8d — 4.8.5 Use Case Specifications UC-15 to UC-21
- **Output file:** `Ch4_4.8d_UseCases_C.md`  |  **Uses:** B2, B4, B5, B14, B16
- **Write:** full specification (standard template) of UC-15...UC-21. For UC-20 and UC-21 the primary actor is the system (Background Job/AI Service): describe triggers, inputs, thresholds, fusion rule, retries and failure handling exactly as in B4/B5. UC-18/UC-19: see GAP-8 for authorities/priorities.

### CARD C4.8e — 4.8.6 Activity Diagrams / BPMN
- **Output file:** `Ch4_4.8e_ActivityDiagrams.md`  |  **Uses:** B4, B5, B6  |  **Notation:** PlantUML activity diagrams with swimlanes (partitions).
- **Required diagrams:** AD-1 Submit and confirm a report (Citizen / System / AI Service lanes); AD-2 AI analysis with fusion and failure/retry; AD-3 Duplicate detection (three similarity branches); AD-4 Supervisor assignment and verification; AD-5 Field Worker task execution; AD-6 Reopen report; AD-7 Manual review of AI-failed reports.
- **Rules:** label decisions with the exact thresholds (0.75, 0.85, 0.50), show the 3-retry loop, and mark the point affected by TODO-3 and GAP-1 with a note. Explain each diagram in a short paragraph.

### CARD C4.8f — 4.8.7 Conceptual ERD and 4.8.8 Data Dictionary
- **Output file:** `Ch4_4.8f_ConceptualERD_DataDictionary.md`  |  **Uses:** B8, B10 + the ERD file  |  **Notation:** Mermaid `erDiagram`.
- **Conceptual ERD:** business entities and relationships with cardinalities, **no data types and no technical columns**. Entities: User (with Role), Authority, Category, Priority, Report Status, Report, Report Image, AI Analysis, AI Analysis Attempt, Duplicate Check, Task, Task Assignment, Task Evidence Image, Task Review, Report Note, Notification, Status History. Group the four Identity plumbing tables (UserClaims, RoleClaims, UserLogins, UserTokens) in one note instead of drawing them.
- **Data dictionary (business level):** Table 4.8.8-1: entity | business meaning | key attributes and what they mean | related business rule. Physical types and constraints belong to Chapter 5.2.4 - do not duplicate them.
- **Mark** TODO-1 and TODO-2 where they affect cardinality.

### CARD C5.1 — 5.1 Architecture Design
- **Output file:** `Ch5_5.1_Architecture.md`  |  **Uses:** B1, B4, B7, B9, B11
- **Write:** 5.1.1 Architectural style and rationale: multi-tier client-server architecture (Angular SPA -> ASP.NET Core REST API -> PostgreSQL/PostGIS) with a decoupled Python AI inference service called only by the backend and asynchronous background processing; justify with documented decisions (BR-06 single DB gateway, AI advisory, failure resilience, free mapping stack). General academic comparison with other styles is allowed only if clearly marked as general knowledge. 5.1.2 Architecture diagram (Mermaid `flowchart` or PlantUML component style, Figure 5.1-1). 5.1.3 Responsibilities of each tier/component (frontend modules, backend layers Controllers/Application/Domain/Infrastructure, background jobs, AI endpoints, database, file storage, OpenStreetMap). 5.1.4 Key architectural decisions table (decision | rationale | source BR). 5.1.5 Open decisions: GAP-7.
- **Do not:** call the system "microservices" unless the team confirms; do not name cloud providers.

### CARD C5.2a — 5.2.1 Logical ERD and 5.2.2 Relational Schema
- **Output file:** `Ch5_5.2a_LogicalERD_Relational.md`  |  **Uses:** B8, B10 + the ERD file  |  **Notation:** Mermaid `erDiagram`.
- **Write:** one overview diagram (entities and relationships only) plus four detailed diagrams with attributes, PK and FK: (1) Identity and reference data; (2) Reports, images, AI analysis, duplicates; (3) Tasks, assignments, evidence, reviews; (4) History, notes, notifications. Then the relational schema in notation `Table(PK, attribute, ..., FK -> Table)` for **all 24 tables**, and a relationship table (parent | child | cardinality | FK | nullable?).
- **Mark** TODO-2 on ReportImages. Follow the ERD exactly; do not add or remove columns.

### CARD C5.2b — 5.2.3 Database Normalization
- **Output file:** `Ch5_5.2b_Normalization.md`  |  **Uses:** B8 + the ERD file
- **Write:** definitions of 1NF/2NF/3NF; a worked example starting from an unnormalised "report record" that contains task, assignments and evidence lists, normalised step by step to the actual tables; a table-by-table verdict for all non-Identity tables (Identity tables are generated by ASP.NET Core Identity - say so).
- **You must examine and report honestly** (do not claim "all tables are in 3NF" without proof): (1) `TaskEvidenceImages.TaskId` and `TaskReviews.TaskId` can be derived from `AssignmentId`; (2) `Reports.ConfirmedAuthorityId` vs `ConfirmedCategoryId` (category already maps to an authority) - the citizen may edit the authority (BR-20), which may justify it; (3) `AIAnalyses` suggested authority vs suggested category; (4) mixed styles for status (`Tasks.Status` text vs `StatusId` foreign key). For each, state: compliant / deliberate denormalisation (with reason) / [OPEN DECISION].

### CARDS C5.2c-1, C5.2c-2, C5.2c-3 — 5.2.4 Physical Database Tables
- **Output files:** `Ch5_5.2c1_Physical_Identity_Reference.md`, `Ch5_5.2c2_Physical_Reports_AI_Duplicates.md`, `Ch5_5.2c3_Physical_Tasks_History.md`  |  **Uses:** B8 + the ERD file
- **Division:** **C5.2c-1** Users, Roles, UserRoles, UserClaims, RoleClaims, UserLogins, UserTokens, Authorities, Categories, Priorities, ReportStatuses. **C5.2c-2** Reports, ReportImages, AIAnalyses, AIAnalysisAttempts, DuplicateChecks. **C5.2c-3** Tasks, TaskAssignments, TaskEvidenceImages, TaskReviews, TaskStatusHistory, ReportStatusHistory, ReportNotes, Notifications.
- **For each table:** a short purpose sentence, then the physical table (Column | Data type | Null | Key | Default/constraint | Description) with the PostgreSQL types exactly as in the ERD, followed by table-level constraints and indexes (examples: GiST index `ix_reports_location_gist`; partial unique indexes `ux_duplicatechecks_one_confirmed` and `ux_taskassignments_one_active`; CHECK on `Notifications` (UserId or ReportId); CHECK on `DetectionMethod` (Auto/CitizenConfirmed); unique `(ReportId, AnalysisVersion)`; unique `(NewReportId, CandidateReportId)`).
- **Do not:** change types, add columns or invent seed data other than what the ERD states (the "Other" category seeded with a default authority).

### CARD C5.3a — 5.3.1 Class Diagram
- **Output file:** `Ch5_5.3a_ClassDiagram.md`  |  **Uses:** B7, B8, B6  |  **Notation:** Mermaid `classDiagram`.
- **Write:** (1) domain/entity classes derived from the ERD with attributes and multiplicities (Identity entities shown as ApplicationUser/ApplicationRole); (2) application-layer classes named in B7 (controllers, commands, queries, AIServiceClient, AppDbContext, background jobs) with only documented responsibilities; (3) the ReportStatus values from B6. Split into 2-3 readable diagrams.
- **Do not:** invent methods or classes that are not in the ERD or the documented backend structure; mark `[OPEN DECISION]` where lookup tables (Priority, Category) vs enums are unclear.

### CARD C5.3b — 5.3.2 Sequence Diagrams
- **Output file:** `Ch5_5.3b_SequenceDiagrams.md`  |  **Uses:** B5, B6, B9, B11  |  **Notation:** Mermaid `sequenceDiagram`.
- **Required (SQ-1...SQ-8):** (1) submit draft and enqueue AI analysis; (2) AI analysis job with NLP and CV in parallel, fusion and report generation; (3) AI failure and retry; (4) citizen review and confirm (reference number, automatic status transitions); (5) duplicate check with the three similarity branches (show TODO-3 as a note); (6) Supervisor assigns a worker (single transaction); (7) Field Worker submits evidence and Supervisor verifies; (8) track by reference number. Add reopen if space allows.
- **Participants:** Angular Client, API Controller, Application Handler, PostgreSQL, Background Job, AIServiceClient, NLP/CV/Similarity/Report-generation endpoints. Use the endpoints of B9 and the thresholds of B4. Give each diagram a purpose sentence.

### CARD C5.3c — 5.3.3 State Diagrams
- **Output file:** `Ch5_5.3c_StateDiagrams.md`  |  **Uses:** B4, B6, B8  |  **Notation:** Mermaid `stateDiagram-v2`.
- **Required:** SD-1 Report status lifecycle (all 8 statuses, transition guards and actors from B6); SD-2 AI analysis `ProcessingStatus` (PENDING / COMPLETED / FAILED) with retries; SD-3 DuplicateChecks `DecisionStatus` (Pending -> ConfirmedDuplicate / NotDuplicate); SD-4 TaskAssignment lifecycle using the documented timestamps (AssignedAt, StartedAt, SubmittedForVerificationAt, CompletedAt, IsActive).
- **Do not:** invent Task status values: write [MISSING INFORMATION: GAP-2] and, if needed, describe the task only through assignment milestones. Mark GAP-1 on the review-rejection edge.

### CARD C5.3d — 5.3.4 Component Diagram and 5.3.5 Deployment Diagram
- **Output file:** `Ch5_5.3d_Component_Deployment.md`  |  **Uses:** B7, B9, B11  |  **Notation:** PlantUML component and deployment diagrams.
- **Component diagram:** Angular modules (Citizen, Supervisor dashboard, Field Worker, Admin), backend components (API controllers, application layer, domain, persistence, AI client, storage, background jobs), AI Service components (NLP, CV, similarity, report generation), PostgreSQL/PostGIS, file storage, OpenStreetMap tile service, with provided/required interfaces taken from B9.
- **Deployment diagram:** nodes: client browser, application server (ASP.NET Core), AI service node, database server, file storage, external tile service; communication protocols (HTTPS, internal HTTP). Hosting provider, containerisation and job technology are undecided: use `[MISSING INFORMATION: GAP-7]` as the node details and do not name a provider.

### CARD C5.4a — 5.4 User Interface Design: principles + Citizen report-submission screens
- **Output file:** `Ch5_5.4a_UI_CitizenSubmission.md`  |  **Uses:** B1, B3, B4, B5, B9 (routes)
- **Write:** 5.4.1 UI/UX principles actually applied (Arabic RTL, simple guided steps, clear "AI Suggestion" labels with confidence, loading and error states, disabled submit until a photo is added, map pin correction) - justify each with a requirement or business rule. 5.4.2 Screen specifications for `/`, `/report/new` (photo + description; location with map), analysis loading, `/report/review`, `/report/duplicate`, `/report/success`.
- **Per screen (table):** purpose | role | data shown (source) | inputs and validation | actions | states (loading/empty/error/success) | related FR/UC | `[INSERT FIGMA EXPORT: Figure 5.4-x]`.

### CARD C5.4b — 5.4 User Interface Design: Landing, Authentication, Tracking and My Reports
- **Output file:** `Ch5_5.4b_UI_Tracking_Auth.md`  |  **Uses:** B2, B5, B9
- **Screens:** `/track`, `/track/:referenceNumber` (status timeline Submitted -> Under Review -> Assigned -> In Progress -> Resolved, citizen-visible notes only, in-app notification display), `/auth/login`, `/auth/register`, `/citizen/reports`. The notification list route is not defined: `[MISSING INFORMATION: notification screen/route]`. Use the same per-screen table as C5.4a.

### CARD C5.4c — 5.4 User Interface Design: Supervisor screens
- **Output file:** `Ch5_5.4c_UI_Supervisor.md`  |  **Uses:** B2, B5, B6, B9
- **Screens:** `/dashboard` (KPIs; overdue: GAP-4), `/dashboard/reports` (queue with filters and the "needs manual review" list), `/dashboard/reports/:id` (sections: citizen submission read-only, AI analysis results, citizen-confirmed values, assignment, reject with reason, verify evidence, reopen with reason, manual classification, notes, status history). Same per-screen table as C5.4a. Show the actions allowed per report status.

### CARD C5.4d — 5.4 User Interface Design: Field Worker and Admin screens + Navigation Map
- **Output file:** `Ch5_5.4d_UI_Worker_Admin_Navigation.md`  |  **Uses:** B2, B5, B9
- **Screens:** `/worker/tasks`, `/worker/tasks/:id` (details, start work, evidence upload before/after, completion note, submit for verification), `/admin` (users, roles, categories). Same per-screen table.
- **Navigation map:** one Mermaid `flowchart` per role (Citizen/Anonymous, Supervisor, Field Worker, Administrator) showing allowed routes and transitions (Figure 5.4.x-1...4), consistent with the route table in B9.

### CARD C5.5 — 5.5 Input/Output and Report Design
- **Output file:** `Ch5_5.5_InputOutput.md`  |  **Uses:** B4, B5, B8, B9, B14
- **Write:** 5.5.1 Inputs (Table: form | fields | validation | source FR): report submission, citizen review/confirmation, duplicate response, register/login, Supervisor forms (manual classification, assign, reject, verify, reopen, notes), Field Worker evidence form, Admin forms. 5.5.2 Outputs: AI-generated report screen, reference-number confirmation, status timeline, dashboard KPIs and queue, status history/audit trail. 5.5.3 Notifications: only the events that exist (each status change and duplicate linking); in-app only (BR-18). 5.5.4 Validation and error messages catalogue.
- **Do not:** add printable reports, PDF/Excel export or e-mail/SMS output (not approved). If the team wants "reports" in the academic sense, list the dashboard and audit outputs only.

### CARD C5.6 — 5.6 Security Design
- **Output file:** `Ch5_5.6_Security.md`  |  **Uses:** B2, B4, B7, B9, B11
- **Write:** 5.6.1 Authentication (ASP.NET Core Identity + JWT; anonymous endpoints list from B9; refresh tokens: GAP-5). 5.6.2 Authorization (RBAC roles, resource-level scoping, permission matrix from B2; scope by authority: GAP-3). 5.6.3 Password hashing (Identity default PBKDF2). 5.6.4 Data protection (HTTPS, server-side file validation, authorised access to images, no sensitive data in logs, internal notes hidden, AI Service on internal network without DB access). 5.6.5 Threat and countermeasure table (threat | measure | source). 5.6.6 Known risks and undecided measures: guessable reference numbers and anonymous abuse protection (GAP-6) written as open decisions, not as implemented features.

### CARD C5.7a — 5.7.1 API Endpoints, 5.7.2 Request/Response (JSON), 5.7.3 Frontend-Backend Communication
- **Output file:** `Ch5_5.7a_API.md`  |  **Uses:** B9, B6, B11
- **Write:** endpoint table per module (method | path | auth/role | purpose | success and error codes), a JSON request/response example for each documented endpoint (envelope from B9), versioning, pagination, error format, and communication rules (REST over HTTPS, JWT bearer token, polling of analysis-status, multipart upload for the photo and evidence).
- **Missing endpoints:** list those in GAP-10 as `[MISSING INFORMATION]`; do not invent paths.

### CARD C5.7b — 5.7.4 AI Model Integration and 5.7.5 Third-Party Services
- **Output file:** `Ch5_5.7b_AI_Integration.md`  |  **Uses:** B4, B7, B9, B11 (owners: ML + CV teams provide the model facts)
- **Write:** the orchestration (backend calls NLP and CV in parallel, fusion rule, report generation, similarity scoring; timeout 30 s; 3 retries; idempotent jobs; FAILED handling), the five AI endpoints with JSON request/response from B9, the confidence and similarity thresholds table (0.75 / 0.50 / 0.75 / 0.85), models (NLP: CAMeL-BERT mix; similarity: sentence-transformers cosine; priority: rule-based initially; CV model: `[MISSING INFORMATION: CV team]`), and the training-data strategy (team-written ~300 Arabic reports, 311 NYC/Chicago structure reference, augmentation, SemEval/HARD baseline). Third-party services: OpenStreetMap tiles, Leaflet/ngx-leaflet, browser geolocation (free, no API key).
- **ML/CV teams must supply (otherwise placeholders):** final category list, model architecture, training/evaluation results, input preprocessing. **Do not** invent accuracy figures. GAP-9 (image similarity) must be tagged.

---

## 5. Author Self-Check (before pushing your file)

- [ ] My file contains only the section(s) of my card and starts with the numbered heading.
- [ ] Every FR / NFR / UC / BR / table / status name exists in Part B or the ERD; I added no new IDs.
- [ ] No Municipal Operator, no unapproved feature, no invented number, result, date or technology.
- [ ] Numbers match: 0.75 / 0.85 / 0.50 / 100 m / 3 retries / 30 s / 10 MB / `CPX-YYYY-XXXXXX`.
- [ ] Chapter 4 explains WHAT; Chapter 5 explains HOW and cites requirement IDs.
- [ ] Every figure and table has a number, a title, a reference in the text and a short explanation; diagram code renders.
- [ ] Every open decision, missing information and conflict is tagged in the text and repeated in the Gaps & Consistency Report.
- [ ] File name follows `Ch{4|5}_{section}_{Title}.md`.

## 6. Merge Procedure (for the whole team, no single owner needed)

1. Push every file to `/docs/chapters/`. The owner of C4.4 and C4.5 freezes the FR/NFR registries first; if they add IDs, they update Part B (B14/B15) in this kit and notify the team.
2. Collect all *Gaps & Consistency Reports* into one file `CityPulse_Docs_Gaps.md`. Resolve each item **once** as a team decision, then record it in the Business Rules file (new BR-xx) and re-run only the affected cards.
3. Priority decisions to settle before the final merge: **TODO-3** (duplicate-check order), **GAP-1** (rejected verification outcome), **GAP-2** (task status values), **TODO-1/TODO-2**, **GAP-7** (job technology and hosting).
4. Final merge order: 4.1 -> 4.8, then 5.1 -> 5.7. Renumber figures/tables only at this stage, and remove all *Gaps & Consistency Report* blocks.
5. Any change to a rule, table or threshold must be made in this kit's Part B first, so every future prompt stays consistent.

---

*CityPulse AI — Chapter 4 & 5 Documentation Prompt Kit — Version 1.0 — December 2026*
