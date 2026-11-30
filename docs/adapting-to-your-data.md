# Adapting the method to your data

Your columns will not match the ones used in these docs, and what counts as "similar" will differ. Nothing in the algorithm depends on any particular column names: you describe your data with a small set of settings ([settings.md](settings.md)) and implement the [specification](specification.md) in your own stack. This page is the procedure, for a person or for an AI assistant ([AGENTS.md](../AGENTS.md) points here).

## 0. Does the method fit?

All three must hold:

1. The thing you forecast **has no history of its own** (a new pair, product, store, campaign, cohort).
2. **Comparable existing things exist** with their early life recorded, and they can be grouped by some context.
3. A **range** is an acceptable answer.

If the thing already has history, you do not need the cold-start part: use the [volume forecast](volume-forecast.md) on its own (task B in [AGENTS.md](../AGENTS.md)), which forecasts items from their own history. If there is no comparable existing thing at all, no data-driven method can help.

## 1. Shape your data

Two tables, plus a list of what to forecast.

**`history`**: one row per **group x item x month**. Required columns: the group (optional), the item, the month, and for each KPI its numerator (and denominator). Add the similarity attributes as columns. Rules:

- One row per group x item x month. Aggregate first if you have more (refuse duplicates).
- Each combo's history should **start at its first real month**. Leading all-zero rows before launch shift its age.
- Months are calendar months. Any date in the month works (normalised to the first).
- Include **only existing combinations**. The combos to forecast must be absent.

**`volume`** (only if some KPI is converted to dollars through a volume): one row per **item x month**, the item's full volume history, plus the attributes used for similarity. Drop an incomplete newest month.

**`new combos`**: one row per combo to forecast: the group column, the item column, and any attributes already known (others are parsed from the id or looked up).

## 2. Map your columns

| Role | Setting | Example |
|---|---|---|
| Context neighbors must share (or none) | `group` | `region`, `customer`, `programme` |
| What is new inside a group | `item` | `product`, `plan`, `campaign` |
| The month | `time` | `month` |
| Base volume | `volume` | `units`, `reach`, `eligible_accounts` |
| Item attributes for similarity, most important first | `similarity_features` | `category, channel, tier` |
| A parent entity to borrow attributes from for unseen items | `attribute_fallback_key` | `brand`, `vendor` |
| A function reading attributes off the item id | `item_parser` | reads category and channel out of an id such as `NORTH_A_1` |
| KPIs | one definition per KPI | `revenue`, `margin`, `refunds` |

For each KPI: `numerator` (the value), `denominator` (what it is a share of, or none), `base` (where dollars come from: `volume`, an earlier KPI's name, or none), `on_zero_denominator` (`drop` or `zero`; see [rate-models.md](rate-models.md)).

## 3. Decide the special cases

| Your situation | Setting |
|---|---|
| No denominator: forecast the raw value | no denominator (then no `base` is needed) |
| No group: everything is one pool | leave `group` unset |
| No volume: rates or raw values only | omit `volume`; no base, or no denominator |
| No usable attributes | empty `similarity_features` (group fallback only) |
| A KPI that is a ratio of another KPI | `base` = that KPI's name, listed after it, `on_zero_denominator = zero` |
| A KPI that can be negative | `floor_at_zero = false` |
| Horizon other than 12 months | `horizon` (the first-year trim follows it) |
| You already have a volume forecast | use it as the base table (item column, columns `1` .. `horizon`); skip the volume forecast |

## 4. Design the similarity

Follow [similarity-matching.md](similarity-matching.md): compute the attribute signal, order the attributes, read the cascade report for a few targets, choose `min_neighbors`.

## 5. Implement, verify, then validate and forecast

1. **Implement** the specification in your stack. A typical Python choice is pandas and numpy for the tables and percentiles, scipy for the smoothing and the Theil-Sen trend, statsmodels for the time-series methods and LightGBM for the machine-learning family, but anything that follows the definitions is fine.
2. **Verify** by reproducing every worked example in [specification.md section 12](specification.md#12-worked-examples). Do this before touching real data.
3. **Backtest** on your data ([evaluation.md](evaluation.md)).
4. **Forecast** the new combos and save the tables with their diagnostic columns.

## Worked examples in other domains

These illustrate how the mapping changes, with made-up column names.

### A. New product launching in a market, revenue as a share of reach

Group = `market`, item = `product`. Existing (market, product) pairs have revenue and reach by month. A product launching in a new market has no rows there, but exists in other markets.

| Setting | Value |
|---|---|
| `group`, `item`, `time`, `volume` | `market`, `product`, `month`, `reach` |
| `similarity_features` | `category`, `price_band`, `launch_type` |
| `attribute_fallback_key` | `brand` |
| KPI | `revenue` / `reach`, base volume |

Watch: `price_band` should be a binned version of price (exact matching needs discrete values). `reach` needs a forecast per product: the volume forecast, or your marketing plan as a base table.

### B. A brand-new store, sales ramp-up, no volume

Group = `region`, item = `store`. A new store is an item **no group has ever seen**, so its attributes must be given in the new-combos table (there is nothing to look up). The KPI is the raw monthly sales ramp, so there is no denominator and no base.

| Setting | Value |
|---|---|
| `group`, `item`, `time` | `region`, `store`, `month` |
| `similarity_features` | `format`, `size_band`, `location_type` |
| KPI | `sales`, no denominator |
| New combo | region `North`, store `N-NEW-1`, format `express`, size band `small`, location type `mall` |

Watch: raw sales differ by store size, so consider a size attribute near the front, or forecast sales per square metre (denominator `area`, mode `drop`) and convert with a base.

### C. A marketing campaign, conversions per impression, then cost

Group = `channel`, item = `campaign`. Conversions per impression is the rate, impressions the volume. A second KPI, cost per conversion, is a ratio of another KPI.

| KPI | numerator | denominator | base | mode |
|---|---|---|---|---|
| `conversions` | `conversions` | `impressions` | volume | `drop` |
| `cost` | `cost` | `conversions` | `conversions` | `zero` |

Watch: `cost` depends on `conversions`, so it is listed after it and uses its median dollar forecast.

## Common problems

| Symptom | Likely cause | Fix |
|---|---|---|
| Every combo uses the group fallback | Attributes too fine or too weak, groups too small | Attribute signal and cascade report; bin numeric attributes, merge rare values, fewer attributes |
| Attributes never match though values look equal | `7` vs `"7"`, case or whitespace | Values are matched as exact text; clean them in the source |
| Very wide bands | Neighbors disagree, or fallback was used | Check `feature_level` and `n_neighbors`; improve similarity; report the width honestly |
| Bands look shifted in time | History rows before the launch | Start each combo at its first real month |
| `abs_source` is `neighbor_raw_fallback` | No base for that item | Supply the base, or use the `blank` policy |
| Item skipped in the volume forecast | Not active in the latest month, or not in the volume table | Expected for inactive items |
| Many `unresolved` attributes | New items lack an attribute | Provide an item parser, `attribute_fallback_key`, or give attributes in the new-combos table |
| Your numbers differ from the worked examples | A rule from the specification was missed | Compare with [specification.md section 11](specification.md#11-common-implementation-mistakes) |
