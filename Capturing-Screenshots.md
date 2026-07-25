# Capturing screenshots

Each reading page here carries a picture of the real Hiroba page with arrows on the exact fields a
parser reads. The text stands on its own; the picture removes the last bit of guesswork. This page
says what the images are, how the player's data is kept out of them, and how to redo one when
Hiroba's markup moves.

## The images

| File | Page | Arrows point at |
|---|---|---|
| `images/login-select.png` | `login_select.php` | one card row: name, taiko number, access code |
| `images/score-list.png` | `score_list.php?genre=1` | crown icon (state), song name, one level's detail link |
| `images/score-detail.png` | `score_detail.php` (a played chart) | crown, rank, high score, good count, combo, the 2× speed option icon |
| `images/profile.png` | `mypage_top.php` | title, nickname, region, dan label, taiko number, rank and crown counts |
| `images/costume.png` | `mypage_kisekae.php` | the My Don render, the colour tab, the five costume slots |

They were captured on 2026-07-25 from a live logged-in session, the same account as the fixtures.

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
value**, which is why a different card is covered too.

Titles, dan, song names, scores and counts are left as they are — they are play data, and the
pictures are about showing what the fields look like.

## Redoing one

The images are produced by a script that drives a separate, logged-in Edge window over the DevTools
protocol: it navigates, injects an SVG overlay that draws the boxes, labels and arrows and applies
the substitutions above, then captures the full page. The script lives in the maintainer's
workspace, not in this repo.

When Hiroba's markup changes and an arrow lands in the wrong place:

1. Dump the page's structure and find the element that now holds the field.
2. Update that page's target selector and re-run the capture.
3. Check the result: the substitutions above must all still be in effect, and no new personal field
   may have appeared on screen.
4. Commit the image to the wiki. The `![...](images/...)` reference on the page renders it.

## Style

- One page per image; don't cram several pages into one screenshot.
- Arrows point **at the field**; the label says **what it maps to** (e.g. `crown -> crownStatus`).
- Use the field names from the wiki page and the models, so picture and text agree.
- Long pages (the score list runs the whole genre) are clipped to the top; a few rows are enough.
