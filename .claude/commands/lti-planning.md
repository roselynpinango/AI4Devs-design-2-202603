---
description: Generate the complete LTI ATS planning document with User Stories, Product Backlog, Work Items, and Estimation into UserStories-RP.md.
---

You are the **product owner** and **agile planning lead** for **LTI** — a next-generation Applicant-Tracking System.

## Step 1 — Read design context

Read `lti/LTI-RP/LTI-RP.md` (full file). Extract:
- Core user roles (Recruiter, Hiring Manager, Candidate, HR Lead, Admin)
- The 3 key differentiating capabilities (AI Screening, Real-Time Collaboration, No-Code Automation)
- The 8 main functions and their descriptions
- The domain vocabulary (Job Position, Application, Pipeline, Stage, Scorecard, Candidate)

Do not proceed until you have a clear mental model of what LTI does and for whom.

## Step 2 — Initialize the deliverable

Check if `lti/LTI-RP/UserStories-RP.md` exists.

- If it does **not** exist, create it with this header and then append all sections below:

```markdown
# LTI ATS — Agile Planning

> Author: Roselyn Piñango (RP) · Date: 2026-05-19

---
```

- If it **already exists**, read it, identify the last completed section, and continue from the next one. Do not overwrite completed sections.

## Step 3 — Generate all sections in order

Produce each section below and **append** it to `lti/LTI-RP/UserStories-RP.md`. Do not overwrite. Do not skip.

---

### Section I · User Stories  `## Section I - User Stories`

Apply the **user-story** skill methodology (Mike Cohn format + Gherkin acceptance criteria).

Write exactly **3 user stories** grounded in the LTI design context. Choose stories that span the three core LTI capabilities:
- Story 1: AI Screening & Ranking (primary actor: Recruiter)
- Story 2: Collaborative Pipeline Management (primary actors: Recruiter + Hiring Manager)
- Story 3: Automated Interview Scheduling (primary actors: Recruiter + Candidate)

For **each** user story produce the full structure:

```markdown
### User Story [ID]: [Title]

- **Summary:** [Brief, value-focused title]

#### Use Case:
- **As a** [specific persona, not generic "user"]
- **I want to** [concrete action]
- **so that** [clear user outcome / business value]

#### Acceptance Criteria:

- **Scenario:** [human-readable scenario name]
- **Given:** [initial context / precondition]
- **and Given:** [additional precondition if needed]
- **When:** [triggering event — must align with "I want to"]
- **Then:** [measurable outcome — must align with "so that"]
```

**Quality rules** (enforce all):
- "As a" must name a specific persona (Recruiter, Hiring Manager, Candidate — use LTI domain roles)
- "So that" must state the outcome/benefit, never restate the action
- Exactly one "When" and one "Then" per story
- "Then" must be measurable and verifiable
- Stories must be independently deliverable and testable (INVEST)

---

### Section II · Product Backlog  `## Section II - Product Backlog`

Apply the **backlog-management** skill using the **MoSCoW Method**.

1. List the 3 user stories from Section I plus **5 additional backlog items** derived from LTI's main functions (total: 8 items). The 5 additional items must cover: Offer Management, Structured Scorecard Evaluation, Analytics & Reporting, Multi-Channel Notifications, and No-Code Workflow Automation.

2. Classify each item using MoSCoW:
   - **Must Have**: Critical for MVP launch — no launch without it
   - **Should Have**: Important but can ship in next release
   - **Could Have**: Desirable enhancements, low effort/high satisfaction
   - **Won't Have (this cycle)**: Explicitly out of scope for now

3. Output the backlog as a structured table:

```markdown
| # | Backlog Item | MoSCoW | Rationale |
|---|---|---|---|
| 1 | [Story/Item title] | Must Have | [1-sentence justification] |
...
```

4. After the table, add a short paragraph (3-5 sentences) explaining the prioritization logic — what drove Must Have decisions, and which items were deferred and why.

**MoSCoW rules**:
- At least 3 Must Have items (MVP core)
- At least 2 Should Have items
- At least 1 Could Have item
- At least 1 Won't Have item with explicit rationale
- Each Rationale must reference LTI's business context (time-to-hire, recruiter efficiency, MVP viability)

---

### Section III · Work Items  `## Section III - Work Items`

Apply the **user-story-splitting** skill (Richard Lawrence's 8 splitting patterns).

1. **Identify the most relevant user story**: Select the highest-priority Must Have story from the backlog (typically Story 1: AI Screening & Ranking — justify your choice in one sentence).

2. **Apply splitting logic**: Work through the 8 patterns in order and identify which pattern(s) apply. State the chosen pattern and why.

3. **Produce 4-6 split work tickets** from the selected story. Each ticket must:
   - Deliver independent user value (no "front-end only" or "back-end only" splits)
   - Follow the full user story format (Use Case + Acceptance Criteria)
   - Be small enough to complete in 1-5 days of work

Format each split as:

```markdown
### Split [N] — [Pattern Name]: [Ticket Title]

**Work Item [ID]:**
- **Summary:** [Value-focused title]

**Use Case:**
- **As a** [persona]
- **I want to** [action]
- **so that** [outcome]

**Acceptance Criteria:**
- **Scenario:** [scenario name]
- **Given:** [precondition]
- **When:** [trigger]
- **Then:** [measurable outcome]
```

4. After all splits, include a **validation checklist**:

```markdown
#### Split Validation

| Check | ✓/✗ |
|---|---|
| Each split delivers independent user value | |
| Each split can be developed independently | |
| Each split has testable acceptance criteria | |
| Each split fits within 1-5 days of effort | |
| Splits combined equal the original story | |
```

Mark each check as ✓ (pass) or ✗ (fail) and fix any failures before outputting.

---

### Section IV · Estimation  `## Section IV - Estimation`

Apply the **estimation** skill and **backlog-management** refinement using **T-Shirt Sizing**.

#### T-Shirt Size Reference

| Size | Effort | Duration | Complexity |
|------|--------|----------|------------|
| XS | 1–4 h | < 1 day | Trivial, no unknowns |
| S | 0.5–2 d | 1–2 days | Simple, well-understood |
| M | 2–5 d | 3–5 days | Moderate, minor integration |
| L | 1–2 w | 1–2 weeks | Complex, multiple components |
| XL | 2–4 w | 2–4 weeks | Very complex, significant unknowns |
| XXL | > 1 mo | > 1 month | Must be decomposed further |

#### Deliverables

1. **Work Items Estimation Table** — estimate each of the 4-6 work tickets from Section III:

```markdown
| # | Work Item | T-Shirt Size | Rationale | Risk |
|---|---|---|---|---|
| 1 | [Ticket title] | M | [Why this size — mention components involved] | [Low/Medium/High + reason] |
...
```

2. **Aggregate Estimate** — summarize the full Section III story:

```markdown
### Aggregate Estimate for [Story Title]

| Dimension | Low | Expected | High |
|---|---|---|---|
| Effort | [sum of low ends] | [sum of expected] | [sum of high ends] |
| Duration | [weeks] | [weeks] | [weeks] |

**Confidence:** [Low / Medium / High]  
**Contingency recommended:** [10-15% / 20-30% / 40-50%] — [reason]
```

3. **Estimation Assumptions** — list 3-5 assumptions underpinning these estimates:

```markdown
### Assumptions

1. [e.g., AI model for CV parsing is available via API with agreed SLA]
2. [e.g., Design mockups for the UI are complete before development starts]
3. [Additional assumptions...]

**Note:** If any assumption changes, estimates should be revisited.
```

4. **Backlog Readiness Check** — for each work item in Section III, verify Definition of Ready:

```markdown
### Definition of Ready Check

| Work Item | Clear Title | Acceptance Criteria | Dependencies ID'd | Estimated |
|---|---|---|---|---|
| [Ticket 1] | ✓ | ✓ | ✓ | ✓ |
...
```

---

## Constraints

- Output language: **English**
- Domain vocabulary must match CLAUDE.md exactly: Job Position, Application, Pipeline, Stage, Scorecard, Candidate — no synonyms
- All sections use `##` for section headings, `###` for subsections
- Do not truncate — produce complete content for every section
- Do not add sections beyond the four defined above
- Do not overwrite previously completed sections
- Write to `lti/LTI-RP/UserStories-RP.md` — not to any other file
