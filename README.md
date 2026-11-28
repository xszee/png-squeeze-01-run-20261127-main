# png-squeeze-01 — lossless PNG squeezer

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/xszee/png-squeeze-01-run-20261127-main/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/xszee/png-squeeze-01-run-20261127-main/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

A lossless PNG compressor for the make.fun `png-squeeze-01-run-20261127`
bounty. `main.ts` (Node 22, no dependencies) reads eight 1280x720 RGBA
screenshots from `$MAKEFUN_INPUT_DIR/<id>/image.png` and writes the
smallest lossless PNG it can for each to `$MAKEFUN_OUTPUT_DIR/<id>/image.png`.

## How it works

- **PNG codec of its own**: decodes the stored input PNG (CRC-32, inflate,
  unfilter) and writes only IHDR / PLTE / tRNS / IDAT / IEND, bit depth 8.
- **Forms**: palette (type 3) when the image has at most 256 colours, tried
  in three palette orders (by count, by luminance, by Morton/Z-order over
  RGB, transparent entries first); grey (type 0), grey+alpha (type 4),
  RGB (type 2) or RGBA (type 6) otherwise, with a single transparent key
  via tRNS when the image has one.
- **Filters**: fixed 0/1/2/4, minimum-sum, and brute-force per row (each
  filter trial-compressed by zlib after the preceding 32 KiB); every
  (form, filter) candidate is screened with zlib level 6.
- **Custom optimal-parsing DEFLATE** (the deciding part): hash-chain LZ77
  (3-byte hash, scan-end candidate rejection so deep chains stay cheap),
  shortest-path parse with a bit-cost model from length-limited Huffman
  lengths (heap Huffman + clamp-and-repair to 15 bits, frequencies
  Laplace-smoothed so unseen symbols are not free), dynamic / fixed /
  stored block choice per block, and block splitting chosen by an entropy
  estimate. **Round 2 adds a zopfli-style iteration**: after the first
  optimal parse, the Huffman lengths are re-estimated from that parse's
  tokens and the parse runs once more (second pass, candidate cap 64),
  keeping whichever parse emits fewer bits per block. Every image is also
  compressed with Node zlib level 9 (and Z_FILTERED) and the smallest
  stream wins; each custom stream is round-trip validated before use.
- **Deterministic**: fixed work counts only — no clock, no randomness, no
  environment-dependent variation. Two runs on the practice set are
  byte-identical.

## Practice-set result

Score **718,205** on the practice set (mean 718.2 / 1000 per instance),
all 8 instances exact, runtime ~44 s wall / ~44 s user on this VM
(round 1 was 712,490):

| instance | theme | bytes | points |
|----------|-------|-------|--------|
| i001 | flat | 12,434 | 721.4 |
| i002 | rich | 51,195 | 713.5 |
| i003 | alpha | 101,026 | 709.1 |
| i004 | grey | 100,524 | 727.0 |
| i005 | flat | 16,552 | 742.3 |
| i006 | rich | 172,134 | 714.0 |
| i007 | alpha | 60,858 | 702.2 |
| i008 | grey | 24,815 | 716.2 |

## Run it

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```
