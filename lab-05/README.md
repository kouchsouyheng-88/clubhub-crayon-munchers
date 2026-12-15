# Lab-05 · Requirement Engineering

Version 1.1 · 2026-12-15 · Team Crayon Munchers

## Files

| File | Content |
|------|---------|
| `README.md` | This inventory: files, reused inputs, backlog, quadrant chart, traceability gaps and change log. |
| `interview-script.md` | Goals, the five interview sections and the open questions for the 20-minute client interview. |
| `interview-notes.md` | Date, interviewer and note-taker, and the client's words per question with quantified adjectives. |
| `RAW-NEEDS.csv` | Raw needs from the interview (N-02 to N-14) with stakeholder, source question, type guess and notes. |
| `requirements.md` | User requirements UR-01 to UR-14 and the draft functional and non-functional system requirements. |
| `conflicts.md` | Decisions C1 (phone number), C2 (cancellation cutoff) and C3 (event approval). |
| `user-stories.md` | 15 user stories US-01 to US-15 with Gherkin scenarios and three INVEST checks. |
| `use-case-register.md` | UC-02 Register for an event: main flow, three alternative flows and a Mermaid flowchart. |
| `srs.md` | Software Requirements Specification: baseline v1.0, updated to v1.1 by CR-001. |
| `srs-review.md` | Review of the partner team's SRS with 13 findings and the quality checklist. |
| `backlog.csv` | All 15 stories with MoSCoW, points, value, sprint, FR ids and the GitHub issue column. |
| `traceability.csv` | One row per FR and NFR in `srs.md`, with story ids and planned GoogleTest names. |
| `prototype/index.html` | Clickable HTML prototype of the registration flow, v1.1, eight screens. |
| `prototype-validation.md` | Three tasks, think-aloud notes from two external users and the findings table. |
| `change-requests/CR-001.md` | Approved change request: show the cancellation deadline (FR-29). |

## Inputs reused

The commit is the last commit that changed the file, from
`git log -1 --format=%h -- <file>`.

| Input | File | Version, tag or commit |
|-------|------|------------------------|
| Product scope and business rules | `lab-01/problem-statement.md` | `fe103ce` (v0.1) |
| Product Owner and team roles | `lab-01/team-charter.md` | `e6a0ea5` |
| CLI scope | `lab-02/adr-001-application-type.md` | `7b23abf` |
| Quality scenarios | `lab-02/quality-scenarios.md` | `ea056c7` |
| Personal data and access rules | `lab-03/data-inventory.md` | `41dd15e` |
| Retention rules | `lab-03/retention-rules.md` | `f76bae4` |
| Sprint goals and proposed work | `lab-04/iteration-plan.md` | `c631443` |
| Cancellation boundary scenarios | `lab-04/v-model-trace.md` | `82a01c5` |
| Stakeholder decisions | `lab-05/conflicts.md` | `6297254` (v1.0) |
| Classified FRs and NFRs | `lab-05/requirements.md` | `4359eb2` (v0.3 draft) |

## Backlog

All 15 stories are estimated with planning poker (1, 2, 3, 5, 8, 13) and prioritised with the
client. The client owns MoSCoW and value; the team owns the points. No story is above 8 points;
the largest estimate is 5 points.

**Must share** = 34 SP / (34 Must + 9 Should + 15 Could) = **34 / 58 = 58.6%** (59% rounded),
within the **60%** limit. Before CR-001 the share was 32 / 56 = 57.1%. No renegotiation is
needed.

**Sprint 1** (weeks 9-10): US-08 Browse → US-05 Register → US-11 Cancel = **13 SP**. Browsing is
the low-effort entry point, and cancellation follows registration because it needs an existing
registration. The sprint starts from the predefined club and event data in the iteration plan.

**Sprint 2** (weeks 11-12): US-03 Create, US-04 Publish, US-09 Check-in, US-12 Approve/reject
event and US-13 Submit for approval = **21 SP**. This is above the ~15 SP planning target in
`lab-04/iteration-plan.md`; at sprint planning the team will split US-12 into approval and
rejection and look for a smaller check-in path. The Must scope is not reduced without the client.

Club application and review (US-01, US-02), the monthly report (US-10) and the Could stories
remain unscheduled candidates for Sprint 2 if capacity allows. The event review workflow now
has a story (US-12), which closes the gap noted in the previous draft.

## Quadrant chart

The x coordinate is points divided by the largest estimate (5 SP). The y coordinate is value
divided by 5. The chart contains the Must and Should stories only; stories with identical
coordinates share one label.

The previous chart used `[1.0, 1.0]`. Mermaid's quadrant parser rejects a decimal `1.0` as a
coordinate, so the diagram did not render. The corrected chart uses `1` for the top and right
edges, and it plots US-12 and US-13, which were missing from the backlog.

```mermaid
quadrantChart
    title Must and Should stories - value vs effort
    x-axis Low effort --> High effort
    y-axis Low value --> High value
    quadrant-1 Plan carefully
    quadrant-2 Do first
    quadrant-3 Fill in later
    quadrant-4 Defer
    US-05 + US-08: [1, 1]
    US-03 + US-09 + US-12: [1, 0.8]
    US-11: [0.6, 1]
    US-02 + US-04: [0.6, 0.8]
    US-01 + US-10 + US-13: [0.6, 0.6]
```

US-11 is the quick win in "Do first". US-05 and US-08 are high value but need the most effort,
so they are planned carefully in Sprint 1. US-01, US-10 and US-13 are low value and can wait.

## Traceability gaps

The matrix has **52 rows**: 28 FRs (FR-11 is retired and not reused) and 24 NFRs from `srs.md`.
A `gap` row lacks a story, a planned GoogleTest name, or both. CR-001 added FR-29 and closed the
FR-24/FR-28 gap with US-12 and US-15. The remaining gaps are:

| Requirement IDs | Gap |
|-----------------|-----|
| FR-06 | No story for consent-based reminders. |
| FR-10, FR-26 | Offline registration and synchronization are deferred; no stories in the backlog. |
| FR-12 | The one-active-event rule is unconfirmed and has no story or test. |
| FR-22 | No story for viewing attendance for an individual event. |
| NFR-02, NFR-03, NFR-05 | Server availability, tap count and browser compatibility need a scope decision for the CLI release; no stories or tests. |
| NFR-04 | No story for rejecting and logging unauthorized attendance changes. |
| NFR-06, NFR-07, NFR-09, NFR-10, NFR-20–NFR-24 | No stories cover the full privacy, access or consent behaviour required by these ids. |
| NFR-11–NFR-16 | No stories for retention and deletion. |
| NFR-17–NFR-19 | The SRS specifies inspections for build, storage and CLI constraints; these rows have no stories and no GoogleTest names. |

## Change log

| Date | Version | What changed | Who |
|------|---------|--------------|-----|
| 2026-12-3 | 1.0 | Task 1: Started on the interview script, raw needs, and interview notes | Kouch Souyheng |
| 2026-12-3 | 1.0 | Task 2: Requirements.md added | Yam Soksopheakna |
| 2026-12-7 | 1.0 | Task 1: Completed the interview script, raw needs, and interview notes | Kouch Souyheng |
| 2026-12-10 | 1.0 | Task 3: User Stories file added | Ou Pechly |
| 2026-12-10 | 1.0 | Task 3: Contributed to user stories | Yam Soksopheakna |
| 2026-12-10 | 1.0 | Task 3: Contributed to user stories | Kouch Souyheng |
| 2026-12-11 | 1.0 | Task 3: Completed use-case-register | Yam Soksopheakna |
| 2026-12-11 | 1.0 | Task 2: Completed conflicts.md | Ung Phearakelap |
| 2026-12-11 | 1.0 | Task 2: Contributed to user-stories | Ung Phearakelap |
| 2026-12-11 | 1.0 | Task 2: Contributed to user-stories | Buntong Anupheap |
| 2026-12-12 | 1.0 | Task 4: Srs.md completed | Ou Pechly |
| 2026-12-12 | 1.0 | Task 4: Srs-review.md completed | Kouch Souyheng |
| 2026-12-15 | 1.0 | Task 5: Completed the traceability and backlog csv | Buntong Anupheap |
| 2026-12-15 | 1.0 | Task 5: Completed the README | Ung Phearakleap |
| 2026-12-15 | 1.0 | Task 5: Completed the Challenges | Ung Phearakleap |

