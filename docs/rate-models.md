# Rate models: how a KPI band is built

Exact algorithm: [specification.md](specification.md) sections 2 to 5. This page explains it in plain language.

The same algorithm serves every KPI. In the project this was extracted from, it ran for three KPIs, and only the definition of the rate differed:

| KPI | Meaning | Rate forecast | Dollar base used later |
|---|---|---|---|
| NPV | net payment variance (savings) | NPV / Paid | the Paid (volume) forecast |
| GPV | gross payment variance | GPV / Paid | the Paid (volume) forecast |
| APV | adjusted payment variance (adjustments) | APV / GPV | the GPV forecast |

A KPI is declared by four things: a numerator column, a denominator column (or none), a base, and a zero-denominator mode.

| KPI | numerator | denominator | base | zero-denominator mode |
|---|---|---|---|---|
| `npv` | `npv` | `paid` | volume | `drop` |
| `gpv` | `gpv` | `paid` | volume | `drop` |
| `apv` | `apv` | `gpv` | `gpv` | `zero` |

## There is no training

For each new combo the method looks up neighbors and takes percentiles. Changing the method means changing settings, not retraining. Because nothing is fitted, a backtest is cheap ([evaluation.md](evaluation.md)).

## Input

`history`: one row per **group x item x month**, with

| Column | Role |
|---|---|
| group, item, time | which combo and which month (months are normalised to the first of the month) |
| each KPI's numerator and denominator columns | the values the rate is built from |
| the similarity attributes | matched exactly, as text |

`new combos`: one row per combo to forecast, with the group and item columns, plus any attributes you already know. The combos must not already exist in the history; if one does, it is forecast anyway with its own rows excluded from its pool.

**Refuse duplicate rows** for the same group, item and month, because each would be counted twice in every percentile.

## Steps

1. **Trim.** Keep each combo's first `horizon` (12) calendar months, counted from its first row in the history.
2. **Quality filter** (optional). Remove combos whose total is zero, with fewer than 5 active months, or with 80% or more zero months, so they cannot act as neighbors.
3. **Rate.** `rate = numerator / denominator` per month.

   | Mode | Zero or missing denominator | Row kept? | Use for |
   |---|---|---|---|
   | `drop` (default) | rate undefined | no | a volume-style denominator, where zero means "no data" |
   | `zero` | `0 / 0` is a real `0`; a missing denominator gives a blank rate | yes, if the numerator exists | a ratio of two KPIs, where "no gross amount" means "no adjustment" |

   With no denominator the raw numerator is the "rate" and no dollar base is needed.
4. **Age.** Age 0 is the combo's first month with a valid rate. Only ages 0 to 11 are used.
5. **Resolve the new combo's attributes** and **find neighbors** ([similarity-matching.md](similarity-matching.md)). The result depends only on the group and the attributes, so combos that share them can reuse one search.
6. **Percentiles** per age over the neighbors' rates (linear interpolation between sorted values). A neighbor shorter than 12 months simply does not contribute to the later ages.
7. **Smooth** each percentile curve (Savitzky-Golay, window 5, order 2; window shortened to fit; skipped for fewer than 3 months; a window of 1 switches it off).
8. **Floor at zero** because smoothing can undershoot just below zero next to a sharp change. Skip this for a KPI that can be negative.
9. **Write the row.** Forecast month `h` is age `h-1`. Columns are `{h}_{p}`: `1_10`, `1_25`, `1_50`, `1_75`, `1_90`, `2_10`, ... A month no neighbor reached is blank.
10. **Dollars** (optional): multiply by the base ([absolutes.md](absolutes.md)).

A worked example of step 6, one age, twelve neighbors sorted by rate:

```
0.00010 0.00018 0.00022 0.00030 0.00035 0.00041 0.00050 0.00058 0.00066 0.00075 0.00098 0.00140
```

The 10th percentile is `0.00018 + 0.1 x (0.00022 - 0.00018)` = 0.000184, the median is midway between 0.00041 and 0.00050 = 0.000455, and the 90th is 0.000957. More worked examples, with every number, are in [specification.md section 12](specification.md#12-worked-examples).

## Output

Per combo, a rate row and (if there is a base) an absolute row with these columns:

| Column | Meaning |
|---|---|
| group and item columns | the combo |
| the similarity attributes | the resolved values used for matching |
| `attribute_source` | `given`, `exact_item`, `fallback_key` or `unresolved` |
| `items_in_group` | distinct items in the combo's group in the history |
| `n_neighbors` | distinct neighbor items at the winning level |
| `feature_level` | attributes matched: 4, 3, 2, 1; `0` = group fallback; `-1` = no neighbors |
| `matching_criteria` | readable description of the match |
| `1_10` ... `12_90` | the band, as rates in the rate table, as dollars in the absolute table |
| `abs_source` (absolute table only) | `rate_x_base`, `raw_value`, `neighbor_raw_fallback` or `no_base` |

**Keep the diagnostic columns.** A band from 3 neighbors at a loose level is weaker evidence than one from 40 at a strict level, and a reader can only tell if the file says so.

## Things to know

- **Percentile order.** Each percentile curve is smoothed on its own, so near the first month a lower percentile can end up slightly above the next one (for example 10th above 25th). The original method left this as is, so the default does too. Sorting the percentiles within each month afterwards (`enforce_monotone_percentiles`) removes the crossing.
- **Months without neighbors** are blank, not zero.
- **Zero months are real.** Many KPIs are exactly zero in many months, so a low percentile can be 0.
- **One shared cutoff.** There is no per-combo start date: forecast month 1 means the combo's first month, and the dollar base is aligned the same way ([absolutes.md](absolutes.md)).
- **First year only.** If full histories are passed they are trimmed automatically. Switch the trim off only if you want later months to count.
