# LTI ATS — Agile Planning

> Author: Roselyn Piñango (RP) · Date: 2026-05-19

---

## Section I - User Stories

The three stories below cover LTI's three core differentiating capabilities. Each is written using the Mike Cohn format (As a / I want to / so that) with a single Gherkin scenario (Given / When / Then) that is independently testable.

---

### User Story US-01: AI-Powered Candidate Shortlisting

- **Summary:** Recruiter triggers AI screening to instantly receive a ranked shortlist of best-fit Candidates, eliminating hours of manual CV review.

#### Use Case:
- **As a** Recruiter managing a high-volume Job Position with pending Applications
- **I want to** trigger AI-powered screening on all unreviewed Applications for a Job Position
- **so that** I receive a ranked shortlist ordered by fit score within seconds, allowing me to focus review time on the top Candidates rather than reading every CV manually

#### Acceptance Criteria:

- **Scenario:** Recruiter triggers AI screening and receives a ranked shortlist
- **Given:** I am logged in as a Recruiter with an open Job Position that has at least 3 Applications in `NEW` status with CVs uploaded
- **and Given:** The AI/ML Service is available and a Job Position description has been saved
- **When:** I click "Screen Candidates" on the Job Position page
- **Then:** Within 60 seconds, the Application list is replaced by a ranked shortlist showing each Candidate's name, overall fit score (0–100), and a score breakdown across semantic similarity, skill match, experience level, and education — sorted from highest to lowest score

---

### User Story US-02: Real-Time Scorecard Co-Editing

- **Summary:** Hiring Manager and Recruiter fill a Scorecard simultaneously during an Interview review, reaching a shared decision in a single session without any email back-and-forth.

#### Use Case:
- **As a** Hiring Manager who has received an Interview review notification
- **I want to** fill in my Scorecard ratings and notes while the Recruiter views my input in real time
- **so that** we can align on a hiring decision in one collaborative session, cutting the feedback loop from days to minutes

#### Acceptance Criteria:

- **Scenario:** Hiring Manager's Scorecard edits are visible to the Recruiter in real time
- **Given:** An Application has been advanced to the Interview Stage, a Scorecard template is assigned to the Job Position, and both the Hiring Manager and the Recruiter have the Application open in their respective browser sessions simultaneously
- **When:** I (as Hiring Manager) update any rating field or add a note to the Scorecard
- **Then:** The Recruiter sees the updated field value on their screen within 200 milliseconds, without refreshing the page, and a presence indicator shows "Hiring Manager is editing"

---

### User Story US-03: Candidate Self-Service Interview Scheduling

- **Summary:** Recruiter sends a self-service scheduling link to a Candidate so the Interview gets booked automatically, with zero email back-and-forth after the initial trigger.

#### Use Case:
- **As a** Recruiter who has decided to move a Candidate to the Interview Stage
- **I want to** send a self-service scheduling link to the Candidate with pre-computed available slots based on interviewers' calendars
- **so that** the Interview is booked by the Candidate directly, and all attendees receive calendar invites automatically — without any manual coordination from my side

#### Acceptance Criteria:

- **Scenario:** Candidate selects a slot and the Interview is fully booked without Recruiter intervention
- **Given:** I am logged in as a Recruiter, the Application is in an Interview-eligible Stage, the interviewers' Google Calendar accounts are connected to LTI ATS (Microsoft Outlook calendar integration is a separate story), and I have specified a 5-business-day scheduling window
- **When:** I click "Schedule Interview" and confirm the interviewers and date window
- **Then:** Within 1 minute the Candidate receives a scheduling email with available slots; upon slot selection, all attendees receive a calendar invite with a video conference link, and the Application card in the Pipeline updates to show "Interview Scheduled" with the confirmed date and time

---

## Section II - Product Backlog

The backlog below consolidates the 3 user stories from Section I with 5 additional items derived from LTI's remaining main functions. Prioritization follows the MoSCoW method.

### Backlog Table

| # | Backlog Item | MoSCoW | Rationale |
|---|---|---|---|
| 1 | US-01: AI-Powered Candidate Shortlisting | Must Have | LTI's primary differentiator — without AI screening, the platform offers no advantage over incumbent ATS tools and cannot substantiate its 40%-faster-hiring claim at launch |
| 2 | US-02: Real-Time Scorecard Co-Editing | Must Have | The CRDT collaboration layer is the second core differentiator; its absence reduces LTI to a single-user tool and breaks the collaborative hiring workflow that mid-market buyers are paying for |
| 3 | Structured Scorecard Evaluation | Must Have | A prerequisite for US-02 — Scorecard templates must exist and be assignable to Job Positions before any co-editing session can occur; cannot be deferred without blocking the collaboration story |
| 4 | US-03: Candidate Self-Service Interview Scheduling | Should Have | Eliminates a high-bandwidth pain point (30–40% of recruiter time on scheduling), but can be deferred to release 2 since manual scheduling via email remains functional at launch without degrading core pipeline value |
| 5 | Offer Management | Should Have | Completing the hiring loop (from Application to signed Offer) is important for recruiter efficiency and data integrity, but Offers can be handled externally at MVP without breaking the core pipeline experience |
| 6 | Analytics & Reporting | Must Have | HR Leads and buyers require time-to-hire and Pipeline velocity dashboards from Day 1 to justify the purchase decision and measure ROI; without them LTI cannot demonstrate its 40%-faster-hiring claim with data at launch |
| 7 | Multi-Channel Notifications | Could Have | Email-only notifications are sufficient for MVP — Slack and SMS channels add delight and reduce context-switching but their absence is not a launch blocker; the notification architecture supports adding channels without a rewrite |
| 8 | No-Code Workflow Automation | Won't Have (this cycle) | High long-term value, but the automation engine depends on a stable Pipeline state machine and AI scoring layer; introducing it before those layers are proven in production creates integration risk and diverts ML/engineering capacity from the core differentiators |

### Prioritization Logic

Four items form LTI's Must Have MVP core: AI Screening proves the AI differentiation claim; Real-Time Scorecard Co-Editing proves the collaboration claim; Structured Scorecards are a hard dependency of the collaboration flow; and Analytics & Reporting are required from Day 1 because HR Leads need time-to-hire and Pipeline velocity data to justify the purchase and substantiate LTI's 40%-faster-hiring claim with evidence. Without all four, LTI cannot close a mid-market sale. Automated Interview Scheduling is Should Have because it requires reliable calendar API integrations (Google Calendar scope only — Outlook is a separate story) that introduce third-party failure modes; manual scheduling is a workable fallback at MVP without damaging recruiter trust. Offer Management is also Should Have: completing the hiring loop matters for data integrity, but Offers can be handled externally at MVP without breaking core pipeline value. Multi-Channel Notifications beyond email are a Could Have because the notification service is architecturally ready to add channels without a rewrite, making them a low-cost addition in any subsequent sprint. No-Code Workflow Automation is explicitly out of scope this cycle: it depends on the Pipeline state machine being stable in production, and the engineering capacity required would directly reduce the quality of the AI Screening and collaboration layers.

---

## Section III - Work Items

### Story Selection

**Selected story: US-01 — AI-Powered Candidate Shortlisting** is the highest-priority Must Have in the backlog and the most complex to implement, making it the highest-risk item that benefits most from decomposition before the sprint starts.

### Splitting Pattern Applied

**Pattern 1 — Workflow Steps**: the AI screening flow contains five clearly sequential, independently deliverable steps — file ingestion and parsing, embedding generation, vector storage, similarity-based ranking, and results display. Each step produces a usable outcome for the next; none requires the others to be complete to be developed and tested.

---

### Split 1 — Workflow Steps: CV Parsing & Structured Profile Extraction

**Work Item WI-01:**
- **Summary:** Parse uploaded CVs into structured Candidate profiles so that downstream ranking has clean, normalized input data

**Use Case:**
- **As a** Recruiter who has received new Applications for a Job Position
- **I want to** have each uploaded CV automatically parsed into a structured Candidate profile (skills, experience, education, contact info)
- **so that** I can see structured data for each Candidate without opening raw PDF files, and the AI ranking engine has clean input to score against

**Acceptance Criteria:**
- **Scenario:** CV is uploaded and parsed into a structured profile
- **Given:** A Candidate has submitted an Application with a PDF or DOCX CV attached, and the Application status is `NEW`
- **When:** The Application is saved to the system
- **Then:** Within 2 minutes a structured `CandidateProfile` object is persisted in the Document Store containing at minimum: extracted skills list, work experience entries (role, company, years), education level, and contact information — the Application status remains `NEW` (parsing is a transparent internal step; status transitions to `SCREENED` only after the full AI pipeline completes)

---

### Split 2 — Workflow Steps: Embedding Generation & Vector Storage

**Work Item WI-02:**
- **Summary:** Convert parsed CV text and Job Position descriptions into semantic vector embeddings so that similarity scoring is possible

**Use Case:**
- **As a** Recruiter whose Candidates' CVs have been parsed
- **I want to** have each parsed CV and the Job Position description automatically converted into vector embeddings and stored
- **so that** the system can measure the semantic closeness between a Candidate's profile and the role requirements using math, not keyword matching

**Acceptance Criteria:**
- **Scenario:** Parsed CV is embedded and stored in the Vector Store
- **Given:** A Candidate's `CandidateProfile` object exists in the Document Store (Application status is `NEW`, parsing is complete) and the Job Position has a saved description
- **When:** The embedding pipeline processes the profile
- **Then:** A 1536-dimensional embedding vector for the CV is written to the Vector Store and linked to the Application ID, and a corresponding Job Position embedding exists (or is generated on first run); both are queryable by Application ID and Job Position ID

---

### Split 3 — Workflow Steps: Similarity Search & Fit Score Calculation

**Work Item WI-03:**
- **Summary:** Compute a semantic similarity score between each Candidate's CV embedding and the Job Position embedding so that fit can be measured objectively

**Use Case:**
- **As a** Recruiter who wants to know which Candidates are most semantically aligned with a Job Position
- **I want to** have the system calculate a cosine similarity score between each Candidate's CV embedding and the Job Position embedding
- **so that** every Candidate gets a quantified semantic fit score that is comparable across Applications for the same role

**Acceptance Criteria:**
- **Scenario:** Similarity scores are computed for all Applications with embeddings
- **Given:** At least 3 Applications for a Job Position have embeddings in the Vector Store, and the Job Position embedding exists
- **When:** A similarity search is triggered for the Job Position
- **Then:** A cosine similarity score between 0.00 and 1.00 is returned for each Application, stored on the Application record as `semantic_similarity_score`, and the results are returned in under 5 seconds for up to 200 Applications

---

### Split 4 — Workflow Steps: Multi-Factor Weighted Ranking

**Work Item WI-04:**
- **Summary:** Combine similarity score, skill match, experience level, and education into a single weighted fit score so that the shortlist reflects full hiring criteria, not just keyword overlap

**Use Case:**
- **As a** Recruiter who needs to rank Candidates against the full requirements of a Job Position
- **I want to** receive a composite fit score for each Candidate that weights semantic similarity (40%), skill match (30%), experience level (20%), and education (10%)
- **so that** the ranking reflects how well a Candidate meets the entire Job Position specification, not just how similar their vocabulary is to the job description

**Acceptance Criteria:**
- **Scenario:** Weighted composite fit score is calculated and stored per Application
- **Given:** Each Application for a Job Position has a `semantic_similarity_score`, and the `CandidateProfile` contains extracted skills, total years of experience, and education level
- **When:** The ranking engine processes the Application set
- **Then:** Each Application is updated with an `ai_score` (0–100, two decimal places) computed as: `(semantic_similarity × 0.40) + (skill_match_ratio × 0.30) + (normalized_experience × 0.20) + (education_score × 0.10) × 100`; Applications are sorted descending by `ai_score` and the ranked list is returned to the caller

---

### Split 5 — Workflow Steps: Ranked Shortlist View with Score Breakdown

**Work Item WI-05:**
- **Summary:** Display the ranked Candidate shortlist with per-score-component breakdown so that the Recruiter can make advance decisions without opening individual CVs

**Use Case:**
- **As a** Recruiter who has initiated AI screening for a Job Position
- **I want to** see a ranked list of Candidates with their composite fit score and score breakdown (similarity, skills, experience, education) displayed visually
- **so that** I can immediately identify which Candidates to advance to the next Stage and understand why each was ranked where they are

**Acceptance Criteria:**
- **Scenario:** Ranked shortlist with score breakdown is rendered after screening completes
- **Given:** AI screening has been triggered and all Applications for the Job Position have `ai_score` values computed
- **When:** The screening results are returned to the Web App
- **Then:** The Candidate list for the Job Position renders as a ranked table sorted by `ai_score` descending, each row showing: Candidate name, overall score badge (0–100), and four score component bars (Similarity, Skills, Experience, Education each as a labelled percentage); the Recruiter can click any row to open the full Application without leaving the ranked view

---

### Split Validation

| Check | ✓/✗ |
|---|---|
| Each split delivers independent user value | ✓ |
| Each split can be developed independently | ✓ |
| Each split has testable acceptance criteria | ✓ |
| Each split fits within 1-5 days of effort | ✓ |
| Splits combined equal the original story | ✓ |

**Notes:**
- WI-01 through WI-04 are backend-heavy but each exposes a testable API endpoint or database state change — QA can verify independently via integration tests without a UI.
- WI-05 is the only frontend-primary ticket; it depends on WI-04's `ai_score` field being populated, so it should be sequenced last, but it can be developed in parallel using mock data fixtures.
- No split is front-end-only or back-end-only: each delivers a complete vertical slice from data processing to a verifiable output.

---

## Section IV - Estimation

T-Shirt Sizing is applied to each work item from Section III. Estimates reflect effort for a cross-functional team of 1 backend engineer + 1 ML engineer for WI-01 through WI-04, and 1 frontend engineer for WI-05.

### Work Items Estimation Table

| # | Work Item | T-Shirt Size | Rationale | Risk |
|---|---|---|---|---|
| WI-01 | CV Parsing & Structured Profile Extraction | L | Requires integrating spaCy + LlamaParse for multi-format file support (PDF, DOCX), S3 download pipeline, structured output schema definition, and error handling for corrupt or unsupported files; multiple failure modes to handle | High — LLM-based parsing accuracy varies by CV format; CV parsing quality directly impacts all downstream scoring |
| WI-02 | Embedding Generation & Vector Storage | M | OpenAI API integration via LangChain is well-understood; main effort is batch processing, retry logic on API rate limits, pgvector write schema, and embedding versioning strategy | Medium — LLM API cost at volume and rate-limit throttling require careful batching logic |
| WI-03 | Similarity Search & Fit Score Calculation | M | pgvector cosine similarity query is a standard operation; effort centers on index configuration for query performance at 200+ Applications, score normalization, and integration tests | Low — pgvector is a mature extension; cosine similarity queries have predictable performance characteristics |
| WI-04 | Multi-Factor Weighted Ranking | M | Weighted scoring formula is straightforward (scikit-learn); main complexity is normalizing heterogeneous inputs (years of experience, education tiers, skill overlap ratio) into a comparable 0–1 scale per factor | Medium — normalization heuristics for experience and education require domain calibration; weights may need tuning after first pilots |
| WI-05 | Ranked Shortlist View with Score Breakdown | L | React table with sortable columns, per-candidate score breakdown bars, async polling for in-progress screening results, skeleton loaders, and error states; design and UX decisions extend effort beyond pure coding | Medium — design complexity and real-time polling/WebSocket state management; UI states (loading, partial, complete, error) multiply test cases |

---

### Aggregate Estimate for US-01: AI-Powered Candidate Shortlisting

| Dimension | Low | Expected | High |
|---|---|---|---|
| Effort | 16 person-days | 27 person-days | 37 person-days |
| Duration | 3 weeks | 5.5 weeks | 7.5 weeks |

> Duration assumes a 2-person parallel track (ML/backend + frontend) working at 80% capacity on this story. WI-05 development can overlap with WI-02–WI-04 using mock data, reducing the critical path.

**Confidence:** Medium
**Contingency recommended:** 20–30% — CV parsing accuracy (WI-01) and multi-format file handling introduce unknowns that could expand scope; LLM API rate limits (WI-02) depend on plan tier at time of development; UX design sign-off on WI-05 score visualization may require iteration.

---

### Assumptions

1. The OpenAI `text-embedding-3-small` API is available under an agreed rate limit sufficient for batch processing at MVP volume (≤ 500 CVs/day); if a self-hosted embedding model is required, WI-02 effort increases by 1 week.
2. UI/UX design mockups for the Ranked Shortlist view (WI-05) are completed and signed off before development begins; late design changes are the most common source of L-sized frontend overruns.
3. pgvector is already provisioned in the PostgreSQL 16 instance as part of the infrastructure setup; if not, 1–2 days of DevOps effort must be added before WI-03 can start.
4. CV files are in PDF or DOCX format only at MVP; support for image-based CVs (JPG/PNG scans requiring OCR) is out of scope and would add significant effort to WI-01.
5. The `CandidateProfile` schema (skills list, experience entries, education level) is finalized before WI-01 development begins; schema changes after WI-01 is complete cascade to WI-03 and WI-04 normalization logic.

**Note:** If any assumption changes, estimates for the affected work items should be revisited before sprint commitment.

---

### Definition of Ready Check

| Work Item | Clear Title | Acceptance Criteria | Dependencies ID'd | Estimated |
|---|---|---|---|---|
| WI-01: CV Parsing & Structured Profile Extraction | ✓ | ✓ | ✓ (S3 setup, spaCy/LlamaParse libs, CandidateProfile schema) | ✓ |
| WI-02: Embedding Generation & Vector Storage | ✓ | ✓ | ✓ (WI-01 complete, OpenAI API key, pgvector provisioned) | ✓ |
| WI-03: Similarity Search & Fit Score Calculation | ✓ | ✓ | ✓ (WI-02 complete, pgvector index configured) | ✓ |
| WI-04: Multi-Factor Weighted Ranking | ✓ | ✓ | ✓ (WI-01 + WI-03 complete, normalization heuristics agreed with PM) | ✓ |
| WI-05: Ranked Shortlist View with Score Breakdown | ✓ | ✓ | ✓ (WI-04 complete or mock API available, UI designs signed off) | ✓ |
