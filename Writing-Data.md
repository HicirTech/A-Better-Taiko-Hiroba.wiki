# Writing data

Hiroba is not read-only. Title, My Don, and settings can be changed, and this project does it
through a better UI/CLI than the site. Every write has a side effect on a real account, so the
rules here are conservative by design.

## The one pattern (Verified)

Every write is the same shape:

```
1. GET the edit page          → parse the _tckt (CSRF token, 32 chars) AND the current field values
2. Change only the target field
3. POST the full field set to ajax/*.php   (include _tckt)
4. GET again and read back    → confirm the value actually changed
5. Record the old value       → so the change can be undone
```

`_tckt` (`CSRF_FIELD` in `constants.ts`) is present in every write form. Do **not** blindly retry a
POST — a duplicate submit can double-apply. Keep the rate conservative.

## The three write endpoints (Verified 2026-07-24)

### Title — `POST ajax/change_mydon_profile.php`

Edit page: `mypage_title_edit.php`.

| Field | Value |
|---|---|
| `mode` | `title` |
| `getStatus` | `1` |
| `setTitle` | the title id — an `<option>` value from the edit page `<select>` |
| `_tckt` | 32-char CSRF token |

The `<select>` on the edit page lists ~229 owned titles. Option value is the title id (e.g. `106` =
ドンだーデビュー, `3` = 自慢のマイどん). `-` means **remove** the current title; empty means
unselected. **Validate the target is an owned title before POSTing.**

### My Don costume / colors — `POST ajax/change_mydon.php`

Edit page: `mypage_kisekae.php`.

| Field | Value |
|---|---|
| `_tckt` | CSRF token |
| `color_body` / `color_limb` / `color_face` | color ids |
| `costume_1` … `costume_5` | costume ids |

Matches the [costume model](Reading-Profile-and-MyDon). Validate that a chosen costume is unlocked
before POSTing.

### Game / Hiroba settings — `POST ajax/mypage_other.php`

Edit page: `mypage_other_setting.php`.

| Field | Value |
|---|---|
| `_tckt` | CSRF token |
| `area_id` | area |
| `country_code` | one of ~20 (NON / JPN / TWN / KOR / MYS …) |
| `open_status` | 0 default / 1 public |
| `disp_achievement` | 1 show / 0 hide |
| `disp_achievement_type` | one of 6 |
| … | other display flags |

### Rename (Donder name)

Goes through the `change_mydon_profile.php` family with a different `mode`. **To confirm** — the
exact `mode` and fields are not yet verified.

## What is still unverified

- **Real request bodies and responses were never captured** — navigation cleared the capture during
  investigation. The field lists above are verified from the edit forms, but the exact POST body and
  success response for each write must be captured during a user-driven write before the writes are
  finalized. Capture with explicit consent, since the first write changes a real account.
- Which settings are web-editable vs arcade-only is unknown until a live write tour.

## Safety rules for writes

- Validate the target is legal (owned title, unlocked costume) **before** any POST.
- Read back after every write; treat "not changed on read-back" as a failure, not a success.
- Store the previous value so every write is undoable.
- No blind retry. One POST per intended change.
- Do each first-time write only with the user's explicit consent.
