  
``` mermaid
flowchart TD
    A([Start]) --> B[Meet Farmer]
    B --> C[Verify Farm Information]
    C --> D[Explain Contract Terms]
    D --> E[Collect Signatures and Photos]
    E --> F{Connection Available?}
    F -->|Yes| G[Sync Data to Server]
    F -->|No| H[Save Data Locally]
    G --> I([End])
    H --> I
```