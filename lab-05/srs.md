# ITC Club Hub · Software Requirements Specification
Structure adapted from ISO/IEC/IEEE 29148:2018

| Version | Date | Author | Change |
|---------|------|--------|--------|
| 0.1 | 2026-12-13 | Team Crayon Munchers | First draft from requirements.md |
| 0.2 | 2026-12-14 | Team Crayon Munchers | Baseline after peer review |

## 1 Introduction
### 1.1 Purpose
This Software Requirements Specification (SRS) defines the requirements of release 1 of ITC Club Hub, the club and event application of the Institute of Technology of Cambodia (ITC). It is the baseline for design (Lab-06), implementation in Sprints 1 and 2, and testing. It follows the structure of ISO/IEC/IEEE 29148:2018.

Intended readers:
- **Development team:** designs and implements the system from these requirements.
- **Testers:** derive test cases and acceptance tests from the verification method of each requirement.
- **Product Owner and client:** confirm that the requirements match the needs stated in the interview.
- **Student Affairs Office and ITC Clubs Office:** check the approval workflow, the reports and the handling of personal data.

### 1.2 Scope
ITC Club Hub lets students, club leaders, organisers and administrators manage student clubs and their events: club registration and approval, event publication, registration, cancellation, waiting list, reminders, check-in at the door, attendance and monthly activity reports. Release 1 is a C++20 command-line application with CSV or JSON file storage.

**In scope:**
- Club registration and administrator approval or rejection.
- Event creation, administrator approval and publication by approved clubs.
- Browsing events, registering, cancelling and the waiting list.
- Business rules: capacity limit, no duplicate registration, no registration for past events, 24-hour cancellation deadline, publication only by approved clubs.
- Reminders, ticket IDs, check-in and attendance per event.
- Monthly attendance totals by club.
- Protection of personal data: visibility, consent and retention rules from the Lab-03 data inventory.

**Out of scope:**
- Payments, chat and room booking.
- Offline registration and its synchronization (deferred candidates FR-10 and FR-26).
- A graphical or web user interface and the implementation of a mobile application.
- Access to personal data by sponsors.

### 1.3 Product overview
**Users:**
- **Student:** browses events, registers, cancels and receives reminders.
- **Club leader:** registers the club and creates events.
- **Organiser:** checks students in at the door and sees attendance.
- **Administrator (Student Affairs Office):** approves or rejects clubs and events and reads the monthly report.

**Main functions:** club management, event management, registration and cancellation, waiting list, reminders, check-in, attendance and reporting (section 3.2).

**Personal data:** student ID, name and email (required), phone number (optional, used for SMS reminders only with consent), club membership and attendance records. Visibility, consent and retention are specified in section 3.6.

**Limitations:**
- Command-line interface only.
- Data stored in CSV or JSON files, without a database.
- Single installation, no server.
- Requirements marked deferred or unconfirmed (section 5.1) are not part of release 1 until the client confirms them.

### 1.4 Definitions
| Term | Definition |
|------|------------|
| Club | A student club registered in the system. |
| ClubStatus | Pending, Approved or Rejected. |
| Event | An activity of one Club with title, date and time, location, capacity and description. |
| Student | A person identified by student ID, name and email. |
| Registration | The link between one Student and one Event, with a RegistrationStatus. |
| RegistrationStatus | Registered, Cancelled, CheckedIn or Waitlisted. |
| Check-in | Recording the arrival of a registered Student at the door of an Event. |
| Waiting list | The ordered set of Students waiting for a place in a full Event. |
| Organiser | The user who checks in Students at the door and sees attendance. |
| Club leader | The user (usually the club president) who registers a Club and publishes its Events. |
| Administrator | The Student Affairs Office user who approves or rejects Clubs. |
| Ticket ID | A unique identifier generated for each event registration. |
| ITC Clubs Office | The office of the Institute of Technology of Cambodia responsible for managing students' personal information in ITC Club Hub. |
| Sponsor | An external organisation that supports a Club or an Event and is not a user of the system. |

## 2 References
| Reference | Content used in this SRS |
|-----------|--------------------------|
| lab01 | Problem statement, stakeholders, project scope and registration use case (UC-02) |
| lab02 | Quality attribute scenarios (performance, usability, reliability) and the architecture decision for a CLI |
| lab03 | Data inventory (fields, purpose, who may see them), privacy notice, consent rules and retention rules |
| lab04 | Process, sprint plan and implementation constraints |
| lab05/interview-script.md, interview-notes.md, raw-needs.csv | Task 1: elicitation interview and raw needs |
| lab05/requirements.md v0.3 | Task 2: classified user and system requirements |
| lab05/conflicts.md | Task 2: decisions on conflicts C1 to C3 |
| lab05/user-stories.md, use-case-register.md | Task 3: user stories, acceptance scenarios and use case UC-02 |
| ISO/IEC/IEEE 29148:2018 | Requirements engineering standard that this SRS follows |
| Case-study brief | Roles, features, business rules and domain names of ITC Club Hub |

## 3 Specific requirements
### 3.1 External interfaces
**Command-line commands:** club register, club approve, event publish, event list, register, cancel, checkin, attendance, report.
**Files:** clubs.csv, events.csv, students.csv, registrations.csv (UTF-8).

### 3.2 Functions
Priorities are TBD until the MoSCoW session of task 5. FR-11 is retired and its id is not reused.

- **FR-01** The system shall allow students to view events published by all approved clubs, including event names, descriptions, dates, times, and locations.
  Priority: TBD · Source: UR-01 · Verification: test
- **FR-02** The system shall collect each registrant's name, student ID, and email address.
  Priority: TBD · Source: UR-02 · Verification: test
- **FR-03** The system shall generate a unique ticket ID for each confirmed event registration.
  Priority: TBD · Source: UR-03 · Verification: test
- **FR-04** The system shall allow a student to register another student for an event.
  Priority: TBD · Source: UR-05 · Verification: test
- **FR-05** The system shall offer a waiting-list place when an event is full.
  Priority: TBD · Source: UR-06 · Verification: test
- **FR-06** The system shall send event reminders through email or SMS, depending on the student's available contact information and consent.
  Priority: TBD · Source: UR-07 · Verification: test
- **FR-07** The system shall accept a cancellation with a reason at least 24 hours before the event starts.
  Priority: TBD · Source: UR-08 · Verification: test
- **FR-08** The system shall let authorized club leaders create an event draft.
  Priority: TBD · Source: UR-09 · Verification: test
- **FR-09** The system shall reject registration for an event that lacks administrator approval.
  Priority: TBD · Source: UR-10, C3 · Verification: test
- **FR-10** The system shall save an offline registration request as pending.
  Priority: TBD · Source: UR-12 · Status: deferred candidate · Verification: test
- **FR-12** The system shall reject a second active-event registration for the same student.
  Priority: TBD · Source: UR-14 · Status: unconfirmed candidate · Verification: test
- **FR-13** The system shall reject a confirmed registration when the event has reached capacity.
  Priority: TBD · Source: UR-06, Lab-01 problem statement · Verification: test
- **FR-14** The system shall reject a duplicate registration for the same student and event.
  Priority: TBD · Source: Lab-01 problem statement, UC-02 · Verification: test
- **FR-15** The system shall reject registration for an event that has already started.
  Priority: TBD · Source: Lab-01 problem statement, UC-02 · Verification: test
- **FR-16** The system shall reject cancellation less than 24 hours before the event starts.
  Priority: TBD · Source: UR-08, Lab-01 problem statement · Verification: test
- **FR-17** The system shall reject publication by an unapproved club.
  Priority: TBD · Source: Lab-01 problem statement · Verification: test
- **FR-18** The system shall save a submitted club application with pending status.
  Priority: TBD · Source: Project brief, US-01 · Verification: test
- **FR-19** The system shall record an administrator's approval of a club application.
  Priority: TBD · Source: Project brief, US-02 · Verification: test
- **FR-20** The system shall publish an approved event submitted by an approved club.
  Priority: TBD · Source: Lab-01 problem statement, C3 · Verification: test
- **FR-21** The system shall record a registered student's check-in using the ticket ID.
  Priority: TBD · Source: UR-03, Lab-01 problem statement · Verification: test
- **FR-22** The system shall show attendance for an individual event.
  Priority: TBD · Source: Lab-01 problem statement · Verification: test
- **FR-23** The system shall show monthly attendance totals by club.
  Priority: TBD · Source: Lab-01 problem statement · Verification: test
- **FR-24** The system shall let an administrator approve an event before publication.
  Priority: TBD · Source: C3, interview Q9 · Verification: test
- **FR-25** The system shall accept a registration without a phone number.
  Priority: TBD · Source: UR-02, C1 · Verification: test
- **FR-26** The system shall synchronize pending offline registration requests after reconnection.
  Priority: TBD · Source: UR-13 · Status: deferred candidate · Verification: test
- **FR-27** The system shall record an administrator's rejection of a club application with a reason.
  Priority: TBD · Source: Project brief, US-02 · Verification: test
- **FR-28** The system shall record an administrator's rejection of an event.
  Priority: TBD · Source: C3 (approval before publication) · Verification: test

### 3.3 Usability (interaction capability)
- **NFR-03** A first-time student shall be able to register for an event within 3 taps and 30 seconds without assistance.
  Source: UR-01 · Status: tests deferred (conflicts with the selected CLI) · Verification: demonstration

### 3.4 Performance
- **NFR-01** The system shall confirm at least 95% of check-ins within 1 second and support at least 20 check-ins per minute per door.
  Source: UR-04 · Verification: test

### 3.5 Reliability
- **NFR-02** The system shall maintain monthly availability of at least 99.5% and recover within 10 minutes after a scheduled server update.
  Source: UR-01 · Status: tests deferred (conflicts with the selected local CLI) · Verification: analysis

### 3.6 Security and privacy
- **NFR-04** The system shall reject 100% of unauthorized attendance-change requests, leave attendance records unchanged, and log each rejected attempt within 5 seconds.
  Source: UR-03 · Verification: test
- **NFR-06** The system shall collect student ID and name only to identify the student and manage the student's account and registration.
  Source: Lab-03 (student ID, name) · Verification: test
- **NFR-07** The system shall make the email address visible only to the ITC Clubs Office and to the club leaders and organizers of the student's clubs and events.
  Source: Lab-03 (email) · Verification: test
- **NFR-08** The system shall accept a registration without a phone number.
  Source: Lab-03 (phone) · Verification: test
- **NFR-09** The system shall send optional email alerts only to students who have chosen to receive them.
  Source: Lab-03 (consent) · Verification: test
- **NFR-10** The system shall make club membership and attendance records visible only to the ITC Clubs Office and to the club leaders and organizers of the relevant club or event.
  Source: Lab-03 (club membership, attendance) · Verification: test
- **NFR-11** The system shall delete a student's student ID within 30 days after the student graduates.
  Source: Lab-03 retention (student ID) · Verification: test
- **NFR-12** The system shall delete a student's name within 30 days after the student graduates.
  Source: Lab-03 retention (name) · Verification: test
- **NFR-13** The system shall delete a student's email address within 30 days after the student graduates.
  Source: Lab-03 retention (email) · Verification: test
- **NFR-14** The system shall delete a student's phone number when the student withdraws SMS consent, or 6 months after the student graduates, whichever comes first.
  Source: Lab-03 retention (phone) · Verification: test
- **NFR-15** The system shall delete a student's club membership when the student leaves the club or the club closes.
  Source: Lab-03 retention (club membership) · Verification: test
- **NFR-16** The system shall aggregate identified attendance records into counts without personal details when they reach 12 months.
  Source: Lab-03 retention (attendance records) · Verification: test
- **NFR-20** The system shall make student ID and name visible only to the ITC Clubs Office and to the club leaders and organizers of the student's clubs and events.
  Source: Lab-03 (student ID, name) · Verification: test
- **NFR-21** The system shall use the email address only for confirmations and essential information.
  Source: Lab-03 (email) · Verification: test
- **NFR-22** The system shall send SMS reminders only to students who provided a phone number and allowed SMS alerts.
  Source: Lab-03 (phone) · Verification: test
- **NFR-23** The system shall stop sending optional alerts to a student who withdraws consent.
  Source: Lab-03 (consent) · Verification: test
- **NFR-24** The system shall not make any personal data accessible to sponsors.
  Source: Lab-03 (sponsors) · Verification: test

### 3.7 Design constraints
- **NFR-05** The system shall support Android Chrome, iPhone Safari, desktop Chrome, and desktop Edge, and pass all 12 acceptance test cases on the specified platform combinations.
  Source: UR-11 · Status: tests deferred (conflicts with the selected CLI) · Verification: test
- **NFR-17** The system shall be implemented in C++20 and built with CMake.
  Source: Brief · Verification: inspection
- **NFR-18** The system shall store its data in CSV or JSON files.
  Source: Brief · Verification: inspection
- **NFR-19** The system shall provide a command-line interface.
  Source: UR-11, Lab-02 ADR · Verification: inspection

## 4 Verification
| Requirement ids | Method | How it is verified |
|-----------------|--------|--------------------|
| FR-01 to FR-10, FR-12, FR-18 to FR-28 | Test | One scripted test per requirement, with names in traceability.csv. |
| FR-13 to FR-17 | Test | Business rules, with boundary cases: capacity N and N+1, 1 min before and after the start, 24 h 1 min and 23 h 59 min before the start. |
| NFR-01, NFR-04 | Test | Timed script of 100 check-ins; unauthorized attendance change is rejected and logged. |
| NFR-06 to NFR-16, NFR-20 to NFR-24 | Test | Visibility, consent and retention checks on the stored files, with test dates moved to trigger deletion. |
| NFR-02 | Analysis | Deferred. |
| NFR-03 | Demonstration | Deferred: 5 first-time students. |
| NFR-05 | Test | Deferred: 12 acceptance cases per platform. |
| NFR-17 to NFR-19 | Inspection | Repository and build files. |

## 5 Appendices
### 5.1 Assumptions and dependencies
- All times use the Cambodia time zone (UTC+7).
- The graduation date of each student is available to the system (NFR-11 to NFR-14 depend on it).
- Deletion and aggregation of data (NFR-11 to NFR-16) are run by the Administrator.
- Lab-03 retention rules are valid for release 1.
- Open points to confirm with the client (from requirements.md):
  - the complete approval workflow for clubs and events (FR-09, FR-19, FR-20, FR-24);
  - the one-active-event rule (FR-12);
  - offline registration and synchronization (FR-10, FR-26);
  - NFR-02, NFR-03 and NFR-05, whose tests are deferred because they conflict with the selected CLI.

### 5.2 Glossary
Domain terms are defined in section 1.4. Abbreviations and ids used in this document:

| Term | Meaning |
|------|---------|
| SRS | Software Requirements Specification |
| FR | Functional requirement (what the system does) |
| NFR | Non-functional requirement (a quality, a privacy rule or a design constraint) |
| UR | User requirement, written in plain language in requirements.md |
| N-xx | Raw need from the client interview |
| C1, C3 | Conflict decisions recorded in conflicts.md |
| CLI | Command-line interface |
| CSV | Comma-separated values file |
| JSON | JavaScript Object Notation file |
| SMS | Short message service (text message) |
| UTC+7 | Cambodia time zone |