# What the Test Suite Actually Asserts

The production engine carries ~350 tests (344 passing + 1 integration test gated on a live test-database connection at last count). This isn't a coverage-percentage brag — it's a summary of *what kind of claims* the suite makes, because the kind of test matters more than the count.

## Unit tests: pure-function correctness

Every module in the pipeline (float math, odds, fees, pricing, enumeration, merge/dedup) is a pure function over plain dicts — no I/O, no database, no network. That means each one is tested with plain input/output assertions: given these inputs, exactly this output. This is what makes the whole engine auditable — a reviewer can check `output_float()` against three lines of arithmetic and trust it, rather than trusting an integration test that happens to pass.

## Property tests: invariants that must hold across *all* inputs, not just examples

The more interesting tests aren't "does this specific input produce this specific output" — they're statements that must be true for every possible input:

- **`npv >= profit`** — the depth-decay walk can only ever add non-negative contributions (see MATH.md §6), so total NPV across all craftable contracts can never be less than the profit of the first contract alone.
- **`max_craftable >= 1`** for any board that made it onto the persisted board at all (the board only stores boards where a first profitable contract was found).
- **Decay is monotonic** — each successive contract in the depth walk is non-increasing in profit (the walk consumes the cheapest listings first, so later contracts can only get more expensive, never cheaper).
- **Triplicated-book depth never decreases max_craftable versus the single-market book** — a direct regression test against the book-triplication bug documented in STRATEGIES.md: the ×3 proxy must always report *at least* what the real single-market walk found, never less.
- **Wear monotonicity holds after `enforce_wear_monotonicity`** — for any input price ladder, the output ladder must be non-increasing from best to worst condition, for every condition pair, not just the three specific cases that were caught in production.

## Regression tests: specific historical bugs, pinned so they can't come back

Several tests exist *specifically* because a bug happened once in production and the fix needs a permanent tripwire:

- The two gun-evaluator accept-gate tests (`test_eval_value_lookup_zero_drops_outcome`, `test_eval_rejects_when_outcomes_unpriced`) assert that a board with too little priced probability mass is rejected, not silently under-priced — pinned after the accept gate was accidentally dropped once during a refactor and had to be restored.
- `REF_CAP_TOLERANCE` defaulting to exactly `1.0` is asserted directly, after a period where the code default, the docstring, and a test disagreed with each other (a three-way inconsistency that's easy to introduce silently and easy to miss in review — the test exists specifically so it can't happen again unnoticed).

## What this buys, concretely

A model with no discount rate, no market-clearing assumption, and no guarantee of real-world execution risk still needs *some* form of ground truth. Here it's: pure functions you can check by hand, invariants that must hold universally rather than on cherry-picked examples, and permanent regression coverage for every bug this project has actually shipped. None of that proves the model is *right* about the market — but it does mean every number it reports traces back to a function whose behavior is fully specified and independently checked.
