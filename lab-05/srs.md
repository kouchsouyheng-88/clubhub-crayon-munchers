# ITC Club Hub · Software Requirements Specification
Structure adapted from ISO/IEC/IEEE 29148:2018

| Version | Date | Author | Change |
|---------|------|--------|--------|
| 0.1 | 2026-12-13 | YamSoksopheakna | First draft from requirements.md |

## 1 Introduction
### 1.1 Purpose
This SRS specifies release 1 of ITC Club Hub, the club and event application of the Institute of Technology of Cambodia. Readers are the development team, the testers, the client and the Student Affairs Office.

### 1.2 Scope
**In scope:** the requirements of section 3.

**Out of scope:** payments; chat; room booking.

### 1.3 Product overview
**Users:** Student, Club leader, Organiser, Administrator.

**Main functions:** see section 3.2.

**Limitations:** see section 3.7 and section 5.1.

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
- lab01/ to lab04/ (earlier labs)
- lab05/requirements.md v0.1
- ISO/IEC/IEEE 29148:2018

## 3 Specific requirements
### 3.1 External interfaces
**Command-line commands:** club register, club approve, event publish, event list, register, cancel, checkin, attendance, report.
**Files:** clubs.csv, events.csv, students.csv, registrations.csv (UTF-8).

### 3.2 Functions

### 3.3 Usability (interaction capability)

### 3.4 Performance

### 3.5 Reliability

### 3.6 Security and privacy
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
- **NFR-17** The system shall be implemented in C++20 and built with CMake. Verification: inspection
- **NFR-18** The system shall store its data in CSV or JSON files. Verification: inspection
- **NFR-19** The system shall provide a command-line interface as its user interface. Verification: inspection

## 4 Verification
| Requirement ids | Method |
|-----------------|--------|
| NFR-06 to NFR-16, NFR-20 to NFR-24 | Test |
| NFR-17 to NFR-19 | Inspection |

## 5 Appendices
### 5.1 Assumptions and dependencies
- All times use the Cambodia time zone (UTC+7).
- The graduation date of each student is available to the system (NFR-11 to NFR-14 depend on it).
- Deletion and aggregation of data (NFR-11 to NFR-16) are run by the Administrator.
- Lab-03 retention rules are valid for release 1.

### 5.2 Glossary
Domain terms are defined in section 1.4. Abbreviations and ids used in this document:

| Term | Meaning |
|------|---------|
| SRS | Software Requirements Specification |
| FR | Functional requirement (what the system does) |
| NFR | Non-functional requirement (a quality, a privacy rule or a design constraint) |
| UR | User requirement, written in plain language in requirements.md |
| N-xx | Raw need from the client interview |
| CLI | Command-line interface |
| CSV | Comma-separated values file |
| JSON | JavaScript Object Notation file |
| SMS | Short message service (text message) |
| UTC+7 | Cambodia time zone |
| ISO/IEC/IEEE 29148:2018 | The standard that the structure of this SRS follows |
| Must, Should, Could | Priority levels of the MoSCoW method, set in task 5 |