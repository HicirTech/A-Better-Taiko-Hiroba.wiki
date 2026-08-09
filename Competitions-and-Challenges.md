# Competitions and challenges

大会・挑戦状 — player-run tournaments and one-on-one challenge letters. This is the largest write
surface on Hiroba and the least relevant to a score browser, so it is documented for completeness and
marked as out of scope for now.

## This corner is live

Not under construction, and this is the best-evidenced claim on the page. All 52 captured logged-in
content pages carry the same footer, and every one of them carries both of these — the only pages
that carry neither are the error pages, the logged-out page and the FAQ:

- **大会挑戦状**, a real button in the フレンド menu, `<a href="compe_top.php">`. Following it returns
  a working page.
- **工事中**, a separate button in the その他 menu with **no `href` at all** — just
  `<a onclick="javascript:alert('工事中だドン！')">`. It is its own menu item, next to
  ご質問・お問い合わせ, and it has never had anything to do with 挑戦状.

`compe_top.php` itself shows a live challenge budget — 「あと5件挑戦状を送れるドン！」, rendered in
the captured page — a 挑戦状を送る button, a 大会を検索 button, and a 大会を作る button. An earlier
note on this wiki said the corner was under construction; the 工事中 button is what that note was
looking at.

## The pages

*Provenance: `compe_top.php`, `compe_list.php` and `challenge_history.php` were captured on
2026-08-09 and everything said about them below is re-checkable in
`reference/hiroba-pages/`. `challenge_form.php` and `compe_form.php` have **never been captured** —
what this page says about them is a single live-session reading plus the field names `battle.js`
uses, and it is marked as such.*

| URL | What it is | Evidence |
|---|---|---|
| `compe_top.php` | The hub: challenge budget, incoming challenges, competitions you are in, official competitions | capture |
| `compe_list.php` | Search competitions | capture |
| `challenge_history.php` | Past challenges | capture |
| `challenge_form.php` | Send a challenge letter | live only |
| `compe_form.php` | Create a competition | linked only — never opened |

### The hub — `compe_top.php`

From the capture:

- Three bands: 挑戦状, 参加中の大会, and 開催中の公式大会. On the captured account all three were
  empty — 「挑戦状はないドン！」, 「参加中の大会がないドン！」, 「開催中の公式大会はないドン！」 — so
  **no populated row of any of the three has ever been seen.**
- The challenge budget line 「あと5件挑戦状を送れるドン！」 sits above the 挑戦状を送る button, which
  links to `challenge_form.php`.
- 大会を作る is not a link. An inline handler checks three hidden inputs — `isCompeJoin`,
  `isCompeCreat`, `isMaintenance` — and refuses with a specific alert for each (already in a
  competition, already running one, or 「大会の作成は朝までできないドン！」) before sending you to
  `compe_form.php`. All three were empty in the capture.
- Archive links: `compe_list.php?is_bng_compe=0&is_past=1` for your own past competitions and
  `?is_bng_compe=1&is_past=1` for past official ones; `challenge_history.php` for past challenges.
- It loads `battle.js` and binds `$( '.challengecansel' ).challengeCancel();` — the cancel action for
  a challenge you sent, which had no row to attach to. The misspelled class is the site's, not a typo
  here; match it exactly.
- It also renders a ↻ (`a[id="BattleUpdate"]`, bound to `UpdateBattle`) and carries **no `_tckt`**,
  which is the same broken combination as `score_detail.php` — see
  [Refreshing data](Refreshing-Data).

### Competition search — `compe_list.php`

A GET form, `action="compe_list.php"`, with no `_tckt`. Every field below is in the capture:

| Field | What the page ships |
|---|---|
| `name` | text, `maxlength="20"` — the label says 20文字以内 |
| `master` | text, `maxlength="12"` — the organiser's name |
| song picker | the 曲をえらぶ button retargets the form to `form_data.php` with `list_type=song` and `mode=0`, the same handoff my-page and the favourite editors use |
| `friend_range` | select: `0` 誰でも / `1` フレンドのみ / `2` フレンド・フォロワーのみ |
| `compe_days` | select, **12 options**, but the values are not 0–11: `0` 大会終了日指定なし, `100` 大会終了が本日中, then `1`–`10` for 大会終了まで N 日以上 |
| `competag[]` | three checkboxes: `1` 誰でも歓迎, `2` 初心者歓迎, `3` 上級者歓迎 |
| hidden | `mode` (`0` when opening the picker, set to `1` by the 検索 button), `from`, `list_type` |

The capture is the empty form. **What a result row looks like has never been seen** — the search was
not run.

### Past challenges — `challenge_history.php`

Captured, and empty: 「まだ対戦していないドン！」. It does not load `battle.js` and carries no `_tckt`,
so it is read-only. Two structural things are visible even with no rows:

- It paginates with `jquery.autopager` over `.festival` blocks and an `a[rel=next]` link.
- Each row's `.progressArea` holds a bare number, which the page's own script turns into a bar and a
  verdict: **> 50 is 勝利, < 50 is 敗北, exactly 50 is 引き分け.** So the row's win/loss is a
  percentage in the HTML, not a word — a parser should read the number, not look for the label.

### Challenge form — `challenge_form.php`

**No capture.** Read once in a live session, and never re-checked:

- a song picker, an opponent search, `challenge_days` with 11 options (the day it is accepted, or
  1–10 days after), and `comment` as one of five fixed radio options — free text is not allowed.
- it carries `_tckt`.

`battle.js` corroborates the *shape* of that reading but not the counts: it reads `comment` from
`input[name="comment"]:checked` and `level` from `input[name="level"]:checked` (so both are radios,
not text), `challenge_days` from `select[name="challenge_days"]`, and `song_no`, `taiko_no` and
`_tckt` from ids on the page. How many options each of those has is still one glance's worth of
evidence. A capture of `challenge_form.php` would settle it, and reading that page sends nothing.

## The writes

*Read from `js/corner/battle.js` (22 KB, saved 2026-08-09). **None of them has been called**, and
none of them should be: every one affects another player. Site JS says what the client would send; it
says nothing about what the server answers, so treat every field list here as a hypothesis.*

`battle.js` defines nine jQuery plugins. Eight of them POST, across **seven** endpoints; the ninth,
`changeDisplay`, only shows or hides an error block. Every POST is identical in shape:
`async: false`, `cache: false`, `timeout: 3000`, and a `confirm()` the user must accept first.

| Action | POST | Body | Plugin |
|---|---|---|---|
| Create a competition | `ajax/compe_create.php` | `compename`, `song_cnt`, `song_no_1..3`, and for each of the three songs `_level`, `_song_speed`, `_doron_flg`, `_abecobe_flg`, `_song_random`; then `member_count`, `member_area`, `title`, `compe_days`, `comment`, `competag` (an array), `_tckt` | `festivalRegist` |
| Enter a competition | `ajax/compe_entry.php` | `entry`, `_tckt` | `festivalEntry`, `festivalEntryLabelClick` — two plugins, identical body |
| Apply to cancel participation | `ajax/compe_cancel_create.php` | `_tckt` only | `festivalCancelCreate` |
| Cancel participation | `ajax/compe_cancel.php` | `_tckt` only | `festivalCancel` |
| Send a challenge | `ajax/challenge_send.php` | `song_no`, `level`, `taiko_no`, `comment`, `challenge_days`, `song_speed`, `doron_flg`, `abecobe_flg`, `song_random`, `_tckt` | `battleEntry` |
| Accept / decline | `ajax/challenge_respond.php` | `challenge_id`, `status`, `challenger_taiko_no`, `_tckt` | `compChallenger` |
| Cancel a challenge you sent | `ajax/challenge_cancel.php` | `challenge_id`, `_tckt` | `challengeCancel` |

Four details worth carrying:

- **`status` is 1 accept / 2 decline.** `compChallenger` reads it from the clicked element's
  `jq_status` attribute and refuses anything else. On success it navigates to
  `challenge_detail.php?challengeid=<id>` for an accept and back to `compe_top.php` for a decline —
  which is the only place `challenge_detail.php` is named anywhere.
- **A challenge carries play options** (`song_speed`, `doron_flg`, `abecobe_flg`, `song_random`) —
  the same option vocabulary as [score detail](Reading-Score-Detail) and the
  [default play options](Writing-Settings). A competition carries them **per song**, three songs
  deep.
- **Entering an official competition has a client-side gate.** If the page ships an
  `input[name="entry_check"]`, `battle.js` disables the entry button on load, clears the tick on
  browser-back, and refuses the POST until 大会ルールに同意します is checked. There is also a
  `no_reload` flag deciding whether the page reloads afterwards. None of that is a server rule as far
  as anything here shows — it is what the client enforces.
- **`challenge_respond` and `challenge_cancel` carry the most detailed result-code branching in the
  saved scripts.** Respond branches on 0, 1 (expired), 3 (the game server call failed and will
  retry), 4 (user not active), 5 (challenger withdrew), 8 (双打 display setting must be on), 705, 900
  and 901. Cancel branches on 0, 1 (not yours), 2 (already accepted), 3 (already declined), 301, 705,
  901. Every one of those is a string in the JavaScript; **no response from any of these endpoints
  has ever been observed.**

The competition create form's own fields are known only through `festivalRegist` reading them, since
`compe_form.php` was never opened — the form may well ship more than the plugin picks up, as several
other Hiroba forms do ([Writing data](Writing-Data)).

## Scope

Out of scope for this project for now: challenges and competitions involve other players and have
social consequences that a data client should not automate. They also stay **uncalled during
research** — reading a captured page is free, but posting to any endpoint above sends a real letter
to a real person. If this is ever built, the same [write rules](Writing-Data) apply, and sending
anything to another player must be an explicit, one-off user action.

Open questions about this page are collected in [To be verified](To-Be-Verified).
