# Writing: game and profile settings

その他設定・編集 — `mypage_other_setting.php`. One form, one POST. It is the single most useful write
on Hiroba, because it holds the **defaults the arcade applies to your next play**: speed, doron,
abekobe, random, note position, voice, drum tone. Changing those from a phone or a CLI instead of the
arcade menu is most of the reason this project exists.

Edit page: `mypage_other_setting.php` (GET, carries `_tckt`), captured 2026-08-09 as `settings.html`.
POST target: `ajax/mypage_other.php`. Follow the [project write rule](Writing-Data) — the handler
posts **every** field, so read the current values first and change only the one you mean to.

Evidence classes on this page follow [Writing data](Writing-Data#how-to-read-a-claim-on-this-page):
*executed* > *captured* > *live-session* > *site JS*.

## The body is not the form

Serialising the form is **not enough**; it comes back
`{"result":600,"errmsg":"パラメータが不正です。"}` (*executed* — but before the write log started, so
**`600` is the part on record and the `errmsg` string is not**: the 2026-08-09 log lists 600 among
the codes actually seen without quoting a body, and the message here matches the site's own
parameter-error page word for word, which is corroboration rather than a capture). `settingComp`, in
`js/corner/setting.js`, appends two fields the serialised form cannot supply and repeats five that
it does. "Cannot supply" is exact and worth pausing on: `disp_level_self` **is** in the form's
markup — four radios — but they sit inside the commented-out ◆ベストスコア表示 block, so nothing is
checked and `serialize()` emits nothing for them. `disp_level_chassis` genuinely has no control
anywhere. Two different reasons, one appended field each:

```
body = <the form serialised>
     + "&disp_level_self=0"      // when select[name=pull_chassis]            != 1
     + "&disp_level_chassis=0"   // when select[name=pull_disp_level_chassis] != 1
     + "&op1=…&op2=…&op3=…&op4=…&notes_position=…"   // again, after the serialised copy
```

*Captured*: the form today serialises **25 name/value pairs over 24 distinct names** (see below —
`default_tone_setting` appears twice). The handler adds 7 more, so the body is 32 pairs. The five
repeats are sent twice and the server is content with that: a verified write did exactly this and
returned `{"result":0,"errmsg":""}` (*executed*).

(A snapshot taken with `tools/edge-capture/settings-write.mjs` reports **24 pairs over 23 names**
instead. Same form, one pair fewer: the tool drops `_tckt`, which is session material and never goes
to disk. The two numbers are not a disagreement.)

There is no way to derive this from the form alone. If a settings write ever starts returning `600`,
compare against `settingComp` before assuming a field changed.

### The two appended fields are now dead names

*Captured, and this is new.* Neither condition above can be false on today's page, because neither
select exists:

- **`pull_chassis` and `disp_level_self` are inside an HTML comment.** The whole ◆ベストスコア表示
  block — the heading, the `pull_chassis` select and the four `disp_level_self` radios — sits between
  `<!--` and `-->` in the served markup. Not conditional rendering, not per-account, not a template
  branch: the site commented the block out and left the inline script that wires it in place.
- **`disp_level_chassis` and `pull_disp_level_chassis` are not in the page at all**, commented or
  otherwise. The only occurrences of the string are the two `pull_disp_level_chassis` references in
  the inline script's own dead visibility handler (which targets an element, `#level2`, that also
  does not exist). `setting.js` reads both names; neither has a control.

So `formObj.find('select[name=…]').val()` is `undefined` for both pulls, `undefined != 1`, and the
handler appends `&disp_level_self=0&disp_level_chassis=0` — **on today's page, always**, because the
condition that would suppress them can no longer be met. Keep sending them; they are part of a body
the server has accepted.

**`pull_chassis` is not required.** *Executed 2026-08-09*: several writes were posted from today's
page, whose body cannot contain a `pull_chassis` key at all, and they were accepted —
`{"result":0,"errmsg":""}`. The only rejection among them was a `25` for a value the server
disliked, never a complaint about the body's shape. The two appended `disp_level_*=0` fields are
sufficient on their own; nothing has to be invented to stand in for the commented-out block, and the
first write from today's page is no longer an experiment — it has been made.

For the record only: the write that first established this contract ran on 2026-07-25, when the
◆ベストスコア block was still rendered, so **its body did carry a `pull_chassis` key**. It almost
certainly did not carry a `disp_level_self` pair from the form — `serialize()` emits a radio group
only when one is checked, and in the markup that survives none of the four radios carries `checked` —
so July's body and today's most likely differ by exactly that one key. The July markup is not on
disk, so that stays a reconstruction; it no longer decides anything.

## What the page's inline script actually does

The old text here said the inline script "only wires visibility". *Captured*: it does four things,
and the difference matters when you build a body by hand.

1. **Visibility.** `#pull_chassis` → `#level`, `#pull_disp_level_chassis` → `#level2`. Both targets
   are gone with the commented-out block, so both handlers are dead.
2. **It enables `select_double_song_disp`** with `prop('disabled', false)` on load. The site's own
   help text says the 双打 setting cannot be changed while you are in a 大会 or 挑戦状 containing
   双打 songs, so the server presumably ships the control disabled in that state — *inferred, not
   observed*; the captured page carries no `disabled` **attribute** in its markup. (Grepping the file
   for the word finds 16 hits; every one is a `prop('disabled', …)` call inside the inline script,
   not an attribute on an element. Check the markup, not the byte count.)
3. **It syncs `#double_song_hidden`** — and only that one. On every change of
   `select_double_song_disp` it copies the value into the hidden `double_song_disp`. That single
   assignment turns out to be load-bearing: `double_song_disp` is the one pair of the four whose
   **hidden** member the server reads (*executed*, [below](#the-four-paired-settings-and-which-member-each-one-reads)),
   so a hand-built body that copies the site's markup without running this line writes nothing at all
   on this setting.
4. **It constrains the star list by the chosen course**, in `difficlutyMenu()`: it disables the star
   options a course cannot have (かんたん loses 6–10, ふつう loses 8–10, むずかしい loses 9–10) and
   **force-selects star `0`** whenever the current star is out of range, and in the `0` / `99` /
   default branches. It runs on `window.load` and on every course change. **The server enforces the
   same rule** — see [the course/star pair is validated server-side](#the-coursestar-pair-is-validated-server-side)
   below. This is the one piece of the inline script a hand-built body cannot afford to skip.

## The four paired settings, and which member each one reads

Four settings ship as a `select_*` control beside a plain hidden field of the same name. **All four
have now been written** (*executed 2026-08-09*), and they do not behave alike.

**This page used to state a rule here, and the rule was wrong.** It said: *the server reads
`select_*`, and the plain-named hidden field is something it renders from stored state — its output,
not its input*, and it called that **structural** on the strength of two pairs, one of them a control
that moved zero fields. Writing the other two pairs found one that goes the other way. What follows
replaces it.

### The three `default_difficulty_*` pairs — the server reads `select_*`

*Executed.* Each row was snapshotted, written and read back:

| Write | Response | Fields that moved on read-back |
|---|---|---|
| `select_default_difficulty_course` → `4`, hidden left at the server's `0` | `{"result":0,"errmsg":""}` | **both members** → `4` |
| hidden `default_difficulty_star` → `5` alone, select left exactly as served | `{"result":0,"errmsg":""}` | **none — zero fields** |
| `select_default_difficulty_star` → `5` (course now `4`) | `{"result":0,"errmsg":""}` | **both members** → `5` |
| `select_default_difficulty_sort` → `2` (未クリア優先), hidden left at `0` | `{"result":0,"errmsg":""}` | **both members** → `2` |
| hidden `default_difficulty_sort` → `1` alone, select left at the server's `2` | `{"result":0,"errmsg":""}` | **none — zero fields** |

On these three the select is the input and the hidden member is the server's own rendering of stored
state. Writing the hidden member alone moves nothing, and still answers `result: 0`.

### `double_song_disp` — the server reads the **hidden** field

*Executed.* Three writes whose bodies differ **only** in that one pair — the other 24 keys are
byte-identical between them — and in all three the select and the hidden member were made to
**contradict each other**:

| The pair in the body | Response | Fields that moved on read-back |
|---|---|---|
| hidden `double_song_disp=0`, `select_double_song_disp=1` | `{"result":0,"errmsg":""}` | **both** `1` → `0` |
| the identical body again, with the state already `0` (control) | `{"result":0,"errmsg":""}` | **none** |
| hidden `double_song_disp=1`, `select_double_song_disp=0` | `{"result":0,"errmsg":""}` | **both** `0` → `1` |

The hidden member won every time, in **both** directions, and the control write shows the middle row
is a genuine no-op rather than a coincidence of state. **`select_double_song_disp` is ignored on this
pair: writing it alone changes nothing and still answers `result: 0`.**

### So: three to one, and one instruction

`default_difficulty_course`, `_star` and `_sort` read the select; `double_song_disp` reads the
hidden field. Nothing observed explains why, and this wiki is not going to guess — but it lines up
with the one thing the page's own inline script does: it syncs `#double_song_hidden` and nothing
else, i.e. **it keeps in step exactly the member the server actually reads on that pair.**

The instruction that survives being wrong about any of this is the one this page already gave, and
it is now a requirement rather than a belt-and-braces suggestion:

> **Put the intended value in *both* members of the pair, and keep both keys in the body.**

- On the three select-reading pairs an agreeing hidden member is ignored, so it is harmless.
- On `double_song_disp` an agreeing select is ignored — and sending only the select does nothing.
- The key must be present either way: the only body ever refused for its *shape* (`600`) was one
  missing whole groups of keys.

**All four pairs are safe to offer in a UI.** An older version of this page advised clients not to
write `default_difficulty_course`, `_star` or `_sort` at all, for fear that a stale hidden member
would overwrite a setting the user never touched. That advice was withdrawn once the select-reading
pairs were executed, and the `double_song_disp` result does not bring it back: an *agreeing* pair
writes what the user chose whichever member the server reads. What did change is that the fear was
not baseless — on one pair the hidden member really is the input.

A **disagreeing** pair is not an unknown shape either: eight of the executed writes above sent one,
and the server took the same member every time within a pair.

**Useful the other way round, too.** On a freshly loaded page the hidden member holds the stored
value on all four pairs — for three because the server renders it from stored state, for
`double_song_disp` because it is what was stored. So it is a **trustworthy read of the current
setting**. This is a writing page, but it is the cleanest read of these four settings the site
offers.

### Which member the page keeps in step

Which member the *page* keeps in step is still worth knowing, because it explains why the two ever
disagree — and why "copy the site" is not one instruction:

| Pair | Does the script sync the hidden field? |
|---|---|
| `double_song_disp` ← `select_double_song_disp` | **Yes** — on every change |
| `default_difficulty_course` ← `select_default_difficulty_course` | **No** |
| `default_difficulty_star` ← `select_default_difficulty_star` | **No** |
| `default_difficulty_sort` ← `select_default_difficulty_sort` | **No** |

*Captured*: the inline script contains exactly one `.val(...)` assignment into a hidden field, and it
targets `#double_song_hidden`. Nothing ever writes `default_difficulty_course`, `_star` or `_sort` —
which is why, on the site's own bodies, those three go out with a hidden member that lags the user's
pick.

**That table is not cosmetic after all, and this page used to say it was.** Set beside the executed
results above, it lines up exactly: the one pair the script keeps in step is the one pair whose
hidden member the server reads, and the three it leaves lagging are the three whose hidden member the
server ignores. So the site's own bodies are consistent in a way earlier versions of this page read
as an inconsistency — the site always ships a correct value in the member that matters.

That is a **correspondence between two measurements, not a demonstrated mechanism.** Four pairs is a
small sample and nothing was found in the server's behaviour to explain it. Do not turn it into a
rule for pairs this page has never seen; take the agreeing shape instead, which needs no theory.

One markup trap in the pair the script does sync: the hidden field is
`<input type="hidden" id="double_song_hidden" name="double_song_disp">` — *its id and its name
differ*, the same trap the title pages set. Select it by id when you read it, and post it under its
name.

One more thing a hand-built body has to carry deliberately. The inline script re-enables
`select_double_song_disp` at load, which implies the server sometimes ships it `disabled`, and a
disabled control is omitted by `serialize()`. Today's capture has no `disabled` attribute anywhere,
so this has never been seen — but a client that serialises the served markup without running the
page's JavaScript would, in that state, silently drop the field. Build the pair explicitly rather
than trusting a serializer.

## The course/star pair is validated server-side

*Executed 2026-08-09.* Posting `select_default_difficulty_star=5` while
`default_difficulty_course` stood at `0` (設定しない) came back:

```json
{"result":25,"errmsg":"不明な値が設定されています。再度設定してください。"}
```

and nothing moved. Setting the course to `4` (おに) first — accepted, `result: 0`, both course
members moved — and then posting the same `select_default_difficulty_star=5` was accepted too.

So the inline script's `difficlutyMenu()`, which disables the star options a course cannot have and
force-selects star `0` when the current star is out of range, **is not only a convenience: it is a
preview of a check the server also runs.** A body the site's own UI could never have produced **can
be rejected** — apply the same course→star constraint before posting, or expect `25`.

### The check is against the course in the *same body*

*Executed 2026-08-09, and it retracts an instruction this page gave.* One body carrying

```
… &default_difficulty_course=0&select_default_difficulty_course=4
  &default_difficulty_star=0&select_default_difficulty_star=10& …
```

came back `{"result":0,"errmsg":""}`, and the read-back moved **all four members**: course `0`→`4`,
star `0`→`10`. Star 10 is illegal under the stored course (`0`, 設定しない — the inline script
disables every star but `0` there) and legal under `4` (おに). It was accepted. **So the server
validates the pair against the course in the request it is handling, not against the one it has
stored.**

Two things follow:

- **A UI can save the whole settings form in one round-trip.** This page previously said "order
  matters — course first, then star", and gave the reason as the pair being checked against the
  stored course. That is withdrawn: no split is needed, and a client that sends the form as the site
  does is fine.
- **The earlier `25` never distinguished the two readings.** In that write the course was `0` both in
  the store *and* in the body, so "validated against the stored course" and "validated against the
  body's course" predict the same rejection. It was read as evidence for the first; it was evidence
  for neither. The correction did not come from noticing the flaw — it came from sending the body
  that separates them.

**Not tested:** a body carrying a course and a star that are illegal *together* — say
`select_default_difficulty_course=1` (かんたん, which tops out at 5★) with
`select_default_difficulty_star=10`. That is the write that would show `25` is still reachable at all
now that the same-body route works, and nobody has sent it.

`25` is also the first result code this project ever saw come back from this site beyond `0`, `1` and
`600`. See the code table below.

## Profile fields

All values below are *captured* from `settings.html`.

| Heading | Field | Values |
|---|---|---|
| ◆国・地域 | `country_code` | 20 options, ISO-3166-style alpha-3 with two exceptions — `NON` is the not-set sentinel, and `USA` is labelled 北米 (North America), broader than the code reads: `NON` 設定しない (default), `JPN` 日本, `TWN` 台湾, `KOR` 韓国, `MYS` マレーシア, `HKG` 香港, `MAC` マカオ, `SGP` シンガポール, `AUS` オーストラリア, `NZL` ニュージーランド, `VNM` ベトナム, `IND` インド, `IDN` インドネシア, `THA` タイ, `PHL` フィリピン, `KHM` カンボジア, `BRN` ブルネイ, `LKA` スリランカ, `MMR` ミャンマー, `USA` 北米 |
| (with the above) | `area_id` | hidden; the **prefecture** id, the Japanese counterpart of `country_code`. *Captured*: it has **no control and no script on this page**, so this form cannot change it — post it back exactly as served. Where a prefecture *is* set from, and whether `0` or `""` is the not-set value (the user-search filter uses an empty string for 指定なし, see [friends](Friends-and-Players)), is unsettled. **Do not read `area_id=0` as "no prefecture".** *Captured 2026-08-09*: this account ships `area_id=0` here **and** resolves to a real prefecture in the ranking tables — `rank_detail.php?rank=2&area=0` came back with every link rewritten to `area=26`, 東京都 ([dan and rankings](Reading-Dan-and-Rankings)). **`area_id` and the ranking's `area` *are* the same numbering** — settled 2026-08-09, see the note below the table |
| ◆プロフィール公開設定 | `open_status` | `0` 設定しない (default) / `1` 設定する |
| ◆成績表示 | `disp_achievement` | `1` 表示する (default) / `0` 表示しない |
| ◆成績表示のむずかしさ | `disp_achievement_type` | `0` 設定しない (default), `1` かんたん, `2` ふつう, `3` むずかしい, `4` おに, `5` **おに＋おに裏** |
| ◆ベストスコア表示を設定 | `pull_chassis` + `disp_level_self` | **commented out of the served page** — see above. When it rendered: 設定しない / 設定する, then a radio choosing which difficulty's crown, score rank and best score are shown, values `1`–`4` with ids `ume` / `take` / `matsu` / `oni` (梅 easy, 竹 normal, 松 hard, 鬼) |
| ◆段位表示設定 | `dan_disp` | `0` 表示しない / `1` 表示する (default). **This is probably what makes a player's dan line vanish from search results** — see below |

**`area_id` uses the same 47-id numbering as the rankings' `area`.** *Settled 2026-08-09, from
captures already held.* `user_search.php`'s `<select name="area_id">` lists all 47 ids with their
prefecture names, and the three ids where a `rank_detail.php` banner names itself agree exactly
(26 東京都, 13 鹿児島県, 47 和歌山県). The full table is on
[dan and rankings](Reading-Dan-and-Rankings#the-whole-area-numbering-from-a-capture-we-already-had).
That answers the *numbering* question this row used to carry and **nothing else about `area_id`**:
this form still has no control for it, `0` versus `""` as the not-set value is still unsettled, and
`area_id=0` still must not be read as "no prefecture" — the ranking tables put this account in
area 26 regardless.

**`dan_disp` is the best explanation for a missing dan line on someone else's search row.**
*Inference, not an executed test.* A search result's `div.friendDanArea` has three states — a real
dan, `段位：段位なし`, and **the element absent entirely** — and the third accounts for six to nine
rows in every twenty on a prefecture-filtered search. Open, dan-less players were found rendering
both of the last two, through two different search code paths, so it is a property of the player, and
this field is the only per-player switch that fits ([friends and players](Friends-and-Players)).
**Nobody has toggled it and looked.** The experiment is one write and one read on this account and it
needs consent. → [To be verified](To-Be-Verified)

Two corrections worth stating plainly:

- **`disp_achievement_type` has no separate 裏 option.** `5` is the combined **おに＋おに裏**. The
  five-way course list with a standalone `5` おに裏 is a *different* field — it belongs to the
  folder settings further down.
- **`open_status` / `disp_achievement` are not only about other people.** This page used to say they
  govern "only what other people can look up about you". The site's own help text, on the captured
  page, says otherwise for `disp_achievement`:

  > ゲーム中およびドンだーひろばの「総合成績パネル」、およびゲーム中に曲をえらぶ時の曲ごとの王冠・
  > スコアランク・ベストスコアを表示するかどうかえらべます。

  That is the in-game 総合成績パネル and the per-song crown / score rank / best score **shown while
  you are choosing songs at the cabinet** — it changes what *you* see while playing. `open_status`
  is the one that is about disclosure: 自分の情報の公開範囲を設定できます。 So a client cannot treat
  the pair as a single "privacy" concept, and turning `disp_achievement` off to hide from others also
  turns your own in-game display off.

  What is still true: logged in as the account owner you always see your own data in full on Hiroba,
  whatever these are set to. They matter when [reading another player](Friends-and-Players) — and, per
  the site's text, in the arcade.

The country / region setting is display-only: Hiroba says it does not affect anything in the game or
on the site (`ここで設定した内容はプロフィールの表示にのみ使用し…`).

## Default play options

◆デフォルト演奏オプション. Hiroba's own words: *ここで設定した内容をゲーム中自動的に反映します。
ゲーム中の「演奏オプション」で設定を変更することもできます。*

This is the direction of travel for the whole page: **Hiroba → arcade**. These are the defaults the
cabinet loads for each play. The arcade does not write back into this form — nothing you do at the
cabinet changes what is stored here. What the arcade does contribute is *unlocks*: titles, costumes,
songs and tones become available through play, and then you choose among them here.

| Label | Field | Values |
|---|---|---|
| はやさ | `op1` | 15 speeds: `10` = 1.0× (default), `11`–`19` = 1.1×–1.9×, then `20` `25` `30` `35` `40` = 2.0×–4.0× |
| ドロン | `op2` | `0` しない (default) / `1` する |
| あべこべ | `op3` | `0` しない (default) / `1` する |
| ランダム | `op4` | `0` しない (default) / `1` きまぐれ / `2` でたらめ |
| 演奏スキップ | `skip` | `0` しない (default) / `1` する |
| 音符位置調整 | `notes_position` | 11 values, `-5` 左５ … `0` … `5` 右５ |
| ボイス | `voice` | `1` あり (default) / `0` なし |
| 音色 | `default_tone_setting` | 17 options — **but the ids are sparse** |

**`default_tone_setting` ids are not `0`–`16`.** *Captured*, the seventeen option values are:

```
0 太鼓 (default)  1 お祭り   2 いぬねこ   3 豪華な太鼓  4 ドラム    5 タンバリン
6 和田どん        7 手拍子   8 コンガ     9 8ビット太鼓 10 ソイヤ   11 メカドン
13 ラップ        16 シンセドラム        17 しゅりけん  20 まきな   21 闇のマキナ
```

`12`, `14`, `15`, `18`, `19` are absent. A client that generates a range, or that assumes
"17 tones" means "ids 0–16", will offer tones that do not exist and miss `20`/`21` entirely. Whether
the gaps are unlockable-but-unowned tones or retired ones is unknown — this account's list is the
whole sample; compare against the [tone catalogue](Reading-Rewards).

**This field is also posted twice.** *Captured*: the page ships a hidden
`<input name="default_tone_setting" value="0">` immediately before the `<select>` of the same name,
so `serialize()` emits `default_tone_setting` twice — the hidden's value first, the select's second.
That is why the form has 25 pairs but 24 names. It works today because the last value wins in PHP.

**Send it twice anyway, the way the form does.** Sending it once is the tidier body and it has never
been sent: every executed write at this endpoint — July's and 2026-08-09's alike — carried the
duplicate and was accepted, while the failures this endpoint has returned are `600 パラメータが不正です`
for a body it did not like and `25` for a value it did not like. Deviating from the known-good shape
at the endpoint that holds the cabinet's play defaults is not worth the tidiness. If you want to send
it once, make that its own executed experiment with a full read-back, not a detail of some other
change.

**These are the same options the score pages report.** `op1`–`op4` map one-to-one onto the
`PlayOptions` model (speed / doron / abekobe / random) that
[score detail](Reading-Score-Detail) decodes from `status_10_*` icons. One vocabulary, two
directions: the score page says what you played with, this form says what you will play with next.

## Song-list preferences

| Heading | Fields | Values |
|---|---|---|
| ◆双打譜面表示設定 | `double_song_disp` (hidden) + `select_double_song_disp` | `0` 表示しない (default) / `1` 表示する |
| ◆「むずかしさからえらぶ」フォルダ設定 | `applicable_flg` (hidden, `1`) | not user-facing; no control, no script touches it |
| | `default_difficulty_course` + `select_default_difficulty_course` | `0` 設定しない (default), `99` 都度ゲーム中に設定する, `1` かんたん, `2` ふつう, `3` むずかしい, `4` おに, `5` おに裏 |
| | `default_difficulty_star` + `select_default_difficulty_star` | `0` (default), `99`, then `1`–`10` |
| | `default_difficulty_sort` + `select_default_difficulty_sort` | `0` (default), `99`, `1` いつもどおり, `2` 未クリア優先, `3` 未フルコンボ優先, `4` 未ドンダフルコンボ優先 |

**Put the intended value in both members of the pair.** Which one the server reads is not the same
for all four — three read `select_*` and `double_song_disp` reads the plain-named one — and an
agreeing pair is the only shape that is right under both. See
[the four paired settings](#the-four-paired-settings-and-which-member-each-one-reads) above.

The 双打 setting is the one on this page with a stated side effect, and the side effect has now been
measured rather than read: turning it on makes 双打譜面 songs appear in the cabinet's folders and
readable on Hiroba, their scores are excluded from the 総合成績パネル and rankings, and the setting is
locked while you are in a 大会 or 挑戦状 containing one.

**At `0` the songs leave the score list entirely.** *Executed 2026-08-09*: `score_list.php?genre=6`
was captured before, during and after a write of `double_song_disp=0`.

| | `contentBox` blocks | of them ura | distinct `song_no` | 【双打】 blocks |
|---|---|---|---|---|
| `1` (before) | 769 | 148 | 621 | 5 |
| **`0`** | **764** | **147** | **617** | **0** |
| `1` (restored) | 769 | 148 | 621 | 5 |

The five that vanish are exactly that genre's 双打 blocks (1430 桂月, 1239 Many wow bang! and its
ura, 1224 春遊, 900 双竜ノ乱). A line-by-line diff of the two `song_no` lists differs in those five
lines and nowhere else, order included, and the restored list is line-identical to the baseline. So
the songs are **removed, not blanked**: there is no empty placeholder row, and the genre's song count
drops with them. *One genre.* Genres 1 and 5 also hold 双打 songs and were not fetched at `0`.

One thing this page does *not* have: a `setting` field. `setting` is the form's `name` attribute
(`<form name="setting" method="post" action="ajax/mypage_other.php">`), not something you post.

## What the executed writes did

*Executed 2026-07-25.* Flipping `voice` from `1` to `0` and posting the whole set as above:

```
{"result":0,"errmsg":""}
```

The read-back showed `voice=0` and every other field untouched — no collateral reset, unlike the
costume form. Writing the original set back restored it field for field. (That write's field set
included the ◆ベストスコア block, which the page has since commented out; see above.)

*Executed 2026-08-09*, from today's page — each write snapshotted first, read back after, and
restored:

| Change | Response | Fields that moved |
|---|---|---|
| `voice` `1` → `0` | `{"result":0,"errmsg":""}` | `voice`, and nothing else |
| `select_default_difficulty_course` → `4` | `{"result":0,"errmsg":""}` | both `default_difficulty_course` members |
| hidden `default_difficulty_star` → `5` alone | `{"result":0,"errmsg":""}` | none |
| `select_default_difficulty_star` → `5`, course `0` | `{"result":25,"errmsg":"不明な値が設定されています。再度設定してください。"}` | none |
| `select_default_difficulty_star` → `5`, course `4` | `{"result":0,"errmsg":""}` | both `default_difficulty_star` members |
| `select_default_difficulty_sort` → `2` | `{"result":0,"errmsg":""}` | both `default_difficulty_sort` members |
| hidden `default_difficulty_sort` → `1` alone | `{"result":0,"errmsg":""}` | none |
| hidden `double_song_disp` → `0` with the select at `1` | `{"result":0,"errmsg":""}` | both `double_song_disp` members → `0` |
| the identical body a second time (control) | `{"result":0,"errmsg":""}` | none |
| hidden `double_song_disp` → `1` with the select at `0` | `{"result":0,"errmsg":""}` | both members → `1` |
| `select_…_course=4` **and** `select_…_star=10` in **one** body | `{"result":0,"errmsg":""}` | all four course/star members |
| whole set restored in **one** POST | `{"result":0,"errmsg":""}` | every changed field back at once |

Four things this re-confirms or settles. **Single-field writes have no collateral effect at this
endpoint** — the `voice` result reproduces July's on a page whose markup has since changed, and the
paired writes moved only their own pair. **A whole-set restore works in a single POST**; it does not
need one request per field. **A well-formed body can move zero fields and still answer `result: 0`** —
three of the rows above did. And the restore was checked by an **independent re-read** of the form
afterwards, which was byte-identical to the pre-write snapshot — this endpoint gives back exactly
what you put in it.

## Result codes — one endpoint, twenty-two codes, one behaviour

*Site JS, `settingComp` in `setting.js`.* This endpoint's table is not the profile writes' table, and
it is barely a table at all:

| `result` | What the site does |
|---|---|
| `0` | Alerts a **fixed** 設定を更新しました。 and navigates to `mypage_top.php`. It never reads `errmsg` on success — the observed value was `""`. |
| `1`–`14`, `24`, `25`, `26`, `600`, `705`, `900`, `901`, `999` | **All twenty-two branches do the same thing**: `alert(data.errmsg)`. The handler distinguishes none of them. |
| anything else | Gives up with a generic 失敗しました。 |

Two of those twenty-two have now been seen come back:

| `result` | `errmsg` | Seen |
|---|---|---|
| `600` | パラメータが不正です。 | posting the plain serialised form (*executed*) |
| `25` | 不明な値が設定されています。再度設定してください。 | a star the current course cannot have (*executed 2026-08-09*) |

`25` was the first result this project observed anywhere on this site outside `0`, `1` and `600` (a
`5` at `mode=titleparts` has since joined them);
every other code in the table is still only a branch label in `js/corner/*.js`. It is also the first
evidence that a code here can mean something specific — the value was rejected, not the request
shape — even though the handler treats it identically to the other twenty-one.

So **`errmsg` is the contract here**, not the number. A client should surface `errmsg` verbatim and
must not map settings codes onto the meanings the
[title or rename endpoints](Writing-Titles-and-Name) give the same numbers — at those endpoints `1`
means "no title selected" and "input rejected" respectively, and neither is what `1` means here. See [result codes are per endpoint](Writing-Data#result-codes-are-per-endpoint).

Note also that `705` — stale `_tckt` everywhere else on the site — arrives here as just another
`errmsg` alert. A client should still special-case it and re-GET the page for a fresh token rather
than retrying.

## Rules for this form

- Read the whole form first. Posting a partial field set risks resetting everything you did not
  send to a default.
- Send the two appended fields (`disp_level_self=0`, `disp_level_chassis=0`) and the five repeats.
  What is *executed* is the pair of extremes: the plain serialised form — missing both appends and
  all five repeats — returns `600`, and the full body returns `0`. **Which of the seven a body can
  drop and still be accepted has never been tested**, so "omit the repeats and expect `600`" would be
  a guess. Send all seven. Do **not** add a `pull_chassis` key: today's page cannot produce one and
  the server does not want one (*executed*).
- **For a paired setting, put the intended value in *both* members and keep both keys in the body.**
  Which member the server reads is **not** the same for all four (*executed*, all four):
  `default_difficulty_course`, `_star` and `_sort` read `select_*`; `double_song_disp` reads the
  plain-named hidden field. Writing the ignored member alone does nothing at all — including nothing
  visible in the response, which is still `result: 0`. See
  [the four paired settings](#the-four-paired-settings-and-which-member-each-one-reads).
- Validate against the option values above before posting; the site accepts only these. Do not
  generate tone ids as a range. **And validate the course/star pair against each other** — the server
  does, and answers `25`. It checks them against the course **in the body you send**, so the whole
  form can go in one POST (*executed*).
- Read back after the POST and compare, as [Writing data](Writing-Data) requires. `result: 0` here is
  **not** proof that anything changed: the write of a hidden pair member returned `0` and moved zero
  fields (*executed*).
- Store the previous values — this form is the easiest place to make a change the user did not
  intend, and the easiest to undo if you kept them. Undoing is cheap: the whole snapshot goes back in
  **one** POST, verified field for field (*executed*).
- The site's daily 定期メンテナンス is **AM 5:00 – AM 7:00 JST** (*captured*, `other-faq.html`).
  その他設定・編集 is **not** among the operations the FAQ itemises as blocked then — unlike the
  rename, the costume, the title and the お気に入り folder ([writing data](Writing-Data)). **Do not
  read that as a licence.** The same FAQ page also says, flatly,
  「メンテナンス中はドンだーひろばをご利用できませんので」— the whole site is unusable in the window —
  so the absence of その他設定・編集 from the itemised list is evidence of nothing. Whether this
  endpoint answers at all in the window is **unobserved**; nothing has been posted from inside it.

On the captured account this form held a `country_code` outside Japan, `area_id=0` — which is *not*
the same as having no prefecture, see the row above — and
`op1=20`, a default play speed of 2.0×, which is the same 2× the score pages report through
`status_10_a3`. The two really are one setting seen from two directions.

Open questions about this page are collected in [To be verified](To-Be-Verified).

## Screenshot

![Settings page](images/settings.png)

*`mypage_other_setting.php`. Everything from country/region down to the default play options the
cabinet loads — one form, one POST, and a body that is not just this form serialised.*
