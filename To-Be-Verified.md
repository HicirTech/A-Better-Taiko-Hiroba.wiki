# To be verified

Everything this knowledge base does **not** know yet, in one place. The rest of the wiki states only
what was confirmed in a live logged-in session, against a committed fixture, or read out of the
site's own JavaScript; anything short of that lives here instead of being asserted there.

Each item says what is unknown, why it matters, and how to settle it. When you settle one, move the
answer onto the page it belongs to and delete the entry.

## The big one: no write has ever been executed

**Unknown:** the real POST body on the wire and the real success response for every write endpoint.

**Known:** the endpoints and their fields, read from the live forms and from `js/corner/*.js`, and
the `result` codes the site's own code branches on. See [Writing data](Writing-Data).

**Why it matters:** every write in this project is built on those field lists. If one field is
encoded differently than the form suggests, the first real write is where we find out.

**How to settle it:** capture one user-driven write per endpoint in a logged-in browser, with the
network panel kept open across the navigation. Each capture changes a real account, so each needs
explicit consent — start with the harmless ones (a favourite song, the title) and read back after.

## Session and accounts

- **Cookie lifetime.** How long `_token_v2` stays valid, and whether the site ever forces a
  re-login mid-session. Matters for deciding when a client should ask the user to log in again
  rather than retrying. → [Authentication and accounts](Authentication-and-Accounts)
- **Card add flow.** `card_add.php` opened directly lands on `card_complete.php?result=10001`; the
  real entry path and its tokens have not been walked. → [Page map](Page-Map)

## Reading

- **`dan_detail.php?dan=N` structure.** The three songs, the pass conditions, and how cleared /
  red-cleared / gold-cleared is marked. This is the only structured source of dan data — the profile
  page renders dan as an image. → [Dan and rankings](Reading-Dan-and-Rankings)
- **`rank_list.php` rows.** The row structure, and whether a table is scoped per song or per genre.
  → [Dan and rankings](Reading-Dan-and-Rankings)
- **`user_profile.php`.** The parameter it takes (`taiko_no`, presumably) and which fields a public
  profile exposes at each `open_status` / `disp_achievement` combination.
  → [Friends and players](Friends-and-Players)
- **History reach.** How far back `history_recent_score.php` goes, and whether its count block is
  per song or per the last-played chart of that song. Decides whether it can drive an incremental
  sync. → [Reading: history](Reading-History)
- **Reward wording.** Whether every reward catalogue marks ownership with exactly
  `…ゲットだドン！`, and whether the item **id** appears in the markup or only the display name. If
  only the name is there, ownership checks have to join on name against the edit page's options.
  → [Rewards and unlocks](Reading-Rewards)

## Writing

- **`ajax/mypage_other.php` response**, and the role of the form's hidden `setting` field.
  → [Settings](Writing-Settings)
- **Which settings the arcade overwrites** on the next play. Some of that form may be advisory only.
  → [Settings](Writing-Settings)
- **Title parts:** the `mode` value `mypage_titleparts_edit_sp.php` posts, and how an empty part
  slot must be encoded. → [Title and name](Writing-Titles-and-Name)
- **`bsf`** in the 大好きな曲 write: what it means and what values it takes. Until it is known, carry
  through whatever the form provided rather than inventing a value.
  → [Favourite songs](Writing-Favorite-Songs)
- **Response shapes** of the friend endpoints (`follow_on/off`, `friend_block_on/off`) and the
  competition endpoints (`compe_create`, `compe_entry`, `challenge_*`). Read from JavaScript, never
  called. → [Friends and players](Friends-and-Players),
  [Competitions and challenges](Competitions-and-Challenges)
- **`ajax/compe_create.php` fields** and the `status` values of `ajax/challenge_respond.php`.
  → [Competitions and challenges](Competitions-and-Challenges)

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
  asserts against. The strongest form: it keeps being checked.
- **The site's own JavaScript** (`js/corner/*.js`) — authoritative for endpoints, field names and
  result codes, but it says what the site *would* send, not what the server *answers*.
- **A captured write** — the only thing that settles a request body and its response. Requires
  consent, because it changes a real account.
