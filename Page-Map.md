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
| Card select | `login_select.php` | Cards under the BNID; also the POST target to pick one — body is `id_pos` + `mode=exec`, and that form carries **no `_tckt`** | **captured** 2026-08-09 |
| Add a card | `card_add.php` | Its **form is captured** — it is hosted on `login_select.php`: `accessCode` (exactly 20 chars, no separators) + `_tckt`. That it is only reachable from the card-select flow, and that opened directly it lands on `card_complete.php?result=10001`, is still **live only** — `card_complete.php` is in no capture | form captured, flow live |
| Logged-in home | `index.php` | Announcements, the profile block, the menus | capture (08-09) |
| Logout | `logout.php` | Ends the session. `js/corner/logout.js` confirms it: a `confirm('ひろばを出ますか？')` then `location.href='./logout.php'` | linked + JS |

## Read pages

| Page | URL | Returns | Evidence |
|---|---|---|---|
| Profile / my page | `mypage_top.php` | Nickname, title, region, dan label, score summary, My Don, favourite songs | capture ×3 (07-24, 08-08, 08-09) |
| My Don costume | `mypage_kisekae.php` | Costume slots 1–5, colours, preview image | capture |
| Score list | `score_list.php?genre=1..8[&taiko_no=T]` | All songs × all levels for one genre; no pagination | capture, all eight genres |
| Score detail | `score_detail.php?song_no=S&level=L[&genre=G][&taiko_no=T]` | One chart's full record — on another player's page, four counts fewer on the one capture (one player, 2026-08-09; whether that is the page's rule, that player's setting or the request's missing `other=1&mode=0` is not known — [score detail](Reading-Score-Detail#another-players-page)). Also takes `mode` and `area`, both undocumented: `mode` has only ever been `0`, but `area` carries `0` or a prefecture id on the 24 「自己成績へ」 links out of `rank_detail.php` — `0`, `13`, `19`, `21`, `24`, `26`, `27`, `29` and `47` (*recounted 2026-09-26*; this cell used to say both were only ever `0`) | capture ×8 — played ×2, never played, **played-but-uncleared ×2**, logged out, another player's, and a closed player's error shell |
| Rankings | `rank_list.php?genre=G&taiko_no=T&rank=1\|2\|3` | Japan / prefecture / world. **`taiko_no` is required**. At `rank=2` it carries no banner at all and lists the same 181 songs as `rank=1` | capture ×2 (`rank=1`, `rank=2`; the bare-parameter error too) |
| Ranking of one chart | `rank_detail.php?song_no=S&level=L&genre=G&taiko_no=T&rank=1\|2\|3` — and, once you are on it, `&area=<1-47>` and `&page=N` | The actual table: position, name, score. The three inbound and outbound shapes differ and none is a superset: `rank_list.php`'s links carry `taiko_no` and **no** `area`; `score_detail.php`'s link carries `taiko_no` **and** `area=0`; the page's own tab and paging links carry `area` and **drop** `taiko_no`. *Captured*, counted across the ranking captures and the score-detail ones | capture ×16 — all three `rank` values, a last page, an over-range `page`, an over-range `area`, and a chart with no table |
| Dan board | `dan_top.php` | 19 dan panels; only the first 15 link onward — the capture holds exactly 15 `dan_detail.php` links | capture |
| Dan detail | `dan_detail.php?dan=1..15` | One dan's page, with a `スコア更新日時` timestamp. **`dan` is required**; 16–19 have no page — **all four probed**, not two | capture (dan 1, 9, **14**, 15; plus **16, 17, 18, 19** and bare as errors) |
| History — news | `history_mynews.php[?page=N]` | Recent events as sentences, **ten to a page**; paginates, and an over-range `page` clamps to page 1 | capture ×4 — pages 1 (×2), 2, and `page=99999` (which is page 1 again) |
| History — titles | `history_gettitle.php` | Titles obtained, with approximate dates | capture (08-09) |
| History — songs | `history_recent_score.php[?page=N]` | Recently played songs with count blocks; paginated, five to a page. **The last real page is 200**; `page≥201` clamps to page 1 | capture ×13 — pages 1 (three dates), 2–10, **30** and **50**; every one five rows with a live `rel="next"` |
| Rewards menu | `reward_top.php` | Links to the five catalogues. The only reward page with no ↻ | capture |
| Rewards | `reward_kisekae.php[?type=1..5]`, `reward_title.php?type=0\|1`, `reward_song.php`, `reward_tone.php`, `reward_ura.php` | What is owned and how the rest is obtained. **`reward_kisekae.php?type=1` is the bare page** (*executed*: identical response) | capture ×7 |
| Other player | `user_profile.php?taiko_no=T` | Another card's public page — or a short 非公開 page if they closed it | capture ×19 (eleven open, eight closed; 2026-08-09) |
| Friends | `friend_list.php`, `friend_wait_list.php[?order_type=0-3]`, `friend_request_list.php` | Mutuals / following / followers | capture ×3 |
| Block list | `mypage_block_list.php` | Blocked players (the captured one is empty) | capture |
| Player search | `user_search.php[?exec=1&…&page=N]` | GET form: `keyword`, `area_id`, `dan_id`, `friend_id`, `exec`. **20 rows a page**; the only page link is "next" and it **drops `friend_id`**; an over-range `page` clamps to page 1; a search with no filter at all returns no result section | capture ×9 — `dan_id` ×2 pages, `area_id` ×3, an over-range page, and three no-filter pages; plus ×5 exact-number searches under `other-player/` |
| Competitions | `compe_top.php`, `compe_list.php`, `challenge_history.php` | Tournaments and challenge letters — see [Competitions and challenges](Competitions-and-Challenges) | capture ×3 (08-09) |
| Challenge form | `challenge_form.php` | Send a challenge letter. Linked from `compe_top.php`'s 挑戦状を送る button | live (read once, no capture) |
| Competition create form | `compe_form.php` | Where `compe_top.php`'s 大会を作る button sends you, after three client-side checks | linked (never opened) |
| Song picker | `select_song.php[?genre=1..8]` | **Inside the favourite write flow, not a catalogue.** Opened bare it redirects to `index.php`; the way in is the `form_data.php` handoff, and every song links back with `session_flg=1`, which stages state. Read songs from `score_list.php` instead | live — and note `select_song.php` occurs in **no** capture. What is captured is the `form_data.php` handoff, in the six pages that reach the picker (both favourite editors, the three my-page captures and `compe_list.php`) |
| Announcements | `message.php?id=<n>` | One notice. `index.php` links six of them plus `message_list.php` (以前のお知らせ) for the archive; the logged-out page links the same notices as `message_sp.php?id=<n>` | linked (all three; none opened) |
| Rewards / campaign | `campaign_top.php?campaign_id=<n>` | Opened bare it returns パラメータが不正です. `index.php` links `campaign_id=41` | capture (the bare error) + linked (the real form) |
| FAQ / terms / about | `other_faq.php[?category=<n>&answer=<n>]`, `other_agreement.php`, `other_about.php` | Static, in the sense of carrying no account data — the FAQ does take parameters, see below. On the logged-out page `other_about.php` is reached from an **image banner with an empty `alt`** (`don_nani_banner_640.png`), captioned `ドンだーひろばで出来ることを紹介するよ！` in a sibling `<div>`; there is no anchor text to match on | capture (`other_faq.php`) + linked (the other two) |

Errors come as one page shape — heading `エラー`, a bare `<table>` in `#content`, `caution_640.png`,
no `#login_form` — with **four** known bodies:

| Message | Means | Triggered by | Evidence |
|---|---|---|---|
| `パラメータが不正です。` | a missing or invalid parameter | `rank_list.php` without `taiko_no`, `dan_detail.php` bare, `campaign_top.php` bare | capture ×3 |
| `指定されたページは存在しません。` | the page or the value does not exist | `dan_detail.php?dan=16` / `17` / `18` / `19`; `rank_detail.php` with `area=48`; `rank_detail.php` for a chart that does not exist (`song_no=1521&level=5`, a song with no ura); `mypage_comment.php` | capture ×6 + live (`mypage_comment.php` is the live one) |
| `リクエストされたページは存在しません` (no trailing `。`) | the request was refused — **not** a missing page, despite the wording | a POST to `ajax/update_score.php` with the **`X-Requested-With` header omitted** | **executed** 2026-08-09, 200, `text/html; charset=utf-8`, 2296 bytes |
| `※プロフィール非公開のため閲覧できません` | that player has their profile closed | `score_detail.php?taiko_no=<a player whose `open_status` is closed>` | capture, 2026-08-09 |

The third was new on two counts when it arrived, and both still matter for where a client expects
this shell to turn up. It is the **first error-shell response ever seen from an ajax endpoint** rather
than a page GET — so the shell is not a property of the HTML pages, it is what the site serves
whenever it declines to route a request. And it is the **first triggered by a header** rather than by
a parameter, so the shell can arrive for a request whose URL and body are entirely correct. Full
account in [writing data](Writing-Data).

The fourth adds a third reason a shell can arrive: **the request was fine and the answer belongs to
someone who said no.** That one is not a client bug and must not be retried
([friends and players](Friends-and-Players)).

Recognise the shape rather than treating it as "page removed". The bodies do distinguish the cases —
"bad request", "nothing there", "refused" and "not yours to see" — but there is no reason to believe
four is the ceiling, so key a detector on the **shell**, and read the message only to explain what
happened.

> **Match on the shell, never on the size and never on the status** — then read the message to say
> *which* mistake it was. (This line used to open "match on the message", which contradicted the
> paragraph directly above it and is the half a client must not build its detector on.)
> All four are HTTP **200**.
> The four bodies weigh 2296 / 2316 / 2331 / 2343 bytes — the two largest are **12 bytes apart**, so
> a length test is a coin flip.
> **Two tokens vary per response, and neither of them moves the length.** The Google Tag Manager
> `nonce` is **13 characters in every one of the 140 captures** (286 occurrences; the site renders it
> unquoted in some pages and quoted in others), and the stylesheet's deploy stamp
> `css/style.css?dt=` is always 14 digits. So repeated fetches of the *same* shell **are** the same
> length and are **not** byte-identical — which is the trap, because a length test then looks stable
> and is really only distinguishing four messages a dozen bytes apart.
> *(This passage previously said the nonce "moves the length". It does not, and the corpus shows it
> directly: three `パラメータが不正です。` shells with three different nonces are all exactly 2316
> bytes, and six `指定されたページは存在しません。` shells with six different nonces and **three**
> different `?dt=` values are all exactly 2331.)*
> Once the nonce **and** the `?dt=` are discounted the ten shells are byte-identical within a
> message: all six 指定された shells reduce to the same bytes, and so do the three
> `パラメータが不正です。` ones — `dan-detail-noparam.html`, `rank-list-noparam.html` and
> `campaign-top.html`, three triggers across three pages — which is what makes the shell site-wide
> rather than per-page. The `?dt=` split does **not** follow the page: among the six 指定された shells
> `dan-detail-16`/`-19` carry `…100000`, `dan-detail-17`/`-18` carry `…220000` and the two
> `rank_detail.php` ones carry `…180000`, so it tracks *when the capture was taken*, not which page
> served it. Discount both tokens before comparing two captures, or compare the message and the shape
> instead.
> *(Re-derived from the **ten** shell captures 2026-08-09: three `パラメータが不正です。` at 2316
> bytes, six `指定されたページは存在しません。` at 2331, one `※プロフィール非公開…` at 2343.)*

### The other container: `div#error.contentBox.errorArea`

**A failure detector keyed on the shell is necessary and not sufficient.** The shell above is how the
site refuses to *route* a request. It has a sibling that this map had never stated as one thing: an
**in-page notice box** that appears on a page which rendered perfectly well and simply has nothing to
show. It is a different element in a different place, and the shell detector sails straight past it.

```html
<div id="error" class="contentBox errorArea">
  <img src="image/sp/640/caution_640.png" …> <the message></div><!-- #error -->
```

Recounted across the whole capture corpus, **seven** distinct messages ride in it:

| Message | Where | Captures |
|---|---|---|
| `ランキングデータがありません` | `rank_detail.php` with a table that has no rows — **new 2026-08-09** | 4 |
| `1文字以上、または検索条件をどれかひとつ入れてドン！` | `user_search.php?exec=1` with every filter empty | 3 |
| `検索結果に該当するプレイヤーがみつからなかったドン！` | `user_search.php` matching nobody | 2 |
| `未プレイまたは同期中です。プレイ済みの場合は同期して下さい。` | `score_detail.php` for a chart never played | 1 |
| `フレンドが登録されていません。` | an empty `friend_list.php` (with `style="border: none;"` on the div) | 1 |
| `対象者が存在しません。` | an empty `mypage_block_list.php` | 1 |
| `まだ対戦していないドン！` | an empty `challenge_history.php` | 1 |

Every one of these arrives at **200** with the page's own `<h1>`, tab menu, banners and footer nav
intact — nothing like `<h1>エラー</h1>` and a bare `<table>`. Some are the site saying "empty", one is
it saying "your input was wrong", and the ranking one is new enough that nobody was looking for it.

**So a client needs two checks, and they answer different questions.**

| | `<h1>エラー</h1>` shell | `div#error.contentBox.errorArea` |
|---|---|---|
| What happened | the request was not served | the page was served and holds nothing |
| Page furniture | gone — bare `<table>` | intact |
| How to detect | the shell (heading + bare table + no `#login_form`) | **the absence of the rows you came for** — `ul.rankingDetailArea`, `.friendArea`, `img.crown` |
| What the message is for | explaining which mistake | explaining why it is empty |

**Detect the empty case on the missing data, not on this container either** — the container is the
explanation, not the test.

**And be exact about which selector false-positives, because the loose phrasing has already been
mis-copied.** `mypage_top.php` emits a **class-only** `div class="contentBox errorArea"` with **no
`id` at all**, always empty, immediately above `#renameFormArea` — three captures (`profile.html`,
`profile-2026-08-08`, `profile-2026-08-09`), and `id="error"` occurs **zero** times in each. So
`.errorArea` matches something meaningless on my page; `#error` does not. An earlier version of this
line said "`#error` is also emitted empty on `mypage_top.php`", and the skill copied it as "never test
for `#error` itself" — advice that steers a reader off the one selector that is actually safe. Either
selector is still the wrong *test*; the point is that the class is wrong in a second way.

**The family is four, not two — this page kept calling `#error` "the other container".** *Counted
2026-08-09 over all 140 captures.* A reader who knows only the first two will still be surprised
twice:

| # | Container | Where | Signal |
|---|---|---|---|
| 1 | `<h1>エラー</h1>` + bare `<table>` | site-wide, 10 captures | the request was not served — 4 messages |
| 2 | `div#error.contentBox.errorArea` | 13 captures, 6 page types | the page was served and is empty — 7 messages |
| 3 | `p.head_error` | `dan_detail.php` **only** | **Emitted on all four** real dan captures, so on this evidence *emptiness* is the signal, not absence: empty = the dan was passed (dans 1, 9), `スコアが登録されてないドン！` = it was not (14, 15). **Four captures is the whole sample** — two passed, two not — so "always emitted" is what four pages show, not a demonstrated property of the endpoint ([dan and rankings](Reading-Dan-and-Rankings)) |
| 4 | `div.contentBox.errorArea`, no `id` | `mypage_top.php`, 3 captures | nothing — an always-empty placeholder for the rename form's client-side error |

Only 1 and 2 ever carry a *site* message; 3 inverts the convention by being meaningful when empty,
and 4 is never meaningful at all. `caution_640.png` appears in **23** captures against `id="error"`'s
**13** — that ten-capture gap is container 1, and it is the arithmetic that shows a `#error`-only
detector missing the shell entirely.

**A fourth shape is not the site's shell at all.** `ajax/update_player.php` answers a plain Apache
404 — `404`, `text/html; charset=iso-8859-1`, 220 bytes, `<h1>Not Found</h1>`, no Japanese, no site
chrome (*executed* 2026-08-09). That is the web server answering below the application, and it means
the URL does not exist; the shell above means the URL exists and said no. See
[refreshing data](Refreshing-Data) for the two side by side.

## Generated images

| URL | Keyed by | Needs a session? | Evidence |
|---|---|---|---|
| `imgsrc_dani.php?taiko_no=T&dan=N&img=0` | the card and the dan | **no** | capture + fetched, with and without a cookie |
| `imgsrc_danlabel.php?taiko_no=T` | the card | **no** | capture + fetched, with and without |
| `imgsrc_titleplate.php?taiko_no=T` | the card | **no** | capture (referenced) + fetched, with and without |
| `imgsrc_tokenplate.php?id=<hex>` | an opaque id printed in the page | **no** | capture (referenced) + fetched, with and without |
| `imgsrc_titleplate.php` **bare** (your own my-page) | *who you are* | **yes** | fetched both ways — cookie-less it renders a blank default plate |
| `imgsrc_kisekae.php?cos=N&type=T` | a costume item and its slot — no taiko number in it | **yes** | fetched both ways — cookie-less it is a 43-byte 1×1 GIF |
| `imgsrc_mydon.php?face=&body=&limb=&cos1=…&cos5=` | nothing but the outfit you pass it | **yes** | capture (`mypage_kisekae_favorite_save.php` uses it for all three previews) + fetched both ways |
| `https://img.taiko-p.jp/imgsrc.php?v=&kind=mydon&fn=mydon_<taiko_no>` | the card, off-host | **no** (200 cookie-less; see below) | capture (referenced) + fetched cookie-less |

### The split, and how to tell which side you are on

**Settled 2026-08-09.** Each URL above was fetched twice: once from outside the browser with no
cookie and a full browser User-Agent, once from inside the logged-in page with `credentials:"include"`,
and the two bodies hashed.

**Every generated image keyed by an explicit id in the query string is public and byte-identical with
or without a cookie.** SHA-256 equal on all four of `imgsrc_dani.php`, `imgsrc_danlabel.php`,
`imgsrc_titleplate.php?taiko_no=`, `imgsrc_tokenplate.php?id=` — and the cookie-less bytes are real
content, not a decoy: the `dani` one renders that player's 四段 plate, blue and unstamped.

**Every generated image keyed only by *who you are*, or by entitlement state, needs the session — and
the cookie-less form degrades to a placeholder, not an error.** Bare `imgsrc_titleplate.php` answers
**200** with a blank default plate (5547 B against the session's 15648 B). `imgsrc_kisekae.php` and
`imgsrc_mydon.php` answer **200 `image/gif`, 43 bytes** — a 1×1 GIF.

> **So a caller must check the content type and the size, never the status.** There is no 403 to
> catch anywhere in this table, and a 43-byte GIF parses as a perfectly valid image.

The practical consequence is worth stating on its own: the plate set — **nineteen** `imgsrc_dani.php`
fetches plus a `danlabel`, the heaviest read this project makes — is **public, cacheable and
shareable across accounts, and spends no session budget**, as long as `taiko_no` is passed
explicitly. The costume and wardrobe images are not.

*Does not settle:* one `dan`, one `taiko_no`, one token-plate id, one `cos`/`type` pair, one date. It
does not show whether a token-plate id is session-scoped (one id, read off an existing capture, still
resolved — suggestive, not proof), and it does not show whether Hiroba rate-limits cookie-less image
traffic at volume; nineteen plates were **not** fetched that way. The off-host `img.taiko-p.jp` case
is "200 without a cookie", **not** "byte-identical" — the in-page comparison fetch fails with
`TypeError: Failed to fetch` because the host sends no CORS header, so the byte comparison is blocked
by the browser rather than refused by the server.

Four more things to keep straight.

**The My Don art is off-host.** Every capture that shows a My Don renders it as
`src="https://img.taiko-p.jp/imgsrc.php?v=&kind=mydon&fn=mydon_<taiko_no>"` — **331** `<img>` tags
across the corpus, and that one URL shape is the only one any of them uses.

**The class on those 331 tags is not one class, and mostly there is none.** *Recounted 2026-08-09
over the widened corpus; these figures were 75 / 56 / 13 / 6 when it was 99 pages.*

| `class` on the `<img>` | Count | Where |
|---|---|---|
| *no class attribute at all* | 250 | every search-result and ranking-table row, the score detail pages, the follower and follow lists. The **friend** list is captured empty and carries none |
| `newsli icon` | 57 | `history_mynews.php` (10 × 4 captures) and the `div#news` block on the seven other-player profiles that have one (17) |
| `customd_mydon` | 24 | my-page (×3 captures), `index.php`, `dan_top.php`, and every one of the 19 other-player profiles |

So `img.customd_mydon` finds the *portrait* — the one large render a profile-style page leads with —
and finds nothing at all on the pages that carry 250 of the 331. Select by the surrounding
block instead (`.friendMydonImgArea img` on a list row — see
[Friends and players](Friends-and-Players)), or by `img[src*="kind=mydon"]`, and treat
`customd_mydon` as one page's decoration rather than the marker.

**`imgsrc_mydon.php` is a second, on-host My Don, and it is not a substitute for the first.** It
takes `?face=&body=&limb=&cos1=…&cos5=` and renders **whatever outfit you pass it** — no taiko number
appears in it, so it cannot render "that player's My Don"; it renders *an* outfit. `mydon.js` builds
it as a live preview while you edit a costume, and *captured 2026-08-09* the きせかえタンス page
(`mypage_kisekae_favorite_save.php`) serves three of them, one per wardrobe panel. (An earlier
version of this paragraph said the name appears in **no** capture; that was true until that page was
fetched.) It is useful for exactly one thing this project cares about — **previewing a costume before
writing it**, at an endpoint that rewrites slots you did not ask about
([writing data](Writing-Data)). A client that wants a player's actual My Don wants the
`img.taiko-p.jp` one. Read the URL off the page rather than composing it.

`imgsrc_dani` and `imgsrc_danlabel` carry state that exists **nowhere in the HTML**: what the plate
and label say has to be read out of the pixels ([Dan and rankings](Reading-Dan-and-Rankings)).

## Write edit pages and their ajax targets

`_tckt` is **not a page-level property.** It is emitted roughly once per thing the page lets you
change, so a page's token count tracks how many actions it offers, and a page with nothing to act on
usually carries none — even when it has a ↻ button. "Roughly", because not every token sits in a
form: the first and last rows below are both tokens outside one. Counted across the captures
(`input[name="_tckt"]`, all 140 — **43 of them carry one** (*recounted 2026-08-09*; it was 31 of 99,
and the twelve new carriers are all other-player profiles), and the table below is by page type):

| Page | `_tckt` inputs |
|---|---|
| `mypage_top.php` | 3, all the same value — one in `div.mypage_menu` (outside any form), one in the 大好きな曲 form, one in the rename dialog |
| `score_list.php?genre=N`, `mypage_kisekae.php`, the two favourite editors, the two title editors, `mypage_other_setting.php` | 1 each |
| `friend_list.php` (empty list) | **0** |
| `friend_wait_list.php` (1 row) | 1 |
| `friend_request_list.php` (2 rows) | 2 — same value, repeated per row |
| `user_profile.php` | **2 on an open profile, 1 on a closed one** — *recounted 2026-08-09*, 11 open and 8 closed captures, **19 for 19** (it was 7 for 7). The block form (`FriendBlockOn`) is emitted either way; the follow form (`friendFollowOn`) only on the open ones, and its token goes with it. So the count tracks the *player*, not the page. All 19 were players this account does not already follow, so what a `friendFollowOff` row does to the count is untested |
| `score_detail.php`, `index.php`, the history pages, the reward catalogues, `reward_top.php`, `compe_top.php`, `compe_list.php`, `challenge_history.php`, `mypage_block_list.php` (empty), `user_search.php`, the dan and ranking pages, `other_faq.php`, the logged-out page, and all **ten** error shells | 0 |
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
| Costume wardrobe (きせかえタンス) | `mypage_kisekae_favorite_save.php?cos1=…&cos5=` — a **viewer**; the query string is only echoed into a preview image and nothing is stored | `ajax/mypage_kisekae_favorite_save.php`, POST `fav`+`cos1…cos5`, **no `_tckt`**, `result` a string. Applying a stored set is `mypage_kisekae.php?fav=<1\|2>`, a state-changing GET (not fetched) | capture + executed |
| Game & profile settings | `mypage_other_setting.php` | `ajax/mypage_other.php` | capture + executed |
| 大好きな曲 | `portal_favorite_song_select.php` (+ `?song_del=1` to clear) → picker → back with `session_flg=1` | `ajax/mypage_song.php` | capture + executed |
| お気に入り 30 | `favorite_song_select.php?init=1` to load current; **adding** a song is a POST to `form_data.php` with `list_type=song` and `favorite_param=song_no_N` (the slot rides in the body, not the query); **removing** one is a GET to `favorite_song_select.php?session_flg=1&song_no=S` | `ajax/myfavorite_song.php`, body `song_no_1…30` + `_tckt` (only what was staged) | capture + executed |
| My comment | `mypage_comment.php` — **gone**, see below | the form's own action | JS |
| Follow / block | the friend lists | `ajax/follow_on.php`, `follow_off.php`, `friend_block_on.php`, `friend_block_off.php` | capture + JS (never executed — they affect other people) |
| Challenges | `challenge_form.php` | `ajax/challenge_send.php`, `challenge_respond.php`, `challenge_cancel.php` | JS (never executed) |
| Competitions | `compe_form.php` to create, `compe_list.php` and `compe_top.php` to enter | `ajax/compe_create.php`, `compe_entry.php`, `compe_cancel.php`, `compe_cancel_create.php` | JS (never executed) |
| Refresh from the arcade | any page with the ↻ icon | `ajax/update_score.php` — and **only** that one | capture + executed |
| Add a card | `card_add.php` | itself (`accessCode` + `_tckt`) | **captured** — the form is on `login_select.php` |

`ajax/update_player.php` is deliberately absent from that table. `update.js` ships a plugin that
posts to it, but no page binds the plugin, and an **executed** POST (2026-08-09) answers a plain
Apache 404 — the response is on record now, not a live-session recollection. See
[Refreshing data](Refreshing-Data).

## The site's own JavaScript

Where the endpoints and their fields are declared. **Ten** files are saved under
`reference/site-js/`, all of them `js/corner/*`. Two further site-written scripts are loaded by
captured pages and have never been fetched: `js/common.js` (**130 of the 140** captures — everything
but the ten error-shell pages) and `js/corner/other_faq.js` (one page). Everything else the captures
load is a library or a widget rather than a place where a Hiroba endpoint is declared, which is why
none of it is kept. That is the whole remainder, **re-counted over all 140 on 2026-08-09** (the
previous figures were over 99):
`js/jquery-3.6.3.min.js` (140), the off-host `bandainamco-am.co.jp/assets/js/bnamFooter_pd_w.js`
(140), the off-host and conditionally-loaded `ie7-js …/IE9.js` (140) — those three are on *every*
capture, error shells included — then `js/jquery/jquery.autopager-1.0.0.min.js` (37),
`js/jquery/jquery-ui.min.js` (23), `js/jquery/jquery.cookie.js` (13, and only ever on
`score_list.php` and `rank_list.php`), `js/jquery.touchSwipe.min.js` (1) and
`film_roll_0.1.16/jquery.film_roll.min.js` (1) — the last two only on `index.php`.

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

`logout.js` is loaded by **125 of the 140** captures. The **fifteen** without it: `index.php`, which
inlines the identical `confirm('ひろばを出ますか？')` as an `onclick` instead; `other_faq.php`, which
loads `other_faq.js` and nothing else from `js/corner/`; `login_select.php`, captured 2026-08-09,
which loads no `js/corner/*` because you are not inside the card session yet; and the **ten**
error-shell captures plus the **two** logged-out captures, which load no `js/corner/*` at all.
(`campaign_top.php` is one of the ten — the only capture of it is its bare-parameter error.)
*Re-derived over the 140-page corpus on 2026-08-09; the previous figures were 87 of 99 with a list of
twelve, and 51 of 59 with a list of eight before that. **This list is the reason to re-derive rather
than to annotate**: it is an exception list, so a growing corpus does not merely scale it.*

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
  bare page is the きぐるみ tab, slot 1 in the costume form's own order, and **`?type=1` has now been
  requested and returns exactly that page** (*executed 2026-08-09*: identical line for line once the
  GTM `nonce` and the `?dt=` stamp are discounted). `type=0`, `type=6` and an empty `type=` are still
  untried. `reward_title.php?type=0` is 称号 and `?type=1` is 称号パーツ, both captured.
- `order_type` — the friend lists' sort.
- `campaign_id` — required by `campaign_top.php`.
- `session_flg=1` — marks a return from the song picker; it stages state rather than reading it.
- `page` — 1-based pagination. Used by `history_recent_score.php`, `history_mynews.php`,
  `rank_detail.php` and `user_search.php`, and by nothing else in the captures. `score_list.php` has
  no pagination at all.

  **An over-range `page` is silently clamped to page 1 on all four**, which is now measured rather
  than assumed of one endpoint: `rank_detail.php?page=99` on a four-row table, `user_search.php`
  `page=9999`, `history_mynews.php` `page=99999`, and `history_recent_score.php` at seventeen
  separate values from 201 to 300 — every one byte-identical to that endpoint's page 1 apart from the
  GTM `nonce` (*executed 2026-08-09* for the last three). **So overshooting never signals the end
  anywhere on this site.** Four endpoints is enough to call it the site's convention and not enough to
  call it universal; treat an unmeasured fifth as probably the same and check it.

  How you *do* find the end differs per endpoint, and only one of the four announces it: the ranking
  pager's right arrow `<li>` emits no `<a>` ([dan and rankings](Reading-Dan-and-Rankings)); the recent
  feed just stops after page **200** with no marker at all. `history_mynews.php`'s and
  `user_search.php`'s last pages have still never been *fetched* — but both **announce their own
  depth**: every autopager list page renders `current.page >= N` into its inline config, where `N` is
  the page count capped at 10 (mynews **3**, a single-row search **1**, a multi-page search and the
  200-page recent feed both **10**). That is a fifth way to find the end, it needs no walking, and it
  is the one the site's own client uses
  ([reading: history](Reading-History#the-page-tells-you-its-own-depth-and-this-one-says-three)).
- `area` — the **prefecture** on `rank_detail.php` (and echoed onto `score_detail.php` links). Every
  capture before 2026-08-09 had it as `0`; it is now known to be **caller-controlled, 1–47**, with
  `area=0` meaning "resolve mine" — the server rewrites it into every link on the response — and
  `area=48` answering the error shell. **It is not a JIS code**: the banner art names the prefecture,
  and `26` is 東京都 while `13` is 鹿児島県. **The full 47-id map is now on disk and is the same one
  `user_search.php`'s `area_id` uses** — table on
  [dan and rankings](Reading-Dan-and-Rankings#the-whole-area-numbering-from-a-capture-we-already-had).
  Any prefecture's table is readable by any account.
- `fav` — `1` or `2`, the きせかえタンス preset slot. On `ajax/mypage_kisekae_favorite_save.php` it
  says which slot to write; on `mypage_kisekae.php?fav=N` it **applies** that slot to the Don, which
  makes that GET state-changing. Two slots exist and no third value has been tried.
- `other=1` — **not a marker that the target is someone else's data**, despite the name. It is on
  all five outward links of the captured other-player profile (`score_list.php`, `dan_top.php`, and
  three `score_detail.php` links in its news block) — but *captured*, it is also on **all eight**
  `score_detail.php` links of your **own** `history_mynews.php`, where the `taiko_no` in the link is
  your own card. Both blocks are the same `li.newslist` / `img.newsli.icon` markup, so the parameter
  travels with that template rather than with whose data it is. A client must not read it as an
  ownership flag. **The server does not need it** — *executed 2026-08-09, and on disk*: two
  `score_detail.php?taiko_no=<other player>&song_no=1061&level=5&genre=1` requests carrying **neither
  `other=1` nor `mode=0`** returned a detail page for the open player (`crown_large_3`,
  `best_score_rank_8`, 1014560点; 9,883 bytes — this line used to say "9,599 B", which is its length
  in characters; and a reduced page, four counts short of mine, see
  [score detail](Reading-Score-Detail#another-players-page)) and the closed-profile shell for the
  private one (2,343 bytes) — the same two
  branches the decorated links reach. So `other=1` is link-template decoration. *(Proved for
  `score_detail.php` only; `score_list.php?taiko_no=` and `dan_top.php?taiko_no=` without it are
  untried. Proved for getting an answer, not for its content: another player's page has only been
  captured without `other=1`, so whether the parameter changes what that reduced page prints is
  untried too.)* See
  [Friends and players](Friends-and-Players).
- `mode=0` — rides alongside `other=1` on every one of those `score_detail.php` links (*recounted
  2026-09-26*: 30 across the four `history_mynews.php` captures and 14 across six other-player
  profiles), and alongside `area=` — `0` on four, a prefecture id on the other twenty — on the 24
  「自己成績へ」 links out of `rank_detail.php`, which carry no `taiko_no`. It is **not** on the
  `.rankingDetailMore` links: all 92 of those, across the ranking captures, are
  `./score_detail.php?taiko_no=<T>&song_no=S&level=L&genre=G` with no `mode`, no `area` and no
  `other`. This line used to put `mode=0` and `area=0` on them.
  `0` is the only value of `mode` in any capture, and no other value has been requested.

## Not covered here

`mypage_comment.php` (マイコメント — **an unsourced gloss**: the string occurs nowhere in the corpus,
and since the page itself never rendered, nobody has seen the site's own name for it; the only
related literal on disk is the class `.mycommentButton`) returned 指定されたページは存在しません when
it was opened in a live session — the feature is gone from the site. Both halves of it still ship: `mypage_top.php`
carries an inline handler that sends `.mycommentButton` to that URL, and `js/corner/mydon.js` still
carries the `mycommentComp` submit handler with its own result codes. Neither has anything behind it.

`challenge_detail.php?challengeid=<n>` is named in `battle.js` as where an accepted challenge lands.
It has never been opened and no capture links it.

Open questions about this page are collected in [To be verified](To-Be-Verified).
