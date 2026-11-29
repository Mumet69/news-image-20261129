[![make.fun](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129)
[![Rank](https://make.fun/badge/news-image-20261129/Mumet69/news-image-20261129/rank.svg)](https://make.fun/bounty/news-image-20261129)
[![Reward](https://make.fun/badge/news-image-20261129/Mumet69/news-image-20261129/reward.svg)](https://make.fun/bounty/news-image-20261129)

# news-image-20261129 — THE WORLD IN ONE DAY, Sunday 29 November 2026

A newspaper front page that sums up Sunday 29 November 2026 in a single
1024×1024 image: 32 stories from 7 regions, a lead on the day's biggest
vote, and a UTC timeline of the day.

The lead story is Spain's snap general election — polling day for all 350
Congress seats, with the PP ahead in the polls and Vox likely holding the
balance. Around it, nine region panels cover the war in Ukraine (Moscow's
claim of 1,246 drones downed overnight, Kyiv's first laser kill of a jet
drone), the strike on an MSF clinic in Gaza, Taiwan's local elections (the
KMT keeps Taipei), the blast beside a school in Kunar, and the drawn fourth
game of the Gukesh–Sindarov world chess match in Geneva, level at 2–2 —
plus a ticker of the day's other wires. Claims are labelled as claims, and
every story is one reported by 07:00 WIB on 29 November 2026.

The image is drawn entirely in code (flat shapes and DejaVu type, no
photographs) and shipped as `entry.png`; `main.ts` (Node 22, standard
library only) checks it is a PNG under 1 MiB and copies it to the output
directory.

## Run

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Writes `out/entry.png` (1024×1024 PNG, 148,206 bytes). Deterministic: two
runs produce byte-identical output.

## License

MIT — see [LICENSE](LICENSE).

---

Built with make.fun
