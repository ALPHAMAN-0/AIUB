# C4 Deployment: where the parts run

The repository has no server, cloud service, container image or CI workflow (no `.github/` folder, no Dockerfile, no manifest). Production hosting is therefore not applicable. This diagram shows how the parts run on a developer computer: the programs are compiled and run by hand, and the files are kept in a git repository on GitHub (inferred from the git history).

```mermaid
flowchart TB
    subgraph gh ["GitHub [Deployment node: git hosting (inferred)]"]
        repoI[("<b>Course File Store</b><br/>[Container: git repository]<br/>Canonical copy of all files")]
    end
    subgraph dev ["Developer computer [Deployment node: local machine]"]
        cppI["<b>C++ Lab Programs</b><br/>[Container: C++ console programs]<br/>Compiled by hand, run in a console"]
        javaI["<b>Java Lab Programs</b><br/>[Container: Java console programs]<br/>Compiled by hand, run in a console"]
        notesI["<b>Subject Notes</b><br/>[Container: Markdown]<br/>Read in an editor or Obsidian"]
        workI[("<b>Course File Store</b><br/>[Container: git working copy]<br/>Local copy of all files")]
        cc["<b>C++ compiler</b><br/>[External System]"]
        jdk["<b>Java JDK</b><br/>[External System]"]
    end

    repoI -->|"Is cloned and pulled into<br/>[Git over HTTPS] (inferred)"| workI
    cppI -->|"Is built by hand with<br/>[C++ compiler]"| cc
    javaI -->|"Is built by hand with<br/>[JDK]"| jdk

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class repoI,cppI,javaI,notesI,workI c4container
    class cc,jdk c4external
    style gh fill:none,stroke:#444444
    style dev fill:none,stroke:#444444
```

## Environments

| Environment | Where | How the parts are reached |
|-------------|-------|---------------------------|
| Canonical copy | GitHub (inferred) | Git clone or pull |
| Developer computer | Local machine | Editor, console, C++ compiler and JDK run by hand |
| Production | Not applicable | No server or hosting exists |

**Evidence:** `ARCHITECTURE.md`, `README.md`, `.gitignore`. No CI workflow folder, Dockerfile or manifest file is tracked in git.
