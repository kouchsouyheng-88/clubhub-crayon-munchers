# ITC Club Hub – User Stories

## 1. User Stories

### US-01 – Submit a Club Application

**As a** Club Leader,  
**I want** to submit a club application,  
**so that** my club can be registered in ITC Club Hub.

- **Priority:** TBD
- **Source:** Project Brief
- **Size:** TBD

**Scenario 1: Submit a complete application**

Given I am a Club Leader,  
When I submit an application with all required information,  
Then the system saves the application with a pending status.

**Scenario 2: Submit an incomplete application**

Given I am a Club Leader,  
When I submit an application with missing required information,  
Then the system rejects the submission and identifies the missing information.

### US-02 – Review Club Applications

**As an** Administrator,  
**I want** to approve or reject club applications,  
**so that** only approved clubs can publish events.

- **Priority:** TBD
- **Source:** Project Brief
- **Size:** TBD

**Scenario 1: Approve a club application**

Given a club application is pending,  
When I approve the application,  
Then the system changes its status to approved.

**Scenario 2: Reject a club application**

Given a club application is pending,  
When I reject the application and provide a reason,  
Then the system changes its status to rejected and records the reason.

### US-03 – Create an Event

**As a** Club Leader,  
**I want** to create an event,  
**so that** students can learn about activities organized by my club.

- **Priority:** TBD
- **Source:** FR-08
- **Size:** TBD

**Scenario 1: Create an event with valid information**

Given I belong to an approved club,  
When I enter the event name, description, date, time, location, and capacity,  
Then the system saves the event as a draft.

**Scenario 2: Create an event with invalid information**

Given I am creating an event,  
When I enter missing or invalid required information,  
Then the system does not save the event and identifies the invalid fields.

### US-04 – Publish an Event

**As a** Club Leader,  
**I want** to publish an event created by my club,  
**so that** students can view and register for it.

- **Priority:** TBD
- **Source:** FR-08, Project Brief
- **Size:** TBD

**Scenario 1: Publish an event from an approved club**

Given my club is approved and the event information is valid,  
When I publish the event,  
Then the event becomes visible to students.

**Scenario 2: Attempt to publish an event from an unapproved club**

Given my club has not been approved,  
When I attempt to publish an event,  
Then the system prevents publication and displays an approval message.

### US-05 – Register for an Event

**As a** student,  
**I want** to register for an event,  
**so that** I can have a seat.

Scenario: Successful registration
  Given a future event has 1 free place
  When I register with my name, student ID and email, without a phone number
  Then my registration is "Confirmed"
  And I receive a unique ticket ID

Scenario: Past event
  Given the event has already started
  When I try to register
  Then I see "Event has already started"

Scenario: Already registered
  Given I have a "Confirmed" registration for the event
  When I register again
  Then I see "Already registered"

### US-06 - Register for another student

**As a** student,  
**I want** to register for another student,  
**so that** my friend can join the event too.

Scenario: Register a friend
  Given an event has a free place
  When I enter my friend's name, student ID and email
  Then a "Confirmed" registration is created for my friend

Scenario: Friend already registered
  Given my friend is already registered
  When I register my friend again
  Then I see "Already registered"

### US-07 – Join waiting list

**As a** student,  
**I want** to join waiting list,  
**so that** I can get a seat when someone cancel.
Scenario: Event is full
  Given an event with capacity 50 has 50 confirmed registrations
  When I register
  Then my status is "Waiting"
  And the confirmed count stays 50

Scenario: Already waiting
  Given I am on the waiting list
  When I register again
  Then I see "Already on the waiting list"  

## 2. INVEST Check

The following three user stories are evaluated using the six INVEST criteria.

### 2.1 INVEST Check – US-01: Submit a Club Application

| INVEST Criteria | Explanation |
|---|---|
| **I – Independent** | This story can be developed separately from the event creation and publishing features. |
| **N – Negotiable** | The application fields and submission process can be discussed and adjusted with the Product Owner. |
| **V – Valuable** | Club Leaders can register their clubs through the system. |
| **E – Estimable** | The team can estimate the work required to create and submit a club application. |
| **S – Small** | This story focuses only on submitting a club application. |
| **T – Testable** | The team can test successful submission and rejection of incomplete applications. |

### 2.2 INVEST Check – US-02: Review Club Applications

| INVEST Criteria | Explanation |
|---|---|
| **I – Independent** | This story focuses on reviewing applications and can be developed separately from event management. |
| **N – Negotiable** | The approval and rejection process can be discussed with the Product Owner. |
| **V – Valuable** | Administrators can control which clubs are allowed to publish events. |
| **E – Estimable** | The team can estimate the work required to review and update application statuses. |
| **S – Small** | This story focuses only on approving or rejecting club applications. |
| **T – Testable** | The team can test both approval and rejection of pending applications. |

### 2.3 INVEST Check – US-03: Create an Event

| INVEST Criteria | Explanation |
|---|---|
| **I – Independent** | This story can be developed separately from the event publishing feature. |
| **N – Negotiable** | Event information fields can be discussed and adjusted with the Product Owner. |
| **V – Valuable** | Club Leaders can create events for students to attend. |
| **E – Estimable** | The team can estimate the work required to enter and validate event information. |
| **S – Small** | This story focuses on creating and saving an event as a draft. |
| **T – Testable** | The team can test event creation with valid and invalid information. |