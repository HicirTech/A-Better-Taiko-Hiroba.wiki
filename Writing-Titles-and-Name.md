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

## Combine title parts — `mode` on `mypage_titleparts_edit_sp.php`

称号パーツ設定 — build a title out of up to three parts instead of picking a whole one. Same POST
target, and the form adds:

| Field | Value |
|---|---|
| `newTitle10` / `newTitle11` / `newTitle12` | the three part slots |
| `kana` | filter the part list by reading — 50 options (よみがな選択, あ…ん, 英語, 数字, 記号) |
| `exhibitors` | filter by source — 19 options (段位道場, アイドルマスターコラボ, 東方Projectコラボ, the gacha sets, …) |
| `setTitle`, `getStatus`, `mode`, `_tckt` | as above |

`kana` and `exhibitors` are **search filters for the picker**, not part of the saved value. The
composed title is what the three `newTitle1x` slots hold. Handler: `js/corner/title_parts.js`.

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

Rename can be closed off temporarily — the dialog's JS takes a `normal_maint` flag and refuses with
「今はドンだーネームは変更できないドン！」. Handle that as a state, not an error.

## The response

JSON, shared by `mode=name` and `mode=title`. A real captured response, setting title `791`:

```json
{"result":0,"mode":"title","detail":{"value":791,"value_name":"電脳神化 Ver.3.0","_tckt":""},
 "err_reason":0,"err_message":""}
```

`detail.value_name` is the display name of what was set — use it for the confirmation message
instead of re-deriving it. `detail._tckt` came back **empty** on a successful title write, so do not
count on it for the next write; re-GET the page for a fresh token. `err_reason` accompanies
`err_message` on a rejection.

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
