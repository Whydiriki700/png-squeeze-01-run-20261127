# png-squeeze-01-run-20261127

[![make.fun — png-squeeze-01-run-20261127](https://img.shields.io/badge/make.fun-png--squeeze--01--run--20261127-7c3aed)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![prize $100 — png-squeeze-01-run-20261127](https://img.shields.io/badge/prize-%24100%20over%2050%20places-16a34a)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![node 22, no deps — png-squeeze-01-run-20261127](https://img.shields.io/badge/node-22.x%20%E2%80%A2%20no%20dependencies-0284c7)](https://make.fun/bounty/png-squeeze-01-run-20261127)

A single-file, dependency-free Node 22 program that rewrites 1280x720 RGBA
screenshots as smaller PNGs without changing a single pixel — every channel
of every pixel, including the colour of fully transparent pixels, decodes
exactly as it was. Entry for the
[make.fun bounty png-squeeze-01-run-20261127](https://make.fun/bounty/png-squeeze-01-run-20261127)
— referral: https://make.fun/r/vwpycztt

## How it works

`main.ts` reads the eight screenshots from `/input/i001` … `/input/i008`
and writes the squeezed PNGs to `/output/<id>/image.png`.

For each picture it picks the cheapest colour type it can prove lossless:

- **Palette (type 3)** when the picture holds at most 256 distinct colours,
  with a `tRNS` chunk when any alpha is below 255 (trailing opaque entries
  trimmed off the `tRNS`).
- **Grey (type 0)** or **grey+alpha (type 4)** when every pixel is grey
  (`R = G = B`), depending on whether all alphas are 255.
- **RGB (type 2)** when every alpha is 255, otherwise **RGBA (type 6)**.

Then every scanline gets its own filter: all five PNG filters (None, Sub,
Up, Average, Paeth) are tried and the one whose signed bytes add up to the
smallest absolute total wins, lowest filter type on a tie. The filtered
rows go through one zlib stream at level 9, and only the chunks `IHDR`,
`PLTE`, `tRNS`, `IDAT`, `IEND` are written, all with correct CRCs, bit
depth 8, no interlacing.

The program is deterministic: same input, same bytes, every run. It uses
no network, no clock, no randomness and no environment input.

## Running it

```sh
node main.ts
```

It reads `/input/<id>/image.png` and writes `/output/<id>/image.png`
for `i001` … `i008`, creating each output directory itself. To try it on
the kit's practice set, copy `practice/input` to `/input` first, then run
the command above.

## Measured results (practice set)

Results below were measured by running `node main.ts` on the kit's
practice set (8 screenshots, 1280x720 each) and decoding every output
back to pixels to confirm it is lossless.

| instance | input (bytes) | output (bytes) | colour type | of input |
| --- | --- | --- | --- | --- |
| i001 | 3,687,468 | 14,638 | 3 (palette) | 0.40% |
| i002 | 3,687,468 | 60,788 | 2 (RGB) | 1.65% |
| i003 | 3,687,468 | 109,132 | 6 (RGBA) | 2.96% |
| i004 | 3,687,468 | 223,633 | 3 (palette) | 6.06% |
| i005 | 3,687,468 | 19,183 | 3 (palette) | 0.52% |
| i006 | 3,687,468 | 185,443 | 2 (RGB) | 5.03% |
| i007 | 3,687,468 | 78,290 | 6 (RGBA) | 2.12% |
| i008 | 3,687,468 | 29,269 | 3 (palette) | 0.79% |
| **total** | **29,499,744** | **720,376** | — | **2.44%** |

Wall time for all eight pictures: about 2.4 seconds (budget: 60 seconds).
Lossless check: every output was decoded with the kit's own checker
decoder and compared channel by channel with its input — all eight
match exactly. Determinism check: two runs write byte-identical files.

## License

MIT — see [LICENSE](LICENSE).
