# A.O.U Export & Import — Odoo 19

This repository section documents the operational workflow and high-level system architecture of A.O.U Export & Import.

## Project overview

A.O.U is an export and import company with a local showroom. It sources products from suppliers/manufacturers, manages inventory, serves international B2B customers, and supports local showroom sales through POS.

## 1. Business workflow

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

## 2. Odoo system architecture

```mermaid
flowchart TB
    subgraph Customer_Channels["Customer Channels"]
        INT[International B2B Customers]
        LOC[Local Showroom Customers]
        SUP[Suppliers / Manufacturers]
    end

    subgraph Odoo["A.O.U — Odoo 19"]
        CRM[CRM]
        SALES[Sales]
        PROJECT[Project]
        PURCHASE[Purchase]
        INVENTORY[Inventory]
        POS[Point of Sale]
        ACCOUNTING[Accounting]
    end

    INT --> CRM
    CRM --> SALES
    SALES --> INVENTORY
    SUP --> PURCHASE
    PURCHASE --> INVENTORY
    INVENTORY --> SALES
    LOC --> POS
    POS --> INVENTORY

    PROJECT -. task and deadline coordination .- CRM
    PROJECT -. task and deadline coordination .- PURCHASE
    PROJECT -. task and deadline coordination .- INVENTORY

    SALES --> ACCOUNTING
    PURCHASE --> ACCOUNTING
    POS --> ACCOUNTING
    INVENTORY -. stock valuation, when configured .-> ACCOUNTING
```

## 3. Example operational scenario

- International customer requests **500 units**.
- Current available stock: **320 units**.
- Shortage to source: **180 units**.
- Purchase and Inventory are used to manage procurement and actual receipts.
- If a supplier delivers partially, record the actual quantity received and follow up on the remaining quantity.
- Local showroom sales are processed separately through POS, using the configured stock locations and availability rules.

## 4. Module responsibilities

| Odoo module | Role in A.O.U |
|---|---|
| CRM | Leads, opportunities and customer follow-up |
| Sales | Quotations and confirmed customer orders |
| Project | Tasks, owners, deadlines and execution follow-up |
| Purchase | RFQs, purchase orders and supplier follow-up |
| Inventory | Receipts, stock levels, transfers and deliveries |
| POS | Local showroom transactions |
| Accounting | Customer invoices, vendor bills, payments and financial reports |

## Important implementation note

These diagrams describe the intended business workflow and high-level module relationships. The exact automation, stock reservation, accounting valuation, and inter-module behavior depend on the Odoo configuration and should be validated in the running Odoo database before being presented as implemented functionality.
