# November 2026 refresh — draft reconciliation

**Partial release approved by owner on 30 December 2026.** The owner requested publication of the available observations now and a later ABS catch-up. The authoritative workbook and extraction schedule remain unchanged. Source restrictions remain in force; missing ABS observations are not filled.

## Inventory and changes

- Previous indicators: **68**; proposed indicators: **68**. No ID was added or removed. `cash_rate` remains the ID and already displays **RBA Cash Rate**.
- **52 newly populated observations**: 10 for October and 42 for November. **No pre-existing numeric observation or source date changed.** 43 indicators have a newer latest observation/value.
- The 52 changes are itemised in [`november-2026-new-observations.csv`](november-2026-new-observations.csv). The 68-row previous/proposed comparison is [`november-2026-indicator-latest.csv`](november-2026-indicator-latest.csv). Exact generated-file changes and unchanged files are in [`november-2026-file-inventory.csv`](november-2026-file-inventory.csv).
- `data/indicators/*.json` remains the Indicator Definitions & Metadata directory. Its `latestObservationMonth` was regenerated; the directory UI derives each latest value from that exact observation and does not carry values forward.

## Independently checked key observations

| Indicator | November value | Cross-check |
|---|---:|---|
| RBA cash rate (`cash_rate`) | 4.85% | [RBA cash-rate history](https://www.rba.gov.au/statistics/cash-rate/index.html): effective 4 November; already present in baseline. |
| AUD/USD (`aud_usd`) | 0.6643 USD | RBA F11 CSV extraction, November monthly observation; matches workbook. |
| Brent oil (`oil_price`) | 95.66238 USD/bbl | FRED DCOILBRENTEU monthly aggregation; matches workbook November. |
| AU 10-year yield (`bond_yield_10yr`) | 4.993% | FRED IRLTLT01AUM156N extraction; matches workbook November; RBA F2.1 supplementary yield refresh separately checked: November 2Y 4.737%, 3Y 4.653%, 5Y 4.684%, 10Y 4.993%, and 10Y–2Y spread 25.6 basis points. |
| ASX 200 (`asx200`) | 8929.0 points | Yahoo daily close aggregation agrees with [ASX official historical market statistics](https://www.asx.com.au/about/market-statistics/historical-market-statistics). |

The source snapshots, available retrieval dates and SHA-256 hashes are in [`data/sources/refresh_20261230.json`](../../data/sources/refresh_20261230.json). Authenticated FRED API raw response bytes are not retained by the existing extractor; the validated staged-output hash and run date are retained. Workbook Dropbox revision and SHA-256 are included; the workbook itself is **not** committed.

## Source reconciliation and unresolved differences

- The deterministic Mac mini run `20261230T161857-b3ecf668` passed dry-run validation through November. It made no production-workbook change. Its macro source mappings remain pending the documented manual authority checks; no automatic historical replacement was applied.
- The staged reconciliation held **282 automatic source proposals** (164 RBA XLSX, 108 FRED, 6 RBA CSV, 4 Yahoo), including date/precision differences; **30 pre-April-2025 workbook trimmed-mean repeats** and **14 later ABS NSW null-month proposals** were also held. These are not hidden changes.
- The supplementary pipeline found **683 historical differences** and held them. September 2026 ASX 200 is material: workbook 9008.0 versus official ASX 8789.3; August workbook 9006.0 versus 9076.0. Neither historical value was overwritten. The historical ASX discrepancy must be reviewed before publication.
- PropTrack National/Sydney six series retain their approved IDs and publisher attribution. The official November report supplies MoM **−0.5%/−0.6%**, YoY **−4.1%/−8.4%**, and medians **AUD 859,000/1,147,000** (National/Sydney); no held earlier median was filled. [Official report](https://cdn.rea-group.com/wp-content/uploads/2026/12/01091522/realestatecomau-Home-Price-Report-November-2026.pdf).
- Monthly headline CPI and trimmed mean remain at **October 2026: 4.9% and 3.8%**. The pre-April-2025 workbook entries repeat quarterly trimmed-mean rates and were **not spliced** into the monthly series. No November CPI was invented; [ABS CPI release](https://www.abs.gov.au/statistics/economy/price-indexes-and-inflation/consumer-price-index-australia) is due in January 2027.
- CRB remains unresolved and excluded; no substitute or held source was activated.

## Missing observations and source failures

- November Central Coast unemployment, participation, employment-to-population, building approvals and other unavailable local series remain missing. No interpolation or carry-forward was used.
- The **October 2026 ABS NSW household-spending and retail data cubes** returned HTTP 503 during this run. Those 14 related indicators therefore remain at September 2026. This is an **available-in-principle source that could not be refreshed**, not evidence that October was unpublished. November household spending/building approvals is not yet due.
- All indicators lacking a numeric November observation are: `unemployment`, `labour_participation`, `employment_pop_ratio`, `business_confidence_cc`, `business_confidence_nsw`, `building_approvals_n`, `building_approvals_v`, `avg_mortgage_rate`, `cra_recipients`, `cpi_yoy`, `nsw_household_total`, `nsw_household_discretionary`, `nsw_household_transport`, `nsw_household_hospitality`, `nsw_household_yoy`, `nsw_retail_total`, `nsw_retail_mom`, `nsw_retail_yoy`, `nsw_retail_food`, `nsw_retail_household_goods`, `nsw_retail_clothing`, `nsw_retail_department_online`, `nsw_retail_other`, `nsw_retail_hospitality`, `cpi_trimmed_mean_yoy`.

## Previous and proposed latest observation — every indicator

Values below are raw published units, not display-format strings. “—” means no numeric latest value.

| Indicator ID | Unit | Previous month / value | Proposed month / value |
|---|---|---|---|
| `airbnb_adr` | AUD | 2026-09 / 401.9807621572683 | 2026-11 / 407.6388403441626 |
| `airbnb_revenue` | AUD | 2026-09 / 4996218.892852688 | 2026-11 / 6365280.491974099 |
| `anz_consumer_confidence` | index points | 2026-09 / 74.6 | 2026-11 / 66.0 |
| `anz_consumer_confidence_mom` | index points | 2026-09 / 0.2 | 2026-11 / -3.0 |
| `anz_consumer_confidence_yoy` | index points | 2026-09 / -12.7 | 2026-11 / -18.5 |
| `anz_minus_westpac` | index points | 2026-09 / -9.8 | 2026-11 / -12.2 |
| `asx200` | points | 2026-10 / 8908.1 | 2026-11 / 8929 |
| `au_dwelling_median_value` | AUD | 2026-10 / 871000 | 2026-11 / 859000 |
| `au_dwelling_mom` | % | 2026-10 / -0.3 | 2026-11 / -0.5 |
| `au_dwelling_yoy` | % | 2026-10 / -1.9 | 2026-11 / -4.1 |
| `aud_usd` | USD | 2026-10 / 0.704 | 2026-11 / 0.6643 |
| `avg_mortgage_rate` | % | 2026-09 / 6.2 | 2026-10 / 6.44 |
| `bond_spread_10y_2y` | basis points | 2026-10 / 36.7 | 2026-11 / 25.6 |
| `bond_yield_10yr` | % | 2026-10 / 5.265 | 2026-11 / 4.993 |
| `bond_yield_2yr` | % | 2026-10 / 4.898 | 2026-11 / 4.737 |
| `bond_yield_3yr` | % | 2026-10 / 4.879 | 2026-11 / 4.653 |
| `bond_yield_5yr` | % | 2026-10 / 4.937 | 2026-11 / 4.684 |
| `building_approvals_n` | dwellings | 2026-09 / 66 | 2026-09 / 66 |
| `building_approvals_v` | AUD $000 | 2026-09 / 40104.077 | 2026-09 / 40104.077 |
| `bulk_commodities` | index (2024/25=100) | 2026-10 / 91.22774 | 2026-11 / 93.25227 |
| `business_confidence_cc` | index | 2026-09 / -50 | 2026-09 / -50 |
| `business_confidence_nsw` | index | 2026-09 / -65 | 2026-09 / -65 |
| `cash_rate` | % | 2026-11 / 4.85 | 2026-11 / 4.85 |
| `cpi_trimmed_mean_yoy` | % | 2026-10 / 3.8 | 2026-10 / 3.8 |
| `cpi_yoy` | % | 2026-10 / 4.9 | 2026-10 / 4.9 |
| `cra_recipients` | persons | 2026-09 / 28065 | 2026-09 / 28065 |
| `employment_pop_ratio` | % | 2026-10 / 57.489 | 2026-10 / 57.489 |
| `house_price` | AUD | 2026-10 / 1337681.634 | 2026-11 / 1380800.6125 |
| `house_price_yoy` | % | 2026-10 / -0.043097136090542096 | 2026-11 / 0.004936195568124249 |
| `house_rent` | AUD/week | 2026-10 / 747.5 | 2026-11 / 765.2975 |
| `investor_credit` | AUD $B | 2026-09 / 867.971 | 2026-11 / 876.532 |
| `iron_ore` | USD/t | 2026-09 / 100.44091 | 2026-11 / 93.42381 |
| `job_vacancies` | count | 2026-10 / 1632 | 2026-11 / 1525 |
| `jobseeker` | persons | 2026-10 / 12635 | 2026-11 / 12680 |
| `labour_participation` | % | 2026-10 / 60.41 | 2026-10 / 60.41 |
| `nsw_household_discretionary` | AUD million | 2026-09 / 17030.4 | 2026-09 / 17030.4 |
| `nsw_household_hospitality` | AUD million | 2026-09 / 3914.2 | 2026-09 / 3914.2 |
| `nsw_household_total` | AUD million | 2026-09 / 25863.5 | 2026-09 / 25863.5 |
| `nsw_household_transport` | AUD million | 2026-09 / 4508.0 | 2026-09 / 4508.0 |
| `nsw_household_yoy` | % | 2026-09 / 5.6 | 2026-09 / 5.6 |
| `nsw_retail_clothing` | AUD million | 2026-09 / 1116.3 | 2026-09 / 1116.3 |
| `nsw_retail_department_online` | AUD million | 2026-09 / 475.2 | 2026-09 / 475.2 |
| `nsw_retail_food` | AUD million | 2026-09 / 4512.5 | 2026-09 / 4512.5 |
| `nsw_retail_hospitality` | AUD million | 2026-09 / 1813.0 | 2026-09 / 1813.0 |
| `nsw_retail_household_goods` | AUD million | 2026-09 / 1890.2 | 2026-09 / 1890.2 |
| `nsw_retail_mom` | % | 2026-09 / -0.08045 | 2026-09 / -0.08045 |
| `nsw_retail_other` | AUD million | 2026-09 / 2116.3 | 2026-09 / 2116.3 |
| `nsw_retail_total` | AUD million | 2026-09 / 11923.5 | 2026-09 / 11923.5 |
| `nsw_retail_yoy` | % | 2026-09 / 3.97646 | 2026-09 / 3.97646 |
| `oil_price` | USD/bbl | 2026-10 / 123.92727 | 2026-11 / 95.66238 |
| `owner_occupier_credit` | AUD $B | 2026-09 / 1769.026 | 2026-11 / 1790.341 |
| `rba_twi` | index | 2026-10 / 65.2 | 2026-11 / 61.9 |
| `residential_vacancies` | count | 2026-10 / 366 | 2026-11 / 359 |
| `retail_discretionary` | AUD | 2026-10 / 109012000 | 2026-11 / 123736000 |
| `retail_total` | AUD | 2026-10 / 469860000 | 2026-11 / 462722000 |
| `retail_tourism` | AUD | 2026-10 / 76105000 | 2026-11 / 68961000 |
| `sydney_dwelling_median_value` | AUD | 2026-10 / 1169000 | 2026-11 / 1147000 |
| `sydney_dwelling_mom` | % | 2026-10 / -0.4 | 2026-11 / -0.6 |
| `sydney_dwelling_yoy` | % | 2026-10 / -6.6 | 2026-11 / -8.4 |
| `unemployment` | % | 2026-10 / 4.83 | 2026-10 / 4.83 |
| `unit_price` | AUD | 2026-10 / 746192.878 | 2026-11 / 749611.6275000001 |
| `us_fed_rate` | % | 2026-10 / 3.88 | 2026-11 / 3.88 |
| `vacancy_rate` | % | 2026-10 / 0.96 | 2026-11 / 0.94 |
| `vehicles_business` | count | 2026-10 / 214 | 2026-11 / 193 |
| `vehicles_evs` | count | 2026-10 / 426 | 2026-11 / 340 |
| `vehicles_private` | count | 2026-10 / 1586 | 2026-11 / 1324 |
| `vehicles_total` | count | 2026-10 / 2068 | 2026-11 / 1753 |
| `westpac_consumer_sentiment` | index points | 2026-10 / 80.4 | 2026-11 / 78.2 |

## Generated files and validation

- Changed: `data/data.js`; 43 `data/indicators/*.json` files (new numeric observations or corresponding latest-month metadata); `data/sources/macro_additional.csv`; `data/sources/macro_metadata.json`; `scripts/refresh_data.py`; new `data/sources/refresh_20261230.json`; this report and three CSVs. Exact tracked-file diff is reviewable in the draft PR. The remaining 28 indicator JSONs (including non-active legacy files) and the dashboard HTML/JS/CSS, calculation modules, tests, schedules and authoritative workbook are unchanged. See the exact file inventory CSV.
- Data invariants passed: 68 IDs; ordered unique calendar months; finite-or-null values; preserved geography, units, definitions, frequency and source metadata; zero pre-existing numeric/date overwrites; 52 value additions in October/November only; all 68 latest-month metadata values match their actual latest finite observation.
- The refresh-specific Python suite: **18/18 passed**. Full Python suite: **34/37 passed**, 3 failures pinned to earlier fixed values/byte identity. Full Node suite: **87/101 passed**, 14 frozen-release failures. Legacy metadata/page/scatter standalone regressions also fail their historical fixed counts/byte identity. Their expectations were **not** changed. An additive offline dashboard harness passed for all 68 metadata entries, eight categories, Explorer/time series, scatter, Pearson correlation and seven-month lag; HTML and analytical JS modules are byte-identical to production. This is not rendered-browser acceptance.
- Recovery baseline: production `origin/main` commit `8215435`; source workbook revision `663d3a983fbb80321afbe`, SHA-256 `dd26c595a3262927c19b58a2e90d96740a574e1b643218dd10c82d131badd45a`; staged run `f7e92135313c7db86bfdd9387f5292e84409af71eda61e3d677f36c222358061`. Revert the draft commit or discard the branch to restore the production baseline; no production state was touched.
- Known release limitations accepted for this partial publication: ABS October NSW source fetch failure; material historical ASX discrepancy held unchanged; frozen regression suite not updated for a November release. The owner approved deploying the available subset on 30 December 2026. Run a separate ABS catch-up after the source returns; do not backfill speculatively.
