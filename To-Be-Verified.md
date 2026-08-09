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

**Nine** areas have been executed and captured, across **nine distinct write endpoints** — the table
on [writing data](Writing-Data) is the count that is true. The **きせかえタンス preset** was the
newest, on 2026-08-09, and it is the weakest of the nine: it was executed as a deliberate no-op, so
its shape is known and its effect is not. The four friend endpoints and everything under competitions
have not been run; their contracts come from the site's JavaScript. Five of the nine areas that *were*
run needed something the form did not show — title parts among them, whose inputs are named
`newTitle10/11/12` and posted as `newTitle1/2/3`. Treat an unexecuted endpoint's field list as a
hypothesis, not a specification. The friend and competition ones stay unexecuted on purpose: they
affect other people.

- **Whether the rename has a cooldown, and how long it is.** *Narrowed 2026-08-09, not closed.* Two
  things are now executed: a refusal (`不適切用語は使用できません`) was followed **tens of seconds
  later** by an accepted name, so that refusal was about the string and not about timing; and a
  rejected attempt does **not** start a cooldown. What was **not** done is the experiment that was
  planned — two real renames about two minutes apart. A local browser hang put nine minutes between
  them instead, so the interval has never been probed by two real renames. A zero-change submit at
  ~1–2 minutes was accepted, which only probes it indirectly (the server may branch on
  "new name = old name"). Settle it with one rename, a two-minute wait, and the rename back —
  accepting that if there *is* a cooldown the account sits on a temporary name until it lapses.
  → [Title and name](Writing-Titles-and-Name)
- **Whether the きせかえタンス preset write stores what the body carries.** The executed call posted
  slot 1's own values back to slot 1 and answered `{"result":"0"}`; the タンス page afterwards was
  byte-identical to the one before. **A no-op write cannot distinguish "wrote the body" from "wrote
  nothing"** — the same lesson two other endpoints on this site have already taught. Settling it
  needs a write that changes something, and the two obstacles are real: slot 2 is empty and nothing
  known can empty a slot again, and reading a slot back means fetching the タンス page, which is
  fine, while *applying* one means `mypage_kisekae.php?fav=N`, which redresses the Don.
  → [Writing data](Writing-Data)
- **What makes `check_ip_kisekae` / `check_ip_title` answer `true`.** Both have only ever answered
  `false`. Region-locked collaboration items are the likely trigger, which means reproducing it
  needs an item this account cannot use. → [Writing data](Writing-Data)
- **Whether more writes hide fields outside the form.** Five of the nine executed areas did: the
  folder needs staging GETs, the settings form needs two appended fields and five repeated ones, the
  title's one field that matters has no `name` attribute at all, title parts posts its three inputs
  under names the form does not carry, and 大好きな曲's 解除 still needs the save after the clear.
  Read every submit handler before implementing its endpoint —
  [is the body the form?](Writing-Data#is-the-body-the-form) has the per-endpoint answer.
- **Which of the six remaining `titleparts` result codes the server actually uses.** *Narrowed
  2026-08-09.* `0` has been seen twice and **`5` once** — posting a part id the account does not own
  returned `{"result":5,…,"err_reason":0,"err_message":""}` and changed nothing, exactly as this entry
  predicted it would. So "shares the title result codes" now has two data points instead of one, and
  `1`, `3`, `6`, `705`, `900` and `901` remain branch labels nobody has watched arrive. None of the
  six has a cheap trigger: `705` needs a stale token, `900`/`901` need the maintenance window, and
  `1`/`3`/`6` have no known cause. → [Title and name](Writing-Titles-and-Name)
- **Response shapes** of the friend endpoints (`follow_on/off`, `friend_block_on/off`) and the
  competition endpoints (`compe_create`, `compe_entry`, `challenge_*`). Read from JavaScript, never
  called — and they affect other people, so they stay uncalled until there is a reason.
  → [Friends and players](Friends-and-Players),
  [Competitions and challenges](Competitions-and-Challenges)
- ~~**`ajax/compe_create.php` fields** and the `status` values of `ajax/challenge_respond.php`.~~
  **Both were already written out on the page this entry links to** — the wiki asking on one page
  what it answers on another, again. `compe_create.php`'s body is tabulated in full (`compename`,
  `song_cnt`, `song_no_1..3` each with `_level`/`_song_speed`/`_doron_flg`/`_abecobe_flg`/
  `_song_random`, then `member_count`, `member_area`, `title`, `compe_days`, `comment`, `competag[]`,
  `_tckt`), and `status` is **1 accept / 2 decline**, read off the clicked element's `jq_status`.
  Both re-derive from `reference/site-js/battle.js`. What is genuinely open is the entry directly
  above this one — the **response shapes**, which JS cannot give — and whether `compe_form.php`, never
  captured, ships fields the handler ignores.
  → [Competitions and challenges](Competitions-and-Challenges)
- **The profile comment's endpoint URL is genuinely unknown**: the handler reads it off the form's
  own `action`, and no capture holds the form — the page that would host it, `mypage_comment.php`,
  answers 指定されたページは存在しません. Do not plan a fetch; it has been tried.
  (`mypage_kisekae_favorite_save.php` used to sit beside this entry as the other write outside the
  ajax pattern. It has been fetched and executed: the GET is a viewer that stores nothing, and the
  real write is a POST to `ajax/mypage_kisekae_favorite_save.php` — see the preset entry above for
  what is still open about it.) → [Writing data](Writing-Data)
- **Whether an illegal course/star pair in *one* body is still refused.** The server checks the pair
  against the course in the body it is handling, not the stored one — a single body setting course
  `4` and star `10` was accepted (*executed 2026-08-09*), which retired the "course first, then star"
  instruction. What has **not** been sent is a body whose two values are illegal *together*, say
  かんたん with a 10★. Until it is, `25`'s trigger is described from one write whose body agreed with
  the store, and nothing shows the check still bites on the same-body route.
  → [Settings](Writing-Settings)
- **Whether the costume set rule's reverse branch is absent for slots 3, 4 and 5 too.** The branch is
  now known to be client-only for **slot 2**: with a きぐるみ equipped, a body naming `costume_2`
  moved nothing and still answered `{"result":0,"errmsg":"更新しました。"}` (*executed 2026-08-09*).
  Slots 3–5 were not tried, and neither was a body naming two pieces at once. Cheap to settle and
  low-risk, since the observed outcome is a no-op. → [Writing data](Writing-Data)

## Reading

- **What genres 1 and 5 list at `double_song_disp=0`.** The main question is settled: *executed
  2026-08-09*, the setting was written to `0` and `score_list.php?genre=6` captured, and the genre's
  five 双打 **blocks** are **gone** — 621 distinct `song_no` down to 617, with a line-by-line diff
  showing no other difference and the restored list line-identical to the baseline. They are removed,
  not blanked. **Five blocks, four songs**: song 1239 contributes both an おに and a 裏 block, which is
  why the distinct-`song_no` total falls by 4 and not 5. But only genre 6 was fetched, and the other
  **four** 双打 songs live in genres 1 and 5 (1 and 3), so those two genres' figures are still
  arithmetic. Two more captures during one write.
  → [Reading: score list](Reading-Score-List), [Settings](Writing-Settings)
- **Whether `crown_button_gold_0` exists at all — i.e. whether a full combo can score below 白粋.**
  *Rewritten 2026-08-09, because the old wording was ambiguous and the ambiguity actively misled
  someone.* This entry used to end "so would any account that full-comboed a chart without reaching
  良". **良 everywhere else in this wiki means the good-hit judgment count** — `.good_cnt` on
  [score detail](Reading-Score-Detail), `score_name_good` on [history](Reading-History),
  `txt_score_001` on [dan and rankings](Reading-Dan-and-Rankings) — not a score threshold. Read the
  way this page used it, the sentence says something a player naturally reads as "never got a 良",
  which is a different and much commoner thing; that reading is exactly what produced a report that
  `gold_0` "should be everywhere" against a sweep that found none.

  Stated without the ambiguity: on the capture account, gold crowns carry **only** ranks 5–8
  (34 / 152 / 138 / 8) and `_0` occurs **only** with `played` (16 rows). So `gold_0` would require a
  full combo scoring below **白粋**, the lowest rank there is — and whether that is reachable at all
  is a question about the game, not the site. `played_0` is real; `gold_0` did not occur once in the
  original sweep of 11,564 charts across two accounts, of which **6,368** is still on disk (six of
  the second account's genre pages were deleted for data minimisation, so the larger number records
  what was looked at rather than something you can re-derive).
  → [Reading: score list](Reading-Score-List)
- **Whether the `_1` and `_9` rank suffixes exist on any crown at all.** The vocabulary accepts
  ranks 2–8 because that is what the profile panel's `best_rank_score_*` divs run to, but the crown
  filename allows any digit and neither `_1` nor `_9` has ever been served. Same corpus, same
  caveat as above. → [Reading: score list](Reading-Score-List)
- **Whether `history_recent_score.php`'s 1000 rows are a site cap.** *Where the feed ends is now
  settled* — page **200** is the last real page, `page=201` and everything beyond clamps to page 1,
  and seventeen over-range values were tried (*executed 2026-08-09*). What is not settled is what
  200 × 5 = 1000 **means**. This account's score list holds ~1,181 crowned charts, so the feed stops
  short of its own history, which is what a cap looks like — but a round number is a smell, not a
  measurement, and "the last 1000 plays" and "this account's indexed history happens to end here"
  predict the same observation. **Settling it needs a second account with a materially different play
  count.** Related and also open: page 200 is a *full* page with a live `rel="next"`, so nobody has
  seen a partial final page, and the feed may have no end marker at all.
  → [Reading: history](Reading-History)
- ~~**How deep `history_mynews.php` goes.**~~ **Answered from disk 2026-08-09, no request needed —
  every capture had the number in it.** The inline `$.autopager` config hides the pager at
  `current.page >= N`, and `N` is server-rendered: all four mynews captures say **3**, so the feed is
  **three pages, at most 30 events**. The constant is data-driven, not a template literal — the same
  `user_search.php` template emits `10` on multi-page searches and `1` on single-row ones — and it is
  capped at 10, which `history_recent_score.php` shows by reporting 10 for a 200-page feed. What is
  left is a confirmation, not a question: one GET of `?page=3`.
  → [Reading: history](Reading-History#the-page-tells-you-its-own-depth-and-this-one-says-three)
- **Where `user_search.php`'s results end** — *mostly answered from disk 2026-08-09, and one half of
  the question was never open.* The ranking pager's empty-arrow branch **cannot** occur here:
  `class="arrow"` appears in **0 of the 14** `user_search.php` captures. A single-page result omits
  the entire `#pager` container (three 1-row captures, no `#pager` and no `rel="next"`). And the
  site's own client detects the end from the rendered page count `N`, not from a missing link — so
  **read `N`**. *Genuinely still open:* the last page of a *multi-page* result has never been seen,
  and since the client leans on `N`, the server may keep emitting `next` there. Also unprobed: all
  four values of `friend_id` (their *meanings* are listed on the friends page).
  → [Friends and players](Friends-and-Players)
- **`history_recent_score.php`'s row order — and it can never be settled from a capture of that
  page.** *Narrowed 2026-08-09.* `history_gettitle.php` **is** now proved reverse-chronological from
  its own 229 dated rows. The recent feed carries no date and no ordinal, so only outside evidence
  can speak to it: positional drift across three page-1 captures (one chart moved from position 1 to
  37 in two weeks) plus the user's own testimony, which together are *corroboration*, not proof, and
  do not exclude the finer rule "ordered by the most recent play of that chart, ties arbitrary".

  *Narrowed again 2026-08-09, on the other side.* **`history_mynews.php` is now strongly evidenced as
  newest-first** — its six title events across pages 1 and 2 match `history_gettitle.php`'s six newest
  dated rows in exact order, across the page boundary, 6 for 6. **The 6-for-6 overstates it if quoted
  bare:** those six dates form only **two** groups (08/04 ×2, 08/02 ×4), so the dates alone prove only
  that the pair precedes the four, and the within-group agreement is two feeds agreeing rather than
  either checked against a clock — 1 in 24 by chance. Treat it as strong corroboration, not as the
  peer of `gettitle`'s 229-row proof — so of the three things that could have been false
  when these two feeds contradicted each other, one has been eliminated and it was not the recent
  feed's. The contradiction stands on four shared **best-score** events, which is the one kind of
  ニュース row nothing can date independently. The experiment that would settle it — two captures of
  both tabs back to back with a known play in between — is still outstanding.
  → [Reading: history](Reading-History), [Data model](Data-Model)
- **A named rank on a my-page label cannot be read yet.** Plates are fine at every rank — their
  templates were measured from unstamped plates, which are fetchable for any dan on any account —
  but the label's 96×40 rendering needs its own templates, and no account whose highest rank is
  玄人 or above has ever been reachable: the player search's `dan_id` filter stops at 十段
  (`dan_id=16` returns nothing), a player whose highest dan is a named rank never appears under
  十段, and `rank_list.php` shows no taiko numbers. One such account's label closes the gap; until
  then the reader refuses those labels rather than guessing, and the board still answers the
  question a plate at a time. → [Dan and rankings](Reading-Dan-and-Rankings)
- **Why 玄人–達人 (16–19) have no `dan_detail.php` page** while the numbered dan do. *That they have
  none is now four probes rather than two* — `dan=17` and `dan=18` were executed 2026-08-09 and
  answer the same `指定されたページは存在しません。` shell as 16 and 19. Why remains unknown, and
  nobody has probed outside 16–19 either. → [Dan and rankings](Reading-Dan-and-Rankings)
- **What the dan board renders for an *earned* named rank.** On an account that has not earned
  them, panels 16–19 are static `dani_plate_16..19_no_640.png` (the `_no` art) rather than
  `imgsrc_dani` renders. Presumably the `_no` suffix drops or the panel switches to the endpoint
  once earned — needs an account that holds one. → [Dan and rankings](Reading-Dan-and-Rankings)
- ~~**Some accounts return no player-search row although their images serve fine.**~~ **Settled
  2026-08-09** and moved to [friends and players](Friends-and-Players): `user_search.php` **excludes
  players whose profile is closed**. *Executed* — an exact 12-digit search for each of two
  `※プロフィール非公開` players returns zero rows, while the same search for two open players returns
  exactly one row each. That is the 公開設定 effect this entry guessed at, now with the mechanism
  named. It leaves the general rule for clients: **"no search result" does not mean "no such card".**
- **Reading your own dan as text stays impossible in your own session** (verified 2026-07-26): the
  player search excludes yourself and `user_profile.php` with your own number redirects to my-page.
  One untested route remains: a **second card on the same Bandai Namco ID** searching for the
  first. With the plate reader this is a cross-check, no longer a need.
  → [Dan and rankings](Reading-Dan-and-Rankings)
- **Whether one player can appear in two different prefectures' ranking tables.** *New 2026-08-09,
  and it replaces the 登録県 entry below, which is settled.* This is the experiment that separates
  "登録県 is a property of the **player**" from "…of the **score**", and nothing captured touches it.
  Settling it means picking a player out of one prefecture's table and looking for the same taiko
  number in another's — cheap, read-only, and it needs a chart popular enough to appear widely.
  → [Dan and rankings](Reading-Dan-and-Rankings)
- **Whether `reward_kisekae.php` accepts `type=0`, `type=6` or an empty `type=`.** `?type=1` was
  executed 2026-08-09 and turned out to be the bare page, so the slot space is known to *include*
  1–5; nothing has been asked outside it, and "1–5 is the whole range" is currently an assumption
  about a five-slot costume form rather than a measurement of the endpoint.
  → [Rewards and unlocks](Reading-Rewards)
- **What an account with *no* registered prefecture gets from `rank=2`.** *The table itself is now
  captured* — `#rank` is `2`, the banner is one image per prefecture, `area=0` is rewritten by the
  server to the caller's own, `area` is caller-controlled over 1–47 and is **not** a JIS code. None of
  that answers the question this entry was opened for: the capture account **has** a resolved
  prefecture (area 26) despite shipping `area_id=0` in its settings and having no 都道府県 selector,
  so the no-prefecture case could not be produced, and it is not established that such an account
  exists. → [Dan and rankings](Reading-Dan-and-Rankings)
- **What makes a search row's `div.friendDanArea` disappear — and whether it is `dan_disp`.** *New
  2026-08-09.* A player's dan line in `user_search.php` results has three states: a real dan,
  `段位：段位なし`, and **the element absent altogether** (six to nine rows in every twenty on a
  prefecture-filtered search). The third is a property of the player, not of the code path — two open
  dan-less players render it through both the area and keyword paths while a third open dan-less
  player renders `段位なし`. **`dan_disp` (◆段位表示設定, `0` 表示しない / `1` 表示する) is the only
  per-player switch that fits, and the link to it is inference from this account's own settings form,
  not an executed test.** It matters because reading the missing element as "no dan" invents data
  about a third of a prefecture listing. **Settle it with one write and one read**: set this
  account's `dan_disp=0`, search for it (from a second card on the same Bandai Namco ID, since the
  search excludes yourself), set it back. That is a write on a real account, so it needs consent.
  → [Friends and players](Friends-and-Players), [Settings](Writing-Settings)
- **What a dan board renders for an account with no dan at all.** One account is the whole sample.
  (The other half of this entry — why `dan_detail.php?dan=15` hides its second and third 課題曲 as
  `？？？` — is **settled**: `dan=14`, equally unearned on the same account, names all three. The
  masking is 十段's own property, not a consequence of not having passed it.)
  → [Dan and rankings](Reading-Dan-and-Rankings)
- **What a populated `mypage_block_list.php` row looks like.** The captured list is empty; the row
  shape (`.friendblocklist`, `img.pict_player`, a sibling `input[name=taiko_no]`) is read from the
  page's own JavaScript and has never been seen rendered.
  → [Friends and players](Friends-and-Players)
- **Which `open_status` value means *open*, and whether the server honours a state the form cannot
  express.** *The enumeration half of this entry is closed and should never have been open* — the
  `<select name="open_status">` in this project's own `settings.html` offers exactly two options,
  `0` 設定しない (default) and `1` 設定する, and [settings](Writing-Settings#profile-fields) has
  listed them all along. This page asked for them anyway; see the note on
  [Home](Home) about that class of error. What is genuinely unknown: the labels do not say which
  value opens the profile, this account cannot read its own profile as others see it, and no
  intermediate state (friends-only, say) has been observed in 19 sampled players — of whom this
  account follows none, so **what a *friend* of a closed player sees is still untested**. Only matters
  for reading *other* players. → [Friends and players](Friends-and-Players)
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
- **Whether `crown_04` ever appears on a recent row.** It is the donderful art, matched to
  `crown_large_3` by pixel fill rather than by a served row; the capture account owns no donderful
  crowns, so a donderful player's recent-plays page is what would settle it.
  (**`crown_01` was settled 2026-08-09** and has left this list: **three** rows serve it — RAGING FIRE
  at ura, Player's High at おに and マルトーアンフェール at ura (the last carrying no `best_score_rank`
  image at all) — each with a non-zero play count and a clear count of zero, which makes
  played-but-not-cleared a measurement rather than the elimination argument this entry used to rest
  on. It was found by recounting the crowns over the pages the page-30 walk had added, not by anyone
  re-reading the claim.) → [Reading: history](Reading-History)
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
- **The Bandai Namco ID pages in the login flow have never been captured.** *Halved 2026-08-09.*
  `login_select.php` **is** now on disk, and it settles the card-select half outright: the POST body
  is `id_pos` + `mode=exec`, read off the form rather than off one live reading, and the form carries
  **no `_tckt`**. What is left is a different host. `#mail`, `#pass`, `#retention-c`,
  `#btn-idpw-login`, `#btn-next` and `#btn-create` all live on `account.bandainamcoid.com` —
  `login.html` and `passkeyInfo.html` — and **none of the six occurs anywhere on disk**; they are the
  capture toolkit's selectors and one walked login. `#btn-create` in particular was carried here as
  something a `login_select.php` capture would settle; it is not on that page and never could have
  been. This still blocks a WebView login, because passkeyInfo is a mandatory interstitial and a
  build that does not dismiss it hangs there looking like a crash. Settle it by saving those two
  pages during a login — but they are a third party's, so redact before anything is kept.
  → [Authentication and accounts](Authentication-and-Accounts)
- **Card add flow.** `card_add.php` opened directly lands on `card_complete.php?result=10001`; the
  real entry path and its tokens have not been walked. **Out of scope** — registering a card is not
  something this project will do; users add cards on Hiroba itself. Kept here only so nobody assumes
  it is understood. → [Page map](Page-Map)

## Fetching

- **Refresh limits.** Whether Hiroba rate-limits or cools down repeated ↻ refreshes, and what it
  returns when it does. Nobody has hammered it, and nobody should just to find out — this one gets
  answered by accident, if ever. → [Refreshing data](Refreshing-Data)
- **Whether Hiroba rate-limits cookie-less image traffic at volume.** The session question itself is
  **settled** (2026-08-09): every generated image keyed by an explicit id in the query string is
  public and byte-identical with and without a cookie, and the ones keyed only by who you are degrade
  to a 43-byte 1×1 GIF at status 200 rather than erroring
  ([page map](Page-Map#generated-images)). So the nineteen-plate read can be cached and shared across
  accounts — but **four** images were fetched cookie-less, not nineteen, and "public" is not
  "unlimited". Also unsettled from that run: whether a token-plate `id` is session-scoped (one id,
  read off an old capture, still resolved), and whether the off-host `img.taiko-p.jp` render is
  byte-identical rather than merely 200 — CORS blocked the comparison fetch, so that gap is the
  browser's, not the server's. → [Page map](Page-Map), [Fetch safety](Fetch-Safety)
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
  because it changes a real account. Nine areas have been done: the refresh, the favourite folder,
  the costume, the title, the title parts, the settings, the rename, 大好きな曲, and the
  きせかえタンス preset. Each was captured, read back, and restored to its previous value.

  **Executing something does not always confirm what the wiki said about it**, and 2026-08-09
  produced both kinds of surprise in one session: the costume writes contradicted this wiki's account
  of the set rule (forward: worse than described; reverse: the branch does not exist server-side),
  while the four settings pairs overturned a rule this page had promoted from two measurements to
  "structural" — three pairs read `select_*` and one reads the hidden field.

- **A control write.** The `double_song_disp` result is only conclusive because the same body was
  sent **twice**, the second time when the state already matched, and moved zero fields. Without it,
  "the hidden member won" and "the state happened to be right" are the same observation. **Where a
  write's evidence is that something changed, send it again where nothing should change** — it costs
  one request and it is the difference between a measurement and a coincidence.
- **A body that separates the hypotheses, not one that is merely consistent with them.** The
  `result: 25` write was read for weeks as showing the server validates against the *stored* course.
  It never could: the stored course and the body's course were both `0`, so both readings predicted
  the same refusal. The correction did not come from spotting the flaw — it came from sending the
  body where the two readings disagree. When an executed result is quoted as settling something, ask
  what else it is consistent with.
