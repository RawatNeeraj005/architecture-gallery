# 1. Microsoft Fabric Analytics Platform

End-to-end analytics on Microsoft Fabric: one SaaS platform and one copy of data in
OneLake, from ingestion through a medallion lakehouse to Direct Lake semantic models
and Power BI.

![Microsoft Fabric Analytics Platform](svg/01-microsoft-fabric-analytics-platform.svg)

## Diagram (Mermaid)

```mermaid
flowchart LR
    subgraph SRC["Sources"]
        DB["Operational databases"]
        API["SaaS / REST APIs"]
        FILES["Files: Blob, ADLS, S3, SFTP"]
        EVT["Event streams"]
    end
    subgraph ING["Ingest"]
        DF["Data Factory pipelines"]
        MIR["Mirroring"]
        SC["Shortcuts (zero-copy)"]
        ES["Eventstream"]
    end
    subgraph OL["OneLake - Delta Parquet"]
        BR["Bronze lakehouse"]
        SI["Silver lakehouse"]
        GO["Gold lakehouse / Warehouse"]
        EH["Eventhouse (KQL)"]
    end
    subgraph SRV["Serve"]
        NB["Spark notebooks"]
        SQL["SQL analytics endpoint"]
        SM["Semantic models - Direct Lake"]
        ACT["Data Activator"]
    end
    subgraph CON["Consume"]
        PBI["Power BI apps"]
        XL["Excel"]
        DS["Data science / ML"]
        DOWN["Downstream systems"]
    end
    DB --> MIR & DF
    API --> DF
    FILES --> SC
    EVT --> ES
    DF & MIR & SC --> BR
    ES --> EH
    BR --> SI --> GO
    NB -. transforms .-> SI
    NB -. transforms .-> GO
    GO --> SQL & SM
    EH --> ACT
    SM --> PBI & XL
    SQL --> DS & DOWN
    ACT -. alerts .-> PBI
```

## Components

| Component | Role in this design |
|---|---|
| Data Factory pipelines | Metadata-driven batch ingestion (control table lists source, load mode, watermark) and orchestration of notebooks |
| Mirroring | Near real-time replicas of supported operational databases as Delta tables, no pipeline code |
| Shortcuts | Zero-copy references to ADLS Gen2, S3 or other OneLake items; avoids duplicating partner data |
| Eventstream / Eventhouse | Real-time capture and KQL analytics for telemetry and operational monitoring |
| Bronze / Silver / Gold lakehouses | Medallion layers as Delta tables; one lakehouse per layer (or per domain and layer) |
| Spark notebooks | PySpark transforms: schema enforcement, dedup and MERGE by business key + content hash, SCD2, star schemas |
| SQL analytics endpoint / Warehouse | T-SQL access to gold; Warehouse when multi-table transactions or T-SQL-first teams are needed |
| Semantic models (Direct Lake) | Measures, relationships and RLS reading Delta files directly, no import refresh copy |
| Data Activator | Rules on streams or report visuals that trigger alerts or actions |
| Power BI apps, Excel | Governed consumption; Excel via live connection to the semantic model |

## Data flow

1. Pipelines read the control metadata and copy each source table into **bronze**
   (append-only, with `_load_ts`, `_source`, `_batch_id`); mirrored and shortcut data
   lands without copy jobs.
2. Notebooks promote bronze to **silver**: type casting, dedup, MERGE by key + hash,
   quarantine of rows that fail data-quality rules.
3. Notebooks build **gold** facts and conformed dimensions with surrogate keys.
4. A pipeline step refreshes (frames) the **Direct Lake** semantic model after gold
   completes, so reports never read half-loaded tables.
5. Streaming data goes Eventstream -> Eventhouse for minute-level dashboards and
   Activator alerts, and can also be landed into bronze for history.

## Security and governance

- **Workspace roles:** Admin / Member / Contributor / Viewer per workspace; separate
  workspaces for engineering (bronze/silver) and BI (gold, semantic models, reports);
  report consumers get app access, not workspace roles.
- **RLS / OLS:** defined in the semantic model and mapped to Entra ID security groups;
  OneLake data access roles for folder-level control in lakehouses.
- **Purview:** Fabric items are scanned into the Purview catalog; lineage from source to
  report; sensitivity labels inherited downstream to exports.
- **Secrets:** connection credentials in Azure Key Vault (or Fabric connections backed by
  service principals / workspace identity), never in notebooks or pipeline JSON.
- **Change control:** Git integration per workspace, pull requests, deployment pipelines
  Dev -> Test -> Prod with parameter rules for connections.

## Scalability and cost

- One capacity (F SKU) is shared by all workloads; size from the Capacity Metrics app,
  separate heavy engineering and BI capacities when interactive queries suffer from
  background jobs (smoothing and throttling are per capacity).
- Pause or scale non-production capacities outside working hours; schedule heavy loads
  away from business-hour report peaks.
- Delta maintenance (OPTIMIZE / V-Order, VACUUM) keeps Direct Lake fast and avoids
  fallback to DirectQuery; watch guardrails per SKU (rows per table, files).
- Incremental loads by watermark or MERGE instead of full reloads; full reloads also
  renumber surrogate keys unless keys are persisted.

## When to use / trade-offs

| Use it when | Think twice when |
|---|---|
| Microsoft 365 / Power BI estate, wants one SaaS platform | Heavy multi-cloud estate with existing Databricks/Snowflake standards |
| Teams mix SQL, Spark and BI skills | Workloads need fine-grained infrastructure control or custom networking everywhere |
| Direct Lake removes import refresh windows | Capacity is shared: noisy neighbours need monitoring and governance |
| Purview + Entra already in place | Some features are newer; validate limits (Direct Lake guardrails, Git item support) per SKU |

See also: [fabric-retail-analytics](https://github.com/RawatNeeraj005/fabric-retail-analytics),
[fabric-transportation-analytics](https://github.com/RawatNeeraj005/fabric-transportation-analytics).
