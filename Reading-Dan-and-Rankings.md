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
through `15` = 十段. 玄人 / 名人 / 超人 / 達人 have no detail page; `dan=19` returns
`指定されたページは存在しません。` `dan_detail.php` **without** `dan` returns
`パラメータが不正です。`

A dan page carries the best attempt (合計スコア, 魂ゲージ, 叩けた数), the three songs with a full
count block each, and a **`スコア更新日時` timestamp** — one of the very few real timestamps on the
site. A second block below records the best result per condition.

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
- The prefecture ranking depends on the `area_id` set in [settings](Writing-Settings); an account
  with no prefecture (an overseas account, for example) may have nothing meaningful there.

Open questions about this page are collected in [To be verified](To-Be-Verified).
