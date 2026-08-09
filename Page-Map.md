# Page map

Every Hiroba endpoint we know of, with what it is for. Read pages return HTML we parse; write pages
are edit forms whose POST goes to an `ajax/*.php` endpoint (see [Writing data](Writing-Data)).

This is an inventory, not a specification. Nothing in the code is generated from it: as of
2026-08-09 `packages/core/src/` holds DOM parsers, models, the dan-image readers and the result
types, and **no HTTP layer at all** — no URL builders, no base-URL constant, no endpoint table. So
this page is where a URL gets written down, and the only thing keeping it honest is the evidence
column.

## How to read the evidence column

Rows differ enormously in how well they are known, so every row says so. In descending strength:

| Marker | Means |
|---|---|
| **capture** | A saved page for this URL sits in `reference/hiroba-pages/`. Re-checkable offline |
| **live** | Opened in a logged-in session and read on the spot; no artifact was kept |
| **linked** | Never opened. It appears as an `href` or a handler target inside a page that *was* captured, so the URL is real; what it returns is unknown |
| **JS** | Named only inside `js/corner/*.js`. The site would send this; nothing says what comes back |

Captures were taken on four days — 2026-07-24, 07-26, 08-08 and 08-09 — and a few pages have more
than one. Where the date matters (a page that changed, or a claim about a moment) it is stated in
the row.

`BASE_URL` = `https://donderhiroba.jp`, and everything below is relative to it **except the My Don
art**, which is served from `img.taiko-p.jp` — see the image section.

## Session

| Page | URL | Returns | Evidence |
|---|---|---|---|
| Login | `login.php` | Where a page bounces when the session is gone — *observed* on `mypage_top.php` (captured), and on `user_profile.php` and `user_search.php` ([authentication](Authentication-and-Accounts)). Assumed site-wide; three pages is what was measured. The logged-out body carries a GET form to `login_process.php` | capture (as the body `mypage_top.php` returns logged out) |
| Card select | `login_select.php` | Cards under the BNID; also the POST target to pick one | live (screenshot only — see [Authentication](Authentication-and-Accounts)) |
| Add a card | `card_add.php` | Only reachable from the card-select flow — opened directly it lands on `card_complete.php?result=10001` (registration failed) | live |
| Logged-in home | `index.php` | Announcements, the profile block, the menus | capture (08-09) |
| Logout | `logout.php` | Ends the session. `js/corner/logout.js` confirms it: a `confirm('ひろばを出ますか？')` then `location.href='./logout.php'` | linked + JS |

## Read pages

| Page | URL | Returns | Evidence |
|---|---|---|---|
| Profile / my page | `mypage_top.php` | Nickname, title, region, dan label, score summary, My Don, favourite songs | capture ×3 (07-24, 08-08, 08-09) |
| My Don costume | `mypage_kisekae.php` | Costume slots 1–5, colours, preview image | capture |
| Score list | `score_list.php?genre=1..8[&taiko_no=T]` | All songs × all levels for one genre; no pagination | capture, all eight genres |
| Score detail | `score_detail.php?song_no=S&level=L[&genre=G][&taiko_no=T]` | One chart's full record | capture ×3 (played, not played, cross-check) |
| Rankings | `rank_list.php?genre=G&taiko_no=T&rank=1\|2\|3` | Japan / prefecture / world. **`taiko_no` is required** | capture (`rank=1`; the bare-parameter error too) |
| Ranking of one chart | `rank_detail.php?song_no=S&level=L&genre=G&taiko_no=T&rank=1\|2\|3` — and, once you are on it, `&area=0` and `&page=N` | The actual table: position, name, score. The three inbound and outbound shapes differ and none is a superset: `rank_list.php`'s links carry `taiko_no` and **no** `area`; `score_detail.php`'s link carries `taiko_no` **and** `area=0`; the page's own tab and paging links carry `area=0` and **drop** `taiko_no`. *Captured*, counted across the three ranking captures and the three score-detail ones | capture ×3 |
| Dan board | `dan_top.php` | 19 dan panels; only the first 15 link onward — the capture holds exactly 15 `dan_detail.php` links | capture |
| Dan detail | `dan_detail.php?dan=1..15` | One dan's page, with a `スコア更新日時` timestamp. **`dan` is required**; 16–19 have no page | capture (dan 1, 9, 15; plus 16, 19 and bare as errors) |
| History — news | `history_mynews.php` | Recent events as sentences | capture (08-09) |
| History — titles | `history_gettitle.php` | Titles obtained, with approximate dates | capture (08-09) |
| History — songs | `history_recent_score.php` | Recently played songs with count blocks; paginated | capture ×3, including page 2 |
| Rewards menu | `reward_top.php` | Links to the five catalogues. The only reward page with no ↻ | capture |
| Rewards | `reward_kisekae.php[?type=2..5]`, `reward_title.php?type=0\|1`, `reward_song.php`, `reward_tone.php`, `reward_ura.php` | What is owned and how the rest is obtained | capture ×6 |
| Other player | `user_profile.php?taiko_no=T` | Another card's public page | capture ×1 |
| Friends | `friend_list.php`, `friend_wait_list.php[?order_type=0-3]`, `friend_request_list.php` | Mutuals / following / followers | capture ×3 |
| Block list | `mypage_block_list.php` | Blocked players (the captured one is empty) | capture |
| Player search | `user_search.php` | GET form: `keyword`, `area_id`, `dan_id`, `friend_id`, `exec` | capture (a results page) |
| Competitions | `compe_top.php`, `compe_list.php`, `challenge_history.php` | Tournaments and challenge letters — see [Competitions and challenges](Competitions-and-Challenges) | capture ×3 (08-09) |
| Challenge form | `challenge_form.php` | Send a challenge letter. Linked from `compe_top.php`'s 挑戦状を送る button | live (read once, no capture) |
| Competition create form | `compe_form.php` | Where `compe_top.php`'s 大会を作る button sends you, after three client-side checks | linked (never opened) |
| Song picker | `select_song.php[?genre=1..8]` | **Inside the favourite write flow, not a catalogue.** Opened bare it redirects to `index.php`; the way in is the `form_data.php` handoff, and every song links back with `session_flg=1`, which stages state. Read songs from `score_list.php` instead | live — and note `select_song.php` occurs in **no** capture. What is captured is the `form_data.php` handoff, in the six pages that reach the picker (both favourite editors, the three my-page captures and `compe_list.php`) |
| Announcements | `message.php?id=<n>` | One notice. `index.php` links six of them plus `message_list.php` (以前のお知らせ) for the archive; the logged-out page links the same notices as `message_sp.php?id=<n>` | linked (all three; none opened) |
| Rewards / campaign | `campaign_top.php?campaign_id=<n>` | Opened bare it returns パラメータが不正です. `index.php` links `campaign_id=41` | capture (the bare error) + linked (the real form) |
| FAQ / terms / about | `other_faq.php[?category=<n>&answer=<n>]`, `other_agreement.php`, `other_about.php` | Static, in the sense of carrying no account data — the FAQ does take parameters, see below. On the logged-out page `other_about.php` is reached from an **image banner with an empty `alt`** (`don_nani_banner_640.png`), captioned `ドンだーひろばで出来ることを紹介するよ！` in a sibling `<div>`; there is no anchor text to match on | capture (`other_faq.php`) + linked (the other two) |

Errors come as one page shape — heading `エラー`, a bare `<table>` in `#content`, `caution_640.png`,
no `#login_form` — with **three** known bodies:

| Message | Means | Triggered by | Evidence |
|---|---|---|---|
| `パラメータが不正です。` | a missing or invalid parameter | `rank_list.php` without `taiko_no`, `dan_detail.php` bare, `campaign_top.php` bare | capture ×3 |
| `指定されたページは存在しません。` | the page or the value does not exist | `dan_detail.php?dan=16` and `?dan=19` — byte-identical apart from the per-response GTM nonce; `mypage_comment.php` | capture ×2 + live |
| `リクエストされたページは存在しません。` | the request was refused — **not** a missing page, despite the wording | a POST to `ajax/update_score.php` with the **`X-Requested-With` header omitted** | **executed** 2026-08-09, 200, `text/html; charset=utf-8`, 2296 bytes |

The third is new on two counts, and both matter for where a client expects this shell to turn up.
It is the **first error-shell response ever seen from an ajax endpoint** rather than a page GET — so
the shell is not a property of the HTML pages, it is what the site serves whenever it declines to
route a request. And it is the **first triggered by a header** rather than by a parameter, so the
shell can arrive for a request whose URL and body are entirely correct. Full account in
[writing data](Writing-Data).

Recognise the shape rather than treating it as "page removed". The bodies do distinguish the cases —
"bad request", "nothing there", and now "refused" — but there is no reason to believe three is the
ceiling, so key a detector on the **shell**, and read the message only to explain what happened.

**A fourth shape is not the site's shell at all.** `ajax/update_player.php` answers a plain Apache
404 — `404`, `text/html; charset=iso-8859-1`, 220 bytes, `<h1>Not Found</h1>`, no Japanese, no site
chrome (*executed* 2026-08-09). That is the web server answering below the application, and it means
the URL does not exist; the shell above means the URL exists and said no. See
[refreshing data](Refreshing-Data) for the two side by side.

## Generated images

| URL | Keyed by | Evidence |
|---|---|---|
| `imgsrc_dani.php?taiko_no=T&dan=N&img=0` | the card and the dan | capture (referenced by `dan_top.php`) + the PNGs were fetched |
| `imgsrc_danlabel.php?taiko_no=T` | the card | capture + fetched |
| `imgsrc_titleplate.php[?taiko_no=T]` | the card — **bare on your own my-page**, with `taiko_no` on someone else's | capture (referenced only) |
| `imgsrc_tokenplate.php?id=<hex>` | an opaque id printed in the page | capture (referenced only) |
| `imgsrc_kisekae.php?cos=N&type=T` | **not the card** — a costume item and its slot. No taiko number appears in it, and `mypage_kisekae.php` and `reward_kisekae.php` reference the identical URLs | capture (referenced only) |
| `https://img.taiko-p.jp/imgsrc.php?v=&kind=mydon&fn=mydon_<taiko_no>` | the card | capture (referenced only) |

Four things to keep straight.

**The My Don art is off-host.** Every capture that shows a My Don renders it as
`src="https://img.taiko-p.jp/imgsrc.php?v=&kind=mydon&fn=mydon_<taiko_no>"` — 75 `<img>` tags across
the corpus, and that one URL shape is the only one any of them uses.

**The class on those 75 tags is not one class, and mostly there is none.** Counted:

| `class` on the `<img>` | Count | Where |
|---|---|---|
| *no class attribute at all* | 56 | the search results (20), the three ranking details (10 each), the three score detail pages (1 each), the follower list (2) and the follow list (1). The **friend** list is captured empty and carries none |
| `newsli icon` | 13 | `history_mynews.php` (10) and the `div#news` block on another player's profile (3) |
| `customd_mydon` | 6 | my-page (×3 captures), `index.php`, `dan_top.php`, another player's profile |

So `img.customd_mydon` finds the *portrait* — the one large render a profile-style page leads with —
and finds nothing at all on the pages that carry 56 of the 75. Select by the surrounding
block instead (`.friendMydonImgArea img` on a list row — see
[Friends and players](Friends-and-Players)), or by `img[src*="kind=mydon"]`, and treat
`customd_mydon` as one page's decoration rather than the marker.

There is **no `imgsrc_mydon.php` in any capture.** That name exists only in `js/corner/mydon.js`,
where `attrMydonImageSrc` builds `imgsrc_mydon.php?face=&body=&limb=&cos1=…&cos5=` — a live *preview*
while you are editing a costume, built from the form's current values rather than from a taiko
number. So the two are different endpoints doing different jobs, and a client that wants a player's
My Don wants the `img.taiko-p.jp` one. Read the URL off the page rather than composing it.

**Whether these need a session is untested.** Every image this project has ever fetched went through
`tools/edge-capture/fetch-image.mjs`, which fetches from inside a logged-in page. Nothing on disk
says what any of them returns without a cookie. The `img.taiko-p.jp` URL is a separate case only in
that a `donderhiroba.jp` cookie would not be sent to another host at all — it has still never been
fetched by us.

`imgsrc_dani` and `imgsrc_danlabel` carry state that exists **nowhere in the HTML**: what the plate
and label say has to be read out of the pixels ([Dan and rankings](Reading-Dan-and-Rankings)).

## Write edit pages and their ajax targets

`_tckt` is **not a page-level property.** It is emitted roughly once per thing the page lets you
change, so a page's token count tracks how many actions it offers, and a page with nothing to act on
usually carries none — even when it has a ↻ button. "Roughly", because not every token sits in a
form: the first and last rows below are both tokens outside one. Counted across the captures
(`input[name="_tckt"]`, all 59):

| Page | `_tckt` inputs |
|---|---|
| `mypage_top.php` | 3, all the same value — one in `div.mypage_menu` (outside any form), one in the 大好きな曲 form, one in the rename dialog |
| `score_list.php?genre=N`, `mypage_kisekae.php`, the two favourite editors, the two title editors, `mypage_other_setting.php` | 1 each |
| `friend_list.php` (empty list) | **0** |
| `friend_wait_list.php` (1 row) | 1 |
| `friend_request_list.php` (2 rows) | 2 — same value, repeated per row |
| `user_profile.php` | 2 |
| `score_detail.php`, `index.php`, the history pages, the reward catalogues, `reward_top.php`, `compe_top.php`, `compe_list.php`, `challenge_history.php`, `mypage_block_list.php` (empty), `user_search.php`, the dan and ranking pages, `other_faq.php`, the logged-out page, and all five error shells | 0 |
| **another player's** `score_list.php?…&taiko_no=T` | **1** — the counterexample |

That last row is the exception to the rule the table is built on. A score list you are merely looking
at offers nothing to change, and it still ships a token — the same one your own genre pages carry,
emitted by the same template regardless of whose scores it is rendering. So the count is a good
*heuristic* for "how many things does this page let me do", and not a rule. Read the token from the
form you are about to submit, never from the page.

So "take the token from a page that has one" still holds, but pick the page by what it *offers*, not
by where the user happens to be. `mypage_top.php` and any score list are the reliable sources. See
[Refreshing data](Refreshing-Data) for the pages that show a ↻ they cannot actually use.

| What you change | Edit page (GET, for `_tckt`) | POST target | Evidence |
|---|---|---|---|
| Title | `mypage_title_edit.php` | `ajax/check_ip_title.php`, then `ajax/change_mydon_profile.php` (`mode=title`, field `newTitle`) | capture + executed |
| Title parts | `mypage_titleparts_edit_sp.php` | `ajax/change_mydon_profile.php` (`mode=titleparts`, fields `newTitle1/2/3`) | capture + executed |
| Donder name | the `#dialog` form on `mypage_top.php` | `ajax/change_mydon_profile.php` (`mode=name`) | capture + executed |
| My Don costume / colours | `mypage_kisekae.php` | `ajax/check_ip_kisekae.php` then `ajax/change_mydon.php` | capture + executed |
| Costume wardrobe (きせかえタンス) | `mypage_kisekae.php` | `mypage_kisekae_favorite_save.php?cos1=…&cos5=` — a plain GET navigation, not an ajax call | linked (the page itself was never opened) |
| Game & profile settings | `mypage_other_setting.php` | `ajax/mypage_other.php` | capture + executed |
| 大好きな曲 | `portal_favorite_song_select.php` (+ `?song_del=1` to clear) → picker → back with `session_flg=1` | `ajax/mypage_song.php` | capture + executed |
| お気に入り 30 | `favorite_song_select.php?init=1` to load current; **adding** a song is a POST to `form_data.php` with `list_type=song` and `favorite_param=song_no_N` (the slot rides in the body, not the query); **removing** one is a GET to `favorite_song_select.php?session_flg=1&song_no=S` | `ajax/myfavorite_song.php`, body `song_no_1…30` + `_tckt` (only what was staged) | capture + executed |
| My comment | `mypage_comment.php` — **gone**, see below | the form's own action | JS |
| Follow / block | the friend lists | `ajax/follow_on.php`, `follow_off.php`, `friend_block_on.php`, `friend_block_off.php` | capture + JS (never executed — they affect other people) |
| Challenges | `challenge_form.php` | `ajax/challenge_send.php`, `challenge_respond.php`, `challenge_cancel.php` | JS (never executed) |
| Competitions | `compe_form.php` to create, `compe_list.php` and `compe_top.php` to enter | `ajax/compe_create.php`, `compe_entry.php`, `compe_cancel.php`, `compe_cancel_create.php` | JS (never executed) |
| Refresh from the arcade | any page with the ↻ icon | `ajax/update_score.php` — and **only** that one | capture + executed |
| Add a card | `card_add.php` | itself (`accessCode` + `_tckt`) | live |

`ajax/update_player.php` is deliberately absent from that table. `update.js` ships a plugin that
posts to it, but no page binds the plugin, and an **executed** POST (2026-08-09) answers a plain
Apache 404 — the response is on record now, not a live-session recollection. See
[Refreshing data](Refreshing-Data).

## The site's own JavaScript

Where the endpoints and their fields are declared. **Ten** files are saved under
`reference/site-js/`, all of them `js/corner/*`. Two further site-written scripts are loaded by
captured pages and have never been fetched: `js/common.js` (54 of the 59 captures — everything but
the five error pages) and `js/corner/other_faq.js` (one page). Everything else the captures load is a
library or a widget rather than a place where a Hiroba endpoint is declared, which is why none of it
is kept. That is the whole remainder, counted over all 59: `js/jquery-3.6.3.min.js` (59), the
off-host `bandainamco-am.co.jp/assets/js/bnamFooter_pd_w.js` (59), the off-host and
conditionally-loaded `ie7-js …/IE9.js` (59), `js/jquery/jquery.cookie.js` (11),
`js/jquery/jquery.autopager-1.0.0.min.js` (11), `js/jquery/jquery-ui.min.js` (10),
`js/jquery.touchSwipe.min.js` (1) and `film_roll_0.1.16/jquery.film_roll.min.js` (1).

| File | Covers | On disk |
|---|---|---|
| `js/corner/update.js` | The ↻ refresh, all three plugins — [Refreshing data](Refreshing-Data) | yes |
| `js/corner/mydon.js` | Costume, the two favourite-song flows, my comment | yes |
| `js/corner/dialog.js` | The rename dialog and the shared result codes | yes |
| `js/corner/title.js` | The title `<select>` page (`mypage_title_edit.php`) and its result codes | yes |
| `js/corner/setting.js` | `settingComp` — the settings form's serialise-and-append | yes |
| `js/corner/friend.js` | Follow and block | yes |
| `js/corner/battle.js` | Challenges and competitions — nine plugins, seven endpoints | yes |
| `js/corner/score.js` | Score-page interactions | yes |
| `js/corner/logout.js` | The ひろばを出る confirm | yes |
| `js/corner/title_parts.js` | The title-parts composer. Loaded by `mypage_titleparts_edit_sp.php` | yes |
| `js/corner/other_faq.js` | The FAQ accordion. Loaded by `other_faq.php` | **no** |
| `js/common.js` | Shared helpers, loaded by every content page | **no** |

`logout.js` is loaded by 51 of the 59 captures. The eight without it: `index.php`, which inlines the
identical `confirm('ひろばを出ますか？')` as an `onclick` instead; `other_faq.php`, which loads
`other_faq.js` and nothing else from `js/corner/`; and the five error pages plus the logged-out page,
which load no `js/corner/*` at all. (`campaign_top.php` is one of those five — the only capture of it
is its bare-parameter error.)

## Query parameters that matter

- `genre` — 1–8. The 8 song genres. Fetch each list page separately.
- `level` — 1 easy, 2 normal, 3 hard, 4 oni, 5 ura-oni. The list exposes **all five**, not only the
  4/5 the bookmarklet took. Ura (5) is a **separate entry**, not a variant of oni.
- `song_no` — the song id.
- `taiko_no` — target a specific card; omit to use the current active card. Required by `rank_list`.
- `rank` — 1 Japan, 2 prefecture, 3 world.
- `dan` — 1–19, 五級 through 達人; only 1–15 have a detail page.
- `type` — the catalogue tab. `reward_kisekae.php` was captured bare and links `?type=2` あたま,
  `?type=3` からだ, `?type=4` メイク, `?type=5` ぷちキャラ — the four tabs it is *not* showing. The
  bare page is the きぐるみ tab, which is slot 1 in the costume form's own order, so `?type=1` is the
  obvious spelling; that value has not been requested. `reward_title.php?type=0` is 称号 and `?type=1` is 称号パーツ,
  both captured.
- `order_type` — the friend lists' sort.
- `campaign_id` — required by `campaign_top.php`.
- `session_flg=1` — marks a return from the song picker; it stages state rather than reading it.
- `page` — 1-based pagination. Used by `history_recent_score.php`, `history_mynews.php`,
  `rank_detail.php` and `user_search.php`, and by nothing else in the captures. `score_list.php` has
  no pagination at all.
- `area` — appears on `rank_detail.php` and `score_detail.php` links, always as `area=0` in every
  capture. What another value does is unknown; it has never been requested.
- `other=1` — **not a marker that the target is someone else's data**, despite the name. It is on
  all five outward links of the captured other-player profile (`score_list.php`, `dan_top.php`, and
  three `score_detail.php` links in its news block) — but *captured*, it is also on **all eight**
  `score_detail.php` links of your **own** `history_mynews.php`, where the `taiko_no` in the link is
  your own card. Both blocks are the same `li.newslist` / `img.newsli.icon` markup, so the parameter
  travels with that template rather than with whose data it is. A client must not read it as an
  ownership flag. Whether the server needs it is unknown; those pages always send it. See
  [Friends and players](Friends-and-Players).
- `mode=0` — rides alongside `other=1` on every one of those `score_detail.php` links (11 across the
  two pages), and alongside `area=0` on the three `.rankingDetailMore` links out of `rank_detail.php`.
  `0` is the only value in any capture and no other value has been requested.

## Not covered here

`mypage_comment.php` (マイコメント) returned 指定されたページは存在しません when it was opened in a
live session — the feature is gone from the site. Both halves of it still ship: `mypage_top.php`
carries an inline handler that sends `.mycommentButton` to that URL, and `js/corner/mydon.js` still
carries the `mycommentComp` submit handler with its own result codes. Neither has anything behind it.

`challenge_detail.php?challengeid=<n>` is named in `battle.js` as where an accepted challenge lands.
It has never been opened and no capture links it.

Open questions about this page are collected in [To be verified](To-Be-Verified).
