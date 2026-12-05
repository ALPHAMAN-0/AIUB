# C4 Level 2: Container, inside the repository

This diagram zooms into the repository box. It shows the four parts that hold or run things: the C++ lab programs, the Java lab programs, the subject notes and the course file store. It is for technical readers.

```mermaid
flowchart TB
    maintainer(["<b>Maintainer</b><br/>[Person]"])
    reader(["<b>Reader</b><br/>[Person]"])
    cc["<b>C++ compiler</b><br/>[External System]"]
    jdk["<b>Java JDK</b><br/>[External System]"]
    gh["<b>GitHub</b><br/>[External System]"]

    subgraph boundary ["AIUB Study Repository [Software System]"]
        cpp["<b>C++ Lab Programs</b><br/>[Container: C++ console programs]<br/>Data structure exercises, six files in DS Lab"]
        java["<b>Java Lab Programs</b><br/>[Container: Java console programs]<br/>Object-oriented exercises, five files in Lab Task"]
        notes["<b>Subject Notes</b><br/>[Container: Markdown with YAML front matter]<br/>One index note per subject at the root"]
        files[("<b>Course File Store</b><br/>[Container: files in git]<br/>Handouts, slides, drawings, CSV and JSON per subject")]
    end

    maintainer -->|"Commits changes using<br/>[Git]"| files
    reader -->|"Reads the index of subjects in<br/>[Markdown]"| notes
    reader -->|"Reads handouts and slides in<br/>[Filesystem]"| files
    reader -->|"Compiles and runs the programs<br/>[Console]"| cpp
    reader -->|"Compiles and runs the programs<br/>[Console]"| java
    cpp -->|"Is built by hand with<br/>[C++ compiler]"| cc
    java -->|"Is built by hand with<br/>[JDK]"| jdk
    files -->|"Is stored and shared with<br/>[Git over HTTPS] (inferred)"| gh

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class maintainer,reader c4person
    class cpp,java,notes,files c4container
    class cc,jdk,gh c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| C++ Lab Programs | Container | C++ console programs (`iostream`; two files also use `bits/stdc++.h`) | Data structure exercises: linked lists, a binary search tree, stacks, queues and a ticket program |
| Java Lab Programs | Container | Java console programs (standard library only) | Object-oriented exercises: classes for accounts, students and books |
| Subject Notes | Container | Markdown with YAML front matter and `[[wiki-links]]` | One short index note per subject, with a `Path:` line that names the folder |
| Course File Store | Container (data store) | Files in git: PDF, PPTX, DOCX, DWG, JPEG, CSV, JSON | Course material per subject; no code reads these files |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Maintainer | Course File Store | Commits changes | Git |
| Reader | Subject Notes | Reads the index of subjects | Markdown |
| Reader | Course File Store | Reads handouts, slides and drawings | Filesystem |
| Reader | C++ Lab Programs | Compiles and runs each file | Console |
| Reader | Java Lab Programs | Compiles and runs each file | Console |
| C++ Lab Programs | C++ compiler | Is built by hand | C++ compiler (inferred) |
| Java Lab Programs | Java JDK | Is built by hand | JDK (inferred) |
| Course File Store | GitHub | Is shared as a git repository | Git over HTTPS (inferred) |

The C++ and Java programs do not call each other. The notes and the course files do not call the programs.

**Evidence:** `DS_Lab.md`, `Lab_Task.md`, `ARCHITECTURE.md`, `DS Lab/`, `Lab Task/`, `AIUB_COURSE/`, `AutoCAD/`, `C#/`, `Math/`, `OOAD/`, `OS/`, `SRE/`
