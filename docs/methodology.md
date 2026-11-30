# Methodology

This page explains the method end to end and why each step exists. Details of each part are on their own pages: [similarity](similarity-matching.md), [rate models](rate-models.md), [the dollar chain](absolutes.md), [the volume forecast](volume-forecast.md), [evaluation](evaluation.md). The exact definition of every step, with worked examples, is in the [specification](specification.md); implement from that.

## 1. The cold-start problem

A forecast usually extrapolates a series from its own past. A **cold-start combination** has no past: it is a (group, item) pair that has never appeared in the data, so there is no series to extrapolate. The group and the item may each exist elsewhere (the group has other items, the item lives in other groups), but this exact pair is new.

Two facts shape the method:

- **Zero history means no dollars to scale.** So each KPI is forecast as a *rate* (a share of some base) and converted to dollars afterwards.
- **A single number would be false precision.** Comparable combinations disagree a lot, and a point forecast hides that. The method returns a range whose width *is* the disagreement.

## 2. The pipeline

```mermaid
flowchart TD
    H["History table<br/>group x item x month"] --> T["Trim to each combo's first 12 months<br/>(+ optional quality filter)"]
    T --> R["Rate per month<br/>numerator / denominator"]
    R --> N["Neighbors of the new combo<br/>(same group, similarity cascade)"]
    N --> A["Align by age"]
    A --> B["Percentile bands per age<br/>+ light smoothing"]
    B --> D1["Rate band"]
    VH["Volume history per item"] --> VF["Volume forecast<br/>(routing + backtest)"]
    VF --> D2["Dollar band = rate band x volume"]
    D1 --> D2
    D2 --> M["Median dollar forecast"]
    M --> D3["Dependent KPI:<br/>rate band x that median"]
```

The same steps run for every KPI. Only the definition of the rate and the dollar base change.

## 3. Step by step

### 3.1 Prepare: first year, valid months

Each existing combo is cut to its **first 12 calendar months** (`trim_to_first_months`). Later months say nothing about how a new combination starts. Then the monthly rate is computed, and months where the rate is undefined are dropped (for example a month with no volume). Age is counted from the first *valid* month, so age 0 is the first month where the rate exists.

An optional **quality filter** removes combos that make poor neighbors: total of zero, fewer than 5 active months, or 80% or more zero months. The bands then describe combinations that behaved like real, active ones.

### 3.2 Find neighbors

The pool is every *other* item in the **same group**. Inside it, the cascade requires an exact match on the item's attributes, strictest level first, and loosens one attribute at a time until a level has at least 10 distinct neighbor items. If none does, every other item in the group is used. If the group has no other item, the combination is skipped.

Why the group first: in the original data the context a combination lives in carried far more of the variation than the descriptive attributes did, so mixing groups would blur exactly what is most informative. Why a cascade and not a similarity score: it is easy to explain, easy to audit (the level and the neighbor count are reported for every row), and it always produces an answer. See [similarity-matching.md](similarity-matching.md).

An example of the search for one new combo (made-up counts):

| Level tried | Distinct neighbors found | Enough (10 or more)? |
|---|---|---|
| 4 attributes | 2 | no, loosen |
| 3 attributes | 4 | no, loosen |
| 2 attributes | 8 | no, loosen |
| 1 attribute | 17 | **yes: use these 17 and stop** |
| (group fallback) | 64 | not reached |

### 3.3 Align by age

Each neighbor's months are re-indexed by its own age: month 1 is its first month, month 12 its twelfth. A combination that started in 2022 and one that started in 2024 are compared at the same stage of life, which matters because new combinations usually ramp up.

| Neighbor | First month | Its month 1 | Its month 2 |
|---|---|---|---|
| A | Jan 2022 | Jan 2022 | Feb 2022 |
| B | Mar 2024 | Mar 2024 | Apr 2024 |

Both neighbors' month-1 values go into the month-1 percentile, although they are two years apart on the calendar.

### 3.4 Percentiles and smoothing

At each age, take the 10th, 25th, 50th, 75th and 90th percentile of the neighbors' rates. The 10th to 90th band holds the middle 80% of what neighbors did, and the 25th to 75th the middle 50%. Each of the five curves is then smoothed with a Savitzky-Golay filter (window 5, order 2), because each age has only a handful of neighbors and the raw curves are jagged. Values are floored at zero for KPIs that cannot be negative.

This is a description of what comparable combinations did. It is not a statistical guarantee for the new one, which can fall outside. [Evaluation](evaluation.md) measures how often it does.

### 3.5 Dollars

`dollars = rate x base`, for every month and percentile, floored at zero. The base is a forecast of the item's volume, or, for a KPI that is a ratio of another KPI, that KPI's median dollar forecast. The base is one number per month, so the dollar band carries only the **rate's** spread; the base's own uncertainty is not added. See [absolutes.md](absolutes.md).

### 3.6 The volume forecast

The dollar base is forecast per item, by a separate process: hold out the last 12 months, route by history length to families of methods (time series for long histories, machine learning and time series for medium, similar-item statistics for short), rank by backtest error, refit the winner on all data and forecast 12 months. See [volume-forecast.md](volume-forecast.md).

## 4. What was tried, and what was kept

The final method is the simplest of many that were tried. Findings are summarised without numbers because they depend on the original data, not on the method.

**For the volume forecast**
- Per-item time-series models are best for long histories; gradient-boosting models for medium; simple statistics borrowed from similar items for very short ones. The routing by history length follows from that.
- A single machine-learning model across all items, an out-of-fold variant, and a more granular aggregation were all insufficient.

**For the KPIs**
- Machine-learning models predicting KPI values from item attributes, similarity features and the volume, in several feature variants (with and without volume, with and without similarity, cascaded on an upstream KPI), had high error and did not beat the neighbor percentiles.
- Deriving one KPI from two others (net = gross minus adjustments) was less accurate than predicting it directly, because errors compound.
- An alternative similarity method from another team was tested as a replacement and as extra features. It was not adopted.
- Four ways to build a range around point predictions were compared: bootstrap, empirical percentiles of neighbors, a functional envelope, and a weighted envelope. The empirical percentiles gave the highest coverage and were selected.

**Follow-on checks, none of which beat the selected method**
- A hurdle model separating "will it produce anything" from "how much". It gave a useful zero-probability diagnostic but did not narrow the bands.
- Conformal calibration of the band edges: no correction was needed.
- A Tweedie GLM and gradient-boosted quantile regression on the item attributes: predictions were nearly identical for every combination, because the attributes carry little signal.
- A survival-style curve of "still zero by month N": a diagnostic, not a forecast.
- An additive effects model (a group effect plus an effect for the item's parent entity): the added effect was real, but the model did not beat the selected method on held-out data.
- Enriching items with external classification data: negligible extra signal.

The common thread is that **descriptive attributes explain little of the variation**, so models built on them have little to learn, while the neighbors' actual curves already contain whatever signal there is. That is why the method restricts to the same group and then uses attributes only to pick the *most comparable* neighbors, falling back gracefully when there are too few.

## 5. Design principles to keep when you adapt it

1. **Output a range, with diagnostics.** Never drop the neighbor count and matching level.
2. **Compare by age, not by date.**
3. **Forecast rates, then multiply.** Do not extrapolate dollars for something with no dollars.
4. **Restrict to the same group before matching attributes** (if your data has a meaningful group).
5. **Use attributes to choose neighbors, not to fit a model.** If attributes carry little signal, a model on them will not help.
6. **Make the fallback explicit.** When the data cannot support a strict match, the output must say which looser rule was used.
7. **Judge by a backtest on your own data.** Coverage and width, together.
