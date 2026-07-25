# To be verified

Everything this knowledge base does **not** know yet, in one place. The rest of the wiki states only
what was confirmed in a live logged-in session, against a committed fixture, by an executed request,
or read out of the site's own JavaScript; anything short of that lives here instead of being
asserted there.

Each item says what is unknown, why it matters, and how to settle it. When you settle one, move the
answer onto the page it belongs to and delete the entry.

## Writing

Six endpoints have been executed and captured. `ajax/mypage_song.php` (大好きな曲), the four friend
endpoints and everything under competitions have not — their contracts come from the site's
JavaScript. Two of the six that *were* run needed something the form did not show, so treat an
unexecuted endpoint's field list as a hypothesis, not a specification. The friend and competition
ones stay unexecuted on purpose: they affect other people.

- **How 大好きな曲 is actually saved.** The picker hands back
  `mypage_top.php?song_no=<id>&session_flg=1&bsf=0`, but following that link stages nothing visible
  and no page state exposes the `#song_no` / `#bsf` pair that `favoriteSongComp` reads. The endpoint
  has never been executed. → Settle it by recording one real save done by hand in the browser.
  → [Favourite songs](Writing-Favorite-Songs)
- **Which costumes are sets.** Equipping a きぐるみ (a set) takes the other clothes off — that is the
  game's rule, and the server applies it silently. What is missing is a way to *know in advance*
  which items behave that way, so a UI can warn before the user commits. The slot is a hint
  (`costume_1` = きぐるみ) but not an answer for future categories.
  → [Writing data](Writing-Data)
- **What the rename word filter rejects.** `tim1` was refused as 不適切用語, `Timm` accepted.
  → [Title and name](Writing-Titles-and-Name)
- **`getStatus`, and why `detail._tckt` comes back fresh for `mode=name` but empty for
  `mode=title`.** Both writes succeed either way. Filed as site behaviour to carry through, not as a
  puzzle to solve — send `getStatus=1` as the page does, and re-GET a token when the response does
  not give you one. → [Title and name](Writing-Titles-and-Name)
- **Whether more writes hide fields outside the form.** Two of six did: the folder needs staging
  GETs, the settings form needs two appended fields and five repeated ones. Read every submit
  handler before implementing its endpoint.
- **Why one refresh changed 大好きな曲.** The arcade does not edit Hiroba settings, yet a refresh
  moved that field from 未設定 to a song with no web write involved. Either it is play data rather
  than a setting, or a pending value finally synced. → [Refreshing data](Refreshing-Data)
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
- **What a public profile exposes** at each `open_status` / `disp_achievement` combination. Only
  matters for reading *other* players — your own account always shows you everything.
  → [Friends and players](Friends-and-Players)
- **What sets サポート譜面.** The flag exists only on `history_recent_score.php`; nothing says when
  it lights up. → [Reading: history](Reading-History)
- **What a locked row looks like** in the song, tone and ura catalogues. Every row was owned on the
  verified account, so only the costume catalogue's locked shape has been seen.
  → [Rewards and unlocks](Reading-Rewards)

## Session and accounts

- **What actually ends a session.** The cookie lasts 30 days, but a session was already dead the
  next afternoon. Idle timeout, absolute lifetime, or Namco's own disconnect handling — unknown, and
  possibly not knowable from outside. The answer this project needs is not the mechanism but the
  posture: assume it dies, keep re-login cheap.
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
  because it changes a real account. Six have been done: the refresh, the favourite folder, the
  costume (twice), the title, the settings and the rename. Each was captured, read back, and
  restored to its previous value.
