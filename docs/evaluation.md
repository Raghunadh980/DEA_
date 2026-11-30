# Evaluating the bands on your data

A new combination has no actuals, so you cannot grade a forecast of it directly. Instead, **pretend existing combinations are new**: hide one, forecast it as if it had never been seen, and compare with what really happened in its first year. Because the method is a lookup and not a trained model, nothing needs refitting, so this is fast.

Exact procedure: [specification.md section 9](specification.md#9-evaluation).

## The leave-one-combo-out backtest

1. Take up to `n_combos` (for example 100) existing combos that have a **full first year** (all 12 ages present), chosen at random with a **fixed seed**, so the same combos are graded each time you compare settings.
2. For each, **remove its rows**, resolve its attributes only from other rows (given by the parser, the same item elsewhere, or the fallback key taken from its own rows), and forecast its rate band exactly as for a truly new combo.
3. For each of its 12 months, check whether the **actual rate fell inside** the predicted band (10th to 90th percentile by default; 25th to 75th too).
4. Summarise.

A combo never helps predict itself.

## The outputs

| Output | What it tells you |
|---|---|
| Coverage, 10th-90th | Share of graded months where the actual fell inside the 10th-90th band, over all hidden combos (month-weighted). A perfectly calibrated band for an exchangeable combo would give about 80% |
| Coverage, 25th-75th | Same for the inner band (about 50% if calibrated) |
| Mean band width | The average width of the 10th-90th band, in rate units |
| Buckets | How many combos landed in 0-25%, 26-50%, 51-75% and 76-100% coverage |
| By level | Coverage and width split by the cascade level that picked the neighbors (`feature_level`) |
| Per combo | One row per hidden combo, for finding the badly missed ones |

## Reading the result

### Read coverage and width together

A very wide band is easy to land inside, so high coverage alone proves little. A useful band is **narrow enough to be informative and wide enough to be honest**. Report both. If coverage is far below the nominal level, the neighbors are not comparable enough: revisit [the similarity design](similarity-matching.md). If it is far above, the bands may be wider than they need to be.

### Read the split by level

If strict levels have good coverage and the group fallback has poor coverage, then fallback combos need a caveat when you deliver the forecast, and `feature_level` in the output tells the reader which is which.

## Using it to choose settings

Run the backtest with two or three sensible alternatives and pick by the numbers. For example, with `min_neighbors` at 6, 10 and 15, record the month-weighted 10th-90th coverage and the mean band width for each, using the **same seed** and the same number of combos. Choose the setting with the best balance of coverage and width.

Do not tune settings on the new combos you are about to forecast; they have no actuals. Tuning on the backtest set is the honest version.

## Limits

- **It grades rates, by age.** It does not test the volume forecast (use its own backtest WAPE, in the volume summary) and it does not test calendar effects.
- **Hidden combos come from the same data the method uses,** so a group with few combos is graded on few neighbors, as a real new combo in that group would be.
- **Coverage is an average.** Some combos will be badly missed whatever the average says; look at the per-combo table and the buckets.
- **It cannot prove the band is right for one specific new combo.** It measures how the method has behaved on comparable combos.
