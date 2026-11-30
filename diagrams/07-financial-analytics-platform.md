# 7. Financial Analytics Platform

GL-reconciled financial reporting: P&L, balance sheet and cash flow, budget vs actual
vs forecast, and multi-currency consolidation, with numbers that tie to the trial
balance every period.

![Financial Analytics Platform](svg/07-financial-analytics-platform.svg)

## Diagram (Mermaid)

```mermaid
flowchart LR
    subgraph SRC["Sources"]
        GL["ERP general ledger"]
        SUB["Sub-ledgers<br/>AP, AR, FA"]
        BUD["Budget + forecast"]
        FX["FX + master data"]
    end
    subgraph ING["Ingest + control"]
        PIPE["Close-aware pipelines"]
        CTL["Control totals"]
        MAP["Mapping tables<br/>CoA, entity"]
    end
    subgraph FM["Finance model"]
        GLF["GL fact"]
        HIER["Hierarchies<br/>account, entity, cost center"]
        BF["Budget + forecast fact"]
        FXF["FX fact"]
    end
    subgraph SEM["Semantic layer"]
        FSM["Finance semantic model"]
        TI["Time intelligence"]
        CUR["Currency conversion"]
    end
    subgraph CON["Consume"]
        VAR["Variance dashboards"]
        STM["Financial statements"]
        XLS["Excel analysis"]
    end
    GL & SUB & BUD --> PIPE
    FX --> MAP
    PIPE -. reconcile .-> CTL
    PIPE --> GLF & BF
    MAP --> HIER & FXF
    GLF & HIER --> FSM
    BF --> TI
    FXF --> CUR
    FSM --> VAR & STM & XLS
```

## Components

| Component | Role |
|---|---|
| Close-aware pipelines | Daily loads plus extra runs during period close; reloading an open period replaces it atomically |
| Control totals | Debits = credits per journal and period; row and amount totals vs source; load fails closed on mismatch |
| Mapping tables | Versioned chart-of-accounts to reporting-line mapping and entity map, owned by finance |
| GL fact | Journal-line grain with local, transaction and group currency amounts; posting date and fiscal period |
| Hierarchies | Account (P&L / BS lines), legal entity, cost center; ragged and parent-child handled explicitly |
| Budget + forecast fact | Version and scenario columns; same dimensional keys as actuals for clean variance |
| FX fact | Average rates (P&L) and closing rates (balance sheet) per currency and period |
| Finance semantic model | P&L, BS, cash flow measures with sign conventions; calculation groups for time and currency |

## Data flow

1. Pipelines extract GL journals and sub-ledgers by fiscal period; budget versions are
   loaded from the planning tool or controlled templates.
2. Control totals are checked before anything is published; mismatches stop the run and
   alert the finance data owner.
3. Mapping tables (maintained by finance, versioned) assign accounts to reporting lines
   and entities to consolidation groups.
4. Gold facts share conformed account, entity, cost center and fiscal calendar
   dimensions.
5. The semantic model converts currency at query time with the right rate type and
   exposes MTD/YTD/prior-year comparisons; outputs: variance dashboards, paginated
   statements, Excel pivots.

## Security and governance

- **RLS by entity and cost center** mapped to Entra groups; segregation of duties between
  people who maintain mappings and people who approve financial statements.
- **Workspace roles:** finance model and statements in a restricted production workspace;
  analysts consume through an app; mapping-table edits go through an approval workflow.
- **Reconciliation as a control:** a published reconciliation report proves model totals
  equal the GL trial balance per entity and period (audit evidence).
- **Purview:** lineage from ERP tables to each statement line; sensitivity labels on
  pre-release results (material non-public information).
- **Secrets:** ERP service credentials and gateway connections in Key Vault, rotated;
  no credentials in pipeline definitions.

## Scalability and cost

- Partition facts by fiscal period; closed periods are immutable and never reprocessed,
  so refreshes touch only open periods (incremental refresh by period).
- Currency conversion in the model avoids storing every currency combination.
- Freshness SLAs follow the close calendar (hourly on close days, daily otherwise)
  instead of a uniform schedule.

## When to use / trade-offs

| Use it when | Think twice when |
|---|---|
| Multiple entities/currencies and recurring board/statutory reporting | Single entity with ERP-native reports that already satisfy finance |
| Budget vs actual needs consistent dimensions across systems | Planning itself (writeback, workflows) is the need: use a planning tool, feed it from here |
| Auditors require traceability from report to journal | Mappings have no business owner: the model will drift from finance's view |
