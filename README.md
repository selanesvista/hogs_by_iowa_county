# Hog Inventory by Iowa County, 2022

![Map of hog inventory by Iowa county, 2022](iowa_hogs_by_county.png)

A county-level map of hogs and pigs in Iowa, built with Python from USDA data.
Seven of Iowa's 99 counties hold about 30% of the state's reported hogs.
Sioux and Washington counties each hold roughly 1.5 million.

This is project 2 in a series of farmed-animal data visualizations.
Project 1 maps breeding hogs by state against gestation crate laws:
[hogs-by-state-gestation-crates](https://github.com/selanesvista/hogs-by-state-gestation-crates).

## What the map shows

- Total hogs and pigs (all ages, all purposes) on farms in each Iowa county, 2022.
- The seven highest counties are labeled with their counts.
- Gray counties are ones USDA withheld (see "Data notes").

## What it does not show

- **It does not show crates or confinement.** The data counts hogs, not housing
  systems, so it says nothing about how any county's hogs are kept.
- **It is not the breeding herd.** The figure includes breeding sows, market hogs,
  and piglets. It is not comparable to the breeding-inventory figures in project 1,
  which come from a different USDA survey.

## Data

| Source | Use |
|---|---|
| USDA NASS Quick Stats API, 2022 Census of Agriculture, "HOGS - INVENTORY", county level | Hog counts |
| USDA NASS Quick Stats API, same measure, state level | Reconciliation check |
| U.S. Census Bureau cartographic boundary file (`cb_2025_us_county_500k`) | County shapes |

## Data notes

- USDA withholds a value (shown as "(D)") when publishing it could reveal an
  individual farm's data. 4 of 99 counties were withheld. I left them as missing
  rather than zero and drew them in gray.
- 95 counties reported a value. They sum to 23,717,204 hogs against a state total
  of 23,808,603. The 91,399 difference (0.4%) is the four withheld counties combined,
  about 22,850 each against a median reported county of 153,725, so none is a large
  hog county.
- The 30% figure is the top 7 counties as a share of the reported total.

## Validation

- Reconciled the sum of county values to the state total from the same source.
- Spot-checked several counties against the NASS Quick Stats website.
- Confirmed the 4 gray counties match the 4 suppressed values, with no counties
  dropped or duplicated in the join (99 rows in, 99 out).
- Recomputed the top-7 share by hand.

## How it was built

1. Pulled county and state values from the NASS Quick Stats API with `requests`.
2. Cleaned values with pandas (`pd.to_numeric(errors="coerce")` so "(D)" becomes null).
3. Loaded county shapes with GeoPandas, filtered to Iowa (state FIPS 19), and
   left-joined hog counts on county FIPS code.
4. Drew the choropleth with Matplotlib and labeled the top counties.

## Run it yourself

1. Get a free API key at https://quickstats.nass.usda.gov/api
2. In Google Colab, add it as a secret named `NASS_KEY` (never paste a key into a cell).
3. Open `iowa_county_hogs.ipynb` and choose Run all.

## Files

- `iowa_county_hogs.ipynb`: the notebook
- `iowa_hogs_by_county.png`: the final map

## Next

- Interactive version with hover tooltips (county name and count)
- Overlay congressional districts

---
Made by Dana Leota · [LinkedIn](https://www.linkedin.com/in/dana-leota-fl)


Data: USDA NASS, 2022 Census of Agriculture · Boundaries: U.S. Census Bureau
