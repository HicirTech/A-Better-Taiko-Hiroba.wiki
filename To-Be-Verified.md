# To be verified

Everything this knowledge base does **not** know yet, in one place. The rest of the wiki states only
what was confirmed in a live logged-in session, against a committed fixture, by an executed request,
or read out of the site's own JavaScript; anything short of that lives here instead of being
asserted there.

Each item says what is unknown, why it matters, and how to settle it. When you settle one, move the
answer onto the page it belongs to and delete the entry.

## Writing

Seven endpoints have been executed and captured. 大好きな曲 was the last to be settled and has since
been driven directly, both set and cleared, each read back and put back. Title parts, the four
friend endpoints and everything under competitions have not been run; their contracts come from the
site's JavaScript. Four of the seven that *were* run needed something the form did not show — the
newest being 解除, which the page's own script made look like a one-step clear and which turned out
to need the save as well. Treat an unexecuted endpoint's field list as a hypothesis, not a
specification. The friend and competition ones stay unexecuted on purpose: they affect other people.

- **Title parts has never been executed.** The contract is fully read — `mode=titleparts` with
  `newTitle1/2/3`, a part–connector–part shape, and its own result codes — but no write has been run,
  so the response is unseen and it is unknown whether the composed title needs anything staged.
  → [Title and name](Writing-Titles-and-Name)
- **What the rename filter actually rejects, and after how long.** One candidate name was refused as
  不適切用語 and a second, differing only slightly, was accepted; players report the same message for
  renaming again too soon. Both a word list and an interval are plausible and neither is knowable
  from outside. Surface `err_message`; do not model the rule.
  → [Title and name](Writing-Titles-and-Name)
- **What makes `check_ip_kisekae` / `check_ip_title` answer `true`.** Both have only ever answered
  `false`. Region-locked collaboration items are the likely trigger, which means reproducing it
  needs an item this account cannot use. → [Writing data](Writing-Data)
- **`getStatus`, and why `detail._tckt` comes back fresh for `mode=name` but empty for
  `mode=title`.** Both writes succeed either way. Filed as site behaviour to carry through, not as a
  puzzle to solve — send `getStatus=1` as the page does, and re-GET a token when the response does
  not give you one. → [Title and name](Writing-Titles-and-Name)
- **Whether more writes hide fields outside the form.** Four of the seven executed areas did: the
  folder needs staging GETs, the settings form needs two appended fields and five repeated ones, the
  title's one field that matters has no `name` attribute at all, and 大好きな曲's 解除 still needs the
  save after the clear. Read every submit handler before implementing its endpoint —
  [is the body the form?](Writing-Data#is-the-body-the-form) has the per-endpoint answer.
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

- **The residual 3 in the profile panel's crown counts.** The panel's scope is settled — it counts
  levels 4 and 5 together, and the old "no level slice reconciles them" claim was an artefact of
  summing the eight genre pages without de-duplicating the 195 multi-genre songs
  ([profile](Reading-Profile-and-MyDon)). What is left is small and stubborn: de-duplicated by
  `(song_no, level)`, the score lists give silver 471 and Σ ranks 886 where the same day's panel
  gives 468 and 883. Gold and donderful match exactly, and so do five of the seven rank buckets; the
  entire excess is **3 silver charts, two in rank bucket 4 and one in bucket 5**. Tested and
  rejected: the three songs added since the July snapshot (1497, 1498, 1514 — all uncrowned), and a
  per-song rather than per-chart rule for ura (33 songs are silver at both levels, not 3). Still
  worth testing: delisted songs counted on one side only, or a stale server-side aggregate that only
  the ↻ refresh updates. Settle it by refreshing and re-reading both, then by checking whether the
  panel moves when a single new crown is earned.
  → [Friends and players](Friends-and-Players), [Profile](Reading-Profile-and-MyDon)
- **Whether `crown_button_gold_0` exists at all.** This page used to assert it beside `played_0`.
  `played_0` is common; `gold_0` does not occur once in 11,564 charts across two accounts. Either a
  gold crown always carries a rank, or neither player holds the state. A third account's lists
  would settle it; so would any account that full-comboed a chart without reaching 良.
  → [Reading: score list](Reading-Score-List)
- **How far `history_recent_score.php` pages back.** Pages 1 and 2 were read and page 3 is linked;
  the end was not looked for. It matters because a sync that has been away can walk pages instead
  of falling back to eight genre lists, and the cost of that walk is unknown.
  → [Reading: history](Reading-History)
- **A named rank on a my-page label cannot be read yet.** Plates are fine at every rank — their
  templates were measured from unstamped plates, which are fetchable for any dan on any account —
  but the label's 96×40 rendering needs its own templates, and no account whose highest rank is
  玄人 or above has ever been reachable: the player search's `dan_id` filter stops at 十段
  (`dan_id=16` returns nothing), a player whose highest dan is a named rank never appears under
  十段, and `rank_list.php` shows no taiko numbers. One such account's label closes the gap; until
  then the reader refuses those labels rather than guessing, and the board still answers the
  question a plate at a time. → [Dan and rankings](Reading-Dan-and-Rankings)
- **Why 玄人–達人 (16–19) have no `dan_detail.php` page** while the numbered dan do.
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
  family has exactly 19 files and every one of them already means something
  ([score detail](Reading-Score-Detail)) — so it comes from another image family. The reader treats
  any non-blank image as on and deliberately keeps that cell out of the `status_10_` decoder.
  → [Reading: history](Reading-History)
- **Whether `crown_01` ever appears on a recent row.** The other three crown images were matched to
  states directly; `crown_01` is the no-crown art by elimination, and a row only exists because the
  chart was played, so it should read as played. Never observed.
  → [Reading: history](Reading-History)
- **What a locked row looks like** in the song, tone and ura catalogues. Every row on all three is
  owned on the verified account — 116, 9 and 11 of each — so nothing says what an unowned one
  renders. The **costume and title** catalogues' locked shapes are both known now, and they do not
  agree with each other: a locked costume row swaps in a silhouette image and drops the id, while a
  locked title row keeps the same generic icon as an owned one and is told apart only by the missing
  badge. So neither is safe to generalise to the other three. Settle it with a second account, or
  with these same pages after a new song, tone or ura chart ships.
  → [Rewards and unlocks](Reading-Rewards)

- **Whether the settings endpoint still wants a `pull_chassis` key.** The ◆ベストスコア表示 mystery
  itself is **settled** — the block is commented out in the served markup, see
  [settings](Writing-Settings) — but the one executed settings write predates that change and carried
  the block's two fields. Today's page cannot produce them. One executed write from the current page
  settles whether their absence matters. → [Settings](Writing-Settings)

## Session and accounts

- **What actually ends a session.** The cookie lasts 30 days, but a session was already dead the
  next afternoon. Idle timeout, absolute lifetime, or Namco's own disconnect handling — unknown, and
  possibly not knowable from outside. The answer this project needs is not the mechanism but the
  posture: assume it dies, keep re-login cheap.
  → [Authentication and accounts](Authentication-and-Accounts)
- **Card add flow.** `card_add.php` opened directly lands on `card_complete.php?result=10001`; the
  real entry path and its tokens have not been walked. **Out of scope** — registering a card is not
  something this project will do; users add cards on Hiroba itself. Kept here only so nobody assumes
  it is understood. → [Page map](Page-Map)

## Fetching

- **Refresh limits.** Whether Hiroba rate-limits or cools down repeated ↻ refreshes, and what it
  returns when it does. Nobody has hammered it, and nobody should just to find out — this one gets
  answered by accident, if ever. → [Refreshing data](Refreshing-Data)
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
- **An executed request** — the only thing that settles a body and its response. Requires consent,
  because it changes a real account. Seven areas have been done: the refresh, the favourite folder,
  the costume (twice), the title, the settings, the rename, and 大好きな曲. The last was first
  recorded by driving the site's own controls by hand; it has since been driven directly, set and
  cleared, which is what showed that it needs no staging step. Each was captured, read back, and
  restored to its previous value.
