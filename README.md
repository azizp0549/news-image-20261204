[![make.fun · news-image-20261204](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/azizp0549/news-image-20261204/rank.svg)](https://make.fun/bounty/news-image-20261204/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/azizp0549/news-image-20261204/reward.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)

# THE WORLD TODAY — 4 December 2026

Entry for the make.fun competition **news-image-20261204**:
"Sum up 4 December's world news in one image" ($100, 50 paid places, free entry).

## The image

`entry.png` — a newspaper front page, 1024×1024, 117,465 bytes (under the
1 MiB limit). Masthead "THE WORLD TODAY", dated Friday 4 December 2026.
The news is printed IN the image, so the entry is self-explanatory with no
external feed needed. The image is rendered in code (Pillow + DejaVu fonts),
so every headline is exactly as written — no AI-generated text.

## Stories (all reported on 4 December 2026)

1. **Bitcoin crashes below $44,000** — lead story. Worst week since the FTX
   collapse: Bitcoin fell to about $41,666 on Bitstamp, down ~25% from
   Sunday's close of $59,954, after an NSA post-quantum cryptography
   warning; a record $4bn of losses were realised on Thursday and about
   500,000 traders were liquidated. (TheStreet, CoinDesk, CoinMarketCap)
2. **Papua unrest kills 62** — At least 62 people died in two days of
   unrest across Papua, Indonesia, 39 of them in Wamena, with about
   11,000 displaced. (The Boston Report)
3. **U.S. jobs fall as Fed meets** — Payrolls fell by 6,000 in November
   and unemployment rose to 4.0%, the Labor Department reported, days
   before the Federal Reserve's rate decision. (The Boston Report)
4. **Gaza force could deploy within 60 days** — Up to 500 troops from
   Morocco, Kosovo and Albania could enter Israeli-held areas of Gaza
   within 60 days, a U.S. general said. (The Boston Report)

## The program

`main.ts` (Node, no dependencies) copies the fixed `entry.png` to the
output directory byte-for-byte and verifies the copy. Fully deterministic:
two runs write identical bytes.
