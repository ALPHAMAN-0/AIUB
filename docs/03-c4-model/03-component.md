# C4 Level 3: Component, inside the program containers

This page zooms into the two program containers. Each program is one source file with its own `main`. The other containers have no component diagram: the Subject Notes are plain Markdown, and the Course File Store is a folder of files with no code.

## C++ Lab Programs

This diagram shows the six C++ files in `DS Lab/`, grouped by what they do. It is for developers.

```mermaid
flowchart TB
    cpp["<b>C++ Lab Programs</b><br/>[Container: C++ console programs]"]
    subgraph cppBoundary ["C++ Lab Programs [Container]"]
        sll["<b>Singly Linked List</b><br/>[Component: C++ program]<br/>Inserts at the end and displays the list"]
        dll["<b>Doubly Linked List</b><br/>[Component: C++ program]<br/>Inserts and deletes at both ends, shows forward and reverse"]
        conv["<b>Doubly to Singly Conversion</b><br/>[Component: C++ program]<br/>Clears the prev links and the tail"]
        exam["<b>Exam List and Stack</b><br/>[Component: class LabExamCSS]<br/>Inserts and deletes by position, moves even numbers to a stack"]
        ticket["<b>Visa Ticket Queue</b><br/>[Component: C++ program]<br/>Issues tokens, calls applicants to counters, prints a summary"]
        multi["<b>Multi-structure Demo</b><br/>[Component: classes for list, queue and tree]<br/>Doubly list with position delete, circular queue, binary search tree"]
    end

    cpp -->|"Contains"| cppBoundary

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class cpp c4container
    class sll,dll,conv,exam,ticket,multi c4component
    style cppBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Singly Linked List | Component | C++ `iostream` | Insert at end, display | `DS Lab/DS Lab Task 1(Single List).cpp` |
| Doubly Linked List | Component | C++ `iostream` | Insert and delete at both ends, forward and reverse display | `DS Lab/DS Lab Task 2(Dubbly List).cpp` |
| Doubly to Singly Conversion | Component | C++ `iostream` | Clears `prev` links and the tail, then displays | `DS Lab/DS Lab Task (Convert Dobbly to Single List).cpp` |
| Exam List and Stack | Component | C++ `bits/stdc++.h`, class `LabExamCSS` | Positional insert and delete, transfer of even numbers to a fixed array stack, push, pop, sum | `DS Lab/DS Lab ExamFinal.cpp` |
| Visa Ticket Queue | Component | C++ `iostream`, `string` | Issues tokens for four visa types, calls the next applicant to one of four counters, prints availability and a summary | `DS Lab/TicketManagement.cpp` |
| Multi-structure Demo | Component | C++ `bits/stdc++.h`, classes for list, circular queue and binary search tree | Doubly list with position delete, circular queue for course registration, tree with three traversals | One file in `DS Lab` (path withheld: its file name holds personal data, see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md) R-02) |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| C++ Lab Programs | each component | Contains one file per exercise | Source files |
| Visa Ticket Queue | itself | Enforces the daily limits (25 per visa type, 100 in total) | In-memory arrays |

## Java Lab Programs

This diagram shows the five Java files in `Lab Task/`. It is for developers.

```mermaid
flowchart TB
    java["<b>Java Lab Programs</b><br/>[Container: Java console programs]"]
    subgraph javaBoundary ["Java Lab Programs [Container]"]
        acct["<b>Account and Student</b><br/>[Component: Java classes]<br/>Getters, setters and showInfo"]
        book["<b>Book</b><br/>[Component: Java class]<br/>Adds and sells copies, refuses invalid amounts"]
        books["<b>StoryBook and TextBook</b><br/>[Component: Java classes]<br/>Each class has its own static discount rate, setter and getter"]
        arr["<b>Book Array</b><br/>[Component: Java class and array]<br/>Updates three books and shows them in a loop"]
    end

    java -->|"Contains"| javaBoundary

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class java c4container
    class acct,book,books,arr c4component
    style javaBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Account and Student | Component | Java classes | Store account and student data, with getters, setters and `showInfo` | `Lab Task/Lab Task 1/Account.java`, `Lab Task/Lab Task 1/Student.java` |
| Book | Component | Java class | Add and sell copies; an amount of 0 or less, or more than the stock, prints `Invalid Quantity` | `Lab Task/Lab Task 2/Start.java` |
| StoryBook and TextBook | Component | Java classes | Two separate classes, each with its own static `discountRate`; the rate is not applied to any price | `Lab Task/Lab Task 3/Start.java` |
| Book Array | Component | Java class in an array | Holds three `Book` objects, updates the first one and shows all | `Lab Task/Lab Task 4/Start.java` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Java Lab Programs | each component | Contains one file per exercise | Source files |

Lab Task 5 has a handout PDF only (`Lab Task/Lab Task 5/OOP1_CLM_LT_5.pdf`) and no component.

**Evidence:** `DS Lab/*.cpp`, `Lab Task/*/*.java`
