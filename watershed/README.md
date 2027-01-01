# Watershed & Hexagonal Grid Exploration

Earlier geospatial and hexagonal-grid exploration migrated from the archived [`byandell-envsys/isleRoyale`](https://github.com/byandell-envsys/isleRoyale) repository. Ongoing watershed and hexagonal-grid tooling from this exploration now lives in [`byandell-envsys/watershed`](https://github.com/byandell-envsys/watershed).

## Notebooks & Figures

- [**Python Watershed & Hex-Grid Exploration (`royale_python.qmd`)**](royale_python.qmd) — Extracting the Isle Royale HUC polygon (`041800000101`) with `landmapy`/`geopandas` and testing `geohexgrid` and `h3` overlays.
- [**R Hex-Grid Exploration (`royale_r.qmd`)**](royale_r.qmd) — Generating hexagonal overlays on `../data/shapefiles/isleroyale.shp` with `dggridR` and `sf::st_make_grid()`.
- **Shapefiles**: Tracked extracted island polygon in `../data/shapefiles/isleroyale.shp`. The large NOAA shoreline tile `N45W090` (~32 MB, source: [NOAA InPort Item 60812](https://inport.nmfs.noaa.gov/inport/item/60812)) is kept local-only under gitignored `data/raw/`.

![Isle Royale with Hexagon Overlay](../images/isle_royale_hexgrid.png)

![Lake Superior & Isle Royale Context](../images/lake_superior.png)

## Isle Royale Ethology & Ecological References

- [Wolf & Moose Populations (2019)](https://www.nps.gov/isro/learn/nature/wolf-moose-populations.htm)
- [Wolf Population Stabilizes, Moose Decline Slows (2024)](https://www.mtu.edu/news/2024/04/wolf-population-stabilizes-moose-decline-slows.html)
- [Annual Reports of the Wolf-Moose Project](https://www.isleroyalewolf.org/annual-reports)
- <https://isleroyalewolf.org>
- [Rolf O. Peterson, Res Prof, CFRES, MI Tech U](https://www.mtu.edu/forest/about/faculty-staff/faculty/peterson/)
- [Isle Royale Interactive Hiking Map](https://isle-royale-map.firebaseapp.com/) ([GitHub](https://github.com/brandontrowe/isle-royale-interactive-map?tab=readme-ov-file))
- [Multivariate Auto-Regressive(1) State-Space (MARSS) R package](https://atsa-es.github.io/MARSS/):
  - [Isle Royale Wolf and Moose Data](https://atsa-es.github.io/MARSS/reference/isleRoyal.html): `data(isleRoyale)`
- [Myles Walimaa](https://mwalimaa.github.io/portfolio/)
- [Simulations of deleterious variation in gray wolves (Jacqueline Robinson)](https://github.com/jarobin/wolf_demography_2019)
- [Dynamic structural equation models (R/dsem, James Thorson, NOAA)](https://github.com/James-Thorson-NOAA/dsem)
  - [Data 1959-2019](https://github.com/James-Thorson-NOAA/dsem/tree/main/data-raw) (also in RDA)
  - Thorson, J. T., Andrews, A. G., Essington, T., & Large, S. (2024). Dynamic structural equation models synthesize ecosystem dynamics constrained by ecological mechanisms. *Methods in Ecology and Evolution* 15(4): 744–755. [DOI:10.1111/2041-210X.14289](https://doi.org/10.1111/2041-210X.14289)
- [Shoreline Mapping Program of Isle Royale (NOAA)](https://www.fisheries.noaa.gov/inport/item/60936)
  - <https://nsde.ngs.noaa.gov/>

## Hexagonal Grid References

- [Ongoing Watershed & Hex-Grid Repository (`byandell-envsys/watershed`)](https://github.com/byandell-envsys/watershed)
- [Hydrological Unit Codes (HUCs) Explained](https://nas.er.usgs.gov/hucs.aspx)
- [Wikipedia: Hydrological Codes](https://en.wikipedia.org/wiki/Hydrological_code)
- [Hexagonal units used in the terrestrial model by George R Robinson](https://www.researchgate.net/figure/Hexagonal-units-used-in-the-terrestrial-model-The-smaller-hexagons-each-marked-with-its_fig1_308173131)
- Environmental Monitoring and Assessment Program (EMAP) hexagon grid (Spence and White 1992).
- [EPA 40km Hexagons for Conterminous United States](https://www.sciencebase.gov/catalog/item/5ba9378fe4b08583a5ca0937)
  - [EPA_Hexagons_40km Shapefile](https://www.sciencebase.gov/catalog/item/5ba9378fe4b08583a5ca0937#:~:text=161.01%20KB-,EPA_Hexagons_40km,-.shp)
- Bousquin J (2021) Discrete Global Grid Systems as scalable geospatial frameworks for characterizing coastal environments. *Environ Model Softw.* 146: 1–14. [doi: 10.1016/j.envsoft.2021.105210](https://doi.org/10.1016/j.envsoft.2021.105210).
- [Using camera traps and N-mixture models to estimate population abundance: Model selection really matters](https://doi.org/10.1111/2041-210X.14320)
- [dggridR](https://cran.r-project.org/web/packages/dggridR/vignettes/dggridR.html)
- [geohexgrid](https://github.com/mrcagney/geohexgrid)
- [h3](https://pypi.org/project/h3/)
  - [h3 Uber Notebooks](https://github.com/uber/h3-py-notebooks)
  - [h3 grid for San Diego](https://geographicdata.science/book/data/h3_grid/build_sd_h3_grid.html)
