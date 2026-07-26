# Writing: game and profile settings

その他設定・編集 — `mypage_other_setting.php`. One form, one POST, ~25 fields. It is the single most
useful write on Hiroba, because it holds the **defaults the arcade applies to your next play**:
speed, doron, abekobe, random, note position, voice, drum tone. Changing those from a phone or a CLI
instead of the arcade menu is most of the reason this project exists.

Edit page: `mypage_other_setting.php` (GET, carries `_tckt`).
POST target: `ajax/mypage_other.php`. Follow the [write pattern](Writing-Data) — the form posts
**every** field, so read the current values first and change only the one you mean to.

## The body is not the form

Serialising the form is **not enough**; it comes back
`{"result":600,"errmsg":"パラメータが不正です。"}`. The page's own handler appends fields the form
does not contain, and repeats five that it does:

```
body = <the form serialised>
     + "&disp_level_self=0"      // when pull_chassis            != 1
     + "&disp_level_chassis=0"   // when pull_disp_level_chassis != 1
     + "&op1=…&op2=…&op3=…&op4=…&notes_position=…"   // again, after the serialised copy
```

`disp_level_self` and `disp_level_chassis` are the "which difficulty do I display" radios; when
their enabling select is not `1` the handler forces them to `0` rather than omitting them. The five
repeated fields are sent twice, and the server is content with that — a verified write did exactly
this and returned `{"result":0,"errmsg":""}`.

There is no way to derive this from the form alone. If a settings write ever starts returning `600`,
compare against `settingComp` — the jQuery plugin in `js/corner/setting.js`; the page's inline
script only wires visibility — before assuming a field changed.

## Profile fields

| Heading | Field | Values |
|---|---|---|
| ◆国・地域 | `country_code` | 20 options: `NON` 設定しない (default), `JPN` 日本, `TWN` 台湾, `KOR` 韓国, マレーシア, 香港, マカオ, シンガポール, オーストラリア, ニュージーランド, ベトナム, インド, インドネシア, タイ, フィリピン, カンボジア, ブルネイ, スリランカ, ミャンマー, 北米 |
| (with the above) | `area_id` | hidden; the **prefecture** id, the Japanese counterpart of `country_code`. `0` on an account with no prefecture, e.g. an overseas one |
| ◆プロフィール公開設定 | `open_status` | `0` 設定しない (default) / `1` 設定する |
| ◆成績表示 | `disp_achievement` | `1` 表示する (default) / `0` 表示しない |
| ◆成績表示のむずかしさ | `disp_achievement_type` | `0` 設定しない (default), `1` かんたん, `2` ふつう, `3` むずかしい, and おに / 裏おに |
| ◆ベストスコア表示を設定 | `pull_chassis` + `disp_level_self` | 設定しない / 設定する, then a radio choosing which difficulty's crown, score rank and best score are shown — values `1`–`4`, with the telling ids `ume` / `take` / `matsu` / `oni` (梅 easy, 竹 normal, 松 hard, 鬼). **Conditionally rendered — see below** |
| ◆段位表示設定 | `dan_disp` | `0` 表示しない / `1` 表示する (default) |

**The ベストスコア section does not always render.** On the verified account the page carried it on
2026-07-25 (its fields were part of the executed write) but **not on 2026-07-27**: no ◆ベストスコア
heading, and none of `pull_chassis` / `disp_level_self` / `disp_level_chassis` /
`pull_disp_level_chassis` anywhere in the DOM — while the page's inline script still wires
`#pull_chassis` and the handler still appends `disp_level_self=0` / `disp_level_chassis=0` whenever
the pulls do not read `1`, which with the section absent is always. What makes the section appear
is unknown ([To be verified](To-Be-Verified)). A client must treat these fields as optional in the
form and keep sending the appended zeros the handler sends.

The country / region setting is display-only: Hiroba says it does not affect anything in the game or
on the site.

`open_status` and `disp_achievement` govern **only what other people can look up about you** — can
another player find you by taiko number, and do your scores show. They do not restrict you: logged
in as the account owner you always see your own data in full, whatever they are set to. So a client
reading its own account never has to reason about them; they matter only when
[reading another player](Friends-and-Players), and as settings a user may want to change.

## Default play options

◆デフォルト演奏オプション. Hiroba's own words: *what you set here is applied automatically during
play; you can still change it in the in-game 演奏オプション menu.*

This is the direction of travel for the whole page: **Hiroba → arcade**. These are the defaults the
cabinet loads for each play. The arcade does not write back into this form — nothing you do at the
cabinet changes what is stored here. What the arcade does contribute is *unlocks*: titles, costumes,
songs and tones become available through play, and then you choose among them here.

| Label | Field | Values |
|---|---|---|
| はやさ | `op1` | 15 speeds: `10` = 1.0× (default), `11`–`19` = 1.1×–1.9×, then 2.0×, 2.5×, 3.0×, 3.5×, 4.0× |
| ドロン | `op2` | `0` しない (default) / `1` する |
| あべこべ | `op3` | `0` しない (default) / `1` する |
| ランダム | `op4` | `0` しない (default) / `1` きまぐれ / `2` でたらめ |
| 演奏スキップ | `skip` | `0` しない (default) / `1` する |
| 音符位置調整 | `notes_position` | 11 values, `-5` 左５ … `0` … `+5` 右５ |
| ボイス | `voice` | `1` あり (default) / `0` なし |
| 音色 | `default_tone_setting` | 17 tones: `0` 太鼓 (default), `1` お祭り, `2` いぬねこ, `3` 豪華な太鼓, … |

**These are the same options the score pages report.** `op1`–`op4` map one-to-one onto the
`PlayOptions` model (speed / doron / abekobe / random) that
[score detail](Reading-Score-Detail) decodes from `status_10_*` icons. One vocabulary, two
directions: the score page says what you played with, this form says what you will play with next.

## Song-list preferences

| Heading | Fields | Values |
|---|---|---|
| ◆双打譜面表示設定 | `double_song_disp` (hidden) + `select_double_song_disp` | `0` 表示しない (default) / `1` 表示する |
| ◆「むずかしさからえらぶ」フォルダ設定 | `applicable_flg`, `default_difficulty_course` + `select_default_difficulty_course` | `0` 設定しない (default), `99` 都度ゲーム中に設定する, `1` かんたん … |
| | `default_difficulty_star` + `select_default_difficulty_star` | `0`, `99`, then star levels 1–10 |
| | `default_difficulty_sort` + `select_default_difficulty_sort` | `0`, `99`, `1` いつもどおり, `2` 未クリア優先, … |

The `select_*` control is what the user picks; the plain hidden field is what gets posted. When
writing, set **both** — mirroring what the page's own JavaScript does.

One thing this page does *not* have: a `setting` field. `setting` is the form's `name` attribute
(`<form name="setting" action="ajax/mypage_other.php">`), not something you post.

## What a verified write did

Flipping `voice` from `1` to `0` and posting the whole set as above:

```
{"result":0,"errmsg":""}
```

The read-back showed `voice=0` and **all 23 other fields untouched** — no collateral reset, unlike
the costume form. Writing the original set back restored it field for field.

| `result` | Meaning |
|---|---|
| `0` | Saved (`errmsg` is empty) |
| `600` | パラメータが不正です — the body is missing fields the server expects |

## Rules for this form

- Read the whole form first. Posting a partial field set risks resetting everything you did not
  send to a default.
- Validate against the option values above before posting; the site accepts only these.
- Read back after the POST and compare, as [Writing data](Writing-Data) requires.
- Store the previous values — this form is the easiest place to make a change the user did not
  intend, and the easiest to undo if you kept them.

On the verified account this form held `country_code=HKG`, `area_id=0` (no prefecture) and
`op1=20` — a default play speed of 2.0×, which is the same 2× the score pages report through
`status_10_a3`. The two really are one setting seen from two directions.

Open questions about this page are collected in [To be verified](To-Be-Verified).

## Screenshot

![Settings page](images/settings.png)

*`mypage_other_setting.php`. Everything from country/region down to the default play options the
cabinet loads — one form, one POST, and a body that is not just this form serialised.*
