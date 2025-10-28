


```mermaid
flowchart TD
    A([Start]) --> B[Check for Internet Connection]
    B --> C{Connected?}
    C -->|Yes| D[Upload All Local Records]
    C -->|No| E[Wait for Reconnection]
    D --> F[Confirm Sync Success]
    F --> G([End])
    E --> G
```