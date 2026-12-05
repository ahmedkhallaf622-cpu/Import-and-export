# A.O.U Business Workflow

```mermaid
flowchart TD
    A[Customer inquiry] --> B[CRM: Lead / Opportunity]
    B --> C{Opportunity qualified?}
    C -- No --> D[Follow-up / Close opportunity]
    C -- Yes --> E[Sales: Prepare quotation]
    E --> F{Quotation accepted?}
    F -- No --> G[Revise / Follow up]
    G --> E
    F -- Yes --> H[Confirm Sales Order]
    H --> I[Check stock availability]
    I --> J{Enough stock?}
    J -- Yes --> K[Reserve / Prepare delivery]
    J -- No --> L[Purchase: RFQ to supplier]
    L --> M[Confirm Purchase Order]
    M --> N[Inventory: Receive and validate goods]
    N --> O{Received quantity complete?}
    O -- No --> P[Track backorder / Follow up supplier]
    P --> N
    O -- Yes --> K
    K --> Q[Deliver export order]
    Q --> R[Accounting: Customer invoice and payment follow-up]

    S[Local showroom customer] --> T[POS: Create local sale]
    T --> U[Inventory: Update stock]
    U --> V[Accounting: Record POS financial activity]

    W[Project: Tasks, owners and deadlines] -. supports execution .-> B
    W -. supports execution .-> L
    W -. supports execution .-> Q
```
