# Analytics Architecture Gallery

Seven reference architectures for modern analytics platforms - Microsoft Fabric,
lakehouse, medallion, enterprise reporting, marketing, customer and financial analytics -
each with a diagram, component descriptions, data flow, security and governance,
scalability and cost notes, and when-to-use trade-offs.

> **Portfolio reference material.** These are generic reference designs written by
> Neeraj Rawat (AI-Driven Data & Analytics Architect and Microsoft Fabric Specialist,
> 8+ years in BI and analytics engineering). They are not diagrams of any employer's or client's systems, and
> no figures in them describe a real deployment. Hands-on implementations built on public
> Kaggle datasets live in the sibling repositories linked below.

Author: **Neeraj Rawat** · AI-Driven Data & Analytics Architect · Microsoft Fabric Specialist · [Portfolio site](https://rawatneeraj005.github.io/) · [All projects](https://github.com/RawatNeeraj005)

## Gallery

| # | Architecture | Best for |
|---|---|---|
| 1 | [Microsoft Fabric Analytics Platform](diagrams/01-microsoft-fabric-analytics-platform.md) | One SaaS platform from ingestion to Power BI on OneLake |
| 2 | [Lakehouse Architecture](diagrams/02-lakehouse-architecture.md) | Open table formats serving BI, SQL, streaming and ML from one copy |
| 3 | [Medallion Architecture](diagrams/03-medallion-architecture.md) | Layer contracts, data-quality gates, metadata-driven onboarding |
| 4 | [Enterprise Reporting Platform](diagrams/04-enterprise-reporting-platform.md) | Certified semantic models delivered to internal and external audiences |
| 5 | [Marketing Analytics Platform](diagrams/05-marketing-analytics-platform.md) | Attribution, ROAS, CAC and funnel analysis |
| 6 | [Customer Analytics Platform](diagrams/06-customer-analytics-platform.md) | Identity resolution, Customer 360, CLV, churn and segments |
| 7 | [Financial Analytics Platform](diagrams/07-financial-analytics-platform.md) | GL-reconciled P&L, balance sheet, budget vs actual, multi-currency |

### 1. Microsoft Fabric Analytics Platform
[![Microsoft Fabric Analytics Platform](diagrams/svg/01-microsoft-fabric-analytics-platform.svg)](diagrams/01-microsoft-fabric-analytics-platform.md)

### 2. Lakehouse Architecture
[![Lakehouse Architecture](diagrams/svg/02-lakehouse-architecture.svg)](diagrams/02-lakehouse-architecture.md)

### 3. Medallion Architecture
[![Medallion Architecture](diagrams/svg/03-medallion-architecture.svg)](diagrams/03-medallion-architecture.md)

### 4. Enterprise Reporting Platform
[![Enterprise Reporting Platform](diagrams/svg/04-enterprise-reporting-platform.svg)](diagrams/04-enterprise-reporting-platform.md)

### 5. Marketing Analytics Platform
[![Marketing Analytics Platform](diagrams/svg/05-marketing-analytics-platform.svg)](diagrams/05-marketing-analytics-platform.md)

### 6. Customer Analytics Platform
[![Customer Analytics Platform](diagrams/svg/06-customer-analytics-platform.svg)](diagrams/06-customer-analytics-platform.md)

### 7. Financial Analytics Platform
[![Financial Analytics Platform](diagrams/svg/07-financial-analytics-platform.svg)](diagrams/07-financial-analytics-platform.md)

---

## Executive Summary

Architecture decisions are where analytics platforms succeed or fail: the same tools can
produce a governed platform or a sprawl of duplicated models. This gallery documents the
patterns I use, with each diagram drawn twice - as Mermaid (renders on GitHub, easy to
edit in a pull request) and as a clean SVG for slides and the portfolio site - and paired
with the operational detail reviewers ask about: security, lineage, secrets, cost and
when not to use the pattern.

## Business Problem

Teams evaluating or modernizing an analytics platform usually need answers to the same
questions:

- Which layers do we need, and what contract does each layer give its consumers?
- Where do security controls live (workspace roles, RLS/OLS, catalog grants), and how are
  secrets and lineage handled?
- What drives cost, and what scales badly?
- When is a pattern overkill?

Each page answers these for one pattern, so the gallery works as a starting point for
design reviews and architecture decision records.

## Architecture

How the seven patterns relate:

```mermaid
flowchart TB
    LH["2. Lakehouse<br/>storage + engines"] --> MED["3. Medallion<br/>layer contracts"]
    FAB["1. Microsoft Fabric<br/>platform implementation"] --> MED
    MED --> ERP["4. Enterprise Reporting<br/>certified semantic models"]
    MED --> MKT["5. Marketing Analytics"]
    MED --> CUS["6. Customer Analytics"]
    MED --> FIN["7. Financial Analytics"]
    ERP -. delivery patterns reused by .-> MKT
    ERP -. delivery patterns reused by .-> CUS
    ERP -. delivery patterns reused by .-> FIN
```

Patterns 2 and 3 are foundations, pattern 1 is a concrete platform that implements them,
pattern 4 is the delivery layer, and patterns 5 to 7 are domain solutions on top.

## Data Engineering Design

Principles that recur across the diagrams:

- **Contracts between layers:** bronze = as received; silver = typed, deduplicated,
  one row per key (or per key and validity); gold = star schemas with persisted surrogate
  keys and a conformed date dimension.
- **Metadata-driven ingestion:** a control table lists sources, keys, load mode and
  watermarks; onboarding a table is a configuration change reviewed in a PR.
- **Idempotent, incremental loads:** MERGE by business key + content hash, watermarks or
  change feeds; full reloads only for backfills.
- **Quality gates:** row counts, key uniqueness, null checks, freshness and reconciliation
  totals block publication instead of only alerting.
- **Semantic layer as the product:** shared, certified models with measures defined once;
  thin reports on top.

## Data Model

The domain diagrams use star schemas at explicit grains, for example:

| Domain | Core facts (grain) | Conformed dimensions |
|---|---|---|
| Marketing | session, conversion x touchpoint, date x channel | date, channel, campaign, device, geography |
| Customer | order line, ticket, event; customer snapshot (month) | customer (SCD2), date, product, region |
| Finance | journal line, budget line (version x period), FX rate (currency x period) | account, entity, cost center, fiscal calendar |

## Implementation

### Implementation Guide

1. Pick the page closest to your scenario and copy its Mermaid block into your design
   document or ADR; adjust node names to your systems.
2. Use the SVG in `diagrams/svg/` for slides. Files are plain SVG (no external fonts,
   scripts or images), designed for light backgrounds, 1280 px wide with a `viewBox`, so
   they scale cleanly.
3. Work through the page's Security and governance and Scalability and cost sections as a
   review checklist; record deviations as decisions.
4. For hands-on examples, see the implementation repositories:
   - [fabric-retail-analytics](https://github.com/RawatNeeraj005/fabric-retail-analytics) and
     [fabric-transportation-analytics](https://github.com/RawatNeeraj005/fabric-transportation-analytics) (patterns 1, 3)
   - [looker-marketing-analytics](https://github.com/RawatNeeraj005/looker-marketing-analytics) (pattern 5)
   - [customer-360-analytics](https://github.com/RawatNeeraj005/customer-360-analytics) (pattern 6)
   - [financial-performance-analytics](https://github.com/RawatNeeraj005/financial-performance-analytics) (pattern 7)

## KPIs

Platform health KPIs worth tracking for any of these architectures (definitions, not
measured values):

| KPI | Definition |
|---|---|
| Data freshness SLA attainment | % of gold tables refreshed within their SLA window per day |
| Pipeline success rate | successful runs / total runs (excluding manual cancels), 30-day rolling |
| Data-quality pass rate | rows passing DQ rules / rows processed, per layer |
| Certified content share | report views on certified models / all report views |
| Capacity utilization | peak and average compute utilization vs purchased capacity; throttling minutes |
| Cost per query / per user | platform cost / queries (or monthly active users) |
| Time to onboard a source | days from request to first gold table in production |

## Business Value/Impact

What applying these patterns is meant to enable (expected outcomes, not measured
results): one definition per KPI across teams, faster and safer onboarding of new
sources through configuration, security reviewed once at the platform level rather than
per report, and predictable cost because the main cost drivers are designed in rather
than discovered.

## Lessons Learned

- Draw the governance band first. Workspace roles, RLS, lineage and secrets are
  cheaper to design than to retrofit.
- A layer without a contract is just another copy of the data.
- Persist surrogate keys; regenerating them on reload silently breaks relationships and
  bookmarks.
- Spend, budget and other "plan" data must meet actuals at a conformed grain, never at
  the transaction grain.
- Every pattern needs a "when not to use" section; it is the part reviewers trust most.

## Dataset Information

This repository contains architecture documentation only and uses no dataset.
- **Kaggle slug:** not applicable.
- **URL:** not applicable (https://www.kaggle.com/datasets/ is used by the sibling
  implementation repositories, each of which documents its own Kaggle dataset, licence
  note "see Kaggle page" and synthetic sample).

## Repository Structure

```
architecture-gallery/
├── README.md                     # this gallery index
├── diagrams/
│   ├── 01-microsoft-fabric-analytics-platform.md
│   ├── 02-lakehouse-architecture.md
│   ├── 03-medallion-architecture.md
│   ├── 04-enterprise-reporting-platform.md
│   ├── 05-marketing-analytics-platform.md
│   ├── 06-customer-analytics-platform.md
│   ├── 07-financial-analytics-platform.md
│   └── svg/                      # one hand-authored SVG per diagram (light background)
├── screenshots/README.md         # optional rendered previews to capture
├── LICENSE
└── .gitignore
```

Validation: every Mermaid block was rendered with `@mermaid-js/mermaid-cli` 11.4.2 and every
SVG was parsed as XML and rendered in headless Chrome to check layout and text fit.

---
<sub>Part of <b>Neeraj Rawat's</b> data & AI portfolio. Hands-on implementations live on <a href="https://github.com/RawatNeeraj005">RawatNeeraj005</a>; flagship reference architectures (Microsoft Fabric, AI conversational BI, manufacturing, AWS) live on <a href="https://github.com/NeerajRawatDataAnalyst">NeerajRawatDataAnalyst</a>. All datasets in this repository are synthetic or public samples; no employer or client data is used.</sub>
