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
`mypage_top.php`. That is seven pages, not the whole site; the friend and competition forms are read
from JavaScript and are unexecuted. Do **not** blindly retry a POST — a duplicate submit can
double-apply. Keep the rate conservative.

**Send `X-Requested-With: XMLHttpRequest`.** Without it the ajax endpoints answer **HTTP 200 with an
HTML error page** — `エラー / リクエストされたページは存在しません` — instead of JSON. A client that
checks only the status code will read a success that never happened, and a JSON parser will throw on
markup. Check the content type, not the status. *Live-session, no artifact kept*: the comparison was
made while logged in and nothing on disk records the response body, so **which** endpoints were tried
that way, and whether every ajax endpoint behaves so, is not recoverable from the evidence. The
project treats it as settled and every client here sends the header. `tools/edge-capture/poke-ajax.mjs`
keeps a `no-xrw` flag for exactly this comparison — but it POSTs for real, so re-establishing this
means picking an endpoint whose write you are willing to make, and keeping the response this time.

## Is the body the form?

This is the single most useful fact for implementing any of these, and none of it is visible in the
markup. **For exactly two of the seven executed-or-captured writes the POST body is the serialised
form. For the other
five it is a field set the page's own handler assembles by hand**, and serialising the form instead
will send the wrong thing.

| Write | Body is the form? | What the handler actually does | Source |
|---|---|---|---|
| My Don costume | **Yes** | `changeMydon` posts `$(this).serialize()` unchanged, to the pre-check and then to the save | `mydon.js` |
| Donder name (rename) | **Yes** | `profileUpdate` posts `$(this).serialize()` | `dialog.js` |
| Title | No | `titleComp` builds `{newTitle, _tckt, mode, getStatus}` — and `#newTitle` **has no `name` attribute**, so serialising the form would omit the only field that matters | `title.js` + captured `title-edit.html` |
| Title parts | No | the handler reads the three slots **by id** and posts them under different names | see [titles and name](Writing-Titles-and-Name) |
| Settings | No | `settingComp` posts `serialize()` **plus** two fields the form does not contain and five it repeats | `setting.js` |
| 大好きな曲 | No | `favoriteSongComp` builds `{song_no, bsf, _tckt}` from three ids | `mydon.js` |
| お気に入り folder | No | `myfavoriteComp` reads `#song_no_1` … `#song_no_30` by id and builds a 31-key object | `mydon.js` |

All seven rows are read from site JS. The two **Yes** rows are the only places where "serialise the
form and post it" is a correct implementation; everywhere else, read the handler.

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

Seven **areas** have been executed and captured — the refresh, the favourite folder, the costume,
the title, the settings, the rename, and 大好きな曲 — across **eight distinct endpoints** and
**eleven recorded request/response shapes** over ten rows (the table further down lists them). The rest are read
from the site's own forms and JavaScript: endpoints and field names are certain, responses are only
what the site's code branches on. See [To be verified](To-Be-Verified) for what that leaves open.

| Area | POST | Body | Details |
|---|---|---|---|
| Title | `ajax/change_mydon_profile.php` | `newTitle`, `_tckt`, `mode=title`, `getStatus` | [Titles and name](Writing-Titles-and-Name) |
| Title pre-check | `ajax/check_ip_title.php` | `mode`, `newTitle` | [Titles and name](Writing-Titles-and-Name) |
| Title parts | `ajax/change_mydon_profile.php` | `newTitle1`, `newTitle2`, `newTitle3`, `_tckt`, `mode=titleparts` — **no `setTitle`, no `getStatus`**. The form's inputs are *named* `newTitle10/11/12`; the handler reads them by **id** and posts them under the ids, so serialising the form sends the wrong names | [Titles and name](Writing-Titles-and-Name) |
| Donder name | `ajax/change_mydon_profile.php` | `mode=name`, `oldName`, `newName`, `_tckt` | [Titles and name](Writing-Titles-and-Name) |
| My Don costume / colours | `ajax/change_mydon.php` | `_tckt`, `color_body/limb/face`, `costume_1…5` | below |
| Costume pre-check | `ajax/check_ip_kisekae.php` | the serialised costume form | below |
| Game & profile settings | `ajax/mypage_other.php` | the form (25 pairs) plus 7 appended | [Settings](Writing-Settings) |
| 大好きな曲 | `ajax/mypage_song.php` | `song_no`, `bsf`, `_tckt` | [Favourite songs](Writing-Favorite-Songs) |
| お気に入り 30 | `ajax/myfavorite_song.php` | `song_no_1…30`, `_tckt` | [Favourite songs](Writing-Favorite-Songs) |
| Profile comment | unknown — the handler reads the form's own `action` | `comment`, `_tckt` | below, **undocumented until now** |
| Follow / unfollow | `ajax/follow_on.php` / `ajax/follow_off.php` | `taiko_no`, `_tckt` | [Friends](Friends-and-Players) |
| Block / unblock | `ajax/friend_block_on.php` / `ajax/friend_block_off.php` | `taiko_no`, `_tckt` | [Friends](Friends-and-Players) |
| Challenges | `ajax/challenge_send.php`, `ajax/challenge_respond.php`, `ajax/challenge_cancel.php` | see the page | [Competitions](Competitions-and-Challenges) |
| Competitions | `ajax/compe_create.php`, `ajax/compe_entry.php`, `ajax/compe_cancel.php`, `ajax/compe_cancel_create.php` | see the page | [Competitions](Competitions-and-Challenges) |
| Refresh score data | `ajax/update_score.php` (`update_player.php` is dead code — reported 404, response never logged) | `_tckt` | [Refreshing data](Refreshing-Data) |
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
other slots". *Site JS for the branch; executed for the `false` case, twice.*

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
That matters more than it sounds: it means the rule is a **client-side courtesy applied while you
browse**, and a POST driven directly can carry any combination it likes straight to the server.

Two mechanisms, then, not one:

- **The client rule** clears the other slots the moment you pick, so the body you would have sent
  from the page is already consistent.
- **The server rule** is separate and stricter than the body it was given. Executed: a directly
  driven POST setting `costume_1=36` while carrying `costume_2…5` **unchanged** (`59/68/37/126`) —
  a body `checkCostumes` would never have produced — was accepted, and the read-back came back with
  all four at `0`, ぷちキャラ included. The server applied the set rule itself.

So it cuts both ways: a set clears the four pieces, and any piece clears the set — and **ぷちキャラ
is cleared too**, being `costume_5` inside the `case 1` list. If the arcade treats a petit chara as
compatible with a set, the web does not.

Colours are untouched by any of this — `color_body` / `color_limb` / `color_face` are separate
fields, and a colour-only write leaves all five costume slots alone (executed).

The pre-check is about something else entirely. `check_ip_kisekae` answered `false` in both writes,
and "IP" reads as *intellectual property*: players report costumes refused with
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
`def_*` ones, and note the `_save` in its name: a GET that carries state and is called "save" should
be treated as a possible **write** until proven otherwise. The page itself has never been fetched,
so what it renders, whether it stores a preset on that GET, and how a stored set is applied back are
all unknown.

Settling it needs a deliberate, consented request, and **it is not a free one.** Passing the
account's *current* values cannot change what the Don is wearing — nothing here touches
`ajax/change_mydon.php` — but if the URL does what its name says, it will still add a wardrobe entry,
and this project has no way to read the wardrobe back or delete from it. So: treat it as a write,
ask first, and expect to leave a preset behind.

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

**Eleven distinct request/response shapes** across eight endpoints have been executed against a real
account and recorded — the ten rows below, plus a second shape at `ajax/mypage_other.php` (a
`result: 0` with the appended fields and a `600` without them). That is a count of *distinct shapes*,
not of requests: `ajax/mypage_song.php` was sent three times and `ajax/check_ip_kisekae.php` twice,
each time with the same shape, so more requests were made than there are rows.
Request bodies are `application/x-www-form-urlencoded`; every response came back
`application/json`. Tokens and names are redacted here; field names are not.

| Endpoint | Body sent | Response |
|---|---|---|
| `ajax/update_score.php` | `_tckt=<32>` | `{"result":0,"back_url":"https://donderhiroba.jp/score_list.php?genre=1"}` |
| `ajax/check_ip_kisekae.php` | the whole costume field set | `{"result":false}` |
| `ajax/change_mydon.php` | `_tckt`, `color_body/limb/face`, `costume_1…5` | `{"result":0,"errmsg":"更新しました。","_tckt":""}` |
| `ajax/check_ip_title.php` | `mode=title&newTitle=791` | `{"result":false}` |
| `ajax/change_mydon_profile.php` | `_tckt`, `mode=title`, `getStatus=1`, `newTitle=791` | `{"result":0,"mode":"title","detail":{"value":791,"value_name":"電脳神化 Ver.3.0","_tckt":""},"err_reason":0,"err_message":""}` |
| `ajax/myfavorite_song.php` | `_tckt`, `song_no_1…30` (after staging) | `{"result":0,"errmsg":"更新しました。"}` |
| `ajax/mypage_song.php` | `song_no=1383&bsf=0&_tckt=<32>` — **no staging needed** | `{"result":0}` — the site alerts 設定を更新しました。and goes to `mypage_top.php` |
| `ajax/mypage_song.php`, clearing | `song_no=&bsf=&_tckt=<32>` — **no `song_del=1` needed** | the same; my page then reads 未設定 |
| `ajax/mypage_other.php` | the form **plus** appended fields (see [settings](Writing-Settings)) | `{"result":0,"errmsg":""}` — and `{"result":600,"errmsg":"パラメータが不正です。"}` without them |
| `ajax/change_mydon_profile.php` | `_tckt`, `mode=name`, `oldName`, `newName` | `{"result":0,"mode":"name","detail":{"value":"<new name>","value_name":"<new name>","_tckt":"<fresh 32>"},…}` |

Six lessons came out of doing it, each of which would have been a bug in this project:

- **`result: 0` does not mean the value was written.** The favourite-folder save returns success
  whether or not the slots were staged first. Sent without staging, it changes nothing and still
  answers 更新しました — see [favourite songs](Writing-Favorite-Songs).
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
  **every** endpoint: **four of the seven executed areas** turned out to need something the form does
  not show — the folder (staging GETs), the settings (appended and repeated fields), the title (the
  one field that matters has no `name` at all), and 大好きな曲's 解除 (which the page's own script
  makes look like a one-step clear and which still needs the save).
- **A write can change fields you did not ask it to.** Setting `costume_1` while posting the other
  four slots unchanged came back with `costume_2…5` reset to `0`. Read back the **whole** field set
  after a write, not just the field you meant to change, and keep the whole previous set for undo.
- **A field name from a form is not the field name the server wants.** The title endpoint takes
  `newTitle`; the `setTitle` in the form is a button state that is never posted. Posting it returns
  a validation-shaped error that points at the wrong thing. The title-parts form does the same in
  reverse — inputs named `newTitle10/11/12`, read and posted under other names, because the handler
  goes by **id**. Read the handler; the markup lies.

## Result codes are per endpoint

**There is no site-wide result table, and the same number means different things at different
endpoints.** Everything below is *site JS* unless a row says otherwise: these are the codes the
site's own handler branches on. Only `0`, `1` and `600` have ever been observed coming back.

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
that file was read; it is now among the better-evidenced ones.

**Settings — `settingComp` in `setting.js`.** The handler branches on **twenty-two** codes —
`1`–`14`, `24`, `25`, `26`, `600`, `705`, `900`, `901`, `999` — and **treats every one of them
identically**, alerting `data.errmsg`. Anything else falls through to a generic 失敗しました。 So for
this endpoint **`errmsg` is the contract**, not the number:

| `result` | Meaning |
|---|---|
| `0` | Saved — the site alerts a fixed 設定を更新しました。and navigates, ignoring `errmsg` (**observed**: `errmsg` came back empty) |
| any of the 22 | Show `errmsg`. The only one observed is `600` パラメータが不正です。 |
| anything else | The site gives up with 失敗しました。 |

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
ever failed. The one thing observed is the success shape, which carries `"_tckt":""`. Treat an empty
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
  undoable.
- No blind retry. One POST per intended change.
- **Expect a daily window in which most of these are refused.** *Captured*, `other-faq.html`:
  定期メンテナンス runs **AM 5:00–AM 7:00 JST every day**, and the FAQ names what cannot be done then
  — 対戦申し込みの承諾, フレンド設定, マイどんの ドンだーネーム設定 / カラー編集 / きせかえ / 称号編集,
  お気に入り曲の設定, 大会を作る, 大会に参加する. That covers the rename, the costume, the title and
  both favourite writes. その他設定・編集 is **not** on the list; whether `ajax/mypage_other.php`
  answers normally in the window is unobserved. No response from inside the window has ever been
  seen, so what the endpoints actually return then (`900` / `901` are the JS's guesses) is unknown.
- Do each first-time write only with the user's explicit consent.
- Writes that touch other players (follow, block, challenge) happen only on a direct user action,
  never as part of a sync.
