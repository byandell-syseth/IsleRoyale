# Prompts to Generate Isle Royale Report Figures

Concise, reusable prompts for regenerating figures across [`reports/`](../reports/wolf_pack_report.qmd) from tidy CSV files in [`data/`](../data/wolf_moose.csv) using R (`ggplot2`) or Python (`matplotlib`).

---

## Data Inputs (`data/`)

- [`data/wolf_moose.csv`](../data/wolf_moose.csv): Annual winter wolf and moose census counts (`Year`, `Wolves`, `Moose`), 1980–2019 — used in [`reports/isle_royale.qmd`](../reports/isle_royale.qmd).
- [`data/population_selected_years.csv`](../data/population_selected_years.csv): Selected winter wolf and moose counts (`year`, `wolves`, `moose`), 1959–2026 — subset of the full 66-year combined series (`dsem` 1959–1979 + NPS 1980–2026, gaps at 2021 and 2025) used in [`reports/wolf_pack_report.qmd`](../reports/wolf_pack_report.qmd).
- Additional tables: [`data/territory_sizes.csv`](../data/territory_sizes.csv), [`data/winter_travel.csv`](../data/winter_travel.csv), [`data/pack_timeline.csv`](../data/pack_timeline.csv), and [`data/quantitative_values.csv`](../data/quantitative_values.csv).

---

## 1. Generalized Dual-Axis Wolf & Moose Time Series

**Target outputs**:
- `images/wolf_pack_fig1_population_1959_2026.png` (`1564 × 731 px`, ~200 dpi) — full 1959–2026 series (`reports/wolf_pack_report.qmd`)
- `images/isle_royale_census_1980_2019.png` (`1564 × 731 px`, ~200 dpi) — 1980–2019 census benchmark from `data/wolf_moose.csv` (`reports/isle_royale.qmd`)

> **Generalized Prompt:**
> Write a script (R `ggplot2` or Python `matplotlib`) to read `<INPUT_CSV>` (`year`/`Year`, `wolves`/`Wolves`, `moose`/`Moose`) and save a dual-axis winter population time series to `<OUTPUT_PNG>` (`1564 × 731 px`, ~200 dpi, white background, light gray major gridlines `#e5e7eb`).
>
> - **Title**: `<TITLE>` (e.g., `Isle Royale wolves and moose, 1959-2026 (published winter counts)` or `Isle Royale wolves and moose, 1980-2019 (empirical census benchmark)`).
> - **X-axis**: `Year (winter count)`. Break line segments across any missing survey years (such as `2021` and `2025` in the 1959–2026 series) so gaps are not bridged.
> - **Left Y-axis** (forest green `#2e7d32`): `Moose`, range `0` to `2700`, solid green line with circular markers.
> - **Right Y-axis** (crimson `#b71c1c`): `Wolves`, range `0` to `60` (scale factor `45` moose per wolf), solid red line with square markers.
> - **Legend**: upper-left box showing `Moose (left axis)` and `Wolves (right axis)`.
> - **Event callout annotations** (thin dark gray leader lines, placed without overlapping series or legend; include those within the plotted year span):
>   - `Canine parvovirus\ncrash 1980-82` → wolves 1980–82
>   - `Severe winter + ticks\nmoose crash 1996` (or `1995-97`) → moose 1995–96
>   - `Old Gray Guy\nimmigrant 1997` → wolves 1997
>   - `Mine-shaft\ndrownings 2011` → wolves 2011
>   - `2 wolves\n2016-18` → wolves 2016–18
>   - `19 wolves\ntranslocated\n2018-19` → wolves 2019

---

## 2. Year-to-Year Log Changes Histogram

**Target output**: `images/wolf_pack_fig2_yearly_log_changes.png` (`1564 × 578 px`, ~200 dpi) — `reports/wolf_pack_report.qmd`

> **Prompt:**
> Write a script (R `ggplot2` + `patchwork`/`cowplot`, or Python `matplotlib`) to compute consecutive year-to-year log ratios $\ln(N_t / N_{t-1})$ (skipping non-consecutive gaps such as `2020→2022` and `2024→2026`) from the Isle Royale winter count CSV and save a two-panel side-by-side histogram to `images/wolf_pack_fig2_yearly_log_changes.png` (`1564 × 578 px`, white background, light gray gridlines).
>
> - **Overall title**: `Year-to-year changes in the published counts (computed from the values plotted above)`
> - **Left panel**: `Moose: yearly change, ln(N[t]/N[t-1])`, muted forest green bars (`#558b55`), bin width `0.1`, x-limits `[-1.4, 1.4]`, x-label `ln ratio (0 = no change; -0.69 = halved)`. Annotate with an arrow pointing to the left tail: `1997: -0.88\n1996: -0.69`.
> - **Right panel**: `Wolves: yearly change, ln(N[t]/N[t-1])`, muted crimson bars (`#c04040`), bin width `0.1`, x-limits `[-1.4, 1.4]`, x-label `ln ratio (0 = no change; -0.69 = halved)`. Annotate with arrows: `2015: -1.10` pointing to the `-1.1` bin, and `2019: +2.01\n(reintroduction)` pointing toward the right edge (off-scale outlier).

---

## 3. Optional Companion Figures from Other `data/` CSVs

### Territory Sizes vs. Hex-Grid Assignment

**Source**: [`data/territory_sizes.csv`](../data/territory_sizes.csv) · **Suggested output**: `images/wolf_pack_territory_sizes.png`

> **Prompt:**
> Read `data/territory_sizes.csv` and plot a horizontal bar or lollipop chart comparing `approx_hex_cells` (secondary axis: `winter_range_km2` at `0.72 km²/cell`) for `West 1971–1974`, `East 1972–1974`, and the two hex-grid assignments (`Your West Pack assignment`, `Your East Pack assignment`). Color West vs. East packs distinctly, label each bar with wolf count (`wolves`) and `km2_per_wolf`, and save to `images/wolf_pack_territory_sizes.png`.

### Winter Daily Travel Rates

**Source**: [`data/winter_travel.csv`](../data/winter_travel.csv) · **Suggested output**: `images/wolf_pack_winter_travel.png`

> **Prompt:**
> Read `data/winter_travel.csv` and plot a dot-and-range chart of daily winter travel (`km/day` on bottom axis, equivalent `cell widths/day` at `0.75 km/cell` on top axis) comparing the 1960 large pack (mean `14.5`, travelling days `50`, 24-h max `72 km/day`), 1971–74 West/East packs (`9.0–15.1`, mean `11.1 km/day`), and the 1971–80, 1971–81, and 1971–85 composite means (`10.3`, `10.5`, `9.6 km/day`). Save to `images/wolf_pack_winter_travel.png`.
