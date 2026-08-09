# Fetch safety

Hiroba is someone else's service. The overriding rule is **don't get the user banned.** The actual
limits are unknown, so every default is cautious and "fetch more" is always an explicit user choice,
never automatic.

Read this page for the posture, not for numbers. Almost none of what follows has been measured, and
the section headings say which is which.

## What is actually known

Four facts, and that is the whole evidence base.

- **The bookmarklet fetches faster than anything proposed here, with no spacing at all.**
  `hiroba-score-bookmarklet/hiroba_score_export.js` requests all **8 genre lists at once**
  (`GENRES.map(...)` into a single `Promise.all`), then runs the detail pages through a worker pool
  of `DETAIL_CONCURRENCY = 5`. **Nothing spaces the requests**: each worker takes the next queue item
  the instant the previous one resolves, with no delay, no jitter and no cap on the run. It queues
  one `score_detail.php` per oni/ura chart whose list row carries a `crown_button_*` image that is
  not `crown_button_none`, so the request count is however much the account has played — uncapped. It runs inside the page, so it
  carries the browser's own User-Agent and cookie, and it is a shipped tool that people use.
- **Nothing on disk records how that went.** No log, no refusal, no rate-limit response, no
  confirmation of a clean run. "It seems to work" is the strongest honest statement, and it is not
  evidence of a limit.
- **The site allows its own refresh 10 seconds — on one of its two callers.** `update.js` sets
  `timeout: 10000` on
  `ajax/update_score.php` and 3000 on the other two plugins. That is the site telling us how long it
  expects its own slowest call to take, which is the one number here that came from Hiroba rather
  than from us. See [Refreshing data](Refreshing-Data).
- **The heaviest read this project makes does not have to spend the session at all.** *Measured
  2026-08-09*: every generated image keyed by an explicit id in the query string —
  `imgsrc_dani.php?taiko_no=`, `imgsrc_danlabel.php?taiko_no=`, `imgsrc_titleplate.php?taiko_no=`,
  `imgsrc_tokenplate.php?id=` — is **byte-identical with and without a cookie** (SHA-256 compared).
  So the nineteen-plate dan read is public and cacheable, and can be served from a shared cache
  across accounts. Images keyed only by *who you are* still need the session, and cookie-less they
  come back as a **43-byte 1×1 GIF at status 200**, not an error
  ([page map](Page-Map#generated-images)) — so a fetcher must check content type and size, not
  status. **Whether Hiroba rate-limits cookie-less image traffic at volume is untested**: four images
  were fetched that way, not nineteen, and "it is public" is not "help yourself".

Also settled, and on its own page: a request must send a full browser User-Agent string or it gets a
2,460-byte "recommended browsers" shell instead of data, and the session cookie works fine outside a
browser. Both are in [Authentication and accounts](Authentication-and-Accounts) — defer to that page.

## The defaults, and where each one came from

| Default | The figure | Where it came from |
|---|---|---|
| Bounded concurrency | **2–3** in flight | Chosen, never measured. The reasoning: stay under the bookmarklet's 5 (and well under its unbounded 8 for lists) because a long-running native/CLI client is less "obviously a human in a browser" than a script the user just clicked |
| Spaced with jitter | **no interval has been chosen** | A shape, not a number. "Randomized gap rather than a fixed tick" is the whole of it |
| Budgeted per run | **no budget has been chosen** | Likewise. The idea is a cap on requests per sync, spend it and resume later |
| Back off on 403 / 429 | **no delay, no multiplier, no circuit-break threshold** | A posture. **Neither status has ever been seen from this site** — see below |
| Incremental | — | Not a rate limit but the main lever: fetch only what changed, using the score-list crown+score fingerprint to decide whether a detail page is worth re-fetching |
| Resumable | — | An interrupted run picks up where it stopped, not from the start |

**403 and 429 are guesses about a service we have never seen refuse anything.** Exactly one non-200
has ever come back, and it is not a refusal: a plain Apache **404** on `ajax/update_player.php`, an
endpoint that does not exist — executed and recorded on 2026-08-09. Neither status has ever been
seen from a request the site declined to serve.

**And the refusals it does make arrive as 200.** A lost session comes back as the login page. A bad
User-Agent comes back as a shell page. An ajax POST without `X-Requested-With` comes back as the
site's error page. All three are HTTP 200, and all three look like success to anything watching
status codes — though only the third has its status and content type recorded on this side of the
wiki (*executed 2026-08-09*, and re-checkable in `reference/executed-writes/`); the first two are
[Authentication and accounts](Authentication-and-Accounts)' claims, and that page is the one to
correct if either turns out to answer something else. So a client that only watches for 403/429 is
watching a signal this site has never sent. Treat *any* unexpected response shape — a login page where data was
expected, the browser-recommendation shell, a truncated body — as the stop condition, and keep the
numeric statuses as one case among several.

## Do not settle this by probing

The obvious way to replace the guesses above is to push the rate until something breaks. **Don't.**
The account under test is a real player's, the thing being risked is their access to their own data,
and a rate limit found by tripping it is a rate limit found on a banned account. This is the one open
question on this wiki that is better left open. It gets answered by accident, if ever.

What that leaves is the honest position: the numbers are conservative because slow is cheap and a ban
is not, not because anyone knows where the line is.

## What the code has to provide — a specification, not a description

None of this exists yet. As of 2026-08-09 `packages/core/src/` is DOM parsers, models, the dan-image
readers and result types; there is no HTTP client, no rate limiter, and no `lastFetchedAt` or
`nextEligibleAt` anywhere in `packages/`. This section is the design to build against.

- A **rate limiter**: concurrency + spacing + jitter, with an **injected clock** so tests stay
  deterministic.
- A **fetch decision**: classify a resource as new / cooling-down / unchanged-fresh /
  stale-or-changed.
- **Sync state** per resource: `lastFetchedAt`, `fingerprint` and `nextEligibleAt` (the backoff
  gate), persisted so an interrupted run can resume.

Because the figures are unmeasured, they should be **configuration with conservative defaults**, not
constants compiled into the limiter. Then a number can be revised without touching the mechanism.

## The incremental decision

For each account, fetch the genre lists first (rate-limited), compute a per-chart fingerprint
(crown + score signature), and only fetch a detail page when the fingerprint changed. This is what
keeps a routine sync down to a handful of requests instead of the whole catalog — and it is worth
more than any spacing number, because the cheapest request is the one not made.

[`history_recent_score.php`](Reading-History) is an even cheaper first look: one page saying which
songs were played recently, instead of eight genre lists. And it goes deep — *measured 2026-08-09*,
**one request and ~28 KB per five charts** (28,159–28,519 bytes across the 13 captures), and the feed
**ends at page 200, or 1000 charts**
(`page=201` clamps back to page 1). So "walk back until you meet something you know" has a known
price per page and a known worst case: 200 requests and ~5.6 MB to exhaust it, which is not a sync
plan. **The walk is bounded by what the client already has, or by 1000 charts, whichever comes
first** — a client further behind than that has to fall back to the genre lists.

Fingerprint tuning is a real risk: too loose and it misses genuine changes; too tight and it
re-fetches everything. Test both directions.

## The refresh button is not a read

The ↻ icon posts to `ajax/update_score.php` and makes Hiroba call the game server. Call it **at most
once per sync run, and only when the user asked for fresh data**, never per genre and never in a
retry loop. Whether the site limits repeated refreshes is unknown and is not worth finding out. See
[Refreshing data](Refreshing-Data).

Everything under [friends](Friends-and-Players) and
[competitions](Competitions-and-Challenges) touches other people. Those endpoints are never part of
an automated run at all.

## Request hygiene

- Send the session cookie (`_token_v2`) and a full browser User-Agent — the shape matters, see
  [Authentication and accounts](Authentication-and-Accounts).
- Never log the session cookie.
- Prefer fetching pages the user actually wants over pre-fetching everything "just in case."

Open questions about this page are collected in [To be verified](To-Be-Verified).
