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
- The どんメダル (token) block is on the page but is not in the current model.

Whether the crown and score-rank summary reflects one difficulty or all of them depends on the
ベストスコア表示 setting — see [settings](Writing-Settings).

### Fields

| Field | Source |
|---|---|
| `taikoNo` | taiko-number text or URL query |
| `nickname` | `#mydon_area` line |
| `title` | `#mydon_area` line |
| `region` | `#mydon_area` line (country/region) |
| `danText` | `#mydon_area` line, dan regex |
| `favoriteSong` | the page carries **two** `div.favoriteSong` blocks: 大好きな曲 (one song) and お気に入りの曲 (up to 30). Different features, different endpoints — see [favourite songs](Writing-Favorite-Songs). This page is also the **only** place either list can be read back after a write |
| `profileImageUrl` | profile/My Don image |
| `scoreInfo.countLevel` | `total_score_image_<N>.png` → N |
| `scoreInfo.crownCounts` | `silver_crown_count`, `gold_crown_count`, `donderful_crown_count` |
| `scoreInfo.scoreRankCounts` | `best_rank_score_2` … `best_rank_score_8` |

**Login guard:** run `looksLikeLoginPage` first — a logged-out request returns the login page
(fixture `logged-out.html`, ~7 KB), and the content markers above will be absent.

**Gap:** dan is only text (`danText`). Structured dan (`dan_grade` / `dan_level` / `got_dan_max`)
is not parsed — add a `dan_detail.php` parser if you need numbers.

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
