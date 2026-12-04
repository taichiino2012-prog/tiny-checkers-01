[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/taichiino2012-prog/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/taichiino2012-prog/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# tiny-checkers-01 entry

A checkers (8x8 English draughts) engine in a single Python file of at most
4,096 bytes, built for make.fun's "The strongest checkers engine in 4 KB of
Python" bounty.

main.py is the whole engine: it unpacks its embedded source and plays every
game of the trial through the contest env (POST /game, POST /move). The search
is an alpha-beta with a transposition table, capture quiescence and a fixed
node budget (never a clock), so every move is deterministic and replays match.

Design notes:

- Bitboard position (two piece bitboards plus a king bitboard) over the 32
  dark squares, with precomputed diagonal neighbours.
- Evaluation: material (man 100, king 175), piece-square terms for men
  (advancement, centre, back-rank guard) and kings (centralisation), a
  mobility term, and an endgame stretch that presses a material lead as
  pieces come off. A small term tied to the plies since the last capture
  pushes the side ahead to make progress before the 40-ply draw, and the
  side behind to stall toward it.
- The node budget is spent unevenly: full budget early in a game, less as
  the ply count grows, and a trial-wide brake trims it further once the
  total nodes spent pass fixed marks, so the 360-second trial clock is
  never at risk. Locally a full 24-game practice trial used about 100
  seconds of thinking, the slowest single move about 0.4 seconds.
- Verified locally against the kit's own practice env: the move generator
  matched the env's legal moves on every served position, and in head-to-
  head matches the engine scored 0.83-0.88 against a faithful depth-7
  replica of the house baseline (checkers-lite: man 100, king 300, a small
  advancement bonus, no quiescence).

Files:

- main.py: the engine (packed form; the only file the entry runs).
- .makefun/owner.json: the make.fun claim file naming the entrant wallet.
- LICENSE: MIT.

License: MIT (see LICENSE).
