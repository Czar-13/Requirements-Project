


```mermaid
flowchart TD
    A([Start]) --> B[Prepare Request Form]
    B --> C[Submit to Back Office]
    C --> D{Approved?}
    D -->|Yes| E[Receive Supplies or Funds]
    D -->|No| F[Revise Request]
    E --> G([End])
    F --> B
```