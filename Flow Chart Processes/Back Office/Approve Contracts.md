

```mermaid
flowchart TD
    A([Start]) --> B[Receive Submitted Contract]
    B --> C[Verify Details]
    C --> D{Meets Criteria?}
    D -->|Yes| E[Approve and Record]
    D -->|No| F[Return to FT with Feedback]
    E --> G([End])
    F --> B
```