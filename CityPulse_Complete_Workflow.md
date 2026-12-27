# CityPulse AI — Complete Workflow Reference

> **Source:** Combined from UX Research Document, Business Rules & Permissions Doc, Architecture decisions, and team decisions made in project discussions.
> **Last updated:** December 2026
> **Version:** 2.1 — Aligned with ERD (table definitions: TRD section 4)

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Team & Branch Responsibilities](#2-team--branch-responsibilities)
3. [Frontend (Angular) Workflows](#3-frontend-angular-workflows)
4. [Backend (.NET) Workflows](#4-backend-net-workflows)
5. [AI Service (Python/FastAPI) Workflows](#5-ai-service-pythonfastapi-workflows)
6. [Cross-Team: Duplicate Detection Flow](#6-cross-team-duplicate-detection-flow)
7. [Report Lifecycle & Status Transitions](#7-report-lifecycle--status-transitions)
8. [Data & Tech Decisions Made](#8-data--tech-decisions-made)
9. [Role & Permission Matrix](#9-role--permission-matrix)
10. [MVP Feature Priority](#10-mvp-feature-priority)

---

## 1. System Overview

CityPulse AI is an urban issue reporting and management platform connecting:

| Interface | Primary User | Purpose |
|---|---|---|
| Citizen Web App | Citizen / Reporter | Submit reports, track progress via reference number |
| Supervisor Dashboard | Supervisor | Assign tasks, verify resolutions, handle AI failures |
| Field Worker Interface | Field Worker | View assigned jobs, submit evidence |
| Admin Interface | Administrator | Manage users, roles, categories, authorities |

> **🔴 Removed:** Municipal Operator role — no dedicated human reviewer per report.
> The AI generates the report; the citizen reviews, edits, and confirms it.

### High-Level Architecture

```
Angular Frontend (Citizen App + Dashboard)
         │
         ▼
.NET Backend API (ASP.NET Core)   ◄──── Source of Truth (DB, Auth, Business Logic)
         │
         ▼
Python AI Service (FastAPI)       ──── Advisory only, no DB access
         │                             NLP (Arabic text) + CV (Images)
         ▼
PostgreSQL Database + PostGIS extension
```

> **Key principle:** The Python AI service NEVER touches the database directly.
> The .NET backend is the only layer that reads/writes the DB.
> AI service receives data from .NET, computes analysis, returns results to .NET.

---

## 2. Team & Branch Responsibilities

| Branch | Stack | Owns |
|---|---|---|
| **Backend** | C#, ASP.NET Core, EF Core, PostgreSQL | API endpoints, Auth, Business rules, DB, Job orchestration |
| **AI / ML** | Python, FastAPI, AraBERT / CAMeL-BERT | NLP classification, similarity scoring, report generation |
| **Computer Vision** | Python, FastAPI | Image analysis — runs on every report (photos are mandatory) |
| **Frontend** | Angular, Leaflet.js, ngx-leaflet | Citizen app UI, Supervisor dashboard, Field worker interface |

---

## 3. Frontend (Angular) Workflows

### 3.1 Citizen — Report Submission Flow (Updated)

```
[Open App — no login required]
     │
     ▼
[Home Screen — "Report an Issue" button]
     │
     ▼
[Step 1: Media + Description]
├── Upload one photo  ← MANDATORY — submit disabled without photo
└── Write Arabic description (required, non-empty)
     │
     ▼
[Step 2: Location]
├── Auto-detect via browser GPS (navigator.geolocation)
├── Show pin on Leaflet map — citizen can DRAG to correct
├── Write location description (required text)
└── Citizen confirms location
     │
     ▼
[Loading Screen]
└── "AI is analyzing your report..."
    Frontend polls: GET /api/reports/{draftId}/analysis-status
     │
     ▼
[Step 3: Review AI-Generated Report]  ← NEW STEP
├── Citizen sees full generated report:
│   ├── Category        [editable dropdown]
│   ├── Priority        [editable dropdown]
│   ├── Authority       [editable dropdown]
│   └── Summary         [editable textarea]
├── Every field shows: "AI Suggestion" badge + confidence %
└── Citizen can edit any field before confirming
     │
     ▼
[Step 3b — if Duplicate detected (score 0.75–0.85)]
├── "We found a similar report nearby."
│   "Is this the same issue?"
├── [Yes, same issue]  → linked to existing report
└── [No, different]   → continues as new report
     │
     ▼
[Step 4: Confirm & Submit]
     │
     ▼
[Success Screen]
├── Show Reference Number: CPX-2026-XXXXXX
├── "Save this number to track your report"
└── [Track My Report] button
```

**Key Rules:**
- No login required at any step.
- Photo is mandatory — form cannot be submitted without it.
- Citizen never selects category manually at the start — AI classifies first.
- All AI suggestions are labeled clearly and are editable.

**Leaflet.js Implementation:**
- Library: `leaflet` + `ngx-leaflet` (free, open source)
- Tiles: OpenStreetMap (completely free, no API key)
- GPS: Browser native `navigator.geolocation` (free)
- Google Maps API is NOT used

---

### 3.2 Citizen — Report Tracking Flow

```
[Enter Reference Number on /track page]  ← No login needed
     │
     ▼
[Report Status Page]
├── Current status badge
├── Status Timeline:
│   Draft → Submitted → Under Review → Assigned → In Progress → Resolved
├── Citizen-visible notes only (no internal notes shown)
└── Stored in-app notifications: registered users only
```

For registered citizens:
```
[My Reports screen — login required]
└── List of all submitted reports with status badges
```

---

### 3.3 Supervisor — Dashboard Flow (Updated — No Operator)

```
[Sign In → Supervisor Dashboard]
     │
     ▼
[Overview KPIs]
├── Open reports count
├── Reports by category chart
├── Overdue reports alert
├── ⚠ "Needs Manual Review" count  ← AI failed cases
└── Map view of active reports
     │
     ▼
[Report Queue — filters: category, status, date]
     │
     ├── Normal reports: AI analysis completed, citizen confirmed
     └── ⚠ Failed AI reports: manual classification needed
     │
     ▼
[Open Report Detail]
     │
     ├── [Section A: Citizen Submission — read only]
     │   ├── Original Arabic description
     │   ├── Uploaded photo
     │   └── Location on map
     │
     ├── [Section B: AI Analysis Results]
     │   ├── NLP suggested category + confidence %
     │   ├── CV suggested category + confidence %
     │   ├── Final suggested category (after fusion)
     │   └── Suggested priority + authority
     │
     ├── [Section C: Citizen-Confirmed Values]
     │   ├── Category confirmed by citizen
     │   ├── citizen_edited flag (did citizen change AI suggestion?)
     │   └── Summary confirmed by citizen
     │
     └── [Section D: Assignment]
         ├── Assign to: Field Worker dropdown
         └── [Confirm Assignment]
```

> **Note:** Supervisor does NOT review/override AI suggestions for normal reports.
> Citizen already reviewed and confirmed. Supervisor's role is assignment and verification.
> Supervisor ONLY manually classifies reports where AI analysis FAILED.

---

### 3.4 Field Worker — Task Flow

```
[Sign In → My Tasks]
     │
     ▼
[Task List — assigned jobs only, sorted by priority]
     │
     ▼
[Task Detail]
├── Citizen-confirmed description
├── Citizen-confirmed category
├── Citizen-confirmed summary
├── Original citizen photo
├── Location on Leaflet map
└── Current status badge
     │
     ▼
[Start Work → Task: InProgress, Report: In Progress]
     │
     ▼
[Complete Job]
├── Write completion note
├── Upload evidence photos (before/after)
└── [Submit for Verification] → Task: SubmittedForVerification
     │
     ▼
[Supervisor review — saved in TaskReviews]
├── Approved → Task: Completed, Report: Resolved
└── Rejected (reason) → Task: InProgress, Report stays In Progress
```

---

## 4. Backend (.NET) Workflows

### 4.1 Report Draft Submission Endpoint

```
POST /api/reports/draft
         │
         ▼
[Validation Layer]
├── Description: not empty after trim
├── Location description: not empty
├── Coordinates: valid lat/lng, SRID 4326
├── File: MIME type check (not just extension), max 10MB
├── File: REQUIRED — reject if missing
└── No auth required (anonymous allowed)
         │
         ▼
[Persist Draft Report to DB]
├── StatusId = Draft
├── ReferenceNumber generated now (CPX-YYYY-XXXXXX)
├── CitizenId = NULL if anonymous
├── Save: OriginalDescription, LocationDescription, Location
├── Save photo to ReportImages
└── Return: draftReportId
         │
         ▼
[Enqueue AIAnalysisJob immediately]
         │
         ▼
[Return HTTP 202 Accepted + { draftReportId }]
```

> **Rule:** Report is PERSISTED before AI processing begins.
> AI failure does NOT invalidate or delete the draft.

---

### 4.2 Citizen Confirmation Endpoint

```
POST /api/reports/{draftId}/confirm
         │
         ▼
[Citizen submits reviewed + (optionally edited) report]
Body: {
  confirmedCategoryId,
  confirmedPriorityId,
  confirmedAuthorityId,
  confirmedSummary,
  citizenEdited: true/false
}
         │
         ▼
[Save confirmed values to Report]
├── ConfirmedCategoryId, ConfirmedPriorityId, ConfirmedAuthorityId
├── ConfirmedSummary
├── CitizenEdited       ← true if citizen changed any AI field
├── ConfirmedAt
└── Status: Draft → Submitted → Under Review (automatic)
         │
         ▼
[Enqueue DuplicateCheckJob]
         │
         ▼
[Return HTTP 201 Created + { referenceNumber }]
```

---

### 4.3 AI Analysis Orchestration (Backend Side)

```
[AIAnalysisJob picks up draft report]
         │
         ▼
[Call NLP Service — POST /api/classify]        [Call CV Service — POST /api/classify-image]
{ description: "Arabic text" }                  { image_url: "path/to/photo.jpg" }
         │                                                │
         └──────────────── (parallel) ───────────────────┘
                                  │
                                  ▼
                    [Fusion Rule in .NET Backend]
                    ├── Both agree    → use agreed category
                    ├── Disagree      → use higher confidence result
                    └── One fails     → use the other, log failure
                                  │
                                  ▼
              [Call Report Generation — POST /api/generate-report]
              { category, confidence, description, location_description }
                                  │
                                  ▼
              [Save AIAnalyses record — SEPARATE from original report]
              ├── AnalysisVersion
              ├── NlpCategoryId, NlpConfidence
              ├── CvCategoryId, CvConfidence
              ├── SuggestedCategoryId, SuggestedPriorityId
              ├── SuggestedAuthorityId (from the category's authority)
              ├── GeneratedSummary
              ├── ProcessingStatus: COMPLETED / FAILED / PENDING
              ├── ModelName, ModelVersion
              └── ProcessedAt
                                  │
                                  ▼
              [Notify Frontend: AI analysis ready — citizen can review]
```

---

### 4.4 Duplicate Detection Job

```
[DuplicateCheckJob — runs after citizen confirms]
         │
         ▼
[PostGIS Query — find open reports within 100m of same category]
SELECT r.* FROM "Reports" r
JOIN "ReportStatuses" s ON s."Id" = r."StatusId"
WHERE ST_DWithin(r."Location", @newLocation, 100)
AND r."ConfirmedCategoryId" = @confirmedCategoryId
AND s."Name" NOT IN ('Draft', 'Resolved', 'Rejected')
AND r."Id" <> @newReportId
         │
         ▼
[Send to Python AI — POST /api/similarity]
{ new_text: "...", candidates: [{ id, description }, ...] }
         │
         ▼
[Receive similarity scores]
         │
         ├── Score > 0.85
         │        ▼
         │   AUTO-LINK as Duplicate
         │   ├── Save DuplicateChecks record
         │   │   { NewReportId, CandidateReportId, SimilarityScore, DecisionStatus: AutoLinked }
         │   └── Notify registered citizen: "Your report was linked to an existing report"
         │
         ├── Score 0.75 – 0.85
         │        ▼
         │   FLAG for Citizen Confirmation
         │   └── Frontend shows: "We found a similar report nearby.
         │        Is this the same issue? [Yes] [No]"
         │        │
         │   [Yes] → DuplicateChecks { DecisionStatus: CitizenConfirmed }
         │   [No]  → DecisionStatus: CitizenRejected, report remains independent
         │
         └── Score < 0.75
                  ▼
             Independent report — no action
         │
         ▼
[NO automatic delete — only linking]
[DuplicateChecks record kept for every candidate checked]
```

---

### 4.5 Status Transition Enforcement

```
[PUT /api/reports/{id}/status]
         │
         ▼
[Authorization check: does this role allow this transition?]
         │
         ▼
[Allowed transitions enforced in backend:]

Draft          → Submitted     (System — after citizen confirms)
Submitted      → Under Review  (System — automatic)
Under Review   → Assigned      (Supervisor — must specify worker)
Under Review   → Rejected      (Supervisor — reason REQUIRED)
Assigned       → In Progress   (Field Worker)
In Progress    → Resolved      (Supervisor — after verifying evidence)
Resolved       → Reopened      (Supervisor — reason REQUIRED)
Reopened       → Under Review  (System — automatic)
         │
         ▼
[Create ReportStatusHistory record]
├── OldStatusId
├── NewStatusId
├── ChangedById (NULL = system)
├── CreatedAt
└── Reason (mandatory for Rejected and Reopened)
```

---

### 4.6 AI Failure Handling

```
[Python service unreachable or returns error or confidence < 0.50]
         │
         ▼
[.NET backend catches exception / low confidence]
         │
         ▼
[AIAnalyses.ProcessingStatus = FAILED]
└── Each try saved in AIAnalysisAttempts
    (AttemptNumber, Status, ErrorMessage, StartedAt, CompletedAt)
         │
         ▼
[Report remains in Draft — citizen cannot review yet]
         │
         ▼
[Retry job enqueued — max 3 attempts, exponential backoff]
         │
         ▼
[After 3 failures → Report flagged as "Needs Manual Review"]
└── Supervisor dashboard shows: "AI analysis unavailable"
    Supervisor manually classifies and assigns
```

---

### 4.7 Authentication & Authorization

```
[ASP.NET Core Identity + JWT]
         │
         ▼
[Anonymous endpoints — no token needed]
├── POST /api/reports/draft
├── POST /api/reports/{id}/confirm
├── POST /api/reports/{id}/duplicate-response
└── GET  /api/reports/track/{referenceNumber}
         │
         ▼
[Authenticated endpoints — JWT required]
├── Citizen:     own reports only
├── FieldWorker: assigned tasks only
├── Supervisor:  all reports + assignment + verification
└── Admin:       users, roles, categories
```

---

## 5. AI Service (Python/FastAPI) Workflows

### 5.1 AI Service Boundaries

```
✅ What AI Service DOES:
├── Receives data FROM .NET backend via HTTP POST
├── Runs NLP classification on Arabic text (ML team)
├── Runs image classification (CV team — runs on EVERY report)
├── Computes text similarity (cosine similarity via embeddings)
├── Suggests category + confidence score
├── Suggests priority (authority comes from the category)
├── Generates structured report summary
└── Returns structured JSON to .NET

❌ What AI Service does NOT do:
├── Connect to PostgreSQL database
├── Make final decisions
├── Modify or delete reports
└── Communicate with Angular frontend directly
```

---

### 5.2 Classification Flow (NLP)

```
[POST /api/classify from .NET backend]
Input: { description: "Arabic text" }
         │
         ▼
[Arabic text preprocessing]
├── Normalize Arabic characters
├── Remove diacritics if needed
└── Tokenize
         │
         ▼
[CAMeL-BERT / AraBERT embedding]
         │
         ▼
[Classification head]
├── Garbage / Waste
├── Potholes / Road Damage
├── Broken Traffic Signals
├── Standing Water / Flooding
└── Other / Unclear
         │
         ▼
[Return: { category, confidence, model_name, model_version }]
         │
         ▼
[If confidence < 0.50 → .NET flags for Supervisor manual review]
```

---

### 5.3 Image Classification Flow (CV) — Runs on Every Report

```
[POST /api/classify-image from .NET backend]
Input: { image_url: "path/to/photo.jpg" }
         │
         ▼
[Image preprocessing]
├── Resize / normalize
└── Prepare tensor
         │
         ▼
[CV Model inference]
         │
         ▼
[Return: { category, confidence, model_name, model_version }]
```

> Photos are MANDATORY (BR-13), so CV runs on every single report.

---

### 5.4 Report Generation Flow

```
[POST /api/generate-report from .NET backend]
Input: {
  category: "pothole",
  confidence: 0.91,
  description: "Arabic text",
  location_description: "near the school"
}
         │
         ▼
[Generate structured output]
├── suggested_priority: "high" / "medium" / "low"
└── generated_summary: "Road damage detected near described area..."
         │
         ▼
[Return structured JSON to .NET]
[.NET adds SuggestedAuthorityId from the category, saves in AIAnalyses]
[Frontend shows it to citizen for review]
```

---

### 5.5 Similarity Scoring Flow (Duplicate Detection)

```
[POST /api/similarity from .NET backend]
Input: {
  new_text: "Arabic description",
  candidates: [ { id, description }, ... ]
}
         │
         ▼
[Encode new_text with Arabic sentence transformer]
         │
         ▼
[Encode all candidate descriptions]
         │
         ▼
[Compute cosine_similarity(new_embedding, candidate_embeddings)]
         │
         ▼
[Return: [ { id, score }, ... ] sorted descending]
         │
         ▼
[.NET backend applies thresholds:]
├── score > 0.85  → auto-link
├── 0.75–0.85     → ask citizen
└── < 0.75        → independent
```

**Model recommendation:** `CAMeL-Lab/bert-base-arabic-camelbert-mix`

---

### 5.6 Confidence Thresholds Summary

| Confidence Level | Behavior |
|---|---|
| `>= 0.75` | Show suggestion normally to citizen |
| `0.50 – 0.75` | Show suggestion with low-confidence warning |
| `< 0.50` | Flag for Supervisor manual review — not shown to citizen |

---

## 6. Cross-Team: Duplicate Detection Flow

Full end-to-end flow across all three layers:

```
[Citizen submits and confirms report]
         │
         ▼
[.NET: Save confirmed report to DB]
         │
         ▼
[.NET: PostGIS query — find open reports within 100m, same ConfirmedCategoryId]
         │
         ▼
[.NET: Send to Python /api/similarity]
→ { new_text, candidates: [{id, description}] }
         │
         ▼
[Python: Compute similarity scores]
→ [{ id, score }]
         │
         ▼
[.NET: Apply threshold rules]
         │
         ├── score > 0.85
         │        ▼
         │   Auto-link (no human needed)
         │   DuplicateChecks { DecisionStatus: AutoLinked }
         │   Registered citizen notified in-app
         │
         ├── score 0.75–0.85
         │        ▼
         │   Frontend asks citizen:
         │   "Similar report found nearby — same issue?"
         │   [Yes] → DuplicateChecks { DecisionStatus: CitizenConfirmed }
         │   [No]  → Independent report
         │
         └── score < 0.75
                  ▼
             No action — report is independent
         │
         ▼
[NO automatic delete — reports only linked, never removed]
```

---

## 7. Report Lifecycle & Status Transitions

```
                    ┌─────────────┐
                    │    DRAFT    │ ← Citizen submits photo + description
                    └──────┬──────┘
                           │ AI analysis completes
                           ▼
                    ┌─────────────┐
                    │  [AI REVIEW]│ ← Citizen reviews + edits AI report
                    │  SCREEN     │
                    └──────┬──────┘
                           │ Citizen confirms
                           ▼
                    ┌─────────────┐
                    │  SUBMITTED  │
                    └──────┬──────┘
                           │ Automatic
                           ▼
                    ┌─────────────┐
                    │UNDER REVIEW │ ← Supervisor assigns worker
                    └──────┬──────┘
              ┌────────────┤
              ▼            ▼
        ┌──────────┐  ┌──────────┐
        │ REJECTED │  │ ASSIGNED │ ← Worker assigned
        │(+reason) │  └────┬─────┘
        └──────────┘       │ Field Worker starts
                           ▼
                    ┌─────────────┐
                    │ IN PROGRESS │
                    └──────┬──────┘
                           │ Worker submits evidence
                           │ Supervisor verifies
                           ▼
                    ┌─────────────┐
                    │  RESOLVED   │
                    └──────┬──────┘
                           │ Supervisor reopens (+ reason)
                           ▼
                    ┌─────────────┐
                    │  REOPENED   │ → Under Review (automatic)
                    └─────────────┘
```

**Transition Rules:**
- Every transition creates a `ReportStatusHistory` record (ChangedById, CreatedAt, Reason).
- A report has one task. Reassigning or reopening adds a `TaskAssignments` row; only one is active.
- Task status changes are logged in `TaskStatusHistory`.
- `Draft → Submitted → Under Review` are all automatic (system-triggered).
- `Rejected` and `Reopened` require a written reason — enforced in backend.
- Assignment cancels automatically when status returns to Under Review.
- No status skipping allowed.

---

## 8. Data & Tech Decisions Made

### Database
| Decision | Choice | Reason |
|---|---|---|
| Database | **PostgreSQL** | PostGIS support for geospatial queries |
| Approach | **Code First + EF Core Migrations** | Familiar from SQL Server experience |
| ORM | **EF Core + Npgsql** | Transfers existing EF Core knowledge |
| Spatial extension | **PostGIS + NetTopologySuite** | Enables distance-based duplicate search |
| Coordinate system | **SRID 4326** (WGS84) | Standard for GPS/map data |
| Location storage | **PostGIS `geography(Point,4326)` + text description** | Text for humans, coords for queries |

### Maps & Location
| Decision | Choice | Reason |
|---|---|---|
| Map library | **Leaflet.js + ngx-leaflet** | Free, open-source, 42k+ GitHub stars |
| Map tiles | **OpenStreetMap** | 100% free, no API key |
| GPS | **browser navigator.geolocation** | Built-in, free |
| Google Maps API | ❌ NOT used | Paid, unnecessary for MVP |

### AI / NLP
| Decision | Choice | Reason |
|---|---|---|
| Language for reports | **Arabic** | Realistic for Egyptian users |
| NLP model | **CAMeL-BERT / AraBERT** | Purpose-built for Arabic NLP |
| AI role | **Advisory — citizen confirms** | Citizen is final reviewer, not Operator |
| AI DB access | **None** | .NET is sole DB gateway |
| Duplicate merge | **Automated threshold (0.85) + citizen confirm (0.75–0.85)** | No Operator in system |
| Photo requirement | **Mandatory** | Required for CV analysis |
| Anonymous reports | **Supported** | CitizenId = NULL, tracked by reference number |

### Dataset Strategy
| Source | Use |
|---|---|
| Team-generated Arabic reports (~300) | Gold standard — 10 members × 30 reports |
| 311 NYC / Chicago Open Data | Category/priority structure reference |
| GPT/Claude-generated Arabic samples | Data augmentation |
| SemEval / HARD Arabic datasets | NLP classification baseline |

---

## 9. Role & Permission Matrix

| Action | Citizen | Field Worker | Supervisor | Admin |
|---|:---:|:---:|:---:|:---:|
| Submit report (no login) | ✅ | ❌ | ❌ | ❌ |
| Review & edit AI-generated report | ✅ | ❌ | ❌ | ❌ |
| Confirm duplicate question | ✅ | ❌ | ❌ | ❌ |
| Track report by reference number | ✅ | ❌ | ❌ | ❌ |
| View own reports (login) | ✅ | ✅ (if submitted) | ✅ | ✅ |
| View all report queue | ❌ | Assigned only | ✅ | Support only |
| Manually classify failed AI reports | ❌ | ❌ | ✅ | ❌ |
| Assign report to field worker | ❌ | ❌ | ✅ | Config only |
| Update work progress | ❌ | ✅ (assigned only) | Oversight | ❌ |
| Verify & mark resolved | ❌ | Submit only | ✅ | ❌ |
| Reopen report (+reason) | ❌ | ❌ | ✅ | ❌ |
| View analytics dashboard | Personal only | Own workload | ✅ | ✅ system-wide |
| Manage users/roles | ❌ | ❌ | ❌ | ✅ |
| Manage categories | ❌ | ❌ | ❌ | ✅ |
| Manage authorities | ❌ | ❌ | ❌ | ✅ |

> **🔴 Removed:** Municipal Operator — no longer exists in the system.

---

## 10. MVP Feature Priority

| Feature | Team | Priority |
|---|---|---|
| Anonymous report submission | Backend + Frontend | ✅ MVP |
| Photo upload (mandatory) | Backend + Frontend | ✅ MVP |
| Leaflet map location picker + GPS | Frontend | ✅ MVP |
| AI category classification (NLP) | AI + Backend | ✅ MVP |
| AI image classification (CV) | CV + Backend | ✅ MVP |
| AI report generation (summary + authority) | AI + Backend | ✅ MVP |
| Citizen review + edit of AI report | Frontend + Backend | ✅ MVP |
| Duplicate detection + auto-link (>0.85) | Backend + AI | ✅ MVP |
| Duplicate confirmation question (0.75–0.85) | Frontend + Backend | ✅ MVP |
| Reference number generation + tracking | Backend + Frontend | ✅ MVP |
| Report tracking without login | Backend + Frontend | ✅ MVP |
| Authentication + role-based access | Backend | ✅ MVP |
| Supervisor dashboard + assignment | Backend + Frontend | ✅ MVP |
| Failed AI queue for Supervisor | Backend + Frontend | ✅ MVP |
| Field worker task + evidence upload | Backend + Frontend | ✅ MVP |
| Status history / audit trail | Backend | ✅ MVP |
| In-app notifications | Backend + Frontend | ✅ MVP |
| Operational analytics dashboard | Backend + Frontend | ✅ MVP |
| Operator review per report | — | 🔴 REMOVED |
| Public issue map | — | ❌ Post-MVP |
| SLA timers / escalation | — | ❌ Post-MVP |
| Predictive hotspot analysis | AI | ❌ Post-MVP |
| SMS / Email / Push Notifications | Backend | ❌ Post-MVP |
| Native mobile app | — | ❌ Post-MVP |

---

*Document compiled from: CityPulse UX Research Document (Nov 2026), Business Rules v2.1, ERD, Architecture discussions, and team technical decisions — December 2026*
