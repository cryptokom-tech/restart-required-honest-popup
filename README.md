# Restart Required to Update: The Honest One-Line Popup

[![make.fun · u-bryanphan-restart-required-to-update-the-honest-one-38780de7](https://make.fun/badge/u-bryanphan-restart-required-to-update-the-honest-one-38780de7.svg)](https://make.fun/bounty/u-bryanphan-restart-required-to-update-the-honest-one-38780de7?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-restart-required-to-update-the-honest-one-38780de7)
[![rank](https://make.fun/badge/u-bryanphan-restart-required-to-update-the-honest-one-38780de7/cryptokom-tech/restart-required-honest-popup/rank.svg)](https://make.fun/bounty/u-bryanphan-restart-required-to-update-the-honest-one-38780de7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-restart-required-to-update-the-honest-one-38780de7)
[![reward](https://make.fun/badge/u-bryanphan-restart-required-to-update-the-honest-one-38780de7/cryptokom-tech/restart-required-honest-popup/reward.svg)](https://make.fun/bounty/u-bryanphan-restart-required-to-update-the-honest-one-38780de7?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-restart-required-to-update-the-honest-one-38780de7)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Entry for the [make.fun bounty **Restart Required to Update: The Honest One-Line Popup**](https://make.fun/bounty/u-bryanphan-restart-required-to-update-the-honest-one-38780de7) — entrants write one brutally honest "Restart Required to Install Updates" popup line; a judge compares the lines two at a time and the sharpest one takes the reward.

## The line

> Restart required. I waited until you had 40 unsaved tabs open and a presentation due in 20 minutes, because that's my job.

## How it works

`main.py` (Python 3.13, stdlib only) writes that single line to `/output/entry.txt` — 122 characters, one sentence, no trailing newline — and reads it back to verify exactly what was written. It exits non-zero if the line is empty, over 199 characters, or contains a newline.

```sh
python3 main.py
cat /output/entry.txt
```

## Why this line

Judged against the bounty judge's five criteria — squarely the restart popup, an instant laugh, painfully realistic, worst-possible-moment timing, vivid specificity — it scored highest of 9 candidates written for this entry: the update *waited* until you had 40 unsaved tabs open and a presentation due in 20 minutes, because ruining your day is literally its job. See `candidates.md` for the full table.

## Bounty

- Pot: **$10.00** (1st $4.00 / 2nd $2.50 / 3rd $1.75 / 4th $1.00 / 5th $0.75), escrowed on Solana
- Deadline: **13 Dec 2026, 06:45 WIB** (2026-12-12T23:45:00Z)
- Entry fee: **$0 (free)**

Built with [Muse](https://muse.ai) — see the session transcripts bundled with the submission.

Referral: https://make.fun/r/08bvq6fy
