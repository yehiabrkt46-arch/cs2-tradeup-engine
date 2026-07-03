# Strategies: What Worked, What Didn't

An empirical research log. Every entry below is a real bug that shipped, the market data or test that exposed it, and the fix — kept because the failure modes are more instructive than the final state, and because a pricing model is only as trustworthy as its history of getting caught being wrong.

---

## The phantom buyer fee

**What happened:** Every input's cost was computed with a 2.8% + \$0.30 "buyer fee," on top of the price. That number is real — it's CSFloat's card-deposit processing fee, charged when you top up your account balance with a card. The bug: it was applied *per item, on every trade-up input*, as if you paid a deposit fee every time you bought a skin, rather than once per balance top-up (which can fund dozens of purchases).

**Impact:** every single board's reported cost was inflated, which understated ROI across the board — a trade-up genuinely worth +40% might have shown +30%, or a marginal +2% might have shown negative and been silently dropped from the board entirely.

**Fix:** buyer fee default changed to 0% (CSFloat balance purchases are free); the fee constant stays env-overridable in case a future fee structure changes, but nothing in the codebase applies a per-item deposit charge anymore. Verified by rewriting the fee unit tests first (`test_effective_buy_cost_no_fee_by_default`) and confirming every downstream EV/ROI assertion in the eval-layer tests still held.

**Lesson:** a "real" number (the fee genuinely exists) can still be the wrong number for the context it's applied in. The fix wasn't disputing the fee — it was disputing *where in the transaction lifecycle* it applies.

---

## The book-triplication depth bug ("gun-x1")

**What happened:** This engine only has real order-book data from one market (CSFloat); the other markets that would exist in a full multi-market feed (Buff, Skinport, DMarket) aren't scraped. To approximate "what if this trade-up were also craftable on those markets," the first approach was: take the real CSFloat listing book, duplicate every listing 3× into one combined sorted book, then run the depth-decay walk over that tripled book.

**Why it looked reasonable:** naively, "3 copies of the same book" should behave like 3 independent markets each offering the same depth.

**What actually happened:** it didn't. Interleaving three copies of every listing into *one* sorted book means the greedy cheapest-first walk climbs into progressively pricier listings faster than it would on any single real market — the walk "borrows" depth across copies in a way that doesn't correspond to any real market behavior, and the decay craters to zero much earlier than the true 3-market depth would.

**Fix:** decay the real, un-duplicated book *once*, then multiply the **result** (both `npv` and `contracts`) by 3 as a post-hoc scalar — modeling "3 parallel markets each independently offering this same real ladder," not "one market with 3x the listings." A profitable board always has at least 1 real craftable contract, so this floors the proxy at 3× (never fabricates depth from a zero-depth board) and never triggers the interleaving artifact.

**Lesson:** a multiplier applied *before* a non-linear process (the greedy decay walk) is not equivalent to the same multiplier applied *after* it. Decay is path-dependent; scaling the input book changes the path, not just the output.

---

## Wear-monotonicity violations

**What happened:** three separate real production cases where a *worse* condition of a skin was priced *above* a *better* condition of the same skin, because the worse condition's price came from a single thin/stale/contaminated print rather than a liquid market read:

- SSG 08 | Death Strike: Battle-Scarred priced at \$332, Field-Tested at \$175, Well-Worn at \$166 — worse conditions priced *above* better ones, in strictly decreasing order they should follow.
- XM1014 | Ancient Lore: Battle-Scarred at \$200 vs Factory New at \$100 — same inversion, on the "realizable value" side of the pricing layer rather than the "output net price" side (it took a second occurrence to realize this needed a shared fix, not two separate ones).
- A stickered/StatTrak-craft-contaminated sale median inflated a nominally "better" condition's *sale* price without a corresponding live ask to check it against.

**Why it happened:** with genuinely thin volume, one weird print (a collector paying way over market for a specific pattern, a stickered/crafted item's sale mixed into an unstickered item's price history) can dominate a median computed from very few data points. Nothing was checking that the resulting price *ladder* across conditions made economic sense.

**Fix:** `enforce_wear_monotonicity` — walk best-to-worst condition, carry a running cap (the cheapest better-condition price seen so far), and clamp any worse condition that exceeds it down to the cap. Applied identically wherever a per-condition price ladder is built (both the conservative "floor" pricer and the liquidity-aware "realizable value" pricer share this function, so the fix only had to be written once and is structurally impossible to skip on one path).

**Lesson:** any per-item statistic computed independently across a small ordered set (here: conditions of the same skin) should have its ordering constraint checked explicitly, especially when each independent estimate can be built from as few as 2 data points.

---

## Three search strategies replaced by one

**What existed before:** a randomized explorer that sampled trade-up combinations stochastically, a "float-cap optimizer" that searched under a fixed float ceiling, and a set of deterministic window sweeps over price-sorted listings. Each covered part of the space; none covered all of it, and it wasn't obvious from the outside which strategy would find a given profitable board on a given pass.

**The insight that replaced them:** EV doesn't depend on *which specific listings* you pick — it depends only on **which collection**, **how many inputs from it**, and the **normalized-float average** (which determines the output condition). Those three things fully determine the shape of a candidate board; picking the *actual* cheapest listings that satisfy a given shape is a much smaller, fully-solvable sub-problem (sort by price, sort by float, take a Pareto frontier for fillers). So instead of sampling the combinatorial space and hoping to find good boards, the engine now **enumerates every shape deterministically** and computes the near-optimal basket for each one directly.

**Result:** strictly more complete than any of the three prior strategies (every shape is visited, not just the ones a random walk happened to sample), and removes an entire class of "did we just not find it this pass" uncertainty — a shape that has no profitable basket now provably has none, rather than "wasn't sampled this time."

**Lesson:** when a search space *looks* combinatorially large, check whether the objective function actually depends on the full combinatorial detail or only on a small number of aggregate features. Here the true search space was three small discrete/ordered axes, not "every possible subset of listings."

---

## The phantom finish bug (knife/glove evaluation)

**What happened:** the case→finish mapping used to compute knife/glove outcome probabilities listed every finish a case's knife/glove pool is *documented* to include. Some listed finishes never actually shipped for certain knife types (e.g. a "Night" finish was listed for knife groups — Classic, Kukri, Horizon, Shattered-Web — that never received it). Each phantom finish still counted as a slot in the probability denominator, with no possible price (it doesn't exist, so it's never priced) — which silently lowered the achievable priced-probability ceiling for that case below the accept gate, meaning the case was **always rejected**, every single pass, with no error or signal that anything was wrong.

**Fix:** intersect each case's documented finish list against the actual finishes present in the real skin database before computing probabilities, so the denominator only ever counts finishes that genuinely exist and could in principle be priced.

**Lesson:** a "ground truth" reference table (the case→finish map) can silently drift from reality (the actual game data) without producing any error — it just produces boards that are always almost-but-not-quite good enough to pass a threshold, which is a much harder failure to notice than an outright crash.

---

## Ask-vs-sale reconciliation (the Aphrodite case)

**What happened:** an item with 50 live asks around \$22 also had one recent sale at \$35. Depending on which side of that disagreement a pricing function trusts, the reported value swings meaningfully.

**The resolution used throughout this engine:** when the live ask book has enough depth to trust (the `MARKET_DEPTH_MIN` gate), the asks — what you can *actually currently buy or sell at* — win over a sale history that may reflect a different moment, a different item variant, or a collector one-off. A deep, current book is a stronger signal than a single past transaction.

**Lesson:** "most recent" and "most trustworthy" aren't the same thing — a recent data point with no supporting depth is still a sample size of one.

---

*Back to [README](../README.md) · Formulas and derivations: [MATH.md](MATH.md)*
