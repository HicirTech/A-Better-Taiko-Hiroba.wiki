# Writing: favourite songs

Hiroba has **two** different favourite mechanisms, on the same my-page, with confusingly similar
names. They are separate features with separate endpoints, and mixing them up will set the wrong
thing.

| | 大好きな曲 | お気に入りの曲 |
|---|---|---|
| What it is | One song, shown on your profile | A 30-slot folder, selectable in the game |
| Capacity | 1 | 30 |
| Shown on | [my page](Reading-Profile-and-MyDon) header block | my page list, and the arcade's お気に入り folder |
| POST | `ajax/mypage_song.php` | `ajax/myfavorite_song.php` |
| Steps | one | **two: stage each slot, then save** |

Both follow the [write pattern](Writing-Data), and both were read from `js/corner/mydon.js`.

One trap before anything else: **three captured pages ship a form with the same `name`.** *Captured* —
`portal_favorite_song_select.php`, `favorite_song_select.php` **and `mypage_top.php` itself** all ship
`<form name="favorite_song" method="GET" action="mypage_top.php">`, byte for byte, and both handlers
find their fields with `$(this).parents('form[name="favorite_song"]')`. So the form name tells you
nothing about which feature you are on, and neither does the form's `action`, which on all three is
the picker's navigation rather than the save.

Tell them apart by URL. `#bsf` is a secondary tell but not a sufficient one: *captured*, `id="bsf"`
occurs in exactly one page of the 140 (`favorite-song-edit.html`, the 大好きな曲 editor — *recounted 2026-08-09*), so its **presence** does
identify the 大好きな曲 editor — but its **absence** does not distinguish the folder editor from my
page, since neither has it.

## 大好きな曲 — `ajax/mypage_song.php`

**Edit page: `portal_favorite_song_select.php`** — 「大好きな曲」の設定. Not `mypage_top.php`; the
my-page block only links here. This page holds the form the write reads from, including the `#bsf`
element that exists nowhere else.

| Field | Value |
|---|---|
| `song_no` | the song id |
| `bsf` | a flag carried by the page and the picker links; `0` on the verified account |
| `_tckt` | CSRF token |

Three controls, all bound in the page's inline script:

| Control | Class | What it does |
|---|---|---|
| 曲を選びなおすドン！ | `.songSelectButton` | retargets the form at `form_data.php` with `list_type=song` → `select_song.php` |
| 解除 | `.songDeleteButton` | navigates to `portal_favorite_song_select.php?song_del=1`, which **stages** an empty selection — see below, it does not clear anything by itself. My page's own 解除 button uses a second host, `mypage_top.php?song_del=1` (*captured* in each page's inline script). Neither URL has been fetched as a bare GET by this project's tooling; a client needs neither |
| 設定 | `.songChangeButton` | `favoriteSongComp()` → POST `ajax/mypage_song.php` with the three fields above |

**This one is a single step, unlike the folder.** The page's own controls walk you through
`select_song.php` and link back with `session_flg=1`, so the flow *looks* like the folder's
stage-then-save shape — but the staging is the picker's convenience, not the endpoint's
requirement. Executed 2026-08-09: sitting on the edit page with `1383` staged, a bare POST carrying
`song_no=1370` wrote **1370**. The body decides; the server-side staged value was ignored. No
`session_flg=1` GET was made at any point.

Staging **against `mypage_top.php` does nothing** — that was a wrong door, and it is why this
looked unresolvable for a while.

### The whole flow, as recorded from a real save

```
GET  form_data.php?from=/portal_favorite_song_select.php&list_type=song&_tckt=…&song_no=1383&bsf=0
GET  select_song.php                       → the browser
GET  select_song.php?genre=6               → pick a genre
GET  portal_favorite_song_select.php?song_no=1346&session_flg=1&bsf=0     ← stage
POST ajax/mypage_song.php   body: song_no=1346&bsf=0&_tckt=<32>           ← save
GET  mypage_top.php                        → where the handler sends you on success
```

`bsf` travels unchanged from the form through the picker link into the body; nothing computes it.

*Site JS, `favoriteSongComp` in `mydon.js`* — these are the branches the site's own handler takes.
**Only `0` has ever been seen come back** (three times); the other four are branch labels, not
observed responses.

| `result` | Meaning |
|---|---|
| `0` | 設定を更新しました (**observed**) |
| `1` | この曲はまだ開放されていないため、設定できません — the song is not unlocked |
| `2` | 楽曲が公開されていません — the song is not published |
| `705` | Stale page |
| `901` | Maintenance |

Anything else falls through to 更新に失敗しました。

A successful save answers `{"result":0}` and nothing else — no `errmsg`, unlike the folder's
`{"result":0,"errmsg":"更新しました。"}`. Two endpoints, two response shapes; do not write one
parser for both.

### Clearing it is the same single step

The clear is the ordinary save with an empty body:

```
POST ajax/mypage_song.php   body: song_no=&bsf=&_tckt=<32>
```

The response is the usual `{"result":0}`, and my page then renders 未設定, with `#song_no` and
`#bsf` both empty on the edit page. Executed 2026-08-09 with no preceding GET of any kind.

`song_del=1` is the button's route to the same place: the GET **stages** an empty selection and
re-renders the edit page showing 未設定 without saving anything. Leave without pressing 設定 and the
staging is dropped. It is the picker's way of emptying the form; a client that posts the empty body
directly does not need it. *Live-session, no artifact kept* — the walk pressed the page's own 解除
button; the URL itself has never been fetched bare, and the two things the observation rests on
(that the re-render shows 未設定, and that navigating away discards it) have no capture behind them.

Executed 2026-07-27 and again 2026-08-09: the favourite was set to another song, cleared, and set
back to song 1383, reading my page back after each step and ending byte-identical to the snapshot.
Every step left the お気に入り folder untouched — all 18 slots, in order — so this endpoint does not
reach past its own field.

**`result: 0` meant written here, all three times.** That is worth saying because the opposite is
true of the folder endpoint below, and the two are easy to conflate. Read back anyway — the posture
costs one GET and is what caught the folder's behaviour — but do not carry "this endpoint lies"
across from one to the other.

## お気に入りの曲 — `ajax/myfavorite_song.php`

This is **two steps, not one**: every slot is first *staged* on the server, and only then saved.
Skipping the staging is the whole trap here.

### Step 0 — load the current folder

**`favorite_song_select.php?init=1`** opens the editor with the saved folder in it: each slot's
`song_no_<N>` holds the real song id and the label shows the title. That is the read-before-write,
and the read-back after.

**Without `init=1` the same page opens empty** — 30 slots, all `未設定` — because it is then a
"choose a new set" form rather than a view of what you have. Reading that version back after a save
shows nothing and looks exactly like a failed write. It is not; it is the wrong URL.

### Step 1 — stage each slot

`favorite_song_select.php` shows 30 numbered slots and a 曲を選ぶドン！ button per slot. The button
sets `list_type=song` and `favorite_param=song_no_<slot>`, retargets the form at `form_data.php`, and
submits it as a GET; that lands on `select_song.php`, the song browser. Every song there links back
as:

```
favorite_song_select.php?song_no_<slot>=<song id>&session_flg=1
```

*Live-session for that URL shape*: `select_song.php` occurs in no capture, so the link is recorded
from a walk, not from a saved page. The staging itself is *executed* — it is what the successful
folder save was preceded by.

The capture does show a **second shape**, on the same page, that the wiki did not have until now.
Each slot's per-slot 解除 button navigates to:

```
favorite_song_select.php?session_flg=1&song_no=<the id currently in that slot>
```

Note the bare **`song_no`**, with no slot index. `favorite-folder-edit.html` carries 30 of these, one
per `.songDeleteButton<N>` handler, 18 holding an id and 12 empty. Whether the server honours it as a
removal, and whether a bare `song_no` clears *every* slot holding that song, is **unexecuted** — do
not use it. Settle it by staging one removal on a folder where the same song sits in two slots,
saving, and reading back with `?init=1`.

**`session_flg=1` is the staging.** That GET tells the server "slot N holds this song" and re-renders
the page with the slot filled. Staging accumulates: nine such GETs leave all nine slots showing.
A client can drive this directly — it is an ordinary GET.

**Stage every slot you intend to keep, not only the ones you are changing.** The staged set starts
empty, not from the saved folder — which is why the bare page opens empty and `?init=1` exists — and
the one save that was executed with a single slot staged came back `{"result":0,"errmsg":"更新しました。"}`
and left the folder holding that one song. Whether the other 29 were dropped because they were
unstaged or because of what the body carried was never separated out, and nobody should find out the
hard way twice: read the current 30 with `?init=1`, stage all 30 of the values you want, then save.

### Step 2 — save

| Field | Value |
|---|---|
| `song_no_1` … `song_no_30` | one song id per slot; empty means the slot is unused |
| `_tckt` | CSRF token |

Response: `{"result":0,"errmsg":"更新しました。"}` — which is also, word for word, the response to a
save that wrote nothing. See below.

**All 30 slots are posted every time, and the save replaces the whole folder.** A save carrying one
song leaves the folder holding exactly that one song; the rest are gone. Read the current folder,
stage the full intended set, then save.

### Two ways this misleads you

**A save with nothing staged returns success and does nothing.** Posting `song_no_1=1178` — the
exact field set the page's own handler builds, with the page's own `_tckt` — answered
`{"result":0,"errmsg":"更新しました。"}` and changed nothing, because no `session_flg=1` GET had
staged that slot. `result: 0` means "request accepted", not "your value was written".

**`favorite_song_select.php` without `init=1` does not show the saved folder** — see step 0. Read it
back there and a successful save looks identical to a failed one. *Executed, on one account, on the
occasions below*; the capture on disk is the `?init=1` version, so "never" is the working assumption
rather than a range that has been tested.

Both of these were learned the hard way: the first (unstaged) save looked like a failure, the second
(staged) one looked like a failure too, and had in fact replaced a nine-song folder with one song.
Restoring it meant recovering the nine titles from a screenshot, resolving each back to a `song_no`
through the [song catalogue](Reading-Score-List), staging all nine, and saving — all of which
`?init=1` would have made unnecessary.

The my-page block is not a substitute: it lists the folder by **title only**, with no link, id or
data attribute. Titles alone cannot be posted back.

The edit page also carries a `favorite_param` input beside each slot and a GET form to
`mypage_top.php` (`from`, `list_type`) — that is the song picker's navigation, not the save.

## For this project

- These are the friendliest writes on Hiroba: no consequence for other players, easy to undo,
  trivially verifiable by re-reading my page.
- A good UI job: the site makes you pick 30 songs through a nested picker. A list with search,
  drag-to-order and a saved preset is a real improvement over the original — one of the clearest
  cases where this project's premise pays off.
- Store the previous 30 before writing, so an undo restores the whole folder.
- The daily 定期メンテナンス is **AM 5:00 – AM 7:00 JST** (*captured*, `other-faq.html`). Its itemised
  list of blocked operations names **お気に入り曲の設定** — which is the folder — and does **not**
  name 大好きな曲. This page's whole point is that those are two features with confusingly similar
  names, so "both are on the list" (which an earlier version of this page said) is an inference, not
  the FAQ's word. It is a safe inference to act on, because the same FAQ page separately says the
  site as a whole is unusable in the window. What either endpoint actually answers inside it has
  never been seen; do not schedule a sync into it.

Open questions about this page are collected in [To be verified](To-Be-Verified).

## Screenshot

![Favourite folder editor](images/favourites.png)

*`favorite_song_select.php?init=1` — the saved folder, with each slot's `song_no` in a hidden input.
Without `init=1` this page opens empty.*
