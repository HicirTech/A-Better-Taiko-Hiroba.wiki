# Authentication and accounts

How a user logs in, what the session actually is, and why one login can hold several accounts.
This is the part a WebView-based login depends on, so it is worth getting exactly right.

## The login flow

```
donderhiroba.jp (logged out)
      │  click ログイン
      ▼
login.php  ──submit ログイン form──▶  Bandai Namco ID OAuth
                                       (bandainamcoid.com / account-api.bandainamcoid.com)
      │  email + password
      ▼
login_select.php   ← the card-select page (family group)
      │  POST login_select.php  (fields: id_pos, mode)
      ▼
index.php  (logged-in home)  ──▶  every feature page
```

Endpoints seen in the flow: `login.php`, `login_select.php`, `login_process.php`, and the Bandai
Namco ID hosts above (fields `login_id` / `password`, app id `nbgi_taiko`).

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

Never log or persist `_token_v2` in plaintext. It goes through `SecureCredentials`; the database
stores only a reference and an expiry.

### The site sniffs the User-Agent

Verified 2026-07-26 with session-less fetches. **Nothing is public**: with a normal browser
User-Agent and no cookie, `user_profile.php` and `user_search.php` both redirect to `login.php` —
the whole site sits behind the session, and the login form makes the logged-out answer detectable.

With a non-browser User-Agent (a bare `fetch`), the same request instead gets **HTTP 200 and a
small "recommended browsers" shell** (~2.4–3 KB observed) — no data, and **no login form either**,
so it defeats both a status check and login-page detection while looking like content. Any client must therefore send
a real browser User-Agent on every request; the shell page is what it looks like when one forgets.

## One login, several accounts

The mental model that the schema follows:

```
BnidSession (one Bandai Namco ID)  1 ────< many  Account (one card = one taiko number)
```

- A single Bandai Namco ID can link **up to 3 Taiko cards** (Bandai Namco's "family group").
- The verified account had **1 card**: one nickname, one 12-digit taiko number, region **Hong Kong**
  (a country/region, not a Japanese prefecture — the JP server accepts overseas accounts).
- So `session(BNID) : account(taiko_no)` is **one-to-many**. Switching the active account within the
  same BNID may skip a full re-login and go through the card-select page instead.
- The unique identity of an account is its **taiko number** (`taiko_no`), not the login.

Field note: Hiroba's `prefecture` field is really a **country/region** selector (JP supports
overseas players), which is why the verified account reads "Hong Kong" rather than a Japanese
prefecture.

## Add a card

`card_add.php` — fields `accessCode` + `_tckt`. Adds another card under the current BNID.

## Screenshots

![Card select page](images/login-select.png)

*The card-select page. Taiko number, access code and nickname are replaced with placeholders of the
same shape — see [Capturing screenshots](Capturing-Screenshots).*

Open questions about this page are collected in [To be verified](To-Be-Verified).
