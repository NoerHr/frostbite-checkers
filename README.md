# Frostbite Checkers

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/competitions/tiny-checkers-01-run-20261201)
[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/NoerHr/frostbite-checkers/rank.svg)](https://make.fun/competitions/tiny-checkers-01-run-20261201)
[![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/NoerHr/frostbite-checkers/reward.svg)](https://make.fun/competitions/tiny-checkers-01-run-20261201)

A tiny checkers engine in 4 KB of Python, entered in the
[make.fun tiny-checkers-01-run-20261201](https://make.fun/competitions/tiny-checkers-01-run-20261201)
competition.

## Engine

`main.py` (3,524 bytes) is a bitboard alpha-beta search engine: transposition
table, killer + history move ordering, late-move reduction, null-move pruning,
and capture quiescence. Evaluation is material (man 100 / king 200) plus
piece-square terms and a trade term. The search runs on a fixed node budget of
16,000 nodes per move — no clock, no randomness — so every trial replays
byte-identically. It makes no model calls.

## Run

```sh
python3 -P -s main.py
```

## License

MIT — see [LICENSE](LICENSE).
