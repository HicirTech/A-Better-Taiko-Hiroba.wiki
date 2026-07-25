# Writing: title, title parts, and Donder name

Three writes share one endpoint — `ajax/change_mydon_profile.php` — and are told apart by `mode`.
Together they cover everything about how your card presents itself apart from the
[My Don costume](Reading-Profile-and-MyDon).

All three follow the [write pattern](Writing-Data): GET the page for `_tckt` and current values,
POST, read back.

## Pick a title — `mode=title`

Edit page: `mypage_title_edit.php`. Confirmed by an executed write.

| Field | Value |
|---|---|
| `mode` | `title` |
| `getStatus` | `1` |
| `newTitle` | the title id — an `<option>` value from the page's `<select id="newTitle">` |
| `_tckt` | CSRF token |

**The field is `newTitle`, not `setTitle`.** `setTitle` is a value on the confirm *button*
(`on` / `off`), read by the page's own handler; it is never posted. Posting `setTitle=<id>` instead
returns `result: 1` — "称号が選択されていません" — which reads like a validation failure but is
really the server not finding the field it wants.

Before the write, the page posts `mode` and `newTitle` to **`ajax/check_ip_title.php`**, which
answers `{"result": true|false}`: `true` means the chosen title cannot be combined with what is
currently equipped, and the site then warns that anything not newly chosen will be removed. Run the
same pre-check rather than skipping to the save.

The title-specific result codes, from the page's own handler:

| `result` | Meaning |
|---|---|
| `0` | 設定を更新しました |
| `3` | Saved, but the game-server sync failed |
| `1` | 称号が選択されていません — no title in the request |
| `5` | 選択した称号は獲得していません — you do not own it |
| `6` | Generic error, choose again |
| `705` | Stale page — re-GET for a fresh `_tckt` |

The `<select>` listed **229 options** on the verified account: `` (empty) = 称号を選択してください,
`-` = 称号をはずす (remove the title), then one option per owned title — `106` ドンだーデビュー！,
`3` 自慢のマイどんちゃん, and so on. The list is per account: it contains what **you** own, which is
why it doubles as the validation list. Cross-check against
[rewards](Reading-Rewards) when you need to know how a title was earned.

## Combine title parts — `mode=titleparts` on `mypage_titleparts_edit_sp.php`

称号パーツ設定 — a **custom title**, built rather than picked. The shape is fixed:

```
[ part ] [ connector ] [ part ]
```

Three slots, and the middle one is different in kind from the outer two:

| Slot | Input | Chosen from | Picked by |
|---|---|---|---|
| 1 | `#newTitle1` | `li.part_list` — the parts you own | `clicPart(n)` |
| 2 | `#newTitle2` | `li.connect_list` — 47 connectors: `(なし)`, `(スペース)`, `は`, … | `clicConnect(n)` |
| 3 | `#newTitle3` | `li.part_list` | `clicPart(n)` |

`0` means (なし) — an empty slot. On the verified account the three held `1380 / 3 / 1380`.

**The posted names are not the form's names.** The inputs are `name="newTitle10/11/12"` with
`id="newTitle1/2/3"`, and `titlepartsComp` reads them **by id** and posts them as:

| Field | Value |
|---|---|
| `newTitle1` / `newTitle2` / `newTitle3` | the three slot values |
| `mode` | `titleparts` |
| `_tckt` | CSRF token |

Nothing else — no `setTitle`, no `getStatus`. This is the second endpoint where the form's field
names and the posted field names differ; see [Writing data](Writing-Data).

### Browsing the parts

The part list is re-rendered by posting back to the edit page itself, not to an ajax endpoint:

```
POST mypage_titleparts_edit_sp.php   { kana_sort_vl: <1-50> }   // by reading:  あ, い, …, 英語, 数字, 記号
POST mypage_titleparts_edit_sp.php   { ex_sort_vl:   <1-19> }   // by source:   段位道場, collaborations, gacha sets
```

The reply is a full page; the script keeps `li.part_list` (or `li.connect_list`) and the fresh
`#_tckt` out of it. These are **search filters**, not part of what gets saved.

### Result codes

| `result` | Meaning |
|---|---|
| `0` | 設定を更新しました |
| `3` | Saved, but the game-server sync failed |
| `1` | 称号が選択されていません |
| `5` | 選択した称号パーツは獲得していません — you do not own that part |
| `6` | Generic error, choose again |
| `705` | Stale page |
| `900` / `901` | Maintenance |

Not executed by this project — the contract above is read from the page and
`js/corner/title_parts.js`.

Two things observed around a composed title being active:

- **The slots can hold a composition while an ordinary title is displayed.** The parts page read
  `1380 / 3 / 1380` at a moment when the profile showed an ordinary title.
- **`mode=title` replaces a composed title and clears the draft.** After setting an ordinary title
  id, the profile showed that title and the three slots read `(なし)(なし)(なし)`. The two are
  alternatives for one profile slot, not layers, and switching away discards the composition.

## Screenshots

![Title edit page](images/title-edit.png)

*`mypage_title_edit.php`. The `<select>` is the per-account list of owned titles; its option value is
the id posted as `newTitle`.*

![Title parts page](images/title-parts.png)

*`mypage_titleparts_edit_sp.php`. Part, connector, part — and the filters that re-render the list by
posting back to the page itself.*

## Rename — `mode=name`

There is no rename page: it is a dialog on [my page](Reading-Profile-and-MyDon), opened by the
ドンだーネーム変更 button. The form is in the page's `#dialog` element.

| Field | Value |
|---|---|
| `mode` | `name` |
| `oldName` | the current name, prefilled |
| `newName` | the new name — **`maxlength="10"`** |
| `_tckt` | CSRF token |

Hiroba's own warning next to the field is worth carrying into any UI we build: *do not enter
personal information such as your real name.*

Rename can be closed off temporarily — the page passes a `normal_maint` flag into the dialog
(`rename('#dialog', '<name>', <tckt>, '0')`), and `1` makes it refuse with
「今はドンだーネームは変更できないドン！」. Handle that as a state, not an error. On the verified
account it was `0`.

**Names are filtered, and the message is not reliable.** `newName=tim1` was rejected:

```json
{"result":1,"mode":"name","detail":{"value":"tim1","value_name":"tim1","_tckt":""},
 "err_reason":0,"err_message":"不適切用語は使用できません"}
```

`Timm` on the same account went through. Two things make 不適切用語 a poor thing to reason from:

- Players report the **same message appearing when they rename again too soon** after a previous
  change, so it is used for more than banned words. On this account, though, `Tim` → `Timm` → `Tim`
  back to back both succeeded, so whatever the interval is, it was not hit.
- The banned list is a blacklist nobody outside Namco can enumerate; the community keeps its own
  partial lists.

Bandai Namco's own notice adds that names using unusable characters or containing personal
information can be excluded from official recognition — a rule about content, not encoding.

So: pass `err_message` straight through to the user. Do not paraphrase it as "that word is banned",
because it might not be about the word at all.

**Renaming is blocked during maintenance.** Hiroba's daily window is 02:00–07:00 JST, and name and
title changes are unavailable then — which is what the page's `normal_maint` flag is for.

## The response

JSON, shared by `mode=name` and `mode=title`. A real captured response, setting title `791`:

```json
{"result":0,"mode":"title","detail":{"value":791,"value_name":"電脳神化 Ver.3.0","_tckt":""},
 "err_reason":0,"err_message":""}
```

and a successful rename:

```json
{"result":0,"mode":"name","detail":{"value":"Timm","value_name":"Timm",
 "_tckt":"TCKT_REDACTED"},"err_reason":0,"err_message":""}
```

`detail.value_name` is the display name of what was set — use it for the confirmation message
instead of re-deriving it. `err_reason` accompanies `err_message` on a rejection.

`detail._tckt` behaves **differently per mode**: a successful rename returns a fresh 32-character
token, a successful title change returns `""`. So it can be used to chain rename writes but must not
be assumed present — when it is empty, re-GET a page for a new token.

| `result` | Meaning |
|---|---|
| `0` | Saved |
| `3` | Saved in the database, but **the game server sync failed** — the site tells the user to set it again |
| `1` | Input rejected; `err_message` holds the reason |
| `2` | Database update failed |
| `705` | Stale page — reload for a fresh `_tckt` |
| `900` / `901` | Maintenance |

`result: 3` is the one to respect: a naive client would call it success. `detail._tckt` is a **fresh
token** for the next write, and `detail.value_name` is the display name of what was set — use it for
the read-back message instead of re-deriving it.

Open questions about this page are collected in [To be verified](To-Be-Verified).
