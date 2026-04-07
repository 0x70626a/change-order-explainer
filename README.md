# Change vs Post/Cancel on Monad

How Perpl's native Change order keeps the book full during market maker requotes — and why it matters on a parallel-execution chain.

## Pages

- **[Overview](https://0x70626a.github.io/change-order-explainer/)** — One-pager explaining the Change order advantage
- **[Interactive Simulation](https://0x70626a.github.io/change-order-explainer/interactive.html)** — Watch 5-10 market makers requote side-by-side: Post/Cancel (serial) vs Change (parallel)
- **[Technical Diagrams](https://0x70626a.github.io/change-order-explainer/diagrams.html)** — State contention maps, execution timelines, liquidity continuity analysis

## TL;DR

Cancel/Post forces every market maker to write to the same global storage slots (`Index16Bit.root`, `numOrders`). On Monad's parallel executor, this creates conflicts that serialize all requotes — collapsing parallelism to 1x and thinning the book during every price move.

Change modifies orders in place. No ID allocation, no global counters. Each MM's transaction touches only its own storage. Zero conflicts. Full parallelism. Book depth stays at 100%.

| | Post/Cancel | Change |
|---|---|---|
| Execution | Serial | Parallel |
| Depth during requote | 40-80% | 100% |
| Gas per requote | ~120-160k | ~50-70k |
| State conflicts | N | 0 |
