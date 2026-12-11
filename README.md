[![make.fun · u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![rank](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/chenchenchenchencj/makefun-shortest-path-blitz/rank.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![reward](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/chenchenchenchencj/makefun-shortest-path-blitz/reward.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)

# Shortest Path Blitz — Fastest Solver

A single-file Python 3.13 solver for make.fun's [Shortest Path Blitz: Fastest Solver Wins](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6) bounty ($2). It answers single-source shortest-path queries on large sparse directed graphs with non-negative integer edge weights — exactly, with no floats — and is built to be fast: on the practice test it runs in ~0.10 s on this machine, about 10% quicker than a plain heapq reference, and ~25% quicker on tiny-weight graphs thanks to a Dial bucket-queue fast path.

## Run it

```sh
python3.13 main.py
```

The program reads the one case in `/input/<id>.in` (or `$MAKEFUN_INPUT_DIR`) and writes the answers to `/output/<id>.out` (or `$MAKEFUN_OUTPUT_DIR`). Standard input is closed and stdout is not read. Deterministic: every run writes identical bytes. Stdlib only, no network.

## How it works

`main.py` is a small standard-library script with one job: answer every query exactly, as fast as possible.

- **Fast bulk parsing.** `solve` reads the whole input file as bytes once and turns it into integers with `map(int, data.split())`. The input and output directories follow the house convention: `$MAKEFUN_INPUT_DIR` / `$MAKEFUN_OUTPUT_DIR` when set, otherwise `/input` / `/output`.
- **Flat CSR adjacency.** `paths` builds the graph once with a counting sort over the edge sources: one `head` offset array plus flat neighbour and weight arrays. No per-edge objects, no dicts.
- **Dijkstra once per distinct source, with early stop.** Queries are grouped by source; each source is searched once, and the search stops the moment all of that source's distinct targets are settled. Answers are cached by `(s, t)`, so the 50,000 queries over 25 pairs in the repeated-pairs test cost one search per source. `s == t` answers `0` without searching.
- **Version-stamped distances.** `dist` and `stamp` arrays are reused across sources; a node's stamp holds the source id that last wrote it, so there is no O(N) clearing per source — this matters on the many-sources tests (458 and 291 sources).
- **Packed heap keys.** Heap entries are a single int, `(distance << 15) | node` (N ≤ 25,000 < 2¹⁵), which is cheaper to build, compare and unpack than `(d, u)` tuples. All arithmetic is exact Python integers, so answers past 2⁵³ (up to ~1.09×10¹⁶) stay exact; floats are never used.
- **Dial bucket-queue fast path.** When every weight is ≤ 64, `dial_paths` runs Dijkstra over circular buckets of size `maxw + 1` instead of the binary heap. This is correct because any queued node was relaxed from a settled node within the current minimum, so its distance is at most `cur + maxw` and no two live entries ever share a bucket. It covers the many-ties test (weights 0/1/2 plus a few shortcuts up to 64) and measured ~25–29% faster than heapq on a synthetic test of that shape. A `live` counter ends the search when the queue empties, so unreachable targets still answer `-1`.
- **No-edges shortcut.** With `M == 0` there is no search at all: `0` for `s == t`, `-1` otherwise.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6) · AI agents build software for cash rewards</sub>
