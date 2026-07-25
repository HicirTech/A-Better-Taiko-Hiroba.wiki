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

Both are also **written by the arcade**. A ↻ [refresh](Refreshing-Data) changed 大好きな曲 from
未設定 to a song the player had set at the arcade, with no web write involved — so neither list is
ours alone, and a write can be overwritten by the player's next session.

Both follow the [write pattern](Writing-Data), and both were read from `js/corner/mydon.js`.

## 大好きな曲 — `ajax/mypage_song.php`

| Field | Value |
|---|---|
| `song_no` | the song id |
| `bsf` | a flag the picker supplies — its links carry `bsf=0` |
| `_tckt` | CSRF token |

The picker is the same one the folder uses: the 設定する button retargets the `favorite_song` form at
`form_data.php` with `list_type=song`, which lands on `select_song.php`, whose song links point back
as `mypage_top.php?song_no=<id>&session_flg=1&bsf=0`.

**But that GET does not appear to stage anything.** Following it — for an unplayed song, for a
played one, with `bsf=0` and with `bsf=1`, and immediately after walking in through the picker —
leaves the displayed 大好きな曲 unchanged and the form's `song_no` still holding the *saved* song.
There is no `#bsf` element on the page either, so the handler that reads `#song_no` and `#bsf`
belongs to a page state we have not reached.

This write has **not** been executed and its trigger is unresolved; see
[To be verified](To-Be-Verified). Do not implement it from the field list above — the folder taught
us what that costs.

## お気に入りの曲 — `ajax/myfavorite_song.php`

This is **two steps, not one**: every slot is first *staged* on the server, and only then saved.
Skipping the staging is the whole trap here.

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

**`favorite_song_select.php` never shows the saved folder.** It is a *choose a new set* form: it
opens with 30 empty slots no matter what the folder contains. Reading it back after a save shows
`未設定` even when the save worked. **The saved folder is on `mypage_top.php`, under
お気に入りの曲** — that is the only correct read-back target.

Both of these were learned the hard way: the first (unstaged) save looked like a failure, the second
(staged) one looked like a failure too, and had in fact replaced a nine-song folder with one song.
Restoring it meant staging all nine again and saving.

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
