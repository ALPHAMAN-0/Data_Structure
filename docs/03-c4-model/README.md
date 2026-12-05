# C4 model: architecture diagrams

The C4 model shows the architecture as maps at different zoom levels, from the whole system down to its code. Each level answers a different question for a different reader. The diagrams in this folder are the single source: [arc42](../02-arc42/README.md) links here instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System context](01-system-context.md) | The collection as one box, its people and the external systems it uses | Everyone |
| 2 | [Container](02-container.md) | The solution files and the test program, and how they are built and run | Technical readers |
| 3 | [Component](03-component.md) | The topic folders inside the solution files, and the parts of the test program | Maintainers |
| 4 | [Code](04-code.md) | Classes or entities of one component, only where it helps | Maintainers, only where it helps |
| + | [Deployment](05-deployment.md) | Where the files are built and run | Readers who build the code |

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

1. Every element shows its name, its type in brackets, its technology (for containers and components) and a one-line responsibility.
2. Every arrow points one way and has a label: a verb phrase and the protocol or technology.
3. Every diagram has a heading that says its level and scope.
4. A diagram has at most about 15 to 20 elements. Larger areas are split.
5. The same name is used in every level, in arc42, in the ADRs and in the RTM. The names are listed in [01-system-context](01-system-context.md).
6. Only what exists is drawn. Every element and arrow is backed by a file or by the README.
