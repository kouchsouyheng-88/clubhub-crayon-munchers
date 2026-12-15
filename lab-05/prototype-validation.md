# Prototype validation · ITC Club Hub

Version 1.0 · 2026-12-15 · Team Crayon Munchers

## 1. Tasks given to the users

| # | Task | Start point | Success condition |
|---|------|-------------|-------------------|
| T1 | Register for **Arduino 101** (Thu 15 Oct, 17:00, 3 places left). | Event list | The confirmation screen shows a ticket ID. |
| T2 | Try to register for **Hackathon kickoff** (Fri 16 Oct, 09:00). It is full. What can you do? | Event list | The user reaches the waiting-list screen or explains why not. |
| T3 | Cancel your **Arduino 101** registration. | Event list | The registration is marked cancelled and the seat is released. |

## 2. Think-aloud instructions

> "Please say out loud what you are looking at, what you expect to happen and what you are
> trying to do. There is no wrong answer: we are testing the prototype, not you. I will not
> help unless you are stuck for more than two minutes. You may stop at any time."

## 3. What the observer records

- Start and end time for each task, in seconds.
- Every click or tap and the screen that followed.
- Quotes in the user's own words.
- Hesitations longer than three seconds, wrong turns and requests for help.
- The final state of the prototype (confirmed, waitlisted, cancelled, abandoned).

## 4. Findings

| # | Finding | User | Severity | Affects | Action |
|---|---------|------|----------|---------|--------|
| F1 | Both users asked for the cancellation deadline before registering, and no screen showed it. | U1, U2 | Major | FR-07, FR-16, US-08, US-11 | **CR-001**: show the deadline in the event details and on the cancel screen. |
| F2 | U2 expected a full event to be blocked in the list and clicked into the detail to find the waiting list. | U2 | Minor | FR-05, US-07 | Design note for Lab-06: put "FULL · waiting list" in the list row. |
| F3 | "My registrations" was hard to find; T3 took 70 s and 61 s. | U1, U2 | Minor | US-11 | Design note for Lab-06: keep a visible "My registrations" link at the top of every screen. |
| F4 | U1 expected the ticket ID by email and looked for a "sent" confirmation. | U1 | Minor | FR-03, US-05 | Design note for Lab-06: state on the confirmation screen that the ticket was emailed. |
| F5 | U2 was unsure whether joining the waiting list reserved a seat. | U2 | Minor | FR-05, US-07, US-14 | Design note for Lab-06: show the position and say that no seat is reserved. |