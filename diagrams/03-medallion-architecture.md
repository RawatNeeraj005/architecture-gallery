# 3. Medallion Architecture

Bronze, silver and gold layers with explicit contracts between them, data-quality
gates, and metadata-driven control so new tables are onboarded by configuration,
not code.

![Medallion Architecture](svg/03-medallion-architecture.svg)

## Diagram (Mermaid)

```mermaid
flowchart LR
    subgraph SRC["Sources"]
        DB["Databases"]
        API["APIs"]
        FS["Files"]
    end
    subgraph B["Bronze - raw"]
        RAW["Raw Delta tables<br/>append-only"]
        META["Ingestion metadata<br/>_load_ts, _batch_id"]
    end
    subgraph S["Silver - conformed"]
        CLN["Cleansed entities"]
        MRG["Dedup + MERGE<br/>key + hash, SCD2"]
        QUA["Quarantine"]
    end
    subgraph G["Gold - business"]
        STAR["Star schema<br/>facts + dimensions"]
        AGG["Aggregates / KPI tables"]
        FEAT["Feature tables"]
    end
    subgraph C["Consumption"]
        SEM["Semantic models"]
        REP["Reports + apps"]
        MLC["ML + data science"]
    end
    CTRL[("Control metadata<br/>tables, load mode, watermarks")]
    DB & API & FS --> RAW
    RAW --> CLN --> MRG
    RAW -. failed DQ rules .-> QUA
    MRG --> STAR --> AGG
    MRG --> FEAT
    STAR --> SEM --> REP
    AGG --> REP
    FEAT --> MLC
    CTRL -. drives .-> RAW
    CTRL -. drives .-> MRG
```

## Components and layer contracts

| Layer | Contract (what consumers can rely on) | Typical operations |
|---|---|---|
| Bronze | Exactly what the source sent, plus ingestion metadata; never updated in place | Append, schema-on-read, retention for replay |
| Silver | One row per business key (current) or per key + validity (SCD2); typed, standardized codes; DQ-passed | Cast, trim, dedup, MERGE by key + content hash, schema evolution, quarantine |
| Gold | Business-ready star schemas with surrogate keys and a conformed date dimension; KPI tables at declared grain | Joins, conforming, aggregations, point-in-time features |
| Control metadata | List of tables, keys, load mode (full / incremental), watermark column, owners | Read by pipelines; updated by onboarding PRs |

## Data flow

1. A pipeline iterates over the control metadata and lands each table in bronze
   (incremental by watermark where possible).
2. Silver notebooks apply typed schemas and DQ rules; failing rows go to quarantine with
   the rule name and are reprocessed after the fix.
3. Silver MERGE uses the business key and a hash of business columns, so unchanged rows
   are not rewritten and history (SCD2) is kept where required.
4. Gold builds facts and dimensions; surrogate keys are persisted (not regenerated) so
   relationships stay stable across reloads.
5. Semantic models refresh only after all gold tables of a run pass their row-count and
   freshness checks.

## Security and governance

- **Access by layer:** engineering roles on bronze/silver; analysts and BI service
  principals read gold only; workspace roles mirror this split (Fabric) or catalog grants
  do (Databricks / Synapse).
- **RLS** lives in the semantic model, keyed on conformed dimensions (org, region);
  sensitive columns are excluded in gold or masked.
- **Lineage:** Purview / Unity Catalog lineage across layers; control metadata doubles as
  documentation of every onboarded table.
- **Secrets:** source credentials in Key Vault, referenced by linked services /
  connections; nothing in notebooks or the control CSV.
- **PII:** minimize in silver (drop or hash fields not needed downstream); keep raw PII in
  bronze only as long as policy allows.

## Scalability and cost

- Incremental processing at each layer (watermarks, change feed) instead of full
  rebuilds; full reloads reserved for backfills.
- Process only changed partitions; compact small files created by frequent appends.
- Bronze retention policy (for example 90-180 days of raw files) controls storage growth;
  time travel windows sized to recovery needs, not "forever".

## When to use / trade-offs

| Use it when | Think twice when |
|---|---|
| Many sources, need replay and auditability | Single small source with one report: three layers add latency and cost |
| Multiple consumers need different shapes of the same data | Near real-time needs: every layer adds a hop (use streaming tables or a hot path) |
| Data quality must be enforced and visible | Teams treat layers as folders without contracts; the pattern then adds copies without value |
