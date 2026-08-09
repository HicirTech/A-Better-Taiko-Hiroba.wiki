# Refreshing data

Hiroba does not show your arcade play the moment you make it. The site holds a copy, and that copy
is refreshed when **you ask for it** — the ↻ icon in the top-right corner of my-page and the score
pages. Everything else on this wiki reads whatever that last refresh produced.

This page is why "sync" in this project means two different things, and why they must not be
confused: *refreshing Hiroba's copy from the arcade*, and *fetching Hiroba's copy into our cache*.

## The two refresh endpoints

*Read from `js/corner/update.js`, which is saved under `reference/site-js/`. Every structural claim
in this section is re-checkable there. Which anchor each page actually binds is separately confirmed
against the captured pages.*

`update.js` ships **three** jQuery plugins. All three are identical apart from the URL and the
timeout: a browser `confirm("更新しますか？")`, then `$.ajax` with `type: "POST"`, **`async: false`**,
`cache: false`, `dataType: "json"`, and a body of exactly `{_tckt}`. A refresh is therefore always a
deliberate user action, and it blocks the page while it runs.

| Plugin | POSTs | Body | Timeout | Bound where |
|---|---|---|---|---|
| `UpdateScore` | `ajax/update_score.php` | `_tckt` | 10 s | `a[id="UserUpdate"]` on my-page, the costume page, the two favourite editors and every reward catalogue; `a[id="ScoreUpdate"]` on the score list and score detail pages — **27** bindings across the captures of this account (13 `UserUpdate` + 14 `ScoreUpdate`, one per page over 27 pages; *recounted 2026-08-09*, it said 23 before the corpus grew) |
| `UpdatePlayer` | `ajax/update_player.php` — **does not exist** (executed: Apache 404) | `_tckt` | 3 s | nowhere — no capture calls it |
| `UpdateBattle` | `ajax/update_score.php` — the same endpoint | `_tckt` | 3 s | `a[id="BattleUpdate"]` on `compe_top.php` — **confirmed in the capture**, which both renders the anchor and binds `$( '#renew' ).find( 'a[id="BattleUpdate"]' ).UpdateBattle();` |

**There is only one refresh.** *Executed 2026-08-09* — a POST of `_tckt=<32 chars>` to
`ajax/update_player.php`, with the `X-Requested-With` header the site always sends:

```
404   text/html; charset=iso-8859-1   220 bytes
<h1>Not Found</h1><p>The requested URL /ajax/update_player.php was not found on this server.</p>
```

So `UpdatePlayer` is dead code that ships but has nothing behind it. This used to rest on a single
live-session observation with no response body kept; that hedge is gone — the request was made and
the response recorded. The supporting half was always solid: `UpdatePlayer(` does not occur in any of
the 140 captured pages. Every ↻ on the site posts `update_score.php`: my-page's anchor is *named*
`UserUpdate` but is bound to `UpdateScore`, and the competition corner's `UpdateBattle` posts the
same endpoint with a shorter timeout. Do not build a "refresh profile" action on the dead one.

`_tckt` comes from `#content #_tckt` on the current page — the same CSRF token every write uses. Note
that the plugin reads it from the page, not from the anchor, so it takes whatever the page happens to
have and posts an empty string when the page has none.

### "No such endpoint" and "the site refused me" look different on the wire

Worth its own line, because nothing else in this wiki says it. Both of the refusals this project has
executed come back as `text/html`, and a client can tell them apart without guessing:

| | Status | Content type | Size | Body |
|---|---|---|---|---|
| **Apache 404** — the URL does not exist | 404 | `text/html; charset=iso-8859-1` | 220 B | `<h1>Not Found</h1>`, no Japanese, none of the site's chrome |
| **The site's error shell** — the URL exists and refused | **200** | `text/html; charset=utf-8` | 2296 B | `<h1>エラー</h1>` + a bare table, a Japanese message, no `#login_form` |

The second was produced by omitting `X-Requested-With` on a POST to `ajax/update_score.php`
([writing data](Writing-Data)); the first is `update_player.php` above. The distinction is useful:
*nothing there* means stop and correct the URL, *refused* means the URL is right and the request was
wrong. The charset alone separates them, and so does the size by an order of magnitude. Neither is
JSON, and only one of them has a failing status — which is why the rule everywhere here is **check
the content type, not the status code**.

### Not every page can refresh

The site renders a ↻ on several pages that carry no token at all. Of the captures:

| Page | `_tckt` in `#content` | ↻ present | Result |
|---|---|---|---|
| `mypage_top.php` | yes (3 on the page) | yes | works |
| `score_list.php?genre=1..8` | yes | yes | works |
| `mypage_kisekae.php` | yes | yes | works |
| `favorite_song_select.php`, `portal_favorite_song_select.php` | yes | yes | works |
| `score_detail.php` | **none** | yes | posts an empty token |
| `reward_kisekae.php`, `reward_song.php`, `reward_title.php` (both tabs), `reward_tone.php`, `reward_ura.php` | **none** | yes | posts an empty token |
| `compe_top.php` | **none** | yes (`BattleUpdate`) | posts an empty token |
| `reward_top.php` | none | no — and it does not load `update.js` | — |
| `index.php` | none | no — it loads no `js/corner/*` at all | — |
| the history pages | none | no — they load `update.js` but bind no anchor | — |

So it is **seven URLs**, not one: `score_detail.php`, the five reward catalogue scripts (six captured
pages, since `reward_title.php` has two tabs), and `compe_top.php`. All of them load `update.js`,
render the anchor, call the binding, and ship zero `_tckt`. The pattern is not a bug on one page; it
is what the site does on every page that has no action form of its own.

What that POST actually returns has never been observed — nothing on disk records a refresh posted
with an empty token. The reasonable expectation is `705` (below), and it is only an expectation.

If a client wants to refresh, it must take the token from a page that has one — `mypage_top.php` or
any score list — not from wherever the user happens to be.

One more shape worth knowing: a score list viewed **with `taiko_no` set to another player** still
loads `update.js` and still calls the binding, but as `$( '#renew' ).find( 'a[id=""]' ).UpdateScore()`
— with an empty id, and with no `#renew` element on the page for it to find. Nothing is rendered and
nothing is wired: the site does not offer you a refresh of someone else's data.

### The response

One *successful* refresh has been executed, posted from `score_list.php?genre=1` with that page's own
token and the `X-Requested-With` header:

```
POST ajax/update_score.php     body: _tckt=<32 chars>
200 application/json           {"result":0,"back_url":"https://donderhiroba.jp/score_list.php?genre=1"}
```

`back_url` is simply the page you were on, which saves the caller guessing which page to re-read.

The site branches on `result`. The middle column is the literal text `update.js` shows; the right
column is our reading of it, which is not the site's words:

| `result` | What `update.js` says | What we take it to mean |
|---|---|---|
| `0` | alert 更新しました。, then `location.href = data.back_url` | Refreshed. **The only value ever seen from the server** |
| `705` | alert 更新に失敗しました。再度画面の読み込みを行ってください。 — "reload the page" | Most likely a stale or missing `_tckt`. The site never says "token"; the diagnosis is ours, from the fact that `_tckt` is the whole body |
| `901` | alert 現在メンテナンス中です。しばらくお待ちください。 | Maintenance |
| anything else | alert 失敗しました。 | Generic failure |

Both `705` and `901` are **JS-only**: no server response carrying either has ever been captured, from
this endpoint or any other. Across every executed write on this wiki the only non-zero results ever
seen are **four numbers, at three endpoints, in five incidents** — `600` and `25` at the settings
endpoint, `1` at the title and rename endpoints, and `5` at `mode=titleparts`, the last added
2026-08-09 and missing from an earlier version of this tally
([Writing data](Writing-Data#result-codes-are-per-endpoint)):

| `result` | Endpoint | What produced it |
|---|---|---|
| `600` | `ajax/mypage_other.php` | the plain serialised settings form |
| `25` | `ajax/mypage_other.php` | a well-formed settings body with an illegal *combination* of two fields — 2026-08-09, the newest of the three; see [settings](Writing-Settings) for the pair and the sequence |
| `1` | `ajax/change_mydon_profile.php` | **twice, in two different modes**: a rename the server rejected on content (`mode=name`), and a title write that posted `setTitle` where `newTitle` belonged (`mode=title`) |

That last row is the one an earlier version of this page missed, and it is the one that matters most
for reading any of these tables: the same number `1`, at the same URL, meant two unrelated things
because the `mode` differed.

**`update.js`'s branch table is not the whole answer space, and this page used to write as if it
were.** It lists four `result` values, which presumes a JSON body and an HTTP 200. Both presumptions are now known to
fail at these endpoints: this very endpoint answers **200 with an HTML error page** when
`X-Requested-With` is missing, and its dead twin answers a **404 with HTML**. A client must decide
"is this JSON at all?" before it can reach the question "which `result` is it?" — so read the branch
table above as *what to do once you have JSON*, not as the set of things that can come back.

`705` is also not specific to refreshing. **Eight of the ten** saved site scripts handle a `705`;
only `score.js` and `logout.js` do not. `battle.js` gives `ajax/challenge_respond.php` the
byte-identical string (`更新に失敗しました。\n再度画面の読み込みを行ってください。`) but gives
`ajax/challenge_cancel.php` a differently-worded one
(`挑戦状取り下げに失敗しました。\n再度画面の読み込みを行ってください。`) and `ajax/compe_create.php`
none of its own — it just alerts `data.errmsg`. `friend.js` gives `ajax/friend_block_off.php` the same
wording **without the newline**, and gives the other three endpoints in that file — the two follow
endpoints **and `ajax/friend_block_on.php`** — no `705` branch at all: they fall into a generic
result-range arm that just alerts `data.errmsg` (`1 ≤ result ≤ 999` for the follows, `0 ≤ result ≤
999` for block-on, which is why block-on alerts even on success). So read `705` as the site's general
"your page is stale, re-GET it" code rather than as anything the refresh endpoint says about itself —
and do not expect every endpoint to name it.

## Why this matters here

- **A read without a refresh can be stale.** If a user played an hour ago and never pressed ↻, our
  fetch will faithfully cache yesterday's numbers. That is Hiroba's behaviour, not a bug in the
  parser.
- **A refresh brings play data, not settings.** The arcade does not edit your Hiroba settings —
  those flow the other way, as defaults the cabinet loads (see [settings](Writing-Settings)). What
  play does change is what you *own*: titles, costumes, songs and tones unlock through playing, and
  a refresh is when Hiroba notices.
- **Refresh is a write, not a read.** It costs Hiroba a call to the game server — the 10-second
  timeout is the site's own allowance for that — and it carries a `_tckt`. Treat it under the
  [write rules](Writing-Data) and the [fetch limits](Fetch-Safety): explicit user action, no blind
  retry, generous spacing. Never call it in a loop, never call it once per genre.
- **The sensible shape for a sync run** is: refresh once (if the user asked for fresh data) → wait
  for `result: 0` → then do the incremental read pass. Refreshing after each page would be both
  pointless and rude.
- `result: 705` is the signal to re-GET the page for a fresh `_tckt`, not to retry the same POST.

What is still unknown here: whether the site rate-limits repeated refreshes and what it returns when
it does; what an empty-token POST answers; what `705` and `901` look like on the wire; and whether
every ajax endpoint refuses a missing `X-Requested-With` the way this one does — one endpoint has
been tested. None of those is worth provoking. They are collected in
[To be verified](To-Be-Verified).
