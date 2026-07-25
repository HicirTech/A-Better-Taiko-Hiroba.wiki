# Page map

Every Hiroba endpoint we know, with what it is for. Read pages return HTML we parse; write pages
are edit forms whose POST goes to an `ajax/*.php` endpoint (see [Writing data](Writing-Data)).

The single source of truth for these URLs in code is `packages/core/src/hiroba/urls.ts` and
`packages/core/src/hiroba/constants.ts`. Keep this table and that code in agreement.

`BASE_URL` = `https://donderhiroba.jp`.

## Read pages (Verified unless noted)

| Page | URL | Returns |
|---|---|---|
| Logged-in home | `index.php` | Landing after login |
| Card select | `login_select.php` | Cards under the BNID (also the POST target to switch) |
| Profile / my page | `mypage_top.php` | Nickname, title, region, dan text, score summary, My Don image |
| My Don costume | `mypage_kisekae.php` | Costume 1–5, body/limb/face colors, preview image |
| Score list | `score_list.php?genre=1..8[&taiko_no=T]` | All songs × all levels for one genre; no pagination |
| Score detail | `score_detail.php?song_no=S&level=L[&genre=G][&taiko_no=T]` | One chart's full record |
| Rank list | `rank_list.php?genre=G&taiko_no=T&rank=1\|2\|3` | Japan / prefecture / world ranking |
| Dan top | `dan_top.php` → `dan_detail.php` | Dan (rank) status, read-only |
| Friends | `friend_list.php`, `friend_wait_list.php`, `friend_request_list.php` | Friend lists, read-only |
| User search | `user_search.php` | Search other players |
| Other profile | `user_profile.php` | Another player's page |
| Dan / history | `history_mynews.php` | Play history feed |
| Competition | `compe_top.php` | Tournaments |
| Announcements | `message.php?id=`, `message_list.php` | Notices |
| Campaign | `campaign_top.php` | Events |
| Rewards | `reward_top.php` | Rewards |
| My Don image | `imgsrc_mydon.php` | Generated My Don art |
| Logout | `logout.php` | Ends the session |

**To confirm:** structure of the friends, competition, dan-detail, ranking, and announcement pages
— the bookmarklet never covered them. Note: 挑戦状 (challenge letters) was under construction and
not open.

## Write edit pages and their ajax targets (Verified)

| What you change | Edit page (GET, for `_tckt`) | POST target |
|---|---|---|
| Title (称号) | `mypage_title_edit.php` | `ajax/change_mydon_profile.php` |
| My Don costume / colors | `mypage_kisekae.php` | `ajax/change_mydon.php` |
| Game / Hiroba settings | `mypage_other_setting.php` | `ajax/mypage_other.php` |
| Donder name (rename) | via `change_mydon_profile.php` family (different `mode`) | (**to confirm**) |
| Add card | `card_add.php` | (self; `accessCode` + `_tckt`) |

Also seen: favorite-song pickers `favorite_song_select.php` /
`portal_favorite_song_select.php`; block list `mypage_block_list.php`.

## Query parameters that matter

- `genre` — 1–8. The 8 song genres. Fetch each list page separately.
- `level` — 1 easy, 2 normal, 3 hard, 4 oni, 5 ura-oni. The list exposes **all five**, not only
  the 4/5 the bookmarklet took. Ura (5) is a **separate entry**, not a variant of oni.
- `song_no` — the song id.
- `taiko_no` — target a specific card; omit to use the current active card.
- `rank` (rank_list) — 1 Japan, 2 prefecture, 3 world.
