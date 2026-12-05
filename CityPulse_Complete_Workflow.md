# CityPulse AI — Complete Workflow Reference

> **Source:** Combined from UX Research Document, Business Rules & Permissions Doc, Architecture decisions, and team decisions made in project discussions.
> **Last updated:** December 2026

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
| Citizen Mobile App | Citizen / Reporter | Submit reports, track progress |
| Municipality Dashboard | Operator / Supervisor | Review, classify, assign reports |
| Field Worker Interface | Field Worker | View assigned jobs, submit evidence |
| Admin Interface | Administrator | Manage users, roles, categories |

### High-Level Architecture

```
Angular Frontend (Citizen App + Dashboard)
         │
         ▼
.NET Backend API (ASP.NET Core)   ◄──── Source of Truth (DB, Auth, Business Logic)
         │
         ▼
Python AI Service (FastAPI)       ──── Advisory only, no DB access
         │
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
| **AI / ML** | Python, FastAPI, AraBERT / CAMeL-BERT | NLP classification, similarity scoring, priority suggestions |
| **Computer Vision** | Python | Image analysis of uploaded report photos |
| **Frontend** | Angular, Leaflet.js, ngx-leaflet | Citizen app UI, Operator dashboard, Field worker interface |

---

## 3. Frontend (Angular) Workflows

### 3.1 Citizen — Report Submission Flow

```
[Open App]
     │
     ▼
[Home Screen — "Report an Issue" button]
     │
     ▼
[Media Step]
├── Upload photo(s)   (optional per product decision)
└── Skip
     │
     ▼
[Description Step]
└── Write Arabic description (required, non-empty)
     │
     ▼
[Category Step]
├── Select: Garbage / Potholes / Broken Signals / Standing Water
└── Select: "Not Sure" / Other
     │
     ▼
[Location Step — Leaflet.js + OpenStreetMap]
├── Auto-detect via browser GPS (navigator.geolocation)
├── Show pin on map — citizen can DRAG to correct
└── Citizen confirms location
     │
     ▼
[Review Screen]
└── Show summary: description, category, location, photo(s)
     │
     ▼
[Submit]
     │
     ▼
[Success Screen]
└── Show stable Report Reference ID
     │
     ▼
[My Reports — Track status]
```

**Leaflet.js Implementation Notes:**
- Library: `leaflet` + `ngx-leaflet` (free, open source)
- Tiles: OpenStreetMap (completely free, no API key)
- GPS: Browser native `navigator.geolocation` (free, no API key needed)
- Google Maps API is NOT required

---

### 3.2 Citizen — Report Tracking Flow

```
[My Reports screen]
     │
     ▼
[List of own submitted reports with current status badge]
     │
     ▼
[Report Details screen]
├── Original description (read-only)
├── Location on mini-map
├── Status Timeline:
│   Submitted → Under Review → Assigned → In Progress → Resolved
└── Status-change notes (citizen-visible only, not internal)
```

---

### 3.3 Municipal Operator — Dashboard Review Flow

```
[Sign In → Dashboard]
     │
     ▼
[Overview KPIs]
├── Open reports count
├── Reports by category chart
├── Overdue reports alert
└── Map view of active reports
     │
     ▼
[Report Queue — with filters: category, status, area, date]
     │
     ▼
[Open Report Detail]
     │
     ├── [Section A: Citizen Submission]
     │   ├── Original Arabic description (read-only, never modified)
     │   ├── Uploaded media
     │   └── Confirmed location on map
     │
     ├── [Section B: AI Suggestions — clearly labeled "AI Suggestion"]
     │   ├── Suggested Category + Confidence %
     │   ├── Suggested Priority + Reason
     │   └── [Override button → Operator sets confirmed values]
     │
     ├── [Section C: Duplicate Candidates]
     │   ├── List of similar open reports within radius
     │   ├── Each shows: distance, similarity %, category match
     │   └── [Confirm Duplicate] or [Reject — not duplicate]
     │
     └── [Section D: Assignment]
         ├── Assign to: Field Worker / Team dropdown
         └── [Confirm Assignment]
```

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
├── Issue description
├── Category
├── Original citizen photos
├── Location on Leaflet map
└── Current status badge
     │
     ▼
[Start Work → Status: In Progress]
     │
     ▼
[Complete Job]
├── Write completion note
├── Upload evidence photos (before/after)
└── [Submit for Verification]
     │
     ▼
[Operator/Supervisor verifies → Status: Resolved]
```

---

## 4. Backend (.NET) Workflows

### 4.1 Report Submission Endpoint

```
POST /api/reports
         │
         ▼
[Validation Layer]
├── Description: not empty after trim
├── Coordinates: valid lat/lng, SRID 4326
├── File validation: check actual content-type, not just extension
└── File size within limit
         │
         ▼
[Persist Report to DB]
├── Save: description (original, never modified), location, category,
│         media references, citizenId, timestamp
└── Return: stable Report ID
         │
         ▼
[Enqueue Background Job]
└── AI Analysis Job (database-backed, idempotent)
         │
         ▼
[Return 201 Created + Report ID to Frontend]
```

> **Rule:** Report is PERSISTED before AI processing begins.
> AI failure does NOT invalidate or delete the report.

---

### 4.2 AI Analysis Orchestration (Backend Side)

```
[Background Job picks up report]
         │
         ▼
[Fetch nearby open reports from DB]
├── PostGIS query: ST_DWithin(location, newLocation, 100m)
├── Filter: same category, status NOT IN (Resolved, Rejected)
└── Select: Id, Description
         │
         ▼
[Call Python AI Service]
├── Send: { new_description, new_location, candidate_reports[] }
└── Receive: { category, confidence, priority, similar_reports[{id, score}] }
         │
         ▼
[Validate AI Response]
├── If response invalid or service unreachable:
│   └── Mark job as: AI_FAILED, keep report available for manual review
└── If valid:
     │
     ▼
[Save AI Analysis Record — SEPARATE from original report]
├── ai_category, ai_confidence, ai_priority
├── model_name, model_version
├── duplicate_candidates [{ report_id, similarity_score }]
├── processing_status: COMPLETED / FAILED / PENDING
└── processed_at timestamp
         │
         ▼
[Notify Operator dashboard — new report ready for review]
```

---

### 4.3 Duplicate Detection Endpoint (Backend Logic)

```
[Operator opens report with AI analysis]
         │
         ▼
[Backend returns duplicate_candidates from AI analysis record]
Each candidate includes:
├── report_id
├── distance_meters (from PostGIS)
├── similarity_score (from Python NLP)
├── candidate category
└── candidate status
         │
         ▼
[Operator decision via API: POST /api/reports/{id}/duplicates/{candidateId}]
├── body: { action: "confirm" }  → link reports as duplicates
└── body: { action: "reject" }  → mark as not duplicate
         │
         ▼
[NO automatic merge or delete in MVP]
[StatusHistory record created for the action]
```

---

### 4.4 Status Transition Enforcement

```
[PUT /api/reports/{id}/status]
         │
         ▼
[Authorization check: does this role allow this transition?]
         │
         ▼
[Allowed transitions table enforced in backend:]

Submitted      → Under Review     (Operator)
Submitted      → Rejected         (Operator, requires reason)
Under Review   → Needs More Info  (Operator)
Needs More Info→ Under Review     (Citizen response / Operator)
Under Review   → Assigned         (Operator, must specify worker)
Assigned       → In Progress      (Field Worker)
In Progress    → Resolved         (Field Worker submits, Operator verifies)
Resolved       → Reopened         (Operator/Supervisor, requires reason)
         │
         ▼
[Create StatusHistory record]
├── old_status
├── new_status
├── actor_id
├── timestamp
└── optional note/reason
```

---

### 4.5 Authentication & Authorization

```
[ASP.NET Core Identity]
         │
         ▼
[JWT Token issued on login]
         │
         ▼
[Every request: validate token + check role/claims]
         │
         ▼
[Resource-level scope enforcement]
├── Citizen: can only access OWN reports
├── Field Worker: can only access ASSIGNED jobs
├── Operator: authorized scope (service area)
└── Supervisor: team/area scope
```

---

## 5. AI Service (Python/FastAPI) Workflows

### 5.1 AI Service Boundaries

```
✅ What AI Service DOES:
├── Receives data FROM .NET backend via HTTP
├── Runs NLP classification on Arabic text
├── Computes text similarity (cosine similarity via embeddings)
├── Suggests category + confidence score
├── Suggests priority (rule-based initially)
└── Returns structured JSON to .NET

❌ What AI Service does NOT do:
├── Connect to PostgreSQL database
├── Make final business decisions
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
[AraBERT / CAMeL-BERT embedding]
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
[Return: { category, confidence_score }]
         │
         ▼
[If confidence < threshold → flag for human review]
```

---

### 5.3 Similarity Scoring Flow (Duplicate Detection)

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
[.NET backend filters: score > 0.75 → show to operator as candidates]
```

**Model recommendation:** `CAMeL-Lab/bert-base-arabic-camelbert-mix`
or `sentence-transformers` with an Arabic-compatible model.

---

### 5.4 AI Failure Handling

```
[Python service unreachable or returns error]
         │
         ▼
[.NET backend catches exception]
         │
         ▼
[AI Analysis Record saved with status: FAILED]
├── Track: attempt_count, last_error, failed_at
└── Report remains fully available for MANUAL review
         │
         ▼
[Operator dashboard shows: "AI analysis unavailable — manual review required"]
         │
         ▼
[Retry job is enqueued — idempotent, no duplicate side effects]
```

---

## 6. Cross-Team: Duplicate Detection Flow

This is the full end-to-end flow across all three layers:

```
[Citizen submits report]
         │
         ▼
[.NET: Save report to DB]
         │
         ▼
[.NET: PostGIS query — find open reports within 100m of same category]
         │
         ▼
[.NET: Send to Python] → { new_text, candidates[] }
         │
         ▼
[Python: Compute similarity scores] → { id, score }[]
         │
         ▼
[.NET: Filter scores > 0.75, save as AI analysis duplicate_candidates]
         │
         ▼
[Operator opens report on dashboard]
         │
         ▼
[Angular: Shows duplicate candidates panel]
└── Each candidate: distance, similarity %, map pin
         │
         ▼
[Operator decision]
├── [Confirm Duplicate] → .NET links reports, creates StatusHistory
└── [Reject] → .NET marks rejected, creates StatusHistory
         │
         ▼
[NO automatic merge or delete — human always decides]
```

---

## 7. Report Lifecycle & Status Transitions

```
                    ┌─────────────┐
                    │  SUBMITTED  │ ← Citizen submits
                    └──────┬──────┘
                           │ Operator
              ┌────────────┼────────────┐
              ▼            ▼            ▼
        ┌──────────┐ ┌──────────┐ ┌──────────┐
        │ REJECTED │ │NEEDS MORE│ │  UNDER   │
        │(+reason) │ │   INFO   │ │  REVIEW  │
        └──────────┘ └────┬─────┘ └────┬─────┘
                          │Citizen/Op   │ Operator
                          └────────────►│
                                        ▼
                                  ┌──────────┐
                                  │ ASSIGNED │ ← Worker assigned
                                  └────┬─────┘
                                       │ Field Worker
                                       ▼
                                  ┌──────────┐
                                  │IN PROGRESS│
                                  └────┬──────┘
                                       │ Worker submits evidence
                                       │ + Operator verifies
                                       ▼
                                  ┌──────────┐
                                  │ RESOLVED │
                                  └────┬─────┘
                                       │ Operator/Supervisor
                                       ▼
                                  ┌──────────┐
                                  │ REOPENED │ ← (+ reason required)
                                  └──────────┘
```

**Rules:**
- Every transition creates a `StatusHistory` record (actor, timestamp, reason)
- Arbitrary status skips are not allowed
- Rejection and Reopening always require a written reason

---

## 8. Data & Tech Decisions Made

### Database
| Decision | Choice | Reason |
|---|---|---|
| Database | **PostgreSQL** | PostGIS support for geospatial queries |
| ORM | **EF Core + Npgsql** | Ahmed's existing EF Core knowledge transfers |
| Spatial extension | **PostGIS + NetTopologySuite** | Enables distance-based duplicate search |
| Coordinate system | **SRID 4326** (WGS84 lat/lng) | Standard for GPS/map data |

### Maps & Location
| Decision | Choice | Reason |
|---|---|---|
| Map library | **Leaflet.js + ngx-leaflet** | Free, open-source, 42k+ GitHub stars |
| Map tiles | **OpenStreetMap** | 100% free, no API key |
| GPS | **browser navigator.geolocation** | Built-in, free, no API needed |
| Google Maps API | ❌ NOT used | Paid, unnecessary for MVP |

### AI / NLP
| Decision | Choice | Reason |
|---|---|---|
| Language for reports | **Arabic** | Realistic for Egyptian users, stronger project |
| NLP model | **AraBERT / CAMeL-BERT** | Purpose-built for Arabic NLP |
| AI role | **Advisory only** | Humans make all final decisions |
| AI DB access | **None** | .NET is sole DB gateway |
| Duplicate merge | **Manual only (MVP)** | Safety, operator stays in control |

### Dataset Strategy
| Source | Use |
|---|---|
| Team-generated Arabic reports (~300) | Gold standard training data, 10 members × 30 reports |
| 311 NYC / Chicago Open Data | Category/priority structure reference |
| GPT/Claude-generated Arabic samples | Data augmentation |
| SemEval / HARD Arabic datasets | NLP classification baseline |

---

## 9. Role & Permission Matrix

| Action | Citizen | Operator | Field Worker | Supervisor | Admin |
|---|:---:|:---:|:---:|:---:|:---:|
| Submit report | ✅ | Optional | ❌ | Optional | Optional |
| View own reports | ✅ | If reporter | If reporter | If reporter | If reporter |
| View report queue | ❌ | ✅ (scope) | Assigned only | ✅ (team scope) | Support only |
| Review AI suggestions | ❌ | ✅ | ❌ | Optional | ❌ |
| Edit category/priority | ❌ | ✅ | ❌ | Optional | ❌ |
| Confirm/reject duplicate | ❌ | ✅ | ❌ | Optional | ❌ |
| Assign report | ❌ | ✅ | ❌ | ✅ | Config only |
| Update work progress | ❌ | ❌ | ✅ (assigned) | Oversight | ❌ |
| Mark resolved | ❌ | ✅ (verify) | Submit only | ✅ | ❌ |
| View analytics | Personal only | Scope | Own workload | Team/area | System-wide |
| Manage users/roles | ❌ | ❌ | ❌ | ❌ | ✅ |

> **MVP Note:** Operator and Supervisor CAN be combined into one role for MVP.
> Keep authorization flexible so they can be separated later.

---

## 10. MVP Feature Priority

| Feature | Team | Priority |
|---|---|---|
| Authentication + role-based access | Backend | ✅ MVP |
| Submit Arabic report with location | Backend + Frontend | ✅ MVP |
| Photo upload | Backend + Frontend | ✅ MVP |
| Leaflet map location picker + GPS | Frontend | ✅ MVP |
| Report tracking / status timeline | Frontend + Backend | ✅ MVP |
| AI category classification | AI + Backend | ✅ MVP |
| AI priority suggestion | AI + Backend | ✅ MVP |
| Duplicate candidate detection | Backend + AI + Frontend | ✅ MVP |
| Operator review + override | Backend + Frontend | ✅ MVP |
| Report assignment to field worker | Backend + Frontend | ✅ MVP |
| Field worker task + evidence | Backend + Frontend | ✅ MVP |
| Operational analytics dashboard | Backend + Frontend | ✅ MVP |
| Status history / audit trail | Backend | ✅ MVP |
| Public issue map | — | ❌ Post-MVP |
| SLA timers / escalation | — | ❌ Post-MVP |
| Predictive hotspot analysis | AI | ❌ Post-MVP |
| Advanced notifications | Backend | ❌ Post-MVP |

---

*Document compiled from: CityPulse UX Research Document (Nov 2026), Business Rules & Permissions Document, Architecture discussions, and team technical decisions.*
