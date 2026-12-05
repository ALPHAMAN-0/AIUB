# 6. Runtime view

This section shows the three scenarios that best explain how the programs behave at run time. Each program runs in one process, from `main` to exit. No server, job or background process exists.

## Scenario 1: issue a visa token and call an applicant

Source: `DS Lab/TicketManagement.cpp`. The program keeps all data in global arrays, and it stops only when the user types `exit`. It has a daily limit of 25 tokens per visa type and 100 in total.

```mermaid
sequenceDiagram
    participant U as User
    participant M as main loop
    participant I as issueToken
    participant C as callNextCustomer

    U->>M: issue, then visa type TR
    M->>I: issueToken("TR")
    alt unknown visa type
        I-->>U: Invalid visa type!
    else daily limit of 25 reached for the type
        I-->>U: Daily limit reached for the visa
    else total of 100 reached
        I-->>U: Daily total applicant limit reached!
    else accepted
        I-->>U: Your token is: TR - n
    end
    U->>M: call, then counter 1
    M->>C: callNextCustomer(0)
    alt a waiting applicant has the counter's primary visa type
        C-->>U: Counter 1, serve the token number TR-n
    else no such applicant, but another line is waiting
        C->>C: pick the longest waiting line
        C-->>U: Counter 1, serve the token from that line
    else no applicant is waiting
        C-->>U: Counter 1 is idle
    end
```

Input checks are described in [§8](08-crosscutting-concepts.md). The counter number must be from 1 to 4; any other number prints `Invalid counter number!`.

## Scenario 2: insert and delete in a doubly linked list

Source: `DS Lab/DS Lab Task 2(Dubbly List).cpp`. The program runs once from top to bottom and prints each step.

```mermaid
sequenceDiagram
    participant P as main
    participant L as list (head and tail)

    P->>L: InsertIntoLast 10, 20, 30, 40
    P->>L: InsertIntoFirst 5, 2, 1
    P->>L: DeleteFromFirst (removes 1)
    P->>L: DeleteFromLast (removes 40)
    P->>L: ReverseDisplay (tail to head)
    L-->>P: prints the values in reverse order
```

Notable points: `DeleteFromFirst` and `DeleteFromLast` free the removed node with `delete`. An empty list prints `List is empty, nothing to delete.` and does not change.

## Scenario 3: sell books from a Book object

Source: `Lab Task/Lab Task 2/Start.java`. The program reads no input.

```mermaid
sequenceDiagram
    participant S as Start.main
    participant B as Book

    S->>B: new Book with quantity 10
    S->>B: addQuantity 5
    B-->>S: quantity 15
    S->>B: sellQuantity 3
    alt amount is more than 0 and not more than stock
        B-->>S: quantity 12
    else invalid amount
        B-->>S: prints Invalid Quantity
    end
    S->>B: showDetails
```

## Notes

- Error cases print a message and continue. No exception is thrown in any program.
- No program writes a file or reads a user file. Input comes from the console only.
- The conversion program in `DS Lab` clears the tail, so calling `ReverseDisplay` afterwards prints the empty-list message (see [§11](11-risks-and-technical-debt.md) R-13).

**Evidence:** `DS Lab/TicketManagement.cpp`, `DS Lab/DS Lab Task 2(Dubbly List).cpp`, `Lab Task/Lab Task 2/Start.java`
