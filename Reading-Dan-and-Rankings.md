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

Each panel is a server-rendered image keyed to the account:

```
imgsrc_dani.php?taiko_no=<T>&dan=<N>&img=0
```

The pass state, and its clear colour, are baked into that image — there is no class, text or flag on
the board to read. The same is true of the dan label on [my page](Reading-Profile-and-MyDon). The one
place a clear state appears as **text** is somebody else's row in the
[friend list](Friends-and-Players): `段位：九段(赤クリア)`. To know your own, open the detail page and
read the numbers.

A passed dan's plate carries the word **合格** in red or gold — red for a normal clear, gold for the
better one. That is pixels, not markup. Two ways out, neither built yet:

1. **Derive it.** The detail page gives every condition and what you achieved against it; a dan is
   passed when all of them are met. This needs no image work and should be tried first.
2. **Read the plate.** Recognising 合格 and its colour in `imgsrc_dani.php` is a small, bounded
   image-recognition job — the plate is server-rendered, so it is pixel-stable per state. Worth
   keeping as an idea for later, not a dependency.

### A dan is its own thing, not a score

段位道場 is a separate game mode, and its record does not fit `ScoreDetail`. `dan_detail.php?dan=N`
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
not a single attempt. The songs are `level_icon_4` — おに.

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
- A dan needs its **own model**, not a `ScoreDetail` with three songs bolted on: thresholds,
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
