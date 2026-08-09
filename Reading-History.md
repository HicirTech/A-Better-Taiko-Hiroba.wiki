# Reading: history

自分の履歴 — what recently happened on this card. Three tabs, three separate pages, all read-only
and all sharing one layout. This is the closest thing Hiroba has to an activity feed, and the
titles tab is the only one of the three that carries **when** something happened.

An earlier version of this page called it the only dated thing on the whole site. It is not:
`dan_detail.php` carries `p.head_update_day` — `スコア更新日時：<YYYY/MM/DD hh:mm:ss>`, to the
second, for the best attempt on that dan, and `----/--/-- --:--:--` where there is none (see
[dan and rankings](Reading-Dan-and-Rankings)). What is still true is narrower and is what matters
here: **no score page carries a date**, so for scores the row order of these feeds is all there is.

## The three pages

| Tab | URL | Captured as | What it lists |
|---|---|---|---|
| ニュース | `history_mynews.php` | `history-mynews.html` | Ten events — eight best-score updates and two titles obtained in the capture. Ordering: see the note at the foot of this page |
| 称号 | `history_gettitle.php` | `history-gettitle.html` | Titles obtained, newest date first, each date approximate. Not quite every title owned — see below |
| あそんだ曲 | `history_recent_score.php` | `history-recent.html`, `history-recent-2026-08-08.html`, `history-recent-page2.html` | Recently played charts, five to a page, each with its full count block |

**None of them carries `_tckt`** — verified by grep on all **fourteen** captures of these three tabs
(*recounted 2026-08-09*; it was five before the recent feed was walked); nothing here is writable.
All three share the same `#tabMenu` with the other two tabs as links, so the tab you are on is the
`<li class="tab trio">` that holds text rather than an `<a>`.

## ニュース — `history_mynews.php`

Ten `li.newslist.clearfix` rows inside `div#news.mainArea > ul.newsThumbList`. Each holds the
player's mydon image and one `span.newsli.text` wrapping a single `<a>` whose text is a free-form
Japanese sentence. Two templates, eight best-score rows and two title rows in the capture:

```
<name>が、自己ベスト更新！「<song>」の「<difficulty>」で「<score>」点とったドン！
<name>が、称号「<title>」をゲットしたドン！
```

**The row is more than prose — the anchor is structured.** A best-score row links to

```
score_detail.php?song_no=<S>&level=<L>&taiko_no=<T>&other=1&mode=0
```

so the song number and level are on the page in machine-readable form; only the score has to come
out of the sentence. A title row links to `mypage_top.php` and carries nothing but the title name
between its brackets. Distinguishing the two kinds by the link target is safer than by the wording.

The difficulty word and the `level` parameter agree on the rows seen: `おに` with `level=4`,
`おに【裏】` with `level=5`. Those are the only two difficulty words in the capture — an account
that plays lower difficulties would show more, and nothing here says what they read as. Prefer the
`level` parameter, which needs no table.

**No timestamps.** No date string of any form appears on the page; recency is row order and nothing
more.

**It paginates.** The page ends with `ul#pager` holding
`<a href="history_mynews.php?page=2" rel="next">もっと見る</a>`, plus a `div#loading` spinner —
so the site itself expects the list to continue. Only page 1 has been captured; how far back it goes
and whether `rel="prev"` ever appears are unmeasured.

Earlier versions of this page called this tab a **feed for display, not a data source**, and treated
it as unstructured. That was written before the page was captured and it undersold it: with
`song_no` and `level` in the href it is a usable "what changed" cursor. It is still the weaker of
the two deltas, because the score is embedded in prose and only ten events fit on a page, and the
same facts arrive fully structured through the [score pages](Reading-Score-Detail).

## 称号 — `history_gettitle.php`

`div#get_title.mainArea > ul.titleThumbList`, one `<li>` per obtained title, each holding exactly
two divs:

```html
<div class="get_date">2026/08/02頃</div>
<div class="get_name">RAGING FIRE</div>
```

The `頃` ("around") is Hiroba's own hedge: the date is approximate. Every one of the dates in the
capture carries it — there is no un-hedged variant to handle. The format is `YYYY/MM/DD頃`.

**Not paginated.** Unlike the other two tabs the page has **no `#pager` and no `rel="next"`**, and
the capture runs from `2022/01/14頃` to `2026/08/04頃`, newest first, in strictly non-increasing
date order. The captured account shows **229 rows**. An earlier version of this page said 223; that
was a different read at a different time, and the number is per account and grows, so treat it as a
magnitude rather than a constant.

**But it is not every title the account owns, and an earlier version of this page said it was.**
Matched name for name against the same account's `reward_title.php` capture, which marks **233**
titles owned: every name in the log is an owned title, the 13 names the log repeats are repeated
exactly as often on the reward page, and **four owned titles have no row here at all** —
ドンだーデビュー！ (the starter title), 歌姫, ねぎ好き and みつあみ好き, the last two tied to the
初音ミク and IA きぐるみ. So the log runs back to 2022/01/14 and no further, and whether those four
predate it or are simply granted without a log entry is not settled by anything on disk. A second
account with a shorter history would separate the two.

**A title name is not a key, and neither is name + date.** The 229 rows carry only **210 distinct
names**, and **11 rows duplicate another row's name *and* date exactly** — ダジャレdeオシャレ
appears four times (twice on 2026/06/16頃, twice on 2026/02/14頃),
UMAのﾌｫｰｽﾄﾚｰﾆ千ｸﾞ 【BPM180編】 four times, all on 2026/04/01頃. Why the site logs a title more than
once is not known — the row carries nothing else to tell them apart. So this is a log of obtaining
*events*, not a set of owned titles, and de-duplicating by name silently discards rows. If you want
the set of titles owned, read the [title catalogue](Reading-Rewards); use this page for dates.

Its real value is that it is the only record of *when* a title was earned. It is a **one-way**
cross-check before you [set a title](Writing-Titles-and-Name): a row here means the title is owned,
but the four unlogged titles above mean the reverse does not follow — no row is not "not owned".
For that direction read the [title catalogue](Reading-Rewards) or the edit page's own
`<select id="newTitle">`.

## あそんだ曲 — `history_recent_score.php`

**Model:** `RecentPlay` → `Score` at recent fidelity — see [Data model](Data-Model)

The richest of the three, and the most useful page on the whole site for this project: **five** rows
to a page, one per recently played chart, and it pages back — see below. A row carries every field
of the **record** that chart's `score_detail.php` carries — verified by reading song 1370 level 4 on
both pages, where crown, rank, high score and all nine counts agreed field for field — **plus** the
サポート譜面 slot no other page has. It does not carry the detail page's other blocks: no
区間毎詳細成績 sections, no `div.ranking`, and no song number.

Per row (`div.scoreUser`):

| What | Marker |
|---|---|
| Song title | `li.songNameTitleScore h2` (its class is `songNameFont<genre>`) |
| Genre | *also* `div.contentBox.songLisrArea<genre>`, the div that wraps the title block inside the row — see below |
| Difficulty | `img.levelIcon` → `icon_course02_<level>_640.png` — only `4` and `5` occur in the fifteen rows here. The family reaches lower: *recounted 2026-08-09*, **the whole 1–5 family is now on disk**, all of the lower three on `rank_detail.php`: `_1` on five captures, `_2` on four (e.g. `rank-detail-1519-lvl2-pref47.html`), `_3` on one (`rank-detail-1521-lvl3-pref47.html`). This line used to say `_2` and `_3` were unobserved anywhere |
| Crown | `img.crownIcon` → `crown_0<N>_640.png` — **its own numbering, see below** |
| Score rank | second `img.crownIcon` → `best_score_rank_<N>_640.png`. Every one of the 15 captured rows carries it; whether it is absent on a played-but-unranked chart is **unobserved here**, the same gap [score detail](Reading-Score-Detail) records |
| High score | `div.scoreScore` — `950180点`, no thousands separator |
| 良 / 最大コンボ / 可 / 連打 / 不可 / 回数 / クリア / フルコンボ / ドンダフル | `div.playDataScore` beside each `img.score_name` → `score_name_<key>_640.png`, keys `good` `combo` `ok` `pound` `ng` `stage` `clear` `full_combo` `dondaful_combo` |
| Play options | five `div.playDataArea.option` cells, commented in the HTML: サポート譜面 / ランダム / あべこべ / ドロン / 速度 |

Read the counts **by their label image**, not by position. Three reasons, all visible in the markup:

- The document order is **良, 最大コンボ, 可, 連打, 不可**, then the last four — not the order the
  detail page uses and not an order anyone would guess.
- Between 不可 and 回数 sits a **spacer cell** whose label is `blank_640.gif` and which has no
  `.playDataScore` at all.
- The score cell is itself a `.playDataArea.scoreElement`, exactly like the count cells.

**Trim every value.** The padding is inconsistent *within one row*: the first five counts are tight
(`<div class="playDataScore">565回</div>`) while the last four are wrapped across lines with tab
indentation (`<div class="playDataScore">\n\t\t\t\t\t11回\n\t\t\t\t</div>`). Both forms are in every
captured row. A parser that trims nothing gets the first five right and the last four wrong.

There is also a **sixth `div.modeArea`** sitting after the five option cells in the same strip. It
is empty in all fifteen captured rows. Anything that takes "the option cells" as "every div in this
strip" picks it up as a sixth option.

### The crown numbering is not the detail page's

This page numbers its crowns differently from `score_detail.php`, and the two are **swapped in the
middle**:

| Image | This page | Compare `crown_large_<N>` | Footing |
|---|---|---|---|
| `crown_01_640.png` | no crown — **played, not cleared** | `crown_large_0` — no crown | **observed 2026-08-09**, twice, both with a clear count of zero |
| `crown_02_640.png` | **gold** | `crown_large_1` — silver | verified against captured pages |
| `crown_03_640.png` | **silver** | `crown_large_2` — gold | verified against captured pages |
| `crown_04_640.png` | donderful | `crown_large_3` — donderful | **never observed** — icon art only |

The two middle rows are settled by cross-checking real charts across pages. The recent-plays capture
is from 2026-08-09 and the genre lists from 2026-08-08/09, a couple of hours apart at most — close
enough that a chart is unlikely to have changed between the two reads:

| Chart | This page | Score list |
|---|---|---|
| song 1061, level 5 | `crown_02` + `best_score_rank_6` | `crown_button_gold_6` |
| song 1433, level 4 | `crown_02` + `best_score_rank_7` | `crown_button_gold_7` |
| song 1458, level 4 | `crown_02` + `best_score_rank_6` | `crown_button_gold_6` |
| song 405, level 5 | `crown_02` + `best_score_rank_7` | `crown_button_gold_7` |
| song 938, level 5 | `crown_03` + `best_score_rank_6` | `crown_button_silver_6` |

There is a sixth, better one, because it spans **three** viewports on one chart inside about a
quarter of an hour — **song 1370 (Extreme End), level 4**:

| Where | What it shows |
|---|---|
| `history-recent-2026-08-08.html` | `crown_03` + `best_score_rank_5` + `818270点` |
| `score-detail-1370-lvl4.html` | `crown_large_1` + `best_score_rank_5` + `818270点` |
| genre-6 score list | `crown_button_silver_5` |

One chart, three numbering schemes, one clear state. And a seventh check falls out of two captures
of *this* page taken weeks apart: song 1061 level 5 reads `crown_03` at `929400点` in July and
`crown_02` at `950180点` in August — the same chart upgrading silver → gold, in the direction the
table says.

**`crown_01` is now served; `crown_04` still is not.** *Found 2026-08-09 by re-deriving over the
widened corpus* — the recent feed was walked to page 30 that day and nobody recounted the crowns
afterwards. Two of the 60 captured rows carry `crown_01_640.png`, both at position 1 of their page:

| Page | Song | Level | Rank | Score | 演奏回数 | クリア |
|---|---|---|---|---|---|---|
| `history-recent-page6.html` | RAGING FIRE | 5 (ura) | `best_score_rank_3` | 695310点 | 5回 | **0回** |
| `history-recent-page30.html` | Player's High | 4 | `best_score_rank_4` | 705840点 | 1回 | **0回** |

Both were played and neither was cleared, so **`crown_01` = played-but-not-cleared is measured, not
inferred by elimination** — and the row still carries a `best_score_rank`, which matches the score
list's `crown_button_played_<2..5>`. The distribution over all 60 rows is `crown_03` 40, `crown_02`
18, `crown_01` 2, `crown_04` 0.

`crown_04` rests on icon art:
the fill of `crown_04` matches `crown_large_3` — which is itself now **served**, on another player's
donderful chart ([score detail](Reading-Score-Detail)), so the thing it is being matched *against* is
no longer an icon file either. That firms one end of the comparison and leaves the other where it
was: no recent-plays row has ever carried `crown_04`. Average non-black/non-white RGB was compared
pixel-wise for the middle pair (`crown_02` (218,190,58) against `crown_large_2` (227,198,58);
`crown_03` (164,196,196) against `crown_large_1` (171,205,205)) — see
`ai-context/reference/crown-icons/`. `crown_01` no longer rests on elimination — see the two rows above. A donderful player's
recent-plays page would settle `crown_04`, which is now the only unobserved one of the four.

A parser that reuses the detail numbering here reports every clear as a full combo and back,
silently, which is why this is worth six cross-checks.

A row exists because the chart was played, so `crown_01` would mean **played but not cleared**, the
same shape `crown_large_0` with `stageCnt > 0` has on the detail page.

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
and keep it out of the `status_10_` decoder.

**What the サポート譜面 cell holds when the option is *on* has never been seen.** In all fifteen
captured rows it is `blank_640.gif`, and ランダム / あべこべ / ドロン are `&nbsp;` in every one of
them — so the "image when on" half of the rule above is untested for those three too, and rests on
the cells' own HTML comments. Only 速度 has ever been populated here. *Recounted over all 99 captures
on 2026-08-09*, **nine** distinct speed codes are served, not the four this line used to name:
`a3` (39) · `a18` (11) · `a12` (3) · `a16` (3) · `a25` (3) · `a19` (2) · `a14` (1) · `a15` (1) ·
`a17` (1). Playing one chart with support on and capturing the row would settle the support cell;
nothing on disk can.

### What the page does not carry

- **No song number.** Not in an anchor, not in a query string — the string `song_no` does not
  appear on any of the three captures. The row names its chart by title and level only, so turning
  one into a `Score` needs the song resolved from somewhere that has numbers (the score lists).
  This is the one thing the detail page has that a row does not — and, now that
  `history_mynews.php` is captured, the one thing the **ニュース** tab has that this one does not
  either.

  **And the title is not a key.** A full read of all eight genres found **10 titles carried by more
  than one song number** — エンジェル ドリーム is 153, 433 *and* 1265; ファミレスウォーズ is 137 and
  1259; likewise Fly away, ボクハシンセ, Phoenix, 濃紅 and others. Re-measured on the 2026-08-08/09
  genre pages: still exactly 10, 1149 distinct titles across 1160 songs. Level does not separate
  them either, since a re-release usually carries the same difficulties. So resolving a recent row
  by title alone is ambiguous for those songs, and a resolver must either narrow by another signal
  or decline to guess. The score lists carry the same play anyway; the recent page is a shortcut,
  not the only road.

  **The genre signal is that other signal, and it rescues one title in ten.** Only エンジェル
  ドリーム separates: 153 is in both アニメ and ゲームミュージック while 433 and 1265 are both
  ナムコオリジナル, so a genre of `anime` or `game` resolves it and `namco` still does not. The
  other nine collisions are namco against namco. The reason is visible in the numbers — the ten
  later song numbers are **exactly 1257–1266**, one to each collision, a single batch of
  re-releases landing in the original's own genre, so the genre has nothing to divide.
  (エンジェル ドリーム is the one with three numbers; 153 and 433 both predate that batch.) Narrowing must not manufacture certainty either: a hint that
  leaves no candidate means the hint was wrong, so the title stays ambiguous with its full list
  rather than resolving to whatever is left.
- **No timestamp.** Recency is the row order and nothing more — and even the *direction* is less
  settled than it looks. See the note below on the two feeds' orderings.
- **No genre number, but two class names carry the genre.** Both are the row's own markup and both
  were checked on all three captures:
  - `h2.songNameFont<genre>` on the title, and
  - `div.contentBox.songLisrArea<genre>` — the div that **wraps the title block**, the same
    misspelled `songLisrArea` class the [score list](Reading-Score-List) uses on its song blocks.
    It is not the row: the row is `div.scoreUser`, and the `songLisrArea` div sits inside it and
    holds only the title `<ul>`. Scope a row on `.scoreUser` and reach into this one for the genre.

  They agree on every captured row (`jpop`/`anime`/`namco` across the three pages), so either works
  and the pair is a free consistency check. Those are the same eight names the score list's tabs
  use, so the [genre table](Reading-Score-List) turns a suffix into a number — `jpop` is 1, `namco`
  is 6. Reading all eight genre pages found exactly one font class on each, which is what makes the
  table safe to read in this direction too. A suffix outside the eight is *no genre*, not a parse
  failure: Namco can add one before this table hears about it.

An ura chart's level icon already says **5** — the ura badge (`li.songNameTable` with
`icon_ura_640.png`) beside the title is decoration, not the difficulty.

So it *is* per chart, not per song — the difficulty is right there in the level icon. Fewer than
five rows is a quiet account, not a broken page.

### It paginates — five rows is the page, not the history

`history_recent_score.php?page=2` is now captured as `history-recent-page2.html`, and it settles
what earlier prose only asserted:

- **Five more rows, and genuinely different ones.** The August page-1 capture is Extreme End,
  SoulStone -闇喰イサァカス団-, UMAのフォーストレーニ千グ 【BPM150編】, Day by Day！, 桂月; page 2
  is シル・ヴ・プレジデント, Re:Play!!, 闇の魂, やわらか戦車, 零の交響曲. No title in common, same
  markup, same five-row shape. The two were captured about two hours apart rather than in one pass,
  so strictly they are two reads of a feed that appears not to have moved between them, rather than
  one atomic ten-row read. **That the ten rows have no overlap is evidence they are two adjacent
  pages; it is not evidence the feed held still**, and nothing here distinguishes the two.
- **`rel="prev"` is absent**, on page 2 as on page 1, and on every page fetched since. Do not rely on
  it to detect where you are. The page number is the only reliable cursor.

An earlier version of this page called five rows "the whole page" and treated the feed as a fixed
window; it is not one.

#### How deep it goes: at least 150 charts, and it was still going

*Captured 2026-08-09.* Pages 3–10 and page **30** were fetched, one request each at a fixed 1600 ms
gap, on top of the two already on disk.

- **Every page fetched — 1, 2, 3…10, and 30 — returned exactly five rows** and a live
  `<a href="history_recent_score.php?page=N+1" rel="next">もっと見る</a>`.
- Page 30's five rows are ordinary played charts and its pager links `page=31`.
- Pages run **28,159–28,519 bytes** each — 27.5–27.9 KiB, or 28.2–28.5 KB — so a walk costs roughly
  **28 KB and one request per five charts**. (*Recomputed 2026-08-09*: this said "26.8–27.5 KB",
  which no capture matches under either convention; `reference/exploration-2026-08-09-batchA.md`
  carries the same wrong figure.)

So the feed reaches **at least 150 charts** and does not end at 30. **It was not shown to end
anywhere** — the walk was stopped at page 30 by a hard cap set before it started, not because
anything on page 30 said stop. Nothing is known about what the last page looks like, whether an
over-range `page` clamps the way [`rank_detail.php` does](Reading-Dan-and-Rankings), or whether the
feed is bounded at all.

That is the number the "walk pages instead of eight genre lists" argument needs: a client that has
been away long enough to miss 150 charts is still cheaper here (30 requests, ~800 KB) than a full
genre sweep, and one that has missed five is enormously cheaper.

## For this project

- `history_recent_score.php` is a **complete five-chart delta in one request**: crown, rank, score,
  every count and the play options. For a user who played a handful of charts since the last sync,
  one page replaces eight genre lists and several detail pages. Where the last five plays are not
  enough, page back — each further page is another five at the same fidelity, and a sync that has
  been away a while can walk pages until it meets something it already knows, instead of falling
  back to the genre lists. **The measured price is one request and ~27 KB per five charts**, and the
  feed has been walked to at least 150 charts without ending — so the walk is bounded by what the
  client already knows, not by the feed.
- The delta is only usable once the titles resolve to song numbers, so a sync that leans on this
  page needs the catalogue in hand first. `history_mynews.php` is the exception: its rows carry
  `song_no` and `level` outright, at ten events per page, so it can say *which charts* changed
  without the catalogue — just not by how much, without parsing prose.
- `history_gettitle.php` is the only source for "obtained at" dates, which the score pages do not
  carry.
- Everything here reflects Hiroba's last [refresh](Refreshing-Data), not the arcade's live state.

## Still open

- What `crown_04` looks like in a served row. (`crown_01` was **settled 2026-08-09** — two rows,
  both played with a clear count of zero; see above.)
- What the サポート譜面 cell holds when the option is on.
- Where `history_recent_score.php` ends. It was walked to page 30 — 150 charts, still five rows and
  still a live `rel="next"` — and stopped there deliberately. What the last page looks like, and
  whether an over-range `page` clamps or errors, is unknown.
- How deep `history_mynews.php` pages. Only its page 1 has ever been fetched.
- Whether either feed ever emits `rel="prev"`. Neither has, on any capture.
- Why `history_gettitle.php` logs the same title, on the same date, more than once.
- Whether the four owned-but-unlogged titles simply predate the log's 2022/01/14 start, or whether
  some routes to a title never write a row. A second account, or any account whose oldest row is
  younger than its oldest title, would separate them.
- What difficulty words `history_mynews.php` uses for levels 1–3.

Further open questions about these pages are collected in [To be verified](To-Be-Verified).

## Row order: one tab proves itself, one cannot, and they contradict each other

### `history_gettitle.php` — proved, from its own timestamps

*Captured.* Every row carries a date, so this tab can be checked against itself, and it was: all
**229** dated rows are **non-increasing in document order**, running 2026/08/04 down to 2022/01/14
(checked programmatically — descending true, ascending false). That is a hard fact about one feed,
and it establishes that "newest first" is at least the site's convention on the one tab where the
convention is visible.

### `history_recent_score.php` — corroborated, and it cannot be proved from a capture

The rows carry **no date and no ordinal**, so nothing internal orders them. **No capture of this page
can ever settle its order**, however many are taken; only evidence from outside the page can speak to
it. Two kinds exist, and both point the same way:

- **Positional, across captures.** 燎原ノ舞 sat at **position 1** on 2026-07-26 and sits at
  **position 37** today — pushed down by 36 charts, which is what a newest-first feed does. The two
  charts that sat *below* it in July are not in today's top 50 either, consistent with them having
  been pushed past 50. Two charts moved *up* relative to it, which requires that they were replayed
  since — and one of them, 1061, is independently recorded on this wiki as having changed score
  between the July and August captures.
- **The user's own testimony**, from playing the account: the feed is newest-first.

**Record that as testimony plus corroboration, not as proof, and note that it is a weaker footing
than the `gettitle` result above.** It is consistent with newest-first and inconsistent with no
ordering at all. It does **not** exclude the finer rule that is probably the real one — *ordered by
the most recent play of that chart, ties broken arbitrarily* — which the RAGING FIRE pair below
hints at and nothing here separates.

Two structural facts the deep walk did settle:

- **Rows are per chart, not per play, and are deduplicated.** 零の交響曲 appears at position 10 and
  again at position 149, but they are **different charts** — 裏鬼 (`icon_ura_640` + `icon_course02_5`)
  and 鬼 (`icon_course02_4`), with different counts and different options. No chart was seen twice in
  150 rows.
- **Two difficulties of one song land in adjacent positions** (RAGING FIRE at 26 and 27), which is
  what a per-session play order would produce.

### The two feeds still contradict each other

Four plays appear in both this feed and ニュース, matched by score, so the same events are in each. In
ニュース they run 桂月 (927780), シル・ヴ・プレジデント (950180), 闇の魂 (944480), Extreme End
(818270). In the recent feed, reading page 1 then page 2, they run Extreme End, … 桂月 |
シル・ヴ・プレジデント, … 闇の魂. A personal best is set at the moment the chart is played, so the
order best scores are obtained must be a subsequence of the order charts are played — and
`[桂月, シル・ヴ, 闇の魂, EE]` is not a subsequence of `[EE, …, 桂月, シル・ヴ, …, 闇の魂]`.

So at least one of three things is false: ニュース is newest-first, the recent feed is newest-first,
or the two recent captures are one contiguous window. The evidence above leans on the recent feed
being newest-first, which pushes the doubt onto the other two — but that is a lean, not a result.
**`history_mynews.php` was not re-fetched on 2026-08-09**, so the two tabs have still never been
compared with a known play in between, which is what would settle it.

**Until then, do not use either feed's row order as a clock.** Use it to find *which* charts changed,
then read the values from the row itself.

## Screenshot

![Recent play history](images/history.png)

*`history_recent_score.php`. Each row is a full chart record — difficulty icon, crown, rank, score,
every count, and the play options including the support-chart slot that no other page exposes.*
