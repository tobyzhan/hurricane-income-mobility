# Day 0 (landfall dates): how they were made and checked

Day 0 in `eda_income_hurricanes.ipynb` (`IMPACT_DATES`, section 2) is set separately for each storm and state, because a storm reaches different states on different days.

## Rule

> Day 0 is the **local calendar date** on which the storm's center made landfall in, or passed through, the state, according to the National Hurricane Center's Tropical Cyclone Report (TCR).

NHC times are in UTC and were converted to local time (EDT = UTC−4, CDT = UTC−5). The landfall window covers days 0 and +1, so a storm that arrives late in the day is still captured by the next day.

## How the dates were made

1. **Draft.** The first list of dates was drafted with generative AI.
   - Tool and version: _TODO (fill in)_
   - Date used: _TODO_
   - Prompt: _TODO (paste the exact prompt; if it can't be recovered, write the best reconstruction and label it "reconstructed")_
2. **Check.** Every storm–state date (13 rows below) was compared with the NHC TCR for that storm, using the storm-history section and the best-track table.
3. **Fix.** Dates that did not follow the rule were corrected (see "Changes" below), and the notebook was rerun.

Only the dates came from AI. The list of storms and counties comes from FEMA declarations, so the check cannot miss a storm the AI left out ("errors of exclusion" are not a concern here).

## Dates

| Storm | States | Day 0 (local) | What the NHC report says | TCR |
|---|---|---|---|---|
| Isaias | PR | Jul 30, 2020 | Tropical-storm conditions spread over PR late 29 Jul; became a tropical storm 0000 UTC 30 Jul about 120 n mi south of Ponce, then passed south of the island | [AL092020](https://www.nhc.noaa.gov/data/tcr/AL092020_Isaias.pdf), p. 3 |
| Isaias | NC | **Aug 3, 2020** | Landfall near Ocean Isle Beach, NC at 0310 UTC 4 Aug = **11:10 pm EDT 3 Aug** | same, p. 4 |
| Isaias | MD, DE, NJ, NY, CT | Aug 4, 2020 | Center moved across VA, MD, DE, PA, NJ, NY and VT on 4 Aug | same, p. 4 |
| Laura | LA, TX | Aug 27, 2020 | Landfall near Cameron, LA (near the TX border) around 0600 UTC 27 Aug = 1 am CDT | [AL132020](https://www.nhc.noaa.gov/data/tcr/AL132020_Laura.pdf), p. 4 |
| Sally | AL, FL | Sep 16, 2020 | Landfall at Gulf Shores, AL around 0945 UTC 16 Sep = 4:45 am CDT; crossed the western FL Panhandle that morning | [AL192020](https://www.nhc.noaa.gov/data/tcr/AL192020_Sally.pdf), p. 4 |
| Delta | LA | Oct 9, 2020 | Landfall near Creole, LA at 2300 UTC 9 Oct = 6 pm CDT | [AL262020](https://www.nhc.noaa.gov/data/tcr/AL262020_Delta.pdf), p. 3 |
| Zeta | LA, MS, AL | Oct 28, 2020 | Landfall near Cocodrie, LA around 2100 UTC 28 Oct = 4 pm CDT; crossed southern MS that night and southwestern AL early the next day (UTC), i.e. late evening 28 Oct local | [AL282020](https://www.nhc.noaa.gov/data/tcr/AL282020_Zeta.pdf), p. 4 |
| Zeta | GA | Oct 29, 2020 | Raced northeastward across northern Georgia on 29 Oct | same, p. 4 |
| Fred | NC | Aug 17, 2021 | Center moved over AL, GA and eastern TN on 17 Aug (closest to NC that day); heavy rain and flooding in western NC | [AL062021](https://www.nhc.noaa.gov/data/tcr/AL062021_Fred.pdf), p. 4 |
| Fred | NY | **Aug 19, 2021** | Extratropical over central PA by 0000 UTC 19 Aug (8 pm EDT 18 Aug), then **moved across New York on 19 Aug** | same, p. 4 |
| Ida | LA | Aug 29, 2021 | Landfall at Port Fourchon, LA at 1655 UTC 29 Aug = 11:55 am CDT | [AL092021](https://www.nhc.noaa.gov/data/tcr/AL092021_Ida.pdf), p. 4 |
| Ida | MS | **Aug 30, 2021** | Center moved into southwestern MS between 0600 and 1200 UTC 30 Aug and passed just west of Jackson around 1800 UTC 30 Aug | same, p. 4 |
| Ida (remnants) | PA, NJ, NY, CT, DE | Sep 1, 2021 | Reached southeastern PA by 0000 UTC 2 Sep = 8 pm EDT 1 Sep, then crossed northern NJ and passed south of Long Island overnight | same, p. 4 |

## Changes from the AI draft

| Storm–state | AI draft | Corrected | Why | County-events |
|---|---|---|---|---|
| Isaias–NC | Aug 4 | Aug 3 | Landfall was 11:10 pm EDT on Aug 3 | 14 |
| Fred–NY | Aug 18 | Aug 19 | The NHC report says the system crossed NY on Aug 19 | 9 |
| Ida–MS | Aug 29 | Aug 30 | The center entered MS early on Aug 30 (the MS coast had surge on Aug 29) | 48 |

The other 10 storm–state dates matched the rule as drafted.

## Effect on the results

| Result | AI-draft dates | Corrected dates |
|---|---|---|
| Within storm × state income slope, landfall movement | −6.4 (−9.2 to −1.1) | −5.6 (−8.7 to −2.0) |
| Same, landfall stay-put | +2.7 | +2.4 (0.7 to 3.5) |
| Higher- minus lower-income half, movement, day 0 | −3.7 pp (−5.6 to −0.5) | −3.1 pp (−4.3 to −1.1) |
| Higher- minus lower-income half, stay-put, day 0 | about +1.8 pp | +1.6 pp (0.7 to 2.3) |
| Groups (≥10 counties) where the higher-income half dropped more | 11 of 14 | 10 of 14 |
| Dropping any one storm | −4.8 to −7.4; interval reaches 0 without Ida, Laura or Delta | −4.3 to −6.5; every interval excludes 0 |
| Damaged counties only | −2.9 | −1.4 (−4.3 to 3.6) |

The conclusion does not change. The notebook also repeats the main estimate with no hand-entered dates (FEMA incident start dates and each county's largest two-day drop): slope −8.0 (−14.5 to −2.4).

## Open question

It is not documented whether Meta's daily Movement Range values use local or UTC days. If they use UTC days, late-evening landfalls (Isaias–NC, Delta, Zeta) would fall on the next UTC day; the 0 to +1 window covers both.
