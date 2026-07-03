# CS2 Trade-Up Engine

A deterministic quantitative engine that finds profitable CS2 (Counter-Strike 2) skin trade-up contracts: it enumerates the search space exhaustively, prices every possible outcome from live market data, and rejects any board it can't defend against a real, buyable order book.

> **Note:** This repo documents the system's architecture, math, and research history, and ships representative sample output. The production implementation (live database, discovery loop, market-data pipeline) is closed-source: it powers a commercial trade-up finder and developer API at [csalpha.net](https://csalpha.net). See [Sample Output](#sample-output) and [Live Access](#want-the-live-data) below. Code snippets in this repo are illustrative excerpts, not the full source.

---

## What a trade-up contract actually is

In CS2, a **trade-up contract** consumes exactly 10 skins of the same rarity tier (5 for the Covert→knife/glove case) and returns exactly 1 skin from the next rarity tier up. The output skin is randomly selected from a pool determined by the **collections** the 10 inputs belong to, and its **wear (float value)** is a deterministic function of the 10 input floats. This project treats that mechanic as a search-and-pricing problem: given today's live listings across a market, which combination of 10 buyable skins produces the best risk-adjusted return?

That framing turns a game mechanic into a small quant problem with real structure: a combinatorial search space, a probability-weighted payoff distribution, transaction costs, and — the part most calculators skip — a market-microstructure question of whether the "profit" a model reports is actually realizable against real order-book depth, or just an artifact of a thin, stale, or manipulated price.

---

## Architecture

```mermaid
flowchart LR
    A[Live listings + sales<br/>market data] --> B[Selection<br/>float-normalize + Pareto filter]
    B --> C[Enumerator<br/>shape-grid combo search]
    C --> D[Evaluator<br/>odds x float x price]
    D --> E{Accept gate<br/>priced probability mass >= threshold}
    E -->|reject| F[Discarded]
    E -->|accept| G[Pricing layer<br/>depth-gated, monotone, capped]
    G --> H[NPV / depth walk<br/>sequential craftability]
    H --> I[Board<br/>merge, dedupe, rank, persist]
```

Each stage is a pure function over plain data (no hidden state, no I/O in the math itself), which is what makes the whole pipeline unit-testable and this write-up possible: every number below traces to a specific function.

---

## The math

Full derivations, formulas, and code excerpts: **[docs/MATH.md](docs/MATH.md)**. Covers:

- The adjusted-float formula and wear-condition mapping
- Collection-weighted outcome probability
- Expected value, ROI, and chance-to-profit
- Marketplace fee modeling (and a fee bug that was quietly costing every trade-up's reported ROI)
- The exhaustive shape-grid enumerator and why it replaced three earlier search strategies
- Listing-depth verification — how the engine defends against thin/fake order books
- "NPV" and "IRR" as this engine actually computes them (not textbook discounted cash flow — see why, and what they mean instead)
- StatTrak and Souvenir handling
- Rebind: keeping a board's inputs live without re-running the pricing model

## What worked, what didn't

**[docs/STRATEGIES.md](docs/STRATEGIES.md)** is an empirical research log: concrete bugs found in production, the market data that exposed them, and the fix. This is the part most write-ups skip and the part that actually matters — a model is only as good as its failure modes. Highlights:

- A fee assumption that inflated *every single trade-up's* cost basis by mispricing a one-time deposit fee as a per-item charge
- A book-triplication depth heuristic that looked reasonable and produced a systematically wrong answer (the "gun-x1" bug)
- Three separate wear-monotonicity violations where thin/stale prints made a *worse* condition of a skin appear more valuable than a *better* one — silently inflating EV until caught
- Why three earlier search strategies (random exploration, a float-cap optimizer, deterministic window sweeps) were replaced by one exhaustive enumerator, and the EV-decomposition insight that made exhaustive search tractable

---

## Sample output

`/samples/` contains representative output in the shapes the engine produces — sanitized (no live listing IDs, no account data), for evaluation purposes only:

| File | Contents |
|---|---|
| [`roi-distribution-by-type.md`](samples/roi-distribution-by-type.md) | Real board-wide ROI percentiles across all 9 trade-up tiers from a full discovery pass |
| [`sample-trade-up-eval.json`](samples/sample-trade-up-eval.json) | One fully-worked contract: 10 inputs → outcome distribution → EV/ROI/chance-to-profit → depth walk, with every intermediate number shown |
| [`test-suite-summary.md`](samples/test-suite-summary.md) | What the ~350-test property/unit suite actually asserts (gate behavior, monotonicity invariants, decay-walk invariants) |

---

## Tech stack

Python 3.11+ · PostgreSQL · pytest (property + unit tests) · pure-function core (no I/O in the pricing/search math — every module here is independently unit-testable)

## Want the live data?

The real-time version of this engine — live discovery, a public trade-up board, and a developer API for the underlying price/float data — runs at **[csalpha.net](https://csalpha.net)**:
- Free trade-up finder: [csalpha.net/trade-ups](https://csalpha.net/trade-ups)
- Developer API (Float+Price / Data Feed / Bundle): [csalpha.net/api](https://csalpha.net/api)

## License

See [LICENSE](LICENSE). Code shown here is illustrative, not the full production implementation.
