# 8. Crosscutting concepts

This section lists the concepts that appear in more than one program. Only concepts the code actually has are listed.

| Concept | What the code does |
|---------|--------------------|
| **Persistence** | Not applicable: all data is kept in memory and lost when the program exits. No file or database is used. |
| **Memory management (C++)** | Nodes are created with `new`. Some functions call `delete` (for example `DeleteFromFirst` and `DeleteFromLast` in `DS Lab/DS Lab Task 2(Dubbly List).cpp`). No list class has a destructor, so the nodes still in a list are not freed when the list object ends (see [§11](11-risks-and-technical-debt.md) R-08). |
| **Data structures** | Hand-written linked lists, a binary search tree, and fixed-size arrays for stacks and queues. See [ADR-0004](../04-adr/0004-hand-written-data-structures-in-cpp.md). |
| **Input validation** | `DS Lab/TicketManagement.cpp` checks the visa type, the counter number (1 to 4) and the daily limits. The Java `Book` classes accept an amount only if it is more than 0 and not more than the stock (`Lab Task/Lab Task 2/Start.java` and `Lab Task/Lab Task 4/Start.java`). |
| **Error handling** | Errors print a message to the console and return. No exceptions are used. |
| **Logging** | Console output only (`cout` in C++, `System.out` in Java). No logging library. |
| **Authentication and authorisation** | Not applicable: no users, accounts or access control exist in the programs. The `Account` and `Student` classes store data but check no login. |
| **Configuration** | Not applicable: no configuration file and no environment variable. The ticket limits (25 per visa type, 100 in total) are constants in `DS Lab/TicketManagement.cpp`. |
| **Internationalisation** | Not applicable: all messages are in English. |
| **Concurrency** | Not applicable: each program is single-threaded. |
| **Naming** | Java classes use `PascalCase` and methods use `camelCase`. C++ file names describe the exercise. Some names contain typos from the course sources (`Dubbly`, `Dobbly`, `DeletePossition`, `InsertAtPosstion`), and one visa label reads `Government Offcials`. |
| **Privacy** | Some Java header comments and one C++ file name hold personal identifiers, and one C++ comment holds a local user path (see [§11](11-risks-and-technical-debt.md) R-02, R-04). |

**Evidence:** `DS Lab/TicketManagement.cpp`, `DS Lab/DS Lab Task 2(Dubbly List).cpp`, `Lab Task/Lab Task 2/Start.java`, `Lab Task/Lab Task 4/Start.java`, `Lab Task/Lab Task 1/Account.java`
