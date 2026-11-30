# Cold-start forecasting: a range for combinations that have no history

You have a table of how existing things behaved during their first months of life. A **new combination** shows up that has never existed before, so there is nothing to extrapolate. This method forecasts it anyway, as a **range** built from what comparable existing combinations really did at the same age.

This repository is **documentation only**: the methodology, a precise specification with worked examples, and instructions that an AI coding assistant can follow to implement the method on your data. It contains no code and no data.

- **No model training.** The method is a lookup: find comparable combinations, line them up by age, read percentiles.
- **Honest output.** A 10th-90th and a 25th-75th percentile band for each of the next 12 months, in rates and in dollars. Not a single number that pretends to be certain.
- **Configurable to your columns.** What counts as "similar" is a setting, not code. Your columns, your similarity attributes and your KPIs are described with a handful of settings.
- **Implementation-neutral.** The specification defines every rule exactly, with worked examples that give exact numbers, so the method can be built in Python, R, SQL or Spark and checked.

## Two ways to use it

| Use | For | Output | Read |
|---|---|---|---|
| **Cold start** | Combinations that have **never existed**: no history of their own, so the forecast is borrowed from comparable existing ones | A range (percentile bands) per month, in rates and in dollars | This whole repo |
| **Volume forecast only** | Items that **already have history** and need a plain forecast of the next 12 months | One number per month per item, with its backtest error | [docs/volume-forecast.md](docs/volume-forecast.md) and [specification section 8](docs/specification.md#8-the-volume-forecast) |

The volume forecast is a self-contained part of the method: it was built to supply the dollar base for the cold-start bands, but it needs nothing from them. It picks a method per item by history length and a 12-month backtest. It gives a single line, not a range, and only forecasts items active in the latest month.

## The problem

A *combination* is a pair: a **group** (the context, for example a region, customer, programme, store cluster) and an **item** (the thing that is new inside it, for example a product, plan, campaign). Combinations are forecast from their own history, and a brand-new one has none.

What a new combination does is not random. Combinations in the same group, with similar attributes, tend to follow a similar first-year path. The method uses exactly that, and keeps the disagreement between neighbors visible as the width of the band.

## How it works

```mermaid
flowchart LR
    H["History: existing combos,<br/>first 12 months"] --> N["1. Find neighbors<br/>same group, similar attributes"]
    N --> A["2. Line up by age<br/>month 1 = each combo's own first month"]
    A --> P["3. Percentiles per month<br/>10, 25, 50, 75, 90"]
    P --> S["4. Smooth lightly"]
    S --> R["Rate band"]
    V["Volume forecast<br/>per item"] --> D
    R --> D["5. Rate x volume<br/>= dollar band"]
```

1. **Find neighbors.** The pool is every *other* item in the same group. Within it, require an exact match on the item's attributes, as many as possible. If a level finds fewer than 10 neighbors, drop one attribute and try again ([the similarity cascade](docs/similarity-matching.md)).
2. **Line up by age.** Each neighbor is read from its own first month, so a combination that started in 2022 and one that started in 2024 are compared at month 1, month 2, and so on.
3. **Take percentiles** of the neighbors' values at each age.
4. **Smooth** each percentile curve lightly.
5. **Convert to dollars.** KPIs are forecast as rates (a share of volume), because a new combination has no dollars of its own. Multiplying by a volume forecast gives dollars. A KPI that is a ratio of another KPI is multiplied by that KPI's forecast instead, so KPIs are computed in a fixed order ([the chain](docs/absolutes.md)).

Why each step exists: [docs/methodology.md](docs/methodology.md). Exactly what each step does, with worked examples: [docs/specification.md](docs/specification.md).

## What a forecast looks like

For each KPI, one row per new combination, with 60 band columns named `{month}_{percentile}` (`1_10`, `1_25`, `1_50`, `1_75`, `1_90`, `2_10`, ... `12_90`), as rates and as dollars, plus diagnostics on every row: how many neighbors were used (`n_neighbors`), how many attributes matched (`feature_level`), how the attributes were obtained (`attribute_source`), and where the dollars came from (`abs_source`). A band built from 3 neighbors at a loose level deserves less trust than one built from 40 at a strict level, and the row says which is which. Layouts: [docs/settings.md](docs/settings.md#output-layouts).

## Using this repo with an AI coding assistant

[AGENTS.md](AGENTS.md) (also loaded by [CLAUDE.md](CLAUDE.md)) is written for an assistant. It tells it what the method is, what to read, the steps to follow, what to ask you and what to work out itself, and what must not be done with your data. Its central rule: the assistant implements the specification in your stack, and **must reproduce the worked examples exactly before it touches your data**. Give it the repo and your data, for example:

> Read AGENTS.md in this repo. Here is my table of past `<what>` and a list of new `<what>` I need a forecast for. Adapt the cold-start method to my columns, implement it from the specification, check it against the worked examples, validate it with the backtest, and give me the forecast.

Your data stays on your machine. The method needs no network access and nothing is uploaded anywhere.

## What is in the repository

| File | Read it for |
|---|---|
| [AGENTS.md](AGENTS.md), [CLAUDE.md](CLAUDE.md) | Instructions for an AI assistant: procedure, guardrails, pitfalls, definition of done |
| [docs/methodology.md](docs/methodology.md) | The method in plain language, why each step exists, what was tried and kept |
| [docs/specification.md](docs/specification.md) | **The exact definition of every algorithm, and worked examples with exact numbers** |
| [docs/adapting-to-your-data.md](docs/adapting-to-your-data.md) | How to map your columns, special cases, examples from other domains |
| [docs/similarity-matching.md](docs/similarity-matching.md) | How "similar" works and how to design it for your attributes |
| [docs/rate-models.md](docs/rate-models.md) | How a KPI band is built |
| [docs/absolutes.md](docs/absolutes.md) | Turning rates into dollars, and the KPI chain |
| [docs/volume-forecast.md](docs/volume-forecast.md) | The volume forecast that supplies the dollar base |
| [docs/evaluation.md](docs/evaluation.md) | Grading the bands on your own data |
| [docs/settings.md](docs/settings.md) | Settings and their defaults, output layouts, vocabulary |

**Reading order for a person:** this page, then methodology, then adapting-to-your-data. Read the specification when you implement.

## What it does not do

- **It does not give a guarantee.** The 10th-90th band describes where comparable combinations landed, so it covers the neighbors' spread, not a promised share of future outcomes. [Evaluation](docs/evaluation.md) shows how to measure real coverage on your data.
- **It needs comparable history in the same group.** A group with no other item cannot be forecast, and the combination is skipped with a reason instead of guessed. A new group is a different problem.
- **Descriptive attributes may carry little signal.** If neighbors disagree widely, the band is wide. That is the data speaking, not a fault. The [attribute signal](docs/similarity-matching.md) measures how much each attribute explains.
- **Monthly data, 12-month horizon by default.** Both are settings (`horizon`), but the method assumes calendar months.
- **The volume forecast is a single line,** not a band. Its own backtest error is reported next to it.

## Provenance

This is extracted from a monthly forecasting pipeline that predicts dollar KPIs for new combinations, and written up so it can be rebuilt on other data. The names used in the original project are mapped in [docs/settings.md](docs/settings.md#vocabulary).
