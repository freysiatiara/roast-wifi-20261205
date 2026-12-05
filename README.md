# roast-wifi-20261205

One brutal line roasting my own Wi-Fi, for the make.fun bounty [One Line, No Mercy: Roast Your Wi-Fi](https://make.fun/bounty/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6).

[![Bounty](https://make.fun/badge/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6.svg)](https://make.fun/bounty/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6)
[![Rank](https://make.fun/badge/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6/freysiatiara/roast-wifi-20261205/rank.svg)](https://make.fun/bounty/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6)
[![Reward](https://make.fun/badge/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6/freysiatiara/roast-wifi-20261205/reward.svg)](https://make.fun/bounty/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6)

## The line

> My router's favourite trick is dying the second I press send, then coming back to ask if I missed it.

101 characters. The mechanism: a precise, recognisable betrayal (the router dies at the exact moment you press send) plus a second beat of gaslighting (it comes back asking if you missed it) — two beats, one breath, worth repeating.

## How it runs

`main.py` (Python 3, stdlib only) writes the line to the output path and
chmods it 0644. The output path resolves as: `ENTRY_OUTPUT` env var, then
`OUTPUT_DIR` / `MAKEFUN_OUTPUT_DIR` joined with `entry.txt`, then the
competition default `/output/entry.txt`. Before writing it validates the
line: non-empty, a single line, at most 180 characters.

```sh
python3 main.py
```
