# Reading: rewards and unlocks

ごほうび一覧 — what this card owns and what it has not unlocked yet, in five catalogues plus a sixth
tab. These pages matter more than their name suggests: they are the closest thing the site has to a
statement of **what a write is allowed to set**. Before setting a title or a costume, this is where
you check the target is actually owned — with one caveat for costumes, below, that matters enough to
change how you use them.

**Captured pages:** `reward-top.html`, `reward-kisekae.html` (bare), `reward-kisekae-type1.html`
(`?type=1`), `reward-title.html`,
`reward-title-parts.html` (`reward_title.php?type=1`; the tab links back to the titles list as `?type=0`, not bare), `reward-song.html`, `reward-tone.html`,
`reward-ura.html` — all eight, one account, 2026-08-09, kept as private reference.

> **`reward_kisekae.php?type=1` is the bare page — now executed, not assumed.** This page used to say
> both things at once: the capture line called `reward-kisekae.html` "`?type=1`" while the catalogue
> table below said `?type=1` had never been requested. *Executed 2026-08-09*: `?type=1` was fetched
> and its body is **line-for-line identical to the bare page** once the per-response GTM `nonce` and
> the `css/style.css?dt=` deploy stamp are discounted — same 45 `rewardicon` rows, same tab strip
> linking only `type=2..5`. So slot 1 is the default and the site simply omits its own tab link.
> **Only `type=1` was tried**: `type=0`, `type=6` and an empty `type=` are still unrequested, so the
> slot space is known to *include* 1–5 and is not known to stop there.

## The pages

`reward_top.php` is a five-entry menu — five `<a class="button blue">` and no other content of its
own (the site's standard footer nav is still below it), with no `type` parameter on any of them:

| URL | Catalogue |
|---|---|
| `reward_kisekae.php` | Costumes, in the same five slots as the [My Don page](Reading-Profile-and-MyDon): きぐるみ / あたま / からだ / メイク / ぷちキャラ |
| `reward_title.php` | Titles — and a second tab, `reward_title.php?type=1`, for title parts |
| `reward_song.php` | Songs (隠し曲) |
| `reward_tone.php` | Drum tones (the `default_tone_setting` values in [settings](Writing-Settings)) |
| `reward_ura.php` | Hidden ura charts (隠し裏譜面) |

**None of the eight pages contains `_tckt`, and none contains a `<form>`.** They are read-only, and
there is nothing on them to submit.

The costume catalogue is per slot: `reward_kisekae.php?type=1…5`, and **`?type=1` and the bare URL
are the same response** (*executed 2026-08-09*, see the box above). Slot 1 renders its own name as
plain text and links the other four, so the tab strip is also the slot list. The mapping to
`costume_1..5` is confirmed on the My Don page, whose きぐるみ tab writes `#costume_1` and whose
thumbnails carry `type=1` ([profile and My Don](Reading-Profile-and-MyDon)).

The title catalogue is a two-tab page: `reward_title.php` (称号) and `reward_title.php?type=1`
(称号パーツ), each linking the other from `li.tab`.

## What one row looks like

Each row is an icon, the item name, **how you got it or how to get it**, and — if you own it — a
clear badge:

```html
<li class="clearfix">
  <img class="rewardicon" src="imgsrc_kisekae.php?cos=36&type=1" />     <!-- owned: the item id -->
  <span class="rewardtext">きせかえ(きぐるみ)「段位道場」<br />きせかえゲットだドン！</span>
  <img src="image/sp/640/icon_clear_640.png" class="rewardgeticon">     <!-- owned: the badge -->
</li>
<li class="clearfix">
  <img class="rewardicon" src="image/sp/640/cos_icon_non_640.png" />    <!-- not owned: silhouette -->
  <span class="rewardtext">きせかえ(きぐるみ)「かいぞく」<br />
    「釣りスピリッツ ワンダー × 太鼓の達人 コラボ」でゲットできるドン！<br><b></b></span>
</li>
```

Two details in that snippet are easy to get wrong:

- **`<li class="clearfix">` is not universal.** Kisekae and both title tabs use it; **song, tone and
  ura use a bare `<li>`**. Select on the row's contents (`span.rewardtext`, or `li` inside
  `div.dprewardList`), not on `clearfix`.
- **Every locked row ends its text span with an empty `<b></b>`; no owned row does.** True on all
  764 locked rows across the captures (754 title, 10 kisekae) and on none of the 407 owned ones —
  but **the literal differs by catalogue**: kisekae rows are exactly `<br><b></b>`, while the 754
  title rows are `<br />` then a newline and **ten** tabs before `<b></b>`. Matching the kisekae
  literal finds 10 of 764. A curiosity rather than a marker to rely on — the badge is cleaner. Its
  value is as a cross-check: on the title catalogue, where the badge is the only ownership signal,
  the `<b></b>` split (754 / 233) agrees with the badge split exactly, which is what keeps
  "the badge marks ownership" from being a circular reading of that page.

### Ownership markers, strongest first

1. **The `rewardgeticon` badge** (`icon_clear_640.png`). Present on every owned row of every
   catalogue that has rows — `reward_top.php` is a menu and has none — and absent from every locked
   row. **It is the only discriminator that works on every catalogue where a locked row has ever been
   seen — which is two of the five.** On song, tone and ura every row on this account is owned, so
   there the badge has only ever been seen *present*, and "absent ⇒ locked" is untested rather than
   verified. Same for the title-parts tab (3/3 owned).
2. **The `rewardicon` src carrying `cos=<id>`** — costumes only, and only when owned. A locked
   costume's icon is the generic `cos_icon_non_640.png` silhouette, so a locked costume can be
   listed by name but not by id.
3. **Prose containing `…ゲットだドン！`.** Holds on kisekae (35/35 owned, 0/10 locked), song
   (116/116), tone (9/9) and ura (11/11). **It does not hold on the title catalogue at all**: zero
   of the 233 owned title rows contain the string. Note also that locked kisekae prose contains
   `ゲット` too — nine of the ten read `…の称号ゲットでもらえるドン！` and one reads
   `…でゲットできるドン！` — so a substring match on `ゲット` alone matches both states.

## The catalogues, as captured

| Catalogue | Rows | Owned | Locked | Row `<li>` | Icon class | Item id in the markup |
|---|---|---|---|---|---|---|
| `reward_kisekae.php` **bare** — and `?type=1`, which is *the same page*, executed (= the きぐるみ tab) | 45 | 35 | 10 | `li.clearfix` | `rewardicon` | `cos=<id>` when owned |
| `reward_title.php` | **987** | **233** | **754** | `li.clearfix` | `rewardtitleicon` | none |
| `reward_title.php?type=1` | 3 | 3 | 0 | `li.clearfix` | `rewardtitleicon` | none |
| `reward_song.php` | 116 | 116 | 0 | bare `li` | `rewardicon` | none |
| `reward_tone.php` | 9 | 9 | 0 | bare `li` | `rewardicon` | none |
| `reward_ura.php` | 11 | 11 | 0 | bare `li` | `rewardicon` | none |

Only slot 1 of the costume catalogue has been captured; slots 2–5 are unread.

**The title catalogue lists everything, owned and locked alike.** An older version of this page said
"227 owned" and implied the page only lists what you have. It holds **987** rows, of which 233 carry
the badge and 754 do not.

**`reward_title.php` uses `img.rewardtitleicon`, not `img.rewardicon`.** All 987 rows carry
`rewardtitleicon`; the string `rewardicon` appears **zero** times on the page. Same on the parts
tab. A parser that selects `.rewardicon` across all six catalogues silently returns nothing for
titles and parts.

**It is not the largest page on disk.** `reward_title.php` is 404,440 bytes captured;
`score-list-genre6.html` is 594,498 ([score list](Reading-Score-List)), the largest of the 140
captures. It is still the largest of the reward pages by a wide margin — the next is
`reward_song.php` at 49,971 — so the caching advice below stands.

**The icons are per-catalogue constants except on kisekae.** Titles and parts:
`icon_new_shogo_640.png` on all 990 rows. Songs: `icon_new_song_640.png` ×116. Tones:
`icon_news_neiro_640.png` ×9. Ura: `icon_ura_reward_640.png` ×11. Only the costume catalogue renders
per-item art. **On those catalogues the icon carries no information at all** — not the item, and, on
the title page, not ownership either.

### Locked title rows — now observed

The costume catalogue used to be the only place a locked row had been seen. The title catalogue's
754 locked rows settle what one looks like there, and it is not what the costume page would lead you
to expect:

- **Same icon as an owned row** — the identical generic `icon_new_shogo_640.png`. There is no
  silhouette, no `_non_` art. **The badge is the only ownership signal on this catalogue.**
- **The text is sometimes redacted, and the two halves are redacted independently.** Every row is
  `name<br>condition`, and all four combinations occur. Of the 754:

  | name | condition | rows |
  |---|---|---|
  | shown | shown | 659 |
  | shown | `？？？` | 12 |
  | `「？？？」` | `？？？` | 73 |
  | `「？？？」` | **shown** | 10 |

  That last row is the one to notice: ten locked titles hide the name while stating the condition
  plainly. So this is not a single "how secret is it" dial — read the two fields separately, and do
  not infer one from the other.

Locked rows in the **song, tone and ura** catalogues are still unseen — every row was owned on this
account (116/116, 9/9, 11/11) — as is a locked **title part** (3/3 owned). Whether those pages use a
silhouette like kisekae or a constant icon like titles is unknown. → [To be verified](To-Be-Verified)

### Ids exist only on the costume catalogue

Title, song, tone and ura rows carry nothing but `class` and `src` — no id, no anchor, no data
attribute — and the `src` is the same constant on every row of the page. So:

- **For titles**, use the per-account `<select id="newTitle">` on
  [the title edit page](Writing-Titles-and-Name) as the id source. The two sides hold the same
  multiset: the select has 235 options — the reward page's 233 owned titles, plus
  `(称号を選択してください)` (value `""`) and `(称号をはずす)` (value `-`).

  Matching the two sides needs one layer of brackets removed from the reward page's name, and
  **removing more than one layer breaks it**: `「歌劇「リコレクトブルー」」` is a title whose own
  name contains 「」. Strip exactly one leading 「 and one trailing 」 and the two multisets are
  equal; strip greedily and that one row stops matching.

  **But a title name is not a key, so do not build a `name → id` map from it.** Those 233 entries
  carry only **214 distinct names**: thirteen names repeat, four of them twice over
  (ダジャレdeオシャレ ×4, `UMAのﾌｫｰｽﾄﾚｰﾆ千ｸﾞ 【BPM180編】` ×4, 桂月 ×3,
  `UMAのﾌｫｰｽﾄﾚｰﾆ千ｸﾞ 【BPM150編】` ×3), nine more ×2 — **32** of the 233 rows. The `<option>`
  **values** are all distinct, so a map keyed by name silently collapses those 32 rows to 13
  entries and keeps whichever id happened to come last. The wrong id then goes out as `newTitle` on
  a **write**, and nothing about it looks wrong.

  This is the same duplication the titles-obtained history shows
  ([reading: history](Reading-History)), and the same fragility
  [titles and name](Writing-Titles-and-Name) warns about. Join by position within one read of one
  page, or resolve to a set of candidate ids and refuse an ambiguous one — never by name alone.
- **For songs, tones and ura charts** there is no id anywhere on these pages. Matching by name
  against the [song catalogue](Reading-Score-List) is the only join available. The names are
  prefixed and bracketed — `隠し曲「Central Dogma Pt.1」`, `隠し裏譜面「LOVE戦!!」`,
  `音色「和田どん」`, `きせかえ(きぐるみ)「段位道場」` — so strip the prefix and the `「」` before
  comparing. Titles are the exception: they are bracketed but unprefixed, `「ドンだーデビュー！」`.

## The costume catalogue is a subset of what the picker offers

**This changes what "validate against the reward page" means, and it is verified on the captures.**
For slot 1:

- `reward_kisekae.php` **bare** — the きぐるみ tab, slot 1 — shows **35** owned ids.
- The My Don picker's slot-1 grid (`mypage_kisekae.php`, `<a name="<id>">` +
  `srctmp="…cos=<id>&type=1"`) offers **38**.
- The reward page's 35 are a **strict subset**. The three extra — ids `4`, `14`, `7` — are the
  **first three thumbnails in the picker**, before any of the 35.

Their position suggests base costumes that are never "earned" and so never appear in a ごほうび
list; that reading is **inference**, not verified. What is verified is the consequence: **a write
validated strictly against the reward page would reject three costumes the site itself offers in its
own picker.** Validate a costume against the picker's id set for that slot, and treat the reward
page as the *provenance* record (what it is called, how it was obtained), not as the allow-list.

Whether the same gap exists for titles is answered above and the answer is no: the title select and
the title catalogue's owned set are exactly equal.

## For this project

- **Write validation lives here, with the costume caveat.** [Writing data](Writing-Data) requires
  that a title is owned and a costume unlocked before any POST. For titles the reward page and the
  edit select agree and either will do. For costumes the picker is the authority and the reward page
  is a subset.
- **Also the art inventory.** The costume catalogue enumerates per-item art with names, and the
  title catalogue enumerates every title in the game with its unlock condition — a natural source
  for an asset cache and for "how do I get this?" text. Note that of the 754 locked title rows, **85
  have the condition redacted** and **83 the name**, overlapping but not nested, so the catalogue is
  not complete as a reference work.
- They are large and change rarely: fetch them seldom, cache hard, and give them a long TTL in
  `sync_state`. `reward_title.php` alone is 404 KB.

Open questions about these pages are collected in [To be verified](To-Be-Verified).

## Screenshot

![Rewards page](images/rewards.png)

*`reward_kisekae.php`. An owned row carries the item id in its icon `src` and a clear badge; a locked
row is a silhouette with no id. The title catalogue does not work this way — see above.*
