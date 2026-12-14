# ITC Club Hub – User Stories

## 1. User Stories

### US-01 – Submit a Club Application

**As a** Club Leader,  
**I want** to submit a club application,  
**so that** my club can be registered in ITC Club Hub.

- **Priority:** Should
- **Source:** Project Brief
- **Size:** 3

**Scenario 1: Submit a complete application**

```gherkin
Given I am a Club Leader,  
When I submit an application with all required information,  
Then the system saves the application with a pending status.
```

**Scenario 2: Submit an incomplete application**

```gherkin
Given I am a Club Leader,  
When I submit an application with missing required information,  
Then the system rejects the submission and identifies the missing information.
```

### US-02 – Review Club Applications

**As an** Administrator,  
**I want** to approve or reject club applications,  
**so that** only approved clubs can publish events.

- **Priority:** Should
- **Source:** Project Brief
- **Size:** 3

**Scenario 1: Approve a club application**

```gherkin
Given a club application is pending,  
When I approve the application,  
Then the system changes its status to approved.
```

**Scenario 2: Reject a club application**

```gherkin
Given a club application is pending,  
When I reject the application and provide a reason,  
Then the system changes its status to rejected and records the reason.
```

### US-03 – Create an Event

**As a** Club Leader,  
**I want** to create an event,  
**so that** students can learn about activities organized by my club.

- **Priority:** Must
- **Source:** FR-08
- **Size:** 5

**Scenario 1: Create an event with valid information**

```gherkin
Given I belong to an approved club,  
When I enter the event name, description, date, time, location, and capacity,  
Then the system saves the event as a draft.
```

**Scenario 2: Create an event with invalid information**

```gherkin
Given I am creating an event,  
When I enter missing or invalid required information,  
Then the system does not save the event and identifies the invalid fields.
```

### US-04 – Publish an Event

**As a** Club Leader,  
**I want** to publish an event created by my club,  
**so that** students can view and register for it.

- **Priority:** Must
- **Source:** FR-17, FR-20, C3
- **Size:** 3

**Scenario 1: Publish an approved event from an approved club**

```gherkin
Given my club is approved and an administrator has approved its event
When I publish the event
Then the event becomes visible to students
```

**Scenario 2: Attempt to publish an event from an unapproved club**

```gherkin
Given my club has not been approved
When I attempt to publish an event
Then the event stays unpublished and I see that club approval is required
```

**Scenario 3: Attempt to publish an event awaiting approval**

```gherkin
Given my club is approved and its event is awaiting administrator approval
When I attempt to publish the event
Then the event stays unpublished and I see that event approval is required
```

### US-05 – Register for an Event

**As a** student,  
**I want** to register for an event,  
**so that** I can have a seat.

- **Priority:** Must
- **Source:** FR-02, FR-03, FR-09, FR-14, FR-15, FR-25, C1, C3
- **Size:** 5

**Scenario 1: Successful registration**

```gherkin
  Given a published, approved future event has 1 free place
  When I register with my name, student ID and email, without a phone number
  Then my registration is "Confirmed"
  And I receive a unique ticket ID
  ```

**Scenario 2: Past event**

```gherkin
  Given the event has already started
  When I try to register
  Then I see "Event has already started"
  ```

**Scenario 3: Already registered**

```gherkin
  Given I have a "Confirmed" registration for the event
  When I register again
  Then I see "Already registered"
  ```

**Scenario 4: Reject registration before event approval**

```gherkin
Given a future event has a free place and is awaiting administrator approval
When I attempt to register for that event
Then the system rejects the request because the event is unapproved
And no registration or ticket ID is created
```

### US-06 - Register for another student

**As a** student,  
**I want** to register for another student,  
**so that** my friend can join the event too.

- **Priority:** Could
- **Source:** FR-04, UR-05
- **Size:** 3

Scenario: Register a friend

```gherkin
  Given an event has a free place
  When I enter my friend's name, student ID and email
  Then a "Confirmed" registration is created for my friend
  ```

Scenario: Friend already registered

```gherkin
  Given my friend is already registered
  When I register my friend again
  Then I see "Already registered"
  ```

### US-07 – Join waiting list

**As a** student,  
**I want** to join waiting list,  
**so that** I can get a seat when someone cancel.

- **Priority:** Could
- **Source:** FR-05, FR-13, UR-06
- **Size:** 5

Scenario: Event is full

```gherkin
  Given an event with capacity 50 has 50 confirmed registrations
  When I register
  Then my status is "Waiting"
  And the confirmed count stays 50
  ```

Scenario: Already waiting

```gherkin
  Given I am on the waiting list
  When I register again
  Then I see "Already on the waiting list"  
  ```

### US-08 – Browse Published Events

**As a** Student, **I want** to browse published events from approved clubs **so that** I can decide which events to attend.

- **Priority:** Must
- **Source:** FR-01, UC-02
- **Size:** 3

**Scenario 1: Browse events from different clubs**

```gherkin
Given two approved clubs have each published an event
When I list events
Then I see both events with their names, descriptions, dates, times and locations
```

**Scenario 2: Exclude drafts**

```gherkin
Given an approved club has one published event and one event draft
When I list events
Then I see the published event
And the draft is absent from the list
```

### US-09 – Check In a Student by Ticket ID

**As an** Organiser, **I want** to check in a student using their ticket ID **so that** I can record their arrival at the event.

- **Priority:** Must
- **Source:** FR-03, FR-21
- **Size:** 5

**Scenario 1: Record an arrival**

```gherkin
Given a student has a confirmed registration and an unused ticket for this event
When I enter that ticket ID for check-in
Then the student's registration is marked CheckedIn
And the event attendance count increases by one
```

**Scenario 2: Reject a ticket that has already been used**

```gherkin
Given a student has already checked in to this event
When I enter the same ticket ID again
Then the system tells me the student is already checked in
And the event attendance count stays the same
```

### US-10 – View Monthly Attendance Totals by Club

**As an** Administrator, **I want** to view monthly attendance totals by club **so that** I can report participation across clubs.

- **Priority:** Should
- **Source:** FR-23, Lab-04 iteration plan
- **Size:** 3

**Scenario 1: Group attendance by club and month**

```gherkin
Given one club recorded 8 check-ins in December and 3 in November
And another club recorded 5 check-ins in December
When I request the December report
Then the report shows a total of 8 for the first club and 5 for the second club
```

**Scenario 2: Count only recorded attendance**

```gherkin
Given a club's December event has 4 checked-in registrations and 2 confirmed registrations without check-in
When I request the December report
Then the event contributes 4 to that club's attendance total
```

### US-11 – Cancel a Registration

**As a** Student, **I want** to cancel my registration with a reason before the cutoff **so that** another student can use my seat.

- **Priority:** Must
- **Source:** FR-07, FR-16, C2, Lab-04 V-model trace
- **Size:** 3

**Scenario 1: Cancel at the 24-hour cutoff**

```gherkin
Given I have a confirmed registration and the event starts in exactly 24 hours
When I submit a cancellation with a reason
Then the registration is marked Cancelled
And one seat becomes available
```

**Scenario 2: Reject a cancellation after the cutoff**

```gherkin
Given I have a confirmed registration and the event starts in 23 hours and 59 minutes
When I submit a cancellation with a reason
Then the system tells me the cancellation deadline has passed
And my registration and the available seat count stay the same
```

### US-12 – Approve or Reject an Event

**As an** Administrator,  
**I want** to approve or reject events submitted by clubs,  
**so that** only reviewed events can be published and opened for registration.

- **Priority:** Must
- **Source:** conflicts.md (club and event approval), US-04
- **Size:** 5

**Scenario 1: Approve an event**

```gherkin
Given an event from an approved club is awaiting administrator approval
When I approve the event
Then the system changes its status to approved
And the Club Leader can publish it
```

**Scenario 2: Reject an event**

```gherkin
Given an event from an approved club is awaiting administrator approval
When I reject the event and provide a reason
Then the system changes its status to rejected and records the reason
And the event stays unpublished
```

**Scenario 3: Reject an event without a reason**

```gherkin
Given an event is awaiting administrator approval
When I reject the event without providing a reason
Then the system keeps the event awaiting approval
And I see that a reason is required
```

### US-13 – Submit an Event for Approval

**As a** Club Leader,  
**I want** to submit a draft event for administrator approval,  
**so that** it can be reviewed and then published.

- **Priority:** Must
- **Source:** US-03, US-04
- **Size:** 3

**Scenario 1: Submit a draft event**

```gherkin
Given my club is approved and I have a draft event
When I submit the event for approval
Then the system changes its status to awaiting approval
And the event stays hidden from students
```

**Scenario 2: Submit an event that was already submitted**

```gherkin
Given my event is already awaiting administrator approval
When I submit it for approval again
Then the system tells me the event is already awaiting approval
And no second review request is created
```

### US-14 – Receive a Seat from the Waiting List

**As a** Student on the waiting list,  
**I want** to be confirmed automatically when a seat becomes available,  
**so that** I can attend a full event without checking for free places myself.

- **Priority:** Could
- **Source:** US-07, US-11
- **Size:** 5

**Scenario 1: Promote the first waiting student**

```gherkin
Given an event with capacity 50 has 50 confirmed registrations
And two students are waiting, one who joined before the other
When a confirmed student cancels
Then the student who joined the waiting list first becomes "Confirmed" and receives a unique ticket ID
And the other student stays "Waiting"
And the confirmed count is 50
```

**Scenario 2: Nobody is waiting**

```gherkin
Given an event with capacity 50 has 50 confirmed registrations and an empty waiting list
When a confirmed student cancels
Then the confirmed count becomes 49
And one seat becomes available
```

### US-15 – View the Approval Status of My Event

**As a** Club Leader,  
**I want** to see whether my event is awaiting approval, approved or rejected, and why,  
**so that** I know whether I can publish it or need to change it.

- **Priority:** Could
- **Source:** US-12, US-13, conflicts.md (club and event approval)
- **Size:** 2

**Scenario 1: See an event awaiting approval**

```gherkin
Given I have submitted an event for approval and no decision has been made
When I open the event
Then I see the status "Awaiting approval"
```

**Scenario 2: See an approved event**

```gherkin
Given an administrator has approved my club's event
When I open the event
Then I see the status "Approved"
```

**Scenario 3: See a rejected event with the reason**

```gherkin
Given an administrator has rejected my club's event and gave a reason
When I open the event
Then I see the status "Rejected"
And I see the reason the administrator gave
```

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