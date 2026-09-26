# Data model

What the app stores, and how each Hiroba page projects onto it. The `Reading-*` pages say what each
page **contains**; this page says what shape that data takes once it is ours. The two are kept in
step: a parser that proves either page wrong corrects the wiki in the same piece of work.

The one idea that shapes everything here: **pages are viewports onto entities, not entities
themselves.** Several pages fill the same entity at different fidelity, and one page can touch
several entities. Cutting the model per page would store the same score three ways and then need
glue to reconcile them.

**This page describes the model; it is not the model.** The shapes live in
`packages/core/src/hiroba-models/`, and the parsers in `packages/core/src/hiroba-dom-parser/` were
built from this page. So where the two disagree the disagreement is worth naming rather than
smoothing over, and this page says which side is which — what the model holds today, and what the
captured pages actually serve.

## How to read a claim here

Same ladder as [writing data](Writing-Data#how-to-read-a-claim-on-this-page), strongest first:
**executed** request > **captured** page under `reference/hiroba-pages/` > **live-session** note >
**site JS**. Site JS says what the site would *send*, never what the server *answers*. A claim about
what the model holds is checkable a fifth way — by reading the source file named beside it — and
that is a fact about our code, not about Hiroba.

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

- **Player** is keyed by taiko number. One Bandai Namco session can hold several players
  ([Authentication and accounts](Authentication-and-Accounts)). Every entity above carries its own
  `taikoNo` rather than hanging off an implicit current player — see
  [one player, and the others](#one-player-and-the-others) for what that does and does not buy.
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
  templates, the state from the stamp's structure. What the record itself can hold is where the
  model and the pages come apart — see [dan conditions](#where-the-model-breaks-dan-conditions).

**Not on that tree, and it is not an oversight to leave unmarked: what the account *owns*.** The
reward catalogues — five, plus the title-parts tab — are captured now and are the site's statement of what a write is allowed to
set — owned titles, unlocked costumes, tones, hidden songs and hidden ura charts
([rewards and unlocks](Reading-Rewards)). No entity above has anywhere to put it. That is a real
cost rather than a tidy deferral, because [writing data](Writing-Data) requires that a title is
owned and a costume unlocked **before** any POST, and the model cannot hold the answer to either
question. See [named but not shaped](#named-but-not-shaped).

## One player, and the others

The old wording here was *everything below hangs off one player*. The evidence tree has since grown
another player: `other-player/user-profile-p308.html` and two of that account's genre score lists.
So the question is now worth answering rather than assumed away.

**Structurally the model is already multi-player.** `Profile`, `Score`, `Costume` and `DanRecord`
each carry a `taikoNo` field, so a second player's rows have somewhere to sit and would not collide
with the first's. Nothing keys on "the current account".

**Readers for another player's pages exist now; this section said "nothing yet" and went stale when
the first one landed** (*corrected 2026-09-26*). Another player's profile has its own reader and its
own `PublicProfile` (#63), the friend-list and search rows are read (#62), so are the ranking tables
(#64), and since #72 so is their score detail page. The two obstacles below were real, and they are
why those readers are shaped as they are:

- **`user_profile.php` needs its own reader.** Its markup diverges from my page's in ways that make
  the my-page parser refuse it outright. It renders the silver crown count as
  `class="silver_crown_coun"` — **no final `t`**, while `gold_crown_count` and
  `donderful_crown_count` beside it are spelled in full and my page spells all three in full — and
  `parseProfilePage` selects `.${kind}_crown_count`, so it fails on a block that is plainly there.
  Its 大好きな曲 is not my page's block either: zero `div.favoriteSong`, zero `<h2>`, **no song
  number in that block**, only a shared `ul#songList`. And there is no お気に入り folder and no medal
  at all. The *page* does carry song numbers, just not there — an undocumented `div#news` block holds
  three `score_detail.php?song_no=…&level=…&taiko_no=…` links, which is keyed, parseable score data
  about another player sitting on their profile.
  Details on [friends and other players](Friends-and-Players).
- **Score lists are readable across accounts already** — `score_list.php?taiko_no=T` — but the
  detail link's query string reorders (`song_no & level & taiko_no & genre` instead of
  `song_no & level & genre`), which is why that parser reads parameters by name.

**Reading them is still the user's choice, never a default**: another player's data is other
people's data ([fetch safety](Fetch-Safety)). And the model did have to change, twice, where this
section once said it would not: the profile got its own `PublicProfile` rather than a `Profile` full
of nulls my page never produces, and the score record's four play counts became nullable, because
another player's detail page, on the one capture there is (one player, 2026-08-09), does not print
them ([below](#score-one-entity-three-viewports)).

## Score: one entity, three viewports

| Viewport | Page | Fills |
|---|---|---|
| List | `score_list.php?genre=N` | crown state, and the score rank where the chart carries one — the same image name holds both |
| Detail | `score_detail.php?song_no=S&level=L[&taiko_no=T]` | on my page, everything: crown, rank, high score, hit counts, play options. **On another player's, four counts fewer on the one capture** (one player, 2026-08-09; whether that is the page's rule is not known) — see below |
| Recent | `history_recent_score.php[?page=N]` | everything the detail has, five rows to a page — plus サポート譜面, which **only this page exposes**; but it names no `song_no` |

Consequences the model must carry:

- **`detail` is not "every field known".** Another player's detail page printed no play, clear,
  full-combo or donderful-combo count on the one capture there is (*captured 2026-08-09, one player*;
  recounted for #72 on 2026-09-26), so a `Score` read from it carries those four as **null** — never
  0, which would be stored as a fact about the player. The rest of the record is the same shape as
  mine. Why they are missing is not known, and there are three candidates: the page's rule for
  other players, that player's settings, or the request, which carried no `other=1&mode=0`. A
  capture of a player whose profile reads as fully open would settle the settings, and the same
  chart fetched again with `&other=1&mode=0` the request
  ([score detail](Reading-Score-Detail#another-players-page)). A sync asking "is this chart
  complete?" reads the nulls, not the fidelity.
- A score known only from the list is **legitimately partial** — crown and score rank present, the
  rest unknown. Partial is a normal state, not an error.
- So the score rank sits on the score beside the crown, **not inside the record** the detail page
  fills. A list reading knows the rank while knowing nothing about the high score or the counts;
  putting the rank in the record would make a knowable value unreachable.
- Sync fills detail only where the incremental decision says the chart changed; recent plays are the
  cheapest full-fidelity delta, **and the delta is as deep as you are willing to page, up to a hard
  floor of 1000 charts** — the feed's last real page is 200 and `page=201` clamps back to page 1
  (*executed 2026-08-09*, [reading: history](Reading-History)). A client that has fallen further
  behind than that has to go back to the genre lists; the model cannot assume the recent feed reaches
  everything. See below.
  Recency there is positional — the rows carry no timestamp, and the row order has never been shown
  to be chronological ([Reading: history](Reading-History) sets out why the two history feeds cannot
  both be newest-first). **No score page carries a date.** Two pages elsewhere do: the
  titles-obtained tab, to the day and hedged with 頃, and `dan_detail.php`, which stamps
  `スコア更新日時` to the second ([dan and rankings](Reading-Dan-and-Rankings)).
- The recent page is also the only source for the サポート譜面 option, so the model carries it as
  unknown (`null`) wherever the source page cannot see it.
- A recent row is a full record **without a key**: the page carries no song number anywhere, so the
  row is its own reading (`RecentPlay`) and becomes a Score only once its title resolves to a
  `song_no`. The viewport that knows the most about a chart is the one that can least identify it.
- Each score remembers which fidelity it holds and when it was last filled, or sync cannot know what
  to fetch next.

### The recent page is not a five-row window

An earlier version of this page called `history_recent_score.php` the last five plays, and shaped
the sync bullet around a fixed window. **It paginates.** *Captured*: `history-recent-page2.html`
holds a genuinely different five from the **August** page-1 capture, same markup, same five-row
shape — and its pager links `history_recent_score.php?page=3`. Page 1's pager links `page=2`.

**How far back it goes is now settled: the last real page is 200, and `page=201` clamps to page 1.**
*Executed 2026-08-09.* Every page fetched from 1 to 200 returned five rows and a live `rel="next"`;
seventeen values from 201 to 300 all returned page 1, identical apart from the per-response GTM
`nonce` (which is fixed-width, so the length matched every time). So the feed holds **1000 charts**
and no more. (This paragraph previously said "at least 150, no end found, still going at page 30",
which was true of the walk rather than of the feed; it also said "byte for byte", which cannot be
literally true of a page carrying a per-response token.) The measured price is one request and
~28 KB per five charts ([reading: history](Reading-History)).

**Whether 1000 is a cap or this account's whole history is not settled** — the score list holds ~1,181
crowned charts, so the feed is short of it, which is suggestive and is not proof. Either way the model
must not assume the recent feed reaches everything.

Two cautions the raw fact does not carry. There are **two** page-1 captures, and page 2 *does* share
a title with the July one — the same chart, at a better score, two weeks later. And the two August
captures were taken about two hours apart, so their not overlapping is evidence they are adjacent
pages, **not** evidence the feed held still between the reads
([reading: history](Reading-History)).

Five rows is the **page**, not the history. The sync consequence is a good one: a client that has
been away can walk pages at full fidelity until it meets something it already knows, instead of
falling back to eight genre lists.

**But the model cannot say where a row came from.** `RecentPlay` carries title, genre, level, crown,
rank and record, and no ordinal of any kind; `parseRecentPlaysPage(html)` is not told which page it
was given; `scoreFromRecentPlay` produces a `Score` whose only time field is `fetchedAt`. So
recency survives only as the order of one array, within one parse. **"The sixth-most-recent play" is
currently inexpressible** — it is on page 2, and nothing the model stores distinguishes it from the
first. Anything that wants an ordered play history across pages needs a position the model does not
yet have, and the position has to come from the request (which page, which row), because the page
itself carries no timestamp and no number.

Two things to add to that, both of which make the gap wider rather than narrower.

**The model's own comments have not caught up — in two places, and the second is worse.**
`ScoreFidelity` in `packages/core/src/hiroba-models/score.ts` still glosses `recent` as
"everything, for the last five plays". That is the reading this section retracted; the shape is
unaffected — `Score` was never given a window — but a doc comment is where the next reader looks,
and it currently says the thing that was wrong.

The second is in `packages/core/src/hiroba-dom-parser/recent-plays-page.ts`, whose header calls
`history_recent_score.php` "the last five charts played, **newest first**". That repeats the retracted
window *and* asserts an ordering, which is precisely what the paragraph below says nobody has
demonstrated. A parser's own header comment is the most authoritative-looking place on the site's
worst-evidenced claim. Both comments are settleable by editing them; neither changes a shape.

**And the order itself is still not proven for this page**, though it is better supported than it
was. *Captured 2026-08-09*: `history_gettitle.php` **is** proved reverse-chronological — all 229 of
its dated rows are non-increasing in document order — but that is the tab that carries dates.
`history_recent_score.php` carries none, so **no capture of it can ever prove its order**; what
supports newest-first there is positional drift across three page-1 captures (one chart moved from
position 1 to position 37 in two weeks) plus the user's own testimony. That is *testimony and
corroboration*, explicitly weaker than the `gettitle` result, and it does not exclude the finer rule
"ordered by the most recent play *of that chart*, ties arbitrary". `history_mynews.php` is now
**strongly evidenced** as newest-first — 2026-08-09, its six title events matched against
`gettitle`'s six newest dated rows, in order and across a page boundary. Read that at its real
strength: those six dates fall into only **two** groups (08/04 ×2, 08/02 ×4), so the dates alone
establish that the pair precedes the four; the exact agreement *within* the four is two feeds
agreeing rather than either being checked against a clock (1 chance in 24 if they were independent).
Strong, but not the same thing as `gettitle`'s own 229-row proof. So of the two feeds only this one's
order is even close to settled, and the contradiction between them now rests entirely on best-score
rows, which nothing can date. Two captures of both tabs back to back with a known play in between remains the
experiment that would settle it ([reading: history](Reading-History)).

So "order of one array" is the most the model *can* carry, and it is probably the right order. Prefer
it to nothing, do not build a timeline on it, and carry the question
([to be verified](To-Be-Verified)).

One more source worth naming so it is not mistaken for a fourth viewport: `history_mynews.php` rows
link `score_detail.php?song_no=S&level=L&…`, so that tab knows **which** charts changed, with a key,
without the catalogue — but its score sits inside a Japanese sentence. Treat it as a change cursor,
not as a record source ([Reading: history](Reading-History)).

## Crown: one value, two marker families

One enum: `none · played · silver · gold · donderful`. Three pages encode it three different ways:

| Page | Markers | Note |
|---|---|---|
| List | `crown_button_<state>[_<rank>]` — states `none / played / silver / gold / donderfull` (**two l's**) | `played` is its own state — played but never cleared. The suffix is the score rank, except `0`, which means **no rank**: *captured*, `played_0` occurs **18 times** across the eight genre lists on disk. `none` carries no suffix at all |
| Detail | `crown_large_<N>` with N = 0 not cleared · 1 silver · 2 gold · 3 donderful | **has no `played`** marker of its own. N=0 has only been served for played-uncleared charts (two captures); a never-played chart's page carries **no crown image at all** (one capture). So the image's presence separates the two, and on my page the play count agrees — `.stage_cnt` on the page, `stageCount` in the model — which my page's reader still asks. *Recounted 2026-09-26*: this cell used to say N=0 covers both never-played and played-uncleared, which no capture shows. **Another player's page printed no play count on the one capture there is** (one player, 2026-08-09). Its reader asks the count wherever that page prints one, as my page's reader does; where none is printed, N=0 reads as `played` on the crown image being present at all — an inference, since only N=3 has been served there. The per-section blocks repeat `crown_large_*` below the main one — first in document order is the record |
| Recent | `crown_0<N>` with N = 1 none · **2 gold · 3 silver** · 4 donderful | its own numbering, the middle two swapped against the detail page |

The asymmetries are facts about the pages, spelling included — the model keeps one vocabulary and
every parser translates its page's names. A merge that ignores `played` silently loses exactly the
state a "what have I touched but not cleared" view needs.

**One of those thirteen mappings has never appeared in served markup** — down from four, then two,
over 2026-08-09 — and the model should not be read as certain where the evidence is not.

Captured, and cross-checked on six charts across pages — including one chart read at all three
fidelities inside a quarter of an hour: `crown_02` = gold and `crown_03` = silver on the recent page,
and `crown_large_1` = silver and `crown_large_2` = gold on the detail page.

**Newly served, 2026-08-09** — the whole `crown_large_0..3` vocabulary is now observed:

- **`crown_large_0`**, on two played-but-never-cleared charts of the capture account. That matters
  more than it looks, because the `played` rule in the table above — `crown_large_0` with
  `stageCount > 0` is played — used to rest on a marker no page had served. It now rests on served
  markup. (This bullet used to state the rule as `crown_large_0` covering never-played too, which
  no capture shows; *corrected 2026-09-26*.) Better still, the *never*-played capture carries
  **no `img.crown` element at all** plus a `div#error.errorArea` reading 未プレイまたは同期中です。, so
  on the detail page the two states also separate by the crown's **presence**, without consulting the
  play count ([score detail](Reading-Score-Detail)).
- **`crown_large_3`**, on another player's donderful chart, beside `best_score_rank_8`.

Still never served, in any capture:

- `crown_04` on the recent page — it rests on icon art matching `crown_large_3` (which is at least
  now a served image rather than only an icon file). **`crown_01` came off this list on 2026-08-09**:
  two recent-play rows serve it, both with a clear count of zero, so played-but-not-cleared is measured
  ([Reading: history](Reading-History) shows the working).

The vocabulary accepts both; nothing has confirmed them.

### Score rank: seven buckets the site never names

`ScoreRank` is 2–8 plus "none", and that is all any Hiroba page will ever give you — a digit in a
crown filename, a digit in a `best_score_rank_<N>` image name, a digit in a `best_rank_score_<N>`
class. **No page names the ranks in text**, the icons carry no `alt`, and there is nothing to parse.
The names were read off the icon images on 2026-08-09 (白粋 / 銅粋 / 銀粋 / 金雅 / 桃雅 / 紫雅 / 虹極
— [score list](Reading-Score-List#the-seven-ranks-have-names-and-no-hiroba-page-says-them)).

The consequence for the model is small but worth stating: a display name for a rank is **static data
the client owns**, not a field to parse or store per score. Store the number; look the name up.

## Where the model is right, and now for a reason: `title` is a string

`Profile.title` in `packages/core/src/hiroba-models/player.ts` is a plain `string`. That was a
reading decision — my page renders the title as text and nothing else — and it has now been
vindicated from the writing side, which is a stronger footing than the one it was made on.

*Executed 2026-08-09.* `ajax/change_mydon_profile.php` answers `detail.value` differently per mode:
`791` — a number — for `mode=title`, and **`""`** for `mode=titleparts`
([titles and name](Writing-Titles-and-Name)). A composed title has no id. Three things line up
behind that and they close every route back:

- the composer page zeroes its three slots at load, so it cannot be read for the current
  composition;
- my page carries the composed title only as a display string;
- and the write's own response carries no id either.

**So there is no read path anywhere on the site from a composed title back to its three part ids.**

That makes `string` not merely adequate but the only representation that holds every state the slot
can be in — an ordinary title (id *and* name), a composed one (name only), and cleared (the empty
string, *executed*: all three slots `0` and my page's title goes blank). A future `titleId: number`
added beside it would not be a harmless enrichment: it would be null or `0` for exactly the state a
client is most likely to have produced itself, and **nothing on the site could ever refill it**. A
model field that cannot be reconstructed from the source is worse than no field, because a reader
takes its absence for "no title" rather than "not knowable".

What follows for anything that *writes* a composition: `newTitle1/2/3` has to be persisted **at
write time**, by the writer, because it is unrecoverable afterwards. The model has nowhere to put
that today — no entity holds a title's provenance. It belongs with the other deliberate deferrals
below rather than being smuggled into `Profile`, whose job is to say what the page shows.

## Where the round trip is not symmetric: costume

The tree above marks Costume as `mypage_kisekae.php (read and write)`, and
`packages/core/src/hiroba-models/costume.ts` says the same in its own words — that the page later
takes the write, "so the shape is read and written unchanged". **The shape is unchanged; the
values are not**, and the doc comment reads as a promise the endpoint does not make.

*Executed 2026-08-09* ([writing data](Writing-Data)): a POST set `costume_1` from `0` to `36` while
carrying `costume_2=59&costume_3=68&costume_4=37&costume_5=126` — the four other slots' **correct
current values**. The server accepted it and stored `costume_1=36` with all four others at `0`. The
rule is not "a field you omit gets cleared"; the fields were sent, correctly, and were cleared
anyway. There is no body that keeps them.

Two consequences for the model, both about what a `Costume` value *means*:

- **A `Costume` you sent and a `Costume` you read back are not the same object**, and the read-back
  is the authority. Anything that treats the posted shape as the new state — an optimistic local
  update, a cache written from the request rather than the response — will hold four fields that are
  wrong, on a page that will not contradict them until it is fetched again.
- **The pre-write snapshot is the only undo**, so it is load-bearing storage rather than a
  precaution. It restores in a single POST (*executed*), because the clear fires on the `costume_1`
  you post being non-zero.
- **A `Costume` write can be a complete no-op that reports success.** *Executed 2026-08-09*: with a
  set in `costume_1`, a body naming a piece in `costume_2` answered
  `{"result":0,"errmsg":"更新しました。"}` and moved **nothing** — the server neither took the piece
  nor cleared the set ([writing data](Writing-Data)). So the read-back is not only the authority on
  *which* fields changed; it is the only thing that says whether **any** did.

Colours are outside this: a `color_face` write moved exactly one field (*executed*). The asymmetry
belongs to the five costume slots alone.

## Where the model breaks: dan conditions

The model holds `DanCondition { name, requirement, achieved }` — one name, one threshold, one
achieved value — and this page used to describe the dan record in those terms. **The captured pages
do not fit that shape**, and no nullable field rescues it.

`dan_detail.php` serves conditions in **two** shapes. The ordinary one is a single threshold for the
whole course (`.odai_total_song_wrap` → `.odai_total_song_border`, **three** spans — name, a
whitespace spacer, threshold — plus `.odai_total_song_result`). *Corrected 2026-08-09: this said
"two spans", which is the trap [dan and rankings](Reading-Dan-and-Rankings) warns about — a reader
taking `span:nth-of-type(2)` for the threshold gets two space characters. Recounted on all four dan
captures.* The second gives **one threshold per song, three to a condition, each
with its own achieved value**: `.odai_song_wrap` → `.odai_song_border_name` and **three**
`.odai_song_border_border`, each holding a threshold span and an achieved span.
[Dan and rankings](Reading-Dan-and-Rankings) has the markup.

*Captured*, counted on the **four** dan detail pages on disk: `dan=1` and `dan=9` carry the whole-course
shape only (four and eight `.odai_total_song_wrap`, zero `.odai_song_wrap`). **`dan=15` — 十段 —
carries both at once**: four `.odai_total_song_wrap` *and* four `.odai_song_wrap` with twelve
`.odai_song_border_border` cells between them. 魂ゲージ and 不可 are whole-course there; 可 and 連打数
are per song. **And it is not only 十段** — *recounted 2026-08-09 against the fourth capture*,
`dan=14` (九段) mixes them too: six `.odai_total_song_wrap` beside two `.odai_song_wrap`. So the
mixed layout is not one dan's peculiarity, which is what this paragraph implied when only three
captures existed; two of the four have it. The HTML comment `<!-- 3曲通じての場合-->` precedes **both** shapes and does not
discriminate.

So a dan condition is **not reliably one (threshold, achieved) pair**, and one page can hold both
kinds. This is a model break rather than a missing optional: the fix is a condition that is either
whole-course or per-song, three-wide, not a `DanCondition` with extra nullable columns bolted on.
Both condition blocks on the page — the best attempt's and the per-condition bests' — are
class-identical and are told apart only by document order and the banner image above each, so
whatever shape replaces `DanCondition` has to serve both lists.

A smaller disagreement in the same place, and it is the same kind: **`DanSongResult` holds five
counts and the page serves six.** *Captured*: each 課題曲 row carries `.good_cnt`, `.pound_cnt`,
`.ok_cnt`, `.combo_cnt`, `.ng_cnt` **and `.hit_cnt`** — three of each on `dan-detail-9.html`, one
per song. `.hit_cnt` is 叩けた数, which is also the sixth of the page's `txt_score_001..006` totals
and appears independently as a condition *name* on 五級. The model has good, ok, bad, drumroll and
maxCombo, and nowhere to put 叩けた数.

**A dan's 課題曲 carries no `song_no`.** *Captured*: the string `song_no` does not occur once on
`dan-detail-1.html`, `dan-detail-9.html` or `dan-detail-15.html` — no link, no id, no data
attribute, only the title. The model is already right about this (`DanSongResult` holds a title and
no key), but the consequence has never been written down here: **joining a 課題曲 to the catalogue
runs straight into the ambiguous-title problem**, the same one the recent-plays page has — ten
titles are carried by more than one song number ([Reading: history](Reading-History)). The dan page
does give a genre class and a level icon per song, which is the same narrowing signal the recent
page has, and which rescued one collision in ten there. Anything resolving a 課題曲 must be prepared
to decline.

### The label cross-check does not exist

This page said the current dan is derived as the highest stamped plate **and cross-checked against
the my-page label**. The first half is true: `highestPassedDan` takes a map of plate states and
returns the highest one not `none`, null when nothing is passed. The second half is not. That
function takes plate states and nothing else, and `readDanLabel` — which is written, exported and
tested — **has no caller anywhere outside its own tests.**

So the label reader is built and unused, and the cross-check is an intention recorded in a doc
comment, not a mechanism. Reading the label is one request where reading the board is nineteen, so
it is worth wiring up; until something does, the current dan rests on the plates alone. (The label
also cannot answer the tier — the colour bands of 赤フルコン and 金クリア run close and only one
赤フルコン label has ever been seen — so the plate remains the authority for the state either way;
see [dan and rankings](Reading-Dan-and-Rankings).)

## Snapshots, not derivations

**The profile panel does not count the whole account.** It counts **levels 4 and 5 together** — おに
plus 裏おに. This page asserted the whole-account reading as a fact while
[to be verified](To-Be-Verified) still carried it as an open question; it is settled now, on the
side of 4+5, and the measurement is on [profile and My Don](Reading-Profile-and-MyDon).

The excuse this page offered for the disagreement — "fewer genres synced, an interrupted run" — is
refuted. All eight genre lists of the verified account are on disk, read the same day as the panel
they were compared against. De-duplicated by `(song_no, level)` **and with 双打 charts excluded**,
levels 4+5 give silver 468 / gold 320 / donderful 0 and Σ ranks 883 — **equal to the panel on all
ten figures**, three crown counts and seven rank buckets, with no residual. Level-4-only and
all-levels miss by far more — the rank sums by 173 and 101 — so the scope is not in doubt. The old
"no level slice reconciles" finding came from summing the eight pages *without* de-duplicating the
195 songs that sit in more than one genre; the 3-chart residual that survived that fix was the
account's three crowned 双打 charts, which the site excludes from the panel by design.

A second thing that panel settles, and the model has to respect it: **rank counts and crown counts
count different populations.** For any account,

```
Σ rank buckets 2–8  −  (silver + gold + donderful)  =  charts played but not cleared
                                                       that still carry a rank
```

Verified account: `886 − 791 = 95`, and there are exactly 95 level-4/5 charts whose list icon is
`crown_button_played_<r>` with `r ≥ 2`. The sampled other player's panel gives ranks 1280 and crowns
1280 — difference 0 — and neither of their captured genre pages holds a single `played` row. So
`rankCounts` is **not** a breakdown of `crownCounts`; a chart can be ranked without being crowned,
and nothing may treat the two as one partition.

**And the model still says the refuted thing.** `Profile`'s own doc comment in
`packages/core/src/hiroba-models/player.ts` opens "The summary counts are computed by Hiroba over the
**whole account**" — the exact reading the measurement above overturned. As with the two comments in
the recent-plays section, the *shape* is fine: `ProfileSummary.countLevel` exists precisely so the
panel records which slice it is, and its own comment is careful ("recorded with its own level number
rather than presumed to cover the whole account"). It is the interface comment one line above that
still carries the retracted claim. Fixing it is an edit, not a rework.

What survives all of that unchanged is the storage decision, which was never the part that was
wrong: the summary is stored as **its own snapshot with its own fetch time and its own panel
number** (`total_score_image_<N>` → `countLevel`) — never derived from cached scores, and never used
to "correct" them. The local cache may legitimately cover a different set of charts, and now the
panel's own scope is known, so a comparison between the two is a diagnostic and not a repair. Note
that `countLevel` has only ever been seen as `5`: store the `N` you find and do not branch on it
until a second value exists.

## Named but not shaped

Rewards and unlocks, friends, **rankings**, competitions and challenges, news and title history,
the settings surface, **the login and card layer**, and **a written composition's part ids** are
mapped in their own pages but get no model until something consumes them. They exist here as names
only, so that shaping them later is an addition, not a rework.

**Other players are off this list** (*corrected 2026-09-26*: it named them until now, which went
stale when #63 landed). Their profile has its own `PublicProfile` (#63), and their score detail
reads into `Score` with null for any play count the page does not print, which on the one capture
was all four (#72) — see [one player, and the others](#one-player-and-the-others). Friend rows
(#62) and ranking tables (#64) are read too, but into the parsers' own row types, `PlayerRow` and
`RankingEntry`, not into an entity here, so friends and rankings stay.

This list is meant to be the **complete inventory of what is deliberately deferred**, and it has
failed in two ways. The usual one is a section of this page arguing for a deferral and then not
adding the name. That has happened four times — rankings, then the settings surface, then the login
and card layer, and now the composed-title provenance that the `title` section above explicitly
hands down to "the other deliberate deferrals below" while not being among them. The other is the
one corrected just above: a name left on the list after the thing got a shape, which is how other
players stayed on it from #63 until 2026-09-26. Those four omissions, plus the unlock state whose
price is named above, get a bullet each:

- **Rankings** were missing from this page entirely — not in the entity list and not in this
  inventory. `rank_list.php` and `rank_detail.php` are documented and captured now
  ([dan and rankings](Reading-Dan-and-Rankings)): a ranking row is a position, another player's name
  and a score, keyed to a chart named only in the page header, and your own row is not marked. It is
  a deferral like the rest — but an omission from this list reads as "nobody thought of it", which
  is a different and worse thing.
- **Unlock state** is the reward catalogues' content, and deferring it has a price named above:
  [writing data](Writing-Data)'s pre-write validation has nowhere to read from. Worth noting for
  whenever it does get shaped, because it is not one catalogue: costumes carry per-item ids, while
  titles, songs, tones and ura charts carry **no id anywhere** and can only be joined by name
  ([rewards and unlocks](Reading-Rewards)) — and the costume catalogue is a **strict subset** of
  what the site's own picker offers, so it is the provenance record, not the allow-list.

- **The settings surface.** `mypage_other_setting.php` is captured, and its form serialises **25
  name/value pairs over 24 distinct names** — `default_tone_setting` appears twice
  ([settings](Writing-Settings) counts them). (Two further names, `pull_chassis` and
  `disp_level_self`, are on the page only inside an HTML comment, so today's page cannot produce
  them; an earlier version of this bullet said 28 field names, which counted the commented block and
  still did not add up.) It is the read side of the write [settings](Writing-Settings) calls the most useful on Hiroba —
  because it carries the defaults the arcade applies to your next play. No entity holds any of it,
  and the write rule requires reading the current values first, so a client has to carry them
  somewhere with no shape to put them in. Two of those fields, `open_status` and
  `disp_achievement`, also govern how much of *another* player's profile is readable, which is the
  subject of the section above. Deferring it is defensible; leaving it off this list was not.

  **And whatever eventually shapes it has to admit a failure the rest of this wiki has no example
  of: fields that are only legal in combination.** *Executed 2026-08-09*: posting
  `select_default_difficulty_star=5` while the stored course was `0` came back
  `{"result":25,"errmsg":"不明な値が設定されています。再度設定してください。"}` and moved nothing;
  the same star, after the course was set to `4`, was accepted ([settings](Writing-Settings)). `25`
  is a new result code — before this the only codes ever observed on this site were `0`, `1` and
  `600` — and it is a different *kind* of rejection from `600`: the body was well formed and every
  field individually legal. So a settings model cannot validate field by field against an option
  list, and a validation error cannot be attributed to one field. The pair, not the field, is the
  unit the server checks.

  Two later executions narrow that. **The check is against the course in the same body**, not the
  stored one — a single body setting course `4` and star `10` was accepted, so the whole form saves
  in one round-trip and the earlier `25` (course `0` in the store *and* in the body) never
  distinguished the two readings. And **the `select_*` / hidden pairs do not behave alike**: three of
  the four read the `select_*` member, `double_song_disp` reads the plain-named one, and writing the
  ignored member alone answers `result: 0` and moves nothing
  ([settings](Writing-Settings)). That is a second reason not to model these as flat name/value
  pairs, and a sharper one than the version this bullet used to carry, which stated the
  select-reading rule as if it held for all four: whatever shapes this surface has to hold **which
  member each setting reads**, or write both.

- **The login and card layer**, which was the previous pass's omission. The entity tree above starts
  at `Player`, keyed by taiko number, and `Player` holds **nothing but that number** — one field, no
  file of its own. But [authentication and accounts](Authentication-and-Accounts) documents a layer
  above it and says the schema follows it: one Bandai Namco ID linking up to three cards, a
  card-select page that lists them, an access code per card, and a session cookie with its own
  lifetime. **None of that is shaped**, in `hiroba-models` or anywhere else in `packages/` — there
  is no session type, no card list, no `accessCode`, and the `SecureCredentials` that page describes
  does not exist yet either. So the "one-to-many" relationship is drawn on one page and held nowhere.
  It matters more than the other deferrals for two reasons: multi-card is the only place the model's
  per-entity `taikoNo` earns its keep, and an access code is credential-grade — whatever eventually
  holds one is a security decision, not a modelling one, and is better decided deliberately than
  discovered. (The "up to three" is the site's own statement on the card-select page, not a
  measurement; the verified account has one card.)

- **A written composition's part ids** — `newTitle1/2/3` — which is the omission *this* pass found,
  and it is the only one on the list whose window closes. The section on `title` above establishes
  that a composed title has no id anywhere (*executed 2026-08-09*: `detail.value` is `""`, the
  composer page zeroes its slots on load, my page shows a string), concludes that the three part ids
  "hav[e] to be persisted **at write time**, by the writer", and then hands the problem to "the other
  deliberate deferrals below" — a list it was not on. Unlike rankings or the settings surface, this
  one cannot be shaped later from the site: the other deferrals are re-readable whenever someone
  wants them, and this one is unrecoverable the moment the write returns. So it is the deferral with
  a deadline, and whatever eventually holds it belongs beside `Profile` rather than inside it —
  `Profile`'s job is to say what the page shows, and the page does not show this.

Friends, competitions and challenges are deferred for a stronger reason than "nothing consumes them
yet": they are about other people, and their write endpoints stay uncalled on purpose
([fetch safety](Fetch-Safety)).
