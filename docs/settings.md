# Settings, output layouts and vocabulary

The method is controlled by a small set of settings. The names below are the ones used throughout these docs; use the same names in your own implementation so the docs and the code stay in step. Exact definitions of what each setting does are in [specification.md](specification.md).

## Settings

**What your columns are (required)**

| Setting | Meaning |
|---|---|
| `item` | Column identifying the item, the thing that is new inside a group |
| `time` | The month column (any date in the month; it is moved to the first of the month) |
| `similarity_features` | The item attributes that define "similar", **most important first**. The last one is dropped first. An empty list means group fallback only |
| KPI definitions | For each KPI: `name`, `numerator` column, `denominator` column or none, `base` (`volume`, the name of an earlier KPI, or none), `on_zero_denominator` (`drop` or `zero`) |

**Structure (optional)**

| Setting | Default | Meaning |
|---|---|---|
| `group` | none | The context neighbors must share. None means all items form one pool |
| `volume` | none | Column with the base volume (item level), needed if a KPI has `base = volume` |

**Similarity (optional)**

| Setting | Default | Meaning |
|---|---|---|
| `similarity_levels` | prefixes of `similarity_features` | Explicit cascade levels, strictest first, instead of prefixes |
| `attribute_fallback_key` | none | A column shared by items and a parent entity, to borrow attributes for unseen items |
| `item_parser` | none | A function that reads attributes off an item id |
| `min_neighbors` | 10 | Distinct neighbor items wanted at a level |
| `min_months` | 12 | Months of data a neighbor needs at the attribute levels |

**Method (optional)**

| Setting | Default | Meaning |
|---|---|---|
| `horizon` | 12 | Months forecast, and the length of the first-year trim |
| `percentiles` | 10, 25, 50, 75, 90 | Ascending, between 0 and 100. A KPI used as a base needs 50 |
| `smooth_window` | 5 | Savitzky-Golay window, odd. 1 switches smoothing off |
| `floor_at_zero` | true | Floor bands at 0. Set false for a KPI that can be negative |
| `enforce_monotone_percentiles` | false | Sort the percentiles within each month after smoothing. The default reproduces the original method, which can cross (see [specification.md](specification.md#10-known-quirks-reproduced-by-default)) |
| `trim_to_first_months` | true | Keep only each combo's first `horizon` months |
| `quality_filter` | none | `metric` column, `drop_if_total_zero` (true), `min_active_months` (5), `max_zero_share` (0.8) |
| `on_missing_base` | fallback | `fallback` (neighbors' raw values, flagged) or `blank` |

**Volume forecast (optional)**

| Setting | Default | Meaning |
|---|---|---|
| `volume_similarity_features` | `similarity_features` | Attributes for the similar-item ladder |
| `volume_min_similar` | 10 | Similar items needed at a level |
| `volume_min_similar_months` | 12 | History a similar item needs |
| `volume_min_history` | 13 | Months needed for a backtest (12 test + at least 1 to train) |

Sanity checks to apply to settings: a KPI's `base` must name an **earlier** KPI (or `volume`); a KPI used as a base needs percentile 50; `percentiles` ascending in 0 to 100; `horizon >= 1`; `smooth_window` odd.

## Output layouts

**Rate table and absolute table** (one pair per KPI), one row per forecast combo:

| Column | Meaning |
|---|---|
| group and item (your column names) | the combo |
| the similarity attributes | the resolved values used for matching |
| `attribute_source` | `given`, `exact_item`, `fallback_key` or `unresolved` |
| `items_in_group` | distinct items in the combo's group in the prepared history |
| `n_neighbors` | distinct neighbor items at the winning level |
| `feature_level` | attributes matched (4, 3, 2, 1); `0` = group fallback; `-1` = no neighbors |
| `matching_criteria` | readable description of the match |
| `1_10` ... `12_90` | the band, columns named `{month}_{percentile}`; rates in the rate table, dollars in the absolute table |
| `abs_source` (absolute table only) | `rate_x_base`, `raw_value`, `neighbor_raw_fallback` or `no_base` |

**Skipped table:** group, item, reason.

**Volume forecast:** a wide table, one row per item, the item column then columns `1` ... `12` (column 1 is the first month after the latest month of the input); and a summary table with `method`, `family`, `backtest_WAPE`, `backtest_MAPE`, `train_months_at_backtest`, `history_months`, `as_of`; plus a skipped table.

**Backtest:** a per-combo table (group, item, `feature_level`, `n_neighbors`, `attribute_source`, months graded, coverage, inner coverage, mean band width), a summary row, a bucket table and a by-level table. See [evaluation.md](evaluation.md).

## Vocabulary

These docs use neutral words. The project this was extracted from used:

| Here | Original project |
|---|---|
| group | DP (decision point) |
| item | PSK (a payer, claim type and insurance key together) |
| combo | DP-PSK combination |
| volume | Paid |
| KPI `npv` | NPV, net payment variance (savings) |
| KPI `gpv` | GPV, gross payment variance |
| KPI `apv` | APV, adjusted payment variance (adjustments) |
| similarity attributes | claim type, insurance key, customer segment, Blues indicator |
| attribute fallback key | the payer a PSK belongs to |
