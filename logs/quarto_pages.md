# GitHub Pages Publishing Plan (`peterson1977`)

Plan to graduate `peterson1977` from a Simple repository to a cleanly organized Quarto Documentation website published automatically to GitHub Pages.

## Decisions

- **Deployment**: GitHub Actions CI rendering `_quarto.yml` to `_site/` (gitignored) and deploying via `actions/deploy-pages` (`.github/workflows/publish.yml`).
- **Folder Architecture**:
  - Root holds site config and entry points (`_quarto.yml`, `index.qmd`, `custom.scss`, `DESIGN.md`, `AGENTS.md`, `README.md`).
  - `reports/` holds all content Quarto documents (`reports/wolf_pack_report.qmd`, `reports/peterson-1977.qmd`, `reports/isle_royale.qmd`).
  - `data/` holds all structured CSV datasets (including `data/wolf_moose.csv`, migrated from the retired `isle_royale/` folder).
  - `images/` holds monograph, report, and census figures (including `images/isle_royale_census_1980_2019.png` generated from `data/wolf_moose.csv`).
  - `logs/` holds figure-generation prompts (`logs/draw_figures.md`) and this publishing plan (`logs/quarto_pages.md`), published under the **Design & Logs** navbar menu alongside `DESIGN.md`.
  - `pdfs/` holds local-only source PDFs (`pdfs/peterson-1977.pdf`, `pdfs/wolf_pack_report.pdf`), excluded from Git via `.gitignore`.
- **Retired Legacy Artifacts**:
  - Folded `docs.md` companion `ewing` links into `index.qmd` and removed `docs.md`.
  - Retired `isle_royale/` by moving `wolf_moose.csv` → `data/wolf_moose.csv` and converting `isle_royale.md` → `reports/isle_royale.qmd` with an embedded dual-axis census figure.
- **Architecture Audit**: Maintain `DESIGN.md` using the `repo-design-audit` skill.

## Implementation Phases

1. **Folder Restructuring & Hygiene (`repo-design-audit`)**:
   - Move `chats/draw_figures.md` → `logs/draw_figures.md` and record plan in `logs/quarto_pages.md`.
   - Move `*.pdf` → `pdfs/`, `isle_royale/wolf_moose.csv` → `data/wolf_moose.csv`, and all content `.qmd` reports into `reports/` (converting `isle_royale.md` → `reports/isle_royale.qmd`).
   - Generate `images/isle_royale_census_1980_2019.png` from `data/wolf_moose.csv` and generalize `logs/draw_figures.md` for reusable dual-axis census plots.
   - Update `.gitignore` to keep `pdfs/`, `*.pdf`, `_site/`, `.quarto/`, `*_files/`, and standalone `*.html` out of `main`.
2. **Quarto Website (`_quarto.yml` & `index.qmd`)**:
   - Configure `_quarto.yml` (`project: type: website`, `output-dir: _site`) with navbar links to `index.qmd`, `reports/wolf_pack_report.qmd`, `reports/peterson-1977.qmd` (RevealJS), `reports/isle_royale.qmd`, and a **Design & Logs** dropdown (`DESIGN.md`, `logs/draw_figures.md`, `logs/quarto_pages.md`).
   - Declare `data/*.csv` as site resources so downloadable CSV links work on GitHub Pages.
3. **GitHub Actions Deployment**:
   - Maintain `.github/workflows/publish.yml` using `quarto-dev/quarto-actions/setup`, `quarto render`, `_site/.nojekyll`, `actions/upload-pages-artifact`, and `actions/deploy-pages`.
4. **Metadata Sync & Verification (`agents-craft`, `check-links`)**:
   - Update `DESIGN.md`, `AGENTS.md`, and `README.md` to reflect `reports/`, `data/`, `images/`, `logs/`, and `pdfs/`.
   - Run `quarto render` locally and verify all internal links, figures, and CSVs.
