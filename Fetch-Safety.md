# Fetch safety

Hiroba is someone else's service. The overriding rule is **don't get the user banned.** The actual
ban thresholds are unknown, so every default is cautious and "fetch more" is always an explicit
user choice, never automatic.

## The defaults (conservative by design)

- **Bounded concurrency:** 2–3 in-flight requests. (The bookmarklet used 5; we go lower for a
  long-running native/CLI client that is less "obviously a human in a browser.")
- **Spaced with jitter:** put a randomized gap between requests, not a fixed tick.
- **Incremental:** fetch only what changed. Use the score-list crown+score fingerprint to decide
  whether a detail page is worth re-fetching.
- **Budgeted per run:** cap the number of requests a single sync may make; stop when the budget is
  spent and resume later.
- **Resumable:** an interrupted run picks up where it stopped, not from the start.
- **Back off on 403 / 429:** treat these as "slow down or stop," widen the delay, and circuit-break
  rather than hammering.

## Where this lives in code

- `packages/core/src/sync/rate-limiter.ts` — `RateLimiter`: concurrency + spacing + jitter, with an
  **injected clock** so tests are deterministic.
- `packages/core/src/sync/incremental.ts` — `decideFetch`: classifies a resource as new /
  cooling-down / unchanged-fresh / stale-or-changed.
- `SyncState` (`models.ts`) — per-resource `lastFetchedAt`, `fingerprint`, and `nextEligibleAt`
  (the backoff gate). Persisted in the `sync_state` table.

## The incremental decision

For each account, fetch the genre lists first (rate-limited), compute a per-chart fingerprint
(crown + score signature), and only fetch a detail page when the fingerprint changed. This is what
keeps a routine sync down to a handful of requests instead of the whole catalog.

[`history_recent_score.php`](Reading-History) is an even cheaper first look: one page saying which
songs were played recently, instead of eight genre lists.

Fingerprint tuning is a real risk: too loose and it misses genuine changes; too tight and it
re-fetches everything. Test both directions.

## The refresh button is not a read

The ↻ icon posts to `ajax/update_score.php` / `ajax/update_player.php` and makes Hiroba call the
game server — the site itself allows it 10 seconds. Call it **at most once per sync run, and only
when the user asked for fresh data**, never per genre and never in a retry loop. See
[Refreshing data](Refreshing-Data).

Everything under [friends](Friends-and-Players) and
[competitions](Competitions-and-Challenges) touches other people. Those endpoints are never part of
an automated run at all.

## Request hygiene

- Send the session cookie (`_token_v2`) and a plausible, stable User-Agent and headers.
- Never log the session cookie.
- Prefer fetching pages the user actually wants over pre-fetching everything "just in case."

## What we still don't know

- The real rate limits — how often is safe. Treat the numbers above as cautious guesses, not
  measured limits, until there is evidence.
- Whether the site flags unusual header/UA combinations. Keep requests unremarkable.
