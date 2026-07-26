# Reading: score detail

**Page:** `score_detail.php?song_no=S&level=L[&genre=G][&taiko_no=T]`
**Captured pages:** `score-detail-played.html` (song 1178, level 4) and
`score-detail-not-played.html` (song 1515, level 4), kept as private reference
**Model:** `Score` at detail fidelity — see [Data model](Data-Model)

One chart's full record: high score, rank, crown, note counts, and the play options that were on.

## The anchor example

The played fixture is **song 1178 (oni)**. Read from it:

- `crown_large_2_640` → crown status **2** (gold)
- `best_score_rank_6_640` → best rank **6**
- `status_10_a3_640` → option **a3 = 2× speed**

Any parser must reproduce exactly these three values from that fixture.

## Field map

```
score_detail.php
├─ crown_large_<N>_640            → crownStatus   (0 none / 1 silver / 2 gold / 3 donderful)
├─ best_score_rank_<N>_640        → bestScoreRank
├─ status_10_<code>_640  (×many)  → optionFlg     (decoded below)
└─ class + <span>number  blocks   → highScore, goodCnt, okCnt, ngCnt, poundCnt, comboCnt
                                     stageCnt, clearCnt, fullComboCnt, dondafulComboCnt
```

## Fields

Every count sits in a **named block**: `div.<class>` holding an `<img>` label and a `<span>` with
the number as `933,050点` or `3回`. No heuristics and no derivation are needed — the old
bookmarklet's label-text fallbacks and crown-based derivations came from not knowing these classes.

| Field | Marker | Meaning |
|---|---|---|
| crown | `crown_large_<N>_640` image | 0 none · 1 silver · 2 gold · 3 donderful |
| rank | `best_score_rank_<N>_640` image | rank image number 2–8; absent when never ranked |
| high score | `.high_score span` | `<number>点` |
| 良 | `.good_cnt span` | good hits |
| 可 | `.ok_cnt span` | ok hits — its own class, so 不可 can never bleed in |
| 不可 | `.ng_cnt span` | misses |
| 連打 | `.pound_cnt span` | drumroll hits |
| max combo | `.combo_cnt span` | |
| plays | `.stage_cnt span` | |
| clears | `.clear_cnt span` | |
| full combos | `.full_combo_cnt span` | |
| donderful combos | `.dondaful_combo_cnt span` | the site's own spelling: **dondaful** |

The song title is `h2.songNameFont<genre>`. Play options are `status_10_<code>_640` images inside
`.optionImage`, padded with `blank_640.gif` in the unused slots.

## Option flags

Play options come from the set of `status_10_<code>_640` images. The code table below is the
contract the decoder implements.

| Option | Codes | Result |
|---|---|---|
| Speed | `a10`=1, `a11`=1.1 … `a19`=1.9, `a3`=2, `a25`=2.5, `a4`=3, `a35`=3.5, `a5`=4 | `speed` multiplier |
| Doron (hidden) | `a1` present | `doron` 0/1 |
| Abekobe (inverted) | `a2` present | `abekobe` 0/1 |
| Random | `a6` → `"10"` (kimagure), `a7` → `"01"` (detarame), else `"00"` | `random` |

Decoded into `PlayOptions { speed, doron, abekobe, random, supportChart }` — `supportChart` is
null here, because this page never shows サポート譜面; only the
[recent-plays page](Reading-History) exposes it. (The old bookmarklet's raw array order was
`[speed, doron, abekobe, random]`.)

## Not-played / login detection

- **Not played:** the not-played fixture (song 1515) shows "未プレイまたは同期中" (not played or
  syncing). Detect this as a **typed outcome**, not a thrown error — a caller needs to branch on it.
- **Logged out:** a detail request while logged out returns the login page. Detect with
  `looksLikeLoginPage` (compare content markers like `songNameTitleScore` / `mydon_area` /
  `total_score` against login markers like `login.php` / バンダイナムコID / パスワード).

## Not yet parsed

The parser reads crown, rank, high score, all counts and the play options. Two fields on the page
are deliberately left for when something needs them:

- **When the score was set** — the page has no visible datetime on a played chart; the only dated
  feed on the site is the titles-obtained tab (see [Reading: history](Reading-History)).
- **Tone (音色)** — the selected drum tone is not read; nothing consumes it yet.

Dan is no longer a gap: it is read structurally from the [dan board](Reading-Dan-and-Rankings), not
from this page.

## Screenshots

![Score detail page](images/score-detail.png)

*A played chart: the crown and rank images, the high score, the good count, the max combo, and the
`status_10_a3` icon that decodes to 2× speed.*
