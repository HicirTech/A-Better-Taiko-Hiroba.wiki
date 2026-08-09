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

Every list carries `_tckt` (the rows have write buttons) and a sort control:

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

The same `.friendArea` row shape serves the three relationship lists and the search results:

| Field | Marker |
|---|---|
| Title | `.friendTitleArea` — `称号：…` |
| Name | `.friendMydonNameArea` — `ドンだーネーム：…` |
| **Dan with its clear colour, as text** | `.friendDanArea` — `段位：九段(赤クリア)` |
| Taiko number | hidden `input[name=taiko_no]` in the row's form |
| My Don render | the row's image |

The dan line matters more than it looks: it is the **only place on the whole site where a dan and
its clear colour appear as text** — everywhere else they are server-rendered images. But it only
ever describes *other* players; see below for why you cannot reach your own.

## Other players — `user_profile.php?taiko_no=T`

Another card's public page; the friend rows link to it as `./user_profile.php?taiko_no=<12 digits>`.
It carries a `_tckt` and two POST forms — a follow/unfollow (`taiko_no`, `self_url`, `_tckt`) and a
second one keyed by `from_type` — plus links to that player's `score_list.php` and to
`challenge_form.php`.

**Requesting your own taiko number redirects to `mypage_top.php`** (verified 2026-07-26) — there is
no "yourself as others see you" view. Combined with the search excluding yourself, your own dan
never appears as text in your own session; reading your own dan stays with the
[dan pages](Reading-Dan-and-Rankings).

An **open** profile (verified against a followed player whose profile is public) shows almost the
same markers the own my-page uses — **almost**, and the exception costs a parser the whole page:

- `#mydon_area` with title, name, `国・地域` and `太鼓番` as text — but the **dan is an image here
  too** (`imgsrc_danlabel.php?taiko_no=T`); the text form exists only in the list rows.
- The **full `total_score` panel**: `best_rank_score_2..8` and the three crown counts, on the same
  `total_score_image_5` panel. Another player's crown and rank summary is public data.

> **The silver crown count is misspelled on this page.** `user_profile.php` renders it as
> `class="silver_crown_coun total_panel_crown_display"` — **`silver_crown_coun`, no final `t`** —
> while `gold_crown_count` and `donderful_crown_count` beside it are spelled correctly, and my page
> spells all three correctly. A parser written against my page therefore refuses another player's
> profile with a missing-marker failure for a block that is plainly there. Verified 2026-08-09 on
> taiko REDACTED.
>
> This is the same class of trap as the list page's two-l `donderfull`, and it is invisible from a
> single account: your own page is spelled right. The wrapper classes differ too —
> `total_panel_crown_display` here against my page's `total_panel` / `total_panel_c` — so match on
> the count class, not on the wrapper.

A rank count of `0` is ordinary: the sampled player's `best_rank_score_2`, `_3` and `_4` all read
`0` while `_7` and `_8` were in the hundreds.

**The panel's crown counts do not equal the crown images on that player's score lists**, and the
relationship is not known. The sampled player's panel says 67 / 910 / 303 (silver / gold /
donderful) while their eight genre pages carry 80 / 1068 / 369; on the verified account the panel
says 468 / 320 / 0 against 630 / 422 / 0. Slicing by level (おに only, おに+裏, excluding 裏) does not
reconcile either pair. Until that is settled, treat the panel as its own figure rather than a total
you can recompute. → [To be verified](To-Be-Verified)
- The My Don render, and their 大好きな曲.
- **No medal block** (`.token_name` is absent) — the seasonal medal is not exposed.
- Buttons: their score list, a challenge form, follow/unfollow, block.

What it shows depends on that player's プロフィール公開設定 (`open_status`) and 成績表示
(`disp_achievement`) — see [settings](Writing-Settings). A player who never opened their profile
shows very little, and that is the correct, expected result, not a parse failure.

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

The block list itself is at `mypage_block_list.php` (read-only, `_tckt` present for the unblock
buttons; it reads `対象者が存在しません。` when empty).

Each of these changes another person's experience of you, so they are the writes to be most
conservative with: only on an explicit user action, one call per action, never as part of a sync.

Open questions about this page are collected in [To be verified](To-Be-Verified).
