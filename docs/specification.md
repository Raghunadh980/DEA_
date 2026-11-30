# Specification

This page defines the algorithms exactly, so they can be implemented in any language or tool (Python, R, SQL, Spark). [methodology.md](methodology.md) explains *why*; this page says *what*, step by step, including the small rules where independent implementations usually drift apart.

**How to use it.** Implement the sections you need, then reproduce the worked examples in [section 12](#12-worked-examples) before running on real data. If every example matches, the implementation follows the specification. Setting names (`min_neighbors` and so on) are the common names used across these docs; their defaults are listed in [settings.md](settings.md).

## 0. Notation and conventions

- **group** `g`, **item** `i`, **combo** `(g, i)`, **month** `t` (always the first day of a calendar month), **age** `a` (months since a combo's own first month, 0-based), **forecast month** `h = a + 1`, with `h = 1 ... H` and `H = 12` by default.
- **Percentile.** For `n` sorted values `x[0] <= ... <= x[n-1]` and percentile `p`, let `q = (p / 100) * (n - 1)`. The value is `x[floor(q)] + (q - floor(q)) * (x[ceil(q)] - x[floor(q)])`. This is linear interpolation between order statistics (the default of `numpy.percentile`). The median is the mean of the two middle values (the same as `p = 50`).
- **Text match.** Attributes are compared as exact text after conversion to text: `7` equals `"7"`; `Retail` does not equal `retail`. A missing attribute stays missing and never matches anything.
- **Missing** means no value (null or NaN). Arithmetic with a missing value gives missing.
- **Months between** two dates: `(year2 - year1) * 12 + (month2 - month1)`.

## 1. Inputs

**History.** One row per group x item x month, for **existing combos only**. Columns: group (optional), item, month, the numerator (and denominator) of each KPI, and the similarity attributes. More than one row for the same group, item and month is an **error**: stop and tell the user, because each duplicate would be counted twice in every percentile.

**Volume table** (only if some KPI is converted to dollars through a volume). One row per item x month: the item's full volume history plus the attributes used for similarity.

**New combos.** One row per combo to forecast: group, item, and any attributes already known.

**KPI definitions.** For each KPI: a name, a numerator column, a denominator column or none, a base (`volume`, the name of an earlier KPI, or none), and a zero-denominator mode (`drop` or `zero`). KPIs are listed in dependency order: a KPI whose base is another KPI comes after it.

Settings and defaults: [settings.md](settings.md).

## 2. Preparing the history (once per KPI)

**P1. Standardise.** Move each month to the first day of its month. Define the combo key as `(group, item)`; with no group, the key is the item alone and all items form one pool. Convert attribute values to text.

**P2. First-year trim.** For each combo, `t0` is its earliest month in the history. `age0 = months_between(t0, t)` for every row. If `trim_to_first_months` (default true), keep only rows with `age0 < H`. This is computed on all rows, *before* any row is dropped for an undefined rate.

**P3. Quality filter** (optional; applied to the trimmed rows). For each combo compute, on the filter's metric column:

- `total` = sum of the metric (missing values ignored)
- `life` = number of distinct `age0` values among the combo's rows
- `zeros` = number of rows where the metric equals 0 (a missing value is not zero)
- `zero_share = zeros / life`

Remove a combo if any of: `total == 0` (if `drop_if_total_zero`), `life < min_active_months` (default 5), `zero_share >= max_zero_share` (default 0.8). The three tests are independent, so their order does not matter. The removed combos are not used as neighbors.

**P4. Rate.** With `num` and `den` the KPI's columns:

| Mode | Row kept when | `rate` |
|---|---|---|
| no denominator | `num` present | `num` |
| `drop` | `den > 0` and `num` present | `num / den` |
| `zero` | `num` present | `0` if `den == 0`; missing if `den` is missing; else `num / den` |

Rows not kept are removed. In `zero` mode a kept row can have a missing rate.

**P5. Age.** For each combo, `t1` is the earliest month among its **kept** rows. `age = months_between(t1, t)`. Only `age <= H - 1` is used. Age 0 is therefore the first month with a usable row, and a gap in the middle of a combo's life is *not* collapsed: a row three calendar months after `t1` has age 3 whatever rows lie between.

Note the two ages: `age0` (from the combo's first row in the history; used for the trim and the quality filter) and `age` (from its first kept row; used for alignment).

## 3. Resolving a new combo's attributes

Let `F` be every attribute that appears in any cascade level. For each `f` in `F`, the value is the first of these that exists:

1. the value given in the new-combos row;
2. the value returned by the item parser, if one is configured (a function that reads attributes off the item id);
3. the first non-missing value of `f` in the **history rows of the same item, in any group**, in the table's row order;
4. the first non-missing value of `f` in the history rows that share the **fallback key** value (a column naming a parent entity the item belongs to), if a fallback key is configured.

Otherwise `f` is unknown. Steps 3 and 4 use the history as prepared for the KPI in question (after P1 to P4).

Record `attribute_source`: `unresolved` if any attribute in `F` is still unknown; otherwise `exact_item` if step 3 supplied at least one value; otherwise `fallback_key` if step 4 supplied at least one; otherwise `given`.

## 4. Finding neighbors (the cascade)

Input: the prepared history for the KPI, the target `(g, i)`, its resolved attributes `m`, and the cascade **levels**. By default the levels are the prefixes of the ordered `similarity_features`: all features, then all but the last, down to the first alone. Explicit levels may be given instead. Levels are listed strictest first.

1. **Pool** = prepared rows with `group == g` and `item != i`. If the pool is empty: no neighbors. Skip the combo, level `-1`.
2. **Eligible rows** = pool rows of combos that have at least `min_months` (12) distinct months in the pool.
3. If there are eligible rows, for each level `L` in order:
   - If any attribute of `L` is unknown in `m` (or not a column of the data), **skip** the level.
   - `subset` = eligible rows whose value equals `m` for every attribute of `L` (text match).
   - `n` = number of distinct combos in `subset`. If `n >= min_neighbors` (10), stop: the neighbors are `subset`, `feature_level = |L|`.
4. **Group fallback.** If no level qualified, the neighbors are **all pool rows** (including combos shorter than `min_months`), `n` = distinct combos in the pool, `feature_level = 0`.

Record `n_neighbors`, `feature_level` and a readable `matching_criteria`. The neighbor search depends only on the group, the resolved attributes (and the item only if the combo already exists in the history), so combos that share them can share one search.

## 5. Bands

Take the neighbor rows with `age <= H - 1`. Let `A` be the ascending list of ages present.

1. **Percentiles.** For each age in `A`, collect the non-missing rates at that age and compute each percentile of `percentiles` (default 10, 25, 50, 75, 90). If there are no values, all percentiles at that age are missing.
2. **Smoothing.** If `|A| >= 3`, smooth each percentile's curve (the values over `A`, in order, treated as consecutive even if an age is absent) with a Savitzky-Golay filter:
   - `n = |A|`; `w = min(smooth_window, n if n is odd else n - 1)`; if `w` is even, `w = w - 1`;
   - if `w < 3`, leave the curve unchanged;
   - otherwise polynomial order `min(2, w - 1)` and window `w`, with the usual edge handling (fit a polynomial to the first and last window).

   `smooth_window = 1` switches smoothing off.
3. **Optional ordering fix.** If `enforce_monotone_percentiles` (default false), sort each age's percentiles ascending.
4. **Floor.** If `floor_at_zero` (default true), replace values below 0 by 0.

Always in this order: percentiles, smoothing, optional sort, floor.

**Row layout.** For `h = 1 ... H` and each percentile `p`, the column `"{h}_{p}"` holds the value at age `h - 1`, or missing if that age is not in `A`.

## 6. Dollars

`absolute[h][p] = rate[h][p] x base[h]`, floored at 0 if `floor_at_zero`; missing if either factor is missing.

- **Volume base.** The item's volume forecast for forecast month `h` (section 8). One value per item and month.
- **KPI base.** The **median** (`p = 50`) absolute forecast of the base KPI for the same combo and month `h`. A KPI used as a base must therefore have 50 among its percentiles.
- **Month alignment.** Forecast month `h` of the combo is multiplied by base month `h`. Rate months count from the combo's own start, base months from the end of the history, so the join assumes the new combo goes live in the first forecast month.
- **No denominator.** The "rate" is the raw KPI; the absolute table equals the rate table (`abs_source = raw_value`).
- **No base for a combo** (policy `on_missing_base`): `fallback` (default) uses the bands of the neighbors' **raw numerator** (the same procedure of section 5, applied to the numerator column) and marks the row `neighbor_raw_fallback`; `blank` leaves it blank and marks it `no_base`. Count and report such rows. They are on the neighbors' scale, not the new combo's.
- **Order.** Compute KPIs in dependency order: volume forecast first, then each KPI.

The base is a single number per month, so the dollar band carries only the rate's spread, not the base's own uncertainty.

## 7. Output tables

For each KPI, one rate table and (if it has a base or no denominator) one absolute table, with one row per forecast combo: group, item, the resolved attributes, `attribute_source`, `items_in_group` (distinct items of the combo's group in the prepared history), `n_neighbors`, `feature_level`, `matching_criteria`, then the `{h}_{p}` columns; the absolute table also has `abs_source`. Also a table of skipped combos with a reason. Keep every diagnostic column: they are what lets a reader judge a row.

## 8. The volume forecast

One number per month per item, with a backtest error. Used as the dollar base.

**8.1 Prepare.** Per item and month: `y` = volume, plus the attributes. Refuse duplicate item-month rows. Within each item's own life (earliest to latest month), insert missing months with `y = 0` and forward/back-fill the attributes.

**8.2 Windows.** `today` = the latest month in the table (drop an incomplete month first). The **test window** is the 12 months ending at `today`. The **forecast window** is the `H` months after `today`. `train_bt` = rows before the test window.

**8.3 Which items.** Only **active** items: those with a row at `today`. `months(i)` = distinct months of item `i`. Items with `months >= volume_min_history` (13) get a backtest; younger active items are forecast without one.

**8.4 Routing.** The families tried depend on a month count:

| Months | Families |
|---|---|
| 36 or more | TS |
| 18 to 35 | ML and TS |
| 1 to 17 | ML and Stat |
| 0 | Stat |

**8.5 For an item with a backtest.**
1. `family_bt = route(months - 12)` (months before the test window).
2. Fit each method of `family_bt` on `train_bt` only (the item's own pre-test series for TS; one global model over all items' `train_bt` rows for ML; similar items searched in `train_bt` for Stat, with target month count `months - 12`). Forecast the 12 test months. Score each method against the actuals with **WAPE** (and MAPE, MAE). Rank by WAPE ascending. A method is excluded if its actuals sum to 0 or it has no valid pairs.
3. `family_final = route(months)`. Refit each method of `family_final` on all data and forecast the forecast window (Stat with target month count `months`).
4. **Choose** the first method in the ranking whose family is in `family_final` and whose final forecast is **plausible** (8.9). If none qualifies, compute the Stat family on all data and use `Stat_Ensemble`, marked as a fallback with no backtest score.
5. Floor the chosen forecast at 0.

**8.6 For a young item** (fewer than 13 months): `family = route(months)`, fit on all data, no backtest. Use `Stat_Ensemble` if it exists, otherwise the first method's column. No score.

**8.7 Statistical family** (borrow from similar items).

*Similar items.* Inputs: target item, `target_months` (the number of months of the target's history in the data being used), the population rows `D`, levels = prefixes of `volume_similarity_features` (default: the similarity features), `volume_min_similar` (10), `volume_min_similar_months` (12).
- The target's attributes are those of its first row in `D`. If the target has no row in `D`, there is no match.
- Pool = rows of items with at least `volume_min_similar_months` distinct months in `D`, excluding the target. Volume has **no group**: items from anywhere are candidates.
- For each level in order, keep pool rows equal to the target on every attribute of the level (attributes that are not columns of the data are dropped from the level; skip it if none remain). If the number of distinct items is at least `volume_min_similar`, use these rows.
- Otherwise use **all rows of all other items** (no month requirement).
- **Align.** For each chosen item: sort by month, drop its first `target_months` months, keep the rest only if the item has more than `target_months` months. The comparison is "what happens next at the same stage of life". If nothing is kept, use the unaligned rows.

*Forecast.* `basis` = the aligned similar rows if any, otherwise the target's own history. For each forecast step `k = 0 ... H-1` with calendar month `m(k)`:
- `level` = median of `y` over `basis` (if `basis` is empty, the median over `D`; missing becomes 0).
- **Seasonality index** per calendar month = (mean of `y` in that calendar month over `basis`) / (overall mean of `y` over `basis`), clipped to [0.2, 3.0]. It is 1 for every month if `basis` is empty or its mean is not positive. A month absent from `basis` has index 1.
- `Stat_Static = max(0, level)`.
- `Stat_Seasonal(k) = max(0, level x index[m(k)])`.
- **Trend.** Needs at least 3 `basis` rows. For each item in `basis`, number its rows `0, 1, 2, ...` in month order. For each position, average `y` over items. Need at least 3 positions. Fit a **Theil-Sen** line (median of pairwise slopes; intercept as in `scipy.stats.theilslopes`) to the position averages, giving `slope` and `intercept`. `offset = 0` if `basis` is similar items, `offset = ` the target's own month count if `basis` is its own history. If no trend can be fitted, `slope = 0`, `intercept = level`, `offset = 0`.
- `Stat_Trend_Seasonal(k) = max(0, (intercept + slope x (offset + k)) x index[m(k)])`.
- `Stat_Ensemble(k) = 0.30 x Static + 0.40 x Seasonal(k) + 0.30 x Trend_Seasonal(k)`.

**8.8 Time-series family** (one model per item, fitted to the item's gap-filled monthly series; a method that fails is omitted for that item):
- `TS_ARIMA`: ARIMA(1,1,1). `TS_SARIMA`: ARIMA(1,1,1) with seasonal (1,0,1) and period 12.
- `TS_ExpSmooth`: simple exponential smoothing (no trend, no seasonality).
- `TS_HoltWinters_Add`: additive trend and additive seasonality, period 12, estimated initial values. `TS_HoltWinters_Mul`: additive trend, multiplicative seasonality.
- `TS_CrostonSBA` (alpha 0.1) and `TS_TSB` (alpha_d 0.2, alpha_p 0.2), flat forecasts, defined below.
- Optionally `TS_Prophet`: multiplicative seasonality, yearly seasonality on, weekly and daily off, 5 changepoints, changepoint prior scale 0.05.

*Croston-SBA* (for intermittent volume). Let `z` = the values of the non-zero months in order and `p` = the gaps between non-zero months (the first gap counts from one month before the series starts, so it is the position of the first non-zero month plus 1). Smooth each with simple exponential smoothing started at its first value, `level = alpha x value + (1 - alpha) x level`. Forecast = `smoothed_z / smoothed_p x (1 - alpha / 2)`; 0 if there are no non-zero months.

*TSB.* Start `z =` the first non-zero value and `p =` the share of non-zero months. For each month in order: `p = p + alpha_p x ((1 if y > 0 else 0) - p)`; if `y > 0`, `z = z + alpha_d x (y - z)`. Forecast = `p x z`; 0 if there are no non-zero months.

**8.9 Machine-learning family** (one global model shared by all items, per training window).
- **Features** per item-month: the item's own lags, the calendar month, quarter and year, and the item's static attributes label-encoded. Lag set by the **shortest** series in the training data: 6 or more months: lags 1, 2, 3, 6 plus the mean of lags 1 to 3; 3 or more: lags 1, 2, 3; otherwise lag 1. Training rows are those where every lag feature exists.
- **Models.** LightGBM with Tweedie loss (variance power 1.5; 200 trees; learning rate 0.05; max depth 5; 20 leaves; min child samples 20; subsample 0.8; column sample 0.8). Optionally XGBoost with Tweedie loss (same shape) and CatBoost with RMSE loss (200 iterations, learning rate 0.05, depth 5). Method names `ML_LightGBM`, `ML_XGBoost`, `ML_CatBoost`.
- **Forecasting is recursive:** each predicted month becomes the next month's lag. Predictions are floored at 0 at the end.

**8.10 Metrics and plausibility.**
- `WAPE = 100 x sum(|actual - forecast|) / sum(|actual|)` over months where both exist; missing if the actuals sum to 0.
- `MAPE = 100 x mean(|actual - forecast| / |actual|)` over months where `actual != 0`.
- **Plausible**: let `M` be the item's historical maximum of `y` (a missing or non-positive `M` makes every forecast plausible). A forecast is rejected if any value is below `-0.05 x M` or above `5 x M`, or if it has no values.

**8.11 Output.** Per item: the 12 forecast values (columns `1` ... `H`; column 1 is the first month after `today`), and a summary row: chosen method, family, backtest WAPE and MAPE (blank without a backtest), months before the test window, total months, `today`. One failed item never stops the run: it goes to a skipped table with the reason.

## 9. Evaluation

**9.1 Leave-one-combo-out backtest.** There are no actuals for a new combo, so grade the method by pretending existing combos are new.
1. Candidates: combos with all `H` ages `0 ... H-1` present among their prepared rows (a full first year).
2. Choose up to `n_combos` at random with a fixed seed.
3. For each chosen combo: remove its rows from the prepared history; resolve its attributes only from the remaining rows (parser, same item elsewhere, or the fallback key taken from its own rows); produce its band (sections 4 and 5).
4. For each age with a non-missing actual rate and non-missing band edges: `inside = (lo <= actual <= hi)` with `lo` the lowest and `hi` the highest percentile (10 and 90). `coverage = 100 x mean(inside)` over its months. Do the same for the inner band (25 and 75). `width` = mean of `hi - lo`.
5. **Summary:** month-weighted coverage = `sum(coverage x months) / sum(months)` over combos, the same for the inner band, mean band width, median per-combo coverage. **Buckets:** the number of combos with coverage in 0-25, 26-50, 51-75 and 76-100 percent (a bucket `[a, b]` holds `a <= coverage < b + 1`). **By level:** combos, mean coverage and mean width per `feature_level`.

Nothing is refitted, so this is cheap. It grades rates by age; it does not test the volume forecast (use its own backtest WAPE).

**9.2 Attribute signal.** To rank candidate attributes, take the prepared rows with a finite rate, `N` of them, with grand mean `y_bar` and `SS_total = sum((y - y_bar)^2)`. For an attribute with `k` distinct values, `eta2 = sum over values (count x (mean_of_value - y_bar)^2) / SS_total` and `adjusted = 1 - (1 - eta2) x (N - 1) / (N - k)`. Rank the usable attributes by `adjusted`, descending. Report the group and the item the same way for scale only (they cannot be dropped from the cascade).

## 10. Known quirks, reproduced by default

- **Percentile crossing.** Each percentile curve is smoothed separately, so near the first month a lower percentile can end up slightly above the next one. `enforce_monotone_percentiles` removes this. The default keeps the original behaviour.
- **Silent scale change on a missing base.** With `on_missing_base = fallback` the absolute row is on the neighbors' scale. Always flag it.
- **Gaps in age.** The smoothing treats the list of ages present as consecutive.
- **Missing percentiles propagate.** An age where every neighbor's rate is blank (possible in `zero` mode) gives missing percentiles, and smoothing then spreads missing values to the nearby ages.
- **Group fallback ignores `min_months`.** Very young combos can be neighbors there.

## 11. Common implementation mistakes

| Mistake | Effect |
|---|---|
| Aligning neighbors by calendar month instead of age | Curves of different start dates are mixed |
| Counting age by row number instead of calendar months | Gaps shift ages |
| Smoothing before taking percentiles, or after flooring | Different numbers |
| Using `numpy`-style percentiles in some places and a different definition elsewhere | Small but systematic differences |
| Dropping the trim, the quality filter, or the `min_months` rule at the attribute levels | Different neighbor sets |
| Treating `0 / 0` as undefined in `zero` mode, or as 0 in `drop` mode | Rows kept or dropped wrongly |
| Letting a neighbor come from another group | Defeats the main restriction |
| Letting the held-out combo help predict itself in the backtest | Coverage looks better than it is |
| Using the newest, incomplete month in the volume table | The forecast learns a collapse |

## 12. Worked examples

Reproduce every number before trusting an implementation. Unless stated, defaults apply (`H = 12`, percentiles 10/25/50/75/90, `smooth_window` 5, floor at 0).

### 12.1 Percentiles

Twelve neighbors' rates at one age, sorted:

```
0.00010 0.00018 0.00022 0.00030 0.00035 0.00041 0.00050 0.00058 0.00066 0.00075 0.00098 0.00140
```

| Percentile | Value | Working |
|---|---|---|
| 10th | 0.000184 | `q = 1.1`: `0.00018 + 0.1 x (0.00022 - 0.00018)` |
| 25th | 0.000280 | `q = 2.75`: `0.00022 + 0.75 x (0.00030 - 0.00022)` |
| 50th | 0.000455 | mean of 0.00041 and 0.00050 |
| 75th | 0.0006825 | `q = 8.25`: `0.00066 + 0.25 x (0.00075 - 0.00066)` |
| 90th | 0.000957 | `q = 9.9`: `0.00075 + 0.9 x (0.00098 - 0.00075)` |

### 12.2 Smoothing

A 12-point curve (n = 12, so `w = 5`, order 2):

```
raw      : 0.000455 0.000446 0.000443 0.000306 0.000403 0.000434 0.000462 0.000565 0.000457 0.000446 0.000572 0.000396
smoothed : 0.0004705 0.0004294 0.0003995 0.0003633 0.0003719 0.0004327 0.0004932 0.0005141 0.0004800 0.0004871 0.0004648 0.0004427
```

A 5-point curve `0, 4, 1, 6, 2` (`w = 5`) smooths to `0.257143, 2.571429, 3.742857, 3.771429, 2.657143`.
A 4-point curve (`n` even, so `w = 3`, order 2) is returned **unchanged**, since a quadratic through a 3-point window fits it exactly. A curve of fewer than 3 points is never smoothed.

### 12.3 Rate modes and age

Four months from 2024-01, one combo.

| Mode | Data | Kept rows: (month, rate, age) |
|---|---|---|
| `drop` | numerator 1, 2, 3, 4; denominator 10, 0, missing, 20 | (2024-01, 0.1, 0), (2024-04, 0.2, **3**) |
| `zero` | numerator 0, 5, 3, 4; denominator 0, 10, missing, 20 | (2024-01, 0, 0), (2024-02, 0.5, 1), (2024-03, **missing**, 2), (2024-04, 0.2, 3) |

The second kept `drop` row has age 3, not 1: age counts calendar months from the first kept row.

### 12.4 First-year trim and age alignment

*Trim.* A combo has 18 months: rate 0.001 in the first 12 and 0.9 afterwards. After P2 only the first 12 remain, so the later value never enters a band.

*Alignment.* Ten neighbors in one group, each with rate `0.001 x (age + 1)`, five starting in 2024-01 and five in 2024-06. Aligned by age, every neighbor has the same value at each age, so for `h = 1 ... 12` the 10th, 50th and 90th percentiles all equal `0.001 x h` (with `smooth_window = 1`).

### 12.5 Quality filter

Four combos, 12 months each unless stated, metric = the KPI value: `ok` (0.001 every month), `allzero` (0 every month), `sparse` (non-zero only in month 1: zero share 11/12 >= 0.8), `short` (only 4 months: life 4 < 5). Only `ok` remains.

### 12.6 The cascade

One group; 18 combos with 12 months each; attribute `c` and `s`; rate in month 1: six items with `(c, s) = (X, N)` at 0.001, six with `(X, R)` at 0.002, six with `(Y, N)` at 0.003. Levels: `[c, s]`, then `[c]`. `min_neighbors = 5`.

| Target `(c, s)` | Level `[c, s]` | Level `[c]` | Result | Month-1 median rate |
|---|---|---|---|---|
| (X, N) | 6 | not reached | `feature_level 2`, `n 6` | 0.001 |
| (X, Z) | 0 | 12 | `feature_level 1`, `n 12` | 0.0015 |
| (Q, Q) | 0 | 0 | group fallback: `feature_level 0`, `n 18` | 0.002 |
| (X, missing) | skipped (an attribute is unknown) | 12 | `feature_level 1`, `n 12` | 0.0015 |
| any, in a group with no history | | | no neighbors: skipped | |

### 12.7 End to end, one KPI

One group; eleven items `I1 ... I11`, each with volume 1000 and KPI value `1000 x 0.001 x j` for item `Ij` (so a constant rate of `0.001 x j`) for 12 months; every item has attribute `c = X`. New combo: same group, a new item, `c = X`. `min_neighbors = 5`. Rate = value / volume.

Neighbors: 11 at `feature_level 1`. Every month `h = 1 ... 12`, smoothing leaves the constant curves unchanged:

| Percentile | Rate | Dollars with volume forecast 2,000,000 |
|---|---|---|
| 10 | 0.002 | 4,000 |
| 25 | 0.0035 | 7,000 |
| 50 | 0.006 | 12,000 |
| 75 | 0.0085 | 17,000 |
| 90 | 0.010 | 20,000 |

### 12.8 A KPI that depends on another KPI

Eight neighbors in one group, 12 months each, volume 1000, `k1 = 2.0` and `k2 = 0.1` every month, same attribute as the new combo. KPI 1 is `k1 / volume` (base: volume); KPI 2 is `k2 / k1` in `zero` mode (base: KPI 1). Volume forecast for the new item: 1,000,000 every month.

| Step | Median in month 1 |
|---|---|
| KPI 1 rate | 0.002 |
| KPI 1 dollars = 0.002 x 1,000,000 | 2,000 |
| KPI 2 rate | 0.05 |
| KPI 2 dollars = 0.05 x 2,000 (KPI 1's median) | 100 |

### 12.9 Statistical forecast with no similar items

History for one item, Jan to Dec 2024: `y = 100 + (100 / 11) x k` for `k = 0 ... 11` (100, 109.0909, ..., 200). No similar items, so the basis is the item's own history; forecast Jan to Dec 2025. `level` = median = 150; each calendar month occurs once, so the seasonality index of a month is its value / 150 (all inside 0.2 to 3.0), and the Theil-Sen fit on positions 0 ... 11 gives `slope = 100 / 11`, `intercept = 100`, `offset = 12`.

| Month | Static | Seasonal | Trend + seasonal | Ensemble |
|---|---|---|---|---|
| 2025-01 | 150.0 | 100.0000 | 139.3939 | 126.8182 |
| 2025-02 | 150.0 | 109.0909 | 158.6777 | 136.2397 |
| 2025-03 | 150.0 | 118.1818 | 179.0634 | 145.9917 |
| 2025-04 | 150.0 | 127.2727 | 200.5510 | 156.0744 |
| 2025-05 | 150.0 | 136.3636 | 223.1405 | 166.4876 |
| 2025-06 | 150.0 | 145.4545 | 246.8320 | 177.2314 |
| 2025-07 | 150.0 | 154.5455 | 271.6253 | 188.3058 |
| 2025-08 | 150.0 | 163.6364 | 297.5207 | 199.7107 |
| 2025-09 | 150.0 | 172.7273 | 324.5179 | 211.4463 |
| 2025-10 | 150.0 | 181.8182 | 352.6171 | 223.5124 |
| 2025-11 | 150.0 | 190.9091 | 381.8182 | 235.9091 |
| 2025-12 | 150.0 | 200.0000 | 412.1212 | 248.6364 |

Working for January: trend + seasonal = `(100 + (100/11) x (12 + 0)) x (100 / 150) = 209.0909 x 0.6667 = 139.3939`; ensemble = `0.3 x 150 + 0.4 x 100 + 0.3 x 139.3939 = 126.8182`.

### 12.10 Routing, plausibility, WAPE, intermittent methods

- Routing: 40 months gives TS; 36 gives TS; 35 gives ML and TS; 18 gives ML and TS; 17 gives ML and Stat; 1 gives ML and Stat; 0 gives Stat.
- WAPE of actual `[100, 100]` against forecast `[90, 130]` = 100 x (10 + 30) / 200 = **20**. WAPE is missing if the actuals sum to 0.
- Plausibility with history `[10, 20, 30]` (`M = 30`; limits -1.5 and 150): forecast `[5, 10, 140]` is plausible; `[5, 10, 160]` is not (above 150); `[-2, 4, 5]` is not (below -1.5); `[-1.4, 4, 5]` is plausible.
- Intermittent series `[0, 10, 0, 0, 10, 0, 0, 0, 10, 0]`: non-zero values 10, 10, 10 at positions 1, 4, 8; gaps 2, 3, 4. Smoothed size = 10; smoothed gap with alpha 0.1: 2, then 2.1, then 2.29. **Croston-SBA** = `10 / 2.29 x 0.95` = **4.148472**. **TSB** (alpha_d = alpha_p = 0.2, start `z = 10`, `p = 0.3`) = **2.913027**.

### 12.11 Grading arithmetic

A held-out combo with actual rates `0.010, 0.020, 0.030, 0.040` in months 1 to 4 and a 10th-90th band `[0.005, 0.015]`, `[0.010, 0.025]`, `[0.035, 0.050]`, `[0.020, 0.045]`. Inside: yes, yes, no, yes: coverage 75%, which falls in the 51-75% bucket. Mean width = (0.010 + 0.015 + 0.015 + 0.025) / 4 = 0.016250.
