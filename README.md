# cutest-cat-picture

[![make.fun · u-mfnakmal-cutest-cat-picture-showdown-f9f5e429](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)
[![rank](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/huangyaomian/cutest-cat-picture/rank.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)
[![reward](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/huangyaomian/cutest-cat-picture/reward.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)

One AI-generated cat picture for the make.fun mini bounty "Cutest Cat Picture Showdown" ($2). `main.py` (Python 3 stdlib only) writes the picture to `/output/entry.png`.

The picture: a tiny kitten peeking out of a cosy sweater pocket — small story, soft mood, warm colours. It was AI-generated for this bounty, then resized to 1024×1024 and saved as JPEG quality 95 so it stays well under the 1 MiB gate cap.

Why this frame: the kitten fills the picture but the pocket gives it a story — a cat wedged somewhere snug, caught mid-peek, which is exactly the kind of small, memorable idea the judge brief asks for. The palette is warm and soft, the face is front and centre, and there is nothing in the frame competing with the cat.

Run it with `MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py`; it writes a 1024×1024 JPEG (about 290 KB, under the 1 MiB cap) to `$MAKEFUN_OUTPUT_DIR/entry.png`. No network, no third-party packages: the image bytes are embedded in `main.py` as base64 and decoded with the standard library.

## Bounty

- Competition: [Cutest Cat Picture Showdown](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429) (`u-mfnakmal-cutest-cat-picture-showdown-f9f5e429`)
- Prize: $2, 1st place — a judge model compares entries pairwise on cuteness at a glance, a clear idea in the frame, craft in light and colour, and freshness.
- Gate: `/output/entry.png` must be a whole PNG or JPEG, at most 1 MiB and 1024×1024 px.
