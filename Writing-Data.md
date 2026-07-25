# Writing data

Hiroba is not read-only. Title, name, My Don, settings, favourites and relationships can all be
changed, and this project does it through a better UI/CLI than the site. Every write has a side
effect on a real account, so the rules here are conservative by design.

This page is the pattern and the index. The field lists live on the page for each area.

## The one pattern (Verified)

Every write is the same shape:

```
1. GET the edit page          → parse the _tckt (CSRF token, 32 chars) AND the current field values
2. Change only the target field
3. POST the full field set to ajax/*.php   (include _tckt)
4. GET again and read back    → confirm the value actually changed
5. Record the old value       → so the change can be undone
```

`_tckt` (`CSRF_FIELD` in `constants.ts`) is present in every write form, usually as
`#content #_tckt`. Do **not** blindly retry a POST — a duplicate submit can double-apply. Keep the
rate conservative.

Several forms post their **entire** field set, not just the changed field
([settings](Writing-Settings), the [30 favourite slots](Writing-Favorite-Songs)). For those, "read
current values first" is not politeness, it is the difference between changing one thing and
resetting the rest.

## Every write endpoint (Verified 2026-07-25)

Read from the site's own JavaScript and forms. No call was made for the ones marked *unexecuted* —
the endpoint and fields are certain, the responses are as the site's code branches on them.

| Area | POST | Body | Details |
|---|---|---|---|
| Title | `ajax/change_mydon_profile.php` | `mode=title`, `getStatus`, `setTitle`, `_tckt` | [Titles and name](Writing-Titles-and-Name) |
| Title parts | `ajax/change_mydon_profile.php` | `newTitle10/11/12`, `setTitle`, `mode`, `_tckt` | [Titles and name](Writing-Titles-and-Name) |
| Donder name | `ajax/change_mydon_profile.php` | `mode=name`, `oldName`, `newName`, `_tckt` | [Titles and name](Writing-Titles-and-Name) |
| My Don costume / colours | `ajax/change_mydon.php` | `color_body/limb/face`, `costume_1…5`, `_tckt` | below |
| Costume pre-check | `ajax/check_ip_kisekae.php` | the serialised costume form | below |
| Game & profile settings | `ajax/mypage_other.php` | ~25 fields | [Settings](Writing-Settings) |
| 大好きな曲 | `ajax/mypage_song.php` | `song_no`, `bsf`, `_tckt` | [Favourite songs](Writing-Favorite-Songs) |
| お気に入り 30 | `ajax/myfavorite_song.php` | `song_no_1…30`, `_tckt` | [Favourite songs](Writing-Favorite-Songs) |
| Follow / unfollow | `ajax/follow_on.php` / `ajax/follow_off.php` | `taiko_no`, `_tckt` | [Friends](Friends-and-Players) |
| Block / unblock | `ajax/friend_block_on.php` / `ajax/friend_block_off.php` | `taiko_no`, `_tckt` | [Friends](Friends-and-Players) |
| Challenges | `ajax/challenge_send.php`, `challenge_respond.php`, `challenge_cancel.php` | see the page | [Competitions](Competitions-and-Challenges) |
| Competitions | `ajax/compe_create.php`, `ajax/compe_entry.php` | see the page | [Competitions](Competitions-and-Challenges) |
| Refresh player / score | `ajax/update_player.php` / `ajax/update_score.php` | `_tckt` | [Refreshing data](Refreshing-Data) |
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
serialised form to **`ajax/check_ip_kisekae.php`**, uses the reply to build a confirmation message,
and only then posts to `ajax/change_mydon.php` — so some costumes carry a condition (a collaboration
item, most likely) that the site checks before saving. Any client doing this write should run the
same pre-check rather than skipping to the save.

Validate that a chosen costume is unlocked, against [rewards](Reading-Rewards), before posting.

## Response shape and result codes (Verified 2026-07-25)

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

## What is still unverified

- **No write has been executed by this project.** Field lists come from the live forms and the
  site's JavaScript; the exact POST body on the wire and the success response for each endpoint must
  be captured during a user-driven write. Do that with explicit consent — the first write changes a
  real account.
- Which settings the arcade may overwrite on the next play.
- The response shapes of the friend, competition and settings endpoints.

## Safety rules for writes

- Validate the target is legal (owned title, unlocked costume, a value from the option list)
  **before** any POST.
- Read back after every write; treat "not changed on read-back" as a failure, not a success, and
  treat `result: 3` as partial.
- Store the previous value — the whole field set, where the form posts all of it — so every write is
  undoable.
- No blind retry. One POST per intended change.
- Do each first-time write only with the user's explicit consent.
- Writes that touch other players (follow, block, challenge) happen only on a direct user action,
  never as part of a sync.
