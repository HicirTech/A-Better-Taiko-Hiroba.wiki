# Reading: profile and My Don

Two pages describe the player themselves: `mypage_top.php` (profile + score summary) and
`mypage_kisekae.php` (the My Don costume).

---

## Profile — `mypage_top.php`

**Captured pages:** `profile.html` (~19 KB, 2026-07-24, favourite song *unset*),
`profile-2026-08-08.html` and `profile-2026-08-09.html` (~21 KB each, favourite song *set*) — kept
as private reference · **Model:** `Profile` (identity + summary snapshot) — see
[Data model](Data-Model)

Everything the profile shows about the player lives inside one block, `#mydon_area`: the title, the
nickname, the dan label, the region and taiko number, the My Don render, the whole score panel and
the どんメダル plate. The title and nickname carry **no class or id** — their position under
`#mydon_area` (first div child = title line, second = name row) is the only contract the page
offers, which makes them the most fragile part.

```
mypage_top.php
├─ #mydon_area                    ← everything below is INSIDE this block
│    ├─ imgsrc_titleplate.php     (the plate art the title is drawn on)
│    ├─ title        (称号 — first div child, position only)
│    ├─ nickname     (first div inside the second div child)
│    ├─ dan          (image only: imgsrc_danlabel.php?taiko_no=T — there is NO dan text on
│    │                this page; an old note claimed a regex-readable danText line, which the
│    │                captured page disproves. A dan-less account renders no <img> at all —
│    │                no blank plate; settled by the maintainer 2026-07-26)
│    ├─ region       (.detail p №1 — "国・地域 ：香港"; a country/region, not a JP prefecture)
│    ├─ taiko number (.detail p №2 — "太鼓番：<12 digits>")
│    ├─ img.customd_mydon             → the My Don render (the page's only portrait image)
│    ├─ div.total_score
│    │    ├─ total_score_image_<N>.png             → summary.countLevel
│    │    ├─ silver/gold/donderful_crown_count     → summary.crownCounts
│    │    └─ best_rank_score_2 .. _8               → summary.rankCounts (per rank grade)
│    └─ token plate  (.token_name + .token_count OR .token_complete — どんメダル, optional)
├─ div.mypage_menu                (rename / きせかえ / 称号編集 / ごほうび一覧)
├─ div.favoriteSong  №1           (大好きな曲)      ← the only blocks outside #mydon_area
└─ div.favoriteSong  №2           (お気に入りの曲)
```

An older version of this tree drew `img.customd_mydon`, `total_score_image_<N>`, the crown counts
and `best_rank_score_*` as **siblings** of `#mydon_area`. They are not; they are children of it.
Only the two `div.favoriteSong` blocks (and the menu and the rename dialog) sit outside.

### The actual DOM

Read off the captured page, which is more precise than the line heuristics above:

| Field | Selector |
|---|---|
| Title (称号) | `#mydon_area > div:nth-of-type(1)` — the div right under the title plate image |
| Nickname | `#mydon_area > div:nth-of-type(2) > div:nth-of-type(1)` |
| Dan | `img[src*="imgsrc_danlabel"]` — **an image**, `imgsrc_danlabel.php?taiko_no=T` |
| Region | `.detail p:nth-of-type(1)` — `国・地域 ：香港` |
| Taiko number | `.detail p:nth-of-type(2)` — `太鼓番：<12 digits>` |
| My Don art | `img.customd_mydon` — `https://img.taiko-p.jp/imgsrc.php?v=&kind=mydon&fn=mydon_<taikoNo>` |
| Rank counts | `.best_rank_score_2` … `_8` |
| Crown counts | `.silver_crown_count`, `.gold_crown_count`, `.donderful_crown_count` |
| Medal | `.token_name` + **either** `.token_count` (collecting: the count) **or** `.token_complete` (the set is done: the text `COMPLETE`, and no count anywhere) |

Two things to correct against the older notes:

- **Dan is rendered as an image on this page**, so there is no `danText` to parse here. Either read
  the dan from the [dan board](Reading-Dan-and-Rankings) or keep the image URL and treat the label as
  art. The bookmarklet's dan regex expects text that this layout does not contain.
- **Dan is optional** — many players never take an exam, and their profile simply has none. The
  field is nullable; its absence says nothing about whether the page parsed correctly.
- The どんメダル (token) block parses into `Profile.medal`, and it too is optional — another
  player's profile does not expose it at all. **When the season's set is complete, `.token_count` is
  gone**: `.token_complete` holds the word `COMPLETE` in its place, and the page prints no count at
  all. A reader that requires `.token_count` refuses a complete player's whole my page. *Seen on a
  live my page on 2026-09-27, read by the desktop app; every earlier capture was mid-collection,
  which is why the parser required the count and the first real sign-in failed on it.* The model
  carries it as `progress: { kind: "complete" }` with no count — absent, not a guessed total.

### `#mydon_area` does not identify my page

**Verified across the captures.** The block is byte-identical — same markup, same numbers — on
`profile-2026-08-08.html`, `profile-2026-08-09.html`, `dan-top.html` and `index.html`: the same
3,033 characters in all four, and byte-identical by checksum. All **19** `other-player/`
profiles carry the block too, with that player's numbers — **and so does `login-select.html`**, the
card-select page captured 2026-08-09, whose card row wraps the taiko number and nickname in the same
id. **25 of the 140 captures carry `#mydon_area`** (*recounted 2026-08-09 over the widened corpus;
this said thirteen of 99, and four plus one before that*). So a "am I on my page?" check written as
*`#mydon_area` exists*, or as *the
nickname/taiko-number selectors resolve*, will happily accept `index.php`, `dan_top.php`,
`login_select.php` and someone else's `user_profile.php` — and the card-select page is the worst of
those to accept, because it is the one page where you are **not yet in a card session at all**.

`div.favoriteSong` alone does not identify it either: `favorite-song-edit.html` and
`favorite-folder-edit.html` each carry one.

**The rename dialog is a sharper marker than this page used to claim, and for an awkward reason.**
An earlier version said `#renameForm` / `#renameFormArea` were on those two edit pages as well.
The *strings* are — twice each, inside the inline script that wires the dialog up
(`$( '#dialog' ).find( '#renameFormArea > form' )`, `$( '#renameForm' ).submit()`). The
**elements** are not: across all 140 captures only the three `mypage_top.php` pages carry a tag with
either id. So a DOM query for `#renameForm` really does single out my page today, while a text grep
for it does not — which is exactly the kind of difference that makes a marker look reliable in one
tool and useless in another. Do not lean on it: it is one page's dialog markup, not a documented
contract, and the combination below is better founded.

What is unique in the captures is the **combination** — `#mydon_area` present *and* a
`div.favoriteSong` present. Only the three `mypage_top.php` captures satisfy both, and only they
carry two `favoriteSong` blocks. Use the pair, or match `h2.subtitleMypage` reading 大好きな曲
alongside `#mydon_area`.

**`id="_tckt"` is not a handle on this page.** It occurs **three times**, in three quite different
places (*captured* — the locations are re-derivable from `profile.html`):

1. inside `div.mypage_menu`, **in no `<form>` at all**;
2. in the 大好きな曲 block, beside `input[name=song_no]`, in `form[action=mypage_top.php]`;
3. in `#renameForm`, `form[action=ajax/change_mydon_profile.php]`.

**The three carried the same value on the one page load anyone has checked.** *Live-session
2026-08-09*: the comparison was run inside the page, and only structural facts left the browser —
three elements by id, three by name, all equal, one distinct value, 32 lowercase hex characters. Note
what that replaces: this paragraph used to assert equality flatly, and it **could not have been read
off a capture**, because the capture pipeline rewrites every token to the same `TCKT_REDACTED`
placeholder. Equality is now measured; before, it was assumed and unfalsifiable from disk.

**The advice is unchanged, and one observation is why.** One page load is one page load — nothing
says the three agree on every page, at every moment, or on other pages that carry several
(`mypage_kisekae.php` and the lists). And three elements sharing one `id` is invalid HTML in the
first place, so `document.getElementById("_tckt")` returns whichever the implementation picks — the
page's own rename script gets away with it by luck of document order. **Read `_tckt` from inside the
form you are about to post**, never from the page.

### What the score panel counts — おに ＋ おに裏, minus 双打

**Settled 2026-08-09 on one account, and it was previously stated wrongly here.** An older version
of this page said the panel's scope "depends on the ベストスコア表示 setting", and [To be
verified](To-Be-Verified) carried it as an open question claiming no level slice reconciled the
numbers. Both were wrong. The panel counts **levels 4 and 5 together, with 双打 charts left out** —
おに plus おに裏 (the site's own spelling, from the settings option quoted below), minus the
double-play charts the site says it excludes. No level slice alone reconciles, which is what the old
open question was really seeing.

The earlier failure to reconcile came from summing the eight genre pages **without
de-duplicating**: 195 songs appear in more than one genre ([score list](Reading-Score-List)), so a
naive sum double-counts their charts. Summing raw across all eight pages and all levels gives
silver 630 / **gold 424** — the silver figure the old open question quoted exactly, its gold figure
("630 / 422") within two. Only 630 / 424 re-derives from the captures now on disk; the older pair
was computed on a capture set that is no longer here, so the two-chart gap cannot be settled either
way and nothing should be built on it.

De-duplicating by `(song_no, level)` across all eight genre captures of the verified account
(4,902 distinct charts out of 5,782 icons) and comparing against the same day's
`profile-2026-08-09.html`:

| scope | silver | gold | donderful | Σ ranks 2–8 |
|---|---|---|---|---|
| level 4 only | 361 | 292 | 0 | 710 |
| level 4 + 5 | 471 | 320 | 0 | 886 |
| **level 4 + 5, minus 双打** | **468** | **320** | **0** | **883** |
| all levels | 552 | 332 | 0 | 984 |
| **the panel** | **468** | **320** | **0** | **883** |

Per rank bucket:

| rank | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|
| lists, level 4+5 | 23 | 44 | 169 | 268 | 233 | 144 | 5 |
| **lists, 4+5 minus 双打** | **23** | **44** | **167** | **267** | **233** | **144** | **5** |
| panel | 23 | 44 | 167 | 267 | 233 | 144 | 5 |

**Once 双打 charts are excluded the match is exact on all ten figures** — three crown counts and
seven rank buckets, no residual. The rival scopes are nowhere near: level-4-only misses the panel's
Σ ranks by 173 and all-levels overshoots it by 101. **The scope is not in doubt on this account** —
and this account, on this day, is the whole sample. The other captured player's panel cannot test
it: only 2 of their 8 genre pages exist.

### 双打 — the last three charts, and why they are not counted

**Settled 2026-08-09; this section previously called the gap "unexplained" and told you not to round
it away. It was right not to round it away, and wrong about it being a mystery.**

The account's genre lists carry **eight** 【双打】 (double-play) songs — 1 in genre 1, 3 in genre 5,
4 in genre 6 — because this account sets `double_song_disp=1` (表示する), which is *not* the site's
default ([settings](Writing-Settings)). Exactly three of their charts are crowned at level 4 or 5:

| song | level | icon |
|---|---|---|
| 900 【双打】 双竜ノ乱 | 4 | `crown_button_silver_4` |
| 1224 【双打】 春遊 | 4 | `crown_button_silver_4` |
| 1238 【双打】 紅 | 5 | `crown_button_silver_5` |

Three charts, all silver, two in rank bucket 4 and one in bucket 5 — precisely the shape of the old
residual, and precisely what excluding them removes. The site says so itself: the ◆双打譜面表示設定
help text states that 双打譜面 scores are **excluded from the 総合成績パネル and from rankings**
([settings](Writing-Settings)). Two independent confirmations, neither of them the panel: the
rankings half of that sentence is visible on disk too — `rank_list.php?genre=1` lists 181 songs
where `score_list.php?genre=1` lists 182, and the one it omits is song 1238, the genre's only 双打
title ([dan and rankings](Reading-Dan-and-Rankings)).

So the panel's scope is **levels 4 and 5, 双打 excluded**. Two things follow for a client:

- A reconciliation that ignores 双打 will be off by however many 双打 charts the account has
  crowned — three here, and zero for an account at the default setting, whose lists do not show the
  songs at all. A client cannot assume the account it is syncing is at the default.
- The exclusion is a property of the *chart*, not of the display setting: an account with the setting
  off simply never sees these songs, so its lists and its panel agree trivially. **That clause used to
  be marked as inference and is now executed.** *Executed 2026-08-09*: `double_song_disp` was written
  to `0`, `score_list.php?genre=6` captured, and the setting restored. The genre's five 双打 blocks
  are **gone** — 769 blocks / 621 distinct `song_no` / 5 双打 at `1`, against 764 / 617 / **0** at
  `0`, with a line-by-line diff removing those five blocks and nothing else, and the
  restored list line-identical to the baseline ([score list](Reading-Score-List),
  [settings](Writing-Settings)). The rows are removed, not blanked. **Five blocks, four songs** —
  song 1239 has both an おに and a 裏 block, so distinct `song_no` falls by 4, not 5. *One genre* —
  genres 1 and 5 hold the other **four** 双打 songs (1 and 3) and were not fetched in that state.

Every figure in the tables above re-derives from the eight genre captures and
`profile-2026-08-09.html`; re-computing them is a few lines of script, and reading them off the page
is how the old wrong number survived.

A second reading agrees. The settings page offers ◆成績表示のむずかしさ = `disp_achievement_type`,
whose options are `0` 設定しない（デフォルト）, `1` かんたん, `2` ふつう, `3` むずかしい, `4` おに,
`5` おに＋おに裏 ([settings](Writing-Settings)). The verified account holds the default `0`, and its
panel image is `total_score_image_5.png` — the number that means おに＋おに裏, which is the scope
the counts reconcile to. **This correspondence is inference, not verification**: no capture exists
of an account with a non-default `disp_achievement_type`, so nothing rules out `N` being fixed art.
`disp_level_self`, which an older note tied to the panel, cannot be the source: it only takes
`1`–`4`, and on the current settings capture the whole block containing it — headed
`◆ベストスコア表示を設定`, with a `pull_chassis` select and the four `disp_level_self` radios — is
**commented out of the HTML**.

**There is no residual.** An earlier version of this page recorded an unexplained excess of 3 and
told you not to round it away; that was the right instinct, and the 双打 section above is the
answer. Two hypotheses were tested and rejected on the way there, and both stay rejected: it is
*not* the three songs added since the July catalogue snapshot — 1497, 1498 and 1514 are uncrowned at
every level — and it is *not* a per-song rather than per-chart rule for ura, since 33 songs are
silver at both level 4 and level 5, not 3. *(This used to end "[To be verified](To-Be-Verified) still
carries this as an open question". It does not — the entry was deleted when the residual was
explained, and what survives there is the **methodology** lesson under "How things get verified": an
identity that balances proves the errors cancelled, not that there were none. The cross-reference
outlived the deletion it was describing.)*

### The panel counts ranked charts, not crowned ones

**Verified, and it explains the panel's structure.** For any account,

```
Σ rank buckets 2–8  −  (silver + gold + donderful)  =  charts played but not cleared
                                                       that still carry a rank
```

Verified account, on the panel's own scope (levels 4+5, 双打 excluded): `883 − 788 = 95`, and there
are exactly **95** such charts whose icon is `crown_button_played_<r>` with `r ≥ 2`. The identity
happens to hold on the wider level-4+5 scope too — `886 − 791 = 95` — because all three excluded
双打 charts are crowned *and* ranked, so they cancel. That insensitivity is why this check passed
while the crown counts were still three out: **an identity that cancels its own error cannot catch
it**, and only the bucket-by-bucket comparison above can. Sampled other player (`user_profile.php`): ranks sum to
1280 and crowns sum to 1280 — difference 0 — and neither of their two captured genre pages contains
a single `played` row. That second account's evidence is partial (2 of 8 genres captured), but the
1280 = 1280 identity is exact and comes from the panel alone.

So the rank buckets count charts that are **ranked**, the crown counts count charts that are
**crowned**, and a chart can be the first without being the second. Rank 0 and rank 1 never appear
on the panel — there is no `best_rank_score_0` or `_1` element. *Recounted 2026-08-09 over every
panel on disk*: all **six** panel-bearing captures — this account's three and three other players' —
emit exactly `best_rank_score_2` … `_8`, seven buckets, never a `_0` or `_1`. Four accounts is the
sample, not a guarantee.

One caution when reading another player: on **all three** captured `user_profile.php` pages that
carry a panel (seven are on disk; *recounted 2026-08-09*, this used to say "the single captured"
one) the silver
element's class is `silver_crown_coun`, truncated, while `gold_crown_count` and
`donderful_crown_count` are spelled in full. My-page captures spell all three in full. Other
players are covered on [friends and players](Friends-and-Players); the point here is that the
class names are not safe to assume identical across the two page types.

### Fields

| Field | Source |
|---|---|
| `taikoNo` | the `.detail` taiko-number line, or the URL query |
| `nickname` / `title` / `region` | the `#mydon_area` selectors above |
| dan | `imgsrc_danlabel.php` **image URL only** — no text form on this page; absent for a dan-less account |
| `favoriteSong` | the 大好きな曲 block — one song, nullable; see below |
| `favoriteFolderTitles` | the お気に入りの曲 block — titles only, in page order |
| My Don art | `img.customd_mydon` |
| `summary.countLevel` | `total_score_image_<N>.png` → N |
| `summary.crownCounts` | `silver_crown_count`, `gold_crown_count`, `donderful_crown_count` — levels 4+5, 双打 excluded |
| `summary.rankCounts` | `best_rank_score_2` … `best_rank_score_8` — levels 4+5, 双打 excluded |

**`total_score_image_<N>` has only ever been seen as `N = 5`.** Six occurrences across six captures:
`profile.html`, `profile-2026-08-08.html`, `profile-2026-08-09.html`, `dan-top.html`, `index.html`
and `other-player/user-profile-p308.html` — four page types, two accounts, three dates, and no other
value anywhere on disk. Treat `countLevel` as **read but unconfirmed as a variable**: store the `N`
you find, do not branch on it, and do not assume `5` means what the paragraph above guesses it
means until a second value is seen.

### The two favourite blocks

**This section describes `mypage_top.php` only.** Another player's `user_profile.php` shows their
大好きな曲 in entirely different markup — no `div.favoriteSong`, no `h2`, no song number — and shows
no folder at all ([friends and players](Friends-and-Players)). Do not carry these markers across.

Both are `div.favoriteSong`, both sit outside `#mydon_area`, and — the trap — **both inner lists
carry `id="songList"`**. Neither the class nor the id separates them; the heading does, so match on
`h2.subtitleMypage` reading 大好きな曲 or お気に入りの曲. They are different features with different
endpoints, and mixing them up sets the wrong thing ([favourite songs](Writing-Favorite-Songs)).

| | 大好きな曲 | お気に入りの曲 |
|---|---|---|
| Songs | exactly one `li` | one `li` per song, in page order |
| Title | `li .songName` | `li .songName` |
| Title's wrapper | `li > div.songNameArea > div.name > span.songName` | `li > div.songNameArea > span.songName` — **no `div.name`** |
| Font class | `songNameFont<genre>` when set, **bare `songNameFont`** when not | `songNameFont<genre>` |
| `li` class | `songLisrArea<genre>` when set, **bare `songLisrArea`** when not | `songLisrArea<genre>` |
| Song number | hidden `input#song_no`, carrying the set song | **none** — no number, no anchor, no data attribute |
| Empty | the one `li` reads `未設定` | the block lists nothing |
| Edit link | `portal_favorite_song_select.php` | `favorite_song_select.php?init=1` |

**The two blocks are structurally asymmetric.** 大好きな曲 wraps its title in an extra `div.name`;
the folder does not. Both are reachable by `li .songName`, so use that. A selector that goes through
`.name` works on one block and silently returns nothing on the other.

**Two independent empty markers, and they agree.** A set song is rendered like any other title, with
its genre suffix on *both* classes; 未設定 is the only text that arrives with a suffix-less
`songNameFont` **and** a suffix-less `songLisrArea`. In `profile.html` the counts are one bare
`songNameFont` and one bare `songLisrArea`; in the two August captures, where the favourite is set,
there are none of either. (`songLisrArea` — misspelled `Lisr`, not `List` — is the site's general
song-row class, used on the score lists too; it is only an *unset* marker here, in the one-`li`
大好きな曲 block.) Both states were read on the same page by clearing the favourite and setting it
back ([favourite songs](Writing-Favorite-Songs)): set, the block showed the title with
`songNameFontnamco` / `songLisrAreanamco` and `#song_no` held the number; cleared, it showed 未設定
with both bare and an empty `#song_no`.

**Trim everything.** A *set* title arrives padded — newline and tabs before and after the text
inside `span.songName`, on both blocks. The *unset* `未設定` arrives with none. Untrimmed titles
will not compare equal to catalogue names, and the difference between the two states is exactly the
kind of thing that hides that bug.

**The 大好きな曲 form is inert on this page.** It is `form[name="favorite_song"]` with
`method="GET" action="mypage_top.php"`, carrying `from=/mypage_top.php`, `list_type=""`, a `_tckt`
and `song_no` — but there is **no submit control of any kind** in it: no `type="submit"`, no
`<button>`, no `input type="image"`. The page's inline script binds a `.songSelectButton` handler
that would rewrite the action to `form_data.php` and submit, and **no element on the page carries
that class** (likewise `.mycommentButton` and `.songDeleteButton`). The 設定する button is a plain
`<a href="portal_favorite_song_select.php">`. So the form neither saves nor navigates; read its
`song_no` and ignore the rest. The folder block carries no inputs at all.

**This is the display, not the record.** The folder is listed here by title alone, and a title
cannot be posted back; `favorite_song_select.php?init=1` is where each slot's number can be read.
Read a folder write back there, not here.

**Login guard:** a logged-out request returns the login page (its unique marker is the
`form#login_form`); the content markers above will be absent.

---

## My Don costume — `mypage_kisekae.php`

**Captured page:** `costume.html` (~59 KB), kept as private reference · **Model:** `Costume`

The costume is stored in hidden form fields — read their `value`. **This page is not the write
target.** Its one `<form>` is
`<form id="kisekae" name="kisekae" action="ajax/change_mydon.php" method="post">`, and that is where
a costume change goes (see [Writing data](Writing-Data)).

```
mypage_kisekae.php
├─ form#kisekae   action="ajax/change_mydon.php"
│    ├─ _tckt
│    ├─ color_body / color_limb / color_face   (hidden, name == id)
│    └─ costume_1 .. costume_5                 (hidden, name == id)
└─ (outside the form) the eight def_* fallbacks — see below
```

| Field | Marker | Value in the one capture |
|---|---|---|
| `colorBody` | `#color_body` | 8 |
| `colorLimb` | `#color_limb` | 8 |
| `colorFace` | `#color_face` | 8 |
| `costume1` | `#costume_1` | 0 |
| `costume2` | `#costume_2` | 59 |
| `costume3` | `#costume_3` | 68 |
| `costume4` | `#costume_4` | 37 |
| `costume5` | `#costume_5` | 126 |

**There are no known defaults.** An older version of this table carried a "Default" column giving
`color_body` 1, `color_limb` 3, `color_face` 0 and `costume_*` 0. Nothing sourced it: the only
capture reads 8/8/8 and 0/59/68/37/126, and the parser deliberately substitutes nothing — a value is
read from its hidden field or the parse fails. The values above are **one account's costume at one
moment**, not defaults. `0` in a `costume_*` slot is a legitimate value meaning "empty slot", not a
missing read.

### The `def_*` fallbacks

There are **eight** of them, not five, and they are the page's リセット (undo) values, not defaults:

| Fallback | its `name` | mirrors |
|---|---|---|
| `#def_body` | `name="body"` | `#color_body` |
| `#def_limb` | `name="limb"` | `#color_limb` |
| `#def_face` | `name="face"` | `#color_face` |
| `#def_costume_1` … `#def_costume_5` | `name="costume_1"` … `"costume_5"` | `#costume_1` … `#costume_5` |

Three things follow, all read off the capture:

- The colour fallbacks are named `def_body` / `def_limb` / `def_face`. **`#def_color_body` does not
  exist.** An older note attached fallbacks only to `costume_1..5`; the colours have them too, under
  different names.
- All eight sit **outside** `form#kisekae`, so they are not submitted.
- `def_costume_1..5` carry `name="costume_1".."costume_5"` — the **same `name` as the real fields**.
  They are outside the form, so nothing collides today, but a parser that selects by `name` rather
  than by `id` will pick up two elements per slot.

Their role is confirmed by the site's own script (`mydon.js`, evidence about what the *client*
sends, never about what the server answers): the リセット button copies each `def_*` value back into
its live field. On the capture the two sets are identical, which is what you would expect on a
freshly loaded page.

### The picker is the only id source for costumes

The costume page carries the full thumbnail grid, five tabs deep, and it is where costume ids come
from. **It does not use `src`.** Each thumbnail is:

```html
<a name="4"><img src="image/sp/640/ajax-loader_640.gif"
                 srctmp="imgsrc_kisekae.php?cos=4&type=1"></a>
```

The id is on the **anchor's `name`**, and the real image URL is in a non-standard **`srctmp`**
attribute; `src` is a loader gif on the served page, swapped in by the script when the tab is
opened. A parser reading `src` gets 258 identical loader gifs.

`type` is the slot, and the page's script confirms the mapping: `#tab-cos-kigu` (きぐるみ) binds
`changeCostume(1)` which writes `#costume_1`, and so on through `#tab-cos-acce` → `costume_5`. The
capture holds **38 / 70 / 76 / 32 / 42** thumbnails for slots 1–5, 258 in total. Compare with
[rewards](Reading-Rewards), where the same ids appear as `imgsrc_kisekae.php?cos=<id>&type=<slot>` —
and where the two lists do **not** agree.

`img.mydonImageOutput` carries **no `src`** on the served page — it is a client-side render target
the page's own JavaScript fills from the live field values
(`imgsrc_mydon.php?face=&body=&limb=&cos1=..&cos5=..`), not a URL to read. The costume parser reads
only the hidden field values; the My Don portrait comes from `mypage_top.php`'s `img.customd_mydon`
instead.

**`imgsrc_mydon.php` is a real on-host compositor, and it is useful.** It takes the three colours and
the five slots as query parameters and renders **any** outfit — it is not tied to what the account is
wearing, or to a taiko number, which appears nowhere in it. So a client can **preview a costume before
writing it**, which matters at an endpoint where the server rewrites slots you did not ask about. It
is now on disk in a capture rather than only in `mydon.js`: the きせかえタンス page
(`mypage_kisekae_favorite_save.php`) uses it for all three of its preview panels. **It requires a
session** — fetched cookie-less it answers a 43-byte 1×1 GIF placeholder, not an error
([page map](Page-Map#generated-images)). Do not confuse it with the off-host
`img.taiko-p.jp` My Don, which is keyed by taiko number and renders what a player actually wears.

### Failure rule — wiki and code disagree

This page used to say: *if not a single costume field is found, treat it as a parse failure.* The
parser does something stricter — it iterates all eight fields and fails on the first one missing, or
on any value that is not a run of digits. **No capture discriminates between the two rules**: the
one `mypage_kisekae.php` on disk has all eight fields with clean numeric values.

The stricter rule is the better default and is what ships, so state it that way: **any of the eight
missing is a parse failure.** Recorded here as a wording correction, not as a verified fact about
the site — a page that renders, say, seven fields for some account would settle which rule is right,
and no such page has been seen.

## Screenshots

![Profile page](images/profile.png)

*`mypage_top.php`. Nickname and taiko number are placeholders of the same shape — see
[Capturing screenshots](Capturing-Screenshots).*

![My Don costume page](images/costume.png)

*`mypage_kisekae.php`. The render is built client-side from the current `cos1`–`cos5`; the tabs are
the colour picker and the five costume slots.*
