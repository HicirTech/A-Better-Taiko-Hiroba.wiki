# Donder Hiroba knowledge base

Everything we have learned about the Japanese Donder Hiroba (`donderhiroba.jp`) — the site this
project proxies. It exists so we never have to re-investigate the same page twice: how you log in,
what each page contains, the exact markers a parser keys on, and how writes work.

**Scope:** JP server only. The Asia server has a different structure and is out of scope.

## What Hiroba is

The official fan-data site for the *Taiko no Tatsujin* arcade game. It links to your Bandai Namco
Passport and shows the play data your **arcade** sessions recorded — scores, profile, My Don
costume, dan rank, friends. It is **not** real-time: like Kinoko, it reflects synced arcade data,
not a live read of the game server. There is no public API; everything here is scraped from the
site's own HTML or posted to its own ajax endpoints.

## How to trust this page

A claim on these pages is *meant* to say what it rests on, in one of four classes, strongest first:

1. **Executed** — a request this project sent, with its body and its response recorded. The records
   live beside the captures, under `reference/executed-writes/`, and are **not published** for the
   same reason the captured pages are not: they are writes made against a real account.
2. **Captured** — read off something saved under `reference/`: **140** HTML pages in
   `hiroba-pages/` (**28** of them another player's, in the `other-player/` **subdirectory**),
   **10** scripts in `site-js/`, **12** crown
   icons, **19** `status_10_` option icons, **7** score-rank icons, **119** dan plate and label
   images, and a nine-file dump of the song catalogue. Re-checkable offline.

   *The page count grew 59 → 99 → **140** over 2026-08-09, and every claim phrased "across the N
   captured pages" has to be re-run each time* — a note saying "those were measured over a smaller
   corpus" was the first answer and it was not good enough, because some of them were not stale
   *counts* but stale **exception lists**: `logout.js`'s absentees went from eight to twelve
   (`login_select.php` joined them) and then to **fifteen** at 140 captures — *this very sentence
   still said "twelve" a round after [the page map](Page-Map) had recounted it to fifteen, which is
   the failure it is warning about, committed in the warning* — and the error-shell captures went
   from five to eight to **ten**. The
   third round moved the My Don image census (75 → 331 tags), the other-player profile figures
   (7 → 19) and the recent-feed row count (60 → 65). If you find a sentence that still says 59 or 99,
   treat it as unrevised rather than as a measurement over today's corpus.

   **And glob recursively.** `other-player/` is a subdirectory holding a fifth of the corpus, and a
   non-recursive glob over `hiroba-pages/` silently drops all of it. That has already produced one
   wrong published claim — the error-shell census, which read seven captures and two messages when
   the eighth capture and the third message were sitting in that subdirectory.
3. **Live-session** — seen while logged in, with no artifact kept.
4. **Site JS** — read out of `js/corner/*.js`. **Authoritative for endpoints, field names and result
   codes, but it says what the site *sends*, not what the server *answers*.**

Where a claim carries no class, that is a defect rather than a fifth class — read it as unverified
and go and check it.

**The ladder is worth having because claims climb it.** Rounds of executed writes on 2026-08-09 moved
several of this wiki's statements from rung 4 to rung 1: that title parts posts `newTitle1/2/3` and
needs nothing staged, that the costume set rule is the *server's* and not the page script's, that
`ajax/update_player.php` really is a 404, and that turning 双打譜面 off removes those songs from the
score list rather than blanking them.

**And climbing the ladder is not the same as being confirmed.** Several of those arrived as
corrections, and one of them corrected a claim this page had itself used as an example of the ladder
working: an earlier version of this paragraph said the executed writes had established *that the
settings endpoint reads the `select_\*` member of a paired field and never the hidden one*. Writing
the two pairs that had not been written found that **one of the four is the other way round**. Two
executions, both genuine, and the rule read off them was still wrong — because two of four is a
sample, not a structure. A claim read out of `js/corner/*.js` is a good hypothesis and nothing more;
a claim read off two executions is a better one, and still a hypothesis about the other two.

Where a page relies on the JavaScript rather than an observed call, it says so. Where something is
unverified, the page marks it rather than dropping it. **[To be verified](To-Be-Verified) is the
shortlist of open questions that block work, with what would settle each — it is a shortlist and
says so; several reading pages carry their own longer "Still open" list, and a page is the fuller
record of what it does not know.**

**What this page will not promise.** An earlier version said *nothing uncertain is asserted here as
fact*. That was too strong, and it was false at the time — the data-model page stated the profile
panel's scope as fact while [To be verified](To-Be-Verified) carried the same question as open.

A second attempt narrowed it to *each page's own footing is sound; only cross-page currency is not
guaranteed*. **That was still too strong.** A verification pass over the rewritten pages found
claims labelled *Captured* that the captures did not support — among them "no title in common with
page 1" on the recent feed, which is false against one of the two page-1 captures, and a marker
count that did not add up. Every one of those has been corrected, which is the point: they were
found by someone re-deriving the numbers, not by the page asserting harder.

**A third attempt promised that every claim says what it rests on. That is weaker than the first two
and still not true.** A second verification pass, run over the corrected pages, found four more on
the two most-read pages here: a marker count with nothing behind it, a field count that disagreed
with the page that owns the field, a class name (`stageCnt`) that appears nowhere on Hiroba and
nowhere in the model, and a browser-behaviour claim that the capture toolkit's own README had
already recorded an experiment refuting. Each of those had survived a rewrite *and* a verification
pass. Each was found by someone re-deriving a number, not by anyone re-reading the prose.

**A fourth attempt promised that the evidence is on disk and is enough to check *any* claim here
against. That one was false on this page's own terms**, two sections above: rungs 3 and 4 of the
ladder are *live-session* — "seen while logged in, with no artifact kept" — and site JS. A claim
resting on a live reading has nothing on disk to check it against, by definition. Nor is the gap
only rung 3. Some claims on rungs 1 and 2 rest on evidence that was **on** disk and is not any more,
or that was never a file at all: six of the second account's genre pages were deleted for data
minimisation, so the 11,564-chart sweep behind the crown-suffix findings cannot be re-run (6,368 of
it survives); the `status_10_` probe that established there are exactly 19 option icons was a
network fact of the moment, and what disk holds is the 19 icons; and the Bandai Namco ID pages the
login flow passes through (`login.html`, `passkeyInfo.html`) have never been captured, so every
selector this wiki gives for them — `#mail`, `#pass`, `#btn-next`, `#btn-create` — rests on one
walked login. (`login_select.php` used to sit in this list; it was captured on 2026-08-09.) Each of
those says so where it is claimed — which is the system working — but "any
claim" was still the wrong word.

**The two newest errors are not broken promises but broken claims, and they are the same family as
every other one on this list.** Both fell on 2026-08-09, to requests rather than to re-reading:

- **A "structural rule" that turned out to be 3–1.** [Settings](Writing-Settings) said the server
  reads the `select_*` member of a paired field and treats the plain-named hidden one as output. Two
  of the four pairs had been written; the page called that structural, on the reasonable ground that
  one of the two was a control that moved zero fields. Writing the other two found that
  `double_song_disp` reads the **hidden** member and ignores the select entirely — writing the select
  alone is a no-op that still answers `result: 0`. The advice the page gave (*send both members with
  the value you mean*) survives; the reason it gave for that advice does not. It had been kept as
  belt and braces for pairs nobody had tested, and it was the only thing standing between a client
  and a silently ignored write.
- **A claim published from inference that one request refuted.**
  [Dan and rankings](Reading-Dan-and-Rankings) told client authors that a synthesised
  `rank_detail.php` URL for a 【双打】 chart "is a request for a table that does not exist" — inferred
  from `rank_list.php` omitting those songs, published as a rule, and admitted in its own last
  sentence to have never been tried. It was tried: the table is real, ten rows, 17 KB. What survives
  is the narrower true thing — the **list** omits 双打, the per-chart tables do not.

Neither was carelessness, and neither was found by re-reading the prose. One was found by writing the
two cases nobody had written; the other by making the one request the claim said would fail.

### A third kind of error: questions left open that the evidence already answered

**Every failure listed above is a claim asserted beyond its evidence. This one runs the other way,
and it turned up on 2026-08-09.** A read-only sweep set out to answer a list of open questions, and
**six of them needed no request at all** — the answers were in captures this project had held for
days:

| Recorded as unobserved | Where the answer already was |
|---|---|
| `open_status`'s value set, "nothing here enumerates the setting's values" | the whole `<select>` in `settings.html` — and [settings](Writing-Settings) had listed both values the entire time, so **the wiki asked on one page a question it answered on another** |
| `dan_disp` — never connected to anything | the same `settings.html`, one field lower |
| The 47-id `area_id` ↔ prefecture map, which [dan and rankings](Reading-Dan-and-Rankings) said "would have to be enumerated banner by banner" | the whole `<select>` in `user-search-dan15.html` |
| Where my page's three `id="_tckt"` elements sit | countable in `profile.html` |
| "the fifteen recent rows" | the recent captures held **60** rows across twelve files; counting the files says so *(that was the figure when the sweep ran; the corpus has since grown to **65** rows across thirteen — the number moved again, which is the point)* |
| Which charts carry `crown_button_played_0` | one grep over the eight genre lists gives all sixteen |

**The corpus was under-read, not insufficient.** That is a different failure from the ones above and
it needs a different habit, because "check the claim against a capture" does not catch it — there is
no wrong claim to check. What catches it is the reverse move: **before spending a request on an open
question, grep the corpus for the field, the id or the string it is about.** It costs seconds and it
is the cheapest evidence on the ladder.

**It happened again the same day, in a third form: not a question left open, but a *rule* left
unstated where the corpus determined it.** A verification pass on 2026-08-09 found three, and none
needed a request:

| What the wiki recorded | What the corpus already determined |
|---|---|
| "The nickname's own markup **varies between profiles**" — the variation noted, the rule left unexplained, measured over seven | It is not variation. **The dan label decides it**, 10 for 10 over the 11 open profiles: a player with a dan label gets a two-child flex row, a player without gets a bare `div`. That is why a reader written against my page fails on exactly the dan-less half ([friends and players](Friends-and-Players)) |
| The `silver_crown_coun` misspelling "verified against **one** other player's captured profile" | It is on **10 of the 10** panels on disk — every open profile that renders one. The evidence was ten times stronger than the sentence claimed, and `contracts.md` had said 10/10 while this page said one |
| "the genre's **five 双打 songs** are gone — 621 distinct `song_no` down to 617" | Five **blocks**, **four songs** — 621 − 617 = 4, because song 1239 contributes an おに block and a separate 裏 block. The same page's own eight-song total then made "the other three live in genres 1 and 5" fail to reconcile: 8 − 4 = **four** ([score list](Reading-Score-List)) |

**Understating your evidence is the same defect as overstating it** — both are a sentence that does
not match the measurement, and the understated one is worse in one way: nobody re-checks a claim that
already sounds cautious.

**And a second sweep the same day closed four more open questions with nothing but grep**, including
two the wiki had said could only be settled by walking or fetching:

| Recorded as open | What the corpus already held |
|---|---|
| "**How deep `history_mynews.php` goes** … it has to be walked, and nobody has" | Every autopager page renders its own depth: `if (current.page >= N)`, `N` = page count capped at 10. All four mynews captures say **3**. Data-driven, not a template constant — `user_search.php` emits `10` and `1` from the same template ([reading: history](Reading-History#the-page-tells-you-its-own-depth-and-this-one-says-three)) |
| "**Where `user_search.php`'s results end** … whether it mimics the ranking pager's empty arrow … is unobserved" | The arrow branch is **impossible**: `class="arrow"` is in **0 of 14** `user_search.php` captures. Half the question was never open |
| "Whether the server needs **`other=1`**" | Two executed GETs on disk carry neither `other=1` nor `mode=0` and are still answered: the open player's with their detail page, the closed player's with its 非公開 shell. That detail page is a **reduced** one, four play counts short of mine, and no capture of it with `other=1` exists, so whether the parameter changes what it prints is untried *(this cell said both GETs "render another player's detail page in full"; corrected 2026-09-26, see [score detail](Reading-Score-Detail#another-players-page))* |
| "`ajax/compe_create.php` **fields** and `challenge_respond`'s `status` values" | Both tabulated in full on [competitions](Competitions-and-Challenges), the page the entry links to |

Plus three sentences that contradicted another page: [score detail](Reading-Score-Detail) said a
logged-out detail request "has never been captured" 20 lines below the section tabulating that
capture; [dan and rankings](Reading-Dan-and-Rankings) still said "nothing here enumerates
`open_status`'s values" — the very sentence this page cites above as the canonical example, corrected
on two pages and missed on the third; and [profile](Reading-Profile-and-MyDon) pointed at a
`To-Be-Verified` entry that had already been deleted. **A cross-reference outlives the thing it
describes**, which is its own small failure mode: settling a question means deleting the pointer as
well as the entry.

Two related traps that produced the same result:

- **A question in `To-Be-Verified` outlived its answer.** Settling something means deleting the open
  item *and* moving the answer, in the same change — the rule the skill already states. When only
  half happens, the wiki disagrees with itself and the open list is the half people read.
- **Counts get quoted from prose instead of from disk.** "The fifteen rows here" was written when
  three captures existed and survived the corpus quadrupling twice. Re-derive a number when you use
  it in an argument; a number that has been carried forward is a claim like any other.

So what this page promises is this, and it is narrower and true: **on the two strongest rungs, a
claim re-derives from disk unless its own page says otherwise.** Every executed request is recorded
under `reference/executed-writes/`; a *captured* claim can be recounted against
`reference/hiroba-pages/`, `site-js/`, the icon sets and the catalogue dump. The handful of
exceptions are named where they are claimed, and they are exceptions rather than the shape of the
thing. That is where every correction listed above came from — someone recounting, not someone
re-reading. **Below those two rungs there is nothing to check against at all, and the page must say
which rung it is on.** Not that every
claim is right, and not that every claim admits what it rests on. The wiki has been wrong repeatedly
and in one direction — a claim true of the pages someone had, asserted as true of the site — and the
fix has never been to assert harder.

Two habits follow, and they are the useful part:

- **When two pages disagree, prefer the one that shows its measurement**, and treat the disagreement
  itself as a finding worth writing down.
- **When a claim matters to what you are building, re-derive it.** The captures are on disk for
  exactly that. A page that survives someone re-deriving its numbers is worth more than one that
  sounds certain.

**Writes have been executed, not just read.** **Nine** areas — the ↻ refresh, the favourite folder,
the My Don costume, the title, the title parts, the settings, the rename, 大好きな曲, and the
きせかえタンス preset — each captured, read back, and restored to its previous value. They run across
**nine write endpoints** and **nineteen distinct request/response shapes** over seventeen rows. A
tenth URL has been POSTed and turned out not to be a write endpoint at all:
`ajax/update_player.php` answers a plain Apache 404. **Those numbers are re-derived by counting the
table on [Writing data](Writing-Data)** — that page owns them, and they are counts of *shapes*, not
of requests, since several endpoints were sent repeatedly with an already-listed shape. The
non-restorable rows are the rejections — the 404, the missing-header shell, the refused title part
and the refused rename — which wrote nothing to restore. The newest area is also the weakest: the
preset write was made as a deliberate no-op, so its shape is known and its effect is not.

Several of those writes corrected something this wiki had wrong — that a `result: 0` means the value
was written (three endpoints now answer `0` to a write that moves nothing), that the POST body is the
form, that a field name on a form is the field name the server wants, that sending a field at its
correct value protects it (at the costume endpoint it does not), and that every write on the site
carries a token and answers with a number (one takes no token and answers with a string).

The pages were written from sessions on a maintainer's own account (region Hong Kong, which is how
we know the JP server accepts overseas accounts), plus one other player's public pages, sampled
under the rules in [fetch safety](Fetch-Safety) and kept to what those pages publish. The captured
pages themselves are **not published** — they carry a real taiko number and nickname, so they are
kept privately as reference material, and the repository's tests assert against hand-written
excerpts that contain no real data instead. The twelve screenshots come from the same account with
the identifying fields replaced by same-shape placeholders — see
[Capturing screenshots](Capturing-Screenshots).

## Pages in this wiki

Nineteen pages besides this one — count the `.md` files in the wiki checkout, less this one and
`_Sidebar.md`, which is the sidebar rather than a page. Every one of the nineteen is listed below.

**Getting in and getting around**

- **[Authentication and accounts](Authentication-and-Accounts)** — the login flow, the session
  cookie, card select, the browser User-Agent the site insists on (measured: what it rejects is a
  UA that is not a complete browser string, and *not* headless), and the site's own statement that
  one login can hold up to three cards.
- **[Page map](Page-Map)** — every URL we know, read and write, with query parameters and an
  a marker on each row saying how well it is known — captured, seen live, merely linked, or named
  only in the site's JavaScript.
- **[Data model](Data-Model)** — how those pages project onto the entities the app stores: pages are
  viewports, not entities. Also where the model and the captured pages disagree.
- **[Refreshing data](Refreshing-Data)** — the ↻ button: how arcade play actually reaches Hiroba,
  why a read without it can be stale, and why it counts as a write.

**Reading**

- **[Reading: score list](Reading-Score-List)** — `score_list.php`, crown states, all five levels,
  and why this page is the song catalogue.
- **[Reading: score detail](Reading-Score-Detail)** — `score_detail.php`, every field and its
  exact marker, option-flag decoding, not-played detection.
- **[Reading: profile and My Don](Reading-Profile-and-MyDon)** — `mypage_top.php` and
  `mypage_kisekae.php`, including what the score panel actually counts.
- **[Reading: history](Reading-History)** — news, titles obtained, and recently played songs; the
  recent tab paginates and is the richest delta on the site.
- **[Reading: rewards and unlocks](Reading-Rewards)** — what this card owns, and the closest thing
  the site has to a check that a write is allowed. Not an allow-list: for costumes the catalogue is
  a strict subset of what the picker offers, so validating strictly against it rejects items the
  site itself provides.
- **[Reading: dan and rankings](Reading-Dan-and-Rankings)** — the dan board, whose state exists only
  as pixels, and the ranking tables.

**Writing**

- **[Writing data](Writing-Data)** — the GET-token → POST-ajax pattern, every write endpoint, the
  result codes, and the cases where the body is not the form.
- **[Writing: game and profile settings](Writing-Settings)** — the 25-pair settings form, the two
  fields the handler appends that the form cannot supply, and the five it repeats.
- **[Writing: title, title parts, and Donder name](Writing-Titles-and-Name)** — the three `mode`s of
  one endpoint.
- **[Writing: favourite songs](Writing-Favorite-Songs)** — the two different favourite mechanisms,
  and why one needs staging and the other does not.

**People and events**

- **[Friends and other players](Friends-and-Players)** — the three relationship lists, player search,
  `user_profile.php` (another card's public page, where the site misspells its own silver-crown
  class — one of several such traps, alongside the list page's two-l `donderfull`),
  follow and block.
- **[Competitions and challenges](Competitions-and-Challenges)** — 大会 and 挑戦状; documented from
  `battle.js`'s seven endpoints, none of them called, out of scope for now.

**Operating**

- **[To be verified](To-Be-Verified)** — the open questions that block work, what each blocks, and
  how to settle it. A shortlist, not an index of everything unknown.
- **[Fetch safety](Fetch-Safety)** — how to fetch without getting the account banned, and which of
  its numbers are measured (almost none).
- **[Capturing screenshots](Capturing-Screenshots)** — the convention for the annotated images on
  these pages, and how to redo one when the markup moves.

## The two constants that shape everything

- **Session cookie is `_token_v2`.** Everything else (`_ga`, OneTrust) is non-session. Once a
  WebView login sets this cookie, a native or CLI HTTP client can drive every fetch — provided it
  also sends a **complete browser User-Agent string**, because a bare or non-browser UA gets a small
  "recommended browsers" shell with no data and no login form
  ([authentication](Authentication-and-Accounts)). Native/CLI are not bound by same-origin; a Web
  build is, which is why Web can only ever inject into a Hiroba page.
- **Almost every write goes `GET the edit page for `_tckt` → POST the full field set to
  `ajax/*.php`.** Read that as **this project's rule, not a description of the site**: two executed
  writes break its first step — one has no edit page at all, one was a bare POST with no preceding
  GET — and both wrote correctly, so nothing here says Hiroba *requires* a GET first
  ([writing data](Writing-Data) makes the distinction).
  **Twenty** live `ajax/*.php` write endpoints are named across this wiki — title / title parts /
  name (one endpoint, three `mode`s) and its pre-check, My Don and its pre-check, the きせかえタンス
  preset, settings, the two favourites, follow and unfollow, block and unblock, three challenge
  endpoints, four competition endpoints, and the ↻ refresh itself. (Re-derived by counting the
  distinct `ajax/*.php` names in this wiki's own pages: twenty-one, less the dead one below.)
  (`ajax/update_player.php` is dead code: an **executed** POST answers a plain Apache 404,
  `text/html; charset=iso-8859-1`, not the site's own error shell.) Outside that count sit
  `card_add.php`, which is not an ajax endpoint; the profile comment, whose endpoint URL is genuinely
  unknown; and `mypage_kisekae.php?fav=<1|2>`, a **state-changing GET** that applies a stored costume
  preset and has deliberately not been fetched.

  **"Almost" is load-bearing**, and each exception is executed: the rename has **no edit page** —
  its form is a dialog inside my page; 大好きな曲 was written by a **bare POST with no preceding GET
  of any kind**; the title pre-check `ajax/check_ip_title.php` carries **no `_tckt`** at all, its
  whole body being `mode` and `newTitle`; and the きせかえタンス preset write carries no `_tckt`
  either — the only *write* on the site that does not — while answering with `result` as the string
  `"0"` rather than a number. Keep the pattern anyway — it is cheap, and it is what caught the
  favourite-folder endpoint answering success to a write it discarded. See
  [Writing data](Writing-Data).
