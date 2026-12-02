# TRMNL Farmer's Almanac

An old-time almanac screen for [TRMNL](https://trmnl.com) e-ink displays: days to frost, tonight's frost risk, what to plant now, the moon's sign with traditional planting ratings, and a seasonal chore.

## What it shows
- **Frost Reckoning:** days to last/first frost, frost-tonight alert, low and soil temperature, sunrise/sunset, growing-season bar.
- **The Moon's Sign:** phase, zodiac sign and element, traditional ratings for leafy crops, root crops and pruning, next full/new moon (approximate).
- **Plant Now / Coming Up:** crop tasks scheduled as weeks from your frost dates, with sowing depth and a soil-temperature check.
- **This Month:** one chore, plus a traditional weather saying.
- All four layouts (full, half horizontal, half vertical, quadrant). Scales to TRMNL X (1040x780 CSS px) via a zoom media query at 1.3x; X shows 5 plant items instead of 3.

## Setup
1. Publish the data site: run the **Build and publish frost data** workflow (Settings > Pages > Source: GitHub Actions).
2. In TRMNL, create a Private Plugin (Polling strategy). Paste the two URLs from `src/settings.yml` (replace `YOUR_GITHUB_USER`), one per line.
3. Paste each `src/*.liquid` into the matching layout tab and `shared.liquid` into Shared.
4. Add the custom fields from `src/settings.yml`.

## Custom fields
| Field | Purpose | Default |
|---|---|---|
| `zip` | ZIP for the frost lookup | 65101 |
| `latitude`, `longitude` | Weather, soil temp, sun times | 38.58, -92.17 |
| `region_label` | Title bar text | nearest station |
| `last_frost_override` / `first_frost_override` | Manual MM-DD | blank |

## Limits and caveats
- Refresh: once a day (1440 min). Frost JSON per ZIP is under 1 KB.
- Frost dates are 32 F / 50% probability averages from the nearest station (flagged `low_confidence` beyond 50 miles). Check your local forecast.
- Moon sign is approximate (about 1-2 degrees). Moon ratings are **traditional folklore, not science**.
- Crop timings, depths and soil minimums are typical planning values, not agronomic advice.
- Open-Meteo is free for non-commercial use (about 10,000 calls/day) and may rate-limit shared IPs. If its call fails, the weather lines are simply hidden.
- Hardiness zone is shown only if the frost JSON includes a `zone` field (not populated yet).

## Data and attribution
- NOAA NCEI 1991-2020 U.S. Climate Normals and U.S. Census ZCTA centroids.
- Weather data by [Open-Meteo.com](https://open-meteo.com/) (CC BY 4.0).
- Not affiliated with NOAA, TRMNL, Open-Meteo or The Old Farmer's Almanac.

## License
MIT

## Crop schedule
The planting list lives in `src/shared.liquid` (the `ev` JSON): about 100 entries across 52 crops. Each entry is `n` name, `a` action (`s` start indoors, `t` transplant, `d` direct sow, `o` plan), `w` weeks from your frost date (negative = before), optional `dp` depth in inches, `sm` minimum soil temperature in F, and `f` (1 = counted from first fall frost instead of last spring frost). To add a crop, add one object to the list.

Timing follows general extension guidance (hardy crops 4-6 weeks before last frost, semi-hardy 2-4, tender crops 2+ weeks after; fall crops counted back from first frost). Depths and soil temperatures are typical values. Fall timing for 18 crops is taken from the University of Tennessee Extension guide SP291-G (Fall Vegetable Gardens): each crop's planting window is converted to weeks before the guide's Middle Tennessee average first frost (Oct 29), using the middle of the window. UT also advises seeding fall crops about 1/4 inch deeper than in spring, which the depths here reflect. Frost-tender crops should mature about 2 weeks before first frost; the list does not model days to maturity, so check your seed packet. Treat all of it as guidance and check your local extension service.
