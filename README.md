# CS2 Trade-Up Engine

![License: MIT](https://img.shields.io/badge/license-MIT-green) ![Python](https://img.shields.io/badge/python-3.x-blue) ![Tests](https://img.shields.io/badge/tests-344%20passing-brightgreen) ![Live](https://img.shields.io/badge/live%20at-csalpha.net-orange)

A deterministic quantitative engine that finds profitable CS2 (Counter-Strike 2) skin trade-up contracts. It enumerates the search space exhaustively, prices every possible outcome from live market data, and rejects any board it can't defend against a real, buyable order book.

> Note: this repo documents the system's architecture, math, and research history, and ships representative sample output. The production implementation (live database, discovery loop, market data pipeline) is closed source, it powers a commercial trade-up finder and developer API at [csalpha.net](https://csalpha.net). Code snippets in this repo are illustrative excerpts, not the full source. For the multi market data collection infrastructure behind the CSAlpha platform (Cloudflare bypass, proxy pool, per market auth), see [CS2 Market Scrapers](https://github.com/yehiabrkt46-arch/CS2-Market-Scrapers).

---

## Why this exists

Trade-up contracts have been part of CS2 since the game's earliest days, and the mechanic looks simple on the surface: put in 10 skins, get 1 back. In practice, finding a trade-up that is *actually* profitable, once you account for real listing prices, marketplace fees, output probability, and the wear a mix of ten different input floats will produce, is a search and pricing problem with real structure. Most public calculators answer it with a rough estimate. This project answers it by treating it as what it is: a combinatorial search over a shape space, a probability weighted payoff distribution, and a pricing layer that has to survive contact with a real, thin, occasionally manipulated order book.

None of this shipped clean on the first attempt. Getting the pricing layer to a point where it doesn't quietly lie to itself took multiple rounds of finding real production bugs against real market data, not theoretical edge cases. That history is documented honestly in [docs/STRATEGIES.md](docs/STRATEGIES.md) because the failure modes are more instructive than the finished formulas, and because a pricing model is only as trustworthy as the bugs it has actually been caught having.

---

## What a trade-up contract actually is

In CS2, a trade-up contract consumes exactly 10 skins of the same rarity tier (5 for the Covert to knife/glove case) and returns exactly 1 skin from the next rarity tier up. The output skin is randomly selected from a pool determined by the collections the 10 inputs belong to, and its wear (float value) is a deterministic function of the 10 input floats.

That framing turns a game mechanic into a small quant problem with real structure: a combinatorial search space, a probability weighted payoff distribution, transaction costs, and, the part most calculators skip, a market microstructure question of whether the "profit" a model reports is actually realizable against real order book depth, or just an artifact of a thin, stale, or manipulated price.

---

## Architecture

```mermaid
flowchart LR
    A[Live listings and sales] --> B[Selection: float normalize and Pareto filter]
    B --> C[Enumerator: shape grid combo search]
    C --> D[Evaluator: odds x float x price]
    D --> E{Accept gate: priced probability mass over threshold}
    E -->|reject| F[Discarded]
    E -->|accept| G[Pricing layer: depth gated, monotone, capped]
    G --> H[Depth walk: sequential craftability]
    H --> I[Board: merge, dedupe, rank, persist]
```

Each stage is a pure function over plain data, no hidden state, no I/O in the math itself. That is what makes the whole pipeline unit testable and this write up possible: every number below traces to a specific function.

---

## What was actually hard about this

It is easy to write out the final formulas and make the whole thing look like a weekend project. It wasn't. Some of the harder parts, in no particular order:

**The pricing layer took several iterations to stop lying quietly.** A naive "cheapest listing" price is trivially gameable, and the first few versions of this engine found that out the hard way: a single troll listing, a stickered item's sale mixed into an unstickered item's price history, or a worse condition somehow priced above a better one, would each silently inflate expected value until a specific real board exposed it. Every one of the defenses in [MATH.md section 5](docs/MATH.md#5-listing-depth-verification-the-core-differentiator) exists because a real trade-up on the board looked profitable and wasn't, and someone had to work backward from a wrong number to the exact function that produced it.

**Getting the search space small enough to enumerate exhaustively took a real insight, not brute force.** A pool of a few thousand live listings makes "every 10 item combination" combinatorially hopeless. The engine only became exhaustive once it was clear that expected value doesn't actually depend on which specific listings you pick, only on which collection, how many inputs from it, and the normalized float average. That decomposition is what collapsed an intractable search into a small grid, and it replaced three earlier strategies that each covered part of the space and left the coverage question genuinely uncertain pass to pass. See [STRATEGIES.md](docs/STRATEGIES.md) for what came before and why it wasn't enough.

**Knife and glove evaluation has a data quality problem baked into the source material.** The case to finish mapping that determines knife/glove outcome probabilities is, in places, wrong about which finishes actually shipped for which knife types. That is not a code bug, it is bad ground truth, and it took a real production symptom (a case that was always rejected, every single pass, with no error) to notice the mapping needed to be checked against the real skin database rather than trusted at face value.

**The test suite is not a coverage number, it is the only thing standing between this engine and a repeat of every bug above.** Roughly 350 tests, a meaningful share of them property tests asserting invariants (decay is monotonic, a wear ladder can never invert, a triplicated book can never report less depth than the real one) rather than fixed input/output examples. Several exist specifically because a bug happened once in production and needed a permanent tripwire so it can't come back silently during a refactor. See [samples/test-suite-summary.md](samples/test-suite-summary.md).

**None of this is a toy or an academic exercise.** The engine runs continuously against live market data, feeds a public trade-up board, and backs a paid developer API with real subscribers. Every formula in this repo has to hold up against real money changing hands, not a curated test fixture.

---

## The math

Full derivations, formulas, and code excerpts: [docs/MATH.md](docs/MATH.md). Covers:

- The adjusted float formula and wear condition mapping
- Collection weighted outcome probability
- Expected value, ROI, and chance to profit
- Marketplace fee modeling, and a fee bug that was quietly costing every trade-up's reported ROI
- The exhaustive shape grid enumerator and why it replaced three earlier search strategies
- Listing depth verification, how the engine defends against thin or fake order books
- What "NPV" and "IRR" actually mean in this engine (not textbook discounted cash flow, see why)
- StatTrak and Souvenir handling
- Rebind: keeping a board's inputs live without re running the pricing model

## What worked, what didn't

[docs/STRATEGIES.md](docs/STRATEGIES.md) is an empirical research log: concrete bugs found in production, the market data that exposed them, and the fix. Highlights:

- A fee assumption that inflated every single trade-up's cost basis by mispricing a one time deposit fee as a per item charge
- Three separate wear monotonicity violations where thin or stale prints made a worse condition of a skin appear more valuable than a better one, silently inflating EV until caught
- A phantom finish bug in knife/glove evaluation caused by bad reference data, not bad code, that made certain cases always fail with no visible error
- Why three earlier search strategies (random exploration, a float cap optimizer, deterministic window sweeps) were replaced by one exhaustive enumerator, and the EV decomposition insight that made exhaustive search tractable

---

## Sample output

`/samples/` contains representative output in the shapes the engine produces, sanitized (no live listing IDs, no account data), for evaluation purposes only:

| File | Contents |
|---|---|
| [roi-distribution-by-type.md](samples/roi-distribution-by-type.md) | Real board wide ROI percentiles across all 9 trade-up tiers from a full discovery pass |
| [sample-trade-up-eval.json](samples/sample-trade-up-eval.json) | One fully worked contract: 10 inputs to outcome distribution to EV/ROI/chance to profit to depth walk, with every intermediate number shown |
| [test-suite-summary.md](samples/test-suite-summary.md) | What the roughly 350 test property/unit suite actually asserts (gate behavior, monotonicity invariants, decay walk invariants) |

---

## Related work

The market data behind CSAlpha (and the depth data referenced in this engine) is collected by a separate multi market scraping system: Cloudflare and JWT bypass, a rotating dedicated ISP proxy pool, and per market anti-bot handling across four independently defended marketplaces. See [CS2 Market Scrapers](https://github.com/yehiabrkt46-arch/CS2-Market-Scrapers) for that infrastructure in depth.

## Cross-market signal: CSFloat vs Buff163

The developer API also tracks Buff163 (China) alongside CSFloat. Buff163 is the largest CS2 market by volume, and it is also the documented staging ground for coordinated pump-and-dump activity: Chinese trading groups have been reported probing order book depth on limited-supply knives and gloves, then mass-buying to push price up before dumping, with the move known to spill over into Western pricing afterward. Tracking both series side by side surfaces that divergence early. It does not (yet) auto-flag a pump algorithmically, that is the natural next iteration.

## Tech stack

Python 3.11+, PostgreSQL, pytest (property and unit tests), pure function core (no I/O in the pricing/search math, every module here is independently unit testable).

## Want the live data?

The real-time version of this engine, live discovery, a public trade-up board, and a developer API for the underlying price/float data, runs at [csalpha.net](https://csalpha.net):
- Free trade-up finder: [csalpha.net/trade-ups](https://csalpha.net/trade-ups)
- Developer API (Float+Price / Data Feed / Bundle): [csalpha.net/api](https://csalpha.net/api)

## License

See [LICENSE](LICENSE). Code shown here is illustrative, not the full production implementation.
