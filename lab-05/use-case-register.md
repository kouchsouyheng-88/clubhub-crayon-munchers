# UC-02 · Register for an Event

**Version:** 0.1  
**Date:** 2026-12-13  
**Primary Actor:** Student  
**Level:** User Goal

## Stakeholders and Interests

| Stakeholder | Interest |
|---|---|
| Student | Wants to register for an event and receive confirmation. |
| Club Leader | Wants students to register for club events. |
| Organiser | Wants accurate registration records for event check-in. |
| Administrator | Wants the system to follow event registration rules. |

## Precondition

1. The student can access ITC Club Hub.
2. The event has been published by an approved club.
3. The event is available for registration.

## Trigger

The student selects an event and clicks the **Register** option.

## Main Success Scenario

1. The student browses the list of published events.
2. The student selects an event to view its details.
3. The system checks whether the student is already registered for the selected event.
4. The system checks whether the event date is in the future.
5. The system checks whether the event has available seats.
6. The system displays the registration form.
7. The student enters the required information and submits the form.
8. The system saves the registration and generates a unique ticket ID.
9. The system displays a registration confirmation and the ticket ID to the student.

## Alternative Flows

**2a. Event is already full**

1. The system detects that the event has reached its capacity.
2. The system informs the student that the event is full.
3. The system offers the student an option to join the waiting list.
4. If the student accepts, the system adds the student to the waiting list.
5. The system displays the waiting-list confirmation.
6. The use case ends.

**3a. Student is already registered**

1. The system detects an existing registration for the same student and event.
2. The system displays a duplicate registration warning.
3. The system does not create another registration.
4. The original registration remains unchanged.
5. The use case ends.

**4a. Event date is in the past**

1. The system detects that the event has already taken place.
2. The system rejects the registration.
3. The system displays a message explaining that registration is not allowed for past events.
4. The use case ends.

## Postcondition

**Successful registration:**
- The student's registration is saved in the system.
- A unique ticket ID is generated.
- The student receives a registration confirmation.

**Waiting-list registration:**
- The student's waiting-list entry is saved.
- The student receives a waiting-list confirmation.

**Unsuccessful registration:**
- No new registration is created.
- Any existing registration remains unchanged.

## Mermaid Flowchart Diagram

```mermaid
flowchart TD
    A([Student selects Register]) --> B{Event in the future?}

    B -- No --> C[Reject registration]
    C --> Z([End])

    B -- Yes --> D{Student already registered?}

    D -- Yes --> E[Show duplicate warning]
    E --> Z

    D -- No --> F{Is the event full?}

    F -- Yes --> G[Offer waiting list]
    G --> H{Student accepts?}
    H -- Yes --> I[Add student to waiting list]
    I --> J[Show waiting-list confirmation]
    J --> Z
    H -- No --> Z

    F -- No --> K[Display registration form]
    K --> L[Student enters required information]
    L --> M[Save registration]
    M --> N[Generate unique ticket ID]
    N --> O[Show registration confirmation]
    O --> Z
```