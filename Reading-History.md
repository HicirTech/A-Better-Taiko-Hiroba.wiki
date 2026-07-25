# Reading: history

自分の履歴 — what recently happened on this card. Three tabs, three separate pages, all read-only
and all sharing one layout. This is the closest thing Hiroba has to an activity feed, and it is the
only place that carries **when** something happened.

## The three pages (Verified 2026-07-25)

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
approximate. Useful as the only record of *when* a title was earned, and as a cross-check that a
title is owned before you try to [set it](Writing-Titles-and-Name).

## あそんだ曲 — `history_recent_score.php`

The richest of the three: recently played songs, each with the song name and a block of counts in
the same order as the score-detail table (best score, 良 / 可 / 不可, 連打, combo, play / clear /
full-combo / donderful counts). It is a per-song summary, **not** per chart-difficulty — a song
appears once regardless of which difficulty was played.

Use it to answer "what changed lately" cheaply: one page instead of eight genre lists. It does not
replace the score list — it only covers what was played recently, and it does not say which
difficulty the numbers belong to.

**To confirm:** how far back "recently" reaches, and whether the count block is per song or per the
last-played chart of that song.

## For this project

- The history pages are a **cheap change signal**. A sync could read `history_recent_score.php`
  first and only walk the genres whose songs appear there.
- They are also the only source for "obtained at" dates, which the score pages do not carry.
- Everything here reflects Hiroba's last [refresh](Refreshing-Data), not the arcade's live state.
