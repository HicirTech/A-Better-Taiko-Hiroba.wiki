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

Both follow the [write pattern](Writing-Data), and both were read from `js/corner/mydon.js`.

## 大好きな曲 — `ajax/mypage_song.php`

| Field | Value |
|---|---|
| `song_no` | the song id |
| `bsf` | a flag carried by the form (`#bsf`) |
| `_tckt` | CSRF token |

Set from the 設定する button on my page. When unset the page shows 未設定.

`bsf` is not understood yet; carry through whatever the form provided rather than inventing a value.

## お気に入りの曲 — `ajax/myfavorite_song.php`

Edit page: `favorite_song_select.php` — 30 numbered slots, each 未設定 or a song, with a
曲を選ぶドン！ picker.

| Field | Value |
|---|---|
| `song_no_1` … `song_no_30` | one song id per slot; empty means the slot is unused |
| `_tckt` | CSRF token |

**All 30 slots are posted every time.** That makes this a full-list replace, not an append: read the
current 30 values, change the one slot you mean to, and post the whole set back. Losing the other 29
is the obvious failure mode here.

### It reports success without saving

A captured write set `song_no_1=1178` with the other 29 slots empty — byte-for-byte the field set
the page's own handler builds, with the page's own `_tckt`. The response was:

```json
{"result":0,"errmsg":"更新しました。"}
```

and the folder was **still empty** on read-back: all 30 slots `未設定`. Nothing was saved and nothing
was broken; the account came out unchanged.

So the documented field set is not sufficient on its own. The likely missing piece is state the
site's picker establishes first — the edit page carries a `favorite_param` input beside every slot,
and slots are normally filled by navigating through `曲を選ぶドン！` rather than by setting the
hidden value directly. Until that is understood, treat this endpoint as **not implementable**, and
never trust its `result: 0`.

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
