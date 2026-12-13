# data-ai-architecture-accelerator

> Résumé (FR) : accélérateur d'architecture Data & IA réutilisable, adaptable à chaque client par un fichier `client.yaml` : ingestion de fichiers bruts, nettoyage en trois couches (bronze, silver, gold), tableau de bord Power BI sur la couche gold et agent IA en lecture seule. Local d'abord (DuckDB + dbt), puis portage sur Microsoft Fabric. Statut : en construction.

**Status:** work in progress. All data is synthetic (see `DATA.md`).

## Context and problem
_To be completed._
## Architecture diagram
_To be completed._
## Design choices and ADRs
Gold layer modeled as Kimball star schemas: [data model](data-model/README.md) (conceptual, logical and physical levels) and [ADR-001](docs/adr/ADR-001-gold-kimball-star.md).
## Step-by-step deployment
_To be completed._
## Data used
See `DATA.md` (100% synthetic, fictional client, classification).
## Results and screenshots
_To be completed._
## What I would do in production
_To be completed._
## Responsible development
Security and data rules: `SECURITY.md`, `DATA.md`, `AGENTS.md`.
## License
MIT — see `LICENSE`.

**AI assistance:** AI used for setup steps and file templates; every file reviewed and committed by me.
