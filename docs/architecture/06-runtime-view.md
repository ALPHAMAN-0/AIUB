# 6. Runtime View

**Last updated:** 2026-12-05

The programs are short console programs. Each one runs in one process, from
`main` to exit. No server, job or background process exists. The scenarios below
come from the code.

## Scenario 1: issue a visa token and call an applicant

Source: `DS Lab/TicketManagement.cpp`. The program keeps all data in global arrays.
It stops only when the user types `exit`.

```mermaid
sequenceDiagram
    participant U as User
    participant M as main loop
    participant I as issueToken
    participant C as callNextCustomer

    U->>M: issue, then visa type TR
    M->>I: issueToken("TR")
    alt unknown type
        I-->>U: Invalid visa type
    else daily limit of 25 reached for the type
        I-->>U: Daily limit reached
    else total of 100 reached
        I-->>U: Daily total applicant limit reached
    else accepted
        I-->>U: Your token is TR - n
    end
    U->>M: call, then counter 1
    M->>C: callNextCustomer(0)
    alt a waiting applicant has the counter's visa type
        C-->>U: Counter 1, serve token TR - n
    else no such applicant
        C->>C: pick the longest waiting line
        C-->>U: Counter 1, serve token for that line
    end
```

If no applicant is waiting at all, the counter prints that it is idle.

## Scenario 2: insert and delete in a doubly linked list

Source: `DS Lab/DS Lab Task 2(Dubbly List).cpp`. The program runs once from top to bottom.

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

## Scenario 3: sell books from a Book object

Source: `Lab Task/Lab Task 2/Start.java`. The program does not read input.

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

- Error cases print a message and continue. No exception is thrown in the programs.
- None of the programs writes a file or reads user files. Input comes from the console only.
