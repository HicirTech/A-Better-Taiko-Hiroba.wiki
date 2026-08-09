# Friends and other players

Hiroba's social side: three relationship lists, a player search, other players' profiles, and the
four small writes that change a relationship. Unlike the score pages, most of this is about
**other people's** data — the privacy rules in [fetch safety](Fetch-Safety) apply with more force.

## The lists

One page with three tabs, each its own URL:

| Tab | URL | Who it lists |
|---|---|---|
| フレンド | `friend_list.php` | Mutual — you follow each other |
| フォロー | `friend_wait_list.php` | People you follow |
| フォロワー | `friend_request_list.php` | People who follow you |

A list carries `_tckt` **once per row**, inside that row's write form — not once per page. So a list
with no rows carries none at all, and its absence is not a logged-out signal. Verified on the
captures: the follow list has one, the follower list two, and the empty friend list **zero**. Each
list also has a sort control:

```
friend_wait_list.php?order_type=<0-3>
0 古い仲間順   1 新しい仲間順   2 ログインした順   3 50音順あ～ん
```

A row shows 称号 (title), ドンだーネーム (name), 段位 (dan, with its clear colour, e.g.
`九段(赤クリア)`), and links to `user_profile.php` and `challenge_form.php` for that player. Each
row also holds a hidden form with `taiko_no`, `self_url` and `_tckt` — that is the unfollow button.

## Player search — `user_search.php`

A plain GET form; the results come back on the same URL.

| Field | Values |
|---|---|
| `keyword` | Donder name or taiko number |
| `area_id` | 48 options — 指定なし (empty string) plus the 47 prefectures |
| `dan_id` | 16 options — 指定なし (empty string), 五級…十段 |
| `friend_id` | `0` any / `1` follows only / `2` followers only / `3` friends only |
| `exec` | hidden, `1` — **without it the same URL just renders the empty form** |

Verified 2026-07-26 by executing both cases: `exec=1&keyword=<a followed player's taiko number>`
returns that player's row; the identical query with **your own** taiko number returns nothing —
**the search excludes yourself**.

**An empty `keyword` with `dan_id` set enumerates players at that dan** — 20 rows a page, paged
with `page=N`, and each row's avatar links to `user_profile.php?taiko_no=…`, which is where the
taiko number can be read. Fifteen dan levels therefore open a directory of arbitrary players; it
is the only listing on the site that does not depend on who you follow. Treat it as other people's
data and keep any use of it to something the user asked for. `area_id` here is the **prefecture** list, unlike `country_code`
in [settings](Writing-Settings) — a Japanese player has a prefecture, an overseas one has a country.

### What a list or search row carries

> **Corrected 2026-08-09 against captured pages.** This section used to say one `.friendArea` shape
> serves the lists and the search alike. The wrapper and the three text fields are shared; **the
> search row carries nothing else**, and the block list is not this shape at all.

| Field | Marker | Lists | Search |
|---|---|---|---|
| Title | `.friendTitleArea` — `称号：…` | yes | yes |
| Name | `.friendMydonNameArea` — `ドンだーネーム：…` | yes | yes |
| **Dan with its clear tier, as text** | `.friendDanArea` — `段位：九段(赤クリア)` | yes | yes |
| My Don render | `.friendMydonImgArea > a > img` (the img has **no class**) | yes | yes |
| Taiko number | hidden `input[name=taiko_no]` | yes | **absent** |
| Write form, `_tckt`, challenge link | `.buttonArea.friend > form[name=friend_request]` | yes | **absent** |

Counted on a real search page: 20 `.friendArea`, **zero** `input[name=taiko_no]`, **zero** `_tckt`.
So on search results the taiko number comes from the row's `a[href="./user_profile.php?taiko_no=…"]`
or from the My Don `img` (`fn=mydon_<T>`) — it appears twice, which is a free cross-check. A parser
that requires the hidden input fails on every search row.

Two more traps in the row markup:

- **Select `.friendMydonImgArea img`, not `.friendArea img`.** A list row holds three images: the My
  Don and the two button PNGs (フォロー解除 / フォローする, and 挑戦状). A search row holds only the
  My Don, because it has no buttons — so `.friendArea img` happens to work there and fails on the
  lists, which is the worst way for a selector to be wrong. The My Don `<img>` carries **no class**
  on either; `customd_mydon` is the portrait on profile-style pages only ([page map](Page-Map)).
- `.friendTitleArea`'s text is inline on list rows and **wrapped in tabs and newlines** on search
  rows, and some titles carry raw `&nbsp;` (3 of the 20 rows on the captured search page). Trim and
  normalise before comparing.

The dan line matters more than it looks: it is the **only place on the whole site where a dan and
its clear tier appear as text** — everywhere else they are server-rendered images. But it only ever
describes *other* players; see below for why you cannot reach your own.

**`段位なし` breaks the pattern.** Every other value reads `<name>(<tier>)`; a player with no dan
reads `段位：段位なし`, with no parentheses at all. A regex requiring the brackets fails on it.

The tier vocabulary **is** re-checkable offline: the live sweep was kept, as
`reference/dan-images/sweep-players.json` — 600 rows, 15 rank names × 40 players each, harvested by
walking `user_search.php?dan_id=1..15`. Re-parsed, every row matches `<name>(<tier>)` and the tiers
are exactly six: 赤クリア (381), 金クリア (131), 金ドンダフル (39), 金フルコン (37), 赤フルコン (8),
赤ドンダフル (4) — note the site abbreviates フルコン and ドンダフル. **No row in the sweep is
`段位なし`**, because the search's `dan_id` filter only returns players who have a dan; the one
`段位なし` on disk is a row in `friend-request-list.html`. Together that is the seven states the model
carries, and it is two sources, not one.

Only the 15 numbered ranks ever appear, because the search cannot filter above 十段. Careful when
matching names: 達人, 名人 and 超人 also occur inside **称号** strings (`狸囃子の達人`), so never
look for a rank name outside `.friendDanArea`.

### An empty list, and the shape the rows sit in

An empty list is a normal reading, and each page words it differently — the wiki previously named
only the block list's string:

| Page | Empty text |
|---|---|
| `friend_list.php` | `フレンドが登録されていません。` |
| `mypage_block_list.php` | `対象者が存在しません。` |

Both render as `div#error.contentBox.errorArea` holding `caution_640.png` and the text. Telling an
empty list from a broken page: an empty list keeps its own `<h1>`, its tab menu and the footer
menus, and has `#error`; a real error page has `<h1>エラー</h1>`, a bare table, and none of those.

**`_tckt` lives inside a row, not on the page**, so an empty list carries none at all — its absence
is not a logged-out signal. It is also duplicated into every row with the same value *and* the same
`id="_tckt"`, which is invalid HTML: select by `[name=_tckt]`, never by `#_tckt`. Of the hidden
inputs in a row form, only `taiko_no` is data — `self_url` is the reader's own URL, not the row
subject's.

The same form renders `フォロー解除` on the follow tab and **`フォローする`** on the follower tab,
binding opposite writes. The markup is identical; only the `.buttonLabel` text and the URL say which.

**Rows are `<div>`s placed directly inside a `<ul>`, with no `<li>`.** Any selector assuming
`ul > li` finds nothing — match `.friendArea` directly.

**The three tabs cannot be told apart by their heading**: all three render `<h1>フレンド一覧</h1>`.
Use `#tabBody`'s class (`tabColor1/2/3`), or `friend_list.php`'s unique
`input#friend_type[value=FRIEND]`, which is emitted even when the list is empty.

The sort control is rendered only alongside rows — an empty list has no `.sortForm` at all.

`mypage_block_list.php` is **not** a `.friendArea` page. Its own script names `.friendblocklist` and
`img.pict_player` with a sibling `input[name=taiko_no]` outside any form. The captured page is
empty, so that is read from the site's JavaScript, not observed — a populated block list would
settle it.

## Other players — `user_profile.php?taiko_no=T`

Another card's public page; the friend rows link to it as `./user_profile.php?taiko_no=<12 digits>`.
It carries a `_tckt` and two POST forms, both with an empty `action` (the endpoint comes from
`friend.js`, not the markup): `form[name=friendFollowOn]` with `taiko_no`, `self_url`, `_tckt`, and
`form[name=FriendBlockOn]` with `_tckt`, `taiko_no` and `from_type=1` — the block button.
`from_type` is what `FriendBlockReleaseComp` later reads to decide where to send you back to
(`0` → `mypage_block_list.php`, anything else → `user_profile.php`); it is not posted. Plus links to
that player's `score_list.php` and to `challenge_form.php`.

**Requesting your own taiko number redirects to `mypage_top.php`** (verified 2026-07-26) — there is
no "yourself as others see you" view. Combined with the search excluding yourself, your own dan
never appears as text in your own session; reading your own dan stays with the
[dan pages](Reading-Dan-and-Rankings).

An **open** profile shows almost the same markers the own my-page uses — **almost**, and the
exception costs a parser the whole page. (The markers below were read from one captured other-player
profile; `reference/hiroba-pages/other-player/` now holds **seven**, six of them added 2026-08-09.
None of the seven players is followed by this account — the pages render a `friendFollowOn` form
labelled フォローする — and **four** of them are open anyway (recounted 2026-08-09: three of the six
sampled off the ranking table, plus the earlier `p308` capture), which is the point: the search finds
strangers, and an open profile is readable without any relationship. What a *followed* player's
profile adds, if anything, is still unobserved.)

- `#mydon_area` with title, name, the region line and `太鼓番` as text — but the **dan is an image
  here too** (`imgsrc_danlabel.php?taiko_no=T`); the text form exists only in the list rows.

  **The region line's label is the player's, not the page's.** This page writes `都道府県 ：<県>` for
  a Japanese player and `国・地域 ：<国>` for an overseas one — three of the four open captures give
  a prefecture, the fourth `国・地域 ：オーストラリア`. An earlier version of this line named only
  `国・地域`, which is what my page happens to show for the capture account. Read the value after the
  `：` and infer nothing from which label carried it. Note also the space **before** the colon on the
  region line and none on `太鼓番：`.

  **The nickname's own markup varies between profiles**: on some it is two nested `div`s inside the
  name block, on others the block holds the text directly. Take the block's text whole — a reader
  that descends to a child at a fixed position (which my page's reader does) fails on the flat form.
  Measured over the seven captured profiles.
- The **full `total_score` panel**: `best_rank_score_2..8` and the three crown counts, on the same
  `total_score_image_5` panel. Another player's crown and rank summary is public data.

> **The silver crown count is misspelled on this page.** `user_profile.php` renders it as
> `class="silver_crown_coun total_panel_crown_display"` — **`silver_crown_coun`, no final `t`** —
> while `gold_crown_count` and `donderful_crown_count` beside it are spelled correctly, and my page
> spells all three correctly. A parser written against my page therefore refuses another player's
> profile with a missing-marker failure for a block that is plainly there. Verified 2026-08-09
> against one other player's captured profile.
>
> This is the same class of trap as the list page's two-l `donderfull`, and it is invisible from a
> single account: your own page is spelled right.
>
> *Widened 2026-08-09:* the corpus now holds **three** other-player profiles that carry a score
> panel, and **all three** spell it `silver_crown_coun`, with `gold_crown_count` and
> `donderful_crown_count` correct beside it. Three accounts, one page type — so it is the template,
> not one account's oddity. (The other four captured profiles carry no panel at all: three are
> closed, and the fourth is open with 成績表示 off.)
>
> *Correction, 2026-08-09:* an earlier version of this note also claimed the wrapper classes differ
> (`total_panel_crown_display` here against `total_panel` / `total_panel_c` on my page). **They do
> not.** Both pages use `total_panel_crown_display`, and the whole captured corpus contains only two
> wrapper tokens, `total_panel_crown_display` and `total_panel_display`. The claim came from reading
> a debug tool's truncated output as if it were the full class attribute. Match on the count class
> anyway — but because the count class is the only thing that differs, not because the wrapper does.

A rank count of `0` is ordinary: the sampled player's `best_rank_score_2`, `_3` and `_4` all read
`0` while `_7` and `_8` were in the hundreds.

**The panel counts おに and 裏おに only, minus 双打** — levels 4 and 5 together, not the whole
account, and with double-play charts left out. An earlier version of this paragraph said no level
slice reconciled the numbers; that was wrong twice over, and both reasons are worth knowing: the
comparison had been made by summing the eight genre pages, which double-counts the 195 songs sitting
in more than one genre, and the 3-chart residual that survived that fix was the account's crowned
双打 charts. De-duplicated by chart and with 双打 excluded, the match is exact on all ten figures.
The measurement is on [profile and My Don](Reading-Profile-and-MyDon).

The sampled player's panel says 67 / 910 / 303 (silver / gold / donderful), and their rank buckets
sum to 1280 — exactly equal to their crown total of 1280, because they have no played-but-uncleared
charts at those levels. **Both of those recount from `other-player/user-profile-p308.html`, which is
on disk.** The all-levels comparison, 80 / 1068 / 369, does **not**: it was read from that account's
eight genre pages at capture time and six of the eight were deleted for data minimisation, so what
survives is two genre pages and the panel ([to be verified](To-Be-Verified) carries the same caveat
about the chart sweep). Treat 80 / 1068 / 369 as a recorded observation, not a re-checkable one; the
scope conclusion does not rest on it, because it is settled on this account's own eight pages. That equality is the panel's
structure showing through: rank buckets count charts that carry a rank, crowns count charts that
carry a crown, and the difference between the two is the charts played but not cleared that still
earned one.
- The My Don render, and their 大好きな曲 — **in different markup from my page's**, see below.
- **No medal block** (`.token_name` is absent) — the seasonal medal is not exposed.
- **No お気に入りの曲 folder at all** — the feature is not on this page.
- Buttons: their score list, a challenge form, follow/unfollow, block, and a 段位道場 banner.

> **The 大好きな曲 block is not my page's block.** This costs a parser as much as the misspelling
> above, and it is a separate trap. My page wraps it in `div.favoriteSong` with an `h2` heading, a
> `ul#songList`, and a hidden `input#song_no`. The other player's page has **none of those** — zero
> `div.favoriteSong`, **zero `<h2>` elements on the whole page**, and no song number *in the block*
> (the only `song_no` on the page are the three in the `div#news` links, described below, and they
> name recently played charts, not the favourite):
>
> ```html
> <div class="subtitleFriend"><span class="friendFavoriteOneLabel">大好きな曲</span></div>
> <div class="InfoArea">
>   <ul id="songList">
>     <li class="contentBox songLisrArea<genre>">
>       <div class="songNameArea clearfix">
>         <div class="name"><span class="songName songNameFont<genre>"><title></span></div>
> ```
>
> **The wrapper is what differs; the row inside it is shared verbatim.** From `ul#songList` down —
> `li.contentBox.songLisrArea<genre>` → `div.songNameArea.clearfix` → `div.name` →
> `span.songName.songNameFont<genre>` — the two pages are identical, except that my page's `li` also
> carries `mypageSongListArea`. So a row reader written for one works on the other; what does not
> carry across is everything **around** it, and the song number, which exists only on my page. A
> favourite song read here is therefore **title only** — the same limitation the folder already has
> on my page. The favourite-block table on
> [profile and My Don](Reading-Profile-and-MyDon) describes my page **only**.

Outbound links from this page carry **`&other=1`** — all five of them:
`score_list.php?taiko_no=<T>&other=1`, `dan_top.php?taiko_no=<T>&other=1`, and the three
score-detail links in the news block. Whether the server requires it is unknown; the page always
sends it. **Do not read it as "this is someone else's data"** — your own `history_mynews.php` emits
the same parameter on links to your own charts ([page map](Page-Map#query-parameters-that-matter)).

There is also an undocumented **`div#news` block**: **up to** three rows — *recounted 2026-08-09*,
three on three of the four open profiles and **one** on the fourth (the `other-player/` filenames
carry real taiko numbers, so they are not quoted here), so three is the maximum rather than the
shape, and a reader must not index into it. Each row links
`score_detail.php?song_no=N&level=L&taiko_no=<T>&other=1&mode=0` with the song title, difficulty and
score in the sentence. That is structured, parseable score data about another player sitting on
their profile — worth knowing both as a source and as something to be careful with.

**It is the news-feed template, not a profile-only widget.** *Captured*: `ul.newsThumbList` holding
`li.newslist.clearfix` rows, each with `img.newsli.icon` (the My Don) and `span.newsli.text` (the
sentence, wrapping the link) — the same class structure `history_mynews.php` uses for its ten rows.
Only the inline `style` attributes differ, and inline styles are not selectors. So one reader serves
both, and the **twenty** `newsli icon` My Don images (*recounted 2026-08-09*: ten on `history_mynews.php` and ten across the four open other-player profiles — it said thirteen when only one such profile was on disk) in the whole corpus are exactly these two blocks'
rows (10 on my news feed, plus 3 + 3 + 3 + 1 across the four open profiles). What differs is whose card the `taiko_no` names — which is why `other=1` cannot be
read as an ownership flag.

Two bits of malformed markup here, absent from my page: a doubled quote in the 段位道場 link
(`…&other=1""`), and `id="friendMenu"` coexisting with `id="friendmenu"`, differing only in case.

What it shows depends on that player's プロフィール公開設定 (`open_status`) and 成績表示
(`disp_achievement`) — see [settings](Writing-Settings). A player who never opened their profile
shows very little, and that is the correct, expected result, not a parse failure.

### A closed profile, and what closes with it

**Captured 2026-08-09**, six players sampled off a ranking table — three open, three closed.

A **closed** profile renders a short page (≈9.2–9.5 KB) carrying `※プロフィール非公開`, and with it
goes everything identifying or numeric: **no 太鼓番, no 大好きな曲, no score panel.** An **open** one
(≈12.9–14.5 KB) carries all three. Six for six.

**It closes their score pages too.** `score_detail.php?taiko_no=<a closed player>&song_no=…&level=…`
answers the site's error shell reading **`※プロフィール非公開のため閲覧できません`** — a *fourth*
message body for that shell ([page map](Page-Map)), at status 200 like the rest. The same request for
an open player returns a real detail page.

**And that is what the ranking tables' `.rankingDetailMore` anchor tracks.** The anchor is emitted
exactly for the open players and omitted for the closed ones, on six of six, and the omission is not
the site withholding something — the link would land on the refusal above. The property travels with
the player, not the row or the table. Full working on
[dan and rankings](Reading-Dan-and-Rankings#rankingdetailmores-anchor-tracks-the-other-players-open_status).

**`open_status` and `disp_achievement` are separable, and one player shows it.** One of the three open
players has a readable profile *and* a readable score detail *and* **no `best_rank_score_*` panel at
all**. So the profile can be open with the achievement display off; the anchor follows `open_status`
and ignores `disp_achievement`.

*Six players, one date.* Nothing here enumerates `open_status`'s values — the open/closed split was
read off one string — and no **intermediate** state (friends-only, say) has been observed. This
account follows none of the six, so what a *friend* of a closed player sees is untested.

Their score list is reachable the same way every score page is: `score_list.php?taiko_no=T`. That is
what the `taiko_no` parameter is for, and it is the one place where a fetch pulls another person's
data — keep it to something the user explicitly asked to see.

## The relationship writes

Read from `js/corner/friend.js`; none of them was called. All four take the same body and follow the
[one write pattern](Writing-Data):

| Action | POST | Body |
|---|---|---|
| Follow | `ajax/follow_on.php` | `taiko_no`, `_tckt` |
| Unfollow | `ajax/follow_off.php` | `taiko_no`, `_tckt` |
| Block | `ajax/friend_block_on.php` | `taiko_no`, `_tckt` |
| Unblock | `ajax/friend_block_off.php` | `taiko_no`, `_tckt` |

The block list itself is at `mypage_block_list.php`. It is read-only in the sense that the page
writes nothing by itself; its rows carry unblock buttons. **The captured list is empty and carries
zero `_tckt`**, so where the token sits on a populated one is unobserved — `friend.js` reads it as
`$(this).siblings('input[name="_tckt"]')`, i.e. per row, the same as the relationship lists. An
earlier version of this line said the token was present; do not build the unblock call on that
assumption, because the write it would send lands on **another person's** relationship with you and
`friend.js` navigates away whatever the result says. Get a populated capture first.

The empty page reads `対象者が存在しません。`

Each of these changes another person's experience of you, so they are the writes to be most
conservative with: only on an explicit user action, one call per action, never as part of a sync.

Open questions about this page are collected in [To be verified](To-Be-Verified).
