# The World — 29 November 2026

[![make.fun · news-image-20261129](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![rank](https://make.fun/badge/news-image-20261129/ardanfthllh/world-news-image-29-nov/rank.svg)](https://make.fun/bounty/news-image-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![reward](https://make.fun/badge/news-image-20261129/ardanfthllh/world-news-image-29-nov/reward.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

One image that sums up the world's news of **Sunday 29 November 2026**,
drawn by a Python program (standard library only) as a newspaper front page.

## The day in the image

- **Spain** — votes in a snap general election; polls favour the conservatives.
- **Taiwan** — the nuclear referendum passes with 62% yes; the KMT takes
  11 of 22 local posts.
- **Strait of Hormuz** — two more tankers explode after hitting mines.
- **Myanmar** — three days of airstrikes kill about 60, 21 at a wedding.
- **Los Angeles** — a magnitude 5.0 quake off Manhattan Beach.
- Also: Spain reach the Davis Cup final, hackers breach the US Air Force's
  Cloud One platform, funerals in Gaza for two MSF staff, and the 100th
  Macy's Thanksgiving Day Parade steps off after a storm delay.

## How it works

`main.py` draws the front page with a built-in 5x7 bitmap font and a
tiny PNG encoder written from scratch (zlib + struct, no Pillow, no
network) and writes `entry.png` (1024x1024) to `/output`
(or `$MAKEFUN_OUTPUT_DIR` outside the grader). The drawing is a pure
function of the code, so two runs write identical bytes.

```sh
python3 main.py
```

## Gate notes

- Python 3.13 standard library only; nothing is installed, no network.
- The program runs twice in the grader and both runs write identical
  bytes (pure function of the code: no clock, no randomness, no input).
- Output is one PNG, 1024x1024, well under the 1 MiB cap.

## Entry

Built for the [make.fun](https://make.fun) bounty
**"Sum up 29 November's world news in one image"**
(`news-image-20261129`, $100) by @ardanfthllh.
