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

| Field | Primary marker | Meaning |
|---|---|---|
| `crownStatus` | `crown_large_<N>_640` | 0 none · 1 silver · 2 gold · 3 donderful |
| `bestScoreRank` | `best_score_rank_<N>_640` | rank image number |
| `highScore` | class + `<span>` number | high score |
| `goodCnt` | class + `<span>` | 良 (good) hits |
| `okCnt` | class + `<span>` | 可 (ok) hits — match 可 but exclude 不可 |
| `ngCnt` | class + `<span>` | 不可 (miss) |
| `poundCnt` | class + `<span>` | 連打 (drumroll) hits |
| `comboCnt` | class + `<span>` | max combo |
| `stageCnt` | number, else derive | times played |
| `clearCnt` | number, else derive from crown | ≥1 if crown ≥ silver |
| `fullComboCnt` | number, else derive | ≥1 if crown ≥ gold |
| `dondafulComboCnt` | number, else derive | ≥1 if crown = donderful |

**Two-level extraction strategy** (mirrors the bookmarklet / `parser.py`): first try the structured
`class + <span>number` regex; if that misses, fall back to finding the number next to a visible
label, where labels accept CN/JP spellings (high score = `スコア/ハイスコア/得点`; ok = `可`, and
must exclude `不可`). For the four `*Cnt` stage fields, if the number is absent, **derive from the
crown**: crown ≥ silver ⇒ `clearCnt ≥ 1`, gold ⇒ `fullComboCnt ≥ 1`, donderful ⇒
`dondafulComboCnt ≥ 1`.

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

## Known parsing gaps (from the bookmarklet, still open)

- `highscore_datetime` / `update_datetime` — not parsed (were null).
- `tone_flg` — not parsed (empty array).
- Dan is only captured as `danText`; no structured `dan_grade` / `dan_level`.

## Screenshots

![Score detail page](images/score-detail.png)

*A played chart: the crown and rank images, the high score, the good count, the max combo, and the
`status_10_a3` icon that decodes to 2× speed.*
