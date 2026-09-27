# Writing data

Hiroba is not read-only. Title, name, My Don, settings, favourites and relationships can all be
changed, and this project does it through a better UI/CLI than the site. Every write has a side
effect on a real account, so the rules here are conservative by design.

This page is the pattern and the index. The field lists live on the page for each area.

## How to read a claim on this page

Four evidence classes, strongest first — the same ladder as
[To be verified](To-Be-Verified#how-things-get-verified):

1. **Executed** — a request this project sent, with its body and its response recorded.
2. **Captured** — read off a page saved under `reference/hiroba-pages/`.
3. **Live-session** — seen while logged in, with no artifact kept.
4. **Site JS** — read out of `js/corner/*.js`.

**Where "executed" is written down matters.** One day's log survives as a file:
`reference/executed-writes/2026-08-09.md`, **29** requests with bodies, responses and read-backs,
each write snapshotted before and read back after, and every one restored. It covers
`update_player.php`, `update_score.php` without `X-Requested-With`, the settings writes (including
all four `select_*` / hidden pairs and a same-body course/star), the costume writes in both
directions, `mode=titleparts` composing, clearing and refused, the `mode=title` / `check_ip_title`
restores, the wardrobe preset endpoint, and four renames. Anything sourced to it can be re-read line
by line.

**The rest of the executed claims on this page have no second copy.** The *successful* refresh, the
rename, 大好きな曲, the お気に入り folder and July's settings write were all executed, and their
bodies and responses are quoted here, but **this wiki is their only record** — there is nothing on
disk to check them against. That is a difference in re-checkability, not a doubt about whether they
happened; do not silently downgrade them, and do not re-run one just to re-file it.

**Site JS says what the site's own client would *send*. It never says what the server *answers*.**
A result code read from JavaScript is a code the site's handler branches on — not a code anyone has
watched come back. Every section below says which class it rests on; where a claim needs an executed
request to settle, it says which one.

## The project's write rule — ours, not the site's shape

```
1. GET the page that carries the form  → parse the _tckt (CSRF token, 32 chars) and the current values
2. Change only the target field
3. POST to ajax/*.php                  (include _tckt)
4. GET the page that shows saved state → confirm the value actually changed
5. Keep the old values                 → so the change can be undone
```

**This is a project rule, not a description of the site**, and two of the writes on this page break
its first step: the **rename has no edit page at all** (its form is a dialog inside my page), and
**大好きな曲 was executed as a bare POST with no preceding GET of any kind** and wrote correctly
([favourite songs](Writing-Favorite-Songs)). Follow the rule anyway — it is cheap, and it is what
caught the folder endpoint answering success to a write it discarded — but do not infer from it that
the site requires a GET first.

`_tckt` is present in **every write form this project has captured**, usually as `#content #_tckt` or
`#_tckt` — `mypage_kisekae.php`, `mypage_title_edit.php`, `mypage_titleparts_edit_sp.php`,
`mypage_other_setting.php`, `favorite_song_select.php`, `portal_favorite_song_select.php` and
`mypage_top.php`. That is seven pages carrying a write **form**, not the whole site.

Three more captures ship a `_tckt` for a write that has **no form at all.** The follow/block buttons
read `input[name="_tckt"]` as a *sibling* of `input[name="taiko_no"]`, and *captured*,
`friend_request_list.php` (two such pairs), `friend_wait_list.php` (one) and `user_profile.php` (two)
all ship them as real elements. An earlier version of this page said the friend forms were "read from
JavaScript" — that is wrong; they are on disk. They remain **unexecuted**, which is the part that
matters.

Three further friend-side captures — `mypage_block_list.php`, `friend_list.php` and
`user_search.php` — ship **neither** input. On this account all three rendered with no rows, so that
is a fact about an empty page, not about the page type; do not read it as "the block list carries no
token". The competition and challenge pages ship neither either, and there the absence *is*
structural: `compe_top.php` and `compe_list.php` carry no `_tckt` anywhere, so those bodies really
are JS-only ([competitions](Competitions-and-Challenges)).

Do **not** blindly retry a POST — a duplicate submit can double-apply. Keep the rate conservative.

**Send `X-Requested-With: XMLHttpRequest`.** Without it the ajax endpoints answer **HTTP 200 with an
HTML error page** instead of JSON. *Executed 2026-08-09*, on `ajax/update_score.php`, with a valid
`_tckt` in the body and the header omitted:

```
200   text/html; charset=utf-8   2296 bytes
<h1>エラー</h1> + a bare <table>:  リクエストされたページは存在しません
#login_form: absent
```

That is the site's own error shell ([page map](Page-Map)), served at status **200** with a
`text/html` content type. A client that checks only the status code will read a success that never
happened, and a JSON parser will throw on markup. **Check the content type, not the status.** The
exact message is now quotable rather than paraphrased, and this is the first time the shell has been
seen from an ajax endpoint rather than a page GET.

**The rejected request did not perform the write.** The response is the error shell, not the
endpoint's own `{"result":0,"back_url":…}`, so the handler was never reached and no refresh was
spent. State that as what it is: an **inference from the body**, not something the site says. It
matters because it makes the experiment cheap — `tools/edge-capture/poke-ajax.mjs` keeps a `no-xrw`
flag for exactly this comparison and it does POST for real, but on the one endpoint it has been
aimed at the POST cost nothing. The earlier instruction here, to re-establish this by picking an
endpoint whose write you were willing to make, has been carried out; the answer is above.

Still unchecked: **one** endpoint has been tested this way. Whether every ajax endpoint refuses the
same way, and whether an endpoint that *does* reach its handler would still write, is unknown. Every
client here sends the header.

## Is the body the form?

This is the single most useful fact for implementing any of these, and none of it is visible in the
markup. **For exactly two of the seven executed-or-captured writes the POST body is the serialised
form. For the other
five it is a field set the page's own handler assembles by hand**, and serialising the form instead
will send the wrong thing.

| Write | Body is the form? | What the handler actually does | Source |
|---|---|---|---|
| My Don costume | **Yes** | `changeMydon` posts `$(this).serialize()` unchanged, to the pre-check and then to the save | `mydon.js` + **executed** |
| Donder name (rename) | **Yes** | `profileUpdate` posts `$(this).serialize()` | `dialog.js` + **executed** |
| Title | No | `titleComp` builds `{newTitle, _tckt, mode, getStatus}` — and `#newTitle` **has no `name` attribute**, so serialising the form would omit the only field that matters | `title.js` + captured `title-edit.html` + **executed both ways** |
| Title parts | No | the handler reads the three slots **by id** and posts them under different names | JS + **executed** — see [titles and name](Writing-Titles-and-Name) |
| Settings | No | `settingComp` posts `serialize()` **plus** two fields the form does not contain and five it repeats | `setting.js` + **executed both ways** |
| 大好きな曲 | No | `favoriteSongComp` builds `{song_no, bsf, _tckt}` from three ids | `mydon.js` |
| お気に入り folder | No | `myfavoriteComp` reads `#song_no_1` … `#song_no_30` by id and builds a 31-key object | `mydon.js` |

The two **Yes** rows are the only places where "serialise the form and post it" is a correct
implementation; everywhere else, read the handler.

**An eighth write is not on that table because the question does not apply to it.** The
きせかえタンス preset (`ajax/mypage_kisekae_favorite_save.php`) has **no form anywhere on its page**:
the six values are written into the inline script as server-side literals and the handler posts an
object literal. There is nothing to serialise, correctly or otherwise.

**The Source column is site JS for how the *handler* works — but the Yes/No answer itself is
executed on five of the seven rows.** An earlier version of this page said five rows "still rest on
site JS alone", which under-claimed the evidence; here is what is actually on the wire.

Two rows have been sent **both ways**, which is the strongest form this can take:

- **Settings** — the plain serialised form came back `{"result":600,"errmsg":"パラメータが不正です。"}`;
  the body `settingComp` builds came back `{"result":0}`. The **No** is a measured difference, not a
  reading of `setting.js`.
- **Title** — `newTitle=791` was accepted; `setTitle` posted in its place came back `result: 1`. Since
  `#newTitle` carries no `name`, serialising the form would have posted exactly the losing body.

Three more rows have had the handler-built body executed and accepted, which settles the answer in
one direction:

- **Costume** (**Yes**) — `tools/edge-capture/costume-write.mjs` posted exactly the eight-field set
  the form serialises (plus `_tckt`) to the pre-check and then to the save; both were accepted and
  the value was written.
- **Rename** (**Yes**) — the executed body was `mode`, `oldName`, `newName`, `_tckt`, which is
  field-for-field what `serialize()` on `#renameForm` yields (*captured*: the form holds those four
  and nothing else).
- **Title parts** (**No**) — a body of `newTitle1`/`newTitle2`/`newTitle3` was understood and
  applied, which is the point: the form's inputs are *named* `newTitle10/11/12`.

The remaining two rows — **大好きな曲** and the **お気に入り folder** — have had their handler-built
bodies executed and accepted, but the *contrast* is still unobserved. Both editors' forms carry two
extra fields, `from` and `list_type` (*captured*), so a serialised body would differ; nobody has sent
one, and nobody should just to find out. Treat "serialising would fail here" as the reading of
`mydon.js` that it is.

### Choose, then save — Hiroba's staging pattern

Wherever a write involves **picking** something, the site walks you through two moves. The pick is
an ordinary **GET** that writes the choice into the server-side session; the save is the POST that
makes it permanent. Nothing in the POST's field list says a GET came first.

| Write | The staging GET | Then | Is the GET required? |
|---|---|---|---|
| お気に入り folder, per slot | `favorite_song_select.php?song_no_<slot>=<id>&session_flg=1` | POST all 30 slots | **Yes** (executed) |
| 大好きな曲, set | `portal_favorite_song_select.php?song_no=<id>&session_flg=1&bsf=0` | POST `song_no`, `bsf` | **No** (executed) |
| 大好きな曲, clear | `portal_favorite_song_select.php?song_del=1` | POST with both fields empty | **No** (executed) |

The `song_no_<slot>=<id>` shape is produced by the picker page `select_song.php`, which is reached
through the `form_data.php` handoff and has not been captured; the shape itself is from a
live-session walk. What **is** captured, in `favorite-folder-edit.html`, is the slot rows'
own JavaScript, and it shows a **second URL shape the wiki has never documented**:

```
favorite_song_select.php?session_flg=1&song_no=<id>      ← the per-slot 解除 button
```

Note the field: a bare **`song_no`**, no slot index, carrying the id of the song currently in that
slot. The capture has 30 of these, one per `.songDeleteButton<N>` handler, 18 with an id and 12
empty. Whether the server honours it as a removal, and whether a bare `song_no` removes the song
from *every* slot holding it, is **unexecuted** — settle it by staging one removal on a folder where
the same song sits in two slots, saving, and reading back with `?init=1`.

A second thing the captures turn up: **`song_del=1` has two hosts.** The 大好きな曲 editor's 解除
button goes to `portal_favorite_song_select.php?song_del=1` (captured in `favorite-song-edit.html`),
but my page's own 解除 button goes to **`mypage_top.php?song_del=1`** (captured in the my-page
inline script). [Favourite songs](Writing-Favorite-Songs) records an earlier attempt at staging
against `mypage_top.php` that did nothing — that note is about staging a *song*, and whether it also
covers `song_del=1` was never separated out. Neither URL has been fetched as a bare GET by this
project's tooling — what is on record is a **live-session** walk that pressed the 大好きな曲 editor's
own 解除 button — and it does not matter for a client, which posts the empty body directly and needs
neither.

**The "required?" column is the whole point, and it cannot be read off the markup.** Both pages
present the same choose-then-save shape and only one of them enforces it. Executed 2026-08-09: a
bare POST to `ajax/mypage_song.php` carrying `song_no=1370` wrote 1370 while the server-side staged
value was still 1383 — the body won, with no staging GET at any point. The folder, sent the same
way, answers success and changes nothing. So the staging GET is the **picker's** mechanism; whether
the endpoint *depends* on it is a separate question, and the only way to answer it is to send the
write both ways and read back.

The picker pages (`select_song.php`, reached through the `form_data.php` handoff) exist only to
produce those links, which is why they cannot be read as catalogues
([score list](Reading-Score-List)).

Two consequences, both learned by getting them wrong:

- **A save without its staging can succeed and do nothing.** The folder answered
  `{"result":0,"errmsg":"更新しました。"}` to a POST whose slot was never staged. 大好きな曲, given
  the same treatment, wrote correctly — do not generalise either result to the other endpoint.
- **Staging without its save does nothing, and looks convincing.** After the 大好きな曲 editor's 解除
  button (`song_del=1`) the edit page shows 未設定 — but leave without pressing 設定 and the choice is
  dropped. The edit page's own rendering is the staged state, not the saved one, so it cannot be used
  as a read-back. *Live-session, no artifact kept*; the same posture is what the folder's
  `?init=1` finding rests on, which **is** captured.

So the read-back rule has a sharper form here: **the page you staged on is never the page that tells
you whether it saved.**

## Every write endpoint

**Nine** areas have been executed and captured — the refresh, the favourite folder, the costume,
the title, the **title parts**, the settings, the rename, 大好きな曲, and (new on 2026-08-09) the
**きせかえタンス preset** — across **nine write endpoints** and **nineteen recorded request/response
shapes** over seventeen rows (the table further down lists them). A tenth URL has been POSTed and is
not a write endpoint at all: `ajax/update_player.php` answers a plain Apache 404. The rest are read
from the site's own forms and JavaScript: endpoints and field names are certain, responses are only
what the site's code branches on. See [To be verified](To-Be-Verified) for what that leaves open.

One caution about that count of areas: the preset write was executed as a **deliberate no-op**, so it
proves the endpoint's shape and not its effect. See [the wardrobe](#the-wardrobe--mypage_kisekae_favorite_savephp).

| Area | POST | Body | Details |
|---|---|---|---|
| Title | `ajax/change_mydon_profile.php` | `newTitle`, `_tckt`, `mode=title`, `getStatus` | [Titles and name](Writing-Titles-and-Name) |
| Title pre-check | `ajax/check_ip_title.php` | `mode`, `newTitle` | [Titles and name](Writing-Titles-and-Name) |
| Title parts | `ajax/change_mydon_profile.php` | `newTitle1`, `newTitle2`, `newTitle3`, `_tckt`, `mode=titleparts` — **no `setTitle`, no `getStatus`**. The form's inputs are *named* `newTitle10/11/12`; the handler reads them by **id** and posts them under the ids, so serialising the form sends the wrong names | [Titles and name](Writing-Titles-and-Name) |
| Donder name | `ajax/change_mydon_profile.php` | `mode=name`, `oldName`, `newName`, `_tckt` | [Titles and name](Writing-Titles-and-Name) |
| My Don costume / colours | `ajax/change_mydon.php` | `_tckt`, `color_body/limb/face`, `costume_1…5` | below |
| Costume pre-check | `ajax/check_ip_kisekae.php` | the serialised costume form | below |
| きせかえタンス preset | `ajax/mypage_kisekae_favorite_save.php` | `fav` (`1`\|`2`), `cos1…cos5` — **no `_tckt`**, and `result` comes back as the string `"0"` | [below](#the-wardrobe--mypage_kisekae_favorite_savephp) |
| Game & profile settings | `ajax/mypage_other.php` | the form (25 pairs) plus 7 appended | [Settings](Writing-Settings) |
| 大好きな曲 | `ajax/mypage_song.php` | `song_no`, `bsf`, `_tckt` | [Favourite songs](Writing-Favorite-Songs) |
| お気に入り 30 | `ajax/myfavorite_song.php` | `song_no_1…30`, `_tckt` | [Favourite songs](Writing-Favorite-Songs) |
| Profile comment | unknown — the handler reads the form's own `action` | `comment`, `_tckt` | below, **undocumented until now** |
| Follow / unfollow | `ajax/follow_on.php` / `ajax/follow_off.php` | `taiko_no`, `_tckt` | [Friends](Friends-and-Players) |
| Block / unblock | `ajax/friend_block_on.php` / `ajax/friend_block_off.php` | `taiko_no`, `_tckt` | [Friends](Friends-and-Players) |
| Challenges | `ajax/challenge_send.php`, `ajax/challenge_respond.php`, `ajax/challenge_cancel.php` | see the page | [Competitions](Competitions-and-Challenges) |
| Competitions | `ajax/compe_create.php`, `ajax/compe_entry.php`, `ajax/compe_cancel.php`, `ajax/compe_cancel_create.php` | see the page | [Competitions](Competitions-and-Challenges) |
| Refresh score data | `ajax/update_score.php` (`update_player.php` is dead code — an executed POST answers a plain Apache 404) | `_tckt` | [Refreshing data](Refreshing-Data) |
| Add a card | `card_add.php` | `accessCode`, `_tckt` | [Authentication](Authentication-and-Accounts) |

`battle.js` (on disk since 2026-08-09) names **seven** endpoints, not two: `compe_create`,
`compe_entry`, `compe_cancel`, `compe_cancel_create`, `challenge_send`, `challenge_respond`,
`challenge_cancel`. Their bodies are in that file; none has been executed, and they affect other
people, so they stay uncalled.

The refresh endpoints are listed here deliberately: they take a `_tckt` and cost Hiroba a game-server
call, so they are writes, not reads.

### Where a successful write leaves you

Every one of the profile-shaped handlers ends a success with a navigation to **`mypage_top.php`** —
`titleComp`, `titlepartsComp`, `profileUpdate` (rename), `changeMydon`, `favoriteSongComp`,
`myfavoriteComp`, `mycommentComp`, and `settingComp` (as `window.location`). *Site JS.* The two
exceptions are the refresh handlers, which go to `data.back_url`, and the friend handlers, which go
back to the profile or block list they were clicked from.

That navigation is why `tools/edge-capture/capture-write.mjs` exists: it reads the response body the
moment it lands, because a navigation evicts response bodies from the debugger and the earlier
attempt lost every one of them.

## My Don costume — `ajax/change_mydon.php`

Edit page: `mypage_kisekae.php` (captured as `costume.html`).

| Field | Value |
|---|---|
| `_tckt` | CSRF token |
| `color_body` / `color_limb` / `color_face` | colour ids |
| `costume_1` … `costume_5` | costume ids, in the page's slot order: きぐるみ / あたま / からだ / メイク / ぷちキャラ |

This is one of the two writes where **the body is the form**: `changeMydon` posts
`$(this).serialize()` unchanged, first to the pre-check and then to `ajax/change_mydon.php`. *Site
JS, and an executed write whose recorded body matches.*

### Reading the before-state for free

The page ships its own previous values in **eight `def_*` inputs that sit outside the `<form>`**
(captured: the form spans one region and every `def_*` input starts after its `</form>`). They are
what the site's own リセット button restores from:

| Element | `name` attribute |
|---|---|
| `#def_body` / `#def_limb` / `#def_face` | `body` / `limb` / `face` |
| `#def_costume_1` … `#def_costume_5` | `costume_1` … `costume_5` |

Two consequences. First, **read-before-write is free here** — the snapshot is already on the page, no
second GET needed. Second, the `def_costume_*` inputs carry the **same `name`s** as the live ones, so
a selector like `[name^=costume_]` matches **ten** elements on this page, five of them `def_` copies.
Select by **id**, as the site's own code does. They are outside the form, so `serialize()` is not
affected.

### Where the costume ids are

In the **`name` attribute of the picker's anchors**, not in `src`: `<li><a name="21"><img
src="…ajax-loader_640.gif" srctmp="imgsrc_kisekae.php?cos=21&type=2"></a></li>`. The `src` is a
loading placeholder until the tab is opened; the id appears again in `srctmp`, alongside the slot as
`type=`. The はずす button is `<span class="button purple remove">はずす</span>` — the class attribute
is a **list**, so match `span.remove`, not `class="remove"` — with no `name`, which the handler turns
into `0`. *Captured + site JS.*

The same `cos=` id can appear under more than one `type=`: the captured page has
`cos=21&type=2`, `cos=21&type=3` and `cos=21&type=4`. Costume ids are therefore only meaningful
alongside their slot; do not treat one as a site-wide key. *Captured.*

### The pre-check

`changeMydon` posts the serialised form to **`ajax/check_ip_kisekae.php`** first, which answers
`{"result": true|false}`:

- `false` — plain confirmation, "これにきせかえますか？".
- `true` — the chosen combination contains items that **cannot be combined**, and the site warns
  「組合せできない称号やきせかえが含まれています。OKするとあたらしく選んだもの以外は外れます」 —
  anything not newly chosen will be taken off.

Run the same pre-check rather than skipping to the save, and treat `true` as "this write will drop
other slots". *Site JS for the branch. `false` is executed: the record of 2026-08-09 notes **four**
`{"result":false}` answers — two in the first batch of costume writes and one each paired with the
two writes of the third. `true` has never been seen.* Note that the log's six saves carry only four
recorded pre-checks; the two without one are both **restores**, so "the tool sends the pre-check
ahead of every save" is what the tool is written to do and not something the record shows for every
row.

### The set rule, and when it is applied

きぐるみ is the **set** category: one item that dresses the whole Don. Equipping one takes the other
clothes off. The site states the rule in its own code — `$.checkCostumes` in `js/corner/mydon.js`,
verbatim:

```js
if ($('#costume_' + type).attr('value') == 0) return;
switch (type) {
  case 1:                       // きぐるみ chosen
    $('#costume_2, #costume_3, #costume_4, #costume_5').attr('value', 0);
    break;
  case 2: case 3: case 4: case 5:   // any single piece chosen
    $('#costume_1').attr('value', 0);
    break;
}
```

The slots map to the page's tabs one to one:

| Slot | Tab | Category |
|---|---|---|
| `costume_1` | `#tab-cos-kigu` | きぐるみ — the set |
| `costume_2` | `#tab-cos-head` | あたま |
| `costume_3` | `#tab-cos-body` | からだ |
| `costume_4` | `#tab-cos-make` | メイク |
| `costume_5` | `#tab-cos-acce` | ぷちキャラ |

**`checkCostumes` runs at *pick* time, not at submit time.** It is called from exactly one place —
inside `changeCostume`'s click handler, right after the clicked anchor's id is written into the slot
— and from nowhere in the submit handler. *Site JS: the function is defined once and called once in
`mydon.js`; captured: the costume page's inline script does not call it either, and `resetMydon`
restores the `def_*` values without it.*
That matters more than it sounds: the client rule is a **courtesy applied while you browse**, so a
POST driven directly can carry any combination it likes **in the body** — but the body is not the
outcome. **The server applies the set rule to what it stores regardless of what you send**, and the
next paragraphs are the executed proof. Do not read "the client check is skippable" as "the rule is
skippable".

Two mechanisms, then, not one:

- **The client rule** clears the other slots the moment you pick, so the body the page would have
  sent is already consistent with what the server is going to store.
- **The server rule** is separate, and it **ignores the body**. *Executed 2026-08-09*: a directly
  driven POST set `costume_1` from `0` to `36` (an owned きぐるみ) while carrying
  `costume_2=59&costume_3=68&costume_4=37&costume_5=126` — the four slots' **correct current
  values**, a body `checkCostumes` would never have produced. The server accepted it, and the
  read-back showed `costume_1=36` with all four others at **`0`**, ぷちキャラ included.

**Sending the other slots does not protect them.** This is the sharpest correction on the page. The
rule is not "a write that omits a field clears it" — the fields were sent, at their right values,
and were cleared anyway. There is no body you can construct that keeps them. The only defence is
procedural:

```
snapshot all eight fields  →  write  →  read all eight back  →  write the old values back if needed
```

**The clear fires on *equipping*, not on *writing*.** *Executed*: the restore posted `costume_1=0`
alongside the four original non-zero slots and **cleared nothing** — all five came back to their old
values in a **single POST**. So **undo is one request**, not a two-step dance of unequipping first
and re-dressing after.

The trigger stated here — "**the `costume_1` you post** is non-zero", mirroring `checkCostumes`'s own
`if (value == 0) return;` guard — is **one of two readings the two executed writes cannot separate**.
The other is "`costume_1` *changes* to a non-zero value". Both predict the observed outcomes exactly,
because whenever `costume_1` is already non-zero the other four slots are already `0` and a clear
would be invisible. Nothing turns on which is right, but do not quote it as settled.

What that establishes is the `case 1` direction: a set clears the four pieces, and **ぷちキャラ is
cleared too**, being `costume_5` inside that list.

### The reverse branch is the browser's rule, not the server's

`$.checkCostumes` has a second branch — *any of slots 2–5 chosen zeroes `costume_1`*. **The server
does not have it.** *Executed 2026-08-09*, with `costume_1=36` (an owned きぐるみ) already equipped
and slots 2–5 therefore all `0`:

```
POST ajax/check_ip_kisekae.php   → {"result":false}
POST ajax/change_mydon.php
body: color_body=8&color_limb=8&color_face=8&costume_1=36&costume_2=59&costume_3=0&costume_4=0&costume_5=0
      → {"result":0,"errmsg":"更新しました。","_tckt":""}
```

An independent re-read of all eight fields afterwards: `costume_1` still `36`, `costume_2` still
**`0`**. **Nothing moved.** The server neither zeroed `costume_1` (the client rule's prediction) nor
stored the piece (the naive prediction) — it re-derived the same state it already held, and reported
success.

Three things come out of that, and the middle one is the one to carry away:

- **The server's set rule is one-directional.** "Slot 1 holds a set ⇒ slots 2–5 are `0`" is enforced
  whatever the body says; the converse is a courtesy the page's own script performs while you browse,
  and the endpoint has never heard of it. This is the same regularity as the forward case — the
  server ignores what you send and re-derives — seen from the other side.
- **`result: 0` with 更新しました。 can mean *nothing at all was written*.** This is the **second**
  endpoint on which a request that plainly asked for a change was accepted and did nothing — the
  first being the [favourite folder](Writing-Favorite-Songs) saved without staging. (A third, milder
  form exists at the settings endpoint, where writing the ignored member of a paired field also moves
  zero fields.) Different endpoints, different causes, one indistinguishable response. A success code
  on this site is an acknowledgement that the request was accepted, and nothing more. **Read back.**
- **The pre-check answer is now recorded per write.** An earlier version of this page noted that three
  costume writes had been made while only two `{"result":false}` answers were written down, so
  "`check_ip_kisekae` answered `false` before the きぐるみ write specifically" was not established.
  It is now: the 2026-08-09 log pairs each save with its own pre-check, and the きぐるみ write's
  pre-check answered **`{"result":false}`**.

*Executed on slot 2 only.* Slots 3, 4 and 5 were not tried, and neither was a body naming two pieces
at once.

Colours are untouched by any of this — `color_body` / `color_limb` / `color_face` are separate
fields. *Executed*: a `color_face` `8`→`3` write moved **exactly one field**, with all five costume
slots left alone.

The pre-check is about something else entirely. `check_ip_kisekae` has never answered anything but
`false` — **including immediately before the きぐるみ write that cleared four slots**, which the
2026-08-09 log now records pairwise, save by save. An earlier version of this paragraph said that
could not be established because three writes had been made and only two `false` answers written
down; the later run recorded each pre-check beside its own save, and the answer was `false` every
time. So a `false` pre-check does not stop the set rule from firing, and the pre-check says nothing
about the set rule at all. "IP" reads as *intellectual property*: players report costumes refused with
「ご利用の国・地域では使用できません」, so collaboration items appear to be region-locked and this is
the call that detects it. A UI that wants to warn before the user commits has to apply
`checkCostumes` itself for the set rule, and rely on the pre-check only for the licensing one.

Capture the whole set before writing, verify the whole set after, and treat "the server changed a
field I didn't ask about" as a normal outcome here rather than an anomaly.

Validate that a chosen costume is unlocked, against [rewards](Reading-Rewards), before posting.

### The wardrobe — `mypage_kisekae_favorite_save.php`

Undocumented until now, and absent from every table in this wiki. The costume page's きせかえタンス
button is a `<span class="button purple favorite" href="mypage_kisekae_favorite_save.php">` — a span
carrying an `href`, not an anchor — and the page's inline script navigates it as a **GET carrying the
five current slot values**:

```
mypage_kisekae_favorite_save.php?cos1=<costume_1>&cos2=…&cos3=…&cos4=…&cos5=<costume_5>
```

*Captured, from `costume.html`'s inline script.* Note it takes the **live picker values**, not the
`def_*` ones.

**The `_save` in the name is misleading: that GET is a viewer and stores nothing.** *Captured
2026-08-09* — the URL was fetched carrying the account's own current values, and the page it renders
is きせかえタンス, three panels:

1. 今のきせかえセット — the query string echoed into one preview image,
   `imgsrc_mydon.php?face=8&body=8&limb=8&cos1=…&cos5=…`, and nothing else;
2. preset slot 1 — its own preview, `<a class="button red set" fav="1">登録する</a>` and
   `<a class="button red" href="mypage_kisekae.php?fav=1">きせかえる</a>`;
3. preset slot 2 — the same two buttons with `fav="2"`.

It stored nothing: slot 1's preview still showed the set it already held (`cos5=239`) **after** a GET
carrying `cos5=126`. Neither slot moved.

**The write is a ninth ajax endpoint, and it breaks two site-wide patterns.** From the page's own
inline script, and *executed 2026-08-09*:

```
POST ajax/mypage_kisekae_favorite_save.php
body: fav=1&cos1=0&cos2=59&cos3=68&cos4=37&cos5=239        ← no _tckt
200 application/json
{"result":"0"}
```

| | |
|---|---|
| Body | `fav`, `cos1`…`cos5`. `fav` ∈ {`1`, `2`} — **there are exactly two preset slots** |
| `_tckt` | **none.** This is the only write on the site that takes no token (the title pre-check takes none either, but it is a check, not a write) |
| `result` | the **string `"0"`**, not the number `0`. Every other endpoint returns a number |
| Other codes (*site JS*) | `2`/`3` partial failure, `900`/`901` maintenance |

Both oddities cost a client something. The site's own handler compares `data.result == 0` — loose
equality — so the string passes there; **a client using `===` reads a success as a failure.** And a
client that asserts "every write carries `_tckt`" as an invariant will refuse to build this body.

**What the executed write does and does not prove.** It was deliberately a no-op: slot 1's *own*
current values posted back to slot 1, and the タンス page re-read afterwards was byte-identical to
the one before it apart from the CSP nonce. **A no-op write cannot show that the body's `cos` values
are what gets stored** — "wrote the body" and "wrote nothing" have the same outcome here. What it
does show is that the endpoint answers, takes no token, returns a string, and **did not overwrite
slot 1 with the set currently being worn** (`cos5=126`), which was the plausible failure mode.

Slot 2 was left alone on purpose: it is empty, and nothing on the site is known to empty a slot
again, so writing to it is a change that cannot be undone.

**Applying a stored set is `mypage_kisekae.php?fav=<1|2>`** — a plain GET navigation, from the page's
own buttons. That answers this wiki's old "how is a stored set applied back" question. *Not fetched:*
it is a **state-changing GET** — it would redress the Don — and it was left alone for the same reason
the wardrobe write was kept to a no-op.

## Profile comment — undocumented, endpoint unknown

`mydon.js` carries a whole write this wiki has never listed: `mycommentComp`.

| | |
|---|---|
| Form | `form[name="comment"]` — the handler walks up to it with `.parents()` |
| Body | `{comment, _tckt}` — read from `#comment` and `#_tckt` inside that form |
| POST target | **`$formObj.attr('action')`** — the form's own action, so the endpoint URL is whatever that page ships |
| Method | `$formObj.attr('method')` |

*Site JS.* The form is **not** on the captured my-page, and the endpoint URL is unknown — the handler
reads it off the form's own `action`, and no capture has the form.

**The page that would host it is gone.** My page's inline script still binds
`$(".mycommentButton").click(… location.href = 'mypage_comment.php')`, and `mydon.js` still carries
the handler, but `mypage_comment.php` answered 指定されたページは存在しません when it was opened in a
live session ([page map](Page-Map)). So both halves of the feature still ship and neither has
anything behind it. Do not plan a fetch to close this — it has already been tried.

Result codes, from `mycommentComp` (*site JS*, none observed):

| `result` | The site's message |
|---|---|
| `0` | 設定を更新しました。 → navigates to `mypage_top.php` |
| `1` | コメントが長すぎます。 |
| `2` | コメントに利用できない文字列が含まれています。 |
| `705` | Stale page — reload for a fresh `_tckt` |
| `901` | Maintenance |

## What a captured write actually looks like

**Nineteen distinct request/response shapes** across ten URLs have been executed against a real
account and recorded — the seventeen rows below, of which the `ajax/mypage_other.php` row carries
three (`result: 0` with the appended fields, `600` without them, and `25` for a field combination the
server rejects). That is a count of *distinct shapes*, not of requests: `ajax/mypage_other.php` was
sent more than twenty times on 2026-08-09 alone, `ajax/mypage_song.php` three times and
`ajax/check_ip_kisekae.php` more than once, each with an already-listed shape, so far more requests
were made than there are rows.

Request bodies are `application/x-www-form-urlencoded`. **Responses are not all JSON.** Seventeen of
the nineteen shapes are `application/json`; two are `text/html`, and those two are the whole reason
this page says to check the content type:

| | Status | Content type |
|---|---|---|
| Endpoint missing (`update_player.php`) | **404** | `text/html; charset=iso-8859-1` |
| Endpoint refusing (no `X-Requested-With`) | **200** | `text/html; charset=utf-8` |

**Status catches neither reliably; content type catches both.** One rejection is HTML at a non-200
status, the other is HTML at 200 — a client keyed on `status === 200` calls the first a failure and
the second a success, and is wrong twice. Tokens, names and card numbers are redacted here; field
names are not.

| Endpoint | Body sent | Response |
|---|---|---|
| `ajax/update_score.php` | `_tckt=<32>` | `{"result":0,"back_url":"https://donderhiroba.jp/score_list.php?genre=1"}` |
| `ajax/update_score.php`, **no `X-Requested-With`** | `_tckt=<32>` | **200 `text/html; charset=utf-8`, 2296 bytes** — the site's error shell, `<h1>エラー</h1>` + bare table, リクエストされたページは存在しません, no `#login_form`. Not JSON, and the endpoint's handler was never reached — inferred from the shell, see above |
| `ajax/update_player.php` | `_tckt=<32>` | **404 `text/html; charset=iso-8859-1`, 220 bytes** — a plain Apache `<h1>Not Found</h1>`, not the site's shell. The endpoint does not exist |
| `ajax/check_ip_kisekae.php` | the whole costume field set | `{"result":false}` |
| `ajax/change_mydon.php` | `_tckt`, `color_body/limb/face`, `costume_1…5` | `{"result":0,"errmsg":"更新しました。","_tckt":""}` |
| `ajax/check_ip_title.php` | `mode=title&newTitle=791` | `{"result":false}` |
| `ajax/change_mydon_profile.php` | `_tckt`, `mode=title`, `getStatus=1`, `newTitle=791` | `{"result":0,"mode":"title","detail":{"value":791,"value_name":"電脳神化 Ver.3.0","_tckt":""},"err_reason":0,"err_message":""}` |
| `ajax/change_mydon_profile.php`, **`mode=titleparts`** | `newTitle1`, `newTitle2`, `newTitle3`, `_tckt`, `mode=titleparts` — **no `setTitle`, no `getStatus`** | `{"result":0,"mode":"titleparts","detail":{"value":"","value_name":"<the composed title>","_tckt":""},"err_reason":0,"err_message":""}` — note `detail.value` is the **empty string**, where `mode=title` returns a number ([titles and name](Writing-Titles-and-Name)) |
| `ajax/change_mydon_profile.php`, **`mode=titleparts` clearing** | all three slots `0` | the same shape with `"value_name":""` — my page's title goes blank |
| `ajax/change_mydon_profile.php`, **`mode=titleparts` refused** | `newTitle1=<a part id the account does not own>`, the other two `0` | `{"result":5,"mode":"titleparts","detail":{"value":"","value_name":"","_tckt":""},"err_reason":0,"err_message":""}` — **`detail` is the same empty shape a success returns**, and `err_message` is empty, so only `result` says it failed. Nothing changed and nothing needed restoring |
| `ajax/change_mydon_profile.php` | `_tckt`, `mode=name`, `oldName`, `newName` | `{"result":0,"mode":"name","detail":{"value":"<new name>","value_name":"<new name>","_tckt":"<fresh 32>"},…}` |
| `ajax/change_mydon_profile.php`, **`mode=name` refused** | the same four fields, a name the filter dislikes | `{"result":1,"mode":"name","detail":{"value":"<the rejected name>","value_name":"<the same>","_tckt":""},"err_reason":0,"err_message":"不適切用語は使用できません"}` — the one place on this endpoint where `err_message` carries text |
| `ajax/mypage_kisekae_favorite_save.php` | `fav=1&cos1=…&cos5=…` — **no `_tckt`** | `{"result":"0"}` — the `result` is a **string**, unique on this site |
| `ajax/myfavorite_song.php` | `_tckt`, `song_no_1…30` (after staging) | `{"result":0,"errmsg":"更新しました。"}` |
| `ajax/mypage_song.php` | `song_no=1383&bsf=0&_tckt=<32>` — **no staging needed** | `{"result":0}` — the site alerts 設定を更新しました。and goes to `mypage_top.php` |
| `ajax/mypage_song.php`, clearing | `song_no=&bsf=&_tckt=<32>` — **no `song_del=1` needed** | the same; my page then reads 未設定 |
| `ajax/mypage_other.php` | the form **plus** appended fields (see [settings](Writing-Settings)) | `{"result":0,"errmsg":""}` — `{"result":600,"errmsg":"パラメータが不正です。"}` without them — and `{"result":25,"errmsg":"不明な値が設定されています。再度設定してください。"}` for a field combination the server refuses |

Nine lessons came out of doing it, each of which would have been a bug in this project:

- **`result: 0` does not mean the value was written**, and this is now the most-repeated finding on
  the page. Three separate causes have produced it:
  - the favourite-folder save answers 更新しました whether or not the slots were staged first
    ([favourite songs](Writing-Favorite-Songs));
  - a costume body the server's own set rule contradicts is accepted with 更新しました and
    [changes nothing](#the-reverse-branch-is-the-browsers-rule-not-the-servers);
  - the settings endpoint accepts a write of the member of a pair it does not read, and moves zero
    fields ([settings](Writing-Settings)).

  Three endpoints, three mechanisms, one indistinguishable response. **Read back.**
- **Read back through the parameter that loads current state.** `favorite_song_select.php` opens
  empty — a "choose a new set" form — unless you ask for `?init=1`, which fills it with the saved
  folder and its ids. Reading the bare URL back makes every save look like a failure. Getting this
  wrong cost a real folder: a save that looked like a no-op had in fact replaced nine songs with one,
  and restoring it meant recovering titles from a screenshot.
- **A write can need a prior step.** That folder is saved in two moves — a `session_flg=1` GET per
  slot, then the POST. Nothing in the POST's field list hints at it.
- **The body is not the form** — for five of the seven writes; see the table above. Serialising the
  settings form and posting it returns `result: 600`; the page's handler appends two fields that are
  not in the form and repeats five that are. Read the submit handler, not just the markup, for
  **every** endpoint: **five of the nine executed areas** turned out to need something the form does
  not show — the folder (staging GETs), the settings (appended and repeated fields), the title (the
  one field that matters has no `name` at all), the title parts (inputs named `newTitle10/11/12`,
  posted as `newTitle1/2/3`), and 大好きな曲's 解除 (which the page's own script makes look like a
  one-step clear and which still needs the save).
- **A write can change fields you did not ask it to, and sending them does not save them.** Setting
  `costume_1` while posting `costume_2…5` at their **correct current values** came back with all four
  reset to `0`. The server does not read those fields as instructions; it re-derives them. Read back
  the **whole** field set after a write, not just the field you meant to change, keep the whole
  previous set, and expect to have to write it back.
- **Not every answer is JSON, and not every failure has a failing status.** The two `text/html`
  responses above are both rejections, at 404 and at 200. Branch on the content type first, parse
  second.
- **A field name from a form is not the field name the server wants.** The title endpoint takes
  `newTitle`; the `setTitle` in the form is a button state that is never posted. Posting it returns
  a validation-shaped error that points at the wrong thing. The title-parts form does the same in
  reverse — inputs named `newTitle10/11/12`, read and posted under other names, because the handler
  goes by **id**. Read the handler; the markup lies.
- **The write conventions have exceptions, and one endpoint breaks two at once.**
  `ajax/mypage_kisekae_favorite_save.php` takes **no `_tckt`** and answers with `result` as the
  **string `"0"`**. A client that asserts "every write carries a token" cannot build the body, and one
  that tests `data.result === 0` reads its success as a failure. The site's own script gets away with
  `==`. Do not code the pattern as an invariant.
- **A refusal can be shaped exactly like a success.** `mode=titleparts` refusing an unowned part
  answers `result: 5` with `detail` in the *same* empty shape a successful clear returns, and with
  `err_reason: 0` and `err_message: ""`. Nothing but the number distinguishes them, and the number
  has no text to go with it — the wording lives in the site's JavaScript, so a client must carry its
  own message table.

## Result codes are per endpoint

**There is no site-wide result table, and the same number means different things at different
endpoints.** Everything below is *site JS* unless a row says otherwise: these are the codes the
site's own handler branches on. **Only `0`, `1`, `5`, `25` and `600` have ever been observed coming
back** — `25` at the settings endpoint and `5` at `mode=titleparts`, both first seen on 2026-08-09.
Every other number on this page is a branch label in `js/corner/*.js` that nobody has watched arrive.

`1` alone means "no title selected" at the title endpoint, "a validation rejection carrying
`err_message`" at the rename endpoint, "this song is not unlocked" at 大好きな曲, "the comment is too
long" at the comment endpoint, and "one of twenty-two undifferentiated errors" at the settings
endpoint. Never carry one endpoint's table to another.

**Rename — `profileUpdate` in `dialog.js`** (`mode=name`). `dialog.js` also routes a *title* dialog
through this same function, and its `result` handling special-cases `data.mode == 'title'` — but no
captured page ships that dialog (my page has a `#renameFormArea` and no `#titleFormArea`), so on
today's site this table is the rename's:

| `result` | Meaning |
|---|---|
| `0` | Saved |
| `3` | Saved in the database, **but the game-server sync failed** — the site tells the user to set it again |
| `1` | Input rejected; `err_message` holds the reason and is rendered into the dialog's `.errorArea` (**observed**: 不適切用語は使用できません) |
| `2` | Database update failed — 変更に失敗しました |
| `705` | Stale page — re-GET for a fresh `_tckt`, do not retry the same POST |
| `900` / `901` | Maintenance |

**Title — `titleComp` in `title.js`** (`mode=title`). Eight codes, and **there is no `2`**:

| `result` | Meaning |
|---|---|
| `0` | 設定を更新しました |
| `3` | Saved, but the game-server sync failed |
| `1` | 称号が選択されていません (**observed**, by posting `setTitle` instead of `newTitle`) |
| `5` | 選択した称号は獲得していません |
| `6` | Generic error, choose again |
| `705` | Stale page |
| `900` / `901` | Maintenance |

**Title parts — `titlepartsComp` in `title_parts.js`**, which is the file that page actually loads and
which has been on disk since 2026-08-09. The same eight codes as the title write:
`0`, `3`, `1` 称号**が**選択されていません — the same wording as the title endpoint, *not*
称号パーツが…, which an earlier version of this page had — `5` 選択した称号パーツは獲得していません,
`6`, `705`, `900`/`901`. Only `5` is worded for parts. This was the weakest claim on the page until
that file was read; it is now among the better-evidenced ones — **`0` is observed** twice on
2026-08-09 (composing a title from three slots, and clearing it with all three at `0`) and **`5` is
observed once**, by posting a part id the account does not own. The response is the profile-endpoint
shape (`mode`, `detail`, `err_reason`, `err_message`), not the `errmsg` shape — and on the `5` branch
`err_reason` is `0` and `err_message` is `""`, so the client must supply the wording itself. The
other **six** codes remain site JS. See
[titles and name](Writing-Titles-and-Name) for what `detail` carries and why a composed title cannot
be restored through `mode=title`.

**Settings — `settingComp` in `setting.js`.** The handler branches on **twenty-two** codes —
`1`–`14`, `24`, `25`, `26`, `600`, `705`, `900`, `901`, `999` — and **treats every one of them
identically**, alerting `data.errmsg`. Anything else falls through to a generic 失敗しました。 So for
this endpoint **`errmsg` is the contract**, not the number:

| `result` | Meaning |
|---|---|
| `0` | Saved — the site alerts a fixed 設定を更新しました。and navigates, ignoring `errmsg` (**observed**: `errmsg` came back empty) |
| any of the 22 | Show `errmsg`. Two are now **observed**: `600` パラメータが不正です。and `25` 不明な値が設定されています。再度設定してください。 |
| anything else | The site gives up with 失敗しました。 |

`25` is worth its own note, because it is a different *kind* of rejection from `600`. `600` is what a
malformed body gets — the wrong field set. `25` is what a **well-formed body with an illegal
combination** gets: this endpoint validates fields against each other, not only one at a time, so a
hand-built body can be refused for a pair that disagrees even when every field is individually a
legal value. See [settings](Writing-Settings) for which pair, and for the executed sequence that
turned the same value from refused into accepted.

**大好きな曲 — `favoriteSongComp` in `mydon.js`.** Five branches, and `1` here is about unlocking:

| `result` | Meaning |
|---|---|
| `0` | 設定を更新しました (**observed**, three times) |
| `1` | この曲はまだ開放されていないため、設定できません — the song is **not unlocked** |
| `2` | 楽曲が公開されていません — the song is not published |
| `705` | Stale page |
| `901` | Maintenance |

**お気に入り folder — `myfavoriteComp` in `mydon.js`.** No codes at all: the handler alerts
`data.errmsg` either way and only branches on `0` to decide whether to navigate. `{"result":0,
"errmsg":"更新しました。"}` is the observed success — and, as above, it is also the observed response
to a save that wrote nothing.

**Costume — `changeMydon` in `mydon.js`.** `0` navigates; **any** value in `1`–`999` alerts
`errmsg` and re-seeds the page's `#_tckt` from `data._tckt`. So the handler *expects* a fresh token
on failure — that is the client's assumption, not an observed response, because no costume write has
ever failed. **Update 2026-09-28 — one has now:** the app's first own save (a single colour, from the desktop
app's Node fetch) answered `705` with `更新に失敗しました。再度画面の読み込みを行ってください。` and
changed nothing, although its pre-check had answered `{"result":false}`. The token had come from
`mypage_kisekae.php`, and **`mypage_top.php` was read in between**. *Inferred, not yet proved:* rendering
a page with a `_tckt` form issues the session a new token and voids the earlier one, so the token must
come from the **last page read before the posts**. Every browser-executed write had nothing in between.
The app now reads any cross-check page before the editor. **Then, 2026-09-27 12:11 UTC (21:11 JST):** in that order
(my page, editor, pre-check, save, read-back) two app-sent saves applied — `color_limb` 8→17 and back —
each read back with only that field moved; so a POST from a non-browser client **is** honoured when its
token came from the last page read. One attempt in between (11:54 UTC) answered `0`/更新しました。 and
moved nothing, with the fixed order already in place; it was not recorded request by request, and
**its cause is unknown** — keep reading back. The one thing observed is the success shape, which carries `"_tckt":""`. Treat an empty
`_tckt` as "go and get a new one".

**Refresh — `UpdateScore` in `update.js`:** `0` (navigate to `data.back_url`), `705`, `901`.

Across all of them, only `0` is a clean success, and `3` — where it exists — is the trap: the value
is in Hiroba but not in the game, so a read-back of the web page would agree while the arcade still
disagrees. Surface it to the user as a partial success.

## Safety rules for writes

- Validate the target is legal (owned title, unlocked costume, a value from the option list)
  **before** any POST.
- Read back after every write, **on the page that displays the saved state** — which is often not the
  edit page. Treat "not changed on read-back" as a failure, not a success, and `result: 3` as partial.
- Store the previous value — the whole field set, where the form posts all of it — so every write is
  undoable. At the costume endpoint this is not a precaution but the **only** mechanism: the server
  clears the other slots whatever the body says, and the snapshot is what puts them back.
- **Check the content type of every response before parsing it.** Two executed rejections came back
  as HTML, one of them at status 200.
- No blind retry. One POST per intended change.
- **Expect a daily window in which most of these are refused.** *Captured*, `other-faq.html`:
  定期メンテナンス runs **AM 5:00–AM 7:00 JST every day**. The FAQ says two different things about it,
  and only the narrower one has been quoted here before:
  - the broad one — 「メンテナンス中はドンだーひろばをご利用できませんので、あらかじめご了承ください。」,
    *the whole site* is unusable in the window;
  - the itemised one — a list of operations that 「この時間は下記の操作ができません」: 対戦申し込みの承諾,
    フレンド設定, マイどんの ドンだーネーム設定 / カラー編集 / きせかえ / 称号編集, お気に入り曲の設定,
    大会を作る, 大会に参加する.

  The list plainly covers the rename, the costume, the title and the **お気に入り folder**. It does
  **not** name 大好きな曲 — this wiki insists elsewhere that お気に入り曲 and 大好きな曲 are separate
  features, so reading the list as covering both is an inference, not the FAQ's word. And
  その他設定・編集 being absent from the list is **not** evidence that `ajax/mypage_other.php` keeps
  working, because the broad sentence says nothing on the site does. No response from inside the
  window has ever been seen, so what any of these endpoints actually return then (`900` / `901` are
  the JS's guesses) is unknown. One GET of any page between 05:00 and 07:00 JST would settle what the
  window looks like without writing anything.
- Do each first-time write only with the user's explicit consent.
- Writes that touch other players (follow, block, challenge) happen only on a direct user action,
  never as part of a sync.
