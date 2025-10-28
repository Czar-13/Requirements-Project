

```mermaid
flowchart TD
    A([Start]) --> B[Detect Network Connection]
    B --> C[Read Pending Data Queue]
    C --> D[Upload Records to Server]
    D --> E[Verify Uploads]
    E --> F([End])
```
