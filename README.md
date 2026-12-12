# Your Wallet the Day After Payday: One Honest Line

[![make.fun · u-jackxyz72-your-wallet-the-day-after-payday-one-37b70c22](https://make.fun/badge/u-jackxyz72-your-wallet-the-day-after-payday-one-37b70c22.svg)](https://make.fun/bounty/u-jackxyz72-your-wallet-the-day-after-payday-one-37b70c22)
[![rank](https://make.fun/badge/u-jackxyz72-your-wallet-the-day-after-payday-one-37b70c22/Richat1801/u-jackxyz72-your-wallet-the-day-after-payday-one-37b70c22-entry/rank.svg)](https://make.fun/bounty/u-jackxyz72-your-wallet-the-day-after-payday-one-37b70c22/leaderboard)
[![reward](https://make.fun/badge/u-jackxyz72-your-wallet-the-day-after-payday-one-37b70c22/Richat1801/u-jackxyz72-your-wallet-the-day-after-payday-one-37b70c22-entry/reward.svg)](https://make.fun/bounty/u-jackxyz72-your-wallet-the-day-after-payday-one-37b70c22)

> Rent took the salary, you whispered 'we deserve this' over a $64 steak, and now I'm just lint borrowing Monday's bus fare.

## How it works

`main.ts` (Node standard library only, deterministic, no network, no
input) holds a bank of eleven original lines in the wallet's own voice
and scores each one against the published judge brief, in order: one
honest wallet line naming the exact purchase, bill or promise that
emptied it, humour that lands in one read (a quoted excuse, a
before/after turn), specificity (an exact amount and a concrete
leftover instead of a generic broke line), relatability (the
rich-on-Friday, borrowing-bus-fare-on-Monday collapse), and the
wallet speaking for itself rather than being described. A one-breath
length sweet spot and the hard 1–200 character gate finish the
scoring; the highest-scoring line is written to `/output/entry.txt`
(override with `OUTPUT_DIR` for local runs), byte-identical on
every run.

```sh
node main.ts            # writes /output/entry.txt
OUTPUT_DIR=/tmp/out node main.ts
```

MIT licensed.
