# Income Differences in County Mobility Around Hurricane Landfall

**Ethan Lam and Toby Zhang** · University of California San Diego

📄 **Paper:** [`paper/main.pdf`](paper/main.pdf)

Among counties hit by the same hurricane in the same state, do higher-income counties show a larger mobility response around landfall than lower-income counties? We combine daily county mobility data with federal disaster, weather-alert and census data for **424 county-events across seven U.S. hurricanes in 2020–2021** (Isaias, Laura, Sally, Delta, Zeta, Fred and Ida).

![Study sample: 264 counties hit by seven hurricanes](figures/income_sample_map.png)

## Key findings

- **Higher-income counties cut movement more on landfall day.** Within the same storm and state, the higher-income half of counties reduced movement by **3.0 percentage points more** than the lower-income half (95% interval −4.3 to −1.1), and the share of residents staying put rose 1.6 points more.
- **The gap grows with the income contrast.** It is 3.6 points for the top versus bottom income third, and doubling county income goes with a landfall drop about 3.9 points larger.
- **The gap is a landfall-day effect.** There is no clear gap in the one to three days before landfall, when most watches and warnings went out, and it closes within one to two days after.
- **It holds up under checks.** The result survives leaving out any single storm, controls for population, damage and vehicle access, and FEMA's own incident dates. It is partly explained by damage and not explained by distance from the storm's path.
- **Comparing within storm and state matters.** Pooling all counties reverses the sign, because the poorest counties in the sample took the strongest storms.

![Income gap by day relative to landfall](figures/income_gap_alert_span.png)

## Method in brief

1. **Sample.** Every FEMA Major Disaster declaration for a hurricane or tropical storm during the mobility data window gives the counties and storms. A county-event is one county hit by one storm.
2. **Outcome.** Each county's daily movement is compared with undeclared counties in the same state on the same day, minus that gap's average over a pre-storm baseline week (days −7 to −5).
3. **Comparison.** Counties are compared only with others hit by the same storm in the same state (25 storm × state groups), using income halves, thirds and a within-group income slope.
4. **Uncertainty.** 95% intervals come from resampling whole storms (2,000 draws), since counties hit by the same storm are not independent.
5. **Timing.** Day 0 is the landfall date from the National Hurricane Center's Tropical Cyclone Reports, set separately for each storm and state. Watch and warning times come from archived National Weather Service alerts.

## Repository layout

| Path | Contents |
|---|---|
| [`eda_income_hurricanes.ipynb`](eda_income_hurricanes.ipynb) | **Main analysis**: sample, outcome, income gaps, storm-bootstrap intervals, watch/warning timing, robustness checks and all figures |
| [`eda.ipynb`](eda.ipynb) | Downloads the Meta mobility and FEMA declaration files and checks the data joins |
| [`nws_warnings.ipynb`](nws_warnings.ipynb) | Downloads NWS watches and warnings from FEMA's IPAWS archive |
| [`acs_download.ipynb`](acs_download.ipynb) | Downloads county income and demographics from the Census API (optional; output is included) |
| [`storm_track_day0.ipynb`](storm_track_day0.ipynb) | Storm-path checks: distance to the track and a county-level day 0 |
| [`data/raw/`](data/raw) | Small input files used by the analysis (see below) |
| [`figures/`](figures) | Figures produced by the main notebook (`plot_only/` holds untitled versions used in the paper) |
| [`paper/`](paper) | Final paper: PDF, LaTeX source, bibliography and figures |
| [`docs/landfall_dates_nhc.md`](docs/landfall_dates_nhc.md) | How landfall dates were drafted and checked against NHC reports |

## Data

All data are public.

| Source | Used for | Included? |
|---|---|---|
| [Meta Movement Range Maps](https://data.humdata.org/dataset/movement-range-maps) | Daily county movement and share staying put (Mar 2020 – May 2022) | No, downloaded by `eda.ipynb` (large) |
| [OpenFEMA Disaster Declarations](https://www.fema.gov/openfema-data-page/disaster-declarations-summaries-v2) | Which counties each storm hit; household aid as a damage measure | No, downloaded by `eda.ipynb` |
| [American Community Survey 2016–2020](https://www.census.gov/programs-surveys/acs) | Median household income, poverty, vehicle access, population | Yes |
| [NWS alerts via FEMA IPAWS](https://www.fema.gov/openfema-data-page/ipaws-archived-alerts-v1) | First watch and warning times for each county | Yes |
| [NHC Tropical Cyclone Reports](https://www.nhc.noaa.gov/data/tcr/) | Landfall date (day 0) for each storm and state | Dates are in the notebook and `docs/` |
| [NHC HURDAT2 best track](https://www.nhc.noaa.gov/data/#hurdat) and [Census 2020 population centers](https://www.census.gov/geographies/reference-files/time-series/geo/centers-population.html) | Distance from the storm's path; county-level day 0 (robustness only) | Yes |

## Reproducing the results

```bash
git clone https://github.com/tobyzhan/hurricane-income-mobility.git
cd hurricane-income-mobility
pip install -r requirements.txt
```

Run the notebooks from the repository root:

1. `eda.ipynb` downloads the Meta and FEMA files into `data/raw/` (a few minutes on first run).
2. `eda_income_hurricanes.ipynb` runs the full analysis and writes the figures to `figures/`. The first run caches U.S. mobility rows in `data/processed/`.
3. *(Optional)* `nws_warnings.ipynb`, `acs_download.ipynb` and `storm_track_day0.ipynb` rebuild the included input files. `acs_download.ipynb` needs a free [Census API key](https://api.census.gov/data/key_signup.html): copy `.env.example` to `.env` and add your key.

## Use of generative AI

We used Claude Opus 5.5 (Anthropic) to draft the first list of landfall dates, which we then checked one by one against the NHC Tropical Cyclone Reports; three dates were corrected (see [`docs/landfall_dates_nhc.md`](docs/landfall_dates_nhc.md)). We also used it to help draft and edit the paper. The research design, analysis and conclusions are our own.

## Acknowledgments

This project was completed for DSC 190 at UC San Diego. We thank Emily Aiken and Prabhmeet Kaur Matta for their feedback.

## License

The code in this repository is released under the [MIT License](LICENSE). The data come from the public sources listed above and remain subject to their own terms.
