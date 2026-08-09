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
`{"result":600,"errmsg":"パラメータが不正です。"}` (*executed*). `settingComp`, in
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
the server has accepted. But read the next paragraph before treating that as the contract.

One consequence for the record: the executed write that established this contract ran on
2026-07-25, when the ◆ベストスコア block was still rendered, so **its body carried a `pull_chassis`
key** that today's page cannot produce. It almost certainly did *not* carry a `disp_level_self` pair
from the form: `serialize()` emits a radio group only when one is checked, and in the markup that
survives — the commented-out block on today's capture — **none of the four radios carries `checked`**.
If July's page was the same, `settingComp` appended `disp_level_self=0` then for the same reason it
does now, and the July and today bodies differ by exactly one key, `pull_chassis`. That "if" is not
settleable: the July markup is not on disk. Whether the server still wants a `pull_chassis` key is
therefore **unverified**. One executed write from today's page settles it.

## What the page's inline script actually does

The old text here said the inline script "only wires visibility". *Captured*: it does four things,
and the difference matters when you build a body by hand.

1. **Visibility.** `#pull_chassis` → `#level`, `#pull_disp_level_chassis` → `#level2`. Both targets
   are gone with the commented-out block, so both handlers are dead.
2. **It enables `select_double_song_disp`** with `prop('disabled', false)` on load. The site's own
   help text says the 双打 setting cannot be changed while you are in a 大会 or 挑戦状 containing
   双打 songs, so the server presumably ships the control disabled in that state — *inferred, not
   observed*; the captured page carries no `disabled` attribute anywhere.
3. **It syncs `#double_song_hidden`** — and only that one. On every change of
   `select_double_song_disp` it copies the value into the hidden `double_song_disp`.
4. **It constrains the star list by the chosen course**, in `difficlutyMenu()`: it disables the star
   options a course cannot have (かんたん loses 6–10, ふつう loses 8–10, むずかしい loses 9–10) and
   **force-selects star `0`** whenever the current star is out of range, and in the `0` / `99` /
   default branches. It runs on `window.load` and on every course change.

## Set both fields? Only for one of the four pairs

Four settings ship as a `select_*` control beside a plain hidden field. The old advice here —
"set both, mirroring what the page's JavaScript does" — is right for one pair and **wrong for the
other three**, and it described behaviour that does not exist.

| Pair | Does the script sync the hidden field? |
|---|---|
| `double_song_disp` ← `select_double_song_disp` | **Yes** — on every change |
| `default_difficulty_course` ← `select_default_difficulty_course` | **No** |
| `default_difficulty_star` ← `select_default_difficulty_star` | **No** |
| `default_difficulty_sort` ← `select_default_difficulty_sort` | **No** |

*Captured*: the inline script contains exactly one `.val(...)` assignment into a hidden field, and it
targets `#double_song_hidden`. Nothing ever writes `default_difficulty_course`, `_star` or `_sort`.

Which means: for those three, the **hidden field keeps whatever the server rendered**, while the
user's pick lives only in the `select_*` — and the body carries both. What the server does with a
disagreeing pair is **unverified**, and it is the interesting question on this page. The likeliest
readings are that the server takes `select_*` and treats the hidden as the previous value, or that
`applicable_flg=1` selects which family it reads. Settle it with one executed write that changes
`select_default_difficulty_course` while leaving `default_difficulty_course` at the server's value,
then read the page back and see which one moved.

Until then, do not write these three at all from a client. Sending both members agreeing sounds
safe, and for a field the user *is* changing it is — but the site never produces that shape, and if
the server reads the hidden field as the previous value, agreeing means **overwriting a setting the
user did not touch** with whatever the page happened to render. Three folder defaults are not worth
that. Change the one pair whose behaviour is known (`double_song_disp`), leave these three exactly as
the page served them, and settle the question with the experiment above before offering them in a UI.

For `double_song_disp`, a hand-built body must do what the script does: **set both members to the new
value.** The hidden field is `<input type="hidden" id="double_song_hidden" name="double_song_disp">`
— *its id and its name differ*, the same trap the title pages set — and the script copies
`select_double_song_disp`'s value into it on every change. Set one and not the other and you send a
disagreeing pair, which is the shape nobody knows the server's reading of.

One more thing a hand-built body has to carry deliberately. The inline script re-enables
`select_double_song_disp` at load, which implies the server sometimes ships it `disabled`, and a
disabled control is omitted by `serialize()`. Today's capture has no `disabled` attribute anywhere,
so this has never been seen — but a client that serialises the served markup without running the
page's JavaScript would, in that state, silently drop the field. Build the pair explicitly rather
than trusting a serializer.

## Profile fields

All values below are *captured* from `settings.html`.

| Heading | Field | Values |
|---|---|---|
| ◆国・地域 | `country_code` | 20 options, ISO-3166-style alpha-3 with two exceptions — `NON` is the not-set sentinel, and `USA` is labelled 北米 (North America), broader than the code reads: `NON` 設定しない (default), `JPN` 日本, `TWN` 台湾, `KOR` 韓国, `MYS` マレーシア, `HKG` 香港, `MAC` マカオ, `SGP` シンガポール, `AUS` オーストラリア, `NZL` ニュージーランド, `VNM` ベトナム, `IND` インド, `IDN` インドネシア, `THA` タイ, `PHL` フィリピン, `KHM` カンボジア, `BRN` ブルネイ, `LKA` スリランカ, `MMR` ミャンマー, `USA` 北米 |
| (with the above) | `area_id` | hidden; the **prefecture** id, the Japanese counterpart of `country_code`. `0` on an account with no prefecture, e.g. an overseas one. *Captured*: it has **no control and no script on this page**, so this form cannot change it — post it back exactly as served. Where a prefecture *is* set from, and whether `0` or `""` is the not-set value (the user-search filter uses an empty string for 指定なし, see [friends](Friends-and-Players)), is unsettled |
| ◆プロフィール公開設定 | `open_status` | `0` 設定しない (default) / `1` 設定する |
| ◆成績表示 | `disp_achievement` | `1` 表示する (default) / `0` 表示しない |
| ◆成績表示のむずかしさ | `disp_achievement_type` | `0` 設定しない (default), `1` かんたん, `2` ふつう, `3` むずかしい, `4` おに, `5` **おに＋おに裏** |
| ◆ベストスコア表示を設定 | `pull_chassis` + `disp_level_self` | **commented out of the served page** — see above. When it rendered: 設定しない / 設定する, then a radio choosing which difficulty's crown, score rank and best score are shown, values `1`–`4` with ids `ume` / `take` / `matsu` / `oni` (梅 easy, 竹 normal, 松 hard, 鬼) |
| ◆段位表示設定 | `dan_disp` | `0` 表示しない / `1` 表示する (default) |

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
been sent: the one executed write at this endpoint carried the duplicate, and the only failure this
endpoint has ever returned is `600 パラメータが不正です` for a body it did not like. Deviating from
the sole known-good shape at the endpoint that holds the cabinet's play defaults is not worth the
tidiness. If you want to send it once, make that its own executed experiment with a full read-back,
not a detail of some other change.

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

See the pairing section above before writing any of the four: only the first pair is kept in sync by
the page.

The 双打 setting is the one on this page with a stated side effect: turning it on makes 双打譜面 songs
appear in the cabinet's folders and readable on Hiroba, their scores are excluded from the
総合成績パネル and rankings, and the setting is locked while you are in a 大会 or 挑戦状 containing
one.

One thing this page does *not* have: a `setting` field. `setting` is the form's `name` attribute
(`<form name="setting" method="post" action="ajax/mypage_other.php">`), not something you post.

## What a verified write did

*Executed 2026-07-25.* Flipping `voice` from `1` to `0` and posting the whole set as above:

```
{"result":0,"errmsg":""}
```

The read-back showed `voice=0` and every other field untouched — no collateral reset, unlike the
costume form. Writing the original set back restored it field for field. (That write's field set
included the ◆ベストスコア block, which the page has since commented out; see above.)

## Result codes — one endpoint, twenty-two codes, one behaviour

*Site JS, `settingComp` in `setting.js`.* This endpoint's table is not the profile writes' table, and
it is barely a table at all:

| `result` | What the site does |
|---|---|
| `0` | Alerts a **fixed** 設定を更新しました。 and navigates to `mypage_top.php`. It never reads `errmsg` on success — the observed value was `""`. |
| `1`–`14`, `24`, `25`, `26`, `600`, `705`, `900`, `901`, `999` | **All twenty-two branches do the same thing**: `alert(data.errmsg)`. The handler distinguishes none of them. |
| anything else | Gives up with a generic 失敗しました。 |

So **`errmsg` is the contract here**, not the number. The only failure code ever observed is `600`
パラメータが不正です。 A client should surface `errmsg` verbatim and must not map settings codes onto
the meanings the [title or rename endpoints](Writing-Titles-and-Name) give the same numbers — at
those endpoints `1` means "no title selected" and "input rejected" respectively, and neither is what
`1` means here. See [result codes are per endpoint](Writing-Data#result-codes-are-per-endpoint).

Note also that `705` — stale `_tckt` everywhere else on the site — arrives here as just another
`errmsg` alert. A client should still special-case it and re-GET the page for a fresh token rather
than retrying.

## Rules for this form

- Read the whole form first. Posting a partial field set risks resetting everything you did not
  send to a default.
- Send the two appended fields (`disp_level_self=0`, `disp_level_chassis=0`) and the five repeats, or
  expect `600`.
- **Know that the body you can build today is not the body that was verified.** The one accepted
  write carried `pull_chassis`; today's page has no such control, so a body built from today's form
  is one key short of the only shape the server is known to have accepted. That is not a reason to
  invent the key — inventing fields is how you get `600` — but it is a reason to treat the first
  settings write from today's page as an experiment, with the full previous field set stored and a
  read-back, rather than as a routine change.
- Validate against the option values above before posting; the site accepts only these. Do not
  generate tone ids as a range.
- Read back after the POST and compare, as [Writing data](Writing-Data) requires.
- Store the previous values — this form is the easiest place to make a change the user did not
  intend, and the easiest to undo if you kept them.
- The site's daily 定期メンテナンス is **AM 5:00 – AM 7:00 JST** (*captured*, `other-faq.html`).
  その他設定・編集 is **not** among the operations the FAQ says are blocked then — unlike the rename,
  the costume, the title and both favourite writes ([writing data](Writing-Data)). Whether this
  endpoint really does keep working in the window is **unobserved**; nothing has been posted from
  inside it.

On the captured account this form held a `country_code` outside Japan, `area_id=0` (no prefecture) and
`op1=20` — a default play speed of 2.0×, which is the same 2× the score pages report through
`status_10_a3`. The two really are one setting seen from two directions.

Open questions about this page are collected in [To be verified](To-Be-Verified).

## Screenshot

![Settings page](images/settings.png)

*`mypage_other_setting.php`. Everything from country/region down to the default play options the
cabinet loads — one form, one POST, and a body that is not just this form serialised.*
