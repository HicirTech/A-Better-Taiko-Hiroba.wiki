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

Every claim on these pages says what it rests on, in one of four classes, strongest first:

1. **Executed** — a request this project sent, with its body and its response recorded.
2. **Captured** — read off a page saved under `reference/hiroba-pages/` (**59** HTML captures) or a
   script under `reference/site-js/` (**10** files). Re-checkable offline.
3. **Live-session** — seen while logged in, with no artifact kept.
4. **Site JS** — read out of `js/corner/*.js`. **Authoritative for endpoints, field names and result
   codes, but it says what the site *sends*, not what the server *answers*.**

Where a page relies on the JavaScript rather than an observed call, it says so. Where something is
unverified, the page marks it rather than dropping it, and
**[To be verified](To-Be-Verified) collects the open questions with what would settle each.**

**What this page will not promise.** An earlier version said *nothing uncertain is asserted here as
fact*. That was too strong, and it was false at the time by way of one specific claim. Three things
found on 2026-08-09, while these pages were being rewritten against the evidence:

- [Data model](Data-Model) stated as fact that the profile page's crown and rank counts are computed
  **over the whole account**, while [To be verified](To-Be-Verified) carried the same question as
  open. It is settled now — the panel counts **levels 4 and 5 together**, おに plus 裏おに, with the
  measurement on [profile and My Don](Reading-Profile-and-MyDon) — and the data-model page has been
  corrected. But for a while the wiki asserted flatly something it also listed as unknown.
- [Friends and other players](Friends-and-Players) still says that slicing the panel by level
  reconciles nothing, which was the pre-de-duplication finding the profile page has since replaced.
  Two pages, one subject, and they do not yet agree.
- `js/corner/title_parts.js` **is on disk**, among the ten scripts under `reference/site-js/`, while
  [page map](Page-Map) lists it as never fetched and [titles and name](Writing-Titles-and-Name)
  builds its "weakest claim in this wiki" caveat on its absence. Reading it would settle the field
  names those pages document; nothing has.

So the honest statement is narrower, and it is the one to rely on: **each page states the footing
for its own claims, and that footing is re-checkable against `reference/`. What is not guaranteed is
that every page's account of what the project has already established is current** — the pages are
checked one at a time, not against each other, and today's rewrite found three places where one page
had moved on and another had not. When two pages disagree, prefer the one that shows its
measurement, and treat the disagreement as a finding.

**Writes have been executed, not just read.** Seven **areas** — the ↻ refresh, the favourite folder,
the My Don costume, the title, the settings, the rename, and 大好きな曲 — across **eight distinct
endpoints** and **ten recorded request/response pairs**, each captured, read back, and restored to
its previous value. 大好きな曲 has since been driven programmatically **both ways, set and cleared**,
with the bodies and responses captured; it is no longer a save performed by hand. Several of those
writes corrected something this wiki had wrong — that a `result: 0` means the value was written,
that the POST body is the form, that a field name on a form is the field name the server wants. See
[Writing data](Writing-Data).

The pages were written from sessions on a maintainer's own account (region Hong Kong, which is how
we know the JP server accepts overseas accounts), plus one other player's public pages, sampled
under the rules in [fetch safety](Fetch-Safety) and kept to what those pages publish. The captured
pages themselves are **not published** — they carry a real taiko number and nickname, so they are
kept privately as reference material, and the repository's tests assert against hand-written
excerpts that contain no real data instead. The twelve screenshots come from the same account with
the identifying fields replaced by same-shape placeholders — see
[Capturing screenshots](Capturing-Screenshots).

## Pages in this wiki

Nineteen pages besides this one.

**Getting in and getting around**

- **[Authentication and accounts](Authentication-and-Accounts)** — the login flow, the session
  cookie, card select, the browser User-Agent the site insists on, and why one login can own up to
  three cards.
- **[Page map](Page-Map)** — every URL we know, read and write, with query parameters and an
  evidence marker on each row.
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
- **[Reading: rewards and unlocks](Reading-Rewards)** — what this card owns; the source of truth for
  validating a write, with one caveat that matters for costumes.
- **[Reading: dan and rankings](Reading-Dan-and-Rankings)** — the dan board, whose state exists only
  as pixels, and the ranking tables.

**Writing**

- **[Writing data](Writing-Data)** — the GET-token → POST-ajax pattern, every write endpoint, the
  result codes, and the cases where the body is not the form.
- **[Writing: game and profile settings](Writing-Settings)** — the 25-field settings form and the
  seven fields the handler appends to it.
- **[Writing: title, title parts, and Donder name](Writing-Titles-and-Name)** — the three `mode`s of
  one endpoint.
- **[Writing: favourite songs](Writing-Favorite-Songs)** — the two different favourite mechanisms,
  and why one needs staging and the other does not.

**People and events**

- **[Friends and other players](Friends-and-Players)** — the three relationship lists, player search,
  `user_profile.php` (another card's public page, and the one place a class name is misspelled),
  follow and block.
- **[Competitions and challenges](Competitions-and-Challenges)** — 大会 and 挑戦状; documented from
  `battle.js`'s seven endpoints, none of them called, out of scope for now.

**Operating**

- **[To be verified](To-Be-Verified)** — every open question, what it blocks, and how to settle it.
- **[Fetch safety](Fetch-Safety)** — how to fetch without getting the account banned, and which of
  its numbers are measured (almost none).
- **[Capturing screenshots](Capturing-Screenshots)** — the convention for the annotated images on
  these pages, and how to add one.

## The two constants that shape everything

- **Session cookie is `_token_v2`.** Everything else (`_ga`, OneTrust) is non-session. Once a
  WebView login sets this cookie, a native or CLI HTTP client can drive every fetch — provided it
  also sends a **complete browser User-Agent string**, because a bare or non-browser UA gets a small
  "recommended browsers" shell with no data and no login form
  ([authentication](Authentication-and-Accounts)). Native/CLI are not bound by same-origin; a Web
  build is, which is why Web can only ever inject into a Hiroba page.
- **Almost every write is `GET the edit page for `_tckt` → POST the full field set to `ajax/*.php`.**
  **Nineteen** live `ajax/*.php` write endpoints are named across this wiki — title / title parts /
  name (one endpoint, three `mode`s) and its pre-check, My Don and its pre-check, settings, the two
  favourites, follow and unfollow, block and unblock, three challenge endpoints, four competition
  endpoints, and the ↻ refresh itself. (A twentieth name, `ajax/update_player.php`, answers 404 and
  is dead code.) Outside that count sit `card_add.php`, which is not an ajax endpoint; the profile
  comment, whose endpoint URL is genuinely unknown; and `mypage_kisekae_favorite_save.php`, a GET
  carrying state that has never been fetched.

  **"Almost" is load-bearing**, and each exception is executed: the rename has **no edit page** —
  its form is a dialog inside my page; 大好きな曲 was written by a **bare POST with no preceding GET
  of any kind**; and the title pre-check `ajax/check_ip_title.php` carries **no `_tckt`** at all,
  its whole body being `mode` and `newTitle`. Keep the pattern anyway — it is cheap, and it is what
  caught the favourite-folder endpoint answering success to a write it discarded. See
  [Writing data](Writing-Data).
