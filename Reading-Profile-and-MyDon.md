# Reading: profile and My Don

Two pages describe the player themselves: `mypage_top.php` (profile + score summary) and
`mypage_kisekae.php` (the My Don costume).

---

## Profile — `mypage_top.php`

**Captured page:** `profile.html` (~18 KB), kept as private reference · **Model:** `Profile`
(identity + summary snapshot) — see [Data model](Data-Model)

The identity fields live in the `#mydon_area` block; the score summary lives in named count
elements. The title and nickname carry **no class or id** — their position under `#mydon_area`
(first div child = title line, second = name row) is the only contract the page offers, which
makes them the most fragile part.

```
mypage_top.php
├─ #mydon_area
│    ├─ title        (称号 — first div child, position only)
│    ├─ nickname     (first div inside the second div child)
│    ├─ region       (.detail p №1 — "国・地域 ：香港"; a country/region, not a JP prefecture)
│    ├─ taiko number (.detail p №2 — "太鼓番：<12 digits>")
│    └─ dan          (image only: imgsrc_danlabel.php?taiko_no=T — there is NO dan text on
│                     this page; an old note claimed a regex-readable danText line, which the
│                     captured page disproves. A dan-less account renders no <img> at all —
│                     no blank plate; settled by the maintainer 2026-07-26)
├─ img.customd_mydon             → the My Don render (the page's only portrait image)
├─ total_score_image_<N>.png     → summary.countLevel — which panel the counts belong to
├─ silver/gold/donderful_crown_count → summary.crownCounts
└─ best_rank_score_2 .. _8       → summary.rankCounts   (per rank grade)
```

### The actual DOM

Read off the live page, which is more precise than the line heuristics above:

| Field | Selector |
|---|---|
| Title (称号) | `#mydon_area > div:nth-of-type(1)` — the div right under the title plate image |
| Nickname | `#mydon_area > div:nth-of-type(2) > div:nth-of-type(1)` |
| Dan | `img[src*="imgsrc_danlabel"]` — **an image**, `imgsrc_danlabel.php?taiko_no=T` |
| Region | `.detail p:nth-of-type(1)` — `国・地域 ：香港` |
| Taiko number | `.detail p:nth-of-type(2)` — `太鼓番：<12 digits>` |
| My Don art | `img.customd_mydon` |
| Rank counts | `.best_rank_score_2` … `_8` |
| Crown counts | `.silver_crown_count`, `.gold_crown_count`, `.donderful_crown_count` |
| Medal | `.token_name` + `.token_count` (どんメダル<season>, and its count) |

Two things to correct against the older notes:

- **Dan is rendered as an image on this page**, so there is no `danText` to parse here. Either read
  the dan from the [dan board](Reading-Dan-and-Rankings) or keep the image URL and treat the label as
  art. The bookmarklet's dan regex expects text that this layout does not contain.
- **Dan is optional** — many players never take an exam, and their profile simply has none. The
  field is nullable; its absence says nothing about whether the page parsed correctly.
- The どんメダル (token) block parses into `Profile.medal` (`.token_name` + `.token_count`), and it
  too is optional — another player's profile does not expose it at all.

Whether the crown and score-rank summary reflects one difficulty or all of them depends on the
ベストスコア表示 setting — see [settings](Writing-Settings).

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
| `summary.crownCounts` | `silver_crown_count`, `gold_crown_count`, `donderful_crown_count` |
| `summary.rankCounts` | `best_rank_score_2` … `best_rank_score_8` |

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
| Font class | `songNameFont<genre>` when set, **bare `songNameFont`** when not | `songNameFont<genre>` |
| Song number | hidden `input#song_no`, carrying the set song | **none** — no number, no anchor, no data attribute |
| Empty | the one `li` reads `未設定` | the block lists nothing |
| Edit link | `portal_favorite_song_select.php` | `favorite_song_select.php?init=1` |

**The bare font class is itself the empty marker.** A set song is rendered like any other title, with
its genre in the class; 未設定 is the only text that arrives with a suffix-less `songNameFont`. Both
states were read on the same page by clearing the favourite and setting it back
([favourite songs](Writing-Favorite-Songs)): set, the block showed the title with
`songNameFontnamco` and `#song_no` held the number; cleared, it showed 未設定 with the bare class and
an empty `#song_no`.

The 大好きな曲 block also carries its picker form — `from=/mypage_top.php`, `list_type=""` and a
`_tckt`. That form only navigates to the picker; it is not the save, and staging against
`mypage_top.php` does nothing. The folder block carries no inputs at all.

**This is the display, not the record.** The folder is listed here by title alone, and a title
cannot be posted back; `favorite_song_select.php?init=1` is where each slot's number can be read.
Read a folder write back there, not here.

**Login guard:** a logged-out request returns the login page (its unique marker is the
`form#login_form`); the content markers above will be absent.

---

## My Don costume — `mypage_kisekae.php`

**Captured page:** `costume.html` (~60 KB), kept as private reference · **Model:** `Costume`

The costume is stored in hidden form fields — read their `value`. This same page is also the write
target for costume/color changes (see [Writing data](Writing-Data)).

```
mypage_kisekae.php  (hidden form fields → value)
├─ color_body    (default 1)
├─ color_limb    (default 3)
├─ color_face    (default 0)
└─ costume_1 .. costume_5   (default 0 each; each has a def_* fallback id)
```

| Field | Marker | Default |
|---|---|---|
| `colorBody` | `color_body` value | 1 |
| `colorLimb` | `color_limb` value | 3 |
| `colorFace` | `color_face` value | 0 |
| `costume1..5` | `costume_1` … `costume_5` value | 0 |

`img.mydonImageOutput` carries **no `src`** on the served page — it is a client-side render target
the page's own JavaScript fills, not a URL to read. The costume parser reads only the hidden field
values; the My Don portrait comes from `mypage_top.php`'s `img.customd_mydon` instead.

If not a single costume field is found, treat it as a parse failure (the page shape changed or you
are not logged in).

## Screenshots

![Profile page](images/profile.png)

*`mypage_top.php`. Nickname and taiko number are placeholders of the same shape — see
[Capturing screenshots](Capturing-Screenshots).*

![My Don costume page](images/costume.png)

*`mypage_kisekae.php`. The render's `src` carries the current `cos1`–`cos5`; the tabs are the colour
picker and the five costume slots.*
