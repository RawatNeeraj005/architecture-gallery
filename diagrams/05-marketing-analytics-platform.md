# 5. Marketing Analytics Platform

Web analytics, ad spend, CRM and orders joined for attribution, ROAS, CAC and funnel
analysis, with a semantic layer that lets users switch attribution model at query time.

![Marketing Analytics Platform](svg/05-marketing-analytics-platform.svg)

## Diagram (Mermaid)

```mermaid
flowchart LR
    subgraph SRC["Sources"]
        WEB["Web analytics export<br/>GA4 / GA360"]
        ADS["Ad platforms<br/>cost + campaigns"]
        CRM["CRM / CDP"]
        ORD["E-commerce orders"]
    end
    subgraph ING["Ingest"]
        EXP["Native daily export"]
        CONN["Managed connectors"]
        CDC["CDC / API loads"]
    end
    subgraph WH["Warehouse model"]
        CUS["Customer facts"]
        SES["Session facts"]
        ATT["Journeys + attribution"]
        CHD["Channel daily scorecard<br/>date x channel"]
    end
    subgraph SEM["Semantic layer"]
        LKML["LookML / semantic model"]
        PAR["Attribution parameter"]
        KPI["KPI definitions"]
    end
    subgraph CON["Consume + activate"]
        DSH["Performance dashboards"]
        ALR["Alerts + schedules"]
        ACT["Audience activation"]
    end
    WEB --> EXP --> SES
    ADS --> CONN --> CHD
    CRM & ORD --> CDC --> CUS
    SES --> CUS
    SES --> ATT --> CHD
    SES & CHD --> LKML
    ATT --> PAR
    CUS --> KPI
    LKML --> DSH & ALR
    KPI --> ACT
    ACT -. audiences .-> ADS
```

## Components

| Component | Role |
|---|---|
| Web analytics export | Daily (and intraday) export of sessions/events to the warehouse; nested records preserved |
| Ad platform connectors | Cost, impressions, clicks per day x campaign; mapped to the web channel taxonomy |
| Session facts | Session key, dedup, flattened source/medium/device/geo, furthest funnel stage |
| Journeys + attribution | Touchpoints per conversion within a lookback window; first-touch, last-touch, linear (extensible to position-based or data-driven) |
| Channel daily scorecard | Conformed date x channel table where web outcomes meet spend; the only place spend is joined |
| Customer facts | First purchase, acquisition channel, repeat behavior; basis for CAC and cohorts |
| Semantic layer | Explores / models with an attribution-model parameter, KPI definitions, caching (datagroups) |
| Activation | Segments and conversions sent back to ad platforms (with consent) |

## Data flow

1. The analytics export lands daily partitioned tables; connectors load spend.
2. Session facts are rebuilt incrementally (last N days, to absorb late or split
   sessions); attribution runs after sessions.
3. The channel scorecard joins attributed revenue (by conversion date and touch channel)
   with spend (by spend date and channel).
4. Dashboards read the scorecard for ROAS/CAC and the session model for users, funnel and
   behavior; alerts fire on ROAS or pacing thresholds.

A working reference implementation of this pattern (LookML, BigQuery SQL, DuckDB
validation) is in [looker-marketing-analytics](https://github.com/RawatNeeraj005/looker-marketing-analytics).

## Security and governance

- **Field and row security:** access grants on revenue and spend fields by role;
  row-level filter by market/country through user attributes (Looker) or RLS (Power BI).
- **Workspace / project roles:** developers in dev mode / dev workspace; production
  deploys through Git pull requests with validator and data tests.
- **Consent and PII:** honor consent signals at collection; keep only pseudonymous IDs
  (hashed emails for activation, never raw PII in the semantic layer).
- **Lineage:** catalog (Dataplex / Purview) lineage from export to dashboard for audit of
  KPI definitions.
- **Secrets:** warehouse service-account keys and ad-platform API tokens in a secret
  manager / Key Vault; the BI tool holds only its connection credential.

## Scalability and cost

- Analytics exports are large: always prune by date partition / table suffix; set a
  maximum bytes billed per query; partition and cluster derived tables.
- Precompute attribution once per day and store all models side by side; model switching
  then costs nothing extra at query time.
- Cache dashboards on a datagroup tied to export arrival rather than a fixed TTL.

## When to use / trade-offs

| Use it when | Think twice when |
|---|---|
| Budget decisions span several paid channels | One channel only: platform-native reporting may be enough |
| Need ROAS/CAC next to on-site behavior | Ad platforms' own conversion counts are contractually required (they will differ from rules-based attribution) |
| Want transparent, explainable attribution | Expecting causal answers: rules-based models are not incrementality tests; pair with experiments or MMM |
