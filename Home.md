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

Each fact is tagged:

- **Verified** — confirmed in a live logged-in session or against a committed fixture. Authoritative.
- **To confirm** — inferred from the bookmarklet, the about page, or partial observation. Treat as
  a lead, not a guarantee.

The primary verified session was 2026-07-24, on a maintainer's own account (region Hong Kong, so
the JP server is confirmed to accept overseas accounts). Fixtures captured that day live in
`packages/core/test/fixtures`; the screenshots on these pages come from the same account, with the
identifying fields replaced — see [Capturing screenshots](Capturing-Screenshots).

## Pages in this wiki

- **[Authentication and accounts](Authentication-and-Accounts)** — the login flow, the session
  cookie, card select, and why one login can own several accounts.
- **[Page map](Page-Map)** — every URL we know, read and write, with query parameters.
- **[Reading: score list](Reading-Score-List)** — `score_list.php`, crown states, all levels.
- **[Reading: score detail](Reading-Score-Detail)** — `score_detail.php`, every field and its
  exact marker, option-flag decoding, not-played detection.
- **[Reading: profile and My Don](Reading-Profile-and-MyDon)** — `mypage_top.php` and
  `mypage_kisekae.php`.
- **[Writing data](Writing-Data)** — the GET-token → POST-ajax pattern and the three write endpoints.
- **[Fetch safety](Fetch-Safety)** — how to fetch without getting the account banned.
- **[Capturing screenshots](Capturing-Screenshots)** — the convention for the annotated images on
  these pages, and how to add one.

## The two constants that shape everything

- **Session cookie is `_token_v2`.** Everything else (`_ga`, OneTrust) is non-session. Once a
  WebView login sets this cookie, a native or CLI HTTP client can drive every fetch. Native/CLI are
  not bound by same-origin; a Web build is, which is why Web can only ever inject into a Hiroba page.
- **Every write is `GET the edit page for `_tckt` → POST the full field set to `ajax/*.php`.** One
  CSRF pattern covers title, My Don, and settings. See [Writing data](Writing-Data).
