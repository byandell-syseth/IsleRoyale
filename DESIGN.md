# Repository Design Audit — `IsleRoyale`

## Archetype Summary

- **Classification**: **Documentation (Quarto Website)** — graduated from a Simple report repository to a standalone multi-format Quarto site published to GitHub Pages.
- **Primary Outputs**: HTML long-form report (`reports/wolf_pack_report.qmd`), RevealJS slide deck (`reports/peterson-1977.qmd` + `custom.scss`), ecological case study (`reports/isle_royale.qmd`), and published design/prompt logs (`DESIGN.md`, `logs/`).

## Annotated Folder Layout

```text
IsleRoyale/
├── _quarto.yml                 # Quarto website config (output-dir: _site)
├── index.qmd                   # Site landing page
├── custom.scss                 # RevealJS presentation theme
├── reports/                    # Content Quarto documents & index
│   ├── README.md               # Folder index of reports, slides, and watershed notebooks
│   ├── wolf_pack_report.qmd    # Isle Royale wolf pack report (HTML + TOC)
│   ├── peterson-1977.qmd       # Peterson (1977) RevealJS slide deck
│   ├── isle_royale.qmd         # Isle Royale ewing case study & census figure
│   ├── watershed.qmd           # Watershed & hex-grid references + overlay PNGs (→ byandell-envsys/watershed)
│   ├── royale_python.qmd       # Python landmapy/geohexgrid/h3 notebook (engine: markdown)
│   └── royale_r.qmd            # R dggridR/sf hex-grid notebook (engine: markdown)
├── data/                       # Tidy UTF-8 CSV datasets (6 files) + shapefiles/ (tracked) + raw/ (gitignored)
├── images/                     # Monograph, report, and census PNG figures
├── logs/                       # Figure-generation prompts and publishing plan
├── pdfs/                       # Local-only source PDFs (gitignored)
├── .github/workflows/
│   └── publish.yml             # GitHub Actions Quarto render → GitHub Pages
├── AGENTS.md                   # Project-scoped AI assistant rules (CRAFT)
├── DESIGN.md                   # This architecture & boundary audit
├── README.md                   # Repository overview & local build commands
└── .gitignore                  # Excludes pdfs/, *.pdf, and ephemeral build outputs
```

## Deployment & Build-Output Boundaries

- **Source vs. Build Separation**: Compiled outputs (`_site/`, `.quarto/`, `*_files/`, standalone `*.html`) are gitignored on `main` and built cleanly in GitHub Actions (`.github/workflows/publish.yml`).
- **GitHub Pages `.nojekyll`**: Created in `_site/.nojekyll` during the CI build so Quarto static assets and RevealJS libraries serve without Jekyll interference.
- **Source PDF & Raw Geospatial Boundary**: Large reference PDFs (`pdfs/peterson-1977.pdf`, `pdfs/wolf_pack_report.pdf`) and raw NOAA shoreline downloads (`data/raw/N45W090*`) remain local-only via `.gitignore` and are never committed or published. The extracted Isle Royale polygon (`data/shapefiles/isleroyale.*`, ~148 KB) is tracked for reproducibility.
- **Static Data Resources**: `data/*.csv` is declared in `_quarto.yml` (`project: resources:`) so downloadable CSV links resolve on the published site.

## AI & `.agents` Metadata Fit

- **Root `AGENTS.md`**: Concise (~21 lines), aligned to the Documentation (Quarto) archetype, naming exact local verification commands (`quarto render`, `Rscript` CSV checks) without duplicating user-global rules.
- **No Local-Only Leaks**: No local IDE/agent override files (`.claude/`, `.Rproj.user/`) are tracked; `.gitignore` blocks session, PDF, and cache artifacts.

## Next Steps

- Enable **GitHub Pages → Source: GitHub Actions** in repository settings after pushing `.github/workflows/publish.yml`.
- If the full 66-year combined winter count series (`1959–2026`) is added later to `data/`, link it from `reports/wolf_pack_report.qmd` and `logs/draw_figures.md`.
