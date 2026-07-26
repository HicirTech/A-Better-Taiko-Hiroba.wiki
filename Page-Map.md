# Page map

Every Hiroba endpoint we know, with what it is for. Read pages return HTML we parse; write pages are
edit forms whose POST goes to an `ajax/*.php` endpoint (see [Writing data](Writing-Data)).

This table is the source of truth for the URLs. The code's URL builders and constants are derived
from it; keep the two in agreement.

`BASE_URL` = `https://donderhiroba.jp`. Everything below was visited in a logged-in session on
2026-07-25 unless marked otherwise.

## Session

| Page | URL | Returns |
|---|---|---|
| Login | `login.php` | Where every page bounces when the session is gone |
| Card select | `login_select.php` | Cards under the BNID; also the POST target to pick one |
| Add a card | `card_add.php` | Only reachable from the card-select flow — opened directly it lands on `card_complete.php?result=10001` (registration failed) |
| Logged-in home | `index.php` | Announcements, the profile block, the menus |
| Logout | `logout.php` | Ends the session |

## Read pages

| Page | URL | Returns |
|---|---|---|
| Profile / my page | `mypage_top.php` | Nickname, title, region, dan label, score summary, My Don, favourite songs |
| My Don costume | `mypage_kisekae.php` | Costume slots 1–5, colours, preview image |
| Score list | `score_list.php?genre=1..8[&taiko_no=T]` | All songs × all levels for one genre; no pagination |
| Score detail | `score_detail.php?song_no=S&level=L[&genre=G][&taiko_no=T]` | One chart's full record |
| Rankings | `rank_list.php?genre=G&taiko_no=T&rank=1\|2\|3` | Japan / prefecture / world. **`taiko_no` is required** |
| Ranking of one chart | `rank_detail.php?song_no=S&level=L&genre=G&taiko_no=T&rank=1\|2\|3` | The actual table: position, name, score |
| Dan board | `dan_top.php` | 19 dan panels; only the first 15 link onward |
| Dan detail | `dan_detail.php?dan=1..15` | One dan's page, with a `スコア更新日時` timestamp. **`dan` is required**; 16–19 have no page |
| History — news | `history_mynews.php` | Recent events as sentences |
| History — titles | `history_gettitle.php` | Titles obtained, with approximate dates |
| History — songs | `history_recent_score.php` | Recently played songs with count blocks |
| Rewards menu | `reward_top.php` | Links to the five catalogues |
| Rewards | `reward_kisekae.php?type=1..5`, `reward_title.php`, `reward_song.php`, `reward_tone.php`, `reward_ura.php` | What is owned and how the rest is obtained |
| Other player | `user_profile.php?taiko_no=T` | Another card's public page |
| Friends | `friend_list.php`, `friend_wait_list.php[?order_type=0-3]`, `friend_request_list.php` | Mutuals / following / followers |
| Block list | `mypage_block_list.php` | Blocked players |
| Player search | `user_search.php` | GET form: `keyword`, `area_id`, `dan_id`, `friend_id`, `exec` |
| Competitions | `compe_top.php`, `compe_list.php`, `challenge_history.php` | Tournaments and challenge letters |
| Song picker | `select_song.php[?genre=1..8]` | **Inside the favourite write flow, not a catalogue.** Opened bare it redirects to `index.php`; the way in is the `form_data.php` handoff, and every song links back with `session_flg=1`, which stages state. Read songs from `score_list.php` instead |
| Announcements | `message_list.php`, `message.php?id=` | Notices |
| Rewards / campaign | `campaign_top.php` | **Requires parameters** — opened bare it returns パラメータが不正です |
| FAQ / terms | `other_faq.php`, `other_agreement.php` | Static |
| Generated art | `imgsrc_mydon.php`, `imgsrc_titleplate.php`, `imgsrc_danlabel.php?taiko_no=T`, `imgsrc_dani.php?taiko_no=T&dan=N&img=0`, `imgsrc_tokenplate.php?id=`, `imgsrc_kisekae.php?cos=N&type=T` | Server-rendered and keyed by the card. `imgsrc_dani` and `imgsrc_danlabel` carry state that exists **nowhere in the HTML** |

Errors come as one page shape, heading `エラー`, with two bodies: `パラメータが不正です。` for a
missing or invalid parameter (`rank_list.php` without `taiko_no`, `dan_detail.php` bare,
`campaign_top.php` bare) and `指定されたページは存在しません。` for a page or value that does not
exist (`dan_detail.php?dan=16`, `mypage_comment.php`). Recognise the shape rather than treating it
as "page removed" — but the two bodies do distinguish "bad request" from "nothing there".

## Write edit pages and their ajax targets

Only some pages carry the `_tckt` a write needs: `mypage_top.php`, `score_list.php` and every edit
page do; `score_detail.php`, `index.php` and the history pages do not. Take the token from a page
that has one.

| What you change | Edit page (GET, for `_tckt`) | POST target |
|---|---|---|
| Title | `mypage_title_edit.php` | `ajax/check_ip_title.php`, then `ajax/change_mydon_profile.php` (`mode=title`, field `newTitle`) |
| Title parts | `mypage_titleparts_edit_sp.php` | `ajax/change_mydon_profile.php` |
| Donder name | the `#dialog` form on `mypage_top.php` | `ajax/change_mydon_profile.php` (`mode=name`) |
| My Don costume / colours | `mypage_kisekae.php` | `ajax/check_ip_kisekae.php` then `ajax/change_mydon.php` |
| Game & profile settings | `mypage_other_setting.php` | `ajax/mypage_other.php` |
| 大好きな曲 | `portal_favorite_song_select.php` (+ `?song_del=1` to clear) → picker → back with `session_flg=1` | `ajax/mypage_song.php` |
| お気に入り 30 | `favorite_song_select.php?init=1` to load current, then `?song_no_N=S&session_flg=1` per slot via `form_data.php` → `select_song.php` | `ajax/myfavorite_song.php` (only what was staged) |
| Follow / block | the friend lists | `ajax/follow_on.php`, `follow_off.php`, `friend_block_on.php`, `friend_block_off.php` |
| Challenges | `challenge_form.php` | `ajax/challenge_send.php`, `challenge_respond.php`, `challenge_cancel.php` |
| Competitions | `compe_list.php` and the create form | `ajax/compe_create.php`, `ajax/compe_entry.php` |
| Refresh from the arcade | any page with the ↻ icon | `ajax/update_player.php`, `ajax/update_score.php` |
| Add a card | `card_add.php` | itself (`accessCode` + `_tckt`) |

## The site's own JavaScript

Worth knowing, because it is where the endpoints and their fields are declared:

| File | Covers |
|---|---|
| `js/corner/update.js` | The ↻ refresh, all three plugins — [Refreshing data](Refreshing-Data) |
| `js/corner/mydon.js` | Costume, favourite songs, my comment |
| `js/corner/dialog.js` | The rename dialog and the shared result codes |
| `js/corner/title.js` | The title `<select>` page (`mypage_title_edit.php`) and its result codes |
| `js/corner/title_parts.js` | The title-parts composer |
| `js/corner/setting.js` | `settingComp` — the settings form's serialise-and-append |
| `js/corner/friend.js` | Follow and block |
| `js/corner/battle.js` | Challenges and competitions |
| `js/corner/score.js`, `js/common.js` | Score pages, shared helpers |

## Query parameters that matter

- `genre` — 1–8. The 8 song genres. Fetch each list page separately.
- `level` — 1 easy, 2 normal, 3 hard, 4 oni, 5 ura-oni. The list exposes **all five**, not only the
  4/5 the bookmarklet took. Ura (5) is a **separate entry**, not a variant of oni.
- `song_no` — the song id.
- `taiko_no` — target a specific card; omit to use the current active card. Required by `rank_list`.
- `rank` — 1 Japan, 2 prefecture, 3 world.
- `dan` — 1–19, 五級 through 達人.
- `order_type` — the friend lists' sort.

## Not covered here

`mypage_comment.php` (マイコメント) returns 指定されたページは存在しません — the feature is gone from
the site, though `js/corner/mydon.js` still carries its handler. 挑戦状 is **live**, despite an
earlier note to the contrary; the 工事中 button in the menu is a different item.
