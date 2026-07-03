# ROI Distribution by Trade-Up Type

Real output from a full discovery pass over live CSFloat market data (July 2026), after the fee model fix and accept gate restoration documented in [STRATEGIES.md](../docs/STRATEGIES.md). This is the board wide ROI distribution across all 9 trade-up tiers the engine tracks, not a cherry picked example.

## Discovery pass summary

| type | combos discovered | passed accept gate and board rules | on final board |
|---|---|---|---|
| covert_knife | 53 | 7 | 7 |
| consumer_industrial | 71 | 27 | 27 |
| industrial_milspec | 383 | 92 | 92 |
| milspec_restricted | 311 | 102 | 102 |
| restricted_classified | 709 | 172 | 172 |
| classified_covert | 915 | 233 | 233 |
| milspec_restricted_st | 569 | 105 | 105 |
| restricted_classified_st | 907 | 212 | 212 |
| classified_covert_st | 739 | 133 | 133 |

`covert_knife_st`, `consumer_industrial_st`, and `industrial_milspec_st` returned 0 profitable boards on this specific pass, thin live StatTrak supply at those cheaper tiers at the moment of the pass, not a code defect (the StatTrak evaluation paths have full unit test coverage and produce nonzero boards on other passes).

## ROI percentiles per type (post fix)

```sql
SELECT type, COUNT(*), MAX(roi_percentage) AS max_roi,
       PERCENTILE_CONT(0.9) WITHIN GROUP (ORDER BY roi_percentage) AS p90
FROM trade_ups GROUP BY type ORDER BY max_roi DESC;
```

| type | count | max ROI | p90 ROI |
|---|---|---|---|
| industrial_milspec | 92 | 84.38% | 39.85% |
| consumer_industrial | 27 | 41.18% | 18.80% |
| milspec_restricted | 102 | 37.59% | 24.99% |
| milspec_restricted_st | 105 | 33.66% | 21.98% |
| restricted_classified | 172 | 33.51% | 13.97% |
| covert_knife | 7 | 23.18% | 18.18% |
| restricted_classified_st | 212 | 14.24% | 10.18% |
| classified_covert | 233 | 14.02% | 6.54% |
| classified_covert_st | 133 | 7.01% | 4.88% |

Sanity checks this distribution passes: no runaway outliers (nothing near 100% or above, which would indicate a pricing bug rather than a real opportunity), no negative max ROI in any tier (the board only ever persists rows with `roi_percentage >= 0` and `chance_to_profit > 0`, see the merge gate in [MATH.md](../docs/MATH.md)), and ROI generally decreasing as rarity increases, consistent with higher tiers being more efficiently priced (more attention, tighter spreads) and cheaper tiers having more inefficiency for the engine to find.

## Test suite at the time of this pass

```
344 passed, 1 skipped
```

The 1 skip is an integration test gated on a live test database connection, unrelated to the pricing and search logic above.
