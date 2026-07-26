# Refreshing data

Hiroba does not show your arcade play the moment you make it. The site holds a copy, and that copy
is refreshed when **you ask for it** — the ↻ icon in the top-right corner of my-page and the score
pages. Everything else on this wiki reads whatever that last refresh produced.

This page is why "sync" in this project means two different things, and why they must not be
confused: *refreshing Hiroba's copy from the arcade*, and *fetching Hiroba's copy into our cache*.

## The two refresh endpoints

Read from `js/corner/update.js`, which ships **three** jQuery plugins, and verified live against
each page's own binding call. All of them first show a browser `confirm("更新しますか？")`, so a
refresh is always a deliberate user action on the site.

| Plugin | POSTs | Body | Timeout | Bound where (observed) |
|---|---|---|---|---|
| `UpdateScore` | `ajax/update_score.php` | `_tckt` | 10 s | `a[id="UserUpdate"]` on my-page, `a[id="ScoreUpdate"]` on the score pages |
| `UpdatePlayer` | `ajax/update_player.php` — **does not exist** | `_tckt` | 3 s | nowhere |
| `UpdateBattle` | `ajax/update_score.php` — the same endpoint | `_tckt` | 3 s | `a[id="BattleUpdate"]` on `compe_top.php` |

**There is only one refresh.** `ajax/update_player.php` answers a plain Apache **404** — "The
requested URL /ajax/update_player.php was not found on this server" — so `UpdatePlayer` is dead code
that ships but has nothing behind it. Every ↻ on the site posts `update_score.php`: my-page's
anchor is *named* `UserUpdate` but is bound to `UpdateScore`, and the competition corner's
`UpdateBattle` posts the same endpoint with a shorter timeout. Do not build a "refresh profile"
action on the dead one. The history pages load `update.js` but bind no anchor — they have no ↻.

`_tckt` comes from `#content #_tckt` on the current page — the same CSRF token every write uses.

### Not every page can refresh

The ↻ icon appears on pages that do not carry the token:

| Page | Token in `#content` | ↻ present |
|---|---|---|
| `mypage_top.php` | 32 chars | yes |
| `score_list.php?genre=N` | 32 chars | yes |
| `score_detail.php` | **none** | yes |
| `index.php`, the history pages | none | no |

On `score_detail.php` the handler therefore posts an empty token and the refresh fails. If a client
wants to refresh, it must take the token from `mypage_top.php` or a score list — not from wherever
the user happens to be.

### The response

A captured refresh, posted from `score_list.php?genre=1` with that page's token:

```
POST ajax/update_score.php     body: _tckt=<32 chars>
200 application/json           {"result":0,"back_url":"https://donderhiroba.jp/score_list.php?genre=1"}
```

`back_url` is simply the page you were on. The site branches on `result`:

| `result` | Meaning | What the site does |
|---|---|---|
| `0` | Refreshed | alert 更新しました, then navigate to `data.back_url` |
| `705` | Failed; the page is stale | asks you to reload the page (the `_tckt` is no longer good) |
| `901` | Maintenance | asks you to wait |
| anything else | Failed | generic failure |

`back_url` is where the site sends you afterwards, so the caller does not have to guess which page
to re-read.

## Why this matters here

- **A read without a refresh can be stale.** If a user played an hour ago and never pressed ↻, our
  fetch will faithfully cache yesterday's numbers. That is Hiroba's behaviour, not a bug in the
  parser.
- **A refresh brings play data, not settings.** The arcade does not edit your Hiroba settings —
  those flow the other way, as defaults the cabinet loads (see [settings](Writing-Settings)). What
  play does change is what you *own*: titles, costumes, songs and tones unlock through playing, and
  a refresh is when Hiroba notices.
- **Refresh is a write, not a read.** It costs Hiroba a call to the game server (that is what the
  10-second timeout is for) and it has a `_tckt`. Treat it under the
  [write rules](Writing-Data) and the [fetch limits](Fetch-Safety): explicit user action, no blind
  retry, generous spacing. Never call it in a loop, never call it once per genre.
- **The sensible shape for a sync run** is: refresh once (if the user asked for fresh data) → wait
  for `result: 0` → then do the incremental read pass. Refreshing after each page would be both
  pointless and rude.
- `result: 705` is the signal to re-GET the page for a fresh `_tckt`, not to retry the same POST.

Open questions about this page are collected in [To be verified](To-Be-Verified).
