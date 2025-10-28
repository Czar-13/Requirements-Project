

```mermaid
flowchart TD
    A([Start]) --> B[Automatic Timer Trigger]
    B --> C[Check Sync Queue]
    C --> D{Pending Data?}
    D -->|Yes| E[Upload to Server]
    D -->|No| F[Skip Sync]
    E --> G[Mark Records as Synced]
    G --> H([End])
    F --> H
```