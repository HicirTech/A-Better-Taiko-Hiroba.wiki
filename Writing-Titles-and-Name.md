# Writing: title, title parts, and Donder name

Three writes share one endpoint — `ajax/change_mydon_profile.php` — and are told apart by `mode`.
Together they cover everything about how your card presents itself apart from the
[My Don costume](Reading-Profile-and-MyDon).

All three follow the [project write rule](Writing-Data) — GET for `_tckt` and current values, POST,
read back — except that the rename has no page to GET: its form is a dialog inside my page.

**None of the three posts the form.** For all three the body is a field set the page's handler builds
by hand; see [is the body the form?](Writing-Data#is-the-body-the-form). For the title the reason is
concrete and captured: **`#newTitle` has no `name` attribute**, so serialising the form would omit
the only field that matters.

Evidence classes on this page follow [Writing data](Writing-Data#how-to-read-a-claim-on-this-page):
*executed* > *captured* > *live-session* > *site JS*.

## Pick a title — `mode=title`

Edit page: `mypage_title_edit.php`, captured 2026-08-09 as `title-edit.html`. It loads
`js/common.js`, **`js/corner/title.js`** and `js/corner/logout.js`, and its inline script is one
line: `$('.title_chk').titleComp()`. The write is confirmed by an executed request.

| Field | Value |
|---|---|
| `mode` | `title` — from the hidden `#mode` |
| `getStatus` | `1` |
| `newTitle` | the title id — an `<option>` value from `<select id="newTitle">`, **except on the remove path**, below |
| `_tckt` | CSRF token |

### The markup, and why the body is not the form

*Captured.* The page's form is `<form name="titlepartsForm" id="titlepartsForm" method="post"
action="ajax/change_mydon_profile.php">` — yes, the **title** page's form is named `titlepartsForm`,
and the title-**parts** page's form is named `titleForm`. The names are swapped. Do not select
either page's form by name.

Inside it:

| Element | Notes |
|---|---|
| `<input type="hidden" id="mode" name="mode" value="title">` | |
| `<input type="hidden" id="_tckt" name="_tckt">` | |
| `<select id="newTitle">` | **no `name` attribute at all** — it is never serialised, and `titleComp` reads it as `$('#newTitle option:selected').val()` |
| `<input type="hidden" name="getStatus" class="getStatus" value="1">` | identified by **class**, not id |
| `<input type="hidden" name="setTitle" class="setTitle" value="on">` | identified by **class**, not id |
| `<div id="title_parts_comp">` | plain text: the title currently displayed on the card |

`getStatus` and `setTitle` sit inside the `.title_chk` button block, and `titleComp` reads them
relative to the clicked element (`$(this).find('.getStatus')`). *Site JS + captured.*

**The field is `newTitle`, not `setTitle`.** `setTitle` is a value on the confirm *button*
(`on` / `off`), read by the page's own handler; it is never posted. Posting `setTitle=<id>` instead
returns `result: 1` — 称号が選択されていません — which reads like a validation failure but is really
the server not finding the field it wants. *Executed.*

### What the page can and cannot tell you about the current title

**The `<select>` cannot.** The only option carrying `selected` is the empty placeholder,
`<option selected value="">(称号を選択してください)</option>` — one `selected` among 235 options, on
an account that **did** have a title equipped at capture time (791, which the heading names). So the
page does not mark the equipped title, at least in the one state where it would show. *Captured,
once.* This page is not a read-back for the title — the [rule to read back on the
page that shows saved state](Writing-Data) has a specific consequence here: read my page, not this
one.

**The heading can, but only as text.** `<div id="title_parts_comp">` renders the currently-displayed
title's *name* (on the captured account, 電脳神化 Ver.3.0). That is a display string, not an id;
resolving it back to a `newTitle` value means matching it against the option labels, which is fragile
where two titles share a name. Prefer my page for the display value and keep the id you wrote.

### The option list

*Captured 2026-08-09*: the `<select>` held **235 options** — `` (empty) = (称号を選択してください),
`-` = (称号をはずす), then one option per owned title: `106` ドンだーデビュー！, `3`
自慢のマイどんちゃん, `39` 通算 10プレイ, and so on. An earlier live-session note on the same account
said 229. **That number is a moment, not a fact** — it grows as the account earns titles, so treat it
as a shape (placeholder, remove, then owned titles) rather than a count to assert or assert against.

The list is per account: it contains what **you** own, which is why it doubles as the validation
list. Cross-check against [rewards](Reading-Rewards) when you need to know how a title was earned.

### Removing the title is a different path

*Site JS, `titleComp`.* The remove option's **value is `-`**, but `-` is never what gets posted:

```
if (newTitle == "-") {  confirm "称号を外しますカッ？";  newTitle = 0;  }
else                  {  POST ajax/check_ip_title.php first  }
```

Two things follow, and both are easy to get wrong:

- **The posted value is `0`, not `-`.** `-` is the option value; `0` is the field value.
- **`check_ip_title` is skipped on the remove path.** The pre-check only runs when an actual title
  was chosen. A client that always pre-checks will send `newTitle=-` to `check_ip_title.php`, which
  the site never does.

There is also a guard before any of this: if `newTitle` is the empty placeholder and `setTitle` is
not `"off"`, the site alerts 称号を選ぶドン！ and sends nothing.

One detail of the shape, since a client is building the body by hand anyway: **both the `-`→`0`
rewrite and the pre-check live inside `if (setTitle == "on")`.** On the captured title page
`setTitle` is `on`, so both apply there — but that is a property of the page, not of the endpoint. A
client should do the rewrite unconditionally; `newTitle=-` has never been posted and there is no
reason to find out what it does.

### The pre-check

On the normal path the page posts `mode` and `newTitle` to **`ajax/check_ip_title.php`**, which
answers `{"result": true|false}`: `true` means the chosen title cannot be combined with what is
currently equipped, and the site then warns that anything not newly chosen will be removed. Run the
same pre-check rather than skipping to the save. *Site JS for the branch; executed for the `false`
case.*

### Result codes — the title endpoint's own

*Site JS, `titleComp` in `title.js`.* Eight codes. **There is no `2` here**, unlike the rename
table; see [result codes are per endpoint](Writing-Data#result-codes-are-per-endpoint).

| `result` | Meaning |
|---|---|
| `0` | 設定を更新しました (**observed**) |
| `3` | Saved, but the game-server sync failed — the site says to set it again, and still navigates away |
| `1` | 称号が選択されていません — no title in the request (**observed**, by posting `setTitle`) |
| `5` | 選択した称号は獲得していません — you do not own it |
| `6` | エラーが発生しました — generic, choose again |
| `705` | Stale page — re-GET for a fresh `_tckt` |
| `900` | Maintenance |
| `901` | Maintenance |

Anything outside this set falls through to a generic 更新に失敗しました。

## Combine title parts — `mode=titleparts` on `mypage_titleparts_edit_sp.php`

称号パーツ設定 — a **custom title**, built rather than picked. Captured 2026-08-09 as
`title-parts-edit.html`, and **executed the same day**: before 2026-08-09 every claim in this section
was unverified, and several were wrong.

### Which file builds this write, and what it posts

The page loads `js/common.js`, **`js/corner/title_parts.js`** and `js/corner/logout.js`. It does
**not** load `title.js`, which is the title *selector* page's script and contains a same-named
`titlepartsComp` that is **not** the copy this page runs.

`title_parts.js` was fetched on 2026-08-09 and is now on disk. Its `titlepartsComp` reads the three
slots by **id** and posts them under those ids:

```js
var newTitle1 = $('#newTitle1').val();      // and #newTitle2, #newTitle3
...
url: "ajax/change_mydon_profile.php",
data: { newTitle1, newTitle2, newTitle3, _tckt, mode }
```

So the three names disagree on purpose and all three are real: the form's inputs are **named**
`newTitle10/11/12`, they carry the **ids** `newTitle1/2/3`, and the body goes out as
**`newTitle1/2/3`**. Serialising the form sends the wrong field names.

This was the weakest claim on this page until that file was read — it had been taken from the
same-named function in `title.js`, which cannot be the right one: that version reads
`$('#newTitle1 option:selected').val()` against what is a hidden `<input>` here, and
`$('#title_parts_comp').text()` against an id this page does not have. The two versions agree on the
field names anyway, but they agreed by luck rather than by evidence.

### The shape

```
[ part ] [ connector ] [ part ]
```

Three slots, and that order — part, connector, part — is **confirmed by execution**, not only by the
page's id order; see [what the executed writes did](#what-the-executed-writes-did). *Captured*, they
are **hidden `<input>` elements, not `<select>`s**, and the form's `name` and the element's `id`
disagree:

| Slot | Element | Chosen from | Picked by |
|---|---|---|---|
| 1 | `<input type="hidden" name="newTitle10" id="newTitle1" value="">` | `li.part_list` | `clicPart(<id>)` |
| 2 | `<input type="hidden" name="newTitle11" id="newTitle2" value="">` | `li.connect_list` | `clicConnect(<id>)` |
| 3 | `<input type="hidden" name="newTitle12" id="newTitle3" value="">` | `li.part_list` | `clicPart(<id>)` |

`li.part_list` and `li.connect_list` are **confirmed** — the real class attribute is
`class="part_txt part_list"` and `class="part_txt connect_list"`, so a selector must not be an exact
class match.

Alongside them the form carries `mode=titleparts` (`<input type="hidden" id="mode" name="mode"
value="titleparts">` — **confirmed**), `_tckt`, and three leftovers that belong to the title page's
shape: `newTitle` (value `0`), `getStatus` (`1`) and `setTitle` (`off`). A trap: the 設定する button's
wrapper is `<div id="newTitle" name="newTitle" class="radio titleparts_chk">`, so **`#newTitle` is a
duplicate id** on this page — it matches a `<div>` before it matches the hidden input.

### The page always opens empty

*Captured.* The three slots ship `value=""`, and the inline script writes `0` into all three at load
while setting the three display slots to `(なし)`:

```
document.getElementById('newTitle1').value = 0;   // and 2, 3
$('.title_parts_comp_1').text('(なし)');           // and _2, _3
```

**So this page cannot be read for the current composition** — it is a blank composer every time. An
older live-session note recorded the three slots holding `1380 / 3 / 1380`; the capture does not
reproduce that, and the load-time reset says it cannot. Read the composed title from my page — as a
display string, which is all there is: the write's response carries no id either, so
[the part ids are unrecoverable once written](#what-the-executed-writes-did).

### The parts and the connectors

*Captured.* Each item is an `<li>` whose id lives in an inline **`onclick` attribute** — not an
`href`, not a `data-` attribute:

```html
<li class="part_txt part_list"    onclick="clicPart(1380)"><div class="part_button">2021赤銀二段</div></li>
<li class="part_txt connect_list" onclick="clicConnect(1)"><div class="part_button">(スペース)</div></li>
```

- **Parts** are per account. The captured account owns **four** entries: `0` (なし), `1380`
  2021赤銀二段, `1716` 2024赤銀初段, `1842` 2025赤銀三段. `0` means an empty slot, and it is a real
  list entry rather than a special case — *executed*, the server accepts `0` in every slot and
  all-zeros clears the title.
- **Connectors: 47**, and the number is now confirmed rather than assumed. Values run `0`–`46`
  contiguously: `0` (なし), `1` (スペース), `2` は, `3` が, `4` な, `5` で, … `44` ←, `45` ⇔,
  `46` ※.
- **Connector `1` is a full-width space.** *Executed*: the label reads `(スペース)`, and what the
  server renders into the title is `　` (U+3000), not an ASCII space. The labels say what a connector
  *is called*, not what it emits.

`clicPart` and `clicConnect` are defined in the page's inline script. `clicConnect` assigns
`#newTitle2` directly; `clicPart` instead registers a jQuery `delegate` on `ul.part_no_1` /
`ul.part_no_3` each time it fires, so handlers accumulate as the user browses. Drive the hidden
inputs directly rather than replaying the site's click path.

### The posted body

*Site JS — from **`title_parts.js`**'s `titlepartsComp`, the copy this page loads. (An earlier
version of this section still cited `title.js`; that was the stale reading corrected above.)*

| Field | Value |
|---|---|
| `newTitle1` / `newTitle2` / `newTitle3` | the three slot values, read by **id** |
| `mode` | `titleparts` |
| `_tckt` | CSRF token |

Nothing else — no `setTitle`, no `getStatus`, even though the form ships both. This is the second
endpoint where the form's field names and the posted field names differ; see
[Writing data](Writing-Data).

### What the executed writes did

*Executed 2026-08-09.* This write had never been made by this project; it has now been made twice,
and read back on my page both times. The body was posted **directly, with no staging of any kind** —
no filter POST back to the page, no `parts_chng`, no pre-check, nothing but the five fields above:

```
POST ajax/change_mydon_profile.php
body: newTitle1=1380&newTitle2=1&newTitle3=1716&_tckt=<token>&mode=titleparts

{"result":0,"mode":"titleparts",
 "detail":{"value":"","value_name":"2021赤銀二段　2024赤銀初段","_tckt":""},
 "err_reason":0,"err_message":""}
```

My page's title changed to `2021赤銀二段　2024赤銀初段` immediately. So both halves of the old
caution here are settled: the response is known, and **a composed title needs nothing staged.**

Four things the response tells you.

**`detail.value` is the empty string — a composed title has no id.** Compare `mode=title` at the same
endpoint, which answers `"value":791`. This is the most consequential fact on this page, because of
what it lines up with:

- the composer page [zeroes its three slots on load](#the-page-always-opens-empty), so it cannot be
  read for the current composition;
- my page shows the composed title only as a **display string** (`2021赤銀二段　2024赤銀初段`);
- and the write's own response carries no id either.

**There is therefore no read path anywhere on the site back to the three part ids.** Once a composed
title is set, nothing will tell you which parts and which connector made it. A client that writes one
must **persist `newTitle1/2/3` itself, at write time**, or the composition is unrecoverable — it can
only be rebuilt by a human recognising the string. Do not plan to re-read it later.

**Slot order is part, connector, part** — confirmed by execution, not just by the page's id order:
`newTitle1=1380` (2021赤銀二段), `newTitle2=1` (the connector), `newTitle3=1716` (2024赤銀初段)
produced exactly that reading order.

**Connector `1`, labelled `(スペース)`, is a full-width space `　` (U+3000)**, not an ASCII space.
`value_name` came back with U+3000 between the two parts. Anything matching a my-page title back
against part labels — which is the only matching available, per the paragraph above — has to expect
the full-width character.

**`detail._tckt` is empty here too**, with `err_reason: 0` and `err_message: ""`.

### Clearing a composed title, and the empty-slot encoding

*Executed 2026-08-09.* One request settled both:

```
body: newTitle1=0&newTitle2=0&newTitle3=0&_tckt=<token>&mode=titleparts

{"result":0,"mode":"titleparts","detail":{"value":"","value_name":"","_tckt":""},
 "err_reason":0,"err_message":""}
```

My page's title became empty.

- **`0` is the empty-slot encoding**, as the form's `value=0` default implied and as the `0` (なし)
  entry in the parts list implied. The server accepts it in every slot.
- **All zeros is "clear the title"**, and `value_name` comes back `""`.

That closes the gap the previous section opens. A composed title has no id and so cannot be restored
with `mode=title`, but it *can* be cleared — you do not have to keep an ordinary title id in reserve
just to have a way out.

### The route back, executed

Restoring an ordinary title over a composed one was done this way, and it worked:

1. `POST ajax/check_ip_title.php` with `mode=title&newTitle=791` → `{"result":false}`
2. `POST ajax/change_mydon_profile.php` with `mode=title`, `newTitle=791`, `_tckt` →
   `{"result":0,"mode":"title","detail":{"value":791,"value_name":"…","_tckt":""},"err_reason":0,"err_message":""}`

My page showed the ordinary title again. This is the executed backing for the live-session note below
that `mode=title` replaces a composed title: the two really are alternatives for one profile slot.

### Browsing the parts

Two filters sit above the list. *Captured*, they are ordinary selects, and their names are **not**
what this page used to claim:

| Control | Options |
|---|---|
| `<select name="kana">` | 50: `0` よみがな選択, `1`–`46` あ…ん, `97` 英語, `98` 数字, `99` 記号 |
| `<select name="exhibitors">` | 19: `0` ジャンル選択, `1` 段位道場, `2` アイドルマスターコラボ, `3` 太鼓の達人 Ｖバージョンコラボ (**with** a space before the Ｖ — *re-read off `title-parts-edit.html` 2026-08-09*; this used to say "no space in the markup", which is the opposite of what the option contains), `4` 東方Projectコラボ, then the 称号パーツガシャ sets and `15` その他 — the ids are **not in menu order** (`…10, 16, 17, 18, 11, 12, 13, 14, 15`) |

Three tabs switch between them: `li[href="#part_all"]` 全て表示, `li[href="#part_kana"]`
よみがな検索, `li[href="#part_exhibitors"]` ジャンル検索.

**The filter is a POST back to the page itself**, settled by reading `title_parts.js`. The selects
call `parts_pdwn_chng(<value>, "kana"|"exhibitors", <slot>)`, which builds a one-key body and posts
it to the same URL, asking for HTML rather than JSON:

```
POST mypage_titleparts_edit_sp.php   { kana_sort_vl: <value> }     ← よみがな検索
POST mypage_titleparts_edit_sp.php   { ex_sort_vl:   <value> }     ← ジャンル検索
```

The handler then splices `li.part_list` out of the returned document into `ul.parts_list`, and — worth
knowing — **replaces the page's `_tckt` input**: `.parts_val` is the `<span>` that wraps
`<input id="_tckt">` (*captured*), and `parts_pdwn_chng` sets its contents to the `#_tckt` found in
the response. Whether the server issues a *different* token each time has never been observed, so
"the filter rotates the token" is more than the evidence carries; what is certain is that the element
you read the token from is swapped out. **Re-read `#_tckt` after any filter or tab click, rather than
holding one from page load.** `parts_pdwn_chng` posts nothing when the value is `0`, the "choose one"
option (`if (val > 0)`).

A *second* function, `parts_chng`, POSTs to the same URL and does the same `.parts_val` replacement.
It is what the 全て表示 tab and the three slot boxes call — the よみがな検索 and ジャンル検索 tabs
themselves only show or hide a dropdown and reset it to option 0; they post nothing:

```
全て表示 tab, and slot 1 / slot 3 when coming back from the connector list
    parts_chng("All", …)      POST mypage_titleparts_edit_sp.php   { kana_sort_vl: 0 }
slot 2 (the connector box)
    parts_chng("Connect")     POST with no body — `data` is only assigned on the "All" branch
```

So 全て表示 *does* post `kana_sort_vl=0`, the one value `parts_pdwn_chng` suppresses, and the
connector box posts an empty body. Both replace `.parts_val`. *Site JS, `title_parts.js`, plus the
page's captured inline script for which control calls which.*

Neither field name appears anywhere in the page's markup; both are constructed in the script. That is
why an earlier version of this page, which named them correctly, could not be checked against the
capture and was wrongly doubted. Whatever else it is, this is a **search filter** and not part of
what gets saved.

### Result codes

*Site JS, `titlepartsComp` in **`title_parts.js`** — the file this page loads, on disk since
2026-08-09. Eight codes, the same set as the title write. **Two have now been seen come back**, `0`
and `5`; the other six remain JS-only.*

| `result` | Meaning |
|---|---|
| `0` | 設定を更新しました (**observed** twice — one composition, one clear) |
| `3` | Saved, but the game-server sync failed |
| `1` | 称号**が**選択されていません — the title endpoint's wording, verbatim, not 称号パーツが… |
| `5` | 選択した称号パーツは獲得していません — you do not own that part (**observed 2026-08-09**) |
| `6` | エラーが発生しました — generic, choose again |
| `705` | Stale page |
| `900` / `901` | Maintenance |

Only `5` is worded for parts. Anything outside the set falls through to 更新に失敗しました。

#### What the `result: 5` branch actually returns

*Executed 2026-08-09.* The account owns three parts (`1380`, `1716`, `1842`); posting a fourth id it
does not own:

```
body: newTitle1=1500&newTitle2=0&newTitle3=0&mode=titleparts&_tckt=<token>

{"result":5,"mode":"titleparts","detail":{"value":"","value_name":"","_tckt":""},
 "err_reason":0,"err_message":""}
```

My page's title was unchanged before and after — **a refusal here writes nothing and needs no
restore**, which is what makes this the cheapest failure branch on the site to observe.

Two things a client has to handle, and neither is visible from the success case:

- **`err_reason` and `err_message` are empty on this branch.** The endpoint does not send the wording;
  the site's own handler holds it. So a client must carry the table above itself and must not render
  `err_message` and hope. (Contrast `mode=name`, where a `result: 1` rejection *does* arrive with
  text in `err_message`.)
- **`detail` comes back in exactly the shape a success returns** — `value` and `value_name` both
  empty, `_tckt` empty — which is byte-for-byte the shape of a successful *clear*. **Only `result`
  separates them.** Anything branching on `detail` will call this a success.

Six codes are still unobserved at this mode (`1`, `3`, `6`, `705`, `900`, `901`), so which of them
the server actually uses remains unknown.

**`mode=title` replaces a composed title.** *Executed* for the replacement itself — the
[route back](#the-route-back-executed) above put an ordinary title over a composed one and my page
showed it. An older live-session note added that the parts page then read `(なし)(なし)(なし)`; given
that the page zeroes its slots at load anyway, that half is not evidence of anything. The two are
alternatives for one profile slot, not layers.

## Screenshots

![Title edit page](images/title-edit.png)

*`mypage_title_edit.php`. The `<select>` is the per-account list of owned titles; its option value is
the id posted as `newTitle`. The select has no `name` — the body is not this form.*

![Title parts page](images/title-parts.png)

*`mypage_titleparts_edit_sp.php`. Part, connector, part — three hidden inputs the page zeroes on
every load, and the two filters that re-render the parts list.*

## Rename — `mode=name`

There is no rename page: it is a dialog on [my page](Reading-Profile-and-MyDon), opened by the
ドンだーネーム変更 button. The form is in the page's `#dialog` element:
`<form name="renameForm" id="renameForm" method="post" action="ajax/change_mydon_profile.php">`.
*Captured.*

This is one of the two writes where **the body is the form**: `profileUpdate` in `dialog.js` posts
`$(this).serialize()`. `renameConfirm` is bound to `#renameFormArea > form`, so the serialised form
is `#renameForm` and nothing else — exactly the four fields below.

*Captured*: my page carries **three** elements with `id="_tckt"` — one in `.mypage_menu`, one below
the 大好きな曲 block and one inside `#renameForm` — and on the capture all three hold the same value.
`rename()` overwrites the dialog's from the first one anyway, so it does not matter to the site; it
matters to a client, which should take the token from `#renameForm` for this write rather than from
whichever `#_tckt` its parser reaches first. Whether the three can ever differ is unobserved.

| Field | Markup ships | Notes |
|---|---|---|
| `mode` | `name` | hidden `#mode` |
| `oldName` | **`value=""`** | filled by JavaScript, not by the server |
| `newName` | **`value=""`**, `maxlength="10"` | also filled by JavaScript — with the *current* name |
| `_tckt` | **already filled** | see below — this row used to say "empty" and it was wrong |

**`_tckt` is served, not injected.** An earlier version of this table said the token ships empty and
JavaScript fills it. *Captured*: `#renameForm`'s `_tckt` arrives from the server carrying a value —
on disk it reads `TCKT_REDACTED` because the capture tool replaces tokens before the bytes are
written, and what it replaced was a real 32-character token. *Executed*: the rename writes took their
token straight out of this input. `rename()` does overwrite it from `.mypage_menu`'s copy when the
dialog opens, and on the captures all three of my page's `#_tckt` elements hold the same value, so
the overwrite is invisible — but a client that reads the form and finds an empty token has found a
bug in itself, not the shape the site ships.

**`oldName` is not prefilled by the page.** *Captured*: both name inputs ship empty. `dialog.js`'s
`rename()` fills all three when the dialog opens:

```
#_tckt   ← the page's token
#oldName ← the current name
#newName ← the current name    ← note this one
```

So **the dialog opens with the new-name box already holding the old name**, and a client that submits
without touching it posts a rename to the same name. Any UI built on this must decide deliberately
whether to prefill or start empty, and must not treat "`newName` is non-empty" as "the user typed
something".

Hiroba's own warning next to the field is worth carrying into any UI we build: *do not enter
personal information such as your real name.*

Rename can be closed off temporarily — the page passes a `normal_maint` flag into the dialog
(`rename('#dialog', '<name>', <tckt>, '0')`), and `1` makes it refuse with
「今はドンだーネームは変更できないドン！」. Handle that as a state, not an error. *Captured*: my page
passed `'0'`. The dialog's markup ships on other pages too, but only the **大好きな曲 editor**
actually invokes `rename(…)`, and there it passes an **empty** name and an **empty** `normal_maint`,
so it prefills nothing and the guard never trips. The favourite-folder editor carries the dialog and
binds `renameConfirm` but never opens it. **My page is the one to drive.**

**Names are filtered, and the message is not reliable.** *Executed*: one candidate name was
rejected —

```json
{"result":1,"mode":"name","detail":{"value":"<rejected name>","value_name":"<rejected name>","_tckt":""},
 "err_reason":0,"err_message":"不適切用語は使用できません"}
```

— while another on the same account went through. Two things make 不適切用語 a poor thing to reason
from:

- Players report the **same message appearing when they rename again too soon** after a previous
  change, so it is used for more than banned words.
- The banned list is a blacklist nobody outside Namco can enumerate; the community keeps its own
  partial lists.

**On the occasion measured, it was about the name and not about timing.** *Executed 2026-08-09*, four
requests in sequence, each read back on my page:

| | Body | Response |
|---|---|---|
| 1 | a candidate name | `result: 1`, `err_message` = 不適切用語は使用できません — my page unchanged |
| 2 | a different name, **tens of seconds later** | `result: 0` — my page shows the new name |
| 3 | back to the original name | `result: 0` |
| 4 | the current name submitted as the new name, ~1–2 minutes after 3 | `result: 0`, same shape as a real rename |

Two things that settles, and one it does not:

- **This rejection was about the string.** A different name went through seconds later, so no
  interval was in force at that moment. Which is not to say the message never means "too soon" — the
  player reports stand — only that it did not here. What the refused name tripped over is
  unknowable from outside; do not guess and do not build a validator from it.
- **A rejected attempt does not start a cooldown.** Request 2 succeeded immediately after 1 was
  refused.
- **It does not settle the interval.** The plan was two real renames about two minutes apart; a local
  browser hang (nothing to do with Hiroba — the HTTP layer was fine throughout) put roughly **nine**
  minutes between requests 2 and 3, so **two real renames two minutes apart have never been
  executed.** Request 4 probes it only indirectly: a zero-change submit at ~1–2 minutes was accepted,
  which says nothing was blocking *that* request, but the server may well have a "new name = old
  name" branch, and this run cannot tell. The question stays open, narrower than before.
  → [To be verified](To-Be-Verified)

**`detail._tckt` is a fresh token on every successful rename** — all three successes returned a new
32-character value, none of them equal to the one posted. See [the response](#the-response).

Bandai Namco's own notice adds that names using unusable characters or containing personal
information can be excluded from official recognition — a rule about content, not encoding.

So: pass `err_message` straight through to the user. Do not paraphrase it as "that word is banned",
because it might not be about the word at all. *Site JS*: `result: 1` is the only branch that renders
`err_message` — it goes into the dialog's `.errorArea` and the dialog stays open.

**Renaming is blocked during maintenance.** *Captured*, `other-faq.html`: Hiroba's daily
定期メンテナンス is **AM 5:00 – AM 7:00 JST**, and the FAQ lists what is unavailable in it —
対戦申し込みの承諾, フレンド設定, マイどんの ドンだーネーム設定 / カラー編集 / きせかえ / 称号編集,
お気に入り曲の設定, 大会を作る, 大会に参加する. So it blocks the rename *and* the title write *and*
the costume write, not just the rename. (An earlier version of this page said 02:00–07:00; the
capture says 5–7, and nothing on disk supports the earlier hours.) The same FAQ page also says the
site as a whole is unusable then —「メンテナンス中はドンだーひろばをご利用できませんので」— so the
itemised list is a floor, not a ceiling: do not infer that anything *missing* from it still works.
`normal_maint` is the flag my page uses to close the rename dialog off; no capture has ever shipped
it as `1`, and no response from inside the window has been seen, so what the endpoints return then is
unknown.

## The response

JSON, and the same shape for all three modes — all three have now been executed. A real response,
setting title `791`:

```json
{"result":0,"mode":"title","detail":{"value":791,"value_name":"電脳神化 Ver.3.0","_tckt":""},
 "err_reason":0,"err_message":""}
```

a successful rename:

```json
{"result":0,"mode":"name","detail":{"value":"<new name>","value_name":"<new name>",
 "_tckt":"<a fresh 32-char token>"},"err_reason":0,"err_message":""}
```

and a successful title-parts composition:

```json
{"result":0,"mode":"titleparts","detail":{"value":"","value_name":"2021赤銀二段　2024赤銀初段",
 "_tckt":""},"err_reason":0,"err_message":""}
```

`detail.value_name` is the display name of what was set — use it for the confirmation message
instead of re-deriving it. `err_reason` accompanies `err_message` on a rejection.

**`detail.value` is not the same kind of thing per mode.** `mode=title` returns the title **id**
(`791`), `mode=name` returns the new name, and `mode=titleparts` returns **`""`** — a composed title
has no id, which is why it cannot be read back or restored by id. See
[what the executed writes did](#what-the-executed-writes-did).

`detail._tckt` also behaves **differently per mode**: **all three** successful renames returned a
fresh 32-character token, each different from the one posted, while a successful `title`, both
successful `titleparts` writes and the refused `titleparts` write all returned `""`. *All executed.*
So it can be used to chain rename writes but must not be assumed present — when it is empty, re-GET a
page for a new token.

`err_message` is likewise not uniform across the modes. It carried the rejection text on
`mode=name`'s `result: 1`, and was **empty** on `mode=titleparts`'s `result: 5`
([above](#what-the-result-5-branch-actually-returns)). A client cannot rely on the server to explain
a refusal.

### Result codes — the rename endpoint's own

*Site JS, `profileUpdate` in `dialog.js`.* Seven codes. Compare with the title table above: this
one has a `2` and no `5`/`6`.

| `result` | Meaning |
|---|---|
| `0` | Saved (**observed**) |
| `3` | Saved in the database, but **the game server sync failed** — the site tells the user to set it again |
| `1` | Input rejected; `err_message` holds the reason and is shown in the dialog (**observed**) |
| `2` | Database update failed — 変更に失敗しました, dialog closes |
| `705` | Stale page — reload for a fresh `_tckt` |
| `900` / `901` | Maintenance |

`result: 3` is the one to respect: a naive client would call it success. Note that the site navigates
to `mypage_top.php` on `0` and `3` alike, and also on `705`/`900`/`901` — the navigation is not a
success signal.

Open questions about this page are collected in [To be verified](To-Be-Verified).
