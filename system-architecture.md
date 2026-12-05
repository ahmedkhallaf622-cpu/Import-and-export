# A.O.U Odoo 19 — System Architecture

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

> Note: This is a high-level architecture view. Exact automation and data flows depend on the configured Odoo database.
