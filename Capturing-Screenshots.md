# Capturing screenshots

Each reading page here carries a picture of the real Hiroba page with arrows on the exact fields a
parser reads. The text stands on its own; the picture removes the last bit of guesswork. This page
says what the images are, how the player's data is kept out of them, and how to redo one when
Hiroba's markup moves.

## The images

| File | Page | Arrows point at |
|---|---|---|
| `images/login-select.png` | `login_select.php` | one card row's taiko number |
| `images/profile.png` | `mypage_top.php` | title, nickname, region, dan label, taiko number, rank and crown counts |
| `images/costume.png` | `mypage_kisekae.php` | the My Don render, the colour tab, the five costume slots |
| `images/score-list.png` | `score_list.php?genre=1` | crown icon (state), song name, one level's detail link |
| `images/score-detail.png` | `score_detail.php` (a played chart) | crown, rank, high score, good count, combo, the 2× speed option icon |
| `images/history.png` | `history_recent_score.php` | difficulty icon, crown/rank, score, the option cells |
| `images/dan-detail.png` | `dan_detail.php?dan=9` | the 合格 plate, best total, condition vs achieved, the three songs |
| `images/rewards.png` | `reward_kisekae.php` | an owned row's `cos=<id>` and clear badge, a locked row's silhouette |
| `images/settings.png` | `mypage_other_setting.php` | country, achievement display, default speed, random, tone, folder defaults |
| `images/title-edit.png` | `mypage_title_edit.php` | the owned-titles `<select>`, the link to the parts composer |
| `images/title-parts.png` | `mypage_titleparts_edit_sp.php` | the three slots, the filters, the parts list |
| `images/favourites.png` | `favorite_song_select.php?init=1` | a filled slot, the picker button |

All captured from a live logged-in session on the same account as the fixtures.

## What is hidden, and how

The pages show a real player's data, so three things are rewritten in the page **before** the
screenshot is taken, each to a value of the same shape:

| Field | Shown as |
|---|---|
| Taiko number (12 digits) | `000000000000` |
| Card access code (`dddd-dddd-dddd-dddd-dddd`) | `0000-0000-0000-0000-0000` |
| Player nickname | `Donder` |

Same-shape placeholders rather than black boxes, so the field stays visible and the layout still
reads as the real page.

The access code deserves the emphasis: whoever has it can register that card, so it must never
reach a published image. The taiko number and the access code are matched **by shape, not by
value**, which is why a different card is covered too — the rules live in one file,
`redaction.mjs`, which every shoot script spreads into its annotation call, so a page that shows a
new sensitive field is fixed there once.

**The nickname is the exception, and it is the fragile one.** It is the only rule matched as a
literal string, because a nickname has no shape to match. So it holds only for the account the
toolkit is pointed at, and renaming that account — or shooting a second one — silently stops
covering it until `redaction.mjs` is edited. Check the nickname on every image before publishing;
do not assume the substitution counter caught it.

Titles, dan, song names, scores and counts are left as they are — they are play data, and the
pictures are about showing what the fields look like.

## Redoing one

The images come from a toolkit that drives a **separate, logged-in browser over the DevTools
protocol**: it navigates, injects an SVG overlay drawing the boxes, labels and arrows, applies the
substitutions above, and captures the full page. It lives beside this wiki rather than in the
repository, at `ai-context/tools/edge-capture/`, and has its own README.

*Rewritten 2026-08-09.* It was written against Edge on Windows and now runs **headless Chromium on
Linux**; the older description of a visible Edge window no longer matches anything.

Three things about the browser are load-bearing and none is obvious:

- **The User-Agent override is not what makes headless work.** This page used to say it was —
  "headless announces `HeadlessChrome/…` and Hiroba blocks that, so you must override it". That was
  inference from never having tried the default, and the toolkit's README records the experiment
  that refutes it: on 2026-08-09 a complete `…HeadlessChrome/151.0.0.0 Safari/537.36` string got the
  real page. What gets the 2,460-byte "recommended browsers" shell is a UA that is not a complete
  browser string — no UA header at all, `curl/…`, `Bun/…`, and a bare `Mozilla/5.0` all did
  ([authentication](Authentication-and-Accounts) has the measured table). So keep the override —
  it is harmless and makes the UA an ordinary desktop Chrome — but do not treat it as the thing
  standing between you and a shell page.
- **The toolkit never launches the browser and never opens a tab.** It attaches to a
  `donderhiroba.jp` tab that is already open, and fails with `no donderhiroba page target` if there
  is none. So the browser is started first, with `--remote-debugging-port`, and the initial URL must
  be a Hiroba page.
- **Do not run the browser as root**, which forces `--no-sandbox`. A plain user keeps the sandbox.

The order, when Hiroba's markup moves and an arrow lands in the wrong place:

1. Start the browser with remote debugging on, pointed at a Hiroba page.
2. **`login.mjs`, then `select-card.mjs`** — a mandatory pair, reading credentials from a file
   outside this wiki. Leaving `login_select.php` without choosing a card drops the session back to
   `login.php`, so logging in is not finished until a card is picked
   ([authentication](Authentication-and-Accounts)).
3. `probe.mjs` to confirm the session is live and the markers still land where the shoot scripts
   expect them.
4. `inspect-page.mjs` on the page that moved, to find the element that now holds the field. Update
   that page's entry in `shoot-pages.mjs`'s `PAGES` table.
5. **`shoot-select.mjs` before `shoot-pages.mjs`.** It captures the card-select page and then
   submits the card form, which is what gets the session back inside the logged-in area.
   `shoot-pages.mjs` then takes the other eleven — one entry per image in its `PAGES` table — and
   accepts page names as arguments to redo just one. (Its own header comment and the toolkit README
   both still say "four", from when the table was shorter; the table is the count that is true.)
6. Check the result: every substitution in the table above must still be in effect, and no new
   personal field may have appeared on screen. `shoot-pages.mjs` prints a `replaced:` count and a
   `MISSING:` list per page — a `MISSING` means a selector no longer matches, and a `replaced` count
   of zero on a page that shows identity means the redaction did not fire.
7. Commit the image in `ai-context/wiki/`, which is a git checkout of its own. The
   `![...](images/...)` reference on the page then renders it.

`WIKI_IMAGES` overrides where the images land; by default the scripts resolve it from their own
location. `CDP_PORT` overrides the debugging port.

## Style

- One page per image; don't cram several pages into one screenshot.
- Arrows point **at the field**; the label says **what it maps to** (e.g. `crown -> crownStatus`).
- Use the field names from the wiki page and the models, so picture and text agree.
- Long pages (the score list runs the whole genre) are clipped to the top; a few rows are enough.
