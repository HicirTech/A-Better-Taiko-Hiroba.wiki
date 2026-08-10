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
四段, FOURTH DAN). 玄人 / 名人 / 超人 / 達人 have no detail page: **all four of `dan=16`, `17`, `18`
and `19` were fetched and all four return `指定されたページは存在しません。`** (*executed
2026-08-09* for 17 and 18, which had never been tried before; the four captures are textually
identical, 2331 bytes each, differing only in the GTM `nonce` and the `css/style.css?dt=` stamp). So
"16–19 have no page" is now four probes rather than two extrapolated to four. `dan_detail.php`
**without** `dan` returns `パラメータが不正です。`

*Does not settle:* that these four values will never have a page — if the site adds one, the shell
goes away — nor what `dan>19`, `dan=0` or a negative `dan` return. Nobody has asked for those.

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
exactly (see `reference/dan-images/README.md` for the ground-truth table; its prose predated the
sweep and wrongly said 赤ドンダフル has no row text, corrected 2026-08-09):

- **A plate is a pure function of `(dan, state)`.** The same plate fetched twice is byte-identical,
  and — decisive — an unstamped 十段 plate fetched for two different accounts is **byte-identical
  too**. `taiko_no` only selects which state to render; the bytes are shared by everyone — *tested on
  one dan across two accounts*, which is what makes the caching safe to rely on for 十段 and a
  well-supported expectation, not a measurement, for the other eighteen.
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
  | the 140 captured pages | 51 dan lines | **all six**, but lopsidedly: 赤クリア 22, 金フルコン 11, 金クリア 10, 金ドンダフル 6, **赤ドンダフル 1, 赤フルコン 1** |

  *Recounted 2026-08-09 over the widened corpus, and it changes this row's answer.* The capture set
  used to carry three of the six; the prefecture-filtered searches added the other three, so all six
  tiers now have served row text on disk. **Prefer the sweep anyway** — one row each for 赤ドンダフル
  and 赤フルコン is an existence proof, not a distribution, and it is the sweep that supports the
  counts above. This page previously said the captures never carry those three, and before that said
  they carry none; both were true when written. The
  `reference/dan-images/README.md` beside these files recorded 赤ドンダフル as having no row text
  at all, which is the harvest-log answer (corrected 2026-08-09); and this page had made the same
  mistake again two bullets down, over the labels, where it is now corrected.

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
- **Neither image endpoint needs a session, and that is now measured rather than assumed.**
  *Captured 2026-08-09*: `imgsrc_dani.php?taiko_no=…&dan=9&img=0` and
  `imgsrc_danlabel.php?taiko_no=…` were fetched twice each — once from outside the browser with no
  cookie and a full browser User-Agent, once from inside the logged-in page with
  `credentials:"include"` — and the two answers are **identical to the SHA-256** (16730 B and
  4967 B respectively). `taiko_no` selects whose state to render; the bytes are public. So the
  nineteen-plate read is **cacheable and shareable across accounts and costs no session budget**, as
  long as `taiko_no` is passed explicitly — see [page map](Page-Map#generated-images), which sets out
  which generated images behave this way and which do not. Sampling many accounts costs nothing but
  politeness — and whether Hiroba rate-limits cookie-less image traffic at volume is untested;
  nineteen plates were **not** fetched that way.
- **The "no data" answer is a 43-byte 1×1 GIF** — a real one is on disk, `GIF89a` 1×1, for an
  account whose search row reads `段位なし`. The same 43 bytes were seen for a taiko number that
  does not exist; that half is a 2026-07-26 live-session note with nothing on disk behind it. Either
  way the response cannot distinguish the two, so it must never be read as proof that an account
  exists.
- **`img=` is not a state selector.** `img=1` is a different asset entirely (the current 課題
  banner, 436×100); `img=2/3/4/9` all fall back to the default plate. **Of the five values tried, none asks for a
  state an account has not earned** — so every plate has to come from an account that holds it. That
  is five probes, not a proof that no such parameter exists.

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

Three spans, on all four dan captures and every condition in them (*recounted 2026-08-09*, `dan=14`
included). A reader that takes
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

**Two of the four captured dan use both shapes at once, and it is not only 十段.** 十段 mixes
魂ゲージ and 不可 whole-course with 可 and 連打数 per song — and *captured 2026-08-09*, **九段
(`dan=14`) does the same**: six `.odai_total_song_wrap` beside two `.odai_song_wrap`. 五級 and 四段
carry the whole-course shape only (four and eight wraps, zero per-song). An earlier version of this
page, and of [the data model](Data-Model), presented the mixed layout as 十段's peculiarity; it is
not. So a condition is not reliably one (threshold, achieved) pair, and a model that assumes it is
cannot hold either page. The HTML comment `<!-- 3曲通じての場合-->` is emitted before **both** shapes
and is not a discriminator.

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
be an absence must map it deliberately, and `head_error` is the honest signal to map from.

#### The `？？？` is a property of 十段, not of not having passed it

*Captured 2026-08-09*, and it retires the obvious explanation. `dan_detail.php?dan=14` (九段) was
fetched on the same account, which has not passed it either: same `スコアが登録されてないドン！`, same
total of `0`, same `-回` counts, same `----/--/-- --:--:--` timestamp — **and it names all three
課題曲** (闇の魔法少女 / 雲の彼方の大地の風 / タベルナ2000). Zero occurrences of `？？？` in the
document.

Two unearned dan on one account, identical no-record markers, and only 十段 hides songs. So the
masking is **that dan's own property** — which matches the arcade, where 十段's second and third
課題曲 are hidden — and not a consequence of the player's progress. A reader must therefore accept
`？？？` as a legitimate song title on any dan, and must not treat it as a signal about the account.

*Does not settle*: why 十段 masks them, whether an account that has **passed** 十段 sees the real
names, or whether any other dan masks. Only dan 1, 9, 14, 15, 16 and 19 have ever been fetched.

One selector trap in that table: `scoreDetailTableNoClear` **contains** `scoreDetailTable` as a
substring, so `[class*="scoreDetailTable"]` — or any prefix match — hits the unpassed page too.
Match the class token exactly.

### The songs

`songLisrArea<genre>` carries a genre **name**, and it varies song by song within one page: `anime`
and `jpop` on 五級, `namco` on 四段. Do **not** treat the suffix as one of the score list's eight
genre slugs.

**Rewritten 2026-08-09 against the fourth dan capture, and it turns a guess into a rule.** This page
used to say that *one* of three captures emitted an off-set value and that it "looks like a template
accident, but that is a guess". With `dan-detail-14.html` on disk the four captures line up exactly
on whether the dan was **earned**:

| capture | earned? | `songLisrArea` suffixes |
|---|---|---|
| `dan-detail-1.html` (五級) | yes | `anime`, `jpop` |
| `dan-detail-9.html` (四段) | yes | `namco` |
| `dan-detail-14.html` (九段) | **no** | `namcooff` — all three songs |
| `dan-detail-15.html` (十段) | **no** | `classicoff`, then `noclear` on the two masked songs |

So **an unearned dan suffixes the genre slug with `off`**, on the song row and on `songNameFont`
alike, and 十段's masked 2曲目/3曲目 take `noclear` instead of a genre at all. That is not an
accident: `_off` is the same "inactive" suffix the score list puts on an *unselected genre tab
image*, and the site is rendering the row greyed. Two earned captures are clean and two unearned ones
are suffixed — 4/4, which is a small sample but no longer a shrug.

`classicoff` still names exactly one song in all 140 captured pages, and neither it nor `namcooff` is
a value any `score_list.php` ever emits — the score list's classic suffix is plain `classic`.

**Match the prefix and keep the rest as an opaque string** — do not parse the genre out of it, and do
not assume the eight known slugs are all you will see. A parser tested only on earned dan would meet
none of these. → [To be verified](To-Be-Verified)

The level is `level_icon_<n>` — **any level, not just おに**: 五級's three songs are all
`level_icon_2`. An ura chart shows `level_icon_5` *and* an inline `icon_ura_640.png` placed before
`.songName`, so there are two independent signals.

**A dan song carries no `song_no`.** No link, no id, no data attribute — only the title. Joining a
課題曲 back to the catalogue therefore runs into the ambiguous-title problem
([reading: history](Reading-History)).

### Two smaller corrections

The detail page does **not** carry my page's profile block — `mydon_area` appears zero times on all
four dan captures. Only `dan_top.php` has it, with `imgsrc_danlabel.php?taiko_no=<T>`.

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
already hold rather than fetching this page — and do *not* subtract the 双打 songs: this page omits
them, but `rank_detail.php` serves their tables anyway (below).**

### The song set is not the score list's — 双打 is missing from the ranking *list*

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

- **The omission is `rank_list.php`'s alone. `rank_detail.php` serves 双打 charts normally.**
  *Executed 2026-08-09*: `rank_detail.php` for **1238 【双打】 紅 level 4** returns a real 17 KB
  page — title `【双打】 紅`, a full ten-row table, ten distinct players — not the
  `指定されたページは存在しません。` shell. **So do not filter `【双打】` out before generating
  detail URLs; you would be discarding a table the site is willing to serve.**

  An earlier version of this bullet said the opposite — that such a URL "is a request for a table
  that does not exist" — while its own last sentence admitted nobody had ever made one. It was
  inferred from `rank_list.php`'s omission and published as a rule for client authors. One request
  refuted it. The pattern is this wiki's oldest failure: **a fact about one page asserted as a fact
  about the site.** Note also what survives — 双打 charts *are* excluded from the ranking **list**
  and from the profile panel, both still verified. The excluded-from-rankings sentence in the help
  text evidently means the song index, not the per-chart tables.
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
ul.rankingDetailArea                    exactly one — and **absent** when the table has no rows
                                        at all (below), which is the empty case's only marker
└── li.rankingDetailChild               ten on a full page — but **not a constant**:
                                        short tables run 1, 2, 3, 4 and 8 rows (below). Count them.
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
`1` Japan / `2` prefecture / `3` world — **all three captured** since 2026-08-09. Read it rather than
remembering the request URL. The banner image is a poor second signal, and worse than it looks:
Japan's is `rank_title_all_640.png` and the world's `rank_title_world_640.png`, both fixed, but the
prefecture's is **`rank_title_pref_<area>_640.png` — one image per prefecture**, with the prefecture
name drawn into the art (登録県別ランキング（<name>）). A matcher keyed on a fixed filename finds
nothing at `rank=2`.

> **`rank_list.php` spells the same field differently, and a straight lookup breaks on it.**
> *Measured 2026-08-10 while writing the parser.* The **detail** page writes a bare `1`, `2` or `3`.
> The **list** page writes `1` for Japan but **`226`** for a prefecture reading — the scope digit
> with the area id run onto the end of it (2 + 26 = the capture account's own prefecture). So on the
> list, read the first character as the scope and whatever follows as the area; on the detail page
> the area is not in this field at all and comes from the pager's `area=` instead.
>
> One prefecture list capture supports the split, so "the first character is the scope" is a reading
> of one sample. A one-digit area would give `25`, which parses the same way but nobody has seen.
> → [To be verified](To-Be-Verified)

**Ties do not share a position** — *on the one tie anyone has seen*: two rows at 1015060点 read
`2位` and `3位`. Position looks like a row index rather than a competition rank, so expect no gaps
and do not de-duplicate on it. One tie pair on one table is thin evidence for a site-wide rule, but
the advice it leads to (read each row's own 位, never infer it) is right either way.

### `.rankingDetailMore`'s anchor tracks the other player's `open_status`

**Settled 2026-08-09.** The anchor is emitted **exactly when that player's プロフィール公開設定
(`open_status`) is open** — i.e. exactly when `score_detail.php?taiko_no=<them>` would actually
render. The site is not hiding a link it could serve; it is omitting one that would land on an error
page.

How it was settled, in three steps:

1. **The property travels with the player, not the row.** One player lacks the anchor at position 1
   of the prefecture table *and* position 1 of the Japan table; another lacks it at positions 2 and 9
   of two different tables.
2. **Six of six.** `user_profile.php` was fetched for three players with the anchor and three
   without. All three without answer `※プロフィール非公開`, show no 太鼓番, no 大好きな曲 and no
   score panel; all three with are open pages.
3. **The decisive pair.** Following the link the anchor would have pointed at:
   `score_detail.php?taiko_no=<no anchor>&song_no=1061&level=5` returns the error shell
   `※プロフィール非公開のため閲覧できません`; the same request for an **anchor** player returns a real
   detail page (`crown_large_3`, `best_score_rank_8`, 1014560点).

**It is not 成績表示.** One of the anchor players has an open profile and a readable score detail but
**no `best_rank_score_*` panel** at all. So the anchor tracks `open_status`, and `disp_achievement` is
a separate switch that changes what the profile shows without touching the link.

*Does not settle:* six players, one date. An intermediate setting (friends-only, say) has never been
observed — this account follows none of the sampled players, so what a *friend* of a closed player
sees is untested. *(This line used to add "nothing here enumerates `open_status`'s values". Something
did: `settings.html`'s `<select name="open_status">` offers exactly `0` 設定しない (default) and `1`
設定する, written out on [settings](Writing-Settings) and [friends and players](Friends-and-Players).
[Home](Home) cites this exact sentence as the canonical case of the wiki asking on one page what it
answers on another — the correction reached two pages and missed this, the third.)*

The `div.rankingDetailMore` itself is emitted on **every one of the 117 rows across the 24 real
`rank_detail.php` captures** (*recounted 2026-08-09 over the widened corpus — it said 111 rows and
sixteen captures*), empty when there is no anchor, so its presence carries no meaning: treat the link
as optional and never use the div to find row boundaries.

### It does not open on page 1

**`rank_detail.php` with no `page` does not reliably open on page 1.** Fetched for a chart where this
account sits at 8955th in the world table, it answered rows **8951–8960**, with `←page=895` /
`→page=897` arrows. So the default landing is at least sometimes your own placement, and a caller
that fetches the URL `rank_list.php` prints and assumes it has the top ten will be wrong. (The
「ベスト10」 button back to `page=1` is on **every `rank_detail.php` capture that has at least one
row** — 20 of the 26 on disk, page 1 included; two of the remaining six are error shells and **four
are the zero-row tables below, which drop the button entirely**. So it is standard furniture on a
populated table, not a sign that you have landed deep in one — and *recounted 2026-08-09*, because
this line used to say "all sixteen real captures" from a corpus that had no empty table in it.)

The two **Japan** captures behave the other way: both open on `1位`–`10位`, with an empty
`li.arrow.left` and only a `page=2` right arrow. The **prefecture** captures behave like the Japan
ones — *captured 2026-08-09*, `rank=2` opened on page 1 both with and without an explicit `page`, and
the two answers hold the same rows.

So: three tables, one that opens deep and two that open at the top. The obvious reconciliation is
that this overseas account holds no Japan and no prefecture placement on the sampled chart and the
server falls back to page 1, while it does hold a world placement — plausible, and still unproven.
A chart where this account *is* placed in the Japan table would settle it; the `rank=2` capture did
not, because the account is unplaced there too.

Either way the rule for a client is the same and does not depend on which explanation is right:
**ask for `page=1` explicitly when you want the top, and read every position out of its row** rather
than inferring it from the row's ordinal on the page.

`taiko_no` is **required by `rank_list.php`** and **optional on `rank_detail.php`** — the site's own
paging links drop it, along with `genre`, and add `area=0`:

```
rank_detail.php?rank=1&area=0&song_no=1061&level=5&page=2
```

Paging is `.buttonArea.rankButton li.arrow.left|right a[href]`. There are **no page numbers and no
total** — nothing on the page says how many players are ranked.

### Walking the pages: the end signal, and the trap

**Both ends are signalled the same way, and the last page is now captured.** *Captured 2026-08-09*,
a four-row table (song 1521 at かんたん in one prefecture, the newest song in the catalogue):

```html
<div class="buttonArea rankButton"><ul class="clearfix">
  <li class="arrow left">   </li>     ← emitted, empty
  <li class="arrow right">  </li>     ← emitted, empty
  <li> … ベスト10 → …&page=1   … 自己成績へ → score_detail.php?… </li>
</ul></div>
```

**The `<li>` is always there; the missing `<a>` inside it is the signal**, at both ends. That was
already known for the left arrow on page 1; it now holds for the right arrow on the last page too.

**The trap: you cannot find the end by overshooting.** *Captured*: the same table requested at
`page=99` came back **byte-identical to `page=1`** apart from the per-response GTM `nonce`. The
server clamps rather than erroring, so a walker that increments until something breaks never breaks.
**Read the right arrow's anchor.**

**A chart with no table is an error, not an empty one.** Song 1521 has levels 1–4 and no ura;
`rank_detail.php?…&song_no=1521&level=5` answers the standard 2.2 KB
`指定されたページは存在しません。` shell — at status **200**, like every other shell on this site
([page map](Page-Map)).

### A zero-row table exists, and it is a **different container** from the error shell

**Settled 2026-08-09** — *executed*, eight more `rank=2` probes at the sparsest corners the catalogue
allows (the newest songs, low difficulties, the least populated prefectures). **Four came back with
no rows at all**, and they are on disk: `rank-detail-1430-lvl1-area29.html` (鳥取),
`rank-detail-1430-lvl3-area24.html` (島根), `rank-detail-1430-lvl2-area21.html` (佐賀),
`rank-detail-1519-lvl3-area27.html` (徳島). The same run also produced **one-row** tables
(`rank-detail-1520-lvl3-area19.html`, `rank-detail-1521-lvl3-area29.html`), where the previous floor
had been two.

A zero-row table is **not** the `指定されたページは存在しません。` shell and must not be detected as
one:

```html
<div class="contentBox"> 前日までのランキングです。本日のプレイ結果は明日反映されるよ。 </div>
<div id="error" class="contentBox errorArea">
  <img src="image/sp/640/caution_640.png" style="width: 50px; height: 50px; float: left;">
  ランキングデータがありません</div><!-- #error -->
```

- **`ul.rankingDetailArea` is absent entirely** — not an empty `<ul>`. Its absence is the marker, as
  the table sketch above already said.
- Everything else is intact: HTTP **200**, `<h1>ランキング詳細</h1>`, the per-prefecture banner
  (`rank_title_pref_29_640.png`), the song box, the difficulty icon, the nav buttons. The page
  rendered; it just has nothing to list.
- **The message lives in `div#error.contentBox.errorArea`, not in the `<h1>エラー</h1>` shell.** That
  matters more than the message does: a client that detects failures on the shell — the advice this
  wiki gives, and correctly — sees a perfectly ordinary page here and then finds no rows. **Detect the
  empty case on the absent `ul`, and read `#error`'s text to explain it.** The same container carries
  the empty-list text on [friends and players](Friends-and-Players) and 未プレイ on
  [score detail](Reading-Score-Detail); it is the site's in-page notice box, and the shell is its
  page-level failure. Two containers, two jobs.
- **The 「ベスト10」 button disappears** on a zero-row page — only 「自己成績へ」 is left — while a
  one-row page still has it. Another case of absence carrying a value, and a reason not to treat that
  button as fixed furniture.
- The out-links are still emitted, and **the server supplies `genre` even though the request did
  not**: `score_detail.php?song_no=1430&level=1&mode=0&area=29` and
  `rank_detail.php?rank=1|3&area=29&song_no=1430&level=1&genre=6`.
- Incidentally confirmed: **双打 charts have their own prefecture tables** — song 1430 is
  【双打】桂月 and `rank=2` serves it, empty in three prefectures and with rows in a fourth
  (`rank-detail-1430-lvl1-area19.html`, two rows). This is the same correction the 双打 paragraph
  above records, now at `rank=2` as well as `rank=1`.

Short tables otherwise keep the same `ul.rankingDetailArea` + `li.rankingDetailChild` structure as
full ones.

*Does not settle:* four instances, one date, all at `rank=2`. The ranking updates 毎日AM10:00 JST, so
the same URL may have rows tomorrow. **`rank=1` (Japan) and `rank=3` (world) were not probed for a
zero-row case** — intuitively harder to reach, but untried is untried — and nor was "zero rows plus
`page=2`".

Your own row is not marked in any way — no class, no attribute. Match the `taiko_no` in
`.rankingDetailMydon a[href]` against your own.

For the songs it lists, `rank_list.php` links every level cell unconditionally, so it says nothing
about which *charts* of a listed song have a table — but it does say which **songs** are ranked at
all, by leaving 双打 titles out entirely (above).

### `rank=2` — the prefecture table

**Captured 2026-08-09**, four fetches. It is the same table shape as the other two — one
`ul.rankingDetailArea`, `li.rankingDetailChild` rows, `.rankingDetailRank` / `.rankingDetailMydon` /
`.rankingDetailScore` / `.rankingDetailMore`, ten rows with no gaps — and everything specific to it
is in the `area` parameter:

- **`area=0` is rewritten by the server to your own prefecture.** The request sent `area=0`; every
  link on the response — paging, the `rank=1`/`rank=3` tabs, ベスト10 — came back carrying `area=26`,
  and `rank_list.php?…&rank=2` likewise emits `area=26` on all of its links. So the server resolves
  the caller's registered prefecture and echoes it. **Read `area` off the response**, not off your
  request.
- **`area` is caller-controlled, and any prefecture is readable by any account.** `area=13` returned
  a completely different ten players and a different banner — and it is now known *which* prefecture
  that is: **鹿児島県** (see the id table below; the capture was called
  `rank-detail-1061-lvl5-pref-area13.html`, whose `-pref-` implied it was the account's own 東京都
  table, and has been renamed `rank-detail-1061-lvl5-area13.html`). The range is **1–47**: `area=47`
  is valid, `area=48` returns the `指定されたページは存在しません。` shell.
- **`area` is *not* a JIS prefecture code.** The banners name themselves, and they disagree with JIS:
  `rank_title_pref_26_640.png` reads **東京都** (JIS 26 is 京都府) and `rank_title_pref_13_640.png`
  reads **鹿児島県** (JIS 13 is 東京都). The mapping is Namco-internal. **Do not generate it from a
  JIS table** — use the table below, which is the whole of it.
- **`rank_list.php?…&rank=2` carries no `rank_title*` banner at all** — the banner lives on
  `rank_detail.php` only. It lists the same 181 songs as `rank=1` and still omits 【双打】 紅.

#### The whole `area` numbering, from a capture we already had

**Settled 2026-08-09, and it did not need a request.** This page used to say the Namco-internal
numbering "would have to be enumerated banner by banner". It does not: `user_search.php`'s
`<select name="area_id">` lists **all 47 ids with their prefecture names**, and that select has been
on disk in `user-search-dan15.html` the whole time. The two numberings are **the same one** — the
three ids where a `rank_detail.php` banner independently names itself agree exactly (26 東京都,
13 鹿児島県, 47 和歌山県), which is what closes the
[settings](Writing-Settings) question of whether `area_id` and `area` were even the same scheme.

| id | 県 | id | 県 | id | 県 | id | 県 |
|---|---|---|---|---|---|---|---|
| 1 | 愛知県 | 13 | 鹿児島県 | 25 | 千葉県 | 37 | 福井県 |
| 2 | 青森県 | 14 | 神奈川県 | 26 | 東京都 | 38 | 福岡県 |
| 3 | 秋田県 | 15 | 岐阜県 | 27 | 徳島県 | 39 | 福島県 |
| 4 | 石川県 | 16 | 京都府 | 28 | 栃木県 | 40 | 北海道 |
| 5 | 茨城県 | 17 | 熊本県 | 29 | 鳥取県 | 41 | 三重県 |
| 6 | 岩手県 | 18 | 群馬県 | 30 | 富山県 | 42 | 宮城県 |
| 7 | 愛媛県 | 19 | 高知県 | 31 | 長崎県 | 43 | 宮崎県 |
| 8 | 大分県 | 20 | 埼玉県 | 32 | 長野県 | 44 | 山形県 |
| 9 | 大阪府 | 21 | 佐賀県 | 33 | 奈良県 | 45 | 山口県 |
| 10 | 岡山県 | 22 | 滋賀県 | 34 | 新潟県 | 46 | 山梨県 |
| 11 | 沖縄県 | 23 | 静岡県 | 35 | 兵庫県 | 47 | 和歌山県 |
| 12 | 香川県 | 24 | 島根県 | 36 | 広島県 | | |

*Evidence class:* **captured** — copied out of the `<select>`, which also holds a 48th option,
`指定なし` with the empty string, for "no filter". The ids are alphabetical by the prefecture's
*rōmaji* reading (aichi, aomori, akita, ishikawa, ibaraki…), which is why they look scrambled next to
JIS. *Does not settle:* that the ranking endpoint accepts nothing outside 1–47 — `area=48` answers
the `指定されたページは存在しません。` shell, which is one probe above the range and none below it —
nor that the two numberings will stay aligned; three ids were cross-checked, not forty-seven.

**What this did *not* settle is the question that was asked.** [To be verified](To-Be-Verified) had
this down as "what an account with **no** registered prefecture gets". This account **has** one —
area 26 — even though its settings page shows a non-Japanese `country_code` and a hidden `area_id`
of `0` and offers no 都道府県 selector. So the no-prefecture case could not be produced here, and it
is not even established that such an account exists.

**And it opened a new question, which the next round mostly answered.**

*Captured 2026-08-09.* Every player in the two 東京都 (area 26) tables whose profile is open was
fetched — **eight** of them — and their `都道府県` compared with the table they were sitting in:

| 都道府県 on their profile | players |
|---|---|
| **東京都** — agrees with the table | 1 |
| 神奈川県 / 千葉県 / 愛知県 / 茨城県 ×2 / 埼玉県 | 6 |
| **`未設定`** | 1 |

(The other nine players sampled off those tables carry `※プロフィール非公開` and no region line at
all.)

**They are not the same field.** Seven of the eight disagree with the table they appear in — this
page previously recorded *two* such players, having sampled fewer, and missed 愛知県, 千葉県 and
埼玉県. The decisive one is the eighth: a player whose profile reads **`都道府県 ：未設定`** is
nevertheless in the 東京都 table. **A field the player never set cannot be what put them there**, so
the ranking's 登録県 has some other source.

**Where it comes from is a hypothesis, and it is worth labelling as one.** 登録県 behaves like
something derived from *where you play* — a cabinet's or registering store's prefecture — while the
profile's 都道府県 is a self-declared display field. The supporting circumstance is this account: its
settings ship `area_id=0`, a non-Japanese `country_code` and **no 都道府県 control at all**, and it
still resolves into area 26. **That is consistent with the hypothesis and does not establish it** —
"the prefecture of the store where the card was first registered, fixed thereafter" predicts the same
observations. Nothing on the site exposes 登録県 as a field; it is drawn into the banner image and
nowhere else, so no request reads it directly.

*Also captured, first observations of two renderings:* `都道府県 ：未設定` is how the profile shows
that field unset, and an overseas player's line is labelled **`国・地域 ：<country>`** rather than
`都道府県` ([friends and players](Friends-and-Players)).

**Still open**, and it is the judgment experiment: whether one player can appear in **two different
prefectures'** tables. That is what separates "登録県 is a property of the player" from "…of the
score". Nobody has run it. → [To be verified](To-Be-Verified)

## For this project

- Both are **read-only, low-value-per-request, and rarely changing** — long TTL, never part of a
  routine sync.
- A dan needs its **own model** (`DanRecord`), not a `Score` with three songs bolted on: thresholds,
  achieved-against-threshold, per-condition bests and a real timestamp have no counterpart in the
  score pages. Fifteen detail pages cover a player's whole dan history.
- The prefecture ranking's `area` is **caller-controlled**, so it is not really "your" table — any
  prefecture's is readable, and `area=0` just means "resolve mine". Do not assume an overseas account
  has nothing there: the capture account ships `area_id=0` in [settings](Writing-Settings) and still
  resolves to area 26. What an account genuinely without a prefecture gets is unknown.

Open questions about this page are collected in [To be verified](To-Be-Verified).

## Screenshot

![Dan detail page](images/dan-detail.png)

*`dan_detail.php?dan=9` — 四段. The plate carries 合格 in red, which exists only as pixels. Below it:
the best attempt, each condition against what was achieved, the three songs, the update timestamp,
and a second block of per-condition bests.*
