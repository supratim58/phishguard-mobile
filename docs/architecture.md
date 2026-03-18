
```mermaid
flowchart TD
    A[Incoming SMS/Email] --> B[Preprocessing]
    B --> C[ML Model - TFLite]
    C --> D{Decision Engine}
    D -->|Safe| E[Inbox DB]
    D -->|Suspicious| F[Quarantine DB]
    F --> G[User Review UI]
    G --> H[Feedback Storage]
