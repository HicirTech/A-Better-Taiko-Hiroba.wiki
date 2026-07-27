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
| 解除 | `.songDeleteButton` | navigates to `portal_favorite_song_select.php?song_del=1`, which **stages** an empty selection — see below, it does not clear anything by itself |
| 設定 | `.songChangeButton` | `favoriteSongComp()` → POST `ajax/mypage_song.php` with the three fields above |

Same two-step shape as the folder: pick in `select_song.php`, which links back with
`session_flg=1`, then save from this page. Staging **against `mypage_top.php` does nothing** — that
was a wrong door, and it is why this looked unresolvable for a while.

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

| `result` | Meaning |
|---|---|
| `0` | 設定を更新しました |
| `1` | この曲はまだ開放されていないため、設定できません — the song is not unlocked |
| `2` | 楽曲が公開されていません — the song is not published |
| `705` | Stale page |
| `901` | Maintenance |

A successful save answers `{"result":0}` and nothing else — no `errmsg`, unlike the folder's
`{"result":0,"errmsg":"更新しました。"}`. Two endpoints, two response shapes; do not write one
parser for both.

### Clearing it is two steps as well

`song_del=1` reads like a one-step clear and is not. The GET **stages** an empty selection: the edit
page comes back showing 未設定, with `#song_no` **and `#bsf`** both empty. Nothing has been saved.
Leave the page without pressing 設定 and the staging is simply dropped — my page still shows the old
song, and so does the edit page the next time it loads. An earlier note here called this GET the
clear; it is the same two-step shape as everything else on this page.

The clear is the ordinary save with an empty body:

```
GET  portal_favorite_song_select.php?song_del=1               ← stage the empty selection
POST ajax/mypage_song.php   body: song_no=&bsf=&_tckt=<32>    ← save
```

`bsf` goes out empty because the staged page no longer carries a value for it — nothing computes it
here either. The response is the usual `{"result":0}`, and my page then renders 未設定.

Executed 2026-07-27: the favourite was cleared and set back to song 1383, reading my page back after
each step. The clear left the お気に入り folder untouched, so this endpoint does not reach past its
own field.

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

**`session_flg=1` is the staging.** That GET tells the server "slot N holds this song" and re-renders
the page with the slot filled. Staging accumulates: nine such GETs leave all nine slots showing.
A client can drive this directly — it is an ordinary GET — but it must do it once per slot before
saving.

### Step 2 — save

| Field | Value |
|---|---|
| `song_no_1` … `song_no_30` | one song id per slot; empty means the slot is unused |
| `_tckt` | CSRF token |

Response: `{"result":0,"errmsg":"更新しました。"}`.

**All 30 slots are posted every time, and the save replaces the whole folder.** A save carrying one
song leaves the folder holding exactly that one song; the rest are gone. Read the current folder,
stage the full intended set, then save.

### Two ways this misleads you

**A save with nothing staged returns success and does nothing.** Posting `song_no_1=1178` — the
exact field set the page's own handler builds, with the page's own `_tckt` — answered
`{"result":0,"errmsg":"更新しました。"}` and changed nothing, because no `session_flg=1` GET had
staged that slot. `result: 0` means "request accepted", not "your value was written".

**`favorite_song_select.php` without `init=1` never shows the saved folder** — see step 0. Read it
back there and a successful save looks identical to a failed one.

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

Open questions about this page are collected in [To be verified](To-Be-Verified).

## Screenshot

![Favourite folder editor](images/favourites.png)

*`favorite_song_select.php?init=1` — the saved folder, with each slot's `song_no` in a hidden input.
Without `init=1` this page opens empty.*
