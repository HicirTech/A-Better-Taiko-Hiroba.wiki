# Data model

What the app stores, and how each Hiroba page projects onto it. The `Reading-*` pages say what each
page **contains**; this page says what shape that data takes once it is ours. The two are kept in
step: a parser that proves either page wrong corrects the wiki in the same piece of work.

The one idea that shapes everything here: **pages are viewports onto entities, not entities
themselves.** Several pages fill the same entity at different fidelity, and one page can touch
several entities. Cutting the model per page would store the same score three ways and then need
glue to reconcile them.

## The entities

```
Player  (key: taiko_no)
├─ Profile      identity + Hiroba-computed summary    ← mypage_top.php
├─ Costume      3 colours + 5 slots                   ← mypage_kisekae.php  (read and write)
├─ DanRecord    optional; its own model, not a score  ← dan_top.php / dan_detail.php
└─ Score        one per Chart this player touched     ← score_list / score_detail / history_recent

Song    (key: song_no)   title + genre(s)             ← score_list.php, one page per genre
└─ Chart  (key: song_no × level, level 1–5)           ura is level 5 and shares the song's song_no
```

- **Player** is keyed by taiko number. One Bandai Namco session can hold up to three players
  ([Authentication and accounts](Authentication-and-Accounts)); everything below hangs off one
  player and stays browsable offline.
- **Profile** carries the player's two favourites as well, since my page is where both are displayed
  ([favourite songs](Writing-Favorite-Songs)). They are shaped differently because the page gives
  different things: `favoriteSong` is the one 大好きな曲 and is **nullable** — unset is an ordinary
  state, and the block does carry the song number, so this one can be a reference. The お気に入り
  folder arrives as **titles in page order and nothing else**, so it is stored as titles; turning
  those back into numbers means the catalogue and its ten ambiguous titles
  ([reading: history](Reading-History)), which is why a folder write reads its state from the
  editor instead.
- **Song** comes from the score lists — there is no readable catalogue page of its own. The
  catalogue changes when Namco adds or retires songs — occasional, never daily — so it is cached
  hard, and a re-read is **folded** into what is known rather than replacing it: identity is the
  song number, genres accumulate, and one genre page is authoritative only for its own genre
  ([Reading: score list](Reading-Score-List)).
- **Chart** is the playable unit. Ura difficulty is not a second song: same `song_no`, `level=5`.
- **Score** is one entity with three viewports; see the fidelity table below.
- **DanRecord** is deliberately separate: 段位道場 is its own game mode, its record (per-condition
  thresholds and results) does not fit a score, and **having no dan is normal**
  ([Reading: dan and rankings](Reading-Dan-and-Rankings)). Its clear state — `none` plus the six
  combinations of 赤/金 tier × クリア/フルコン/ドンダフル achievement — comes from the **plate
  image**, not from HTML: the dan is read by matching the name's glyphs against measured
  templates, the state from the stamp's structure. The current dan is derived as the highest
  stamped plate and cross-checked against the my-page label.

## Score: one entity, three viewports

| Viewport | Page | Fills |
|---|---|---|
| List | `score_list.php?genre=N` | crown state, and the score rank where the chart carries one — the same image name holds both |
| Detail | `score_detail.php?song_no=S&level=L` | everything: crown, rank, high score, hit counts, play options |
| Recent | `history_recent_score.php` | everything the detail has, for the last 5 plays — plus サポート譜面, which **only this page exposes**; but it names no `song_no` |

Consequences the model must carry:

- A score known only from the list is **legitimately partial** — crown and score rank present, the
  rest unknown. Partial is a normal state, not an error.
- So the score rank sits on the score beside the crown, **not inside the record** the detail page
  fills. A list reading knows the rank while knowing nothing about the high score or the counts;
  putting the rank in the record would make a knowable value unreachable.
- Sync fills detail only where the incremental decision says the chart changed; recent plays are the
  cheapest full-fidelity delta. Recency there is positional — the rows carry no timestamp; the only
  dated feed Hiroba has is the titles-obtained tab ([Reading: history](Reading-History)).
- The recent page is also the only source for the サポート譜面 option, so the model carries it as
  unknown (`null`) wherever the source page cannot see it.
- A recent row is a full record **without a key**: the page carries no song number anywhere, so the
  row is its own reading (`RecentPlay`) and becomes a Score only once its title resolves to a
  `song_no`. The viewport that knows the most about a chart is the one that can least identify it.
- Each score remembers which fidelity it holds and when it was last filled, or sync cannot know what
  to fetch next.

## Crown: one value, two marker families

One enum: `none · played · silver · gold · donderful`. Three pages encode it three different ways:

| Page | Markers | Note |
|---|---|---|
| List | `crown_button_<state>[_<rank>]` — states `none / played / silver / gold / donderfull` (**two l's**) | `played` is its own state — played but never cleared; the suffix is the score rank (#53) |
| Detail | `crown_large_<N>` with N = 0 none · 1 silver · 2 gold · 3 donderful | **has no `played`**: N=0 covers both never-played and played-uncleared; `stageCnt > 0` is what tells them apart. The per-section blocks repeat `crown_large_*` below the main one — first in document order is the record |
| Recent | `crown_0<N>` with N = 1 none · **2 gold · 3 silver** · 4 donderful | its own numbering, the middle two swapped against the detail page |

The asymmetries are facts about the pages, spelling included — the model keeps one vocabulary and
every parser translates its page's names. A merge that ignores `played` silently loses exactly the
state a "what have I touched but not cleared" view needs.

## Snapshots, not derivations

The profile page carries crown counts and rank counts **computed by Hiroba over the whole account**.
The local cache may legitimately cover less (fewer genres synced, an interrupted run), so the two can
disagree without either being wrong. The summary is stored as its own snapshot with its fetch time —
never derived from cached scores, and never used to "correct" them.

## Named but not shaped

Rewards, friends, competitions and challenges, news and title history are mapped in their `Reading-*`
pages but get no model until something consumes them. They exist here as names only, so that shaping
them later is an addition, not a rework.
