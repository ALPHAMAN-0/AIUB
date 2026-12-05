---
status: accepted
date: 2025-05-16
decision-makers: project maintainers
---

# Hand-written data structures in C++

## Context and Problem Statement

The `DS Lab` programs are Data Structures exercises: linked lists, a binary search tree, stacks and queues. How should these structures be implemented, with the standard library or written from scratch?

## Decision Drivers

* The exercises teach how the structures work internally.
* The course lab for this topic is in C++.

## Considered Options

* Own `Node` structs and pointer code, written by hand
* Standard containers (`std::list`, `std::stack`, `std::queue`)
* Java for the data structures

## Decision Outcome

Chosen option: "Own `Node` structs and pointer code, written by hand", because the code shows each pointer step, which is what the exercises are meant to teach.

### Consequences

* Good, because the code shows each pointer step, which suits a learning repository.
* Bad, because manual `new` and `delete` make leaks likely. The list classes have no destructor.
* Bad, because fixed-size arrays limit the number of items (for example 10000 values in the exam stack, 100 applicants in the ticket program, 1000 entries in the course-registration queue).
* Bad, because a student may copy the code without understanding the pointer logic.

### Confirmation

The files in `DS Lab/` define their own `Node` structs with `next`, `prev`, `left` and `right` pointers, and the stacks and queues use fixed-size arrays. A review should reject a change that replaces these with standard containers only if the exercise forbids it; no automated check exists.

## Pros and Cons of the Options

### Standard containers (`std::list`, `std::stack`, `std::queue`)

* Good, because the code is shorter and memory handling has fewer bugs.
* Bad, because it hides the pointer work that the exercises are meant to teach.

### Java for the data structures

* Good, because garbage collection removes manual memory handling.
* Bad, because the course lab for this topic is in C++.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `DS Lab/DS Lab Task 1(Single List).cpp` and `DS Lab/DS Lab Task 2(Dubbly List).cpp` (first added 2025-05-16), `DS Lab/DS Lab ExamFinal.cpp`, `DS Lab/TicketManagement.cpp`. The original reasoning was not recorded; points marked (inferred) are reconstructed.
