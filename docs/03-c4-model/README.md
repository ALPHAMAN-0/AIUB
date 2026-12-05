# C4 model: architecture diagrams

The C4 model shows a software architecture as maps at different zoom levels, like maps in a navigation app. Each level answers a different question for a different reader. This repository is an archive of course files, so most levels are short. The diagrams below are the single source; [arc42](../02-arc42/README.md) links here instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System context](01-system-context.md) | The repository as one box, its people and the external systems it touches | Everyone |
| 2 | [Container](02-container.md) | The parts that hold or run things: two program groups, the notes and the file store | Technical readers |
| 3 | [Component](03-component.md) | The programs inside each program group | Developers |
| 4 | [Code](04-code.md) | The data model of the visa ticket program (the only place with a clear model) | Developers |
| + | [Deployment](05-deployment.md) | Where the parts run: the developer computer and the git host | Developers |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology and a one-line responsibility.
2. Every arrow points one way and has a label: what it does, and the protocol or tool used.
3. Every diagram has a heading that names its level and scope.
4. A diagram holds at most about 15 to 20 elements.
5. Names are the same on every level, in arc42, in the ADRs and in the RTM. The names are listed in [arc42 §5](../02-arc42/05-building-block-view.md).
6. Only what exists. Each element and arrow is backed by a file, a folder or the README. Platform behaviour that the files do not show is marked `(inferred)`.
