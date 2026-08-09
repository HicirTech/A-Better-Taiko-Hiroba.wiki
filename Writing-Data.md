# Writing data

Hiroba is not read-only. Title, name, My Don, settings, favourites and relationships can all be
changed, and this project does it through a better UI/CLI than the site. Every write has a side
effect on a real account, so the rules here are conservative by design.

This page is the pattern and the index. The field lists live on the page for each area.

## The one pattern

Every write is the same shape:

```
1. GET the edit page          → parse the _tckt (CSRF token, 32 chars) AND the current field values
2. Change only the target field
3. POST the full field set to ajax/*.php   (include _tckt)
4. GET again and read back    → confirm the value actually changed
5. Record the old value       → so the change can be undone
```

`_tckt` — the CSRF token — is present in every write form, usually as `#content #_tckt`. Do
**not** blindly retry a POST — a duplicate submit can double-apply. Keep the rate conservative.

**Send `X-Requested-With: XMLHttpRequest`.** It is not optional. Without it the ajax endpoints
answer **HTTP 200 with an HTML error page** — `エラー / リクエストされたページは存在しません` —
instead of JSON. A client that checks only the status code will read a success that never happened,
and a JSON parser will throw on markup. Check the content type, not the status.

Several forms post their **entire** field set, not just the changed field
([settings](Writing-Settings), the [30 favourite slots](Writing-Favorite-Songs)). For those, "read
current values first" is not politeness, it is the difference between changing one thing and
resetting the rest.

### Choose, then save — Hiroba's staging pattern

Wherever a write involves **picking** something, the site walks you through two moves. The pick is
an ordinary **GET** that writes the choice into the server-side session; the save is the POST that
makes it permanent. Nothing in the POST's field list says a GET came first.

| Write | The staging GET | Then | Is the GET required? |
|---|---|---|---|
| お気に入り folder, per slot | `favorite_song_select.php?song_no_<slot>=<id>&session_flg=1` | POST all 30 slots | **Yes** |
| 大好きな曲, set | `portal_favorite_song_select.php?song_no=<id>&session_flg=1&bsf=0` | POST `song_no`, `bsf` | **No** |
| 大好きな曲, clear | `portal_favorite_song_select.php?song_del=1` | POST with both fields empty | **No** |

**That last column is the whole point, and it cannot be read off the markup.** Both pages present
the same choose-then-save shape, and only one of them enforces it. Verified 2026-08-09: a bare POST
to `ajax/mypage_song.php` carrying `song_no=1370` wrote 1370 while the server-side staged value was
still 1383 — the body won, with no staging GET at any point. The folder, sent the same way, answers
success and changes nothing. So the staging GET is the **picker's** mechanism; whether the endpoint
*depends* on it is a separate question, and the only way to answer it is to send the write both
ways and read back.

The picker pages (`select_song.php`, reached through the `form_data.php` handoff) exist only to
produce those links, which is why they cannot be read as catalogues
([score list](Reading-Score-List)).

Two consequences, both learned by getting them wrong:

- **A save without its staging can succeed and do nothing.** The folder answered
  `{"result":0,"errmsg":"更新しました。"}` to a POST whose slot was never staged. 大好きな曲, given
  the same treatment, wrote correctly — do not generalise either result to the other endpoint.
- **Staging without its save does nothing, and looks convincing.** After `song_del=1` the edit page
  shows 未設定 — but leave without pressing 設定 and the choice is dropped. The edit page's own
  rendering is the staged state, not the saved one, so it cannot be used as a read-back.

So the read-back rule has a sharper form here: **the page you staged on is never the page that tells
you whether it saved.**

## Every write endpoint

Seven of these have been **executed and captured** — the refresh, the favourite folder, the
costume, the title, the settings, the rename, and 大好きな曲, which has now been driven both ways:
set and cleared, each read back and put back. The rest are read from the site's own forms and
JavaScript:
endpoints and fields are certain, responses are what the site's code branches on. See
[To be verified](To-Be-Verified) for what that leaves open.

| Area | POST | Body | Details |
|---|---|---|---|
| Title | `ajax/change_mydon_profile.php` | `mode=title`, `getStatus`, `newTitle`, `_tckt` | [Titles and name](Writing-Titles-and-Name) |
| Title pre-check | `ajax/check_ip_title.php` | `mode`, `newTitle` | [Titles and name](Writing-Titles-and-Name) |
| Title parts | `ajax/change_mydon_profile.php` | `newTitle10/11/12`, `setTitle`, `mode`, `_tckt` | [Titles and name](Writing-Titles-and-Name) |
| Donder name | `ajax/change_mydon_profile.php` | `mode=name`, `oldName`, `newName`, `_tckt` | [Titles and name](Writing-Titles-and-Name) |
| My Don costume / colours | `ajax/change_mydon.php` | `color_body/limb/face`, `costume_1…5`, `_tckt` | below |
| Costume pre-check | `ajax/check_ip_kisekae.php` | the serialised costume form | below |
| Game & profile settings | `ajax/mypage_other.php` | ~25 fields | [Settings](Writing-Settings) |
| 大好きな曲 | `ajax/mypage_song.php` | `song_no`, `bsf`, `_tckt` — from `portal_favorite_song_select.php` | [Favourite songs](Writing-Favorite-Songs) |
| お気に入り 30 | `ajax/myfavorite_song.php` | `song_no_1…30`, `_tckt` | [Favourite songs](Writing-Favorite-Songs) |
| Follow / unfollow | `ajax/follow_on.php` / `ajax/follow_off.php` | `taiko_no`, `_tckt` | [Friends](Friends-and-Players) |
| Block / unblock | `ajax/friend_block_on.php` / `ajax/friend_block_off.php` | `taiko_no`, `_tckt` | [Friends](Friends-and-Players) |
| Challenges | `ajax/challenge_send.php`, `challenge_respond.php`, `challenge_cancel.php` | see the page | [Competitions](Competitions-and-Challenges) |
| Competitions | `ajax/compe_create.php`, `ajax/compe_entry.php` | see the page | [Competitions](Competitions-and-Challenges) |
| Refresh score data | `ajax/update_score.php` (`update_player.php` is a 404 — dead code) | `_tckt` | [Refreshing data](Refreshing-Data) |
| Add a card | `card_add.php` | `accessCode`, `_tckt` | [Authentication](Authentication-and-Accounts) |

The refresh endpoints are listed here deliberately: they take a `_tckt` and cost Hiroba a game-server
call, so they are writes, not reads.

## My Don costume — `ajax/change_mydon.php`

Edit page: `mypage_kisekae.php`.

| Field | Value |
|---|---|
| `_tckt` | CSRF token |
| `color_body` / `color_limb` / `color_face` | colour ids |
| `costume_1` … `costume_5` | costume ids, in the page's slot order: きぐるみ / あたま / からだ / メイク / ぷちキャラ |

Matches the [costume model](Reading-Profile-and-MyDon). The page's own submit handler first posts the
serialised form to **`ajax/check_ip_kisekae.php`**, which answers `{"result": true|false}`:

- `false` — plain confirmation, "これにきせかえますか？".
- `true` — the chosen combination contains items that **cannot be combined**, and the site warns
  「組合せできない称号やきせかえが含まれています。OKするとあたらしく選んだもの以外は外れます」 —
  anything not newly chosen will be taken off.

Run the same pre-check rather than skipping to the save, and treat `true` as "this write will drop
other slots".

### The set rule

きぐるみ is the **set** category: one item that dresses the whole Don. Equipping one takes the other
clothes off. The site states the rule in its own code — `$.checkCostumes` in `js/corner/mydon.js`:

```js
if ($('#costume_' + type).attr('value') == 0) return;
switch (type) {
  case 1:                       // きぐるみ chosen
    $('#costume_2, #costume_3, #costume_4, #costume_5').attr('value', 0);
    break;
  case 2: case 3: case 4: case 5:   // any single piece chosen
    $('#costume_1').attr('value', 0);
    break;
}
```

The slots map to the page's tabs one to one:

| Slot | Tab | Category |
|---|---|---|
| `costume_1` | `#tab-cos-kigu` | きぐるみ — the set |
| `costume_2` | `#tab-cos-head` | あたま |
| `costume_3` | `#tab-cos-body` | からだ |
| `costume_4` | `#tab-cos-make` | メイク |
| `costume_5` | `#tab-cos-acce` | ぷちキャラ |

So it cuts both ways: a set clears the four pieces, and any piece clears the set. **ぷちキャラ is
cleared too** — it is `costume_5`, inside the `case 1` list. A captured write agrees with the code:
setting `costume_1=36` while posting `costume_2…5` unchanged (`59/68/37/126`) came back with all
four at `0`, ぷちキャラ included. If the arcade treats a petit chara as compatible with a set, the
web does not.

Colours are untouched by any of this — `color_body` / `color_limb` / `color_face` are separate
fields, and a colour-only write leaves all five costume slots alone (verified).

The web behaves the same way the game does — this is the game's rule, not a stricter web
implementation.

The pre-check is about something else entirely. `check_ip_kisekae` answered `false` in both writes,
and "IP" reads as *intellectual property*: players report costumes refused with
「ご利用の国・地域では使用できません」, so collaboration items appear to be region-locked and this is
the call that detects it. A UI that wants to warn before the user commits has to apply
`checkCostumes` itself for the set rule, and rely on the pre-check only for the licensing one.

Capture the whole set before writing, verify the whole set after, and treat "the server changed a
field I didn't ask about" as a normal outcome here rather than an anomaly.

Validate that a chosen costume is unlocked, against [rewards](Reading-Rewards), before posting.

## What a captured write actually looks like

Four writes were executed against a real account and recorded. Request bodies are
`application/x-www-form-urlencoded`; every response came back `application/json`.

| Endpoint | Body sent | Response |
|---|---|---|
| `ajax/update_score.php` | `_tckt=<32>` | `{"result":0,"back_url":"https://donderhiroba.jp/score_list.php?genre=1"}` |
| `ajax/check_ip_kisekae.php` | the whole costume field set | `{"result":false}` |
| `ajax/change_mydon.php` | `_tckt`, `color_body/limb/face`, `costume_1…5` | `{"result":0,"errmsg":"更新しました。","_tckt":""}` |
| `ajax/check_ip_title.php` | `mode=title&newTitle=791` | `{"result":false}` |
| `ajax/change_mydon_profile.php` | `_tckt`, `mode=title`, `getStatus=1`, `newTitle=791` | `{"result":0,"mode":"title","detail":{"value":791,"value_name":"電脳神化 Ver.3.0","_tckt":""},"err_reason":0,"err_message":""}` |
| `ajax/myfavorite_song.php` | `_tckt`, `song_no_1…30` (after staging) | `{"result":0,"errmsg":"更新しました。"}` |
| `ajax/mypage_song.php` | `song_no=1383&bsf=0&_tckt=<32>` — **no staging needed** | `{"result":0}` — the site alerts 設定を更新しました。and goes to `mypage_top.php` |
| `ajax/mypage_song.php`, clearing | `song_no=&bsf=&_tckt=<32>` — **no `song_del=1` needed** | the same; my page then reads 未設定 |
| `ajax/mypage_other.php` | the form **plus** appended fields (see [settings](Writing-Settings)) | `{"result":0,"errmsg":""}` — and `{"result":600,"errmsg":"パラメータが不正です。"}` without them |
| `ajax/change_mydon_profile.php` | `_tckt`, `mode=name`, `oldName`, `newName` | `{"result":0,"mode":"name","detail":{"value":"Timm","value_name":"Timm","_tckt":"<fresh 32>"},…}` |

Five lessons came out of doing it, each of which would have been a bug in this project:

- **`result: 0` does not mean the value was written.** The favourite-folder save returns success
  whether or not the slots were staged first. Sent without staging, it changes nothing and still
  answers 更新しました — see [favourite songs](Writing-Favorite-Songs).
- **Read back through the parameter that loads current state.** `favorite_song_select.php` opens
  empty — a "choose a new set" form — unless you ask for `?init=1`, which fills it with the saved
  folder and its ids. Reading the bare URL back makes every save look like a failure. Getting this
  wrong cost a real folder: a save that looked like a no-op had in fact replaced nine songs with one,
  and restoring it meant recovering titles from a screenshot.
- **A write can need a prior step.** That folder is saved in two moves — a `session_flg=1` GET per
  slot, then the POST. Nothing in the POST's field list hints at it.
- **The body is not the form.** Serialising the settings form and posting it returns
  `result: 600`; the page's handler appends two fields that are not in the form and repeats five
  that are. Read the submit handler, not just the markup — for **every** endpoint, since two of the
  six have now turned out to need something the form does not show.
- **A write can change fields you did not ask it to.** Setting `costume_1` while posting the other
  four slots unchanged came back with `costume_2…5` reset to `0`. Read back the **whole** field set
  after a write, not just the field you meant to change, and keep the whole previous set for undo.
- **A field name from a form is not the field name the server wants.** The title endpoint takes
  `newTitle`; the `setTitle` in the form is a button state that is never posted. Posting it returns
  a validation-shaped error that points at the wrong thing. The title-parts form does the same in
  reverse — inputs named `newTitle10/11/12`, posted as `newTitle1/2/3`, because the handler reads
  them by **id**. Read the handler; the markup lies.

## Response shape and result codes

The profile writes reply with JSON and the site branches on `result`:

| `result` | Meaning |
|---|---|
| `0` | Saved |
| `3` | Saved in the database, **but the game-server sync failed** — the site asks the user to set it again |
| `1` | Input rejected (`err_message` says why) |
| `2` | Database update failed |
| `705` | Stale page — re-GET for a fresh `_tckt`, do not retry the same POST |
| `900` / `901` | Maintenance |

Only `0` is a clean success. `3` is the trap: the value is in Hiroba but not in the game, so a
read-back of the web page would agree while the arcade still disagrees. Surface it to the user as a
partial success.

## Safety rules for writes

- Validate the target is legal (owned title, unlocked costume, a value from the option list)
  **before** any POST.
- Read back after every write, **on the page that displays the saved state** — which is often not the
  edit page. Treat "not changed on read-back" as a failure, not a success, and `result: 3` as partial.
- Store the previous value — the whole field set, where the form posts all of it — so every write is
  undoable.
- No blind retry. One POST per intended change.
- Do each first-time write only with the user's explicit consent.
- Writes that touch other players (follow, block, challenge) happen only on a direct user action,
  never as part of a sync.
