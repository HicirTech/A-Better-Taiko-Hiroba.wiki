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
四段, FOURTH DAN). 玄人 / 名人 / 超人 / 達人 have no detail page: both `dan=16` and `dan=19` were
fetched and both return `指定されたページは存在しません。` (17 and 18 were not tried).
`dan_detail.php` **without** `dan` returns `パラメータが不正です。`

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
to be far more cooperative than feared. First verified 2026-07-26 by fetching and comparing the
images themselves across six accounts; the corpus kept as private reference has since grown to
**75 plates from 28 accounts** (19 of them the capture account's own, 56 from 27 others) and
**44 label files from 44 accounts** — 43 real 96×40 labels and one 43-byte placeholder, see below.
Everything numeric below was re-derived on 2026-08-09 by re-implementing `readDanPlate`'s own
measurements over all 75 files; the state counts, the byte bands and every threshold gap reproduced
exactly (see `reference/dan-images/README.md` for the ground-truth table, and note that its own
prose predates the sweep and still says 赤ドンダフル has no row text):

- **A plate is a pure function of `(dan, state)`.** The same plate fetched twice is byte-identical,
  and — decisive — an unstamped 十段 plate fetched for two different accounts is **byte-identical
  too**. `taiko_no` only selects which state to render; the bytes are shared by everyone.
- Plates are **640×198 PNG**, every one of the 75. Unstamped they run 16.1–17.8 KB for the fifteen
  numbered ranks and 21.6–24.8 KB for the four named-rank plates; a stamp adds **27.9–38.6 KB**
  (stamped files 44.5–55.8 KB). The upper end is not noise — a rainbow swirl compresses worst, and
  the single largest delta is a 赤ドンダフル plate. An older figure here said "roughly 29–31 KB";
  it was measured on a smaller corpus and does not hold.
- **The stamp encodes two dimensions**, exactly as the list rows print the tier as two words
  (`十段(金フルコン)`): the **合格 glyph colour is the 赤/金 tier**, and the **swirl is the
  achievement** — white for クリア, gold for フルコン, rainbow for ドンダフル. A dan-less account's
  row prints `段位なし`.

  **The six passing states do not rest on equal evidence, and this page used to claim they did.**
  Read by `readDanPlate`, the 75 plates split:

  | state | plates on disk | row texts in the sweep |
  |---|---|---|
  | none (unstamped) | 20 | `段位なし` — none in the sweep, which filters by dan |
  | 赤クリア | 15 | 381 |
  | 金クリア | 15 | 131 |
  | 金ドンダフル | 7 | 39 |
  | 金フルコン | 14 | 37 |
  | 赤フルコン | **2** | 8 |
  | **赤ドンダフル** | **2** | **4** |

  All six appear as row text, and the counts above come from the 600-row player sweep kept at
  `reference/dan-images/sweep-players.json` — **that file, and only that file, has all six**. The
  two neighbours everyone reaches for first are both partial, and an earlier version of this page
  claimed they were empty, which is worse than partial:

  | source | rows | states it carries |
  |---|---|---|
  | `sweep-players.json` | 600 | all six |
  | `harvest-log.json` | 33 | five — no 赤ドンダフル |
  | the 59 captured pages | — | three — 赤クリア and 金クリア and 金フルコン on `user-search-dan15.html`, 赤クリア again on `friend-wait-list.html`, 金クリア on `friend-request-list.html`; never 赤フルコン, 金ドンダフル or 赤ドンダフル |

  So 赤ドンダフル is the one tier whose row text exists nowhere but the sweep. Check the sweep;
  checking either of the others gives a wrong answer, and has — the `reference/dan-images/README.md`
  beside these files still records 赤ドンダフル as having no row text at all, which is the
  harvest-log answer; and this page had made the same mistake again two bullets down, over the
  labels, where it is now corrected.

  **What is thin is the pixel side, not the text side.** 赤フルコン and 赤ドンダフル rest on **two
  plate images each**, and both 赤ドンダフル plates are at low ranks (五級, 四級) — so the
  classifier's thresholds are far better evidenced for the other four states than for these two.
  Note also that a row text names only that account's **highest** dan, so it cross-checks one plate
  per account and never the lower ones.

  The two-axis model matches the game's own, documented publicly on the
  [譜面 wiki](https://wikiwiki.jp/taiko-fumen/%E6%AE%B5%E4%BD%8D%E9%81%93%E5%A0%B4): 赤合格 or
  金合格 for the pass, and 銀枠 / 金枠 / 虹枠 for the frame — our "white / gold / rainbow swirl"
  is that frame. That is an outside source, not a capture. Two consequences worth carrying into
  code, both taken from it:

  - **The tier outranks the frame:** `銀枠赤 < 金枠赤 < 虹枠赤 < 銀枠金 < 金枠金 < 虹枠金`, so a
    rainbow red pass is *worse* than a plain gold pass, and a better result overwrites a worse one.
    Nothing on Hiroba states this ordering; it is the 譜面 wiki's, and `DAN_CLEAR_STATE_ORDER`
    encodes it.
  - **玄人 / 名人 / 超人 / 達人 are said to grade on the same two axes** as the numbered dan, from
    which it would follow that their plates carry the same six stamps. **This is inference, not
    observation.** All four named-rank plates on disk (`dan=16..19`) are unstamped, no account
    holding a named rank has ever been reachable, and a stamped named-rank plate has never been
    seen. One such plate would settle it. → [To be verified](To-Be-Verified)
- The **background colour belongs to the dan tier, not the state**: kyu plates are gold-yellow,
  low dan teal, high dan red, the named ranks silver. A red *background* with no stamp is a normal
  unpassed high-dan plate — a reader must find the stamp's structure, never "red pixels".
- The small `imgsrc_danlabel.php` on my-page is a 96×40 PNG, byte-stable, and shows **the highest
  passed dan in the styling of its clear tier**: plain black text for 赤クリア, gold text for
  金クリア, rainbow bubble text for 金ドンダフル. Those three are the only stylings that have been
  separated confidently.

  **Corrected 2026-08-09.** This page used to say that of the 44 labels on disk 赤ドンダフル had
  none and 金クリア / 金フルコン / 赤フルコン had one each. That is the harvest log's answer, and
  the harvest log covers 12 of the 44 — the same mistake the table above warns about, made two
  bullets later. Resolved against **both** files, 42 of the 44 labels have a row text and every one
  of the six tiers is represented:

  | tier | 金クリア | 赤クリア | 金フルコン | 金ドンダフル | 赤フルコン | 赤ドンダフル |
  |---|---|---|---|---|---|---|
  | labels | 14 | 12 | 9 | 4 | **1** | **1** |

  Plus one label for a 段位なし account — which is the 43-byte 1×1 GIF described below, not a label
  at all. The two labels with no row text in either file are one sweep account and the capture
  account's own. So the thin tiers are 赤フルコン and 赤ドンダフル, one label each. Do not read the
  tier off a label anyway; see point 4 below.
- **Neither image endpoint needs a session.** A plain HTTPS request with a browser User-Agent and
  no cookie returns byte-identical plates — `taiko_no` selects whose state to render, and the
  bytes are public. Sampling many accounts costs nothing but politeness.
- **The "no data" answer is a 43-byte 1×1 GIF** — a real one is on disk, `GIF89a` 1×1, for an
  account whose search row reads `段位なし`. The same 43 bytes were seen for a taiko number that
  does not exist; that half is a 2026-07-26 live-session note with nothing on disk behind it. Either
  way the response cannot distinguish the two, so it must never be read as proof that an account
  exists.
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

   Every number in these two steps was re-measured over all 75 plates on disk on 2026-08-09 and
   still holds: max true glyph distance 0.294 against a nearest-wrong 3.947, blackFrac
   0.2655–0.2711 stamped against a flat 0.0205 unstamped, cool 0.0651–0.0786 against ≤ 0.0134,
   white ≥ 0.1301 against ≤ 0.0812, red 4855–5001 against ≤ 146. The thresholds in
   `stamp-classifier.ts` sit inside every one of those gaps.
3. **The label reads the same way**, against its own template set, because the 96×40 rendering is
   different enough that plate templates cannot read it and vice versa. Its opaque silhouette is
   identical whichever colour the text is drawn in, so one template per rank replaces one per
   styling — **measured, not assumed**: hashing the alpha>60 mask of all 43 real labels gives
   exactly one distinct silhouette per dan across all fifteen dans, including 十段 seen in five
   different tiers and 五級 in three. Only the numbered ranks have templates: all fifteen are
   represented in the corpus and a named-rank label has never been reachable.
4. **The label gives the dan, not the tier.** The styling does encode the tier, but the colour
   bands of 赤フルコン and 金クリア run close and only one 赤フルコン label has ever been seen —
   the plate for that dan states it exactly, so ask the plate.
5. The detail-page **derivation** (all conditions met on the best attempt) remains the independent
   cross-check.

### A dan is its own thing, not a score

段位道場 is a separate game mode, and its record does not fit a `Score`.

> **This section was rewritten 2026-08-09 against captured pages** (`dan=9` earned, `dan=1` earned,
> `dan=15` not earned). The previous marker table was wrong in three places — it named the count
> label images as the condition markers, named the condition block as the song block, and undercounted
> the totals. What follows is checked against real markup, class by class.

| Part | Markers |
|---|---|
| The plate | `img.dani_plate` → `imgsrc_dani.php?taiko_no=<T>&dan=<N>&img=0` — the **only** place the detail page names the taiko number or the dan |
| Best attempt total | `.total_score_area` → `.total_score_score` (e.g. `2691580`) |
| Its count block | **six** `td.total_status` cells in a 3×2 table, each labelled by an `img.dan_txt` named `txt_score_001..006` — the table is filled column-first, so document order is `001, 005, 002, 004, 003, 006`; read the label image, never the position |
| Pass conditions vs achieved | `.odai_total_song_wrap` → `.odai_total_song` → `.odai_total_song_border` (**three** spans: name, a whitespace spacer, threshold) and `.odai_total_song_result > span` (achieved) |
| Per-song conditions | a **second shape**, `.odai_song_wrap` → `.odai_song` → `.odai_song_border_name` + three `.odai_song_border_border` — see below |
| The three 課題曲 | `#songList` → `.dan_score_head` (`1曲目`…) + `.board.contentBox.songLisrArea<genre>`, title in `.songName` |
| Per-song counts | `.good_cnt`, `.pound_cnt`, `.ok_cnt`, `.combo_cnt`, `.ng_cnt`, `.hit_cnt` — in that DOM order, each value inside a span with a `回` suffix |
| When it was set | `p.head_update_day` — `スコア更新日時：2026/06/15 16:20:59` |
| Best per condition | a second condition block, introduced by `条件毎の成績が最も良いものを記録、表示します。` |
| Whether it was passed at all | `p.head_error` — empty when earned, `スコアが登録されてないドン！` when not |

`.dan_txt` and `.condition_area_child` are **not** condition markers, whatever an earlier version of
this page said. `.dan_txt` is the count table's label image; `.condition_area_child` is a lone banner
image with no data in it.

### The six totals, and what the sixth one is

`txt_score_001..006` are 良 / 可 / 不可 / 最大コンボ / 連打 / **叩けた数**. The last was missing from
the old five-item list. Each was confirmed by summing the three songs' own counts on the 四段 page —
良 681+441+588 = 1710, 叩けた数 911+604+741 = 2256 — and 叩けた数 appears independently as a
*condition name* on 五級 (`叩けた数 / 678打以上 / 1196回`, matching that page's `txt_score_006`).
最大コンボ is the exception: it carries across songs rather than summing.

### Conditions come in two shapes, and one dan can use both

The ordinary shape is one threshold for the whole course, and it has a trap in it — the name and the
threshold are **not** adjacent spans:

```html
<div class="odai_total_song_border">
  <span>連打数</span>
  <span>  </span>          <!-- a spacer, and it is span 2 -->
  <span>90打以上</span>
</div>
<div class="odai_total_song_result"><span>146回</span></div>
```

Three spans, on all three captures and every condition in them. A reader that takes
`span:nth-of-type(2)` as the threshold gets two spaces; take the first and the last, or filter
empties.

The second shape gives **one threshold per song**, three to a condition, each with its own achieved
value — and here the pair *is* adjacent:

```html
<div class="odai_song_wrap">
  <div class="odai_song">
    <div class="odai_song_border_name"><span>可</span></div>
    <div class="odai_song_border_border"><span>18未満</span><span>-回</span></div>
    <div class="odai_song_border_border"><span>25未満</span><span>-回</span></div>
    <div class="odai_song_border_border"><span>30未満</span><span>-回</span></div>
  </div>
</div>
```

十段 uses both at once: 魂ゲージ and 不可 whole-course, 可 and 連打数 per song. So a condition is not
reliably one (threshold, achieved) pair, and a model that assumes it is cannot hold this page. The
HTML comment `<!-- 3曲通じての場合-->` is emitted before **both** shapes and is not a discriminator.

### The two condition blocks are class-identical

The best attempt's conditions and the per-condition bests use the same classes, with no id and no
wrapper class to tell them apart. The only discriminators are document order and the banner image
above each — `best_score_plate_640.png` for the first, `odai_score_plate_640.png` for the second.
They really do differ: 連打数 reads `146回` in the first and `172回` in the second on the same page.

### A dan you have not passed still renders the whole page

`dan_detail.php?dan=15` on an account that has not passed 十段 returns every block, filled with
placeholders. It is not an error and must not be read as one:

| | Earned | Not earned |
|---|---|---|
| `p.head_error` | empty | `スコアが登録されてないドン！` |
| `.total_score_score` | the score | `0` |
| six `.total_status` | numbers | `-` |
| per-song count table class (three per page, one a song) | `.scoreDetailTable` | `.scoreDetailTableNoClear` |
| per-song counts | `681回` | `-回` |
| `p.head_update_day` | a real timestamp | `スコア更新日時：----/--/-- --:--:--` |
| song titles | real | song 1 real; songs 2–3 `？？？`, genre class `noclear`, **level icon element absent entirely** |

`0` is what an unpassed dan prints for its total — never blank — so a reader that wants "unpassed" to
be an absence must map it deliberately, and `head_error` is the honest signal to map from. Why song 1
shows while 2–3 hide is unknown from one page.

One selector trap in that table: `scoreDetailTableNoClear` **contains** `scoreDetailTable` as a
substring, so `[class*="scoreDetailTable"]` — or any prefix match — hits the unpassed page too.
Match the class token exactly.

### The songs

`songLisrArea<genre>` carries a genre **name**, and it varies song by song within one page: `anime`
and `jpop` on 五級, `namco` on 四段. Do **not** treat the suffix as one of the score list's eight
genre slugs. **One** of the three captures emits something outside that set, and it emits two such
values at once: `dan-detail-15.html`, the unpassed 十段, whose 1曲目 is `classicoff` (a クラシック
title) and whose hidden 2曲目/3曲目 are `noclear`. The two passed captures are clean — `anime`,
`jpop`, `namco`, all in the set — so a parser tested only on those would never meet either value.
(An earlier version of this page said two of the three captures were affected; only one is.)
`classicoff` names exactly one song in all 59 captured pages, carrying it on `songLisrArea`
*and* on `songNameFont`, and it is not a value any `score_list.php` ever emits; the score list's
classic suffix is plain `classic`, and `_off` is the suffix on that genre's *unselected tab image*.
It looks like a template accident, but that is a guess. **Match the prefix and keep the rest as an
opaque string** — do not parse the genre out of it, and do not assume the eight known slugs are all
you will see. → [To be verified](To-Be-Verified)

The level is `level_icon_<n>` — **any level, not just おに**: 五級's three songs are all
`level_icon_2`. An ura chart shows `level_icon_5` *and* an inline `icon_ura_640.png` placed before
`.songName`, so there are two independent signals.

**A dan song carries no `song_no`.** No link, no id, no data attribute — only the title. Joining a
課題曲 back to the catalogue therefore runs into the ambiguous-title problem
([reading: history](Reading-History)).

### Two smaller corrections

The detail page does **not** carry my page's profile block — `mydon_area` appears zero times on all
three captures. Only `dan_top.php` has it, with `imgsrc_danlabel.php?taiko_no=<T>`.

The markup has a stray quote: `<img style="width:290px" " src="…best_score_plate_640.png" />`.
Lenient parsers recover; a strict one will not.

The entrance is easy to miss: on `index.php` it is a **banner image**, not a labelled menu button —
`<a href="dan_top.php"><img src="image/sp/640/banner_dani_640.png"></a>`, with the words 段位道場
existing only inside the art. `mypage_top.php` does not link `dan_top.php` at all, so the feature is
absent from the button grid where the others sit.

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

The page is a per-genre song list (~180 KB) where each level cell links to one chart's table:

```
rank_detail.php?song_no=S&level=L&genre=G&taiko_no=T&rank=1|2|3
```

> **Verified 2026-08-09 against captures**, which corrected three things this page used to say.

**`rank_list.php` carries no score data at all.** It is `score_list.php`'s template with the anchors
and images swapped: same `li.contentBox.songLisrArea<genre>`, same `.songName`, same ura padding —
but the level image is `status_10_b4…b0_640.png`, a fixed **difficulty plaque** (level 1→`b4` …
5→`b0`), identical whether or not you have played the chart. No crown, no rank, no played flag. So
the score list's parser cannot read it (its anchors are `rank_detail.php`, and `crown_button_` never
matches), and there is very little here worth parsing: the same genre's `score_list.php` already
gives every song, chart and ura flag. **Synthesise the `rank_detail.php` URLs from the song list you
already hold rather than fetching this page — but subtract the 双打 songs first.**

### The song set is not the score list's — 双打 has no ranking

**New 2026-08-09, and it corrects the "nothing here worth parsing" this page used to say flatly.**
The genre-1 ranking page lists **181** songs in **212** blocks, serving `status_10_b1…b4` 181 times
each and `b0` 31 times. The genre-1 score list lists **182** songs in **214** blocks, 182 and 32.
The whole difference is one song: **1238 【双打】 紅**, which does not appear on `rank_list.php` at
all — not as a block, not as a title, not as a number — while the score list gives it all five
levels. It is that genre's only 【双打】 title.

This is the rankings half of what the ◆双打譜面表示設定 help text states: 双打譜面 scores are
excluded from the 総合成績パネル and from the rankings ([settings](Writing-Settings)). The panel
half is confirmed independently on the profile page, where dropping the eight 双打 songs makes the
score panel reconcile exactly ([profile](Reading-Profile-and-MyDon)).

Two consequences:

- **A synthesised `rank_detail.php` URL for a 双打 chart is a request for a table that does not
  exist.** Filter titles beginning `【双打】` — or fetch the ranking list and diff it — before
  generating URLs. What the site actually answers for such a request is **unobserved**; nobody has
  made one.
- **`rank_list.php` is not information-free after all.** It gives exactly one thing the score list
  does not: which songs are ranked at all. That is worth one request per genre if you care, and
  nothing if you filter on the title prefix instead.

Only genre 1's ranking page is captured, so "双打 songs are omitted" is verified for one song in one
genre and inferred for the other seven from the site's own help text. A genre-5 or genre-6 ranking
capture would settle it outright.

**The staleness warning is on `rank_detail.php` only** — not on `rank_list.php`, which the earlier
text claimed. `rank_list.php` carries a different, site-wide banner about the 10:00 update time that
`score_list.php` also shows.

### `rank_detail.php` — the table

```
ul.rankingDetailArea                    exactly one; its absence is the missing marker
└── li.rankingDetailChild               exactly ten
    ├── .rankingDetailRank > span       "8955位"
    ├── .rankingDetailMydon > a[href]   ./user_profile.php?taiko_no=<T>   ← the only id
    ├── .rankingDetailScore
    │   ├── span                        the player name (leading/trailing tabs — trim)
    │   └── text node                   "950180点"  (no thousands separators)
    └── .rankingDetailMore > a[href]    ./score_detail.php?…  — OPTIONAL, often absent
```

The chart the table belongs to is **not** in the rows. It is in the header block:
`div.songNameBox<genre> h2.songNameFont<genre>` for the title — note `.songName` does not exist on
this page — with the difficulty from `icon_course02_<level>_640.png` and ura from an
`icon_ura_640.png` beside it. The `song_no` and `level` are spelled out in the paging hrefs.

**Which table you are holding is stated in the page:** `<input type="hidden" id="rank" value=N>`,
`1` Japan / `3` world (`2`, the prefecture, has not been captured). Read it rather than remembering
the request URL. The banner image is a poor second signal — Japan's is `rank_title_all_640.png`, the
world's `rank_title_world_640.png`, and the prefecture's is unknown.

**Ties do not share a position.** Two rows at 1015060点 read `2位` and `3位`. Position is a row
index, not a competition rank: expect no gaps and do not de-duplicate on it.

**`.rankingDetailMore`'s anchor is conditional and the rule is unknown.** Across the three captures:
one Japan page has 6 of 10 (rows 1, 5, 6 and 9 lack it), the other Japan page has 8 of 10 (rows 3
and 9 lack it), and the world page has all ten. Not "friends only" and not "self only" — this
account's own row, 8955th on the world page, has one. Most likely the other player's 公開設定,
unproven. The `div` is always emitted, so its emptiness carries no meaning either; treat the link as
optional and never use it to find row boundaries.

### It does not open on page 1

**`rank_detail.php` with no `page` does not reliably open on page 1.** Fetched for a chart where this
account sits at 8955th in the world table, it answered rows **8951–8960**, with `←page=895` /
`→page=897` arrows. So the default landing is at least sometimes your own placement, and a caller
that fetches the URL `rank_list.php` prints and assumes it has the top ten will be wrong. (The
「ベスト10」 button back to `page=1` is on all three captures, page 1 included — it is standard
furniture, not a sign that you have landed deep in the table.)

The two **Japan** captures behave the other way: both open on `1位`–`10位`, with an empty
`li.arrow.left` and only a `page=2` right arrow. Three captures, two behaviours. The obvious
reconciliation is that this overseas account holds no Japan placement and the server falls back to
page 1 — plausible, and unproven; a Japan-ranked chart on this account, or any `rank=2` capture,
would settle it.

Either way the rule for a client is the same and does not depend on which explanation is right:
**ask for `page=1` explicitly when you want the top, and read every position out of its row** rather
than inferring it from the row's ordinal on the page.

`taiko_no` is **required by `rank_list.php`** and **optional on `rank_detail.php`** — the site's own
paging links drop it, along with `genre`, and add `area=0`:

```
rank_detail.php?rank=1&area=0&song_no=1061&level=5&page=2
```

Paging is `.buttonArea.rankButton li.arrow.left|right a[href]`. There are **no page numbers and no
total** — nothing on the page says how many players are ranked. On the first page the `li.arrow.left`
is still emitted but holds no anchor, so **the missing `<a>`, not a missing `<li>`, is the signal**.

Your own row is not marked in any way — no class, no attribute. Match the `taiko_no` in
`.rankingDetailMydon a[href]` against your own.

Not yet seen: an **empty** ranking table (every capture returned a full ten), the last page's markup,
and anything at `rank=2`. For the songs it lists, `rank_list.php` links every level cell
unconditionally, so it says nothing about which *charts* of a listed song have a table — but it does
say which **songs** are ranked at all, by leaving 双打 titles out entirely (above).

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
