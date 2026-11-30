# Similarity matching

"Similar" decides which existing combinations are used to forecast a new one, so it is the single most important choice when you move this method to new data. This page explains the rule, the settings, and how to design the similarity for your own columns. The exact algorithm is in [specification.md](specification.md#4-finding-neighbors-the-cascade).

## The rule

For a new combo (group G, item X):

1. **Pool.** Every *other* item that already exists in group G. Neighbors never come from another group, and X itself is excluded.
2. **Eligibility for the attribute levels.** Pool items need at least `min_months` (12) months of their own data. A very young neighbor says little about months 6 to 12.
3. **Cascade.** Try the levels strictest first. A level requires an *exact* match on all of its attributes. The first level with at least `min_neighbors` (10) **distinct items** wins and the search stops.
4. **Group fallback.** If no level reaches the minimum, use every other item in the group, with no month or attribute requirement.
5. **Nothing to borrow.** If the group has no other item, the combo is skipped and logged. It is not guessed.

A level is **skipped** when the new item has no value for one of its attributes. The search falls to the next level.

An example for one new combo (made-up counts):

| Level | Distinct neighbors | Result |
|---|---|---|
| category + channel + segment + flag | 2 | below 10, loosen |
| category + channel + segment | 4 | below 10, loosen |
| category + channel | 8 | below 10, loosen |
| category | 17 | **wins: 17 neighbors are used** |
| (group fallback) | 64 | never reached |

## Setting the cascade

By default the levels are **prefixes** of the ordered list `similarity_features`: all attributes, then all but the last, and so on. So the order of the list is the drop order: the **last attribute is dropped first**.

```
similarity_features = category, channel, segment, flag
levels tried, in order:
    category + channel + segment + flag
    category + channel + segment
    category + channel
    category
    (group fallback)
```

If you need a cascade that is not a prefix list, give the levels explicitly, strictest first, for example `[category, channel]`, then `[category]`, then `[channel]`.

## Where the attribute values come from

Attributes are properties of the **item**. For a new combo they are resolved in this order, and the diagnostic column `attribute_source` records which tiers were needed:

| Order | Source | `attribute_source` |
|---|---|---|
| 1 | Values given in the new-combos table | `given` |
| 2 | The item parser, a function you write that reads attributes off the id (for example a code `NORTH_A_1`) | `given` |
| 3 | The history row of the **same item** in any other group | `exact_item` |
| 4 | History rows that share the `attribute_fallback_key` column (a parent entity the item belongs to) | `fallback_key` |
| 5 | Still unknown | `unresolved` (levels needing it are skipped) |

Matching is on **exact text**: `7` and `"7"` are the same value, `Retail` and `retail` are not. Normalise values in your source table.

## Designing the similarity for your columns

You will not have the same attributes as the examples in these docs. Work through this.

### Step 1. List candidate attributes

Attributes that (a) describe the item, (b) are **always known for a new item** at forecast time, and (c) are not derived from the KPI. Good: category, channel, tier, size band, the region of the item's owner. Bad: anything only known after launch.

### Step 2. Measure how much each one explains

Compute the **attribute signal** ([specification.md section 9.2](specification.md#9-evaluation)) on the prepared history for the first KPI: for each candidate attribute, the share of the variance of the rate that lies *between* the attribute's values.

| Measure | Meaning |
|---|---|
| `eta2` (share explained) | 0 means the attribute tells you nothing, 1 means it tells you everything |
| `adjusted` | The same, corrected for how many distinct values the attribute has. An id column "explains" everything by memorising it, so rank by this one |
| the group and the item | Reported for scale only; they cannot be dropped from the cascade |

Order `similarity_features` from the highest `adjusted` to the lowest; the lowest is dropped first. Treat the ranking as a suggestion: confirm it with domain knowledge and, above all, with the backtest.

If every attribute explains close to nothing, that is a finding in itself. The method still works (it falls back towards the group), but the bands will be wide. The original project found exactly this: attributes carried little signal and the group mattered most.

### Step 3. Check that the cascade lands sensibly

For three to five representative new combos, produce a **cascade report**: for each level, in order, the number of distinct neighbors found, whether it reached `min_neighbors`, and which level won (specification section 4, evaluated for every level instead of stopping at the first). Then read it:

| What you see | Meaning | Action |
|---|---|---|
| The strict levels find a few, a middle level wins comfortably | Healthy | Keep |
| Every target falls to the group fallback | Attributes too fine-grained or too weak, or the groups too small | Fewer attributes, bin numeric ones, merge rare values, or lower `min_neighbors` (and check the backtest) |
| The strictest level always wins with far more than 10 | Attributes are too coarse to discriminate | Add a more specific attribute at the front |
| Levels are often skipped | The new items often lack an attribute | Improve the item parser or `attribute_fallback_key`, or drop that attribute |

### Step 4. Choose `min_neighbors` and `min_months`

- **`min_neighbors`** (default 10) trades tightness for sample size. Fewer neighbors means closer matches but noisier percentiles; more means smoother percentiles of less similar items. With 10 neighbors the 10th and 90th percentiles sit close to the extreme values, so going much lower makes the outer band unstable.
- **`min_months`** (default 12) only affects the attribute levels. Lowering it admits younger neighbors that contribute nothing to later months.

Try two or three values and **choose with the backtest** ([evaluation.md](evaluation.md)), not by taste.

## Patterns for awkward attributes

| Situation | What to do |
|---|---|
| **Numeric attribute** (size, price) | Bin it into a few bands first (quantiles work well) and use the band as the attribute. Exact matching on a continuous value never matches |
| **Many rare values** | Merge the rare ones into "other", or use a coarser parent (for example category instead of sub-category) |
| **A hierarchy** (category > sub-category) | Put the fine level first and the coarse level next, so the cascade drops the fine one first |
| **No attributes at all** | Use an empty `similarity_features`. Every combo then uses the group fallback: all other items in the group. A blunt but valid method |
| **No meaningful group** | Leave `group` unset and all items form one pool. Consider making one of the attributes the first level, since the group no longer restricts the pool |
| **Attribute known only sometimes** | It is skipped at the levels that need it. Provide an item parser or `attribute_fallback_key` to recover it from the id or from a parent entity |
| **You want a learned similarity** (clusters, embeddings) | Compute the cluster id outside, store it as an ordinary attribute column, and put it first in `similarity_features`. The cascade then uses it like any other attribute |

## The similarity used inside the volume forecast

The volume forecast has its own, separate similarity search for its statistical methods. It looks at items **anywhere** (volume has no group), uses the attribute prefixes of `volume_similarity_features` (default: the same as `similarity_features`), and takes level, seasonality and trend from the matches rather than percentiles of a rate. See [volume-forecast.md](volume-forecast.md). Do not confuse the two.
