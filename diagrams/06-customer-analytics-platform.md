# 6. Customer Analytics Platform

Customer 360: resolve identities across systems into one customer, keep a golden
record with history, and derive value, churn risk and segments that flow back into
the tools teams use.

![Customer Analytics Platform](svg/06-customer-analytics-platform.svg)

## Diagram (Mermaid)

```mermaid
flowchart LR
    subgraph SRC["Sources"]
        CRM["CRM"]
        POS["Orders / POS"]
        SUP["Support"]
        EVT["Web + app events"]
    end
    subgraph BR["Land - bronze"]
        RAW["Raw entity tables"]
        EVR["Event tables"]
    end
    subgraph ID["Identity"]
        MATCH["Match rules<br/>deterministic"]
        GRAPH["Identity graph"]
        GOLDEN["Golden record<br/>survivorship"]
    end
    subgraph GD["Customer gold"]
        DIM["Customer dimension<br/>SCD2"]
        RFM["RFM + CLV"]
        CHURN["Churn propensity"]
        SEG["Segments"]
    end
    subgraph CON["Consume"]
        C360["Customer 360 report"]
        SYNC["CRM segment sync"]
        ALERT["Churn alerts"]
    end
    CRM & POS & SUP --> RAW
    EVT --> EVR
    RAW & EVR --> MATCH --> GRAPH --> GOLDEN --> DIM
    DIM --> RFM --> CHURN --> SEG
    DIM & RFM --> C360
    SEG --> SYNC
    CHURN --> ALERT
    SYNC -. lists .-> CRM
```

## Components

| Component | Role |
|---|---|
| Match rules | Deterministic keys first (customer number, normalized + hashed email, phone); probabilistic matching only with review |
| Identity graph | Maps every source ID to one enterprise customer key; supports merges and un-merges |
| Golden record | Attribute survivorship by source priority and recency (e.g. CRM for name, billing for address) |
| Customer dimension | SCD Type 2 with surrogate key, so historical facts keep the attributes valid at that time |
| RFM + CLV | Recency, frequency, monetary scores and lifetime value (historical or predictive) |
| Churn propensity | ML model scored monthly; features from orders, support and usage |
| Segments | Business rules + model scores; versioned definitions |
| Activation | Segment sync to CRM / marketing tools, churn alerts to account owners |

## Data flow

1. Source entities and events land raw in bronze.
2. Matching produces candidate links; the identity graph assigns enterprise keys; the
   golden record applies survivorship.
3. The SCD2 customer dimension is updated by MERGE; facts (orders, tickets, events) are
   keyed to the enterprise customer.
4. Value and churn features are computed; the model scores customers; segments are
   refreshed.
5. Reports show the 360 view; segments and alerts are pushed to operational tools.

## Security and governance

- **PII classification:** Purview scans and labels PII columns; column-level security or
  dynamic masking for names, emails, phones; analysts work on pseudonymous keys.
- **RLS:** users see customers in their region or book of business (RLS on the customer
  dimension via Entra groups or a user-to-territory mapping table).
- **Workspace roles:** identity resolution runs in a restricted engineering workspace;
  reporting workspaces only receive gold tables without raw PII.
- **Consent and retention:** consent flags respected in activation; erasure requests
  propagate through the identity graph to every layer (including bronze).
- **Secrets:** hashing salts/keys and API credentials in Key Vault; salts never stored
  with the data.
- **Lineage:** Purview lineage to show where each PII attribute flows.

## Scalability and cost

- Match on blocked candidate pairs (e.g. same email domain + postcode) to avoid
  quadratic comparisons; incremental matching for new/changed records only.
- Feature tables materialized once and reused by models and reports.
- Score in batch (monthly/weekly) unless an operational use case needs real time.

## When to use / trade-offs

| Use it when | Think twice when |
|---|---|
| The same customer exists in several systems with different IDs | One system of record already holds the clean customer master |
| Retention, upsell and service teams need a shared view | Data-protection review not done: 360 views concentrate PII risk |
| Segments must flow back into operational tools | Probabilistic matching without stewardship: over-merges damage trust quickly |
