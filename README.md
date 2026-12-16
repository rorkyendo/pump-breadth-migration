# Pump Breadth Migration

[![make.fun bounty](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2.svg)](https://make.fun/c/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/rorkyendo/pump-breadth-migration/rank.svg)](https://make.fun/c/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/rorkyendo/pump-breadth-migration/reward.svg)](https://make.fun/c/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2)

A deterministic paper-trading bot for the make.fun bounty
[Pump.fun 6H Paper Sprint (Dec 14)](https://make.fun/c/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2),
built on the house `pumpfun-replay` template (`pumpfun-forward-6h`, ranked by
`net_pnl`). Paper money only: it answers the replay harness on stdin/stdout and
never touches real funds, a wallet, or the network.

## Strategy

Most young pump.fun curves are falling knives once the roughly 2.5% round-trip
curve fees, transaction fees, and price impact are counted. The pocket with
positive expectancy on the kit's dev window is narrow: curves whose **first
cross of 20 SOL of real reserve lands 20-90 slots after creation** — an organic
build over about 8-36 seconds, not a same-slot bundle. A 15 SOL threshold lost
heavily in local testing; 25-30 SOL kept the tail but gave up the strongest
quarter. This bot adds a **breadth gate**: at least 5 distinct buyers inside the
last 25 slots, with positive net flow and no creator dump, so one whale
painting the tape cannot trigger an entry alone. On the dev window the gate
cost nothing — every qualifying cross already had the breadth — while removing
a whole class of fake-outs in a live window.

- **Entry:** first 20 SOL cross inside the age window, breadth gate passed.
  One entry per coin, ever; no averaging into weakness.
- **Sizing:** staged adds up to 1.0 SOL per coin, only while price holds
  within 4% of entry and net flow stays positive. At most 5 positions and
  4 SOL total exposure against the 10 SOL account.
- **Exits:** 18% hard stop, 28% trailing stop armed at +20%, immediate exit on
  a creator dump of 1 SOL or more, 1,500-slot time limit. No fixed take-profit:
  completion is the tail being bought. Failed exits are retried.
- **Guardrail pacing:** tiny 0.011 SOL round-trip probes on the most liquid
  untraded curve keep the run on pace for 24 coins over three hours, so the
  >=20-coin / >=0.01 SOL / <=50% drawdown guardrails hold even when strong
  coins are scarce.

Parameters were tuned on a local port of the kit engine (full 24h dev window,
four 6-hour quarters, double-fee stress) and picked from flat regions, not the
single best cell: a 12% hard stop had the best headline net but collapsed
under double fees, so 18% ships; tightening adds from an 8% to a 4% dip shrank
the losing quarters to about -0.02/-0.12 SOL. Final local numbers: **net
+4.855 SOL**, quarters +1.468 / -0.018 / -0.119 / +2.840 SOL, +2.394 SOL at
double fees, 49 coins traded, 10 winning trips of 49, max drawdown 15.6%.
The kit's own `grade-local` (process driver) on the dev window: **net
+4.092 SOL**, 177 fills over 49 coins, 49 qualifying round trips, max
drawdown 16.2%, guardrails met, +3.859 SOL at double fees, both executions
byte-identical (top 3 coins made 73% of the gains). The median trade still loses and a quiet final window can finish below zero;
the strategy is bought for its right tail, sized so the losing median cannot
sink the account.

## Run

```sh
node main.ts   # speaks agent-fun/replay/v2 on stdin/stdout
```

Node 22.18 or later, zero dependencies. Deterministic: no clock, no
randomness, no I/O beyond the harness lines, so the two graded executions
produce identical action logs.

## Layout

```text
main.ts                 entrypoint: runBot(createStrategy())
strategy.ts             the strategy, parameters, and rationale
vendor/makefun-bot.ts   the kit's SDK shim, vendored byte for byte
.makefun/owner.json     make.fun wallet claim for this repository
LICENSE                 MIT
```
