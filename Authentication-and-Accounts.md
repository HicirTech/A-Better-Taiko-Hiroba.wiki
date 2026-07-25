# Authentication and accounts

How a user logs in, what the session actually is, and why one login can hold several accounts.
This is the part a WebView-based login depends on, so it is worth getting exactly right.

## The login flow (Verified 2026-07-24)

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

## The session cookie (Verified)

- **`_token_v2`** is the one session cookie. `_ga` and the OneTrust cookies are not session state.
- After a WebView login sets `_token_v2`, hand that cookie to the native/CLI HTTP client and it can
  fetch every page. The client is not same-origin bound; a browser Web build is, which is the whole
  reason Web can only inject into a Hiroba page rather than fetch freely.
- **To confirm:** cookie expiry / lifetime, and whether the site ever forces a re-login mid-session.

Never log or persist `_token_v2` in plaintext. It goes through `SecureCredentials`; the database
stores only a reference and an expiry.

## One login, several accounts (Verified)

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

## Add a card (Verified endpoint)

`card_add.php` — fields `accessCode` + `_tckt`. Adds another card under the current BNID.

## Screenshots

![Card select page](images/login-select.png)

*The card-select page. Taiko number, access code and nickname are replaced with placeholders of the
same shape — see [Capturing screenshots](Capturing-Screenshots).*
