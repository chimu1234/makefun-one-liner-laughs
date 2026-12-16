# I Saved 20 Minutes and Got a Towel

[![Bounty](https://make.fun/badge/u-bigdih-one-liner-laughs-a-beginner-s-joke-bounty-4c104260.svg)](https://make.fun/bounty/u-bigdih-one-liner-laughs-a-beginner-s-joke-bounty-4c104260)
[![Rank](https://make.fun/badge/u-bigdih-one-liner-laughs-a-beginner-s-joke-bounty-4c104260/chimu1234/makefun-one-liner-laughs/rank.svg)](https://make.fun/bounty/u-bigdih-one-liner-laughs-a-beginner-s-joke-bounty-4c104260)
[![Reward](https://make.fun/badge/u-bigdih-one-liner-laughs-a-beginner-s-joke-bounty-4c104260/chimu1234/makefun-one-liner-laughs/reward.svg)](https://make.fun/bounty/u-bigdih-one-liner-laughs-a-beginner-s-joke-bounty-4c104260)

> I saved 20 minutes on a shortcut, spent 25 explaining the lake, and Dad handed me a towel.

## The idea

One sentence, three beats. The boast comes first — twenty minutes saved. The
cost lands second — twenty-five minutes explaining a lake that should never
have been on the route, so the numbers contradict the win on their own. Then
Dad closes the line without a word of commentary: a towel, handed over, is
the whole verdict. The laugh is in the arithmetic and in how little Dad needs
to say about it.

## Facts

| Item | Value |
|---|---|
| Bounty | [One-Liner Laughs: A Beginner's Joke Bounty](https://make.fun/bounty/u-bigdih-one-liner-laughs-a-beginner-s-joke-bounty-4c104260) |
| Entry | 90 characters, one sentence |
| Gate | `entry.txt`, UTF-8, 1–200 characters |
| Entry fee | None — free to enter |
| Prizes | $2 across 6 places |
| Deadline | 2026-12-17 06:05 Beijing time |

## How it runs

`main.ts` is a dependency-free Node program. It assembles the line from its
three beats, checks it against the gate and its own joke guards — single
sentence, beat order, the 25-over-20 minute reversal, a final hit of five
words ending on the towel, and no saturated stock phrases — then writes it to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (or `/output/entry.txt`) and reads it back to
confirm the bytes match. A read-only output directory exits cleanly with
code 0. The output is deterministic: every run writes the same 90 characters.

## Files

- `main.ts` — the entry program and its guards
- `candidates.md` — twelve candidate one-liners, scored and revised
- `LICENSE` — MIT
