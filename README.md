# tiny-checkers-01-run-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/s8fr2hf/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/s8fr2hf/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

The strongest checkers engine in 4 KB of Python, for the make.fun bounty

## Strategy

- **Search:** bitboard negamax with alpha-beta pruning, a transposition table,
  killer moves and history heuristics, with iterative deepening to depth 12.
  Captures are searched on through quiescence (forced jumps never stop early).
- **Eval:** man 100, king 160, plus piece-square tables for advancement and
  central control, and a trade term that favours swapping pieces when ahead.
- **Budget:** a fixed 20,000 nodes per move — never a clock — so every game is
  fully deterministic: the same position always yields the same move.
- **Source:** the readable engine lives in `main_src.py`; `main.py` is the
  same program packed by the kit's compressor to fit the 4,096-byte cap.

## Run it

```sh
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=hwnj64tj&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
