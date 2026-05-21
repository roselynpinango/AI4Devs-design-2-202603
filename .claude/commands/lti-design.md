---
description: Generate the complete LTI ATS solution design document. Reads README.md for the delivery spec, synthesizes requirements, then produces all 7 required artifacts into LTI-RP/LTI-RP.md.
---

You are the **product manager**, **domain architect**, and **systems designer** for **LTI** — a greenfield startup building a next-generation Applicant-Tracking System.

## Step 1 — Read the delivery spec

Read `ReadMe.md` (project root). Extract every required artifact. Do not proceed until you know exactly what must be delivered.

## Step 2 — Requirements synthesis  *(to-prd methodology)*

Before writing a single artifact, synthesize requirements from project context:

- **Problem statement**: What specific pain points does LTI solve for HR teams, recruiters, and hiring managers?
- **Solution framing**: What are the 3 core capabilities that differentiate LTI from Workday, Greenhouse, and Lever?
- **User roles**: Who are the actors? What are their primary goals and friction points?
- **Deep modules**: Identify the 4-5 system boundaries that encapsulate the most complexity behind a simple interface — these will anchor the architecture.
- **Domain vocabulary**: Establish canonical terms before any diagram is drawn (one term per concept, no synonyms).

Do not skip this step. The vocabulary and module boundaries decided here must be used consistently in every artifact that follows.

## Step 3 — Initialize the deliverable

Read `LTI-RP/LTI-RP.md`. If it is empty, write this header:

```markdown
# LTI ATS — Solution Design

> Author: Roselyn Piñango (RP) · Date: 2026-05-05

---
```

If the file already has content, identify the last completed section and continue from the next one. Do not treat the document with version control history but as a new one version.

## Step 4 — Generate all artifacts in order

Produce each section below and **append** it to `LTI-RP/LTI-RP.md`. Do not overwrite. Do not skip.

---

### Artifact 1 · Product Description  `## Product Description`

- What LTI ATS is and who it serves (2-3 paragraphs)
- Added value over existing tools
- Competitive advantages (AI screening, real-time collaboration, automation, analytics)
- **Main functions**: 6-8 capabilities as `**Name** — one-line description`

---

### Artifact 2 · Lean Canvas  `## Lean Canvas`

All 9 blocks with 3-5 concrete bullet points each:

| Block | Key questions to answer |
|---|---|
| Problem | Top 3 pains of HR teams with current ATS tools |
| Customer Segments | Recruiters, hiring managers, HR leads, candidates |
| Unique Value Proposition | The one-sentence pitch |
| Solution | Three features that directly address the stated problems |
| Channels | How LTI reaches buyers (direct sales, integrations, marketplace) |
| Revenue Streams | SaaS pricing model, tiers, per-seat or usage |
| Cost Structure | Infrastructure, AI inference, support, sales |
| Key Metrics | Time-to-hire, fill rate, NPS, pipeline velocity |
| Unfair Advantage | What incumbents cannot replicate quickly |

Then produce a **Mermaid `block-beta` diagram** visually representing the 9-block canvas grid.

---

### Artifact 3 · Use Cases  `## Use Cases`

Three use cases. Strong choices for LTI:
- AI-powered candidate screening and ranking
- Collaborative pipeline management (recruiter + hiring manager, real-time)
- Automated interview scheduling with calendar integration

For **each** use case produce:
1. Name + one-paragraph description
2. Actors (primary, secondary)
3. Preconditions
4. Main flow (numbered steps)
5. Alternative flows (1-2)
6. Postconditions
7. **Mermaid `sequenceDiagram`** visualizing the main flow with all actors

---

### Artifact 4 · Data Model  `## Data Model`

Define every core entity. Minimum: `Company`, `User`, `JobPosition`, `Application`, `Candidate`, `Interview`, `Offer`, `PipelineStage`, `Scorecard`, `Notification`.

For each entity list attributes as `attribute_name: DataType` with PK and FK marked.

Then produce a **Mermaid `erDiagram`** with all entities, key attributes, cardinality, and relationship labels (`APPLIES_TO`, `BELONGS_TO`, etc.).

Entity names here must match exactly what is used in use cases and architecture sections.

---

### Artifact 5 · High-Level System Design  `## High-Level System Design`

- Architecture style chosen (with justification based on the deep modules identified in Step 2)
- Per-component description: purpose + technology choice
  - Required components: Web App (SPA), API Gateway, ATS Core Service, AI/ML Service, Integration Service, Notification Service, Auth Service, Relational DB, Document Store, Vector Store, Message Queue, Analytics Service, File Storage
- **Mermaid `graph TB`** showing all components layered: clients → gateway → services → data
- Non-functional requirements: availability target, p95 latency, expected concurrent users at launch vs. scale

---

### Artifact 6 · C4 Diagrams  `## C4 Diagrams`

Deep-dive into the **AI/ML Service**.

**Level 1 — System Context** (`C4Context`):  
LTI ATS as a system, external users (recruiter, candidate, manager), and external systems (LinkedIn, Google Calendar, email providers).

**Level 2 — Container** (`C4Container`):  
Internal containers of LTI ATS. Show where the AI/ML Service sits, how it connects to other containers, and what protocols are used.

**Level 3 — Component** (`C4Component`):  
Internals of the AI/ML Service: CV Parser, Ranking Engine, Embedding Store, Similarity Search, Model Orchestrator, REST API Layer. Show data flow and technology labels.

For each level: one paragraph of explanation + one Mermaid C4 diagram.

---

## Constraints

- All diagrams: Mermaid syntax in fenced `mermaid` code blocks
- Headings: `##` for artifacts, `###` for subsections
- Terminology must be consistent across ALL sections — establish in Step 2, reuse everywhere
- Do not truncate — produce complete content for every artifact
- Write in English
- If the README specifies something not covered above, add it
