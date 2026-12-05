# Technical Requirements Document (TRD)
# CityPulse AI — Urban Issue Reporting & Management Platform
> **Version 2.0 — Municipal Operator Removed — Citizen Reviews AI Report**

---

| Field | Details |
|---|---|
| **Product** | CityPulse AI |
| **Version** | 2.0 — MVP Updated |
| **Date** | December 2026 |
| **Major Change** | Operator role removed; citizen reviews and confirms AI-generated report |
| **Audience** | Backend, Frontend, ML, CV Engineers |

---

## Table of Contents

1. [System Architecture](#1-system-architecture)
2. [Technology Stack](#2-technology-stack)
3. [Backend Requirements (.NET)](#3-backend-requirements-net)
4. [Database Schema](#4-database-schema)
5. [AI Service Requirements (Python)](#5-ai-service-requirements-python)
6. [Frontend Requirements (Angular)](#6-frontend-requirements-angular)
7. [API Contract](#7-api-contract)
8. [Cross-Team Integration Rules](#8-cross-team-integration-rules)
9. [Security Requirements](#9-security-requirements)
10. [Error Handling Standards](#10-error-handling-standards)
11. [Development Methodology](#11-development-methodology)
12. [Team Workflow & Git Strategy](#12-team-workflow--git-strategy)
13. [Definition of Done](#13-definition-of-done)

---

## 1. System Architecture

### 1.1 High-Level Overview

```
┌──────────────────────────────────────────────┐
│            Angular Frontend (Web)             │
│  Citizen App │ Supervisor Dashboard │ Worker  │
└───────────────────────┬──────────────────────┘
                        │ HTTPS / REST
                        ▼
┌──────────────────────────────────────────────┐
│         ASP.NET Core Backend API             │  ◄── Single Source of Truth
│  Auth │ Business Logic │ DB │ Jobs           │
└──────────────┬───────────────────────────────┘
               │ HTTP (internal)
               ▼
┌──────────────────────────────────────────────┐
│          Python AI Services (FastAPI)         │
│  NLP (Arabic Text) │ CV (Images)              │
│  Duplicate Scoring │ Report Generation        │
│      ⚠ Advisory Only — Zero DB Access        │
└──────────────────────────────────────────────┘
               │ (via .NET only)
               ▼
┌──────────────────────────────┐
│  PostgreSQL + PostGIS        │
└──────────────────────────────┘
```

### 1.2 Architecture Principles

| Principle | Rule |
|---|---|
| **Single DB gateway** | Only .NET reads/writes DB. AI = zero direct DB access. |
| **Citizen is the final reviewer** | AI generates the report; citizen reviews, edits, and confirms. |
| **Report immutability** | Original photo, description, and location never modified after confirmation. |
| **AI failure resilience** | AI failure must not block submission or delete any data. |
| **No Operator role** | Supervisor handles only exceptions and failed AI cases. |
| **Anonymous support** | Reports can be submitted without login; tracked by reference number. |

---

## 2. Technology Stack

### 2.1 Backend

| Component | Technology |
|---|---|
| Framework | ASP.NET Core 8 |
| Language | C# 12 |
| ORM | Entity Framework Core 8 + Npgsql (Code First) |
| Background Jobs | Hangfire or .NET BackgroundService |
| Auth | ASP.NET Core Identity + JWT |
| Spatial | NetTopologySuite + PostGIS |
| API Docs | Swagger / OpenAPI (from day one) |

### 2.2 Database

| Component | Technology |
|---|---|
| Database | PostgreSQL 15+ |
| Spatial Extension | PostGIS (ST_DWithin geo queries) |
| Coordinate System | SRID 4326 (WGS84) |
| Migrations | EF Core Migrations (Code First) |

### 2.3 AI Services

| Component | Technology |
|---|---|
| API Framework | Python FastAPI |
| NLP Model | CAMeL-Lab/bert-base-arabic-camelbert-mix |
| CV Model | To be decided by CV team |
| Similarity | sentence-transformers + cosine similarity |
| Priority | Rule-based initially |

### 2.4 Frontend

| Component | Technology |
|---|---|
| Framework | Angular (latest stable) |
| Map Library | Leaflet.js + ngx-leaflet |
| Map Tiles | OpenStreetMap (free, no API key) |
| GPS | browser navigator.geolocation |

---

## 3. Backend Requirements (.NET)

### 3.1 Code First — PostgreSQL Setup

```csharp
// Program.cs
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseNpgsql(
        connectionString,
        npgsql => npgsql.UseNetTopologySuite()
    )
);
```

```bash
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
dotnet add package NetTopologySuite
dotnet ef migrations add InitialCreate
dotnet ef database update
```

### 3.2 Project Structure

```
CityPulse.API/
├── Controllers/
│   ├── ReportsController.cs
│   ├── AuthController.cs
│   ├── TasksController.cs
│   └── AdminController.cs
├── Application/
│   ├── Reports/
│   │   ├── Commands/   (CreateReport, ConfirmReport, UpdateStatus, AssignReport)
│   │   └── Queries/    (GetReport, GetReportQueue, GetFailedAIReports)
│   ├── AI/
│   │   └── Commands/   (TriggerAIAnalysis, RetryAIJob)
│   └── Users/
├── Domain/
│   ├── Entities/       (Report, AIAnalysis, StatusHistory, DuplicateLink...)
│   ├── Enums/          (ReportStatus, Priority, Category...)
│   └── ValueObjects/
├── Infrastructure/
│   ├── Persistence/    (AppDbContext, Migrations)
│   ├── AI/             (AIServiceClient — HTTP to Python)
│   ├── Storage/        (File upload)
│   └── BackgroundJobs/ (AI analysis job, duplicate check job)
└── Shared/
    └── DTOs/
```

### 3.3 Report Submission Flow (Updated)

```
POST /api/reports/draft
      │
      ▼
[Validation]
├── Description: not empty
├── Photo: required — validate MIME type, max 10MB
├── Location: coordinates required + description required
└── No auth required (anonymous allowed)
      │
      ▼
[Save Draft Report to DB]
├── status = Draft
├── citizenId = NULL if anonymous
└── Return: draftReportId
      │
      ▼
[Enqueue AIAnalysisJob immediately]
      │
      ▼
[Return HTTP 202 Accepted + { draftReportId }]
(Frontend polls or waits for AI result)
```

```
[AI Analysis Complete]
      │
      ▼
POST /api/reports/{draftId}/confirm
├── Citizen reviews AI-generated report
├── Citizen optionally edits: category, priority, authority, summary
└── Citizen confirms
      │
      ▼
[Save confirmed values to Report]
├── confirmed_category (citizen's final choice)
├── citizen_edited = true/false
├── status = Submitted → Under Review (automatic)
└── Generate Reference Number: CPX-YYYY-XXXXXX
      │
      ▼
[Enqueue DuplicateCheckJob]
      │
      ▼
[Return HTTP 201 Created + { referenceNumber }]
```

### 3.4 AI Job Orchestration

```
[AIAnalysisJob]
      │
      ▼
[Call NLP Service: POST /api/classify]
{ description: "Arabic text" }
      │ (parallel)
[Call CV Service: POST /api/classify-image]
{ image_url: "path/to/photo.jpg" }
      │
      ▼
[Fusion Rule in Backend]
├── Both agree → use agreed category
├── Disagree   → use higher confidence
└── One fails  → use the other, log failure
      │
      ▼
[Call Report Generation: POST /api/generate-report]
{ category, priority, description, image_analysis }
      │
      ▼
[Save AIAnalysis record]
├── nlp_category, nlp_confidence
├── cv_category, cv_confidence
├── final_suggested_category
├── suggested_priority
├── suggested_authority
├── generated_summary
├── processing_status = COMPLETED / FAILED
└── model_name, model_version, processed_at
      │
      ▼
[Notify Frontend: AI analysis ready]
(Frontend can now show the generated report to citizen)
```

### 3.5 Duplicate Check Job

```
[DuplicateCheckJob — runs after citizen confirms]
      │
      ▼
[PostGIS Query]
SELECT * FROM Reports
WHERE ST_DWithin(location::geography, @newLocation::geography, 100)
AND status NOT IN ('Resolved', 'Rejected')
AND confirmed_category = @newCategory
      │
      ▼
[Send to Python /api/similarity]
{ new_text, candidates: [{id, description}] }
      │
      ▼
[Receive scores]
      │
  ┌───┴───────────────────┐
  ▼                       ▼
Score > 0.85           0.75–0.85
Auto-link as           Flag for citizen
Duplicate              confirmation question
(no question)
      │
      ▼
[Save DuplicateLink record]
{ source_id, target_id, score, method: "auto"/"citizen_confirmed" }
```

### 3.6 Status Transitions (Updated — No Operator)

```csharp
public static readonly Dictionary<ReportStatus,
    List<(ReportStatus Next, string[] AllowedRoles)>>
    AllowedTransitions = new()
{
    [Draft]        = [(Submitted,   ["Citizen", "Anonymous"])],  // after AI + confirm
    [Submitted]    = [(UnderReview, ["System"])],                // automatic
    [UnderReview]  = [(Assigned,    ["Supervisor"]),
                      (Rejected,    ["Supervisor"])],            // reason required
    [Assigned]     = [(InProgress,  ["FieldWorker"])],
    [InProgress]   = [(Resolved,    ["Supervisor"])],
    [Resolved]     = [(Reopened,    ["Supervisor"])],            // reason required
    [Reopened]     = [(UnderReview, ["System"])],                // automatic
};
```

### 3.7 Reference Number Generation

```csharp
public string GenerateReferenceNumber()
{
    var year = DateTime.UtcNow.Year;
    var sequence = _context.Reports.Count() + 1;
    return $"CPX-{year}-{sequence:D6}";
    // Example: CPX-2026-004821
}
```

### 3.8 Authentication — Anonymous Support

```csharp
// Reports endpoint allows anonymous
[HttpPost("draft")]
[AllowAnonymous]  // No auth required
public async Task<IActionResult> CreateDraft([FromBody] CreateDraftRequest request)
{
    var citizenId = User.Identity?.IsAuthenticated == true
        ? User.GetUserId()
        : (Guid?)null;  // NULL for anonymous
    // ...
}

// Track by reference number (no auth needed)
[HttpGet("track/{referenceNumber}")]
[AllowAnonymous]
public async Task<IActionResult> TrackReport(string referenceNumber) { ... }
```

---

## 4. Database Schema

### 4.1 Core Entities

```sql
-- Reports
Reports
├── Id                    UUID PRIMARY KEY
├── ReferenceNumber       VARCHAR(20) UNIQUE NOT NULL  -- CPX-2026-004821
├── Description           TEXT NOT NULL                -- Original, never modified
├── LocationDescription   TEXT NOT NULL                -- Citizen text description
├── Location              GEOMETRY(Point, 4326) NOT NULL  -- PostGIS
├── Latitude              FLOAT NOT NULL
├── Longitude             FLOAT NOT NULL
├── MediaPath             TEXT NOT NULL                -- Photo required
├── Status                VARCHAR(30) NOT NULL
├── AiSuggestedCategory   VARCHAR(50)                  -- AI's original suggestion
├── ConfirmedCategory     VARCHAR(50)                  -- Citizen's final choice
├── CitizenEdited         BOOLEAN DEFAULT FALSE        -- Did citizen change AI suggestion?
├── ConfirmedPriority     VARCHAR(20)
├── ConfirmedAuthority    TEXT
├── CitizenId             UUID REFERENCES Users NULL   -- NULL = anonymous
├── AssignedToId          UUID REFERENCES Users NULL
├── CreatedAt             TIMESTAMPTZ NOT NULL
└── UpdatedAt             TIMESTAMPTZ NOT NULL

-- AI Analysis (separate — never overwrites Report)
AIAnalysis
├── Id                    UUID PRIMARY KEY
├── ReportId              UUID REFERENCES Reports UNIQUE
├── NlpCategory           VARCHAR(50)
├── NlpConfidence         FLOAT
├── CvCategory            VARCHAR(50)
├── CvConfidence          FLOAT
├── FinalSuggestedCategory VARCHAR(50)
├── SuggestedPriority     VARCHAR(20)
├── SuggestedAuthority    TEXT
├── GeneratedSummary      TEXT
├── ProcessingStatus      VARCHAR(20)   -- PENDING / COMPLETED / FAILED
├── ModelName             TEXT
├── ModelVersion          TEXT
├── AttemptCount          INT DEFAULT 0
├── LastError             TEXT
└── ProcessedAt           TIMESTAMPTZ

-- Duplicate Links
DuplicateLinks
├── Id              UUID PRIMARY KEY
├── SourceReportId  UUID REFERENCES Reports
├── TargetReportId  UUID REFERENCES Reports
├── SimilarityScore FLOAT
├── Method          VARCHAR(20)  -- auto / citizen_confirmed
└── CreatedAt       TIMESTAMPTZ

-- Status History (audit trail)
StatusHistory
├── Id          UUID PRIMARY KEY
├── ReportId    UUID REFERENCES Reports
├── OldStatus   VARCHAR(30)
├── NewStatus   VARCHAR(30) NOT NULL
├── ActorId     UUID REFERENCES Users NULL   -- NULL = system/anonymous
├── Note        TEXT                         -- Required for Rejected/Reopened
└── CreatedAt   TIMESTAMPTZ NOT NULL

-- Completion Evidence
CompletionEvidence
├── Id              UUID PRIMARY KEY
├── ReportId        UUID REFERENCES Reports
├── FieldWorkerId   UUID REFERENCES Users
├── Note            TEXT
├── MediaPaths      JSONB
└── SubmittedAt     TIMESTAMPTZ
```

### 4.2 EF Core Entity — Report

```csharp
public class Report
{
    public Guid Id { get; set; }
    public string ReferenceNumber { get; set; } = null!;      // CPX-2026-XXXXXX
    public string Description { get; set; } = null!;          // Never modified
    public string LocationDescription { get; set; } = null!;
    public Point Location { get; set; } = null!;              // PostGIS — required
    public double Latitude { get; set; }
    public double Longitude { get; set; }
    public string MediaPath { get; set; } = null!;            // Required
    public ReportStatus Status { get; set; }
    public string? AiSuggestedCategory { get; set; }
    public string? ConfirmedCategory { get; set; }            // Citizen's final
    public bool CitizenEdited { get; set; }
    public string? ConfirmedPriority { get; set; }
    public string? ConfirmedAuthority { get; set; }
    public Guid? CitizenId { get; set; }                      // NULL = anonymous
    public Guid? AssignedToId { get; set; }
    public DateTimeOffset CreatedAt { get; set; }
    public DateTimeOffset UpdatedAt { get; set; }

    // Navigation
    public User? Citizen { get; set; }
    public User? AssignedTo { get; set; }
    public AIAnalysis? AIAnalysis { get; set; }
    public ICollection<StatusHistory> StatusHistory { get; set; } = [];
    public ICollection<DuplicateLink> DuplicateLinks { get; set; } = [];
}
```

---

## 5. AI Service Requirements (Python)

### 5.1 Service Boundaries

```
✅ AI Service DOES:
├── Receive report data from .NET via HTTP
├── Classify Arabic text → category + confidence (NLP)
├── Classify uploaded image → category + confidence (CV)
├── Score text similarity for duplicate detection
├── Generate structured report summary
├── Suggest responsible authority
└── Return JSON to .NET

❌ AI Service does NOT:
├── Connect to PostgreSQL
├── Make final decisions
├── Communicate with Angular directly
└── Delete or modify any data
```

### 5.2 API Endpoints (FastAPI)

#### POST /api/classify — NLP text classification
```json
// Request
{ "description": "Arabic text description" }

// Response
{
  "category": "pothole",
  "confidence": 0.87,
  "model_name": "camelbert-mix",
  "model_version": "1.0.0"
}
```

#### POST /api/classify-image — CV image classification
```json
// Request
{ "image_url": "path/to/photo.jpg" }

// Response
{
  "category": "pothole",
  "confidence": 0.91,
  "model_name": "cv-model-v1",
  "model_version": "1.0.0"
}
```

#### POST /api/generate-report — Generate structured report
```json
// Request
{
  "category": "pothole",
  "confidence": 0.91,
  "description": "Arabic description",
  "location_description": "near the school"
}

// Response
{
  "suggested_priority": "high",
  "suggested_authority": "Roads & Infrastructure Department",
  "generated_summary": "Road damage detected...",
  "confidence": 0.87
}
```

#### POST /api/similarity — Duplicate scoring
```json
// Request
{
  "new_text": "Arabic description",
  "candidates": [
    { "id": "uuid-1", "description": "existing report text" }
  ]
}

// Response
[{ "id": "uuid-1", "score": 0.91 }]
```

#### GET /health
```json
{ "status": "healthy", "models_loaded": { "nlp": true, "cv": true } }
```

### 5.3 Duplicate Thresholds

| Score | Action |
|---|---|
| `> 0.85` | Auto-link — .NET creates DuplicateLink automatically |
| `0.75 – 0.85` | Frontend shows citizen confirmation question |
| `< 0.75` | Independent report |

### 5.4 Confidence Thresholds

| Confidence | Behavior |
|---|---|
| `>= 0.75` | Show suggestion normally |
| `0.50 – 0.75` | Show suggestion with low-confidence warning |
| `< 0.50` | Flag for Supervisor manual review |

---

## 6. Frontend Requirements (Angular)

### 6.1 Pages & Routes

| Route | Component | Access |
|---|---|---|
| `/` | Home / Landing | Public |
| `/report/new` | Submit Report — Step 1: Photo + Description | Public (no login) |
| `/report/review` | AI-Generated Report Review — edit & confirm | Public |
| `/report/duplicate` | Duplicate Confirmation Question | Public |
| `/report/success` | Reference Number Display | Public |
| `/track` | Track Report by Reference Number | Public |
| `/track/:referenceNumber` | Report Status Timeline | Public |
| `/auth/login` | Login | Public |
| `/auth/register` | Register | Public |
| `/citizen/reports` | My Reports (login required) | Citizen |
| `/dashboard` | Supervisor Dashboard | Supervisor |
| `/dashboard/reports` | Report Queue + Failed AI list | Supervisor |
| `/dashboard/reports/:id` | Report Detail | Supervisor |
| `/worker/tasks` | My Tasks | FieldWorker |
| `/worker/tasks/:id` | Task Detail + Evidence Upload | FieldWorker |
| `/admin` | Admin Panel | Admin |

### 6.2 Report Submission Flow (Frontend)

```
Step 1: Upload Photo (required) + Write Description
        └── Photo validates MIME type client-side
        └── Submit button disabled until photo uploaded

Step 2: Mark Location on Map
        └── GPS auto-detect → show pin → citizen drags to correct
        └── Text description field (required)

Step 3: [Loading] AI is analyzing...
        └── Poll /api/reports/{draftId}/analysis-status

Step 4: Review AI-Generated Report
        ├── Category (editable dropdown)
        ├── Priority (editable dropdown)
        ├── Authority (editable text)
        └── Summary (editable textarea)

Step 4b (if duplicate found 0.75–0.85):
        └── "We found a similar report nearby. Is this the same issue?"
            [Yes, same issue] [No, different issue]

Step 5: Confirm & Submit
        └── Show: Reference Number (CPX-2026-XXXXXX)
        └── "Save this number to track your report"
```

### 6.3 AI Suggestion Display Rules

- Always label AI output: **"AI Suggestion"** badge.
- Always show confidence % next to suggestion.
- Always show Edit button for every AI-generated field.
- Never display AI output as a confirmed/final value.
- Show clear loading state while AI processes.

### 6.4 Map Integration

```typescript
// No Google Maps — Leaflet.js only
npm install leaflet ngx-leaflet @types/leaflet

options: MapOptions = {
  layers: [tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png')],
  zoom: 15,
  center: latLng(30.0444, 31.2357)
};

onMapClick(event: LeafletMouseEvent) {
  this.selectedLocation = { lat: event.latlng.lat, lng: event.latlng.lng };
}
```

---

## 7. API Contract

### 7.1 Base URL & Auth

```
Base URL: /api/v1/
Content-Type: application/json
Auth: Authorization: Bearer <jwt_token>  (omit for anonymous endpoints)
```

### 7.2 Core Endpoints

#### Reports

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/reports/draft` | None | Submit draft (photo + text + location) |
| `GET` | `/reports/{draftId}/analysis-status` | None | Poll AI status |
| `POST` | `/reports/{draftId}/confirm` | None | Confirm AI report (with citizen edits) |
| `POST` | `/reports/{draftId}/duplicate-response` | None | Citizen answers duplicate question |
| `GET` | `/reports/track/{referenceNumber}` | None | Track by reference number |
| `GET` | `/reports` | Supervisor | Get report queue |
| `PUT` | `/reports/{id}/status` | Supervisor/Worker | Update status |
| `PUT` | `/reports/{id}/assign` | Supervisor | Assign to field worker |

#### Field Worker Tasks

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/tasks` | FieldWorker | Get assigned tasks |
| `POST` | `/tasks/{id}/progress` | FieldWorker | Update progress |
| `POST` | `/tasks/{id}/evidence` | FieldWorker | Submit evidence |

#### Auth

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `POST` | `/auth/register` | None | Register |
| `POST` | `/auth/login` | None | Login → JWT |
| `POST` | `/auth/refresh` | None | Refresh token |

#### Admin

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET/POST` | `/admin/users` | Admin | Manage users |
| `PUT` | `/admin/users/{id}/role` | Admin | Update role |
| `GET/POST/PUT` | `/admin/categories` | Admin | Manage categories |

### 7.3 Standard Response Envelopes

```json
// Success
{ "success": true, "data": { ... }, "message": "..." }

// Error
{ "success": false, "error": { "code": "VALIDATION_ERROR", "message": "..." } }
```

### 7.4 Status Enum Values

```
Draft | Submitted | UnderReview | Assigned | InProgress | Resolved | Rejected | Reopened
```

---

## 8. Cross-Team Integration Rules

### Backend ↔ AI Service

| Rule | Detail |
|---|---|
| Communication | HTTP only — .NET calls Python, never the reverse |
| NLP + CV | Called in parallel from background job |
| Timeout | 30s per AI call |
| Retry | Max 3 attempts with backoff |
| Fallback | FAILED status → Supervisor queue |

### Backend ↔ Frontend

| Rule | Detail |
|---|---|
| Contract | Swagger published from day one |
| Anonymous | `/reports/draft` and `/reports/track/:ref` require no auth |
| Polling | Frontend polls analysis-status until COMPLETED or FAILED |
| Pagination | All lists: `?page=1&pageSize=20` |

---

## 9. Security Requirements

| Requirement | Implementation |
|---|---|
| Anonymous endpoints | `/reports/draft`, `/reports/confirm`, `/track/:ref` — no token needed |
| Authenticated endpoints | JWT required for Supervisor, Worker, Admin, Citizen (own reports) |
| Resource scoping | Citizen: own reports; Worker: assigned tasks; Supervisor: all |
| Photo validation | Server-side MIME type check (not extension), max 10MB |
| Reference number | Non-guessable format (sequential + prefix — consider UUID if security concern) |
| HTTPS | Required in all environments |
| AI service | Internal network only — not exposed publicly |

---

## 10. Error Handling Standards

### HTTP Status Codes

| Code | Usage |
|---|---|
| `200 OK` | Successful GET / PUT |
| `201 Created` | Report confirmed successfully |
| `202 Accepted` | Draft saved, AI processing queued |
| `400 Bad Request` | Validation failure (missing photo, empty description) |
| `401 Unauthorized` | Missing/invalid token |
| `403 Forbidden` | Insufficient role |
| `404 Not Found` | Reference number not found |
| `409 Conflict` | Invalid status transition |
| `500 Internal Server Error` | Never expose stack trace |

### AI Failure Handling

```
AI Unavailable or Confidence < 0.50:
  → Save AIAnalysis with ProcessingStatus = FAILED
  → Add to Supervisor's "needs manual review" queue
  → DO NOT block report submission
  → DO NOT delete the draft report
  → Retry up to 3 times with exponential backoff
```

---

## 11. Development Methodology

**Agile Scrum — 2-week sprints**

| Sprint | Focus |
|---|---|
| **Sprint 0** | Repo setup, DB schema, API skeleton with Swagger, Git branches, shared Postman |
| **Sprint 1** | Auth + Anonymous report submission + Photo upload + Location |
| **Sprint 2** | AI analysis pipeline + Generated report display + Citizen review flow |
| **Sprint 3** | Duplicate detection + Citizen duplicate confirmation + Reference tracking |
| **Sprint 4** | Supervisor dashboard + Assignment + Field worker interface |
| **Sprint 5** | Evidence upload + Resolution flow + Notifications |
| **Sprint 6** | Admin panel + Analytics + Failed AI queue |
| **Sprint 7** | Integration testing + Bug fixes + Demo prep |

---

## 12. Team Workflow & Git Strategy

### Branch Naming

```
main        ← Protected — production ready
develop     ← Integration branch
feature/BE-anonymous-report
feature/BE-ai-orchestration
feature/FE-citizen-report-flow
feature/FE-generated-report-review
feature/AI-nlp-classify
feature/CV-image-classify
bugfix/BE-duplicate-threshold
```

### Pull Request Rules

- PR targets `develop` only — never `main` directly.
- 1 reviewer minimum from same team.
- Swagger updated before backend PR approved.
- PR description: What / Why / How to test.

### Weekly Sync (30 min)

Each team: ✅ Done | 🔨 In progress | 🚧 Blockers

### Shared Artifacts

| Artifact | Owner | Location |
|---|---|---|
| Swagger / OpenAPI | Backend | Auto-generated |
| Postman Collection | Backend | `/docs/postman/` |
| AI Endpoint Contract | AI Team | `/docs/ai-api.md` |
| DB Migrations | Backend | EF Migrations folder |
| This TRD | All teams | `/docs/TRD.md` |

---

## 13. Definition of Done

### Backend Feature
- [ ] Endpoint returns correct HTTP codes
- [ ] Photo validation: MIME type + size (server-side)
- [ ] Anonymous access works where required
- [ ] StatusHistory record created on status change
- [ ] AI analysis stored separately from Report
- [ ] Reference number generated and returned
- [ ] Swagger updated
- [ ] Postman collection updated

### AI Feature
- [ ] Returns correct JSON per contract
- [ ] Confidence score included in every response
- [ ] Health endpoint returns `{ nlp: true, cv: true }`
- [ ] Failure returns HTTP error (not silent)
- [ ] Contract reviewed by backend team

### Frontend Feature
- [ ] Photo upload required — submit disabled without it
- [ ] AI-generated report clearly labeled "AI Suggestion"
- [ ] All AI fields editable before confirmation
- [ ] Duplicate question shown when score 0.75–0.85
- [ ] Reference number displayed prominently after submission
- [ ] Track-by-reference works without login
- [ ] Arabic RTL layout verified
- [ ] API errors handled gracefully

### Any Feature
- [ ] No hardcoded credentials
- [ ] PR merged to `develop` with review

---

*Technical Requirements Document — CityPulse AI — Version 2.0 — December 2026*
