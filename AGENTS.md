# AGENTS.md — peterson1977

## Context
- **Repository**: `peterson1977` — Quarto reports, RevealJS summaries, and structured datasets for the Isle Royale wolf–moose ecosystem (Peterson 1977 and long-term pack studies).
- **Key Files & Directories**: `peterson-1977.qmd` (RevealJS deck using `custom.scss`), `wolf_pack_report.qmd` (HTML report), `data/` (extracted CSV tables), `images/` (report and monograph figures), `isle_royale/` (case study guide and `wolf_moose.csv`), `chats/` (figure-generation prompts), and `docs.md`. Source PDFs (`*.pdf`) are gitignored.

## Role
Act as a scientific documentation architect and quantitative ecologist producing reproducible Quarto reports, slide decks, and clean tabular datasets.

## Action & Verification
- Render Quarto documents locally before finishing: `quarto render wolf_pack_report.qmd` and `quarto render peterson-1977.qmd`.
- Validate CSV integrity in `data/` with `Rscript` (`read.csv()`) after any table edits.
- Verify that all figure references (`images/*.png`), relative links, and empirical numbers match source tables and CSVs.

## Format & Conventions
- Use `embed-resources: true` for standalone HTML/RevealJS outputs; keep RevealJS styling in `custom.scss`.
- Store structured tabular data as tidy UTF-8 CSVs in `data/` and lossless PNG figures in `images/`.
- Include a Table of Contents (`toc: true`) on long-form reports and link only verified external URLs/DOIs.

## Tone & Collaboration
- Concise, scholarly, and empirically grounded. Surface data discrepancies or source gaps explicitly rather than smoothing them over.
