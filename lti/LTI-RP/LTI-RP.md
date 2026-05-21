# LTI ATS — Solution Design

> Author: Roselyn Piñango (RP) · Date: 2026-05-05

---

## Product Description

LTI ATS is a next-generation applicant-tracking platform purpose-built for mid-market companies (200–5,000 employees) that must hire at scale without sacrificing candidate quality or recruiter experience. Unlike legacy tools that bolt AI on top of decade-old workflows, LTI is architected from the ground up around three core capabilities: AI-native candidate screening, real-time recruiter–manager collaboration, and no-code workflow automation. The result is a single coherent system that replaces the fragmented combination of ATS, email threads, spreadsheets, and calendar apps that most recruiting teams rely on today.

Today's HR teams waste hours manually reviewing CVs, chasing Hiring Managers for feedback, and manually triggering repetitive actions — scheduling reminders, rejection emails, status updates. Existing market leaders (Greenhouse, Lever, Workday) address these problems in isolation or not at all. LTI unifies them into one platform, reducing time-to-hire by up to 40% and eliminating the context-switching that fragments modern recruiting teams.

LTI's competitive advantage rests on three pillars incumbents cannot replicate quickly: a proprietary ranking model trained on real hiring outcomes (not generic text similarity), a real-time collaborative layer built on CRDT technology that lets Recruiters and Hiring Managers edit Scorecards simultaneously without conflicts, and an automation engine any non-technical Recruiter can configure without engineering support.

### Main Functions

- **AI Screening & Ranking** — Automatically parses CVs, extracts skills and experience, and ranks Candidates against Job Position criteria using semantic similarity and an outcome-trained scoring model.
- **Collaborative Pipeline Management** — Provides a real-time shared view of the hiring Pipeline where Recruiters and Hiring Managers can move Applications, add comments, and fill Scorecards simultaneously with live presence indicators.
- **No-Code Workflow Automation** — Drag-and-drop automation builder that triggers actions (send email, advance Stage, notify Slack, create calendar event) based on Application state changes — no developer required.
- **Automated Interview Scheduling** — Integrates with Google Calendar and Outlook to surface availability slots and lets Candidates self-schedule via a branded portal link, eliminating back-and-forth email.
- **Structured Scorecard Evaluation** — Standardized, role-specific Scorecards with weighted criteria ensure every Interviewer evaluates Candidates consistently, reducing unconscious bias.
- **Offer Management** — Digital Offer creation, approval workflows, e-signature integration, and expiry tracking in a single module connected to the Application record.
- **Analytics & Reporting** — Real-time dashboards for time-to-hire, Pipeline velocity, Stage conversion rates, and source-of-hire attribution to drive data-informed hiring decisions.
- **Multi-Channel Notifications** — Configurable alerts via email, in-app, Slack, and SMS keep every stakeholder informed of Application progress without manual follow-up.

---

## Lean Canvas

### Problem
1. Manual CV review creates screening bottlenecks that delay shortlisting by days or weeks at scale.
2. Recruiters and Hiring Managers operate in silos — feedback loops happen over email threads outside the ATS.
3. Repetitive tasks (scheduling, status updates, rejection emails) consume 30–40% of Recruiter bandwidth.

### Customer Segments
- **Primary**: In-house Recruiters at mid-market companies managing 10–200 open roles concurrently.
- **Secondary**: Hiring Managers and HR Leads who review and approve Candidates.
- **Tertiary**: Candidates interacting with the Application and scheduling portal.
- **Early Adopters**: Fast-growing tech companies with high-volume, repeatable hiring processes.

### Unique Value Proposition
The only ATS that combines AI-native candidate screening, live recruiter–manager collaboration, and no-code automation in one integrated platform — cutting time-to-hire by up to 40%.

### Solution
1. **AI Screening & Ranking**: LLM-powered CV parsing and multi-factor scoring surfaces best-fit Candidates in seconds.
2. **Real-Time Collaboration**: CRDT-backed Scorecards and Pipeline views let Recruiters and Managers work simultaneously with live presence indicators.
3. **No-Code Automation Engine**: Visual workflow builder triggers actions on Stage changes — no engineering required.

### Channels
- Direct SaaS sales (outbound SDR team targeting HR leaders at mid-market companies).
- LinkedIn Marketplace and HRIS App Stores (BambooHR, Workday integrations).
- Integration partner ecosystem (background-check, e-signature, job-board vendors).
- Content marketing and community-led growth (recruiter communities, HR conferences).

### Revenue Streams
- **Starter**: $3/seat/month — up to 5 users, 3 active Job Positions.
- **Growth**: $8/seat/month — unlimited Job Positions, AI screening, basic automations.
- **Enterprise**: Custom pricing — SSO, dedicated support, custom integrations, advanced analytics.
- Usage-based AI inference overage for high-volume screening above plan limits.

### Cost Structure
- Cloud infrastructure (AWS): compute, storage, CDN, egress.
- AI inference costs (LLM API calls for CV parsing and ranking).
- Engineering and ML team salaries.
- Sales, marketing, and customer success payroll.
- Third-party SaaS integrations (calendar APIs, e-signature, email delivery).

### Key Metrics
- **Time-to-Hire**: Average days from Job Position open to Offer accepted.
- **Pipeline Velocity**: Applications advancing through Stages per week per Recruiter.
- **Screening Accuracy**: Correlation between AI rank and final hiring decision.
- **NPS**: Net Promoter Score from Recruiters and Hiring Managers.
- **Activation Rate**: % of new accounts completing first AI screening run within 7 days.

### Unfair Advantage
- Proprietary ranking model trained on historical hiring outcome data — not just semantic similarity.
- Real-time collaboration layer using CRDT technology — non-trivial to replicate, deeply integrated.
- Cross-customer anonymized benchmarking data that continuously improves the ranking model.

```mermaid
block-beta
  columns 5
  problem["Problem\n1. Manual CV screening\n2. Recruiter-manager silos\n3. Repetitive manual tasks"]:1
  solution["Solution\n1. AI screening & ranking\n2. Real-time collaboration\n3. No-code automation"]:1
  uvp["Unique Value Proposition\nAI + collaboration + automation — one platform, 40% faster hiring"]:1
  unfair["Unfair Advantage\nOutcome-trained ranking model + CRDT layer + cross-customer benchmarking"]:1
  segments["Customer Segments\nMid-market companies\nRecruiters · Hiring Managers\nHR Leads · Candidates"]:1
  metrics["Key Metrics\nTime-to-hire\nPipeline velocity\nScreening accuracy\nNPS · Activation rate"]:1
  channels["Channels\nDirect SaaS sales · LinkedIn Marketplace · HRIS App Stores · Partner ecosystem"]:3
  early["Early Adopters\nFast-growing tech companies with high-volume repeatable hiring"]:1
  cost["Cost Structure\nCloud infra · AI inference · Engineering & ML · Sales & CS"]:2
  space:1
  revenue["Revenue Streams\nStarter $3/seat · Growth $8/seat · Enterprise custom · AI usage overage"]:2
```

---

## Use Cases

### Use Case 1: AI-Powered Candidate Screening and Ranking

**Description**: When a Recruiter opens a Job Position with pending Applications, they trigger the AI screening module. The AI/ML Service parses each CV, generates semantic embeddings, and scores every Candidate against the Job Position criteria using a weighted multi-factor model. The Recruiter receives a ranked shortlist with per-Candidate score breakdowns in seconds rather than hours.

**Actors**
- Primary: Recruiter
- Secondary: AI/ML Service (automated actor)

**Preconditions**
- At least one Job Position is in `OPEN` status.
- At least one Application exists with status `NEW` (CV uploaded).
- The AI/ML Service is available and the Vector Store contains the Job Position description embedding.

**Main Flow**
1. Recruiter opens a Job Position in the LTI ATS Web App and clicks "Screen Candidates."
2. The Web App sends a screening request to the API Gateway.
3. The API Gateway routes the request to the ATS Core Service.
4. The Core Service retrieves all `NEW` Applications for the Job Position from the Relational DB.
5. The Core Service publishes a screening job to the Message Queue.
6. The AI/ML Service consumes the job, downloads each CV file from File Storage, and parses it.
7. The Embedding Generator converts CV text and the Job Position description into dense vector embeddings.
8. The Similarity Search component finds the closest CV embeddings to the job description embedding in the Vector Store.
9. The Ranking Engine applies a weighted multi-factor score (semantic similarity 40%, skill match 30%, experience level 20%, education 10%).
10. The AI/ML Service publishes ranked Application objects with score breakdowns back to the Message Queue.
11. The Core Service consumes the results, persists scores to the Relational DB, and updates Application statuses to `SCREENED`.
12. The Web App displays the ranked shortlist with score breakdowns to the Recruiter.

**Alternative Flows**
- **A1 — CV parsing failure**: If a CV file is corrupted or unsupported, the AI/ML Service marks that Application `PARSING_FAILED`, excludes it from ranking, and notifies the Recruiter.
- **A2 — AI Service unavailable**: If the AI/ML Service is unreachable, the Core Service queues the job with a retry policy (3 attempts, exponential backoff) and informs the Recruiter of a processing delay.

**Postconditions**
- All eligible Applications are updated to `SCREENED` status with AI scores stored.
- The Recruiter sees a ranked shortlist ordered by fit score.
- Unscored Applications (parsing failures) are flagged for manual review.

```mermaid
sequenceDiagram
  actor Recruiter
  participant Web as Web App (SPA)
  participant GW as API Gateway
  participant Core as ATS Core Service
  participant MQ as Message Queue
  participant AI as AI/ML Service
  participant FS as File Storage
  participant VS as Vector Store
  participant DB as Relational DB

  Recruiter->>Web: Click "Screen Candidates" on Job Position
  Web->>GW: POST /job-positions/{id}/screen
  GW->>Core: screenCandidates(jobPositionId)
  Core->>DB: fetchApplications(jobPositionId, status=NEW)
  DB-->>Core: Application[]
  Core->>MQ: publish(screening_job, {applications, jobPosition})
  MQ-->>AI: consume(screening_job)
  AI->>FS: downloadCV(application.cvFileKey)
  FS-->>AI: CV binary
  AI->>AI: cvParser.parse(cvBinary)
  AI->>AI: embeddingGenerator.embed(cvText, jobDescription)
  AI->>VS: similaritySearch(jobEmbedding, cvEmbeddings)
  VS-->>AI: similarityScores[]
  AI->>AI: rankingEngine.score(similarities, criteria)
  AI->>MQ: publish(screening_result, {rankedApplications})
  MQ-->>Core: consume(screening_result)
  Core->>DB: updateApplicationScores(rankedApplications)
  DB-->>Core: OK
  Core-->>GW: screeningResults
  GW-->>Web: 200 OK {rankedCandidates}
  Web-->>Recruiter: Ranked shortlist with score breakdowns displayed
```

---

### Use Case 2: Collaborative Pipeline Management

**Description**: A Recruiter advances an Application to the Interview Stage. The Hiring Manager receives an in-app and email notification, opens the live Scorecard session, and both actors interact with the same Scorecard in real time — seeing each other's edits, comments, and ratings as they type. When the Manager submits the Scorecard, the Recruiter is notified instantly and can decide on the next Pipeline step.

**Actors**
- Primary: Recruiter, Hiring Manager
- Secondary: Notification Service, Collaboration Layer

**Preconditions**
- The Application exists and is in a Pipeline Stage prior to Interview.
- Both Recruiter and Hiring Manager have User accounts with appropriate roles on the Job Position.
- A Scorecard template has been configured for the Job Position.

**Main Flow**
1. Recruiter drags the Application card from the current Stage to the Interview Stage in the Pipeline board.
2. The Web App sends a stage-advance request to the API Gateway.
3. The ATS Core Service updates the Application's `pipeline_stage_id` in the Relational DB.
4. The Core Service publishes a `stage_changed` event to the Message Queue.
5. The Notification Service consumes the event and sends an in-app and email notification to the Hiring Manager.
6. The Hiring Manager opens the Application from the notification link.
7. The Collaboration Layer creates a live Scorecard session and returns the current state and session token.
8. The Recruiter's view updates with a presence indicator — "Hiring Manager is reviewing."
9. The Hiring Manager fills Scorecard fields; each change is broadcast via WebSocket to all session participants.
10. The Recruiter sees the Hiring Manager's edits in real time without refreshing.
11. The Hiring Manager submits the completed Scorecard.
12. The Core Service persists the Scorecard to the Relational DB.
13. The Notification Service sends a "Scorecard submitted" notification to the Recruiter.

**Alternative Flows**
- **A1 — Manager rejects the Application**: Instead of submitting the Scorecard, the Manager marks it "No hire." The Core Service transitions the Application to `REJECTED` and notifies the Recruiter.
- **A2 — Concurrent edit conflict**: If two participants edit the same Scorecard field simultaneously, the CRDT layer resolves the conflict and broadcasts the merged state to both clients without data loss.

**Postconditions**
- The Scorecard is persisted and linked to the Interview record.
- The Application status reflects the Manager's evaluation.
- The Recruiter receives a notification with the Scorecard summary to decide on next steps.

```mermaid
sequenceDiagram
  actor Recruiter
  actor Manager as Hiring Manager
  participant Web as Web App (SPA)
  participant GW as API Gateway
  participant Core as ATS Core Service
  participant MQ as Message Queue
  participant Notif as Notification Service
  participant Collab as Collaboration Layer
  participant DB as Relational DB

  Recruiter->>Web: Drag Application to Interview Stage
  Web->>GW: PATCH /applications/{id}/stage {newStageId}
  GW->>Core: advanceStage(applicationId, newStageId)
  Core->>DB: updateApplicationStage(applicationId, stageId)
  DB-->>Core: OK
  Core->>MQ: publish(stage_changed, {applicationId, managerId})
  MQ-->>Notif: consume(stage_changed)
  Notif-->>Manager: In-app + email notification
  Manager->>Web: Opens Application from notification
  Web->>Collab: joinScorecardSession(scorecardId, managerId)
  Collab-->>Web: sessionToken + currentState
  Collab-->>Recruiter: presenceUpdate("Manager is reviewing")
  Manager->>Web: Fills Scorecard fields
  Web->>Collab: broadcastEdit(fieldId, value, managerId)
  Collab-->>Recruiter: liveUpdate(fieldId, value)
  Recruiter->>Web: Views Manager edits in real time
  Manager->>Web: Submits Scorecard
  Web->>GW: POST /scorecards/{id}/submit {ratings, notes}
  GW->>Core: submitScorecard(scorecardId, data)
  Core->>DB: saveScorecard(scorecardId, data)
  DB-->>Core: OK
  Core->>MQ: publish(scorecard_submitted, {applicationId, recruiterId})
  MQ-->>Notif: consume(scorecard_submitted)
  Notif-->>Recruiter: Notification: Scorecard submitted by Manager
  Core-->>GW: 200 OK
  GW-->>Web: scorecardSaved
```

---

### Use Case 3: Automated Interview Scheduling with Calendar Integration

**Description**: After a Recruiter decides to schedule an Interview for a Candidate, the system automatically queries the interviewers' calendar availability via the Integration Service, generates available slots, and sends the Candidate a self-service scheduling link. The Candidate picks a slot; the system creates calendar events for all attendees and sends confirmation notifications — with zero manual back-and-forth after the initial trigger.

**Actors**
- Primary: Recruiter, Candidate
- Secondary: Integration Service, Google Calendar (external), Notification Service

**Preconditions**
- The Application is in a Stage that requires an Interview.
- The Recruiter has selected an Interview type and a list of interviewers.
- Interviewers' calendars are connected to LTI ATS via the Integration Service.

**Main Flow**
1. Recruiter selects "Schedule Interview" on the Application and specifies interviewers and a date window.
2. The Web App sends a scheduling request to the API Gateway.
3. The Core Service creates an Interview record with status `PENDING_SCHEDULE`.
4. The Core Service instructs the Integration Service to query calendar availability for the interviewers within the date window.
5. The Integration Service calls Google Calendar's Freebusy API for each interviewer.
6. Available time slots are returned, filtered against business hours and Interview duration.
7. The Core Service generates a self-service scheduling link embedded with available slots.
8. The Notification Service sends the scheduling link to the Candidate via email.
9. The Candidate opens the link (no login required) and selects a preferred slot.
10. The Web App confirms the selection to the API Gateway.
11. The Integration Service creates a calendar event in Google Calendar for all attendees.
12. Google Calendar returns the created event ID and video conference link.
13. The Core Service updates the Interview record: status `SCHEDULED`, `calendar_event_id` persisted.
14. The Notification Service sends confirmation emails and calendar invites to all participants.
15. The Recruiter's Pipeline view updates to reflect the scheduled Interview.

**Alternative Flows**
- **A1 — No availability found**: If no common slots exist in the specified window, the Core Service notifies the Recruiter to expand the date range or change interviewers.
- **A2 — Candidate does not respond within 48 hours**: An automated reminder is sent at 24-hour intervals; after 72 hours without a response, the Recruiter is alerted to follow up manually.

**Postconditions**
- The Interview record is updated to `SCHEDULED` with the calendar event ID stored.
- All attendees have a calendar event with the correct time and video conference link.
- The Application card in the Pipeline reflects the scheduled Interview.

```mermaid
sequenceDiagram
  actor Recruiter
  actor Candidate
  participant Web as Web App (SPA)
  participant GW as API Gateway
  participant Core as ATS Core Service
  participant Integ as Integration Service
  participant Cal as Google Calendar
  participant Notif as Notification Service
  participant DB as Relational DB

  Recruiter->>Web: Select "Schedule Interview", specify interviewers and date window
  Web->>GW: POST /interviews {applicationId, interviewers, dateWindow}
  GW->>Core: createInterview(applicationId, options)
  Core->>DB: insertInterview(status=PENDING_SCHEDULE)
  DB-->>Core: interviewId
  Core->>Integ: getCalendarAvailability(interviewers[], dateWindow)
  Integ->>Cal: GET /freebusy {timeMin, timeMax, items}
  Cal-->>Integ: busySlots[]
  Integ-->>Core: availableSlots[]
  Core->>Core: generateSchedulingLink(interviewId, availableSlots)
  Core->>Notif: sendSchedulingInvite(candidateEmail, schedulingLink)
  Notif-->>Candidate: Email with self-service scheduling link
  Candidate->>Web: Opens link, selects preferred slot
  Web->>GW: POST /interviews/{id}/confirm {selectedSlot}
  GW->>Core: confirmSlot(interviewId, slot)
  Core->>Integ: createCalendarEvent(slot, attendees[])
  Integ->>Cal: POST /events {summary, attendees, start, end, conferenceData}
  Cal-->>Integ: calendarEvent {eventId, meetLink}
  Integ-->>Core: calendarEventId, meetLink
  Core->>DB: updateInterview(status=SCHEDULED, calendarEventId, meetLink)
  DB-->>Core: OK
  Core->>Notif: sendConfirmations(recruiter, candidate, interviewers[])
  Notif-->>Recruiter: Confirmation email + calendar invite
  Notif-->>Candidate: Confirmation email + calendar invite
  Core-->>GW: 200 OK {interviewId, meetLink}
  GW-->>Web: interviewScheduled
  Web-->>Recruiter: Pipeline updated — Interview scheduled
```

---

## Data Model

### Entities and Attributes

**Company**
- `id`: UUID (PK)
- `name`: String
- `industry`: String
- `size`: Integer
- `website_url`: String
- `created_at`: Timestamp

**User**
- `id`: UUID (PK)
- `company_id`: UUID (FK → Company)
- `full_name`: String
- `email`: String (unique)
- `role`: Enum (RECRUITER, HIRING_MANAGER, HR_LEAD, ADMIN)
- `is_active`: Boolean
- `created_at`: Timestamp

**JobPosition**
- `id`: UUID (PK)
- `company_id`: UUID (FK → Company)
- `created_by`: UUID (FK → User)
- `title`: String
- `description`: Text
- `location`: String
- `employment_type`: Enum (FULL_TIME, PART_TIME, CONTRACT)
- `status`: Enum (DRAFT, OPEN, PAUSED, CLOSED)
- `created_at`: Timestamp
- `closed_at`: Timestamp (nullable)

**Pipeline**
- `id`: UUID (PK)
- `job_position_id`: UUID (FK → JobPosition)
- `name`: String
- `created_at`: Timestamp

**PipelineStage**
- `id`: UUID (PK)
- `pipeline_id`: UUID (FK → Pipeline)
- `name`: String
- `order_index`: Integer
- `stage_type`: Enum (SCREENING, INTERVIEW, ASSESSMENT, OFFER, HIRED, REJECTED)
- `auto_advance_rules`: JSONB (nullable)

**Candidate**
- `id`: UUID (PK)
- `email`: String (unique)
- `full_name`: String
- `phone`: String (nullable)
- `linkedin_url`: String (nullable)
- `location`: String (nullable)
- `created_at`: Timestamp

**Application**
- `id`: UUID (PK)
- `candidate_id`: UUID (FK → Candidate)
- `job_position_id`: UUID (FK → JobPosition)
- `pipeline_stage_id`: UUID (FK → PipelineStage)
- `status`: Enum (NEW, SCREENED, IN_REVIEW, INTERVIEW, OFFER, HIRED, REJECTED)
- `ai_score`: Float (nullable)
- `cv_file_key`: String
- `source`: Enum (LINKEDIN, PORTAL, REFERRAL, DIRECT)
- `applied_at`: Timestamp
- `updated_at`: Timestamp

**Interview**
- `id`: UUID (PK)
- `application_id`: UUID (FK → Application)
- `interview_type`: Enum (PHONE_SCREEN, TECHNICAL, PANEL, FINAL)
- `scheduled_at`: Timestamp (nullable)
- `duration_minutes`: Integer
- `location_url`: String (nullable)
- `calendar_event_id`: String (nullable)
- `status`: Enum (PENDING_SCHEDULE, SCHEDULED, COMPLETED, CANCELLED)
- `created_at`: Timestamp

**Scorecard**
- `id`: UUID (PK)
- `interview_id`: UUID (FK → Interview)
- `evaluator_id`: UUID (FK → User)
- `overall_rating`: Enum (STRONG_NO, NO, NEUTRAL, YES, STRONG_YES)
- `criteria_ratings`: JSONB
- `notes`: Text (nullable)
- `submitted_at`: Timestamp (nullable)
- `created_at`: Timestamp

**Offer**
- `id`: UUID (PK)
- `application_id`: UUID (FK → Application)
- `created_by`: UUID (FK → User)
- `salary_amount`: Decimal
- `salary_currency`: String
- `start_date`: Date
- `status`: Enum (DRAFT, SENT, ACCEPTED, DECLINED, EXPIRED)
- `signed_document_url`: String (nullable)
- `issued_at`: Timestamp
- `expires_at`: Timestamp

**Notification**
- `id`: UUID (PK)
- `user_id`: UUID (FK → User)
- `application_id`: UUID (FK → Application, nullable)
- `channel`: Enum (EMAIL, IN_APP, SLACK, SMS)
- `event_type`: String
- `message`: Text
- `sent_at`: Timestamp
- `read_at`: Timestamp (nullable)

```mermaid
erDiagram
  COMPANY {
    uuid id PK
    string name
    string industry
    int size
    string website_url
    timestamp created_at
  }
  USER {
    uuid id PK
    uuid company_id FK
    string full_name
    string email
    enum role
    bool is_active
    timestamp created_at
  }
  JOB_POSITION {
    uuid id PK
    uuid company_id FK
    uuid created_by FK
    string title
    text description
    enum employment_type
    enum status
    timestamp created_at
    timestamp closed_at
  }
  PIPELINE {
    uuid id PK
    uuid job_position_id FK
    string name
    timestamp created_at
  }
  PIPELINE_STAGE {
    uuid id PK
    uuid pipeline_id FK
    string name
    int order_index
    enum stage_type
    jsonb auto_advance_rules
  }
  CANDIDATE {
    uuid id PK
    string email
    string full_name
    string phone
    string linkedin_url
    string location
    timestamp created_at
  }
  APPLICATION {
    uuid id PK
    uuid candidate_id FK
    uuid job_position_id FK
    uuid pipeline_stage_id FK
    enum status
    float ai_score
    string cv_file_key
    enum source
    timestamp applied_at
    timestamp updated_at
  }
  INTERVIEW {
    uuid id PK
    uuid application_id FK
    enum interview_type
    timestamp scheduled_at
    int duration_minutes
    string location_url
    string calendar_event_id
    enum status
    timestamp created_at
  }
  SCORECARD {
    uuid id PK
    uuid interview_id FK
    uuid evaluator_id FK
    enum overall_rating
    jsonb criteria_ratings
    text notes
    timestamp submitted_at
    timestamp created_at
  }
  OFFER {
    uuid id PK
    uuid application_id FK
    uuid created_by FK
    decimal salary_amount
    string salary_currency
    date start_date
    enum status
    string signed_document_url
    timestamp issued_at
    timestamp expires_at
  }
  NOTIFICATION {
    uuid id PK
    uuid user_id FK
    uuid application_id FK
    enum channel
    string event_type
    text message
    timestamp sent_at
    timestamp read_at
  }

  COMPANY ||--o{ USER : "employs"
  COMPANY ||--o{ JOB_POSITION : "posts"
  USER ||--o{ JOB_POSITION : "creates"
  JOB_POSITION ||--|| PIPELINE : "has"
  PIPELINE ||--o{ PIPELINE_STAGE : "contains"
  CANDIDATE ||--o{ APPLICATION : "submits"
  JOB_POSITION ||--o{ APPLICATION : "receives"
  PIPELINE_STAGE ||--o{ APPLICATION : "classifies"
  APPLICATION ||--o{ INTERVIEW : "schedules"
  INTERVIEW ||--o{ SCORECARD : "generates"
  USER ||--o{ SCORECARD : "fills"
  APPLICATION ||--o| OFFER : "receives"
  USER ||--o{ OFFER : "creates"
  USER ||--o{ NOTIFICATION : "receives"
  APPLICATION ||--o{ NOTIFICATION : "triggers"
```

---

## High-Level System Design

### Architecture Style

LTI ATS adopts a **microservices architecture** organized around five deep modules: the AI/ML Service, the Pipeline Engine (embedded in ATS Core Service), the Integration Service, the Collaboration Layer, and the Notification Service. This style is chosen for three reasons:

1. **Independent scaling**: The AI/ML Service (CPU/GPU-intensive) and Collaboration Layer (connection-heavy WebSocket) have radically different resource profiles that must scale independently.
2. **Fault isolation**: A failure in the Integration Service (third-party calendar API outage) must not degrade the core Pipeline management experience.
3. **Technology fit**: CV parsing and ranking (Python/ML ecosystem), real-time collaboration (Node.js/WebSocket), and relational data management (Node.js/PostgreSQL) are best served by different runtimes.

An asynchronous event backbone (RabbitMQ) decouples producers from consumers for non-latency-sensitive operations (screening jobs, notification dispatch, analytics ingestion), while synchronous REST paths handle user-facing requests requiring immediate responses.

### Components

| Component | Purpose | Technology |
|---|---|---|
| **Web App (SPA)** | Primary UI for Recruiters, Hiring Managers, HR Leads | React 18, TypeScript, TailwindCSS |
| **API Gateway** | TLS termination, routing, rate limiting, JWT validation | Kong / Nginx |
| **Auth Service** | OAuth 2.0 / OIDC authentication, JWT issuance, RBAC | Node.js + Keycloak |
| **ATS Core Service** | Job Positions, Pipeline state machine, Applications, Offers | Node.js + Fastify + TypeORM |
| **AI/ML Service** | CV parsing, embedding generation, candidate ranking, semantic search | Python + FastAPI + spaCy + LangChain |
| **Integration Service** | LinkedIn, Google Calendar, Outlook, Slack connectors | Node.js + Axios |
| **Collaboration Layer** | Real-time Scorecard co-editing, presence, live Pipeline updates | Node.js + Socket.IO + Yjs (CRDT) |
| **Notification Service** | Multi-channel delivery: email, in-app, Slack, SMS; deduplication | Node.js + BullMQ |
| **Analytics Service** | Hiring funnel metrics, time-to-hire, source attribution dashboards | Python + dbt + Apache Superset |
| **Relational DB** | Primary transactional store for all core entities | PostgreSQL 16 |
| **Document Store** | Parsed CV objects, Scorecard templates, audit logs | MongoDB |
| **Vector Store** | CV and Job Position description embeddings for semantic search | pgvector (PostgreSQL extension) |
| **Message Queue** | Async event backbone for screening, notifications, analytics | RabbitMQ |
| **File Storage** | Raw CV files, Offer documents, profile photos | AWS S3 |
| **Cache** | Sessions, rate-limit counters, real-time presence state | Redis |

```mermaid
graph TB
  subgraph Clients["Client Layer"]
    WEB["Web App SPA\nReact + TypeScript"]
    CAND["Candidate Portal\nNext.js SSR"]
  end

  subgraph Gateway["Entry Layer"]
    GW["API Gateway\nKong / Nginx"]
    AUTH["Auth Service\nNode.js + Keycloak"]
  end

  subgraph Services["Core Services"]
    CORE["ATS Core Service\nNode.js + Fastify"]
    COLLAB["Collaboration Layer\nSocket.IO + Yjs"]
    AI["AI/ML Service\nPython + FastAPI"]
    INTEG["Integration Service\nNode.js"]
    NOTIF["Notification Service\nNode.js + BullMQ"]
    ANALYTICS["Analytics Service\nPython + dbt"]
  end

  subgraph Data["Data Layer"]
    DB[("Relational DB\nPostgreSQL 16")]
    DOCS[("Document Store\nMongoDB")]
    VECTOR[("Vector Store\npgvector")]
    MQ{{"Message Queue\nRabbitMQ"}}
    FILES[("File Storage\nAWS S3")]
    CACHE[("Cache\nRedis")]
  end

  subgraph External["External Systems"]
    LINKEDIN["LinkedIn API"]
    GCAL["Google Calendar"]
    SLACK["Slack"]
    SENDGRID["SendGrid"]
  end

  WEB -->|HTTPS/REST| GW
  CAND -->|HTTPS/REST| GW
  WEB -->|WebSocket| COLLAB
  GW -->|JWT validate| AUTH
  GW -->|HTTP| CORE
  GW -->|HTTP| AI
  AUTH --> CACHE
  CORE --> DB
  CORE --> MQ
  CORE --> FILES
  CORE --> CACHE
  COLLAB --> CACHE
  AI --> VECTOR
  AI --> DOCS
  AI --> FILES
  MQ -->|screening jobs| AI
  MQ -->|notification events| NOTIF
  MQ -->|integration events| INTEG
  MQ -->|analytics facts| ANALYTICS
  INTEG --> LINKEDIN
  INTEG --> GCAL
  NOTIF --> SLACK
  NOTIF --> SENDGRID
  ANALYTICS --> DB
```

### Non-Functional Requirements

| Dimension | Launch target | Scale target (24 months) |
|---|---|---|
| Availability | 99.5% (≈ 44 h downtime/year) | 99.9% (≈ 8.7 h/year) |
| p95 API latency | < 300 ms (synchronous paths) | < 200 ms |
| Concurrent users | 500 | 10,000 |
| AI screening throughput | 100 CVs/minute | 2,000 CVs/minute |
| Real-time propagation delay | ≤ 100 ms | ≤ 50 ms |
| Data retention | 7 years (compliance) | Configurable per-company |
| Recovery Time Objective | 4 hours | 1 hour |
| Recovery Point Objective | 24 hours | 1 hour |

---

## C4 Diagrams

The C4 deep-dive focuses on the **AI/ML Service** — LTI's most differentiated capability and the component with the highest architectural complexity.

### Level 1 — System Context

The System Context diagram shows LTI ATS as a single system. Four human actors interact with it: the Recruiter who triggers screening and manages the Pipeline, the Hiring Manager who fills Scorecards and approves decisions, the HR Lead who configures the system and reads analytics, and the Candidate who applies and self-schedules Interviews. Five external systems support the platform: LinkedIn for talent sourcing and job distribution, Google Calendar and Microsoft Outlook for scheduling, Slack for team notifications, and SendGrid for transactional email delivery.

```mermaid
C4Context
  title System Context — LTI ATS

  Person(recruiter, "Recruiter", "Posts Job Positions, triggers AI screening, manages Pipeline stages and Applications")
  Person(manager, "Hiring Manager", "Fills Scorecards, approves or rejects Applications, signs off on Offers")
  Person(hrLead, "HR Lead / Admin", "Configures Pipelines and automations, monitors analytics dashboards")
  Person(candidate, "Candidate", "Submits Applications and self-schedules Interviews via the Candidate Portal")

  System(ltiAts, "LTI ATS", "Next-generation applicant-tracking platform with AI-native screening, real-time collaboration, and no-code workflow automation")

  System_Ext(linkedin, "LinkedIn", "Professional network — job posting distribution and candidate sourcing via API")
  System_Ext(googleCal, "Google Calendar", "Calendar service for querying interviewer availability and creating Interview events")
  System_Ext(outlook, "Microsoft Outlook", "Alternate calendar service for Outlook-based organizations")
  System_Ext(slack, "Slack", "Team communication platform for hiring pipeline notifications and alerts")
  System_Ext(sendgrid, "SendGrid", "Transactional email delivery for Candidate and User communications")

  Rel(recruiter, ltiAts, "Manages requisitions and Pipeline", "HTTPS")
  Rel(manager, ltiAts, "Reviews Candidates, fills Scorecards", "HTTPS")
  Rel(hrLead, ltiAts, "Configures and monitors system", "HTTPS")
  Rel(candidate, ltiAts, "Applies and self-schedules", "HTTPS")
  Rel(ltiAts, linkedin, "Posts Job Positions, sources Candidates", "REST API")
  Rel(ltiAts, googleCal, "Queries availability, creates Interview events", "REST API")
  Rel(ltiAts, outlook, "Queries availability, creates Interview events", "REST API")
  Rel(ltiAts, slack, "Sends hiring notifications", "Webhook")
  Rel(ltiAts, sendgrid, "Delivers transactional emails", "SMTP / REST API")
```

### Level 2 — Container

The Container diagram exposes the internal building blocks of LTI ATS. The AI/ML Service sits alongside the ATS Core Service behind the API Gateway, consuming screening jobs from the Message Queue and publishing ranked results back for the Core Service to persist. It reads raw CV files from File Storage, writes parsed CV objects to the Document Store, and reads/writes embeddings to the Vector Store. The Collaboration Layer communicates with clients via WebSocket independently of the API Gateway, sharing presence state through the Redis cache.

```mermaid
C4Container
  title Container Diagram — LTI ATS

  Person(recruiter, "Recruiter")
  Person(candidate, "Candidate")

  System_Boundary(ltiAts, "LTI ATS") {
    Container(webApp, "Web Application", "React + TypeScript", "SPA for Recruiters, Managers, and HR Leads — Pipeline board, Scorecard editor, Job Position management")
    Container(candidatePortal, "Candidate Portal", "Next.js SSR", "Public-facing portal for submitting Applications and self-service Interview scheduling")
    Container(apiGw, "API Gateway", "Kong / Nginx", "TLS termination, rate limiting, JWT forwarding, request routing to downstream services")
    Container(authSvc, "Auth Service", "Node.js + Keycloak", "OAuth 2.0 / OIDC authentication, JWT issuance, role-based access control enforcement")
    Container(coreSvc, "ATS Core Service", "Node.js + Fastify", "Job Positions, Applications, Pipeline state machine, Scorecards, Offers, Candidates — core domain logic")
    Container(aiSvc, "AI/ML Service", "Python + FastAPI", "CV parsing, embedding generation, semantic similarity search, multi-factor candidate ranking")
    Container(integSvc, "Integration Service", "Node.js", "LinkedIn, Google Calendar, Outlook, Slack, background-check API connectors and schema normalization")
    Container(notifSvc, "Notification Service", "Node.js + BullMQ", "Multi-channel delivery — email, in-app, Slack, SMS — with deduplication and user preference routing")
    Container(collabSvc, "Collaboration Layer", "Node.js + Socket.IO + Yjs", "Real-time Scorecard co-editing via CRDT, live Pipeline updates, presence indicators over WebSocket")
    Container(analyticsSvc, "Analytics Service", "Python + dbt + Superset", "Hiring funnel metrics, time-to-hire, Stage conversion rates, source attribution dashboards")
    ContainerDb(relDb, "Relational DB", "PostgreSQL 16", "Core transactional store: Company, User, JobPosition, Pipeline, Application, Interview, Offer, Scorecard")
    ContainerDb(docStore, "Document Store", "MongoDB", "Parsed CV objects, Scorecard templates, pipeline automation rules, audit log entries")
    ContainerDb(vectorStore, "Vector Store", "pgvector", "Dense embeddings for CV texts and Job Position descriptions — powers semantic similarity search")
    ContainerDb(mq, "Message Queue", "RabbitMQ", "Async event backbone: screening jobs, stage-change events, notification triggers, analytics fact rows")
    ContainerDb(fileStore, "File Storage", "AWS S3", "Raw CV files (PDF, DOCX), signed Offer documents, profile photos, email attachments")
    ContainerDb(cache, "Cache", "Redis", "JWT sessions, rate-limit counters, real-time presence state, self-service scheduling link tokens")
  }

  System_Ext(googleCal, "Google Calendar")
  System_Ext(linkedin, "LinkedIn")
  System_Ext(sendgrid, "SendGrid")
  System_Ext(slack, "Slack")

  Rel(recruiter, webApp, "Uses", "HTTPS")
  Rel(candidate, candidatePortal, "Applies and schedules", "HTTPS")
  Rel(webApp, apiGw, "API calls", "HTTPS / REST + JSON")
  Rel(candidatePortal, apiGw, "API calls", "HTTPS / REST + JSON")
  Rel(webApp, collabSvc, "Real-time collaboration", "WebSocket")
  Rel(apiGw, authSvc, "Validates JWT tokens", "gRPC")
  Rel(apiGw, coreSvc, "Routes core domain requests", "HTTP / REST")
  Rel(apiGw, aiSvc, "Routes AI screening requests", "HTTP / REST")
  Rel(coreSvc, relDb, "Reads and writes entities", "SQL / TCP")
  Rel(coreSvc, mq, "Publishes domain events", "AMQP")
  Rel(coreSvc, fileStore, "Stores and retrieves files", "S3 API")
  Rel(coreSvc, cache, "Caches sessions and tokens", "Redis protocol")
  Rel(collabSvc, cache, "Shares presence state", "Redis pub/sub")
  Rel(aiSvc, vectorStore, "Reads and writes embeddings", "SQL / pgvector")
  Rel(aiSvc, docStore, "Persists parsed CV objects", "MongoDB wire protocol")
  Rel(aiSvc, fileStore, "Downloads raw CV files", "S3 API")
  Rel(aiSvc, mq, "Consumes screening jobs, publishes ranked results", "AMQP")
  Rel(integSvc, mq, "Consumes integration events, publishes outcomes", "AMQP")
  Rel(integSvc, googleCal, "Queries availability, creates calendar events", "REST API")
  Rel(integSvc, linkedin, "Sources Candidates, posts Job Positions", "REST API")
  Rel(notifSvc, mq, "Consumes notification events", "AMQP")
  Rel(notifSvc, sendgrid, "Delivers transactional emails", "REST API")
  Rel(notifSvc, slack, "Sends Slack messages", "Webhook")
  Rel(analyticsSvc, relDb, "Reads metrics data", "SQL read replica")
```

### Level 3 — Component (AI/ML Service)

The Component diagram drills into the internals of the AI/ML Service. The REST API Layer is the single entry point, routing incoming requests and async queue messages to the correct internal component. The CV Parser downloads raw files from S3, extracts structured data using NLP, and passes clean text to the Embedding Generator. The Embedding Generator delegates LLM API calls to the Model Orchestrator and persists the resulting vectors via the Embedding Store Client. The Similarity Search component queries the Vector Store using cosine similarity, and the Ranking Engine combines those similarity scores with rule-based criteria weights to produce the final ranked list.

```mermaid
C4Component
  title Component Diagram — AI/ML Service

  Container_Boundary(aiSvc, "AI/ML Service") {
    Component(restApiLayer, "REST API Layer", "FastAPI + Pydantic", "Single entry point — validates requests, dispatches to internal components, serializes JSON responses. Endpoints: POST /rank, POST /parse, POST /search, POST /embed")
    Component(cvParser, "CV Parser", "Python + spaCy + LlamaParse", "Downloads CV binary from S3, extracts structured fields: skills, work experience, education, contact info, languages. Outputs normalized CandidateProfile object")
    Component(embeddingGen, "Embedding Generator", "Python + OpenAI text-embedding-3-small", "Converts CV text and Job Position descriptions into 1536-dimensional dense vectors for semantic comparison and storage")
    Component(rankingEngine, "Ranking Engine", "Python + scikit-learn", "Computes weighted multi-factor candidate score: semantic similarity 40%, skill match 30%, experience level 20%, education 10%. Returns ordered RankedApplication list")
    Component(simSearch, "Similarity Search", "Python + pgvector client", "Executes cosine similarity queries against the Vector Store index to retrieve top-N most relevant CV embeddings for a given job description embedding")
    Component(modelOrchestrator, "Model Orchestrator", "Python + LangChain", "Coordinates all LLM API calls: embedding requests, skill extraction, bias detection flags, and natural-language score explanation generation")
    Component(embeddingStoreClient, "Embedding Store Client", "Python", "Manages read/write of embeddings to pgvector with in-process LRU caching to reduce repeated round-trips on frequently accessed vectors")
  }

  ContainerDb(vectorStore, "Vector Store", "pgvector")
  ContainerDb(docStore, "Document Store", "MongoDB")
  ContainerDb(mq, "Message Queue", "RabbitMQ")
  ContainerDb(fileStore, "File Storage", "AWS S3")
  Container(coreSvc, "ATS Core Service", "Node.js")
  System_Ext(llmProvider, "LLM Provider (OpenAI)", "Foundation model API for text embeddings and natural language completions")

  Rel(coreSvc, restApiLayer, "Triggers ranking and parsing requests", "REST / JSON")
  Rel(mq, restApiLayer, "Delivers async screening jobs", "AMQP to internal dispatch")
  Rel(restApiLayer, cvParser, "Dispatches parse request", "function call")
  Rel(restApiLayer, rankingEngine, "Dispatches rank request", "function call")
  Rel(restApiLayer, simSearch, "Dispatches search request", "function call")
  Rel(cvParser, fileStore, "Downloads raw CV binary", "S3 API")
  Rel(cvParser, docStore, "Persists parsed CandidateProfile", "MongoDB driver")
  Rel(cvParser, embeddingGen, "Passes extracted CV text", "function call")
  Rel(embeddingGen, modelOrchestrator, "Requests vector embedding", "function call")
  Rel(modelOrchestrator, llmProvider, "LLM inference: embeddings and completions", "HTTPS / REST")
  Rel(embeddingGen, embeddingStoreClient, "Stores CV embedding vector", "function call")
  Rel(embeddingStoreClient, vectorStore, "Reads and writes embedding vectors", "SQL / pgvector")
  Rel(simSearch, embeddingStoreClient, "Reads embedding index for similarity query", "function call")
  Rel(rankingEngine, simSearch, "Retrieves similarity scores for Applications", "function call")
  Rel(rankingEngine, modelOrchestrator, "Requests skill extraction and bias check", "function call")
```
