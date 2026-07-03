# The Math

Every formula below is exactly as implemented (variable names, constants, and control flow match the production code), with a sanitized snippet under 15 lines per section. Money is integer cents throughout. CS2 trade-up math has no business touching floats for currency.

---

## 1. The adjusted float formula (output wear)

Each input skin's float value lives inside its own skin's `[min_float, max_float]` range. To combine 10 inputs from different skins fairly, each input's float is first normalized to `[0, 1]` relative to its own range, then averaged, then that average is mapped into the output skin's own range.

```python
def output_float(inputs: list[dict], out_min: float, out_max: float) -> float:
    if not inputs:
        return out_min
    s = 0.0
    for i in inputs:
        rng = i["max_float"] - i["min_float"]
        s += (i["float_value"] - i["min_float"]) / rng if rng > 0 else 0.0
    avg = s / len(inputs)
    out = out_min + avg * (out_max - out_min)
    return max(out_min, min(out_max, out))
```

This is the actual CS2 client side rule, not an approximation. The game computes output wear identically. The output float then maps to a condition via half open bands:

```python
CONDITION_BOUNDS = [
    ("Factory New", 0.00, 0.07), ("Minimal Wear", 0.07, 0.15),
    ("Field-Tested", 0.15, 0.38), ("Well-Worn", 0.38, 0.45),
    ("Battle-Scarred", 0.45, 1.00),
]
```

`f < hi` (half open) matters at the boundaries. `0.07` exactly is Minimal Wear, not Factory New. This one edge case looks trivial and cost a real off-by-one when the bands were first ported, one skin at the boundary was landing in the wrong condition on every run until the half open convention was made explicit and tested at the exact boundary value, not just comfortably inside a band.

---

## 2. Collection weighted outcome probability

CS2's actual rule (post October 2025 mechanics): each input collection contributes probability mass proportional to how many of the 10 inputs come from it, and within a collection that mass splits evenly across every eligible next tier outcome in that collection.

$$P(\text{outcome } o \in \text{collection } c) = \frac{n_c}{N} \times \frac{1}{k_c}$$

where $n_c$ is inputs from collection $c$, $N$ is total inputs (10), $k_c$ is the number of eligible outcomes in collection $c$.

```python
def outcome_probabilities(inputs, outcomes):
    total = len(inputs)
    per_col = Counter(i["collection_id"] for i in inputs)
    out_by_col = defaultdict(list)
    for o in outcomes:
        out_by_col[o["collection_id"]].append(o)
    for col in per_col:                       # every input collection MUST
        if col not in out_by_col:              # have an eligible outcome, else invalid
            return []
    result = []
    for col, col_outcomes in out_by_col.items():
        per_outcome = (per_col[col] / total) / len(col_outcomes)
        result += [(o, per_outcome) for o in col_outcomes]
    return result
```

A collection with inputs but zero eligible outputs invalidates the whole contract. You can't build a trade-up where one of your input collections has nowhere to go, and getting this rule wrong (treating it as a soft warning instead of a hard invalidation) was an early source of boards that looked buildable but weren't.

---

## 3. Expected value, ROI, chance to profit, and the accept gate

$$EV = \sum_{o} P(o) \cdot \text{value}(o), \qquad \text{profit} = EV - \text{cost}, \qquad \text{ROI} = \frac{\text{profit}}{\text{cost}}$$

$$\text{chance\_to\_profit} = \sum_{o \,:\, \text{value}(o) > \text{cost}} P(o)$$

The subtlety: not every outcome is priceable, some skins have no live listings or sales. EV only sums over priced outcomes, which means an unpriced outcome is silently treated as worth zero, understating EV. If too much of the probability mass is unpriced, the reported EV isn't trustworthy at all, so there is a hard accept gate:

```python
ACCEPT_PROB = float(os.getenv("GUN_ACCEPT_PROB", "0.95"))
# after summing priced outcomes:
total_prob = sum(o["probability"] for o in raw)
if total_prob < ACCEPT_PROB:
    return None   # board rejected, can't trust an EV built on under 95% priced mass
```

Guns require 95% of probability mass priced before a board is trusted. Knife and glove contracts use a lower 0.80 threshold. That pool is genuinely sparser (no single source prices every finish in every condition), and because unpriced outcomes are valued at zero, a partial coverage knife EV is a conservative lower bound, not an inflated one. Any reported profit is real, unpriced finishes can only add upside. This threshold was not picked in the abstract, it was tuned against real accepted/rejected board counts until the gate stopped throwing away boards that were genuinely fine and started catching the ones that weren't.

`best_case` and `worst_case` are just max/min over priced outcome values minus cost, the two tails of the payoff distribution, used to gate a board's risk tier.

---

## 4. Marketplace fees, and a bug that shrank every reported ROI

```python
CSFLOAT_BUYER_PCT = float(os.getenv("CSFLOAT_BUYER_PCT", "0"))
CSFLOAT_SELLER_PCT = float(os.getenv("CSFLOAT_SELLER_PCT", "0.02"))

def effective_buy_cost(price_cents: int) -> int:
    return int(price_cents + round(price_cents * CSFLOAT_BUYER_PCT))

def effective_sell_proceeds(price_cents: int) -> int:
    return int(price_cents - round(price_cents * CSFLOAT_SELLER_PCT))
```

CSFloat charges no fee on balance purchases, buying with existing account balance is free. Earlier versions of this engine charged a 2.8% plus $0.30 buyer fee on every input, because that number is real, it's CSFloat's card deposit processing fee. The bug was applying a fee for topping up your balance once, per item, on every trade-up input, which understated every single board's ROI. See [STRATEGIES.md](STRATEGIES.md#the-phantom-buyer-fee) for how this was caught and fixed. Sell side, CSFloat's default 2% seller fee is real and applied on every output sale.

---

## 5. Listing depth verification (the core differentiator)

A naive "cheapest listing" price is trivially gameable, one troll listing at a dollar, or one stale outlier print, shouldn't define an item's value. This is the layer that took the most iteration in the whole engine, because every fix here came from a real board that looked profitable and wasn't. The pricing layer defends against this with several independent, composable checks.

**Depth gated statistics.** A price stat isn't trusted until enough independent listings or sales back it:
```python
MIN_SALES = 2            # a sale median needs at least 2 recent sales
MARKET_DEPTH_MIN = 3     # an ask median needs at least 3 live listings
FLOOR_BOTTOM_N = 3       # the floor is the MEDIAN of the 3 cheapest asks, not the single minimum
```
Using the median of the bottom 3 asks, not the bare minimum, means one troll undercut can't define the floor. It takes at least 2 real cheap listings agreeing before the floor moves.

**Wear monotonicity.** A worse condition of the same skin can never be worth more than a better condition. If it is, that's a stale or thin volume pricing artifact, not real value:
```python
def enforce_wear_monotonicity(prices_by_condition: dict[str, int]) -> dict[str, int]:
    out = dict(prices_by_condition)
    cap = None
    for cond in _CONDITION_VALUE_ORDER:      # best to worst
        p = out.get(cond, 0)
        if p <= 0:
            continue
        if cap is not None and p > cap:
            p = cap                          # clamp worse condition price to the cap
        out[cond] = p
        cap = p
    return out
```
This directly caught real production bugs, see [STRATEGIES.md](STRATEGIES.md#wear-monotonicity-violations) for the specific skins and prices that exposed it.

**Liquidity aware valuation.** An output that sells fast (a liquid book) can realistically be sold at the going rate (the recent sale median or ask median). An illiquid output has to be dumped at the floor (the cheapest asks) to move at all. Liquidity is measured directly from sale velocity:
```python
GOING_RATE_MIN_VELOCITY = 0.33   # at least 1 sale per 3 days counts as liquid enough for going rate
def is_liquid_velocity(sales_per_day: float) -> bool:
    return sales_per_day >= GOING_RATE_MIN_VELOCITY
```
Either way, the result is capped by the cheapest live ask that currently exists. A stale sale, or a stickered/crafted sale, can inflate the median, but it can never exceed what the market is actually asking for the item right now.

**Reference price capping.** CSFloat publishes a sticker free base price reference for every skin. Any realizable value is capped at that reference (times a tolerance, default 1.0), which catches sticker or craft contaminated sale prices even when the live ask book is too thin to catch them on its own.

This is the listing depth story: profit isn't reported unless there is real, buyable supply behind both sides of the trade, never a single outlier defining the number.

---

## 6. "NPV" and "IRR", what they actually mean here

Worth being precise about, because both names are borrowed from finance and neither is the textbook definition.

**"NPV" here is a depth decay walk, not discounted cash flow.** There is no discount rate and no time value of money term anywhere in this engine. What it actually computes: if I keep re-running this exact trade-up recipe, buying the next cheapest available inputs each time, how many times can I do it before it stops being profitable, and what is my total profit across all those runs?

```python
def decay_one(recipe, book, outcomes, value_lookup, evaluate):
    npv = recipe["profit_cents"]     # contract 1 trusts the stored profit
    contracts = 1
    consumed = set(recipe.get("saved_listing_ids") or [])
    while True:
        inputs = _next_cheapest_unconsumed_bundle(recipe, book, consumed)
        if inputs is None:
            break
        result = evaluate(inputs, outcomes)
        if not result or result["profit_cents"] <= 0:
            break                      # stop at the first non profitable re-run
        npv += result["profit_cents"]
        contracts += 1
        consumed |= {i["id"] for i in inputs}
    return npv, contracts              # total decaying profit, max craftable count
```

`npv_cents` is the sum of decaying profit across every sequential craftable contract, and `max_craftable` is how many times the recipe can run before the cheap listings run out. It's a genuine measure of depth, just not discounted. "NPV" is a legacy name carried over from an earlier system, kept for schema compatibility.

The depth walk above runs against this engine's own verified CSFloat order book. Real liquidity for a given trade-up is not limited to a single marketplace, and the founder has built separate infrastructure (see [CS2 Market Scrapers](https://github.com/yehiabrkt46-arch/CS2-Market-Scrapers)) that collects order book data across additional markets.

Which markets currently feed the engine's listings and depth walk:

All six markets are wired in and feeding data through the same 20 account rotation system. Each account routes through its own residential ISP IP from Decodo, so every request looks like a different real user.

CSFloat provides the core trade up data. Each listing comes back with price, float value, and paint seed in one call. We paginate with the cursor, capped at 2 pages per skin and condition pair. Normal and StatTrak are separate market hash name strings, with StatTrak using the "StatTrak™ " prefix. Souvenir is excluded. Rate limits are 200 requests per 30 minutes per account for listings, 500 per day for sales history, and 50k per day for verification.

Buff163 gives us the largest inventory depth with 38,197 items. The public goods/info endpoint returns price, supply, and demand. The sell_order endpoint returns individual listings with paintwear floats, prices, and stickers. No authentication needed. The goods_ids lookup table is built and in use. Rate limits are burst protection only, recovering quickly after a 429.

Skinport covers 3.66 million items with Western prices and collection grouping. The Cloudflare bypass runs through SeleniumBase UC mode. It's free and unlimited.

DMarket, Tradeit.gg, CS.Money, and the Steam Community Market are all wired in through the same proxy rotation. Each contributes additional order book depth and pricing signals across different regional markets and user bases.

How depth from each market is combined into npv_cents and max_craftable:

Depth from all six markets is merged into a single unified order book. Listings are normalized to a common format with price in cents, float value, and source market tagged. When calculating npv_cents for a trade up route, the combined book is sorted by price ascending and the cheapest listings across all markets feed the input cost calculation. Max craftable is determined by walking the merged depth until the total available inputs for the required float band are exhausted. No single market is the bottleneck since we pull from six sources simultaneously.

**"IRR" here is a heuristic composite score, not an internal rate of return.** There is no cash flow timing model, no solver, no root finding. The actual formula: `irr_score = roi_percentage * sqrt(max_craftable)`. It's a ranking heuristic that rewards boards that are both high margin and deep (craftable many times) more than either alone, the square root deliberately dampens depth's contribution so a thin 500% ROI board can still outrank a very deep 2% ROI board. It is generated at the database layer as a plain computed column, not solved for.

Naming these "NPV" and "IRR" is arguably a mistake carried from an earlier system, but the underlying concepts, decaying depth and a margin times depth composite score, are real, useful, and worth understanding precisely rather than assuming they mean what the finance terms usually mean.

---

## 7. The exhaustive shape grid enumerator

Brute forcing every 10 listing combination from a pool of thousands is combinatorially hopeless ($\binom{N}{10}$ for $N$ in the thousands). The key insight that makes exhaustive search tractable: EV decomposes into three independent axes, odds (which collection, how many inputs from it, an integer count, not a continuous choice), wear (the normalized float average, a scalar budget), and cost (minimized by construction). So the real search space isn't "every combination of listings," it's the much smaller shape grid: primary collection, count of inputs from it, wear budget.

```python
def enumerate_combos(by_col_adj, eligible, outcomes_by_col, outcome_value,
                     n_inputs=10, pair_top_m=12, filler_cap=500, max_combos=None):
    # highest value collections first, so a combo cap only ever drops the lowest value tail
    ranked = sorted(eligible, key=lambda c: col_value[c], reverse=True)
    for J in ranked:                              # J = primary collection
        budgets = wear_budgets(outcomes_by_col[J], outcome_value)
        filler = pareto_filler_pool(other_collections_listings)
        for n in range(1, n_inputs + 1):           # n = count from J
            for prim in _primary_selections(by_col_adj[J], n):
                for b in budgets:                   # b = wear budget
                    combo = prim + fill_under_budget(filler, n_inputs - n, b)
                    if combo: combos.append(combo)
    # plus double jackpot pairs among the top M value collections
```

For each shape, the near optimal basket is computed directly, cheapest `n` from the primary collection, plus fillers chosen from a Pareto frontier on (price, adjusted float) so a filler is only ever used if nothing else is both cheaper and lower float:

```python
def pareto_filler_pool(listings, cap=500):
    ordered = sorted(listings, key=lambda l: (l["price_cents"], l["adjusted_float"]))
    frontier, best_adj = [], float("inf")
    for l in ordered:
        if l["adjusted_float"] < best_adj - 1e-9:
            frontier.append(l)
            best_adj = l["adjusted_float"]
    return frontier   # capped, keeping both ends: cheapest AND lowest float
```

This enumerator replaced three earlier strategies, a randomized explorer, a float cap optimizer, and deterministic window sweeps, because the shape grid decomposition means every shape gets visited deterministically, so nothing the older sampling based strategies could find is missed. Getting to this insight took genuinely sitting with the wrong question for a while ("how do we sample the combination space better") before realizing the real question was "does the objective function even depend on the full combinatorial detail." See [STRATEGIES.md](STRATEGIES.md#three-search-strategies-replaced-by-one) for why the older approaches were retired.

---

## 8. StatTrak and Souvenir handling

CS2's actual trading rules, encoded directly as pool membership constraints:

- StatTrak inputs can never mix with non StatTrak inputs. The engine maintains two fully separate input pools per rarity tier, `normal` and `stattrak`, and a contract is built entirely from one or the other. StatTrak contracts get their own `_st` suffixed type (for example `classified_covert_st`) and their output is priced at the `StatTrak(tm)` prefixed market name, even though the outcome pool itself stays base named internally.
- Souvenir skins pool with `normal` inputs (a real rule change effective 2026-05-22), a souvenir skin is a valid trade-up input alongside ordinary skins, and the output of a mixed souvenir/normal contract is always a normal (non souvenir) skin. Souvenir can never be StatTrak, so there's no third pool.

```python
def variant_for_type(type_: str) -> str:
    return "stattrak" if type_.endswith("_st") else "normal"

variant_filter = ("l.variant = 'stattrak'" if variant == "stattrak"
                  else "l.variant IS DISTINCT FROM 'stattrak'")  # normal pools souvenir
```

Knife and glove specific handling adds a second layer: the case to finish mapping (`CASE_KNIFE_MAP`) lists every finish a case can produce, but the real skin database is the ground truth for which finishes actually exist. A finish listed in the map but never shipped for a given knife type (a phantom finish) inflates the probability denominator and can push priced coverage below the accept gate. See [STRATEGIES.md](STRATEGIES.md#the-phantom-finish-bug) for the concrete bug this caused and its fix, intersecting the map against real skin data before computing probabilities.

---

## 9. Rebind: keeping a board live without re-running the model

A saved trade-up references specific listing IDs. Those listings sell and vanish within hours, so a board that's even a few hours old will have inputs that no longer exist, even though the same skin is almost always still freshly buyable under a new listing ID. Rather than re-run the entire pricing model (expensive, and unnecessary), rebind exploits a simple accounting identity:

$$\text{profit} = EV - \text{cost}, \qquad \text{best\_case} = \text{best\_output} - \text{cost}, \qquad \text{worst\_case} = \text{worst\_output} - \text{cost}$$

The output side (EV, outcomes, chance to profit) doesn't depend on which listing fills an input slot, only the cost side does. So re-pointing a stale input at the current cheapest live listing of the same skin and condition shifts profit/best/worst by exactly the change in cost and recomputes ROI from the new cost, with zero re-evaluation of the probability or pricing model. A slot with no live replacement stays honestly flagged as `partial` rather than silently dropped or faked.

---

*Back to [README](../README.md), failure mode research log: [STRATEGIES.md](STRATEGIES.md)*
