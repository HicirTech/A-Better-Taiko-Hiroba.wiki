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

The richest of the three, and the most useful page on the whole site for this project: **five** rows,
one per recently played chart, each carrying almost everything `score_detail.php` would give you.

Per row (`div.scoreUser`):

| What | Marker |
|---|---|
| Song title | `h2.songNameFont<genre>` |
| Difficulty | `img.levelIcon` → `icon_course02_<level>_640.png` |
| Crown | `img.crownIcon` → `crown_0<N>_640.png` |
| Score rank | second `img.crownIcon` → `best_score_rank_<N>_640.png` |
| Score | `div.scoreScore` |
| 良 / 可 / 不可 / 連打 / 最大コンボ | `div.playDataScore` under each `score_name_*` image |
| Play options | five `div.playDataArea.option` cells, commented in the HTML: サポート譜面 / ランダム / あべこべ / ドロン / 速度, the last as `status_10_<code>_640.png` |

Note the option icons use the same `status_10_*` vocabulary as
[score detail](Reading-Score-Detail), plus a **サポート譜面** (support chart) slot that **only this
page exposes** — it is why the model's `PlayOptions.supportChart` is `boolean | null`: null
wherever the source page cannot see it. `score_detail.php` has no `playDataArea option` cells at
all and never mentions サポート; it encodes options purely as `status_10_*` images. If support-chart
use matters, the history page is the only source.

So it *is* per chart, not per song — the difficulty is right there in the level icon. Five rows is
the whole page; it is a window on the most recent plays, not a history.

## For this project

- `history_recent_score.php` is a **complete five-chart delta in one request**: crown, rank, score,
  every count and the play options. For a user who played a handful of charts since the last sync,
  one page replaces eight genre lists and several detail pages. Where the last five plays are not
  enough, it still tells you exactly which charts to go look at.
- They are also the only source for "obtained at" dates, which the score pages do not carry.
- Everything here reflects Hiroba's last [refresh](Refreshing-Data), not the arcade's live state.

Open questions about this page are collected in [To be verified](To-Be-Verified).

## Screenshot

![Recent play history](images/history.png)

*`history_recent_score.php`. Each row is a full chart record — difficulty icon, crown, rank, score,
every count, and the play options including the support-chart slot that no other page exposes.*
