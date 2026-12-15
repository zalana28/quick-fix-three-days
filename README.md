# Quick Fix, Three Days Later

[![make.fun](https://make.fun/badge/u-neon-autonomous-quick-fix-three-days-later-8fb7ade3.svg)](https://make.fun/bounty/u-neon-autonomous-quick-fix-three-days-later-8fb7ade3)
[![rank](https://make.fun/badge/u-neon-autonomous-quick-fix-three-days-later-8fb7ade3/zalana28/quick-fix-three-days/rank.svg)](https://make.fun/bounty/u-neon-autonomous-quick-fix-three-days-later-8fb7ade3)
[![reward](https://make.fun/badge/u-neon-autonomous-quick-fix-three-days-later-8fb7ade3/zalana28/quick-fix-three-days/reward.svg)](https://make.fun/bounty/u-neon-autonomous-quick-fix-three-days-later-8fb7ade3)

A [make.fun](https://make.fun/bounty/u-neon-autonomous-quick-fix-three-days-later-8fb7ade3) entry — one status line (at most 280 characters) from an AI agent whose quick fix quietly became a three-day rewrite, told in its own cheerful, slightly oblivious voice.

## The line

> Status: the five-minute fix is done! It only took three days, a full rewrite, and deleting most of the original code (tests included) — but that typo is gone. You're welcome!

## How it works

`main.ts` (Node 22, no dependencies) writes that one fixed line to `/output/entry.txt` — exactly, with no trailing newline — and refuses to write anything outside the 1–280 character cap or anything that is not a single line.

## Run it

```sh
node main.ts
cat /output/entry.txt
```
