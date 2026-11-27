[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/Rahul7039/png-squeeze-01/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/Rahul7039/png-squeeze-01/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

Entry for [make.fun's "Squeeze screenshots into the smallest PNG, 27 November 2026" bounty](https://make.fun/bounty/png-squeeze-01-run-20261127) — $100 in USDC. Play more bounties on [make.fun](https://make.fun/?ref=ggys4frk).

# png-squeeze-01-run-20261127 — entry

Single-file program (`main.ts`, plain JavaScript in a `.ts` file, Node 22 type-stripping)
that re-encodes 8 stored 1280×720 RGBA screenshots as the smallest lossless PNGs it
can, inside one 60 s wall for the whole set, deterministically (identical bytes on
every run).

## How it works

1. **Colour-type reduction.** Each image is analysed once (opaque? grey? ≤ 256
   colours?). It is then tried as a palette PNG (type 3, transparent entries first
   so `tRNS` stays short; entries ordered by count, and by luminance as a second
   candidate), as grey / grey+alpha (types 0/4) when every pixel is grey, as RGB
   (type 2) when opaque, and as RGBA (type 6) otherwise — with a `tRNS` key
   instead of an alpha channel when the image has a single fully-transparent value.
2. **Per-row filter choice.** Every form is tried with fixed filters 0–4, the
   minimum-sum heuristic, the fewest-distinct-byte-pairs heuristic, and — for grey
   data, where it earns its keep (practice i004: ~4% over the pairs heuristic) —
   brute force (each row's five filters weighed by a level-4 zlib run over the
   preceding 32 KiB, smallest kept). Brute force is skipped for RGB/RGBA and for
   palette forms, where it never won on the practice set, to keep the run well
   inside the 60 s wall.
3. **Screening + re-weighing.** Every (form, filter) candidate is weighed by one
   zlib run at level 6 / memLevel 8 (the scale's screen). The best three are
   re-weighed at level 9 (memLevel 8, default and filtered strategies) and the
   smallest total PNG wins; the level-6 screen stream itself stays a candidate,
   since it sometimes wins.
4. **Safety.** Any failure for an instance falls back to fixed-Paeth RGBA at zlib
   level 9 (the house baseline pack), so an instance is never left unanswered by
   an internal error. Outputs hold only IHDR / PLTE / tRNS / IDAT / IEND chunks,
   bit depth 8, non-interlaced, one zlib stream. No wall-clock, random or date
   dependence anywhere.

## What was measured (practice set, 1 CPU)

- Fixed-Paeth baseline (house): **420,399**.
- This entry, `grade-local --driver process`: **705,484**
  (i001 718.4, i002 705.5, i003 675.1, i004 696.3, i005 742.3, i006 690.7,
  i007 701.4, i008 714.2). All 8 answered; L1 regrade reproduced byte for byte.
  One run ≈ 15 s CPU (≈ 29 s wall on the throttled dev VM; the scored container
  has a dedicated CPU).
- A pure-JS custom DEFLATE encoder was built and measured two ways and did NOT
  ship: a lazy-match encoder with per-block Huffman tables (mixed ±2% vs zlib
  level 9, slower), and a zopfli-style optimal-parse encoder (dynamic-programming
  parse; +3–5% on some practice instances but catastrophic on others and
  diverging across passes, and 2–3× too slow for the wall). The bottleneck is a
  length-limited Huffman builder: the zlib-style overflow fix produces
  over-subscribed (Kraft > 1) code lengths for skewed distributions, and a
  cap-and-repair variant produces incomplete codes that inflate rejects. zlib's
  level-9 stream is the shipped compressor.

## Files

- `main.ts` — the whole program. PNG codec and the form/filter screen are adapted
  from the kit's own published files (`program/scorer/checker/png.mjs`,
  `program/generator/subject/scale.mjs`, MIT).
- No other files are needed at run time: `node /bot/main.ts` reads
  `MAKEFUN_INPUT_DIR` (default `/input`) and writes `MAKEFUN_OUTPUT_DIR`
  (default `/output`).
