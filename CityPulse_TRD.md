# Technical Requirements Document (TRD)
# CityPulse AI — Urban Issue Reporting & Management Platform
> **Version 2.1 — Aligned with ERD**

---

| Field | Details |
|---|---|
| **Product** | CityPulse AI |
| **Version** | 2.1 — Data model aligned with ERD |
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
│   ├── Entities/       (Report, ReportImage, AIAnalysis, AIAnalysisAttempt, DuplicateCheck, Task...)
│   ├── Enums/          (ReportStatusCode, TaskStatus, ProcessingStatus...)
│   └── ValueObjects/
├── Infrastructure/
│   ├── Persistence/    (AppDbContext : IdentityDbContext, Migrations)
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
├── Photo: required, exactly one — validate MIME type, max 10MB
├── Location: coordinates required + description required
└── No auth required (anonymous allowed)
      │
      ▼
[Save Draft Report to DB]
├── StatusId = Draft (ReportStatuses)
├── ReferenceNumber generated now (NOT NULL): CPX-YYYY-XXXXXX
├── Photo saved to ReportImages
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
├── ConfirmedCategoryId, ConfirmedPriorityId, ConfirmedAuthorityId, ConfirmedSummary
├── CitizenEdited = true/false
├── ConfirmedAt = now
└── Status = Submitted → Under Review (automatic, logged in ReportStatusHistory)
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
[Save AIAnalyses record + AIAnalysisAttempts row per try]
├── AnalysisVersion
├── NlpCategoryId, NlpConfidence
├── CvCategoryId, CvConfidence
├── SuggestedCategoryId, SuggestedPriorityId
├── SuggestedAuthorityId  ← from Categories.AuthorityId
├── GeneratedSummary
├── ProcessingStatus = PENDING / COMPLETED / FAILED
└── ModelName, ModelVersion, ProcessedAt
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
SELECT r.* FROM "Reports" r
JOIN "ReportStatuses" s ON s."Id" = r."StatusId"
WHERE ST_DWithin(r."Location", @newLocation, 100)
AND s."Name" NOT IN ('Draft', 'Resolved', 'Rejected')
AND r."ConfirmedCategoryId" = @newCategoryId
AND r."Id" <> @newReportId
      │
      ▼
[Send to Python /api/similarity]
{ new_text, candidates: [{id, description}] }  ← OriginalDescription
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
[Save DuplicateChecks record per candidate]
{ NewReportId, CandidateReportId, SimilarityScore,
  DecisionStatus, DetectionMethod, DecisionAt, CreatedAt }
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

PostgreSQL + PostGIS. All primary keys are `uuid` unless stated. `?` = nullable.

### 4.1 Identity Tables (ASP.NET Core Identity)

| Table | Columns |
|---|---|
| `Users` | Standard Identity columns, plus FullName? (200), IsActive, AuthorityId? → Authorities, CreatedAt, UpdatedAt? |
| `Roles` | Id, Name, NormalizedName (unique), ConcurrencyStamp |
| `UserRoles` | UserId, RoleId (composite PK) |
| `UserClaims` / `RoleClaims` | Id `int`, UserId / RoleId, ClaimType, ClaimValue |
| `UserLogins` | LoginProvider + ProviderKey (PK), ProviderDisplayName, UserId |
| `UserTokens` | UserId + LoginProvider + Name (PK), Value |

### 4.2 Lookup Tables

| Table | Columns |
|---|---|
| `Authorities` | Id, Name (150, unique), Description?, ContactInfo? (255), IsActive, CreatedAt, UpdatedAt? |
| `Categories` | Id, AuthorityId → Authorities, Name (150, unique), Description?, IsActive, CreatedAt |
| `Priorities` | Id, Name (50, unique), Level `int` (unique), Description? |
| `ReportStatuses` | Id, Name (50, unique), Description? |

### 4.3 Report Tables

| Table | Columns |
|---|---|
| `Reports` | Id, ReferenceNumber (30, unique), CitizenId? → Users, OriginalDescription, LocationDescription (500), Location `geography(Point,4326)`, ConfirmedCategoryId?, ConfirmedPriorityId?, ConfirmedAuthorityId?, ConfirmedSummary?, CitizenEdited, StatusId → ReportStatuses, CreatedAt, UpdatedAt?, ConfirmedAt? |
| `ReportImages` | Id, ReportId (**unique**: one image per report), FileName?, FilePath (1000), ContentType (100), FileSize `bigint`, UploadedAt |
| `ReportStatusHistory` | Id, ReportId, OldStatusId?, NewStatusId, ChangedById? (NULL = system/anonymous), Reason?, CreatedAt |
| `ReportNotes` | Id, ReportId, AuthorId → Users, Content, IsInternal, CreatedAt |
| `Notifications` | Id, UserId → Users (required), ReportId?, Title (200), Message, IsRead, CreatedAt, ReadAt? |

### 4.4 AI & Duplicate Tables

| Table | Columns |
|---|---|
| `AIAnalyses` | Id, ReportId, AnalysisVersion, NlpCategoryId?, NlpConfidence? `decimal(5,4)`, CvCategoryId?, CvConfidence? `decimal(5,4)`, SuggestedCategoryId?, SuggestedPriorityId?, SuggestedAuthorityId?, GeneratedSummary?, ProcessingStatus (30), ModelName?, ModelVersion?, CreatedAt, ProcessedAt? |
| `AIAnalysisAttempts` | Id, AIAnalysisId, AttemptNumber, Status (30), ErrorMessage?, StartedAt?, CompletedAt? |
| `DuplicateChecks` | Id, NewReportId, CandidateReportId, SimilarityScore? `decimal(5,4)`, DecisionStatus (30), DetectionMethod? (30), DecisionAt?, CreatedAt |

### 4.5 Task Tables

| Table | Columns |
|---|---|
| `Tasks` | Id, ReportId (**unique**: one task per report), Title? (200), Description?, Status (40), CompletionNote?, CreatedAt, StartedAt?, SubmittedForVerificationAt?, CompletedAt? |
| `TaskAssignments` | Id, TaskId, FieldWorkerId, AssignedById, AssignedAt, CompletedAt?, IsActive |
| `TaskEvidenceImages` | Id, TaskId, TaskAssignmentId, FileName?, FilePath (1000), ContentType (100), FileSize, EvidenceType? (30), UploadedById, UploadedAt |
| `TaskReviews` | Id, TaskId, SupervisorId, Decision (30), ReviewNotes?, RejectionReason?, ReviewedAt |
| `TaskStatusHistory` | Id, TaskId, OldStatus? (40), NewStatus (40), ChangedById?, Reason?, CreatedAt |

### 4.6 Proposed Values (not defined in the ERD — team to confirm)

| Field | Values |
|---|---|
| `Tasks.Status` | Assigned, InProgress, SubmittedForVerification, Completed |
| `TaskReviews.Decision` | Approved, Rejected |
| `TaskEvidenceImages.EvidenceType` | Before, After |
| `DuplicateChecks.DecisionStatus` | PendingCitizen, AutoLinked, CitizenConfirmed, CitizenRejected, NotDuplicate |
| `DuplicateChecks.DetectionMethod` | TextSimilarity |

### 4.7 EF Core Entity — Report

```csharp
public class Report
{
    public Guid Id { get; set; }
    public string ReferenceNumber { get; set; } = null!;
    public Guid? CitizenId { get; set; }                      // NULL = anonymous
    public string OriginalDescription { get; set; } = null!;  // Never modified
    public string LocationDescription { get; set; } = null!;
    public Point Location { get; set; } = null!;              // geography(Point,4326): X = lng, Y = lat
    public Guid? ConfirmedCategoryId { get; set; }
    public Guid? ConfirmedPriorityId { get; set; }
    public Guid? ConfirmedAuthorityId { get; set; }
    public string? ConfirmedSummary { get; set; }
    public bool CitizenEdited { get; set; }
    public Guid StatusId { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime? UpdatedAt { get; set; }
    public DateTime? ConfirmedAt { get; set; }

    // Navigation
    public User? Citizen { get; set; }
    public ReportStatus Status { get; set; } = null!;
    public ReportImage? Image { get; set; }
    public Task? Task { get; set; }                           // CityPulse entity
    public ICollection<AIAnalysis> Analyses { get; set; } = [];
    public ICollection<ReportStatusHistory> StatusHistory { get; set; } = [];
    public ICollection<DuplicateCheck> DuplicateChecks { get; set; } = [];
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
| `> 0.85` | Auto-link — .NET saves DuplicateChecks as AutoLinked |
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
        ├── Authority (editable dropdown)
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
| `PUT` | `/reports/{id}/assign` | Supervisor | Create task / assign field worker |
| `GET/POST` | `/reports/{id}/notes` | Supervisor/Worker | Report notes |
| `GET` | `/categories`, `/priorities`, `/authorities` | None | Dropdown values |
| `GET` | `/notifications` | Authenticated | My notifications |
| `PUT` | `/notifications/{id}/read` | Authenticated | Mark as read |

#### Field Worker Tasks

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/tasks` | FieldWorker | Get assigned tasks |
| `POST` | `/tasks/{id}/progress` | FieldWorker | Update progress |
| `POST` | `/tasks/{id}/evidence` | FieldWorker | Upload evidence images |
| `POST` | `/tasks/{id}/submit` | FieldWorker | Submit for verification |
| `POST` | `/tasks/{id}/review` | Supervisor | Approve or reject work |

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
| `GET/POST/PUT` | `/admin/categories` | Admin | Manage categories (deactivate, no delete) |
| `GET/POST/PUT` | `/admin/authorities` | Admin | Manage authorities |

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
  → Log each try in AIAnalysisAttempts (ErrorMessage)
  → Save AIAnalyses with ProcessingStatus = FAILED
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
- [ ] ReportStatusHistory / TaskStatusHistory record created on status change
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

*Technical Requirements Document — CityPulse AI — Version 2.1 — December 2026*
