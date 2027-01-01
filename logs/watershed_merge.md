# Watershed Exploration Merge Log (`byandell-envsys/isleRoyale` → `byandell-syseth/IsleRoyale`)

Record of consolidating the earlier exploratory repository [`byandell-envsys/isleRoyale`](https://github.com/byandell-envsys/isleRoyale) (`4723316`) into [`byandell-syseth/IsleRoyale`](https://github.com/byandell-syseth/IsleRoyale) and closing out the original repository as a read-only archive.

## Provenance & Downstream Tracing

- **Source repository**: [`byandell-envsys/isleRoyale`](https://github.com/byandell-envsys/isleRoyale) (commit `4723316`), archived read-only after migration.
- **Target repository**: [`byandell-syseth/IsleRoyale`](https://github.com/byandell-syseth/IsleRoyale) (renamed from `byandell-syseth/peterson1977`).
- **Ongoing watershed/hex-grid repository**: [`byandell-envsys/watershed`](https://github.com/byandell-envsys/watershed) — the hexagonal-grid and watershed exploration started in `isleRoyale` evolved into this standalone repository.

## Decisions

- **Folder structure**: Folded all migrated exploration into `reports/` (`reports/watershed.qmd`, `reports/royale_python.qmd`, `reports/royale_r.qmd`) alongside existing reports, indexed via `reports/README.md`, and linked to [`byandell-envsys/watershed`](https://github.com/byandell-envsys/watershed).
- **Quarto publishing**: Published all three pages under a **Watershed** navbar dropdown in `_quarto.yml`. Both code notebooks use `engine: markdown` and `execute: enabled: false` so GitHub Actions renders them via Pandoc without requiring Python (`landmapy`, `geohexgrid`, `h3`) or R (`dggridR`, `sf`) installations.
- **Git history**: Clean file migration with provenance recorded in the commit message and this log, preserving the original commit history in the archived `byandell-envsys/isleRoyale` repository.
- **License**: Consolidated all migrated files under `IsleRoyale`'s MIT license (replacing the source repository's GPL-3.0).
- **Close-out**: Added an archive/deprecation notice to `byandell-envsys/isleRoyale/README.md` and archived the repository as read-only on GitHub.

## File Mapping & Conflict Resolutions

| Source (`byandell-envsys/isleRoyale`) | Destination (`byandell-syseth/IsleRoyale`) | Notes |
| :--- | :--- | :--- |
| `README.md` | `reports/watershed.qmd` | Avoided root `README.md` conflict; converted to a Quarto report preserving all curated ethology, NOAA shoreline, and hex-grid links and embedded overlay PNGs. |
| `royale.qmd` | `reports/royale_python.qmd` | Disambiguated from `reports/isle_royale.qmd`; updated shapefile/image paths; added `engine: markdown` + `execute: enabled: false`. |
| `royale.Rmd` | `reports/royale_r.qmd` | Converted to Quarto `.qmd` with `engine: markdown` + `execute: enabled: false`; updated path to `../data/shapefiles/isleroyale.shp`. |
| `royale.R` | *(dropped)* | 4-line snippet already duplicated in `royale_r.qmd`. |
| `Superior.png` | `images/lake_superior.png` | Standardized filename under `images/`. |
| `isle_royale.png` | `images/isle_royale_hexgrid.png` | Disambiguated from `images/isle_royale_census_1980_2019.png`. |
| `data/isleroyale.{cpg,dbf,prj,shp,shx}` | `data/shapefiles/` | ~148 KB extracted island polygon; tracked in Git for reproducibility. |
| `data/N45W090*` | `data/raw/` (gitignored) | ~32 MB NOAA shoreline tile ([InPort 60812](https://inport.nmfs.noaa.gov/inport/item/60812)); kept local-only via `.gitignore`. |
| `LICENSE`, `.gitignore` | *(kept `IsleRoyale` versions)* | Kept MIT license; extended `.gitignore` with `data/raw/`, `*.zip`, `*.Rproj`. |
| `royale.html`, `royale_files/`, `.Rhistory`, `*.Rproj` | *(discarded)* | Ephemeral build and IDE artifacts. |
