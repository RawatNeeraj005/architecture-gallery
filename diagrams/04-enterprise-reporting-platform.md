# 4. Enterprise Reporting Platform

Certified data and shared semantic models delivered to executives, business units,
external customers and regulators, with one governed definition per KPI.

![Enterprise Reporting Platform](svg/04-enterprise-reporting-platform.svg)

## Diagram (Mermaid)

```mermaid
flowchart LR
    subgraph SRC["Source systems"]
        ERP["ERP"]
        CRM["CRM"]
        HR["HR / payroll"]
        OPS["Operational apps"]
    end
    subgraph DP["Data platform"]
        CON["Data contracts"]
        LH["Lakehouse / warehouse<br/>gold = certified"]
        DIM["Conformed dimensions"]
    end
    subgraph SEM["Semantic layer"]
        ROLES["Security roles<br/>RLS / OLS"]
        SM["Shared semantic models"]
        LIB["Measure library<br/>calculation groups"]
    end
    subgraph DEL["Delivery"]
        APP["Org apps"]
        PAG["Paginated reports"]
        SUB["Subscriptions + alerts"]
        EMB["Embedded analytics"]
    end
    subgraph AUD["Audiences"]
        EXE["Executives"]
        BU["Business units"]
        EXT["External customers"]
        REG["Regulators + auditors"]
    end
    ERP & CRM & HR & OPS --> LH
    CON -. schema + SLA .-> LH
    LH --> DIM
    LH & DIM --> SM
    ROLES -. applied to .-> SM
    LIB -. reused by .-> SM
    SM --> APP & PAG & SUB & EMB
    APP --> EXE & BU
    SUB --> EXE
    PAG --> BU & REG
    EMB --> EXT
```

## Components

| Component | Role |
|---|---|
| Data contracts | Schema, grain, owner and freshness SLA per certified gold table; breaking changes go through review |
| Conformed dimensions | Date, organization, customer, product shared by every model so numbers reconcile across domains |
| Shared semantic models | One model per domain (sales, finance, operations), reused by many reports ("thin reports") |
| Security roles | RLS by organization / territory mapped to Entra groups; OLS hides sensitive tables or columns |
| Measure library | Central KPI definitions, calculation groups for time intelligence and currency |
| Org apps | Audience-specific navigation over certified reports |
| Paginated reports | Pixel-perfect statements, long operational lists, regulatory outputs |
| Subscriptions + alerts | Scheduled email/Teams delivery and threshold alerts |
| Embedded analytics | Reports inside a customer-facing product with per-tenant RLS (app-owns-data, service principal) |

## Data flow

1. Sources are integrated into a medallion platform; the gold layer is the only source
   for certified content.
2. Shared semantic models import or Direct Lake-read gold; refresh is triggered after
   gold quality checks pass.
3. Thin reports connect live to the shared models; paginated reports and subscriptions
   reuse the same models.
4. Embedded reports receive an embed token that carries the tenant identity, which drives
   RLS in the model.

## Security and governance

- **Workspace roles and lifecycle:** Dev / Test / Prod workspaces per domain, deployment
  pipelines with rules for data source parameters, Git integration and pull requests;
  only the platform team publishes to Prod.
- **RLS / OLS:** roles in the model, membership via Entra groups (never individual users);
  embedded scenarios use effective identity per tenant; test with "view as role".
- **Endorsement:** promoted vs certified datasets and reports; certified content requires
  an owner, documentation and passing tests.
- **Purview:** lineage from source to report, sensitivity labels that follow exports to
  Excel/PDF, DLP policies on sensitive models.
- **Secrets:** gateway and data source credentials, service principal secrets and
  certificates in Key Vault with rotation.
- **Adoption and hygiene:** activity log and usage metrics to retire unused content and
  find shadow models.

## Scalability and cost

- Shared models avoid duplicate refreshes and duplicate storage; thin reports are cheap.
- Use incremental refresh / Direct Lake for large facts; aggregation tables for
  high-traffic executive pages.
- Separate capacities (or capacity scheduling) for embedded customer traffic vs internal
  reporting so external SLAs are not hit by internal refresh peaks.

## When to use / trade-offs

| Use it when | Think twice when |
|---|---|
| Many teams report on the same entities and KPIs disagree | A single team with a handful of reports: governance overhead outweighs benefit |
| External or regulated reporting needs controlled, repeatable output | Rapid exploratory analysis: allow a sandbox tier next to certified content |
| Self-service must not mean "everyone builds their own model" | Central team becomes a bottleneck: publish clear contribution paths to shared models |
