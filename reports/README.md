# Reports & Presentations (`reports/`)

Quarto reports, RevealJS slide decks, and geospatial exploration notebooks published to the [`IsleRoyale`](../index.qmd) website.

## Ecological Reports & Presentations

- [**Isle Royale Wolf Pack Report**](wolf_pack_report.qmd) — Long-form synthesis of pack history (1959–2026), territory sizes, composition, winter movement, predation, mortality, environmental shocks, self-organized criticality, and hex-grid modelling notes.
- [**Peterson (1977) Summary Deck**](peterson-1977.qmd) — RevealJS slide presentation summarizing Rolf O. Peterson (1977), *Wolf Ecology and Prey Relationships on Isle Royale* (styled with `../custom.scss`).
- [**Isle Royale Case Study Guide**](isle_royale.qmd) — Technical case-study notes and 1980–2019 empirical census benchmark for the `ewing` predator–prey model.

## Watershed & Hex-Grid Exploration

Migrated from the archived [`byandell-envsys/isleRoyale`](https://github.com/byandell-envsys/isleRoyale) repository; ongoing watershed and hexagonal-grid tooling continues in [`byandell-envsys/watershed`](https://github.com/byandell-envsys/watershed):

- [**Watershed & Hexagonal Grid Overview**](watershed.qmd) — Curated ethology, NOAA shoreline, and hexagonal-grid references (`HUC`, `EMAP`, `dggridR`, `geohexgrid`, `h3`) with overlay figures.
- [**Python Watershed Exploration**](royale_python.qmd) — Extracting the Isle Royale HUC polygon (`041800000101`) and testing `geohexgrid` / `h3` (static `engine: markdown`).
- [**R Hex-Grid Exploration**](royale_r.qmd) — Hexagonal grid overlays on `../data/shapefiles/isleroyale.shp` using `dggridR` and `sf` (static `engine: markdown`).
