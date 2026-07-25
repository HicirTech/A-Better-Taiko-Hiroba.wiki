# To be verified

Everything this knowledge base does **not** know yet, in one place. The rest of the wiki states only
what was confirmed in a live logged-in session, against a committed fixture, by an executed request,
or read out of the site's own JavaScript; anything short of that lives here instead of being
asserted there.

Each item says what is unknown, why it matters, and how to settle it. When you settle one, move the
answer onto the page it belongs to and delete the entry.

## Writing

- **Why the favourite folder does not save.** `ajax/myfavorite_song.php` answers
  `{"result":0,"errmsg":"更新しました。"}` to exactly the field set the site's own handler builds,
  and the folder stays empty. Something the picker flow establishes is missing — the `favorite_param`
  inputs beside each slot are the first suspect. Until this is understood the endpoint is not
  implementable. → Settle it by watching a **real** save in the browser: fill a slot through
  `曲を選ぶドン！`, save, and compare that request with ours.
  → [Favourite songs](Writing-Favorite-Songs)
- **Why a costume write clears the other slots.** Posting `costume_1=36` with `costume_2…5`
  unchanged returned success and reset those four to `0`, even though `check_ip_kisekae` had
  answered `false`. Is that the "anything not newly chosen comes off" rule applying regardless of the
  pre-check, or an incompatibility specific to that item? → Settle it with a second capture using two
  items known to combine. → [Writing data](Writing-Data)
- **`getStatus`.** Every profile write carries `getStatus=1` and nothing says what else it could be.
- **`bsf`** in the 大好きな曲 write: what it means and what values it takes. It is not on
  `mypage_top.php`; it presumably appears in the picker's confirm step.
  → [Favourite songs](Writing-Favorite-Songs)
- **Whether `X-Requested-With: XMLHttpRequest` is required.** Every captured write sent it. Nobody
  has tried without it.
- **`ajax/mypage_other.php` response.** The settings write has not been executed.
  → [Settings](Writing-Settings)
- **Which settings the arcade overwrites** on the next play. Some of that form may be advisory only.
  → [Settings](Writing-Settings)
- **Title parts:** how an empty part slot must be encoded (the form ships `0`), and whether
  `mode=titleparts` shares the title result codes. → [Title and name](Writing-Titles-and-Name)
- **Response shapes** of the friend endpoints (`follow_on/off`, `friend_block_on/off`) and the
  competition endpoints (`compe_create`, `compe_entry`, `challenge_*`). Read from JavaScript, never
  called — and they affect other people, so they stay uncalled until there is a reason.
  → [Friends and players](Friends-and-Players),
  [Competitions and challenges](Competitions-and-Challenges)
- **`ajax/compe_create.php` fields** and the `status` values of `ajax/challenge_respond.php`.
  → [Competitions and challenges](Competitions-and-Challenges)

## Reading

- **`dan_detail.php?dan=N` structure.** The page was read but not parsed: the exact markers for the
  three songs, the pass conditions, and how cleared / red-cleared / gold-cleared is distinguished.
  Also why 玄人 / 名人 / 超人 / 達人 (16–19) have no page — never attempted, or never linked?
  → [Dan and rankings](Reading-Dan-and-Rankings)
- **`rank_detail.php` row markers.** The table's content is known; the selectors are not.
  → [Dan and rankings](Reading-Dan-and-Rankings)
- **What a public profile exposes** at each `open_status` / `disp_achievement` combination. Only one
  account's view has been seen. → [Friends and players](Friends-and-Players)
- **The サポート譜面 option.** `history_recent_score.php` has a fifth option cell the current
  `OptionFlg` model does not cover. What sets it, and does it appear on `score_detail.php` too?
  → [Reading: history](Reading-History)
- **Reward id coverage.** Owned costumes expose `cos=<id>`; locked ones do not, and titles expose no
  id anywhere but the edit page's `<select>`. Whether songs, tones and ura charts follow the costume
  or the title pattern is unchecked. → [Rewards and unlocks](Reading-Rewards)

## Session and accounts

- **What actually ends a session.** The cookie lasts 30 days, but a session was already dead the
  next afternoon. Idle timeout, absolute lifetime, or something else?
  → [Authentication and accounts](Authentication-and-Accounts)
- **Card add flow.** `card_add.php` opened directly lands on `card_complete.php?result=10001`; the
  real entry path and its tokens have not been walked. → [Page map](Page-Map)

## Fetching

- **Refresh limits.** Whether Hiroba rate-limits or cools down repeated ↻ refreshes, and what it
  returns when it does. Nobody has hammered it, and nobody should just to find out — this one gets
  answered by accident, if ever. → [Refreshing data](Refreshing-Data)
- **The real fetch limits.** How often is actually safe, and whether unusual header/UA combinations
  are flagged. The defaults in [fetch safety](Fetch-Safety) are cautious guesses, not measured
  limits. → [Fetch safety](Fetch-Safety)

## How things get verified

- **A live logged-in session** — navigate, read the DOM, dump the forms. Read-only, and the way most
  of this wiki was written.
- **A committed fixture** — a saved page in `packages/core/test/fixtures`, anonymised, that a test
  asserts against. The strongest form for parsing: it keeps being checked.
- **The site's own JavaScript** (`js/corner/*.js`) — authoritative for endpoints, field names and
  result codes, but it says what the site *would* send, not what the server *answers*. It can also be
  a step behind the server: the title handler's field is `newTitle`, while an older note said
  `setTitle`, and only executing it settled that.
- **An executed request** — the only thing that settles a body and its response. Requires consent,
  because it changes a real account. Four have been done: the refresh, the favourite folder, the
  costume, and the title.
