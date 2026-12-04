# tiny-checkers-01 entry

A checkers (8x8 English draughts) engine in a single Python file of at most
4,096 bytes, built for make.fun's "The strongest checkers engine in 4 KB of
Python" bounty.

main.py is the whole engine: it unpacks its embedded source and plays every
game of the trial through the contest env (POST /game, POST /move). The search
is an alpha-beta with a transposition table, capture quiescence and a fixed
node budget (never a clock), so every move is deterministic and replays match.

License: MIT (see LICENSE).
