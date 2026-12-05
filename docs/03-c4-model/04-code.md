# C4 Level 4: Code, the visa ticket data model

This page shows the only data model in the repository that has clear entities: the two structs of the visa ticket program. The linked-list and tree classes are generic pointer code, and the Java classes are small exercises, so they are not drawn here. The diagram is for developers.

```mermaid
classDiagram
    class Applicant {
        +string visaType
        +int tokenNumber
        +bool served
    }
    class Counter {
        +string primaryVisaType
        +int applicantsServed[4]
    }
    Counter "1" --> "*" Applicant : serves by visa type
```

## Elements

| Element | Type | Fields | Source path |
|---------|------|--------|-------------|
| Applicant | struct | `visaType`, `tokenNumber`, `served` | `DS Lab/TicketManagement.cpp` |
| Counter | struct | `primaryVisaType`, `applicantsServed[4]` (one count per visa type, in the order TR, MED, BS, GO) | `DS Lab/TicketManagement.cpp` |

The program also keeps global counts: `applicantCount`, `tokenCounter` and `visaCounts[4]`. The arrays hold at most 100 applicants.

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Counter | Applicant | Serves the waiting applicant whose visa type matches the counter's primary type, or the longest waiting line if none | In-memory function calls |

**Evidence:** `DS Lab/TicketManagement.cpp`
