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

**Everything stated on these pages was confirmed** — in a live logged-in session, against a
committed fixture, or read out of the site's own JavaScript (which is authoritative for endpoints,
field names and result codes, but says what the site *sends*, not what the server *answers*). Where
a page relies on the JavaScript rather than an observed call, it says so.

**Everything not confirmed is on one page: [To be verified](To-Be-Verified).** Nothing uncertain is
asserted here as fact. Seven writes have been executed and captured — the ↻ refresh, the favourite
folder, the My Don costume (twice), the title, the settings, the rename, and 大好きな曲 (recorded
from a save performed by hand) — and several of them corrected something this wiki had wrong; see
[Writing data](Writing-Data).

The pages were written from sessions on a maintainer's own account (region Hong Kong, which is how
we know the JP server accepts overseas accounts). The captured pages themselves are **not published**
— they carry a real taiko number and nickname, so they are kept privately as reference material, and
the repository's tests assert against hand-written excerpts that contain no real data instead. The
screenshots come from the same account with the identifying fields replaced — see
[Capturing screenshots](Capturing-Screenshots).

## Pages in this wiki

**Getting in and getting around**

- **[Authentication and accounts](Authentication-and-Accounts)** — the login flow, the session
  cookie, card select, and why one login can own several accounts.
- **[Page map](Page-Map)** — every URL we know, read and write, with query parameters.
- **[Data model](Data-Model)** — how those pages project onto the entities the app stores: pages are
  viewports, not entities.
- **[Refreshing data](Refreshing-Data)** — the ↻ button: how arcade play actually reaches Hiroba,
  and why a read without it can be stale.

**Reading**

- **[Reading: score list](Reading-Score-List)** — `score_list.php`, crown states, all levels.
- **[Reading: score detail](Reading-Score-Detail)** — `score_detail.php`, every field and its
  exact marker, option-flag decoding, not-played detection.
- **[Reading: profile and My Don](Reading-Profile-and-MyDon)** — `mypage_top.php` and
  `mypage_kisekae.php`.
- **[Reading: history](Reading-History)** — news, titles obtained, and recently played songs.
- **[Reading: rewards and unlocks](Reading-Rewards)** — what this card owns; the source of truth for
  validating a write.
- **[Reading: dan and rankings](Reading-Dan-and-Rankings)** — the dan board and the ranking tables.

**Writing**

- **[Writing data](Writing-Data)** — the GET-token → POST-ajax pattern, every write endpoint, and
  the result codes.
- **[Writing: game and profile settings](Writing-Settings)** — the ~25-field settings form,
  including the default play options the arcade applies.
- **[Writing: title, title parts, and Donder name](Writing-Titles-and-Name)** — the three `mode`s of
  one endpoint.
- **[Writing: favourite songs](Writing-Favorite-Songs)** — the two different favourite mechanisms.

**People and events**

- **[Friends and other players](Friends-and-Players)** — the three lists, player search, follow and
  block.
- **[Competitions and challenges](Competitions-and-Challenges)** — 大会 and 挑戦状; documented, out
  of scope for now.

**Operating**

- **[To be verified](To-Be-Verified)** — every open question, what it blocks, and how to settle it.
- **[Fetch safety](Fetch-Safety)** — how to fetch without getting the account banned.
- **[Capturing screenshots](Capturing-Screenshots)** — the convention for the annotated images on
  these pages, and how to add one.

## The two constants that shape everything

- **Session cookie is `_token_v2`.** Everything else (`_ga`, OneTrust) is non-session. Once a
  WebView login sets this cookie, a native or CLI HTTP client can drive every fetch. Native/CLI are
  not bound by same-origin; a Web build is, which is why Web can only ever inject into a Hiroba page.
- **Every write is `GET the edit page for `_tckt` → POST the full field set to `ajax/*.php`.** One
  CSRF pattern covers all ~15 write endpoints — title, name, My Don, settings, favourites, friends,
  challenges, and the ↻ refresh itself. See [Writing data](Writing-Data).
