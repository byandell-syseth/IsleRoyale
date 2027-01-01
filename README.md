# IsleRoyale

Quarto website, RevealJS slide summary, and structured datasets for the Isle Royale wolf–moose ecosystem, covering Rolf O. Peterson (1977) and the long-term pack record (1959–2026).

Published via GitHub Actions (`.github/workflows/publish.yml`) from `_quarto.yml` to GitHub Pages.

## Reports & Presentations

- [**Site Home**](index.qmd): Landing page indexing all reports, datasets, logs, and companion `ewing` links.
- [**Isle Royale Wolf Pack Report**](reports/wolf_pack_report.qmd): Quarto HTML report covering pack history, territory sizes, composition, movement, predation, mortality, environmental shocks, self-organized criticality, and hex-grid modelling notes, with TOC and verified external links/DOIs.
- [**Peterson (1977) Summary Deck**](reports/peterson-1977.qmd): Quarto RevealJS presentation summarizing Rolf O. Peterson (1977), *Wolf Ecology and Prey Relationships on Isle Royale* (styled with [`custom.scss`](custom.scss)).
- [**Isle Royale Case Study Guide**](reports/isle_royale.qmd): Quarto case-study guide and 1980–2019 empirical census benchmark figure for the `ewing` predator–prey model.
- [**Watershed & Hex-Grid Exploration**](reports/watershed.qmd): Earlier Python ([`reports/royale_python.qmd`](reports/royale_python.qmd)) and R ([`reports/royale_r.qmd`](reports/royale_r.qmd)) geospatial/hex-grid exploration migrated from [`byandell-envsys/isleRoyale`](https://github.com/byandell-envsys/isleRoyale); ongoing work continues in [`byandell-envsys/watershed`](https://github.com/byandell-envsys/watershed). See [`reports/README.md`](reports/README.md) for the full report index.

## Structured Data (`data/`)

- [`data/pack_timeline.csv`](data/pack_timeline.csv): Named packs, events, and island totals (1959–2026).
- [`data/territory_sizes.csv`](data/territory_sizes.csv): 1971–74 West and East Pack winter ranges, hex-cell equivalents, and daily travel.
- [`data/winter_travel.csv`](data/winter_travel.csv): Historical winter travel distances in km/day and hex cell widths.
- [`data/population_selected_years.csv`](data/population_selected_years.csv): Selected winter wolf and moose counts (1959–2026).
- [`data/quantitative_values.csv`](data/quantitative_values.csv): Consolidated table of quantitative pack, territory, movement, predation, mortality, and environment parameters.
- [`data/wolf_moose.csv`](data/wolf_moose.csv): Annual wolf and moose winter counts (1980–2019).
- [`data/shapefiles/`](data/shapefiles/): Extracted Isle Royale polygon shapefile (`isleroyale.shp` and sidecars) used by `reports/royale_*.qmd`. Large NOAA shoreline tiles (`N45W090*`) remain local-only under gitignored `data/raw/`.

## Figures, Design & Logs

- [`images/`](images/): Monograph figures (`fig01`–`fig79`), wolf pack report figures (`wolf_pack_fig1_population_1959_2026.png`, `wolf_pack_fig2_yearly_log_changes.png`), and the 1980–2019 census benchmark (`isle_royale_census_1980_2019.png`).
- [`DESIGN.md`](DESIGN.md): Repository architecture and deployment boundary audit.
- [`logs/draw_figures.md`](logs/draw_figures.md): Generalized prompts for regenerating report figures from `data/*.csv`.
- [`logs/quarto_pages.md`](logs/quarto_pages.md): Plan for organizing and publishing this Quarto site on GitHub Pages.
- [`logs/watershed_merge.md`](logs/watershed_merge.md): Provenance and file-mapping log for merging `byandell-envsys/isleRoyale` into `reports/`.

## Rendering Locally

```bash
quarto render
```

The rendered website is written to `_site/` (gitignored). Local reference PDFs live in `pdfs/` (gitignored). See [`AGENTS.md`](AGENTS.md) for repository conventions and verification checks.
