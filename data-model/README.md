# data-model

> Résumé (FR) : modèle de données de la couche or (gold) de l'accélérateur. La forme est commune à tous les secteurs
> (étoiles Kimball, ADR-001) ; le contenu est propre à chaque secteur, dans sectors/<secteur>/. Premier secteur :
> transport (client fictif Client Démo Mobilité), repris tel quel de la vitrine dimensional-modeling-dbt-fabric (module M2).

## Layout

- Common to every sector: the decision [ADR-001 — Gold layer as Kimball star schemas](../docs/adr/ADR-001-gold-kimball-star.md).
- One folder per sector under `sectors/`, with the same files in each: bus matrix, four-step design, `star.dbml`,
  diagram and `ddl/`.
- Generic templates (empty bus matrix, four-step design) will be extracted to `docs/templates/` with the second sector
  (step P6), once two sectors show what is really common.

## Three levels of the gold model — transport sector

| Level | What it describes | Files |
|---|---|---|
| Conceptual | Business processes, grain, dimensions and facts; no tables | [Bus matrix](sectors/transport/bus-matrix.md), [four-step design](sectors/transport/kimball-design.md) |
| Logical | Tables, columns, primary and foreign keys; engine-independent | [star.dbml](sectors/transport/star.dbml), [diagram](sectors/transport/kimball-star.svg) |
| Physical | The logical model for one engine: data types and constraints (DDL) | [DuckDB](sectors/transport/ddl/gold_star_duckdb.sql); Fabric Warehouse later (step P7) |

Terminology: Merise calls these levels MCD, MLD and MPD. Oracle SQL Developer Data Modeler uses other names: its
"Logical Model" is our conceptual level, and its "Relational Model" is our logical level.

## Origin and updates

- Transport sector copied from the showcase repository
  [dimensional-modeling-dbt-fabric](https://github.com/EBENEZERMACLEAN/dimensional-modeling-dbt-fabric)
  (gold layer, module M2), not redesigned here.
- The star changes in the showcase first; the change is then copied here by a pull request that cites the showcase commit.
- Next step: `client.yaml` will select the sector and drive the synthetic data generator (step P2).
