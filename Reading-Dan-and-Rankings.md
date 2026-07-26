# Reading: dan and rankings

Two read-only corners that sit next to the score data: 段位道場 (the dan course) and the ranking
tables reachable from each genre's score list.

## Dan — `dan_top.php`

A board of 19 dan panels, in order:

```
FIFTH KYU  FOURTH KYU  THIRD KYU  SECOND KYU  FIRST KYU
FIRST DAN … TENTH DAN
KUROTO  MEIJIN  CHOJIN  TATSUJIN
```

Only the first **15** panels link anywhere: `dan_detail.php?dan=1…15`, in board order — `1` = 五級
through `15` = 十段, so the kyu ranks take 1–5 and the dan ranks start at `6` = 初段 (`dan=9` is
四段, FOURTH DAN). 玄人 / 名人 / 超人 / 達人 have no detail page; `dan=19` returns
`指定されたページは存在しません。` `dan_detail.php` **without** `dan` returns
`パラメータが不正です。`

### Which dans you have passed is not in the HTML

The fifteen linked panels are server-rendered images keyed to the account:

```
imgsrc_dani.php?taiko_no=<T>&dan=<N>&img=0
```

The four named-rank panels are **not**: on an account that has not earned them the board serves
static art, `image/sp/640/dani/dani_plate_16..19_no_640.png` — the `_no` suffix is the unearned
form. What the board renders once a named rank *is* earned has never been seen
([To be verified](To-Be-Verified)). The endpoint itself still serves `dan=16..19` plates when asked
directly, which is where the named-rank glyph templates came from.

The pass state, and its clear colour, are baked into that image — there is no class, text or flag on
the board to read. The same is true of the dan label on [my page](Reading-Profile-and-MyDon). The one
place a clear state appears as **text** is somebody else's row in the
[friend list](Friends-and-Players): `段位：九段(赤クリア)`. To know your own, open the detail page and
read the numbers.

A passed dan's plate carries a 合格 stamp. That is pixels, not markup — but the pixels turned out
to be far more cooperative than feared. Verified 2026-07-26 by fetching and comparing the images
themselves, across six accounts:

- **A plate is a pure function of `(dan, state)`.** The same plate fetched twice is byte-identical,
  and — decisive — an unstamped 十段 plate fetched for two different accounts is **byte-identical
  too**. `taiko_no` only selects which state to render; the bytes are shared by everyone.
- Plates are **640×198 PNG**, ~16–24 KB unstamped; the 合格 stamp adds roughly 29–31 KB.
- **The stamp encodes two dimensions**, exactly as the list rows print the tier as two words
  (`十段(金フルコン)`): the **合格 glyph colour is the 赤/金 tier**, and the **swirl is the
  achievement** — white for クリア, gold for フルコン, rainbow for ドンダフル. All six passing
  states are confirmed by row text; a dan-less account's row prints `段位なし`.

  This matches the game's own model, documented publicly on the
  [譜面 wiki](https://wikiwiki.jp/taiko-fumen/%E6%AE%B5%E4%BD%8D%E9%81%93%E5%A0%B4): 赤合格 or
  金合格 for the pass, and 銀枠 / 金枠 / 虹枠 for the frame — our "white / gold / rainbow swirl"
  is that frame. Two consequences worth carrying into code:

  - **The tier outranks the frame:** `銀枠赤 < 金枠赤 < 虹枠赤 < 銀枠金 < 金枠金 < 虹枠金`, so a
    rainbow red pass is *worse* than a plain gold pass, and a better result overwrites a worse one.
  - **玄人 / 名人 / 超人 / 達人 grade on the same two axes** as the numbered dan, so their plates
    carry the same six stamps.
- The **background colour belongs to the dan tier, not the state**: kyu plates are gold-yellow,
  low dan teal, high dan red, the named ranks silver. A red *background* with no stamp is a normal
  unpassed high-dan plate — a reader must find the stamp's structure, never "red pixels".
- The small `imgsrc_danlabel.php` on my-page is a 96×40 PNG, byte-stable, and shows **the highest
  passed dan in the styling of its clear tier**: plain black text for 赤クリア, gold text for
  金クリア, rainbow bubble text for 金ドンダフル (all observed).
- **Neither image endpoint needs a session.** A plain HTTPS request with a browser User-Agent and
  no cookie returns byte-identical plates — `taiko_no` selects whose state to render, and the
  bytes are public. Sampling many accounts costs nothing but politeness.
- **The "no data" answer is a 43-byte 1×1 GIF**, served for an account with no dan *and* for a
  taiko number that does not exist. It cannot distinguish the two, so it must never be read as
  proof that an account exists.
- **`img=` is not a state selector.** `img=1` is a different asset entirely (the current 課題
  banner, 436×100); `img=2/3/4/9` all fall back to the default plate. There is no way to ask for
  a state an account has not earned — every plate has to come from an account that holds it.

So reading the board needs no OCR, and no table of known images either — the site draws nineteen
fixed names in a fixed font, which makes shape matching exact:

1. **The dan comes from its name.** Measure the glyphs between the tomoe logo and the stamp,
   normalise by their bounding box, and compare against nineteen measured templates. The name
   region is untouched by the stamp, so one template per rank covers every state, and the named
   ranks are covered too — an unstamped plate is fetchable for any dan on any account. Across every
   collected plate a true match scored ≤ 0.30 where the nearest wrong one never came under 3.9.
2. **The state comes from the stamp's structure.** The ink ring announces a stamp (blackFrac
   0.265–0.271 against 0.021 unstamped, whatever the background); inside the ring's central
   portion, where no background can reach, the three axes separate cleanly — cool hues 0.065 vs
   ≤ 0.013 pick out the rainbow swirl, inner whiteness ≥ 0.130 vs ≤ 0.081 splits the white swirl
   from the gold one, and red glyph counts of 4855+ vs ≤ 146 name the tier.
3. **The label reads the same way**, against its own template set, because the 96×40 rendering is
   different enough that plate templates cannot read it and vice versa. Its opaque silhouette is
   identical whichever colour the text is drawn in, so one template per rank replaces one per
   styling. Only the numbered ranks have templates: a named-rank label has never been reachable.
4. **The label gives the dan, not the tier.** The styling does encode the tier, but the colour
   bands of 赤フルコン and 金クリア run close and only one 赤フルコン label has ever been seen —
   the plate for that dan states it exactly, so ask the plate.
5. The detail-page **derivation** (all conditions met on the best attempt) remains the independent
   cross-check.

### A dan is its own thing, not a score

段位道場 is a separate game mode, and its record does not fit a `Score`. `dan_detail.php?dan=N`
carries:

| Part | Markers |
|---|---|
| The plate | `.dani_plate` → `imgsrc_dani.php` |
| Best attempt total | `.total_score_area`, `.total_score_score` (e.g. `2691580`) |
| Its count block | `.total_status` — 良 / 可 / 不可 / 連打 / combo |
| Pass conditions vs achieved | `.dan_txt`, `.condition_area_child` — e.g. 魂ゲージ 98%以上 → 100%, 良 1653以上 → 1710回, 不可 33未満 → 25回, 連打数 90打以上 → 146回 |
| The three 課題曲 | `.odai_total_song*`, `.board.contentBox.songLisrArea<genre>`, `.songName`, and `.good_cnt` / `.ok_cnt` / `.ng_cnt` / `.pound_cnt` / `.combo_cnt` per song |
| When it was set | `スコア更新日時：2026/06/15 16:20:59` |
| Best per condition | a second block, 条件毎の成績が最も良いもの — best result for each condition separately, which need not come from the same attempt |

Two things to carry into the model: the **conditions** (a threshold and what you achieved against it)
have no equivalent anywhere else on the site, and the **per-condition bests** mean a dan record is
not a single attempt. The songs carry `level_icon_4` **or `level_icon_5`** — a dan course can
include an ura chart (both icons observed on the live 四段 page), so the songs are not uniformly
おに as an earlier note said.

The page header carries the same profile block as [my page](Reading-Profile-and-MyDon), so the dan
label there and the dan board agree.

The entrance is easy to miss: `dan_top.php` is reachable from the top page's menu (段位道場) and by
URL, but it is not on the my-page button grid where the other features sit.

**Dan is optional.** Plenty of players never take a dan exam, so an account can legitimately have no
dan at all. Treat dan as absent-by-default in the model rather than as a field that should always
parse — a missing dan is not a parse failure.

`dan_top.php` has no `_tckt`: dan is not writable from the web. Whether a dan is passed is decided
at the arcade.

## Rankings — `rank_list.php`

Linked from the top of each genre's [score list](Reading-Score-List):

```
rank_list.php?genre=<1-8>&taiko_no=<T>&rank=<1|2|3>
```

| `rank` | Table |
|---|---|
| `1` | Japan |
| `2` | Registered prefecture |
| `3` | World |

**`taiko_no` is required.** Calling `rank_list.php?genre=1&rank=1` without it returns
`パラメータが不正です。` — the same error the site gives for any missing parameter, which is worth
recognising as a shape rather than reading as "the page is gone".

The page is a per-genre song list (~200 KB) where each level cell links to one chart's table:

```
rank_detail.php?song_no=S&level=L&genre=G&taiko_no=T&rank=1|2|3
```

`rank_detail.php` is the actual ranking: position, player name and score, ten at a time. Both pages
carry the site's own warning that **rankings update once a day at 10:00 JST and show yesterday** —
「前日までのランキングです。本日のプレイ結果は明日反映されるよ。」 So a ranking never matches a
score you just set, and re-fetching it more than daily is wasted.

## For this project

- Both are **read-only, low-value-per-request, and rarely changing** — long TTL, never part of a
  routine sync.
- A dan needs its **own model** (`DanRecord`), not a `Score` with three songs bolted on: thresholds,
  achieved-against-threshold, per-condition bests and a real timestamp have no counterpart in the
  score pages. Fifteen detail pages cover a player's whole dan history.
- The prefecture ranking depends on the `area_id` set in [settings](Writing-Settings); an account
  with no prefecture (an overseas account, for example) may have nothing meaningful there.

Open questions about this page are collected in [To be verified](To-Be-Verified).

## Screenshot

![Dan detail page](images/dan-detail.png)

*`dan_detail.php?dan=9` — 四段. The plate carries 合格 in red, which exists only as pixels. Below it:
the best attempt, each condition against what was achieved, the three songs, the update timestamp,
and a second block of per-condition bests.*
