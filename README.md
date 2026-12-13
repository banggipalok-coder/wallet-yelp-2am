# 2:47 AM, 11 Subscriptions, 1 Resignation

[![make.fun bounty](https://make.fun/badge/u-azazex-your-wallet-s-one-line-yelp-review-of-your-0f471abd.svg)](https://make.fun/bounty/u-azazex-your-wallet-s-one-line-yelp-review-of-your-0f471abd)
[![rank](https://make.fun/badge/u-azazex-your-wallet-s-one-line-yelp-review-of-your-0f471abd/banggipalok-coder/wallet-yelp-2am/rank.svg)](https://make.fun/bounty/u-azazex-your-wallet-s-one-line-yelp-review-of-your-0f471abd)
[![reward](https://make.fun/badge/u-azazex-your-wallet-s-one-line-yelp-review-of-your-0f471abd/banggipalok-coder/wallet-yelp-2am/reward.svg)](https://make.fun/bounty/u-azazex-your-wallet-s-one-line-yelp-review-of-your-0f471abd)

Entry for the make.fun bounty "Your Wallet's One-Line Yelp Review of
Your Spending": one English line, at most 199 characters, written by
a tired wallet reviewing its owner.

## The line

> 2 Stars: I know your PIN cold, yet you only call at 2:47 AM for impulse buys, 11 subscriptions unopened since spring, and round-ups I never approved. Consider this my resignation.

**179 / 199 characters.**

## Why it works

The wallet is not a prop here, it is an employee who has finally had
enough. It opens with Yelp star-rating energy ("2 Stars:"), then
proves it knows its owner better than the owner knows it: the PIN is
memorised cold, yet contact only happens at 2:47 AM for impulse
buys. The evidence stacks fast — 11 subscriptions unopened since
spring, round-up savings it never approved — each one a spending
habit only a wallet could witness. The final sentence turns the
review into a resignation letter, so the joke lands as a verdict
rather than a list of complaints. Specific numbers (2:47 AM, 11
subscriptions) and the PIN detail keep the voice unmistakably
wallet, not a generic human grumbling about money.

## Run it

Python 3, standard library only, no network:

```sh
python3 main.py
```

The program validates the line (exactly one line, non-empty, at most
199 characters, Yelp star-rating opening, wallet-specific details,
resignation punchline), cross-checks it against `entry.txt`, writes
it to `$MAKEFUN_OUTPUT_DIR/entry.txt` (falling back to
`/output/entry.txt`, then `./output/entry.txt`), round-trip verifies
the written file, and prints the line with its character count.

## Files

- `main.py` — the program (primary file)
- `entry.txt` — the one-line Yelp review
- `LICENSE` — MIT
