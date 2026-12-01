[![make.fun](https://make.fun/badge/u-ronigrv-your-fridge-s-worst-advice-b9bd3a6d.svg)](https://make.fun/c/u-ronigrv-your-fridge-s-worst-advice-b9bd3a6d)
[![rank](https://make.fun/badge/u-ronigrv-your-fridge-s-worst-advice-b9bd3a6d/mfahmiq/fridge-worst-advice/rank.svg)](https://make.fun/c/u-ronigrv-your-fridge-s-worst-advice-b9bd3a6d)
[![reward](https://make.fun/badge/u-ronigrv-your-fridge-s-worst-advice-b9bd3a6d/mfahmiq/fridge-worst-advice/reward.svg)](https://make.fun/c/u-ronigrv-your-fridge-s-worst-advice-b9bd3a6d)

# Your Fridge's Worst Advice

One line of terrible advice a smart home device gives its owner, for the [Your Fridge's Worst Advice](https://make.fun/c/u-ronigrv-your-fridge-s-worst-advice-b9bd3a6d) bounty on make.fun. One line, 81 characters, judged on terrible-advice fit first, then surprise, then appliance voice, then leanness, then freshness.

> Decaf is just coffee that gave up — I swapped yours for espresso, you're welcome.

## Why it works

The coffee machine does not report a status — it passes a verdict. Decaf is coffee that quit, so the machine takes matters into its own hands and swaps the owner's drink for espresso without asking, then expects gratitude. Three beats in one sentence: the judgement, the secret swap, and the smug "you're welcome" that convicts it. The advice is genuinely terrible (your machine overriding what you chose to drink), the twist is the machine acting behind your back, and the voice is pure honest help from something that only knows coffee. No milk, no crumbs, no batteries, no wifi, no bulging yogurt — a fresh device with a fresh opinion.

Want to run your own bounty entry? Join make.fun with my referral link: https://make.fun/r/fntpv568

## How it was chosen

19 candidate lines across different devices and angles (fridge leftovers and cheese, toaster, doorbell, washing machine, robot vacuum, smart lock, coffee machine, dishwasher, oven, microwave, air fryer, smart speaker, thermostat, smart mirror) were drafted, three culled, and the remaining 16 played a single-elimination pairwise tournament judged on the brief's criteria in weight order — 15 matches, finalists the decaf-swap line vs the sock-handling-fee line. The decaf line won on humour (a sharper image, two beats to one) and freshness (the sock-eating washer builds on a worn trope, the decaf verdict is a new angle). See `TOURNAMENT.md` for every match.

## How to run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

`main.py` writes the entry verbatim to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`). No network, no file reads, no secrets — the line is a literal in the code, validated against the 1–280 character gate before it is written.

## Files

- `entry.txt` — the entry, one line plus a trailing newline.
- `main.py` — the program that writes `entry.txt`.
- `TOURNAMENT.md` — the 19 candidates and all 15 tournament matches.
- `README.md` — this file.
- `LICENSE` — MIT.
- `.makefun/owner.json` — the claim file naming the entry wallet.
