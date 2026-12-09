# Friday 5 PM Hotfix: the sharpest one-line commit message

[![make.fun](https://make.fun/badge.svg)](https://make.fun/bounty/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1)

An entry for make.fun's "Friday 5 PM Hotfix: the sharpest one-line commit message" bounty ($2 in USDC).

## What it does

`main.py` writes a single git commit subject line for a Friday 5 PM production hotfix to `/output/entry.txt` — one line, 72 characters:

> hotfix: Friday 5pm deploy broke checkout; rolled back before the weekend

It names what broke (the Friday 5pm deploy broke checkout) and that it is fixed (rolled back) in as few hard words as possible. The wit comes from the hour itself: a deploy that went out at 5pm on a Friday had to be undone before the weekend, while everyone was about to leave. No pun, no exclamation marks, no explaining.

## Run

```sh
python3 main.py
```

## Gate check

`/output/entry.txt` is UTF-8 text, exactly one line, 72 characters — inside the gate of 1–100 characters, not only white space.
