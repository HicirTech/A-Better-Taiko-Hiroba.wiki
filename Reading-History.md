# Reading: history

自分の履歴 — what recently happened on this card. Three tabs, three separate pages, all read-only
and all sharing one layout. This is the closest thing Hiroba has to an activity feed, and it is the
only place that carries **when** something happened.

## The three pages

| Tab | URL | What it lists |
|---|---|---|
| ニュース | `history_mynews.php` | A sentence per event: best-score updates and titles obtained |
| 称号 | `history_gettitle.php` | Every title obtained, newest first, with an approximate date |
| あそんだ曲 | `history_recent_score.php` | The songs played recently, each with its full count block |

None of them carries `_tckt`; nothing here is writable.

## ニュース — `history_mynews.php`

Free-form Japanese sentences naming the player, e.g.

```
<name>が、自己ベスト更新！「<song>」の「おに【裏】」で「968200」点とったドン！
<name>が、称号「<title>」をゲットしたドン！
```

Parseable, but the shape is prose and it names the difficulty in Japanese (`おに` / `おに【裏】`).
Treat it as a **feed for display**, not as a data source — the same facts arrive in a structured
form through the [score pages](Reading-Score-Detail). No timestamps, only ordering.

## 称号 — `history_gettitle.php`

Rows of `2026/07/22頃` + the title name. The `頃` ("around") is Hiroba's own hedge: the date is
approximate. Unlike the played-songs tab this one is **not** truncated — the verified account showed
223 rows, effectively the full history. Useful as the only record of *when* a title was earned, and
as a cross-check that a title is owned before you try to [set it](Writing-Titles-and-Name).

## あそんだ曲 — `history_recent_score.php`

**Captured page:** `history-recent.html` (~27 KB), kept as private reference
**Model:** `RecentPlay` → `Score` at recent fidelity — see [Data model](Data-Model)

The richest of the three, and the most useful page on the whole site for this project: **five** rows,
one per recently played chart. A row carries **exactly** what that chart's `score_detail.php`
carries — verified by reading one chart on both pages, where crown, rank, high score and all nine
counts agreed field for field — **plus** the サポート譜面 slot no other page has.

Per row (`div.scoreUser`):

| What | Marker |
|---|---|
| Song title | `li.songNameTitleScore h2` (its class is `songNameFont<genre>`) |
| Difficulty | `img.levelIcon` → `icon_course02_<level>_640.png`, 1–5 |
| Crown | `img.crownIcon` → `crown_0<N>_640.png` — **its own numbering, see below** |
| Score rank | second `img.crownIcon` → `best_score_rank_<N>_640.png`; absent when never ranked |
| High score | `div.scoreScore` — `851850点` |
| 良 / 可 / 不可 / 連打 / 最大コンボ / 回数 / クリア / フルコンボ / ドンダフル | `div.playDataScore` beside each `img.score_name` → `score_name_<key>_640.png`, keys `good` `ok` `ng` `pound` `combo` `stage` `clear` `full_combo` `dondaful_combo` |
| Play options | five `div.playDataArea.option` cells, commented in the HTML: サポート譜面 / ランダム / あべこべ / ドロン / 速度 |

Read the counts **by their label image**, not by position: the block also holds a spacer cell whose
label is `blank_640.gif`, and the score cell is a `.playDataArea.scoreElement` like the count cells
are.

### The crown numbering is not the detail page's

This page numbers its crowns differently from `score_detail.php`, and the two are **swapped in the
middle**:

| Image | This page | Compare `crown_large_<N>` |
|---|---|---|
| `crown_01_640.png` | no crown | `crown_large_0` — no crown |
| `crown_02_640.png` | **gold** | `crown_large_1` — silver |
| `crown_03_640.png` | **silver** | `crown_large_2` — gold |
| `crown_04_640.png` | donderful | `crown_large_3` — donderful |

Settled two ways: the icons' own art (the `crown_02` fill matches `crown_large_2`'s gold, `crown_03`
matches `crown_large_1`'s silver) and a chart whose score list said `crown_button_silver_6` while
this page showed `crown_03` with `best_score_rank_6`. A parser that reuses the detail numbering here
reports every clear as a full combo and back, silently.

A row exists because the chart was played, so `crown_01` means **played**, the same shape
`crown_large_0` with `stageCnt > 0` has on the detail page.

### Options

The option icons use the same `status_10_*` vocabulary as [score detail](Reading-Score-Detail), plus
a **サポート譜面** (support chart) slot that **only this page exposes** — it is why the model's
`PlayOptions.supportChart` is `boolean | null`: null wherever the source page cannot see it.
`score_detail.php` has no `playDataArea option` cells at all and never mentions サポート; it encodes
options purely as `status_10_*` images. If support-chart use matters, the history page is the only
source.

The cells are not shaped alike. The **サポート譜面 cell always ships an `<img>`**, `blank_640.gif`
when the option was off; ランダム / あべこべ / ドロン hold `&nbsp;` when off and a `status_10_*`
image when on; 速度 always holds one. So read the support cell by position and by "is it blank",
and keep it out of the `status_10_` decoder — what it holds when it is *on* has never been seen.

### What the page does not carry

- **No song number.** Not in an anchor, not in a query string — the string `song_no` does not
  appear on the page at all. The row names its chart by title and level only, so turning one into
  a `Score` needs the song resolved from somewhere that has numbers (the score lists). This is the
  one thing the detail page has that a row does not.

  **And the title is not a key.** A full read of all eight genres found **10 titles carried by more
  than one song number** — エンジェル ドリーム is 153, 433 *and* 1265; ファミレスウォーズ is 137 and
  1259; likewise Fly away, ボクハシンセ, Phoenix, 濃紅 and others. Level does not separate them
  either, since a re-release usually carries the same difficulties. So resolving a recent row by
  title alone is ambiguous for those songs, and a resolver must either narrow by another signal or
  decline to guess. The score lists carry the same play anyway; the recent page is a shortcut, not
  the only road.

  **The genre suffix is that other signal, and it rescues one title in ten.** Only エンジェル
  ドリーム separates: 153 is in both アニメ and ゲームミュージック while 433 and 1265 are both
  ナムコオリジナル, so a suffix of `anime` or `game` resolves it and `namco` still does not. The
  other nine collisions are namco against namco. The reason is visible in the numbers — every
  second entry sits in 1257–1266, one batch of re-releases landing in the original's own genre, so
  the suffix has nothing to divide. Narrowing must not manufacture certainty either: a hint that
  leaves no candidate means the hint was wrong, so the title stays ambiguous with its full list
  rather than resolving to whatever is left.
- **No timestamp.** Recency is the row order, newest first, and nothing more.
- **No genre number, but the font class names one.** The only genre signal is the suffix on the
  title's font class (`songNameFontnamco`, `songNameFontjpop`). Those are the same eight names the
  score list's tabs use, so the [genre table](Reading-Score-List) turns a suffix into a number —
  `jpop` is 1, `namco` is 6. Reading all eight genre pages found exactly one font class on each,
  which is what makes the table safe to read in this direction too. A suffix outside the eight is
  *no genre*, not a parse failure: Namco can add one before this table hears about it.

An ura chart's level icon already says **5** — the ura badge (`li.songNameTable` with
`icon_ura_640.png`) beside the title is decoration, not the difficulty.

So it *is* per chart, not per song — the difficulty is right there in the level icon. Fewer than
five rows is a quiet account, not a broken page.

### It paginates — five rows is the page, not the history

`history_recent_score.php?page=2` returns **five more rows**, a different five, in the same markup;
page 2 links on to `page=3`. Verified 2026-08-09. An earlier version of this page called five rows
"the whole page" and treated the feed as a fixed window; it is not one. How far back the paging goes
was not measured — walking it costs a request per page, and nobody has had a reason to yet.

`rel="next"` is present on both pages read; `rel="prev"` was **absent** on page 2, so do not rely on
it to detect where you are. The page number is the only reliable cursor.

## For this project

- `history_recent_score.php` is a **complete five-chart delta in one request**: crown, rank, score,
  every count and the play options. For a user who played a handful of charts since the last sync,
  one page replaces eight genre lists and several detail pages. Where the last five plays are not
  enough, page back — each further page is another five at the same fidelity, and a sync that has
  been away a while can walk pages until it meets something it already knows, instead of falling
  back to the genre lists.
- The delta is only usable once the titles resolve to song numbers, so a sync that leans on this
  page needs the catalogue in hand first.
- They are also the only source for "obtained at" dates, which the score pages do not carry.
- Everything here reflects Hiroba's last [refresh](Refreshing-Data), not the arcade's live state.

Open questions about this page are collected in [To be verified](To-Be-Verified).

## Screenshot

![Recent play history](images/history.png)

*`history_recent_score.php`. Each row is a full chart record — difficulty icon, crown, rank, score,
every count, and the play options including the support-chart slot that no other page exposes.*
