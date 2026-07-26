# Reading: score list

**Page:** `score_list.php?genre=1..8[&taiko_no=T]`
**Captured page:** `score-list-genre1.html` (genre 1, ~172 KB), kept as private reference
**Model:** `Score` at list fidelity — see [Data model](Data-Model)

One page per genre lists **every song in that genre at every level (1–5)**. There is **no
pagination** — the whole genre is on one page. Fetch all 8 genres to cover the catalog.

## What one row looks like

Each chart is an `<a>` linking to its detail page, wrapped with a crown icon and the song name.

```
┌─ one chart entry ─────────────────────────────────────────────┐
│  [crown icon]   Song name                                      │
│   │                │                                           │
│   │                └─▶ .songName span in the same li.contentBox   │
│   └─▶ crown_button_<state>   ← the crown/clear state           │
│                                                                │
│  <a href="score_detail.php?song_no=1002&level=4&genre=1">      │
│         │            │            │           │                │
│      endpoint     song_no       level       genre              │
└───────────────────────────────────────────────────────────────┘
```

## Fields to extract (per row)

| Field | Source | Notes |
|---|---|---|
| `songNo` | `song_no` query param of the detail link | |
| `level` | `level` query param | 1–5; ura (5) is its own row |
| `genre` | `genre` query param | 1–8; may be null if absent |
| `title` | `songName` span, else the anchor text | |
| `detailUrl` | the `<a href>` | `score_detail.php?...` |
| `crownIconUrl` | the crown `<img>` src | the `crown_button_*` image |

## Crown states

The crown image on each row encodes the clear state, as
`crown_button_<state>[_<rank>]_640.png`:

| Marker | Meaning |
|---|---|
| `crown_button_none` | not cleared / not played — the only one with no rank suffix |
| `crown_button_played` | **played but not cleared** (distinct from `none`) |
| `crown_button_silver` | cleared (silver) |
| `crown_button_gold` | full combo (gold) |
| `crown_button_donderfull` | all-perfect (donderful) — **two l's**, see below |

**The top state is spelled `donderfull`.** `crown_button_donderful_8_640.png` is a 404 on the site;
`crown_button_donderfull_8_640.png` is the real file. Nothing else on the site agrees with it — the
detail page classes the same idea `dondaful_combo_cnt` and the profile `donderful_crown_count`, so
every page gets its own spelling and a parser must translate rather than assume. This was verified
the hard way: the parser refused a real genre page for an account that owns donderful crowns, and
one refused row failed the whole genre. The verified account owns none, which is why no captured
page and no fixture had ever contained the image.

The suffix is the **score rank** on that chart, 2–8, with `0` where there is none (`played_0`,
`gold_0` both occur). Cross-checked on one chart: the list served `crown_button_silver_6` and the
same chart's detail page showed `best_score_rank_6`.

> **Design note — do not inherit the bookmarklet's filter.** The bookmarklet kept only rows whose
> crown was present and not `crown_button_none`, i.e. **silver-and-above only**, and only levels
> 4/5. For full browsing we keep **all levels and all states**, including `none` and `played`. Make
> the crown/level filter a configurable option, off by default — not a hard-coded drop.

## The song catalogue — `select_song.php?genre=1..8`

The song picker doubles as a **clean catalogue**: one link per song carrying `song_no` and the title,
no score data attached, directly navigable without going through a picker flow. Genre tabs link
`select_song.php?genre=N` with the same genre numbering as everywhere else.

It agrees with the score list exactly. Genre 1: both give **182 distinct songs**; the picker's 214
anchors and the score list's 214 rows are the same 32 ura entries counted twice — **ura shares the
song's `song_no`** and differs only by `level=5`. Genre 6 holds 620 songs, so genre sizes vary a lot.

Use it to fill the `song` table: it is smaller and simpler to parse than eight score lists, and it
is the natural source when you want titles without scores. **Cache it hard** — the catalogue changes
when Namco adds or retires songs, which is occasional, never several times a day. A weekly TTL is
generous; a daily one is wasteful.

## Fetch shape

- 8 genre pages, fetchable in parallel but **rate-limited** (see [Fetch safety](Fetch-Safety)).
- Merge and de-duplicate across genres.
- The list gives you the set of `(song_no, level)` charts; fetch each
  [score detail](Reading-Score-Detail) only when the incremental decision says it changed.

The top of each genre page also links the three ranking tables for that genre — see
[dan and rankings](Reading-Dan-and-Rankings). What the page shows for a chart you have not played
depends on the ベストスコア表示 setting in [settings](Writing-Settings).

## Screenshots

![Score list page](images/score-list.png)

*One genre page, clipped to the first rows: each song carries one icon per level, and each icon
links to that chart's detail page. The 裏 row is a separate entry.*
