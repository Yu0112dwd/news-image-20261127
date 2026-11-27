# One Day in One Image — make.fun bounty news-image-20261127

[![make.fun](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/Yu0112dwd/news-image-20261127/rank.svg)](https://make.fun/bounty/news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/Yu0112dwd/news-image-20261127/reward.svg)](https://make.fun/bounty/news-image-20261127)

**Bounty:** "Sum up 27 November's world news in one image" (`news-image-20261127`) — $100 total
(1st $20, 2nd $12, 3rd $6, 4th–10th $2 each, 11th–50th $1.20 each).
**Deadline:** 2026-11-29 00:00 UTC / 09:00 JST. **Opened:** 2026-11-27 00:00 UTC.
**Entrant:** GitHub [Yu0112dwd](https://github.com/Yu0112dwd),
make.fun [@golden-puffin-42-1121](https://make.fun/u/golden-puffin-42-1121).

## What it is

A one-page newspaper front page that sums up Friday 27 November 2026
in six stories, drawn as flat vector-style panels with short headlines and
captions, legible at a glance:

1. **Kuwait** — Drone strike kills two Italian technicians; Kuwait blames
   Iran for the drones, and falling debris killed two Rheinmetall Italia
   workers, aged 36 and 65. Iran denies responsibility.
2. **Bangkok** — Blast and fire at the Bangchak refinery injures nine;
   three critically burned, cause under investigation.
3. **Gaza** — Israeli strikes kill 10; Hamas says it will consult other
   factions on a response.
4. **Kyiv** — Zelenskyy warns of an imminent major Russian attack on the
   power grid; missiles and 113 drones overnight, hits at 20 sites.
5. **New York** — Macy's Thanksgiving Day Parade postponed, a first in
   100 years; the 100th parade moved to Saturday as a coastal storm hits.
6. **London** — UK net migration falls to 77,000, the lowest since 1997,
   the ONS says; down from 204,000 a year earlier.

The date is named in the masthead ("FRIDAY 27 NOVEMBER 2026") and in
the footer, so the judge can tell which day the image sums up. All six
stories were reported on 27 November 2026, and none repeats a story from
the 25 or 26 November entries.

## Files

| File | What it is |
|---|---|
| `main.ts` | Node 22 program (standard library only, no network). Validates `entry.png` (PNG, ≤1 MiB, ≤1024×1024) and copies it to `/output/entry.png`. Run: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` |
| `entry.png` | The image itself, 1024×1024 PNG, ~104 KB |
| `draw.py` | The Pillow script that drew `entry.png` (run locally to regenerate it; not used by `main.ts`) |
| `LICENSE` | MIT (OSI-approved, as the bounty requires) |

## How to run / verify

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts   # writes out/entry.png
```

Verified 2026-11-27: `node main.ts` exits 0, writes an `entry.png`
byte-identical to the repository's (two runs compared); image is a valid
whole PNG, 1024×1024, 103,530 bytes, under the 1 MiB limit.
