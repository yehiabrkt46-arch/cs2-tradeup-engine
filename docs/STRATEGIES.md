# Strategies: What Worked, What Didn't

An empirical research log. Every entry below is a real bug that shipped, the market data or test that exposed it, and the fix. Kept because the failure modes are more instructive than the final state, and because a pricing model is only as trustworthy as its history of getting caught being wrong. None of these were found by staring at the code, they were all found by staring at a specific real trade-up on the board that looked wrong and working backward from the wrong number to the exact function that produced it.

---

## The phantom buyer fee

What happened: every input's cost was computed with a 2.8% plus $0.30 buyer fee, on top of the price. That number is real, it's CSFloat's card deposit processing fee, charged when you top up your account balance with a card. The bug: it was applied per item, on every trade-up input, as if you paid a deposit fee every time you bought a skin, rather than once per balance top-up, which can fund dozens of purchases.

Impact: every single board's reported cost was inflated, which understated ROI across the board. A trade-up genuinely worth plus 40% might have shown plus 30%, or a marginal plus 2% might have shown negative and been silently dropped from the board entirely. This one is easy to underestimate the impact of: it wasn't a bug in one board, it was a constant offset applied to every single cost computation the engine has ever made, for as long as it shipped.

Fix: buyer fee default changed to 0% (CSFloat balance purchases are free), the fee constant stays env overridable in case a future fee structure changes, but nothing in the codebase applies a per item deposit charge anymore. Verified by rewriting the fee unit tests first, then confirming every downstream EV/ROI assertion in the eval layer tests still held.

Lesson: a real number (the fee genuinely exists) can still be the wrong number for the context it's applied in. The fix wasn't disputing the fee, it was disputing where in the transaction lifecycle it applies. This is the kind of bug that's genuinely hard to catch by code review alone, since every line involved is individually correct, and only wrong in aggregate.

---

## Wear monotonicity violations

What happened: three separate real production cases where a worse condition of a skin was priced above a better condition of the same skin, because the worse condition's price came from a single thin, stale, or contaminated print rather than a liquid market read.

- SSG 08 | Death Strike: Battle-Scarred priced at $332, Field-Tested at $175, Well-Worn at $166. Worse conditions priced above better ones, in what should be a strictly decreasing order.
- XM1014 | Ancient Lore: Battle-Scarred at $200 versus Factory New at $100. Same inversion, on the realizable value side of the pricing layer rather than the output net price side, which is what made it clear this needed a shared fix rather than two separate patches for what looked at first like two unrelated bugs.
- A stickered/StatTrak craft contaminated sale median inflated a nominally better condition's sale price without a corresponding live ask to check it against.

Why it happened: with genuinely thin volume, one weird print (a collector paying way over market for a specific pattern, a stickered or crafted item's sale mixed into an unstickered item's price history) can dominate a median computed from very few data points. Nothing was checking that the resulting price ladder across conditions made economic sense.

Fix: a shared function that walks best to worst condition, carries a running cap (the cheapest better condition price seen so far), and clamps any worse condition that exceeds it down to the cap. Applied identically wherever a per condition price ladder is built, both the conservative floor pricer and the liquidity aware realizable value pricer share this function, so the fix only had to be written once and is structurally impossible to skip on one path.

Lesson: any per item statistic computed independently across a small ordered set (here, conditions of the same skin) should have its ordering constraint checked explicitly, especially when each independent estimate can be built from as few as 2 data points. It took finding this bug twice, on two different sides of the pricing layer, before it became clear the two bugs were the same bug in two places, and that the fix belonged in one shared function, not two patches.

---

## Three search strategies replaced by one

What existed before: a randomized explorer that sampled trade-up combinations stochastically, a float cap optimizer that searched under a fixed float ceiling, and a set of deterministic window sweeps over price sorted listings. Each covered part of the space, none covered all of it, and it wasn't obvious from the outside which strategy would find a given profitable board on a given pass. This meant a genuinely profitable board could exist and simply never get sampled, with no way to distinguish "this doesn't exist" from "we didn't happen to look here."

The insight that replaced them: EV doesn't depend on which specific listings you pick, it depends only on which collection, how many inputs from it, and the normalized float average, which determines the output condition. Those three things fully determine the shape of a candidate board. Picking the actual cheapest listings that satisfy a given shape is a much smaller, fully solvable sub problem (sort by price, sort by float, take a Pareto frontier for fillers). So instead of sampling the combinatorial space and hoping to find good boards, the engine now enumerates every shape deterministically and computes the near optimal basket for each one directly.

Result: strictly more complete than any of the three prior strategies, every shape is visited, not just the ones a random walk happened to sample, and it removes an entire class of "did we just not find it this pass" uncertainty. A shape that has no profitable basket now provably has none, rather than "wasn't sampled this time."

Lesson: when a search space looks combinatorially large, check whether the objective function actually depends on the full combinatorial detail or only on a small number of aggregate features. Here the true search space was three small discrete or ordered axes, not every possible subset of listings, and getting to that realization took genuinely living with the sampling based approach long enough to notice its coverage uncertainty was the real problem, not its sample count.

---

## The phantom finish bug (knife/glove evaluation)

What happened: the case to finish mapping used to compute knife/glove outcome probabilities listed every finish a case's knife/glove pool is documented to include. Some listed finishes never actually shipped for certain knife types (for example a Night finish was listed for knife groups, Classic, Kukri, Horizon, Shattered Web, that never received it). Each phantom finish still counted as a slot in the probability denominator, with no possible price (it doesn't exist, so it's never priced), which silently lowered the achievable priced probability ceiling for that case below the accept gate, meaning the case was always rejected, every single pass, with no error or signal that anything was wrong.

Fix: intersect each case's documented finish list against the actual finishes present in the real skin database before computing probabilities, so the denominator only ever counts finishes that genuinely exist and could in principle be priced.

Lesson: a ground truth reference table (the case to finish map) can silently drift from reality (the actual game data) without producing any error, it just produces boards that are always almost but not quite good enough to pass a threshold, which is a much harder failure to notice than an outright crash. This one took the longest to track down of anything in this list, because there was no error to chase, just a case that quietly never appeared on the board, and confirming it wasn't simply unprofitable took cross-referencing the finish list against real listing data by hand.

---

## Ask versus sale reconciliation (the Aphrodite case)

What happened: an item with 50 live asks around $22 also had one recent sale at $35. Depending on which side of that disagreement a pricing function trusts, the reported value swings meaningfully.

The resolution used throughout this engine: when the live ask book has enough depth to trust (the market depth gate), the asks, what you can actually currently buy or sell at, win over a sale history that may reflect a different moment, a different item variant, or a collector one-off. A deep, current book is a stronger signal than a single past transaction.

Lesson: most recent and most trustworthy aren't the same thing, a recent data point with no supporting depth is still a sample size of one.

---

*Back to [README](../README.md), formulas and derivations: [MATH.md](MATH.md)*
