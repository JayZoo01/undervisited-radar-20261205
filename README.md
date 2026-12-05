[![make.fun · u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/JayZoo01/undervisited-radar-20261205/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/JayZoo01/undervisited-radar-20261205/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

# Undervisited Radar — sustained-growth breakout ranker

An offline program (Node 22, `main.ts`, no dependencies) that reads one
Roblox snapshot and writes a ranked shortlist of the games under 25,000
visits most likely to pass 100,000 visits within the next 30 days.

## The core idea

A breakout is a game whose daily visits keep **growing**, not one that is
merely big today. The program scores every eligible game with a logistic
model of P(breakout) fitted on the kit's 12 public practice snapshots
(2,325 eligible games, 68 known breakouts):

- **Sustained growth** — a Theil-Sen (median pairwise) log-slope of daily
  visits. A one-day spike that fades looks steep to a naive slope but flat
  here; a steady climber is modest but persistent. Growth from a 3–4 day
  launch ramp is shrunk to zero: a launch curve is not sustained growth,
  and launch ramps are the top false positive.
- **Required multiple** — the visits a game still needs (100,000 − visits)
  over 30 days at its current level. A game must grow 2–10× to break out;
  that multiple is the bar its growth must clear.
- **Staying power** — favorites share and session length; growth that
  lasts is what pays.
- **Week climate** — the snapshot's own median growth and share of hot
  games tell a viral week (pick up to 10) from a dead week (pick nothing:
  an empty list is the only passing answer there).

Picks are the games with P ≥ 0.2, best first, at most 10.

## Validation (leave-one-snapshot-out, honest estimate)

Mean checker score **0.707**, **12 of 12** practice snapshots pass at the
0.4 bar; the three no-breakout weeks are all correctly answered with an
empty list. The two quiet weeks pass via a climate-gated fallback: when the
model picks nothing but the week climate says "breakout week, not a dead
week", take the single best sustained grower. Grade-local (official path):
**100/100** (13/13 cases). Full decision log in the build notes.

## Running it

The grader runs `node main.ts` once per case with the case mounted at
`/input/<id>.in`; the program writes `/output/<id>.out`. Locally:

```
MAKEFUN_INPUT_DIR=<dir with .in files> MAKEFUN_OUTPUT_DIR=<out dir> node main.ts
```

Each run takes ~30 ms per snapshot, far inside the 2-second cap, and is
fully deterministic (pure arithmetic, no randomness, no clock, no network).
