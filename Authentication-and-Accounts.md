# Authentication and accounts

How a user logs in, what the session actually is, and why one login can hold several accounts.
This is the part a WebView-based login depends on, so it is worth getting exactly right.

## The login flow

*Executed end to end on 2026-08-09, on a machine that had never logged in before. Every page below
was walked, not inferred — but the walk recorded pages, not every redirect between them: the
`www.bandainamcoid.com` hop was only seen on 2026-09-27 (see below).*

```
donderhiroba.jp (logged out)
      │  the page holds one button: a GET form to ./login_process.php with hidden mode=exec
      ▼
login.php
      │  GET login_process.php  →  redirects out
      ▼
www.bandainamcoid.com/v2/oauth2/auth?…          ← OAuth hop on a SECOND host; redirects on
      ▼
account.bandainamcoid.com/login.html?client_id=nbgi_taiko&…&prompt=login
      │  #mail + #pass, optional #retention-c ("keep me signed in"), submit #btn-idpw-login
      ▼
account.bandainamcoid.com/passkeyInfo.html      ← an interstitial, not an error
      │  #btn-next ("Later").  #btn-create would create a passkey — never do that for the user
      ▼
login_select.php   ← the card-select page (family group)
      │  POST login_select.php  (id_pos=<n>, mode=exec)
      ▼
index.php  (logged-in home)  ──▶  every feature page
```

Five things this diagram exists to stop you getting wrong:

- **`login.php` does not hold the credential form.** It holds one button, and the hop out is a
  **GET** to `login_process.php`. The button is an `<img onClick="…submit()">`, and card select's
  is an `<a onClick="…submit(); return false;">`. Both run: the site's CSP
  (`script-src 'self' 'nonce-…' …`) is sent as **`Content-Security-Policy-Report-Only`**, so
  Chromium logs every inline handler as a violation and reports it to `csp_report.php`, but blocks
  nothing. A console full of CSP violations on these pages is not the reason a button is dead.
  (Header read 2026-09-27; an earlier edit of this bullet, the same day, wrongly said the handler
  was blocked — it read the console line and not the header.)
- **The walk crosses two Bandai Namco ID hosts, not one.** `login_process.php` redirects to
  `www.bandainamcoid.com/v2/oauth2/auth` first, and only that redirects to the form on
  `account.bandainamcoid.com`. A client that allow-lists only the form's host stops dead at the
  first hop: in our desktop app the sign-in button appeared to do nothing. Allow the
  `bandainamcoid.com` domain on https instead. *Settled 2026-09-27 by a probe that clicked the
  button in a fresh Electron window and logged every navigation up to `login.html`, entering no
  credentials. The hops **after** the ID form have still not been logged hop by hop.* The 2026-08-09
  walk above recorded where each step landed, not every redirect in between.
- **The ID form's fields are `#mail` and `#pass`.** An earlier version of this page said
  `login_id` / `password`; nothing on disk supports those names.
- **The form's host is `account.bandainamcoid.com`.** `account-api.bandainamcoid.com`, also named
  earlier, appears in no capture and in no executed hop.
- **The return path has an interstitial.** A WebView login built without handling `passkeyInfo.html`
  stalls there looking like a hang. Decline it; creating a passkey is a change to the user's Bandai
  Namco account and is never ours to make.

No captcha and no device check appeared on this login. That is one login from one address; it is not
a promise that neither exists.

Endpoints in the flow: `login.php`, `login_process.php`, `login_select.php`, and the Bandai Namco ID
host above (app id `nbgi_taiko`).

How much of that survives offline, so the next reader knows what to trust:

- **Re-checkable on disk.** The logged-out body is captured, and it holds exactly one form:
  `<form id="login_form" method="get" action="./login_process.php">` with `<input type="hidden"
  name="mode" value="exec">`. The ID-form selectors and the interstitial are written into the capture
  toolkit — `tools/edge-capture/login.mjs` sets `#mail` and `#pass`, ticks `#retention-c`, clicks
  `#btn-idpw-login`, and handles `account.bandainamcoid.com/passkeyInfo.html` by clicking `#btn-next`;
  `select-card.mjs` finds the `login_select.php` form and reads `[name=id_pos]`.
- **Now captured, and it closes half of what used to be open here.** *Captured 2026-08-09* as
  `login-select.html` (this section previously said the page had never been saved as HTML — it has).
  The page carries **two** forms and nothing else that posts:

  ```html
  <form name="card_add" id="card_add" method="post" action="card_add.php" onSubmit="return check()">
    <input type="text" id="accessCode" name="accessCode" maxlength="20" …>
    <input type="hidden" id="_tckt" name="_tckt" value="…" />
  </form>

  <form name="selectUser" id="form_user1" method="post" action="login_select.php">
    <input type="hidden" name="id_pos" value="1">
    <input type="hidden" name="mode" value="exec">
  </form>
  ```

  So the card-select POST body is exactly **`id_pos` + `mode=exec`** — confirmed against markup
  rather than one live reading — and, worth noting because it cuts against this wiki's own pattern,
  **the card-select form carries no `_tckt`**. The only `_tckt` on the page belongs to the
  *card_add* form beside it. One card row is rendered per card (`li.contentBox.cardSelect`), and the
  submit is an `<a onClick=…submit()>`, not a `<button>`.

- **`#btn-create` is not on this page, and this section used to imply a capture of it would settle
  that.** It cannot: `#btn-create` and `#btn-next` are on `account.bandainamcoid.com/passkeyInfo.html`,
  the Bandai Namco ID interstitial two hops earlier — the string does not occur in
  `login-select.html` at all. Nothing on disk backs `#btn-create`, `#btn-next`, `#mail`, `#pass` or
  `#retention-c`; all five are live readings of pages on a **different host** that this project has
  never captured, and only a capture of `passkeyInfo.html` and the ID login page would settle them.
  Carried on [to be verified](To-Be-Verified) in that narrower form.

## The session cookie

- **`_token_v2`** is the one session cookie. `_ga` and the OneTrust cookies are not session state.
- After a WebView login sets `_token_v2`, hand that cookie to the native/CLI HTTP client and it can
  fetch every page. The client is not same-origin bound; a browser Web build is, which is the whole
  reason Web can only inject into a Hiroba page rather than fetch freely.

As observed on a live session:

| Attribute | Value |
|---|---|
| Length | 26 characters |
| Domain / path | `.donderhiroba.jp` / `/` |
| Expiry | **30 days** from login |
| `HttpOnly` | **false** — page JavaScript can read it |
| `Secure` | false |
| `SameSite` | not set |

Two consequences. **The cookie is readable from the page**, so a bookmarklet or extension can hand a
session to a native app without scraping browser storage — that is what makes the Web path viable at
all. And **the cookie's 30 days is not the session's lifetime**: a session established one evening
was already bounced to `login.php` the next afternoon, well inside the cookie's window.

What actually ends a session is unknown, and it is Namco's business — they may have their own
disconnect handling. So the client's posture should be conservative rather than clever: treat a
login-page response as the authority, expect to be logged out at any time, keep the re-login path
cheap, and consider touching a light page occasionally to keep a session warm rather than assuming
one survives.

There is also a way to end a session early by accident: **opening `login_select.php` and leaving
without picking a card** drops the card session, and the next page redirects to `login.php`. If you
navigate there to read the card list, submit the form afterwards.

Never log or persist `_token_v2` in plaintext. The intended handling is a `SecureCredentials` holder
with the database storing only a reference and an expiry — **written as a decision, not a
description: no such type exists in `packages/` yet**, and neither does anything else in this
section's model ([data model](Data-Model#named-but-not-shaped) carries the whole login and card
layer as deferred). Read it as the rule the first implementation has to satisfy.

**One recorded exception to the "persist" half** — *a project decision of 2026-09-27, not a fact
about the site.* The first GUI slice's Android build leaves `_token_v2` in plaintext in the app's
WebView cookie store, which is app-private and excluded from backup, from sign-in until sign-out or
the next launch. The reason is the stack, not Hiroba: that build is pure TypeScript, the session stays
in the WebView's cookie store and is attached natively, and TypeScript there can never read the value
— so it cannot move it anywhere safer either. The app clears the store at every launch, at sign-in
start, on cancel, on sign-out and when it finds the session gone. The desktop build keeps the cookie
in memory only and persists nothing. The "never log" half has no exception. Whether Android ever
stores a session properly is open: it would take a third-party native cookie reader, or Android stays
sign-in-per-launch.

### The site sniffs the User-Agent

Verified 2026-07-26 with session-less fetches. **No HTML page is public** — *this is about pages;
the site's images are a different answer, and a later measurement found a whole class of them public
and byte-identical without a cookie* ([page map](Page-Map#generated-images)). With a normal browser
User-Agent and no cookie, `user_profile.php` and `user_search.php` both redirect to `login.php` —
the whole site sits behind the session, and the login form makes the logged-out answer detectable.

**Score pages are behind it too, including another player's.** *Executed 2026-08-09*, cookie-less
with a full Chrome User-Agent: `score_detail.php?song_no=1178&level=4&genre=1` answers **200 with a
final URL of `https://donderhiroba.jp/login.php`**, an 8,036-byte body carrying `#login_form`
(`score-detail-loggedout-1178-lvl4.html`), and **the same request with
`taiko_no=<a public player>&other=1` returns exactly the same thing**. So:

- **There is no anonymously readable score page on Hiroba.** A public profile is public *to a
  logged-in reader*, not to the world — worth knowing before designing anything that reads other
  players.
- The logged-out answer is a **redirect to the login page**, not the error shell and not a 404. So
  detecting the dead session on `#login_form` is right here as well as on `mypage_top.php`, and the
  body matches the existing `logged-out.html` capture line for line once the `?dt=` deploy stamp is
  discounted.
- The full browser UA is what got a real login page (8,036 bytes) rather than the 2,460-byte
  "recommended browsers" shell below — the two failure modes are distinguishable, and only if you
  send a proper UA.

*Does not settle:* one chart, one UA, one date, and `rank_detail.php` was not tried logged out.

With a non-browser User-Agent (a bare `fetch`), the same request instead gets **HTTP 200 and a
small "recommended browsers" shell** (2,460 bytes) — no data, and **no login form either**, so it
defeats both a status check and login-page detection while looking like content. Any client must
therefore send a real browser User-Agent on every request; the shell page is what it looks like when
one forgets.

**What the check actually tests, measured 2026-08-09** with a valid session cookie against
`mypage_top.php`, one request per row:

| User-Agent sent | Answer |
|---|---|
| none | the 2,460-byte shell |
| `curl/8.5.0` | the shell |
| `Bun/1.3.14` | the shell |
| `Mozilla/5.0` | the shell |
| `…AppleWebKit/537.36 (KHTML, like Gecko) **HeadlessChrome**/151.0.0.0 Safari/537.36` | **the real page**, 20,358 bytes |
| `…AppleWebKit/537.36 (KHTML, like Gecko) Chrome/151.0.0.0 Safari/537.36` | the real page |

So the rule is **"the UA must look like a complete browser string"**, not "the UA must not look
automated". A bare `Mozilla/5.0` is not enough; the full WebKit/Chrome/Safari shape is. And
**headless is not what trips it** — the real headless Chromium UA passes. An earlier note added to
this project on 2026-08-09 claimed the headless marker was blocked and that overriding it was
mandatory; that was inference from never having tried the default, and the experiment above refutes
it. Overriding the UA remains harmless and is what the capture toolkit does.

### The cookie works outside a browser — now executed

The design's central premise — log in through a WebView, hand `_token_v2` to a plain HTTP client,
fetch everything — had never been run. It was, on 2026-08-09: a bare `fetch` carrying only
`Cookie: _token_v2=…` and a browser UA returned the full logged-in `mypage_top.php`, byte-length
identical to what the browser gets, with `#mydon_area` present and no login form. The same request
without the cookie returned the login page. **No browser is needed for reads once the cookie is in
hand.**

## One login, several accounts

The mental model a schema will have to follow — **it is not one that exists.** Nothing in
`packages/` holds a session, a card list or an access code today; the model starts at `Player`,
keyed by taiko number and holding nothing else ([data model](Data-Model#named-but-not-shaped)).

```
BnidSession (one Bandai Namco ID)  1 ────< many  Account (one card = one taiko number)
```

- A single Bandai Namco ID can link **up to 3 Taiko cards** (Bandai Namco's "family group"). The
  card-select page states it itself — 「カードは最大３枚まで登録できます。」, full-width ３, legible in
  the screenshot below — which is where this comes from; it is the site's claim, not a measurement.
- The verified account had **1 card**: one nickname, one 12-digit taiko number, region **Hong Kong**
  (a country/region, not a Japanese prefecture — the JP server accepts overseas accounts).
- So `session(BNID) : account(taiko_no)` is **one-to-many**. Switching the active account within the
  same BNID may skip a full re-login and go through the card-select page instead.
- The unique identity of an account is its **taiko number** (`taiko_no`), not the login.

Field note: Hiroba's `prefecture` field is really a **country/region** selector (JP supports
overseas players), which is why the verified account reads "Hong Kong" rather than a Japanese
prefecture.

## Add a card

`card_add.php` — fields `accessCode` + `_tckt`. Adds another card under the current BNID. **The form
is *captured*** (2026-08-09, in `login-select.html`, which hosts it): those two fields and no others,
`maxlength="20"` on the access code with an inline `check()` that refuses anything but exactly 20
characters, and the site's own example `01234567890123456789` — so the input wants **20 characters
with no separators**, while the card row above it *displays* the code in five hyphenated groups
(`dddd-dddd-dddd-dddd-dddd`). A client must not feed the displayed form back in.

What is still *live reading, no capture* is the **flow**: the page was opened once, and opened
directly it lands on `card_complete.php?result=10001` — `card_complete.php` occurs in no capture and
in no site script, so that half has nothing on disk behind it. It is the one write target in this
wiki that is not an `ajax/*.php` endpoint — it posts to itself — and it is **out of scope** for this
project
([to be verified](To-Be-Verified)); users add cards on Hiroba itself.

## Screenshots

![Card select page](images/login-select.png)

*The card-select page. Taiko number, access code and nickname are replaced with placeholders of the
same shape — see [Capturing screenshots](Capturing-Screenshots).*

Open questions about this page are collected in [To be verified](To-Be-Verified).
