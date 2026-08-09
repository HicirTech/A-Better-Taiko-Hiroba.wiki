# Reading: score detail

**Page:** `score_detail.php?song_no=S&level=L[&genre=G][&taiko_no=T]`
**Captured pages,** kept as private reference:

| File | Chart |
|---|---|
| `score-detail-played.html` | song 1178, level 4, genre 1 — played, cleared |
| `score-detail-1370-lvl4.html` | song 1370, level 4, genre 6 — played, cleared |
| `score-detail-not-played.html` | song 1515, level 4, genre 1 — never played |
| `score-detail-1209-lvl3-uncleared.html` | song 1209, level 3, genre 1 — **played, never cleared** (2026-08-09) |
| `score-detail-1465-lvl5-uncleared.html` | song 1465, level 5, genre 6 — **played, never cleared** (2026-08-09) |
| one under `other-player/` | song 1061, level 5 — **another player's**, donderful (2026-08-09). Filenames there carry real taiko numbers, so they are not quoted here |

**Model:** `Score` at detail fidelity — see [Data model](Data-Model)

One chart's full record: high score, rank, crown, note counts, and the play options that were on.
Everything below is read off those captures unless it says otherwise — and where a claim was
measured on the three that existed before 2026-08-09, it says so.

## The anchor example

The first played fixture is **song 1178 (oni)**. Read from it:

- `crown_large_2_640` → crown status **2** (gold)
- `best_score_rank_6_640` → best rank **6**
- `status_10_a3_640` → option **a3 = 2× speed**
- `933050点` → high score **933050**

Any parser must reproduce exactly these values from that fixture. The second played fixture, song
1370, is the useful contrast: `crown_large_1`, `best_score_rank_5`, `818270点`, five sections
instead of three, and a section crown that differs from the main one.

**Numbers on this page carry no thousands separator.** The high score is the literal string
`933050点`, not `933,050点`. No captured page anywhere on the site uses a separator; strip only the
trailing `点` or `回`.

## Field map

```
score_detail.php
├─ crown_large_<N>_640            → crown      (0 none / 1 silver / 2 gold / 3 donderful)
├─ best_score_rank_<N>_640        → scoreRank
├─ status_10_<code>_640  (×many)  → options    (decoded below)
└─ class + <span>number  blocks   → record.{ highScore, good, ok, bad, drumroll, maxCombo,
                                             stageCount, clearCount, fullComboCount,
                                             donderfulComboCount }
```

Right-hand names are the model's ([data model](Data-Model)), not the page's. An earlier version of
this map wrote `crownStatus`, `optionFlg`, `goodCnt`, `dondafulComboCnt` and the rest — those are
the **old bookmarklet's** payload keys, and nothing in the repo has carried them for some time.

## Fields

Every count sits in a **named block**: `div.<class>` holding an `<img>` label and a `<span>` with
the number as `933050点` or `3回`. No heuristics and no derivation are needed — the old
bookmarklet's label-text fallbacks and crown-based derivations came from not knowing these classes.

| Field | Marker | Meaning |
|---|---|---|
| crown | `img.crown` → `crown_large_<N>_640` | 0 none · 1 silver · 2 gold · 3 donderful |
| rank | `img.best_score_icon` → `best_score_rank_<N>_640` | rank image number; absent when never ranked |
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
`.optionImage`, padded with `blank_640.gif` in the unused slots — four slots, four images, on each
of the three captures this was counted on (one option and three blanks on the two played charts,
four blanks on the not-played one). Read the slots you are given rather than requiring four; the
three 2026-08-09 captures were not recounted for this.

### How much of each vocabulary has actually been seen here

- **Crown — all four values are now served.** *Captured 2026-08-09*: `crown_large_0` on two
  played-but-uncleared charts of the capture account, and `crown_large_3` on another player's
  donderful chart (song 1061 level 5, beside `best_score_rank_8` and 1014560点). Until that day only
  `_1` and `_2` had ever appeared in markup and the other two were known from the icon files alone
  (still in `ai-context/reference/crown-icons/`). The whole `crown_large_0..3` vocabulary is
  therefore observed — on this page type, once each for the two new ones, on one date.
- **Rank.** On a detail page only `best_score_rank_5`, `_6` and now `_8` have been seen — `_8` on the
  other player's page above. `_7` appears on the [recent-plays page](Reading-History). The **2–8**
  range is not read off this page at all — it comes from the [score list](Reading-Score-List), whose
  crown filenames carry suffixes `2` through `8` across 6,368 captured charts, with `0` for "no
  rank". Treat 2–8 as the vocabulary and accept anything numeric. What those seven ranks are *called*
  is [on the score list page](Reading-Score-List#the-seven-ranks-have-names-and-no-hiroba-page-says-them);
  no page names them.
- **On a played-but-unranked chart the rank image is absent, not zero.** *Captured 2026-08-09*, and
  this replaces an open question. Both new captures are charts the genre lists show as
  `crown_button_played_0` — played, no rank — and **neither page contains a `best_score_rank_*` image
  at all**. So "absent when never ranked" now holds for a played chart, not only for a never-played
  one. Two charts, one account, one date.

### Three things on the page that a loose selector will catch

- **`div.ranking`** sits inside `.scoreDetailTable` *above* `.high_score`, and holds an image plus a
  `<span>`. A generic "div containing an img and a span" scan picks it up as if it were a count
  block. Read counts by their class, never by shape.

  **It has now been seen populated.** *Captured 2026-08-09*: on all **five** of the capture account's
  detail pages it reads `---位`, played or not, cleared or not — and on another player's page it
  reads **`16位`**, beside their 1014560点 and `crown_large_3`. So the span is a ranking position, and
  `---位` is its empty form rather than a fixed string. The backing image is
  `ranking_all_back_640.png` on all five, and `all` is the same token the **Japan** ranking banner
  uses (`rank_title_all_640.png`), so this is most likely the Japan position — *inferred from a
  filename, not observed.* Why the capture account reads `---位` on every chart is untested; the
  obvious guess is that an overseas account holds no Japan placement (the same guess
  [dan and rankings](Reading-Dan-and-Rankings) makes about where `rank_detail.php` opens), and it is
  still a guess.
- **The section blocks below repeat the main record's classes and image family** — see below.
- **`status_10_` is not exclusively a play-option prefix.** `status_10_b0`…`b4` are *difficulty*
  icons used on `rank_list.php` and in [settings](Writing-Settings): `b0` ura, `b1` oni, `b2` 松,
  `b3` 竹, `b4` 梅. `b1`–`b4` name themselves: the settings page's commented-out ◆ベストスコア表示
  block labels them `alt="oni"`, `"matsu"`, `"take"`, `"ume"`, and all four also appear on
  `rank_list.php`. **`b0` appears on `rank_list.php` alone and carries no `alt`** — reading it as
  ura is an inference from company, not a label: the genre-1 ranking page serves it 31 times
  against 181 of each of `b1`–`b4`, which is the shape of a genre where only some songs have an ura
  chart. None of the five appears on this page, but a decoder keyed on the bare `status_10_` prefix
  would mis-fire elsewhere.

### The page self-identifies its chart

`#menu` (`div#menu.buttonArea.buttonList.contentBox.clearfix`) carries a link of the form

```
rank_detail.php?rank=3&song_no=<S>&level=<L>&taiko_no=<T>&area=0&genre=<G>
```

on **every** capture, including the not-played one. So a detail page read without knowing what was
requested still says which chart it is, and a response can be checked against the request. Verified
on all five of the capture account's captures.

The difficulty is stated a second time, inside `.scoreDetailStatus`: `img.level` →
`level_icon_<L>_640.png`, again on every capture. **Levels 3, 4 and 5 are all represented** on the
capture account's five detail pages (`1209` at level 3, `1370`/`1178`/`1515` at level 4, `1465` at
level 5) — an earlier version of this line said "all three are level 4", which was true of the three
captures that existed before 2026-08-09 and is not true now. So on this page the
icon number has been seen agreeing with `level=3`, `4` **and** `5` (*recounted 2026-08-09*; this
sentence used to say "only ever ... `level=4`", three lines after the table that disproves it), so it
tracks the requested level. That the number *is* the level also comes
from the same family on the [dan board](Reading-Dan-and-Rankings), where 五級's charts are
`level_icon_2` and an ura chart is `level_icon_5`. Useful as a cross-check on the `#menu` link,
not as an independent source.

## Option flags

Play options come from the set of `status_10_<code>_640` images. The code table below is the
contract the decoder implements.

| Option | Codes | Result |
|---|---|---|
| Speed | `a10`=1, `a11`=1.1 … `a19`=1.9, `a3`=2, `a25`=2.5, `a4`=3, `a35`=3.5, `a5`=4 | `speed`, a number |
| Doron (hidden) | `a1` present | `doron`, a boolean |
| Abekobe (inverted) | `a2` present | `abekobe`, a boolean |
| Random | `a6` → `"kimagure"`, `a7` → `"detarame"`, else `"none"` | `random` |

An earlier version of this table gave the random column as `"10"` / `"01"` / `"00"` and the two
flags as 0/1, and called that the decoder's contract. It was **the old bookmarklet's** encoding —
its `extractOptionFlg` returned `[speed, doron, abekobe, random]` with exactly those strings. The
decoder in the repo returns `RandomMode = "none" | "kimagure" | "detarame"` and plain booleans;
a parser written to the old row produces a value the model will not take.

**The table is read off the icons themselves, not inherited from the bookmarklet.** Each speed icon
literally draws its multiplier: `status_10_a3` shows **2.0**, `a4` shows 3.0, `a5` shows 4.0, `a25`
shows 2.5, `a35` shows 3.5, `a10` shows 1.0, and `a11`–`a19` show 1.1–1.9. `a1` is a shuriken
(ドロン), `a2` a left-right double arrow (あべこべ), `a6` **one** question mark (きまぐれ) and `a7`
**two** (でたらめ). *Recounted over all **140** captures on 2026-08-09*, **nine** of the nineteen have been
seen in a captured page — `a3` (42) · `a18` (12) · `a25` (4) · `a12` (3) · `a16` (3) · `a19` (2) ·
`a14` (1) · `a15` (1) · `a17` (1) — where this line used to name four. The other ten rest on the icon
art alone. (*The counts were previously given over "all 99 captures", a corpus size that had already
been superseded; re-deriving over the full 140 leaves the set of nine unchanged and moves three of
the tallies.*)

`ai-context/reference/option-icons/` holds exactly **19** `status_10_a*` files, which is the whole
`a` family as far as anyone has looked. The claim that the family is *exhausted* comes from a probe
of `a0` through `a30` plus `a35`/`a40`/`a45`/`a50`, which returned those 19 and 404 for everything
else — `a8` and `a9` do not exist. That probe is a **network fact recorded at the time and not
re-runnable from disk**; what disk proves is only that the 19 exist. Re-running the probe would
settle it again.

If the probe holds, no unseen `a` code hides here, and in particular **サポート譜面 is not one of
them**: every existing code already means something, so whatever the recent-plays page shows in
that cell when the option is on comes from elsewhere. What it shows has never been observed — see
[recent plays](Reading-History).

Decoded into `PlayOptions { speed, doron, abekobe, random, supportChart }` — `supportChart` is
null here, because this page never shows サポート譜面; only the
[recent-plays page](Reading-History) exposes it.

## Not played, logged out, and bad parameters

Three different non-answers, and only one of them is what an older version of this page described.

### Not played

The not-played fixture (song 1515, level 4) shows **未プレイまたは同期中です。** ("not played or
syncing"). Detect it as a **typed outcome**, not a thrown error — a caller needs to branch on it.

The marker is structural, not textual: `div.error > div#error.contentBox.errorArea`, holding
`caution_640.png` and the message. Prefer it to a string match — and if you do match the string,
note that the message is **two sentences with a `<br>` between them**, not the one usually quoted:
`未プレイまたは同期中です。<br>プレイ済みの場合は同期して下さい。` A test written against the first
sentence alone still passes, but an equality check against it does not.

**Emptiness is not detectable by absence.** The not-played page still ships **every** count block
with the same classes as a played one, all reading `0点` / `0回`, plus `.optionImage` with its four
`blank_640.gif` slots and the `div.ranking` showing `---位`. A parser that decides "not played"
because a field is missing will decide wrong; nothing is missing except the crown and rank images.

#### Three states, and how they separate

*Captured 2026-08-09*, once the two played-but-uncleared charts were fetched:

| | never played | played, uncleared | played, cleared |
|---|---|---|---|
| `img.crown` | **absent — zero of them** | `crown_large_0` | `crown_large_1`…`_3` |
| `img.best_score_icon` | absent | **absent** | `best_score_rank_<N>` |
| `div#error.errorArea` | **present**, 未プレイまたは同期中です。 | absent | absent |
| `.stage_cnt` | `0回` | `1回` | `4回` on 1370 |
| `.clear_cnt` | `0回` | `0回` | `3回` on 1370 |
| `.high_score` | `0点` | a real score | a real score |
| `.section_crown` blocks | 0 | 0 | 5 on 1370 |

So on **this page** the never-played state is separated twice over — by the error block, and by there
being no `img.crown` element at all — and neither depends on the play count. `crown_large_0` plus a
non-zero `.stage_cnt` still works and is now backed by served markup rather than by the icon files,
which is what [data model](Data-Model) rests its played/never-played rule on. Two uncleared charts,
one account, one date; nothing here says a *never*-played chart can never emit `crown_large_0` on
some other build.

The two uncleared pages also have **zero** `.section_crown` blocks. That is consistent with sections
appearing only where there is section data, but an uncleared chart has no cleared sections, so these
captures cannot separate that from "sections need a clear".

### Logged out

A logged-out request returns the login page. The reliable marker is **`form#login_form`** — the form
that submits to `login_process.php`. Of the 140 captured pages on disk, exactly **two** carry it, and
both are logged-out captures: the original `mypage_top.php` one and
`score-detail-loggedout-1178-lvl4.html`, a cookie-less `score_detail.php` request that lands on
`login.php` (*executed 2026-08-09* — see [authentication](Authentication-and-Accounts)). That is what
`parsePage` in `hiroba-dom-parser/parser.ts` tests, and the second capture is the useful one: it
shows the marker holds on a **score** page's logged-out answer, which is where a sync will actually
meet it.

**Another player's score detail is not readable without a session either.** *Executed*: the same
cookie-less request with `taiko_no=<a public player>&other=1` also lands on `login.php`. So there is
no anonymous read path to any score page on this site.

An earlier version of this page described a `looksLikeLoginPage` helper comparing content markers
`songNameTitleScore` / `mydon_area` / `total_score` against `login.php` / バンダイナムコID /
パスワード. **None of that is real.** No such helper exists in the repo; `mydon_area` and
`total_score` occur zero times on all five of the capture account's detail captures; パスワード occurs zero times in
`logged-out.html`. Do not write a detector to that shape.

One caveat that **has since been closed, and this paragraph outlived it by one round.**
`logged-out.html` is what **`mypage_top.php`** returns while logged out, and a detail request's
logged-out answer used to be an assumption. It was fetched and kept: `score_detail.php` with no
session lands on `login.php` at 200 with an 8,036-byte body carrying `#login_form`, saved as
`score-detail-loggedout-1178-lvl4.html` (*executed 2026-08-09*). The assumption was right, and it is
no longer an assumption — the section above tabulates both logged-out captures.

### Bad parameters — the trap

Ask for a page with a missing or malformed parameter and the site returns a **site-wide error page**
that is not shaped like anything else. The shape — re-confirmed 2026-08-09:

- `<h1>エラー</h1>` in the header, and a bare `<table>` in `#content` holding `caution_640.png` and a
  one-line message.
- **No `#error`**, no `.contentBox`, no `.errorArea` — none of the not-played markers.
- **No `form#login_form`**, so the logged-out guard passes it straight through.

**Detect on the shell, never on the message.** Those three bullets are the detector:
`<h1>エラー</h1>` + the bare table + no `#login_form`. The message inside is for the *explanation*,
not the test. **Four** bodies are known — `パラメータが不正です。`,
`指定されたページは存在しません。`, `リクエストされたページは存在しません` (**no trailing `。` on this one** — the site's
other two messages carry one and this one does not) (which the site returns
when it refuses a request outright, not when a page is missing) and, since 2026-08-09,
`※プロフィール非公開のため閲覧できません`, which is what
`score_detail.php?taiko_no=<a player with a closed profile>` answers
([friends and players](Friends-and-Players)). There is no reason to think four is the ceiling. The
full list lives in the [page map](Page-Map); a parser that enumerates it will fall through on the
fifth one the site adds and report a missing marker instead of an error page.

**And do not tell them apart by size or by status.** All of them are HTTP **200**, and the four
bodies run 2296 / 2316 / 2331 / 2343 bytes — the two largest **12 bytes apart**, close enough that a
length test would be a coin flip. The per-response GTM `nonce` does **not** rescue that: it is
13 characters in all 140 captures, so it changes the bytes without changing the length
([page map](Page-Map)). Read the message *after* the shell has identified it — see above; the shell
is the test.

The consequence of missing it: every parser downstream then reports a **missing marker** for
whatever it asked for, which is true but useless — the real cause is the request, not the markup.
Recognise the error page explicitly, before asking for fields.

`dan-detail-noparam.html` and `rank-list-noparam.html` are byte-identical apart from the Google Tag
Manager nonce, which is what makes it site-wide rather than per-page. No `score_detail.php`
parameter-error capture exists yet; the page is generic enough that it is very likely the same, but
that is an inference, not an observation.

## The per-section results — on the page, not yet parsed

Below the count block a played chart carries **区間毎詳細成績** — the chart split into sections,
each with its own crown and counts:

| Per section | Marker |
|---|---|
| Label | `.section_lavel` — the site's own spelling — holding `区間N` |
| Crown | `.section_crown` → an `img.crown` with a `crown_large_<N>` image **of its own** |
| Score and counts | the block **reuses** `.high_score`, `.good_cnt`, `.ng_cnt`, `.ok_cnt`, `.pound_cnt` |

**The number of sections is a property of the chart, not a constant.** Song 1178 level 4 has
区間1–区間3; song 1370 level 4 has 区間1–区間5. Nothing bounds it at three, or at five. Count what
the page gives you.

Two consequences for any parser of this page.

**The main record's markers are not unique in the document.** The section blocks repeat the same
count classes below it. The main block comes first in document order, so a parser that takes the
*first* match reads the right thing, and one that assumes uniqueness or collects all matches will
mix sections into the main record.

**The crown is the sharp case, because the class is identical.** The main crown is
`img.crown` inside `.scoreDetailStatus`; each section crown is *also* `img.crown`, inside
`.section_crown`. On song 1178 every one of the four is `crown_large_2`, so a wrong selector still
happens to give the right answer. On song 1370 they differ: the main crown is `crown_large_1` while
区間3 is `crown_large_2` (and 区間1, 2, 4, 5 are `crown_large_1`). A "last match" or a "collect all
and take one" read reports **gold for a silver chart**. Scope the main crown to
`.scoreDetailStatus`, or take the first `img.crown` in document order.

Nothing consumes the per-section data yet; when something does, it selects within one section
block, never globally.

## Not yet parsed

The parser reads crown, rank, high score, all counts and the play options. Deliberately left for
when something needs them: the per-section results above, `div.ranking`, and **when the score was
set** — the page has no visible datetime on a played chart, and neither does any other score page:
strip the tags from the two played captures and no date or clock time survives. Dates do exist
elsewhere on the site — the titles-obtained tab has approximate day-level dates
([history](Reading-History)) and `dan_detail.php` has a real `スコア更新日時` to the second
([dan and rankings](Reading-Dan-and-Rankings)) — but neither of them is about a chart's score. An
earlier version of this page called the titles tab the site's *only* dated feed; that was wrong.

Dan is no longer a gap: it is read structurally from the [dan board](Reading-Dan-and-Rankings), not
from this page. An earlier note listed the drum tone (音色) as an unparsed field of this page —
wrongly: **the string 音色 does not occur on the page at all**, in any captured copy. Tones exist
only in [settings](Writing-Settings) (`default_tone_setting`) and the
[tone catalogue](Reading-Rewards).

## Still open

- What a logged-out `score_detail.php` request returns. Settled by fetching one without a session.
- What `score_detail.php` returns with a missing or malformed parameter. Settled by fetching one.
- **Which** table `div.ranking`'s position belongs to. It is populated once, at `16位`, on another
  player's page; that it is the Japan table is read off the backing image's filename.
- What a **reduced** detail page is missing, and why. *Captured 2026-08-09*: another player's
  `score_detail.php?taiko_no=…` keeps `div.ranking`, `.high_score` and the count classes but ships
  **no `.stage_cnt` and no `.clear_cnt`** and **no `.section_crown`** blocks. One page, one player —
  enough to say a parser must not require those, not enough to say what governs them.
- Whether the `a`-code probe still returns exactly 19 files.

## Screenshots

![Score detail page](images/score-detail.png)

*A played chart: the crown and rank images, the high score, the good count, the max combo, and the
`status_10_a3` icon that decodes to 2× speed.*
