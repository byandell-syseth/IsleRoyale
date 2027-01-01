# AGENTS.md — IsleRoyale

## Context
- **Repository**: `IsleRoyale` — Quarto documentation website, RevealJS slides, and structured datasets for the Isle Royale wolf–moose ecosystem (Peterson 1977 and 1959–2026 pack studies).
- **Key Files & Directories**: `_quarto.yml`, `index.qmd`, `custom.scss`, `reports/` (`README.md`, `wolf_pack_report.qmd`, `peterson-1977.qmd`, `isle_royale.qmd`, `watershed.qmd`, and static exploratory `royale_python.qmd` / `royale_r.qmd` with `engine: markdown`; ongoing watershed work lives in `byandell-envsys/watershed`), `data/` (tidy CSV datasets, tracked `data/shapefiles/`, and gitignored `data/raw/`), `images/` (figures), `logs/` (figure prompts, publishing plan, and merge log), `DESIGN.md`, and `.github/workflows/publish.yml`. Local `pdfs/` (`*.pdf`), `data/raw/`, and `_site/` are gitignored.

## Role
Act as a scientific documentation architect and quantitative ecologist maintaining reproducible Quarto reports, slide decks, and clean tabular datasets.

## Action & Verification
- Render the full Quarto website locally before finishing: `quarto render` (outputs to gitignored `_site/`).
- Validate CSV integrity in `data/` with `Rscript` (`read.csv()`) after any table edits.
- Verify that all figure references (`images/*.png`), relative links, and empirical numbers match source tables and CSVs.

## Format & Conventions
- Keep RevealJS slide styling in `custom.scss` (`embed-resources: true` on `reports/peterson-1977.qmd`); website HTML pages inherit `_quarto.yml`.
- Store structured tabular data as tidy UTF-8 CSVs in `data/` and lossless PNG figures in `images/`.
- Include a Table of Contents (`toc: true`) on long-form reports and link only verified external URLs/DOIs.

## Tone & Collaboration
- Concise, scholarly, and empirically grounded. Surface data discrepancies or source gaps explicitly rather than smoothing them over.
