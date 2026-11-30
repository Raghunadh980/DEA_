# From rates to dollars: the KPI chain

Rate bands say "what share of the base". This page covers turning them into **dollars**, and why KPIs must be computed in a fixed order. Exact rules: [specification.md section 6](specification.md#6-dollars).

## The idea

For every month and every percentile:

```
absolute = rate x dollar base          (floored at 0)
```

The base is a **single number per month**: a volume forecast, or, for a KPI that is a ratio of another KPI, that KPI's **median** dollar forecast. So the dollar band carries only the *rate's* spread. The base's own uncertainty is not added.

## The chain

```mermaid
flowchart LR
    V["Volume forecast<br/>(per item)"] -->|"x rate band"| K1["KPI 1<br/>absolute"]
    V -->|"x rate band"| K2["KPI 2<br/>absolute"]
    K2 -->|"median x rate band"| K3["KPI 3<br/>absolute"]
```

In the original project: Paid is the volume, NPV and GPV are rates of Paid, and APV is a rate of GPV. So NPV and GPV cannot be turned into dollars until the Paid forecast exists, and APV cannot until GPV's dollars exist. NPV and GPV do not depend on each other.

The chain is declared by the **order of the KPI list** and each KPI's `base`:

| Order | KPI | base |
|---|---|---|
| 1 | `npv` | volume |
| 2 | `gpv` | volume |
| 3 | `apv` | `gpv` (listed after it) |

Reject a configuration where a `base` names a KPI listed later, or where a base KPI has no 50th percentile.

## Order of work

1. Forecast the volume of every item that appears in the new combos.
2. For each KPI in order: build its rate band, then multiply by its base.
3. A KPI used as a base hands its **median absolute** (the `{h}_50` columns) to the KPIs that depend on it.

The stages can run in different sessions as long as the base table is saved and passed on.

## What a base table looks like

| Base | Layout | Keyed by |
|---|---|---|
| Volume | the item column, then month columns `1` ... `12` (forecast month 1 = the first month after the history ends) | item |
| Earlier KPI | that KPI's absolute table: group, item and the `1_50` ... `12_50` columns | group + item |

Use the **wide** table, not a summary. If you already have your own volume forecast, build a table of that shape and use it as the base; the volume forecast of this repo is not required.

## How months line up

Forecast month `h` of the combo (age `h-1`) is multiplied by base column `h`. The rate side counts months of the combo's own life, and the base side counts calendar months from the end of the history, so the join **assumes the new combo goes live in the first forecast month**. If it goes live later, shift the base columns accordingly before using the table.

## When a combo has no base

The policy `on_missing_base` controls what happens, and the choice is recorded in `abs_source`:

| `on_missing_base` | Absolute row | `abs_source` |
|---|---|---|
| `fallback` (default) | the neighbors' own raw values, which are on the neighbors' scale, not the new combo's | `neighbor_raw_fallback` |
| `blank` | blank | `no_base` |

Count these rows and report them. A combo whose item was not active in the latest month has no volume forecast, and one that the base KPI skipped has no base either.

## Rates only, and raw values

- With no base, produce only the rate table.
- With no denominator the "rate" is the raw KPI value, the absolute table equals the rate table, and `abs_source` is `raw_value`.

## Re-running

Do not reuse saved intermediate tables silently. If intermediate files are saved, name them by run date so a stale base is never picked up.

## Checks after a run

- Row counts of the rate and absolute tables match, and the skipped table explains any gap against the combos requested.
- Every value is 0 or above (unless flooring is switched off).
- Spot-check one combo: absolute = rate x base for the same month and percentile.
- A combo with a zero base gets zero dollars whatever its rate.
