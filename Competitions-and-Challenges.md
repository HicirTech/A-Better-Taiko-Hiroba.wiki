# Competitions and challenges

大会・挑戦状 — player-run tournaments and one-on-one challenge letters. This corner is **live**, not
under construction: the site shows a challenge budget (`あと5件挑戦状を送れるドン！`) and lets you
create and search competitions. The 工事中 button elsewhere in the menu is a different, unrelated
item.

This is the largest write surface on Hiroba and the least relevant to a score browser, so it is
documented for completeness and marked as out of scope for now.

## The pages (Verified 2026-07-25)

| URL | What it is |
|---|---|
| `compe_top.php` | The hub: challenge budget, incoming challenges, competitions you are in, official competitions |
| `compe_list.php` | Search competitions |
| `challenge_form.php` | Send a challenge letter |
| `challenge_history.php` | Past challenges |

### Competition search — `compe_list.php`

GET form: `name` (competition name, ≤20 chars), `master` (organiser), a song picker,
`friend_range` (`0` anyone / `1` friends only / `2` friends and followers),
`compe_days` (12 options, from 終了日指定なし to 終了まで10日以上), and `competag[]` checkboxes
(誰でも歓迎 / 初心者歓迎 / 上級者歓迎).

### Challenge form — `challenge_form.php`

A song picker, an opponent search, `challenge_days` (11 options: the day it is accepted, or 1–10
days after), and `comment` as one of five fixed radio options — free text is not allowed. Carries
`_tckt`.

## The writes (Verified 2026-07-25, read from `js/corner/battle.js`)

| Action | POST | Body |
|---|---|---|
| Send a challenge | `ajax/challenge_send.php` | `song_no`, `level`, `taiko_no`, `comment`, `challenge_days`, `song_speed`, `doron_flg`, `abecobe_flg`, … , `_tckt` |
| Accept / decline | `ajax/challenge_respond.php` | `challenge_id`, `status`, `challenger_taiko_no`, `_tckt` |
| Cancel a challenge | `ajax/challenge_cancel.php` | `challenge_id`, `_tckt` |
| Create a competition | `ajax/compe_create.php` | the create form's fields |
| Enter / leave a competition | `ajax/compe_entry.php` | `entry`, `_tckt` |

Note that a challenge carries **play options** (`song_speed`, `doron_flg`, `abecobe_flg`) — the same
option vocabulary as [score detail](Reading-Score-Detail) and the
[default play options](Writing-Settings).

## Scope

Out of scope for this project for now: challenges and competitions involve other players and have
social consequences that a data client should not automate. If this is ever built, the same
[write rules](Writing-Data) apply, and sending anything to another player must be an explicit,
one-off user action.

**To confirm:** every field of `ajax/compe_create.php`, the `status` values of
`challenge_respond.php`, and the response shapes. These were read from the site's JavaScript; no
call was made.
