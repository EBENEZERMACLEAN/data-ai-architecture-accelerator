# ADR-001 — Gold layer as Kimball star schemas

| Field | Value |
|---|---|
| Status | Accepted |
| Date | 2026-12-13 |
| Decision makers | Data architect (me) |
| Related | [data-model/README.md](../../data-model/README.md) · showcase [ADR-001 — Modeling approach per layer](https://github.com/EBENEZERMACLEAN/dimensional-modeling-dbt-fabric/blob/main/docs/adr/ADR-001-modeling-approach-per-layer.md) |
| Supersedes / Superseded by | — |

First applied to: transport sector — [data-model/sectors/transport/](../../data-model/sectors/transport/)

## Context and problem

The accelerator builds a data platform for any target client, whatever sector `client.yaml` selects. Its gold layer is
what every consumer reads: Power BI reports, the SQL data agent and, later, Fabric. We need one gold shape that serves
any client in any sector, so that a new client or a new sector never requires a new modeling approach.

Forces at play:

- **Power BI semantic models**: a dimension table filters and groups, a fact table summarizes
- **SQL data agent (`ai/`)**: the agent queries the gold layer in SQL and must generate simple, predictable queries
- **Fabric port in Direct Lake (`fabric/`, planned)**: the semantic model reads the gold Delta tables as they are, with
  no Power Query step to reshape them
- **Several sectors on one pipeline**: the same code, tests, generic dimensions (date, time of day) and modeling
  patterns must serve every sector
- **Fast demos**: a demonstration must be ready quickly for each target company

Transport is the first sector built with this decision. It is an example, not part of the problem.

## Options considered

Each option is assessed against the forces above.

### Option 1 — Kimball star schemas (one fact table per business process, conformed dimensions)

- **Pros**:
  - Matches how Power BI works: dimensions on the "one" side filter, facts on the "many" side summarize
  - Conformed dimensions are built once within a sector's bus matrix and shared by its processes (e.g. in transport,
    `dim_member` and `dim_date` are shared by rentals and monthly subscriptions, which gives total revenue per member).
    Generic dimensions (date, time of day) are reused by every new sector
  - The data agent writes one pattern: one fact table, a few joins on surrogate keys, `GROUP BY` on dimension columns
  - The gold tables already have the shape Direct Lake needs, so the semantic model maps one table to one Delta table
  - A demo for a new company only needs the sector's stars and synthetic data: the Power BI and agent patterns stay the
    same
- **Cons**:
  - More upfront design: grain per process, conformed dimensions, surrogate keys
  - SCD type 2 loads (e.g. a customer dimension, `dim_member` in transport) to build and test
  - Questions that span two processes require a drill-across (two facts, shared dimensions)

### Option 2 — One Big Table (OBT) per report

- **Pros**:
  - No joins: the simplest SQL for the data agent and for ad hoc queries
  - Fast to build for a single report or a single demo
- **Cons**:
  - Mixes dimension and fact columns in one table, which Power BI guidance advises against: filtering, role-playing
    dates and SCD type 2 versions become awkward
  - No conformed dimensions: each OBT copies its attributes, so a new sector or process starts over and cross-process
    measures need fragile joins between OBTs
  - Any dimension change rewrites every OBT, and wide, repeated columns use more memory in Direct Lake

### Option 3 — Normalized gold layer (3NF)

- **Pros**:
  - No redundancy, strong integrity, easy updates
  - Close to the source structures
- **Cons**:
  - Many tables and relationships in Power BI (snowflaked dimensions), more complex DAX and slower queries
  - The data agent must chain many joins, which raises the risk of wrong SQL
  - Direct Lake would need either many tables in the model or SQL views to rebuild stars (Direct Lake falls back to
    DirectQuery on SQL views), which moves the modeling work back into the semantic model
  - Conformed dimensions are not explicit, so reuse across sectors is not guaranteed
  - Slowest path to a demo: each semantic model has to rebuild the stars itself

## Decision

**Option 1**: the gold layer of every sector is modeled as Kimball star schemas (one fact table per business process,
conformed dimensions shared through the sector's bus matrix, e.g. the
[transport bus matrix](../../data-model/sectors/transport/bus-matrix.md)).

It is the only option that serves all five forces at once: it is the shape Power BI semantic models are designed for,
the data agent queries a predictable structure, Direct Lake reads the gold tables without reshaping, generic
dimensions and modeling patterns let several sectors share one pipeline, and each new demo reuses the same patterns. The extra design and
SCD type 2 load work is accepted because it is done once and reused by every sector.

Source: [Understand star schema and the importance for Power BI](https://learn.microsoft.com/power-bi/guidance/star-schema)
(Microsoft Learn).

## Consequences and trade-offs

- **Easier**:
  - Building Power BI semantic models: one-to-many relationships from dimensions to facts, simple measures
  - Adding a sector: reuse the generic dimensions and patterns, then design its conformed dimensions in its own bus
    matrix
  - Grounding the data agent: the star and its descriptions are the context it needs
  - Porting to Fabric: the stars become Delta tables read directly by Direct Lake
  - Preparing a demo: select the sector in `client.yaml`, then reuse the same semantic model and agent patterns
- **Harder or more expensive**:
  - Designing the grain and the conformed dimensions before the first report
  - Loading and testing SCD type 2 dimensions and surrogate keys on DuckDB and Fabric
  - Keeping a sector copied from a showcase in step with it (e.g. transport: copied by pull request, citing the
    showcase commit)
- **Accepted**:
  - Some redundancy in dimensions (denormalized attributes)
  - A few joins per query, compared with an OBT
  - Cross-process questions need a drill-across instead of a single table

## Confidence level

**Medium-high.** Star schemas are the approach recommended by Microsoft for Power BI and the first sector (transport)
is already designed, but the data agent and the Direct Lake port have not been built yet.

We would revisit this decision if:

- The data agent answers too many questions wrongly on the star and a flatter shape proves clearly better (an OBT view
  derived from the star would be tried first, recorded in a new ADR)
- Direct Lake constraints on Fabric (table size, guardrails, unsupported features) force a different gold shape
- A new sector cannot reuse the generic dimensions and patterns, so the approach no longer pays off

Append-only: this ADR is never edited once accepted. A new ADR supersedes it.
