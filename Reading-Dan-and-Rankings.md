# Reading: dan and rankings

Two read-only corners that sit next to the score data: 段位道場 (the dan course) and the ranking
tables reachable from each genre's score list.

## Dan — `dan_top.php` (Verified 2026-07-25)

A board of 19 dan panels, in order:

```
FIFTH KYU  FOURTH KYU  THIRD KYU  SECOND KYU  FIRST KYU
FIRST DAN … TENTH DAN
KUROTO  MEIJIN  CHOJIN  TATSUJIN
```

Each panel links to `dan_detail.php?dan=N`, `N` = 1…19 in that order (1 = 五級, 19 = 達人).
`dan_detail.php` **without** `dan` returns `パラメータが不正です。` — the parameter is required.

The page header carries the same profile block as [my page](Reading-Profile-and-MyDon), so the dan
label there and the dan board agree.

`dan_top.php` has no `_tckt`: dan is not writable from the web. Whether a dan is passed is decided
at the arcade.

**To confirm:** the structure of `dan_detail.php` — the three songs, the pass conditions, and how a
cleared / red-cleared / gold-cleared state is marked.

## Rankings — `rank_list.php` (Verified 2026-07-25)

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

**To confirm:** the row structure of the ranking table and whether it is scoped per song or per
genre.

## For this project

- Both are **read-only, low-value-per-request, and rarely changing** — long TTL, never part of a
  routine sync.
- The prefecture ranking depends on the `area_id` set in [settings](Writing-Settings); an account
  with no prefecture (an overseas account, for example) may have nothing meaningful there.
