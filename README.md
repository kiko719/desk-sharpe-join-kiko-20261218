# Desk Sharpe Climb — Join Entry (kiko719)

[![make.fun bounty](https://make.fun/badge/desk-sharpe-climb-20261217.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261217/kiko719/desk-sharpe-join-kiko-20261218/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217/leaderboard)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261217/kiko719/desk-sharpe-join-kiko-20261218/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217/leaderboard)

This repository is my join entry for the
[make.fun desk-sharpe-climb-20261217 bounty](https://make.fun/bounty/desk-sharpe-climb-20261217)
($250 across 50 paid places, $0 entry fee, deadline 24 December 2026 12:00 UTC,
harness `desk/v1`).

## What is in here

Exactly one entry file, beside this README and the MIT `LICENSE`:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "sharpe-climb"}
```

`DESK.json` (64 bytes) names the `sharpe-climb` campaign and nothing else. That
is deliberate: under `desk/v1` the entry carries no strategy work. The work
lives on the campaign desk, where changes to the shared trading strategy are
checked and credited; this entry is how my account takes part in this round's
places. Any other file in the tree would refuse the entry, so there is none.

## How joining works

The kit's `makefun desk join --campaign sharpe-climb` sends this one-file entry
through make.fun's ordinary submit path (signed by the account's linked Solana
wallet); a GitHub-repository entry naming this repo and commit is the other
route the rules allow. Either way, what is entered is the same `DESK.json`
above — the strategy changes themselves are sent to the desk separately, one
change per submission, against the campaign's latest head.

## The commitment this join makes

Joining alone earns **0 points**. Points only come from strategy changes the
desk credits to my account during the round, each weighed by the class of its
shrunk Sharpe-ratio gain over the current head. So this join is a commitment,
not a result: before the deadline I must land at least one credited change, or
this entry scores nothing.

## Follow-up plan: a structural kill-test, not another tweak

I already kill-tested the obvious knobs on 17 December: covariance shrinkage
and exposure caps both came out negative against the head, so re-tuning those
would just spend checks re-proving a negative. The next angle therefore has to
be **structural** — a change to how the strategy forms or times its positions
rather than a parameter nudge — and it has to clear the desk's paired test with
margin to spare: the Sharpe gain must beat the margin (0.10, or 5% of the
head's Sharpe when higher) by the required standard errors, and stay positive
with every cost doubled. A change that merely tracks the head closely needs a
true gain around 0.26–0.30 to be credited reliably, so the kill-test bar I set
locally is a paired-test margin comfortably above that, on the public sample
paths first, before any desk submission is spent.

## License

MIT — see [LICENSE](LICENSE).
