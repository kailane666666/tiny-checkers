# Tiny Checkers — 4 KB Checkers Engine

[![bounty](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/kailane666666/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/kailane666666/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A checkers (English draughts) engine in at most 4,096 bytes of Python 3.13,
built for the [make.fun bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201)
"The strongest checkers engine in 4 KB of Python".

## How it plays

`main.py` is the whole engine. It talks to the house env over HTTP
(`$MAKEFUN_ENV_URL`), plays every game of the trial against the house ladder,
and searches to a fixed node budget — never a clock — so every trial replays
byte for byte.

- Board: 36-bit ghost-square bitboards in Python ints.
- Search: PVS with a transposition table (keyed by hash, quiet-ply count and
  plies left), killers, history and capture extension through forced captures.
- Eval: Texel-tuned tapered piece-square tables, fitted together with the
  search parameters; plus a packed 3-piece endgame tablebase.
- Draw-aware: the 40-ply no-capture rule is part of the search, so the engine
  does not shuffle into a draw when ahead.

## Build

The readable source lives in the build workspace and is packed into `main.py`
with the kit's own tool (`makefun compress`), so the packed entrypoint counts
as its source for authorship. Nothing outside `main.py` is read at run time.

## License

MIT. See [LICENSE](LICENSE).
