# 8. Crosscutting Concepts

**Last updated:** 2026-12-05

| Concept | What the code does |
|---------|--------------------|
| **Persistence** | Not applicable: all data is kept in memory and lost when the program exits. No file or database is used. |
| **Memory management (C++)** | Nodes are created with `new`. Some functions call `delete` (for example `DeleteFromFirst` in `DS Lab/DS Lab Task 2(Dubbly List).cpp`). The files have no destructors that free the whole list. See [§11](11-risks-and-technical-debt.md). |
| **Data structures** | Hand-written linked lists, a binary search tree and fixed-size arrays for stacks and queues. See [ADR-0004](../adr/0004-hand-written-data-structures-in-cpp.md). |
| **Validation** | Input is checked in place. `DS Lab/TicketManagement.cpp` checks the visa type, the counter number (1 to 4) and the daily limits. The Java `Book` classes check that the amount is more than 0 and not more than the stock. |
| **Error handling** | Errors print a message to the console and return. No exceptions are used. |
| **Logging** | Console output only (`cout` and `System.out`). No log library. |
| **Authentication and authorisation** | Not applicable: no users, accounts or access control exist in the programs. The `Account` and `Student` classes store data but do not check any login. |
| **Configuration** | Not applicable: no configuration file and no environment variable. Limits such as 25 per visa type and 100 in total are constants in `DS Lab/TicketManagement.cpp`. |
| **Internationalisation** | Not applicable: all messages are in English. |
| **Concurrency** | Not applicable: each program is single-threaded. |
| **Naming** | Java classes use `PascalCase`. Methods use `camelCase`. C++ file names describe the exercise and often include the course task name. Some C++ names have typos from the source (for example `Dubbly`, `Dobbly`, `Posstion`). |
| **Privacy** | Some source comments and file names contain personal identifiers. See [§11](11-risks-and-technical-debt.md). |
