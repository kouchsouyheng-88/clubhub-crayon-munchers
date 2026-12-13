# Stakeholder Conflicts & Resolutions · ITC Club Hub
Version 1.0 · 2026-12-13 · Lead: Ung Phearakleap (Product Owner) · Team Crayon Munchers

---

## Conflict C1 · Student Phone Number: Mandatory vs. Optional

| Item | Content |
|------|---------|
| **Positions** | *Event Organiser:* phone numbers **mandatory** at registration, to call students who are late or need urgent directions to a changed room. *Student Representative:* phone numbers **optional**, because students are uncomfortable giving personal numbers to club organisers (privacy, spam). |
| **Underlying interests** | Organisers need a reliable way to reach students with time-sensitive news. Students need protection from unwanted messages and from their number being shared. |
| **Options considered** | (a) Phone number mandatory for everyone. (b) Phone number optional, notices by email only. (c) Phone number optional; reminders by email, or by SMS only when the student has given a number and consented. |
| **Decision** | **Option (c).** A registration is accepted without a phone number. Reminders go by email, or by SMS when the student has provided a number and consented. |
| **Rationale** | A mandatory number would collect more personal data than registration needs and would not be accepted by students. Email reaches every student, and SMS is an extra channel that a student chooses, so organisers can reach students without forcing anyone to share a number. |
| **Requirements created/updated** | `UR-02` (phone optional), `FR-02` (collect name, ID, email), `FR-25` (accept a registration without a phone number), `FR-06` (reminders by email or SMS depending on contact information and consent, refines `UR-07`). |
| **Client agreement** | Agreed by: Client/Teaching Assistant, date __-__-____. |

---

## Conflict C2 · Cancellation Cutoff Window: Event Start vs. 48 Hours Before

| Item | Content |
|------|---------|
| **Positions** | *Club President:* cancellations allowed until the event starts, for maximum flexibility. *Event Organiser:* cancellations close **48 hours before**, because food, badges and hardware kits are prepared two days ahead. |
| **Underlying interests** | The Club President wants high turnout and happy attendees. The Organiser wants a predictable headcount, so materials and budget are not wasted. |
| **Options considered** | (a) Allow cancellations until the exact start time. (b) Close cancellations 48 hours before the start. (c) Close cancellations 24 hours before the start. |
| **Decision** | **Option (c):** cancellation is allowed until 24 hours before the event start, and rejected after that. |
| **Rationale** | Closing 48 hours ahead is too strict for students whose study schedules change quickly, while allowing cancellation until the start leaves seats that cannot be refilled. A 24-hour cutoff gives organisers one working day to adjust headcount and still gives students a fair window. |
| **Requirements created/updated** | `UR-08` (cancel at least 24 hours before, with a reason), `FR-07` (accept a cancellation at least 24 hours before the start), `FR-16` (reject cancellation less than 24 hours before the start). |
| **Client agreement** | Agreed by: Client/Teaching Assistant, date __-__-____. |

---

## Conflict C3 · Event Approval: Administrative Pre-Approval vs. Immediate Publishing

| Item | Content |
|------|---------|
| **Positions** | *Student Affairs Administrator:* review and approve **every event** before students can see it, for venue safety and academic policy. *Club Leaders:* **immediate, same-day publishing**, because approval takes 3 to 5 business days and ruins quick workshops and weekly study groups. |
| **Underlying interests** | The administration wants oversight, venue coordination and legal safety. Club leaders want to schedule events quickly without waiting. |
| **Options considered** | (a) Every event needs administrator approval before it is published. (b) Club leaders publish events immediately, with no per-event approval. (c) The administrator approves the club once, and approved clubs then publish events immediately. |
| **Decision** | **Option (a), on top of club approval:** a club is approved by the administrator first, its leaders create an event as a draft, and the administrator approves the event before it is published. Registration is rejected for an event that has not been approved. |
| **Rationale** | Venue safety and alignment with academic policy are the administration's responsibility, so an event cannot be visible to students before it is reviewed. Approving the club first means only vetted clubs submit events. The cost is a wait for club leaders. |
| **Requirements created/updated** | `FR-08` (leaders create an event draft), `FR-24` (administrator approves an event before publication), `FR-28` (record an event rejection), `FR-20` (publish an approved event of an approved club), `FR-09` (reject registration for an unapproved event, refines `UR-10`), `FR-17` (reject publication by an unapproved club), `FR-18`, `FR-19`, `FR-27` (club application: pending, approval, rejection with a reason), domain model club status: Pending, Approved, Rejected. |
| **Open point** | The Club Leaders' need for same-day publishing is not met. Ask the client whether a target review time for events is needed, and confirm the complete approval workflow (N-10 row in the requirements). |
| **Client agreement** | Agreed by: Client/Teaching Assistant, date __-__-____. |