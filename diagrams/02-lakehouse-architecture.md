# 2. Lakehouse Architecture

Platform-agnostic lakehouse: open table format on object storage with a shared catalog,
so BI, SQL, streaming and machine learning work on the same governed copy of data.

![Lakehouse Architecture](svg/02-lakehouse-architecture.svg)

## Diagram (Mermaid)

```mermaid
flowchart LR
    subgraph SRC["Sources"]
        OLTP["OLTP databases"]
        SAAS["SaaS applications"]
        FILE["Files and partners"]
        STR["Event streams"]
    end
    subgraph ING["Ingestion"]
        BATCH["Batch ELT"]
        CDC["Change data capture"]
        STREAM["Streaming"]
    end
    subgraph STO["Storage layer"]
        OBJ["Object storage<br/>ADLS / S3 / OneLake"]
        TBL["Open table format<br/>Delta / Iceberg"]
        CAT["Catalog / metastore"]
    end
    subgraph CMP["Compute engines"]
        SPARK["Spark"]
        SQLE["SQL engine"]
        ML["ML runtime"]
    end
    subgraph SRV["Serving"]
        BI["BI semantic layer"]
        NBK["Notebooks"]
        RETL["Reverse ETL / APIs"]
    end
    OLTP --> CDC
    SAAS --> BATCH
    FILE --> BATCH
    STR --> STREAM
    BATCH --> OBJ
    CDC --> TBL
    STREAM --> TBL
    OBJ --> TBL
    TBL -. registers .-> CAT
    TBL --> SPARK & SQLE & ML
    CAT -. permissions .-> SQLE
    SQLE --> BI
    SPARK --> NBK
    ML --> RETL
```

## Components

| Component | Role |
|---|---|
| Object storage | Cheap, durable, decoupled from compute; hierarchical namespace for directory semantics |
| Open table format (Delta / Iceberg) | ACID transactions, schema enforcement and evolution, time travel, MERGE, partition evolution |
| Catalog / metastore | Single list of tables, schemas, owners and grants used by every engine |
| Batch ELT | Watermark-based incremental copies for SaaS and file sources |
| CDC | Log-based change capture keeps lakehouse tables close to the source with low source load |
| Streaming | Kafka / Event Hubs into micro-batch or continuous writes to Delta/Iceberg |
| Spark | Large transforms, streaming, ML feature engineering |
| SQL engine | Warehouse or serverless SQL for analysts and BI; reads the same tables |
| ML runtime | Training and batch scoring on lakehouse tables; scores written back as tables |

## Data flow

1. Ingestion writes to the table format (CDC/streams) or lands files that are then
   registered as tables.
2. Every write is a transaction; readers see consistent snapshots, so BI can read while
   pipelines write.
3. Transformation layers (see the Medallion diagram) produce curated tables registered in
   the catalog.
4. BI tools query through the SQL engine and semantic layer; data science uses notebooks;
   outputs such as scores and segments are pushed to operational apps through reverse
   ETL or APIs.

## Security and governance

- **Access control:** grants on catalog objects (catalog/schema/table), row filters and
  column masks for sensitive data; BI-level RLS for report audiences (for example Power
  BI roles mapped to Entra groups).
- **Workspace / environment roles:** separate dev, test and prod storage accounts or
  containers and catalogs; engineers write, analysts read curated schemas only.
- **Lineage:** catalog-native lineage or Purview scanning for column-level lineage from
  source to report.
- **Secrets:** source credentials in Key Vault / a secret manager, referenced by
  pipelines and notebooks at runtime; storage access through managed identities.
- **Data quality:** expectations at layer boundaries with quarantine tables and alerts.

## Scalability and cost

- Storage and compute scale independently; pay for compute only while jobs run
  (auto-terminate / auto-pause clusters and SQL warehouses).
- File layout matters more than cluster size: compaction, Z-order / clustering, sensible
  partitions (by date, not by high-cardinality keys), VACUUM with retention aligned to
  time-travel needs.
- Streaming checkpoints and idempotent MERGE make reprocessing safe and cheap.

## When to use / trade-offs

| Use it when | Think twice when |
|---|---|
| Mixed workloads (BI + ML + streaming) on the same data | Purely relational reporting with small volumes: a warehouse alone is simpler |
| Want open formats and engine choice, avoid lock-in | Team lacks Spark / file-layout skills; operational maturity is required |
| Semi-structured and large historical data | Strict low-latency OLTP-like lookups (use an operational store) |
| Need time travel / reproducible ML training sets | Governance across many engines needs a single catalog decision up front |
