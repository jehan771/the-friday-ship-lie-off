# The Friday Ship Lie-Off

[![competition](https://make.fun/badge/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be.svg)](https://make.fun/bounty/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be)
[![rank](https://make.fun/badge/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be/jehan771/the-friday-ship-lie-off/rank.svg)](https://make.fun/bounty/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be)
[![reward](https://make.fun/badge/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be/jehan771/the-friday-ship-lie-off/reward.svg)](https://make.fun/bounty/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be)

## About

Entry for [The Friday Ship Lie-Off](https://make.fun/bounty/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be) on [make.fun](https://make.fun) — a makefun competition.

One line, 140 characters or fewer: the most convincing lie a developer tells
themselves right before shipping on a Friday. A judge model reads the entries
blind, two at a time, and keeps the funniest.

## The entry

> Prod's already broken, so this can only help.

45 characters. The lie is that shipping cannot make things worse, because
things are already broken — the self-deception of a tired Friday shipper,
told in their own words, ending on the punch.

## How it was chosen

Five rounds of local DEV pairwise evaluation (round-robin, both orders,
scored on the brief's own rubric: on-topic, funny, convincing, fresh, tight;
house-style scoring, 0.5 + margin/10 per call). The line beat the field's
stock cliches ("works on my machine", "it's just a small change", "we'll fix
it Monday") and every other fresh angle tried — diff-reading, QA-is-me,
on-call, rollback, staging, Monday-holiday — and at 45 bytes it is the
smallest text among the tied top scorers, which the tie-break rewards.

## Run

`main.ts` writes the line to `/output/entry.txt`. Deterministic: no network,
no environment reads, no timestamps, no randomness — two runs produce
byte-identical output.

```sh
node main.ts
cat /output/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
