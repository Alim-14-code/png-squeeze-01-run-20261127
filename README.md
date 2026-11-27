# PNG Squeeze

[![competition](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/Alim-14-code/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/Alim-14-code/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

Squeeze screenshots into the smallest PNG, losslessly — an entry for make.fun's
png-squeeze-01-run-20261127 bounty ($100, top 50 paid). One program answers all
8 instances of a set: each is a 1280×720 RGBA screenshot stored as an unfiltered
PNG, and the program rewrites it as a PNG in as few bytes as it can, with every
pixel's RGBA decoded exactly — including fully transparent pixels' colours.

## How it works

`main.ts` (Node 22, standard library only — `node:fs`, `node:path`, `node:zlib`)
does its own PNG decode, then per image:

- **Colour form** — palette (colour type 3, transparent entries first so `tRNS`
  stays short) when the image holds at most 256 unique RGBA colours; grey
  (type 0) or grey+alpha (type 4) when every pixel is grey; RGB (type 2) when
  every pixel is opaque; a `tRNS` key instead of an alpha channel when exactly
  one fully transparent value exists; RGBA (type 6) otherwise.
- **Filter search** — per form it screens fixed filters 0–4, minimum-sum,
  fewest-distinct-pairs, and per-row deflate-trial "brute" (each row's five
  filters tried by zlib after the 32 KiB written before it) with zlib level 6.
- **Final encode** — the two smallest screened candidates are re-encoded at
  zlib level 9 under the default, filtered and RLE strategies; the smallest
  bytes win. Output chunks are only IHDR, PLTE, tRNS, IDAT, IEND, with correct
  CRCs and one zlib stream.

The encoder is written from the PNG spec for this entry (it does not copy the
kit's encoder); the decoder it reads inputs with is its own too. Deterministic:
no clock, no randomness, no environment-dependent choices — two runs write
identical bytes.

## Run it locally

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=path/to/practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

On the kit's practice set it scores **703,457** (all 8 instances answered,
exact) against the house baseline's 420,399, in ~17 s of CPU for the whole set
(wall budget is 60 s).

## Layout

- `main.ts` — the whole program: decode, colour-form choice, filter search,
  zlib screening, PNG writer.
- `LICENSE` — MIT.
