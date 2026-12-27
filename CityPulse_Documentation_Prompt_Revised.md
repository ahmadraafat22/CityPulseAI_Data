# CityPulse AI — Master Documentation Generation Prompt
# Graduation Project Report — Chapters 1–3

> **Purpose of this file:**
> This is a structured AI prompt for preparing Report 1, Chapters 1–3, in accordance with the
> supplied departmental documentation rules. Part B is the project-facts source of truth, but
> any item explicitly marked pending, target, assumption, or requiring a source must not be
> presented as an implemented or verified fact.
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

### A.10 — Cover Page Rules (verify against the official university template)

```
Line 1:  Institution name (if required by university — leave placeholder: [University Name])
Line 2:  Faculty / Department (placeholder: [Faculty of Artificial Intelligence])
Gap
Line 3:  Project name in Arabic, followed by "CITYPULSE AI" in English; include abbreviation
         in brackets if applicable. Exact Arabic title: [TO BE CONFIRMED]. Follow the official
         university template for font size and ordering.
Gap
Line 4 onward: Full names of all 10 team members, in the agreed team order.
         Names: [TO BE CONFIRMED — do not invent names or assume the line count].
Gap
Supervisor line and full academic title: [TO BE CONFIRMED exactly as recorded by the department].
Gap
Include department, faculty, university, group/course identifiers and logo only as required by
         the official template. Use the template's exact submission wording and month/year format.
         Submission date: [TO BE CONFIRMED].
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
| Frontend | Angular (exact version [TO BE CONFIRMED]) | Team frontend expertise |
| Map library | Leaflet.js + ngx-leaflet | Selected frontend mapping libraries; suitability to be documented |
| Map tiles | OpenStreetMap | Selected open map-data/tile ecosystem; applicable tile-service usage policy and hosting limits must be checked |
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

Rule: Every transition creates a StatusHistory record (actor and timestamp; reason is required for rejection/reopening and otherwise optional).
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
5. Every status change creates a StatusHistory record (actor and timestamp; reason is required for rejection/reopening and otherwise optional).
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

### B.15 — Competing / Related Systems (initial candidates; claims require source verification)

> These entries are starting points, not verified literature-review findings. Research each system
> using authoritative documentation and independent/peer-reviewed sources. Do not claim a feature
> is absent without evidence; distinguish unavailable, undocumented, paid, and not applicable.

| System | Country | Strength | Limitation relevant to CityPulse |
|---|---|---|---|
| FixMyStreet (mySociety) | UK | Simple report flow, transparent status | Verify current language, AI, and Arabic capabilities from reliable sources |
| SeeClickFix | USA | Operational workflow, government integration | Verify current AI/language capabilities and pricing/licensing from reliable sources |
| Snap Send Solve | Australia | Photo-based issue reporting | Verify current AI-generated review and language capabilities from reliable sources |
| 311 Systems (NYC/Chicago) | USA | Mature categorization and routing | Systems differ by city; verify channel, AI, language, and adaptability individually |

### B.16 — Dataset Strategy (proposed plan; execution and permissions to be confirmed)

> The sample count is a planned collection target, not an existing dataset size or achieved
> training result. Confirm labeling guidelines, consent/privacy, licensing, class balance,
> train/validation/test split, and whether generated samples may be used.

| Dataset source | Purpose |
|---|---|
| Team-generated Arabic reports (~300 samples) | Gold standard labeled training data (10 members × 30 reports each) |
| 311 NYC / Chicago Open Data | Category taxonomy and priority structure reference |
| GPT/Claude-generated Arabic samples | Data augmentation to increase training variety |
| SemEval Arabic NLP datasets | Classification baseline evaluation |
| HARD (Hotel Arabic Reviews Dataset) | Arabic NLP benchmarking |

### B.17 — Success Metrics (proposed targets; not measured results)

> These are planning targets only. Do not report them as achieved results. The team must confirm
> the measurement protocol, test sample, acceptance criteria, and responsible evaluator.

| Metric | Target |
|---|---|
| Report submission completion rate | ≥ 80% in usability testing |
| AI classification accuracy (before citizen edit) | ≥ 70% |
| Citizen edit rate (tracks AI accuracy gaps) | Measured, used for model improvement |
| Report visible to Supervisor after submission | ≤ 60 seconds |
| System resilience when AI fails | 100% — no report lost |

### B.18 — Development Methodology (proposed plan; dates and ownership pending)

> Seven two-week sprints imply a 14-week planned sprint window, excluding or including Sprint 0
> only as explicitly decided. Do not invent calendar dates, completion status, or individual owners.

```
Methodology:  Agile Scrum — 2-week sprints
Planned iterations: Sprint 0 (setup) + Sprints 1–7 (seven development sprints).
Sprint duration: 2 weeks each. Whether Sprint 0 is included in the overall calendar duration
and the exact calendar dates are [TO BE CONFIRMED].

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

### B.19 — Non-Functional Requirements (mixed confirmed constraints and targets)

> Treat the stated figures as project targets/engineering assumptions unless a measured result
> or approved requirement is supplied. Do not silently convert them into verified performance.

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
  - Proposed AI analysis timeout: 30 seconds per service call [confirm through integration testing]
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

## PART C — CHAPTER GENERATION INSTRUCTIONS
## (Aligned with the supplied departmental documentation rules)

### C.0 Global generation rules

1. Generate **only Report 1, Chapters 1–3**:
   - Chapter 1: Introduction
   - Chapter 2: Background and Related Work
   - Chapter 3: System Planning and Feasibility
2. Do not generate a Software Requirements Specification as Chapter 3. Detailed requirements belong in the later requirements/design chapters as directed by the official report structure. The existing SRS-oriented material in the earlier draft is not the structure for this Report 1.
3. Use formal academic English. Do not invent facts, people, dates, costs, survey results, measured outcomes, references, system capabilities, or implementation status.
4. Distinguish clearly between:
   - confirmed project decisions in Part B;
   - planned targets (not achieved results);
   - assumptions (explicitly labeled and justified);
   - pending decisions ([TO BE CONFIRMED]);
   - claims requiring evidence ([SOURCE REQUIRED]).
5. Every factual claim drawn from external knowledge needs a credible citation. Use IEEE numeric citations in order of first appearance. Never fabricate a citation. Use [SOURCE REQUIRED] until the team supplies a verified source.
6. Every number must be traceable to a source, approved project fact, calculation, or clearly labeled assumption. For calculations, show the formula and input assumptions.
7. Keep terminology, team size, roles, technology names, thresholds, and lifecycle states consistent throughout all chapters.
8. Do not describe a target as an achieved result. In particular, the ≥70% AI accuracy and ≥80% usability completion figures in B.17 are targets until measured and reported in a later implementation/testing chapter.
9. Do not make absolute novelty claims such as “first-of-its-kind,” or claims that “no existing system” has a feature, unless a sufficiently broad and documented literature search supports them. Prefer bounded wording such as “the reviewed systems did not demonstrate…”.
10. Do not claim OpenStreetMap tiles are unlimited or universally free for every production use. The team must verify the applicable tile provider's usage policy and hosting arrangement.
11. Use tables when they improve traceability. Give every table and figure a chapter-based number, a caption, and an in-text reference before its placement. Maintain separate, automatically generated contents, figures, and tables lists in the final word-processing document.
12. Use a maximum of three heading levels in the table of contents. Avoid deeper numbering.
13. The university template takes precedence over any conflicting typography, cover-page, or front-matter detail in this prompt. Confirm the exact template before final formatting.

---

### CHAPTER 1: INTRODUCTION

#### 1.1 Overview of the Field

Write 2–3 paragraphs introducing urban public-space management and citizen–government communication in Egyptian cities. Explain why the field matters, describe the current reporting situation using evidence, and end by linking the context to the problem addressed by CityPulse AI.

- Do not introduce programming languages, frameworks, libraries, or implementation details here.
- Include at least one credible source about the field or Egyptian urban/public-service context: [SOURCE REQUIRED].
- Do not generalize from the 29-person UX survey to all Egyptian citizens.

#### 1.2 Problem Statement

Explain the current situation, the process actors, the gap, the evidenced impact, and the project's boundaries.

- Use the confirmed survey context: 29 respondents. Describe the observed response patterns (direct contact, social media, or ignoring the issue) without inventing percentages or claiming statistical representativeness.
- Explain the reported barriers: citizens may not know the responsible authority, cannot reliably see whether a report was acted upon, and lack a clear unified reporting channel.
- State who is affected and the context: citizens reporting public-space issues in Egyptian cities.
- Quantify impact only where the survey or another verified source provides a number. If no measured time, cost, error rate, or loss figure exists, explicitly state that these impacts have not yet been quantified; do not fabricate values.
- End with one concise problem statement that can stand alone.

#### 1.3 Project Objectives

Write one general objective describing the intended outcome, followed by **no more than five measurable specific objectives**. Use a table with these columns: Objective, Indicator/Target, Measurement Method, Measurement Stage.

- The general objective must describe the intended improvement for citizens and the reporting workflow, not merely “build an application.”
- Consolidate the seven technical objectives in the earlier draft into no more than five outcome-oriented objectives.
- Use B.17 only as proposed targets: classification accuracy ≥70%, usability report-submission completion ≥80%, supervisor visibility within ≤60 seconds, and resilience with no report lost during AI failure.
- State how each target will be measured and when. If the measurement method or test sample is undecided, mark [TO BE CONFIRMED].
- Do not promise a target that the team cannot measure during the project.
- Include at least one objective about quality/accuracy.

#### 1.4 Project Scope

Provide two explicit lists or tables: **In Scope** and **Out of Scope**, with a reason for each exclusion. Include the target users, modules, data, and supported platform.

In scope, subject to Part B:
- Web-based Arabic/RTL citizen reporting with mandatory photo, description, and location.
- AI-assisted NLP and CV analysis, structured suggestion, and citizen review/confirmation.
- Duplicate detection using the stated geographic and similarity rules.
- Reference-number tracking without requiring an account.
- Supervisor assignment and verification; Field Worker task execution and evidence upload.
- Admin management of users, roles, and issue categories.

Out of scope for the MVP:
- Native mobile application.
- SMS/email notifications.
- Public map of all reports.
- SLA timers.
- Predictive hotspot analysis.

For each exclusion, give the actual reason only if confirmed; otherwise mark [REASON TO BE CONFIRMED]. Do not introduce operating limits such as maximum concurrent users, data volume, or uptime unless the team has approved values. Mark these as [TO BE CONFIRMED] and explain that they require testing or deployment decisions.

Check that every scope item agrees with the approved feature list and that no excluded feature is later described as an MVP requirement.

#### 1.5 Significance and Motivation

Explain the project's significance from three perspectives:
1. Citizens/end users: clearer reporting and reference-based visibility into report progress.
2. Municipal/service operations: structured reports, suggested routing, and a managed assignment/verification workflow.
3. Academic/technical: an applied study of Arabic text and image analysis with geospatial and semantic duplicate detection.

For each perspective, name the beneficiary, the expected benefit, and a proposed way to evaluate it. Do not claim proven benefits or personal motivation unless evidence or team input is provided. Use [SOURCE REQUIRED] where a general claim needs external support.

#### 1.6 Methodology and Life-Cycle Model

Describe Agile Scrum as the selected/proposed approach only to the extent confirmed in B.18. Include a comparison table of 2–3 lifecycle models (model, suitable context, limitation), supported by sources where appropriate.

Explain the choice using requirements evolution, collaboration across four branches, schedule, and integration risk. Describe the seven planned two-week sprints and Sprint 0 using B.18, but:
- do not invent calendar dates, meeting cadence, sprint completion, or team ownership;
- clarify whether Sprint 0 is included in the seven-sprint count or is additional [TO BE CONFIRMED];
- ensure the total schedule is consistent with the project plan in 1.7 and feasibility study in Chapter 3.

Dataset plan: describe the approximately 300 team-generated Arabic reports as a **planned target** (10 members × 30 samples), plus the candidate external/augmented sources in B.16. Do not claim data has already been collected, labeled, licensed, or validated. Address data quality, class balance, consent/privacy, licensing, and train/validation/test separation as pending planning items where unresolved.

#### 1.7 Project Plan, Timeline, and Roles

Provide:
- A short Work Breakdown Structure (WBS) of 6–10 main tasks, each with a clear output.
- A task table with: Task, Owner/Branch, Planned Start, Planned End, Output, Dependencies.
- A Gantt chart generated from exactly the same task table and dates.
- A team roles table with: Member Name, Branch/Role, Main Outputs.

Use the seven planned two-week sprints and Sprint 0 from B.18 as the planning basis. Do not invent dates or assign named individuals because the names and calendar are not provided. Use [TO BE CONFIRMED] placeholders for names and dates. Keep all 10 team members represented once the team supplies their names. Ensure Backend ×3, AI/NLP ×3, CV ×1, Frontend ×3 totals 10.

Include visible testing/integration and documentation tasks, dependencies, and a 10–15% schedule reserve only if the supervisor/team approves the reserve and the calendar permits it. If dates are not available, provide a clearly labeled draft structure rather than a fake Gantt timeline.

#### 1.8 Report Organization

Write a short paragraph for each chapter in this Report 1:
- Chapter 1 introduces the problem, objectives, scope, significance, methodology, resources/plan, and report organization.
- Chapter 2 reviews the domain concepts and related work, compares existing approaches, and identifies the evidence-based gap.
- Chapter 3 evaluates technical, economic, operational, legal, and schedule feasibility; presents cost-benefit assumptions, risks, and stakeholders.

Do not describe Chapters 4–6 as if they are included in this Report 1. If the full graduation report is expected to contain later chapters, identify them only as [FULL REPORT STRUCTURE TO BE CONFIRMED FROM TEMPLATE].

---

### CHAPTER 2: BACKGROUND AND RELATED WORK

#### 2.1 Domain Background

Define 5–8 core concepts needed to understand the project. Candidate concepts include:
- Smart-city civic reporting.
- E-government / digital public services.
- Arabic Natural Language Processing.
- Computer Vision / image classification.
- Multimodal classification or information fusion.
- Semantic similarity / sentence embeddings.
- Geospatial proximity and duplicate-event detection.
- Citizen participation and service transparency.

For each term, provide a source-backed definition and explain its relevance to CityPulse AI. Include a simple concept relationship diagram if useful. Name standards or official frameworks only if the team can verify that the project actually follows them. Do not add a general technology encyclopedia unrelated to the design.

#### 2.2 Related Work and Existing Systems

Review **5–8** closely related systems or peer-reviewed studies, ordered from closest to farthest from CityPulse AI. The four systems in B.15 are initial candidates, not a complete literature review.

For each work, cover:
- Full IEEE reference.
- Purpose and target users.
- How the system or method works.
- Relevant strengths.
- Specific limitations supported by evidence.
- Relevance to the CityPulse problem.

Include at least three peer-reviewed papers and a mix of research and operational systems. Research and verify the papers and systems before writing. If a reliable source cannot be obtained, mark [SOURCE REQUIRED] rather than inventing bibliographic details or capabilities.

#### 2.3 Comparison Table

Create a comparison table with criteria in rows, reviewed systems/studies in columns, and CityPulse AI as the final column. Use 6–10 criteria derived from the problem and objectives, such as:
- Arabic language/RTL support.
- Photo-based reporting.
- NLP-assisted classification.
- Image-based classification.
- Citizen review of AI-generated structured data.
- Anonymous reporting/tracking.
- Geospatial and semantic duplicate detection.
- Status transparency/auditability.
- Operational assignment workflow.

Use only three evidence labels: Supported, Partially Supported, Not Supported/Not Evidenced. Explain the distinction between “not supported” and “not found in reviewed documentation.” Add a source citation for each reviewed system/study column, in a table note or adjacent text. Mark CityPulse capabilities as Planned/Designed until implementation and testing prove them. Do not mark the CityPulse column as implemented.

#### 2.4 Gap Analysis

State the research/practice gap in one bounded sentence derived directly from the comparison table. Explain:
- What the reviewed work covers.
- What is missing or not evidenced in the reviewed set.
- Why the gap matters in the Egyptian Arabic-speaking reporting context.
- Which CityPulse objective addresses each part of the gap.
- What CityPulse will not solve in this MVP.

Do not claim “no existing system” or “first-of-its-kind” unless the literature search is broad enough to justify that conclusion. Clearly distinguish a gap in the reviewed sample from a claim about all systems worldwide.

#### 2.5 Technologies Reviewed

Compare 2–3 alternatives for each major technology category actually selected by the project, using criteria such as compatibility, team expertise, performance needs, ecosystem, licensing/cost, and deployment suitability.

Potential categories:
- Backend framework/language.
- Database and spatial extension.
- AI serving framework.
- Arabic NLP model.
- Computer Vision model (selection is pending).
- Frontend framework.
- Mapping library/tile provider.
- Background job processing.

Create a decision table with: Category, Alternatives, Evaluation Criteria, Selected Option, Reason, Version/Status. Use the confirmed choices in B.5–B.6, and label undecided items (especially the CV model and exact Angular version) as [TO BE CONFIRMED]. Do not invent alternatives as if the team evaluated them; label them as candidates for evaluation. Do not claim a tool version unless it is specified in Part B or verified by the team. Every decision here must remain consistent with the later architecture/implementation chapters.

#### 2.6 Chapter Summary

Write a concise summary of the main concepts reviewed, the strongest findings from the related-work comparison, the bounded gap, and the transition to Chapter 3. Add no new facts, sources, or claims.

---

### CHAPTER 3: SYSTEM PLANNING AND FEASIBILITY

#### 3.1 Feasibility Study

Write five short studies, each ending with an explicit verdict: **Feasible**, **Not Feasible**, or **Feasible with Conditions**. Do not assume feasibility merely because a technology exists.

**3.1.1 Technical Feasibility**
- Assess the team's stated skills and the availability/compatibility of the selected stack.
- Address integration between Angular, ASP.NET Core, Python FastAPI services, PostgreSQL/PostGIS, and background jobs.
- Identify unresolved technical dependencies: CV model choice, dataset availability/quality, hosting, map tile provider, and service integration.
- State alternatives or mitigations only as proposals, not approved decisions.
- End with a verdict and conditions.

**3.1.2 Economic Feasibility**
- Use the cost assumptions and calculations in 3.2.
- Separate one-time development/setup costs from recurring operational costs.
- Do not describe a service as free without verifying its current terms and limits.
- If actual prices, hosting choice, or labor valuation are unavailable, mark [COST DATA REQUIRED] and give a conditional verdict rather than fabricating a total.

**3.1.3 Operational Feasibility**
- Assess whether citizens, Supervisors, Field Workers, and Admins can use the proposed workflow.
- Discuss Arabic RTL usability, anonymous reporting/tracking, user training, workflow changes, and post-delivery support.
- Do not assume a municipality or government body has agreed to adopt the system; mark stakeholder adoption and support as [TO BE CONFIRMED].
- End with a verdict and conditions.

**3.1.4 Legal Feasibility**
- Address personal data, location data, uploaded photographs, consent/notice, retention, access control, and the rights/licences for datasets, models, map tiles, and software dependencies.
- Identify applicable Egyptian legal requirements only after verifying them from authoritative sources; use [SOURCE REQUIRED] otherwise.
- Do not state that the project is legally compliant without a documented review.
- End with a verdict and conditions.

**3.1.5 Schedule Feasibility**
- Use the exact sprint plan and dates in 1.7.
- Identify critical dependencies, including data preparation, AI service integration, backend/frontend integration, and testing.
- Do not invent start/end dates or claim that the work fits a deadline until the project deadline and available team capacity are supplied.
- End with a verdict and conditions.

#### 3.2 Cost-Benefit Analysis

Prepare a transparent estimate over a three-year period only if the team can provide defensible assumptions. Use separate tables:

**Cost table:** cost item, one-time or recurring, quantity, unit cost, frequency, annual/one-time total, source/assumption. Consider development/setup, hosting, database, storage/backup, domain, map tiles/hosting, AI compute, licences, training, maintenance, and support where applicable.

**Benefit table:** benefit, beneficiary, calculation method, input assumptions, annual value, evidence/source. Potential benefits such as staff time saved or fewer duplicate visits must be treated as hypotheses until a baseline and measurement method exist.

Calculate annual net cash/economic flow, cumulative net flow, break-even point, and payback period only when the inputs support calculation. State the currency and whether labor is valued. Test sensitivity by changing the most influential assumption by ±20%, as required by the departmental guide.

If cost or benefit inputs are missing, provide the calculation template and list the exact data needed. Do not invent totals, savings, revenue, payback periods, or a positive business case. For a non-commercial public-service project, explain the limitations of monetizing social benefits.

#### 3.3 Risk Analysis and Risk Register

Create a risk register covering technical, data, schedule, people, and legal risks. Each row must include:
- Risk ID and specific cause/event/consequence.
- Category.
- Probability (1–5).
- Impact (1–5).
- Score = Probability × Impact.
- Response strategy: Avoid, Reduce, Transfer, or Accept.
- Specific mitigation/contingency action.
- Named owner or [OWNER TO BE ASSIGNED].
- Review date or [DATE TO BE CONFIRMED].

Include project-relevant candidate risks such as insufficient or imbalanced Arabic data, uncertain CV performance, AI service downtime, integration delays, privacy/licensing issues, map tile service restrictions, unavailable hosting budget, and team-member availability. Treat them as risks to assess, not as events that have already occurred.

Draw a probability-impact matrix using exactly the same risk IDs and scores as the table. Define score bands and justify them; do not force all risks into the same category.

#### 3.4 Stakeholder Analysis

Identify stakeholders supported by the project context:
- Citizens.
- Field Workers.
- Supervisors.
- Admin users.
- The 10-member development team and its four branches.
- Academic supervisor/examiner.
- Municipal/government authority or service owner, if one is actually identified.

For each stakeholder, provide role, power (High/Low or a justified scale), interest, needs/expectations, engagement approach, and at least one related project objective or requirement area. Do not invent a named municipal partner or imply formal adoption. Mark unidentified external decision makers and service owners as [TO BE CONFIRMED].

Include a power-interest matrix and ensure each stakeholder appears in one justified quadrant. If authority adoption is not confirmed, show it as a potential stakeholder rather than a committed partner.

---

## PART D — REQUIRED FIGURES AND TABLES

Create only figures/tables that belong to Chapters 1–3 and that are actually referenced in the text. Suggested items:

**Figures**
- Figure 1.1: Project context / stakeholder context diagram (if it adds value).
- Figure 1.2: Project Gantt chart, generated from the approved task table.
- Figure 2.1: Concept relationship diagram.
- Figure 3.1: Probability–impact risk matrix.
- Figure 3.2: Stakeholder power–interest matrix.

**Tables**
- Table 1.1: Project objectives and measurement methods.
- Table 1.2: In-scope and out-of-scope items.
- Table 1.3: Team composition and roles.
- Table 1.4: Work breakdown structure / project plan.
- Table 2.1: Related-work comparison.
- Table 2.2: Technology alternatives and decisions.
- Table 3.1: Technical/economic/operational/legal/schedule feasibility summary.
- Table 3.2: Three-year cost estimate.
- Table 3.3: Benefits and assumptions.
- Table 3.4: Risk register.
- Table 3.5: Stakeholder analysis.

These are suggested identifiers, not permission to create unsupported content. Renumber sequentially based on actual appearance in each chapter. Do not create the old SRS diagrams, use-case IDs, API endpoint tables, or database schema tables as Chapter 3 figures/tables in this Report 1 unless the official template explicitly requests them.

---

## PART E — FRONT MATTER AND FINAL DOCUMENT CONTROL

The supplied departmental guide includes the following front matter. Include only the items required by the official university template, and use placeholders for missing information:
- Title page: Arabic project title, English title, full team names in fixed order, department/faculty/university, supervisor's exact academic title, and submission date.
- Acknowledgment and dedication: optional unless the official template requires them; use genuine project-specific thanks only. Dedication should be brief and collective.
- Abstract: draft only after implementation/testing results are available. It must be one paragraph of 150–250 words, summarize problem, solution, methodology, measured result, and limitations. Until results exist, use [RESULT TO BE INSERTED AFTER TESTING] rather than fabricating a number. Prepare Arabic/English versions if required by the template, keeping factual content consistent.
- Table of contents: automatic, up to three heading levels.
- List of figures and list of tables: automatic and updated after final pagination.
- List of abbreviations: two-column table, all abbreviations used, alphabetically ordered; define each at first use.
- References: IEEE style, ordered by first appearance. Include only verified sources cited in the text.

---

## PART F — FINAL QUALITY-CONTROL CHECKLIST

Before accepting the generated report, verify all of the following:

- [ ] The report contains exactly the requested Chapters 1–3: Introduction; Background and Related Work; System Planning and Feasibility.
- [ ] Chapter 3 is not an SRS chapter.
- [ ] Chapter numbering and section numbering match the official template and contents.
- [ ] The cover page uses Arabic project title plus English title and contains all 10 full team names in the same order throughout.
- [ ] Missing names, supervisor details, dates, costs, and external partner details remain explicit placeholders.
- [ ] Abstract is 150–250 words and contains a measured result only after testing; no target is presented as an achieved result.
- [ ] The 29-person survey is described accurately without invented percentages or overgeneralization.
- [ ] Every numerical claim is supported by a source, project fact, or transparent calculation/assumption.
- [ ] Chapter 1 contains one general objective and no more than five measurable specific objectives.
- [ ] Each objective has an indicator, measurement method, and measurement stage.
- [ ] Scope exclusions include a reason or an explicit [REASON TO BE CONFIRMED].
- [ ] Methodology, sprint count, sprint duration, timeline, Gantt chart, and Chapter 3 schedule assessment agree.
- [ ] WBS contains 6–10 tasks, each with an output, owner/branch, dependencies, and dates or clear placeholders.
- [ ] The project plan includes testing/integration and documentation.
- [ ] Chapter 2 includes 5–8 related works, including at least three peer-reviewed papers, with verified citations.
- [ ] No unsupported “first-of-its-kind” or universal “no existing system” claim appears.
- [ ] Comparison table includes sources and marks CityPulse features as planned/designed unless implemented evidence exists.
- [ ] Technology choices, versions, and pending selections are consistent across the report.
- [ ] Chapter 3 contains five feasibility verdicts, a transparent cost-benefit analysis, a scored risk register/matrix, and stakeholder analysis.
- [ ] Economic totals, payback, and break-even are calculated only from defensible inputs.
- [ ] Risk matrix IDs/scores exactly match the risk register; every risk has an owner and review date or placeholder.
- [ ] Stakeholder analysis does not imply an unconfirmed municipal partnership.
- [ ] Every figure/table is cited before placement, has the correct caption and chapter numbering, and appears in the automatic list.
- [ ] All references are real, verified, cited, and formatted consistently in IEEE style.
- [ ] No screenshots are used as report figures; diagrams are clean and legible.
- [ ] Terminology is consistent: Citizen, Field Worker, Supervisor, Admin; Municipal Operator is not an active role.
- [ ] Photos remain mandatory; AI has no direct database access; AI is advisory; citizen reviews/confirms; duplicates are linked, not deleted.
- [ ] Reference number format and duplicate/confidence thresholds are consistent with Part B.
- [ ] All unresolved items are visibly marked rather than silently guessed.

---

*CityPulse AI — Master Documentation Prompt — Version 2.0 — December 2026*
*Generated from: CityPulse_Business_Rules.md v2.0, CityPulse_PRD.md v2.0, CityPulse_TRD.md v2.0, CityPulse_Complete_Workflow.md v2.0*
