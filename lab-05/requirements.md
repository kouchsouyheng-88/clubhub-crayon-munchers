# Requirements (classified) · ITC Club Hub
Version 0.3 draft · 2026-12-13 · Team Crayon Munchers

This draft adds the business rules and release features identified in the Lab-01 scope and registration use case. Priorities and deferred candidates still require Product Owner confirmation with the client.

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
| FR-02 | The system shall collect each registrant's name, student ID, and email address. | UR-02 | Functional suitability |
| FR-03 | The system shall generate a unique ticket ID for each confirmed event registration. | UR-03 | Functional suitability |
| FR-04 | The system shall allow a student to register another student for an event. | UR-05 | Functional suitability |
| FR-05 | The system shall offer a waiting-list place when an event is full. | UR-06 | Functional suitability |
| FR-06 | The system shall send event reminders through email or SMS, depending on the student's available contact information and consent. | UR-07 | Functional suitability |
| FR-07 | The system shall accept a cancellation with a reason at least 24 hours before the event starts. | UR-08 | Functional suitability |
| FR-08 | The system shall let authorized club leaders create an event draft. | UR-09 | Functional suitability |
| FR-09 | The system shall reject registration for an event that lacks administrator approval. | UR-10, C3 | Functional suitability |
| FR-10 | The system shall save an offline registration request as pending. | UR-12 | Functional suitability — deferred candidate |
| FR-12 | The system shall reject a second active-event registration for the same student. | UR-14 | Functional suitability — unconfirmed candidate |
| FR-13 | The system shall reject a confirmed registration when the event has reached capacity. | UR-06, Lab-01 problem statement | Business rule |
| FR-14 | The system shall reject a duplicate registration for the same student and event. | Lab-01 problem statement, UC-02 | Business rule |
| FR-15 | The system shall reject registration for an event that has already started. | Lab-01 problem statement, UC-02 | Business rule |
| FR-16 | The system shall reject cancellation less than 24 hours before the event starts. | UR-08, Lab-01 problem statement | Business rule |
| FR-17 | The system shall reject publication by an unapproved club. | Lab-01 problem statement | Business rule |
| FR-18 | The system shall save a submitted club application with pending status. | Project brief, US-01 | Functional suitability |
| FR-19 | The system shall record an administrator's approval of a club application. | Project brief, US-02 | Functional suitability |
| FR-20 | The system shall publish an approved event submitted by an approved club. | Lab-01 problem statement, C3 | Functional suitability |
| FR-21 | The system shall record a registered student's check-in using the ticket ID. | UR-03, Lab-01 problem statement | Functional suitability |
| FR-22 | The system shall show attendance for an individual event. | Lab-01 problem statement | Functional suitability |
| FR-23 | The system shall show monthly attendance totals by club. | Lab-01 problem statement | Functional suitability |
| FR-24 | The system shall let an administrator approve an event before publication. | C3, interview Q9 | Functional suitability |
| FR-25 | The system shall accept a registration without a phone number. | UR-02, C1 | Functional suitability |
| FR-26 | The system shall synchronize pending offline registration requests after reconnection. | UR-13 | Functional suitability — deferred candidate |
| FR-27 | The system shall record an administrator's rejection of a club application with a reason. | Project brief, US-02 | Functional suitability |
| FR-28 | The system shall record an administrator's rejection of an event. | C3 (approval before publication) | Functional suitability |
| NFR-01 | The system shall confirm at least 95% of check-ins within 1 second and support at least 20 check-ins per minute per door. | UR-04 | Performance efficiency — Time behaviour |
| NFR-02 | The system shall maintain monthly availability of at least 99.5% and recover within 10 minutes after a scheduled server update. | UR-01 | Reliability — Availability |
| NFR-03 | A first-time student shall be able to register for an event within 3 taps and 30 seconds without assistance. | UR-01 | Usability — Learnability |
| NFR-04 | The system shall reject 100% of unauthorized attendance-change requests, leave attendance records unchanged, and log each rejected attempt within 5 seconds. | UR-03 | Security — Access control |
| NFR-05 | The system shall support Android Chrome, iPhone Safari, desktop Chrome, and desktop Edge, and pass all 12 acceptance test cases on the specified platform combinations. | UR-11 | Portability |
| NFR-19 | The system shall provide a command-line interface. | UR-11, Lab-02 ADR | Design constraint |

## Scope decisions and open candidates
| Need | Treatment in this draft |
|------|-------------------------|
| N-09 — Create events by Week 14 | Keep event creation as FR-08. Week 14 is a project deadline, not an FR. |
| N-10 — Registration after administrator approval | C3 records event approval before publication. FR-09, FR-20 and FR-24 use event approval; FR-19 separately covers club approval. Confirm the complete workflow with the client. |
| N-11 — CLI or GUI interface | Lab-02 selects a CLI. The former FR-11 is retired as a duplicate; NFR-19 records the design constraint. The ID is not reused. |
| N-12 and N-13 — Offline registration and synchronization | FR-10 and FR-26 are deferred candidates because capacity and duplicate handling on reconnection remain unresolved. |
| N-14 — One active event at a time | FR-12 is an unconfirmed candidate. Do not enforce it until the client confirms the rule. |
| NFR-02, NFR-03 and NFR-05 | Server availability, three-tap use and browser compatibility conflict with the selected local CLI. Keep them visible for traceability, but defer their tests until the client revises the interface scope. |
