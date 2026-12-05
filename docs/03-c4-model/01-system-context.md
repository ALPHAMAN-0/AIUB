# C4 Level 1: System context, the whole repository

This diagram shows the AIUB study repository as one box, the people who use it and the external tools it depends on. It is for everyone.

```mermaid
flowchart TB
    maintainer(["<b>Maintainer</b><br/>[Person]<br/>Adds and edits course files, notes and programs"])
    reader(["<b>Reader</b><br/>[Person]<br/>Reads the notes and runs the lab programs"])
    system["<b>AIUB Study Repository</b><br/>[Software System]<br/>Stores course material, notes and lab programs"]
    gh["<b>GitHub</b><br/>[External System]<br/>Hosts the git repository (inferred)"]
    cc["<b>C++ compiler</b><br/>[External System]<br/>Compiles the DS Lab programs (inferred)"]
    jdk["<b>Java JDK</b><br/>[External System]<br/>Compiles and runs the Lab Task programs (inferred)"]

    maintainer -->|"Commits files using<br/>[Git]"| system
    reader -->|"Reads files using<br/>[Filesystem]"| system
    system -->|"Is shared as a git repository using<br/>[Git over HTTPS] (inferred)"| gh
    reader -->|"Compiles the C++ sources with<br/>[Console]"| cc
    reader -->|"Compiles the Java sources with<br/>[Console]"| jdk

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class maintainer,reader c4person
    class system c4system
    class gh,cc,jdk c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Maintainer | Person (role) | Git | Adds and edits the course files, notes and programs |
| Reader | Person (role) | Any file viewer, console | Reads the notes and runs the lab programs (inferred: students, reviewers or instructors) |
| AIUB Study Repository | Software system | Git repository of files | Keeps course material, root notes and small lab programs |
| GitHub | External system | Git hosting (inferred) | Hosts the git repository (inferred from the git history) |
| C++ compiler | External system | GCC-style compiler (inferred) | Builds the `DS Lab` programs by hand |
| Java JDK | External system | Java Development Kit (inferred) | Builds and runs the `Lab Task` programs by hand |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Maintainer | AIUB Study Repository | Commits files | Git |
| Reader | AIUB Study Repository | Reads notes, handouts and source files | Filesystem |
| AIUB Study Repository | GitHub | Is shared as a git repository | Git over HTTPS (inferred) |
| Reader | C++ compiler | Compiles the C++ sources | Console (inferred) |
| Reader | Java JDK | Compiles and runs the Java sources | Console (inferred) |

The repository does not call any service over a network. The program files read no input files and no environment variables (see [arc42 §3](../02-arc42/03-context-and-scope.md)).

**Evidence:** `README.md`, `ARCHITECTURE.md`, `.gitignore`, git history
