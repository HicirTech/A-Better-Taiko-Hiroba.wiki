# Friends and other players

Hiroba's social side: three relationship lists, a player search, other players' profiles, and the
four small writes that change a relationship. Unlike the score pages, most of this is about
**other people's** data — the privacy rules in [fetch safety](Fetch-Safety) apply with more force.

## The lists (Verified 2026-07-25)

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

## Player search — `user_search.php` (Verified 2026-07-25)

A plain GET form; the results come back on the same URL.

| Field | Values |
|---|---|
| `keyword` | Donder name or taiko number |
| `area_id` | 48 options — 指定なし plus the 47 prefectures |
| `dan_id` | 16 options — 指定なし, 五級…十段 |
| `friend_id` | `0` any / `1` follows only / `2` followers only / `3` friends only |
| `exec` | hidden, marks the form as submitted |

`area_id` here is the **prefecture** list, unlike `country_code` in
[settings](Writing-Settings) — a Japanese player has a prefecture, an overseas one has a country.

## Other players — `user_profile.php`

Another card's public page. What it shows depends on that player's プロフィール公開設定
(`open_status`) and 成績表示 (`disp_achievement`) — see [settings](Writing-Settings). A player who
never opened their profile shows very little, and that is the correct, expected result, not a
parse failure.

**To confirm:** the exact parameter (`taiko_no`) and the fields a public profile exposes.

## The relationship writes (Verified 2026-07-25, read from `js/corner/friend.js`)

All four take the same body and follow the [one write pattern](Writing-Data):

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

**To confirm:** the JSON response shape of the four endpoints. They were read from the site's
JavaScript; no call was made.
