# peterson1977

Quarto reports, RevealJS slide summaries, and structured datasets for the Isle Royale wolf–moose ecosystem, covering Rolf O. Peterson (1977) and the long-term pack record (1959–2026).

## Reports & Presentations

- [**Peterson (1977) Summary Deck**](peterson-1977.qmd): Quarto RevealJS presentation summarizing Rolf O. Peterson (1977), *Wolf Ecology and Prey Relationships on Isle Royale* (styled with [`custom.scss`](custom.scss)).
- [**Isle Royale Wolf Pack Report**](wolf_pack_report.qmd): Standalone Quarto HTML report covering pack history, territory sizes, composition, movement, predation, mortality, environmental shocks, self-organized criticality, and hex-grid modelling notes, with TOC and verified external links/DOIs.
- [**Isle Royale Case Study Guide**](isle_royale/isle_royale.md): Technical case-study notes for the `ewing` predator–prey model.
- [**Documentation Overview**](docs.md): Links to companion `ewing` package guides and vignettes.

## Structured Data

Extracted CSV tables in [`data/`](data/):

- [`data/pack_timeline.csv`](data/pack_timeline.csv): Named packs, events, and island totals (1959–2026).
- [`data/territory_sizes.csv`](data/territory_sizes.csv): 1971–74 West and East Pack winter ranges, hex-cell equivalents, and daily travel.
- [`data/winter_travel.csv`](data/winter_travel.csv): Historical winter travel distances in km/day and hex cell widths.
- [`data/population_selected_years.csv`](data/population_selected_years.csv): Selected winter wolf and moose counts (1959–2026).
- [`data/quantitative_values.csv`](data/quantitative_values.csv): Consolidated table of quantitative pack, territory, movement, predation, mortality, and environment parameters.

Additional census series:

- [`isle_royale/wolf_moose.csv`](isle_royale/wolf_moose.csv): Annual wolf and moose winter counts (1980–2019).

## Figures & Prompts

- [`images/`](images/): Figures from Peterson (1977) (`fig01`–`fig79`) and the wolf pack report (`wolf_pack_fig1_population_1959_2026.png`, `wolf_pack_fig2_yearly_log_changes.png`).
- [`chats/draw_figures.md`](chats/draw_figures.md): Concise prompts for regenerating the wolf pack report figures (and optional companion charts) from the CSV files.

## Rendering Locally

```bash
quarto render peterson-1977.qmd
quarto render wolf_pack_report.qmd
```

Source PDFs (`*.pdf`) are gitignored. See [`AGENTS.md`](AGENTS.md) for repository conventions and verification checks.
