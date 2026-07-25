# Writing: title, title parts, and Donder name

Three writes share one endpoint — `ajax/change_mydon_profile.php` — and are told apart by `mode`.
Together they cover everything about how your card presents itself apart from the
[My Don costume](Reading-Profile-and-MyDon).

All three follow the [write pattern](Writing-Data): GET the page for `_tckt` and current values,
POST, read back.

## Pick a title — `mode=title` (Verified 2026-07-25)

Edit page: `mypage_title_edit.php`.

| Field | Value |
|---|---|
| `mode` | `title` |
| `getStatus` | `1` |
| `setTitle` | the title id — an `<option>` value from the page's `<select name="newTitle">` |
| `_tckt` | CSRF token |

The `<select>` listed **229 options** on the verified account: `` (empty) = 称号を選択してください,
`-` = 称号をはずす (remove the title), then one option per owned title — `106` ドンだーデビュー！,
`3` 自慢のマイどんちゃん, and so on. The list is per account: it contains what **you** own, which is
why it doubles as the validation list. Cross-check against
[rewards](Reading-Rewards) when you need to know how a title was earned.

## Combine title parts — `mode` on `mypage_titleparts_edit_sp.php` (Verified 2026-07-25)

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

**To confirm:** the `mode` value this form posts, and how an empty part slot must be encoded.

## Rename — `mode=name` (Verified 2026-07-25)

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

## The response (Verified 2026-07-25, read from `js/corner/dialog.js`)

JSON, shared by `mode=name` and `mode=title`:

```
{ result, mode, detail: { value, value_name, _tckt }, err_message }
```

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
