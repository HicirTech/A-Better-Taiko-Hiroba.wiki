# To be verified

The open questions that block work or would change a decision, in one place. Each item says what is
unknown, why it matters, and how to settle it. When you settle one, move the answer onto the page it
belongs to and delete the entry.

**What this page is not.** It used to open by claiming that everything the wiki does not know is
here, and that the rest of the wiki states only what was confirmed. Neither is true. Several of the
reading pages carry their own **Still open** lists — [score detail](Reading-Score-Detail),
[score list](Reading-Score-List), [history](Reading-History) and
[refreshing data](Refreshing-Data) — and most of what is on them is **not** mirrored here; other
pages mark inferences inline instead. The fuller record of what a page does not know is that page.
This one is the shortlist, and it is not complete. And the wiki has repeatedly asserted things it had not
confirmed — [Home](Home) keeps the list of how that has gone wrong. Treat a claim with no stated
footing as unverified, not as verified-and-unlabelled.

## Writing

Eight **areas** have been executed and captured, across **eight distinct write endpoints** — the
table on [writing data](Writing-Data) is the count that is true. **Title parts** was the last to be
settled: on 2026-08-09 it was written twice, composed and then cleared, each read back and put back.
The four friend endpoints and everything under competitions have not been run; their contracts come
from the site's JavaScript. Five of the eight areas that *were* run needed something the form did not
show — title parts among them, whose inputs are named `newTitle10/11/12` and posted as
`newTitle1/2/3`. Treat an unexecuted endpoint's field list as a hypothesis, not a specification. The
friend and competition ones stay unexecuted on purpose: they affect other people.

- **What the rename filter actually rejects, and after how long.** One candidate name was refused as
  不適切用語 and a second, differing only slightly, was accepted; players report the same message for
  renaming again too soon. Both a word list and an interval are plausible and neither is knowable
  from outside. Surface `err_message`; do not model the rule.
  → [Title and name](Writing-Titles-and-Name)
- **What makes `check_ip_kisekae` / `check_ip_title` answer `true`.** Both have only ever answered
  `false`. Region-locked collaboration items are the likely trigger, which means reproducing it
  needs an item this account cannot use. → [Writing data](Writing-Data)
- **Whether more writes hide fields outside the form.** Five of the eight executed areas did: the
  folder needs staging GETs, the settings form needs two appended fields and five repeated ones, the
  title's one field that matters has no `name` attribute at all, title parts posts its three inputs
  under names the form does not carry, and 大好きな曲's 解除 still needs the save after the clear.
  Read every submit handler before implementing its endpoint —
  [is the body the form?](Writing-Data#is-the-body-the-form) has the per-endpoint answer.
- **Which of the seven non-`0` `titleparts` result codes the server actually uses.** The empty-slot
  half of this entry is settled — the encoding is `0`, and all-zeros clears the title (*executed*) —
  and `0` itself has now been seen come back twice. The other seven codes in `title_parts.js`
  (`3`, `1`, `5`, `6`, `705`, `900`/`901`) remain branch labels nobody has watched arrive, so
  "shares the title result codes" is still a reading of the JavaScript. A body naming a part the
  account does not own would settle `5` cheaply and changes nothing when it is refused.
  → [Title and name](Writing-Titles-and-Name)
- **Response shapes** of the friend endpoints (`follow_on/off`, `friend_block_on/off`) and the
  competition endpoints (`compe_create`, `compe_entry`, `challenge_*`). Read from JavaScript, never
  called — and they affect other people, so they stay uncalled until there is a reason.
  → [Friends and players](Friends-and-Players),
  [Competitions and challenges](Competitions-and-Challenges)
- **`ajax/compe_create.php` fields** and the `status` values of `ajax/challenge_respond.php`.
  → [Competitions and challenges](Competitions-and-Challenges)
- **The two writes that sit outside the ajax pattern entirely, and outside its endpoint count.**
  `mypage_kisekae_favorite_save.php` is a **GET carrying wardrobe state** and has never been
  fetched, so what it renders, whether the GET itself stores a preset, and how a stored set is
  applied back are all unknown — settle it with one GET of the URL carrying the account's *current*
  values, which changes nothing even if it does store. And the **profile comment's endpoint URL is
  genuinely unknown**: the handler reads it off the form's own `action`, and no capture holds the
  form — the page that would host it, `mypage_comment.php`, answers 指定されたページは存在しません.
  Do not plan a fetch for the second; it has been tried. → [Writing data](Writing-Data)
- **Whether one settings body can carry both a new course and a new star.** The server validates the
  course/star pair against each other and answers `25 不明な値が設定されています。` when the star is
  illegal for the course it currently holds (*executed*, see [settings](Writing-Settings)). The route
  that worked was **two** writes — course first, then star — so nothing says whether a single body
  changing both is validated against the course in that same body or against the stored one. It
  matters because a UI that saves the whole form at once will send exactly that body. Settle it with
  one write from a course/star pair that is illegal before and legal after, then read back.
  → [Settings](Writing-Settings)
- **Whether the `select_*` rule holds for the two pairs that have not been written.** The rule —
  the server reads `select_<name>` and re-renders the plain-named hidden field from what it stored —
  is executed on `default_difficulty_course` and `default_difficulty_star`, two independent pairs,
  which is what makes it structural rather than a quirk. `double_song_disp` and
  `default_difficulty_sort` have never themselves been written. There is no reason to expect a
  different reading; `double_song_disp` is the one worth checking first, because it is the only pair
  the page's own inline script keeps in step, so it is the only one whose hidden member could
  plausibly be treated differently. → [Settings](Writing-Settings)
- **Whether the costume set rule fires in reverse.** `$.checkCostumes` in `mydon.js` has two
  branches: a きぐるみ in `costume_1` zeroes slots 2–5, and **any** of slots 2–5 zeroes `costume_1`.
  Only the forward direction has been executed — and it was executed against the server, which
  applied it regardless of the body ([writing data](Writing-Data)). The restore write cannot settle
  the reverse: it posted `costume_1=0` beside four pieces, so a server applying the second branch
  would have written the `0` the body already carried. Settle it with one write that sets a single
  piece while `costume_1` holds a non-zero set, then reads all eight fields back.
  → [Writing data](Writing-Data)

## Reading

- **Whether a score list with `double_song_disp=0` omits the 双打 songs entirely.** The panel's
  scope is now settled — levels 4 and 5, 双打 excluded, exact on all ten figures
  ([profile](Reading-Profile-and-MyDon)) — but only on an account that has the setting *on*. The
  claim that an account at the default never sees these songs at all, and so reconciles trivially,
  is inference from the setting's help text and nothing else. One capture of a genre list from such
  an account settles it. → [Reading: score list](Reading-Score-List),
  [Profile](Reading-Profile-and-MyDon)
- **Whether `crown_button_gold_0` exists at all.** This page used to assert it beside `played_0`.
  `played_0` is real — 18 rows across the eight genre lists — while `gold_0` did not occur once in
  the original sweep of 11,564 charts across two accounts. Note that only **6,368** of that sweep is
  still on disk: six of the second account's genre pages were deleted for data minimisation, so the
  larger number is a record of what was looked at, not something you can re-derive
  ([score list](Reading-Score-List)). Either a gold crown always carries a rank, or neither player
  holds the state. A third account's lists would settle it; so would any account that full-comboed a
  chart without reaching 良. → [Reading: score list](Reading-Score-List)
- **Whether the `_1` and `_9` rank suffixes exist on any crown at all.** The vocabulary accepts
  ranks 2–8 because that is what the profile panel's `best_rank_score_*` divs run to, but the crown
  filename allows any digit and neither `_1` nor `_9` has ever been served. Same corpus, same
  caveat as above. → [Reading: score list](Reading-Score-List)
- **`crown_large_0` and `crown_large_3` have never been served.** Only `_1` and `_2` appear in any
  captured detail page; the other two are known from the icon files alone. This is not a curiosity:
  [data model](Data-Model) rests the whole played-vs-never-played rule on `crown_large_0` plus a
  non-zero `.stage_cnt`, so the rule stands on a marker no page has shown us. Capturing the detail
  page of a played-but-uncleared chart settles `_0`; `_3` needs another player's donderful chart.
  → [Reading: score detail](Reading-Score-Detail), [Data model](Data-Model)
- **How far `history_recent_score.php` pages back.** Pages 1 and 2 were read and page 3 is linked;
  the end was not looked for. It matters because a sync that has been away can walk pages instead
  of falling back to eight genre lists, and the cost of that walk is unknown.
  → [Reading: history](Reading-History)
- **Neither history feed's row order has been shown to be chronological**, and the two tabs do not
  order the same way. Recency on `history_recent_score.php` is positional and nothing else — no
  timestamp, no ordinal — so anything treating array order as a clock is trusting an unproven
  ordering, the page-walking sync argument above included. Settle it with two captures of both tabs
  taken back to back, with a known play in between.
  → [Reading: history](Reading-History), [Data model](Data-Model)
- **A named rank on a my-page label cannot be read yet.** Plates are fine at every rank — their
  templates were measured from unstamped plates, which are fetchable for any dan on any account —
  but the label's 96×40 rendering needs its own templates, and no account whose highest rank is
  玄人 or above has ever been reachable: the player search's `dan_id` filter stops at 十段
  (`dan_id=16` returns nothing), a player whose highest dan is a named rank never appears under
  十段, and `rank_list.php` shows no taiko numbers. One such account's label closes the gap; until
  then the reader refuses those labels rather than guessing, and the board still answers the
  question a plate at a time. → [Dan and rankings](Reading-Dan-and-Rankings)
- **Why 玄人–達人 (16–19) have no `dan_detail.php` page** while the numbered dan do.
  → [Dan and rankings](Reading-Dan-and-Rankings)
- **What the dan board renders for an *earned* named rank.** On an account that has not earned
  them, panels 16–19 are static `dani_plate_16..19_no_640.png` (the `_no` art) rather than
  `imgsrc_dani` renders. Presumably the `_no` suffix drops or the panel switches to the endpoint
  once earned — needs an account that holds one. → [Dan and rankings](Reading-Dan-and-Rankings)
- **Some accounts return no player-search row although their images serve fine.** Three of the
  sampled players answered `exec=1` searches with nothing while their plates and labels fetched
  normally — presumably a 公開設定 effect, unverified which setting does it.
  → [Friends and players](Friends-and-Players)
- **Reading your own dan as text stays impossible in your own session** (verified 2026-07-26): the
  player search excludes yourself and `user_profile.php` with your own number redirects to my-page.
  One untested route remains: a **second card on the same Bandai Namco ID** searching for the
  first. With the plate reader this is a cross-check, no longer a need.
  → [Dan and rankings](Reading-Dan-and-Rankings)
- **What `.rankingDetailMore`'s anchor depends on.** It is present on some ranking rows and not
  others — not "friends only", not "self only". The other player's 公開設定 is the obvious
  candidate. Settle it by cross-referencing a few of those taiko numbers against their
  `user_profile.php`. → [Dan and rankings](Reading-Dan-and-Rankings)
- **What an empty ranking table renders.** Every capture returned a full ten rows, and
  `rank_list.php` links every level cell whether or not anyone has ranked it, so nothing says what a
  chart with no entries looks like. A brand-new song's `rank_detail.php` would settle it — as would
  the last page of any long table, whose markup (no next arrow) is also unseen.
  → [Dan and rankings](Reading-Dan-and-Rankings)
- **The prefecture ranking, `rank=2`.** Never captured. Its `#rank` value and banner name are
  inferred from the other two, and whether an account with no registered prefecture gets an error, an
  empty table or a fallback is unknown. → [Dan and rankings](Reading-Dan-and-Rankings)
- **What a dan board renders for an account with no dan at all**, and why `dan_detail.php?dan=15`
  shows its first 課題曲 while hiding the other two as `？？？`. One unearned dan on one account is
  the whole sample. A second unearned dan (`dan=14`) on the same account would settle the second
  question cheaply. → [Dan and rankings](Reading-Dan-and-Rankings)
- **What a populated `mypage_block_list.php` row looks like.** The captured list is empty; the row
  shape (`.friendblocklist`, `img.pict_player`, a sibling `input[name=taiko_no]`) is read from the
  page's own JavaScript and has never been seen rendered.
  → [Friends and players](Friends-and-Players)
- **Whether `user_profile.php` omits blocks for a player with 成績表示 off**, and what an *unset*
  大好きな曲 looks like on someone else's page. The one captured profile is fully open with a
  favourite set. → [Friends and players](Friends-and-Players)
- **What a public profile exposes at the *closed* settings.** The open case is now verified —
  identity, the full crown/rank panel, the favourite song, no medal — but every `open_status` /
  `disp_achievement` combination below fully-open is still unseen. Only matters for reading
  *other* players — your own account always shows you everything.
  → [Friends and players](Friends-and-Players)
- **What the サポート譜面 cell holds when it is on.** The flag exists only on
  `history_recent_score.php`, and every row ever captured has it off — the cell ships
  `blank_640.gif`. So "blank means off" is verified and "non-blank means on" is inference; the image
  itself, and what makes it light up, are unseen. It is **not** an unseen `status_10_` code — that
  family was probed a0–a30 plus a35/a40/a45/a50 and answered with exactly 19 files, each of which
  already means something ([score detail](Reading-Score-Detail)) — so it comes from another image
  family. That probe is a network fact from the time and cannot be re-run from disk; what disk
  holds is the 19 icons themselves. The reader treats
  any non-blank image as on and deliberately keeps that cell out of the `status_10_` decoder.
  → [Reading: history](Reading-History)
- **Whether `crown_01` ever appears on a recent row.** The other three crown images were matched to
  states directly; `crown_01` is the no-crown art by elimination, and a row only exists because the
  chart was played, so it should read as played. Never observed.
  → [Reading: history](Reading-History)
- **What a locked row looks like** in the song, tone and ura catalogues, and in the title-parts tab.
  Every row on all four is owned on the verified account — 116, 9 and 11 on the first three, 3 of 3
  parts — so nothing says what an unowned one renders. The **costume and title** catalogues' locked
  shapes are both known now, and they do not
  agree with each other: a locked costume row swaps in a silhouette image and drops the id, while a
  locked title row keeps the same generic icon as an owned one and is told apart only by the missing
  badge. So neither is safe to generalise to the rest. Settle it with a second account, or
  with these same pages after a new song, tone or ura chart ships.
  → [Rewards and unlocks](Reading-Rewards)

## Session and accounts

- **What actually ends a session.** The cookie lasts 30 days, but a session was already dead the
  next afternoon. Idle timeout, absolute lifetime, or Namco's own disconnect handling — unknown, and
  possibly not knowable from outside. The answer this project needs is not the mechanism but the
  posture: assume it dies, keep re-login cheap.
  → [Authentication and accounts](Authentication-and-Accounts)
- **`login_select.php` has never been saved as HTML.** Only a screenshot exists, so two things the
  login flow depends on rest on one live reading each: the `mode=exec` half of its POST body, and
  `#btn-create` being the passkey-creating button rather than a card action. This blocks the WebView
  login more directly than anything else on this page, because card select is a mandatory hop and
  leaving it without submitting drops the session. Settle it with one `save-page.mjs` of the page
  **followed by submitting the card form** — the capture is free, the leaving is not.
  → [Authentication and accounts](Authentication-and-Accounts)
- **Card add flow.** `card_add.php` opened directly lands on `card_complete.php?result=10001`; the
  real entry path and its tokens have not been walked. **Out of scope** — registering a card is not
  something this project will do; users add cards on Hiroba itself. Kept here only so nobody assumes
  it is understood. → [Page map](Page-Map)

## Fetching

- **Refresh limits.** Whether Hiroba rate-limits or cools down repeated ↻ refreshes, and what it
  returns when it does. Nobody has hammered it, and nobody should just to find out — this one gets
  answered by accident, if ever. → [Refreshing data](Refreshing-Data)
- **Whether the generated images need a session.** Every image this project has fetched went through
  `tools/edge-capture/fetch-image.mjs`, which fetches from inside a logged-in page, so nothing on
  disk says what `imgsrc_dani.php`, `imgsrc_danlabel.php`, `imgsrc_titleplate.php`,
  `imgsrc_tokenplate.php`, `imgsrc_kisekae.php` or the off-host `img.taiko-p.jp` My Don return
  without a cookie. It matters because a full plate set is **nineteen** image fetches per account —
  `dan_top.php` links only fifteen, but `imgsrc_dani.php?dan=16..19` is fetchable directly and all
  nineteen were fetched — which makes it the heaviest read the project makes. If the plates are
  public they can be cached and shared across accounts (an unstamped plate is already known to be
  byte-identical between accounts); if they are not, every one of them spends session budget. The `img.taiko-p.jp` one is a separate
  case only in that a `donderhiroba.jp` cookie would never be sent to another host anyway. Settle it
  with one cookie-less GET of each, which changes nothing. → [Page map](Page-Map)
- **The real fetch limits.** How often is actually safe. The defaults in
  [fetch safety](Fetch-Safety) are cautious guesses, not measured limits. (The User-Agent question
  is settled: a non-browser UA gets a "recommended browsers" shell, not data — see
  [authentication](Authentication-and-Accounts). What is unknown is the *rate*.)
  → [Fetch safety](Fetch-Safety)

## How things get verified

- **A live logged-in session** — navigate, read the DOM, dump the forms. Read-only, and the way most
  of this wiki was written.
- **A captured page with a test behind it** — a saved page kept as private reference material,
  and a committed test asserting against a hand-written excerpt of it. The strongest form for
  parsing: it keeps being checked on every run.
- **The site's own JavaScript** (`js/corner/*.js`) — authoritative for endpoints, field names and
  result codes, but it says what the site *would* send, not what the server *answers*. It can also be
  a step behind the server: the title handler's field is `newTitle`, while an older note said
  `setTitle`, and only executing it settled that.
- **A reconciliation, but only one that cannot cancel.** The profile panel's residual survived
  months because the identity used to check it — Σ ranks minus Σ crowns — is blind to exactly the
  thing that was wrong: a 双打 chart carries both a crown and a rank, so omitting one subtracts from
  both sides and the identity still balances. It was found by comparing the two sides *separately*,
  bucket by bucket, until the leftover had a shape (3 silver: 2 in bucket 4, 1 in bucket 5) specific
  enough to name a cause. **An identity that balances proves the errors cancelled, not that there
  were none** — prefer a per-bucket comparison to a summed one whenever the summed one is available.
- **An executed request** — the only thing that settles a body and its response. Requires consent,
  because it changes a real account. Eight areas have been done: the refresh, the favourite folder,
  the costume, the title, the **title parts**, the settings, the rename, and 大好きな曲. Each was
  captured, read back, and restored to its previous value. Executing something does not always
  confirm what the wiki said about it: the costume writes contradicted this wiki's own account of
  the set rule, and the settings writes retired the "set both members of a pair" advice by showing
  that the hidden member is never read at all.
