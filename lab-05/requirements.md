# Requirements (classified) · ITC Club Hub
Version 0.1 · 2026-12-07 · Team Crayon Munchers

## User requirements
| UR | Statement | Needs | Type |
|----|-----------|-------|------|
| UR-01 | A student can see the events of all clubs. | N-01 | F |
| UR-02 | An organizer needs to collect student names, IDs, and email addresses, while phone numbers are optional. | N-02 | F |
| UR-03 | An organizer can provide a ticket ID for attendance. | N-03 | F |
| UR-04 | An organizer wants the check-in process to be fast. | N-04 | NF |
| UR-05 | A club president wants students to be able to register other students for an event. | N-05 | F |
| UR-06 | An organizer wants students to be able to join a waiting list when an event is full. | N-06 | F |
| UR-07 | An organizer wants the system to send reminders through email or phone number. | N-07 | F |
| UR-08 | An organizer wants students to cancel their registration at least 24 hours before an event and provide a reason. | N-08 | F |
| UR-09 | A club president wants club leaders to be able to create events by Week 14. | N-09 | F |
| UR-10 | A club president wants students to register for events after administrator approval. | N-10 | F |
| UR-11 | A club president wants the system interface to be either CLI or GUI. | N-11 | NF |
| UR-12 | A club president wants students to be able to register for events without an internet connection. | N-12 | F |
| UR-13 | A club president wants offline registrations to be synchronized with the system when the internet connection returns. | N-13 | F |
| UR-14 | A club president wants students to register for only one event at a time. | N-14 | F |

## System requirements
| Id | Requirement | Refines | Category |
|----|-------------|---------|----------|
| FR-01 | The system shall allow students to view events published by all approved clubs, including event names, descriptions, dates, times, and locations. | UR-01 | Functional suitability |
| FR-02 | The system shall collect each student's name, student ID, and email address, while allowing the phone number to remain optional. | UR-02 | Functional suitability |
| FR-03 | The system shall generate a unique ticket ID for each event registration and allow organizers to use it to find registrations and record attendance. | UR-03 | Functional suitability |
| FR-04 | The system shall allow a student to register another student for an event. | UR-05 | Functional suitability |
| FR-05 | The system shall check event capacity and place students on a waiting list when an event is full. | UR-06 | Functional suitability |
| FR-06 | The system shall send event reminders through email or SMS, depending on the student's available contact information and consent. | UR-07 | Functional suitability |
| FR-07 | The system shall allow students to cancel their event registration at least 24 hours before the event starts and provide a cancellation reason. | UR-08 | Functional suitability |
| FR-08 | The system shall allow authorized club leaders to create and manage events by Week 14 of the project. | UR-09 | Functional suitability |
| FR-09 | The system shall require the appropriate administrator approval before allowing students to register for the relevant events. | UR-10 | Functional suitability |
| FR-10 | The system shall support offline event registration and synchronize saved registrations when an internet connection becomes available. | UR-12, UR-13 | Functional suitability |
| FR-11 | The system shall provide the selected command-line interface (CLI) or graphical user interface (GUI). | UR-11 | Functional suitability |
| FR-12 | The system shall allow students to register for only one event at a time, according to the confirmed business rule. | UR-14 | Functional suitability |
| NFR-01 | The system shall confirm at least 95% of check-ins within 1 second and support at least 20 check-ins per minute per door. | UR-04 | Performance efficiency — Time behaviour |
| NFR-02 | The system shall maintain monthly availability of at least 99.5% and recover within 10 minutes after a scheduled server update. | UR-01 | Reliability — Availability |
| NFR-03 | A first-time student shall be able to register for an event within 3 taps and 30 seconds without assistance. | UR-01 | Usability — Learnability |
| NFR-04 | The system shall reject 100% of unauthorized attendance-change requests, leave attendance records unchanged, and log each rejected attempt within 5 seconds. | UR-03 | Security — Access control |
| NFR-05 | The system shall support Android Chrome, iPhone Safari, desktop Chrome, and desktop Edge, and pass all 12 acceptance test cases on the specified platform combinations. | UR-11 | Portability |

## Rejected or deferred needs
| Need | Reason |
|------|--------|
| N-09 — Create events by Week 14 | The Week 14 deadline is a project delivery target. The team should confirm the deadline and prioritize the feature accordingly. |
| N-10 — Registration after administrator approval | Needs clarification about whether the administrator approves clubs, events, or individual student registrations. |
| N-11 — CLI or GUI interface | The team needs to confirm which interface will be selected for implementation. |
| N-12 — Offline registration | Needs further design to determine how registrations will be stored and how event capacity will be checked without internet access. |
| N-13 — Synchronize offline registrations | Needs further design to prevent duplicate registrations and capacity conflicts during synchronization. |
| N-14 — Register for only one event at a time | Needs clarification because it may prevent students from registering for multiple different events. |