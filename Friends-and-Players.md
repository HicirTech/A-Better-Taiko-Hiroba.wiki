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
| `keyword` | Donder name or taiko number (`maxlength=12`) |
| `area_id` | 48 options — 指定なし (empty string) plus the 47 prefectures. **The whole id↔県 map is in this `<select>`**, and it is the same numbering the rankings' `area` uses — table on [dan and rankings](Reading-Dan-and-Rankings#the-whole-area-numbering-from-a-capture-we-already-had) |
| `dan_id` | 16 options — 指定なし (empty string), 五級…十段 |
| `friend_id` | `0` any / `1` follows only / `2` followers only / `3` friends only. **None of the four has ever been varied**; every executed search sent `0` or nothing |
| `exec` | hidden, `1` — **without it the same URL just renders the empty form** |

Verified 2026-07-26 by executing both cases: `exec=1&keyword=<a followed player's taiko number>`
returns that player's row; the identical query with **your own** taiko number returns nothing —
**the search excludes yourself**.

**An empty `keyword` with `dan_id` or `area_id` set enumerates players** — each row's avatar links to
`user_profile.php?taiko_no=…`, which is where the taiko number can be read. Fifteen dan levels and
forty-seven prefectures therefore open a directory of arbitrary players; it is the only listing on
the site that does not depend on who you follow. Treat it as other people's data and keep any use of
it to something the user asked for. `area_id` here is the **prefecture** list, unlike `country_code`
in [settings](Writing-Settings) — a Japanese player has a prefecture, an overseas one has a country.

### Paging, and the three ways a search comes back with nothing

*Executed 2026-08-09* across `dan_id`, `area_id` and exact-number keyword searches; **14 responses
are on disk** (nine at the top level of `hiroba-pages/`, five under `other-player/`).

- **Twenty rows a page, on six paged captures with no exception** — `dan_id=15` pages 1–2,
  `area_id=26` pages 1–2, `area_id=29` page 1 and its over-range twin.
- **The only page link is "next".** It is
  `user_search.php?exec=1&keyword=&<the filter>&page=<N+1>` — no previous link, no page numbers, no
  total. **And it drops `friend_id`**: a request carrying `friend_id=0` gets a next-link without it,
  so a client that follows the link verbatim silently widens its own filter. Rebuild the URL from
  your own parameters instead of following the anchor.
- **An over-range `page` is silently clamped to page 1**, like every other paged endpoint here:
  `area_id=29&page=9999` came back byte-identical to page 1 apart from the GTM `nonce`, still
  offering `page=2` as next. **You cannot find the last page by overshooting.**
- **The empty-arrow branch is impossible here, and the page reports its own depth.** *Re-derived from
  disk 2026-08-09; this used to read "whether it mimics the ranking pager's empty arrow or simply
  stops emitting `next` is unknown".* Two things settle most of it:
  - **`user_search.php` has no arrow markup at all** — `class="arrow"` occurs in **0 of the 14**
    captures, against 2 per `rank_detail.php` page. The ranking pager's end signal cannot occur on
    this template, so that half of the question was never open.
  - **A single-page result omits the whole `#pager` container** — no `#pager`, no `rel="next"`
    anywhere (three 1-row keyword searches), against both present on all six multi-page captures.
  - **And the site's own client does not detect the end from a missing `next`.** Its inline
    `$.autopager` config hides the pager on `current.page >= N`, where **`N` is the rendered page
    count** — `10` on the `area_id`/`dan_id` searches, `1` on the single-row ones. So read `N`:
    it is the endpoint telling you its depth, capped at 10 (see
    [reading: history](Reading-History#the-page-tells-you-its-own-depth-and-this-one-says-three)).

  *Still unobserved:* the **last page of a multi-page** result. Because the client relies on `N`
  rather than on the pager's absence, the server may well keep emitting `next` there — so do not
  assume a multi-page walk ends by the link disappearing. Use `N`.
- **Ordering is by ascending taiko number.** *Live observation at fetch time only* — the captures
  redact every taiko number to `000000000000`, so **this one cannot be re-derived from disk**, unlike
  everything else in this section. What the captures do still show is that page 1 and page 2 share
  no Donder name, so they are genuinely adjacent pages rather than one repeated.

**Two** distinct empty answers, not interchangeable, shown here against the non-empty case:

| Case | What comes back |
|---|---|
| **Empty 1 — no filter at all** (`exec=1&keyword=&dan_id=`) | The form, re-rendered, with **no 検索結果 section at all** and `div#error.contentBox.errorArea` reading `1文字以上、または検索条件をどれかひとつ入れてドン！`. So `exec=1` does **not** mean "a search ran" |
| **Empty 2 — a filter that matches nobody** | The 検索結果 section **is** present with zero `.friendArea` rows, and `div#error.contentBox.errorArea` reads `検索結果に該当するプレイヤーがみつからなかったドン！` |
| *(not empty — the control)* A filter that matches | Up to 20 `.friendArea` rows |

*(This table used to be headed "Three distinct empty answers", counting the non-empty control row as
an empty answer; the very next sentence has always said "neither" and "both". Re-derived
2026-08-09: `user_search.php` captures carry exactly **two** distinct `#error` messages. Note that
searching a **private** player's exact number produces Empty 2 — the same body as "matches nobody",
which is precisely why it cannot be distinguished from "no such card".)*

Neither empty case is the `<h1>エラー</h1>` shell — both are ordinary 200 pages using the site's
in-page notice box. Detect "no results" on the absence of `.friendArea` rows, and read `#error` to
say which of the two happened.

**A private profile is not findable at all.** *Executed*: searching the exact 12-digit taiko number
of a player whose profile carries `※プロフィール非公開` returns **zero rows** — twice, on two
different private players — while the same search for two public players returns exactly one row
each. So `user_search.php` excludes closed profiles outright; "no result" does not mean "no such
card". That is worth stating as a privacy property of the site rather than as a quirk of the
endpoint.

### What a list or search row carries

> **Corrected 2026-08-09 against captured pages.** This section used to say one `.friendArea` shape
> serves the lists and the search alike. The wrapper and the three text fields are shared; **the
> search row carries nothing else**, and the block list is not this shape at all.

| Field | Marker | Lists | Search |
|---|---|---|---|
| Title | `.friendTitleArea` — `称号：…` | yes | yes |
| Name | `.friendMydonNameArea` — `ドンだーネーム：…` | yes | yes |
| **Dan with its clear tier, as text** | `.friendDanArea` — `段位：九段(赤クリア)` | yes | yes — **but it can be missing altogether**, see below |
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

#### There is a third state: `div.friendDanArea` missing entirely

**Found 2026-08-09**, and nothing had recorded it. On search results filtered by prefecture, a large
minority of rows carry **no `.friendDanArea` element at all** — not an empty one, not `段位なし`:

| Search | rows | no `.friendDanArea` | `段位：段位なし` | a real dan |
|---|---|---|---|---|
| `area_id=26` page 1 | 20 | **6** | 12 | 2 |
| `area_id=26` page 2 | 20 | **9** | 9 | 2 |
| `area_id=29` page 1 | 20 | **9** | 9 | 2 |
| `dan_id=15` | 20 | 0 | 0 | 20 |

*(`dan_id`-filtered searches never show it, because that filter only returns players who have a dan.)*

**A parser must tell the two apart.** `段位なし` is a statement — this player has no dan — and the
missing div is not: it says nothing about their dan. Reading the missing element as "no dan" invents
data about a third of the players in a prefecture listing.

**It is a property of the player, not of the code path.** *Captured*, in four steps:

1. **Player A** — public profile, **no** `imgsrc_danlabel` image on it — searches as
   `段位：段位なし`.
2. **Player B** — public profile, *with* a dan label — searches as `段位：四段(金ドンダフル)`.
3. **Players C and D**, whose search rows have **no** `.friendDanArea` at all, were then fetched:
   both have **open** profiles and, like A, **no `imgsrc_danlabel` image** — so they are the same
   kind of player as A and still render differently.
4. One of them was re-searched through the **keyword** path rather than the prefecture path, and the
   div was **still** absent. So it is not two templates disagreeing.

**The likely cause is the player's own `dan_disp` setting** — ◆段位表示設定 in
[settings](Writing-Settings#profile-fields), `0` 表示しない / `1` 表示する (default). That field sits
in this project's own captured `settings.html` and has never been connected to anything until now.

> **This link is inference from a form, not an executed test.** Nobody has toggled `dan_disp` and
> re-searched. What is captured is: the field exists with those two values, and two open dan-less
> players render differently from a third open dan-less player through two different search paths.
> The inference fits and nothing contradicts it; it is not established. **The experiment is one write
> and one read — set this account's own `dan_disp=0`, search for this account from a second card, set
> it back** — and it needs the user's consent because it is a write.
> → [To be verified](To-Be-Verified)

*Also captured:* an unset title renders `称号： 未設定` in a search row.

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
profile; `reference/hiroba-pages/other-player/` now holds **19**, eighteen of them added 2026-08-09.
None of the 19 players is followed by this account — the pages render a `friendFollowOn` form
labelled フォローする — and **11** of them are open (recounted 2026-08-09 over the widened corpus;
this said seven captures and four open), which is the point: the search finds strangers, and an open
profile is readable without any relationship. What a *followed* player's profile adds, if anything,
is still unobserved.)

- `#mydon_area` with title, name, the region line and `太鼓番` as text — but the **dan is an image
  here too** (`imgsrc_danlabel.php?taiko_no=T`); the text form exists only in the list rows.

  **The region line's label is the player's, not the page's.** This page writes `都道府県 ：<県>` for
  a Japanese player and `国・地域 ：<国>` for an overseas one — *recounted 2026-08-09*, **ten** of the
  eleven open captures give a prefecture and one gives `国・地域 ：オーストラリア`. An earlier version
  of this line named only `国・地域`, which is what my page happens to show for the capture account.
  Read the value after the `：` and infer nothing from which label carried it. Note also the space
  **before** the colon on the region line and none on `太鼓番：`.

  **The field can also be unset, and it says so in words.** One open profile reads
  `都道府県 ：未設定` (*captured 2026-08-09*, first observation). That player is nonetheless listed in
  a prefecture ranking table, which is the fact that separates the ranking's 登録県 from this field
  entirely — see [dan and rankings](Reading-Dan-and-Rankings).

  **The nickname's markup takes two shapes, and the corpus says exactly which one you get: it is the
  dan label that decides.** *Re-derived 2026-08-09 over all **11** open profiles (the earlier note
  said only that the markup "varies between profiles", measured over seven, and left the rule
  unstated — the answer was already on disk).*
  - **A player with a dan label** gets a flex row — `<div style="…display:flex;">` holding **two**
    children, the name in one and `imgsrc_danlabel.php?taiko_no=T` in the other.
  - **A player with no dan label** gets a single `div` holding the name directly, no wrapper.

  The correlation is **10 for 10** on the open profiles (5 with a label, 5 without), and my own page
  has a label and takes the flex form, which is why a reader written against my page descends to a
  fixed child position and then **fails on exactly the dan-less players**. Take the block's text
  whole and do not index children. This also means the flat form is not rare or accidental: on this
  sample it is half of all open profiles.
- The **full `total_score` panel**: `best_rank_score_2..8` and the three crown counts, on the same
  `total_score_image_5` panel. Another player's crown and rank summary is public data.

> **The silver crown count is misspelled on this page.** `user_profile.php` renders it as
> `class="silver_crown_coun total_panel_crown_display"` — **`silver_crown_coun`, no final `t`** —
> while `gold_crown_count` and `donderful_crown_count` beside it are spelled correctly, and my page
> spells all three correctly. A parser written against my page therefore refuses another player's
> profile with a missing-marker failure for a block that is plainly there. *Recounted 2026-08-09:
> it is **10 of the 10** other-player panels on disk — every open profile that renders the panel —
> against `silver_crown_count` spelled in full on all three of my own `mypage_top.php` captures plus
> `index.php` and `dan-top.php`. This line previously cited "one other player's captured profile",
> which understated evidence the corpus already held.*
>
> This is the same class of trap as the list page's two-l `donderfull`, and it is invisible from a
> single account: your own page is spelled right.
>
> *Widened again 2026-08-09:* the corpus now holds **ten** other-player profiles that carry a score
> panel, and **all ten** spell it `silver_crown_coun`, with `gold_crown_count` and
> `donderful_crown_count` correct beside them. Ten accounts, one page type — so it is the template,
> not one account's oddity. (The other nine captured profiles carry no panel at all: **eight** are
> closed, and the ninth is open with 成績表示 off. This paragraph said three and four when the corpus
> was seven pages.)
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
> `span.songName.songNameFont<genre>` — the two pages are identical. So a row reader written for one
> works on the other; what does not carry across is everything **around** it, and the song number,
> which exists only on my page. A favourite song read here is therefore **title only** — the same
> limitation the folder already has on my page. The favourite-block table on
> [profile and My Don](Reading-Profile-and-MyDon) describes my page **only**.
>
> *Correction, 2026-08-09:* this note used to add "except that my page's `li` also carries
> `mypageSongListArea`". That is true of *set* rows and **false as a discriminator** — an unset row on
> **another player's** page carries `mypageSongListArea` too (below). Do not use it to tell whose
> page you are on.

#### An unset 大好きな曲 keeps its block and writes 未設定 in it

**Settled 2026-08-09** — *captured*, and it closes a question this wiki had open. Every open profile
on disk used to have one set; four of the eleven now do not, and all four render the same way:

```html
<div class="subtitleFriend"><span class="friendFavoriteOneLabel">大好きな曲</span></div>
<div class="InfoArea"><ul id="songList">
  <li class="contentBox songLisrArea mypageSongListArea" >
    <div class="songNameArea clearfix"><div class="name">
      <span class="songName songNameFont">未設定</span></div></div>
  </li>
</ul>
```

- **The block does not disappear.** `friendFavoriteOneLabel` and `ul#songList` are both present, with
  exactly one `<li>` whose text is the literal **`未設定`**. So "an element is missing" is the wrong
  model; "an element says 未設定" is the right one.
- **The genre suffix is the signal.** A set row's classes carry it —
  `songLisrArea<genre>` / `songNameFont<genre>`, e.g. `songLisrAreanamco` / `songNameFontnamco` — and
  an unset row's do not: bare `songLisrArea` and bare `songNameFont`. That holds on all eleven open
  profiles (7 set, 4 unset) and on all three my-page captures.
- **It is the same markup my page uses when unset**, `mypageSongListArea` and all
  (`profile.html`), so one reader covers both pages and both states. Anything that inferred "another
  player always has a favourite" or "the block vanishes when unset" was wrong; both readings are now
  refuted.
- **Do not confuse this with a closed profile.** A `※プロフィール非公開` page has no 大好きな曲 block
  at all — no label, no `songList`. That is a different case with a different cause.

*Does not settle:* four players at one moment. Nothing rules out a third shape — an open profile
missing the block entirely — that simply has not occurred in 19 captures.

Outbound links from this page carry **`&other=1`** — all five of them:
`score_list.php?taiko_no=<T>&other=1`, `dan_top.php?taiko_no=<T>&other=1`, and the three
score-detail links in the news block. **The server does not require it** (*executed 2026-08-09*: a
`score_detail.php?taiko_no=…` with neither `other=1` nor `mode=0` still renders another player's
detail page, and a closed profile still reaches its 非公開 shell — see [page map](Page-Map)); the page
always sends it. That detail page is a **reduced** one, four play counts short of mine, and no
capture of it with `other=1` exists, so whether the parameter changes what the page prints is
untried ([score detail](Reading-Score-Detail#another-players-page); *corrected 2026-09-26* — this
said the page rendered "in full"). **Do not read it as "this is someone else's data"** — your own
`history_mynews.php` emits the same parameter on links to your own charts
([page map](Page-Map#query-parameters-that-matter)).

There is also an undocumented **`div#news` block**: **zero to three rows** — *recounted 2026-08-09
over the widened corpus*, five of the eleven open profiles carry three rows, two carry one, and
**four carry none at all** (the `other-player/` filenames carry real taiko numbers, so they are not
quoted here). So three is the maximum and **not** the shape; a reader must not index into it, and must
handle the block being absent. (This paragraph said "three on three of the four open profiles and one
on the fourth" when four open profiles were on disk — the "up to three" was right and the implied
floor of one was not.) Each row links
`score_detail.php?song_no=N&level=L&taiko_no=<T>&other=1&mode=0` with the song title, difficulty and
score in the sentence. That is structured, parseable score data about another player sitting on
their profile — worth knowing both as a source and as something to be careful with.

**It is the news-feed template, not a profile-only widget.** *Captured*: `ul.newsThumbList` holding
`li.newslist.clearfix` rows, each with `img.newsli.icon` (the My Don) and `span.newsli.text` (the
sentence, wrapping the link) — the same class structure `history_mynews.php` uses for its ten rows.
Only the inline `style` attributes differ, and inline styles are not selectors. So one reader serves
both, and the **57** `newsli icon` My Don images in the whole corpus are exactly these two blocks'
rows: **40** across the four `history_mynews.php` captures (ten each) and **17** across the seven
open other-player profiles that have a news block (3 + 3 + 3 + 3 + 3 + 1 + 1; the other four open
profiles have none). *Recounted 2026-08-09* — this line said thirteen when one such profile was on
disk and twenty when four were. What differs is whose card the `taiko_no` names — which is why
`other=1` cannot be read as an ownership flag.

Two bits of malformed markup here, absent from my page: a doubled quote in the 段位道場 link
(`…&other=1""`), and `id="friendMenu"` coexisting with `id="friendmenu"`, differing only in case.

What it shows depends on that player's プロフィール公開設定 (`open_status`) and 成績表示
(`disp_achievement`) — see [settings](Writing-Settings). A player who never opened their profile
shows very little, and that is the correct, expected result, not a parse failure.

### A closed profile, and what closes with it

**Captured 2026-08-09**, nineteen players sampled off ranking tables and search results — eleven
open, eight closed. (This section was first written from six.)

A **closed** profile renders a short page (9,629–9,950 bytes) carrying `※プロフィール非公開`, and with
it goes everything identifying or numeric: **no 太鼓番, no 大好きな曲, no score panel.** An **open**
one (13,129–15,403 bytes) carries the first two, and the score panel on ten of the eleven. **Nineteen
for nineteen** on the open/closed split; the one exception is the panel, and it has its own cause
(`disp_achievement`, below).

**It closes their score pages too.** `score_detail.php?taiko_no=<a closed player>&song_no=…&level=…`
answers the site's error shell reading **`※プロフィール非公開のため閲覧できません`** — a *fourth*
message body for that shell ([page map](Page-Map)), at status 200 like the rest. The same request for
an open player returns a real detail page — a **reduced** one on the one capture, without the four
play counts my page carries ([score detail](Reading-Score-Detail#another-players-page)).

**And that is what the ranking tables' `.rankingDetailMore` anchor tracks.** The anchor is emitted
exactly for the open players and omitted for the closed ones, on six of six, and the omission is not
the site withholding something — the link would land on the refusal above. The property travels with
the player, not the row or the table. Full working on
[dan and rankings](Reading-Dan-and-Rankings#rankingdetailmores-anchor-tracks-the-other-players-open_status).

**`open_status` and `disp_achievement` are separable, and one player shows it.** One of the eleven
open players has a readable profile *and* a readable score detail *and* **no `best_rank_score_*`
panel at all**. So the profile can be open with the achievement display off; the anchor follows
`open_status` and ignores `disp_achievement`. Still exactly one such player in nineteen.

**And that player's score detail is the only other-player detail page on disk** (*checked
2026-09-26*: the capture's subject is the one profile that reads as open with no panel). It lacks the
four play counts my page carries. So whether `disp_achievement` is what strips them, every other
player's page drops them the same way, or the request did — it carried no `other=1&mode=0` — is
exactly what the one sample cannot say; see
[score detail](Reading-Score-Detail#another-players-page).

It lacks the ↻ button too, but that is not this sample's question. A second open player, the one
behind `other-player/user-profile-p308.html`, shows its score panel, and that player's two genre
score lists on disk lack the button as well: no `ScoreUpdate` anchor, and the same `a[id=""]`
binding (*checked 2026-09-26*). So the button goes missing whether the panel shows or not. What it
does follow — whose data it is, or a request that names a player — is a separate question, kept open
on [score detail](Reading-Score-Detail#another-players-page).

**`open_status` has two values, and they were on disk all along.** *Captured* from this project's own
`settings.html`: `<select name="open_status">` offers exactly `0` 設定しない (default) and `1`
設定する, under ◆プロフィール公開設定 — the full list is on
[settings](Writing-Settings#profile-fields), which has carried it for as long as that page has
existed. So the "is there an intermediate state?" question was answerable without fetching anything,
and **there is no third option in this account's form**.

*What is still open* is narrower, and it is not the enumeration: nothing establishes **which value
means open** (the label 設定する is ambiguous on its own and the account's own setting cannot be
cross-read from its own page), and nothing rules out the server honouring a state this form cannot
express. Nineteen players sorted cleanly into two buckets by one string, and this account follows
none of them, so **what a *friend* of a closed player sees remains untested**.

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
