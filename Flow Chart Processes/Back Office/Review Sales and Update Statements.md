

```mermaid
flowchart TD
    A([Start]) --> B[Review Sale Data]
    B --> C{Meets Requirements?}
    C -->|Yes| D[Approve Sale]
    C -->|No| E[Return for Correction]
    D --> F[Update Financial Statement]
    F --> G([End])
    E --> B
```