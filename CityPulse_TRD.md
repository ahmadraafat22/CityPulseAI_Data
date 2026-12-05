# Technical Requirements Document (TRD)
# CityPulse AI — Urban Issue Reporting & Management Platform

---

| Field | Details |
|---|---|
| **Product** | CityPulse AI |
| **Document Type** | Technical Requirements Document |
| **Version** | 1.0 — MVP |
| **Date** | December 2026 |
| **Status** | Active — In Development |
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
┌─────────────────────────────────────────┐
│         Angular Frontend (Web)          │
│  Citizen App │ Dashboard │ Field Worker  │
└──────────────────────┬──────────────────┘
                       │ HTTPS / REST
                       ▼
┌─────────────────────────────────────────┐
│       ASP.NET Core Backend API          │  ◄─── Single Source of Truth
│  Auth │ Business Logic │ DB │ Jobs      │       (DB, Permissions, Rules)
└──────────────┬──────────────────────────┘
               │ HTTP (internal)
               ▼
┌──────────────────────────────────────────────┐
│          Python AI Services (FastAPI)         │
│  NLP Classification │ CV │ Similarity Scoring │
│         ⚠ Advisory Only — No DB Access        │
└──────────────────────────────────────────────┘
               │
               ▼ (via .NET only)
┌──────────────────────────────┐
│  PostgreSQL + PostGIS        │
│  Primary persistent storage  │
└──────────────────────────────┘
```

### 1.2 Architecture Principles

| Principle | Rule |
|---|---|
| **Single DB gateway** | Only the .NET backend reads/writes the database. AI services have zero direct DB access. |
| **AI is advisory** | AI outputs are suggestions. A human (operator/supervisor) makes all final decisions. |
| **Report immutability** | The citizen's original description, photo, and location are never modified after submission. |
| **AI failure resilience** | AI failure must not block report submission or delete any data. |
| **Separation of concerns** | AI analysis is stored in a separate record, never overwriting the original report. |

---

## 2. Technology Stack

### 2.1 Backend

| Component | Technology | Notes |
|---|---|---|
| Framework | ASP.NET Core 8 | LTS version |
| Language | C# 12 | |
| ORM | Entity Framework Core 8 + Npgsql | Code First approach |
| Background Jobs | Hangfire or .NET BackgroundService | Database-backed, idempotent |
| Auth | ASP.NET Core Identity + JWT | Role-based claims |
| Spatial | NetTopologySuite + PostGIS | For geo queries |
| File Storage | Local filesystem (MVP) → Cloud later | |
| API Docs | Swagger / OpenAPI | Required from day one |

### 2.2 Database

| Component | Technology | Notes |
|---|---|---|
| Database | PostgreSQL 15+ | |
| Spatial Extension | PostGIS | Enables ST_DWithin geo queries |
| Coordinate System | SRID 4326 (WGS84) | Standard lat/lng |
| Migrations | EF Core Migrations | Code First — no manual SQL |

### 2.3 AI Services

| Component | Technology | Notes |
|---|---|---|
| API Framework | Python FastAPI | |
| NLP Model | CAMeL-Lab/bert-base-arabic-camelbert-mix | Arabic text classification |
| CV Model | To be decided by CV team | Image classification |
| Similarity | sentence-transformers + cosine similarity | Duplicate detection |
| Priority | Rule-based initially | ML model after data collection |

### 2.4 Frontend

| Component | Technology | Notes |
|---|---|---|
| Framework | Angular (latest stable) | |
| Map Library | Leaflet.js + ngx-leaflet | Free, no API key |
| Map Tiles | OpenStreetMap | 100% free |
| GPS | browser navigator.geolocation | Built-in, no API key |
| HTTP Client | Angular HttpClient | |
| State Management | NgRx or Angular Signals | Team to decide |

### 2.5 Development Tools

| Tool | Purpose |
|---|---|
| Git + GitHub | Version control |
| Postman | API testing and shared collection |
| Docker (optional) | Local dev environment consistency |
| Swagger UI | API documentation and testing |

---

## 3. Backend Requirements (.NET)

### 3.1 Code First Approach

> **Decision: Code First with EF Core Migrations.**

Rationale:
- EF Core knowledge transfers directly from SQL Server experience.
- Migrations are version-controlled alongside code.
- Schema changes are traceable and reversible.
- Easier for the whole team to onboard compared to raw SQL schema management.

```csharp
// Program.cs — PostgreSQL setup
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseNpgsql(
        connectionString,
        npgsql => npgsql.UseNetTopologySuite() // PostGIS support
    )
);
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
│   │   ├── Commands/        (CreateReport, UpdateStatus, AssignReport)
│   │   └── Queries/         (GetReport, GetReportQueue, GetDuplicates)
│   ├── AI/
│   │   └── Commands/        (TriggerAIAnalysis, RetryAIJob)
│   └── Users/
├── Domain/
│   ├── Entities/            (Report, AIAnalysis, StatusHistory, User...)
│   ├── Enums/               (ReportStatus, Priority, Category...)
│   └── ValueObjects/
├── Infrastructure/
│   ├── Persistence/         (AppDbContext, Migrations, Repositories)
│   ├── AI/                  (AIServiceClient — HTTP calls to Python)
│   ├── Storage/             (File storage service)
│   └── BackgroundJobs/      (AI analysis job, retry logic)
└── Shared/
    └── DTOs/                (Shared request/response models)
```

> **Note:** CQRS pattern with MediatR is recommended — matches Ahmed's existing experience.

### 3.3 Report Submission Flow

```
POST /api/reports
      │
      ▼
[Validation]
├── Description: not empty after trim
├── Location description: not empty
├── File: validate MIME type (not just extension), max size 10MB
└── Authorized citizen role required
      │
      ▼
[Persist to DB — BEFORE any AI call]
├── Save Report entity with: description, locationDescription,
│   mediaPath, citizenId, status=Submitted, createdAt
└── Return stable Report ID
      │
      ▼
[Enqueue Background Job: AIAnalysisJob]
│   jobId stored in DB, status=PENDING
│
▼
[Return HTTP 201 Created + { reportId }]
```

### 3.4 AI Job Orchestration

```
[AIAnalysisJob executes in background]
      │
      ▼
[Call Python /api/analyze]
Send: { reportId, description, imageUrl, locationDescription }
      │
      ├── [AI Success]
      │        ▼
      │   [Save AIAnalysis record]
      │   ├── suggestedCategory, confidence
      │   ├── responsibleAuthority
      │   ├── generatedSummary
      │   ├── suggestedPriority
      │   ├── duplicateCandidates [{ reportId, score }]
      │   ├── modelName, modelVersion
      │   ├── processingStatus = COMPLETED
      │   └── processedAt
      │
      └── [AI Failure]
               ▼
          [Save AIAnalysis record]
          ├── processingStatus = FAILED
          ├── attemptCount++, lastError, failedAt
          ├── Report stays FULLY available for manual review
          └── [Enqueue retry job — idempotent]
```

### 3.5 Status Transition Rules — Enforced in Backend

```csharp
public static readonly Dictionary<ReportStatus, List<(ReportStatus Next, string[] AllowedRoles)>>
    AllowedTransitions = new()
{
    [Submitted]        = [(UnderReview,   ["Supervisor"]),
                          (Rejected,      ["Supervisor"])],  // reason required
    [UnderReview]      = [(Assigned,      ["Supervisor"]),
                          (NeedsMoreInfo, ["Supervisor"])],
    [NeedsMoreInfo]    = [(UnderReview,   ["Supervisor"])],
    [Assigned]         = [(InProgress,    ["FieldWorker"])],
    [InProgress]       = [(Resolved,      ["Supervisor"])],  // after evidence submitted
    [Resolved]         = [(Reopened,      ["Supervisor"])],  // reason required
};
```

Every transition must create a `StatusHistory` record.

### 3.6 Duplicate Detection — Backend Role

```
[Background Job: DuplicateCheckJob]
      │
      ▼
[Query DB via PostGIS]
SELECT reports WHERE
  ST_DWithin(location, newLocation, 100) -- 100m radius
  AND category = newReport.category
  AND status NOT IN (Resolved, Rejected)
      │
      ▼
[Send candidates to Python /api/similarity]
{ new_description, candidates: [{ id, description }] }
      │
      ▼
[Receive similarity scores]
Filter: score > 0.75
      │
      ▼
[Save as duplicateCandidates in AIAnalysis record]
[No automatic merge or delete — supervisor decides]
```

---

## 4. Database Schema

### 4.1 Core Entities

```sql
-- Users (managed by ASP.NET Core Identity)
AspNetUsers         -- Id, Email, PasswordHash, ...
AspNetRoles         -- Id, Name (Citizen, FieldWorker, Supervisor, Admin)
AspNetUserRoles     -- UserId, RoleId

-- Reports
Reports
├── Id              UUID PRIMARY KEY
├── Description     TEXT NOT NULL          -- Original, never modified
├── LocationDesc    TEXT NOT NULL          -- Citizen's text description of location
├── MediaPath       TEXT                   -- Path to uploaded photo
├── Status          VARCHAR(30) NOT NULL   -- Enum: Submitted, UnderReview, ...
├── Category        VARCHAR(50)            -- Confirmed category (operator-set)
├── Priority        VARCHAR(20)            -- Confirmed priority (operator-set)
├── CitizenId       UUID REFERENCES Users
├── AssignedToId    UUID REFERENCES Users  -- FieldWorker
├── CreatedAt       TIMESTAMPTZ NOT NULL
└── UpdatedAt       TIMESTAMPTZ NOT NULL

-- AI Analysis (separate from report — never overwrites original)
AIAnalysis
├── Id                  UUID PRIMARY KEY
├── ReportId            UUID REFERENCES Reports
├── SuggestedCategory   VARCHAR(50)
├── Confidence          FLOAT
├── SuggestedPriority   VARCHAR(20)
├── ResponsibleAuth     TEXT
├── GeneratedSummary    TEXT
├── DuplicateCandidates JSONB   -- [{ reportId, score, distanceMeters }]
├── ProcessingStatus    VARCHAR(20)  -- PENDING / COMPLETED / FAILED
├── ModelName           TEXT
├── ModelVersion        TEXT
├── AttemptCount        INT DEFAULT 0
├── LastError           TEXT
├── ProcessedAt         TIMESTAMPTZ
└── CreatedAt           TIMESTAMPTZ

-- Status History (audit trail)
StatusHistory
├── Id          UUID PRIMARY KEY
├── ReportId    UUID REFERENCES Reports
├── OldStatus   VARCHAR(30)
├── NewStatus   VARCHAR(30) NOT NULL
├── ActorId     UUID REFERENCES Users
├── Note        TEXT        -- Required for Rejected and Reopened
├── CreatedAt   TIMESTAMPTZ NOT NULL
└── (index on ReportId)

-- Completion Evidence
CompletionEvidence
├── Id              UUID PRIMARY KEY
├── ReportId        UUID REFERENCES Reports
├── FieldWorkerId   UUID REFERENCES Users
├── Note            TEXT
├── MediaPaths      JSONB   -- Array of photo paths
└── SubmittedAt     TIMESTAMPTZ

-- Duplicate Links (operator decisions)
DuplicateLinks
├── Id              UUID PRIMARY KEY
├── ReportId        UUID REFERENCES Reports
├── CandidateId     UUID REFERENCES Reports
├── Action          VARCHAR(10)  -- confirmed / rejected
├── ActorId         UUID REFERENCES Users
└── CreatedAt       TIMESTAMPTZ
```

### 4.2 EF Core Entity Example

```csharp
public class Report
{
    public Guid Id { get; set; }
    public string Description { get; set; } = null!;      // Never modified
    public string LocationDescription { get; set; } = null!;
    public string? MediaPath { get; set; }
    public ReportStatus Status { get; set; }
    public IssueCategory? Category { get; set; }          // Confirmed by supervisor
    public Priority? Priority { get; set; }               // Confirmed by supervisor
    public Guid CitizenId { get; set; }
    public Guid? AssignedToId { get; set; }
    public DateTimeOffset CreatedAt { get; set; }
    public DateTimeOffset UpdatedAt { get; set; }

    // Navigation
    public User Citizen { get; set; } = null!;
    public User? AssignedTo { get; set; }
    public AIAnalysis? AIAnalysis { get; set; }
    public ICollection<StatusHistory> StatusHistory { get; set; } = [];
}
```

---

## 5. AI Service Requirements (Python)

### 5.1 Service Boundaries

```
✅ AI Service DOES:
├── Receive report data from .NET via HTTP POST
├── Run image classification (CV team)
├── Run text analysis for category suggestion (ML team)
├── Compute cosine similarity for duplicate detection (ML team)
├── Generate a short structured summary of the report
├── Suggest responsible authority based on category
└── Return structured JSON response to .NET

❌ AI Service does NOT:
├── Connect to PostgreSQL directly
├── Make final classification or assignment decisions
├── Send responses directly to Angular frontend
└── Delete or modify any report data
```

### 5.2 API Endpoints (Python FastAPI)

#### POST /api/analyze
Full analysis of a new report.

**Request:**
```json
{
  "report_id": "uuid",
  "description": "text description",
  "image_url": "path/to/image.jpg",
  "location_description": "text location"
}
```

**Response:**
```json
{
  "suggested_category": "pothole",
  "confidence": 0.87,
  "suggested_priority": "high",
  "responsible_authority": "Roads & Infrastructure Department",
  "generated_summary": "Road damage detected near the described area...",
  "model_name": "camelbert-mix-v2",
  "model_version": "1.0.0"
}
```

#### POST /api/similarity
Duplicate candidate scoring.

**Request:**
```json
{
  "new_text": "Arabic description of new report",
  "candidates": [
    { "id": "uuid-1", "description": "existing report text" },
    { "id": "uuid-2", "description": "another report text" }
  ]
}
```

**Response:**
```json
[
  { "id": "uuid-1", "score": 0.91 },
  { "id": "uuid-2", "score": 0.43 }
]
```

#### GET /health
Health check for .NET backend to verify AI service availability.

**Response:**
```json
{ "status": "healthy", "model_loaded": true }
```

### 5.3 Confidence Thresholds

| Threshold | Behavior |
|---|---|
| `confidence >= 0.75` | Display suggestion with confidence % |
| `0.50 <= confidence < 0.75` | Display suggestion, flagged as low confidence |
| `confidence < 0.50` | Mark for mandatory human review — no suggestion shown |
| Similarity `score >= 0.75` | Show as duplicate candidate to supervisor |

### 5.4 Training Data Strategy

| Source | Purpose |
|---|---|
| Team-generated Arabic reports (~300) | Gold standard — 10 members × 30 reports each |
| 311 NYC / Chicago Open Data | Category & priority structure reference |
| GPT/Claude-generated Arabic samples | Data augmentation |
| SemEval / HARD Arabic datasets | NLP classification baseline |

---

## 6. Frontend Requirements (Angular)

### 6.1 Pages & Routes

| Route | Component | Access |
|---|---|---|
| `/` | Home / Landing | Public |
| `/auth/login` | Login | Public |
| `/auth/register` | Register | Public |
| `/citizen/report/new` | Submit Report | Citizen |
| `/citizen/reports` | My Reports List | Citizen |
| `/citizen/reports/:id` | Report Status Detail | Citizen |
| `/dashboard` | Supervisor Dashboard | Supervisor |
| `/dashboard/reports` | Report Queue | Supervisor |
| `/dashboard/reports/:id` | Report Detail + AI Review | Supervisor |
| `/worker/tasks` | My Tasks | FieldWorker |
| `/worker/tasks/:id` | Task Detail + Evidence | FieldWorker |
| `/admin` | Admin Panel | Admin |

### 6.2 Map Integration

```typescript
// No Google Maps — Leaflet.js only
npm install leaflet ngx-leaflet @types/leaflet

// Map config
options: MapOptions = {
  layers: [
    tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
      attribution: '© OpenStreetMap contributors'
    })
  ],
  zoom: 15,
  center: latLng(30.0444, 31.2357) // Default: Cairo
};
```

### 6.3 AI Suggestion Display Rules

- Always label AI suggestions clearly: **"AI Suggestion"** badge.
- Always show confidence percentage next to suggestion.
- Always provide an **Override** button for the supervisor.
- Never display AI suggestion as a confirmed value.
- If AI analysis is pending or failed: show appropriate state message.

### 6.4 Citizen Report Form Steps

```
Step 1: Upload Photo (optional)
Step 2: Write Description (required, Arabic supported)
Step 3: Describe Location (required text, e.g. "near the intersection of...")
Step 4: Review AI Suggestion (category + authority)
Step 5: Confirm and Submit → show Report Reference ID
```

---

## 7. API Contract

### 7.1 Base URL & Versioning

```
Base URL: /api/v1/
Content-Type: application/json
Auth Header: Authorization: Bearer <jwt_token>
```

### 7.2 Core Endpoints

#### Reports

| Method | Endpoint | Role | Description |
|---|---|---|---|
| `POST` | `/reports` | Citizen | Submit new report |
| `GET` | `/reports` | Supervisor | Get report queue (with filters) |
| `GET` | `/reports/{id}` | Citizen/Supervisor/Worker | Get report details |
| `PUT` | `/reports/{id}/status` | Role-based | Update report status |
| `PUT` | `/reports/{id}/category` | Supervisor | Override AI category |
| `PUT` | `/reports/{id}/assign` | Supervisor | Assign to field worker |
| `GET` | `/reports/{id}/history` | Supervisor | Get status history |
| `POST` | `/reports/{id}/duplicates/{candidateId}` | Supervisor | Confirm/reject duplicate |

#### Field Worker Tasks

| Method | Endpoint | Role | Description |
|---|---|---|---|
| `GET` | `/tasks` | FieldWorker | Get assigned tasks |
| `GET` | `/tasks/{id}` | FieldWorker | Get task details |
| `POST` | `/tasks/{id}/progress` | FieldWorker | Update progress status |
| `POST` | `/tasks/{id}/evidence` | FieldWorker | Submit completion evidence + photos |

#### Auth

| Method | Endpoint | Role | Description |
|---|---|---|---|
| `POST` | `/auth/register` | Public | Register citizen account |
| `POST` | `/auth/login` | Public | Login, returns JWT |
| `POST` | `/auth/refresh` | Authenticated | Refresh JWT token |

#### Admin

| Method | Endpoint | Role | Description |
|---|---|---|---|
| `GET/POST` | `/admin/users` | Admin | List / create users |
| `PUT` | `/admin/users/{id}/role` | Admin | Update user role |
| `GET/POST/PUT` | `/admin/categories` | Admin | Manage issue categories |

### 7.3 Standard Response Envelopes

**Success:**
```json
{
  "success": true,
  "data": { ... },
  "message": "Report created successfully"
}
```

**Error:**
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Description is required",
    "details": { "field": "description" }
  }
}
```

### 7.4 Report Status Enum Values

```
Submitted | UnderReview | NeedsMoreInfo | Assigned | InProgress | Resolved | Rejected | Reopened
```

---

## 8. Cross-Team Integration Rules

### 8.1 Backend ↔ AI Service

| Rule | Detail |
|---|---|
| Communication | HTTP only — .NET calls Python, never the reverse |
| Trigger | .NET background job calls AI after report is saved |
| Timeout | 30 seconds max per AI call |
| Retry | Max 3 attempts with exponential backoff |
| Fallback | If AI unavailable: set AIAnalysis.ProcessingStatus = FAILED, keep report live |
| Auth | AI service runs internally — optional API key between .NET and Python |

### 8.2 Backend ↔ Frontend

| Rule | Detail |
|---|---|
| Contract | Swagger/OpenAPI spec published by backend from day one |
| Versioning | All endpoints prefixed `/api/v1/` |
| Shared types | Backend publishes DTO definitions; Frontend types mirror them |
| File upload | Multipart form data for photo upload |
| Pagination | All list endpoints paginated: `?page=1&pageSize=20` |

### 8.3 What Backend Provides to AI Team (and when)

```
Backend sends to AI:
├── reportId (UUID)
├── description (string — Arabic text)
├── imageUrl (accessible path/URL to uploaded photo)
└── locationDescription (string)

Backend expects from AI:
├── suggestedCategory (enum string)
├── confidence (float 0–1)
├── suggestedPriority (enum string)
├── responsibleAuthority (string)
├── generatedSummary (string)
└── [from /similarity] list of { id, score }
```

---

## 9. Security Requirements

| Requirement | Implementation |
|---|---|
| Authentication | JWT Bearer tokens, 1-hour expiry + refresh token |
| Authorization | Role-based claims enforced at endpoint and resource level |
| Resource scoping | Citizen → own reports only; FieldWorker → assigned tasks only |
| File validation | Validate MIME type server-side, not just file extension |
| File size limit | Max 10MB per upload |
| Input sanitization | Trim and validate all string inputs |
| Password hashing | ASP.NET Core Identity default (PBKDF2) |
| HTTPS | Required in all environments (dev can use dev certificate) |
| Internal services | AI service not exposed publicly — internal network only |
| Sensitive data | No personal data in logs; no unrestricted file storage URLs |

---

## 10. Error Handling Standards

### 10.1 HTTP Status Codes

| Code | Usage |
|---|---|
| `200 OK` | Successful GET / PUT |
| `201 Created` | Successful POST (new resource) |
| `400 Bad Request` | Validation failure |
| `401 Unauthorized` | Missing or invalid token |
| `403 Forbidden` | Valid token but insufficient role/scope |
| `404 Not Found` | Resource not found |
| `409 Conflict` | Duplicate resource or invalid state transition |
| `500 Internal Server Error` | Unexpected server error (never expose stack trace) |

### 10.2 AI Failure Handling

```
AI Service Unavailable or Error:
  → DO: Save report, set AIAnalysis.ProcessingStatus = FAILED
  → DO: Enqueue retry job (max 3 attempts)
  → DO: Show "AI analysis pending" in dashboard
  → DO NOT: Delete or invalidate the report
  → DO NOT: Block the supervisor from manual review
```

### 10.3 Invalid Status Transition

```
Invalid transition attempt:
  → Return: HTTP 409 Conflict
  → Body: { error: { code: "INVALID_TRANSITION", message: "..." } }
  → Log: actor, attempted transition, timestamp
```

---

## 11. Development Methodology

### Why Agile Scrum

| Reason | Explanation |
|---|---|
| AI needs iteration | Classification accuracy improves through experimentation and feedback cycles |
| UX needs validation | Usability testing may require reporting flow changes mid-project |
| Multiple interfaces | Citizen app, field worker, dashboard — better developed incrementally |
| Risk reduction | Early integration testing catches AI and system issues before final delivery |

### Sprint Structure (Suggested — 2-week sprints)

| Sprint | Focus |
|---|---|
| **Sprint 0** | Setup: repos, DB schema, API skeleton, Swagger, Docker (if used), team contracts |
| **Sprint 1** | Auth + User roles + Report submission (Backend + Frontend) |
| **Sprint 2** | AI analysis pipeline + Basic operator dashboard |
| **Sprint 3** | Duplicate detection + Field worker interface |
| **Sprint 4** | Notifications + Status history + Evidence upload |
| **Sprint 5** | Analytics dashboard + Admin panel |
| **Sprint 6** | Integration testing + Bug fixes + Performance |
| **Sprint 7** | Final polish + Demo preparation + Documentation |

---

## 12. Team Workflow & Git Strategy

### 12.1 Branch Naming

```
main                          ← Protected, production-ready only
develop                       ← Integration branch
feature/BE-report-submission  ← Backend feature
feature/FE-citizen-form       ← Frontend feature
feature/AI-classification     ← AI team feature
bugfix/BE-status-transition   ← Bug fix
```

**Prefix convention:**
- `BE-` → Backend
- `FE-` → Frontend
- `AI-` → ML / AI team
- `CV-` → Computer Vision team

### 12.2 Pull Request Rules

- PR must target `develop`, never directly to `main`.
- Minimum 1 reviewer from the same team before merge.
- Swagger must be updated before backend PR is approved.
- No PR merged with failing CI checks (if CI is set up).
- PR description must state: What changed, Why, How to test.

### 12.3 Weekly Sync (30 min)

Each team reports:
1. ✅ What was completed this week
2. 🔨 What is in progress
3. 🚧 Any blockers or cross-team dependencies

### 12.4 Shared Artifacts (Everyone Keeps Updated)

| Artifact | Owner | Location |
|---|---|---|
| Swagger / OpenAPI spec | Backend | Auto-generated from code |
| Shared Postman collection | Backend | GitHub `/docs/postman/` |
| DB migration history | Backend | EF Migrations folder |
| AI endpoint contract | AI team | GitHub `/docs/ai-api.md` |
| This TRD | All teams | GitHub `/docs/TRD.md` |

---

## 13. Definition of Done

A feature is **Done** when all of the following are true:

### Backend Feature
- [ ] Endpoint implemented and returns correct HTTP status codes
- [ ] Input validation applied (server-side)
- [ ] Authorization enforced (correct roles only)
- [ ] StatusHistory record created on status change
- [ ] AI analysis stored separately from original report
- [ ] Swagger documentation updated
- [ ] Postman collection updated

### AI Feature
- [ ] Endpoint returns correct JSON structure per contract
- [ ] Confidence score included in every response
- [ ] Health check endpoint returns healthy
- [ ] Failure returns HTTP error (not silent failure)
- [ ] Contract reviewed and approved by backend team

### Frontend Feature
- [ ] All form validations applied (client-side)
- [ ] API errors handled gracefully (user sees meaningful message)
- [ ] AI suggestions clearly labeled with "AI Suggestion" badge
- [ ] Override controls available wherever AI suggestion is shown
- [ ] Arabic language and RTL layout verified
- [ ] Works on Chrome, Firefox, Edge (MVP browsers)

### Any Feature
- [ ] No hardcoded credentials or sensitive values in code
- [ ] Feature branch merged into `develop` via PR with review
- [ ] Tested against the shared Postman collection

---

*Technical Requirements Document — CityPulse AI — Version 1.0 — December 2026*
