# Lab-05 · Requirement Engineering

Version 0.1 draft · 2026-12-14 · Team Crayon Munchers

## Files

| File | Content |
|------|---------|
| `README.md` | Lab inventory, source versions, proposed sprint plan, traceability gaps and change log. |
| `RAW-NEEDS.csv` | Raw needs recorded during elicitation. |
| `backlog.csv` | Proposed priorities, points, value, sprints and requirement links for all 11 stories. |
| `conflicts.md` | Decisions on optional phone numbers, cancellation and event approval. |
| `interview-notes.md` | Stakeholder interview responses. |
| `interview-script.md` | Questions used for the stakeholder interview. |
| `requirements.md` | Classified user and system requirements. |
| `srs.md` | Draft release specification and verification methods. |
| `traceability.csv` | Links from requirements to stories and future GoogleTest cases. |
| `use-case-register.md` | Registration use case with success and alternative flows. |
| `user-stories.md` | User stories, acceptance scenarios and INVEST checks. |

## Inputs reused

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

The points, value and MoSCoW categories are proposals for discussion. The whole team confirms points through planning poker. The Product Owner confirms priorities and value with the client. Issue numbers are pending the agreed Must list.

**Proposed Must share** = 24 SP / (24 Must + 9 Should + 8 Could) SP = **58.5%** (limit **60%**). The largest proposed estimate is 5 SP. Recalculate after the sessions and split any story above 8 SP.

Proposed Sprint 1 sequence is **US-08 Browse → US-05 Register → US-11 Cancel**. Browsing is the lower effort entry point. Registration comes before cancellation because cancellation needs an existing registration. Sprint 1 can use the predefined club and event data in the iteration plan. Sprint 2 publication depends on club and event approval, and the event review workflow still needs a story.

### Must and Should stories · value vs effort

The x coordinate is points divided by the largest story estimate (5 SP). The y coordinate is value divided by 5. Stories with identical coordinates share a label.

```mermaid
quadrantChart
    title Must and Should stories - value vs effort
    x-axis Low effort --> High effort
    y-axis Low value --> High value
    quadrant-1 Plan carefully
    quadrant-2 Do first
    quadrant-3 Fill in later
    quadrant-4 Defer
    US-05: [1.0, 1.0]
    US-08 and US-11: [0.6, 1.0]
    US-03 and US-09: [1.0, 0.8]
    US-02 and US-04: [0.6, 0.8]
    US-01 and US-10: [0.6, 0.6]
```

## Traceability gaps

The matrix includes all 19 NFRs defined in `srs.md`, plus the 27 FRs and five additional NFRs from `requirements.md`. The SRS functions section has no FR entries at this revision. A `gap` row is missing a story, a planned test name, or both. GoogleTest names describe future cases.

| Requirement IDs | Gap |
|-----------------|-----|
| FR-06 | No story for consent-based reminders. |
| FR-10, FR-26 | Offline registration and synchronization have no stories in the current backlog. |
| FR-12 | The one active event rule is unconfirmed and has no story or test. |
| FR-22 | No story for viewing attendance for an individual event. |
| FR-24, FR-28 | US-04 tests the publication gate. The administrator's event approval and rejection actions need a story. |
| NFR-02, NFR-03, NFR-05 | Server availability, tap count and browser compatibility need a scope decision for the CLI release. No stories or tests are linked. |
| NFR-04 | No story for rejecting and logging unauthorized attendance changes. |
| NFR-06, NFR-07, NFR-09, NFR-10, NFR-20–NFR-24 | No stories cover the full privacy, access or consent behavior required by these IDs. |
| NFR-11–NFR-16 | No stories for retention and deletion. |
| NFR-17–NFR-19 | The SRS specifies inspections for build, storage and CLI constraints. These rows lack stories and GoogleTest names. |

## Change log

| Date | Version | What changed | Who |
|------|---------|--------------|-----|
| 2026-12-14 | 0.1 draft | Aligned publication and registration with C3, added the C2 cancellation story, and drafted the backlog and traceability matrix. | Codex for Team Crayon Munchers |
