# LTI ATS

LTI is a greenfield startup building a next-generation **Applicant-Tracking System**. This repository covers the initial **solution design phase** — from product discovery through delivery-ready architecture documentation.

## Deliverable

All design artifacts go into one file: [`LTI-RP/LTI-RP.md`](LTI-RP/LTI-RP.md)  
Decisions and prompt reasoning log: [`LTI-RP/prompts.md`](LTI-RP/prompts.md)

## Workflow

### 1 · Explore (optional, interactive)

Use the installed community skills to stress-test and structure product thinking before generating:

| Skill | What it does |
|---|---|
| `/grill-me` | Interviews you about LTI design decisions one question at a time |
| `/to-prd` | Synthesizes the current conversation into a structured PRD |

These are interactive — run them in conversation before triggering generation.

### 2 · Generate

```
/lti-design
```

One command. Reads `ReadMe.md`, synthesizes requirements, establishes domain vocabulary, then generates all required design artifacts in order into `LTI-RP/LTI-RP.md`. Resumes from the last completed section if the file already has content.

## Domain Vocabulary

Canonical terms — use these consistently across all artifacts:

| Term | Definition |
|---|---|
| **Job Position** | An open role (requisition) posted by a company |
| **Application** | A candidate's submission for a specific Job Position |
| **Pipeline** | Ordered sequence of Stages an Application moves through |
| **Stage** | One step in the Pipeline (e.g. Screening, Interview, Offer) |
| **Scorecard** | Structured evaluation filled per Interview session |
| **Candidate** | A person who has submitted at least one Application |

Avoid synonyms: do not use *requisition* alongside *Job Position*, or *applicant* alongside *Candidate*.

## Diagram Standards

| Artifact | Mermaid type |
|---|---|
| Lean Canvas | `block-beta` |
| Use case flows | `sequenceDiagram` |
| Data model | `erDiagram` |
| Architecture | `graph TB` |
| C4 diagrams | `C4Context` · `C4Container` · `C4Component` |
