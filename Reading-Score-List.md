# Reading: score list

**Page:** `score_list.php?genre=1..8[&taiko_no=T]`
**Captured pages:** `score-list-genre1.html` … `score-list-genre8.html` — all eight genres of one
account, plus the two `other-player/` genre pages (genres 3 and 7) of a second account. Kept as
private reference.
**Model:** `Score` at list fidelity — see [Data model](Data-Model)

One page per genre lists **every song in that genre that this account's display settings let it
see**, played or not, with one icon per difficulty — the qualifier is not pedantry, and the
双打 note below is what it costs.
There is **no pagination** — no `rel="next"`, no `#pager`, the whole genre is on one page; grep
finds neither marker on any of the ten captured genre pages. Eight pages are the whole catalogue as
the site is shaped today — the page offers exactly eight tabs, and nothing says Namco cannot add a
ninth.

## The eight genres

Read off the page's own tabs, whose images are `genre_tab_new_<name>_<state>_640.png` where
`<state>` is `on` for the genre you are looking at and `off` for the other seven — for example
`genre_tab_new_jpop_on_640.png` and `genre_tab_new_kids_off_640.png` on the genre-1 page. **The
state segment is not optional**; a matcher written as `genre_tab_new_<name>_640.png` finds nothing.
The names are the same ones used by the `songNameFont<name>` classes on every song title.

| # | Name | Genre | Songs |
|---|---|---|---|
| 1 | `jpop` | ポップス | 182 |
| 2 | `anime` | アニメ | 121 |
| 3 | `kids` | キッズ | 64 |
| 4 | `vocaloid` | ボーカロイド | 88 |
| 5 | `game` | ゲームミュージック | 174 |
| 6 | `namco` | ナムコオリジナル | 621 |
| 7 | `variety` | バラエティ | 75 |
| 8 | `classic` | クラシック | 43 |

*Footing, column by column.* The **number ↔ name** pairing is read off the pages themselves: on
`genre=N` exactly one tab is `_on`, and it is the name in the row — checked on all eight, and on
the two `other-player/` pages, which are `kids_on` for genre 3 and `variety_on` for genre 7. The
**Japanese** column is not. The tab images carry `alt=""`, and **none of the eight Japanese names
occurs as a genre label anywhere in the 140 captured pages**. Two of them do occur, and neither as a
label: クラシック **16 times**, every one inside the song titles クラシックメドレー（ロック編） and
（冬休み編）; and ナムコオリジナル **twice**, inside the player title 「ナムコオリジナルの達人」 in
`user-search-area29-page1.html` and its over-range twin. *(This line said クラシック was "the only one
that occurs at all" — the second one was sitting in a capture, and it is the kind of miss a
substring search finds and a label search does not.)* They are the names the
game itself uses and no capture on disk confirms them; a parser needs the `<name>` suffix, not the
Japanese, so nothing depends on it.

The tabs are displayed in the order 1, 3, 2, 4, 5, 7, 8, 6 — screen order is not the numbering, so
read the `genre` query parameter rather than the tab's position.

Counts are from one full read of all eight, and they move as Namco adds and retires songs. They sum
to **1368 entries** but only **1160 distinct songs**: **195 songs sit in more than one genre** (song
14 七彩ボタン is in both 2 and 5, song 17 花オト裏拍子 in both 4 and 6; no song is in more than
three — 965 songs sit in one genre, 182 in two, 13 in three). De-duplicate by `song_no`, and let the
genres accumulate.

**Those counts are this account's, not the site's, and the difference is eight songs.** The lists
include **8 【双打】 (double-play) songs** — 1 in genre 1, 3 in genre 5, 4 in genre 6 — and they are
there only because this account sets `double_song_disp=1` (表示する), which is *not* the site's
default ([settings](Writing-Settings)). Their scores are excluded from the 総合成績パネル and from
the rankings, and both halves of that are visible on disk: the panel reconciles exactly once they
are dropped ([profile](Reading-Profile-and-MyDon)), and `rank_list.php?genre=1` lists 181 songs
against this page's 182, omitting song 1238 【双打】 紅
([dan and rankings](Reading-Dan-and-Rankings)). At the default setting the same eight rows are
absent, taking the table to 181 / 121 / 64 / 88 / 171 / **617** / 75 / 43 and the totals to
1360 / 1152.

**That is now measured on one genre and predicted for the rest.** *Executed 2026-08-09*: the setting
was written to `0`, `score_list.php?genre=6` captured, and the setting restored. Genre 6 went from
769 blocks / 148 ura / **621** distinct `song_no` / 5 【双打】 blocks to 764 / 147 / **617** / **0**,
and back again. A line-by-line diff removes exactly the five 双打 blocks and nothing else, order
included; the restored list is line-identical to the baseline. So the rows are **removed, not
blanked** — there is no empty placeholder to notice — and 617 is the measured figure, not the
arithmetic one.

**Five blocks, four songs — do not read the two counts as the same number.** The distinct `song_no`
total falls by **4** (621 → 617) while **5** blocks disappear, because song **1239** 【双打】 Many wow
bang! contributes two blocks, an おに one and a separate 裏 one. The four song numbers that vanish are
**900, 1224, 1239 and 1430**. *(Re-derived 2026-08-09 from the two genre-6 captures.)*
Genres 1 and 5 hold the other **four** 双打 songs — 1 in genre 1 and 3 in genre 5, per the count above
— and were **not** fetched at `0`; their numbers above are still arithmetic. *(This said "the other
three", which does not reconcile with the eight-song total stated a few lines up: 8 − 4 = 4.)*

Either way a client that compares two accounts', or two days', catalogues must not read a difference
of eight as songs arriving or leaving.

That the numbers move is not a guess — it has been measured once. Against the July catalogue
snapshot in `ai-context/reference/song-catalogue/`, this read gained **three songs and lost none**:
1497 and 1498 in genre 5, 1514 in genre 6, taking genre 5 from 172 to 174, genre 6 from 620 to 621,
and the totals from 1365/1157 to 1368/1160. Roughly two weeks, three songs.

## What one row looks like

Each song is one `li.contentBox.songLisrArea<genre>.devil`, holding the title and one `<a>` per
difficulty, each linking to that chart's detail page and wrapping a crown icon.

```
┌─ one song block ──────────────────────────────────────────────┐
│  Song name                                                     │
│  [crown] [crown] [crown] [crown]     ← levels 1, 2, 3, 4       │
│    │                                                           │
│    └─▶ crown_button_<state>[_<rank>]   ← the crown/clear state │
│                                                                │
│  <a href="score_detail.php?song_no=1002&level=4&genre=1">      │
│         │            │            │           │                │
│      endpoint     song_no       level       genre              │
└───────────────────────────────────────────────────────────────┘
```

A few structural details that are easy to get wrong:

- **`songLisrArea` is misspelled** — `Lisr`, not `List`. Match the site's spelling.
- Every block also carries a literal `devil` class. It is on all 1,678 blocks across the eight
  pages and does not appear to mean anything about the song; do not filter on it, do not require it.
- The title is `span.songName.songNameFont<genre>` inside `div.songNameArea`.

### Levels 1–4 live in the song's block; level 5 is a separate block

**A song's own block carries levels 1–4 only.** Ura is never a fifth icon inside it — it arrives as
an entirely separate block for the same `song_no`, whose title div is
`class="songNameArea ura clearfix"`, holding exactly one link at `level=5`. **The ura block still
emits four `<li>`s**: three empty `<li></li>` placeholders and then the level-5 link in the fourth,
so the icon sits in the same column as おに. Count links, not list items. Measured on all eight
genre pages: every genre has *n* links at each of
levels 1, 2, 3 and 4 and a smaller count at level 5 (genre 1: 182 each of 1–4, and 32 at level 5).
The block counts follow — genre 1 has 182 songs in 214 blocks, and 214 − 182 = the 32 ura blocks.

So an ura chart is found by looking for another block, not another icon, and the two blocks share
their `song_no`.

### The quoting trap

Levels 1–3 are written with **single** quotes and levels 4–5 with **double**:

```html
<li><a href="...level=1..."><img class='crown easyjpop'   src="...crown_button_none_640.png"></a></li>
<li><a href="...level=4..."><img class="crown onijpop"    src="...crown_button_gold_6_640.png"></a></li>
<li><a href="...level=5..."><img class="crown oni_urajpop" src="...crown_button_silver_5_640.png"></a></li>
```

This holds on all ten captured genre pages, both accounts. A regex written with `class="crown`
silently drops levels 1–3 — 546 of genre 1's 760 charts — and reports a clean parse of the rest.
Parse the HTML rather than the text, or match both quote styles.

The per-level class is a **third genre signal** alongside the block class and the title font class:
`easy<genre>`, `normal<genre>`, `hard<genre>`, `oni<genre>`, `oni_ura<genre>`.

### `_tckt`

Every genre page carries `<input type="hidden" id="_tckt" name="_tckt" …>` inside `#content` — all
ten on disk, both accounts, one occurrence each. Nothing on this page writes, so it is not needed here, but it is a
token belonging to the session and must not leave the machine. See [fetch safety](Fetch-Safety).

## Fields to extract (per row)

| Field | Source | Notes |
|---|---|---|
| `songNo` | `song_no` query param of the detail link | |
| `level` | `level` query param | 1–5; ura (5) is its own block |
| `genre` | `genre` query param | 1–8; may be null if absent |
| `title` | `songName` span, else the anchor text | |
| `detailUrl` | the `<a href>` | `score_detail.php?...` |
| `crownIconUrl` | the crown `<img>` src | the `crown_button_*` image |

**Read the query string by name, never by position.** On your own list the order is
`song_no & level & genre`. On **another player's** list it is `song_no & level & taiko_no & genre` —
`taiko_no` sits *between* level and genre, so anything positional silently reads the wrong field.
Verified on the `other-player/` genre-3 capture.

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

**The top state is spelled `donderfull`.** `crown_button_donderfull_8_640.png` is the real file, and
it is on disk in **both** `other-player/` genre captures — 14 rows in genre 3 and 26 in genre 7 —
that much is re-checkable. That
`crown_button_donderful_8_640.png` is a **404** is a network observation made at the time and not
re-runnable from disk; the spelling stands on the served page either way. Nothing else on the site
agrees with it — the detail page classes the same idea
`dondaful_combo_cnt` and the profile `donderful_crown_count`, so every page gets its own spelling
and a parser must translate rather than assume. This was found the hard way: the parser refused a
real genre page for an account that owns donderful crowns, and one refused row failed the whole
genre. The main captured account owns none, which is why no earlier capture and no fixture had ever
contained the image.

The suffix is the **score rank** on that chart, 2–8, with `0` where there is none.

### The seven ranks have names, and no Hiroba page says them

Until 2026-08-09 this wiki carried the ranks as bare numbers, and a client built from it could only
ever show a digit. The names are in the icons:

| Suffix | Icon | Name |
|---|---|---|
| `2` | white/silver 粋 on a black diamond | 白粋 |
| `3` | copper 粋 | 銅粋 |
| `4` | silver-blue 粋 | 銀粋 |
| `5` | gold 雅 on a black blossom | 金雅 |
| `6` | pink 雅 | 桃雅 |
| `7` | purple 雅 | 紫雅 |
| `8` | rainbow 極 | 虹極 |

Three tiers — 粋 (2–4) → 雅 (5–7) → 極 (8) — with the colour rising inside each tier.

**Footing, stated plainly: this is read off the pictures.** The seven files
`image/sp/640/best_score_rank_<N>_640.png` were fetched on 2026-08-09 (each 128×96, kept in
`reference/rank-icons/`) and the kanji in each is directly legible; the colour word is a description
of the image, and the resulting ladder is the one the game itself is publicly documented to use.
**No page on Hiroba names them in text**: the icons carry no `alt`, the profile panel exposes only
class names like `best_rank_score_6`, and the crown filenames only the digit. So a client that wants
to show a name has no choice but to carry this table itself — there is nothing to parse it out of.

A useful by-product of that fetch: all seven answered **200 with no cookie and no session**, which
confirms that static art under `image/sp/640/` is public. Generated `imgsrc_*.php` images are a
separate question with a split answer — see [page map](Page-Map#generated-images).

> **A word of caution about 良, because it has already caused a misreading.** 良 in this wiki always
> means the **good-hit judgment count** — `.good_cnt` on [score detail](Reading-Score-Detail),
> `score_name_good` on [history](Reading-History), `txt_score_001` on
> [dan and rankings](Reading-Dan-and-Rankings). It is **not** a score rank and it is not the bottom of
> the ladder above; the bottom of the ladder is 白粋. A sentence on
> [to be verified](To-Be-Verified) once read "full-comboed a chart without reaching 良", meaning
> "without reaching the lowest rank", and it was reasonably read as "without ever getting a 良 hit" —
> which sent someone looking for a state that does not exist. Say 白粋 when you mean the rank.

Cross-checked against detail pages on two charts, both reproducible from disk:

| Chart | Score list | Detail page |
|---|---|---|
| song 1178, level 4 | `crown_button_gold_6` | `crown_large_2` + `best_score_rank_6` |
| song 1370, level 4 | `crown_button_silver_5` | `crown_large_1` + `best_score_rank_5` |

An earlier version of this page cited a chart whose list icon was `crown_button_silver_6` and whose
*detail* page showed `best_score_rank_6`. That pairing is **not reproducible from any captured
detail page** and appears to have been mis-copied from [Reading: history](Reading-History), where
the same silver/6 pairing really does exist — against the recent-plays page, not the detail page.
The two rows above replace it.

### What has actually been served

Ten genre pages are on disk — all eight of one account (5,782 charts, read 2026-08-08/09) and two
genres of a second account (586 charts, read 2026-08-09), **6,368 charts in total**. Nineteen of the
nominal thirty-three combinations appear in them:

| Crown | Suffixes served | Where |
|---|---|---|
| `none` | none at all (the image is `crown_button_none_640`) | both |
| `played` | `0`, `2`, `3`, `4`, `5` | own account only |
| `silver` | `2`, `3`, `4`, `5`, `6`, `7`, `8` | `8` only on the other account |
| `gold` | `5`, `6`, `7`, `8` | both; `5` only on the own account |
| `donderfull` | `7`, `8` | other account only |

Two things this settles and one it does not:

- **The two axes really are independent.** `played_5` and `gold_5` both occur, so a rank cannot be
  inferred from a crown or the other way round.
- **`donderfull` carries an ordinary rank suffix**, `crown_button_donderfull_8_640.png` (40 rows)
  and `_7_` (3 rows), on a real page — no longer an inference from the filename namespace.
- **`gold_0` has not been observed, and the shape of its absence is now measured.** An earlier
  version of this page asserted it alongside `played_0`. `played_0` is real (18 rows); `gold_0` does
  not appear once in the 6,368 charts still on disk. The original sweep covered both accounts' full
  eight genres — 11,564 charts — and found none either, but **six of the second account's genre pages
  were deleted for data minimisation**, so only 6,368 of that is still re-checkable.

  What the own account's eight genre pages do say, de-duplicated by `(song_no, level)`
  (*re-derived 2026-08-09*):

  | crown | rank suffixes it carries, with counts |
  |---|---|
  | `gold` | **5**: 34 · **6**: 152 · **7**: 138 · **8**: 8 — nothing below 5 |
  | `silver` | 2: 4 · 3: 20 · 4: 169 · 5: 261 · 6: 89 · 7: 9 |
  | `played` | **0**: 16 · 2: 24 · 3: 45 · 4: 30 · 5: 1 |

  (These are **de-duplicated** counts, which is why `played_0` reads 16 here and **18** above and on
  [the data model](Data-Model): 18 is the raw row count over the eight pages, 16 the distinct
  `(song_no, level)` charts behind it. Both are right; 195 songs sit in more than one genre.)

  So `_0` co-occurs **only** with `played`, and a gold crown on this account never scores below
  金雅. That makes the missing state specific rather than mysterious: `gold_0` would be a **full combo
  that scored below 白粋**, the lowest rank there is. Whether that is reachable at all — whether a
  full-comboed chart can score that low — is unknown, and it is a question about the game rather than
  about the site. A parser must still accept it: `0` means "no rank" for every crown, and refusing it
  would fail a whole genre.

Never served in the ten pages on disk: any `_1` or `_9`, `gold_0/2/3/4`, `donderfull_0/2..6`,
`silver_0`, `played_6/7/8`. They are accepted by the vocabulary and unseen.

> **Design note — do not inherit the bookmarklet's filter.** The bookmarklet kept only rows whose
> crown was present and not `crown_button_none`, i.e. **silver-and-above only**, and only levels
> 4/5. For full browsing we keep **all levels and all states**, including `none` and `played`. Make
> the crown/level filter a configurable option, off by default — not a hard-coded drop.

## The song catalogue — this page, not the picker

**This page is the catalogue.** An earlier note here said `select_song.php?genre=N` was a clean
catalogue "directly navigable without going through a picker flow". That is wrong, and the counts
beside it were this page's own numbers. `select_song.php` is real but is **inside the favourite-song
write flow**: a bare `GET select_song.php`, with or without `genre`, redirects to `index.php`, and
the only way in is the `form_data.php` handoff that carries a `_tckt` and a picker context. Every
song listed there links back with **`session_flg=1`**, which stages server-side state — see
[favourite songs](Writing-Favorite-Songs). It is a write flow with songs in it, not a place to read
titles from.

*Footing:* this whole paragraph comes from a live session walked at the time, and **no capture of
`select_song.php` exists** — the string appears in none of the captured pages and in none of the
site's scripts. That absence is consistent with it being reachable only through the handoff, and it
also means none of the behaviour above is re-checkable offline. Saving the page once, from inside
the handoff, would fix that.

So read the catalogue here: `score_list.php?genre=N` gives every song in the genre with its
`song_no` and title, and one page is one whole genre. Genre 1 holds **182 distinct songs** in
**214 blocks** — the 32 extra blocks are the ura entries described above. Genre 6 holds 621 songs in
769 blocks, so genre sizes vary a lot. The cost is that the page also carries every crown, which is
a bigger fetch than a bare list would be; there is no smaller source.

**Cache the catalogue hard** — it changes when Namco adds or retires songs, which is occasional,
never several times a day. Three songs in about two weeks is the one measurement there is. A weekly
TTL is generous; a daily one is wasteful. Because it changes at all, a re-read has to be folded into
what is already known rather than replacing it: identity is the song number, genres accumulate
across genre pages, and a genre page is authoritative only for its own genre — a song it no longer
lists has left *that* genre, not necessarily the catalogue.

## Fetch shape

- 8 genre pages, fetchable in parallel but **rate-limited** (see [Fetch safety](Fetch-Safety)).
- Merge and de-duplicate across genres.
- The list gives you the set of `(song_no, level)` charts; fetch each
  [score detail](Reading-Score-Detail) only when the incremental decision says it changed.

The top of each genre page also links the three ranking tables for that genre
(`rank_list.php?genre=N&taiko_no=T&rank=1..3`) — see
[dan and rankings](Reading-Dan-and-Rankings).

What the page shows for a chart you have not played may depend on a display setting, but **not the
one an earlier version of this page named**. ◆ベストスコア表示 and its `disp_level_self` radios are
inside an HTML comment on the current settings page ([settings](Writing-Settings)), so the control
is not served and no account can *set* it from there today; whether a value stored before the block
was commented out still means anything server-side is a different question, and unanswered.

The setting whose own help text covers per-song crown, score rank and best score is
**`disp_achievement`**, with `disp_achievement_type` choosing the difficulty. Read the help text
closely, though: it ties that per-song trio to **choosing a song in the game**
(`ゲーム中に曲をえらぶ時の曲ごとの王冠・スコアランク・ベストスコア`) and names the 総合成績パネル
separately — it does not mention this page at all. So `disp_achievement` is the best candidate, not
a demonstrated cause. On the one settings capture both sit at their defaults (`disp_achievement=1`,
`disp_achievement_type=0`, each the option marked デフォルト), so what a different value does here
is unobserved.

## Still open

- **Genres 1 and 5 at `double_song_disp=0`.** Genre 6 was captured with the setting off and its five
  双打 **blocks** — four distinct songs — are simply gone (above). The other **four** 双打 songs live
  in genres 1 and 5 (1 and 3 respectively), which were not fetched in that state — so the per-genre
  figures for those two are still arithmetic. Two more captures during one write settle it.
- Whether `crown_button_gold_0` is ever served **anywhere** — i.e. whether a full combo can score
  below 白粋 at all. On this account gold never falls below 金雅 and `_0` appears only on `played`.
- Whether `_1` and `_9` rank suffixes exist at all, on any crown.
- What the page looks like for an account whose `disp_achievement` / `disp_achievement_type` differ
  from the captured one — every capture on disk was read at the defaults. Also unsettled: whether
  either setting reaches this page at all, since its help text names only in-game song select and
  the 総合成績パネル.

## Screenshots

![Score list page](images/score-list.png)

*One genre page, clipped to the first rows: each song carries one icon per level, and each icon
links to that chart's detail page. The 裏 row is a separate entry.*
