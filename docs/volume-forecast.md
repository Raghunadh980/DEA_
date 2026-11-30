# The volume forecast (the dollar base)

Exact rules: [specification.md section 8](specification.md#8-the-volume-forecast).

A rate band says "what share of volume". Dollars need the volume itself. This part forecasts the next 12 months of volume for each **item** (in the original project: the "Paid" forecast per PSK). It produces **one number per month, not a range**; how far to trust it is given by its backtest error (WAPE), reported alongside.

If you already have a volume forecast from elsewhere, you do not need this part. Build a table of the shape described in [absolutes.md](absolutes.md) and use it as the base.

**This part also works on its own.** It needs nothing from the cold-start bands: given a table of item, month and volume, it forecasts every active item and reports each one's backtest error. Use it as a plain forecaster for items that already have history, with the procedure for task B in [AGENTS.md](../AGENTS.md). In that case the only settings you need are `item`, `time`, `volume`, `horizon`, and optionally `volume_similarity_features` (set it directly; without attributes the statistical family uses all other items). Validation is the per-item backtest WAPE below, not the leave-one-combo-out backtest of the cold-start part.

## Input

A volume table with one row per **item x month**: the item, the month, the volume, plus the item attributes used for similarity.

- Use the item's **full** volume history, not only the months where a combination exists. The table has no group: the same item has the same volume whichever group it appears in.
- **Drop the newest month if it is still arriving.** The latest month in the table is treated as "today", and a partial month would be learned as a collapse.
- Only **active** items (a row in the latest month) are forecast. An item that stopped before the latest month has no forecast.
- Gaps inside an item's life are filled with 0, so a missing month is not read as "the same as last month".

## How it works, per item

1. **Hold out the last 12 months** as a test window. Train on everything before it.
2. **Route by history length.** The number of months decides which families of methods are tried:

   | Months of history | Families tried |
   |---|---|
   | 36 or more | Time series only |
   | 18 to 35 | Machine learning and time series |
   | 1 to 17 | Machine learning and statistical |
   | 0 | Statistical only |

   For the backtest the months counted are those *before* the test window; for the final forecast, all months. The two can route differently.
3. **Backtest.** Fit every method of the backtest family on the pre-test data, forecast the 12 test months, score each against the real values with WAPE (also MAPE and MAE), and rank by WAPE.
4. **Final forecast.** Route again on the full history, refit, and forecast the next 12 months. The winner is the best-ranked backtest method that is in the final family **and** gives a *plausible* forecast.
5. **Plausibility.** A forecast is rejected if any value is below -5% of the item's historical maximum or any value is above 5 times it. An unstable trend model can win a short backtest and then diverge over the full horizon; this catches it. If nothing qualifies, the statistical ensemble is used.
6. **Young items.** An active item with fewer than 13 months cannot hold out a 12-month test window. It is forecast on what it has, with the statistical ensemble and no backtest score.

```mermaid
flowchart TD
    A["Item with n months of history"] --> B{"n >= 13?"}
    B -- no --> Y["Forecast only:<br/>statistical ensemble,<br/>no backtest score"]
    B -- yes --> C["Backtest on the last 12 months,<br/>family chosen by months before the test window"]
    C --> D["Rank methods by WAPE"]
    D --> E["Refit on all data;<br/>family chosen by all months"]
    E --> F{"Best-ranked method in the final family<br/>and plausible?"}
    F -- yes --> G["Use it"]
    F -- no --> H["Statistical ensemble (fallback)"]
```

## The methods

| Family | Methods |
|---|---|
| **Machine learning** (one model shared by all items) | LightGBM (Tweedie loss), and optionally XGBoost (Tweedie) and CatBoost (RMSE, floored at 0). Features: the item's own lags (1, 2, 3, 6; fewer if the shortest series is short), a 3-month rolling mean, month, quarter and year, and the item's static attributes. Forecasting is recursive |
| **Time series** (one model per item) | ARIMA(1,1,1), SARIMA(1,1,1)(1,0,1,12), exponential smoothing, Holt-Winters additive and multiplicative, Croston-SBA and TSB (for intermittent volume), and optionally Prophet. A method that fails is skipped for that item |
| **Statistical** (borrow from similar items) | Static median, seasonal (median times a monthly seasonality index clipped to 0.2-3.0), trend plus seasonal (a robust Theil-Sen trend), and an ensemble of 30% static, 40% seasonal and 30% trend plus seasonal |

Hyperparameters and formulas for every method are in the [specification](specification.md#8-the-volume-forecast).

### Similar items (statistical methods)

A ladder over the prefixes of `volume_similarity_features`, with the same cascade idea as the rate model but over **all** items (volume has no group): take other items with at least `volume_min_similar_months` (12) months that match on the level's attributes; the first level with at least `volume_min_similar` (10) items wins; otherwise every other item. Each similar item's series is cut to the months **after** the target's own history length, so the comparison is "what happens next at the same stage of life". This is separate from the rate model's cascade, and uses its own drop order if you set `volume_similarity_features`.

## Output

| Table | Contents |
|---|---|
| Forecast (wide) | One row per item: the item, then `1` ... `12` = forecast volume. **Column `1` is the first month after the last month in the input** |
| Summary | One row per item: `method`, `family`, `backtest_WAPE`, `backtest_MAPE`, `train_months_at_backtest`, `history_months`, `as_of`. The WAPE is blank for items without a backtest |
| Skipped | Items that could not be forecast, and why. One bad item never stops the run |

WAPE is total absolute error divided by total actual, in percent. Treat it as the confidence indicator for an item, since there is no band.

## Settings

| Setting | Default | Meaning |
|---|---|---|
| `volume_min_history` | 13 | Months needed for a backtest (12 test + at least 1 to train) |
| `volume_min_similar` | 10 | Similar items needed at a level |
| `volume_min_similar_months` | 12 | History a similar item needs |
| `volume_similarity_features` | `similarity_features` | Attributes for the similar-item ladder |
| `horizon` | 12 | Months forecast |

## Practical notes

- The machine-learning and time-series families depend on the libraries you use (the original used gradient-boosting and time-series packages from the Python ecosystem), so exact numbers vary a little between implementations. The routing, backtest, selection, plausibility rule and the statistical family are fully specified and should match exactly.
- Training the global machine-learning model once per window (backtest and final), not once per item, keeps the cost down. Cache trained models by cutoff date if you have many items, and delete the cache when the input data changes.
- Seasonality needs at least a year of an item's own history, or similar items.

## Limits

- One line, no band. The backtest error is the only indication of uncertainty.
- A short, volatile item can still produce a poor forecast; `history_months` and `backtest_WAPE` tell you which items to distrust.
