# ADR-0004: Hand-written data structures in C++

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is
unknown.

## Context
The `DS Lab` programs are Data Structures exercises. Each linked list, queue, stack and tree
is coded from scratch. The files define their own `Node` structs with `next`, `prev`, `left`
and `right` pointers. Stacks and queues use fixed-size arrays. The ticket program uses global
arrays. Memory is allocated with `new`.

## Decision
We implement linked lists, trees, stacks and queues with our own `Node` structs and pointer
code, not with the standard containers.

## Alternatives Considered
### Alternative 1: Standard containers (`std::list`, `std::stack`, `std::queue`)
- **Pros**: Shorter code. Fewer bugs in memory handling.
- **Cons**: Hides the pointer work that the exercises are meant to teach.
- **Why not**: (inferred) The exercises are about the structures themselves.

### Alternative 2: Java for the data structures
- **Pros**: Garbage collection removes manual memory handling.
- **Cons**: The course lab for this topic is in C++.
- **Why not**: (inferred) The course uses C++ for the Data Structures lab.

## Consequences
### Positive
- The code shows each pointer step, which suits a learning repository.

### Negative
- Manual `new` and `delete` make leaks likely. Several list classes have no destructor.
- Fixed-size arrays limit the number of items.

### Risks
- A student may copy the code without understanding the pointer logic.
