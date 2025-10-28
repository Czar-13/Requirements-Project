

```mermaid
flowchart TD
    A([Start]) --> B[Receive Digital Signature]
    B --> C[Validate Contract Fields]
    C --> D[Save Contract Record]
    D --> E[Send Confirmation to Back Office]
    E --> F([End])
```