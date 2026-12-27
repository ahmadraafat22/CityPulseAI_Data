# CityPulse AI — Master Documentation Generation Prompt
# Graduation Project Report — Chapters 1–3

> **Purpose of this file:**
> This is a structured AI prompt. Use it to generate the first three chapters of the CityPulse AI
> graduation project report. All project facts, business rules, architecture decisions, and
> formatting rules are embedded here. The AI must follow every instruction exactly and produce
> academic-quality content consistent with the university template.
>
> **Project:** CityPulse AI — Urban Issue Reporting & Management Platform
> **Report type:** Bachelor of Artificial Intelligence — Graduation Project Report 1
> **Target language:** English
> **Last updated:** December 2026

---

## ══════════════════════════════════════════════
## PART A — FORMATTING & TYPOGRAPHIC RULES
## (Follow these rules for every paragraph you generate)
## ══════════════════════════════════════════════

### A.1 — Page Setup

```
Paper size:    A4 (21 cm × 29.7 cm)
Margins:       Top 2.5 cm | Bottom 2.5 cm | Left 3 cm | Right 2.5 cm
Line spacing:  Single (1.0) for all body text
Paragraph spacing after: 6 pt
Header:        Chapter title — right-aligned, 10 pt, Times New Roman
Footer:        Page number — centered, 10 pt, Times New Roman
```

### A.2 — Font Hierarchy

| Element | Font | Size | Style | Alignment |
|---|---|---|---|---|
| **Document Title (Cover page)** | Times New Roman | 18 pt | BOLD, ALL CAPS | Center |
| **Student names (Cover page)** | Times New Roman | 16 pt | Bold | Center |
| **Supervisor line (Cover page)** | Times New Roman | 14 pt | Italic | Center |
| **Submission line (Cover page)** | Times New Roman | 14 pt | Italic | Center |
| **Date (Cover page — last line)** | Times New Roman | 14 pt | Bold | Center |
| **Chapter number (e.g. CHAPTER 1)** | Times New Roman | 18 pt | BOLD, ALL CAPS | Center |
| **Chapter title (e.g. INTRODUCTION)** | Times New Roman | 18 pt | BOLD, ALL CAPS | Center |
| **Section heading (e.g. 1.1 Problem Statement)** | Times New Roman | 16 pt | Bold | Justified |
| **Sub-section heading (e.g. 1.3.1 Objectives)** | Times New Roman | 14 pt | Bold | Justified |
| **Body text (all paragraphs)** | Times New Roman | 12 pt | Regular | Justified |
| **Figure captions** | Times New Roman | 11 pt | Bold | Center |
| **Table captions** | Times New Roman | 11 pt | Bold | Center |
| **Table body text** | Times New Roman | 11 pt | Regular | Center or Left |
| **Footnotes / Endnotes** | Times New Roman | 10 pt | Regular | Justified |
| **Header / Footer** | Times New Roman | 10 pt | Regular | Center (footer) / Right (header) |
| **Code blocks / technical strings** | Courier New | 10 pt | Regular | Left |
| **Abstract heading** | Times New Roman | 18 pt | BOLD, ALL CAPS | Center |
| **Acknowledgment heading** | Times New Roman | 18 pt | BOLD, ALL CAPS | Center |
| **Table of Contents heading** | Times New Roman | 18 pt | BOLD, ALL CAPS | Center |
| **List of Figures / Tables headings** | Times New Roman | 18 pt | BOLD, ALL CAPS | Center |
| **References heading** | Times New Roman | 18 pt | BOLD, ALL CAPS | Center |
| **Appendix heading** | Times New Roman | 18 pt | BOLD, ALL CAPS | Center |

> **Critical rule:** Do NOT use any font other than Times New Roman for prose and headings, and
> Courier New only for inline code or technical identifiers. Sans-serif fonts (Arial, Calibri) are
> not permitted unless a figure diagram requires them internally.

### A.3 — Numbering Conventions

```
Chapter headings:    CHAPTER 1, CHAPTER 2, CHAPTER 3
Section numbering:   1.1 / 1.2 / 2.1 / 2.2  (bold, 16 pt)
Sub-section:         1.1.1 / 1.1.2           (bold, 14 pt)
Sub-sub-section:     1.1.1.1 (avoid if possible — use prose instead)
```

### A.4 — Figures Rules

```
Placement:   Insert figure immediately after the first paragraph that references it.
Caption:     Below the figure. Format: "Figure X.Y: Caption text"
             where X = chapter number, Y = sequential figure number within chapter.
Numbering:   Restart count per chapter. Figure 1.1, Figure 1.2 ... Figure 2.1, Figure 2.2 ...
Alignment:   Figure and caption both centered.
Font:        Caption — Times New Roman, 11 pt, Bold, Centered.
Reference:   Every figure MUST be cited in the text before it appears:
             "... as shown in Figure 1.1 ..." or "(see Figure 2.3)"
Prohibited:  Screenshots and photographs of screens — do NOT use.
             All figures must be clean diagrams (block diagrams, flowcharts, UML, ER).
List:        Every figure must appear in the "List of Figures" page with its full caption and page number.
```

### A.5 — Tables Rules

```
Caption:     Above the table. Format: "Table X.Y: Caption text"
             where X = chapter number, Y = sequential table number within chapter.
Numbering:   Restart count per chapter.
Alignment:   Caption centered above; table itself can be centered on page.
Font:        Caption — Times New Roman, 11 pt, Bold, Center.
             Table content — Times New Roman, 11 pt, Regular.
Header row:  Bold. Light grey shading (#D9D9D9) acceptable.
Reference:   Every table MUST be cited in the text: "... as shown in Table 1.1 ..."
List:        Every table must appear in the "List of Tables" page.
```

### A.6 — References / Citations Rules (IEEE Format)

```
Citation style:   IEEE — numeric in-text citations: [1], [2], [1], [3]
In-text format:   "According to [1], ..." or "... has been studied in [2][3]."
Reference list:   Numbered list at end of document, ordered by first appearance.
Placement:        "REFERENCES" section after Chapter 6 (or after Chapter 3 for Report 1).
```

**IEEE Reference Formats:**

```
Journal article:
[N] A. Author and B. Author, "Title of article," Name of Journal,
    vol. XX, no. Y, pp. ZZ–ZZ, Month Year. doi: XX.XXXX/XXXX

Conference paper:
[N] A. Author, "Title of paper," in Proc. Conference Name (ABBREV.),
    City, Country, Year, pp. ZZ–ZZ.

Book:
[N] A. Author, Title of Book, Nth ed. City, Country: Publisher, Year, pp. ZZ–ZZ.

Book chapter:
[N] A. Author, "Chapter title," in Book Title, Ed. Name, Ed.
    City: Publisher, Year, pp. ZZ–ZZ.

Website / Online source:
[N] Author or Organization, "Title of page," Website Name. [Online].
    Available: URL. [Accessed: Day Month Year].
```

> **Rule:** Every reference in the list MUST be cited at least once in the text.
> Do not include references that are not cited. Use [N] numbers consistently.

### A.7 — Equations

```
Numbering:  Right-aligned number in parentheses: (1.1), (1.2), (2.1)
Font:       Use standard mathematical notation. If typeset as text: Times New Roman 12 pt Italic.
Reference:  "... as given in Equation (1.1) ..."
```

### A.8 — Lists and Bullet Points

```
Bullet style:   Use actual bullet characters (•) — never typed manually with a hyphen or asterisk.
Numbered list:  Arabic numerals with period (1. 2. 3.)
Indentation:    0.5 cm from left margin for first level; 1 cm for second level.
Font:           Body text size — Times New Roman 12 pt.
No bullet for single-item lists — write as prose.
```

### A.9 — Spacing and Page Breaks

```
Before chapter title:   Start each chapter on a new page (page break).
Before section heading: 12 pt space above.
After section heading:  6 pt space below.
Paragraph spacing:      Single line. 6 pt after paragraph (no blank lines between paragraphs).
Table / Figure spacing: 6 pt before and 12 pt after.
```

### A.10 — Cover Page Rules

```
Line 1:  Institution name (if required by university — leave placeholder: [University Name])
Line 2:  Faculty / Department (placeholder: [Faculty of Artificial Intelligence])
Gap
Line 3:  PROJECT NAME — "CITYPULSE AI" — 18 pt, BOLD, ALL CAPS, Centered
Gap
Line 4–8: Student names — 16 pt, Bold, Centered (one per line)
Gap
Line 9:  "Supervised By" — 14 pt, Italic, Centered
Line 10: Supervisor name — 16 pt, Bold, Centered (use Dr./Prof./Engr. — NOT Mr./Ms./Sir)
Gap
Line 11: "Submitted for the partial fulfillment of Bachelor of Artificial Intelligence Degree."
         — 14 pt, Italic, Centered
Gap (pushed to bottom of page):
Line 12: "DECEMBER 2026" — 14 pt, Bold, Centered (last line of page)
```

---

## ══════════════════════════════════════════════
## PART B — PROJECT FACTS (Source of Truth)
## (Use ONLY these facts — do not invent or add information)
## ══════════════════════════════════════════════

### B.1 — Project Identity

```
Project name:        CityPulse AI
Type:                Urban Issue Reporting & Management Platform
Domain:              Smart city / e-government / AI-assisted civic services
Report version:      2.0 — MVP (December 2026)
Target country/city: Egypt (references to Egyptian urban context are appropriate)
Platform:            Web application only (no native mobile app in MVP)
Language of reports: Arabic — with RTL UI support
University degree:   Bachelor of Artificial Intelligence
```

### B.2 — Team Composition

```
Total members:    10
Branches:
  - Backend (.NET):         3 members  — ASP.NET Core, EF Core, PostgreSQL, REST API
  - AI / NLP (ML):          3 members  — Python, FastAPI, AraBERT, CAMeL-BERT, NLP
  - Computer Vision (CV):   1 member   — Python, image classification
  - Frontend:               3 members  — Angular, Leaflet.js, ngx-leaflet, OpenStreetMap
```

### B.3 — Problem Statement Facts

The following are confirmed facts from UX research. Use them when writing the problem statement:

- Citizens in Egyptian cities have no clear, unified digital channel to report public space issues
  such as potholes, broken traffic signals, standing water, and waste accumulation.
- Based on a survey of 29 respondents, current citizen behavior includes:
  contacting the responsible authority directly (inefficient), posting on social media (untracked),
  or simply ignoring the problem.
- Root cause: absence of a transparent and reliable reporting channel.
- Citizens do not know which government department is responsible for each type of issue.
- Citizens have no visibility into whether their reports have been acted on.

### B.4 — Proposed System Overview

CityPulse AI is a web-based platform that:

1. Allows citizens to report public space issues by uploading a photo and writing an Arabic
   description — without needing to create an account.
2. Uses AI (NLP + Computer Vision) to automatically classify the issue, suggest a priority level,
   identify the responsible authority, and generate a structured report summary.
3. Presents the AI-generated report to the citizen for review and optional editing before final
   submission.
4. Detects duplicate reports using geographic proximity (100 m radius) and text/image similarity
   scoring (cosine similarity via Arabic sentence embeddings).
5. Assigns a unique Reference Number (format: CPX-YYYY-XXXXXX) so the citizen can track
   the report's status without an account.
6. Routes confirmed reports to a Supervisor who assigns work to Field Workers.
7. Field Workers execute the job, upload evidence photos, and the Supervisor verifies resolution.

### B.5 — System Architecture (for diagrams and descriptions)

```
Layer 1: Angular Frontend (Web)
         → Citizen App | Supervisor Dashboard | Field Worker Interface | Admin Panel

Layer 2: ASP.NET Core Backend API (.NET 8, C# 12)
         → Single source of truth: Auth, Business Logic, Database, Background Jobs
         → Only layer that reads/writes PostgreSQL

Layer 3: Python AI Services (FastAPI) — Advisory only, zero DB access
         → NLP Service: Arabic text classification (CAMeL-BERT)
         → CV Service:  Image classification (every report — photos are mandatory)
         → Similarity:  Cosine similarity via Arabic sentence transformers
         → Report Gen:  Generates summary, authority suggestion, priority

Layer 4: PostgreSQL 15 + PostGIS extension
         → Coordinate system: SRID 4326 (WGS84)
         → Spatial queries: ST_DWithin for duplicate geographic search
```

**Key architecture rule:** Python AI service has ZERO direct database access.
.NET backend is the sole gateway between AI services and the database.

### B.6 — Technology Stack (confirmed decisions)

| Component | Technology | Reason |
|---|---|---|
| Backend framework | ASP.NET Core 8 | Team expertise in .NET |
| Backend language | C# 12 | Existing team knowledge |
| ORM | EF Core 8 + Npgsql (Code First) | Familiar EF Core pattern |
| Auth | ASP.NET Core Identity + JWT | Standard .NET identity |
| Background jobs | Hangfire / .NET BackgroundService | Idempotent job queuing |
| Database | PostgreSQL 15 | PostGIS support for geospatial |
| Spatial extension | PostGIS + NetTopologySuite | ST_DWithin duplicate search |
| AI framework | Python FastAPI | Lightweight, async AI serving |
| NLP model | CAMeL-Lab/bert-base-arabic-camelbert-mix | Purpose-built for Arabic NLP |
| CV model | To be determined by CV team | Image classification |
| Similarity | sentence-transformers + cosine similarity | Arabic semantic similarity |
| Frontend | Angular (latest stable) | Team frontend expertise |
| Map library | Leaflet.js + ngx-leaflet | Free, 42k+ GitHub stars |
| Map tiles | OpenStreetMap | 100% free, no API key required |
| GPS | browser navigator.geolocation | Built-in, no external service |
| API documentation | Swagger / OpenAPI | Auto-generated from day one |

**Explicitly NOT used:** Google Maps API (paid, unnecessary for MVP).

### B.7 — User Roles (confirmed — Operator role removed)

| Role | Description |
|---|---|
| **Citizen** | Submits reports (with or without account), tracks by reference number |
| **Field Worker** | Executes assigned tasks, uploads evidence photos |
| **Supervisor** | Assigns reports to workers, verifies resolutions, handles AI failures |
| **Admin** | Manages users, roles, and issue categories |

> **Important:** The Municipal Operator role was removed from the system (BR-14, December 2026).
> AI generates the structured report; the citizen reviews and confirms it.
> The Supervisor only handles exceptions (AI failure cases) and task assignment.

### B.8 — Report Submission Flow (confirmed)

```
Step 1: Citizen uploads photo (MANDATORY) + writes Arabic description + marks location on map
Step 2: Backend saves Draft, enqueues AI Analysis Job, returns HTTP 202 + draftId
Step 3: AI analyzes text (NLP) and image (CV) in parallel
        → Fusion rule: if both agree → use agreed category;
                       if disagree → use higher confidence result;
                       if one fails → use the other, log failure
Step 4: AI generates: suggested category, priority, authority, summary
Step 5: Frontend shows AI-Generated Report to citizen — all fields editable
        (labeled "AI Suggestion" with confidence %)
Step 6a (if duplicate score 0.75–0.85): citizen shown "Similar report found — same issue?"
         → Yes: linked as duplicate  |  No: proceeds as independent report
Step 6b (if duplicate score > 0.85): auto-linked, citizen notified
Step 7: Citizen confirms (optionally edits category, priority, authority, summary)
Step 8: Backend saves confirmed values, generates Reference Number (CPX-YYYY-XXXXXX)
Step 9: Success screen shows Reference Number — citizen saves it for tracking
```

### B.9 — Report Status Lifecycle (confirmed transitions)

```
Draft          → Submitted    (System, after citizen confirms)
Submitted      → Under Review (System, automatic)
Under Review   → Assigned     (Supervisor — must specify Field Worker)
Under Review   → Rejected     (Supervisor — written reason REQUIRED)
Assigned       → In Progress  (Field Worker)
In Progress    → Resolved     (Supervisor — after verifying evidence)
Resolved       → Reopened     (Supervisor — written reason REQUIRED)
Reopened       → Under Review (System, automatic)
```

Rule: Every transition creates a StatusHistory record (actor, timestamp, reason).
Rule: No status skipping is permitted.

### B.10 — Duplicate Detection Logic (confirmed)

```
Geographic search:  ST_DWithin(location, newLocation, 100 meters)
Category filter:    confirmed_category must match
Status filter:      status NOT IN ('Resolved', 'Rejected')
Similarity scoring: cosine similarity via Arabic sentence embeddings

Thresholds:
  score > 0.85     → Auto-link as duplicate (DuplicateLinks, method="auto")
  0.75 ≤ score ≤ 0.85  → Ask citizen: "Same issue?" [Yes/No]
  score < 0.75     → Independent report, no action

Rule: No report is ever deleted — only linked.
Rule: Thresholds are configurable in backend settings after real-world testing.
```

### B.11 — AI Confidence Thresholds

```
confidence ≥ 0.75    → Show suggestion normally to citizen
0.50 ≤ confidence < 0.75  → Show suggestion with low-confidence warning label
confidence < 0.50    → Flag for Supervisor manual review; not shown to citizen
```

### B.12 — Key Business Rules (non-negotiable)

1. Photos are MANDATORY. No report can be submitted without at least one photo.
2. AI has ZERO direct database access. .NET backend is the sole gateway.
3. Original citizen data (photo, description, location) is NEVER modified after confirmation.
4. No report is ever automatically deleted. Duplicates are linked, not removed.
5. Every status change creates a StatusHistory record (actor, timestamp, optional reason).
6. Rejection and Reopening require a written reason — enforced at backend.
7. AI failure does NOT stop report submission. Report is saved and queued for Supervisor.
8. Citizens can track their report with only the Reference Number — no login required.
9. Internal notes (Supervisor/Worker) are NEVER shown to citizens.
10. The Municipal Operator role does not exist in the system.

### B.13 — Database Key Fields (for ER diagram descriptions)

**Reports table (key fields):**
```
Id                  UUID PRIMARY KEY
ReferenceNumber     VARCHAR(20) UNIQUE NOT NULL  -- CPX-2026-004821
Description         TEXT NOT NULL                -- Original, immutable after confirmation
LocationDescription TEXT NOT NULL                -- Citizen text description of location
Location            GEOMETRY(Point, 4326)        -- PostGIS spatial point
Latitude            FLOAT
Longitude           FLOAT
MediaPath           TEXT NOT NULL                -- Photo required
Status              VARCHAR(30)                  -- Current lifecycle status
AiSuggestedCategory VARCHAR(50)                  -- AI's original suggestion (stored permanently)
ConfirmedCategory   VARCHAR(50)                  -- Citizen's final confirmed choice
CitizenEdited       BOOLEAN DEFAULT FALSE        -- Did citizen change AI suggestion?
ConfirmedPriority   VARCHAR(20)
ConfirmedAuthority  TEXT
CitizenId           UUID NULL                    -- NULL = anonymous submission
AssignedToId        UUID NULL
CreatedAt           TIMESTAMPTZ
UpdatedAt           TIMESTAMPTZ
```

**AIAnalysis table (key fields):**
```
Id                    UUID PRIMARY KEY
ReportId              UUID REFERENCES Reports (UNIQUE)
NlpCategory           VARCHAR(50)
NlpConfidence         FLOAT
CvCategory            VARCHAR(50)
CvConfidence          FLOAT
FinalSuggestedCategory VARCHAR(50)
SuggestedPriority     VARCHAR(20)
SuggestedAuthority    TEXT
GeneratedSummary      TEXT
ProcessingStatus      VARCHAR(20)   -- PENDING | COMPLETED | FAILED
ModelName             TEXT
ModelVersion          TEXT
AttemptCount          INT DEFAULT 0
LastError             TEXT
ProcessedAt           TIMESTAMPTZ
```

**Other tables:** DuplicateLinks, StatusHistory, CompletionEvidence, Users.

### B.14 — API Endpoints (key endpoints for documentation)

```
Anonymous (no auth required):
  POST   /api/reports/draft                       -- Submit draft
  GET    /api/reports/{draftId}/analysis-status   -- Poll AI status
  POST   /api/reports/{draftId}/confirm           -- Citizen confirms report
  POST   /api/reports/{draftId}/duplicate-response -- Citizen answers duplicate question
  GET    /api/reports/track/{referenceNumber}      -- Track by reference number
  POST   /api/auth/register                       -- Register
  POST   /api/auth/login                          -- Login → JWT

Supervisor (JWT required):
  GET    /api/reports                             -- Report queue
  PUT    /api/reports/{id}/status                 -- Update status
  PUT    /api/reports/{id}/assign                 -- Assign to field worker

Field Worker (JWT required):
  GET    /api/tasks                               -- My assigned tasks
  POST   /api/tasks/{id}/progress                 -- Update progress
  POST   /api/tasks/{id}/evidence                 -- Submit evidence photos

Admin (JWT required):
  GET/POST       /api/admin/users                 -- Manage users
  PUT            /api/admin/users/{id}/role        -- Update user role
  GET/POST/PUT   /api/admin/categories             -- Manage categories
```

### B.15 — Competing / Related Systems (for Chapter 2)

| System | Country | Strength | Limitation relevant to CityPulse |
|---|---|---|---|
| FixMyStreet (mySociety) | UK | Simple report flow, transparent status | English only, no AI classification, no Arabic NLP |
| SeeClickFix | USA | Operational workflow, government integration | No AI, English-centric, paid SaaS |
| Snap Send Solve | Australia | Strong mobile photo flow | No AI-generated report review, no Arabic support |
| 311 Systems (NYC/Chicago) | USA | Mature categorization and routing | Phone/portal-based, no AI, not adaptable for Arabic |

### B.16 — Dataset Strategy (for Chapter 1 Methodology and Chapter 2)

| Dataset source | Purpose |
|---|---|
| Team-generated Arabic reports (~300 samples) | Gold standard labeled training data (10 members × 30 reports each) |
| 311 NYC / Chicago Open Data | Category taxonomy and priority structure reference |
| GPT/Claude-generated Arabic samples | Data augmentation to increase training variety |
| SemEval Arabic NLP datasets | Classification baseline evaluation |
| HARD (Hotel Arabic Reviews Dataset) | Arabic NLP benchmarking |

### B.17 — Success Metrics (for Chapter 1 Objectives)

| Metric | Target |
|---|---|
| Report submission completion rate | ≥ 80% in usability testing |
| AI classification accuracy (before citizen edit) | ≥ 70% |
| Citizen edit rate (tracks AI accuracy gaps) | Measured, used for model improvement |
| Report visible to Supervisor after submission | ≤ 60 seconds |
| System resilience when AI fails | 100% — no report lost |

### B.18 — Development Methodology

```
Methodology:  Agile Scrum — 2-week sprints
Total sprints: 7 (Sprint 0 = setup, Sprints 1–7 = development + testing)

Sprint 0: Repo, DB schema, Swagger, Git branches, Postman
Sprint 1: Auth, anonymous report submission, photo upload, location
Sprint 2: AI pipeline, generated report display, citizen review flow
Sprint 3: Duplicate detection, citizen confirmation, reference tracking
Sprint 4: Supervisor dashboard, assignment, field worker interface
Sprint 5: Evidence upload, resolution flow, in-app notifications
Sprint 6: Admin panel, analytics, failed AI queue
Sprint 7: Integration testing, bug fixes, demo preparation

Version control: Git — branch naming: feature/BE-*, feature/FE-*, feature/AI-*, bugfix/*
Integration branch: develop  |  Production branch: main (protected)
PR rules: target develop only, 1 reviewer minimum, Swagger updated before merge
```

### B.19 — Non-Functional Requirements

```
Security:
  - HTTPS required in all environments
  - JWT authentication for all protected endpoints
  - Resource-scoping: Citizen sees own reports only; Worker sees assigned tasks only
  - Server-side MIME type validation on photo upload (not extension only)
  - AI service accessible only on internal network — not publicly exposed
  - Anonymous reference numbers use CPX-YYYY-XXXXXX format (sequential)

Performance:
  - Report visible to Supervisor within 60 seconds of citizen confirmation
  - AI analysis timeout: 30 seconds per service call
  - AI job retries: maximum 3 attempts with exponential backoff

Reliability:
  - AI failure must not block or delete any report
  - Report persisted before AI processing begins (Draft state)
  - Zero data loss requirement

Usability:
  - Full Arabic RTL layout in citizen-facing interfaces
  - No login required to submit a report or track it by reference number
  - Photo upload required — submit button disabled until photo is attached
  - AI suggestions always labeled "AI Suggestion" with confidence percentage
  - Every AI field editable by citizen before confirmation

Scalability:
  - Pagination on all list endpoints (?page=1&pageSize=20)
  - Background job queue (Hangfire) for AI processing — decoupled from HTTP request
```

---

## ══════════════════════════════════════════════
## PART C — CHAPTER GENERATION INSTRUCTIONS
## ══════════════════════════════════════════════

> **To the AI generating the report:**
> Generate each chapter section by section, in order.
> Do not summarize or abbreviate — write complete, academic-quality prose.
> Every claim must be traceable to the facts in Part B.
> Do NOT invent features, technologies, team members, or survey numbers beyond what is stated.
> Write in formal academic English. No colloquial language. No bullet-point-only sections —
> bullets must be embedded in paragraphs or used only for lists of 4+ parallel items.

---

### CHAPTER 1: INTRODUCTION

**Generate the following sections in order:**

---

#### 1.0 Introduction (Preamble paragraph)

Write 2–3 paragraphs that:
- Introduce the problem domain: urban infrastructure management and citizen-government communication in Egyptian cities.
- State that smart cities increasingly rely on digital platforms to bridge the gap between citizens and municipal services.
- Briefly introduce CityPulse AI as a web-based AI-powered reporting platform.
- End with a sentence outlining how the rest of Chapter 1 is organized.

---

#### 1.1 Problem Domain

Write 2–3 paragraphs covering:
- The domain: public space management and urban issue reporting.
- Urban infrastructure degradation problems (potholes, broken signals, flooding, waste) and their impact on citizen quality of life.
- The gap between citizen awareness of problems and government response capacity.
- The role of AI and NLP in automating report classification in low-resource languages, specifically Arabic.

---

#### 1.2 Problem Statement

Write 2 paragraphs that:
- State the specific problem: citizens lack a unified, transparent, digital channel to report urban issues and track resolution.
- Reference the survey finding: 29 respondents were surveyed; behaviors include direct contact, social media, or ignoring the problem.
- Identify the three barriers: (1) citizens do not know the responsible authority; (2) no trust that reports are acted on; (3) no accessible reporting interface.
- State the consequence: underreported infrastructure degradation, slow municipal response, reduced citizen trust.

---

#### 1.3 Proposed System

Write 2 paragraphs giving a concise overview of CityPulse AI:
- A citizen submits a photo (mandatory) and Arabic description.
- AI (NLP + CV) classifies the issue, suggests a category, priority, and responsible authority, and generates a structured report summary.
- The citizen reviews the AI-generated report, edits if necessary, and confirms.
- The system assigns a unique Reference Number for anonymous tracking.
- A Supervisor assigns the report to a Field Worker. The Field Worker resolves the issue and uploads evidence. The Supervisor verifies.
- The citizen can track the full status timeline using only the Reference Number — no account required.

---

#### 1.3.1 Aims and Objectives

Write a short introductory sentence, then list as a numbered list:

**General Objective:**
To develop an AI-powered web platform that enables Egyptian citizens to report urban public space issues in Arabic, receive AI-assisted report classification, and track resolution — without requiring a government intermediary for every report.

**Specific Objectives:**
1. To implement an Arabic NLP model (CAMeL-BERT) capable of classifying urban issue reports into predefined categories with ≥ 70% accuracy before citizen correction.
2. To implement a Computer Vision model that classifies uploaded issue photos and complements the NLP analysis.
3. To design and implement an AI report generation module that produces a structured summary (category, priority, authority, description summary) for citizen review and confirmation.
4. To build a duplicate detection system using geospatial proximity (PostGIS, 100 m radius) and Arabic text similarity (cosine similarity) with automated and citizen-confirmed linking thresholds.
5. To develop a full report lifecycle management system with role-based access control for Citizens, Field Workers, Supervisors, and Administrators.
6. To support anonymous report submission and tracking via unique Reference Numbers (CPX-YYYY-XXXXXX).
7. To deliver a complete web application (Angular frontend + .NET backend + Python AI services) as a functional MVP.

---

#### 1.3.2 Proposed System Features

Write as a numbered list with a one-sentence description for each feature:

1. **Anonymous Report Submission** — Citizens can report without creating an account; identity is optional.
2. **Mandatory Photo Upload with CV Analysis** — Every report requires at least one photo, analyzed by the CV model on every submission.
3. **Arabic NLP Classification** — Reports are classified automatically from the Arabic description using CAMeL-BERT.
4. **AI-Generated Report Review** — Citizens see a fully structured report generated by AI, with all fields editable before confirmation.
5. **Intelligent Duplicate Detection** — Geospatial and semantic similarity scoring detects duplicate reports; auto-linking above 0.85 threshold, citizen confirmation between 0.75 and 0.85.
6. **Unique Reference Number Tracking** — Every confirmed report receives a CPX-YYYY-XXXXXX number for anonymous status tracking.
7. **Report Status Timeline** — Citizens see a full history: Submitted → Under Review → Assigned → In Progress → Resolved.
8. **Supervisor Dashboard** — Supervisors manage the report queue, assign Field Workers, verify resolutions, and handle AI failure cases.
9. **Field Worker Task Interface** — Workers see only their assigned tasks, update status, and upload evidence photos.
10. **In-App Notifications** — Status changes trigger in-application notifications; SMS/email deferred to post-MVP.
11. **Admin Panel** — Administrators manage user accounts, roles, and issue categories.
12. **Operational Analytics** — Supervisors and Admins see KPI dashboards: open reports, by-category charts, overdue alerts.
13. **Audit Trail** — Every status transition is permanently logged with actor identity, timestamp, and reason.
14. **AI Failure Resilience** — Reports are never lost when AI fails; they enter a Supervisor manual review queue.

---

#### 1.4 Project Methodology

Write 2–3 paragraphs describing:
- The chosen methodology: Agile Scrum with 2-week sprints.
- Why Agile was chosen: multi-team collaboration (Backend, AI/NLP, CV, Frontend), evolving requirements (Operator role was removed in v2.0 during planning), need for iterative integration testing.
- Brief sprint breakdown (Sprint 0 through Sprint 7) — reference B.18 for content.
- Dataset creation strategy: team generates 300 labeled Arabic report samples (10 members × 30 each), augmented with Open Data and AI-generated samples — reference B.16.

---

#### 1.5 Resource Requirement

Write as a table or prose covering:

**Human Resources:**
- 10-member team across 4 branches (Backend .NET ×3, AI/NLP ×3, Computer Vision ×1, Frontend ×3)
- Each team member contributes to dataset generation (30 labeled Arabic reports per member)

**Software Resources:**
- .NET 8 SDK, Visual Studio / VS Code, Entity Framework Core, Npgsql
- Python 3.11+, FastAPI, PyTorch, Transformers (HuggingFace), sentence-transformers
- Angular CLI, Node.js, Leaflet.js, ngx-leaflet
- PostgreSQL 15 with PostGIS extension
- Hangfire (background jobs)
- Swagger / OpenAPI
- Git / GitHub for version control
- Postman for API testing

**Hardware / Infrastructure:**
- Development: team laptops (personal)
- Database server: PostgreSQL hosted locally or cloud-hosted (e.g. Railway, Neon, or similar)
- AI model serving: Python FastAPI server (local or cloud)

**External Services (Free / Open Source):**
- OpenStreetMap tiles (free, no API key)
- HuggingFace model hub (free for open-source model download)
- CAMeL-Lab Arabic NLP models (open access)

---

#### 1.6 Report Layout

Write one paragraph per chapter (Chapters 1–6) describing what each chapter contains.
Follow the standard structure from the university template:
- Chapter 1: Introduction (this chapter)
- Chapter 2: Background and Literature Review
- Chapter 3: Software Requirements Specification
- Chapter 4: Software Design
- Chapter 5: System Implementation and Validation (Report 2 only)
- Chapter 6: Conclusion and Future Work

---

### CHAPTER 2: BACKGROUND / EXISTING WORK

**Generate the following sections in order:**

---

#### 2.0 Introduction

One paragraph introducing what Chapter 2 covers:
- Review of relevant background concepts (Arabic NLP, CV for urban issues, duplicate detection).
- Survey of existing urban issue reporting systems.
- Identification of their limitations.
- Explanation of how CityPulse AI differs and what gap it fills.

---

#### 2.1 Overview of Existing Systems

Write a detailed sub-section for each of the four systems below (reference B.15 for details).
For each system, write 1–2 paragraphs covering: what it is, how it works, what it does well.

Systems to cover:
1. **FixMyStreet** (mySociety, UK)
2. **SeeClickFix** (USA)
3. **Snap Send Solve** (Australia)
4. **311 Systems** (NYC / Chicago, USA)

After the four sub-sections, include a comparison table (Table 2.1) with columns:
System | Country | AI Classification | Arabic Support | Anonymous Reporting | Duplicate Detection | Open Source

---

#### 2.2 Limitations of Existing Systems

Write 2–3 paragraphs identifying the shared limitations of the reviewed systems:
1. None support Arabic language or RTL interfaces natively.
2. None use AI/NLP to automatically classify reports in a low-resource language context.
3. None generate a structured AI report for citizen review before submission.
4. None implement semantic duplicate detection using NLP similarity scoring.
5. Most require user accounts, excluding anonymous citizens.
6. Most rely on a human operator to review every report — not scalable.

---

#### 2.3 Innovations of Our Project

Write 2–3 paragraphs describing what CityPulse AI brings that existing systems do not:
1. First-of-kind Arabic NLP + CV dual-analysis pipeline for automatic issue classification.
2. AI-generated citizen-review report: citizen confirms or edits the AI output — no specialist operator needed for routine reports.
3. Semantic + geospatial duplicate detection with both automated threshold and citizen-confirmation middle ground.
4. Anonymous submission with Reference Number tracking — no account barrier.
5. Full report lifecycle with audit trail designed for Egyptian urban context.

---

#### 2.4 Background Concepts (Literature Review)

Generate sub-sections for the following topics.
Each sub-section should be 2–3 paragraphs with appropriate IEEE-formatted placeholder references [1], [2], etc.
The team will fill in real references; write [CITE] where a citation is needed.

Sub-sections:

**2.4.1 Arabic Natural Language Processing (Arabic NLP)**
- Challenge of Arabic NLP: morphological complexity, dialectal variation, absence of diacritics.
- Transformer-based models: BERT architecture, AraBERT [CITE], CAMeL-BERT [CITE].
- Sentence-level embeddings for semantic similarity tasks [CITE].

**2.4.2 Computer Vision for Urban Issue Detection**
- Image classification using CNN and transformer-based CV models.
- Applications of CV to infrastructure monitoring and damage detection [CITE].
- Role of CV in complementing NLP for multi-modal report classification [CITE].

**2.4.3 Duplicate Detection and Semantic Similarity**
- Cosine similarity and sentence embeddings for near-duplicate text detection [CITE].
- Geospatial proximity filtering using PostGIS and ST_DWithin [CITE].
- Combining textual and geographic similarity for event deduplication [CITE].

**2.4.4 Citizen-Centric e-Government Platforms**
- Role of digital civic platforms in smart city initiatives [CITE].
- Citizen engagement and trust in government services through transparency [CITE].
- Mobile-first and anonymous reporting trends in public sector applications [CITE].

---

### CHAPTER 3: SOFTWARE REQUIREMENTS SPECIFICATION (SRS)

**Generate the following sections in order:**

---

#### 3.1 Introduction

##### 3.1.1 Purpose

Write 1 paragraph:
This document specifies the software requirements for CityPulse AI version 2.0 — the MVP.
It defines functional and non-functional requirements, user roles, system features, and business rules.
Audience: Backend, Frontend, AI/NLP, and CV development teams.

##### 3.1.2 Document Conventions

Write 1 paragraph:
- Body text: Times New Roman 12 pt, Justified, Single line spacing.
- Requirements are identified with unique codes: FR-01, FR-02 (Functional); NFR-01 (Non-Functional); BR-01 (Business Rule).
- Priority notation: [High], [Medium], [Low].
- Status notation: ✅ Decided | 🔄 Pending | 🔴 Removed.

##### 3.1.3 Intended Audience and Reading Suggestions

Write 1 paragraph naming: Backend developers (focus §3.4, §3.5, §3.8); Frontend developers (focus §3.3.1, §3.4); AI/ML team (focus §3.4 — AI features, §3.5); CV team (focus §3.4.3); Supervisor/Admin users (focus §3.2.3, §3.4); Project supervisor/examiner (read all chapters in order).

##### 3.1.4 Product Scope

Write 1–2 paragraphs: CityPulse AI is a web platform for urban issue reporting in Egypt, targeting Arabic-speaking citizens. Scope includes: citizen reporting flow, AI classification and report generation, duplicate detection, anonymous tracking, Supervisor assignment workflow, Field Worker task management, and Admin panel. Out of scope for MVP: native mobile app, SMS/email notifications, public map of all reports, SLA timers, predictive hotspot analysis.

##### 3.1.5 References

Write a placeholder IEEE reference list for Chapter 3:
[1] [CITE — FixMyStreet paper or website]
[2] [CITE — SeeClickFix documentation]
[3] [CITE — Arabic NLP / CAMeL-BERT paper]
[4] [CITE — Sentence-transformers / cosine similarity paper]
[5] [CITE — PostGIS documentation]
[6] [CITE — ASP.NET Core Identity documentation]
(Team to complete with real sources.)

---

#### 3.2 Overall Description

##### 3.2.1 Product Perspective

Write 2 paragraphs:
- CityPulse AI is a new, self-contained web system. It does not replace a specific existing system but fills a gap in Egyptian urban management.
- Describe the 4-layer architecture diagram (reference B.5) and the relationship between Angular, .NET, Python AI services, and PostgreSQL.
- Include a reference to Figure 3.1 (System Architecture Block Diagram — to be drawn).

##### 3.2.2 Product Functions (Use Cases Summary)

Write a brief introduction, then list the primary use cases by actor:

**Citizen:**
- UC-01: Submit urban issue report (anonymous or authenticated)
- UC-02: Review and edit AI-generated report before confirmation
- UC-03: Respond to duplicate detection question
- UC-04: Track report status by Reference Number

**Field Worker:**
- UC-05: View assigned tasks
- UC-06: Update task progress status
- UC-07: Submit completion evidence (photos + note)

**Supervisor:**
- UC-08: View report queue with filters
- UC-09: Assign report to Field Worker
- UC-10: Verify report resolution
- UC-11: Handle AI-failed reports (manual classification)
- UC-12: Reopen resolved report

**Admin:**
- UC-13: Manage user accounts and roles
- UC-14: Manage issue categories

##### 3.2.3 User Classes and Characteristics

Write a brief description for each of the 4 roles (reference B.7):
- Citizen: low technical expertise assumed; must be able to submit with no account; Arabic-speaking.
- Field Worker: moderate technical expertise; uses task list and photo upload; works via mobile browser.
- Supervisor: moderate-to-high technical expertise; uses dashboard; makes assignment and verification decisions.
- Admin: high technical expertise; manages system configuration.

##### 3.2.4 Operating Environment

Write 1 paragraph:
- Client: modern web browser (Chrome, Firefox, Edge, Safari) — no native app.
- Server: Linux-compatible hosting (Ubuntu 22.04 recommended) for .NET and Python services.
- Database: PostgreSQL 15 with PostGIS extension.
- Network: HTTPS required. AI service accessible only on internal network.
- Minimum client requirements: internet connection, camera access (for photo upload), GPS/location permission (optional for auto-detect).

##### 3.2.5 Design and Implementation Constraints

List the following (from confirmed project decisions):
1. Photos are mandatory — backend rejects submissions without a valid image (MIME type checked server-side).
2. The AI service has zero direct database access.
3. All report descriptions must be in Arabic — RTL layout required.
4. Map implementation must use Leaflet.js + OpenStreetMap only (no Google Maps API).
5. Database must use PostgreSQL with PostGIS (no alternative database acceptable).
6. Code-First approach with EF Core Migrations — no manual SQL schema scripts.
7. Coordinate system: SRID 4326 (WGS84) — no other CRS.
8. JWT tokens required for all authenticated endpoints; anonymous endpoints explicitly marked [AllowAnonymous].

##### 3.2.6 User Documentation

Write 1 paragraph:
To be delivered with Report 2 (Appendix):
- User Manual for Citizens (Arabic — how to submit and track a report)
- User Manual for Field Workers (how to manage tasks and upload evidence)
- Supervisor Guide (dashboard usage, assignment, verification)
- Admin Guide (user management, category management)
- API Documentation (Swagger — auto-generated)

##### 3.2.7 Assumptions and Dependencies

List:
1. Citizens are assumed to have Arabic-language smartphones or computers with camera access.
2. The team assumes HuggingFace CAMeL-BERT model is accessible for free download and fine-tuning.
3. OpenStreetMap tile service is assumed to remain free and publicly available.
4. The 300-sample team-generated Arabic training dataset is assumed to be collected within Sprint 1.
5. PostgreSQL with PostGIS is assumed to be available on the deployment server.
6. The AI service is deployed on the same internal network as the .NET backend.

##### 3.2.8 BPMN Diagram

Write 1 paragraph describing the BPMN:
The system BPMN models the core report submission and resolution process across four swim lanes: Citizen, AI Service, Supervisor, and Field Worker. Reference Figure 3.2 (BPMN Diagram — to be drawn by team using Bizagi or draw.io).

Briefly describe the flow:
1. Citizen submits photo + description (START)
2. AI analyzes (NLP + CV parallel) → generates report
3. If duplicate: decision gateway → auto-link or ask citizen
4. Citizen confirms → Reference Number generated
5. Supervisor assigns → Field Worker executes
6. Field Worker submits evidence → Supervisor verifies → RESOLVED (END)
7. Exception path: AI fails → Supervisor manual review

---

#### 3.3 External Interface Requirements

##### 3.3.1 User Interfaces

Write 1–2 paragraphs:
All interfaces are web-based. The citizen-facing interface uses Arabic RTL layout, large touch-friendly buttons, and a step-by-step wizard (Photo → Location → AI Review → Confirm). The Supervisor dashboard uses a card/table layout with filter controls. Field Worker interface is optimized for mobile browser use. The Admin panel is a standard CRUD management interface.
Reference Figure 3.3 (UI Flow Diagram — to be drawn).

##### 3.3.2 Hardware Interfaces

Write 1 paragraph:
The system interfaces with:
- Device camera (for photo capture on mobile browsers via HTML file input)
- Device GPS (via browser `navigator.geolocation` API for location auto-detection)
No dedicated hardware device is required.

##### 3.3.3 Software Interfaces

Write as a table:

| External Software | Version | Purpose |
|---|---|---|
| PostgreSQL + PostGIS | 15+ | Relational + geospatial database |
| CAMeL-BERT (HuggingFace) | bert-base-arabic-camelbert-mix | Arabic NLP classification |
| sentence-transformers | Latest stable | Semantic similarity embeddings |
| OpenStreetMap Tile Server | N/A | Free map tiles for Leaflet.js |
| ASP.NET Core Identity | .NET 8 | Authentication and JWT token management |
| Hangfire | Latest stable | Background job queue |
| Swagger / OpenAPI | 3.0 | API documentation and testing |

##### 3.3.4 Communications Interfaces

Write 1 paragraph:
- Citizen browser ↔ .NET API: HTTPS / REST / JSON
- .NET API ↔ Python AI services: HTTP / JSON (internal network only)
- .NET API ↔ PostgreSQL: TCP via Npgsql connection string
- Browser ↔ OpenStreetMap: HTTPS tile requests
All APIs return responses in the standard envelope: `{ "success": bool, "data": {}, "message": "" }`.

---

#### 3.4 System Features

Generate a sub-section for each feature below using the template:
  - **Feature name**
  - Description and Priority
  - Stimulus / Response (user action → system response)
  - Functional Requirements (REQ-X.Y codes)

**Features to generate (use all of these):**

**3.4.1 Anonymous Report Submission [High Priority]**
Stimulus: Citizen clicks "Report an Issue" without logging in.
Response: System accepts photo + description + location; saves Draft; returns draftId.
Requirements:
  REQ-1.1: System MUST accept report submissions without authentication.
  REQ-1.2: CitizenId field MUST be NULL for anonymous submissions.
  REQ-1.3: Backend MUST validate photo presence (MIME type, max 10MB) before saving.
  REQ-1.4: Backend MUST validate that description is non-empty after trimming whitespace.
  REQ-1.5: Backend MUST validate that coordinates are valid WGS84 lat/lng values.
  REQ-1.6: Backend MUST validate that location description is non-empty.
  REQ-1.7: System MUST return HTTP 202 Accepted with draftId within 3 seconds.

**3.4.2 AI-Powered Report Analysis [High Priority]**
Stimulus: Backend saves draft report and enqueues AIAnalysisJob.
Response: NLP + CV services run in parallel; results fused; AIAnalysis record saved.
Requirements:
  REQ-2.1: NLP service MUST accept Arabic description and return category + confidence score.
  REQ-2.2: CV service MUST accept image and return category + confidence score.
  REQ-2.3: Backend MUST run NLP and CV calls in parallel (not sequentially).
  REQ-2.4: Fusion rule: if both agree → agreed category; if disagree → higher confidence; if one fails → use the other.
  REQ-2.5: AI analysis record MUST be stored separately from the Report entity.
  REQ-2.6: AI failure MUST NOT delete the draft report or block citizen flow.
  REQ-2.7: Job MUST retry up to 3 times with exponential backoff on failure.
  REQ-2.8: After 3 failures, report MUST be flagged for Supervisor manual review.

**3.4.3 AI-Generated Report Review by Citizen [High Priority]**
Stimulus: AI analysis completes; frontend polls analysis-status and receives COMPLETED.
Response: Frontend displays full AI-generated report; all fields editable.
Requirements:
  REQ-3.1: Generated report MUST display: category, priority, authority, summary.
  REQ-3.2: Every AI-generated field MUST be labeled "AI Suggestion" with confidence %.
  REQ-3.3: Every AI-generated field MUST be editable by the citizen.
  REQ-3.4: Citizen MAY confirm without editing any field.
  REQ-3.5: Backend MUST store both original AI suggestion and citizen's confirmed value.
  REQ-3.6: CitizenEdited flag MUST be set to TRUE if citizen changed any AI field.
  REQ-3.7: Original description, photo, and location MUST NOT be editable on this screen.

**3.4.4 Duplicate Detection and Linking [High Priority]**
Stimulus: Citizen confirms report; DuplicateCheckJob enqueued.
Response: Similarity computed; action taken per threshold (auto-link / ask citizen / independent).
Requirements:
  REQ-4.1: Geographic search MUST use ST_DWithin with 100 m radius.
  REQ-4.2: Search MUST filter by confirmed_category and exclude Resolved/Rejected reports.
  REQ-4.3: Python service MUST return similarity scores for each candidate.
  REQ-4.4: Score > 0.85 MUST trigger automatic DuplicateLink (method="auto").
  REQ-4.5: Score 0.75–0.85 MUST trigger citizen confirmation question in frontend.
  REQ-4.6: Score < 0.75 MUST result in an independent report with no action.
  REQ-4.7: No report MUST ever be automatically deleted as part of duplicate handling.
  REQ-4.8: DuplicateLinks record MUST store: source_id, target_id, score, method, timestamp.

**3.4.5 Reference Number Generation and Tracking [High Priority]**
Stimulus: Citizen confirms report; backend generates reference number.
Response: CPX-YYYY-XXXXXX number returned; citizen can track without login.
Requirements:
  REQ-5.1: Reference number MUST follow format CPX-{YEAR}-{6-digit-sequence}.
  REQ-5.2: Reference number MUST be unique across the system.
  REQ-5.3: Track endpoint MUST be accessible without authentication.
  REQ-5.4: Track endpoint MUST return: current status, status timeline, citizen-visible notes.
  REQ-5.5: Internal Supervisor/Worker notes MUST NOT be visible in track response.

**3.4.6 Report Status Lifecycle Management [High Priority]**
Stimulus: Authorized role performs status update action.
Response: Status transitions; StatusHistory record created.
Requirements:
  REQ-6.1: Backend MUST enforce allowed transitions (reference B.9 — no arbitrary skipping).
  REQ-6.2: Every status change MUST create a StatusHistory record.
  REQ-6.3: Rejection MUST require a non-empty written reason.
  REQ-6.4: Reopening MUST require a non-empty written reason.
  REQ-6.5: Draft → Submitted → Under Review transitions MUST be system-triggered (no manual action).
  REQ-6.6: Backend MUST return HTTP 409 Conflict for invalid transition attempts.

**3.4.7 Supervisor Dashboard [High Priority]**
Requirements:
  REQ-7.1: Supervisor MUST see: open report count, by-category chart, overdue alerts, map view.
  REQ-7.2: Report queue MUST support filtering by: status, category, date, area.
  REQ-7.3: Supervisor MUST see a separate "Needs Manual Review" queue for AI-failed reports.
  REQ-7.4: Supervisor MUST be able to assign a report to a named Field Worker.
  REQ-7.5: Supervisor MUST be able to verify completion and transition status to Resolved.
  REQ-7.6: Supervisor MUST be able to reject or reopen a report (with reason).

**3.4.8 Field Worker Task Interface [High Priority]**
Requirements:
  REQ-8.1: Field Worker MUST see only tasks assigned to them.
  REQ-8.2: Task list MUST be sorted by priority (High → Medium → Low).
  REQ-8.3: Field Worker MUST be able to transition status to In Progress.
  REQ-8.4: Field Worker MUST be able to submit: completion note + evidence photos.
  REQ-8.5: Evidence photos MUST be validated (MIME type, max 10MB each).

**3.4.9 In-App Notification System [Medium Priority]**
Requirements:
  REQ-9.1: Citizen MUST receive an in-app notification on every status change to their report.
  REQ-9.2: Notifications MUST be accessible without login (linked to Reference Number).
  REQ-9.3: SMS/Email notifications are explicitly OUT OF SCOPE for MVP.

**3.4.10 Admin Panel [High Priority]**
Requirements:
  REQ-10.1: Admin MUST be able to create, edit, and deactivate user accounts.
  REQ-10.2: Admin MUST be able to assign or change a user's role.
  REQ-10.3: Admin MUST be able to create, edit, and delete issue categories.

---

#### 3.5 Other Non-Functional Requirements

---

#### 3.6 Performance Requirements

Write as numbered list:
NFR-01: Report submission response (HTTP 202) MUST be returned within 3 seconds.
NFR-02: AI analysis completion MUST occur within 60 seconds for 95% of reports.
NFR-03: Individual AI service call timeout: 30 seconds.
NFR-04: Status tracking GET request MUST respond within 1 second.
NFR-05: All list APIs MUST support pagination (?page=1&pageSize=20).

---

#### 3.7 Safety Requirements

Write as numbered list:
NFR-06: No report MUST be lost due to AI service failure. Reports MUST persist in Draft state if AI is unavailable.
NFR-07: Original citizen data (photo, description, location) MUST be immutable after confirmation.
NFR-08: Duplicate reports MUST be linked, never deleted.
NFR-09: Supervisors MUST provide a written reason for rejection or reopening to maintain accountability.

---

#### 3.8 Security Requirements

Write as numbered list:
NFR-10: All communication MUST use HTTPS. HTTP requests MUST be redirected to HTTPS.
NFR-11: JWT tokens MUST be used for all authenticated endpoints.
NFR-12: Anonymous endpoints MUST NOT require a token (AllowAnonymous explicitly set).
NFR-13: Citizens MUST only access their own reports (or reports linked to their reference number).
NFR-14: Field Workers MUST only access tasks assigned to them.
NFR-15: Photo upload MUST validate MIME type server-side (not file extension only). Accepted types: image/jpeg, image/png, image/webp.
NFR-16: Maximum photo size: 10 MB per image.
NFR-17: Python AI service MUST be accessible only on the internal network — not publicly reachable.
NFR-18: Passwords MUST be hashed using ASP.NET Core Identity defaults (PBKDF2 with HMAC-SHA256).

---

#### 3.9 Software Quality Attributes

Write as numbered list:
NFR-19: **Usability** — Form completion rate target ≥ 80% in usability testing. No login required for submission.
NFR-20: **Reliability** — Zero report loss tolerance. AI failure path is handled gracefully.
NFR-21: **Maintainability** — Code-First EF Core Migrations used for all schema changes. No manual SQL scripts.
NFR-22: **Testability** — Swagger/OpenAPI published from Sprint 0. Postman collection maintained by backend team.
NFR-23: **Interoperability** — REST/JSON APIs used for all inter-service communication. No proprietary protocols.
NFR-24: **Portability** — Platform targets Linux (Ubuntu 22.04) for server deployment; web browser for clients.
NFR-25: **Scalability** — Background job queue (Hangfire) decouples AI processing from HTTP request lifecycle.

---

#### 3.10 Business Rules

Write as a numbered list of the 10 non-negotiable rules (reference B.12):

BR-01: Photos are mandatory. No report can be submitted without at least one photo.
BR-02: The AI service has zero direct database access.
BR-03: Original citizen data (photo, description, location) is never modified after confirmation.
BR-04: No report is ever automatically deleted; duplicates are linked, not removed.
BR-05: Every status change creates a StatusHistory record (actor, timestamp, reason).
BR-06: Rejection and Reopening require a written reason — enforced at backend layer.
BR-07: AI failure does not stop report submission; reports enter Supervisor manual review queue.
BR-08: Citizens can track their report with only the Reference Number — no login required.
BR-09: Internal notes (Supervisor/Worker) are never shown to citizens.
BR-10: The Municipal Operator role does not exist in the system.

---

#### 3.11 Other Requirements

Write 1 paragraph covering:
- Internationalization: Arabic RTL layout is required. All citizen-facing text must support Arabic character rendering.
- Database: PostgreSQL 15 with PostGIS. SRID 4326 (WGS84) coordinate system.
- Reuse: CAMeL-BERT model reused from HuggingFace without modification to base architecture; fine-tuned on team-generated dataset.
- Logging: All API errors must be logged server-side. Stack traces must NOT be exposed in HTTP responses.
- Audit: StatusHistory provides a permanent audit trail for all report lifecycle events.

---

## ══════════════════════════════════════════════
## PART D — FIGURES REQUIRED (Placeholders)
## ══════════════════════════════════════════════

The following figures must be created by the team and inserted at the referenced locations.
All figures must be clean vector diagrams (not screenshots). Use draw.io, Lucidchart, or similar.

```
Figure 1.1 — System Context Diagram (shows external actors and system boundary)
Figure 1.2 — Project Gantt Chart (Sprint 0 through Sprint 7, 2-week sprints)
Figure 2.1 — Comparison Table of Existing Systems (may be a Table instead)
Figure 3.1 — System Architecture Block Diagram (4-layer: Angular / .NET / Python / PostgreSQL)
Figure 3.2 — BPMN Diagram (Citizen → AI → Supervisor → Field Worker swim lanes)
Figure 3.3 — Use Case Diagram (all actors and use cases UC-01 through UC-14)
Figure 3.4 — Report Status Lifecycle State Machine Diagram
Figure 3.5 — Duplicate Detection Decision Flowchart (threshold logic)
Figure 3.6 — Citizen Report Submission Wireflow (Step 1 → Step 2 → AI Review → Confirm → Success)
```

Caption format for all figures: **Figure X.Y: [Caption]** — Times New Roman, 11 pt, Bold, Center, below the figure.

---

## ══════════════════════════════════════════════
## PART E — TABLES REQUIRED (Placeholders)
## ══════════════════════════════════════════════

```
Table 1.1 — Technology Stack Summary (Component | Technology | Reason)
Table 1.2 — Team Composition (Branch | Stack | Members | Responsibilities)
Table 1.3 — Success Metrics (Metric | Target)
Table 2.1 — Existing Systems Comparison (System | Country | AI | Arabic | Anonymous | Duplicate | Open Source)
Table 3.1 — User Classes and Characteristics (Role | Technical Level | Primary Actions | Auth Required)
Table 3.2 — API Endpoints Summary (Method | Endpoint | Auth | Description)
Table 3.3 — Duplicate Detection Thresholds (Score Range | Action | Method Field)
Table 3.4 — AI Confidence Thresholds (Confidence Range | Behavior)
Table 3.5 — Non-Functional Requirements Summary (ID | Category | Requirement | Priority)
Table 3.6 — Business Rules Summary (BR-ID | Rule | Enforcement Layer)
```

Caption format: **Table X.Y: [Caption]** — Times New Roman, 11 pt, Bold, Center, above the table.

---

## ══════════════════════════════════════════════
## PART F — GENERATION CHECKLIST
## (Verify before submitting the generated document)
## ══════════════════════════════════════════════

Before finalizing:

- [ ] All headings use correct font sizes and styles per Part A.
- [ ] Every figure is referenced in text before it appears ("as shown in Figure X.Y").
- [ ] Every table is referenced in text before it appears ("as shown in Table X.Y").
- [ ] Figure captions are below the figure; table captions are above the table.
- [ ] Figure and table numbering restarts per chapter (1.1, 1.2 ... 2.1, 2.2 ...).
- [ ] All in-text citations use IEEE format: [1], [2], not (Author, Year).
- [ ] Every reference in the reference list is cited at least once in the text.
- [ ] Screenshots of real software are not used as figures.
- [ ] No invented statistics, features, or names beyond those in Part B.
- [ ] "Municipal Operator" role is NOT mentioned as an active role.
- [ ] Photos-mandatory rule (BR-01) is consistently stated across all three chapters.
- [ ] The thesis statement ("AI generates report; citizen reviews and confirms") is consistent throughout.
- [ ] Duplicate detection thresholds are consistently stated: >0.85 auto-link, 0.75–0.85 citizen confirm, <0.75 independent.
- [ ] AI service boundaries are consistently stated: zero DB access; advisory only.
- [ ] Reference Number format CPX-YYYY-XXXXXX is used consistently.
- [ ] All chapter pages start with a page break.
- [ ] Abstract is 2–3 paragraphs, 150–250 words, covers problem + solution + methodology.
- [ ] Table of Contents, List of Figures, and List of Tables are present with correct page numbers.

---

*CityPulse AI — Master Documentation Prompt — Version 1.0 — December 2026*
*Generated from: CityPulse_Business_Rules.md v2.0, CityPulse_PRD.md v2.0, CityPulse_TRD.md v2.0, CityPulse_Complete_Workflow.md v2.0*
